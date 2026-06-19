
![](img/cover.png)

# Python 数据分析

作者：韦斯·麦金尼

版权所有 © 2022 韦斯利·麦金尼。保留所有权利。

印刷于美国。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

*   组稿编辑：杰西卡·哈伯曼
*   开发编辑：安吉拉·鲁菲诺
*   生产编辑：克里斯托弗·福彻
*   文字编辑：索尼娅·萨鲁巴
*   校对：Piper Editorial Consulting, LLC
*   索引编制：苏·克莱夫斯塔德
*   内页设计：大卫·富塔托
*   封面设计：凯伦·蒙哥马利
*   插图：凯特·杜利亚
*   2012 年 10 月：第一版
*   2017 年 10 月：第二版
*   2022 年 8 月：第三版

# 第三版修订历史

*   2022-08-12：首次发布

有关发布详情，请参阅 [`www.oreilly.com/catalog/errata.csp?isbn=0636920519829`](https://www.oreilly.com/catalog/errata.csp?isbn=0636920519829)。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Python 数据分析*、封面图片及相关商业外观是 O'Reilly Media, Inc. 的商标。

虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权的约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-10403-0

[LSI]

# 前言

本书第一版于 2012 年出版，当时 Python 的开源数据分析库，尤其是 pandas，还非常新且发展迅速。到了 2016 年和 2017 年需要撰写第二版时，我不仅需要将书籍更新到 Python 3.6（第一版使用的是 Python 2.7），还需要涵盖过去五年中 pandas 发生的诸多变化。如今在 2022 年，Python 语言本身的变化较少（我们目前使用 Python 3.10，3.11 版本将于 2022 年底发布），但 pandas 仍在持续演进。

在第三版中，我的目标是将内容更新至当前版本的 Python、NumPy、pandas 及其他项目，同时对于过去几年出现的较新的 Python 项目，在讨论上保持相对保守。由于本书已成为许多大学课程和在职专业人士的重要资源，我将尽量避免讨论那些在一两年内可能过时的主题。这样，纸质版在 2023 年、2024 年及以后也不会太难跟上。

第三版的一个新特点是托管在我网站上的开放获取在线版本 [`wesmckinney.com/book`](https://wesmckinney.com/book)，旨在为纸质版和数字版的所有者提供资源和便利。我打算在那里保持内容的合理更新，因此如果您拥有纸质书并遇到某些内容无法正常工作的情况，应该去那里查看最新的内容变更。

# 第 1 节. 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

`等宽粗体`

显示用户应原样输入的命令或其他文本。

`等宽斜体`

显示应替换为用户提供的值或由上下文确定的值的文本。

### 提示

此元素表示提示或建议。

##### 注意

此元素表示一般性说明。

##### 警告

此元素表示警告或注意事项。

# 第 2 节. 使用代码示例

您可以在本书的 GitHub 仓库 [`github.com/wesm/pydata-book`](https://github.com/wesm/pydata-book) 中找到每章的数据文件和相关材料，该仓库也镜像到了 Gitee（供无法访问 GitHub 的用户使用）[`gitee.com/wesmckinn/pydata-book`](https://gitee.com/wesmckinn/pydata-book)。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 图书中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档则需要许可。

我们感谢但不强制要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*Python 数据分析*，韦斯·麦金尼著（O'Reilly）。版权所有 2022 韦斯利·麦金尼，978-1-098-10403-0。”

如果您认为您对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 permissions@oreilly.com 联系我们。

# 第 3 节. O'Reilly 在线学习

##### 注意

40 多年来，[O'Reilly Media](http://oreilly.com) 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专长。O'Reilly 的在线学习平台为您提供按需访问的直播培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频资源。更多信息，请访问 [`oreilly.com`](http://oreilly.com)。

# 第 4 节. 如何联系我们

请将有关本书的意见和问题寄给出版商：

*   O'Reilly Media, Inc.
*   1005 Gravenstein Highway North
*   Sebastopol, CA 95472
*   800-998-9938（美国或加拿大）
*   707-829-0515（国际或本地）
*   707-829-0104（传真）

我们为本书设有一个网页，列出了勘误、示例和任何其他信息。您可以通过 [`oreil.ly/python-data-analysis-3e`](https://oreil.ly/python-data-analysis-3e) 访问此页面。

发送电子邮件至 bookquestions@oreilly.com 评论或提出有关本书的技术问题。

有关我们图书和课程的新闻和信息，请访问 [`oreilly.com`](http://oreilly.com)。

在 LinkedIn 上找到我们：[`linkedin.com/company/oreilly-media`](https://linkedin.com/company/oreilly-media)。

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](http://twitter.com/oreillymedia)。

在 YouTube 上观看我们：[`youtube.com/oreillymedia`](http://youtube.com/oreillymedia)。

# 第 5 节. 致谢

这项工作是多年来与世界各地许多人富有成效的讨论、合作以及他们协助的成果。我想感谢其中的一些人。

## 纪念：约翰·D·亨特（1968–2012）



我们亲爱的朋友兼同事约翰·D·亨特于 2012 年 8 月 28 日与结肠癌抗争后不幸离世。这距离我完成本书第一版的最终手稿仅过去不久。

约翰在 Python 科学和数据社区的影响与遗产难以估量。除了在 2000 年代初期（当时 Python 远未如此流行）开发了`matplotlib`之外，他还帮助塑造了一代关键的开源开发者文化，这些人已成为我们如今习以为常的 Python 生态系统的重要支柱。

我很幸运能在 2010 年 1 月，即`pandas` 0.1 发布后不久，就在我开源生涯的早期与约翰建立了联系。他的启发和指导帮助我即使在最黑暗的时刻，也能坚持推进我对`pandas`以及将 Python 打造为一流数据分析语言的愿景。

约翰与费尔南多·佩雷斯和布莱恩·格兰杰关系非常密切，他们是 IPython、Jupyter 以及 Python 社区中许多其他倡议的先驱。我们曾希望我们四人能一起合作一本书，但最终我成了最有空闲时间的那个人。我确信他会为我们过去九年作为个人和社区所取得的成就感到骄傲。

## 第三版致谢（2022 年）

距离我开始撰写本书第一版已过去十多年，而我最初开始 Python 程序员之旅则已超过 15 年。自那时起，许多事情已经改变！Python 已从一种相对小众的数据分析语言，演变为最流行、使用最广泛的语言，驱动着（如果不是绝大多数的话）相当一部分的数据科学、机器学习和人工智能工作。

自 2013 年以来，我已不再是`pandas`开源项目的活跃贡献者，但其全球开发者社区持续蓬勃发展，成为以社区为中心的开源软件开发的典范。许多处理表格数据的“下一代”Python 项目直接模仿`pandas`的用户界面，因此该项目已被证明对 Python 数据科学生态系统的未来轨迹产生了持久影响。

我希望本书能继续作为宝贵资源，服务于学生和希望学习如何在 Python 中处理数据的个人。

我特别感谢 O'Reilly 允许我在我的网站`https://wesmckinney.com/book`上发布本书的“开放获取”版本，我希望它能触及更多人，并帮助扩大数据分析领域的机会。J.J. 阿莱尔通过帮助我将本书从 Docbook XML“移植”到[Quarto](https://quarto.org)（一个出色的新型科学和技术出版系统，适用于印刷和网络）而成为救星。

特别感谢我的技术审阅者保罗·巴里、让-克里斯托夫·莱德、阿卜杜拉·卡拉桑和威廉·贾米尔，他们详尽的反馈极大地提高了内容的可读性、清晰度和可理解性。

## 第二版致谢（2017 年）

距离我于 2012 年 7 月完成本书第一版手稿几乎整整五年过去了。许多事情已经改变。Python 社区已大幅增长，围绕它的开源软件生态系统也已蓬勃发展。

本书的新版若非`pandas`核心开发者的不懈努力，将不会存在，他们已将该项目及其用户社区发展成为 Python 数据科学生态系统的基石之一。这些贡献者包括但不限于：汤姆·奥格斯伯格、约里斯·范登博斯、克里斯·巴塔克、菲利普·克拉德、gfyoung、安迪·海登、堀越正明、斯蒂芬·霍耶、亚当·克莱因、沃特·奥弗梅尔、杰夫·雷巴克、施畅、斯基珀·西博尔德、杰夫·特拉特纳和 y-p。

关于第二版的实际写作，我要感谢 O'Reilly 的工作人员，他们耐心地协助我完成了写作过程。这包括玛丽·博罗、本·洛里卡和科琳·托波雷克。我再次拥有出色的技术审阅者，汤姆·奥格斯伯格、保罗·巴里、休·布朗、乔纳森·科和安德烈亚斯·穆勒做出了贡献。谢谢你们。

本书第一版已被翻译成多种外语，包括中文、法语、德语、日语、韩语和俄语。翻译所有这些内容并使其惠及更广泛的受众是一项巨大且常常吃力不讨好的工作。感谢你们帮助世界上更多的人学习编程和使用数据分析工具。

我也很幸运，在过去几年里，Cloudera 和 Two Sigma 投资公司为我持续的开源开发工作提供了支持。相对于用户基础的规模，开源软件项目比以往任何时候都更缺乏资源，因此企业为关键开源项目的开发提供支持变得越来越重要。这是正确的事情。

## 第一版致谢（2012 年）

如果没有众多人的支持，我将很难完成本书的写作。

在 O'Reilly 的工作人员中，我非常感谢我的编辑梅根·布兰切特和朱莉·斯蒂尔，他们引导我完成了整个过程。迈克·卢基德斯也在提案阶段与我合作，帮助本书得以实现。

我从一大群人那里获得了丰富的技术审阅。特别是马丁·布莱斯和休·布朗，他们在改进本书的示例、清晰度和组织结构方面提供了极大的帮助，从头到尾都如此。詹姆斯·朗、德鲁·康威、费尔南多·佩雷斯、布莱恩·格兰杰、托马斯·克卢伊弗、亚当·克莱因、乔希·克莱因、施畅和斯特凡·范德瓦尔特各自审阅了一章或多章，从许多不同角度提供了针对性的反馈。

我从数据社区的朋友和同事那里获得了许多关于示例和数据集的好点子，其中包括：迈克·杜瓦、杰夫·汉默巴赫、詹姆斯·约翰德罗、克里斯蒂安·卢姆、亚当·克莱因、希拉里·梅森、施畅和阿什利·威廉姆斯。

当然，我要感谢开源科学 Python 社区的众多领袖，他们为我的开发工作奠定了基础，并在我写作本书时给予了鼓励：IPython 核心团队（费尔南多·佩雷斯、布莱恩·格兰杰、明·拉根-凯利、托马斯·克卢伊弗等人）、约翰·亨特、斯基珀·西博尔德、特拉维斯·奥利芬特、彼得·王、埃里克·琼斯、罗伯特·科恩、约瑟夫·佩克托尔德、弗朗塞斯克·阿尔泰德、克里斯·丰内斯贝克，以及太多无法一一提及的人。其他一些人也在此过程中提供了大量支持、想法和鼓励：德鲁·康威、肖恩·泰勒、朱塞佩·帕莱奥洛戈、贾里德·兰德、大卫·爱泼斯坦、约翰·克罗瓦斯、乔舒亚·布鲁姆、丹·皮尔斯沃思、约翰·迈尔斯-怀特，以及许多我已忘记的人。

我还要感谢我成长岁月中的许多人。首先，我以前的 AQR 同事们，他们多年来一直为我的`pandas`工作加油鼓劲：阿列克斯·雷夫曼、迈克尔·黄、蒂姆·萨金、奥克塔伊·库尔巴诺夫、马修·尚茨、罗尼·伊斯拉埃尔、迈克尔·卡茨、阿里·莱文、克里斯·乌加、普拉萨德·拉马南、泰德·斯夸尔和金勋。最后，我的学术导师海恩斯·米勒（麻省理工学院）和迈克·韦斯特（杜克大学）。

2014 年，我得到了菲利普·克拉德和约里斯·范登博斯的重大帮助，更新了本书的代码示例，并修复了由于`pandas`变化导致的其他一些不准确之处。

在个人方面，凯西在写作过程中提供了宝贵的日常支持，容忍我的情绪起伏，当时我在已经超负荷的日程安排之上，拼凑出了最终稿。最后，我的父母比尔和金教导我永远追随梦想，永不满足于次。

# 第 1 章 预备知识

## 1.1 本书内容是什么？



本书专注于使用 Python 进行数据操作、处理、清洗和计算的**具体细节**。我的目标是提供一份指南，涵盖 Python 编程语言及其面向数据的库生态系统和工具，使你能够成为一名高效的数据分析师。尽管书名中包含“数据分析”，但重点特别放在 Python 编程、库和工具上，而非数据分析方法论本身。这正是你*为*进行数据分析所需的 Python 编程知识。

在我最初于 2012 年出版本书后不久，人们开始使用*数据科学*这一术语，作为从简单描述性统计到更高级统计分析和机器学习等一切内容的统称。用于数据分析（或数据科学）的 Python 开源生态系统自那时起也得到了显著扩展。现在已有许多其他书籍专门关注这些更高级的方法论。我希望本书能提供足够的准备，使你能够顺利过渡到更特定领域的资源。

> **注意**
>
> 有些人可能会将本书的大部分内容描述为“数据操作”而非“数据分析”。我们也使用*数据整理*或*数据清洗*等术语来指代数据操作。

### 什么是数据？

当我说“数据”时，我具体指的是什么？主要关注点是*结构化数据*，这是一个有意为之的模糊术语，涵盖了多种常见的数据形式，例如：

*   类似表格或电子表格的数据，其中每列可以是不同类型（字符串、数值、日期或其他）。这包括通常存储在关系数据库或制表符或逗号分隔的文本文件中的大多数数据类型。

*   多维数组（矩阵）。

*   通过关键列相互关联的多个数据表（对于 SQL 用户来说，这些列可能是主键或外键）。

*   等间隔或不等间隔的时间序列。

这绝非一个完整的列表。尽管可能并不总是显而易见，但很大一部分数据集可以转换为更适合分析和建模的结构化形式。如果不能，或许可以从数据集中提取特征，将其转化为结构化形式。例如，一组新闻文章可以被处理成词频表，然后用于进行情感分析。

大多数使用电子表格程序（如 Microsoft Excel，可能是世界上使用最广泛的数据分析工具）的用户，对这些类型的数据都不会感到陌生。

## 1.2 为什么选择 Python 进行数据分析？

对许多人来说，Python 编程语言具有强大的吸引力。自 1991 年首次亮相以来，Python 已成为最受欢迎的解释型编程语言之一，与 Perl、Ruby 等并列。自 2005 年左右起，Python 和 Ruby 因其众多的 Web 框架（如 Rails（Ruby）和 Django（Python））而特别流行于构建网站。这类语言通常被称为*脚本*语言，因为它们可用于快速编写小程序或*脚本*以自动化其他任务。我不喜欢“脚本语言”这个术语，因为它带有一种暗示，即它们不能用于构建严肃的软件。在解释型语言中，由于各种历史和文化原因，Python 已经发展出一个庞大而活跃的科学计算和数据分析社区。在过去的 20 年里，Python 已从一种前沿或“风险自负”的科学计算语言，转变为学术界和工业界在数据科学、机器学习和通用软件开发中最重要的语言之一。

对于数据分析、交互式计算和数据可视化，Python 不可避免地会与其他广泛使用的开源和商业编程语言及工具（如 R、MATLAB、SAS、Stata 等）进行比较。近年来，Python 改进的开源库（如`pandas`和`scikit-learn`）使其成为数据分析任务的热门选择。结合 Python 在通用软件工程方面的整体实力，它成为构建数据应用的主要语言的绝佳选择。

### Python 作为粘合剂

Python 在科学计算领域取得成功的一部分原因在于其易于集成 C、C++和 FORTRAN 代码。大多数现代计算环境共享一组类似的遗留 FORTRAN 和 C 库，用于执行线性代数、优化、积分、快速傅里叶变换等算法。对于许多使用 Python 将数十年遗留软件粘合在一起的公司和国家实验室来说，情况同样如此。

许多程序由少量代码组成，其中大部分时间都花费在这些代码上，而大量的“粘合代码”则不常运行。在许多情况下，粘合代码的执行时间微不足道；将精力投入到优化计算瓶颈上最为有效，有时可以通过将代码转移到 C 等更低级的语言来实现。

### 解决“两种语言”问题

在许多组织中，使用 SAS 或 R 等更专业的计算语言进行研究、原型设计和测试新想法，然后将这些想法移植到用 Java、C#或 C++等编写的更大生产系统中，是很常见的做法。人们越来越发现，Python 不仅适合进行研究和原型设计，也适合构建生产系统。当一种语言就能满足需求时，为什么要维护两种开发环境呢？我相信越来越多的公司会走这条路，因为让研究人员和软件工程师使用同一套编程工具通常能带来显著的组织效益。

在过去十年中，出现了一些解决“两种语言”问题的新方法，例如 Julia 编程语言。在许多情况下，要充分发挥 Python 的优势，*确实*需要使用 C 或 C++等低级语言进行编程，并为该代码创建 Python 绑定。话虽如此，像`Numba`这样的库提供的“即时”（JIT）编译器技术，为在许多计算算法中实现卓越性能提供了一种途径，而无需离开 Python 编程环境。

### 为什么不用 Python？

虽然 Python 是构建多种分析应用和通用系统的优秀环境，但也有一些用途可能不太适合 Python。

由于 Python 是一种解释型编程语言，通常大多数 Python 代码的运行速度会明显慢于用 Java 或 C++等编译语言编写的代码。由于*程序员时间*通常比*CPU 时间*更有价值，许多人乐于接受这种权衡。然而，在需要极低延迟或苛刻资源利用率要求的应用（例如高频交易系统）中，花费时间在 C++等更低级（但生产力也更低）的语言中编程以实现最大性能，可能是值得的。

Python 在构建高度并发、多线程应用方面可能具有挑战性，特别是那些包含许多 CPU 密集型线程的应用。原因在于它具有所谓的*全局解释器锁*（GIL），这是一种防止解释器一次执行多条 Python 指令的机制。GIL 存在的技术原因超出了本书的范围。虽然在许多大数据处理应用中，可能需要计算机集群在合理的时间内处理数据集，但仍然存在需要单进程、多线程系统的情况。

这并不是说 Python 不能执行真正的多线程并行代码。使用原生多线程（在 C 或 C++中）的 Python C 扩展可以在不受 GIL 影响的情况下并行运行代码，只要它们不需要经常与 Python 对象交互。

## 1.3 基本的 Python 库



对于那些对 Python 数据生态系统以及本书中使用的库不太熟悉的读者，我将简要介绍其中的一些。

## NumPy

[NumPy](https://numpy.org)，全称 Numerical Python，长期以来一直是 Python 数值计算的基石。它为大多数涉及 Python 数值数据的科学应用提供了所需的数据结构、算法和库粘合剂。NumPy 包含但不限于：

*   一个快速高效的多维数组对象`ndarray`

*   用于对数组执行逐元素计算或在数组之间进行数学运算的函数

*   用于将基于数组的数据集读写到磁盘的工具

*   线性代数运算、傅里叶变换和随机数生成

*   一个成熟的 C API，使 Python 扩展和原生 C 或 C++代码能够访问 NumPy 的数据结构和计算设施

除了 NumPy 为 Python 带来的快速数组处理能力外，它在数据分析中的一个主要用途是作为在算法和库之间传递数据的容器。对于数值数据，NumPy 数组比其他内置的 Python 数据结构在存储和操作数据方面更高效。此外，用较低级语言（如 C 或 FORTRAN）编写的库可以直接操作存储在 NumPy 数组中的数据，而无需将数据复制到其他内存表示中。因此，许多用于 Python 的数值计算工具要么将 NumPy 数组作为主要数据结构，要么旨在与 NumPy 互操作。

### pandas

[pandas](https://pandas.pydata.org)提供了高级数据结构和函数，旨在使处理结构化或表格数据变得直观和灵活。自 2010 年出现以来，它帮助 Python 成为一个强大且高效的数据分析环境。本书中将使用的主要 pandas 对象是`DataFrame`（一个具有行和列标签的表格化、面向列的数据结构）和`Series`（一个一维的带标签数组对象）。

pandas 融合了 NumPy 的数组计算思想与电子表格和关系数据库（如 SQL）中的数据操作能力。它提供了便捷的索引功能，使你能够重塑、切片、执行聚合以及选择数据子集。由于数据操作、准备和清理是数据分析中如此重要的技能，pandas 是本书的主要关注点之一。

作为背景介绍，我于 2008 年初在 AQR 资本管理公司（一家量化投资管理公司）任职期间开始构建 pandas。当时，我有一系列独特的需求，而我手头的任何单一工具都无法很好地满足：

*   带有标签轴的数据结构，支持自动或显式数据对齐——这可以防止因数据未对齐以及处理来自不同源的、具有不同索引的数据而导致的常见错误

*   集成的时间序列功能

*   相同的数据结构既能处理时间序列数据，也能处理非时间序列数据

*   保留元数据的算术运算和归约操作

*   灵活处理缺失数据

*   合并和其他关系操作，这些操作在流行数据库（例如基于 SQL 的数据库）中也能找到

我希望能在一处完成所有这些操作，最好使用一种适合通用软件开发的语言。Python 是这方面的良好候选语言，但在当时，提供此功能的集成数据结构和工具集并不存在。由于最初是为解决金融和商业分析问题而构建的，pandas 具有特别深入的时间序列功能以及非常适合处理由业务流程生成的时间索引数据的工具。

2011 年和 2012 年的大部分时间，我与我的前 AQR 同事 Adam Klein 和 Chang She 一起扩展了 pandas 的功能。2013 年，我不再深度参与日常项目开发，此后 pandas 已成为一个完全由社区拥有和维护的项目，拥有来自世界各地的两千多名独立贡献者。

对于使用 R 语言进行统计计算的用户来说，`DataFrame`这个名字会很熟悉，因为该对象就是以类似的 R `data.frame`对象命名的。与 Python 不同，数据框是 R 编程语言及其标准库的内置部分。因此，pandas 中的许多功能通常是 R 核心实现的一部分，或者由附加包提供。

pandas 这个名字本身源自*panel data*（面板数据），这是一个计量经济学术语，指多维结构化数据集，同时也是*Python data analysis*（Python 数据分析）这个短语的双关语。

### matplotlib

[matplotlib](https://matplotlib.org)是用于生成图表和其他二维数据可视化的最流行的 Python 库。它最初由 John D. Hunter 创建，现在由一个大型开发团队维护。它旨在创建适合出版的图表。虽然 Python 程序员还有其他可视化库可用，但 matplotlib 仍然被广泛使用，并且与生态系统中的其他部分集成得相当好。我认为将其作为默认可视化工具是一个安全的选择。

### IPython 和 Jupyter

[IPython 项目](https://ipython.org)始于 2001 年，是 Fernando Pérez 的一个副项目，旨在创建一个更好的交互式 Python 解释器。在随后的 20 年里，它已成为现代 Python 数据栈中最重要的工具之一。虽然 IPython 本身不提供任何计算或数据分析工具，但它专为交互式计算和软件开发工作而设计。它鼓励一种*执行-探索*的工作流程，而不是许多其他编程语言典型的*编辑-编译-运行*工作流程。它还提供了对操作系统 shell 和文件系统的集成访问；这在许多情况下减少了在终端窗口和 Python 会话之间切换的需要。由于数据分析编码的大部分工作涉及探索、试错和迭代，IPython 可以帮助你更快地完成工作。

2014 年，Fernando 和 IPython 团队宣布了[Jupyter 项目](https://jupyter.org)，这是一个更广泛的倡议，旨在设计与语言无关的交互式计算工具。IPython web notebook 变成了 Jupyter notebook，现在支持超过 40 种编程语言。IPython 系统现在可以作为*内核*（一种编程语言模式）与 Jupyter 一起使用 Python。

IPython 本身已成为更广泛的 Jupyter 开源项目的一个组成部分，该项目为交互式和探索性计算提供了高效的环境。其最古老和最简单的“模式”是一个增强的 Python shell，旨在加速 Python 代码的编写、测试和调试。你也可以通过 Jupyter notebook 使用 IPython 系统。

Jupyter notebook 系统还允许你使用 Markdown 和 HTML 编写内容，为你提供了一种创建包含代码和文本的富文本文档的方法。

我个人在 Python 工作中经常使用 IPython 和 Jupyter，无论是运行、调试还是测试代码。

在[GitHub 上的配套书籍材料](https://github.com/wesm/pydata-book)中，你会发现包含每章所有代码示例的 Jupyter notebook。如果你所在的地区无法访问 GitHub，你可以[尝试 Gitee 上的镜像](https://gitee.com/wesmckinn/pydata-book)。

### SciPy

[SciPy](https://scipy.org)是一系列软件包的集合，解决了科学计算中的许多基础性问题。以下是其各个模块中包含的一些工具：

`scipy.integrate`

数值积分例程和微分方程求解器

`scipy.linalg`

线性代数例程和矩阵分解，扩展了`numpy.linalg`提供的功能

`scipy.optimize`

函数优化器（最小化器）和求根算法




`scipy.signal`

信号处理工具

`scipy.sparse`

稀疏矩阵与稀疏线性系统求解器

`scipy.special`

对 SPECFUN 的封装，这是一个实现了许多常用数学函数（如`gamma`函数）的 FORTRAN 库

`scipy.stats`

标准连续与离散概率分布（密度函数、采样器、连续分布函数）、各种统计检验以及更多描述性统计

NumPy 和 SciPy 共同为许多传统科学计算应用提供了相当完整且成熟的计算基础。

### scikit-learn

自 2007 年项目启动以来，[scikit-learn](https://scikit-learn.org)已成为 Python 程序员首选的通用机器学习工具包。截至本文撰写时，已有超过两千名不同的个人为该项目贡献了代码。它包含用于以下模型的子模块：

*   分类：SVM、最近邻、随机森林、逻辑回归等。

*   回归：Lasso、岭回归等。

*   聚类：*k*-均值、谱聚类等。

*   降维：PCA、特征选择、矩阵分解等。

*   模型选择：网格搜索、交叉验证、评估指标

*   预处理：特征提取、归一化

与 pandas、statsmodels 和 IPython 一起，scikit-learn 对于使 Python 成为高效的数据科学编程语言至关重要。虽然我无法在本书中包含 scikit-learn 的全面指南，但我将简要介绍其一些模型以及如何与本书中介绍的其他工具配合使用。

## statsmodels

[statsmodels](https://statsmodels.org)是一个统计分析包，其雏形源于斯坦福大学统计学教授 Jonathan Taylor 的工作，他实现了 R 编程语言中流行的许多回归分析模型。Skipper Seabold 和 Josef Perktold 于 2010 年正式创建了新的 statsmodels 项目，此后该项目已发展到拥有大量活跃用户和贡献者的规模。Nathaniel Smith 开发了 Patsy 项目，它为 statsmodels 提供了一个受 R 公式系统启发的公式或模型规范框架。

与 scikit-learn 相比，statsmodels 包含用于经典（主要是频率学派）统计和计量经济学的算法。这包括以下子模块：

*   回归模型：线性回归、广义线性模型、稳健线性模型、线性混合效应模型等。

*   方差分析（ANOVA）

*   时间序列分析：AR、ARMA、ARIMA、VAR 及其他模型

*   非参数方法：核密度估计、核回归

*   统计模型结果的可视化

statsmodels 更侧重于统计推断，为参数提供不确定性估计和*p*值。相比之下，scikit-learn 更侧重于预测。

与 scikit-learn 一样，我将简要介绍 statsmodels 以及如何将其与 NumPy 和 pandas 配合使用。

### 其他软件包

在 2022 年，还有许多其他 Python 库可能在关于数据科学的书籍中被讨论。这包括一些较新的项目，如 TensorFlow 或 PyTorch，它们在机器学习或人工智能工作中已变得流行。既然现在有其他书籍更专注于这些项目，我建议使用本书来建立通用 Python 数据处理的基础。然后，您应该能够很好地准备转向更高级的资源，这些资源可能假设您具备一定的专业知识水平。

## 1.4 安装与设置

由于每个人使用 Python 的应用场景不同，因此没有单一的解决方案来设置 Python 和获取必要的附加软件包。许多读者可能没有一个完整的 Python 开发环境来跟随本书学习，因此这里我将为每个操作系统提供详细的设置说明。我将使用 Miniconda，这是 conda 包管理器的最小化安装版本，以及[conda-forge](https://conda-forge.org)，这是一个基于 conda 的社区维护的软件发行版。本书通篇使用 Python 3.10，但如果您在未来阅读，欢迎您安装更新版本的 Python。

如果由于某种原因，当您阅读本书时这些说明已经过时，您可以查看[本书的网站](https://wesmckinney.com/book)，我将努力保持其更新最新的安装说明。

### Windows 上的 Miniconda

要在 Windows 上开始，请从[*https://conda.io*](https://conda.io)下载适用于最新 Python 版本（目前是 3.9）的 Miniconda 安装程序。我建议遵循 conda 网站上提供的 Windows 安装说明，这些说明在本书出版到您阅读期间可能已经更改。大多数人会选择 64 位版本，但如果它无法在您的 Windows 机器上运行，您可以改为安装 32 位版本。

当提示您是仅为当前用户安装还是为系统上的所有用户安装时，请选择最适合您的选项。仅为当前用户安装足以跟随本书学习。它还会询问您是否要将 Miniconda 添加到系统 PATH 环境变量中。如果您选择此项（我通常会这样做），那么此 Miniconda 安装可能会覆盖您已安装的其他 Python 版本。如果您不选择，那么您需要使用安装的 Windows 开始菜单快捷方式才能使用此 Miniconda。此开始菜单项可能名为“Anaconda3 (64-bit)”。

我将假设您没有将 Miniconda 添加到系统 PATH 中。要验证配置是否正确，请在开始菜单的“Anaconda3 (64-bit)”下打开“Anaconda Prompt (Miniconda3)”条目。然后尝试通过输入`python`启动 Python 解释器。您应该会看到类似这样的消息：

```
(base) C:\Users\Wes>python
Python 3.9 [MSC v.1916 64 bit (AMD64)] :: Anaconda, Inc. on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要退出 Python shell，请输入`exit()`并按回车键。

### GNU/Linux

Linux 的细节会因您的 Linux 发行版类型而略有不同，但这里我提供了适用于 Debian、Ubuntu、CentOS 和 Fedora 等发行版的详细信息。设置与 macOS 类似，只是 Miniconda 的安装方式不同。大多数读者会希望下载默认的 64 位安装文件，该文件适用于 x86 架构（但未来可能会有更多用户使用基于 aarch64 的 Linux 机器）。安装程序是一个必须在终端中执行的 shell 脚本。然后您将获得一个名为*Miniconda3-latest-Linux-x86_64.sh*的文件。要安装它，请使用`bash`执行此脚本：

```
$ bash Miniconda3-latest-Linux-x86_64.sh
```

> **注意**
>
> 一些 Linux 发行版在其包管理器中包含了所有必需的 Python 包（尽管在某些情况下是过时的版本），可以使用 apt 等工具安装。这里描述的设置使用 Miniconda，因为它既易于跨发行版重现，也更容易将软件包升级到最新版本。

您将可以选择将 Miniconda 文件放置在何处。我建议将文件安装在主目录的默认位置；例如，*/home/$USER/miniconda*（当然，使用您的用户名）。

安装程序会询问您是否希望修改 shell 脚本以自动激活 Miniconda。我建议这样做（选择“是”），以方便起见。

完成安装后，启动一个新的终端进程，并验证您是否已获取新的 Miniconda 安装：

```
(base) $ python
Python 3.9 | (main) [GCC 10.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```




要退出 Python shell，输入 `exit()` 并按回车键，或按 Ctrl-D。

### 在 macOS 上安装 Miniconda

下载 macOS 版 Miniconda 安装程序。对于 2020 年及之后发布的基于 Apple Silicon 的 macOS 电脑，文件名应类似于 `Miniconda3-latest-MacOSX-arm64.sh`；对于 2020 年之前发布的基于 Intel 的 Mac，则应为 `Miniconda3-latest-MacOSX-x86_64.sh`。在 macOS 中打开终端应用程序，然后使用 `bash` 执行安装程序（很可能位于你的 `Downloads` 目录中）进行安装：

```
$ bash $HOME/Downloads/Miniconda3-latest-MacOSX-arm64.sh
```

安装程序运行时，默认会自动在你的默认 shell 环境和默认 shell 配置文件中配置 Miniconda。该配置文件通常位于 `/Users/$USER/.zshrc`。我建议允许它这样做；如果你不想让安装程序修改你的默认 shell 环境，则需要查阅 Miniconda 文档才能继续。

要验证一切是否正常工作，请尝试在系统 shell 中启动 Python（打开终端应用程序以获取命令提示符）：

```
$ python
Python 3.9 (main) [Clang 12.0.1 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要退出 shell，请按 Ctrl-D 或输入 `exit()` 并按回车键。

### 安装必要的软件包

现在我们已经在你的系统上设置了 Miniconda，是时候安装本书中将要使用的主要软件包了。第一步是通过在 shell 中运行以下命令，将 `conda-forge` 配置为你的默认软件包通道：

```
(base) $ conda config --add channels conda-forge
(base) $ conda config --set channel_priority strict
```

现在，我们将使用 `conda create` 命令创建一个新的 conda “环境”，并指定使用 Python 3.10：

```
(base) $ conda create -y -n pydata-book python=3.10
```

安装完成后，使用 `conda activate` 激活该环境：

```
(base) $ conda activate pydata-book
(pydata-book) $
```

**注意**

每次打开新终端时，都需要使用 `conda activate` 来激活你的环境。你可以随时在终端中运行 `conda info` 来查看有关活动 conda 环境的信息。

现在，我们将使用 `conda install` 安装本书中贯穿使用的核心软件包（及其依赖项）：

```
(pydata-book) $ conda install -y pandas jupyter matplotlib
```

我们还将使用一些其他软件包，但这些可以在需要时再安装。安装软件包有两种方式：使用 `conda install` 和使用 `pip install`。在使用 Miniconda 时，应始终优先使用 `conda install`，但有些软件包在 conda 中不可用，因此如果 `conda install $package_name` 失败，请尝试 `pip install $package_name`。

**注意**

如果你想安装本书其余部分中使用的所有软件包，可以现在运行以下命令：

```
conda install lxml beautifulsoup4 html5lib openpyxl \
               requests sqlalchemy seaborn scipy statsmodels \
               patsy scikit-learn pyarrow pytables numba
```

在 Windows 上，请用脱字符 `^` 替换 Linux 和 macOS 上使用的行继续符 `\`。

你可以使用 `conda update` 命令来更新软件包：

```
conda update package_name
```

`pip` 也支持使用 `--upgrade` 标志进行升级：

```
pip install --upgrade package_name
```

在本书中，你将有多次机会尝试这些命令。

**注意**

虽然你可以同时使用 `conda` 和 `pip` 来安装软件包，但应避免使用 `pip` 更新最初通过 `conda` 安装的软件包（反之亦然），因为这样做可能导致环境问题。我建议尽可能坚持使用 `conda`，仅在 `conda install` 无法安装的软件包上才回退使用 `pip`。

### 集成开发环境和文本编辑器

当被问及我的标准开发环境时，我几乎总是说“IPython 加上一个文本编辑器”。我通常编写程序，并在 IPython 或 Jupyter notebook 中迭代测试和调试每个部分。能够交互式地处理数据并直观地验证特定的数据操作是否正确也非常有用。像 `pandas` 和 `NumPy` 这样的库被设计为在 shell 中高效使用。

然而，在构建软件时，一些用户可能更喜欢使用功能更丰富的集成开发环境（IDE），而不是像 Emacs 或 Vim 这样开箱即提供更简约环境的编辑器。以下是一些你可以探索的选择：

*   PyDev（免费），一个基于 Eclipse 平台构建的 IDE

*   JetBrains 的 PyCharm（商业用户需订阅，开源开发者免费）

*   Visual Studio 的 Python 工具（适用于 Windows 用户）

*   Spyder（免费），一个目前随 Anaconda 一起分发的 IDE

*   Komodo IDE（商业软件）

由于 Python 的流行，大多数文本编辑器，如 VS Code 和 Sublime Text 2，都具有出色的 Python 支持。

## 1.5 社区和会议

除了互联网搜索，各种与科学和数据相关的 Python 邮件列表通常很有帮助，并且对问题响应迅速。以下是一些值得关注的：

*   pydata：一个关于 Python 数据分析和 `pandas` 相关问题的 Google Group 列表

*   pystatsmodels：用于 `statsmodels` 或 `pandas` 相关问题

*   `scikit-learn` 的邮件列表（`scikit-learn@python.org`）以及通常的 Python 机器学习

*   numpy-discussion：用于 `NumPy` 相关问题

*   scipy-user：用于一般的 `SciPy` 或科学 Python 问题

我特意没有发布这些列表的 URL，以防它们发生变化。通过互联网搜索可以轻松找到它们。

每年，世界各地都会为 Python 程序员举办许多会议。如果你想与志同道合的其他 Python 程序员建立联系，我鼓励你探索参加一次会议（如果可能的话）。许多会议为无法负担入场费或前往会议费用的人提供经济支持。以下是一些值得考虑的会议：

*   PyCon 和 EuroPython：分别是北美和欧洲两个主要的通用 Python 会议

*   SciPy 和 EuroSciPy：分别是北美和欧洲以科学计算为导向的会议

*   PyData：一系列面向数据科学和数据分析用例的区域性会议

*   国际和区域性 PyCon 会议（完整列表请参见 [`pycon.org`](https://pycon.org)）

## 1.6 本书导航

如果你以前从未用 Python 编程过，你会希望花一些时间阅读第 2 章和第 3 章，我在其中放置了关于 Python 语言特性以及 IPython shell 和 Jupyter notebook 的精简教程。这些是本书其余部分的先决知识。如果你已经有 Python 经验，你可以选择略读或跳过这些章节。

接下来，我简要介绍了 `NumPy` 的关键特性，将更高级的 `NumPy` 用法留到附录 A。然后，我介绍了 `pandas`，并将本书的其余部分用于应用 `pandas`、`NumPy` 和 `matplotlib`（用于可视化）的数据分析主题。我以增量方式组织了材料，尽管章节之间偶尔会有一些轻微的交叉，少数情况下会使用尚未介绍的概念。

虽然读者可能有许多不同的最终目标，但所需的任务通常可以归为几个不同的大类：

与外部世界交互

读取和写入各种文件格式和数据存储

数据准备

清洗、整理、合并、规范化、重塑、切片、切块和转换数据以进行分析

数据转换



对数据集组应用数学和统计操作以生成新数据集（例如，按分组变量聚合大型表格）

建模与计算

将你的数据连接到统计模型、机器学习算法或其他计算工具

展示

创建交互式或静态的图形可视化或文本摘要

### 代码示例

本书中的大多数代码示例都展示了输入和输出，就像在 IPython shell 或 Jupyter notebooks 中执行时一样：

```
In [5]: 代码示例
Out[5]: 输出
```

当你看到这样的代码示例时，其意图是让你在编码环境的 `In` 块中输入示例代码，并通过按 Enter 键（或在 Jupyter 中按 Shift-Enter）来执行它。你应该会看到与 `Out` 块中显示的类似输出。

我在本书中更改了 NumPy 和 pandas 的默认控制台输出设置，以提高可读性和简洁性。例如，你可能会看到数值数据打印出更多位数的精度。为了与书中显示的输出完全匹配，你可以在运行代码示例之前执行以下 Python 代码：

```
import numpy as np
import pandas as pd
pd.options.display.max_columns = 20
pd.options.display.max_rows = 20
pd.options.display.max_colwidth = 80
np.set_printoptions(precision=4, suppress=True)
```

### 示例数据

各章示例的数据集托管在 [GitHub 仓库](https://github.com/wesm/pydata-book)（如果你无法访问 GitHub，也可以使用 [Gitee 镜像](https://gitee.com/wesmckinn/pydata-book)）。你可以通过在命令行上使用 Git 版本控制系统，或从网站下载仓库的 zip 文件来下载这些数据。如果遇到问题，请访问 [本书网站](https://wesmckinney.com/book) 获取有关获取本书材料的最新说明。

如果你下载了包含示例数据集的 zip 文件，则必须先将 zip 文件的内容完全解压到一个目录中，然后在终端中导航到该目录，再继续运行本书的代码示例：

```
$ pwd
/home/wesm/book-materials

$ ls
appa.ipynb  ch05.ipynb  ch09.ipynb  ch13.ipynb  README.md
ch02.ipynb  ch06.ipynb  ch10.ipynb  COPYING     requirements.txt
ch03.ipynb  ch07.ipynb  ch11.ipynb  datasets
ch04.ipynb  ch08.ipynb  ch12.ipynb  examples
```

我已尽一切努力确保 GitHub 仓库包含重现示例所需的一切，但我可能犯了一些错误或有所遗漏。如果是这样，请给我发电子邮件：`book@wesmckinney.com`。报告书中错误的最佳方式是在 [O'Reilly 网站的勘误页面](https://oreil.ly/kmhmQ) 上。

### 导入约定

Python 社区为常用模块采用了一些命名约定：

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
import statsmodels as sm
```

这意味着当你看到 `np.arange` 时，这是对 NumPy 中 `arange` 函数的引用。这样做是因为在 Python 软件开发中，从像 NumPy 这样的大型包中导入所有内容（`from numpy import *`）被认为是不良实践。

# 第 2 章 Python 语言基础、IPython 和 Jupyter Notebooks

当我在 2011 年和 2012 年撰写本书第一版时，可用于学习在 Python 中进行数据分析的资源较少。这在一定程度上是一个鸡生蛋、蛋生鸡的问题；我们现在认为理所当然的许多库，如 pandas、scikit-learn 和 statsmodels，在当时都相对不成熟。如今在 2022 年，关于数据科学、数据分析和机器学习的文献日益增多，补充了之前面向计算科学家、物理学家和其他研究领域专业人士的通用科学计算著作。还有许多关于学习 Python 编程语言本身和成为高效软件工程师的优秀书籍。

由于本书旨在作为在 Python 中处理数据的入门读物，我认为从数据处理的角度，对 Python 内置数据结构和库的一些最重要特性进行一个独立的概述是有价值的。因此，我将在本章和 第 3 章 中只提供大致足够的信息，使你能够跟上本书其余部分的内容。

本书大部分内容侧重于基于表格的分析和数据准备工具，用于处理足够小以适合个人计算机的数据集。要使用这些工具，你有时必须进行一些数据整理，将杂乱的数据整理成更整齐的表格（或*结构化*）形式。幸运的是，Python 是进行这项工作的理想语言。你对 Python 语言及其内置数据类型的熟练程度越高，你就越容易为分析准备新的数据集。

本书中的一些工具最好通过实时的 IPython 或 Jupyter 会话来探索。一旦你学会了如何启动 IPython 和 Jupyter，我建议你跟着示例操作，这样你就可以进行实验并尝试不同的事情。与任何基于键盘的控制台环境一样，熟悉常用命令也是学习曲线的一部分。

> **注意**
> 本章未涵盖一些 Python 入门概念，如类和面向对象编程，这些概念在你涉足 Python 数据分析时可能会发现有用。

为了加深你的 Python 语言知识，我建议你用 [官方 Python 教程](http://docs.python.org) 补充本章内容，并可能参考许多关于通用 Python 编程的优秀书籍之一。以下是一些建议供你入门：

*   *Python Cookbook*，第三版，作者 David Beazley 和 Brian K. Jones (O’Reilly)

*   *Fluent Python*，作者 Luciano Ramalho (O’Reilly)

*   *Effective Python*，第二版，作者 Brett Slatkin (Addison-Wesley)

## 2.1 Python 解释器

Python 是一种*解释型*语言。Python 解释器通过一次执行一条语句来运行程序。标准的交互式 Python 解释器可以在命令行上使用 `python` 命令调用：

```
$ python
Python 3.10.4 | packaged by conda-forge | (main, Mar 24 2022, 17:38:57)
[GCC 10.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> a = 5
>>> print(a)
5
```

你看到的 `>>>` 是*提示符*，之后你将输入代码表达式。要退出 Python 解释器，你可以输入 `exit()` 或按 Ctrl-D（仅在 Linux 和 macOS 上有效）。

运行 Python 程序就像调用 `python` 并将一个 *.py* 文件作为其第一个参数一样简单。假设我们创建了包含以下内容的 *hello_world.py*：

```
print("Hello world")
```

你可以通过执行以下命令来运行它（*hello_world.py* 文件必须在你当前的工作终端目录中）：

```
$ python hello_world.py
Hello world
```

虽然一些 Python 程序员以这种方式执行他们所有的 Python 代码，但从事数据分析或科学计算的人会使用 IPython（一个增强的 Python 解释器）或 Jupyter notebooks（最初在 IPython 项目中创建的基于 Web 的代码笔记本）。我在本章中介绍了如何使用 IPython 和 Jupyter，并在 附录 A 中更深入地探讨了 IPython 的功能。当你使用 `%run` 命令时，IPython 会在同一进程中执行指定文件中的代码，使你能够在完成后交互式地探索结果：

```
$ ipython
Python 3.10.4 | packaged by conda-forge | (main, Mar 24 2022, 17:38:57)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.31.1 -- An enhanced Interactive Python. Type '?' for help.

In [1]: %run hello_world.py
Hello world

In [2]:
```



默认的 IPython 提示符采用带编号的 `In [2]:` 样式，这与标准的 `>>>` 提示符不同。

## 2.2 IPython 基础

在本节中，我将带你快速上手 IPython shell 和 Jupyter notebook，并介绍一些基本概念。

### 运行 IPython Shell

你可以在命令行中像启动标准 Python 解释器一样启动 IPython shell，只需使用 `ipython` 命令：

```
$ ipython
Python 3.10.4 | packaged by conda-forge | (main, Mar 24 2022, 17:38:57)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.31.1 -- An enhanced Interactive Python. Type '?' for help.

In [1]: a = 5

In [2]: a
Out[2]: 5
```

你可以通过输入任意 Python 语句并按回车键（或 Enter 键）来执行它们。当你在 IPython 中只输入一个变量名时，它会显示该对象的字符串表示形式：

```
In [5]: import numpy as np

In [6]: data = [np.random.standard_normal() for i in range(7)]

In [7]: data
Out[7]: 
[-0.20470765948471295,
 0.47894333805754824,
 -0.5194387150567381,
 -0.55573030434749,
 1.9657805725027142,
 1.3934058329729904,
 0.09290787674371767]
```

前两行是 Python 代码语句；第二条语句创建了一个名为 `data` 的变量，它引用一个新创建的 Python 列表。最后一行在控制台中打印了 `data` 的值。

许多 Python 对象会被格式化得更易读，即进行 *美化打印*，这与使用 `print` 进行普通打印不同。如果你在标准 Python 解释器中打印上面的 `data` 变量，可读性会差很多：

```
>>> import numpy as np
>>> data = [np.random.standard_normal() for i in range(7)]
>>> print(data)
>>> data
[-0.5767699931966723, -0.1010317773535111, -1.7841005313329152,
-1.524392126408841, 0.22191374220117385, -1.9835710588082562,
-1.6081963964963528]
```

IPython 还提供了执行任意代码块（通过一种略显高级的复制粘贴方式）和整个 Python 脚本的功能。你也可以使用 Jupyter notebook 来处理更大的代码块，我们很快就会看到。

### 运行 Jupyter Notebook

Jupyter 项目的主要组件之一是 *notebook*，这是一种用于代码、文本（包括 Markdown）、数据可视化和其他输出的交互式文档。Jupyter notebook 与 *内核* 交互，这些内核是针对不同编程语言的 Jupyter 交互式计算协议的具体实现。Python Jupyter 内核使用 IPython 系统作为其底层行为。

要启动 Jupyter，请在终端中运行命令 `jupyter notebook`：

```
$ jupyter notebook
[I 15:20:52.739 NotebookApp] Serving notebooks from local directory:
/home/wesm/code/pydata-book
[I 15:20:52.739 NotebookApp] 0 active kernels
[I 15:20:52.739 NotebookApp] The Jupyter Notebook is running at:
http://localhost:8888/?token=0a77b52fefe52ab83e3c35dff8de121e4bb443a63f2d...
[I 15:20:52.740 NotebookApp] Use Control-C to stop this server and shut down
all kernels (twice to skip confirmation).
Created new window in existing browser session.
    To access the notebook, open this file in a browser:
        file:///home/wesm/.local/share/jupyter/runtime/nbserver-185259-open.xhtml
    Or copy and paste one of these URLs:
        http://localhost:8888/?token=0a77b52fefe52ab83e3c35dff8de121e4...
     or http://127.0.0.1:8888/?token=0a77b52fefe52ab83e3c35dff8de121e4...
```

在许多平台上，Jupyter 会自动在你的默认 Web 浏览器中打开（除非你使用 `--no-browser` 选项启动它）。否则，你可以导航到启动 notebook 时打印的 HTTP 地址，这里是 `http://localhost:8888/?token=0a77b52fefe52ab83e3c35dff8de121e4bb443a63f2d3055`。参见 图 2-1 了解其在 Google Chrome 中的样子。

> **注意**
> 许多人将 Jupyter 用作本地计算环境，但它也可以部署在服务器上并远程访问。我不会在此处介绍这些细节，但如果这与你的需求相关，我鼓励你在网上探索这个主题。

![Jupyter notebook 着陆页](img/pda3_0201.png)

*图 2-1. Jupyter notebook 着陆页*

要创建一个新的 notebook，请单击 New 按钮并选择 “Python 3” 选项。你应该会看到类似 图 2-2 的内容。如果这是你第一次使用，尝试单击空的代码 “单元格” 并输入一行 Python 代码。然后按 Shift-Enter 执行它。

![Jupyter 新 notebook 视图](img/pda3_0202.png)

*图 2-2. Jupyter 新 notebook 视图*

当你保存 notebook（参见 notebook 文件菜单下的 “Save and Checkpoint”）时，它会创建一个扩展名为 `.ipynb` 的文件。这是一种自包含的文件格式，包含当前 notebook 中的所有内容（包括任何已计算的代码输出）。其他 Jupyter 用户可以加载和编辑这些文件。

要重命名一个打开的 notebook，请单击页面顶部的 notebook 标题，输入新标题，完成后按 Enter 键。

要加载一个现有的 notebook，请将文件放在你启动 notebook 进程的同一目录中（或其子文件夹中），然后从着陆页单击其名称。你可以尝试使用我 GitHub 上 `wesm/pydata-book` 仓库中的 notebook。参见 图 2-3。

当你想要关闭一个 notebook 时，请单击文件菜单并选择 “Close and Halt”。如果你只是关闭浏览器标签页，与该 notebook 关联的 Python 进程将在后台继续运行。

虽然 Jupyter notebook 可能感觉与 IPython shell 是不同的体验，但本章中几乎所有的命令和工具都可以在任一环境中使用。

![Jupyter 现有 notebook 示例视图](img/pda3_0203.png)

*图 2-3. Jupyter 现有 notebook 示例视图*

### Tab 补全

表面上看，IPython shell 像是标准终端 Python 解释器（通过 `python` 调用）的一个外观不同的版本。与标准 Python shell 相比，一个主要的改进是 *Tab 补全*，这在许多 IDE 或其他交互式计算分析环境中都能找到。在 shell 中输入表达式时，按 Tab 键会搜索命名空间中与你已输入字符匹配的任何变量（对象、函数等），并在一个方便的下拉菜单中显示结果：

```
In [1]: an_apple = 27

In [2]: an_example = 42

In [3]: an<Tab>
an_apple   an_example  any
```

在这个例子中，请注意 IPython 显示了我定义的两个变量，以及内置函数 `any`。此外，你也可以在输入句点后补全任何对象的方法和属性：

```
In [3]: b = [1, 2, 3]

In [4]: b.<Tab>
append()  count()   insert()  reverse()
clear()   extend()  pop()     sort()
copy()    index()   remove()
```

对于模块也是如此：

```
In [1]: import datetime

In [2]: datetime.<Tab>
date          MAXYEAR       timedelta
datetime      MINYEAR       timezone
datetime_CAPI time          tzinfo
```

> **注意**
> 请注意，IPython 默认隐藏以单下划线开头的方法和属性，例如魔术方法和内部的 “私有” 方法和属性，以避免显示混乱（并让新手用户感到困惑！）。这些也可以通过 Tab 补全，但你必须先输入一个下划线才能看到它们。如果你希望在 Tab 补全中始终看到此类方法，可以在 IPython 配置中更改此设置。请参阅 [IPython 文档](https://ipython.readthedocs.io) 了解如何操作。

Tab 补全在搜索交互式命名空间和补全对象或模块属性之外的许多上下文中也有效。当输入任何看起来像文件路径的内容时（即使在 Python 字符串中），按 Tab 键会补全你计算机文件系统中与你输入内容匹配的任何内容。



结合`%run`命令（参见"%run 命令"），此功能可以为你节省大量击键操作。

Tab 补全节省时间的另一个领域是函数关键字参数（包括`=`符号！）的补全。参见图 2-4。

![](img/pda3_0204.png)

#### 图 2-4. 在 Jupyter notebook 中自动补全函数关键字

我们稍后会更详细地探讨函数。

### 内省

在变量前或后使用问号（`?`）将显示关于该对象的一些通用信息：

```
In [1]: b = [1, 2, 3]

In [2]: b?
Type:        list
String form: [1, 2, 3]
Length:      3
Docstring:
Built-in mutable sequence.

If no argument is given, the constructor creates a new empty list.
The argument must be an iterable if specified.

In [3]: print?
Docstring:
print(value, ..., sep=' ', end='\n', file=sys.stdout, flush=False)

Prints the values to a stream, or to sys.stdout by default.
Optional keyword arguments:
file:  a file-like object (stream); defaults to the current sys.stdout.
sep:   string inserted between values, default a space.
end:   string appended after the last value, default a newline.
flush: whether to forcibly flush the stream.
Type:      builtin_function_or_method
```

这被称为*对象内省*。如果对象是函数或实例方法，并且定义了文档字符串，它也会被显示出来。假设我们编写了以下函数（你可以在 IPython 或 Jupyter 中重现）：

```
def add_numbers(a, b):
    """
    Add two numbers together

    Returns
    -------
    the_sum : type of arguments
    """
    return a + b
```

然后使用`?`会显示文档字符串：

```
In [6]: add_numbers?
Signature: add_numbers(a, b)
Docstring:
Add two numbers together
Returns
-------
the_sum : type of arguments
File:      <ipython-input-9-6a548a216e27>
Type:      function
```

`?`还有一个最终用途，即以类似于标准 Unix 或 Windows 命令行的方式搜索 IPython 命名空间。将一些字符与通配符（`*`）组合将显示所有匹配通配符表达式的名称。例如，我们可以获取顶级 NumPy 命名空间中所有包含`load`的函数列表：

```
In [9]: import numpy as np

In [10]: np.*load*?
np.__loader__
np.load
np.loads
np.loadtxt
```

## 2.3 Python 语言基础

在本节中，我将概述 Python 编程的基本概念和语言机制。在下一章中，我将更详细地介绍 Python 数据结构、函数和其他内置工具。

### 语言语义

Python 语言设计的特点在于其强调可读性、简洁性和明确性。有些人甚至将其比作“可执行的伪代码”。

#### 缩进，而非花括号

Python 使用空白字符（制表符或空格）来构建代码，而不是像许多其他语言（如 R、C++、Java 和 Perl）那样使用花括号。考虑一个排序算法中的`for`循环：

```
for x in array:
    if x < pivot:
        less.append(x)
    else:
        greater.append(x)
```

冒号表示缩进代码块的开始，之后所有代码必须缩进相同的量，直到代码块结束。

无论你喜欢与否，显著的空白字符对 Python 程序员来说都是一个事实。虽然一开始可能看起来很陌生，但希望你能逐渐习惯它。

##### 注意

我强烈建议使用*四个空格*作为默认缩进，并用四个空格替换制表符。许多文本编辑器都有一个设置，可以自动将制表符替换为空格（请这样做！）。IPython 和 Jupyter notebooks 会在冒号后的新行自动插入四个空格，并用四个空格替换制表符。

正如你现在所看到的，Python 语句也不需要用分号结尾。但是，分号可以用来分隔单行上的多个语句：

```
a = 5; b = 6; c = 7
```

在 Python 中，将多个语句放在一行通常是不鼓励的，因为它会降低代码的可读性。

#### 一切都是对象

Python 语言的一个重要特征是其*对象模型*的一致性。每个数字、字符串、数据结构、函数、类、模块等等，在 Python 解释器中都存在于自己的“盒子”中，这被称为*Python 对象*。每个对象都有一个关联的*类型*（例如，*整数*、*字符串*或*函数*）和内部数据。在实践中，这使得语言非常灵活，因为即使是函数也可以像任何其他对象一样被对待。

#### 注释

任何以井号（`#`）开头的文本都会被 Python 解释器忽略。这通常用于向代码添加注释。有时你可能也想排除某些代码块而不删除它们。一个解决方案是*注释掉*代码：

```
results = []
for line in file_handle:
    # keep the empty lines for now
    # if len(line) == 0:
    #   continue
    results.append(line.replace("foo", "bar"))
```

注释也可以出现在一行可执行代码之后。虽然一些程序员更喜欢将注释放在特定代码行的前面，但有时这也很有用：

```
print("Reached this line")  # Simple status report
```

#### 函数和对象方法调用

你使用括号调用函数，并传递零个或多个参数，可选地将返回值赋给一个变量：

```
result = f(x, y, z)
g()
```

Python 中几乎每个对象都有附加的函数，称为*方法*，这些方法可以访问对象的内部内容。你可以使用以下语法调用它们：

```
obj.some_method(x, y, z)
```

函数可以接受*位置*参数和*关键字*参数：

```
result = f(a, b, c, d=5, e="foo")
```

我们稍后会更详细地探讨这一点。

#### 变量和参数传递

在 Python 中赋值一个变量（或*名称*）时，你是在创建一个对等号右侧所示对象的*引用*。实际上，考虑一个整数列表：

```
In [8]: a = [1, 2, 3]
```

假设我们将`a`赋值给一个新变量`b`：

```
In [9]: b = a

In [10]: b
Out[10]: [1, 2, 3]
```

在某些语言中，`b`的赋值会导致数据`[1, 2, 3]`被复制。在 Python 中，`a`和`b`实际上现在指向同一个对象，即原始列表`[1, 2, 3]`（参见图 2-5 的示意图）。你可以通过向`a`追加一个元素然后检查`b`来证明这一点：

```
In [11]: a.append(4)

In [12]: b
Out[12]: [1, 2, 3, 4]
```

![](img/pda3_0205.png)

##### 图 2-5. 同一对象的两个引用

理解 Python 中引用的语义，以及数据何时、如何以及为何被复制，在你使用 Python 处理较大数据集时尤为重要。

##### 注意

赋值也被称为*绑定*，因为我们将一个名称绑定到一个对象。已被赋值的变量名有时也被称为绑定变量。

当你将对象作为参数传递给函数时，会创建新的局部变量来引用原始对象，而不会进行任何复制。如果你在函数内部将一个新对象绑定到一个变量，这不会覆盖函数外部“作用域”（“父作用域”）中同名的变量。因此，可以更改可变参数的内部内容。假设我们有以下函数：

```
In [13]: def append_element(some_list, element):
   ....:     some_list.append(element)
```

那么我们有：

```
In [14]: data = [1, 2, 3]

In [15]: append_element(data, 4)

In [16]: data
Out[16]: [1, 2, 3, 4]
```

#### 动态引用，强类型

Python 中的变量没有固有的类型与之关联；一个变量可以通过简单的赋值指向不同类型的对象。以下操作没有问题：



```
In [17]: a = 5

In [18]: type(a)
Out[18]: int

In [19]: a = "foo"

In [20]: type(a)
Out[20]: str
```

`变量`是特定命名空间中对象的名称；类型信息存储在对象本身。一些观察者可能草率地得出结论，认为 Python 不是一种“类型语言”。这是不正确的；请看这个例子：

```
In [21]: "5" + 5
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-21-7fe5aa79f268> in <module>
----> 1 "5" + 5
TypeError: can only concatenate str (not "int") to str
```

在某些语言中，字符串`'5'`可能会被隐式转换（或*强制转换*）为整数，从而得到 10。在其他语言中，整数`5`可能会被强制转换为字符串，得到连接后的字符串`'55'`。在 Python 中，这种隐式转换是不允许的。在这方面，我们说 Python 是一种*强类型*语言，这意味着每个对象都有一个特定的类型（或*类*），隐式转换只会在某些允许的情况下发生，例如：

```
In [22]: a = 4.5

In [23]: b = 2

#### 字符串格式化，稍后介绍
In [24]: print(f"a is {type(a)}, b is {type(b)}")
a is <class 'float'>, b is <class 'int'>

In [25]: a / b
Out[25]: 2.25
```

这里，即使`b`是一个整数，在进行除法运算时，它也会被隐式转换为浮点数。

了解对象的类型很重要，能够编写处理多种不同输入的函数也很有用。你可以使用`isinstance`函数检查一个对象是否是特定类型的实例：

```
In [26]: a = 5

In [27]: isinstance(a, int)
Out[27]: True
```

如果你想检查一个对象的类型是否是元组中包含的类型之一，`isinstance`可以接受一个类型元组：

```
In [28]: a = 5; b = 4.5

In [29]: isinstance(a, (int, float))
Out[29]: True

In [30]: isinstance(b, (int, float))
Out[30]: True
```

#### 属性和方法

Python 中的对象通常既有属性（存储在对象“内部”的其他 Python 对象），也有方法（与对象关联的函数，可以访问对象的内部数据）。两者都通过语法`obj.attribute_name`访问：

```
In [1]: a = "foo"

In [2]: a.<Press Tab>
capitalize() index()        isspace()      removesuffix()  startswith()
casefold()   isprintable()  istitle()      replace()       strip()
center()     isalnum()      isupper()      rfind()         swapcase()
count()      isalpha()      join()         rindex()        title()
encode()     isascii()      ljust()        rjust()         translate()
endswith()   isdecimal()    lower()        rpartition()
expandtabs() isdigit()      lstrip()       rsplit()
find()       isidentifier() maketrans()    rstrip()
format()     islower()      partition()    split()
format_map() isnumeric()    removeprefix() splitlines()
```

属性和方法也可以通过`getattr`函数按名称访问：

```
In [32]: getattr(a, "split")
Out[32]: <function str.split(sep=None, maxsplit=-1)>
```

虽然我们不会在本书中广泛使用`getattr`及其相关函数`hasattr`和`setattr`，但它们可以非常有效地用于编写通用、可重用的代码。

#### 鸭子类型

通常，你可能不关心对象的类型，而只关心它是否具有某些方法或行为。这有时被称为*鸭子类型*，源于“如果它走起来像鸭子，叫起来也像鸭子，那么它就是鸭子”这句谚语。例如，你可以验证一个对象是否可迭代，如果它实现了*迭代器协议*。对于许多对象，这意味着它有一个`__iter__`“魔术方法”，不过另一种更好的检查方法是尝试使用`iter`函数：

```
In [33]: def isiterable(obj):
   ....:     try:
   ....:         iter(obj)
   ....:         return True
   ....:     except TypeError: # 不可迭代
   ....:         return False
```

这个函数对于字符串以及大多数 Python 集合类型都会返回`True`：

```
In [34]: isiterable("a string")
Out[34]: True

In [35]: isiterable([1, 2, 3])
Out[35]: True

In [36]: isiterable(5)
Out[36]: False
```

#### 导入

在 Python 中，*模块*只是一个包含 Python 代码的*.py*扩展名文件。假设我们有以下模块：

```
##### some_module.py
PI = 3.14159

def f(x):
    return x + 2

def g(a, b):
    return a + b
```

如果我们想从同一目录中的另一个文件访问*some_module.py*中定义的变量和函数，我们可以这样做：

```
import some_module
result = some_module.f(5)
pi = some_module.PI
```

或者：

```
from some_module import g, PI
result = g(5, PI)
```

通过使用`as`关键字，你可以为导入指定不同的变量名：

```
import some_module as sm
from some_module import PI as pi, g as gf

r1 = sm.f(pi)
r2 = gf(6, pi)
```

#### 二元运算符和比较

大多数二元数学运算和比较使用其他编程语言中熟悉的数学语法：

```
In [37]: 5 - 7
Out[37]: -2

In [38]: 12 + 21.5
Out[38]: 33.5

In [39]: 5 <= 2
Out[39]: False
```

所有可用的二元运算符请参见表 2-1。

表 2-1\. 二元运算符

| 运算 | 描述 |
| --- | --- |
| `a + b` | 将`a`和`b`相加 |
| `a - b` | 从`a`中减去`b` |
| `a * b` | 将`a`乘以`b` |
| `a / b` | 将`a`除以`b` |
| `a // b` | 将`a`除以`b`并向下取整，丢弃任何小数余数 |
| `a ** b` | 将`a`提升到`b`次幂 |
| `a & b` | 如果`a`和`b`都为`True`，则结果为`True`；对于整数，执行按位`与`运算 |
| `a &#124; b` | 如果`a`或`b`为`True`，则结果为`True`；对于整数，执行按位`或`运算 |
| `a ^ b` | 对于布尔值，如果`a`或`b`为`True`但不同时为`True`，则结果为`True`；对于整数，执行按位`异或`运算 |
| `a == b` | 如果`a`等于`b`，则结果为`True` |
| `a != b` | 如果`a`不等于`b`，则结果为`True` |
| `a < b`, a <= b | 如果`a`小于（小于或等于）`b`，则结果为`True` |
| `a > b, a >= b` | 如果`a`大于（大于或等于）`b`，则结果为`True` |
| `a is b` | 如果`a`和`b`引用同一个 Python 对象，则结果为`True` |
| `a is not b` | 如果`a`和`b`引用不同的 Python 对象，则结果为`True` |

要检查两个变量是否引用同一个对象，请使用`is`关键字。使用`is not`来检查两个对象是否不同：

```
In [40]: a = [1, 2, 3]

In [41]: b = a

In [42]: c = list(a)

In [43]: a is b
Out[43]: True

In [44]: a is not c
Out[44]: True
```

由于`list`函数总是创建一个新的 Python 列表（即一个副本），我们可以确定`c`与`a`是不同的。使用`is`进行比较与`==`运算符不同，因为在这种情况下我们有：

```
In [45]: a == c
Out[45]: True
```

`is`和`is not`的一个常见用途是检查变量是否为`None`，因为`None`只有一个实例：

```
In [46]: a = None

In [47]: a is None
Out[47]: True
```

#### 可变和不可变对象

Python 中的许多对象，如列表、字典、NumPy 数组和大多数用户定义的类型（类），都是*可变的*。这意味着对象或其包含的值可以被修改：

```
In [48]: a_list = ["foo", 2, [4, 5]]

In [49]: a_list[2] = (3, 4)

In [50]: a_list
Out[50]: ['foo', 2, (3, 4)]
```

其他对象，如字符串和元组，是不可变的，这意味着它们的内部数据不能被更改：

```
In [51]: a_tuple = (3, 5, (4, 5))

In [52]: a_tuple[1] = "four"
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-52-cd2a018a7529> in <module>
----> 1 a_tuple[1] = "four"
TypeError: 'tuple' object does not support item assignment
```



请记住，仅仅因为你*可以*修改一个对象，并不意味着你总是*应该*这样做。这类操作被称为*副作用*。例如，在编写函数时，任何副作用都应在函数的文档或注释中明确告知用户。如果可能，我建议尽量避免副作用并*倾向于不可变性*，即使涉及可变对象。

### 标量类型

Python 有一小组内置类型，用于处理数值数据、字符串、布尔值（`True` 或 `False`）以及日期和时间。这些“单一值”类型有时被称为*标量类型*，我们在本书中称之为*标量*。主要标量类型列表请参见表 2-2。日期和时间处理将单独讨论，因为它们由标准库中的 `datetime` 模块提供。

表 2-2. 标准 Python 标量类型

| 类型 | 描述 |
| --- | --- |
| `None` | Python 的“空”值（`None` 对象只有一个实例） |
| `str` | 字符串类型；保存 Unicode 字符串 |
| `bytes` | 原始二进制数据 |
| `float` | 双精度浮点数（注意没有单独的 `double` 类型） |
| `bool` | 布尔值 `True` 或 `False` |
| `int` | 任意精度整数 |

## 数值类型

Python 的主要数值类型是 `int` 和 `float`。`int` 可以存储任意大的数字：

```
In [53]: ival = 17239871

In [54]: ival ** 6
Out[54]: 26254519291092456596965462913230729701102721
```

浮点数用 Python 的 `float` 类型表示。在底层，每个值都是双精度值。它们也可以用科学计数法表示：

```
In [55]: fval = 7.243

In [56]: fval2 = 6.78e-5
```

不产生整数的整数除法总是会得到一个浮点数：

```
In [57]: 3 / 2
Out[57]: 1.5
```

要获得 C 风格的整数除法（如果结果不是整数则丢弃小数部分），请使用地板除法运算符 `//`：

```
In [58]: 3 // 2
Out[58]: 1
```

#### 字符串

许多人使用 Python 是因为它内置的字符串处理能力。你可以使用单引号 `'` 或双引号 `"` 编写*字符串字面量*（通常更倾向于使用双引号）：

```
a = 'one way of writing a string'
b = "another way"
```

Python 字符串类型是 `str`。

对于包含换行符的多行字符串，你可以使用三引号，即 `'''` 或 `"""`：

```
c = """
This is a longer string that
spans multiple lines
"""
```

你可能会惊讶地发现，这个字符串 `c` 实际上包含四行文本；`"""` 之后和 `lines` 之后的换行符都包含在字符串中。我们可以用 `c` 的 `count` 方法来计算换行符的数量：

```
In [60]: c.count("\n")
Out[60]: 3
```

Python 字符串是不可变的；你不能修改字符串：

```
In [61]: a = "this is a string"

In [62]: a[10] = "f"
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-62-3b2d95f10db4> in <module>
----> 1 a[10] = "f"
TypeError: 'str' object does not support item assignment
```

要理解这个错误信息，请从下往上读。我们试图将位置 10 的字符（“项”）替换为字母 `"f"`，但字符串对象不允许这样做。如果我们需要修改字符串，必须使用创建新字符串的函数或方法，例如字符串的 `replace` 方法：

```
In [63]: b = a.replace("string", "longer string")

In [64]: b
Out[64]: 'this is a longer string'
```

此操作后，变量 `a` 未被修改：

```
In [65]: a
Out[65]: 'this is a string'
```

许多 Python 对象可以使用 `str` 函数转换为字符串：

```
In [66]: a = 5.6

In [67]: s = str(a)

In [68]: print(s)
5.6
```

字符串是 Unicode 字符的序列，因此可以像其他序列（如列表和元组）一样处理：

```
In [69]: s = "python"

In [70]: list(s)
Out[70]: ['p', 'y', 't', 'h', 'o', 'n']

In [71]: s[:3]
Out[71]: 'pyt'
```

语法 `s[:3]` 称为*切片*，它为许多类型的 Python 序列实现。这将在后面更详细地解释，因为本书中广泛使用它。

反斜杠字符 `\` 是一个*转义字符*，意味着它用于指定特殊字符，如换行符 `\n` 或 Unicode 字符。要编写包含反斜杠的字符串字面量，你需要对它们进行转义：

```
In [72]: s = "12\\34"

In [73]: print(s)
12\34
```

如果你有一个包含大量反斜杠而没有特殊字符的字符串，你可能会觉得这有点烦人。幸运的是，你可以在字符串的前导引号前加上 `r`，这意味着字符应按原样解释：

```
In [74]: s = r"this\has\no\special\characters"

In [75]: s
Out[75]: 'this\\has\\no\\special\\characters'
```

`r` 代表*原始*。

将两个字符串相加会连接它们并产生一个新字符串：

```
In [76]: a = "this is the first half "

In [77]: b = "and this is the second half"

In [78]: a + b
Out[78]: 'this is the first half and this is the second half'
```

字符串模板或格式化是另一个重要主题。随着 Python 3 的出现，实现方式的数量有所增加，这里我将简要描述其中一个主要接口的机制。字符串对象有一个 `format` 方法，可用于将格式化的参数替换到字符串中，产生一个新字符串：

```
In [79]: template = "{0:.2f} {1:s} are worth US${2:d}"
```

在这个字符串中：

*   `{0:.2f}` 表示将第一个参数格式化为具有两位小数的浮点数。
*   `{1:s}` 表示将第二个参数格式化为字符串。
*   `{2:d}` 表示将第三个参数格式化为精确整数。

要将参数替换到这些格式参数中，我们将参数序列传递给 `format` 方法：

```
In [80]: template.format(88.46, "Argentine Pesos", 1)
Out[80]: '88.46 Argentine Pesos are worth US$1'
```

Python 3.6 引入了一个名为 *f-strings*（*格式化字符串字面量*的缩写）的新功能，它可以使创建格式化字符串更加方便。要创建 f-string，请在字符串字面量前立即写入字符 `f`。在字符串内，将 Python 表达式括在花括号中，以将表达式的值替换到格式化字符串中：

```
In [81]: amount = 10

In [82]: rate = 88.46

In [83]: currency = "Pesos"

In [84]: result = f"{amount} {currency} is worth US${amount / rate}"
```

可以使用与上述字符串模板相同的语法在每个表达式后添加格式说明符：

```
In [85]: f"{amount} {currency} is worth US${amount / rate:.2f}"
Out[85]: '10 Pesos is worth US$0.11'
```

字符串格式化是一个深入的话题；有多种方法和众多选项及调整可用于控制值在结果字符串中的格式化方式。要了解更多信息，请查阅 [Python 官方文档](https://docs.python.org/3/library/string.xhtml)。

#### 字节和 Unicode

在现代 Python（即 Python 3.0 及更高版本）中，Unicode 已成为一等字符串类型，以实现对 ASCII 和非 ASCII 文本更一致的处理。在旧版本的 Python 中，字符串都是字节，没有任何显式的 Unicode 编码。如果你知道字符编码，可以转换为 Unicode。这是一个包含非 ASCII 字符的 Unicode 字符串示例：

```
In [86]: val = "español"

In [87]: val
Out[87]: 'español'
```

我们可以使用 `encode` 方法将此 Unicode 字符串转换为其 UTF-8 字节表示：

```
In [88]: val_utf8 = val.encode("utf-8")

In [89]: val_utf8
Out[89]: b'espa\xc3\xb1ol'

In [90]: type(val_utf8)
Out[90]: bytes
```

假设你知道 `bytes` 对象的 Unicode 编码，你可以使用 `decode` 方法返回：

```
In [91]: val_utf8.decode("utf-8")
Out[91]: 'español'
```



虽然现在任何编码都首选使用 UTF-8，但由于历史原因，你可能会遇到各种不同编码的数据：

```
In [92]: val.encode("latin1")
Out[92]: b'espa\xf1ol'

In [93]: val.encode("utf-16")
Out[93]: b'\xff\xfee\x00s\x00p\x00a\x00\xf1\x00o\x00l\x00'

In [94]: val.encode("utf-16le")
Out[94]: b'e\x00s\x00p\x00a\x00\xf1\x00o\x00l\x00'
```

在处理文件时，最常遇到 `bytes` 对象，此时可能不希望将所有数据隐式解码为 Unicode 字符串。

#### 布尔值

Python 中的两个布尔值写作 `True` 和 `False`。比较和其他条件表达式的结果为 `True` 或 `False`。布尔值通过 `and` 和 `or` 关键字组合：

```
In [95]: True and True
Out[95]: True

In [96]: False or True
Out[96]: True
```

转换为数字时，`False` 变为 `0`，`True` 变为 `1`：

```
In [97]: int(False)
Out[97]: 0

In [98]: int(True)
Out[98]: 1
```

关键字 `not` 将布尔值从 `True` 翻转为 `False`，反之亦然：

```
In [99]: a = True

In [100]: b = False

In [101]: not a
Out[101]: False

In [102]: not b
Out[102]: True
```

### 类型转换

`str`、`bool`、`int` 和 `float` 类型也是可用于将值转换为这些类型的函数：

```
In [103]: s = "3.14159"

In [104]: fval = float(s)

In [105]: type(fval)
Out[105]: float

In [106]: int(fval)
Out[106]: 3

In [107]: bool(fval)
Out[107]: True

In [108]: bool(0)
Out[108]: False
```

请注意，大多数非零值转换为 `bool` 时会变为 `True`。

## None

`None` 是 Python 的空值类型：

```
In [109]: a = None

In [110]: a is None
Out[110]: True

In [111]: b = 5

In [112]: b is not None
Out[112]: True
```

`None` 也是函数参数的常见默认值：

```
def add_and_maybe_multiply(a, b, c=None):
    result = a + b

    if c is not None:
        result = result * c

    return result
```

#### 日期和时间

内置的 Python `datetime` 模块提供了 `datetime`、`date` 和 `time` 类型。`datetime` 类型结合了 `date` 和 `time` 存储的信息，是最常用的：

```
In [113]: from datetime import datetime, date, time

In [114]: dt = datetime(2011, 10, 29, 20, 30, 21)

In [115]: dt.day
Out[115]: 29

In [116]: dt.minute
Out[116]: 30
```

给定一个 `datetime` 实例，你可以通过调用同名的 `datetime` 方法来提取等效的 `date` 和 `time` 对象：

```
In [117]: dt.date()
Out[117]: datetime.date(2011, 10, 29)

In [118]: dt.time()
Out[118]: datetime.time(20, 30, 21)
```

`strftime` 方法将 `datetime` 格式化为字符串：

```
In [119]: dt.strftime("%Y-%m-%d %H:%M")
Out[119]: '2011-10-29 20:30'
```

字符串可以使用 `strptime` 函数转换（解析）为 `datetime` 对象：

```
In [120]: datetime.strptime("20091031", "%Y%m%d")
Out[120]: datetime.datetime(2009, 10, 31, 0, 0)
```

完整的格式规范列表请参见 表 11-2。

当你在聚合或以其他方式分组时间序列数据时，偶尔会需要替换一系列 `datetime` 的时间字段——例如，将 `minute` 和 `second` 字段替换为零：

```
In [121]: dt_hour = dt.replace(minute=0, second=0)

In [122]: dt_hour
Out[122]: datetime.datetime(2011, 10, 29, 20, 0)
```

由于 `datetime.datetime` 是不可变类型，此类方法总是产生新对象。因此在前面的例子中，`dt` 没有被 `replace` 修改：

```
In [123]: dt
Out[123]: datetime.datetime(2011, 10, 29, 20, 30, 21)
```

两个 `datetime` 对象的差产生一个 `datetime.timedelta` 类型：

```
In [124]: dt2 = datetime(2011, 11, 15, 22, 30)

In [125]: delta = dt2 - dt

In [126]: delta
Out[126]: datetime.timedelta(days=17, seconds=7179)

In [127]: type(delta)
Out[127]: datetime.timedelta
```

输出 `timedelta(17, 7179)` 表示 `timedelta` 编码了 17 天和 7,179 秒的偏移量。

将 `timedelta` 添加到 `datetime` 会产生一个新的偏移后的 `datetime`：

```
In [128]: dt
Out[128]: datetime.datetime(2011, 10, 29, 20, 30, 21)

In [129]: dt + delta
Out[129]: datetime.datetime(2011, 11, 15, 22, 30)
```

### 控制流

Python 有几个内置关键字用于条件逻辑、循环和其他在其他编程语言中常见的标准*控制流*概念。

#### if、elif 和 else

`if` 语句是最著名的控制流语句类型之一。它检查一个条件，如果为 `True`，则执行其后的代码块：

```
x = -5
if x < 0:
    print("It's negative")
```

`if` 语句后面可以可选地跟一个或多个 `elif` 块，以及一个当所有条件都为 `False` 时执行的 `else` 块：

```
if x < 0:
    print("It's negative")
elif x == 0:
    print("Equal to zero")
elif 0 < x < 5:
    print("Positive but smaller than 5")
else:
    print("Positive and larger than or equal to 5")
```

如果任何条件为 `True`，则不会执行后续的 `elif` 或 `else` 块。使用 `and` 或 `or` 的复合条件从左到右求值，并且会短路：

```
In [130]: a = 5; b = 7

In [131]: c = 8; d = 4

In [132]: if a < b or c > d:
   .....:     print("Made it")
Made it
```

在这个例子中，比较 `c > d` 从未被求值，因为第一个比较为 `True`。

也可以进行链式比较：

```
In [133]: 4 > 3 > 2 > 1
Out[133]: True
```

#### for 循环

`for` 循环用于遍历集合（如列表或元组）或迭代器。`for` 循环的标准语法是：

```
for value in collection:
    # do something with value
```

你可以使用 `continue` 关键字将 `for` 循环推进到下一次迭代，跳过当前块的剩余部分。考虑这段代码，它对列表中的整数求和并跳过 `None` 值：

```
sequence = [1, 2, None, 4, None, 5]
total = 0
for value in sequence:
    if value is None:
        continue
    total += value
```

可以使用 `break` 关键字完全退出 `for` 循环。这段代码对列表元素求和，直到遇到 5：

```
sequence = [1, 2, 0, 4, 6, 5, 2, 1]
total_until_5 = 0
for value in sequence:
    if value == 5:
        break
    total_until_5 += value
```

`break` 关键字只终止最内层的 `for` 循环；任何外层的 `for` 循环将继续运行：

```
In [134]: for i in range(4):
   .....:     for j in range(4):
   .....:         if j > i:
   .....:             break
   .....:         print((i, j))
   .....:
(0, 0)
(1, 0)
(1, 1)
(2, 0)
(2, 1)
(2, 2)
(3, 0)
(3, 1)
(3, 2)
(3, 3)
```

正如我们将更详细地看到的，如果集合或迭代器中的元素是序列（比如元组或列表），它们可以方便地在 `for` 循环语句中*解包*到变量中：

```
for a, b, c in iterator:
    # do something
```

#### while 循环

`while` 循环指定一个条件和一个代码块，该代码块将一直执行，直到条件求值为 `False` 或循环被 `break` 显式终止：

```
x = 256
total = 0
while x > 0:
    if total > 500:
        break
    total += x
    x = x // 2
```

#### pass

`pass` 是 Python 中的“空操作”（或“什么都不做”）语句。它可用于不需要采取任何操作的代码块中（或作为尚未实现的代码的占位符）；它之所以必需，仅仅是因为 Python 使用空白符来分隔代码块：

```
if x < 0:
    print("negative!")
elif x == 0:
    # TODO: put something smart here
    pass
else:
    print("positive!")
```

#### range

`range` 函数生成一个等间隔的整数序列：

```
In [135]: range(10)
Out[135]: range(0, 10)

In [136]: list(range(10))
Out[136]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

可以指定起始值、结束值和步长（步长可以为负数）：

```
In [137]: list(range(0, 20, 2))
Out[137]: [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

In [138]: list(range(5, 0, -1))
Out[138]: [5, 4, 3, 2, 1]
```



如你所见，`range` 生成的整数范围是到但不包括终点值。`range` 的一个常见用途是通过索引遍历序列：

```
In [139]: seq = [1, 2, 3, 4]

In [140]: for i in range(len(seq)):
   .....:     print(f"element {i}: {seq[i]}")
element 0: 1
element 1: 2
element 2: 3
element 3: 4
```

虽然你可以使用像 `list` 这样的函数将 `range` 生成的所有整数存储到其他数据结构中，但通常默认的迭代器形式正是你想要的。下面这段代码对 0 到 99,999 之间所有能被 3 或 5 整除的数字求和：

```
In [141]: total = 0

In [142]: for i in range(100_000):
   .....:     # % 是取模运算符
   .....:     if i % 3 == 0 or i % 5 == 0:
   .....:         total += i

In [143]: print(total)
2333316668
```

虽然生成的范围可以任意大，但在任何给定时间点的内存使用量可能非常小。

## 2.4 结论

本章简要介绍了一些基本的 Python 语言概念以及 IPython 和 Jupyter 编程环境。在下一章中，我将讨论许多内置的数据类型、函数和输入输出工具，这些将在本书的后续部分持续使用。

# 第 3 章 内置数据结构、函数和文件

本章讨论 Python 语言内置的功能，这些功能将在本书中普遍使用。虽然像 `pandas` 和 `NumPy` 这样的附加库为处理更大数据集提供了高级计算功能，但它们的设计初衷是与 Python 的内置数据处理工具协同使用。

我们将从 Python 的主力数据结构开始：元组、列表、字典和集合。然后，我们将讨论如何创建你自己的可复用 Python 函数。最后，我们将探讨 Python 文件对象的工作机制以及如何与本地硬盘交互。

## 3.1 数据结构和序列

Python 的数据结构简单而强大。掌握它们的使用是成为一名熟练 Python 程序员的关键部分。我们从元组、列表和字典开始，它们是最常用的*序列*类型。

### 元组

*元组*是一个固定长度、不可变的 Python 对象序列，一旦赋值就不能更改。创建元组最简单的方法是使用逗号分隔的值序列，并用括号括起来：

```
In [2]: tup = (4, 5, 6)

In [3]: tup
Out[3]: (4, 5, 6)
```

在许多上下文中，括号可以省略，所以这里我们也可以写成：

```
In [4]: tup = 4, 5, 6

In [5]: tup
Out[5]: (4, 5, 6)
```

你可以通过调用 `tuple` 将任何序列或迭代器转换为元组：

```
In [6]: tuple([4, 0, 2])
Out[6]: (4, 0, 2)

In [7]: tup = tuple('string')

In [8]: tup
Out[8]: ('s', 't', 'r', 'i', 'n', 'g')
```

元素可以通过方括号 `[]` 访问，就像大多数其他序列类型一样。与 C、C++、Java 和许多其他语言一样，Python 中的序列是从 0 开始索引的：

```
In [9]: tup[0]
Out[9]: 's'
```

当你在更复杂的表达式中定义元组时，通常需要将值括在括号中，例如这个创建元组的元组的例子：

```
In [10]: nested_tup = (4, 5, 6), (7, 8)

In [11]: nested_tup
Out[11]: ((4, 5, 6), (7, 8))

In [12]: nested_tup[0]
Out[12]: (4, 5, 6)

In [13]: nested_tup[1]
Out[13]: (7, 8)
```

虽然存储在元组中的对象本身可能是可变的，但一旦元组创建，就无法修改每个槽位中存储的对象：

```
In [14]: tup = tuple(['foo', [1, 2], True])

In [15]: tup[2] = False
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-15-b89d0c4ae599> in <module>
----> 1 tup[2] = False
TypeError: 'tuple' object does not support item assignment
```

如果元组内部的对象是可变的，比如列表，你可以就地修改它：

```
In [16]: tup[1].append(3)

In [17]: tup
Out[17]: ('foo', [1, 2, 3], True)
```

你可以使用 `+` 运算符连接元组以产生更长的元组：

```
In [18]: (4, None, 'foo') + (6, 0) + ('bar',)
Out[18]: (4, None, 'foo', 6, 0, 'bar')
```

将元组乘以一个整数，与列表一样，其效果是连接该元组的多个副本：

```
In [19]: ('foo', 'bar') * 4
Out[19]: ('foo', 'bar', 'foo', 'bar', 'foo', 'bar', 'foo', 'bar')
```

请注意，对象本身并没有被复制，只是复制了对它们的引用。

#### 解包元组

如果你尝试*赋值*给一个类似元组的变量表达式，Python 会尝试*解包*等号右侧的值：

```
In [20]: tup = (4, 5, 6)

In [21]: a, b, c = tup

In [22]: b
Out[22]: 5
```

即使是包含嵌套元组的序列也可以解包：

```
In [23]: tup = 4, 5, (6, 7)

In [24]: a, b, (c, d) = tup

In [25]: d
Out[25]: 7
```

使用此功能，你可以轻松地交换变量名，这在许多语言中可能看起来像：

```
tmp = a
a = b
b = tmp
```

但是，在 Python 中，交换可以这样完成：

```
In [26]: a, b = 1, 2

In [27]: a
Out[27]: 1

In [28]: b
Out[28]: 2

In [29]: b, a = a, b

In [30]: a
Out[30]: 2

In [31]: b
Out[31]: 1
```

变量解包的一个常见用途是遍历元组或列表的序列：

```
In [32]: seq = [(1, 2, 3), (4, 5, 6), (7, 8, 9)]

In [33]: for a, b, c in seq:
   ....:     print(f'a={a}, b={b}, c={c}')
a=1, b=2, c=3
a=4, b=5, c=6
a=7, b=8, c=9
```

另一个常见用途是从函数返回多个值。我稍后会更详细地介绍这一点。

在某些情况下，你可能想从元组的开头“提取”几个元素。有一种特殊的语法可以做到这一点，即 `*rest`，它也用于函数签名中以捕获任意长度的位置参数列表：

```
In [34]: values = 1, 2, 3, 4, 5

In [35]: a, b, *rest = values

In [36]: a
Out[36]: 1

In [37]: b
Out[37]: 2

In [38]: rest
Out[38]: [3, 4, 5]
```

这个 `rest` 部分有时是你想要丢弃的；`rest` 这个名字本身并没有特殊含义。按照惯例，许多 Python 程序员会使用下划线 (`_`) 表示不需要的变量：

```
In [39]: a, b, *_ = values
```

#### 元组方法

由于元组的大小和内容不能修改，它的实例方法非常少。一个特别有用的方法（在列表上也可用）是 `count`，它计算某个值出现的次数：

```
In [40]: a = (1, 2, 2, 2, 3, 4, 2)

In [41]: a.count(2)
Out[41]: 4
```

### 列表

与元组相比，列表是可变长度的，其内容可以就地修改。列表是可变的。你可以使用方括号 `[]` 或 `list` 类型函数来定义它们：

```
In [42]: a_list = [2, 3, 7, None]

In [43]: tup = ("foo", "bar", "baz")

In [44]: b_list = list(tup)

In [45]: b_list
Out[45]: ['foo', 'bar', 'baz']

In [46]: b_list[1] = "peekaboo"

In [47]: b_list
Out[47]: ['foo', 'peekaboo', 'baz']
```

列表和元组在语义上相似（尽管元组不能修改），并且可以在许多函数中互换使用。

内置的 `list` 函数在数据处理中经常被用作具体化迭代器或生成器表达式的方式：

```
In [48]: gen = range(10)

In [49]: gen
Out[49]: range(0, 10)

In [50]: list(gen)
Out[50]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

#### 添加和删除元素

可以使用 `append` 方法将元素添加到列表末尾：

```
In [51]: b_list.append("dwarf")

In [52]: b_list
Out[52]: ['foo', 'peekaboo', 'baz', 'dwarf']
```

使用 `insert`，你可以在列表中的特定位置插入一个元素：

```
In [53]: b_list.insert(1, "red")

In [54]: b_list
Out[54]: ['foo', 'red', 'peekaboo', 'baz', 'dwarf']
```

插入索引必须在 0 到列表长度之间（包含两端）。

> **警告**



`insert` 在计算上比 `append` 更昂贵，因为必须在内部移动后续元素的引用以为新元素腾出空间。如果需要在序列的开头和结尾都插入元素，你可能希望探索 `collections.deque`，这是一个双端队列，为此目的进行了优化，并且可以在 Python 标准库中找到。

`insert` 的逆操作是 `pop`，它移除并返回特定索引处的元素：

```
In [55]: b_list.pop(2)
Out[55]: 'peekaboo'

In [56]: b_list
Out[56]: ['foo', 'red', 'baz', 'dwarf']
```

可以使用 `remove` 按值移除元素，它会定位第一个这样的值并将其从列表中移除：

```
In [57]: b_list.append("foo")

In [58]: b_list
Out[58]: ['foo', 'red', 'baz', 'dwarf', 'foo']

In [59]: b_list.remove("foo")

In [60]: b_list
Out[60]: ['red', 'baz', 'dwarf', 'foo']
```

如果性能不是问题，通过使用 `append` 和 `remove`，你可以将 Python 列表用作类似集合的数据结构（尽管 Python 有实际的集合对象，稍后讨论）。

使用 `in` 关键字检查列表是否包含某个值：

```
In [61]: "dwarf" in b_list
Out[61]: True
```

关键字 `not` 可用于否定 `in`：

```
In [62]: "dwarf" not in b_list
Out[62]: False
```

检查列表是否包含某个值比使用字典和集合（稍后介绍）要慢得多，因为 Python 会对列表的值进行线性扫描，而对其他数据结构（基于哈希表）的检查可以在常数时间内完成。

#### 连接和组合列表

与元组类似，使用 `+` 将两个列表相加会连接它们：

```
In [63]: [4, None, "foo"] + [7, 8, (2, 3)]
Out[63]: [4, None, 'foo', 7, 8, (2, 3)]
```

如果已经定义了一个列表，你可以使用 `extend` 方法向其追加多个元素：

```
In [64]: x = [4, None, "foo"]

In [65]: x.extend([7, 8, (2, 3)])

In [66]: x
Out[66]: [4, None, 'foo', 7, 8, (2, 3)]
```

请注意，通过加法进行列表连接是一个相对昂贵的操作，因为必须创建一个新列表并复制对象。使用 `extend` 将元素追加到现有列表，尤其是在构建大型列表时，通常是更可取的。因此：

```
everything = []
for chunk in list_of_lists:
    everything.extend(chunk)
```

比连接替代方案更快：

```
everything = []
for chunk in list_of_lists:
    everything = everything + chunk
```

## 排序

你可以通过调用列表的 `sort` 函数来原地排序（不创建新对象）：

```
In [67]: a = [7, 2, 5, 1, 3]

In [68]: a.sort()

In [69]: a
Out[69]: [1, 2, 3, 5, 7]
```

`sort` 有一些偶尔会派上用场的选项。一个是能够传递一个次要的 *排序键*——即一个产生用于排序对象的值的函数。例如，我们可以按字符串的长度对字符串集合进行排序：

```
In [70]: b = ["saw", "small", "He", "foxes", "six"]

In [71]: b.sort(key=len)

In [72]: b
Out[72]: ['He', 'saw', 'six', 'small', 'foxes']
```

很快，我们将查看 `sorted` 函数，它可以生成通用序列的排序副本。

#### 切片

你可以使用切片表示法选择大多数序列类型的片段，其基本形式是传递给索引运算符 `[]` 的 `start:stop`：

```
In [73]: seq = [7, 2, 3, 7, 5, 6, 0, 1]

In [74]: seq[1:5]
Out[74]: [2, 3, 7, 5]
```

切片也可以用序列赋值：

```
In [75]: seq[3:5] = [6, 3]

In [76]: seq
Out[76]: [7, 2, 3, 6, 3, 6, 0, 1]
```

虽然 `start` 索引处的元素被包含，但 `stop` 索引处的元素 *不被包含*，因此结果中的元素数量是 `stop - start`。

`start` 或 `stop` 可以省略，在这种情况下，它们分别默认为序列的开头和序列的结尾：

```
In [77]: seq[:5]
Out[77]: [7, 2, 3, 6, 3]

In [78]: seq[3:]
Out[78]: [6, 3, 6, 0, 1]
```

负索引相对于序列末尾进行切片：

```
In [79]: seq[-4:]
Out[79]: [3, 6, 0, 1]

In [80]: seq[-6:-2]
Out[80]: [3, 6, 3, 6]
```

切片语义需要一点时间来适应，特别是如果你来自 R 或 MATLAB。有关于使用正整数和负整数进行切片的有用插图，请参见 图 3-1。在图中，索引显示在“箱边缘”处，以帮助显示使用正索引或负索引进行切片选择的开始和停止位置。

![](img/pda3_0301.png)

##### 图 3-1. Python 切片约定图示

在第二个冒号之后也可以使用 `step`，例如，每隔一个元素取一个：

```
In [81]: seq[::2]
Out[81]: [7, 3, 3, 0]
```

一个巧妙的用法是传递 `-1`，它具有反转列表或元组的有用效果：

```
In [82]: seq[::-1]
Out[82]: [1, 0, 6, 3, 6, 3, 2, 7]
```

### 字典

字典或 `dict` 可能是最重要的内置 Python 数据结构。在其他编程语言中，字典有时被称为 *哈希映射* 或 *关联数组*。字典存储 *键值* 对的集合，其中 *键* 和 *值* 是 Python 对象。每个键都与一个值相关联，以便在给定特定键时可以方便地检索、插入、修改或删除值。创建字典的一种方法是使用花括号 `{}` 和冒号来分隔键和值：

```
In [83]: empty_dict = {}

In [84]: d1 = {"a": "some value", "b": [1, 2, 3, 4]}

In [85]: d1
Out[85]: {'a': 'some value', 'b': [1, 2, 3, 4]}
```

你可以使用与访问列表或元组元素相同的语法来访问、插入或设置元素：

```
In [86]: d1[7] = "an integer"

In [87]: d1
Out[87]: {'a': 'some value', 'b': [1, 2, 3, 4], 7: 'an integer'}

In [88]: d1["b"]
Out[88]: [1, 2, 3, 4]
```

你可以使用与检查列表或元组是否包含某个值相同的语法来检查字典是否包含某个键：

```
In [89]: "b" in d1
Out[89]: True
```

你可以使用 `del` 关键字或 `pop` 方法（同时返回值并删除键）来删除值：

```
In [90]: d1[5] = "some value"

In [91]: d1
Out[91]: 
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 5: 'some value'}

In [92]: d1["dummy"] = "another value"

In [93]: d1
Out[93]: 
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 5: 'some value',
 'dummy': 'another value'}

In [94]: del d1[5]

In [95]: d1
Out[95]: 
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 'dummy': 'another value'}

In [96]: ret = d1.pop("dummy")

In [97]: ret
Out[97]: 'another value'

In [98]: d1
Out[98]: {'a': 'some value', 'b': [1, 2, 3, 4], 7: 'an integer'}
```

`keys` 和 `values` 方法分别给你字典键和值的迭代器。键的顺序取决于它们的插入顺序，这些函数以相同的相应顺序输出键和值：

```
In [99]: list(d1.keys())
Out[99]: ['a', 'b', 7]

In [100]: list(d1.values())
Out[100]: ['some value', [1, 2, 3, 4], 'an integer']
```

如果需要同时迭代键和值，可以使用 `items` 方法将键和值作为 2 元组进行迭代：

```
In [101]: list(d1.items())
Out[101]: [('a', 'some value'), ('b', [1, 2, 3, 4]), (7, 'an integer')]
```

你可以使用 `update` 方法将一个字典合并到另一个字典中：

```
In [102]: d1.update({"b": "foo", "c": 12})

In [103]: d1
Out[103]: {'a': 'some value', 'b': 'foo', 7: 'an integer', 'c': 12}
```

`update` 方法会原地更改字典，因此传递给 `update` 的数据中的任何现有键的旧值都将被丢弃。

#### 从序列创建字典

偶尔会遇到两个序列，你想将它们逐个元素配对到字典中，这是很常见的。作为初步尝试，你可能会编写如下代码：

```
mapping = {}
for key, value in zip(key_list, value_list):
    mapping[key] = value
```



由于字典本质上是一个二元组的集合，`dict`函数接受一个二元组列表：

```
In [104]: tuples = zip(range(5), reversed(range(5)))

In [105]: tuples
Out[105]: <zip at 0x7fefe4553a00>

In [106]: mapping = dict(tuples)

In [107]: mapping
Out[107]: {0: 4, 1: 3, 2: 2, 3: 1, 4: 0}
```

稍后我们将讨论*字典推导式*，这是构建字典的另一种方式。

#### 默认值

常见的逻辑如下：

```
if key in some_dict:
    value = some_dict[key]
else:
    value = default_value
```

因此，字典方法`get`和`pop`可以接受一个默认值作为返回值，这样上面的`if-else`代码块就可以简单地写成：

```
value = some_dict.get(key, default_value)
```

`get`在键不存在时默认返回`None`，而`pop`则会引发异常。在*设置*值时，字典中的值可能是另一种集合，比如列表。例如，你可以想象将一个单词列表按首字母分类为一个列表字典：

```
In [108]: words = ["apple", "bat", "bar", "atom", "book"]

In [109]: by_letter = {}

In [110]: for word in words:
   .....:     letter = word[0]
   .....:     if letter not in by_letter:
   .....:         by_letter[letter] = [word]
   .....:     else:
   .....:         by_letter[letter].append(word)
   .....:

In [111]: by_letter
Out[111]: {'a': ['apple', 'atom'], 'b': ['bat', 'bar', 'book']}
```

字典方法`setdefault`可以用来简化这个工作流程。前面的`for`循环可以重写为：

```
In [112]: by_letter = {}

In [113]: for word in words:
   .....:     letter = word[0]
   .....:     by_letter.setdefault(letter, []).append(word)
   .....:

In [114]: by_letter
Out[114]: {'a': ['apple', 'atom'], 'b': ['bat', 'bar', 'book']}
```

内置的`collections`模块有一个有用的类`defaultdict`，它使这个操作更加简单。要创建一个`defaultdict`，你需要传递一个类型或函数，用于为字典中的每个槽位生成默认值：

```
In [115]: from collections import defaultdict

In [116]: by_letter = defaultdict(list)

In [117]: for word in words:
   .....:     by_letter[word[0]].append(word)
```

#### 有效的字典键类型

虽然字典的值可以是任何 Python 对象，但键通常必须是不可变对象，如标量类型（int、float、string）或元组（元组中的所有对象也必须是不可变的）。这里的术语是*可哈希性*。你可以使用`hash`函数检查一个对象是否可哈希（能否用作字典的键）：

```
In [118]: hash("string")
Out[118]: 3634226001988967898

In [119]: hash((1, 2, (2, 3)))
Out[119]: -9209053662355515447

In [120]: hash((1, 2, [2, 3])) # fails because lists are mutable
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-120-473c35a62c0b> in <module>
----> 1 hash((1, 2, [2, 3])) # fails because lists are mutable
TypeError: unhashable type: 'list'
```

使用`hash`函数时看到的哈希值通常取决于你使用的 Python 版本。

要使用列表作为键，一个选择是将其转换为元组，只要其元素也是可哈希的，元组就是可哈希的：

```
In [121]: d = {}

In [122]: d[tuple([1, 2, 3])] = 5

In [123]: d
Out[123]: {(1, 2, 3): 5}
```

## 集合

*集合*是一个无序的唯一元素集合。集合可以通过两种方式创建：通过`set`函数或通过花括号的*集合字面量*：

```
In [124]: set([2, 2, 2, 1, 3, 3])
Out[124]: {1, 2, 3}

In [125]: {2, 2, 2, 1, 3, 3}
Out[125]: {1, 2, 3}
```

集合支持数学*集合运算*，如并集、交集、差集和对称差集。考虑以下两个示例集合：

```
In [126]: a = {1, 2, 3, 4, 5}

In [127]: b = {3, 4, 5, 6, 7, 8}
```

这两个集合的并集是出现在任一集合中的不同元素的集合。这可以通过`union`方法或`|`二元运算符来计算：

```
In [128]: a.union(b)
Out[128]: {1, 2, 3, 4, 5, 6, 7, 8}

In [129]: a | b
Out[129]: {1, 2, 3, 4, 5, 6, 7, 8}
```

交集包含同时出现在两个集合中的元素。可以使用`&`运算符或`intersection`方法：

```
In [130]: a.intersection(b)
Out[130]: {3, 4, 5}

In [131]: a & b
Out[131]: {3, 4, 5}
```

常用集合方法列表请参见表 3-1。

表 3-1. Python 集合运算

| 函数 | 替代语法 | 描述 |
| --- | --- | --- |
| `a.add(x)` | N/A | 将元素`x`添加到集合`a` |
| `a.clear()` | N/A | 将集合`a`重置为空状态，丢弃其所有元素 |
| `a.remove(x)` | N/A | 从集合`a`中移除元素`x` |
| `a.pop()` | N/A | 从集合`a`中移除一个任意元素，如果集合为空则引发`KeyError` |
| `a.union(b)` | `a &#124; b` | `a`和`b`中所有唯一的元素 |
| `a.update(b)` | `a &#124;= b` | 将`a`的内容设置为`a`和`b`中元素的并集 |
| `a.intersection(b)` | `a & b` | *同时*存在于`a`和`b`中的所有元素 |
| `a.intersection_update(b)` | `a &= b` | 将`a`的内容设置为`a`和`b`中元素的交集 |
| `a.difference(b)` | `a - b` | 在`a`中但不在`b`中的元素 |
| `a.difference_update(b)` | `a -= b` | 将`a`设置为在`a`中但不在`b`中的元素 |
| `a.symmetric_difference(b)` | `a ^ b` | 在`a`或`b`中但*不同时*在两者中的所有元素 |
| `a.symmetric_difference_update(b)` | `a ^= b` | 将`a`设置为包含在`a`或`b`中但*不同时*在两者中的元素 |
| `a.issubset(b)` | `<=` | 如果`a`的所有元素都包含在`b`中，则为`True` |
| `a.issuperset(b)` | `>=` | 如果`b`的所有元素都包含在`a`中，则为`True` |
| `a.isdisjoint(b)` | N/A | 如果`a`和`b`没有共同元素，则为`True` |

##### 注意

如果向`union`和`intersection`等方法传递的输入不是集合，Python 会在执行操作之前将输入转换为集合。使用二元运算符时，两个对象都必须已经是集合。

所有逻辑集合运算都有就地对应操作，这使你能够用操作结果替换操作左侧集合的内容。对于非常大的集合，这可能更高效：

```
In [132]: c = a.copy()

In [133]: c |= b

In [134]: c
Out[134]: {1, 2, 3, 4, 5, 6, 7, 8}

In [135]: d = a.copy()

In [136]: d &= b

In [137]: d
Out[137]: {3, 4, 5}
```

与字典键类似，集合元素通常必须是不可变的，并且必须是*可哈希的*（这意味着对值调用`hash`不会引发异常）。为了在集合中存储类似列表的元素（或其他可变序列），你可以将它们转换为元组：

```
In [138]: my_data = [1, 2, 3, 4]

In [139]: my_set = {tuple(my_data)}

In [140]: my_set
Out[140]: {(1, 2, 3, 4)}
```

你还可以检查一个集合是否是另一个集合的子集（包含于）或超集（包含所有元素）：

```
In [141]: a_set = {1, 2, 3, 4, 5}

In [142]: {1, 2, 3}.issubset(a_set)
Out[142]: True

In [143]: a_set.issuperset({1, 2, 3})
Out[143]: True
```

当且仅当集合的内容相等时，集合才相等：

```
In [144]: {1, 2, 3} == {3, 2, 1}
Out[144]: True
```

## 内置序列函数

Python 有一些有用的序列函数，你应该熟悉它们并在任何机会使用。

#### enumerate

在迭代序列时，通常需要跟踪当前项的索引。一个自己动手的方法如下：

```
index = 0
for value in collection:
   # do something with value
   index += 1
```

由于这非常常见，Python 有一个内置函数`enumerate`，它返回一个`(i, value)`元组序列：

```
for index, value in enumerate(collection):
   # do something with value
```

#### sorted



`sorted` 函数可以从任何序列的元素中返回一个新的已排序列表：

```
In [145]: sorted([7, 1, 2, 6, 0, 3, 2])
Out[145]: [0, 1, 2, 2, 3, 6, 7]

In [146]: sorted("horse race")
Out[146]: [' ', 'a', 'c', 'e', 'e', 'h', 'o', 'r', 'r', 's']
```

`sorted` 函数接受的参数与列表的 `sort` 方法相同。

#### zip

`zip` 将多个列表、元组或其他序列的元素“配对”，创建一个元组列表：

```
In [147]: seq1 = ["foo", "bar", "baz"]

In [148]: seq2 = ["one", "two", "three"]

In [149]: zipped = zip(seq1, seq2)

In [150]: list(zipped)
Out[150]: [('foo', 'one'), ('bar', 'two'), ('baz', 'three')]
```

`zip` 可以接受任意数量的序列，它生成的元素数量由*最短*的序列决定：

```
In [151]: seq3 = [False, True]

In [152]: list(zip(seq1, seq2, seq3))
Out[152]: [('foo', 'one', False), ('bar', 'two', True)]
```

`zip` 的一个常见用途是同时遍历多个序列，有时还会与 `enumerate` 结合使用：

```
In [153]: for index, (a, b) in enumerate(zip(seq1, seq2)):
   .....:     print(f"{index}: {a}, {b}")
   .....:
0: foo, one
1: bar, two
2: baz, three
```

#### reversed

`reversed` 按逆序遍历序列的元素：

```
In [154]: list(reversed(range(10)))
Out[154]: [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

请记住，`reversed` 是一个生成器（稍后会更详细地讨论），因此它在具体化（例如使用 `list` 或 `for` 循环）之前不会创建逆序序列。

### 列表、集合和字典推导式

*列表推导式*是 Python 语言中一个方便且广泛使用的特性。它们允许你通过过滤集合的元素，并将通过过滤的元素转换为一个简洁的表达式，来简洁地构建一个新的列表。其基本形式如下：

```
[expr for value in collection if condition]
```

这等价于以下的 `for` 循环：

```
result = []
for value in collection:
    if condition:
        result.append(expr)
```

过滤条件可以省略，只保留表达式。例如，给定一个字符串列表，我们可以过滤出长度大于 `2` 的字符串，并将它们转换为大写，如下所示：

```
In [155]: strings = ["a", "as", "bat", "car", "dove", "python"]

In [156]: [x.upper() for x in strings if len(x) > 2]
Out[156]: ['BAT', 'CAR', 'DOVE', 'PYTHON']
```

集合和字典推导式是自然的扩展，它们以类似的方式生成集合和字典，而不是列表。

字典推导式看起来像这样：

```
dict_comp = {key-expr: value-expr for value in collection
             if condition}
```

集合推导式看起来与等价的列表推导式类似，只是用花括号代替了方括号：

```
set_comp = {expr for value in collection if condition}
```

与列表推导式一样，集合和字典推导式主要是为了方便，但它们同样可以使代码更易于编写和阅读。考虑之前的字符串列表。假设我们想要一个只包含集合中字符串长度的集合；我们可以使用集合推导式轻松计算出来：

```
In [157]: unique_lengths = {len(x) for x in strings}

In [158]: unique_lengths
Out[158]: {1, 2, 3, 4, 6}
```

我们也可以使用稍后介绍的 `map` 函数以更函数式的方式表达这一点：

```
In [159]: set(map(len, strings))
Out[159]: {1, 2, 3, 4, 6}
```

作为一个简单的字典推导式示例，我们可以创建一个查找映射，将这些字符串映射到它们在列表中的位置：

```
In [160]: loc_mapping = {value: index for index, value in enumerate(strings)}

In [161]: loc_mapping
Out[161]: {'a': 0, 'as': 1, 'bat': 2, 'car': 3, 'dove': 4, 'python': 5}
```

## 嵌套列表推导式

假设我们有一个包含一些英文和西班牙文名字的列表的列表：

```
In [162]: all_data = [["John", "Emily", "Michael", "Mary", "Steven"],
   .....:             ["Maria", "Juan", "Javier", "Natalia", "Pilar"]]
```

假设我们想要获取一个包含所有名字中包含两个或更多 `a` 的单个列表。我们当然可以用一个简单的 `for` 循环来完成：

```
In [163]: names_of_interest = []

In [164]: for names in all_data:
   .....:     enough_as = [name for name in names if name.count("a") >= 2]
   .....:     names_of_interest.extend(enough_as)
   .....:

In [165]: names_of_interest
Out[165]: ['Maria', 'Natalia']
```

实际上，你可以将整个操作包装在一个*嵌套列表推导式*中，它看起来像这样：

```
In [166]: result = [name for names in all_data for name in names
   .....:           if name.count("a") >= 2]

In [167]: result
Out[167]: ['Maria', 'Natalia']
```

起初，嵌套列表推导式有点难以理解。列表推导式的 `for` 部分是根据嵌套顺序排列的，任何过滤条件都像以前一样放在最后。这是另一个例子，我们将一个整数元组列表“扁平化”为一个简单的整数列表：

```
In [168]: some_tuples = [(1, 2, 3), (4, 5, 6), (7, 8, 9)]

In [169]: flattened = [x for tup in some_tuples for x in tup]

In [170]: flattened
Out[170]: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

请记住，如果你编写嵌套的 `for` 循环而不是列表推导式，`for` 表达式的顺序将是相同的：

```
flattened = []

for tup in some_tuples:
    for x in tup:
        flattened.append(x)
```

你可以有任意多层的嵌套，不过如果你有超过两层或三层的嵌套，你可能应该开始质疑从代码可读性的角度来看这是否合理。重要的是要区分刚才展示的语法与列表推导式内部的列表推导式，后者也是完全有效的：

```
In [172]: [[x for x in tup] for tup in some_tuples]
Out[172]: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

这会产生一个列表的列表，而不是所有内部元素的扁平化列表。

## 3.2 函数

*函数*是 Python 中代码组织和重用的主要且最重要的方法。根据经验，如果你预计需要重复相同或非常相似的代码超过一次，那么编写一个可重用的函数可能是值得的。函数还可以通过给一组 Python 语句命名来帮助使你的代码更具可读性。

函数使用 `def` 关键字声明。函数包含一个代码块，可以选择性地使用 `return` 关键字：

```
In [173]: def my_function(x, y):
   .....:     return x + y
```

当遇到包含 `return` 的行时，`return` 之后的值或表达式会被发送到调用该函数的上下文中，例如：

```
In [174]: my_function(1, 2)
Out[174]: 3

In [175]: result = my_function(1, 2)

In [176]: result
Out[176]: 3
```

拥有多个 `return` 语句没有问题。如果 Python 到达函数末尾而没有遇到 `return` 语句，则会自动返回 `None`。例如：

```
In [177]: def function_without_return(x):
   .....:     print(x)

In [178]: result = function_without_return("hello!")
hello!

In [179]: print(result)
None
```

每个函数可以有*位置*参数和*关键字*参数。关键字参数最常用于指定默认值或可选参数。这里我们将定义一个带有可选 `z` 参数的函数，其默认值为 `1.5`：

```
def my_function2(x, y, z=1.5):
    if z > 1:
        return z * (x + y)
    else:
        return z / (x + y)
```

虽然关键字参数是可选的，但在调用函数时必须指定所有位置参数。

你可以使用或不使用关键字将值传递给 `z` 参数，但鼓励使用关键字：



```
In [181]: my_function2(5, 6, z=0.7)
Out[181]: 0.06363636363636363

In [182]: my_function2(3.14, 7, 3.5)
Out[182]: 35.49

In [183]: my_function2(10, 20)
Out[183]: 45.0
```

函数参数的主要限制是关键字参数*必须*跟在位置参数（如果有的话）之后。你可以以任何顺序指定关键字参数。这使你不必记住函数参数的指定顺序。你只需要记住它们的名字是什么。

### 命名空间、作用域和局部函数

函数可以访问在函数内部创建的变量，也可以访问在更高（甚至是*全局*）作用域中创建的变量。在 Python 中，描述变量作用域的另一个更具描述性的名称是*命名空间*。在函数内赋值的任何变量默认都赋值给局部命名空间。局部命名空间在函数被调用时创建，并立即由函数的参数填充。函数完成后，局部命名空间被销毁（有一些例外情况超出了本章的讨论范围）。考虑以下函数：

```python
def func():
    a = []
    for i in range(5):
        a.append(i)
```

当`func()`被调用时，空列表`a`被创建，添加了五个元素，然后当函数退出时`a`被销毁。假设我们改为这样声明`a`：

```python
In [184]: a = []

In [185]: def func():
   .....:     for i in range(5):
   .....:         a.append(i)
```

每次调用`func`都会修改列表`a`：

```python
In [186]: func()

In [187]: a
Out[187]: [0, 1, 2, 3, 4]

In [188]: func()

In [189]: a
Out[189]: [0, 1, 2, 3, 4, 0, 1, 2, 3, 4]
```

在函数作用域之外赋值变量是可能的，但这些变量必须使用`global`或`nonlocal`关键字显式声明：

```python
In [190]: a = None

In [191]: def bind_a_variable():
   .....:     global a
   .....:     a = []
   .....: bind_a_variable()
   .....:

In [192]: print(a)
[]
```

`nonlocal`允许函数修改在更高层级作用域中定义的变量，但不是全局变量。由于它的使用有些深奥（我在这本书中从未使用过），我建议你参考 Python 文档以了解更多相关信息。

##### 注意

我通常不鼓励使用`global`关键字。通常，全局变量用于在系统中存储某种状态。如果你发现自己使用了很多全局变量，这可能表明需要面向对象编程（使用类）。

### 返回多个值

当我第一次在 Java 和 C++之后用 Python 编程时，我最喜欢的功能之一就是能够用简单的语法从函数返回多个值。这里有一个例子：

```python
def f():
    a = 5
    b = 6
    c = 7
    return a, b, c

a, b, c = f()
```

在数据分析和其他科学应用中，你可能会经常这样做。这里发生的是，函数实际上只返回*一个*对象，一个元组，然后被解包到结果变量中。在前面的例子中，我们也可以这样做：

```python
return_value = f()
```

在这种情况下，`return_value`将是一个包含三个返回变量的 3 元组。与之前返回多个值相比，一个可能更吸引人的替代方法是返回一个字典：

```python
def f():
    a = 5
    b = 6
    c = 7
    return {"a" : a, "b" : b, "c" : c}
```

这种替代技术根据你要做的事情可能很有用。

### 函数是对象

由于 Python 函数是对象，许多在其他语言中难以实现的构造可以轻松表达。假设我们正在进行一些数据清理，需要对以下字符串列表应用一系列转换：

```python
In [193]: states = ["   Alabama ", "Georgia!", "Georgia", "georgia", "FlOrIda",
   .....:           "south   carolina##", "West virginia?"]
```

任何处理过用户提交的调查数据的人都见过这样混乱的结果。需要做很多事情才能使这个字符串列表统一并准备好进行分析：去除空白、删除标点符号和标准化适当的大小写。一种方法是使用内置字符串方法以及`re`标准库模块进行正则表达式：

```python
import re

def clean_strings(strings):
    result = []
    for value in strings:
        value = value.strip()
        value = re.sub("[!#?]", "", value)
        value = value.title()
        result.append(value)
    return result
```

结果如下：

```python
In [195]: clean_strings(states)
Out[195]: 
['Alabama',
 'Georgia',
 'Georgia',
 'Georgia',
 'Florida',
 'South   Carolina',
 'West Virginia']
```

你可能觉得有用的另一种方法是创建一个要应用于特定字符串集的操作列表：

```python
def remove_punctuation(value):
    return re.sub("[!#?]", "", value)

clean_ops = [str.strip, remove_punctuation, str.title]

def clean_strings(strings, ops):
    result = []
    for value in strings:
        for func in ops:
            value = func(value)
        result.append(value)
    return result
```

然后我们有以下内容：

```python
In [197]: clean_strings(states, clean_ops)
Out[197]: 
['Alabama',
 'Georgia',
 'Georgia',
 'Georgia',
 'Florida',
 'South   Carolina',
 'West Virginia']
```

像这样更具*函数式*的模式使你能够轻松地在非常高的层次上修改字符串的转换方式。`clean_strings`函数现在也更具可重用性和通用性。

你可以将函数作为参数传递给其他函数，比如内置的`map`函数，它将函数应用于某种序列：

```python
In [198]: for x in map(remove_punctuation, states):
   .....:     print(x)
Alabama 
Georgia
Georgia
georgia
FlOrIda
south   carolina
West virginia
```

`map`可以作为没有过滤器的列表推导式的替代方案。

### 匿名（Lambda）函数

Python 支持所谓的*匿名*或*lambda*函数，这是一种编写由单个语句组成的函数的方式，其结果就是返回值。它们使用`lambda`关键字定义，除了“我们正在声明一个匿名函数”之外没有其他含义：

```python
In [199]: def short_function(x):
   .....:     return x * 2

In [200]: equiv_anon = lambda x: x * 2
```

在本书的其余部分，我通常将这些称为 lambda 函数。它们在数据分析中特别方便，因为正如你将看到的，有许多情况下数据转换函数会将函数作为参数。传递 lambda 函数通常比编写完整的函数声明甚至将 lambda 函数赋值给局部变量更少输入（也更清晰）。考虑这个例子：

```python
In [201]: def apply_to_list(some_list, f):
   .....:     return [f(x) for x in some_list]

In [202]: ints = [4, 0, 1, 5, 6]

In [203]: apply_to_list(ints, lambda x: x * 2)
Out[203]: [8, 0, 2, 10, 12]
```

你也可以写成`[x * 2 for x in ints]`，但在这里我们能够简洁地将自定义操作符传递给`apply_to_list`函数。

作为另一个例子，假设你想按每个字符串中不同字母的数量对字符串集合进行排序：

```python
In [204]: strings = ["foo", "card", "bar", "aaaa", "abab"]
```

这里我们可以将 lambda 函数传递给列表的`sort`方法：

```python
In [205]: strings.sort(key=lambda x: len(set(x)))

In [206]: strings
Out[206]: ['aaaa', 'foo', 'abab', 'bar', 'card']
```

#### 生成器

Python 中的许多对象支持迭代，例如遍历列表中的对象或文件中的行。这是通过*迭代器协议*实现的，这是一种使对象可迭代的通用方法。例如，遍历字典会产生字典键：

```python
In [207]: some_dict = {"a": 1, "b": 2, "c": 3}

In [208]: for key in some_dict:
   .....:     print(key)
a
b
c
```



当你编写 `for key in some_dict` 时，Python 解释器首先尝试从 `some_dict` 创建一个迭代器：

```
In [209]: dict_iterator = iter(some_dict)

In [210]: dict_iterator
Out[210]: <dict_keyiterator at 0x7fefe45465c0>
```

迭代器是任何在 `for` 循环等上下文中使用时，会向 Python 解释器逐个产生对象的对象。大多数期望列表或类列表对象的方法也会接受任何可迭代对象。这包括内置方法，如 `min`、`max` 和 `sum`，以及类型构造函数，如 `list` 和 `tuple`：

```
In [211]: list(dict_iterator)
Out[211]: ['a', 'b', 'c']
```

*生成器*是一种便捷的方式，类似于编写普通函数，用于构建新的可迭代对象。普通函数一次执行并返回一个结果，而生成器可以通过在每次使用时暂停和恢复执行来返回一系列多个值。要创建生成器，请在函数中使用 `yield` 关键字代替 `return`：

```
def squares(n=10):
    print(f"Generating squares from 1 to {n ** 2}")
    for i in range(1, n + 1):
        yield i ** 2
```

当你实际调用生成器时，不会立即执行任何代码：

```
In [213]: gen = squares()

In [214]: gen
Out[214]: <generator object squares at 0x7fefe437d620>
```

直到你从生成器请求元素时，它才开始执行其代码：

```
In [215]: for x in gen:
   .....:     print(x, end=" ")
Generating squares from 1 to 100
1 4 9 16 25 36 49 64 81 100
```

##### 注意

由于生成器一次产生一个元素，而不是一次性产生整个列表，因此它可以帮助你的程序使用更少的内存。

#### 生成器表达式

另一种创建生成器的方法是使用*生成器表达式*。这是列表、字典和集合推导式的生成器类比。要创建一个，将原本是列表推导式的内容放在圆括号内，而不是方括号内：

```
In [216]: gen = (x ** 2 for x in range(100))

In [217]: gen
Out[217]: <generator object <genexpr> at 0x7fefe437d000>
```

这等同于以下更冗长的生成器：

```
def _make_gen():
    for x in range(100):
        yield x ** 2
gen = _make_gen()
```

在某些情况下，生成器表达式可以代替列表推导式作为函数参数：

```
In [218]: sum(x ** 2 for x in range(100))
Out[218]: 328350

In [219]: dict((i, i ** 2) for i in range(5))
Out[219]: {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

根据推导式表达式产生的元素数量，生成器版本有时可以显著更快。

#### itertools 模块

标准库 `itertools` 模块包含许多常见数据算法的生成器集合。例如，`groupby` 接受任何序列和一个函数，根据函数的返回值对序列中的连续元素进行分组。以下是一个示例：

```
In [220]: import itertools

In [221]: def first_letter(x):
   .....:     return x[0]

In [222]: names = ["Alan", "Adam", "Wes", "Will", "Albert", "Steven"]

In [223]: for letter, names in itertools.groupby(names, first_letter):
   .....:     print(letter, list(names)) # names 是一个生成器
A ['Alan', 'Adam']
W ['Wes', 'Will']
A ['Albert']
S ['Steven']
```

有关我经常发现有用的其他 `itertools` 函数列表，请参阅表 3-2。你可能想查看[官方 Python 文档](https://docs.python.org/3/library/itertools.xhtml)以了解更多关于这个有用的内置实用模块的信息。

表 3-2. 一些有用的 `itertools` 函数

| 函数 | 描述 |
| --- | --- |
| `chain(*iterables)` | 通过链接迭代器生成一个序列。一旦第一个迭代器的元素耗尽，就返回下一个迭代器的元素，依此类推。 |
| `combinations(iterable, k)` | 生成可迭代对象中所有可能的 `k` 元组序列，忽略顺序且不重复（另请参阅配套函数 `combinations_with_replacement`）。 |
| `permutations(iterable, k)` | 生成可迭代对象中所有可能的 `k` 元组序列，考虑顺序。 |
| `groupby(iterable[, keyfunc])` | 为每个唯一键生成 `(key, sub-iterator)`。 |
| `product(*iterables, repeat=1)` | 生成输入可迭代对象的笛卡尔积作为元组，类似于嵌套的 `for` 循环。 |

### 错误和异常处理

优雅地处理 Python 错误或*异常*是构建健壮程序的重要组成部分。在数据分析应用中，许多函数仅适用于特定类型的输入。例如，Python 的 `float` 函数能够将字符串转换为浮点数，但在输入不当时会引发 `ValueError`：

```
In [224]: float("1.2345")
Out[224]: 1.2345

In [225]: float("something")
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-225-5ccfe07933f4> in <module>
----> 1 float("something")
ValueError: could not convert string to float: 'something'
```

假设我们想要一个优雅失败的 `float` 版本，返回输入参数。我们可以通过编写一个函数来实现，该函数将对 `float` 的调用放在 `try`/`except` 块中（在 IPython 中执行此代码）：

```
def attempt_float(x):
    try:
        return float(x)
    except:
        return x
```

只有当 `float(x)` 引发异常时，才会执行 `except` 部分的代码：

```
In [227]: attempt_float("1.2345")
Out[227]: 1.2345

In [228]: attempt_float("something")
Out[228]: 'something'
```

你可能注意到 `float` 可能引发除 `ValueError` 之外的异常：

```
In [229]: float((1, 2))
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-229-82f777b0e564> in <module>
----> 1 float((1, 2))
TypeError: float() argument must be a string or a real number, not 'tuple'
```

你可能只想抑制 `ValueError`，因为 `TypeError`（输入不是字符串或数值）可能表示程序中的一个合法错误。为此，在 `except` 后写上异常类型：

```
def attempt_float(x):
    try:
        return float(x)
    except ValueError:
        return x
```

然后我们得到：

```
In [231]: attempt_float((1, 2))
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-231-8b0026e9e6b7> in <module>
----> 1 attempt_float((1, 2))
<ipython-input-230-6209ddecd2b5> in attempt_float(x)
      1 def attempt_float(x):
      2     try:
----> 3         return float(x)
      4     except ValueError:
      5         return x
TypeError: float() argument must be a string or a real number, not 'tuple'
```

你可以通过编写异常类型元组来捕获多种异常类型（需要括号）：

```
def attempt_float(x):
    try:
        return float(x)
    except (TypeError, ValueError):
        return x
```

在某些情况下，你可能不想抑制异常，但你希望无论 `try` 块中的代码是否成功，都执行一些代码。为此，使用 `finally`：

```
f = open(path, mode="w")

try:
    write_to_file(f)
finally:
    f.close()
```

这里，文件对象 `f` *总是*会被关闭。类似地，你可以使用 `else` 让代码仅在 `try:` 块成功时执行：

```
f = open(path, mode="w")

try:
    write_to_file(f)
except:
    print("Failed")
else:
    print("Succeeded")
finally:
    f.close()
```

#### IPython 中的异常



如果你在使用 `%run` 运行脚本或执行任何语句时引发异常，IPython 默认会打印完整的调用栈跟踪（traceback），并在栈中每个位置的上下文显示几行代码：

```
In [10]: %run examples/ipython_bug.py
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/home/wesm/code/pydata-book/examples/ipython_bug.py in <module>()
     13     throws_an_exception()
     14
---> 15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in calling_things()
     11 def calling_things():
     12     works_fine()
---> 13     throws_an_exception()
     14
     15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in throws_an_exception()
      7     a = 5
      8     b = 6
----> 9     assert(a + b == 10)
     10
     11 def calling_things():

AssertionError:
```

拥有额外的上下文信息本身就是一个相对于标准 Python 解释器（它不提供任何额外上下文）的巨大优势。你可以使用 `%xmode` 魔术命令来控制显示的上下文量，从 `Plain`（与标准 Python 解释器相同）到 `Verbose`（它会内联显示函数参数值等更多信息）。正如你将在附录 B 中看到的，你可以在错误发生后*进入栈中*（使用 `%debug` 或 `%pdb` 魔术命令）进行交互式事后调试。

## 3.3 文件与操作系统

本书大部分内容使用像 `pandas.read_csv` 这样的高级工具从磁盘读取数据文件到 Python 数据结构中。然而，理解如何在 Python 中处理文件的基础知识很重要。幸运的是，这相对简单直接，这也是 Python 在文本和文件处理方面如此受欢迎的原因之一。

要打开一个文件进行读取或写入，可以使用内置的 `open` 函数，传入相对或绝对文件路径，以及可选的文件编码：

```
In [233]: path = "examples/segismundo.txt"

In [234]: f = open(path, encoding="utf-8")
```

这里，我传入 `encoding="utf-8"` 作为最佳实践，因为读取文件的默认 Unicode 编码因平台而异。

默认情况下，文件以只读模式 `"r"` 打开。然后我们可以将文件对象 `f` 视为一个列表，并像这样迭代其行：

```
for line in f:
    print(line)
```

从文件中读取的行会保留行尾（EOL）标记，因此你经常会看到像这样的代码来获取一个没有行尾标记的行列表：

```
In [235]: lines = [x.rstrip() for x in open(path, encoding="utf-8")]

In [236]: lines
Out[236]: 
['Sueña el rico en su riqueza,',
 'que más cuidados le ofrece;',
 '',
 'sueña el pobre que padece',
 'su miseria y su pobreza;',
 '',
 'sueña el que a medrar empieza,',
 'sueña el que afana y pretende,',
 'sueña el que agravia y ofende;',
 '',
 'y en el mundo, en conclusión,',
 'todos sueñan lo que son,',
 'aunque ninguno lo entiende.',
 '']
```

当你使用 `open` 创建文件对象时，建议在使用完毕后关闭文件。关闭文件会将其资源释放回操作系统：

```
In [237]: f.close()
```

使清理已打开文件更容易的方法之一是使用 `with` 语句：

```
In [238]: with open(path, encoding="utf-8") as f:
   .....:     lines = [x.rstrip() for x in f]
```

这将在退出 `with` 块时自动关闭文件 `f`。未能确保文件关闭在许多小程序或脚本中不会引起问题，但在需要与大量文件交互的程序中可能会成为问题。

如果我们输入了 `f = open(path, "w")`，则会在 *examples/segismundo.txt* 处创建一个*新文件*（小心！），覆盖该位置的任何现有文件。还有 `"x"` 文件模式，它创建一个可写文件，但如果文件路径已存在则会失败。有关所有有效文件读/写模式的列表，请参见表 3-3。

表 3-3\. Python 文件模式

| 模式 | 描述 |

| --- | --- |

| `r` | 只读模式 |

| `w` | 只写模式；创建一个新文件（会擦除同名文件的数据） |

| `x` | 只写模式；创建一个新文件，但如果文件路径已存在则会失败 |

| `a` | 追加到现有文件（如果文件不存在则创建） |

| `r+` | 读写模式 |

| `b` | 添加到模式中用于二进制文件（即 `"rb"` 或 `"wb"`） |

| `t` | 文件的文本模式（自动将字节解码为 Unicode）；如果未指定，这是默认模式 |

对于可读文件，一些最常用的方法是 `read`、`seek` 和 `tell`。`read` 从文件中返回一定数量的字符。什么构成一个“字符”由文件编码决定，或者如果文件以二进制模式打开，则就是原始字节：

```
In [239]: f1 = open(path)

In [240]: f1.read(10)
Out[240]: 'Sueña el r'

In [241]: f2 = open(path, mode="rb")  # Binary mode

In [242]: f2.read(10)
Out[242]: b'Sue\xc3\xb1a el '
```

`read` 方法会将文件对象的位置向前移动读取的字节数。`tell` 给出你当前位置：

```
In [243]: f1.tell()
Out[243]: 11

In [244]: f2.tell()
Out[244]: 10
```

尽管我们从以文本模式打开的文件 `f1` 中读取了 10 个字符，但位置是 11，因为使用默认编码解码 10 个字符需要那么多字节。你可以在 `sys` 模块中检查默认编码：

```
In [245]: import sys

In [246]: sys.getdefaultencoding()
Out[246]: 'utf-8'
```

为了在不同平台上获得一致的行为，最好在打开文件时传入编码（例如广泛使用的 `encoding="utf-8"`）。

`seek` 将文件位置更改为文件中指示的字节位置：

```
In [247]: f1.seek(3)
Out[247]: 3

In [248]: f1.read(1)
Out[248]: 'ñ'

In [249]: f1.tell()
Out[249]: 5
```

最后，我们记得关闭文件：

```
In [250]: f1.close()

In [251]: f2.close()
```

要向文件写入文本，你可以使用文件的 `write` 或 `writelines` 方法。例如，我们可以创建一个没有空行的 *examples/segismundo.txt* 版本，如下所示：

```
In [252]: path
Out[252]: 'examples/segismundo.txt'

In [253]: with open("tmp.txt", mode="w") as handle:
   .....:     handle.writelines(x for x in open(path) if len(x) > 1)

In [254]: with open("tmp.txt") as f:
   .....:     lines = f.readlines()

In [255]: lines
Out[255]: 
['Sueña el rico en su riqueza,\n',
 'que más cuidados le ofrece;\n',
 'sueña el pobre que padece\n',
 'su miseria y su pobreza;\n',
 'sueña el que a medrar empieza,\n',
 'sueña el que afana y pretende,\n',
 'sueña el que agravia y ofende;\n',
 'y en el mundo, en conclusión,\n',
 'todos sueñan lo que son,\n',
 'aunque ninguno lo entiende.\n']
```

有关许多最常用文件方法的列表，请参见表 3-4。

表 3-4\. 重要的 Python 文件方法或属性

| 方法/属性 | 描述 |

| --- | --- |

| `read([size])` | 根据文件模式，以字节或字符串形式返回文件数据，可选的 `size` 参数表示要读取的字节数或字符串字符数 |

| `readable()` | 如果文件支持 `read` 操作则返回 `True` |

| `readlines([size])` | 返回文件中的行列表，可选的 `size` 参数 |

| `write(string)` | 将传入的字符串写入文件 |

| `writable()` | 如果文件支持 `write` 操作则返回 `True` |

| `writelines(strings)` | 将传入的字符串序列写入文件 |

| `close()` | 关闭文件对象 |

| `flush()` | 将内部 I/O 缓冲区刷新到磁盘 |

| `seek(pos)` | 移动到指示的文件位置（整数） |

| `seekable()` | 如果文件对象支持寻址（即随机访问）则返回 `True`（某些类文件对象不支持） |

| `tell()` | 以整数形式返回当前文件位置 |

| `closed` | 如果文件已关闭则为 `True` |



| `encoding` | 用于将文件中的字节解释为 Unicode 的编码（通常是 UTF-8） |

### 文件中的字节与 Unicode

Python 文件（无论是可读还是可写）的默认行为是*文本模式*，这意味着你打算处理 Python 字符串（即 Unicode）。这与*二进制模式*形成对比，后者可以通过在文件模式后附加 `b` 来获得。回顾上一节中的文件（包含使用 UTF-8 编码的非 ASCII 字符），我们有：

```
In [258]: with open(path) as f:
   .....:     chars = f.read(10)

In [259]: chars
Out[259]: 'Sueña el r'

In [260]: len(chars)
Out[260]: 10
```

UTF-8 是一种可变长度的 Unicode 编码，因此当我请求文件中的一定数量的字符时，Python 会从文件中读取足够的字节（可能少至 10 个，多至 40 个字节）来解码那么多字符。如果我改为以 `"rb"` 模式打开文件，`read` 会请求确切数量的字节：

```
In [261]: with open(path, mode="rb") as f:
   .....:     data = f.read(10)

In [262]: data
Out[262]: b'Sue\xc3\xb1a el '
```

根据文本编码，你可能能够自己将字节解码为 `str` 对象，但前提是每个编码的 Unicode 字符都是完整形成的：

```
In [263]: data.decode("utf-8")
Out[263]: 'Sueña el '

In [264]: data[:4].decode("utf-8")
---------------------------------------------------------------------------
UnicodeDecodeError                        Traceback (most recent call last)
<ipython-input-264-846a5c2fed34> in <module>
----> 1 data[:4].decode("utf-8")
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc3 in position 3: unexpecte
d end of data
```

文本模式结合 `open` 的 `encoding` 选项，提供了一种从一种 Unicode 编码转换到另一种的便捷方式：

```
In [265]: sink_path = "sink.txt"

In [266]: with open(path) as source:
   .....:     with open(sink_path, "x", encoding="iso-8859-1") as sink:
   .....:         sink.write(source.read())

In [267]: with open(sink_path, encoding="iso-8859-1") as f:
   .....:     print(f.read(10))
Sueña el r
```

注意，当以二进制模式以外的任何模式打开文件时使用 `seek`。如果文件位置落在定义 Unicode 字符的字节中间，那么后续的读取将导致错误：

```
In [269]: f = open(path, encoding='utf-8')

In [270]: f.read(5)
Out[270]: 'Sueña'

In [271]: f.seek(4)
Out[271]: 4

In [272]: f.read(1)
---------------------------------------------------------------------------
UnicodeDecodeError                        Traceback (most recent call last)
<ipython-input-272-5a354f952aa4> in <module>
----> 1 f.read(1)
/miniconda/envs/book-env/lib/python3.10/codecs.py in decode(self, input, final)
    320         # decode input (taking the buffer into account)
    321         data = self.buffer + input
--> 322         (result, consumed) = self._buffer_decode(data, self.errors, final
)
    323         # keep undecoded input until the next call
    324         self.buffer = data[consumed:]
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xb1 in position 0: invalid s
tart byte

In [273]: f.close()
```

如果你发现自己经常对非 ASCII 文本数据进行数据分析，掌握 Python 的 Unicode 功能将证明非常有价值。更多信息请参阅 [Python 的在线文档](https://docs.python.org)。

## 3.4 结论

掌握了 Python 环境和语言的一些基础知识后，现在是时候继续学习 NumPy 和 Python 中的面向数组计算了。

# 第 4 章 NumPy 基础：数组与向量化计算

NumPy，即 Numerical Python 的缩写，是 Python 中最重要的数值计算基础包之一。许多提供科学功能的计算包都使用 NumPy 的数组对象作为数据交换的标准接口*通用语*。我涵盖的大部分 NumPy 知识也适用于 pandas。

以下是你将在 NumPy 中找到的一些内容：

*   `ndarray`，一种高效的多维数组，提供快速的面向数组算术运算和灵活的*广播*能力

*   用于对整个数据数组进行快速操作的数学函数，无需编写循环

*   用于将数组数据读写到磁盘以及处理内存映射文件的工具

*   线性代数、随机数生成和傅里叶变换功能

*   用于将 NumPy 与用 C、C++ 或 FORTRAN 编写的库连接的 C API

因为 NumPy 提供了一个全面且文档完善的 C API，所以将数据传递给用低级语言编写的外部库，以及外部库将数据作为 NumPy 数组返回给 Python，都变得非常简单。这一特性使得 Python 成为包装遗留 C、C++ 或 FORTRAN 代码库并为其提供动态且易于访问的接口的首选语言。

虽然 NumPy 本身不提供建模或科学功能，但理解 NumPy 数组和面向数组计算将帮助你更有效地使用具有数组计算语义的工具，如 pandas。由于 NumPy 是一个庞大的主题，我将在后面更深入地介绍许多高级 NumPy 功能，如广播（参见附录 A）。其中许多高级功能对于阅读本书其余部分并非必需，但它们可能在你深入 Python 科学计算时对你有所帮助。

对于大多数数据分析应用，我将关注的主要功能领域是：

*   用于数据整理和清洗、子集化和过滤、转换以及任何其他类型计算的快速基于数组的操作

*   常见的数组算法，如排序、唯一值和集合操作

*   高效的描述性统计和数据聚合/汇总

*   用于合并和连接异构数据集的数据对齐和关系数据操作

*   将条件逻辑表示为数组表达式，而不是使用 `if-elif-else` 分支的循环

*   分组数据操作（聚合、转换和函数应用）

虽然 NumPy 为通用数值数据处理提供了计算基础，但许多读者会希望将 pandas 作为大多数统计或分析的基础，尤其是在表格数据方面。此外，pandas 提供了一些更特定领域的功能，如时间序列操作，这些在 NumPy 中并不存在。

##### 注意

Python 中的面向数组计算可以追溯到 1995 年，当时 Jim Hugunin 创建了 Numeric 库。在接下来的 10 年里，许多科学编程社区开始在 Python 中进行数组编程，但在 2000 年代初期，库生态系统变得支离破碎。2005 年，Travis Oliphant 能够将当时的 Numeric 和 Numarray 项目融合成 NumPy 项目，将社区团结在一个单一的数组计算框架周围。

NumPy 对于 Python 中的数值计算如此重要的原因之一是它专为处理大型数据数组的效率而设计。这有以下几个原因：

*   NumPy 在内部将数据存储在连续的内存块中，独立于其他内置 Python 对象。NumPy 用 C 语言编写的算法库可以操作这块内存，无需任何类型检查或其他开销。NumPy 数组也比内置 Python 序列使用更少的内存。

*   NumPy 操作对整个数组执行复杂计算，无需 Python `for` 循环，这对于大型序列来说可能很慢。NumPy 比常规 Python 代码更快，因为其基于 C 的算法避免了常规解释型 Python 代码中存在的开销。

为了让你了解性能差异，考虑一个包含一百万个整数的 NumPy 数组和一个等效的 Python 列表：

```
In [7]: import numpy as np

In [8]: my_arr = np.arange(1_000_000)

In [9]: my_list = list(range(1_000_000))
```



现在让我们将每个序列乘以 2：

```
In [10]: %timeit my_arr2 = my_arr * 2
715 us +- 13.2 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)

In [11]: %timeit my_list2 = [x * 2 for x in my_list]
48.8 ms +- 298 us per loop (mean +- std. dev. of 7 runs, 10 loops each)
```

基于 NumPy 的算法通常比其纯 Python 对应物快 10 到 100 倍（甚至更多），并且使用的内存显著更少。

## 4.1 NumPy ndarray：一个 N 维数组对象

NumPy 的关键特性之一是其 N 维数组对象，或称`ndarray`，它是 Python 中用于处理大型数据集的快速、灵活的容器。数组使你能够使用与标量元素间类似操作的语法，对整个数据块执行数学运算。

为了让你感受 NumPy 如何使用与内置 Python 对象上标量值类似的语法进行批量计算，我首先导入 NumPy 并创建一个小数组：

```
In [12]: import numpy as np

In [13]: data = np.array([[1.5, -0.1, 3], [0, -3, 6.5]])

In [14]: data
Out[14]: 
array([[ 1.5, -0.1,  3\. ],
       [ 0\. , -3\. ,  6.5]])
```

然后我用`data`编写数学运算：

```
In [15]: data * 10
Out[15]: 
array([[ 15.,  -1.,  30.],
       [  0., -30.,  65.]])

In [16]: data + data
Out[16]: 
array([[ 3\. , -0.2,  6\. ],
       [ 0\. , -6\. , 13\. ]])
```

在第一个例子中，所有元素都乘以了 10。在第二个例子中，数组中每个“单元格”中的对应值被相加。

##### 注意

在本章及全书中，我使用标准的 NumPy 约定，始终使用`import numpy as np`。你可以在代码中使用`from numpy import *`来避免写`np.`，但我建议不要养成这种习惯。`numpy`命名空间很大，包含许多与内置 Python 函数（如`min`和`max`）名称冲突的函数。遵循这些标准约定几乎总是一个好主意。

`ndarray`是用于同质数据的通用多维容器；也就是说，所有元素必须是相同类型。每个数组都有一个`shape`，一个表示每个维度大小的元组，以及一个`dtype`，一个描述数组*数据类型*的对象：

```
In [17]: data.shape
Out[17]: (2, 3)

In [18]: data.dtype
Out[18]: dtype('float64')
```

本章将向你介绍使用 NumPy 数组的基础知识，这应该足以让你跟上本书的其余部分。虽然对于许多数据分析应用来说，深入理解 NumPy 并非必需，但精通面向数组的编程和思维是成为 Python 科学计算专家的关键一步。

##### 注意

无论何时你在本书正文中看到“数组”、“NumPy 数组”或“ndarray”，在大多数情况下它们都指的是`ndarray`对象。

### 创建 ndarray

创建数组最简单的方法是使用`array`函数。它接受任何类似序列的对象（包括其他数组）并生成一个新的 NumPy 数组，其中包含传入的数据。例如，列表是一个很好的转换候选者：

```
In [19]: data1 = [6, 7.5, 8, 0, 1]

In [20]: arr1 = np.array(data1)

In [21]: arr1
Out[21]: array([6\. , 7.5, 8\. , 0\. , 1\. ])
```

嵌套序列，如等长列表的列表，将被转换为多维数组：

```
In [22]: data2 = [[1, 2, 3, 4], [5, 6, 7, 8]]

In [23]: arr2 = np.array(data2)

In [24]: arr2
Out[24]: 
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])
```

由于`data2`是列表的列表，NumPy 数组`arr2`有两个维度，其形状从数据中推断得出。我们可以通过检查`ndim`和`shape`属性来确认这一点：

```
In [25]: arr2.ndim
Out[25]: 2

In [26]: arr2.shape
Out[26]: (2, 4)
```

除非明确指定（在“ndarray 的数据类型”中讨论），`numpy.array`会尝试为其创建的数组推断一个合适的数据类型。数据类型存储在一个特殊的`dtype`元数据对象中；例如，在前面的两个例子中，我们有：

```
In [27]: arr1.dtype
Out[27]: dtype('float64')

In [28]: arr2.dtype
Out[28]: dtype('int64')
```

除了`numpy.array`，还有许多其他函数用于创建新数组。例如，`numpy.zeros`和`numpy.ones`分别创建给定长度或形状的全 0 或全 1 数组。`numpy.empty`创建一个数组，但不将其值初始化为任何特定值。要使用这些方法创建更高维的数组，请传递一个形状元组：

```
In [29]: np.zeros(10)
Out[29]: array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])

In [30]: np.zeros((3, 6))
Out[30]: 
array([[0., 0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0., 0.]])

In [31]: np.empty((2, 3, 2))
Out[31]: 
array([[[0., 0.],
        [0., 0.],
        [0., 0.]],
       [[0., 0.],
        [0., 0.],
        [0., 0.]]])
```

##### 警告

不要假设`numpy.empty`会返回一个全零数组。此函数返回未初始化的内存，因此可能包含非零的“垃圾”值。只有当你打算用数据填充新数组时，才应使用此函数。

`numpy.arange`是内置 Python `range`函数的数组版本：

```
In [32]: np.arange(15)
Out[32]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14])
```

有关标准数组创建函数的简短列表，请参见表 4-1。由于 NumPy 专注于数值计算，如果未指定数据类型，在许多情况下将是`float64`（浮点数）。

表 4-1\. 一些重要的 NumPy 数组创建函数

| 函数 | 描述 |
| --- | --- |
| `array` | 将输入数据（列表、元组、数组或其他序列类型）转换为`ndarray`，通过推断数据类型或显式指定数据类型；默认情况下复制输入数据 |
| `asarray` | 将输入转换为`ndarray`，但如果输入已经是`ndarray`则不复制 |
| `arange` | 类似于内置的`range`，但返回`ndarray`而不是列表 |
| `ones, ones_like` | 生成给定形状和数据类型的全 1 数组；`ones_like`接受另一个数组并生成相同形状和数据类型的`ones`数组 |
| `zeros, zeros_like` | 类似于`ones`和`ones_like`，但生成全 0 数组 |
| `empty, empty_like` | 通过分配新内存创建新数组，但不像`ones`和`zeros`那样填充任何值 |
| `full, full_like` | 生成给定形状和数据类型的数组，所有值设置为指定的“填充值”；`full_like`接受另一个数组并生成相同形状和数据类型的填充数组 |
| `eye, identity` | 创建一个 N × N 的单位矩阵（对角线为 1，其他位置为 0） |

### ndarray 的数据类型

*数据类型*或`dtype`是一个特殊对象，包含`ndarray`将一块内存解释为特定类型数据所需的信息（或*元数据*，关于数据的数据）：

```
In [33]: arr1 = np.array([1, 2, 3], dtype=np.float64)

In [34]: arr2 = np.array([1, 2, 3], dtype=np.int32)

In [35]: arr1.dtype
Out[35]: dtype('float64')

In [36]: arr2.dtype
Out[36]: dtype('int32')
```



数据类型是 NumPy 在与其他系统数据交互时灵活性的来源。在大多数情况下，它们直接映射到底层的磁盘或内存表示，这使得将二进制数据流读写到磁盘，以及与用 C 或 FORTRAN 等低级语言编写的代码连接成为可能。数值数据类型的命名方式相同：一个类型名称，如`float`或`int`，后跟一个数字，表示每个元素的位数。一个标准的双精度浮点值（Python `float`对象底层使用的类型）占用 8 字节或 64 位。因此，这种类型在 NumPy 中被称为`float64`。有关 NumPy 支持的数据类型的完整列表，请参见表 4-2。

> **注意**
>
> 不必担心记忆 NumPy 的数据类型，特别是如果你是新用户。通常只需要关心你正在处理的数据的通用*种类*，无论是浮点数、复数、整数、布尔值、字符串还是通用 Python 对象。当你需要更精确地控制数据在内存和磁盘上的存储方式时，特别是对于大型数据集，了解你可以控制存储类型是很有帮助的。

#### 表 4-2. NumPy 数据类型

| 类型 | 类型代码 | 描述 |
| --- | --- | --- |
| `int8, uint8` | `i1, u1` | 有符号和无符号 8 位（1 字节）整数类型 |
| `int16, uint16` | `i2, u2` | 有符号和无符号 16 位整数类型 |
| `int32, uint32` | `i4, u4` | 有符号和无符号 32 位整数类型 |
| `int64, uint64` | `i8, u8` | 有符号和无符号 64 位整数类型 |
| `float16` | `f2` | 半精度浮点数 |
| `float32` | `f4 or f` | 标准单精度浮点数；与 C `float`兼容 |
| `float64` | `f8 or d` | 标准双精度浮点数；与 C `double`和 Python `float`对象兼容 |
| `float128` | `f16 or g` | 扩展精度浮点数 |
| `complex64`, `complex128`, `complex256` | `c8, c16, c32` | 分别由两个 32、64 或 128 位浮点数表示的复数 |
| `bool` | `?` | 存储`True`和`False`值的布尔类型 |
| `object` | `O` | Python 对象类型；值可以是任何 Python 对象 |
| `string_` | `S` | 固定长度 ASCII 字符串类型（每个字符 1 字节）；例如，要创建一个长度为 10 的字符串数据类型，使用`'S10'` |
| `unicode_` | `U` | 固定长度 Unicode 类型（字节数取决于平台）；与`string_`具有相同的规范语义（例如，`'U10'`） |

> **注意**
>
> 整数类型既有*有符号*的也有*无符号*的，许多读者可能不熟悉这个术语。*有符号*整数可以表示正整数和负整数，而*无符号*整数只能表示非负整数。例如，`int8`（有符号 8 位整数）可以表示从-128 到 127（含）的整数，而`uint8`（无符号 8 位整数）可以表示 0 到 255。

你可以使用`ndarray`的`astype`方法显式地将数组从一种数据类型转换或*转换*为另一种：

```
In [37]: arr = np.array([1, 2, 3, 4, 5])

In [38]: arr.dtype
Out[38]: dtype('int64')

In [39]: float_arr = arr.astype(np.float64)

In [40]: float_arr
Out[40]: array([1., 2., 3., 4., 5.])

In [41]: float_arr.dtype
Out[41]: dtype('float64')
```

在这个例子中，整数被转换为浮点数。如果我将一些浮点数转换为整数数据类型，小数部分将被截断：

```
In [42]: arr = np.array([3.7, -1.2, -2.6, 0.5, 12.9, 10.1])

In [43]: arr
Out[43]: array([ 3.7, -1.2, -2.6,  0.5, 12.9, 10.1])

In [44]: arr.astype(np.int32)
Out[44]: array([ 3, -1, -2,  0, 12, 10], dtype=int32)
```

如果你有一个表示数字的字符串数组，你可以使用`astype`将它们转换为数字形式：

```
In [45]: numeric_strings = np.array(["1.25", "-9.6", "42"], dtype=np.string_)

In [46]: numeric_strings.astype(float)
Out[46]: array([ 1.25, -9.6 , 42\.  ])
```

> **警告**
>
> 使用`numpy.string_`类型时要小心，因为 NumPy 中的字符串数据是固定大小的，可能会在不警告的情况下截断输入。pandas 在处理非数值数据时具有更直观的开箱即用行为。

如果转换由于某种原因失败（例如，无法转换为`float64`的字符串），将引发`ValueError`。之前我有点懒，写了`float`而不是`np.float64`；NumPy 将 Python 类型别名为其自身的等效数据类型。

你也可以使用另一个数组的`dtype`属性：

```
In [47]: int_array = np.arange(10)

In [48]: calibers = np.array([.22, .270, .357, .380, .44, .50], dtype=np.float64)

In [49]: int_array.astype(calibers.dtype)
Out[49]: array([0., 1., 2., 3., 4., 5., 6., 7., 8., 9.])
```

你也可以使用简写的类型代码字符串来引用`dtype`：

```
In [50]: zeros_uint32 = np.zeros(8, dtype="u4")

In [51]: zeros_uint32
Out[51]: array([0, 0, 0, 0, 0, 0, 0, 0], dtype=uint32)
```

> **注意**
>
> 调用`astype`*总是*会创建一个新数组（数据的副本），即使新数据类型与旧数据类型相同。

### NumPy 数组的算术运算

数组很重要，因为它们使你能够表达对数据的批量操作，而无需编写任何`for`循环。NumPy 用户称之为*向量化*。任何大小相等的数组之间的算术运算都按元素进行：

```
In [52]: arr = np.array([[1., 2., 3.], [4., 5., 6.]])

In [53]: arr
Out[53]: 
array([[1., 2., 3.],
       [4., 5., 6.]])

In [54]: arr * arr
Out[54]: 
array([[ 1.,  4.,  9.],
       [16., 25., 36.]])

In [55]: arr - arr
Out[55]: 
array([[0., 0., 0.],
       [0., 0., 0.]])
```

与标量的算术运算会将标量参数传播到数组中的每个元素：

```
In [56]: 1 / arr
Out[56]: 
array([[1\.    , 0.5   , 0.3333],
       [0.25  , 0.2   , 0.1667]])

In [57]: arr ** 2
Out[57]: 
array([[ 1.,  4.,  9.],
       [16., 25., 36.]])
```

相同大小数组之间的比较会产生布尔数组：

```
In [58]: arr2 = np.array([[0., 4., 1.], [7., 2., 12.]])

In [59]: arr2
Out[59]: 
array([[ 0.,  4.,  1.],
       [ 7.,  2., 12.]])

In [60]: arr2 > arr
Out[60]: 
array([[False,  True, False],
       [ True, False,  True]])
```

对不同大小数组之间的操作求值称为*广播*，将在附录 A 中更详细地讨论。对于本书的大部分内容，深入理解广播并非必需。

### 基本索引和切片

NumPy 数组索引是一个深入的话题，因为你可能有很多方式来选择数据的子集或单个元素。一维数组很简单；表面上它们的行为类似于 Python 列表：

```
In [61]: arr = np.arange(10)

In [62]: arr
Out[62]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [63]: arr[5]
Out[63]: 5

In [64]: arr[5:8]
Out[64]: array([5, 6, 7])

In [65]: arr[5:8] = 12

In [66]: arr
Out[66]: array([ 0,  1,  2,  3,  4, 12, 12, 12,  8,  9])
```

如你所见，如果你将一个标量值赋给一个切片，如`arr[5:8] = 12`，该值会被传播（或*广播*）到整个选择区域。

> **注意**
>
> 与 Python 内置列表的一个重要区别是，数组切片是原始数组的视图。这意味着数据没有被复制，对视图的任何修改都将反映在源数组中。

为了举例说明这一点，我首先创建`arr`的一个切片：

```
In [67]: arr_slice = arr[5:8]

In [68]: arr_slice
Out[68]: array([12, 12, 12])
```

现在，当我更改`arr_slice`中的值时，这些更改会反映在原始数组`arr`中：

```
In [69]: arr_slice[1] = 12345

In [70]: arr
Out[70]: 
array([    0,     1,     2,     3,     4,    12, 12345,    12,     8,
           9])
```

“裸”切片`[:]`将赋值给数组中的所有值：

```
In [71]: arr_slice[:] = 64

In [72]: arr
Out[72]: array([ 0,  1,  2,  3,  4, 64, 64, 64,  8,  9])
```



如果你是 NumPy 的新手，可能会对此感到惊讶，尤其是当你使用过其他更倾向于复制数据的数组编程语言时。由于 NumPy 被设计为能够处理非常大的数组，可以想象如果 NumPy 总是坚持复制数据，将会导致性能和内存问题。

> **注意**
>
> 如果你想要一个 ndarray 切片的副本而不是视图，你需要显式地复制数组——例如，`arr[5:8].copy()`。正如你将看到的，pandas 也是这样工作的。

对于更高维度的数组，你有更多的选择。在二维数组中，每个索引处的元素不再是标量，而是一维数组：

```
In [73]: arr2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

In [74]: arr2d[2]
Out[74]: array([7, 8, 9])
```

因此，可以递归地访问单个元素。但这有点太麻烦了，所以你可以传递一个逗号分隔的索引列表来选择单个元素。所以这两种方式是等价的：

```
In [75]: arr2d[0][2]
Out[75]: 3

In [76]: arr2d[0, 2]
Out[76]: 3
```

参见图 4-1 了解二维数组索引的图示。我发现将轴 0 视为数组的“行”，轴 1 视为“列”很有帮助。

![](img/pda3_0401.png)

**图 4-1. NumPy 数组中的元素索引**

在多维数组中，如果你省略了后面的索引，返回的对象将是一个由更高维度所有数据组成的低维 ndarray。所以在 2 × 2 × 3 的数组`arr3d`中：

```
In [77]: arr3d = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]]])

In [78]: arr3d
Out[78]: 
array([[[ 1,  2,  3],
        [ 4,  5,  6]],
       [[ 7,  8,  9],
        [10, 11, 12]]])
```

`arr3d[0]`是一个 2 × 3 的数组：

```
In [79]: arr3d[0]
Out[79]: 
array([[1, 2, 3],
       [4, 5, 6]])
```

标量值和数组都可以赋值给`arr3d[0]`：

```
In [80]: old_values = arr3d[0].copy()

In [81]: arr3d[0] = 42

In [82]: arr3d
Out[82]: 
array([[[42, 42, 42],
        [42, 42, 42]],
       [[ 7,  8,  9],
        [10, 11, 12]]])

In [83]: arr3d[0] = old_values

In [84]: arr3d
Out[84]: 
array([[[ 1,  2,  3],
        [ 4,  5,  6]],
       [[ 7,  8,  9],
        [10, 11, 12]]])
```

类似地，`arr3d[1, 0]`给你所有索引以`(1, 0)`开头的值，形成一个一维数组：

```
In [85]: arr3d[1, 0]
Out[85]: array([7, 8, 9])
```

这个表达式与我们分两步索引是相同的：

```
In [86]: x = arr3d[1]

In [87]: x
Out[87]: 
array([[ 7,  8,  9],
       [10, 11, 12]])

In [88]: x[0]
Out[88]: array([7, 8, 9])
```

请注意，在所有这些选择数组子部分的情况下，返回的数组都是视图。

> **注意**
>
> NumPy 数组的这种多维索引语法不适用于常规的 Python 对象，例如列表的列表。

#### 使用切片进行索引

与一维对象（如 Python 列表）类似，ndarray 可以使用熟悉的语法进行切片：

```
In [89]: arr
Out[89]: array([ 0,  1,  2,  3,  4, 64, 64, 64,  8,  9])

In [90]: arr[1:6]
Out[90]: array([ 1,  2,  3,  4, 64])
```

考虑之前的二维数组`arr2d`。切片这个数组有点不同：

```
In [91]: arr2d
Out[91]: 
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

In [92]: arr2d[:2]
Out[92]: 
array([[1, 2, 3],
       [4, 5, 6]])
```

如你所见，它是沿着轴 0（第一个轴）进行切片的。因此，切片选择沿某个轴的元素范围。将表达式`arr2d[:2]`读作“选择`arr2d`的前两行”会很有帮助。

你可以传递多个切片，就像传递多个索引一样：

```
In [93]: arr2d[:2, 1:]
Out[93]: 
array([[2, 3],
       [5, 6]])
```

当这样切片时，你总是获得相同维度的数组视图。通过混合整数索引和切片，你可以获得更低维度的切片。

例如，我可以选择第二行但只选择前两列，像这样：

```
In [94]: lower_dim_slice = arr2d[1, :2]
```

这里，虽然`arr2d`是二维的，但`lower_dim_slice`是一维的，其形状是一个包含一个轴大小的元组：

```
In [95]: lower_dim_slice.shape
Out[95]: (2,)
```

类似地，我可以选择第三列但只选择前两行，像这样：

```
In [96]: arr2d[:2, 2]
Out[96]: array([3, 6])
```

参见图 4-2 了解图示。请注意，单独的冒号表示取整个轴，因此你可以通过这样做只切片更高维度的轴：

```
In [97]: arr2d[:, :1]
Out[97]: 
array([[1],
       [4],
       [7]])
```

当然，对切片表达式赋值会赋值给整个选择：

```
In [98]: arr2d[:2, 1:] = 0

In [99]: arr2d
Out[99]: 
array([[1, 0, 0],
       [4, 0, 0],
       [7, 8, 9]])
```

![](img/pda3_0402.png)

**图 4-2. 二维数组切片**

### 布尔索引

让我们考虑一个例子，我们有一个数组中的一些数据和一个包含重复项的名称数组：

```
In [100]: names = np.array(["Bob", "Joe", "Will", "Bob", "Will", "Joe", "Joe"])

In [101]: data = np.array([[4, 7], [0, 2], [-5, 6], [0, 0], [1, 2],
   .....:                  [-12, -4], [3, 4]])

In [102]: names
Out[102]: array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'], dtype='<U4')

In [103]: data
Out[103]: 
array([[  4,   7],
       [  0,   2],
       [ -5,   6],
       [  0,   0],
       [  1,   2],
       [-12,  -4],
       [  3,   4]])
```

假设每个名称对应`data`数组中的一行，我们想要选择所有对应名称为`"Bob"`的行。与算术运算一样，与数组的比较（如`==`）也是向量化的。因此，将`names`与字符串`"Bob"`进行比较会产生一个布尔数组：

```
In [104]: names == "Bob"
Out[104]: array([ True, False, False,  True, False, False, False])
```

这个布尔数组可以在索引数组时传递：

```
In [105]: data[names == "Bob"]
Out[105]: 
array([[4, 7],
       [0, 0]])
```

布尔数组必须与其索引的数组轴具有相同的长度。你甚至可以将布尔数组与切片或整数（或整数序列；稍后会详细介绍）混合使用。

在这些例子中，我从`names == "Bob"`的行中选择，并索引列：

```
In [106]: data[names == "Bob", 1:]
Out[106]: 
array([[7],
       [0]])

In [107]: data[names == "Bob", 1]
Out[107]: array([7, 0])
```

要选择除`"Bob"`之外的所有内容，你可以使用`!=`或使用`~`来否定条件：

```
In [108]: names != "Bob"
Out[108]: array([False,  True,  True, False,  True,  True,  True])

In [109]: ~(names == "Bob")
Out[109]: array([False,  True,  True, False,  True,  True,  True])

In [110]: data[~(names == "Bob")]
Out[110]: 
array([[  0,   2],
       [ -5,   6],
       [  1,   2],
       [-12,  -4],
       [  3,   4]])
```

当你想要反转由变量引用的布尔数组时，`~`运算符会很有用：

```
In [111]: cond = names == "Bob"

In [112]: data[~cond]
Out[112]: 
array([[  0,   2],
       [ -5,   6],
       [  1,   2],
       [-12,  -4],
       [  3,   4]])
```

要选择三个名称中的两个以组合多个布尔条件，请使用布尔算术运算符，如`&`（与）和`|`（或）：

```
In [113]: mask = (names == "Bob") | (names == "Will")

In [114]: mask
Out[114]: array([ True, False,  True,  True,  True, False, False])

In [115]: data[mask]
Out[115]: 
array([[ 4,  7],
       [-5,  6],
       [ 0,  0],
       [ 1,  2]])
```

通过布尔索引从数组中选择数据并将结果赋值给新变量*总是*会创建数据的副本，即使返回的数组没有改变。

> **注意**
>
> Python 关键字`and`和`or`不适用于布尔数组。请改用`&`（与）和`|`（或）。



使用布尔数组设置值的工作原理是，将右侧的一个或多个值替换到布尔数组值为 `True` 的位置。要将 `data` 中的所有负值设置为 0，我们只需执行：

```
In [116]: data[data < 0] = 0

In [117]: data
Out[117]: 
array([[4, 7],
       [0, 2],
       [0, 6],
       [0, 0],
       [1, 2],
       [0, 0],
       [3, 4]])
```

你也可以使用一维布尔数组设置整行或整列：

```
In [118]: data[names != "Joe"] = 7

In [119]: data
Out[119]: 
array([[7, 7],
       [0, 2],
       [7, 7],
       [7, 7],
       [7, 7],
       [0, 0],
       [3, 4]])
```

正如我们稍后将看到的，使用 pandas 可以方便地对二维数据执行此类操作。

## 花式索引

*花式索引*是 NumPy 采用的一个术语，用于描述使用整数数组进行索引。假设我们有一个 8 × 4 的数组：

```
In [120]: arr = np.zeros((8, 4))

In [121]: for i in range(8):
   .....:     arr[i] = i

In [122]: arr
Out[122]: 
array([[0., 0., 0., 0.],
       [1., 1., 1., 1.],
       [2., 2., 2., 2.],
       [3., 3., 3., 3.],
       [4., 4., 4., 4.],
       [5., 5., 5., 5.],
       [6., 6., 6., 6.],
       [7., 7., 7., 7.]])
```

要按特定顺序选择行的子集，你可以简单地传递一个整数列表或 `ndarray` 来指定所需的顺序：

```
In [123]: arr[[4, 3, 0, 6]]
Out[123]: 
array([[4., 4., 4., 4.],
       [3., 3., 3., 3.],
       [0., 0., 0., 0.],
       [6., 6., 6., 6.]])
```

希望这段代码达到了你的预期！使用负索引可以从末尾选择行：

```
In [124]: arr[[-3, -5, -7]]
Out[124]: 
array([[5., 5., 5., 5.],
       [3., 3., 3., 3.],
       [1., 1., 1., 1.]])
```

传递多个索引数组会做些稍微不同的事情；它选择与每个索引元组相对应的一维元素数组：

```
In [125]: arr = np.arange(32).reshape((8, 4))

In [126]: arr
Out[126]: 
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11],
       [12, 13, 14, 15],
       [16, 17, 18, 19],
       [20, 21, 22, 23],
       [24, 25, 26, 27],
       [28, 29, 30, 31]])

In [127]: arr[[1, 5, 7, 2], [0, 3, 1, 2]]
Out[127]: array([ 4, 23, 29, 10])
```

要了解更多关于 `reshape` 方法的信息，请查看 附录 A。

这里选择了元素 `(1, 0), (5, 3), (7, 1)` 和 `(2, 2)`。使用与轴数一样多的整数数组进行花式索引的结果总是一维的。

在这种情况下，花式索引的行为可能与一些用户（包括我自己）预期的略有不同，即选择矩阵行和列的子集所形成的矩形区域。以下是实现该目标的一种方法：

```
In [128]: arr[[1, 5, 7, 2]][:, [0, 3, 1, 2]]
Out[128]: 
array([[ 4,  7,  5,  6],
       [20, 23, 21, 22],
       [28, 31, 29, 30],
       [ 8, 11,  9, 10]])
```

请记住，与切片不同，花式索引在将结果赋值给新变量时总是将数据复制到新数组中。如果你使用花式索引赋值，被索引的值将被修改：

```
In [129]: arr[[1, 5, 7, 2], [0, 3, 1, 2]]
Out[129]: array([ 4, 23, 29, 10])

In [130]: arr[[1, 5, 7, 2], [0, 3, 1, 2]] = 0

In [131]: arr
Out[131]: 
array([[ 0,  1,  2,  3],
       [ 0,  5,  6,  7],
       [ 8,  9,  0, 11],
       [12, 13, 14, 15],
       [16, 17, 18, 19],
       [20, 21, 22,  0],
       [24, 25, 26, 27],
       [28,  0, 30, 31]])
```

### 转置数组和交换轴

转置是重塑的一种特殊形式，它同样返回底层数据的视图而不复制任何内容。数组具有 `transpose` 方法和特殊的 `T` 属性：

```
In [132]: arr = np.arange(15).reshape((3, 5))

In [133]: arr
Out[133]: 
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])

In [134]: arr.T
Out[134]: 
array([[ 0,  5, 10],
       [ 1,  6, 11],
       [ 2,  7, 12],
       [ 3,  8, 13],
       [ 4,  9, 14]])
```

在进行矩阵计算时，你可能会经常这样做——例如，使用 `numpy.dot` 计算内积矩阵时：

```
In [135]: arr = np.array([[0, 1, 0], [1, 2, -2], [6, 3, 2], [-1, 0, -1], [1, 0, 1]])

In [136]: arr
Out[136]: 
array([[ 0,  1,  0],
       [ 1,  2, -2],
       [ 6,  3,  2],
       [-1,  0, -1],
       [ 1,  0,  1]])

In [137]: np.dot(arr.T, arr)
Out[137]: 
array([[39, 20, 12],
       [20, 14,  2],
       [12,  2, 10]])
```

`@` 中缀运算符是进行矩阵乘法的另一种方式：

```
In [138]: arr.T @ arr
Out[138]: 
array([[39, 20, 12],
       [20, 14,  2],
       [12,  2, 10]])
```

使用 `.T` 进行简单转置是交换轴的一个特例。`ndarray` 有 `swapaxes` 方法，它接受一对轴编号并交换指定的轴以重新排列数据：

```
In [139]: arr
Out[139]: 
array([[ 0,  1,  0],
       [ 1,  2, -2],
       [ 6,  3,  2],
       [-1,  0, -1],
       [ 1,  0,  1]])

In [140]: arr.swapaxes(0, 1)
Out[140]: 
array([[ 0,  1,  6, -1,  1],
       [ 1,  2,  3,  0,  0],
       [ 0, -2,  2, -1,  1]])
```

`swapaxes` 同样返回数据的视图而不进行复制。

## 4.2 伪随机数生成

`numpy.random` 模块补充了 Python 内置的 `random` 模块，提供了从多种概率分布中高效生成整个样本值数组的函数。例如，你可以使用 `numpy.random.standard_normal` 获取一个 4 × 4 的标准正态分布样本数组：

```
In [141]: samples = np.random.standard_normal(size=(4, 4))

In [142]: samples
Out[142]: 
array([[-0.2047,  0.4789, -0.5194, -0.5557],
       [ 1.9658,  1.3934,  0.0929,  0.2817],
       [ 0.769 ,  1.2464,  1.0072, -1.2962],
       [ 0.275 ,  0.2289,  1.3529,  0.8864]])
```

相比之下，Python 内置的 `random` 模块一次只采样一个值。从这个基准测试中可以看出，对于生成非常大的样本，`numpy.random` 的速度快了一个数量级以上：

```
In [143]: from random import normalvariate

In [144]: N = 1_000_000

In [145]: %timeit samples = [normalvariate(0, 1) for _ in range(N)]
1.04 s +- 11.4 ms per loop (mean +- std. dev. of 7 runs, 1 loop each)

In [146]: %timeit np.random.standard_normal(N)
21.9 ms +- 155 us per loop (mean +- std. dev. of 7 runs, 10 loops each)
```

这些随机数并非真正的随机（而是*伪随机*），而是由一个可配置的随机数生成器确定性地生成的。像 `numpy.random.standard_normal` 这样的函数使用 `numpy.random` 模块的默认随机数生成器，但你的代码可以配置为使用显式的生成器：

```
In [147]: rng = np.random.default_rng(seed=12345)

In [148]: data = rng.standard_normal((2, 3))
```

`seed` 参数决定了生成器的初始状态，并且每次使用 `rng` 对象生成数据时状态都会改变。生成器对象 `rng` 也与可能使用 `numpy.random` 模块的其他代码隔离：

```
In [149]: type(rng)
Out[149]: numpy.random._generator.Generator
```

有关 `rng` 等随机生成器对象上可用方法的部分列表，请参见 表 4-3。我将在本章的剩余部分使用我上面创建的 `rng` 对象来生成随机数据。

表 4-3. NumPy 随机数生成器方法

| 方法 | 描述 |
| --- | --- |
| `permutation` | 返回序列的随机排列，或返回一个排列后的范围 |
| `shuffle` | 就地随机排列序列 |
| `uniform` | 从均匀分布中抽取样本 |
| `integers` | 从给定的低到高范围内抽取随机整数 |
| `standard_normal` | 从均值为 0、标准差为 1 的正态分布中抽取样本 |
| `binomial` | 从二项分布中抽取样本 |



| `normal` | 从正态（高斯）分布中抽取样本 |
| `beta` | 从贝塔分布中抽取样本 |
| `chisquare` | 从卡方分布中抽取样本 |
| `gamma` | 从伽马分布中抽取样本 |
| `uniform` | 从均匀 [0, 1) 分布中抽取样本 |

## 4.3 通用函数：快速的逐元素数组函数

通用函数，或称 `ufunc`，是对 ndarray 中的数据执行逐元素操作的函数。你可以将它们视为对简单函数的快速向量化包装，这些简单函数接受一个或多个标量值，并产生一个或多个标量结果。

许多 ufunc 是简单的逐元素变换，比如 `numpy.sqrt` 或 `numpy.exp`：

```
In [150]: arr = np.arange(10)

In [151]: arr
Out[151]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [152]: np.sqrt(arr)
Out[152]: 
array([0\.    , 1\.    , 1.4142, 1.7321, 2\.    , 2.2361, 2.4495, 2.6458,
       2.8284, 3\.    ])

In [153]: np.exp(arr)
Out[153]: 
array([   1\.    ,    2.7183,    7.3891,   20.0855,   54.5982,  148.4132,
        403.4288, 1096.6332, 2980.958 , 8103.0839])
```

这些被称为*一元* ufunc。其他的，比如 `numpy.add` 或 `numpy.maximum`，接受两个数组（因此是*二元* ufunc），并返回一个数组作为结果：

```
In [154]: x = rng.standard_normal(8)

In [155]: y = rng.standard_normal(8)

In [156]: x
Out[156]: 
array([-1.3678,  0.6489,  0.3611, -1.9529,  2.3474,  0.9685, -0.7594,
        0.9022])

In [157]: y
Out[157]: 
array([-0.467 , -0.0607,  0.7888, -1.2567,  0.5759,  1.399 ,  1.3223,
       -0.2997])

In [158]: np.maximum(x, y)
Out[158]: 
array([-0.467 ,  0.6489,  0.7888, -1.2567,  2.3474,  1.399 ,  1.3223,
        0.9022])
```

在这个例子中，`numpy.maximum` 计算了 `x` 和 `y` 中元素的逐元素最大值。

虽然不常见，但 ufunc 可以返回多个数组。`numpy.modf` 就是一个例子：它是内置 Python `math.modf` 的向量化版本，返回浮点数组的小数部分和整数部分：

```
In [159]: arr = rng.standard_normal(7) * 5

In [160]: arr
Out[160]: array([ 4.5146, -8.1079, -0.7909,  2.2474, -6.718 , -0.4084,  8.6237])

In [161]: remainder, whole_part = np.modf(arr)

In [162]: remainder
Out[162]: array([ 0.5146, -0.1079, -0.7909,  0.2474, -0.718 , -0.4084,  0.6237])

In [163]: whole_part
Out[163]: array([ 4., -8., -0.,  2., -6., -0.,  8.])
```

Ufunc 接受一个可选的 `out` 参数，允许它们将结果赋值给一个现有的数组，而不是创建一个新数组：

```
In [164]: arr
Out[164]: array([ 4.5146, -8.1079, -0.7909,  2.2474, -6.718 , -0.4084,  8.6237])

In [165]: out = np.zeros_like(arr)

In [166]: np.add(arr, 1)
Out[166]: array([ 5.5146, -7.1079,  0.2091,  3.2474, -5.718 ,  0.5916,  9.6237])

In [167]: np.add(arr, 1, out=out)
Out[167]: array([ 5.5146, -7.1079,  0.2091,  3.2474, -5.718 ,  0.5916,  9.6237])

In [168]: out
Out[168]: array([ 5.5146, -7.1079,  0.2091,  3.2474, -5.718 ,  0.5916,  9.6237])
```

有关 NumPy 部分 ufunc 的列表，请参见表 4-4 和 4-5。新的 ufunc 不断被添加到 NumPy 中，因此查阅在线 NumPy 文档是获取完整列表并保持最新的最佳方式。

### 表 4-4. 部分一元通用函数

| 函数 | 描述 |
| --- | --- |
| `abs, fabs` | 逐元素计算整数、浮点数或复数值的绝对值 |
| `sqrt` | 计算每个元素的平方根（等价于 `arr ** 0.5`） |
| `square` | 计算每个元素的平方（等价于 `arr ** 2`） |
| `exp` | 计算每个元素的指数 e^x |
| `log, log10, log2, log1p` | 分别计算自然对数（以 *e* 为底）、以 10 为底的对数、以 2 为底的对数以及 log(1 + x) |
| `sign` | 计算每个元素的符号：1（正数）、0（零）或 –1（负数） |
| `ceil` | 计算每个元素的上取整（即大于或等于该数的最小整数） |
| `floor` | 计算每个元素的下取整（即小于或等于每个元素的最大整数） |
| `rint` | 将元素四舍五入到最接近的整数，保留 `dtype` |
| `modf` | 将数组的小数部分和整数部分作为单独的数组返回 |
| `isnan` | 返回布尔数组，指示每个值是否为 `NaN`（非数字） |
| `isfinite, isinf` | 分别返回布尔数组，指示每个元素是否为有限值（非 `inf`，非 `NaN`）或无限值 |
| `cos, cosh, sin, sinh, tan, tanh` | 常规和双曲三角函数 |
| `arccos, arccosh, arcsin, arcsinh, arctan, arctanh` | 反三角函数 |
| `logical_not` | 逐元素计算 `not` `x` 的真值（等价于 `~arr`） |

### 表 4-5. 部分二元通用函数

| 函数 | 描述 |
| --- | --- |
| `add` | 将数组中对应的元素相加 |
| `subtract` | 从第一个数组中减去第二个数组中的元素 |
| `multiply` | 数组元素相乘 |
| `divide, floor_divide` | 除法或地板除（截断余数） |
| `power` | 将第一个数组中的元素提升到第二个数组中指定的幂 |
| `maximum, fmax` | 逐元素最大值；`fmax` 忽略 `NaN` |
| `minimum, fmin` | 逐元素最小值；`fmin` 忽略 `NaN` |
| `mod` | 逐元素取模（除法的余数） |
| `copysign` | 将第二个参数值的符号复制到第一个参数值 |
| `greater, greater_equal, less, less_equal, equal, not_equal` | 执行逐元素比较，产生布尔数组（等价于中缀运算符 `>, >=, <, <=, ==, !=`） |
| `logical_and` | 计算 AND (`&`) 逻辑运算的逐元素真值 |
| `logical_or` | 计算 OR (`&#124;`) 逻辑运算的逐元素真值 |
| `logical_xor` | 计算 XOR (`^`) 逻辑运算的逐元素真值 |

## 4.4 基于数组的编程

使用 NumPy 数组使你能够将许多数据处理任务表达为简洁的数组表达式，否则这些任务可能需要编写循环。这种用数组表达式替代显式循环的做法被一些人称为*向量化*。通常，向量化数组操作会比纯 Python 等效操作快得多，在任何类型的数值计算中影响最大。稍后，在附录 A 中，我将解释*广播*，这是一种强大的向量化计算方法。

作为一个简单的例子，假设我们希望在一个规则的值网格上计算函数 `sqrt(x² + y²)`。`numpy.meshgrid` 函数接受两个一维数组，并生成两个二维矩阵，对应于两个数组中所有 `(x, y)` 对：

```
In [169]: points = np.arange(-5, 5, 0.01) # 100 equally spaced points

In [170]: xs, ys = np.meshgrid(points, points)

In [171]: ys
Out[171]: 
array([[-5\.  , -5\.  , -5\.  , ..., -5\.  , -5\.  , -5\.  ],
       [-4.99, -4.99, -4.99, ..., -4.99, -4.99, -4.99],
       [-4.98, -4.98, -4.98, ..., -4.98, -4.98, -4.98],
       ...,
       [ 4.97,  4.97,  4.97, ...,  4.97,  4.97,  4.97],
       [ 4.98,  4.98,  4.98, ...,  4.98,  4.98,  4.98],
       [ 4.99,  4.99,  4.99, ...,  4.99,  4.99,  4.99]])
```

现在，计算该函数就变成了编写与两个点相同的表达式：

```
In [172]: z = np.sqrt(xs ** 2 + ys ** 2)

In [173]: z
Out[173]: 
array([[7.0711, 7.064 , 7.0569, ..., 7.0499, 7.0569, 7.064 ],
       [7.064 , 7.0569, 7.0499, ..., 7.0428, 7.0499, 7.0569],
       [7.0569, 7.0499, 7.0428, ..., 7.0357, 7.0428, 7.0499],
       ...,
       [7.0499, 7.0428, 7.0357, ..., 7.0286, 7.0357, 7.0428],
       [7.0569, 7.0499, 7.0428, ..., 7.0357, 7.0428, 7.0499],
       [7.064 , 7.0569, 7.0499, ..., 7.0428, 7.0499, 7.0569]])
```

作为第 9 章的预览，我使用 matplotlib 来创建这个二维数组的可视化：



```
In [174]: import matplotlib.pyplot as plt

In [175]: plt.imshow(z, cmap=plt.cm.gray, extent=[-5, 5, -5, 5])
Out[175]: <matplotlib.image.AxesImage at 0x7f624ae73b20>

In [176]: plt.colorbar()
Out[176]: <matplotlib.colorbar.Colorbar at 0x7f6253e43ee0>

In [177]: plt.title("Image plot of $\sqrt{x² + y²}$ for a grid of values")
Out[177]: Text(0.5, 1.0, 'Image plot of $\\sqrt{x² + y²}$ for a grid of values'
)
```

在图 4-3 中，我使用了`matplotlib`函数`imshow`从一个二维函数值数组创建了图像图。

![](img/numpy_vectorize_circle.png)

### 图 4-3\. 在网格上计算的函数图

如果你在 IPython 中工作，可以通过执行`plt.close("all")`来关闭所有打开的绘图窗口：

```
In [179]: plt.close("all")
```

##### 注意

术语*向量化*用于描述其他一些计算机科学概念，但在本书中，我用它来描述对整个数据数组进行操作，而不是使用 Python `for`循环逐个值地处理。

### 将条件逻辑表示为数组操作

`numpy.where`函数是三元表达式`x if condition else y`的向量化版本。假设我们有一个布尔数组和两个值数组：

```
In [180]: xarr = np.array([1.1, 1.2, 1.3, 1.4, 1.5])

In [181]: yarr = np.array([2.1, 2.2, 2.3, 2.4, 2.5])

In [182]: cond = np.array([True, False, True, True, False])
```

假设我们希望在`cond`中对应值为`True`时从`xarr`中取值，否则从`yarr`中取值。使用列表推导式实现可能如下所示：

```
In [183]: result = [(x if c else y)
   .....:           for x, y, c in zip(xarr, yarr, cond)]

In [184]: result
Out[184]: [1.1, 2.2, 1.3, 1.4, 2.5]
```

这存在多个问题。首先，对于大型数组，它的速度不会很快（因为所有工作都是在解释型 Python 代码中完成的）。其次，它不适用于多维数组。使用`numpy.where`，你可以通过一次函数调用完成此操作：

```
In [185]: result = np.where(cond, xarr, yarr)

In [186]: result
Out[186]: array([1.1, 2.2, 1.3, 1.4, 2.5])
```

`numpy.where`的第二个和第三个参数不需要是数组；其中一个或两个可以是标量。在数据分析中，`where`的一个典型用法是基于另一个数组生成一个新的值数组。假设你有一个随机生成的数据矩阵，并且你想将所有正值替换为 2，所有负值替换为-2。这可以通过`numpy.where`来实现：

```
In [187]: arr = rng.standard_normal((4, 4))

In [188]: arr
Out[188]: 
array([[ 2.6182,  0.7774,  0.8286, -0.959 ],
       [-1.2094, -1.4123,  0.5415,  0.7519],
       [-0.6588, -1.2287,  0.2576,  0.3129],
       [-0.1308,  1.27  , -0.093 , -0.0662]])

In [189]: arr > 0
Out[189]: 
array([[ True,  True,  True, False],
       [False, False,  True,  True],
       [False, False,  True,  True],
       [False,  True, False, False]])

In [190]: np.where(arr > 0, 2, -2)
Out[190]: 
array([[ 2,  2,  2, -2],
       [-2, -2,  2,  2],
       [-2, -2,  2,  2],
       [-2,  2, -2, -2]])
```

使用`numpy.where`时，你可以组合标量和数组。例如，我可以将`arr`中的所有正值替换为常量 2，如下所示：

```
In [191]: np.where(arr > 0, 2, arr) # set only positive values to 2
Out[191]: 
array([[ 2\.    ,  2\.    ,  2\.    , -0.959 ],
       [-1.2094, -1.4123,  2\.    ,  2\.    ],
       [-0.6588, -1.2287,  2\.    ,  2\.    ],
       [-0.1308,  2\.    , -0.093 , -0.0662]])
```

### 数学和统计方法

一组用于计算整个数组或沿轴数据的统计信息的数学函数可以作为数组类的方法访问。你可以使用聚合（有时称为*归约*）函数，如`sum`、`mean`和`std`（标准差），通过调用数组实例方法或使用顶级 NumPy 函数。当你使用 NumPy 函数（如`numpy.sum`）时，必须将要聚合的数组作为第一个参数传递。

这里我生成一些正态分布的随机数据并计算一些聚合统计量：

```
In [192]: arr = rng.standard_normal((5, 4))

In [193]: arr
Out[193]: 
array([[-1.1082,  0.136 ,  1.3471,  0.0611],
       [ 0.0709,  0.4337,  0.2775,  0.5303],
       [ 0.5367,  0.6184, -0.795 ,  0.3   ],
       [-1.6027,  0.2668, -1.2616, -0.0713],
       [ 0.474 , -0.4149,  0.0977, -1.6404]])

In [194]: arr.mean()
Out[194]: -0.08719744457434529

In [195]: np.mean(arr)
Out[195]: -0.08719744457434529

In [196]: arr.sum()
Out[196]: -1.743948891486906
```

像`mean`和`sum`这样的函数接受一个可选的`axis`参数，用于沿给定轴计算统计量，结果是一个维度减少一的数组：

```
In [197]: arr.mean(axis=1)
Out[197]: array([ 0.109 ,  0.3281,  0.165 , -0.6672, -0.3709])

In [198]: arr.sum(axis=0)
Out[198]: array([-1.6292,  1.0399, -0.3344, -0.8203])
```

这里，`arr.mean(axis=1)`表示“沿列计算均值”，而`arr.sum(axis=0)`表示“沿行计算总和”。

其他方法如`cumsum`和`cumprod`不进行聚合，而是生成一个包含中间结果的数组：

```
In [199]: arr = np.array([0, 1, 2, 3, 4, 5, 6, 7])

In [200]: arr.cumsum()
Out[200]: array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

在多维数组中，像`cumsum`这样的累积函数返回一个大小相同的数组，但部分聚合是根据每个较低维度的切片沿指示的轴计算的：

```
In [201]: arr = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])

In [202]: arr
Out[202]: 
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])
```

表达式`arr.cumsum(axis=0)`沿行计算累积和，而`arr.cumsum(axis=1)`沿列计算累积和：

```
In [203]: arr.cumsum(axis=0)
Out[203]: 
array([[ 0,  1,  2],
       [ 3,  5,  7],
       [ 9, 12, 15]])

In [204]: arr.cumsum(axis=1)
Out[204]: 
array([[ 0,  1,  3],
       [ 3,  7, 12],
       [ 6, 13, 21]])
```

完整列表请参见表 4-6。我们将在后面的章节中看到许多这些方法的实际应用示例。

表 4-6\. 基本数组统计方法

| 方法 | 描述 |
| --- | --- |
| `sum` | 数组中所有元素的总和或沿轴的总和；零长度数组的总和为 0 |
| `mean` | 算术平均值；在零长度数组上无效（返回`NaN`） |
| `std, var` | 分别是标准差和方差 |
| `min, max` | 最小值和最大值 |
| `argmin, argmax` | 分别是最小值和最大值的索引 |
| `cumsum` | 从 0 开始的元素累积和 |
| `cumprod` | 从 1 开始的元素累积积 |

### 布尔数组的方法

在前面的方法中，布尔值被强制转换为 1（`True`）和 0（`False`）。因此，`sum`经常被用作计算布尔数组中`True`值数量的一种方式：

```
In [205]: arr = rng.standard_normal(100)

In [206]: (arr > 0).sum() # Number of positive values
Out[206]: 48

In [207]: (arr <= 0).sum() # Number of non-positive values
Out[207]: 52
```

表达式`(arr > 0).sum()`中的括号是必要的，以便能够对`arr > 0`的临时结果调用`sum()`。

另外两个方法`any`和`all`对布尔数组特别有用。`any`测试数组中是否有一个或多个值为`True`，而`all`检查是否每个值都是`True`：

```
In [208]: bools = np.array([False, False, True, False])

In [209]: bools.any()
Out[209]: True

In [210]: bools.all()
Out[210]: False
```

这些方法也适用于非布尔数组，其中非零元素被视为`True`。

## 排序

与 Python 的内置列表类型类似，NumPy 数组可以使用`sort`方法进行原地排序：



## 4.4 排序

你可以通过向 `sort` 传递轴编号，沿轴对多维数组的每个一维部分进行原地排序。在以下示例数据中：

```
In [215]: arr = rng.standard_normal((5, 3))

In [216]: arr
Out[216]: 
array([[ 0.936 ,  1.2385,  1.2728],
       [ 0.4059, -0.0503,  0.2893],
       [ 0.1793,  1.3975,  0.292 ],
       [ 0.6384, -0.0279,  1.3711],
       [-2.0528,  0.3805,  0.7554]])
```

`arr.sort(axis=0)` 对每列的值进行排序，而 `arr.sort(axis=1)` 对每行的值进行排序：

```
In [217]: arr.sort(axis=0)

In [218]: arr
Out[218]: 
array([[-2.0528, -0.0503,  0.2893],
       [ 0.1793, -0.0279,  0.292 ],
       [ 0.4059,  0.3805,  0.7554],
       [ 0.6384,  1.2385,  1.2728],
       [ 0.936 ,  1.3975,  1.3711]])

In [219]: arr.sort(axis=1)

In [220]: arr
Out[220]: 
array([[-2.0528, -0.0503,  0.2893],
       [-0.0279,  0.1793,  0.292 ],
       [ 0.3805,  0.4059,  0.7554],
       [ 0.6384,  1.2385,  1.2728],
       [ 0.936 ,  1.3711,  1.3975]])
```

顶级方法 `numpy.sort` 返回数组的排序副本（类似于 Python 内置函数 `sorted`），而不是原地修改数组。例如：

```
In [221]: arr2 = np.array([5, -10, 7, 1, 0, -3])

In [222]: sorted_arr2 = np.sort(arr2)

In [223]: sorted_arr2
Out[223]: array([-10,  -3,   0,   1,   5,   7])
```

有关使用 NumPy 排序方法的更多细节，以及更高级的技术（如间接排序），请参阅附录 A。其他几种与排序相关的数据操作（例如，按一列或多列对数据表进行排序）也可以在 pandas 中找到。

### 唯一值及其他集合逻辑

NumPy 为一维 ndarray 提供了一些基本的集合操作。一个常用的是 `numpy.unique`，它返回数组中排序后的唯一值：

```
In [224]: names = np.array(["Bob", "Will", "Joe", "Bob", "Will", "Joe", "Joe"])

In [225]: np.unique(names)
Out[225]: array(['Bob', 'Joe', 'Will'], dtype='<U4')

In [226]: ints = np.array([3, 3, 3, 2, 2, 1, 1, 4, 4])

In [227]: np.unique(ints)
Out[227]: array([1, 2, 3, 4])
```

将 `numpy.unique` 与纯 Python 替代方案进行对比：

```
In [228]: sorted(set(names))
Out[228]: ['Bob', 'Joe', 'Will']
```

在许多情况下，NumPy 版本更快，并且返回的是 NumPy 数组而不是 Python 列表。

另一个函数 `numpy.in1d` 测试一个数组中的值是否存在于另一个数组中，返回一个布尔数组：

```
In [229]: values = np.array([6, 0, 0, 3, 2, 5, 6])

In [230]: np.in1d(values, [2, 3, 6])
Out[230]: array([ True, False, False,  True,  True, False,  True])
```

有关 NumPy 中数组集合操作的列表，请参阅表 4-7。

表 4-7. 数组集合操作

| 方法 | 描述 |
| --- | --- |
| `unique(x)` | 计算 `x` 中排序后的唯一元素 |
| `intersect1d(x, y)` | 计算 `x` 和 `y` 中排序后的公共元素 |
| `union1d(x, y)` | 计算元素的排序并集 |
| `in1d(x, y)` | 计算一个布尔数组，指示 `x` 的每个元素是否包含在 `y` 中 |
| `setdiff1d(x, y)` | 集合差，存在于 `x` 中但不在 `y` 中的元素 |
| `setxor1d(x, y)` | 集合对称差；存在于任一数组中但不同时存在于两个数组中的元素 |

## 4.5 数组的文件输入和输出

NumPy 能够以某些文本或二进制格式将数据保存到磁盘或从磁盘加载。在本节中，我只讨论 NumPy 的内置二进制格式，因为大多数用户会更喜欢使用 pandas 和其他工具来加载文本或表格数据（更多内容请参阅第 6 章）。

`numpy.save` 和 `numpy.load` 是用于高效保存和加载磁盘上数组数据的两个主要函数。数组默认以未压缩的原始二进制格式保存，文件扩展名为 *.npy*：

```
In [231]: arr = np.arange(10)

In [232]: np.save("some_array", arr)
```

如果文件路径尚未以 *.npy* 结尾，将自动添加该扩展名。然后可以使用 `numpy.load` 加载磁盘上的数组：

```
In [233]: np.load("some_array.npy")
Out[233]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

你可以使用 `numpy.savez` 将多个数组保存到未压缩的归档文件中，并将数组作为关键字参数传递：

```
In [234]: np.savez("array_archive.npz", a=arr, b=arr)
```

加载 *.npz* 文件时，你会得到一个类似字典的对象，该对象会延迟加载各个数组：

```
In [235]: arch = np.load("array_archive.npz")

In [236]: arch["b"]
Out[236]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

如果你的数据压缩效果很好，你可能希望改用 `numpy.savez_compressed`：

```
In [237]: np.savez_compressed("arrays_compressed.npz", a=arr, b=arr)
```

## 4.6 线性代数

线性代数运算，如矩阵乘法、分解、行列式和其他方阵数学运算，是许多数组库的重要组成部分。使用 `*` 乘以两个二维数组是逐元素乘积，而矩阵乘法需要使用函数。因此，有一个函数 `dot`，既是数组方法也是 `numpy` 命名空间中的函数，用于矩阵乘法：

```
In [241]: x = np.array([[1., 2., 3.], [4., 5., 6.]])

In [242]: y = np.array([[6., 23.], [-1, 7], [8, 9]])

In [243]: x
Out[243]: 
array([[1., 2., 3.],
       [4., 5., 6.]])

In [244]: y
Out[244]: 
array([[ 6., 23.],
       [-1.,  7.],
       [ 8.,  9.]])

In [245]: x.dot(y)
Out[245]: 
array([[ 28.,  64.],
       [ 67., 181.]])
```

`x.dot(y)` 等同于 `np.dot(x, y)`：

```
In [246]: np.dot(x, y)
Out[246]: 
array([[ 28.,  64.],
       [ 67., 181.]])
```

二维数组与适当大小的一维数组之间的矩阵乘积会产生一个一维数组：

```
In [247]: x @ np.ones(3)
Out[247]: array([ 6., 15.])
```

`numpy.linalg` 具有一套标准的矩阵分解以及逆矩阵和行列式等函数：

```
In [248]: from numpy.linalg import inv, qr

In [249]: X = rng.standard_normal((5, 5))

In [250]: mat = X.T @ X

In [251]: inv(mat)
Out[251]: 
array([[  3.4993,   2.8444,   3.5956, -16.5538,   4.4733],
       [  2.8444,   2.5667,   2.9002, -13.5774,   3.7678],
       [  3.5956,   2.9002,   4.4823, -18.3453,   4.7066],
       [-16.5538, -13.5774, -18.3453,  84.0102, -22.0484],
       [  4.4733,   3.7678,   4.7066, -22.0484,   6.0525]])

In [252]: mat @ inv(mat)
Out[252]: 
array([[ 1.,  0., -0.,  0., -0.],
       [ 0.,  1.,  0.,  0., -0.],
       [ 0., -0.,  1., -0., -0.],
       [ 0., -0.,  0.,  1., -0.],
       [ 0., -0.,  0., -0.,  1.]])
```

表达式 `X.T.dot(X)` 计算 `X` 与其转置 `X.T` 的点积。

有关一些最常用的线性代数函数的列表，请参阅表 4-8。

表 4-8. 常用的 `numpy.linalg` 函数

| 函数 | 描述 |
| --- | --- |
| `diag` | 将方阵的对角线（或非对角线）元素作为一维数组返回，或将一维数组转换为非对角线元素为零的方阵 |
| `dot` | 矩阵乘法 |
| `trace` | 计算对角线元素之和 |
| `det` | 计算矩阵行列式 |
| `eig` | 计算方阵的特征值和特征向量 |
| `inv` | 计算方阵的逆矩阵 |
| `pinv` | 计算矩阵的 Moore-Penrose 伪逆 |
| `qr` | 计算 QR 分解 |
| `svd` | 计算奇异值分解 (SVD) |
| `solve` | 求解线性方程组 Ax = b 中的 x，其中 A 是方阵 |
| `lstsq` | 计算 `Ax = b` 的最小二乘解 |

## 4.7 示例：随机游走



[随机游走](https://en.wikipedia.org/wiki/Random_walk)的模拟是运用数组操作的一个典型应用。让我们先考虑一个从 0 开始、步长为 1 和-1 且出现概率相等的简单随机游走。

以下是使用内置`random`模块实现单次 1000 步随机游走的纯 Python 方法：

```python
import random
position = 0
walk = [position]
nsteps = 1000
for _ in range(nsteps):
    step = 1 if random.randint(0, 1) else -1
    position += step
    walk.append(position)
```

参见图 4-4 中某次随机游走前 100 个值的示例图：

```python
plt.plot(walk[:100])
```

![](img/figure_random_walk1.png)

### 图 4-4. 简单随机游走

你可能观察到`walk`是随机步长的累积和，可以作为一个数组表达式来计算。因此，我使用`numpy.random`模块一次性生成 1000 次抛硬币结果，将其设为 1 和-1，并计算累积和：

```python
nsteps = 1000
rng = np.random.default_rng(seed=12345)  # 新的随机数生成器
draws = rng.integers(0, 2, size=nsteps)
steps = np.where(draws == 0, 1, -1)
walk = steps.cumsum()
```

由此我们可以开始提取统计信息，例如游走轨迹中的最小值和最大值：

```python
walk.min()
### 输出: -8
walk.max()
### 输出: 50
```

一个更复杂的统计量是*首次穿越时间*，即随机游走达到特定值的步数。这里我们可能想知道随机游走需要多长时间才能在任一方向上至少离开原点 0 达到 10 步。`np.abs(walk) >= 10`给出了一个布尔数组，指示游走何时达到或超过 10，但我们想要的是*首次*达到 10 或-10 的索引。事实证明，我们可以使用`argmax`来计算，它返回布尔数组中最大值（`True`是最大值）的首个索引：

```python
(np.abs(walk) >= 10).argmax()
### 输出: 155
```

注意，这里使用`argmax`并不总是高效的，因为它总是会完整扫描数组。在这个特殊情况下，一旦观察到`True`，我们就知道它是最大值。

### 同时模拟多次随机游走

如果你的目标是模拟多次随机游走，比如五千次，你可以对前面的代码稍作修改来生成所有随机游走。如果传入一个 2 元组，`numpy.random`函数将生成一个二维的抽取数组，我们可以对每一行计算累积和，从而一次性计算出所有五千次随机游走：

```python
nwalks = 5000
nsteps = 1000
draws = rng.integers(0, 2, size=(nwalks, nsteps)) # 0 或 1
steps = np.where(draws > 0, 1, -1)
walks = steps.cumsum(axis=1)
walks
### 输出:
### array([[  1,   2,   3, ...,  22,  23,  22],
### [  1,   0,  -1, ..., -50, -49, -48],
### [  1,   2,   3, ...,  50,  49,  48],
### ...,
### [ -1,  -2,  -1, ..., -10,  -9, -10],
### [ -1,  -2,  -3, ...,   8,   9,   8],
### [ -1,   0,   1, ...,  -4,  -3,  -2]])
```

现在，我们可以计算所有游走中获得的最大值和最小值：

```python
walks.max()
### 输出: 114
walks.min()
### 输出: -120
```

在这些游走中，让我们计算首次达到 30 或-30 的最小穿越时间。这有点棘手，因为并非所有 5000 次游走都能达到 30。我们可以使用`any`方法来检查：

```python
hits30 = (np.abs(walks) >= 30).any(axis=1)
hits30
### 输出: array([False,  True,  True, ...,  True, False,  True])
hits30.sum() # 达到 30 或-30 的次数
### 输出: 3395
```

我们可以使用这个布尔数组来选择实际穿越绝对值 30 水平的`walks`行，并沿轴 1 调用`argmax`来获取穿越时间：

```python
crossing_times = (np.abs(walks[hits30]) >= 30).argmax(axis=1)
crossing_times
### 输出: array([201, 491, 283, ..., 219, 259, 541])
```

最后，我们计算平均最小穿越时间：

```python
crossing_times.mean()
### 输出: 500.5699558173785
```

你可以尝试使用不同于等概率抛硬币的其他步长分布。你只需要使用不同的随机生成器方法，例如`standard_normal`来生成具有某种均值和标准差的正态分布步长：

```python
draws = 0.25 * rng.standard_normal((nwalks, nsteps))
```

##### 注意

请记住，这种向量化方法需要创建一个包含`nwalks * nsteps`个元素的数组，对于大规模模拟可能会占用大量内存。如果内存更受限，则需要采用不同的方法。

## 4.8 结论

虽然本书其余大部分内容将专注于使用 pandas 构建数据处理技能，但我们将继续以类似的基于数组的风格进行工作。在附录 A 中，我们将深入探讨 NumPy 特性，以帮助你进一步发展数组计算技能。

# 第 5 章. pandas 入门

pandas 将是本书其余大部分内容的主要关注工具。它包含旨在使 Python 中的数据清洗和分析快速便捷的数据结构和数据操作工具。pandas 通常与 NumPy 和 SciPy 等数值计算工具、statsmodels 和 scikit-learn 等分析库以及 matplotlib 等数据可视化库结合使用。pandas 采用了 NumPy 基于数组计算的惯用风格的大部分内容，特别是基于数组的函数和偏好不使用`for`循环进行数据处理。

虽然 pandas 从 NumPy 借鉴了许多编码惯用法，但最大的区别在于 pandas 是为处理表格或异构数据而设计的。相比之下，NumPy 最适合处理同质类型的数值数组数据。

自 2010 年成为开源项目以来，pandas 已发展成为一个相当庞大的库，适用于广泛的现实世界用例。开发者社区已增长到超过 2,500 名不同的贡献者，他们在使用 pandas 解决日常数据问题的同时帮助构建该项目。充满活力的 pandas 开发者和用户社区一直是其成功的关键部分。

##### 注意

许多人不知道，自 2013 年以来，我并未积极参与 pandas 的日常开发；自那时起，它一直是一个完全由社区管理的项目。请务必向核心开发团队和所有贡献者的辛勤工作表示感谢！

在本书其余部分，我使用以下 NumPy 和 pandas 的导入约定：

```python
import numpy as np
import pandas as pd
```

因此，无论何时你在代码中看到`pd.`，它都指的是 pandas。你可能也会发现将`Series`和`DataFrame`导入本地命名空间更容易，因为它们使用非常频繁：

```python
from pandas import Series, DataFrame
```

## 5.1 pandas 数据结构简介

要开始使用 pandas，你需要熟悉其两个主力数据结构：*Series*和*DataFrame*。虽然它们不是解决每个问题的通用解决方案，但它们为各种数据任务提供了坚实的基础。

### Series

`Series`是一个一维的类数组对象，包含一个值序列（类型与 NumPy 类型相似）和一个关联的数据标签数组，称为其*索引*。最简单的`Series`仅由一个数据数组构成：

```python
obj = pd.Series([4, 7, -5, 3])
obj
### 输出:
### 0    4
### 1    7
### 2   -5
### 3    3
### dtype: int64
```



以交互方式显示的 Series 的字符串表示形式，左侧显示索引，右侧显示值。由于我们没有为数据指定索引，因此会创建一个默认索引，该索引由从 `0` 到 `N - 1` 的整数组成（其中 `N` 是数据的长度）。你可以通过 Series 的 `array` 和 `index` 属性分别获取其数组表示和索引对象：

```
In [16]: obj.array
Out[16]: 
<PandasArray>
[4, 7, -5, 3]
Length: 4, dtype: int64

In [17]: obj.index
Out[17]: RangeIndex(start=0, stop=4, step=1)
```

`.array` 属性的结果是一个 `PandasArray`，它通常包装一个 NumPy 数组，但也可以包含特殊的扩展数组类型，这将在 第 7.3 节“扩展数据类型” 中进一步讨论。

通常，你会希望创建一个带有索引的 Series，该索引用标签标识每个数据点：

```
In [18]: obj2 = pd.Series([4, 7, -5, 3], index=["d", "b", "a", "c"])

In [19]: obj2
Out[19]: 
d    4
b    7
a   -5
c    3
dtype: int64

In [20]: obj2.index
Out[20]: Index(['d', 'b', 'a', 'c'], dtype='object')
```

与 NumPy 数组相比，你可以在选择单个值或一组值时使用索引中的标签：

```
In [21]: obj2["a"]
Out[21]: -5

In [22]: obj2["d"] = 6

In [23]: obj2[["c", "a", "d"]]
Out[23]: 
c    3
a   -5
d    6
dtype: int64
```

这里 `["c", "a", "d"]` 被解释为索引列表，即使它包含的是字符串而不是整数。

使用 NumPy 函数或类 NumPy 操作（例如使用布尔数组进行过滤、标量乘法或应用数学函数）将保留索引-值的关联：

```
In [24]: obj2[obj2 > 0]
Out[24]: 
d    6
b    7
c    3
dtype: int64

In [25]: obj2 * 2
Out[25]: 
d    12
b    14
a   -10
c     6
dtype: int64

In [26]: import numpy as np

In [27]: np.exp(obj2)
Out[27]: 
d     403.428793
b    1096.633158
a       0.006738
c      20.085537
dtype: float64
```

思考 Series 的另一种方式是将其视为一个固定长度的有序字典，因为它是索引值到数据值的映射。它可以在许多你可能使用字典的上下文中使用：

```
In [28]: "b" in obj2
Out[28]: True

In [29]: "e" in obj2
Out[29]: False
```

如果你的数据包含在 Python 字典中，你可以通过传递该字典来创建 Series：

```
In [30]: sdata = {"Ohio": 35000, "Texas": 71000, "Oregon": 16000, "Utah": 5000}

In [31]: obj3 = pd.Series(sdata)

In [32]: obj3
Out[32]: 
Ohio      35000
Texas     71000
Oregon    16000
Utah       5000
dtype: int64
```

Series 可以通过其 `to_dict` 方法转换回字典：

```
In [33]: obj3.to_dict()
Out[33]: {'Ohio': 35000, 'Texas': 71000, 'Oregon': 16000, 'Utah': 5000}
```

当你只传递一个字典时，结果 Series 中的索引将根据字典的 `keys` 方法尊重键的顺序，这取决于键的插入顺序。你可以通过传递一个索引来覆盖此行为，该索引包含你希望它们在结果 Series 中出现的顺序的字典键：

```
In [34]: states = ["California", "Ohio", "Oregon", "Texas"]

In [35]: obj4 = pd.Series(sdata, index=states)

In [36]: obj4
Out[36]: 
California        NaN
Ohio          35000.0
Oregon        16000.0
Texas         71000.0
dtype: float64
```

这里，在 `sdata` 中找到的三个值被放置在适当的位置，但由于没有找到 `"California"` 的值，它显示为 `NaN`（非数字），在 pandas 中这被认为是标记缺失或 *NA* 值。由于 `"Utah"` 未包含在 `states` 中，因此它被排除在结果对象之外。

我将交替使用术语“缺失”、“NA”或“null”来指代缺失数据。应使用 pandas 中的 `isna` 和 `notna` 函数来检测缺失数据：

```
In [37]: pd.isna(obj4)
Out[37]: 
California     True
Ohio          False
Oregon        False
Texas         False
dtype: bool

In [38]: pd.notna(obj4)
Out[38]: 
California    False
Ohio           True
Oregon         True
Texas          True
dtype: bool
```

Series 也有这些作为实例方法：

```
In [39]: obj4.isna()
Out[39]: 
California     True
Ohio          False
Oregon        False
Texas         False
dtype: bool
```

我将在 第 7 章 中更详细地讨论处理缺失数据。

Series 对许多应用来说一个有用的功能是它在算术运算中会自动按索引标签对齐：

```
In [40]: obj3
Out[40]: 
Ohio      35000
Texas     71000
Oregon    16000
Utah       5000
dtype: int64

In [41]: obj4
Out[41]: 
California        NaN
Ohio          35000.0
Oregon        16000.0
Texas         71000.0
dtype: float64

In [42]: obj3 + obj4
Out[42]: 
California         NaN
Ohio           70000.0
Oregon         32000.0
Texas         142000.0
Utah               NaN
dtype: float64
```

数据对齐功能将在后面更详细地介绍。如果你有数据库经验，你可以将其视为类似于连接操作。

Series 对象本身及其索引都有一个 `name` 属性，它与 pandas 功能的其他领域集成：

```
In [43]: obj4.name = "population"

In [44]: obj4.index.name = "state"

In [45]: obj4
Out[45]: 
state
California        NaN
Ohio          35000.0
Oregon        16000.0
Texas         71000.0
Name: population, dtype: float64
```

Series 的索引可以通过赋值就地更改：

```
In [46]: obj
Out[46]: 
0    4
1    7
2   -5
3    3
dtype: int64

In [47]: obj.index = ["Bob", "Steve", "Jeff", "Ryan"]

In [48]: obj
Out[48]: 
Bob      4
Steve    7
Jeff    -5
Ryan     3
dtype: int64
```

### DataFrame

DataFrame 表示一个矩形的数据表，并包含一个有序的、命名的列集合，每列可以是不同的值类型（数字、字符串、布尔值等）。DataFrame 既有行索引也有列索引；它可以被视为一个共享相同索引的 Series 字典。

> **注意：** 虽然 DataFrame 在物理上是二维的，但你可以使用它来表示更高维度的数据，采用表格格式，使用层次化索引，我们将在 第 8 章 中讨论这个主题，这也是 pandas 中一些更高级数据处理功能的一个组成部分。

构建 DataFrame 有许多方法，尽管最常见的方法之一是从等长列表或 NumPy 数组的字典创建：

```
data = {"state": ["Ohio", "Ohio", "Ohio", "Nevada", "Nevada", "Nevada"],
        "year": [2000, 2001, 2002, 2001, 2002, 2003],
        "pop": [1.5, 1.7, 3.6, 2.4, 2.9, 3.2]}
frame = pd.DataFrame(data)
```

生成的 DataFrame 将自动分配索引，就像 Series 一样，列根据 `data` 中键的顺序放置（这取决于它们在字典中的插入顺序）：

```
In [50]: frame
Out[50]: 
    state  year  pop
0    Ohio  2000  1.5
1    Ohio  2001  1.7
2    Ohio  2002  3.6
3  Nevada  2001  2.4
4  Nevada  2002  2.9
5  Nevada  2003  3.2
```

> **注意：** 如果你使用的是 Jupyter notebook，pandas DataFrame 对象将显示为更适合浏览器的 HTML 表格。有关示例，请参见 图 5-1。

![图 5-1. pandas DataFrame 对象在 Jupyter 中的外观](img/pda3_0501.png)

对于大型 DataFrame，`head` 方法仅选择前五行：

```
In [51]: frame.head()
Out[51]: 
    state  year  pop
0    Ohio  2000  1.5
1    Ohio  2001  1.7
2    Ohio  2002  3.6
3  Nevada  2001  2.4
4  Nevada  2002  2.9
```

类似地，`tail` 返回最后五行：

```
In [52]: frame.tail()
Out[52]: 
    state  year  pop
1    Ohio  2001  1.7
2    Ohio  2002  3.6
3  Nevada  2001  2.4
4  Nevada  2002  2.9
5  Nevada  2003  3.2
```

如果你指定一个列序列，DataFrame 的列将按该顺序排列：



```
In [53]: pd.DataFrame(data, columns=["year", "state", "pop"])
Out[53]: 
   year   state  pop
0  2000    Ohio  1.5
1  2001    Ohio  1.7
2  2002    Ohio  3.6
3  2001  Nevada  2.4
4  2002  Nevada  2.9
5  2003  Nevada  3.2
```

如果你传递一个字典中不包含的列名，结果中会出现缺失值：

```
In [54]: frame2 = pd.DataFrame(data, columns=["year", "state", "pop", "debt"])

In [55]: frame2
Out[55]: 
   year   state  pop debt
0  2000    Ohio  1.5  NaN
1  2001    Ohio  1.7  NaN
2  2002    Ohio  3.6  NaN
3  2001  Nevada  2.4  NaN
4  2002  Nevada  2.9  NaN
5  2003  Nevada  3.2  NaN

In [56]: frame2.columns
Out[56]: Index(['year', 'state', 'pop', 'debt'], dtype='object')
```

`DataFrame` 中的一列可以通过类似字典的表示法或使用点属性表示法检索为 `Series`：

```
In [57]: frame2["state"]
Out[57]: 
0      Ohio
1      Ohio
2      Ohio
3    Nevada
4    Nevada
5    Nevada
Name: state, dtype: object

In [58]: frame2.year
Out[58]: 
0    2000
1    2001
2    2002
3    2001
4    2002
5    2003
Name: year, dtype: int64
```

##### 注意

提供类似属性的访问（例如，`frame2.year`）和 IPython 中列名的制表符补全功能是为了方便使用。

`frame2[column]` 适用于任何列名，但 `frame2.column` 仅在列名是有效的 Python 变量名且不与 `DataFrame` 中的任何方法名冲突时才有效。例如，如果列名包含空格或下划线以外的符号，则无法使用点属性方法访问。

请注意，返回的 `Series` 与 `DataFrame` 具有相同的索引，并且它们的 `name` 属性已被适当设置。

也可以通过位置或名称使用特殊的 `iloc` 和 `loc` 属性检索行（稍后在“使用 loc 和 iloc 选择 DataFrame”中会详细介绍）：

```
In [59]: frame2.loc[1]
Out[59]: 
year     2001
state    Ohio
pop       1.7
debt      NaN
Name: 1, dtype: object

In [60]: frame2.iloc[2]
Out[60]: 
year     2002
state    Ohio
pop       3.6
debt      NaN
Name: 2, dtype: object
```

可以通过赋值修改列。例如，空的 `debt` 列可以被赋值为一个标量值或一个值数组：

```
In [61]: frame2["debt"] = 16.5

In [62]: frame2
Out[62]: 
   year   state  pop  debt
0  2000    Ohio  1.5  16.5
1  2001    Ohio  1.7  16.5
2  2002    Ohio  3.6  16.5
3  2001  Nevada  2.4  16.5
4  2002  Nevada  2.9  16.5
5  2003  Nevada  3.2  16.5

In [63]: frame2["debt"] = np.arange(6.)

In [64]: frame2
Out[64]: 
   year   state  pop  debt
0  2000    Ohio  1.5   0.0
1  2001    Ohio  1.7   1.0
2  2002    Ohio  3.6   2.0
3  2001  Nevada  2.4   3.0
4  2002  Nevada  2.9   4.0
5  2003  Nevada  3.2   5.0
```

当你将列表或数组赋值给一列时，值的长度必须与 `DataFrame` 的长度匹配。如果你赋值一个 `Series`，其标签将与 `DataFrame` 的索引完全对齐，并在任何不存在的索引值处插入缺失值：

```
In [65]: val = pd.Series([-1.2, -1.5, -1.7], index=["two", "four", "five"])

In [66]: frame2["debt"] = val

In [67]: frame2
Out[67]: 
   year   state  pop  debt
0  2000    Ohio  1.5   NaN
1  2001    Ohio  1.7   NaN
2  2002    Ohio  3.6   NaN
3  2001  Nevada  2.4   NaN
4  2002  Nevada  2.9   NaN
5  2003  Nevada  3.2   NaN
```

赋值一个不存在的列将创建一个新列。

`del` 关键字可以像删除字典一样删除列。例如，我首先添加一个布尔值的新列，其中 `state` 列等于 `"Ohio"`：

```
In [68]: frame2["eastern"] = frame2["state"] == "Ohio"

In [69]: frame2
Out[69]: 
   year   state  pop  debt  eastern
0  2000    Ohio  1.5   NaN     True
1  2001    Ohio  1.7   NaN     True
2  2002    Ohio  3.6   NaN     True
3  2001  Nevada  2.4   NaN    False
4  2002  Nevada  2.9   NaN    False
5  2003  Nevada  3.2   NaN    False
```

##### 警告

无法使用 `frame2.eastern` 点属性表示法创建新列。

然后可以使用 `del` 方法删除此列：

```
In [70]: del frame2["eastern"]

In [71]: frame2.columns
Out[71]: Index(['year', 'state', 'pop', 'debt'], dtype='object')
```

##### 警告

通过索引 `DataFrame` 返回的列是底层数据的*视图*，而不是副本。因此，对 `Series` 的任何就地修改都会反映在 `DataFrame` 中。可以使用 `Series` 的 `copy` 方法显式复制该列。

另一种常见的数据形式是嵌套字典的字典：

```
In [72]: populations = {"Ohio": {2000: 1.5, 2001: 1.7, 2002: 3.6},
   ....:                "Nevada": {2001: 2.4, 2002: 2.9}}
```

如果将嵌套字典传递给 `DataFrame`，pandas 会将外层字典的键解释为列，将内层键解释为行索引：

```
In [73]: frame3 = pd.DataFrame(populations)

In [74]: frame3
Out[74]: 
      Ohio  Nevada
2000   1.5     NaN
2001   1.7     2.4
2002   3.6     2.9
```

你可以使用与 NumPy 数组类似的语法转置 `DataFrame`（交换行和列）：

```
In [75]: frame3.T
Out[75]: 
        2000  2001  2002
Ohio     1.5   1.7   3.6
Nevada   NaN   2.4   2.9
```

##### 警告

请注意，如果列不都具有相同的数据类型，转置会丢弃列数据类型，因此转置后再转置回来可能会丢失之前的类型信息。在这种情况下，列会变成纯 Python 对象的数组。

内层字典中的键组合形成结果中的索引。如果指定了显式索引，则情况并非如此：

```
In [76]: pd.DataFrame(populations, index=[2001, 2002, 2003])
Out[76]: 
      Ohio  Nevada
2001   1.7     2.4
2002   3.6     2.9
2003   NaN     NaN
```

`Series` 字典的处理方式大致相同：

```
In [77]: pdata = {"Ohio": frame3["Ohio"][:-1],
   ....:          "Nevada": frame3["Nevada"][:2]}

In [78]: pd.DataFrame(pdata)
Out[78]: 
      Ohio  Nevada
2000   1.5     NaN
2001   1.7     2.4
```

有关可以传递给 `DataFrame` 构造函数的许多内容的列表，请参见表 5-1。

表 5-1. `DataFrame` 构造函数可能的数据输入

| 类型 | 说明 |
| --- | --- |
| 二维 ndarray | 数据矩阵，传递可选的行和列标签 |
| 数组、列表或元组的字典 | 每个序列成为 `DataFrame` 中的一列；所有序列必须具有相同的长度 |
| NumPy 结构化/记录数组 | 视为“数组字典”情况 |
| `Series` 字典 | 每个值成为一列；如果未传递显式索引，则每个 `Series` 的索引将联合形成结果的行索引 |
| 字典的字典 | 每个内层字典成为一列；键联合形成行索引，与“`Series` 字典”情况相同 |
| 字典或 `Series` 的列表 | 每个项成为 `DataFrame` 中的一行；字典键或 `Series` 索引的联合成为 `DataFrame` 的列标签 |
| 列表或元组的列表 | 视为“二维 ndarray”情况 |
| 另一个 `DataFrame` | 使用 `DataFrame` 的索引，除非传递不同的索引 |
| NumPy MaskedArray | 类似于“二维 ndarray”情况，但掩码值在 `DataFrame` 结果中缺失 |

如果 `DataFrame` 的 `index` 和 `columns` 设置了 `name` 属性，这些也将被显示：

```
In [79]: frame3.index.name = "year"

In [80]: frame3.columns.name = "state"

In [81]: frame3
Out[81]: 
state  Ohio  Nevada
year               
2000    1.5     NaN
2001    1.7     2.4
2002    3.6     2.9
```

与 `Series` 不同，`DataFrame` 没有 `name` 属性。`DataFrame` 的 `to_numpy` 方法将 `DataFrame` 中包含的数据作为二维 `ndarray` 返回：

```
In [82]: frame3.to_numpy()
Out[82]: 
array([[1.5, nan],
       [1.7, 2.4],
       [3.6, 2.9]])
```



如果`DataFrame`的列是不同的数据类型，返回的数组的数据类型将被选择以容纳所有列：

```
In [83]: frame2.to_numpy()
Out[83]: 
array([[2000, 'Ohio', 1.5, nan],
       [2001, 'Ohio', 1.7, nan],
       [2002, 'Ohio', 3.6, nan],
       [2001, 'Nevada', 2.4, nan],
       [2002, 'Nevada', 2.9, nan],
       [2003, 'Nevada', 3.2, nan]], dtype=object)
```

### 索引对象

pandas 的`Index`对象负责保存轴标签（包括`DataFrame`的列名）和其他元数据（如轴名称）。在构建`Series`或`DataFrame`时使用的任何数组或其他标签序列，在内部都会被转换为`Index`：

```
In [84]: obj = pd.Series(np.arange(3), index=["a", "b", "c"])

In [85]: index = obj.index

In [86]: index
Out[86]: Index(['a', 'b', 'c'], dtype='object')

In [87]: index[1:]
Out[87]: Index(['b', 'c'], dtype='object')
```

`Index`对象是不可变的，因此用户无法修改：

```
index[1] = "d"  # TypeError
```

不可变性使得在数据结构之间共享`Index`对象更加安全：

```
In [88]: labels = pd.Index(np.arange(3))

In [89]: labels
Out[89]: Int64Index([0, 1, 2], dtype='int64')

In [90]: obj2 = pd.Series([1.5, -2.5, 0], index=labels)

In [91]: obj2
Out[91]: 
0    1.5
1   -2.5
2    0.0
dtype: float64

In [92]: obj2.index is labels
Out[92]: True
```

**注意**

有些用户可能不常利用`Index`提供的功能，但由于某些操作会产生包含索引数据的结果，因此理解它们的工作原理很重要。

除了像数组一样，`Index`的行为也像一个固定大小的集合：

```
In [93]: frame3
Out[93]: 
state  Ohio  Nevada
year               
2000    1.5     NaN
2001    1.7     2.4
2002    3.6     2.9

In [94]: frame3.columns
Out[94]: Index(['Ohio', 'Nevada'], dtype='object', name='state')

In [95]: "Ohio" in frame3.columns
Out[95]: True

In [96]: 2003 in frame3.index
Out[96]: False
```

与 Python 集合不同，pandas 的`Index`可以包含重复的标签：

```
In [97]: pd.Index(["foo", "foo", "bar", "bar"])
Out[97]: Index(['foo', 'foo', 'bar', 'bar'], dtype='object')
```

使用重复标签进行选择将选择该标签的所有出现。

每个`Index`都有许多用于集合逻辑的方法和属性，这些方法和属性可以回答关于其包含数据的其他常见问题。一些有用的方法和属性总结在表 5-2 中。

表 5-2. 一些`Index`方法和属性

| 方法/属性 | 描述 |
| --- | --- |
| `append()` | 与额外的`Index`对象连接，产生一个新的`Index` |
| `difference()` | 计算集差，返回`Index` |
| `intersection()` | 计算集合交集 |
| `union()` | 计算集合并集 |
| `isin()` | 计算布尔数组，指示每个值是否包含在传入的集合中 |
| `delete()` | 计算删除`Index` `i`处元素后的新`Index` |
| `drop()` | 通过删除传入的值来计算新的`Index` |
| `insert()` | 通过在`Index` `i`处插入元素来计算新的`Index` |
| `is_monotonic` | 如果每个元素都大于或等于前一个元素，则返回`True` |
| `is_unique` | 如果`Index`没有重复值，则返回`True` |
| `unique()` | 计算`Index`中唯一值的数组 |

## 5.2 基本功能

本节将引导你了解与`Series`或`DataFrame`中包含的数据交互的基本机制。在接下来的章节中，我们将更深入地探讨使用 pandas 进行数据分析和操作的主题。本书并非旨在作为 pandas 库的详尽文档；相反，我们将专注于让你熟悉常用的功能，将不常见的（即更晦涩的）内容留给你通过阅读在线 pandas 文档来进一步学习。

### 重新索引

pandas 对象上的一个重要方法是`reindex`，这意味着创建一个新对象，其中的值被重新排列以与新索引对齐。考虑一个例子：

```
In [98]: obj = pd.Series([4.5, 7.2, -5.3, 3.6], index=["d", "b", "a", "c"])

In [99]: obj
Out[99]: 
d    4.5
b    7.2
a   -5.3
c    3.6
dtype: float64
```

在`Series`上调用`reindex`会根据新索引重新排列数据，如果任何索引值尚未存在，则会引入缺失值：

```
In [100]: obj2 = obj.reindex(["a", "b", "c", "d", "e"])

In [101]: obj2
Out[101]: 
a   -5.3
b    7.2
c    3.6
d    4.5
e    NaN
dtype: float64
```

对于像时间序列这样的有序数据，你可能希望在重新索引时进行一些插值或值填充。`method`选项允许我们这样做，使用诸如`ffill`之类的方法，它会向前填充值：

```
In [102]: obj3 = pd.Series(["blue", "purple", "yellow"], index=[0, 2, 4])

In [103]: obj3
Out[103]: 
0      blue
2    purple
4    yellow
dtype: object

In [104]: obj3.reindex(np.arange(6), method="ffill")
Out[104]: 
0      blue
1      blue
2    purple
3    purple
4    yellow
5    yellow
dtype: object
```

对于`DataFrame`，`reindex`可以改变（行）索引、列或两者。当只传入一个序列时，它会重新索引结果中的行：

```
In [105]: frame = pd.DataFrame(np.arange(9).reshape((3, 3)),
   .....:                      index=["a", "c", "d"],
   .....:                      columns=["Ohio", "Texas", "California"])

In [106]: frame
Out[106]: 
   Ohio  Texas  California
a     0      1           2
c     3      4           5
d     6      7           8

In [107]: frame2 = frame.reindex(index=["a", "b", "c", "d"])

In [108]: frame2
Out[108]: 
   Ohio  Texas  California
a   0.0    1.0         2.0
b   NaN    NaN         NaN
c   3.0    4.0         5.0
d   6.0    7.0         8.0
```

可以使用`columns`关键字重新索引列：

```
In [109]: states = ["Texas", "Utah", "California"]

In [110]: frame.reindex(columns=states)
Out[110]: 
   Texas  Utah  California
a      1   NaN           2
c      4   NaN           5
d      7   NaN           8
```

因为`"Ohio"`不在`states`中，所以该列的数据从结果中被丢弃。

重新索引特定轴的另一种方法是将新轴标签作为位置参数传入，然后使用`axis`关键字指定要重新索引的轴：

```
In [111]: frame.reindex(states, axis="columns")
Out[111]: 
   Texas  Utah  California
a      1   NaN           2
c      4   NaN           5
d      7   NaN           8
```

有关`reindex`参数的更多信息，请参见表 5-3。

表 5-3. `reindex`函数参数

| 参数 | 描述 |
| --- | --- |
| `labels` | 用作索引的新序列。可以是`Index`实例或任何其他类似序列的 Python 数据结构。`Index`将按原样使用，不会进行任何复制。 |
| `index` | 使用传入的序列作为新的索引标签。 |
| `columns` | 使用传入的序列作为新的列标签。 |
| `axis` | 要重新索引的轴，可以是`"index"`（行）或`"columns"`。默认是`"index"`。你也可以使用`reindex(index=new_labels)`或`reindex(columns=new_labels)`。 |
| `method` | 插值（填充）方法；`"ffill"`向前填充，而`"bfill"`向后填充。 |
| `fill_value` | 通过重新索引引入缺失数据时使用的替代值。当你希望不存在的标签在结果中具有空值时，使用`fill_value="missing"`（默认行为）。 |
| `limit` | 向前填充或向后填充时，要填充的最大间隔大小（以元素数量计）。 |
| `tolerance` | 向前填充或向后填充时，对于不精确匹配，要填充的最大间隔大小（以绝对数值距离计）。 |
| `level` | 在`MultiIndex`的级别上匹配简单的`Index`；否则选择子集。 |
| `copy` | 如果为`True`，即使新索引与旧索引等效，也始终复制底层数据；如果为`False`，当索引等效时不复制数据。 |



正如我们将在"使用 loc 和 iloc 选择 DataFrame"中探讨的，你也可以使用 `loc` 运算符进行重新索引，许多用户更喜欢始终使用这种方式。这仅在所有新的索引标签都已存在于 DataFrame 中时有效（而 `reindex` 会为新标签插入缺失数据）：

```
In [112]: frame.loc[["a", "d", "c"], ["California", "Texas"]]
Out[112]: 
   California  Texas
a           2      1
d           8      7
c           5      4
```

### 从轴上删除条目

如果你已经拥有一个不包含这些条目的索引数组或列表，那么从轴上删除一个或多个条目很简单，因为你可以使用 `reindex` 方法或基于 `.loc` 的索引。由于这可能需要一些数据整理和集合逻辑，`drop` 方法将返回一个新对象，其中从轴上删除了指定的值：

```
In [113]: obj = pd.Series(np.arange(5.), index=["a", "b", "c", "d", "e"])

In [114]: obj
Out[114]: 
a    0.0
b    1.0
c    2.0
d    3.0
e    4.0
dtype: float64

In [115]: new_obj = obj.drop("c")

In [116]: new_obj
Out[116]: 
a    0.0
b    1.0
d    3.0
e    4.0
dtype: float64

In [117]: obj.drop(["d", "c"])
Out[117]: 
a    0.0
b    1.0
e    4.0
dtype: float64
```

对于 DataFrame，可以从任一轴删除索引值。为了说明这一点，我们首先创建一个示例 DataFrame：

```
In [118]: data = pd.DataFrame(np.arange(16).reshape((4, 4)),
   .....:                     index=["Ohio", "Colorado", "Utah", "New York"],
   .....:                     columns=["one", "two", "three", "four"])

In [119]: data
Out[119]: 
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

调用 `drop` 并传入一个标签序列将从行标签（轴 0）中删除值：

```
In [120]: data.drop(index=["Colorado", "Ohio"])
Out[120]: 
          one  two  three  four
Utah        8    9     10    11
New York   12   13     14    15
```

要从列中删除标签，请改用 `columns` 关键字：

```
In [121]: data.drop(columns=["two"])
Out[121]: 
          one  three  four
Ohio        0      2     3
Colorado    4      6     7
Utah        8     10    11
New York   12     14    15
```

你也可以通过传递 `axis=1`（类似于 NumPy）或 `axis="columns"` 来从列中删除值：

```
In [122]: data.drop("two", axis=1)
Out[122]: 
          one  three  four
Ohio        0      2     3
Colorado    4      6     7
Utah        8     10    11
New York   12     14    15

In [123]: data.drop(["two", "four"], axis="columns")
Out[123]: 
          one  three
Ohio        0      2
Colorado    4      6
Utah        8     10
New York   12     14
```

### 索引、选择和过滤

Series 索引（`obj[...]`）的工作方式类似于 NumPy 数组索引，不同之处在于你可以使用 Series 的索引值，而不仅仅是整数。以下是一些示例：

```
In [124]: obj = pd.Series(np.arange(4.), index=["a", "b", "c", "d"])

In [125]: obj
Out[125]: 
a    0.0
b    1.0
c    2.0
d    3.0
dtype: float64

In [126]: obj["b"]
Out[126]: 1.0

In [127]: obj[1]
Out[127]: 1.0

In [128]: obj[2:4]
Out[128]: 
c    2.0
d    3.0
dtype: float64

In [129]: obj[["b", "a", "d"]]
Out[129]: 
b    1.0
a    0.0
d    3.0
dtype: float64

In [130]: obj[[1, 3]]
Out[130]: 
b    1.0
d    3.0
dtype: float64

In [131]: obj[obj < 2]
Out[131]: 
a    0.0
b    1.0
dtype: float64
```

虽然你可以通过这种方式按标签选择数据，但选择索引值的首选方式是使用特殊的 `loc` 运算符：

```
In [132]: obj.loc[["b", "a", "d"]]
Out[132]: 
b    1.0
a    0.0
d    3.0
dtype: float64
```

偏好 `loc` 的原因在于使用 `[]` 索引时对整数的不同处理。常规的基于 `[]` 的索引在索引包含整数时会将整数视为标签，因此行为会因索引的数据类型而异。例如：

```
In [133]: obj1 = pd.Series([1, 2, 3], index=[2, 0, 1])

In [134]: obj2 = pd.Series([1, 2, 3], index=["a", "b", "c"])

In [135]: obj1
Out[135]: 
2    1
0    2
1    3
dtype: int64

In [136]: obj2
Out[136]: 
a    1
b    2
c    3
dtype: int64

In [137]: obj1[[0, 1, 2]]
Out[137]: 
0    2
1    3
2    1
dtype: int64

In [138]: obj2[[0, 1, 2]]
Out[138]: 
a    1
b    2
c    3
dtype: int64
```

当使用 `loc` 时，如果索引不包含整数，表达式 `obj.loc[[0, 1, 2]]` 将会失败：

```
In [134]: obj2.loc[[0, 1]]
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
/tmp/ipykernel_804589/4185657903.py in <module>
----> 1 obj2.loc[[0, 1]]

^ LONG EXCEPTION ABBREVIATED ^

KeyError: "None of [Int64Index([0, 1], dtype="int64")] are in the [index]"
```

由于 `loc` 运算符仅使用标签进行索引，因此还有一个 `iloc` 运算符，它仅使用整数进行索引，无论索引是否包含整数，都能保持一致的工作方式：

```
In [139]: obj1.iloc[[0, 1, 2]]
Out[139]: 
2    1
0    2
1    3
dtype: int64

In [140]: obj2.iloc[[0, 1, 2]]
Out[140]: 
a    1
b    2
c    3
dtype: int64
```

##### 注意

你也可以使用标签进行切片，但其工作方式与普通 Python 切片不同，因为端点是包含在内的：

```
In [141]: obj2.loc["b":"c"]
Out[141]: 
b    2
c    3
dtype: int64
```

使用这些方法赋值会修改 Series 的相应部分：

```
In [142]: obj2.loc["b":"c"] = 5

In [143]: obj2
Out[143]: 
a    1
b    5
c    5
dtype: int64
```

##### 注意

新手常犯的一个错误是尝试像函数一样调用 `loc` 或 `iloc`，而不是使用方括号“索引”它们。使用方括号表示法是为了启用切片操作，并允许在 DataFrame 对象上进行多轴索引。

对 DataFrame 进行索引可以使用单个值或序列来检索一列或多列：

```
In [144]: data = pd.DataFrame(np.arange(16).reshape((4, 4)),
   .....:                     index=["Ohio", "Colorado", "Utah", "New York"],
   .....:                     columns=["one", "two", "three", "four"])

In [145]: data
Out[145]: 
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15

In [146]: data["two"]
Out[146]: 
Ohio         1
Colorado     5
Utah         9
New York    13
Name: two, dtype: int64

In [147]: data[["three", "one"]]
Out[147]: 
          three  one
Ohio          2    0
Colorado      6    4
Utah         10    8
New York     14   12
```

这种索引方式有一些特殊情况。第一种是使用布尔数组进行切片或选择数据：

```
In [148]: data[:2]
Out[148]: 
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7

In [149]: data[data["three"] > 5]
Out[149]: 
          one  two  three  four
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

行选择语法 `data[:2]` 是为了方便而提供的。向 `[]` 运算符传递单个元素或列表会选择列。

另一个用例是使用布尔 DataFrame 进行索引，例如由标量比较产生的 DataFrame。考虑一个通过与标量值比较产生的全为布尔值的 DataFrame：

```
In [150]: data < 5
Out[150]: 
            one    two  three   four
Ohio       True   True   True   True
Colorado   True  False  False  False
Utah      False  False  False  False
New York  False  False  False  False
```

我们可以使用这个 DataFrame 将值 0 赋给每个值为 `True` 的位置，如下所示：

```
In [151]: data[data < 5] = 0

In [152]: data
Out[152]: 
          one  two  three  four
Ohio        0    0      0     0
Colorado    0    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

#### 使用 loc 和 iloc 选择 DataFrame



与 Series 类似，DataFrame 也有特殊的属性`loc`和`iloc`，分别用于基于标签和基于整数的索引。由于 DataFrame 是二维的，你可以使用类似 NumPy 的表示法，通过轴标签（`loc`）或整数（`iloc`）来选择行和列的子集。

作为第一个例子，让我们通过标签选择单行：

```
In [153]: data
Out[153]: 
          one  two  three  four
Ohio        0    0      0     0
Colorado    0    5      6     7
Utah        8    9     10    11
New York   12   13     14    15

In [154]: data.loc["Colorado"]
Out[154]: 
one      0
two      5
three    6
four     7
Name: Colorado, dtype: int64
```

选择单行的结果是一个 Series，其索引包含 DataFrame 的列标签。要选择多行并创建一个新的 DataFrame，请传递一个标签序列：

```
In [155]: data.loc[["Colorado", "New York"]]
Out[155]: 
          one  two  three  four
Colorado    0    5      6     7
New York   12   13     14    15
```

你可以在`loc`中组合行和列选择，用逗号分隔选择条件：

```
In [156]: data.loc["Colorado", ["two", "three"]]
Out[156]: 
two      5
three    6
Name: Colorado, dtype: int64
```

接下来，我们将使用`iloc`进行一些类似的整数索引选择：

```
In [157]: data.iloc[2]
Out[157]: 
one       8
two       9
three    10
four     11
Name: Utah, dtype: int64

In [158]: data.iloc[[2, 1]]
Out[158]: 
          one  two  three  four
Utah        8    9     10    11
Colorado    0    5      6     7

In [159]: data.iloc[2, [3, 0, 1]]
Out[159]: 
four    11
one      8
two      9
Name: Utah, dtype: int64

In [160]: data.iloc[[1, 2], [3, 0, 1]]
Out[160]: 
          four  one  two
Colorado     7    0    5
Utah        11    8    9
```

这两种索引函数除了支持单个标签或标签列表外，还支持切片：

```
In [161]: data.loc[:"Utah", "two"]
Out[161]: 
Ohio        0
Colorado    5
Utah        9
Name: two, dtype: int64

In [162]: data.iloc[:, :3][data.three > 5]
Out[162]: 
          one  two  three
Colorado    0    5      6
Utah        8    9     10
New York   12   13     14
```

布尔数组可以与`loc`一起使用，但不能与`iloc`一起使用：

```
In [163]: data.loc[data.three >= 2]
Out[163]: 
          one  two  three  four
Colorado    0    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

选择和重新排列 pandas 对象中包含的数据有许多方法。对于 DataFrame，表 5-4 简要总结了其中许多方法。正如你稍后将看到的，处理层次化索引还有许多其他选项。

表 5-4\. DataFrame 的索引选项

| 类型 | 说明 |
| --- | --- |
| `df[column]` | 从 DataFrame 中选择单列或列序列；特殊情况下的便利操作：布尔数组（筛选行）、切片（切片行）或布尔 DataFrame（根据某些条件设置值） |
| `df.loc[rows]` | 通过标签从 DataFrame 中选择单行或行子集 |
| `df.loc[:, cols]` | 通过标签选择单列或列子集 |
| `df.loc[rows, cols]` | 通过标签同时选择行和列 |
| `df.iloc[rows]` | 通过整数位置从 DataFrame 中选择单行或行子集 |
| `df.iloc[:, cols]` | 通过整数位置选择单列或列子集 |
| `df.iloc[rows, cols]` | 通过整数位置同时选择行和列 |
| `df.at[row, col]` | 通过行和列标签选择单个标量值 |
| `df.iat[row, col]` | 通过行和列位置（整数）选择单个标量值 |
| `reindex` 方法 | 通过标签选择行或列 |

#### 整数索引的陷阱

使用整数索引的 pandas 对象对新用户来说可能是一个绊脚石，因为它们的工作方式与内置的 Python 数据结构（如列表和元组）不同。例如，你可能不会预料到以下代码会生成错误：

```
In [164]: ser = pd.Series(np.arange(3.))

In [165]: ser
Out[165]: 
0    0.0
1    1.0
2    2.0
dtype: float64

In [166]: ser[-1]
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
/miniconda/envs/book-env/lib/python3.10/site-packages/pandas/core/indexes/range.p
y in get_loc(self, key, method, tolerance)
    384                 try:
--> 385                     return self._range.index(new_key)
    386                 except ValueError as err:
ValueError: -1 is not in range
The above exception was the direct cause of the following exception:
KeyError                                  Traceback (most recent call last)
<ipython-input-166-44969a759c20> in <module>
----> 1 ser[-1]
/miniconda/envs/book-env/lib/python3.10/site-packages/pandas/core/series.py in __
getitem__(self, key)
    956 
    957         elif key_is_scalar:
--> 958             return self._get_value(key)
    959 
    960         if is_hashable(key):
/miniconda/envs/book-env/lib/python3.10/site-packages/pandas/core/series.py in _g
et_value(self, label, takeable)
   1067 
   1068         # Similar to Index.get_value, but we do not fall back to position
al
-> 1069         loc = self.index.get_loc(label)
   1070         return self.index._get_values_for_loc(self, loc, label)
   1071 
/miniconda/envs/book-env/lib/python3.10/site-packages/pandas/core/indexes/range.p
y in get_loc(self, key, method, tolerance)
    385                     return self._range.index(new_key)
    386                 except ValueError as err:
--> 387                     raise KeyError(key) from err
    388             self._check_indexing_error(key)
    389             raise KeyError(key)
KeyError: -1
```

在这种情况下，pandas 本可以“回退”到整数索引，但这样做通常很困难，因为可能会在用户代码中引入微妙的错误。这里我们有一个包含`0`、`1`和`2`的索引，但 pandas 不想猜测用户想要什么（基于标签的索引还是基于位置的索引）：

```
In [167]: ser
Out[167]: 
0    0.0
1    1.0
2    2.0
dtype: float64
```

另一方面，使用非整数索引时，不存在这种歧义：

```
In [168]: ser2 = pd.Series(np.arange(3.), index=["a", "b", "c"])

In [169]: ser2[-1]
Out[169]: 2.0
```

如果你有一个包含整数的轴索引，数据选择将始终是面向标签的。正如我上面所说，如果你使用`loc`（用于标签）或`iloc`（用于整数），你将得到你想要的结果：

```
In [170]: ser.iloc[-1]
Out[170]: 2.0
```

另一方面，使用整数进行切片始终是面向整数的：

```
In [171]: ser[:2]
Out[171]: 
0    0.0
1    1.0
dtype: float64
```

由于这些陷阱，最好始终优先使用`loc`和`iloc`进行索引，以避免歧义。

#### 链式索引的陷阱

在上一节中，我们了解了如何使用`loc`和`iloc`对 DataFrame 进行灵活选择。这些索引属性也可以用于就地修改 DataFrame 对象，但这样做需要一些小心。

例如，在上面的示例 DataFrame 中，我们可以通过标签或整数位置为列或行赋值：

```
In [172]: data.loc[:, "one"] = 1

In [173]: data
Out[173]: 
          one  two  three  four
Ohio        1    0      0     0
Colorado    1    5      6     7
Utah        1    9     10    11
New York    1   13     14    15

In [174]: data.iloc[2] = 5

In [175]: data
Out[175]: 
          one  two  three  four
Ohio        1    0      0     0
Colorado    1    5      6     7
Utah        5    5      5     5
New York    1   13     14    15

In [176]: data.loc[data["four"] > 5] = 3

In [177]: data
Out[177]: 
          one  two  three  four
Ohio        1    0      0     0
Colorado    3    3      3     3
Utah        5    5      5     5
New York    3    3      3     3
```

pandas 新用户常见的一个陷阱是在赋值时进行链式选择，像这样：



```
In [177]: data.loc[data.three == 5]["three"] = 6
<ipython-input-11-0ed1cf2155d5>:1: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead
```

根据数据内容，这可能会打印一个特殊的 `SettingWithCopyWarning`，它警告你正尝试修改一个临时值（`data.loc[data.three == 5]` 的非空结果），而不是原始的 DataFrame `data`，而这可能才是你的本意。这里，`data` 未被修改：

```
In [179]: data
Out[179]: 
          one  two  three  four
Ohio        1    0      0     0
Colorado    3    3      3     3
Utah        5    5      5     5
New York    3    3      3     3
```

在这些场景中，解决方法是将链式赋值重写为使用单个 `loc` 操作：

```
In [180]: data.loc[data.three == 5, "three"] = 6

In [181]: data
Out[181]: 
          one  two  three  four
Ohio        1    0      0     0
Colorado    3    3      3     3
Utah        5    5      6     5
New York    3    3      3     3
```

一个经验法则是，在进行赋值时避免使用链式索引。还有其他一些情况，pandas 会因链式索引而生成 `SettingWithCopyWarning`。我建议你参考 pandas 在线文档中的这个主题。

### 算术运算与数据对齐

pandas 可以大大简化对具有不同索引的对象的操作。例如，当你对对象进行加法运算时，如果任何索引对不相同，结果中的相应索引将是索引对的并集。让我们看一个例子：

```
In [182]: s1 = pd.Series([7.3, -2.5, 3.4, 1.5], index=["a", "c", "d", "e"])

In [183]: s2 = pd.Series([-2.1, 3.6, -1.5, 4, 3.1],
   .....:                index=["a", "c", "e", "f", "g"])

In [184]: s1
Out[184]: 
a    7.3
c   -2.5
d    3.4
e    1.5
dtype: float64

In [185]: s2
Out[185]: 
a   -2.1
c    3.6
e   -1.5
f    4.0
g    3.1
dtype: float64
```

将它们相加得到：

```
In [186]: s1 + s2
Out[186]: 
a    5.2
c    1.1
d    NaN
e    0.0
f    NaN
g    NaN
dtype: float64
```

内部数据对齐会在不重叠的标签位置引入缺失值。然后，缺失值会在进一步的算术计算中传播。

对于 DataFrame，对齐是在行和列上同时进行的：

```
In [187]: df1 = pd.DataFrame(np.arange(9.).reshape((3, 3)), columns=list("bcd"),
   .....:                    index=["Ohio", "Texas", "Colorado"])

In [188]: df2 = pd.DataFrame(np.arange(12.).reshape((4, 3)), columns=list("bde"),
   .....:                    index=["Utah", "Ohio", "Texas", "Oregon"])

In [189]: df1
Out[189]: 
            b    c    d
Ohio      0.0  1.0  2.0
Texas     3.0  4.0  5.0
Colorado  6.0  7.0  8.0

In [190]: df2
Out[190]: 
          b     d     e
Utah    0.0   1.0   2.0
Ohio    3.0   4.0   5.0
Texas   6.0   7.0   8.0
Oregon  9.0  10.0  11.0
```

将它们相加会返回一个 DataFrame，其索引和列是每个 DataFrame 中索引和列的并集：

```
In [191]: df1 + df2
Out[191]: 
            b   c     d   e
Colorado  NaN NaN   NaN NaN
Ohio      3.0 NaN   6.0 NaN
Oregon    NaN NaN   NaN NaN
Texas     9.0 NaN  12.0 NaN
Utah      NaN NaN   NaN NaN
```

由于 `"c"` 和 `"e"` 列在两个 DataFrame 对象中都不存在，它们在结果中显示为缺失。对于两个对象中不共有的标签行，情况也是如此。

如果你将没有共同列或行标签的 DataFrame 对象相加，结果将包含所有空值：

```
In [192]: df1 = pd.DataFrame({"A": [1, 2]})

In [193]: df2 = pd.DataFrame({"B": [3, 4]})

In [194]: df1
Out[194]: 
   A
0  1
1  2

In [195]: df2
Out[195]: 
   B
0  3
1  4

In [196]: df1 + df2
Out[196]: 
    A   B
0 NaN NaN
1 NaN NaN
```

#### 带填充值的算术方法

在具有不同索引的对象之间的算术运算中，你可能希望在某个轴标签在一个对象中存在而在另一个对象中不存在时，用一个特殊值（如 0）来填充。这里有一个例子，我们通过将 `np.nan` 赋值给它来将一个特定值设置为 NA（空值）：

```
In [197]: df1 = pd.DataFrame(np.arange(12.).reshape((3, 4)),
   .....:                    columns=list("abcd"))

In [198]: df2 = pd.DataFrame(np.arange(20.).reshape((4, 5)),
   .....:                    columns=list("abcde"))

In [199]: df2.loc[1, "b"] = np.nan

In [200]: df1
Out[200]: 
     a    b     c     d
0  0.0  1.0   2.0   3.0
1  4.0  5.0   6.0   7.0
2  8.0  9.0  10.0  11.0

In [201]: df2
Out[201]: 
      a     b     c     d     e
0   0.0   1.0   2.0   3.0   4.0
1   5.0   NaN   7.0   8.0   9.0
2  10.0  11.0  12.0  13.0  14.0
3  15.0  16.0  17.0  18.0  19.0
```

将它们相加会在不重叠的位置产生缺失值：

```
In [202]: df1 + df2
Out[202]: 
      a     b     c     d   e
0   0.0   2.0   4.0   6.0 NaN
1   9.0   NaN  13.0  15.0 NaN
2  18.0  20.0  22.0  24.0 NaN
3   NaN   NaN   NaN   NaN NaN
```

在 `df1` 上使用 `add` 方法时，我传入 `df2` 和一个 `fill_value` 参数，该参数会用传入的值替换运算中的任何缺失值：

```
In [203]: df1.add(df2, fill_value=0)
Out[203]: 
      a     b     c     d     e
0   0.0   2.0   4.0   6.0   4.0
1   9.0   5.0  13.0  15.0   9.0
2  18.0  20.0  22.0  24.0  14.0
3  15.0  16.0  17.0  18.0  19.0
```

有关 Series 和 DataFrame 算术方法的列表，请参阅 表 5-5。每个方法都有一个以字母 `r` 开头的对应方法，其参数顺序相反。因此，以下两个语句是等价的：

```
In [204]: 1 / df1
Out[204]: 
       a         b         c         d
0    inf  1.000000  0.500000  0.333333
1  0.250  0.200000  0.166667  0.142857
2  0.125  0.111111  0.100000  0.090909

In [205]: df1.rdiv(1)
Out[205]: 
       a         b         c         d
0    inf  1.000000  0.500000  0.333333
1  0.250  0.200000  0.166667  0.142857
2  0.125  0.111111  0.100000  0.090909
```

类似地，在重新索引 Series 或 DataFrame 时，你也可以指定一个不同的填充值：

```
In [206]: df1.reindex(columns=df2.columns, fill_value=0)
Out[206]: 
     a    b     c     d  e
0  0.0  1.0   2.0   3.0  0
1  4.0  5.0   6.0   7.0  0
2  8.0  9.0  10.0  11.0  0
```

表 5-5. 灵活的算术方法

| 方法 | 描述 |
| --- | --- |
| `add`, `radd` | 加法 (+) 的方法 |
| `sub`, `rsub` | 减法 (-) 的方法 |
| `div`, `rdiv` | 除法 (/) 的方法 |
| `floordiv`, `rfloordiv` | 整除 (//) 的方法 |
| `mul`, `rmul` | 乘法 (*) 的方法 |
| `pow`, `rpow` | 求幂 (**) 的方法 |

#### DataFrame 与 Series 之间的运算

与不同维度的 NumPy 数组一样，DataFrame 和 Series 之间的算术运算也是定义好的。首先，作为一个启发性的例子，考虑一个二维数组与其一行之间的差值：

```
In [207]: arr = np.arange(12.).reshape((3, 4))

In [208]: arr
Out[208]: 
array([[ 0.,  1.,  2.,  3.],
       [ 4.,  5.,  6.,  7.],
       [ 8.,  9., 10., 11.]])

In [209]: arr[0]
Out[209]: array([0., 1., 2., 3.])

In [210]: arr - arr[0]
Out[210]: 
array([[0., 0., 0., 0.],
       [4., 4., 4., 4.],
       [8., 8., 8., 8.]])
```

当我们从 `arr` 中减去 `arr[0]` 时，减法会对每一行执行一次。这被称为*广播*，在 附录 A 中关于通用 NumPy 数组的部分有更详细的解释。DataFrame 和 Series 之间的运算类似：

```
In [211]: frame = pd.DataFrame(np.arange(12.).reshape((4, 3)),
   .....:                      columns=list("bde"),
   .....:                      index=["Utah", "Ohio", "Texas", "Oregon"])

In [212]: series = frame.iloc[0]

In [213]: frame
Out[213]: 
          b     d     e
Utah    0.0   1.0   2.0
Ohio    3.0   4.0   5.0
Texas   6.0   7.0   8.0
Oregon  9.0  10.0  11.0

In [214]: series
Out[214]: 
b    0.0
d    1.0
e    2.0
Name: Utah, dtype: float64
```



默认情况下，`DataFrame`与`Series`之间的算术运算会将`Series`的索引与`DataFrame`的列进行匹配，并沿行进行广播：

```
In [215]: frame - series
Out[215]: 
          b    d    e
Utah    0.0  0.0  0.0
Ohio    3.0  3.0  3.0
Texas   6.0  6.0  6.0
Oregon  9.0  9.0  9.0
```

如果某个索引值在`DataFrame`的列或`Series`的索引中都找不到，那么对象将被重新索引以形成并集：

```
In [216]: series2 = pd.Series(np.arange(3), index=["b", "e", "f"])

In [217]: series2
Out[217]: 
b    0
e    1
f    2
dtype: int64

In [218]: frame + series2
Out[218]: 
          b   d     e   f
Utah    0.0 NaN   3.0 NaN
Ohio    3.0 NaN   6.0 NaN
Texas   6.0 NaN   9.0 NaN
Oregon  9.0 NaN  12.0 NaN
```

如果你想改为沿列进行广播，按行匹配，你必须使用某个算术方法并指定按索引匹配。例如：

```
In [219]: series3 = frame["d"]

In [220]: frame
Out[220]: 
          b     d     e
Utah    0.0   1.0   2.0
Ohio    3.0   4.0   5.0
Texas   6.0   7.0   8.0
Oregon  9.0  10.0  11.0

In [221]: series3
Out[221]: 
Utah       1.0
Ohio       4.0
Texas      7.0
Oregon    10.0
Name: d, dtype: float64

In [222]: frame.sub(series3, axis="index")
Out[222]: 
          b    d    e
Utah   -1.0  0.0  1.0
Ohio   -1.0  0.0  1.0
Texas  -1.0  0.0  1.0
Oregon -1.0  0.0  1.0
```

你传递的轴是*要匹配的轴*。在这个例子中，我们的意思是按`DataFrame`的行索引匹配（`axis="index"`），并沿列进行广播。

### 函数应用与映射

NumPy ufunc（逐元素数组方法）也适用于 pandas 对象：

```
In [223]: frame = pd.DataFrame(np.random.standard_normal((4, 3)),
   .....:                      columns=list("bde"),
   .....:                      index=["Utah", "Ohio", "Texas", "Oregon"])

In [224]: frame
Out[224]: 
               b         d         e
Utah   -0.204708  0.478943 -0.519439
Ohio   -0.555730  1.965781  1.393406
Texas   0.092908  0.281746  0.769023
Oregon  1.246435  1.007189 -1.296221

In [225]: np.abs(frame)
Out[225]: 
               b         d         e
Utah    0.204708  0.478943  0.519439
Ohio    0.555730  1.965781  1.393406
Texas   0.092908  0.281746  0.769023
Oregon  1.246435  1.007189  1.296221
```

另一个常见的操作是将一维数组上的函数应用到每一列或每一行。`DataFrame`的`apply`方法正是做这个的：

```
In [226]: def f1(x):
   .....:     return x.max() - x.min()

In [227]: frame.apply(f1)
Out[227]: 
b    1.802165
d    1.684034
e    2.689627
dtype: float64
```

这里，函数`f1`（计算`Series`最大值与最小值之差）在`frame`的每一列上被调用一次。结果是一个以`frame`的列作为其索引的`Series`。

如果你向`apply`传递`axis="columns"`，函数将改为在每一行上调用一次。一个有用的思考方式是“跨列应用”：

```
In [228]: frame.apply(f1, axis="columns")
Out[228]: 
Utah      0.998382
Ohio      2.521511
Texas     0.676115
Oregon    2.542656
dtype: float64
```

许多最常见的数组统计方法（如`sum`和`mean`）都是`DataFrame`的方法，因此使用`apply`并非必需。

传递给`apply`的函数不必返回标量值；它也可以返回一个包含多个值的`Series`：

```
In [229]: def f2(x):
   .....:     return pd.Series([x.min(), x.max()], index=["min", "max"])

In [230]: frame.apply(f2)
Out[230]: 
            b         d         e
min -0.555730  0.281746 -1.296221
max  1.246435  1.965781  1.393406
```

逐元素的 Python 函数也可以使用。假设你想从`frame`中的每个浮点值计算一个格式化的字符串。你可以用`applymap`来实现：

```
In [231]: def my_format(x):
   .....:     return f"{x:.2f}"

In [232]: frame.applymap(my_format)
Out[232]: 
            b     d      e
Utah    -0.20  0.48  -0.52
Ohio    -0.56  1.97   1.39
Texas    0.09  0.28   0.77
Oregon   1.25  1.01  -1.30
```

`applymap`这个名字的由来是因为`Series`有一个`map`方法用于应用逐元素函数：

```
In [233]: frame["e"].map(my_format)
Out[233]: 
Utah      -0.52
Ohio       1.39
Texas      0.77
Oregon    -1.30
Name: e, dtype: object
```

### 排序与排名

按某个标准对数据集进行排序是另一个重要的内置操作。要按行或列标签进行字典序排序，请使用`sort_index`方法，它返回一个新的、已排序的对象：

```
In [234]: obj = pd.Series(np.arange(4), index=["d", "a", "b", "c"])

In [235]: obj
Out[235]: 
d    0
a    1
b    2
c    3
dtype: int64

In [236]: obj.sort_index()
Out[236]: 
a    1
b    2
c    3
d    0
dtype: int64
```

对于`DataFrame`，你可以按任一轴的索引排序：

```
In [237]: frame = pd.DataFrame(np.arange(8).reshape((2, 4)),
   .....:                      index=["three", "one"],
   .....:                      columns=["d", "a", "b", "c"])

In [238]: frame
Out[238]: 
       d  a  b  c
three  0  1  2  3
one    4  5  6  7

In [239]: frame.sort_index()
Out[239]: 
       d  a  b  c
one    4  5  6  7
three  0  1  2  3

In [240]: frame.sort_index(axis="columns")
Out[240]: 
       a  b  c  d
three  1  2  3  0
one    5  6  7  4
```

数据默认按升序排序，但也可以按降序排序：

```
In [241]: frame.sort_index(axis="columns", ascending=False)
Out[241]: 
       d  c  b  a
three  0  3  2  1
one    4  7  6  5
```

要按`Series`的值排序，请使用其`sort_values`方法：

```
In [242]: obj = pd.Series([4, 7, -3, 2])

In [243]: obj.sort_values()
Out[243]: 
2   -3
3    2
0    4
1    7
dtype: int64
```

默认情况下，任何缺失值都会被排序到`Series`的末尾：

```
In [244]: obj = pd.Series([4, np.nan, 7, np.nan, -3, 2])

In [245]: obj.sort_values()
Out[245]: 
4   -3.0
5    2.0
0    4.0
2    7.0
1    NaN
3    NaN
dtype: float64
```

使用`na_position`选项可以将缺失值排序到开头：

```
In [246]: obj.sort_values(na_position="first")
Out[246]: 
1    NaN
3    NaN
4   -3.0
5    2.0
0    4.0
2    7.0
dtype: float64
```

对`DataFrame`排序时，你可以使用一列或多列的数据作为排序键。为此，请向`sort_values`传递一个或多个列名：

```
In [247]: frame = pd.DataFrame({"b": [4, 7, -3, 2], "a": [0, 1, 0, 1]})

In [248]: frame
Out[248]: 
   b  a
0  4  0
1  7  1
2 -3  0
3  2  1

In [249]: frame.sort_values("b")
Out[249]: 
   b  a
2 -3  0
3  2  1
0  4  0
1  7  1
```

要按多列排序，请传递一个名称列表：

```
In [250]: frame.sort_values(["a", "b"])
Out[250]: 
   b  a
2 -3  0
0  4  0
3  2  1
1  7  1
```

*排名*为数组中的有效数据点分配从 1 到数据点数量的排名，从最低值开始。`Series`和`DataFrame`的`rank`方法是查看的地方；默认情况下，`rank`通过为每个组分配平均排名来处理并列：

```
In [251]: obj = pd.Series([7, -5, 7, 4, 2, 0, 4])

In [252]: obj.rank()
Out[252]: 
0    6.5
1    1.0
2    6.5
3    4.5
4    3.0
5    2.0
6    4.5
dtype: float64
```

排名也可以根据数据中观察到的顺序来分配：

```
In [253]: obj.rank(method="first")
Out[253]: 
0    6.0
1    1.0
2    7.0
3    4.0
4    3.0
5    2.0
6    5.0
dtype: float64
```

这里，条目 0 和 2 没有使用平均排名 6.5，而是被设置为 6 和 7，因为标签 0 在数据中先于标签 2 出现。

你也可以按降序排名：

```
In [254]: obj.rank(ascending=False)
Out[254]: 
0    1.5
1    7.0
2    1.5
3    3.5
4    5.0
5    6.0
6    3.5
dtype: float64
```

有关可用的并列处理方法列表，请参见表 5-6。

`DataFrame`可以按行或列计算排名：




## 5.3 汇总与计算描述性统计

pandas 对象配备了一套常用的数学和统计方法。其中大多数属于*归约*或*汇总统计*的范畴，即从 Series 中提取单个值（如总和或均值），或从 DataFrame 的行或列中提取一系列值的方法。与 NumPy 数组上的类似方法相比，它们内置了对缺失数据的处理。考虑一个小型 DataFrame：

```
In [267]: df = pd.DataFrame([[1.4, np.nan], [7.1, -4.5],
   .....:                    [np.nan, np.nan], [0.75, -1.3]],
   .....:                   index=["a", "b", "c", "d"],
   .....:                   columns=["one", "two"])

In [268]: df
Out[268]: 
    one  two
a  1.40  NaN
b  7.10 -4.5
c   NaN  NaN
d  0.75 -1.3
```

调用 `DataFrame` 的 `sum` 方法会返回一个包含列总和的 Series：

```
In [269]: df.sum()
Out[269]: 
one    9.25
two   -5.80
dtype: float64
```

传入 `axis="columns"` 或 `axis=1` 则会按列求和：

```
In [270]: df.sum(axis="columns")
Out[270]: 
a    1.40
b    2.60
c    0.00
d   -0.55
dtype: float64
```

当整行或整列全部为 NA 值时，总和为 0；而如果任何值不是 NA，则结果为 NA。可以通过 `skipna` 选项禁用此行为，此时行或列中的任何 NA 值都会导致相应结果为 NA：

```
In [271]: df.sum(axis="index", skipna=False)
Out[271]: 
one   NaN
two   NaN
dtype: float64

In [272]: df.sum(axis="columns", skipna=False)
Out[272]: 
a     NaN
b    2.60
c     NaN
d   -0.55
dtype: float64
```

某些聚合操作，如 `mean`，需要至少一个非 NA 值才能产生数值结果，因此我们得到：

```
In [273]: df.mean(axis="columns")
Out[273]: 
a    1.400
b    1.300
c      NaN
d   -0.275
dtype: float64
```

有关每种归约方法的常见选项列表，请参阅 表 5-7。

表 5-7. 归约方法的选项

| 方法 | 描述 |
| --- | --- |
| `axis` | 归约的轴；对于 `DataFrame` 的行使用 "index"，对于列使用 "columns" |
| `skipna` | 排除缺失值；默认为 `True` |
| `level` | 如果轴是分层索引（`MultiIndex`），则按级别分组归约 |

一些方法，如 `idxmin` 和 `idxmax`，返回间接统计量，例如达到最小值或最大值的索引值：

```
In [274]: df.idxmax()
Out[274]: 
one    b
two    d
dtype: object
```

其他方法是*累积*操作：

```
In [275]: df.cumsum()
Out[275]: 
    one  two
a  1.40  NaN
b  8.50 -4.5
c   NaN  NaN
d  9.25 -5.8
```

有些方法既不是归约也不是累积。`describe` 就是一个这样的例子，它一次性生成多个汇总统计量：

```
In [276]: df.describe()
Out[276]: 
            one       two
count  3.000000  2.000000
mean   3.083333 -2.900000
std    3.493685  2.262742
min    0.750000 -4.500000
25%    1.075000 -3.700000
50%    1.400000 -2.900000
75%    4.250000 -2.100000
max    7.100000 -1.300000
```

对于非数值数据，`describe` 会生成替代的汇总统计量：

```
In [277]: obj = pd.Series(["a", "a", "b", "c"] * 4)

In [278]: obj.describe()
Out[278]: 
count     16
unique     3
top        a
freq       8
dtype: object
```

有关汇总统计量和相关方法的完整列表，请参阅 表 5-8。

表 5-8. 描述性统计和汇总统计

| 方法 | 描述 |
| --- | --- |
| `count` | 非 NA 值的数量 |
| `describe` | 计算一组汇总统计量 |
| `min, max` | 计算最小值和最大值 |
| `argmin, argmax` | 分别计算获得最小值或最大值的索引位置（整数）；在 `DataFrame` 对象上不可用 |
| `idxmin, idxmax` | 分别计算获得最小值或最大值的索引标签 |
| `quantile` | 计算从 0 到 1 的样本分位数（默认：0.5） |
| `sum` | 值的总和 |
| `mean` | 值的平均值 |
| `median` | 值的算术中位数（50% 分位数） |
| `mad` | 与平均值的平均绝对偏差 |
| `prod` | 所有值的乘积 |
| `var` | 值的样本方差 |
| `std` | 值的样本标准差 |
| `skew` | 值的样本偏度（三阶矩） |
| `kurt` | 值的样本峰度（四阶矩） |
| `cumsum` | 值的累积和 |
| `cummin, cummax` | 分别是值的累积最小值或最大值 |
| `cumprod` | 值的累积乘积 |
| `diff` | 计算一阶差分（对时间序列有用） |
| `pct_change` | 计算百分比变化 |

### 相关系数与协方差

一些汇总统计量，如相关系数和协方差，是从成对的参数计算得出的。让我们考虑一些最初从雅虎财经获取并以二进制 Python pickle 文件形式提供在本书配套数据集中的股票价格和成交量 DataFrame：

```
In [279]: price = pd.read_pickle("examples/yahoo_price.pkl")

In [280]: volume = pd.read_pickle("examples/yahoo_volume.pkl")
```

我现在计算价格的百分比变化，这是一个时间序列操作，将在 第 11 章 中进一步探讨：

```
In [281]: price.pct_change()
Out[281]: 
                AAPL      GOOG       IBM      MSFT
2003-01-02       NaN       NaN       NaN       NaN
2003-01-03  0.006757       NaN  0.011634 -0.015761
2003-01-06  0.000000       NaN  0.009934  0.012294
2003-01-07 -0.011926       NaN -0.010459  0.000000
2003-01-08 -0.015789       NaN  0.000000 -0.013416
...              ...       ...       ...       ...
2010-12-31  0.001657  0.004319  0.000306  0.001816
```

现在计算百分比变化之间的相关系数：

```
In [282]: price.pct_change().corr()
Out[282]: 
          AAPL      GOOG       IBM      MSFT
AAPL  1.000000  0.407919  0.286214  0.425497
GOOG  0.407919  1.000000  0.251843  0.469463
IBM   0.286214  0.251843  1.000000  0.499764
MSFT  0.425497  0.469463  0.499764  1.000000
```

类似地，我们可以计算协方差：

```
In [283]: price.pct_change().cov()
Out[283]: 
          AAPL      GOOG       IBM      MSFT
AAPL  0.001028  0.000231  0.000075  0.000188
GOOG  0.000231  0.000301  0.000038  0.000112
IBM   0.000075  0.000038  0.000069  0.000055
MSFT  0.000188  0.000112  0.000055  0.000183
```

`DataFrame.corrwith` 方法可用于计算 `DataFrame` 与 Series 或另一个 `DataFrame` 之间的成对相关系数：

```
In [284]: price.corrwith(volume)
Out[284]: 
AAPL    0.684124
GOOG    0.407919
IBM     0.286214
MSFT    0.425497
dtype: float64
```

传入 `axis="columns"` 则按行进行成对相关性计算。要计算与另一个 `DataFrame` 的相关系数，请传入另一个 `DataFrame`：

```
In [285]: price.corrwith(volume, axis="columns")
Out[285]: 
2003-01-02         NaN
2003-01-03   -0.064418
2003-01-06   -0.011640
2003-01-07    0.030467
2003-01-08    0.000482
                  ...   
2010-12-30    0.045111
2010-12-31    0.006961
dtype: float64
```

向 `corrwith` 传入 `drop=False` 可以保留所有列：

```
In [286]: price.corrwith(volume, axis="columns", drop=False)
Out[286]: 
                AAPL      GOOG       IBM      MSFT
2003-01-02       NaN       NaN       NaN       NaN
2003-01-03 -0.064418       NaN -0.064418 -0.064418
2003-01-06 -0.011640       NaN -0.011640 -0.011640
2003-01-07  0.030467       NaN  0.030467  0.030467
2003-01-08  0.000482       NaN  0.000482  0.000482
...              ...       ...       ...       ...
2010-12-30  0.045111       NaN  0.045111  0.045111
2010-12-31  0.006961       NaN  0.006961  0.006961
```

### 唯一值、值计数和成员资格

另一个重要的方法是 `unique`，它返回 Series 中唯一值的数组：

```
In [287]: obj = pd.Series(["c", "a", "d", "a", "a", "b", "b", "c", "c"])

In [288]: obj.unique()
Out[288]: array(['c', 'a', 'd', 'b'], dtype=object)
```

唯一值不一定按排序顺序返回。如果需要，我们可以对结果使用 `sort_values`。

`value_counts` 计算一个包含值频率的 Series：

```
In [289]: obj.value_counts()
Out[289]: 
c    3
a    3
b    2
d    1
dtype: int64
```

默认情况下，值按降序返回。`value_counts` 也可作为顶级 pandas 方法使用：

```
In [290]: pd.value_counts(obj, sort=False)
Out[290]: 
c    3
a    3
d    1
b    2
dtype: int64
```

`isin` 执行向量化的集合成员资格检查，可用于将数据集过滤到 Series 中的值子集或 `DataFrame` 中的匹配行：

```
In [291]: obj
Out[291]: 
0    c
1    a
2    d
3    a
4    a
5    b
6    b
7    c
8    c
dtype: object

In [292]: mask = obj.isin(["b", "c"])

In [293]: mask
Out[293]: 
0     True
1    False
2    False
3    False
4    False
5     True
6     True
7     True
8     True
dtype: bool

In [294]: obj[mask]
Out[294]: 
0    c
5    b
6    b
7    c
8    c
dtype: object
```

与 `isin` 相关的是 `Index.get_indexer` 方法，它从另一个非重复值的类数组对象中给你一个索引数组：

```
In [295]: to_match = ["c", "a", "b", "b", "c", "a"]

In [296]: unique_vals = obj.unique()

In [297]: unique_vals
Out[297]: array(['c', 'a', 'd', 'b'], dtype=object)

In [298]: pd.Index(unique_vals).get_indexer(to_match)
Out[298]: array([0, 1, 3, 3, 0, 1])
```

在某些情况下，你可能想要计算多个相关列的直方图。这里有一个例子：

```
In [299]: data = pd.DataFrame({"Qu1": [1, 3, 3, 3, 2],
   .....:                       "Qu2": [2, 3, 1, 2, 3],
   .....:                       "Qu3": [1, 5, 2, 4, 4]})

In [300]: data
Out[300]: 
   Qu1  Qu2  Qu3
0    1    2    1
1    3    3    5
2    3    1    2
3    3    2    4
4    2    3    4

In [301]: data.apply(pd.value_counts)
Out[301]: 
   Qu1  Qu2  Qu3
1    1    1    1
2    1    2    1
3    3    2    0
4    0    0    2
5    0    0    1
```

这里，结果中的行标签是在所有列中找到的不同值。值是该值在每列中的相应计数。请注意，结果中的任何缺失值默认用 `NaN` 填充。




### 相关性与协方差

`Series` 的 `corr` 方法用于计算两个 `Series` 中重叠的、非 NA 的、按索引对齐的值的相关性。类似地，`cov` 方法计算协方差：

```python
In [283]: returns["MSFT"].corr(returns["IBM"])
Out[283]: 0.49976361144151144

In [284]: returns["MSFT"].cov(returns["IBM"])
Out[284]: 8.870655479703546e-05
```

由于 `MSFT` 是一个有效的 Python 变量名，我们也可以使用更简洁的语法来选择这些列：

```python
In [285]: returns["MSFT"].corr(returns["IBM"])
Out[285]: 0.49976361144151144
```

另一方面，`DataFrame` 的 `corr` 和 `cov` 方法则分别返回一个完整的相关性矩阵或协方差矩阵，其形式为一个 `DataFrame`：

```python
In [286]: returns.corr()
Out[286]: 
          AAPL      GOOG       IBM      MSFT
AAPL  1.000000  0.407919  0.386817  0.389695
GOOG  0.407919  1.000000  0.405099  0.465919
IBM   0.386817  0.405099  1.000000  0.499764
MSFT  0.389695  0.465919  0.499764  1.000000

In [287]: returns.cov()
Out[287]: 
          AAPL      GOOG       IBM      MSFT
AAPL  0.000277  0.000107  0.000078  0.000095
GOOG  0.000107  0.000251  0.000078  0.000108
IBM   0.000078  0.000078  0.000146  0.000089
MSFT  0.000095  0.000108  0.000089  0.000215
```

使用 `DataFrame` 的 `corrwith` 方法，你可以计算一个 `DataFrame` 的列或行与另一个 `Series` 或 `DataFrame` 之间的成对相关性。传入一个 `Series` 会返回一个 `Series`，其中包含为每一列计算的相关性值：

```python
In [288]: returns.corrwith(returns["IBM"])
Out[288]: 
AAPL    0.386817
GOOG    0.405099
IBM     1.000000
MSFT    0.499764
dtype: float64
```

传入一个 `DataFrame` 则计算匹配列名之间的相关性。这里，我计算了百分比变化与成交量之间的相关性：

```python
In [289]: returns.corrwith(volume)
Out[289]: 
AAPL   -0.075565
GOOG   -0.007067
IBM    -0.204849
MSFT   -0.092950
dtype: float64
```

传入 `axis="columns"` 则会逐行进行计算。在所有情况下，数据点在计算相关性之前都会按标签对齐。

### 唯一值、值计数与成员资格

另一类相关方法用于提取一维 `Series` 中包含的值的信息。为了说明这些方法，考虑以下示例：

```python
In [290]: obj = pd.Series(["c", "a", "d", "a", "a", "b", "b", "c", "c"])
```

第一个函数是 `unique`，它返回一个包含 `Series` 中唯一值的数组：

```python
In [291]: uniques = obj.unique()

In [292]: uniques
Out[292]: array(['c', 'a', 'd', 'b'], dtype=object)
```

唯一值不一定按首次出现的顺序返回，也不一定是排序后的顺序，但可以在需要时进行排序（`uniques.sort()`）。类似地，`value_counts` 计算一个包含值频率的 `Series`：

```python
In [293]: obj.value_counts()
Out[293]: 
c    3
a    3
b    2
d    1
dtype: int64
```

为了方便，该 `Series` 按值降序排列。`value_counts` 也可以作为顶层 `pandas` 方法使用，可用于 `NumPy` 数组或其他 Python 序列：

```python
In [294]: pd.value_counts(obj.to_numpy(), sort=False)
Out[294]: 
c    3
a    3
d    1
b    2
dtype: int64
```

`isin` 执行向量化的集合成员资格检查，可用于将数据集过滤为 `Series` 或 `DataFrame` 中某一列的值的子集：

```python
In [295]: obj
Out[295]: 
0    c
1    a
2    d
3    a
4    a
5    b
6    b
7    c
8    c
dtype: object

In [296]: mask = obj.isin(["b", "c"])

In [297]: mask
Out[297]: 
0     True
1    False
2    False
3    False
4    False
5     True
6     True
7     True
8     True
dtype: bool

In [298]: obj[mask]
Out[298]: 
0    c
5    b
6    b
7    c
8    c
dtype: object
```

与 `isin` 相关的是 `Index.get_indexer` 方法，它可以从一个可能包含非唯一值的数组生成一个索引数组，指向另一个唯一值数组：

```python
In [299]: to_match = pd.Series(["c", "a", "b", "b", "c", "a"])

In [300]: unique_vals = pd.Series(["c", "b", "a"])

In [301]: indices = pd.Index(unique_vals).get_indexer(to_match)

In [302]: indices
Out[302]: array([0, 2, 1, 1, 0, 2])
```

有关这些方法的参考，请参见 表 5-9。

**表 5-9. 唯一值、值计数与集合成员资格方法**

| 方法 | 描述 |
| --- | --- |
| `isin` | 计算一个布尔数组，指示每个 `Series` 或 `DataFrame` 的值是否包含在传入的值序列中 |
| `get_indexer` | 计算一个数组中每个值在另一个唯一值数组中的整数索引；有助于数据对齐和连接类型的操作 |
| `unique` | 计算 `Series` 中唯一值的数组，按观察到的顺序返回 |
| `value_counts` | 返回一个 `Series`，其索引为唯一值，值为频率，按计数降序排列 |

在某些情况下，你可能想计算 `DataFrame` 中多个相关列的直方图。以下是一个示例：

```python
In [303]: data = pd.DataFrame({"Qu1": [1, 3, 4, 3, 4],
   .....:                      "Qu2": [2, 3, 1, 2, 3],
   .....:                      "Qu3": [1, 5, 2, 4, 4]})

In [304]: data
Out[304]: 
   Qu1  Qu2  Qu3
0    1    2    1
1    3    3    5
2    4    1    2
3    3    2    4
4    4    3    4
```

我们可以计算单列的值计数，如下所示：

```python
In [305]: data["Qu1"].value_counts().sort_index()
Out[305]: 
1    1
3    2
4    2
Name: Qu1, dtype: int64
```

要为所有列计算此值，可以将 `pandas.value_counts` 传递给 `DataFrame` 的 `apply` 方法：

```python
In [306]: result = data.apply(pd.value_counts).fillna(0)

In [307]: result
Out[307]: 
   Qu1  Qu2  Qu3
1  1.0  1.0  1.0
2  0.0  2.0  1.0
3  2.0  2.0  0.0
4  2.0  0.0  2.0
5  0.0  0.0  1.0
```

这里，结果中的行标签是所有列中出现的唯一值。值是这些值在每一列中的相应计数。

还有一个 `DataFrame.value_counts` 方法，但它通过将 `DataFrame` 的每一行视为一个元组来计算计数，以确定每个唯一行的出现次数：

```python
In [308]: data = pd.DataFrame({"a": [1, 1, 1, 2, 2], "b": [0, 0, 1, 0, 0]})

In [309]: data
Out[309]: 
   a  b
0  1  0
1  1  0
2  1  1
3  2  0
4  2  0

In [310]: data.value_counts()
Out[310]: 
a  b
1  0    2
2  0    2
1  1    1
dtype: int64
```

在这种情况下，结果的索引表示唯一行，这是一个层次化索引，我们将在 第 8 章 中更详细地探讨这个主题。

## 5.4 结论

在下一章中，我们将讨论使用 `pandas` 读取（或*加载*）和写入数据集的工具。之后，我们将更深入地探讨使用 `pandas` 进行数据清洗、整理、分析和可视化的工具。

# 第 6 章. 数据加载、存储与文件格式

读取数据并使其可访问（通常称为*数据加载*）是使用本书中大多数工具的必要第一步。术语*解析*有时也用于描述加载文本数据并将其解释为表格和不同的数据类型。我将重点介绍使用 `pandas` 进行数据输入和输出，尽管其他库中有许多工具可以帮助读取和写入各种格式的数据。

输入和输出通常分为几个主要类别：读取文本文件和其他更高效的磁盘格式、从数据库加载数据，以及与网络源（如 Web API）进行交互。

## 6.1 读写文本格式数据



pandas 提供了大量用于将表格数据读取为 DataFrame 对象的函数。表 6-1 总结了其中一部分；`pandas.read_csv` 是本书中最常用的函数之一。我们将在第 6.2 节“二进制数据格式”中讨论二进制数据格式。

### 表 6-1. pandas 中的文本和二进制数据加载函数

| 函数 | 描述 |
| --- | --- |
| `read_csv` | 从文件、URL 或类文件对象加载分隔数据；默认使用逗号作为分隔符 |
| `read_fwf` | 读取固定宽度列格式的数据（即无分隔符） |
| `read_clipboard` | `read_csv` 的变体，从剪贴板读取数据；对于从网页转换表格很有用 |
| `read_excel` | 从 Excel XLS 或 XLSX 文件读取表格数据 |
| `read_hdf` | 读取由 pandas 写入的 HDF5 文件 |
| `read_html` | 读取给定 HTML 文档中找到的所有表格 |
| `read_json` | 从 JSON（JavaScript 对象表示法）字符串表示、文件、URL 或类文件对象读取数据 |
| `read_feather` | 读取 Feather 二进制文件格式 |
| `read_orc` | 读取 Apache ORC 二进制文件格式 |
| `read_parquet` | 读取 Apache Parquet 二进制文件格式 |
| `read_pickle` | 读取使用 Python pickle 格式存储的 pandas 对象 |
| `read_sas` | 读取以 SAS 系统自定义存储格式之一存储的 SAS 数据集 |
| `read_spss` | 读取由 SPSS 创建的数据文件 |
| `read_sql` | 读取 SQL 查询的结果（使用 SQLAlchemy） |
| `read_sql_table` | 读取整个 SQL 表（使用 SQLAlchemy）；等同于使用 `read_sql` 并编写查询来选择该表中的所有内容 |
| `read_stata` | 从 Stata 文件格式读取数据集 |
| `read_xml` | 从 XML 文件读取数据表 |

我将概述这些函数的工作原理，它们旨在将文本数据转换为 DataFrame。这些函数的可选参数可以分为几类：

# 索引
可以将一列或多列作为返回的 DataFrame 的索引，以及是否从文件、你提供的参数中获取列名，或者根本不获取。

#### 类型推断和数据转换
包括用户定义的值转换和自定义的缺失值标记列表。

#### 日期和时间解析
包括组合功能，可以将分布在多列中的日期和时间信息组合到结果中的单个列中。

#### 迭代
支持对非常大的文件进行分块迭代。

#### 不干净的数据问题
包括跳过行或页脚、注释，或其他小问题，例如带有千位分隔符的数字数据。

由于现实世界中的数据可能非常混乱，一些数据加载函数（特别是 `pandas.read_csv`）随着时间的推移积累了大量的可选参数。面对如此多的不同参数（`pandas.read_csv` 大约有 50 个）感到不知所措是很正常的。在线 pandas 文档中有许多关于每个参数如何工作的示例，因此如果你在读取特定文件时遇到困难，可能会有足够相似的示例来帮助你找到正确的参数。

其中一些函数执行*类型推断*，因为列数据类型不是数据格式的一部分。这意味着你不一定需要指定哪些列是数值型、整数型、布尔型或字符串型。其他数据格式，如 HDF5、ORC 和 Parquet，将数据类型信息嵌入在格式中。

处理日期和其他自定义类型可能需要额外的工作。

让我们从一个小型逗号分隔值（CSV）文本文件开始：

```
In [10]: !cat examples/ex1.csv
a,b,c,d,message
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
```

> **注意**
> 这里我使用了 Unix 的 `cat` shell 命令将文件的原始内容打印到屏幕上。如果你在 Windows 上，可以在 Windows 终端（或命令行）中使用 `type` 代替 `cat` 来达到相同的效果。

由于这是逗号分隔的，我们可以使用 `pandas.read_csv` 将其读入 DataFrame：

```
In [11]: df = pd.read_csv("examples/ex1.csv")

In [12]: df
Out[12]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

文件并不总是有标题行。考虑这个文件：

```
In [13]: !cat examples/ex2.csv
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
```

要读取这个文件，你有几个选择。你可以允许 pandas 分配默认列名，或者你可以自己指定名称：

```
In [14]: pd.read_csv("examples/ex2.csv", header=None)
Out[14]: 
   0   1   2   3      4
0  1   2   3   4  hello
1  5   6   7   8  world
2  9  10  11  12    foo

In [15]: pd.read_csv("examples/ex2.csv", names=["a", "b", "c", "d", "message"])
Out[15]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

假设你希望 `message` 列成为返回的 DataFrame 的索引。你可以使用 `index_col` 参数指定索引为第 4 列或名为 `"message"` 的列：

```
In [16]: names = ["a", "b", "c", "d", "message"]

In [17]: pd.read_csv("examples/ex2.csv", names=names, index_col="message")
Out[17]: 
         a   b   c   d
message               
hello    1   2   3   4
world    5   6   7   8
foo      9  10  11  12
```

如果你想从多列形成层次化索引（在第 8.1 节“层次化索引”中讨论），请传递列号或名称的列表：

```
In [18]: !cat examples/csv_mindex.csv
key1,key2,value1,value2
one,a,1,2
one,b,3,4
one,c,5,6
one,d,7,8
two,a,9,10
two,b,11,12
two,c,13,14
two,d,15,16

In [19]: parsed = pd.read_csv("examples/csv_mindex.csv",
   ....:                      index_col=["key1", "key2"])

In [20]: parsed
Out[20]: 
           value1  value2
key1 key2                
one  a          1       2
     b          3       4
     c          5       6
     d          7       8
two  a          9      10
     b         11      12
     c         13      14
     d         15      16
```

在某些情况下，表格可能没有固定的分隔符，而是使用空格或其他模式来分隔字段。考虑一个看起来像这样的文本文件：

```
In [21]: !cat examples/ex3.txt
A         B         C
aaa -0.264438 -1.026059 -0.619500
bbb  0.927272  0.302904 -0.032399
ccc -0.264273 -0.386314 -0.217601
ddd -0.871858 -0.348382  1.100491
```

虽然你可以手动进行一些处理，但这里的字段由可变数量的空格分隔。在这些情况下，你可以将正则表达式作为 `pandas.read_csv` 的分隔符传递。这可以用正则表达式 `\s+` 表示，因此我们有：

```
In [22]: result = pd.read_csv("examples/ex3.txt", sep="\s+")

In [23]: result
Out[23]: 
            A         B         C
aaa -0.264438 -1.026059 -0.619500
bbb  0.927272  0.302904 -0.032399
ccc -0.264273 -0.386314 -0.217601
ddd -0.871858 -0.348382  1.100491
```

因为列名比数据行数少一个，`pandas.read_csv` 在这种特殊情况下推断第一列应该是 DataFrame 的索引。

文件解析函数有许多额外的参数来帮助你处理出现的各种异常文件格式（部分列表见表 6-2）。例如，你可以使用 `skiprows` 跳过文件的第一、第三和第四行：

```
In [24]: !cat examples/ex4.csv
### hey!
a,b,c,d,message
### just wanted to make things more difficult for you
### who reads CSV files with computers, anyway?
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo

In [25]: pd.read_csv("examples/ex4.csv", skiprows=[0, 2, 3])
Out[25]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```



处理缺失值是文件读取过程中一个重要且通常较为复杂的环节。缺失数据通常要么不存在（空字符串），要么由某个*哨兵*（占位符）值标记。默认情况下，pandas 使用一组常见的哨兵值，例如 `NA` 和 `NULL`：

```
In [26]: !cat examples/ex5.csv
something,a,b,c,d,message
one,1,2,3,4,NA
two,5,6,,8,world
three,9,10,11,12,foo
In [27]: result = pd.read_csv("examples/ex5.csv")

In [28]: result
Out[28]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       two  5   6   NaN   8   world
2     three  9  10  11.0  12     foo
```

回想一下，pandas 将缺失值输出为 `NaN`，因此 `result` 中有两个空值或缺失值：

```
In [29]: pd.isna(result)
Out[29]: 
   something      a      b      c      d  message
0      False  False  False  False  False     True
1      False  False  False   True  False    False
2      False  False  False  False  False    False
```

`na_values` 选项接受一个字符串序列，将其添加到默认识别为缺失值的字符串列表中：

```
In [30]: result = pd.read_csv("examples/ex5.csv", na_values=["NULL"])

In [31]: result
Out[31]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       two  5   6   NaN   8   world
2     three  9  10  11.0  12     foo
```

`pandas.read_csv` 有一个包含许多默认 NA 值表示的列表，但这些默认值可以通过 `keep_default_na` 选项禁用：

```
In [32]: result2 = pd.read_csv("examples/ex6.csv", keep_default_na=False)

In [33]: result2
Out[33]: 
  something  a   b   c   d message
0       one  1   2   3   4      NA
1       two  5   6       8   world
2     three  9  10  11  12     foo

In [34]: result2.isna()
Out[34]: 
   something      a      b      c      d  message
0      False  False  False  False  False    False
1      False  False  False  False  False    False
2      False  False  False  False  False    False

In [35]: result3 = pd.read_csv("examples/ex5.csv", keep_default_na=False,
   ....:                       na_values=["NA"])

In [36]: result3
Out[36]: 
  something  a   b   c   d message
0       one  1   2   3   4     NaN
1       two  5   6       8   world
2     three  9  10  11  12     foo

In [37]: result3.isna()
Out[37]: 
   something      a      b      c      d  message
0      False  False  False  False  False     True
1      False  False  False  False  False    False
2      False  False  False  False  False    False
```

可以为字典中的每一列指定不同的 NA 哨兵值：

```
In [38]: sentinels = {"message": ["foo", "NA"], "something": ["two"]}

In [39]: pd.read_csv("examples/ex5.csv", na_values=sentinels,
   ....:             keep_default_na=False)
Out[39]: 
  something  a   b   c   d message
0       one  1   2   3   4     NaN
1       NaN  5   6       8   world
2     three  9  10  11  12     NaN
```

表 6-2 列出了 `pandas.read_csv` 中一些常用的选项。

表 6-2\. `pandas.read_csv` 函数的部分参数

| 参数 | 描述 |
| --- | --- |
| `path` | 字符串，表示文件系统位置、URL 或类文件对象。 |
| `sep` 或 `delimiter` | 用于分隔每行中字段的字符序列或正则表达式。 |
| `header` | 用作列名的行号；默认为 0（第一行），但如果无标题行则应为 `None`。 |
| `index_col` | 用作结果中行索引的列号或列名；可以是单个名称/数字，也可以是用于层次化索引的列表。 |
| `names` | 结果的列名列表。 |
| `skiprows` | 文件开头要忽略的行数，或要跳过的行号列表（从 0 开始）。 |
| `na_values` | 要替换为 NA 的值序列。除非传递 `keep_default_na=False`，否则它们会添加到默认列表中。 |
| `keep_default_na` | 是否使用默认的 NA 值列表（默认为 `True`）。 |
| `comment` | 用于从行尾分割注释的字符。 |
| `parse_dates` | 尝试将数据解析为 `datetime`；默认为 `False`。如果为 `True`，将尝试解析所有列。否则，可以指定要解析的列号或列名列表。如果列表元素是元组或列表，则会将多列组合在一起解析为日期（例如，如果日期/时间分布在两列中）。 |
| `keep_date_col` | 如果连接列以解析日期，是否保留连接的列；默认为 `False`。 |
| `converters` | 字典，包含列号或列名到函数的映射（例如，`{"foo": f}` 会将函数 `f` 应用于 `"foo"` 列中的所有值）。 |
| `dayfirst` | 解析可能有歧义的日期时，将其视为国际格式（例如，7/6/2012 -> 2012 年 6 月 7 日）；默认为 `False`。 |
| `date_parser` | 用于解析日期的函数。 |
| `nrows` | 从文件开头读取的行数（不包括标题行）。 |
| `iterator` | 返回一个 `TextFileReader` 对象，用于分段读取文件。此对象也可与 `with` 语句一起使用。 |
| `chunksize` | 用于迭代的文件块大小。 |
| `skip_footer` | 文件末尾要忽略的行数。 |
| `verbose` | 打印各种解析信息，如文件转换每个阶段所花费的时间和内存使用信息。 |
| `encoding` | 文本编码（例如，UTF-8 编码文本使用 `"utf-8"`）。如果为 `None`，则默认为 `"utf-8"`。 |
| `squeeze` | 如果解析的数据只包含一列，则返回一个 Series。 |
| `thousands` | 千位分隔符（例如，`","` 或 `"."`）；默认为 `None`。 |
| `decimal` | 数字中的小数点分隔符（例如，`"."` 或 `","`）；默认为 `"."`。 |
| `engine` | 要使用的 CSV 解析和转换引擎；可以是 `"c"`、`"python"` 或 `"pyarrow"` 之一。默认是 `"c"`，但较新的 `"pyarrow"` 引擎可以更快地解析某些文件。`"python"` 引擎较慢，但支持其他引擎不支持的一些功能。 |

### 分块读取文本文件

在处理非常大的文件或确定正确处理大文件的参数集时，您可能只想读取文件的一小部分或遍历文件的较小块。

在查看大文件之前，我们让 pandas 的显示设置更紧凑：

```
In [40]: pd.options.display.max_rows = 10
```

现在我们有：

```
In [41]: result = pd.read_csv("examples/ex6.csv")

In [42]: result
Out[42]: 
           one       two     three      four key
0     0.467976 -0.038649 -0.295344 -1.824726   L
1    -0.358893  1.404453  0.704965 -0.200638   B
2    -0.501840  0.659254 -0.421691 -0.057688   G
3     0.204886  1.074134  1.388361 -0.982404   R
4     0.354628 -0.133116  0.283763 -0.837063   Q
...        ...       ...       ...       ...  ..
9995  2.311896 -0.417070 -1.409599 -0.515821   L
9996 -0.479893 -0.650419  0.745152 -0.646038   E
9997  0.523331  0.787112  0.486066  1.093156   K
9998 -0.362559  0.598894 -1.843201  0.887292   G
9999 -0.096376 -1.012999 -0.657431 -0.573315   0
[10000 rows x 5 columns]
```

省略号 `...` 表示 DataFrame 中间的行已被省略。

如果您只想读取少量行（避免读取整个文件），请使用 `nrows` 指定：

```
In [43]: pd.read_csv("examples/ex6.csv", nrows=5)
Out[43]: 
        one       two     three      four key
0  0.467976 -0.038649 -0.295344 -1.824726   L
1 -0.358893  1.404453  0.704965 -0.200638   B
2 -0.501840  0.659254 -0.421691 -0.057688   G
3  0.204886  1.074134  1.388361 -0.982404   R
4  0.354628 -0.133116  0.283763 -0.837063   Q
```

要分块读取文件，请将 `chunksize` 指定为行数：

```
In [44]: chunker = pd.read_csv("examples/ex6.csv", chunksize=1000)

In [45]: type(chunker)
Out[45]: pandas.io.parsers.readers.TextFileReader
```



`pandas.read_csv` 返回的 `TextFileReader` 对象允许你根据 `chunksize` 参数迭代文件的各个部分。例如，我们可以迭代 `ex6.csv` 文件，聚合 `"key"` 列的值计数，如下所示：

```python
chunker = pd.read_csv("examples/ex6.csv", chunksize=1000)

tot = pd.Series([], dtype='int64')
for piece in chunker:
    tot = tot.add(piece["key"].value_counts(), fill_value=0)

tot = tot.sort_values(ascending=False)
```

然后我们得到：

```
In [47]: tot[:10]
Out[47]: 
E    368.0
X    364.0
L    346.0
O    343.0
Q    340.0
M    338.0
J    337.0
F    335.0
K    334.0
H    330.0
dtype: float64
```

`TextFileReader` 还配备了一个 `get_chunk` 方法，使你能够读取任意大小的数据块。

### 将数据写入文本格式

数据也可以导出为分隔符格式。让我们考虑之前读取的一个 CSV 文件：

```
In [48]: data = pd.read_csv("examples/ex5.csv")

In [49]: data
Out[49]: 
  something  a   b     c   d message
0       one  1   2   3.0   4     NaN
1       two  5   6   NaN   8   world
2     three  9  10  11.0  12     foo
```

使用 `DataFrame` 的 `to_csv` 方法，我们可以将数据写入逗号分隔的文件：

```
In [50]: data.to_csv("examples/out.csv")

In [51]: !cat examples/out.csv
,something,a,b,c,d,message
0,one,1,2,3.0,4,
1,two,5,6,,8,world
2,three,9,10,11.0,12,foo
```

当然，也可以使用其他分隔符（写入 `sys.stdout`，这样文本结果会打印到控制台而不是文件）：

```
In [52]: import sys

In [53]: data.to_csv(sys.stdout, sep="|")
|something|a|b|c|d|message
0|one|1|2|3.0|4|
1|two|5|6||8|world
2|three|9|10|11.0|12|foo
```

缺失值在输出中显示为空字符串。你可能希望用其他标记值来表示它们：

```
In [54]: data.to_csv(sys.stdout, na_rep="NULL")
,something,a,b,c,d,message
0,one,1,2,3.0,4,NULL
1,two,5,6,NULL,8,world
2,three,9,10,11.0,12,foo
```

如果没有指定其他选项，行和列标签都会被写入。这两者都可以禁用：

```
In [55]: data.to_csv(sys.stdout, index=False, header=False)
one,1,2,3.0,4,
two,5,6,,8,world
three,9,10,11.0,12,foo
```

你也可以只写入列的子集，并按你选择的顺序：

```
In [56]: data.to_csv(sys.stdout, index=False, columns=["a", "b", "c"])
a,b,c
1,2,3.0
5,6,
9,10,11.0
```

### 处理其他分隔符格式

可以使用 `pandas.read_csv` 等函数从磁盘加载大多数形式的表格数据。然而，在某些情况下，可能需要一些手动处理。收到一个包含一行或多行格式错误的文件，导致 `pandas.read_csv` 出错的情况并不少见。为了说明基本工具，考虑一个小的 CSV 文件：

```
In [57]: !cat examples/ex7.csv
"a","b","c"
"1","2","3"
"1","2","3"
```

对于任何使用单字符分隔符的文件，你可以使用 Python 内置的 `csv` 模块。要使用它，将任何打开的文件或类文件对象传递给 `csv.reader`：

```
In [58]: import csv

In [59]: f = open("examples/ex7.csv")

In [60]: reader = csv.reader(f)
```

像文件一样迭代 reader 会生成值列表，并移除任何引号字符：

```
In [61]: for line in reader:
   ....:     print(line)
['a', 'b', 'c']
['1', '2', '3']
['1', '2', '3']

In [62]: f.close()
```

接下来，你需要进行必要的数据整理，将数据转换成你需要的形式。让我们一步一步来。首先，我们将文件读入行列表：

```
In [63]: with open("examples/ex7.csv") as f:
   ....:     lines = list(csv.reader(f))
```

然后我们将行拆分为标题行和数据行：

```
In [64]: header, values = lines[0], lines[1:]
```

然后我们可以使用字典推导式和表达式 `zip(*values)`（注意这在处理大文件时会占用大量内存）创建一个数据列字典，该表达式将行转置为列：

```
In [65]: data_dict = {h: v for h, v in zip(header, zip(*values))}

In [66]: data_dict
Out[66]: {'a': ('1', '1'), 'b': ('2', '2'), 'c': ('3', '3')}
```

CSV 文件有许多不同的格式。要定义具有不同分隔符、字符串引号约定或行终止符的新格式，我们可以定义一个 `csv.Dialect` 的简单子类：

```python
class my_dialect(csv.Dialect):
    lineterminator = "\n"
    delimiter = ";"
    quotechar = '"'
    quoting = csv.QUOTE_MINIMAL
```

```python
reader = csv.reader(f, dialect=my_dialect)
```

我们也可以将单个 CSV 方言参数作为关键字传递给 `csv.reader`，而无需定义子类：

```python
reader = csv.reader(f, delimiter="|")
```

可能的选项（`csv.Dialect` 的属性）及其作用可以在 表 6-3 中找到。

#### 表 6-3. CSV `dialect` 选项

| 参数 | 描述 |
| --- | --- |
| `delimiter` | 用于分隔字段的单字符字符串；默认为 `","`。 |
| `lineterminator` | 用于写入的行终止符；默认为 `"\r\n"`。读取器会忽略此设置并识别跨平台的行终止符。 |
| `quotechar` | 用于包含特殊字符（如分隔符）的字段的引号字符；默认为 `'"'`。 |
| `quoting` | 引号约定。选项包括 `csv.QUOTE_ALL`（引用所有字段）、`csv.QUOTE_MINIMAL`（仅引用包含特殊字符（如分隔符）的字段）、`csv.QUOTE_NONNUMERIC` 和 `csv.QUOTE_NONE`（不引用）。完整详情请参阅 Python 文档。默认为 `QUOTE_MINIMAL`。 |
| `skipinitialspace` | 忽略每个分隔符后的空白；默认为 `False`。 |
| `doublequote` | 如何处理字段内的引号字符；如果为 `True`，则重复该字符（完整详情和行为请参阅在线文档）。 |
| `escapechar` | 如果 `quoting` 设置为 `csv.QUOTE_NONE`，则用于转义分隔符的字符串；默认禁用。 |

> **注意**
> 对于具有更复杂或固定多字符分隔符的文件，你将无法使用 `csv` 模块。在这些情况下，你必须使用字符串的 `split` 方法或正则表达式方法 `re.split` 进行行拆分和其他清理工作。值得庆幸的是，`pandas.read_csv` 几乎能够处理你需要的任何情况，只要你传递必要的选项，因此你很少需要手动解析文件。

要*手动*写入分隔符文件，你可以使用 `csv.writer`。它接受一个打开的、可写的文件对象，以及与 `csv.reader` 相同的方言和格式选项：

```python
with open("mydata.csv", "w") as f:
    writer = csv.writer(f, dialect=my_dialect)
    writer.writerow(("one", "two", "three"))
    writer.writerow(("1", "2", "3"))
    writer.writerow(("4", "5", "6"))
    writer.writerow(("7", "8", "9"))
```

#### JSON 数据

JSON（JavaScript Object Notation 的缩写）已成为通过 HTTP 请求在 Web 浏览器和其他应用程序之间发送数据的标准格式之一。它是一种比 CSV 等表格文本形式更自由的数据格式。这里有一个例子：

```python
obj = """
{"name": "Wes",
 "cities_lived": ["Akron", "Nashville", "New York", "San Francisco"],
 "pet": null,
 "siblings": [{"name": "Scott", "age": 34, "hobbies": ["guitars", "soccer"]},
              {"name": "Katie", "age": 42, "hobbies": ["diving", "art"]}]
}
"""
```

JSON 几乎是有效的 Python 代码，除了其空值 `null` 和一些其他细微差别（例如不允许列表末尾有尾随逗号）。基本类型是对象（字典）、数组（列表）、字符串、数字、布尔值和空值。对象中的所有键都必须是字符串。有几个 Python 库用于读写 JSON 数据。我将在这里使用 `json`，因为它内置于 Python 标准库中。要将 JSON 字符串转换为 Python 形式，请使用 `json.loads`：



### JSON 与 XML 数据处理

#### JSON 数据转换

`json.loads` 将 JSON 字符串转换为 Python 对象：

```python
In [68]: import json

In [69]: result = json.loads(obj)

In [70]: result
Out[70]: 
{'name': 'Wes',
 'cities_lived': ['Akron', 'Nashville', 'New York', 'San Francisco'],
 'pet': None,
 'siblings': [{'name': 'Scott',
   'age': 34,
   'hobbies': ['guitars', 'soccer']},
  {'name': 'Katie', 'age': 42, 'hobbies': ['diving', 'art']}]}
```

另一方面，`json.dumps` 将 Python 对象转换回 JSON：

```python
In [71]: asjson = json.dumps(result)

In [72]: asjson
Out[72]: '{"name": "Wes", "cities_lived": ["Akron", "Nashville", "New York", "San
 Francisco"], "pet": null, "siblings": [{"name": "Scott", "age": 34, "hobbies": [
"guitars", "soccer"]}, {"name": "Katie", "age": 42, "hobbies": ["diving", "art"]}
]}'
```

如何将 JSON 对象或对象列表转换为 DataFrame 或其他用于分析的数据结构，这取决于你。方便的是，你可以将字典列表（之前是 JSON 对象）传递给 DataFrame 构造函数，并选择数据字段的子集：

```python
In [73]: siblings = pd.DataFrame(result["siblings"], columns=["name", "age"])

In [74]: siblings
Out[74]: 
    name  age
0  Scott   34
1  Katie   42
```

`pandas.read_json` 可以自动将特定排列的 JSON 数据集转换为 Series 或 DataFrame。例如：

```python
In [75]: !cat examples/example.json
[{"a": 1, "b": 2, "c": 3},
 {"a": 4, "b": 5, "c": 6},
 {"a": 7, "b": 8, "c": 9}]
```

`pandas.read_json` 的默认选项假定 JSON 数组中的每个对象是表中的一行：

```python
In [76]: data = pd.read_json("examples/example.json")

In [77]: data
Out[77]: 
   a  b  c
0  1  2  3
1  4  5  6
2  7  8  9
```

关于读取和操作 JSON 数据（包括嵌套记录）的扩展示例，请参阅第 13 章中的美国农业部食品数据库示例。

如果你需要将数据从 pandas 导出为 JSON，一种方法是使用 Series 和 DataFrame 上的 `to_json` 方法：

```python
In [78]: data.to_json(sys.stdout)
{"a":{"0":1,"1":4,"2":7},"b":{"0":2,"1":5,"2":8},"c":{"0":3,"1":6,"2":9}}
In [79]: data.to_json(sys.stdout, orient="records")
[{"a":1,"b":2,"c":3},{"a":4,"b":5,"c":6},{"a":7,"b":8,"c":9}]
```

### XML 与 HTML：网页抓取

Python 有许多用于读写普遍存在的 HTML 和 XML 格式数据的库。例如 `lxml`、`Beautiful Soup` 和 `html5lib`。虽然 `lxml` 通常相对快得多，但其他库能更好地处理格式错误的 HTML 或 XML 文件。

pandas 有一个内置函数 `pandas.read_html`，它使用所有这些库自动从 HTML 文件中解析表格为 DataFrame 对象。为了展示其工作原理，我从美国 FDIC 下载了一个 HTML 文件（用于 pandas 文档），显示了银行倒闭情况。^(1) 首先，你必须安装 `read_html` 使用的一些额外库：

```
conda install lxml beautifulsoup4 html5lib
```

如果你不使用 conda，`pip install lxml` 也应该可以。

`pandas.read_html` 函数有许多选项，但默认情况下它搜索并尝试解析 `<table>` 标签内包含的所有表格数据。结果是一个 DataFrame 对象的列表：

```python
In [80]: tables = pd.read_html("examples/fdic_failed_bank_list.xhtml")

In [81]: len(tables)
Out[81]: 1

In [82]: failures = tables[0]

In [83]: failures.head()
Out[83]: 
                      Bank Name             City  ST   CERT  \
0                   Allied Bank         Mulberry  AR     91   
1  The Woodbury Banking Company         Woodbury  GA  11297   
2        First CornerStone Bank  King of Prussia  PA  35312   
3            Trust Company Bank          Memphis  TN   9956   
4    North Milwaukee State Bank        Milwaukee  WI  20364   
                 Acquiring Institution        Closing Date       Updated Date  
0                         Today's Bank  September 23, 2016  November 17, 2016  
1                          United Bank     August 19, 2016  November 17, 2016  
2  First-Citizens Bank & Trust Company         May 6, 2016  September 6, 2016  
3           The Bank of Fayette County      April 29, 2016  September 6, 2016  
4  First-Citizens Bank & Trust Company      March 11, 2016      June 16, 2016 
```

因为 `failures` 有很多列，pandas 插入了换行符 `\`。

正如你将在后面的章节中学到的，从这里我们可以继续进行一些数据清理和分析，比如计算每年的银行倒闭数量：

```python
In [84]: close_timestamps = pd.to_datetime(failures["Closing Date"])

In [85]: close_timestamps.dt.year.value_counts()
Out[85]: 
2010    157
2009    140
2011     92
2012     51
2008     25
       ... 
2004      4
2001      4
2007      3
2003      3
2000      2
Name: Closing Date, Length: 15, dtype: int64
```

#### 使用 `lxml.objectify` 解析 XML

XML 是另一种常见的结构化数据格式，支持带有元数据的层次化、嵌套数据。你正在阅读的这本书实际上就是从一系列大型 XML 文档创建的。

早些时候，我展示了 `pandas.read_html` 函数，它在底层使用 `lxml` 或 `Beautiful Soup` 从 HTML 解析数据。XML 和 HTML 结构相似，但 XML 更通用。这里，我将展示一个如何使用 `lxml` 从更通用的 XML 格式解析数据的示例。

多年来，纽约大都会运输署（MTA）以 XML 格式发布了许多关于其公交和火车服务的数据系列。这里我们将查看性能数据，这些数据包含在一组 XML 文件中。每条火车或公交服务都有一个不同的文件（例如 Metro-North Railroad 的 *Performance_MNR.xml*），其中包含作为一系列 XML 记录的月度数据，如下所示：

```xml
<INDICATOR>
  <INDICATOR_SEQ>373889</INDICATOR_SEQ>
  <PARENT_SEQ></PARENT_SEQ>
  <AGENCY_NAME>Metro-North Railroad</AGENCY_NAME>
  <INDICATOR_NAME>Escalator Availability</INDICATOR_NAME>
  <DESCRIPTION>Percent of the time that escalators are operational
  systemwide. The availability rate is based on physical observations performed
  the morning of regular business days only. This is a new indicator the agency
  began reporting in 2009.</DESCRIPTION>
  <PERIOD_YEAR>2011</PERIOD_YEAR>
  <PERIOD_MONTH>12</PERIOD_MONTH>
  <CATEGORY>Service Indicators</CATEGORY>
  <FREQUENCY>M</FREQUENCY>
  <DESIRED_CHANGE>U</DESIRED_CHANGE>
  <INDICATOR_UNIT>%</INDICATOR_UNIT>
  <DECIMAL_PLACES>1</DECIMAL_PLACES>
  <YTD_TARGET>97.00</YTD_TARGET>
  <YTD_ACTUAL></YTD_ACTUAL>
  <MONTHLY_TARGET>97.00</MONTHLY_TARGET>
  <MONTHLY_ACTUAL></MONTHLY_ACTUAL>
</INDICATOR>
```

使用 `lxml.objectify`，我们解析文件并通过 `getroot` 获取 XML 文件根节点的引用：

```python
In [86]: from lxml import objectify

In [87]: path = "datasets/mta_perf/Performance_MNR.xml"

In [88]: with open(path) as f:
   ....:     parsed = objectify.parse(f)

In [89]: root = parsed.getroot()
```

`root.INDICATOR` 返回一个生成器，生成每个 `<INDICATOR>` XML 元素。对于每条记录，我们可以通过运行以下代码，将标签名（如 `YTD_ACTUAL`）到数据值（不包括几个标签）的字典填充起来：

```python
data = []

skip_fields = ["PARENT_SEQ", "INDICATOR_SEQ",
               "DESIRED_CHANGE", "DECIMAL_PLACES"]

for elt in root.INDICATOR:
    el_data = {}
    for child in elt.getchildren():
        if child.tag in skip_fields:
            continue
        el_data[child.tag] = child.pyval
    data.append(el_data)
```

最后，将这个字典列表转换为 DataFrame：



```
In [91]: perf = pd.DataFrame(data)

In [92]: perf.head()
Out[92]: 
            AGENCY_NAME                        INDICATOR_NAME  \
0  Metro-North Railroad  On-Time Performance (West of Hudson)   
1  Metro-North Railroad  On-Time Performance (West of Hudson)   
2  Metro-North Railroad  On-Time Performance (West of Hudson)   
3  Metro-North Railroad  On-Time Performance (West of Hudson)   
4  Metro-North Railroad  On-Time Performance (West of Hudson)   
                                                                  DESCRIPTION  \
0  Percent of commuter trains that arrive at their destinations within 5 m...   
1  Percent of commuter trains that arrive at their destinations within 5 m...   
2  Percent of commuter trains that arrive at their destinations within 5 m...   
3  Percent of commuter trains that arrive at their destinations within 5 m...   
4  Percent of commuter trains that arrive at their destinations within 5 m...   
   PERIOD_YEAR  PERIOD_MONTH            CATEGORY FREQUENCY INDICATOR_UNIT  \
0         2008             1  Service Indicators         M              %   
1         2008             2  Service Indicators         M              %   
2         2008             3  Service Indicators         M              %   
3         2008             4  Service Indicators         M              %   
4         2008             5  Service Indicators         M              %   
  YTD_TARGET YTD_ACTUAL MONTHLY_TARGET MONTHLY_ACTUAL  
0       95.0       96.9           95.0           96.9  
1       95.0       96.0           95.0           95.0  
2       95.0       96.3           95.0           96.9  
3       95.0       96.8           95.0           98.3  
4       95.0       96.6           95.0           95.8 
```

`pandas`的`pandas.read_xml`函数将此过程转换为单行表达式：

```
In [93]: perf2 = pd.read_xml(path)

In [94]: perf2.head()
Out[94]: 
   INDICATOR_SEQ  PARENT_SEQ           AGENCY_NAME  \
0          28445         NaN  Metro-North Railroad   
1          28445         NaN  Metro-North Railroad   
2          28445         NaN  Metro-North Railroad   
3          28445         NaN  Metro-North Railroad   
4          28445         NaN  Metro-North Railroad   
                         INDICATOR_NAME  \
0  On-Time Performance (West of Hudson)   
1  On-Time Performance (West of Hudson)   
2  On-Time Performance (West of Hudson)   
3  On-Time Performance (West of Hudson)   
4  On-Time Performance (West of Hudson)   
                                                                  DESCRIPTION  \
0  Percent of commuter trains that arrive at their destinations within 5 m...   
1  Percent of commuter trains that arrive at their destinations within 5 m...   
2  Percent of commuter trains that arrive at their destinations within 5 m...   
3  Percent of commuter trains that arrive at their destinations within 5 m...   
4  Percent of commuter trains that arrive at their destinations within 5 m...   
   PERIOD_YEAR  PERIOD_MONTH            CATEGORY FREQUENCY DESIRED_CHANGE  \
0         2008             1  Service Indicators         M              U   
1         2008             2  Service Indicators         M              U   
2         2008             3  Service Indicators         M              U   
3         2008             4  Service Indicators         M              U   
4         2008             5  Service Indicators         M              U   
  INDICATOR_UNIT  DECIMAL_PLACES YTD_TARGET YTD_ACTUAL MONTHLY_TARGET  \
0              %               1      95.00      96.90          95.00   
1              %               1      95.00      96.00          95.00   
2              %               1      95.00      96.30          95.00   
3              %               1      95.00      96.80          95.00   
4              %               1      95.00      96.60          95.00   
  MONTHLY_ACTUAL  
0          96.90  
1          95.00  
2          96.90  
3          98.30  
4          95.80 
```

对于更复杂的 XML 文档，请参考`pandas.read_xml`的文档字符串，其中描述了如何进行选择和过滤以提取特定的感兴趣表格。

## 6.2 二进制数据格式

存储（或*序列化*）数据为二进制格式的一种简单方法是使用 Python 内置的`pickle`模块。`pandas`对象都有一个`to_pickle`方法，可以将数据以 pickle 格式写入磁盘：

```
In [95]: frame = pd.read_csv("examples/ex1.csv")

In [96]: frame
Out[96]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo

In [97]: frame.to_pickle("examples/frame_pickle")
```

Pickle 文件通常只能在 Python 中读取。你可以使用内置的`pickle`直接读取存储在文件中的任何“pickled”对象，或者更方便地使用`pandas.read_pickle`：

```
In [98]: pd.read_pickle("examples/frame_pickle")
Out[98]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

> **注意**
>
> `pickle`仅推荐作为短期存储格式。问题在于很难保证格式随时间保持稳定；今天 pickled 的对象可能无法在库的后续版本中 unpickle。`pandas`已尽力保持向后兼容性，但在未来的某个时刻可能有必要“破坏”pickle 格式。

`pandas`内置支持其他几种开源二进制数据格式，例如 HDF5、ORC 和 Apache Parquet。例如，如果你安装了`pyarrow`包（`conda install pyarrow`），那么你可以使用`pandas.read_parquet`读取 Parquet 文件：

```
In [100]: fec = pd.read_parquet('datasets/fec/fec.parquet')
```

我将在"使用 HDF5 格式"中给出一些 HDF5 示例。我鼓励你探索不同的文件格式，看看它们的速度以及它们如何为你的分析工作。

### 读取 Microsoft Excel 文件

`pandas`还支持使用`pandas.ExcelFile`类或`pandas.read_excel`函数读取存储在 Excel 2003（及更高版本）文件中的表格数据。在内部，这些工具使用附加包`xlrd`和`openpyxl`分别读取旧式 XLS 和较新的 XLSX 文件。这些必须使用 pip 或 conda 单独从`pandas`安装：

```
conda install openpyxl xlrd
```

要使用`pandas.ExcelFile`，通过传递`xls`或`xlsx`文件的路径来创建实例：

```
In [101]: xlsx = pd.ExcelFile("examples/ex1.xlsx")
```

此对象可以向你显示文件中可用工作表名称的列表：

```
In [102]: xlsx.sheet_names
Out[102]: ['Sheet1']
```

然后可以使用`parse`将工作表中存储的数据读入 DataFrame：

```
In [103]: xlsx.parse(sheet_name="Sheet1")
Out[103]: 
   Unnamed: 0  a   b   c   d message
0           0  1   2   3   4   hello
1           1  5   6   7   8   world
2           2  9  10  11  12     foo
```

此 Excel 表有一个索引列，因此我们可以使用`index_col`参数来指定：

```
In [104]: xlsx.parse(sheet_name="Sheet1", index_col=0)
Out[104]: 
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

如果你正在读取文件中的多个工作表，那么创建`pandas.ExcelFile`会更快，但你也可以简单地将文件名传递给`pandas.read_excel`：

```
In [105]: frame = pd.read_excel("examples/ex1.xlsx", sheet_name="Sheet1")

In [106]: frame
Out[106]: 
   Unnamed: 0  a   b   c   d message
0           0  1   2   3   4   hello
1           1  5   6   7   8   world
2           2  9  10  11  12     foo
```

要将`pandas`数据写入 Excel 格式，你必须首先创建一个`ExcelWriter`，然后使用`pandas`对象的`to_excel`方法将数据写入其中：

```
In [107]: writer = pd.ExcelWriter("examples/ex2.xlsx")

In [108]: frame.to_excel(writer, "Sheet1")

In [109]: writer.save()
```

你也可以将文件路径传递给`to_excel`并避免使用`ExcelWriter`：

```
In [110]: frame.to_excel("examples/ex2.xlsx")
```



### 使用 HDF5 格式

HDF5 是一种备受推崇的文件格式，旨在存储大量科学数组数据。它以 C 库的形式提供，并且拥有多种其他语言的接口，包括 Java、Julia、MATLAB 和 Python。HDF5 中的“HDF”代表*分层数据格式*。每个 HDF5 文件可以存储多个数据集和相关的元数据。与更简单的格式相比，HDF5 支持多种压缩模式的实时压缩，使得具有重复模式的数据能够更高效地存储。对于处理无法完全加载到内存中的数据集，HDF5 是一个不错的选择，因为你可以高效地读写大型数组中的小部分数据。

要开始使用 HDF5 和 pandas，你必须首先通过 conda 安装 `tables` 包来安装 PyTables：

```
conda install pytables
```

##### 注意

请注意，PyTables 包在 PyPI 中被称为“tables”，因此如果你使用 pip 安装，则需要运行 `pip install tables`。

虽然可以直接使用 PyTables 或 h5py 库访问 HDF5 文件，但 pandas 提供了一个高级接口，简化了存储 Series 和 DataFrame 对象的过程。`HDFStore` 类的工作方式类似于字典，并处理底层细节：

```
In [113]: frame = pd.DataFrame({"a": np.random.standard_normal(100)})

In [114]: store = pd.HDFStore("examples/mydata.h5")

In [115]: store["obj1"] = frame

In [116]: store["obj1_col"] = frame["a"]

In [117]: store
Out[117]: 
<class 'pandas.io.pytables.HDFStore'>
File path: examples/mydata.h5
```

然后可以使用相同的类字典 API 检索 HDF5 文件中包含的对象：

```
In [118]: store["obj1"]
Out[118]: 
           a
0  -0.204708
1   0.478943
2  -0.519439
3  -0.555730
4   1.965781
..       ...
95  0.795253
96  0.118110
97 -0.748532
98  0.584970
99  0.152677
[100 rows x 1 columns]
```

`HDFStore` 支持两种存储模式：`"fixed"` 和 `"table"`（默认为 `"fixed"`）。后者通常较慢，但它支持使用特殊语法进行查询操作：

```
In [119]: store.put("obj2", frame, format="table")

In [120]: store.select("obj2", where=["index >= 10 and index <= 15"])
Out[120]: 
           a
10  1.007189
11 -1.296221
12  0.274992
13  0.228913
14  1.352917
15  0.886429

In [121]: store.close()
```

`put` 是 `store["obj2"] = frame` 方法的显式版本，但它允许我们设置其他选项，例如存储格式。

`pandas.read_hdf` 函数为你提供了使用这些工具的快捷方式：

```
In [122]: frame.to_hdf("examples/mydata.h5", "obj3", format="table")

In [123]: pd.read_hdf("examples/mydata.h5", "obj3", where=["index < 5"])
Out[123]: 
          a
0 -0.204708
1  0.478943
2 -0.519439
3 -0.555730
4  1.965781
```

如果需要，你可以删除创建的 HDF5 文件，如下所示：

```
In [124]: import os

In [125]: os.remove("examples/mydata.h5")
```

##### 注意

如果你正在处理存储在远程服务器（如 Amazon S3 或 HDFS）上的数据，使用为分布式存储设计的其他二进制格式（如 [Apache Parquet](http://parquet.apache.org)）可能更合适。

如果你在本地处理大量数据，我建议你探索 PyTables 和 h5py，看看它们如何满足你的需求。由于许多数据分析问题是 I/O 密集型的（而非 CPU 密集型），使用像 HDF5 这样的工具可以极大地加速你的应用程序。

##### 警告

HDF5 *不是*数据库。它最适合一次写入、多次读取的数据集。虽然可以随时向文件添加数据，但如果多个写入者同时这样做，文件可能会损坏。

## 6.3 与 Web API 交互

许多网站提供公共 API，通过 JSON 或其他格式提供数据馈送。有多种方法可以从 Python 访问这些 API；我推荐的一种方法是使用 [`requests` 包](http://docs.python-requests.org)，它可以通过 pip 或 conda 安装：

```
conda install requests
```

要查找 GitHub 上 pandas 的最近 30 个问题，我们可以使用附加的 `requests` 库发出 `GET` HTTP 请求：

```
In [126]: import requests

In [127]: url = "https://api.github.com/repos/pandas-dev/pandas/issues"

In [128]: resp = requests.get(url)

In [129]: resp.raise_for_status()

In [130]: resp
Out[130]: <Response [200]>
```

在使用 `requests.get` 后，始终调用 `raise_for_status` 以检查 HTTP 错误是一个好习惯。

响应对象的 `json` 方法将返回一个 Python 对象，其中包含解析后的 JSON 数据，格式为字典或列表（取决于返回的 JSON 内容）：

```
In [131]: data = resp.json()

In [132]: data[0]["title"]
Out[132]: 'REF: make copy keyword non-stateful'
```

由于检索到的结果基于实时数据，你运行此代码时看到的内容几乎肯定会有所不同。

`data` 中的每个元素都是一个字典，包含 GitHub 问题页面上找到的所有数据（评论除外）。我们可以将 `data` 直接传递给 `pandas.DataFrame` 并提取感兴趣的字段：

```
In [133]: issues = pd.DataFrame(data, columns=["number", "title",
   .....:                                      "labels", "state"])

In [134]: issues
Out[134]: 
    number  \
0    48062   
1    48061   
2    48060   
3    48059   
4    48058   
..     ...   
25   48032   
26   48030   
27   48028   
28   48027   
29   48026   
                                                                         title  \
0                                          REF: make copy keyword non-stateful   
1                                                        STYLE: upgrade flake8   
2   DOC: "Creating a Python environment" in "Creating a development environ...   
3                                        REGR: Avoid overflow with groupby sum   
4   REGR: fix reset_index (Index.insert) regression with custom Index subcl...   
..                                                                         ...   
25                   BUG: Union of multi index with EA types can lose EA dtype   
26                                                     ENH: Add rolling.prod()   
27                                       CLN: Refactor groupby's _make_wrapper   
28                                          ENH: Support masks in groupby prod   
29                                             DEP: Add pip to environment.yml   
                                                                        labels  \
0                                                                           []   
1   [{'id': 106935113, 'node_id': 'MDU6TGFiZWwxMDY5MzUxMTM=', 'url': 'https...   
2   [{'id': 134699, 'node_id': 'MDU6TGFiZWwxMzQ2OTk=', 'url': 'https://api....   
3   [{'id': 233160, 'node_id': 'MDU6TGFiZWwyMzMxNjA=', 'url': 'https://api....   
4   [{'id': 32815646, 'node_id': 'MDU6TGFiZWwzMjgxNTY0Ng==', 'url': 'https:...   
..                                                                         ...   
25  [{'id': 76811, 'node_id': 'MDU6TGFiZWw3NjgxMQ==', 'url': 'https://api.g...   
26  [{'id': 76812, 'node_id': 'MDU6TGFiZWw3NjgxMg==', 'url': 'https://api.g...   
27  [{'id': 233160, 'node_id': 'MDU6TGFiZWwyMzMxNjA=', 'url': 'https://api....   
28  [{'id': 233160, 'node_id': 'MDU6TGFiZWwyMzMxNjA=', 'url': 'https://api....   
29  [{'id': 76811, 'node_id': 'MDU6TGFiZWw3NjgxMQ==', 'url': 'https://api.g...   
   state  
0   open  
1   open  
2   open  
3   open  
4   open  
..   ...  
25  open  
26  open  
27  open  
28  open  
29  open  
[30 rows x 4 columns]
```

通过一些努力，你可以为常见的 Web API 创建一些更高级的接口，这些接口返回 DataFrame 对象，以便于更方便的分析。

## 6.4 与数据库交互



在商业环境中，许多数据可能并非存储在文本或 Excel 文件中。基于 SQL 的关系型数据库（如 SQL Server、PostgreSQL 和 MySQL）被广泛使用，同时许多替代数据库也日益流行。数据库的选择通常取决于应用程序对性能、数据完整性和可扩展性的需求。

pandas 提供了一些函数，可以简化将 SQL 查询结果加载到 DataFrame 的过程。例如，我将使用 Python 内置的`sqlite3`驱动创建一个 SQLite3 数据库：

```
In [135]: import sqlite3

In [136]: query = """
   .....: CREATE TABLE test
   .....: (a VARCHAR(20), b VARCHAR(20),
   .....:  c REAL,        d INTEGER
   .....: );"""

In [137]: con = sqlite3.connect("mydata.sqlite")

In [138]: con.execute(query)
Out[138]: <sqlite3.Cursor at 0x7fdfd73b69c0>

In [139]: con.commit()
```

然后，插入几行数据：

```
In [140]: data = [("Atlanta", "Georgia", 1.25, 6),
   .....:         ("Tallahassee", "Florida", 2.6, 3),
   .....:         ("Sacramento", "California", 1.7, 5)]

In [141]: stmt = "INSERT INTO test VALUES(?, ?, ?, ?)"

In [142]: con.executemany(stmt, data)
Out[142]: <sqlite3.Cursor at 0x7fdfd73a00c0>

In [143]: con.commit()
```

大多数 Python SQL 驱动在从表中选择数据时返回一个元组列表：

```
In [144]: cursor = con.execute("SELECT * FROM test")

In [145]: rows = cursor.fetchall()

In [146]: rows
Out[146]: 
[('Atlanta', 'Georgia', 1.25, 6),
 ('Tallahassee', 'Florida', 2.6, 3),
 ('Sacramento', 'California', 1.7, 5)]
```

你可以将元组列表传递给 DataFrame 构造函数，但还需要列名，这些列名包含在游标的`description`属性中。请注意，对于 SQLite3，游标`description`只提供列名（其他字段是 Python 数据库 API 规范的一部分，为`None`），但对于某些其他数据库驱动，会提供更多的列信息：

```
In [147]: cursor.description
Out[147]: 
(('a', None, None, None, None, None, None),
 ('b', None, None, None, None, None, None),
 ('c', None, None, None, None, None, None),
 ('d', None, None, None, None, None, None))

In [148]: pd.DataFrame(rows, columns=[x[0] for x in cursor.description])
Out[148]: 
             a           b     c  d
0      Atlanta     Georgia  1.25  6
1  Tallahassee     Florida  2.60  3
2   Sacramento  California  1.70  5
```

这涉及相当多的数据整理工作，你肯定不想每次查询数据库时都重复这些步骤。[SQLAlchemy 项目](http://www.sqlalchemy.org/)是一个流行的 Python SQL 工具包，它抽象掉了 SQL 数据库之间许多常见的差异。pandas 有一个`read_sql`函数，使你能够轻松地从通用的 SQLAlchemy 连接中读取数据。你可以使用 conda 安装 SQLAlchemy，如下所示：

```
conda install sqlalchemy
```

现在，我们将使用 SQLAlchemy 连接到同一个 SQLite 数据库，并从之前创建的表中读取数据：

```
In [149]: import sqlalchemy as sqla

In [150]: db = sqla.create_engine("sqlite:///mydata.sqlite")

In [151]: pd.read_sql("SELECT * FROM test", db)
Out[151]: 
             a           b     c  d
0      Atlanta     Georgia  1.25  6
1  Tallahassee     Florida  2.60  3
2   Sacramento  California  1.70  5
```

## 6.5 结论

获取数据通常是数据分析过程的第一步。本章我们介绍了一些有用的工具，应该能帮助你入门。在接下来的章节中，我们将深入探讨数据整理、数据可视化、时间序列分析和其他主题。

^(1) 完整列表请参见 [*https://www.fdic.gov/bank/individual/failed/banklist.xhtml*](https://www.fdic.gov/bank/individual/failed/banklist.xhtml)。

# 第 7 章 数据清洗与准备

在进行数据分析和建模的过程中，很大一部分时间都花在数据准备上：加载、清洗、转换和重新排列。据报告，此类任务通常占据分析师 80%甚至更多的时间。有时，数据在文件或数据库中的存储格式并不适合特定任务。许多研究人员选择使用通用编程语言（如 Python、Perl、R 或 Java）或 Unix 文本处理工具（如`sed`或`awk`）对数据进行临时处理，将其从一种形式转换为另一种形式。幸运的是，pandas 与 Python 语言的内置特性一起，为你提供了一套高级、灵活且快速的工具，使你能够将数据操作成正确的形式。

如果你发现本书或 pandas 库其他地方没有涵盖某种类型的数据操作，请随时在 Python 邮件列表或 pandas GitHub 网站上分享你的用例。事实上，pandas 的许多设计和实现都是由实际应用的需求驱动的。

在本章中，我将讨论处理缺失数据、重复数据、字符串操作以及其他一些分析性数据转换的工具。在下一章中，我将重点介绍如何以各种方式组合和重新排列数据集。

## 7.1 处理缺失数据

缺失数据在许多数据分析应用中很常见。pandas 的目标之一就是让处理缺失数据尽可能轻松。例如，pandas 对象上的所有描述性统计默认都会排除缺失数据。

pandas 对象中缺失数据的表示方式有些不完美，但对于大多数实际用途来说已经足够。对于`float64`数据类型的数据，pandas 使用浮点值`NaN`（非数字）来表示缺失数据。

我们称其为*哨兵值*：当它出现时，表示一个缺失（或*空*）值：

```
In [14]: float_data = pd.Series([1.2, -3.5, np.nan, 0])

In [15]: float_data
Out[15]: 
0    1.2
1   -3.5
2    NaN
3    0.0
dtype: float64
```

`isna`方法返回一个布尔 Series，其中值为`True`表示该值为空：

```
In [16]: float_data.isna()
Out[16]: 
0    False
1    False
2     True
3    False
dtype: bool
```

在 pandas 中，我们采用了 R 编程语言中使用的约定，将缺失数据称为 NA，代表*不可用*。在统计应用中，NA 数据可能是不存在的数据，也可能是存在但未被观察到的数据（例如，由于数据收集问题）。在清理数据进行分析时，对缺失数据本身进行分析以识别数据收集问题或由缺失数据引起的潜在偏差通常很重要。

Python 内置的`None`值也被视为 NA：

```
In [17]: string_data = pd.Series(["aardvark", np.nan, None, "avocado"])

In [18]: string_data
Out[18]: 
0    aardvark
1         NaN
2        None
3     avocado
dtype: object

In [19]: string_data.isna()
Out[19]: 
0    False
1     True
2     True
3    False
dtype: bool

In [20]: float_data = pd.Series([1, 2, None], dtype='float64')

In [21]: float_data
Out[21]: 
0    1.0
1    2.0
2    NaN
dtype: float64

In [22]: float_data.isna()
Out[22]: 
0    False
1    False
2     True
dtype: bool
```

pandas 项目试图使处理缺失数据在不同数据类型之间保持一致。像`pandas.isna`这样的函数抽象掉了许多烦人的细节。有关一些与缺失数据处理相关的函数列表，请参见表 7-1。

### 表 7-1. NA 处理对象方法

| 方法 | 描述 |
| --- | --- |
| `dropna` | 根据每个标签的值是否具有缺失数据来过滤轴标签，对可容忍的缺失数据量有不同的阈值。 |
| `fillna` | 用某个值填充缺失数据，或使用插值方法，如`"ffill"`或`"bfill"`。 |
| `isna` | 返回布尔值，指示哪些值是缺失的/NA。 |
| `notna` | `isna`的否定，对非 NA 值返回`True`，对 NA 值返回`False`。 |

#### 过滤缺失数据



过滤缺失数据有几种方法。虽然你始终可以选择使用 `pandas.isna` 和布尔索引手动操作，但 `dropna` 会很有帮助。对于 Series，它返回仅包含非空数据和索引值的 Series：

```
In [23]: data = pd.Series([1, np.nan, 3.5, np.nan, 7])

In [24]: data.dropna()
Out[24]: 
0    1.0
2    3.5
4    7.0
dtype: float64
```

这与执行以下操作效果相同：

```
In [25]: data[data.notna()]
Out[25]: 
0    1.0
2    3.5
4    7.0
dtype: float64
```

对于 DataFrame 对象，有多种方法可以移除缺失数据。你可能希望删除全部为 NA 的行或列，或者仅删除包含任何 NA 的行或列。`dropna` 默认删除任何包含缺失值的行：

```
In [26]: data = pd.DataFrame([[1., 6.5, 3.], [1., np.nan, np.nan],
   ....:                      [np.nan, np.nan, np.nan], [np.nan, 6.5, 3.]])

In [27]: data
Out[27]: 
     0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
2  NaN  NaN  NaN
3  NaN  6.5  3.0

In [28]: data.dropna()
Out[28]: 
     0    1    2
0  1.0  6.5  3.0
```

传入 `how="all"` 将仅删除全部为 NA 的行：

```
In [29]: data.dropna(how="all")
Out[29]: 
     0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
3  NaN  6.5  3.0
```

请记住，这些函数默认返回新对象，不会修改原始对象的内容。

要以相同方式删除列，请传入 `axis="columns"`：

```
In [30]: data[4] = np.nan

In [31]: data
Out[31]: 
     0    1    2   4
0  1.0  6.5  3.0 NaN
1  1.0  NaN  NaN NaN
2  NaN  NaN  NaN NaN
3  NaN  6.5  3.0 NaN

In [32]: data.dropna(axis="columns", how="all")
Out[32]: 
     0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
2  NaN  NaN  NaN
3  NaN  6.5  3.0
```

假设你只想保留最多包含特定数量缺失观测值的行。你可以通过 `thresh` 参数来指定：

```
In [33]: df = pd.DataFrame(np.random.standard_normal((7, 3)))

In [34]: df.iloc[:4, 1] = np.nan

In [35]: df.iloc[:2, 2] = np.nan

In [36]: df
Out[36]: 
          0         1         2
0 -0.204708       NaN       NaN
1 -0.555730       NaN       NaN
2  0.092908       NaN  0.769023
3  1.246435       NaN -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741

In [37]: df.dropna()
Out[37]: 
          0         1         2
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741

In [38]: df.dropna(thresh=2)
Out[38]: 
          0         1         2
2  0.092908       NaN  0.769023
3  1.246435       NaN -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

### 填充缺失数据

与其过滤掉缺失数据（并可能连带丢弃其他数据），你可能更希望以多种方式填补这些“空洞”。对于大多数用途，`fillna` 方法是主力函数。使用常量调用 `fillna` 会将缺失值替换为该值：

```
In [39]: df.fillna(0)
Out[39]: 
          0         1         2
0 -0.204708  0.000000  0.000000
1 -0.555730  0.000000  0.000000
2  0.092908  0.000000  0.769023
3  1.246435  0.000000 -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

使用字典调用 `fillna`，你可以为每列使用不同的填充值：

```
In [40]: df.fillna({1: 0.5, 2: 0})
Out[40]: 
          0         1         2
0 -0.204708  0.500000  0.000000
1 -0.555730  0.500000  0.000000
2  0.092908  0.500000  0.769023
3  1.246435  0.500000 -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

与重新索引（参见 表 5-3）相同的插值方法也可用于 `fillna`：

```
In [41]: df = pd.DataFrame(np.random.standard_normal((6, 3)))

In [42]: df.iloc[2:, 1] = np.nan

In [43]: df.iloc[4:, 2] = np.nan

In [44]: df
Out[44]: 
          0         1         2
0  0.476985  3.248944 -1.021228
1 -0.577087  0.124121  0.302614
2  0.523772       NaN  1.343810
3 -0.713544       NaN -2.370232
4 -1.860761       NaN       NaN
5 -1.265934       NaN       NaN

In [45]: df.fillna(method="ffill")
Out[45]: 
          0         1         2
0  0.476985  3.248944 -1.021228
1 -0.577087  0.124121  0.302614
2  0.523772  0.124121  1.343810
3 -0.713544  0.124121 -2.370232
4 -1.860761  0.124121 -2.370232
5 -1.265934  0.124121 -2.370232

In [46]: df.fillna(method="ffill", limit=2)
Out[46]: 
          0         1         2
0  0.476985  3.248944 -1.021228
1 -0.577087  0.124121  0.302614
2  0.523772  0.124121  1.343810
3 -0.713544  0.124121 -2.370232
4 -1.860761       NaN -2.370232
5 -1.265934       NaN -2.370232
```

使用 `fillna` 你还可以做很多其他事情，例如使用中位数或均值统计量进行简单的数据插补：

```
In [47]: data = pd.Series([1., np.nan, 3.5, np.nan, 7])

In [48]: data.fillna(data.mean())
Out[48]: 
0    1.000000
1    3.833333
2    3.500000
3    3.833333
4    7.000000
dtype: float64
```

有关 `fillna` 函数参数的参考，请参见 表 7-2。

表 7-2. `fillna` 函数参数

| 参数 | 描述 |
| --- | --- |
| `value` | 用于填充缺失值的标量值或类字典对象 |
| `method` | 插值方法：`"bfill"`（后向填充）或 `"ffill"`（前向填充）之一；默认为 `None` |
| `axis` | 填充的轴（`"index"` 或 `"columns"`）；默认为 `axis="index"` |
| `limit` | 对于前向和后向填充，要填充的最大连续周期数 |

## 7.2 数据转换

到目前为止，本章我们一直在讨论处理缺失数据。过滤、清理和其他转换是另一类重要的操作。

### 移除重复项

DataFrame 中可能存在重复行，原因多种多样。以下是一个示例：

```
In [49]: data = pd.DataFrame({"k1": ["one", "two"] * 3 + ["two"],
   ....:                      "k2": [1, 1, 2, 3, 3, 4, 4]})

In [50]: data
Out[50]: 
    k1  k2
0  one   1
1  two   1
2  one   2
3  two   3
4  one   3
5  two   4
6  two   4
```

DataFrame 方法 `duplicated` 返回一个布尔 Series，指示每一行是否是重复项（其列值与前面某行的值完全相等）：

```
In [51]: data.duplicated()
Out[51]: 
0    False
1    False
2    False
3    False
4    False
5    False
6     True
dtype: bool
```

相关地，`drop_duplicates` 返回一个 DataFrame，其中过滤掉了 `duplicated` 数组为 `False` 的行：

```
In [52]: data.drop_duplicates()
Out[52]: 
    k1  k2
0  one   1
1  two   1
2  one   2
3  two   3
4  one   3
5  two   4
```

这两个方法默认考虑所有列；或者，你可以指定任何列的子集来检测重复项。假设我们有一个额外的值列，并且只想基于 `"k1"` 列过滤重复项：

```
In [53]: data["v1"] = range(7)

In [54]: data
Out[54]: 
    k1  k2  v1
0  one   1   0
1  two   1   1
2  one   2   2
3  two   3   3
4  one   3   4
5  two   4   5
6  two   4   6

In [55]: data.drop_duplicates(subset=["k1"])
Out[55]: 
    k1  k2  v1
0  one   1   0
1  two   1   1
```

`duplicated` 和 `drop_duplicates` 默认保留首次出现的值组合。传入 `keep="last"` 将返回最后一次出现的值：

```
In [56]: data.drop_duplicates(["k1", "k2"], keep="last")
Out[56]: 
    k1  k2  v1
0  one   1   0
1  two   1   1
2  one   2   2
3  two   3   3
4  one   3   4
6  two   4   6
```

### 使用函数或映射转换数据

对于许多数据集，你可能希望根据数组、Series 或 DataFrame 中的列的值执行某些转换。考虑以下关于各种肉类的假设数据：




### 替换值

使用 `fillna` 方法填充缺失数据是更通用的值替换的一个特例。正如你已经看到的，`map` 可以用来修改对象中的一个值子集，但 `replace` 提供了一种更简单、更灵活的方式来实现这一点。让我们考虑这个 Series：

```python
In [64]: data = pd.Series([1., -999., 2., -999., -1000., 3.])

In [65]: data
Out[65]: 
0       1.0
1    -999.0
2       2.0
3    -999.0
4   -1000.0
5       3.0
dtype: float64
```

`-999` 这些值可能是表示缺失数据的哨兵值。为了将它们替换为 pandas 能理解的 NA 值，我们可以使用 `replace`，生成一个新的 Series：

```python
In [66]: data.replace(-999, np.nan)
Out[66]: 
0       1.0
1       NaN
2       2.0
3       NaN
4   -1000.0
5       3.0
dtype: float64
```

如果你想一次替换多个值，可以传递一个列表，然后是替代值：

```python
In [67]: data.replace([-999, -1000], np.nan)
Out[67]: 
0    1.0
1    NaN
2    2.0
3    NaN
4    NaN
5    3.0
dtype: float64
```

要为每个值使用不同的替换，可以传递一个替代值列表：

```python
In [68]: data.replace([-999, -1000], [np.nan, 0])
Out[68]: 
0    1.0
1    NaN
2    2.0
3    NaN
4    0.0
5    3.0
dtype: float64
```

传递的参数也可以是一个字典：

```python
In [69]: data.replace({-999: np.nan, -1000: 0})
Out[69]: 
0    1.0
1    NaN
2    2.0
3    NaN
4    0.0
5    3.0
dtype: float64
```

> **注意**
> `data.replace` 方法与 `data.str.replace` 不同，后者执行逐元素的字符串替换。我们将在本章后面介绍 Series 的这些字符串方法。

### 重命名轴索引

与 Series 中的值类似，轴标签也可以通过某种形式的函数或映射进行类似的转换，以生成具有不同标签的新对象。你也可以就地修改轴，而不创建新的数据结构。这里有一个简单的例子：

```python
In [70]: data = pd.DataFrame(np.arange(12).reshape((3, 4)),
   ....:                     index=["Ohio", "Colorado", "New York"],
   ....:                     columns=["one", "two", "three", "four"])
```

与 Series 一样，轴索引有一个 `map` 方法：

```python
In [71]: def transform(x):
   ....:     return x[:4].upper()

In [72]: data.index.map(transform)
Out[72]: Index(['OHIO', 'COLO', 'NEW '], dtype='object')
```

你可以赋值给 `index` 属性，就地修改 DataFrame：

```python
In [73]: data.index = data.index.map(transform)

In [74]: data
Out[74]: 
      one  two  three  four
OHIO    0    1      2     3
COLO    4    5      6     7
NEW     8    9     10    11
```

如果你想创建一个数据集的转换版本而不修改原始数据，一个有用的方法是 `rename`：

```python
In [75]: data.rename(index=str.title, columns=str.upper)
Out[75]: 
      ONE  TWO  THREE  FOUR
Ohio    0    1      2     3
Colo    4    5      6     7
New     8    9     10    11
```

值得注意的是，`rename` 可以与类似字典的对象结合使用，为轴标签的子集提供新值：

```python
In [76]: data.rename(index={"OHIO": "INDIANA"},
   ....:             columns={"three": "peekaboo"})
Out[76]: 
         one  two  peekaboo  four
INDIANA    0    1         2     3
COLO       4    5         6     7
NEW        8    9        10    11
```

`rename` 使你免于手动复制 DataFrame 并为其 `index` 和 `columns` 属性赋新值的繁琐工作。

### 离散化和分箱

连续数据通常被离散化或以其他方式分离成“箱”进行分析。假设你有一组研究对象的数据，你想将他们分成离散的年龄组：

```python
In [77]: ages = [20, 22, 25, 27, 21, 23, 37, 31, 61, 45, 41, 32]
```

让我们将这些数据分成 18 到 25、26 到 35、36 到 60 以及 61 岁及以上的箱。为此，你必须使用 `pandas.cut`：

```python
In [78]: bins = [18, 25, 35, 60, 100]

In [79]: age_categories = pd.cut(ages, bins)

In [80]: age_categories
Out[80]: 
[(18, 25], (18, 25], (18, 25], (25, 35], (18, 25], ..., (25, 35], (60, 100], (35,
 60], (35, 60], (25, 35]]
Length: 12
Categories (4, interval[int64, right]): [(18, 25] < (25, 35] < (35, 60] < (60, 10
0]]
```

pandas 返回的对象是一个特殊的 Categorical 对象。你看到的输出描述了 `pandas.cut` 计算的箱。每个箱由一个特殊的（pandas 独有的）区间值类型标识，其中包含每个箱的下限和上限：

```python
In [81]: age_categories.codes
Out[81]: array([0, 0, 0, 1, 0, 0, 2, 1, 3, 2, 2, 1], dtype=int8)

In [82]: age_categories.categories
Out[82]: IntervalIndex([(18, 25], (25, 35], (35, 60], (60, 100]], dtype='interval
[int64, right]')

In [83]: age_categories.categories[0]
Out[83]: Interval(18, 25, closed='right')

In [84]: pd.value_counts(age_categories)
Out[84]: 
(18, 25]     5
(25, 35]     3
(35, 60]     3
(60, 100]    1
dtype: int64
```

请注意，`pd.value_counts(categories)` 是 `pandas.cut` 结果的箱计数。

在区间的字符串表示中，圆括号表示该侧是*开放*的（不包含），而方括号表示它是*封闭*的（包含）。你可以通过传递 `right=False` 来更改哪一侧是封闭的：

```python
In [85]: pd.cut(ages, bins, right=False)
Out[85]: 
[[18, 25), [18, 25), [25, 35), [25, 35), [18, 25), ..., [25, 35), [60, 100), [35,
 60), [35, 60), [25, 35)]
Length: 12
Categories (4, interval[int64, left]): [[18, 25) < [25, 35) < [35, 60) < [60, 100
)]
```

你可以通过向 `labels` 选项传递一个列表或数组来覆盖默认的基于区间的箱标签：

```python
In [86]: group_names = ["Youth", "YoungAdult", "MiddleAged", "Senior"]

In [87]: pd.cut(ages, bins, labels=group_names)
Out[87]: 
['Youth', 'Youth', 'Youth', 'YoungAdult', 'Youth', ..., 'YoungAdult', 'Senior', '
MiddleAged', 'MiddleAged', 'YoungAdult']
Length: 12
Categories (4, object): ['Youth' < 'YoungAdult' < 'MiddleAged' < 'Senior']
```




如果你向 `pandas.cut` 传入一个整数作为分箱数，而不是明确的分箱边界，它将根据数据中的最小值和最大值计算出等长的分箱。考虑将一些均匀分布的数据分成四等份的情况：

```
In [88]: data = np.random.uniform(size=20)

In [89]: pd.cut(data, 4, precision=2)
Out[89]: 
[(0.34, 0.55], (0.34, 0.55], (0.76, 0.97], (0.76, 0.97], (0.34, 0.55], ..., (0.34
, 0.55], (0.34, 0.55], (0.55, 0.76], (0.34, 0.55], (0.12, 0.34]]
Length: 20
Categories (4, interval[float64, right]): [(0.12, 0.34] < (0.34, 0.55] < (0.55, 0
.76] <
                                           (0.76, 0.97]]
```

`precision=2` 选项将小数精度限制为两位。

一个密切相关的函数 `pandas.qcut`，基于样本分位数对数据进行分箱。根据数据的分布情况，使用 `pandas.cut` 通常不会导致每个分箱拥有相同数量的数据点。由于 `pandas.qcut` 使用样本分位数，你将获得大致等大小的分箱：

```
In [90]: data = np.random.standard_normal(1000)

In [91]: quartiles = pd.qcut(data, 4, precision=2)

In [92]: quartiles
Out[92]: 
[(-0.026, 0.62], (0.62, 3.93], (-0.68, -0.026], (0.62, 3.93], (-0.026, 0.62], ...
, (-0.68, -0.026], (-0.68, -0.026], (-2.96, -0.68], (0.62, 3.93], (-0.68, -0.026]
]
Length: 1000
Categories (4, interval[float64, right]): [(-2.96, -0.68] < (-0.68, -0.026] < (-0
.026, 0.62] <
                                           (0.62, 3.93]]

In [93]: pd.value_counts(quartiles)
Out[93]: 
(-2.96, -0.68]     250
(-0.68, -0.026]    250
(-0.026, 0.62]     250
(0.62, 3.93]       250
dtype: int64
```

与 `pandas.cut` 类似，你可以传入自己的分位数（0 到 1 之间的数字，包含 0 和 1）：

```
In [94]: pd.qcut(data, [0, 0.1, 0.5, 0.9, 1.]).value_counts()
Out[94]: 
(-2.9499999999999997, -1.187]    100
(-1.187, -0.0265]                400
(-0.0265, 1.286]                 400
(1.286, 3.928]                   100
dtype: int64
```

我们将在本章后面讨论聚合和分组操作时再次回到 `pandas.cut` 和 `pandas.qcut`，因为这些离散化函数对于分位数和分组分析特别有用。

### 检测和过滤异常值

过滤或转换异常值主要涉及应用数组操作。考虑一个包含一些正态分布数据的 DataFrame：

```
In [95]: data = pd.DataFrame(np.random.standard_normal((1000, 4)))

In [96]: data.describe()
Out[96]: 
                 0            1            2            3
count  1000.000000  1000.000000  1000.000000  1000.000000
mean      0.049091     0.026112    -0.002544    -0.051827
std       0.996947     1.007458     0.995232     0.998311
min      -3.645860    -3.184377    -3.745356    -3.428254
25%      -0.599807    -0.612162    -0.687373    -0.747478
50%       0.047101    -0.013609    -0.022158    -0.088274
75%       0.756646     0.695298     0.699046     0.623331
max       2.653656     3.525865     2.735527     3.366626
```

假设你想找出某一列中绝对值超过 3 的值：

```
In [97]: col = data[2]

In [98]: col[col.abs() > 3]
Out[98]: 
41    -3.399312
136   -3.745356
Name: 2, dtype: float64
```

要选择所有值超过 3 或–3 的行，你可以在布尔型 DataFrame 上使用 `any` 方法：

```
In [99]: data[(data.abs() > 3).any(axis="columns")]
Out[99]: 
            0         1         2         3
41   0.457246 -0.025907 -3.399312 -0.974657
60   1.951312  3.260383  0.963301  1.201206
136  0.508391 -0.196713 -3.745356 -1.520113
235 -0.242459 -3.056990  1.918403 -0.578828
258  0.682841  0.326045  0.425384 -3.428254
322  1.179227 -3.184377  1.369891 -1.074833
544 -3.548824  1.553205 -2.186301  1.277104
635 -0.578093  0.193299  1.397822  3.366626
782 -0.207434  3.525865  0.283070  0.544635
803 -3.645860  0.255475 -0.549574 -1.907459
```

`data.abs() > 3` 周围的括号是必要的，以便在比较操作的结果上调用 `any` 方法。

可以根据这些条件设置值。以下是将区间–3 到 3 之外的值进行截断的代码：

```
In [100]: data[data.abs() > 3] = np.sign(data) * 3

In [101]: data.describe()
Out[101]: 
                 0            1            2            3
count  1000.000000  1000.000000  1000.000000  1000.000000
mean      0.050286     0.025567    -0.001399    -0.051765
std       0.992920     1.004214     0.991414     0.995761
min      -3.000000    -3.000000    -3.000000    -3.000000
25%      -0.599807    -0.612162    -0.687373    -0.747478
50%       0.047101    -0.013609    -0.022158    -0.088274
75%       0.756646     0.695298     0.699046     0.623331
max       2.653656     3.000000     2.735527     3.000000
```

语句 `np.sign(data)` 根据 `data` 中的值是正还是负，生成 1 和–1：

```
In [102]: np.sign(data).head()
Out[102]: 
     0    1    2    3
0 -1.0  1.0 -1.0  1.0
1  1.0 -1.0  1.0 -1.0
2  1.0  1.0  1.0 -1.0
3 -1.0 -1.0  1.0 -1.0
4 -1.0  1.0 -1.0 -1.0
```

### 排列和随机抽样

可以使用 `numpy.random.permutation` 函数对 Series 或 DataFrame 的行进行排列（随机重排序）。调用 `permutation` 并传入要排列的轴的长度，会生成一个表示新顺序的整数数组：

```
In [103]: df = pd.DataFrame(np.arange(5 * 7).reshape((5, 7)))

In [104]: df
Out[104]: 
    0   1   2   3   4   5   6
0   0   1   2   3   4   5   6
1   7   8   9  10  11  12  13
2  14  15  16  17  18  19  20
3  21  22  23  24  25  26  27
4  28  29  30  31  32  33  34

In [105]: sampler = np.random.permutation(5)

In [106]: sampler
Out[106]: array([3, 1, 4, 2, 0])
```

然后可以将该数组用于基于 `iloc` 的索引或等效的 `take` 函数：

```
In [107]: df.take(sampler)
Out[107]: 
    0   1   2   3   4   5   6
3  21  22  23  24  25  26  27
1   7   8   9  10  11  12  13
4  28  29  30  31  32  33  34
2  14  15  16  17  18  19  20
0   0   1   2   3   4   5   6

In [108]: df.iloc[sampler]
Out[108]: 
    0   1   2   3   4   5   6
3  21  22  23  24  25  26  27
1   7   8   9  10  11  12  13
4  28  29  30  31  32  33  34
2  14  15  16  17  18  19  20
0   0   1   2   3   4   5   6
```

通过调用 `take` 并指定 `axis="columns"`，我们也可以选择列的排列：

```
In [109]: column_sampler = np.random.permutation(7)

In [110]: column_sampler
Out[110]: array([4, 6, 3, 2, 1, 0, 5])

In [111]: df.take(column_sampler, axis="columns")
Out[111]: 
    4   6   3   2   1   0   5
0   4   6   3   2   1   0   5
1  11  13  10   9   8   7  12
2  18  20  17  16  15  14  19
3  25  27  24  23  22  21  26
4  32  34  31  30  29  28  33
```

要选择一个不放回的随机子集（同一行不能出现两次），你可以在 Series 和 DataFrame 上使用 `sample` 方法：

```
In [112]: df.sample(n=3)
Out[112]: 
    0   1   2   3   4   5   6
2  14  15  16  17  18  19  20
4  28  29  30  31  32  33  34
0   0   1   2   3   4   5   6
```

要生成一个*有*放回的样本（允许重复选择），请向 `sample` 传入 `replace=True`：

```
In [113]: choices = pd.Series([5, 7, -1, 6, 4])

In [114]: choices.sample(n=10, replace=True)
Out[114]: 
2   -1
0    5
3    6
1    7
4    4
0    5
4    4
0    5
4    4
4    4
dtype: int64
```

### 计算指示变量/哑变量

统计建模或机器学习应用的另一种转换类型是将分类变量转换为*哑变量*或*指示变量*矩阵。如果 DataFrame 中的一列有 `k` 个不同的值，你将派生出一个包含 `k` 列的矩阵或 DataFrame，其中只包含 1 和 0。pandas 有一个 `pandas.get_dummies` 函数来完成此操作，尽管你也可以自己设计一个。让我们考虑一个示例 DataFrame：



在某些情况下，你可能想为指标 DataFrame 中的列添加前缀，然后将其与其他数据合并。`pandas.get_dummies`有一个`prefix`参数可以实现这一点：

```
In [118]: dummies = pd.get_dummies(df["key"], prefix="key")

In [119]: df_with_dummy = df[["data1"]].join(dummies)

In [120]: df_with_dummy
Out[120]: 
   data1  key_a  key_b  key_c
0      0      0      1      0
1      1      0      1      0
2      2      1      0      0
3      3      0      0      1
4      4      1      0      0
5      5      0      1      0
```

`DataFrame.join`方法将在下一章更详细地介绍。

如果 DataFrame 中的一行属于多个类别，我们需要使用不同的方法来创建虚拟变量。让我们看看 MovieLens 1M 数据集，该数据集在第 13 章中有更详细的探讨：

```
In [121]: mnames = ["movie_id", "title", "genres"]

In [122]: movies = pd.read_table("datasets/movielens/movies.dat", sep="::",
   .....:                        header=None, names=mnames, engine="python")

In [123]: movies[:10]
Out[123]: 
   movie_id                               title                        genres
0         1                    Toy Story (1995)   Animation|Children's|Comedy
1         2                      Jumanji (1995)  Adventure|Children's|Fantasy
2         3             Grumpier Old Men (1995)                Comedy|Romance
3         4            Waiting to Exhale (1995)                  Comedy|Drama
4         5  Father of the Bride Part II (1995)                        Comedy
5         6                         Heat (1995)         Action|Crime|Thriller
6         7                      Sabrina (1995)                Comedy|Romance
7         8                 Tom and Huck (1995)          Adventure|Children's
8         9                 Sudden Death (1995)                        Action
9        10                    GoldenEye (1995)     Action|Adventure|Thriller
```

pandas 实现了一个特殊的 Series 方法`str.get_dummies`（以`str.`开头的方法将在第 7.4 节“字符串操作”中更详细地讨论），用于处理这种以分隔符字符串编码的多重分组成员资格场景：

```
In [124]: dummies = movies["genres"].str.get_dummies("|")

In [125]: dummies.iloc[:10, :6]
Out[125]: 
   Action  Adventure  Animation  Children's  Comedy  Crime
0       0          0          1           1       1      0
1       0          1          0           1       0      0
2       0          0          0           0       1      0
3       0          0          0           0       1      0
4       0          0          0           0       1      0
5       1          0          0           0       0      1
6       0          0          0           0       1      0
7       0          1          0           1       0      0
8       1          0          0           0       0      0
9       1          1          0           0       0      0
```

然后，像之前一样，你可以将其与`movies`合并，同时使用`add_prefix`方法为`dummies` DataFrame 中的列名添加`"Genre_"`前缀：

```
In [126]: movies_windic = movies.join(dummies.add_prefix("Genre_"))

In [127]: movies_windic.iloc[0]
Out[127]: 
movie_id                                       1
title                           Toy Story (1995)
genres               Animation|Children's|Comedy
Genre_Action                                   0
Genre_Adventure                                0
Genre_Animation                                1
Genre_Children's                               1
Genre_Comedy                                   1
Genre_Crime                                    0
Genre_Documentary                              0
Genre_Drama                                    0
Genre_Fantasy                                  0
Genre_Film-Noir                                0
Genre_Horror                                   0
Genre_Musical                                  0
Genre_Mystery                                  0
Genre_Romance                                  0
Genre_Sci-Fi                                   0
Genre_Thriller                                 0
Genre_War                                      0
Genre_Western                                  0
Name: 0, dtype: object
```

##### 注意

对于更大的数据，这种构建多重成员资格指示变量的方法速度并不特别快。最好编写一个更底层的函数，直接写入 NumPy 数组，然后将结果包装在 DataFrame 中。

一个对统计应用有用的技巧是将`pandas.get_dummies`与离散化函数（如`pandas.cut`）结合使用：

```
In [128]: np.random.seed(12345) # to make the example repeatable

In [129]: values = np.random.uniform(size=10)

In [130]: values
Out[130]: 
array([0.9296, 0.3164, 0.1839, 0.2046, 0.5677, 0.5955, 0.9645, 0.6532,
       0.7489, 0.6536])

In [131]: bins = [0, 0.2, 0.4, 0.6, 0.8, 1]

In [132]: pd.get_dummies(pd.cut(values, bins))
Out[132]: 
   (0.0, 0.2]  (0.2, 0.4]  (0.4, 0.6]  (0.6, 0.8]  (0.8, 1.0]
0           0           0           0           0           1
1           0           1           0           0           0
2           1           0           0           0           0
3           0           1           0           0           0
4           0           0           1           0           0
5           0           0           1           0           0
6           0           0           0           0           1
7           0           0           0           1           0
8           0           0           0           1           0
9           0           0           0           1           0
```

我们将在后面的“为建模创建虚拟变量”中再次讨论`pandas.get_dummies`。

## 7.3 扩展数据类型

##### 注意

这是一个较新且更高级的主题，许多 pandas 用户不需要了解太多，但为了完整性，我在这里介绍它，因为我将在接下来的章节中在不同地方引用和使用扩展数据类型。

pandas 最初是建立在 NumPy 的功能之上的，NumPy 是一个主要用于处理数值数据的数组计算库。许多 pandas 概念，如缺失数据，是使用 NumPy 中可用的功能实现的，同时试图最大化使用 NumPy 和 pandas 的库之间的兼容性。

基于 NumPy 导致了一些缺点，例如：

*   对于某些数值数据类型（如整数和布尔值）的缺失数据处理不完整。因此，当此类数据中引入缺失数据时，pandas 会将数据类型转换为`float64`并使用`np.nan`表示空值。这通过在许多 pandas 算法中引入微妙的问题而产生了复合效应。

*   包含大量字符串数据的数据集计算成本高且占用大量内存。

*   某些数据类型，如时间间隔、时间增量和带时区的时间戳，如果不使用计算成本高的 Python 对象数组，就无法高效支持。

最近，pandas 开发了一个*扩展类型*系统，允许添加新的数据类型，即使它们不是 NumPy 原生支持的。这些新数据类型可以与来自 NumPy 数组的数据一起被视为一等公民。

让我们看一个例子，我们创建一个包含缺失值的整数 Series：



## 7.4 字符串操作

Python 长期以来一直是一种流行的原始数据操作语言，部分原因在于其字符串和文本处理的易用性。大多数文本操作都可以通过字符串对象的内置方法轻松完成。对于更复杂的模式匹配和文本操作，可能需要使用正则表达式。pandas 通过使你能够简洁地对整个数据数组应用字符串和正则表达式，并额外处理缺失数据的麻烦，进一步丰富了这一功能。

### Python 内置字符串对象方法

在许多字符串处理和脚本编写应用中，内置字符串方法就足够了。例如，可以使用 `split` 将逗号分隔的字符串拆分成多个部分：

```
In [151]: val = "a,b,  guido"

In [152]: val.split(",")
Out[152]: ['a', 'b', '  guido']
```

`split` 通常与 `strip` 结合使用，以去除空白字符（包括换行符）：

```
In [153]: pieces = [x.strip() for x in val.split(",")]

In [154]: pieces
Out[154]: ['a', 'b', 'guido']
```

这些子字符串可以使用加法运算符和双冒号分隔符连接在一起：

```
In [155]: first, second, third = pieces

In [156]: first + "::" + second + "::" + third
Out[156]: 'a::b::guido'
```

但这并不是一个实用的通用方法。一种更快且更符合 Python 风格的方法是将列表或元组传递给字符串 `"::"` 的 `join` 方法：

```
In [157]: "::".join(pieces)
Out[157]: 'a::b::guido'
```

其他方法涉及定位子字符串。使用 Python 的 `in` 关键字是检测子字符串的最佳方式，尽管 `index` 和 `find` 也可以使用：

```
In [158]: "guido" in val
Out[158]: True

In [159]: val.index(",")
Out[159]: 1

In [160]: val.find(":")
Out[160]: -1
```

请注意 `find` 和 `index` 之间的区别：如果未找到字符串，`index` 会引发异常（而 `find` 返回 -1）：

```
In [161]: val.index(":")
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-161-bea4c4c30248> in <module>
----> 1 val.index(":")
ValueError: substring not found
```

相关地，`count` 返回特定子字符串出现的次数：

```
In [162]: val.count(",")
Out[162]: 2
```

`replace` 会将一个模式的出现替换为另一个模式。它也常用于通过传递空字符串来删除模式：

```
In [163]: val.replace(",", "::")
Out[163]: 'a::b::  guido'

In [164]: val.replace(",", "")
Out[164]: 'ab  guido'
```

有关 Python 部分字符串方法的列表，请参见 表 7-4。

正如你将看到的，正则表达式也可以与许多这些操作一起使用。

表 7-4. Python 内置字符串方法

| 方法 | 描述 |
| --- | --- |
| `count` | 返回子字符串在字符串中不重叠出现的次数 |
| `endswith` | 如果字符串以指定后缀结尾则返回 `True` |
| `startswith` | 如果字符串以指定前缀开头则返回 `True` |
| `join` | 使用字符串作为分隔符连接一系列其他字符串 |
| `index` | 如果在字符串中找到传递的子字符串，则返回其首次出现的起始索引；否则，如果未找到则引发 `ValueError` |
| `find` | 返回子字符串在字符串中*首次*出现的第一个字符的位置；类似于 `index`，但如果未找到则返回 -1 |
| `rfind` | 返回子字符串在字符串中*最后*一次出现的第一个字符的位置；如果未找到则返回 -1 |
| `replace` | 将字符串的出现替换为另一个字符串 |
| `strip, rstrip, lstrip` | 分别去除两侧、右侧或左侧的空白字符，包括换行符 |
| `split` | 使用传递的分隔符将字符串拆分为子字符串列表 |
| `lower` | 将字母字符转换为小写 |
| `upper` | 将字母字符转换为大写 |
| `casefold` | 将字符转换为小写，并将任何区域特定的可变字符组合转换为通用的可比较形式 |

### 扩展类型

主要出于向后兼容的原因，`Series` 使用遗留行为，即使用 `float64` 数据类型和 `np.nan` 表示缺失值。我们可以改用 `pandas.Int64Dtype` 来创建这个 `Series`：

```
In [133]: s = pd.Series([1, 2, 3, None])

In [134]: s
Out[134]: 
0    1.0
1    2.0
2    3.0
3    NaN
dtype: float64

In [135]: s.dtype
Out[135]: dtype('float64')
```

```
In [136]: s = pd.Series([1, 2, 3, None], dtype=pd.Int64Dtype())

In [137]: s
Out[137]: 
0       1
1       2
2       3
3    <NA>
dtype: Int64

In [138]: s.isna()
Out[138]: 
0    False
1    False
2    False
3     True
dtype: bool

In [139]: s.dtype
Out[139]: Int64Dtype()
```

输出 `<NA>` 表示扩展类型数组中的值缺失。这使用了特殊的 `pandas.NA` 哨兵值：

```
In [140]: s[3]
Out[140]: <NA>

In [141]: s[3] is pd.NA
Out[141]: True
```

我们也可以使用简写 `"Int64"` 而不是 `pd.Int64Dtype()` 来指定类型。大写是必要的，否则它将是基于 NumPy 的非扩展类型：

```
In [142]: s = pd.Series([1, 2, 3, None], dtype="Int64")
```

pandas 还有一个专门用于字符串数据的扩展类型，它不使用 NumPy 对象数组（它需要 `pyarrow` 库，你可能需要单独安装）：

```
In [143]: s = pd.Series(['one', 'two', None, 'three'], dtype=pd.StringDtype())

In [144]: s
Out[144]: 
0      one
1      two
2     <NA>
3    three
dtype: string
```

这些字符串数组通常使用更少的内存，并且在对大型数据集进行操作时通常计算效率更高。

另一个重要的扩展类型是 `Categorical`，我们将在 第 7.5 节，“分类数据” 中更详细地讨论。截至撰写本文时，可用的扩展类型的相当完整的列表在 表 7-3 中。

扩展类型可以传递给 `Series` 的 `astype` 方法，允许你在数据清理过程中轻松进行转换：

```
In [145]: df = pd.DataFrame({"A": [1, 2, None, 4],
   .....:                    "B": ["one", "two", "three", None],
   .....:                    "C": [False, None, False, True]})

In [146]: df
Out[146]: 
     A      B      C
0  1.0    one  False
1  2.0    two   None
2  NaN  three  False
3  4.0   None   True

In [147]: df["A"] = df["A"].astype("Int64")

In [148]: df["B"] = df["B"].astype("string")

In [149]: df["C"] = df["C"].astype("boolean")

In [150]: df
Out[150]: 
      A      B      C
0     1    one  False
1     2    two   <NA>
2  <NA>  three  False
3     4   <NA>   True
```

表 7-3. pandas 扩展数据类型

| 扩展类型 | 描述 |
| --- | --- |
| `BooleanDtype` | 可空布尔数据，作为字符串传递时使用 `"boolean"` |
| `CategoricalDtype` | 分类数据类型，作为字符串传递时使用 `"category"` |
| `DatetimeTZDtype` | 带时区的日期时间 |
| `Float32Dtype` | 32 位可空浮点数，作为字符串传递时使用 `"Float32"` |
| `Float64Dtype` | 64 位可空浮点数，作为字符串传递时使用 `"Float64"` |
| `Int8Dtype` | 8 位可空有符号整数，作为字符串传递时使用 `"Int8"` |
| `Int16Dtype` | 16 位可空有符号整数，作为字符串传递时使用 `"Int16"` |
| `Int32Dtype` | 32 位可空有符号整数，作为字符串传递时使用 `"Int32"` |
| `Int64Dtype` | 64 位可空有符号整数，作为字符串传递时使用 `"Int64"` |
| `UInt8Dtype` | 8 位可空无符号整数，作为字符串传递时使用 `"UInt8"` |
| `UInt16Dtype` | 16 位可空无符号整数，作为字符串传递时使用 `"UInt16"` |
| `UInt32Dtype` | 32 位可空无符号整数，作为字符串传递时使用 `"UInt32"` |
| `UInt64Dtype` | 64 位可空无符号整数，作为字符串传递时使用 `"UInt64"` |



| `ljust, rjust` | 分别进行左对齐或右对齐；在字符串的另一侧用空格（或其他填充字符）填充，以返回具有最小宽度的字符串 |

### 正则表达式

*正则表达式*提供了一种灵活的方式来搜索或匹配文本中（通常更复杂的）字符串模式。一个单独的表达式，通常称为*正则表达式*，是根据正则表达式语言形成的字符串。Python 内置的 `re` 模块负责将正则表达式应用于字符串；我将在这里给出许多使用示例。

##### 注意

编写正则表达式的艺术本身就可以成为一章的内容，因此超出了本书的范围。互联网上和其它书籍中有许多优秀的教程和参考资料。

`re` 模块的功能分为三类：模式匹配、替换和分割。自然，这些都相关；正则表达式描述了要在文本中定位的模式，然后可用于多种目的。让我们看一个简单的例子：假设我们想用一个可变数量的空白字符（制表符、空格和换行符）来分割字符串。

描述一个或多个空白字符的正则表达式是 `\s+`：

```
In [165]: import re

In [166]: text = "foo    bar\t baz  \tqux"

In [167]: re.split(r"\s+", text)
Out[167]: ['foo', 'bar', 'baz', 'qux']
```

当你调用 `re.split(r"\s+", text)` 时，正则表达式首先被*编译*，然后在传递的文本上调用其 `split` 方法。你可以使用 `re.compile` 自己编译正则表达式，形成一个可重用的正则表达式对象：

```
In [168]: regex = re.compile(r"\s+")

In [169]: regex.split(text)
Out[169]: ['foo', 'bar', 'baz', 'qux']
```

相反，如果你想获取所有匹配正则表达式的模式列表，可以使用 `findall` 方法：

```
In [170]: regex.findall(text)
Out[170]: ['    ', '\t ', '  \t']
```

##### 注意

为避免正则表达式中 `\` 的意外转义，请使用*原始*字符串字面量，如 `r"C:\x"`，而不是等效的 `"C:\\x"`。

如果你打算将相同的表达式应用于多个字符串，强烈建议使用 `re.compile` 创建正则表达式对象；这样做可以节省 CPU 周期。

`match` 和 `search` 与 `findall` 密切相关。虽然 `findall` 返回字符串中的所有匹配项，但 `search` 只返回第一个匹配项。更严格地说，`match` *仅*匹配字符串的开头。作为一个不太简单的例子，让我们考虑一段文本和一个能够识别大多数电子邮件地址的正则表达式：

```
text = """Dave dave@google.com
Steve steve@gmail.com
Rob rob@gmail.com
Ryan ryan@yahoo.com"""
pattern = r"[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}"

### re.IGNORECASE 使正则表达式不区分大小写
regex = re.compile(pattern, flags=re.IGNORECASE)
```

在文本上使用 `findall` 会产生一个电子邮件地址列表：

```
In [172]: regex.findall(text)
Out[172]: 
['dave@google.com',
 'steve@gmail.com',
 'rob@gmail.com',
 'ryan@yahoo.com']
```

`search` 返回文本中第一个电子邮件地址的特殊匹配对象。对于前面的正则表达式，匹配对象只能告诉我们模式在字符串中的起始和结束位置：

```
In [173]: m = regex.search(text)

In [174]: m
Out[174]: <re.Match object; span=(5, 20), match='dave@google.com'>

In [175]: text[m.start():m.end()]
Out[175]: 'dave@google.com'
```

`regex.match` 返回 `None`，因为它只在模式出现在字符串开头时才匹配：

```
In [176]: print(regex.match(text))
None
```

类似地，`sub` 将返回一个新字符串，其中模式的出现被替换为新字符串：

```
In [177]: print(regex.sub("REDACTED", text))
Dave REDACTED
Steve REDACTED
Rob REDACTED
Ryan REDACTED
```

假设你想找到电子邮件地址，同时将每个地址分割成其三个组成部分：用户名、域名和域名后缀。为此，请在模式的各部分周围加上括号以进行分割：

```
In [178]: pattern = r"([A-Z0-9._%+-]+)@([A-Z0-9.-]+)\.([A-Z]{2,4})"

In [179]: regex = re.compile(pattern, flags=re.IGNORECASE)
```

这个修改后的正则表达式产生的匹配对象通过其 `groups` 方法返回模式组件的元组：

```
In [180]: m = regex.match("wesm@bright.net")

In [181]: m.groups()
Out[181]: ('wesm', 'bright', 'net')
```

当模式有分组时，`findall` 返回一个元组列表：

```
In [182]: regex.findall(text)
Out[182]: 
[('dave', 'google', 'com'),
 ('steve', 'gmail', 'com'),
 ('rob', 'gmail', 'com'),
 ('ryan', 'yahoo', 'com')]
```

`sub` 也可以使用特殊符号（如 `\1` 和 `\2`）访问每个匹配中的分组。符号 `\1` 对应于第一个匹配的分组，`\2` 对应于第二个，依此类推：

```
In [183]: print(regex.sub(r"Username: \1, Domain: \2, Suffix: \3", text))
Dave Username: dave, Domain: google, Suffix: com
Steve Username: steve, Domain: gmail, Suffix: com
Rob Username: rob, Domain: gmail, Suffix: com
Ryan Username: ryan, Domain: yahoo, Suffix: com
```

Python 中的正则表达式还有更多内容，其中大部分超出了本书的范围。表 7-5 提供了简要总结。

#### 表 7-5. 正则表达式方法

| 方法 | 描述 |
| --- | --- |
| `findall` | 返回字符串中所有非重叠匹配模式的列表 |
| `finditer` | 类似于 `findall`，但返回一个迭代器 |
| `match` | 在字符串开头匹配模式，并可选择将模式组件分割成组；如果模式匹配，则返回匹配对象，否则返回 `None` |
| `search` | 扫描字符串以查找与模式匹配的内容，如果找到则返回匹配对象；与 `match` 不同，匹配可以出现在字符串中的任何位置，而不仅仅是开头 |
| `split` | 在模式的每次出现处将字符串分割成片段 |
| `sub, subn` | 将字符串中模式的所有（`sub`）或前 `n` 次（`subn`）出现替换为替换表达式；在替换字符串中使用符号 `\1, \2, ...` 来引用匹配组元素 |

### pandas 中的字符串函数

清理混乱的数据集以进行分析通常需要大量的字符串操作。更复杂的是，包含字符串的列有时会有缺失数据：

```
In [184]: data = {"Dave": "dave@google.com", "Steve": "steve@gmail.com",
   .....:         "Rob": "rob@gmail.com", "Wes": np.nan}

In [185]: data = pd.Series(data)

In [186]: data
Out[186]: 
Dave     dave@google.com
Steve    steve@gmail.com
Rob        rob@gmail.com
Wes                  NaN
dtype: object

In [187]: data.isna()
Out[187]: 
Dave     False
Steve    False
Rob      False
Wes       True
dtype: bool
```

可以使用 `data.map` 将字符串和正则表达式方法应用于每个值（传递一个 `lambda` 或其他函数），但它在 NA（空）值上会失败。为了应对这种情况，Series 具有用于字符串操作的数组导向方法，这些方法会跳过并传播 NA 值。这些方法通过 Series 的 `str` 属性访问；例如，我们可以使用 `str.contains` 检查每个电子邮件地址是否包含 `"gmail"`：

```
In [188]: data.str.contains("gmail")
Out[188]: 
Dave     False
Steve     True
Rob       True
Wes        NaN
dtype: object
```

请注意，此操作的结果具有 `object` 数据类型。pandas 有*扩展类型*，可以对字符串、整数和布尔数据进行专门处理，直到最近，在处理缺失数据时还有一些粗糙之处：

```
In [189]: data_as_string_ext = data.astype('string')

In [190]: data_as_string_ext
Out[190]: 
Dave     dave@google.com
Steve    steve@gmail.com
Rob        rob@gmail.com
Wes                 <NA>
dtype: string

In [191]: data_as_string_ext.str.contains("gmail")
Out[191]: 
Dave     False
Steve     True
Rob       True
Wes       <NA>
dtype: boolean
```

扩展类型在第 7.3 节“扩展数据类型”中有更详细的讨论。



正则表达式也可以使用，并且可以配合任何`re`选项，例如`IGNORECASE`：

```
In [192]: pattern = r"([A-Z0-9._%+-]+)@([A-Z0-9.-]+)\.([A-Z]{2,4})"

In [193]: data.str.findall(pattern, flags=re.IGNORECASE)
Out[193]: 
Dave     [(dave, google, com)]
Steve    [(steve, gmail, com)]
Rob        [(rob, gmail, com)]
Wes                        NaN
dtype: object
```

有几种方法可以进行向量化的元素检索。可以使用`str.get`或对`str`属性进行索引：

```
In [194]: matches = data.str.findall(pattern, flags=re.IGNORECASE).str[0]

In [195]: matches
Out[195]: 
Dave     (dave, google, com)
Steve    (steve, gmail, com)
Rob        (rob, gmail, com)
Wes                      NaN
dtype: object

In [196]: matches.str.get(1)
Out[196]: 
Dave     google
Steve     gmail
Rob       gmail
Wes         NaN
dtype: object
```

你可以使用类似的语法对字符串进行切片：

```
In [197]: data.str[:5]
Out[197]: 
Dave     dave@
Steve    steve
Rob      rob@g
Wes        NaN
dtype: object
```

`str.extract`方法将返回正则表达式的捕获组，结果为一个 DataFrame：

```
In [198]: data.str.extract(pattern, flags=re.IGNORECASE)
Out[198]: 
           0       1    2
Dave    dave  google  com
Steve  steve   gmail  com
Rob      rob   gmail  com
Wes      NaN     NaN  NaN
```

更多 pandas 字符串方法，请参阅表 7-6。

表 7-6. Series 字符串方法部分列表

| 方法 | 描述 |
| --- | --- |
| `cat` | 按元素连接字符串，可指定分隔符 |
| `contains` | 如果每个字符串包含模式/正则表达式，则返回布尔数组 |
| `count` | 计算模式出现的次数 |
| `extract` | 使用带分组的正则表达式从字符串 Series 中提取一个或多个字符串；结果将是一个 DataFrame，每个分组对应一列 |
| `endswith` | 等价于对每个元素执行`x.endswith(pattern)` |
| `startswith` | 等价于对每个元素执行`x.startswith(pattern)` |
| `findall` | 计算每个字符串中模式/正则表达式所有出现的列表 |
| `get` | 索引每个元素（检索第*i*个元素） |
| `isalnum` | 等价于内置函数`str.alnum` |
| `isalpha` | 等价于内置函数`str.isalpha` |
| `isdecimal` | 等价于内置函数`str.isdecimal` |
| `isdigit` | 等价于内置函数`str.isdigit` |
| `islower` | 等价于内置函数`str.islower` |
| `isnumeric` | 等价于内置函数`str.isnumeric` |
| `isupper` | 等价于内置函数`str.isupper` |
| `join` | 使用传入的分隔符连接 Series 中每个元素的字符串 |
| `len` | 计算每个字符串的长度 |
| `lower, upper` | 转换大小写；等价于对每个元素执行`x.lower()`或`x.upper()` |
| `match` | 对每个元素使用传入的正则表达式执行`re.match`，返回是否匹配的`True`或`False` |
| `pad` | 在字符串的左侧、右侧或两侧添加空白 |
| `center` | 等价于`pad(side="both")` |
| `repeat` | 重复值（例如，`s.str.repeat(3)`等价于对每个字符串执行`x * 3`） |
| `replace` | 将模式/正则表达式的出现替换为其他字符串 |
| `slice` | 切片 Series 中的每个字符串 |
| `split` | 按分隔符或正则表达式分割字符串 |
| `strip` | 修剪两侧的空白，包括换行符 |
| `rstrip` | 修剪右侧的空白 |
| `lstrip` | 修剪左侧的空白 |

## 7.5 分类数据

本节介绍 pandas 的`Categorical`类型。我将展示如何通过使用它在某些 pandas 操作中获得更好的性能和内存使用。我还介绍了一些可能有助于在统计和机器学习应用中使用分类数据的工具。

### 背景与动机

通常，表中的一列可能包含较小的一组不同值的重复实例。我们已经见过像`unique`和`value_counts`这样的函数，它们使我们能够分别从数组中提取不同值并计算它们的频率：

```
In [199]: values = pd.Series(['apple', 'orange', 'apple',
   .....:                     'apple'] * 2)

In [200]: values
Out[200]: 
0     apple
1    orange
2     apple
3     apple
4     apple
5    orange
6     apple
7     apple
dtype: object

In [201]: pd.unique(values)
Out[201]: array(['apple', 'orange'], dtype=object)

In [202]: pd.value_counts(values)
Out[202]: 
apple     6
orange    2
dtype: int64
```

许多数据系统（用于数据仓库、统计计算或其他用途）已经开发了专门的方法来表示具有重复值的数据，以实现更高效的存储和计算。在数据仓库中，最佳实践是使用所谓的*维度表*，其中包含不同的值，并将主要观测值存储为引用维度表的整数键：

```
In [203]: values = pd.Series([0, 1, 0, 0] * 2)

In [204]: dim = pd.Series(['apple', 'orange'])

In [205]: values
Out[205]: 
0    0
1    1
2    0
3    0
4    0
5    1
6    0
7    0
dtype: int64

In [206]: dim
Out[206]: 
0     apple
1    orange
dtype: object
```

我们可以使用`take`方法恢复原始的字符串 Series：

```
In [207]: dim.take(values)
Out[207]: 
0     apple
1    orange
0     apple
0     apple
0     apple
1    orange
0     apple
0     apple
dtype: object
```

这种整数表示法称为*分类*或*字典编码*表示。不同值的数组可以称为数据的*类别*、*字典*或*级别*。在本书中，我们将使用术语*分类*和*类别*。引用类别的整数值称为*类别代码*或简称*代码*。

分类表示在进行分析时可以带来显著的性能改进。你还可以对类别进行转换，同时保持代码不变。一些可以以相对较低成本进行的示例转换包括：

*   重命名类别

*   在不改变现有类别顺序或位置的情况下添加新类别

### pandas 中的分类扩展类型

pandas 有一个特殊的`Categorical`扩展类型，用于保存使用基于整数的分类表示或*编码*的数据。这是一种流行的数据压缩技术，适用于具有许多相似值重复出现的数据，可以提供显著更快的性能和更低的内存使用，特别是对于字符串数据。

让我们考虑之前的示例 Series：

```
In [208]: fruits = ['apple', 'orange', 'apple', 'apple'] * 2

In [209]: N = len(fruits)

In [210]: rng = np.random.default_rng(seed=12345)

In [211]: df = pd.DataFrame({'fruit': fruits,
   .....:                    'basket_id': np.arange(N),
   .....:                    'count': rng.integers(3, 15, size=N),
   .....:                    'weight': rng.uniform(0, 4, size=N)},
   .....:                   columns=['basket_id', 'fruit', 'count', 'weight'])

In [212]: df
Out[212]: 
   basket_id   fruit  count    weight
0          0   apple     11  1.564438
1          1  orange      5  1.331256
2          2   apple     12  2.393235
3          3   apple      6  0.746937
4          4   apple      5  2.691024
5          5  orange     12  3.767211
6          6   apple     10  0.992983
7          7   apple     11  3.795525
```

这里，`df['fruit']`是一个 Python 字符串对象数组。我们可以通过调用以下命令将其转换为分类类型：

```
In [213]: fruit_cat = df['fruit'].astype('category')

In [214]: fruit_cat
Out[214]: 
0     apple
1    orange
2     apple
3     apple
4     apple
5    orange
6     apple
7     apple
Name: fruit, dtype: category
Categories (2, object): ['apple', 'orange']
```

`fruit_cat`的值现在是`pandas.Categorical`的实例，你可以通过`.array`属性访问它：

```
In [215]: c = fruit_cat.array

In [216]: type(c)
Out[216]: pandas.core.arrays.categorical.Categorical
```



`Categorical` 对象具有 `categories` 和 `codes` 属性：

```
In [217]: c.categories
Out[217]: Index(['apple', 'orange'], dtype='object')

In [218]: c.codes
Out[218]: array([0, 1, 0, 0, 0, 1, 0, 0], dtype=int8)
```

使用 `cat` 访问器可以更方便地访问这些属性，这将在后面的 "Categorical 方法" 中解释。

一个获取编码与类别之间映射关系的实用技巧是：

```
In [219]: dict(enumerate(c.categories))
Out[219]: {0: 'apple', 1: 'orange'}
```

你可以通过赋值转换后的结果，将 DataFrame 的列转换为分类类型：

```
In [220]: df['fruit'] = df['fruit'].astype('category')

In [221]: df["fruit"]
Out[221]: 
0     apple
1    orange
2     apple
3     apple
4     apple
5    orange
6     apple
7     apple
Name: fruit, dtype: category
Categories (2, object): ['apple', 'orange']
```

你也可以直接从其他类型的 Python 序列创建 `pandas.Categorical`：

```
In [222]: my_categories = pd.Categorical(['foo', 'bar', 'baz', 'foo', 'bar'])

In [223]: my_categories
Out[223]: 
['foo', 'bar', 'baz', 'foo', 'bar']
Categories (3, object): ['bar', 'baz', 'foo']
```

如果你从其他来源获得了分类编码数据，可以使用备选的 `from_codes` 构造函数：

```
In [224]: categories = ['foo', 'bar', 'baz']

In [225]: codes = [0, 1, 2, 0, 0, 1]

In [226]: my_cats_2 = pd.Categorical.from_codes(codes, categories)

In [227]: my_cats_2
Out[227]: 
['foo', 'bar', 'baz', 'foo', 'foo', 'bar']
Categories (3, object): ['foo', 'bar', 'baz']
```

除非明确指定，否则分类转换假定类别没有特定的排序。因此，`categories` 数组的顺序可能因输入数据的顺序而异。使用 `from_codes` 或任何其他构造函数时，你可以指明类别具有有意义的排序：

```
In [228]: ordered_cat = pd.Categorical.from_codes(codes, categories,
   .....:                                         ordered=True)

In [229]: ordered_cat
Out[229]: 
['foo', 'bar', 'baz', 'foo', 'foo', 'bar']
Categories (3, object): ['foo' < 'bar' < 'baz']
```

输出 `[foo < bar < baz]` 表示在排序中 `'foo'` 排在 `'bar'` 之前，依此类推。无序的分类实例可以通过 `as_ordered` 变为有序：

```
In [230]: my_cats_2.as_ordered()
Out[230]: 
['foo', 'bar', 'baz', 'foo', 'foo', 'bar']
Categories (3, object): ['foo' < 'bar' < 'baz']
```

最后一点说明，分类数据不必是字符串，尽管我只展示了字符串示例。分类数组可以由任何不可变的值类型组成。

### 分类数据的计算

在 pandas 中使用 `Categorical` 与使用非编码版本（如字符串数组）相比，通常行为方式相同。pandas 的某些部分，如 `groupby` 函数，在处理分类数据时性能更好。还有一些函数可以利用 `ordered` 标志。

让我们考虑一些随机数值数据，并使用 `pandas.qcut` 分箱函数。该函数返回 `pandas.Categorical`；我们在本书前面使用过 `pandas.cut`，但略过了分类数据工作原理的细节：

```
In [231]: rng = np.random.default_rng(seed=12345)

In [232]: draws = rng.standard_normal(1000)

In [233]: draws[:5]
Out[233]: array([-1.4238,  1.2637, -0.8707, -0.2592, -0.0753])
```

让我们计算这些数据的四分位数分箱，并提取一些统计信息：

```
In [234]: bins = pd.qcut(draws, 4)

In [235]: bins
Out[235]: 
[(-3.121, -0.675], (0.687, 3.211], (-3.121, -0.675], (-0.675, 0.0134], (-0.675, 0
.0134], ..., (0.0134, 0.687], (0.0134, 0.687], (-0.675, 0.0134], (0.0134, 0.687],
 (-0.675, 0.0134]]
Length: 1000
Categories (4, interval[float64, right]): [(-3.121, -0.675] < (-0.675, 0.0134] < 
(0.0134, 0.687] <
                                           (0.687, 3.211]]
```

虽然有用，但精确的样本四分位数对于生成报告可能不如四分位数名称有用。我们可以通过 `qcut` 的 `labels` 参数来实现这一点：

```
In [236]: bins = pd.qcut(draws, 4, labels=['Q1', 'Q2', 'Q3', 'Q4'])

In [237]: bins
Out[237]: 
['Q1', 'Q4', 'Q1', 'Q2', 'Q2', ..., 'Q3', 'Q3', 'Q2', 'Q3', 'Q2']
Length: 1000
Categories (4, object): ['Q1' < 'Q2' < 'Q3' < 'Q4']

In [238]: bins.codes[:10]
Out[238]: array([0, 3, 0, 1, 1, 0, 0, 2, 2, 0], dtype=int8)
```

带标签的 `bins` 分类不包含数据中分箱边界的信息，因此我们可以使用 `groupby` 来提取一些汇总统计信息：

```
In [239]: bins = pd.Series(bins, name='quartile')

In [240]: results = (pd.Series(draws)
   .....:            .groupby(bins)
   .....:            .agg(['count', 'min', 'max'])
   .....:            .reset_index())

In [241]: results
Out[241]: 
  quartile  count       min       max
0       Q1    250 -3.119609 -0.678494
1       Q2    250 -0.673305  0.008009
2       Q3    250  0.018753  0.686183
3       Q4    250  0.688282  3.211418
```

结果中的 `'quartile'` 列保留了来自 `bins` 的原始分类信息，包括排序：

```
In [242]: results['quartile']
Out[242]: 
0    Q1
1    Q2
2    Q3
3    Q4
Name: quartile, dtype: category
Categories (4, object): ['Q1' < 'Q2' < 'Q3' < 'Q4']
```

#### 使用分类数据获得更好的性能

在本节开头，我提到分类类型可以提高性能和内存使用效率，所以让我们看一些例子。考虑一个包含 1000 万个元素和少量不同类别的 Series：

```
In [243]: N = 10_000_000

In [244]: labels = pd.Series(['foo', 'bar', 'baz', 'qux'] * (N // 4))
```

现在我们将 `labels` 转换为分类类型：

```
In [245]: categories = labels.astype('category')
```

现在我们注意到 `labels` 比 `categories` 使用了显著更多的内存：

```
In [246]: labels.memory_usage(deep=True)
Out[246]: 600000128

In [247]: categories.memory_usage(deep=True)
Out[247]: 10000540
```

当然，转换为分类类型并非没有成本，但这是一次性的开销：

```
In [248]: %time _ = labels.astype('category')
CPU times: user 469 ms, sys: 106 ms, total: 574 ms
Wall time: 577 ms
```

GroupBy 操作在使用分类数据时可以显著更快，因为底层算法使用基于整数的编码数组而不是字符串数组。这里我们比较 `value_counts()` 的性能，它内部使用了 GroupBy 机制：

```
In [249]: %timeit labels.value_counts()
840 ms +- 10.9 ms per loop (mean +- std. dev. of 7 runs, 1 loop each)

In [250]: %timeit categories.value_counts()
30.1 ms +- 549 us per loop (mean +- std. dev. of 7 runs, 10 loops each)
```

### Categorical 方法

包含分类数据的 Series 具有几个特殊方法，类似于 `Series.str` 专用的字符串方法。这还提供了对类别和编码的便捷访问。考虑这个 Series：

```
In [251]: s = pd.Series(['a', 'b', 'c', 'd'] * 2)

In [252]: cat_s = s.astype('category')

In [253]: cat_s
Out[253]: 
0    a
1    b
2    c
3    d
4    a
5    b
6    c
7    d
dtype: category
Categories (4, object): ['a', 'b', 'c', 'd']
```

特殊的 *访问器* 属性 `cat` 提供了对分类方法的访问：

```
In [254]: cat_s.cat.codes
Out[254]: 
0    0
1    1
2    2
3    3
4    0
5    1
6    2
7    3
dtype: int8

In [255]: cat_s.cat.categories
Out[255]: Index(['a', 'b', 'c', 'd'], dtype='object')
```

假设我们知道该数据的实际类别集合超出了数据中观察到的四个值。我们可以使用 `set_categories` 方法来更改它们：

```
In [256]: actual_categories = ['a', 'b', 'c', 'd', 'e']

In [257]: cat_s2 = cat_s.cat.set_categories(actual_categories)

In [258]: cat_s2
Out[258]: 
0    a
1    b
2    c
3    d
4    a
5    b
6    c
7    d
dtype: category
Categories (5, object): ['a', 'b', 'c', 'd', 'e']
```



虽然数据本身看似未变，但新类别将体现在使用它们的操作中。例如，`value_counts` 会尊重类别（如果存在）：

```
In [259]: cat_s.value_counts()
Out[259]: 
a    2
b    2
c    2
d    2
dtype: int64

In [260]: cat_s2.value_counts()
Out[260]: 
a    2
b    2
c    2
d    2
e    0
dtype: int64
```

在大型数据集中，类别型数据常被用作节省内存和提升性能的便捷工具。当你筛选一个大型 DataFrame 或 Series 后，许多类别可能不再出现在数据中。为解决此问题，我们可以使用 `remove_unused_categories` 方法来修剪未观察到的类别：

```
In [261]: cat_s3 = cat_s[cat_s.isin(['a', 'b'])]

In [262]: cat_s3
Out[262]: 
0    a
1    b
4    a
5    b
dtype: category
Categories (4, object): ['a', 'b', 'c', 'd']

In [263]: cat_s3.cat.remove_unused_categories()
Out[263]: 
0    a
1    b
4    a
5    b
dtype: category
Categories (2, object): ['a', 'b']
```

有关可用类别方法的列表，请参阅 表 7-7。

表 7-7. pandas 中 Series 的类别方法

| 方法 | 描述 |
| --- | --- |
| `add_categories` | 在现有类别末尾追加新的（未使用的）类别 |
| `as_ordered` | 使类别有序 |
| `as_unordered` | 使类别无序 |
| `remove_categories` | 移除类别，将任何被移除的值设置为 null |
| `remove_unused_categories` | 移除数据中未出现的任何类别值 |
| `rename_categories` | 用指定的新类别名称集合替换类别；不能更改类别数量 |
| `reorder_categories` | 行为类似于 `rename_categories`，但也可以更改结果使其具有有序类别 |
| `set_categories` | 用指定的新类别集合替换类别；可以添加或移除类别 |

#### 为建模创建哑变量

当你使用统计或机器学习工具时，通常会将类别数据转换为 *哑变量*，也称为 *独热* 编码。这涉及创建一个 DataFrame，其中每个不同类别对应一列；这些列在给定类别出现时包含 1，否则为 0。

考虑前面的例子：

```
In [264]: cat_s = pd.Series(['a', 'b', 'c', 'd'] * 2, dtype='category')
```

如本章前面所述，`pandas.get_dummies` 函数将此一维类别数据转换为包含哑变量的 DataFrame：

```
In [265]: pd.get_dummies(cat_s)
Out[265]: 
   a  b  c  d
0  1  0  0  0
1  0  1  0  0
2  0  0  1  0
3  0  0  0  1
4  1  0  0  0
5  0  1  0  0
6  0  0  1  0
7  0  0  0  1
```

## 7.6 结论

有效的数据准备可以显著提高生产力，使你能够花更多时间分析数据，而减少准备数据的时间。我们在本章中探讨了许多工具，但这里的介绍绝非全面。在下一章中，我们将探讨 pandas 的连接和分组功能。

# 第 8 章 数据整理：连接、合并与重塑

在许多应用中，数据可能分散在多个文件或数据库中，或者以不便分析的形式排列。本章重点介绍帮助合并、连接和重新排列数据的工具。

首先，我介绍了 pandas 中 *层次化索引* 的概念，它在一些操作中被广泛使用。然后，我深入探讨了具体的数据操作。你可以在 第 13 章 中看到这些工具的各种应用实例。

## 8.1 层次化索引

*层次化索引* 是 pandas 的一个重要特性，它允许你在轴上拥有多个（两个或更多）索引 *级别*。另一种理解方式是，它提供了一种以低维形式处理高维数据的方法。让我们从一个简单的例子开始：创建一个以列表（或数组）列表作为索引的 Series：

```
In [11]: data = pd.Series(np.random.uniform(size=9),
   ....:                  index=[["a", "a", "a", "b", "b", "c", "c", "d", "d"],
   ....:                         [1, 2, 3, 1, 3, 1, 2, 2, 3]])

In [12]: data
Out[12]: 
a  1    0.929616
   2    0.316376
   3    0.183919
b  1    0.204560
   3    0.567725
c  1    0.595545
   2    0.964515
d  2    0.653177
   3    0.748907
dtype: float64
```

你看到的是一个以 `MultiIndex` 作为索引的 Series 的美化视图。索引显示中的“空隙”意味着“使用正上方的标签”：

```
In [13]: data.index
Out[13]: 
MultiIndex([('a', 1),
            ('a', 2),
            ('a', 3),
            ('b', 1),
            ('b', 3),
            ('c', 1),
            ('c', 2),
            ('d', 2),
            ('d', 3)],
           )
```

对于具有层次化索引的对象，可以进行所谓的 *部分* 索引，使你能够简洁地选择数据的子集：

```
In [14]: data["b"]
Out[14]: 
1    0.204560
3    0.567725
dtype: float64

In [15]: data["b":"c"]
Out[15]: 
b  1    0.204560
   3    0.567725
c  1    0.595545
   2    0.964515
dtype: float64

In [16]: data.loc[["b", "d"]]
Out[16]: 
b  1    0.204560
   3    0.567725
d  2    0.653177
   3    0.748907
dtype: float64
```

甚至可以从“内部”级别进行选择。这里我从第二个索引级别中选择所有值为 `2` 的值：

```
In [17]: data.loc[:, 2]
Out[17]: 
a    0.316376
c    0.964515
d    0.653177
dtype: float64
```

层次化索引在重塑数据和基于分组的操作（如形成数据透视表）中扮演着重要角色。例如，你可以使用其 `unstack` 方法将此数据重新排列为 DataFrame：

```
In [18]: data.unstack()
Out[18]: 
          1         2         3
a  0.929616  0.316376  0.183919
b  0.204560       NaN  0.567725
c  0.595545  0.964515       NaN
d       NaN  0.653177  0.748907
```

`unstack` 的逆操作是 `stack`：

```
In [19]: data.unstack().stack()
Out[19]: 
a  1    0.929616
   2    0.316376
   3    0.183919
b  1    0.204560
   3    0.567725
c  1    0.595545
   2    0.964515
d  2    0.653177
   3    0.748907
dtype: float64
```

`stack` 和 `unstack` 将在后面的 第 8.3 节，“重塑和透视” 中更详细地探讨。

对于 DataFrame，任一轴都可以具有层次化索引：

```
In [20]: frame = pd.DataFrame(np.arange(12).reshape((4, 3)),
   ....:                      index=[["a", "a", "b", "b"], [1, 2, 1, 2]],
   ....:                      columns=[["Ohio", "Ohio", "Colorado"],
   ....:                               ["Green", "Red", "Green"]])

In [21]: frame
Out[21]: 
     Ohio     Colorado
    Green Red    Green
a 1     0   1        2
  2     3   4        5
b 1     6   7        8
  2     9  10       11
```

层次化级别可以有名称（作为字符串或任何 Python 对象）。如果这样，它们将显示在控制台输出中：

```
In [22]: frame.index.names = ["key1", "key2"]

In [23]: frame.columns.names = ["state", "color"]

In [24]: frame
Out[24]: 
state      Ohio     Colorado
color     Green Red    Green
key1 key2                   
a    1        0   1        2
     2        3   4        5
b    1        6   7        8
     2        9  10       11
```

这些名称取代了 `name` 属性，后者仅用于单级索引。

> **注意**
> 请注意，索引名称 `"state"` 和 `"color"` 不是行标签（`frame.index` 值）的一部分。

你可以通过访问其 `nlevels` 属性来查看索引有多少级别：

```
In [25]: frame.index.nlevels
Out[25]: 2
```

通过部分列索引，你同样可以选择列组：

```
In [26]: frame["Ohio"]
Out[26]: 
color      Green  Red
key1 key2            
a    1         0    1
     2         3    4
b    1         6    7
     2         9   10
```



一个 `MultiIndex` 可以单独创建后重复使用；前面 DataFrame 中带有层级名称的列也可以这样创建：

```python
pd.MultiIndex.from_arrays([["Ohio", "Ohio", "Colorado"],
                          ["Green", "Red", "Green"]],
                          names=["state", "color"])
```

### 重新排列和排序层级

有时你可能需要重新排列某个轴上层级的顺序，或者根据某个特定层级的值对数据进行排序。`swaplevel` 方法接受两个层级编号或名称，并返回一个层级互换后的新对象（但数据本身保持不变）：

```python
In [27]: frame.swaplevel("key1", "key2")
Out[27]: 
state      Ohio     Colorado
color     Green Red    Green
key2 key1                   
1    a        0   1        2
2    a        3   4        5
1    b        6   7        8
2    b        9  10       11
```

`sort_index` 默认使用所有索引层级按字典序对数据进行排序，但你可以通过传递 `level` 参数选择只使用单个层级或层级子集进行排序。例如：

```python
In [28]: frame.sort_index(level=1)
Out[28]: 
state      Ohio     Colorado
color     Green Red    Green
key1 key2                   
a    1        0   1        2
b    1        6   7        8
a    2        3   4        5
b    2        9  10       11

In [29]: frame.swaplevel(0, 1).sort_index(level=0)
Out[29]: 
state      Ohio     Colorado
color     Green Red    Green
key2 key1                   
1    a        0   1        2
     b        6   7        8
2    a        3   4        5
     b        9  10       11
```

**注意**

如果索引从最外层开始按字典序排序——即调用 `sort_index(level=0)` 或 `sort_index()` 的结果——那么在层次化索引对象上进行数据选择的性能会好得多。

### 按层级汇总统计

DataFrame 和 Series 上的许多描述性和汇总统计方法都有一个 `level` 选项，你可以在其中指定要在特定轴上按哪个层级进行聚合。考虑上面的 DataFrame；我们可以按行或列的层级进行聚合，如下所示：

```python
In [30]: frame.groupby(level="key2").sum()
Out[30]: 
state  Ohio     Colorado
color Green Red    Green
key2                    
1         6   8       10
2        12  14       16

In [31]: frame.groupby(level="color", axis="columns").sum()
Out[31]: 
color      Green  Red
key1 key2            
a    1         2    1
     2         8    4
b    1        14    7
     2        20   10
```

我们将在后面的第 10 章中更详细地讨论 `groupby`。

### 使用 DataFrame 的列进行索引

想要使用 DataFrame 中的一列或多列作为行索引是很常见的；或者，你可能希望将行索引移入 DataFrame 的列中。这是一个示例 DataFrame：

```python
In [32]: frame = pd.DataFrame({"a": range(7), "b": range(7, 0, -1),
   ....:                       "c": ["one", "one", "one", "two", "two",
   ....:                             "two", "two"],
   ....:                       "d": [0, 1, 2, 0, 1, 2, 3]})

In [33]: frame
Out[33]: 
   a  b    c  d
0  0  7  one  0
1  1  6  one  1
2  2  5  one  2
3  3  4  two  0
4  4  3  two  1
5  5  2  two  2
6  6  1  two  3
```

DataFrame 的 `set_index` 函数将使用其一列或多列作为索引来创建一个新的 DataFrame：

```python
In [34]: frame2 = frame.set_index(["c", "d"])

In [35]: frame2
Out[35]: 
       a  b
c   d      
one 0  0  7
    1  1  6
    2  2  5
two 0  3  4
    1  4  3
    2  5  2
    3  6  1
```

默认情况下，这些列会从 DataFrame 中移除，但你可以通过向 `set_index` 传递 `drop=False` 来保留它们：

```python
In [36]: frame.set_index(["c", "d"], drop=False)
Out[36]: 
       a  b    c  d
c   d              
one 0  0  7  one  0
    1  1  6  one  1
    2  2  5  one  2
two 0  3  4  two  0
    1  4  3  two  1
    2  5  2  two  2
    3  6  1  two  3
```

另一方面，`reset_index` 执行与 `set_index` 相反的操作；层次化索引层级被移入列中：

```python
In [37]: frame2.reset_index()
Out[37]: 
     c  d  a  b
0  one  0  0  7
1  one  1  1  6
2  one  2  2  5
3  two  0  3  4
4  two  1  4  3
5  two  2  5  2
6  two  3  6  1
```

## 8.2 合并和连接数据集

pandas 对象中包含的数据可以通过多种方式组合：

`pandas.merge`

根据一个或多个键连接 DataFrame 中的行。这对于使用 SQL 或其他关系型数据库的用户来说应该很熟悉，因为它实现了数据库的 *连接* 操作。

`pandas.concat`

沿某个轴将对象连接或“堆叠”在一起。

`combine_first`

将重叠的数据拼接在一起，用另一个对象的值填充一个对象中的缺失值。

我将分别讨论这些方法并给出一些示例。它们将在本书其余部分的示例中被使用。

### 数据库风格的 DataFrame 连接

*合并* 或 *连接* 操作通过使用一个或多个 *键* 链接行来组合数据集。这些操作在关系型数据库（例如基于 SQL 的数据库）中尤为重要。pandas 中的 `pandas.merge` 函数是在你的数据上使用这些算法的主要入口点。

让我们从一个简单的例子开始：

```python
In [38]: df1 = pd.DataFrame({"key": ["b", "b", "a", "c", "a", "a", "b"],
   ....:                     "data1": pd.Series(range(7), dtype="Int64")})

In [39]: df2 = pd.DataFrame({"key": ["a", "b", "d"],
   ....:                     "data2": pd.Series(range(3), dtype="Int64")})

In [40]: df1
Out[40]: 
  key  data1
0   b      0
1   b      1
2   a      2
3   c      3
4   a      4
5   a      5
6   b      6

In [41]: df2
Out[41]: 
  key  data2
0   a      0
1   b      1
2   d      2
```

这里我使用了 pandas 的 `Int64` 扩展类型，用于可空整数，这在第 7.3 节“扩展数据类型”中讨论过。

这是一个 *多对一* 连接的例子；`df1` 中的数据有多个标记为 `a` 和 `b` 的行，而 `df2` 中 `key` 列的每个值只有一行。使用这些对象调用 `pandas.merge`，我们得到：

```python
In [42]: pd.merge(df1, df2)
Out[42]: 
  key  data1  data2
0   b      0      1
1   b      1      1
2   b      6      1
3   a      2      0
4   a      4      0
5   a      5      0
```

注意我没有指定要连接哪一列。如果未指定该信息，`pandas.merge` 会使用重叠的列名作为键。不过，显式指定是一个好习惯：

```python
In [43]: pd.merge(df1, df2, on="key")
Out[43]: 
  key  data1  data2
0   b      0      1
1   b      1      1
2   b      6      1
3   a      2      0
4   a      4      0
5   a      5      0
```

通常，`pandas.merge` 操作中列的输出顺序是未指定的。

如果每个对象中的列名不同，你可以分别指定它们：

```python
In [44]: df3 = pd.DataFrame({"lkey": ["b", "b", "a", "c", "a", "a", "b"],
   ....:                     "data1": pd.Series(range(7), dtype="Int64")})

In [45]: df4 = pd.DataFrame({"rkey": ["a", "b", "d"],
   ....:                     "data2": pd.Series(range(3), dtype="Int64")})

In [46]: pd.merge(df3, df4, left_on="lkey", right_on="rkey")
Out[46]: 
  lkey  data1 rkey  data2
0    b      0    b      1
1    b      1    b      1
2    b      6    b      1
3    a      2    a      0
4    a      4    a      0
5    a      5    a      0
```

你可能注意到结果中缺少了 `"c"` 和 `"d"` 的值以及相关数据。默认情况下，`pandas.merge` 执行的是 `"inner"` 连接；结果中的键是两个表中都存在的交集或公共集合。其他可能的选项是 `"left"`、`"right"` 和 `"outer"`。外连接取键的并集，结合了应用左连接和右连接的效果：



```
In [47]: pd.merge(df1, df2, how="outer")
Out[47]: 
  key  data1  data2
0   b      0      1
1   b      1      1
2   b      6      1
3   a      2      0
4   a      4      0
5   a      5      0
6   c      3   <NA>
7   d   <NA>      2

In [48]: pd.merge(df3, df4, left_on="lkey", right_on="rkey", how="outer")
Out[48]: 
  lkey  data1 rkey  data2
0    b      0    b      1
1    b      1    b      1
2    b      6    b      1
3    a      2    a      0
4    a      4    a      0
5    a      5    a      0
6    c      3  NaN   <NA>
7  NaN   <NA>    d      2
```

在外连接中，左侧或右侧 DataFrame 对象中与另一个 DataFrame 的键不匹配的行，将在另一个 DataFrame 的列中显示 NA 值。

有关 `how` 选项的摘要，请参阅 表 8-1。

表 8-1. 使用 `how` 参数的不同连接类型

| 选项 | 行为 |
| --- | --- |
| `how="inner"` | 仅使用两个表中都观察到的键组合 |
| `how="left"` | 使用左侧表中找到的所有键组合 |
| `how="right"` | 使用右侧表中找到的所有键组合 |
| `how="outer"` | 使用两个表中观察到的所有键组合 |

*多对多*合并会形成匹配键的笛卡尔积。以下是一个示例：

```
In [49]: df1 = pd.DataFrame({"key": ["b", "b", "a", "c", "a", "b"],
   ....:                     "data1": pd.Series(range(6), dtype="Int64")})

In [50]: df2 = pd.DataFrame({"key": ["a", "b", "a", "b", "d"],
   ....:                     "data2": pd.Series(range(5), dtype="Int64")})

In [51]: df1
Out[51]: 
  key  data1
0   b      0
1   b      1
2   a      2
3   c      3
4   a      4
5   b      5

In [52]: df2
Out[52]: 
  key  data2
0   a      0
1   b      1
2   a      2
3   b      3
4   d      4

In [53]: pd.merge(df1, df2, on="key", how="left")
Out[53]: 
   key  data1  data2
0    b      0      1
1    b      0      3
2    b      1      1
3    b      1      3
4    a      2      0
5    a      2      2
6    c      3   <NA>
7    a      4      0
8    a      4      2
9    b      5      1
10   b      5      3
```

由于左侧 DataFrame 中有三行 `"b"`，右侧有两行，因此结果中有六行 `"b"`。传递给 `how` 关键字参数的连接方法仅影响结果中出现的不同键值：

```
In [54]: pd.merge(df1, df2, how="inner")
Out[54]: 
  key  data1  data2
0   b      0      1
1   b      0      3
2   b      1      1
3   b      1      3
4   b      5      1
5   b      5      3
6   a      2      0
7   a      2      2
8   a      4      0
9   a      4      2
```

要使用多个键进行合并，请传递一个列名列表：

```
In [55]: left = pd.DataFrame({"key1": ["foo", "foo", "bar"],
   ....:                      "key2": ["one", "two", "one"],
   ....:                      "lval": pd.Series([1, 2, 3], dtype='Int64')})

In [56]: right = pd.DataFrame({"key1": ["foo", "foo", "bar", "bar"],
   ....:                       "key2": ["one", "one", "one", "two"],
   ....:                       "rval": pd.Series([4, 5, 6, 7], dtype='Int64')})

In [57]: pd.merge(left, right, on=["key1", "key2"], how="outer")
Out[57]: 
  key1 key2  lval  rval
0  foo  one     1     4
1  foo  one     1     5
2  foo  two     2  <NA>
3  bar  one     3     6
4  bar  two  <NA>     7
```

要根据合并方法的选择来确定哪些键组合将出现在结果中，可以将多个键视为形成一个元组数组，用作单个连接键。

##### 注意

当你按列连接列时，传递的 DataFrame 对象上的索引将被丢弃。如果需要保留索引值，可以使用 `reset_index` 将索引附加到列中。

合并操作中需要考虑的最后一个问题是重叠列名的处理。例如：

```
In [58]: pd.merge(left, right, on="key1")
Out[58]: 
  key1 key2_x  lval key2_y  rval
0  foo    one     1    one     4
1  foo    one     1    one     5
2  foo    two     2    one     4
3  foo    two     2    one     5
4  bar    one     3    one     6
5  bar    one     3    two     7
```

虽然你可以手动处理重叠（有关重命名轴标签，请参阅 “重命名轴索引” 部分），但 `pandas.merge` 有一个 `suffixes` 选项，用于指定要附加到左侧和右侧 DataFrame 对象中重叠名称的字符串：

```
In [59]: pd.merge(left, right, on="key1", suffixes=("_left", "_right"))
Out[59]: 
  key1 key2_left  lval key2_right  rval
0  foo       one     1        one     4
1  foo       one     1        one     5
2  foo       two     2        one     4
3  foo       two     2        one     5
4  bar       one     3        one     6
5  bar       one     3        two     7
```

有关 `pandas.merge` 的参数参考，请参阅 表 8-2。下一节介绍使用 DataFrame 的行索引进行连接。

表 8-2. `pandas.merge` 函数参数

| 参数 | 描述 |
| --- | --- |
| `left` | 要在左侧合并的 DataFrame。 |
| `right` | 要在右侧合并的 DataFrame。 |
| `how` | 要应用的连接类型：`"inner"`、`"outer"`、`"left"` 或 `"right"` 之一；默认为 `"inner"`。 |
| `on` | 要连接的列名。必须在两个 DataFrame 对象中都找到。如果未指定且未给出其他连接键，将使用 `left` 和 `right` 中列名的交集作为连接键。 |
| `left_on` | `left` DataFrame 中要用作连接键的列。可以是单个列名或列名列表。 |
| `right_on` | 与 `left_on` 类似，用于 `right` DataFrame。 |
| `left_index` | 使用 `left` 中的行索引作为其连接键（如果是 `MultiIndex`，则为多个键）。 |
| `right_index` | 与 `left_index` 类似。 |
| `sort` | 按连接键对合并后的数据进行字典序排序；默认为 `False`。 |
| `suffixes` | 在列名重叠时附加的字符串值元组；默认为 `("_x", "_y")`（例如，如果两个 DataFrame 对象中都有 `"data"`，则在结果中将显示为 `"data_x"` 和 `"data_y"`）。 |
| `copy` | 如果为 `False`，则在某些特殊情况下避免将数据复制到结果数据结构中；默认情况下总是复制。 |
| `validate` | 验证合并是否为指定类型，是一对一、一对多还是多对多。有关选项的完整详细信息，请参阅文档字符串。 |
| `indicator` | 添加一个特殊列 `_merge`，指示每行的来源；值将为 `"left_only"`、`"right_only"` 或 `"both"`，具体取决于每行连接数据的来源。 |

### 按索引合并

在某些情况下，DataFrame 中的合并键将在其索引（行标签）中找到。在这种情况下，你可以传递 `left_index=True` 或 `right_index=True`（或两者）来指示应使用索引作为合并键：

```
In [60]: left1 = pd.DataFrame({"key": ["a", "b", "a", "a", "b", "c"],
   ....:                       "value": pd.Series(range(6), dtype="Int64")})

In [61]: right1 = pd.DataFrame({"group_val": [3.5, 7]}, index=["a", "b"])

In [62]: left1
Out[62]: 
  key  value
0   a      0
1   b      1
2   a      2
3   a      3
4   b      4
5   c      5

In [63]: right1
Out[63]: 
   group_val
a        3.5
b        7.0

In [64]: pd.merge(left1, right1, left_on="key", right_index=True)
Out[64]: 
  key  value  group_val
0   a      0        3.5
2   a      2        3.5
3   a      3        3.5
1   b      1        7.0
4   b      4        7.0
```

##### 注意

如果你仔细观察这里，你会看到 `left1` 的索引值已被保留，而在上面的其他示例中，输入 DataFrame 对象的索引被丢弃了。因为 `right1` 的索引是唯一的，所以这种“多对一”合并（使用默认的 `how="inner"` 方法）可以保留 `left1` 中对应于输出行的索引值。



由于默认的合并方法是连接键的交集，你可以改用外连接来形成它们的并集：

```
In [65]: pd.merge(left1, right1, left_on="key", right_index=True, how="outer")
Out[65]: 
  key  value  group_val
0   a      0        3.5
2   a      2        3.5
3   a      3        3.5
1   b      1        7.0
4   b      4        7.0
5   c      5        NaN
```

对于具有层次化索引的数据，情况更为复杂，因为基于索引的连接等同于多键合并：

```
In [66]: lefth = pd.DataFrame({"key1": ["Ohio", "Ohio", "Ohio",
   ....:                                "Nevada", "Nevada"],
   ....:                       "key2": [2000, 2001, 2002, 2001, 2002],
   ....:                       "data": pd.Series(range(5), dtype="Int64")})

In [67]: righth_index = pd.MultiIndex.from_arrays(
   ....:     [
   ....:         ["Nevada", "Nevada", "Ohio", "Ohio", "Ohio", "Ohio"],
   ....:         [2001, 2000, 2000, 2000, 2001, 2002]
   ....:     ]
   ....: )

In [68]: righth = pd.DataFrame({"event1": pd.Series([0, 2, 4, 6, 8, 10], dtype="Int64",
   ....:                                            index=righth_index),
   ....:                        "event2": pd.Series([1, 3, 5, 7, 9, 11], dtype="Int64",
   ....:                                            index=righth_index)})

In [69]: lefth
Out[69]: 
     key1  key2  data
0    Ohio  2000     0
1    Ohio  2001     1
2    Ohio  2002     2
3  Nevada  2001     3
4  Nevada  2002     4

In [70]: righth
Out[70]: 
             event1  event2
Nevada 2001       0       1
       2000       2       3
Ohio   2000       4       5
       2000       6       7
       2001       8       9
       2002      10      11
```

在这种情况下，你必须将多个要合并的列作为列表来指定（注意使用 `how="outer"` 时对重复索引值的处理）：

```
In [71]: pd.merge(lefth, righth, left_on=["key1", "key2"], right_index=True)
Out[71]: 
     key1  key2  data  event1  event2
0    Ohio  2000     0       4       5
0    Ohio  2000     0       6       7
1    Ohio  2001     1       8       9
2    Ohio  2002     2      10      11
3  Nevada  2001     3       0       1

In [72]: pd.merge(lefth, righth, left_on=["key1", "key2"],
   ....:          right_index=True, how="outer")
Out[72]: 
     key1  key2  data  event1  event2
0    Ohio  2000     0       4       5
0    Ohio  2000     0       6       7
1    Ohio  2001     1       8       9
2    Ohio  2002     2      10      11
3  Nevada  2001     3       0       1
4  Nevada  2002     4    <NA>    <NA>
4  Nevada  2000  <NA>       2       3
```

也可以使用合并双方的索引：

```
In [73]: left2 = pd.DataFrame([[1., 2.], [3., 4.], [5., 6.]],
   ....:                      index=["a", "c", "e"],
   ....:                      columns=["Ohio", "Nevada"]).astype("Int64")

In [74]: right2 = pd.DataFrame([[7., 8.], [9., 10.], [11., 12.], [13, 14]],
   ....:                       index=["b", "c", "d", "e"],
   ....:                       columns=["Missouri", "Alabama"]).astype("Int64")

In [75]: left2
Out[75]: 
   Ohio  Nevada
a     1       2
c     3       4
e     5       6

In [76]: right2
Out[76]: 
   Missouri  Alabama
b         7        8
c         9       10
d        11       12
e        13       14

In [77]: pd.merge(left2, right2, how="outer", left_index=True, right_index=True)
Out[77]: 
   Ohio  Nevada  Missouri  Alabama
a     1       2      <NA>     <NA>
b  <NA>    <NA>         7        8
c     3       4         9       10
d  <NA>    <NA>        11       12
e     5       6        13       14
```

`DataFrame` 有一个 `join` 实例方法，可以简化基于索引的合并。它也可以用来组合多个具有相同或相似索引但列不重叠的 `DataFrame` 对象。在前面的例子中，我们本可以这样写：

```
In [78]: left2.join(right2, how="outer")
Out[78]: 
   Ohio  Nevada  Missouri  Alabama
a     1       2      <NA>     <NA>
b  <NA>    <NA>         7        8
c     3       4         9       10
d  <NA>    <NA>        11       12
e     5       6        13       14
```

与 `pandas.merge` 相比，`DataFrame` 的 `join` 方法默认在连接键上执行左连接。它还支持将传入的 `DataFrame` 的索引连接到调用 `DataFrame` 的某一列上：

```
In [79]: left1.join(right1, on="key")
Out[79]: 
  key  value  group_val
0   a      0        3.5
1   b      1        7.0
2   a      2        3.5
3   a      3        3.5
4   b      4        7.0
5   c      5        NaN
```

你可以将此方法理解为将数据“连接到”调用其 `join` 方法的对象中。

最后，对于简单的索引对索引合并，你可以将 `DataFrame` 列表传递给 `join`，作为使用下一节将描述的更通用的 `pandas.concat` 函数的替代方案：

```
In [80]: another = pd.DataFrame([[7., 8.], [9., 10.], [11., 12.], [16., 17.]],
   ....:                        index=["a", "c", "e", "f"],
   ....:                        columns=["New York", "Oregon"])

In [81]: another
Out[81]: 
   New York  Oregon
a       7.0     8.0
c       9.0    10.0
e      11.0    12.0
f      16.0    17.0

In [82]: left2.join([right2, another])
Out[82]: 
   Ohio  Nevada  Missouri  Alabama  New York  Oregon
a     1       2      <NA>     <NA>       7.0     8.0
c     3       4         9       10       9.0    10.0
e     5       6        13       14      11.0    12.0

In [83]: left2.join([right2, another], how="outer")
Out[83]: 
   Ohio  Nevada  Missouri  Alabama  New York  Oregon
a     1       2      <NA>     <NA>       7.0     8.0
c     3       4         9       10       9.0    10.0
e     5       6        13       14      11.0    12.0
b  <NA>    <NA>         7        8       NaN     NaN
d  <NA>    <NA>        11       12       NaN     NaN
f  <NA>    <NA>      <NA>     <NA>      16.0    17.0
```

### 沿轴连接

另一种数据组合操作通常被称为*连接*或*堆叠*。NumPy 的 `concatenate` 函数可以对 NumPy 数组执行此操作：

```
In [84]: arr = np.arange(12).reshape((3, 4))

In [85]: arr
Out[85]: 
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

In [86]: np.concatenate([arr, arr], axis=1)
Out[86]: 
array([[ 0,  1,  2,  3,  0,  1,  2,  3],
       [ 4,  5,  6,  7,  4,  5,  6,  7],
       [ 8,  9, 10, 11,  8,  9, 10, 11]])
```

在 pandas 对象（如 `Series` 和 `DataFrame`）的上下文中，带标签的轴使你能够进一步推广数组连接。特别是，你需要考虑一些额外的问题：

*   如果对象在其他轴上的索引不同，我们应该组合这些轴上的不同元素，还是只使用共同的值？

*   连接后的数据块是否需要在结果对象中可识别？

*   “连接轴”是否包含需要保留的数据？在许多情况下，`DataFrame` 中的默认整数标签最好在连接时丢弃。

pandas 中的 `concat` 函数提供了一种一致的方式来解决这些问题。我将给出一些例子来说明它是如何工作的。假设我们有三个索引不重叠的 `Series`：

```
In [87]: s1 = pd.Series([0, 1], index=["a", "b"], dtype="Int64")

In [88]: s2 = pd.Series([2, 3, 4], index=["c", "d", "e"], dtype="Int64")

In [89]: s3 = pd.Series([5, 6], index=["f", "g"], dtype="Int64")
```

将这些对象作为列表调用 `pandas.concat` 会将值和索引粘合在一起：

```
In [90]: s1
Out[90]: 
a    0
b    1
dtype: Int64

In [91]: s2
Out[91]: 
c    2
d    3
e    4
dtype: Int64

In [92]: s3
Out[92]: 
f    5
g    6
dtype: Int64

In [93]: pd.concat([s1, s2, s3])
Out[93]: 
a    0
b    1
c    2
d    3
e    4
f    5
g    6
dtype: Int64
```

默认情况下，`pandas.concat` 沿 `axis="index"` 工作，产生另一个 `Series`。如果你传递 `axis="columns"`，结果将是一个 `DataFrame`：



### 合并具有重叠索引的数据

还有一种数据合并情况，它既不能表示为合并（merge）操作，也不能表示为连接（concatenation）操作。你可能有两个数据集，它们的索引全部或部分重叠。作为一个启发性的例子，考虑 NumPy 的 `where` 函数，它执行了面向数组的 if-else 表达式等价操作：

```python
In [115]: a = pd.Series([np.nan, 2.5, 0.0, 3.5, 4.5, np.nan],
   .....:               index=["f", "e", "d", "c", "b", "a"])

In [116]: b = pd.Series([0., np.nan, 2., np.nan, np.nan, 5.],
   .....:               index=["a", "b", "c", "d", "e", "f"])

In [117]: a
Out[117]: 
f    NaN
e    2.5
d    0.0
c    3.5
b    4.5
a    NaN
dtype: float64

In [118]: b
Out[118]: 
a    0.0
b    NaN
c    2.0
d    NaN
e    NaN
f    5.0
dtype: float64

In [119]: np.where(pd.isna(a), b, a)
Out[119]: array([0\. , 2.5, 0\. , 3.5, 4.5, 5\. ])
```

这里，每当 `a` 中的值为空值时，就选择 `b` 中的值，否则选择 `a` 中的非空值。使用 `numpy.where` 不会检查索引标签是否对齐（甚至不要求对象长度相同），因此如果你想按索引对齐值，请使用 Series 的 `combine_first` 方法：

```python
In [120]: a.combine_first(b)
Out[120]: 
a    0.0
b    4.5
c    3.5
d    0.0
e    2.5
f    5.0
dtype: float64
```

对于 DataFrame，`combine_first` 逐列执行相同的操作，因此你可以将其视为用你传入对象的数据“修补”调用对象中的缺失数据：

```python
In [94]: pd.concat([s1, s2, s3], axis="columns")
Out[94]: 
      0     1     2
a     0  <NA>  <NA>
b     1  <NA>  <NA>
c  <NA>     2  <NA>
d  <NA>     3  <NA>
e  <NA>     4  <NA>
f  <NA>  <NA>     5
g  <NA>  <NA>     6
```

在这种情况下，另一个轴上没有重叠，如你所见，这是索引的并集（`"outer"` 连接）。你可以通过传递 `join="inner"` 来改为取交集：

```python
In [95]: s4 = pd.concat([s1, s3])

In [96]: s4
Out[96]: 
a    0
b    1
f    5
g    6
dtype: Int64

In [97]: pd.concat([s1, s4], axis="columns")
Out[97]: 
      0  1
a     0  0
b     1  1
f  <NA>  5
g  <NA>  6

In [98]: pd.concat([s1, s4], axis="columns", join="inner")
Out[98]: 
   0  1
a  0  0
b  1  1
```

在最后一个例子中，`"f"` 和 `"g"` 标签消失了，因为使用了 `join="inner"` 选项。

一个潜在的问题是，连接后的部分在结果中无法识别。假设你想在连接轴上创建一个层次化索引。为此，请使用 `keys` 参数：

```python
In [99]: result = pd.concat([s1, s1, s3], keys=["one", "two", "three"])

In [100]: result
Out[100]: 
one    a    0
       b    1
two    a    0
       b    1
three  f    5
       g    6
dtype: Int64

In [101]: result.unstack()
Out[101]: 
          a     b     f     g
one       0     1  <NA>  <NA>
two       0     1  <NA>  <NA>
three  <NA>  <NA>     5     6
```

在沿 `axis="columns"` 合并 Series 的情况下，`keys` 成为 DataFrame 的列标题：

```python
In [102]: pd.concat([s1, s2, s3], axis="columns", keys=["one", "two", "three"])
Out[102]: 
    one   two  three
a     0  <NA>   <NA>
b     1  <NA>   <NA>
c  <NA>     2   <NA>
d  <NA>     3   <NA>
e  <NA>     4   <NA>
f  <NA>  <NA>      5
g  <NA>  <NA>      6
```

同样的逻辑也适用于 DataFrame 对象：

```python
In [103]: df1 = pd.DataFrame(np.arange(6).reshape(3, 2), index=["a", "b", "c"],
   .....:                    columns=["one", "two"])

In [104]: df2 = pd.DataFrame(5 + np.arange(4).reshape(2, 2), index=["a", "c"],
   .....:                    columns=["three", "four"])

In [105]: df1
Out[105]: 
   one  two
a    0    1
b    2    3
c    4    5

In [106]: df2
Out[106]: 
   three  four
a      5     6
c      7     8

In [107]: pd.concat([df1, df2], axis="columns", keys=["level1", "level2"])
Out[107]: 
  level1     level2     
     one two  three four
a      0   1    5.0  6.0
b      2   3    NaN  NaN
c      4   5    7.0  8.0
```

这里 `keys` 参数用于创建一个层次化索引，其中第一级可用于标识每个连接的 DataFrame 对象。

如果你传递一个对象字典而不是列表，字典的键将用于 `keys` 选项：

```python
In [108]: pd.concat({"level1": df1, "level2": df2}, axis="columns")
Out[108]: 
  level1     level2     
     one two  three four
a      0   1    5.0  6.0
b      2   3    NaN  NaN
c      4   5    7.0  8.0
```

还有其他参数控制层次化索引的创建方式（参见 表 8-3）。例如，我们可以用 `names` 参数为创建的轴级别命名：

```python
In [109]: pd.concat([df1, df2], axis="columns", keys=["level1", "level2"],
   .....:           names=["upper", "lower"])
Out[109]: 
upper level1     level2     
lower    one two  three four
a          0   1    5.0  6.0
b          2   3    NaN  NaN
c          4   5    7.0  8.0
```

最后一个考虑因素涉及行索引不包含任何相关数据的 DataFrame：

```python
In [110]: df1 = pd.DataFrame(np.random.standard_normal((3, 4)),
   .....:                    columns=["a", "b", "c", "d"])

In [111]: df2 = pd.DataFrame(np.random.standard_normal((2, 3)),
   .....:                    columns=["b", "d", "a"])

In [112]: df1
Out[112]: 
          a         b         c         d
0  1.248804  0.774191 -0.319657 -0.624964
1  1.078814  0.544647  0.855588  1.343268
2 -0.267175  1.793095 -0.652929 -1.886837

In [113]: df2
Out[113]: 
          b         d         a
0  1.059626  0.644448 -0.007799
1 -0.449204  2.448963  0.667226
```

在这种情况下，你可以传递 `ignore_index=True`，它会丢弃每个 DataFrame 的索引，仅连接列中的数据，并分配一个新的默认索引：

```python
In [114]: pd.concat([df1, df2], ignore_index=True)
Out[114]: 
          a         b         c         d
0  1.248804  0.774191 -0.319657 -0.624964
1  1.078814  0.544647  0.855588  1.343268
2 -0.267175  1.793095 -0.652929 -1.886837
3 -0.007799  1.059626       NaN  0.644448
4  0.667226 -0.449204       NaN  2.448963
```

表 8-3 描述了 `pandas.concat` 函数的参数。

### 表 8-3. `pandas.concat` 函数参数

| 参数 | 描述 |
| --- | --- |
| `objs` | 要连接的 pandas 对象的列表或字典；这是唯一必需的参数 |
| `axis` | 沿哪个轴连接；默认为沿行连接（`axis="index"`） |
| `join` | `"inner"` 或 `"outer"`（默认为 `"outer"`）；是否沿其他轴取交集（inner）或并集（outer） |
| `keys` | 与被连接对象关联的值，沿连接轴形成层次化索引；可以是任意值的列表或数组、元组数组，或数组列表（如果在 `levels` 中传递了多级数组） |
| `levels` | 如果传递了 keys，则用作层次化索引级别或级别的特定索引 |
| `names` | 如果传递了 `keys` 和/或 `levels`，则为创建的层次化级别命名 |
| `verify_integrity` | 检查连接对象中的新轴是否存在重复项，如果存在则引发异常；默认（`False`）允许重复 |
| `ignore_index` | 不保留连接 `axis` 上的索引，而是生成一个新的 `range(total_length)` 索引 |




```
In [121]: df1 = pd.DataFrame({"a": [1., np.nan, 5., np.nan],
   .....:                     "b": [np.nan, 2., np.nan, 6.],
   .....:                     "c": range(2, 18, 4)})

In [122]: df2 = pd.DataFrame({"a": [5., 4., np.nan, 3., 7.],
   .....:                     "b": [np.nan, 3., 4., 6., 8.]})

In [123]: df1
Out[123]: 
     a    b   c
0  1.0  NaN   2
1  NaN  2.0   6
2  5.0  NaN  10
3  NaN  6.0  14

In [124]: df2
Out[124]: 
     a    b
0  5.0  NaN
1  4.0  3.0
2  NaN  4.0
3  3.0  6.0
4  7.0  8.0

In [125]: df1.combine_first(df2)
Out[125]: 
     a    b     c
0  1.0  NaN   2.0
1  4.0  2.0   6.0
2  5.0  4.0  10.0
3  3.0  6.0  14.0
4  7.0  8.0   NaN
```

`combine_first` 方法与 DataFrame 对象一起使用时，输出结果将包含所有列名的并集。

## 8.3 重塑与透视

有许多基本操作可用于重新排列表格数据。这些操作被称为*重塑*或*透视*操作。

### 使用层次索引进行重塑

层次索引提供了一种一致的方式来重新排列 DataFrame 中的数据。主要有两个操作：

`stack`

此操作将数据中的列“旋转”或透视到行中。

`unstack`

此操作将行透视到列中。

我将通过一系列示例来说明这些操作。考虑一个具有字符串数组作为行和列索引的小型 DataFrame：

```
In [126]: data = pd.DataFrame(np.arange(6).reshape((2, 3)),
   .....:                     index=pd.Index(["Ohio", "Colorado"], name="state"),
   .....:                     columns=pd.Index(["one", "two", "three"],
   .....:                     name="number"))

In [127]: data
Out[127]: 
number    one  two  three
state                    
Ohio        0    1      2
Colorado    3    4      5
```

使用 `stack` 方法将列透视到行中，生成一个 Series：

```
In [128]: result = data.stack()

In [129]: result
Out[129]: 
state     number
Ohio      one       0
          two       1
          three     2
Colorado  one       3
          two       4
          three     5
dtype: int64
```

从层次索引的 Series 中，可以使用 `unstack` 将数据重新排列回 DataFrame：

```
In [130]: result.unstack()
Out[130]: 
number    one  two  three
state                    
Ohio        0    1      2
Colorado    3    4      5
```

默认情况下，最内层会被取消堆叠（`stack` 也是同理）。可以通过传递层级编号或名称来取消堆叠不同的层级：

```
In [131]: result.unstack(level=0)
Out[131]: 
state   Ohio  Colorado
number                
one        0         3
two        1         4
three      2         5

In [132]: result.unstack(level="state")
Out[132]: 
state   Ohio  Colorado
number                
one        0         3
two        1         4
three      2         5
```

如果某个层级中的值并非在每个子组中都存在，取消堆叠可能会引入缺失数据：

```
In [133]: s1 = pd.Series([0, 1, 2, 3], index=["a", "b", "c", "d"], dtype="Int64")

In [134]: s2 = pd.Series([4, 5, 6], index=["c", "d", "e"], dtype="Int64")

In [135]: data2 = pd.concat([s1, s2], keys=["one", "two"])

In [136]: data2
Out[136]: 
one  a    0
     b    1
     c    2
     d    3
two  c    4
     d    5
     e    6
dtype: Int64
```

默认情况下，`stack` 会过滤掉缺失数据，因此该操作更容易逆转：

```
In [137]: data2.unstack()
Out[137]: 
        a     b  c  d     e
one     0     1  2  3  <NA>
two  <NA>  <NA>  4  5     6

In [138]: data2.unstack().stack()
Out[138]: 
one  a    0
     b    1
     c    2
     d    3
two  c    4
     d    5
     e    6
dtype: Int64

In [139]: data2.unstack().stack(dropna=False)
Out[139]: 
one  a       0
     b       1
     c       2
     d       3
     e    <NA>
two  a    <NA>
     b    <NA>
     c       4
     d       5
     e       6
dtype: Int64
```

在 DataFrame 中取消堆叠时，被取消堆叠的层级将成为结果中的最低层级：

```
In [140]: df = pd.DataFrame({"left": result, "right": result + 5},
   .....:                   columns=pd.Index(["left", "right"], name="side"))

In [141]: df
Out[141]: 
side             left  right
state    number             
Ohio     one        0      5
         two        1      6
         three      2      7
Colorado one        3      8
         two        4      9
         three      5     10

In [142]: df.unstack(level="state")
Out[142]: 
side   left          right         
state  Ohio Colorado  Ohio Colorado
number                             
one       0        3     5        8
two       1        4     6        9
three     2        5     7       10
```

与 `unstack` 类似，调用 `stack` 时我们可以指定要堆叠的轴名称：

```
In [143]: df.unstack(level="state").stack(level="side")
Out[143]: 
state         Colorado  Ohio
number side                 
one    left          3     0
       right         8     5
two    left          4     1
       right         9     6
three  left          5     2
       right        10     7
```

### 将“长”格式转换为“宽”格式

在数据库和 CSV 文件中存储多个时间序列的一种常见方式是所谓的*长*或*堆叠*格式。在这种格式中，单个值由表中的单行表示，而不是每行多个值。

让我们加载一些示例数据，并进行少量的时间序列整理和其他数据清理：

```
In [144]: data = pd.read_csv("examples/macrodata.csv")

In [145]: data = data.loc[:, ["year", "quarter", "realgdp", "infl", "unemp"]]

In [146]: data.head()
Out[146]: 
   year  quarter   realgdp  infl  unemp
0  1959        1  2710.349  0.00    5.8
1  1959        2  2778.801  2.34    5.1
2  1959        3  2775.488  2.74    5.3
3  1959        4  2785.204  0.27    5.6
4  1960        1  2847.699  2.31    5.2
```

首先，我使用 `pandas.PeriodIndex`（它表示时间间隔而不是时间点，详见第 11 章）来组合 `year` 和 `quarter` 列，将索引设置为每个季度末的 `datetime` 值：

```
In [147]: periods = pd.PeriodIndex(year=data.pop("year"),
   .....:                          quarter=data.pop("quarter"),
   .....:                          name="date")

In [148]: periods
Out[148]: 
PeriodIndex(['1959Q1', '1959Q2', '1959Q3', '1959Q4', '1960Q1', '1960Q2',
             '1960Q3', '1960Q4', '1961Q1', '1961Q2',
             ...
             '2007Q2', '2007Q3', '2007Q4', '2008Q1', '2008Q2', '2008Q3',
             '2008Q4', '2009Q1', '2009Q2', '2009Q3'],
            dtype='period[Q-DEC]', name='date', length=203)

In [149]: data.index = periods.to_timestamp("D")

In [150]: data.head()
Out[150]: 
             realgdp  infl  unemp
date                             
1959-01-01  2710.349  0.00    5.8
1959-04-01  2778.801  2.34    5.1
1959-07-01  2775.488  2.74    5.3
1959-10-01  2785.204  0.27    5.6
1960-01-01  2847.699  2.31    5.2
```

这里我使用了 DataFrame 的 `pop` 方法，它返回一列的同时将其从 DataFrame 中删除。

然后，我选择列的子集，并将 `columns` 索引命名为 `"item"`：

```
In [151]: data = data.reindex(columns=["realgdp", "infl", "unemp"])

In [152]: data.columns.name = "item"

In [153]: data.head()
Out[153]: 
item         realgdp  infl  unemp
date                             
1959-01-01  2710.349  0.00    5.8
1959-04-01  2778.801  2.34    5.1
1959-07-01  2775.488  2.74    5.3
1959-10-01  2785.204  0.27    5.6
1960-01-01  2847.699  2.31    5.2
```

最后，我使用 `stack` 进行重塑，使用 `reset_index` 将新的索引级别转换为列，并最终将包含数据值的列命名为 `"value"`：

```
In [154]: long_data = (data.stack()
   .....:              .reset_index()
   .....:              .rename(columns={0: "value"}))
```

现在，`ldata` 看起来像：




## 8.4 结论

既然你已经掌握了一些用于数据导入、清洗和重组的 pandas 基础知识，我们就可以继续学习使用 matplotlib 进行数据可视化了。在本书后面讨论更高级的分析时，我们将再回来探索 pandas 的其他领域。

# 第 9 章 绘图与可视化

制作信息丰富的可视化图表（有时称为*绘图*）是数据分析中最重要的任务之一。它可能是探索过程的一部分——例如，帮助识别异常值或所需的数据转换，或者是为模型生成想法的一种方式。对于其他人来说，为网络构建交互式可视化可能是最终目标。Python 有许多用于制作静态或动态可视化的附加库，但我将主要关注 [matplotlib](https://matplotlib.org) 以及基于它构建的库。

## 将“宽”格式转换为“长”格式

DataFrame 的 `pivot` 操作的逆操作是 `pandas.melt`。它不是将一列转换为新 DataFrame 中的多列，而是将多列合并为一列，生成一个比输入更长的 DataFrame。让我们看一个例子：

```python
In [166]: df = pd.DataFrame({"key": ["foo", "bar", "baz"],
   .....:                    "A": [1, 2, 3],
   .....:                    "B": [4, 5, 6],
   .....:                    "C": [7, 8, 9]})

In [167]: df
Out[167]: 
   key  A  B  C
0  foo  1  4  7
1  bar  2  5  8
2  baz  3  6  9
```

`"key"` 列可能是一个分组指示符，其他列是数据值。使用 `pandas.melt` 时，我们必须指明哪些列（如果有的话）是分组指示符。这里我们使用 `"key"` 作为唯一的分组指示符：

```python
In [168]: melted = pd.melt(df, id_vars="key")

In [169]: melted
Out[169]: 
   key variable  value
0  foo        A      1
1  bar        A      2
2  baz        A      3
3  foo        B      4
4  bar        B      5
5  baz        B      6
6  foo        C      7
7  bar        C      8
8  baz        C      9
```

使用 `pivot`，我们可以将其重塑回原始布局：

```python
In [170]: reshaped = melted.pivot(index="key", columns="variable",
   .....:                         values="value")

In [171]: reshaped
Out[171]: 
variable  A  B  C
key              
bar       2  5  8
baz       3  6  9
foo       1  4  7
```

由于 `pivot` 的结果会从用作行标签的列创建一个索引，我们可能希望使用 `reset_index` 将数据移回列中：

```python
In [172]: reshaped.reset_index()
Out[172]: 
variable  key  A  B  C
0         bar  2  5  8
1         baz  3  6  9
2         foo  1  4  7
```

你也可以指定一个列的子集作为 `value` 列：

```python
In [173]: pd.melt(df, id_vars="key", value_vars=["A", "B"])
Out[173]: 
   key variable  value
0  foo        A      1
1  bar        A      2
2  baz        A      3
3  foo        B      4
4  bar        B      5
5  baz        B      6
```

`pandas.melt` 也可以在没有任何分组标识符的情况下使用：

```python
In [174]: pd.melt(df, value_vars=["A", "B", "C"])
Out[174]: 
  variable  value
0        A      1
1        A      2
2        A      3
3        B      4
4        B      5
5        B      6
6        C      7
7        C      8
8        C      9

In [175]: pd.melt(df, value_vars=["key", "A", "B"])
Out[175]: 
  variable value
0      key   foo
1      key   bar
2      key   baz
3        A     1
4        A     2
5        A     3
6        B     4
7        B     5
8        B     6
```

## 数据转换

在这种所谓的*长*格式中，对于多个时间序列，表中的每一行代表一个单独的观测值。

数据经常以这种方式存储在关系型 SQL 数据库中，因为固定的模式（列名和数据类型）允许 `item` 列中不同值的数量随着数据添加到表中而变化。在前面的例子中，`date` 和 `item` 通常会是主键（用关系型数据库的术语来说），既提供了关系完整性，也便于连接。在某些情况下，这种格式的数据可能更难处理；你可能更喜欢有一个 DataFrame，其中每个不同的 `item` 值对应一列，并由 `date` 列中的时间戳索引。DataFrame 的 `pivot` 方法正是执行这种转换：

```python
In [155]: long_data[:10]
Out[155]: 
        date     item     value
0 1959-01-01  realgdp  2710.349
1 1959-01-01     infl     0.000
2 1959-01-01    unemp     5.800
3 1959-04-01  realgdp  2778.801
4 1959-04-01     infl     2.340
5 1959-04-01    unemp     5.100
6 1959-07-01  realgdp  2775.488
7 1959-07-01     infl     2.740
8 1959-07-01    unemp     5.300
9 1959-10-01  realgdp  2785.204
```

```python
In [156]: pivoted = long_data.pivot(index="date", columns="item",
   .....:                           values="value")

In [157]: pivoted.head()
Out[157]: 
item        infl   realgdp  unemp
date                             
1959-01-01  0.00  2710.349    5.8
1959-04-01  2.34  2778.801    5.1
1959-07-01  2.74  2775.488    5.3
1959-10-01  0.27  2785.204    5.6
1960-01-01  2.31  2847.699    5.2
```

传递的前两个值分别是要用作行索引和列索引的列，最后是一个可选的值列来填充 DataFrame。假设你有两个值列，想要同时重塑它们：

```python
In [158]: long_data["value2"] = np.random.standard_normal(len(long_data))

In [159]: long_data[:10]
Out[159]: 
        date     item     value    value2
0 1959-01-01  realgdp  2710.349  0.802926
1 1959-01-01     infl     0.000  0.575721
2 1959-01-01    unemp     5.800  1.381918
3 1959-04-01  realgdp  2778.801  0.000992
4 1959-04-01     infl     2.340 -0.143492
5 1959-04-01    unemp     5.100 -0.206282
6 1959-07-01  realgdp  2775.488 -0.222392
7 1959-07-01     infl     2.740 -1.682403
8 1959-07-01    unemp     5.300  1.811659
9 1959-10-01  realgdp  2785.204 -0.351305
```

通过省略最后一个参数，你会得到一个具有分层列的 DataFrame：

```python
In [160]: pivoted = long_data.pivot(index="date", columns="item")

In [161]: pivoted.head()
Out[161]: 
           value                    value2                    
item        infl   realgdp unemp      infl   realgdp     unemp
date                                                          
1959-01-01  0.00  2710.349   5.8  0.575721  0.802926  1.381918
1959-04-01  2.34  2778.801   5.1 -0.143492  0.000992 -0.206282
1959-07-01  2.74  2775.488   5.3 -1.682403 -0.222392  1.811659
1959-10-01  0.27  2785.204   5.6  0.128317 -0.351305 -1.313554
1960-01-01  2.31  2847.699   5.2 -0.615939  0.498327  0.174072

In [162]: pivoted["value"].head()
Out[162]: 
item        infl   realgdp  unemp
date                             
1959-01-01  0.00  2710.349    5.8
1959-04-01  2.34  2778.801    5.1
1959-07-01  2.74  2775.488    5.3
1959-10-01  0.27  2785.204    5.6
1960-01-01  2.31  2847.699    5.2
```

请注意，`pivot` 等同于使用 `set_index` 创建分层索引，然后调用 `unstack`：

```python
In [163]: unstacked = long_data.set_index(["date", "item"]).unstack(level="item")

In [164]: unstacked.head()
Out[164]: 
           value                    value2                    
item        infl   realgdp unemp      infl   realgdp     unemp
date                                                          
1959-01-01  0.00  2710.349   5.8  0.575721  0.802926  1.381918
1959-04-01  2.34  2778.801   5.1 -0.143492  0.000992 -0.206282
1959-07-01  2.74  2775.488   5.3 -1.682403 -0.222392  1.811659
1959-10-01  0.27  2785.204   5.6  0.128317 -0.351305 -1.313554
1960-01-01  2.31  2847.699   5.2 -0.615939  0.498327  0.174072
```



matplotlib 是一个桌面绘图包，旨在创建适合出版的图表和图形。该项目由 John Hunter 于 2002 年启动，旨在为 Python 提供类似 MATLAB 的绘图界面。matplotlib 和 IPython 社区合作，简化了从 IPython shell（现在是 Jupyter notebook）进行交互式绘图的过程。matplotlib 支持所有操作系统上的各种 GUI 后端，并可以将可视化导出为所有常见的矢量和光栅图形格式（PDF、SVG、JPG、PNG、BMP、GIF 等）。除了少数图表外，本书中的几乎所有图形都是使用 matplotlib 生成的。

随着时间的推移，matplotlib 衍生出许多用于数据可视化的附加工具包，这些工具包使用 matplotlib 作为其底层绘图基础。其中之一是 [seaborn](http://seaborn.pydata.org)，我们将在本章后面探讨它。

遵循本章代码示例的最简单方法是在 Jupyter notebook 中输出绘图。要设置此功能，请在 Jupyter notebook 中执行以下语句：

```
%matplotlib inline
```

##### 注意

自本书第一版于 2012 年出版以来，许多新的数据可视化库已经创建，其中一些（如 Bokeh 和 Altair）利用现代 Web 技术创建交互式可视化，这些可视化与 Jupyter notebook 集成良好。与其在本书中使用多种可视化工具，我决定坚持使用 matplotlib 来教授基础知识，特别是因为 pandas 与 matplotlib 有良好的集成。你也可以将本章的原理应用于学习如何使用其他可视化库。

## 9.1 matplotlib API 简介

使用 matplotlib，我们遵循以下导入约定：

```
In [13]: import matplotlib.pyplot as plt
```

在 Jupyter 中运行 `%matplotlib notebook`（或在 IPython 中简单运行 `%matplotlib`）后，我们可以尝试创建一个简单的绘图。如果一切设置正确，应该会出现类似 图 9-1 的折线图：

```
In [14]: data = np.arange(10)

In [15]: data
Out[15]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [16]: plt.plot(data)
```

![](img/mpl_first_plot.png)

### 图 9-1\. 简单的折线图

虽然像 seaborn 和 pandas 内置绘图函数这样的库会处理许多绘图的常规细节，但如果你希望超越函数提供的选项来自定义它们，你需要了解一些 matplotlib API。

##### 注意

本书没有足够的篇幅全面介绍 matplotlib 功能的广度和深度。它应该足以教你入门并运行。matplotlib 画廊和文档是学习高级功能的最佳资源。

### 图形和子图

matplotlib 中的绘图位于 `Figure` 对象内。你可以使用 `plt.figure` 创建一个新图形：

```
In [17]: fig = plt.figure()
```

在 IPython 中，如果你首先运行 `%matplotlib` 来设置 matplotlib 集成，将出现一个空的绘图窗口，但在 Jupyter 中，直到我们使用更多命令才会显示任何内容。

`plt.figure` 有许多选项；值得注意的是，`figsize` 可以确保图形在保存到磁盘时具有特定的大小和纵横比。

你不能用一个空白图形来绘图。你必须使用 `add_subplot` 创建一个或多个 `subplots`：

```
In [18]: ax1 = fig.add_subplot(2, 2, 1)
```

这意味着图形应该是 2 × 2（因此总共最多四个绘图），我们选择四个子图中的第一个（从 1 开始编号）。如果你创建接下来的两个子图，你最终会得到一个看起来像 图 9-2 的可视化：

```
In [19]: ax2 = fig.add_subplot(2, 2, 2)

In [20]: ax3 = fig.add_subplot(2, 2, 3)
```

![](img/mpl_empty_subplots.png)

### 图 9-2\. 包含三个子图的空 matplotlib 图形

### 提示

使用 Jupyter notebook 的一个细微差别是，绘图在每个单元格评估后都会重置，因此你必须将所有绘图命令放在单个 notebook 单元格中。

这里我们在同一个单元格中运行所有这些命令：

```
fig = plt.figure()
ax1 = fig.add_subplot(2, 2, 1)
ax2 = fig.add_subplot(2, 2, 2)
ax3 = fig.add_subplot(2, 2, 3)
```

这些绘图轴对象具有各种方法来创建不同类型的绘图，并且优先使用轴方法而不是顶级绘图函数（如 `plt.plot`）。例如，我们可以使用 `plot` 方法制作折线图（参见 图 9-3）：

```
In [21]: ax3.plot(np.random.standard_normal(50).cumsum(), color="black",
   ....:          linestyle="dashed")
```

![](img/mpl_subplots_one.png)

### 图 9-3\. 单次绘图后的数据可视化

当你运行此命令时，你可能会看到类似 `<matplotlib.lines.Line2D at ...>` 的输出。matplotlib 返回引用刚刚添加的绘图子组件的对象。很多时候你可以安全地忽略此输出，或者你可以在行尾放置分号来抑制输出。

其他选项指示 matplotlib 绘制一条黑色虚线。这里 `fig.add_subplot` 返回的对象是 `AxesSubplot` 对象，你可以通过调用每个实例的方法直接在其他空子图上绘图（参见 图 9-4）：

```
In [22]: ax1.hist(np.random.standard_normal(100), bins=20, color="black", alpha=0.3);
In [23]: ax2.scatter(np.arange(30), np.arange(30) + 3 * np.random.standard_normal(30));
```

![](img/mpl_subplots_two.png)

### 图 9-4\. 附加绘图后的数据可视化

样式选项 `alpha=0.3` 设置叠加绘图的透明度。

你可以在 [matplotlib 文档](https://matplotlib.org) 中找到绘图类型的完整目录。

为了使创建子图网格更加方便，matplotlib 包含一个 `plt.subplots` 方法，该方法创建一个新图形并返回一个包含创建的子图对象的 NumPy 数组：

```
In [25]: fig, axes = plt.subplots(2, 3)

In [26]: axes
Out[26]: 
array([[<AxesSubplot:>, <AxesSubplot:>, <AxesSubplot:>],
       [<AxesSubplot:>, <AxesSubplot:>, <AxesSubplot:>]], dtype=object)
```

然后可以像索引二维数组一样索引 `axes` 数组；例如，`axes[0, 1]` 指的是顶行中间的子图。你还可以使用 `sharex` 和 `sharey` 分别指示子图应共享相同的 x 轴或 y 轴。当你在相同的比例上比较数据时，这可能很有用；否则，matplotlib 会独立地自动缩放绘图限制。有关此方法的更多信息，请参见 表 9-1。

表 9-1\. `matplotlib.pyplot.subplots` 选项

| 参数 | 描述 |
| --- | --- |
| `nrows` | 子图的行数 |
| `ncols` | 子图的列数 |
| `sharex` | 所有子图应使用相同的 x 轴刻度（调整 `xlim` 将影响所有子图） |
| `sharey` | 所有子图应使用相同的 y 轴刻度（调整 `ylim` 将影响所有子图） |
| `subplot_kw` | 传递给用于创建每个子图的 `add_subplot` 调用的关键字字典 |
| `**fig_kw` | 创建图形时使用的 `subplots` 的其他关键字，例如 `plt.subplots(2, 2, figsize=(8, 6))` |

#### 调整子图周围的间距

默认情况下，matplotlib 在子图外部和子图之间留有一定的填充。所有这些间距都是相对于绘图的高度和宽度指定的，因此如果你通过编程或使用 GUI 窗口手动调整绘图大小，绘图将动态调整自身。你可以使用 `Figure` 对象上的 `subplots_adjust` 方法更改间距：

```
subplots_adjust(left=None, bottom=None, right=None, top=None,
                wspace=None, hspace=None)
```



`wspace` 和 `hspace` 分别控制子图之间水平和垂直方向的间距，其值为图形宽度和高度的百分比。以下是一个可以在 Jupyter 中执行的小示例，其中我将间距完全缩小为零（参见图 9-5）：

```python
fig, axes = plt.subplots(2, 2, sharex=True, sharey=True)
for i in range(2):
    for j in range(2):
        axes[i, j].hist(np.random.standard_normal(500), bins=50,
                        color="black", alpha=0.5)
fig.subplots_adjust(wspace=0, hspace=0)
```

![](img/mpl_subplots_adjust.png)

### 图 9-5\. 无子图间距的数据可视化

你可能会注意到坐标轴标签发生了重叠。matplotlib 不会检查标签是否重叠，因此在这种情况下，你需要通过指定明确的刻度位置和刻度标签来手动修复标签（我们将在后面的“刻度、标签和图例”部分介绍如何操作）。

### 颜色、标记和线型

matplotlib 的线图 `plot` 函数接受 x 和 y 坐标数组以及可选的颜色样式选项。例如，要绘制绿色虚线的 `x` 对 `y` 的图，你可以执行：

```python
ax.plot(x, y, linestyle="--", color="green")
```

对于常用颜色，提供了许多颜色名称，但你也可以通过指定其十六进制代码（例如 `"#CECECE"`）来使用光谱上的任何颜色。你可以通过查看 `plt.plot` 的文档字符串（在 IPython 或 Jupyter 中使用 `plt.plot?`）来查看一些支持的线型。更全面的参考可在在线文档中找到。

线图还可以添加*标记*来突出显示实际的数据点。由于 matplotlib 的 `plot` 函数创建的是连续线图，并在点之间进行插值，因此有时可能不清楚点的确切位置。标记可以作为额外的样式选项提供（参见图 9-6）：

```python
In [31]: ax = fig.add_subplot()

In [32]: ax.plot(np.random.standard_normal(30).cumsum(), color="black",
   ....:         linestyle="dashed", marker="o");
```

![](img/mpl_marker_ex.png)

### 图 9-6\. 带标记的线图

对于线图，你会注意到默认情况下后续点之间是线性插值的。这可以通过 `drawstyle` 选项进行更改（参见图 9-7）：

```python
In [34]: fig = plt.figure()

In [35]: ax = fig.add_subplot()

In [36]: data = np.random.standard_normal(30).cumsum()

In [37]: ax.plot(data, color="black", linestyle="dashed", label="Default");
In [38]: ax.plot(data, color="black", linestyle="dashed",
   ....:         drawstyle="steps-post", label="steps-post");
In [39]: ax.legend()
```

![](img/vis_drawstyle_ex.png)

### 图 9-7\. 使用不同 drawstyle 选项的线图

这里，由于我们向 `plot` 传递了 `label` 参数，因此我们可以使用 `ax.legend` 创建图例来标识每条线。我将在“刻度、标签和图例”中更详细地讨论图例。

##### 注意

无论你在绘图数据时是否传递了 `label` 选项，都必须调用 `ax.legend` 来创建图例。

### 刻度、标签和图例

大多数类型的绘图装饰都可以通过 matplotlib 坐标轴对象的方法来访问。这包括 `xlim`、`xticks` 和 `xticklabels` 等方法。它们分别控制绘图范围、刻度位置和刻度标签。它们可以通过两种方式使用：

*   不带参数调用返回当前参数值（例如，`ax.xlim()` 返回当前 x 轴绘图范围）

*   带参数调用设置参数值（例如，`ax.xlim([0, 10])` 将 x 轴范围设置为 0 到 10）

所有这些方法都作用于活动或最近创建的 `AxesSubplot`。每个方法都对应于子图对象本身的两个方法；以 `xlim` 为例，它们是 `ax.get_xlim` 和 `ax.set_xlim`。

#### 设置标题、坐标轴标签、刻度和刻度标签

为了说明如何自定义坐标轴，我将创建一个简单的图形和随机游走图（参见图 9-8）：

```python
In [40]: fig, ax = plt.subplots()

In [41]: ax.plot(np.random.standard_normal(1000).cumsum());
```

![](img/vis_ticks_one.png)

### 图 9-8\. 用于说明 xticks 的简单图（使用默认标签）

要更改 x 轴刻度，最简单的方法是使用 `set_xticks` 和 `set_xticklabels`。前者指示 matplotlib 在数据范围的何处放置刻度；默认情况下，这些位置也将是标签。但我们可以使用 `set_xticklabels` 将任何其他值设置为标签：

```python
In [42]: ticks = ax.set_xticks([0, 250, 500, 750, 1000])

In [43]: labels = ax.set_xticklabels(["one", "two", "three", "four", "five"],
   ....:                             rotation=30, fontsize=8)
```

`rotation` 选项将 x 轴刻度标签设置为 30 度旋转。最后，`set_xlabel` 为 x 轴命名，`set_title` 是子图标题（生成的图形参见图 9-9）：

```python
In [44]: ax.set_xlabel("Stages")
Out[44]: Text(0.5, 6.666666666666652, 'Stages')

In [45]: ax.set_title("My first matplotlib plot")
```

![](img/vis_ticks_two.png)

### 图 9-9\. 用于说明自定义 xticks 的简单图

修改 y 轴的过程相同，只需在此示例中将 `x` 替换为 `y`。坐标轴类有一个 `set` 方法，允许批量设置绘图属性。根据前面的示例，我们也可以这样写：

```python
ax.set(title="My first matplotlib plot", xlabel="Stages")
```

#### 添加图例

图例是标识绘图元素的另一个关键元素。有几种添加图例的方法。最简单的方法是在添加绘图的每个部分时传递 `label` 参数：

```python
In [46]: fig, ax = plt.subplots()

In [47]: ax.plot(np.random.randn(1000).cumsum(), color="black", label="one");
In [48]: ax.plot(np.random.randn(1000).cumsum(), color="black", linestyle="dashed",
   ....:         label="two");
In [49]: ax.plot(np.random.randn(1000).cumsum(), color="black", linestyle="dotted",
   ....:         label="three");
```

完成此操作后，你可以调用 `ax.legend()` 来自动创建图例。生成的图形在图 9-10 中：

```python
In [50]: ax.legend()
```

![](img/vis_legend_ex.png)

### 图 9-10\. 带有三条线和图例的简单图

`legend` 方法的 `loc` 参数还有其他几个选项。更多信息请参阅文档字符串（使用 `ax.legend?`）。

`loc` 图例选项告诉 matplotlib 将图例放置在何处。默认值为 `"best"`，它会尝试选择一个最不碍事的位置。要从图例中排除一个或多个元素，请不传递标签或传递 `label="_nolegend_"`。

### 注释和在子图上绘图

除了标准的绘图类型外，你可能希望绘制自己的绘图注释，这些注释可以由文本、箭头或其他形状组成。你可以使用 `text`、`arrow` 和 `annotate` 函数添加注释和文本。`text` 在绘图上的给定坐标 `(x, y)` 处绘制文本，并带有可选的自定义样式：

```python
ax.text(x, y, "Hello world!",
        family="monospace", fontsize=10)
```

注释可以绘制文本和箭头，并进行适当的排列。例如，让我们绘制自 2007 年以来的标准普尔 500 指数收盘价（从雅虎财经获取），并用 2008-2009 年金融危机中的一些重要日期进行注释。你可以在 Jupyter notebook 的单个单元格中运行此代码示例。结果参见图 9-11：



```
from datetime import datetime

fig, ax = plt.subplots()

data = pd.read_csv("examples/spx.csv", index_col=0, parse_dates=True)
spx = data["SPX"]

spx.plot(ax=ax, color="black")

crisis_data = [
    (datetime(2007, 10, 11), "牛市顶峰"),
    (datetime(2008, 3, 12), "贝尔斯登倒闭"),
    (datetime(2008, 9, 15), "雷曼兄弟破产")
]

for date, label in crisis_data:
    ax.annotate(label, xy=(date, spx.asof(date) + 75),
                xytext=(date, spx.asof(date) + 225),
                arrowprops=dict(facecolor="black", headwidth=4, width=2,
                                headlength=4),
                horizontalalignment="left", verticalalignment="top")

### 放大查看 2007-2010 年
ax.set_xlim(["1/1/2007", "1/1/2011"])
ax.set_ylim([600, 1800])

ax.set_title("2008-2009 年金融危机中的重要日期")
```

![](img/vis_crisis_dates.png)

### 图 9-11. 2008–2009 年金融危机中的重要日期

这个图中有几个要点需要强调。`ax.annotate` 方法可以在指定的 x 和 y 坐标处绘制标签。我们使用 `set_xlim` 和 `set_ylim` 方法手动设置绘图的起止边界，而不是使用 matplotlib 的默认值。最后，`ax.set_title` 为绘图添加主标题。

更多注释示例请参阅在线 matplotlib 图库。

绘制图形需要更加小心。matplotlib 有许多表示常见形状的对象，称为 *patches*。其中一些，如 `Rectangle` 和 `Circle`，可以在 `matplotlib.pyplot` 中找到，但完整的集合位于 `matplotlib.patches` 中。

要向绘图中添加形状，你需要创建 patch 对象，并通过将 patch 传递给 `ax.add_patch` 将其添加到子图 `ax` 中（参见 图 9-12）：

```
fig, ax = plt.subplots()

rect = plt.Rectangle((0.2, 0.75), 0.4, 0.15, color="black", alpha=0.3)
circ = plt.Circle((0.7, 0.2), 0.15, color="blue", alpha=0.3)
pgon = plt.Polygon([[0.15, 0.15], [0.35, 0.4], [0.2, 0.6]],
                   color="green", alpha=0.5)

ax.add_patch(rect)
ax.add_patch(circ)
ax.add_patch(pgon)
```

![](img/vis_patch_ex.png)

### 图 9-12. 由三个不同 patch 组成的数据可视化

如果你查看许多熟悉图表类型的实现，你会发现它们都是由 patches 组装而成的。

### 将绘图保存到文件

你可以使用图形对象的 `savefig` 实例方法将活动图形保存到文件。例如，要保存图形的 SVG 版本，你只需输入：

```
fig.savefig("figpath.svg")
```

文件类型从文件扩展名推断。因此，如果你使用 `.pdf`，你将得到一个 PDF。我经常用于发布图形的一个重要选项是 `dpi`，它控制每英寸点数的分辨率。要获得与 400 DPI 的 PNG 相同的绘图，你可以这样做：

```
fig.savefig("figpath.png", dpi=400)
```

有关 `savefig` 的其他一些选项，请参见 表 9-2。完整列表请参阅 IPython 或 Jupyter 中的文档字符串。

表 9-2. 一些 `fig.savefig` 选项

| 参数 | 描述 |
| --- | --- |
| `fname` | 包含文件路径的字符串或 Python 文件类对象。图形格式从文件扩展名推断（例如，`.pdf` 表示 PDF，`.png` 表示 PNG）。 |
| `dpi` | 图形分辨率，单位为每英寸点数；在 IPython 中默认为 100，在 Jupyter 中默认为 72，但可以配置。 |
| `facecolor, edgecolor` | 子图外部图形背景的颜色；默认为 `"w"`（白色）。 |
| `format` | 要使用的显式文件格式（`"png"`、`"pdf"`、`"svg"`、`"ps"`、`"eps"` 等）。 |

### matplotlib 配置

matplotlib 预先配置了主要针对出版图形准备的配色方案和默认值。幸运的是，几乎所有默认行为都可以通过控制图形大小、子图间距、颜色、字体大小、网格样式等的全局参数进行自定义。从 Python 以编程方式修改配置的一种方法是使用 `rc` 方法；例如，要将全局默认图形大小设置为 10 × 10，你可以输入：

```
plt.rc("figure", figsize=(10, 10))
```

所有当前的配置设置都位于 `plt.rcParams` 字典中，可以通过调用 `plt.rcdefaults()` 函数将其恢复为默认值。

`rc` 的第一个参数是你希望自定义的组件，例如 `"figure"`、`"axes"`、`"xtick"`、`"ytick"`、`"grid"`、`"legend"` 或许多其他组件。之后可以跟一系列指示新参数的关键字参数。在程序中编写选项的一种便捷方式是使用字典：

```
plt.rc("font", family="monospace", weight="bold", size=8)
```

要进行更广泛的自定义并查看所有选项的列表，matplotlib 在 *matplotlib/mpl-data* 目录中附带了一个配置文件 *matplotlibrc*。如果你自定义此文件并将其放在主目录中，命名为 *.matplotlibrc*，则每次使用 matplotlib 时都会加载它。

正如我们将在下一节中看到的，seaborn 包有几个内置的绘图主题或 *styles*，它们在内部使用 matplotlib 的配置系统。

## 9.2 使用 pandas 和 seaborn 绘图

matplotlib 可能是一个相当底层的工具。你从其基本组件组装绘图：数据显示（即图表类型：折线图、条形图、箱线图、散点图、等高线图等）、图例、标题、刻度标签和其他注释。

在 pandas 中，我们可能有多列数据，以及行和列标签。pandas 本身具有内置方法，可以简化从 DataFrame 和 Series 对象创建可视化。另一个库是 [`seaborn`](https://seaborn.pydata.org)，一个基于 matplotlib 构建的高级统计图形库。seaborn 简化了许多常见可视化类型的创建。

### 折线图

Series 和 DataFrame 有一个 `plot` 属性，用于制作一些基本图表类型。默认情况下，`plot()` 制作折线图（参见 图 9-13）：

```
In [61]: s = pd.Series(np.random.standard_normal(10).cumsum(), index=np.arange(0,
 100, 10))

In [62]: s.plot()
```

![](img/vis_series_plot_1.png)

### 图 9-13. 简单的 Series 绘图

Series 对象的索引被传递给 matplotlib 以在 x 轴上绘图，但你可以通过传递 `use_index=False` 来禁用此功能。x 轴刻度和限制可以通过 `xticks` 和 `xlim` 选项进行调整，y 轴分别通过 `yticks` 和 `ylim` 进行调整。有关 `plot` 选项的部分列表，请参见 表 9-3。我将在本节中对其中一些进行评论，其余的留给你探索。

表 9-3. `Series.plot` 方法参数

| 参数 | 描述 |
| --- | --- |
| `label` | 绘图图例的标签 |
| `ax` | 要绘制的 matplotlib 子图对象；如果未传递，则使用活动的 matplotlib 子图 |
| `style` | 样式字符串，如 `"ko--"`，将传递给 matplotlib |
| `alpha` | 绘图填充不透明度（从 0 到 1） |
| `kind` | 可以是 `"area"`、`"bar"`、`"barh"`、`"density"`、`"hist"`、`"kde"`、`"line"` 或 `"pie"`；默认为 `"line"` |
| `figsize` | 要创建的图形对象的大小 |
| `logx` | 传递 `True` 表示 x 轴使用对数缩放；传递 `"sym"` 表示允许负值的对称对数 |
| `logy` | 传递 `True` 表示 y 轴使用对数缩放；传递 `"sym"` 表示允许负值的对称对数 |
| `title` | 用于绘图的标题 |
| `use_index` | 使用对象索引作为刻度标签 |
| `rot` | 刻度标签的旋转角度（0 到 360） |
| `xticks` | 用于 x 轴刻度的值 |
| `yticks` | 用于 y 轴刻度的值 |
| `xlim` | x 轴限制（例如，`[0, 10]`） |
| `ylim` | y 轴限制 |
| `grid` | 显示轴网格（默认关闭） |



pandas 的大多数绘图方法都接受一个可选的`ax`参数，该参数可以是一个 matplotlib 子图对象。这让你在网格布局中更灵活地放置子图。

DataFrame 的`plot`方法会将其每一列绘制为同一子图上的不同线条，并自动生成图例（参见图 9-14）：

```
In [63]: df = pd.DataFrame(np.random.standard_normal((10, 4)).cumsum(0),
   ....:                   columns=["A", "B", "C", "D"],
   ....:                   index=np.arange(0, 100, 10))

In [64]: plt.style.use('grayscale')

In [65]: df.plot()
```

![](img/vis_frame_plot_1.png)

### 图 9-14\. 简单的 DataFrame 绘图

##### 注意

这里我使用了`plt.style.use('grayscale')`来切换到更适合黑白出版的配色方案，因为有些读者可能无法看到全彩图表。

`plot`属性包含一系列用于不同图表类型的“家族”方法。例如，`df.plot()`等同于`df.plot.line()`。我们接下来将探讨其中一些方法。

##### 注意

传递给`plot`的额外关键字参数会直接传递给相应的 matplotlib 绘图函数，因此你可以通过学习更多关于 matplotlib API 的知识来进一步自定义这些图表。

DataFrame 有许多选项，允许在处理列时具有一定的灵活性，例如，是将所有列绘制在同一子图上，还是创建单独的子图。更多关于这些选项的信息，请参见表 9-4。

表 9-4\. DataFrame 特定的绘图参数

| 参数 | 描述 |
| --- | --- |
| `subplots` | 在单独的子图中绘制 DataFrame 的每一列 |
| `layouts` | 2 元组（行，列），提供子图的布局 |
| `sharex` | 如果`subplots=True`，共享相同的 x 轴，链接刻度和范围 |
| `sharey` | 如果`subplots=True`，共享相同的 y 轴 |
| `legend` | 添加子图图例（默认为`True`） |
| `sort_columns` | 按字母顺序绘制列；默认使用现有列顺序 |

##### 注意

关于时间序列绘图，请参见第 11 章。

### 条形图

`plot.bar()`和`plot.barh()`分别用于绘制垂直和水平条形图。在这种情况下，Series 或 DataFrame 的索引将用作 x 轴（`bar`）或 y 轴（`barh`）的刻度（参见图 9-15）：

```
In [66]: fig, axes = plt.subplots(2, 1)

In [67]: data = pd.Series(np.random.uniform(size=16), index=list("abcdefghijklmno
p"))

In [68]: data.plot.bar(ax=axes[0], color="black", alpha=0.7)
Out[68]: <AxesSubplot:>

In [69]: data.plot.barh(ax=axes[1], color="black", alpha=0.7)
```

![](img/vis_bar_plot_ex.png)

### 图 9-15\. 水平和垂直条形图

对于 DataFrame，条形图会将每一行的值分组为并排的条形。参见图 9-16：

```
In [71]: df = pd.DataFrame(np.random.uniform(size=(6, 4)),
   ....:                   index=["one", "two", "three", "four", "five", "six"],
   ....:                   columns=pd.Index(["A", "B", "C", "D"], name="Genus"))

In [72]: df
Out[72]: 
Genus         A         B         C         D
one    0.370670  0.602792  0.229159  0.486744
two    0.420082  0.571653  0.049024  0.880592
three  0.814568  0.277160  0.880316  0.431326
four   0.374020  0.899420  0.460304  0.100843
five   0.433270  0.125107  0.494675  0.961825
six    0.601648  0.478576  0.205690  0.560547

In [73]: df.plot.bar()
```

![](img/vis_frame_barplot.png)

### 图 9-16\. DataFrame 条形图

请注意，DataFrame 列上的名称“Genus”被用作图例的标题。

我们可以通过传递`stacked=True`从 DataFrame 创建堆叠条形图，这会导致每一行的值水平堆叠在一起（参见图 9-17）：

```
In [75]: df.plot.barh(stacked=True, alpha=0.5)
```

![](img/vis_frame_barplot_stacked.png)

### 图 9-17\. DataFrame 堆叠条形图

##### 注意

条形图的一个有用技巧是使用`value_counts`来可视化 Series 的值频率：`s.value_counts().plot.bar()`。

让我们看一个关于餐厅小费的示例数据集。假设我们想制作一个堆叠条形图，显示每天每个聚会规模的数据点百分比。我使用`read_csv`加载数据，并按天和聚会规模进行交叉制表。`pandas.crosstab`函数是从两个 DataFrame 列计算简单频率表的便捷方法：

```
In [77]: tips = pd.read_csv("examples/tips.csv")

In [78]: tips.head()
Out[78]: 
   total_bill   tip smoker  day    time  size
0       16.99  1.01     No  Sun  Dinner     2
1       10.34  1.66     No  Sun  Dinner     3
2       21.01  3.50     No  Sun  Dinner     3
3       23.68  3.31     No  Sun  Dinner     2
4       24.59  3.61     No  Sun  Dinner     4

In [79]: party_counts = pd.crosstab(tips["day"], tips["size"])

In [80]: party_counts = party_counts.reindex(index=["Thur", "Fri", "Sat", "Sun"])

In [81]: party_counts
Out[81]: 
size  1   2   3   4  5  6
day                      
Thur  1  48   4   5  1  3
Fri   1  16   1   1  0  0
Sat   2  53  18  13  1  0
Sun   0  39  15  18  3  1
```

由于一人和六人的聚会不多，我在这里将它们移除：

```
In [82]: party_counts = party_counts.loc[:, 2:5]
```

然后，进行归一化，使每行总和为 1，并绘制图表（参见图 9-18）：

```
### 归一化使总和为 1
In [83]: party_pcts = party_counts.div(party_counts.sum(axis="columns"),
   ....:                               axis="index")

In [84]: party_pcts
Out[84]: 
size         2         3         4         5
day                                         
Thur  0.827586  0.068966  0.086207  0.017241
Fri   0.888889  0.055556  0.055556  0.000000
Sat   0.623529  0.211765  0.152941  0.011765
Sun   0.520000  0.200000  0.240000  0.040000

In [85]: party_pcts.plot.bar(stacked=True)
```

![](img/vis_tips_barplot.png)

### 图 9-18\. 每天内不同聚会规模的比例

因此，你可以看到在这个数据集中，聚会规模似乎在周末有所增加。

对于需要在绘图前进行聚合或汇总的数据，使用`seaborn`包可以使事情变得简单得多（使用`conda install seaborn`安装）。现在让我们用 seaborn 查看按天的小费百分比（结果图表见图 9-19）：

```
In [87]: import seaborn as sns

In [88]: tips["tip_pct"] = tips["tip"] / (tips["total_bill"] - tips["tip"])

In [89]: tips.head()
Out[89]: 
   total_bill   tip smoker  day    time  size   tip_pct
0       16.99  1.01     No  Sun  Dinner     2  0.063204
1       10.34  1.66     No  Sun  Dinner     3  0.191244
2       21.01  3.50     No  Sun  Dinner     3  0.199886
3       23.68  3.31     No  Sun  Dinner     2  0.162494
4       24.59  3.61     No  Sun  Dinner     4  0.172069

In [90]: sns.barplot(x="tip_pct", y="day", data=tips, orient="h")
```

![](img/vis_tip_pct_seaborn.png)

### 图 9-19\. 带误差线的按天小费百分比

seaborn 中的绘图函数接受一个`data`参数，该参数可以是一个 pandas DataFrame。其他参数引用列名。由于`day`中的每个值有多个观测值，条形代表`tip_pct`的平均值。条形上绘制的黑线代表 95%置信区间（这可以通过可选参数进行配置）。

`seaborn.barplot`有一个`hue`选项，使我们能够按额外的分类值进行拆分（参见图 9-20）：

```
In [92]: sns.barplot(x="tip_pct", y="day", hue="time", data=tips, orient="h")
```

![](img/vis_tip_pct_sns_grouped.png)

### 图 9-20\. 按天和时间的小费百分比




请注意，seaborn 已自动更改了绘图的美学风格：默认调色板、绘图背景和网格线颜色。你可以使用 `seaborn.set_style` 在不同的绘图外观之间切换：

```
In [94]: sns.set_style("whitegrid")
```

当为黑白印刷媒介制作图表时，设置灰度调色板可能会很有用，如下所示：

```
sns.set_palette("Greys_r")
```

### 直方图与密度图

*直方图*是一种条形图，用于显示值频率的离散化展示。数据点被分割成离散的、等间距的区间（bin），并绘制每个区间内的数据点数量。使用之前的小费数据，我们可以通过 Series 的 `plot.hist` 方法制作小费占总账单百分比的直方图（参见图 9-21）：

```
In [96]: tips["tip_pct"].plot.hist(bins=50)
```

![](img/vis_hist_ex.png)

### 图 9-21. 小费百分比的直方图

一种相关的图表类型是*密度图*，它通过计算可能生成观测数据的连续概率分布的估计值来形成。通常的做法是将此分布近似为“核”（kernel）的混合——即更简单的分布，如正态分布。因此，密度图也称为核密度估计（KDE）图。使用 `plot.density` 可以使用传统的混合正态分布估计来制作密度图（参见图 9-22）：

```
In [98]: tips["tip_pct"].plot.density()
```

![](img/vis_kde_ex.png)

### 图 9-22. 小费百分比的密度图

这种图表需要 SciPy，因此如果你尚未安装，可以暂停并现在安装：

```
conda install scipy
```

seaborn 通过其 `histplot` 方法使直方图和密度图的绘制变得更加简单，该方法可以同时绘制直方图和连续密度估计。例如，考虑一个由两个不同标准正态分布的抽样组成的双峰分布（参见图 9-23）：

```
In [100]: comp1 = np.random.standard_normal(200)

In [101]: comp2 = 10 + 2 * np.random.standard_normal(200)

In [102]: values = pd.Series(np.concatenate([comp1, comp2]))

In [103]: sns.histplot(values, bins=100, color="black")
```

![](img/vis_series_kde.png)

### 图 9-23. 正态混合分布的归一化直方图

### 散点图或点图

点图或散点图是检查两个一维数据序列之间关系的有用方式。例如，这里我们从 statsmodels 项目加载 `macrodata` 数据集，选择几个变量，然后计算对数差分：

```
In [104]: macro = pd.read_csv("examples/macrodata.csv")

In [105]: data = macro[["cpi", "m1", "tbilrate", "unemp"]]

In [106]: trans_data = np.log(data).diff().dropna()

In [107]: trans_data.tail()
Out[107]: 
          cpi        m1  tbilrate     unemp
198 -0.007904  0.045361 -0.396881  0.105361
199 -0.021979  0.066753 -2.277267  0.139762
200  0.002340  0.010286  0.606136  0.160343
201  0.008419  0.037461 -0.200671  0.127339
202  0.008894  0.012202 -0.405465  0.042560
```

然后我们可以使用 seaborn 的 `regplot` 方法，它绘制散点图并拟合一条线性回归线（参见图 9-24）：

```
In [109]: ax = sns.regplot(x="m1", y="unemp", data=trans_data)

In [110]: ax.title("Changes in log(m1) versus log(unemp)")
```

![](img/scatter_plot_ex.png)

### 图 9-24. seaborn 回归/散点图

在探索性数据分析中，能够查看一组变量之间的所有散点图非常有帮助；这被称为*配对图*或*散点图矩阵*。从头开始制作这样的图表有点费力，因此 seaborn 提供了一个方便的 `pairplot` 函数，支持在对角线上放置每个变量的直方图或密度估计（结果图参见图 9-25）：

```
In [111]: sns.pairplot(trans_data, diag_kind="kde", plot_kws={"alpha": 0.2})
```

![](img/scatter_matrix_ex.png)

### 图 9-25. statsmodels 宏观数据的配对图矩阵

你可能会注意到 `plot_kws` 参数。这使我们能够将配置选项传递给非对角线元素上的各个绘图调用。有关更细粒度的配置选项，请查看 `seaborn.pairplot` 的文档字符串。

### 分面网格与分类数据

对于具有额外分组维度的数据集怎么办？可视化具有许多分类变量的数据的一种方法是使用*分面网格*，这是一种二维的图表布局，其中数据根据某个变量的不同值在每个轴上的图表之间进行拆分。seaborn 有一个有用的内置函数 `catplot`，它简化了制作许多按分类变量拆分的分面图表（结果图参见图 9-26）：

```
In [112]: sns.catplot(x="day", y="tip_pct", hue="time", col="smoker",
   .....:             kind="bar", data=tips[tips.tip_pct < 1])
```

![](img/vis_tip_pct_sns_factorplot.png)

### 图 9-26. 按天/时间/吸烟者划分的小费百分比

除了在分面内通过不同的条形颜色按 `"time"` 分组外，我们还可以通过为每个 `time` 值添加一行来扩展分面网格（参见图 9-27）：

```
In [113]: sns.catplot(x="day", y="tip_pct", row="time",
   .....:             col="smoker",
   .....:             kind="bar", data=tips[tips.tip_pct < 1])
```

![](img/vis_tip_pct_sns_factorplot2.png)

### 图 9-27. 按天划分的小费百分比，按时间/吸烟者拆分

`catplot` 支持其他图表类型，根据你要显示的内容可能很有用。例如，*箱线图*（显示中位数、四分位数和异常值）可以是一种有效的可视化类型（参见图 9-28）：

```
In [114]: sns.catplot(x="tip_pct", y="day", kind="box",
   .....:             data=tips[tips.tip_pct < 0.5])
```

![](img/vis_tip_pct_sns_factor_box.png)

### 图 9-28. 按天划分的小费百分比箱线图

你可以使用更通用的 `seaborn.FacetGrid` 类创建自己的分面网格图表。更多信息请参阅 [seaborn 文档](https://seaborn.pydata.org/)。

## 9.3 其他 Python 可视化工具

与开源领域常见的情况一样，Python 中有许多创建图形的选项（多到无法一一列举）。自 2010 年以来，大量的开发工作集中在为网络发布创建交互式图形。借助 [Altair](https://altair-viz.github.io)、[Bokeh](http://bokeh.pydata.org) 和 [Plotly](https://plotly.com/python) 等工具，现在可以在 Python 中指定动态、交互式的图形，这些图形旨在与 Web 浏览器一起使用。

对于创建用于打印或网络的静态图形，我建议使用 matplotlib 以及基于 matplotlib 构建的库（如 pandas 和 seaborn）来满足你的需求。对于其他数据可视化需求，学习如何使用其他可用工具之一可能会很有用。我鼓励你探索这个生态系统，因为它在未来将继续发展和创新。

关于数据可视化的一本优秀书籍是 Claus O. Wilke 的 *Fundamentals of Data Visualization*（O'Reilly 出版），该书有印刷版，也可以在 Claus 的网站 [*https://clauswilke.com/dataviz*](https://clauswilke.com/dataviz) 上获取。

## 9.4 结论

本章的目标是让你初步了解使用 pandas、matplotlib 和 seaborn 进行一些基本的数据可视化。如果在你的工作中，可视化传达数据分析结果很重要，我鼓励你寻找资源以了解更多关于有效数据可视化的知识。这是一个活跃的研究领域，你可以利用网上和印刷品中许多优秀的学习资源进行实践。




在下一章中，我们将把注意力转向使用 pandas 进行数据聚合和分组操作。

# 第 10 章 数据聚合与分组操作

对数据集进行分类，并对每个分组应用函数（无论是聚合还是转换），这可能是数据分析工作流中的关键环节。在加载、合并和准备数据集之后，你可能需要计算分组统计量，或者为了报告或可视化目的而制作*透视表*。pandas 提供了一个功能强大的 `groupby` 接口，使你能够以自然的方式对数据集进行切片、切块和汇总。

关系型数据库和 SQL（代表“结构化查询语言”）之所以流行，一个原因在于数据可以轻松地进行连接、过滤、转换和聚合。然而，像 SQL 这样的查询语言对可以执行的分组操作类型施加了某些限制。正如你将看到的，借助 Python 和 pandas 的表达能力，我们可以通过将复杂的分组操作表达为操作每个分组关联数据的自定义 Python 函数，来执行相当复杂的分组操作。在本章中，你将学习如何：

*   使用一个或多个键（以函数、数组或 DataFrame 列名的形式）将 pandas 对象拆分成多个部分

*   计算分组摘要统计量，如计数、均值或标准差，或用户定义的函数

*   应用组内转换或其他操作，如归一化、线性回归、排名或子集选择

*   计算透视表和交叉表

*   执行分位数分析和其他统计分组分析

##### 注意

时间序列数据基于时间的聚合是 `groupby` 的一个特殊用例，在本书中称为*重采样*，将在第 11 章中单独讨论。

与本书其他章节一样，我们首先导入 NumPy 和 pandas：

```
In [12]: import numpy as np

In [13]: import pandas as pd
```

## 10.1 如何思考分组操作

Hadley Wickham 是 R 语言许多流行包的作者，他创造了*拆分-应用-合并*这个术语来描述分组操作。在该过程的第一阶段，pandas 对象（无论是 Series、DataFrame 还是其他类型）中包含的数据，根据你提供的一个或多个*键*被*拆分*成组。拆分是在对象的特定轴上执行的。例如，DataFrame 可以按其行（`axis="index"`）或列（`axis="columns"`）进行分组。一旦完成，一个函数就会被*应用*到每个分组，产生一个新值。最后，所有这些函数应用的结果被*合并*成一个结果对象。结果对象的形式通常取决于对数据执行的操作。有关简单分组聚合的示意图，请参见图 10-1。

每个分组键可以采用多种形式，并且键不必都是相同类型：

*   一个与被分组轴长度相同的值列表或数组

*   一个指示 DataFrame 中列名的值

*   一个字典或 Series，给出被分组轴上的值与分组名称之间的对应关系

*   一个在轴索引或索引中的各个标签上调用的函数

![](img/pda3_1001.png)

### 图 10-1. 分组聚合示意图

请注意，后三种方法是生成用于拆分对象的值数组的快捷方式。如果这一切看起来很抽象，请不要担心。在本章中，我将给出所有这些方法的许多示例。首先，这里有一个作为 DataFrame 的小型表格数据集：

```
In [14]: df = pd.DataFrame({"key1" : ["a", "a", None, "b", "b", "a", None],
   ....:                    "key2" : pd.Series([1, 2, 1, 2, 1, None, 1], dtype="I
nt64"),
   ....:                    "data1" : np.random.standard_normal(7),
   ....:                    "data2" : np.random.standard_normal(7)})

In [15]: df
Out[15]: 
   key1  key2     data1     data2
0     a     1 -0.204708  0.281746
1     a     2  0.478943  0.769023
2  None     1 -0.519439  1.246435
3     b     2 -0.555730  1.007189
4     b     1  1.965781 -1.296221
5     a  <NA>  1.393406  0.274992
6  None     1  0.092908  0.228913
```

假设你想使用 `key1` 的标签来计算 `data1` 列的均值。有多种方法可以做到这一点。一种是访问 `data1` 并使用 `key1` 处的列（一个 Series）调用 `groupby`：

```
In [16]: grouped = df["data1"].groupby(df["key1"])

In [17]: grouped
Out[17]: <pandas.core.groupby.generic.SeriesGroupBy object at 0x7fa9270e0a00>
```

这个 `grouped` 变量现在是一个特殊的 *“GroupBy”* 对象。除了关于分组键 `df["key1"]` 的一些中间数据外，它实际上还没有计算任何东西。其思想是该对象拥有将某些操作应用于每个分组所需的所有信息。例如，要计算分组均值，我们可以调用 GroupBy 的 `mean` 方法：

```
In [18]: grouped.mean()
Out[18]: 
key1
a    0.555881
b    0.705025
Name: data1, dtype: float64
```

稍后在第 10.2 节“数据聚合”中，我将更详细地解释调用 `.mean()` 时发生的情况。这里重要的是，数据（一个 Series）通过在分组键上拆分数据而被聚合，产生了一个新的 Series，该 Series 现在以 `key1` 列中的唯一值为索引。结果索引的名称是 `"key1"`，因为 DataFrame 列 `df["key1"]` 就是如此。

相反，如果我们传递多个数组作为一个列表，我们会得到不同的结果：

```
In [19]: means = df["data1"].groupby([df["key1"], df["key2"]]).mean()

In [20]: means
Out[20]: 
key1  key2
a     1      -0.204708
      2       0.478943
b     1       1.965781
      2      -0.555730
Name: data1, dtype: float64
```

这里我们使用两个键对数据进行了分组，结果 Series 现在具有一个由观察到的唯一键对组成的层次化索引：

```
In [21]: means.unstack()
Out[21]: 
key2         1         2
key1                    
a    -0.204708  0.478943
b     1.965781 -0.555730
```

在这个例子中，分组键都是 Series，尽管它们可以是任何正确长度的数组：

```
In [22]: states = np.array(["OH", "CA", "CA", "OH", "OH", "CA", "OH"])

In [23]: years = [2005, 2005, 2006, 2005, 2006, 2005, 2006]

In [24]: df["data1"].groupby([states, years]).mean()
Out[24]: 
CA  2005    0.936175
    2006   -0.519439
OH  2005   -0.380219
    2006    1.029344
Name: data1, dtype: float64
```

通常，分组信息与你要处理的数据位于同一个 DataFrame 中。在这种情况下，你可以将列名（无论是字符串、数字还是其他 Python 对象）作为分组键传递：

```
In [25]: df.groupby("key1").mean()
Out[25]: 
      key2     data1     data2
key1                          
a      1.5  0.555881  0.441920
b      1.5  0.705025 -0.144516

In [26]: df.groupby("key2").mean()
Out[26]: 
         data1     data2
key2                    
1     0.333636  0.115218
2    -0.038393  0.888106

In [27]: df.groupby(["key1", "key2"]).mean()
Out[27]: 
              data1     data2
key1 key2                    
a    1    -0.204708  0.281746
     2     0.478943  0.769023
b    1     1.965781 -1.296221
     2    -0.555730  1.007189
```

你可能已经注意到，在第二种情况 `df.groupby("key2").mean()` 中，结果中没有 `key1` 列。因为 `df["key1"]` 不是数值数据，所以它被称为*麻烦列*，因此会自动从结果中排除。默认情况下，所有数值列都会被聚合，尽管可以过滤到子集，你很快就会看到。

无论使用 `groupby` 的目标是什么，一个普遍有用的 GroupBy 方法是 `size`，它返回一个包含分组大小的 Series：



```
In [28]: df.groupby(["key1", "key2"]).size()
Out[28]: 
key1  key2
a     1       1
      2       1
b     1       1
      2       1
dtype: int64
```

请注意，默认情况下，分组键中的任何缺失值都会从结果中排除。可以通过向`groupby`传递`dropna=False`来禁用此行为：

```
In [29]: df.groupby("key1", dropna=False).size()
Out[29]: 
key1
a      3
b      2
NaN    2
dtype: int64

In [30]: df.groupby(["key1", "key2"], dropna=False).size()
Out[30]: 
key1  key2
a     1       1
      2       1
      <NA>    1
b     1       1
      2       1
NaN   1       2
dtype: int64
```

一个与`size`精神相似的分组函数是`count`，它计算每个分组中非空值的数量：

```
In [31]: df.groupby("key1").count()
Out[31]: 
      key2  data1  data2
key1                    
a        2      3      3
b        2      2      2
```

### 遍历分组

`groupby`返回的对象支持迭代，生成一个包含分组名称和数据块的二元组序列。考虑以下示例：

```
In [32]: for name, group in df.groupby("key1"):
   ....:     print(name)
   ....:     print(group)
   ....:
a
  key1  key2     data1     data2
0    a     1 -0.204708  0.281746
1    a     2  0.478943  0.769023
5    a  <NA>  1.393406  0.274992
b
  key1  key2     data1     data2
3    b     2 -0.555730  1.007189
4    b     1  1.965781 -1.296221
```

对于多个键的情况，元组中的第一个元素将是一个键值元组：

```
In [33]: for (k1, k2), group in df.groupby(["key1", "key2"]):
   ....:     print((k1, k2))
   ....:     print(group)
   ....:
('a', 1)
  key1  key2     data1     data2
0    a     1 -0.204708  0.281746
('a', 2)
  key1  key2     data1     data2
1    a     2  0.478943  0.769023
('b', 1)
  key1  key2     data1     data2
4    b     1  1.965781 -1.296221
('b', 2)
  key1  key2    data1     data2
3    b     2 -0.55573  1.007189
```

当然，你可以选择对数据片段做任何你想做的事情。一个可能有用的技巧是将数据片段计算为一个字典：

```
In [34]: pieces = {name: group for name, group in df.groupby("key1")}

In [35]: pieces["b"]
Out[35]: 
  key1  key2     data1     data2
3    b     2 -0.555730  1.007189
4    b     1  1.965781 -1.296221
```

默认情况下，`groupby`在`axis="index"`上分组，但你可以在任何其他轴上分组。例如，我们可以根据列名是否以`"key"`或`"data"`开头来对示例`df`的列进行分组：

```
In [36]: grouped = df.groupby({"key1": "key", "key2": "key",
   ....:                       "data1": "data", "data2": "data"}, axis="columns")
```

我们可以这样打印分组：

```
In [37]: for group_key, group_values in grouped:
   ....:     print(group_key)
   ....:     print(group_values)
   ....:
data
      data1     data2
0 -0.204708  0.281746
1  0.478943  0.769023
2 -0.519439  1.246435
3 -0.555730  1.007189
4  1.965781 -1.296221
5  1.393406  0.274992
6  0.092908  0.228913
key
   key1  key2
0     a     1
1     a     2
2  None     1
3     b     2
4     b     1
5     a  <NA>
6  None     1
```

### 选择列或列子集

使用列名或列名数组对从 DataFrame 创建的 GroupBy 对象进行索引，具有为聚合进行列子集的效果。这意味着：

```
df.groupby("key1")["data1"]
df.groupby("key1")[["data2"]]
```

是以下操作的便捷写法：

```
df["data1"].groupby(df["key1"])
df[["data2"]].groupby(df["key1"])
```

特别是对于大型数据集，可能只需要聚合少数几列。例如，在前面的数据集中，要仅计算`data2`列的均值并以 DataFrame 形式获取结果，我们可以这样写：

```
In [38]: df.groupby(["key1", "key2"])[["data2"]].mean()
Out[38]: 
              data2
key1 key2          
a    1     0.281746
     2     0.769023
b    1    -1.296221
     2     1.007189
```

此索引操作返回的对象，如果传递的是列表或数组，则是分组的 DataFrame；如果只传递单个列名作为标量，则是分组的 Series：

```
In [39]: s_grouped = df.groupby(["key1", "key2"])["data2"]

In [40]: s_grouped
Out[40]: <pandas.core.groupby.generic.SeriesGroupBy object at 0x7fa9270e3520>

In [41]: s_grouped.mean()
Out[41]: 
key1  key2
a     1       0.281746
      2       0.769023
b     1      -1.296221
      2       1.007189
Name: data2, dtype: float64
```

### 使用字典和 Series 进行分组

分组信息可能以数组以外的形式存在。让我们考虑另一个示例 DataFrame：

```
In [42]: people = pd.DataFrame(np.random.standard_normal((5, 5)),
   ....:                       columns=["a", "b", "c", "d", "e"],
   ....:                       index=["Joe", "Steve", "Wanda", "Jill", "Trey"])

In [43]: people.iloc[2:3, [1, 2]] = np.nan # Add a few NA values

In [44]: people
Out[44]: 
              a         b         c         d         e
Joe    1.352917  0.886429 -2.001637 -0.371843  1.669025
Steve -0.438570 -0.539741  0.476985  3.248944 -1.021228
Wanda -0.577087       NaN       NaN  0.523772  0.000940
Jill   1.343810 -0.713544 -0.831154 -2.370232 -1.860761
Trey  -0.860757  0.560145 -1.265934  0.119827 -1.063512
```

现在，假设我有一个列的分组对应关系，并想按组对列求和：

```
In [45]: mapping = {"a": "red", "b": "red", "c": "blue",
   ....:            "d": "blue", "e": "red", "f" : "orange"}
```

现在，你可以从这个字典构造一个数组传递给`groupby`，但我们可以直接传递字典（我包含了键`"f"`以突出显示未使用的分组键是可以的）：

```
In [46]: by_column = people.groupby(mapping, axis="columns")

In [47]: by_column.sum()
Out[47]: 
           blue       red
Joe   -2.373480  3.908371
Steve  3.725929 -1.999539
Wanda  0.523772 -0.576147
Jill  -3.201385 -1.230495
Trey  -1.146107 -1.364125
```

同样的功能也适用于 Series，它可以被视为一个固定大小的映射：

```
In [48]: map_series = pd.Series(mapping)

In [49]: map_series
Out[49]: 
a       red
b       red
c      blue
d      blue
e       red
f    orange
dtype: object

In [50]: people.groupby(map_series, axis="columns").count()
Out[50]: 
       blue  red
Joe       2    3
Steve     2    3
Wanda     1    2
Jill      2    3
Trey      2    3
```

### 使用函数进行分组

使用 Python 函数是定义分组映射的一种更通用的方式，与字典或 Series 相比。作为分组键传递的任何函数都会为每个索引值调用一次（如果使用`axis="columns"`，则为每个列值调用一次），返回值用作分组名称。更具体地说，考虑上一节中的示例 DataFrame，其索引值是人名。假设你想按名字长度分组。虽然你可以计算字符串长度数组，但更简单的方法是直接传递`len`函数：

```
In [51]: people.groupby(len).sum()
Out[51]: 
          a         b         c         d         e
3  1.352917  0.886429 -2.001637 -0.371843  1.669025
4  0.483052 -0.153399 -2.097088 -2.250405 -2.924273
5 -1.015657 -0.539741  0.476985  3.772716 -1.020287
```

将函数与数组、字典或 Series 混合使用没有问题，因为所有内容在内部都会被转换为数组：

```
In [52]: key_list = ["one", "one", "one", "two", "two"]

In [53]: people.groupby([len, key_list]).min()
Out[53]: 
              a         b         c         d         e
3 one  1.352917  0.886429 -2.001637 -0.371843  1.669025
4 two -0.860757 -0.713544 -1.265934 -2.370232 -1.860761
5 one -0.577087 -0.539741  0.476985  0.523772 -1.021228
```

### 按索引级别分组

对于层次索引数据集，最后一个便利功能是能够使用轴索引的其中一个级别进行聚合。让我们看一个例子：



```
In [54]: columns = pd.MultiIndex.from_arrays([["US", "US", "US", "JP", "JP"],
   ....:                                     [1, 3, 5, 1, 3]],
   ....:                                     names=["cty", "tenor"])

In [55]: hier_df = pd.DataFrame(np.random.standard_normal((4, 5)), columns=columns)

In [56]: hier_df
Out[56]: 
cty          US                            JP          
tenor         1         3         5         1         3
0      0.332883 -2.359419 -0.199543 -1.541996 -0.970736
1     -1.307030  0.286350  0.377984 -0.753887  0.331286
2      1.349742  0.069877  0.246674 -0.011862  1.004812
3      1.327195 -0.919262 -1.549106  0.022185  0.758363
```

要按层级分组，请使用 `level` 关键字传递层级编号或名称：

```
In [57]: hier_df.groupby(level="cty", axis="columns").count()
Out[57]: 
cty  JP  US
0     2   3
1     2   3
2     2   3
3     2   3
```

## 10.2 数据聚合

*聚合*是指任何从数组生成标量值的数据转换。前面的例子已经使用了几种聚合方法，包括 `mean`、`count`、`min` 和 `sum`。你可能想知道在 GroupBy 对象上调用 `mean()` 时发生了什么。许多常见的聚合方法，例如 表 10-1 中列出的那些，都有优化的实现。然而，你并不局限于仅使用这一组方法。

表 10-1. 优化的 `groupby` 方法

| 函数名 | 描述 |
| --- | --- |
| `any, all` | 如果任何（一个或多个值）或所有非 NA 值为“真值”，则返回 `True` |
| `count` | 非 NA 值的数量 |
| `cummin, cummax` | 非 NA 值的累积最小值和最大值 |
| `cumsum` | 非 NA 值的累积和 |
| `cumprod` | 非 NA 值的累积积 |
| `first, last` | 第一个和最后一个非 NA 值 |
| `mean` | 非 NA 值的平均值 |
| `median` | 非 NA 值的算术中位数 |
| `min, max` | 非 NA 值的最小值和最大值 |
| `nth` | 检索在数据排序后位于位置 `n` 的值 |
| `ohlc` | 为类似时间序列的数据计算四个“开盘-最高-最低-收盘”统计量 |
| `prod` | 非 NA 值的乘积 |
| `quantile` | 计算样本分位数 |
| `rank` | 非 NA 值的序数排名，类似于调用 `Series.rank` |
| `size` | 计算分组大小，将结果作为 Series 返回 |
| `sum` | 非 NA 值的总和 |
| `std, var` | 样本标准差和方差 |

你可以使用自己设计的聚合函数，此外还可以调用被分组对象上定义的任何方法。例如，`nsmallest` Series 方法从数据中选择最小的请求数量的值。虽然 `nsmallest` 没有为 GroupBy 显式实现，但我们仍然可以使用非优化的实现。在内部，GroupBy 将 Series 切片，为每个片段调用 `piece.nsmallest(n)`，然后将这些结果组装成结果对象：

```
In [58]: df
Out[58]: 
   key1  key2     data1     data2
0     a     1 -0.204708  0.281746
1     a     2  0.478943  0.769023
2  None     1 -0.519439  1.246435
3     b     2 -0.555730  1.007189
4     b     1  1.965781 -1.296221
5     a  <NA>  1.393406  0.274992
6  None     1  0.092908  0.228913

In [59]: grouped = df.groupby("key1")

In [60]: grouped["data1"].nsmallest(2)
Out[60]: 
key1   
a     0   -0.204708
      1    0.478943
b     3   -0.555730
      4    1.965781
Name: data1, dtype: float64
```

要使用自己的聚合函数，请将任何聚合数组的函数传递给 `aggregate` 方法或其简写别名 `agg`：

```
In [61]: def peak_to_peak(arr):
   ....:     return arr.max() - arr.min()

In [62]: grouped.agg(peak_to_peak)
Out[62]: 
      key2     data1     data2
key1                          
a        1  1.598113  0.494031
b        1  2.521511  2.303410
```

你可能注意到，一些方法，如 `describe`，也可以使用，即使严格来说它们不是聚合：

```
In [63]: grouped.describe()
Out[63]: 
      key2                                           data1            ...  \
     count mean       std  min   25%  50%   75%  max count      mean  ...   
key1                                                                  ...   
a      2.0  1.5  0.707107  1.0  1.25  1.5  1.75  2.0   3.0  0.555881  ...   
b      2.0  1.5  0.707107  1.0  1.25  1.5  1.75  2.0   2.0  0.705025  ...   
                         data2                                          \
           75%       max count      mean       std       min       25%   
key1                                                                     
a     0.936175  1.393406   3.0  0.441920  0.283299  0.274992  0.278369   
b     1.335403  1.965781   2.0 -0.144516  1.628757 -1.296221 -0.720368   

           50%       75%       max  
key1                                
a     0.281746  0.525384  0.769023  
b    -0.144516  0.431337  1.007189  
[2 rows x 24 columns]
```

我将在 第 10.3 节，“Apply：通用的拆分-应用-合并” 中更详细地解释这里发生的事情。

> **注意**
> 自定义聚合函数通常比 表 10-1 中的优化函数慢得多。这是因为在构建中间分组数据块时存在一些额外的开销（函数调用、数据重新排列）。

### 按列和多函数应用

让我们回到上一章使用的餐饮小费数据集。使用 `pandas.read_csv` 加载后，我们添加一个小费百分比列：

```
In [64]: tips = pd.read_csv("examples/tips.csv")

In [65]: tips.head()
Out[65]: 
   total_bill   tip smoker  day    time  size
0       16.99  1.01     No  Sun  Dinner     2
1       10.34  1.66     No  Sun  Dinner     3
2       21.01  3.50     No  Sun  Dinner     3
3       23.68  3.31     No  Sun  Dinner     2
4       24.59  3.61     No  Sun  Dinner     4
```

现在我将添加一个 `tip_pct` 列，表示小费占总账单的百分比：

```
In [66]: tips["tip_pct"] = tips["tip"] / tips["total_bill"]

In [67]: tips.head()
Out[67]: 
   total_bill   tip smoker  day    time  size   tip_pct
0       16.99  1.01     No  Sun  Dinner     2  0.059447
1       10.34  1.66     No  Sun  Dinner     3  0.160542
2       21.01  3.50     No  Sun  Dinner     3  0.166587
3       23.68  3.31     No  Sun  Dinner     2  0.139780
4       24.59  3.61     No  Sun  Dinner     4  0.146808
```

正如你已经看到的，聚合 Series 或 DataFrame 的所有列，只需使用 `aggregate`（或 `agg`）并传入所需的函数，或者调用 `mean` 或 `std` 等方法。然而，你可能希望根据列使用不同的函数进行聚合，或者一次使用多个函数。幸运的是，这是可以做到的，我将通过一些例子来说明。首先，我将按 `day` 和 `smoker` 对 `tips` 进行分组：

```
In [68]: grouped = tips.groupby(["day", "smoker"])
```

请注意，对于像 表 10-1 中那样的描述性统计，你可以将函数名作为字符串传递：

```
In [69]: grouped_pct = grouped["tip_pct"]

In [70]: grouped_pct.agg("mean")
Out[70]: 
day   smoker
Fri   No        0.151650
      Yes       0.174783
Sat   No        0.158048
      Yes       0.147906
Sun   No        0.160113
      Yes       0.187250
Thur  No        0.160298
      Yes       0.163863
Name: tip_pct, dtype: float64
```

如果你传递一个函数或函数名的列表，你会得到一个 DataFrame，其列名取自这些函数：



```
In [71]: grouped_pct.agg(["mean", "std", peak_to_peak])
Out[71]: 
                 mean       std  peak_to_peak
day  smoker                                  
Fri  No      0.151650  0.028123      0.067349
     Yes     0.174783  0.051293      0.159925
Sat  No      0.158048  0.039767      0.235193
     Yes     0.147906  0.061375      0.290095
Sun  No      0.160113  0.042347      0.193226
     Yes     0.187250  0.154134      0.644685
Thur No      0.160298  0.038774      0.193350
     Yes     0.163863  0.039389      0.151240
```

这里我们向 `agg` 传入了一个聚合函数列表，以便对数据分组独立进行评估。

你不必接受 GroupBy 赋予列的名称；特别是，`lambda` 函数的名称是 `"<lambda>"`，这使得它们难以识别（你可以通过查看函数的 `__name__` 属性来亲自验证）。因此，如果你传入一个 `(name, function)` 元组列表，每个元组的第一个元素将被用作 DataFrame 的列名（你可以将 2 元组列表视为有序映射）：

```
In [72]: grouped_pct.agg([("average", "mean"), ("stdev", np.std)])
Out[72]: 
              average     stdev
day  smoker                    
Fri  No      0.151650  0.028123
     Yes     0.174783  0.051293
Sat  No      0.158048  0.039767
     Yes     0.147906  0.061375
Sun  No      0.160113  0.042347
     Yes     0.187250  0.154134
Thur No      0.160298  0.038774
     Yes     0.163863  0.039389
```

对于 DataFrame，你有更多的选择，因为你可以指定一个函数列表应用于所有列，或者为不同的列指定不同的函数。首先，假设我们想为 `tip_pct` 和 `total_bill` 列计算相同的三个统计量：

```
In [73]: functions = ["count", "mean", "max"]

In [74]: result = grouped[["tip_pct", "total_bill"]].agg(functions)

In [75]: result
Out[75]: 
            tip_pct                     total_bill                  
              count      mean       max      count       mean    max
day  smoker                                                         
Fri  No           4  0.151650  0.187735          4  18.420000  22.75
     Yes         15  0.174783  0.263480         15  16.813333  40.17
Sat  No          45  0.158048  0.291990         45  19.661778  48.33
     Yes         42  0.147906  0.325733         42  21.276667  50.81
Sun  No          57  0.160113  0.252672         57  20.506667  48.17
     Yes         19  0.187250  0.710345         19  24.120000  45.35
Thur No          45  0.160298  0.266312         45  17.113111  41.19
     Yes         17  0.163863  0.241255         17  19.190588  43.11
```

如你所见，结果 DataFrame 具有层次化列，这与你分别聚合每一列并使用 `concat` 将结果粘合在一起（使用列名作为 `keys` 参数）所得到的结果相同：

```
In [76]: result["tip_pct"]
Out[76]: 
             count      mean       max
day  smoker                           
Fri  No          4  0.151650  0.187735
     Yes        15  0.174783  0.263480
Sat  No         45  0.158048  0.291990
     Yes        42  0.147906  0.325733
Sun  No         57  0.160113  0.252672
     Yes        19  0.187250  0.710345
Thur No         45  0.160298  0.266312
     Yes        17  0.163863  0.241255
```

和之前一样，可以传入带有自定义名称的元组列表：

```
In [77]: ftuples = [("Average", "mean"), ("Variance", np.var)]

In [78]: grouped[["tip_pct", "total_bill"]].agg(ftuples)
Out[78]: 
              tip_pct           total_bill            
              Average  Variance    Average    Variance
day  smoker                                           
Fri  No      0.151650  0.000791  18.420000   25.596333
     Yes     0.174783  0.002631  16.813333   82.562438
Sat  No      0.158048  0.001581  19.661778   79.908965
     Yes     0.147906  0.003767  21.276667  101.387535
Sun  No      0.160113  0.001793  20.506667   66.099980
     Yes     0.187250  0.023757  24.120000  109.046044
Thur No      0.160298  0.001503  17.113111   59.625081
     Yes     0.163863  0.001551  19.190588   69.808518
```

现在，假设你想对一个或多个列应用可能不同的函数。为此，向 `agg` 传入一个字典，该字典包含列名到目前为止列出的任何函数规范的映射：

```
In [79]: grouped.agg({"tip" : np.max, "size" : "sum"})
Out[79]: 
               tip  size
day  smoker             
Fri  No       3.50     9
     Yes      4.73    31
Sat  No       9.00   115
     Yes     10.00   104
Sun  No       6.00   167
     Yes      6.50    49
Thur No       6.70   112
     Yes      5.00    40

In [80]: grouped.agg({"tip_pct" : ["min", "max", "mean", "std"],
   ....:              "size" : "sum"})
Out[80]: 
              tip_pct                               size
                  min       max      mean       std  sum
day  smoker                                             
Fri  No      0.120385  0.187735  0.151650  0.028123    9
     Yes     0.103555  0.263480  0.174783  0.051293   31
Sat  No      0.056797  0.291990  0.158048  0.039767  115
     Yes     0.035638  0.325733  0.147906  0.061375  104
Sun  No      0.059447  0.252672  0.160113  0.042347  167
     Yes     0.065660  0.710345  0.187250  0.154134   49
Thur No      0.072961  0.266312  0.160298  0.038774  112
     Yes     0.090014  0.241255  0.163863  0.039389   40
```

只有当多个函数应用于至少一列时，DataFrame 才会具有层次化列。

### 返回不带行索引的聚合数据

在到目前为止的所有示例中，聚合数据都带有一个索引返回，该索引可能是层次化的，由唯一的分组键组合构成。由于这并不总是理想的，你可以在大多数情况下通过向 `groupby` 传递 `as_index=False` 来禁用此行为：

```
In [81]: tips.groupby(["day", "smoker"], as_index=False).mean()
Out[81]: 
    day smoker  total_bill       tip      size   tip_pct
0   Fri     No   18.420000  2.812500  2.250000  0.151650
1   Fri    Yes   16.813333  2.714000  2.066667  0.174783
2   Sat     No   19.661778  3.102889  2.555556  0.158048
3   Sat    Yes   21.276667  2.875476  2.476190  0.147906
4   Sun     No   20.506667  3.167895  2.929825  0.160113
5   Sun    Yes   24.120000  3.516842  2.578947  0.187250
6  Thur     No   17.113111  2.673778  2.488889  0.160298
7  Thur    Yes   19.190588  3.030000  2.352941  0.163863
```

当然，通过在结果上调用 `reset_index`，总是可以以这种格式获取结果。使用 `as_index=False` 参数可以避免一些不必要的计算。

## 10.3 Apply：通用的拆分-应用-合并

最通用的 GroupBy 方法是 `apply`，这也是本节的主题。`apply` 将被操作的对象拆分成若干块，对每个块调用传入的函数，然后尝试将这些块连接起来。

回到之前的 tipping 数据集，假设你想按组选择前五个 `tip_pct` 值。首先，编写一个函数来选择特定列中具有最大值的行：

```
In [82]: def top(df, n=5, column="tip_pct"):
   ....:     return df.sort_values(column, ascending=False)[:n]

In [83]: top(tips, n=6)
Out[83]: 
     total_bill   tip smoker  day    time  size   tip_pct
172        7.25  5.15    Yes  Sun  Dinner     2  0.710345
178        9.60  4.00    Yes  Sun  Dinner     2  0.416667
67         3.07  1.00    Yes  Sat  Dinner     1  0.325733
232       11.61  3.39     No  Sat  Dinner     2  0.291990
183       23.17  6.50    Yes  Sun  Dinner     4  0.280535
109       14.31  4.00    Yes  Sat  Dinner     2  0.279525
```

现在，如果我们按 `smoker` 分组，并使用此函数调用 `apply`，我们将得到以下结果：



### 抑制分组键

在前面的示例中，你可以看到生成的对象具有一个由分组键以及原始对象各部分的索引组成的层次化索引。你可以通过向 `groupby` 传递 `group_keys=False` 来禁用此功能：

```
In [89]: tips.groupby("smoker", group_keys=False).apply(top)
Out[89]: 
     total_bill   tip smoker   day    time  size   tip_pct
232       11.61  3.39     No   Sat  Dinner     2  0.291990
149        7.51  2.00     No  Thur   Lunch     2  0.266312
51        10.29  2.60     No   Sun  Dinner     2  0.252672
185       20.69  5.00     No   Sun  Dinner     5  0.241663
88        24.71  5.85     No  Thur   Lunch     2  0.236746
172        7.25  5.15    Yes   Sun  Dinner     2  0.710345
178        9.60  4.00    Yes   Sun  Dinner     2  0.416667
67         3.07  1.00    Yes   Sat  Dinner     1  0.325733
183       23.17  6.50    Yes   Sun  Dinner     4  0.280535
109       14.31  4.00    Yes   Sat  Dinner     2  0.279525
```

### 分位数与分箱分析

正如你可能从第 8 章中回忆起的，pandas 提供了一些工具，特别是 `pandas.cut` 和 `pandas.qcut`，用于将数据切分成你选择的箱，或者按样本分位数切分。将这些函数与 `groupby` 结合使用，可以方便地对数据集进行分箱或分位数分析。考虑一个简单的随机数据集，并使用 `pandas.cut` 进行等长分箱分类：

```
In [90]: frame = pd.DataFrame({"data1": np.random.standard_normal(1000),
   ....:                       "data2": np.random.standard_normal(1000)})

In [91]: frame.head()
Out[91]: 
      data1     data2
0 -0.660524 -0.612905
1  0.862580  0.316447
2 -0.010032  0.838295
3  0.050009 -1.034423
4  0.670216  0.434304

In [92]: quartiles = pd.cut(frame["data1"], 4)

In [93]: quartiles.head(10)
Out[93]: 
0     (-1.23, 0.489]
1     (0.489, 2.208]
2     (-1.23, 0.489]
3     (-1.23, 0.489]
4     (0.489, 2.208]
5     (0.489, 2.208]
6     (-1.23, 0.489]
7     (-1.23, 0.489]
8    (-2.956, -1.23]
9     (-1.23, 0.489]
Name: data1, dtype: category
Categories (4, interval[float64, right]): [(-2.956, -1.23] < (-1.23, 0.489] < (0.
489, 2.208] <
                                           (2.208, 3.928]]
```

`cut` 返回的 `Categorical` 对象可以直接传递给 `groupby`。因此，我们可以为分位数计算一组分组统计量，如下所示：

```
In [94]: def get_stats(group):
   ....:     return pd.DataFrame(
   ....:         {"min": group.min(), "max": group.max(),
   ....:         "count": group.count(), "mean": group.mean()}
   ....:     )

In [95]: grouped = frame.groupby(quartiles)

In [96]: grouped.apply(get_stats)
Out[96]: 
                            min       max  count      mean
data1                                                     
(-2.956, -1.23] data1 -2.949343 -1.230179     94 -1.658818
                data2 -3.399312  1.670835     94 -0.033333
(-1.23, 0.489]  data1 -1.228918  0.488675    598 -0.329524
                data2 -2.989741  3.260383    598 -0.002622
(0.489, 2.208]  data1  0.489965  2.200997    298  1.065727
                data2 -3.745356  2.954439    298  0.078249
(2.208, 3.928]  data1  2.212303  3.927528     10  2.644253
                data2 -1.929776  1.765640     10  0.024750
```

请记住，相同的结果也可以用更简单的方式计算：

```
In [97]: grouped.agg(["min", "max", "count", "mean"])
Out[97]: 
                    data1                               data2                  \
                      min       max count      mean       min       max count   
data1                                                                           
(-2.956, -1.23] -2.949343 -1.230179    94 -1.658818 -3.399312  1.670835    94   
(-1.23, 0.489]  -1.228918  0.488675   598 -0.329524 -2.989741  3.260383   598   
(0.489, 2.208]   0.489965  2.200997   298  1.065727 -3.745356  2.954439   298   
(2.208, 3.928]   2.212303  3.927528    10  2.644253 -1.929776  1.765640    10   

                     mean  
data1                      
(-2.956, -1.23] -0.033333  
(-1.23, 0.489]  -0.002622  
(0.489, 2.208]   0.078249  
(2.208, 3.928]   0.024750 
```



这些是等长的分箱；若要基于样本分位数计算等宽分箱，请使用 `pandas.qcut`。我们可以传入 `4` 作为分箱数量来计算样本四分位数，并传入 `labels=False` 以仅获取四分位数索引而非区间：

```
In [98]: quartiles_samp = pd.qcut(frame["data1"], 4, labels=False)

In [99]: quartiles_samp.head()
Out[99]: 
0    1
1    3
2    2
3    2
4    3
Name: data1, dtype: int64

In [100]: grouped = frame.groupby(quartiles_samp)

In [101]: grouped.apply(get_stats)
Out[101]: 
                  min       max  count      mean
data1                                           
0     data1 -2.949343 -0.685484    250 -1.212173
      data2 -3.399312  2.628441    250 -0.027045
1     data1 -0.683066 -0.030280    250 -0.368334
      data2 -2.630247  3.260383    250 -0.027845
2     data1 -0.027734  0.618965    250  0.295812
      data2 -3.056990  2.458842    250  0.014450
3     data1  0.623587  3.927528    250  1.248875
      data2 -3.745356  2.954439    250  0.115899
```

### 示例：使用组特定值填充缺失值

在清理缺失数据时，某些情况下你会使用 `dropna` 删除数据观测值，但在其他情况下，你可能希望使用固定值或从数据中派生的某个值来填充空值（NA）。`fillna` 是合适的工具；例如，这里我用均值填充空值：

```
In [102]: s = pd.Series(np.random.standard_normal(6))

In [103]: s[::2] = np.nan

In [104]: s
Out[104]: 
0         NaN
1    0.227290
2         NaN
3   -2.153545
4         NaN
5   -0.375842
dtype: float64

In [105]: s.fillna(s.mean())
Out[105]: 
0   -0.767366
1    0.227290
2   -0.767366
3   -2.153545
4   -0.767366
5   -0.375842
dtype: float64
```

假设你需要填充的值随组而变化。一种方法是将数据分组，并使用 `apply` 结合一个函数，该函数对每个数据块调用 `fillna`。以下是一些按东部和西部地区划分的美国州的样本数据：

```
In [106]: states = ["Ohio", "New York", "Vermont", "Florida",
   .....:           "Oregon", "Nevada", "California", "Idaho"]

In [107]: group_key = ["East", "East", "East", "East",
   .....:              "West", "West", "West", "West"]

In [108]: data = pd.Series(np.random.standard_normal(8), index=states)

In [109]: data
Out[109]: 
Ohio          0.329939
New York      0.981994
Vermont       1.105913
Florida      -1.613716
Oregon        1.561587
Nevada        0.406510
California    0.359244
Idaho        -0.614436
dtype: float64
```

让我们将数据中的一些值设为缺失：

```
In [110]: data[["Vermont", "Nevada", "Idaho"]] = np.nan

In [111]: data
Out[111]: 
Ohio          0.329939
New York      0.981994
Vermont            NaN
Florida      -1.613716
Oregon        1.561587
Nevada             NaN
California    0.359244
Idaho              NaN
dtype: float64

In [112]: data.groupby(group_key).size()
Out[112]: 
East    4
West    4
dtype: int64

In [113]: data.groupby(group_key).count()
Out[113]: 
East    3
West    2
dtype: int64

In [114]: data.groupby(group_key).mean()
Out[114]: 
East   -0.100594
West    0.960416
dtype: float64
```

我们可以使用组均值来填充 NA 值，如下所示：

```
In [115]: def fill_mean(group):
   .....:     return group.fillna(group.mean())

In [116]: data.groupby(group_key).apply(fill_mean)
Out[116]: 
Ohio          0.329939
New York      0.981994
Vermont      -0.100594
Florida      -1.613716
Oregon        1.561587
Nevada        0.960416
California    0.359244
Idaho         0.960416
dtype: float64
```

在另一种情况下，你可能在代码中预定义了随组变化的填充值。由于组内部设置了 `name` 属性，我们可以利用它：

```
In [117]: fill_values = {"East": 0.5, "West": -1}

In [118]: def fill_func(group):
   .....:     return group.fillna(fill_values[group.name])

In [119]: data.groupby(group_key).apply(fill_func)
Out[119]: 
Ohio          0.329939
New York      0.981994
Vermont       0.500000
Florida      -1.613716
Oregon        1.561587
Nevada       -1.000000
California    0.359244
Idaho        -1.000000
dtype: float64
```

### 示例：随机抽样与排列

假设你想从一个大型数据集中进行随机抽样（有放回或无放回），用于蒙特卡洛模拟或其他应用。执行“抽样”有多种方式；这里我们使用 Series 的 `sample` 方法。

为演示，这里有一种构建一副英式扑克牌的方法：

```
suits = ["H", "S", "C", "D"]  # Hearts, Spades, Clubs, Diamonds
card_val = (list(range(1, 11)) + [10] * 3) * 4
base_names = ["A"] + list(range(2, 11)) + ["J", "K", "Q"]
cards = []
for suit in suits:
    cards.extend(str(num) + suit for num in base_names)

deck = pd.Series(card_val, index=cards)
```

现在我们有一个长度为 52 的 Series，其索引包含牌名，值是在 21 点和其他游戏中使用的点数（为简单起见，我让 A `"A"` 的点数为 1）：

```
In [121]: deck.head(13)
Out[121]: 
AH      1
2H      2
3H      3
4H      4
5H      5
6H      6
7H      7
8H      8
9H      9
10H    10
JH     10
KH     10
QH     10
dtype: int64
```

现在，根据我之前所说，从牌堆中抽取一手五张牌可以写成：

```
In [122]: def draw(deck, n=5):
   .....:     return deck.sample(n)

In [123]: draw(deck)
Out[123]: 
4D     4
QH    10
8S     8
7D     7
9C     9
dtype: int64
```

假设你想从每个花色中随机抽取两张牌。由于花色是每张牌名的最后一个字符，我们可以基于此进行分组并使用 `apply`：

```
In [124]: def get_suit(card):
   .....:     # last letter is suit
   .....:     return card[-1]

In [125]: deck.groupby(get_suit).apply(draw, n=2)
Out[125]: 
C  6C     6
   KC    10
D  7D     7
   3D     3
H  7H     7
   9H     9
S  2S     2
   QS    10
dtype: int64
```

或者，我们可以传入 `group_keys=False` 以删除外层的花色索引，仅保留选中的牌：

```
In [126]: deck.groupby(get_suit, group_keys=False).apply(draw, n=2)
Out[126]: 
AC      1
3C      3
5D      5
4D      4
10H    10
7H      7
QS     10
7S      7
dtype: int64
```

### 示例：组加权平均与相关性

在 `groupby` 的拆分-应用-合并范式下，DataFrame 中列之间或两个 Series 之间的操作，例如组加权平均，是可行的。作为一个例子，考虑这个包含组键、值和一些权重的数据集：

```
In [127]: df = pd.DataFrame({"category": ["a", "a", "a", "a",
   .....:                                 "b", "b", "b", "b"],
   .....:                    "data": np.random.standard_normal(8),
   .....:                    "weights": np.random.uniform(size=8)})

In [128]: df
Out[128]: 
  category      data   weights
0        a -1.691656  0.955905
1        a  0.511622  0.012745
2        a -0.401675  0.137009
3        a  0.968578  0.763037
4        b -1.818215  0.492472
5        b  0.279963  0.832908
6        b -0.200819  0.658331
7        b -0.217221  0.612009
```

那么按 `category` 计算的加权平均将是：

```
In [129]: grouped = df.groupby("category")

In [130]: def get_wavg(group):
   .....:     return np.average(group["data"], weights=group["weights"])

In [131]: grouped.apply(get_wavg)
Out[131]: 
category
a   -0.495807
b   -0.357273
dtype: float64
```

作为另一个例子，考虑一个最初来自雅虎财经的金融数据集，包含几只股票和标普 500 指数（`SPX` 代码）的每日收盘价：



## 10.4 分组转换与“展开式”分组聚合

在第 10.3 节“Apply：通用的拆分-应用-合并”中，我们探讨了分组操作中用于执行转换的`apply`方法。还有另一个内置方法叫做`transform`，它与`apply`类似，但对你能使用的函数类型施加了更多约束：

*   它可以生成一个标量值，该值会被广播到分组的形状。

*   它可以生成一个与输入分组形状相同的对象。

*   它绝不能修改其输入。

让我们考虑一个简单的例子来说明：

```
In [144]: df = pd.DataFrame({'key': ['a', 'b', 'c'] * 4,
   .....:                    'value': np.arange(12.)})

In [145]: df
Out[145]: 
   key  value
0    a    0.0
1    b    1.0
2    c    2.0
3    a    3.0
4    b    4.0
5    c    5.0
6    a    6.0
7    b    7.0
8    c    8.0
9    a    9.0
10   b   10.0
11   c   11.0
```

以下是按`key`分组的均值：

```
In [146]: g = df.groupby('key')['value']

In [147]: g.mean()
Out[147]: 
key
a    4.5
b    5.5
c    6.5
Name: value, dtype: float64
```

假设我们想要生成一个与`df['value']`形状相同的 Series，但其值被替换为按`'key'`分组的平均值。我们可以将一个计算单个分组均值的函数传递给`transform`：

```
In [148]: def get_mean(group):
   .....:     return group.mean()

In [149]: g.transform(get_mean)
Out[149]: 
0     4.5
1     5.5
2     6.5
3     4.5
4     5.5
5     6.5
6     4.5
7     5.5
8     6.5
9     4.5
10    5.5
11    6.5
Name: value, dtype: float64
```

对于内置的聚合函数，我们可以像使用 GroupBy 的`agg`方法一样传递一个字符串别名：

```
In [150]: g.transform('mean')
Out[150]: 
0     4.5
1     5.5
2     6.5
3     4.5
4     5.5
5     6.5
6     4.5
7     5.5
8     6.5
9     4.5
10    5.5
11    6.5
Name: value, dtype: float64
```

与`apply`类似，`transform`也适用于返回 Series 的函数，但结果必须与输入大小相同。例如，我们可以使用一个辅助函数将每个分组乘以 2：

```
In [151]: def times_two(group):
   .....:     return group * 2

In [152]: g.transform(times_two)
Out[152]: 
0      0.0
1      2.0
2      4.0
3      6.0
4      8.0
5     10.0
6     12.0
7     14.0
8     16.0
9     18.0
10    20.0
11    22.0
Name: value, dtype: float64
```

作为一个更复杂的例子，我们可以计算每个分组的降序排名：

```
In [153]: def get_ranks(group):
   .....:     return group.rank(ascending=False)

In [154]: g.transform(get_ranks)
Out[154]: 
0     4.0
1     4.0
2     4.0
3     3.0
4     3.0
5     3.0
6     2.0
7     2.0
8     2.0
9     1.0
10    1.0
11    1.0
Name: value, dtype: float64
```

考虑一个由简单聚合组成的分组转换函数：

```
In [155]: def normalize(x):
   .....:     return (x - x.mean()) / x.std()
```

在这种情况下，我们可以使用`transform`或`apply`获得等效的结果：

```
In [156]: g.transform(normalize)
Out[156]: 
0    -1.161895
1    -1.161895
2    -1.161895
3    -0.387298
4    -0.387298
5    -0.387298
6     0.387298
7     0.387298
8     0.387298
9     1.161895
10    1.161895
11    1.161895
Name: value, dtype: float64

In [157]: g.apply(normalize)
Out[157]: 
0    -1.161895
1    -1.161895
2    -1.161895
3    -0.387298
4    -0.387298
5    -0.387298
6     0.387298
7     0.387298
8     0.387298
9     1.161895
10    1.161895
11    1.161895
Name: value, dtype: float64
```

像`'mean'`或`'sum'`这样的内置聚合函数通常比通用的`apply`函数快得多。当与`transform`一起使用时，这些函数也有一个“快速路径”。这允许我们执行所谓的*展开式*分组操作：

```
In [158]: g.transform('mean')
Out[158]: 
0     4.5
1     5.5
2     6.5
3     4.5
4     5.5
5     6.5
6     4.5
7     5.5
8     6.5
9     4.5
10    5.5
11    6.5
Name: value, dtype: float64

In [159]: normalized = (df['value'] - g.transform('mean')) / g.transform('std')

In [160]: normalized
Out[160]: 
0    -1.161895
1    -1.161895
2    -1.161895
3    -0.387298
4    -0.387298
5    -0.387298
6     0.387298
7     0.387298
8     0.387298
9     1.161895
10    1.161895
11    1.161895
Name: value, dtype: float64
```

### 示例：分组线性回归

与上一个示例主题相同，你可以使用`groupby`执行更复杂的分组统计分析，只要函数返回 pandas 对象或标量值即可。例如，我可以定义以下`regress`函数（使用`statsmodels`计量经济学库），该函数对每个数据块执行普通最小二乘（OLS）回归：

```
import statsmodels.api as sm
def regress(data, yvar=None, xvars=None):
    Y = data[yvar]
    X = data[xvars]
    X["intercept"] = 1.
    result = sm.OLS(Y, X).fit()
    return result.params
```

如果你还没有安装`statsmodels`，可以使用 conda 安装：

```
conda install statsmodels
```

现在，要运行`AAPL`对`SPX`回报率的年度线性回归，请执行：

```
In [143]: by_year.apply(regress, yvar="AAPL", xvars=["SPX"])
Out[143]: 
           SPX  intercept
2003  1.195406   0.000710
2004  1.363463   0.004201
2005  1.766415   0.003246
2006  1.645496   0.000080
2007  1.198761   0.003438
2008  0.968016  -0.001110
2009  0.879103   0.002954
2010  1.052608   0.001261
2011  0.806605   0.001514
```

### 计算与 SPX 的年度相关性

DataFrame 的`info()`方法是获取 DataFrame 内容概览的便捷方式。

一个可能感兴趣的任务是计算一个 DataFrame，其中包含每日回报率（由百分比变化计算得出）与`SPX`的年度相关性。作为一种方法，我们首先创建一个函数，计算每列与`"SPX"`列的成对相关性：

```
In [135]: def spx_corr(group):
   .....:     return group.corrwith(group["SPX"])
```

接下来，我们使用`pct_change`计算`close_px`的百分比变化：

```
In [136]: rets = close_px.pct_change().dropna()
```

最后，我们按年份对这些百分比变化进行分组，这可以通过一个单行函数从每个行标签中提取，该函数返回每个`datetime`标签的`year`属性：

```
In [137]: def get_year(x):
   .....:     return x.year

In [138]: by_year = rets.groupby(get_year)

In [139]: by_year.apply(spx_corr)
Out[139]: 
          AAPL      MSFT       XOM  SPX
2003  0.541124  0.745174  0.661265  1.0
2004  0.374283  0.588531  0.557742  1.0
2005  0.467540  0.562374  0.631010  1.0
2006  0.428267  0.406126  0.518514  1.0
2007  0.508118  0.658770  0.786264  1.0
2008  0.681434  0.804626  0.828303  1.0
2009  0.707103  0.654902  0.797921  1.0
2010  0.710105  0.730118  0.839057  1.0
2011  0.691931  0.800996  0.859975  1.0
```

你也可以计算列间相关性。这里我们计算苹果公司和微软公司之间的年度相关性：

```
In [140]: def corr_aapl_msft(group):
   .....:     return group["AAPL"].corr(group["MSFT"])

In [141]: by_year.apply(corr_aapl_msft)
Out[141]: 
2003    0.480868
2004    0.259024
2005    0.300093
2006    0.161735
2007    0.417738
2008    0.611901
2009    0.432738
2010    0.571946
2011    0.581987
dtype: float64
```

### 加载和检查数据

```
In [132]: close_px = pd.read_csv("examples/stock_px.csv", parse_dates=True,
   .....:                        index_col=0)

In [133]: close_px.info()
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 2214 entries, 2003-01-02 to 2011-10-14
Data columns (total 4 columns):
 #   Column  Non-Null Count  Dtype  
---   ------  --------------  -----  
 0   AAPL    2214 non-null   float64
 1   MSFT    2214 non-null   float64
 2   XOM     2214 non-null   float64
 3   SPX     2214 non-null   float64
dtypes: float64(4)
memory usage: 86.5 KB

In [134]: close_px.tail(4)
Out[134]: 
              AAPL   MSFT    XOM      SPX
2011-10-11  400.29  27.00  76.27  1195.54
2011-10-12  402.19  26.96  77.16  1207.25
2011-10-13  408.43  27.18  76.37  1203.66
2011-10-14  422.00  27.27  78.11  1224.58
```



在这里，我们是在对多个 `GroupBy` 操作的输出进行算术运算，而不是编写一个函数并将其传递给 `groupby(...).apply`。这就是所谓的“解包”（unwrapped）的含义。

虽然一个解包的分组操作可能涉及多个分组聚合，但向量化操作的整体优势通常会超过这一点。

## 10.5 数据透视表与交叉表

*数据透视表*是一种在电子表格程序和其他数据分析软件中常见的数据汇总工具。它通过一个或多个键对数据表进行聚合，将数据排列成一个矩形，其中一些分组键沿行排列，另一些沿列排列。Python 中 pandas 的数据透视表是通过本章描述的 `groupby` 功能实现的，并结合了利用层次化索引的重塑操作。`DataFrame` 也有一个 `pivot_table` 方法，同时还有一个顶层的 `pandas.pivot_table` 函数。除了为 `groupby` 提供一个便捷接口外，`pivot_table` 还可以添加部分总计，也称为 *边际汇总*。

回到小费数据集，假设你想计算一个按 `day` 和 `smoker` 在行上排列的分组均值表（`pivot_table` 默认的聚合类型）：

```
In [161]: tips.head()
Out[161]: 
   total_bill   tip smoker  day    time  size   tip_pct
0       16.99  1.01     No  Sun  Dinner     2  0.059447
1       10.34  1.66     No  Sun  Dinner     3  0.160542
2       21.01  3.50     No  Sun  Dinner     3  0.166587
3       23.68  3.31     No  Sun  Dinner     2  0.139780
4       24.59  3.61     No  Sun  Dinner     4  0.146808

In [162]: tips.pivot_table(index=["day", "smoker"])
Out[162]: 
                 size       tip   tip_pct  total_bill
day  smoker                                          
Fri  No      2.250000  2.812500  0.151650   18.420000
     Yes     2.066667  2.714000  0.174783   16.813333
Sat  No      2.555556  3.102889  0.158048   19.661778
     Yes     2.476190  2.875476  0.147906   21.276667
Sun  No      2.929825  3.167895  0.160113   20.506667
     Yes     2.578947  3.516842  0.187250   24.120000
Thur No      2.488889  2.673778  0.160298   17.113111
     Yes     2.352941  3.030000  0.163863   19.190588
```

这本可以直接用 `groupby` 实现，使用 `tips.groupby(["day", "smoker"]).mean()`。现在，假设我们只想计算 `tip_pct` 和 `size` 的平均值，并且还要按 `time` 进行分组。我将把 `smoker` 放在表格的列中，把 `time` 和 `day` 放在行中：

```
In [163]: tips.pivot_table(index=["time", "day"], columns="smoker",
   .....:                  values=["tip_pct", "size"])
Out[163]: 
                 size             tip_pct          
smoker             No       Yes        No       Yes
time   day                                         
Dinner Fri   2.000000  2.222222  0.139622  0.165347
       Sat   2.555556  2.476190  0.158048  0.147906
       Sun   2.929825  2.578947  0.160113  0.187250
       Thur  2.000000       NaN  0.159744       NaN
Lunch  Fri   3.000000  1.833333  0.187735  0.188937
       Thur  2.500000  2.352941  0.160311  0.163863
```

我们可以通过传递 `margins=True` 来扩展此表以包含部分总计。这将添加 `All` 行和列标签，其对应的值是单一层级内所有数据的分组统计量：

```
In [164]: tips.pivot_table(index=["time", "day"], columns="smoker",
   .....:                  values=["tip_pct", "size"], margins=True)
Out[164]: 
                 size                       tip_pct                    
smoker             No       Yes       All        No       Yes       All
time   day                                                             
Dinner Fri   2.000000  2.222222  2.166667  0.139622  0.165347  0.158916
       Sat   2.555556  2.476190  2.517241  0.158048  0.147906  0.153152
       Sun   2.929825  2.578947  2.842105  0.160113  0.187250  0.166897
       Thur  2.000000       NaN  2.000000  0.159744       NaN  0.159744
Lunch  Fri   3.000000  1.833333  2.000000  0.187735  0.188937  0.188765
       Thur  2.500000  2.352941  2.459016  0.160311  0.163863  0.161301
All          2.668874  2.408602  2.569672  0.159328  0.163196  0.160803
```

这里的 `All` 值是未考虑吸烟者与非吸烟者（`All` 列）或行上两个分组层级中的任何一个（`All` 行）的均值。

要使用除 `mean` 以外的聚合函数，请将其传递给 `aggfunc` 关键字参数。例如，`"count"` 或 `len` 将给你一个分组大小的交叉表（计数或频率）（尽管 `"count"` 会从数据组内的计数中排除空值，而 `len` 不会）：

```
In [165]: tips.pivot_table(index=["time", "smoker"], columns="day",
   .....:                  values="tip_pct", aggfunc=len, margins=True)
Out[165]: 
day             Fri   Sat   Sun  Thur  All
time   smoker                             
Dinner No       3.0  45.0  57.0   1.0  106
       Yes      9.0  42.0  19.0   NaN   70
Lunch  No       1.0   NaN   NaN  44.0   45
       Yes      6.0   NaN   NaN  17.0   23
All            19.0  87.0  76.0  62.0  244
```

如果某些组合为空（或为 NA），你可能希望传递一个 `fill_value`：

```
In [166]: tips.pivot_table(index=["time", "size", "smoker"], columns="day",
   .....:                  values="tip_pct", fill_value=0)
Out[166]: 
day                      Fri       Sat       Sun      Thur
time   size smoker                                        
Dinner 1    No      0.000000  0.137931  0.000000  0.000000
            Yes     0.000000  0.325733  0.000000  0.000000
       2    No      0.139622  0.162705  0.168859  0.159744
            Yes     0.171297  0.148668  0.207893  0.000000
       3    No      0.000000  0.154661  0.152663  0.000000
...                      ...       ...       ...       ...
Lunch  3    Yes     0.000000  0.000000  0.000000  0.204952
       4    No      0.000000  0.000000  0.000000  0.138919
            Yes     0.000000  0.000000  0.000000  0.155410
       5    No      0.000000  0.000000  0.000000  0.121389
       6    No      0.000000  0.000000  0.000000  0.173706
[21 rows x 4 columns]
```

有关 `pivot_table` 选项的摘要，请参见 表 10-2。

表 10-2. `pivot_table` 选项

| 参数 | 描述 |
| --- | --- |
| `values` | 要聚合的列名；默认聚合所有数值列 |
| `index` | 用于在结果透视表的行上分组的列名或其他分组键 |
| `columns` | 用于在结果透视表的列上分组的列名或其他分组键 |
| `aggfunc` | 聚合函数或函数列表（默认为 `"mean"`）；可以是 `groupby` 上下文中有效的任何函数 |
| `fill_value` | 替换结果表中的缺失值 |
| `dropna` | 如果为 `True`，则不包含所有条目均为 `NA` 的列 |
| `margins` | 添加行/列小计和总计（默认为 `False`） |
| `margins_name` | 当传递 `margins=True` 时，用于边际行/列标签的名称；默认为 `"All"` |
| `observed` | 对于 `Categorical` 分组键，如果为 `True`，则仅显示键中观察到的类别值，而不是所有类别 |

### 交叉表：Crosstab

*交叉表*（或简称 *crosstab*）是数据透视表的一种特殊情况，用于计算分组频率。下面是一个例子：

```
In [167]: from io import StringIO

In [168]: data = """Sample  Nationality  Handedness
   .....: 1   USA  Right-handed
   .....: 2   Japan    Left-handed
   .....: 3   USA  Right-handed
   .....: 4   Japan    Right-handed
   .....: 5   Japan    Left-handed
   .....: 6   Japan    Right-handed
   .....: 7   USA  Right-handed
   .....: 8   USA  Left-handed
   .....: 9   Japan    Right-handed
   .....: 10  USA  Right-handed"""
   .....:

In [169]: data = pd.read_table(StringIO(data), sep="\s+")
```



```
In [170]: data
Out[170]: 
   Sample Nationality    Handedness
0       1         USA  Right-handed
1       2       Japan   Left-handed
2       3         USA  Right-handed
3       4       Japan  Right-handed
4       5       Japan   Left-handed
5       6       Japan  Right-handed
6       7         USA  Right-handed
7       8         USA   Left-handed
8       9       Japan  Right-handed
9      10         USA  Right-handed
```

作为某项调查分析的一部分，我们可能希望按国籍和用手习惯来汇总这些数据。你可以使用 `pivot_table` 来完成，但 `pandas.crosstab` 函数可能更方便：

```
In [171]: pd.crosstab(data["Nationality"], data["Handedness"], margins=True)
Out[171]: 
Handedness   Left-handed  Right-handed  All
Nationality                                
Japan                  2             3    5
USA                    1             4    5
All                    3             7   10
```

`crosstab` 的前两个参数可以是数组、Series 或数组列表。例如在小费数据中：

```
In [172]: pd.crosstab([tips["time"], tips["day"]], tips["smoker"], margins=True)
Out[172]: 
smoker        No  Yes  All
time   day                
Dinner Fri     3    9   12
       Sat    45   42   87
       Sun    57   19   76
       Thur    1    0    1
Lunch  Fri     1    6    7
       Thur   44   17   61
All          151   93  244
```

## 10.6 结论

掌握 pandas 的数据分组工具有助于数据清洗、建模或统计分析工作。在第 13 章中，我们将通过真实数据查看更多 `groupby` 的应用示例。

下一章，我们将把注意力转向时间序列数据。

# 第 11 章. 时间序列

时间序列数据是许多不同领域（如金融、经济学、生态学、神经科学和物理学）中一种重要的结构化数据形式。任何在多个时间点上重复记录的事物都构成一个时间序列。许多时间序列是*固定频率*的，也就是说数据点根据某种规则（例如每 15 秒、每 5 分钟或每月一次）在固定间隔发生。时间序列也可以是*不规则*的，没有固定的时间单位或单位间的偏移量。如何标记和引用时间序列数据取决于具体应用，你可能会遇到以下几种情况：

- **时间戳**：特定的时间点。
- **固定周期**：例如 2017 年 1 月整月，或 2020 年全年。
- **时间间隔**：由起始和结束时间戳表示。周期可以看作是间隔的特例。
- **实验或经过时间**：每个时间戳是相对于特定起始时间（例如，从饼干放入烤箱开始每秒的直径）的度量，从 0 开始。

在本章中，我主要关注前三种类型的时间序列，尽管许多技术也可以应用于实验时间序列，其中索引可以是表示从实验开始经过时间的整数或浮点数。最简单的时间序列是以时间戳为索引的。

> **提示**
> pandas 还支持基于时间增量的索引，这是表示实验或经过时间的有用方式。本书不探讨时间增量索引，但你可以在 [pandas 文档](https://pandas.pydata.org)中了解更多。

pandas 提供了许多内置的时间序列工具和算法。你可以高效地处理大型时间序列，对不规则和固定频率的时间序列进行切片、聚合和重采样。其中一些工具对金融和经济学应用很有用，但你当然也可以用它们来分析服务器日志数据。

与本书其他章节一样，我们首先导入 NumPy 和 pandas：

```
In [12]: import numpy as np

In [13]: import pandas as pd
```

## 11.1 日期和时间数据类型及工具

Python 标准库包含用于日期和时间数据的数据类型，以及日历相关功能。`datetime`、`time` 和 `calendar` 模块是主要的起点。`datetime.datetime` 类型，或简称为 `datetime`，被广泛使用：

```
In [14]: from datetime import datetime

In [15]: now = datetime.now()

In [16]: now
Out[16]: datetime.datetime(2022, 8, 12, 14, 9, 11, 337033)

In [17]: now.year, now.month, now.day
Out[17]: (2022, 8, 12)
```

`datetime` 存储日期和时间，精确到微秒。`datetime.timedelta`，或简称为 `timedelta`，表示两个 `datetime` 对象之间的时间差：

```
In [18]: delta = datetime(2011, 1, 7) - datetime(2008, 6, 24, 8, 15)

In [19]: delta
Out[19]: datetime.timedelta(days=926, seconds=56700)

In [20]: delta.days
Out[20]: 926

In [21]: delta.seconds
Out[21]: 56700
```

你可以将 `timedelta` 或其倍数加（或减）到 `datetime` 对象上，以产生一个新的偏移对象：

```
In [22]: from datetime import timedelta

In [23]: start = datetime(2011, 1, 7)

In [24]: start + timedelta(12)
Out[24]: datetime.datetime(2011, 1, 19, 0, 0)

In [25]: start - 2 * timedelta(12)
Out[25]: datetime.datetime(2010, 12, 14, 0, 0)
```

表 11-1 总结了 `datetime` 模块中的数据类型。虽然本章主要关注 pandas 中的数据类型和更高级的时间序列操作，但你可能会在 Python 的许多其他地方遇到基于 `datetime` 的类型。

### 表 11-1. `datetime` 模块中的类型

| 类型 | 描述 |
| --- | --- |
| `date` | 使用公历存储日历日期（年、月、日） |
| `time` | 存储一天中的时间，包括小时、分钟、秒和微秒 |
| `datetime` | 同时存储日期和时间 |
| `timedelta` | 两个 `datetime` 值之间的差值（以天、秒和微秒为单位） |
| `tzinfo` | 存储时区信息的基类 |

### 字符串与日期时间之间的转换

你可以使用 `str` 或 `strftime` 方法，通过传递格式规范，将 `datetime` 对象和 pandas `Timestamp` 对象（我稍后会介绍）格式化为字符串：

```
In [26]: stamp = datetime(2011, 1, 3)

In [27]: str(stamp)
Out[27]: '2011-01-03 00:00:00'

In [28]: stamp.strftime("%Y-%m-%d")
Out[28]: '2011-01-03'
```

完整的格式代码列表请参见表 11-2。

### 表 11-2. `datetime` 格式规范（兼容 ISO C89）

| 类型 | 描述 |
| --- | --- |
| `%Y` | 四位数年份 |
| `%y` | 两位数年份 |
| `%m` | 两位数月份 [01, 12] |
| `%d` | 两位数日期 [01, 31] |
| `%H` | 小时（24 小时制） [00, 23] |
| `%I` | 小时（12 小时制） [01, 12] |
| `%M` | 两位数分钟 [00, 59] |
| `%S` | 秒 [00, 61]（秒 60、61 用于处理闰秒） |
| `%f` | 微秒，整数，零填充（从 000000 到 999999） |
| `%j` | 一年中的第几天，零填充整数（从 001 到 336） |
| `%w` | 星期几，整数 [0（星期日）, 6] |
| `%u` | 星期几，整数，从 1 开始，其中 1 是星期一。 |
| `%U` | 一年中的周数 [00, 53]；星期日被视为一周的第一天，一年中第一个星期日之前的天数为“第 0 周” |
| `%W` | 一年中的周数 [00, 53]；星期一被视为一周的第一天，一年中第一个星期一之前的天数为“第 0 周” |
| `%z` | UTC 时区偏移量，格式为 `+HHMM` 或 `-HHMM`；如果时区未知则为空 |
| `%Z` | 时区名称，字符串，如果没有时区则为空字符串 |
| `%F` | `%Y-%m-%d` 的快捷方式（例如 `2012-4-18`） |
| `%D` | `%m/%d/%y` 的快捷方式（例如 `04/18/12`） |

你可以使用许多相同的格式代码，通过 `datetime.strptime` 将字符串转换为日期（但有些代码，如 `%F`，不能使用）：



```
In [29]: value = "2011-01-03"

In [30]: datetime.strptime(value, "%Y-%m-%d")
Out[30]: datetime.datetime(2011, 1, 3, 0, 0)

In [31]: datestrs = ["7/6/2011", "8/6/2011"]

In [32]: [datetime.strptime(x, "%m/%d/%Y") for x in datestrs]
Out[32]: 
[datetime.datetime(2011, 7, 6, 0, 0),
 datetime.datetime(2011, 8, 6, 0, 0)]
```

`datetime.strptime` 是解析已知格式日期的一种方法。

pandas 通常面向处理日期数组，无论是用作轴索引还是 DataFrame 中的列。`pandas.to_datetime` 方法可以解析多种不同的日期表示形式。标准日期格式（如 ISO 8601）可以快速解析：

```
In [33]: datestrs = ["2011-07-06 12:00:00", "2011-08-06 00:00:00"]

In [34]: pd.to_datetime(datestrs)
Out[34]: DatetimeIndex(['2011-07-06 12:00:00', '2011-08-06 00:00:00'], dtype='dat
etime64[ns]', freq=None)
```

它还能处理应被视为缺失值（`None`、空字符串等）的值：

```
In [35]: idx = pd.to_datetime(datestrs + [None])

In [36]: idx
Out[36]: DatetimeIndex(['2011-07-06 12:00:00', '2011-08-06 00:00:00', 'NaT'], dty
pe='datetime64[ns]', freq=None)

In [37]: idx[2]
Out[37]: NaT

In [38]: pd.isna(idx)
Out[38]: array([False, False,  True])
```

`NaT`（Not a Time）是 pandas 中时间戳数据的空值。

**注意**

`dateutil.parser` 是一个有用但不完美的工具。值得注意的是，它会将一些你可能不希望被识别为日期的字符串解析为日期；例如，`"42"` 会被解析为年份 `2042`，并使用今天的日历日期。

`datetime` 对象还为其他国家或语言的系统提供了许多特定于区域设置的格式化选项。例如，德语或法语系统上的缩写月份名称将与英语系统不同。有关列表，请参见 表 11-3。

表 11-3. 特定于区域设置的日期格式

| 类型 | 描述 |
| --- | --- |
| `%a` | 缩写的星期名称 |
| `%A` | 完整的星期名称 |
| `%b` | 缩写的月份名称 |
| `%B` | 完整的月份名称 |
| `%c` | 完整的日期和时间（例如，‘Tue 01 May 2012 04:20:57 PM’） |
| `%p` | AM 或 PM 的区域设置等效项 |
| `%x` | 适合区域设置的格式化日期（例如，在美国，2012 年 5 月 1 日显示为 ’05/01/2012’） |
| `%X` | 适合区域设置的时间（例如，’04:24:12 PM’） |

## 11.2 时间序列基础

pandas 中一种基本的时间序列对象是按时间戳索引的 Series，在 pandas 之外通常表示为 Python 字符串或 `datetime` 对象：

```
In [39]: dates = [datetime(2011, 1, 2), datetime(2011, 1, 5),
   ....:          datetime(2011, 1, 7), datetime(2011, 1, 8),
   ....:          datetime(2011, 1, 10), datetime(2011, 1, 12)]

In [40]: ts = pd.Series(np.random.standard_normal(6), index=dates)

In [41]: ts
Out[41]: 
2011-01-02   -0.204708
2011-01-05    0.478943
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
2011-01-12    1.393406
dtype: float64
```

在底层，这些 `datetime` 对象已被放入 `DatetimeIndex` 中：

```
In [42]: ts.index
Out[42]: 
DatetimeIndex(['2011-01-02', '2011-01-05', '2011-01-07', '2011-01-08',
               '2011-01-10', '2011-01-12'],
              dtype='datetime64[ns]', freq=None)
```

与其他 Series 一样，不同索引的时间序列之间的算术运算会自动按日期对齐：

```
In [43]: ts + ts[::2]
Out[43]: 
2011-01-02   -0.409415
2011-01-05         NaN
2011-01-07   -1.038877
2011-01-08         NaN
2011-01-10    3.931561
2011-01-12         NaN
dtype: float64
```

回想一下，`ts[::2]` 选择 `ts` 中的每个第二个元素。

pandas 使用 NumPy 的 `datetime64` 数据类型以纳秒精度存储时间戳：

```
In [44]: ts.index.dtype
Out[44]: dtype('<M8[ns]')
```

`DatetimeIndex` 中的标量值是 pandas 的 `Timestamp` 对象：

```
In [45]: stamp = ts.index[0]

In [46]: stamp
Out[46]: Timestamp('2011-01-02 00:00:00')
```

`pandas.Timestamp` 可以在大多数使用 `datetime` 对象的地方替代使用。然而，反过来并不成立，因为 `pandas.Timestamp` 可以存储纳秒精度的数据，而 `datetime` 只能存储到微秒。此外，`pandas.Timestamp` 可以存储频率信息（如果有的话），并且知道如何进行时区转换和其他类型的操作。关于这两点的更多信息将在 第 11.4 节，“时区处理” 中介绍。

### 索引、选择、子集

当基于标签索引和选择数据时，时间序列的行为与其他 Series 类似：

```
In [47]: stamp = ts.index[2]

In [48]: ts[stamp]
Out[48]: -0.5194387150567381
```

为了方便，你也可以传递一个可解释为日期的字符串：

```
In [49]: ts["2011-01-10"]
Out[49]: 1.9657805725027142
```

对于较长的时间序列，可以传递年份或仅年份和月份来轻松选择数据切片（`pandas.date_range` 在 “生成日期范围” 中有更详细的讨论）：

```
In [50]: longer_ts = pd.Series(np.random.standard_normal(1000),
   ....:                       index=pd.date_range("2000-01-01", periods=1000))

In [51]: longer_ts
Out[51]: 
2000-01-01    0.092908
2000-01-02    0.281746
2000-01-03    0.769023
2000-01-04    1.246435
2000-01-05    1.007189
                ...   
2002-09-22    0.930944
2002-09-23   -0.811676
2002-09-24   -1.830156
2002-09-25   -0.138730
2002-09-26    0.334088
Freq: D, Length: 1000, dtype: float64

In [52]: longer_ts["2001"]
Out[52]: 
2001-01-01    1.599534
2001-01-02    0.474071
2001-01-03    0.151326
2001-01-04   -0.542173
2001-01-05   -0.475496
                ...   
2001-12-27    0.057874
2001-12-28   -0.433739
2001-12-29    0.092698
2001-12-30   -1.397820
2001-12-31    1.457823
Freq: D, Length: 365, dtype: float64
```

这里，字符串 `"2001"` 被解释为年份并选择该时间段。如果你指定月份，这也适用：

```
In [53]: longer_ts["2001-05"]
Out[53]: 
2001-05-01   -0.622547
2001-05-02    0.936289
2001-05-03    0.750018
2001-05-04   -0.056715
2001-05-05    2.300675
                ...   
2001-05-27    0.235477
2001-05-28    0.111835
2001-05-29   -1.251504
2001-05-30   -2.949343
2001-05-31    0.634634
Freq: D, Length: 31, dtype: float64
```

使用 `datetime` 对象进行切片也有效：

```
In [54]: ts[datetime(2011, 1, 7):]
Out[54]: 
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
2011-01-12    1.393406
dtype: float64

In [55]: ts[datetime(2011, 1, 7):datetime(2011, 1, 10)]
Out[55]: 
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
dtype: float64
```

由于大多数时间序列数据是按时间顺序排列的，你可以使用时间序列中不包含的时间戳进行切片以执行范围查询：

```
In [56]: ts
Out[56]: 
2011-01-02   -0.204708
2011-01-05    0.478943
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
2011-01-12    1.393406
dtype: float64

In [57]: ts["2011-01-06":"2011-01-11"]
Out[57]: 
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
dtype: float64
```

如前所述，你可以传递字符串日期、`datetime` 或时间戳。请记住，以这种方式切片会产生源时间序列的视图，就像切片 NumPy 数组一样。这意味着不会复制数据，并且对切片的修改将反映在原始数据中。

有一个等效的实例方法 `truncate`，可以在两个日期之间切片 Series：

```
In [58]: ts.truncate(after="2011-01-09")
Out[58]: 
2011-01-02   -0.204708
2011-01-05    0.478943
2011-01-07   -0.519439
2011-01-08   -0.555730
dtype: float64
```

所有这些对于 DataFrame 也成立，对其行进行索引。



```
In [59]: dates = pd.date_range("2000-01-01", periods=100, freq="W-WED")

In [60]: long_df = pd.DataFrame(np.random.standard_normal((100, 4)),
   ....:                        index=dates,
   ....:                        columns=["Colorado", "Texas",
   ....:                                 "New York", "Ohio"])

In [61]: long_df.loc["2001-05"]
Out[61]: 
            Colorado     Texas  New York      Ohio
2001-05-02 -0.006045  0.490094 -0.277186 -0.707213
2001-05-09 -0.560107  2.735527  0.927335  1.513906
2001-05-16  0.538600  1.273768  0.667876 -0.969206
2001-05-23  1.676091 -0.817649  0.050188  1.951312
2001-05-30  3.260383  0.963301  1.201206 -1.852001
```

### 具有重复索引的时间序列

在某些应用中，可能会有多个数据观测值落在特定的时间戳上。下面是一个示例：

```
In [62]: dates = pd.DatetimeIndex(["2000-01-01", "2000-01-02", "2000-01-02",
   ....:                           "2000-01-02", "2000-01-03"])

In [63]: dup_ts = pd.Series(np.arange(5), index=dates)

In [64]: dup_ts
Out[64]: 
2000-01-01    0
2000-01-02    1
2000-01-02    2
2000-01-02    3
2000-01-03    4
dtype: int64
```

我们可以通过检查其 `is_unique` 属性来判断索引是否唯一：

```
In [65]: dup_ts.index.is_unique
Out[65]: False
```

现在，对这个时间序列进行索引操作，将根据时间戳是否重复，产生标量值或切片：

```
In [66]: dup_ts["2000-01-03"]  # 未重复
Out[66]: 4

In [67]: dup_ts["2000-01-02"]  # 已重复
Out[67]: 
2000-01-02    1
2000-01-02    2
2000-01-02    3
dtype: int64
```

假设你想对具有非唯一时间戳的数据进行聚合。一种方法是使用 `groupby` 并传入 `level=0`（唯一的一个层级）：

```
In [68]: grouped = dup_ts.groupby(level=0)

In [69]: grouped.mean()
Out[69]: 
2000-01-01    0.0
2000-01-02    2.0
2000-01-03    4.0
dtype: float64

In [70]: grouped.count()
Out[70]: 
2000-01-01    1
2000-01-02    3
2000-01-03    1
dtype: int64
```

## 11.3 日期范围、频率和移动

pandas 中的通用时间序列被假定为不规则的；也就是说，它们没有固定的频率。对于许多应用来说，这已经足够了。然而，通常更希望基于固定频率进行工作，例如每天、每月或每 15 分钟一次，即使这意味着在时间序列中引入缺失值。幸运的是，pandas 提供了一套完整的标准时间序列频率和用于重采样（在后面的 第 11.6 节，“重采样和频率转换” 中有更详细的讨论）、推断频率以及生成固定频率日期范围的工具。例如，你可以通过调用 `resample` 将示例时间序列转换为固定的每日频率：

```
In [71]: ts
Out[71]: 
2011-01-02   -0.204708
2011-01-05    0.478943
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
2011-01-12    1.393406
dtype: float64

In [72]: resampler = ts.resample("D")

In [73]: resampler
Out[73]: <pandas.core.resample.DatetimeIndexResampler object at 0x7febd896bc40>
```

字符串 `"D"` 被解释为每日频率。

频率之间的转换或*重采样*是一个足够大的主题，将在后面单独成节（第 11.6 节，“重采样和频率转换”）。这里，我将向你展示如何使用基础频率及其倍数。

### 生成日期范围

虽然我之前在没有解释的情况下使用过它，但 `pandas.date_range` 负责根据特定频率生成具有指定长度的 `DatetimeIndex`：

```
In [74]: index = pd.date_range("2012-04-01", "2012-06-01")

In [75]: index
Out[75]: 
DatetimeIndex(['2012-04-01', '2012-04-02', '2012-04-03', '2012-04-04',
               '2012-04-05', '2012-04-06', '2012-04-07', '2012-04-08',
               '2012-04-09', '2012-04-10', '2012-04-11', '2012-04-12',
               '2012-04-13', '2012-04-14', '2012-04-15', '2012-04-16',
               '2012-04-17', '2012-04-18', '2012-04-19', '2012-04-20',
               '2012-04-21', '2012-04-22', '2012-04-23', '2012-04-24',
               '2012-04-25', '2012-04-26', '2012-04-27', '2012-04-28',
               '2012-04-29', '2012-04-30', '2012-05-01', '2012-05-02',
               '2012-05-03', '2012-05-04', '2012-05-05', '2012-05-06',
               '2012-05-07', '2012-05-08', '2012-05-09', '2012-05-10',
               '2012-05-11', '2012-05-12', '2012-05-13', '2012-05-14',
               '2012-05-15', '2012-05-16', '2012-05-17', '2012-05-18',
               '2012-05-19', '2012-05-20', '2012-05-21', '2012-05-22',
               '2012-05-23', '2012-05-24', '2012-05-25', '2012-05-26',
               '2012-05-27', '2012-05-28', '2012-05-29', '2012-05-30',
               '2012-05-31', '2012-06-01'],
              dtype='datetime64[ns]', freq='D')
```

默认情况下，`pandas.date_range` 生成每日时间戳。如果你只传入开始日期或结束日期，则必须传入要生成的周期数：

```
In [76]: pd.date_range(start="2012-04-01", periods=20)
Out[76]: 
DatetimeIndex(['2012-04-01', '2012-04-02', '2012-04-03', '2012-04-04',
               '2012-04-05', '2012-04-06', '2012-04-07', '2012-04-08',
               '2012-04-09', '2012-04-10', '2012-04-11', '2012-04-12',
               '2012-04-13', '2012-04-14', '2012-04-15', '2012-04-16',
               '2012-04-17', '2012-04-18', '2012-04-19', '2012-04-20'],
              dtype='datetime64[ns]', freq='D')

In [77]: pd.date_range(end="2012-06-01", periods=20)
Out[77]: 
DatetimeIndex(['2012-05-13', '2012-05-14', '2012-05-15', '2012-05-16',
               '2012-05-17', '2012-05-18', '2012-05-19', '2012-05-20',
               '2012-05-21', '2012-05-22', '2012-05-23', '2012-05-24',
               '2012-05-25', '2012-05-26', '2012-05-27', '2012-05-28',
               '2012-05-29', '2012-05-30', '2012-05-31', '2012-06-01'],
              dtype='datetime64[ns]', freq='D')
```

开始和结束日期为生成的日期索引定义了严格的边界。例如，如果你想创建一个包含每个月最后一个工作日的日期索引，你可以传入 `"BM"` 频率（月末工作日；更完整的频率列表见 表 11-4），并且只有落在日期区间内或边界上的日期才会被包含：

```
In [78]: pd.date_range("2000-01-01", "2000-12-01", freq="BM")
Out[78]: 
DatetimeIndex(['2000-01-31', '2000-02-29', '2000-03-31', '2000-04-28',
               '2000-05-31', '2000-06-30', '2000-07-31', '2000-08-31',
               '2000-09-29', '2000-10-31', '2000-11-30'],
              dtype='datetime64[ns]', freq='BM')
```

表 11-4. 基础时间序列频率（非详尽列表）

| 别名 | 偏移类型 | 描述 |
| --- | --- | --- |
| `D` | `Day` | 日历日 |
| `B` | `BusinessDay` | 工作日 |
| `H` | `Hour` | 小时 |
| `T` 或 `min` | `Minute` | 分钟 |
| `S` | `Second` | 秒 |
| `L` 或 `ms` | `Milli` | 毫秒（1/1000 秒） |
| `U` | `Micro` | 微秒（1/1,000,000 秒） |
| `M` | `MonthEnd` | 每月最后一个日历日 |
| `BM` | `BusinessMonthEnd` | 每月最后一个工作日（星期一至星期五） |
| `MS` | `MonthBegin` | 每月第一个日历日 |
| `BMS` | `BusinessMonthBegin` | 每月第一个工作日 |
| `W-MON, W-TUE, ...` | `Week` | 每周在指定星期几（MON, TUE, WED, THU, FRI, SAT, 或 SUN） |
| `WOM-1MON, WOM-2MON, ...` | `WeekOfMonth` | 在每月的第一、第二、第三或第四周生成每周日期（例如，`WOM-3FRI` 表示每月的第三个星期五） |
| `Q-JAN, Q-FEB, ...` | `QuarterEnd` | 季度日期，锚定在每年指定月份（JAN, FEB, MAR, APR, MAY, JUN, JUL, AUG, SEP, OCT, NOV, 或 DEC）的最后一个日历日 |
| `BQ-JAN, BQ-FEB, ...` | `BusinessQuarterEnd` | 季度日期，锚定在每年指定月份的最后一个工作日 |



| `QS-JAN, QS-FEB, ...` | `QuarterBegin` | 以每年指定月份（JAN, FEB, MAR, APR, MAY, JUN, JUL, AUG, SEP, OCT, NOV, 或 DEC）的**第一天**为锚点的季度日期 |
| `BQS-JAN, BQS-FEB, ...` | `BusinessQuarterBegin` | 以每年指定月份的**第一个工作日**为锚点的季度日期 |
| `A-JAN, A-FEB, ...` | `YearEnd` | 以每年指定月份的**最后一天**为锚点的年度日期 |
| `BA-JAN, BA-FEB, ...` | `BusinessYearEnd` | 以每年指定月份的**最后一个工作日**为锚点的年度日期 |
| `AS-JAN, AS-FEB, ...` | `YearBegin` | 以每年指定月份的**第一天**为锚点的年度日期 |
| `BAS-JAN, BAS-FEB, ...` | `BusinessYearBegin` | 以每年指定月份的**第一个工作日**为锚点的年度日期 |

`pandas.date_range` 默认会保留起始或结束时间戳的时间信息（如果有的话）：

```
In [79]: pd.date_range("2012-05-02 12:56:31", periods=5)
Out[79]: 
DatetimeIndex(['2012-05-02 12:56:31', '2012-05-03 12:56:31',
               '2012-05-04 12:56:31', '2012-05-05 12:56:31',
               '2012-05-06 12:56:31'],
              dtype='datetime64[ns]', freq='D')
```

有时，你可能拥有包含时间信息的起始或结束日期，但希望生成一组按惯例*规范化*到午夜的时间戳。为此，可以使用 `normalize` 选项：

```
In [80]: pd.date_range("2012-05-02 12:56:31", periods=5, normalize=True)
Out[80]: 
DatetimeIndex(['2012-05-02', '2012-05-03', '2012-05-04', '2012-05-05',
               '2012-05-06'],
              dtype='datetime64[ns]', freq='D')
```

### 频率与日期偏移量

pandas 中的频率由一个*基础频率*和一个乘数组成。基础频率通常通过字符串别名来引用，例如 `"M"` 表示月度，`"H"` 表示小时。对于每个基础频率，都有一个称为*日期偏移量*的对象。例如，小时频率可以用 `Hour` 类来表示：

```
In [81]: from pandas.tseries.offsets import Hour, Minute

In [82]: hour = Hour()

In [83]: hour
Out[83]: <Hour>
```

你可以通过传递一个整数来定义偏移量的倍数：

```
In [84]: four_hours = Hour(4)

In [85]: four_hours
Out[85]: <4 * Hours>
```

在大多数应用中，你永远不需要显式创建这些对象；相反，你会使用像 `"H"` 或 `"4H"` 这样的字符串别名。在基础频率前放置一个整数可以创建倍数：

```
In [86]: pd.date_range("2000-01-01", "2000-01-03 23:59", freq="4H")
Out[86]: 
DatetimeIndex(['2000-01-01 00:00:00', '2000-01-01 04:00:00',
               '2000-01-01 08:00:00', '2000-01-01 12:00:00',
               '2000-01-01 16:00:00', '2000-01-01 20:00:00',
               '2000-01-02 00:00:00', '2000-01-02 04:00:00',
               '2000-01-02 08:00:00', '2000-01-02 12:00:00',
               '2000-01-02 16:00:00', '2000-01-02 20:00:00',
               '2000-01-03 00:00:00', '2000-01-03 04:00:00',
               '2000-01-03 08:00:00', '2000-01-03 12:00:00',
               '2000-01-03 16:00:00', '2000-01-03 20:00:00'],
              dtype='datetime64[ns]', freq='4H')
```

许多偏移量可以通过加法组合：

```
In [87]: Hour(2) + Minute(30)
Out[87]: <150 * Minutes>
```

类似地，你可以传递频率字符串，如 `"1h30min"`，它将被有效地解析为相同的表达式：

```
In [88]: pd.date_range("2000-01-01", periods=10, freq="1h30min")
Out[88]: 
DatetimeIndex(['2000-01-01 00:00:00', '2000-01-01 01:30:00',
               '2000-01-01 03:00:00', '2000-01-01 04:30:00',
               '2000-01-01 06:00:00', '2000-01-01 07:30:00',
               '2000-01-01 09:00:00', '2000-01-01 10:30:00',
               '2000-01-01 12:00:00', '2000-01-01 13:30:00'],
              dtype='datetime64[ns]', freq='90T')
```

有些频率描述的时间点不是均匀间隔的。例如，`"M"`（日历月末）和 `"BM"`（每月的最后一个工作日）取决于一个月中的天数，对于后者，还取决于该月是否在周末结束。我们将这些称为*锚定*偏移量。

有关 pandas 中可用的频率代码和日期偏移量类的列表，请参考 表 11-4。

##### 注意

用户可以定义自己的自定义频率类，以提供 pandas 中不可用的日期逻辑，尽管其完整细节超出了本书的范围。

#### 每月周日期

一个有用的频率类是“每月周”，以 `WOM` 开头。这使你能够获取像每月第三个星期五这样的日期：

```
In [89]: monthly_dates = pd.date_range("2012-01-01", "2012-09-01", freq="WOM-3FRI")

In [90]: list(monthly_dates)
Out[90]: 
[Timestamp('2012-01-20 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-02-17 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-03-16 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-04-20 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-05-18 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-06-15 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-07-20 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-08-17 00:00:00', freq='WOM-3FRI')]
```

### 移动（超前与滞后）数据

*移动*是指将数据在时间上向前或向后移动。Series 和 DataFrame 都有一个 `shift` 方法，用于进行简单的向前或向后移动，同时保持索引不变：

```
In [91]: ts = pd.Series(np.random.standard_normal(4),
   ....:                index=pd.date_range("2000-01-01", periods=4, freq="M"))

In [92]: ts
Out[92]: 
2000-01-31   -0.066748
2000-02-29    0.838639
2000-03-31   -0.117388
2000-04-30   -0.517795
Freq: M, dtype: float64

In [93]: ts.shift(2)
Out[93]: 
2000-01-31         NaN
2000-02-29         NaN
2000-03-31   -0.066748
2000-04-30    0.838639
Freq: M, dtype: float64

In [94]: ts.shift(-2)
Out[94]: 
2000-01-31   -0.117388
2000-02-29   -0.517795
2000-03-31         NaN
2000-04-30         NaN
Freq: M, dtype: float64
```

当我们这样移动时，会在时间序列的开头或结尾引入缺失数据。

`shift` 的一个常见用途是计算时间序列或作为 DataFrame 列的多个时间序列的连续百分比变化。这表示为：

```
ts / ts.shift(1) - 1
```

因为简单的移动会保持索引不变，所以一些数据会被丢弃。因此，如果已知频率，可以将其传递给 `shift`，以移动时间戳而不是仅仅移动数据：

```
In [95]: ts.shift(2, freq="M")
Out[95]: 
2000-03-31   -0.066748
2000-04-30    0.838639
2000-05-31   -0.117388
2000-06-30   -0.517795
Freq: M, dtype: float64
```

也可以传递其他频率，这为你如何超前和滞后数据提供了一些灵活性：

```
In [96]: ts.shift(3, freq="D")
Out[96]: 
2000-02-03   -0.066748
2000-03-03    0.838639
2000-04-03   -0.117388
2000-05-03   -0.517795
dtype: float64

In [97]: ts.shift(1, freq="90T")
Out[97]: 
2000-01-31 01:30:00   -0.066748
2000-02-29 01:30:00    0.838639
2000-03-31 01:30:00   -0.117388
2000-04-30 01:30:00   -0.517795
dtype: float64
```

这里的 `T` 代表分钟。请注意，这里的 `freq` 参数表示要应用于时间戳的偏移量，但它不会改变数据的底层频率（如果有的话）。

#### 使用偏移量移动日期

pandas 日期偏移量也可以与 `datetime` 或 `Timestamp` 对象一起使用：

```
In [98]: from pandas.tseries.offsets import Day, MonthEnd

In [99]: now = datetime(2011, 11, 17)

In [100]: now + 3 * Day()
Out[100]: Timestamp('2011-11-20 00:00:00')
```

如果你添加一个锚定偏移量，如 `MonthEnd`，第一次增量会将日期“向前滚动”到根据频率规则的下一个日期：

```
In [101]: now + MonthEnd()
Out[101]: Timestamp('2011-11-30 00:00:00')

In [102]: now + MonthEnd(2)
Out[102]: Timestamp('2011-12-31 00:00:00')
```

锚定偏移量可以通过使用其 `rollforward` 和 `rollback` 方法来显式地“滚动”日期向前或向后：



```
In [103]: offset = MonthEnd()

In [104]: offset.rollforward(now)
Out[104]: Timestamp('2011-11-30 00:00:00')

In [105]: offset.rollback(now)
Out[105]: Timestamp('2011-10-31 00:00:00')
```

日期偏移量的一个创造性用法是将这些方法与 `groupby` 结合使用：

```
In [106]: ts = pd.Series(np.random.standard_normal(20),
   .....:                index=pd.date_range("2000-01-15", periods=20, freq="4D")
)

In [107]: ts
Out[107]: 
2000-01-15   -0.116696
2000-01-19    2.389645
2000-01-23   -0.932454
2000-01-27   -0.229331
2000-01-31   -1.140330
2000-02-04    0.439920
2000-02-08   -0.823758
2000-02-12   -0.520930
2000-02-16    0.350282
2000-02-20    0.204395
2000-02-24    0.133445
2000-02-28    0.327905
2000-03-03    0.072153
2000-03-07    0.131678
2000-03-11   -1.297459
2000-03-15    0.997747
2000-03-19    0.870955
2000-03-23   -0.991253
2000-03-27    0.151699
2000-03-31    1.266151
Freq: 4D, dtype: float64

In [108]: ts.groupby(MonthEnd().rollforward).mean()
Out[108]: 
2000-01-31   -0.005833
2000-02-29    0.015894
2000-03-31    0.150209
dtype: float64
```

当然，更简单快捷的方法是使用 `resample`（我们将在第 11.6 节，“重采样与频率转换”中更深入地讨论）：

```
In [109]: ts.resample("M").mean()
Out[109]: 
2000-01-31   -0.005833
2000-02-29    0.015894
2000-03-31    0.150209
Freq: M, dtype: float64
```

## 11.4 时区处理

处理时区可能是时间序列操作中最令人不快的部分之一。因此，许多时间序列用户选择使用*协调世界时*或*UTC*来处理时间序列，这是一个与地理位置无关的国际标准。时区表示为相对于 UTC 的偏移量；例如，纽约在夏令时期间比 UTC 晚四小时，一年中的其余时间则晚五小时。

在 Python 中，时区信息来自第三方`pytz`库（可通过 pip 或 conda 安装），它公开了*Olson 数据库*，这是一个世界时区信息的汇编。这对于历史数据尤其重要，因为夏令时转换日期（甚至 UTC 偏移量）已根据地区法律多次更改。在美国，自 1900 年以来，夏令时转换时间已经更改了很多次！

关于`pytz`库的详细信息，您需要查阅该库的文档。就本书而言，pandas 封装了`pytz`的功能，因此您可以忽略其 API，除了时区名称。由于 pandas 对`pytz`有硬性依赖，因此无需单独安装。时区名称可以在交互式环境和文档中找到：

```
In [110]: import pytz

In [111]: pytz.common_timezones[-5:]
Out[111]: ['US/Eastern', 'US/Hawaii', 'US/Mountain', 'US/Pacific', 'UTC']
```

要从`pytz`获取时区对象，请使用`pytz.timezone`：

```
In [112]: tz = pytz.timezone("America/New_York")

In [113]: tz
Out[113]: <DstTzInfo 'America/New_York' LMT-1 day, 19:04:00 STD>
```

pandas 中的方法将接受时区名称或这些对象。

### 时区本地化和转换

默认情况下，pandas 中的时间序列是*时区无关的*。例如，考虑以下时间序列：

```
In [114]: dates = pd.date_range("2012-03-09 09:30", periods=6)

In [115]: ts = pd.Series(np.random.standard_normal(len(dates)), index=dates)

In [116]: ts
Out[116]: 
2012-03-09 09:30:00   -0.202469
2012-03-10 09:30:00    0.050718
2012-03-11 09:30:00    0.639869
2012-03-12 09:30:00    0.597594
2012-03-13 09:30:00   -0.797246
2012-03-14 09:30:00    0.472879
Freq: D, dtype: float64
```

索引的`tz`字段为`None`：

```
In [117]: print(ts.index.tz)
None
```

可以生成设置了时区的日期范围：

```
In [118]: pd.date_range("2012-03-09 09:30", periods=10, tz="UTC")
Out[118]: 
DatetimeIndex(['2012-03-09 09:30:00+00:00', '2012-03-10 09:30:00+00:00',
               '2012-03-11 09:30:00+00:00', '2012-03-12 09:30:00+00:00',
               '2012-03-13 09:30:00+00:00', '2012-03-14 09:30:00+00:00',
               '2012-03-15 09:30:00+00:00', '2012-03-16 09:30:00+00:00',
               '2012-03-17 09:30:00+00:00', '2012-03-18 09:30:00+00:00'],
              dtype='datetime64[ns, UTC]', freq='D')
```

从无关时区到*本地化*（重新解释为在特定时区观察到）的转换由`tz_localize`方法处理：

```
In [119]: ts
Out[119]: 
2012-03-09 09:30:00   -0.202469
2012-03-10 09:30:00    0.050718
2012-03-11 09:30:00    0.639869
2012-03-12 09:30:00    0.597594
2012-03-13 09:30:00   -0.797246
2012-03-14 09:30:00    0.472879
Freq: D, dtype: float64

In [120]: ts_utc = ts.tz_localize("UTC")

In [121]: ts_utc
Out[121]: 
2012-03-09 09:30:00+00:00   -0.202469
2012-03-10 09:30:00+00:00    0.050718
2012-03-11 09:30:00+00:00    0.639869
2012-03-12 09:30:00+00:00    0.597594
2012-03-13 09:30:00+00:00   -0.797246
2012-03-14 09:30:00+00:00    0.472879
Freq: D, dtype: float64

In [122]: ts_utc.index
Out[122]: 
DatetimeIndex(['2012-03-09 09:30:00+00:00', '2012-03-10 09:30:00+00:00',
               '2012-03-11 09:30:00+00:00', '2012-03-12 09:30:00+00:00',
               '2012-03-13 09:30:00+00:00', '2012-03-14 09:30:00+00:00'],
              dtype='datetime64[ns, UTC]', freq='D')
```

一旦时间序列被本地化到特定时区，就可以使用`tz_convert`将其转换为另一个时区：

```
In [123]: ts_utc.tz_convert("America/New_York")
Out[123]: 
2012-03-09 04:30:00-05:00   -0.202469
2012-03-10 04:30:00-05:00    0.050718
2012-03-11 05:30:00-04:00    0.639869
2012-03-12 05:30:00-04:00    0.597594
2012-03-13 05:30:00-04:00   -0.797246
2012-03-14 05:30:00-04:00    0.472879
Freq: D, dtype: float64
```

对于前面跨越`America/New_York`时区夏令时转换的时间序列，我们可以将其本地化到美国东部时间，然后转换为，例如，UTC 或柏林时间：

```
In [124]: ts_eastern = ts.tz_localize("America/New_York")

In [125]: ts_eastern.tz_convert("UTC")
Out[125]: 
2012-03-09 14:30:00+00:00   -0.202469
2012-03-10 14:30:00+00:00    0.050718
2012-03-11 13:30:00+00:00    0.639869
2012-03-12 13:30:00+00:00    0.597594
2012-03-13 13:30:00+00:00   -0.797246
2012-03-14 13:30:00+00:00    0.472879
dtype: float64

In [126]: ts_eastern.tz_convert("Europe/Berlin")
Out[126]: 
2012-03-09 15:30:00+01:00   -0.202469
2012-03-10 15:30:00+01:00    0.050718
2012-03-11 14:30:00+01:00    0.639869
2012-03-12 14:30:00+01:00    0.597594
2012-03-13 14:30:00+01:00   -0.797246
2012-03-14 14:30:00+01:00    0.472879
dtype: float64
```

`tz_localize`和`tz_convert`也是`DatetimeIndex`上的实例方法：

```
In [127]: ts.index.tz_localize("Asia/Shanghai")
Out[127]: 
DatetimeIndex(['2012-03-09 09:30:00+08:00', '2012-03-10 09:30:00+08:00',
               '2012-03-11 09:30:00+08:00', '2012-03-12 09:30:00+08:00',
               '2012-03-13 09:30:00+08:00', '2012-03-14 09:30:00+08:00'],
              dtype='datetime64[ns, Asia/Shanghai]', freq=None)
```

##### 注意

本地化无关时间戳时，还会检查夏令时转换附近是否存在歧义或不存在的时间。

### 使用时区感知时间戳对象的操作

与时间序列和日期范围类似，单个`Timestamp`对象同样可以从无关时区本地化到时区感知，并从一个时区转换到另一个时区：

```
In [128]: stamp = pd.Timestamp("2011-03-12 04:00")

In [129]: stamp_utc = stamp.tz_localize("utc")

In [130]: stamp_utc.tz_convert("America/New_York")
Out[130]: Timestamp('2011-03-11 23:00:00-0500', tz='America/New_York')
```

您也可以在创建`Timestamp`时传递时区：

```
In [131]: stamp_moscow = pd.Timestamp("2011-03-12 04:00", tz="Europe/Moscow")

In [132]: stamp_moscow
Out[132]: Timestamp('2011-03-12 04:00:00+0300', tz='Europe/Moscow')
```



具有时区感知的 `Timestamp` 对象在内部以纳秒为单位存储自 Unix 纪元（1970 年 1 月 1 日）以来的 UTC 时间戳值，因此更改时区不会改变内部的 UTC 值：

```
In [133]: stamp_utc.value
Out[133]: 1299902400000000000

In [134]: stamp_utc.tz_convert("America/New_York").value
Out[134]: 1299902400000000000
```

在使用 pandas 的 `DateOffset` 对象执行时间算术运算时，pandas 会在可能的情况下遵守夏令时转换。这里我们构造了发生在夏令时转换（向前和向后）之前的时间戳。首先，是转换到夏令时前 30 分钟：

```
In [135]: stamp = pd.Timestamp("2012-03-11 01:30", tz="US/Eastern")

In [136]: stamp
Out[136]: Timestamp('2012-03-11 01:30:00-0500', tz='US/Eastern')

In [137]: stamp + Hour()
Out[137]: Timestamp('2012-03-11 03:30:00-0400', tz='US/Eastern')
```

然后，是转换出夏令时前 90 分钟：

```
In [138]: stamp = pd.Timestamp("2012-11-04 00:30", tz="US/Eastern")

In [139]: stamp
Out[139]: Timestamp('2012-11-04 00:30:00-0400', tz='US/Eastern')

In [140]: stamp + 2 * Hour()
Out[140]: Timestamp('2012-11-04 01:30:00-0500', tz='US/Eastern')
```

### 不同时区之间的操作

如果将两个具有不同时区的时间序列组合，结果将是 UTC。由于时间戳在底层是以 UTC 存储的，这是一个直接的操作，不需要转换：

```
In [141]: dates = pd.date_range("2012-03-07 09:30", periods=10, freq="B")

In [142]: ts = pd.Series(np.random.standard_normal(len(dates)), index=dates)

In [143]: ts
Out[143]: 
2012-03-07 09:30:00    0.522356
2012-03-08 09:30:00   -0.546348
2012-03-09 09:30:00   -0.733537
2012-03-12 09:30:00    1.302736
2012-03-13 09:30:00    0.022199
2012-03-14 09:30:00    0.364287
2012-03-15 09:30:00   -0.922839
2012-03-16 09:30:00    0.312656
2012-03-19 09:30:00   -1.128497
2012-03-20 09:30:00   -0.333488
Freq: B, dtype: float64

In [144]: ts1 = ts[:7].tz_localize("Europe/London")

In [145]: ts2 = ts1[2:].tz_convert("Europe/Moscow")

In [146]: result = ts1 + ts2

In [147]: result.index
Out[147]: 
DatetimeIndex(['2012-03-07 09:30:00+00:00', '2012-03-08 09:30:00+00:00',
               '2012-03-09 09:30:00+00:00', '2012-03-12 09:30:00+00:00',
               '2012-03-13 09:30:00+00:00', '2012-03-14 09:30:00+00:00',
               '2012-03-15 09:30:00+00:00'],
              dtype='datetime64[ns, UTC]', freq=None)
```

不支持时区无关数据和时区感知数据之间的操作，这将引发异常。

## 11.5 时期和时期算术

*时期*表示时间跨度，如天、月、季或年。`pandas.Period` 类表示这种数据类型，需要一个字符串或整数以及来自表 11-4 的受支持频率：

```
In [148]: p = pd.Period("2011", freq="A-DEC")

In [149]: p
Out[149]: Period('2011', 'A-DEC')
```

在这种情况下，`Period` 对象表示从 2011 年 1 月 1 日到 2011 年 12 月 31 日（含）的完整时间跨度。方便的是，对时期进行整数加减运算会起到移动其频率的效果：

```
In [150]: p + 5
Out[150]: Period('2016', 'A-DEC')

In [151]: p - 2
Out[151]: Period('2009', 'A-DEC')
```

如果两个时期具有相同的频率，它们的差值是作为日期偏移量的单位数：

```
In [152]: pd.Period("2014", freq="A-DEC") - p
Out[152]: <3 * YearEnds: month=12>
```

可以使用 `period_range` 函数构建常规的时期范围：

```
In [153]: periods = pd.period_range("2000-01-01", "2000-06-30", freq="M")

In [154]: periods
Out[154]: PeriodIndex(['2000-01', '2000-02', '2000-03', '2000-04', '2000-05', '20
00-06'], dtype='period[M]')
```

`PeriodIndex` 类存储一系列时期，可以作为任何 pandas 数据结构中的轴索引：

```
In [155]: pd.Series(np.random.standard_normal(6), index=periods)
Out[155]: 
2000-01   -0.514551
2000-02   -0.559782
2000-03   -0.783408
2000-04   -1.797685
2000-05   -0.172670
2000-06    0.680215
Freq: M, dtype: float64
```

如果你有一个字符串数组，也可以使用 `PeriodIndex` 类，其中所有值都是时期：

```
In [156]: values = ["2001Q3", "2002Q2", "2003Q1"]

In [157]: index = pd.PeriodIndex(values, freq="Q-DEC")

In [158]: index
Out[158]: PeriodIndex(['2001Q3', '2002Q2', '2003Q1'], dtype='period[Q-DEC]')
```

### 时期频率转换

时期和 `PeriodIndex` 对象可以使用其 `asfreq` 方法转换为另一种频率。例如，假设我们有一个年度时期，并希望将其转换为月度时期，可以是年初或年末。可以这样做：

```
In [159]: p = pd.Period("2011", freq="A-DEC")

In [160]: p
Out[160]: Period('2011', 'A-DEC')

In [161]: p.asfreq("M", how="start")
Out[161]: Period('2011-01', 'M')

In [162]: p.asfreq("M", how="end")
Out[162]: Period('2011-12', 'M')

In [163]: p.asfreq("M")
Out[163]: Period('2011-12', 'M')
```

你可以将 `Period("2011", "A-DEC")` 视为一种指向时间跨度的游标，该跨度按月度时期细分。有关此内容的说明，请参见图 11-1。对于在非十二月结束的*财政年度*，相应的月度子时期是不同的：

```
In [164]: p = pd.Period("2011", freq="A-JUN")

In [165]: p
Out[165]: Period('2011', 'A-JUN')

In [166]: p.asfreq("M", how="start")
Out[166]: Period('2010-07', 'M')

In [167]: p.asfreq("M", how="end")
Out[167]: Period('2011-06', 'M')
```

![](img/pda3_1101.png)

#### 图 11-1\. 时期频率转换示意图

当你从高频率转换为低频率时，pandas 会根据超时期“所属”的位置来确定子时期。例如，在 `A-JUN` 频率中，`Aug-2011` 月实际上是 `2012` 时期的一部分：

```
In [168]: p = pd.Period("Aug-2011", "M")

In [169]: p.asfreq("A-JUN")
Out[169]: Period('2012', 'A-JUN')
```

整个 `PeriodIndex` 对象或时间序列可以使用相同的语义进行类似转换：

```
In [170]: periods = pd.period_range("2006", "2009", freq="A-DEC")

In [171]: ts = pd.Series(np.random.standard_normal(len(periods)), index=periods)

In [172]: ts
Out[172]: 
2006    1.607578
2007    0.200381
2008   -0.834068
2009   -0.302988
Freq: A-DEC, dtype: float64

In [173]: ts.asfreq("M", how="start")
Out[173]: 
2006-01    1.607578
2007-01    0.200381
2008-01   -0.834068
2009-01   -0.302988
Freq: M, dtype: float64
```

这里，年度时期被替换为对应于每个年度时期内第一个月的月度时期。如果我们想要每年的最后一个工作日，可以使用 `"B"` 频率并指明我们想要时期的结束：

```
In [174]: ts.asfreq("B", how="end")
Out[174]: 
2006-12-29    1.607578
2007-12-31    0.200381
2008-12-31   -0.834068
2009-12-31   -0.302988
Freq: B, dtype: float64
```

### 季度时期频率

季度数据在会计、金融和其他领域是标准的。许多季度数据是相对于*财政年度末*报告的，通常是 12 个月中的某个月的最后一个日历日或工作日。因此，时期 `2012Q4` 根据财政年度末的不同而具有不同的含义。pandas 支持所有 12 种可能的季度频率，从 `Q-JAN` 到 `Q-DEC`：

```
In [175]: p = pd.Period("2012Q4", freq="Q-JAN")

In [176]: p
Out[176]: Period('2012Q4', 'Q-JAN')
```

在财政年度于一月结束的情况下，`2012Q4` 从 2011 年 11 月到 2012 年 1 月，你可以通过转换为日频率来检查：

```
In [177]: p.asfreq("D", how="start")
Out[177]: Period('2011-11-01', 'D')

In [178]: p.asfreq("D", how="end")
Out[178]: Period('2012-01-31', 'D')
```

有关说明，请参见图 11-2。

![](img/pda3_1102.png)

#### 图 11-2\. 不同的季度频率惯例



因此，可以进行便捷的周期算术运算；例如，要获取季度倒数第二个工作日下午 4 点的时间戳，可以这样做：

```
In [179]: p4pm = (p.asfreq("B", how="end") - 1).asfreq("T", how="start") + 16 * 60

In [180]: p4pm
Out[180]: Period('2012-01-30 16:00', 'T')

In [181]: p4pm.to_timestamp()
Out[181]: Timestamp('2012-01-30 16:00:00')
```

`to_timestamp` 方法默认返回周期开始时的 `Timestamp`。

你可以使用 `pandas.period_range` 生成季度范围。算术运算也是相同的：

```
In [182]: periods = pd.period_range("2011Q3", "2012Q4", freq="Q-JAN")

In [183]: ts = pd.Series(np.arange(len(periods)), index=periods)

In [184]: ts
Out[184]: 
2011Q3    0
2011Q4    1
2012Q1    2
2012Q2    3
2012Q3    4
2012Q4    5
Freq: Q-JAN, dtype: int64

In [185]: new_periods = (periods.asfreq("B", "end") - 1).asfreq("H", "start") + 16

In [186]: ts.index = new_periods.to_timestamp()

In [187]: ts
Out[187]: 
2010-10-28 16:00:00    0
2011-01-28 16:00:00    1
2011-04-28 16:00:00    2
2011-07-28 16:00:00    3
2011-10-28 16:00:00    4
2012-01-30 16:00:00    5
dtype: int64
```

### 将时间戳转换为周期（及反向转换）

以时间戳为索引的 Series 和 DataFrame 对象可以使用 `to_period` 方法转换为周期：

```
In [188]: dates = pd.date_range("2000-01-01", periods=3, freq="M")

In [189]: ts = pd.Series(np.random.standard_normal(3), index=dates)

In [190]: ts
Out[190]: 
2000-01-31    1.663261
2000-02-29   -0.996206
2000-03-31    1.521760
Freq: M, dtype: float64

In [191]: pts = ts.to_period()

In [192]: pts
Out[192]: 
2000-01    1.663261
2000-02   -0.996206
2000-03    1.521760
Freq: M, dtype: float64
```

由于周期指的是不重叠的时间跨度，对于给定的频率，一个时间戳只能属于一个周期。虽然新的 `PeriodIndex` 的频率默认是从时间戳推断出来的，但你可以指定任何支持的频率（表 11-4 中列出的大部分频率都支持）。结果中出现重复周期也没有问题：

```
In [193]: dates = pd.date_range("2000-01-29", periods=6)

In [194]: ts2 = pd.Series(np.random.standard_normal(6), index=dates)

In [195]: ts2
Out[195]: 
2000-01-29    0.244175
2000-01-30    0.423331
2000-01-31   -0.654040
2000-02-01    2.089154
2000-02-02   -0.060220
2000-02-03   -0.167933
Freq: D, dtype: float64

In [196]: ts2.to_period("M")
Out[196]: 
2000-01    0.244175
2000-01    0.423331
2000-01   -0.654040
2000-02    2.089154
2000-02   -0.060220
2000-02   -0.167933
Freq: M, dtype: float64
```

要转换回时间戳，请使用 `to_timestamp` 方法，它返回一个 `DatetimeIndex`：

```
In [197]: pts = ts2.to_period()

In [198]: pts
Out[198]: 
2000-01-29    0.244175
2000-01-30    0.423331
2000-01-31   -0.654040
2000-02-01    2.089154
2000-02-02   -0.060220
2000-02-03   -0.167933
Freq: D, dtype: float64

In [199]: pts.to_timestamp(how="end")
Out[199]: 
2000-01-29 23:59:59.999999999    0.244175
2000-01-30 23:59:59.999999999    0.423331
2000-01-31 23:59:59.999999999   -0.654040
2000-02-01 23:59:59.999999999    2.089154
2000-02-02 23:59:59.999999999   -0.060220
2000-02-03 23:59:59.999999999   -0.167933
Freq: D, dtype: float64
```

### 从数组创建 PeriodIndex

固定频率数据集有时会将时间跨度信息分散存储在多个列中。例如，在这个宏观经济数据集中，年份和季度位于不同的列：

```
In [200]: data = pd.read_csv("examples/macrodata.csv")

In [201]: data.head(5)
Out[201]: 
   year  quarter   realgdp  realcons  realinv  realgovt  realdpi    cpi  \
0  1959        1  2710.349    1707.4  286.898   470.045   1886.9  28.98   
1  1959        2  2778.801    1733.7  310.859   481.301   1919.7  29.15   
2  1959        3  2775.488    1751.8  289.226   491.260   1916.4  29.35   
3  1959        4  2785.204    1753.7  299.356   484.052   1931.3  29.37   
4  1960        1  2847.699    1770.5  331.722   462.199   1955.5  29.54   
      m1  tbilrate  unemp      pop  infl  realint  
0  139.7      2.82    5.8  177.146  0.00     0.00  
1  141.7      3.08    5.1  177.830  2.34     0.74  
2  140.5      3.82    5.3  178.657  2.74     1.09  
3  140.0      4.33    5.6  179.386  0.27     4.06  
4  139.6      3.50    5.2  180.007  2.31     1.19  

In [202]: data["year"]
Out[202]: 
0      1959
1      1959
2      1959
3      1959
4      1960
       ... 
198    2008
199    2008
200    2009
201    2009
202    2009
Name: year, Length: 203, dtype: int64

In [203]: data["quarter"]
Out[203]: 
0      1
1      2
2      3
3      4
4      1
      ..
198    3
199    4
200    1
201    2
202    3
Name: quarter, Length: 203, dtype: int64
```

通过将这些数组与频率一起传递给 `PeriodIndex`，你可以将它们组合起来形成 DataFrame 的索引：

```
In [204]: index = pd.PeriodIndex(year=data["year"], quarter=data["quarter"],
   .....:                        freq="Q-DEC")

In [205]: index
Out[205]: 
PeriodIndex(['1959Q1', '1959Q2', '1959Q3', '1959Q4', '1960Q1', '1960Q2',
             '1960Q3', '1960Q4', '1961Q1', '1961Q2',
             ...
             '2007Q2', '2007Q3', '2007Q4', '2008Q1', '2008Q2', '2008Q3',
             '2008Q4', '2009Q1', '2009Q2', '2009Q3'],
            dtype='period[Q-DEC]', length=203)

In [206]: data.index = index

In [207]: data["infl"]
Out[207]: 
1959Q1    0.00
1959Q2    2.34
1959Q3    2.74
1959Q4    0.27
1960Q1    2.31
          ... 
2008Q3   -3.16
2008Q4   -8.79
2009Q1    0.94
2009Q2    3.37
2009Q3    3.56
Freq: Q-DEC, Name: infl, Length: 203, dtype: float64
```

## 11.6 重采样与频率转换

*重采样*是指将时间序列从一种频率转换为另一种频率的过程。将高频数据聚合到低频称为*降采样*，而将低频转换为高频称为*升采样*。并非所有重采样都属于这两类；例如，将 `W-WED`（周三周频）转换为 `W-FRI`（周五周频）既不是升采样也不是降采样。

pandas 对象配备了 `resample` 方法，这是所有频率转换的核心函数。`resample` 的 API 与 `groupby` 类似；你调用 `resample` 来对数据分组，然后调用聚合函数：

```
In [208]: dates = pd.date_range("2000-01-01", periods=100)

In [209]: ts = pd.Series(np.random.standard_normal(len(dates)), index=dates)

In [210]: ts
Out[210]: 
2000-01-01    0.631634
2000-01-02   -1.594313
2000-01-03   -1.519937
2000-01-04    1.108752
2000-01-05    1.255853
                ...   
2000-04-05   -0.423776
2000-04-06    0.789740
2000-04-07    0.937568
2000-04-08   -2.253294
2000-04-09   -1.772919
Freq: D, Length: 100, dtype: float64

In [211]: ts.resample("M").mean()
Out[211]: 
2000-01-31   -0.165893
2000-02-29    0.078606
2000-03-31    0.223811
2000-04-30   -0.063643
Freq: M, dtype: float64

In [212]: ts.resample("M", kind="period").mean()
Out[212]: 
2000-01   -0.165893
2000-02    0.078606
2000-03    0.223811
2000-04   -0.063643
Freq: M, dtype: float64
```

`resample` 是一个灵活的方法，可用于处理大型时间序列。以下各节中的示例说明了其语义和用法。表 11-5 总结了其部分选项。

### 表 11-5. `resample` 方法参数

| 参数 | 描述 |
| --- | --- |
| `rule` | 字符串、DateOffset 或 timedelta，表示所需的重采样频率（例如，'M'、'5min' 或 `Second(15)`） |
| `axis` | 进行重采样的轴；默认 `axis=0` |
| `fill_method` | 升采样时如何插值，如 `"ffill"` 或 `"bfill"`；默认不进行插值 |
| `closed` | 在降采样中，每个区间的哪一端是闭合的（包含的），`"right"` 或 `"left"` |



| `label` | 在降采样时，如何标记聚合结果，使用 `"right"` 或 `"left"` 的分箱边缘（例如，9:30 到 9:35 的五分钟间隔可以标记为 `9:30` 或 `9:35`） |

| `limit` | 在前向或后向填充时，要填充的最大周期数 |

| `kind` | 聚合到周期（`"period"`）或时间戳（`"timestamp"`）；默认为时间序列索引的类型 |

| `convention` | 在重采样周期时，将低频周期转换为高频的约定（`"start"` 或 `"end"`）；默认为 `"start"` |

| `origin` | 用于确定重采样分箱边缘的“基准”时间戳；也可以是 `"epoch"`、`"start"`、`"start_day"`、`"end"` 或 `"end_day"` 之一；完整详情请参见 `resample` 文档字符串 |

| `offset` | 添加到原点的偏移时间增量；默认为 `None` |

### 降采样

*降采样*是将数据聚合到更规则的、更低的频率。你聚合的数据不需要是固定频率的；期望的频率定义了*分箱边缘*，用于将时间序列切片成片段进行聚合。例如，要转换为月度数据（`"M"` 或 `"BM"`），你需要将数据切分成一个月的时间间隔。每个间隔被认为是*半开*的；一个数据点只能属于一个间隔，并且所有间隔的并集必须构成整个时间框架。使用 `resample` 进行降采样时，需要考虑几件事：

*   每个间隔的哪一侧是*闭合*的

*   如何标记每个聚合的分箱，使用间隔的开始还是结束

为了说明，让我们看一些一分钟频率的数据：

```
In [213]: dates = pd.date_range("2000-01-01", periods=12, freq="T")

In [214]: ts = pd.Series(np.arange(len(dates)), index=dates)

In [215]: ts
Out[215]: 
2000-01-01 00:00:00     0
2000-01-01 00:01:00     1
2000-01-01 00:02:00     2
2000-01-01 00:03:00     3
2000-01-01 00:04:00     4
2000-01-01 00:05:00     5
2000-01-01 00:06:00     6
2000-01-01 00:07:00     7
2000-01-01 00:08:00     8
2000-01-01 00:09:00     9
2000-01-01 00:10:00    10
2000-01-01 00:11:00    11
Freq: T, dtype: int64
```

假设你想通过计算每组的总和，将这些数据聚合成五分钟的块或*条形*：

```
In [216]: ts.resample("5min").sum()
Out[216]: 
2000-01-01 00:00:00    10
2000-01-01 00:05:00    35
2000-01-01 00:10:00    21
Freq: 5T, dtype: int64
```

你传递的频率定义了以五分钟为增量的分箱边缘。对于这个频率，默认情况下*左侧*分箱边缘是包含的，因此 `00:00` 的值包含在 `00:00` 到 `00:05` 的间隔中，而 `00:05` 的值则不包含在该间隔中。^(1)

```
In [217]: ts.resample("5min", closed="right").sum()
Out[217]: 
1999-12-31 23:55:00     0
2000-01-01 00:00:00    15
2000-01-01 00:05:00    40
2000-01-01 00:10:00    11
Freq: 5T, dtype: int64
```

生成的时间序列由每个分箱左侧的时间戳标记。通过传递 `label="right"`，你可以用右侧分箱边缘来标记它们：

```
In [218]: ts.resample("5min", closed="right", label="right").sum()
Out[218]: 
2000-01-01 00:00:00     0
2000-01-01 00:05:00    15
2000-01-01 00:10:00    40
2000-01-01 00:15:00    11
Freq: 5T, dtype: int64
```

有关分钟频率数据重采样为五分钟频率的说明，请参见图 11-3。

![](img/pda3_1103.png)

#### 图 11-3\. 五分钟重采样说明：闭合、标记约定

最后，你可能想将结果索引移动一定量，例如从右侧边缘减去一秒，以更清楚地表明时间戳指的是哪个间隔。为此，请向结果索引添加一个偏移量：

```
In [219]: from pandas.tseries.frequencies import to_offset

In [220]: result = ts.resample("5min", closed="right", label="right").sum()

In [221]: result.index = result.index + to_offset("-1s")

In [222]: result
Out[222]: 
1999-12-31 23:59:59     0
2000-01-01 00:04:59    15
2000-01-01 00:09:59    40
2000-01-01 00:14:59    11
Freq: 5T, dtype: int64
```

#### 开盘-最高-最低-收盘 (OHLC) 重采样

在金融领域，聚合时间序列的一种流行方法是为每个时间桶计算四个值：第一个值（开盘价）、最后一个值（收盘价）、最大值（最高价）和最小值（最低价）。通过使用 `ohlc` 聚合函数，你将获得一个包含这四列聚合值的 DataFrame，这些值在单次函数调用中高效计算：

```
In [223]: ts = pd.Series(np.random.permutation(np.arange(len(dates))), index=date
s)

In [224]: ts.resample("5min").ohlc()
Out[224]: 
                     open  high  low  close
2000-01-01 00:00:00     8     8    1      5
2000-01-01 00:05:00     6    11    2      2
2000-01-01 00:10:00     0     7    0      7
```

### 上采样和插值

上采样是从较低频率转换为较高频率，不需要聚合。让我们考虑一个包含一些周数据的 DataFrame：

```
In [225]: frame = pd.DataFrame(np.random.standard_normal((2, 4)),
   .....:                      index=pd.date_range("2000-01-01", periods=2,
   .....:                                          freq="W-WED"),
   .....:                      columns=["Colorado", "Texas", "New York", "Ohio"])

In [226]: frame
Out[226]: 
            Colorado     Texas  New York      Ohio
2000-01-05 -0.896431  0.927238  0.482284 -0.867130
2000-01-12  0.493841 -0.155434  1.397286  1.507055
```

当你使用聚合函数处理这些数据时，每组只有一个值，缺失值会导致空隙。我们使用 `asfreq` 方法转换为更高频率，而不进行任何聚合：

```
In [227]: df_daily = frame.resample("D").asfreq()

In [228]: df_daily
Out[228]: 
            Colorado     Texas  New York      Ohio
2000-01-05 -0.896431  0.927238  0.482284 -0.867130
2000-01-06       NaN       NaN       NaN       NaN
2000-01-07       NaN       NaN       NaN       NaN
2000-01-08       NaN       NaN       NaN       NaN
2000-01-09       NaN       NaN       NaN       NaN
2000-01-10       NaN       NaN       NaN       NaN
2000-01-11       NaN       NaN       NaN       NaN
2000-01-12  0.493841 -0.155434  1.397286  1.507055
```

假设你想在非周三的日期前向填充每个周值。`fillna` 和 `reindex` 方法中可用的相同填充或插值方法也适用于重采样：

```
In [229]: frame.resample("D").ffill()
Out[229]: 
            Colorado     Texas  New York      Ohio
2000-01-05 -0.896431  0.927238  0.482284 -0.867130
2000-01-06 -0.896431  0.927238  0.482284 -0.867130
2000-01-07 -0.896431  0.927238  0.482284 -0.867130
2000-01-08 -0.896431  0.927238  0.482284 -0.867130
2000-01-09 -0.896431  0.927238  0.482284 -0.867130
2000-01-10 -0.896431  0.927238  0.482284 -0.867130
2000-01-11 -0.896431  0.927238  0.482284 -0.867130
2000-01-12  0.493841 -0.155434  1.397286  1.507055
```

你同样可以选择只前向填充一定数量的周期，以限制使用观测值的延续距离：

```
In [230]: frame.resample("D").ffill(limit=2)
Out[230]: 
            Colorado     Texas  New York      Ohio
2000-01-05 -0.896431  0.927238  0.482284 -0.867130
2000-01-06 -0.896431  0.927238  0.482284 -0.867130
2000-01-07 -0.896431  0.927238  0.482284 -0.867130
2000-01-08       NaN       NaN       NaN       NaN
2000-01-09       NaN       NaN       NaN       NaN
2000-01-10       NaN       NaN       NaN       NaN
2000-01-11       NaN       NaN       NaN       NaN
2000-01-12  0.493841 -0.155434  1.397286  1.507055
```

值得注意的是，新的日期索引完全不必与旧索引重合：

```
In [231]: frame.resample("W-THU").ffill()
Out[231]: 
            Colorado     Texas  New York      Ohio
2000-01-06 -0.896431  0.927238  0.482284 -0.867130
2000-01-13  0.493841 -0.155434  1.397286  1.507055
```

### 使用周期进行重采样



对按周期索引的数据进行重采样与时间戳类似：

```
In [232]: frame = pd.DataFrame(np.random.standard_normal((24, 4)),
   .....:                      index=pd.period_range("1-2000", "12-2001",
   .....:                                            freq="M"),
   .....:                      columns=["Colorado", "Texas", "New York", "Ohio"])

In [233]: frame.head()
Out[233]: 
         Colorado     Texas  New York      Ohio
2000-01 -1.179442  0.443171  1.395676 -0.529658
2000-02  0.787358  0.248845  0.743239  1.267746
2000-03  1.302395 -0.272154 -0.051532 -0.467740
2000-04 -1.040816  0.426419  0.312945 -1.115689
2000-05  1.234297 -1.893094 -1.661605 -0.005477

In [234]: annual_frame = frame.resample("A-DEC").mean()

In [235]: annual_frame
Out[235]: 
      Colorado     Texas  New York      Ohio
2000  0.487329  0.104466  0.020495 -0.273945
2001  0.203125  0.162429  0.056146 -0.103794
```

上采样则更为复杂，因为在重采样之前，你必须决定将值放置在新频率时间跨度的哪一端。`convention` 参数默认为 `"start"`，但也可以是 `"end"`：

```
### Q-DEC: Quarterly, year ending in December
In [236]: annual_frame.resample("Q-DEC").ffill()
Out[236]: 
        Colorado     Texas  New York      Ohio
2000Q1  0.487329  0.104466  0.020495 -0.273945
2000Q2  0.487329  0.104466  0.020495 -0.273945
2000Q3  0.487329  0.104466  0.020495 -0.273945
2000Q4  0.487329  0.104466  0.020495 -0.273945
2001Q1  0.203125  0.162429  0.056146 -0.103794
2001Q2  0.203125  0.162429  0.056146 -0.103794
2001Q3  0.203125  0.162429  0.056146 -0.103794
2001Q4  0.203125  0.162429  0.056146 -0.103794

In [237]: annual_frame.resample("Q-DEC", convention="end").asfreq()
Out[237]: 
        Colorado     Texas  New York      Ohio
2000Q4  0.487329  0.104466  0.020495 -0.273945
2001Q1       NaN       NaN       NaN       NaN
2001Q2       NaN       NaN       NaN       NaN
2001Q3       NaN       NaN       NaN       NaN
2001Q4  0.203125  0.162429  0.056146 -0.103794
```

由于周期指的是时间跨度，因此关于上采样和下采样的规则更为严格：

*   在下采样中，目标频率必须是源频率的*子周期*。

*   在上采样中，目标频率必须是源频率的*超周期*。

如果这些规则不满足，将会引发异常。这主要影响季度、年度和周频率；例如，由 `Q-MAR` 定义的时间跨度仅与 `A-MAR`、`A-JUN`、`A-SEP` 和 `A-DEC` 对齐：

```
In [238]: annual_frame.resample("Q-MAR").ffill()
Out[238]: 
        Colorado     Texas  New York      Ohio
2000Q4  0.487329  0.104466  0.020495 -0.273945
2001Q1  0.487329  0.104466  0.020495 -0.273945
2001Q2  0.487329  0.104466  0.020495 -0.273945
2001Q3  0.487329  0.104466  0.020495 -0.273945
2001Q4  0.203125  0.162429  0.056146 -0.103794
2002Q1  0.203125  0.162429  0.056146 -0.103794
2002Q2  0.203125  0.162429  0.056146 -0.103794
2002Q3  0.203125  0.162429  0.056146 -0.103794
```

### 分组时间重采样

对于时间序列数据，`resample` 方法在语义上是一个基于时间间隔化的分组操作。这里有一个小示例表：

```
In [239]: N = 15

In [240]: times = pd.date_range("2017-05-20 00:00", freq="1min", periods=N)

In [241]: df = pd.DataFrame({"time": times,
   .....:                    "value": np.arange(N)})

In [242]: df
Out[242]: 
                  time  value
0  2017-05-20 00:00:00      0
1  2017-05-20 00:01:00      1
2  2017-05-20 00:02:00      2
3  2017-05-20 00:03:00      3
4  2017-05-20 00:04:00      4
5  2017-05-20 00:05:00      5
6  2017-05-20 00:06:00      6
7  2017-05-20 00:07:00      7
8  2017-05-20 00:08:00      8
9  2017-05-20 00:09:00      9
10 2017-05-20 00:10:00     10
11 2017-05-20 00:11:00     11
12 2017-05-20 00:12:00     12
13 2017-05-20 00:13:00     13
14 2017-05-20 00:14:00     14
```

这里，我们可以按 `"time"` 索引，然后进行重采样：

```
In [243]: df.set_index("time").resample("5min").count()
Out[243]: 
                     value
time                      
2017-05-20 00:00:00      5
2017-05-20 00:05:00      5
2017-05-20 00:10:00      5
```

假设一个 DataFrame 包含多个时间序列，由一个额外的分组键列标记：

```
In [244]: df2 = pd.DataFrame({"time": times.repeat(3),
   .....:                     "key": np.tile(["a", "b", "c"], N),
   .....:                     "value": np.arange(N * 3.)})

In [245]: df2.head(7)
Out[245]: 
                 time key  value
0 2017-05-20 00:00:00   a    0.0
1 2017-05-20 00:00:00   b    1.0
2 2017-05-20 00:00:00   c    2.0
3 2017-05-20 00:01:00   a    3.0
4 2017-05-20 00:01:00   b    4.0
5 2017-05-20 00:01:00   c    5.0
6 2017-05-20 00:02:00   a    6.0
```

为了对 `"key"` 的每个值进行相同的重采样，我们引入 `pandas.Grouper` 对象：

```
In [246]: time_key = pd.Grouper(freq="5min")
```

然后我们可以设置时间索引，按 `"key"` 和 `time_key` 分组，并进行聚合：

```
In [247]: resampled = (df2.set_index("time")
   .....:              .groupby(["key", time_key])
   .....:              .sum())

In [248]: resampled
Out[248]: 
                         value
key time                      
a   2017-05-20 00:00:00   30.0
    2017-05-20 00:05:00  105.0
    2017-05-20 00:10:00  180.0
b   2017-05-20 00:00:00   35.0
    2017-05-20 00:05:00  110.0
    2017-05-20 00:10:00  185.0
c   2017-05-20 00:00:00   40.0
    2017-05-20 00:05:00  115.0
    2017-05-20 00:10:00  190.0

In [249]: resampled.reset_index()
Out[249]: 
  key                time  value
0   a 2017-05-20 00:00:00   30.0
1   a 2017-05-20 00:05:00  105.0
2   a 2017-05-20 00:10:00  180.0
3   b 2017-05-20 00:00:00   35.0
4   b 2017-05-20 00:05:00  110.0
5   b 2017-05-20 00:10:00  185.0
6   c 2017-05-20 00:00:00   40.0
7   c 2017-05-20 00:05:00  115.0
8   c 2017-05-20 00:10:00  190.0
```

使用 `pandas.Grouper` 的一个约束是时间必须是 Series 或 DataFrame 的索引。

## 11.7 移动窗口函数

用于时间序列操作的一类重要数组变换是基于滑动窗口或指数衰减权重计算的统计量和其他函数。这对于平滑有噪声或有间隙的数据非常有用。我称这些为*移动窗口函数*，尽管它们也包括没有固定长度窗口的函数，如指数加权移动平均。与其他统计函数一样，它们也会自动排除缺失数据。

在深入探讨之前，我们可以加载一些时间序列数据并将其重采样为工作日频率：

```
In [250]: close_px_all = pd.read_csv("examples/stock_px.csv",
   .....:                            parse_dates=True, index_col=0)

In [251]: close_px = close_px_all[["AAPL", "MSFT", "XOM"]]

In [252]: close_px = close_px.resample("B").ffill()
```

我现在介绍 `rolling` 运算符，它的行为类似于 `resample` 和 `groupby`。它可以在 Series 或 DataFrame 上调用，并指定一个 `window`（表示为周期数；参见 图 11-4 查看生成的图表）：

```
In [253]: close_px["AAPL"].plot()
Out[253]: <AxesSubplot:>

In [254]: close_px["AAPL"].rolling(250).mean().plot()
```

![](img/apple_daily_ma250.png)

### 图 11-4\. 苹果股价及 250 日移动平均线

表达式 `rolling(250)` 的行为类似于 `groupby`，但它不是进行分组，而是创建一个对象，该对象支持在 250 天的滑动窗口上进行分组。因此，这里我们得到了苹果股价的 250 天移动窗口平均值。

默认情况下，滚动函数要求窗口中的所有值都非 NA。这种行为可以改变以处理缺失数据，特别是，在时间序列的开头，你拥有的数据周期数将少于 `window`（参见 图 11-5）：



## 11.8 结论

时间序列数据需要与我们在前面章节中探讨的其他类型数据不同的分析和数据转换工具。

在下一章中，我们将展示如何开始使用 `statsmodels` 和 `scikit-learn` 等建模库。

---

# 第 12 章 Python 建模库简介

在本书中，我专注于为在 Python 中进行数据分析提供编程基础。由于数据分析师和科学家经常报告在数据整理和准备上花费了不成比例的时间，本书的结构反映了掌握这些技术的重要性。

你将使用哪个库来开发模型取决于具体应用。许多统计问题可以通过更简单的技术（如普通最小二乘回归）来解决，而其他问题可能需要更高级的机器学习方法。幸运的是，Python 已经成为实现分析方法的首选语言之一，因此在完成本书后，你可以探索许多工具。

---

## 指数加权函数

使用固定窗口大小和等权重观测值的替代方法是指定一个常数*衰减因子*，以给近期观测值更大的权重。有几种方法可以指定衰减因子。一种流行的方法是使用*跨度*，这使得结果与窗口大小等于跨度的简单移动窗口函数具有可比性。

由于指数加权统计量对近期观测值赋予更大的权重，与等权重版本相比，它能更快地“适应”变化。

pandas 提供了 `ewm` 运算符（代表指数加权移动），与 `rolling` 和 `expanding` 配合使用。以下是一个比较苹果股票价格 30 天移动平均线与指数加权（EW）移动平均线（`span=60`）的示例（参见图 11-7）：

```python
In [265]: aapl_px = close_px["AAPL"]["2006":"2007"]

In [266]: ma30 = aapl_px.rolling(30, min_periods=20).mean()

In [267]: ewma30 = aapl_px.ewm(span=30).mean()

In [268]: aapl_px.plot(style="k-", label="Price")
Out[268]: <AxesSubplot:>

In [269]: ma30.plot(style="k--", label="Simple Moving Avg")
Out[269]: <AxesSubplot:>

In [270]: ewma30.plot(style="k-", label="EW MA")
Out[270]: <AxesSubplot:>

In [271]: plt.legend()
```

![](img/timeseries_ewma.png)

### 图 11-7 简单移动平均线与指数加权移动平均线对比

## 二元移动窗口函数

一些统计运算符（如相关性和协方差）需要在两个时间序列上操作。例如，金融分析师通常对股票与基准指数（如标普 500 指数）的相关性感兴趣。为此，我们首先计算所有感兴趣时间序列的百分比变化：

```python
In [273]: spx_px = close_px_all["SPX"]

In [274]: spx_rets = spx_px.pct_change()

In [275]: returns = close_px.pct_change()
```

调用 `rolling` 后，`corr` 聚合函数可以计算与 `spx_rets` 的滚动相关性（结果图见图 11-8）：

```python
In [276]: corr = returns["AAPL"].rolling(125, min_periods=100).corr(spx_rets)

In [277]: corr.plot()
```

![](img/roll_correl_aapl.png)

### 图 11-8 六个月 AAPL 收益率与标普 500 指数的相关性

假设你想计算标普 500 指数与许多股票的滚动相关性。你可以像上面为苹果股票所做的那样编写循环来计算每只股票的相关性，但如果每只股票是单个 DataFrame 中的一列，我们可以通过在 DataFrame 上调用 `rolling` 并传递 `spx_rets` Series 来一次性计算所有滚动相关性。

结果图见图 11-9：

```python
In [279]: corr = returns.rolling(125, min_periods=100).corr(spx_rets)

In [280]: corr.plot()
```

![](img/roll_correl_all.png)

### 图 11-9 六个月收益率与标普 500 指数的相关性

## 用户自定义移动窗口函数

`rolling` 上的 `apply` 方法及相关方法提供了一种在移动窗口上应用自定义数组函数的方式。唯一的要求是该函数能从数组的每个片段中产生单个值（归约）。例如，虽然我们可以使用 `rolling(...).quantile(q)` 计算样本分位数，但我们可能对样本中特定值的百分位数排名感兴趣。`scipy.stats.percentileofscore` 函数正是做这个的（结果图见图 11-10）：

```python
In [282]: from scipy.stats import percentileofscore

In [283]: def score_at_2percent(x):
   .....:     return percentileofscore(x, 0.02)

In [284]: result = returns["AAPL"].rolling(250).apply(score_at_2percent)

In [285]: result.plot()
```

![](img/roll_apply_ex.png)

### 图 11-10 一年窗口内 2% AAPL 收益率的百分位数排名

如果你还没有安装 SciPy，可以使用 `conda` 或 `pip` 安装：

```bash
conda install scipy
```

---

## 移动窗口函数

要计算移动窗口函数，我们使用 `rolling` 方法，它类似于 `resample` 和 `groupby`。它有一个 `window` 参数，表示窗口的大小。让我们通过一些示例来说明。

首先，我们创建一个时间序列，然后计算 250 天的滚动标准差，并绘制结果：

```python
In [255]: plt.figure()
Out[255]: <Figure size 1000x600 with 0 Axes>

In [256]: std250 = close_px["AAPL"].pct_change().rolling(250, min_periods=10).std()

In [257]: std250[5:12]
Out[257]: 
2003-01-09         NaN
2003-01-10         NaN
2003-01-13         NaN
2003-01-14         NaN
2003-01-15         NaN
2003-01-16    0.009628
2003-01-17    0.013818
Freq: B, Name: AAPL, dtype: float64

In [258]: std250.plot()
```

![](img/apple_daily_std250.png)

### 图 11-5 苹果 250 天日收益率标准差

要计算*扩展窗口均值*，请使用 `expanding` 运算符而不是 `rolling`。扩展均值从与滚动窗口相同的点开始时间窗口，并增加窗口大小，直到包含整个序列。`std250` 时间序列上的扩展窗口均值如下所示：

```python
In [259]: expanding_mean = std250.expanding().mean()
```

在 DataFrame 上调用移动窗口函数会将转换应用于每一列（参见图 11-6）：

```python
In [261]: plt.style.use('grayscale')

In [262]: close_px.rolling(60).mean().plot(logy=True)
```

![](img/stocks_daily_ma60.png)

### 图 11-6 股票价格 60 天移动平均线（对数 y 轴）

`rolling` 函数还接受一个字符串，表示固定大小的时间偏移量，而不是固定数量的周期。使用此表示法对于不规则时间序列很有用。这些字符串与传递给 `resample` 的字符串相同。例如，我们可以这样计算 20 天滚动均值：

```python
In [263]: close_px.rolling("20D").mean()
Out[263]: 
                  AAPL       MSFT        XOM
2003-01-02    7.400000  21.110000  29.220000
2003-01-03    7.425000  21.125000  29.230000
2003-01-06    7.433333  21.256667  29.473333
2003-01-07    7.432500  21.425000  29.342500
2003-01-08    7.402000  21.402000  29.240000
...                ...        ...        ...
2011-10-10  389.351429  25.602143  72.527857
2011-10-11  388.505000  25.674286  72.835000
2011-10-12  388.531429  25.810000  73.400714
2011-10-13  388.826429  25.961429  73.905000
2011-10-14  391.038000  26.048667  74.185333
[2292 rows x 3 columns]
```

---

> [1] `closed` 和 `label` 的默认值选择对某些用户来说可能有点奇怪。默认情况下，除了特定集合（`"M"`、`"A"`、`"Q"`、`"BM"`、`"BQ"` 和 `"W"`）外，所有情况都是 `closed="left"`，对于这些特定集合，默认值是 `closed="right"`。选择这些默认值是为了使结果更直观，但值得注意的是，默认值并不总是其中之一。



在本章中，我将回顾 pandas 的一些特性，这些特性在你来回切换于 pandas 数据整理与模型拟合及评分之间时可能会有所帮助。然后，我将简要介绍两个流行的建模工具包：[statsmodels](http://statsmodels.org) 和 [scikit-learn](http://scikit-learn.org)。由于这两个项目都足够庞大，值得各自拥有一本专门的书籍，因此我不打算全面介绍，而是引导你查阅这两个项目的在线文档，以及其他一些关于数据科学、统计学和机器学习的 Python 相关书籍。

## 12.1 pandas 与模型代码的接口

模型开发的一个常见工作流程是使用 pandas 进行数据加载和清洗，然后切换到建模库来构建模型本身。模型开发过程中的一个重要部分在机器学习中被称为*特征工程*。这可以描述任何从原始数据集中提取信息的数据转换或分析，这些信息在建模上下文中可能有用。我们在本书中探讨的数据聚合和 GroupBy 工具在特征工程上下文中经常使用。

虽然“良好”特征工程的细节超出了本书的范围，但我将展示一些方法，以使 pandas 数据操作与建模之间的切换尽可能顺畅。

pandas 与其他分析库的接触点通常是 NumPy 数组。要将 DataFrame 转换为 NumPy 数组，请使用 `to_numpy` 方法：

```
In [12]: data = pd.DataFrame({
   ....:     'x0': [1, 2, 3, 4, 5],
   ....:     'x1': [0.01, -0.01, 0.25, -4.1, 0.],
   ....:     'y': [-1.5, 0., 3.6, 1.3, -2.]})

In [13]: data
Out[13]: 
   x0    x1    y
0   1  0.01 -1.5
1   2 -0.01  0.0
2   3  0.25  3.6
3   4 -4.10  1.3
4   5  0.00 -2.0

In [14]: data.columns
Out[14]: Index(['x0', 'x1', 'y'], dtype='object')

In [15]: data.to_numpy()
Out[15]: 
array([[ 1\.  ,  0.01, -1.5 ],
       [ 2\.  , -0.01,  0\.  ],
       [ 3\.  ,  0.25,  3.6 ],
       [ 4\.  , -4.1 ,  1.3 ],
       [ 5\.  ,  0\.  , -2\.  ]])
```

要转换回 DataFrame，正如你可能从前面的章节中回忆起的那样，你可以传递一个带有可选列名的二维 ndarray：

```
In [16]: df2 = pd.DataFrame(data.to_numpy(), columns=['one', 'two', 'three'])

In [17]: df2
Out[17]: 
   one   two  three
0  1.0  0.01   -1.5
1  2.0 -0.01    0.0
2  3.0  0.25    3.6
3  4.0 -4.10    1.3
4  5.0  0.00   -2.0
```

`to_numpy` 方法旨在数据是同质的情况下使用——例如，所有数值类型。如果你有异构数据，结果将是一个 Python 对象的 ndarray：

```
In [18]: df3 = data.copy()

In [19]: df3['strings'] = ['a', 'b', 'c', 'd', 'e']

In [20]: df3
Out[20]: 
   x0    x1    y strings
0   1  0.01 -1.5       a
1   2 -0.01  0.0       b
2   3  0.25  3.6       c
3   4 -4.10  1.3       d
4   5  0.00 -2.0       e

In [21]: df3.to_numpy()
Out[21]: 
array([[1, 0.01, -1.5, 'a'],
       [2, -0.01, 0.0, 'b'],
       [3, 0.25, 3.6, 'c'],
       [4, -4.1, 1.3, 'd'],
       [5, 0.0, -2.0, 'e']], dtype=object)
```

对于某些模型，你可能希望只使用列的子集。我建议使用 `loc` 索引与 `to_numpy` 结合：

```
In [22]: model_cols = ['x0', 'x1']

In [23]: data.loc[:, model_cols].to_numpy()
Out[23]: 
array([[ 1\.  ,  0.01],
       [ 2\.  , -0.01],
       [ 3\.  ,  0.25],
       [ 4\.  , -4.1 ],
       [ 5\.  ,  0\.  ]])
```

一些库原生支持 pandas，并自动为你完成部分工作：将 DataFrame 转换为 NumPy，并将模型参数名称附加到输出表或 Series 的列上。在其他情况下，你将必须手动执行这种“元数据管理”。

在第 7.5 节，“分类数据”中，我们探讨了 pandas 的 `Categorical` 类型和 `pandas.get_dummies` 函数。假设我们的示例数据集中有一个非数值列：

```
In [24]: data['category'] = pd.Categorical(['a', 'b', 'a', 'a', 'b'],
   ....:                                   categories=['a', 'b'])

In [25]: data
Out[25]: 
   x0    x1    y category
0   1  0.01 -1.5        a
1   2 -0.01  0.0        b
2   3  0.25  3.6        a
3   4 -4.10  1.3        a
4   5  0.00 -2.0        b
```

如果我们想用虚拟变量替换 `'category'` 列，我们创建虚拟变量，删除 `'category'` 列，然后连接结果：

```
In [26]: dummies = pd.get_dummies(data.category, prefix='category')

In [27]: data_with_dummies = data.drop('category', axis=1).join(dummies)

In [28]: data_with_dummies
Out[28]: 
   x0    x1    y  category_a  category_b
0   1  0.01 -1.5           1           0
1   2 -0.01  0.0           0           1
2   3  0.25  3.6           1           0
3   4 -4.10  1.3           1           0
4   5  0.00 -2.0           0           1
```

使用虚拟变量拟合某些统计模型存在一些细微差别。当你拥有超过简单数值列时，使用 Patsy（下一节的主题）可能更简单且不易出错。

## 12.2 使用 Patsy 创建模型描述

[Patsy](https://patsy.readthedocs.io/) 是一个 Python 库，用于使用基于字符串的“公式语法”描述统计模型（特别是线性模型），其灵感来源于（但不完全等同于）R 和 S 统计编程语言使用的公式语法。当你安装 statsmodels 时，它会自动安装：

```
conda install statsmodels
```

Patsy 在 statsmodels 中指定线性模型方面得到了很好的支持，因此我将重点介绍一些主要功能，以帮助你快速上手。Patsy 的*公式*是一种特殊的字符串语法，看起来像：

```
y ~ x0 + x1
```

语法 `a + b` 并不意味着将 `a` 加到 `b`，而是表示这些是为模型创建的*设计矩阵*中的*项*。`patsy.dmatrices` 函数接受一个公式字符串以及一个数据集（可以是 DataFrame 或数组字典），并为线性模型生成设计矩阵：

```
In [29]: data = pd.DataFrame({
   ....:     'x0': [1, 2, 3, 4, 5],
   ....:     'x1': [0.01, -0.01, 0.25, -4.1, 0.],
   ....:     'y': [-1.5, 0., 3.6, 1.3, -2.]})

In [30]: data
Out[30]: 
   x0    x1    y
0   1  0.01 -1.5
1   2 -0.01  0.0
2   3  0.25  3.6
3   4 -4.10  1.3
4   5  0.00 -2.0

In [31]: import patsy

In [32]: y, X = patsy.dmatrices('y ~ x0 + x1', data)
```

现在我们有：

```
In [33]: y
Out[33]: 
DesignMatrix with shape (5, 1)
     y
  -1.5
   0.0
   3.6
   1.3
  -2.0
  Terms:
    'y' (column 0)

In [34]: X
Out[34]: 
DesignMatrix with shape (5, 3)
  Intercept  x0     x1
          1   1   0.01
          1   2  -0.01
          1   3   0.25
          1   4  -4.10
          1   5   0.00
  Terms:
    'Intercept' (column 0)
    'x0' (column 1)
    'x1' (column 2)
```

这些 Patsy `DesignMatrix` 实例是带有额外元数据的 NumPy ndarray：

```
In [35]: np.asarray(y)
Out[35]: 
array([[-1.5],
       [ 0\. ],
       [ 3.6],
       [ 1.3],
       [-2\. ]])

In [36]: np.asarray(X)
Out[36]: 
array([[ 1\.  ,  1\.  ,  0.01],
       [ 1\.  ,  2\.  , -0.01],
       [ 1\.  ,  3\.  ,  0.25],
       [ 1\.  ,  4\.  , -4.1 ],
       [ 1\.  ,  5\.  ,  0\.  ]])
```

你可能想知道 `Intercept` 项从何而来。这是像普通最小二乘（OLS）回归这样的线性模型的惯例。你可以通过向模型添加 `+ 0` 项来抑制截距：

```
In [37]: patsy.dmatrices('y ~ x0 + x1 + 0', data)[1]
Out[37]: 
DesignMatrix with shape (5, 2)
  x0     x1
   1   0.01
   2  -0.01
   3   0.25
   4  -4.10
   5   0.00
  Terms:
    'x0' (column 0)
    'x1' (column 1)
```

Patsy 对象可以直接传递给像 `numpy.linalg.lstsq` 这样的算法，该算法执行普通最小二乘回归：

```
In [38]: coef, resid, _, _ = np.linalg.lstsq(X, y)
```



模型元数据保留在 `design_info` 属性中，因此你可以将模型列名重新附加到拟合系数上以获得一个 Series，例如：

```
In [39]: coef
Out[39]: 
array([[ 0.3129],
       [-0.0791],
       [-0.2655]])

In [40]: coef = pd.Series(coef.squeeze(), index=X.design_info.column_names)

In [41]: coef
Out[41]: 
Intercept    0.312910
x0          -0.079106
x1          -0.265464
dtype: float64
```

### Patsy 公式中的数据转换

你可以在 Patsy 公式中混合 Python 代码；当计算公式时，库会尝试在封闭作用域中查找你使用的函数：

```
In [42]: y, X = patsy.dmatrices('y ~ x0 + np.log(np.abs(x1) + 1)', data)

In [43]: X
Out[43]: 
DesignMatrix with shape (5, 3)
  Intercept  x0  np.log(np.abs(x1) + 1)
          1   1                 0.00995
          1   2                 0.00995
          1   3                 0.22314
          1   4                 1.62924
          1   5                 0.00000
  Terms:
    'Intercept' (column 0)
    'x0' (column 1)
    'np.log(np.abs(x1) + 1)' (column 2)
```

一些常用的变量转换包括*标准化*（均值为 0，方差为 1）和*中心化*（减去均值）。Patsy 内置了用于此目的的函数：

```
In [44]: y, X = patsy.dmatrices('y ~ standardize(x0) + center(x1)', data)

In [45]: X
Out[45]: 
DesignMatrix with shape (5, 3)
  Intercept  standardize(x0)  center(x1)
          1         -1.41421        0.78
          1         -0.70711        0.76
          1          0.00000        1.02
          1          0.70711       -3.33
          1          1.41421        0.77
  Terms:
    'Intercept' (column 0)
    'standardize(x0)' (column 1)
    'center(x1)' (column 2)
```

作为建模过程的一部分，你可能在一个数据集上拟合模型，然后基于另一个数据集评估模型。这可能是一个*留出*部分或稍后观察到的新数据。当应用像 `center` 和 `standardize` 这样的转换时，在使用模型基于新数据进行预测时应小心。这些被称为*有状态*转换，因为在转换新数据集时，你必须使用原始数据集的均值或标准差等统计量。

`patsy.build_design_matrices` 函数可以使用从原始*样本内*数据集保存的信息，将转换应用于新的*样本外*数据：

```
In [46]: new_data = pd.DataFrame({
   ....:     'x0': [6, 7, 8, 9],
   ....:     'x1': [3.1, -0.5, 0, 2.3],
   ....:     'y': [1, 2, 3, 4]})

In [47]: new_X = patsy.build_design_matrices([X.design_info], new_data)

In [48]: new_X
Out[48]: 
[DesignMatrix with shape (4, 3)
   Intercept  standardize(x0)  center(x1)
           1          2.12132        3.87
           1          2.82843        0.27
           1          3.53553        0.77
           1          4.24264        3.07
   Terms:
     'Intercept' (column 0)
     'standardize(x0)' (column 1)
     'center(x1)' (column 2)]
```

因为在 Patsy 公式的上下文中，加号（`+`）不表示加法，所以当你想按名称添加数据集中的列时，必须将它们包装在特殊的 `I` 函数中：

```
In [49]: y, X = patsy.dmatrices('y ~ I(x0 + x1)', data)

In [50]: X
Out[50]: 
DesignMatrix with shape (5, 2)
  Intercept  I(x0 + x1)
          1        1.01
          1        1.99
          1        3.25
          1       -0.10
          1        5.00
  Terms:
    'Intercept' (column 0)
    'I(x0 + x1)' (column 1)
```

Patsy 在 `patsy.builtins` 模块中还有其他几个内置转换。更多信息请参阅在线文档。

分类数据有一类特殊的转换，我接下来解释。

### 分类数据与 Patsy

非数值数据可以通过多种不同的方式转换为模型设计矩阵。对这个主题的完整讨论超出了本书的范围，最好结合统计学课程一起学习。

当你在 Patsy 公式中使用非数值项时，它们默认会被转换为虚拟变量。如果存在截距项，其中一个水平会被省略以避免共线性：

```
In [51]: data = pd.DataFrame({
   ....:     'key1': ['a', 'a', 'b', 'b', 'a', 'b', 'a', 'b'],
   ....:     'key2': [0, 1, 0, 1, 0, 1, 0, 0],
   ....:     'v1': [1, 2, 3, 4, 5, 6, 7, 8],
   ....:     'v2': [-1, 0, 2.5, -0.5, 4.0, -1.2, 0.2, -1.7]
   ....: })

In [52]: y, X = patsy.dmatrices('v2 ~ key1', data)

In [53]: X
Out[53]: 
DesignMatrix with shape (8, 2)
  Intercept  key1[T.b]
          1          0
          1          0
          1          1
          1          1
          1          0
          1          1
          1          0
          1          1
  Terms:
    'Intercept' (column 0)
    'key1' (column 1)
```

如果你从模型中省略截距项，那么每个类别值的列都将包含在模型设计矩阵中：

```
In [54]: y, X = patsy.dmatrices('v2 ~ key1 + 0', data)

In [55]: X
Out[55]: 
DesignMatrix with shape (8, 2)
  key1[a]  key1[b]
        1        0
        1        0
        0        1
        0        1
        1        0
        0        1
        1        0
        0        1
  Terms:
    'key1' (columns 0:2)
```

数值列可以使用 `C` 函数解释为分类数据：

```
In [56]: y, X = patsy.dmatrices('v2 ~ C(key2)', data)

In [57]: X
Out[57]: 
DesignMatrix with shape (8, 2)
  Intercept  C(key2)[T.1]
          1             0
          1             1
          1             0
          1             1
          1             0
          1             1
          1             0
          1             0
  Terms:
    'Intercept' (column 0)
    'C(key2)' (column 1)
```

当你在模型中使用多个分类项时，情况可能更复杂，因为你可以包含 `key1:key2` 形式的交互项，例如，这可以用于方差分析（ANOVA）模型：

```
In [58]: data['key2'] = data['key2'].map({0: 'zero', 1: 'one'})

In [59]: data
Out[59]: 
  key1  key2  v1   v2
0    a  zero   1 -1.0
1    a   one   2  0.0
2    b  zero   3  2.5
3    b   one   4 -0.5
4    a  zero   5  4.0
5    b   one   6 -1.2
6    a  zero   7  0.2
7    b  zero   8 -1.7

In [60]: y, X = patsy.dmatrices('v2 ~ key1 + key2', data)

In [61]: X
Out[61]: 
DesignMatrix with shape (8, 3)
  Intercept  key1[T.b]  key2[T.zero]
          1          0             1
          1          0             0
          1          1             1
          1          1             0
          1          0             1
          1          1             0
          1          0             1
          1          1             1
  Terms:
    'Intercept' (column 0)
    'key1' (column 1)
    'key2' (column 2)

In [62]: y, X = patsy.dmatrices('v2 ~ key1 + key2 + key1:key2', data)

In [63]: X
Out[63]: 
DesignMatrix with shape (8, 4)
  Intercept  key1[T.b]  key2[T.zero]  key1[T.b]:key2[T.zero]
          1          0             1                       0
          1          0             0                       0
          1          1             1                       1
          1          1             0                       0
          1          0             1                       0
          1          1             0                       0
          1          0             1                       0
          1          1             1                       1
  Terms:
    'Intercept' (column 0)
    'key1' (column 1)
    'key2' (column 2)
    'key1:key2' (column 3)
```

Patsy 还提供了其他转换分类数据的方法，包括针对具有特定顺序的项的转换。更多信息请参阅在线文档。

## 12.3 statsmodels 简介




[statsmodels](http://www.statsmodels.org) 是一个用于拟合多种统计模型、执行统计检验以及数据探索和可视化的 Python 库。`statsmodels` 包含更多“经典”的频率统计方法，而贝叶斯方法和机器学习模型则在其他库中。

`statsmodels` 中包含的一些模型类型有：

*   线性模型、广义线性模型和稳健线性模型

*   线性混合效应模型

*   方差分析（ANOVA）方法

*   时间序列过程和状态空间模型

*   广义矩方法

在接下来的几页中，我们将使用 `statsmodels` 中的一些基本工具，并探索如何使用带有 Patsy 公式和 pandas `DataFrame` 对象的建模接口。如果你之前在 Patsy 讨论中没有安装 `statsmodels`，现在可以安装：

```
conda install statsmodels
```

### 估计线性模型

`statsmodels` 中有几种线性回归模型，从更基础的（例如普通最小二乘法）到更复杂的（例如迭代再加权最小二乘法）。

`statsmodels` 中的线性模型有两种不同的主要接口：基于数组的和基于公式的。这些通过以下 API 模块导入来访问：

```
import statsmodels.api as sm
import statsmodels.formula.api as smf
```

为了展示如何使用它们，我们从一些随机数据生成一个线性模型。在 Jupyter 单元格中运行以下代码：

```
### 为了使示例可重现
rng = np.random.default_rng(seed=12345)

def dnorm(mean, variance, size=1):
    if isinstance(size, int):
        size = size,
    return mean + np.sqrt(variance) * rng.standard_normal(*size)

N = 100
X = np.c_[dnorm(0, 0.4, size=N),
          dnorm(0, 0.6, size=N),
          dnorm(0, 0.2, size=N)]
eps = dnorm(0, 0.1, size=N)
beta = [0.1, 0.3, 0.5]

y = np.dot(X, beta) + eps
```

这里，我写下了具有已知参数 `beta` 的“真实”模型。在这种情况下，`dnorm` 是一个用于生成具有特定均值和方差的正态分布数据的辅助函数。所以现在我们有：

```
In [66]: X[:5]
Out[66]: 
array([[-0.9005, -0.1894, -1.0279],
       [ 0.7993, -1.546 , -0.3274],
       [-0.5507, -0.1203,  0.3294],
       [-0.1639,  0.824 ,  0.2083],
       [-0.0477, -0.2131, -0.0482]])

In [67]: y[:5]
Out[67]: array([-0.5995, -0.5885,  0.1856, -0.0075, -0.0154])
```

线性模型通常带有一个截距项进行拟合，正如我们之前在 Patsy 中看到的。`sm.add_constant` 函数可以向现有矩阵添加一个截距列：

```
In [68]: X_model = sm.add_constant(X)

In [69]: X_model[:5]
Out[69]: 
array([[ 1\.    , -0.9005, -0.1894, -1.0279],
       [ 1\.    ,  0.7993, -1.546 , -0.3274],
       [ 1\.    , -0.5507, -0.1203,  0.3294],
       [ 1\.    , -0.1639,  0.824 ,  0.2083],
       [ 1\.    , -0.0477, -0.2131, -0.0482]])
```

`sm.OLS` 类可以拟合普通最小二乘线性回归：

```
In [70]: model = sm.OLS(y, X)
```

模型的 `fit` 方法返回一个回归结果对象，其中包含估计的模型参数和其他诊断信息：

```
In [71]: results = model.fit()

In [72]: results.params
Out[72]: array([0.0668, 0.268 , 0.4505])
```

`results` 上的 `summary` 方法可以打印模型的详细诊断输出：

```
In [73]: print(results.summary())
OLS Regression Results                                
=================================================================================
======
Dep. Variable:                      y   R-squared (uncentered):                  
 0.469
Model:                            OLS   Adj. R-squared (uncentered):             
 0.452
Method:                 Least Squares   F-statistic:                             
 28.51
Date:                Fri, 12 Aug 2022   Prob (F-statistic):                    2.
66e-13
Time:                        14:09:18   Log-Likelihood:                         -
25.611
No. Observations:                 100   AIC:                                     
 57.22
Df Residuals:                      97   BIC:                                     
 65.04
Df Model:                           3                                            

Covariance Type:            nonrobust                                            

==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
x1             0.0668      0.054      1.243      0.217      -0.040       0.174
x2             0.2680      0.042      6.313      0.000       0.184       0.352
x3             0.4505      0.068      6.605      0.000       0.315       0.586
==============================================================================
Omnibus:                        0.435   Durbin-Watson:                   1.869
Prob(Omnibus):                  0.805   Jarque-Bera (JB):                0.301
Skew:                           0.134   Prob(JB):                        0.860
Kurtosis:                       2.995   Cond. No.                         1.64
==============================================================================
Notes:
[1] R² is computed without centering (uncentered) since the model does not contai
n a constant.
[2] Standard Errors assume that the covariance matrix of the errors is correctly 
specified.
```

这里的参数名称被赋予了通用名称 `x1, x2` 等。假设所有模型参数都在一个 `DataFrame` 中：

```
In [74]: data = pd.DataFrame(X, columns=['col0', 'col1', 'col2'])

In [75]: data['y'] = y

In [76]: data[:5]
Out[76]: 
       col0      col1      col2         y
0 -0.900506 -0.189430 -1.027870 -0.599527
1  0.799252 -1.545984 -0.327397 -0.588454
2 -0.550655 -0.120254  0.329359  0.185634
3 -0.163916  0.824040  0.208275 -0.007477
4 -0.047651 -0.213147 -0.048244 -0.015374
```

现在我们可以使用 `statsmodels` 公式 API 和 Patsy 公式字符串：

```
In [77]: results = smf.ols('y ~ col0 + col1 + col2', data=data).fit()

In [78]: results.params
Out[78]: 
Intercept   -0.020799
col0         0.065813
col1         0.268970
col2         0.449419
dtype: float64

In [79]: results.tvalues
Out[79]: 
Intercept   -0.652501
col0         1.219768
col1         6.312369
col2         6.567428
dtype: float64
```

观察 `statsmodels` 如何返回附加了 `DataFrame` 列名的 `Series` 结果。当使用公式和 pandas 对象时，我们也不需要使用 `add_constant`。

给定新的样本外数据，你可以根据估计的模型参数计算预测值：

```
In [80]: results.predict(data[:5])
Out[80]: 
0   -0.592959
1   -0.531160
2    0.058636
3    0.283658
4   -0.102947
dtype: float64
```

`statsmodels` 中还有许多用于线性模型结果分析、诊断和可视化的额外工具，你可以探索。除了普通最小二乘法之外，还有其他类型的线性模型。

### 估计时间序列过程

`statsmodels` 中的另一类模型是用于时间序列分析的。其中包括自回归过程、卡尔曼滤波和其他状态空间模型，以及多元自回归模型。

让我们模拟一些具有自回归结构和噪声的时间序列数据。在 Jupyter 中运行以下代码：

```
init_x = 4

values = [init_x, init_x]
N = 1000

b0 = 0.8
b1 = -0.4
noise = dnorm(0, 0.1, N)
for i in range(N):
    new_x = values[-1] * b0 + values[-2] * b1 + noise[i]
    values.append(new_x)
```

这个数据具有 AR(2) 结构（两个*滞后*），参数为 `0.8` 和 `–0.4`。当你拟合一个 AR 模型时，你可能不知道要包含多少个滞后项，所以你可以用一些更大的滞后数来拟合模型：

```
In [82]: from statsmodels.tsa.ar_model import AutoReg

In [83]: MAXLAGS = 5

In [84]: model = AutoReg(values, MAXLAGS)

In [85]: results = model.fit()
```




结果中的估计参数首先显示截距，接着是前两个滞后项的估计值：

```
In [86]: results.params
Out[86]: array([ 0.0235,  0.8097, -0.4287, -0.0334,  0.0427, -0.0567])
```

这些模型的更深层次细节以及如何解释其结果，超出了本书的涵盖范围，但在 `statsmodels` 文档中可以发现更多内容。

## 12.4 scikit-learn 简介

[scikit-learn](http://scikit-learn.org) 是最广泛使用和最受信赖的通用 Python 机器学习工具包之一。它包含广泛的监督和无监督机器学习标准方法，以及用于模型选择与评估、数据转换、数据加载和模型持久化的工具。这些模型可用于分类、聚类、预测和其他常见任务。你可以通过 `conda` 安装 `scikit-learn`，如下所示：

```
conda install scikit-learn
```

关于机器学习以及如何应用 `scikit-learn` 等库来解决现实世界问题，有大量优秀的在线和印刷资源。在本节中，我将简要介绍 `scikit-learn` 的 API 风格。

近年来，`scikit-learn` 中的 `pandas` 集成已显著改进，当你阅读本书时，它可能已经进一步提升。我鼓励你查阅最新的项目文档。

作为本章的示例，我使用了一个来自 Kaggle 竞赛的[经典数据集](https://www.kaggle.com/c/titanic)，该数据集关于 1912 年 *泰坦尼克号* 上乘客的存活率。我们使用 `pandas` 加载训练和测试数据集：

```
In [87]: train = pd.read_csv('datasets/titanic/train.csv')

In [88]: test = pd.read_csv('datasets/titanic/test.csv')

In [89]: train.head(4)
Out[89]: 
   PassengerId  Survived  Pclass  \
0            1         0       3   
1            2         1       1   
2            3         1       3   
3            4         1       1   
                                                  Name     Sex   Age  SibSp  \
0                              Braund, Mr. Owen Harris    male  22.0      1   
1  Cumings, Mrs. John Bradley (Florence Briggs Thayer)  female  38.0      1   
2                               Heikkinen, Miss. Laina  female  26.0      0   
3         Futrelle, Mrs. Jacques Heath (Lily May Peel)  female  35.0      1   
   Parch            Ticket     Fare Cabin Embarked  
0      0         A/5 21171   7.2500   NaN        S  
1      0          PC 17599  71.2833   C85        C  
2      0  STON/O2\. 3101282   7.9250   NaN        S  
3      0            113803  53.1000  C123        S 
```

像 `statsmodels` 和 `scikit-learn` 这样的库通常不能处理缺失数据，因此我们查看各列以检查是否存在包含缺失数据的列：

```
In [90]: train.isna().sum()
Out[90]: 
PassengerId      0
Survived         0
Pclass           0
Name             0
Sex              0
Age            177
SibSp            0
Parch            0
Ticket           0
Fare             0
Cabin          687
Embarked         2
dtype: int64

In [91]: test.isna().sum()
Out[91]: 
PassengerId      0
Pclass           0
Name             0
Sex              0
Age             86
SibSp            0
Parch            0
Ticket           0
Fare             1
Cabin          327
Embarked         0
dtype: int64
```

在像这样的统计和机器学习示例中，一个典型任务是根据数据中的特征预测乘客是否存活。模型在 *训练* 数据集上拟合，然后在样本外的 *测试* 数据集上进行评估。

我想使用 `Age` 作为预测变量，但它存在缺失数据。有多种方法可以进行缺失数据插补，但我将采用一种简单的方法，使用训练数据集的中位数来填充两个表中的空值：

```
In [92]: impute_value = train['Age'].median()

In [93]: train['Age'] = train['Age'].fillna(impute_value)

In [94]: test['Age'] = test['Age'].fillna(impute_value)
```

现在我们需要指定模型。我添加一个 `IsFemale` 列，作为 `'Sex'` 列的编码版本：

```
In [95]: train['IsFemale'] = (train['Sex'] == 'female').astype(int)

In [96]: test['IsFemale'] = (test['Sex'] == 'female').astype(int)
```

然后我们确定一些模型变量并创建 `NumPy` 数组：

```
In [97]: predictors = ['Pclass', 'IsFemale', 'Age']

In [98]: X_train = train[predictors].to_numpy()

In [99]: X_test = test[predictors].to_numpy()

In [100]: y_train = train['Survived'].to_numpy()

In [101]: X_train[:5]
Out[101]: 
array([[ 3.,  0., 22.],
       [ 1.,  1., 38.],
       [ 3.,  1., 26.],
       [ 1.,  1., 35.],
       [ 3.,  0., 35.]])

In [102]: y_train[:5]
Out[102]: array([0, 1, 1, 1, 0])
```

我并不声称这是一个好模型，也不声称这些特征被恰当地构造。我们使用 `scikit-learn` 中的 `LogisticRegression` 模型并创建一个模型实例：

```
In [103]: from sklearn.linear_model import LogisticRegression

In [104]: model = LogisticRegression()
```

我们可以使用模型的 `fit` 方法将此模型拟合到训练数据：

```
In [105]: model.fit(X_train, y_train)
Out[105]: LogisticRegression()
```

现在，我们可以使用 `model.predict` 对测试数据集进行预测：

```
In [106]: y_predict = model.predict(X_test)

In [107]: y_predict[:10]
Out[107]: array([0, 0, 0, 0, 1, 0, 1, 0, 1, 0])
```

如果你有测试数据集的真实值，你可以计算准确率百分比或其他一些误差指标：

```
(y_true == y_predict).mean()
```

在实践中，模型训练通常涉及许多额外的复杂层次。许多模型具有可调参数，并且有诸如 *交叉验证* 之类的技术可用于参数调优，以避免对训练数据过拟合。这通常可以在新数据上产生更好的预测性能或鲁棒性。

交叉验证通过分割训练数据来模拟样本外预测。基于像均方误差这样的模型准确度分数，你可以对模型参数执行网格搜索。一些模型，如逻辑回归，具有内置交叉验证的估计器类。例如，`LogisticRegressionCV` 类可以与一个参数一起使用，该参数指示对模型正则化参数 `C` 进行网格搜索的精细程度：

```
In [108]: from sklearn.linear_model import LogisticRegressionCV

In [109]: model_cv = LogisticRegressionCV(Cs=10)

In [110]: model_cv.fit(X_train, y_train)
Out[110]: LogisticRegressionCV()
```

要手动进行交叉验证，你可以使用 `cross_val_score` 辅助函数，它处理数据分割过程。例如，为了用训练数据的四个非重叠分割对我们的模型进行交叉验证，我们可以这样做：

```
In [111]: from sklearn.model_selection import cross_val_score

In [112]: model = LogisticRegression(C=10)

In [113]: scores = cross_val_score(model, X_train, y_train, cv=4)

In [114]: scores
Out[114]: array([0.7758, 0.7982, 0.7758, 0.7883])
```

默认的评分指标是模型相关的，但可以选择一个显式的评分函数。交叉验证模型训练时间更长，但通常能产生更好的模型性能。

## 12.5 结论

虽然我只触及了一些 Python 建模库的表面，但越来越多的框架用于各种统计和机器学习，要么在 Python 中实现，要么提供 Python 用户界面。

本书特别关注数据整理，但还有许多其他书籍专门介绍建模和数据科学工具。一些优秀的书籍包括：

*   *Introduction to Machine Learning with Python* by Andreas Müller and Sarah Guido (O’Reilly)

*   *Python Data Science Handbook* by Jake VanderPlas (O’Reilly)

*   *Data Science from Scratch: First Principles with Python* by Joel Grus (O’Reilly)

*   *Python Machine Learning* by Sebastian Raschka and Vahid Mirjalili (Packt Publishing)



*   *使用 Scikit-Learn、Keras 和 TensorFlow 进行机器学习实战*，作者：Aurélien Géron（O’Reilly 出版社）

虽然书籍是学习的宝贵资源，但当底层开源软件发生变化时，它们有时会过时。熟悉各种统计或机器学习框架的文档，以跟上最新功能和 API，是一个好主意。

# 第 13 章 数据分析示例

既然我们已经到达本书的最后一章，我们将探讨一些真实世界的数据集。对于每个数据集，我们将使用本书中介绍的技术从原始数据中提取意义。所演示的技术可以应用于所有其他类型的数据集。本章包含一系列杂项示例数据集，你可以使用它们来练习本书中的工具。

示例数据集可以在本书附带的[GitHub 仓库](http://github.com/wesm/pydata-book)中找到。如果你无法访问 GitHub，也可以从[Gitee 上的仓库镜像](https://gitee.com/wesmckinn/pydata-book)获取。

## 13.1 来自 1.USA.gov 的 Bitly 数据

2011 年，URL 缩短服务[Bitly](https://bitly.com)与美国政府网站[USA.gov](https://www.usa.gov)合作，提供从缩短以*.gov*或*.mil*结尾链接的用户那里收集的匿名数据馈送。2011 年，实时馈送和每小时快照都以可下载的文本文件形式提供。在撰写本文时（2022 年），该服务已关闭，但我们为本书示例保留了一个数据文件。

对于每小时快照，每个文件中的每一行都包含一种常见的网络数据格式，称为 JSON，即 JavaScript 对象表示法。例如，如果我们只读取文件的第一行，可能会看到类似这样的内容：

```
In [5]: path = "datasets/bitly_usagov/example.txt"

In [6]: with open(path) as f:
   ...:     print(f.readline())
   ...:
{ "a": "Mozilla\\/5.0 (Windows NT 6.1; WOW64) AppleWebKit\\/535.11
(KHTML, like Gecko) Chrome\\/17.0.963.78 Safari\\/535.11", "c": "US", "nk": 1,
"tz": "America\\/New_York", "gr": "MA", "g": "A6qOVH", "h": "wfLQtf", "l":
"orofrog", "al": "en-US,en;q=0.8", "hh": "1.usa.gov", "r":
"http:\\/\\/www.facebook.com\\/l\\/7AQEFzjSi\\/1.usa.gov\\/wfLQtf", "u":
"http:\\/\\/www.ncbi.nlm.nih.gov\\/pubmed\\/22415991", "t": 1331923247, "hc":
1331822918, "cy": "Danvers", "ll": [ 42.576698, -70.954903 ] }
```

Python 既有内置库也有第三方库用于将 JSON 字符串转换为 Python 字典。这里我们将使用`json`模块及其`loads`函数，对下载的示例文件中的每一行进行调用：

```
import json
with open(path) as f:
    records = [json.loads(line) for line in f]
```

生成的对象`records`现在是一个 Python 字典列表：

```
In [18]: records[0]
Out[18]:
{'a': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/535.11 (KHTML, like Gecko)
Chrome/17.0.963.78 Safari/535.11',
 'al': 'en-US,en;q=0.8',
 'c': 'US',
 'cy': 'Danvers',
 'g': 'A6qOVH',
 'gr': 'MA',
 'h': 'wfLQtf',
 'hc': 1331822918,
 'hh': '1.usa.gov',
 'l': 'orofrog',
 'll': [42.576698, -70.954903],
 'nk': 1,
 'r': 'http://www.facebook.com/l/7AQEFzjSi/1.usa.gov/wfLQtf',
 't': 1331923247,
 'tz': 'America/New_York',
 'u': 'http://www.ncbi.nlm.nih.gov/pubmed/22415991'}
```

### 在纯 Python 中统计时区

假设我们感兴趣的是找出数据集中出现最频繁的时区（`tz`字段）。有很多方法可以做到这一点。首先，让我们再次使用列表推导式提取一个时区列表：

```
In [15]: time_zones = [rec["tz"] for rec in records]
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
<ipython-input-15-abdeba901c13> in <module>
----> 1 time_zones = [rec["tz"] for rec in records]
<ipython-input-15-abdeba901c13> in <listcomp>(.0)
----> 1 time_zones = [rec["tz"] for rec in records]
KeyError: 'tz'
```

哎呀！结果发现并非所有记录都有时区字段。我们可以通过在列表推导式末尾添加检查`if "tz" in rec`来处理这个问题：

```
In [16]: time_zones = [rec["tz"] for rec in records if "tz" in rec]

In [17]: time_zones[:10]
Out[17]: 
['America/New_York',
 'America/Denver',
 'America/New_York',
 'America/Sao_Paulo',
 'America/New_York',
 'America/New_York',
 'Europe/Warsaw',
 '',
 '',
 '']
```

仅查看前 10 个时区，我们看到其中一些是未知的（空字符串）。你也可以过滤掉这些，但我现在先保留它们。接下来，为了按时间区域产生计数，我将展示两种方法：一种较难的方法（仅使用 Python 标准库）和一种较简单的方法（使用 pandas）。一种计数方法是使用字典在遍历时区时存储计数：

```
def get_counts(sequence):
    counts = {}
    for x in sequence:
        if x in counts:
            counts[x] += 1
        else:
            counts[x] = 1
    return counts
```

使用 Python 标准库中更高级的工具，你可以更简洁地编写相同的内容：

```
from collections import defaultdict

def get_counts2(sequence):
    counts = defaultdict(int) # values will initialize to 0
    for x in sequence:
        counts[x] += 1
    return counts
```

我将此逻辑放入函数中只是为了使其更可重用。要在时区上使用它，只需传递`time_zones`列表：

```
In [20]: counts = get_counts(time_zones)

In [21]: counts["America/New_York"]
Out[21]: 1251

In [22]: len(time_zones)
Out[22]: 3440
```

如果我们想要前 10 个时区及其计数，我们可以通过`(count, timezone)`创建一个元组列表并对其进行排序：

```
def top_counts(count_dict, n=10):
    value_key_pairs = [(count, tz) for tz, count in count_dict.items()]
    value_key_pairs.sort()
    return value_key_pairs[-n:]
```

然后我们得到：

```
In [24]: top_counts(counts)
Out[24]: 
[(33, 'America/Sao_Paulo'),
 (35, 'Europe/Madrid'),
 (36, 'Pacific/Honolulu'),
 (37, 'Asia/Tokyo'),
 (74, 'Europe/London'),
 (191, 'America/Denver'),
 (382, 'America/Los_Angeles'),
 (400, 'America/Chicago'),
 (521, ''),
 (1251, 'America/New_York')]
```

如果你搜索 Python 标准库，可能会找到`collections.Counter`类，它使这个任务变得更加简单：

```
In [25]: from collections import Counter

In [26]: counts = Counter(time_zones)

In [27]: counts.most_common(10)
Out[27]: 
[('America/New_York', 1251),
 ('', 521),
 ('America/Chicago', 400),
 ('America/Los_Angeles', 382),
 ('America/Denver', 191),
 ('Europe/London', 74),
 ('Asia/Tokyo', 37),
 ('Pacific/Honolulu', 36),
 ('Europe/Madrid', 35),
 ('America/Sao_Paulo', 33)]
```

### 使用 pandas 统计时区

你可以通过将记录列表传递给`pandas.DataFrame`来从原始记录集创建一个 DataFrame：

```
In [28]: frame = pd.DataFrame(records)
```

我们可以使用`frame.info()`查看这个新 DataFrame 的一些基本信息，例如列名、推断的列类型或缺失值的数量：



```
In [29]: frame.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3560 entries, 0 to 3559
Data columns (total 18 columns):
 #   Column       Non-Null Count  Dtype  
---  ------       --------------  -----  
 0   a            3440 non-null   object 
 1   c            2919 non-null   object 
 2   nk           3440 non-null   float64
 3   tz           3440 non-null   object 
 4   gr           2919 non-null   object 
 5   g            3440 non-null   object 
 6   h            3440 non-null   object 
 7   l            3440 non-null   object 
 8   al           3094 non-null   object 
 9   hh           3440 non-null   object 
 10  r            3440 non-null   object 
 11  u            3440 non-null   object 
 12  t            3440 non-null   float64
 13  hc           3440 non-null   float64
 14  cy           2919 non-null   object 
 15  ll           2919 non-null   object 
 16  _heartbeat_  120 non-null    float64
 17  kw           93 non-null     object 
dtypes: float64(4), object(14)
memory usage: 500.8+ KB

In [30]: frame["tz"].head()
Out[30]: 
0     America/New_York
1       America/Denver
2     America/New_York
3    America/Sao_Paulo
4     America/New_York
Name: tz, dtype: object
```

`frame`的输出显示了大型`DataFrame`对象的*摘要视图*。然后我们可以对`Series`使用`value_counts`方法：

```
In [31]: tz_counts = frame["tz"].value_counts()

In [32]: tz_counts.head()
Out[32]: 
America/New_York       1251
                        521
America/Chicago         400
America/Los_Angeles     382
America/Denver          191
Name: tz, dtype: int64
```

我们可以使用`matplotlib`可视化这些数据。通过为记录中未知或缺失的时区数据填充替代值，可以使图表更美观。我们使用`fillna`方法替换缺失值，并使用布尔数组索引处理空字符串：

```
In [33]: clean_tz = frame["tz"].fillna("Missing")

In [34]: clean_tz[clean_tz == ""] = "Unknown"

In [35]: tz_counts = clean_tz.value_counts()

In [36]: tz_counts.head()
Out[36]: 
America/New_York       1251
Unknown                 521
America/Chicago         400
America/Los_Angeles     382
America/Denver          191
Name: tz, dtype: int64
```

此时，我们可以使用[seaborn 包](http://seaborn.pydata.org)创建水平条形图（结果可视化见图 13-1）：

```
In [38]: import seaborn as sns

In [39]: subset = tz_counts.head()

In [40]: sns.barplot(y=subset.index, x=subset.to_numpy())
```

![](img/usa_gov_counts.png)

### 图 13-1\. 1.usa.gov 样本数据中的主要时区

`a`字段包含有关执行 URL 缩短的浏览器、设备或应用程序的信息：

```
In [41]: frame["a"][1]
Out[41]: 'GoogleMaps/RochesterNY'

In [42]: frame["a"][50]
Out[42]: 'Mozilla/5.0 (Windows NT 5.1; rv:10.0.2) Gecko/20100101 Firefox/10.0.2'

In [43]: frame["a"][51][:50]  # long line
Out[43]: 'Mozilla/5.0 (Linux; U; Android 2.2.2; en-us; LG-P9'
```

解析这些“代理”字符串中的所有有趣信息可能看起来是一项艰巨的任务。一种可能的策略是分离字符串中的第一个标记（大致对应于浏览器功能），并制作另一个用户行为摘要：

```
In [44]: results = pd.Series([x.split()[0] for x in frame["a"].dropna()])

In [45]: results.head(5)
Out[45]: 
0               Mozilla/5.0
1    GoogleMaps/RochesterNY
2               Mozilla/4.0
3               Mozilla/5.0
4               Mozilla/5.0
dtype: object

In [46]: results.value_counts().head(8)
Out[46]: 
Mozilla/5.0                 2594
Mozilla/4.0                  601
GoogleMaps/RochesterNY       121
Opera/9.80                    34
TEST_INTERNET_AGENT           24
GoogleProducer                21
Mozilla/6.0                    5
BlackBerry8520/5.0.0.681       4
dtype: int64
```

现在，假设你想将主要时区分解为 Windows 和非 Windows 用户。作为简化，我们假设如果代理字符串中包含字符串`"Windows"`，则用户使用 Windows。由于某些代理缺失，我们将从数据中排除这些：

```
In [47]: cframe = frame[frame["a"].notna()].copy()
```

我们想计算每一行是否为 Windows：

```
In [48]: cframe["os"] = np.where(cframe["a"].str.contains("Windows"),
   ....:                         "Windows", "Not Windows")

In [49]: cframe["os"].head(5)
Out[49]: 
0        Windows
1    Not Windows
2        Windows
3    Not Windows
4        Windows
Name: os, dtype: object
```

然后，你可以按时区列和这个新的操作系统列表对数据进行分组：

```
In [50]: by_tz_os = cframe.groupby(["tz", "os"])
```

组计数类似于`value_counts`函数，可以使用`size`计算。然后使用`unstack`将结果重塑为表格：

```
In [51]: agg_counts = by_tz_os.size().unstack().fillna(0)

In [52]: agg_counts.head()
Out[52]: 
os                   Not Windows  Windows
tz                                       
                           245.0    276.0
Africa/Cairo                 0.0      3.0
Africa/Casablanca            0.0      1.0
Africa/Ceuta                 0.0      2.0
Africa/Johannesburg          0.0      1.0
```

最后，让我们选择总体的主要时区。为此，我从`agg_counts`中的行计数构建一个间接索引数组。使用`agg_counts.sum("columns")`计算行计数后，我可以调用`argsort()`获取可用于升序排序的索引数组：

```
In [53]: indexer = agg_counts.sum("columns").argsort()

In [54]: indexer.values[:10]
Out[54]: array([24, 20, 21, 92, 87, 53, 54, 57, 26, 55])
```

我使用`take`按该顺序选择行，然后切片最后 10 行（最大值）：

```
In [55]: count_subset = agg_counts.take(indexer[-10:])

In [56]: count_subset
Out[56]: 
os                   Not Windows  Windows
tz                                       
America/Sao_Paulo           13.0     20.0
Europe/Madrid               16.0     19.0
Pacific/Honolulu             0.0     36.0
Asia/Tokyo                   2.0     35.0
Europe/London               43.0     31.0
America/Denver             132.0     59.0
America/Los_Angeles        130.0    252.0
America/Chicago            115.0    285.0
                           245.0    276.0
America/New_York           339.0    912.0
```

`pandas`有一个名为`nlargest`的便捷方法，可以完成相同的操作：

```
In [57]: agg_counts.sum(axis="columns").nlargest(10)
Out[57]: 
tz
America/New_York       1251.0
                        521.0
America/Chicago         400.0
America/Los_Angeles     382.0
America/Denver          191.0
Europe/London            74.0
Asia/Tokyo               37.0
Pacific/Honolulu         36.0
Europe/Madrid            35.0
America/Sao_Paulo        33.0
dtype: float64
```

然后，可以使用 seaborn 的`barplot`函数绘制分组条形图，比较 Windows 和非 Windows 用户的数量（见图 13-2）。我首先调用`count_subset.stack()`并重置索引以重新排列数据，使其与 seaborn 更好地兼容：

```
In [59]: count_subset = count_subset.stack()

In [60]: count_subset.name = "total"

In [61]: count_subset = count_subset.reset_index()

In [62]: count_subset.head(10)
Out[62]: 
                  tz           os  total
0  America/Sao_Paulo  Not Windows   13.0
1  America/Sao_Paulo      Windows   20.0
2      Europe/Madrid  Not Windows   16.0
3      Europe/Madrid      Windows   19.0
4   Pacific/Honolulu  Not Windows    0.0
5   Pacific/Honolulu      Windows   36.0
6         Asia/Tokyo  Not Windows    2.0
7         Asia/Tokyo      Windows   35.0
8      Europe/London  Not Windows   43.0
9      Europe/London      Windows   31.0

In [63]: sns.barplot(x="total", y="tz", hue="os",  data=count_subset)
```

![](img/usa_gov_tz_os.png)



### 图 13-2\. Windows 和非 Windows 用户的顶级时区分布

在较小的分组中，Windows 用户的相对百分比不太容易看清，因此我们将各组百分比归一化，使其总和为 1：

```python
def norm_total(group):
    group["normed_total"] = group["total"] / group["total"].sum()
    return group

results = count_subset.groupby("tz").apply(norm_total)
```

然后在图 13-3 中绘制此图：

```python
sns.barplot(x="normed_total", y="tz", hue="os",  data=results)
```

![](img/usa_gov_tz_os_normed.png)

### 图 13-3\. 顶级时区中 Windows 和非 Windows 用户的百分比

我们可以通过使用 `groupby` 的 `transform` 方法更高效地计算归一化总和：

```python
g = count_subset.groupby("tz")
results2 = count_subset["total"] / g["total"].transform("sum")
```

## 13.2 MovieLens 1M 数据集

[GroupLens Research](https://grouplens.org/datasets/movielens) 提供了多个电影评分数据集，这些数据收集自 1990 年代末和 2000 年代初的 MovieLens 用户。数据包括电影评分、电影元数据（类型和年份）以及用户的人口统计数据（年龄、邮政编码、性别标识和职业）。这类数据在开发基于机器学习算法的推荐系统时通常很有价值。虽然本书不会详细探讨机器学习技术，但我将向你展示如何将这类数据集切片和切块，转换成你需要的确切形式。

MovieLens 1M 数据集包含一百万条评分，来自六千名用户对四千部电影的评价。它分布在三个表中：评分、用户信息和电影信息。我们可以使用 `pandas.read_table` 将每个表加载到 pandas DataFrame 对象中。在 Jupyter 单元格中运行以下代码：

```python
unames = ["user_id", "gender", "age", "occupation", "zip"]
users = pd.read_table("datasets/movielens/users.dat", sep="::",
                      header=None, names=unames, engine="python")

rnames = ["user_id", "movie_id", "rating", "timestamp"]
ratings = pd.read_table("datasets/movielens/ratings.dat", sep="::",
                        header=None, names=rnames, engine="python")

mnames = ["movie_id", "title", "genres"]
movies = pd.read_table("datasets/movielens/movies.dat", sep="::",
                       header=None, names=mnames, engine="python")
```

你可以通过查看每个 DataFrame 来验证是否一切成功：

```python
users.head(5)
```

```
   user_id gender  age  occupation    zip
0        1      F    1          10  48067
1        2      M   56          16  70072
2        3      M   25          15  55117
3        4      M   45           7  02460
4        5      M   25          20  55455
```

```python
ratings.head(5)
```

```
   user_id  movie_id  rating  timestamp
0        1      1193       5  978300760
1        1       661       3  978302109
2        1       914       3  978301968
3        1      3408       4  978300275
4        1      2355       5  978824291
```

```python
movies.head(5)
```

```
   movie_id                               title                        genres
0         1                    Toy Story (1995)   Animation|Children's|Comedy
1         2                      Jumanji (1995)  Adventure|Children's|Fantasy
2         3             Grumpier Old Men (1995)                Comedy|Romance
3         4            Waiting to Exhale (1995)                  Comedy|Drama
4         5  Father of the Bride Part II (1995)                        Comedy
```

```python
ratings
```

```
         user_id  movie_id  rating  timestamp
0              1      1193       5  978300760
1              1       661       3  978302109
2              1       914       3  978301968
3              1      3408       4  978300275
4              1      2355       5  978824291
...          ...       ...     ...        ...
1000204     6040      1091       1  956716541
1000205     6040      1094       5  956704887
1000206     6040       562       5  956704746
1000207     6040      1096       4  956715648
1000208     6040      1097       4  956715569
[1000209 rows x 4 columns]
```

请注意，年龄和职业被编码为整数，表示数据集 *README* 文件中描述的分组。分析分布在三个表中的数据并非易事；例如，假设你想按性别和年龄计算特定电影的平均评分。如你所见，将所有数据合并到一个表中会更方便。使用 pandas 的 `merge` 函数，我们首先将 `ratings` 与 `users` 合并，然后将结果与 `movies` 数据合并。pandas 根据重叠的列名推断用作合并（或 *连接*）键的列：

```python
data = pd.merge(pd.merge(ratings, users), movies)
```

```python
data
```

```
         user_id  movie_id  rating  timestamp gender  age  occupation    zip  \
0              1      1193       5  978300760      F    1          10  48067   
1              2      1193       5  978298413      M   56          16  70072   
2             12      1193       4  978220179      M   25          12  32793   
3             15      1193       4  978199279      M   25           7  22903   
4             17      1193       5  978158471      M   50           1  95350   
...          ...       ...     ...        ...    ...  ...         ...    ...   
1000204     5949      2198       5  958846401      M   18          17  47901   
1000205     5675      2703       3  976029116      M   35          14  30030   
1000206     5780      2845       1  958153068      M   18          17  92886   
1000207     5851      3607       5  957756608      F   18          20  55410   
1000208     5938      2909       4  957273353      M   25           1  35401   
                                               title                genres  
0             One Flew Over the Cuckoo's Nest (1975)                 Drama  
1             One Flew Over the Cuckoo's Nest (1975)                 Drama  
2             One Flew Over the Cuckoo's Nest (1975)                 Drama  
3             One Flew Over the Cuckoo's Nest (1975)                 Drama  
4             One Flew Over the Cuckoo's Nest (1975)                 Drama  
...                                              ...                   ...  
1000204                           Modulations (1998)           Documentary  
1000205                        Broken Vessels (1998)                 Drama  
1000206                            White Boys (1999)                 Drama  
1000207                     One Little Indian (1973)  Comedy|Drama|Western  
1000208  Five Wives, Three Secretaries and Me (1998)           Documentary  
[1000209 rows x 10 columns]
```

```python
data.iloc[0]
```

```
user_id                                            1
movie_id                                        1193
rating                                             5
timestamp                                  978300760
gender                                             F
age                                                1
occupation                                        10
zip                                            48067
title         One Flew Over the Cuckoo's Nest (1975)
genres                                         Drama
Name: 0, dtype: object
```

要按性别分组获取每部电影的平均评分，我们可以使用 `pivot_table` 方法：




```
In [77]: mean_ratings = data.pivot_table("rating", index="title",
   ....:                                 columns="gender", aggfunc="mean")

In [78]: mean_ratings.head(5)
Out[78]: 
gender                                F         M
title                                            
$1,000,000 Duck (1971)         3.375000  2.761905
'Night Mother (1986)           3.388889  3.352941
'Til There Was You (1997)      2.675676  2.733333
'burbs, The (1989)             2.793478  2.962085
...And Justice for All (1979)  3.828571  3.689024
```

这生成了另一个包含平均评分的 DataFrame，其中电影标题作为行标签（即“索引”），性别作为列标签。我首先筛选出至少收到 250 条评分的电影（这是一个任意设定的数字）；为此，我按标题对数据进行分组，并使用`size()`获取每个标题的分组大小序列：

```
In [79]: ratings_by_title = data.groupby("title").size()

In [80]: ratings_by_title.head()
Out[80]: 
title
$1,000,000 Duck (1971)            37
'Night Mother (1986)              70
'Til There Was You (1997)         52
'burbs, The (1989)               303
...And Justice for All (1979)    199
dtype: int64

In [81]: active_titles = ratings_by_title.index[ratings_by_title >= 250]

In [82]: active_titles
Out[82]: 
Index([''burbs, The (1989)', '10 Things I Hate About You (1999)',
       '101 Dalmatians (1961)', '101 Dalmatians (1996)', '12 Angry Men (1957)',
       '13th Warrior, The (1999)', '2 Days in the Valley (1996)',
       '20,000 Leagues Under the Sea (1954)', '2001: A Space Odyssey (1968)',
       '2010 (1984)',
       ...
       'X-Men (2000)', 'Year of Living Dangerously (1982)',
       'Yellow Submarine (1968)', 'You've Got Mail (1998)',
       'Young Frankenstein (1974)', 'Young Guns (1988)',
       'Young Guns II (1990)', 'Young Sherlock Holmes (1985)',
       'Zero Effect (1998)', 'eXistenZ (1999)'],
      dtype='object', name='title', length=1216)
```

然后，可以使用这个至少收到 250 条评分的标题索引，通过`.loc`从`mean_ratings`中选择行：

```
In [83]: mean_ratings = mean_ratings.loc[active_titles]

In [84]: mean_ratings
Out[84]: 
gender                                    F         M
title                                                
'burbs, The (1989)                 2.793478  2.962085
10 Things I Hate About You (1999)  3.646552  3.311966
101 Dalmatians (1961)              3.791444  3.500000
101 Dalmatians (1996)              3.240000  2.911215
12 Angry Men (1957)                4.184397  4.328421
...                                     ...       ...
Young Guns (1988)                  3.371795  3.425620
Young Guns II (1990)               2.934783  2.904025
Young Sherlock Holmes (1985)       3.514706  3.363344
Zero Effect (1998)                 3.864407  3.723140
eXistenZ (1999)                    3.098592  3.289086
[1216 rows x 2 columns]
```

要查看女性观众中最受欢迎的电影，我们可以按`F`列降序排序：

```
In [86]: top_female_ratings = mean_ratings.sort_values("F", ascending=False)

In [87]: top_female_ratings.head()
Out[87]: 
gender                                                         F         M
title                                                                     
Close Shave, A (1995)                                   4.644444  4.473795
Wrong Trousers, The (1993)                              4.588235  4.478261
Sunset Blvd. (a.k.a. Sunset Boulevard) (1950)           4.572650  4.464589
Wallace & Gromit: The Best of Aardman Animation (1996)  4.563107  4.385075
Schindler's List (1993)                                 4.562602  4.491415
```

### 衡量评分分歧

假设你想找出在男性和女性观众之间最具争议性的电影。一种方法是在`mean_ratings`中添加一列，包含均值差异，然后按此排序：

```
In [88]: mean_ratings["diff"] = mean_ratings["M"] - mean_ratings["F"]
```

按`"diff"`排序会得到评分差异最大的电影，这样我们就能看到哪些电影更受女性欢迎：

```
In [89]: sorted_by_diff = mean_ratings.sort_values("diff")

In [90]: sorted_by_diff.head()
Out[90]: 
gender                            F         M      diff
title                                                  
Dirty Dancing (1987)       3.790378  2.959596 -0.830782
Jumpin' Jack Flash (1986)  3.254717  2.578358 -0.676359
Grease (1978)              3.975265  3.367041 -0.608224
Little Women (1994)        3.870588  3.321739 -0.548849
Steel Magnolias (1989)     3.901734  3.365957 -0.535777
```

反转行顺序并再次切片取前 10 行，我们得到男性更偏爱而女性评分不那么高的电影：

```
In [91]: sorted_by_diff[::-1].head()
Out[91]: 
gender                                         F         M      diff
title                                                               
Good, The Bad and The Ugly, The (1966)  3.494949  4.221300  0.726351
Kentucky Fried Movie, The (1977)        2.878788  3.555147  0.676359
Dumb & Dumber (1994)                    2.697987  3.336595  0.638608
Longest Day, The (1962)                 3.411765  4.031447  0.619682
Cable Guy, The (1996)                   2.250000  2.863787  0.613787
```

假设你想要的是无论性别认同如何，在观众中引发最多分歧的电影。分歧可以通过评分的方差或标准差来衡量。为此，我们首先按标题计算评分标准差，然后筛选出活跃标题：

```
In [92]: rating_std_by_title = data.groupby("title")["rating"].std()

In [93]: rating_std_by_title = rating_std_by_title.loc[active_titles]

In [94]: rating_std_by_title.head()
Out[94]: 
title
'burbs, The (1989)                   1.107760
10 Things I Hate About You (1999)    0.989815
101 Dalmatians (1961)                0.982103
101 Dalmatians (1996)                1.098717
12 Angry Men (1957)                  0.812731
Name: rating, dtype: float64
```

然后，我们按降序排序并选择前 10 行，这大致是评分最具争议性的 10 部电影：

```
In [95]: rating_std_by_title.sort_values(ascending=False)[:10]
Out[95]: 
title
Dumb & Dumber (1994)                     1.321333
Blair Witch Project, The (1999)          1.316368
Natural Born Killers (1994)              1.307198
Tank Girl (1995)                         1.277695
Rocky Horror Picture Show, The (1975)    1.260177
Eyes Wide Shut (1999)                    1.259624
Evita (1996)                             1.253631
Billy Madison (1995)                     1.249970
Fear and Loathing in Las Vegas (1998)    1.246408
Bicentennial Man (1999)                  1.245533
Name: rating, dtype: float64
```

你可能已经注意到，电影类型是以管道符（`|`）分隔的字符串给出的，因为一部电影可以属于多个类型。为了帮助我们按类型对评分数据进行分组，我们可以对 DataFrame 使用`explode`方法。让我们看看这是如何工作的。首先，我们可以使用 Series 上的`str.split`方法将类型字符串拆分为类型列表：




## 13.2 电影类型分析

现在，调用 `movies.explode("genre")` 会生成一个新的 DataFrame，其中每个电影类型列表中的每个“内部”元素都对应一行。例如，如果一部电影同时被归类为喜剧和浪漫片，那么结果中将有两行，一行只有 `"Comedy"`，另一行只有 `"Romance"`：

```
In [100]: movies_exploded = movies.explode("genre")

In [101]: movies_exploded[:10]
Out[101]: 
   movie_id                     title       genre
0         1          Toy Story (1995)   Animation
0         1          Toy Story (1995)  Children's
0         1          Toy Story (1995)      Comedy
1         2            Jumanji (1995)   Adventure
1         2            Jumanji (1995)  Children's
1         2            Jumanji (1995)     Fantasy
2         3   Grumpier Old Men (1995)      Comedy
2         3   Grumpier Old Men (1995)     Romance
3         4  Waiting to Exhale (1995)      Comedy
3         4  Waiting to Exhale (1995)       Drama
```

现在，我们可以将所有三个表合并在一起，并按类型分组：

```
In [102]: ratings_with_genre = pd.merge(pd.merge(movies_exploded, ratings), users
)

In [103]: ratings_with_genre.iloc[0]
Out[103]: 
movie_id                     1
title         Toy Story (1995)
genre                Animation
user_id                      1
rating                       5
timestamp            978824268
gender                       F
age                          1
occupation                  10
zip                      48067
Name: 0, dtype: object

In [104]: genre_ratings = (ratings_with_genre.groupby(["genre", "age"])
   .....:                  ["rating"].mean()
   .....:                  .unstack("age"))

In [105]: genre_ratings[:10]
Out[105]: 
age                1         18        25        35        45        50  \
genre                                                                     
Action       3.506385  3.447097  3.453358  3.538107  3.528543  3.611333   
Adventure    3.449975  3.408525  3.443163  3.515291  3.528963  3.628163   
Animation    3.476113  3.624014  3.701228  3.740545  3.734856  3.780020   
Children's   3.241642  3.294257  3.426873  3.518423  3.527593  3.556555   
Comedy       3.497491  3.460417  3.490385  3.561984  3.591789  3.646868   
Crime        3.710170  3.668054  3.680321  3.733736  3.750661  3.810688   
Documentary  3.730769  3.865865  3.946690  3.953747  3.966521  3.908108   
Drama        3.794735  3.721930  3.726428  3.782512  3.784356  3.878415   
Fantasy      3.317647  3.353778  3.452484  3.482301  3.532468  3.581570   
Film-Noir    4.145455  3.997368  4.058725  4.064910  4.105376  4.175401   
age                56  
genre                  
Action       3.610709  
Adventure    3.649064  
Animation    3.756233  
Children's   3.621822  
Comedy       3.650949  
Crime        3.832549  
Documentary  3.961538  
Drama        3.933465  
Fantasy      3.532700  
Film-Noir    4.125932 
```

## 13.3 美国婴儿姓名 1880–2010

美国社会保障局（SSA）提供了从 1880 年至今的婴儿姓名频率数据。Hadley Wickham 是几个流行 R 包的作者，他拥有这个数据集，用于说明 R 中的数据操作。

我们需要进行一些数据整理来加载这个数据集，但一旦完成，我们将得到一个如下所示的 DataFrame：

```
In [4]: names.head(10)
Out[4]:
        name sex  births  year
0       Mary   F    7065  1880
1       Anna   F    2604  1880
2       Emma   F    2003  1880
3  Elizabeth   F    1939  1880
4     Minnie   F    1746  1880
5   Margaret   F    1578  1880
6        Ida   F    1472  1880
7      Alice   F    1414  1880
8     Bertha   F    1320  1880
9      Sarah   F    1288  1880
```

你可能想对这个数据集做很多事情：

*   可视化随时间推移，被赋予特定名字（你自己的名字或其他名字）的婴儿比例
*   确定一个名字的相对排名
*   确定每年最受欢迎的名字，或者流行度上升或下降最多的名字
*   分析名字的趋势：元音、辅音、长度、整体多样性、拼写变化、首字母和尾字母
*   分析趋势的外部来源：圣经名字、名人、人口统计

利用本书中的工具，许多这类分析都是可以实现的，因此我将引导你完成其中一些。

截至撰写本文时，美国社会保障局提供数据文件，每年一个文件，包含每个性别/名字组合的出生总数。你可以下载这些文件的[原始存档](http://www.ssa.gov/oact/babynames/limits.xhtml)。

如果此页面在你阅读时已被移动，很可能可以通过互联网搜索再次找到。下载“National data”文件 `names.zip` 并解压后，你将得到一个包含一系列文件（如 `yob1880.txt`）的目录。我使用 Unix `head` 命令查看其中一个文件的前 10 行（在 Windows 上，你可以使用 `more` 命令或在文本编辑器中打开它）：

```
In [106]: !head -n 10 datasets/babynames/yob1880.txt
Mary,F,7065
Anna,F,2604
Emma,F,2003
Elizabeth,F,1939
Minnie,F,1746
Margaret,F,1578
Ida,F,1472
Alice,F,1414
Bertha,F,1320
Sarah,F,1288
```

由于这已经是逗号分隔的形式，可以使用 `pandas.read_csv` 将其加载到 DataFrame 中：

```
In [107]: names1880 = pd.read_csv("datasets/babynames/yob1880.txt",
   .....:                         names=["name", "sex", "births"])

In [108]: names1880
Out[108]: 
           name sex  births
0          Mary   F    7065
1          Anna   F    2604
2          Emma   F    2003
3     Elizabeth   F    1939
4        Minnie   F    1746
...         ...  ..     ...
1995     Woodie   M       5
1996     Worthy   M       5
1997     Wright   M       5
1998       York   M       5
1999  Zachariah   M       5
[2000 rows x 3 columns]
```

这些文件只包含每年至少出现五次的名字，因此为简单起见，我们可以使用按性别分组的 `births` 列的总和作为该年的出生总数：

```
In [109]: names1880.groupby("sex")["births"].sum()
Out[109]: 
sex
F     90993
M    110493
Name: births, dtype: int64
```

由于数据集按年份分割成文件，首先要做的就是将所有数据组装到一个 DataFrame 中，并进一步添加一个 `year` 字段。你可以使用 `pandas.concat` 来完成此操作。在 Jupyter 单元格中运行以下代码：

```
pieces = []
for year in range(1880, 2011):
    path = f"datasets/babynames/yob{year}.txt"
    frame = pd.read_csv(path, names=["name", "sex", "births"])

    # Add a column for the year
    frame["year"] = year
    pieces.append(frame)

### Concatenate everything into a single DataFrame
names = pd.concat(pieces, ignore_index=True)
```



这里有几个要点需要注意。首先，请记住`concat`默认按行合并 DataFrame 对象。其次，你必须传入`ignore_index=True`，因为我们不关心保留`pandas.read_csv`返回的原始行号。因此，我们现在得到了一个包含所有年份所有名字数据的单一 DataFrame：

```
In [111]: names
Out[111]: 
              name sex  births  year
0             Mary   F    7065  1880
1             Anna   F    2604  1880
2             Emma   F    2003  1880
3        Elizabeth   F    1939  1880
4           Minnie   F    1746  1880
...            ...  ..     ...   ...
1690779    Zymaire   M       5  2010
1690780     Zyonne   M       5  2010
1690781  Zyquarius   M       5  2010
1690782      Zyran   M       5  2010
1690783      Zzyzx   M       5  2010
[1690784 rows x 4 columns]
```

有了这些数据，我们就可以开始使用`groupby`或`pivot_table`在年份和性别层面进行数据聚合（参见图 13-4）：

```
In [112]: total_births = names.pivot_table("births", index="year",
   .....:                                  columns="sex", aggfunc=sum)

In [113]: total_births.tail()
Out[113]: 
sex         F        M
year                  
2006  1896468  2050234
2007  1916888  2069242
2008  1883645  2032310
2009  1827643  1973359
2010  1759010  1898382

In [114]: total_births.plot(title="Total births by sex and year")
```

![](img/baby_names_total_births.png)

### 图 13-4\. 按性别和年份划分的总出生人数

接下来，我们插入一个`prop`列，表示每个名字的婴儿占总出生人数的比例。`prop`值为`0.02`表示每 100 个婴儿中有 2 个被赋予了特定的名字。因此，我们按年份和性别对数据进行分组，然后为每个组添加新列：

```
def add_prop(group):
    group["prop"] = group["births"] / group["births"].sum()
    return group
names = names.groupby(["year", "sex"]).apply(add_prop)
```

生成的完整数据集现在包含以下列：

```
In [116]: names
Out[116]: 
              name sex  births  year      prop
0             Mary   F    7065  1880  0.077643
1             Anna   F    2604  1880  0.028618
2             Emma   F    2003  1880  0.022013
3        Elizabeth   F    1939  1880  0.021309
4           Minnie   F    1746  1880  0.019188
...            ...  ..     ...   ...       ...
1690779    Zymaire   M       5  2010  0.000003
1690780     Zyonne   M       5  2010  0.000003
1690781  Zyquarius   M       5  2010  0.000003
1690782      Zyran   M       5  2010  0.000003
1690783      Zzyzx   M       5  2010  0.000003
[1690784 rows x 5 columns]
```

在执行此类分组操作时，进行健全性检查通常很有价值，例如验证`prop`列在所有组内的总和是否为 1：

```
In [117]: names.groupby(["year", "sex"])["prop"].sum()
Out[117]: 
year  sex
1880  F      1.0
      M      1.0
1881  F      1.0
      M      1.0
1882  F      1.0
            ... 
2008  M      1.0
2009  F      1.0
      M      1.0
2010  F      1.0
      M      1.0
Name: prop, Length: 262, dtype: float64
```

现在这一步完成了，我将提取数据的一个子集以便进一步分析：每个性别/年份组合的前 1,000 个名字。这又是一个分组操作：

```
In [118]: def get_top1000(group):
   .....:     return group.sort_values("births", ascending=False)[:1000]

In [119]: grouped = names.groupby(["year", "sex"])

In [120]: top1000 = grouped.apply(get_top1000)

In [121]: top1000.head()
Out[121]: 
                 name sex  births  year      prop
year sex                                         
1880 F   0       Mary   F    7065  1880  0.077643
         1       Anna   F    2604  1880  0.028618
         2       Emma   F    2003  1880  0.022013
         3  Elizabeth   F    1939  1880  0.021309
         4     Minnie   F    1746  1880  0.019188
```

我们可以删除分组索引，因为我们的分析不需要它：

```
In [122]: top1000 = top1000.reset_index(drop=True)
```

生成的数据集现在小了很多：

```
In [123]: top1000.head()
Out[123]: 
        name sex  births  year      prop
0       Mary   F    7065  1880  0.077643
1       Anna   F    2604  1880  0.028618
2       Emma   F    2003  1880  0.022013
3  Elizabeth   F    1939  1880  0.021309
4     Minnie   F    1746  1880  0.019188
```

我们将在接下来的数据分析中使用这个前一千名的数据集。

### 分析命名趋势

有了完整数据集和前一千名数据集，我们就可以开始分析各种感兴趣的命名趋势。首先，我们可以将前一千名名字分为男孩和女孩部分：

```
In [124]: boys = top1000[top1000["sex"] == "M"]

In [125]: girls = top1000[top1000["sex"] == "F"]
```

简单的时间序列，比如每年叫 John 或 Mary 的人数，可以绘制出来，但需要一些处理才能更有用。让我们按年份和名字创建一个总出生人数的透视表：

```
In [126]: total_births = top1000.pivot_table("births", index="year",
   .....:                                    columns="name",
   .....:                                    aggfunc=sum)
```

现在，可以使用 DataFrame 的`plot`方法为少数几个名字绘制图表（图 13-5 显示了结果）：

```
In [127]: total_births.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 131 entries, 1880 to 2010
Columns: 6868 entries, Aaden to Zuri
dtypes: float64(6868)
memory usage: 6.9 MB

In [128]: subset = total_births[["John", "Harry", "Mary", "Marilyn"]]

In [129]: subset.plot(subplots=True, figsize=(12, 10),
   .....:             title="Number of births per year")
```

![](img/baby_names_some_names.png)

### 图 13-5\. 随时间变化的几个男孩和女孩名字

看到这个，你可能会得出结论：这些名字在美国人口中已经不再流行。但实际上情况比这更复杂，我们将在下一节中探讨。

#### 衡量命名多样性的增加

图表下降的一个解释是，越来越少的父母为孩子选择常见的名字。这个假设可以在数据中得到探索和证实。一个衡量标准是前 1,000 个最受欢迎名字所代表的出生比例，我按年份和性别进行汇总和绘图（图 13-6 显示了结果图）：

```
In [131]: table = top1000.pivot_table("prop", index="year",
   .....:                             columns="sex", aggfunc=sum)

In [132]: table.plot(title="Sum of table1000.prop by year and sex",
   .....:            yticks=np.linspace(0, 1.2, 13))
```

![](img/baby_names_tot_prop.png)

### 图 13-6\. 按性别划分的前一千名名字所代表的出生比例

你可以看到，确实，命名多样性似乎在增加（前一千名名字的总比例在下降）。另一个有趣的指标是，在出生人数排名前 50%的名字中，按受欢迎程度从高到低排列的不同名字的数量。这个数字计算起来更复杂。让我们只考虑 2010 年的男孩名字：

```
In [133]: df = boys[boys["year"] == 2010]

In [134]: df
Out[134]: 
           name sex  births  year      prop
260877    Jacob   M   21875  2010  0.011523
260878    Ethan   M   17866  2010  0.009411
260879  Michael   M   17133  2010  0.009025
260880   Jayden   M   17030  2010  0.008971
260881  William   M   16870  2010  0.008887
...         ...  ..     ...   ...       ...
261872   Camilo   M     194  2010  0.000102
261873   Destin   M     194  2010  0.000102
261874   Jaquan   M     194  2010  0.000102
261875   Jaydan   M     194  2010  0.000102
261876   Maxton   M     193  2010  0.000102
[1000 rows x 5 columns]
```



将`prop`按降序排序后，我们想知道需要多少个最受欢迎的名字才能达到 50%。你可以编写一个`for`循环来完成此操作，但使用 NumPy 的向量化方法在计算上更高效。对`prop`进行累积求和（`cumsum`），然后调用`searchsorted`方法，该方法返回在累积和中需要插入`0.5`以保持其有序的位置：

```
In [135]: prop_cumsum = df["prop"].sort_values(ascending=False).cumsum()

In [136]: prop_cumsum[:10]
Out[136]: 
260877    0.011523
260878    0.020934
260879    0.029959
260880    0.038930
260881    0.047817
260882    0.056579
260883    0.065155
260884    0.073414
260885    0.081528
260886    0.089621
Name: prop, dtype: float64

In [137]: prop_cumsum.searchsorted(0.5)
Out[137]: 116
```

由于数组索引从零开始，将此结果加 1 得到 117。相比之下，在 1900 年这个数字要小得多：

```
In [138]: df = boys[boys.year == 1900]

In [139]: in1900 = df.sort_values("prop", ascending=False).prop.cumsum()

In [140]: in1900.searchsorted(0.5) + 1
Out[140]: 25
```

现在，你可以将此操作应用于每个年份/性别组合，使用`groupby`对这些字段进行分组，并`apply`一个返回每组计数的函数：

```
def get_quantile_count(group, q=0.5):
    group = group.sort_values("prop", ascending=False)
    return group.prop.cumsum().searchsorted(q) + 1

diversity = top1000.groupby(["year", "sex"]).apply(get_quantile_count)
diversity = diversity.unstack()
```

生成的 DataFrame `diversity`现在有两个时间序列，分别对应每个性别，以年份为索引。可以像之前一样检查和绘制（参见图 13-7）：

```
In [143]: diversity.head()
Out[143]: 
sex    F   M
year        
1880  38  14
1881  38  14
1882  38  15
1883  39  15
1884  39  16

In [144]: diversity.plot(title="Number of popular names in top 50%")
```

![](img/baby_names_diversity_fig.png)

### 图 13-7\. 按年份绘制的多样性指标图

如你所见，女孩的名字一直比男孩的名字更多样化，并且随着时间的推移，这种多样性只增不减。至于究竟是什么驱动了这种多样性，例如替代拼写的增加，则留给读者进一步分析。

#### “末字母”革命

2007 年，婴儿名字研究员劳拉·瓦滕伯格指出，男孩名字按末字母的分布在过去 100 年里发生了显著变化。为了观察这一点，我们首先按年份、性别和末字母对完整数据集中的所有出生进行汇总：

```
def get_last_letter(x):
    return x[-1]

last_letters = names["name"].map(get_last_letter)
last_letters.name = "last_letter"

table = names.pivot_table("births", index=last_letters,
                          columns=["sex", "year"], aggfunc=sum)
```

然后我们选择三个具有代表性的年份，涵盖整个历史时期，并打印前几行：

```
In [146]: subtable = table.reindex(columns=[1910, 1960, 2010], level="year")

In [147]: subtable.head()
Out[147]: 
sex                 F                            M                    
year             1910      1960      2010     1910      1960      2010
last_letter                                                           
a            108376.0  691247.0  670605.0    977.0    5204.0   28438.0
b                 NaN     694.0     450.0    411.0    3912.0   38859.0
c                 5.0      49.0     946.0    482.0   15476.0   23125.0
d              6750.0    3729.0    2607.0  22111.0  262112.0   44398.0
e            133569.0  435013.0  313833.0  28655.0  178823.0  129012.0
```

接下来，按总出生数对表格进行归一化，以计算一个新表格，其中包含每个性别中以每个字母结尾的出生比例：

```
In [148]: subtable.sum()
Out[148]: 
sex  year
F    1910     396416.0
     1960    2022062.0
     2010    1759010.0
M    1910     194198.0
     1960    2132588.0
     2010    1898382.0
dtype: float64

In [149]: letter_prop = subtable / subtable.sum()

In [150]: letter_prop
Out[150]: 
sex                 F                             M                    
year             1910      1960      2010      1910      1960      2010
last_letter                                                            
a            0.273390  0.341853  0.381240  0.005031  0.002440  0.014980
b                 NaN  0.000343  0.000256  0.002116  0.001834  0.020470
c            0.000013  0.000024  0.000538  0.002482  0.007257  0.012181
d            0.017028  0.001844  0.001482  0.113858  0.122908  0.023387
e            0.336941  0.215133  0.178415  0.147556  0.083853  0.067959
...               ...       ...       ...       ...       ...       ...
v                 NaN  0.000060  0.000117  0.000113  0.000037  0.001434
w            0.000020  0.000031  0.001182  0.006329  0.007711  0.016148
x            0.000015  0.000037  0.000727  0.003965  0.001851  0.008614
y            0.110972  0.152569  0.116828  0.077349  0.160987  0.058168
z            0.002439  0.000659  0.000704  0.000170  0.000184  0.001831
[26 rows x 6 columns]
```

现在有了字母比例，我们可以为每个性别制作按年份细分的条形图（参见图 13-8）：

```
import matplotlib.pyplot as plt

fig, axes = plt.subplots(2, 1, figsize=(10, 8))
letter_prop["M"].plot(kind="bar", rot=0, ax=axes[0], title="Male")
letter_prop["F"].plot(kind="bar", rot=0, ax=axes[1], title="Female",
                      legend=False)
```

![](img/baby_names_last_letter.png)

### 图 13-8\. 以每个字母结尾的男孩和女孩名字的比例

如你所见，以*n*结尾的男孩名字自 1960 年代以来经历了显著增长。回到之前创建的完整表格，我再次按年份和性别进行归一化，并选择男孩名字的一个字母子集，最后进行转置，使每一列成为一个时间序列：

```
In [153]: letter_prop = table / table.sum()

In [154]: dny_ts = letter_prop.loc[["d", "n", "y"], "M"].T

In [155]: dny_ts.head()
Out[155]: 
last_letter         d         n         y
year                                     
1880         0.083055  0.153213  0.075760
1881         0.083247  0.153214  0.077451
1882         0.085340  0.149560  0.077537
1883         0.084066  0.151646  0.079144
1884         0.086120  0.149915  0.080405
```

有了这个时间序列的 DataFrame，我可以再次使用其`plot`方法绘制随时间变化的趋势图（参见图 13-9）：

```
In [158]: dny_ts.plot()
```

![](img/baby_names_letter_over_time.png)

### 图 13-9\. 出生时名字以 d/n/y 结尾的男孩比例随时间的变化

#### 变成女孩名字的男孩名字（反之亦然）

另一个有趣的趋势是观察那些在样本早期更受一种性别欢迎，但随着时间的推移逐渐成为另一种性别偏好的名字。一个例子是名字 Lesley 或 Leslie。回到`top1000` DataFrame，我计算数据集中以“Lesl”开头的名字列表：

```
In [159]: all_names = pd.Series(top1000["name"].unique())

In [160]: lesley_like = all_names[all_names.str.contains("Lesl")]

In [161]: lesley_like
Out[161]: 
632     Leslie
2294    Lesley
4262    Leslee
4728     Lesli
6103     Lesly
dtype: object
```

从那里，我们可以筛选出这些名字，并按名字分组对出生数求和，以查看相对频率：

```
In [162]: filtered = top1000[top1000["name"].isin(lesley_like)]

In [163]: filtered.groupby("name")["births"].sum()
Out[163]: 
name
Leslee      1082
Lesley     35022
Lesli        929
Leslie    370429
Lesly      10067
Name: births, dtype: int64
```

接下来，让我们按性别和年份进行汇总，并在年份内进行归一化：



```
In [164]: table = filtered.pivot_table("births", index="year",
   .....:                              columns="sex", aggfunc="sum")

In [165]: table = table.div(table.sum(axis="columns"), axis="index")

In [166]: table.tail()
Out[166]: 
sex     F   M
year         
2006  1.0 NaN
2007  1.0 NaN
2008  1.0 NaN
2009  1.0 NaN
2010  1.0 NaN
```

最后，现在可以绘制按性别随时间变化的分布图了（参见图 13-10）：

```
In [168]: table.plot(style={"M": "k-", "F": "k--"})
```

![](img/baby_names_lesley.png)

### 图 13-10\. 随时间变化的男性/女性 Lesley 类名字比例

## 13.4 USDA 食品数据库

美国农业部（USDA）提供了一个食品营养信息数据库。程序员 Ashley Williams 创建了该数据库的 JSON 格式版本。记录如下所示：

```json
{
  "id": 21441,
  "description": "KENTUCKY FRIED CHICKEN, Fried Chicken, EXTRA CRISPY,
Wing, meat and skin with breading",
  "tags": ["KFC"],
  "manufacturer": "Kentucky Fried Chicken",
  "group": "Fast Foods",
  "portions": [
    {
      "amount": 1,
      "unit": "wing, with skin",
      "grams": 68.0
    },

    ...
  ],
  "nutrients": [
    {
      "value": 20.8,
      "units": "g",
      "description": "Protein",
      "group": "Composition"
    },

    ...
  ]
}
```

每种食品都有一系列标识属性，以及营养成分和份量大小的两个列表。这种形式的数据不太适合直接分析，因此我们需要做一些工作来将数据整理成更好的形式。

你可以使用任何你选择的 JSON 库将此文件加载到 Python 中。我将使用内置的 Python `json` 模块：

```python
In [169]: import json

In [170]: db = json.load(open("datasets/usda_food/database.json"))

In [171]: len(db)
Out[171]: 6636
```

`db` 中的每个条目都是一个字典，包含单个食品的所有数据。`"nutrients"` 字段是一个字典列表，每个字典对应一种营养素：

```python
In [172]: db[0].keys()
Out[172]: dict_keys(['id', 'description', 'tags', 'manufacturer', 'group', 'porti
ons', 'nutrients'])

In [173]: db[0]["nutrients"][0]
Out[173]: 
{'value': 25.18,
 'units': 'g',
 'description': 'Protein',
 'group': 'Composition'}

In [174]: nutrients = pd.DataFrame(db[0]["nutrients"])

In [175]: nutrients.head(7)
Out[175]: 
     value units                  description        group
0    25.18     g                      Protein  Composition
1    29.20     g            Total lipid (fat)  Composition
2     3.06     g  Carbohydrate, by difference  Composition
3     3.28     g                          Ash        Other
4   376.00  kcal                       Energy       Energy
5    39.28     g                        Water  Composition
6  1573.00    kJ                       Energy       Energy
```

当将字典列表转换为 DataFrame 时，我们可以指定要提取的字段列表。我们将提取食品名称、分组、ID 和制造商：

```python
In [176]: info_keys = ["description", "group", "id", "manufacturer"]

In [177]: info = pd.DataFrame(db, columns=info_keys)

In [178]: info.head()
Out[178]: 
                          description                   group    id  \
0                     Cheese, caraway  Dairy and Egg Products  1008   
1                     Cheese, cheddar  Dairy and Egg Products  1009   
2                        Cheese, edam  Dairy and Egg Products  1018   
3                        Cheese, feta  Dairy and Egg Products  1019   
4  Cheese, mozzarella, part skim milk  Dairy and Egg Products  1028   
  manufacturer  
0               
1               
2               
3               
4               

In [179]: info.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6636 entries, 0 to 6635
Data columns (total 4 columns):
 #   Column        Non-Null Count  Dtype 
---  ------        --------------  ----- 
 0   description   6636 non-null   object
 1   group         6636 non-null   object
 2   id            6636 non-null   int64 
 3   manufacturer  5195 non-null   object
dtypes: int64(1), object(3)
memory usage: 207.5+ KB
```

从 `info.info()` 的输出中，我们可以看到 `manufacturer` 列存在缺失数据。

你可以使用 `value_counts` 查看食品分组的分布：

```python
In [180]: pd.value_counts(info["group"])[:10]
Out[180]: 
Vegetables and Vegetable Products    812
Beef Products                        618
Baked Products                       496
Breakfast Cereals                    403
Legumes and Legume Products          365
Fast Foods                           365
Lamb, Veal, and Game Products        345
Sweets                               341
Fruits and Fruit Juices              328
Pork Products                        328
Name: group, dtype: int64
```

现在，为了对所有营养数据进行分析，最简单的方法是将每种食品的营养成分汇总到一个大的表格中。为此，我们需要采取几个步骤。首先，我将把每种食品的营养成分列表转换为 DataFrame，添加一个食品 `id` 列，并将 DataFrame 追加到一个列表中。然后，可以使用 `concat` 将它们连接起来。在 Jupyter 单元格中运行以下代码：

```python
nutrients = []

for rec in db:
    fnuts = pd.DataFrame(rec["nutrients"])
    fnuts["id"] = rec["id"]
    nutrients.append(fnuts)

nutrients = pd.concat(nutrients, ignore_index=True)
```

如果一切顺利，`nutrients` 应该如下所示：

```python
In [182]: nutrients
Out[182]: 
          value units                         description        group     id
0        25.180     g                             Protein  Composition   1008
1        29.200     g                   Total lipid (fat)  Composition   1008
2         3.060     g         Carbohydrate, by difference  Composition   1008
3         3.280     g                                 Ash        Other   1008
4       376.000  kcal                              Energy       Energy   1008
...         ...   ...                                 ...          ...    ...
389350    0.000   mcg                 Vitamin B-12, added     Vitamins  43546
389351    0.000    mg                         Cholesterol        Other  43546
389352    0.072     g        Fatty acids, total saturated        Other  43546
389353    0.028     g  Fatty acids, total monounsaturated        Other  43546
389354    0.041     g  Fatty acids, total polyunsaturated        Other  43546
[389355 rows x 5 columns]
```

我注意到这个 DataFrame 中有重复项，因此删除它们会使事情变得更容易：

```python
In [183]: nutrients.duplicated().sum()  # number of duplicates
Out[183]: 14179

In [184]: nutrients = nutrients.drop_duplicates()
```

由于 `"group"` 和 `"description"` 在两个 DataFrame 对象中都存在，为了清晰起见，我们可以重命名它们：



```
In [185]: col_mapping = {"description" : "food",
   .....:                "group"       : "fgroup"}

In [186]: info = info.rename(columns=col_mapping, copy=False)

In [187]: info.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6636 entries, 0 to 6635
Data columns (total 4 columns):
 #   Column        Non-Null Count  Dtype 
---  ------        --------------  ----- 
 0   food          6636 non-null   object
 1   fgroup        6636 non-null   object
 2   id            6636 non-null   int64 
 3   manufacturer  5195 non-null   object
dtypes: int64(1), object(3)
memory usage: 207.5+ KB

In [188]: col_mapping = {"description" : "nutrient",
   .....:                "group" : "nutgroup"}

In [189]: nutrients = nutrients.rename(columns=col_mapping, copy=False)

In [190]: nutrients
Out[190]: 
          value units                            nutrient     nutgroup     id
0        25.180     g                             Protein  Composition   1008
1        29.200     g                   Total lipid (fat)  Composition   1008
2         3.060     g         Carbohydrate, by difference  Composition   1008
3         3.280     g                                 Ash        Other   1008
4       376.000  kcal                              Energy       Energy   1008
...         ...   ...                                 ...          ...    ...
389350    0.000   mcg                 Vitamin B-12, added     Vitamins  43546
389351    0.000    mg                         Cholesterol        Other  43546
389352    0.072     g        Fatty acids, total saturated        Other  43546
389353    0.028     g  Fatty acids, total monounsaturated        Other  43546
389354    0.041     g  Fatty acids, total polyunsaturated        Other  43546
[375176 rows x 5 columns]
```

完成所有这些操作后，我们就可以将 `info` 与 `nutrients` 进行合并了：

```
In [191]: ndata = pd.merge(nutrients, info, on="id")

In [192]: ndata.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 375176 entries, 0 to 375175
Data columns (total 8 columns):
 #   Column        Non-Null Count   Dtype  
---  ------        --------------   -----  
 0   value         375176 non-null  float64
 1   units         375176 non-null  object 
 2   nutrient      375176 non-null  object 
 3   nutgroup      375176 non-null  object 
 4   id            375176 non-null  int64  
 5   food          375176 non-null  object 
 6   fgroup        375176 non-null  object 
 7   manufacturer  293054 non-null  object 
dtypes: float64(1), int64(1), object(6)
memory usage: 25.8+ MB

In [193]: ndata.iloc[30000]
Out[193]: 
value                                             0.04
units                                                g
nutrient                                       Glycine
nutgroup                                   Amino Acids
id                                                6158
food            Soup, tomato bisque, canned, condensed
fgroup                      Soups, Sauces, and Gravies
manufacturer                                          
Name: 30000, dtype: object
```

我们现在可以按食物组和营养素类型绘制中位数值的图表（参见图 13-11）：

```
In [195]: result = ndata.groupby(["nutrient", "fgroup"])["value"].quantile(0.5)

In [196]: result["Zinc, Zn"].sort_values().plot(kind="barh")
```

![](img/fig_wrangle_zinc.png)

### 图 13-11\. 按食物组划分的锌中位数值

使用 `idxmax` 或 `argmax` Series 方法，你可以找出每种营养素含量最高的食物。在 Jupyter 单元格中运行以下代码：

```
by_nutrient = ndata.groupby(["nutgroup", "nutrient"])

def get_maximum(x):
    return x.loc[x.value.idxmax()]

max_foods = by_nutrient.apply(get_maximum)[["value", "food"]]

### 将食物名称缩短一些
max_foods["food"] = max_foods["food"].str[:50]
```

生成的 DataFrame 有点大，无法在书中完整显示；这里仅展示 `"Amino Acids"` 营养素组：

```
In [198]: max_foods.loc["Amino Acids"]["food"]
Out[198]: 
nutrient
Alanine                            Gelatins, dry powder, unsweetened
Arginine                                Seeds, sesame flour, low-fat
Aspartic acid                                    Soy protein isolate
Cystine                 Seeds, cottonseed flour, low fat (glandless)
Glutamic acid                                    Soy protein isolate
Glycine                            Gelatins, dry powder, unsweetened
Histidine                 Whale, beluga, meat, dried (Alaska Native)
Hydroxyproline    KENTUCKY FRIED CHICKEN, Fried Chicken, ORIGINAL RE
Isoleucine        Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Leucine           Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Lysine            Seal, bearded (Oogruk), meat, dried (Alaska Native
Methionine                     Fish, cod, Atlantic, dried and salted
Phenylalanine     Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Proline                            Gelatins, dry powder, unsweetened
Serine            Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Threonine         Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Tryptophan          Sea lion, Steller, meat with fat (Alaska Native)
Tyrosine          Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Valine            Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Name: food, dtype: object
```

## 13.5 2012 年美国联邦选举委员会数据库

美国联邦选举委员会（FEC）发布有关政治竞选捐款的数据。这包括捐款人姓名、职业和雇主、地址以及捐款金额。2012 年美国总统选举的捐款数据以单个 150MB 的 CSV 文件 `P00000001-ALL.csv` 形式提供（参见本书的数据仓库），可以使用 `pandas.read_csv` 加载：

```
In [199]: fec = pd.read_csv("datasets/fec/P00000001-ALL.csv", low_memory=False)

In [200]: fec.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1001731 entries, 0 to 1001730
Data columns (total 16 columns):
 #   Column             Non-Null Count    Dtype  
---  ------             --------------    -----  
 0   cmte_id            1001731 non-null  object 
 1   cand_id            1001731 non-null  object 
 2   cand_nm            1001731 non-null  object 
 3   contbr_nm          1001731 non-null  object 
 4   contbr_city        1001712 non-null  object 
 5   contbr_st          1001727 non-null  object 
 6   contbr_zip         1001620 non-null  object 
 7   contbr_employer    988002 non-null   object 
 8   contbr_occupation  993301 non-null   object 
 9   contb_receipt_amt  1001731 non-null  float64
 10  contb_receipt_dt   1001731 non-null  object 
 11  receipt_desc       14166 non-null    object 
 12  memo_cd            92482 non-null    object 
 13  memo_text          97770 non-null    object 
 14  form_tp            1001731 non-null  object 
 15  file_num           1001731 non-null  int64  
dtypes: float64(1), int64(1), object(14)
memory usage: 122.3+ MB
```

##### 注意

有几个人要求我将数据集从 2012 年选举更新到 2016 年或 2020 年选举。不幸的是，FEC 提供的较新数据集变得更大、更复杂，我决定在这里使用它们会分散我想说明的分析技术的注意力。

DataFrame 中的一条示例记录如下所示：



```
In [201]: fec.iloc[123456]
Out[201]: 
cmte_id                             C00431445
cand_id                             P80003338
cand_nm                         Obama, Barack
contbr_nm                         ELLMAN, IRA
contbr_city                             TEMPE
contbr_st                                  AZ
contbr_zip                          852816719
contbr_employer      ARIZONA STATE UNIVERSITY
contbr_occupation                   PROFESSOR
contb_receipt_amt                        50.0
contb_receipt_dt                    01-DEC-11
receipt_desc                              NaN
memo_cd                                   NaN
memo_text                                 NaN
form_tp                                 SA17A
file_num                               772372
Name: 123456, dtype: object
```

你可能会想到一些方法来开始切分和分析这些数据，以提取关于捐赠者和竞选捐款模式的有用统计信息。我将展示一些不同的分析，它们应用了本书中的技术。

你可以看到数据中没有政党归属信息，因此添加这一信息会很有用。你可以使用 `unique` 获取所有唯一政治候选人的列表：

```
In [202]: unique_cands = fec["cand_nm"].unique()

In [203]: unique_cands
Out[203]: 
array(['Bachmann, Michelle', 'Romney, Mitt', 'Obama, Barack',
       "Roemer, Charles E. 'Buddy' III", 'Pawlenty, Timothy',
       'Johnson, Gary Earl', 'Paul, Ron', 'Santorum, Rick',
       'Cain, Herman', 'Gingrich, Newt', 'McCotter, Thaddeus G',
       'Huntsman, Jon', 'Perry, Rick'], dtype=object)

In [204]: unique_cands[2]
Out[204]: 'Obama, Barack'
```

一种表示政党归属的方法是使用字典：^(1)

```
parties = {"Bachmann, Michelle": "Republican",
           "Cain, Herman": "Republican",
           "Gingrich, Newt": "Republican",
           "Huntsman, Jon": "Republican",
           "Johnson, Gary Earl": "Republican",
           "McCotter, Thaddeus G": "Republican",
           "Obama, Barack": "Democrat",
           "Paul, Ron": "Republican",
           "Pawlenty, Timothy": "Republican",
           "Perry, Rick": "Republican",
           "Roemer, Charles E. 'Buddy' III": "Republican",
           "Romney, Mitt": "Republican",
           "Santorum, Rick": "Republican"}
```

现在，使用这个映射和 Series 对象的 `map` 方法，你可以根据候选人姓名计算出一个政党数组：

```
In [206]: fec["cand_nm"][123456:123461]
Out[206]: 
123456    Obama, Barack
123457    Obama, Barack
123458    Obama, Barack
123459    Obama, Barack
123460    Obama, Barack
Name: cand_nm, dtype: object

In [207]: fec["cand_nm"][123456:123461].map(parties)
Out[207]: 
123456    Democrat
123457    Democrat
123458    Democrat
123459    Democrat
123460    Democrat
Name: cand_nm, dtype: object

### 将其添加为一列
In [208]: fec["party"] = fec["cand_nm"].map(parties)

In [209]: fec["party"].value_counts()
Out[209]: 
Democrat      593746
Republican    407985
Name: party, dtype: int64
```

有几个数据准备要点。首先，这些数据包括捐款和退款（负的捐款金额）：

```
In [210]: (fec["contb_receipt_amt"] > 0).value_counts()
Out[210]: 
True     991475
False     10256
Name: contb_receipt_amt, dtype: int64
```

为了简化分析，我将数据集限制为正向捐款：

```
In [211]: fec = fec[fec["contb_receipt_amt"] > 0]
```

由于巴拉克·奥巴马和米特·罗姆尼是主要的两位候选人，我还将准备一个仅包含对他们竞选活动捐款的子集：

```
In [212]: fec_mrbo = fec[fec["cand_nm"].isin(["Obama, Barack", "Romney, Mitt"])]
```

### 按职业和雇主划分的捐款统计

按职业划分的捐款是另一个经常研究的统计数据。例如，律师倾向于向民主党捐赠更多资金，而企业高管则倾向于向共和党捐赠更多。你没有理由相信我；你可以自己在数据中查看。首先，可以使用 `value_counts` 计算按职业划分的捐款总数：

```
In [213]: fec["contbr_occupation"].value_counts()[:10]
Out[213]: 
RETIRED                                   233990
INFORMATION REQUESTED                      35107
ATTORNEY                                   34286
HOMEMAKER                                  29931
PHYSICIAN                                  23432
INFORMATION REQUESTED PER BEST EFFORTS     21138
ENGINEER                                   14334
TEACHER                                    13990
CONSULTANT                                 13273
PROFESSOR                                  12555
Name: contbr_occupation, dtype: int64
```

你会注意到，查看这些职业时，许多指的是相同的基本工作类型，或者同一事物有多种变体。以下代码片段展示了一种通过将一个职业映射到另一个职业来清理其中一些数据的技术；注意使用 `dict.get` 的“技巧”，它允许没有映射的职业“直接通过”：

```
occ_mapping = {
   "INFORMATION REQUESTED PER BEST EFFORTS" : "NOT PROVIDED",
   "INFORMATION REQUESTED" : "NOT PROVIDED",
   "INFORMATION REQUESTED (BEST EFFORTS)" : "NOT PROVIDED",
   "C.E.O.": "CEO"
}

def get_occ(x):
    # 如果没有提供映射，则返回 x
    return occ_mapping.get(x, x)

fec["contbr_occupation"] = fec["contbr_occupation"].map(get_occ)
```

我也会对雇主做同样的事情：

```
emp_mapping = {
   "INFORMATION REQUESTED PER BEST EFFORTS" : "NOT PROVIDED",
   "INFORMATION REQUESTED" : "NOT PROVIDED",
   "SELF" : "SELF-EMPLOYED",
   "SELF EMPLOYED" : "SELF-EMPLOYED",
}

def get_emp(x):
    # 如果没有提供映射，则返回 x
    return emp_mapping.get(x, x)

fec["contbr_employer"] = fec["contbr_employer"].map(f)
```

现在，你可以使用 `pivot_table` 按政党和职业汇总数据，然后筛选出总捐款额至少为 200 万美元的子集：

```
In [216]: by_occupation = fec.pivot_table("contb_receipt_amt",
   .....:                                 index="contbr_occupation",
   .....:                                 columns="party", aggfunc="sum")

In [217]: over_2mm = by_occupation[by_occupation.sum(axis="columns") > 2000000]

In [218]: over_2mm
Out[218]: 
party                 Democrat   Republican
contbr_occupation                          
ATTORNEY           11141982.97   7477194.43
CEO                 2074974.79   4211040.52
CONSULTANT          2459912.71   2544725.45
ENGINEER             951525.55   1818373.70
EXECUTIVE           1355161.05   4138850.09
HOMEMAKER           4248875.80  13634275.78
INVESTOR             884133.00   2431768.92
LAWYER              3160478.87    391224.32
MANAGER              762883.22   1444532.37
NOT PROVIDED        4866973.96  20565473.01
OWNER               1001567.36   2408286.92
PHYSICIAN           3735124.94   3594320.24
PRESIDENT           1878509.95   4720923.76
PROFESSOR           2165071.08    296702.73
REAL ESTATE          528902.09   1625902.25
RETIRED            25305116.38  23561244.49
SELF-EMPLOYED        672393.40   1640252.54
```

以图形方式（条形图，`"barh"` 表示水平条形图；参见 图 13-12）查看这些数据可能更容易：

```
In [220]: over_2mm.plot(kind="barh")
```

![](img/groupby_fec_occ_party.png)

### 图 13-12. 按政党划分的顶级职业总捐款额

你可能对向奥巴马和罗姆尼捐款的顶级捐赠者职业或顶级公司感兴趣。为此，你可以按候选人姓名分组，并使用本章前面 `top` 方法的一个变体：

```
def get_top_amounts(group, key, n=5):
    totals = group.groupby(key)["contb_receipt_amt"].sum()
    return totals.nlargest(n)
```

然后按职业和雇主进行汇总：



### 捐款金额分桶

分析这类数据的一个有用方法是使用 `cut` 函数，根据捐款金额大小将捐款者的金额离散化为不同的桶：

```python
In [225]: bins = np.array([0, 1, 10, 100, 1000, 10000,
   .....:                  100_000, 1_000_000, 10_000_000])

In [226]: labels = pd.cut(fec_mrbo["contb_receipt_amt"], bins)

In [227]: labels
Out[227]: 
411         (10, 100]
412       (100, 1000]
413       (100, 1000]
414         (10, 100]
415         (10, 100]
             ...     
701381      (10, 100]
701382    (100, 1000]
701383        (1, 10]
701384      (10, 100]
701385    (100, 1000]
Name: contb_receipt_amt, Length: 694282, dtype: category
Categories (8, interval[int64, right]): [(0, 1] < (1, 10] < (10, 100] < (100, 100
0] <
                                         (1000, 10000] < (10000, 100000] < (10000
0, 1000000] <
                                         (1000000, 10000000]]
```

然后，我们可以按候选人姓名和分桶标签对数据进行分组，以获得按捐款规模划分的直方图：

```python
In [228]: grouped = fec_mrbo.groupby(["cand_nm", labels])

In [229]: grouped.size().unstack(level=0)
Out[229]: 
cand_nm              Obama, Barack  Romney, Mitt
contb_receipt_amt                               
(0, 1]                         493            77
(1, 10]                      40070          3681
(10, 100]                   372280         31853
(100, 1000]                 153991         43357
(1000, 10000]                22284         26186
(10000, 100000]                  2             1
(100000, 1000000]                3             0
(1000000, 10000000]              4             0
```

这些数据显示，奥巴马收到的小额捐款数量明显多于罗姆尼。你也可以对捐款金额求和，并在每个桶内进行归一化，以可视化每位候选人获得的各规模捐款占总捐款的百分比（图 13-13 展示了生成的图表）：

```python
In [231]: bucket_sums = grouped["contb_receipt_amt"].sum().unstack(level=0)

In [232]: normed_sums = bucket_sums.div(bucket_sums.sum(axis="columns"),
   .....:                               axis="index")

In [233]: normed_sums
Out[233]: 
cand_nm              Obama, Barack  Romney, Mitt
contb_receipt_amt                               
(0, 1]                    0.805182      0.194818
(1, 10]                   0.918767      0.081233
(10, 100]                 0.910769      0.089231
(100, 1000]               0.710176      0.289824
(1000, 10000]             0.447326      0.552674
(10000, 100000]           0.823120      0.176880
(100000, 1000000]         1.000000      0.000000
(1000000, 10000000]       1.000000      0.000000

In [234]: normed_sums[:-2].plot(kind="barh")
```

![](img/fig_groupby_fec_bucket.png)

### 图 13-13. 候选人获得的各规模捐款占总捐款的百分比

我排除了最大的两个桶，因为这些不是个人捐款。

这项分析可以通过多种方式进行细化和改进。例如，你可以按捐款者姓名和邮政编码汇总捐款，以调整那些多次小额捐款与一次或多次大额捐款的捐款者。我鼓励你自己探索这个数据集。

### 按州统计的捐款情况

我们可以首先按候选人和州对数据进行聚合：

```python
In [235]: grouped = fec_mrbo.groupby(["cand_nm", "contbr_st"])

In [236]: totals = grouped["contb_receipt_amt"].sum().unstack(level=0).fillna(0)

In [237]: totals = totals[totals.sum(axis="columns") > 100000]

In [238]: totals.head(10)
Out[238]: 
cand_nm    Obama, Barack  Romney, Mitt
contbr_st                             
AK             281840.15      86204.24
AL             543123.48     527303.51
AR             359247.28     105556.00
AZ            1506476.98    1888436.23
CA           23824984.24   11237636.60
CO            2132429.49    1506714.12
CT            2068291.26    3499475.45
DC            4373538.80    1025137.50
DE             336669.14      82712.00
FL            7318178.58    8338458.81
```

如果你将每一行除以总捐款金额，就可以得到每位候选人获得的各州捐款占其总捐款的相对百分比：

```python
In [239]: percent = totals.div(totals.sum(axis="columns"), axis="index")

In [240]: percent.head(10)
Out[240]: 
cand_nm    Obama, Barack  Romney, Mitt
contbr_st                             
AK              0.765778      0.234222
AL              0.507390      0.492610
AR              0.772902      0.227098
AZ              0.443745      0.556255
CA              0.679498      0.320502
CO              0.585970      0.414030
CT              0.371476      0.628524
DC              0.810113      0.189887
DE              0.802776      0.197224
FL              0.467417      0.532583
```

## 13.6 结语

我们已经到达本书的结尾。我在附录中包含了一些你可能觉得有用的额外内容。

自本书第一版出版以来的 10 年里，Python 已经成为一种流行且广泛使用的数据分析语言。你在这里培养的编程技能将在未来很长一段时间内保持相关性。我希望我们探索过的编程工具和库能对你有所帮助。




^(1) 这里做了一个简化的假设，即加里·约翰逊是共和党人，尽管他后来成为了自由党的候选人。

# 附录 A. 高级 NumPy

在本附录中，我将更深入地探讨用于数组计算的 NumPy 库。这将包括关于 `ndarray` 类型的更多内部细节，以及更高级的数组操作和算法。

本附录包含一些杂项主题，不一定需要按顺序阅读。在各章节中，我将为许多示例生成随机数据，这些示例将使用 `numpy.random` 模块中的默认随机数生成器：

```
In [11]: rng = np.random.default_rng(seed=12345)
```

## A.1 ndarray 对象内部机制

NumPy 的 `ndarray` 提供了一种将一块同类型数据（连续的或步进的）解释为多维数组对象的方式。数据类型，或 `dtype`，决定了数据被解释为浮点数、整数、布尔值还是我们之前看过的任何其他类型。

`ndarray` 灵活性的一部分在于，每个数组对象都是对一块数据的*步进*视图。你可能会想，例如，数组视图 `arr[::2, ::-1]` 是如何做到不复制任何数据的。原因是 `ndarray` 不仅仅是一块内存和一个数据类型；它还包含*步进*信息，使数组能够以不同的步长在内存中移动。更准确地说，`ndarray` 内部由以下部分组成：

*   一个*指向数据的指针*——即 RAM 或内存映射文件中的一块数据

*   描述数组中固定大小值单元格的*数据类型*或 `dtype`

*   一个表示数组*形状*的元组

*   一个*步进*元组——整数，表示沿某个维度前进一个元素需要“步进”的字节数

有关 `ndarray` 内部结构的简单示意图，请参见图 A-1。

![](img/pda3_a001.png)

### 图 A-1. NumPy `ndarray` 对象

例如，一个 10 × 5 的数组的形状为 `(10, 5)`：

```
In [12]: np.ones((10, 5)).shape
Out[12]: (10, 5)
```

一个典型的（C 顺序）3 × 4 × 5 的 `float64`（8 字节）值数组的步进为 `(160, 40, 8)`（了解步进很有用，因为通常来说，某个轴上的步进越大，沿该轴执行计算的成本就越高）：

```
In [13]: np.ones((3, 4, 5), dtype=np.float64).strides
Out[13]: (160, 40, 8)
```

虽然典型的 NumPy 用户很少会关心数组步进，但它们对于构建“零拷贝”数组视图是必需的。步进甚至可以是负数，这使得数组可以在内存中“向后”移动（例如，在 `obj[::-1]` 或 `obj[:, ::-1]` 这样的切片中就会出现这种情况）。

#### NumPy 数据类型层次结构

你可能偶尔会遇到需要检查数组包含整数、浮点数、字符串还是 Python 对象的代码。因为有多种浮点数类型（`float16` 到 `float128`），检查数据类型是否在类型列表中会非常冗长。幸运的是，数据类型有超类，例如 `np.integer` 和 `np.floating`，可以与 `np.issubdtype` 函数一起使用：

```
In [14]: ints = np.ones(10, dtype=np.uint16)

In [15]: floats = np.ones(10, dtype=np.float32)

In [16]: np.issubdtype(ints.dtype, np.integer)
Out[16]: True

In [17]: np.issubdtype(floats.dtype, np.floating)
Out[17]: True
```

你可以通过调用类型的 `mro` 方法来查看特定数据类型的所有父类：

```
In [18]: np.float64.mro()
Out[18]: 
[numpy.float64,
 numpy.floating,
 numpy.inexact,
 numpy.number,
 numpy.generic,
 float,
 object]
```

因此，我们还有：

```
In [19]: np.issubdtype(ints.dtype, np.number)
Out[19]: True
```

大多数 NumPy 用户永远不需要知道这一点，但它偶尔很有用。有关数据类型层次结构和父类-子类关系的图表，请参见图 A-2。^(1)

![](img/pda3_a002.png)

### 图 A-2. NumPy 数据类型类层次结构

## A.2 高级数组操作

除了花式索引、切片和布尔子集之外，还有许多处理数组的方法。虽然数据分析应用的大部分繁重工作都是由 pandas 中的高级函数处理的，但你可能在某些时候需要编写一个在现有库中找不到的数据算法。

### 重塑数组

在许多情况下，你可以将数组从一种形状转换为另一种形状，而无需复制任何数据。为此，请将表示新形状的元组传递给 `reshape` 数组实例方法。例如，假设我们有一个一维值数组，希望将其重新排列成一个矩阵（如图 A-3 所示）：

```
In [20]: arr = np.arange(8)

In [21]: arr
Out[21]: array([0, 1, 2, 3, 4, 5, 6, 7])

In [22]: arr.reshape((4, 2))
Out[22]: 
array([[0, 1],
       [2, 3],
       [4, 5],
       [6, 7]])
```

![](img/pda3_a003.png)

#### 图 A-3. 按 C（行优先）或 FORTRAN（列优先）顺序重塑

多维数组也可以重塑：

```
In [23]: arr.reshape((4, 2)).reshape((2, 4))
Out[23]: 
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

传递的形状维度之一可以是 –1，在这种情况下，该维度的值将从数据中推断出来：

```
In [24]: arr = np.arange(15)

In [25]: arr.reshape((5, -1))
Out[25]: 
array([[ 0,  1,  2],
       [ 3,  4,  5],
       [ 6,  7,  8],
       [ 9, 10, 11],
       [12, 13, 14]])
```

由于数组的 `shape` 属性是一个元组，它也可以传递给 `reshape`：

```
In [26]: other_arr = np.ones((3, 5))

In [27]: other_arr.shape
Out[27]: (3, 5)

In [28]: arr.reshape(other_arr.shape)
Out[28]: 
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])
```

`reshape` 的反向操作，即从一维到更高维度，通常称为*展平*或*拉平*：

```
In [29]: arr = np.arange(15).reshape((5, 3))

In [30]: arr
Out[30]: 
array([[ 0,  1,  2],
       [ 3,  4,  5],
       [ 6,  7,  8],
       [ 9, 10, 11],
       [12, 13, 14]])

In [31]: arr.ravel()
Out[31]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14])
```

如果结果中的值在原始数组中是连续的，`ravel` 不会产生底层值的副本。

`flatten` 方法的行为类似于 `ravel`，只是它总是返回数据的副本：

```
In [32]: arr.flatten()
Out[32]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14])
```

数据可以按不同的顺序重塑或拉平。对于 NumPy 新手来说，这是一个稍微有些微妙的话题，因此是下一个子主题。

#### C 顺序与 FORTRAN 顺序

NumPy 能够适应内存中数据的许多不同布局。默认情况下，NumPy 数组是按*行优先*顺序创建的。从空间上讲，这意味着如果你有一个二维数据数组，数组中每一行的元素都存储在相邻的内存位置。行优先顺序的替代方案是*列优先*顺序，这意味着数据每一列中的值都存储在相邻的内存位置。

由于历史原因，行优先和列优先顺序也分别称为 C 顺序和 FORTRAN 顺序。在 FORTRAN 77 语言中，矩阵都是列优先的。

像 `reshape` 和 `ravel` 这样的函数接受一个 `order` 参数，指示使用数组中数据的顺序。在大多数情况下，这通常设置为 `'C'` 或 `'F'`（还有不太常用的选项 `'A'` 和 `'K'`；请参阅 NumPy 文档，并参考图 A-3 了解这些选项的说明）：




```
In [33]: arr = np.arange(12).reshape((3, 4))

In [34]: arr
Out[34]: 
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

In [35]: arr.ravel()
Out[35]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

In [36]: arr.ravel('F')
Out[36]: array([ 0,  4,  8,  1,  5,  9,  2,  6, 10,  3,  7, 11])
```

重塑超过两个维度的数组可能会有点令人费解（参见图 A-3）。C 和 FORTRAN 顺序的关键区别在于遍历维度的方式：

**C/行优先顺序**

*首先*遍历较高维度（例如，在沿轴 0 前进之前先遍历轴 1）。

**FORTRAN/列优先顺序**

*最后*遍历较高维度（例如，在沿轴 1 前进之前先遍历轴 0）。

### 连接和拆分数组

`numpy.concatenate` 接受一个数组序列（元组、列表等），并沿输入轴按顺序连接它们：

```
In [37]: arr1 = np.array([[1, 2, 3], [4, 5, 6]])

In [38]: arr2 = np.array([[7, 8, 9], [10, 11, 12]])

In [39]: np.concatenate([arr1, arr2], axis=0)
Out[39]: 
array([[ 1,  2,  3],
       [ 4,  5,  6],
       [ 7,  8,  9],
       [10, 11, 12]])

In [40]: np.concatenate([arr1, arr2], axis=1)
Out[40]: 
array([[ 1,  2,  3,  7,  8,  9],
       [ 4,  5,  6, 10, 11, 12]])
```

对于常见的连接类型，有一些便捷函数，如 `vstack` 和 `hstack`。上述操作可以表示为：

```
In [41]: np.vstack((arr1, arr2))
Out[41]: 
array([[ 1,  2,  3],
       [ 4,  5,  6],
       [ 7,  8,  9],
       [10, 11, 12]])

In [42]: np.hstack((arr1, arr2))
Out[42]: 
array([[ 1,  2,  3,  7,  8,  9],
       [ 4,  5,  6, 10, 11, 12]])
```

另一方面，`split` 沿一个轴将数组切分成多个数组：

```
In [43]: arr = rng.standard_normal((5, 2))

In [44]: arr
Out[44]: 
array([[-1.4238,  1.2637],
       [-0.8707, -0.2592],
       [-0.0753, -0.7409],
       [-1.3678,  0.6489],
       [ 0.3611, -1.9529]])

In [45]: first, second, third = np.split(arr, [1, 3])

In [46]: first
Out[46]: array([[-1.4238,  1.2637]])

In [47]: second
Out[47]: 
array([[-0.8707, -0.2592],
       [-0.0753, -0.7409]])

In [48]: third
Out[48]: 
array([[-1.3678,  0.6489],
       [ 0.3611, -1.9529]])
```

传递给 `np.split` 的值 `[1, 3]` 表示将数组切分成块的索引位置。

有关所有相关连接和拆分函数的列表，请参见表 A-1，其中一些函数仅作为非常通用的 `concatenate` 的便捷方式提供。

表 A-1. 数组连接函数

| 函数 | 描述 |
| --- | --- |
| `concatenate` | 最通用的函数，沿一个轴连接数组集合 |
| `vstack, row_stack` | 按行堆叠数组（沿轴 0） |
| `hstack` | 按列堆叠数组（沿轴 1） |
| `column_stack` | 类似于 `hstack`，但首先将一维数组转换为二维列向量 |
| `dstack` | 按“深度”堆叠数组（沿轴 2） |
| `split` | 沿特定轴在传递的位置拆分数组 |
| `hsplit`/`vsplit` | 分别用于在轴 0 和轴 1 上拆分的便捷函数 |

#### 堆叠辅助工具：r_ 和 c_

在 NumPy 命名空间中有两个特殊对象 `r_` 和 `c_`，它们使堆叠数组更加简洁：

```
In [49]: arr = np.arange(6)

In [50]: arr1 = arr.reshape((3, 2))

In [51]: arr2 = rng.standard_normal((3, 2))

In [52]: np.r_[arr1, arr2]
Out[52]: 
array([[ 0\.    ,  1\.    ],
       [ 2\.    ,  3\.    ],
       [ 4\.    ,  5\.    ],
       [ 2.3474,  0.9685],
       [-0.7594,  0.9022],
       [-0.467 , -0.0607]])

In [53]: np.c_[np.r_[arr1, arr2], arr]
Out[53]: 
array([[ 0\.    ,  1\.    ,  0\.    ],
       [ 2\.    ,  3\.    ,  1\.    ],
       [ 4\.    ,  5\.    ,  2\.    ],
       [ 2.3474,  0.9685,  3\.    ],
       [-0.7594,  0.9022,  4\.    ],
       [-0.467 , -0.0607,  5\.    ]])
```

这些还可以将切片转换为数组：

```
In [54]: np.c_[1:6, -10:-5]
Out[54]: 
array([[  1, -10],
       [  2,  -9],
       [  3,  -8],
       [  4,  -7],
       [  5,  -6]])
```

有关 `c_` 和 `r_` 的更多功能，请参阅其文档字符串。

### 重复元素：tile 和 repeat

用于重复或复制数组以产生更大数组的两个有用工具是 `repeat` 和 `tile` 函数。`repeat` 将数组中的每个元素复制若干次，产生一个更大的数组：

```
In [55]: arr = np.arange(3)

In [56]: arr
Out[56]: array([0, 1, 2])

In [57]: arr.repeat(3)
Out[57]: array([0, 0, 0, 1, 1, 1, 2, 2, 2])
```

**注意**

与 MATLAB 等其他数组编程框架相比，在 NumPy 中复制或重复数组的需求可能不那么常见。原因之一是*广播*通常能更好地满足这一需求，这是下一节的主题。

默认情况下，如果你传递一个整数，每个元素将被重复该次数。如果你传递一个整数数组，每个元素可以被重复不同的次数：

```
In [58]: arr.repeat([2, 3, 4])
Out[58]: array([0, 0, 1, 1, 1, 2, 2, 2, 2])
```

多维数组可以沿特定轴重复其元素：

```
In [59]: arr = rng.standard_normal((2, 2))

In [60]: arr
Out[60]: 
array([[ 0.7888, -1.2567],
       [ 0.5759,  1.399 ]])

In [61]: arr.repeat(2, axis=0)
Out[61]: 
array([[ 0.7888, -1.2567],
       [ 0.7888, -1.2567],
       [ 0.5759,  1.399 ],
       [ 0.5759,  1.399 ]])
```

请注意，如果未传递轴，数组将首先被展平，这可能不是你想要的。类似地，在重复多维数组时，你可以传递一个整数数组，以将给定切片重复不同的次数：

```
In [62]: arr.repeat([2, 3], axis=0)
Out[62]: 
array([[ 0.7888, -1.2567],
       [ 0.7888, -1.2567],
       [ 0.5759,  1.399 ],
       [ 0.5759,  1.399 ],
       [ 0.5759,  1.399 ]])

In [63]: arr.repeat([2, 3], axis=1)
Out[63]: 
array([[ 0.7888,  0.7888, -1.2567, -1.2567, -1.2567],
       [ 0.5759,  0.5759,  1.399 ,  1.399 ,  1.399 ]])
```

另一方面，`tile` 是沿一个轴堆叠数组副本的快捷方式。直观上，你可以将其视为类似于“铺瓷砖”：

```
In [64]: arr
Out[64]: 
array([[ 0.7888, -1.2567],
       [ 0.5759,  1.399 ]])

In [65]: np.tile(arr, 2)
Out[65]: 
array([[ 0.7888, -1.2567,  0.7888, -1.2567],
       [ 0.5759,  1.399 ,  0.5759,  1.399 ]])
```

第二个参数是瓷砖的数量；对于标量，平铺是逐行进行的，而不是逐列进行的。`tile` 的第二个参数可以是一个元组，指示“平铺”的布局：

```
In [66]: arr
Out[66]: 
array([[ 0.7888, -1.2567],
       [ 0.5759,  1.399 ]])

In [67]: np.tile(arr, (2, 1))
Out[67]: 
array([[ 0.7888, -1.2567],
       [ 0.5759,  1.399 ],
       [ 0.7888, -1.2567],
       [ 0.5759,  1.399 ]])

In [68]: np.tile(arr, (3, 2))
Out[68]: 
array([[ 0.7888, -1.2567,  0.7888, -1.2567],
       [ 0.5759,  1.399 ,  0.5759,  1.399 ],
       [ 0.7888, -1.2567,  0.7888, -1.2567],
       [ 0.5759,  1.399 ,  0.5759,  1.399 ],
       [ 0.7888, -1.2567,  0.7888, -1.2567],
       [ 0.5759,  1.399 ,  0.5759,  1.399 ]])
```

### 花式索引等效方法：take 和 put

正如你可能从第 4 章中回忆起的，获取和设置数组子集的一种方式是使用整数数组进行*花式*索引：

```
In [69]: arr = np.arange(10) * 100

In [70]: inds = [7, 1, 2, 6]

In [71]: arr[inds]
Out[71]: array([700, 100, 200, 600])
```

在仅对单个轴进行选择的特殊情况下，有替代的 ndarray 方法很有用：

```
In [72]: arr.take(inds)
Out[72]: array([700, 100, 200, 600])

In [73]: arr.put(inds, 42)

In [74]: arr
Out[74]: array([  0,  42,  42, 300, 400, 500,  42,  42, 800, 900])

In [75]: arr.put(inds, [40, 41, 42, 43])

In [76]: arr
Out[76]: array([  0,  41,  42, 300, 400, 500,  43,  40, 800, 900])
```

要沿其他轴使用 `take`，你可以传递 `axis` 关键字：



```
In [77]: inds = [2, 0, 2, 1]

In [78]: arr = rng.standard_normal((2, 4))

In [79]: arr
Out[79]: 
array([[ 1.3223, -0.2997,  0.9029, -1.6216],
       [-0.1582,  0.4495, -1.3436, -0.0817]])

In [80]: arr.take(inds, axis=1)
Out[80]: 
array([[ 0.9029,  1.3223,  0.9029, -0.2997],
       [-1.3436, -0.1582, -1.3436,  0.4495]])
```

`put` 方法不接受 `axis` 参数，而是直接索引到数组的扁平化（一维、C 顺序）版本。因此，当你需要使用索引数组在其他轴上设置元素时，最好使用基于 `[]` 的索引。

## A.3 广播

*广播* 规定了不同形状的数组之间如何进行运算。它可能是一个强大的特性，但即使对于经验丰富的用户来说，也可能引起混淆。广播最简单的例子发生在将标量值与数组结合时：

```
In [81]: arr = np.arange(5)

In [82]: arr
Out[82]: array([0, 1, 2, 3, 4])

In [83]: arr * 4
Out[83]: array([ 0,  4,  8, 12, 16])
```

这里我们说标量值 4 在乘法运算中被 *广播* 到所有其他元素。

例如，我们可以通过减去列均值来对数组的每一列进行去均值化。在这种情况下，只需减去一个包含每列均值的数组：

```
In [84]: arr = rng.standard_normal((4, 3))

In [85]: arr.mean(0)
Out[85]: array([0.1206, 0.243 , 0.1444])

In [86]: demeaned = arr - arr.mean(0)

In [87]: demeaned
Out[87]: 
array([[ 1.6042,  2.3751,  0.633 ],
       [ 0.7081, -1.202 , -1.3538],
       [-1.5329,  0.2985,  0.6076],
       [-0.7793, -1.4717,  0.1132]])

In [88]: demeaned.mean(0)
Out[88]: array([ 0., -0.,  0.])
```

参见 图 A-4 了解此操作的图示。对行进行去均值化作为广播操作需要更加小心。幸运的是，只要遵循规则，就可以将较低维度的值广播到数组的任何维度（例如，从二维数组的每一列中减去行均值）。

这引出了广播规则。

![](img/pda3_a004.png)

### 图 A-4\. 使用一维数组沿轴 0 进行广播

即使作为经验丰富的 NumPy 用户，我发现自己也经常需要停下来画图来思考广播规则。考虑最后一个例子，假设我们希望改为从每一行中减去均值。由于 `arr.mean(0)` 的长度为 3，它与沿轴 0 进行广播是兼容的，因为 `arr` 的尾随维度是 3，因此匹配。根据规则，要沿轴 1 进行减法（即从每一行中减去行均值），较小的数组必须具有形状 `(4, 1)`：

```
In [89]: arr
Out[89]: 
array([[ 1.7247,  2.6182,  0.7774],
       [ 0.8286, -0.959 , -1.2094],
       [-1.4123,  0.5415,  0.7519],
       [-0.6588, -1.2287,  0.2576]])

In [90]: row_means = arr.mean(1)

In [91]: row_means.shape
Out[91]: (4,)

In [92]: row_means.reshape((4, 1))
Out[92]: 
array([[ 1.7068],
       [-0.4466],
       [-0.0396],
       [-0.5433]])

In [93]: demeaned = arr - row_means.reshape((4, 1))

In [94]: demeaned.mean(1)
Out[94]: array([-0.,  0.,  0.,  0.])
```

参见 图 A-5 了解此操作的图示。

![](img/pda3_a005.png)

### 图 A-5\. 沿二维数组的轴 1 进行广播

参见 图 A-6 了解另一个图示，这次是沿轴 0 将一个二维数组加到一个三维数组上。

![](img/pda3_a006.png)

### 图 A-6\. 沿三维数组的轴 0 进行广播

### 沿其他轴进行广播

使用更高维数组进行广播可能看起来更加令人费解，但这实际上是一个遵循规则的问题。如果不遵循，你会得到这样的错误：

```
In [95]: arr - arr.mean(1)
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-95-8b8ada26fac0> in <module>
----> 1 arr - arr.mean(1)
ValueError: operands could not be broadcast together with shapes (4,3) (4,) 
```

想要在轴 0 以外的轴上使用较低维数组执行算术运算是很常见的。根据广播规则，“广播维度”在较小的数组中必须为 1。在本文所示的行去均值化示例中，这意味着将行重塑为形状 `(4, 1)` 而不是 `(4,)`：

```
In [96]: arr - arr.mean(1).reshape((4, 1))
Out[96]: 
array([[ 0.018 ,  0.9114, -0.9294],
       [ 1.2752, -0.5124, -0.7628],
       [-1.3727,  0.5811,  0.7915],
       [-0.1155, -0.6854,  0.8009]])
```

在三维情况下，沿三个维度中的任何一个进行广播都只是将数据重塑为兼容形状的问题。图 A-7 很好地可视化了沿三维数组的每个轴进行广播所需的形状。

![](img/pda3_a007.png)

### 图 A-7\. 用于沿三维数组进行广播的兼容二维数组形状

因此，一个常见的问题是需要专门为了广播目的而添加一个长度为 1 的新轴。使用 `reshape` 是一种选择，但插入轴需要构建一个指示新形状的元组。这通常可能是一项繁琐的工作。因此，NumPy 数组提供了一种通过索引插入新轴的特殊语法。我们使用特殊的 `np.newaxis` 属性以及“完整”切片来插入新轴：

```
In [97]: arr = np.zeros((4, 4))

In [98]: arr_3d = arr[:, np.newaxis, :]

In [99]: arr_3d.shape
Out[99]: (4, 1, 4)

In [100]: arr_1d = rng.standard_normal(3)

In [101]: arr_1d[:, np.newaxis]
Out[101]: 
array([[ 0.3129],
       [-0.1308],
       [ 1.27  ]])

In [102]: arr_1d[np.newaxis, :]
Out[102]: array([[ 0.3129, -0.1308,  1.27  ]])
```

因此，如果我们有一个三维数组并想要对轴 2 进行去均值化，我们需要这样写：

```
In [103]: arr = rng.standard_normal((3, 4, 5))

In [104]: depth_means = arr.mean(2)

In [105]: depth_means
Out[105]: 
array([[ 0.0431,  0.2747, -0.1885, -0.2014],
       [-0.5732, -0.5467,  0.1183, -0.6301],
       [ 0.0972,  0.5954,  0.0331, -0.6002]])

In [106]: depth_means.shape
Out[106]: (3, 4)

In [107]: demeaned = arr - depth_means[:, :, np.newaxis]

In [108]: demeaned.mean(2)
Out[108]: 
array([[ 0., -0.,  0., -0.],
       [ 0., -0., -0., -0.],
       [ 0.,  0.,  0.,  0.]])
```

你可能想知道是否有办法在不牺牲性能的情况下对某个轴进行通用的去均值化。确实有，但这需要一些索引技巧：

```
def demean_axis(arr, axis=0):
    means = arr.mean(axis)

    # 这将类似 [:, :, np.newaxis] 的操作推广到 N 维
    indexer = [slice(None)] * arr.ndim
    indexer[axis] = np.newaxis
    return arr - means[indexer]
```

### 通过广播设置数组值

控制算术运算的相同广播规则也适用于通过数组索引设置值。在简单情况下，我们可以这样做：

```
In [109]: arr = np.zeros((4, 3))

In [110]: arr[:] = 5

In [111]: arr
Out[111]: 
array([[5., 5., 5.],
       [5., 5., 5.],
       [5., 5., 5.],
       [5., 5., 5.]])
```

然而，如果我们有一个一维数组的值想要设置到数组的列中，只要形状兼容，我们就可以这样做：

```
In [112]: col = np.array([1.28, -0.42, 0.44, 1.6])

In [113]: arr[:] = col[:, np.newaxis]

In [114]: arr
Out[114]: 
array([[ 1.28,  1.28,  1.28],
       [-0.42, -0.42, -0.42],
       [ 0.44,  0.44,  0.44],
       [ 1.6 ,  1.6 ,  1.6 ]])

In [115]: arr[:2] = [[-1.37], [0.509]]

In [116]: arr
Out[116]: 
array([[-1.37 , -1.37 , -1.37 ],
       [ 0.509,  0.509,  0.509],
       [ 0.44 ,  0.44 ,  0.44 ],
       [ 1.6  ,  1.6  ,  1.6  ]])
```

## A.4 高级 ufunc 用法



尽管许多 NumPy 用户只会使用通用函数提供的快速逐元素操作，但一些额外的功能偶尔可以帮助你编写更简洁的代码，无需显式循环。

### ufunc 实例方法

NumPy 的每个二元 ufunc 都有特殊方法，用于执行某些特定的向量化操作。这些方法在 表 A-2 中进行了总结，但我将给出几个具体示例来说明它们的工作原理。

`reduce` 接受一个数组，并通过执行一系列二元操作来聚合其值，可选择沿某个轴进行。例如，求和数组元素的另一种方法是使用 `np.add.reduce`：

```
In [117]: arr = np.arange(10)

In [118]: np.add.reduce(arr)
Out[118]: 45

In [119]: arr.sum()
Out[119]: 45
```

起始值（例如，`add` 的 0）取决于 ufunc。如果传递了轴参数，则沿该轴执行归约。这使你能够以简洁的方式回答某些类型的问题。作为一个不那么平凡的例子，我们可以使用 `np.logical_and` 来检查数组的每一行中的值是否已排序：

```
In [120]: my_rng = np.random.default_rng(12346)  # for reproducibility

In [121]: arr = my_rng.standard_normal((5, 5))

In [122]: arr
Out[122]: 
array([[-0.9039,  0.1571,  0.8976, -0.7622, -0.1763],
       [ 0.053 , -1.6284, -0.1775,  1.9636,  1.7813],
       [-0.8797, -1.6985, -1.8189,  0.119 , -0.4441],
       [ 0.7691, -0.0343,  0.3925,  0.7589, -0.0705],
       [ 1.0498,  1.0297, -0.4201,  0.7863,  0.9612]])

In [123]: arr[::2].sort(1) # sort a few rows

In [124]: arr[:, :-1] < arr[:, 1:]
Out[124]: 
array([[ True,  True,  True,  True],
       [False,  True,  True, False],
       [ True,  True,  True,  True],
       [False,  True,  True, False],
       [ True,  True,  True,  True]])

In [125]: np.logical_and.reduce(arr[:, :-1] < arr[:, 1:], axis=1)
Out[125]: array([ True, False,  True, False,  True])
```

请注意，`logical_and.reduce` 等同于 `all` 方法。

`accumulate` ufunc 方法与 `reduce` 相关，就像 `cumsum` 与 `sum` 相关一样。它生成一个大小相同的数组，其中包含中间的“累积”值：

```
In [126]: arr = np.arange(15).reshape((3, 5))

In [127]: np.add.accumulate(arr, axis=1)
Out[127]: 
array([[ 0,  1,  3,  6, 10],
       [ 5, 11, 18, 26, 35],
       [10, 21, 33, 46, 60]])
```

`outer` 在两个数组之间执行成对的叉积：

```
In [128]: arr = np.arange(3).repeat([1, 2, 2])

In [129]: arr
Out[129]: array([0, 1, 1, 2, 2])

In [130]: np.multiply.outer(arr, np.arange(5))
Out[130]: 
array([[0, 0, 0, 0, 0],
       [0, 1, 2, 3, 4],
       [0, 1, 2, 3, 4],
       [0, 2, 4, 6, 8],
       [0, 2, 4, 6, 8]])
```

`outer` 的输出维度将是输入维度的串联：

```
In [131]: x, y = rng.standard_normal((3, 4)), rng.standard_normal(5)

In [132]: result = np.subtract.outer(x, y)

In [133]: result.shape
Out[133]: (3, 4, 5)
```

最后一个方法 `reduceat` 执行“局部归约”，本质上是一个数组的“分组”操作，其中数组的切片被聚合在一起。它接受一系列“分箱边缘”，指示如何分割和聚合值：

```
In [134]: arr = np.arange(10)

In [135]: np.add.reduceat(arr, [0, 5, 8])
Out[135]: array([10, 18, 17])
```

结果是对 `arr[0:5]`、`arr[5:8]` 和 `arr[8:]` 执行的归约（此处为求和）。与其他方法一样，你可以传递 `axis` 参数：

```
In [136]: arr = np.multiply.outer(np.arange(4), np.arange(5))

In [137]: arr
Out[137]: 
array([[ 0,  0,  0,  0,  0],
       [ 0,  1,  2,  3,  4],
       [ 0,  2,  4,  6,  8],
       [ 0,  3,  6,  9, 12]])

In [138]: np.add.reduceat(arr, [0, 2, 4], axis=1)
Out[138]: 
array([[ 0,  0,  0],
       [ 1,  5,  4],
       [ 2, 10,  8],
       [ 3, 15, 12]])
```

有关 ufunc 方法的部分列表，请参见 表 A-2。

#### 表 A-2. ufunc 方法

| 方法 | 描述 |
| --- | --- |
| `accumulate(x)` | 聚合值，保留所有部分聚合结果。 |
| `at(x, indices, b=None)` | 在 `x` 的指定索引处就地执行操作。参数 `b` 是需要两个数组输入的 ufunc 的第二个输入。 |
| `reduce(x)` | 通过连续应用操作来聚合值。 |
| `reduceat(x, bins)` | “局部”归约或“分组”；归约连续的数据切片以生成聚合数组。 |
| `outer(x, y)` | 将操作应用于 `x` 和 `y` 中所有元素对；结果数组的形状为 `x.shape + y.shape`。 |

### 在 Python 中编写新的 ufuncs

有多种方法可以创建自己的 NumPy ufunc。最通用的方法是使用 NumPy C API，但这超出了本书的范围。在本节中，我们将探讨纯 Python ufunc。

`numpy.frompyfunc` 接受一个 Python 函数以及输入和输出数量的规范。例如，一个简单的逐元素相加的函数可以指定为：

```
In [139]: def add_elements(x, y):
   .....:     return x + y

In [140]: add_them = np.frompyfunc(add_elements, 2, 1)

In [141]: add_them(np.arange(8), np.arange(8))
Out[141]: array([0, 2, 4, 6, 8, 10, 12, 14], dtype=object)
```

使用 `frompyfunc` 创建的函数总是返回 Python 对象数组，这可能不太方便。幸运的是，有一个替代（但功能稍弱）的函数 `numpy.vectorize`，它允许你指定输出类型：

```
In [142]: add_them = np.vectorize(add_elements, otypes=[np.float64])

In [143]: add_them(np.arange(8), np.arange(8))
Out[143]: array([ 0.,  2.,  4.,  6.,  8., 10., 12., 14.])
```

这些函数提供了一种创建类似 ufunc 函数的方法，但它们非常慢，因为它们需要 Python 函数调用来计算每个元素，这比 NumPy 基于 C 的 ufunc 循环慢得多：

```
In [144]: arr = rng.standard_normal(10000)

In [145]: %timeit add_them(arr, arr)
2.43 ms +- 30.5 us per loop (mean +- std. dev. of 7 runs, 100 loops each)

In [146]: %timeit np.add(arr, arr)
2.88 us +- 47.9 ns per loop (mean +- std. dev. of 7 runs, 100000 loops each)
```

在本附录的后面，我们将展示如何使用 [Numba 库](http://numba.pydata.org) 在 Python 中创建快速的 ufunc。

## A.5 结构化和记录数组

你可能已经注意到，到目前为止 `ndarray` 是一个*同质*数据容器；也就是说，它表示一块内存，其中每个元素占用相同数量的字节，由数据类型决定。表面上看，这似乎不允许你表示异构或表格数据。*结构化*数组是一种 `ndarray`，其中每个元素可以被视为表示 C 中的*结构体*（因此得名“结构化”）或 SQL 表中具有多个命名字段的行：

```
In [147]: dtype = [('x', np.float64), ('y', np.int32)]

In [148]: sarr = np.array([(1.5, 6), (np.pi, -2)], dtype=dtype)

In [149]: sarr
Out[149]: array([(1.5   ,  6), (3.1416, -2)], dtype=[('x', '<f8'), ('y', '<i4')])
```

有几种方法可以指定结构化数据类型（请参阅在线 NumPy 文档）。一种典型的方式是作为 `(field_name, field_data_type)` 元组的列表。现在，数组的元素是类似元组的对象，其元素可以像字典一样访问：

```
In [150]: sarr[0]
Out[150]: (1.5, 6)

In [151]: sarr[0]['y']
Out[151]: 6
```

字段名存储在 `dtype.names` 属性中。当你访问结构化数组上的字段时，会返回数据的步幅视图，因此不会复制任何数据：

```
In [152]: sarr['x']
Out[152]: array([1.5   , 3.1416])
```

### 嵌套数据类型和多维字段

在指定结构化数据类型时，你还可以传递一个形状（作为整数或元组）：



## A.6 关于排序的更多内容

在这种情况下，`x` 字段现在指向每个记录中长度为 3 的数组：

```
In [153]: dtype = [('x', np.int64, 3), ('y', np.int32)]

In [154]: arr = np.zeros(4, dtype=dtype)

In [155]: arr
Out[155]: 
array([([0, 0, 0], 0), ([0, 0, 0], 0), ([0, 0, 0], 0), ([0, 0, 0], 0)],
      dtype=[('x', '<i8', (3,)), ('y', '<i4')])
```

方便的是，访问 `arr['x']` 现在返回的是一个二维数组，而不是像之前示例中那样的一维数组：

```
In [156]: arr[0]['x']
Out[156]: array([0, 0, 0])

In [157]: arr['x']
Out[157]: 
array([[0, 0, 0],
       [0, 0, 0],
       [0, 0, 0],
       [0, 0, 0]])
```

这使你能够将更复杂的嵌套结构表示为数组中的单个内存块。你也可以嵌套数据类型以构建更复杂的结构。下面是一个示例：

```
In [158]: dtype = [('x', [('a', 'f8'), ('b', 'f4')]), ('y', np.int32)]

In [159]: data = np.array([((1, 2), 5), ((3, 4), 6)], dtype=dtype)

In [160]: data['x']
Out[160]: array([(1., 2.), (3., 4.)], dtype=[('a', '<f8'), ('b', '<f4')])

In [161]: data['y']
Out[161]: array([5, 6], dtype=int32)

In [162]: data['x']['a']
Out[162]: array([1., 3.])
```

`pandas` DataFrame 并不以完全相同的方式支持此特性，尽管它与层次化索引类似。

### 为什么使用结构化数组？

与 `pandas` DataFrame 相比，NumPy 结构化数组是一种更底层的工具。它们提供了一种将内存块解释为具有嵌套列的表格结构的方法。由于数组中的每个元素在内存中都以固定数量的字节表示，因此结构化数组提供了一种高效的方式来将数据写入和读出磁盘（包括内存映射）、通过网络传输数据以及其他类似用途。结构化数组中每个值的内存布局基于 C 编程语言中 struct 数据类型的二进制表示。

作为结构化数组的另一个常见用途，将数据文件写入固定长度的记录字节流是 C 和 C++ 代码中序列化数据的常用方法，这有时在工业界的遗留系统中可以找到。只要文件格式已知（每条记录的大小以及每个元素的顺序、字节大小和数据类型），就可以使用 `np.fromfile` 将数据读入内存。像这样的专业用途超出了本书的范围，但值得了解这些可能性。

与 Python 的内置列表类似，ndarray 的 `sort` 实例方法是*原地*排序，这意味着数组内容会被重新排列，而不会产生新数组：

```
In [163]: arr = rng.standard_normal(6)

In [164]: arr.sort()

In [165]: arr
Out[165]: array([-1.1553, -0.9319, -0.5218, -0.4745, -0.1649,  0.03  ])
```

在对数组进行原地排序时，请记住，如果数组是另一个 ndarray 的视图，原始数组将被修改：

```
In [166]: arr = rng.standard_normal((3, 5))

In [167]: arr
Out[167]: 
array([[-1.1956,  0.4691, -0.3598,  1.0359,  0.2267],
       [-0.7448, -0.5931, -1.055 , -0.0683,  0.458 ],
       [-0.07  ,  0.1462, -0.9944,  1.1436,  0.5026]])

In [168]: arr[:, 0].sort()  # 原地排序第一列的值

In [169]: arr
Out[169]: 
array([[-1.1956,  0.4691, -0.3598,  1.0359,  0.2267],
       [-0.7448, -0.5931, -1.055 , -0.0683,  0.458 ],
       [-0.07  ,  0.1462, -0.9944,  1.1436,  0.5026]])
```

另一方面，`numpy.sort` 会创建一个新的、已排序的数组副本。除此之外，它接受与 ndarray 的 `sort` 方法相同的参数（例如 `kind`）：

```
In [170]: arr = rng.standard_normal(5)

In [171]: arr
Out[171]: array([ 0.8981, -1.1704, -0.2686, -0.796 ,  1.4522])

In [172]: np.sort(arr)
Out[172]: array([-1.1704, -0.796 , -0.2686,  0.8981,  1.4522])

In [173]: arr
Out[173]: array([ 0.8981, -1.1704, -0.2686, -0.796 ,  1.4522])
```

所有这些排序方法都接受一个 `axis` 参数，用于沿指定轴独立排序数据部分：

```
In [174]: arr = rng.standard_normal((3, 5))

In [175]: arr
Out[175]: 
array([[-0.2535,  2.1183,  0.3634, -0.6245,  1.1279],
       [ 1.6164, -0.2287, -0.6201, -0.1143, -1.2067],
       [-1.0872, -2.1518, -0.6287, -1.3199,  0.083 ]])

In [176]: arr.sort(axis=1)

In [177]: arr
Out[177]: 
array([[-0.6245, -0.2535,  0.3634,  1.1279,  2.1183],
       [-1.2067, -0.6201, -0.2287, -0.1143,  1.6164],
       [-2.1518, -1.3199, -1.0872, -0.6287,  0.083 ]])
```

你可能注意到，这些排序方法都没有提供按降序排序的选项。这在实践中是一个问题，因为数组切片产生的是视图，因此不会产生副本或需要任何计算工作。许多 Python 用户熟悉这样一个“技巧”：对于一个值列表 `values`，`values[::-1]` 会返回一个逆序的列表。对于 ndarray 也是如此：

```
In [178]: arr[:, ::-1]
Out[178]: 
array([[ 2.1183,  1.1279,  0.3634, -0.2535, -0.6245],
       [ 1.6164, -0.1143, -0.2287, -0.6201, -1.2067],
       [ 0.083 , -0.6287, -1.0872, -1.3199, -2.1518]])
```

### 间接排序：`argsort` 和 `lexsort`

在数据分析中，你可能需要根据一个或多个键重新排序数据集。例如，一个关于某些学生的数据表可能需要先按姓氏排序，然后按名字排序。这是一个*间接*排序的例子，如果你已经阅读了 pandas 相关章节，你已经见过许多更高级的示例。给定一个或多个键（一个值数组或多个值数组），你希望获得一个整数*索引*数组（我通俗地称之为*索引器*），它告诉你如何重新排序数据以使其处于排序顺序。实现这一点的两种方法是 `argsort` 和 `numpy.lexsort`。举个例子：

```
In [179]: values = np.array([5, 0, 1, 3, 2])

In [180]: indexer = values.argsort()

In [181]: indexer
Out[181]: array([1, 2, 4, 3, 0])

In [182]: values[indexer]
Out[182]: array([0, 1, 2, 3, 5])
```

作为一个更复杂的例子，这段代码根据二维数组的第一行对其进行重新排序：

```
In [183]: arr = rng.standard_normal((3, 5))

In [184]: arr[0] = values

In [185]: arr
Out[185]: 
array([[ 5\.    ,  0\.    ,  1\.    ,  3\.    ,  2\.    ],
       [-0.7503, -2.1268, -1.391 , -0.4922,  0.4505],
       [ 0.8926, -1.0479,  0.9553,  0.2936,  0.5379]])

In [186]: arr[:, arr[0].argsort()]
Out[186]: 
array([[ 0\.    ,  1\.    ,  2\.    ,  3\.    ,  5\.    ],
       [-2.1268, -1.391 ,  0.4505, -0.4922, -0.7503],
       [-1.0479,  0.9553,  0.5379,  0.2936,  0.8926]])
```

`lexsort` 类似于 `argsort`，但它对多个键数组执行间接*字典序*排序。假设我们想要对一些由名字和姓氏标识的数据进行排序：

```
In [187]: first_name = np.array(['Bob', 'Jane', 'Steve', 'Bill', 'Barbara'])

In [188]: last_name = np.array(['Jones', 'Arnold', 'Arnold', 'Jones', 'Walters'])

In [189]: sorter = np.lexsort((first_name, last_name))

In [190]: sorter
Out[190]: array([1, 2, 3, 0, 4])

In [191]: list(zip(last_name[sorter], first_name[sorter]))
Out[191]: 
[('Arnold', 'Jane'),
 ('Arnold', 'Steve'),
 ('Jones', 'Bill'),
 ('Jones', 'Bob'),
 ('Walters', 'Barbara')]
```

`lexsort` 在你第一次使用时可能会有点令人困惑，因为用于排序数据的键的顺序是从*最后*传递的数组开始的。在这里，`last_name` 在 `first_name` 之前被使用。

### 替代排序算法

*稳定*排序算法会保留相等元素的相对位置。这在间接排序中尤其重要，因为相对顺序是有意义的：

```
In [192]: values = np.array(['2:first', '2:second', '1:first', '1:second',
   .....:                    '1:third'])

In [193]: key = np.array([2, 2, 1, 1, 1])

In [194]: indexer = key.argsort(kind='mergesort')

In [195]: indexer
Out[195]: array([2, 3, 4, 0, 1])

In [196]: values.take(indexer)
Out[196]: 
array(['1:first', '1:second', '1:third', '2:first', '2:second'],
      dtype='<U8')
```



目前唯一可用的稳定排序算法是*归并排序*，它具有`O(n log n)`的性能保证，但其平均性能通常不如默认的快速排序方法。有关可用方法及其相对性能（及性能保证）的总结，请参阅表 A-3。虽然大多数用户无需考虑这一点，但了解其存在是有益的。

表 A-3\. 数组排序方法

| 类型 | 速度 | 稳定性 | 工作空间 | 最坏情况 |
| --- | --- | --- | --- | --- |
| `'quicksort'` | 1 | 否 | 0 | `O(n²)` |
| `'mergesort'` | 2 | 是 | `n / 2` | `O(n log n)` |
| `'heapsort'` | 3 | 否 | 0 | `O(n log n)` |

### 部分排序数组

排序的目标之一可能是确定数组中的最大或最小元素。NumPy 提供了快速方法 `numpy.partition` 和 `np.argpartition`，用于围绕第 `k` 个最小元素对数组进行分区：

```
In [197]: rng = np.random.default_rng(12345)

In [198]: arr = rng.standard_normal(20)

In [199]: arr
Out[199]: 
array([-1.4238,  1.2637, -0.8707, -0.2592, -0.0753, -0.7409, -1.3678,
        0.6489,  0.3611, -1.9529,  2.3474,  0.9685, -0.7594,  0.9022,
       -0.467 , -0.0607,  0.7888, -1.2567,  0.5759,  1.399 ])

In [200]: np.partition(arr, 3)
Out[200]: 
array([-1.9529, -1.4238, -1.3678, -1.2567, -0.8707, -0.7594, -0.7409,
       -0.0607,  0.3611, -0.0753, -0.2592, -0.467 ,  0.5759,  0.9022,
        0.9685,  0.6489,  0.7888,  1.2637,  1.399 ,  2.3474])
```

调用 `partition(arr, 3)` 后，结果中的前三个元素是数组中最小的三个值，但顺序不确定。`numpy.argpartition` 类似于 `numpy.argsort`，返回重新排列数据以达到等效顺序的索引：

```
In [201]: indices = np.argpartition(arr, 3)

In [202]: indices
Out[202]: 
array([ 9,  0,  6, 17,  2, 12,  5, 15,  8,  4,  3, 14, 18, 13, 11,  7, 16,
        1, 19, 10])

In [203]: arr.take(indices)
Out[203]: 
array([-1.9529, -1.4238, -1.3678, -1.2567, -0.8707, -0.7594, -0.7409,
       -0.0607,  0.3611, -0.0753, -0.2592, -0.467 ,  0.5759,  0.9022,
        0.9685,  0.6489,  0.7888,  1.2637,  1.399 ,  2.3474])
```

### numpy.searchsorted：在有序数组中查找元素

`searchsorted` 是一个数组方法，它对有序数组执行二分查找，返回数组中需要插入该值以保持数组有序的位置：

```
In [204]: arr = np.array([0, 1, 7, 12, 15])

In [205]: arr.searchsorted(9)
Out[205]: 3
```

你也可以传入一个值数组来获取一个索引数组：

```
In [206]: arr.searchsorted([0, 8, 11, 16])
Out[206]: array([0, 3, 3, 5])
```

你可能已经注意到，`searchsorted` 对 `0` 元素返回了 `0`。这是因为默认行为是返回一组相等值左侧的索引：

```
In [207]: arr = np.array([0, 0, 0, 1, 1, 1, 1])

In [208]: arr.searchsorted([0, 1])
Out[208]: array([0, 3])

In [209]: arr.searchsorted([0, 1], side='right')
Out[209]: array([3, 7])
```

作为 `searchsorted` 的另一个应用，假设我们有一个值在 0 到 10,000 之间的数组，以及一个我们希望用于对数据进行分箱的独立“箱边界”数组：

```
In [210]: data = np.floor(rng.uniform(0, 10000, size=50))

In [211]: bins = np.array([0, 100, 1000, 5000, 10000])

In [212]: data
Out[212]: 
array([ 815., 1598., 3401., 4651., 2664., 8157., 1932., 1294.,  916.,
       5985., 8547., 6016., 9319., 7247., 8605., 9293., 5461., 9376.,
       4949., 2737., 4517., 6650., 3308., 9034., 2570., 3398., 2588.,
       3554.,   50., 6286., 2823.,  680., 6168., 1763., 3043., 4408.,
       1502., 2179., 4743., 4763., 2552., 2975., 2790., 2605., 4827.,
       2119., 4956., 2462., 8384., 1801.])
```

为了获得每个数据点所属区间的标签（其中 1 表示区间 `[0, 100)`），我们可以简单地使用 `searchsorted`：

```
In [213]: labels = bins.searchsorted(data)

In [214]: labels
Out[214]: 
array([2, 3, 3, 3, 3, 4, 3, 3, 2, 4, 4, 4, 4, 4, 4, 4, 4, 4, 3, 3, 3, 4,
       3, 4, 3, 3, 3, 3, 1, 4, 3, 2, 4, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3,
       3, 3, 3, 3, 4, 3])
```

这可以与 pandas 的 `groupby` 结合使用，对数据进行分箱：

```
In [215]: pd.Series(data).groupby(labels).mean()
Out[215]: 
1      50.000000
2     803.666667
3    3079.741935
4    7635.200000
dtype: float64
```

## A.7 使用 Numba 编写快速 NumPy 函数

[Numba](http://numba.pydata.org) 是一个开源项目，它使用 CPU、GPU 或其他硬件为类 NumPy 数据创建快速函数。它使用 [LLVM 项目](http://llvm.org/) 将 Python 代码翻译成编译后的机器码。

为了介绍 Numba，让我们考虑一个纯 Python 函数，它使用 `for` 循环计算表达式 `(x - y).mean()`：

```
import numpy as np

def mean_distance(x, y):
    nx = len(x)
    result = 0.0
    count = 0
    for i in range(nx):
        result += x[i] - y[i]
        count += 1
    return result / count
```

这个函数很慢：

```
In [209]: x = rng.standard_normal(10_000_000)

In [210]: y = rng.standard_normal(10_000_000)

In [211]: %timeit mean_distance(x, y)
1 loop, best of 3: 2 s per loop

In [212]: %timeit (x - y).mean()
100 loops, best of 3: 14.7 ms per loop
```

NumPy 版本快了 100 多倍。我们可以使用 `numba.jit` 函数将这个函数转换为编译后的 Numba 函数：

```
In [213]: import numba as nb

In [214]: numba_mean_distance = nb.jit(mean_distance)
```

我们也可以将其写成装饰器形式：

```
@nb.jit
def numba_mean_distance(x, y):
    nx = len(x)
    result = 0.0
    count = 0
    for i in range(nx):
        result += x[i] - y[i]
        count += 1
    return result / count
```

生成的函数实际上比向量化的 NumPy 版本更快：

```
In [215]: %timeit numba_mean_distance(x, y)
100 loops, best of 3: 10.3 ms per loop
```

Numba 无法编译所有纯 Python 代码，但它支持 Python 的一个显著子集，这对于编写数值算法非常有用。

Numba 是一个功能强大的库，支持不同类型的硬件、编译模式和用户扩展。它还能够编译 NumPy Python API 的一个相当大的子集，而无需显式的 `for` 循环。Numba 能够识别可以编译为机器码的结构，同时对于它不知道如何编译的函数，则替换为对 CPython API 的调用。Numba 的 `jit` 函数选项 `nopython=True` 将允许的代码限制为可以编译为 LLVM 而无需任何 Python C API 调用的 Python 代码。`jit(nopython=True)` 有一个更短的别名 `numba.njit`。

在前面的例子中，我们可以这样写：

```
from numba import float64, njit

@njit(float64(float64[:], float64[:]))
def mean_distance(x, y):
    return (x - y).mean()
```

我鼓励你通过阅读 [Numba 在线文档](http://numba.pydata.org/) 来了解更多。下一节将展示一个创建自定义 NumPy ufunc 对象的示例。

### 使用 Numba 创建自定义 numpy.ufunc 对象

`numba.vectorize` 函数创建编译后的 NumPy ufunc，其行为类似于内置 ufunc。让我们考虑一个 `numpy.add` 的 Python 实现：

```
from numba import vectorize

@vectorize
def nb_add(x, y):
    return x + y
```

现在我们有了：

```
In [13]: x = np.arange(10)

In [14]: nb_add(x, x)
Out[14]: array([  0.,   2.,   4.,   6.,   8.,  10.,  12.,  14.,  16.,  18.])

In [15]: nb_add.accumulate(x, 0)
Out[15]: array([  0.,   1.,   3.,   6.,  10.,  15.,  21.,  28.,  36.,  45.])
```

## A.8 高级数组输入与输出

在第 4 章中，我们了解了使用 `np.save` 和 `np.load` 将数组以二进制格式存储在磁盘上。对于更复杂的用法，还有许多额外的选项需要考虑。特别是，内存映射还有一个额外的好处，即允许你对无法放入内存的数据集执行某些操作。

### 内存映射文件



*内存映射*文件是一种将磁盘上的二进制数据当作内存数组来交互的方法。NumPy 实现了一个类似 ndarray 的 `memmap` 对象，使得无需将整个数组读入内存即可读写大文件的较小部分。此外，`memmap` 拥有与内存数组相同的方法，因此可以替代许多需要 ndarray 的算法。

要创建新的内存映射，请使用 `np.memmap` 函数，并传入文件路径、数据类型、形状和文件模式：

```
In [217]: mmap = np.memmap('mymmap', dtype='float64', mode='w+',
   .....:                  shape=(10000, 10000))

In [218]: mmap
Out[218]: 
memmap([[0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.],
        ...,
        [0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.],
        [0., 0., 0., ..., 0., 0., 0.]])
```

对 `memmap` 进行切片会返回磁盘上数据的视图：

```
In [219]: section = mmap[:5]
```

如果你向这些视图赋值，数据将被缓冲在内存中，这意味着如果你在另一个应用程序中读取该文件，更改不会立即反映在磁盘文件中。任何修改都可以通过调用 `flush` 同步到磁盘：

```
In [220]: section[:] = rng.standard_normal((5, 10000))

In [221]: mmap.flush()

In [222]: mmap
Out[222]: 
memmap([[-0.9074, -1.0954,  0.0071, ...,  0.2753, -1.1641,  0.8521],
        [-0.0103, -0.0646, -1.0615, ..., -1.1003,  0.2505,  0.5832],
        [ 0.4583,  1.2992,  1.7137, ...,  0.8691, -0.7889, -0.2431],
        ...,
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ],
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ],
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ]])

In [223]: del mmap
```

每当内存映射超出作用域并被垃圾回收时，任何更改也会被刷新到磁盘。当*打开现有的内存映射*时，你仍然必须指定数据类型和形状，因为文件只是一块二进制数据，没有任何数据类型信息、形状或步幅：

```
In [224]: mmap = np.memmap('mymmap', dtype='float64', shape=(10000, 10000))

In [225]: mmap
Out[225]: 
memmap([[-0.9074, -1.0954,  0.0071, ...,  0.2753, -1.1641,  0.8521],
        [-0.0103, -0.0646, -1.0615, ..., -1.1003,  0.2505,  0.5832],
        [ 0.4583,  1.2992,  1.7137, ...,  0.8691, -0.7889, -0.2431],
        ...,
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ],
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ],
        [ 0\.    ,  0\.    ,  0\.    , ...,  0\.    ,  0\.    ,  0\.    ]])
```

内存映射也适用于结构化或嵌套数据类型，如附录 A.5，“结构化和记录数组”中所述。

如果你在计算机上运行此示例，你可能需要删除我们上面创建的大文件：

```
In [226]: %xdel mmap

In [227]: !rm mymmap
```

### HDF5 和其他数组存储选项

PyTables 和 h5py 是两个 Python 项目，它们为在高效且可压缩的 HDF5 格式（HDF 代表*分层数据格式*）中存储数组数据提供了 NumPy 友好的接口。你可以安全地在 HDF5 格式中存储数百 GB 甚至 TB 的数据。要了解更多关于在 Python 中使用 HDF5 的信息，我建议阅读 [pandas 在线文档](http://pandas.pydata.org)。

## A.9 性能提示

将数据处理代码调整为使用 NumPy 通常会使事情变得快得多，因为数组操作通常可以替代原本极其缓慢的纯 Python 循环。以下是一些提示，可帮助你从该库中获得最佳性能：

*   将 Python 循环和条件逻辑转换为数组操作和布尔数组操作。

*   尽可能使用广播。

*   使用数组视图（切片）以避免复制数据。

*   利用 ufunc 和 ufunc 方法。

如果你在用尽 NumPy 本身提供的功能后仍无法获得所需的性能，请考虑用 C、FORTRAN 或 Cython 编写代码。我经常在自己的工作中使用 [Cython](http://cython.org)，作为一种获得类似 C 性能的方式，通常开发时间要少得多。

### 连续内存的重要性

虽然这个主题的全部内容有点超出本书的范围，但在某些应用中，数组的内存布局会显著影响计算速度。这部分基于与 CPU 缓存层次结构相关的性能差异；访问连续内存块的操作（例如，对 C 顺序数组的行求和）通常会是最快的，因为内存子系统会将相应的内存块缓冲到低延迟的 L1 或 L2 CPU 缓存中。此外，NumPy C 代码库中的某些代码路径已针对连续情况进行了优化，以避免通用的步幅内存访问。

说一个数组的内存布局是*连续的*，意味着元素在内存中存储的顺序与它们在数组中出现的顺序一致，遵循 FORTRAN（列优先）或 C（行优先）顺序。默认情况下，NumPy 数组被创建为 C 连续或简称连续。列优先数组，例如 C 连续数组的转置，因此被称为 FORTRAN 连续。这些属性可以通过 ndarray 上的 `flags` 属性显式检查：

```
In [228]: arr_c = np.ones((100, 10000), order='C')

In [229]: arr_f = np.ones((100, 10000), order='F')

In [230]: arr_c.flags
Out[230]: 
  C_CONTIGUOUS : True
  F_CONTIGUOUS : False
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False

In [231]: arr_f.flags
Out[231]: 
  C_CONTIGUOUS : False
  F_CONTIGUOUS : True
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False

In [232]: arr_f.flags.f_contiguous
Out[232]: True
```

在这个例子中，理论上，对这些数组的行求和，`arr_c` 应该比 `arr_f` 更快，因为行在内存中是连续的。这里，我使用 IPython 中的 `%timeit` 进行检查（这些结果在你的机器上可能有所不同）：

```
In [233]: %timeit arr_c.sum(1)
444 us +- 60.5 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)

In [234]: %timeit arr_f.sum(1)
581 us +- 8.16 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)
```

当你希望从 NumPy 中挤出更多性能时，这通常是一个值得投入精力的地方。如果你有一个数组没有所需的内存顺序，你可以使用 `copy` 并传入 `'C'` 或 `'F'`：

```
In [235]: arr_f.copy('C').flags
Out[235]: 
  C_CONTIGUOUS : True
  F_CONTIGUOUS : False
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False
```

在构建数组的视图时，请记住结果不保证是连续的：

```
In [236]: arr_c[:50].flags.contiguous
Out[236]: True

In [237]: arr_c[:, :50].flags
Out[237]: 
  C_CONTIGUOUS : False
  F_CONTIGUOUS : False
  OWNDATA : False
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False
```

^(1) 某些数据类型的名称末尾带有下划线。这是为了避免 NumPy 特定类型与 Python 内置类型之间的变量名冲突。

# 附录 B. 关于 IPython 系统的更多信息

在第 2 章中，我们了解了使用 IPython shell 和 Jupyter notebook 的基础知识。在本附录中，我们将探讨 IPython 系统中一些更深入的功能，这些功能可以在控制台或 Jupyter 中使用。

## B.1 终端键盘快捷键



IPython 提供了许多用于导航提示符（熟悉 Emacs 文本编辑器或 Unix bash shell 的用户会对此感到亲切）以及与 shell 命令历史交互的键盘快捷键。表 B-1 总结了一些最常用的快捷键。有关其中一些快捷键（如光标移动）的图示，请参见图 B-1。

### 表 B-1. 标准 IPython 键盘快捷键

| 键盘快捷键 | 描述 |
| --- | --- |
| `Ctrl-P` 或向上箭头 | 在命令历史中向后搜索以当前输入文本开头的命令 |
| `Ctrl-N` 或向下箭头 | 在命令历史中向前搜索以当前输入文本开头的命令 |
| `Ctrl-R` | Readline 风格的反向历史搜索（部分匹配） |
| `Ctrl-Shift-V` | 从剪贴板粘贴文本 |
| `Ctrl-C` | 中断当前正在执行的代码 |
| `Ctrl-A` | 将光标移动到行首 |
| `Ctrl-E` | 将光标移动到行尾 |
| `Ctrl-K` | 删除从光标到行尾的文本 |
| `Ctrl-U` | 丢弃当前行上的所有文本 |
| `Ctrl-F` | 将光标向前移动一个字符 |
| `Ctrl-B` | 将光标向后移动一个字符 |
| `Ctrl-L` | 清屏 |

![](img/pda3_b001.png)

### 图 B-1. IPython shell 中一些键盘快捷键的图示

请注意，Jupyter notebook 有一套基本独立的导航和编辑键盘快捷键。由于这些快捷键的演进速度比 IPython 中的更快，我建议您探索 Jupyter notebook 菜单中的集成帮助系统。

## B.2 关于魔法命令

IPython 中的特殊命令（它们并非内置于 Python 本身）被称为 *魔法* 命令。这些命令旨在简化常见任务，并使您能够轻松控制 IPython 系统的行为。任何以百分号 `%` 为前缀的命令都是魔法命令。例如，您可以使用 `%timeit` 魔法函数检查任何 Python 语句（如矩阵乘法）的执行时间：

```
In [20]: a = np.random.standard_normal((100, 100))

    In [20]: %timeit np.dot(a, a)
    92.5 µs ± 3.43 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

魔法命令可以被视为在 IPython 系统内运行的命令行程序。其中许多命令具有额外的“命令行”选项，正如您可能预期的那样，所有这些选项都可以使用 `?` 查看：

```
In [21]: %debug?
    Docstring:
    ::

    %debug [--breakpoint FILE:LINE] [statement [statement ...]]

    Activate the interactive debugger.

    This magic command support two ways of activating debugger.
    One is to activate debugger before executing code.  This way, you
    can set a break point, to step through the code from the point.
    You can use this mode by giving statements to execute and optionally
    a breakpoint.

    The other one is to activate debugger in post-mortem mode.  You can
    activate this mode simply running %debug without any argument.
    If an exception has just occurred, this lets you inspect its stack
    frames interactively.  Note that this will always work only on the last
    traceback that occurred, so you must call this quickly after an
    exception that you wish to inspect has fired, because if another one
    occurs, it clobbers the previous one.

    If you want IPython to automatically do this on every exception, see
    the %pdb magic for more details.

    .. versionchanged:: 7.3
    When running code, user variables are no longer expanded,
    the magic line is always left unmodified.

    positional arguments:
    statement             Code to run in debugger. You can omit this in cell 
    magic mode.

    optional arguments:
    --breakpoint <FILE:LINE>, -b <FILE:LINE>
    Set break point at LINE in FILE.
```

默认情况下，只要没有定义与相关魔法函数同名的变量，就可以在不使用百分号的情况下使用魔法函数。此功能称为 *自动魔法*，可以通过 `%automagic` 启用或禁用。

一些魔法函数的行为类似于 Python 函数，其输出可以赋值给变量：

```
In [22]: %pwd
    Out[22]: '/home/wesm/code/pydata-book'

    In [23]: foo = %pwd

    In [24]: foo
    Out[24]: '/home/wesm/code/pydata-book'
```

由于 IPython 的文档可以从系统内部访问，我建议您使用 `%quickref` 或 `%magic` 探索所有可用的特殊命令。此信息显示在控制台分页器中，因此您需要按 `q` 退出分页器。表 B-2 突出显示了在 IPython 中进行交互式计算和 Python 开发时提高效率的一些最关键命令。

### 表 B-2. 一些常用的 IPython 魔法命令

| 命令 | 描述 |
| --- | --- |
| `%quickref` | 显示 IPython 快速参考卡 |
| `%magic` | 显示所有可用魔法命令的详细文档 |
| `%debug` | 在最后一个异常回溯的底部进入交互式调试器 |
| `%hist` | 打印命令输入（以及可选的输出）历史记录 |
| `%pdb` | 在任何异常后自动进入调试器 |
| `%paste` | 执行剪贴板中预格式化的 Python 代码 |
| `%cpaste` | 打开一个特殊提示符，用于手动粘贴要执行的 Python 代码 |
| `%reset` | 删除交互式命名空间中定义的所有变量/名称 |
| `%page` *`OBJECT`* | 美化打印对象并通过分页器显示 |
| `%run` *`script.py`* | 在 IPython 中运行 Python 脚本 |
| `%prun` *`statement`* | 使用 `cProfile` 执行 *`statement`* 并报告分析器输出 |
| `%time` *`statement`* | 报告单个语句的执行时间 |
| `%timeit` *`statement`* | 多次运行语句以计算平均执行时间；对于计时执行时间非常短的代码很有用 |
| `%who, %who_ls, %whos` | 显示交互式命名空间中定义的变量，提供不同级别的信息/详细程度 |
| `%xdel` *`variable`* | 删除变量并尝试清除 IPython 内部结构中对该对象的所有引用 |

#### %run 命令

您可以使用 `%run` 命令在 IPython 会话环境中将任何文件作为 Python 程序运行。假设您有以下简单脚本存储在 *script.py* 中：

```
def f(x, y, z):
    return (x + y) / z

a = 5
b = 6
c = 7.5

result = f(a, b, c)
```

您可以通过将文件名传递给 `%run` 来执行此脚本：

```
In [14]: %run script.py
```

该脚本在 *空命名空间* 中运行（没有导入或其他定义的变量），因此其行为应与在命令行上使用 `python script.py` 运行程序相同。文件中定义的所有变量（导入、函数和全局变量）（直到引发异常，如果有的话）随后都可在 IPython shell 中访问：

```
In [15]: c
Out [15]: 7.5

In [16]: result
Out[16]: 1.4666666666666666
```

如果 Python 脚本期望命令行参数（在 `sys.argv` 中查找），则可以在文件路径之后传递这些参数，就像在命令行上运行一样。

##### 注意

如果您想让脚本访问已在交互式 IPython 命名空间中定义的变量，请使用 `%run -i` 而不是普通的 `%run`。

在 Jupyter notebook 中，您还可以使用相关的 `%load` 魔法函数，它将脚本导入到代码单元格中：

```
In [16]: %load script.py

    def f(x, y, z):
        return (x + y) / z

    a = 5
    b = 6
    c = 7.5

    result = f(a, b, c)
```

###### 中断正在运行的代码

在任何代码运行时（无论是通过 `%run` 运行的脚本还是长时间运行的命令），按 `Ctrl-C` 都会引发 `KeyboardInterrupt`。这将导致几乎所有 Python 程序立即停止，除非在某些特殊情况下。

##### 警告



当一段 Python 代码调用了某些编译后的扩展模块时，按下`Ctrl-C`并不总是能立即停止程序执行。在这种情况下，你必须等待控制权返回给 Python 解释器，或者在更糟糕的情况下，在操作系统中强制终止 Python 进程（例如在 Windows 上使用任务管理器，或在 Linux 上使用`kill`命令）。

#### 从剪贴板执行代码

如果你使用的是 Jupyter notebook，你可以将代码复制粘贴到任何代码单元格中并执行它。在 IPython shell 中，也可以运行来自剪贴板的代码。假设你在其他应用程序中有以下代码：

```
x = 5
y = 7
if x > 5:
    x += 1
    y = 8
```

最万无一失的方法是使用`%paste`和`%cpaste`魔术函数（注意这些在 Jupyter 中不起作用，因为你可以直接复制粘贴到 Jupyter 代码单元格中）。`%paste`会获取剪贴板中的所有文本，并将其作为单个代码块在 shell 中执行：

```
In [17]: %paste
x = 5
y = 7
if x > 5:
    x += 1

    y = 8
### -- End pasted text --
```

`%cpaste`类似，但它会给你一个特殊的提示符来粘贴代码：

```
In [18]: %cpaste
Pasting code; enter '--' alone on the line to stop or use Ctrl-D.
:x = 5
:y = 7
:if x > 5:
:    x += 1
:
:    y = 8
:--
```

使用`%cpaste`块，你可以在执行前自由粘贴任意多的代码。你可能会决定使用`%cpaste`来查看粘贴的代码，然后再执行它。如果不小心粘贴了错误的代码，你可以通过按`Ctrl-C`退出`%cpaste`提示符。

### 使用命令历史记录

IPython 维护一个小型的磁盘数据库，其中包含你执行的每个命令的文本。这有多种用途：

*   以最少的输入搜索、补全和执行先前执行过的命令
*   在会话之间持久化命令历史记录
*   将输入/输出历史记录记录到文件中

这些功能在 shell 中比在 notebook 中更有用，因为 notebook 的设计就是记录每个代码单元格的输入和输出。

#### 搜索和重用命令历史记录

IPython shell 允许你搜索并执行之前的代码或其他命令。这很有用，因为你经常会发现自己重复相同的命令，比如`%run`命令或其他代码片段。假设你运行过：

```
In[7]: %run first/second/third/data_script.py
```

然后探索了脚本的结果（假设它成功运行），却发现你做了一个错误的计算。在找出问题并修改了`data_script.py`之后，你可以开始输入`%run`命令的前几个字母，然后按`Ctrl-P`组合键或向上箭头键。这将搜索命令历史记录，找到与你输入的字母匹配的第一个先前命令。多次按`Ctrl-P`或向上箭头键将继续在历史记录中搜索。如果你错过了想要执行的命令，别担心。你可以通过按`Ctrl-N`或向下箭头键在命令历史记录中*向前*移动。这样操作几次后，你可能会开始不假思索地按这些键！

使用`Ctrl-R`可以提供与 Unix 风格 shell（如 bash shell）中使用的`readline`相同的部分增量搜索功能。在 Windows 上，IPython 模拟了`readline`功能。要使用此功能，请按`Ctrl-R`，然后输入你想搜索的输入行中包含的几个字符：

```
In [1]: a_command = foo(x, y, z)

(reverse-i-search)`com': a_command = foo(x, y, z)
```

按`Ctrl-R`将循环浏览历史记录中的每一行，匹配你输入的字符。

#### 输入和输出变量

忘记将函数调用的结果赋值给变量可能会非常烦人。IPython 会话将*输入*命令和输出 Python 对象的引用存储在特殊变量中。前两个输出分别存储在`_`（一个下划线）和`__`（两个下划线）变量中：

```
In [18]: 'input1'
Out[18]: 'input1'

In [19]: 'input2'
Out[19]: 'input2'

In [20]: __
Out[20]: 'input1'

In [21]: 'input3'
Out[21]: 'input3'

In [22]: _
Out[22]: 'input3'
```

输入变量存储在名为`_iX`的变量中，其中`X`是输入行号。

对于每个输入变量，都有一个对应的输出变量`_X`。因此，在输入第 27 行之后，会有两个新变量：`_27`（用于输出）和`_i27`（用于输入）：

```
In [26]: foo = 'bar'

In [27]: foo
Out[27]: 'bar'

In [28]: _i27
Out[28]: u'foo'

In [29]: _27
Out[29]: 'bar'
```

由于输入变量是字符串，它们可以使用 Python 的`eval`关键字再次执行：

```
In [30]: eval(_i27)
Out[30]: 'bar'
```

这里，`_i27`指的是`In [27]`中输入的代码。

几个魔术函数允许你处理输入和输出历史记录。`%hist`打印全部或部分输入历史记录，可带或不带行号。`%reset`清除交互式命名空间，并可选择性地清除输入和输出缓存。`%xdel`魔术函数从 IPython 机制中移除对*特定*对象的所有引用。有关这些魔术函数的更多详细信息，请参阅文档。

> **警告**
>
> 处理非常大的数据集时，请记住，IPython 的输入和输出历史记录可能导致其中引用的对象无法被垃圾回收（释放内存），即使你使用`del`关键字从交互式命名空间中删除了变量。在这种情况下，谨慎使用`%xdel`和`%reset`可以帮助你避免遇到内存问题。

### 与操作系统交互

IPython 的另一个特性是它允许你访问文件系统和操作系统 shell。这意味着，除其他事项外，你可以像在 Windows 或 Unix（Linux、macOS）shell 中一样执行大多数标准命令行操作，而无需退出 IPython。这包括 shell 命令、更改目录以及将命令结果存储在 Python 对象（列表或字符串）中。还有命令别名和目录书签功能。

有关调用 shell 命令的魔术函数和语法的摘要，请参见表 B-3。我将在接下来的几节中简要介绍这些功能。

**表 B-3. IPython 系统相关命令**

| 命令 | 描述 |
| --- | --- |
| `!cmd` | 在系统 shell 中执行`cmd` |
| `output = !cmd args` | 运行`cmd`并将标准输出存储在`output`中 |
| `%alias alias_name cmd` | 为系统（shell）命令定义别名 |
| `%bookmark` | 使用 IPython 的目录书签系统 |
| `%cd directory` | 将系统工作目录更改为传入的目录 |
| `%pwd` | 返回当前系统工作目录 |
| `%pushd directory` | 将当前目录压入堆栈并更改为目标目录 |
| `%popd` | 更改为从堆栈顶部弹出的目录 |
| `%dirs` | 返回包含当前目录堆栈的列表 |
| `%dhist` | 打印访问过的目录历史记录 |
| `%env` | 以字典形式返回系统环境变量 |
| `%matplotlib` | 配置 matplotlib 集成选项 |

#### Shell 命令和别名

在 IPython 中以感叹号`!`（或 bang）开头的一行，告诉 IPython 在系统 shell 中执行 bang 之后的所有内容。这意味着你可以删除文件（使用`rm`或`del`，取决于你的操作系统）、更改目录或执行任何其他进程。

你可以通过将用`!`转义的表达式赋值给变量，将 shell 命令的控制台输出存储在变量中。例如，在我通过以太网连接到互联网的基于 Linux 的机器上，我可以将我的 IP 地址获取为 Python 变量：

```
In [1]: ip_info = !ifconfig wlan0 | grep "inet "

In [2]: ip_info[0].strip()
Out[2]: 'inet addr:10.0.0.11  Bcast:10.0.0.255  Mask:255.255.255.0'
```



返回的 Python 对象`ip_info`实际上是一个自定义列表类型，其中包含了控制台输出的各种版本。

IPython 还可以在使用`!`时，替换当前环境中定义的 Python 值。为此，需要在变量名前加上美元符号`$`：

```
In [3]: foo = 'test*'

In [4]: !ls $foo
test4.py  test.py  test.xml
```

`%alias`魔术函数可以为 shell 命令定义自定义快捷方式。例如：

```
In [1]: %alias ll ls -l

In [2]: ll /usr
total 332
drwxr-xr-x   2 root root  69632 2012-01-29 20:36 bin/
drwxr-xr-x   2 root root   4096 2010-08-23 12:05 games/
drwxr-xr-x 123 root root  20480 2011-12-26 18:08 include/
drwxr-xr-x 265 root root 126976 2012-01-29 20:36 lib/
drwxr-xr-x  44 root root  69632 2011-12-26 18:08 lib32/
lrwxrwxrwx   1 root root      3 2010-08-23 16:02 lib64 -> lib/
drwxr-xr-x  15 root root   4096 2011-10-13 19:03 local/
drwxr-xr-x   2 root root  12288 2012-01-12 09:32 sbin/
drwxr-xr-x 387 root root  12288 2011-11-04 22:53 share/
drwxrwsr-x  24 root src    4096 2011-07-17 18:38 src/
```

你可以像在命令行上一样，通过分号分隔来执行多个命令：

```
In [558]: %alias test_alias (cd examples; ls; cd ..)

In [559]: test_alias
macrodata.csv  spx.csv	tips.csv
```

你会注意到，IPython 会在会话关闭时“忘记”你交互式定义的任何别名。要创建永久别名，你需要使用配置系统。

### 目录书签系统

IPython 有一个目录书签系统，可以让你为常用目录保存别名，以便轻松跳转。例如，假设你想创建一个指向本书补充材料的书签：

```
In [6]: %bookmark py4da /home/wesm/code/pydata-book
```

完成此操作后，当你使用`%cd`魔术命令时，就可以使用你定义的任何书签：

```
In [7]: cd py4da
(bookmark:py4da) -> /home/wesm/code/pydata-book
/home/wesm/code/pydata-book
```

如果书签名称与当前工作目录中的目录名冲突，你可以使用`-b`标志来覆盖并使用书签位置。使用`%bookmark`的`-l`选项可以列出你所有的书签：

```
In [8]: %bookmark -l
Current bookmarks:
py4da -> /home/wesm/code/pydata-book-source
```

书签与别名不同，它们会在 IPython 会话之间自动持久化。

## B.5 软件开发工具

除了作为交互式计算和数据探索的舒适环境外，IPython 也可以成为通用 Python 软件开发的有用伙伴。在数据分析应用中，首先拥有*正确*的代码至关重要。幸运的是，IPython 紧密集成并增强了内置的 Python `pdb`调试器。其次，你希望你的代码是*快速*的。为此，IPython 提供了便捷的集成代码计时和性能分析工具。我将在此详细概述这些工具。

### 交互式调试器

IPython 的调试器通过制表符补全、语法高亮以及异常回溯中每一行的上下文信息增强了`pdb`。调试代码的最佳时机之一是在错误发生后立即进行。在异常后立即输入`%debug`命令，会调用“事后”调试器，并将你带入引发异常的栈帧：

```
In [2]: run examples/ipython_bug.py
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/home/wesm/code/pydata-book/examples/ipython_bug.py in <module>()
     13     throws_an_exception()
     14
---> 15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in calling_things()
     11 def calling_things():
     12     works_fine()
---> 13     throws_an_exception()
     14
     15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in throws_an_exception()
      7     a = 5
      8     b = 6
----> 9     assert(a + b == 10)
     10
     11 def calling_things():

AssertionError:

In [3]: %debug
> /home/wesm/code/pydata-book/examples/ipython_bug.py(9)throws_an_exception()
      8     b = 6
----> 9     assert(a + b == 10)
     10

ipdb>
```

进入调试器后，你可以执行任意 Python 代码，并探索每个栈帧内的所有对象和数据（这些对象和数据已被解释器“保持存活”）。默认情况下，你从发生错误的最低级别开始。通过输入`u`（向上）和`d`（向下），你可以在栈跟踪的各个级别之间切换：

```
ipdb> u
> /home/wesm/code/pydata-book/examples/ipython_bug.py(13)calling_things()
     12     works_fine()
---> 13     throws_an_exception()
     14
```

执行`%pdb`命令会使 IPython 在任何异常后自动调用调试器，许多用户会发现这种模式很有用。

在开发代码时使用调试器也很有帮助，特别是当你需要设置断点或单步执行函数或脚本以检查其每一步的行为时。有几种方法可以实现这一点。第一种是使用带有`-d`标志的`%run`，它会在执行传递脚本中的任何代码之前调用调试器。你必须立即输入`s`（step）来进入脚本：

```
In [5]: run -d examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:1
NOTE: Enter 'c' at the ipdb>  prompt to start your script.
> <string>(1)<module>()

ipdb> s
--Call--
> /home/wesm/code/pydata-book/examples/ipython_bug.py(1)<module>()
1---> 1 def works_fine():
      2     a = 5
      3     b = 6
```

在此之后，如何遍历文件就取决于你了。例如，在前面的异常中，我们可以在调用`works_fine`函数之前设置一个断点，并通过输入`c`（continue）运行脚本直到到达断点：

```
ipdb> b 12
ipdb> c
> /home/wesm/code/pydata-book/examples/ipython_bug.py(12)calling_things()
     11 def calling_things():
2--> 12     works_fine()
     13     throws_an_exception()
```

此时，你可以`step`进入`works_fine()`，或者通过输入`n`（next）执行`works_fine()`并前进到下一行：

```
ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(13)calling_things()
2    12     works_fine()
---> 13     throws_an_exception()
     14
```

然后，我们可以单步进入`throws_an_exception`，前进到发生错误的行，并查看作用域中的变量。请注意，调试器命令优先于变量名；在这种情况下，需要在变量前加上`!`来检查它们的内容：

```
ipdb> s
--Call--
> /home/wesm/code/pydata-book/examples/ipython_bug.py(6)throws_an_exception()
      5
----> 6 def throws_an_exception():
      7     a = 5

ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(7)throws_an_exception()
      6 def throws_an_exception():
----> 7     a = 5
      8     b = 6

ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(8)throws_an_exception()
      7     a = 5
----> 8     b = 6
      9     assert(a + b == 10)

ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(9)throws_an_exception()
      8     b = 6
----> 9     assert(a + b == 10)
     10

ipdb> !a
5
ipdb> !b
6
```

根据我的经验，熟练掌握交互式调试器需要时间和练习。完整的调试器命令目录请参见表 B-4。如果你习惯使用 IDE，你可能会发现基于终端的调试器起初有点不近人情，但随着时间的推移会有所改善。一些 Python IDE 拥有出色的 GUI 调试器，因此大多数用户都能找到适合自己的工具。

#### 表 B-4. Python 调试器命令

| 命令 | 动作 |
| --- | --- |
| `h(elp)` | 显示命令列表 |
| `help` `command` | 显示`command`的文档 |
| `c(ontinue)` | 恢复程序执行 |




| `q(uit)` | 退出调试器，不执行更多代码 |
| `b(reak)` `number` | 在当前文件的 `number` 行设置断点 |
| `b` `path/to/file.py:number` | 在指定文件的第 `number` 行设置断点 |
| `s(tep)` | 步入函数调用 |
| `n(ext)` | 执行当前行，并在当前级别前进到下一行 |
| `u(p)`/`d(own)` | 在函数调用栈中向上/向下移动 |
| `a(rgs)` | 显示当前函数的参数 |
| `debug` `statement` | 在新的（递归）调试器中调用语句 `statement` |
| `l(ist)` `statement` | 显示当前栈级别的当前位置和上下文 |
| `w(here)` | 打印当前位置的完整堆栈跟踪和上下文 |

#### 使用调试器的其他方式

还有其他几种调用调试器的有用方式。第一种是使用一个特殊的 `set_trace` 函数（以 `pdb.set_trace` 命名），它基本上是一个“穷人版的断点”。这里有两个小技巧，你可能想放在某个地方供通用使用（可以像我一样将它们添加到你的 IPython 配置文件中）：

```python
from IPython.core.debugger import Pdb

def set_trace():
    Pdb(.set_trace(sys._getframe().f_back)

def debug(f, *args, **kwargs):
    pdb = Pdb()
    return pdb.runcall(f, *args, **kwargs)
```

第一个函数 `set_trace` 提供了一种在代码中设置断点的便捷方式。你可以在代码的任何部分使用 `set_trace`，以便在需要时临时停止以进行更仔细的检查（例如，在异常发生之前）：

```
In [7]: run examples/ipython_bug.py
> /home/wesm/code/pydata-book/examples/ipython_bug.py(16)calling_things()
     15     set_trace()
---> 16     throws_an_exception()
     17
```

输入 `c`（继续）将导致代码正常恢复执行，不会造成任何损害。

我们刚才看到的 `debug` 函数使你能够轻松地在任意函数调用上启动交互式调试器。假设我们编写了如下函数，并希望逐步检查其逻辑：

```python
def f(x, y, z=1):
    tmp = x + y
    return tmp / z
```

通常使用 `f` 的方式是 `f(1, 2, z=3)`。要改为步入 `f`，请将 `f` 作为第一个参数传递给 `debug`，后面跟着要传递给 `f` 的位置参数和关键字参数：

```
In [6]: debug(f, 1, 2, z=3)
> <ipython-input>(2)f()
      1 def f(x, y, z):
----> 2     tmp = x + y
      3     return tmp / z

ipdb>
```

多年来，这两个技巧为我节省了大量时间。

最后，调试器可以与 `%run` 结合使用。通过使用 `%run -d` 运行脚本，你将直接进入调试器，准备好设置任何断点并启动脚本：

```
In [1]: %run -d examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:1
NOTE: Enter 'c' at the ipdb>  prompt to start your script.
> <string>(1)<module>()

ipdb>
```

添加 `-b` 和行号可以在启动调试器时已经设置好断点：

```
In [2]: %run -d -b2 examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:2
NOTE: Enter 'c' at the ipdb>  prompt to start your script.
> <string>(1)<module>()

ipdb> c
> /home/wesm/code/pydata-book/examples/ipython_bug.py(2)works_fine()
      1 def works_fine():
1---> 2     a = 5
      3     b = 6

ipdb>
```

### 代码计时：%time 和 %timeit

对于更大规模或运行时间更长的数据分析应用，你可能希望测量各个组件或单个语句、函数调用的执行时间。你可能想要一份报告，显示在复杂过程中哪些函数占用了最多时间。幸运的是，IPython 使你能够在开发和测试代码时方便地获取此信息。

使用内置的 `time` 模块及其函数 `time.clock` 和 `time.time` 手动为代码计时，通常是繁琐且重复的，因为你必须编写相同的、无趣的样板代码：

```python
import time
start = time.time()
for i in range(iterations):
    # some code to run here
elapsed_per = (time.time() - start) / iterations
```

由于这是一个非常常见的操作，IPython 提供了两个魔法函数 `%time` 和 `%timeit` 来为你自动化这个过程。

`%time` 运行一个语句一次，报告总执行时间。假设我们有一个大型字符串列表，并且我们想比较选择所有以特定前缀开头的字符串的不同方法。这是一个包含 600,000 个字符串的列表，以及两个选择仅以 `'foo'` 开头的字符串的相同方法：

```python
### a very large list of strings
In [11]: strings = ['foo', 'foobar', 'baz', 'qux',
   ....:            'python', 'Guido Van Rossum'] * 100000

In [12]: method1 = [x for x in strings if x.startswith('foo')]

In [13]: method2 = [x for x in strings if x[:3] == 'foo']
```

看起来它们的性能应该差不多，对吧？我们可以使用 `%time` 来确认：

```
In [14]: %time method1 = [x for x in strings if x.startswith('foo')]
CPU times: user 52.5 ms, sys: 0 ns, total: 52.5 ms
Wall time: 52.1 ms

In [15]: %time method2 = [x for x in strings if x[:3] == 'foo']
CPU times: user 65.3 ms, sys: 0 ns, total: 65.3 ms
Wall time: 64.8 ms
```

`Wall time`（“挂钟时间”的缩写）是主要关注的数字。从这些计时中，我们可以推断出存在一些性能差异，但这并不是非常精确的测量。如果你自己多次尝试 `%time` 这些语句，你会发现结果有些变化。要获得更精确的测量，请使用 `%timeit` 魔法函数。给定一个任意语句，它有一个启发式方法来多次运行该语句，以产生更准确的平均运行时间（这些结果在你的系统上可能不同）：

```
In [563]: %timeit [x for x in strings if x.startswith('foo')]
10 loops, best of 3: 159 ms per loop

In [564]: %timeit [x for x in strings if x[:3] == 'foo']
10 loops, best of 3: 59.3 ms per loop
```

这个看似无害的例子说明，理解 Python 标准库、NumPy、pandas 以及本书中使用的其他库的性能特征是值得的。在更大规模的数据分析应用中，这些毫秒会开始累积起来！

`%timeit` 对于分析执行时间非常短的语句和函数特别有用，甚至可以达到微秒（百万分之一秒）或纳秒（十亿分之一秒）级别。这些时间似乎微不足道，但当然，一个 20 微秒的函数调用 100 万次会比一个 5 微秒的函数多花 15 秒。在前面的例子中，我们可以非常直接地比较这两个字符串操作，以了解它们的性能特征：

```
In [565]: x = 'foobar'

In [566]: y = 'foo'

In [567]: %timeit x.startswith(y)
1000000 loops, best of 3: 267 ns per loop

In [568]: %timeit x[:3] == y
10000000 loops, best of 3: 147 ns per loop
```

### 基本性能分析：%prun 和 %run -p

性能分析代码与代码计时密切相关，不同之处在于它关注的是确定*时间花在了哪里*。主要的 Python 性能分析工具是 `cProfile` 模块，它并非 IPython 特有。`cProfile` 在执行程序或任何任意代码块时，会跟踪每个函数花费了多少时间。

使用 `cProfile` 的一种常见方式是在命令行上运行整个程序，并输出每个函数的聚合时间。假设我们有一个脚本，在循环中执行一些线性代数运算（计算一系列 100 × 100 矩阵的最大绝对特征值）：




### Python 性能分析工具：`cProfile` 与 `line_profiler`

### 使用 `cProfile` 进行性能分析

以下是一个示例脚本，用于计算随机矩阵的最大特征值：

```python
import numpy as np
from numpy.linalg import eigvals

def run_experiment(niter=100):
    K = 100
    results = []
    for _ in range(niter):
        mat = np.random.standard_normal((K, K))
        max_eigenvalue = np.abs(eigvals(mat)).max()
        results.append(max_eigenvalue)
    return results
some_results = run_experiment()
print('Largest one we saw: {0}'.format(np.max(some_results)))
```

你可以通过以下命令行使用 `cProfile` 运行此脚本：

```
python -m cProfile cprof_example.py
```

如果你尝试这样做，会发现输出是按函数名排序的。这使得了解时间主要花费在哪里变得有些困难，因此使用 `-s` 标志指定*排序顺序*很有用：

```
$ python -m cProfile -s cumulative cprof_example.py
Largest one we saw: 11.923204422
    15116 function calls (14927 primitive calls) in 0.720 seconds

Ordered by: cumulative time

ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     1    0.001    0.001    0.721    0.721 cprof_example.py:1(<module>)
   100    0.003    0.000    0.586    0.006 linalg.py:702(eigvals)
   200    0.572    0.003    0.572    0.003 {numpy.linalg.lapack_lite.dgeev}
     1    0.002    0.002    0.075    0.075 __init__.py:106(<module>)
   100    0.059    0.001    0.059    0.001 {method 'randn')
     1    0.000    0.000    0.044    0.044 add_newdocs.py:9(<module>)
     2    0.001    0.001    0.037    0.019 __init__.py:1(<module>)
     2    0.003    0.002    0.030    0.015 __init__.py:2(<module>)
     1    0.000    0.000    0.030    0.030 type_check.py:3(<module>)
     1    0.001    0.001    0.021    0.021 __init__.py:15(<module>)
     1    0.013    0.013    0.013    0.013 numeric.py:1(<module>)
     1    0.000    0.000    0.009    0.009 __init__.py:6(<module>)
     1    0.001    0.001    0.008    0.008 __init__.py:45(<module>)
   262    0.005    0.000    0.007    0.000 function_base.py:3178(add_newdoc)
   100    0.003    0.000    0.005    0.000 linalg.py:162(_assertFinite)
   ...
```

只显示了输出的前 15 行。通过向下扫描 `cumtime` 列来查看每个函数*内部*花费的总时间，这是最容易阅读的方式。请注意，如果一个函数调用了其他函数，*计时器不会停止运行*。`cProfile` 记录每个函数调用的开始和结束时间，并使用这些信息来生成计时结果。

除了命令行用法，`cProfile` 也可以以编程方式使用，对任意代码块进行性能分析，而无需启动新进程。IPython 提供了一个方便的接口来实现此功能，使用 `%prun` 命令和 `%run` 的 `-p` 选项。`%prun` 接受与 `cProfile` 相同的“命令行选项”，但会对任意 Python 语句进行性能分析，而不是整个 *.py* 文件：

```
In [4]: %prun -l 7 -s cumulative run_experiment()
         4203 function calls in 0.643 seconds

Ordered by: cumulative time
List reduced from 32 to 7 due to restriction <7>

ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     1    0.000    0.000    0.643    0.643 <string>:1(<module>)
     1    0.001    0.001    0.643    0.643 cprof_example.py:4(run_experiment)
   100    0.003    0.000    0.583    0.006 linalg.py:702(eigvals)
   200    0.569    0.003    0.569    0.003 {numpy.linalg.lapack_lite.dgeev}
   100    0.058    0.001    0.058    0.001 {method 'randn'}
   100    0.003    0.000    0.005    0.000 linalg.py:162(_assertFinite)
   200    0.002    0.000    0.002    0.000 {method 'all' of 'numpy.ndarray'}
```

类似地，调用 `%run -p -s cumulative cprof_example.py` 与命令行方法具有相同的效果，只是你永远不必离开 IPython。

在 Jupyter notebook 中，你可以使用 `%%prun` magic（两个 `%` 符号）对整个代码块进行性能分析。这会弹出一个单独的窗口显示性能分析输出。这对于快速回答诸如“为什么那段代码运行了这么久？”之类的问题很有用。

还有其他工具可以帮助你在使用 IPython 或 Jupyter 时更容易理解性能分析结果。其中之一是 [SnakeViz](https://github.com/jiffyclub/snakeviz/)，它使用 D3.js 生成性能分析结果的交互式可视化。

### 逐行分析函数

在某些情况下，你从 `%prun`（或其他基于 `cProfile` 的分析方法）获得的信息可能无法完全说明函数执行时间的全部情况，或者结果可能过于复杂，按函数名聚合后难以解释。对于这种情况，有一个名为 `line_profiler` 的小型库（可通过 PyPI 或其他包管理工具获取）。它包含一个 IPython 扩展，启用了一个新的 magic 函数 `%lprun`，可以对一个或多个函数进行逐行性能分析。你可以通过修改 IPython 配置（参见 IPython 文档或本附录后面的配置部分）来启用此扩展，添加以下行：

```
### A list of dotted module names of IPython extensions to load.
c.InteractiveShellApp.extensions = ['line_profiler']
```

你也可以运行命令：

```
%load_ext line_profiler
```

`line_profiler` 可以以编程方式使用（参见完整文档），但当在 IPython 中交互式使用时，它可能是最强大的。假设你有一个模块 `prof_mod`，其中包含以下进行一些 NumPy 数组操作的代码（如果你想重现此示例，请将此代码放入一个新文件 *prof_mod.py*）：

```python
from numpy.random import randn

def add_and_sum(x, y):
    added = x + y
    summed = added.sum(axis=1)
    return summed

def call_function():
    x = randn(1000, 1000)
    y = randn(1000, 1000)
    return add_and_sum(x, y)
```

如果我们想了解 `add_and_sum` 函数的性能，`%prun` 会给我们以下结果：

```
In [569]: %run prof_mod

In [570]: x = randn(3000, 3000)

In [571]: y = randn(3000, 3000)

In [572]: %prun add_and_sum(x, y)
         4 function calls in 0.049 seconds
   Ordered by: internal time
   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.036    0.036    0.046    0.046 prof_mod.py:3(add_and_sum)
        1    0.009    0.009    0.009    0.009 {method 'sum' of 'numpy.ndarray'}
        1    0.003    0.003    0.049    0.049 <string>:1(<module>)
```

这并不是特别有启发性。激活 `line_profiler` IPython 扩展后，会有一个新的命令 `%lprun` 可用。用法上的唯一区别是我们必须指示 `%lprun` 我们希望分析哪个或哪些函数。一般语法是：

```
%lprun -f func1 -f func2 statement_to_profile
```

在这种情况下，我们想要分析 `add_and_sum`，所以我们运行：

```
In [573]: %lprun -f add_and_sum add_and_sum(x, y)
Timer unit: 1e-06 s
File: prof_mod.py
Function: add_and_sum at line 3
Total time: 0.045936 s
Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     3                                           def add_and_sum(x, y):
     4         1        36510  36510.0     79.5      added = x + y
     5         1         9425   9425.0     20.5      summed = added.sum(axis=1)
     6         1            1      1.0      0.0      return summed
```

这可能更容易解释。在这种情况下，我们分析了与语句中使用的相同函数。查看前面的模块代码，我们也可以调用 `call_function` 并对其进行分析，以及 `add_and_sum`，从而获得代码性能的完整图景：



```
In [574]: %lprun -f add_and_sum -f call_function call_function()
Timer unit: 1e-06 s
File: prof_mod.py
Function: add_and_sum at line 3
Total time: 0.005526 s
Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     3                                           def add_and_sum(x, y):
     4         1         4375   4375.0     79.2      added = x + y
     5         1         1149   1149.0     20.8      summed = added.sum(axis=1)
     6         1            2      2.0      0.0      return summed
File: prof_mod.py
Function: call_function at line 8
Total time: 0.121016 s
Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     8                                           def call_function():
     9         1        57169  57169.0     47.2      x = randn(1000, 1000)
    10         1        58304  58304.0     48.2      y = randn(1000, 1000)
    11         1         5543   5543.0      4.6      return add_and_sum(x, y)
```

通常来说，我倾向于使用 `%prun` (`cProfile`) 进行“宏观”性能分析，而使用 `%lprun` (`line_profiler`) 进行“微观”性能分析。深入了解这两种工具是值得的。

> **注意**
>
> 你必须使用 `%lprun` 显式指定要分析的函数名称，原因在于“追踪”每一行执行时间的开销是相当大的。追踪不相关的函数可能会显著改变分析结果。

## B.6 使用 IPython 进行高效代码开发的技巧

以一种便于开发、调试，并最终能*交互式*使用的方式来编写代码，对许多用户来说可能是一种范式转变。有些程序性细节，比如代码重载，可能需要一些调整，还有编码风格方面的考虑。

因此，实施本节描述的大多数策略与其说是一门科学，不如说是一门艺术，需要你进行一些实验，以确定一种对你有效的 Python 代码编写方式。最终，你希望以一种便于迭代使用、并能尽可能轻松地探索程序或函数运行结果的方式来组织代码。我发现，为 IPython 设计的软件比那些仅作为独立命令行应用程序运行的代码更容易使用。当出现问题，而你必须诊断自己或他人可能在数月或数年前编写的代码中的错误时，这一点变得尤为重要。

### 重载模块依赖项

在 Python 中，当你输入 `import some_lib` 时，`some_lib` 中的代码会被执行，并且其中定义的所有变量、函数和导入都会存储在新创建的 `some_lib` 模块命名空间中。下次你使用 `import some_lib` 时，你将获得对现有模块命名空间的引用。交互式 IPython 代码开发中潜在的困难出现在，例如，你 `%run` 一个依赖于其他模块的脚本，而你可能已经对这些模块进行了修改。假设我在 *test_script.py* 中有以下代码：

```python
import some_lib

x = 5
y = [1, 2, 3, 4]
result = some_lib.get_answer(x, y)
```

如果你执行 `%run test_script.py`，然后修改了 *some_lib.py*，那么下次你执行 `%run test_script.py` 时，你仍然会得到 *some_lib.py* 的*旧版本*，因为 Python 的“一次加载”模块系统。这种行为与一些其他数据分析环境（如 MATLAB）不同，后者会自动传播代码更改。^(1) 为了应对这个问题，你有几个选择。第一种方法是使用标准库中 `importlib` 模块的 `reload` 函数：

```python
import some_lib
import importlib

importlib.reload(some_lib)
```

这会尝试在你每次运行 *test_script.py* 时给你一个 *some_lib.py* 的新副本（但在某些情况下它不会这样做）。显然，如果依赖关系更深，在各处插入 `reload` 的用法可能会有点棘手。对于这个问题，IPython 有一个特殊的 `dreload` 函数（*不是*魔术函数）用于“深度”（递归）重载模块。如果我运行 *some_lib.py* 然后使用 `dreload(some_lib)`，它将尝试重载 `some_lib` 及其所有依赖项。不幸的是，这并非在所有情况下都有效，但当它有效时，它比必须重启 IPython 要好。

### 代码设计技巧

这没有简单的秘诀，但以下是一些我发现对我自己的工作有效的高层次原则。

#### 保持相关对象和数据存活

看到为命令行编写的程序具有大致如下的结构并不罕见：

```python
from my_functions import g

def f(x, y):
    return g(x + y)

def main():
    x = 6
    y = 7.5
    result = x + y

if __name__ == '__main__':
    main()
```

你看出如果我们在 IPython 中运行这个程序可能会出什么问题了吗？程序运行结束后，`main` 函数中定义的任何结果或对象在 IPython shell 中都将无法访问。更好的方法是让 `main` 中的任何代码直接在模块的全局命名空间中执行（或者在 `if __name__ == '__main__':` 块中，如果你希望模块也可以被导入的话）。这样，当你 `%run` 代码时，你将能够查看 `main` 中定义的所有变量。这等同于在 Jupyter notebook 的单元格中定义顶级变量。

#### 扁平优于嵌套

深度嵌套的代码让我想到洋葱的许多层。在测试或调试一个函数时，你必须剥开多少层洋葱才能到达感兴趣的代码？“扁平优于嵌套”是 Python 之禅的一部分，它也普遍适用于为交互式使用而开发的代码。使函数和类尽可能解耦和模块化，可以使它们更容易测试（如果你正在编写单元测试）、调试和交互式使用。

#### 克服对较长文件的恐惧

如果你来自 Java（或其他类似语言）背景，你可能被告知要保持文件简短。在许多语言中，这是合理的建议；过长通常是一个糟糕的“代码异味”，表明可能需要重构或重组。然而，在使用 IPython 开发代码时，处理 10 个较小但相互关联的文件（每个文件，比如说，少于 100 行）通常比处理 2 或 3 个较长的文件更让你头疼。更少的文件意味着需要重载的模块更少，编辑时在文件之间跳转也更少。我发现维护较大的模块，每个模块都具有高度的*内部*内聚性（代码都与解决相同类型的问题相关），要实用得多，也更符合 Python 风格。在迭代出解决方案后，当然有时将较大的文件重构为较小的文件是有意义的。

显然，我不支持将这个论点推向极端，那就是将所有代码放在一个巨大的文件中。为大型代码库找到一个合理且直观的模块和包结构通常需要一些工作，但在团队中尤其重要。每个模块应该内部内聚，并且应该尽可能明显地找到负责每个功能领域的函数和类。

## B.7 高级 IPython 功能

充分利用 IPython 系统可能会让你以稍微不同的方式编写代码，或者深入研究配置。

### 配置文件和配置

IPython 和 Jupyter 环境的外观（颜色、提示符、行间距等）和行为的大多数方面都可以通过一个广泛的配置系统进行配置。以下是一些你可以通过配置做的事情：

*   更改配色方案




*   更改输入和输出提示的外观，或删除`Out`之后和下一个`In`提示之前的空行

*   执行任意的 Python 语句列表（例如，你经常使用的导入，或任何你希望每次启动 IPython 时发生的事情）

*   启用始终开启的 IPython 扩展，例如`line_profiler`中的`%lprun`魔法命令

*   启用 Jupyter 扩展

*   定义你自己的魔法命令或系统别名

IPython shell 的配置在特殊的`ipython_config.py`文件中指定，这些文件通常位于用户主目录的`.ipython/`目录中。配置基于特定的*配置文件*执行。当你正常启动 IPython 时，默认加载存储在`profile_default`目录中的*默认配置文件*。因此，在我的 Linux 操作系统上，默认 IPython 配置文件的完整路径是：

```
/home/wesm/.ipython/profile_default/ipython_config.py
```

要在你的系统上初始化此文件，请在终端中运行：

```
ipython profile create default
```

我将省略此文件内容的完整细节。幸运的是，它有注释描述每个配置选项的用途，因此我将留给读者去尝试和自定义。另一个有用的功能是，可以拥有*多个配置文件*。假设你想要一个为特定应用程序或项目量身定制的替代 IPython 配置。创建新配置文件涉及输入以下内容：

```
ipython profile create secret_project
```

完成此操作后，编辑新创建的`profile_secret_project`目录中的配置文件，然后启动 IPython，如下所示：

```
$ ipython --profile=secret_project
Python 3.8.0 | packaged by conda-forge | (default, Nov 22 2019, 19:11:19)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.22.0 -- An enhanced Interactive Python. Type '?' for help.

IPython profile: secret_project
```

一如既往，在线 IPython 文档是获取有关配置文件和配置更多信息的绝佳资源。

Jupyter 的配置工作方式略有不同，因为你可以将其笔记本用于 Python 以外的语言。要创建类似的 Jupyter 配置文件，请运行：

```
jupyter notebook --generate-config
```

这会将默认配置文件写入主目录中的`.jupyter/jupyter_notebook_config.py`目录。根据你的需要编辑此文件后，你可以将其重命名为不同的文件，例如：

```
$ mv ~/.jupyter/jupyter_notebook_config.py ~/.jupyter/my_custom_config.py
```

启动 Jupyter 时，你可以添加`--config`参数：

```
jupyter notebook --config=~/.jupyter/my_custom_config.py
```

## B.8 结论

当你在本书中学习代码示例并提升作为 Python 程序员的技能时，我鼓励你继续了解 IPython 和 Jupyter 生态系统。由于这些项目旨在提高用户生产力，你可能会发现一些工具，使你能够比单独使用 Python 语言及其计算库更轻松地完成工作。

你还可以在[nbviewer 网站](https://nbviewer.jupyter.org)上找到大量有趣的 Jupyter 笔记本。

^(1) 由于模块或包可能在特定程序的许多不同地方被导入，Python 会在第一次导入时缓存模块的代码，而不是每次都在模块中执行代码。否则，模块化和良好的代码组织可能会导致应用程序效率低下。

# 索引

## 符号

*   `!`（感叹号）用于 shell 命令，与操作系统交互

*   `!=`（不等于），二元运算符和比较

*   `"`（双引号）

    *   多行字符串，字符串

    *   声明的字符串字面量，字符串

*   `#`（井号）用于注释，注释

*   `$`（美元符号）用于 shell 环境，Shell 命令和别名

*   `%`（百分号）

    *   日期时间格式化，字符串和日期时间之间的转换

    *   IPython 魔法命令，关于魔法命令-关于魔法命令

        *   `%bookmark`，目录书签系统

        *   `Ctrl-C`中断运行代码，中断运行代码

        *   `%debug`，交互式调试器-使用调试器的其他方式

        *   从剪贴板执行代码，从剪贴板执行代码

        *   `%lprun`，逐行分析函数-逐行分析函数

        *   操作系统命令，与操作系统交互

        *   `%prun`，基本分析：%prun 和 %run -p-基本分析：%prun 和 %run -p

        *   `%run`，Python 解释器，%run 命令

        *   `%run -p`，基本分析：%prun 和 %run -p-基本分析：%prun 和 %run -p

        *   `%time` 和 `%timeit`，计时代码：%time 和 %timeit-计时代码：%time 和 %timeit

*   `&`（与号）

    *   AND，二元运算符和比较

        *   NumPy ndarrays，布尔索引

    *   两个集合的交集，集合

*   `'`（单引号）

    *   多行字符串，字符串

    *   声明的字符串字面量，字符串

*   `()`（圆括号）

    *   调用函数和对象方法，函数和对象方法调用

    *   开区间（排他），离散化和分箱

    *   在结果上调用方法，检测和过滤异常值

    *   元组，元组-元组方法

        *   异常类型的元组，错误和异常处理

*   `*`（星号）

    *   乘法，二元运算符和比较

        *   整数乘以元组，元组

        *   二维数组，线性代数

    *   IPython 中的命名空间搜索，内省

    *   幂运算，二元运算符和比较

    *   元组中的剩余部分，解包元组

*   `+`（加号）运算符，二元运算符和比较

    *   字符串相加，字符串

    *   列表，连接和组合列表

    *   Patsy 公式，使用 Patsy 创建模型描述

        *   `I()`包装器用于加法，Patsy 公式中的数据转换

    *   `timedelta`类型，日期和时间

    *   元组连接，元组

*   `-`（减号）运算符，二元运算符和比较

    *   集合，集合

    *   `timedelta`类型，日期和时间





## 符号

*   `/`（斜杠）除法运算符，二元运算符与比较

    *   `floor`（`//`），数值类型

*   `:`（冒号）

    *   数组反向返回，更多关于排序

    *   代码块，缩进，而非花括号

    *   字典，字典

*   `;`（分号）用于多条语句，缩进，而非花括号

*   `<`（小于）运算符，二元运算符与比较

    *   集合元素，集合

*   `=`（等号）

    *   测试相等性，二元运算符与比较

    *   变量赋值，变量与参数传递

        *   解包元组，解包元组

*   `>`（大于）运算符，二元运算符与比较

    *   集合元素，集合

*   `?`（问号）

    *   IPython 中的命名空间搜索，内省

    *   IPython 中的对象内省，内省

*   `@`（艾特）中缀运算符，转置数组与交换轴

*   `[ ]`（方括号）

    *   数组反向返回，更多关于排序

        *   （另见数组）

    *   闭区间（包含端点），离散化与分箱

    *   列表定义，列表

        *   列表切片，切片

    *   `loc` 和 `iloc` 运算符，索引、选择与过滤，索引、选择与过滤

    *   序列索引，索引、选择与过滤

    *   字符串元素索引，pandas 中的字符串函数

    *   字符串切片，pandas 中的字符串函数

    *   元组元素，元组

*   `\`（反斜杠）字符串中的转义，字符串

*   `\n`（换行符）计数，字符串

*   `^`（脱字符）运算符，二元运算符与比较

    *   集合间的对称差，集合

*   `_`（下划线）

    *   带有尾随下划线的数据类型，NumPy 数据类型层次结构

    *   Tab 补全与，Tab 补全

    *   不需要的变量，解包元组

*   `{ }`（花括号）

    *   被其包围的代码块，缩进，而非花括号

    *   字典，字典

    *   格式化字符串，字符串

    *   集合，集合

*   `|`（竖线）

    *   或，二元运算符与比较

        *   NumPy ndarrays，布尔索引

    *   两个集合的并集，集合

*   `~`（波浪号）作为 NumPy 取反运算符，布尔索引

#### A

*   `accumulate()`（NumPy ufunc），ufunc 实例方法

*   `add()`（NumPy ufunc），通用函数：快速逐元素数组函数

*   `add()`（集合），集合

*   加法（参见加号（`+`）运算符）

*   `add_constant()`（statsmodels），估计线性模型

*   `add_subplot()`（matplotlib），图形与子图

    *   返回的 `AxesSubplot` 对象，图形与子图

*   `aggregate()` 或 `agg()`，数据聚合，分组转换与“展开的”GroupBy

*   数据聚合，数据聚合

    *   关于，数据聚合与分组操作

    *   `agg()`，数据聚合，分组转换与“展开的”GroupBy

    *   按列聚合，按列与多函数应用

    *   `describe()`，数据聚合，Apply：通用的拆分-应用-合并

    *   降采样，降采样-开高低收（OHLC）重采样

    *   `groupby()` 方法，数据聚合

        *   （另见分组操作）

        *   分组操作示例，如何思考分组操作

    *   索引 GroupBy 对象，选择一列或多列子集

    *   移动窗口函数，移动窗口函数-用户自定义移动窗口函数

    *   多函数，按列与多函数应用

    *   NumPy 数组方法，数学与统计方法

    *   开高低收重采样，开高低收（OHLC）重采样

    *   性能与，数据聚合

    *   聚合函数的性能，分组转换与“展开的”GroupBy

    *   透视表，透视表与交叉表

        *   关于，透视表与交叉表

        *   交叉表，交叉表：Crosstab

        *   层级索引，层级索引

    *   返回时不带行索引，返回不带行索引的聚合数据

    *   上采样，上采样与插值

*   `%alias` 命令，Shell 命令与别名

*   Altair 用于可视化，其他 Python 可视化工具

*   和号（`&`）

    *   与，二元运算符与比较

    *   两个集合的交集，集合

    *   NumPy ndarrays，布尔索引

*   频率中的锚定偏移量，频率与日期偏移量

    *   使用偏移量移动日期，使用偏移量移动日期

*   `annotate()`（matplotlib），注释与在子图上绘图

*   匿名（lambda）函数，匿名（Lambda）函数

*   Apache Parquet

    *   `read_parquet()`，二进制数据格式

    *   用于处理数据的远程服务器，使用 HDF5 格式

*   API

    *   导入，导入

        *   （另见模块）

    *   matplotlib 入门，matplotlib API 简介-matplotlib 配置

    *   Web API 交互，与 Web API 交互-与 Web API 交互





#### A

*   `apply()` (GroupBy), Apply：通用的拆分-应用-合并

*   `apply()` (移动窗口函数), 用户自定义移动窗口函数

*   `arange()` (NumPy), NumPy 基础：数组与向量化计算, 创建 ndarray

*   `argsort()` (NumPy), 间接排序：argsort 与 lexsort

*   `array()` (NumPy), 创建 ndarray

*   数组

    *   聚合定义, 数据聚合

        *   (另请参阅 数据聚合)

    *   关联数组, 字典

        *   (另请参阅 字典)

    *   日期, 字符串与日期时间之间的转换

    *   移动窗口函数, 移动窗口函数-用户自定义移动窗口函数

        *   二元, 二元移动窗口函数

        *   扩展窗口均值, 移动窗口函数

        *   指数加权函数, 指数加权函数

        *   滚动运算符, 移动窗口函数, 移动窗口函数

        *   用户自定义, 用户自定义移动窗口函数

    *   NumPy ndarray, NumPy ndarray：一个多维数组对象

        *   (另请参阅 ndarray)

    *   pandas Series, pandas, Series

        *   (另请参阅 Series)

    *   `PandasArray`, Series

    *   从数组创建的`PeriodIndex`, 从数组创建 PeriodIndex

    *   ndarray 的步进信息, ndarray 对象内部

    *   结构化 ndarray, 结构化与记录数组

        *   (另请参阅 结构化 ndarray)

*   `asfreq()`, 周期频率转换, 上采样与插值

*   关联数组, 字典

    *   (另请参阅 字典)

*   星号 (`*`)

    *   乘法, 二元运算符与比较

        *   整数乘以元组, 元组

        *   二维数组, 线性代数

    *   IPython 中的命名空间搜索, 内省

    *   幂运算, 二元运算符与比较

    *   元组中的剩余元素, 解包元组

*   扩展数据类型的`astype()`, 扩展数据类型, pandas 中的分类扩展类型

*   `at` (`@`) 中缀运算符, 转置数组与交换轴

*   Python 对象的属性, 属性与方法

*   `AxesSubplot`对象, 图形与子图

#### B

*   美国婴儿姓名数据集, 美国婴儿姓名 1880–2010-变成女孩名的男孩名（反之亦然）

    *   命名趋势分析, 分析命名趋势-变成女孩名的男孩名（反之亦然）

        *   性别与命名, 变成女孩名的男孩名（反之亦然）

        *   多样性增长, 衡量命名多样性的增长

        *   末字母革命, “末字母”革命

*   字符串中的反斜杠 (`\`) 转义, 字符串

*   用于 shell 命令的感叹号 (`!`), 与操作系统交互

*   条形图

    *   pandas, 条形图-条形图

    *   seaborn, 条形图

    *   用于条形图的`value_counts()`, 条形图

*   `barplot()` (seaborn), 条形图

*   基础频率, 频率与日期偏移

*   Beazley, David, Python 语言基础、IPython 与 Jupyter Notebooks

*   二进制数据格式

    *   关于非 pickle 格式, 二进制数据格式

    *   HDF5 格式, 使用 HDF5 格式-使用 HDF5 格式, HDF5 与其他数组存储选项

    *   Microsoft Excel 文件, 读取 Microsoft Excel 文件

    *   保存的 ndarray, 数组的文件输入与输出

        *   内存映射文件, 内存映射文件

    *   Parquet (Apache)

        *   `read_parquet()`, 二进制数据格式

        *   用于处理数据的远程服务器, 使用 HDF5 格式

    *   pickle 格式, 二进制数据格式

        *   注意事项, 二进制数据格式

    *   保存到文件的绘图, 将绘图保存到文件

*   Python 的二元运算符, 二元运算符与比较

*   二元 ufunc, 通用函数：快速的逐元素数组函数

    *   方法, 通用函数：快速的逐元素数组函数, ufunc 实例方法-ufunc 实例方法

*   变量绑定, 变量与参数传递

*   数据分箱, 离散化与分箱, 分位数与桶分析-分位数与桶分析, numpy.searchsorted：在有序数组中查找元素

*   带有.gov 或.mil 域名的 Bitly 链接数据集, 来自 1.USA.gov 的 Bitly 数据-使用 pandas 统计时区

    *   在 Python 中统计时区, 在纯 Python 中统计时区

    *   使用 pandas 统计时区, 使用 pandas 统计时区-使用 pandas 统计时区

*   用于可视化的 Bokeh, 其他 Python 可视化工具

*   书籍网站, 安装与设置, 示例数据

*   `%bookmark`命令, 目录书签系统

*   `bool`标量类型, 标量类型, 布尔值

    *   类型转换, 类型转换

*   `BooleanDtype`扩展数据类型, 扩展数据类型

*   箱线图, 分面网格与分类数据

*   花括号 (参见 curly braces)

*   方括号 (参见 square brackets)

*   `break`关键字

    *   for 循环, for 循环

    *   while 循环, while 循环





*   代码中的断点，使用调试器的其他方法

*   广播，广播-通过广播设置数组值

    *   关于，NumPy 数组的算术运算，DataFrame 与 Series 之间的运算

        *   性能提示，性能提示

    *   广播规则，广播

    *   跨其他轴广播，跨其他轴广播

    *   通过广播设置数组值，通过广播设置数组值

*   `build_design_matrices()` (Patsy)，Patsy 公式中的数据转换

*   字节标量类型，标量类型，字节与 Unicode

#### C

*   C/C#/C++ 语言

    *   关于遗留库，Python 作为胶水语言

    *   HDF5 C 库，使用 HDF5 格式

    *   NumPy 数组，NumPy，NumPy 基础：数组与向量化计算，ndarray 的数据类型

    *   性能提示，性能提示

        *   使用 Cython 获得类 C 性能，性能提示

*   牌组抽牌示例，示例：随机抽样与排列

*   脱字符 (`^`) 运算符，二元运算符与比较

    *   集合间的对称差，集合

*   变量的类型转换与强制转换，动态引用，强类型

*   `cat` (Unix) 将文件打印到屏幕，读写文本格式数据，将数据写入文本格式

*   分类数据

    *   任何不可变数据类型，pandas 中的分类扩展类型

    *   背景，背景与动机

        *   类别编码，背景与动机

    *   分类扩展数据类型，pandas 中的分类扩展类型

        *   `cut()` 和 `groupby()`，分位数与分箱分析-分位数与分箱分析

        *   对非数值列建模，pandas 与模型代码的接口

        *   将序列转换为，pandas 中的分类扩展类型

    *   使用分类数据进行计算，使用分类数据进行计算

        *   使用分类数据提升性能，使用分类数据提升性能

    *   `dict()` 用于编码和类别映射，pandas 中的分类扩展类型

    *   有意义的顺序，pandas 中的分类扩展类型

    *   方法，分类方法-为建模创建虚拟变量

    *   Patsy 公式，分类数据与 Patsy-分类数据与 Patsy

    *   使用分面网格可视化，分面网格与分类数据-分面网格与分类数据

*   分类扩展数据类型，pandas 中的分类扩展类型

    *   使用分类数据进行计算，使用分类数据进行计算

        *   使用分类数据提升性能，使用分类数据提升性能

    *   `cut()` 和 `groupby()`，分位数与分箱分析-分位数与分箱分析

    *   对非数值列建模，pandas 与模型代码的接口

    *   将序列转换为，pandas 中的分类扩展类型

*   `CategoricalDtype` 扩展数据类型，扩展数据类型

*   `catplot()` (seaborn)，分面网格与分类数据

*   `center()` (Patsy)，Patsy 公式中的数据转换

*   `chain()` (itertools)，itertools 模块

*   `Circle()` (matplotlib)，在子图上添加注释和绘图

*   集合的 `clear()` 方法，集合

*   执行剪贴板中的代码，执行剪贴板中的代码

*   `close()` 打开的文件，文件与操作系统

*   `closed` 属性，文件与操作系统

*   集合

    *   内置序列函数，内置序列函数

    *   字典，字典-有效的字典键类型

    *   列表推导式，列表、集合和字典推导式

    *   集合，集合-集合

*   冒号 (`:`)

    *   以相反顺序返回数组，更多关于排序

    *   代码块，使用缩进，而非花括号

    *   字典，字典

*   `plot()` 的颜色，颜色、标记和线型

*   `combinations()` (itertools)，itertools 模块

*   `combine_first()`，合并重叠数据

*   IPython 的命令历史，使用命令历史-输入和输出变量

    *   输入和输出变量，输入和输出变量

    *   搜索和重用，搜索和重用命令历史

*   以井号 (`#`) 开头的注释，注释

*   列表、集合、字典的推导式，列表、集合和字典推导式

    *   嵌套，嵌套列表推导式

*   `concat()` (pandas)，沿轴连接-沿轴连接

*   `concatenate()` 用于 ndarray，沿轴连接，连接与拆分数组

    *   `r_` 和 `c_` 对象，堆叠辅助工具：r_ 和 c_

*   conda

    *   关于 Miniconda，安装与设置

        *   （另请参阅 Miniconda）

    *   `activate` 激活环境，安装必要的包

    *   `create` 创建新环境，安装必要的包

    *   `install`，安装必要的包

        *   必要的包，安装必要的包

        *   推荐使用而非 pip，安装必要的包

    *   更新包，安装必要的包

*   IPython 的配置，配置文件与配置





#### C

*   `Jupyter`笔记本的配置，配置文件与配置

*   控制台输出到变量，Shell 命令与别名

*   连续内存的重要性，连续内存的重要性

*   `for`循环中的`continue`关键字，for 循环

*   Python 中的控制流，控制流-range

    *   NumPy 数组向量化版本，将条件逻辑表示为数组操作

*   `corr()`，相关性与协方差，示例：分组加权平均值与相关性，二元移动窗口函数

*   pandas 中的相关性和协方差，相关性与协方差-相关性与协方差

    *   二元移动窗口函数，二元移动窗口函数

    *   分组加权平均值和相关性，示例：分组加权平均值与相关性-示例：分组加权平均值与相关性

*   `count()`

    *   多行字符串中的换行符，字符串

    *   分组中的非空值，如何思考分组操作

    *   子字符串出现次数，Python 内置字符串对象方法

    *   元组方法，元组方法

*   `cov()`，相关性与协方差

*   pandas 中的协方差和相关性，相关性与协方差-相关性与协方差

*   `cProfile`模块，基础性能分析：%prun 和 %run -p-基础性能分析：%prun 和 %run -p

*   模型训练中的交叉验证，scikit-learn 简介

*   `crosstab()`，交叉表：crosstab

    *   通过其创建频率表，柱状图

*   `cross_val_score()` (scikit-learn)，scikit-learn 简介

*   CSV（逗号分隔值）文件

    *   读取 CSV 文件

        *   关于 Python 文件，itertools 模块

        *   定义格式和分隔符，处理其他分隔符格式

        *   其他分隔符格式，处理其他分隔符格式

        *   分块读取，分块读取文本文件

        *   `read_csv()`，读写文本格式数据-读写文本格式数据

        *   `read_csv()`参数，读写文本格式数据

    *   写入 CSV 文件，将数据写入文本格式

        *   其他分隔符格式，处理其他分隔符格式

*   `csv`模块

    *   `Dialect`，处理其他分隔符格式

        *   选项可能性图表，处理其他分隔符格式

    *   导入，处理其他分隔符格式

    *   使用单字符分隔符打开文件，处理其他分隔符格式

*   `Ctrl-C`中断运行中的代码，中断运行中的代码

*   `Ctrl-D`退出 Python shell，GNU/Linux，Python 解释器

*   花括号（`{ }`）

    *   被其包围的代码块，缩进，而非花括号

    *   字典，字典

    *   格式化字符串，字符串

    *   集合，集合

*   `cut()`将数据划分为区间，离散化与分箱

    *   与`groupby()`一起使用，分位数与分箱分析-分位数与分箱分析

    *   `qcut()`按分位数划分，离散化与分箱

*   使用`Cython`获得 C 语言般的性能，性能提示

#### D

*   数据

    *   关于结构化数据，什么样的数据？

    *   聚合（参见数据聚合）

    *   数组（参见数组）

    *   合并和连接数据集

        *   概述，合并与连接数据集

        *   重叠合并，合并重叠数据

        *   沿轴连接，沿轴连接-沿轴连接

        *   连接，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接

        *   索引中的合并键，按索引合并-按索引合并

    *   GitHub 上的数据集，示例数据

        *   zip 文件，示例数据

    *   字典，字典-有效的字典键类型

    *   示例数据集

        *   概述，数据分析示例

        *   Bitly 链接（.gov 或.mil），来自 1.USA.gov 的 Bitly 数据-使用 pandas 统计时区

        *   联邦选举委员会（2012），2012 年联邦选举委员会数据库-按州统计的捐款情况

        *   MovieLens，MovieLens 1M 数据集-衡量评分分歧

        *   美国婴儿姓名，1880–2010 年美国婴儿姓名-从男孩名变为女孩名（反之亦然）

        *   USDA 食品数据库，USDA 食品数据库-USDA 食品数据库

    *   建模中的特征工程，pandas 与模型代码之间的接口

    *   Kaggle 竞赛数据集，scikit-learn 简介

    *   列表，列表-切片

    *   加载，数据加载、存储与文件格式

        *   （另见从文件读取数据）

    *   缺失数据（参见缺失数据）

    *   准备（参见数据准备）

    *   值的重复实例，背景与动机

        *   （另见分类数据）

    *   重塑和透视

        *   用于其的层次化索引，层次化索引，使用层次化索引重塑-使用层次化索引重塑

        *   将长格式透视为宽格式，将“长”格式透视为“宽”格式-将“长”格式透视为“宽”格式

        *   将宽格式透视为长格式，将“宽”格式透视为“长”格式-将“宽”格式透视为“长”格式





## 标量
*   标量类型-日期和时间
    *   类型转换，类型转换

## 内置序列函数
*   内置序列函数

## 集合
*   集合-集合

## 时间位移
*   数据位移（前移和后移）-使用偏移量移动日期

## 时间序列
*   时间序列
    *   （另见时间序列）

### 元组
*   元组-元组方法

## 变量作为对象
*   变量和参数传递
    *   动态引用，强类型，动态引用，强类型

## 数据分析
*   关于 Python，为什么选择 Python 进行数据分析？
    *   缺点，为什么不用 Python？
*   关于本书，本书内容是什么？
*   分类数据背景，背景与动机
    *   （另见分类数据）
*   邮件列表，社区与会议
*   示例数据集
    *   关于，数据分析示例
    *   Bitly 链接（.gov 或.mil），来自 1.USA.gov 的 Bitly 数据-使用 pandas 统计时区
    *   联邦选举委员会（2012 年），2012 年联邦选举委员会数据库-按州统计的捐款情况
    *   MovieLens，MovieLens 1M 数据集-衡量评分分歧
    *   美国婴儿姓名，美国婴儿姓名 1880–2010-从男孩名变为女孩名（反之亦然）
    *   USDA 食品数据库，USDA 食品数据库-USDA 食品数据库

## 数据加载
*   数据加载、存储和文件格式
    *   （另见从文件读取数据）

## 数据准备
*   关于，数据清洗与准备
*   分类数据
    *   背景，背景与动机
    *   分类扩展数据类型，pandas 中的分类扩展类型
    *   使用分类数据进行计算，使用分类数据进行计算
    *   有意义的顺序，pandas 中的分类扩展类型
    *   方法，分类方法-为建模创建虚拟变量
    *   使用分类数据提升性能，使用分类数据获得更好的性能
*   合并和连接数据集
    *   关于，合并和连接数据集
    *   使用重叠合并，使用重叠合并数据
    *   沿轴连接，沿轴连接-沿轴连接
    *   连接，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接
    *   索引中的合并键，按索引合并-按索引合并
*   数据转换
    *   定义聚合，数据聚合
        *   （另见数据聚合）
    *   轴索引`map()`，重命名轴索引
    *   将分类变量转换为虚拟矩阵，计算指示符/虚拟变量
    *   离散化和分箱，离散化和分箱，分位数和分箱分析-分位数和分箱分析，numpy.searchsorted：在有序数组中查找元素
    *   移除重复值，移除重复值
    *   映射或函数转换，使用函数或映射转换数据
    *   异常值检测和过滤，检测和过滤异常值
    *   置换，置换和随机采样
    *   随机采样，置换和随机采样
    *   替换值，替换值
*   扩展数据类型，扩展数据类型，pandas 中的字符串函数
*   缺失数据，处理缺失数据
    *   （另见缺失数据）
*   重塑和透视
    *   使用层次化索引，层次化索引，使用层次化索引重塑-使用层次化索引重塑
    *   将长格式透视为宽格式，将“长”格式透视为“宽”格式-将“长”格式透视为“宽”格式
    *   将宽格式透视为长格式，将“宽”格式透视为“长”格式-将“宽”格式透视为“长”格式
*   字符串操作
    *   内置字符串对象方法，Python 内置字符串对象方法
    *   正则表达式，正则表达式-正则表达式
    *   pandas 中的字符串函数，pandas 中的字符串函数-pandas 中的字符串函数

## 从零开始的数据科学：Python 的第一性原理（Grus）
*   结论

## 数据类型
*   关于 NumPy，ndarray 的数据类型
*   DataFrame `to_numpy()`，DataFrame
*   日期和时间，日期和时间数据类型与工具
*   `dtype`属性，NumPy ndarray：多维数组对象，创建 ndarray，ndarray 的数据类型-ndarray 的数据类型，ndarray 对象内部
*   扩展数据类型，扩展数据类型，pandas 中的字符串函数
*   用于缺失数据的`NaN`，处理缺失数据
*   NumPy ndarray，创建 ndarray，ndarray 的数据类型-ndarray 的数据类型，ndarray 对象内部
    *   数据类型层次结构，NumPy 数据类型层次结构
    *   类型转换，ndarray 的数据类型
    *   `ValueError`，ndarray 的数据类型
*   结构化 ndarray，结构化和记录数组
    *   （另见结构化 ndarray）





*   时间与日期，日期与时间数据类型和工具
*   名称中的尾随下划线，NumPy 数据类型层次结构
*   类型转换，类型转换
    *   NumPy ndarrays，ndarray 的数据类型
*   读取文本数据时的类型推断，读写文本格式数据
*   数据库交互，与数据库交互-与数据库交互
*   DataFrames (pandas)，DataFrame-DataFrame
    *   关于，pandas，pandas
    *   `apply()` 函数，函数应用与映射
    *   用于逐元素函数的 `applymap()`，函数应用与映射
    *   算术运算，算术运算与数据对齐
        *   使用填充值，使用填充值的算术方法
    *   算术方法图表，使用填充值的算术方法
    *   与 Series 的算术运算，DataFrame 与 Series 之间的运算
    *   具有重复标签的轴索引，具有重复标签的轴索引
    *   来自列的分类数据，pandas 中的分类扩展类型
    *   链式索引的陷阱，链式索引的陷阱
    *   作为 Series 检索的列，DataFrame
    *   沿轴连接，沿轴连接-沿轴连接
    *   构造，DataFrame
        *   可能的数据输入图表，DataFrame
    *   从轴上删除条目，从轴上删除条目
    *   删除重复行，删除重复值
    *   `get()` HTTP 请求数据，与 Web API 交互
    *   `get_dummies()`，计算指示变量/虚拟变量
    *   HDF5 二进制数据格式，使用 HDF5 格式
    *   `head()` 和 `tail()`，DataFrame
    *   层次化索引，DataFrame，层次化索引
        *   使用列进行索引，使用 DataFrame 的列进行索引
        *   重新排列和排序层级，重新排列和排序层级
        *   重塑数据，层次化索引，使用层次化索引重塑-使用层次化索引重塑
        *   按层级汇总统计，按层级汇总统计
    *   导入到本地命名空间，pandas 入门
    *   Index 对象，Index 对象
        *   使用 `map()` 转换数据，重命名轴索引
    *   行和列的索引，DataFrame
        *   层次化索引，DataFrame
    *   索引选项图表，使用 loc 和 iloc 在 DataFrame 上进行选择
    *   整数索引的陷阱，整数索引的陷阱
    *   JSON 数据的读写，JSON 数据
    *   Jupyter notebook 中的显示，DataFrame
    *   缺失数据
        *   使用 `dropna()` 过滤，过滤缺失数据-过滤缺失数据
        *   使用 `fillna()` 填充，填充缺失数据-填充缺失数据
    *   NumPy ufuncs 与，函数应用与映射
    *   具有不同索引的对象，算术运算与数据对齐
    *   异常值检测与过滤，检测和过滤异常值
    *   排序，排序与排名
    *   从文件读取数据（参见从文件读取数据）
    *   重新索引，重新索引
    *   使用 `loc` 和 `iloc` 进行选择，使用 loc 和 iloc 在 DataFrame 上进行选择
        *   行检索，DataFrame
    *   排序，排序与排名
    *   SQL 查询结果导入，与数据库交互-与数据库交互
    *   统计方法
        *   相关性与协方差，相关性与协方差-相关性与协方差
        *   汇总统计，汇总与计算描述性统计-汇总与计算描述性统计
        *   按层级汇总统计，按层级汇总统计
    *   `to_numpy()`，DataFrame
    *   唯一值及其他集合逻辑，唯一值、值计数和成员资格-唯一值、值计数和成员资格
    *   将数据写入文件（参见将数据写入文件）
*   日期偏移量，频率与日期偏移量
    *   时期，时期与时期算术运算
*   日期类型，日期与时间-日期与时间，日期与时间数据类型和工具
*   `datetime` 模块，日期与时间-日期与时间，日期与时间数据类型和工具
*   `datetime` 类型，日期与时间-日期与时间，日期与时间数据类型和工具
    *   字符串与 datetime 之间的转换，字符串与 datetime 之间的转换-字符串与 datetime 之间的转换
    *   格式化为字符串，日期与时间，字符串与 datetime 之间的转换-字符串与 datetime 之间的转换
    *   不可变性，日期与时间
    *   解析 ISO 8601 格式，字符串与 datetime 之间的转换
    *   区域特定的格式化选项，字符串与 datetime 之间的转换
    *   使用偏移量移动日期，使用偏移量移动日期
    *   时间序列基础，时间序列基础
*   `DatetimeIndex`，时间序列基础
*   `DatetimeTZDtype` 扩展数据类型，扩展数据类型
*   `date_range()`，生成日期范围
    *   normalize 选项，生成日期范围




*   `%debug` 命令，交互式调试器-使用调试器的其他方式

*   `debug()` 调用调试器，使用调试器的其他方式

*   IPython 中的 `debugger`，交互式调试器-使用调试器的其他方式

    *   命令图表，交互式调试器

*   扑克牌随机抽样示例，示例：随机抽样与排列

*   `def` 声明函数，函数

*   分隔文本字段的分隔符

    *   读取 CSV 文件，读写文本格式数据

    *   读取其他分隔符格式，处理其他分隔符格式

    *   写入 CSV 文件，将数据写入文本格式

    *   写入其他分隔符格式，处理其他分隔符格式

*   密度图和直方图，直方图与密度图-直方图与密度图

*   聚合数据中的 `describe()`，数据聚合，应用：通用的拆分-应用-合并

*   使用 pandas 进行描述性统计，汇总和计算描述性统计-汇总和计算描述性统计

*   Patsy 的 `DesignMatrix` 实例，使用 Patsy 创建模型描述

*   开发环境，集成开发环境与文本编辑器

    *   （另请参阅软件开发工具）

*   `dict()`，从序列创建字典

    *   分类数据，pandas 中的分类扩展类型

*   字典（`dict`），字典-有效的字典键类型

    *   DataFrame 作为 Series 的字典，DataFrame

        *   构造 DataFrame，DataFrame

    *   `defaultdict()`，默认值

    *   字典推导式，列表、集合和字典推导式

        *   从分隔符文件读取数据，处理其他分隔符格式

    *   `get()` HTTP 请求数据，与 Web API 交互

    *   键不存在时 `get()` 与 `pop()` 的比较，默认值

    *   通过字典进行分组，使用字典和 Series 进行分组

    *   HDF5 二进制数据格式，使用 HDF5 格式

    *   `keys()` 和 `values()`，字典

    *   合并，字典

    *   pandas Series 作为字典，Series

        *   Series 与字典的相互转换，Series

    *   序列转换为字典，从序列创建字典

    *   `setdefault()`，默认值

    *   有效的键类型，有效的字典键类型

*   集合的 `difference()`，集合

    *   DataFrame 方法，索引对象

*   集合的 `difference_update()`，集合

*   维度表，背景与动机

*   除法

    *   除法运算符（`/`），二元运算符与比较

    *   整除（`//`），二元运算符与比较，数值类型

    *   整数除法，数值类型

*   `dmatrices()` (Patsy)，使用 Patsy 创建模型描述

*   在线文档

    *   IPython，Tab 补全

    *   pandas，时间序列

    *   Python

        *   格式化字符串，字符串

        *   itertools 函数，itertools 模块

*   Shell 环境中的美元符号（`$`），Shell 命令与别名

*   `dot()` (NumPy) 用于矩阵乘法，线性代数

*   双引号（`"`）

    *   多行字符串，字符串

    *   声明的字符串字面量，字符串

*   降采样，重采样与频率转换，降采样-开高低收（OHLC）重采样

    *   目标周期作为子周期，使用周期进行重采样

*   `dropna()` 过滤缺失数据，处理缺失数据-过滤缺失数据

*   `drop_duplicates()` 用于 DataFrame 行，移除重复项

*   DST（夏令时），时区处理，使用时区感知的时间戳对象进行操作

*   `dtype` 属性，NumPy ndarray：多维数组对象，创建 ndarray，ndarray 的数据类型-ndarray 的数据类型，ndarray 对象内部

*   对象的鸭子类型，鸭子类型

*   `duplicated()` 用于 DataFrame 行，移除重复项

*   从数据中移除重复项，移除重复项

### E

*   Effective Python (Slatkin)，Python 语言基础、IPython 和 Jupyter Notebooks

*   经过时间，时间序列

*   `else`、`if`、`elif`，if、elif 和 else

    *   NumPy 数组向量化版本，将条件逻辑表达为数组操作

*   与数据相关的 Python 邮件列表，社区与会议

*   文件编码

    *   encoding 属性，文件与操作系统

    *   `open()`，文件与操作系统

        *   在编码之间转换，文件中的字节与 Unicode

*   字符串编码，字节与 Unicode

*   行尾（EOL）标记，文件与操作系统

*   `enumerate()`，enumerate

*   等号（`=`）

    *   集合更新方法，集合

    *   相等性测试，二元运算符与比较

    *   变量赋值，变量与参数传递

        *   解包元组，解包元组

*   错误与异常处理，错误与异常处理-IPython 中的异常

    *   `AssertionError` 与调试器，交互式调试器-使用调试器的其他方式




#### 广播
*   沿其他轴进行广播

#### IPython 中的调试器
*   交互式调试器

#### 整数索引
*   整数索引的陷阱

#### IPython 异常
*   IPython 中的异常

#### 周期与重采样
*   使用周期进行重采样

#### 用于 HTTP 错误的 raise_for_status()
*   与 Web API 交互

#### SettingWithCopyWarning
*   链式索引的陷阱

#### 子串查找 find() 与索引 index()
*   Python 内置字符串对象方法

#### 时区感知数据与朴素数据
*   不同时区之间的操作

#### try/except 代码块
*   错误与异常处理

#### NumPy 类型转换中的 ValueError
*   ndarray 的数据类型

#### 用于指数加权移动函数的 ewm()
*   指数加权函数

#### 示例数据集
*   关于，数据分析示例
*   带有 .gov 或 .mil 的 Bitly 链接，来自 1USA.gov 的 Bitly 数据-使用 pandas 统计时区
*   联邦选举委员会（2012），2012 年联邦选举委员会数据库-按州统计的捐款数据
*   MovieLens，MovieLens 1M 数据集-衡量评分分歧
*   美国婴儿姓名，1880–2010 年美国婴儿姓名-从男孩名变为女孩名（反之亦然）

#### ExcelFile 类 (pandas)
*   读取 Microsoft Excel 文件

#### 异常（参见错误与异常处理）

#### 用于 shell 命令的感叹号 (!)
*   与操作系统交互

#### 从剪贴板执行代码
*   从剪贴板执行代码

#### 测量执行时间
*   代码计时：%time 和 %timeit-代码计时：%time 和 %timeit

#### 用于退出 Python shell 的 exit()
*   Python 解释器
*   GNU/Linux，GNU/Linux
*   macOS，macOS 上的 Miniconda
*   Windows，Windows 上的 Miniconda

#### exp() (NumPy 通用函数)
*   通用函数：快速的逐元素数组函数

#### 移动窗口函数中的 expanding()
*   移动窗口函数

#### 实验性时间序列
*   时间序列

#### 导出数据（参见将数据写入文件）

#### 扩展数据类型
*   扩展数据类型，pandas 中的字符串函数
*   `astype()`，扩展数据类型，pandas 中的分类扩展类型

#### 从字符串中提取正则表达式 extract()
*   pandas 中的字符串函数

### F

#### f-字符串
*   字符串

#### 分面网格
*   分面网格与分类数据-分面网格与分类数据

#### False
*   布尔值

#### 使用 NumPy ndarray 进行花式索引
*   花式索引-花式索引
*   `take()` 和 `put()`，花式索引等效方法：take 和 put

#### 建模中的特征工程
*   pandas 与模型代码之间的接口

#### 联邦选举委员会数据集
*   2012 年联邦选举委员会数据库-按州统计的捐款数据
*   捐款金额分桶，捐款金额分桶-捐款金额分桶
*   按职业和雇主统计的捐款，按职业和雇主统计的捐款数据-按职业和雇主统计的捐款数据
*   按州统计的捐款，按州统计的捐款数据

#### figure() (matplotlib)
*   图形与子图
*   `add_subplot()` (matplotlib)，图形与子图
    *   返回的 `AxesSubplot` 对象，图形与子图
*   `savefig()`，将图形保存到文件

#### Python 中的文件
*   文件与操作系统-文件中的字节与 Unicode
*   二进制数据格式
    *   关于非 pickle 格式，二进制数据格式
    *   HDF5 格式，使用 HDF5 格式-使用 HDF5 格式，HDF5 与其他数组存储选项
    *   内存映射文件，内存映射文件
    *   Microsoft Excel 文件，读取 Microsoft Excel 文件
    *   保存的 ndarray，数组的文件输入与输出
    *   Parquet (Apache)，二进制数据格式，使用 HDF5 格式
    *   pickle 格式，二进制数据格式
    *   pickle 格式注意事项，二进制数据格式
    *   保存到文件的图形，将图形保存到文件
*   数据库交互，与数据库交互-与数据库交互
*   最常用的方法，文件与操作系统
*   模式，文件与操作系统
    *   二进制模式，文件中的字节与 Unicode
    *   `open()` 默认只读，文件与操作系统
    *   `open()` 只写模式，文件与操作系统
    *   文本模式默认，文件中的字节与 Unicode
*   `open()`，文件与操作系统
    *   完成后 `close()`，文件与操作系统
    *   在编码之间转换，文件中的字节与 Unicode
    *   默认只读模式，文件与操作系统
    *   读/写模式，文件与操作系统
    *   用于清理的 `with` 语句，文件与操作系统
    *   只写模式，文件与操作系统
    *   写入分隔符文件，处理其他分隔符格式
*   保存到文件的图形，将图形保存到文件
*   读取文本数据，读写文本格式数据-读写文本格式数据





#### CSV 文件
- 读写文本格式数据-读写文本格式数据
- 处理其他分隔符格式

#### JSON 数据
- JSON 数据

#### 缺失数据
- DataFrame

#### 其他分隔符格式
- 处理其他分隔符格式

#### 分块读取
- 分块读取文本文件

#### 类型推断
- 读写文本格式数据

#### XML 和 HTML
- XML 和 HTML：网络抓取

#### 写入文本数据
- **CSV 文件**：将数据写入文本格式
- **JSON 数据**：JSON 数据
- **缺失数据**：将数据写入文本格式
- **其他分隔符格式**：处理其他分隔符格式
- **列子集**：将数据写入文本格式

#### `fillna()` 填充缺失数据
- 处理缺失数据，填充缺失数据-填充缺失数据
- **参数**：填充缺失数据
- **用均值填充**：示例：用分组特定值填充缺失值-示例：用分组特定值填充缺失值
- **重采样**：上采样与插值

#### 过滤缺失数据
- 过滤缺失数据-过滤缺失数据

#### 子串中的 `find()`
- Python 内置字符串对象方法

#### 财年
- 周期频率转换
- **季度周期的财年结束**：季度周期频率

#### 固定频率时间序列
- 时间序列

#### 固定周期时间序列
- 时间序列

#### 浮点标量类型
- 标量类型
- **科学记数法**：数值类型
- **类型转换**：类型转换

#### `Float32Dtype` 扩展数据类型
- 扩展数据类型

#### `Float64Dtype` 扩展数据类型
- 扩展数据类型

#### `floor` (`//`)
- 二元运算符与比较，数值类型

#### Fluent Python (Ramalho)
- Python 语言基础、IPython 和 Jupyter Notebooks

#### `flush()` I/O 缓冲区
- 文件与操作系统

#### for 循环
- for 循环
- **改用 NumPy 数组向量化**：NumPy 基础：数组与向量化计算，NumPy 数组算术运算，基于数组的编程，基于数组的编程
- **性能提示**：性能提示

#### 字符串格式化
- 字符串
- **datetime 类型转字符串**：日期与时间
- **在线文档**：字符串
- **f-字符串**：字符串

#### FORTRAN 语言
- **关于遗留库**：Python 作为胶水语言
- **NumPy 数组**：NumPy，NumPy 基础：数组与向量化计算，ndarray 的数据类型
- **性能提示**：性能提示

#### 周期中的频率
- 周期与周期算术
- **季度周期频率**：季度周期频率
- **重采样与频率转换**：重采样与频率转换
    - **降采样**：降采样-开高低收 (OHLC) 重采样

#### 时间序列图中的频率
- 生成日期范围

#### 通过 `crosstab()` 生成频率表
- 柱状图

#### `fromfile()` (NumPy)
- 为什么使用结构化数组？

#### `frompyfunc()` (NumPy)
- 在 Python 中编写新的 ufunc

#### `from_codes()` 用于 Categorical
- pandas 中的分类扩展类型

#### 函数
- 命名空间、作用域与局部函数
- **关于**：函数
- **匿名 (lambda)**：匿名 (Lambda) 函数
- **参数**：函数与对象方法调用，函数
    - **动态引用，强类型**：动态引用，强类型
    - **函数作为**：函数是对象
    - **关键字参数**：函数
    - **`None` 作为默认值**：None
    - **位置参数**：函数
- **调用**：函数与对象方法调用
- **使用 `def` 声明**：函数
- **错误与异常处理**：错误与异常处理-IPython 中的异常
- **生成器**：生成器
    - **生成器表达式**：生成器表达式
- **通过函数分组**：使用函数分组
    - **聚合数据**：逐列与多函数应用
- **Python 对象的方法**：函数与对象方法调用，属性与方法
- **`__name__` 属性**：逐列与多函数应用
- **命名空间**：命名空间、作用域与局部函数
- **逐行性能分析**：逐行分析函数性能-逐行分析函数性能
- **通过 `frompyfunc()` 将 Python 函数引入 NumPy**：在 Python 中编写新的 ufunc
- **Python 对象**：一切皆对象，函数是对象
- **`return` 关键字可选**：函数
- **返回多个值**：返回多个值
- **使用 `yield` 代替 `return`**：生成器

#### Fundamentals of Data Visualization (Wilke)
- 其他 Python 可视化工具

### G

#### 生成器
- 生成器
- **生成器表达式**：生成器表达式





#### itertools 模块生成器集合，itertools 模块

#### reversed() 作为，reversed

#### Géron, Aurélien，结论

#### get() 用于 HTTP 请求，与 Web API 交互

#### get() 用于字符串元素，pandas 中的字符串函数

#### getattr()，属性和方法

#### getdefaultencoding() (sys 模块)，文件与操作系统

#### get_dummies()，计算指示变量/虚拟变量，pandas 与模型代码的接口

#### Gitee 用于数据集，数据分析示例

#### GitHub

*   备用站点 Gitee，数据分析示例
*   书籍材料
    *   数据集，示例数据
    *   最后一章的数据集，数据分析示例
    *   Jupyter 代码示例，IPython 和 Jupyter
*   get() HTTP 请求，与 Web API 交互

#### 全局解释器锁 (GIL)，为什么不用 Python？

#### 全局变量

*   使用注意事项，命名空间、作用域和局部函数
*   函数作用域，命名空间、作用域和局部函数

#### GNU/Linux Miniconda 安装，GNU/Linux

*   使用 exit() 或 Ctrl-D 退出 Python shell，GNU/Linux，Python 解释器

#### 大于 (>) 运算符，二元运算符和比较

*   集合元素，集合

#### 分组操作

*   概述，数据聚合与分组操作
*   交叉表，交叉表：crosstab
*   示例
    *   分组线性回归，示例：分组线性回归
    *   缺失值替换，示例：使用组特定值填充缺失值-示例：使用组特定值填充缺失值
    *   随机抽样和排列，示例：随机抽样和排列
    *   加权平均和相关性，示例：分组加权平均和相关性-示例：分组加权平均和相关性
*   隐藏分组键，隐藏分组键
*   如何思考分组操作，如何思考分组操作-按索引级别分组
    *   使用字典和 Series 进行分组，使用字典和 Series 分组
    *   使用函数进行分组，使用函数分组
    *   分组聚合示例，如何思考分组操作
    *   使用索引级别进行分组，按索引级别分组
    *   遍历分组，遍历分组
    *   排除缺失值，如何思考分组操作
    *   选择列，选择列或列子集
*   透视表，透视表和交叉表
    *   概述，透视表和交叉表
    *   交叉表，交叉表：crosstab
    *   层级索引，层级索引
*   拆分-应用-合并，如何思考分组操作，应用：通用的拆分-应用-合并
*   transform()，分组转换和“解包”的 GroupBy
*   解包的分组操作，分组转换和“解包”的 GroupBy

#### groupby() (itertools)，itertools 模块，如何思考分组操作

*   聚合图表，数据聚合
*   apply()，应用：通用的拆分-应用-合并
*   与 cut() 和 qcut() 一起使用，分位数和分箱分析-分位数和分箱分析
*   与日期偏移一起使用，使用偏移量移动日期
*   隐藏分组键，隐藏分组键
*   GroupBy 对象，如何思考分组操作
    *   使用列名进行索引，选择列或列子集
*   按键分组，分组转换和“解包”的 GroupBy
*   遍历分组，遍历分组
*   指定级别，按级别汇总统计
*   排除干扰列，如何思考分组操作
*   size()，如何思考分组操作
*   拆分-应用-合并，如何思考分组操作，应用：通用的拆分-应用-合并
*   transform()，分组转换和“解包”的 GroupBy

#### Grus, Joel，结论

#### Guido, Sarah，结论

### H

#### h5py 包用于 HDF5 文件，使用 HDF5 格式，使用 HDF5 格式，HDF5 和其他数组存储选项

#### Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (Géron)，结论

#### hasattr()，属性和方法

#### 哈希映射，字典

*   （另见字典）

#### 井号 (#) 用于注释，注释

#### 可哈希性

*   字典，有效的字典键类型
*   hash() 用于，有效的字典键类型
*   集合元素，集合

#### HDF5 二进制文件格式，使用 HDF5 格式-使用 HDF5 格式，HDF5 和其他数组存储选项

#### HDFStore()，使用 HDF5 格式

*   固定与表存储模式，使用 HDF5 格式

#### 文本数据文件中的标题行，读写文本格式数据，处理其他分隔符格式

#### 层级索引，层级索引-使用 DataFrame 的列进行索引

*   概述，层级索引
*   关于 DataFrame，DataFrame





#### 使用列进行索引
使用 DataFrame 的列进行索引

#### 多级索引
层次化索引

*   自身创建后重用，层次化索引

*   级别的名称，层次化索引

*   级别数量属性，层次化索引

*   实现部分索引，层次化索引

*   从文件读取文本数据，读写文本格式数据

*   重新排列和排序级别，重新排列和排序级别

*   重塑数据，层次化索引，使用层次化索引重塑数据-使用层次化索引重塑数据

*   按级别汇总统计，按级别汇总统计

#### hist() (matplotlib)
图形和子图

#### 直方图和密度图
直方图和密度图-直方图和密度图

#### histplot() (seaborn)
直方图和密度图

#### Hour()
频率和日期偏移

#### hstack() (NumPy)
数组的合并与拆分

#### HTML 文件格式
XML 和 HTML：网络数据采集

*   读取，XML 和 HTML：网络数据采集

#### Hugunin, Jim
NumPy 基础：数组与向量化计算

#### Hunter, John D.
matplotlib，数据可视化

### I

#### IDE（集成开发环境）
集成开发环境与文本编辑器

*   可用的 IDE，集成开发环境与文本编辑器

#### if, elif, else
if、elif 和 else

*   NumPy 数组的向量化版本，将条件逻辑表达为数组操作

#### iloc 运算符

*   DataFrame 索引，使用 loc 和 iloc 进行 DataFrame 索引

*   Series 索引，索引、选择和过滤

*   方括号（`[ ]`），索引、选择和过滤，索引、选择和过滤

#### 不可变和可变对象
可变和不可变对象

*   datetime 类型不可变，日期和时间

*   Index 对象不可变，Index 对象

*   列表可变，列表

*   集合元素通常不可变，集合

*   字符串不可变，字符串

*   元组本身不可变，元组

#### 隐式类型转换
动态引用，强类型

#### 导入数据
（参见从文件读取数据）

#### 导入模块
导入

*   `import csv`，处理其他分隔符格式

*   `import datetime`，日期和时间数据类型及工具

*   `import matplotlib.pyplot as plt`，matplotlib API 入门

*   `import numpy as np`，导入约定，NumPy ndarray：多维数组对象，pandas 入门，数据聚合与分组运算

*   `import os`，使用 HDF5 格式

*   `import pandas as pd`，导入约定，pandas 入门，数据聚合与分组运算

    *   `import Series, DataFrame`，pandas 入门

*   `import patsy`，使用 Patsy 创建模型描述

*   `import pytz`，时区处理

*   `import requests`，与 Web API 交互

*   `import seaborn as sns`，导入约定，柱状图

*   `import statsmodels.api as sm`，导入约定，示例：分组线性回归，估计线性模型

*   `import statsmodels.formula.api as smf`，估计线性模型

#### Python 中的缩进
缩进，而非花括号

#### 用于分组的索引级别
按索引级别分组

#### Index 对象（pandas）
Index 对象

*   使用`map()`转换数据，重命名轴索引

*   可用的集合方法，Index 对象

#### 子字符串的 index()
Python 内置字符串对象方法

#### 合并数据的内连接
数据库风格的 DataFrame 连接

#### Python 的安装与设置

*   关于，安装与设置

*   关于 Miniconda，安装与设置，GNU/Linux

*   GNU/Linux，GNU/Linux

*   macOS，在 macOS 上安装 Miniconda

*   必要的包，安装必要的包

*   Windows，在 Windows 上安装 Miniconda

#### int 标量类型
标量类型

*   整数除法，数值类型

*   NumPy 有符号和无符号类型，ndarray 的数据类型

*   `range()`，range

*   类型转换，类型转换

#### Int16Dtype 扩展数据类型
扩展数据类型

#### Int32Dtype 扩展数据类型
扩展数据类型

#### Int64Dtype 扩展数据类型
扩展数据类型

#### Int8Dtype 扩展数据类型
扩展数据类型

#### 集成开发环境（IDE）
集成开发环境与文本编辑器

*   可用的 IDE，集成开发环境与文本编辑器

#### IPython 中的交互式调试器
交互式调试器-使用调试器的其他方式

#### 解释型 Python 语言

*   关于解释器，Python 解释器

*   全局解释器锁，为什么不用 Python？

*   通过`python`调用，Python 解释器

    *   GNU/Linux，GNU/Linux

    *   IPython，Python 解释器




### J

*   用于 DataFrame 的`join()`方法，基于索引合并
    *   使用示例，计算指示变量/虚拟变量
*   用于字符串拼接的`join()`方法，Python 内置字符串对象方法
*   合并数据的连接操作，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接
    *   内连接，数据库风格的 DataFrame 连接
    *   用于 DataFrame 的`join()`方法，基于索引合并
        *   使用示例，计算指示变量/虚拟变量




*   左连接与右连接，数据库风格的 DataFrame 连接
*   多对多，数据库风格的 DataFrame 连接
*   多对一，数据库风格的 DataFrame 连接
*   索引中的合并键，基于索引合并-基于索引合并
*   外连接，数据库风格的 DataFrame 连接
*   重叠的列名，数据库风格的 DataFrame 连接
*   Jones, Brian K.，Python 语言基础、IPython 和 Jupyter Notebooks
*   JSON 数据
    *   概述，JSON 数据
        *   几乎是有效的 Python 代码，JSON 数据
    *   用于 HTTP 的`get()`方法，与 Web API 交互
    *   `json`库函数，JSON 数据
    *   Python 对象与 JSON 的相互转换，JSON 数据
    *   读取为 Series 或 DataFrame，JSON 数据
    *   从 Series 或 DataFrame 写入，JSON 数据
*   Julia 编程语言，解决“两种语言”问题
*   Jupyter notebooks
    *   概述，IPython 和 Jupyter
    *   关于 GitHub notebooks，IPython 和 Jupyter
    *   关于 IPython 项目，IPython 和 Jupyter
    *   基础，运行 Jupyter Notebook
    *   配置，配置文件和配置
    *   开发环境，集成开发环境和文本编辑器
    *   从剪贴板执行代码，从剪贴板执行代码
    *   将脚本导入代码单元格，`%run`命令
    *   pandas DataFrame 对象显示，DataFrame
    *   绘图和可视化，绘图和可视化
        *   Jupyter notebooks 的替代方案，绘图和可视化
        *   将绘图命令放入单个单元格，图形和子图
*   即时编译（JIT）器技术，解决“两种语言”问题

### K

*   Kaggle 竞赛数据集，scikit-learn 简介
*   核密度估计（KDE）图，直方图和密度图
*   IPython 的键盘快捷键，终端键盘快捷键
*   `KeyboardInterrupt`，中断运行中的代码
*   关键字参数，函数
*   Klein, Adam，pandas
*   Komodo IDE，集成开发环境和文本编辑器

#### L

*   lambda 函数，匿名（Lambda）函数
    *   命名为“<lambda>”，逐列和多函数应用
*   合并数据的左连接，数据库风格的 DataFrame 连接
*   `legend()`（matplotlib），颜色、标记和线条样式，添加图例
*   小于（`<`）运算符，二元运算符和比较
    *   集合元素，集合
*   `lexsort()`（NumPy），间接排序：argsort 和 lexsort
*   库
    *   核心 Python 库
        *   matplotlib，matplotlib
        *   NumPy，NumPy
        *   pandas，pandas
        *   scikit-learn，scikit-learn
        *   SciPy，SciPy
        *   statsmodels，statsmodels
    *   导入约定，导入约定
    *   传统库，Python 作为粘合剂
    *   用于 JIT 编译器技术的 Numba，解决“两种语言”问题
*   线图
    *   matplotlib，matplotlib API 入门
        *   （另见 matplotlib）
    *   pandas，线图-线图
*   使用 NumPy 数组的线性代数，线性代数
*   线性模型
    *   分组线性回归，示例：分组线性回归
    *   截距，使用 Patsy 创建模型描述，分类数据和 Patsy，估计线性模型
    *   普通最小二乘线性回归，估计线性模型
    *   Patsy，使用 Patsy 创建模型描述-分类数据和 Patsy
        *   关于 Patsy，使用 Patsy 创建模型描述
        *   `DesignMatrix`实例，使用 Patsy 创建模型描述
        *   `design_info`中的模型元数据，使用 Patsy 创建模型描述
        *   对象转换为 NumPy，使用 Patsy 创建模型描述
        *   Patsy 的公式，使用 Patsy 创建模型描述，Patsy 公式中的数据转换
    *   statsmodels 估计，估计线性模型-估计线性模型
*   Linux Miniconda 安装，GNU/Linux
    *   使用`exit()`或`Ctrl-D`退出 Python shell，GNU/Linux，Python 解释器
*   `list()`，列表
*   列表，列表-切片
    *   添加或删除元素，添加和删除元素
        *   `append()`与`insert()`，添加和删除元素
    *   连接和组合，连接和组合列表
    *   DataFrame 列，DataFrame
    *   字典的键，有效的字典键类型
    *   文件`open()`，文件和操作系统
    *   列表推导式，列表、集合和字典推导式
        *   嵌套，嵌套列表推导式
    *   可变，列表
    *   ndarray 与列表的性能对比，NumPy 基础：数组和向量化计算
    *   `range()`，range
    *   切片，切片
    *   原地`sort()`，排序
    *   `sorted()`到新列表，sorted
    *   字符串作为列表，字符串
*   LLVM 项目，使用 Numba 编写快速 NumPy 函数





#### L

*   `load()` ndarray (NumPy)，数组的文件输入与输出

*   `loc` 运算符

    *   DataFrame 索引，使用 loc 和 iloc 选择 DataFrame

        *   建模，pandas 与模型代码的接口

    *   Series 索引，索引、选择与过滤

    *   方括号 (`[]`)，索引、选择与过滤，索引、选择与过滤

*   局部命名空间，命名空间、作用域与局部函数

*   特定区域设置的日期时间格式，字符串与日期时间之间的转换

*   循环

    *   for 循环，for 循环

    *   NumPy 数组向量化替代，NumPy 基础：数组与向量化计算，NumPy 数组的算术运算，面向数组的编程，面向数组的编程

    *   性能提示，性能提示

    *   while 循环，while 循环

*   `%lprun` 命令，逐行分析函数-逐行分析函数

*   lxml，XML 与 HTML：网页抓取

    *   `objectify` 解析 XML，使用 lxml.objectify 解析 XML

### M

*   机器学习工具包（参见 scikit-learn）

*   macOS Miniconda 安装，在 macOS 上安装 Miniconda

    *   `exit()` 或 `Ctrl-D` 退出 Python shell，在 macOS 上安装 Miniconda，Python 解释器

*   合并数据的多对多连接，数据库风格的 DataFrame 连接

*   合并数据的多对一连接，数据库风格的 DataFrame 连接

*   `map()` 转换数据，使用函数或映射转换数据

    *   轴索引，重命名轴索引

*   Python 中的数学运算符，二元运算符与比较

*   matplotlib

    *   关于，matplotlib，绘图与可视化，其他 Python 可视化工具

    *   API 入门，matplotlib API 简介-matplotlib 配置

        *   关于 matplotlib，matplotlib API 简介

        *   注解与在子图上绘图，注解与在子图上绘图-注解与在子图上绘图

        *   颜色、标记、线型，颜色、标记与线型-颜色、标记与线型

        *   图形与子图，图形与子图-调整子图周围的间距

        *   将绘图保存到文件，将绘图保存到文件

        *   刻度、标签、图例，刻度、标签与图例-添加图例

    *   配置，matplotlib 配置

    *   在线文档，图形与子图

    *   调用，matplotlib API 简介

    *   patch 对象，注解与在子图上绘图

    *   保存到文件的绘图，将绘图保存到文件

    *   二维 NumPy 数组，面向数组的编程

*   通过 `dot()` 进行矩阵乘法 (NumPy)，线性代数

*   `maximum()` (NumPy ufunc)，通用函数：快速的逐元素数组函数

*   `mean()`，如何思考分组操作

    *   按键分组，分组转换与“解包”的 GroupBy

    *   用均值替换缺失数据，示例：用特定组的值填充缺失值-示例：用特定组的值填充缺失值

    *   数据透视表默认聚合，数据透视表与交叉表

*   用中位数填充缺失数据，scikit-learn 简介

*   `melt()` 将多列合并为一列，将“宽”格式转换为“长”格式-将“宽”格式转换为“长”格式

*   `memmap()` (NumPy)，内存映射文件

*   内存使用

    *   连续内存的重要性，连续内存的重要性

    *   生成器，生成器

    *   NumPy ndarrays，NumPy 基础：数组与向量化计算

        *   行优先与列优先顺序，C 与 FORTRAN 顺序

        *   步长信息，ndarray 对象内部

*   内存映射文件 (NumPy)，内存映射文件

*   `merge()` 数据集，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接

    *   索引中的合并键，按索引合并-按索引合并

*   `mergesort` 参数用于稳定排序，替代排序算法

*   元数据

    *   `dtype` 作为元数据，创建 ndarray，ndarray 的数据类型

    *   `design_info` 中的模型元数据，使用 Patsy 创建模型描述

    *   pandas 保留元数据，pandas

*   读取 Microsoft Excel 文件，读取 Microsoft Excel 文件

*   Miniconda 包管理器

    *   关于，安装与设置，GNU/Linux

    *   `conda` 调用命令（参见 conda）

    *   conda-forge，安装与设置

    *   GNU/Linux 安装，GNU/Linux

    *   安装必要包，安装必要包

    *   Windows 安装，在 Windows 上安装 Miniconda

*   减号 (`-`) 运算符，二元运算符与比较

    *   集合，集合

    *   timedelta 类型，日期与时间

*   Mirjalili, Vahid，结论

*   缺失数据，处理缺失数据

    *   `combine_first()`，合并重叠数据

    *   日期时间解析，字符串与日期时间之间的转换

    *   填充，填充缺失数据-填充缺失数据

        *   数据透视表，数据透视表与交叉表





*   使用均值，示例：使用组特定值填充缺失值-示例：使用组特定值填充缺失值
*   使用中位数，scikit-learn 简介
*   过滤掉，过滤缺失数据-过滤缺失数据
*   `groupby()` 分组键，如何思考分组操作
*   在移位时引入，移位（领先和滞后）数据
*   `NA` 和 `NULL` 哨兵值（pandas），读写文本格式数据
*   `NA` 表示不可用，读写文本格式数据，处理缺失数据
*   `NaN`（pandas），Series，处理缺失数据
    *   `fillna()` 填充缺失数据，处理缺失数据，填充缺失数据-填充缺失数据
    *   `isna()` 和 `notna()` 用于检测，Series，处理缺失数据，处理缺失数据
*   `None`，标量类型，None，处理缺失数据
    *   字典键不存在，默认值
    *   函数无返回值，函数
    *   `is` 运算符测试，二元运算符和比较
*   从文件读取文本数据，读写文本格式数据
*   scikit-learn 不允许，scikit-learn 简介
*   哨兵（占位符）值，读写文本格式数据，将数据写入文本格式，处理缺失数据
*   statsmodels 不允许，scikit-learn 简介
*   字符串数据，pandas 中的字符串函数-pandas 中的字符串函数
*   将文本数据写入文件，将数据写入文本格式

## 建模

*   关于，Python 中的建模库简介
*   数据
    *   特征工程，pandas 与模型代码的接口
    *   非数值列，pandas 与模型代码的接口
    *   使用 `NumPy` 数组进行传输，pandas 与模型代码的接口
    *   使用 `pandas` 进行加载和清洗，pandas 与模型代码的接口
*   截距，使用 Patsy 创建模型描述，分类数据与 Patsy，估计线性模型
*   使用 `Patsy` 进行模型描述，使用 Patsy 创建模型描述-分类数据与 Patsy
    *   关于 `Patsy`，statsmodels，使用 Patsy 创建模型描述
    *   分类数据，分类数据与 Patsy-分类数据与 Patsy
    *   数据转换，Patsy 公式中的数据转换
    *   `DesignMatrix` 实例，使用 Patsy 创建模型描述
    *   `design_info` 中的模型元数据，使用 Patsy 创建模型描述
    *   对象转换为 `NumPy`，使用 Patsy 创建模型描述
    *   `Patsy` 的公式，使用 Patsy 创建模型描述，Patsy 公式中的数据转换
    *   有状态转换，Patsy 公式中的数据转换

## modf() (NumPy ufunc)

通用函数：快速的逐元素数组函数

## 模块

*   关于，导入
*   `csv` 模块，处理其他分隔符格式
*   `datetime` 模块，日期和时间-日期和时间
*   导入，导入
    *   `import matplotlib.pyplot as plt`，matplotlib API 入门
    *   `import numpy as np`，导入约定，NumPy ndarray：多维数组对象，pandas 入门，数据聚合与分组操作
    *   `import pandas as pd`，导入约定，pandas 入门，数据聚合与分组操作
    *   `import seaborn as sns`，导入约定
    *   `import Series, DataFrame`，pandas 入门
    *   `import statsmodels as sm`，导入约定
*   `itertools` 模块，itertools 模块
*   `os` 模块，使用 HDF5 格式
*   `pickle` 模块，二进制数据格式
    *   注意事项，二进制数据格式
*   `random` 模块，伪随机数生成
*   `re` 用于正则表达式，正则表达式
*   `requests` 模块，与 Web API 交互

## 蒙特卡洛模拟示例

示例：随机抽样和排列

## MovieLens 示例数据集

MovieLens 1M 数据集-衡量评分分歧

*   衡量评分分歧，衡量评分分歧-衡量评分分歧

## 移动窗口函数

移动窗口函数-用户自定义移动窗口函数

*   二元，二元移动窗口函数
*   衰减因子，指数加权函数
*   扩展窗口均值，移动窗口函数
*   指数加权函数，指数加权函数
*   `rolling` 运算符，移动窗口函数
*   跨度，指数加权函数
*   用户自定义，用户自定义移动窗口函数

## Müller, Andreas

结论

## MultiIndex

层次化索引

*   自身创建后重用，层次化索引





### M

*   多线程与 Python，为什么不用 Python？

*   可变与不可变对象，可变与不可变对象

    *   datetime 类型不可变，日期与时间

    *   Index 对象不可变，Index 对象

    *   列表可变，列表

    *   集合元素通常不可变，集合

    *   字符串不可变，字符串

    *   元组本身不可变，元组

### N

*   NA 表示数据不可用，读写文本格式数据，处理缺失数据

    *   （另见空值）

*   命名空间

    *   函数，命名空间、作用域与局部函数

    *   导入模块（见导入模块）

    *   将 Series、DataFrame 导入本地，pandas 入门

    *   IPython 命名空间搜索，内省

    *   脚本在空命名空间中运行，`%run`命令

*   NaN（非数字；pandas），Series，处理缺失数据

    *   `dropna()`过滤缺失数据，处理缺失数据-过滤缺失数据

    *   `fillna()`填充缺失数据，处理缺失数据，填充缺失数据-填充缺失数据

    *   `isna()`和`notna()`用于检测，Series，处理缺失数据，处理缺失数据

    *   读取文件中的缺失数据，读写文本格式数据

*   NaT（非时间），字符串与 datetime 之间的转换

*   ndarrays（NumPy）

    *   `@`中缀运算符，转置数组与交换轴

    *   关于，NumPy ndarray：多维数组对象

    *   高级概念

        *   广播，NumPy 数组的算术运算，DataFrame 与 Series 之间的运算，广播-通过广播设置数组值

        *   C 顺序与 FORTRAN 顺序，C 与 FORTRAN 顺序

        *   C 与 FORTRAN 顺序，重塑数组

        *   连接数组，沿轴连接-沿轴连接，连接与拆分数组-堆叠辅助工具：`r_`和`c_`

        *   数据类型层次结构，NumPy 数据类型层次结构

        *   花式索引等效方法，花式索引等效方法：`take`和`put`

        *   对象内部机制，`ndarray`对象内部机制

        *   `r_`和`c_`对象，堆叠辅助工具：`r_`和`c_`

        *   重复元素，重复元素：`tile`和`repeat`

        *   重塑数组，高级数组操作-重塑数组

        *   行优先与列优先顺序，C 与 FORTRAN 顺序

        *   行优先与列优先顺序，重塑数组

        *   排序，排序，更多关于排序-`numpy.searchsorted`：在有序数组中查找元素

        *   拆分数组，连接与拆分数组

        *   步长信息，`ndarray`对象内部机制

        *   结构化数组，结构化与记录数组-为什么使用结构化数组？

        *   平铺数组，重复元素：`tile`和`repeat`

        *   ufunc 方法，通用函数：快速的逐元素数组函数，ufunc 实例方法-ufunc 实例方法

        *   通过 Numba 编译的 ufuncs，使用 Numba 创建自定义`numpy.ufunc`对象

        *   使用 Numba 加速 ufuncs，使用 Numba 编写快速 NumPy 函数

        *   用 Python 编写的 ufuncs，用 Python 编写新的 ufuncs

    *   算术运算，NumPy 数组的算术运算

    *   面向数组的编程，使用数组进行面向数组的编程-唯一值与其他集合逻辑

        *   将条件逻辑表示为数组操作，将条件逻辑表示为数组操作

        *   随机游走，示例：随机游走-同时模拟多个随机游走

        *   随机游走，多个同时进行，同时模拟多个随机游走

        *   唯一值与其他集合逻辑，唯一值与其他集合逻辑

        *   向量化，使用数组进行面向数组的编程，使用数组进行面向数组的编程

    *   基本索引与切片，基本索引与切片-使用切片进行索引

    *   布尔数组方法，布尔数组的方法

    *   布尔索引，布尔索引-布尔索引

    *   广播，广播-通过广播设置数组值

        *   关于，NumPy 数组的算术运算，DataFrame 与 Series 之间的运算

        *   跨其他轴广播，跨其他轴广播

        *   性能提示，性能提示

        *   通过广播设置数组值，通过广播设置数组值

    *   连接，沿轴连接-沿轴连接，连接与拆分数组-堆叠辅助工具：`r_`和`c_`

        *   `r_`和`c_`对象，堆叠辅助工具：`r_`和`c_`

    *   创建，创建 ndarrays-创建 ndarrays

    *   数据类型，创建 ndarrays，ndarrays 的数据类型-ndarrays 的数据类型，`ndarray`对象内部机制

        *   层次结构，NumPy 数据类型层次结构

        *   类型转换，ndarrays 的数据类型

        *   ValueError，ndarrays 的数据类型





## dtype 属性
- NumPy ndarray：多维数组对象
- 创建 ndarray
- ndarray 的数据类型-ndarray 的数据类型

## 花式索引
- 花式索引-花式索引
    - `take()` 和 `put()`，花式索引等效方法：take 和 put

## 线性代数
- 线性代数

## 通过模型数据传输
- pandas 与模型代码的接口

## Patsy DesignMatrix 实例
- 使用 Patsy 创建模型描述

## Python 列表与...的性能对比
- NumPy 基础：数组与向量化计算

## shape 属性
- NumPy ndarray：多维数组对象

## 排序
- 排序
- 更多关于排序-`numpy.searchsorted`：在有序数组中查找元素
    - 替代排序算法，替代排序算法
    - 降序问题，更多关于排序
    - 间接排序，间接排序：`argsort` 和 `lexsort`
    - 部分排序，部分排序数组
    - 搜索有序数组，`numpy.searchsorted`：在有序数组中查找元素

## 统计方法
- 数学与统计方法

## 结构化数组
- 关于，结构化与记录数组
- 内存映射文件操作，内存映射文件
- 嵌套数据类型，嵌套数据类型与多维字段
- 为何使用，为何使用结构化数组？

## 交换轴
- 转置数组与交换轴

## 转置数组
- 转置数组与交换轴

## ufuncs
- 通用函数：快速的逐元素数组函数
    - 通过 Numba 编译，使用 Numba 创建自定义 `numpy.ufunc` 对象
    - 使用 Numba 加速，使用 Numba 编写快速的 NumPy 函数
    - 方法，通用函数：快速的逐元素数组函数，`ufunc` 实例方法-`ufunc` 实例方法
    - pandas 对象与 ufuncs，函数应用与映射
    - 用 Python 编写的 ufuncs，在 Python 中编写新的 ufuncs

## 嵌套列表推导式
- 嵌套列表推导式

## 换行符 (`
`) 计数
- 字符串

## None
- None
- 处理缺失数据
    - 关于，标量类型
    - 字典键不存在，默认值
    - 函数无返回值，函数
    - `is` 运算符测试，二元运算符与比较

## nonlocal 变量
- 命名空间、作用域与局部函数

## 不等于 (`!=`)
- 二元运算符与比较

## `notna()` 检测 NaN
- Series
- 处理缺失数据
    - 过滤缺失数据，过滤缺失数据

## np（参见 NumPy）

## 空值
- 合并重叠数据，合并重叠数据
- 缺失数据，读写文本格式数据，处理缺失数据
    - （另见缺失数据）
- NaN (pandas)，Series，处理缺失数据
    - `dropna()` 过滤缺失数据，处理缺失数据-过滤缺失数据
    - `fillna()` 填充缺失数据，处理缺失数据，填充缺失数据-填充缺失数据
    - `isna()` 和 `notna()` 检测，Series，处理缺失数据，处理缺失数据
    - 读取文件时的缺失数据，读写文本格式数据
- NaT (Not a Time; pandas)，字符串与日期时间之间的转换
- None，标量类型，None，处理缺失数据
    - 字典键不存在，默认值
    - 函数无返回值，函数
    - `is` 运算符测试，二元运算符与比较
- 可空数据类型，扩展数据类型，数据库风格的 DataFrame 连接
- 数据透视表填充值，数据透视表与交叉表
- 字符串数据准备，pandas 中的字符串函数

## Numba 库
- 关于，使用 Numba 编写快速的 NumPy 函数
- 自定义编译的 NumPy ufuncs，使用 Numba 创建自定义 `numpy.ufunc` 对象
- 即时编译 (JIT) 编译器技术，解决“两种语言”问题

## 数值类型
- 数值类型
    - NaN 作为浮点值，处理缺失数据
    - 可空数据类型，扩展数据类型，数据库风格的 DataFrame 连接
    - NumPy ndarrays
        - 数据类型层次结构，NumPy 数据类型层次结构
        - 类型转换，ndarray 的数据类型

## NumPy
- 关于，NumPy，NumPy 基础：数组与向量化计算-NumPy 基础：数组与向量化计算
    - 缺点，扩展数据类型
- 面向数组的编程，使用数组进行面向数组的编程-唯一值与其他集合逻辑
    - 条件逻辑作为数组操作，将条件逻辑表示为数组操作
    - 随机游走，示例：随机游走-同时模拟多个随机游走
    - 随机游走，多个同时，同时模拟多个随机游走
    - 唯一值与其他集合逻辑，唯一值与其他集合逻辑





*   向量化，`基于数组的数组编程`，`基于数组的数组编程`
*   数据类型，`ndarray 的数据类型`-`ndarray 的数据类型`
    *   层次结构，`NumPy 数据类型层次结构`
    *   `string_`类型注意事项，`ndarray 的数据类型`
    *   名称中的尾随下划线，`NumPy 数据类型层次结构`
    *   `ValueError`，`ndarray 的数据类型`
*   `DataFrame.to_numpy()`，`DataFrame`
*   邮件列表，`社区与会议`
*   `import numpy as np`，`导入约定`，`NumPy ndarray：多维数组对象`，`pandas 入门`，`数据聚合与分组运算`
*   ndarray，`NumPy ndarray：多维数组对象`
    *   （另见 ndarray）
*   `Patsy`对象直接输入，`使用 Patsy 创建模型描述`
*   数据置换，`置换与随机抽样`
*   伪随机数生成，`伪随机数生成`
    *   可用方法，`伪随机数生成`
*   通过`frompyfunc()`的 Python 函数，`在 Python 中编写新的 ufunc`

### O

*   IPython 中的对象自省，`自省`
*   Python 的对象模型，`一切皆对象`
    *   （另见 Python 对象）
*   OHLC（开盘-最高-最低-收盘）重采样，`开盘-最高-最低-收盘（OHLC）重采样`
*   Oliphant, Travis，`NumPy 基础：数组与向量化计算`
*   Olson 时区信息数据库，`时区处理`
*   在线资源（见在线资源）
*   `open()`打开文件，`文件与操作系统`
    *   完成后`close()`，`文件与操作系统`
    *   编码转换，`文件中的字节与 Unicode`
    *   默认只读模式，`文件与操作系统`
    *   读/写模式，`文件与操作系统`
    *   用于清理的`with`语句，`文件与操作系统`
    *   只写模式，`文件与操作系统`
    *   写入分隔文件，`处理其他分隔格式`
*   开盘-最高-最低-收盘（OHLC）重采样，`开盘-最高-最低-收盘（OHLC）重采样`
*   通过 IPython 与操作系统交互，`与操作系统交互`
    *   目录书签系统，`目录书签系统`
    *   `os`模块，`使用 HDF5 格式`
    *   shell 命令和别名，`Shell 命令和别名`
*   普通最小二乘线性回归，`估计线性模型`
*   `os`模块删除 HDF5 文件，`使用 HDF5 格式`
*   合并数据的外连接，`数据库风格的 DataFrame 连接`
*   `outer()`（NumPy ufunc），`ufunc 实例方法`

### P

*   包管理器 Miniconda，`安装与设置`
    *   conda-forge，`安装与设置`
*   `pairplot()`（seaborn），`散点图或点图`
*   pandas
    *   关于，`pandas`，`NumPy 基础：数组与向量化计算`，`pandas 入门`
        *   书籍涵盖内容，`pandas 入门`
        *   文件输入与输出，`数组的文件输入与输出`
        *   非数值数据处理，`ndarray 的数据类型`
        *   时间序列，`pandas`
    *   DataFrame，`DataFrame`-`DataFrame`
        *   （另见 DataFrame）
        *   关于，`pandas`，`pandas`
        *   算术运算，`算术运算与数据对齐`
        *   使用填充值的算术运算，`使用填充值的算术方法`
        *   与 Series 的算术运算，`DataFrame 与 Series 之间的运算`
        *   作为 Series 检索的列，`DataFrame`
        *   构造，`DataFrame`
        *   层次化索引，`DataFrame`
        *   导入本地命名空间，`pandas 入门`
        *   Index 对象，`Index 对象`
        *   行和列的索引，`DataFrame`
        *   索引选项图表，`使用 loc 和 iloc 选择 DataFrame`
        *   整数索引陷阱，`整数索引陷阱`
        *   Jupyter notebook 显示，`DataFrame`
        *   具有不同索引的对象，`算术运算与数据对齐`
        *   可能的数据输入图表，`DataFrame`
        *   重新索引，`重新索引`
        *   `to_numpy()`，`DataFrame`
    *   在线文档，`时间序列`，`HDF5 与其他数组存储选项`
    *   `import pandas as pd`，`导入约定`，`pandas 入门`，`数据聚合与分组运算`
        *   `import Series, DataFrame`，`pandas 入门`
    *   Index 对象，`Index 对象`
        *   可用的集合方法，`Index 对象`
    *   缺失数据表示，`处理缺失数据`
        *   （另见缺失数据）
    *   使用 pandas 建模，`Python 建模库简介`
        *   （另见建模）
    *   `NaN`表示缺失或 NA 值，`Series`，`处理缺失数据`
        *   `dropna()`过滤缺失数据，`处理缺失数据`-`过滤缺失数据`
        *   `fillna()`填充缺失数据，`处理缺失数据`，`填充缺失数据`-`填充缺失数据`




*   `isna()` 和 `notna()` 用于检测，Series，处理缺失数据，处理缺失数据

*   文件读取中的缺失数据，读写文本格式数据

*   Series，Series-Series

    *   （另请参阅 Series）

    *   关于，pandas

    *   算术运算，算术运算与数据对齐

    *   算术方法图表，带填充值的算术方法

    *   与 DataFrame 的算术运算，DataFrame 与 Series 之间的运算

    *   带填充值的算术运算，带填充值的算术方法

    *   数组属性，Series

    *   作为 Series 检索的 DataFrame 列，DataFrame

    *   导入本地命名空间，pandas 入门

    *   索引，Series

    *   索引属性，Series

    *   Index 对象，Index 对象

    *   索引，索引、选择与过滤

    *   整数索引的陷阱，整数索引的陷阱

    *   name 属性，Series

    *   NumPy ufuncs 与 Series，函数应用与映射

    *   具有不同索引的对象，算术运算与数据对齐

    *   PandasArray，Series

    *   重新索引，重新索引

*   统计方法

    *   相关性与协方差，相关性与协方差-相关性与协方差

    *   汇总统计，汇总与计算描述性统计-汇总与计算描述性统计

    *   按层级汇总统计，按层级汇总统计

*   唯一值与其他集合逻辑，唯一值、值计数与成员资格-唯一值、值计数与成员资格

*   PandasArray，Series

*   圆括号 ( )

    *   调用函数和对象方法，函数和对象方法调用

    *   开区间（排他性），离散化与分箱

    *   在结果上调用方法，检测与过滤异常值

    *   元组，元组-元组方法

        *   异常类型元组，错误与异常处理

*   Parquet (Apache)

    *   `read_parquet()`，二进制数据格式

    *   用于处理数据的远程服务器，使用 HDF5 格式

*   解析文本文件，数据加载、存储与文件格式-读写文本格式数据

    *   HTML，XML 与 HTML：网页抓取

    *   JSON，JSON 数据

    *   使用 `lxml.objectify` 解析 XML，使用 lxml.objectify 解析 XML

*   解析日期格式，字符串与日期时间之间的转换

*   `pass` 语句，pass

*   乘客生存 scikit-learn 示例，scikit-learn 简介-scikit-learn 简介

*   matplotlib 中的 patch 对象，注释与在子图上绘图

*   `PATH` 与调用 Miniconda，Windows 上的 Miniconda

*   Patsy，使用 Patsy 创建模型描述-分类数据与 Patsy

    *   关于，statsmodels，使用 Patsy 创建模型描述

        *   截距，使用 Patsy 创建模型描述，分类数据与 Patsy，估计线性模型

    *   `DesignMatrix` 实例，使用 Patsy 创建模型描述

    *   `design_info` 中的模型元数据，使用 Patsy 创建模型描述

    *   对象转换为 NumPy，使用 Patsy 创建模型描述

    *   Patsy 的公式，使用 Patsy 创建模型描述，Patsy 公式中的数据转换

        *   分类数据，分类数据与 Patsy-分类数据与 Patsy

        *   数据转换，Patsy 公式中的数据转换

        *   有状态转换，Patsy 公式中的数据转换

*   `pd`（参见 pandas）

*   `pdb`（参见 IPython 中的调试器）

*   百分号 (%)

    *   日期时间格式化，字符串与日期时间之间的转换

    *   IPython 魔术命令，关于魔术命令-关于魔术命令

        *   `%alias`，Shell 命令与别名

        *   `%bookmark`，目录书签系统

        *   Ctrl-C 中断运行中的代码，中断运行中的代码

        *   `%debug`，交互式调试器-使用调试器的其他方式

        *   从剪贴板执行代码，从剪贴板执行代码

        *   `%lprun`，逐行分析函数-逐行分析函数

        *   操作系统命令，与操作系统交互

        *   `%prun`，基本分析：%prun 和 %run -p-基本分析：%prun 和 %run -p

        *   `%run`，Python 解释器，%run 命令

        *   `%run -p`，基本分析：%prun 和 %run -p-基本分析：%prun 和 %run -p

        *   `%time` 和 `%timeit`，代码计时：%time 和 %timeit-代码计时：%time 和 %timeit

*   Pérez, Fernando，IPython 与 Jupyter

*   性能

    *   聚合函数，数据聚合，Group 转换与“解包”的 GroupBy

    *   分类数据计算，使用分类数据获得更好性能

    *   NumPy ndarray 与 Python 列表，NumPy 基础：数组与向量化计算

    *   通过 NumPy 实现 Python ufuncs，在 Python 中编写新的 ufuncs



*   使用 Numba 加速，使用 Numba 编写快速的 NumPy 函数

    *   `sort_index()` 数据选择，重新排序和排序级别

    *   相关技巧，性能技巧

        *   连续内存的重要性，连续内存的重要性

    *   对分类数据使用 `value_counts()`，使用分类数据获得更好的性能

*   `Period` 对象，时期和时期算术

    *   转换为另一频率，时期频率转换

    *   时间戳与时期之间的转换，将时间戳转换为时期（及反向转换）

    *   季度时期频率，季度时期频率

*   `PeriodIndex` 对象，时期和时期算术

    *   转换为另一频率，时期频率转换，时期频率转换

    *   从数组创建，从数组创建 PeriodIndex

*   `PeriodIndex()`，将“长”格式透视为“宽”格式

*   时期

    *   关于，时期和时期算术

    *   时期频率转换，时期频率转换

    *   使用时期进行重采样，使用时期进行重采样

*   `period_range()`，时期和时期算术

*   Perktold, Josef，statsmodels

*   数据置换，置换和随机抽样

    *   示例，示例：随机抽样和置换

    *   itertools 函数，itertools 模块

    *   NumPy 随机生成器方法，伪随机数生成

*   `permutations()` (itertools)，itertools 模块

*   `pickle` 模块，二进制数据格式

    *   `read_pickle()`，相关系数与协方差，二进制数据格式

    *   `to_pickle()`，二进制数据格式

        *   关于长期存储的注意事项，二进制数据格式

*   `pip`

    *   安装，安装必要的包

        *   推荐使用 `conda install`，安装必要的包

    *   升级标志，安装必要的包

*   用于逻辑或的管道符 (`|`)，二元运算符和比较

    *   NumPy ndarrays，布尔索引

*   数据透视表，数据透视表和交叉表-数据透视表和交叉表

    *   关于，数据透视表和交叉表

    *   交叉表，交叉表：crosstab

    *   默认聚合函数 `mean()`，数据透视表和交叉表

        *   使用 `aggfunc` 关键字指定其他函数，数据透视表和交叉表

    *   NA 条目的填充值，数据透视表和交叉表

    *   层级索引，层级索引

    *   边际汇总，数据透视表和交叉表

    *   数据透视表，数据透视表和交叉表

*   `pivot()`，将“长”格式透视为“宽”格式

*   `pivot_table()`，数据透视表和交叉表

    *   选项图表，数据透视表和交叉表

*   `plot()` (matplotlib)，图形和子图

    *   颜色和线型，颜色、标记和线型-颜色、标记和线型

*   `plot()` (pandas 对象)

    *   条形图，条形图-条形图

        *   使用 `value_counts()`，条形图

    *   密度图，直方图和密度图-直方图和密度图

    *   直方图，直方图和密度图-直方图和密度图

    *   折线图，折线图-折线图

*   使用 Plotly 进行可视化，其他 Python 可视化工具

*   绘图

    *   关于，绘图和可视化

    *   关于数据可视化的书籍，其他 Python 可视化工具

    *   matplotlib

        *   关于，matplotlib，绘图和可视化，其他 Python 可视化工具

        *   API 入门，matplotlib API 入门

        *   配置，matplotlib 配置

        *   在线文档，图形和子图

        *   patch 对象，在子图上添加注释和绘图

        *   将绘图保存到文件，将绘图保存到文件

        *   二维 NumPy 数组，使用数组进行面向数组编程

    *   其他 Python 工具，其他 Python 可视化工具

    *   seaborn 和 pandas，使用 pandas 和 seaborn 绘图-Facet Grids 和分类数据

        *   关于 seaborn，绘图和可视化，使用 pandas 和 seaborn 绘图，条形图

        *   通过 pandas 绘制条形图，条形图-条形图

        *   使用 seaborn 绘制条形图，条形图

        *   箱线图，Facet Grids 和分类数据

        *   密度图，直方图和密度图-直方图和密度图

        *   在线文档，Facet Grids 和分类数据

        *   Facet Grids，Facet Grids 和分类数据-Facet Grids 和分类数据

        *   直方图，直方图和密度图-直方图和密度图

        *   `import seaborn as sns`，导入约定，条形图

        *   折线图，折线图-折线图

        *   散点图或点图，散点图或点图-散点图或点图

*   加号 (`+`) 运算符，二元运算符和比较

    *   字符串相加，字符串

    *   列表，连接和组合列表




*   `Patsy`的公式，使用 Patsy 创建模型描述
    *   `I()`包装器用于加法，Patsy 公式中的数据转换
*   `timedelta`类型，日期和时间
*   元组连接，元组
*   点图或散点图，散点图或点图-散点图或点图
*   `Polygon()`（`matplotlib`），在子图上添加注释和绘图
*   从`DataFrame`中`pop()`列，将“长”格式转换为“宽”格式
*   井号（`#`）用于注释，注释
*   数据准备（参见数据准备）
*   `product()`（`itertools`），itertools 模块
*   `IPython`中的配置文件，配置文件和配置
*   代码分析，基础性能分析：%prun 和 %run -p-基础性能分析：%prun 和 %run -p
    *   逐行分析函数，逐行分析函数-逐行分析函数
*   `IPython`的提示符，Python 解释器
*   Python 解释器的提示符，Python 解释器
*   `%prun`，基础性能分析：%prun 和 %run -p-基础性能分析：%prun 和 %run -p
*   伪随机数生成，伪随机数生成
    *   可用方法，伪随机数生成
*   `put()`（`NumPy`），花式索引等效方法：take 和 put
*   用于`read_parquet()`的`pyarrow`包，二进制数据格式
*   `PyCharm` IDE，集成开发环境和文本编辑器
*   `PyDev` IDE，集成开发环境和文本编辑器
*   用于 HDF5 文件的`PyTables`包，使用 HDF5 格式，使用 HDF5 格式，HDF5 和其他数组存储选项
*   Python
    *   关于数据分析，本书内容
        *   Python 的缺点，为什么不用 Python？
        *   为什么选择 Python 进行数据分析，为什么选择 Python 进行数据分析？
    *   关于 Python 本身
        *   同时用于原型设计和生产，解决“两种语言”问题
        *   遗留库和，Python 作为粘合剂
    *   关于本书使用的版本，安装和设置
    *   社区，社区和会议
    *   会议，社区和会议
    *   数据结构和序列
        *   字典，字典-有效的字典键类型
        *   列表，列表-切片
        *   内置序列函数，内置序列函数
        *   集合，集合-集合
        *   元组，元组-元组方法
    *   错误和异常处理，错误和异常处理-IPython 中的异常
        *   （另见错误和异常处理）
    *   万物皆对象，万物皆对象
    *   `exit()`退出，Python 解释器
        *   GNU/Linux，GNU/Linux
        *   macOS，在 macOS 上安装 Miniconda
        *   Windows，在 Windows 上安装 Miniconda
    *   文件，文件和操作系统-文件中的字节和 Unicode
        *   （另见 Python 中的文件）
    *   安装和设置
        *   关于，安装和设置
        *   关于`Miniconda`，安装和设置，GNU/Linux
        *   GNU/Linux，GNU/Linux
        *   macOS，在 macOS 上安装 Miniconda
        *   必要包，安装必要包
        *   Windows，在 Windows 上安装 Miniconda
    *   解释型语言
        *   关于解释器，Python 解释器
        *   全局解释器锁，为什么不用 Python？
        *   `IPython`项目，IPython 和 Jupyter
            *   （另见`IPython`）
        *   速度权衡，为什么不用 Python？
    *   调用，Python 解释器
        *   GNU/Linux，GNU/Linux
        *   `IPython`，运行 IPython Shell
        *   macOS，在 macOS 上安装 Miniconda
        *   Windows，在 Windows 上安装 Miniconda
    *   调用`matplotlib`，matplotlib API 入门
        *   （另见`matplotlib`）
    *   JSON 对象与 Python 的相互转换，JSON 数据
    *   即时编译（JIT）器技术，解决“两种语言”问题
    *   关键库
        *   `matplotlib`，matplotlib
        *   `NumPy`，NumPy
        *   `pandas`，pandas
        *   `scikit-learn`，scikit-learn
        *   `SciPy`，SciPy
        *   `statsmodels`，statsmodels
    *   模块导入约定，导入约定
        *   （另见模块）
    *   对象，万物皆对象
        *   鸭子类型，鸭子类型
        *   动态引用，强类型，动态引用，强类型
        *   `is`运算符，二元运算符和比较
        *   方法，函数和对象方法调用，属性和方法
        *   模块导入，导入
        *   可变和不可变，可变和不可变对象
        *   `None`测试，二元运算符和比较
        *   `IPython`中的对象内省，内省
        *   变量，变量和参数传递
    *   教程
        *   关于额外资源，Python 语言基础、IPython 和 Jupyter Notebooks
        *   关于实验，Python 语言基础、IPython 和 Jupyter Notebooks
        *   二元运算符，二元运算符和比较





*   控制流，控制流-range
*   退出 Python shell，Python 解释器
*   导入模块，导入
*   调用 Python，Python 解释器
*   IPython 基础，Python 解释器
*   IPython 自省，自省
*   IPython Tab 补全，Tab 补全，属性和方法
*   Jupyter notebook 基础，运行 Jupyter Notebook
*   标量，标量类型-日期和时间
*   Python 语义，Python 语言基础-可变和不可变对象
*   用 Python 编写的 ufuncs，用 Python 编写新的 ufuncs
    *   自定义编译的 NumPy ufuncs，使用 Numba 创建自定义 numpy.ufunc 对象
    *   使用 Numba 加速，使用 Numba 编写快速的 NumPy 函数
*   Python Cookbook (Beazley and Jones)，Python 语言基础、IPython 和 Jupyter Notebooks
*   Python Data Science Handbook (VanderPlas)，结论
*   Python Machine Learning (Raschka and Mirjalili)，结论
*   Python 对象，一切皆对象
    *   属性，属性和方法
    *   转换为字符串，字符串
    *   鸭子类型，鸭子类型
    *   函数，函数是对象
    *   is 运算符，二元运算符和比较
        *   测试 None，二元运算符和比较
    *   字典的键值对，字典
    *   方法，函数和对象方法调用，属性和方法
    *   可变和不可变，可变和不可变对象
        *   datetime 类型不可变，日期和时间
        *   Index 对象不可变，Index 对象
        *   列表可变，列表
        *   集合元素通常不可变，集合
        *   字符串不可变，字符串
        *   元组本身不可变，元组
    *   IPython 中的对象自省，自省
    *   标量，标量类型-日期和时间
    *   异构数据的 to_numpy()，pandas 与模型代码的接口
    *   变量，变量和参数传递
        *   动态引用，强类型，动态引用，强类型
        *   模块导入，导入
*   Python Tools for Visual Studio (Windows)，集成开发环境和文本编辑器
*   用于时区的 pytz 库，时区处理

### Q

*   `qcut()` 用于按分位数进行数据分箱，离散化和分箱
    *   与 `groupby()` 一起使用，分位数和桶分析-分位数和桶分析
*   季度周期频率，季度周期频率
*   问号 (`?`)
    *   IPython 中的命名空间搜索，自省
    *   IPython 中的对象自省，自省
*   引号
    *   多行字符串，字符串
    *   声明字符串字面量，字符串

### R

*   `raise_for_status()` 用于 HTTP 错误，与 Web API 交互
*   Ramalho, Luciano，Python 语言基础、IPython 和 Jupyter Notebooks
*   随机模块（NumPy 和 Python），伪随机数生成
    *   书中对 `np.random` 的使用，高级 NumPy
    *   NumPy `permutation()`，排列和随机抽样
*   随机抽样，排列和随机抽样
    *   示例，示例：随机抽样和排列
*   通过 NumPy 数组进行随机游走，示例：随机游走-同时模拟多个随机游走
    *   同时模拟多个，同时模拟多个随机游走
*   `range()`，range
*   Raschka, Sebastian，结论
*   `ravel()` (NumPy)，C 与 FORTRAN 顺序
*   `rc()` 用于 matplotlib 配置，matplotlib 配置
*   `re` 模块用于正则表达式，正则表达式
*   `read()` 读取文件，文件和操作系统
*   `readable()` 文件，文件和操作系统
*   从文件读取数据
    *   关于，数据加载、存储和文件格式
    *   二进制数据
        *   关于非 pickle 格式，二进制数据格式
        *   HDF5 格式，使用 HDF5 格式-使用 HDF5 格式，HDF5 和其他数组存储选项
        *   内存映射文件，内存映射文件
        *   Microsoft Excel 文件，读取 Microsoft Excel 文件
        *   pickle 格式，二进制数据格式
        *   pickle 格式注意事项，二进制数据格式
    *   CSV 方言，处理其他分隔符格式
    *   数据库交互，与数据库交互-与数据库交互
    *   `fromfile()` 读入 ndarray，为什么使用结构化数组？
    *   文本数据，读写文本格式数据-读写文本格式数据
        *   CSV 文件，读写文本格式数据-读写文本格式数据
        *   其他格式的 CSV 文件，处理其他分隔符格式
        *   分隔字段的分隔符，读写文本格式数据
        *   表头行，读写文本格式数据，处理其他分隔符格式
        *   JSON，JSON 数据





*   缺失数据，`DataFrame`，读取和写入文本格式数据
*   其他分隔符格式，处理其他分隔符格式
*   解析，数据加载、存储和文件格式
*   分块读取，分块读取文本文件
*   类型推断，读取和写入文本格式数据
*   XML 和 HTML，XML 和 HTML：网页抓取
*   文件的 `readlines()` 方法，文件和操作系统
*   `read_*` 数据加载函数，读取和写入文本格式数据
*   `read_csv()`，读取和写入文本格式数据-读取和写入文本格式数据
    *   关于 Python 文件，itertools 模块
    *   常用参数，读取和写入文本格式数据
    *   其他分隔符格式，处理其他分隔符格式
    *   分块读取，分块读取文本文件
*   `read_excel()`，读取 Microsoft Excel 文件
*   `read_hdf()`，使用 HDF5 格式
*   `read_html()`，XML 和 HTML：网页抓取
*   `read_json()`，JSON 数据
*   `read_parquet()`，二进制数据格式
*   `read_pickle()`，相关性与协方差，二进制数据格式
*   `read_sql()`，与数据库交互
*   `read_xml()`，使用 lxml.objectify 解析 XML
*   `Rectangle()` (matplotlib)，在子图上添加注释和绘图
*   `reduce()` (NumPy ufunc)，ufunc 实例方法
*   `reduceat()` (NumPy ufunc)，ufunc 实例方法
*   pandas 对象的归约方法，汇总和计算描述性统计量-汇总和计算描述性统计量
*   `regplot()` (seaborn)，散点图或点图
*   正则表达式 (regex)，正则表达式-正则表达式
    *   数据准备，pandas 中的字符串函数-pandas 中的字符串函数
    *   文本文件空白符分隔，读取和写入文本格式数据
*   `reindex()` (pandas)，重新索引
    *   参数，重新索引
    *   `loc` 运算符用于，重新索引
    *   重采样，上采样和插值
*   集合的 `remove()` 方法，集合
*   `rename()` 用于转换数据，重命名轴索引
*   `repeat()` (NumPy)，重复元素：tile 和 repeat
*   `replace()` 用于转换数据，替换值
    *   字符串数据，Python 内置字符串对象方法
*   `requests` 包用于 Web API 支持，与 Web API 交互
*   `resample()`，重采样和频率转换
    *   参数图表，重采样和频率转换
    *   使用周期进行重采样，使用周期进行重采样
*   重采样和频率转换，重采样和频率转换
    *   降采样，降采样-开盘-最高-最低-收盘 (OHLC) 重采样
    *   分组时间重采样，分组时间重采样
    *   开盘-最高-最低-收盘重采样，开盘-最高-最低-收盘 (OHLC) 重采样
    *   上采样，上采样和插值，上采样和插值
        *   开盘-最高-最低-收盘重采样，上采样和插值
*   `reshape()` (NumPy)，花式索引，高级数组操作-重塑数组
    *   行优先与列优先顺序，C 与 FORTRAN 顺序
*   资源
    *   关于数据可视化的书籍，其他 Python 可视化工具
    *   关于建模和数据科学的书籍，结论
*   在线资源
    *   关于数据可视化的书籍，其他 Python 可视化工具
    *   IPython 文档，Tab 补全
    *   matplotlib 文档，图形和子图
    *   pandas 文档，时间序列，HDF5 和其他数组存储选项
    *   Python 文档
        *   格式化字符串，字符串
        *   itertools 函数，itertools 模块
    *   Python 教程，Python 语言基础、IPython 和 Jupyter Notebooks
    *   seaborn 文档，Facet Grids 和分类数据
    *   Python 的可视化工具，其他 Python 可视化工具
*   `reversed()` 序列，reversed
    *   生成器，reversed
*   合并数据的右连接，数据库风格的 DataFrame 连接
*   移动窗口函数中的 `rolling()`，移动窗口函数
*   `%run` 命令，Python 解释器，%run 命令
    *   `%run -p`，基本性能分析：%prun 和 %run -p-基本性能分析：%prun 和 %run -p

### S

*   `sample()` 用于随机抽样，排列和随机抽样
*   `save()` ndarray (NumPy)，数组的文件输入和输出
*   `savefig()` (matplotlib)，将图形保存到文件
*   标量，标量类型-日期和时间
*   散点图或点图，散点图或点图-散点图或点图
*   `scatter()` (matplotlib)，图形和子图
*   scikit-learn，scikit-learn 简介-scikit-learn 简介
    *   关于，scikit-learn，scikit-learn 简介
    *   `conda install scikit-learn`，scikit-learn 简介
    *   交叉验证，scikit-learn 简介
    *   邮件列表，社区和会议





*   不允许缺失数据，scikit-learn 简介
    *   填充缺失数据，scikit-learn 简介
*   SciPy
    *   关于，SciPy
    *   `conda install scipy`，直方图与密度图
    *   密度图所需，直方图与密度图
    *   邮件列表，社区与会议
*   脚本语言，为什么选择 Python 进行数据分析？
*   通过 IPython `%run` 命令运行脚本，Python 解释器，%run 命令
    *   `Ctrl-C` 中断运行中的代码，中断运行中的代码
    *   测量执行时间，代码计时：%time 和 %timeit
*   Seabold, Skipper，statsmodels
*   seaborn 和 pandas，使用 pandas 和 seaborn 绘图-分面网格与分类数据
    *   关于 seaborn，绘图与可视化，使用 pandas 和 seaborn 绘图，柱状图
    *   通过 pandas 绘制柱状图，柱状图-柱状图
    *   使用 seaborn 绘制柱状图，柱状图
    *   箱线图，分面网格与分类数据
    *   密度图，直方图与密度图-直方图与密度图
    *   在线文档，分面网格与分类数据
    *   分面网格，分面网格与分类数据-分面网格与分类数据
    *   直方图，直方图与密度图
    *   `import seaborn as sns`，导入约定，柱状图
    *   通过 pandas 绘制折线图，折线图-折线图
    *   散点图或点图，散点图或点图-散点图或点图
*   `searchsorted()` (NumPy)，numpy.searchsorted：在有序数组中查找元素
*   文件中的 `seek()`，文件与操作系统
*   `seekable()` 文件，文件与操作系统
*   用于多条语句的分号 (`;`)，缩进，而非花括号
*   哨兵（占位符）值，将数据写入文本格式，处理缺失数据
    *   `NA` 和 `NULL` 哨兵值 (pandas)，读写文本格式数据
*   序列
    *   内置序列函数，内置序列函数
    *   从序列创建分类类型，pandas 中的分类扩展类型
    *   从序列创建字典，从序列创建字典
    *   列表，列表-切片
    *   `range()`，range
    *   字符串作为序列，字符串
    *   元组，元组-元组方法
        *   元组解包，元组解包
*   数据序列化，二进制数据格式
*   Series (pandas)，Series-Series
    *   关于，pandas
    *   算术运算，算术运算与数据对齐
        *   使用填充值，使用填充值的算术方法
    *   算术方法图表，使用填充值的算术方法
    *   与 DataFrame 的算术运算，DataFrame 与 Series 之间的运算
    *   数组属性，Series
        *   `PandasArray`，Series
    *   具有重复标签的轴索引，具有重复标签的轴索引
    *   沿轴连接，沿轴连接-沿轴连接
    *   DataFrame 列，DataFrame
    *   字典与 Series 之间的转换，Series
    *   维度表，背景与动机
    *   从轴上删除条目，从轴上删除条目
    *   扩展数据类型，扩展数据类型，pandas 中的字符串函数
    *   `get_dummies()`，计算指示变量/哑变量
    *   通过 Series 进行分组，使用字典和 Series 进行分组
    *   HDF5 二进制数据格式，使用 HDF5 格式
    *   导入到本地命名空间，pandas 入门
    *   索引，Series
        *   索引，索引、选择与过滤
        *   使用 `loc` 选择索引值，索引、选择与过滤
        *   重新索引，重新索引
    *   索引属性，Series
    *   Index 对象，Index 对象
    *   整数索引的陷阱，整数索引的陷阱
    *   JSON 数据与 Series 之间的转换，JSON 数据
    *   使用 `map()` 转换数据，使用函数或映射转换数据
    *   缺失数据
        *   使用 `dropna()` 过滤，过滤缺失数据
        *   使用 `fillna()` 填充，填充缺失数据
    *   MultiIndex，层次化索引
    *   name 属性，Series
    *   NumPy ufuncs 与 Series，函数应用与映射
    *   具有不同索引的对象，算术运算与数据对齐
    *   排名，排序与排名
    *   从文件读取数据（参见从文件读取数据）
    *   使用 `replace()` 转换数据，替换值
    *   排序，排序与排名
    *   统计方法
        *   相关性与协方差，相关性与协方差-相关性与协方差
        *   汇总统计，汇总与计算描述性统计-汇总与计算描述性统计
        *   按级别汇总统计，按级别汇总统计
    *   字符串数据准备，pandas 中的字符串函数-pandas 中的字符串函数





*   字符串方法图表，pandas 中的字符串函数
*   时间序列，时间序列基础
    *   （另见时间序列）
*   唯一值及其他集合逻辑，唯一值、值计数与成员资格-唯一值、值计数与成员资格
*   写入数据（参见将数据写入文件）
*   `set()`，集合
*   `setattr()`，属性与方法
*   集合
    *   两个集合的交集，集合
    *   将类列表元素转换为元组以进行存储，集合
    *   pandas DataFrame 方法，索引对象
    *   集合推导式，列表、集合与字典推导式
    *   两个集合的并集，集合
*   `set_index()` 设置 DataFrame 列，使用 DataFrame 列进行索引
*   `set_title()` (matplotlib)，设置标题、坐标轴标签、刻度和刻度标签
*   `set_trace()`，使用调试器的其他方式
*   `set_xlabel()` (matplotlib)，设置标题、坐标轴标签、刻度和刻度标签
*   `set_xlim()` (matplotlib)，在子图上进行注释和绘制
*   `set_xticklabels()` (matplotlib)，设置标题、坐标轴标签、刻度和刻度标签
*   `set_xticks()` (matplotlib)，设置标题、坐标轴标签、刻度和刻度标签
*   `set_ylim()` (matplotlib)，在子图上进行注释和绘制
*   She, Chang，pandas
*   Shell 命令与别名，Shell 命令与别名
*   通过时间移动数据，移动（前移和后移）数据-使用偏移量移动日期
*   副作用，可变与不可变对象
*   `sign()` 测试正负，检测与过滤异常值
*   单引号 (')
    *   多行字符串，字符串，字符串
    *   声明字符串字面量，字符串
*   `size()` 分组大小，如何思考分组操作
*   斜杠 (`/`) 除法运算符，二元运算符与比较
    *   地板除 (`//`)，二元运算符与比较，数值类型
*   Slatkin, Brett，Python 语言基础、IPython 与 Jupyter Notebooks
*   字符串切片，pandas 中的字符串函数
*   `sm` (参见 statsmodels)
*   Smith, Nathaniel，statsmodels
*   `sns` (参见 seaborn)
*   软件开发工具
    *   关于，软件开发工具
    *   调试器，交互式调试器-使用调试器的其他方式
        *   命令图表，交互式调试器
    *   IDE，集成开发环境与文本编辑器
        *   可用的 IDE，集成开发环境与文本编辑器
    *   测量执行时间，计时代码：%time 和 %timeit-计时代码：%time 和 %timeit
    *   分析代码，基础分析：%prun 和 %run -p-基础分析：%prun 和 %run -p
        *   逐行分析函数，逐行分析函数-逐行分析函数
    *   高效开发技巧，使用 IPython 进行高效代码开发的技巧
*   `sort()` 原地排序，排序
    *   NumPy 数组，排序，更多关于排序
        *   降序问题，更多关于排序
*   `sorted()` 返回新列表，sorted
    *   NumPy 数组，排序
*   对 ndarray 排序，排序，更多关于排序-`numpy.searchsorted`：在已排序数组中查找元素
    *   替代排序算法，替代排序算法
    *   降序问题，更多关于排序
    *   间接排序，间接排序：`argsort` 和 `lexsort`
    *   部分排序，部分排序数组
    *   搜索已排序数组，`numpy.searchsorted`：在已排序数组中查找元素
*   `sort_index()` 按所有或部分层级排序，重新排序与排序层级
    *   数据选择性能，重新排序与排序层级
*   `split()` 数组 (NumPy)，连接与拆分数组
*   `split()` 字符串，Python 内置字符串对象方法
*   拆分-应用-合并分组操作，如何思考分组操作
*   Spyder IDE，集成开发环境与文本编辑器
*   SQL 查询结果转为 DataFrame，与数据库交互-与数据库交互
*   SQLAlchemy 项目，与数据库交互
*   SQLite3 数据库，与数据库交互
*   `sqrt()` (NumPy ufunc)，通用函数：快速逐元素数组函数
*   方括号 (`[ ]`)
    *   数组，NumPy ndarray：多维数组对象
        *   （另见数组）
    *   以相反顺序返回的数组，更多关于排序
        *   （另见数组）
    *   闭区间（包含），离散化与分箱
    *   列表定义，列表
        *   列表切片，切片
    *   `loc` 和 `iloc` 运算符，索引、选择与过滤，索引、选择与过滤
    *   Series 索引，索引、选择与过滤
    *   字符串元素索引，pandas 中的字符串函数
    *   字符串切片，pandas 中的字符串函数
    *   元组元素，元组
*   稳定排序算法，替代排序算法
*   `stack()`，层次化索引，使用层次化索引重塑-使用层次化索引重塑，将“长”格式透视为“宽”格式





## 堆叠

*   沿轴连接-沿轴连接，连接与拆分数组-堆叠辅助工具：r_ 和 c_
    *   `r_` 和 `c_` 对象，堆叠辅助工具：r_ 和 c_
    *   `vstack()` 和 `hstack()`，连接与拆分数组

## standardize() (Patsy)

*   Patsy 公式中的数据转换

## 统计方法

*   将分类变量转换为哑变量矩阵，计算指示变量/哑变量
*   通过 `crosstab()` 创建频率表，条形图
*   分组加权平均与相关性，示例：分组加权平均与相关性-示例：分组加权平均与相关性
*   分组线性回归，示例：分组线性回归
*   `groupby()`（参见 `groupby()`）
*   双峰分布的直方图，直方图与密度图
*   `mean()`，如何思考分组操作
    *   按键分组，分组转换与“展开”的 GroupBy
    *   用均值填充缺失数据，示例：用分组特定值填充缺失值-示例：用分组特定值填充缺失值
    *   数据透视表默认聚合，数据透视表与交叉表
*   滚动窗口函数，滚动窗口函数-用户自定义滚动窗口函数
    *   二元，二元滚动窗口函数
    *   衰减因子，指数加权函数
    *   扩展窗口均值，滚动窗口函数
    *   指数加权函数，指数加权函数
    *   滚动运算符，滚动窗口函数，滚动窗口函数
    *   窗口跨度，指数加权函数
    *   用户自定义，用户自定义滚动窗口函数
*   NumPy 数组，数学与统计方法
*   pandas 对象
    *   相关性与协方差，相关性与协方差-相关性与协方差
    *   汇总统计，汇总与计算描述性统计-汇总与计算描述性统计
    *   按层级汇总统计，按层级汇总统计
*   数据置换，置换与随机抽样
    *   示例，示例：随机抽样与置换
    *   `itertools` 函数，itertools 模块
    *   NumPy 随机生成器方法，伪随机数生成
*   随机抽样，置换与随机抽样，示例：随机抽样与置换

## statsmodels

*   statsmodels 简介-估计时间序列过程
    *   关于，statsmodels，statsmodels 简介
    *   关于 Patsy，使用 Patsy 创建模型描述
    *   `conda install statsmodels`，示例：分组线性回归，statsmodels 简介
        *   Patsy 已安装，使用 Patsy 创建模型描述
    *   邮件列表，社区与会议
    *   `import statsmodels.api as sm`，导入约定，示例：分组线性回归，估计线性模型
    *   `import statsmodels.formula.api as smf`，估计线性模型
    *   线性回归模型，估计线性模型-估计线性模型
    *   不允许缺失数据，scikit-learn 简介
    *   时间序列分析，估计时间序列过程

## shell 命令的标准输出

*   与操作系统交互

## str（字符串）标量类型

*   字符串-字符串
    *   关于，标量类型
        *   不可变，字符串
        *   NumPy `string_type`，ndarray 的数据类型
        *   序列，字符串
    *   反斜杠 (`\`) 转义，字符串
    *   内置字符串对象方法，Python 内置字符串对象方法
    *   将对象转换为字符串，字符串
    *   数据准备，pandas 中的字符串函数-pandas 中的字符串函数
    *   日期时间与字符串互转，日期与时间，字符串与日期时间之间的转换-字符串与日期时间之间的转换
    *   将 UTF-8 解码为字符串，文件中的字节与 Unicode
    *   格式化，字符串
        *   日期时间作为字符串，日期与时间，字符串与日期时间之间的转换-字符串与日期时间之间的转换
        *   在线文档，字符串
        *   f-strings，字符串
    *   `get_dummies()`，计算指示变量/哑变量
    *   缺失数据，pandas 中的字符串函数-pandas 中的字符串函数
    *   多行字符串，字符串
    *   正则表达式，正则表达式-正则表达式
    *   字符串方法，pandas 中的字符串函数
    *   子字符串方法，Python 内置字符串对象方法
        *   元素检索，pandas 中的字符串函数
    *   类型转换，类型转换
        *   NumPy ndarray 类型转换，ndarray 的数据类型

## str()

*   字符串
    *   将日期时间对象转换为字符串，字符串与日期时间之间的转换
    *   类型转换，类型转换

## strftime()

*   日期与时间，字符串与日期时间之间的转换





*   `ndarray` 对象的步幅信息，ndarray 对象内部结构

*   `strip()` 用于修剪空白字符，Python 内置字符串对象方法

*   `strptime()`，日期和时间，字符串与日期时间之间的转换

*   结构化数据，数据类型

*   结构化 `ndarray`

    *   概述，结构化数组与记录数组

    *   内存映射文件操作，内存映射文件

    *   嵌套数据类型，嵌套数据类型与多维字段

    *   使用原因，为何使用结构化数组？

*   `subplots()` (matplotlib)，图形与子图

*   `subplots_adjust()` (matplotlib)，调整子图周围的间距

*   子字符串方法，Python 内置字符串对象方法

*   减法（参见减号 (`-`) 运算符）

*   使用 `pandas` 对象进行汇总统计，汇总与计算描述性统计-汇总与计算描述性统计

    *   （另请参阅数据透视表）

*   `swapaxes()` (NumPy)，转置数组与交换轴

*   `swaplevel()`，重新排序与排序层级

*   集合的 `symmetric_difference()`，集合

*   集合的 `symmetric_difference_update()`，集合

*   `sys` 模块的 `getdefaultencoding()`，文件与操作系统

### T

*   IPython 中的 Tab 补全，Tab 补全

    *   对象属性和方法，属性与方法

*   `take()` (NumPy)，花式索引等效方法：take 和 put

*   Taylor, Jonathan，statsmodels

*   `tell()` 文件位置，文件与操作系统

*   字符串模板，字符串

    *   在线文档，字符串

    *   f-strings，字符串

*   从文件读取的文本数据，读写文本格式数据-读写文本格式数据

    *   CSV 文件，读写文本格式数据-读写文本格式数据

        *   定义格式和分隔符，处理其他分隔格式

        *   分隔字段的分隔符，读写文本格式数据

    *   JSON，JSON 数据

    *   缺失数据，DataFrame，读写文本格式数据

    *   其他分隔格式，处理其他分隔格式

    *   解析，数据加载、存储与文件格式

    *   分块读取，分块读取文本文件

    *   类型推断，读写文本格式数据

    *   XML 和 HTML，XML 与 HTML：网页抓取

*   写入文件的文本数据

    *   CSV 文件，将数据写入文本格式

    *   JSON 数据，JSON 数据

    *   缺失数据，将数据写入文本格式

    *   其他分隔格式，处理其他分隔格式

    *   列的子集，将数据写入文本格式

*   文本编辑器，集成开发环境与文本编辑器

*   文本模式默认文件行为，文件中的字节与 Unicode

*   `text()` (matplotlib)，在子图上添加注释与绘图

*   `read_csv()` 返回的 `TextFileReader` 对象，读写文本格式数据，分块读取文本文件

*   波浪号 (`~`) 作为 NumPy 取反运算符，布尔索引

*   `tile()` (NumPy)，重复元素：tile 和 repeat

*   `%time()`，代码计时：%time 和 %timeit-代码计时：%time 和 %timeit

*   时间序列

    *   概述，时间序列，日期范围、频率与移位

    *   关于频率，频率与日期偏移

    *   关于 `pandas`，pandas

    *   聚合和时间字段归零，日期和时间

    *   基础，时间序列基础-具有重复索引的时间序列

        *   重复索引，具有重复索引的时间序列

        *   索引、选择、子集，索引、选择与子集

    *   数据类型，日期与时间数据类型和工具

        *   类型转换，字符串与日期时间之间的转换-字符串与日期时间之间的转换

        *   区域特定格式，字符串与日期时间之间的转换

    *   日期范围、频率、移位

        *   概述，日期范围、频率与移位

        *   频率和日期偏移，频率与日期偏移

        *   频率图表，生成日期范围

        *   生成日期范围，生成日期范围-生成日期范围

        *   移位，移位（前移与后移）数据-使用偏移量移位日期

        *   使用偏移量移位日期，使用偏移量移位日期

        *   月内周日期，月内周日期

    *   固定频率，时间序列

    *   重新索引时的插值，重新索引

    *   长格式或堆叠格式，将“长”格式透视为“宽”格式-将“长”格式透视为“宽”格式

    *   移动窗口函数，移动窗口函数-用户自定义移动窗口函数

        *   二元，二元移动窗口函数

        *   衰减因子，指数加权函数

        *   扩展窗口均值，移动窗口函数

        *   指数加权函数，指数加权函数

        *   `rolling` 运算符，移动窗口函数，移动窗口函数

        *   窗口跨度，指数加权函数

        *   用户自定义，用户自定义移动窗口函数





### 时期

*   关于，时期与时期算术
*   时间戳与时期的相互转换，将时间戳转换为时期（及反向转换）
*   从数组创建`PeriodIndex`，从数组创建 PeriodIndex
*   季度时期频率，季度时期频率

### 重采样与频率转换

重采样与频率转换

*   降采样，降采样-开-高-低-收（OHLC）重采样
*   分组时间重采样，分组时间重采样
*   开-高-低-收重采样，开-高-低-收（OHLC）重采样
*   升采样，升采样与插值

### 用于估计的 statsmodels

估计时间序列过程

### 股票价格百分比变化

相关性与协方差

### 时区（参见时区）

### 时间类型

日期与时间-日期与时间，日期与时间数据类型和工具

### 时区

时区处理-不同时区之间的操作

*   关于，时区处理
*   不同时区之间，不同时区之间的操作
*   Bitly 链接数据集
    *   在 pandas 中统计时区，使用 pandas 统计时区-使用 pandas 统计时区
    *   在 Python 中统计时区，在纯 Python 中统计时区
*   夏令时，时区处理，使用时区感知的时间戳对象进行操作
*   本地化与转换，时区本地化与转换-时区本地化与转换
*   `pytz`库，时区处理
*   时区感知对象，使用时区感知的时间戳对象进行操作
*   UTC，时区处理，使用时区感知的时间戳对象进行操作

### timedelta 类型

日期与时间，日期与时间数据类型和工具

### timedelta() (datetime)

日期与时间数据类型和工具

### %timeit()

代码计时：%time 和%timeit-代码计时：%time 和%timeit

### Timestamp (pandas)

*   格式化，字符串与日期时间之间的转换-字符串与日期时间之间的转换
*   使用偏移量移动日期，使用偏移量移动日期
*   时间序列基础，时间序列基础
*   时区感知，使用时区感知的时间戳对象进行操作

### 时间戳

时间序列，时间序列基础

*   规范化到午夜，生成日期范围

### timezone() (pytz)

时区处理

### 泰坦尼克号乘客生存数据集

scikit-learn 简介

### to_csv()

将数据写入文本格式

### to_datetime()

字符串与日期时间之间的转换

### to_excel()

读取 Microsoft Excel 文件

### to_json()

JSON 数据

### to_numpy()

pandas 与模型代码之间的接口

*   转换回 DataFrame，pandas 与模型代码之间的接口

### to_period()

将时间戳转换为时期（及反向转换）

### to_pickle()

二进制数据格式

*   关于长期存储的注意事项，二进制数据格式

### to_timestamp()

将“长”格式透视为“宽”格式

### 调试器的 trace 函数

使用调试器的其他方式

### transform()

分组转换与“解包”的 GroupBy

### 带有 T 属性的 transpose()

转置数组与交换轴

### True

布尔值

### try/except 块

错误与异常处理

### tuple()

元组

### 元组

元组-元组方法

*   异常类型，错误与异常处理
*   方法，元组方法
*   可变与不可变，元组
*   剩余元素，解包元组
*   设置类列表元素，集合
*   SQL 查询结果，与数据库交互
*   字符串切片，字符串
*   解包，解包元组

### type (Windows) 将文件打印到屏幕

读写文本格式数据

### 类型转换

类型转换

*   NumPy ndarrays，ndarray 的数据类型
    *   `ValueError`，ndarray 的数据类型

### 读取文本数据时的类型推断

读写文本格式数据

### tzinfo 类型

日期与时间数据类型和工具

### tz_convert()

时区本地化与转换

### tz_localize()

时区本地化与转换，使用时区感知的时间戳对象进行操作

### U

### 用于 ndarray 的 ufuncs（通用函数）

通用函数：快速的逐元素数组函数

*   方法，通用函数：快速的逐元素数组函数，ufunc 实例方法-ufunc 实例方法
*   pandas 对象与，函数应用与映射
*   在 Python 中编写新的，在 Python 中编写新的 ufunc
    *   通过 Numba 自定义编译，使用 Numba 创建自定义 numpy.ufunc 对象
    *   使用 Numba 加速，使用 Numba 编写快速的 NumPy 函数

### UInt16Dtype 扩展数据类型

扩展数据类型

### UInt32Dtype 扩展数据类型

扩展数据类型

### UInt64Dtype 扩展数据类型

扩展数据类型

### UInt8Dtype 扩展数据类型

扩展数据类型




### U

*   `一元通用函数`，通用函数：快速的逐元素数组函数，通用函数：快速的逐元素数组函数

*   下划线 (`_`)

    *   带有尾随下划线的数据类型，NumPy 数据类型层次结构

    *   制表符补全与，制表符补全

    *   不需要的变量，解包元组

*   Unicode 字符

    *   在字符串中使用反斜杠 (`\`) 转义，字符串

    *   字节对象与，字节与 Unicode

    *   字符串作为序列，字符串

    *   文本模式下的默认文件行为，文件与 Unicode

*   `union()`，集合

    *   `DataFrame` 方法，索引对象

*   唯一值与其他集合逻辑

    *   索引的 `is_unique()` 属性，具有重复标签的轴索引

    *   `ndarrays`，唯一值与其他集合逻辑

    *   `pandas`，唯一值、值计数与成员资格-唯一值、值计数与成员资格

    *   重复实例，背景与动机

*   美国婴儿姓名数据集，美国婴儿姓名 1880–2010-变成女孩名字的男孩名字（反之亦然）

    *   命名趋势分析，分析命名趋势-变成女孩名字的男孩名字（反之亦然）

        *   性别与命名，变成女孩名字的男孩名字（反之亦然）

        *   多样性增加，衡量命名多样性的增加

        *   末字母革命，“末字母”革命

*   美国农业部食品数据库，美国农业部食品数据库-美国农业部食品数据库

*   通用函数（参见 `ufuncs`）

*   Unix

    *   使用 `cat` 将文件打印到屏幕，读写文本格式数据，将数据写入文本格式

    *   时区感知的 `Timestamps`，使用时区感知的 Timestamp 对象进行操作

*   `unstack()`，层次化索引，使用层次化索引进行重塑-使用层次化索引进行重塑

*   集合的 `update()` 方法，集合

*   上采样，重采样与频率转换，上采样与插值

    *   目标周期为超周期，使用周期进行重采样

*   UTC（协调世界时），时区处理，使用时区感知的 Timestamp 对象进行操作

*   UTF-8 编码

    *   字节编码，字节与 Unicode

    *   `open()`，文件与操作系统

### V

*   `value_counts()`，唯一值、值计数与成员资格，背景与动机

    *   条形图提示，条形图

    *   分类类型

        *   新类别，分类类型方法

        *   性能，使用分类类型获得更好性能

*   VanderPlas, Jake，结论

*   变量，变量与参数传递

    *   二元运算符，二元运算符与比较

    *   命令历史记录的输入和输出变量，输入与输出变量

    *   动态引用，强类型，动态引用，强类型

        *   鸭子类型，鸭子类型

    *   模块导入，导入

    *   命名空间，命名空间、作用域与局部函数

    *   使用 `is` 运算符测试 `None`，二元运算符与比较

    *   shell 命令的输出，Shell 命令与别名

    *   `str` 不可变，字符串

    *   用于不需要的变量的下划线 (`_`)，解包元组

*   使用 `NumPy` 数组进行向量化，使用 NumPy 数组进行算术运算，基于数组的编程，基于数组的编程

*   `vectorize()` (`NumPy`)，在 Python 中编写新的 ufuncs

*   本书使用的 Python 版本，安装与设置

*   竖线 (`|`)

    *   或，二元运算符与比较

        *   `NumPy` `ndarrays`，布尔索引

    *   两个集合的并集，集合

*   可视化

    *   关于，绘图与可视化

    *   关于数据可视化的书籍，其他 Python 可视化工具

    *   `matplotlib`

        *   关于，matplotlib，绘图与可视化，其他 Python 可视化工具

        *   API 入门，matplotlib API 入门

        *   配置，matplotlib 配置

        *   在线文档，图形与子图

        *   调用，matplotlib API 入门

        *   patch 对象，注解与在子图上绘图

        *   将图保存到文件，将图保存到文件

        *   二维 `NumPy` 数组，基于数组的编程

    *   其他 Python 工具，其他 Python 可视化工具

    *   `seaborn` 和 `pandas`，使用 pandas 和 seaborn 绘图-分面网格与分类数据

        *   关于 `seaborn`，使用 pandas 和 seaborn 绘图，条形图

        *   条形图，条形图-条形图

        *   箱线图，分面网格与分类数据

        *   密度图，直方图与密度图-直方图与密度图

        *   在线文档，分面网格与分类数据

        *   分面网格，分面网格与分类数据-分面网格与分类数据

        *   直方图，直方图与密度图-直方图与密度图

        *   线图，线图-线图



### W

*   `vstack()` (NumPy), 连接与拆分数组

### W

*   Web API 交互, 与 Web API 交互-与 Web API 交互

*   本书网站

    *   书籍材料, 示例数据

    *   安装说明, 安装与设置

*   月内周 (WOM) 日期, 月内周日期

*   `where()` (NumPy), 合并有重叠的数据

*   while 循环, while 循环

    *   NumPy 数组向量化替代, NumPy 基础：数组与向量化计算, NumPy 数组算术运算, 面向数组的编程, 面向数组的编程

    *   性能提示, 性能提示

*   空白字符

    *   Python 缩进, 缩进，而非花括号

    *   `strip()` 修剪, Python 内置字符串对象方法

    *   文本文件分隔符, 读写文本格式数据

*   Wickham, Hadley, 如何思考分组操作, 1880–2010 年美国婴儿姓名

*   Wilke, Claus O., 其他 Python 可视化工具

*   Williams, Ashley, USDA 食品数据库-USDA 食品数据库

*   Windows

    *   `exit()` 退出 Python shell, Windows 上的 Miniconda, Python 解释器

    *   Miniconda 安装, Windows 上的 Miniconda

    *   Visual Studio 的 Python 工具, 集成开发环境与文本编辑器

    *   输入命令将文件打印到屏幕, 读写文本格式数据

*   `writable()` 文件, 文件与操作系统

*   `write()` 写入文件, 文件与操作系统

*   `writelines()` 写入文件, 文件与操作系统

*   写入 CSV 文件, 将数据写入文本格式

*   将数据写入文件

    *   二进制数据

        *   Excel 格式, 读取 Microsoft Excel 文件

        *   HDF5 格式, HDF5 与其他数组存储选项

        *   内存映射文件, 内存映射文件

        *   保存的 ndarrays, 数组的文件输入与输出

        *   pickle 格式, 二进制数据格式

        *   pickle 格式注意事项, 二进制数据格式

        *   将图表保存到文件, 将图表保存到文件

    *   文本数据

        *   CSV 文件, 将数据写入文本格式

        *   JSON 数据, JSON 数据

        *   缺失数据, 将数据写入文本格式

        *   其他分隔符格式, 处理其他分隔符格式

        *   列的子集, 将数据写入文本格式

### X

*   `xlim()` (matplotlib), 刻度、标签与图例

*   XML 文件格式, XML 与 HTML：网页抓取

    *   读取, 使用 lxml.objectify 解析 XML

### Y

*   函数中的 yield, 生成器

### Z

*   GitHub 上的数据集 zip 文件, 示例数据

*   `zip()` 用于元组列表, zip

# 关于作者

**Wes McKinney** 是一位常驻纳什维尔的软件开发者和企业家。2007 年在麻省理工学院完成数学本科学位后，他前往康涅狄格州格林威治的 AQR 资本管理公司从事量化金融工作。由于对繁琐的数据分析工具感到沮丧，他学习了 Python 并开始构建后来成为 pandas 项目的东西。他现在是 Python 数据社区的活跃成员，并倡导在数据分析、金融和统计计算应用中使用 Python。

Wes 后来成为 DataPad 的联合创始人兼首席执行官，该公司的技术资产和团队于 2014 年被 Cloudera 收购。此后，他参与了大数据技术，加入了 Apache 软件基金会的 Apache Arrow 和 Apache Parquet 项目的管理委员会。2018 年，他与 RStudio 和 Two Sigma Investments 合作，创立了专注于 Apache Arrow 开发的非营利组织 Ursa Labs。2021 年，他联合创立了技术初创公司 Voltron Data，目前担任首席技术官。

# 版权页

*Python for Data Analysis* 封面上的动物是金尾树鼩（*Ptilocercus lowii*）。金尾树鼩是 *Ptilocercus* 属和 *Ptilocercidae* 科中唯一的物种；所有其他树鼩都属于 *Tupaiidae* 科。树鼩以其长尾巴和柔软的红棕色皮毛而闻名。正如其昵称所示，金尾树鼩的尾巴类似于羽毛笔上的羽毛。树鼩是杂食动物，主要以昆虫、水果、种子和小型脊椎动物为食。

这些野生哺乳动物主要分布在印度尼西亚、马来西亚和泰国，以其长期摄入酒精而闻名。研究发现，马来西亚树鼩会花费数小时食用贝塔姆棕榈自然发酵的花蜜，相当于饮用约 10 到 12 杯酒精含量为 3.8% 的葡萄酒。尽管如此，没有一只金尾树鼩曾经醉酒，这主要归功于它们分解乙醇的惊人能力，包括以人类不使用的方式代谢酒精。与包括人类在内的任何哺乳动物同类相比，它们更令人印象深刻的是其脑体质量比。

尽管名为金尾鼩鼱，但它并非真正的鼩鼱；相反，它与灵长类动物关系更密切。由于其密切的亲缘关系，树鼩已成为近视、心理社会压力和肝炎医学实验中灵长类动物的替代品。

封面图片来自 *Cassell's Natural History*。封面字体为 URW Typewriter 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
