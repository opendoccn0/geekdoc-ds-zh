

O'REILLY

第三版

## Python数据分析

利用pandas、NumPy和Jupyter进行数据整理

![](img/e0aed924a7c8ad029619b83820f6e774_0_0.png)

![](img/e0aed924a7c8ad029619b83820f6e774_0_1.png)

Wes McKinney

## Python数据分析

第二版

利用Pandas、NumPy和IPython进行数据整理

> 通过早期发布电子书，您可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

**Wes McKinney**

## Python数据分析

作者：Wes McKinney

版权所有 © 2022 Wesley McKinney。保留所有权利。

印刷于美国。

由O’Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly书籍可用于教育、商业或销售推广用途。大多数书籍也提供在线版本（[http://oreilly.com/safari](http://oreilly.com/safari)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938或*corporate@oreilly.com*。

编辑：Angela Rufino

制作编辑：Christopher Faucher

内页设计师：David Futato

封面设计师：Karen Montgomery

插画师：Kate Dullea

2012年10月：第一版

2017年10月：第二版

2022年9月：第三版

## 早期发布修订历史

- 2021-05-26：首次发布
- 2021-09-09：第二次发布
- 2021-11-11：第三次发布
- 2021-02-03：第四次发布
- 2022-04-25：第五次发布

发布详情请参见 [http://oreilly.com/catalog/errata.csp?isbn=9781491957660](http://oreilly.com/catalog/errata.csp?isbn=9781491957660)。

O’Reilly标志是O’Reilly Media, Inc.的注册商标。*Python数据分析*、封面图片及相关商业外观是O’Reilly Media, Inc.的商标。

虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权的约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-10396-5

[LSI]

## 前言

### 第1节. 第三版新增内容

本书第一版于2012年出版，当时Python的开源数据分析库，尤其是pandas，还非常新且发展迅速。当2016年和2017年需要撰写第二版时，我不仅需要将书籍更新到Python 3.6（第一版使用Python 2.7），还需要更新过去五年中pandas发生的许多变化。如今在2021年，Python语言的变化较少（我们现在使用Python 3.9，3.10将于2021年底发布），但pandas仍在持续发展。

在第三版中，我的目标是将内容更新到当前版本的Python、NumPy、pandas和其他项目，同时在讨论过去几年出现的新Python项目时保持相对保守。由于本书已成为许多大学课程和在职专业人士的重要资源，我将尽量避免讨论那些在一两年内可能过时的主题。这样，纸质版在2023年、2024年或更久之后仍然易于跟随。

第三版的一个新特性是托管在我网站上的开放获取在线版本（https://wesmckinney.com/book），作为纸质版和数字版所有者的资源和便利。我打算在那里保持内容合理更新，因此如果您拥有纸质书并遇到某些内容无法正常工作的情况，您应该在那里查看最新的内容更改。

### 第2节. 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**

显示用户应按字面意思输入的命令或其他文本。

`等宽斜体`

显示应替换为用户提供的值或由上下文确定的值的文本。

> **提示**

此元素表示提示或建议。

> **注意**

此元素表示一般说明。

> **警告**

此元素表示警告或注意事项。

### 第3节. 使用代码示例

您可以在本书的GitHub仓库（https://github.com/wesm/pydata-book）中找到每章的数据文件和相关材料，该仓库已镜像到Gitee（供无法访问GitHub的用户使用）：https://gitee.com/wesmckinn/pydata-book。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发O’Reilly书籍的示例CD-ROM则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入产品文档则需要许可。

我们感谢但不要求署名。署名通常包括书名、作者、出版商和ISBN。例如：“*Python数据分析*，作者Wes McKinney（O’Reilly）。版权所有2017 Wes McKinney，978-1-491-95766-0。”

如果您觉得您对代码示例的使用超出了合理使用或上述许可范围，请随时通过permissions@oreilly.com联系我们。

### 第4节. O’Reilly Safari

Safari（前身为Safari Books Online）是一个基于会员制的培训和参考平台，面向企业、政府、教育工作者和个人。

会员可以访问来自250多家出版商的数千本书籍、培训视频、学习路径、交互式教程和精选播放列表，包括O’Reilly Media、Harvard Business Review、Prentice Hall Professional、Addison-Wesley Professional、Microsoft Press、Sams、Que、Peachpit Press、Adobe、Focal Press、Cisco Press、John Wiley & Sons、Syngress、Morgan Kaufmann、IBM Redbooks、Packt、Adobe Press、FT Press、Apress、Manning、New Riders、McGraw-Hill、Jones & Bartlett和Course Technology等。

更多信息，请访问 https://oreilly.com/safari。

### 第5节. 如何联系我们

请将有关本书的意见和问题寄给出版商：

O’Reilly Media, Inc.

1005 Gravenstein Highway North

Sebastopol, CA 95472

800-998-9938（美国或加拿大）

707-829-0515（国际或本地）

707-829-0104（传真）

我们为本书设有一个网页，列出了勘误、示例和任何其他信息。您可以通过 [https://bit.ly/python_data_analysis_2e](https://bit.ly/python_data_analysis_2e) 访问此页面。

要对本书发表评论或提出技术问题，请发送电子邮件至 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com)。

有关我们的书籍、课程、会议和新闻的更多信息，请访问我们的网站 [https://www.oreilly.com](https://www.oreilly.com)。

在Facebook上找到我们：[https://facebook.com/oreilly](https://facebook.com/oreilly)

在Twitter上关注我们：[https://twitter.com/oreillymedia](https://twitter.com/oreillymedia)

在YouTube上观看我们：[https://www.youtube.com/oreillymedia](https://www.youtube.com/oreillymedia)

## 第六章 致谢

本书是多年来与世界各地许多人进行富有成效的讨论、合作以及相互协助的成果。我想在此感谢其中的一些人。

## 纪念：约翰·D·亨特（1968–2012）

我们亲爱的朋友和同事约翰·D·亨特于2012年8月28日与结肠癌抗争后不幸离世。这发生在我完成本书第一版最终手稿后不久。

约翰在Python科学和数据社区的影响和遗产是难以估量的。除了在2000年代初期开发了matplotlib（那时Python远没有现在这么流行），他还帮助塑造了一代关键的开源开发者的文化，这些人已成为我们如今常常习以为常的Python生态系统的支柱。

我很幸运在2010年1月，就在发布pandas 0.1之后不久，在我开源职业生涯的早期就与约翰建立了联系。他的启发和指导帮助我即使在最黑暗的时刻，也能坚持推进我对pandas以及Python作为一流数据分析语言的愿景。

约翰与费尔南多·佩雷斯和布莱恩·格兰杰关系非常密切，他们是IPython、Jupyter以及Python社区许多其他倡议的先驱。我们曾希望我们四人能一起合作一本书，但最终我成了最有空闲时间的那一个。我确信他会为我们作为个人和作为一个社区在过去九年里所取得的成就感到骄傲。

## 第三版致谢（2021）

距离我开始撰写本书第一版已经过去了十年，而我最初开始作为数据分析工具开发者的旅程则已超过十三年。自那时起，许多事情已经改变！Python已从一种相对小众的数据分析语言，演变为最流行、使用最广泛的语言，驱动着（如果不是大多数的话）相当一部分的数据科学、机器学习和人工智能工作。

自2013年以来，我已不再是pandas开源项目的活跃贡献者，但其全球开发者社区持续蓬勃发展，成为以社区为中心的开源软件开发的典范。许多处理表格数据的“下一代”Python项目都在直接模仿pandas的用户界面。

TODO：在临近出版时间时完成致谢部分。

## 第二版致谢（2017）

距离我于2012年7月完成本书第一版手稿几乎整整五年了。许多事情已经改变。Python社区已大幅增长，围绕它的开源软件生态系统也蓬勃发展。

如果没有pandas核心开发者的不懈努力，这本新版书就不会存在，他们将项目及其用户社区发展成为Python数据科学生态系统的基石之一。这些开发者包括但不限于：汤姆·奥格斯伯格、乔里斯·范登博斯、克里斯·巴塔克、菲利普·克拉德、gfyoung、安迪·海登、堀越正明、斯蒂芬·霍耶、亚当·克莱因、沃特·奥弗梅尔、杰夫·雷巴克、佘畅、斯基珀·西博尔德、杰夫·特拉特纳和y-p。

关于第二版的实际写作，我要感谢O'Reilly的工作人员，他们耐心地协助我完成了写作过程。这包括玛丽·博罗、本·洛里卡和科琳·托波雷克。我再次拥有出色的技术审阅者，汤姆·奥格斯伯格、保罗·巴里、休·布朗、乔纳森·科和安德烈亚斯·穆勒做出了贡献。谢谢你们。

本书第一版已被翻译成多种外语，包括中文、法文、德文、日文、韩文和俄文。翻译所有这些内容并将其提供给更广泛的受众是一项巨大且常常吃力不讨好的工作。感谢你们帮助世界上更多的人学习如何编程和使用数据分析工具。

我也很幸运在过去几年里得到了Cloudera和Two Sigma Investments对我持续开源开发工作的支持。相对于用户基础的规模，开源软件项目比以往任何时候都资源更少，因此企业为关键开源项目的发展提供支持变得越来越重要。这是正确的事情。

## 第一版致谢（2012）

如果没有大量人员的支持，我将很难完成这本书。

在O'Reilly的工作人员中，我非常感谢我的编辑梅根·布兰切特和朱莉·斯蒂尔，他们引导我完成了整个过程。迈克·卢基德斯也在提案阶段与我合作，帮助使这本书成为现实。

我从一大群人那里获得了大量的技术审阅。特别是，马丁·布莱斯和休·布朗在改进本书的示例、清晰度和组织结构方面提供了极大的帮助，从头到尾都如此。詹姆斯·朗、德鲁·康威、费尔南多·佩雷斯、布莱恩·格兰杰、托马斯·克鲁伊弗、亚当·克莱因、乔什·克莱因、佘畅和斯特凡·范德沃尔特各自审阅了一章或多章，从许多不同的角度提供了有针对性的反馈。

我从数据社区的朋友和同事那里获得了许多关于示例和数据集的好主意，其中包括：迈克·杜瓦、杰夫·汉默巴赫、詹姆斯·约翰德罗、克里斯蒂安·卢姆、亚当·克莱因、希拉里·梅森、佘畅和阿什利·威廉姆斯。

当然，我要感谢开源科学Python社区的许多领导者，他们为我的开发工作奠定了基础，并在我撰写本书时给予了鼓励：IPython核心团队（费尔南多·佩雷斯、布莱恩·格兰杰、明·拉根-凯利、托马斯·克鲁伊弗等人）、约翰·亨特、斯基珀·西博尔德、特拉维斯·奥利芬特、彼得·王、埃里克·琼斯、罗伯特·科恩、约瑟夫·佩克托尔德、弗朗塞斯克·阿尔泰德、克里斯·丰内斯贝克，以及太多无法一一提及的人。其他一些人也在此过程中提供了大量的支持、想法和鼓励：德鲁·康威、肖恩·泰勒、朱塞佩·帕莱奥洛戈、贾里德·兰德、大卫·爱泼斯坦、约翰·克罗瓦斯、乔舒亚·布鲁姆、丹·皮尔斯沃思、约翰·迈尔斯-怀特，以及许多我已忘记的人。

我还要感谢一些在我成长岁月中帮助过我的人。首先，我以前的AQR同事们，他们多年来一直为我的pandas工作加油鼓劲：亚历克斯·雷夫曼、迈克尔·黄、蒂姆·萨金、奥克塔伊·库尔巴诺夫、马修·尚茨、罗尼·伊斯拉埃洛夫、迈克尔·卡茨、阿里·莱文、克里斯·乌加、普拉萨德·拉马南、泰德·斯夸尔和金勋。最后，我的学术导师海恩斯·米勒（麻省理工学院）和迈克·韦斯特（杜克大学）。

2014年，我得到了菲利普·克拉德和乔里斯·范登博斯的重大帮助，更新了本书的代码示例，并修复了由于pandas变化导致的一些其他不准确之处。

在个人方面，凯西在写作过程中提供了宝贵的日常支持，容忍我的情绪起伏，当时我在已经超负荷的日程安排之上，拼凑出了最终稿。最后，我的父母比尔和金教导我永远追随梦想，永不满足于次等。

## 第一章 预备知识

> ### 给早期发布读者的说明

通过早期发布电子书，您可以在书籍的最早期形式中获取内容——即作者撰写时未经编辑的原始内容——因此您可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第1章。请注意，GitHub仓库将在稍后激活。

如果您对我们如何改进本书内容和/或示例有任何意见，或者您注意到本章中有缺失的内容，请通过arufino@oreilly.com联系编辑。

### 1.1 本书是关于什么的？

本书涉及在Python中操作、处理、清理和处理数据的具体细节。我的目标是提供一份指南，涵盖Python编程语言及其面向数据的库生态系统和工具中那些将使您成为有效数据分析师的部分。虽然书名中有“数据分析”，但重点特别放在Python编程、库和工具上，而不是数据分析方法论。这是您*用于*数据分析的Python编程。

在我最初于2012年出版本书后不久，人们开始使用“数据科学”一词作为从简单描述性统计到更高级统计分析和机器学习等一切内容的统称。用于进行数据分析（或数据科学）的Python开源生态系统自那时起也显著扩展。现在有许多其他书籍专门关注这些更高级的方法论。我希望本书能作为充分的准备，使您能够继续学习更特定领域的资源。

> **注意**

有些人可能会将本书的大部分内容描述为“数据操作”而非“数据分析”。我们也使用“整理”或“清洗”等术语来指代数据操作。

#### 什么样的数据？

当我说“数据”时，我具体指的是什么？主要关注点是*结构化数据*，这是一个有意模糊的术语，涵盖了许多不同的常见数据形式，例如：

- 表格或类似电子表格的数据，其中每列可以是不同的类型（字符串、数值、日期或其他）。这包括通常存储在关系数据库或制表符或逗号分隔的文本文件中的大多数类型的数据。
- 多维数组（矩阵）。

### 1.2 为什么选择Python进行数据分析？

对许多人来说，Python编程语言具有强大的吸引力。自1991年首次亮相以来，Python已成为最受欢迎的解释型编程语言之一，与Perl、Ruby等并驾齐驱。自2005年左右起，Python和Ruby因其众多的Web框架（如Rails（Ruby）和Django（Python））而变得尤为流行，常用于构建网站。这类语言通常被称为*脚本*语言，因为它们可以用来快速编写小程序或*脚本*，以自动化其他任务。我不喜欢“脚本语言”这个术语，因为它带有一种暗示，即它们不能用于构建严肃的软件。在解释型语言中，由于各种历史和文化原因，Python已经发展出一个庞大而活跃的科学计算和数据分析社区。在过去的20年里，Python已从一种前沿或“风险自负”的科学计算语言，转变为学术界和工业界在数据科学、机器学习和通用软件开发领域最重要的语言之一。

在数据分析、交互式计算和数据可视化方面，Python不可避免地会与其他广泛使用的开源和商业编程语言及工具（如R、MATLAB、SAS、Stata等）进行比较。近年来，Python改进的开源库（如pandas和scikit-learn）使其成为数据分析任务的热门选择。结合Python在通用软件工程方面的整体实力，它成为构建数据应用的主要语言的绝佳选择。

#### Python作为粘合剂

Python在科学计算领域取得成功的一部分原因在于其易于集成C、C++和FORTRAN代码。大多数现代计算环境都共享一套类似的遗留FORTRAN和C库，用于执行线性代数、优化、积分、快速傅里叶变换等算法。对于许多使用Python将数十年遗留软件粘合在一起的公司和国家实验室来说，情况同样如此。

许多程序由少量代码组成，其中大部分时间都花在这些代码上，而大量的“粘合代码”则不常运行。在许多情况下，粘合代码的执行时间微不足道；将精力投入到优化计算瓶颈上最为有效，有时可以通过将代码转移到C等低级语言来实现。

#### 解决“两种语言”问题

在许多组织中，使用SAS或R等更专业的计算语言来研究、原型设计和测试新想法，然后将这些想法移植到用Java、C#或C++编写的更大生产系统中，是很常见的做法。人们越来越发现，Python不仅适合进行研究和原型设计，也适合构建生产系统。当一种语言就能满足需求时，为什么要维护两种开发环境呢？我相信越来越多的公司会走这条路，因为让研究人员和软件工程师使用同一套编程工具通常能带来显著的组织效益。

在过去的十年里，出现了一些解决“两种语言”问题的新方法，例如Julia编程语言。在许多情况下，要充分发挥Python的优势，*确实*需要使用C或C++等低级语言进行编程，并为该代码创建Python绑定。话虽如此，像Numba这样的库提供的“即时”（JIT）编译器技术，为在不离开Python编程环境的情况下，在许多计算算法中实现卓越性能提供了一条途径。

#### 为什么不用Python？

虽然Python是构建多种分析应用和通用系统的优秀环境，但也有一些用途可能不太适合Python。

由于Python是一种解释型编程语言，通常大多数Python代码的运行速度会比用Java或C++等编译语言编写的代码慢得多。由于*程序员时间*通常比*CPU时间*更有价值，许多人乐于做出这种权衡。然而，在对延迟要求极低或资源利用要求苛刻的应用（例如高频交易系统）中，花费时间在C++等低级（但生产力也较低）语言中编程以实现最大性能，可能是值得的。

Python对于构建高度并发、多线程的应用程序，特别是包含许多CPU密集型线程的应用程序，可能是一个具有挑战性的语言。原因在于它具有所谓的*全局解释器锁*（GIL），这是一种防止解释器一次执行多条Python指令的机制。GIL存在的技术原因超出了本书的范围。虽然在许多大数据处理应用中，确实可能需要计算机集群在合理的时间内处理数据集，但仍然存在需要单进程、多线程系统的情况。

这并不是说Python不能执行真正的多线程并行代码。使用原生多线程（在C或C++中）的Python C扩展可以在不受GIL影响的情况下并行运行代码，只要它们不需要定期与Python对象交互。

### 1.3 基本的Python库

对于那些不太熟悉Python数据生态系统以及本书中使用的库的人，我将简要概述其中一些。

#### NumPy

NumPy，即Numerical Python的缩写，长期以来一直是Python中数值计算的基石。它为大多数涉及Python中数值数据的科学应用提供了所需的数据结构、算法和库粘合剂。NumPy包含但不限于：

- 一个快速高效的多维数组对象*ndarray*
- 用于对数组执行逐元素计算或数组间数学运算的函数
- 用于将基于数组的数据集读写到磁盘的工具
- 线性代数运算、傅里叶变换和随机数生成
- 一个成熟的C API，使Python扩展和原生C或C++代码能够访问NumPy的数据结构和计算设施

除了NumPy为Python带来的快速数组处理能力外，它在数据分析中的主要用途之一是作为在算法和库之间传递数据的容器。对于数值数据，NumPy数组比其他内置Python数据结构更高效地存储和操作数据。此外，用C或Fortran等低级语言编写的库可以直接操作存储在NumPy数组中的数据，而无需将数据复制到其他内存表示中。因此，许多用于Python的数值计算工具要么假设NumPy数组是主要数据结构，要么旨在与NumPy互操作。

#### pandas

pandas提供了高级数据结构和函数，旨在使处理结构化或表格数据变得直观和灵活。自2010年出现以来，它帮助Python成为一个强大而高效的数据分析环境。本书中将使用的主要pandas对象是`DataFrame`（一个具有行和列标签的表格化、面向列的数据结构）和`Series`（一个一维带标签的数组对象）。

pandas将NumPy的数组计算思想与电子表格和关系数据库（如SQL）中的数据操作能力相结合。它提供了便捷的索引功能，使你能够重塑、切片、执行聚合以及选择数据子集。由于数据操作、准备和清理是数据分析中如此重要的技能，pandas是本书的主要关注点之一。

作为背景介绍，我于2008年初在AQR资本管理公司（一家量化投资管理公司）任职期间开始构建pandas。当时，我有一系列独特的需求，而当时可用的任何单一工具都无法很好地满足：

- 支持自动或显式数据对齐的带标签轴的数据结构——这可以防止因数据未对齐以及处理来自不同来源、具有不同索引的数据而导致的常见错误
- 集成的时间序列功能
- 相同的数据结构同时处理时间序列数据和非时间序列数据
- 保留元数据的算术运算和归约操作
- 灵活处理缺失数据

#### pandas

我希望能够在一个地方完成所有这些操作，最好使用一种非常适合通用软件开发的语言。Python 是一个很好的候选语言，但当时并没有一套集成的数据结构和工具来提供这些功能。由于最初是为解决金融和商业分析问题而构建的，pandas 具有特别深入的时间序列功能，以及非常适合处理由业务流程生成的时间索引数据的工具。

2011 年和 2012 年的大部分时间里，我与前 AQR 同事 Adam Klein 和 Chang She 一起扩展了 pandas 的功能。2013 年，我不再过多参与日常项目开发，此后 pandas 成为了一个完全由社区拥有和维护的项目，拥有来自世界各地的超过 2000 名独立贡献者。

对于使用 R 语言进行统计计算的用户来说，DataFrame 这个名字会很熟悉，因为该对象是以类似的 R `data.frame` 对象命名的。与 Python 不同，数据框是 R 编程语言及其标准库的内置部分。因此，pandas 中的许多功能通常是 R 核心实现的一部分，或者由附加包提供。

pandas 这个名字本身源自 *panel data*（面板数据），这是一个计量经济学术语，指多维结构化数据集，同时也是对 *Python data analysis*（Python 数据分析）这个短语的双关。

#### matplotlib

matplotlib 是用于生成图表和其他二维数据可视化的最流行的 Python 库。它最初由 John D. Hunter 创建，现在由一个大型开发团队维护。它旨在创建适合出版的图表。虽然 Python 程序员还有其他可视化库可用，但 matplotlib 仍然被广泛使用，并且与生态系统中的其他部分集成得相当好。我认为将其作为默认可视化工具是一个安全的选择。

#### IPython 和 Jupyter

IPython 项目始于 2001 年，是 Fernando Pérez 的一个副项目，旨在创建一个更好的交互式 Python 解释器。在随后的 20 年里，它已成为现代 Python 数据栈中最重要的工具之一。虽然它本身不提供任何计算或数据分析工具，但 IPython 旨在同时服务于交互式计算和软件开发工作。它鼓励一种 *执行-探索* 的工作流程，而不是许多其他编程语言典型的 *编辑-编译-运行* 工作流程。它还提供了对操作系统 shell 和文件系统的集成访问；这在许多情况下减少了在终端窗口和 Python 会话之间切换的需要。由于大部分数据分析编码涉及探索、试错和迭代，IPython 可以帮助你更快地完成工作。

2014 年，Fernando 和 IPython 团队宣布了 Jupyter 项目，这是一个更广泛的倡议，旨在设计与语言无关的交互式计算工具。IPython 网页笔记本变成了 Jupyter notebook，现在支持超过 40 种编程语言。IPython 系统现在可以作为 *内核*（一种编程语言模式）与 Jupyter 一起使用 Python。

IPython 本身已成为更广泛的 Jupyter 开源项目的一个组成部分，该项目为交互式和探索性计算提供了一个高效的环境。它最古老和最简单的“模式”是一个增强的 Python shell，旨在加速 Python 代码的编写、测试和调试。你也可以通过 Jupyter Notebook 使用 IPython 系统，这是一个基于交互式网页的代码“笔记本”，支持数十种编程语言。IPython shell 和 Jupyter notebooks 对于数据探索和可视化特别有用。

Jupyter notebook 系统还允许你使用 Markdown 和 HTML 编写内容，为你提供了一种创建包含代码和文本的富文本文档的方法。其他编程语言也为 Jupyter 实现了内核，使你能够在 Jupyter 中使用 Python 以外的语言。

我个人在 Python 工作中经常使用 IPython 和 Jupyter，无论是运行、调试还是测试代码。

在 [GitHub 上的配套书籍材料](https://github.com) 中，你会找到包含每章所有代码示例的 Jupyter notebooks。如果你所在的地区无法访问 GitHub，你可以 [尝试 Gitee 上的镜像](https://gitee.com)。

#### SciPy

[SciPy](https://scipy.org) 是一系列软件包的集合，解决了科学计算中的许多基础问题。以下是其各个模块中包含的一些工具：

- `scipy.integrate`：数值积分例程和微分方程求解器
- `scipy.linalg`：线性代数例程和矩阵分解，扩展了 `numpy.linalg` 提供的功能
- `scipy.optimize`：函数优化器（最小化器）和求根算法
- `scipy.signal`：信号处理工具
- `scipy.sparse`：稀疏矩阵和稀疏线性系统求解器
- `scipy.special`：对 SPECFUN 的封装，这是一个实现了许多常见数学函数（如伽马函数）的 Fortran 库
- `scipy.stats`：标准连续和离散概率分布（密度函数、采样器、连续分布函数）、各种统计检验以及更多描述性统计

NumPy 和 SciPy 共同为许多传统科学计算应用提供了一个相当完整和成熟的计算基础。

#### scikit-learn

自 2010 年项目启动以来，scikit-learn 已成为 Python 程序员的首选通用机器学习工具包。截至本文撰写时，已有超过 2000 名不同的个人为该项目贡献了代码。它包含用于以下模型的子模块：

- 分类：SVM、最近邻、随机森林、逻辑回归等。
- 回归：Lasso、岭回归等。
- 聚类：k-means、谱聚类等。
- 降维：PCA、特征选择、矩阵分解等。
- 模型选择：网格搜索、交叉验证、评估指标
- 预处理：特征提取、归一化

与 pandas、statsmodels 和 IPython 一起，scikit-learn 对于使 Python 成为一种高效的数据科学编程语言至关重要。虽然我无法在本书中提供关于 scikit-learn 的全面指南，但我将简要介绍其一些模型以及如何将其与本书中介绍的其他工具结合使用。

#### statsmodels

statsmodels 是一个统计分析包，其种子工作来自斯坦福大学统计学教授 Jonathan Taylor，他实现了 R 编程语言中流行的许多回归分析模型。Skipper Seabold 和 Josef Perktold 于 2010 年正式创建了新的 statsmodels 项目，此后该项目已发展到拥有大量活跃用户和贡献者的关键规模。Nathaniel Smith 开发了 Patsy 项目，它为 statsmodels 提供了一个公式或模型规范框架，灵感来源于 R 的公式系统。

与 scikit-learn 相比，statsmodels 包含用于经典（主要是频率学派）统计和计量经济学的算法。这包括以下子模块：

- 回归模型：线性回归、广义线性模型、稳健线性模型、线性混合效应模型等。
- 方差分析（ANOVA）
- 时间序列分析：AR、ARMA、ARIMA、VAR 及其他模型
- 非参数方法：核密度估计、核回归
- 统计模型结果的可视化

statsmodels 更侧重于统计推断，为参数提供不确定性估计和 p 值。相比之下，scikit-learn 更侧重于预测。

与 scikit-learn 一样，我将简要介绍 statsmodels 以及如何将其与 NumPy 和 pandas 结合使用。

#### 其他软件包

如今在我撰写此书的2021年，还有许多其他Python库可能在关于数据科学的书籍中被讨论。这包括一些较新的项目，如TensorFlow或PyTorch，它们在机器学习或人工智能工作中已变得流行。既然现在有其他书籍更专注于这些项目，我建议使用本书来建立通用Python数据处理的基础。然后，你将能很好地准备转向更高级的资源，这些资源可能假定你具备一定的专业知识水平。

### 1.4 安装与设置

由于每个人使用Python的应用场景不同，因此没有单一的解决方案来设置Python和获取必要的附加软件包。许多读者可能没有一个完整的Python开发环境来跟随本书学习，因此我将在这里提供详细的操作系统设置说明。我将使用Miniconda，这是conda包管理器的最小化安装版本，以及`conda-forge`，这是一个基于conda的社区维护软件发行版。本书全程使用Python 3.10，但如果你在未来阅读，欢迎安装更新版本的Python。

如果由于某种原因，当你阅读时这些说明已经过时，你可以查看[本书的网站](https://example.com)，我将努力保持其更新最新的安装说明。

#### Windows上的Miniconda

要在Windows上开始，请下载适用于最新Python版本（目前是3.8）的[Miniconda安装程序](https://example.com)。我建议遵循conda网站上提供的Windows安装说明，这些说明在本书出版到你阅读期间可能已经发生变化。大多数人会选择64位版本，但如果它无法在你的Windows机器上运行，你可以安装32位版本。

当提示你是仅为当前用户安装还是为系统上的所有用户安装时，选择最适合你的选项。仅为当前用户安装就足以跟随本书学习。它还会询问你是否要将Miniconda添加到系统PATH环境变量中。如果你选择此项（我通常会这样做），那么这个Miniconda安装可能会覆盖你已安装的其他Python版本。如果你不选择，那么你需要使用安装的Windows开始菜单快捷方式才能使用这个Miniconda。这个开始菜单项可能名为“Anaconda3 (64-bit)”。

我将假设你没有将Miniconda添加到系统PATH中。要验证配置是否正确，请在开始菜单的“Anaconda3 (64-bit)”下打开“Anaconda Prompt (Miniconda3)”条目。然后尝试通过输入**python**来启动Python解释器。你应该会看到类似这样的消息：

```
(base) C:\Users\Wes>python
Python 3.8.5 [MSC v.1916 64 bit (AMD64)] :: Anaconda, Inc. on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要退出Python shell，请输入命令**exit()**并按回车键。

#### macOS上的Miniconda

下载macOS Miniconda安装程序，其名称应类似于*Miniconda3-latest-MacOSX-x86_64.pkg*。双击*.pkg*文件运行安装程序。当安装程序运行时，默认情况下它会自动在你的默认shell环境（位于*.bash_profile*文件中）配置Miniconda。该文件位于*/Users/$USER/.bash_profile*。我建议让它这样做；如果你不想允许安装程序修改你的默认shell环境，你需要查阅Miniconda文档才能继续。

要验证一切是否正常工作，请尝试在系统shell中启动Python（打开终端应用程序以获取命令提示符）：

```
$ python
Python 3.8.5 (default, Sep  4 2020, 02:22:02) 
[Clang 10.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要退出shell，请按Ctrl-D或输入`exit()`并按回车键。

#### GNU/Linux

Linux的细节会因你的Linux发行版类型而略有不同，但这里我提供了Debian、Ubuntu、CentOS和Fedora等发行版的详细信息。设置与macOS类似，只是Miniconda的安装方式不同。安装程序是一个必须在终端中执行的shell脚本。根据你使用的是32位还是64位系统，你需要安装x86（32位）或x86_64（64位）安装程序。然后你将得到一个名为类似*Miniconda3-latest-Linux-x86_64.sh*的文件。要安装它，请使用bash执行此脚本：

```
$ bash Miniconda3-latest-Linux-x86_64.sh
```

> **注意**

一些Linux发行版在其包管理器中包含了所有必需的Python包（尽管在某些情况下是过时的版本），可以使用apt等工具安装。这里描述的设置使用Miniconda，因为它既易于跨发行版重现，也更容易将软件包升级到最新版本。

你将被要求选择将Miniconda文件放在哪里。我建议将文件安装在主目录的默认位置；例如，*/home/$USER/miniconda*（当然是用你的用户名）。

安装程序会询问你是否希望修改shell脚本以自动激活Miniconda。我建议这样做（回答“yes”），以方便起见。

完成安装后，启动一个新的终端进程，并验证你是否正在使用新的Miniconda安装：

```
(base) $ which python
/home/wesm/miniconda/bin/python

(base) $ python
Python 3.8.5 (default, Sep  4 2020, 07:30:14)
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more
information.
>>>
```

> **注意**

在撰写本文时，基于ARM架构的Linux平台（相对于基于x86的）在桌面用户中并不普遍，但这在未来几年似乎可能会改变。如果你使用的是基于ARM的平台，我建议你查阅Miniconda网站或进行互联网搜索，以找到适用于你平台的最新安装说明。

#### 安装必要的软件包

现在我们已经在你的系统上设置了Miniconda，是时候安装本书中将要使用的主要软件包了。第一步是通过在shell中运行以下命令将conda-forge配置为你的默认软件包通道：

```
(base) $ conda config --add channels conda-forge
(base) $ conda config --set channel_priority strict
```

现在，我们将使用`conda create`命令创建一个新的conda“环境”，使用Python 3.8：

```
(base) $ conda create -n pydata-book python=3.8
```

在确认环境创建（回答“Y”）后，使用`conda activate`激活环境：

```
(base) $ conda activate pydata-book
(pydata-book) $
```

现在，我们将使用`conda install`安装本书中使用的基本软件包（及其依赖项）：

```
(pydata-book) $ conda install -y pandas jupyter matplotlib
```

我们还将使用一些其他软件包，但这些可以在需要时再安装。安装软件包有两种方式：`conda install`和`pip install`。使用Miniconda时应始终优先使用`conda install`，但有些软件包在conda中不可用，因此如果`conda install $package_name`失败，请尝试`pip install $package_name`。

你可以使用`conda update`命令更新软件包：

```
conda update package_name
```

pip也支持使用`--upgrade`标志进行升级：

```
pip install --upgrade package_name
```

在本书中，你将有多次机会尝试这些命令。

> **注意**

虽然你可以同时使用conda和pip来安装软件包，但你应该避免使用pip更新最初通过conda安装的软件包（反之亦然），因为这样做可能导致环境问题。我建议尽可能坚持使用conda，仅在`conda install`无法安装软件包时才回退使用pip。

#### 集成开发环境（IDE）与文本编辑器

当被问及我的标准开发环境时，我几乎总是回答“IPython 加上一个文本编辑器”。我通常编写程序，然后在 IPython 或 Jupyter 笔记本中迭代地测试和调试每个部分。能够交互式地处理数据并直观地验证特定的数据操作是否正确，这也很有用。像 pandas 和 NumPy 这样的库被设计为在 shell 中高效使用。

然而，在构建软件时，一些用户可能更喜欢使用功能更丰富的 IDE，而不是像 Emacs 或 Vim 这样开箱即提供更简约环境的编辑器。以下是一些你可以探索的选择：

- PyDev（免费），一个基于 Eclipse 平台构建的 IDE
- JetBrains 的 PyCharm（商业用户需订阅，开源开发者免费）
- Visual Studio 的 Python 工具（适用于 Windows 用户）
- Spyder（免费），一个目前随 Anaconda 一起分发的 IDE
- Komodo IDE（商业软件）

由于 Python 的流行，大多数文本编辑器，如 VS Code 和 Sublime Text 2，都提供了出色的 Python 支持。

### 1.5 社区与会议

除了互联网搜索，各种与科学和数据相关的 Python 邮件列表通常都很有帮助，并且对问题响应迅速。以下是一些值得关注的：

- pydata：一个用于 Python 数据分析和 pandas 相关问题的 Google Group 列表
- pystatsmodels：用于 statsmodels 或 pandas 相关问题
- scikit-learn（*scikit-learn@python.org*）和 Python 机器学习的邮件列表
- numpy-discussion：用于 NumPy 相关问题
- scipy-user：用于一般的 SciPy 或科学 Python 问题

我特意没有发布这些列表的 URL，以防它们发生变化。通过互联网搜索可以轻松找到它们。

每年，世界各地都会举办许多面向 Python 程序员的会议。如果你想与其他有共同兴趣的 Python 程序员建立联系，我鼓励你探索参加一次会议（如果可能的话）。许多会议为那些无法负担入场费或前往会议费用的人提供经济支持。以下是一些值得考虑的会议：

- PyCon 和 EuroPython：分别是北美和欧洲的两个主要通用 Python 会议
- SciPy 和 EuroSciPy：分别是北美和欧洲的面向科学计算的会议
- PyData：一系列面向数据科学和数据分析用例的区域性会议
- 国际和区域性 PyCon 会议（完整列表请参见 [https://pycon.org](https://pycon.org)）

### 1.6 本书导航

如果你以前从未用 Python 编程过，你会想花些时间阅读第 2 章和第 3 章，我在那里放置了一个关于 Python 语言特性以及 IPython shell 和 Jupyter 笔记本的精简教程。这些是本书其余部分的先决知识。如果你已经有 Python 经验，你可以选择略读或跳过这些章节。

接下来，我简要介绍了 NumPy 的关键特性，将更高级的 NumPy 用法留到附录 A。然后，我介绍了 pandas，并将本书的其余部分用于应用 pandas、NumPy 和 matplotlib（用于可视化）的数据分析主题。我以增量的方式组织了材料，尽管章节之间偶尔会有一些轻微的交叉，有些情况下会使用尚未介绍的概念。

虽然读者可能有许多不同的最终目标，但所需的任务通常可以分为几个不同的大类：

*与外部世界交互*
读取和写入各种文件格式和数据存储

*准备*
清理、整理、合并、规范化、重塑、切片和切块，以及转换数据以进行分析

*转换*
对数据集组应用数学和统计操作以派生新数据集（例如，按分组变量聚合大表）

*建模与计算*
将你的数据连接到统计模型、机器学习算法或其他计算工具

*呈现*
创建交互式或静态的图形可视化或文本摘要

#### 代码示例

本书中的大多数代码示例都显示了输入和输出，就像在 IPython shell 或 Jupyter 笔记本中执行时一样：

```
In [5]: CODE EXAMPLE
Out[5]: OUTPUT
```

当你看到这样的代码示例时，其意图是让你在编码环境中的 `In` 块中输入示例代码，并通过按 Enter 键（或在 Jupyter 中按 Shift-Enter）来执行它。你应该看到与 `Out` 块中显示的类似的输出。

#### 示例数据

每章示例的数据集托管在一个 [GitHub 仓库](https://github.com)（如果你无法访问 GitHub，则托管在 [Gitee 镜像](https://gitee.com)）。你可以通过在命令行上使用 Git 版本控制系统或从网站下载仓库的 zip 文件来下载这些数据。如果你遇到问题，请访问[本书网站](https://example.com)获取有关获取本书材料的最新说明。

> **注意**

某些国家的读者可能无法访问 GitHub；如果这适用于你，请访问我的网站寻求帮助。

我已尽一切努力确保包含重现示例所需的一切，但我可能犯了一些错误或遗漏。如果是这样，请给我发电子邮件：book@wesmckinney.com。报告书中错误的最佳方式是在 [O'Reilly 网站上的勘误页面](https://example.com)。

#### 导入约定

Python 社区为常用模块采用了一些命名约定：

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
import statsmodels as sm
```

这意味着当你看到 `np.arange` 时，这是对 NumPy 中 `arange` 函数的引用。这样做是因为在 Python 软件开发中，从像 NumPy 这样的大型包中导入所有内容（`from numpy import *`）被认为是不好的做法。

# 第 2 章 Python 语言基础、IPython 和 Jupyter 笔记本

> ### 给早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早形式中获得它们——作者在写作时的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 2 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中缺少材料，请联系编辑 arufino@oreilly.com。

当我在 2011 年和 2012 年撰写本书第一版时，关于在 Python 中进行数据分析的可用资源较少。这在一定程度上是一个鸡生蛋蛋生鸡的问题；我们现在认为理所当然的许多库，如 pandas、scikit-learn 和 statsmodels，在当时相对不成熟。现在在 2021 年，关于数据科学、数据分析和机器学习的文献日益增多，补充了之前针对计算科学家、物理学家和其他研究领域专业人士的通用科学计算著作。还有一些关于学习 Python 编程语言本身和成为有效软件工程师的优秀书籍。

由于本书旨在作为在 Python 中处理数据的入门教材，我认为从数据操作的角度对 Python 内置数据结构和库的一些最重要特性进行独立概述是有价值的。因此，我将在本章和第 3 章中只提供足够的信息，使你能够跟上本书的其余部分。

本书的大部分内容侧重于基于表格的分析和数据准备工具，用于处理足够小以适合你的个人计算机的数据集。为了使用这些工具，你有时必须进行一些整理，将杂乱的数据整理成更整齐的表格（或*结构化*）形式。幸运的是，Python 是做这件事的理想语言。你对 Python 语言及其内置数据类型的熟练程度越高，你就越容易为分析准备新的数据集。

本书中的一些工具最好从实时的 IPython 或 Jupyter 会话中探索。一旦你学会了如何启动 IPython 和 Jupyter，我建议你跟着示例操作，这样你就可以进行实验并尝试不同的事情。就像任何基于键盘的控制台环境一样，为常用命令培养肌肉记忆也是学习曲线的一部分。

> **注意**

本章未涵盖一些 Python 入门概念，如类和面向对象编程，你可能会发现它们在你涉足 Python 数据分析时很有用。

为了加深你的 Python 语言知识，我建议你用[官方 Python 教程](https://docs.python.org/3/tutorial/)来补充本章，并可能参考许多关于通用 Python 编程的优秀书籍之一。以下是一些建议供你入门：

- *Python Cookbook*，第三版，作者 David Beazley 和 Brian K. Jones（O'Reilly）
- *Fluent Python*，作者 Luciano Ramalho（O'Reilly）
- *Effective Python*，作者 Brett Slatkin（Pearson）

## 2.1 Python 解释器

Python 是一种*解释型*语言。Python 解释器通过一次执行一条语句来运行程序。标准的交互式 Python 解释器可以在命令行中使用 `python` 命令调用：

```
$ python
Python 3.8.6 | packaged by conda-forge | (default, Jan 25 2021, 23:22:12)
[Clang 11.0.1 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> a = 5
>>> print(a)
5
```

你看到的 `>>>` 是*提示符*，你将在此输入代码表达式。要退出 Python 解释器，可以输入 `exit()` 或按 Ctrl-D。

运行 Python 程序就像调用 `python` 并将 `.py` 文件作为第一个参数一样简单。假设我们创建了内容如下的 *hello_world.py* 文件：

```
print('Hello world')
```

你可以通过执行以下命令来运行它（*hello_world.py* 文件必须在你当前的工作终端目录中）：

```
$ python hello_world.py
Hello world
```

虽然一些 Python 程序员以这种方式执行所有 Python 代码，但从事数据分析或科学计算的人会使用 IPython（一个增强的 Python 解释器）或 Jupyter notebooks（最初在 IPython 项目中创建的基于 Web 的代码笔记本）。本章将介绍如何使用 IPython 和 Jupyter，并在附录 A 中更深入地探讨 IPython 的功能。当你使用 `%run` 命令时，IPython 会在同一进程中执行指定文件中的代码，使你能够在完成后交互式地探索结果：

```
$ ipython
Python 3.8.6 | packaged by conda-forge | (default, Jan 25 2021, 23:22:12)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.20.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: %run hello_world.py
Hello world

In [2]:
```

默认的 IPython 提示符采用带编号的 `In [2]:` 风格，与标准的 `>>>` 提示符不同。

## 2.2 IPython 基础

在本节中，我们将帮助你快速上手 IPython shell 和 Jupyter notebook，并介绍一些基本概念。

### 运行 IPython Shell

你可以在命令行中像启动常规 Python 解释器一样启动 IPython shell，只是使用 `ipython` 命令：

```
$ ipython
Python 3.8.6 | packaged by conda-forge | (default, Jan 25 2021, 23:22:12)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.20.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: a = 5

In [2]: a
Out[2]: 5
```

你可以通过输入任意 Python 语句并按 Return（或 Enter）键来执行它们。当你在 IPython 中只输入一个变量时，它会渲染该对象的字符串表示形式：

```
In [5]: import numpy as np

In [6]: data = {i : np.random.standard_normal() for i in range(7)}

In [7]: data
Out[7]:
{0: -0.20470765948471295,
 1: 0.47894333805754824,
 2: -0.5194387150567381,
 3: -0.55573030434749,
 4: 1.9657805725027142,
 5: 1.3934058329729904,
 6: 0.09290787674371767}
```

前两行是 Python 代码语句；第二条语句创建了一个名为 `data` 的变量，它引用一个新创建的 Python 字典。最后一行在控制台中打印 `data` 的值。

许多 Python 对象会被格式化得更易读，即*美化打印*，这与使用 `print` 的普通打印不同。如果你在标准 Python 解释器中打印上面的 `data` 变量，它的可读性会差很多：

```
>>> from numpy.random import randn
>>> data = {i : randn() for i in range(7)}
>>> print(data)
{0: -1.5948255432744511, 1: 0.10569006472787983, 2: 1.972367135977295,
3: 0.15455217573074576, 4: -0.24058577449429575, 5: -1.2904897053651216,
6: 0.3308507317325902}
```

IPython 还提供了执行任意代码块（通过一种略显高级的复制粘贴方式）和整个 Python 脚本的功能。你也可以使用 Jupyter notebook 来处理更大的代码块，我们很快就会看到。

### 运行 Jupyter Notebook

Jupyter 项目的主要组件之一是 *notebook*，这是一种用于代码、文本（包括 Markdown）、数据可视化和其他输出的交互式文档。Jupyter notebook 与 *kernels*（内核）交互，内核是针对不同编程语言的 Jupyter 交互式计算协议的具体实现。Python 的 Jupyter 内核使用 IPython 系统作为其底层行为。

要启动 Jupyter，请在终端中运行命令 `jupyter notebook`：

```
$ jupyter notebook
[I 15:20:52.739 NotebookApp] Serving notebooks from local directory:
    /home/wesm/code/pydata-book
[I 15:20:52.739 NotebookApp] 0 active kernels
[I 15:20:52.739 NotebookApp] The Jupyter Notebook is running at:
    http://localhost:8888/
[I 15:20:52.740 NotebookApp] Use Control-C to stop this server and shut down
all kernels (twice to skip confirmation).
Created new window in existing browser session.
```

在许多平台上，Jupyter 会自动在你的默认 Web 浏览器中打开（除非你使用 `--no-browser` 启动它）。否则，你可以导航到启动 notebook 时打印的 HTTP 地址，这里是 `http://localhost:8888/`。参见**图 2-1**，了解它在 Google Chrome 中的样子。

> **注意**
> 许多人将 Jupyter 用作本地计算环境，但它也可以部署在服务器上并远程访问。我不会在此详细介绍这些细节，但如果你有相关需求，鼓励你在网上探索这个主题。

![](img/e0aed924a7c8ad029619b83820f6e774_42_0.png)

Files Running Clusters

Select items to perform actions on them.

Upload New

+   - ch02
- ch03
- ch06
- ch07
- ch08
- ch09
- ch11
- ch13
- appendix_python.ipynb
- ch02.ipynb
- ch04.ipynb
- ch05.ipynb
- ch06.ipynb
- ch07.ipynb
- ch08.ipynb

图 2-1. Jupyter notebook 登录页面

要创建一个新的 notebook，请单击 New 按钮并选择“Python 3”选项。你应该会看到类似图 2-2 的内容。如果这是你第一次使用，尝试单击空的代码“单元格”并输入一行 Python 代码。然后按 Shift-Enter 执行它。

![](img/e0aed924a7c8ad029619b83820f6e774_43_0.png)

图 2-2. Jupyter 新 notebook 视图

当你保存 notebook（参见 notebook File 菜单下的“Save and Checkpoint”）时，它会创建一个扩展名为 .ipynb 的文件。这是一种自包含的文件格式，包含当前 notebook 中的所有内容（包括任何已计算的代码输出）。其他 Jupyter 用户可以加载和编辑这些文件。要加载现有的 notebook，请将文件放在你启动 notebook 进程的同一目录中（或其子文件夹中），然后从登录页面双击其名称。你可以尝试使用我 GitHub 上 *wesm/pydata-book* 仓库中的 notebook。参见图 2-3。

虽然 Jupyter notebook 可能感觉与 IPython shell 是不同的体验，但本章中几乎所有的命令和工具都可以在任一环境中使用。

### 入门示例

#### 1.usa.gov 来自 bit.ly 的数据

```
%pwd
```

```
path = 'ch02/usagov_bitly_data2012-03-16-1331923249.txt'
```

```
open(path).readline()
```

```
import json
path = 'ch02/usagov_bitly_data2012-03-16-1331923249.txt'
records = [json.loads(line) for line in open(path)]
```

```
records[0]
```

```
records[0]['tz']
```

```
print(records[0]['tz'])
```

#### 在纯 Python 中统计时区

图 2-3. 现有 notebook 的 Jupyter 示例视图

### Tab 补全

表面上看，IPython shell 像是标准终端 Python 解释器（通过 `python` 调用）的一个外观不同的版本。与标准 Python shell 相比，一个主要的改进是 *tab 补全*，这在许多 IDE 或其他交互式计算分析环境中都能找到。在 shell 中输入表达式时，按 Tab 键会搜索命名空间中与你已输入字符匹配的任何变量（对象、函数等），并在方便的下拉菜单中显示结果：

```
In [1]: an_apple = 27

In [2]: an_example = 42

In [3]: an<Tab>
an_apple    and         an_example  any
```

在这个例子中，请注意 IPython 显示了我定义的两个变量以及 Python 关键字 `and` 和内置函数 `any`。此外，你也可以在输入句点后补全任何对象的方法和属性：

```
In [3]: b = [1, 2, 3]

In [4]: b.<Tab>
b.append  b.count    b.insert   b.reverse
b.clear   b.extend   b.pop      b.sort
b.copy    b.index    b.remove
```

模块也是如此：

```
In [1]: import datetime

In [2]: datetime.<Tab>
datetime.date          datetime.MAXYEAR       datetime.timedelta
```

### 内省

在变量前或后使用问号（?）可以显示关于该对象的一些通用信息：

```
In [1]: b = [1, 2, 3]

In [2]: b?
Type:        list
String form: [1, 2, 3]
Length:      3
Docstring:
Built-in mutable sequence.

If no argument is given, the constructor creates a new empty
list.
The argument must be an iterable if specified.

In [3]: print?
Docstring:
print(value, ..., sep=' ', end='\n', file=sys.stdout,
flush=False)

Prints the values to a stream, or to sys.stdout by default.
Optional keyword arguments:
file:  a file-like object (stream); defaults to the current
sys.stdout.
sep:   string inserted between values, default a space.
end:   string appended after the last value, default a newline.
flush: whether to forcibly flush the stream.
Type:      builtin_function_or_method
```

这被称为*对象内省*。如果对象是函数或实例方法，并且定义了文档字符串，那么它也会被显示出来。假设我们编写了以下函数（你可以在 IPython 或 Jupyter 中重现）：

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

然后使用 ? 就会显示文档字符串：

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

使用 ?? 还会尽可能显示函数的源代码：

```
In [7]: add_numbers??
Signature: add_numbers(a, b)
Source:
def add_numbers(a, b):
    """
    Add two numbers together

    Returns
    -------
    the_sum : type of arguments
    """
    return a + b
File:        <ipython-input-9-6a548a216e27>
Type:        function
```

? 还有一个最终用途，即以类似于标准 Unix 或 Windows 命令行的方式搜索 IPython 命名空间。将一些字符与通配符（*）组合使用，将显示所有匹配该通配符表达式的名称。例如，我们可以获取 NumPy 顶级命名空间中所有包含 `load` 的函数列表：

```
In [10]: np.*load*?
np.__loader__
np.load
np.loads
np.loadtxt
```

### %run 命令

你可以使用 `%run` 命令在 IPython 会话的环境中将任何文件作为 Python 程序运行。假设你有一个存储在 `ipython_script_test.py` 中的简单脚本：

```
def f(x, y, z):
    return (x + y) / z

a = 5
b = 6
c = 7.5

result = f(a, b, c)
```

你可以通过将文件名传递给 `%run` 来执行它：

```
In [14]: %run ipython_script_test.py
```

该脚本在*空命名空间*中运行（没有导入或定义其他变量），因此其行为应与在命令行上使用 `python script.py` 运行程序相同。文件中定义的所有变量（导入、函数和全局变量）（直到引发异常，如果有的话）随后都可在 IPython shell 中访问：

```
In [15]: c
Out [15]: 7.5

In [16]: result
Out[16]: 1.4666666666666666
```

如果 Python 脚本期望命令行参数（在 `sys.argv` 中查找），则可以在文件路径之后传递这些参数，就像在命令行上运行一样。

> **注意**

如果你想让脚本访问已在交互式 IPython 命名空间中定义的变量，请使用 `%run -i` 而不是普通的 `%run`。

在 Jupyter notebook 中，你也可以使用相关的 `%load` 魔术函数，它将脚本导入到代码单元格中：

```
>>> %load ipython_script_test.py

def f(x, y, z):
    return (x + y) / z

a = 5
b = 6
c = 7.5

result = f(a, b, c)
```

### 中断正在运行的代码

在任何代码运行时按下 Ctrl-C，无论是通过 `%run` 运行的脚本还是长时间运行的命令，都会引发 `KeyboardInterrupt`。这将导致几乎所有 Python 程序立即停止，但在某些特殊情况下除外。

> 警告

当一段 Python 代码调用了某些已编译的扩展模块时，按下 Ctrl-C 并不总是会导致程序执行立即停止。在这种情况下，你必须等待控制权返回给 Python 解释器，或者在更糟糕的情况下，在操作系统中强制终止 Python 进程（例如在 Windows 上使用任务管理器或在 Linux 上使用 `kill` 命令）。

### 从剪贴板执行代码

如果你使用的是 Jupyter notebook，你可以将代码复制并粘贴到任何代码单元格中并执行它。也可以在 IPython shell 中从剪贴板运行代码。假设你在其他应用程序中有以下代码：

```
x = 5
y = 7
if x > 5:
    x += 1

    y = 8
```

最万无一失的方法是使用 `%paste` 和 `%cpaste` 魔术函数（注意这在 Jupyter 中不起作用）。`%paste` 会获取剪贴板中的任何文本，并将其作为单个块在 shell 中执行：

```
In [17]: %paste
x = 5
y = 7
if x > 5:
    x += 1

    y = 8
## -- End pasted text --
```

`%cpaste` 类似，不同之处在于它提供了一个特殊的提示符用于粘贴代码：

```
In [18]: %cpaste
Pasting code; enter '--' alone on a line to stop or use Ctrl-D.
:x = 5
:y = 7
:if x > 5:
:    x += 1
:
:    y = 8
:--
```

使用 `%cpaste` 块，你可以自由地粘贴任意多的代码，然后再执行它。你可能会决定使用 `%cpaste`，以便在执行之前查看粘贴的代码。如果不小心粘贴了错误的代码，你可以通过按 Ctrl-C 退出 `%cpaste` 提示符。

### 终端键盘快捷键

IPython 有许多用于导航提示符（这对于 Emacs 文本编辑器或 Unix bash shell 的用户来说很熟悉）和与 shell 命令历史记录交互的键盘快捷键。表 2-1 总结了一些最常用的快捷键。有关其中一些快捷键（如光标移动）的说明，请参见图 2-5。

#### 表 2-1. 标准 IPython 键盘快捷键

| 键盘快捷键 | 描述 |
| :--- | :--- |
| Ctrl-P 或向上箭头 | 在命令历史记录中向后搜索以当前输入文本开头的命令 |
| Ctrl-N 或向下箭头 | 在命令历史记录中向前搜索以当前输入文本开头的命令 |
| Ctrl-R | Readline 风格的反向历史记录搜索（部分匹配） |
| Ctrl-Shift-V | 从剪贴板粘贴文本 |
| Ctrl-C | 中断当前正在执行的代码 |
| Ctrl-A | 将光标移动到行首 |
| Ctrl-E | 将光标移动到行尾 |
| Ctrl-K | 删除从光标到行尾的文本 |
| Ctrl-U | 丢弃当前行上的所有文本 |
| Ctrl-F | 将光标向前移动一个字符 |
| Ctrl-B | 将光标向后移动一个字符 |
| Ctrl-L | 清屏 |

请注意，Jupyter notebook 有一套基本独立的用于导航和编辑的键盘快捷键。由于这些快捷键比 IPython 的快捷键发展得更快，我鼓励你探索 Jupyter notebook 菜单中的集成帮助系统。

### 关于魔术命令

IPython 的特殊命令（不是 Python 本身内置的）被称为“魔术”命令。这些命令旨在简化常见任务，并使你能够轻松控制 IPython 系统的行为。任何以百分号 % 为前缀的命令都是魔术命令。例如，你可以使用 `%timeit` 魔术函数（稍后将更详细地讨论）来检查任何 Python 语句（如矩阵乘法）的执行时间：

在 [20]: a = np.random.standard_normal((100, 100))

In [20]: %timeit np.dot(a, a)
92.5 µs ± 3.43 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)

魔术命令可以被视为在 IPython 系统内运行的命令行程序。其中许多命令都有额外的“命令行”选项，正如你可能预料的那样，这些选项都可以使用 `?` 来查看：

In [21]: %debug?
Docstring:
::

  %debug [--breakpoint FILE:LINE] [statement [statement ...]]

激活交互式调试器。

此魔术命令支持两种激活调试器的方式。
一种**是**在执行代码前激活调试器。这样，你可以设置一个**断**点，**从该点**开始逐步执行代码。你可以通过提供要执行的语句**以及**可选的断点来使用此模式。

另一种**是**以事后剖析模式激活调试器。你可以简单地运行 `%debug` 而不带任何参数来激活此模式。如果刚刚发生异常，这将允许你交互式地检查其堆栈帧。请注意，这始终只对最近一次发生的追溯有效，因此你必须在希望检查的异常触发后立即调用此命令，因为**如果**另一个异常发生，它会覆盖前一个。

如果你希望 IPython 在每次异常时自动执行此操作，请参阅 `%pdb` 魔术命令**以**获取更多详情。

.. versionchanged:: 7.3
    运行代码时，用户变量不再被展开，魔术行**始终**保持未修改状态。

位置参数：
statement 在调试器中运行的代码。在单元魔术模式下，你可以省略此参数。

可选参数：
    --breakpoint <FILE:LINE>, -b <FILE:LINE>
        在 FILE 的 LINE 处设置**断**点。

魔术函数默认可以不使用百分号调用，只要没有定义与该魔术函数同名的变量。此功能称为 *automagic*，可以通过 `%automagic` 启用或禁用。

一些魔术函数的行为类似于 Python 函数，其输出可以赋值给一个变量：

In [22]: %pwd
Out[22]: '/home/wesm/code/pydata-book'

In [23]: foo = %pwd

In [24]: foo
Out[24]: '/home/wesm/code/pydata-book'

由于 IPython 的文档可以从系统内部访问，我鼓励你通过输入 `%quickref` 或 `%magic` 来探索所有可用的特殊命令。**表 2-2** 突出显示了在 IPython 中进行交互式计算和 Python 开发时最关键的一些命令。

#### 表 2-2. 一些常用的 IPython 魔术命令

| 命令 | 描述 |
| :--- | :--- |
| `%quickref` | 显示 IPython 快速参考卡 |
| `%magic` | 显示所有可用魔术命令的详细文档 |
| `%debug` | 在最后一个异常追溯的底部进入交互式调试器 |
| `%hist` | 打印命令输入（以及可选的输出）历史记录 |
| `%pdb` | 在任何异常后自动进入调试器 |
| `%paste` | 执行剪贴板中预格式化的 Python 代码 |
| `%cpaste` | 打开一个特殊提示符，用于手动粘贴要执行的 Python 代码 |
| `%reset` | 删除交互式命名空间中定义的所有变量/名称 |
| `%page OBJECT` | 美化打印对象并通过分页器显示它 |
| `%run script.py` | 在 IPython 中运行 Python 脚本 |
| `%prun statement` | 使用 `cProfile` 执行 `statement` 并报告分析器输出 |
| `%time statement` | 报告单个语句的执行时间 |
| `%timeit statement` | 多次运行一个语句以计算平均执行时间；对于计时执行时间非常短的代码很有用 |
| `%who, %who_ls, %whos` | 显示交互式命名空间中定义的变量，提供不同级别的信息/详细程度 |
| `%xdel variable` | 删除一个变量并尝试清除 IPython 内部结构中对该对象的所有引用 |

### Matplotlib 集成

IPython 在分析计算中受欢迎的一个原因是它与数据可视化和其他用户界面库（如 matplotlib）集成良好。如果你以前从未使用过 matplotlib，请不要担心；本书后面将更详细地讨论它。`%matplotlib` 魔术函数配置其与 IPython shell 或 Jupyter notebook 的集成。这很重要，因为否则你创建的绘图要么不会出现（notebook），要么会控制会话直到关闭（shell）。

在 IPython shell 中，运行 `%matplotlib` 会设置集成，这样你就可以创建多个绘图窗口而不会干扰控制台会话：

In [26]: %matplotlib
Using matplotlib backend: Qt5Agg

在 Jupyter 中，命令略有不同（图 2-6）：

In [26]: %matplotlib inline

In [14]: %matplotlib inline

In [15]: import matplotlib.pyplot as plt
plt.plot(np.random.randn(50).cumsum())

Out[15]: [<matplotlib.lines.Line2D at 0x7f828f0497f0>]

![](img/e0aed924a7c8ad029619b83820f6e774_59_0.png)

图 2-6. Jupyter 内联 matplotlib 绘图

## 2.3 Python 语言基础

在本节中，我将概述 Python 编程的基本概念和语言机制。在下一章中，我将更详细地介绍 Python 的数据结构、函数和其他内置工具。

### 语言语义

Python 语言设计的特点是强调可读性、简洁性和明确性。有些人甚至将其比作“可执行的伪代码。”

#### 缩进，而非花括号

Python 使用空白字符（制表符或空格）来构建代码，而不是像许多其他语言（如 R、C++、Java 和 Perl）那样使用花括号。考虑一个排序算法中的 `for` 循环：

for x in array:
    if x < pivot:
        less.append(x)
    else:
        greater.append(x)

冒号表示缩进代码块的开始，之后所有代码必须缩进相同的量，直到代码块结束。

无论你喜欢与否，显著的空白字符对 Python 程序员来说都是一个事实。虽然一开始可能看起来很陌生，但希望你能逐渐习惯。

> **注意**

我强烈建议使用 *四个空格* 作为默认缩进，并用四个空格替换制表符。许多文本编辑器都有一个设置，可以自动将制表符替换为空格（请这样做！）。有些人使用制表符或不同数量的空格，两个空格也并不少见。总的来说，四个空格是绝大多数 Python 程序员采用的标准（特别是，这是 PEP 8，即官方 Python 风格指南中推荐的），因此我建议在没有充分理由的情况下这样做。

正如你现在所看到的，Python 语句也不需要用分号结束。但是，可以使用分号来分隔单行上的多个语句：

a = 5; b = 6; c = 7

在 Python 中，将多个语句放在一行通常是不鼓励的，因为它会降低代码的可读性。

#### 一切都是对象

Python 语言的一个重要特点是其 *对象模型* 的一致性。每个数字、字符串、数据结构、函数、类、模块等等，在 Python 解释器中都存在于自己的“盒子”中，这被称为 *Python 对象*。每个对象都有一个关联的 *类型*（例如，*整数*、*字符串* 或 *函数*）和内部数据。在实践中，这使得语言非常灵活，因为即使是函数也可以像任何其他对象一样对待。

#### 注释

任何以井号（#）开头的文本都会被 Python 解释器忽略。这通常用于向代码添加注释。有时你可能还想排除某些代码块而不删除它们。一种解决方案是 *注释掉* 代码：

results = []
for line in file_handle:
    # keep the empty lines for now
    # if len(line) == 0:
    #     continue
    results.append(line.replace('foo', 'bar'))

注释也可以出现在一行执行代码之后。虽然一些程序员更喜欢将注释放在特定代码行的前面，但有时这也很有用：

print("Reached this line")  # Simple status report

#### 函数和对象方法调用

你使用括号调用函数，并传递零个或多个参数，可选地将返回值赋给一个变量：

result = f(x, y, z)
g()

Python 中几乎每个对象都有附加的函数，称为 *方法*，这些方法可以访问对象的内部内容。你可以使用以下语法调用它们：

#### 变量与参数传递

在Python中为变量（或*名称*）赋值时，你实际上是在创建一个指向等号右侧对象的*引用*。从实际应用的角度来看，考虑一个整数列表：

```
In [8]: a = [1, 2, 3]
```

假设我们将`a`赋值给一个新变量`b`：

```
In [9]: b = a

In [10]: b
Out[10]: [1, 2, 3]
```

在某些语言中，对`b`的赋值会导致数据`[1, 2, 3]`被复制。而在Python中，`a`和`b`实际上现在指向同一个对象，即原始列表`[1, 2, 3]`（参见**图2-7**的示意图）。你可以通过向`a`追加一个元素然后检查`b`来证明这一点：

```
In [11]: a.append(4)

In [12]: b
Out[12]: [1, 2, 3, 4]
```

![](img/e0aed924a7c8ad029619b83820f6e774_63_0.png)

图2-7. 同一对象的两个引用

理解Python中引用的语义，以及数据何时、如何以及为何被复制，在处理Python中的大型数据集时尤为重要。

> **注意**

赋值也被称为*绑定*，因为我们是将一个名称绑定到一个对象。已被赋值的变量名有时也被称为绑定变量。

当你将对象作为参数传递给函数时，会创建新的局部变量来引用原始对象，而不会进行任何复制。如果你在函数内部将一个新对象绑定到一个变量，这不会覆盖函数“作用域”（即“父作用域”）之外的同名变量。因此，有可能修改可变参数的内部内容。假设我们有以下函数：

```python
def append_element(some_list, element):
    some_list.append(element)
```

那么我们有：

```
In [27]: data = [1, 2, 3]

In [28]: append_element(data, 4)

In [29]: data
Out[29]: [1, 2, 3, 4]
```

#### 动态引用，强类型

与许多编译型语言（如Java和C++）不同，Python中的对象*引用*没有固有的类型与之关联。以下代码没有问题：

```
In [13]: a = 5

In [14]: type(a)
Out[14]: int

In [15]: a = 'foo'

In [16]: type(a)
Out[16]: str
```

变量是特定命名空间中对象的名称；类型信息存储在对象本身。一些观察者可能草率地得出结论，认为Python不是一种“类型化语言”。这是不正确的；考虑这个例子：

```
In [17]: '5' + 5
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-17-4dd8efb5fac1> in <module>
----> 1 '5' + 5

TypeError: can only concatenate str (not "int") to str
```

在某些语言中，如Visual Basic，字符串'5'可能会被隐式转换（或*强制转换*）为整数，从而得到10。而在其他语言中，如JavaScript，整数5可能会被强制转换为字符串，得到连接后的字符串'55'。在这方面，Python被认为是一种*强类型*语言，这意味着每个对象都有一个特定的类型（或*类*），隐式转换只会在某些明显的情况下发生，例如以下情况：

```
In [18]: a = 4.5

In [19]: b = 2

#### 字符串格式化，稍后介绍
In [20]: print(f'a is {type(a)}, b is {type(b)}')
a is <class 'float'>, b is <class 'int'>

In [21]: a / b
Out[21]: 2.25
```

了解对象的类型很重要，并且能够编写处理多种不同类型输入的函数非常有用。你可以使用`isinstance`函数检查一个对象是否是特定类型的实例：

```
In [22]: a = 5

In [23]: isinstance(a, int)
Out[23]: True
```

如果你想检查对象的类型是否在给定的类型元组中，`isinstance`可以接受一个类型元组：

```
In [24]: a = 5; b = 4.5

In [25]: isinstance(a, (int, float))
Out[25]: True

In [26]: isinstance(b, (int, float))
Out[26]: True
```

#### 属性和方法

Python中的对象通常既有属性（存储在对象“内部”的其他Python对象），也有方法（与对象关联的函数，可以访问对象的内部数据）。两者都通过语法`obj.attribute_name`来访问：

```
In [1]: a = 'foo'

In [2]: a.<Press Tab>
a.capitalize  a.format     a.isupper    a.rindex     a.strip
a.center      a.index      a.join       a.rjust
a.swapcase
a.count       a.isalnum    a.ljust      a.rpartition a.title
a.decode      a.isalpha    a.lower      a.rsplit
a.translate
a.encode      a.isdigit    a.lstrip     a.rstrip     a.upper
a.endswith     a.islower    a.partition   a.split      a.zfill
a.expandtabs  a.isspace    a.replace    a.splitlines
a.find        a.istitle    a.rfind      a.startswith
```

属性和方法也可以通过`getattr`函数按名称访问：

```
In [28]: getattr(a, 'split')
Out[28]: <function str.split(sep=None, maxsplit=-1)>
```

在其他语言中，按名称访问对象通常被称为“反射”。虽然本书不会广泛使用`getattr`及其相关函数`hasattr`和`setattr`，但它们可以非常有效地用于编写通用、可重用的代码。

#### 鸭子类型

通常你可能不关心对象的类型，而只关心它是否具有某些方法或行为。这有时被称为“鸭子类型”，源于谚语“如果它走起来像鸭子，叫起来也像鸭子，那么它就是鸭子”。例如，你可以验证一个对象是否可迭代，如果它实现了*迭代器协议*。对于许多对象，这意味着它有一个`__iter__`“魔术方法”，不过另一种更好的检查方法是尝试使用`iter`函数：

```python
def isiterable(obj):
    try:
        iter(obj)
        return True
    except TypeError: # 不可迭代
        return False
```

这个函数对于字符串以及大多数Python集合类型都会返回True：

```python
In [30]: isiterable('a string')
Out[30]: True

In [31]: isiterable([1, 2, 3])
Out[31]: True

In [32]: isiterable(5)
Out[32]: False
```

我经常使用这个功能的地方是编写可以接受多种输入的函数。一个常见的情况是编写一个可以接受任何类型序列（列表、元组、ndarray）甚至迭代器的函数。你可以先检查对象是否是列表（或NumPy数组），如果不是，则将其转换为列表：

```python
if not isinstance(x, list) and isiterable(x):
    x = list(x)
```

#### 导入

在Python中，*模块*只是一个包含Python代码的.py扩展名文件。假设我们有以下模块：

```python
# some_module.py
PI = 3.14159

def f(x):
    return x + 2

def g(a, b):
    return a + b
```

如果我们想从同一目录中的另一个文件访问*some_module.py*中定义的变量和函数，我们可以这样做：

```python
import some_module
result = some_module.f(5)
pi = some_module.PI
```

或者等效地：

```python
from some_module import f, g, PI
result = g(5, PI)
```

通过使用`as`关键字，你可以为导入的模块指定不同的变量名：

```python
import some_module as sm
from some_module import PI as pi, g as gf

r1 = sm.f(pi)
r2 = gf(6, pi)
```

#### 二元运算符和比较

大多数二元数学运算和比较使用其他编程语言中常见的数学语法：

```
In [33]: 5 - 7
Out[33]: -2

In [34]: 12 + 21.5
Out[34]: 33.5

In [35]: 5 <= 2
Out[35]: False
```

所有可用的二元运算符请参见表2-3。

要检查两个变量是否指向同一个对象，请使用`is`关键字。类似地，可以使用`is not`来检查两个对象是否不同：

```
In [36]: a = [1, 2, 3]

In [37]: b = a

In [38]: c = list(a)

In [39]: a is b
Out[39]: True

In [40]: a is not c
Out[40]: True
```

由于`list`函数总是创建一个新的Python列表（即副本），我们可以确定`c`与`a`是不同的。使用`is`进行比较与`==`运算符不同，因为在这种情况下我们有：

```
In [41]: a == c
Out[41]: True
```

`is`和`is not`的一个常见用途是检查变量是否为`None`，因为`None`只有一个实例：

```
In [42]: a = None

In [43]: a is None
Out[43]: True
```

##### 表 2-3. 二元运算符

| 运算 | 描述 |
| :--- | :--- |
| `a + b` | 将 `a` 和 `b` 相加 |
| `a - b` | 从 `a` 中减去 `b` |
| `a * b` | 将 `a` 乘以 `b` |
| `a / b` | 将 `a` 除以 `b` |
| `a // b` | 将 `a` 除以 `b` 并向下取整，丢弃任何小数余数 |
| `a ** b` | 将 `a` 的 `b` 次幂 |
| `a & b` | 如果 `a` 和 `b` 都为 `True`，则结果为 `True`；对于整数，执行按位与运算 |
| `a \| b` | 如果 `a` 或 `b` 为 `True`，则结果为 `True`；对于整数，执行按位或运算 |
| `a ^ b` | 对于布尔值，如果 `a` 或 `b` 为 `True` 但不同时为 `True`，则结果为 `True`；对于整数，执行按位异或运算 |
| `a == b` | 如果 `a` 等于 `b`，则结果为 `True` |
| `a != b` | 如果 `a` 不等于 `b`，则结果为 `True` |
| `a <= b`, `a < b` | 如果 `a` 小于（小于或等于）`b`，则结果为 `True` |
| `a > b`, `a >= b` | 如果 `a` 大于（大于或等于）`b`，则结果为 `True` |
| `a is b` | 如果 `a` 和 `b` 引用同一个 Python 对象，则结果为 `True` |
| `a is not b` | 如果 `a` 和 `b` 引用不同的 Python 对象，则结果为 `True` |

#### 可变对象与不可变对象

Python 中的大多数对象，如列表、字典、NumPy 数组以及大多数用户定义的类型（类），都是*可变的*。这意味着对象或其包含的值可以被修改：

```
In [44]: a_list = ['foo', 2, [4, 5]]

In [45]: a_list[2] = (3, 4)

In [46]: a_list
Out[46]: ['foo', 2, (3, 4)]
```

其他对象，如字符串和元组，则是不可变的，这意味着它们的内部数据无法更改：

```
In [47]: a_tuple = (3, 5, (4, 5))

In [48]: a_tuple[1] = 'four'
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-48-23fe12da1ba6> in <module>
----> 1 a_tuple[1] = 'four'

TypeError: 'tuple' object does not support item assignment
```

请记住，仅仅因为你*可以*修改一个对象，并不意味着你总是*应该*这样做。此类操作被称为*副作用*。例如，在编写函数时，任何副作用都应在函数的文档或注释中明确告知用户。如果可能，我建议尽量避免副作用并*倾向于使用不可变性*，即使可能涉及可变对象。

#### 标量类型

Python 及其标准库拥有一小组内置类型，用于处理数值数据、字符串、布尔值（`True` 或 `False`）以及日期和时间。这些“单值”类型有时被称为*标量类型*，我们在本书中将其称为标量。主要标量类型列表见表 2-4。日期和时间处理将单独讨论，因为它们由标准库中的 `datetime` 模块提供。

##### 表 2-4. 标准 Python 标量类型

| 类型 | 描述 |
| :--- | :--- |
| `None` | Python 的“空”值（`None` 对象只有一个实例） |
| `str` | 字符串类型；使用 UTF-8 编码保存 Unicode 字符串 |
| `bytes` | 原始二进制数据 |
| `float` | 双精度（64 位）浮点数（注意没有单独的 `double` 类型） |
| `bool` | `True` 或 `False` 值 |
| `int` | 任意精度的有符号整数 |

#### 数值类型

Python 的主要数值类型是 `int` 和 `float`。`int` 可以存储任意大的数字：

```
In [49]: ival = 17239871

In [50]: ival ** 6
Out[50]: 26254519291092456596965462913230729701102721
```

浮点数用 Python 的 `float` 类型表示。在底层，每个浮点数都是一个双精度（64 位）值。它们也可以用科学计数法表示：

```
In [51]: fval = 7.243

In [52]: fval2 = 6.78e-5
```

不产生整数的整数除法总是会产生一个浮点数：

```
In [53]: 3 / 2
Out[53]: 1.5
```

要获得 C 风格的整数除法（如果结果不是整数，则丢弃小数部分），请使用地板除法运算符 `//`：

```
In [54]: 3 // 2
Out[54]: 1
```

#### 字符串

许多人使用 Python 是因为它内置的字符串处理功能。你可以使用单引号 `'` 或双引号 `"` 编写*字符串字面量*：

```
a = 'one way of writing a string'
b = "another way"
```

对于包含换行符的多行字符串，你可以使用三引号，即 `'''` 或 `"""`：

```
c = """
This is a longer string that
spans multiple lines
"""
```

你可能会惊讶地发现，这个字符串 `c` 实际上包含四行文本；`"""` 之后和 `lines` 之后的换行符都包含在字符串中。我们可以用 `c` 的 `count` 方法来计算换行符的数量：

```
In [56]: c.count('\n')
Out[56]: 3
```

Python 字符串是不可变的；你不能修改一个字符串：

```
In [57]: a = 'this is a string'

In [58]: a[10] = 'f'
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-58-2151a30ed055> in <module>
----> 1 a[10] = 'f'

TypeError: 'str' object does not support item assignment
```

```
In [59]: b = a.replace('string', 'longer string')

In [60]: b
Out[60]: 'this is a longer string'
```

在此操作之后，变量 `a` 未被修改：

```
In [61]: a
Out[61]: 'this is a string'
```

许多 Python 对象可以使用 `str` 函数转换为字符串：

```
In [62]: a = 5.6

In [63]: s = str(a)

In [64]: print(s)
5.6
```

字符串是 Unicode 字符的序列，因此可以像其他序列（如列表和元组，我们将在下一章更详细地探讨）一样处理：

```
In [65]: s = 'python'

In [66]: list(s)
Out[66]: ['p', 'y', 't', 'h', 'o', 'n']

In [67]: s[:3]
Out[67]: 'pyt'
```

语法 `s[:3]` 称为*切片*，它为许多类型的 Python 序列实现。这将在后面更详细地解释，因为它在本书中被广泛使用。

反斜杠字符 `\` 是一个*转义字符*，意味着它用于指定特殊字符，如换行符 `\n` 或 Unicode 字符。要编写包含反斜杠的字符串字面量，你需要对它们进行转义：

```
In [68]: s = '12\34'

In [69]: print(s)
12\34
```

如果你有一个包含大量反斜杠而没有特殊字符的字符串，你可能会觉得这有点烦人。幸运的是，你可以在字符串的前导引号前加上 `r`，这意味着字符应按原样解释：

```
In [70]: s = r'this\has\no\special\characters'

In [71]: s
Out[71]: 'this\has\no\special\characters'
```

`r` 代表*原始*。

将两个字符串相加会连接它们并产生一个新字符串：

```
In [72]: a = 'this is the first half '

In [73]: b = 'and this is the second half'

In [74]: a + b
Out[74]: 'this is the first half and this is the second half'
```

字符串模板或格式化是另一个重要主题。随着 Python 3 的出现，实现方式的数量有所增加，这里我将简要描述其中一个主要接口的机制。字符串对象有一个 `format` 方法，可用于将格式化的参数替换到字符串中，从而产生一个新字符串：

```
In [75]: template = '{0:.2f} {1:s} are worth US${2:d}'
```

在这个字符串中，

- `{0:.2f}` 表示将第一个参数格式化为具有两位小数的浮点数。
- `{1:s}` 表示将第二个参数格式化为字符串。
- `{2:d}` 表示将第三个参数格式化为精确的整数。

要将参数替换到这些格式参数中，我们将一个参数序列传递给 `format` 方法：

```
In [76]: template.format(88.46, 'Argentine Pesos', 1)
Out[76]: '88.46 Argentine Pesos are worth US$1'
```

Python 3.6 引入了一个名为“f-strings”（“格式化字符串字面量”的缩写）的新特性，它可以使创建格式化字符串更加方便。要创建一个 f-string，请在字符串字面量前立即写入字符 `f`。在字符串内，将 Python 表达式括在花括号中，以将表达式的值替换到格式化字符串中：

```
In [77]: amount = 10

In [78]: rate = 88.46

In [79]: currency = 'Pesos'

In [80]: result = f'{amount} {currency} is worth US${amount / rate}'
```

可以使用与上述字符串模板相同的语法在每个表达式后添加格式说明符：

```
In [81]: f'{amount} {currency} is worth US${amount / rate:.2f}'
Out[81]: '10 Pesos is worth US$0.11'
```

字符串格式化是一个深入的话题；有多种方法和众多选项及调整可用于控制值在结果字符串中的格式化方式。要了解更多信息，我建议查阅[官方 Python 文档](https://docs.python.org/3/library/string.html)。

我在[第 8 章](https://wesmckinney.com/book/)中更详细地讨论了与数据分析相关的一般字符串处理。

#### 字节与 Unicode

在现代Python（即Python 3.0及以上版本）中，Unicode已成为一等字符串类型，以实现对ASCII和非ASCII文本更一致的处理。在旧版本的Python中，字符串都是字节，没有任何显式的Unicode编码。你可以假设已知字符编码，将其转换为Unicode。让我们看一个例子：

```
In [82]: val = "español"

In [83]: val
Out[83]: 'español'
```

我们可以使用`encode`方法将此Unicode字符串转换为其UTF-8字节表示：

```
In [84]: val_utf8 = val.encode('utf-8')

In [85]: val_utf8
Out[85]: b'espa\xc3\xb1ol'

In [86]: type(val_utf8)
Out[86]: bytes
```

假设你知道`bytes`对象的Unicode编码，你可以使用`decode`方法转换回来：

```
In [87]: val_utf8.decode('utf-8')
Out[87]: 'español'
```

虽然现在首选使用UTF-8进行任何编码，但由于历史原因，你可能会遇到各种不同编码的数据：

```
In [88]: val.encode('latin1')
Out[88]: b'espa\xf1ol'

In [89]: val.encode('utf-16')
Out[89]: b'\xff\xfe\x00s\x00p\x00a\x00\xf1\x00o\x00l\x00'

In [90]: val.encode('utf-16le')
Out[90]: b's\x00p\x00a\x00\xf1\x00o\x00l\x00'
```

在处理文件时，最常遇到`bytes`对象，此时可能不希望隐式地将所有数据解码为Unicode字符串。

虽然你可能很少需要这样做，但你可以通过在字符串前加上`b`前缀来定义自己的字节字面量：

```
In [91]: bytes_val = b'this is bytes'

In [92]: bytes_val
Out[92]: b'this is bytes'

In [93]: decoded = bytes_val.decode('utf8')

In [94]: decoded  # this is str (Unicode) now
Out[94]: 'this is bytes'
```

#### 布尔值

Python中的两个布尔值写作`True`和`False`。比较和其他条件表达式的结果为`True`或`False`。布尔值通过`and`和`or`关键字组合：

```
In [95]: True and True
Out[95]: True

In [96]: False or True
Out[96]: True
```

转换为数字时，`False`变为0，`True`变为1：

```
In [97]: int(False)
Out[97]: 0

In [98]: int(True)
Out[98]: 1
```

#### 类型转换

`str`、`bool`、`int`和`float`类型也是可用于将值转换为这些类型的函数：

```
In [99]: s = '3.14159'

In [100]: fval = float(s)

In [101]: type(fval)
Out[101]: float

In [102]: int(fval)
Out[102]: 3

In [103]: bool(fval)
Out[103]: True

In [104]: bool(0)
Out[104]: False
```

#### None

`None`是Python的空值类型。如果函数没有显式返回值，它会隐式返回`None`：

```
In [105]: a = None

In [106]: a is None
Out[106]: True

In [107]: b = 5

In [108]: b is not None
Out[108]: True
```

`None`也是函数参数的常见默认值：

```
def add_and_maybe_multiply(a, b, c=None):
    result = a + b

    if c is not None:
        result = result * c

    return result
```

虽然这是一个技术细节，但值得记住的是，`None`不仅是一个保留关键字，还是`NoneType`的一个单例实例：

```
In [109]: type(None)
Out[109]: NoneType

In [110]: None is None
Out[110]: True
```

### 日期和时间

内置的Python `datetime`模块提供了`datetime`、`date`和`time`类型。`datetime`类型结合了`date`和`time`中存储的信息，是最常用的：

```
In [111]: from datetime import datetime, date, time

In [112]: dt = datetime(2011, 10, 29, 20, 30, 21)

In [113]: dt.day
Out[113]: 29

In [114]: dt.minute
Out[114]: 30
```

给定一个`datetime`实例，你可以通过调用`datetime`上同名的方法来提取等效的`date`和`time`对象：

```
In [115]: dt.date()
Out[115]: datetime.date(2011, 10, 29)

In [116]: dt.time()
Out[116]: datetime.time(20, 30, 21)
```

`strftime`方法将`datetime`格式化为字符串：

```
In [117]: dt.strftime('%m/%d/%Y %H:%M')
Out[117]: '10/29/2011 20:30'
```

字符串可以使用`strptime`函数转换（解析）为`datetime`对象：

```
In [118]: datetime.strptime('20091031', '%Y%m%d')
Out[118]: datetime.datetime(2009, 10, 31, 0, 0)
```

完整的格式规范列表请参见表2-5。

当你聚合或以其他方式分组时间序列数据时，偶尔会需要替换一系列datetime的时间字段——例如，将分钟和秒字段替换为零：

```
In [119]: dt_hour = dt.replace(minute=0, second=0)

In [120]: dt_hour
Out[120]: datetime.datetime(2011, 10, 29, 20, 0)
```

由于datetime.datetime是不可变类型，像这样的方法总是产生新对象。因此在上面的例子中，dt没有被replace修改：

```
In [121]: dt
Out[121]: datetime.datetime(2011, 10, 29, 20, 30, 21)
```

两个datetime对象的差产生一个datetime.timedelta类型：

```
In [122]: dt2 = datetime(2011, 11, 15, 22, 30)

In [123]: delta = dt2 - dt

In [124]: delta
Out[124]: datetime.timedelta(days=17, seconds=7179)

In [125]: type(delta)
Out[125]: datetime.timedelta
```

输出timedelta(17, 7179)表示该timedelta编码了17天和7,179秒的偏移量。

将timedelta添加到datetime会产生一个新的偏移datetime：

```
In [126]: dt
Out[126]: datetime.datetime(2011, 10, 29, 20, 30, 21)

In [127]: dt + delta
Out[127]: datetime.datetime(2011, 11, 15, 22, 30)
```

##### 表2-5. Datetime格式规范（兼容ISO C89）

| 类型 | 描述 |
|---|---|
| %Y | 四位数年份 |
| %y | 两位数年份 |
| %m | 两位数月份 [01, 12] |
| %d | 两位数日期 [01, 31] |
| %H | 小时（24小时制） [00, 23] |
| %I | 小时（12小时制） [01, 12] |
| %M | 两位数分钟 [00, 59] |
| %S | 秒 [00, 61]（秒60、61用于闰秒） |
| %w | 星期几作为整数 [0（星期日）, 6] |
| %U | 年中的周数 [00, 53]；星期日被视为一周的第一天，一年中第一个星期日之前的日期为“第0周” |
| %W | 年中的周数 [00, 53]；星期一被视为一周的第一天，一年中第一个星期一之前的日期为“第0周” |
| %z | UTC时区偏移量，格式为+HHMM或-HHMM；如果时区未知则为空 |
| %F | %Y-%m-%d的快捷方式（例如，2012-4-18） |
| %D | %m/%d/%y的快捷方式（例如，04/18/12） |

### 控制流

Python有几个内置关键字用于条件逻辑、循环和其他标准*控制流*概念，这些概念在其他编程语言中也能找到。

#### if、elif和else

`if`语句是最著名的控制流语句类型之一。它检查一个条件，如果为`True`，则执行其后的代码块：

```
if x < 0:
    print("It's negative")
```

`if`语句后面可以可选地跟一个或多个`elif`块，以及一个在所有条件都为`False`时执行的`else`块：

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

如果任何条件为`True`，则不会执行后续的`elif`或`else`块。使用`and`或`or`的复合条件从左到右求值，并且会短路：

```
In [128]: a = 5; b = 7

In [129]: c = 8; d = 4

In [130]: if a < b or c > d:
    .....:     print('Made it')
Made it
```

在这个例子中，比较`c > d`从未被求值，因为第一个比较为`True`。
也可以进行链式比较：

```
In [131]: 4 > 3 > 2 > 1
Out[131]: True
```

#### for循环

for循环用于遍历集合（如列表或元组）或迭代器。for循环的标准语法是：

```
for value in collection:
    # do something with value
```

你可以使用continue关键字将for循环推进到下一次迭代，跳过当前代码块的剩余部分。考虑这段代码，它对列表中的整数求和并跳过None值：

```
sequence = [1, 2, None, 4, None, 5]
total = 0
for value in sequence:
    if value is None:
        continue
    total += value
```

for循环可以使用break关键字完全退出。这段代码对列表元素求和，直到遇到5：

```
sequence = [1, 2, 0, 4, 6, 5, 2, 1]
total_until_5 = 0
for value in sequence:
    if value == 5:
        break
    total_until_5 += value
```

break关键字只终止最内层的for循环；任何外层的for循环将继续运行：

```
In [132]: for i in range(4):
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
```

#### while 循环

`while` 循环指定一个条件和一个代码块，该代码块将被执行，直到条件求值为 `False` 或循环被 `break` 显式终止：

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

`pass` 是 Python 中的“空操作”（或“什么都不做”）语句。它可用于不需要执行任何操作的代码块中（或作为尚未实现的代码的占位符）；它之所以必要，仅仅是因为 Python 使用空白字符来分隔代码块：

```
if x < 0:
    print('negative!')
elif x == 0:
    # TODO: put something smart here
    pass
else:
    print('positive!')
```

#### range

`range` 函数返回一个迭代器，该迭代器生成一个等间隔的整数序列：

```
In [133]: range(10)
Out[133]: range(0, 10)

In [134]: list(range(10))
Out[134]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

可以指定起始值、结束值和步长（步长可以为负数）：

```
In [135]: list(range(0, 20, 2))
Out[135]: [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

In [136]: list(range(5, 0, -1))
Out[136]: [5, 4, 3, 2, 1]
```

如你所见，`range` 生成的整数不包括结束点。`range` 的一个常见用途是通过索引遍历序列：

```
seq = [1, 2, 3, 4]
for i in range(len(seq)):
    val = seq[i]
```

虽然你可以使用像 `list` 这样的函数将 `range` 生成的所有整数存储到其他数据结构中，但通常默认的迭代器形式正是你想要的。这个代码片段计算从 0 到 99,999 中所有是 3 或 5 的倍数的数字之和：

```
sum = 0
for i in range(100000):
    # % 是取模运算符
    if i % 3 == 0 or i % 5 == 0:
        sum += i
```

虽然生成的范围可以任意大，但在任何给定时间点的内存使用量可能非常小。

#### 三元表达式

Python 中的*三元表达式*允许你将一个产生值的 `if-else` 代码块合并为单行或单个表达式。Python 中的语法如下：

```
value = true-expr if condition else false-expr
```

这里，`true-expr` 和 `false-expr` 可以是任何 Python 表达式。它与下面更冗长的写法效果完全相同：

```
if condition:
    value = true-expr
else:
    value = false-expr
```

这是一个更具体的例子：

```
In [137]: x = 5

In [138]: 'Non-negative' if x >= 0 else 'Negative'
Out[138]: 'Non-negative'
```

与 `if-else` 代码块一样，三元表达式中只有一个表达式会被执行。因此，三元表达式的“if”和“else”两侧都可能包含代价高昂的计算，但只有为真的分支会被求值。

虽然总是使用三元表达式来精简代码可能很诱人，但要意识到，如果条件以及真、假表达式都非常复杂，你可能会牺牲代码的可读性。

## 2.4 结论

本章简要介绍了一些基本的 Python 语言概念以及 IPython 和 Jupyter 编程环境。在下一章中，我将讨论许多内置的数据类型、函数和输入输出工具，这些将在本书的后续内容中持续使用。

# 第 3 章 内置数据结构、函数和文件

> **给早期发布读者的说明**

通过早期发布的电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始、未经编辑的内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 3 章。请注意，GitHub 仓库稍后会开放。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请通过 arufino@oreilly.com 联系编辑。

本章讨论了 Python 语言内置的功能，这些功能将在全书中普遍使用。虽然像 pandas 和 NumPy 这样的附加库为处理更大数据集提供了高级计算功能，但它们的设计目的是与 Python 的内置数据处理工具协同使用。

我们将从 Python 的主力数据结构开始：元组、列表、字典和集合。然后，我们将讨论如何创建你自己的可重用 Python 函数。最后，我们将探讨 Python 文件对象的工作机制以及如何与本地硬盘驱动器交互。

## 3.1 数据结构和序列

Python 的数据结构简单而强大。掌握它们的使用是成为一名熟练的 Python 程序员的关键部分。

### 元组

元组是一个固定长度、不可变的 Python 对象序列。创建元组最简单的方法是使用逗号分隔的值序列：

```
In [2]: tup = 4, 5, 6

In [3]: tup
Out[3]: (4, 5, 6)
```

当你在更复杂的表达式中定义元组时，通常需要将值括在括号中，就像这个创建元组的元组的例子：

```
In [4]: nested_tup = (4, 5, 6), (7, 8)

In [5]: nested_tup
Out[5]: ((4, 5, 6), (7, 8))
```

你可以通过调用 `tuple` 将任何序列或迭代器转换为元组：

```
In [6]: tuple([4, 0, 2])
Out[6]: (4, 0, 2)

In [7]: tup = tuple('string')

In [8]: tup
Out[8]: ('s', 't', 'r', 'i', 'n', 'g')
```

可以使用方括号 [] 访问元素，就像大多数其他序列类型一样。与 C、C++、Java 和许多其他语言一样，Python 中的序列索引从 0 开始：

```
In [9]: tup[0]
Out[9]: 's'
```

虽然存储在元组中的对象本身可能是可变的，但一旦元组创建完成，就无法修改每个槽位中存储的对象：

```
In [10]: tup = tuple(['foo', [1, 2], True])

In [11]: tup[2] = False
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-11-b89d0c4ae599> in <module>
----> 1 tup[2] = False
TypeError: 'tuple' object does not support item assignment
```

如果元组内部的对象是可变的，比如列表，你可以就地修改它：

```
In [12]: tup[1].append(3)

In [13]: tup
Out[13]: ('foo', [1, 2, 3], True)
```

你可以使用 + 运算符连接元组以产生更长的元组：

```
In [14]: (4, None, 'foo') + (6, 0) + ('bar',)
Out[14]: (4, None, 'foo', 6, 0, 'bar')
```

将元组乘以一个整数，与列表一样，其效果是将该元组连接多次：

```
In [15]: ('foo', 'bar') * 4
Out[15]: ('foo', 'bar', 'foo', 'bar', 'foo', 'bar', 'foo', 'bar')
```

请注意，对象本身并没有被复制，只是复制了对它们的引用。

#### 元组解包

如果你尝试*赋值*给一个类似元组的变量表达式，Python 会尝试*解包*等号右侧的值：

```
In [16]: tup = (4, 5, 6)

In [17]: a, b, c = tup

In [18]: b
Out[18]: 5
```

即使是包含嵌套元组的序列也可以被解包：

```
In [19]: tup = 4, 5, (6, 7)

In [20]: a, b, (c, d) = tup

In [21]: d
Out[21]: 7
```

使用此功能，你可以轻松地交换变量名，这在许多语言中可能看起来像这样：

```
tmp = a
a = b
b = tmp
```

但是，在 Python 中，交换可以这样完成：

```
In [22]: a, b = 1, 2

In [23]: a
Out[23]: 1

In [24]: b
Out[24]: 2

In [25]: b, a = a, b

In [26]: a
Out[26]: 2

In [27]: b
Out[27]: 1
```

变量解包的一个常见用途是遍历元组或列表的序列：

```
In [28]: seq = [(1, 2, 3), (4, 5, 6), (7, 8, 9)]

In [29]: for a, b, c in seq:
    ....:     print(f'a={a}, b={b}, c={c}')
a=1, b=2, c=3
a=4, b=5, c=6
a=7, b=8, c=9
```

另一个常见用途是从函数返回多个值。我稍后会更详细地介绍这一点。

Python 语言最近引入了一些更高级的元组解包功能，以帮助处理你可能想要从元组开头“提取”几个元素的情况。这使用了特殊的语法 `*rest`，该语法也用于函数签名中以捕获任意长度的位置参数列表：

```
In [30]: values = 1, 2, 3, 4, 5

In [31]: a, b, *rest = values

In [32]: a, b
Out[32]: (1, 2)

In [33]: rest
Out[33]: [3, 4, 5]
```

这个 `rest` 部分有时是你想要丢弃的；`rest` 这个名字本身并没有特殊含义。按照惯例，许多 Python 程序员会使用下划线 (_) 来表示不需要的变量：

```
In [34]: a, b, *_ = values
```

#### 元组方法

由于元组的大小和内容无法修改，它的实例方法非常少。一个特别有用的方法（在列表上也可用）是 `count`，它计算一个值出现的次数：

```
In [35]: a = (1, 2, 2, 2, 3, 4, 2)
```

### 列表

与元组不同，列表是可变长度的，其内容可以就地修改。你可以使用方括号 [ ] 或 `list` 类型函数来定义它们：

```python
In [37]: a_list = [2, 3, 7, None]

In [38]: tup = ('foo', 'bar', 'baz')

In [39]: b_list = list(tup)

In [40]: b_list
Out[40]: ['foo', 'bar', 'baz']

In [41]: b_list[1] = 'peekaboo'

In [42]: b_list
Out[42]: ['foo', 'peekaboo', 'baz']
```

列表和元组在语义上是相似的（尽管元组不能被修改），并且可以在许多函数中互换使用。`list` 函数在数据处理中经常被用作实例化迭代器或生成器表达式的一种方式：

```python
In [43]: gen = range(10)

In [44]: gen
Out[44]: range(0, 10)

In [45]: list(gen)
Out[45]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

#### 添加和删除元素

可以使用 `append` 方法将元素添加到列表的末尾：

```python
In [46]: b_list.append('dwarf')

In [47]: b_list
Out[47]: ['foo', 'peekaboo', 'baz', 'dwarf']
```

使用 `insert`，你可以在列表中的特定位置插入一个元素：

```python
In [48]: b_list.insert(1, 'red')

In [49]: b_list
Out[49]: ['foo', 'red', 'peekaboo', 'baz', 'dwarf']
```

插入索引必须在 0 到列表长度之间（包含两端）。

> 警告

与 `append` 相比，`insert` 在计算上开销更大，因为必须在内部移动后续元素的引用以为新元素腾出空间。如果你需要在序列的开头和结尾都插入元素，你可能希望为此目的探索 `collections.deque`，一个双端队列。

`insert` 的逆操作是 `pop`，它移除并返回特定索引处的元素：

```python
In [50]: b_list.pop(2)
Out[50]: 'peekaboo'

In [51]: b_list
Out[51]: ['foo', 'red', 'baz', 'dwarf']
```

可以使用 `remove` 按值移除元素，它会定位第一个这样的值并将其从列表中移除：

```python
In [52]: b_list.append('foo')

In [53]: b_list
Out[53]: ['foo', 'red', 'baz', 'dwarf', 'foo']

In [54]: b_list.remove('foo')

In [55]: b_list
Out[55]: ['red', 'baz', 'dwarf', 'foo']
```

如果性能不是问题，通过使用 `append` 和 `remove`，你可以将 Python 列表用作类似集合的数据结构（尽管 Python 有实际的集合对象，稍后讨论）。

使用 `in` 关键字检查列表是否包含某个值：

```python
In [56]: 'dwarf' in b_list
Out[56]: True
```

关键字 `not` 可以用来否定 `in`：

```python
In [57]: 'dwarf' not in b_list
Out[57]: False
```

检查列表是否包含某个值比使用字典和集合（稍后介绍）要慢得多，因为 Python 会对列表的值进行线性扫描，而对其他数据结构（基于哈希表）的检查可以在常数时间内完成。

#### 连接和组合列表

与元组类似，使用 `+` 将两个列表相加会连接它们：

```python
In [58]: [4, None, 'foo'] + [7, 8, (2, 3)]
Out[58]: [4, None, 'foo', 7, 8, (2, 3)]
```

如果你已经定义了一个列表，可以使用 `extend` 方法向其追加多个元素：

```python
In [59]: x = [4, None, 'foo']

In [60]: x.extend([7, 8, (2, 3)])

In [61]: x
Out[61]: [4, None, 'foo', 7, 8, (2, 3)]
```

请注意，通过加法进行列表连接是一个相对昂贵的操作，因为必须创建一个新列表并复制对象。使用 `extend` 向现有列表追加元素，尤其是在构建大型列表时，通常是更可取的。因此，

```python
everything = []
for chunk in list_of_lists:
    everything.extend(chunk)
```

比连接替代方案更快：

```python
everything = []
for chunk in list_of_lists:
    everything = everything + chunk
```

#### 排序

你可以通过调用列表的 `sort` 函数来就地排序（不创建新对象）：

```python
In [62]: a = [7, 2, 5, 1, 3]

In [63]: a.sort()

In [64]: a
Out[64]: [1, 2, 3, 5, 7]
```

`sort` 有一些选项偶尔会派上用场。其中一个能力是传递一个次要的 *排序键*——即一个产生用于排序对象的值的函数。例如，我们可以按字符串的长度对字符串集合进行排序：

```python
In [65]: b = ['saw', 'small', 'He', 'foxes', 'six']

In [66]: b.sort(key=len)

In [67]: b
Out[67]: ['He', 'saw', 'six', 'small', 'foxes']
```

很快，我们将查看 `sorted` 函数，它可以生成一个通用序列的排序副本。

#### 二分查找和维护有序列表

内置的 `bisect` 模块实现了二分查找和向有序列表的插入。`bisect.bisect` 找到应插入元素以保持其有序的位置，而 `bisect.insort` 则实际将元素插入到该位置：

```python
In [68]: import bisect

In [69]: c = [1, 2, 2, 2, 3, 4, 7]

In [70]: bisect.bisect(c, 2)
Out[70]: 4

In [71]: bisect.bisect(c, 5)
Out[71]: 6

In [72]: bisect.insort(c, 6)

In [73]: c
Out[73]: [1, 2, 2, 2, 3, 4, 6, 7]
```

> **注意**

`bisect` 模块函数不检查列表是否已排序，因为这样做计算开销很大。因此，将它们用于未排序的列表会成功且不会报错，但可能导致不正确的结果。

#### 切片

你可以使用切片表示法选择大多数序列类型的片段，其基本形式是传递给索引运算符 `[]` 的 `start:stop`：

```python
In [74]: seq = [7, 2, 3, 7, 5, 6, 0, 1]

In [75]: seq[1:5]
Out[75]: [2, 3, 7, 5]
```

切片也可以用一个序列来赋值：

```python
In [76]: seq[3:5] = [6, 3]

In [77]: seq
Out[77]: [7, 2, 3, 6, 3, 6, 0, 1]
```

虽然 `start` 索引处的元素被包含，但 `stop` 索引处的元素 *不被包含*，因此结果中的元素数量是 `stop - start`。`start` 或 `stop` 都可以省略，在这种情况下，它们分别默认为序列的开头和结尾：

```python
In [78]: seq[:5]
Out[78]: [7, 2, 3, 6, 3]

In [79]: seq[3:]
Out[79]: [6, 3, 6, 0, 1]
```

负索引相对于序列的末尾进行切片：

```python
In [80]: seq[-4:]
Out[80]: [3, 6, 0, 1]

In [81]: seq[-6:-2]
Out[81]: [3, 6, 3, 6]
```

切片语义需要一点时间来适应，特别是如果你来自 R 或 MATLAB。有关于使用正整数和负整数进行切片的有用插图，请参见图 3-1。在图中，索引显示在“箱边缘”处，以帮助显示使用正索引或负索引进行切片选择的开始和停止位置。也可以在第二个冒号后使用 `step`，例如，每隔一个元素取一个：

```python
In [82]: seq[::2]
Out[82]: [7, 3, 3, 0]
```

一个巧妙的用法是传递 -1，它有一个有用的效果，即反转列表或元组：

```python
In [83]: seq[::-1]
Out[83]: [1, 0, 6, 3, 6, 3, 2, 7]
```

![](img/e0aed924a7c8ad029619b83820f6e774_100_0.png)

#### 内置序列函数

Python 有一些有用的序列函数，你应该熟悉它们并在任何机会使用。

##### enumerate

在迭代序列时，通常需要跟踪当前项的索引。一个自己动手的方法看起来像这样：

```python
i = 0
for value in collection:
    # do something with value
    i += 1
```

由于这非常常见，Python 有一个内置函数 `enumerate`，它返回一个 `(i, value)` 元组的序列：

```python
for i, value in enumerate(collection):
    # do something with value
```

当你索引数据时，一个使用 `enumerate` 的有用模式是计算一个 `dict`，将序列的值（假设是唯一的）映射到它们在序列中的位置：

```python
In [84]: some_list = ['foo', 'bar', 'baz']

In [85]: mapping = {}

In [86]: for i, v in enumerate(some_list):
    ....:     mapping[v] = i

In [87]: mapping
Out[87]: {'foo': 0, 'bar': 1, 'baz': 2}
```

##### sorted

`sorted` 函数从任何序列的元素返回一个新的排序列表：

```python
In [88]: sorted([7, 1, 2, 6, 0, 3, 2])
Out[88]: [0, 1, 2, 2, 3, 6, 7]
```

##### zip

`zip` 函数将多个列表、元组或其他序列的元素“配对”，以创建一个元组列表：

```
In [90]: seq1 = ['foo', 'bar', 'baz']

In [91]: seq2 = ['one', 'two', 'three']

In [92]: zipped = zip(seq1, seq2)

In [93]: list(zipped)
Out[93]: [('foo', 'one'), ('bar', 'two'), ('baz', 'three')]
```

`zip` 可以接受任意数量的序列，它生成的元素数量由*最短*的序列决定：

```
In [94]: seq3 = [False, True]

In [95]: list(zip(seq1, seq2, seq3))
Out[95]: [('foo', 'one', False), ('bar', 'two', True)]
```

`zip` 的一个常见用途是同时遍历多个序列，有时还会与 `enumerate` 结合使用：

```
In [96]: for i, (a, b) in enumerate(zip(seq1, seq2)):
    ....:     print(f'{i}: {a}, {b}')
    ....: 
0: foo, one
1: bar, two
2: baz, three
```

给定一个“已配对”的序列，可以巧妙地应用 `zip` 来“解压”该序列。另一种理解方式是将*行*列表转换为*列*列表。其语法看起来有点神奇：

```
In [97]: pitchers = [('Nolan', 'Ryan'), ('Roger', 'Clemens'),
       ....:             ('Curt', 'Schilling')]

In [98]: first_names, last_names = zip(*pitchers)

In [99]: first_names
Out[99]: ('Nolan', 'Roger', 'Curt')

In [100]: last_names
Out[100]: ('Ryan', 'Clemens', 'Schilling')
```

##### reversed

`reversed` 函数按相反顺序迭代序列的元素：

```
In [101]: list(reversed(range(10)))
Out[101]: [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

请记住，`reversed` 是一个生成器（稍后会更详细地讨论），因此它不会创建反转后的序列，直到被具体化（例如，使用 `list` 或 `for` 循环）。

### dict

`dict` 可能是 Python 中最重要的内置数据结构。在其他编程语言中，字典有时被称为*哈希映射*或*关联数组*。字典是一个无序的*键-值*对集合，其中*键*和*值*都是 Python 对象。每个键都与一个值相关联，这样就可以根据特定的键方便地检索、插入、修改或删除值。创建字典的一种方法是使用花括号 `{}` 和冒号来分隔键和值：

```
In [102]: empty_dict = {}

In [103]: d1 = {'a' : 'some value', 'b' : [1, 2, 3, 4]}

In [104]: d1
Out[104]: {'a': 'some value', 'b': [1, 2, 3, 4]}
```

你可以使用与访问列表或元组元素相同的语法来访问、插入或设置元素：

```
In [105]: d1[7] = 'an integer'

In [106]: d1
Out[106]: {'a': 'some value', 'b': [1, 2, 3, 4], 7: 'an integer'}

In [107]: d1['b']
Out[107]: [1, 2, 3, 4]
```

你可以使用与检查列表或元组是否包含某个值相同的语法来检查字典是否包含某个键：

```
In [108]: 'b' in d1
Out[108]: True
```

你可以使用 `del` 关键字或 `pop` 方法（该方法同时返回值并删除键）来删除值：

```
In [109]: d1[5] = 'some value'

In [110]: d1
Out[110]:
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 5: 'some value'}

In [111]: d1['dummy'] = 'another value'

In [112]: d1
Out[112]:
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 5: 'some value',
 'dummy': 'another value'}

In [113]: del d1[5]

In [114]: d1
Out[114]:
{'a': 'some value',
 'b': [1, 2, 3, 4],
 7: 'an integer',
 'dummy': 'another value'}

In [115]: ret = d1.pop('dummy')

In [116]: ret
Out[116]: 'another value'

In [117]: d1
Out[117]: {'a': 'some value', 'b': [1, 2, 3, 4], 7: 'an integer'}
```

`keys` 和 `values` 方法分别提供字典键和值的迭代器。键的顺序取决于它们的插入顺序，这些函数按相同的顺序输出键和值：

```
In [118]: list(d1.keys())
Out[118]: ['a', 'b', 7]

In [119]: list(d1.values())
Out[119]: ['some value', [1, 2, 3, 4], 'an integer']
```

你可以使用 `update` 方法将一个字典合并到另一个字典中：

```
In [120]: d1.update({'b' : 'foo', 'c' : 12})

In [121]: d1
Out[121]: {'a': 'some value', 'b': 'foo', 7: 'an integer', 'c': 12}
```

`update` 方法会就地修改字典，因此传递给 `update` 的数据中任何已存在的键，其旧值都会被丢弃。

#### 从序列创建字典

偶尔会遇到两个序列，你想将它们逐个元素配对成一个字典。作为初步尝试，你可能会这样写代码：

```
mapping = {}
for key, value in zip(key_list, value_list):
    mapping[key] = value
```

由于字典本质上是 2-元组的集合，`dict` 函数接受一个 2-元组列表：

```
In [122]: mapping = dict(zip(range(5), reversed(range(5))))

In [123]: mapping
Out[123]: {0: 4, 1: 3, 2: 2, 3: 1, 4: 0}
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

因此，字典方法 `get` 和 `pop` 可以接受一个默认值作为返回值，这样上面的 `if-else` 块可以简单地写成：

```
value = some_dict.get(key, default_value)
```

`get` 在键不存在时默认返回 `None`，而 `pop` 会引发异常。关于*设置*值，字典中的值可能是另一种集合，比如列表。例如，你可以想象将一个单词列表按其首字母分类为一个列表字典：

```
In [124]: words = ['apple', 'bat', 'bar', 'atom', 'book']

In [125]: by_letter = {}

In [126]: for word in words:
    .....:     letter = word[0]
    .....:     if letter not in by_letter:
    .....:         by_letter[letter] = [word]
    .....:     else:
    .....:         by_letter[letter].append(word)
    .....:
```

```
In [127]: by_letter
Out[127]: {'a': ['apple', 'atom'], 'b': ['bat', 'bar', 'book']}
```

字典方法 `setdefault` 可以用来简化这个工作流程。上面的 `for` 循环可以重写为：

```
for word in words:
    letter = word[0]
    by_letter.setdefault(letter, []).append(word)
```

内置的 `collections` 模块有一个有用的类 `defaultdict`，它使这变得更容易。要创建一个，你需要传递一个类型或函数，用于为字典中的每个槽位生成默认值：

```
from collections import defaultdict
by_letter = defaultdict(list)
for word in words:
    by_letter[word[0]].append(word)
```

#### 有效的字典键类型

虽然字典的值可以是任何 Python 对象，但键通常必须是不可变对象，如标量类型（int、float、string）或元组（元组中的所有对象也必须是不可变的）。这里的术语是*可哈希性*。你可以使用 `hash` 函数检查一个对象是否可哈希（是否可以用作字典的键）：

```
In [128]: hash('string')
Out[128]: 801843569135463385

In [129]: hash((1, 2, (2, 3)))
Out[129]: -9209053662355515447

In [130]: hash((1, 2, [2, 3])) # fails because lists are mutable
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-130> in <module>
----> 1 hash((1, 2, [2, 3])) # fails because lists are mutable

TypeError: unhashable type: 'list'
```

要使用列表作为键，一个选择是将其转换为元组，只要其元素也可哈希，元组就是可哈希的：

```
In [131]: d = {}

In [132]: d[tuple([1, 2, 3])] = 5

In [133]: d
Out[133]: {(1, 2, 3): 5}
```

### set

集合是一个无序的唯一元素集合。你可以将它们想象成字典的键，但只有键，没有值。集合可以通过两种方式创建：通过 `set` 函数或通过花括号的*集合字面量*：

```
In [134]: set([2, 2, 2, 1, 3, 3])
Out[134]: {1, 2, 3}

In [135]: {2, 2, 2, 1, 3, 3}
Out[135]: {1, 2, 3}
```

集合支持数学上的*集合运算*，如并集、交集、差集和对称差集。考虑以下两个示例集合：

```
In [136]: a = {1, 2, 3, 4, 5}

In [137]: b = {3, 4, 5, 6, 7, 8}
```

这两个集合的并集是出现在任一集合中的不同元素的集合。这可以通过 `union` 方法或 `|` 二元运算符来计算：

交集包含同时存在于两个集合中的元素。可以使用 `&` 运算符或 `intersection` 方法：

```
In [140]: a.intersection(b)
Out[140]: {3, 4, 5}

In [141]: a & b
Out[141]: {3, 4, 5}
```

常用集合方法列表请参见表 3-1。

#### 表 3-1. Python 集合操作

| 函数 | 替代语法 | 描述 |
| :--- | :--- | :--- |
| `a.add(x)` | N/A | 将元素 x 添加到集合 a 中 |
| `a.clear()` | N/A | 将集合 a 重置为空状态，丢弃其所有元素 |
| `a.remove(x)` | N/A | 从集合 a 中移除元素 x |
| `a.pop()` | N/A | 从集合 a 中移除一个任意元素，如果集合为空则引发 KeyError |
| `a.union(b)` | `a \| b` | a 和 b 中所有唯一的元素 |
| `a.update(b)` | `a \|= b` | 将 a 的内容设置为 a 和 b 中元素的并集 |
| `a.intersection(b)` | `a & b` | *同时*存在于 a 和 b 中的所有元素 |
| `a.intersection_update(b)` | `a &= b` | 将 a 的内容设置为 a 和 b 中元素的交集 |
| `a.difference(b)` | `a - b` | 存在于 a 中但不在 b 中的元素 |
| `a.difference_update(b)` | `a -= b` | 将 a 设置为存在于 a 中但不在 b 中的元素 |
| `a.symmetric_difference(b)` | `a ^ b` | 存在于 a 或 b 中但*不同时*存在于两者中的所有元素 |
| `a.symmetric_difference_update(b)` | `a ^= b` | 将 a 设置为包含存在于 a 或 b 中但*不同时*存在于两者中的元素 |
| `a.issubset(b)` | `<=` | 如果 a 的所有元素都包含在 b 中，则为 True |
| `a.issuperset(b)` | `>=` | 如果 b 的所有元素都包含在 a 中，则为 True |
| `a.isdisjoint(b)` | N/A | 如果 a 和 b 没有共同元素，则为 True |

所有逻辑集合操作都有就地执行的对应方法，这使你能够用操作结果替换操作左侧集合的内容。对于非常大的集合，这可能更高效：

```
In [142]: c = a.copy()

In [143]: c |= b

In [144]: c
Out[144]: {1, 2, 3, 4, 5, 6, 7, 8}

In [145]: d = a.copy()

In [146]: d &= b

In [147]: d
Out[147]: {3, 4, 5}
```

与字典的键类似，集合的元素通常必须是不可变的，并且必须是*可哈希的*（这意味着对值调用 `hash` 不会引发异常）。为了在集合中存储类似列表的元素（或其他可变序列），你可以将它们转换为元组：

```
In [148]: my_data = [1, 2, 3, 4]

In [149]: my_set = {tuple(my_data)}

In [150]: my_set
Out[150]: {(1, 2, 3, 4)}
```

你还可以检查一个集合是否是另一个集合的子集（包含于）或超集（包含所有元素）：

```
In [151]: a_set = {1, 2, 3, 4, 5}

In [152]: {1, 2, 3}.issubset(a_set)
Out[152]: True

In [153]: a_set.issuperset({1, 2, 3})
Out[153]: True
```

当且仅当两个集合的内容相等时，它们才相等：

```
In [154]: {1, 2, 3} == {3, 2, 1}
Out[154]: True
```

### 列表、集合和字典推导式

*列表推导式*是 Python 语言中一个方便且广泛使用的特性。它们允许你通过过滤集合的元素，并在一个简洁的表达式中转换通过过滤的元素，从而简洁地形成一个新的列表。它们的基本形式是：

```
[expr for val in collection if condition]
```

这等价于以下 `for` 循环：

```
result = []
for val in collection:
    if condition:
        result.append(expr)
```

过滤条件可以省略，只保留表达式。例如，给定一个字符串列表，我们可以过滤出长度小于等于 2 的字符串，并将它们转换为大写，如下所示：

```
In [155]: strings = ['a', 'as', 'bat', 'car', 'dove', 'python']

In [156]: [x.upper() for x in strings if len(x) > 2]
Out[156]: ['BAT', 'CAR', 'DOVE', 'PYTHON']
```

集合和字典推导式是自然的扩展，以类似的方式生成集合和字典，而不是列表。字典推导式如下所示：

```
dict_comp = {key-expr : value-expr for value in collection
             if condition}
```

集合推导式看起来与等效的列表推导式类似，只是用花括号代替了方括号：

```
set_comp = {expr for value in collection if condition}
```

与列表推导式一样，集合和字典推导式主要是为了方便，但它们同样可以使代码更易于编写和阅读。考虑之前的字符串列表。假设我们想要一个只包含集合中字符串长度的集合；我们可以使用集合推导式轻松计算：

```
In [157]: unique_lengths = {len(x) for x in strings}

In [158]: unique_lengths
Out[158]: {1, 2, 3, 4, 6}
```

我们也可以使用稍后介绍的 `map` 函数以更函数式的方式表达：

```
In [159]: set(map(len, strings))
Out[159]: {1, 2, 3, 4, 6}
```

作为一个简单的字典推导式示例，我们可以创建一个查找映射，将这些字符串映射到它们在列表中的位置：

```
In [160]: loc_mapping = {val : index for index, val in
enumerate(strings)}

In [161]: loc_mapping
Out[161]: {'a': 0, 'as': 1, 'bat': 2, 'car': 3, 'dove': 4,
'python': 5}
```

#### 嵌套列表推导式

假设我们有一个包含一些英文和西班牙文名字的列表的列表：

```
In [162]: all_data = [['John', 'Emily', 'Michael', 'Mary',
'Steven'],
......: ['Maria', 'Juan', 'Javier', 'Natalia', 'Pilar']]
```

假设我们想要获取一个包含所有名字中字母 'a' 出现两次或以上的单个列表。我们当然可以用一个简单的 `for` 循环来完成：

```
for names in all_data:
    enough_as = [name for name in names if name.count('a') >= 2]
    names_of_interest.extend(enough_as)
```

实际上，你可以将整个操作包装在一个*嵌套列表推导式*中，它看起来像这样：

```
In [164]: result = [name for names in all_data for name in names
     ...:            if name.count('a') >= 2]

In [165]: result
Out[165]: ['Maria', 'Natalia']
```

起初，嵌套列表推导式有点难以理解。列表推导式的 `for` 部分是根据嵌套顺序排列的，任何过滤条件都像以前一样放在最后。这是另一个示例，我们将一个整数元组列表“扁平化”为一个简单的整数列表：

```
In [166]: some_tuples = [(1, 2, 3), (4, 5, 6), (7, 8, 9)]

In [167]: flattened = [x for tup in some_tuples for x in tup]

In [168]: flattened
Out[168]: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

请记住，如果你编写嵌套的 `for` 循环而不是列表推导式，`for` 表达式的顺序将是相同的：

```
flattened = []

for tup in some_tuples:
    for x in tup:
        flattened.append(x)
```

你可以有任意多层的嵌套，尽管如果你有超过两层或三层的嵌套，你可能应该开始质疑这从代码可读性的角度来看是否合理。重要的是要区分刚才展示的语法和列表推导式内部的列表推导式，后者也是完全有效的：

```
In [170]: [[x for x in tup] for tup in some_tuples]
Out[170]: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

这会产生一个列表的列表，而不是所有内部元素的扁平化列表。

## 3.2 函数

函数是 Python 中代码组织和重用的主要且最重要的方法。根据经验，如果你预计需要重复相同或非常相似的代码超过一次，那么编写一个可重用的函数可能是值得的。函数还可以通过为一组 Python 语句命名来帮助使你的代码更具可读性。

函数使用 `def` 关键字声明。函数包含一个代码块，并可选择性地使用 `return` 关键字：

```
def my_function(x, y, z=1.5):
    if z > 1:
        return z * (x + y)
    else:
        return z / (x + y)
```

当执行到包含 `return` 的行时，`return` 之后的值或表达式会被发送到调用该函数的上下文中，例如：

```
In [172]: my_function(1, 2)
Out[172]: 4.5

In [173]: result = my_function(1, 2)
```

#### 命名空间、作用域与局部函数

函数既可以访问函数内部创建的变量，也可以访问更高层级（甚至是*全局*）作用域中定义的变量。在Python中，描述变量作用域的另一个更贴切的名称是*命名空间*。函数内赋值的任何变量默认都属于局部命名空间。局部命名空间在函数被调用时创建，并立即由函数的参数填充。函数执行完毕后，局部命名空间即被销毁（存在一些例外情况，但不在本章讨论范围内）。请看以下函数：

```python
def func():
    a = []
    for i in range(5):
        a.append(i)
```

当调用`func()`时，会创建一个空列表`a`，添加五个元素，然后在函数退出时`a`被销毁。假设我们这样声明`a`：

```python
a = []
def func():
    for i in range(5):
        a.append(i)
```

每次调用`func`都会修改列表`a`：

```python
In [182]: func()

In [183]: a
Out[183]: [0, 1, 2, 3, 4]

In [184]: func()

In [185]: a
Out[185]: [0, 1, 2, 3, 4, 0, 1, 2, 3, 4]
```

在函数作用域外赋值变量是可行的，但这些变量必须使用`global`或`nonlocal`关键字显式声明：

```python
In [186]: a = None

In [187]: def bind_a_variable():
    .....:     global a
    .....:     a = []
    .....: bind_a_variable()
    .....:

In [188]: print(a)
[]
```

`nonlocal`允许函数修改在更高层级作用域（非全局作用域）中定义的变量。由于其用法较为特殊（本书中从未使用），建议参阅Python文档了解更多详情。

> **注意**
> 通常不建议使用`global`关键字。全局变量通常用于存储系统的某种状态。如果发现自己大量使用全局变量，可能意味着需要采用面向对象编程（使用类）。

### 返回多个值

在我最初从Java和C++转向Python编程时，最喜欢的功能之一就是能够用简单的语法从函数返回多个值。示例如下：

```python
def f():
    a = 5
    b = 6
    c = 7
    return a, b, c

a, b, c = f()
```

在数据分析和其他科学应用中，你可能会经常这样做。这里发生的情况是，函数实际上只返回了*一个*对象——一个元组，然后被解包到结果变量中。在前面的例子中，我们也可以这样做：

```python
return_value = f()
```

在这种情况下，`return_value`将是一个包含三个返回变量的三元组。与返回多个值相比，一个可能更吸引人的替代方案是返回一个字典：

```python
def f():
    a = 5
    b = 6
    c = 7
    return {'a' : a, 'b' : b, 'c' : c}
```

这种替代技术根据你的具体需求可能很有用。

### 函数是对象

由于Python函数是对象，许多在其他语言中难以实现的构造可以轻松表达。假设我们正在进行一些数据清理，需要对以下字符串列表应用一系列转换：

```python
In [189]: states = ['    Alabama ', 'Georgia!', 'Georgia',
     ...:            'georgia', 'FlOrIda',
     ...:            'south   carolina##', 'West virginia?']
```

任何处理过用户提交调查数据的人都见过这样混乱的结果。要使这个字符串列表统一并准备好进行分析，需要做很多事情：去除空白、删除标点符号以及标准化大小写。一种方法是使用内置字符串方法结合`re`标准库模块进行正则表达式处理：

```python
import re

def clean_strings(strings):
    result = []
    for value in strings:
        value = value.strip()
        value = re.sub('[!#?]', '', value)
        value = value.title()
        result.append(value)
    return result
```

结果如下：

```python
In [191]: clean_strings(states)
Out[191]:
['Alabama',
 'Georgia',
 'Georgia',
 'Georgia',
 'Florida',
 'South Carolina',
 'West Virginia']
```

另一种你可能觉得有用的方法是创建一个操作列表，应用于特定字符串集合：

```python
def remove_punctuation(value):
    return re.sub('[!#?]', '', value)

clean_ops = [str.strip, remove_punctuation, str.title]

def clean_strings(strings, ops):
    result = []
    for value in strings:
        for func in ops:
            value = func(value)
        result.append(value)
    return result
```

然后我们得到：

```python
In [193]: clean_strings(states, clean_ops)
Out[193]:
['Alabama',
 'Georgia',
 'Georgia',
 'Georgia',
 'Florida',
 'South Carolina',
 'West Virginia']
```

这种更*函数式*的模式使你能够轻松修改字符串转换的高级逻辑。`clean_strings`函数现在也更具可重用性和通用性。

你可以将函数作为参数传递给其他函数，比如内置的`map`函数，它将函数应用于某种序列：

```python
In [194]: for x in map(remove_punctuation, states):
    ...:     print(x)
Alabama
Georgia
Georgia
georgia
FlOrIda
south carolina
West virginia
```

### 匿名（Lambda）函数

Python支持所谓的*匿名*或*lambda*函数，这是一种编写由单个语句组成的函数的方式，其结果就是返回值。它们使用`lambda`关键字定义，除了表示“我们正在声明一个匿名函数”外没有其他含义：

```python
def short_function(x):
    return x * 2

equiv_anon = lambda x: x * 2
```

在本书的其余部分，我通常将这些称为lambda函数。它们在数据分析中特别方便，因为正如你将看到的，许多数据转换函数会将函数作为参数。传递lambda函数通常比编写完整的函数声明甚至将lambda函数赋值给局部变量更简洁（也更清晰）。例如，考虑这个简单的例子：

```python
def apply_to_list(some_list, f):
    return [f(x) for x in some_list]

ints = [4, 0, 1, 5, 6]
apply_to_list(ints, lambda x: x * 2)
```

你也可以写成`[x * 2 for x in ints]`，但在这里我们能够简洁地将自定义操作符传递给`apply_to_list`函数。

再举一个例子，假设你想根据每个字符串中不同字母的数量对字符串集合进行排序：

```python
In [195]: strings = ['foo', 'card', 'bar', 'aaaa', 'abab']
```

这里我们可以将lambda函数传递给列表的`sort`方法：

```python
In [196]: strings.sort(key=lambda x: len(set(x)))

In [197]: strings
Out[197]: ['aaaa', 'foo', 'abab', 'bar', 'card']
```

> **注意**
> lambda函数被称为匿名函数的一个原因是，与使用`def`关键字声明的函数不同，函数对象本身从未被赋予显式的`__name__`属性。

#### 柯里化：部分参数应用

*柯里化*是计算机科学术语（以数学家哈斯凯尔·柯里命名），指的是通过*部分参数应用*从现有函数派生出新函数。例如，假设我们有一个简单的函数，用于将两个数字相加：

```python
def add_numbers(x, y):
    return x + y
```

使用这个函数，我们可以派生出一个单变量函数`add_five`，它将其参数加上5：

```python
add_five = lambda y: add_numbers(5, y)
```

`add_numbers`的第二个参数被称为*柯里化*的。这里并没有什么特别花哨的，因为我们所做的只是定义了一个调用现有函数的新函数。内置的`functools`模块可以使用`partial`函数来简化这个过程：

```python
from functools import partial
add_five = partial(add_numbers, 5)
```

### 生成器

拥有一种一致的方式来遍历序列（如列表中的对象或文件中的行）是Python的一个重要特性。这是通过*迭代器协议*实现的，它是一种使对象可迭代的通用方法。例如，遍历一个字典会生成字典的键：

```python
In [198]: some_dict = {'a': 1, 'b': 2, 'c': 3}

In [199]: for key in some_dict:
    .....:     print(key)
a
b
c
```

当你编写`for key in some_dict`时，Python解释器首先尝试从`some_dict`创建一个迭代器：

```python
In [200]: dict_iterator = iter(some_dict)

In [201]: dict_iterator
Out[201]: <dict_keyiterator at 0x7f3cb024e9d0>
```

迭代器是任何在`for`循环等上下文中使用时，会向Python解释器生成对象的对象。大多数期望列表或类列表对象的方法也会接受任何可迭代对象。这包括内置方法，如`min`、`max`和`sum`，以及类型构造函数，如`list`和`tuple`：

```python
In [202]: list(dict_iterator)
Out[202]: ['a', 'b', 'c']
```

*生成器*是一种方便的方式，类似于编写普通函数，用于构建新的可迭代对象。普通函数一次执行并返回一个结果，而生成器则以惰性方式返回一系列多个结果，在每个结果后暂停，直到请求下一个结果。要创建生成器，请在函数中使用`yield`关键字代替`return`：

```python
def squares(n=10):
    print(f'Generating squares from 1 to {n ** 2}')
    for i in range(1, n + 1):
        yield i ** 2
```

当你实际调用生成器时，不会立即执行任何代码：

```python
In [204]: gen = squares()

In [205]: gen
Out[205]: <generator object squares at 0x7f3cb020eff0>
```

直到你从生成器请求元素时，它才开始执行其代码：

```python
In [206]: for x in gen:
    .....:     print(x, end=' ')
Generating squares from 1 to 100
1 4 9 16 25 36 49 64 81 100
```

### 生成器表达式

创建生成器的另一种方式是使用*生成器表达式*。这是列表、字典和集合推导式的生成器类比。要创建一个，将原本是列表推导式的内容放在圆括号内，而不是方括号内：

```python
In [207]: gen = (x ** 2 for x in range(100))

In [208]: gen
Out[208]: <generator object <genexpr> at 0x7f3cb020f3e0>
```

这等同于以下更冗长的生成器：

```python
def _make_gen():
    for x in range(100):
        yield x ** 2
gen = _make_gen()
```

在某些情况下，生成器表达式可以代替列表推导式作为函数参数：

```python
In [209]: sum(x ** 2 for x in range(100))
Out[209]: 328350

In [210]: dict((i, i **2) for i in range(5))
Out[210]: {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

根据推导式表达式产生的元素数量，生成器版本有时可以显著更快。

### itertools模块

标准库`itertools`模块包含许多常见数据算法的生成器集合。例如，`groupby`接受任何序列和一个函数，根据函数的返回值对序列中的连续元素进行分组。以下是一个示例：

```python
In [211]: import itertools

In [212]: first_letter = lambda x: x[0]

In [213]: names = ['Alan', 'Adam', 'Wes', 'Will', 'Albert', 'Steven']

In [214]: for letter, names in itertools.groupby(names, first_letter):
    .....:     print(letter, list(names)) # names is a generator
A ['Alan', 'Adam']
W ['Wes', 'Will']
A ['Albert']
S ['Steven']
```

有关其他一些我经常发现有用的itertools函数列表，请参见表3-2。你可能想查看Python官方文档以了解更多关于这个有用的内置实用模块的信息。

表3-2. 一些有用的itertools函数

| 函数 | 描述 |
| :--- | :--- |
| combinations(iterable, k) | 生成可迭代对象中所有可能的k元组序列，忽略顺序且不重复（另见配套函数combinations_with_replacement） |
| permutations(iterable, k) | 生成可迭代对象中所有可能的k元组序列，考虑顺序 |
| groupby(iterable[, keyfunc]) | 为每个唯一键生成（键，子迭代器） |
| product(*iterables, repeat=1) | 生成输入可迭代对象的笛卡尔积作为元组，类似于嵌套的for循环 |

### 错误和异常处理

优雅地处理Python错误或*异常*是构建健壮程序的重要组成部分。在数据分析应用中，许多函数仅适用于特定类型的输入。例如，Python的`float`函数能够将字符串转换为浮点数，但在输入不当时会引发`ValueError`：

```python
In [215]: float('1.2345')
Out[215]: 1.2345

In [216]: float('something')
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-216-2649e4ade0e6> in <module>
----> 1 float('something')

ValueError: could not convert string to float: 'something'
```

假设我们想要一个优雅失败的`float`版本，返回输入参数。我们可以通过编写一个函数来实现，该函数将对`float`的调用放在`try`/`except`块中：

```python
def attempt_float(x):
    try:
        return float(x)
    except:
        return x
```

只有当`float(x)`引发异常时，才会执行`except`部分的代码：

```python
In [218]: attempt_float('1.2345')
Out[218]: 1.2345

In [219]: attempt_float('something')
Out[219]: 'something'
```

你可能注意到`float`可以引发除`ValueError`之外的异常：

```python
In [220]: float((1, 2))
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-220-82f777b0e564> in <module>
----> 1 float((1, 2))

TypeError: float() argument must be a string or a real number, not 'tuple'
```

你可能只想抑制ValueError，因为TypeError（输入不是字符串或数值）可能表示程序中的一个合法错误。为此，在except后写上异常类型：

```python
def attempt_float(x):
    try:
        return float(x)
    except ValueError:
        return x
```

然后我们有：

```python
In [222]: attempt_float((1, 2))
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-222-8b0026e9e6b7> in <module>
----> 1 attempt_float((1, 2))

<ipython-input-221-6209ddecd2b5> in attempt_float(x)
      1 def attempt_float(x):
      2     try:
----> 3         return float(x)
      4     except ValueError:
      5         return x

TypeError: float() argument must be a string or a real number, not 'tuple'
```

你可以通过编写一个异常类型元组来捕获多种异常类型（需要括号）：

```python
def attempt_float(x):
    try:
        return float(x)
    except (TypeError, ValueError):
        return x
```

在某些情况下，你可能不想抑制异常，但你希望无论`try`块中的代码是否成功，都执行一些代码。为此，使用`finally`：

```python
f = open(path, 'w')

try:
    write_to_file(f)
finally:
    f.close()
```

这里，文件句柄`f`将*始终*被关闭。类似地，你可以使用`else`来仅在`try:`块成功时执行代码：

```python
f = open(path, 'w')

try:
    write_to_file(f)
except:
    print('Failed')
else:
    print('Succeeded')
finally:
    f.close()
```

### IPython中的异常

如果你在`%run`脚本或执行任何语句时引发异常，IPython默认会打印完整的调用堆栈跟踪（traceback），并在堆栈中每个位置的上下文周围显示几行：

```python
In [10]: %run examples/ipython_bug.py
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/home/wesm/code/pydata-book/examples/ipython_bug.py in <module>()
     13     throws_an_exception()
```

## 3.3 文件与操作系统

本书大部分内容使用`pandas.read_csv`等高级工具从磁盘读取数据文件到Python数据结构中。然而，理解Python中文件操作的基础知识很重要。幸运的是，这相对简单，这也是Python在文本和文件处理方面如此受欢迎的原因之一。

要打开一个文件进行读写，可以使用内置的`open`函数，并指定相对或绝对文件路径：

```
In [224]: path = 'examples/segismundo.txt'

In [225]: f = open(path)
```

默认情况下，文件以只读模式`'r'`打开。然后我们可以像处理列表一样处理文件句柄`f`，并逐行迭代：

```
for line in f:
    pass
```

文件中的行会保留行尾符（EOL），因此你经常会看到类似这样的代码来获取一个不含行尾符的行列表：

```
In [226]: lines = [x.rstrip() for x in open(path)]

In [227]: lines
Out[227]:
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

当你使用`open`创建文件对象时，建议在使用完毕后关闭文件。关闭文件会将其资源释放回操作系统：

```
In [228]: f.close()
```

使清理已打开文件更简单的方法之一是使用`with`语句：

```
In [229]: with open(path) as f:
    .....:     lines = [x.rstrip() for x in f]
```

这将在退出`with`块时自动关闭文件`f`。未能确保文件关闭在许多小程序或脚本中不会引起问题，但在需要与大量文件交互的程序中可能会成为问题。

如果我们输入了`f = open(path, 'w')`，则会在*examples/segismundo.txt*处创建一个*新文件*（小心！），覆盖该位置的任何现有文件。还有`'x'`文件模式，它创建一个可写文件，但如果文件路径已存在则会失败。所有有效的文件读写模式列表请参见表3-3。

对于可读文件，最常用的方法包括`read`、`seek`和`tell`。`read`从文件中返回一定数量的字符。什么构成一个“字符”由文件的编码（例如UTF-8）决定，或者如果文件以二进制模式打开，则就是原始字节：

```
In [230]: f = open(path)

In [231]: f.read(10)
Out[231]: 'Sueña el r'

In [232]: f2 = open(path, 'rb')  # 二进制模式

In [233]: f2.read(10)
Out[233]: b'Sue\xc3\xb1a el '
```

`read`方法会将文件句柄的位置向前移动读取的字节数。`tell`返回当前位置：

```
In [234]: f.tell()
Out[234]: 11

In [235]: f2.tell()
Out[235]: 10
```

尽管我们从文件中读取了10个字符，但位置是11，因为使用默认编码解码10个字符需要那么多字节。你可以在`sys`模块中检查默认编码：

```
In [236]: import sys

In [237]: sys.getdefaultencoding()
Out[237]: 'utf-8'
```

`seek`将文件位置更改为文件中指定的字节位置：

```
In [238]: f.seek(3)
Out[238]: 3

In [239]: f.read(1)
Out[239]: 'ñ'
```

最后，我们记得关闭文件：

```
In [240]: f.close()

In [241]: f2.close()
```

*表3-3. Python文件模式*

| 模式 | 描述 |
| :--- | :--- |
| r | 只读模式 |
| w | 只写模式；创建新文件（会删除同名文件中的数据） |
| x | 只写模式；创建新文件，但如果文件路径已存在则失败 |
| a | 追加到现有文件（如果文件不存在则创建） |
| r+ | 读写模式 |
| b | 添加到模式中用于二进制文件（例如，`'rb'`或`'wb'`） |
| t | 文件的文本模式（自动将字节解码为Unicode）。如果未指定，这是默认模式。将`t`添加到其他模式以使用此模式（例如，`'rt'`或`'xt'`） |

要向文件写入文本，可以使用文件的`write`或`writelines`方法。例如，我们可以创建一个没有空行的`examples/segismundo.txt`版本，如下所示：

```
In [242]: path
Out[242]: 'examples/segismundo.txt'

In [243]: with open('tmp.txt', 'w') as handle:
    .....:     handle.writelines(x for x in open(path) if len(x) > 1)

In [244]: with open('tmp.txt') as f:
    .....:     lines = f.readlines()

In [245]: lines
Out[245]:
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

许多最常用的文件方法请参见表3-4。

### 表3-4. 重要的Python文件方法或属性

| 方法 | 描述 |
|---|---|
| `read([size])` | 从文件返回数据作为字符串，可选的`size`参数表示要读取的字节数 |
| `readable()` | 如果文件支持`read`操作则返回`True` |
| `readlines([size])` | 返回文件中的行列表，可选的`size`参数 |
| `write(str)` | 将传入的字符串写入文件 |
| `writable()` | 如果文件支持`write`操作则返回`True` |
| `writelines(strings)` | 将传入的字符串序列写入文件 |
| `close()` | 关闭句柄 |
| `flush()` | 将内部I/O缓冲区刷新到磁盘 |
| `seek(pos)` | 移动到指定的文件位置（整数） |
| `seekable()` | 如果文件对象支持寻址（即随机访问）则返回`True`（某些类文件对象不支持） |
| `tell()` | 以整数形式返回当前文件位置 |
| `closed` | 如果文件已关闭则为`True` |
| `encoding` | 用于将文件中的字节解释为Unicode的编码（通常是UTF-8） |

### 文件中的字节与Unicode

Python文件（无论是可读还是可写）的默认行为是*文本模式*，这意味着你打算使用Python字符串（即Unicode）进行工作。这与*二进制模式*形成对比，你可以通过在文件模式后附加`b`来获得二进制模式。回顾上一节中的文件（包含UTF-8编码的非ASCII字符），我们有：

```
In [248]: with open(path) as f:
    .....:     chars = f.read(10)

In [249]: chars
Out[249]: 'Sueña el r'
```

UTF-8是一种可变长度的Unicode编码，因此当我请求文件中的一定数量的字符时，Python会从文件中读取足够的字节（可能少至10个，多至40个字节）来解码那么多字符。如果我改为以`'rb'`模式打开文件，读取请求的是精确的字节数：

```
In [250]: with open(path, 'rb') as f:
    .....:     data = f.read(10)

In [251]: data
Out[251]: b'Sue\xc3\xb1a el '
```

根据文本编码，你可能能够自己将字节解码为`str`对象，但前提是每个编码的Unicode字符都是完整形成的：

```
In [252]: data.decode('utf8')
Out[252]: 'Sueña el '

In [253]: data[:4].decode('utf8')
---------------------------------------------------------------------------
UnicodeDecodeError                        Traceback (most recent call last)
<ipython-input-253-0ad9ad6a11bd> in <module>
----> 1 data[:4].decode('utf8')

UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc3 in position 3: unexpected end of data
```

文本模式结合`open`的编码选项，提供了一种从一种Unicode编码转换到另一种的便捷方式：

```
In [254]: sink_path = 'sink.txt'
```

在 [255]: with open(path) as source:
    .....:     with open(sink_path, 'xt', encoding='iso-8859-1') as sink:
    .....:         sink.write(source.read())

In [256]: with open(sink_path, encoding='iso-8859-1') as f:
    .....:     print(f.read(10))
Sueña el r

注意，除非以二进制模式打开文件，否则使用 `seek` 时要小心。如果文件位置落在定义 Unicode 字符的字节中间，后续的读取操作将会导致错误：

In [258]: f = open(path)

In [259]: f.read(5)
Out[259]: 'Sueña'

In [260]: f.seek(4)
Out[260]: 4

In [261]: f.read(1)
---------------------------------------------------------------------------
UnicodeDecodeError                        Traceback (most recent call last)
<ipython-input-261-5a354f952aa4> in <module>
----> 1 f.read(1)

~/miniconda/envs/book-env/lib/python3.10/codecs.py in decode(self, input, final)
    320         # decode input (taking the buffer into account)
    321         data = self.buffer + input
--> 322         (result, consumed) = self._buffer_decode(data, self.errors, final)
    323         # keep undecoded input until the next call
    324         self.buffer = data[consumed:]

UnicodeDecodeError: 'utf-8' codec can't decode byte 0xb1 in position 0: invalid start byte

In [262]: f.close()

如果你发现自己经常需要对非 ASCII 文本数据进行数据分析，那么掌握 Python 的 Unicode 功能将非常有价值。更多信息请参阅 [Python 的在线文档](https://docs.python.org/3/howto/unicode.html)。

## 3.4 结论

现在我们已经掌握了一些基础知识和 Python 环境与语言，是时候继续学习 NumPy 和 Python 中的面向数组计算了。

# 第 4 章 NumPy 基础：数组与向量化计算

> ### 给早期读者的说明

通过早期发布电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

这将是最终书籍的第 4 章。请注意，GitHub 仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的内容，请联系编辑 arufino@oreilly.com。

NumPy，即 Numerical Python 的缩写，是 Python 中最重要的数值计算基础包之一。许多提供科学计算功能的计算包都使用 NumPy 的数组对象作为数据交换的标准接口 *通用语言*。

以下是你将在 NumPy 中发现的一些功能：

-   ndarray，一个高效的多维数组，提供快速的面向数组的算术运算和灵活的 *广播* 能力。
-   用于对整个数据数组进行快速操作的数学函数，无需编写循环。
-   用于将数组数据读写到磁盘以及处理内存映射文件的工具。
-   线性代数、随机数生成和傅里叶变换功能。
-   用于将 NumPy 与用 C、C++ 或 FORTRAN 编写的库连接的 C API。

因为 NumPy 提供了一个全面且文档完善的 C API，所以将数据传递给用低级语言编写的外部库，以及让外部库将数据作为 NumPy 数组返回给 Python，都变得非常简单。这一特性使得 Python 成为包装遗留 C、C++ 或 Fortran 代码库并为其提供动态且易于访问的接口的首选语言。

虽然 NumPy 本身不提供建模或科学计算功能，但理解 NumPy 数组和面向数组计算将帮助你更有效地使用具有数组计算语义的工具，如 pandas。由于 NumPy 是一个庞大的主题，我将在后面更深入地介绍许多高级 NumPy 功能，如广播（参见附录 A）。要理解本书的其余部分，不需要这些高级功能中的许多，但它们可能在你深入 Python 科学计算时对你有所帮助。

对于大多数数据分析应用，我将关注的主要功能领域是：

-   用于数据整理和清理、子集化和过滤、转换以及任何其他类型计算的快速基于数组的操作
-   常见的数组算法，如排序、唯一值和集合操作
-   高效的描述性统计和数据聚合/汇总
-   用于合并和连接异构数据集的数据对齐和关系数据操作
-   将条件逻辑表示为数组表达式，而不是使用 `if-elif-else` 分支的循环
-   分组数据操作（聚合、转换、函数应用）

虽然 NumPy 为通用数值数据处理提供了计算基础，但许多读者会希望将 pandas 作为大多数统计或分析的基础，尤其是在表格数据上。pandas 还提供了一些更特定领域的功能，如时间序列操作，这些在 NumPy 中不存在。

> **注意**

Python 中的面向数组计算可以追溯到 1995 年，当时 Jim Hugunin 创建了 Numeric 库。在接下来的 10 年里，许多科学编程社区开始在 Python 中进行数组编程，但在 2000 年代初期，库生态系统变得支离破碎。2005 年，Travis Oliphant 能够将当时的 Numeric 和 Numarray 项目合并为 NumPy 项目，将社区团结在一个单一的数组计算框架周围。

NumPy 对于 Python 中的数值计算如此重要的原因之一是它专为处理大型数据数组的效率而设计。这有以下几个原因：

-   NumPy 在内部将数据存储在连续的内存块中，独立于其他内置的 Python 对象。NumPy 用 C 语言编写的算法库可以操作这块内存，无需任何类型检查或其他开销。NumPy 数组也比内置的 Python 序列使用更少的内存。
-   NumPy 操作对整个数组执行复杂的计算，无需 Python `for` 循环，这对于大型序列来说可能很慢。NumPy 比常规 Python 代码更快，因为其基于 C 的算法避免了常规解释型 Python 代码中存在的开销。

为了让你了解性能差异，考虑一个包含一百万个整数的 NumPy 数组和一个等效的 Python 列表：

In [7]: import numpy as np

In [8]: my_arr = np.arange(1000000)

In [9]: my_list = list(range(1000000))

现在让我们将每个序列乘以 2：

In [10]: %time for _ in range(10): my_arr2 = my_arr * 2
CPU times: user 12.2 ms, sys: 4.18 ms, total: 16.4 ms
Wall time: 15.9 ms

In [11]: %time for _ in range(10): my_list2 = [x * 2 for x in my_list]
CPU times: user 330 ms, sys: 50 ms, total: 380 ms
Wall time: 380 ms

基于 NumPy 的算法通常比其纯 Python 对应物快 10 到 100 倍（或更多），并且使用显著更少的内存。

## 4.1 NumPy ndarray：一个多维数组对象

NumPy 的关键特性之一是其 N 维数组对象，或称 ndarray，它是 Python 中大型数据集的快速、灵活的容器。数组使你能够使用与标量元素之间等效操作类似的语法对整个数据块执行数学操作。

为了让你了解 NumPy 如何使用与内置 Python 对象上的标量值类似的语法进行批量计算，我首先导入 NumPy 并生成一个小的随机数据数组：

In [12]: import numpy as np

# 生成一些随机数据

In [13]: rng = np.random.default_rng(seed=12345)

In [14]: data = rng.standard_normal((2, 3))

In [15]: data
Out[15]:
array([[-1.4238,  1.2637, -0.8707],
       [-0.2592, -0.0753, -0.7409]])

然后我用 `data` 编写数学运算：

In [16]: data * 10
Out[16]:
array([[-14.2383,  12.6373,  -8.7066],
       [ -2.5917,  -0.7534,  -7.4088]])

In [17]: data + data
Out[17]:
array([[-2.8477,  2.5275, -1.7413],
       [-0.5183, -0.1507, -1.4818]])

在第一个示例中，所有元素都乘以了 10。在第二个示例中，数组中每个“单元格”中的相应值被相加。

> **注意**

在本章和整本书中，我使用标准的 NumPy 约定，始终使用 `import numpy as np`。当然，你可以在代码中使用 `from numpy import *` 以避免编写 `np.`，但我建议不要养成这个习惯。`numpy` 命名空间很大，包含许多与内置 Python 函数（如 `min` 和 `max`）名称冲突的函数。

ndarray 是用于同质数据的通用多维容器；也就是说，所有元素必须是相同的类型。每个数组都有一个 `shape`，一个表示每个维度大小的元组，以及一个 `dtype`，一个描述数组 *数据类型* 的对象：

本章将向你介绍使用 NumPy 数组的基础知识，这应该足以让你跟上本书后续的内容。虽然对于许多数据分析应用来说，并不需要对 NumPy 有深入的理解，但熟练掌握面向数组的编程和思维，是成为 Python 科学计算专家的关键一步。

> **注意**
> 当你在本书正文中看到“数组”、“NumPy 数组”或“ndarray”时，在大多数情况下，它们都指的是 `ndarray` 对象。

#### 创建 ndarray

创建数组最简单的方法是使用 `array` 函数。它接受任何序列型对象（包括其他数组），并生成一个包含传入数据的新 NumPy 数组。例如，列表就是一个很好的转换候选对象：

```
In [20]: data1 = [6, 7.5, 8, 0, 1]

In [21]: arr1 = np.array(data1)

In [22]: arr1
Out[22]: array([6. , 7.5, 8. , 0. , 1. ])
```

嵌套序列，比如等长列表的列表，会被转换为多维数组：

```
In [23]: data2 = [[1, 2, 3, 4], [5, 6, 7, 8]]

In [24]: arr2 = np.array(data2)

In [25]: arr2
Out[25]:
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])
```

由于 `data2` 是一个列表的列表，NumPy 数组 `arr2` 具有两个维度，其形状（shape）是从数据中推断出来的。我们可以通过检查 `ndim` 和 `shape` 属性来确认这一点：

```
In [26]: arr2.ndim
Out[26]: 2

In [27]: arr2.shape
Out[27]: (2, 4)
```

除非明确指定（稍后会详细介绍），`np.array` 会尝试为它创建的数组推断一个合适的数据类型。数据类型存储在一个特殊的 `dtype` 元数据对象中；例如，在前面的两个例子中，我们有：

```
In [28]: arr1.dtype
Out[28]: dtype('float64')

In [29]: arr2.dtype
Out[29]: dtype('int64')
```

除了 `np.array`，还有许多其他函数可以用来创建新数组。例如，`zeros` 和 `ones` 分别创建给定长度或形状的全 0 或全 1 数组。`empty` 创建一个数组，但不将其值初始化为任何特定值。要使用这些方法创建更高维度的数组，可以传递一个元组作为形状参数：

```
In [30]: np.zeros(10)
Out[30]: array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])

In [31]: np.zeros((3, 6))
Out[31]:
array([[0., 0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0., 0.]])

In [32]: np.empty((2, 3, 2))
Out[32]:
array([[[0., 0.],
        [0., 0.],
        [0., 0.]],
       [[0., 0.],
        [0., 0.],
        [0., 0.]]])
```

> **警告**
> 不要假设 `np.empty` 会返回一个全为零的数组。此函数返回的是未初始化的内存，因此可能包含非零的“垃圾”值。

`arange` 是 Python 内置 `range` 函数的数组版本：

```
In [33]: np.arange(15)
Out[33]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11,
       12, 13, 14])
```

有关标准数组创建函数的简短列表，请参见表 4-1。由于 NumPy 专注于数值计算，如果未指定数据类型，在许多情况下将是 `float64`（浮点数）。

#### 表 4-1. 一些重要的 NumPy 数组创建函数

| 函数 | 描述 |
| :--- | :--- |
| `array` | 将输入数据（列表、元组、数组或其他序列类型）转换为 ndarray，通过推断 dtype 或显式指定 dtype；默认情况下会复制输入数据 |
| `asarray` | 将输入转换为 ndarray，但如果输入已经是 ndarray 则不进行复制 |
| `arange` | 类似于内置的 `range`，但返回的是 ndarray 而不是列表 |
| `ones`, `ones_like` | 生成具有给定形状和 dtype 的全 1 数组；`ones_like` 接受另一个数组并生成相同形状和 dtype 的全 1 数组 |
| `zeros`, `zeros_like` | 类似于 `ones` 和 `ones_like`，但生成的是全 0 数组 |
| `empty`, `empty_like` | 通过分配新内存来创建新数组，但不像 `ones` 和 `zeros` 那样填充任何值 |
| `full`, `full_like` | 生成具有给定形状和 dtype 的数组，所有值都设置为指定的“填充值”；`full_like` 接受另一个数组并生成相同形状和 dtype 的填充数组 |
| `eye`, `identity` | 创建一个 N × N 的单位矩阵（对角线为 1，其他位置为 0） |

### ndarray 的数据类型

*数据类型*或 `dtype` 是一个特殊的对象，它包含了 `ndarray` 将一块内存解释为特定类型数据所需的信息（或*元数据*，关于数据的数据）：

```
In [34]: arr1 = np.array([1, 2, 3], dtype=np.float64)

In [35]: arr2 = np.array([1, 2, 3], dtype=np.int32)

In [36]: arr1.dtype
Out[36]: dtype('float64')

In [37]: arr2.dtype
Out[37]: dtype('int32')
```

`dtype` 是 NumPy 与来自其他系统的数据交互时灵活性的来源。在大多数情况下，它们直接映射到底层的磁盘或内存表示，这使得将二进制数据流读写到磁盘以及与用 C 或 Fortran 等低级语言编写的代码连接成为可能。数值类型的命名方式相同：一个类型名称，如 `float` 或 `int`，后跟一个数字，表示每个元素的位数。一个标准的双精度浮点值（Python `float` 对象底层使用的类型）占用 8 字节或 64 位。因此，这种类型在 NumPy 中被称为 `float64`。有关 NumPy 支持的数据类型的完整列表，请参见表 4-2。

> **注意**
> 不要担心记忆 NumPy 的 `dtype`，特别是如果你是新用户。通常只需要关心你正在处理的数据的*大致种类*，无论是浮点数、复数、整数、布尔值、字符串还是通用的 Python 对象。当你需要更精确地控制数据在内存和磁盘上的存储方式时，尤其是对于大型数据集，了解你可以控制存储类型是很有帮助的。

#### 表 4-2. NumPy 数据类型

| 类型 | 类型代码 | 描述 |
| :--- | :--- | :--- |
| int8, uint8 | i1, u1 | 有符号和无符号 8 位（1 字节）整数类型 |
| int16, uint16 | i2, u2 | 有符号和无符号 16 位整数类型 |
| int32, uint32 | i4, u4 | 有符号和无符号 32 位整数类型 |
| int64, uint64 | i8, u8 | 有符号和无符号 64 位整数类型 |
| float16 | f2 | 半精度浮点数 |
| float32 | f4 或 f | 标准单精度浮点数；与 C 的 float 兼容 |
| float64 | f8 或 d | 标准双精度浮点数；与 C 的 double 和 Python 的 float 对象兼容 |
| float128 | f16 或 g | 扩展精度浮点数 |
| complex64, complex128, complex256 | c8, c16, c32 | 分别由两个 32、64 或 128 位浮点数表示的复数 |
| bool | ? | 存储 True 和 False 值的布尔类型 |
| object | O | Python 对象类型；值可以是任何 Python 对象 |
| string_ | S | 固定长度的 ASCII 字符串类型（每个字符 1 字节）；例如，要创建一个长度为 10 的字符串 dtype，使用 'S10' |
| unicode_ | U | 固定长度的 Unicode 类型（字节数取决于平台）；与 string_ 具有相同的规范语义（例如，'U10'） |

你可以使用 `ndarray` 的 `astype` 方法显式地将数组从一种 `dtype` 转换或*转换*为另一种：

```
In [38]: arr = np.array([1, 2, 3, 4, 5])

In [39]: arr.dtype
Out[39]: dtype('int64')

In [40]: float_arr = arr.astype(np.float64)

In [41]: float_arr
Out[41]: array([1., 2., 3., 4., 5.])

In [42]: float_arr.dtype
Out[42]: dtype('float64')
```

在这个例子中，整数被转换为浮点数。如果我将一些浮点数转换为整数类型，小数部分将被截断：

```
In [43]: arr = np.array([3.7, -1.2, -2.6, 0.5, 12.9, 10.1])

In [44]: arr
Out[44]: array([ 3.7, -1.2, -2.6, 0.5, 12.9, 10.1])

In [45]: arr.astype(np.int32)
Out[45]: array([ 3, -1, -2, 0, 12, 10], dtype=int32)
```

如果你有一个表示数字的字符串数组，你可以使用 `astype` 将它们转换为数值形式：

```
In [46]: numeric_strings = np.array(['1.25', '-9.6', '42'],
    dtype=np.string_)

In [47]: numeric_strings.astype(float)
Out[47]: array([ 1.25, -9.6 , 42. ])
```

> **警告**
> 使用 `numpy.string_` 类型时要小心，因为 NumPy 中的字符串数据是固定大小的，可能会在不警告的情况下截断输入。pandas 对非数值数据具有更直观的开箱即用行为。

如果转换因某些原因失败（例如无法转换为`float64`的字符串），将会引发`ValueError`。这里我有点偷懒，写了`float`而不是`np.float64`；NumPy将Python类型别名映射为其等效的数据类型。
你也可以使用另一个数组的dtype属性：

```
In [48]: int_array = np.arange(10)

In [49]: calibers = np.array([.22, .270, .357, .380, .44, .50],
        dtype=np.float64)

In [50]: int_array.astype(calibers.dtype)
Out[50]: array([0., 1., 2., 3., 4., 5., 6., 7., 8., 9.])
```

你也可以使用简写的类型代码字符串来引用dtype：

```
In [51]: empty_uint32 = np.empty(8, dtype='u4')

In [52]: empty_uint32
Out[52]:
array([[           0, 1075314688,            0, 1075707904,
           0, 1075838976,            0, 1072693248]], dtype=uint32)
```

> **注意**
调用`astype`*总是*会创建一个新数组（数据的副本），即使新dtype与旧dtype相同。

### NumPy数组的算术运算

数组之所以重要，是因为它们使你能够表达对数据的批量操作，而无需编写任何`for`循环。NumPy用户将此称为*向量化*。任何大小相等的数组之间的算术运算都会逐元素地应用该操作：

```
In [53]: arr = np.array([[1., 2., 3.], [4., 5., 6.]])

In [54]: arr
Out[54]:
array([[1., 2., 3.],
       [4., 5., 6.]])

In [55]: arr * arr
Out[55]:
array([[ 1.,  4.,  9.],
       [16., 25., 36.]])

In [56]: arr - arr
Out[56]:
array([[0., 0., 0.],
       [0., 0., 0.]])
```

与标量的算术运算会将标量参数传播到数组中的每个元素：

```
In [57]: 1 / arr
Out[57]:
array([[1.    , 0.5   , 0.3333],
       [0.25  , 0.2   , 0.1667]])

In [58]: arr ** 0.5
Out[58]:
array([[1.    , 1.4142, 1.7321],
       [2.    , 2.2361, 2.4495]])
```

相同大小数组之间的比较会产生布尔数组：

```
In [59]: arr2 = np.array([[0., 4., 1.], [7., 2., 12.]])

In [60]: arr2
Out[60]:
array([[ 0.,  4.,  1.],
       [ 7.,  2., 12.]])

In [61]: arr2 > arr
Out[61]:
array([[False,  True, False],
       [ True, False,  True]])
```

对不同大小数组之间操作的求值称为*广播*，将在附录A中更详细地讨论。对于本书的大部分内容，深入理解广播并非必需。

### 基本索引和切片

NumPy数组索引是一个深入的话题，因为你可能有许多方式来选择数据的子集或单个元素。一维数组很简单；表面上它们的行为类似于Python列表：

```
In [62]: arr = np.arange(10)

In [63]: arr
Out[63]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [64]: arr[5]
Out[64]: 5

In [65]: arr[5:8]
Out[65]: array([5, 6, 7])

In [66]: arr[5:8] = 12

In [67]: arr
Out[67]: array([ 0, 1, 2, 3, 4, 12, 12, 12, 8, 9])
```

如你所见，如果你将一个标量值赋给一个切片，如`arr[5:8] = 12`，该值会被传播（或从此称为*广播*）到整个选择区域。与Python内置列表的一个重要区别是，数组切片是原始数组的*视图*。这意味着数据不会被复制，对视图的任何修改都将反映在源数组中。

为了举例说明这一点，我首先创建`arr`的一个切片：

```
In [68]: arr_slice = arr[5:8]

In [69]: arr_slice
Out[69]: array([12, 12, 12])
```

现在，当我更改`arr_slice`中的值时，这些更改会反映在原始数组`arr`中：

```
In [70]: arr_slice[1] = 12345

In [71]: arr
Out[71]:
array([ 0, 1, 2, 3, 4, 12, 12345, 12, 8,
 9])
```

“裸”切片`[:]`将赋值给数组中的所有值：

```
In [72]: arr_slice[:] = 64

In [73]: arr
Out[73]: array([ 0, 1, 2, 3, 4, 64, 64, 64, 8, 9])
```

如果你是NumPy的新手，你可能会对此感到惊讶，特别是如果你使用过其他更倾向于复制数据的数组编程语言。由于NumPy被设计为能够处理非常大的数组，你可以想象如果NumPy坚持总是复制数据，将会带来性能和内存问题。

> **注意**

如果你想要一个ndarray切片的副本而不是视图，你需要显式地复制数组——例如，`arr[5:8].copy()`。

对于更高维度的数组，你有更多选择。在二维数组中，每个索引处的元素不再是标量，而是一维数组：

```
In [74]: arr2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

In [75]: arr2d[2]
Out[75]: array([7, 8, 9])
```

因此，可以递归地访问单个元素。但这有点太麻烦了，所以你可以传递一个逗号分隔的索引列表来选择单个元素。所以这两种方式是等效的：

```
In [76]: arr2d[0][2]
Out[76]: 3

In [77]: arr2d[0, 2]
Out[77]: 3
```

有关二维数组索引的图示，请参见图4-1。我发现将轴0视为数组的“行”，将轴1视为“列”很有帮助。

![](img/e0aed924a7c8ad029619b83820f6e774_156_0.png)

图4-1. NumPy数组中的元素索引

在多维数组中，如果你省略后面的索引，返回的对象将是一个由较高维度所有数据组成的低维ndarray。因此，在2 × 2 × 3数组`arr3d`中：

```
In [78]: arr3d = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]]])

In [79]: arr3d
Out[79]:
array([[[ 1,  2,  3],
        [ 4,  5,  6]],
       [[ 7,  8,  9],
        [10, 11, 12]]])
```

arr3d[0]是一个2 × 3数组：

```
In [80]: arr3d[0]
Out[80]:
array([[1, 2, 3],
       [4, 5, 6]])
```

标量值和数组都可以赋值给arr3d[0]：

```
In [81]: old_values = arr3d[0].copy()

In [82]: arr3d[0] = 42

In [83]: arr3d
Out[83]:
array([[[42, 42, 42],
        [42, 42, 42]],
       [[ 7,  8,  9],
        [10, 11, 12]]])

In [84]: arr3d[0] = old_values

In [85]: arr3d
Out[85]:
array([[[ 1,  2,  3],
        [ 4,  5,  6]],
       [[ 7,  8,  9],
        [10, 11, 12]]])
```

类似地，arr3d[1, 0]给你所有索引以(1, 0)开头的值，形成一个一维数组：

```
In [86]: arr3d[1, 0]
Out[86]: array([7, 8, 9])
```

这个表达式与我们分两步索引是相同的：

```
In [87]: x = arr3d[1]

In [88]: x
Out[88]:
array([[ 7,  8,  9],
       [10, 11, 12]])

In [89]: x[0]
Out[89]: array([7, 8, 9])
```

请注意，在所有这些选择数组子部分的情况下，返回的数组都是视图。

### 使用切片进行索引

与一维对象（如Python列表）一样，ndarray可以使用熟悉的语法进行切片：

```
In [90]: arr
Out[90]: array([ 0,  1,  2,  3,  4, 64, 64, 64,  8,  9])

In [91]: arr[1:6]
Out[91]: array([ 1,  2,  3,  4, 64])
```

考虑之前的二维数组`arr2d`。切片这个数组有点不同：

```
In [92]: arr2d
Out[92]:
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

In [93]: arr2d[:2]
Out[93]:
array([[1, 2, 3],
       [4, 5, 6]])
```

如你所见，它是沿着轴0（第一个轴）进行切片的。因此，切片选择沿某个轴的元素范围。将表达式`arr2d[:2]`读作“选择`arr2d`的前两行”会很有帮助。

你可以传递多个切片，就像传递多个索引一样：

```
In [94]: arr2d[:2, 1:]
Out[94]:
array([[2, 3],
       [5, 6]])
```

像这样切片时，你总是获得相同维度的数组视图。通过混合整数索引和切片，你可以获得更低维度的切片。

例如，我可以选择第二行但只选择前两列，如下所示：

```
In [95]: arr2d[1, :2]
Out[95]: array([4, 5])
```

类似地，我可以选择第三列但只选择前两行，如下所示：

```
In [96]: arr2d[:2, 2]
Out[96]: array([3, 6])
```

有关图示，请参见图4-2。请注意，单独的冒号表示取整个轴，因此你可以通过以下方式仅切片较高维度的轴：

```
In [97]: arr2d[:, :1]
Out[97]:
array([[1],
       [4],
       [7]])
```

当然，赋值给切片表达式会赋值给整个选择区域：

```
In [98]: arr2d[:2, 1:] = 0

In [99]: arr2d
Out[99]:
array([[1, 0, 0],
       [4, 0, 0],
       [7, 8, 9]])
```

### 表达式

### 形状

![](img/e0aed924a7c8ad029619b83820f6e774_160_0.png)

```
arr[:2, 1:]
```

```
(2, 2)
```

![](img/e0aed924a7c8ad029619b83820f6e774_160_1.png)

```
arr[2]
```

```
(3,)
```

```
arr[2, :]
```

```
(3,)
```

```
arr[2:, :]
```

```
(1, 3)
```

![](img/e0aed924a7c8ad029619b83820f6e774_160_2.png)

```
arr[:, :2]
```

```
(3, 2)
```

![](img/e0aed924a7c8ad029619b83820f6e774_160_3.png)

```
arr[1, :2]
```

```
(2,)
```

```
arr[1:2, :2]
```

```
(1, 2)
```

图 4-2. 二维数组切片

#### 布尔索引

让我们考虑一个例子，其中我们有一些数组中的数据和一个包含重复项的名称数组。我将在这里使用 `numpy.random` 中的 `standard_normal` 函数来生成一些随机正态分布数据：

```
In [100]: names = np.array(['Bob', 'Joe', 'Will', 'Bob', 'Will',
       ...:                 'Joe', 'Joe'])

In [101]: data = np.random.standard_normal((7, 4))

In [102]: names
Out[102]: array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'],
      dtype='<U4')

In [103]: data
Out[103]:
array([[-0.2047,  0.4789, -0.5194, -0.5557],
       [ 1.9658,  1.3934,  0.0929,  0.2817],
       [ 0.769 ,  1.2464,  1.0072, -1.2962],
       [ 0.275 ,  0.2289,  1.3529,  0.8864],
       [-2.0016, -0.3718,  1.669 , -0.4386],
       [-0.5397,  0.477 ,  3.2489, -1.0212],
       [-0.5771,  0.1241,  0.3026,  0.5238]])
```

假设每个名称对应 `data` 数组中的一行，我们想要选择所有对应名称为 'Bob' 的行。与算术运算一样，与数组的比较（例如 ==）也是向量化的。因此，将 `names` 与字符串 'Bob' 进行比较会产生一个布尔数组：

```
In [104]: names == 'Bob'
Out[104]: array([ True, False, False,  True, False, False, False])
```

这个布尔数组可以在索引数组时传递：

```
In [105]: data[names == 'Bob']
Out[105]:
array([[-0.2047,  0.4789, -0.5194, -0.5557],
       [ 0.275 ,  0.2289,  1.3529,  0.8864]])
```

布尔数组的长度必须与其索引的数组轴的长度相同。你甚至可以将布尔数组与切片或整数（或整数序列；稍后会详细介绍）混合使用。

在这些示例中，我从 `names == 'Bob'` 的行中选择，并索引列：

```
In [106]: data[names == 'Bob', 2:]
Out[106]:
array([[-0.5194, -0.5557],
       [ 1.3529,  0.8864]])

In [107]: data[names == 'Bob', 3]
Out[107]: array([-0.5557,  0.8864])
```

要选择除 `'Bob'` 之外的所有内容，你可以使用 `!=` 或使用 `~` 来否定条件：

```
In [108]: names != 'Bob'
Out[108]: array([False,  True,  True, False,  True,  True,
       True])

In [109]: ~(names == 'Bob')
Out[109]: array([False,  True,  True, False,  True,  True,
       True])

In [110]: data[~(names == 'Bob')]
Out[110]:
array([[ 1.9658,  1.3934,  0.0929,  0.2817],
       [ 0.769 ,  1.2464,  1.0072, -1.2962],
       [-2.0016, -0.3718,  1.669 , -0.4386],
       [-0.5397,  0.477 ,  3.2489, -1.0212],
       [-0.5771,  0.1241,  0.3026,  0.5238]])
```

当你想要反转由变量引用的布尔数组时，`~` 运算符会很有用：

```
In [111]: cond = names == 'Bob'

In [112]: data[~cond]
Out[112]:
array([[ 1.9658,  1.3934,  0.0929,  0.2817],
       [ 0.769 ,  1.2464,  1.0072, -1.2962],
       [-2.0016, -0.3718,  1.669 , -0.4386],
       [-0.5397,  0.477 ,  3.2489, -1.0212],
       [-0.5771,  0.1241,  0.3026,  0.5238]])
```

要从三个名称中选择两个来组合多个布尔条件，请使用布尔算术运算符，如 & (与) 和 | (或)：

```
In [113]: mask = (names == 'Bob') | (names == 'Will')

In [114]: mask
Out[114]: array([ True, False,  True,  True,  True, False,
       False])

In [115]: data[mask]
Out[115]:
array([[-0.2047,  0.4789, -0.5194, -0.5557],
       [ 0.769 ,  1.2464,  1.0072, -1.2962],
       [ 0.275 ,  0.2289,  1.3529,  0.8864],
       [-2.0016, -0.3718,  1.669 , -0.4386]])
```

通过布尔索引从数组中选择数据并将结果赋值给新变量 *总是* 会创建数据的副本，即使返回的数组没有变化。

> **注意**

Python 关键字 `and` 和 `or` 不适用于布尔数组。请改用 & (与) 和 | (或)。

使用布尔数组设置值的工作原理是将右侧的值或值替换到布尔数组值为 `True` 的位置。要将 `data` 中的所有负值设置为 0，我们只需要这样做：

```
In [116]: data[data < 0] = 0

In [117]: data
Out[117]:
array([[0.    , 0.4789, 0.    , 0.    ],
       [1.9658, 1.3934, 0.0929, 0.2817],
       [0.769 , 1.2464, 1.0072, 0.    ],
       [0.275 , 0.2289, 1.3529, 0.8864],
       [0.    , 0.    , 1.669 , 0.    ],
       [0.    , 0.477 , 3.2489, 0.    ],
       [0.    , 0.1241, 0.3026, 0.5238]])
```

你也可以使用一维布尔数组设置整行或整列：

```
In [118]: data[names != 'Joe'] = 7

In [119]: data
Out[119]:
array([[7.    , 7.    , 7.    , 7.    ],
       [1.9658, 1.3934, 0.0929, 0.2817],
       [7.    , 7.    , 7.    , 7.    ],
       [7.    , 7.    , 7.    , 7.    ],
       [7.    , 7.    , 7.    , 7.    ],
       [0.    , 0.477 , 3.2489, 0.    ],
       [0.    , 0.1241, 0.3026, 0.5238]])
```

正如我们稍后将看到的，对二维数据进行这些类型的操作使用 pandas 会很方便。

#### 花式索引

*花式索引* 是 NumPy 采用的一个术语，用于描述使用整数数组进行索引。假设我们有一个 8 × 4 的数组：

```
In [120]: arr = np.empty((8, 4))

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

要按特定顺序选择行的子集，你可以简单地传递一个整数列表或 ndarray 来指定所需的顺序：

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

传递多个索引数组会做些稍微不同的事情；它选择一个一维数组，其中的元素对应于每个索引元组：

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

我们将在附录 A 中更详细地介绍 `reshape` 方法。
这里选择了元素 (1, 0), (5, 3), (7, 1) 和 (2, 2)。无论数组有多少维（这里只有 2 维），使用多个整数数组进行花式索引的结果总是一维的。

在这种情况下，花式索引的行为与一些用户（包括我自己）可能预期的略有不同，即选择矩阵行和列的子集所形成的矩形区域。以下是实现该目标的一种方法：

```
In [128]: arr[[1, 5, 7, 2]][:, [0, 3, 1, 2]]
Out[128]:
array([[ 4,  7,  5,  6],
       [20, 23, 21, 22],
       [28, 31, 29, 30],
       [ 8, 11,  9, 10]])
```

请记住，花式索引与切片不同，它总是将数据复制到一个新数组中。

### 转置数组和交换轴

转置是重塑的一种特殊形式，它同样返回底层数据的视图而不复制任何内容。数组具有 `transpose` 方法和特殊的 `T` 属性：

```
In [129]: arr = np.arange(15).reshape((3, 5))

In [130]: arr
Out[130]:
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])

In [131]: arr.T
Out[131]:
array([[ 0,  5, 10],
       [ 1,  6, 11],
       [ 2,  7, 12],
```

在进行矩阵计算时，你可能会经常这样做——例如，使用 `np.dot` 计算内积矩阵：

```
In [132]: arr = np.random.standard_normal((6, 3))

In [133]: arr
Out[133]:
array([[ 0.0009,  1.3438, -0.7135],
       [-0.8312, -2.3702, -1.8608],
       [-0.8608,  0.5601, -1.2659],
       [ 0.1198, -1.0635,  0.3329],
       [-2.3594, -0.1995, -1.542 ],
       [-0.9707, -1.307 ,  0.2863]])

In [134]: np.dot(arr.T, arr)
Out[134]:
array([[ 7.9553,  3.1013,  6.0357],
       [ 3.1013, 10.6168,  2.3219],
       [ 6.0357,  2.3219,  8.1447]])
```

`@` 中缀运算符是进行矩阵乘法的另一种方式：

```
In [135]: arr.T @ arr
Out[135]:
array([[ 7.9553,  3.1013,  6.0357],
       [ 3.1013, 10.6168,  2.3219],
       [ 6.0357,  2.3219,  8.1447]])
```

对于更高维度的数组，`transpose` 可以接受一个轴编号的元组来重新排列轴：

```
In [136]: arr = np.arange(16).reshape((2, 2, 4))

In [137]: arr
Out[137]:
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7]],
       [[ 8,  9, 10, 11],
        [12, 13, 14, 15]]])

In [138]: arr.transpose((1, 0, 2))
Out[138]:
array([[[ 0,  1,  2,  3],
        [ 8,  9, 10, 11]],
       [[ 4,  5,  6,  7],
        [12, 13, 14, 15]]])
```

这里，轴的顺序被重新排列为：第二轴在前，第一轴在后，最后一轴保持不变。虽然多维转置可能难以可视化，但它只是数组的一种“重新定向”，不会导致任何数据被复制或移动。

使用 `.T` 进行简单转置是交换轴的一个特例。`ndarray` 有一个 `swapaxes` 方法，它接受一对轴编号，并交换指定的轴以重新排列数据：

```
In [139]: arr
Out[139]:
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7]],
       [[ 8,  9, 10, 11],
        [12, 13, 14, 15]]])

In [140]: arr.swapaxes(1, 2)
Out[140]:
array([[[ 0,  4],
        [ 1,  5],
        [ 2,  6],
        [ 3,  7]],
       [[ 8, 12],
        [ 9, 13],
        [10, 14],
        [11, 15]]])
```

`swapaxes` 同样返回数据的视图，而不进行复制。

## 4.2 通用函数：快速的逐元素数组函数

通用函数，或 *ufunc*，是对 `ndarray` 中的数据执行逐元素操作的函数。你可以将它们视为对简单函数的快速向量化包装，这些简单函数接受一个或多个标量值，并产生一个或多个标量结果。

许多 ufunc 是简单的逐元素变换，比如 `sqrt` 或 `exp`：

```
In [141]: arr = np.arange(10)

In [142]: arr
Out[142]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [143]: np.sqrt(arr)
Out[143]:
array([0.        , 1.        , 1.41421356, 1.73205081, 2.        ,
       2.23606798, 2.44948974, 2.64575131, 2.82842712, 3.        ])

In [144]: np.exp(arr)
Out[144]:
array([1.00000000e+00, 2.71828183e+00, 7.38905610e+00, 2.00855369e+01,
       5.45981500e+01, 1.48413159e+02, 4.03428793e+02, 1.09663316e+03,
       2.98095799e+03, 8.10308393e+03])
```

这些被称为 *一元* ufunc。其他的，比如 `add` 或 `maximum`，接受两个数组（因此是 *二元* ufunc），并返回一个数组作为结果：

```
In [145]: x = np.random.standard_normal(8)

In [146]: y = np.random.standard_normal(8)

In [147]: x
Out[147]:
array([ 0.378 , -0.7539,  0.3313,  1.3497,  0.0699,  0.2467, -0.0119,
        1.0048])

In [148]: y
Out[148]:
array([ 1.3272, -0.9193, -1.5491,  0.0222,  0.7584, -0.6605,  0.8626,
       -0.01  ])

In [149]: np.maximum(x, y)
Out[149]:
array([ 1.3272, -0.7539,  0.3313,  1.3497,  0.7584,  0.2467,
       0.8626,  1.0048])
```

这里，`numpy.maximum` 计算了 `x` 和 `y` 中元素的逐元素最大值。

虽然不常见，但 ufunc 可以返回多个数组。`modf` 就是一个例子，它是内置 Python 函数 `divmod` 的向量化版本；它返回浮点数组的小数部分和整数部分：

```
In [150]: arr = np.random.standard_normal(7) * 5

In [151]: arr
Out[151]:
array([  0.25 ,   3.3511,   4.2648,  -4.7793,  -0.1175, -11.5212,
        -3.2623])

In [152]: remainder, whole_part = np.modf(arr)

In [153]: remainder
Out[153]: array([ 0.25 ,  0.3511,  0.2648, -0.7793, -0.1175, -0.5212, -0.2623])

In [154]: whole_part
Out[154]: array([  0.,   3.,   4.,  -4.,  -0., -11.,  -3.])
```

Ufunc 接受一个可选的 `out` 参数，允许它们将结果赋值给一个现有的数组，而不是创建一个新数组：

```
In [155]: arr
Out[155]:
array([  0.25 ,   3.3511,   4.2648,  -4.7793,  -0.1175, -11.5212,
        -3.2623])

In [156]: out = np.zeros_like(arr)

In [157]: np.add(arr, 1)
Out[157]:
array([ 1.25 ,  4.3511,  5.2648, -3.7793,  0.8825, -10.5212,
        -2.2623])

In [158]: np.add(arr, 1, out=out)
Out[158]:
array([ 1.25 ,  4.3511,  5.2648, -3.7793,  0.8825, -10.5212,
        -2.2623])

In [159]: out
Out[159]:
array([ 1.25 ,  4.3511,  5.2648, -3.7793,  0.8825, -10.5212,
        -2.2623])
```

有关 NumPy 部分 ufunc 的列表，请参见表 4-3 和 4-4。新的 ufunc 不断被添加到 NumPy 中，因此查阅在线 NumPy 文档是获取完整列表的最佳方式。

### 表 4-3. 部分一元 ufunc

| 函数 | 描述 |
| :--- | :--- |
| `abs`, `fabs` | 逐元素计算整数、浮点数或复数值的绝对值 |
| `sqrt` | 计算每个元素的平方根（等同于 `arr ** 0.5`） |
| `square` | 计算每个元素的平方（等同于 `arr ** 2`） |
| `exp` | 计算每个元素的指数 $e^x$ |
| `log`, `log10`, `log2`, `log1p` | 分别计算自然对数（以 $e$ 为底）、以 10 为底的对数、以 2 为底的对数以及 $\log(1+x)$ |
| `sign` | 计算每个元素的符号：1（正数）、0（零）或 -1（负数） |
| `ceil` | 计算每个元素的天花板值（即大于或等于该数的最小整数） |
| `floor` | 计算每个元素的地板值（即小于或等于该数的最大整数） |
| `rint` | 将元素四舍五入到最接近的整数，保留 `dtype` |
| `modf` | 将数组的小数部分和整数部分作为单独的数组返回 |
| `isnan` | 返回一个布尔数组，指示每个值是否为 `NaN`（非数字） |
| `isfinite`, `isinf` | 分别返回一个布尔数组，指示每个元素是有限的（非 `inf`，非 `NaN`）还是无限的 |
| `cos`, `cosh`, `sin`, `sinh`, `tan`, `tanh` | 常规和双曲三角函数 |
| `arccos`, `arccosh`, `arcsin`, `arcsinh`, `arctan`, `arctanh` | 反三角函数 |
| `logical_not` | 逐元素计算 not x 的真值（等同于 ~arr）。 |

### 表 4-4. 部分二元通用函数

| 函数 | 描述 |
| :--- | :--- |
| `add` | 将数组中的对应元素相加 |
| `subtract` | 从第一个数组中减去第二个数组的元素 |
| `multiply` | 数组元素相乘 |
| `divide`, `floor_divide` | 除法或地板除法（截断余数） |
| `power` | 将第一个数组中的元素提升到第二个数组中指定的幂 |
| `maximum`, `fmax` | 逐元素最大值；`fmax` 忽略 NaN |
| `minimum`, `fmin` | 逐元素最小值；`fmin` 忽略 NaN |
| `mod` | 逐元素取模（除法的余数） |
| `copysign` | 将第二个参数的符号复制到第一个参数的值上 |
| `greater`, `greater_equal`, `less`, `less_equal`, `equal`, `not_equal` | 执行逐元素比较，产生布尔数组（等同于中缀运算符 >, >=, <, <=, ==, !=） |
| `logical_and` | 计算逐元素 AND (&) 逻辑运算的真值。 |
| `logical_or` | 计算逐元素 OR (|) 逻辑运算的真值。 |
| `logical_xor` | 计算逐元素 XOR (^) 逻辑运算的真值。 |

## 4.3 面向数组的编程

使用 NumPy 数组使你能够将许多数据处理任务表达为简洁的数组表达式，否则这些任务可能需要编写循环。这种用数组表达式替代显式循环的做法被一些人称为 *向量化*。通常，向量化的数组操作会比纯 Python 等效操作快得多，在任何类型的数值计算中影响最大。稍后，在附录 A 中，我将解释 *广播*，这是一种强大的向量化计算方法。

作为一个简单的例子，假设我们希望在一个规则的值网格上计算函数 `sqrt(x^2 + y^2)`。`np.meshgrid` 函数接受两个一维数组，并生成两个二维矩阵，对应于两个数组中所有 (x, y) 对：

```
In [160]: points = np.arange(-5, 5, 0.01) # 1000 个等间距的点

In [161]: xs, ys = np.meshgrid(points, points)

In [162]: ys
Out[162]:
array([[-5.  , -5.  , -5.  , ..., -5.  , -5.  , -5.  ],
       [-4.99, -4.99, -4.99, ..., -4.99, -4.99, -4.99],
       [-4.98, -4.98, -4.98, ..., -4.98, -4.98, -4.98],
       ...,
       [ 4.97,  4.97,  4.97, ...,  4.97,  4.97,  4.97],
       [ 4.98,  4.98,  4.98, ...,  4.98,  4.98,  4.98],
       [ 4.99,  4.99,  4.99, ...,  4.99,  4.99,  4.99]])
```

现在，计算该函数就变成了编写与两个点相同的表达式：

```
In [163]: z = np.sqrt(xs ** 2 + ys ** 2)

In [164]: z
Out[164]:
array([[7.0711, 7.064 , 7.0569, ..., 7.0499, 7.0569, 7.064 ],
       [7.064 , 7.0569, 7.0499, ..., 7.0428, 7.0499, 7.0569],
       [7.0569, 7.0499, 7.0428, ..., 7.0357, 7.0428, 7.0499],
       ...,
       [7.0499, 7.0428, 7.0357, ..., 7.0286, 7.0357, 7.0428],
```

作为第9章的预览，我使用matplotlib来创建这个二维数组的可视化：

```
In [165]: import matplotlib.pyplot as plt

In [166]: plt.imshow(z, cmap=plt.cm.gray); plt.colorbar()
Out[166]: <matplotlib.colorbar.Colorbar at 0x7f7f111e5210>

In [167]: plt.title("Image plot of $\sqrt{x^2 + y^2}$ for a grid of values")
Out[167]: Text(0.5, 1.0, 'Image plot of $\sqrt{x^2 + y^2}$ for a grid of values')
```

参见图4-3。这里我使用了matplotlib的`imshow`函数，从一个函数值的二维数组创建了图像图。

## $\sqrt{x^2 + y^2}$ 在网格值上的图像图

![](img/e0aed924a7c8ad029619b83820f6e774_177_0.png)

图4-3. 在网格上计算的函数图

> **注意**

术语*向量化*用于描述其他一些计算机科学概念，但在本书中，我用它来描述对整个数据数组同时进行的操作，而不是使用Python `for`循环逐个值地处理。

### 将条件逻辑表示为数组操作

`numpy.where`函数是三元表达式`x if condition else y`的向量化版本。假设我们有一个布尔数组和两个值数组：

```
In [170]: xarr = np.array([1.1, 1.2, 1.3, 1.4, 1.5])

In [171]: yarr = np.array([2.1, 2.2, 2.3, 2.4, 2.5])

In [172]: cond = np.array([True, False, True, True, False])
```

假设我们想在`cond`中对应值为`True`时从`xarr`中取值，否则从`yarr`中取值。使用列表推导式实现可能如下：

```
In [173]: result = [(x if c else y)
         ......:           for x, y, c in zip(xarr, yarr, cond)]

In [174]: result
Out[174]: [1.1, 2.2, 1.3, 1.4, 2.5]
```

这存在多个问题。首先，对于大型数组，它不会很快（因为所有工作都在解释型Python代码中完成）。其次，它不适用于多维数组。使用`np.where`，你可以通过一次函数调用完成：

```
In [175]: result = np.where(cond, xarr, yarr)

In [176]: result
Out[176]: array([1.1, 2.2, 1.3, 1.4, 2.5])
```

`np.where`的第二个和第三个参数不需要是数组；其中一个或两个可以是标量。`where`在数据分析中的一个典型用途是基于另一个数组生成新的值数组。假设你有一个随机生成的数据矩阵，并且想将所有正值替换为2，所有负值替换为-2。使用`np.where`可以做到这一点：

```
In [177]: arr = np.random.standard_normal((4, 4))

In [178]: arr
Out[178]:
array([[-1.2183, -1.3326,  1.0746,  0.7236],
       [ 0.69  ,  1.0015, -0.5031, -0.6223],
       [-0.9212, -0.7262,  0.2229,  0.0513],
       [-1.1577,  0.8167,  0.4336,  1.0107]])

In [179]: arr > 0
Out[179]:
array([[False, False,  True,  True],
       [ True,  True, False, False],
       [False, False,  True,  True],
       [False,  True,  True,  True]])

In [180]: np.where(arr > 0, 2, -2)
Out[180]:
array([[-2, -2,  2,  2],
       [ 2,  2, -2, -2],
       [-2, -2,  2,  2],
       [-2,  2,  2,  2]])
```

使用`np.where`时，可以组合标量和数组。例如，我可以将`arr`中的所有正值替换为常量2，如下所示：

```
In [181]: np.where(arr > 0, 2, arr) # set only positive values to 2
Out[181]:
array([[-1.2183, -1.3326,  2.     ,  2.     ],
       [ 2.     ,  2.     , -0.5031, -0.6223],
       [-0.9212, -0.7262,  2.     ,  2.     ],
       [-1.1577,  2.     ,  2.     ,  2.     ]])
```

传递给`np.where`的数组可以不仅仅是大小相等的数组或标量。

### 数学和统计方法

一组计算整个数组或沿轴数据的统计信息的数学函数，可以作为数组类的方法访问。你可以使用聚合（有时称为*归约*）函数，如`sum`、`mean`和`std`（标准差），通过调用数组实例方法或使用顶级NumPy函数。

这里我生成一些正态分布的随机数据并计算一些聚合统计量：

```
In [182]: arr = np.random.standard_normal((5, 4))

In [183]: arr
Out[183]:
array([[ 1.8249, -0.9975,  0.8506, -0.1316],
       [ 0.9124,  0.1882,  2.1695, -0.1149],
       [ 2.0037,  0.0296,  0.7953,  0.1181],
       [-0.7485,  0.585 ,  0.1527, -1.5657],
       [-0.5625, -0.0327, -0.929 , -0.4826]])

In [184]: arr.mean()
Out[184]: 0.20324366221224005

In [185]: np.mean(arr)
Out[185]: 0.20324366221224005

In [186]: arr.sum()
Out[186]: 4.064873244244801
```

像`mean`和`sum`这样的函数接受一个可选的`axis`参数，用于在给定轴上计算统计量，结果是一个维度减少一的数组：

```
In [187]: arr.mean(axis=1)
Out[187]: array([ 0.3866,  0.7888,  0.7367, -0.3941, -0.5017])

In [188]: arr.sum(axis=0)
Out[188]: array([ 3.4299, -0.2274,  3.039 , -2.1766])
```

这里，`arr.mean(1)`（等同于`arr.mean(axis=1)`）表示“跨列计算均值”，而`arr.sum(0)`表示“沿行求和”。

其他方法如`cumsum`和`cumprod`不进行聚合，而是生成一个中间结果的数组：

```
In [189]: arr = np.array([0, 1, 2, 3, 4, 5, 6, 7])

In [190]: arr.cumsum()
Out[190]: array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

在多维数组中，像`cumsum`这样的累积函数返回一个大小相同的数组，但根据每个较低维度的切片，沿指定轴计算部分聚合：

```
In [191]: arr = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])

In [192]: arr
Out[192]:
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])

In [193]: arr.cumsum(axis=0)
Out[193]:
array([[ 0,  1,  2],
       [ 3,  5,  7],
       [ 9, 12, 15]])

In [194]: arr.cumprod(axis=1)
Out[194]:
array([[  0,   0,   0],
       [  3,  12,  60],
       [  6,  42, 336]])
```

完整列表请参见表4-5。我们将在后面的章节中看到许多这些方法的实际应用示例。

#### 表4-5. 基本数组统计方法

| 方法 | 描述 |
| :--- | :--- |
| `sum` | 数组所有元素或沿轴的和；零长度数组的和为0 |
| `mean` | 算术平均值；在零长度数组上无效（返回NaN） |
| `std`, `var` | 分别为标准差和方差 |
| `min`, `max` | 最小值和最大值 |
| `argmin`, `argmax` | 分别为最小和最大元素的索引 |
| `cumsum` | 从0开始的元素累积和 |
| `cumprod` | 从1开始的元素累积积 |

### 布尔数组的方法

在前面的方法中，布尔值被强制转换为1（`True`）和0（`False`）。因此，`sum`经常被用作计算布尔数组中`True`值数量的手段：

```
In [195]: arr = np.random.standard_normal(100)

In [196]: (arr > 0).sum() # Number of positive values
Out[196]: 44

In [197]: (arr <= 0).sum() # Number of non-positive values
Out[197]: 56
```

还有两个额外的方法`any`和`all`，特别适用于布尔数组。`any`测试数组中是否有一个或多个值为`True`，而`all`检查是否所有值都为`True`：

```
In [198]: bools = np.array([False, False, True, False])

In [199]: bools.any()
Out[199]: True

In [200]: bools.all()
Out[200]: False
```

这些方法也适用于非布尔数组，其中非零元素被视为`True`。

#### 排序

像Python的内置列表类型一样，NumPy数组可以使用`sort`方法进行原地排序：

```
In [201]: arr = np.random.standard_normal(6)

In [202]: arr
Out[202]: array([-0.825 , -2.6444, -0.153 , -0.7519, -0.1326,
       1.4573])

In [203]: arr.sort()

In [204]: arr
Out[204]: array([-2.6444, -0.825 , -0.7519, -0.153 , -0.1326,
       1.4573])
```

你可以通过向`sort`传递轴号，沿轴对多维数组中的每个一维部分进行原地排序：

```
In [205]: arr = np.random.standard_normal((5, 3))

In [206]: arr
Out[206]:
array([[ 0.6095, -0.4938,  1.24  ],
       [-0.1357,  1.43  , -0.8469],
       [ 0.6033,  1.2636, -0.2555],
       [-0.4457,  0.4684, -0.9616],
       [-1.8245,  0.6254,  1.0229]])

In [207]: arr.sort(1)

In [208]: arr
Out[208]:
array([[-0.4938,  0.6095,  1.24  ],
       [-0.8469, -0.1357,  1.43  ],
       [-0.2555,  0.6033,  1.2636],
```

```
[-0.9616, -0.4457, 0.4684],
[-1.8245, 0.6254, 1.0229]])
```

顶层方法 `np.sort` 返回一个数组的排序副本，而不是原地修改数组。例如：

```
In [209]: arr2 = np.array([5, -10, 7, 1, 0, -3])

In [210]: sorted_arr2 = np.sort(arr2)

In [211]: sorted_arr2
Out[211]: array([-10, -3, 0, 1, 5, 7])
```

关于使用 NumPy 排序方法的更多细节，以及更高级的技术（如间接排序），请参见附录 A。其他几种与排序相关的数据操作（例如，按一列或多列对数据表进行排序）也可以在 pandas 中找到。

### 唯一值及其他集合逻辑

NumPy 对一维 ndarray 提供了一些基本的集合操作。一个常用的是 `np.unique`，它返回数组中排序后的唯一值：

```
In [212]: names = np.array(['Bob', 'Joe', 'Will', 'Bob', 'Will',
       'Joe', 'Joe'])

In [213]: np.unique(names)
Out[213]: array(['Bob', 'Joe', 'Will'], dtype='<U4')

In [214]: ints = np.array([3, 3, 3, 2, 2, 1, 1, 4, 4])

In [215]: np.unique(ints)
Out[215]: array([1, 2, 3, 4])
```

将 `np.unique` 与纯 Python 的替代方案进行对比：

```
In [216]: sorted(set(names))
Out[216]: ['Bob', 'Joe', 'Will']
```

另一个函数 `np.in1d` 测试一个数组中的值是否存在于另一个数组中，返回一个布尔数组：

```
In [217]: values = np.array([6, 0, 0, 3, 2, 5, 6])

In [218]: np.in1d(values, [2, 3, 6])
Out[218]: array([ True, False, False,  True,  True, False,
       True])
```

有关 NumPy 中集合函数的列表，请参见表 4-6。

#### 表 4-6. 数组集合操作

| 方法 | 描述 |
| :--- | :--- |
| `unique(x)` | 计算 x 中排序后的唯一元素 |
| `intersect1d(x, y)` | 计算 x 和 y 中排序后的公共元素 |
| `union1d(x, y)` | 计算元素的排序并集 |
| `in1d(x, y)` | 计算一个布尔数组，指示 x 的每个元素是否包含在 y 中 |
| `setdiff1d(x, y)` | 集合差，x 中存在但 y 中不存在的元素 |
| `setxor1d(x, y)` | 集合对称差；存在于任一数组中但不同时存在于两个数组中的元素 |

## 4.4 数组的文件输入和输出

NumPy 能够以某些文本或二进制格式将数据保存到磁盘或从磁盘加载。在本节中，我只讨论 NumPy 的内置二进制格式，因为大多数用户会更喜欢使用 pandas 和其他工具来加载文本或表格数据（更多内容请参见第 6 章）。

`np.save` 和 `np.load` 是高效地将数组数据保存到磁盘和从磁盘加载的两个主要函数。数组默认以未压缩的原始二进制格式保存，文件扩展名为 `.npy`：

```
In [219]: arr = np.arange(10)

In [220]: np.save('some_array', arr)
```

如果文件路径尚未以 `.npy` 结尾，系统会自动添加该扩展名。然后可以使用 `np.load` 加载磁盘上的数组：

```
In [221]: np.load('some_array.npy')
Out[221]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

你可以使用 `np.savez` 并将数组作为关键字参数传递，将多个数组保存到一个未压缩的归档文件中：

```
In [222]: np.savez('array_archive.npz', a=arr, b=arr)
```

加载 `.npz` 文件时，你会得到一个类似字典的对象，它会延迟加载各个数组：

```
In [223]: arch = np.load('array_archive.npz')

In [224]: arch['b']
Out[224]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

如果你的数据压缩效果很好，你可能希望改用 `numpy.savez_compressed`：

```
In [225]: np.savez_compressed('arrays_compressed.npz', a=arr,
    b=arr)
```

## 4.5 线性代数

线性代数运算，如矩阵乘法、分解、行列式和其他方阵数学运算，是许多数组库的重要组成部分。与某些语言（如 MATLAB）不同，使用 `*` 乘以两个二维数组是逐元素乘积，而不是矩阵点积。因此，有一个函数 `dot`，既是数组方法，也是 `numpy` 命名空间中的函数，用于矩阵乘法：

```
In [229]: x = np.array([[1., 2., 3.], [4., 5., 6.]])

In [230]: y = np.array([[6., 23.], [-1, 7], [8, 9]])

In [231]: x
Out[231]:
array([[1., 2., 3.],
       [4., 5., 6.]])

In [232]: y
Out[232]:
array([[ 6., 23.],
       [-1.,  7.],
       [ 8.,  9.]])

In [233]: x.dot(y)
Out[233]:
array([[ 28.,  64.],
       [ 67., 181.]])
```

x.dot(y) 等同于 np.dot(x, y)：

```
In [234]: np.dot(x, y)
Out[234]:
array([[ 28.,  64.],
       [ 67., 181.]])
```

二维数组与适当大小的一维数组之间的矩阵乘积会产生一个一维数组：

```
In [235]: np.dot(x, np.ones(3))
Out[235]: array([ 6., 15.])
```

@ 符号（自 Python 3.5 起）也可以作为执行矩阵乘法的中缀运算符：

```
In [236]: x @ np.ones(3)
Out[236]: array([ 6., 15.])
```

numpy.linalg 拥有一套标准的矩阵分解以及求逆和行列式等函数。这些函数底层是通过与其他语言（如 MATLAB 和 R）中使用的、经过实战检验的优化线性代数库（如 BLAS、LAPACK，或者可能（取决于你的 NumPy 构建）是专有的 Intel MKL（数学内核库））来实现的：

```
In [237]: from numpy.linalg import inv, qr

In [238]: X = np.random.standard_normal((5, 5))

In [239]: mat = X.T.dot(X)

In [240]: inv(mat)
Out[240]:
array([[  0.82  ,   2.096 ,   1.0555,  -1.7193,  -0.4444],
       [  2.096 ,  15.0787,   4.8773, -12.6169,  -1.8411],
       [  1.0555,   4.8773,   3.5164,  -2.0722,  -0.4229],
       [ -1.7193, -12.6169,  -2.0722,  13.5608,   1.9199],
       [ -0.4444,  -1.8411,  -0.4229,   1.9199,   0.4355]])

In [241]: mat.dot(inv(mat))
Out[241]:
array([[ 1.,  0.,  0.,  0.,  0.],
       [ 0.,  1.,  0., -0., -0.],
       [-0., -0.,  1., -0., -0.],
       [-0., -0., -0.,  1.,  0.],
       [-0.,  0.,  0.,  0.,  1.]])

In [242]: q, r = qr(mat)

In [243]: r
Out[243]:
array([[ -8.3293,  -2.8572,   4.3212,  -1.4273, -11.5529],
       [  0.    ,  -2.7391,   2.8253,  -2.7248,   4.0374],
       [  0.    ,   0.    ,  -0.3168,   0.2303,  -2.1854],
       [  0.    ,   0.    ,   0.    ,  -0.5208,   3.5264],
       [  0.    ,   0.    ,   0.    ,   0.    ,   0.3617]])
```

表达式 `X.T.dot(X)` 计算 X 与其转置 X.T 的点积。

有关一些最常用线性代数函数的列表，请参见表 4-7。

### 表 4-7. 常用的 numpy.linalg 函数

| 函数 | 描述 |
| :--- | :--- |
| diag | 将方阵的对角线（或非对角线）元素作为一维数组返回，或将一维数组转换为对角线外为零的方阵 |
| dot | 矩阵乘法 |
| trace | 计算对角线元素之和 |
| det | 计算矩阵行列式 |
| eig | 计算方阵的特征值和特征向量 |
| inv | 计算方阵的逆矩阵 |
| pinv | 计算矩阵的 Moore-Penrose 伪逆 |
| qr | 计算 QR 分解 |
| svd | 计算奇异值分解 (SVD) |
| solve | 求解线性方程组 Ax = b 中的 x，其中 A 是方阵 |
| lstsq | 计算 Ax = b 的最小二乘解 |

## 4.6 伪随机数生成

`numpy.random` 模块补充了 Python 内置的 `random` 模块，提供了从多种概率分布中高效生成整个样本值数组的函数。例如，你可以使用 `normal` 从标准正态分布中获取一个 4 × 4 的样本数组：

```
In [244]: samples = np.random.standard_normal(size=(4, 4))

In [245]: samples
Out[245]:
array([[-1.0767, -0.1925, -0.8712,  0.4209],
       [-1.2114, -0.2589, -0.5816, -1.2604],
       [ 0.4646, -1.0702,  0.8042, -0.1567],
       [ 2.0104, -0.8871, -0.9779, -0.2672]])
```

相比之下，Python 的内置 `random` 模块一次只采样一个值。从这个基准测试中可以看出，`numpy.random` 在生成非常大的样本时，速度要快一个数量级以上：

```
In [246]: from random import normalvariate

In [247]: N = 1000000

In [248]: %timeit samples = [normalvariate(0, 1) for _ in range(N)]
450 ms +- 1.85 ms per loop (mean +- std. dev. of 7 runs, 1 loop each)

In [249]: %timeit np.random.standard_normal(N)
23.7 ms +- 47.5 us per loop (mean +- std. dev. of 7 runs, 10 loops each)
```

我们称这些为*伪*随机数，因为它们是由一个基于随机数生成器*种子*的确定性行为算法生成的。`numpy.random` 中的许多函数使用一个公共生成器，该生成器可以使用 `numpy.random.seed` 进行“重新播种”。为了避免依赖这个全局状态，你可以创建一个具有特定种子的随机数生成器，该生成器与其他生成器隔离：

```
In [250]: rng = np.random.default_rng(seed=1234)

In [251]: rng.standard_normal(10)
Out[251]:
array([-1.6038,  0.0641,  0.7409,  0.1526,  0.8637,  2.9131,
       -1.4788,  0.9455, -1.6661,  0.3437])
```

有关 `numpy.random` 中可用函数的部分列表，请参见表 4-8。在下一节中，我将给出一些利用这些函数一次性生成大量样本数组能力的例子。

### 表 4-8. numpy.random 函数部分列表

| 函数 | 描述 |
| :--- | :--- |
| seed | 为随机数生成器设定种子 |
| permutation | 返回序列的随机排列，或返回一个随机排列的范围 |
| shuffle | 就地随机排列一个序列 |
| rand | 从均匀分布中抽取样本 |
| randint | 从给定的低至高范围内抽取随机整数 |
| randn | 从均值为0、标准差为1的正态分布中抽取样本（类似MATLAB的接口） |
| binomial | 从二项分布中抽取样本 |
| normal | 从正态（高斯）分布中抽取样本 |
| beta | 从beta分布中抽取样本 |
| chisquare | 从卡方分布中抽取样本 |
| gamma | 从gamma分布中抽取样本 |
| uniform | 从均匀[0, 1)分布中抽取样本 |

## 4.7 示例：随机游走

随机游走的模拟为利用数组操作提供了一个很好的应用示例。让我们首先考虑一个从0开始、步长为1和-1且出现概率相等的简单随机游走。

以下是使用内置`random`模块实现一个包含1,000步的简单随机游走的纯Python方法：

```
In [252]: import random
    .....: position = 0
    .....: walk = [position]
    .....: steps = 1000
    .....: for i in range(steps):
    .....:     step = 1 if random.randint(0, 1) else -1
    .....:     position += step
    .....:     walk.append(position)
    .....:
```

图4-4展示了其中一个随机游走的前100个值的示例图：

```
In [254]: plt.plot(walk[:100])
```

![](img/e0aed924a7c8ad029619b83820f6e774_193_0.png)

图 4-4. 一个简单的随机游走

你可能会观察到，`walk`是随机步长的累积和，可以作为一个数组表达式来计算。因此，我使用`np.random`模块一次性抽取1,000次抛硬币的结果，将其设置为1和-1，然后计算累积和：

```
In [255]: nsteps = 1000
In [256]: draws = rng.integers(0, 2, size=nsteps)
In [257]: steps = np.where(draws > 0, 1, -1)
In [258]: walk = steps.cumsum()
```

由此，我们可以开始提取一些统计量，比如游走轨迹中的最小值和最大值：

```
In [259]: walk.min()
Out[259]: -22
In [260]: walk.max()
Out[260]: 19
```

一个更复杂的统计量是*首次穿越时间*，即随机游走达到某个特定值的步数。这里我们可能想知道随机游走需要多长时间才能从原点0向任一方向至少移动10步。`np.abs(walk) >= 10`给出了一个布尔数组，指示游走何时达到或超过10，但我们想要的是*第一个*10或-10的索引。事实证明，我们可以使用`argmax`来计算，它返回布尔数组中最大值（`True`是最大值）的第一个索引：

```
In [261]: (np.abs(walk) >= 10).argmax()
Out[261]: 19
```

请注意，这里使用`argmax`并不总是高效的，因为它总是会完整扫描数组。在这个特殊情况下，一旦观察到`True`，我们就知道它是最大值。

### 同时模拟多个随机游走

如果你的目标是模拟多个随机游走，比如5,000个，你可以对前面的代码进行微小修改来生成所有随机游走。如果传递一个2元组，`numpy.random`函数将生成一个二维的抽取数组，我们可以计算每一行的累积和，从而一次性计算出所有5,000个随机游走：

```
In [262]: nwalks = 5000

In [263]: nsteps = 1000

In [264]: draws = rng.integers(0, 2, size=(nwalks, nsteps)) # 0 或 1

In [265]: steps = np.where(draws > 0, 1, -1)

In [266]: walks = steps.cumsum(1)

In [267]: walks
Out[267]:
array([[ -1,   0,   1, ...,  58,  59,  60],
       [ -1,   0,   1, ...,   4,   5,   6],
       [ -1,   0,  -1, ...,  48,  47,  48],
       ...,
       [ -1,  -2,  -3, ..., -28, -27, -28],
       [  1,   2,   1, ...,  28,  27,  28],
       [ -1,  -2,  -3, ...,   4,   5,   6]])
```

现在，我们可以计算所有游走中获得的最大值和最小值：

```
In [268]: walks.max()
Out[268]: 127

In [269]: walks.min()
Out[269]: -114
```

在这些游走中，让我们计算达到30或-30的最小穿越时间。这有点棘手，因为并非所有5,000个游走都能达到30。我们可以使用`any`方法来检查这一点：

```
In [270]: hits30 = (np.abs(walks) >= 30).any(1)

In [271]: hits30
Out[271]: array([ True, False,  True, ...,  True,  True, False])

In [272]: hits30.sum() # 达到30或-30的数量
Out[272]: 3441
```

我们可以使用这个布尔数组来选择那些确实穿越了绝对值30水平的`walks`行，并沿轴1调用`argmax`来获取穿越时间：

```
In [273]: crossing_times = (np.abs(walks[hits30]) >= 30).argmax(1)

In [274]: crossing_times
Out[274]: array([597, 449, 675, ..., 595, 827, 567])
```

最后，我们计算平均最小穿越时间：

```
In [275]: crossing_times.mean()
Out[275]: 504.81923859343215
```

你可以尝试使用除等概率抛硬币之外的其他分布来生成步长。你只需要使用不同的随机数生成函数，比如`normal`来生成具有某个均值和标准差的正态分布步长：

```
In [276]: steps = 0.25 * rng.standard_normal((nwalks, nsteps))
```

> **注意**

请记住，这种向量化方法需要创建一个包含`nwalks * nsteps`个元素的数组，对于大规模模拟，这可能会占用大量内存。如果内存更受限，则需要采用不同的方法。

## 4.8 结论

虽然本书其余大部分内容将专注于使用pandas构建数据处理技能，但我们将继续以类似的基于数组的风格进行工作。在附录A中，我们将更深入地探讨NumPy特性，以帮助你进一步发展数组计算技能。

# 第5章. pandas入门

> ### 给早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

这将是最终书籍的第5章。请注意，GitHub仓库将在稍后激活。

如果你对我们如何改进本书内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 arufino@oreilly.com。

pandas将是本书其余大部分内容中一个主要的关注工具。它包含旨在使Python中的数据清洗和分析变得快速便捷的数据结构和数据操作工具。pandas通常与NumPy和SciPy等数值计算工具、statsmodels和scikit-learn等分析库以及matplotlib等数据可视化库结合使用。pandas采用了NumPy基于数组计算的惯用风格的大部分，特别是基于数组的函数和偏好不使用`for`循环进行数据处理。

虽然pandas从NumPy借鉴了许多编码惯用法，但最大的区别在于pandas是为处理表格或异构数据而设计的。相比之下，NumPy最适合处理同质类型的数值数组数据。

自2010年成为开源项目以来，pandas已经发展成为一个相当庞大的库，适用于广泛的现实世界用例。

开发者社区已增长到超过2500名不同的贡献者，他们在使用pandas解决日常数据问题的同时，也帮助构建了这个项目。pandas充满活力的开发者和用户社区一直是其成功的关键部分。

> **注意**

许多人不知道，自2013年以来，我并未积极参与pandas的日常开发；自那时起，它一直是一个完全由社区管理的项目。请务必向核心开发团队和所有贡献者的辛勤工作表示感谢！

在本书的其余部分，我使用以下pandas导入约定：

```
In [1]: import pandas as pd
```

因此，无论何时你在代码中看到`pd.`，它都指的是pandas。你可能也会发现将Series和DataFrame导入本地命名空间更容易，因为它们使用得非常频繁：

```
In [2]: from pandas import Series, DataFrame
```

## 5.1 pandas数据结构简介

要开始使用pandas，你需要熟悉其两个主要数据结构：*Series*和*DataFrame*。虽然它们不是解决每个问题的通用解决方案，但它们为各种数据任务提供了坚实的基础。

### Series

Series是一个一维的类数组对象，包含一系列值（类型与NumPy类型相似）和一个关联的数据数组标签，称为其*索引*。最简单的 Series 仅由一个数据数组构成：

```
In [13]: obj = pd.Series([4, 7, -5, 3])

In [14]: obj
Out[14]:
0    4
1    7
2   -5
3    3
dtype: int64
```

交互式显示的 Series 字符串表示形式，左侧显示索引，右侧显示值。由于我们没有为数据指定索引，因此会创建一个默认索引，由 0 到 N - 1 的整数组成（其中 N 是数据的长度）。你可以通过 Series 的 `array` 和 `index` 属性分别获取其数组表示和索引对象：

```
In [15]: obj.array
Out[15]:
<PandasArray>
[4, 7, -5, 3]
Length: 4, dtype: int64

In [16]: obj.index
Out[16]: RangeIndex(start=0, stop=4, step=1)
```

`.array` 属性的结果通常是一个 NumPy 数组，但也可以包含特殊的扩展数组类型，这将在第 12 章中更详细地讨论。

通常，我们希望创建一个带有索引的 Series，该索引使用标签标识每个数据点：

```
In [17]: obj2 = pd.Series([4, 7, -5, 3], index=['d', 'b', 'a',
    'c'])

In [18]: obj2
Out[18]:
d    4
b    7
a   -5
c    3
dtype: int64

In [19]: obj2.index
Out[19]: Index(['d', 'b', 'a', 'c'], dtype='object')
```

与 NumPy 数组相比，你可以在选择单个值或一组值时使用索引中的标签：

```
In [20]: obj2['a']
Out[20]: -5

In [21]: obj2['d'] = 6

In [22]: obj2[['c', 'a', 'd']]
Out[22]:
c    3
a   -5
d    6
dtype: int64
```

这里 ['c', 'a', 'd'] 被解释为索引列表，即使它包含的是字符串而不是整数。
使用 NumPy 函数或类似 NumPy 的操作，例如使用布尔数组进行过滤、标量乘法或应用数学函数，将保留索引-值的关联：

```
In [23]: obj2[obj2 > 0]
Out[23]:
d    6
b    7
c    3
dtype: int64

In [24]: obj2 * 2
Out[24]:
d    12
b    14
a   -10
c     6
dtype: int64

In [25]: import numpy as np

In [26]: np.exp(obj2)
Out[26]:
d    403.428793
b   1096.633158
a      0.006738
c     20.085537
dtype: float64
```

思考 Series 的另一种方式是将其视为一个固定长度的有序字典，因为它是索引值到数据值的映射。它可以在许多你可能使用字典的上下文中使用：

```
In [27]: 'b' in obj2
Out[27]: True

In [28]: 'e' in obj2
Out[28]: False
```

如果你的数据包含在一个 Python 字典中，你可以通过传递该字典来创建一个 Series：

```
In [29]: sdata = {'Ohio': 35000, 'Texas': 71000, 'Oregon': 16000, 'Utah': 5000}

In [30]: obj3 = pd.Series(sdata)

In [31]: obj3
Out[31]:
Ohio      35000
Texas     71000
Oregon    16000
Utah       5000
dtype: int64
```

当你只传递一个字典时，生成的 Series 中的索引将遵循字典 `keys` 方法的键顺序，这取决于键的插入顺序。你可以通过传递一个索引来覆盖此行为，该索引包含你希望它们在生成的 Series 中出现的顺序的字典键：

```
In [32]: states = ['California', 'Ohio', 'Oregon', 'Texas']

In [33]: obj4 = pd.Series(sdata, index=states)

In [34]: obj4
Out[34]:
California          NaN
Ohio            35000.0
Oregon          16000.0
Texas           71000.0
dtype: float64
```

这里，`sdata` 中找到的三个值被放置在适当的位置，但由于没有找到 'California' 的值，它显示为 NaN（非数字），在 pandas 中这被用来标记缺失或 *NA* 值。由于 'Utah' 未包含在 `states` 中，因此它被排除在结果对象之外。

我将交替使用术语“缺失”、“NA”或“null”来指代缺失数据。应使用 pandas 中的 `isna` 和 `notna` 函数来检测缺失数据：

```
In [35]: pd.isna(obj4)
Out[35]:
California     True
Ohio          False
Oregon        False
Texas         False
dtype: bool

In [36]: pd.notna(obj4)
Out[36]:
California    False
Ohio           True
Oregon         True
Texas          True
dtype: bool
```

Series 也有这些作为实例方法：

```
In [37]: obj4.isna()
Out[37]:
California     True
Ohio          False
Oregon        False
Texas         False
dtype: bool
```

我将在 **第 7 章** 中更详细地讨论处理缺失数据。

Series 对许多应用来说一个有用的功能是它在算术运算中会自动按索引标签对齐：

```
In [38]: obj3
Out[38]:
Ohio      35000
Texas     71000
Oregon    16000
Utah       5000
dtype: int64

In [39]: obj4
Out[39]:
California        NaN
Ohio        35000.0
Oregon      16000.0
Texas       71000.0
dtype: float64

In [40]: obj3 + obj4
Out[40]:
California        NaN
Ohio        70000.0
Oregon      32000.0
Texas      142000.0
Utah             NaN
dtype: float64
```

数据对齐功能将在后面更详细地介绍。如果你有数据库经验，可以将其视为类似于连接操作。

Series 对象本身及其索引都有一个 `name` 属性，它与 pandas 的其他功能领域集成：

```
In [41]: obj4.name = 'population'

In [42]: obj4.index.name = 'state'

In [43]: obj4
Out[43]:
state
California       NaN
Ohio         35000.0
Oregon       16000.0
Texas        71000.0
Name: population, dtype: float64
```

Series 的索引可以通过赋值就地更改：

```
In [44]: obj
Out[44]:
0    4
1    7
2   -5
3    3
dtype: int64

In [45]: obj.index = ['Bob', 'Steve', 'Jeff', 'Ryan']

In [46]: obj
Out[46]:
Bob      4
Steve    7
Jeff    -5
Ryan     3
dtype: int64
```

### DataFrame

DataFrame 表示一个矩形的数据表，并包含一个有序的、命名的列集合，每列可以是不同的值类型（数字、字符串、布尔值等）。DataFrame 既有行索引也有列索引；它可以被视为一个共享相同索引的 Series 字典。

> **注意**

虽然 DataFrame 在物理上是二维的，但你可以使用它来表示更高维度的数据，采用表格格式，使用层次化索引，这是第 8 章将讨论的主题，也是 pandas 中一些更高级数据处理功能的组成部分。

构建 DataFrame 有很多种方式，其中最常见的一种是从等长列表或 NumPy 数组的字典构建：

```
data = {'state': ['Ohio', 'Ohio', 'Ohio', 'Nevada', 'Nevada',
                  'Nevada'],
        'year': [2000, 2001, 2002, 2001, 2002, 2003],
        'pop': [1.5, 1.7, 3.6, 2.4, 2.9, 3.2]}
frame = pd.DataFrame(data)
```

生成的 DataFrame 将像 Series 一样自动分配索引，列则根据 `data` 中键的顺序放置（这取决于它们在 `dict` 中的插入顺序）：

```
In [48]: frame
Out[48]: 
      state  year  pop
0      Ohio  2000  1.5
1      Ohio  2001  1.7
2      Ohio  2002  3.6
3    Nevada  2001  2.4
4    Nevada  2002  2.9
5    Nevada  2003  3.2
```

> **注意**

如果你使用的是 Jupyter notebook，pandas DataFrame 对象将显示为更适合浏览器的 HTML 表格。

对于大型 DataFrame，`head` 方法仅选择前五行：

```
In [49]: frame.head()
Out[49]: 
      state  year  pop
0     Ohio  2000  1.5
1     Ohio  2001  1.7
2     Ohio  2002  3.6
3  Nevada  2001  2.4
4  Nevada  2002  2.9
```

如果你指定一个列序列，DataFrame 的列将按该顺序排列：

```
In [50]: pd.DataFrame(data, columns=['year', 'state', 'pop'])
Out[50]:
   year  state  pop
0  2000   Ohio  1.5
1  2001   Ohio  1.7
2  2002   Ohio  3.6
3  2001  Nevada  2.4
4  2002  Nevada  2.9
5  2003  Nevada  3.2
```

如果你传递一个字典中不包含的列，它将在结果中显示为缺失值：

```
In [51]: frame2 = pd.DataFrame(data, columns=['year', 'state',
   ....: 'pop', 'debt'],
   ....: index=['one', 'two', 'three',
   ....: 'four',
   ....: 'five', 'six'])

In [52]: frame2
Out[52]:
        year  state  pop  debt
one     2000   Ohio  1.5   NaN
two     2001   Ohio  1.7   NaN
three   2002   Ohio  3.6   NaN
four    2001  Nevada  2.4   NaN
five    2002  Nevada  2.9   NaN
six     2003  Nevada  3.2   NaN

In [53]: frame2.columns
Out[53]: Index(['year', 'state', 'pop', 'debt'], dtype='object')
```

DataFrame 中的列可以通过类似字典的记法或通过属性来检索为 Series：

```
In [54]: frame2['state']
Out[54]:
one        Ohio
two        Ohio
three      Ohio
four       Nevada
five       Nevada
six        Nevada
Name: state, dtype: object

In [55]: frame2.year
Out[55]:
one        2000
two        2001
three      2002
four       2001
five       2002
six        2003
Name: year, dtype: int64
```

> 注意

提供类似属性的访问（例如 `frame2.year`）和 IPython 中列名的 Tab 补全功能是为了方便使用。

`frame2[column]` 适用于任何列名，但 `frame2.column` 仅在列名是有效的 Python 变量名且不与 DataFrame 中的任何方法名冲突时才有效。

请注意，返回的 Series 与 DataFrame 具有相同的索引，并且它们的 `name` 属性已被适当设置。

也可以通过位置或名称使用特殊的 `loc` 属性来检索行（稍后会详细介绍）：

```
In [56]: frame2.loc['three']
Out[56]:
year        2002
state       Ohio
pop         3.6
debt        NaN
Name: three, dtype: object
```

列可以通过赋值进行修改。例如，空的 'debt' 列可以被赋值为一个标量值或一个值数组：

```
In [57]: frame2['debt'] = 16.5

In [58]: frame2
Out[58]:
        year   state  pop  debt
one    2000    Ohio  1.5  16.5
two    2001    Ohio  1.7  16.5
three  2002    Ohio  3.6  16.5
four   2001  Nevada  2.4  16.5
five   2002  Nevada  2.9  16.5
six    2003  Nevada  3.2  16.5

In [59]: frame2['debt'] = np.arange(6.)

In [60]: frame2
Out[60]:
        year   state  pop  debt
one    2000    Ohio  1.5   0.0
two    2001    Ohio  1.7   1.0
three  2002    Ohio  3.6   2.0
four   2001  Nevada  2.4   3.0
five   2002  Nevada  2.9   4.0
six    2003  Nevada  3.2   5.0
```

当你将列表或数组赋值给一列时，值的长度必须与 DataFrame 的长度匹配。如果你赋值一个 Series，它的标签将与 DataFrame 的索引精确对齐，并在任何不存在的索引值处插入缺失值：

```
In [61]: val = pd.Series([-1.2, -1.5, -1.7], index=['two',
            'four', 'five'])

In [62]: frame2['debt'] = val

In [63]: frame2
Out[63]:
        year   state  pop  debt
one    2000    Ohio  1.5    NaN
two    2001    Ohio  1.7   -1.2
three  2002    Ohio  3.6    NaN
four   2001  Nevada  2.4   -1.5
five   2002  Nevada  2.9   -1.7
six    2003  Nevada  3.2    NaN
```

赋值一个不存在的列将创建一个新列。`del` 关键字将像删除字典一样删除列。

作为 `del` 的一个例子，我首先添加一个布尔值的新列，其中 `state` 列等于 'Ohio'：

```
In [64]: frame2['eastern'] = frame2.state == 'Ohio'

In [65]: frame2
Out[65]:
        year  state  pop  debt  eastern
one    2000   Ohio  1.5   NaN     True
two    2001   Ohio  1.7  -1.2     True
three  2002   Ohio  3.6   NaN     True
four   2001 Nevada  2.4  -1.5    False
five   2002 Nevada  2.9  -1.7    False
six    2003 Nevada  3.2   NaN    False
```

> **注意**
不能使用 `frame2.eastern` 语法创建新列。

然后可以使用 `del` 方法删除此列：

```
In [66]: del frame2['eastern']

In [67]: frame2.columns
Out[67]: Index(['year', 'state', 'pop', 'debt'], dtype='object')
```

> **注意**

通过索引 DataFrame 返回的列是底层数据的*视图*，而不是副本。因此，对 Series 的任何就地修改都将反映在 DataFrame 中。可以使用 Series 的 `copy` 方法显式复制该列。

另一种常见的数据形式是嵌套字典的字典：

```
In [68]: pop = {'Ohio': {2000: 1.5, 2001: 1.7, 2002: 3.6},
   ....:           'Nevada': {2001: 2.4, 2002: 2.9}}
```

如果将嵌套字典传递给 DataFrame，pandas 将把外层字典的键解释为列，内层键解释为行索引：

```
In [69]: frame3 = pd.DataFrame(pop)

In [70]: frame3
Out[70]: 
        Ohio  Nevada
2000    1.5     NaN
2001    1.7     2.4
2002    3.6     2.9
```

你可以使用与 NumPy 数组类似的语法来转置 DataFrame（交换行和列）：

```
In [71]: frame3.T
Out[71]: 
        2000  2001  2002
Ohio     1.5   1.7   3.6
Nevada   NaN   2.4   2.9
```

> **警告**

请注意，如果列不都具有相同的数据类型，转置会丢弃列数据类型，因此转置然后再次转置可能会导致先前的类型信息丢失。在这种情况下，列会变成纯 Python 对象的数组。

内层字典的键被组合以形成结果中的索引。如果指定了显式索引，则情况并非如此：

```
In [72]: pd.DataFrame(pop, index=[2001, 2002, 2003])
Out[72]:
      Ohio  Nevada
2001   1.7     2.4
2002   3.6     2.9
2003   NaN     NaN
```

Series 的字典以大致相同的方式处理：

```
In [73]: pdata = {'Ohio': frame3['Ohio'][:-1],
    ....:            'Nevada': frame3['Nevada'][:2]}

In [74]: pd.DataFrame(pdata)
Out[74]:
      Ohio  Nevada
2000   1.5     NaN
2001   1.7     2.4
```

有关可以传递给 DataFrame 构造函数的许多内容，请参见表 5-1。

如果 DataFrame 的 `index` 和 `columns` 设置了 `name` 属性，这些也将被显示：

```
In [75]: frame3.index.name = 'year'; frame3.columns.name = 'state'

In [76]: frame3
Out[76]:
state  Ohio  Nevada
year                 
2000     1.5     NaN
2001     1.7     2.4
2002     3.6     2.9
```

DataFrame 的 `to_numpy` 方法将 DataFrame 中包含的数据作为二维 ndarray 返回：

```
In [77]: frame3.to_numpy()
Out[77]:
array([[1.5, nan],
       [1.7, 2.4],
       [3.6, 2.9]])
```

如果 DataFrame 的列具有不同的数据类型，返回的数组的数据类型将被选择以容纳所有列：

```
In [78]: frame2.to_numpy()
Out[78]:
array([[2000, 'Ohio', 1.5, nan],
       [2001, 'Ohio', 1.7, -1.2],
       [2002, 'Ohio', 3.6, nan],
       [2001, 'Nevada', 2.4, -1.5],
       [2002, 'Nevada', 2.9, -1.7],
       [2003, 'Nevada', 3.2, nan]], dtype=object)
```

#### 表 5-1. DataFrame 构造函数可能的数据输入

| 类型 | 说明 |
|---|---|
| 二维 ndarray | 数据矩阵，传递可选的行和列标签 |
| 数组、列表或元组的字典 | 每个序列成为 DataFrame 中的一列；所有序列必须具有相同的长度 |
| NumPy 结构化/记录数组 | 视为“数组的字典”情况 |
| Series 的字典 | 每个值成为一列；如果未传递显式索引，则每个 Series 的索引被联合以形成结果的行索引 |
| 字典的字典 | 每个内层字典成为一列；键被联合以形成行索引，如“Series 的字典”情况 |
| 字典或 Series 的列表 | 每个项成为 DataFrame 中的一行；字典键或 Series 索引的联合成为 DataFrame 的列标签 |
| 列表或元组的列表 | 视为“二维 ndarray”情况 |
| 另一个 DataFrame | 使用 DataFrame 的索引，除非传递不同的索引 |
| NumPy MaskedArray | 类似于“二维 ndarray”情况，但掩码值在 DataFrame 结果中变为缺失值 |

### 索引对象

pandas 的 Index 对象负责保存轴标签和其他元数据（如轴名称）。在构建 Series 或 DataFrame 时使用的任何数组或其他标签序列在内部都会转换为 Index：

```
In [79]: obj = pd.Series(range(3), index=['a', 'b', 'c'])

In [80]: index = obj.index

In [81]: index
Out[81]: Index(['a', 'b', 'c'], dtype='object')

In [82]: index[1:]
Out[82]: Index(['b', 'c'], dtype='object')
```

Index 对象是不可变的，因此不能由用户修改：

```
index[1] = 'd'  # TypeError
```

不可变性使得在数据结构之间共享 Index 对象更安全：

```
In [83]: labels = pd.Index(np.arange(3))

In [84]: labels
Out[84]: Int64Index([0, 1, 2], dtype='int64')

In [85]: obj2 = pd.Series([1.5, -2.5, 0], index=labels)

In [86]: obj2
Out[86]:
0    1.5
1   -2.5
2    0.0
dtype: float64

In [87]: obj2.index is labels
Out[87]: True
```

> 注意
有些用户不会经常利用索引提供的功能，但由于某些操作会产生包含索引数据的结果，因此了解它们的工作原理很重要。

除了像数组一样，Index 的行为也像一个固定大小的集合：

```
In [88]: frame3
Out[88]:
state  Ohio  Nevada
year                 
2000     1.5     NaN
2001     1.7     2.4
2002     3.6     2.9
```

与 Python 集合不同，pandas 的 Index 可以包含重复的标签：

```python
In [92]: dup_labels = pd.Index(['foo', 'foo', 'bar', 'bar'])

In [93]: dup_labels
Out[93]: Index(['foo', 'foo', 'bar', 'bar'], dtype='object')
```

使用重复标签进行选择时，会选中该标签的所有出现位置。
每个 Index 都有一系列用于集合逻辑的方法和属性，可以回答关于其包含数据的其他常见问题。其中一些有用的方法总结在表 5-2 中。

表 5-2. 部分 Index 方法和属性

| 方法 | 描述 |
|---|---|
| `append` | 与额外的 Index 对象连接，产生一个新的 Index |
| `difference` | 计算集合差集，返回一个 Index |
| `intersection` | 计算集合交集 |
| `union` | 计算集合并集 |
| `isin` | 计算一个布尔数组，指示每个值是否包含在传入的集合中 |
| `delete` | 计算一个删除了索引 i 处元素的新 Index |
| `drop` | 通过删除传入的值来计算一个新 Index |
| `insert` | 通过在索引 i 处插入元素来计算一个新 Index |
| `is_monotonic` | 如果每个元素都大于或等于前一个元素，则返回 `True` |
| `is_unique` | 如果 Index 没有重复值，则返回 `True` |
| `unique` | 计算 Index 中唯一值的数组 |

## 5.2 基本功能

本节将引导你了解与 Series 或 DataFrame 中包含的数据进行交互的基本机制。在接下来的章节中，我们将更深入地探讨使用 pandas 进行数据分析和操作的主题。本书并非旨在作为 pandas 库的详尽文档；相反，我们将专注于让你熟悉常用的功能，而将不太常见（即更晦涩）的内容留给你通过阅读在线 pandas 文档来进一步学习。

#### 重新索引

pandas 对象上的一个重要方法是 `reindex`，其含义是创建一个新对象，其中的值被重新排列以与新的索引对齐。考虑一个例子：

```python
In [94]: obj = pd.Series([4.5, 7.2, -5.3, 3.6], index=['d', 'b', 'a', 'c'])

In [95]: obj
Out[95]:
d    4.5
b    7.2
a   -5.3
c    3.6
dtype: float64
```

在该 Series 上调用 `reindex` 会根据新索引重新排列数据，如果某些索引值原本不存在，则会引入缺失值：

```python
In [96]: obj2 = obj.reindex(['a', 'b', 'c', 'd', 'e'])

In [97]: obj2
Out[97]:
a   -5.3
b    7.2
c    3.6
d    4.5
e    NaN
dtype: float64
```

对于像时间序列这样的有序数据，在重新索引时可能需要进行一些插值或值填充。`method` 选项允许我们这样做，使用诸如 `ffill` 之类的方法，它会向前填充值：

```python
In [98]: obj3 = pd.Series(['blue', 'purple', 'yellow'], index=[0, 2, 4])

In [99]: obj3
Out[99]:
0      blue
2    purple
4    yellow
dtype: object

In [100]: obj3.reindex(range(6), method='ffill')
Out[100]:
0      blue
1      blue
2    purple
3    purple
4    yellow
5    yellow
dtype: object
```

对于 DataFrame，`reindex` 可以改变（行）索引、列或两者。当只传入一个序列时，它会对结果中的行进行重新索引：

```python
In [101]: frame = pd.DataFrame(np.arange(9).reshape((3, 3)),
         index=['a', 'c', 'd'],
         columns=['Ohio', 'Texas', 'California'])

In [102]: frame
Out[102]:
   Ohio  Texas  California
a     0      1           2
c     3      4           5
d     6      7           8

In [103]: frame2 = frame.reindex(['a', 'b', 'c', 'd'])

In [104]: frame2
Out[104]:
   Ohio  Texas  California
a   0.0    1.0         2.0
b   NaN    NaN         NaN
c   3.0    4.0         5.0
d   6.0    7.0         8.0
```

可以使用 `columns` 关键字对列进行重新索引：

```python
In [105]: states = ['Texas', 'Utah', 'California']

In [106]: frame.reindex(columns=states)
Out[106]:
   Texas  Utah  California
a      1   NaN           2
c      4   NaN           5
d      7   NaN           8
```

有关 `reindex` 的更多参数，请参见表 5-3。

正如我们稍后将探讨的，你也可以使用 `loc` 运算符进行重新索引，许多用户更喜欢始终使用这种方式。这仅在所有新索引标签都已存在于 DataFrame 中时有效（而 `reindex` 会为新标签插入缺失数据）：

```python
In [107]: frame.loc[['a', 'c', 'd'], ['Texas', 'California']]
Out[107]:
   Texas  California
a      1           2
c      4           5
d      7           8
```

表 5-3. reindex 函数参数

| 参数 | 描述 |
| --- | --- |
| labels | 用作索引的新序列。可以是 Index 实例或任何其他类似序列的 Python 数据结构。Index 将按原样使用，不会进行任何复制。 |
| axis | 要重新索引的轴，可以是 'index'（行）或 'columns'。默认为 'index'。你也可以选择使用 reindex(index=new_labels) 或 reindex(columns=new_labels)。 |
| method | 插值（填充）方法；'ffill' 向前填充，而 'bfill' 向后填充。 |
| fill_value | 在通过重新索引引入缺失数据时使用的替代值。当你希望结果中不存在的标签具有空值时，请使用 fill_value='missing'（默认行为）。 |
| limit | 在向前或向后填充时，要填充的最大间隔大小（以元素数量计）。 |
| tolerance | 在向前或向后填充时，对于不精确匹配，要填充的最大间隔大小（以绝对数值距离计）。 |
| level | 在 MultiIndex 的级别上匹配简单 Index；否则选择子集。 |
| copy | 如果为 True，即使新索引与旧索引等效，也始终复制底层数据；如果为 False，当索引等效时不复制数据。 |

#### 从轴上删除条目

如果你已经拥有一个不包含这些条目的索引数组或列表，那么从轴上删除一个或多个条目很简单，因为你可以使用 `reindex` 方法或基于 `.loc` 的索引。由于这可能需要一些数据整理和集合逻辑，`drop` 方法将返回一个新对象，其中从轴上删除了指定的值或值：

```python
In [108]: obj = pd.Series(np.arange(5.), index=['a', 'b', 'c',
            'd', 'e'])

In [109]: obj
Out[109]:
a    0.0
b    1.0
c    2.0
d    3.0
e    4.0
dtype: float64

In [110]: new_obj = obj.drop('c')

In [111]: new_obj
Out[111]:
a    0.0
b    1.0
d    3.0
e    4.0
dtype: float64

In [112]: obj.drop(['d', 'c'])
Out[112]:
a    0.0
b    1.0
e    4.0
dtype: float64
```

对于 DataFrame，可以从任一轴删除索引值。为了说明这一点，我们首先创建一个示例 DataFrame：

```python
In [113]: data = pd.DataFrame(np.arange(16).reshape((4, 4)),
            index=['Ohio', 'Colorado', 'Utah',
            'New York'],
            columns=['one', 'two', 'three',
            'four'])

In [114]: data
Out[114]:
            one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15
```

使用标签序列调用 `drop` 将从行标签（轴 0）中删除值：

```python
In [115]: data.drop(['Colorado', 'Ohio'])
Out[115]:
          one  two  three  four
Utah        8    9     10    11
New York   12   13     14    15
```

你可以通过传递 `axis=1` 或 `axis='columns'` 来从列中删除值：

```python
In [116]: data.drop('two', axis=1)
Out[116]:
          one  three  four
Ohio        0      2     3
Colorado    4      6     7
Utah        8     10    11
New York   12     14    15

In [117]: data.drop(['two', 'four'], axis='columns')
Out[117]:
          one  three
Ohio        0      2
Colorado    4      6
Utah        8     10
New York   12     14
```

许多像 `drop` 这样修改 Series 或 DataFrame 大小或形状的函数，可以*就地*操作对象而不返回新对象：

```python
In [118]: obj.drop('c', inplace=True)

In [119]: obj
Out[119]:
a    0.0
b    1.0
d    3.0
e    4.0
dtype: float64
```

请谨慎使用 `inplace` 参数，因为它会销毁所有被丢弃的数据。如果能回到过去，我们可能会选择在许多函数中不提供原地操作选项。

#### 索引、选择与过滤

Series 的索引（`obj[...]`）与 NumPy 数组的索引类似，不同之处在于你可以使用 Series 的索引值，而不仅仅是整数。以下是一些示例：

```
In [120]: obj = pd.Series(np.arange(4.), index=['a', 'b', 'c', 'd'])

In [121]: obj
Out[121]:
a    0.0
b    1.0
c    2.0
d    3.0
dtype: float64

In [122]: obj['b']
Out[122]: 1.0

In [123]: obj[1]
Out[123]: 1.0

In [124]: obj[2:4]
Out[124]:
c    2.0
d    3.0
dtype: float64

In [125]: obj[['b', 'a', 'd']]
Out[125]:
b    1.0
a    0.0
d    3.0
dtype: float64

In [126]: obj[[1, 3]]
Out[126]:
b    1.0
d    3.0
dtype: float64

In [127]: obj[obj < 2]
Out[127]:
a    0.0
b    1.0
dtype: float64
```

虽然你可以通过这种方式按标签选择数据，但选择索引值的首选方式是使用特殊的 `loc` 运算符：

```
In [128]: obj.loc[['b', 'a', 'd']]
Out[128]:
b    1.0
a    0.0
d    3.0
dtype: float64
```

推荐使用 `loc` 的原因在于，使用 `[]` 索引时对整数的处理方式不同。常规的基于 `[]` 的索引，如果索引包含整数，则会将整数视为标签，因此行为会因索引的数据类型而异。例如：

```
In [129]: obj1 = pd.Series([1, 2, 3], index=[2, 0, 1])

In [130]: obj2 = pd.Series([1, 2, 3], index=['a', 'b', 'c'])

In [131]: obj1
Out[131]:
2    1
0    2
1    3
dtype: int64

In [132]: obj2
Out[132]:
a    1
b    2
c    3
dtype: int64

In [133]: obj1[[0, 1, 2]]
Out[133]:
0    2
1    3
2    1
dtype: int64

In [134]: obj2[[0, 1, 2]]
Out[134]:
a    1
b    2
c    3
dtype: int64
```

使用 `loc` 时，如果索引不包含整数，表达式 `obj.loc[[0, 1, 2]]` 将会失败：

```
In [135]: obj1.loc[[0, 1, 2]]
Out[135]:
0    2
1    3
2    1
dtype: int64
```

由于 `loc` 运算符仅使用标签进行索引，因此还有一个 `iloc` 运算符，它仅使用整数进行索引，无论索引是否包含整数，都能保持一致的工作方式：

```
In [136]: obj1.iloc[[0, 1, 2]]
Out[136]:
2    1
0    2
1    3
dtype: int64

In [137]: obj2.iloc[[0, 1, 2]]
Out[137]:
a    1
b    2
c    3
dtype: int64
```

你也可以使用标签进行切片，但其工作方式与普通的 Python 切片不同，因为端点是包含在内的：

```
In [138]: obj.loc['b':'c']
Out[138]:
b    1.0
c    2.0
dtype: float64
```

使用这些方法进行赋值会修改 Series 的相应部分：

```
In [139]: obj.loc['b':'c'] = 5

In [140]: obj
Out[140]:
a    0.0
b    5.0
c    5.0
d    3.0
dtype: float64
```

对 DataFrame 进行索引是为了检索一个或多个列，可以使用单个值或序列：

```
In [141]: data = pd.DataFrame(np.arange(16).reshape((4, 4)),
    .....:                     index=['Ohio', 'Colorado', 'Utah',
    'New York'],
    .....:                     columns=['one', 'two', 'three',
    'four'])

In [142]: data
Out[142]:
          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      6     7
Utah        8    9     10    11
New York   12   13     14    15

In [143]: data['two']
Out[143]:
Ohio         1
Colorado     5
Utah         9
New York    13
Name: two, dtype: int64

In [144]: data[['three', 'one']]
Out[144]:
          three  one
Ohio          2    0
Colorado      6    4
Utah         10    8
New York     14   12
```

这种索引方式有一些特殊情况。首先，使用布尔数组进行切片或选择数据：

```
In [145]: data[:2]
Out[145]:
          one  two  three  four
Ohio        0    1      2    3
Colorado    4    5      6    7

In [146]: data[data['three'] > 5]
Out[146]:
          one  two  three  four
Colorado    4    5      6    7
Utah        8    9     10   11
New York   12   13     14   15
```

行选择语法 `data[:2]` 是为了方便而提供的。向 `[]` 运算符传递单个元素或列表会选择列。

另一个用例是使用布尔 DataFrame 进行索引，例如由标量比较生成的布尔 DataFrame：

```
In [147]: data < 5
Out[147]:
          one    two  three   four
Ohio      True   True   True   True
Colorado  True  False  False  False
Utah     False  False  False  False
New York False  False  False  False

In [148]: data[data < 5] = 0

In [149]: data
Out[149]:
          one  two  three  four
Ohio        0    0      0    0
Colorado    0    5      6    7
Utah        8    9     10   11
New York   12   13     14   15
```

### 使用 loc 和 iloc 选择 DataFrame

与 Series 类似，DataFrame 也有特殊的运算符 `loc` 和 `iloc`，分别用于基于标签和基于整数的索引。由于 DataFrame 是二维的，你可以使用类似 NumPy 的表示法，通过轴标签（`loc`）或整数（`iloc`）选择行和列的子集。

第一个例子，让我们通过标签选择单行和多列：

```
In [150]: data.loc['Colorado', ['two', 'three']]
Out[150]:
two        5
three      6
Name: Colorado, dtype: int64
```

然后，我们将使用 `iloc` 通过整数执行一些类似的选择：

```
In [151]: data.iloc[2, [3, 0, 1]]
Out[151]:
four      11
one        8
two        9
Name: Utah, dtype: int64

In [152]: data.iloc[2]
Out[152]:
one        8
two        9
three     10
four      11
Name: Utah, dtype: int64

In [153]: data.iloc[[1, 2], [3, 0, 1]]
Out[153]:
          four  one  two
Colorado     7    0    5
Utah        11    8    9
```

这两个索引函数除了可以使用单个标签或标签列表外，还可以使用切片：

```
In [154]: data.loc[:, 'Utah', 'two']
Out[154]:
Ohio        0
Colorado    5
Utah        9
Name: two, dtype: int64

In [155]: data.iloc[:, :3][data.three > 5]
Out[155]:
          one  two  three
Colorado    0    5      6
Utah        8    9     10
New York   12   13     14
```

因此，有多种方法可以选择和重新排列 pandas 对象中包含的数据。对于 DataFrame，表 5-4 提供了许多方法的简要总结。正如你稍后将看到的，对于处理层次化索引，还有许多额外的选项。

#### 表 5-4. DataFrame 的索引选项

| 类型 | 说明 |
|---|---|
| `df[val]` | 从 DataFrame 中选择单列或列序列；特殊情况下的便利操作：布尔数组（过滤行）、切片（切片行）或布尔 DataFrame（根据某些条件设置值） |
| `df.loc[val]` | 通过标签从 DataFrame 中选择单行或行子集 |
| `df.loc[:, val]` | 通过标签选择单列或列子集 |
| `df.loc[val1, val2]` | 同时通过标签选择行和列 |
| `df.iloc[where]` | 通过整数位置从 DataFrame 中选择单行或行子集 |
| `df.iloc[:, where]` | 通过整数位置选择单列或列子集 |
| `df.iloc[where_i, where_j]` | 同时通过整数位置选择行和列 |
| `df.at[label_i, label_j]` | 通过行和列标签选择单个标量值 |
| `df.iat[i, j]` | 通过行和列位置（整数）选择单个标量值 |
| `reindex 方法` | 通过标签选择行或列 |
| `get_value, set_value 方法` | 通过行和列标签选择单个值 |

### 整数索引的陷阱

使用整数索引的 pandas 对象常常会让新用户感到困惑，因为这与内置 Python 数据结构（如列表和元组）的索引语义存在一些差异。例如，你可能不会预料到以下代码会产生错误：

```
ser = pd.Series(np.arange(3.))
ser
ser[-1]
```

在这种情况下，pandas 可能会“回退”到整数索引，但通常这样做很难不引入微妙的错误。这里我们有一个包含 0、1、2 的索引，但推断用户想要什么（基于标签的索引还是基于位置的索引）是困难的：

```
In [157]: ser
Out[157]:
0    0.0
1    1.0
2    2.0
dtype: float64
```

另一方面，对于非整数索引，则不存在歧义的可能性：

```
In [158]: ser2 = pd.Series(np.arange(3.), index=['a', 'b', 'c'])

In [159]: ser2[-1]
Out[159]: 2.0
```

如果你有一个包含整数的轴索引，数据选择将始终是面向标签的。正如我上面所说，如果你使用 `loc`（用于标签）或 `iloc`（用于整数），你将得到你想要的结果：

```
In [160]: ser[-1]
---------------------------------------------------------------------------
ValueError                                Traceback (most recent
call last)
~/miniconda/envs/book-env/lib/python3.10/site-packages/pandas/core/indexes/range.py in get_loc(self, key, method, tolerance)
    384             try:
--> 385                 return self._range.index(new_key)
    386             except ValueError as err:

ValueError: -1 is not in range

The above exception was the direct cause of the following exception:

KeyError                                  Traceback (most recent
call last)
```

### 算术运算与数据对齐

对于某些应用而言，pandas 的一个重要特性是不同索引对象之间算术运算的行为。当你将对象相加时，如果任何索引对不相同，结果中的相应索引将是索引对的并集。对于有数据库经验的用户来说，这类似于在索引标签上执行自动外连接。让我们看一个例子：

```python
In [163]: s1 = pd.Series([7.3, -2.5, 3.4, 1.5], index=['a', 'c', 'd', 'e'])

In [164]: s2 = pd.Series([-2.1, 3.6, -1.5, 4, 3.1],
      ...:                index=['a', 'c', 'e', 'f', 'g'])

In [165]: s1
Out[165]:
a    7.3
c   -2.5
d    3.4
e    1.5
dtype: float64

In [166]: s2
Out[166]:
a   -2.1
c    3.6
e   -1.5
f    4.0
g    3.1
dtype: float64
```

将它们相加得到：

```python
In [167]: s1 + s2
Out[167]:
a    5.2
c    1.1
d    NaN
e    0.0
f    NaN
g    NaN
dtype: float64
```

内部数据对齐会在不重叠的标签位置引入缺失值。缺失值随后会在进一步的算术计算中传播。

对于 DataFrame，对齐会在行和列上同时进行：

```python
In [168]: df1 = pd.DataFrame(np.arange(9.).reshape((3, 3)),
    columns=list('bcd'),
    index=['Ohio', 'Texas', 'Colorado'])

In [169]: df2 = pd.DataFrame(np.arange(12.).reshape((4, 3)),
    columns=list('bde'),
    index=['Utah', 'Ohio', 'Texas', 'Oregon'])
```

```python
In [170]: df1
Out[170]: 
            b    c    d
Ohio      0.0  1.0  2.0
Texas     3.0  4.0  5.0
Colorado  6.0  7.0  8.0
```

```python
In [171]: df2
Out[171]: 
            b    d    e
Utah      0.0  1.0  2.0
Ohio      3.0  4.0  5.0
Texas     6.0  7.0  8.0
Oregon    9.0 10.0 11.0
```

将它们相加会返回一个 DataFrame，其索引和列是每个 DataFrame 中索引和列的并集：

```python
In [172]: df1 + df2
Out[172]: 
            b   c     d   e
Colorado  NaN NaN   NaN NaN
Ohio      3.0 NaN   6.0 NaN
Oregon    NaN NaN   NaN NaN
Texas     9.0 NaN  12.0 NaN
Utah      NaN NaN   NaN NaN
```

由于 'c' 和 'e' 列在两个 DataFrame 对象中并非都存在，它们在结果中显示为全缺失值。标签不为两个对象所共有的行也是如此。

如果你将没有共同列或行标签的 DataFrame 对象相加，结果将包含所有空值：

```python
In [173]: df1 = pd.DataFrame({'A': [1, 2]})

In [174]: df2 = pd.DataFrame({'B': [3, 4]})

In [175]: df1
Out[175]:
   A
0  1
1  2

In [176]: df2
Out[176]:
   B
0  3
1  4

In [177]: df1 + df2
Out[177]:
    A   B
0 NaN NaN
1 NaN NaN
```

### 带填充值的算术方法

在不同索引对象之间的算术运算中，你可能希望在某个轴标签在一个对象中存在而在另一个对象中不存在时，用一个特殊值（如 0）进行填充。下面是一个例子，我们通过将 `np.nan` 赋值给它来将一个特定值设置为 NA（空值）：

```python
In [178]: df1 = pd.DataFrame(np.arange(12.).reshape((3, 4)),
     ...:                    columns=list('abcd'))

In [179]: df2 = pd.DataFrame(np.arange(20.).reshape((4, 5)),
     ...:                    columns=list('abcde'))

In [180]: df2.loc[1, 'b'] = np.nan
```

```python
In [181]: df1
Out[181]:
      a    b     c     d
0   0.0  1.0   2.0   3.0
1   4.0  5.0   6.0   7.0
2   8.0  9.0  10.0  11.0
```

```python
In [182]: df2
Out[182]:
      a     b     c     d     e
0   0.0   1.0   2.0   3.0   4.0
1   5.0   NaN   7.0   8.0   9.0
2  10.0  11.0  12.0  13.0  14.0
3  15.0  16.0  17.0  18.0  19.0
```

将它们相加会在不重叠的位置产生缺失值：

```python
In [183]: df1 + df2
Out[183]:
      a     b     c     d     e
0   0.0   2.0   4.0   6.0   NaN
1   9.0   NaN  13.0  15.0   NaN
2  18.0  20.0  22.0  24.0   NaN
3   NaN   NaN   NaN   NaN   NaN
```

使用 `df1` 上的 `add` 方法，我传入 `df2` 和一个 `fill_value` 参数：

```python
In [184]: df1.add(df2, fill_value=0)
Out[184]:
      a     b     c     d     e
0   0.0   2.0   4.0   6.0   4.0
1   9.0   5.0  13.0  15.0   9.0
2  18.0  20.0  22.0  24.0  14.0
3  15.0  16.0  17.0  18.0  19.0
```

有关 Series 和 DataFrame 算术方法的列表，请参见表 5-5。它们中的每一个都有一个以字母 r 开头的对应方法，其参数顺序是颠倒的。因此，以下两条语句是等价的：

```python
In [185]: 1 / df1
Out[185]:
          a         b         c         d
0       inf  1.000000  0.500000  0.333333
1  0.250000  0.200000  0.166667  0.142857
2  0.125000  0.111111  0.100000  0.090909

In [186]: df1.rdiv(1)
Out[186]:
          a         b         c         d
0       inf  1.000000  0.500000  0.333333
1  0.250000  0.200000  0.166667  0.142857
2  0.125000  0.111111  0.100000  0.090909
```

类似地，当重新索引 Series 或 DataFrame 时，你也可以指定一个不同的填充值：

```python
In [187]: df1.reindex(columns=df2.columns, fill_value=0)
Out[187]:
     a    b     c     d  e
0  0.0  1.0   2.0   3.0  0
1  4.0  5.0   6.0   7.0  0
2  8.0  9.0  10.0  11.0  0
```

#### 表 5-5. 灵活的算术方法

| 方法 | 描述 |
| :--- | :--- |
| add, radd | 加法 (+) 的方法 |
| sub, rsub | 减法 (-) 的方法 |
| div, rdiv | 除法 (/) 的方法 |
| floordiv, rfloordiv | 整除 (//) 的方法 |
| mul, rmul | 乘法 (*) 的方法 |
| pow, rpow | 幂运算 (**) 的方法 |

### DataFrame 与 Series 之间的运算

与不同维度的 NumPy 数组一样，DataFrame 和 Series 之间的算术运算也是定义的。首先，作为一个启发性的例子，考虑一个二维数组与其一行之间的差值：

```python
In [188]: arr = np.arange(12.).reshape((3, 4))

In [189]: arr
Out[189]:
array([[ 0.,  1.,  2.,  3.],
       [ 4.,  5.,  6.,  7.],
       [ 8.,  9., 10., 11.]])

In [190]: arr[0]
Out[190]: array([0., 1., 2., 3.])

In [191]: arr - arr[0]
Out[191]:
array([[0., 0., 0., 0.],
       [4., 4., 4., 4.],
       [8., 8., 8., 8.]])
```

当我们从 `arr` 中减去 `arr[0]` 时，减法会对每一行执行一次。这被称为*广播*，在**附录 A** 中会更详细地解释它与通用 NumPy 数组的关系。DataFrame 和 Series 之间的运算类似：

```python
In [192]: frame = pd.DataFrame(np.arange(12.).reshape((4, 3)),
     ...:                     columns=list('bde'),
     ...:                     index=['Utah', 'Ohio', 'Texas',
     ...:                            'Oregon'])

In [193]: series = frame.iloc[0]

In [194]: frame
Out[194]:
          b    d    e
Utah    0.0  1.0  2.0
Ohio    3.0  4.0  5.0
Texas   6.0  7.0  8.0
Oregon  9.0 10.0 11.0

In [195]: series
Out[195]:
b    0.0
d    1.0
e    2.0
Name: Utah, dtype: float64
```

默认情况下，DataFrame 和 Series 之间的算术运算会将 Series 的索引与 DataFrame 的列进行匹配，并沿行进行广播：

```python
In [196]: frame - series
Out[196]:
          b    d    e
Utah    0.0  0.0  0.0
Ohio    3.0  3.0  3.0
Texas   6.0  6.0  6.0
Oregon  9.0  9.0  9.0
```

如果某个索引值在 DataFrame 的列或 Series 的索引中都找不到，对象将被重新索引以形成并集：

```python
In [197]: series2 = pd.Series(range(3), index=['b', 'e', 'f'])

In [198]: frame + series2
Out[198]:
          b    d    e    f
Utah    0.0  NaN  3.0  NaN
Ohio    3.0  NaN  6.0  NaN
Texas   6.0  NaN  9.0  NaN
Oregon  9.0  NaN  12.0 NaN
```

如果你想改为沿列进行广播，匹配行，则必须使用其中一个算术方法。例如：

```python
In [199]: series3 = frame['d']

In [200]: frame
Out[200]:
          b     d     e
Utah    0.0   1.0   2.0
Ohio    3.0   4.0   5.0
Texas   6.0   7.0   8.0
Oregon  9.0  10.0  11.0

In [201]: series3
Out[201]:
Utah      1.0
Ohio      4.0
Texas     7.0
Oregon   10.0
Name: d, dtype: float64
```

#### 函数应用与映射

NumPy 的 ufunc（逐元素数组方法）同样适用于 pandas 对象：

```
In [203]: frame = pd.DataFrame(np.random.standard_normal((4, 3)),
         columns=list('bde'),
         index=['Utah', 'Ohio', 'Texas', 'Oregon'])

In [204]: frame
Out[204]:
               b         d         e
Utah   -0.204708  0.478943 -0.519439
Ohio   -0.555730  1.965781  1.393406
Texas   0.092908  0.281746  0.769023
Oregon  1.246435  1.007189 -1.296221

In [205]: np.abs(frame)
Out[205]:
               b         d         e
Utah    0.204708  0.478943  0.519439
Ohio    0.555730  1.965781  1.393406
Texas   0.092908  0.281746  0.769023
Oregon  1.246435  1.007189  1.296221
```

另一个常见操作是将一维数组上的函数应用到每一列或每一行。DataFrame 的 `apply` 方法正是用于此目的：

```
In [206]: f = lambda x: x.max() - x.min()

In [207]: frame.apply(f)
Out[207]:
b    1.802165
d    1.684034
e    2.689627
dtype: float64
```

这里，函数 `f`（计算 Series 最大值与最小值之差）在 `frame` 的每一列上被调用一次。结果是一个以 `frame` 的列作为其索引的 Series。
如果你向 `apply` 传递 `axis='columns'`，函数将改为在每一行上调用一次：

```
In [208]: frame.apply(f, axis='columns')
Out[208]:
Utah     0.998382
Ohio     2.521511
Texas    0.676115
Oregon   2.542656
dtype: float64
```

许多最常见的数组统计方法（如 `sum` 和 `mean`）本身就是 DataFrame 的方法，因此使用 `apply` 并非必需。
传递给 `apply` 的函数不必返回标量值；它也可以返回一个包含多个值的 Series：

```
In [209]: def f(x):
    ...:     return pd.Series([x.min(), x.max()], index=['min', 'max'])

In [210]: frame.apply(f)
Out[210]:
          b         d         e
min -0.555730  0.281746 -1.296221
max  1.246435  1.965781  1.393406
```

也可以使用逐元素的 Python 函数。假设你想从 `frame` 中的每个浮点值计算一个格式化的字符串。你可以使用 `applymap` 来实现：

```
In [211]: format = lambda x: '%.2f' % x

In [212]: frame.applymap(format)
Out[212]:
          b     d     e
Utah  -0.20  0.48 -0.52
Ohio  -0.56  1.97  1.39
Texas  0.09  0.28  0.77
Oregon 1.25  1.01 -1.30
```

之所以命名为 `applymap`，是因为 Series 有一个用于应用逐元素函数的 `map` 方法：

```
In [213]: frame['e'].map(format)
Out[213]:
Utah     -0.52
Ohio      1.39
Texas     0.77
Oregon   -1.30
Name: e, dtype: object
```

#### 排序与排名

根据某个标准对数据集进行排序是另一个重要的内置操作。要按行或列索引进行字典序排序，请使用 `sort_index` 方法，它返回一个新的、已排序的对象：

```
In [214]: obj = pd.Series(range(4), index=['d', 'a', 'b', 'c'])

In [215]: obj.sort_index()
Out[215]:
a    1
b    2
c    3
d    0
dtype: int64
```

对于 DataFrame，你可以按任一轴的索引进行排序：

```
In [216]: frame = pd.DataFrame(np.arange(8).reshape((2, 4)),
         index=['three', 'one'],
         columns=['d', 'a', 'b', 'c'])

In [217]: frame.sort_index()
Out[217]:
         d  a  b  c
one      4  5  6  7
three    0  1  2  3

In [218]: frame.sort_index(axis=1)
Out[218]:
         a  b  c  d
three    1  2  3  0
one      5  6  7  4
```

数据默认按升序排序，但也可以按降序排序：

```
In [219]: frame.sort_index(axis=1, ascending=False)
Out[219]:
         d  c  b  a
three    0  3  2  1
one      4  7  6  5
```

要按值对 Series 进行排序，请使用其 `sort_values` 方法：

```
In [220]: obj = pd.Series([4, 7, -3, 2])

In [221]: obj.sort_values()
Out[221]:
2   -3
3    2
0    4
1    7
dtype: int64
```

默认情况下，任何缺失值都会被排序到 Series 的末尾：

```
In [222]: obj = pd.Series([4, np.nan, 7, np.nan, -3, 2])

In [223]: obj.sort_values()
Out[223]:
4   -3.0
5    2.0
0    4.0
2    7.0
1    NaN
3    NaN
dtype: float64
```

对 DataFrame 排序时，你可以使用一列或多列的数据作为排序键。为此，请将一个或多个列名传递给 `sort_values` 的 `by` 选项：

```
In [224]: frame = pd.DataFrame({'b': [4, 7, -3, 2], 'a': [0, 1, 0, 1]})

In [225]: frame
Out[225]:
   b  a
0  4  0
1  7  1
2 -3  0
3  2  1

In [226]: frame.sort_values(by='b')
Out[226]:
   b  a
2 -3  0
3  2  1
0  4  0
1  7  1
```

要按多列排序，请传递一个名称列表：

```
In [227]: frame.sort_values(by=['a', 'b'])
Out[227]:
   b  a
2 -3  0
0  4  0
3  2  1
1  7  1
```

*排名*会为数组中的有效数据点分配从 1 到数据点数量的排名。Series 和 DataFrame 的 `rank` 方法是查看排名的地方；默认情况下，`rank` 通过为每个组分配平均排名来处理并列情况：

```
In [228]: obj = pd.Series([7, -5, 7, 4, 2, 0, 4])

In [229]: obj.rank()
Out[229]:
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
In [230]: obj.rank(method='first')
Out[230]:
0    6.0
1    1.0
2    7.0
3    4.0
4    3.0
5    2.0
6    5.0
dtype: float64
```

这里，条目 0 和 2 没有使用平均排名 6.5，而是被设置为 6 和 7，因为在数据中标签 0 先于标签 2 出现。
你也可以按降序进行排名：

```
# 为组内的并列值分配最大排名
In [231]: obj.rank(ascending=False, method='max')
Out[231]:
0    2.0
1    7.0
2    2.0
3    4.0
4    5.0
5    6.0
6    4.0
dtype: float64
```

有关可用的并列处理方法列表，请参见表 5-6。

DataFrame 可以按行或按列计算排名：

```
In [232]: frame = pd.DataFrame({'b': [4.3, 7, -3, 2], 'a': [0, 1,
     ...:                     0, 1],
     ...:                     'c': [-2, 5, 8, -2.5]})

In [233]: frame
Out[233]:
     b  a    c
0  4.3  0 -2.0
1  7.0  1  5.0
2 -3.0  0  8.0
3  2.0  1 -2.5

In [234]: frame.rank(axis='columns')
Out[234]:
     b    a    c
0  3.0  2.0  1.0
1  3.0  1.0  2.0
2  1.0  2.0  3.0
3  3.0  2.0  1.0
```

#### 表 5-6. rank 的并列处理方法

| 方法 | 描述 |
| :--- | :--- |
| 'average' | 默认：为相等组中的每个条目分配平均排名 |
| 'min' | 使用整个组的最小排名 |
| 'max' | 使用整个组的最大排名 |
| 'first' | 按值在数据中出现的顺序分配排名 |
| 'dense' | 类似于 method='min'，但排名在组之间总是增加 1，而不是组内相等元素的数量 |

### 具有重复标签的轴索引

到目前为止，我们看到的所有示例都具有唯一的轴标签（索引值）。虽然许多 pandas 函数（如 `reindex`）要求标签是唯一的，但这并非强制性的。让我们考虑一个具有重复索引的小 Series：

```
In [235]: obj = pd.Series(range(5), index=['a', 'a', 'b', 'b', 'c'])

In [236]: obj
Out[236]:
a    0
a    1
b    2
b    3
c    4
dtype: int64
```

索引的 `is_unique` 属性可以告诉你其标签是否唯一：

```
In [237]: obj.index.is_unique
Out[237]: False
```

数据选择是受重复标签影响的主要行为之一。索引具有多个条目的标签会返回一个 Series，而单个条目则返回标量值：

```
In [238]: obj['a']
Out[238]:
a    0
a    1
dtype: int64

In [239]: obj['c']
Out[239]: 4
```

这可能会使你的代码变得更复杂，因为索引的输出类型可能因标签是否重复而异。

同样的逻辑也适用于DataFrame的行索引：

```
In [240]: df = pd.DataFrame(np.random.standard_normal((5, 3)),
      ...:                     index=['a', 'a', 'b', 'b', 'c'])

In [241]: df
Out[241]: 
          0         1         2
a  0.274992  0.228913  1.352917
a  0.886429 -2.001637 -0.371843
b  1.669025 -0.438570 -0.539741
b  0.476985  3.248944 -1.021228
c -0.577087  0.124121  0.302614

In [242]: df.loc['b']
Out[242]: 
          0         1         2
b  1.669025 -0.438570 -0.539741
b  0.476985  3.248944 -1.021228

In [243]: df.loc['c']
Out[243]: 
0   -0.577087
1    0.124121
2    0.302614
Name: c, dtype: float64
```

## 5.3 汇总和计算描述性统计

pandas对象配备了一套常见的数学和统计方法。这些方法大多属于*归约*或*汇总统计*的范畴，即从Series或DataFrame的行或列中提取单个值（如总和或均值）的方法。与NumPy数组上的类似方法相比，它们内置了处理缺失数据的功能。考虑一个小型DataFrame：

```
In [244]: df = pd.DataFrame([[1.4, np.nan], [7.1, -4.5],
      ...:                     [np.nan, np.nan], [0.75, -1.3]],
      ...:                    index=['a', 'b', 'c', 'd'],
      ...:                    columns=['one', 'two'])

In [245]: df
Out[245]:
    one  two
a  1.40  NaN
b  7.10 -4.5
c   NaN  NaN
d  0.75 -1.3
```

调用DataFrame的`sum`方法会返回一个包含列总和的Series：

```
In [246]: df.sum()
Out[246]:
one    9.25
two   -5.80
dtype: float64
```

传入`axis='columns'`或`axis=1`则会按列求和：

```
In [247]: df.sum(axis='columns')
Out[247]:
a    1.40
b    2.60
c    0.00
d   -0.55
dtype: float64
```

当整行或整列都包含NA值时，总和为0。可以通过`skipna`选项禁用此行为：

```
In [248]: df.sum(axis='columns', skipna=False)
Out[248]:
a     NaN
b    2.60
c     NaN
d   -0.55
dtype: float64
```

某些聚合操作，如`mean`，需要至少一个非NA值才能产生数值结果，因此我们得到：

```
In [249]: df.mean(axis='columns')
Out[249]:
a    1.400
b    1.300
c      NaN
d   -0.275
dtype: float64
```

有关每种归约方法的常见选项，请参见表5-7。

### 表5-7. 归约方法的选项

| 方法 | 描述 |
| :--- | :--- |
| axis | 进行归约的轴；0表示DataFrame的行，1表示列 |
| skipna | 排除缺失值；默认为True |
| level | 如果轴是分层索引（MultiIndex），则按级别分组归约 |

一些方法，如`idxmin`和`idxmax`，返回间接统计量，例如达到最小值或最大值的索引值：

```
In [250]: df.idxmax()
Out[250]:
one    b
two    d
dtype: object
```

其他方法是*累积*操作：

```
In [251]: df.cumsum()
Out[251]:
    one  two
a  1.40  NaN
b  8.50 -4.5
c   NaN  NaN
d  9.25 -5.8
```

另一类方法既不是归约也不是累积。`describe`就是一个这样的例子，它一次性生成多个汇总统计量：

```
In [252]: df.describe()
Out[252]:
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

对于非数值数据，`describe`会产生替代的汇总统计：

```
In [253]: obj = pd.Series(['a', 'a', 'b', 'c'] * 4)

In [254]: obj.describe()
Out[254]:
count     16
unique     3
top        a
freq       8
dtype: object
```

有关汇总统计和相关方法的完整列表，请参见表5-8。

### 表5-8. 描述性和汇总统计

| 方法 | 描述 |
| :--- | :--- |
| count | 非NA值的数量 |
| describe | 计算Series或DataFrame每列的汇总统计集 |
| min, max | 计算最小值和最大值 |
| argmin, argmax | 分别计算获得最小值或最大值的索引位置（整数） |
| idxmin, idxmax | 分别计算获得最小值或最大值的索引标签 |
| quantile | 计算从0到1的样本分位数 |
| sum | 值的总和 |
| mean | 值的均值 |
| median | 值的算术中位数（50%分位数） |
| mad | 与均值的平均绝对偏差 |
| prod | 所有值的乘积 |
| var | 值的样本方差 |
| std | 值的样本标准差 |
| skew | 值的样本偏度（三阶矩） |
| kurt | 值的样本峰度（四阶矩） |
| cumsum | 值的累积和 |
| cummin, cummax | 分别是值的累积最小值或最大值 |
| cumprod | 值的累积乘积 |
| diff | 计算一阶差分（对时间序列有用） |
| pct_change | 计算百分比变化 |

### 相关性和协方差

一些汇总统计量，如相关性和协方差，是从参数对计算得出的。让我们考虑一些股票价格和成交量的DataFrame，这些数据最初来自雅虎财经，并以二进制Python pickle文件的形式提供，你可以在本书附带的数据集中找到：

```
In [255]: price = pd.read_pickle('examples/yahoo_price.pkl')

In [256]: volume = pd.read_pickle('examples/yahoo_volume.pkl')
```

我现在计算价格的百分比变化，这是一个时间序列操作，将在第11章进一步探讨：

```
In [257]: returns = price.pct_change()

In [258]: returns.tail()
Out[258]: 
          AAPL      GOOG       IBM      MSFT
Date                                          
2016-10-17 -0.000680  0.001837  0.002072 -0.003483
2016-10-18 -0.000681  0.019616 -0.026168  0.007690
2016-10-19 -0.002979  0.007846  0.003583 -0.002255
2016-10-20 -0.000512 -0.005652  0.001719 -0.004867
2016-10-21 -0.003930  0.003011 -0.012474  0.042096
```

Series的`corr`方法计算两个Series中重叠的、非NA的、按索引对齐的值的相关性。类似地，`cov`计算协方差：

```
In [259]: returns['MSFT'].corr(returns['IBM'])
Out[259]: 0.49976361144151144

In [260]: returns['MSFT'].cov(returns['IBM'])
Out[260]: 8.870655479703546e-05
```

由于`MSFT`是有效的Python属性，我们也可以使用更简洁的语法来选择这些列：

```
In [261]: returns.MSFT.corr(returns.IBM)
Out[261]: 0.49976361144151144
```

另一方面，DataFrame的`corr`和`cov`方法分别返回一个完整的相关性矩阵或协方差矩阵作为DataFrame：

```
In [262]: returns.corr()
Out[262]:
          AAPL      GOOG       IBM      MSFT
AAPL  1.000000  0.407919  0.386817  0.389695
GOOG  0.407919  1.000000  0.405099  0.465919
IBM   0.386817  0.405099  1.000000  0.499764
MSFT  0.389695  0.465919  0.499764  1.000000
```

```
In [263]: returns.cov()
Out[263]:
          AAPL      GOOG       IBM      MSFT
AAPL  0.000277  0.000107  0.000078  0.000095
GOOG  0.000107  0.000251  0.000078  0.000108
IBM   0.000078  0.000078  0.000146  0.000089
MSFT  0.000095  0.000108  0.000089  0.000215
```

使用DataFrame的`corrwith`方法，你可以计算DataFrame的列或行与另一个Series或DataFrame之间的成对相关性。传入一个Series会返回一个Series，其中包含为每列计算的相关值：

```
In [264]: returns.corrwith(returns.IBM)
Out[264]:
AAPL    0.386817
GOOG    0.405099
IBM     1.000000
MSFT    0.499764
dtype: float64
```

传入一个DataFrame会计算匹配列名的相关性。这里我计算百分比变化与成交量的相关性：

```
In [265]: returns.corrwith(volume)
Out[265]:
AAPL   -0.075565
GOOG   -0.007067
IBM    -0.204849
MSFT   -0.092950
dtype: float64
```

传入`axis='columns'`则会逐行进行计算。在所有情况下，数据点在计算相关性之前都会按标签对齐。

### 唯一值、值计数和成员资格

另一类相关方法提取关于一维Series中包含的值的信息。为了说明这些方法，考虑以下示例：

```
In [266]: obj = pd.Series(['c', 'a', 'd', 'a', 'a', 'b', 'b', 'c', 'c'])
```

第一个函数是`unique`，它给你一个Series中唯一值的数组：

```
In [267]: uniques = obj.unique()

In [268]: uniques
Out[268]: array(['c', 'a', 'd', 'b'], dtype=object)
```

唯一值不一定是按排序顺序返回的，但如果需要，可以在之后进行排序（`uniques.sort()`）。类似地，`value_counts`计算一个包含值频率的Series：

```
In [269]: obj.value_counts()
Out[269]:
c    3
a    3
b    2
d    1
dtype: int64
```

为了方便，Series按值降序排列。`value_counts`也可以作为顶级pandas方法使用，可用于任何数组或序列：

```
In [270]: pd.value_counts(obj.to_numpy(), sort=False)
Out[270]:
c    3
a    3
d    1
b    2
dtype: int64
```

`isin` 执行向量化集合成员检查，可用于将数据集筛选为 Series 中的值子集或 DataFrame 中的列：

```
In [271]: obj
Out[271]:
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

In [272]: mask = obj.isin(['b', 'c'])

In [273]: mask
Out[273]:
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

In [274]: obj[mask]
Out[274]:
0    c
5    b
6    b
7    c
8    c
dtype: object
```

与 `isin` 相关的是 `Index.get_indexer` 方法，它可以从一个可能包含非唯一值的数组，生成一个指向另一个唯一值数组的索引数组：

```
In [275]: to_match = pd.Series(['c', 'a', 'b', 'b', 'c', 'a'])

In [276]: unique_vals = pd.Series(['c', 'b', 'a'])

In [277]: indices = pd.Index(unique_vals).get_indexer(to_match)

In [278]: indices
Out[278]: array([0, 2, 1, 1, 0, 2])
```

有关这些方法的参考，请参见表 5-9。

#### 表 5-9. 唯一值、值计数和集合成员方法

| 方法 | 描述 |
|---|---|
| isin | 计算布尔数组，指示 Series 中的每个值是否包含在传入的值序列中 |
| get_indexer | 计算数组中每个值在另一个唯一值数组中的整数索引；有助于数据对齐和连接类型操作 |
| unique | 计算 Series 中唯一值的数组，按观察到的顺序返回 |
| value_counts | 返回一个 Series，其索引为唯一值，值为频率，按计数降序排列 |

在某些情况下，你可能想计算 DataFrame 中多个相关列的直方图。以下是一个示例：

```
In [279]: data = pd.DataFrame({'Qu1': [1, 3, 4, 3, 4],
       ...:                    'Qu2': [2, 3, 1, 2, 3],
       ...:                    'Qu3': [1, 5, 2, 4, 4]})

In [280]: data
Out[280]: 
   Qu1  Qu2  Qu3
0    1    2    1
1    3    3    5
2    4    1    2
3    3    2    4
4    4    3    4
```

将 `pandas.value_counts` 传递给此 DataFrame 的 `apply` 函数，得到：

```
In [281]: result = data.apply(pd.value_counts).fillna(0)

In [282]: result
Out[282]:
      Qu1  Qu2  Qu3
1     1.0  1.0  1.0
2     0.0  2.0  1.0
3     2.0  2.0  0.0
4     2.0  0.0  2.0
5     0.0  0.0  1.0
```

这里，结果中的行标签是所有列中出现的唯一值。值是这些值在各列中的相应计数。

还有一个 `DataFrame.value_counts` 方法，但它通过将 DataFrame 的每一行视为一个元组来计算计数，以确定每个唯一行的出现次数：

```
In [283]: data = pd.DataFrame({'a': [1, 1, 1, 2, 2], 'b': [0, 0,
            1, 0, 0]})

In [284]: data
Out[284]:
   a  b
0  1  0
1  1  0
2  1  1
3  2  0
4  2  0

In [285]: data.value_counts()
Out[285]:
a  b
1  0    2
2  0    2
1  1    1
dtype: int64
```

在这种情况下，结果有一个表示唯一行的索引，这是一个层次化索引，我们将在第 8 章更详细地探讨这个主题。

## 5.4 结论

在下一章中，我们将讨论使用 pandas 读取（或*加载*）和写入数据集的工具。之后，我们将更深入地探讨使用 pandas 进行数据清洗、整理、分析和可视化的工具。

# 第 6 章. 数据加载、存储和文件格式

> **致早期发布读者的说明**

通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 6 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 arufino@oreilly.com。

访问数据是使用本书中大多数工具的必要第一步。我将专注于使用 pandas 进行数据输入和输出，尽管其他库中有许多工具可以帮助读取和写入各种格式的数据。

输入和输出通常分为几个主要类别：读取文本文件和其他更高效的磁盘格式、从数据库加载数据，以及与网络源（如 Web API）交互。

## 6.1 读取和写入文本格式数据

pandas 提供了许多函数，用于将表格数据读取为 DataFrame 对象。表 6-1 总结了其中一些；`read_csv` 是本书中最常用的函数之一。

### 表 6-1. pandas 中的解析函数

| 函数 | 描述 |
| :--- | :--- |
| `read_csv` | 从文件、URL 或类文件对象加载分隔数据；默认使用逗号作为分隔符 |
| `read_fwf` | 读取固定宽度列格式的数据（即无分隔符） |
| `read_clipboard` | `read_csv` 的一个版本，从剪贴板读取数据；对于从网页转换表格很有用 |
| `read_excel` | 从 Excel XLS 或 XLSX 文件读取表格数据 |
| `read_hdf` | 读取由 pandas 写入的 HDF5 文件 |
| `read_html` | 读取给定 HTML 文档中找到的所有表格 |
| `read_json` | 从 JSON（JavaScript 对象表示法）字符串表示中读取数据 |
| `read_feather` | 读取 Feather 二进制文件格式 |
| `read_orc` | 读取 Apache ORC 二进制文件格式 |
| `read_parquet` | 读取 Apache Parquet 二进制文件格式 |
| `read_pickle` | 读取以 Python pickle 格式存储的任意对象 |
| `read_sas` | 读取以 SAS 系统自定义存储格式之一存储的 SAS 数据集 |
| `read_spss` | 读取由 SPSS 创建的数据文件。 |
| `read_sql` | 将 SQL 查询的结果（使用 SQLAlchemy）读取为 pandas DataFrame |
| `read_sql_table` | 将整个 SQL 表（使用 SQLAlchemy）读取为 pandas DataFrame（等同于使用 `read_sql` 查询该表中的所有内容）。 |
| `read_stata` | 从 Stata 文件格式读取数据集 |
| `read_xml` | 从 XML 文件读取数据表 |

我将概述这些函数的机制，它们旨在将文本数据转换为 DataFrame。这些函数的可选参数可能分为几类：

# 索引

可以将一列或多列视为返回的 DataFrame，以及是否从文件、你提供的参数或根本不获取列名。

#### 类型推断和数据转换

这包括用户定义的值转换和自定义的缺失值标记列表。

#### 日期和时间解析

包括组合能力，包括将分布在多列中的日期和时间信息组合到结果中的单个列中。

#### 迭代

支持迭代处理非常大的文件块。

#### 不干净的数据问题

跳过行或页脚、注释，或其他小问题，如带有千位分隔符的数字数据。

由于现实世界中的数据可能非常混乱，一些数据加载函数（尤其是 `read_csv`）随着时间的推移积累了大量的可选参数。面对如此多的不同参数（`read_csv` 大约有 50 个）感到不知所措是很正常的。在线 pandas 文档有许多关于每个参数如何工作的示例，因此如果你在读取特定文件时遇到困难，可能会有足够相似的示例来帮助你找到正确的参数。

其中一些函数，如 `pandas.read_csv`，执行*类型推断*，因为列数据类型不是数据格式的一部分。这意味着你不必指定哪些列是数字、整数、布尔值或字符串。其他数据格式，如 HDF5、ORC 和 Parquet，将数据类型信息嵌入在格式中。

处理日期和其他自定义类型可能需要额外的工作。让我们从一个小型逗号分隔（CSV）文本文件开始：

```
In [10]: !cat examples/ex1.csv
a,b,c,d,message
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
```

> **注意**
这里我使用了 Unix `cat` shell 命令将文件的原始内容打印到屏幕上。如果你在 Windows 上，可以使用 `type` 代替 `cat` 来达到相同的效果。

由于这是逗号分隔的，我们可以使用 `read_csv` 将其读取为 DataFrame：

```
In [11]: df = pd.read_csv('examples/ex1.csv')

In [12]: df
Out[12]:
   a  b   c  d message
0  1  2   3  4   hello
1  5  6   7  8   world
2  9  10  11 12     foo
```

文件并不总是有标题行。考虑这个文件：

```
In [13]: !cat examples/ex2.csv
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
```

要读取此文件，你有几个选择。你可以允许 pandas 分配默认列名，或者你可以自己指定名称：

```
In [14]: pd.read_csv('examples/ex2.csv', header=None)
Out[14]:
   0  1   2   3      4
0  1  2   3   4  hello
1  5  6   7   8  world
2  9  10  11  12    foo
```

### 表 6-2. `read_csv` 函数的部分参数

| 参数 | 描述 |
| :--- | :--- |
| `path` | 字符串，表示文件系统位置、URL 或类文件对象 |
| `sep` 或 `delimiter` | 用于分隔每行中字段的字符序列或正则表达式 |
| `header` | 用作列名的行号；默认为 0（第一行），但如果无标题行则应为 `None` |
| `index_col` | 用作结果中行索引的列号或列名；可以是单个名称/数字，也可以是用于层次化索引的列表 |
| `names` | 结果的列名列表。 |
| `skiprows` | 文件开头要忽略的行数，或要跳过的行号列表（从 0 开始）。 |
| `na_values` | 要替换为 NA 的值序列。 |
| `comment` | 用于从行尾分割注释的字符。 |
| `parse_dates` | 尝试将数据解析为 `datetime`；默认为 `False`。如果为 `True`，将尝试解析所有列。否则可以指定要解析的列号或列名列表。如果列表元素是元组或列表，则会将多列组合在一起解析为日期（例如，如果日期/时间分布在两列中）。 |
| `keep_date_col` | 如果合并列以解析日期，则保留合并的列；默认为 `False`。 |
| `converters` | 字典，包含列号或列名到函数的映射（例如，`{'foo': f}` 会将函数 `f` 应用于 'foo' 列的所有值）。 |
| `dayfirst` | 解析可能不明确的日期时，将其视为国际格式（例如，7/6/2012 -> 2012年6月7日）；默认为 `False`。 |
| `date_parser` | 用于解析日期的函数。 |
| `nrows` | 从文件开头读取的行数。 |
| `iterator` | 返回一个 `TextFileReader` 对象，用于分段读取文件。此对象也可与 `with` 语句一起使用。 |
| `chunksize` | 用于迭代的文件块大小。 |
| `skip_footer` | 文件末尾要忽略的行数。 |
| `verbose` | 打印各种解析器输出信息，例如放置在非数字列中的缺失值数量。 |
| `encoding` | Unicode 文本编码（例如，UTF-8 编码文本使用 'utf-8'）。 |
| `squeeze` | 如果解析的数据只包含一列，则返回一个 Series。 |
| `thousands` | 千位分隔符（例如，',' 或 '.'）。 |

### 分块读取文本文件

在处理非常大的文件或确定正确处理大文件的参数集时，您可能只想读取文件的一小部分或遍历文件的较小块。

在查看大文件之前，我们让 pandas 的显示设置更紧凑：

```
In [34]: pd.options.display.max_rows = 10
```

现在我们有：

```
In [35]: result = pd.read_csv('examples/ex6.csv')

In [36]: result
Out[36]: 
        one       two     three      four  key
0  0.467976 -0.038649 -0.295344 -1.824726    L
1 -0.358893  1.404453  0.704965 -0.200638    B
2 -0.501840  0.659254 -0.421691 -0.057688    G
3  0.204886  1.074134  1.388361 -0.982404    R
4  0.354628 -0.133116  0.283763 -0.837063    Q
...              ...         ...         ...  ...
9995  2.311896 -0.417070 -1.409599 -0.515821    L
9996 -0.479893 -0.650419  0.745152 -0.646038    E
9997  0.523331  0.787112  0.486066  1.093156    K
9998 -0.362559  0.598894 -1.843201  0.887292    G
9999 -0.096376 -1.012999 -0.657431 -0.573315    0
[10000 rows x 5 columns]
```

假设您希望 `message` 列成为返回 DataFrame 的索引。您可以使用 `index_col` 参数指定索引为第 4 列或名为 'message' 的列：

```
In [16]: names = ['a', 'b', 'c', 'd', 'message']

In [17]: pd.read_csv('examples/ex2.csv', names=names,
        index_col='message')
Out[17]:
          a  b   c  d
message
hello     1  2   3  4
world     5  6   7  8
foo       9  10  11 12
```

如果您想从多列形成层次化索引（稍后将更详细地讨论），请传递列号或列名的列表：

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

In [19]: parsed = pd.read_csv('examples/csv_mindex.csv',
        ....:                    index_col=['key1', 'key2'])
```

```
In [20]: parsed
Out[20]:
          value1  value2
key1 key2
one  a         1       2
     b         3       4
     c         5       6
     d         7       8
two  a         9      10
     b        11      12
     c        13      14
     d        15      16
```

在某些情况下，表格可能没有固定的分隔符，而是使用空格或其他模式来分隔字段。考虑一个如下所示的文本文件：

```
In [21]: list(open('examples/ex3.txt'))
Out[21]:
['            A         B         C\n',
 'aaa -0.264438 -1.026059 -0.619500\n',
 'bbb  0.927272  0.302904 -0.032399\n',
 'ccc -0.264273 -0.386314 -0.217601\n',
 'ddd -0.871858 -0.348382  1.100491\n']
```

虽然您可以手动进行一些处理，但这里的字段由可变数量的空格分隔。在这些情况下，您可以将正则表达式作为 `read_csv` 的分隔符传递。这可以由正则表达式 `\s+` 表示，因此我们有：

```
In [22]: result = pd.read_csv('examples/ex3.txt', sep='\s+')

In [23]: result
Out[23]:
            A         B         C
aaa -0.264438 -1.026059 -0.619500
bbb  0.927272  0.302904 -0.032399
ccc -0.264273 -0.386314 -0.217601
ddd -0.871858 -0.348382  1.100491
```

因为列名比数据行数少一个，`read_csv` 在这种特殊情况下推断第一列应为 DataFrame 的索引。

解析器函数有许多额外的参数来帮助您处理出现的各种异常文件格式（部分列表见表 6-2）。例如，您可以使用 `skiprows` 跳过文件的第一、第三和第四行：

```
In [24]: !cat examples/ex4.csv
# hey!
a,b,c,d,message
# just wanted to make things more difficult for you
# who reads CSV files with computers, anyway?
1,2,3,4,hello
5,6,7,8,world
9,10,11,12,foo
In [25]: pd.read_csv('examples/ex4.csv', skiprows=[0, 2, 3])
Out[25]:
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo
```

处理缺失值是文件解析过程中一个重要且通常很微妙的部分。缺失数据通常要么不存在（空字符串），要么由某个 *哨兵*（占位符）值标记。默认情况下，pandas 使用一组常见的哨兵值，如 NA 和 NULL：

```
In [26]: !cat examples/ex5.csv
something,a,b,c,d,message
one,1,2,3,4,NA
two,5,6,,8,world
three,9,10,11,12,foo
In [27]: result = pd.read_csv('examples/ex5.csv')

In [28]: result
Out[28]:
  something  a   b     c  d message
0       one  1   2   3.0  4     NaN
1       two  5   6   NaN  8   world
2     three  9  10  11.0  12     foo

In [29]: pd.isna(result)
Out[29]:
    something       a       b       c       d  message
0       False   False   False   False   False     True
1       False   False   False    True   False    False
2       False   False   False   False   False    False
```

`na_values` 选项可以接受一个字符串列表或集合来指定缺失值：

```
In [30]: result = pd.read_csv('examples/ex5.csv', na_values=['NULL'])

In [31]: result
Out[31]:
  something  a   b     c   d  message
0       one  1   2   3.0   4       NaN
1       two  5   6   NaN   8     world
2     three  9  10  11.0  12       foo
```

可以使用字典为每列指定不同的 NA 哨兵值：

```
In [32]: sentinels = {'message': ['foo', 'NA'], 'something': ['two']}

In [33]: pd.read_csv('examples/ex5.csv', na_values=sentinels)
Out[33]:
  something  a   b     c   d  message
0       one  1   2   3.0   4       NaN
1       NaN  5   6   NaN   8     world
2     three  9  10  11.0  12       NaN
```

如果你只想读取少量行（避免读取整个文件），可以通过`nrows`参数指定：

```
In [37]: pd.read_csv('examples/ex6.csv', nrows=5)
Out[37]:
    one       two     three      four key
0  0.467976 -0.038649 -0.295344 -1.824726   L
1 -0.358893  1.404453  0.704965 -0.200638   B
2 -0.501840  0.659254 -0.421691 -0.057688   G
3  0.204886  1.074134  1.388361 -0.982404   R
4  0.354628 -0.133116  0.283763 -0.837063   Q
```

要分块读取文件，可以指定`chunksize`参数为行数：

```
In [38]: chunker = pd.read_csv('examples/ex6.csv',
        chunksize=1000)

In [39]: type(chunker)
Out[39]: pandas.io.parsers.readers.TextFileReader
```

`read_csv`返回的`TextFileReader`对象允许你根据`chunksize`迭代文件的各个部分。例如，我们可以迭代`ex6.csv`，并聚合'key'列的值计数，如下所示：

```
chunker = pd.read_csv('examples/ex6.csv', chunksize=1000)

tot = pd.Series([])
for piece in chunker:
    tot = tot.add(piece['key'].value_counts(), fill_value=0)

tot = tot.sort_values(ascending=False)
```

然后我们得到：

```
In [41]: tot[:10]
Out[41]:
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

`TextFileReader`还提供了一个`get_chunk`方法，使你能够读取任意大小的数据块。

### 将数据写入文本格式

数据也可以导出为分隔符格式。让我们考虑之前读取的一个CSV文件：

```
In [42]: data = pd.read_csv('examples/ex5.csv')

In [43]: data
Out[43]:
  something  a  b     c   d message
0       one  1  2   3.0   4     NaN
1       two  5  6   NaN   8   world
2     three  9  10  11.0  12     foo
```

使用DataFrame的`to_csv`方法，我们可以将数据写入逗号分隔的文件：

```
In [44]: data.to_csv('examples/out.csv')

In [45]: !cat examples/out.csv
,something,a,b,c,d,message
0,one,1,2,3.0,4,
1,two,5,6,,8,world
2,three,9,10,11.0,12,foo
```

当然，也可以使用其他分隔符（写入`sys.stdout`，这样文本结果会打印到控制台而不是文件）：

```
In [46]: import sys

In [47]: data.to_csv(sys.stdout, sep='|')
|something|a|b|c|d|message
0|one|1|2|3.0|4|
1|two|5|6||8|world
2|three|9|10|11.0|12|foo
```

缺失值在输出中显示为空字符串。你可能希望用其他标记值来表示它们：

```
In [48]: data.to_csv(sys.stdout, na_rep='NULL')
,something,a,b,c,d,message
0,one,1,2,3.0,4,NULL
1,two,5,6,NULL,8,world
2,three,9,10,11.0,12,foo
```

如果没有指定其他选项，行和列标签都会被写入。这两者都可以禁用：

```
In [49]: data.to_csv(sys.stdout, index=False, header=False)
one,1,2,3.0,4,
two,5,6,,8,world
three,9,10,11.0,12,foo
```

你也可以只写入列的子集，并按你选择的顺序：

```
In [50]: data.to_csv(sys.stdout, index=False, columns=['a', 'b', 'c'])
a,b,c
1,2,3.0
5,6,
9,10,11.0
```

Series也有一个`to_csv`方法：

```
In [51]: index = np.arange(10, 17)

In [52]: series = pd.Series(np.arange(7), index=index)

In [53]: series.to_csv('examples/series.csv')

In [54]: !cat examples/series.csv
,0
10,0
11,1
12,2
13,3
14,4
15,5
16,6
```

#### 处理分隔符格式

可以使用`pandas.read_csv`等函数从磁盘加载大多数形式的表格数据。然而，在某些情况下，可能需要一些手动处理。收到一个包含一行或多行格式错误的文件，导致`read_csv`出错的情况并不少见。为了说明基本工具，考虑一个小的CSV文件：

```
In [55]: !cat examples/ex7.csv
"a","b","c"
"1","2","3"
"1","2","3"
```

对于任何使用单字符分隔符的文件，你可以使用Python内置的`csv`模块。要使用它，将任何打开的文件或类文件对象传递给`csv.reader`：

```
import csv
f = open('examples/ex7.csv')

reader = csv.reader(f)
```

像文件一样迭代reader会生成值列表，并移除任何引号字符：

```
In [57]: for line in reader:
    ....:     print(line)
['a', 'b', 'c']
['1', '2', '3']
['1', '2', '3']
```

接下来，你需要进行必要的数据整理，将数据转换成你需要的形式。让我们一步一步来。首先，我们将文件读入行列表：

```
In [58]: with open('examples/ex7.csv') as f:
    ....:     lines = list(csv.reader(f))
```

然后，我们将行拆分为标题行和数据行：

```
In [59]: header, values = lines[0], lines[1:]
```

然后我们可以使用字典推导式和表达式`zip(*values)`（注意这在处理大文件时会占用大量内存）创建数据列的字典，该表达式将行转置为列：

```
In [60]: data_dict = {h: v for h, v in zip(header, zip(*values))}

In [61]: data_dict
Out[61]: {'a': ('1', '1'), 'b': ('2', '2'), 'c': ('3', '3')}
```

CSV文件有许多不同的变体。要定义具有不同分隔符、字符串引号约定或行终止符的新格式，我们定义一个`csv.Dialect`的简单子类：

```
class my_dialect(csv.Dialect):
    lineterminator = '\n'
    delimiter = ';'
    quotechar = '"'
    quoting = csv.QUOTE_MINIMAL

reader = csv.reader(f, dialect=my_dialect)
```

我们也可以将单个CSV方言参数作为关键字传递给`csv.reader`，而无需定义子类：

```
reader = csv.reader(f, delimiter='|')
```

可能的选项（`csv.Dialect`的属性）及其作用可以在表6-3中找到。

#### 表6-3. CSV方言选项

| 参数 | 描述 |
| :--- | :--- |
| `delimiter` | 用于分隔字段的单字符字符串；默认为`','`。 |
| `lineterminator` | 用于写入的行终止符；默认为`'\r\n'`。读取器会忽略此设置并识别跨平台的行终止符。 |
| `quotechar` | 用于包含特殊字符（如分隔符）的字段的引号字符；默认为`'"'`。 |
| `quoting` | 引号约定。选项包括`csv.QUOTE_ALL`（引用所有字段）、`csv.QUOTE_MINIMAL`（仅引用包含特殊字符（如分隔符）的字段）、`csv.QUOTE_NONNUMERIC`和`csv.QUOTE_NONE`（不引用）。完整详情请参阅Python文档。默认为`QUOTE_MINIMAL`。 |
| `skipinitialspace` | 忽略每个分隔符后的空白；默认为`False`。 |
| `doublequote` | 如何处理字段内的引号字符；如果为`True`，则重复该字符（完整详情和行为请参阅在线文档）。 |
| `escapechar` | 如果`quoting`设置为`csv.QUOTE_NONE`，则用于转义分隔符的字符串；默认禁用。 |

> **注意**

对于具有更复杂或固定多字符分隔符的文件，你将无法使用`csv`模块。在这些情况下，你必须使用字符串的`split`方法或正则表达式方法`re.split`进行行分割和其他清理工作。值得庆幸的是，如果你传递必要的选项，`pandas.read_csv`几乎可以完成你需要的任何操作，因此你很少需要手动解析文件。

要*手动*写入分隔符文件，可以使用`csv.writer`。它接受一个可写的打开文件对象，以及与`csv.reader`相同的方言和格式选项：

```
with open('mydata.csv', 'w') as f:
    writer = csv.writer(f, dialect=my_dialect)
    writer.writerow(('one', 'two', 'three'))
    writer.writerow(('1', '2', '3'))
    writer.writerow(('4', '5', '6'))
    writer.writerow(('7', '8', '9'))
```

### JSON数据

JSON（JavaScript Object Notation的缩写）已成为通过HTTP请求在Web浏览器和其他应用程序之间发送数据的标准格式之一。它比像CSV这样的表格文本形式是一种更自由的数据格式。这里有一个例子：

```
obj = """
{"name": "Wes",
 "cities_lived": ["Akron", "Nashville", "New York", "San Francisco"],
 "pet": null,
 "siblings": [{"name": "Scott", "age": 34, "hobbies": ["guitars", "soccer"]},
              {"name": "Katie", "age": 42, "hobbies": ["diving", "art"]}]
}
"""
```

JSON几乎就是有效的Python代码，除了其空值`null`和其他一些细微差别（例如不允许列表末尾有尾随逗号）。基本类型是对象（字典）、数组（列表）、字符串、数字、布尔值和null。对象中的所有键都必须是字符串。有几个Python库用于读写JSON数据。我将在这里使用`json`，因为它内置于Python标准库中。要将JSON字符串转换为Python形式，请使用`json.loads`：

```
In [63]: import json

In [64]: result = json.loads(obj)
```

In [65]: result
Out[65]:
{'name': 'Wes',
 'cities_lived': ['Akron', 'Nashville', 'New York', 'San Francisco'],
 'pet': None,
 'siblings': [{'name': 'Scott',
   'age': 34,
   'hobbies': ['guitars', 'soccer']},
  {'name': 'Katie', 'age': 42, 'hobbies': ['diving', 'art']}]}

另一方面，`json.dumps` 将 Python 对象转换回 JSON：

In [66]: asjson = json.dumps(result)

如何将 JSON 对象或对象列表转换为 DataFrame 或其他用于分析的数据结构，这取决于你。方便的是，你可以将字典列表（之前是 JSON 对象）传递给 DataFrame 构造函数，并选择数据字段的子集：

In [67]: siblings = pd.DataFrame(result['siblings'], columns=['name', 'age'])

In [68]: siblings
Out[68]:
      name  age
0    Scott   34
1    Katie   42

`pandas.read_json` 可以自动将特定排列的 JSON 数据集转换为 Series 或 DataFrame。例如：

In [69]: !cat examples/example.json
[{"a": 1, "b": 2, "c": 3},
 {"a": 4, "b": 5, "c": 6},
 {"a": 7, "b": 8, "c": 9}]

`pandas.read_json` 的默认选项假定 JSON 数组中的每个对象是表中的一行：

In [70]: data = pd.read_json('examples/example.json')

In [71]: data
Out[71]:
   a  b  c
0  1  2  3
1  4  5  6
2  7  8  9

关于读取和操作 JSON 数据（包括嵌套记录）的扩展示例，请参见第 14 章的 USDA 食品数据库示例。

如果你需要将数据从 pandas 导出到 JSON，一种方法是使用 Series 和 DataFrame 上的 `to_json` 方法：

In [72]: print(data.to_json())
{"a":{"0":1,"1":4,"2":7},"b":{"0":2,"1":5,"2":8},"c":{"0":3,"1":6,"2":9}}

In [73]: print(data.to_json(orient='records'))
[{"a":1,"b":2,"c":3},{"a":4,"b":5,"c":6},{"a":7,"b":8,"c":9}]

### XML 和 HTML：网页抓取

Python 有许多用于读写普遍存在的 HTML 和 XML 格式数据的库。例如 lxml、Beautiful Soup 和 html5lib。虽然 lxml 通常快得多，但其他库能更好地处理格式错误的 HTML 或 XML 文件。

pandas 有一个内置函数 `read_html`，它使用像 lxml 和 Beautiful Soup 这样的库，自动从 HTML 文件中解析表格并转换为 DataFrame 对象。为了展示其工作原理，我从美国 FDIC 政府机构下载了一个 HTML 文件（在 pandas 文档中使用），显示银行倒闭情况。¹ 首先，你必须安装 `read_html` 使用的一些额外库：

```
conda install lxml
pip install beautifulsoup4 html5lib
```

如果你不使用 conda，`pip install lxml` 也应该可以。
`pandas.read_html` 函数有许多选项，但默认情况下它搜索并尝试解析 `<table>` 标签内包含的所有表格数据。结果是一个 DataFrame 对象的列表：

In [74]: tables = pd.read_html('examples/fdic_failed_bank_list.html')

In [75]: len(tables)
Out[75]: 1

In [76]: failures = tables[0]

In [77]: failures.head()
Out[77]:
              Bank Name          City ST  CERT  \n0          Allied Bank       Mulberry  AR    91   
1  The Woodbury Banking Company  Woodbury  GA 11297   
2    First CornerStone Bank  King of Prussia  PA 35312   
3        Trust Company Bank       Memphis  TN  9956   
4  North Milwaukee State Bank     Milwaukee  WI 20364   

  Acquiring Institution Closing Date Updated Date  
0         Today's Bank  September 23, 2016  November 17, 2016  
1           United Bank    August 19, 2016  November 17, 2016  
2  First-Citizens Bank & Trust Company       May 6, 2016  September 6, 2016  
3  The Bank of Fayette County      April 29, 2016  September 6, 2016  
4  First-Citizens Bank & Trust Company     March 11, 2016     June 16, 2016

因为 `failures` 有很多列，pandas 插入了一个换行符 `\`。
正如你将在后面的章节中学到的，从这里我们可以继续进行一些数据清理和分析，比如计算每年的银行倒闭数量：

In [78]: close_timestamps = pd.to_datetime(failures['Closing Date'])

In [79]: close_timestamps.dt.year.value_counts()
Out[79]:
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

### 使用 lxml.objectify 解析 XML

XML 是另一种常见的结构化数据格式，支持带有元数据的层次化、嵌套数据。你正在阅读的这本书实际上就是从一系列大型 XML 文档创建的。

早些时候，我展示了 `pandas.read_html` 函数，它在底层使用 lxml 或 Beautiful Soup 来解析 HTML 中的数据。XML 和 HTML 在结构上相似，但 XML 更通用。这里，我将展示一个如何使用 lxml 从更通用的 XML 格式解析数据的例子。

多年来，纽约大都会运输署（MTA）以 XML 格式发布了许多关于其巴士和火车服务的数据系列。这里我们将查看性能数据，这些数据包含在一组 XML 文件中。每条火车或巴士服务都有一个不同的文件（例如 Metro-North Railroad 的 *Performance_MNR.xml*），其中包含作为一系列 XML 记录的月度数据，如下所示：

```
<INDICATOR>
  <INDICATOR_SEQ>373889</INDICATOR_SEQ>
  <PARENT_SEQ></PARENT_SEQ>
  <AGENCY_NAME>Metro-North Railroad</AGENCY_NAME>
  <INDICATOR_NAME>Escalator Availability</INDICATOR_NAME>
  <DESCRIPTION>Percent of the time that escalators are operational systemwide. The availability rate is based on physical observations performed the morning of regular business days only. This is a new indicator the agency began reporting in 2009.</DESCRIPTION>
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

使用 `lxml.objectify`，我们解析文件，并通过 `getroot` 获取 XML 文件根节点的引用：

```
from lxml import objectify

path = 'datasets/mta_perf/Performance_MNR.xml'
parsed = objectify.parse(open(path))
root = parsed.getroot()
```

`root.INDICATOR` 返回一个生成器，生成每个 `<INDICATOR>` XML 元素。对于每条记录，我们可以填充一个字典，将标签名（如 `YTD_ACTUAL`）映射到数据值（排除一些标签）：

```
data = []

skip_fields = ['PARENT_SEQ', 'INDICATOR_SEQ',
               'DESIRED_CHANGE', 'DECIMAL_PLACES']

for elt in root.INDICATOR:
    el_data = {}
    for child in elt.getchildren():
        if child.tag in skip_fields:
            continue
        el_data[child.tag] = child.pyval
    data.append(el_data)
```

最后，将这个字典列表转换为 DataFrame：

In [82]: perf = pd.DataFrame(data)

In [83]: perf.head()
Out[83]:
          AGENCY_NAME INDICATOR_NAME \n0  Metro-North Railroad  On-Time Performance (West of Hudson) 
1  Metro-North Railroad  On-Time Performance (West of Hudson) 
2  Metro-North Railroad  On-Time Performance (West of Hudson) 
3  Metro-North Railroad  On-Time Performance (West of Hudson) 
4  Metro-North Railroad  On-Time Performance (West of Hudson) 

                                          DESCRIPTION  \n0  Percent of commuter trains that arrive at their destinations within 5 m... 
1  Percent of commuter trains that arrive at their destinations within 5 m... 
2  Percent of commuter trains that arrive at their destinations within 5 m... 
3  Percent of commuter trains that arrive at their destinations within 5 m... 
4  Percent of commuter trains that arrive at their destinations within 5 m... 

   PERIOD_YEAR  PERIOD_MONTH INDICATOR_UNIT CATEGORY FREQUENCY
0         2008             1              %  Service Indicators          M
1         2008             2              %  Service Indicators          M
2         2008             3              %  Service Indicators          M
3         2008             4              %  Service Indicators          M
4         2008             5              %  Service Indicators          M

   YTD_TARGET  YTD_ACTUAL  MONTHLY_TARGET  MONTHLY_ACTUAL
0        95.0        96.9            95.0            96.9
1        95.0        96.0            95.0            95.0
2        95.0        96.3            95.0            96.9
3        95.0        96.8            95.0            98.3
4        95.0        96.6            95.0            95.8

pandas 最近新增了一个函数 `read_xml`，它将这一过程简化为单行表达式：

```
In [84]: perf2 = pd.read_xml(path)

In [85]: perf2.head()
Out[85]:
   INDICATOR_SEQ  PARENT_SEQ          AGENCY_NAME  \n0          28445         NaN  Metro-North Railroad   
1          28445         NaN  Metro-North Railroad   
2          28445         NaN  Metro-North Railroad   
3          28445         NaN  Metro-North Railroad   
4          28445         NaN  Metro-North Railroad   

          INDICATOR_NAME  \n0  On-Time Performance (West of Hudson)   
1  On-Time Performance (West of Hudson)   
2  On-Time Performance (West of Hudson)   
3  On-Time Performance (West of Hudson)   
4  On-Time Performance (West of Hudson)   

                                         DESCRIPTION  \n0  Percent of commuter trains that arrive at their...   
1  Percent of commuter trains that arrive at their...   
2  Percent of commuter trains that arrive at their...   
3  Percent of commuter trains that arrive at their...   
4  Percent of commuter trains that arrive at their...   

   PERIOD_YEAR  PERIOD_MONTH          CATEGORY FREQUENCY DESIRED_CHANGE  \n0         2008             1  Service Indicators        M              U   
1         2008             2  Service Indicators        M              U   
2         2008             3  Service Indicators        M              U   
3         2008             4  Service Indicators        M              U   
4         2008             5  Service Indicators        M              U   

  INDICATOR_UNIT  DECIMAL_PLACES  YTD_TARGET  YTD_ACTUAL  MONTHLY_TARGET  \n0              %               1       95.00       96.90             NaN
```

```
95.00
1           %           1    95.00    96.00
95.00
2           %           1    95.00    96.30
95.00
3           %           1    95.00    96.80
95.00
4           %           1    95.00    96.60
95.00
    MONTHLY_ACTUAL
0           96.90
1           95.00
2           96.90
3           98.30
4           95.80
```

对于更复杂的 XML 文档，请参考 `pandas.read_xml` 的文档字符串，其中描述了如何进行选择和过滤以提取特定的感兴趣表格。

## 6.2 二进制数据格式

一种以二进制格式高效存储数据（也称为*序列化*）的简单方法是使用 Python 内置的 `pickle` 序列化。pandas 对象都有一个 `to_pickle` 方法，可以将数据以 pickle 格式写入磁盘：

```
In [86]: frame = pd.read_csv('examples/ex1.csv')

In [87]: frame
Out[87]:
   a   b   c   d message
0  1   2   3   4   hello
1  5   6   7   8   world
2  9  10  11  12     foo

In [88]: frame.to_pickle('examples/frame_pickle')
```

你可以使用内置的 `pickle` 直接读取存储在文件中的任何“已 pickle 化”的对象，或者更方便地使用 `pandas.read_pickle`：

```
In [89]: pd.read_pickle('examples/frame_pickle')
Out[89]:
      a   b   c   d message
0     1   2   3   4   hello
1     5   6   7   8   world
2     9  10  11  12     foo
```

> **注意**

`pickle` 仅推荐作为短期存储格式。问题在于很难保证格式随时间推移保持稳定；今天 pickle 化的对象可能无法用库的后续版本进行 unpickle。pandas 已尽力保持向后兼容性，但在未来的某个时刻，可能有必要“打破” pickle 格式。

pandas 内置支持其他几种开源二进制数据格式，例如 HDF5、ORC 和 Parquet。我将在下一节给出一些 HDF5 示例，但我鼓励你探索不同的文件格式，看看它们的速度以及它们在你的分析中表现如何。

### 使用 HDF5 格式

HDF5 是一种备受推崇的文件格式，旨在存储大量科学数组数据。它以 C 库的形式提供，并且在许多其他语言（包括 Java、Julia、MATLAB 和 Python）中都有可用的接口。HDF5 中的“HDF”代表*分层数据格式*。每个 HDF5 文件可以存储多个数据集和支持元数据。与更简单的格式相比，HDF5 支持使用多种压缩模式进行实时压缩，从而可以更高效地存储具有重复模式的数据。对于不适合放入内存的数据集，HDF5 可能是一个不错的选择，因为你可以高效地读写更大数组的小部分。

要开始使用 HDF5 和 pandas，你必须首先通过 conda 或 pip 安装 `tables` 包来安装 PyTables：

```
conda install tables
```

虽然可以直接使用 PyTables 或 h5py 库访问 HDF5 文件，但 pandas 提供了一个高级接口，简化了 Series 和 DataFrame 对象的存储。`HDFStore` 类的工作方式类似于字典，并处理底层细节：

```
In [92]: frame = pd.DataFrame({'a':
np.random.standard_normal(100)})

In [93]: store = pd.HDFStore('mydata.h5')

In [94]: store['obj1'] = frame

In [95]: store['obj1_col'] = frame['a']

In [96]: store
Out[96]:
<class 'pandas.io.pytables.HDFStore'>
File path: mydata.h5
```

然后可以使用相同的类字典 API 检索 HDF5 文件中包含的对象：

```
In [97]: store['obj1']
Out[97]:
            a
0   -0.204708
1    0.478943
2   -0.519439
3   -0.555730
4    1.965781
..        ...
95   0.795253
96   0.118110
97  -0.748532
98   0.584970
99   0.152677
[100 rows x 1 columns]
```

`HDFStore` 支持两种存储模式：'fixed' 和 'table'。后者通常较慢，但它支持使用特殊语法进行查询操作：

```
In [98]: store.put('obj2', frame, format='table')

In [99]: store.select('obj2', where=['index >= 10 and index <= 15'])
Out[99]:
          a
10  1.007189
11 -1.296221
12  0.274992
13  0.228913
14  1.352917
15  0.886429

In [100]: store.close()
```

`put` 是 `store['obj2'] = frame` 方法的显式版本，但允许我们设置其他选项，例如存储格式。
`pandas.read_hdf` 函数为你提供了使用这些工具的快捷方式：

```
In [101]: frame.to_hdf('mydata.h5', 'obj3', format='table')

In [102]: pd.read_hdf('mydata.h5', 'obj3', where=['index < 5'])
Out[102]:
          a
0 -0.204708
1  0.478943
2 -0.519439
3 -0.555730
4  1.965781
```

如果需要，你可以像这样删除创建的 HDF5 文件：

```
In [103]: import os

In [104]: os.remove('mydata.h5')
```

> **注意**
如果你正在处理存储在远程服务器（如 Amazon S3 或 HDFS）上的数据，使用为分布式存储设计的其他二进制格式（如 Apache Parquet）可能更合适。

如果你在本地处理大量数据，我鼓励你探索 PyTables 和 h5py，看看它们如何满足你的需求。由于许多数据分析问题是 I/O 密集型的（而非 CPU 密集型），使用像 HDF5 这样的工具可以极大地加速你的应用程序。

> **注意**

HDF5 *不是*数据库。它最适合一次写入、多次读取的数据集。虽然可以随时向文件添加数据，但如果多个写入者同时这样做，文件可能会损坏。

### 读取 Microsoft Excel 文件

pandas 还支持使用 `ExcelFile` 类或 `pandas.read_excel` 函数读取存储在 Excel 2003（及更高版本）文件中的表格数据。这些工具内部使用附加包 `openpyxl` 和 `xlrd` 分别读取 XLS 和 XLSX 文件。这些必须使用 pip 或 conda 从 pandas 单独安装。

要使用 `ExcelFile`，通过传递 `xls` 或 `xlsx` 文件的路径来创建实例：

```
In [105]: xlsx = pd.ExcelFile('examples/ex1.xlsx')
```

然后可以使用 `parse` 将工作表中存储的数据读入 DataFrame：

```
In [106]: pd.read_excel(xlsx, 'Sheet1')
Out[106]:
   Unnamed: 0  a   b   c   d message
0           0  1   2   3   4   hello
1           1  5   6   7   8   world
2           2  9  10  11  12     foo
```

如果你正在读取文件中的多个工作表，那么创建 `ExcelFile` 会更快，但你也可以简单地将文件名传递给 `pandas.read_excel`：

要将 pandas 数据写入 Excel 格式，必须先创建一个 `ExcelWriter`，然后使用 pandas 对象的 `to_excel` 方法将数据写入其中：

```python
In [109]: writer = pd.ExcelWriter('examples/ex2.xlsx')

In [110]: frame.to_excel(writer, 'Sheet1')

In [111]: writer.save()
```

你也可以直接向 `to_excel` 传递文件路径，从而省去 `ExcelWriter`：

```python
In [112]: frame.to_excel('examples/ex2.xlsx')
```

## 6.3 与 Web API 交互

许多网站通过 JSON 或其他格式提供公共 API 数据源。从 Python 访问这些 API 有多种方法；我推荐的一种方法是使用 `requests` 包。
要获取 GitHub 上 pandas 的最近 30 个 issue，我们可以使用附加库 `requests` 发起一个 GET HTTP 请求：

```python
In [114]: import requests

In [115]: url = 'https://api.github.com/repos/pandas-dev/pandas/issues'

In [116]: resp = requests.get(url)

In [117]: resp
Out[117]: <Response [200]>
```

Response 对象的 `json` 方法将返回一个字典，其中包含解析为原生 Python 对象的 JSON 数据：

```python
In [118]: data = resp.json()

In [119]: data[0]['title']
Out[119]: 'BUG: pandas.read_sql does not trigger sqlalchemy "do_orm_execute" event'
```

`data` 中的每个元素都是一个字典，包含 GitHub issue 页面上找到的所有数据（评论除外）。我们可以直接将 `data` 传递给 DataFrame，并提取感兴趣的字段：

```python
In [120]: issues = pd.DataFrame(data, columns=['number', 'title',
         ...:                                    'labels',
         ...:                                    'state'])

In [121]: issues
Out[121]:
    number                                              title  \
0    45978   BUG: pandas.read_sql does not trigger sqlalchemy...
1    45977   Manual Backport PR #45950 on branch 1.4.x (CI: ...
2    45976   TST: Inline once used variables & parameterize...
3    45975   TST: Use pytest idioms in test_libsparse...
4    45973   ENH: pd.read_html argument to extract hrefs al...
..     ...                                                ...
25   45945   BUG: A series/dataframe **with** np.nan values stored **in** a tuple does **not** p...
26   45944   Free space **in** the docs server
27   45943   ENH: exclude html table border w/False value
28   45937   DO NOT MERGE: Testing **if** benchmarks build **is** slow **with** latest asv
29   45935   ENH: read_json behaviour **with** bytes object

   labels state
0      []  open
1      []  open
2      []  open
3      []  open
4      []  open
..    ...   ...
25     []  open
26     []  open
27     []  open
28     []  open
29     []  open

[30 rows x 4 columns]
```

通过一些努力，你可以为常见的 Web API 创建一些更高级的接口，这些接口返回 DataFrame 对象，以便于更方便地进行分析。

## 6.4 与数据库交互

在商业环境中，大多数数据可能并非存储在文本或 Excel 文件中。基于 SQL 的关系型数据库（如 SQL Server、PostgreSQL 和 MySQL）被广泛使用，许多替代数据库也变得相当流行。数据库的选择通常取决于应用程序的性能、数据完整性和可扩展性需求。

pandas 提供了一些函数，可以简化将 SQL 查询结果加载到 DataFrame 的过程。例如，我将使用 Python 内置的 `sqlite3` 驱动程序创建一个 SQLite 数据库：

```python
In [122]: import sqlite3

In [123]: query = """
    ...: CREATE TABLE test
    ...: (a VARCHAR(20), b VARCHAR(20),
    ...:  c REAL,        d INTEGER
    ...: );"""

In [124]: con = sqlite3.connect('mydata.sqlite')

In [125]: con.execute(query)
Out[125]: <sqlite3.Cursor at 0x7f0b89828a40>

In [126]: con.commit()
```

然后，插入几行数据：

```python
In [127]: data = [('Atlanta', 'Georgia', 1.25, 6),
    ...:         ('Tallahassee', 'Florida', 2.6, 3),
    ...:         ('Sacramento', 'California', 1.7, 5)]

In [128]: stmt = "INSERT INTO test VALUES(?, ?, ?, ?)"

In [129]: con.executemany(stmt, data)
Out[129]: <sqlite3.Cursor at 0x7f0b898294c0>

In [130]: con.commit()
```

大多数 Python SQL 驱动程序（PyODBC、psycopg2、MySQLdb、turbodbc 等）在从表中选择数据时返回一个元组列表：

```python
In [131]: cursor = con.execute('select * from test')

In [132]: rows = cursor.fetchall()

In [133]: rows
Out[133]:
[('Atlanta', 'Georgia', 1.25, 6),
 ('Tallahassee', 'Florida', 2.6, 3),
 ('Sacramento', 'California', 1.7, 5)]
```

你可以将元组列表传递给 DataFrame 构造函数，但你还需要列名，这些列名包含在游标的 `description` 属性中：

```python
In [134]: cursor.description
Out[134]:
(('a', None, None, None, None, None, None),
 ('b', None, None, None, None, None, None),
 ('c', None, None, None, None, None, None),
 ('d', None, None, None, None, None, None))

In [135]: pd.DataFrame(rows, columns=[x[0] for x in cursor.description])
Out[135]:
            a          b     c  d
0     Atlanta    Georgia  1.25  6
1  Tallahassee    Florida  2.60  3
2   Sacramento  California  1.70  5
```

这是相当多的数据整理工作，你肯定不想每次查询数据库时都重复一遍。[SQLAlchemy 项目](https://www.sqlalchemy.org/)是一个流行的 Python SQL 工具包，它抽象掉了 SQL 数据库之间许多常见的差异。pandas 有一个 `read_sql` 函数，使你能够轻松地从通用的 SQLAlchemy 连接中读取数据。在这里，我们将使用 SQLAlchemy 连接到同一个 SQLite 数据库，并从之前创建的表中读取数据：

```python
In [136]: import sqlalchemy as sqla

In [137]: db = sqla.create_engine('sqlite:///mydata.sqlite')

In [138]: pd.read_sql('select * from test', db)
Out[138]:
           a          b     c  d
0     Atlanta    Georgia  1.25  6
1  Tallahassee    Florida  2.60  3
2   Sacramento  California  1.70  5
```

## 6.5 结论

获取数据通常是数据分析过程的第一步。在本章中，我们已经介绍了一些有用的工具，这些工具应该能帮助你入门。在接下来的章节中，我们将深入探讨数据整理、数据可视化、时间序列分析和其他主题。

1 完整列表请参见 https://www.fdic.gov/bank/individual/failed/banklist.html。

# 第 7 章 数据清洗与准备

> **致早期发布读者的说明**

通过早期发布的电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

这将是最终书籍的第 7 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中有缺失的材料，请联系编辑 arufino@oreilly.com。

在进行数据分析和建模的过程中，很大一部分时间花在数据准备上：加载、清洗、转换和重新排列。据报告，此类任务通常占据分析师 80% 或更多的时间。有时，数据在文件或数据库中的存储方式并不适合特定任务。许多研究人员选择使用通用编程语言（如 Python、Perl、R 或 Java）或 Unix 文本处理工具（如 sed 或 awk）对数据进行临时处理，将其从一种形式转换为另一种形式。幸运的是，pandas 与 Python 语言的内置特性一起，为你提供了一套高级、灵活且快速的工具，使你能够将数据操作成正确的形式。

如果你发现本书或 pandas 库其他地方没有涵盖的某种数据操作类型，请随时在 Python 邮件列表之一或 pandas GitHub 网站上分享你的用例。事实上，很多pandas的设计与实现始终以现实应用的需求为驱动。

本章我将讨论处理缺失数据、重复数据、字符串操作以及其他一些数据分析转换的工具。下一章，我将重点介绍如何以各种方式组合和重排数据集。

## 7.1 处理缺失数据

缺失数据在许多数据分析应用中很常见。pandas的目标之一就是让处理缺失数据尽可能轻松。例如，pandas对象的所有描述性统计默认都会排除缺失数据。

pandas对象中缺失数据的表示方式虽不完美，但足以满足大多数现实世界的需求。对于数值数据，pandas使用浮点值`NaN`（非数字）来表示缺失数据。我们称之为*哨兵值*：当它出现时，表示一个缺失（或*空*）值：

```
In [12]: float_data = pd.Series([1.2, -3.5, np.nan, 0])

In [13]: float_data
Out[13]:
0    1.2
1   -3.5
2    NaN
3    0.0
dtype: float64

In [14]: float_data.isna()
Out[14]:
0    False
1    False
2     True
3    False
dtype: bool
```

在pandas中，我们采用了R编程语言中的一个惯例，将缺失数据称为NA，即*不可用*。在统计应用中，NA数据可能是不存在的数据，也可能是存在但未被观测到的数据（例如，由于数据收集问题）。在清理数据进行分析时，对缺失数据本身进行分析以识别数据收集问题或由缺失数据引起的潜在偏差，通常很重要。

Python内置的`None`值在非数值数组中也被视为NA：

```
In [15]: string_data = pd.Series(['aardvark', np.nan, None,
       'avocado'])

In [16]: string_data
Out[16]:
0    aardvark
1         NaN
2        None
3     avocado
dtype: object

In [17]: string_data.isna()
Out[17]:
0    False
1     True
2     True
3    False
dtype: bool
```

pandas项目正在进行改进缺失数据处理内部细节的工作，以使不同数据类型之间的处理更加一致，但用户API函数（如`pandas.isna`）抽象掉了许多烦人的细节。有关缺失数据处理的一些函数列表，请参见表7-1。

### 表7-1. NA处理对象方法

| 参数 | 描述 |
| :--- | :--- |
| `dropna` | 根据每个标签的值是否具有缺失数据来过滤轴标签，对于可容忍多少缺失数据有不同的阈值。 |
| `fillna` | 用某个值或使用插值方法（如`'ffill'`或`'bfill'`）填充缺失数据。 |
| `isna` | 返回布尔值，指示哪些值是缺失/NA。 |
| `notna` | `isna`的否定，对非NA值返回`True`，对NA值返回`False`。 |

### 过滤缺失数据

有几种方法可以过滤缺失数据。虽然你总是可以选择使用`pandas.isna`和布尔索引手动完成，但`dropna`会很有帮助。在Series上，它返回仅包含非空数据和索引值的Series：

```
In [18]: from numpy import nan as NA

In [19]: data = pd.Series([1, NA, 3.5, NA, 7])

In [20]: data.dropna()
Out[20]:
0    1.0
2    3.5
4    7.0
dtype: float64
```

这等同于：

```
In [21]: data[data.notna()]
Out[21]:
0    1.0
2    3.5
4    7.0
dtype: float64
```

对于DataFrame对象，你可能需要以不同的方式移除缺失数据。你可能希望删除全部为NA的行或列，或者只删除包含任何NA的行或列。`dropna`默认删除任何包含缺失值的行：

```
In [22]: data = pd.DataFrame([[1., 6.5, 3.], [1., NA, NA],
   ....:                      [NA, NA, NA], [NA, 6.5, 3.]])

In [23]: cleaned = data.dropna()

In [24]: data
Out[24]:
      0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
2  NaN  NaN  NaN
3  NaN  6.5  3.0

In [25]: cleaned
Out[25]:
      0    1    2
0  1.0  6.5  3.0
```

传入`how='all'`将只删除全部为NA的行：

```
In [26]: data.dropna(how='all')
Out[26]:
      0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
3  NaN  6.5  3.0
```

要以相同方式删除列，请传入`axis=1`：

```
In [27]: data[4] = NA

In [28]: data
Out[28]:
      0    1    2    4
0  1.0  6.5  3.0  NaN
1  1.0  NaN  NaN  NaN
2  NaN  NaN  NaN  NaN
3  NaN  6.5  3.0  NaN
```

```
In [29]: data.dropna(axis=1, how='all')
Out[29]:
      0     1     2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
2  NaN  NaN  NaN
3  NaN  6.5  3.0
```

假设你只想保留包含一定数量观测值的行。你可以用`thresh`参数来指定：

```
In [30]: df = pd.DataFrame(np.random.standard_normal((7, 3)))

In [31]: df.iloc[:4, 1] = NA

In [32]: df.iloc[:2, 2] = NA

In [33]: df
Out[33]:
          0         1         2
0 -0.204708       NaN       NaN
1 -0.555730       NaN       NaN
2  0.092908       NaN  0.769023
3  1.246435       NaN -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

```
In [34]: df.dropna()
Out[34]:
          0         1         2
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

```
In [35]: df.dropna(thresh=2)
Out[35]:
          0         1         2
2  0.092908       NaN  0.769023
3  1.246435       NaN -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

### 填充缺失数据

与其过滤掉缺失数据（并可能连带丢弃其他数据），你可能希望以多种方式填补这些“空洞”。对于大多数目的，`fillna`方法是主力函数。用常数调用`fillna`会将缺失值替换为该值：

```
In [36]: df.fillna(0)
Out[36]:
          0         1         2
0 -0.204708  0.000000  0.000000
1 -0.555730  0.000000  0.000000
2  0.092908  0.000000  0.769023
3  1.246435  0.000000 -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

用字典调用`fillna`，可以为每列使用不同的填充值：

```
In [37]: df.fillna({1: 0.5, 2: 0})
Out[37]:
          0         1         2
0 -0.204708  0.500000  0.000000
1 -0.555730  0.500000  0.000000
2  0.092908  0.500000  0.769023
3  1.246435  0.500000 -1.296221
4  0.274992  0.228913  1.352917
5  0.886429 -2.001637 -0.371843
6  1.669025 -0.438570 -0.539741
```

`fillna`返回一个新对象，但你可以通过传入`inplace=True`来“就地”修改现有对象（这可能会使用更少的内存）：

```
In [38]: df.fillna(0, inplace=True)

In [39]: df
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

用于重新索引的相同插值方法也可以与`fillna`一起使用：

```
In [40]: df = pd.DataFrame(np.random.standard_normal((6, 3)))

In [41]: df.iloc[2:, 1] = NA

In [42]: df.iloc[4:, 2] = NA

In [43]: df
Out[43]:
      0         1         2
0  0.476985  3.248944 -1.021228
1 -0.577087  0.124121  0.302614
2  0.523772       NaN  1.343810
3 -0.713544       NaN -2.370232
4 -1.860761       NaN       NaN
5 -1.265934       NaN       NaN

In [44]: df.fillna(method='ffill')
Out[44]:
      0         1         2
0  0.476985  3.248944 -1.021228
1 -0.577087  0.124121  0.302614
2  0.523772  0.124121  1.343810
3 -0.713544  0.124121 -2.370232
4 -1.860761  0.124121 -2.370232
5 -1.265934  0.124121 -2.370232

In [45]: df.fillna(method='ffill', limit=2)
Out[45]:
      0         1         2
0  0.476985  3.248944 -1.021228
1 -0.577087  0.124121  0.302614
2  0.523772  0.124121  1.343810
3 -0.713544  0.124121 -2.370232
```

## 7.2 数据转换

到目前为止，本章我们一直在讨论数据的重新排列。过滤、清洗以及其他转换是另一类重要的操作。

使用 `fillna` 你可以做很多事情，例如使用中位数或均值统计量进行简单的数据填充：

```
In [46]: data = pd.Series([1., NA, 3.5, NA, 7])

In [47]: data.fillna(data.mean())
Out[47]:
0    1.000000
1    3.833333
2    3.500000
3    3.833333
4    7.000000
dtype: float64
```

关于 `fillna` 的参数，请参考表 7-2。

表 7-2. fillna 函数参数

| 参数 | 描述 |
| --- | --- |
| value | 用于填充缺失值的标量值或类字典对象 |
| method | 插值方式；如果函数调用时未指定其他参数，默认为 'ffill' |
| axis | 填充的轴；默认 axis=0 |
| inplace | 修改调用对象本身而不产生副本 |
| limit | 对于前向填充和后向填充，要填充的最大连续周期数 |

### 移除重复值

DataFrame 中可能由于各种原因存在重复行。以下是一个示例：

```
In [48]: data = pd.DataFrame({'k1': ['one', 'two'] * 3 + ['two'],
       ...:                    'k2': [1, 1, 2, 3, 3, 4, 4]})

In [49]: data
Out[49]:
      k1  k2
0   one   1
1   two   1
2   one   2
3   two   3
4   one   3
5   two   4
6   two   4
```

DataFrame 的 `duplicated` 方法返回一个布尔型 Series，指示每一行是否是重复行（其列值与前面某一行的值完全相等）：

```
In [50]: data.duplicated()
Out[50]:
0    False
1    False
2    False
3    False
4    False
5    False
6     True
dtype: bool
```

相关地，`drop_duplicates` 返回一个 DataFrame，其中 `duplicated` 数组为 `False` 的行被过滤掉了：

```
In [51]: data.drop_duplicates()
Out[51]:
      k1  k2
0   one   1
1   two   1
2   one   2
3  two  3
4  one  3
5  two  4
```

这两个方法默认考虑所有列；或者，你可以指定任意列的子集来检测重复项。假设我们有一个额外的值列，并且只想基于 'k1' 列过滤重复项：

```
In [52]: data['v1'] = range(7)

In [53]: data
Out[53]:
      k1  k2  v1
0   one   1   0
1   two   1   1
2   one   2   2
3   two   3   3
4   one   3   4
5   two   4   5
6   two   4   6

In [54]: data.drop_duplicates(['k1'])
Out[54]:
      k1  k2  v1
0   one   1   0
1   two   1   1
```

`duplicated` 和 `drop_duplicates` 默认保留第一次出现的值组合。传入 `keep='last'` 将返回最后一次出现的值：

```
In [55]: data.drop_duplicates(['k1', 'k2'], keep='last')
Out[55]:
      k1  k2  v1
0   one   1   0
1   two   1   1
2   one   2   2
3   two   3   3
4   one   3   4
6   two   4   6
```

### 使用函数或映射进行数据转换

对于许多数据集，你可能希望根据数组、Series 或 DataFrame 中的列的值执行某些转换。考虑以下关于各种肉类的假设数据：

```
In [56]: data = pd.DataFrame({'food': ['bacon', 'pulled pork',
       'bacon',
       'Pastrami', 'corned beef',
       'Bacon',
       'pastrami', 'honey ham',
       'nova lox'],
       'ounces': [4, 3, 12, 6, 7.5, 8, 3,
       5, 6]})
```

```
In [57]: data
Out[57]: 
           food  ounces
0        bacon     4.0
1  pulled pork     3.0
2        bacon    12.0
3     Pastrami     6.0
4  corned beef     7.5
5        Bacon     8.0
6     pastrami     3.0
7    honey ham     5.0
8     nova lox     6.0
```

假设你想添加一列，表示每种食物来自哪种动物。让我们写下每种肉类类型到动物种类的映射：

```
meat_to_animal = {
    'bacon': 'pig',
    'pulled pork': 'pig',
    'pastrami': 'cow',
    'corned beef': 'cow',
    'honey ham': 'pig',
    'nova lox': 'salmon'
}
```

Series 上的 `map` 方法接受一个函数或包含映射的类字典对象，但这里我们有一个小问题，即有些肉类名称首字母大写，有些则没有。因此，我们需要使用 Series 的 `str.lower` 方法将每个值转换为小写：

```
In [59]: lowercased = data['food'].str.lower()

In [60]: lowercased
Out[60]:
0          bacon
1    pulled pork
2          bacon
3      pastrami
4    corned beef
5          bacon
6      pastrami
7      honey ham
8       nova lox
Name: food, dtype: object

In [61]: data['animal'] = lowercased.map(meat_to_animal)

In [62]: data
Out[62]:
          food  ounces  animal
0        bacon     4.0     pig
1  pulled pork     3.0     pig
2        bacon    12.0     pig
3     Pastrami     6.0     cow
4   corned beef     7.5     cow
5        Bacon     8.0     pig
6      pastrami     3.0     cow
7      honey ham     5.0     pig
8       nova lox     6.0  salmon
```

我们也可以传入一个函数来完成所有工作：

```
In [63]: data['food'].map(lambda x: meat_to_animal[x.lower()])
Out[63]:
0       pig
1       pig
2       pig
3       cow
4       cow
5       pig
6       cow
7       pig
8    salmon
Name: food, dtype: object
```

使用 `map` 是执行逐元素转换和其他数据清洗相关操作的便捷方式。

### 替换值

使用 `fillna` 方法填充缺失数据是更通用的值替换的一个特例。正如你已经看到的，`map` 可以用来修改对象中的一个值子集，但 `replace` 提供了一种更简单、更灵活的方法。让我们考虑这个 Series：

```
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

-999 值可能是缺失数据的哨兵值。为了将它们替换为 pandas 理解的 NA 值，我们可以使用 `replace`，它会生成一个新的 Series（除非你传入 `inplace=True`）：

```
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

如果你想一次替换多个值，可以传入一个列表，然后是替代值：

```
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

要为每个值使用不同的替换，可以传入一个替代值列表：

```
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

传入的参数也可以是一个字典：

```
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
`data.replace` 方法与 `data.str.replace` 不同，后者执行逐元素的字符串替换。我们将在本章后面介绍 Series 上的这些字符串方法。

### 重命名轴索引

与 Series 中的值类似，轴标签也可以通过某种形式的函数或映射进行类似的转换，以产生新的、标签不同的对象。你也可以就地修改轴而不创建新的数据结构。这里有一个简单的例子：

```
In [70]: data = pd.DataFrame(np.arange(12).reshape((3, 4)),
    ....:                     index=['Ohio', 'Colorado', 'New York'],
    ....:                     columns=['one', 'two', 'three', 'four'])
```

与 Series 一样，轴索引有一个 `map` 方法：

```
In [71]: transform = lambda x: x[:4].upper()

In [72]: data.index.map(transform)
Out[72]: Index(['OHIO', 'COLO', 'NEW '], dtype='object')
```

你可以赋值给 `index`，就地修改 DataFrame：

```
In [73]: data.index = data.index.map(transform)

In [74]: data
Out[74]: 
        one  two  three  four
OHIO     0    1      2     3
COLO     4    5      6     7
NEW      8    9     10    11
```

如果你想创建一个数据集的转换版本而不修改原始数据，一个有用的方法是 `rename`：

```
In [75]: data.rename(index=str.title, columns=str.upper)
Out[75]: 
        ONE  TWO  THREE  FOUR
Ohio     0    1      2     3
Colo     4    5      6     7
New      8    9     10    11
```

值得注意的是，`rename` 可以与一个类似字典的对象结合使用，为轴标签的子集提供新值：

```
In [76]: data.rename(index={'OHIO': 'INDIANA'},
      ...:                columns={'three': 'peekaboo'})
Out[76]:
          one  two  peekaboo  four
INDIANA    0    1         2     3
COLO       4    5         6     7
NEW        8    9        10    11
```

`rename` 使你免于手动复制 DataFrame 并为其 `index` 和 `columns` 属性赋值的繁琐工作。如果你希望就地修改数据集，请传递 `inplace=True`：

```
In [77]: data.rename(index={'OHIO': 'INDIANA'}, inplace=True)

In [78]: data
Out[78]:
          one  two  three  four
INDIANA    0    1      2     3
COLO       4    5      6     7
NEW        8    9     10    11
```

### 离散化与分箱

连续数据通常被离散化或以其他方式分离成“箱”用于分析。假设你有一组研究对象的数据，并希望将他们分成离散的年龄组：

```
In [79]: ages = [20, 22, 25, 27, 21, 23, 37, 31, 61, 45, 41, 32]
```

让我们将这些数据分成 18 到 25、26 到 35、36 到 60，以及 61 岁及以上的箱。为此，你需要使用 pandas 中的 `cut` 函数：

```
In [80]: bins = [18, 25, 35, 60, 100]

In [81]: cats = pd.cut(ages, bins)

In [82]: cats
Out[82]:
[(18, 25], (18, 25], (18, 25], (25, 35], (18, 25], ..., (25, 35],
(60, 100], (35, 60], (35, 60], (25, 35]]
Length: 12
Categories (4, interval[int64, right]): [(18, 25] < (25, 35] < (35, 60] < (60, 100]]
```

pandas 返回的对象是一个特殊的 `Categorical` 对象。你看到的输出描述了 `pandas.cut` 计算的箱。每个箱由一个特殊的（pandas 独有的）区间值类型标识，其中包含每个箱的下限和上限：

```
In [83]: cats.codes
Out[83]: array([0, 0, 0, 1, 0, 0, 2, 1, 3, 2, 2, 1], dtype=int8)

In [84]: cats.categories
Out[84]: IntervalIndex([(18, 25], (25, 35], (35, 60], (60, 100]],
              dtype='interval[int64, right]')

In [85]: cats.categories[0]
Out[85]: Interval(18, 25, closed='right')

In [86]: pd.value_counts(cats)
Out[86]:
(18, 25]     5
(25, 35]     3
(35, 60]     3
(60, 100]    1
dtype: int64
```

请注意，`pd.value_counts(cats)` 是 `pandas.cut` 结果的箱计数。

在区间的字符串表示中，圆括号表示该侧是*开放*的，而方括号表示它是*封闭*的（包含）。你可以通过传递 `right=False` 来更改哪一侧是封闭的：

```
In [87]: pd.cut(ages, [18, 26, 36, 61, 100], right=False)
Out[87]:
[[18, 26), [18, 26), [18, 26), [26, 36), [18, 26), ..., [26, 36),
[61, 100), [36, 61), [36, 61), [26, 36)]
Length: 12
Categories (4, interval[int64, left]): [[18, 26) < [26, 36) <
[36, 61) < [61, 100)]
```

你可以通过向 `labels` 选项传递列表或数组来覆盖默认的基于区间的箱标签：

```
In [88]: group_names = ['Youth', 'YoungAdult', 'MiddleAged',
'Senior']

In [89]: pd.cut(ages, bins, labels=group_names)
Out[89]:
['Youth', 'Youth', 'Youth', 'YoungAdult', 'Youth', ...,
'YoungAdult', 'Senior', 'MiddleAged', 'MiddleAged', 'YoungAdult']
Length: 12
Categories (4, object): ['Youth' < 'YoungAdult' < 'MiddleAged' <
'Senior']
```

如果你向 `cut` 传递一个整数的箱数而不是显式的箱边，它将根据数据中的最小值和最大值计算等长的箱。考虑一些均匀分布的数据被分成四等份的情况：

```
In [90]: data = np.random.uniform(size=20)

In [91]: pd.cut(data, 4, precision=2)
Out[91]:
[(0.34, 0.55], (0.34, 0.55], (0.76, 0.97], (0.76, 0.97], (0.34,
0.55], ..., (0.34, 0.55], (0.34, 0.55], (0.55, 0.76], (0.34, 0.55], (0.12, 0.34]]
Length: 20
Categories (4, interval[float64, right]): [(0.12, 0.34] < (0.34,
0.55] < (0.55, 0.76] <
(0.76, 0.97]]
```

`precision=2` 选项将小数精度限制为两位。

一个密切相关的函数 `qcut`，基于样本分位数对数据进行分箱。根据数据的分布，使用 `cut` 通常不会导致每个箱具有相同数量的数据点。由于 `qcut` 使用样本分位数，你将获得大致相等大小的箱：

```
In [92]: data = np.random.standard_normal(1000)

In [93]: cats = pd.qcut(data, 4, precision=3)  # Cut into quartiles

In [94]: cats
Out[94]:
[(-0.0265, 0.62], (0.62, 3.928], (-0.68, -0.0265], (0.62, 3.928],
(-0.0265, 0.62], ..., (-0.68, -0.0265], (-0.68, -0.0265], (-2.9499999999999997,
-0.68], (0.62, 3.928], (-0.68, -0.0265]]
Length: 1000
Categories (4, interval[float64, right]): [(-2.9499999999999997,
-0.68] < (-0.68,
-0.0265] < (-0.0265, 0.62] <
(0.62, 3.928]]

In [95]: pd.value_counts(cats)
Out[95]:
(-2.9499999999999997, -0.68]    250
(-0.68, -0.0265]                250
(-0.0265, 0.62]                 250
(0.62, 3.928]                   250
dtype: int64
```

与 `cut` 类似，你可以传递自己的分位数（0 到 1 之间的数字，包含 0 和 1）：

```
In [96]: pd.qcut(data, [0, 0.1, 0.5, 0.9, 1.]).value_counts()
Out[96]:
(-2.9499999999999997, -1.187]    100
(-1.187, -0.0265]                400
(-0.0265, 1.286]                 400
(1.286, 3.928]                   100
dtype: int64
```

我们将在本章后面讨论聚合和分组操作时再次讨论 `cut` 和 `qcut`，因为这些离散化函数对于分位数和分组分析特别有用。

### 检测和过滤异常值

过滤或转换异常值主要涉及应用数组操作。考虑一个包含一些正态分布数据的 DataFrame：

```
In [97]: data = pd.DataFrame(np.random.standard_normal((1000,
       4)))

In [98]: data.describe()
Out[98]:
             0          1          2          3
count  1000.000000  1000.000000  1000.000000  1000.000000
mean      0.049091     0.026112    -0.002544    -0.051827
std       0.996947     1.007458     0.995232     0.998311
min      -3.645860    -3.184377    -3.745356    -3.428254
25%      -0.599807    -0.612162    -0.687373    -0.747478
50%       0.047101    -0.013609    -0.022158    -0.088274
75%       0.756646     0.695298     0.699046     0.623331
max       2.653656     3.525865     2.735527     3.366626
```

假设你想找到某一列中绝对值超过 3 的值：

```
In [99]: col = data[2]

In [100]: col[col.abs() > 3]
Out[100]:
41    -3.399312
136   -3.745356
Name: 2, dtype: float64
```

要选择所有值超过 3 或 -3 的行，你可以对布尔 DataFrame 使用 `any` 方法：

```
In [101]: data[(data.abs() > 3).any(1)]
Out[101]:
             0         1         2         3
41    0.457246 -0.025907 -3.399312 -0.974657
60    1.951312  3.260383  0.963301  1.201206
136   0.508391 -0.196713 -3.745356 -1.520113
235  -0.242459 -3.056990  1.918403 -0.578828
258   0.682841  0.326045  0.425384 -3.428254
322   1.179227 -3.184377  1.369891 -1.074833
544  -3.548824  1.553205 -2.186301  1.277104
635  -0.578093  0.193299  1.397822  3.366626
782  -0.207434  3.525865  0.283070  0.544635
803  -3.645860  0.255475 -0.549574 -1.907459
```

可以根据这些标准设置值。以下是将区间 –3 到 3 之外的值截断的代码：

```
In [102]: data[data.abs() > 3] = np.sign(data) * 3

In [103]: data.describe()
Out[103]:
              0          1          2          3
count  1000.000000  1000.000000  1000.000000  1000.000000
mean      0.050286     0.025567    -0.001399    -0.051765
std       0.992920     1.004214     0.991414     0.995761
min      -3.000000    -3.000000    -3.000000    -3.000000
25%      -0.599807    -0.612162    -0.687373    -0.747478
50%       0.047101    -0.013609    -0.022158    -0.088274
75%       0.756646     0.695298     0.699046     0.623331
max       2.653656     3.000000     2.735527     3.000000
```

语句 `np.sign(data)` 根据 `data` 中的值是正还是负产生 1 和 –1 值：

```
In [104]: np.sign(data).head()
Out[104]:
     0    1    2    3
0 -1.0  1.0 -1.0  1.0
1  1.0 -1.0  1.0 -1.0
2  1.0  1.0  1.0 -1.0
3 -1.0 -1.0  1.0 -1.0
4 -1.0  1.0 -1.0 -1.0
```

### 排列和随机抽样

使用 `numpy.random.permutation` 函数可以对 Series 或 DataFrame 的行进行置换（随机重排）。调用 `permutation` 并传入要置换的轴长度，会生成一个整数数组，表示新的顺序：

```
In [105]: df = pd.DataFrame(np.arange(5 * 7).reshape((5, 7)))

In [106]: sampler = np.random.permutation(5)

In [107]: sampler
Out[107]: array([3, 1, 4, 2, 0])
```

然后，该数组可用于基于 `iloc` 的索引或等效的 `take` 函数：

```
In [108]: df
Out[108]:
     0   1   2   3   4   5   6
0    0   1   2   3   4   5   6
1    7   8   9  10  11  12  13
2   14  15  16  17  18  19  20
3   21  22  23  24  25  26  27
4   28  29  30  31  32  33  34

In [109]: df.take(sampler)
Out[109]:
     0   1   2   3   4   5   6
3   21  22  23  24  25  26  27
1    7   8   9  10  11  12  13
4   28  29  30  31  32  33  34
2   14  15  16  17  18  19  20
0    0   1   2   3   4   5   6

In [110]: df.iloc[:, np.random.permutation(7)]
Out[110]:
    4   6   3   2   1   0   5
0   4   6   3   2   1   0   5
1  11  13  10   9   8   7  12
2  18  20  17  16  15  14  19
3  25  27  24  23  22  21  26
4  32  34  31  30  29  28  33
```

要选择不放回的随机子集，可以在 Series 和 DataFrame 上使用 `sample` 方法：

```
In [111]: df.sample(n=3)
Out[111]: 
     0   1   2   3   4   5   6
2   14  15  16  17  18  19  20
4   28  29  30  31  32  33  34
0    0   1   2   3   4   5   6
```

要生成*有*放回的样本（允许重复选择），请向 `sample` 传递 `replace=True`：

```
In [112]: choices = pd.Series([5, 7, -1, 6, 4])

In [113]: draws = choices.sample(n=10, replace=True)

In [114]: draws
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

用于统计建模或机器学习应用的另一种转换是将分类变量转换为“哑变量”或“指示变量”矩阵。如果 DataFrame 中的一列有 k 个不同的值，你将派生出一个包含 k 列（全部为 1 和 0）的矩阵或 DataFrame。pandas 有一个 `get_dummies` 函数可以实现这一点，尽管你也可以自己设计一个。让我们考虑一个示例 DataFrame：

```
In [115]: df = pd.DataFrame({'key': ['b', 'b', 'a', 'c', 'a',
       'b'],
                  'data1': range(6)})

In [116]: pd.get_dummies(df['key'])
Out[116]: 
   a  b  c
0  0  1  0
1  0  1  0
2  1  0  0
3  0  0  1
4  1  0  0
5  0  1  0
```

在某些情况下，你可能希望为指示变量 DataFrame 中的列添加前缀，然后可以将其与其他数据合并。`get_dummies` 有一个 `prefix` 参数可以实现这一点：

```
In [117]: dummies = pd.get_dummies(df['key'], prefix='key')

In [118]: df_with_dummy = df[['data1']].join(dummies)

In [119]: df_with_dummy
Out[119]: 
   data1  key_a  key_b  key_c
0      0      0      1      0
1      1      0      1      0
2      2      1      0      0
3      3      0      0      1
4      4      1      0      0
5      5      0      1      0
```

如果 DataFrame 中的一行属于多个类别，我们必须使用不同的方法来创建哑变量。让我们看看 MovieLens 1M 数据集，该数据集在第 14 章中有更详细的探讨：

```
In [120]: mnames = ['movie_id', 'title', 'genres']

In [121]: movies = pd.read_table('datasets/movielens/movies.dat',
       sep='::',
       header=None, names=mnames,
       engine='python')

In [122]: movies[:10]
```

```
Out[122]:
   movie_id                               title
genres
0         1                    Toy Story (1995)
Animation|Children's|Comedy
1         2                      Jumanji (1995)
Adventure|Children's|Fantasy
2         3             Grumpier Old Men (1995)
Comedy|Romance
3         4            Waiting to Exhale (1995)
Comedy|Drama
4         5  Father of the Bride Part II (1995)
Comedy
5         6                        Heat (1995)
Action|Crime|Thriller
6         7                     Sabrina (1995)
Comedy|Romance
7         8            Tom and Huck (1995)
Adventure|Children's
8         9              Sudden Death (1995)
Action
9        10               GoldenEye (1995)
Action|Adventure|Thriller
```

pandas 实现了一个特殊的 Series 方法 `str.get_dummies`，用于处理这种以分隔字符串编码的多重成员资格场景：

```
In [123]: dummies = movies.genres.str.get_dummies('|')

In [124]: dummies.iloc[:10, :6]
Out[124]:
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

然后，像之前一样，你可以将其与 `movies` 结合：

```
In [125]: movies_windic = movies.join(dummies.add_prefix('Genre_'))
```

```
In [126]: movies_windic.iloc[0]
Out[126]:
movie_id 1
title Toy Story (1995)
genres Animation|Children's|Comedy
Genre_Action 0
Genre_Adventure 0
Genre_Animation 1
Genre_Children's 1
Genre_Comedy 1
Genre_Crime 0
Genre_Documentary 0
Genre_Drama 0
Genre_Fantasy 0
Genre_Film-Noir 0
Genre_Horror 0
Genre_Musical 0
Genre_Mystery 0
Genre_Romance 0
Genre_Sci-Fi 0
Genre_Thriller 0
Genre_War 0
Genre_Western 0
Name: 0, dtype: object
```

> 注意
对于更大的数据，这种构建多重成员指示变量的方法速度并不特别快。最好编写一个更底层的函数，直接写入 NumPy 数组，然后将结果包装在 DataFrame 中。

一个对统计应用有用的技巧是将 `get_dummies` 与离散化函数（如 `cut`）结合使用：

```
In [127]: np.random.seed(12345) # 使示例可重复
```

```
In [128]: values = np.random.uniform(size=10)
```

```
In [129]: values
Out[129]:
```

```
array([0.9296, 0.3164, 0.1839, 0.2046, 0.5677, 0.5955, 0.9645,
       0.6532, 0.7489, 0.6536])
```

```
In [130]: bins = [0, 0.2, 0.4, 0.6, 0.8, 1]
```

```
In [131]: pd.get_dummies(pd.cut(values, bins))
Out[131]:
   (0.0, 0.2]  (0.2, 0.4]  (0.4, 0.6]  (0.6, 0.8]  (0.8, 1.0]
0           0            0            0            0            1
1           0            1            0            0            0
2           1            0            0            0            0
3           0            1            0            0            0
4           0            0            1            0            0
5           0            0            1            0            0
6           0            0            0            0            1
7           0            0            0            1            0
8           0            0            0            1            0
9           0            0            0            1            0
```

我们使用 `numpy.random.seed` 设置随机种子，以使示例具有确定性。我们将在本书后面再次讨论 `pandas.get_dummies`。

## 7.3 字符串操作

Python 长期以来一直是一种流行的原始数据操作语言，部分原因在于其字符串和文本处理的易用性。大多数文本操作都可以通过字符串对象的内置方法轻松完成。对于更复杂的模式匹配和文本操作，可能需要正则表达式。pandas 通过使你能够简洁地对整个数据数组应用字符串和正则表达式，并额外处理缺失数据的麻烦，从而丰富了这一功能。

### 字符串对象方法

在许多字符串处理和脚本编写应用中，内置字符串方法就足够了。例如，一个逗号分隔的字符串可以用 `split` 分割成多个部分：

### 字符串方法

`split` 常与 `strip` 结合使用，以去除空白字符（包括换行符）：

```python
In [132]: val = 'a,b,  guido'

In [133]: val.split(',')
Out[133]: ['a', 'b', '  guido']

In [134]: pieces = [x.strip() for x in val.split(',')]

In [135]: pieces
Out[135]: ['a', 'b', 'guido']
```

这些子字符串可以使用加法运算符，以双冒号分隔符连接起来：

```python
In [136]: first, second, third = pieces

In [137]: first + '::' + second + '::' + third
Out[137]: 'a::b::guido'
```

但这并非一种实用的通用方法。一种更快且更符合 Python 风格的方式是，将列表或元组传递给字符串 `'::'` 的 `join` 方法：

```python
In [138]: '::'.join(pieces)
Out[138]: 'a::b::guido'
```

其他方法则涉及定位子字符串。使用 Python 的 `in` 关键字是检测子字符串的最佳方式，尽管 `index` 和 `find` 也可以使用：

```python
In [139]: 'guido' in val
Out[139]: True

In [140]: val.index(',')
Out[140]: 1

In [141]: val.find(':')
Out[141]: -1
```

请注意 `find` 和 `index` 的区别在于，如果未找到字符串，`index` 会引发异常（而 `find` 返回 -1）：

```python
In [142]: val.index(':')
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-142-2c016e7367ac> in <module>
----> 1 val.index(':')

ValueError: substring not found
```

类似地，`count` 返回特定子字符串的出现次数：

```python
In [143]: val.count(',')
Out[143]: 2
```

`replace` 会将一个模式的出现替换为另一个。它也常用于通过传递空字符串来删除模式：

```python
In [144]: val.replace(',', '::')
Out[144]: 'a::b::  guido'

In [145]: val.replace(',', '')
Out[145]: 'ab  guido'
```

有关 Python 部分字符串方法的列表，请参见表 7-3。正如你将看到的，正则表达式也可用于其中许多操作。

#### 表 7-3. Python 内置字符串方法

| 方法 | 描述 |
| :--- | :--- |
| `count` | 返回子字符串在字符串中非重叠出现的次数。 |
| `endswith` | 如果字符串以指定后缀结尾，则返回 `True`。 |
| `startswith` | 如果字符串以指定前缀开头，则返回 `True`。 |
| `join` | 使用字符串作为分隔符来连接一系列其他字符串。 |
| `index` | 如果在字符串中找到子字符串，则返回其第一个字符的位置；如果未找到，则引发 `ValueError`。 |
| `find` | 返回子字符串在字符串中*首次*出现的第一个字符的位置；类似于 `index`，但如果未找到则返回 -1。 |
| `rfind` | 返回子字符串在字符串中*最后*一次出现的第一个字符的位置；如果未找到则返回 -1。 |
| `replace` | 将字符串的出现替换为另一个字符串。 |
| `strip`, `rstrip`, `lstrip` | 去除空白字符，包括换行符。 |
| `split` | 使用指定的分隔符将字符串拆分为子字符串列表。 |
| `lower` | 将字母字符转换为小写。 |
| `upper` | 将字母字符转换为大写。 |
| `casefold` | 将字符转换为小写，并将任何特定于区域的可变字符组合转换为通用的可比较形式。 |
| `ljust`, `rjust` | 分别进行左对齐或右对齐；在字符串的另一侧用空格（或其他填充字符）填充，以返回具有最小宽度的字符串。 |

### 正则表达式

*正则表达式*提供了一种灵活的方式来搜索或匹配（通常更复杂的）文本中的字符串模式。一个单独的表达式，通常称为正则表达式，是根据正则表达式语言形成的字符串。Python 的内置 `re` 模块负责将正则表达式应用于字符串；我将在此给出一些使用示例。

> **注意**
>
> 编写正则表达式的艺术本身就可以成为一章的内容，因此超出了本书的范围。互联网上和其它书籍中有许多优秀的教程和参考资料。

`re` 模块的函数分为三类：模式匹配、替换和分割。自然，这些都是相关的；正则表达式描述了要在文本中定位的模式，然后可用于多种目的。让我们看一个简单的例子：假设我们想用一个可变数量的空白字符（制表符、空格和换行符）来分割字符串。描述一个或多个空白字符的正则表达式是 `\s+`：

```python
In [146]: import re

In [147]: text = "foo    bar\t baz  \tqux"

In [148]: re.split('\s+', text)
Out[148]: ['foo', 'bar', 'baz', 'qux']
```

当你调用 `re.split('\s+', text)` 时，正则表达式首先被*编译*，然后其 `split` 方法在传递的文本上调用。你可以使用 `re.compile` 自己编译正则表达式，形成一个可重用的正则表达式对象：

```python
In [149]: regex = re.compile('\s+')

In [150]: regex.split(text)
Out[150]: ['foo', 'bar', 'baz', 'qux']
```

相反，如果你想获取所有匹配该正则表达式的模式列表，可以使用 `findall` 方法：

```python
In [151]: regex.findall(text)
Out[151]: [' ', '\t ', ' \t']
```

> **注意**
>
> 为避免正则表达式中 `\` 的意外转义，请使用*原始*字符串字面量，如 `r'C:\x'`，而不是等效的 `'C:\x'`。

如果你打算将相同的表达式应用于多个字符串，强烈建议使用 `re.compile` 创建正则表达式对象；这样做可以节省 CPU 周期。

`match` 和 `search` 与 `findall` 密切相关。虽然 `findall` 返回字符串中的所有匹配项，但 `search` 只返回第一个匹配项。更严格地说，`match` *仅*匹配字符串的开头。作为一个不太简单的例子，让我们考虑一段文本和一个能够识别大多数电子邮件地址的正则表达式：

```python
text = """Dave dave@google.com
Steve steve@gmail.com
Rob rob@gmail.com
Ryan ryan@yahoo.com
"""
pattern = r'[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}'

# re.IGNORECASE 使正则表达式不区分大小写
regex = re.compile(pattern, flags=re.IGNORECASE)
```

在文本上使用 `findall` 会生成电子邮件地址列表：

```python
In [153]: regex.findall(text)
Out[153]:
['dave@google.com',
 'steve@gmail.com',
 'rob@gmail.com',
 'ryan@yahoo.com']
```

`search` 返回文本中第一个电子邮件地址的特殊匹配对象。对于前面的正则表达式，匹配对象只能告诉我们模式在字符串中的起始和结束位置：

```python
In [154]: m = regex.search(text)

In [155]: m
Out[155]: <re.Match object; span=(5, 20),
match='dave@google.com'>

In [156]: text[m.start():m.end()]
Out[156]: 'dave@google.com'
```

`regex.match` 返回 `None`，因为它只在模式出现在字符串开头时才会匹配：

```python
In [157]: print(regex.match(text))
None
```

类似地，`sub` 将返回一个新字符串，其中模式的出现被替换为新字符串：

```python
In [158]: print(regex.sub('REDACTED', text))
Dave REDACTED
Steve REDACTED
Rob REDACTED
Ryan REDACTED
```

假设你想找到电子邮件地址，同时将每个地址分割为其三个组成部分：用户名、域名和域名后缀。为此，请在模式的各部分周围加上括号以进行分割：

```python
In [159]: pattern = r'([A-Z0-9._%+-]+)@([A-Z0-9.-]+)\.([A-Z]{2,4})'

In [160]: regex = re.compile(pattern, flags=re.IGNORECASE)
```

此修改后的正则表达式生成的匹配对象，通过其 `groups` 方法返回模式组件的元组：

```python
In [161]: m = regex.match('wesm@bright.net')

In [162]: m.groups()
Out[162]: ('wesm', 'bright', 'net')
```

当模式包含分组时，`findall` 返回元组列表：

```python
In [163]: regex.findall(text)
Out[163]:
[('dave', 'google', 'com'),
 ('steve', 'gmail', 'com'),
 ('rob', 'gmail', 'com'),
 ('ryan', 'yahoo', 'com')]
```

`sub` 也可以使用特殊符号（如 `\1` 和 `\2`）访问每个匹配中的分组。符号 `\1` 对应于第一个匹配的分组，`\2` 对应于第二个，依此类推：

```python
In [164]: print(regex.sub(r'Username: \1, Domain: \2, Suffix: \3', text))
Dave Username: dave, Domain: google, Suffix: com
Steve Username: steve, Domain: gmail, Suffix: com
Rob Username: rob, Domain: gmail, Suffix: com
Ryan Username: ryan, Domain: yahoo, Suffix: com
```

Python 中的正则表达式还有更多内容，其中大部分超出了本书的范围。表 7-4 提供了简要总结。

#### 表 7-4. 正则表达式方法

| 方法 | 描述 |
| :--- | :--- |
| `findall` | 返回字符串中所有不重叠的匹配模式，结果为列表 |
| `finditer` | 类似于 `findall`，但返回一个迭代器 |
| `match` | 在字符串开头匹配模式，并可选择将模式组件分组；如果匹配成功，返回一个匹配对象，否则返回 `None` |
| `search` | 扫描字符串以查找与模式匹配的内容；如果找到则返回匹配对象；与 `match` 不同，匹配可以出现在字符串的任何位置，而不仅仅是开头 |
| `split` | 在模式每次出现的位置将字符串分割成片段 |
| `sub`, `subn` | 将字符串中所有（`sub`）或前 `n` 次（`subn`）出现的模式替换为替换表达式；在替换字符串中使用符号 `\1`, `\2`, ... 来引用匹配组元素 |

#### pandas 中的向量化字符串函数

清理混乱的数据集以进行分析通常需要大量的字符串操作。更复杂的是，包含字符串的列有时会有缺失数据：

```
In [165]: data = {'Dave': 'dave@google.com', 'Steve':
          'steve@gmail.com',
          'Rob': 'rob@gmail.com', 'Wes': np.nan}

In [166]: data = pd.Series(data)

In [167]: data
Out[167]:
Dave      dave@google.com
Steve    steve@gmail.com
Rob        rob@gmail.com
Wes                  NaN
dtype: object
```

```
In [168]: data.isna()
Out[168]:
Dave       False
Steve      False
Rob        False
Wes         True
dtype: bool
```

你可以使用 `data.map` 将字符串和正则表达式方法（传递一个 lambda 函数或其他函数）应用于每个值，但它在处理 NA（空）值时会失败。为了解决这个问题，Series 提供了面向数组的字符串操作方法，这些方法会跳过并传播 NA 值。这些方法通过 Series 的 `str` 属性访问；例如，我们可以使用 `str.contains` 检查每个电子邮件地址是否包含 'gmail'：

```
In [169]: data.str.contains('gmail')
Out[169]:
Dave       False
Steve       True
Rob         True
Wes         NaN
dtype: object
```

也可以使用正则表达式，以及任何 `re` 选项，如 IGNORECASE：

```
In [170]: pattern = r'([A-Z0-9._%+-]+)@([A-Z0-9.-]+)\.([A-Z]{2,4})'

In [171]: data.str.findall(pattern, flags=re.IGNORECASE)
Out[171]:
Dave       [(dave, google, com)]
Steve      [(steve, gmail, com)]
Rob        [(rob, gmail, com)]
Wes        NaN
dtype: object
```

有几种方法可以进行向量化的元素检索。可以使用 `str.get` 或直接索引 `str` 属性：

```
In [172]: matches = data.str.findall(pattern,
            flags=re.IGNORECASE).str[0]

In [173]: matches
Out[173]:
Dave        (dave, google, com)
Steve      (steve, gmail, com)
Rob          (rob, gmail, com)
Wes                          NaN
dtype: object

In [174]: matches.str.get(1)
Out[174]:
Dave        google
Steve        gmail
Rob          gmail
Wes            NaN
dtype: object
```

你也可以使用类似的语法来切片字符串：

```
In [175]: data.str[:5]
Out[175]:
Dave        dave@
Steve      steve
Rob        rob@g
Wes          NaN
dtype: object
```

`extract` 方法将返回正则表达式捕获的组，结果为 DataFrame：

```
In [176]: data.str.extract(pattern, flags=re.IGNORECASE)
Out[176]:
            0        1    2
Dave    dave  google  com
Steve  steve    gmail  com
Rob      rob    gmail  com
Wes      NaN      NaN  NaN
```

更多 pandas 字符串方法请参见表 7-5。

#### 表 7-5. 部分向量化字符串方法列表

| 方法 | 描述 |
|---|---|
| `cat` | 逐元素连接字符串，可指定分隔符 |
| `contains` | 返回布尔数组，表示每个字符串是否包含模式/正则表达式 |
| `count` | 计算模式出现的次数 |
| `extract` | 使用带组的正则表达式从字符串 Series 中提取一个或多个字符串；结果将是一个 DataFrame，每个组对应一列 |
| `endswith` | 等同于对每个元素执行 `x.endswith(pattern)` |
| `startswith` | 等同于对每个元素执行 `x.startswith(pattern)` |
| `findall` | 计算每个字符串中模式/正则表达式所有出现的列表 |
| `get` | 索引每个元素（检索第 *i* 个元素） |
| `isalnum` | 等同于内置的 `str.isalnum` |
| `isalpha` | 等同于内置的 `str.isalpha` |
| `isdecimal` | 等同于内置的 `str.isdecimal` |
| `isdigit` | 等同于内置的 `str.isdigit` |
| `islower` | 等同于内置的 `str.islower` |
| `isnumeric` | 等同于内置的 `str.isnumeric` |
| `isupper` | 等同于内置的 `str.isupper` |
| `join` | 使用传入的分隔符连接 Series 中每个元素的字符串 |
| `len` | 计算每个字符串的长度 |
| `lower`, `upper` | 转换大小写；等同于对每个元素执行 `x.lower()` 或 `x.upper()` |
| `match` | 对每个元素使用传入的正则表达式执行 `re.match`，返回 `True` 或 `False` 表示是否匹配。 |
| `extract` | 通过索引从每个字符串中提取捕获的组元素（如果有） |
| `pad` | 在字符串的左侧、右侧或两侧添加空白 |
| `center` | 等同于 `pad(side='both')` |
| `repeat` | 重复值（例如，`s.str.repeat(3)` 等同于对每个字符串执行 `x * 3`） |
| `replace` | 将模式/正则表达式的出现替换为其他字符串 |
| `slice` | 切片 Series 中的每个字符串 |
| `split` | 根据分隔符或正则表达式分割字符串 |
| `strip` | 修剪两侧的空白，包括换行符 |
| `rstrip` | 修剪右侧的空白 |
| `lstrip` | 修剪左侧的空白 |

## 7.4 结论

有效的数据准备可以显著提高生产力，使你能够花更多时间分析数据，而减少准备数据的时间。我们在本章中探讨了许多工具，但这里的介绍绝非全面。在下一章中，我们将探讨 pandas 的连接和分组功能。

# 第 8 章. 数据整理：连接、合并与重塑

> ### 给早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 8 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 arufino@oreilly.com。

在许多应用中，数据可能分布在多个文件或数据库中，或者以不方便分析的形式排列。本章重点介绍帮助组合、连接和重新排列数据的工具。

首先，我介绍了 pandas 中的 *层次化索引* 概念，它在一些操作中被广泛使用。然后我深入探讨了具体的数据操作。你可以在 [第 14 章](Chapter 14) 中看到这些工具的各种应用用法。

## 8.1 层次化索引

*层次化索引* 是 pandas 的一个重要特性，它允许你在轴上拥有多个（两个或更多）索引 *级别*。另一种思考方式是，它提供了一种以低维形式处理高维数据的方法。让我们从一个简单的例子开始：创建一个以列表（或数组）列表作为索引的 Series：

```
In [11]: data = pd.Series(np.random.uniform(size=9),
    ...:                 index=[['a', 'a', 'a', 'b', 'b', 'c', 'c', 'd', 'd'],
    ...:                        [1, 2, 3, 1, 3, 1, 2, 2, 3]])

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

你看到的是一个以 MultiIndex 作为索引的 Series 的美化视图。索引显示中的“间隙”意味着“使用正上方的标签”：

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

对于层次化索引的对象，可以进行所谓的部分索引，使你能够简洁地选择数据的子集：

```
In [14]: data['b']
Out[14]:
1    0.204560
3    0.567725
dtype: float64

In [15]: data['b':'c']
Out[15]:
b  1    0.204560
   3    0.567725
c  1    0.595545
   2    0.964515
dtype: float64

In [16]: data.loc[['b', 'd']]
Out[16]:
b  1    0.204560
   3    0.567725
d  2    0.653177
   3    0.748907
dtype: float64
```

甚至可以从“内部”级别进行选择。这里我选择第二个索引级别中值为“2”的所有值：

```
In [17]: data.loc[:, 2]
Out[17]:
a    0.316376
c    0.964515
```

## 层级索引在重塑数据和基于分组的操作（如构建数据透视表）中扮演着重要角色。例如，你可以使用`unstack`方法将此数据重新排列为DataFrame：

```
In [18]: data.unstack()
Out[18]:
          1         2         3
a  0.929616  0.316376  0.183919
b  0.204560       NaN  0.567725
c  0.595545  0.964515       NaN
d       NaN  0.653177  0.748907
```

`unstack`的逆操作是`stack`：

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

本章稍后将更详细地探讨`stack`和`unstack`。

对于DataFrame，任意一个轴都可以拥有层级索引：

```
In [20]: frame = pd.DataFrame(np.arange(12).reshape((4, 3)),
   ....:                     index=[['a', 'a', 'b', 'b'], [1, 2, 1, 2]],
   ....:                     columns=[['Ohio', 'Ohio', 'Colorado'],
   ....:                             ['Green', 'Red', 'Green']])

In [21]: frame
Out[21]:
          Ohio       Colorado
          Green Red     Green
a 1          0   1          2
  2          3   4          5
b 1          6   7          8
  2          9  10         11
```

层级可以有名称（字符串或任何Python对象）。如果设置了名称，它们将显示在控制台输出中：

```
In [22]: frame.index.names = ['key1', 'key2']

In [23]: frame.columns.names = ['state', 'color']

In [24]: frame
Out[24]:
state      Ohio    Colorado
color     Green Red     Green
key1 key2
a    1         0   1         2
     2         3   4         5
b    1         6   7         8
     2         9  10        11
```

> **注意**
> 请注意，索引名称'state'和'color'不是行标签（frame.index值）的一部分。

通过部分列索引，你同样可以选择列组：

```
In [25]: frame['Ohio']
Out[25]:
color     Green Red
key1 key2
a    1         0   1
     2         3   4
b    1         6   7
     2         9  10
```

MultiIndex可以单独创建然后重复使用；前面DataFrame中带有层级名称的列可以这样创建：

```
pd.MultiIndex.from_arrays([['Ohio', 'Ohio', 'Colorado'],
                          ['Green', 'Red', 'Green']],
                         names=['state', 'color'])
```

### 重新排列和排序层级

有时你可能需要重新排列轴上层级的顺序，或者根据某个特定层级的值对数据进行排序。`swaplevel`接受两个层级编号或名称，并返回一个层级互换后的新对象（但数据本身不变）：

```
In [26]: frame.swaplevel('key1', 'key2')
Out[26]:
state      Ohio    Colorado
color     Green Red     Green
key2 key1
1    a         0   1         2
2    a         3   4         5
1    b         6   7         8
2    b         9  10        11
```

另一方面，`sort_index`仅使用单个层级的值对数据进行排序。在交换层级时，通常也会使用`sort_index`，以便结果按指定层级进行字典序排序：

```
In [27]: frame.sort_index(level=1)
Out[27]:
state       Ohio        Colorado
color       Green Red     Green
key1 key2
a    1           0   1       2
b    1           6   7       8
a    2           3   4       5
b    2           9   10      11

In [28]: frame.swaplevel(0, 1).sort_index(level=0)
Out[28]:
state       Ohio        Colorado
color       Green Red     Green
key2 key1
1    a           0   1       2
     b           6   7       8
2    a           3   4       5
     b           9   10      11
```

> **注意**
> 如果索引从最外层开始就是字典序排序的——即调用`sort_index(level=0)`或`sort_index()`的结果，那么在层级索引对象上进行数据选择的性能会好得多。

### 按层级汇总统计

DataFrame和Series上的许多描述性和汇总统计方法都有一个`level`选项，你可以在其中指定要按哪个轴上的哪个层级进行聚合。考虑上面的DataFrame；我们可以按行或列的层级进行聚合，如下所示：

```
In [29]: frame.groupby(level='key2').sum()
Out[29]:
state   Ohio        Colorado
color   Green Red     Green
key2
1           6   8       10
2           12  14      16

In [30]: frame.groupby(level='color', axis=1).sum()
Out[30]:
color       Green   Red
key1 key2
a    1           2       1
     2           8       4
b    1          14       7
     2          20      10
```

在内部，这利用了pandas的groupby机制，本书稍后将更详细地讨论。

### 使用DataFrame的列进行索引

希望使用DataFrame中的一列或多列作为行索引是很常见的；或者，你可能希望将行索引移入DataFrame的列中。这是一个示例DataFrame：

```
In [31]: frame = pd.DataFrame({'a': range(7), 'b': range(7, 0, -1),
    ....:                     'c': ['one', 'one', 'one', 'two', 'two',
    ....:                          'two', 'two'],
    ....:                     'd': [0, 1, 2, 0, 1, 2, 3]})

In [32]: frame
Out[32]:
   a  b    c  d
0  0  7  one  0
1  1  6  one  1
2  2  5  one  2
3  3  4  two  0
4  4  3  two  1
5  5  2  two  2
6  6  1  two  3
```

DataFrame的`set_index`函数将使用其一列或多列作为索引来创建一个新的DataFrame：

```
In [33]: frame2 = frame.set_index(['c', 'd'])

In [34]: frame2
Out[34]:
        a  b
c   d
one 0   0  7
    1   1  6
    2   2  5
two 0   3  4
    1   4  3
    2   5  2
    3   6  1
```

默认情况下，这些列会从DataFrame中移除，但你可以通过向`set_index`传递`drop=False`来保留它们：

```
In [35]: frame.set_index(['c', 'd'], drop=False)
Out[35]:
        a  b     c  d
c   d
one 0   0  7  one  0
    1   1  6  one  1
    2   2  5  one  2
two 0   3  4  two  0
    1   4  3  two  1
    2   5  2  two  2
    3   6  1  two  3
```

另一方面，`reset_index`执行与`set_index`相反的操作；层级索引级别被移入列中：

```
In [36]: frame2.reset_index()
Out[36]:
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

pandas对象中包含的数据可以通过多种方式组合在一起：

- `pandas.merge`根据一个或多个键连接DataFrame中的行。这对于SQL或其他关系数据库的用户来说很熟悉，因为它实现了数据库的*连接*操作。
- `pandas.concat`沿一个轴连接或“堆叠”对象。
- `combine_first`实例方法可以将重叠的数据拼接在一起，用另一个对象的值填充一个对象中的缺失值。
- `pandas.merge_asof`允许你在DataFrame对象之间进行基于时间序列的“窗口”连接。这将在第11章中更详细地讨论。

我将逐一介绍这些方法并给出许多示例。它们将在本书其余部分的示例中被使用。

### 数据库风格的DataFrame连接

*合并*或*连接*操作通过使用一个或多个*键*链接行来组合数据集。这些操作在关系数据库（例如基于SQL的）中尤为重要。pandas中的`merge`函数是在你的数据上使用这些算法的主要入口点。

让我们从一个简单的例子开始：

```
In [37]: df1 = pd.DataFrame({'key': ['b', 'b', 'a', 'c', 'a', 'a', 'b'],
       ...:                    'data1': range(7)})

In [38]: df2 = pd.DataFrame({'key': ['a', 'b', 'd'],
       ...:                    'data2': range(3)})

In [39]: df1
Out[39]:
  key  data1
0   b      0
1   b      1
2   a      2
3   c      3
4   a      4
5   a      5
6   b      6

In [40]: df2
Out[40]:
  key  data2
0   a      0
1   b      1
2   d      2
```

这是一个*多对一*连接的例子；`df1`中的数据有多行标记为`a`和`b`，而`df2`中`key`列的每个值只有一行。使用这些对象调用`merge`，我们得到：

```
In [41]: pd.merge(df1, df2)
Out[41]:
  key  data1  data2
0   b      0      1
1   b      1      1
2   b      6      1
3   a      2      0
4   a      4      0
5   a      5      0
```

注意我没有指定要连接哪一列。如果未指定该信息，`merge`会使用重叠的列名作为键。不过，显式指定是一个好习惯：

```
In [42]: pd.merge(df1, df2, on='key')
Out[42]:
  key  data1  data2
0   b      0      1
1   b      1      1
2   b      6      1
3   a      2      0
4   a      4      0
5   a      5      0
```

如果每个对象中的列名不同，可以分别指定它们：

```
In [43]: df3 = pd.DataFrame({'lkey': ['b', 'b', 'a', 'c', 'a', 'a', 'b'],
       ...:                    'data1': range(7)})

In [44]: df4 = pd.DataFrame({'rkey': ['a', 'b', 'd'],
       ...:                    'data2': range(3)})

In [45]: pd.merge(df3, df4, left_on='lkey', right_on='rkey')
Out[45]:
  lkey  data1 rkey  data2
0    b      0    b      1
1    b      1    b      1
2    b      6    b      1
3    a      2    a      0
4    a      4    a      0
5    a      5    a      0
```

你可能会注意到，结果中缺少了'c'和'd'的值以及相关数据。默认情况下，`merge`执行的是'内连接'；结果中的键是两个表中都存在的交集，即公共集合。其他可能的选项是'left'、'right'和'outer'。外连接取键的并集，结合了应用左连接和右连接的效果：

```
In [46]: pd.merge(df1, df2, how='outer')
Out[46]:
  key  data1  data2
0   b    0.0    1.0
1   b    1.0    1.0
2   b    6.0    1.0
3   a    2.0    0.0
4   a    4.0    0.0
5   a    5.0    0.0
6   c    3.0    NaN
7   d    NaN    2.0
```

有关`how`选项的摘要，请参见表8-1。

表8-1. how参数的不同连接类型

| 选项 | 行为 |
| :--- | :--- |
| how='inner' | 仅使用在两个表中都观察到的键组合 |
| how='left' | 使用在左表中找到的所有键组合 |
| how='right' | 使用在右表中找到的所有键组合 |
| how='outer' | 使用在两个表中观察到的所有键组合 |

多对多合并会形成匹配键的笛卡尔积。以下是一个示例：

```
In [47]: df1 = pd.DataFrame({'key': ['b', 'b', 'a', 'c', 'a', 'b'],
       ....:                    'data1': range(6)})

In [48]: df2 = pd.DataFrame({'key': ['a', 'b', 'a', 'b', 'd'],
       ....:                    'data2': range(5)})
```

```
In [49]: df1
Out[49]:
  key  data1
0   b      0
1   b      1
2   a      2
3   c      3
4   a      4
5   b      5
```

```
In [50]: df2
Out[50]:
  key  data2
0   a      0
1   b      1
2   a      2
3   b      3
4   d      4
```

```
In [51]: pd.merge(df1, df2, on='key', how='left')
Out[51]:
   key  data1  data2
0    b      0    1.0
1    b      0    3.0
2    b      1    1.0
3    b      1    3.0
4    a      2    0.0
5    a      2    2.0
6    c      3    NaN
7    a      4    0.0
8    a      4    2.0
9    b      5    1.0
10   b      5    3.0
```

由于左DataFrame中有三行'b'，右DataFrame中有两行'b'，因此结果中有六行'b'。连接方法只影响结果中出现的不同键值：

```
In [52]: pd.merge(df1, df2, how='inner')
Out[52]:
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
In [53]: left = pd.DataFrame({'key1': ['foo', 'foo', 'bar'],
       ...:                     'key2': ['one', 'two', 'one'],
       ...:                     'lval': [1, 2, 3]})

In [54]: right = pd.DataFrame({'key1': ['foo', 'foo', 'bar', 'bar'],
       ...:                     'key2': ['one', 'one', 'one', 'two'],
       ...:                     'rval': [4, 5, 6, 7]})

In [55]: pd.merge(left, right, on=['key1', 'key2'], how='outer')
Out[55]:
  key1 key2  lval  rval
0  foo  one   1.0   4.0
1  foo  one   1.0   5.0
2  foo  two   2.0   NaN
3  bar  one   3.0   6.0
4  bar  two   NaN   7.0
```

要确定哪些键组合将出现在结果中，取决于合并方法的选择，可以将多个键视为形成一个元组数组，用作单个连接键。

> **注意**

当按列连接列时，传递的DataFrame对象上的索引将被丢弃。

合并操作中需要考虑的最后一个问题是重叠列名的处理。虽然你可以手动处理重叠（参见前面关于重命名轴标签的部分），但`merge`有一个`suffixes`选项，用于指定要附加到左右DataFrame对象中重叠名称的字符串：

```
In [56]: pd.merge(left, right, on='key1')
Out[56]:
  key1 key2_x  lval key2_y  rval
0  foo    one     1    one     4
1  foo    one     1    one     5
2  foo    two     2    one     4
3  foo    two     2    one     5
4  bar    one     3    one     6
5  bar    one     3    two     7

In [57]: pd.merge(left, right, on='key1', suffixes=('_left', '_right'))
Out[57]:
  key1 key2_left  lval key2_right  rval
0  foo       one     1        one     4
1  foo       one     1        one     5
2  foo       two     2        one     4
3  foo       two     2        one     5
4  bar       one     3        one     6
5  bar       one     3        two     7
```

有关merge的参数参考，请参见表8-2。使用DataFrame的行索引进行连接是下一节的主题。

#### 表8-2. merge函数参数

| 参数 | 描述 |
| :--- | :--- |
| left | 要在左侧合并的DataFrame。 |
| right | 要在右侧合并的DataFrame。 |
| how | 'inner'、'outer'、'left'或'right'之一；默认为'inner'。 |
| on | 要连接的列名。必须在两个DataFrame对象中都找到。如果未指定且未给出其他连接键，将使用left和right中列名的交集作为连接键。 |
| left_on | 左DataFrame中要用作连接键的列。可以是单个列名或列名列表。 |
| right_on | 类似于left_on，但用于左DataFrame。 |
| left_index | 使用左DataFrame的行索引作为其连接键（如果是MultiIndex，则为多个键）。 |
| right_index | 类似于left_index。 |
| sort | 按连接键对合并后的数据进行字典序排序；默认为True（在某些情况下禁用以在大数据集上获得更好的性能）。 |
| suffixes | 在列名重叠时附加的字符串值元组；默认为('_x', '_y')（例如，如果两个DataFrame对象中都有'data'，则在结果中将显示为'data_x'和'data_y'）。 |
| copy | 如果为False，在某些特殊情况下避免将数据复制到结果数据结构中；默认情况下总是复制。 |
| validate | 验证合并是否为指定类型，是一对一、一对多还是多对多。有关选项的完整详细信息，请参见文档字符串。 |
| indicator | 添加一个特殊列_merge，指示每行的来源；值将为'left_only'、'right_only'或'both'，具体取决于每行连接数据的来源。 |

#### 按索引合并

在某些情况下，DataFrame中的合并键将在其索引（行标签）中找到。在这种情况下，你可以传递`left_index=True`或`right_index=True`（或两者）来指示应使用索引作为合并键：

```
In [58]: left1 = pd.DataFrame({'key': ['a', 'b', 'a', 'a', 'b', 'c'],
       ...:                     'value': range(6)})

In [59]: right1 = pd.DataFrame({'group_val': [3.5, 7]}, index=['a', 'b'])

In [60]: left1
Out[60]: 
  key  value
0   a      0
1   b      1
2   a      2
3   a      3
4   b      4
5   c      5

In [61]: right1
Out[61]: 
   group_val
a        3.5
b        7.0

In [62]: pd.merge(left1, right1, left_on='key', right_index=True)
Out[62]: 
  key  value  group_val
0   a      0        3.5
2   a      2        3.5
3   a      3        3.5
1   b      1        7.0
4   b      4        7.0
```

由于默认的合并方法是连接键的交集，你可以改用外连接来形成它们的并集：

```
In [63]: pd.merge(left1, right1, left_on='key', right_index=True, how='outer')
Out[63]: 
  key  value  group_val
0   a      0        3.5
2   a      2        3.5
3   a      3        3.5
1   b      1        7.0
4   b      4        7.0
5   c      5        NaN
```

对于层次化索引的数据，情况更为复杂，因为按索引连接相当于多键合并：

```
In [64]: lefth = pd.DataFrame({'key1': ['Ohio', 'Ohio', 'Ohio',
    ....:                                'Nevada', 'Nevada'],
    ....:                       'key2': [2000, 2001, 2002, 2001, 2002],
    ....:                       'data': np.arange(5.)})
```

```
In [65]: righth = pd.DataFrame(np.arange(12).reshape((6, 2)),
    ....:                       index=[['Nevada', 'Nevada', 'Ohio', 'Ohio',
    ....:                              'Ohio', 'Ohio'],
    ....:                             [2001, 2000, 2000, 2000, 2001, 2002]],
    ....:                       columns=['event1', 'event2'])
```

```
In [66]: lefth
Out[66]: 
      key1  key2  data
0     Ohio  2000   0.0
1     Ohio  2001   1.0
2     Ohio  2002   2.0
3   Nevada  2001   3.0
4   Nevada  2002   4.0
```

```
In [67]: righth
Out[67]: 
             event1  event2
Nevada 2001       0       1
       2000       2       3
Ohio   2000       4       5
       2000       6       7
       2001       8       9
       2002      10      11
```

在这种情况下，你必须将多个列指定为列表进行合并（注意使用how='outer'时对重复索引值的处理）：

```
In [68]: pd.merge(lefth, righth, left_on=['key1', 'key2'], right_index=True)
Out[68]: 
      key1  key2  data  event1  event2
0     Ohio  2000   0.0       4       5
0     Ohio  2000   0.0       6       7
1     Ohio  2001   1.0       8       9
2     Ohio  2002   2.0      10      11
3   Nevada  2001   3.0       0       1
```

```
In [69]: pd.merge(lefth, righth, left_on=['key1', 'key2'],
    ....:          right_index=True, how='outer')
Out[69]: 
      key1  key2  data  event1  event2
0     Ohio  2000   0.0     4.0     5.0
0     Ohio  2000   0.0     6.0     7.0
1     Ohio  2001   1.0     8.0     9.0
2     Ohio  2002   2.0    10.0    11.0
3   Nevada  2001   3.0     0.0     1.0
4   Nevada  2002   4.0     NaN     NaN
4   Nevada  2000   NaN     2.0     3.0
```

也可以使用合并双方的索引：

In [70]: left2 = pd.DataFrame([[1., 2.], [3., 4.], [5., 6.]],
   ....:                     index=['a', 'c', 'e'],
   ....:                     columns=['Ohio', 'Nevada'])

In [71]: right2 = pd.DataFrame([[7., 8.], [9., 10.], [11., 12.], [13, 14]],
   ....:                      index=['b', 'c', 'd', 'e'],
   ....:                      columns=['Missouri', 'Alabama'])

In [72]: left2
Out[72]: 
      Ohio  Nevada
a      1.0     2.0
c      3.0     4.0
e      5.0     6.0

In [73]: right2
Out[73]: 
      Missouri  Alabama
b          7.0      8.0
c          9.0     10.0
d         11.0     12.0
e         13.0     14.0

In [74]: pd.merge(left2, right2, how='outer', left_index=True, right_index=True)
Out[74]: 
      Ohio  Nevada  Missouri  Alabama
a      1.0     2.0       NaN      NaN
b      NaN     NaN       7.0      8.0
c      3.0     4.0       9.0     10.0
d      NaN     NaN      11.0     12.0
e      5.0     6.0      13.0     14.0

DataFrame 有一个 `join` 实例方法，可以简化基于索引的合并。它也可以用来合并多个具有相同或相似索引但列不重叠的 DataFrame 对象。在前面的例子中，我们本可以这样写：

In [75]: left2.join(right2, how='outer')
Out[75]: 
      Ohio  Nevada  Missouri  Alabama
a      1.0     2.0       NaN      NaN
b      NaN     NaN       7.0      8.0
c      3.0     4.0       9.0     10.0
d      NaN     NaN      11.0     12.0
e      5.0     6.0      13.0     14.0

与 `pandas.merge` 相比，DataFrame 的 `join` 方法在连接键上执行左连接，完全保留左侧 DataFrame 的行索引。它还支持将传入 DataFrame 的索引连接到调用 DataFrame 的某一列上：

In [76]: left1.join(right1, on='key')
Out[76]: 
   key  value  group_val
0    a      0        3.5
1    b      1        7.0
2    a      2        3.5
3    a      3        3.5
4    b      4        7.0
5    c      5        NaN

你可以将此方法理解为将数据“连接”到调用其 `join` 方法的对象中。

最后，对于简单的索引对索引合并，你可以将 DataFrame 列表传递给 `join`，作为使用下一节将介绍的更通用的 `concat` 函数的替代方案：

In [77]: another = pd.DataFrame([[7., 8.], [9., 10.], [11., 12.], [16., 17.]],
   ....:                     index=['a', 'c', 'e', 'f'],
   ....:                     columns=['New York', 'Oregon'])

In [78]: another
Out[78]:
   New York  Oregon
a       7.0     8.0
c       9.0    10.0
e      11.0    12.0
f      16.0    17.0

In [79]: left2.join([right2, another])
Out[79]:
   Ohio  Nevada  Missouri  Alabama  New York  Oregon
a   1.0     2.0       NaN      NaN       7.0     8.0
c   3.0     4.0       9.0     10.0       9.0    10.0
e   5.0     6.0      13.0     14.0      11.0    12.0

In [80]: left2.join([right2, another], how='outer')
Out[80]:
   Ohio  Nevada  Missouri  Alabama  New York  Oregon
a   1.0     2.0       NaN      NaN       7.0     8.0
c   3.0     4.0       9.0     10.0       9.0    10.0
e   5.0     6.0      13.0     14.0      11.0    12.0
b   NaN     NaN       7.0      8.0       NaN     NaN
d   NaN     NaN      11.0     12.0       NaN     NaN
f   NaN     NaN       NaN      NaN      16.0    17.0

### 沿轴连接

另一种数据组合操作通常被称为连接或堆叠。NumPy 的 `concatenate` 函数可以对 NumPy 数组执行此操作：

In [81]: arr = np.arange(12).reshape((3, 4))

In [82]: arr
Out[82]:
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

In [83]: np.concatenate([arr, arr], axis=1)
Out[83]:
array([[ 0,  1,  2,  3,  0,  1,  2,  3],
       [ 4,  5,  6,  7,  4,  5,  6,  7],
       [ 8,  9, 10, 11,  8,  9, 10, 11]])

在 pandas 对象（如 Series 和 DataFrame）的上下文中，带标签的轴使你能够进一步推广数组连接。特别是，你需要考虑一些额外的问题：

-   如果对象在其他轴上的索引不同，我们应该组合这些轴上的不同元素，还是只使用共同的值？
-   连接的数据块是否需要在结果对象中可识别？
-   “连接轴”是否包含需要保留的数据？在许多情况下，DataFrame 中的默认整数标签最好在连接时丢弃。

pandas 中的 `concat` 函数提供了一种一致的方式来解决这些问题。我将给出一些例子来说明它是如何工作的。假设我们有三个索引不重叠的 Series：

In [84]: s1 = pd.Series([0, 1], index=['a', 'b'])

In [85]: s2 = pd.Series([2, 3, 4], index=['c', 'd', 'e'])

In [86]: s3 = pd.Series([5, 6], index=['f', 'g'])

将这些对象放在一个列表中调用 `concat`，会将它们的值和索引粘合在一起：

In [87]: pd.concat([s1, s2, s3])
Out[87]:
a    0
b    1
c    2
d    3
e    4
f    5
g    6
dtype: int64

默认情况下，`concat` 沿 `axis=0` 工作，生成另一个 Series。如果你传递 `axis=1`，结果将是一个 DataFrame（`axis=1` 是列）：

In [88]: pd.concat([s1, s2, s3], axis=1)
Out[88]:
     0    1    2
a  0.0  NaN  NaN
b  1.0  NaN  NaN
c  NaN  2.0  NaN
d  NaN  3.0  NaN
e  NaN  4.0  NaN
f  NaN  NaN  5.0
g  NaN  NaN  6.0

在这种情况下，另一个轴上没有重叠，如你所见，这是索引的排序并集（“外连接”）。你可以通过传递 `join='inner'` 来改为取交集：

In [89]: s4 = pd.concat([s1, s3])

In [90]: s4
Out[90]:
a    0
b    1
f    5
g    6
dtype: int64

In [91]: pd.concat([s1, s4], axis=1)
Out[91]:
     0    1
a  0.0  0
b  1.0  1
f  NaN  5
g  NaN  6

In [92]: pd.concat([s1, s4], axis=1, join='inner')
Out[92]:
   0  1
a  0  0
b  1  1

在最后一个例子中，'f' 和 'g' 标签消失了，因为使用了 `join='inner'` 选项。

一个潜在的问题是，连接的部分在结果中无法识别。假设你想在连接轴上创建一个分层索引。为此，请使用 `keys` 参数：

In [93]: result = pd.concat([s1, s1, s3], keys=['one', 'two', 'three'])

In [94]: result
Out[94]:
one    a    0
       b    1
two    a    0
       b    1
three  f    5
       g    6
dtype: int64

In [95]: result.unstack()
Out[95]:
        a    b    f    g
one   0.0  1.0  NaN  NaN
two   0.0  1.0  NaN  NaN
three NaN  NaN  5.0  6.0

在沿 `axis=1` 组合 Series 的情况下，`keys` 成为 DataFrame 的列标题：

In [96]: pd.concat([s1, s2, s3], axis=1, keys=['one', 'two', 'three'])
Out[96]:
        one  two  three
a  0.0  NaN    NaN
b  1.0  NaN    NaN
c  NaN  2.0    NaN
d  NaN  3.0    NaN
e  NaN  4.0    NaN
f  NaN  NaN    5.0
g  NaN  NaN    6.0

同样的逻辑也适用于 DataFrame 对象：

In [97]: df1 = pd.DataFrame(np.arange(6).reshape(3, 2), index=['a', 'b', 'c'],
   ....:                     columns=['one', 'two'])

In [98]: df2 = pd.DataFrame(5 + np.arange(4).reshape(2, 2), index=['a', 'c'],
   ....:                     columns=['three', 'four'])

In [99]: df1
Out[99]:
   one  two
a    0    1
b    2    3
c    4    5

In [100]: df2
Out[100]:
   three  four
a      5      6
c      7      8

In [101]: pd.concat([df1, df2], axis=1, keys=['level1', 'level2'])
Out[101]:
        level1     level2
        one two three four
a         0   1   5.0   6.0
b         2   3   NaN   NaN
c         4   5   7.0   8.0

这里，`keys` 参数用于创建一个分层索引，其中第一级可用于标识每个连接的 DataFrame 对象。

如果你传递一个对象字典而不是列表，字典的键将用于 `keys` 选项：

In [102]: pd.concat({'level1': df1, 'level2': df2}, axis=1)
Out[102]:
level1    level2
one two three four
a   0   1   5.0   6.0
b   2   3   NaN   NaN
c   4   5   7.0   8.0

还有其他参数控制分层索引的创建方式（见表 8-3）。例如，我们可以用 `names` 参数为创建的轴级别命名：

In [103]: pd.concat([df1, df2], axis=1, keys=['level1', 'level2'],
     ...:            names=['upper', 'lower'])
Out[103]:
upper level1    level2
lower one two three four
a       0   1   5.0   6.0
b       2   3   NaN   NaN
c       4   5   7.0   8.0

最后一个考虑因素涉及行索引不包含任何相关数据的 DataFrame：

In [104]: df1 = pd.DataFrame(np.random.standard_normal((3, 4)),
     ...:                    columns=['a', 'b', 'c', 'd'])

In [105]: df2 = pd.DataFrame(np.random.standard_normal((2, 3)),
     ...:                    columns=['b', 'd', 'a'])

In [106]: df1
Out[106]:
          a         b         c         d
0  1.248804  0.774191 -0.319657 -0.624964
1  1.078814  0.544647  0.855588  1.343268
2 -0.267175  1.793095 -0.652929 -1.886837

In [107]: df2
Out[107]:
          b         d         a
0  1.059626  0.644448 -0.007799
1 -0.449204  2.448963  0.667226

在这种情况下，你可以传递 `ignore_index=True`：

In [108]: pd.concat([df1, df2], ignore_index=True)
Out[108]:
          a         b         c         d
0  1.248804  0.774191 -0.319657 -0.624964
1  1.078814  0.544647  0.855588  1.343268
2 -0.267175  1.793095 -0.652929 -1.886837
3 -0.007799  1.059626       NaN  0.644448
4  0.667226 -0.449204       NaN  2.448963

#### 表 8-3. concat 函数参数

| 参数 | 描述 |
| --- | --- |
| objs | 要连接的 pandas 对象的列表或字典；这是唯一必需的参数 |
| axis | 沿哪个轴连接；默认为 0（沿行） |
| join | 'inner' 或 'outer'（默认为 'outer'）；是沿其他轴取交集（inner）还是并集（outer） |
| keys | 与被连接对象关联的值，沿连接轴形成层次索引；可以是任意值的列表或数组、元组数组，或数组列表（如果 levels 中传入了多级数组） |
| levels | 如果传入了 keys，则用作层次索引级别或级别的特定索引 |
| names | 如果传入了 keys 和/或 levels，则为创建的层次级别命名 |
| verify_integrity | 检查连接对象中的新轴是否存在重复项，如果存在则引发异常；默认（False）允许重复项 |
| ignore_index | 不保留连接轴上的索引，而是生成一个新的 range(total_length) 索引 |

### 合并有重叠的数据

还有另一种数据组合情况，无法表示为合并或连接操作。你可能有两个数据集，其索引全部或部分重叠。作为一个启发性的例子，考虑 NumPy 的 `where` 函数，它执行数组导向的 if-else 表达式等效操作：

```
In [109]: a = pd.Series([np.nan, 2.5, 0.0, 3.5, 4.5, np.nan],
     ...:                index=['f', 'e', 'd', 'c', 'b', 'a'])

In [110]: b = pd.Series([0., np.nan, 2., np.nan, np.nan, 5.],
     ...:                index=['a', 'b', 'c', 'd', 'e', 'f'])

In [111]: a
Out[111]: 
f    NaN
e    2.5
d    0.0
c    3.5
b    4.5
a    NaN
dtype: float64

In [112]: b
Out[112]: 
a    0.0
b    NaN
c    2.0
d    NaN
e    NaN
f    5.0
dtype: float64
```

```
In [113]: np.where(pd.isna(a), b, a)
Out[113]: array([0. , 2.5, 0. , 3.5, 4.5, 5. ])
```

这里，每当 `a` 中的值为空时，就选择 `b` 中的值，否则选择 `a` 中的非空值。使用 `np.where` 不会检查索引标签是否对齐，因此如果你想按索引对齐值，请使用 Series 的 `combine_first` 方法：

```
In [114]: a.combine_first(b)
Out[114]:
a    0.0
b    4.5
c    3.5
d    0.0
e    2.5
f    5.0
dtype: float64
```

对于 DataFrame，`combine_first` 逐列执行相同的操作，因此你可以将其视为用你传入对象的数据“修补”调用对象中的缺失数据：

```
In [115]: df1 = pd.DataFrame({'a': [1., np.nan, 5., np.nan],
     ....:                    'b': [np.nan, 2., np.nan, 6.],
     ....:                    'c': range(2, 18, 4)})

In [116]: df2 = pd.DataFrame({'a': [5., 4., np.nan, 3., 7.],
     ....:                    'b': [np.nan, 3., 4., 6., 8.]})
```

```
In [117]: df1
Out[117]:
     a    b   c
0  1.0  NaN   2
1  NaN  2.0   6
2  5.0  NaN  10
3  NaN  6.0  14
```

```
In [118]: df2
Out[118]:
     a    b
0  5.0  NaN
1  4.0  3.0
2  NaN  4.0
3  3.0  6.0
4  7.0  8.0
```

```
In [119]: df1.combine_first(df2)
Out[119]:
      a    b     c
0   1.0  NaN   2.0
1   4.0  2.0   6.0
2   5.0  4.0  10.0
3   3.0  6.0  14.0
4   7.0  8.0   NaN
```

## 8.3 重塑和透视

有许多基本操作可用于重新排列表格数据。这些操作有时被称为*重塑*或*透视*操作。

### 使用层次索引进行重塑

层次索引提供了一种一致的方式来重新排列 DataFrame 中的数据。主要有两个操作：

*stack*

此操作将数据中的列“旋转”或透视到行中。

*unstack*

此操作将行透视到列中。

我将通过一系列示例来说明这些操作。考虑一个具有字符串数组作为行和列索引的小 DataFrame：

```
In [120]: data = pd.DataFrame(np.arange(6).reshape((2, 3)),
     ...:                     index=pd.Index(['Ohio', 'Colorado'],
     ...:                                    name='state'),
     ...:                     columns=pd.Index(['one', 'two', 'three'],
     ...:                                    name='number'))

In [121]: data
Out[121]: 
number     one  two  three
state                  
Ohio          0    1      2
Colorado      3    4      5
```

对此数据使用 `stack` 方法会将列透视到行中，生成一个 Series：

```
In [122]: result = data.stack()

In [123]: result
Out[123]:
state    number
Ohio     one      0
         two      1
         three    2
Colorado one      3
         two      4
         three    5
dtype: int64
```

从一个具有层次索引的 Series，你可以使用 unstack 将数据重新排列回 DataFrame：

```
In [124]: result.unstack()
Out[124]:
number   one  two  three
state
Ohio       0    1      2
Colorado   3    4      5
```

默认情况下，最内层的级别被取消堆叠（`stack` 也是如此）。你可以通过传递级别编号或名称来取消堆叠不同的级别：

```
In [125]: result.unstack(0)
Out[125]:
state    Ohio  Colorado
number
one        0         3
two        1         4
three      2         5

In [126]: result.unstack('state')
Out[126]:
state    Ohio  Colorado
number
one        0         3
two        1         4
three      2         5
```

如果级别中的所有值并非在每个子组中都存在，取消堆叠可能会引入缺失数据：

```
In [127]: s1 = pd.Series([0, 1, 2, 3], index=['a', 'b', 'c', 'd'])

In [128]: s2 = pd.Series([4, 5, 6], index=['c', 'd', 'e'])

In [129]: data2 = pd.concat([s1, s2], keys=['one', 'two'])

In [130]: data2
Out[130]:
one  a    0
     b    1
     c    2
     d    3
two  c    4
     d    5
     e    6
dtype: int64
```

堆叠默认会过滤掉缺失数据，因此该操作更容易逆转：

```
In [131]: data2.unstack()
Out[131]:
       a    b    c    d    e
one  0.0  1.0  2.0  3.0  NaN
two  NaN  NaN  4.0  5.0  6.0

In [132]: data2.unstack().stack()
Out[132]:
one  a    0.0
     b    1.0
     c    2.0
     d    3.0
two  c    4.0
     d    5.0
     e    6.0
dtype: float64

In [133]: data2.unstack().stack(dropna=False)
Out[133]:
one  a    0.0
     b    1.0
     c    2.0
     d    3.0
     e    NaN
two  a    NaN
     b    NaN
     c    4.0
     d    5.0
     e    6.0
dtype: float64
```

当你在 DataFrame 中取消堆叠时，被取消堆叠的级别会成为结果中的最低级别：

```
In [134]: df = pd.DataFrame({'left': result, 'right': result + 5},
       ...:                 columns=pd.Index(['left', 'right'], name='side'))

In [135]: df
Out[135]:
side          left  right
state    number
Ohio     one        0      5
         two        1      6
         three      2      7
Colorado one        3      8
         two        4      9
         three      5     10
```

```
In [136]: df.unstack('state')
Out[136]:
side      left         right
state  Ohio Colorado Ohio Colorado
number
one         0        3    5        8
two         1        4    6        9
three       2        5    7       10
```

与 `unstack` 类似，调用 `stack` 时我们可以指定要堆叠的轴的名称：

```
In [137]: df.unstack('state').stack('side')
Out[137]:
state         Colorado  Ohio
number side
one    left           3     0
       right          8     5
two    left           4     1
       right          9     6
three  left           5     2
       right         10     7
```

### 将“长”格式透视为“宽”格式

在数据库和 CSV 文件中存储多个时间序列的一种常见方式是所谓的*长*或*堆叠*格式。在这种格式中，单个值由表中的单行表示，而不是每行多个值。

让我们加载一些示例数据，并进行少量的时间序列处理和其他数据清理：

```
In [138]: data = pd.read_csv('examples/macrodata.csv')

In [139]: data.head()
Out[139]:
   year  quarter   realgdp  realcons  realinv  realgovt  realdpi    cpi     m1  tbilrate  unemp      pop  infl  realint
0  1959.0      1.0  2710.349  1707.4  286.898   470.045  1886.9  28.98  139.7      2.82    5.8  177.146  0.00     0.00
1  1959.0      2.0  2778.801  1733.7  310.859   481.301  1919.7  29.15  141.7      3.08    5.1  177.830  2.34     0.74
2  1959.0      3.0  2775.488  1751.8  289.226   491.260  1916.4  29.35  140.5      3.82    5.3  178.657  2.74     1.09
3  1959.0      4.0  2785.204  1753.7  299.356   484.052  1931.3  29.37  140.0      4.33    5.6  179.386  0.27     4.06
4  1960.0      1.0  2847.699  1770.5  331.722   462.199  1955.5  29.54  139.6      3.50    5.2  180.007  2.31     1.19
```

首先，我使用 `pandas.PeriodIndex`（包含一种时间间隔，第 11 章将更详细地讨论）来组合 `year` 和 `quarter` 列，将索引设置为由每个季度末的 `datetime` 值组成：

In [140]: periods = pd.PeriodIndex(year=data.pop('year'),
    .....:                     quarter=data.pop('quarter'),
    .....:                     name='date')

In [141]: data.index = periods.to_timestamp('D', 'end')

In [142]: data.head()
Out[142]:
                     realgdp  realcons  realinv  realgovt  realdpi  \
date                                                                
1959-03-31 23:59:59.999999999  2710.349  1707.4  286.898   470.045  1886.9   
1959-06-30 23:59:59.999999999  2778.801  1733.7  310.859   481.301  1919.7   
1959-09-30 23:59:59.999999999  2775.488  1751.8  289.226   491.260  1916.4   
1959-12-31 23:59:59.999999999  2785.204  1753.7  299.356   484.052  1931.3   
1960-03-31 23:59:59.999999999  2847.699  1770.5  331.722   462.199  1955.5   

                     cpi     m1  tbilrate  unemp        pop  infl  \
date                                                                
1959-03-31 23:59:59.999999999  28.98  139.7     2.82     5.8  177.146  0.00   
1959-06-30 23:59:59.999999999  29.15  141.7     3.08     5.1  177.830  2.34   
1959-09-30 23:59:59.999999999  29.35  140.5     3.82     5.3  178.657  2.74   
1959-12-31 23:59:59.999999999  29.37  140.0     4.33     5.6  179.386  0.27   
1960-03-31 23:59:59.999999999  29.54  139.6     3.50     5.2  180.007  2.31   

                     realint  
date                         
1959-03-31 23:59:59.999999999     0.00  
1959-06-30 23:59:59.999999999     0.74  
1959-09-30 23:59:59.999999999     1.09  
1959-12-31 23:59:59.999999999     4.06  
1960-03-31 23:59:59.999999999     1.19

然后，我选择一个列的子集，并将列索引命名为 `item`：

In [143]: data = data.reindex(columns=['realgdp', 'infl', 'unemp'])

In [144]: data.columns.name = 'item'

In [145]: data.head()
Out[145]:
item        realgdp  infl  unemp
date                              
1959-03-31 23:59:59.999999999  2710.349  0.00    5.8
1959-06-30 23:59:59.999999999  2778.801  2.34    5.1
1959-09-30 23:59:59.999999999  2775.488  2.74    5.3
1959-12-31 23:59:59.999999999  2785.204  0.27    5.6
1960-03-31 23:59:59.999999999  2847.699  2.31    5.2

最后，我使用 `stack` 进行重塑，用 `reset_index` 将新的索引级别转换为列，并最终将包含数据值的列命名为 `value`：

In [146]: ldata = data.stack().reset_index().rename(columns={0: 'value'})

现在，`ldata` 看起来像这样：

In [147]: ldata[:10]
Out[147]:
                     date       item    value
0  1959-03-31 23:59:59.999999999    realgdp  2710.349
1  1959-03-31 23:59:59.999999999       infl     0.000
2  1959-03-31 23:59:59.999999999      unemp     5.800
3  1959-06-30 23:59:59.999999999    realgdp  2778.801
4  1959-06-30 23:59:59.999999999       infl     2.340
5  1959-06-30 23:59:59.999999999      unemp     5.100
6  1959-09-30 23:59:59.999999999    realgdp  2775.488
7  1959-09-30 23:59:59.999999999       infl     2.740
8  1959-09-30 23:59:59.999999999      unemp     5.300
9  1959-12-31 23:59:59.999999999    realgdp  2785.204

在这种所谓的*长*格式中，表格中的每一行代表一个单独的观测值。

数据在关系型 SQL 数据库中经常以这种方式存储，因为固定的模式（列名和数据类型）允许 `item` 列中不同值的数量随着数据添加到表中而变化。在前面的例子中，`date` 和 `item` 通常会是主键（用关系型数据库的术语来说），既提供了关系完整性，也便于连接。在某些情况下，这种格式的数据可能更难处理；你可能更希望有一个 DataFrame，其中每个不同的 `item` 值对应一列，并由 `date` 列中的时间戳索引。DataFrame 的 `pivot` 方法正是执行这种转换：

In [148]: pivoted = ldata.pivot('date', 'item', 'value')

In [149]: pivoted
Out[149]:
item                            infl    realgdp  unemp
date                                                  
1959-03-31 23:59:59.999999999    0.00  2710.349    5.8
1959-06-30 23:59:59.999999999    2.34  2778.801    5.1
1959-09-30 23:59:59.999999999    2.74  2775.488    5.3
1959-12-31 23:59:59.999999999    0.27  2785.204    5.6
1960-03-31 23:59:59.999999999    2.31  2847.699    5.2
...                              ...        ...    ...
2008-09-30 23:59:59.999999999   -3.16  13324.600    6.0
2008-12-31 23:59:59.999999999   -8.79  13141.920    6.9
2009-03-31 23:59:59.999999999    0.94  12925.410    8.1
2009-06-30 23:59:59.999999999    3.37  12901.504    9.2
2009-09-30 23:59:59.999999999    3.56  12990.341    9.6
[203 rows x 3 columns]

传递的前两个值分别是要用作行索引和列索引的列，最后是一个可选的值列，用于填充 DataFrame。假设你有两个值列想要同时进行重塑：

In [150]: ldata['value2'] = np.random.standard_normal(len(ldata))

In [151]: ldata[:10]
Out[151]:
                     date       item     value    value2
0 1959-03-31 23:59:59.999999999  realgdp  2710.349  0.802926
1 1959-03-31 23:59:59.999999999     infl     0.000  0.575721
2 1959-03-31 23:59:59.999999999    unemp     5.800  1.381918
3 1959-06-30 23:59:59.999999999  realgdp  2778.801  0.000992
4 1959-06-30 23:59:59.999999999     infl     2.340 -0.143492
5 1959-06-30 23:59:59.999999999    unemp     5.100 -0.206282
6 1959-09-30 23:59:59.999999999  realgdp  2775.488 -0.222392
7 1959-09-30 23:59:59.999999999     infl     2.740 -1.682403
8 1959-09-30 23:59:59.999999999    unemp     5.300  1.811659
9 1959-12-31 23:59:59.999999999  realgdp  2785.204 -0.351305

通过省略最后一个参数，你会得到一个具有层次化列的 DataFrame：

In [152]: pivoted = ldata.pivot('date', 'item')

In [153]: pivoted[:5]
Out[153]:
                              value                          value2  \
item                          infl   realgdp unemp        infl   realgdp   
date                                                                  
1959-03-31 23:59:59.999999999  0.00  2710.349   5.8    0.575721  0.802926   
1959-06-30 23:59:59.999999999  2.34  2778.801   5.1   -0.143492  0.000992   
1959-09-30 23:59:59.999999999  2.74  2775.488   5.3   -1.682403 -0.222392   
1959-12-31 23:59:59.999999999  0.27  2785.204   5.6    0.128317 -0.351305   
1960-03-31 23:59:59.999999999  2.31  2847.699   5.2   -0.615939  0.498327   

item                          unemp  
date                               
1959-03-31 23:59:59.999999999  1.381918  
1959-06-30 23:59:59.999999999 -0.206282  
1959-09-30 23:59:59.999999999  1.811659  
1959-12-31 23:59:59.999999999 -1.313554  
1960-03-31 23:59:59.999999999  0.174072  

In [154]: pivoted['value'][:5]
Out[154]:
item                          infl   realgdp  unemp
date                                              
1959-03-31 23:59:59.999999999  0.00  2710.349    5.8
1959-06-30 23:59:59.999999999  2.34  2778.801    5.1
1959-09-30 23:59:59.999999999  2.74  2775.488    5.3
1959-12-31 23:59:59.999999999  0.27  2785.204    5.6
1960-03-31 23:59:59.999999999  2.31  2847.699    5.2

请注意，`pivot` 等同于使用 `set_index` 创建层次化索引，然后调用 `unstack`：

In [155]: unstacked = ldata.set_index(['date', 'item']).unstack('item')

In [156]: unstacked[:7]
Out[156]:
                              value                          value2  \
item                          infl   realgdp unemp        infl   realgdp   
date                                                                  
1959-03-31 23:59:59.999999999  0.00  2710.349   5.8    0.575721  0.802926   
1959-06-30 23:59:59.999999999  2.34  2778.801   5.1   -0.143492  0.000992   
1959-09-30 23:59:59.999999999  2.74  2775.488   5.3   -1.682403 -0.222392   
1959-12-31 23:59:59.999999999  0.27  2785.204   5.6    0.128317 -0.351305   
1960-03-31 23:59:59.999999999  2.31  2847.699   5.2   -0.615939  0.498327   

item                          unemp  
date                               
1959-03-31 23:59:59.999999999  1.381918  
1959-06-30 23:59:59.999999999 -0.206282  
1959-09-30 23:59:59.999999999  1.811659  
1959-12-31 23:59:59.999999999 -1.313554  
1960-03-31 23:59:59.999999999  0.174072

### 将“宽”格式转换为“长”格式

DataFrame 的 `pivot` 操作有一个逆操作，即 `pandas.melt`。它不是将一列转换为新 DataFrame 中的多列，而是将多列合并为一列，生成一个比输入更“长”的 DataFrame。让我们看一个例子：

```
In [158]: df = pd.DataFrame({'key': ['foo', 'bar', 'baz'],
     ...:                    'A': [1, 2, 3],
     ...:                    'B': [4, 5, 6],
     ...:                    'C': [7, 8, 9]})

In [159]: df
Out[159]: 
   key  A  B  C
0  foo  1  4  7
1  bar  2  5  8
2  baz  3  6  9
```

'key' 列可能是一个分组标识符，其他列是数据值。使用 `pandas.melt` 时，我们必须指明哪些列（如果有的话）是分组标识符。这里我们使用 'key' 作为唯一的分组标识符：

```
In [160]: melted = pd.melt(df, ['key'])

In [161]: melted
Out[161]: 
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

```
In [162]: reshaped = melted.pivot('key', 'variable', 'value')

In [163]: reshaped
Out[163]:
variable  A  B  C
key
bar       2  5  8
baz       3  6  9
foo       1  4  7
```

由于 `pivot` 的结果会从用作行标签的列创建一个索引，我们可能希望使用 `reset_index` 将数据移回列中：

```
In [164]: reshaped.reset_index()
Out[164]:
variable  key  A  B  C
0         bar  2  5  8
1         baz  3  6  9
2         foo  1  4  7
```

你也可以指定一个列的子集作为值列：

```
In [165]: pd.melt(df, id_vars=['key'], value_vars=['A', 'B'])
Out[165]:
  key variable  value
0  foo        A      1
1  bar        A      2
2  baz        A      3
3  foo        B      4
4  bar        B      5
5  baz        B      6
```

`pandas.melt` 也可以在没有任何分组标识符的情况下使用：

```
In [166]: pd.melt(df, value_vars=['A', 'B', 'C'])
Out[166]:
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
```

```
In [167]: pd.melt(df, value_vars=['key', 'A', 'B'])
Out[167]:
  variable value
0      key   foo
1      key   bar
2      key   baz
3         A     1
4         A     2
5         A     3
6         B     4
7         B     5
8         B     6
```

## 8.4 结论

现在你已经掌握了一些 pandas 数据导入、清洗和重组的基础知识，我们准备开始使用 matplotlib 进行数据可视化。在本书后面讨论更高级的分析时，我们将再次探讨 pandas 的其他领域。

# 第9章 绘图与可视化

> ### 给早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式——作者未经编辑的原始内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

这将是最终书籍的第9章。请注意，GitHub 仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的内容，请通过 arufino@oreilly.com 联系编辑。

制作信息丰富的可视化（有时称为*图表*）是数据分析中最重要的任务之一。它可能是探索过程的一部分——例如，帮助识别异常值或所需的数据转换，或者作为生成模型想法的一种方式。对于其他人来说，为网络构建交互式可视化可能是最终目标。Python 有许多用于制作静态或动态可视化的附加库，但我将主要关注 [matplotlib](https://matplotlib.org/) 以及基于它构建的库。

matplotlib 是一个桌面绘图包，旨在创建适合出版的图表和图形。该项目由 John Hunter 于 2002 年启动，旨在 Python 中实现类似 MATLAB 的绘图接口。matplotlib 和 IPython 社区合作简化了从 IPython shell（现在是 Jupyter notebook）进行交互式绘图。matplotlib 支持所有操作系统上的各种 GUI 后端，此外还可以将可视化导出到所有常见的矢量和光栅图形格式（PDF、SVG、JPG、PNG、BMP、GIF 等）。除了少数图表外，本书中几乎所有的图形都是使用 matplotlib 制作的。

随着时间的推移，matplotlib 衍生出许多用于数据可视化的附加工具包，这些工具包使用 matplotlib 作为底层绘图。其中之一是 seaborn，我们将在本章后面探讨它。

遵循本章代码示例的最简单方法是在 Jupyter notebook 中使用交互式绘图。要设置此功能，请在 Jupyter notebook 中执行以下语句：

```
%matplotlib notebook
```

> 注意
自本书第一版于 2012 年出版以来，许多新的数据可视化库已经创建，其中一些（如 Bokeh 和 Altair）利用现代 Web 技术创建与 Jupyter notebook 集成良好的交互式可视化。我决定在本书中坚持使用 matplotlib 来教授基础知识，而不是使用多种可视化工具，特别是因为 pandas 与 matplotlib 有良好的集成。你可以将本章的原理应用于学习如何使用其他可视化库。

## 9.1 matplotlib API 简介

使用 matplotlib，我们遵循以下导入约定：

```
In [13]: import matplotlib.pyplot as plt
```

在 Jupyter 中运行 `%matplotlib notebook`（或在 IPython 中简单运行 `%matplotlib`）之后，我们可以尝试创建一个简单的绘图。如果一切设置正确，应该会出现如图 9-1 所示的折线图：

```
In [14]: import numpy as np

In [15]: data = np.arange(10)

In [16]: data
Out[16]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

```
In [17]: plt.plot(data)
```

![](img/e0aed924a7c8ad029619b83820f6e774_370_0.png)

图 9-1. 简单的折线图

虽然像 seaborn 和 pandas 内置绘图函数这样的库会处理许多绘图的常规细节，但如果你希望超越函数提供的选项来自定义它们，你需要了解一些 matplotlib API。

> **注意**

本书没有足够的篇幅全面介绍 matplotlib 功能的广度和深度。它应该足以教你入门并运行。matplotlib 画廊和文档是学习高级功能的最佳资源。

### 图形和子图

matplotlib 中的绘图位于 `Figure` 对象内。你可以使用 `plt.figure` 创建一个新图形：

```
In [18]: fig = plt.figure()
```

在 IPython 中，如果你首先运行 `%matplotlib` 来设置 matplotlib 集成，将出现一个空的绘图窗口，但在 Jupyter 中，在我们使用更多命令之前不会显示任何内容。`plt.figure` 有许多选项；值得注意的是，`figsize` 将确保图形在保存到磁盘时具有特定的大小和纵横比。

你不能用一个空白图形创建绘图。你必须使用 `add_subplot` 创建一个或多个子图：

```
In [19]: ax1 = fig.add_subplot(2, 2, 1)
```

这意味着图形应该是 2 × 2（因此总共最多四个绘图），我们选择四个子图中的第一个（从 1 开始编号）。如果你创建接下来的两个子图，你将得到一个如图 9-2 所示的可视化：

```
In [20]: ax2 = fig.add_subplot(2, 2, 2)
```

### 调整子图周围的间距

默认情况下，matplotlib 会在子图外部和子图之间保留一定的填充和间距。这些间距都是相对于绘图的高度和宽度来指定的，因此，如果你通过编程方式或使用 GUI 窗口手动调整绘图大小，绘图会动态地调整自身。你可以使用 `Figure` 对象的 `subplots_adjust` 方法来更改间距，该方法也可作为顶层函数使用：

```
subplots_adjust(left=None, bottom=None, right=None, top=None,
                wspace=None, hspace=None)
```

`wspace` 和 `hspace` 分别控制用于子图之间间距的图形宽度和图形高度的百分比。这里有一个小例子，我将间距一直缩小到零（参见图 9-5）：

```
fig, axes = plt.subplots(2, 2, sharex=True, sharey=True)
for i in range(2):
    for j in range(2):
        axes[i, j].hist(np.random.standard_normal(500), bins=50,
                       color='k', alpha=0.5)
plt.subplots_adjust(wspace=0, hspace=0)
```

![](img/e0aed924a7c8ad029619b83820f6e774_379_0.png)

图 9-5. 没有子图间距的数据可视化

你可能会注意到坐标轴标签重叠了。matplotlib 不会检查标签是否重叠，因此在这种情况下，你需要通过指定明确的刻度位置和刻度标签来自己修复标签（我们将在接下来的部分中介绍如何操作）。

### 颜色、标记和线型

Matplotlib 的主要 `plot` 函数接受 x 和 y 坐标的数组，以及一个可选的字符串缩写来指示颜色和线型。例如，要绘制 x 对 y 的绿色虚线图，你可以执行：

```
ax.plot(x, y, 'g--')
```

这种在字符串中同时指定颜色和线型的方式是为了方便；实际上，如果你是通过编程方式创建绘图，你可能更愿意不必拼接字符串来创建具有所需样式的绘图。同样的绘图也可以更明确地表示为：

```
ax.plot(x, y, linestyle='--', color='g')
```

有许多颜色缩写用于常用颜色，但你可以通过指定其十六进制代码（例如，'#CECECE'）来使用光谱上的任何颜色。你可以通过查看 `plot` 的文档字符串来查看完整的线型列表（在 IPython 或 Jupyter 中使用 `plot?`）。

折线图还可以有 *标记* 来突出显示实际的数据点。由于 matplotlib 创建的是连续的折线图，在点之间进行插值，因此有时可能不清楚点的位置。标记可以是样式字符串的一部分，该字符串必须包含颜色，后跟标记类型和线型（参见图 9-6）：

```
In [32]: from numpy.random import randn

In [33]: plt.plot(randn(30).cumsum(), 'ko--')
```

![](img/e0aed924a7c8ad029619b83820f6e774_381_0.png)

图 9-6. 带标记的折线图

这也可以更明确地写成：

```
plot(randn(30).cumsum(), color='k', linestyle='dashed', marker='o')
```

对于折线图，你会注意到默认情况下后续点是线性插值的。这可以通过 `drawstyle` 选项来改变（图 9-7）：

```
In [35]: data = np.random.standard_normal(30).cumsum()

In [36]: plt.plot(data, 'k--', label='Default')
Out[36]: [<matplotlib.lines.Line2D at 0x7f863ffd0ac0>]

In [37]: plt.plot(data, 'k-', drawstyle='steps-post', label='steps-post')
Out[37]: [<matplotlib.lines.Line2D at 0x7f863ffd0910>]

In [38]: plt.legend(loc='best')
```

![](img/e0aed924a7c8ad029619b83820f6e774_383_0.png)

图 9-7. 具有不同 drawstyle 选项的折线图

当你运行这个时，你可能会注意到像 `<matplotlib.lines.Line2D at ...>` 这样的输出。matplotlib 返回引用刚刚添加的绘图子组件的对象。很多时候你可以安全地忽略这个输出。这里，由于我们向 `plot` 传递了 `label` 参数，我们能够使用 `plt.legend` 创建图例来标识每条线。

> **注意**

无论你在绘制数据时是否传递了 `label` 选项，你都必须调用 `plt.legend`（或者如果你有坐标轴的引用，则调用 `ax.legend`）来创建图例。

### 刻度、标签和图例

对于大多数类型的绘图装饰，有两种主要方法：使用过程式的 `pyplot` 接口（即 `matplotlib.pyplot`）和更面向对象的原生 matplotlib API。

`pyplot` 接口是为交互式使用而设计的，包含像 `xlim`、`xticks` 和 `xticklabels` 这样的方法。它们分别控制绘图范围、刻度位置和刻度标签。它们可以通过两种方式使用：

- 不带参数调用返回当前参数值（例如，`plt.xlim()` 返回当前 x 轴绘图范围）
- 带参数调用设置参数值（例如，`plt.xlim([0, 10])`，将 x 轴范围设置为 0 到 10）

所有这些方法都作用于活动或最近创建的 `AxesSubplot`。它们每一个都对应于子图对象本身的两个方法；以 `xlim` 为例，它们是 `ax.get_xlim` 和 `ax.set_xlim`。为了明确起见（例如在处理多个子图时），我个人更喜欢使用子图实例方法，但你当然可以使用你觉得更方便的任何一种。

### 设置标题、坐标轴标签、刻度和刻度标签

为了说明如何自定义坐标轴，我将创建一个简单的图形和随机游走的绘图（参见图 9-8）：

### 添加图例

图例是识别图中元素的另一个关键要素。添加图例有几种方法。最简单的方法是在添加图的每个部分时传递`label`参数：

```python
In [46]: from numpy.random import randn

In [47]: fig = plt.figure(); ax = fig.add_subplot(1, 1, 1)

In [48]: ax.plot(randn(1000).cumsum(), 'k', label='one')
Out[48]: [<matplotlib.lines.Line2D at 0x7f863febc460>]

In [49]: ax.plot(randn(1000).cumsum(), 'k--', label='two')
Out[49]: [<matplotlib.lines.Line2D at 0x7f863febc670>]

In [50]: ax.plot(randn(1000).cumsum(), 'k.', label='three')
Out[50]: [<matplotlib.lines.Line2D at 0x7f863febc9d0>]
```

完成此操作后，你可以调用`ax.legend()`或`plt.legend()`来自动创建图例。生成的图如图9-10所示：

```python
In [51]: ax.legend(loc='best')
```

![](img/e0aed924a7c8ad029619b83820f6e774_390_0.png)

图9-10. 包含三条线和图例的简单图表

`legend`方法的`loc`参数还有其他几个选项。更多信息请参阅文档字符串（使用`ax.legend?`）。

`loc`参数告诉matplotlib将图例放置在何处。如果你不挑剔，'best'是一个不错的选择，因为它会选择最不碍事的位置。要从图例中排除一个或多个元素，可以不传递标签或传递`label='_nolegend_'`。

### 在子图上添加注解和绘图

除了标准的绘图类型，你可能希望绘制自己的图表注解，这些注解可以由文本、箭头或其他形状组成。你可以使用`text`、`arrow`和`annotate`函数来添加注解和文本。`text`函数在给定的坐标(x, y)处绘制文本，并可选择自定义样式：

```python
ax.text(x, y, 'Hello world!',
        family='monospace', fontsize=10)
```

注解可以绘制文本和箭头，并进行适当的排列。例如，让我们绘制自2007年以来的标准普尔500指数收盘价（来自雅虎财经），并用2008-2009年金融危机中的一些重要日期进行注解。你可以在Jupyter notebook的一个单元格中轻松重现此代码示例。结果如图9-11所示：

```python
from datetime import datetime

fig = plt.figure()
ax = fig.add_subplot(1, 1, 1)

data = pd.read_csv('examples/spx.csv', index_col=0,
                   parse_dates=True)
spx = data['SPX']

spx.plot(ax=ax, style='k-')

crisis_data = [
    (datetime(2007, 10, 11), 'Peak of bull market'),
    (datetime(2008, 3, 12), 'Bear Stearns Fails'),
    (datetime(2008, 9, 15), 'Lehman Bankruptcy')
]

for date, label in crisis_data:
    ax.annotate(label, xy=(date, spx.asof(date) + 75),
                xytext=(date, spx.asof(date) + 225),
                arrowprops=dict(facecolor='black', headwidth=4,
                                width=2, headlength=4),
                horizontalalignment='left',
                verticalalignment='top')

# Zoom in on 2007-2010
ax.set_xlim(['1/1/2007', '1/1/2011'])
ax.set_ylim([600, 1800])

ax.set_title('Important dates in the 2008-2009 financial crisis')
```

![](img/e0aed924a7c8ad029619b83820f6e774_393_0.png)

图9-11. 2008-2009年金融危机中的重要日期

此图有几个要点需要强调：`ax.annotate`方法可以在指定的x和y坐标处绘制标签。我们使用`set_xlim`和`set_ylim`方法手动设置图表的起始和结束边界，而不是使用matplotlib的默认值。最后，`ax.set_title`为图表添加主标题。

更多注解示例，请参阅在线matplotlib图库。

绘制形状需要更加小心。matplotlib有表示许多常见形状的对象，称为*patches*。其中一些，如`Rectangle`和`Circle`，可以在`matplotlib.pyplot`中找到，但完整的集合位于`matplotlib.patches`中。

要向图表添加形状，你需要创建patch对象，并通过将patch传递给`ax.add_patch`将其添加到子图`ax`中（见图9-12）：

```python
fig = plt.figure()
ax = fig.add_subplot(1, 1, 1)

rect = plt.Rectangle((0.2, 0.75), 0.4, 0.15, color='k',
                      alpha=0.3)
circ = plt.Circle((0.7, 0.2), 0.15, color='b', alpha=0.3)
pgon = plt.Polygon([[0.15, 0.15], [0.35, 0.4], [0.2, 0.6]],
                    color='g', alpha=0.5)

ax.add_patch(rect)
ax.add_patch(circ)
ax.add_patch(pgon)
```

![](img/e0aed924a7c8ad029619b83820f6e774_395_0.png)

图9-12. 由三个不同patch组成的数据可视化

如果你查看许多熟悉图表类型的实现，你会发现它们都是由patches组装而成的。

### 将图表保存到文件

你可以使用`plt.savefig`将当前活动的图表保存到文件。此方法等同于图表对象的`savefig`实例方法。例如，要保存图表的SVG版本，你只需输入：

```python
plt.savefig('figpath.svg')
```

文件类型从文件扩展名推断。因此，如果你使用`.pdf`，你将得到一个PDF。我经常使用几个重要的选项来发布图形：`dpi`控制每英寸点数（分辨率），`bbox_inches`可以裁剪实际图表周围的空白。要获得与PNG相同的图表，且图表周围空白最小，分辨率为400 DPI，你可以这样做：

```python
plt.savefig('figpath.png', dpi=400, bbox_inches='tight')
```

`savefig`不必写入磁盘；它也可以写入任何类文件对象，例如`BytesIO`：

```python
from io import BytesIO
buffer = BytesIO()
plt.savefig(buffer)
plot_data = buffer.getvalue()
```

有关`savefig`的其他一些选项，请参见表9-2。完整列表请参阅IPython或Jupyter中的文档字符串。

#### 表9-2. Figure.savefig的一些选项

| 参数 | 描述 |
| :--- | :--- |
| fname | 包含文件路径的字符串或Python类文件对象。图表格式从文件扩展名推断（例如，.pdf对应PDF，.png对应PNG） |
| dpi | 图表分辨率，单位为每英寸点数；默认为100，但可以配置 |
| facecolor, edgecolor | 子图外部图表背景的颜色；默认为'w'（白色） |
| format | 要使用的显式文件格式（'png'、'pdf'、'svg'、'ps'、'eps'等） |
| bbox_inches | 要保存的图表部分；如果传递'tight'，将尝试裁剪图表周围的空白 |

### matplotlib配置

matplotlib的默认配置方案和默认值主要针对准备出版图表。幸运的是，几乎所有默认行为都可以通过全局参数进行自定义，这些参数控制图表大小、子图间距、颜色、字体大小、网格样式等。从Python程序化修改配置的一种方法是使用`rc`方法；例如，要将全局默认图表大小设置为10 × 10，你可以输入：

```python
plt.rc('figure', figsize=(10, 10))
```

`rc`的第一个参数是你希望自定义的组件，例如'figure'、'axes'、'xtick'、'ytick'、'grid'、'legend'或其他许多组件。之后可以跟一系列指示新参数的关键字参数。在程序中记录选项的一种便捷方式是使用字典：

font_options = {'family' : 'monospace',
                'weight' : 'bold',
                'size'   : 8}
plt.rc('font', **font_options)

若要进行更广泛的自定义并查看所有选项的列表，matplotlib 在 *matplotlib/mpl-data* 目录中附带了一个配置文件 *matplotlibrc*。如果你自定义此文件并将其放置在主目录中，命名为 *.matplotlibrc*，那么每次使用 matplotlib 时它都会被加载。

正如我们将在下一节看到的，seaborn 包有几个内置的绘图主题或*样式*，它们在内部使用 matplotlib 的配置系统。

## 9.2 使用 pandas 和 seaborn 进行绘图

matplotlib 可能是一个相当底层的工具。你需要从其基础组件组装一个绘图：数据显示（即绘图类型：折线图、条形图、箱线图、散点图、等高线图等）、图例、标题、刻度标签和其他注释。

在 pandas 中，我们可能有多列数据，以及行和列标签。pandas 本身具有内置方法，可以简化从 DataFrame 和 Series 对象创建可视化。另一个库是 seaborn，一个建立在 matplotlib 之上的高级统计图形库。Seaborn 简化了许多常见可视化类型的创建。

> **提示**

导入 seaborn 会修改默认的 matplotlib 颜色方案和绘图样式，以提高可读性和美观性。即使你不使用 seaborn API，你可能也更喜欢导入 seaborn，作为改善一般 matplotlib 绘图视觉美感的简单方法。

### 折线图

Series 和 DataFrame 各有一个 `plot` 属性，用于制作一些基本的绘图类型。默认情况下，`plot()` 绘制折线图（见图 9-13）：

```python
In [62]: s = pd.Series(np.random.standard_normal(10).cumsum(),
   ....:                 index=np.arange(0, 100, 10))

In [63]: s.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_400_0.png)

图 9-13. 简单的 Series 绘图

Series 对象的索引被传递给 matplotlib 以绘制在 x 轴上，尽管你可以通过传递 `use_index=False` 来禁用此功能。x 轴刻度和限制可以通过 `xticks` 和 `xlim` 选项进行调整，y 轴则分别通过 `yticks` 和 `ylim` 进行调整。有关 `plot` 选项的完整列表，请参见表 9-3。我将在本节中对其中一些进行评论，其余的留给你去探索。

大多数 pandas 的绘图方法接受一个可选的 `ax` 参数，该参数可以是一个 matplotlib 子图对象。这使你可以在网格布局中更灵活地放置子图。

DataFrame 的 `plot` 方法将其每一列绘制为同一子图上的不同线条，并自动生成图例（见图 9-14）：

```python
In [64]: df = pd.DataFrame(np.random.standard_normal((10, 4)).cumsum(0),
   ....:                    columns=['A', 'B', 'C', 'D'],
   ....:                    index=np.arange(0, 100, 10))

In [65]: df.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_402_0.png)

图 9-14. 简单的 DataFrame 绘图

`plot` 属性包含一个用于不同绘图类型的“家族”方法。例如，`df.plot()` 等同于 `df.plot.line()`。我们接下来将探索其中一些方法。

> **注意**

传递给 `plot` 的额外关键字参数会传递给相应的 matplotlib 绘图函数，因此你可以通过学习更多关于 matplotlib API 的知识来进一步自定义这些绘图。

#### 表 9-3. Series.plot 方法参数

| 参数 | 描述 |
| :--- | :--- |
| `label` | 绘图图例的标签 |
| `ax` | 要绘制的 matplotlib 子图对象；如果未传递，则使用活动的 matplotlib 子图 |
| `style` | 样式字符串，如 `'ko--'`，传递给 matplotlib |
| `alpha` | 绘图填充不透明度（从 0 到 1） |
| `kind` | 可以是 `'area'`、`'bar'`、`'barh'`、`'density'`、`'hist'`、`'kde'`、`'line'`、`'pie'` |
| `figsize` | 要创建的图形对象的大小 |
| `logx` | 传递 `True` 以在 x 轴上进行对数缩放。传递 `'sym'` 以进行对称对数，允许负值。 |
| `logy` | 传递 `True` 以在 y 轴上进行对数缩放。传递 `'sym'` 以进行对称对数，允许负值。 |
| `title` | 用于绘图的标题 |
| `use_index` | 使用对象索引作为刻度标签 |
| `rot` | 刻度标签的旋转角度（0 到 360） |
| `xticks` | 用于 x 轴刻度的值 |
| `yticks` | 用于 y 轴刻度的值 |
| `xlim` | x 轴限制（例如，`[0, 10]`） |
| `ylim` | y 轴限制 |
| `grid` | 显示轴网格（默认开启） |

DataFrame 有许多选项，允许在处理列时具有一定的灵活性；例如，是将它们全部绘制在同一子图上，还是创建单独的子图。有关这些内容的更多信息，请参见表 9-4。

#### 表 9-4. DataFrame 特定的绘图参数

| 参数 | 描述 |
| :--- | :--- |
| subplots | 在单独的子图中绘制每个 DataFrame 列 |
| sharex | 如果 subplots=True，则共享相同的 x 轴，链接刻度和限制 |
| sharey | 如果 subplots=True，则共享相同的 y 轴 |
| figsize | 要创建的图形大小，作为元组 |
| title | 绘图标题，作为字符串 |
| legend | 添加子图图例（默认为 True） |
| sort_columns | 按字母顺序绘制列；默认使用现有列顺序 |

> **注意**
关于时间序列绘图，请参见第 11 章。

### 条形图

`plot.bar()` 和 `plot.barh()` 分别绘制垂直和水平条形图。在这种情况下，Series 或 DataFrame 索引将用作 x（条形图）或 y（水平条形图）刻度（见图 9-15）：

```python
In [66]: fig, axes = plt.subplots(2, 1)

In [67]: data = pd.Series(np.random.uniform(size=16),
   ....:                  index=list('abcdefghijklmnop'))

In [68]: data.plot.bar(ax=axes[0], color='k', alpha=0.7)
Out[68]: <AxesSubplot:>

In [69]: data.plot.barh(ax=axes[1], color='k', alpha=0.7)
```

![](img/e0aed924a7c8ad029619b83820f6e774_406_0.png)

图 9-15. 水平和垂直条形图

选项 `color='k'` 和 `alpha=0.7` 将绘图颜色设置为黑色，并在填充上使用部分透明度。

对于 DataFrame，条形图将每行中的值分组在一起，形成并排的条形组，每个值对应一个条形。见图 9-16：

```python
In [71]: df = pd.DataFrame(np.random.uniform(size=(6, 4)),
   ....:                    index=['one', 'two', 'three', 'four',
   ....:                           'five', 'six'],
   ....:                    columns=pd.Index(['A', 'B', 'C', 'D'],
   ....:                                   name='Genus'))

In [72]: df
Out[72]: 
Genus          A         B         C         D
one     0.370670  0.602792  0.229159  0.486744
two     0.420082  0.571653  0.049024  0.880592
three   0.814568  0.277160  0.880316  0.431326
four    0.374020  0.899420  0.460304  0.100843
five    0.433270  0.125107  0.494675  0.961825
six     0.601648  0.478576  0.205690  0.560547

In [73]: df.plot.bar()
```

![](img/e0aed924a7c8ad029619b83820f6e774_408_0.png)

图 9-16. DataFrame 条形图

请注意，DataFrame 列上的名称“Genus”用于为图例添加标题。
我们通过传递 `stacked=True` 从 DataFrame 创建堆叠条形图，导致每行中的值堆叠在一起（见图 9-17）：

```python
In [75]: df.plot.barh(stacked=True, alpha=0.5)
```

![](img/e0aed924a7c8ad029619b83820f6e774_410_0.png)

图 9-17. DataFrame 堆叠条形图

> **注意**

条形图的一个有用技巧是使用 `value_counts` 可视化 Series 的值频率：`s.value_counts().plot.bar()`。

让我们看一个关于餐厅小费的示例数据集，假设我们想制作一个堆叠条形图，显示每天每个聚会规模的数据点百分比。我使用 `read_csv` 加载数据，并按天和聚会规模进行交叉制表：

```python
In [77]: tips = pd.read_csv('examples/tips.csv')

In [78]: tips.head()
Out[78]:
   total_bill   tip smoker  day    time  size
0       16.99  1.01     No  Sun  Dinner     2
1       10.34  1.66     No  Sun  Dinner     3
2       21.01  3.50     No  Sun  Dinner     3
3       23.68  3.31     No  Sun  Dinner     2
4       24.59  3.61     No  Sun  Dinner     4

In [79]: party_counts = pd.crosstab(tips['day'], tips['size'])

In [80]: party_counts
Out[80]:
size   1   2   3   4  5  6
day                       
Fri    1  16   1   1  0  0
Sat    2  53  18  13  1  0
Sun    0  39  15  18  3  1
Thur   1  48   4   5  1  3

# 没有太多 1 人和 6 人的聚会
In [81]: party_counts = party_counts.loc[:, 2:5]
```

然后，进行归一化，使每行总和为 1 并绘制图表（见图 9-18）：

```python
# 归一化为总和为 1
In [82]: party_pcts = party_counts.div(party_counts.sum(1), axis=0)
```

In [83]: party_pct
Out[83]:
size        2         3         4         5
day
Fri  0.888889  0.055556  0.055556  0.000000
Sat  0.623529  0.211765  0.152941  0.011765
Sun  0.520000  0.200000  0.240000  0.040000
Thur 0.827586  0.068966  0.086207  0.017241

In [84]: party_pct.plot.bar()

![](img/e0aed924a7c8ad029619b83820f6e774_413_0.png)

图 9-18. 每天按规模划分的派对比例

因此，你可以看到在这个数据集中，派对规模在周末似乎有所增加。

对于需要在绘图前进行聚合或汇总的数据，使用 `seaborn` 包可以使事情变得简单得多。现在让我们用 seaborn 查看按天划分的小费百分比（结果图见图 9-19）：

```
In [86]: import seaborn as sns
```

```
In [87]: tips['tip_pct'] = tips['tip'] / (tips['total_bill'] - tips['tip'])
```

```
In [88]: tips.head()
Out[88]:
```

| total_bill | tip | smoker | day | time | size | tip_pct |
|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | No | Sun | Dinner | 2 | 0.063204 |
| 1 | 10.34 | 1.66 | No | Sun | Dinner | 3 | 0.191244 |
| 2 | 21.01 | 3.50 | No | Sun | Dinner | 3 | 0.199886 |
| 3 | 23.68 | 3.31 | No | Sun | Dinner | 2 | 0.162494 |
| 4 | 24.59 | 3.61 | No | Sun | Dinner | 4 | 0.172069 |

```
In [89]: sns.barplot(x='tip_pct', y='day', data=tips, orient='h')
```

![](img/e0aed924a7c8ad029619b83820f6e774_415_0.png)

图 9-19. 按天划分的小费百分比（带误差线）

seaborn 中的绘图函数接受一个 `data` 参数，该参数可以是一个 pandas DataFrame。其他参数引用列名。因为 `day` 的每个值都有多个观测值，所以条形图显示的是 `tip_pct` 的平均值。条形图上绘制的黑线代表 95% 置信区间（这可以通过可选参数进行配置）。

`seaborn.barplot` 有一个 `hue` 选项，使我们能够按另一个分类值进行拆分（图 9-20）：

```
In [91]: sns.barplot(x='tip_pct', y='day', hue='time', data=tips, orient='h')
```

![](img/e0aed924a7c8ad029619b83820f6e774_417_0.png)

图 9-20. 按天和时间划分的小费百分比

请注意，seaborn 已自动更改了绘图的美学效果：默认调色板、绘图背景和网格线颜色。你可以使用 `seaborn.set` 在不同的绘图外观之间切换：

```
In [93]: sns.set(style="whitegrid")
```

由于本书的许多读者将无法看到彩色绘图，我将把默认调色板更改为灰度：

```
In [94]: sns.set_palette('Greys_r')
```

### 直方图和密度图

直方图是一种条形图，它提供了值频率的离散化显示。数据点被分成离散的、等间距的箱，并绘制每个箱中的数据点数量。使用之前的小费数据，我们可以使用 Series 上的 `plot.hist` 方法制作小费占总账单百分比的直方图（见图 9-21）：

```
In [96]: tips['tip_pct'].plot.hist(bins=50)
```

![](img/e0aed924a7c8ad029619b83820f6e774_419_0.png)

图 9-21. 小费百分比的直方图

一种相关的图类型是*密度图*，它通过计算可能生成观测数据的连续概率分布的估计值来形成。通常的过程是将此分布近似为“核”的混合——即更简单的分布，如正态分布。因此，密度图也称为核密度估计（KDE）图。使用 `plot.kde` 可以使用传统的正态混合估计制作密度图（见图 9-22）：

```
In [98]: tips['tip_pct'].plot.density()
```

![](img/e0aed924a7c8ad029619b83820f6e774_421_0.png)

图 9-22. 小费百分比的密度图

Seaborn 通过其 `histplot` 方法使直方图和密度图变得更加容易，该方法可以同时绘制直方图和连续密度估计。例如，考虑一个由两个不同标准正态分布的抽样组成的双峰分布（见图 9-23）：

```
In [100]: comp1 = np.random.standard_normal(200)

In [101]: comp2 = 10 + 2 * np.random.standard_normal(200)

In [102]: values = pd.Series(np.concatenate([comp1, comp2]))

In [103]: sns.histplot(values, bins=100, color='k')
```

![](img/e0aed924a7c8ad029619b83820f6e774_423_0.png)

图 9-23. 正态混合的归一化直方图（带密度估计）

### 散点图或点图

点图或散点图可以是检查两个一维数据序列之间关系的有用方式。例如，这里我们从 statsmodels 项目加载 `macrodata` 数据集，选择几个变量，然后计算对数差分：

```
In [104]: macro = pd.read_csv('examples/macrodata.csv')

In [105]: data = macro[['cpi', 'm1', 'tbilrate', 'unemp']]

In [106]: trans_data = np.log(data).diff().dropna()

In [107]: trans_data[-5:]
Out[107]:
          cpi        m1  tbilrate     unemp
198 -0.007904  0.045361 -0.396881  0.105361
199 -0.021979  0.066753 -2.277267  0.139762
200  0.002340  0.010286  0.606136  0.160343
201  0.008419  0.037461 -0.200671  0.127339
202  0.008894  0.012202 -0.405465  0.042560
```

然后我们可以使用 seaborn 的 `regplot` 方法，它绘制散点图并拟合线性回归线（见图 9-24）：

```
In [109]: sns.regplot(x='m1', y='unemp', data=trans_data)
Out[109]: <AxesSubplot:xlabel='m1', ylabel='unemp'>

In [110]: plt.title('Changes in log %s versus log %s' % ('m1', 'unemp'))
```

# log m1 与 log unemp 的变化

![](img/e0aed924a7c8ad029619b83820f6e774_425_0.png)

图 9-24. seaborn 回归/散点图

在探索性数据分析中，能够查看一组变量之间的所有散点图是很有帮助的；这被称为*成对*图或*散点图矩阵*。从头开始制作这样的图有点工作量，因此 seaborn 有一个方便的 `pairplot` 函数，它支持在对角线上放置每个变量的直方图或密度估计（结果图见图 9-25）：

```
In [111]: sns.pairplot(trans_data, diag_kind='kde', plot_kws={'alpha': 0.2})
```

![](img/e0aed924a7c8ad029619b83820f6e774_427_0.png)

图 9-25. statsmodels 宏观数据的成对图矩阵

你可能会注意到 `plot_kws` 参数。这使我们能够将配置选项传递给非对角线元素上的各个绘图调用。查看 `seaborn.pairplot` 文档字符串以获取更细粒度的配置选项。

### 分面网格和分类数据

对于具有额外分组维度的数据集怎么办？可视化具有许多分类变量的数据的一种方法是使用*分面网格*，这是一种二维布局的绘图，其中数据根据某个变量的不同值在每个轴上的绘图之间进行拆分。Seaborn 有一个有用的内置函数 `catplot`，它简化了制作许多按分类变量拆分的分面图（结果图见图 9-26）：

```
In [112]: sns.catplot(x='day', y='tip_pct', hue='time',
             col='smoker',
             kind='bar', data=tips[tips.tip_pct < 1])
```

![](img/e0aed924a7c8ad029619b83820f6e774_429_0.png)

图 9-26. 按天/时间/吸烟者划分的小费百分比

我们也可以通过为每个时间值添加一行来扩展分面网格，而不是在分面内按不同的条形颜色按“时间”分组（图 9-27）：

```
In [113]: sns.catplot(x='day', y='tip_pct', row='time',
    .....:                 col='smoker',
    .....:                 kind='bar', data=tips[tips.tip_pct < 1])
```

![](img/e0aed924a7c8ad029619b83820f6e774_431_0.png)

图 9-27. 按天划分的 tip_pct；按时间/吸烟者拆分

catplot 支持其他绘图类型，根据你要显示的内容可能很有用。例如，箱线图（显示中位数、四分位数和异常值）可以是一种有效的可视化类型（图 9-28）：

```
In [114]: sns.catplot(x='tip_pct', y='day', kind='box',
    .....:                data=tips[tips.tip_pct < 0.5])
```

## 9.3 其他 Python 可视化工具

与开源领域的普遍情况一样，Python 中创建图形的选项众多（多到无法一一列举）。自 2010 年以来，大量的开发精力集中在为网络发布创建交互式图形上。借助 Altair、Bokeh 和 Plotly 等工具，现在可以在 Python 中指定用于 Web 浏览器的动态交互式图形。

对于创建用于打印或网络的静态图形，我建议根据您的需求使用 matplotlib 以及基于 matplotlib 构建的库，如 pandas 和 seaborn。对于其他数据可视化需求，学习如何使用其他可用工具可能会很有用。我鼓励您探索这个生态系统，因为它在未来会持续发展和创新。

## 9.4 结论

本章的目标是让您初步了解使用 pandas、matplotlib 和 seaborn 进行一些基本的数据可视化。如果在您的工作中，可视化传达数据分析结果很重要，我鼓励您寻找资源以了解更多关于有效数据可视化的知识。这是一个活跃的研究领域，您可以利用网上和印刷形式提供的许多优秀学习资源进行实践。

在下一章中，我们将把注意力转向使用 pandas 进行数据聚合和分组操作。

# 第 10 章 数据聚合与分组操作

> **致早期读者的说明**

通过 Early Release 电子书，您可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，因此您可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 10 章。请注意，GitHub 仓库稍后将激活。

如果您对我们如何改进本书的内容和/或示例有意见，或者您在本章中发现缺失的材料，请联系编辑 arufino@oreilly.com。

对数据集进行分类并对每个组应用函数，无论是聚合还是转换，都可能是数据分析工作流程的关键组成部分。在加载、合并和准备数据集之后，您可能需要计算组统计信息，或者可能为了报告或可视化目的而创建*数据透视表*。pandas 提供了一个多功能的 `groupby` 接口，使您能够以自然的方式对数据集进行切片、切块和汇总。

关系数据库和 SQL（代表“结构化查询语言”）流行的一个原因是数据可以轻松地进行连接、过滤、转换和聚合。然而，像 SQL 这样的查询语言对可以执行的分组操作类型施加了某些限制。正如您将看到的，借助 Python 和 pandas 的表达能力，我们可以通过将它们表达为操作每个组关联数据的自定义 Python 函数来执行相当复杂的分组操作。在本章中，您将学习如何：

- 使用一个或多个键（以函数、数组或 DataFrame 列名的形式）将 pandas 对象拆分成多个部分
- 计算组摘要统计信息，如计数、均值或标准差，或用户定义的函数
- 应用组内转换或其他操作，如归一化、线性回归、排名或子集选择
- 计算数据透视表和交叉表
- 执行分位数分析和其他统计分组分析

> **注意**
时间序列数据基于时间的聚合是 `groupby` 的一个特殊用例，在本书中称为*重采样*，将在第 11 章中单独讨论。

## 10.1 如何思考分组操作

Hadley Wickham 是 R 编程语言许多流行包的作者，他创造了术语 *split-apply-combine* 来描述分组操作。在该过程的第一阶段，pandas 对象（无论是 Series、DataFrame 还是其他）中包含的数据根据您提供的一个或多个*键*被*拆分*成组。拆分是在对象的特定轴上执行的。例如，DataFrame 可以按其行（`axis=0`）或列（`axis=1`）进行分组。完成此操作后，将一个函数*应用*到每个组，产生一个新值。最后，所有这些函数应用的结果被*组合*成一个结果对象。结果对象的形式通常取决于对数据执行的操作。有关于简单分组聚合的示意图，请参见图 10-1。

每个分组键可以采用多种形式，并且键不必都是相同的类型：

- 一个与被分组轴长度相同的值列表或数组
- 一个指示 DataFrame 中列名的值
- 一个字典或 Series，给出被分组轴上的值与组名之间的对应关系
- 一个将在轴索引或索引中的各个标签上调用的函数

请注意，后三种方法是生成用于拆分对象的值数组的快捷方式。如果这一切看起来很抽象，请不要担心。在本章中，我将给出所有这些方法的许多示例。首先，这里有一个作为 DataFrame 的小型表格数据集：

```
In [12]: df = pd.DataFrame({'key1' : ['a', 'a', None, 'b', 'b', 'a', None],
   ....:                     'key2' : [1, 2, 1, 2, 1, None, 1],
   ....:                     'data1' : np.random.standard_normal(7),
   ....:                     'data2' : np.random.standard_normal(7)})

In [13]: df
Out[13]:
  key1  key2     data1     data2
0    a   1.0 -0.204708  0.281746
1    a   2.0  0.478943  0.769023
2  None   1.0 -0.519439  1.246435
3    b   2.0 -0.555730  1.007189
4    b   1.0  1.965781 -1.296221
5    a   NaN  1.393406  0.274992
6  None   1.0  0.092908  0.228913
```

假设您想使用 `key1` 的标签计算 `data1` 列的均值。有多种方法可以做到这一点。一种是访问 `data1` 并使用 `key1` 处的列（一个 Series）调用 `groupby`：

```
In [14]: grouped = df['data1'].groupby(df['key1'])

In [15]: grouped
Out[15]: <pandas.core.groupby.generic.SeriesGroupBy object at 0x7f5a6767a9e0>
```

这个 `grouped` 变量现在是一个特殊的“GroupBy”对象。除了关于分组键 `df['key1']` 的一些中间数据外，它实际上还没有计算任何东西。这个对象包含了将某些操作应用于每个组所需的所有信息。例如，要计算组均值，我们可以调用 GroupBy 的 `mean` 方法：

```
In [16]: grouped.mean()
Out[16]:
key1
a    0.555881
b    0.705025
Name: data1, dtype: float64
```

稍后，我将更详细地解释调用 `.mean()` 时发生的情况。这里重要的是，数据（一个 Series）已经通过在分组键上拆分数据进行了聚合，产生了一个新的 Series，现在由 `key1` 列中的唯一值索引。结果索引的名称是 'key1'，因为 DataFrame 列 `df['key1']` 有这个名称。

相反，如果我们传递多个数组作为一个列表，我们会得到不同的结果：

```
In [17]: means = df['data1'].groupby([df['key1'], df['key2']]).mean()

In [18]: means
Out[18]:
key1  key2
a     1.0    -0.204708
      2.0     0.478943
b     1.0     1.965781
      2.0    -0.555730
Name: data1, dtype: float64
```

这里我们使用两个键对数据进行了分组，结果 Series 现在具有一个由观察到的唯一键对组成的层次索引：

```
In [19]: means.unstack()
Out[19]:
key2          1.0         2.0
key1
a     -0.204708  0.478943
b      1.965781 -0.555730
```

在这个例子中，分组键都是 Series，尽管它们可以是任何正确长度的数组：

```
In [20]: states = np.array(['OH', 'CA', 'CA', 'OH', 'OH', 'CA', 'OH'])

In [21]: years = np.array([2005, 2005, 2006, 2005, 2006, 2005, 2006])

In [22]: df['data1'].groupby([states, years]).mean()
Out[22]:
CA  2005    0.936175
    2006   -0.519439
OH  2005   -0.380219
    2006    1.029344
Name: data1, dtype: float64
```

分组信息通常与要处理的数据位于同一个DataFrame中。在这种情况下，你可以将列名（无论是字符串、数字还是其他Python对象）作为分组键传递：

```
In [23]: df.groupby('key1').mean()
Out[23]:
      key2     data1     data2
key1                          
a      1.5  0.555881  0.441920
b      1.5  0.705025 -0.144516

In [24]: df.groupby(['key1', 'key2']).mean()
Out[24]:
              data1     data2
key1 key2                    
a    1.0  -0.204708  0.281746
     2.0   0.478943  0.769023
b    1.0   1.965781 -1.296221
     2.0  -0.555730  1.007189
```

你可能已经注意到，在第一个例子`df.groupby('key1').mean()`中，结果里没有`key2`列。因为`df['key2']`不是数值数据，它被称为*麻烦列*，因此会自动从结果中排除。默认情况下，所有数值列都会被聚合，不过你很快会看到，也可以筛选出子集。

无论使用`groupby`的目的是什么，一个普遍有用的GroupBy方法是`size`，它返回一个包含各组大小的Series：

```
In [25]: df.groupby(['key1', 'key2']).size()
Out[25]:
key1  key2
a     1.0     1
      2.0     1
b     1.0     1
      2.0     1
dtype: int64
```

请注意，默认情况下，分组键中的任何缺失值都会从结果中排除。可以通过向`groupby`传递`dropna=False`来禁用此行为：

```
In [26]: df.groupby('key1', dropna=False).size()
Out[26]:
key1
a      3
b      2
NaN    2
dtype: int64
```

```
In [27]: df.groupby(['key1', 'key2'], dropna=False).size()
Out[27]:
key1  key2
a     1.0     1
      2.0     1
      NaN     1
b     1.0     1
      2.0     1
NaN   1.0     2
dtype: int64
```

### 遍历各组

`groupby`返回的对象支持迭代，会生成一个包含组名和对应数据块的二元组序列。考虑以下例子：

```
In [28]: for name, group in df.groupby('key1'):
    ....:     print(name)
    ....:     print(group)
    ....:
a
  key1  key2    data1    data2
0    a   1.0 -0.204708  0.281746
1    a   2.0  0.478943  0.769023
5    a   NaN  1.393406  0.274992
b
  key1  key2    data1    data2
3    b   2.0 -0.555730  1.007189
4    b   1.0  1.965781 -1.296221
```

对于多个键的情况，元组中的第一个元素将是一个键值元组：

```
In [29]: for (k1, k2), group in df.groupby(['key1', 'key2']):
    ....:     print((k1, k2))
    ....:     print(group)
    ....:
('a', 1.0)
  key1  key2    data1    data2
0    a   1.0 -0.204708  0.281746
('a', 2.0)
  key1  key2    data1    data2
1    a   2.0  0.478943  0.769023
('b', 1.0)
  key1  key2    data1    data2
4    b   1.0  1.965781 -1.296221
('b', 2.0)
  key1  key2    data1    data2
3    b   2.0 -0.555730  1.007189
```

当然，你可以选择对这些数据块进行任何操作。一个可能有用的技巧是用一行代码将数据块计算成一个字典：

```
In [30]: pieces = dict(list(df.groupby('key1')))

In [31]: pieces['b']
Out[31]:
  key1  key2     data1     data2
3    b   2.0 -0.555730  1.007189
4    b   1.0  1.965781 -1.296221
```

默认情况下，`groupby`在`axis=0`上分组，但你也可以在其他任何轴上分组。例如，我们可以按`dtype`对示例`df`的列进行分组，如下所示：

```
In [32]: df.dtypes
Out[32]:
key1      object
key2     float64
data1    float64
data2    float64
dtype: object

In [33]: grouped = df.groupby(df.dtypes, axis=1)
```

我们可以这样打印出各组：

```
In [34]: for dtype, group in grouped:
    ....:     print(dtype)
    ....:     print(group)
    ....:
float64
   key2     data1     data2
0   1.0 -0.204708  0.281746
1   2.0  0.478943  0.769023
2   1.0 -0.519439  1.246435
3   2.0 -0.555730  1.007189
4   1.0  1.965781 -1.296221
5   NaN  1.393406  0.274992
6   1.0  0.092908  0.228913
object
  key1
0    a
1    a
2  None
3    b
4    b
5    a
6  None
```

### 选择列或列子集

使用列名或列名数组对由DataFrame创建的GroupBy对象进行索引，其效果是为聚合进行列子集选择。这意味着：

```
df.groupby('key1')['data1']
df.groupby('key1')[['data2']]
```

等同于：

```
df['data1'].groupby(df['key1'])
df[['data2']].groupby(df['key1'])
```

特别是对于大型数据集，可能只需要聚合少数几列。例如，在前面的数据集中，要仅计算`data2`列的均值并以DataFrame形式获取结果，我们可以这样写：

```
In [35]: df.groupby(['key1', 'key2'])[['data2']].mean()
Out[35]:
          data2
key1 key2      
a    1.0    0.281746
     2.0    0.769023
b    1.0   -1.296221
     2.0    1.007189
```

如果传递的是列表或数组，此索引操作返回的对象是分组的DataFrame；如果只传递单个列名作为标量，则返回分组的Series：

```
In [36]: s_grouped = df.groupby(['key1', 'key2'])['data2']

In [37]: s_grouped
Out[37]: <pandas.core.groupby.generic.SeriesGroupBy object at 0x7f5a66d00ee0>

In [38]: s_grouped.mean()
Out[38]:
key1 key2      
a    1.0    0.281746
     2.0    0.769023
b    1.0   -1.296221
     2.0    1.007189
Name: data2, dtype: float64
```

### 使用字典和Series进行分组

分组信息可能以数组以外的形式存在。让我们考虑另一个示例DataFrame：

```
In [39]: people = pd.DataFrame(np.random.standard_normal((5, 5)),
   ....:                     columns=['a', 'b', 'c', 'd', 'e'],
   ....:                     index=['Joe', 'Steve', 'Wanda', 'Jill',
   'Trey'])

In [40]: people.iloc[2:3, [1, 2]] = np.nan # 添加一些NA值

In [41]: people
Out[41]:
              a         b         c         d         e
Joe    1.352917  0.886429 -2.001637 -0.371843  1.669025
Steve -0.438570 -0.539741  0.476985  3.248944 -1.021228
Wanda -0.577087       NaN       NaN  0.523772  0.000940
Jill   1.343810 -0.713544 -0.831154 -2.370232 -1.860761
Trey  -0.860757  0.560145 -1.265934  0.119827 -1.063512
```

现在，假设我有一个列的分组对应关系，并想按组对列求和：

```
In [42]: mapping = {'a': 'red', 'b': 'red', 'c': 'blue',
   ....:             'd': 'blue', 'e': 'red', 'f' : 'orange'}
```

现在，你可以从这个字典构造一个数组传递给`groupby`，但我们可以直接传递这个字典（我包含了键'f'以强调未使用的分组键是可以的）：

```
In [43]: by_column = people.groupby(mapping, axis=1)

In [44]: by_column.sum()
Out[44]:
              blue       red
Joe     -2.373480  3.908371
Steve    3.725929 -1.999539
Wanda    0.523772 -0.576147
Jill    -3.201385 -1.230495
Trey    -1.146107 -1.364125
```

同样的功能也适用于Series，它可以被视为固定大小的映射：

```
In [45]: map_series = pd.Series(mapping)

In [46]: map_series
Out[46]:
a       red
b       red
c      blue
d      blue
e       red
f    orange
dtype: object
```

```
In [47]: people.groupby(map_series, axis=1).count()
Out[47]:
      blue  red
Joe       2    3
Steve     2    3
Wanda     1    2
Jill      2    3
Trey      2    3
```

### 使用函数进行分组

与字典或Series相比，使用Python函数是定义分组映射的更通用方式。作为分组键传递的任何函数都会对每个索引值调用一次，返回值用作组名。更具体地说，考虑上一节的示例DataFrame，其索引值是人名。假设你想按名字长度分组；虽然你可以计算一个字符串长度数组，但更简单的方法是直接传递`len`函数：

```
In [48]: people.groupby(len).sum()
Out[48]:
          a         b         c         d         e
3  1.352917  0.886429 -2.001637 -0.371843  1.669025
4  0.483052 -0.153399 -2.097088 -2.250405 -2.924273
5 -1.015657 -0.539741  0.476985  3.772716 -1.020287
```

将函数与数组、字典或Series混合使用没有问题，因为所有内容在内部都会被转换为数组：

```
In [49]: key_list = ['one', 'one', 'one', 'two', 'two']

In [50]: people.groupby([len, key_list]).min()
Out[50]:
              a         b         c         d         e
3 one  1.352917  0.886429 -2.001637 -0.371843  1.669025
4 two -0.860757 -0.713544 -1.265934 -2.370232 -1.860761
5 one -0.577087 -0.539741  0.476985  0.523772 -1.021228
```

### 按索引级别分组

对于层次索引数据集，最后一个便利功能是能够使用轴索引的某个级别进行聚合。让我们看一个例子：

```
In [51]: columns = pd.MultiIndex.from_arrays([['US', 'US', 'US', 'JP',
       'JP'],
       [1, 3, 5, 1, 3]],
       names=['cty', 'tenor'])
```

## 10.2 数据聚合

聚合是指任何将数组转换为标量值的数据转换操作。前面的示例已经使用了几种聚合方法，包括 `mean`、`count`、`min` 和 `sum`。你可能想知道在 GroupBy 对象上调用 `mean()` 时发生了什么。许多常见的聚合操作，例如表 10-1 中列出的那些，都有优化的实现。然而，你并不局限于仅使用这一组方法。

### 表 10-1. 优化的 groupby 方法

| 函数名 | 描述 |
|---|---|
| `any`, `all` | 如果任何（一个或多个值）或所有非 NA 值为“真值”，则返回 `True` |
| `count` | 非 NA 值的数量 |
| `cummin`, `cummax` | 非 NA 值的累积最小值和最大值 |
| `cumsum` | 非 NA 值的累积和 |
| `cumprod` | 非 NA 值的累积乘积 |
| `first`, `last` | 第一个和最后一个非 NA 值 |
| `mean` | 非 NA 值的平均值 |
| `median` | 非 NA 值的算术中位数 |
| `min`, `max` | 非 NA 值的最小值和最大值 |
| `nth` | 检索第 n 个最大值 |
| `ohlc` | 计算时间序列类数据的四个“开盘-最低-最高-收盘”统计量 |
| `prod` | 非 NA 值的乘积 |
| `quantile` | 计算样本分位数 |
| `rank` | 非 NA 值的序数排名，类似于调用 `Series.rank` |
| `sum` | 非 NA 值的总和 |
| `std`, `var` | 样本标准差和方差 |

你可以使用自己设计的聚合函数，此外还可以调用分组对象上定义的任何方法。例如，`nsmallest` Series 方法从数据中选择请求的最小数量的值。

虽然 `nsmallest` 没有为 GroupBy 显式实现，但我们仍然可以使用它，尽管实现不是优化的。在内部，GroupBy 将 Series 切片，对每个切片调用 `piece.nsmallest(n)`，然后将这些结果组装成结果对象：

```python
In [52]: hier_df = pd.DataFrame(np.random.standard_normal((4, 5)),
    columns=columns)

In [53]: hier_df
Out[53]:
cty          US                    JP
tenor        1         3         5         1         3
0      0.332883 -2.359419 -0.199543 -1.541996 -0.970736
1     -1.307030  0.286350  0.377984 -0.753887  0.331286
2      1.349742  0.069877  0.246674 -0.011862  1.004812
3      1.327195 -0.919262 -1.549106  0.022185  0.758363

In [54]: hier_df.groupby(level='cty', axis=1).count()
Out[54]:
cty  JP  US
0     2   3
1     2   3
2     2   3
3     2   3
```

要按级别分组，请使用 `level` 关键字传递级别编号或名称：

```python
In [55]: df
Out[55]: 
  key1  key2     data1     data2
0    a   1.0 -0.204708  0.281746
1    a   2.0  0.478943  0.769023
2  None   1.0 -0.519439  1.246435
3     b  2.0 -0.555730  1.007189
4     b  1.0  1.965781 -1.296221
5     a  NaN  1.393406  0.274992
6  None  1.0  0.092908  0.228913

In [56]: grouped = df.groupby('key1')

In [57]: grouped['data1'].nsmallest(2)
Out[57]:
key1
a     0   -0.204708
      1    0.478943
b     3   -0.555730
      4    1.965781
Name: data1, dtype: float64
```

要使用自己的聚合函数，请将任何聚合数组的函数传递给 `aggregate` 或 `agg` 方法：

```python
In [58]: def peak_to_peak(arr):
   ....:     return arr.max() - arr.min()

In [59]: grouped.agg(peak_to_peak)
Out[59]:
        key2     data1     data2
key1
a        1.0  1.598113  0.494031
b        1.0  2.521511  2.303410
```

你可能会注意到，一些方法如 `describe` 也有效，即使它们严格来说不是聚合：

```python
In [60]: grouped.describe()
Out[60]:
        key2                                          data1       \n       count mean       std  min    25%  50%    75%  max count      mean   
key1                                                              
a        2.0  1.5  0.707107  1.0  1.250  1.5  1.750  2.0   3.0  0.555881   
b        2.0  1.5  0.707107  1.0  1.250  1.5  1.750  2.0   2.0  0.705025   

        data2       \n       75%      max count      mean       std       min       25%  
key1                                                              
a  0.936175  1.393406   3.0  0.441920  0.283299  0.274992  0.278369  
b  1.335403  1.965781   2.0 -0.144516  1.628757 -1.296221 -0.720368  

        \n       50%      75%      max  
key1                       
a  0.281746  0.525384  0.769023  
b -0.144516  0.431337  1.007189  
[2 rows x 24 columns]
```

我将在第 10.3 节“Apply：通用的拆分-应用-合并”中更详细地解释这里发生的事情。

> **注意**

自定义聚合函数通常比表 10-1 中的优化函数慢得多。这是因为在构建中间分组数据块时存在一些额外的开销（函数调用、数据重新排列）。

### 按列和多函数应用

让我们回到上一章使用的 tipping 数据集。使用 `read_csv` 加载后，我们添加了一个小费百分比列 `tip_pct`：

```python
In [61]: tips = pd.read_csv('examples/tips.csv')

# Add tip percentage of total bill
In [62]: tips['tip_pct'] = tips['tip'] / tips['total_bill']

In [63]: tips[:6]
Out[63]:
   total_bill   tip smoker  day    time  size   tip_pct
0       16.99  1.01     No  Sun  Dinner     2  0.059447
1       10.34  1.66     No  Sun  Dinner     3  0.160542
2       21.01  3.50     No  Sun  Dinner     3  0.166587
3       23.68  3.31     No  Sun  Dinner     2  0.139780
4       24.59  3.61     No  Sun  Dinner     4  0.146808
5       25.29  4.71     No  Sun  Dinner     4  0.186240
```

正如你已经看到的，聚合 Series 或 DataFrame 的所有列就是使用 `aggregate`（或 `agg`）与所需的函数，或者调用像 `mean` 或 `std` 这样的方法。然而，你可能想根据列使用不同的函数进行聚合，或者一次使用多个函数。幸运的是，这是可以做到的，我将通过一些示例来说明。首先，我将按 `day` 和 `smoker` 对 `tips` 进行分组：

```python
In [64]: grouped = tips.groupby(['day', 'smoker'])
```

请注意，对于像表 10-1 中那样的描述性统计，你可以将函数名作为字符串传递：

```python
In [65]: grouped_pct = grouped['tip_pct']

In [66]: grouped_pct.agg('mean')
Out[66]:
day smoker
Fri No 0.151650
Yes 0.174783
Sat No 0.158048
Yes 0.147906
Sun No 0.160113
Yes 0.187250
Thur No 0.160298
Yes 0.163863
Name: tip_pct, dtype: float64
```

如果你传递一个函数或函数名的列表，你会得到一个 DataFrame，其列名取自函数：

```python
In [67]: grouped_pct.agg(['mean', 'std', peak_to_peak])
Out[67]:
mean std peak_to_peak
day smoker
Fri No 0.151650 0.028123 0.067349
Yes 0.174783 0.051293 0.159925
Sat No 0.158048 0.039767 0.235193
Yes 0.147906 0.061375 0.290095
Sun No 0.160113 0.042347 0.193226
Yes 0.187250 0.154134 0.644685
Thur No 0.160298 0.038774 0.193350
Yes 0.163863 0.039389 0.151240
```

这里我们传递了一个聚合函数列表给 `agg`，以便在数据组上独立评估。

你不需要接受 GroupBy 给列的名称；特别是，`lambda` 函数的名称是 '<lambda>'，这使得它们难以识别（你可以通过查看函数的 `__name__` 属性自己看到）。因此，如果你传递一个（名称，函数）元组的列表，每个元组的第一个元素将用作 DataFrame 列名（你可以将 2 元组列表视为有序映射）：

```python
In [68]: grouped_pct.agg([('foo', 'mean'), ('bar', np.std)])
Out[68]:
foo bar
day smoker
Fri No 0.151650 0.028123
Yes 0.174783 0.051293
Sat No 0.158048 0.039767
Yes 0.147906 0.061375
Sun No 0.160113 0.042347
Yes 0.187250 0.154134
Thur No 0.160298 0.038774
Yes 0.163863 0.039389
```

对于 DataFrame，你有更多的选择，因为你可以指定一个函数列表应用于所有列，或者为每列指定不同的函数。首先，假设我们想为 `tip_pct` 和 `total_bill` 列计算相同的三个统计量：

```python
In [69]: functions = ['count', 'mean', 'max']

In [70]: result = grouped[['tip_pct', 'total_bill']].agg(functions)

In [71]: result
Out[71]:
day  smoker  tip_pct count  mean  max  total_bill count  mean  max
Fri  No  4  0.151650  0.187735  4  18.420000  22.75
Yes  15  0.174783  0.263480  15  16.813333  40.17
Sat  No  45  0.158048  0.291990  45  19.661778  48.33
Yes  42  0.147906  0.325733  42  21.276667  50.81
Sun  No  57  0.160113  0.252672  57  20.506667  48.17
Yes  19  0.187250  0.710345  19  24.120000  45.35
Thur  No  45  0.160298  0.266312  45  17.113111  41.19
Yes  17  0.163863  0.241255  17  19.190588  43.11
```

如你所见，结果 DataFrame 具有层次化列，与你分别聚合每列并使用 `concat` 将结果粘贴在一起（使用列名作为 `keys` 参数）得到的结果相同：

```python
In [72]: result['tip_pct']
Out[72]:
day  smoker  count  mean  max
Fri  No  4  0.151650  0.187735
Yes  15  0.174783  0.263480
Sat  No  45  0.158048  0.291990
Yes  42  0.147906  0.325733
Sun  No  57  0.160113  0.252672
Yes  19  0.187250  0.710345
Thur  No  45  0.160298  0.266312
Yes  17  0.163863  0.241255
```

像以前一样，可以传递带有自定义名称的元组列表：

```python
In [73]: ftuples = [('Average', 'mean'), ('Variance', np.var)]

In [74]: grouped[['tip_pct', 'total_bill']].agg(ftuples)
Out[74]:
day  smoker  tip_pct Average  Variance  total_bill Average  Variance
Fri  No  0.151650  0.000791  18.420000  25.596333
Yes  0.174783  0.002631  16.813333  82.562438
```

现在，假设你想对一个或多个列应用可能不同的函数。为此，你可以向 `agg` 传递一个字典，该字典包含列名到目前为止列出的任何函数规范的映射：

```
In [75]: grouped.agg({'tip' : np.max, 'size' : 'sum'})
Out[75]:
              tip  size
day smoker           
Fri No      3.50     9
    Yes     4.73    31
Sat No      9.00   115
    Yes    10.00   104
Sun No      6.00   167
    Yes     6.50    49
Thur No     6.70   112
    Yes     5.00    40
```

```
In [76]: grouped.agg({'tip_pct' : ['min', 'max', 'mean', 'std'],
   ....:                'size' : 'sum'})
Out[76]:
              tip_pct                              size
                 min       max      mean       std  sum
day smoker                                              
Fri No      0.120385  0.187735  0.151650  0.028123    9
    Yes     0.103555  0.263480  0.174783  0.051293   31
Sat No      0.056797  0.291990  0.158048  0.039767  115
    Yes     0.035638  0.325733  0.147906  0.061375  104
Sun No      0.059447  0.252672  0.160113  0.042347  167
    Yes     0.065660  0.710345  0.187250  0.154134   49
Thur No     0.072961  0.266312  0.160298  0.038774  112
    Yes     0.090014  0.241255  0.163863  0.039389   40
```

只有当多个函数应用于至少一列时，DataFrame 才会具有层次化的列。

### 返回不带行索引的聚合数据

在到目前为止的所有示例中，聚合数据都带有一个索引返回，该索引可能是层次化的，由唯一的分组键组合构成。由于这并不总是理想的，你可以在大多数情况下通过向 `groupby` 传递 `as_index=False` 来禁用此行为：

```
In [77]: tips.groupby(['day', 'smoker'], as_index=False).mean()
Out[77]:
   day smoker  total_bill       tip      size   tip_pct
0  Fri     No   18.420000  2.812500  2.250000  0.151650
1  Fri    Yes   16.813333  2.714000  2.066667  0.174783
2  Sat     No   19.661778  3.102889  2.555556  0.158048
3  Sat    Yes   21.276667  2.875476  2.476190  0.147906
4  Sun     No   20.506667  3.167895  2.929825  0.160113
5  Sun    Yes   24.120000  3.516842  2.578947  0.187250
6 Thur     No   17.113111  2.673778  2.488889  0.160298
7 Thur    Yes   19.190588  3.030000  2.352941  0.163863
```

当然，通过在结果上调用 `reset_index`，总是可以以这种格式获取结果。使用 `as_index=False` 方法可以避免一些不必要的计算。

## 10.3 Apply：通用的拆分-应用-合并

最通用的 GroupBy 方法是 `apply`，这也是本节剩余部分的主题。如图 10-2 所示，`apply` 将被操作的对象拆分成若干块，对每个块调用传入的函数，然后尝试将这些块拼接在一起。

![](img/e0aed924a7c8ad029619b83820f6e774_454_0.png)

回到之前的小费数据集，假设你想按组选择 `tip_pct` 值最大的前五个。首先，编写一个函数来选择特定列中值最大的行：

```
In [78]: def top(df, n=5, column='tip_pct'):
   ....:     return df.sort_values(by=column, ascending=False)[:n]
```

```
In [79]: top(tips, n=6)
Out[79]:
```

| total_bill | tip | smoker | day | time | size | tip_pct |
|---|---|---|---|---|---|---|
| 172 | 7.25 | 5.15 | Yes | Sun | Dinner | 2 | 0.710345 |
| 178 | 9.60 | 4.00 | Yes | Sun | Dinner | 2 | 0.416667 |
| 67 | 3.07 | 1.00 | Yes | Sat | Dinner | 1 | 0.325733 |
| 232 | 11.61 | 3.39 | No | Sat | Dinner | 2 | 0.291990 |
| 183 | 23.17 | 6.50 | Yes | Sun | Dinner | 4 | 0.280535 |
| 109 | 14.31 | 4.00 | Yes | Sat | Dinner | 2 | 0.279525 |

现在，如果我们按 `smoker` 分组，并使用此函数调用 `apply`，我们将得到以下结果：

```
In [80]: tips.groupby('smoker').apply(top)
Out[80]:
```

| smoker | total_bill | tip | smoker | day | time | size | tip_pct |
|---|---|---|---|---|---|---|---|
| No | 232 | 11.61 | 3.39 | No | Sat | Dinner | 2 | 0.291990 |
| | 149 | 7.51 | 2.00 | No | Thur | Lunch | 2 | 0.266312 |
| | 51 | 10.29 | 2.60 | No | Sun | Dinner | 2 | 0.252672 |
| | 185 | 20.69 | 5.00 | No | Sun | Dinner | 5 | 0.241663 |
| | 88 | 24.71 | 5.85 | No | Thur | Lunch | 2 | 0.236746 |
| Yes | 172 | 7.25 | 5.15 | Yes | Sun | Dinner | 2 | 0.710345 |
| | 178 | 9.60 | 4.00 | Yes | Sun | Dinner | 2 | 0.416667 |
| | 67 | 3.07 | 1.00 | Yes | Sat | Dinner | 1 | 0.325733 |
| | 183 | 23.17 | 6.50 | Yes | Sun | Dinner | 4 | 0.280535 |
| | 109 | 14.31 | 4.00 | Yes | Sat | Dinner | 2 | 0.279525 |

这里发生了什么？`top` 函数在 DataFrame 的每个行组上被调用，然后使用 `pandas.concat` 将结果粘合在一起，并用组名标记这些块。因此，结果具有一个层次化索引，其内层包含来自原始 DataFrame 的索引值。

如果你向 `apply` 传递一个需要其他参数或关键字的函数，你可以在函数之后传递这些参数：

```
In [81]: tips.groupby(['smoker', 'day']).apply(top, n=1,
   ....:     column='total_bill')
Out[81]:
```

| smoker | day | total_bill | tip | smoker | day | time | size | tip_pct |
|---|---|---|---|---|---|---|---|---|
| No | Fri | 94 | 22.75 | 3.25 | No | Fri | Dinner | 2 | 0.142857 |
| | Sat | 212 | 48.33 | 9.00 | No | Sat | Dinner | 4 | 0.186220 |
| | Sun | 156 | 48.17 | 5.00 | No | Sun | Dinner | 6 | 0.103799 |
| | Thur | 142 | 41.19 | 5.00 | No | Thur | Lunch | 5 | 0.121389 |
| Yes | Fri | 95 | 40.17 | 4.73 | Yes | Fri | Dinner | 4 | 0.117750 |
| | Sat | 170 | 50.81 | 10.00 | Yes | Sat | Dinner | 3 | 0.196812 |
| | Sun | 182 | 45.35 | 3.50 | Yes | Sun | Dinner | 3 | 0.077178 |
| | Thur | 197 | 43.11 | 5.00 | Yes | Thur | Lunch | 4 | 0.115982 |

除了这些基本的使用机制外，要充分利用 `apply` 可能需要一些创造力。传入函数内部发生什么由你决定；它必须返回一个 pandas 对象或一个标量值。本章的剩余部分将主要由示例组成，向你展示如何使用 `groupby` 解决各种问题。

例如，你可能还记得我之前在 GroupBy 对象上调用了 `describe`：

```
In [82]: result = tips.groupby('smoker')['tip_pct'].describe()

In [83]: result
Out[83]: 
              count      mean       std       min       25%       50%       75%  \nsmoker                                                                          
No            151.0  0.159328  0.039910  0.056797  0.136906  0.155625  0.185014   
Yes            93.0  0.163196  0.085119  0.035638  0.106771  0.153846  0.195059   

              max  
smoker           
No      0.291990  
Yes     0.710345  

In [84]: result.unstack('smoker')
Out[84]: 
smoker        No       Yes
count  151.000000  93.000000
mean     0.159328   0.163196
std      0.039910   0.085119
min      0.056797   0.035638
25%      0.136906   0.106771
50%      0.155625   0.153846
75%      0.185014   0.195059
max      0.291990   0.710345
dtype: float64
```

在 GroupBy 内部，当你调用像 `describe` 这样的方法时，它实际上只是以下操作的快捷方式：

```
f = lambda x: x.describe()
grouped.apply(f)
```

### 抑制分组键

在前面的示例中，你看到结果对象具有一个由分组键以及原始对象每个部分的索引形成的层次化索引。你可以通过向 `groupby` 传递 `group_keys=False` 来禁用此行为：

```
In [85]: tips.groupby('smoker', group_keys=False).apply(top)
Out[85]:
      total_bill   tip smoker    day    time  size   tip_pct
232        11.61  3.39     No    Sat  Dinner     2  0.291990
149         7.51  2.00     No   Thur   Lunch     2  0.266312
51         10.29  2.60     No    Sun  Dinner     2  0.252672
185        20.69  5.00     No    Sun  Dinner     5  0.241663
88         24.71  5.85     No   Thur   Lunch     2  0.236746
172         7.25  5.15    Yes    Sun  Dinner     2  0.710345
178         9.60  4.00    Yes    Sun  Dinner     2  0.416667
67          3.07  1.00    Yes    Sat  Dinner     1  0.325733
183        23.17  6.50    Yes    Sun  Dinner     4  0.280535
109        14.31  4.00    Yes    Sat  Dinner     2  0.279525
```

### 分位数和分桶分析

正如你可能从第 8 章回忆起的那样，pandas 有一些工具，特别是 `cut` 和 `qcut`，用于将数据切分成你选择的桶或按样本分位数划分的桶。将这些函数与 `groupby` 结合使用，可以方便地对数据集执行分桶或分位数分析。考虑一个简单的随机数据集和一个使用 `cut` 进行的等长分桶分类：

```
In [86]: frame = pd.DataFrame({'data1': np.random.standard_normal(1000),
       ...:                      'data2': np.random.standard_normal(1000)})

In [87]: quartiles = pd.cut(frame.data1, 4)

In [88]: quartiles[:10]
Out[88]:
0      (-1.23, 0.489]
1       (0.489, 2.208]
2      (-1.23, 0.489]
3      (-1.23, 0.489]
4       (0.489, 2.208]
5       (0.489, 2.208]
6      (-1.23, 0.489]
7      (-1.23, 0.489]
8     (-2.956, -1.23]
9      (-1.23, 0.489]
Name: data1, dtype: category
Categories (4, interval[float64, right]): [(-2.956, -1.23] < (-1.23, 0.489] < (0.489, 2.208] < (2.208, 3.928]]
```

`cut`返回的`Categorical`对象可以直接传递给`groupby`。因此，我们可以像这样计算四分位数的组统计量：

```python
In [89]: def get_stats(group):
    ....:     return pd.DataFrame(
    ....:         {'min': group.min(), 'max': group.max(),
    ....:          'count': group.count(), 'mean': group.mean()}
    ....:     )

In [90]: grouped = frame.groupby(quartiles)

In [91]: grouped.apply(get_stats)
Out[91]:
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

这些是等长的桶；要基于样本分位数计算等大小的桶，请使用`qcut`。我将传递`labels=False`以仅获取分位数编号：

```python
# 返回样本四分位数编号
In [92]: quartiles_samp = pd.qcut(frame.data1, 4, labels=False)

In [93]: grouped = frame.groupby(quartiles_samp)

In [94]: grouped.apply(get_stats)
Out[94]:
                     min       max  count      mean
data1
0       data1 -2.949343 -0.685484    250 -1.212173
        data2 -3.399312  2.628441    250 -0.027045
1       data1 -0.683066 -0.030280    250 -0.368334
        data2 -2.630247  3.260383    250 -0.027845
2       data1 -0.027734  0.618965    250  0.295812
        data2 -3.056990  2.458842    250  0.014450
3       data1  0.623587  3.927528    250  1.248875
        data2 -3.745356  2.954439    250  0.115899
```

我们将在**第12章**中更详细地探讨pandas的`Categorical`类型。

### 示例：使用组特定值填充缺失值

在清理缺失数据时，某些情况下你会使用`dropna`替换数据观测值，但在其他情况下，你可能希望使用固定值或从数据派生的某个值来填充空值（NA）。`fillna`是合适的工具；例如，这里我用均值填充空值：

```python
In [95]: s = pd.Series(np.random.standard_normal(6))

In [96]: s[::2] = np.nan

In [97]: s
Out[97]:
0         NaN
1    0.227290
2         NaN
3   -2.153545
4         NaN
5   -0.375842
dtype: float64

In [98]: s.fillna(s.mean())
Out[98]:
0   -0.767366
1    0.227290
2   -0.767366
3   -2.153545
4   -0.767366
5   -0.375842
dtype: float64
```

假设你需要填充的值因组而异。一种方法是将数据分组，并使用`apply`调用一个函数，该函数对每个数据块调用`fillna`。以下是一些关于美国各州的样本数据，分为东部和西部地区：

```python
In [99]: states = ['Ohio', 'New York', 'Vermont', 'Florida',
    ...:            'Oregon', 'Nevada', 'California', 'Idaho']

In [100]: group_key = ['East'] * 4 + ['West'] * 4

In [101]: group_key
Out[101]: ['East', 'East', 'East', 'East', 'West', 'West', 'West', 'West']

In [102]: data = pd.Series(np.random.standard_normal(8), index=states)

In [103]: data
Out[103]:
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

请注意，语法`['East'] * 4`生成一个包含`['East']`中元素四个副本的列表。将列表相加会连接它们。

让我们将数据中的一些值设置为缺失：

```python
In [104]: data[['Vermont', 'Nevada', 'Idaho']] = np.nan

In [105]: data
Out[105]:
Ohio          0.329939
New York      0.981994
Vermont             NaN
Florida      -1.613716
Oregon        1.561587
Nevada              NaN
California    0.359244
Idaho               NaN
dtype: float64

In [106]: data.groupby(group_key).mean()
Out[106]:
East    -0.100594
West     0.960416
dtype: float64
```

我们可以像这样使用组均值填充NA值：

```python
In [107]: fill_mean = lambda g: g.fillna(g.mean())

In [108]: data.groupby(group_key).apply(fill_mean)
Out[108]:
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

在另一种情况下，你可能在代码中预定义了因组而异的填充值。由于组内部设置了`name`属性，我们可以利用它：

```python
In [109]: fill_values = {'East': 0.5, 'West': -1}

In [110]: fill_func = lambda g: g.fillna(fill_values[g.name])

In [111]: data.groupby(group_key).apply(fill_func)
Out[111]:
Ohio           0.329939
New York       0.981994
Vermont        0.500000
Florida       -1.613716
Oregon         1.561587
Nevada        -1.000000
California     0.359244
Idaho         -1.000000
dtype: float64
```

### 示例：随机抽样和排列

假设你想从一个大型数据集中抽取随机样本（有放回或无放回），用于蒙特卡洛模拟或其他应用。执行“抽取”有多种方法；这里我们使用Series的`sample`方法。

为了演示，这里有一种构建一副英式扑克牌的方法：

```python
# 红桃、黑桃、梅花、方块
suits = ['H', 'S', 'C', 'D']
card_val = (list(range(1, 11)) + [10] * 3) * 4
base_names = ['A'] + list(range(2, 11)) + ['J', 'K', 'Q']
cards = []
for suit in suits:
    cards.extend(str(num) + suit for num in base_names)

deck = pd.Series(card_val, index=cards)
```

现在我们有一个长度为52的Series，其索引包含牌名，值是在21点和其他游戏中使用的值（为简单起见，我让A 'A' 的值为1）：

```python
In [113]: deck[:13]
Out[113]:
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

现在，根据我之前所说，从牌堆中抽取五张牌可以写成：

```python
In [114]: def draw(deck, n=5):
    .....:     return deck.sample(n)

In [115]: draw(deck)
Out[115]:
4D     4
QH    10
8S     8
7D     7
9C     9
dtype: int64
```

假设你想从每种花色中随机抽取两张牌。因为花色是每张牌名的最后一个字符，我们可以基于此进行分组并使用apply：

```python
In [116]: get_suit = lambda card: card[-1] # 最后一个字母是花色

In [117]: deck.groupby(get_suit).apply(draw, n=2)
Out[117]:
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

或者，我们可以这样写：

```python
In [118]: deck.groupby(get_suit, group_keys=False).apply(draw, n=2)
Out[118]:
AC     1
3C     3
5D     5
4D     4
10H   10
7H     7
QS    10
7S     7
dtype: int64
```

### 示例：组加权平均和相关性

在`groupby`的拆分-应用-合并范式下，DataFrame中列之间或两个Series之间的操作，例如组加权平均，是可能的。作为一个例子，考虑这个包含组键、值和一些权重的数据集：

```python
In [119]: df = pd.DataFrame({'category': ['a', 'a', 'a', 'a',
     .....:                                'b', 'b', 'b', 'b'],
     .....:                       'data': np.random.standard_normal(8),
     .....:                       'weights': np.random.uniform(size=8)})

In [120]: df
Out[120]: 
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

按`category`计算的组加权平均值将是：

```python
In [121]: grouped = df.groupby('category')

In [122]: get_wavg = lambda g: np.average(g['data'], weights=g['weights'])

In [123]: grouped.apply(get_wavg)
Out[123]: 
category
a   -0.495807
b   -0.357273
dtype: float64
```

作为另一个例子，考虑一个最初来自雅虎财经的金融数据集，包含几只股票和标普500指数（`SPX`代码）的每日收盘价：

```python
In [124]: close_px = pd.read_csv('examples/stock_px_2.csv',
     .....:                        parse_dates=True,
     .....:                        index_col=0)

In [125]: close_px.info()
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 2214 entries, 2003-01-02 to 2011-10-14
Data columns (total 4 columns):
 #   Column  Non-Null Count  Dtype         
---  ------  --------------  -----         
 0   AAPL    2214 non-null   float64       
 1   MSFT    2214 non-null   float64       
 2   XOM     2214 non-null   float64       
 3   SPX     2214 non-null   float64       
dtypes: float64(4)
memory usage: 87.1 KB
```

0    AAPL    2214 非空    float64
1    MSFT    2214 非空    float64
2    XOM     2214 非空    float64
3    SPX     2214 非空    float64
数据类型: float64(4)
内存使用量: 86.5 KB

```
In [126]: close_px[-4:]
Out[126]:
            AAPL    MSFT    XOM     SPX
2011-10-11  400.29  27.00   76.27   1195.54
2011-10-12  402.19  26.96   77.16   1207.25
2011-10-13  408.43  27.18   76.37   1203.66
2011-10-14  422.00  27.27   78.11   1224.58
```

一个有趣的任务可能是计算一个DataFrame，其中包含每日收益率（由百分比变化计算得出）与SPX的年度相关性。作为实现此目标的一种方法，我们首先创建一个函数，计算每列与'SPX'列的成对相关性：

```
In [127]: spx_corr = lambda x: x.corrwith(x['SPX'])
```

接下来，我们使用`pct_change`计算`close_px`的百分比变化：

```
In [128]: rets = close_px.pct_change().dropna()
```

最后，我们按年份对这些百分比变化进行分组，这可以通过一个单行函数从每个行标签中提取，该函数返回每个`datetime`标签的`year`属性：

```
In [129]: get_year = lambda x: x.year

In [130]: by_year = rets.groupby(get_year)

In [131]: by_year.apply(spx_corr)
Out[131]:
        AAPL        MSFT        XOM     SPX
2003    0.541124    0.745174    0.661265    1.0
2004    0.374283    0.588531    0.557742    1.0
2005    0.467540    0.562374    0.631010    1.0
2006    0.428267    0.406126    0.518514    1.0
2007    0.508118    0.658770    0.786264    1.0
2008    0.681434    0.804626    0.828303    1.0
2009    0.707103    0.654902    0.797921    1.0
2010    0.710105    0.730118    0.839057    1.0
2011    0.691931    0.800996    0.859975    1.0
```

你也可以计算列间相关性。这里我们计算苹果公司和微软公司之间的年度相关性：

```
In [132]: by_year.apply(lambda g: g['AAPL'].corr(g['MSFT']))
Out[132]:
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

### 示例：分组线性回归

与上一个示例主题相同，你可以使用`groupby`执行更复杂的分组统计分析，只要函数返回pandas对象或标量值即可。例如，我可以定义以下`regress`函数（使用`statsmodels`计量经济学库），该函数对每个数据块执行普通最小二乘（OLS）回归：

```
import statsmodels.api as sm
def regress(data, yvar, xvars):
    Y = data[yvar]
    X = data[xvars]
    X['intercept'] = 1.
    result = sm.OLS(Y, X).fit()
    return result.params
```

现在，要运行`AAPL`对`SPX`收益率的年度线性回归，请执行：

```
In [134]: by_year.apply(regress, 'AAPL', ['SPX'])
Out[134]:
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

## 10.4 数据透视表与交叉表

*数据透视表*是一种数据汇总工具，常见于电子表格程序和其他数据分析软件中。它通过一个或多个键对数据表进行聚合，将数据排列成一个矩形，其中一些分组键沿行排列，一些沿列排列。Python中pandas的数据透视表是通过本章描述的`groupby`功能结合利用层次化索引的重塑操作实现的。DataFrame有一个`pivot_table`方法，还有一个顶级的`pandas.pivot_table`函数。除了为`groupby`提供便捷接口外，`pivot_table`还可以添加部分总计，也称为*margins*。

回到小费数据集，假设你想计算一个按`day`和`smoker`在行上排列的分组均值表（默认的`pivot_table`聚合类型）：

```
In [135]: tips.pivot_table(index=['day', 'smoker'])
Out[135]:
              size       tip   tip_pct  total_bill
day smoker                                          
Fri No      2.250000  2.812500  0.151650   18.420000
    Yes     2.066667  2.714000  0.174783   16.813333
Sat No      2.555556  3.102889  0.158048   19.661778
    Yes     2.476190  2.875476  0.147906   21.276667
Sun No      2.929825  3.167895  0.160113   20.506667
    Yes     2.578947  3.516842  0.187250   24.120000
Thur No     2.488889  2.673778  0.160298   17.113111
    Yes     2.352941  3.030000  0.163863   19.190588
```

这可以直接用`groupby`生成。现在，假设我们只想计算`tip_pct`和`size`的平均值，并额外按`time`分组。我将把`smoker`放在表的列中，`day`放在行中：

```
In [136]: tips.pivot_table(['tip_pct', 'size'], index=['time', 'day'],
     ...:                  columns='smoker')
Out[136]:
smoker        No             Yes             
             size   tip_pct    size   tip_pct
time   day                                    
Dinner Fri   2.000000  0.139622  2.222222  0.165347
       Sat   2.555556  0.158048  2.476190  0.147906
       Sun   2.929825  0.160113  2.578947  0.187250
       Thur  2.000000  0.159744       NaN       NaN
Lunch  Fri   3.000000  0.187735  1.833333  0.188937
       Thur  2.500000  0.160311  2.352941  0.163863
```

我们可以通过传递`margins=True`来扩展此表以包含部分总计。这将添加`All`行和列标签，其对应值是单一层级内所有数据的分组统计量：

```
In [137]: tips.pivot_table(['tip_pct', 'size'], index=['time', 'day'],
     ...:                  columns='smoker', margins=True)
Out[137]:
              size                  tip_pct
smoker          No       Yes       All        No       Yes       All
time   day
Dinner Fri  2.000000  2.222222  2.166667  0.139622  0.165347  0.158916
       Sat  2.555556  2.476190  2.517241  0.158048  0.147906  0.153152
       Sun  2.929825  2.578947  2.842105  0.160113  0.187250  0.166897
       Thur 2.000000       NaN  2.000000  0.159744       NaN  0.159744
Lunch  Fri  3.000000  1.833333  2.000000  0.187735  0.188937  0.188765
       Thur 2.500000  2.352941  2.459016  0.160311  0.163863  0.161301
All          2.668874  2.408602  2.569672  0.159328  0.163196  0.160803
```

这里的All值是不考虑吸烟者与非吸烟者（All列）或行上两个分组层级中任何一个（All行）的均值。
要使用除均值以外的聚合函数，请将其传递给aggfunc关键字参数。例如，'count'或len将给你一个分组大小的交叉表（计数或频率）：

```
In [138]: tips.pivot_table('tip_pct', index=['time', 'smoker'],
                     columns='day',
                     aggfunc=len, margins=True)
Out[138]:
day              Fri   Sat   Sun  Thur   All
time   smoker
Dinner No       3.0  45.0  57.0   1.0   106
       Yes      9.0  42.0  19.0   NaN    70
Lunch  No       1.0   NaN   NaN  44.0    45
       Yes      6.0   NaN   NaN  17.0    23
All           19.0  87.0  76.0  62.0   244
```

如果某些组合为空（或为NA），你可能希望传递一个fill_value：

```
In [139]: tips.pivot_table('tip_pct', index=['time', 'size', 'smoker'],
                     columns='day', aggfunc='mean', fill_value=0)
Out[139]:
day                  Fri       Sat       Sun      Thur
time   size smoker
Dinner 1    No       0.000000  0.137931  0.000000  0.000000
            Yes      0.000000  0.325733  0.000000  0.000000
       2    No       0.139622  0.162705  0.168859  0.159744
            Yes      0.171297  0.148668  0.207893  0.000000
       3    No       0.000000  0.154661  0.152663  0.000000
            ...
Lunch  3    Yes      0.000000  0.000000  0.000000  0.204952
       4    No       0.000000  0.000000  0.000000  0.138919
            Yes      0.000000  0.000000  0.000000  0.155410
       5    No       0.000000  0.000000  0.000000  0.121389
       6    No       0.000000  0.000000  0.000000  0.173706
[21 行 x 4 列]
```

有关`pivot_table`选项的总结，请参见表10-2。

### 表10-2. pivot_table选项

| 函数名 | 描述 |
|---|---|
| `values` | 要聚合的列名；默认聚合所有数值列 |
| `index` | 用于在结果透视表的行上进行分组的列名或其他分组键 |
| `columns` | 用于在结果透视表的列上进行分组的列名或其他分组键 |
| `aggfunc` | 聚合函数或函数列表（默认为'mean'）；可以是任何在groupby上下文中有效的函数 |
| `fill_value` | 替换结果表中的缺失值 |
| `dropna` | 如果为`True`，则不包含所有条目均为NA的列 |
| `margins` | 添加行/列小计和总计（默认为`False`） |
| `margins_name` | 当传递`margins=True`时，用于边际行/列标签的名称，默认为'All' |
| `observed` | 对于分类分组键，如果为`True`，则仅显示键中观察到的类别值，而非所有类别。 |

### 交叉表：Crosstab

交叉表（或简称*crosstab*）是透视表的一种特殊形式，用于计算分组频率。以下是一个示例：

```
In [143]: data
Out[143]: 
   Sample Nationality  Handedness
0       1         USA  Right-handed
1       2       Japan  Left-handed
2       3         USA  Right-handed
3       4       Japan  Right-handed
4       5       Japan  Left-handed
5       6       Japan  Right-handed
6       7         USA  Right-handed
7       8         USA  Left-handed
8       9       Japan  Right-handed
9      10         USA  Right-handed
```

作为某项调查分析的一部分，我们可能希望按国籍和用手习惯来汇总这些数据。你可以使用`pivot_table`来完成，但`pandas.crosstab`函数可能更方便：

```
In [144]: pd.crosstab(data.Nationality, data.Handedness, margins=True)
Out[144]: 
Handedness   Left-handed  Right-handed  All
Nationality                                
Japan                  2             3    5
USA                    1             4    5
All                    3             7   10
```

`crosstab`的前两个参数可以是数组或Series，也可以是数组的列表。如在小费数据中：

```
In [145]: pd.crosstab([tips.time, tips.day], tips.smoker, margins=True)
Out[145]: 
smoker        No  Yes  All
time   day               
Dinner Fri      3    9   12
       Sat     45   42   87
       Sun     57   19   76
       Thur     1    0    1
Lunch  Fri      1    6    7
       Thur    44   17   61
All           151   93  244
```

## 10.5 结论

掌握pandas的数据分组工具不仅有助于数据清洗，也对建模或统计分析工作大有裨益。在第14章，我们将通过更多真实数据案例来探讨`groupby`的应用。

在下一章，我们将把注意力转向时间序列数据。

# 第11章. 时间序列

> ### 给早期版本读者的说明

通过早期版本电子书，您可以在书籍的最早期形式——作者未经编辑的原始内容——中获取信息，从而在这些书籍正式发布之前就能利用这些技术。

这将是最终书籍的第11章。请注意，GitHub仓库稍后将开放。

如果您对如何改进本书内容和/或示例有意见，或者发现本章有缺失内容，请通过[arufino@oreilly.com](mailto:arufino@oreilly.com)联系编辑。

时间序列数据是许多不同领域（如金融、经济学、生态学、神经科学和物理学）中一种重要的结构化数据形式。任何在多个时间点上重复记录的事物都构成一个时间序列。许多时间序列是*固定频率*的，也就是说，数据点根据某种规则（例如每15秒、每5分钟或每月一次）在固定间隔发生。时间序列也可以是*不规则*的，没有固定的时间单位或单位间的偏移量。如何标记和引用时间序列数据取决于具体应用，您可能会遇到以下几种情况：

- *时间戳*，特定的时间点
- 固定的*时期*，例如2007年1月整月或2010年整年
- *时间区间*，由开始和结束时间戳指示。时期可以视为区间的特例
- 实验或经过时间；每个时间戳都是相对于特定开始时间（例如，自放入烤箱以来每秒饼干的直径）的度量，从0开始

在本章中，我主要关注前三种类型的时间序列，尽管许多技术也可以应用于实验时间序列，其中索引可以是表示从实验开始经过时间的整数或浮点数。最简单的时间序列是以时间戳为索引的。

> **提示**

pandas还支持基于时间增量的索引，这是表示实验或经过时间的一种有用方式。本书不探讨时间增量索引，但您可以在[pandas文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)中了解更多。

pandas提供了许多内置的时间序列工具和算法。您可以高效地处理大型时间序列，并对不规则和固定频率的时间序列进行切片、聚合和重采样。其中一些工具对金融和经济学应用很有用，但您当然也可以用它们来分析服务器日志数据。

## 11.1 日期和时间数据类型及工具

Python标准库包含用于日期和时间数据的数据类型，以及日历相关功能。`datetime`、`time`和`calendar`模块是主要的起点。`datetime.datetime`类型，或简称为`datetime`，被广泛使用：

```
In [12]: from datetime import datetime

In [13]: now = datetime.now()

In [14]: now
Out[14]: datetime.datetime(2022, 2, 13, 17, 13, 1, 625674)
```

```
In [15]: now.year, now.month, now.day
Out[15]: (2022, 2, 13)
```

`datetime`存储日期和时间，精确到微秒。`timedelta`表示两个`datetime`对象之间的时间差：

```
In [16]: delta = datetime(2011, 1, 7) - datetime(2008, 6, 24, 8, 15)

In [17]: delta
Out[17]: datetime.timedelta(days=926, seconds=56700)

In [18]: delta.days
Out[18]: 926

In [19]: delta.seconds
Out[19]: 56700
```

您可以将`timedelta`或其倍数加（或减）到`datetime`对象上，以产生一个新的偏移对象：

```
In [20]: from datetime import timedelta

In [21]: start = datetime(2011, 1, 7)

In [22]: start + timedelta(12)
Out[22]: datetime.datetime(2011, 1, 19, 0, 0)

In [23]: start - 2 * timedelta(12)
Out[23]: datetime.datetime(2010, 12, 14, 0, 0)
```

表11-1总结了`datetime`模块中的数据类型。虽然本章主要关注pandas中的数据类型和更高级的时间序列操作，但您可能会在Python的许多其他地方遇到基于`datetime`的类型。

### 表11-1. datetime模块中的类型

| 类型 | 描述 |
|---|---|
| date | 使用公历存储日历日期（年、月、日） |
| time | 将一天中的时间存储为小时、分钟、秒和微秒 |
| datetime | 同时存储日期和时间 |
| timedelta | 表示两个datetime值之间的差异（以天、秒和微秒为单位） |
| tzinfo | 存储时区信息的基类 |

### 字符串和日期时间之间的转换

您可以使用`str`或`strftime`方法，通过传递格式规范，将`datetime`对象和pandas `Timestamp`对象（我稍后会介绍）格式化为字符串：

```
In [24]: stamp = datetime(2011, 1, 3)

In [25]: str(stamp)
Out[25]: '2011-01-03 00:00:00'

In [26]: stamp.strftime('%Y-%m-%d')
Out[26]: '2011-01-03'
```

有关格式代码的完整列表，请参见表11-2（摘自第2章）。

#### 表 11-2. 日期时间格式规范（兼容 ISO C89）

| 类型 | 描述 |
|---|---|
| %Y | 四位数年份 |
| %y | 两位数年份 |
| %m | 两位数月份 [01, 12] |
| %d | 两位数日期 [01, 31] |
| %H | 小时（24小时制）[00, 23] |
| %I | 小时（12小时制）[01, 12] |
| %M | 两位数分钟 [00, 59] |
| %S | 秒 [00, 61]（秒数 60、61 用于处理闰秒） |
| %f | 微秒，整数，零填充（从 000000 到 999999） |
| %j | 一年中的第几天，零填充整数（从 001 到 336） |
| %w | 星期几，整数 [0（星期日），6] |
| %u | 星期几，整数，从 1 开始，其中 1 是星期一。 |
| %U | 一年中的周数 [00, 53]；星期日被视为一周的第一天，一年中第一个星期日之前的日期为“第 0 周” |
| %W | 一年中的周数 [00, 53]；星期一被视为一周的第一天，一年中第一个星期一之前的日期为“第 0 周” |
| %z | UTC 时区偏移量，格式为 +HHMM 或 -HHMM；如果时区未知则为空 |
| %Z | 时区名称，字符串形式，如果没有时区则为空字符串 |
| %F | %Y-%m-%d 的快捷方式（例如，2012-4-18） |
| %D | %m/%d/%y 的快捷方式（例如，04/18/12） |

你可以使用许多相同的格式代码，通过 `datetime.strptime` 将字符串转换为日期（有些代码，如 `%F`，不能使用）：

```
In [27]: value = '2011-01-03'

In [28]: datetime.strptime(value, '%Y-%m-%d')
Out[28]: datetime.datetime(2011, 1, 3, 0, 0)

In [29]: datestrs = ['7/6/2011', '8/6/2011']

In [30]: [datetime.strptime(x, '%m/%d/%Y') for x in datestrs]
Out[30]:
[datetime.datetime(2011, 7, 6, 0, 0),
 datetime.datetime(2011, 8, 6, 0, 0)]
```

`datetime.strptime` 是解析已知格式日期的一种方法。然而，每次都需要编写格式规范可能会有点麻烦，特别是对于常见的日期格式。在这种情况下，你可以使用第三方 `dateutil` 包中的 `parser.parse` 方法（安装 pandas 时会自动安装）：

```
In [31]: from dateutil.parser import parse

In [32]: parse('2011-01-03')
Out[32]: datetime.datetime(2011, 1, 3, 0, 0)
```

`dateutil` 能够解析大多数人类可读的日期表示：

```
In [33]: parse('Jan 31, 1997 10:45 PM')
Out[33]: datetime.datetime(1997, 1, 31, 22, 45)
```

在国际区域设置中，日期出现在月份之前很常见，因此你可以传递 `dayfirst=True` 来指示这一点：

```
In [34]: parse('6/12/2011', dayfirst=True)
Out[34]: datetime.datetime(2011, 12, 6, 0, 0)
```

`pandas` 通常面向处理日期数组，无论是用作轴索引还是 DataFrame 中的列。`pandas.to_datetime` 方法可以解析许多不同类型的日期表示。标准日期格式，如 ISO 8601，可以快速解析：

```
In [35]: datestrs = ['2011-07-06 12:00:00', '2011-08-06 00:00:00']

In [36]: pd.to_datetime(datestrs)
Out[36]: DatetimeIndex(['2011-07-06 12:00:00', '2011-08-06 00:00:00'], dtype='datetime64[ns]', freq=None)
```

它还可以处理应被视为缺失值的值（None、空字符串等）：

```
In [37]: idx = pd.to_datetime(datestrs + [None])

In [38]: idx
Out[38]: DatetimeIndex(['2011-07-06 12:00:00', '2011-08-06 00:00:00', 'NaT'], dtype='datetime64[ns]', freq=None)

In [39]: idx[2]
Out[39]: NaT

In [40]: pd.isna(idx)
Out[40]: array([False, False,  True])
```

NaT（Not a Time）是 pandas 中时间戳数据的空值。

> **注意**

`dateutil.parser` 是一个有用但不完美的工具。值得注意的是，它会将一些你可能不希望被识别为日期的字符串识别为日期——例如，'42' 将被解析为 2042 年，并使用今天的日历日期。

`datetime` 对象还为其他国家或语言的系统提供了许多特定于区域设置的格式化选项。例如，德语或法语系统上的缩写月份名称将与英语系统不同。有关列表，请参见表 11-3。

#### 表 11-3. 特定于区域设置的日期格式

| 类型 | 描述 |
|---|---|
| %a | 缩写的星期几名称 |
| %A | 完整的星期几名称 |
| %b | 缩写的月份名称 |
| %B | 完整的月份名称 |
| %c | 完整的日期和时间（例如，‘Tue 01 May 2012 04:20:57 PM’） |
| %p | AM 或 PM 的区域设置等效项 |
| %x | 适合区域设置的格式化日期（例如，在美国，2012年5月1日显示为‘05/01/2012’） |
| %X | 适合区域设置的时间（例如，‘04:24:12 PM’） |

## 11.2 时间序列基础

pandas 中一种基本的时间序列对象是按时间戳索引的 Series，在 pandas 之外通常表示为 Python 字符串或 `datetime` 对象：

```
In [41]: from datetime import datetime

In [42]: dates = [datetime(2011, 1, 2), datetime(2011, 1, 5),
    ....:           datetime(2011, 1, 7), datetime(2011, 1, 8),
    ....:           datetime(2011, 1, 10), datetime(2011, 1, 12)]

In [43]: ts = pd.Series(np.random.standard_normal(6),
    ....:                index=dates)

In [44]: ts
Out[44]: 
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
In [45]: ts.index
Out[45]:
DatetimeIndex(['2011-01-02', '2011-01-05', '2011-01-07', '2011-01-08',
               '2011-01-10', '2011-01-12'],
              dtype='datetime64[ns]', freq=None)
```

与其他 Series 一样，不同索引的时间序列之间的算术运算会自动按日期对齐：

```
In [46]: ts + ts[::2]
Out[46]:
2011-01-02   -0.409415
2011-01-05          NaN
2011-01-07   -1.038877
2011-01-08          NaN
2011-01-10    3.931561
2011-01-12          NaN
dtype: float64
```

回想一下，`ts[::2]` 选择 `ts` 中的每个第二个元素。
pandas 使用 NumPy 的 `datetime64` 数据类型以纳秒分辨率存储时间戳：

```
In [47]: ts.index.dtype
Out[47]: dtype('<M8[ns]')
```

`DatetimeIndex` 中的标量值是 pandas 的 `Timestamp` 对象：

```
In [48]: stamp = ts.index[0]

In [49]: stamp
Out[49]: Timestamp('2011-01-02 00:00:00')
```

`Timestamp` 可以在任何使用 `datetime` 对象的地方使用。此外，它可以存储频率信息（如果有的话），并且知道如何进行时区转换和其他类型的操作。关于这两点的更多信息将在后面介绍。

### 索引、选择、子集化

当你基于标签索引和选择数据时，时间序列的行为类似于任何其他 `pandas.Series`：

```
In [50]: stamp = ts.index[2]

In [51]: ts[stamp]
Out[51]: -0.5194387150567381
```

为了方便，你也可以传递一个可解释为日期的字符串：

```
In [52]: ts['1/10/2011']
Out[52]: 1.9657805725027142

In [53]: ts['20110110']
Out[53]: 1.9657805725027142
```

对于较长的时间序列，可以传递年份或仅年份和月份来轻松选择数据切片：

```
In [54]: longer_ts = pd.Series(np.random.standard_normal(1000),
    ....:                     index=pd.date_range('1/1/2000',
    ....:                                        periods=1000))

In [55]: longer_ts
Out[55]:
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
```

```
In [56]: longer_ts['2001']
Out[56]:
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

这里，字符串 '2001' 被解释为年份，并选择该时间段。如果你指定月份，这也适用：

```
In [57]: longer_ts['2001-05']
Out[57]:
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
In [58]: ts[datetime(2011, 1, 7):]
Out[58]:
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
2011-01-12    1.393406
dtype: float64
```

由于大多数时间序列数据是按时间顺序排列的，你可以使用时间序列中不存在的时间戳进行切片，以执行范围查询：

```
In [59]: ts
Out[59]:
2011-01-02   -0.204708
2011-01-05    0.478943
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
2011-01-12    1.393406
dtype: float64

In [60]: ts['2011-01-06':'2011-01-11']
Out[60]:
2011-01-07   -0.519439
2011-01-08   -0.555730
2011-01-10    1.965781
dtype: float64
```

与之前一样，你可以传递字符串日期、`datetime` 或时间戳。请记住，以这种方式切片会产生源时间序列的视图，类似于切片 NumPy 数组。这意味着不会复制数据，并且对切片的修改将反映在原始数据中。

有一个等效的实例方法 `truncate`，可以在两个日期之间切片 Series：

```
In [61]: ts.truncate(after='1/9/2011')
Out[61]:
2011-01-02   -0.204708
2011-01-05    0.478943
2011-01-07   -0.519439
2011-01-08   -0.555730
dtype: float64
```

所有这些对于 DataFrame 也同样适用，可以对其行进行索引：

```
In [62]: dates = pd.date_range('1/1/2000', periods=100, freq='W-WED')

In [63]: long_df = pd.DataFrame(np.random.standard_normal((100, 4)),
                                index=dates,
                                columns=['Colorado', 'Texas',
                                         'New York', 'Ohio'])
```

```
In [64]: long_df.loc['5-2001']
Out[64]:
            Colorado     Texas  New York       Ohio
2001-05-02 -0.006045  0.490094 -0.277186 -0.707213
2001-05-09 -0.560107  2.735527  0.927335  1.513906
2001-05-16  0.538600  1.273768  0.667876 -0.969206
2001-05-23  1.676091 -0.817649  0.050188  1.951312
2001-05-30  3.260383  0.963301  1.201206 -1.852001
```

### 具有重复索引的时间序列

在某些应用中，可能有多个数据观测值落在特定的时间戳上。以下是一个示例：

```
In [65]: dates = pd.DatetimeIndex(['1/1/2000', '1/2/2000',
                                  '1/2/2000',
                                  '1/2/2000', '1/3/2000'])

In [66]: dup_ts = pd.Series(np.arange(5), index=dates)

In [67]: dup_ts
Out[67]:
2000-01-01    0
2000-01-02    1
2000-01-02    2
2000-01-02    3
2000-01-03    4
dtype: int64
```

我们可以通过检查其 `is_unique` 属性来判断索引是否唯一：

```
In [68]: dup_ts.index.is_unique
Out[68]: False
```

现在，对这个时间序列进行索引，将根据时间戳是否重复而产生标量值或切片：

```
In [69]: dup_ts['2000-01-03']  # 未重复
Out[69]: 4

In [70]: dup_ts['2000-01-02']  # 重复
Out[70]:
2000-01-02    1
2000-01-02    2
2000-01-02    3
dtype: int64
```

假设你想聚合具有非唯一时间戳的数据。一种方法是使用 `groupby` 并传递 `level=0`（唯一的一级）：

```
In [71]: grouped = dup_ts.groupby(level=0)

In [72]: grouped.mean()
Out[72]:
2000-01-01    0.0
2000-01-02    2.0
2000-01-03    4.0
dtype: float64

In [73]: grouped.count()
Out[73]:
2000-01-01    1
2000-01-02    3
2000-01-03    1
dtype: int64
```

## 11.3 日期范围、频率和移动

pandas 中的通用时间序列被假定为不规则的；也就是说，它们没有固定的频率。对于许多应用来说，这已经足够了。然而，通常更希望相对于固定频率（如每天、每月或每 15 分钟）进行工作，即使这意味着在时间序列中引入缺失值。幸运的是，pandas 拥有一整套标准的时间序列频率和用于重采样（将在本章后面更详细地定义和讨论）、推断频率以及生成固定频率日期范围的工具。例如，你可以通过调用 `resample` 将示例时间序列转换为固定的每日频率：

```
In [74]: ts
Out[74]:
2011-01-02    -0.204708
2011-01-05     0.478943
2011-01-07    -0.519439
2011-01-08    -0.555730
2011-01-10     1.965781
2011-01-12     1.393406
dtype: float64

In [75]: resampler = ts.resample('D')

In [76]: resampler
Out[76]: <pandas.core.resample.DatetimeIndexResampler object at 0x7f0b74aa66b0>
```

字符串 'D' 被解释为每日频率。频率之间的转换或*重采样*是一个足够大的主题，将在后面单独成节（[第 11.6 节，“重采样和频率转换”](https://example.com)）。这里我将向你展示如何使用基础频率及其倍数。

### 生成日期范围

虽然我之前在没有解释的情况下使用过它，但 `pandas.date_range` 负责根据特定频率生成具有指定长度的 `DatetimeIndex`：

```
In [77]: index = pd.date_range('2012-04-01', '2012-06-01')

In [78]: index
Out[78]:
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

默认情况下，`date_range` 生成每日时间戳。如果你只传递开始或结束日期，则必须传递要生成的周期数：

```
In [79]: pd.date_range(start='2012-04-01', periods=20)
Out[79]:
DatetimeIndex(['2012-04-01', '2012-04-02', '2012-04-03', '2012-04-04',
               '2012-04-05', '2012-04-06', '2012-04-07', '2012-04-08',
               '2012-04-09', '2012-04-10', '2012-04-11', '2012-04-12',
               '2012-04-13', '2012-04-14', '2012-04-15', '2012-04-16',
               '2012-04-17', '2012-04-18', '2012-04-19', '2012-04-20'],
              dtype='datetime64[ns]', freq='D')

In [80]: pd.date_range(end='2012-06-01', periods=20)
Out[80]:
DatetimeIndex(['2012-05-13', '2012-05-14', '2012-05-15', '2012-05-16',
               '2012-05-17', '2012-05-18', '2012-05-19', '2012-05-20',
               '2012-05-21', '2012-05-22', '2012-05-23', '2012-05-24',
               '2012-05-25', '2012-05-26', '2012-05-27', '2012-05-28',
               '2012-05-29', '2012-05-30', '2012-05-31', '2012-06-01'],
              dtype='datetime64[ns]', freq='D')
```

开始和结束日期为生成的日期索引定义了严格的边界。例如，如果你想要一个包含每个月最后一个工作日的日期索引，你可以传递 'BM' 频率（月末工作日；更完整的频率列表见表 11-4），并且只有落在日期区间内或边界上的日期才会被包含：

```
In [81]: pd.date_range('2000-01-01', '2000-12-01', freq='BM')
Out[81]: 
DatetimeIndex(['2000-01-31', '2000-02-29', '2000-03-31', '2000-04-28',
               '2000-05-31', '2000-06-30', '2000-07-31', '2000-08-31',
               '2000-09-29', '2000-10-31', '2000-11-30'],
              dtype='datetime64[ns]', freq='BM')
```

#### 表 11-4. 基础时间序列频率（不完整）

| 别名 | 偏移类型 | 描述 |
|---|---|---|
| D | Day | 日历日 |
| B | BusinessDay | 工作日 |
| H | Hour | 小时 |
| T 或 min | Minute | 分钟 |
| S | Second | 秒 |
| L 或 ms | Milli | 毫秒（1/1,000 秒） |
| U | Micro | 微秒（1/1,000,000 秒） |
| M | MonthEnd | 每月最后一个日历日 |
| BM | BusinessMonthEnd | 每月最后一个工作日（工作日） |
| MS | MonthBegin | 每月第一个日历日 |
| BMS | BusinessMonthBegin | 每月第一个工作日 |
| W-MON, W-TUE, ... | Week | 每周在给定星期几（MON, TUE, WED, THU, FRI, SAT, 或 SUN） |
| WOM-1MON, WOM-2MON, ... | WeekOfMonth | 在每月的第一、第二、第三或第四周生成每周日期（例如，WOM-3FRI 表示每月的第三个星期五） |
| Q-JAN, Q-FEB, ... | QuarterEnd | 季度日期，锚定在每个月的最后一个日历日，用于以指定月份（JAN, FEB, MAR, APR, MAY, JUN, JUL, AUG, SEP, OCT, NOV, 或 DEC）结束的年份 |
| BQ-JAN, BQ-FEB, ... | BusinessQuarterEnd | 季度日期，锚定在每个月的最后一个工作日，用于以指定月份结束的年份 |
| QS-JAN, QS-FEB, ... | QuarterBegin | 季度日期，锚定在每个月的第一个日历日，用于以指定月份结束的年份 |
| BQS-JAN, BQS-FEB, ... | BusinessQuarterBegin | 季度日期，锚定在每个月的第一个工作日，用于以指定月份结束的年份 |

| 别名 | 偏移类型 | 描述 |
| :--- | :--- | :--- |
| A-JAN, A-FEB, ... | YearEnd | 以给定月份（JAN, FEB, MAR, APR, MAY, JUN, JUL, AUG, SEP, OCT, NOV, 或 DEC）的最后一天为锚点的年度日期 |
| BA-JAN, BA-FEB, ... | BusinessYearEnd | 以给定月份的最后一个工作日为锚点的年度日期 |
| AS-JAN, AS-FEB, ... | YearBegin | 以给定月份的第一天为锚点的年度日期 |
| BAS-JAN, BAS-FEB, ... | BusinessYearBegin | 以给定月份的第一个工作日为锚点的年度日期 |

`date_range` 默认保留起始或结束时间戳的时间（如果有的话）：

```
In [82]: pd.date_range('2012-05-02 12:56:31', periods=5)
Out[82]:
DatetimeIndex(['2012-05-02 12:56:31', '2012-05-03 12:56:31',
               '2012-05-04 12:56:31', '2012-05-05 12:56:31',
               '2012-05-06 12:56:31'],
              dtype='datetime64[ns]', freq='D')
```

有时你会遇到带有时间信息的起始或结束日期，但希望生成一组按惯例*规范化*到午夜的时间戳。为此，有一个 `normalize` 选项：

```
In [83]: pd.date_range('2012-05-02 12:56:31', periods=5,
       normalize=True)
Out[83]:
DatetimeIndex(['2012-05-02', '2012-05-03', '2012-05-04', '2012-05-05',
               '2012-05-06'],
              dtype='datetime64[ns]', freq='D')
```

### 频率和日期偏移

pandas 中的频率由*基础频率*和乘数组成。基础频率通常通过字符串别名来引用，例如 'M' 表示月度，'H' 表示小时。对于每个基础频率，都有一个称为*日期偏移*的对象。例如，小时频率可以用 `Hour` 类表示：

```
In [84]: from pandas.tseries.offsets import Hour, Minute

In [85]: hour = Hour()

In [86]: hour
Out[86]: <Hour>
```

你可以通过传递一个整数来定义偏移的倍数：

```
In [87]: four_hours = Hour(4)

In [88]: four_hours
Out[88]: <4 * Hours>
```

在大多数应用中，你永远不需要显式创建这些对象之一，而是使用字符串别名，如 'H' 或 '4H'。在基础频率前放置一个整数可以创建倍数：

```
In [89]: pd.date_range('2000-01-01', '2000-01-03 23:59',
                  freq='4h')
Out[89]:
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

许多偏移可以通过加法组合在一起：

```
In [90]: Hour(2) + Minute(30)
Out[90]: <150 * Minutes>
```

类似地，你可以传递频率字符串，如 `1h30min`，它将被有效地解析为相同的表达式：

```
In [91]: pd.date_range('2000-01-01', periods=10, freq='1h30min')
Out[91]:
DatetimeIndex(['2000-01-01 00:00:00', '2000-01-01 01:30:00',
               '2000-01-01 03:00:00', '2000-01-01 04:30:00',
               '2000-01-01 06:00:00', '2000-01-01 07:30:00',
               '2000-01-01 09:00:00', '2000-01-01 10:30:00',
               '2000-01-01 12:00:00', '2000-01-01 13:30:00'],
              dtype='datetime64[ns]', freq='90T')
```

有些频率描述的时间点不是均匀间隔的。例如，`M`（日历月末）和 `BM`（月的最后一个工作日/周末）取决于一个月中的天数，并且在后一种情况下，还取决于该月是否以周末结束。我们将这些称为*锚定偏移*。

请参考表 11-4，了解 pandas 中可用的频率代码和日期偏移类列表。

> **注意**

用户可以定义自己的自定义频率类，以提供 pandas 中不可用的日期逻辑，尽管其完整细节超出了本书的范围。

### 月内周日期

一个有用的频率类是“月内周”，以 `WOM` 开头。这使你可以获取像每月第三个星期五这样的日期：

```
In [92]: rng = pd.date_range('2012-01-01', '2012-09-01',
       freq='WOM-3FRI')

In [93]: list(rng)
Out[93]:
[Timestamp('2012-01-20 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-02-17 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-03-16 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-04-20 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-05-18 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-06-15 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-07-20 00:00:00', freq='WOM-3FRI'),
 Timestamp('2012-08-17 00:00:00', freq='WOM-3FRI')]
```

### 移位（前移和后移）数据

“移位”是指将数据在时间上向前和向后移动。Series 和 DataFrame 都有一个 `shift` 方法，用于进行简单的向前或向后移位，同时保持索引不变：

```
In [94]: ts = pd.Series(np.random.standard_normal(4),
   ....:                 index=pd.date_range('1/1/2000',
   ....:                                     periods=4, freq='M'))
```

```
In [95]: ts
Out[95]:
2000-01-31   -0.066748
2000-02-29    0.838639
2000-03-31   -0.117388
2000-04-30   -0.517795
Freq: M, dtype: float64
```

```
In [96]: ts.shift(2)
Out[96]:
2000-01-31         NaN
2000-02-29         NaN
2000-03-31   -0.066748
2000-04-30    0.838639
Freq: M, dtype: float64
```

```
In [97]: ts.shift(-2)
Out[97]:
2000-01-31   -0.117388
2000-02-29   -0.517795
2000-03-31         NaN
2000-04-30         NaN
Freq: M, dtype: float64
```

当我们这样移位时，会在时间序列的开始或结束处引入缺失数据。

`shift` 的一个常见用途是计算时间序列或作为 DataFrame 列的多个时间序列的连续百分比变化。这表示为：

```
ts / ts.shift(1) - 1
```

因为简单的移位会保持索引不变，所以一些数据会被丢弃。因此，如果频率是已知的，可以将其传递给 `shift` 以推进时间戳，而不仅仅是数据：

```
In [98]: ts.shift(2, freq='M')
Out[98]:
2000-03-31   -0.066748
2000-04-30    0.838639
2000-05-31   -0.117388
2000-06-30   -0.517795
Freq: M, dtype: float64
```

也可以传递其他频率，为你如何前移和后移数据提供一些灵活性：

```
In [99]: ts.shift(3, freq='D')
Out[99]:
2000-02-03   -0.066748
2000-03-03    0.838639
2000-04-03   -0.117388
2000-05-03   -0.517795
dtype: float64
```

```
In [100]: ts.shift(1, freq='90T')
Out[100]:
2000-01-31 01:30:00   -0.066748
2000-02-29 01:30:00    0.838639
2000-03-31 01:30:00   -0.117388
2000-04-30 01:30:00   -0.517795
dtype: float64
```

这里的 `T` 代表分钟。请注意，这里的 `freq` 参数表示应用于时间戳的偏移量，但它不会改变数据的底层频率（如果有的话）。

### 使用偏移量移位日期

pandas 日期偏移也可以与 `datetime` 或 `Timestamp` 对象一起使用：

```
In [101]: from pandas.tseries.offsets import Day, MonthEnd

In [102]: now = datetime(2011, 11, 17)

In [103]: now + 3 * Day()
Out[103]: Timestamp('2011-11-20 00:00:00')
```

如果你添加一个锚定偏移量，如 `MonthEnd`，第一个增量会将日期“向前滚动”到根据频率规则的下一个日期：

```
In [104]: now + MonthEnd()
Out[104]: Timestamp('2011-11-30 00:00:00')

In [105]: now + MonthEnd(2)
Out[105]: Timestamp('2011-12-31 00:00:00')
```

锚定偏移量可以通过简单地使用它们的 `rollforward` 和 `rollback` 方法来显式地“滚动”日期向前或向后：

```
In [106]: offset = MonthEnd()

In [107]: offset.rollforward(now)
Out[107]: Timestamp('2011-11-30 00:00:00')

In [108]: offset.rollback(now)
Out[108]: Timestamp('2011-10-31 00:00:00')
```

日期偏移的一个创造性用法是将这些方法与 `groupby` 一起使用：

```
In [109]: ts = pd.Series(np.random.standard_normal(20),
     .....:                index=pd.date_range('1/15/2000',
     .....:                                    periods=20, freq='4d'))

In [110]: ts
Out[110]:
2000-01-15   -0.116696
2000-01-19    2.389645
2000-01-23   -0.932454
2000-01-27   -0.229331
```

当然，一个更简单快捷的方法是使用`resample`（我们将在第11.6节“重采样与频率转换”中更深入地讨论）：

```
In [112]: ts.resample('M').mean()
Out[112]:
2000-01-31   -0.005833
2000-02-29    0.015894
2000-03-31    0.150209
Freq: M, dtype: float64
```

## 11.4 时区处理

处理时区可能是时间序列操作中最令人不快的部分之一。因此，许多时间序列用户选择使用*协调世界时*或*UTC*来处理时间序列，这是一个与地理位置无关的国际标准。时区表示为与UTC的偏移量；例如，纽约在夏令时期间比UTC晚四小时，一年中的其余时间则晚五小时。

在Python中，时区信息来自第三方`pytz`库（可通过pip或conda安装），它公开了*Olson数据库*，这是一个世界时区信息的汇编。这对于历史数据尤为重要，因为夏令时（DST）转换日期（甚至UTC偏移量）已根据地区法律多次更改。在美国，自1900年以来，夏令时转换时间已更改多次！

关于`pytz`库的详细信息，您需要查阅该库的文档。就本书而言，pandas封装了`pytz`的功能，因此您可以忽略其API，除了时区名称。时区名称可以在交互式环境和文档中找到：

```
In [113]: import pytz

In [114]: pytz.common_timezones[-5:]
Out[114]: ['US/Eastern', 'US/Hawaii', 'US/Mountain',
          'US/Pacific', 'UTC']
```

要从`pytz`获取时区对象，请使用`pytz.timezone`：

```
In [115]: tz = pytz.timezone('America/New_York')

In [116]: tz
Out[116]: <DstTzInfo 'America/New_York' LMT-1 day, 19:04:00 STD>
```

pandas中的方法将接受时区名称或这些对象。

### 时区本地化和转换

默认情况下，pandas中的时间序列是*时区无关的*。例如，考虑以下时间序列：

```
In [117]: rng = pd.date_range('3/9/2012 9:30', periods=6,
                     freq='D')

In [118]: ts = pd.Series(np.random.standard_normal(len(rng)),
            index=rng)

In [119]: ts
Out[119]:
2012-03-09 09:30:00   -0.202469
2012-03-10 09:30:00    0.050718
2012-03-11 09:30:00    0.639869
2012-03-12 09:30:00    0.597594
2012-03-13 09:30:00   -0.797246
2012-03-14 09:30:00    0.472879
Freq: D, dtype: float64
```

索引的`tz`字段为None：

```
In [120]: print(ts.index.tz)
None
```

可以生成设置了时区的日期范围：

```
In [121]: pd.date_range('3/9/2012 9:30', periods=10, freq='D',
            tz='UTC')
Out[121]:
DatetimeIndex(['2012-03-09 09:30:00+00:00', '2012-03-10 09:30:00+00:00',
               '2012-03-11 09:30:00+00:00', '2012-03-12 09:30:00+00:00',
               '2012-03-13 09:30:00+00:00', '2012-03-14 09:30:00+00:00',
               '2012-03-15 09:30:00+00:00', '2012-03-16 09:30:00+00:00',
               '2012-03-17 09:30:00+00:00', '2012-03-18 09:30:00+00:00'],
              dtype='datetime64[ns, UTC]', freq='D')
```

从无关时区到*本地化*（重新解释为在特定时区观察到）的转换由`tz_localize`方法处理：

```
In [122]: ts
Out[122]:
2012-03-09 09:30:00   -0.202469
2012-03-10 09:30:00    0.050718
2012-03-11 09:30:00    0.639869
2012-03-12 09:30:00    0.597594
2012-03-13 09:30:00    -0.797246
2012-03-14 09:30:00     0.472879
Freq: D, dtype: float64

In [123]: ts_utc = ts.tz_localize('UTC')

In [124]: ts_utc
Out[124]:
2012-03-09 09:30:00+00:00    -0.202469
2012-03-10 09:30:00+00:00     0.050718
2012-03-11 09:30:00+00:00     0.639869
2012-03-12 09:30:00+00:00     0.597594
2012-03-13 09:30:00+00:00    -0.797246
2012-03-14 09:30:00+00:00     0.472879
Freq: D, dtype: float64

In [125]: ts_utc.index
Out[125]:
DatetimeIndex(['2012-03-09 09:30:00+00:00', '2012-03-10 09:30:00+00:00',
               '2012-03-11 09:30:00+00:00', '2012-03-12 09:30:00+00:00',
               '2012-03-13 09:30:00+00:00', '2012-03-14 09:30:00+00:00'],
              dtype='datetime64[ns, UTC]', freq='D')
```

一旦时间序列被本地化到特定时区，就可以使用`tz_convert`将其转换为另一个时区：

```
In [126]: ts_utc.tz_convert('America/New_York')
Out[126]:
2012-03-09 04:30:00-05:00    -0.202469
2012-03-10 04:30:00-05:00     0.050718
2012-03-11 05:30:00-04:00     0.639869
2012-03-12 05:30:00-04:00     0.597594
2012-03-13 05:30:00-04:00    -0.797246
2012-03-14 05:30:00-04:00     0.472879
Freq: D, dtype: float64
```

对于前面跨越`America/New_York`时区夏令时转换的时间序列，我们可以将其本地化到美国东部时间，然后转换为，例如，UTC或柏林时间：

```
In [127]: ts_eastern = ts.tz_localize('America/New_York')

In [128]: ts_eastern.tz_convert('UTC')
Out[128]:
2012-03-09 14:30:00+00:00    -0.202469
2012-03-10 14:30:00+00:00     0.050718
2012-03-11 13:30:00+00:00     0.639869
2012-03-12 13:30:00+00:00     0.597594
2012-03-13 13:30:00+00:00    -0.797246
2012-03-14 13:30:00+00:00     0.472879
dtype: float64

In [129]: ts_eastern.tz_convert('Europe/Berlin')
Out[129]:
2012-03-09 15:30:00+01:00    -0.202469
2012-03-10 15:30:00+01:00     0.050718
2012-03-11 14:30:00+01:00     0.639869
2012-03-12 14:30:00+01:00     0.597594
2012-03-13 14:30:00+01:00    -0.797246
2012-03-14 14:30:00+01:00     0.472879
dtype: float64
```

`tz_localize`和`tz_convert`也是`DatetimeIndex`的实例方法：

```
In [130]: ts.index.tz_localize('Asia/Shanghai')
Out[130]:
DatetimeIndex(['2012-03-09 09:30:00+08:00', '2012-03-10 09:30:00+08:00',
               '2012-03-11 09:30:00+08:00', '2012-03-12 09:30:00+08:00',
               '2012-03-13 09:30:00+08:00', '2012-03-14 09:30:00+08:00'],
              dtype='datetime64[ns, Asia/Shanghai]', freq=None)
```

> **注意**
> 本地化无关时间戳还会检查夏令时转换附近是否存在歧义或不存在的时间。

### 使用时区感知时间戳对象的操作

与时间序列和日期范围类似，单个`Timestamp`对象同样可以从无关时区本地化到时区感知，并从一个时区转换到另一个时区：

```
In [131]: stamp = pd.Timestamp('2011-03-12 04:00')

In [132]: stamp_utc = stamp.tz_localize('utc')

In [133]: stamp_utc.tz_convert('America/New_York')
Out[133]: Timestamp('2011-03-11 23:00:00-0500',
              tz='America/New_York')
```

您也可以在创建`Timestamp`时传递时区：

```
In [134]: stamp_moscow = pd.Timestamp('2011-03-12 04:00',
              tz='Europe/Moscow')

In [135]: stamp_moscow
Out[135]: Timestamp('2011-03-12 04:00:00+0300',
              tz='Europe/Moscow')
```

时区感知的`Timestamp`对象内部存储一个UTC时间戳值，表示自Unix纪元（1970年1月1日）以来的纳秒数；此UTC值在时区转换之间是不变的：

```
In [136]: stamp_utc.value
Out[136]: 1299902400000000000

In [137]: stamp_utc.tz_convert('America/New_York').value
Out[137]: 1299902400000000000
```

在使用pandas的`DateOffset`对象执行时间算术时，pandas会在可能的情况下尊重夏令时转换。这里我们构造发生在夏令时转换之前（向前和向后）的时间戳。首先，转换到夏令时前30分钟：

```
In [138]: from pandas.tseries.offsets import Hour

In [139]: stamp = pd.Timestamp('2012-03-11 01:30',
              tz='US/Eastern')
```

In [140]: stamp
Out[140]: Timestamp('2012-03-11 01:30:00-0500', tz='US/Eastern')

In [141]: stamp + Hour()
Out[141]: Timestamp('2012-03-11 03:30:00-0400', tz='US/Eastern')

然后，在夏令时结束前90分钟：

In [142]: stamp = pd.Timestamp('2012-11-04 00:30',
        tz='US/Eastern')

In [143]: stamp
Out[143]: Timestamp('2012-11-04 00:30:00-0400', tz='US/Eastern')

In [144]: stamp + 2 * Hour()
Out[144]: Timestamp('2012-11-04 01:30:00-0500', tz='US/Eastern')

### 不同时区之间的运算

如果将两个具有不同时区的时间序列合并，结果将是UTC。由于时间戳在底层是以UTC存储的，这是一个直接的操作，不需要进行任何转换：

In [145]: rng = pd.date_range('3/7/2012 9:30', periods=10,
        freq='B')

In [146]: ts = pd.Series(np.random.standard_normal(len(rng)),
        index=rng)

In [147]: ts
Out[147]:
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

In [148]: ts1 = ts[:7].tz_localize('Europe/London')

In [149]: ts2 = ts1[2:].tz_convert('Europe/Moscow')

In [150]: result = ts1 + ts2

In [151]: result.index
Out[151]:
DatetimeIndex(['2012-03-07 09:30:00+00:00', '2012-03-08
09:30:00+00:00',
               '2012-03-09 09:30:00+00:00', '2012-03-12
09:30:00+00:00',
               '2012-03-13 09:30:00+00:00', '2012-03-14
09:30:00+00:00',
               '2012-03-15 09:30:00+00:00'],
              dtype='datetime64[ns, UTC]', freq=None)

不支持时区无关数据和时区感知数据之间的运算，这将引发异常。

## 11.5 时期与时期算术

*时期*代表时间跨度，如天、月、季度或年。`Period`类表示这种数据类型，需要一个字符串或整数以及表11-4中的频率：

In [152]: p = pd.Period(2007, freq='A-DEC')

In [153]: p
Out[153]: Period('2007', 'A-DEC')

在这种情况下，`Period`对象表示从2007年1月1日到2007年12月31日的完整时间跨度（包含首尾）。方便的是，对时期进行整数加减运算的效果是按其频率进行移位：

In [154]: p + 5
Out[154]: Period('2012', 'A-DEC')

In [155]: p - 2
Out[155]: Period('2005', 'A-DEC')

如果两个时期具有相同的频率，它们的差值是作为日期偏移量的单位数：

In [156]: pd.Period('2014', freq='A-DEC') - p
Out[156]: <7 * YearEnds: month=12>

可以使用`period_range`函数构建常规的时期范围：

In [157]: rng = pd.period_range('2000-01-01', '2000-06-30',
                             freq='M')

In [158]: rng
Out[158]: PeriodIndex(['2000-01', '2000-02', '2000-03', '2000-04',
            '2000-05', '2000-06'], dtype='period[M]', freq='M')

`PeriodIndex`类存储一系列时期，可以作为任何pandas数据结构的轴索引：

In [159]: pd.Series(np.random.standard_normal(6), index=rng)
Out[159]:
2000-01   -0.514551
2000-02   -0.559782
2000-03   -0.783408
2000-04   -1.797685
2000-05   -0.172670
2000-06    0.680215
Freq: M, dtype: float64

如果你有一个字符串数组，也可以使用`PeriodIndex`类，其所有值都是时期：

In [160]: values = ['2001Q3', '2002Q2', '2003Q1']

In [161]: index = pd.PeriodIndex(values, freq='Q-DEC')

In [162]: index
Out[162]: PeriodIndex(['2001Q3', '2002Q2', '2003Q1'],
            dtype='period[Q-DEC]', freq='Q-DEC')

### 时期频率转换

时期和`PeriodIndex`对象可以使用其`asfreq`方法转换为另一种频率。例如，假设我们有一个年份时期，希望将其转换为月份时期，可以是年初或年末。可以这样做：

In [163]: p = pd.Period('2007', freq='A-DEC')

In [164]: p
Out[164]: Period('2007', 'A-DEC')

In [165]: p.asfreq('M', how='start')
Out[165]: Period('2007-01', 'M')

In [166]: p.asfreq('M', how='end')
Out[166]: Period('2007-12', 'M')

你可以将`Period('2007', 'A-DEC')`视为一种指向时间跨度的游标，该跨度按月份时期细分。参见图11-1的说明。对于在非12月结束的*财政年度*，相应的月份子时期是不同的：

In [167]: p = pd.Period('2007', freq='A-JUN')

In [168]: p
Out[168]: Period('2007', 'A-JUN')

In [169]: p.asfreq('M', 'start')
Out[169]: Period('2006-07', 'M')

In [170]: p.asfreq('M', 'end')
Out[170]: Period('2007-06', 'M')

![](img/e0aed924a7c8ad029619b83820f6e774_504_0.png)

图11-1. 时期频率转换示意图

当你从高频转换为低频时，pandas根据子时期“所属”的位置来确定超时期。例如，在A-JUN频率中，2007年8月实际上是2008年时期的一部分：

In [171]: p = pd.Period('Aug-2007', 'M')

In [172]: p.asfreq('A-JUN')
Out[172]: Period('2008', 'A-JUN')

整个`PeriodIndex`对象或时间序列可以使用相同的语义进行类似转换：

In [173]: rng = pd.period_range('2006', '2009', freq='A-DEC')

In [174]: ts = pd.Series(np.random.standard_normal(len(rng)),
                index=rng)

In [175]: ts
Out[175]:
2006    1.607578
2007    0.200381
2008   -0.834068
2009   -0.302988
Freq: A-DEC, dtype: float64

In [176]: ts.asfreq('M', how='start')
Out[176]:
2006-01    1.607578
2007-01    0.200381
2008-01   -0.834068
2009-01   -0.302988
Freq: M, dtype: float64

这里，年份时期被替换为对应于每个年份时期第一个月的月份时期。如果我们想要每年的最后一个工作日，可以使用'B'频率并指明我们想要时期的结束：

In [177]: ts.asfreq('B', how='end')
Out[177]:
2006-12-29    1.607578
2007-12-31    0.200381
2008-12-31   -0.834068
2009-12-31   -0.302988
Freq: B, dtype: float64

### 季度时期频率

季度数据在会计、金融和其他领域是标准的。许多季度数据是相对于财政年度末报告的，通常是该年12个月中某个月的最后一个日历日或工作日。因此，时期2012Q4根据财政年度末的不同而有不同的含义。pandas支持所有12种可能的季度频率，从Q-JAN到Q-DEC：

In [178]: p = pd.Period('2012Q4', freq='Q-JAN')

In [179]: p
Out[179]: Period('2012Q4', 'Q-JAN')

在财政年度于1月结束的情况下，2012Q4从11月持续到次年1月，你可以通过转换为日频率来验证。参见图11-2的说明。

![](img/e0aed924a7c8ad029619b83820f6e774_506_0.png)

In [180]: p.asfreq('D', 'start')
Out[180]: Period('2011-11-01', 'D')

In [181]: p.asfreq('D', 'end')
Out[181]: Period('2012-01-31', 'D')

因此，可以进行方便的时期算术运算；例如，要获取季度倒数第二个工作日下午4点的时间戳，可以这样做：

In [182]: p4pm = (p.asfreq('B', 'e') - 1).asfreq('T', 's') + 16 * 60

In [183]: p4pm
Out[183]: Period('2012-01-30 16:00', 'T')

In [184]: p4pm.to_timestamp()
Out[184]: Timestamp('2012-01-30 16:00:00')

你可以使用`period_range`生成季度范围。算术运算也是相同的：

In [185]: rng = pd.period_range('2011Q3', '2012Q4', freq='Q-JAN')

In [186]: ts = pd.Series(np.arange(len(rng)), index=rng)

In [187]: ts
Out[187]:
2011Q3    0
2011Q4    1
2012Q1    2
2012Q2    3
2012Q3    4
2012Q4    5
Freq: Q-JAN, dtype: int64

In [188]: new_rng = (rng.asfreq('B', 'e') - 1).asfreq('T', 's') + 16 * 60

In [189]: ts.index = new_rng.to_timestamp()

In [190]: ts
Out[190]:
2010-10-28 16:00:00    0
2011-01-28 16:00:00    1
2011-04-28 16:00:00    2
2011-07-28 16:00:00    3
2011-10-28 16:00:00    4
2012-01-30 16:00:00    5
dtype: int64

### 将时间戳转换为时期（及反向转换）

通过时间戳索引的Series和DataFrame对象可以使用`to_period`方法转换为时期：

```
In [191]: rng = pd.date_range('2000-01-01', periods=3, freq='M')

In [192]: ts = pd.Series(np.random.standard_normal(3), index=rng)

In [193]: ts
Out[193]:
2000-01-31    1.663261
2000-02-29   -0.996206
2000-03-31    1.521760
Freq: M, dtype: float64

In [194]: pts = ts.to_period()

In [195]: pts
Out[195]:
2000-01    1.663261
2000-02   -0.996206
2000-03    1.521760
Freq: M, dtype: float64
```

由于时期指的是不重叠的时间段，对于给定的频率，一个时间戳只能属于一个时期。虽然新的`PeriodIndex`的频率默认是从时间戳推断出来的，但你可以指定任何你想要的频率。结果中出现重复的时期也没有问题：

```
In [196]: rng = pd.date_range('1/29/2000', periods=6, freq='D')

In [197]: ts2 = pd.Series(np.random.standard_normal(6),
    index=rng)

In [198]: ts2
Out[198]:
2000-01-29    0.244175
2000-01-30    0.423331
2000-01-31   -0.654040
2000-02-01    2.089154
2000-02-02   -0.060220
2000-02-03   -0.167933
Freq: D, dtype: float64
```

```
In [199]: ts2.to_period('M')
Out[199]:
2000-01    0.244175
2000-01    0.423331
2000-01   -0.654040
2000-02    2.089154
2000-02   -0.060220
2000-02   -0.167933
Freq: M, dtype: float64
```

要转换回时间戳，可以使用`to_timestamp`方法，它返回一个DatetimeIndex：

```
In [200]: pts = ts2.to_period()

In [201]: pts
Out[201]:
2000-01-29    0.244175
2000-01-30    0.423331
2000-01-31   -0.654040
2000-02-01    2.089154
2000-02-02   -0.060220
2000-02-03   -0.167933
Freq: D, dtype: float64

In [202]: pts.to_timestamp(how='end')
Out[202]:
2000-01-29 23:59:59.999999999    0.244175
2000-01-30 23:59:59.999999999    0.423331
2000-01-31 23:59:59.999999999   -0.654040
2000-02-01 23:59:59.999999999    2.089154
2000-02-02 23:59:59.999999999   -0.060220
2000-02-03 23:59:59.999999999   -0.167933
Freq: D, dtype: float64
```

### 从数组创建PeriodIndex

固定频率的数据集有时会将时间段信息分散存储在多个列中。例如，在这个宏观经济数据集中，年份和季度位于不同的列：

```
In [203]: data = pd.read_csv('examples/macrodata.csv')

In [204]: data.head(5)
```

```
Out[204]:
      year  quarter    realgdp  realcons  realinv  realgovt  realdpi    cpi
0  1959.0      1.0   2710.349  1707.4  286.898   470.045  1886.9  28.98
1  1959.0      2.0   2778.801  1733.7  310.859   481.301  1919.7  29.15
2  1959.0      3.0   2775.488  1751.8  289.226   491.260  1916.4  29.35
3  1959.0      4.0   2785.204  1753.7  299.356   484.052  1931.3  29.37
4  1960.0      1.0   2847.699  1770.5  331.722   462.199  1955.5  29.54

      m1  tbilrate  unemp      pop  infl  realint
0  139.7      2.82    5.8  177.146  0.00     0.00
1  141.7      3.08    5.1  177.830  2.34     0.74
2  140.5      3.82    5.3  178.657  2.74     1.09
3  140.0      4.33    5.6  179.386  0.27     4.06
4  139.6      3.50    5.2  180.007  2.31     1.19
```

```
In [205]: data.year
Out[205]:
0      1959.0
1      1959.0
2      1959.0
3      1959.0
4      1960.0
      ...
198    2008.0
199    2008.0
200    2009.0
201    2009.0
202    2009.0
Name: year, Length: 203, dtype: float64
```

```
In [206]: data.quarter
Out[206]:
0      1.0
1      2.0
2      3.0
3      4.0
4      1.0
      ...
198    3.0
199    4.0
200    1.0
201    2.0
202    3.0
Name: quarter, Length: 203, dtype: float64
```

通过将这些数组与频率一起传递给`PeriodIndex`，你可以将它们组合起来形成DataFrame的索引：

```
In [207]: index = pd.PeriodIndex(year=data.year,
   ...:                     quarter=data.quarter,
   ...:                     freq='Q-DEC')

In [208]: index
Out[208]:
PeriodIndex(['1959Q1', '1959Q2', '1959Q3', '1959Q4', '1960Q1',
            '1960Q2',
            '1960Q3', '1960Q4', '1961Q1', '1961Q2',
            ...,
            '2007Q2', '2007Q3', '2007Q4', '2008Q1', '2008Q2',
            '2008Q3',
            '2008Q4', '2009Q1', '2009Q2', '2009Q3'],
           dtype='period[Q-DEC]', length=203)

In [209]: data.index = index

In [210]: data.infl
Out[210]:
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

## 11.6 重采样和频率转换

*重采样*指的是将时间序列从一个频率转换为另一个频率的过程。将高频数据聚合到低频称为*降采样*，而将低频转换为高频则称为*升采样*。并非所有的重采样都属于这两类；例如，将W-WED（周三周频）转换为W-FRI既不是升采样也不是降采样。

pandas对象配备了一个`resample`方法，它是所有频率转换的核心函数。`resample`的API与`groupby`类似；你调用`resample`来对数据进行分组，然后调用一个聚合函数：

```
In [211]: rng = pd.date_range('2000-01-01', periods=100,
                  freq='D')

In [212]: ts = pd.Series(np.random.standard_normal(len(rng)),
                  index=rng)

In [213]: ts
Out[213]:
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

In [214]: ts.resample('M').mean()
Out[214]:
2000-01-31   -0.165893
2000-02-29    0.078606
2000-03-31    0.223811
2000-04-30   -0.063643
Freq: M, dtype: float64

In [215]: ts.resample('M', kind='period').mean()
Out[215]:
2000-01   -0.165893
2000-02    0.078606
2000-03    0.223811
2000-04   -0.063643
Freq: M, dtype: float64
```

`resample`是一个灵活的方法，可用于处理大型时间序列。以下各节中的示例说明了其语义和用法。表11-5总结了其部分选项。

### 表11-5. Resample方法参数

| 参数 | 描述 |
| :--- | :--- |
| `rule` | 字符串、DateOffset或Timedelta，表示所需的重采样频率（例如，'M'、'5min'或`Second(15)`） |
| `axis` | 重采样的轴；默认axis=0 |
| `fill_method` | 升采样时如何插值，如'ffill'或'bfill'；默认不进行插值 |
| `closed` | 在降采样中，每个区间的哪一端是闭合的（包含的），'right'或'left' |
| `label` | 在降采样中，如何标记聚合结果，使用'right'或'left'的区间边缘（例如，9:30到9:35的五分钟区间可以标记为9:30或9:35） |
| `limit` | 向前或向后填充时，要填充的最大时期数 |
| `kind` | 聚合到时期（'period'）或时间戳（'timestamp'）；默认为时间序列索引的类型 |
| `convention` | 重采样时期时，将低频时期转换为高频的约定（'start'或'end'）；默认为'start' |
| `origin` | 用于确定重采样区间边缘的“基准”时间戳。也可以是'epoch'、'start'、'start_day'、'end'或'end_day'之一。完整详情请参见`resample`文档字符串。 |
| `offset` | 添加到原点的偏移时间增量，默认为None |

### 降采样

*降采样*是将数据聚合到规则的、更低的频率。你聚合的数据不需要是固定频率的；所需的频率定义了用于将时间序列切片成块进行聚合的*区间边缘*。例如，要转换为月度，'M'或'BM'，你需要将数据切分成一个月的时间段。每个区间被称为*半开*的；一个数据点只能属于一个区间，并且这些区间的并集必须构成整个时间框架。使用`resample`进行降采样时，需要考虑几件事：

- 每个区间的哪一侧是*闭合的*
- 如何标记每个聚合的区间，使用区间的开始还是结束

为了说明，让我们看一些一分钟频率的数据：

```
In [216]: rng = pd.date_range('2000-01-01', periods=12, freq='T')

In [217]: ts = pd.Series(np.arange(12), index=rng)

In [218]: ts
Out[218]:
2000-01-01 00:00:00    0
2000-01-01 00:01:00    1
2000-01-01 00:02:00    2
2000-01-01 00:03:00    3
2000-01-01 00:04:00    4
2000-01-01 00:05:00    5
2000-01-01 00:06:00    6
2000-01-01 00:07:00    7
2000-01-01 00:08:00    8
2000-01-01 00:09:00    9
2000-01-01 00:10:00   10
2000-01-01 00:11:00   11
Freq: T, dtype: int64
```

假设你想通过计算每组的总和，将这些数据聚合成五分钟的块或*柱*：

```
In [219]: ts.resample('5min').sum()
Out[219]:
```

你传入的频率定义了以五分钟为增量的区间边界。对于此频率，默认情况下*左*区间边界是包含的，因此`00:00`值包含在`00:00`到`00:05`的区间内。¹

```
In [220]: ts.resample('5min', closed='right').sum()
Out[220]:
1999-12-31 23:55:00     0
2000-01-01 00:00:00    15
2000-01-01 00:05:00    40
2000-01-01 00:10:00    11
Freq: 5T, dtype: int64
```

生成的时间序列由每个区间左侧的时间戳标记。通过传入`label='right'`，你可以用右侧区间边界来标记它们：

```
In [221]: ts.resample('5min', closed='right',
    label='right').sum()
Out[221]:
2000-01-01 00:00:00     0
2000-01-01 00:05:00    15
2000-01-01 00:10:00    40
2000-01-01 00:15:00    11
Freq: 5T, dtype: int64
```

有关分钟频率数据重采样为五分钟频率的示例，请参见**图11-3**。

![](img/e0aed924a7c8ad029619b83820f6e774_516_0.png)

![](img/e0aed924a7c8ad029619b83820f6e774_516_1.png)

图11-3. 闭合、标签约定的五分钟重采样示意图

最后，你可能希望将结果索引偏移一定量，例如从右边界减去一秒，以更清楚地表明时间戳指的是哪个区间。为此，请向结果索引添加一个偏移量：

```
In [222]: from pandas.tseries.frequencies import to_offset

In [223]: result = ts.resample('5min', closed='right',
    label='right').sum()

In [224]: result.index = result.index + to_offset('-1s')

In [225]: result
Out[225]:
1999-12-31 23:59:59     0
2000-01-01 00:04:59    15
2000-01-01 00:09:59    40
2000-01-01 00:14:59    11
Freq: 5T, dtype: int64
```

### 开盘-最高-最低-收盘 (OHLC) 重采样

在金融领域，一种流行的时间序列聚合方式是为每个时间桶计算四个值：第一个值（开盘价）、最后一个值（收盘价）、最大值（最高价）和最小值（最低价）。通过使用`ohlc`聚合函数，你将获得一个包含这四列聚合值的DataFrame，这些值在单次函数调用中被高效计算：

```
In [226]: ts.resample('5min').ohlc()
Out[226]:
                open  high  low  close
2000-01-01 00:00:00     0     4    0      4
2000-01-01 00:05:00     5     9    5      9
2000-01-01 00:10:00    10    11   10     11
```

### 上采样与插值

上采样是从低频率转换到高频率，无需进行聚合。让我们考虑一个包含一些周数据的DataFrame：

```
In [227]: frame = pd.DataFrame(np.random.standard_normal((2, 4)),
    index=pd.date_range('1/1/2000',
                        periods=2,
                        freq='W-WED'),
    columns=['Colorado', 'Texas', 'New York', 'Ohio'])

In [228]: frame
Out[228]:
            Colorado     Texas  New York      Ohio
2000-01-05 -0.896431  0.677263  0.036503  0.087102
2000-01-12 -0.046662  0.927238  0.482284 -0.867130
```

当你对这些数据使用聚合函数时，每个组只有一个值，缺失值会导致空隙。我们使用`asfreq`方法转换到更高频率，而不进行任何聚合：

```
In [229]: df_daily = frame.resample('D').asfreq()

In [230]: df_daily
Out[230]:
          Colorado      Texas  New York       Ohio
2000-01-05 -0.896431  0.677263  0.036503  0.087102
2000-01-06       NaN       NaN       NaN       NaN
2000-01-07       NaN       NaN       NaN       NaN
2000-01-08       NaN       NaN       NaN       NaN
2000-01-09       NaN       NaN       NaN       NaN
2000-01-10       NaN       NaN       NaN       NaN
2000-01-11       NaN       NaN       NaN       NaN
2000-01-12 -0.046662  0.927238  0.482284 -0.867130
```

假设你想在非周三的日期向前填充每个周值。`fillna`和`reindex`方法中可用的相同填充或插值方法也适用于重采样：

```
In [231]: frame.resample('D').ffill()
Out[231]:
          Colorado      Texas  New York       Ohio
2000-01-05 -0.896431  0.677263  0.036503  0.087102
2000-01-06 -0.896431  0.677263  0.036503  0.087102
2000-01-07 -0.896431  0.677263  0.036503  0.087102
2000-01-08 -0.896431  0.677263  0.036503  0.087102
2000-01-09 -0.896431  0.677263  0.036503  0.087102
2000-01-10 -0.896431  0.677263  0.036503  0.087102
2000-01-11 -0.896431  0.677263  0.036503  0.087102
2000-01-12 -0.046662  0.927238  0.482284 -0.867130
```

你同样可以选择只向前填充特定数量的周期，以限制使用观测值的延续距离：

```
In [232]: frame.resample('D').ffill(limit=2)
Out[232]:
          Colorado      Texas  New York       Ohio
2000-01-05 -0.896431  0.677263  0.036503  0.087102
2000-01-06 -0.896431  0.677263  0.036503  0.087102
2000-01-07 -0.896431  0.677263  0.036503  0.087102
2000-01-08       NaN       NaN       NaN       NaN
2000-01-09       NaN       NaN       NaN       NaN
2000-01-10       NaN       NaN       NaN       NaN
2000-01-11       NaN       NaN       NaN       NaN
2000-01-12 -0.046662  0.927238  0.482284 -0.867130
```

值得注意的是，新的日期索引完全不必与旧索引重叠：

```
In [233]: frame.resample('W-THU').ffill()
Out[233]:
          Colorado     Texas  New York      Ohio
2000-01-06 -0.896431  0.677263  0.036503  0.087102
2000-01-13 -0.046662  0.927238  0.482284 -0.867130
```

### 使用周期进行重采样

对周期索引的数据进行重采样与时间戳类似：

```
In [234]: frame = pd.DataFrame(np.random.standard_normal((24, 4)),
    index=pd.period_range('1-2000',
                          '12-2001',
                          freq='M'),
    columns=['Colorado', 'Texas', 'New York', 'Ohio'])

In [235]: frame[:5]
Out[235]:
          Colorado     Texas  New York      Ohio
2000-01  0.493841 -0.155434  1.397286  1.507055
2000-02 -1.179442  0.443171  1.395676 -0.529658
2000-03  0.787358  0.248845  0.743239  1.267746
2000-04  1.302395 -0.272154 -0.051532 -0.467740
2000-05 -1.040816  0.426419  0.312945 -1.115689
```

```
In [236]: annual_frame = frame.resample('A-DEC').mean()

In [237]: annual_frame
Out[237]:
          Colorado     Texas  New York      Ohio
2000      0.556703  0.016631  0.111873 -0.027445
2001      0.046303  0.163344  0.251503 -0.157276
```

上采样更为复杂，因为就像`asfreq`方法一样，你必须在重采样前决定将值放置在新频率时间跨度的哪一端。`convention`参数默认为'start'，但也可以是'end'：

```
# Q-DEC: 季度，年份在十二月结束
In [238]: annual_frame.resample('Q-DEC').ffill()
Out[238]:
          Colorado     Texas  New York      Ohio
2000Q1  0.556703  0.016631  0.111873 -0.027445
2000Q2  0.556703  0.016631  0.111873 -0.027445
2000Q3  0.556703  0.016631  0.111873 -0.027445
2000Q4  0.556703  0.016631  0.111873 -0.027445
2001Q1  0.046303  0.163344  0.251503 -0.157276
2001Q2  0.046303  0.163344  0.251503 -0.157276
2001Q3  0.046303  0.163344  0.251503 -0.157276
2001Q4  0.046303  0.163344  0.251503 -0.157276
```

```
In [239]: annual_frame.resample('Q-DEC',
    convention='end').ffill()
Out[239]:
          Colorado       Texas  New York        Ohio
2000Q4  0.556703  0.016631  0.111873 -0.027445
2001Q1  0.556703  0.016631  0.111873 -0.027445
2001Q2  0.556703  0.016631  0.111873 -0.027445
2001Q3  0.556703  0.016631  0.111873 -0.027445
2001Q4  0.046303  0.163344  0.251503 -0.157276
```

由于周期指的是时间跨度，关于上采样和下采样的规则更为严格：

- 在下采样中，目标频率必须是源频率的*子周期*。
- 在上采样中，目标频率必须是源频率的*超周期*。

如果这些规则不满足，将引发异常。这主要影响季度、年度和周频率；例如，`Q-MAR`定义的时间跨度仅与`A-MAR`、`A-JUN`、`A-SEP`和`A-DEC`对齐：

```
In [240]: annual_frame.resample('Q-MAR').ffill()
Out[240]:
          Colorado       Texas  New York        Ohio
2000Q4  0.556703  0.016631  0.111873 -0.027445
2001Q1  0.556703  0.016631  0.111873 -0.027445
2001Q2  0.556703  0.016631  0.111873 -0.027445
2001Q3  0.556703  0.016631  0.111873 -0.027445
2001Q4  0.046303  0.163344  0.251503 -0.157276
2002Q1  0.046303  0.163344  0.251503 -0.157276
```

## 11.7 移动窗口函数

用于时间序列操作的一类重要数组变换是统计函数和其他在滑动窗口上计算或具有指数衰减权重的函数。这对于平滑有噪声或有缺失的数据非常有用。我将这些函数称为*移动窗口函数*，尽管它也包括没有固定长度窗口的函数，如指数加权移动平均。与其他统计函数一样，这些函数也会自动排除缺失数据。

在深入探讨之前，我们可以加载一些时间序列数据并将其重采样为工作日频率：

```
In [241]: close_px_all = pd.read_csv('examples/stock_px_2.csv',
     ...:                       parse_dates=True,
        index_col=0)

In [242]: close_px = close_px_all[['AAPL', 'MSFT', 'XOM']]

In [243]: close_px = close_px.resample('B').ffill()
```

现在我介绍 `rolling` 运算符，它的行为类似于 `resample` 和 `groupby`。它可以在 Series 或 DataFrame 上调用，并指定一个 `window`（表示为周期数；参见图 11-4 中创建的图表）：

```
In [244]: close_px.AAPL.plot()
Out[244]: <AxesSubplot:>

In [245]: close_px.AAPL.rolling(250).mean().plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_522_0.png)

图 11-4. 苹果股价及 250 日移动平均线

表达式 `rolling(250)` 的行为类似于 `groupby`，但它不是进行分组，而是创建一个对象，该对象支持在 250 天的滑动窗口上进行分组。因此，这里我们得到了苹果股价的 250 天移动窗口平均值。

默认情况下，滚动函数要求窗口内的所有值都为非 NA。这种行为可以更改为考虑缺失数据，特别是时间序列开始时数据周期数少于 `window` 的情况（参见图 11-5）：

```
In [247]: std250 = close_px.AAPL.pct_change().rolling(250, min_periods=10).std()
```

```
In [248]: std250[5:12]
Out[248]:
2003-01-09    NaN
2003-01-10    NaN
2003-01-13    NaN
2003-01-14    NaN
2003-01-15    NaN
2003-01-16    0.009628
2003-01-17    0.013818
Freq: B, Name: AAPL, dtype: float64
```

```
In [249]: std250.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_524_0.png)

图 11-5. 苹果 250 日日收益率标准差

为了计算*扩展窗口均值*，请使用 `expanding` 运算符代替 `rolling`。扩展均值从时间序列的开头开始时间窗口，并增加窗口大小，直到包含整个序列。`std250` 时间序列上的扩展窗口均值如下所示：

```
In [250]: expanding_mean = std250.expanding().mean()
```

在 DataFrame 上调用移动窗口函数会将转换应用于每一列（参见图 11-6）：

```
In [252]: close_px.rolling(60).mean().plot(logy=True)
```

![](img/e0aed924a7c8ad029619b83820f6e774_526_0.png)

图 11-6. 股票价格 60 日移动平均线（对数 Y 轴）

`rolling` 函数还接受一个字符串，表示固定大小的时间偏移量，而不是固定数量的周期。使用此表示法对于不规则时间序列很有用。这些字符串与可以传递给 `resample` 的字符串相同。例如，我们可以这样计算 20 天滚动平均值：

```
In [253]: close_px.rolling('20D').mean()
Out[253]:
          AAPL      MSFT      XOM
2003-01-02  7.400000  21.110000  29.220000
2003-01-03  7.425000  21.125000  29.230000
2003-01-06  7.433333  21.256667  29.473333
2003-01-07  7.432500  21.425000  29.342500
2003-01-08  7.402000  21.402000  29.240000
...
2011-10-10  389.351429  25.602143  72.527857
2011-10-11  388.505000  25.674286  72.835000
2011-10-12  388.531429  25.810000  73.400714
2011-10-13  388.826429  25.961429  73.905000
2011-10-14  391.038000  26.048667  74.185333
[2292 rows x 3 columns]
```

### 指数加权函数

使用固定窗口大小和等权重观测值的替代方法是指定一个常数*衰减因子*，以给近期观测值更高的权重。有几种方法可以指定衰减因子。一种流行的方法是使用*跨度*，这使得结果与窗口大小等于跨度的简单移动窗口函数具有可比性。

由于指数加权统计量给近期观测值更高的权重，因此与等权重版本相比，它能更快地“适应”变化。

pandas 有 `ewm` 运算符，与 `rolling` 和 `expanding` 配合使用。以下是一个比较苹果股价 60 天移动平均线与 `span=60` 的指数加权移动平均线的示例（参见图 11-7）：

```
In [255]: aapl_px = close_px.AAPL['2006':'2007']

In [256]: ma60 = aapl_px.rolling(30, min_periods=20).mean()

In [257]: ewma60 = aapl_px.ewm(span=30).mean()

In [258]: ma60.plot(style='k--', label='Simple MA')
Out[258]: <AxesSubplot:>

In [259]: ewma60.plot(style='k-', label='EW MA')
Out[259]: <AxesSubplot:>

In [260]: plt.legend()
```

![](img/e0aed924a7c8ad029619b83820f6e774_529_0.png)

图 11-7. 简单移动平均线与指数加权移动平均线

### 二元移动窗口函数

一些统计运算符，如相关性和协方差，需要在两个时间序列上操作。例如，金融分析师通常对股票与基准指数（如标准普尔 500 指数）的相关性感兴趣。为了查看这一点，我们首先计算所有感兴趣时间序列的百分比变化：

```
In [262]: spx_px = close_px_all['SPX']

In [263]: spx_rets = spx_px.pct_change()

In [264]: returns = close_px.pct_change()
```

然后，调用 `rolling` 后的 `corr` 聚合函数可以计算与 `spx_rets` 的滚动相关性（参见图 11-8 中的结果图）：

```
In [265]: corr = returns.AAPL.rolling(125,
            min_periods=100).corr(spx_rets)

In [266]: corr.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_531_0.png)

图 11-8. AAPL 六个月收益率与标准普尔 500 指数的相关性

假设你想计算标准普尔 500 指数与许多股票的滚动相关性。你可以像上面为苹果所做的那样，编写一个循环来为每只股票计算，但如果每只股票是单个 DataFrame 中的一列，我们可以通过在 DataFrame 上调用 `rolling` 并传递 `spx_rets` Series 来一次性计算所有滚动相关性。结果图参见图 11-9：

```
In [268]: corr = returns.rolling(125,
            min_periods=100).corr(spx_rets)

In [269]: corr.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_533_0.png)

图 11-9. 与标准普尔 500 指数的六个月收益率相关性

### 用户自定义移动窗口函数

`rolling` 上的 `apply` 方法及相关方法提供了一种在移动窗口上应用你自己创建的数组函数的方式。唯一的要求是该函数从数组的每个片段产生一个单一值（一个归约）。例如，虽然我们可以使用 `rolling(...).quantile(q)` 计算样本分位数，但我们可能对样本中特定值的百分位数排名感兴趣。`scipy.stats.percentileofscore` 函数正是执行此操作（参见图 11-10 中的结果图）：

```
In [271]: from scipy.stats import percentileofscore

In [272]: score_at_2percent = lambda x: percentileofscore(x, 0.02)

In [273]: result = returns.AAPL.rolling(250).apply(score_at_2percent)

In [274]: result.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_535_0.png)

图 11-10. 一年窗口内 AAPL 2% 收益率的百分位数排名

如果你还没有安装 SciPy，可以使用 conda 或 pip 进行安装。

## 11.8 结论

时间序列数据需要与我们在前面章节中探讨的其他类型数据不同的分析和数据转换工具。

在接下来的章节中，我们将继续介绍一些高级 pandas 方法，并展示如何开始使用 statsmodels 和 scikit-learn 等建模库。

1 `closed` 和 `label` 的默认值选择对某些用户来说可能有点奇怪。除了一组特定值（'M'、'A'、'Q'、'BM'、'BQ' 和 'W'）的默认值为 `closed='right'` 外，所有其他值的默认值均为 `closed='left'`。选择这些默认值是为了使结果更直观，但值得注意的是，默认值并不总是其中之一。

# 第12章 高级pandas

> ### 给早期版本读者的说明

通过早期版本电子书，您可以在书籍的最初阶段获取内容——即作者撰写时未经编辑的原始内容——从而在这些书籍正式发布之前就能利用这些技术。

这将是最终书籍的第12章。请注意，GitHub仓库将在稍后激活。

如果您对我们如何改进本书内容和/或示例有任何意见，或者您发现本章中有缺失的内容，请通过 [arufino@oreilly.com](mailto:arufino@oreilly.com) 联系编辑。

前面的章节重点介绍了不同类型的数据处理工作流以及NumPy、pandas和其他库的功能。随着时间的推移，pandas为高级用户开发了丰富的功能。本章将深入探讨一些更高级的功能领域，帮助您深化作为pandas用户的专业知识。

> ### 注意

pandas作为一个拥有庞大开发者社区的开源项目，仍在快速发展。当您阅读本文时，该项目中可能已经出现了许多值得学习的新功能。由于本教材主要面向入门读者，我并未试图提供全面的资源。我鼓励高级用户查阅 [pandas项目文档](https://pandas.pydata.org/docs/) 以了解更多信息。

## 12.1 分类数据

本节介绍pandas的 `Categorical` 类型。我将展示如何通过使用它在某些pandas操作中获得更好的性能和内存使用效率。我还将介绍一些用于在统计和机器学习应用中使用分类数据的工具。

### 背景与动机

通常，表格中的一列可能包含较小的一组不同值的重复实例。我们已经见过像 `unique` 和 `value_counts` 这样的函数，它们使我们能够分别从数组中提取不同值并计算它们的频率：

```
In [12]: import numpy as np; import pandas as pd

In [13]: values = pd.Series(['apple', 'orange', 'apple',
       ....:                     'apple'] * 2)

In [14]: values
Out[14]:
0     apple
1    orange
2     apple
3     apple
4     apple
5    orange
6     apple
7     apple
dtype: object

In [15]: pd.unique(values)
Out[15]: array(['apple', 'orange'], dtype=object)

In [16]: pd.value_counts(values)
Out[16]:
apple     6
orange    2
dtype: int64
```

许多数据系统（用于数据仓库、统计计算或其他用途）已经开发了专门的方法来表示具有重复值的数据，以实现更高效的存储和计算。在数据仓库中，最佳实践是使用所谓的 *维度表*，其中包含不同的值，并将主要观测值存储为引用维度表的整数键：

```
In [17]: values = pd.Series([0, 1, 0, 0] * 2)

In [18]: dim = pd.Series(['apple', 'orange'])

In [19]: values
Out[19]:
0    0
1    1
2    0
3    0
4    0
5    1
6    0
7    0
dtype: int64

In [20]: dim
Out[20]:
0     apple
1    orange
dtype: object
```

我们可以使用 `take` 方法来恢复原始的字符串Series：

```
In [21]: dim.take(values)
Out[21]:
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

这种整数表示法被称为 *分类* 或 *字典编码* 表示法。不同值的数组可以称为数据的 *类别*、*字典* 或 *级别*。在本书中，我们将使用 *分类* 和 *类别* 这两个术语。引用类别的整数值称为 *类别代码* 或简称 *代码*。

分类表示法在进行分析时可以带来显著的性能提升。您还可以在保持代码不变的情况下对类别进行转换。一些可以以相对较低成本进行的示例转换包括：

- 重命名类别
- 在不改变现有类别顺序或位置的情况下添加新类别

### pandas中的分类类型

pandas有一个特殊的 `Categorical` 类型，用于保存使用基于整数的分类表示法或 *编码* 的数据。让我们考虑之前的示例Series：

```
In [22]: fruits = ['apple', 'orange', 'apple', 'apple'] * 2

In [23]: N = len(fruits)

In [24]: rng = np.random.default_rng(seed=12345)

In [25]: df = pd.DataFrame({'fruit': fruits,
    ....:                     'basket_id': np.arange(N),
    ....:                     'count': rng.integers(3, 15, size=N),
    ....:                     'weight': rng.uniform(0, 4, size=N)},
    ....:                    columns=['basket_id', 'fruit',
    ....:                             'count', 'weight'])

In [26]: df
Out[26]:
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

这里，`df['fruit']` 是一个Python字符串对象数组。我们可以通过调用以下命令将其转换为分类类型：

```
In [27]: fruit_cat = df['fruit'].astype('category')

In [28]: fruit_cat
Out[28]:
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

`fruit_cat` 的值不是NumPy数组，而是 `pandas.Categorical` 的实例，您可以使用 `.array` 属性访问它：

```
In [29]: c = fruit_cat.array

In [30]: type(c)
Out[30]: pandas.core.arrays.categorical.Categorical
```

`Categorical` 对象具有 `categories` 和 `codes` 属性：

```
In [31]: c.categories
Out[31]: Index(['apple', 'orange'], dtype='object')

In [32]: c.codes
Out[32]: array([0, 1, 0, 0, 0, 1, 0, 0], dtype=int8)
```

您可以通过分配转换后的结果将DataFrame列转换为分类类型：

```
In [33]: df['fruit'] = df['fruit'].astype('category')

In [34]: df.fruit
Out[34]:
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

您也可以直接从其他类型的Python序列创建 `pandas.Categorical`：

```
In [35]: my_categories = pd.Categorical(['foo', 'bar', 'baz',
    'foo', 'bar'])

In [36]: my_categories
Out[36]:
['foo', 'bar', 'baz', 'foo', 'bar']
Categories (3, object): ['bar', 'baz', 'foo']
```

如果您从另一个来源获得了分类编码数据，可以使用替代的 `from_codes` 构造函数：

```
In [37]: categories = ['foo', 'bar', 'baz']

In [38]: codes = [0, 1, 2, 0, 0, 1]

In [39]: my_cats_2 = pd.Categorical.from_codes(codes, categories)

In [40]: my_cats_2
Out[40]:
['foo', 'bar', 'baz', 'foo', 'foo', 'bar']
Categories (3, object): ['foo', 'bar', 'baz']
```

除非明确指定，否则分类转换假定类别没有特定的顺序。因此，`categories` 数组的顺序可能因输入数据的顺序而异。使用 `from_codes` 或任何其他构造函数时，您可以指示类别具有有意义的顺序：

```
In [41]: ordered_cat = pd.Categorical.from_codes(codes,
    ....:                                        categories,
    ....:                                        ordered=True)

In [42]: ordered_cat
Out[42]:
['foo', 'bar', 'baz', 'foo', 'foo', 'bar']
Categories (3, object): ['foo' < 'bar' < 'baz']
```

输出 [foo < bar < baz] 表示 'foo' 在顺序中位于 'bar' 之前，依此类推。无序分类实例可以通过 `as_ordered` 变为有序：

```
In [43]: my_cats_2.as_ordered()
Out[43]:
['foo', 'bar', 'baz', 'foo', 'foo', 'bar']
Categories (3, object): ['foo' < 'bar' < 'baz']
```

最后一点，分类数据不必是字符串，尽管我只展示了字符串示例。分类数组可以由任何不可变值类型组成。

### 使用分类进行计算

在pandas中使用 `Categorical` 与非编码版本（如字符串数组）相比，通常行为相同。pandas的某些部分，如 `groupby` 函数，在处理分类数据时性能更好。还有一些函数可以利用 `ordered` 标志。

让我们考虑一些随机数值数据，并使用 `pandas.qcut` 分箱函数。这会返回 `pandas.Categorical`；我们之前在本书中使用过 `pandas.cut`，但忽略了分类工作原理的细节：

```
In [44]: rng = np.random.default_rng(seed=12345)

In [45]: draws = rng.standard_normal(1000)
```

让我们对这份数据进行四分位数分箱，并提取一些统计信息：

```python
In [47]: bins = pd.qcut(draws, 4)

In [48]: bins
Out[48]:
[(-3.121, -0.675], (0.687, 3.211], (-3.121, -0.675], (-0.675,
       0.0134], (-0.675, 0.0134], ..., (0.0134, 0.687], (0.0134, 0.687],
       (-0.675, 0.0134], (0.0134, 0.687], (-0.675, 0.0134]]
Length: 1000
Categories (4, interval[float64, right]): [(-3.121, -0.675] <
(-0.675, 0.0134] < (0.0134, 0.687] <
                                    (0.687, 3.211]]
```

虽然有用，但精确的样本四分位数对于生成报告可能不如四分位数名称实用。我们可以通过 `qcut` 的 `labels` 参数来实现这一点：

```python
In [49]: bins = pd.qcut(draws, 4, labels=['Q1', 'Q2', 'Q3',
       'Q4'])

In [50]: bins
Out[50]:
['Q1', 'Q4', 'Q1', 'Q2', 'Q2', ..., 'Q3', 'Q3', 'Q2', 'Q3', 'Q2']
Length: 1000
Categories (4, object): ['Q1' < 'Q2' < 'Q3' < 'Q4']

In [51]: bins.codes[:10]
Out[51]: array([0, 3, 0, 1, 1, 0, 0, 2, 2, 0], dtype=int8)
```

带标签的 `bins` 分类数据不包含关于数据中分箱边界的信息，因此我们可以使用 `groupby` 来提取一些汇总统计信息：

```python
In [52]: bins = pd.Series(bins, name='quartile')

In [53]: results = (pd.Series(draws)
    ....:             .groupby(bins)
    ....:             .agg(['count', 'min', 'max'])
    ....:             .reset_index())

In [54]: results
Out[54]:
  quartile  count       min       max
0       Q1    250 -3.119609 -0.678494
1       Q2    250 -0.673305  0.008009
2       Q3    250  0.018753  0.686183
3       Q4    250  0.688282  3.211418
```

结果中的 'quartile' 列保留了来自 bins 的原始分类信息，包括排序：

```python
In [55]: results['quartile']
Out[55]:
0    Q1
1    Q2
2    Q3
3    Q4
Name: quartile, dtype: category
Categories (4, object): ['Q1' < 'Q2' < 'Q3' < 'Q4']
```

### 使用分类数据提升性能

如果你对某个特定数据集进行大量分析，将其转换为分类数据可以带来显著的整体性能提升。DataFrame 列的分类版本通常也会使用显著更少的内存。让我们考虑一些包含 1000 万个元素和少量不同类别的 Series：

```python
In [56]: N = 10000000

In [57]: draws = pd.Series(rng.standard_normal(N))

In [58]: labels = pd.Series(['foo', 'bar', 'baz', 'qux'] * (N // 4))
```

现在我们将 labels 转换为分类数据：

```python
In [59]: categories = labels.astype('category')
```

现在我们注意到 `labels` 比 `categories` 使用了显著更多的内存：

```python
In [60]: labels.memory_usage()
Out[60]: 80000128

In [61]: categories.memory_usage()
Out[61]: 10000332
```

当然，转换为分类数据并非没有成本，但这是一次性的开销：

```python
In [62]: %time _ = labels.astype('category')
CPU times: user 257 ms, sys: 39.7 ms, total: 296 ms
Wall time: 296 ms
```

使用分类数据，GroupBy 操作可以显著加快，因为底层算法使用基于整数的 codes 数组，而不是字符串数组。

### 分类数据方法

包含分类数据的 Series 有几个特殊方法，类似于 `Series.str` 专用的字符串方法。这还提供了对类别和 codes 的便捷访问。考虑这个 Series：

```python
In [63]: s = pd.Series(['a', 'b', 'c', 'd'] * 2)

In [64]: cat_s = s.astype('category')

In [65]: cat_s
Out[65]:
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

特殊属性 `cat` 提供了对分类方法的访问：

```python
In [66]: cat_s.cat.codes
Out[66]:
0    0
1    1
2    2
3    3
4    0
5    1
6    2
7    3
dtype: int8

In [67]: cat_s.cat.categories
Out[67]: Index(['a', 'b', 'c', 'd'], dtype='object')
```

假设我们知道该数据的实际类别集合超出了数据中观察到的四个值。我们可以使用 `set_categories` 方法来更改它们：

```python
In [68]: actual_categories = ['a', 'b', 'c', 'd', 'e']

In [69]: cat_s2 = cat_s.cat.set_categories(actual_categories)

In [70]: cat_s2
Out[70]:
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

虽然数据看起来没有变化，但新的类别将反映在使用它们的操作中。例如，`value_counts` 会考虑类别（如果存在）：

```python
In [71]: cat_s.value_counts()
Out[71]:
a    2
b    2
c    2
d    2
dtype: int64

In [72]: cat_s2.value_counts()
Out[72]:
a    2
b    2
c    2
d    2
e    0
dtype: int64
```

在大型数据集中，分类数据通常被用作节省内存和提升性能的便捷工具。在你筛选大型 DataFrame 或 Series 之后，许多类别可能不会出现在数据中。为了帮助解决这个问题，我们可以使用 `remove_unused_categories` 方法来修剪未观察到的类别：

```python
In [73]: cat_s3 = cat_s[cat_s.isin(['a', 'b'])]

In [74]: cat_s3
Out[74]:
0    a
1    b
4    a
5    b
dtype: category
Categories (4, object): ['a', 'b', 'c', 'd']

In [75]: cat_s3.cat.remove_unused_categories()
Out[75]:
0    a
1    b
4    a
5    b
dtype: category
Categories (2, object): ['a', 'b']
```

有关可用分类方法的列表，请参见表 12-1。

表 12-1. pandas 中 Series 的分类方法

| 方法 | 描述 |
|---|---|
| `add_categories` | 在现有类别末尾追加新的（未使用的）类别 |
| `as_ordered` | 使类别有序 |
| `as_unordered` | 使类别无序 |
| `remove_categories` | 移除类别，将任何被移除的值设置为 null |
| `remove_unused_categories` | 移除数据中未出现的任何类别值 |
| `rename_categories` | 用指定的新类别名称集合替换类别；不能更改类别数量 |
| `reorder_categories` | 行为类似于 `rename_categories`，但也可以更改结果使其具有有序类别 |
| `set_categories` | 用指定的新类别集合替换类别；可以添加或移除类别 |

### 为建模创建虚拟变量

当你使用统计或机器学习工具时，你经常会将分类数据转换为 *虚拟变量*，也称为 *独热编码*。这涉及创建一个 DataFrame，其中每个不同的类别都有一列；这些列在给定类别出现时包含 1，否则包含 0。

考虑前面的例子：

```python
In [76]: cat_s = pd.Series(['a', 'b', 'c', 'd'] * 2,
            dtype='category')
```

如第 7 章前面所述，`pandas.get_dummies` 函数将这个一维分类数据转换为包含虚拟变量的 DataFrame：

```python
In [77]: pd.get_dummies(cat_s)
Out[77]:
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

## 12.2 高级 GroupBy 用法

虽然我们已经在第 10 章深入讨论了如何使用 `groupby` 方法对 Series 和 DataFrame 进行操作，但还有一些额外的技巧你可能会觉得有用。

### 分组转换和“展开”的 GroupBy

在第 10 章中，我们研究了分组操作中的 `apply` 方法以执行转换。还有另一个内置方法叫做 `transform`，它类似于 `apply`，但对你能使用的函数类型施加了更多约束：

- 它可以产生一个标量值，该值将被广播到分组的形状
- 它可以产生一个与输入分组形状相同的对象
- 它不得修改其输入

让我们考虑一个简单的例子来说明：

```python
In [78]: df = pd.DataFrame({'key': ['a', 'b', 'c'] * 4,
       ...:                 'value': np.arange(12.)})

In [79]: df
Out[79]:
  key  value
0   a    0.0
1   b    1.0
2   c    2.0
3   a    3.0
4   b    4.0
5   c    5.0
6   a    6.0
7   b    7.0
8   c    8.0
9   a    9.0
10   b   10.0
11   c   11.0
```

以下是按 key 分组的均值：

```python
In [80]: g = df.groupby('key')['value']

In [81]: g.mean()
Out[81]:
key
a    4.5
b    5.5
c    6.5
Name: value, dtype: float64
```

假设我们想要生成一个与 df['value'] 形状相同的 Series，但其值被替换为按 'key' 分组的平均值。我们可以将函数 lambda x: x.mean() 传递给 transform：

```python
In [82]: g.transform(lambda x: x.mean())
Out[82]:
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

对于内置的聚合函数，我们可以像 GroupBy 的 `agg` 方法一样，传递一个字符串别名：

```
In [83]: g.transform('mean')
Out[83]:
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

与 `apply` 类似，`transform` 也适用于返回 Series 的函数，但结果必须与输入的大小相同。例如，我们可以使用 lambda 函数将每个组乘以 2：

```
In [84]: g.transform(lambda x: x * 2)
Out[84]:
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

一个更复杂的例子是，我们可以计算每个组的降序排名：

```
In [85]: g.transform(lambda x: x.rank(ascending=False))
Out[85]:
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

考虑一个由简单聚合组成的组转换函数：

```
def normalize(x):
    return (x - x.mean()) / x.std()
```

在这种情况下，使用 `transform` 或 `apply` 都可以得到相同的结果：

```
In [87]: g.transform(normalize)
Out[87]:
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

In [88]: g.apply(normalize)
Out[88]:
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

像 'mean' 或 'sum' 这样的内置聚合函数通常比通用的 `apply` 函数快得多。当与 `transform` 一起使用时，它们还有一个“快速路径”。这允许我们执行所谓的“展开式”组操作：

```
In [89]: g.transform('mean')
Out[89]:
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

```
In [90]: normalized = (df['value'] - g.transform('mean')) / g.transform('std')
```

```
In [91]: normalized
Out[91]:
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

虽然展开式组操作可能涉及多次组聚合，但向量化操作的整体优势通常会超过这一点。

### 分组时间重采样

对于时间序列数据，`resample` 方法在语义上是基于时间间隔化的分组操作。这里有一个小示例表：

```
In [92]: N = 15

In [93]: times = pd.date_range('2017-05-20 00:00', freq='1min',
    ...:                     periods=N)

In [94]: df = pd.DataFrame({'time': times,
    ...:                    'value': np.arange(N)})

In [95]: df
Out[95]: 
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

这里，我们可以按 'time' 索引，然后进行重采样：

```
In [96]: df.set_index('time').resample('5min').count()
Out[96]:
                    value
time
2017-05-20 00:00:00     5
2017-05-20 00:05:00     5
2017-05-20 00:10:00     5
```

假设一个 DataFrame 包含多个时间序列，由一个额外的组键列标记：

```
In [97]: df2 = pd.DataFrame({'time': times.repeat(3),
    ....:                     'key': np.tile(['a', 'b', 'c'], N),
    ....:                     'value': np.arange(N * 3.)})

In [98]: df2[:7]
Out[98]:
                 time key  value
0 2017-05-20 00:00:00   a    0.0
1 2017-05-20 00:00:00   b    1.0
2 2017-05-20 00:00:00   c    2.0
3 2017-05-20 00:01:00   a    3.0
4 2017-05-20 00:01:00   b    4.0
5 2017-05-20 00:01:00   c    5.0
6 2017-05-20 00:02:00   a    6.0
```

为了对 'key' 的每个值进行相同的重采样，我们引入了 `pandas.Grouper` 对象：

```
In [99]: time_key = pd.Grouper(freq='5min')
```

然后我们可以设置时间索引，按 'key' 和 `time_key` 分组，并进行聚合：

```
In [100]: resampled = (df2.set_index('time')
    .....:              .groupby(['key', time_key])
    .....:              .sum())

In [101]: resampled
Out[101]:
key time
a 2017-05-20 00:00:00 30.0
2017-05-20 00:05:00 105.0
2017-05-20 00:10:00 180.0
b 2017-05-20 00:00:00 35.0
2017-05-20 00:05:00 110.0
2017-05-20 00:10:00 185.0
c 2017-05-20 00:00:00 40.0
2017-05-20 00:05:00 115.0
2017-05-20 00:10:00 190.0
```

```
In [102]: resampled.reset_index()
Out[102]:
key time value
0 a 2017-05-20 00:00:00 30.0
1 a 2017-05-20 00:05:00 105.0
2 a 2017-05-20 00:10:00 180.0
3 b 2017-05-20 00:00:00 35.0
4 b 2017-05-20 00:05:00 110.0
5 b 2017-05-20 00:10:00 185.0
6 c 2017-05-20 00:00:00 40.0
7 c 2017-05-20 00:05:00 115.0
8 c 2017-05-20 00:10:00 190.0
```

使用 `Grouper` 的一个约束是，时间必须是 Series 或 DataFrame 的索引。

## 12.3 扩展数组

## 12.4 方法链技术

当对数据集应用一系列转换时，你可能会发现自己创建了许多在分析中从未使用的临时变量。例如，考虑这个例子：

```
df = load_data()
df2 = df[df['col2'] < 0]
df2['col1_demeaned'] = df2['col1'] - df2['col1'].mean()
result = df2.groupby('key').col1_demeaned.std()
```

虽然这里没有使用任何真实数据，但这个例子突出了一些新方法。首先，`DataFrame.assign` 方法是 `df[k] = v` 形式列赋值的*函数式*替代方案。它不是就地修改对象，而是返回一个带有指定修改的新 DataFrame。因此，以下语句是等效的：

```
# 常规的非函数式方式
df2 = df.copy()
df2['k'] = v

# 函数式 assign 方式
df2 = df.assign(k=v)
```

就地赋值可能比使用 `assign` 执行得更快，但 `assign` 使得方法链更容易：

```
result = (df2.assign(col1_demeaned=df2.col1 - df2.col2.mean())
          .groupby('key')
          .col1_demeaned.std())
```

在表达链式操作时，你可能会发现在链中的每个函数后换行会很有帮助。通过像我这里这样在整个表达式周围加上括号，你可以在不使用续行符 `\` 的情况下添加换行。

在进行方法链时需要记住的一点是，你可能需要引用临时对象。在前面的例子中，在将 `load_data` 的结果赋值给临时变量 `df` 之前，我们无法引用它。为了帮助解决这个问题，`assign` 和许多其他 pandas 函数接受类似函数的参数，也称为*可调用对象*。

为了展示可调用对象的实际应用，考虑前面例子的一个片段：

```
df = load_data()
df2 = df[df['col2'] < 0]
```

这可以重写为：

```
df = (load_data()
      [lambda x: x['col2'] < 0])
```

这里，`load_data` 的结果没有赋值给变量，因此传递给 `[]` 的函数随后*绑定*到方法链该阶段的对象。

然后我们可以继续，将整个序列写成一个链式表达式：

```
result = (load_data()
          [lambda x: x.col2 < 0]
          .assign(col1_demeaned=lambda x: x.col1 - x.col1.mean())
          .groupby('key')
          .col1_demeaned.std())
```

你是否喜欢以这种风格编写代码是个人品味问题，将表达式拆分成多个步骤可能会使你的代码更具可读性。

### pipe 方法

你可以使用内置的 pandas 函数以及我们刚刚看到的使用可调用对象的方法链方法来完成很多工作。然而，有时你需要使用自己的函数或第三方库的函数。这就是 `pipe` 方法的用武之地。

考虑一系列函数调用：

```
a = f(df, arg1=v1)
b = g(a, v2, arg3=v3)
c = h(b, arg4=v4)
```

当使用接受并返回 Series 或 DataFrame 对象的函数时，你可以使用 `pipe` 调用来重写它：

```
result = (df.pipe(f, arg1=v1)
          .pipe(g, v2, arg3=v3)
          .pipe(h, arg4=v4))
```

语句 `f(df)` 和 `df.pipe(f)` 是等价的，但 `pipe` 使链式调用更容易。

`pipe` 的一个潜在有用模式是将操作序列泛化为可重用的函数。例如，让我们考虑从一列中减去组均值：

```
g = df.groupby(['key1', 'key2'])
df['col1'] = df['col1'] - g.transform('mean')
```

假设你希望能够对多个列进行去均值化，并轻松更改分组键。此外，你可能希望在方法链中执行此转换。下面是一个示例实现：

```
def group_demean(df, by, cols):
    result = df.copy()
    g = df.groupby(by)
    for c in cols:
        result[c] = df[c] - g[c].transform('mean')
    return result
```

然后可以这样写：

```
result = (df[df.col1 < 0]
          .pipe(group_demean, ['key1', 'key2'], ['col1']))
```

## 12.5 结论

pandas 与许多开源软件项目一样，仍在不断变化并获取新的、改进的功能。与本书其他部分一样，这里的重点是最稳定的功能，这些功能在未来几年内不太可能发生重大变化。

为了加深你作为 pandas 用户的专业知识，我鼓励你探索文档并在开发团队发布新的开源版本时阅读发布说明。我们也邀请你参与 pandas 的开发：修复错误、构建新功能以及改进文档。

# 第13章 Python建模库简介

> **致早期版本读者的说明**

通过早期版本电子书，你可以在书籍的最早形式——作者撰写时的原始未编辑内容——中获取书籍，因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第13章。请注意，GitHub 仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请联系编辑 arufino@oreilly.com。

在本书中，我专注于为在 Python 中进行数据分析提供编程基础。由于数据分析师和科学家经常报告说在数据整理和准备上花费了不成比例的时间，因此本书的结构反映了掌握这些技术的重要性。

你使用哪个库进行模型开发取决于应用程序。许多统计问题可以通过更简单的技术（如普通最小二乘回归）来解决，而其他问题可能需要更高级的机器学习方法。幸运的是，Python 已成为实现分析方法的首选语言之一，因此在完成本书后，你可以探索许多工具。

在本章中，我将回顾 pandas 的一些功能，这些功能在你来回切换 pandas 数据整理和模型拟合与评分时可能会有所帮助。然后，我将简要介绍两个流行的建模工具包：statsmodels 和 scikit-learn。由于每个项目都足够大，值得专门写一本书，因此我不打算全面介绍，而是引导你参考这两个项目的在线文档以及一些其他基于 Python 的数据科学、统计和机器学习书籍。

## 13.1 pandas与模型代码的接口

模型开发的一个常见工作流程是使用 pandas 进行数据加载和清理，然后切换到建模库来构建模型本身。模型开发过程中的一个重要部分在机器学习中被称为*特征工程*。这可以描述任何从原始数据集中提取信息的数据转换或分析，这些信息可能在建模上下文中有用。我们在本书中探讨的数据聚合和 GroupBy 工具经常在特征工程上下文中使用。

虽然“良好”特征工程的细节超出了本书的范围，但我将展示一些方法，以使 pandas 数据操作和建模之间的切换尽可能轻松。

pandas 与其他分析库之间的接触点通常是 NumPy 数组。要将 DataFrame 转换为 NumPy 数组，请使用 `to_numpy` 方法：

```
In [12]: import pandas as pd

In [13]: import numpy as np

In [14]: data = pd.DataFrame({
    ...:     'x0': [1, 2, 3, 4, 5],
    ...:     'x1': [0.01, -0.01, 0.25, -4.1, 0.],
    ...:     'y': [-1.5, 0., 3.6, 1.3, -2.]})

In [15]: data
Out[15]: 
   x0     x1    y
0   1  0.01 -1.5
1   2 -0.01  0.0
2   3  0.25  3.6
3   4 -4.10  1.3
4   5  0.00 -2.0

In [16]: data.columns
Out[16]: Index(['x0', 'x1', 'y'], dtype='object')

In [17]: data.to_numpy()
Out[17]: 
array([[ 1.  ,  0.01, -1.5 ],
       [ 2.  , -0.01,  0.  ],
       [ 3.  ,  0.25,  3.6 ],
       [ 4.  , -4.1 ,  1.3 ],
       [ 5.  ,  0.  , -2.  ]])
```

要转换回 DataFrame，正如你可能从前面的章节中回忆的那样，你可以传递一个带有可选列名的二维 ndarray：

```
In [18]: df2 = pd.DataFrame(data.to_numpy(), columns=['one', 'two', 'three'])

In [19]: df2
Out[19]: 
   one   two  three
0  1.0  0.01   -1.5
1  2.0 -0.01    0.0
2  3.0  0.25    3.6
3  4.0 -4.10    1.3
4  5.0  0.00   -2.0
```

`to_numpy` 方法旨在你的数据是同质的时使用——例如，所有数值类型。如果你有异构数据，结果将是一个 Python 对象的 ndarray：

```
In [20]: df3 = data.copy()

In [21]: df3['strings'] = ['a', 'b', 'c', 'd', 'e']

In [22]: df3
Out[22]:
      x0    x1    y strings
0  1  0.01 -1.5       a
1  2 -0.01  0.0       b
2  3  0.25  3.6       c
3  4 -4.10  1.3       d
4  5  0.00 -2.0       e

In [23]: df3.to_numpy()
Out[23]:
array([[1, 0.01, -1.5, 'a'],
       [2, -0.01, 0.0, 'b'],
       [3, 0.25, 3.6, 'c'],
       [4, -4.1, 1.3, 'd'],
       [5, 0.0, -2.0, 'e']], dtype=object)
```

对于某些模型，你可能只希望使用列的子集。我建议使用 `loc` 索引与 `to_numpy`：

```
In [24]: model_cols = ['x0', 'x1']

In [25]: data.loc[:, model_cols].to_numpy()
Out[25]:
array([[ 1.  ,  0.01],
       [ 2.  , -0.01],
       [ 3.  ,  0.25],
       [ 4.  , -4.1 ],
       [ 5.  ,  0.  ]])
```

一些库原生支持 pandas，并自动为你完成部分工作：将 DataFrame 转换为 NumPy，并将模型参数名称附加到输出表或 Series 的列。在其他情况下，你将必须手动执行此“元数据管理”。

在第12章中，我们了解了 pandas 的 `Categorical` 类型和 `pandas.get_dummies` 函数。假设我们的示例数据集中有一个非数值列：

```
In [26]: data['category'] = pd.Categorical(['a', 'b', 'a', 'a', 'b'],
       ....:                                    categories=['a', 'b'])

In [27]: data
Out[27]:
    x0    x1     y category
0   1  0.01 -1.5         a
1   2 -0.01  0.0         b
2   3  0.25  3.6         a
3   4 -4.10  1.3         a
4   5  0.00 -2.0         b
```

如果我们想用虚拟变量替换 'category' 列，我们创建虚拟变量，删除 'category' 列，然后连接结果：

```
In [28]: dummies = pd.get_dummies(data.category, prefix='category')

In [29]: data_with_dummies = data.drop('category', axis=1).join(dummies)

In [30]: data_with_dummies
Out[30]:
    x0    x1     y  category_a  category_b
0   1  0.01 -1.5           1           0
1   2 -0.01  0.0           0           1
2   3  0.25  3.6           1           0
3   4 -4.10  1.3           1           0
4   5  0.00 -2.0           0           1
```

使用虚拟变量拟合某些统计模型有一些细微差别。当你有超过简单数值列时，使用 Patsy（下一节的主题）可能更简单且不易出错。

## 13.2 使用Patsy创建模型描述

Patsy 是一个 Python 库，用于使用基于字符串的“公式语法”描述统计模型（特别是线性模型），其灵感来源于（但不完全相同于）R 和 S 统计编程语言使用的公式语法。
Patsy 在 statsmodels 中指定线性模型方面得到了很好的支持，因此我将重点介绍一些主要功能，以帮助你快速上手。Patsy 的*公式*是一种特殊的字符串语法，看起来像：

```
y ~ x0 + x1
```

语法 `a + b` 并不意味着将 `a` 加到 `b`，而是这些是为模型创建的*设计矩阵*中的*项*。`patsy.dmatrices` 函数接受一个公式字符串以及一个数据集（可以是 DataFrame 或数组字典），并为线性模型生成设计矩阵：

```
In [31]: data = pd.DataFrame({
    ...:     'x0': [1, 2, 3, 4, 5],
    ...:     'x1': [0.01, -0.01, 0.25, -4.1, 0.],
    ...:     'y': [-1.5, 0., 3.6, 1.3, -2.]})
```

In [32]: data
Out[32]:
    x0    x1     y
0   1  0.01  -1.5
1   2 -0.01   0.0
2   3  0.25   3.6
3   4 -4.10   1.3
4   5  0.00  -2.0

In [33]: import patsy

In [34]: y, X = patsy.dmatrices('y ~ x0 + x1', data)

现在我们有：

In [35]: y
Out[35]:
DesignMatrix with shape (5, 1)
    y
-1.5
 0.0
 3.6
 1.3
-2.0
Terms:
  'y' (column 0)

In [36]: X
Out[36]:
DesignMatrix with shape (5, 3)
  Intercept  x0     x1
          1   1  0.01
          1   2 -0.01
          1   3  0.25
          1   4 -4.10
          1   5  0.00
Terms:
  'Intercept' (column 0)
  'x0' (column 1)
  'x1' (column 2)

这些 Patsy DesignMatrix 实例是带有额外元数据的 NumPy ndarrays：

In [37]: np.asarray(y)
Out[37]:
array([[-1.5],
       [ 0. ],
       [ 3.6],
       [ 1.3],
       [-2. ]])

In [38]: np.asarray(X)
Out[38]:
array([[ 1.  ,  1.  ,  0.01],
       [ 1.  ,  2.  , -0.01],
       [ 1.  ,  3.  ,  0.25],
       [ 1.  ,  4.  , -4.1 ],
       [ 1.  ,  5.  ,  0. ]])

你可能想知道 `Intercept` 项从何而来。这是普通最小二乘（OLS）回归等线性模型的惯例。你可以通过在模型中添加 `+ 0` 项来抑制截距：

In [39]: patsy.dmatrices('y ~ x0 + x1 + 0', data)[1]
Out[39]:
DesignMatrix with shape (5, 2)
  x0      x1
  1   0.01
  2  -0.01
  3   0.25
  4  -4.10
  5   0.00
Terms:
  'x0' (column 0)
  'x1' (column 1)

Patsy 对象可以直接传递给 `numpy.linalg.lstsq` 等算法，该算法执行普通最小二乘回归：

In [40]: coef, resid, _, _ = np.linalg.lstsq(X, y)

模型元数据保留在 `design_info` 属性中，因此你可以将模型列名重新附加到拟合系数上以获得一个 Series，例如：

In [41]: coef
Out[41]:
array([[ 0.3129],
       [-0.0791],
       [-0.2655]])

In [42]: coef = pd.Series(coef.squeeze(), index=X.design_info.column_names)

In [43]: coef
Out[43]:
Intercept    0.312910
x0          -0.079106
x1          -0.265464
dtype: float64

### Patsy 公式中的数据转换

你可以在 Patsy 公式中混合 Python 代码；当计算公式时，库会尝试在封闭作用域中查找你使用的函数：

In [44]: y, X = patsy.dmatrices('y ~ x0 + np.log(np.abs(x1) + 1)', data)

In [45]: X
Out[45]:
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

一些常用的变量转换包括标准化（至均值为 0，方差为 1）和中心化（减去均值）。Patsy 为此目的提供了内置函数：

In [46]: y, X = patsy.dmatrices('y ~ standardize(x0) + center(x1)', data)

In [47]: X
Out[47]:
DesignMatrix with shape (5, 3)
  Intercept  standardize(x0)  center(x1)
          1        -1.41421        0.78
          1        -0.70711        0.76
          1         0.00000        1.02
          1         0.70711       -3.33
          1         1.41421        0.77

Terms:
  'Intercept' (column 0)
  'standardize(x0)' (column 1)
  'center(x1)' (column 2)

作为建模过程的一部分，你可能在一个数据集上拟合模型，然后基于另一个数据集评估模型。这可能是一个*保留*部分或稍后观察到的新数据。在应用 center 和 standardize 等转换时，使用模型基于新数据进行预测时应小心。这些被称为*有状态*转换，因为在转换新数据集时，你必须使用原始数据集的均值或标准差等统计量。

`patsy.build_design_matrices` 函数可以使用从原始*样本内*数据集保存的信息，将转换应用于新的*样本外*数据：

In [48]: new_data = pd.DataFrame({
   ....:     'x0': [6, 7, 8, 9],
   ....:     'x1': [3.1, -0.5, 0, 2.3],
   ....:     'y': [1, 2, 3, 4]})

In [49]: new_X = patsy.build_design_matrices([X.design_info], new_data)

In [50]: new_X
Out[50]:
[DesignMatrix with shape (4, 3)
  Intercept  standardize(x0)  center(x1)
          1        2.12132        3.87
          1        2.82843        0.27
          1        3.53553        0.77
          1        4.24264        3.07
Terms:
  'Intercept' (column 0)
  'standardize(x0)' (column 1)
  'center(x1)' (column 2)]

因为在 Patsy 公式的上下文中，加号（+）不表示加法，所以当你想按名称添加数据集中的列时，必须将它们包装在特殊的 *I* 函数中：

In [51]: y, X = patsy.dmatrices('y ~ I(x0 + x1)', data)

In [52]: X
Out[52]:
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

Patsy 在 `patsy.builtins` 模块中还有其他几个内置转换。更多信息请参阅在线文档。

分类数据有一类特殊的转换，我接下来解释。

### 分类数据与 Patsy

非数值数据可以通过多种不同的方式转换为模型设计矩阵。本书不涉及该主题的完整讲解，最好结合统计学课程学习。

当你在 Patsy 公式中使用非数值项时，它们默认会被转换为虚拟变量。如果存在截距，其中一个水平将被省略以避免共线性：

In [53]: data = pd.DataFrame({
   ....:     'key1': ['a', 'a', 'b', 'b', 'a', 'b', 'a', 'b'],
   ....:     'key2': [0, 1, 0, 1, 0, 1, 0, 0],
   ....:     'v1': [1, 2, 3, 4, 5, 6, 7, 8],
   ....:     'v2': [-1, 0, 2.5, -0.5, 4.0, -1.2, 0.2, -1.7]
   ....: })

In [54]: y, X = patsy.dmatrices('v2 ~ key1', data)

In [55]: X
Out[55]:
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

如果你在模型中省略截距，那么每个类别值的列都将包含在模型设计矩阵中：

In [56]: y, X = patsy.dmatrices('v2 ~ key1 + 0', data)

In [57]: X
Out[57]:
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

数值列可以使用 C 函数解释为分类数据：

In [58]: y, X = patsy.dmatrices('v2 ~ C(key2)', data)

In [59]: X
Out[59]:
DesignMatrix with shape (8, 2)
  Intercept  C(key2)[T.1]
          1            0
          1            1
          1            0
          1            1
          1            0
          1            1
          1            0
          1            0

Terms:
  'Intercept' (column 0)
  'C(key2)' (column 1)

当你在模型中使用多个分类项时，情况可能更复杂，因为你可以包含 `key1 : key2` 形式的交互项，例如可用于方差分析（ANOVA）模型：

In [60]: data['key2'] = data['key2'].map({0: 'zero', 1: 'one'})

In [61]: data
Out[61]:
   key1 key2  v1   v2
0    a  zero   1 -1.0
1    a   one   2  0.0
2    b  zero   3  2.5
3    b   one   4 -0.5
4    a  zero   5  4.0
5    b   one   6 -1.2
6    a  zero   7  0.2
7    b  zero   8 -1.7

In [62]: y, X = patsy.dmatrices('v2 ~ key1 + key2', data)

In [63]: X
Out[63]:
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

In [64]: y, X = patsy.dmatrices('v2 ~ key1 + key2 + key1:key2', data)

In [65]: X
Out[65]:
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

Patsy还提供了其他转换分类数据的方法，包括针对具有特定顺序的项的转换。更多详情请参阅在线文档。

## 13.3 statsmodels简介

statsmodels是一个用于拟合多种统计模型、执行统计检验以及进行数据探索和可视化的Python库。Statsmodels包含更多“经典”的频率学派统计方法，而贝叶斯方法和机器学习模型则可以在其他库中找到。

statsmodels中包含的一些模型类型有：

- 线性模型、广义线性模型和稳健线性模型
- 线性混合效应模型
- 方差分析（ANOVA）方法
- 时间序列过程和状态空间模型
- 广义矩估计

在接下来的几页中，我们将使用statsmodels中的一些基本工具，并探索如何结合Patsy公式和pandas DataFrame对象来使用建模接口。

### 估计线性模型

statsmodels中有几种线性回归模型，从更基础的（例如，普通最小二乘法）到更复杂的（例如，迭代加权最小二乘法）。

statsmodels中的线性模型有两种不同的主要接口：基于数组的和基于公式的。这些可以通过以下API模块导入来访问：

```
import statsmodels.api as sm
import statsmodels.formula.api as smf
```

为了展示如何使用这些接口，我们从一些随机数据生成一个线性模型：

```
# 为了可重复性
rng = np.random.default_rng(seed=12345)

def dnorm(mean, variance, size=1):
    if isinstance(size, int):
        size = size,
    return mean + np.sqrt(variance) * rng.standard_normal(*size)

N = 100
X = np.c_[dnorm(0, 0.4, size=N),
          dnorm(0, 0.6, size=N),
          dnorm(0, 0.2, size=N)]
```

```
eps = dnorm(0, 0.1, size=N)
beta = [0.1, 0.3, 0.5]

y = np.dot(X, beta) + eps
```

这里，我写下了具有已知参数beta的“真实”模型。在这种情况下，dnorm是一个用于生成具有特定均值和方差的正态分布数据的辅助函数。所以现在我们有：

```
In [68]: X[:5]
Out[68]:
array([[-0.9005, -0.1894, -1.0279],
       [ 0.7993, -1.546 , -0.3274],
       [-0.5507, -0.1203,  0.3294],
       [-0.1639,  0.824 ,  0.2083],
       [-0.0477, -0.2131, -0.0482]])

In [69]: y[:5]
Out[69]: array([-0.5995, -0.5885,  0.1856, -0.0075, -0.0154])
```

线性模型通常包含一个截距项进行拟合，正如我们之前在Patsy中看到的那样。`sm.add_constant`函数可以向现有矩阵添加一个截距列：

```
In [70]: X_model = sm.add_constant(X)

In [71]: X_model[:5]
Out[71]:
array([[ 1.    , -0.9005, -0.1894, -1.0279],
       [ 1.    ,  0.7993, -1.546 , -0.3274],
       [ 1.    , -0.5507, -0.1203,  0.3294],
       [ 1.    , -0.1639,  0.824 ,  0.2083],
       [ 1.    , -0.0477, -0.2131, -0.0482]])
```

`sm.OLS`类可以拟合普通最小二乘线性回归：

```
In [72]: model = sm.OLS(y, X)
```

模型的`fit`方法返回一个回归结果对象，其中包含估计的模型参数和其他诊断信息：

```
In [73]: results = model.fit()

In [74]: results.params
Out[74]: array([0.0668, 0.268 , 0.4505])
```

结果对象的`summary`方法可以打印出模型的详细诊断输出：

```
In [75]: print(results.summary())
OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared (uncentered):         0.469
Model:                            OLS   Adj. R-squared (uncentered):    0.452
Method:                 Least Squares   F-statistic:                     28.51
Date:                Sun, 13 Feb 2022   Prob (F-statistic):           2.66e-13
Time:                        17:13:14   Log-Likelihood:                -25.611
No. Observations:                 100   AIC:                             57.22
Df Residuals:                      97   BIC:                             65.04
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
[1] R^2 is computed without centering (uncentered) since the model does not contain a constant.
[2] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

这里的参数名称被赋予了通用名称x1、x2等。假设所有模型参数都在一个DataFrame中：

```
In [76]: data = pd.DataFrame(X, columns=['col0', 'col1', 'col2'])

In [77]: data['y'] = y

In [78]: data[:5]
Out[78]:
      col0      col1      col2         y
0 -0.900506 -0.189430 -1.027870 -0.599527
1  0.799252 -1.545984 -0.327397 -0.588454
2 -0.550655 -0.120254  0.329359  0.185634
3 -0.163916  0.824040  0.208275 -0.007477
4 -0.047651 -0.213147 -0.048244 -0.015374
```

现在我们可以使用statsmodels的公式API和Patsy公式字符串：

```
In [79]: results = smf.ols('y ~ col0 + col1 + col2', data=data).fit()

In [80]: results.params
Out[80]:
Intercept   -0.020799
col0         0.065813
col1         0.268970
col2         0.449419
dtype: float64

In [81]: results.tvalues
Out[81]:
Intercept   -0.652501
col0         1.219768
col1         6.312369
col2         6.567428
dtype: float64
```

观察statsmodels如何将结果作为附加了DataFrame列名的Series返回。当使用公式和pandas对象时，我们也不需要使用`add_constant`。

给定新的样本外数据，你可以根据估计的模型参数计算预测值：

```
In [82]: results.predict(data[:5])
Out[82]:
0   -0.592959
1   -0.531160
2    0.058636
3    0.283658
4   -0.102947
dtype: float64
```

statsmodels中还有许多用于线性模型结果分析、诊断和可视化的额外工具可供探索。除了普通最小二乘法，还有其他类型的线性模型。

### 估计时间序列过程

statsmodels中的另一类模型是用于时间序列分析的。其中包括自回归过程、卡尔曼滤波和其他状态空间模型，以及多元自回归模型。

让我们模拟一些具有自回归结构和噪声的时间序列数据：

```
init_x = 4

import random
values = [init_x, init_x]
N = 1000
```

```
b0 = 0.8
b1 = -0.4
noise = dnorm(0, 0.1, N)
for i in range(N):
    new_x = values[-1] * b0 + values[-2] * b1 + noise[i]
    values.append(new_x)
```

这个数据具有AR(2)结构（两个*滞后*），参数为0.8和–0.4。当你拟合一个AR模型时，你可能不知道要包含多少个滞后项，所以你可以用一个较大的滞后数来拟合模型：

```
In [84]: from statsmodels.tsa.ar_model import AutoReg

In [85]: MAXLAGS = 5

In [86]: model = AutoReg(values, MAXLAGS)

In [87]: results = model.fit()
```

结果中的估计参数首先是截距，然后是前两个滞后的估计值：

```
In [88]: results.params
Out[88]: array([ 0.0235,  0.8097, -0.4287, -0.0334,  0.0427, -0.0567])
```

这些模型的更深层次细节以及如何解释它们的结果超出了本书的范围，但在statsmodels文档中还有更多内容可以探索。

## 13.4 scikit-learn简介

scikit-learn是使用最广泛、最受信赖的通用Python机器学习工具包之一。它包含广泛的监督和无监督机器学习标准方法，以及用于模型选择和评估、数据转换、数据加载和模型持久化的工具。这些模型可用于分类、聚类、预测和其他常见任务。

关于机器学习以及如何应用scikit-learn和TensorFlow等库来解决现实世界问题，有优秀的在线和印刷资源可供学习。在本节中，我将简要介绍scikit-learn的API风格。

在撰写本文时，scikit-learn尚未与pandas深度集成，尽管有一些第三方附加包仍在开发中。不过，pandas在模型拟合作业前处理数据集时非常有用。

作为一个例子，我使用了一个来自Kaggle竞赛的经典数据集，该竞赛关于1912年沉没的*泰坦尼克号*上的乘客存活率。我们使用pandas加载测试和训练数据集：

In [89]: train = pd.read_csv('datasets/titanic/train.csv')

In [90]: test = pd.read_csv('datasets/titanic/test.csv')

In [91]: train[:4]
Out[91]:
   PassengerId  Survived  Pclass  \n0            1         0       3   
1            2         1       1   
2            3         1       3   
3            4         1       1   

                                                Name     Sex   Age  SibSp  \n0                            Braund, Mr. Owen Harris    male  22.0      1   
1  Cumings, Mrs. John Bradley (Florence Briggs Thayer)  female  38.0      1   
2                             Heikkinen, Miss. Laina  female  26.0      0   
3       Futrelle, Mrs. Jacques Heath (Lily May Peel)  female  35.0      1   

   Parch            Ticket     Fare Cabin Embarked
0      0         A/5 21171   7.2500   NaN        S
1      0          PC 17599  71.2833   C85        C
2      0  STON/O2. 3101282   7.9250   NaN        S
3      0            113803  53.1000  C123        S

像 statsmodels 和 scikit-learn 这样的库通常无法处理缺失数据，因此我们查看各列以确定是否存在包含缺失数据的列：

In [92]: train.isna().sum()
Out[92]:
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

In [93]: test.isna().sum()
Out[93]:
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

在像这样的统计和机器学习示例中，一个典型任务是根据数据中的特征预测乘客是否能够幸存。模型在*训练*数据集上进行拟合，然后在样本外的*测试*数据集上进行评估。

我想使用 `Age` 作为预测变量，但它存在缺失数据。处理缺失数据`插补`的方法有很多，但我会采用一种简单的方法，即使用训练数据集的中位数来填充两个表中的空值：

In [94]: impute_value = train['Age'].median()

In [95]: train['Age'] = train['Age'].fillna(impute_value)

In [96]: test['Age'] = test['Age'].fillna(impute_value)

现在我们需要指定我们的模型。我添加一列 `IsFemale` 作为 'Sex' 列的编码版本：

In [97]: train['IsFemale'] = (train['Sex'] == 'female').astype(int)

In [98]: test['IsFemale'] = (test['Sex'] == 'female').astype(int)

然后我们确定一些模型变量并创建 NumPy 数组：

In [99]: predictors = ['Pclass', 'IsFemale', 'Age']

In [100]: X_train = train[predictors].to_numpy()

In [101]: X_test = test[predictors].to_numpy()

In [102]: y_train = train['Survived'].to_numpy()

In [103]: X_train[:5]
Out[103]:
array([[ 3.,  0., 22.],
       [ 1.,  1., 38.],
       [ 3.,  1., 26.],
       [ 1.,  1., 35.],
       [ 3.,  0., 35.]])

In [104]: y_train[:5]
Out[104]: array([0, 1, 1, 1, 0])

我并不声称这是一个好模型，也不声称这些特征被恰当地构造了。我们使用 scikit-learn 中的 `LogisticRegression` 模型并创建一个模型实例：

In [105]: from sklearn.linear_model import LogisticRegression

In [106]: model = LogisticRegression()

与 statsmodels 类似，我们可以使用模型的 `fit` 方法将此模型拟合到训练数据：

In [107]: model.fit(X_train, y_train)
Out[107]: LogisticRegression()

现在，我们可以使用 `model.predict` 对测试数据集进行预测：

In [108]: y_predict = model.predict(X_test)

In [109]: y_predict[:10]
Out[109]: array([0, 0, 0, 0, 1, 0, 1, 0, 1, 0])

如果你有测试数据集的真实值，你可以计算准确率百分比或其他一些误差指标：

(y_true == y_predict).mean()

在实践中，模型训练通常涉及许多额外的复杂层次。许多模型都有可以调整的参数，并且存在诸如*交叉验证*之类的技术，可用于参数调整以避免对训练数据的过拟合。这通常可以在新数据上产生更好的预测性能或鲁棒性。

交叉验证的工作原理是分割训练数据以模拟样本外预测。基于像均方误差这样的模型准确度分数，可以对模型参数进行网格搜索。一些模型，如逻辑回归，具有内置交叉验证的估计器类。例如，`LogisticRegressionCV` 类可以与一个参数一起使用，该参数指示对模型正则化参数 C 进行网格搜索的精细程度：

In [110]: from sklearn.linear_model import LogisticRegressionCV

In [111]: model_cv = LogisticRegressionCV(Cs=10)

In [112]: model_cv.fit(X_train, y_train)
Out[112]: LogisticRegressionCV()

要手动进行交叉验证，你可以使用 `cross_val_score` 辅助函数，它处理数据分割过程。例如，要使用训练数据的四个非重叠分割对我们的模型进行交叉验证，我们可以这样做：

In [113]: from sklearn.model_selection import cross_val_score

In [114]: model = LogisticRegression(C=10)

In [115]: scores = cross_val_score(model, X_train, y_train, cv=4)

In [116]: scores
Out[116]: array([0.7758, 0.7982, 0.7758, 0.7883])

默认的评分指标是模型相关的，但可以选择一个明确的评分函数。经过交叉验证的模型训练时间更长，但通常能产生更好的模型性能。

## 13.5 继续你的学习

虽然我只浅尝辄止地介绍了一些 Python 建模库，但越来越多的框架用于各种统计和机器学习，这些框架要么在 Python 中实现，要么提供 Python 用户界面。

本书特别关注数据整理，但还有许多其他书籍专门介绍建模和数据科学工具。一些优秀的书籍包括：

- *Python机器学习基础教程*，作者 Andreas Mueller 和 Sarah Guido (O’Reilly)
- *Python数据科学手册*，作者 Jake VanderPlas (O’Reilly)
- *数据科学入门：从零开始用Python实现*，作者 Joel Grus (O’Reilly)
- *Python机器学习*，作者 Sebastian Raschka (Packt Publishing)
- *使用Scikit-Learn和TensorFlow进行实战机器学习*，作者 Aurélien Géron (O’Reilly)

虽然书籍是学习的宝贵资源，但当底层开源软件发生变化时，它们有时会过时。熟悉各种统计或机器学习框架的文档以了解最新功能和 API 是一个好主意。

# 第14章 数据分析示例

> **致早期发布读者的说明**

通过早期发布电子书，你可以在书籍的最早形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第14章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的材料，请通过 arufino@oreilly.com 联系编辑。

既然我们已经到达了本书主要章节的结尾，我们将查看一些真实世界的数据集。对于每个数据集，我们将使用本书中介绍的技术从原始数据中提取意义。演示的技术可以应用于所有其他类型的数据集。本章包含一系列杂项示例数据集，你可以使用它们来练习本书中的工具。

示例数据集可以在本书附带的 [GitHub 仓库](https://github.com) 中找到。如果你无法访问 GitHub，你也可以从 [Gitee 上的仓库镜像](https://gitee.com) 获取它们。

## 14.1 1.USA.gov 来自 Bitly 的数据

2011年，URL 缩短服务 [Bitly](https://bitly.com) 与美国政府网站 [USA.gov](https://usa.gov) 合作，提供从缩短以 .gov 或 .mil 结尾的链接的用户那里收集的匿名数据源。2011年，实时源和每小时快照都以可下载的文本文件形式提供。在撰写本文时（2022年），此服务已关闭，但我们为本书的示例保留了一个数据文件。

对于每小时快照，每个文件中的每一行都包含一种称为 JSON 的常见网络数据形式，它代表 JavaScript 对象表示法。例如，

如果我们只读取文件的第一行，可能会看到类似这样的内容：

```
In [5]: path = 'datasets/bitly_usagov/example.txt'

In [6]: with open(path) as f: print(f.readline())
Out[6]: '{ "a": "Mozilla\/5.0 (Windows NT 6.1; WOW64) AppleWebKit\/535.11 (KHTML, like Gecko) Chrome\/17.0.963.78 Safari\/535.11", "c": "US", "nk": 1, "tz": "America\/New_York", "gr": "MA", "g": "A6qOVH", "h": "wfLQtf", "l": "orofrog", "al": "en-US,en;q=0.8", "hh": "1.usa.gov", "r": "http:\/\/\/\/www.facebook.com\/l\/7AQEFzjSi\/1.usa.gov\/wfLQtf", "u": "http:\/\/\/\/www.ncbi.nlm.nih.gov\/pubmed\/22415991", "t": 1331923247, "hc": 1331822918, "cy": "Danvers", "ll": [ 42.576698, -70.954903 ] }\n'
```

Python 既有内置库也有第三方库，可以将 JSON 字符串转换为 Python 字典对象。这里我们将使用 `json` 模块及其 `loads` 函数，对下载的示例文件中的每一行进行调用：

```
import json
path = 'datasets/bitly_usagov/example.txt'
records = [json.loads(line) for line in open(path)]
```

生成的对象 `records` 现在是一个 Python 字典列表：

```
In [18]: records[0]
Out[18]:
{'a': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/535.11 (KHTML, like Gecko) Chrome/17.0.963.78 Safari/535.11',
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

### 使用纯 Python 统计时区

假设我们对找出数据集中最常出现的时区（`tz` 字段）感兴趣。我们可以用多种方法来实现。首先，让我们再次使用列表推导式提取一个时区列表：

```
In [14]: time_zones = [rec['tz'] for rec in records]
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
<ipython-input-14-f3fbbc37f129> in <module>
----> 1 time_zones = [rec['tz'] for rec in records]

<ipython-input-14-f3fbbc37f129> in <listcomp>(.0)
----> 1 time_zones = [rec['tz'] for rec in records]

KeyError: 'tz'
```

哎呀！原来并非所有记录都有时区字段。我们可以通过在列表推导式末尾添加检查 `if 'tz' in rec` 来处理这个问题：

```
In [15]: time_zones = [rec['tz'] for rec in records if 'tz' in rec]

In [16]: time_zones[:10]
Out[16]: 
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

仅查看前 10 个时区，我们发现其中一些是未知的（空字符串）。你也可以将它们过滤掉，但我现在先保留它们。现在，为了按统计时区计数，我将展示两种方法：一种较难的方法（仅使用 Python 标准库）和一种较简单的方法（使用 pandas）。一种计数方法是使用一个字典来存储计数，同时我们遍历时区：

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

使用 Python 标准库中更高级的工具，你可以更简洁地编写相同的功能：

```
from collections import defaultdict

def get_counts2(sequence):
    counts = defaultdict(int) # values will initialize to 0
    for x in sequence:
        counts[x] += 1
    return counts
```

我将此逻辑放入一个函数中，只是为了使其更易于重用。要将其应用于时区，只需传递 `time_zones` 列表：

```
In [19]: counts = get_counts(time_zones)

In [20]: counts['America/New_York']
Out[20]: 1251

In [21]: len(time_zones)
Out[21]: 3440
```

如果我们想要前 10 个时区及其计数，我们可以创建一个 (计数, 时区) 的元组列表并进行排序：

```
def top_counts(count_dict, n=10):
    value_key_pairs = [(count, tz) for tz, count in count_dict.items()]
    value_key_pairs.sort()
    return value_key_pairs[-n:]
```

然后我们得到：

```
In [23]: top_counts(counts)
Out[23]:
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

如果你搜索 Python 标准库，可能会找到 `collections.Counter` 类，它使这项任务变得更加简单：

```
In [24]: from collections import Counter

In [25]: counts = Counter(time_zones)

In [26]: counts.most_common(10)
Out[26]:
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

你可以通过将记录列表传递给 pandas.DataFrame 来从原始记录集创建一个 DataFrame：

```
In [27]: import pandas as pd

In [28]: frame = pd.DataFrame(records)

In [29]: frame.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3560 entries, 0 to 3559
Data columns (total 18 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   a             3440 non-null   object 
 1   c             2919 non-null   object 
 2   nk            3440 non-null   float64
 3   tz            3440 non-null   object 
 4   gr            2919 non-null   object 
 5   g             3440 non-null   object 
 6   h             3440 non-null   object 
 7   l             3440 non-null   object 
 8   al            3094 non-null   object 
 9   hh            3440 non-null   object 
 10  r             3440 non-null   object 
 11  u             3440 non-null   object 
 12  t             3440 non-null   float64
 13  hc            3440 non-null   float64
 14  cy            2919 non-null   object 
 15  ll            2919 non-null   object 
 16  _heartbeat_   120 non-null    float64
 17  kw            93 non-null     object 
dtypes: float64(4), object(14)
memory usage: 500.8+ KB
```

```
In [30]: frame['tz'][:10]
Out[30]:
0     America/New_York
1       America/Denver
2     America/New_York
3   America/Sao_Paulo
4     America/New_York
5     America/New_York
6       Europe/Warsaw
7
8
9
Name: tz, dtype: object
```

为 `frame` 显示的输出是 *摘要视图*，用于大型 DataFrame 对象。然后我们可以使用 Series 的 `value_counts` 方法：

```
In [31]: tz_counts = frame['tz'].value_counts()

In [32]: tz_counts[:10]
Out[32]:
America/New_York       1251
                       521
America/Chicago         400
America/Los_Angeles     382
America/Denver          191
Europe/London            74
Asia/Tokyo               37
Pacific/Honolulu         36
Europe/Madrid            35
America/Sao_Paulo        33
Name: tz, dtype: int64
```

我们可以使用 matplotlib 来可视化这些数据。通过为记录中未知或缺失的时区数据填充替代值，我们可以使图表更美观一些。我们使用 `fillna` 方法替换缺失值，并使用布尔数组索引处理空字符串：

```
In [33]: clean_tz = frame['tz'].fillna('Missing')

In [34]: clean_tz[clean_tz == ''] = 'Unknown'

In [35]: tz_counts = clean_tz.value_counts()

In [36]: tz_counts[:10]
Out[36]:
America/New_York       1251
Unknown                 521
America/Chicago          400
America/Los_Angeles      382
America/Denver           191
Missing                  120
Europe/London             74
Asia/Tokyo                37
Pacific/Honolulu          36
Europe/Madrid             35
Name: tz, dtype: int64
```

此时，我们可以使用 seaborn 包来制作一个水平条形图（生成的可视化效果见图 14-1）：

```
In [38]: import seaborn as sns

In [39]: subset = tz_counts[:10]

In [40]: sns.barplot(y=subset.index, x=subset.to_numpy())
```

![](img/e0aed924a7c8ad029619b83820f6e774_586_0.png)

图 14-1. 1.usa.gov 示例数据中的顶级时区

`a` 字段包含用于执行 URL 缩短的浏览器、设备或应用程序的信息：

```
In [41]: frame['a'][1]
Out[41]: 'GoogleMaps/RochesterNY'

In [42]: frame['a'][50]
Out[42]: 'Mozilla/5.0 (Windows NT 5.1; rv:10.0.2) Gecko/20100101 Firefox/10.0.2'

In [43]: frame['a'][51][:50]  # long line
Out[43]: 'Mozilla/5.0 (Linux; U; Android 2.2.2; en-us; LG-P9'
```

解析这些“代理”字符串中的所有有趣信息可能看起来是一项艰巨的任务。一种可能的策略是分离字符串中的第一个标记（大致对应于浏览器功能），并制作另一个用户行为摘要：

```
In [44]: results = pd.Series([x.split()[0] for x in frame.a.dropna()])

In [45]: results[:5]
Out[45]:
0              Mozilla/5.0
1    GoogleMaps/RochesterNY
2              Mozilla/4.0
3              Mozilla/5.0
4              Mozilla/5.0
dtype: object

In [46]: results.value_counts()[:8]
Out[46]:
Mozilla/5.0                  2594
Mozilla/4.0                   601
GoogleMaps/RochesterNY        121
Opera/9.80                     34
TEST_INTERNET_AGENT            24
GoogleProducer                 21
Mozilla/6.0                     5
BlackBerry8520/5.0.0.681        4
dtype: int64
```

现在，假设你想将顶级时区分解为 Windows 用户和非 Windows 用户。为了简化，我们假设如果代理字符串中包含字符串 'Windows'，则该用户使用 Windows。由于某些代理缺失，我们将从数据中排除这些：

```
In [47]: cframe = frame[frame.a.notna()]
```

然后我们想计算每一行是否为 Windows 的值：

```
In [49]: cframe['os'] = np.where(cframe['a'].str.contains('Windows'),
    ....:                     'Windows', 'Not Windows')

In [50]: cframe['os'][:5]
Out[50]:
0         Windows
1    Not Windows
2         Windows
3    Not Windows
4         Windows
Name: os, dtype: object
```

然后，你可以按其时区列和这个新的操作系统列表对数据进行分组：

```
In [51]: by_tz_os = cframe.groupby(['tz', 'os'])
```

组计数类似于 `value_counts` 函数，可以使用 `size` 计算。然后使用 `unstack` 将此结果重塑为表格：

```
In [52]: agg_counts = by_tz_os.size().unstack().fillna(0)

In [53]: agg_counts[:10]
Out[53]:
os                 Not Windows  Windows
tz
Africa/Cairo              245.0    276.0
Africa/Casablanca           0.0      3.0
Africa/Ceuta                0.0      2.0
Africa/Johannesburg         0.0      1.0
Africa/Lusaka               0.0      1.0
America/Anchorage           4.0      1.0
America/Argentina/Buenos_Aires  1.0      0.0
America/Argentina/Cordoba   0.0      1.0
America/Argentina/Mendoza   0.0      1.0
```

最后，让我们选择总体上排名靠前的时区。为此，我从 `agg_counts` 中的行计数构建一个间接索引数组：

```
# Use to sort in ascending order
In [54]: indexer = agg_counts.sum(1).argsort()

In [55]: indexer[:10]
Out[55]:
tz
Africa/Cairo                20
Africa/Casablanca           21
Africa/Ceuta                92
Africa/Johannesburg         87
Africa/Lusaka               53
America/Anchorage           54
America/Argentina/Buenos_Aires  57
America/Argentina/Cordoba   26
America/Argentina/Mendoza   55
dtype: int64
```

我使用 `take` 按该顺序选择行，然后切片出最后 10 行（最大值）：

```
In [56]: count_subset = agg_counts.take(indexer[-10:])

In [57]: count_subset
Out[57]:
os                 Not Windows  Windows
tz
America/Sao_Paulo         13.0     20.0
Europe/Madrid             16.0     19.0
Pacific/Honolulu           0.0     36.0
Asia/Tokyo                 2.0     35.0
Europe/London             43.0     31.0
America/Denver           132.0     59.0
America/Los_Angeles      130.0    252.0
America/Chicago          115.0    285.0
Africa/Cairo             245.0    276.0
America/New_York         339.0    912.0
```

pandas 有一个名为 `nlargest` 的便捷方法，可以完成相同的操作：

```
In [58]: agg_counts.sum(1).nlargest(10)
Out[58]:
tz
America/New_York      1251.0
America/Chicago        521.0
America/Los_Angeles    400.0
America/Denver         382.0
Africa/Cairo           191.0
Europe/London           74.0
Asia/Tokyo              37.0
Pacific/Honolulu        36.0
Europe/Madrid           35.0
America/Sao_Paulo       33.0
dtype: float64
```

然后，可以使用 seaborn 的 `barplot` 函数绘制分组条形图，比较 Windows 和非 Windows 用户的数量（见图 14-2）：

```
# Rearrange the data for plotting
In [60]: count_subset = count_subset.stack()

In [61]: count_subset.name = 'total'

In [62]: count_subset = count_subset.reset_index()

In [63]: count_subset[:10]
Out[63]:
          tz          os  total
0  America/Sao_Paulo  Not Windows   13.0
1  America/Sao_Paulo      Windows   20.0
2      Europe/Madrid  Not Windows   16.0
3      Europe/Madrid      Windows   19.0
4   Pacific/Honolulu  Not Windows    0.0
5   Pacific/Honolulu      Windows   36.0
6        Asia/Tokyo  Not Windows    2.0
7        Asia/Tokyo      Windows   35.0
8     Europe/London  Not Windows   43.0
9     Europe/London      Windows   31.0

In [64]: sns.barplot(x='total', y='tz', hue='os', data=count_subset)
```

![](img/e0aed924a7c8ad029619b83820f6e774_591_0.png)

图 14-2. 按 Windows 和非 Windows 用户划分的顶级时区

在较小的组中，Windows 用户的相对百分比有点难以看清，因此让我们将组百分比标准化为总和为 1：

```python
def norm_total(group):
    group['normed_total'] = group.total / group.total.sum()
    return group
```

```
results = count_subset.groupby('tz').apply(norm_total)
```

然后在图 14-3 中绘制：

```
In [67]: sns.barplot(x='normed_total', y='tz', hue='os', data=results)
```

![](img/e0aed924a7c8ad029619b83820f6e774_592_0.png)

图 14-3. 顶级时区中 Windows 和非 Windows 用户的百分比

我们本可以使用 `groupby` 的 `transform` 方法更有效地计算标准化总和：

```
In [68]: g = count_subset.groupby('tz')

In [69]: results2 = count_subset.total / g.total.transform('sum')
```

## 14.2 MovieLens 1M 数据集

GroupLens Research 提供了多个电影评分数据集，这些数据收集自 1990 年代末和 2000 年代初的 MovieLens 用户。这些数据提供电影评分、电影元数据（类型和年份）以及有关用户的人口统计数据（年龄、邮政编码、性别识别和职业）。此类数据在开发基于机器学习算法的推荐系统时通常很有趣。虽然我们不会在本书中详细探讨机器学习技术，但我将向你展示如何将像这样的数据集切片和切块成你需要的确切形式。

MovieLens 1M 数据集包含从 6,000 个用户对 4,000 部电影收集的 100 万条评分。它分布在三个表中：评分、用户信息和电影信息。从 ZIP 文件中提取数据后，我们可以使用 `pandas.read_table` 将每个表加载到 pandas DataFrame 对象中：

```python
import pandas as pd

unames = ['user_id', 'gender', 'age', 'occupation', 'zip']
users = pd.read_table('datasets/movielens/users.dat', sep='::',
                      header=None, names=unames, engine='python')

rnames = ['user_id', 'movie_id', 'rating', 'timestamp']
ratings = pd.read_table('datasets/movielens/ratings.dat', sep='::',
                        header=None, names=rnames, engine='python')

mnames = ['movie_id', 'title', 'genres']
movies = pd.read_table('datasets/movielens/movies.dat', sep='::',
                       header=None, names=mnames, engine='python')
```

你可以通过切片查看每个 DataFrame 的前几行来验证一切是否成功：

```
In [71]: users[:5]
Out[71]:
   user_id gender  age  occupation    zip
0        1      F    1          10  48067
1        2      M   56          16  70072
2        3      M   25          15  55117
3        4      M   45           7  02460
4        5      M   25          20  55455
```

```
In [72]: ratings[:5]
Out[72]:
   user_id  movie_id  rating  timestamp
0        1      1193       5  978300760
1        1       661       3  978302109
2        1       914       3  978301968
3        1      3408       4  978300275
4        1      2355       5  978824291
```

```
In [73]: movies[:5]
Out[73]:
   movie_id                               title genres
0         1                    Toy Story (1995)  Animation|Children's|Comedy
1         2                      Jumanji (1995)  Adventure|Children's|Fantasy
2         3             Grumpier Old Men (1995)  Comedy|Romance
3         4            Waiting to Exhale (1995)  Comedy|Drama
4         5  Father of the Bride Part II (1995)  Comedy
```

```
In [74]: ratings
Out[74]:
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

请注意，年龄和职业被编码为整数，表示数据集 *README* 文件中描述的组。分析分布在三个表中的数据并非易事；例如，假设你想按性别和年龄计算特定电影的平均评分。正如你将看到的，将所有数据合并到一个表中会更方便。使用 pandas 的 `merge` 函数，我们首先将 `ratings` 与 `users` 合并，然后将该结果与电影数据。pandas 根据重叠的列名推断用于合并（或连接）的键：

```
In [75]: data = pd.merge(pd.merge(ratings, users), movies)
```

```
In [76]: data
Out[76]:
```

| zip | user_id | movie_id | rating | timestamp | gender | age | occupation |
|---|---|---|---|---|---|---|---|
| 48067 | 1 | 1193 | 5 | 978300760 | F | 1 | 10 |
| 70072 | 2 | 1193 | 5 | 978298413 | M | 56 | 16 |
| 32793 | 12 | 1193 | 4 | 978220179 | M | 25 | 12 |
| 22903 | 15 | 1193 | 4 | 978199279 | M | 25 | 7 |
| 95350 | 17 | 1193 | 5 | 978158471 | M | 50 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 47901 | 5949 | 2198 | 5 | 958846401 | M | 18 | 17 |
| 30030 | 5675 | 2703 | 3 | 976029116 | M | 35 | 14 |
| 92886 | 5780 | 2845 | 1 | 958153068 | M | 18 | 17 |
| 55410 | 5851 | 3607 | 5 | 957756608 | F | 18 | 20 |
| 35401 | 5938 | 2909 | 4 | 957273353 | M | 25 | 1 |

| title | genres |
|---|---|
| One Flew Over the Cuckoo's Nest (1975) | Drama |
| One Flew Over the Cuckoo's Nest (1975) | Drama |
| One Flew Over the Cuckoo's Nest (1975) | Drama |
| One Flew Over the Cuckoo's Nest (1975) | Drama |
| One Flew Over the Cuckoo's Nest (1975) | Drama |
| ... | ... |
| Modulations (1998) | Documentary |
| Broken Vessels (1998) | Drama |
| White Boys (1999) | Drama |
| One Little Indian (1973) | Comedy|Drama|Western |
| Five Wives, Three Secretaries and Me (1998) | Documentary |

[1000209 行 x 10 列]

```
In [77]: data.iloc[0]
Out[77]:
```

| | |
|---|---|
| user_id | 1 |
| movie_id | 1193 |
| rating | 5 |
| timestamp | 978300760 |
| gender | F |
| age | 1 |
| occupation | 10 |
| zip | 48067 |
| title | One Flew Over the Cuckoo's Nest (1975) |
| genres | Drama |

Name: 0, dtype: object

要按性别分组获取每部电影的平均评分，我们可以使用 `pivot_table` 方法：

```
In [78]: mean_ratings = data.pivot_table('rating', index='title',
   ....:                             columns='gender', aggfunc='mean')

In [79]: mean_ratings[:5]
Out[79]:
gender         F         M
title
$1,000,000 Duck (1971)  3.375000  2.761905
'Night Mother (1986)   3.388889  3.352941
'Til There Was You (1997)  2.675676  2.733333
'burbs, The (1989)     2.793478  2.962085
...And Justice for All (1979)  3.828571  3.689024
```

这生成了另一个 DataFrame，其中包含平均评分，电影标题作为行标签（“索引”），性别作为列标签。我首先筛选出至少收到 250 条评分的电影（一个任意的数字）；为此，我按标题对数据进行分组，并使用 `size()` 获取每个标题的分组大小 Series：

```
In [80]: ratings_by_title = data.groupby('title').size()

In [81]: ratings_by_title[:10]
Out[81]:
title
$1,000,000 Duck (1971)                 37
'Night Mother (1986)                  70
'Til There Was You (1997)             52
'burbs, The (1989)                   303
...And Justice for All (1979)        199
1-900 (1994)                           2
10 Things I Hate About You (1999)    700
101 Dalmatians (1961)                565
101 Dalmatians (1996)                364
12 Angry Men (1957)                  616
dtype: int64

In [82]: active_titles = ratings_by_title.index[ratings_by_title >= 250]

In [83]: active_titles
Out[83]:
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

然后，可以使用至少收到 250 条评分的电影标题索引从 `mean_ratings` 中选择行：

```
# 按索引选择行
In [84]: mean_ratings = mean_ratings.loc[active_titles]

In [85]: mean_ratings
Out[85]:
gender					F		M
title
'burbs, The (1989)				2.793478	2.962085
10 Things I Hate About You (1999)	3.646552	3.311966
101 Dalmatians (1961)			3.791444	3.500000
101 Dalmatians (1996)			3.240000	2.911215
12 Angry Men (1957)			4.184397	4.328421
...					...		...
Young Guns (1988)			3.371795	3.425620
Young Guns II (1990)			2.934783	2.904025
Young Sherlock Holmes (1985)		3.514706	3.363344
Zero Effect (1998)			3.864407	3.723140
eXistenZ (1999)				3.098592	3.289086
[1216 行 x 2 列]
```

要查看女性观众中最受欢迎的电影，我们可以按 F 列降序排序：

```
In [87]: top_female_ratings = mean_ratings.sort_values(by='F',
ascending=False)

In [88]: top_female_ratings[:10]
Out[88]:
gender					F		M
title
Close Shave, A (1995)				4.644444	4.473795
Wrong Trousers, The (1993)			4.588235	4.478261
Sunset Blvd. (a.k.a. Sunset Boulevard) (1950)	4.572650	4.464589
Wallace & Gromit: The Best of Aardman Animation (1996)	4.563107	4.385075
Schindler's List (1993)				4.562602	4.491415
Shawshank Redemption, The (1994)		4.539075	4.560625
Grand Day Out, A (1992)				4.537879	4.293255
To Kill a Mockingbird (1962)			4.536667	4.372611
Creature Comforts (1990)				4.513889	4.272277
Usual Suspects, The (1995)			4.513317	4.518248

# 衡量评分分歧

假设你想找出男性和女性观众之间最具争议的电影。一种方法是向 `mean_ratings` 添加一列，包含均值之差，然后按该列排序：

```
In [89]: mean_ratings['diff'] = mean_ratings['M'] - mean_ratings['F']
```

按 'diff' 排序会得到评分差异最大的电影，这样我们就能看到哪些电影更受女性欢迎：

```
In [90]: sorted_by_diff = mean_ratings.sort_values(by='diff')

In [91]: sorted_by_diff[:10]
Out[91]:
```

| gender | F | M | diff |
|---|---|---|---|
| Dirty Dancing (1987) | 3.790378 | 2.959596 | -0.830782 |
| Jumpin' Jack Flash (1986) | 3.254717 | 2.578358 | -0.676359 |
| Grease (1978) | 3.975265 | 3.367041 | -0.608224 |
| Little Women (1994) | 3.870588 | 3.321739 | -0.548849 |
| Steel Magnolias (1989) | 3.901734 | 3.365957 | -0.535777 |
| Anastasia (1997) | 3.800000 | 3.281609 | -0.518391 |
| Rocky Horror Picture Show, The (1975) | 3.673016 | 3.160131 | -0.512885 |
| Color Purple, The (1985) | 4.158192 | 3.659341 | -0.498851 |
| Age of Innocence, The (1993) | 3.827068 | 3.339506 | -0.487561 |
| Free Willy (1993) | 2.921348 | 2.438776 | -0.482573 |

反转行的顺序并再次切片前 10 行，我们得到男性更喜欢而女性评分不那么高的电影：

```
# 反转行顺序，取前 10 行
In [92]: sorted_by_diff[::-1][:10]
Out[92]:
```

| gender | F | M | diff |
|---|---|---|---|
| Good, The Bad and The Ugly, The (1966) | 3.494949 | 4.221300 | 0.726351 |
| Kentucky Fried Movie, The (1977) | 2.878788 | 3.555147 | 0.676359 |
| Dumb & Dumber (1994) | 2.697987 | 3.336595 | 0.638608 |
| Longest Day, The (1962) | 3.411765 | 4.031447 | 0.619682 |
| Cable Guy, The (1996) | 2.250000 | 2.863787 | 0.613787 |
| Evil Dead II (Dead By Dawn) (1987) | 3.297297 | 3.909283 | 0.611985 |
| Hidden, The (1987) | 3.137931 | 3.745098 | 0.607167 |
| Rocky III (1982) | 2.361702 | 2.943503 | 0.581801 |
| Caddyshack (1980) | 3.396135 | 3.969737 | 0.573602 |
| For a Few Dollars More (1965) | 3.409091 | 3.953795 | 0.544704 |

假设你想找出观众中分歧最大的电影，与性别认同无关。分歧可以通过评分的方差或标准差来衡量：

```
# 按标题分组的评分标准差
In [93]: rating_std_by_title = data.groupby('title')['rating'].std()

# 筛选到 active_titles
In [94]: rating_std_by_title = rating_std_by_title.loc[active_titles]

# 按值降序排列 Series
In [95]: rating_std_by_title.sort_values(ascending=False)[:10]
Out[95]:
title
Dumb & Dumber (1994) 1.321333
Blair Witch Project, The (1999) 1.316368
Natural Born Killers (1994) 1.307198
Tank Girl (1995) 1.277695
Rocky Horror Picture Show, The (1975) 1.260177
Eyes Wide Shut (1999) 1.259624
Evita (1996) 1.253631
Billy Madison (1995) 1.249970
Fear and Loathing in Las Vegas (1998) 1.246408
Bicentennial Man (1999) 1.245533
Name: rating, dtype: float64
```

你可能已经注意到，电影类型以管道符（|）分隔的字符串形式给出，因为一部电影可以属于多种类型。为了帮助我们按类型对评分数据进行分组，我们可以利用 DataFrame 的 `explode` 方法。让我们看看这是如何工作的。首先，我们可以使用 Series 的 `str.split` 方法将类型字符串拆分为类型列表：

```
In [96]: movies.genres[:5]
Out[96]:
0 Animation|Children's|Comedy
1 Adventure|Children's|Fantasy
2 Comedy|Romance
3 Comedy|Drama
4 Comedy
Name: genres, dtype: object

In [97]: movies.genres[:5].str.split('|')
```

Out[97]:
0     [动画, 儿童, 喜剧]
1     [冒险, 儿童, 奇幻]
2                   [喜剧, 爱情]
3                     [喜剧, 剧情]
4                           [喜剧]
Name: genres, dtype: object

In [98]: movies['genre'] = movies.pop('genres').str.split('|')

In [99]: movies[:5]
Out[99]:
   movie_id                              title  \n0         1                    Toy Story (1995)   
1         2                      Jumanji (1995)   
2         3             Grumpier Old Men (1995)   
3         4            Waiting to Exhale (1995)   
4         5  Father of the Bride Part II (1995)   

                  genre  
0  [动画, 儿童, 喜剧]  
1  [冒险, 儿童, 奇幻]  
2              [喜剧, 爱情]  
3                [喜剧, 剧情]  
4                      [喜剧]

现在，调用 `movies.explode('genre')` 会生成一个新的 DataFrame，其中电影类型列表中的每个“内部”元素都对应一行。例如，如果一部电影同时被归类为喜剧和爱情片，那么结果中将有两行，一行是“喜剧”，另一行是“爱情”：

In [100]: movies_exploded = movies.explode('genre')

In [101]: movies_exploded[:10]
Out[101]:
   movie_id                              title       genre
0         1                    Toy Story (1995)   动画
0         1                    Toy Story (1995)  儿童
0         1                    Toy Story (1995)      喜剧
1         2                      Jumanji (1995)   冒险
1         2                      Jumanji (1995)  儿童
1         2                      Jumanji (1995)     奇幻
2         3             Grumpier Old Men (1995)      喜剧
2         3             Grumpier Old Men (1995)     爱情
3         4            Waiting to Exhale (1995)      喜剧
3         4            Waiting to Exhale (1995)       剧情

现在，我们可以将三个表合并在一起，并按类型分组：

In [102]: ratings_with_genre = pd.merge(pd.merge(movies_exploded,
ratings), users

In [103]: ratings_with_genre.iloc[0]
Out[103]:
movie_id                     1
title           Toy Story (1995)
genre                  动画
user_id                      1
rating                       5
timestamp           978824268
gender                       F
age                          1
occupation                  10
zip                      48067
Name: 0, dtype: object

In [104]: genre_ratings = (ratings_with_genre.groupby(['genre', 'age'])
     ...:                     ['rating'].mean()
     ...:                     .unstack('age'))

In [105]: genre_ratings[:10]
Out[105]:
age             1         18        25        35        45        50  \ngenre                                                                  
动作      3.506385  3.447097  3.453358  3.538107  3.528543  3.611333   
冒险   3.449975  3.408525  3.443163  3.515291  3.528963  3.628163   
动画   3.476113  3.624014  3.701228  3.740545  3.734856  3.780020   
儿童  3.241642  3.294257  3.426873  3.518423  3.527593  3.556555   
喜剧      3.497491  3.460417  3.490385  3.561984  3.591789  3.646868   
犯罪       3.710170  3.668054  3.680321  3.733736  3.750661  3.810688   
纪录片 3.730769  3.865865  3.946690  3.953747  3.966521  3.908108   
剧情       3.794735  3.721930  3.726428  3.782512  3.784356  3.878415   
奇幻     3.317647  3.353778  3.452484  3.482301  3.532468  3.581570   
黑色电影   4.145455  3.997368  4.058725  4.064910  4.105376  4.175401   

age                56  
genre                 
动作       3.610709  
冒险    3.649064  
动画    3.756233  
儿童   3.621822  
喜剧       3.650949  
犯罪        3.832549  
纪录片  3.961538  
剧情        3.933465  
奇幻      3.532700  
黑色电影    4.125932

## 14.3 美国婴儿姓名 1880–2010

美国社会保障局（SSA）提供了从1880年至今的婴儿姓名频率数据。Hadley Wickham，几本流行的R包的作者，经常使用这个数据集来说明R中的数据操作。

我们需要进行一些数据整理来加载这个数据集，但一旦完成，我们将得到一个如下所示的 DataFrame：

In [4]: names.head(10)
Out[4]:
      name sex  births  year
0     Mary   F    7065  1880
1     Anna   F    2604  1880
2     Emma   F    2003  1880
3  Elizabeth   F    1939  1880
4    Minnie   F    1746  1880
5  Margaret   F    1578  1880
6      Ida   F    1472  1880
7    Alice   F    1414  1880
8    Bertha   F    1320  1880
9     Sarah   F    1288  1880

你可能想对这个数据集做很多事情：

-   可视化特定名字（你自己的或其他名字）的婴儿比例随时间的变化
-   确定一个名字的相对排名
-   确定每年最受欢迎的名字，或者流行度上升或下降最多的名字
-   分析名字的趋势：元音、辅音、长度、整体多样性、拼写变化、首字母和尾字母
-   分析趋势的外部来源：圣经名字、名人、人口变化

利用本书中的工具，许多此类分析都是可以实现的，因此我将引导你完成其中一些。

在撰写本文时，美国社会保障局提供数据文件，每年一个文件，包含每个性别/姓名组合的出生总数。这些文件的原始存档可以从 [http://www.ssa.gov/oact/babynames/limits.html](http://www.ssa.gov/oact/babynames/limits.html) 获取。

如果在你阅读本文时此页面已被移动，很可能可以通过互联网搜索再次找到。下载“National data”文件 *names.zip* 并解压后，你将得到一个包含一系列文件（如 `yob1880.txt`）的目录。我使用 Unix 的 `head` 命令查看其中一个文件的前10行（在 Windows 上，你可以使用 `more` 命令或在文本编辑器中打开它）：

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

由于这已经是逗号分隔的形式，因此可以使用 `pandas.read_csv` 加载到 DataFrame 中：

In [107]: import pandas as pd

In [108]: names1880 = pd.read_csv('datasets/babynames/yob1880.txt',
     ...:                     names=['name', 'sex', 'births'])

In [109]: names1880
Out[109]: 
           name sex  births
0         Mary   F    7065
1         Anna   F    2604
2         Emma   F    2003
3    Elizabeth   F    1939
4       Minnie   F    1746
...        ...  ..     ...
1995    Woodie   M       5
1996    Worthy   M       5
1997     Wright   M       5
1998       York   M       5
1999  Zachariah   M       5

[2000 rows x 3 columns]

这些文件仅包含每年至少出现五次的名字，因此为简单起见，我们可以使用按性别分组的 births 列的总和作为该年的出生总数：

In [110]: names1880.groupby('sex').births.sum()
Out[110]: 
sex
F     90993
M    110493
Name: births, dtype: int64

由于数据集按年份拆分为文件，首先要做的事情之一是将所有数据组装成一个 DataFrame，并进一步添加一个 `year` 字段。你可以使用 `pandas.concat` 来完成此操作：

years = range(1880, 2011)

pieces = []
columns = ['name', 'sex', 'births']

for year in years:
    path = 'datasets/babynames/yob%d.txt' % year
    frame = pd.read_csv(path, names=columns)

    frame['year'] = year
    pieces.append(frame)

# Concatenate everything into a single DataFrame
names = pd.concat(pieces, ignore_index=True)

这里需要注意几点。首先，请记住 `concat` 默认按行方向组合 DataFrame 对象。其次，你必须传递 `ignore_index=True`，因为我们不关心保留从 `read_csv` 返回的原始行号。因此，我们现在拥有一个包含所有年份所有姓名数据的单一 DataFrame：

In [112]: names
Out[112]: 
        name sex  births  year
0       Mary   F    7065  1880
1       Anna   F    2604  1880
2       Emma   F    2003  1880
3  Elizabeth   F    1939  1880
4     Minnie   F    1746  1880
...       ...  ..     ...   ...
1690779  Zymaire   M       5  2010
1690780   Zyonne   M       5  2010
1690781  Zyquarius   M       5  2010
1690782      Zyran   M       5  2010
1690783      Zzyzx   M       5  2010
[1690784 rows x 4 columns]

有了这些数据，我们已经可以开始使用 `groupby` 或 `pivot_table` 在年份和性别级别上聚合数据（参见图14-4）：

In [113]: total_births = names.pivot_table('births', index='year',
    .....:                                 columns='sex', aggfunc=sum)

In [114]: total_births.tail()
Out[114]:
sex          F        M
year
2006  1896468  2050234
2007  1916888  2069242
2008  1883645  2032310
2009  1827643  1973359
2010  1759010  1898382

In [115]: total_births.plot(title='按性别和年份统计的总出生人数')

![](img/e0aed924a7c8ad029619b83820f6e774_606_0.png)

图 14-4. 按性别和年份统计的总出生人数

接下来，我们插入一个名为 `prop` 的列，其中包含每个名字的婴儿数占总出生人数的比例。`prop` 值为 `0.02` 表示每 100 个婴儿中有 2 个被赋予了某个特定名字。因此，我们按年份和性别对数据进行分组，然后为每个组添加新列：

```python
def add_prop(group):
    group['prop'] = group.births / group.births.sum()
    return group
names = names.groupby(['year', 'sex']).apply(add_prop)
```

生成的完整数据集现在包含以下列：

In [117]: names
Out[117]:
          name sex  births  year      prop
0        Mary   F    7065  1880  0.077643
1        Anna   F    2604  1880  0.028618
2        Emma   F    2003  1880  0.022013
3   Elizabeth   F    1939  1880  0.021309
4      Minnie   F    1746  1880  0.019188
...
1690779  Zymaire   M       5  2010  0.000003
1690780   Zyonne   M       5  2010  0.000003
1690781  Zyquarius   M       5  2010  0.000003
1690782     Zyran   M       5  2010  0.000003
1690783     Zzyzx   M       5  2010  0.000003
[1690784 rows x 5 columns]

在执行此类分组操作时，进行健全性检查通常很有价值，例如验证所有组内的 `prop` 列之和是否为 1：

In [118]: names.groupby(['year', 'sex']).prop.sum()
Out[118]:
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

现在，我将提取数据的一个子集以方便进一步分析：每个性别/年份组合的前 1,000 个名字。这又是一个分组操作：

```python
def get_top1000(group):
    return group.sort_values(by='births', ascending=False)[:1000]
grouped = names.groupby(['year', 'sex'])
```

```python
top1000 = grouped.apply(get_top1000)
# 丢弃分组索引，不需要
top1000 = top1000.reset_index(drop=True)
```

另一种更“手动”的方法如下：

```python
pieces = []
for year, group in names.groupby(['year', 'sex']):
    pieces.append(group.sort_values(by='births', ascending=False)[:1000])
top1000 = pd.concat(pieces, ignore_index=True)
```

生成的数据集现在小了很多：

In [120]: top1000
Out[120]:
          name sex  births  year      prop
0        Mary   F    7065  1880  0.077643
1        Anna   F    2604  1880  0.028618
2        Emma   F    2003  1880  0.022013
3   Elizabeth   F    1939  1880  0.021309
4      Minnie   F    1746  1880  0.019188
...       ...  ..     ...   ...       ...
261872  Camilo   M     194  2010  0.000102
261873  Destin   M     194  2010  0.000102
261874  Jaquan   M     194  2010  0.000102
261875   Jaydan   M     194  2010  0.000102
261876   Maxton   M     193  2010  0.000102
[261877 rows x 5 columns]

我们将在接下来的数据分析中使用这个前 1,000 名数据集。

### 分析命名趋势

掌握了完整数据集和前 1,000 名数据集后，我们可以开始分析各种感兴趣的命名趋势。首先，我们可以将前 1,000 个名字分为男孩和女孩部分：

In [121]: boys = top1000[top1000.sex == 'M']

In [122]: girls = top1000[top1000.sex == 'F']

简单的时间序列，例如每年叫 John 或 Mary 的人数，可以绘制出来，但需要一些处理才能更有用。让我们按年份和名字创建一个总出生人数的数据透视表：

In [123]: total_births = top1000.pivot_table('births', index='year',
    .....:                                     columns='name',
    .....:                                     aggfunc=sum)

现在，可以使用 DataFrame 的 `plot` 方法为少数几个名字绘制图表（图 14-5 显示了结果）：

In [124]: total_births.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 131 entries, 1880 to 2010
Columns: 6868 entries, Aaden to Zuri
dtypes: float64(6868)
memory usage: 6.9 MB

In [125]: subset = total_births[['John', 'Harry', 'Mary', 'Marilyn']]

In [126]: subset.plot(subplots=True, figsize=(12, 10), grid=False,
    .....:             title="每年出生人数")

# 每年出生人数

![](img/e0aed924a7c8ad029619b83820f6e774_610_0.png)

图 14-5. 随时间变化的几个男孩和女孩名字

看到这个，你可能会得出结论：这些名字在美国人口中已经不再流行。但实际情况实际上比这更复杂，正如下一节将要探讨的那样。

### 衡量命名多样性的增加

图表中下降的一个解释是，越来越少的父母为孩子选择常见的名字。这个假设可以在数据中得到探索和证实。一个衡量标准是前 1,000 个最受欢迎名字所代表的出生比例，我按年份和性别对其进行汇总和绘图（图 14-6 显示了结果图）：

In [128]: table = top1000.pivot_table('prop', index='year',
     ...:                     columns='sex', aggfunc=sum)

In [129]: table.plot(title='按年份和性别统计的 top1000.prop 之和',
     ...:            yticks=np.linspace(0, 1.2, 13), xticks=range(1880,
     ...:            2020, 10)
     ...: )

![](img/e0aed924a7c8ad029619b83820f6e774_612_0.png)

图 14-6. 按性别统计的前 1000 名名字所代表的出生比例

你可以看到，确实，命名多样性似乎在增加（前 1,000 名的总比例在下降）。另一个有趣的指标是，在出生人数的前 50% 中，按受欢迎程度从高到低排列的不同名字的数量。这个数字计算起来更复杂。让我们只考虑 2010 年的男孩名字：

In [130]: df = boys[boys.year == 2010]

In [131]: df
Out[131]:
          name sex  births  year      prop
260877   Jacob   M   21875  2010  0.011523
260878   Ethan   M   17866  2010  0.009411
260879 Michael   M   17133  2010  0.009025
260880  Jayden   M   17030  2010  0.008971
260881 William   M   16870  2010  0.008887
      ...     ...     ...     ...       ...
261872  Camilo   M     194  2010  0.000102
261873  Destin   M     194  2010  0.000102
261874  Jaquan   M     194  2010  0.000102
261875   Jaydan   M     194  2010  0.000102
261876   Maxton   M     193  2010  0.000102
[1000 rows x 5 columns]

将 `prop` 按降序排序后，我们想知道需要多少个最受欢迎的名字才能达到 50%。你可以写一个 `for` 循环来完成这个，但使用向量化的 NumPy 方法计算效率更高。取 `prop` 的累积和 `cumsum`，然后调用 `searchsorted` 方法，返回累积和中需要插入 0.5 才能保持其排序顺序的位置：

In [132]: prop_cumsum = df.sort_values(by='prop',
           ascending=False).prop.cumsum()

In [133]: prop_cumsum[:10]
Out[133]:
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

In [134]: prop_cumsum.to_numpy().searchsorted(0.5)
Out[134]: 116

由于数组索引从零开始，将此结果加 1 得到 117。相比之下，在 1900 年这个数字要小得多：

In [135]: df = boys[boys.year == 1900]

In [136]: in1900 = df.sort_values(by='prop',
ascending=False).prop.cumsum()

In [137]: in1900.to_numpy().searchsorted(0.5) + 1
Out[137]: 25

现在你可以将此操作应用于每个年份/性别组合，使用 `groupby` 对这些字段进行分组，并 `apply` 一个返回每个组计数的函数：

```python
def get_quantile_count(group, q=0.5):
    group = group.sort_values(by='prop', ascending=False)
    return group.prop.cumsum().to_numpy().searchsorted(q) + 1

diversity = top1000.groupby(['year', 'sex']).apply(get_quantile_count)
diversity = diversity.unstack('sex')
```

生成的 DataFrame `diversity` 现在有两个时间序列，每个性别一个，以年份为索引。这可以在 IPython 中检查，并像之前一样绘图（见图 14-7）：

In [140]: diversity.head()
Out[140]:
sex      F    M
year
1880    38   14
1881    38   14
1882    38   15
1883    39   15
1884    39   16

In [141]: diversity.plot(title="前 50% 出生人数中的流行名字数量")

### “末字母”革命

2007年，婴儿姓名研究者劳拉·瓦滕伯格指出，过去100年间，男孩姓名按末字母的分布发生了显著变化。为观察这一现象，我们首先按年份、性别和末字母汇总完整数据集中的所有出生记录：

```python
# extract last letter from name column
get_last_letter = lambda x: x[-1]
last_letters = names.name.map(get_last_letter)
last_letters.name = 'last_letter'

table = names.pivot_table('births', index=last_letters,
                          columns=['sex', 'year'], aggfunc=sum)
```

然后我们选取跨越历史的三个代表性年份，并打印前几行：

```python
In [143]: subtable = table.reindex(columns=[1910, 1960, 2010],
                                level='year')

In [144]: subtable.head()
Out[144]:
sex          F                             M
year      1910    1960    2010    1910    1960    2010
last_letter
a        108376.0  691247.0  670605.0  977.0  5204.0  28438.0
b              NaN    694.0    450.0  411.0  3912.0  38859.0
c            5.0     49.0    946.0  482.0 15476.0  23125.0
d          6750.0   3729.0   2607.0 22111.0 262112.0  44398.0
e        133569.0  435013.0  313833.0 28655.0 178823.0 129012.0
```

接下来，按总出生数对表格进行归一化，以计算一个新表格，其中包含每个性别以每个字母结尾的出生数占总出生数的比例：

```python
In [145]: subtable.sum()
Out[145]:
sex  year
F    1910     396416.0
     1960    2022062.0
     2010    1759010.0
M    1910     194198.0
     1960    2132588.0
     2010    1898382.0
dtype: float64

In [146]: letter_prop = subtable / subtable.sum()

In [147]: letter_prop
Out[147]:
```

| sex | F | | | M | | |
|---|---|---|---|---|---|---|
| year | 1910 | 1960 | 2010 | 1910 | 1960 | 2010 |
| last_letter | | | | | | |
| a | 0.273390 | 0.341853 | 0.381240 | 0.005031 | 0.002440 | 0.014980 |
| b | NaN | 0.000343 | 0.000256 | 0.002116 | 0.001834 | 0.020470 |
| c | 0.000013 | 0.000024 | 0.000538 | 0.002482 | 0.007257 | 0.012181 |
| d | 0.017028 | 0.001844 | 0.001482 | 0.113858 | 0.122908 | 0.023387 |
| e | 0.336941 | 0.215133 | 0.178415 | 0.147556 | 0.083853 | 0.067959 |
| ... | ... | ... | ... | ... | ... | ... |
| v | NaN | 0.000060 | 0.000117 | 0.000113 | 0.000037 | 0.001434 |
| w | 0.000020 | 0.000031 | 0.001182 | 0.006329 | 0.007711 | 0.016148 |
| x | 0.000015 | 0.000037 | 0.000727 | 0.003965 | 0.001851 | 0.008614 |
| y | 0.110972 | 0.152569 | 0.116828 | 0.077349 | 0.160987 | 0.058168 |
| z | 0.002439 | 0.000659 | 0.000704 | 0.000170 | 0.000184 | 0.001831 |
| [26 rows x 6 columns] | | | | | | |

现在我们已经得到了字母比例，可以为每个性别按年份绘制条形图（见图14-8）：

```python
import matplotlib.pyplot as plt

fig, axes = plt.subplots(2, 1, figsize=(10, 8))
letter_prop['M'].plot(kind='bar', rot=0, ax=axes[0], title='Male')
letter_prop['F'].plot(kind='bar', rot=0, ax=axes[1], title='Female',
                      legend=False)
```

![](img/e0aed924a7c8ad029619b83820f6e774_618_0.png)

![](img/e0aed924a7c8ad029619b83820f6e774_618_1.png)

图14-8. 以每个字母结尾的男孩和女孩姓名的比例

如你所见，以 *n* 结尾的男孩姓名自1960年代以来经历了显著增长。回到之前创建的完整表格，我再次按年份和性别进行归一化，并为男孩姓名选取一个字母子集，最后进行转置，使每一列成为一个时间序列：

```python
In [150]: letter_prop = table / table.sum()

In [151]: dny_ts = letter_prop.loc[['d', 'n', 'y'], 'M'].T

In [152]: dny_ts.head()
Out[152]: 
last_letter         d         n         y
year                                          
1880         0.083055  0.153213  0.075760
1881         0.083247  0.153214  0.077451
1882         0.085340  0.149560  0.077537
1883         0.084066  0.151646  0.079144
1884         0.086120  0.149915  0.080405
```

有了这个时间序列的DataFrame，我可以再次使用其 `plot` 方法绘制随时间变化的趋势图（见图14-9）：

```python
In [155]: dny_ts.plot()
```

![](img/e0aed924a7c8ad029619b83820f6e774_620_0.png)

图14-9. 出生姓名以d/n/y结尾的男孩比例随时间的变化

### 变成女孩名的男孩名（反之亦然）

另一个有趣的趋势是观察那些在样本早期更受某一性别欢迎，但随着时间的推移逐渐成为另一性别偏好的名字。一个例子是莱斯利（Lesley或Leslie）这个名字。回到 `top1000` DataFrame，我计算数据集中以“lesl”开头的名字列表：

```python
In [156]: all_names = pd.Series(top1000.name.unique())

In [157]: lesley_like =
all_names[all_names.str.lower().str.contains('lesl')]

In [158]: lesley_like
Out[158]:
632      Leslie
2294     Lesley
4262     Leslee
4728      Lesli
6103      Lesly
dtype: object
```

从那里，我们可以筛选出这些名字，并按名字分组汇总出生数，以查看相对频率：

```python
In [159]: filtered = top1000[top1000.name.isin(lesley_like)]

In [160]: filtered.groupby('name').births.sum()
Out[160]:
name
Leslee        1082
Lesley       35022
Lesli          929
Leslie      370429
Lesly        10067
Name: births, dtype: int64
```

接下来，让我们按性别和年份进行汇总，并在年份内进行归一化：

```python
In [161]: table = filtered.pivot_table('births', index='year',
    ....:                              columns='sex', aggfunc='sum')

In [162]: table = table.div(table.sum(1), axis=0)

In [163]: table.tail()
Out[163]:
sex          F    M
year
2006  1.0  NaN
2007  1.0  NaN
2008  1.0  NaN
2009  1.0  NaN
2010  1.0  NaN
```

最后，现在可以绘制按性别随时间变化的分布图（图14-10）：

```python
In [165]: table.plot(style={'M': 'k-', 'F': 'k--'})
```

![](img/e0aed924a7c8ad029619b83820f6e774_622_0.png)

图14-10. 随时间变化的男性/女性莱斯利类名字的比例

## 14.4 USDA食品数据库

美国农业部提供了一个食品营养信息数据库。程序员阿什利·威廉姆斯提供了一个JSON格式的该数据库版本。记录如下所示：

```json
{
    "id": 21441,
    "description": "KENTUCKY FRIED CHICKEN, Fried Chicken, EXTRA CRISPY, Wing, meat and skin with breading",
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

每种食品都有许多标识属性，以及营养成分和份量大小的两个列表。这种形式的数据不太适合分析，因此我们需要做一些工作来将数据整理成更好的形式。

从链接下载并提取数据后，你可以使用任何你选择的JSON库将其加载到Python中。我将使用内置的Python `json` 模块：

```python
In [166]: import json

In [167]: db = json.load(open('datasets/usda_food/database.json'))

In [168]: len(db)
Out[168]: 6636
```

`db` 中的每个条目都是一个字典，包含单个食品的所有数据。'nutrients' 字段是一个字典列表，每个字典对应一种营养素：

```python
In [169]: db[0].keys()
Out[169]: dict_keys(['id', 'description', 'tags', 'manufacturer', 'group', 'portions', 'nutrients'])
```

```python
In [170]: db[0]['nutrients'][0]
Out[170]:
{'value': 25.18,
 'units': 'g',
 'description': 'Protein',
 'group': 'Composition'}
```

```python
In [171]: nutrients = pd.DataFrame(db[0]['nutrients'])
```

```python
In [172]: nutrients[:7]
Out[172]:
   value units                  description       group
0  25.18     g                     Protein  Composition
1  29.20     g           Total lipid (fat)  Composition
2   3.06     g  Carbohydrate, by difference  Composition
3   3.28     g                          Ash       Other
4  376.00   kcal                       Energy       Energy
5   39.28     g                        Water  Composition
6  1573.00    kJ                       Energy       Energy
```

当将字典列表转换为DataFrame时，我们可以指定要提取的字段列表。我们将提取食品名称、分组、ID和制造商：

```python
In [173]: info_keys = ['description', 'group', 'id', 'manufacturer']
```

```python
In [174]: info = pd.DataFrame(db, columns=info_keys)
```

```python
In [175]: info[:5]
Out[175]:
                          description                group    id  \n0                  Cheese, caraway  Dairy and Egg Products  1008   
1                  Cheese, cheddar  Dairy and Egg Products  1009   
2                    Cheese, edam  Dairy and Egg Products  1018   
3                    Cheese, feta  Dairy and Egg Products  1019   
4  Cheese, mozzarella, part skim milk  Dairy and Egg Products  1028   

  manufacturer  
0          NaN  
1          NaN  
2          NaN  
3          NaN  
4          NaN
```

```python
In [176]: info.info()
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

## 14.5 2012年联邦选举委员会数据库

美国联邦选举委员会发布关于政治竞选捐款的数据。这包括捐款人姓名、职业和雇主、地址以及捐款金额。2012年美国总统选举的捐款数据以一个150兆字节的CSV文件*P00000001-ALL.csv*（参见本书的数据仓库）的形式提供，可以使用`pandas.read_csv`加载：

```python
In [196]: fec = pd.read_csv('datasets/fec/P00000001-ALL.csv')

In [197]: fec.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1001731 entries, 0 to 1001730
Data columns (total 16 columns):
 #   Column            Non-Null Count    Dtype  
---  ------            --------------    -----  
 0   cmte_id           1001731 non-null  object 
 1   cand_id           1001731 non-null  object 
 2   cand_nm           1001731 non-null  object 
 3   contbr_nm         1001731 non-null  object 
 4   contbr_city       1001729 non-null  object 
 5   contbr_st         1001731 non-null  object 
 6   contbr_zip        1001729 non-null  object 
 7   contbr_employer   1001729 non-null  object 
 8   contbr_occupation  1001731 non-null  object 
 9   election_type     1001731 non-null  object 
 10  election_dt       1001731 non-null  object 
 11  amount            1001731 non-null  float64
 12  receipt_desc      561868 non-null   object 
 13  memo_cd           561868 non-null   object 
 14  memo_text         561868 non-null   object 
 15  form_tp           1001731 non-null  object 
 16  file_num          1001731 non-null  int64  
 17  tran_id           1001731 non-null  object 
 18  election_prd      1001731 non-null  float64
dtypes: float64(2), int64(1), object(15)
memory usage: 135.6+ MB
```

你可以使用`value_counts`查看食物组的分布：

```python
In [177]: pd.value_counts(info.group)[:10]
Out[177]:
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

现在，为了对所有营养数据进行分析，最简单的方法是将每种食物的营养成分汇总到一个大的表格中。为此，我们需要采取几个步骤。首先，我将把每种食物的营养成分列表转换为一个DataFrame，添加一个食物`id`列，并将该DataFrame追加到一个列表中。然后，可以使用`concat`将它们连接在一起：

```python
nutrients = []

for rec in db:
    fnuts = pd.DataFrame(rec['nutrients'])
    fnuts['id'] = rec['id']
    nutrients.append(fnuts)

nutrients = pd.concat(nutrients, ignore_index=True)
```

如果一切顺利，`nutrients`应该看起来像这样：

```python
In [179]: nutrients
Out[179]:
          value units  description  group
id
0      25.180     g      Protein  Composition
1008
1      29.200     g  Total lipid (fat)  Composition
1008
2          3.060    g      Carbohydrate, by difference  Composition
1008
3          3.280    g                                Ash      Other
1008
4        376.000  kcal                              Energy      Energy
1008
...          ...    ...                              ...      ...
...
389350       0.000   mcg              Vitamin B-12, added      Vitamins
43546
389351       0.000    mg                          Cholesterol      Other
43546
389352       0.072    g      Fatty acids, total saturated      Other
43546
389353       0.028    g  Fatty acids, total monounsaturated      Other
43546
389354       0.041    g  Fatty acids, total polyunsaturated      Other
43546
[389355 rows x 5 columns]
```

我注意到这个DataFrame中存在重复项，因此删除它们会使事情变得更容易：

```python
In [180]: nutrients.duplicated().sum()  # number of duplicates
Out[180]: 14179

In [181]: nutrients = nutrients.drop_duplicates()
```

由于`group`和`description`在两个DataFrame对象中都存在，为了清晰起见，我们可以重命名它们：

```python
In [182]: col_mapping = {'description' : 'food',
     ...:              'group'       : 'fgroup'}

In [183]: info = info.rename(columns=col_mapping, copy=False)

In [184]: info.info()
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
```

```python
In [185]: col_mapping = {'description' : 'nutrient',
     ...:                'group' : 'nutgroup'}
```

```python
In [186]: nutrients = nutrients.rename(columns=col_mapping, copy=False)
```

```python
In [187]: nutrients
Out[187]:
```

| id | value | units | nutrient | nutgroup |
|---|---|---|---|---|
| 0 | 25.180 | g | Protein | Composition |
| 1008 | 29.200 | g | Total lipid (fat) | Composition |
| 1008 | 3.060 | g | Carbohydrate, by difference | Composition |
| 1008 | 3.280 | g | Ash | Other |
| 1008 | 376.000 | kcal | Energy | Energy |
| ... | ... | ... | ... | ... |
| 389350 | 0.000 | mcg | Vitamin B-12, added | Vitamins |
| 43546 | 0.000 | mg | Cholesterol | Other |
| 389352 | 0.072 | g | Fatty acids, total saturated | Other |
| 43546 | 0.028 | g | Fatty acids, total monounsaturated | Other |
| 389354 | 0.041 | g | Fatty acids, total polyunsaturated | Other |
| 43546 | | | | |
| [375176 rows x 5 columns] | | | | |

完成所有这些步骤后，我们就可以将info与nutrients合并了：

```python
In [188]: ndata = pd.merge(nutrients, info, on='id', how='outer')
```

```python
In [189]: ndata.info()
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
```

```python
In [190]: ndata.iloc[30000]
Out[190]:
value                          0.04
units                             g
nutrient                     Glycine
nutgroup                  Amino Acids
id                              6158
food        Soup, tomato bisque, canned, condensed
fgroup              Soups, Sauces, and Gravies
manufacturer                       NaN
Name: 30000, dtype: object
```

我们现在可以按食物组和营养类型绘制中位数值的图表（参见图14-11）：

```python
In [192]: result = ndata.groupby(['nutrient', 'fgroup'])
         ['value'].quantile(0.5)

In [193]: result['Zinc, Zn'].sort_values().plot(kind='barh')
```

![](img/e0aed924a7c8ad029619b83820f6e774_629_0.png)

图14-11. 按食物组划分的锌中位数值

使用`idxmax`或`argmax` Series方法，你可以找到每种营养素含量最高的食物：

```python
by_nutrient = ndata.groupby(['nutgroup', 'nutrient'])

get_maximum = lambda x: x.loc[x.value.idxmax()]
get_minimum = lambda x: x.loc[x.value.idxmin()]
```

```python
max_foods = by_nutrient.apply(get_maximum)[['value', 'food']]

# make the food a little smaller
max_foods.food = max_foods.food.str[:50]
```

生成的DataFrame有点大，无法在书中完整显示；这里仅展示'氨基酸'营养组：

```python
In [195]: max_foods.loc['Amino Acids']['food']
Out[195]:
nutrient
Alanine                          Gelatins, dry powder, unsweetened
Arginine                          Seeds, sesame flour, low-fat
Aspartic acid                          Soy protein isolate
Cystine              Seeds, cottonseed flour, low fat (glandless)
Glutamic acid                          Soy protein isolate
Glycine                          Gelatins, dry powder, unsweetened
Histidine              Whale, beluga, meat, dried (Alaska Native)
Hydroxyproline      KENTUCKY FRIED CHICKEN, Fried Chicken, ORIGINAL RE
Isoleucine          Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Leucine             Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Lysine              Seal, bearded (Oogruk), meat, dried (Alaska Native
Methionine                  Fish, cod, Atlantic, dried and salted
Phenylalanine       Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Proline                     Gelatins, dry powder, unsweetened
Serine              Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Threonine           Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Tryptophan          Sea lion, Steller, meat with fat (Alaska Native)
Tyrosine            Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Valine              Soy protein isolate, PROTEIN TECHNOLOGIES INTERNAT
Name: food, dtype: object
```

```
0           cmte_id  1001731 non-null  object
1           cand_id  1001731 non-null  object
2           cand_nm  1001731 non-null  object
3         contbr_nm  1001731 non-null  object
4        contbr_city  1001712 non-null  object
5         contbr_st  1001727 non-null  object
6        contbr_zip  1001620 non-null  object
7   contbr_employer   988002 non-null  object
8  contbr_occupation   993301 non-null  object
9  contb_receipt_amt  1001731 non-null  float64
10 contb_receipt_dt  1001731 non-null  object
11      receipt_desc   14166 non-null  object
12           memo_cd   92482 non-null  object
13         memo_text   97770 non-null  object
14           form_tp  1001731 non-null  object
15         file_num  1001731 non-null  int64
dtypes: float64(1), int64(1), object(14)
memory usage: 122.3+ MB
```

### 注意
有几位读者要求我将数据集从2012年大选更新到2016年或2020年大选。不幸的是，联邦选举委员会提供的更新数据集变得更大、更复杂，我决定在这里处理它们会分散我想阐述的分析技术的注意力。

DataFrame中的一条样本记录如下所示：

```
In [198]: fec.iloc[123456]
Out[198]:
cmte_id                             C00431445
cand_id                             P80003338
cand_nm                         Obama, Barack
contbr_nm                         ELLMAN, IRA
contbr_city                              TEMPE
contbr_st                                   AZ
contbr_zip                            852816719
contbr_employer    ARIZONA STATE UNIVERSITY
contbr_occupation                  PROFESSOR
contb_receipt_amt                      50.0
contb_receipt_dt                   01-DEC-11
receipt_desc                             NaN
memo_cd                                  NaN
memo_text                                NaN
form_tp                                SA17A
file_num                             772372
Name: 123456, dtype: object
```

你可以思考一些方法来开始切分这些数据，以提取关于捐款者和竞选捐款模式的统计信息。我将向你展示几种不同的分析方法，这些方法应用了本书中的技术。

你可以看到数据中没有政党归属信息，因此添加这个信息会很有用。你可以使用`unique`获取所有唯一政治候选人的列表：

```
In [199]: unique_cands = fec.cand_nm.unique()

In [200]: unique_cands
Out[200]:
array(['Bachmann, Michelle', 'Romney, Mitt', 'Obama, Barack',
       "Roemer, Charles E. 'Buddy' III", 'Pawlenty, Timothy',
       'Johnson, Gary Earl', 'Paul, Ron', 'Santorum, Rick',
       'Cain, Herman', 'Gingrich, Newt', 'McCotter, Thaddeus G',
       'Huntsman, Jon', 'Perry, Rick'], dtype=object)

In [201]: unique_cands[2]
Out[201]: 'Obama, Barack'
```

一种表示政党归属的方法是使用字典：¹

```
parties = {'Bachmann, Michelle': 'Republican',
           'Cain, Herman': 'Republican',
           'Gingrich, Newt': 'Republican',
           'Huntsman, Jon': 'Republican',
           'Johnson, Gary Earl': 'Republican',
           'McCotter, Thaddeus G': 'Republican',
           'Obama, Barack': 'Democrat',
           'Paul, Ron': 'Republican',
           'Pawlenty, Timothy': 'Republican',
           'Perry, Rick': 'Republican',
           "Roemer, Charles E. 'Buddy' III": 'Republican',
           'Romney, Mitt': 'Republican',
           'Santorum, Rick': 'Republican'}
```

现在，使用这个映射和Series对象的`map`方法，你可以根据候选人姓名计算出一个政党数组：

```
In [203]: fec.cand_nm[123456:123461]
Out[203]:
123456    Obama, Barack
123457    Obama, Barack
123458    Obama, Barack
123459    Obama, Barack
123460    Obama, Barack
Name: cand_nm, dtype: object

In [204]: fec.cand_nm[123456:123461].map(parties)
Out[204]:
123456    Democrat
123457    Democrat
123458    Democrat
123459    Democrat
123460    Democrat
Name: cand_nm, dtype: object
```

```
# 将其添加为一列
In [205]: fec['party'] = fec.cand_nm.map(parties)
```

```
In [206]: fec['party'].value_counts()
Out[206]:
Democrat    593746
Republican  407985
Name: party, dtype: int64
```

有几个数据准备要点。首先，这些数据包括捐款和退款（负的捐款金额）：

```
In [207]: (fec.contb_receipt_amt > 0).value_counts()
Out[207]:
True     991475
False     10256
Name: contb_receipt_amt, dtype: int64
```

为了简化分析，我将数据集限制为正向捐款：

```
In [208]: fec = fec[fec.contb_receipt_amt > 0]
```

由于巴拉克·奥巴马和米特·罗姆尼是主要的两位候选人，我还将准备一个仅包含对他们竞选活动捐款的子集：

```
In [209]: fec_mrbo = fec[fec.cand_nm.isin(['Obama, Barack', 'Romney, Mitt'])]
```

### 按职业和雇主划分的捐款统计

按职业划分的捐款是另一个经常研究的统计数据。例如，律师倾向于向民主党捐款更多，而企业高管则倾向于向共和党捐款更多。你没有理由相信我；你可以自己在数据中查看。首先，可以使用`value_counts`计算按职业划分的捐款总数：

```
In [210]: fec.contbr_occupation.value_counts()[:10]
Out[210]:
RETIRED 233990
INFORMATION REQUESTED 35107
ATTORNEY 34286
HOMEMAKER 29931
PHYSICIAN 23432
INFORMATION REQUESTED PER BEST EFFORTS 21138
ENGINEER 14334
TEACHER 13990
CONSULTANT 13273
PROFESSOR 12555
Name: contbr_occupation, dtype: int64
```

通过查看职业，你会注意到许多职业指的是相同的基本工作类型，或者同一事物有多种变体。以下代码片段展示了一种通过将一种职业映射到另一种职业来清理其中一些职业的技术；注意使用`dict.get`的“技巧”，它允许没有映射的职业“直接通过”：

```
occ_mapping = {
    'INFORMATION REQUESTED PER BEST EFFORTS' : 'NOT PROVIDED',
    'INFORMATION REQUESTED' : 'NOT PROVIDED',
    'INFORMATION REQUESTED (BEST EFFORTS)' : 'NOT PROVIDED',
    'C.E.O.': 'CEO'
}

# 如果没有提供映射，则返回x
f = lambda x: occ_mapping.get(x, x)
fec.contbr_occupation = fec.contbr_occupation.map(f)
```

我也会对雇主做同样的事情：

```
emp_mapping = {
    'INFORMATION REQUESTED PER BEST EFFORTS' : 'NOT PROVIDED',
    'INFORMATION REQUESTED' : 'NOT PROVIDED',
    'SELF' : 'SELF-EMPLOYED',
    'SELF EMPLOYED' : 'SELF-EMPLOYED',
}

# 如果没有提供映射，则返回x
f = lambda x: emp_mapping.get(x, x)
fec.contbr_employer = fec.contbr_employer.map(f)
```

现在，你可以使用`pivot_table`按政党和职业汇总数据，然后筛选出总捐款额超过200万美元的子集：

```
In [213]: by_occupation = fec.pivot_table('contb_receipt_amt',
         index='contbr_occupation',
         columns='party', aggfunc='sum')
```

```
In [214]: over_2mm = by_occupation[by_occupation.sum(1) > 2000000]
```

```
In [215]: over_2mm
Out[215]:
```

| party | Democrat | Republican |
| :--- | :--- | :--- |
| contbr_occupation | | |
| ATTORNEY | 11141982.97 | 7477194.43 |
| CEO | 2074974.79 | 4211040.52 |
| CONSULTANT | 2459912.71 | 2544725.45 |
| ENGINEER | 951525.55 | 1818373.70 |
| EXECUTIVE | 1355161.05 | 4138850.09 |
| HOMEMAKER | 4248875.80 | 13634275.78 |
| INVESTOR | 884133.00 | 2431768.92 |
| LAWYER | 3160478.87 | 391224.32 |
| MANAGER | 762883.22 | 1444532.37 |
| NOT PROVIDED | 4866973.96 | 20565473.01 |
| OWNER | 1001567.36 | 2408286.92 |
| PHYSICIAN | 3735124.94 | 3594320.24 |
| PRESIDENT | 1878509.95 | 4720923.76 |
| PROFESSOR | 2165071.08 | 296702.73 |
| REAL ESTATE | 528902.09 | 1625902.25 |
| RETIRED | 25305116.38 | 23561244.49 |
| SELF-EMPLOYED | 672393.40 | 1640252.54 |

以图形方式查看这些数据（作为条形图）可能更容易（`'barh'`表示水平条形图；参见**图14-12**）：

```
In [217]: over_2mm.plot(kind='barh')
```

![](img/e0aed924a7c8ad029619b83820f6e774_636_0.png)

图 14-12. 按政党划分的顶级职业捐赠总额

你可能对捐赠给奥巴马和罗姆尼的顶级捐赠者职业或顶级公司感兴趣。为此，你可以按候选人姓名分组，并使用本章前面介绍的 `top` 方法的变体：

```python
def get_top_amounts(group, key, n=5):
    totals = group.groupby(key)['contb_receipt_amt'].sum()
    return totals.nlargest(n)
```

然后按职业和雇主进行聚合：

```python
In [219]: grouped = fec_mrbo.groupby('cand_nm')

In [220]: grouped.apply(get_top_amounts, 'contbr_occupation', n=7)
Out[220]:
cand_nm        contbr_occupation
Obama, Barack  RETIRED                              25305116.38
               ATTORNEY                             11141982.97
               INFORMATION REQUESTED                 4866973.96
               HOMEMAKER                             4248875.80
               PHYSICIAN                             3735124.94
               LAWYER                                3160478.87
               CONSULTANT                            2459912.71
Romney, Mitt   RETIRED                              11508473.59
               INFORMATION REQUESTED PER BEST EFFORTS 11396894.84
               HOMEMAKER                             8147446.22
               ATTORNEY                              5364718.82
               PRESIDENT                             2491244.89
               EXECUTIVE                             2300947.03
               C.E.O.                                1968386.11
Name: contb_receipt_amt, dtype: float64

In [221]: grouped.apply(get_top_amounts, 'contbr_employer', n=10)
Out[221]:
cand_nm        contbr_employer
Obama, Barack  RETIRED                              22694358.85
               SELF-EMPLOYED                        17080985.96
               NOT EMPLOYED                          8586308.70
               INFORMATION REQUESTED                 5053480.37
               HOMEMAKER                             2605408.54
               SELF                                  1076531.20
               SELF EMPLOYED                         469290.00
               STUDENT                               318831.45
               VOLUNTEER                             257104.00
               MICROSOFT                             215585.36
Romney, Mitt   INFORMATION REQUESTED PER BEST EFFORTS 12059527.24
               RETIRED                              11506225.71
               HOMEMAKER                             8147196.22
               SELF-EMPLOYED                         7409860.98
               STUDENT                               496490.94
               CREDIT SUISSE                         281150.00
               MORGAN STANLEY                        267266.00
               GOLDMAN SACH & CO.                    238250.00
               BARCLAYS CAPITAL                      162750.00
               H.I.G. CAPITAL                        139500.00
Name: contb_receipt_amt, dtype: float64
```

### 捐赠金额分箱

分析此数据的一种有用方法是使用 `cut` 函数，根据捐款规模将捐款者金额离散化为若干个箱：

```python
In [222]: bins = np.array([0, 1, 10, 100, 1000, 10000,
      ...:                    100000, 1000000, 10000000])

In [223]: labels = pd.cut(fec_mrbo.contb_receipt_amt, bins)

In [224]: labels
Out[224]: 
411        (10, 100]
412      (100, 1000]
413      (100, 1000]
414        (10, 100]
415        (10, 100]
         ...        
701381     (10, 100]
701382   (100, 1000]
701383      (1, 10]
701384     (10, 100]
701385   (100, 1000]
Name: contb_receipt_amt, Length: 694282, dtype: category
Categories (8, interval[int64, right]): [(0, 1] < (1, 10] < (10, 100] < (100, 1000] < (1000, 10000] < (10000, 100000] < (100000, 1000000] < (1000000, 10000000]]
```

然后，我们可以按姓名和箱标签对奥巴马和罗姆尼的数据进行分组，以获得按捐款规模划分的直方图：

```python
In [225]: grouped = fec_mrbo.groupby(['cand_nm', labels])

In [226]: grouped.size().unstack(0)
Out[226]: 
cand_nm        Obama, Barack  Romney, Mitt
contb_receipt_amt                         
(0, 1]                    493            77
(1, 10]                 40070          3681
(10, 100]              372280         31853
(100, 1000]           153991         43357
(1000, 10000]          22284         26186
(10000, 100000]            2             1
(100000, 1000000]          3             0
(1000000, 10000000]        4             0
```

这些数据显示，奥巴马收到的小额捐款数量明显多于罗姆尼。你还可以对捐款金额求和，并在每个箱内进行归一化，以可视化每位候选人各捐款规模占总捐款的百分比（图 14-13 显示了生成的图表）：

```python
In [228]: bucket_sums = grouped.contb_receipt_amt.sum().unstack(0)

In [229]: normed_sums = bucket_sums.div(bucket_sums.sum(axis=1), axis=0)

In [230]: normed_sums
Out[230]:
cand_nm           Obama, Barack  Romney, Mitt
contb_receipt_amt
(0, 1]                  0.805182     0.194818
(1, 10]                 0.918767     0.081233
(10, 100]               0.910769     0.089231
(100, 1000]             0.710176     0.289824
(1000, 10000]           0.447326     0.552674
(10000, 100000]         0.823120     0.176880
(100000, 1000000]       1.000000     0.000000
(1000000, 10000000]     1.000000     0.000000

In [231]: normed_sums[:-2].plot(kind='barh')
```

![](img/e0aed924a7c8ad029619b83820f6e774_640_0.png)

图 14-13. 候选人收到的各捐款规模占总捐款的百分比

我排除了最大的两个箱，因为这些不是个人捐款。这种分析可以通过多种方式进行细化和改进。例如，你可以按捐赠者姓名和邮政编码对捐款进行聚合，以调整那些捐赠了许多小额捐款与一次或多次大额捐款的捐赠者。我鼓励你自行下载并探索该数据集。

### 按州划分的捐款统计

我们可以首先按候选人和州对数据进行聚合：

```python
In [232]: grouped = fec_mrbo.groupby(['cand_nm', 'contbr_st'])

In [233]: totals = grouped.contb_receipt_amt.sum().unstack(0).fillna(0)

In [234]: totals = totals[totals.sum(1) > 100000]

In [235]: totals[:10]
Out[235]:
cand_nm    Obama, Barack  Romney, Mitt
contbr_st
AK              281840.15     86204.24
AL              543123.48    527303.51
AR              359247.28    105556.00
AZ             1506476.98   1888436.23
CA            23824984.24  11237636.60
CO             2132429.49   1506714.12
CT             2068291.26   3499475.45
DC             4373538.80   1025137.50
DE              336669.14     82712.00
FL             7318178.58   8338458.81
```

如果你将每一行除以总捐款额，就可以得到每位候选人按州划分的捐款相对百分比：

```python
In [236]: percent = totals.div(totals.sum(1), axis=0)

In [237]: percent[:10]
Out[237]:
cand_nm    Obama, Barack  Romney, Mitt
contbr_st
AK              0.765778     0.234222
AL              0.507390     0.492610
AR              0.772902     0.227098
AZ              0.443745     0.556255
CA              0.679498     0.320502
CO              0.585970     0.414030
CT              0.371476     0.628524
DC              0.810113     0.189887
DE              0.802776     0.197224
FL              0.467417     0.532583
```

## 14.6 结论

我们已经到达本书主要章节的结尾。我在附录中包含了一些你可能觉得有用的额外内容。

自本书第一版出版以来的五年里，Python 已经成为一种流行且广泛使用的数据分析语言。你在这里培养的编程技能将在未来很长一段时间内保持相关性。我希望我们探索过的编程工具和库能在你的工作中为你提供良好的服务。

1 这里做了一个简化的假设，即加里·约翰逊是共和党人，尽管他后来成为了自由党候选人。

# 附录 A. 高级 NumPy

> **致早期版本读者的说明**

通过早期版本电子书，您可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，因此您可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍中的附录 A。请注意，GitHub 仓库将在稍后激活。

如果您对我们如何改进本书中的内容和/或示例有意见，或者您注意到本章中缺少材料，请通过 arufino@oreilly.com 联系编辑。

在本附录中，我将更深入地介绍用于数组计算的 NumPy 库。这将包括更多关于 `ndarray` 类型的内部细节，以及更高级的数组操作和算法。

本附录包含杂项主题，不一定需要线性阅读。

## A.1 ndarray 对象内部机制

NumPy 的 `ndarray` 提供了一种将一块同类型数据（连续或步进）解释为多维数组对象的方式。数据类型，或 *dtype*，决定了数据被解释为浮点数、整数、布尔值或我们一直在研究的任何其他类型。

使 `ndarray` 灵活的部分原因是每个数组对象都是对一块数据的 *步进* 视图。你可能会想，例如，数组视图 `arr[::2, ::-1]` 如何不复制任何数据。原因是 `ndarray` 不仅仅是一块内存和一个 dtype；它还具有“步进”信息，使数组能够以不同的步长在内存中移动。更准确地说，`ndarray` 内部由以下部分组成：

-   一个 *指向数据的指针*——即 RAM 或内存映射文件中的一块数据
-   *数据类型* 或 dtype，描述数组中固定大小的值单元
-   一个表示数组 *形状* 的元组
-   一个 *步长* 元组，整数表示沿某个维度前进一个元素需要“步进”的字节数

有关 `ndarray` 内部结构的简单示意图，请参见图 A-1。

例如，一个 10 × 5 的数组形状为 (10, 5)：

```
In [12]: np.ones((10, 5)).shape
Out[12]: (10, 5)
```

一个典型的（C 顺序）3 × 4 × 5 的 `float64`（8 字节）值数组的步长为 (160, 40, 8)（了解步长很有用，因为通常来说，特定轴上的步长越大，沿该轴执行计算的成本就越高）：

```
In [13]: np.ones((3, 4, 5), dtype=np.float64).strides
Out[13]: (160, 40, 8)
```

虽然典型的 NumPy 用户很少会对数组步长感兴趣，但它们对于构建“零拷贝”数组视图是必需的。步长甚至可以是负数，这使得数组可以在内存中“向后”移动（例如，在像 `obj[::-1]` 或 `obj[:, ::-1]` 这样的切片中就会出现这种情况）。

![](img/e0aed924a7c8ad029619b83820f6e774_645_0.png)

图 A-1. NumPy ndarray 对象

### NumPy dtype 层次结构

您可能偶尔会遇到需要检查数组包含整数、浮点数、字符串还是 Python 对象的代码。因为有多种类型的浮点数（`float16` 到 `float128`），检查 dtype 是否在类型列表中会非常冗长。幸运的是，dtype 有超类，如 `np.integer` 和 `np.floating`，可以与 `np.issubdtype` 函数结合使用：

```
In [14]: ints = np.ones(10, dtype=np.uint16)

In [15]: floats = np.ones(10, dtype=np.float32)

In [16]: np.issubdtype(ints.dtype, np.integer)
Out[16]: True

In [17]: np.issubdtype(floats.dtype, np.floating)
Out[17]: True
```

您可以通过调用类型的 `mro` 方法查看特定 dtype 的所有父类：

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

大多数 NumPy 用户永远不需要知道这一点，但它偶尔很有用。有关 dtype 层次结构和父-子类关系的图表，请参见图 A-2。¹

![](img/e0aed924a7c8ad029619b83820f6e774_647_0.png)

图 A-2. NumPy dtype 类层次结构

## A.2 高级数组操作

除了花式索引、切片和布尔子集之外，还有许多处理数组的方法。虽然数据分析应用的大部分繁重工作由 pandas 中的高级函数处理，但您可能在某个时候需要编写一个在现有库中找不到的数据算法。

### 重塑数组

在许多情况下，您可以在不复制任何数据的情况下将数组从一种形状转换为另一种形状。为此，请将表示新形状的元组传递给 `reshape` 数组实例方法。例如，假设我们有一个一维值数组，希望将其重新排列成矩阵（如图 A-3 所示）：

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

![](img/e0aed924a7c8ad029619b83820f6e774_649_0.png)

图 A-3. 按 C（行优先）或 Fortran（列优先）顺序重塑

多维数组也可以重塑：

```
In [23]: arr.reshape((4, 2)).reshape((2, 4))
Out[23]:
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

传递的形状维度之一可以是 -1，在这种情况下，该维度的值将从数据中推断：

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

`reshape` 从一维到更高维度的相反操作通常称为 *展平* 或 *拉平*：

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
Out[31]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12,
       13, 14])
```

如果结果中的值在原始数组中是连续的，`ravel` 不会产生底层值的副本。`flatten` 方法的行为类似于 `ravel`，只是它总是返回数据的副本：

```
In [32]: arr.flatten()
Out[32]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12,
       13, 14])
```

数据可以按不同的顺序重塑或拉平。对于 NumPy 新手来说，这是一个稍微微妙的话题，因此是下一个子主题。

### C 顺序与 Fortran 顺序

NumPy 能够适应内存中数据的许多不同布局。默认情况下，NumPy 数组是按 *行优先* 顺序创建的。从空间上讲，这意味着如果您有一个二维数据数组，数组中每一行的项目都存储在相邻的内存位置。行优先顺序的替代方案是 *列优先* 顺序，这意味着数据每一列中的值都存储在相邻的内存位置。

由于历史原因，行优先和列优先顺序也分别称为 C 顺序和 Fortran 顺序。在 FORTRAN 77 语言中，矩阵都是列优先的。

像 `reshape` 和 `ravel` 这样的函数接受一个 `order` 参数，指示使用数组中数据的顺序。在大多数情况下，这通常设置为 'C' 或 'F'（也有较少使用的选项 'A' 和 'K'；请参阅 NumPy 文档，并参考图 A-3 了解这些选项的说明）：

```
In [33]: arr = np.arange(12).reshape((3, 4))

In [34]: arr
Out[34]: 
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
```

In [35]: arr.ravel()
Out[35]: array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

In [36]: arr.ravel('F')
Out[36]: array([ 0,  4,  8,  1,  5,  9,  2,  6, 10,  3,  7, 11])

对超过两个维度的数组进行重塑可能会有点令人费解（参见图 A-3）。C 顺序和 Fortran 顺序的关键区别在于遍历维度的方式：

*C/行优先顺序*

*首先*遍历较高维度（例如，在沿轴 0 前进之前先遍历轴 1）。

*Fortran/列优先顺序*

*最后*遍历较高维度（例如，在沿轴 1 前进之前先遍历轴 0）。

### 连接和拆分数组

`numpy.concatenate` 接受一个数组序列（元组、列表等），并沿输入轴按顺序将它们连接在一起：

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
```

```
In [42]: np.hstack((arr1, arr2))
Out[42]:
array([[ 1,  2,  3,  7,  8,  9],
       [ 4,  5,  6, 10, 11, 12]])
```

另一方面，`split` 沿一个轴将数组切分成多个数组：

```
In [43]: arr = np.random.randn(5, 2)

In [44]: arr
Out[44]:
array([[-0.2047,  0.4789],
       [-0.5194, -0.5557],
       [ 1.9658,  1.3934],
       [ 0.0929,  0.2817],
       [ 0.769 ,  1.2464]])
```

```
In [45]: first, second, third = np.split(arr, [1, 3])
```

```
In [46]: first
Out[46]: array([[-0.2047,  0.4789]])
```

```
In [47]: second
Out[47]:
array([[-0.5194, -0.5557],
       [ 1.9658,  1.3934]])
```

```
In [48]: third
Out[48]:
array([[0.0929, 0.2817],
       [0.769 , 1.2464]])
```

传递给 `np.split` 的值 `[1, 3]` 表示将数组拆分成几块的索引位置。

有关所有相关连接和拆分函数的列表，请参见表 A-1，其中一些函数仅作为非常通用的 `concatenate` 的便捷方式提供。

#### 表 A-1. 数组连接函数

| 函数 | 描述 |
| :--- | :--- |
| `concatenate` | 最通用的函数，沿一个轴连接数组集合 |
| `vstack`, `row_stack` | 按行堆叠数组（沿轴 0） |
| `hstack` | 按列堆叠数组（沿轴 1） |
| `column_stack` | 类似于 `hstack`，但首先将一维数组转换为二维列向量 |
| `dstack` | 按“深度”堆叠数组（沿轴 2） |
| `split` | 沿特定轴在传递的位置拆分数组 |
| `hsplit`/`vsplit` | 分别用于在轴 0 和轴 1 上拆分的便捷函数 |

### 堆叠辅助工具：r_ 和 c_

在 NumPy 命名空间中有两个特殊对象 `r_` 和 `c_`，它们使堆叠数组更加简洁：

```
In [49]: arr = np.arange(6)

In [50]: arr1 = arr.reshape((3, 2))

In [51]: arr2 = np.random.randn(3, 2)

In [52]: np.r_[arr1, arr2]
Out[52]:
array([[ 0.    ,  1.    ],
       [ 2.    ,  3.    ],
       [ 4.    ,  5.    ],
       [ 1.0072, -1.2962],
       [ 0.275 ,  0.2289],
       [ 1.3529,  0.8864]])

In [53]: np.c_[np.r_[arr1, arr2], arr]
Out[53]:
array([[ 0.    ,  1.    ,  0.    ],
       [ 2.    ,  3.    ,  1.    ],
       [ 4.    ,  5.    ,  2.    ],
       [ 1.0072, -1.2962,  3.    ],
       [ 0.275 ,  0.2289,  4.    ],
       [ 1.3529,  0.8864,  5.    ]])
```

这些工具还可以将切片转换为数组：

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

#### 重复元素：tile 和 repeat

`repeat` 和 `tile` 是两个用于重复或复制数组以生成更大数组的有用工具。`repeat` 将数组中的每个元素复制若干次，生成一个更大的数组：

```
In [55]: arr = np.arange(3)

In [56]: arr
Out[56]: array([0, 1, 2])

In [57]: arr.repeat(3)
Out[57]: array([0, 0, 0, 1, 1, 1, 2, 2, 2])
```

> **注意**

与 MATLAB 等其他数组编程框架相比，在 NumPy 中复制或重复数组的需求可能不那么常见。原因之一是*广播*通常能更好地满足这一需求，这是下一节的主题。

默认情况下，如果你传递一个整数，每个元素将被重复该次数。如果你传递一个整数数组，每个元素可以被重复不同的次数：

```
In [58]: arr.repeat([2, 3, 4])
Out[58]: array([0, 0, 1, 1, 1, 2, 2, 2, 2])
```

多维数组可以沿特定轴重复其元素。

```
In [59]: arr = np.random.randn(2, 2)

In [60]: arr
Out[60]:
array([[-2.0016, -0.3718],
       [ 1.669  , -0.4386]])

In [61]: arr.repeat(2, axis=0)
Out[61]:
array([[-2.0016, -0.3718],
       [-2.0016, -0.3718],
       [ 1.669  , -0.4386],
       [ 1.669  , -0.4386]])
```

请注意，如果未传递轴参数，数组将首先被展平，这可能不是你想要的。类似地，当重复多维数组时，你可以传递一个整数数组，以使给定切片重复不同的次数：

```
In [62]: arr.repeat([2, 3], axis=0)
Out[62]:
array([[-2.0016, -0.3718],
       [-2.0016, -0.3718],
       [ 1.669  , -0.4386],
       [ 1.669  , -0.4386],
       [ 1.669  , -0.4386]])

In [63]: arr.repeat([2, 3], axis=1)
Out[63]:
array([[-2.0016, -2.0016, -0.3718, -0.3718, -0.3718],
       [ 1.669  ,  1.669  , -0.4386, -0.4386, -0.4386]])
```

另一方面，`tile` 是沿一个轴堆叠数组副本的快捷方式。从视觉上看，你可以认为它类似于“铺瓷砖”：

```
In [64]: arr
Out[64]:
array([[-2.0016, -0.3718],
       [ 1.669  , -0.4386]])

In [65]: np.tile(arr, 2)
Out[65]:
array([[-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386]])
```

第二个参数是瓷砖的数量；对于标量，平铺是逐行进行的，而不是逐列进行的。`tile` 的第二个参数可以是一个元组，指示“平铺”的布局：

```
In [66]: arr
Out[66]:
array([[-2.0016, -0.3718],
       [ 1.669 , -0.4386]])

In [67]: np.tile(arr, (2, 1))
Out[67]:
array([[-2.0016, -0.3718],
       [ 1.669 , -0.4386],
       [-2.0016, -0.3718],
       [ 1.669 , -0.4386]])

In [68]: np.tile(arr, (3, 2))
Out[68]:
array([[-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386],
       [-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386],
       [-2.0016, -0.3718, -2.0016, -0.3718],
       [ 1.669 , -0.4386,  1.669 , -0.4386]])
```

### 花式索引等效方法：take 和 put

正如你可能从第 4 章回忆起的那样，获取和设置数组子集的一种方法是使用整数数组进行*花式*索引：

```
In [69]: arr = np.arange(10) * 100

In [70]: inds = [7, 1, 2, 6]

In [71]: arr[inds]
Out[71]: array([700, 100, 200, 600])
```

有替代的 ndarray 方法在仅对单个轴进行选择的特殊情况下很有用：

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

In [78]: arr = np.random.randn(2, 4)

In [79]: arr
Out[79]:
array([[-0.5397,  0.477 ,  3.2489, -1.0212],
       [-0.5771,  0.1241,  0.3026,  0.5238]])

In [80]: arr.take(inds, axis=1)
Out[80]:
array([[ 3.2489, -0.5397,  3.2489,  0.477 ],
       [ 0.3026, -0.5771,  0.3026,  0.1241]])
```

`put` 不接受 `axis` 参数，而是索引到数组的展平（一维、C 顺序）版本中。因此，当你需要使用索引数组在其他轴上设置元素时，最好使用基于 `[]` 的索引。

## A.3 广播

*广播*规定了不同形状的数组之间如何进行操作。它可能是一个强大的特性，但也可能引起混淆，即使是经验丰富的用户也不例外。广播最简单的例子发生在将标量值与数组结合时：

```
In [81]: arr = np.arange(5)
```

这里我们说标量值4在乘法运算中被*广播*到了其他所有元素。

例如，我们可以通过减去列均值来对数组的每一列进行去均值处理。在这种情况下，只需减去一个包含各列均值的数组即可：

```python
In [84]: arr = np.random.randn(4, 3)

In [85]: arr.mean(0)
Out[85]: array([-0.3928, -0.3824, -0.8768])

In [86]: demeaned = arr - arr.mean(0)

In [87]: demeaned
Out[87]:
array([[ 0.3937,  1.7263,  0.1633],
       [-0.4384, -1.9878, -0.9839],
       [-0.468 ,  0.9426, -0.3891],
       [ 0.5126, -0.6811,  1.2097]])

In [88]: demeaned.mean(0)
Out[88]: array([-0.,  0., -0.])
```

此操作的示意图见**图A-4**。对行进行去均值作为广播操作需要更加小心。幸运的是，只要遵循规则，就可以将潜在的低维值广播到数组的任何维度（例如，从二维数组的每一行中减去行均值）。

这引出了：

### 广播规则

如果对于每个*尾随维度*（即从末尾开始），轴长度匹配或者其中一个长度为1，则两个数组是兼容广播的。然后，广播将在缺失或长度为1的维度上执行。

![](img/e0aed924a7c8ad029619b83820f6e774_660_0.png)

即使作为经验丰富的NumPy用户，我也经常发现自己在思考广播规则时不得不停下来画图。考虑最后一个例子，假设我们希望改为从每一行中减去均值。由于`arr.mean(0)`的长度为3，它可以在轴0上进行广播，因为`arr`的尾随维度是3，因此匹配。根据规则，要在轴1上进行减法（即从每一行中减去行均值），较小的数组必须具有形状`(4, 1)`：

```python
In [89]: arr
Out[89]:
array([[ 0.0009,  1.3438, -0.7135],
       [-0.8312, -2.3702, -1.8608],
       [-0.8608,  0.5601, -1.2659],
       [ 0.1198, -1.0635,  0.3329]])

In [90]: row_means = arr.mean(1)

In [91]: row_means.shape
Out[91]: (4,)

In [92]: row_means.reshape((4, 1))
Out[92]:
array([[ 0.2104],
       [-1.6874],
       [-0.5222],
       [-0.2036]])

In [93]: demeaned = arr - row_means.reshape((4, 1))

In [94]: demeaned.mean(1)
Out[94]: array([ 0., -0.,  0.,  0.])
```

此操作的示意图见图A-5。

![](img/e0aed924a7c8ad029619b83820f6e774_662_0.png)

图A-5. 在2D数组的轴1上进行广播

另一个示意图见图A-6，这次是将一个二维数组加到一个三维数组上，跨越轴0。

![](img/e0aed924a7c8ad029619b83820f6e774_663_0.png)

### 在其他轴上广播

使用高维数组进行广播可能看起来更加费解，但这实际上只是遵循规则的问题。如果不遵循，你会得到这样的错误：

```python
In [95]: arr - arr.mean(1)
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-95-8b8ada26fac0> in <module>
----> 1 arr - arr.mean(1)

ValueError: operands could not be broadcast together with shapes (4,3) (4,)
```

想要在轴0以外的其他轴上使用低维数组执行算术操作是很常见的。根据广播规则，“广播维度”在较小的数组中必须为1。在本文所示的行去均值示例中，这意味着将行均值重塑为形状(4, 1)而不是(4,)：

```python
In [96]: arr - arr.mean(1).reshape((4, 1))
Out[96]:
array([[-0.2095,  1.1334, -0.9239],
       [ 0.8562, -0.6828, -0.1734],
       [-0.3386,  1.0823, -0.7438],
       [ 0.3234, -0.8599,  0.5365]])
```

在三维情况下，在三个维度中的任何一个上进行广播都只是将数据重塑为形状兼容的问题。图A-7很好地可视化了在三维数组的每个轴上进行广播所需的形状。

因此，一个常见的问题是需要专门为了广播目的而添加一个长度为1的新轴。使用`reshape`是一个选项，但插入轴需要构建一个指示新形状的元组。这通常是一项繁琐的工作。因此，NumPy数组提供了一种通过索引插入新轴的特殊语法。我们使用特殊的`np.newaxis`属性和“完整”切片来插入新轴：

```python
In [97]: arr = np.zeros((4, 4))

In [98]: arr_3d = arr[:, np.newaxis, :]

In [99]: arr_3d.shape
Out[99]: (4, 1, 4)

In [100]: arr_1d = np.random.normal(size=3)

In [101]: arr_1d[:, np.newaxis]
Out[101]:
array([[-2.3594],
       [-0.1995],
       [-1.542 ]])

In [102]: arr_1d[np.newaxis, :]
Out[102]: array([[-2.3594, -0.1995, -1.542 ]])
```

完整数组形状：(8, 5, 3) 轴2：(8, 5, 1)

![](img/e0aed924a7c8ad029619b83820f6e774_665_0.png)

轴0：(5, 3) (1, 5, 3) 轴1：(8, 1, 3)

图A-7. 用于在3D数组上广播的兼容2D数组形状

因此，如果我们有一个三维数组并想要对轴2进行去均值处理，我们需要编写：

```python
In [103]: arr = np.random.randn(3, 4, 5)

In [104]: depth_means = arr.mean(2)

In [105]: depth_means
Out[105]:
array([[-0.4735,  0.3971, -0.0228,  0.2001],
       [-0.3521, -0.281 , -0.071 , -0.1586],
       [ 0.6245,  0.6047,  0.4396, -0.2846]])

In [106]: depth_means.shape
Out[106]: (3, 4)

In [107]: demeaned = arr - depth_means[:, :, np.newaxis]

In [108]: demeaned.mean(2)
Out[108]:
array([[ 0.,  0., -0., -0.],
       [ 0.,  0., -0.,  0.],
       [ 0.,  0., -0., -0.]])
```

你可能想知道是否有办法在不牺牲性能的情况下对任意轴进行去均值处理。确实有，但这需要一些索引技巧：

```python
def demean_axis(arr, axis=0):
    means = arr.mean(axis)

    # 这将类似[:, :, np.newaxis]的东西推广到N维
    indexer = [slice(None)] * arr.ndim
    indexer[axis] = np.newaxis
    return arr - means[indexer]
```

### 通过广播设置数组值

控制算术操作的相同广播规则也适用于通过数组索引设置值。在简单情况下，我们可以这样做：

```python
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

```python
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

## A.4 高级ufunc用法

虽然许多NumPy用户只会使用通用函数提供的快速逐元素操作，但还有一些额外的功能偶尔可以帮助你编写更简洁的代码，而无需显式循环。

### ufunc实例方法

NumPy的每个二元ufunc都有特殊方法来执行某些类型的特殊向量化操作。这些在表A-2中进行了总结，但我将给出几个具体的例子来说明它们是如何工作的。

`reduce`接受一个单个数组，并通过执行一系列二元操作来聚合其值，可选地沿某个轴进行。例如，对数组元素求和的另一种方法是使用`np.add.reduce`：

```python
In [117]: arr = np.arange(10)

In [118]: np.add.reduce(arr)
Out[118]: 45

In [119]: arr.sum()
Out[119]: 45
```

起始值（例如，`add`的0）取决于ufunc。如果传递了轴，则沿该轴执行归约。这使你能够以简洁的方式回答某些类型的问题。作为一个不那么平凡的例子，我们可以使用`np.logical_and`来检查数组每一行中的值是否已排序：

```python
In [120]: np.random.seed(12346)  # 为了可重复性

In [121]: arr = np.random.randn(5, 5)

In [122]: arr[::2].sort(1) # 对几行进行排序

In [123]: arr[:, :-1] < arr[:, 1:]
Out[123]:
array([[ True,  True,  True,  True],
       [False,  True, False, False],
       [ True,  True,  True,  True],
       [ True, False,  True,  True],
       [ True,  True,  True,  True]])

In [124]: np.logical_and.reduce(arr[:, :-1] < arr[:, 1:], axis=1)
Out[124]: array([ True, False,  True, False,  True])
```

注意`logical_and.reduce`等同于`all`方法。
ufunc方法`accumulate`与`reduce`的关系类似于`cumsum`与`sum`的关系。它生成一个相同大小的数组，其中包含中间的“累积”值：

```python
In [125]: arr = np.arange(15).reshape((3, 5))
```

### 在Python中编写新的ufunc

创建自定义NumPy ufunc有多种方法。最通用的方式是使用NumPy C API，但这超出了本书的范围。本节我们将探讨纯Python实现的ufunc。

`numpy.frompyfunc`接受一个Python函数以及输入输出数量的规范。例如，一个简单的逐元素相加函数可以这样指定：

```
In [138]: def add_elements(x, y):
    .....:     return x + y

In [139]: add_them = np.frompyfunc(add_elements, 2, 1)

In [140]: add_them(np.arange(8), np.arange(8))
Out[140]: array([0, 2, 4, 6, 8, 10, 12, 14], dtype=object)
```

使用`frompyfunc`创建的函数总是返回Python对象数组，这可能不太方便。幸运的是，还有一个替代方案（功能稍弱），`numpy.vectorize`允许你指定输出类型：

```
In [141]: add_them = np.vectorize(add_elements, otypes=[np.float64])

In [142]: add_them(np.arange(8), np.arange(8))
Out[142]: array([ 0.,  2.,  4.,  6.,  8., 10., 12., 14.])
```

这些函数提供了一种创建类似ufunc函数的方式，但它们速度很慢，因为需要调用Python函数来计算每个元素，这比NumPy基于C的ufunc循环慢得多：

```
In [143]: arr = np.random.randn(10000)

In [144]: %timeit add_them(arr, arr)
1.17 ms +- 1.53 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)

In [145]: %timeit np.add(arr, arr)
2.67 us +- 3.07 ns per loop (mean +- std. dev. of 7 runs, 100000 loops each)
```

本章后续将展示如何使用Numba库在Python中创建快速ufunc。

## A.5 结构化数组与记录数组

你可能已经注意到，到目前为止ndarray是一个*同质*数据容器；也就是说，它表示一块内存，其中每个元素占用相同数量的字节，由dtype决定。表面上看，这似乎不允许表示异构或表格数据。*结构化*数组是一种ndarray，其中每个元素可以看作表示C语言中的一个*结构体*（因此得名"结构化"）或SQL表中具有多个命名字段的一行：

```
In [146]: dtype = [('x', np.float64), ('y', np.int32)]

In [147]: sarr = np.array([(1.5, 6), (np.pi, -2)], dtype=dtype)

In [148]: sarr
Out[148]: array([(1.5, 6), (3.1416, -2)], dtype=[('x', '<f8'), ('y', '<i4')])
```

有几种方法可以指定结构化dtype（参见NumPy在线文档）。一种典型方式是使用元组列表，每个元组包含（`字段名`，`字段数据类型`）。现在，数组的元素是类似元组的对象，其元素可以像字典一样访问：

```
In [149]: sarr[0]
Out[149]: (1.5, 6)

In [150]: sarr[0]['y']
Out[150]: 6
```

字段名存储在`dtype.names`属性中。当你访问结构化数组上的字段时，会返回数据的步进视图，因此不会复制任何数据：

```
In [151]: sarr['x']
Out[151]: array([1.5, 3.1416])
```

### 嵌套dtype与多维字段

指定结构化dtype时，你还可以传递一个形状（作为整数或元组）：

```
In [152]: dtype = [('x', np.int64, 3), ('y', np.int32)]

In [153]: arr = np.zeros(4, dtype=dtype)

In [154]: arr
Out[154]:
array([([0, 0, 0], 0), ([0, 0, 0], 0), ([0, 0, 0], 0), ([0, 0, 0],
       0)],
      dtype=[('x', '<i8', (3,)), ('y', '<i4')])
```

在这种情况下，x字段现在对每条记录引用一个长度为3的数组：

```
In [155]: arr[0]['x']
Out[155]: array([0, 0, 0])
```

方便的是，访问arr['x']现在返回一个二维数组，而不是像之前示例中的一维数组：

```
In [156]: arr['x']
Out[156]:
array([[0, 0, 0],
       [0, 0, 0],
       [0, 0, 0],
       [0, 0, 0]])
```

这使你能够将更复杂的嵌套结构表示为数组中的单个内存块。你还可以嵌套dtype以创建更复杂的结构。以下是一个示例：

```
In [157]: dtype = [('x', [('a', 'f8'), ('b', 'f4')]), ('y',
np.int32)]

In [158]: data = np.array([((1, 2), 5), ((3, 4), 6)], dtype=dtype)

In [159]: data['x']
Out[159]: array([(1., 2.), (3., 4.)], dtype=[('a', '<f8'), ('b',
'<f4')])

In [160]: data['y']
Out[160]: array([5, 6], dtype=int32)

In [161]: data['x']['a']
Out[161]: array([1., 3.])
```

pandas DataFrame不以相同方式支持此功能，尽管它与层次化索引类似。

### 为什么使用结构化数组？

与pandas DataFrame相比，NumPy结构化数组是更底层的工具。它们提供了一种将内存块解释为具有嵌套列的表格结构的方法。由于数组中的每个元素在内存中表示为固定数量的字节，结构化数组提供了一种高效的方式来读写磁盘（包括内存映射）、通过网络传输数据以及其他类似用途。结构化数组中每个值的内存布局基于C编程语言中struct数据类型的二进制表示。

作为结构化数组的另一个常见用途，将数据文件写入固定长度记录字节流是C和C++代码中序列化数据的常见方式，这有时在工业遗留系统中发现。只要文件格式已知（每条记录的大小以及每个元素的顺序、字节大小和数据类型），就可以使用`np.fromfile`将数据读入内存。像这样的专业用途超出了本书的范围，但值得知道这样的事情是可能的。

## A.6 关于排序的更多信息

与Python内置列表类似，ndarray的`sort`实例方法是*原地*排序，这意味着数组内容被重新排列而不产生新数组：

```
In [162]: arr = np.random.randn(6)

In [163]: arr.sort()

In [164]: arr
Out[164]: array([-1.082 ,  0.3759,  0.8014,  1.1397,  1.2888,
       1.8413])
```

原地排序数组时，请记住，如果数组是另一个ndarray的视图，原始数组将被修改：

`outer`在两个数组之间执行成对交叉乘积：

```
In [127]: arr = np.arange(3).repeat([1, 2, 2])

In [128]: arr
Out[128]: array([0, 1, 1, 2, 2])

In [129]: np.multiply.outer(arr, np.arange(5))
Out[129]:
array([[0, 0, 0, 0, 0],
       [0, 1, 2, 3, 4],
       [0, 1, 2, 3, 4],
       [0, 2, 4, 6, 8],
       [0, 2, 4, 6, 8]])
```

`outer`的输出维度将是输入维度的连接：

```
In [130]: x, y = np.random.randn(3, 4), np.random.randn(5)

In [131]: result = np.subtract.outer(x, y)

In [132]: result.shape
Out[132]: (3, 4, 5)
```

最后一个方法`reduceat`执行"局部归约"，本质上是数组的"分组"操作，其中数组的切片被聚合在一起。它接受一系列"分箱边界"，指示如何分割和聚合值：

```
In [133]: arr = np.arange(10)

In [134]: np.add.reduceat(arr, [0, 5, 8])
Out[134]: array([10, 18, 17])
```

结果是对`arr[0:5]`、`arr[5:8]`和`arr[8:]`执行的归约（此处为求和）。与其他方法一样，你可以传递axis参数：

```
In [135]: arr = np.multiply.outer(np.arange(4), np.arange(5))

In [136]: arr
Out[136]:
array([[ 0,  0,  0,  0,  0],
       [ 0,  1,  2,  3,  4],
       [ 0,  2,  4,  6,  8],
       [ 0,  3,  6,  9, 12]])

In [137]: np.add.reduceat(arr, [0, 2, 4], axis=1)
Out[137]:
array([[ 0,  0,  0],
       [ 1,  5,  4],
       [ 2, 10,  8],
       [ 3, 15, 12]])
```

有关ufunc方法的部分列表，请参见表A-2。

表A-2. ufunc方法

| 方法 | 描述 |
| :--- | :--- |
| `accumulate(x)` | 聚合值，保留所有部分聚合结果 |
| `at(x, indices, b=None)` | 在x的指定索引处原地执行操作。参数b是需要两个数组输入的ufunc的第二个输入。 |
| `reduce(x)` | 通过连续应用操作来聚合值 |
| `reduceat(x, bins)` | "局部"归约或"分组"；归约连续的数据切片以产生聚合数组 |
| `outer(x, y)` | 对x和y中所有元素对应用操作；结果数组的形状为`x.shape + y.shape` |

在 [165]: arr = np.random.randn(3, 5)

在 [166]: arr
Out[166]:
array([[-0.3318, -1.4711,  0.8705, -0.0847, -1.1329],
       [-1.0111, -0.3436,  2.1714,  0.1234, -0.0189],
       [ 0.1773,  0.7424,  0.8548,  1.038 , -0.329 ]])

在 [167]: arr[:, 0].sort()  # 就地排序第一列的值

在 [168]: arr
Out[168]:
array([[-1.0111, -1.4711,  0.8705, -0.0847, -1.1329],
       [-0.3318, -0.3436,  2.1714,  0.1234, -0.0189],
       [ 0.1773,  0.7424,  0.8548,  1.038 , -0.329 ]])

另一方面，`numpy.sort` 会创建一个数组的新的、已排序的副本。除此之外，它接受与 `ndarray` 的 `sort` 方法相同的参数（例如 `kind`）：

在 [169]: arr = np.random.randn(5)

在 [170]: arr
Out[170]: array([-1.1181, -0.2415, -2.0051,  0.7379, -1.0614])

在 [171]: np.sort(arr)
Out[171]: array([-2.0051, -1.1181, -1.0614, -0.2415,  0.7379])

在 [172]: arr
Out[172]: array([-1.1181, -0.2415, -2.0051,  0.7379, -1.0614])

所有这些排序方法都接受一个 `axis` 参数，用于沿指定轴独立地对数据的各个部分进行排序：

在 [173]: arr = np.random.randn(3, 5)

在 [174]: arr
Out[174]:
array([[ 0.5955, -0.2682,  1.3389, -0.1872,  0.9111],
       [-0.3215,  1.0054, -0.5168,  1.1925, -0.1989],
       [ 0.3969, -1.7638,  0.6071, -0.2222, -0.2171]])

在 [175]: arr.sort(axis=1)

在 [176]: arr
Out[176]:
array([[-0.2682, -0.1872,  0.5955,  0.9111,  1.3389],
       [-0.5168, -0.3215, -0.1989,  1.0054,  1.1925],
       [-1.7638, -0.2222, -0.2171,  0.3969,  0.6071]])

你可能注意到，这些排序方法都没有提供按降序排序的选项。这在实践中是一个问题，因为数组切片产生的是视图，因此不会产生副本或需要任何计算工作。许多 Python 用户熟悉一个“技巧”：对于列表 `values`，`values[::-1]` 会返回一个逆序的列表。对于 `ndarray` 也是如此：

在 [177]: arr[:, ::-1]
Out[177]:
array([[ 1.3389,  0.9111,  0.5955, -0.1872, -0.2682],
       [ 1.1925,  1.0054, -0.1989, -0.3215, -0.5168],
       [ 0.6071,  0.3969, -0.2171, -0.2222, -1.7638]])

### 间接排序：argsort 和 lexsort

在数据分析中，你可能需要根据一个或多个键来重新排列数据集。例如，一个关于某些学生的数据表可能需要先按姓氏排序，然后按名字排序。这是一个*间接*排序的例子，如果你读过 pandas 相关的章节，你已经见过许多更高级的例子。给定一个或多个键（一个值数组或多个值数组），你希望获得一个整数*索引*数组（我口语化地称之为*索引器*），它告诉你如何重新排列数据以使其处于排序顺序。实现这一点的两种方法是 `argsort` 和 `numpy.lexsort`。举个例子：

在 [178]: values = np.array([5, 0, 1, 3, 2])

在 [179]: indexer = values.argsort()

在 [180]: indexer
Out[180]: array([1, 2, 4, 3, 0])

在 [181]: values[indexer]
Out[181]: array([0, 1, 2, 3, 5])

一个更复杂的例子，这段代码根据二维数组的第一行重新排列它：

在 [182]: arr = np.random.randn(3, 5)

在 [183]: arr[0] = values

在 [184]: arr
Out[184]:
array([[ 5.    ,  0.    ,  1.    ,  3.    ,  2.    ],
       [-0.3636, -0.1378,  2.1777, -0.4728,  0.8356],
       [-0.2089,  0.2316,  0.728 , -1.3918,  1.9956]])

在 [185]: arr[:, arr[0].argsort()]
Out[185]:
array([[ 0.    ,  1.    ,  2.    ,  3.    ,  5.    ],
       [-0.1378,  2.1777,  0.8356, -0.4728, -0.3636],
       [ 0.2316,  0.728 ,  1.9956, -1.3918, -0.2089]])

`lexsort` 类似于 `argsort`，但它对多个键数组执行间接的词典排序。假设我们想要根据名字和姓氏对一些数据进行排序：

在 [186]: first_name = np.array(['Bob', 'Jane', 'Steve', 'Bill',
       'Barbara'])

在 [187]: last_name = np.array(['Jones', 'Arnold', 'Arnold',
       'Jones', 'Walters'])

在 [188]: sorter = np.lexsort((first_name, last_name))

在 [189]: sorter
Out[189]: array([1, 2, 3, 0, 4])

在 [190]: list(zip(last_name[sorter], first_name[sorter]))
Out[190]:
[('Arnold', 'Jane'),
 ('Arnold', 'Steve'),
 ('Jones', 'Bill'),
 ('Jones', 'Bob'),
 ('Walters', 'Barbara')]

`lexsort` 在你第一次使用时可能会有点令人困惑，因为用于排序数据的键的顺序是从最后一个传入的数组开始的。在这里，`last_name` 在 `first_name` 之前被使用。

### 替代排序算法

*稳定*的排序算法会保留相等元素的相对位置。这在间接排序中尤其重要，因为相对顺序是有意义的：

在 [191]: values = np.array(['2:first', '2:second', '1:first',
       '1:second', '1:third'])

在 [192]: key = np.array([2, 2, 1, 1, 1])

在 [193]: indexer = key.argsort(kind='mergesort')

在 [194]: indexer
Out[194]: array([2, 3, 4, 0, 1])

在 [195]: values.take(indexer)
Out[195]:
array(['1:first', '1:second', '1:third', '2:first', '2:second'],
      dtype='<U8')

唯一可用的稳定排序是*归并排序*，它保证 O(n log n) 的性能，但其平均性能比默认的快速排序方法要差。有关可用方法及其相对性能（和性能保证）的摘要，请参见表 A-3。这不是大多数用户需要考虑的事情，但了解它的存在是有用的。

*表 A-3. 数组排序方法*

| 类型 | 速度 | 稳定 | 工作空间 | 最坏情况 |
| :--- | :--- | :--- | :--- | :--- |
| 'quicksort' | 1 | 否 | 0 | O(n^2) |
| 'mergesort' | 2 | 是 | n / 2 | O(n log n) |
| 'heapsort' | 3 | 否 | 0 | O(n log n) |

#### 部分排序数组

排序的目标之一可能是确定数组中最大或最小的元素。NumPy 有快速方法 `numpy.partition` 和 `np.argpartition`，用于围绕第 k 个最小元素对数组进行分区：

在 [196]: np.random.seed(12345)

在 [197]: arr = np.random.randn(20)

在 [198]: arr
Out[198]:
array([-0.2047,  0.4789, -0.5194, -0.5557,  1.9658,  1.3934,
       0.0929,
       0.2817,  0.769 ,  1.2464,  1.0072, -1.2962,  0.275 ,
       0.2289,
       1.3529,  0.8864, -2.0016, -0.3718,  1.669 , -0.4386])

在 [199]: np.partition(arr, 3)
Out[199]:
array([-2.0016, -1.2962, -0.5557, -0.5194, -0.3718, -0.4386,
       -0.2047,
       0.2817,  0.769 ,  0.4789,  1.0072,  0.0929,  0.275 ,
       0.2289,
       1.3529,  0.8864,  1.3934,  1.9658,  1.669 ,  1.2464])

调用 `partition(arr, 3)` 后，结果中的前三个元素是三个最小的值，但顺序不确定。`numpy.argpartition` 类似于 `numpy.argsort`，返回将数据重新排列成等效顺序的索引：

在 [200]: indices = np.argpartition(arr, 3)

在 [201]: indices
Out[201]:
array([16, 11,  3,  2, 17, 19,  0,  7,  8,  1, 10,  6, 12, 13, 14,
       15,  5,
        4, 18,  9])

在 [202]: arr.take(indices)
Out[202]:
array([-2.0016, -1.2962, -0.5557, -0.5194, -0.3718, -0.4386,
       -0.2047,
       0.2817,  0.769 ,  0.4789,  1.0072,  0.0929,  0.275 ,
       0.2289,
       1.3529,  0.8864,  1.3934,  1.9658,  1.669 ,  1.2464])

### numpy.searchsorted：在已排序数组中查找元素

`searchsorted` 是一个数组方法，它在已排序的数组上执行二分查找，返回数组中需要插入该值以保持排序顺序的位置：

在 [203]: arr = np.array([0, 1, 7, 12, 15])

在 [204]: arr.searchsorted(9)
Out[204]: 3

你也可以传入一个值数组来获取一个索引数组：

在 [205]: arr.searchsorted([0, 8, 11, 16])
Out[205]: array([0, 3, 3, 5])

你可能注意到，对于 0 元素，`searchsorted` 返回了 0。这是因为默认行为是返回一组相等值左侧的索引：

在 [206]: arr = np.array([0, 0, 0, 1, 1, 1, 1])

在 [207]: arr.searchsorted([0, 1])
Out[207]: array([0, 3])

在 [208]: arr.searchsorted([0, 1], side='right')
Out[208]: array([3, 7])

作为 `searchsorted` 的另一个应用，假设我们有一个值在 0 到 10,000 之间的数组，以及一个单独的“桶边界”数组，我们想用它来对数据进行分箱：

在 [209]: data = np.floor(np.random.uniform(0, 10000, size=50))

在 [210]: bins = np.array([0, 100, 1000, 5000, 10000])

在 [211]: data
Out[211]:
array([9940., 6768., 7908., 1709., 268., 8003., 9037., 246.,
       4917., 5262., 5963., 519., 8950., 7282., 8183., 5002., 8101.,
       959., 2189., 2587., 4681., 4593., 7095., 1780., 5314., 1677.,
       7688., 9281., 6094., 1501., 4896., 3773., 8486., 9110., 3838.,
       3154., 5683., 1878., 1258., 6875., 7996., 5735., 9732., 6340.,

为了获得每个数据点所属区间的标签（其中1表示区间[0, 100)），我们可以简单地使用`searchsorted`：

```
In [212]: labels = bins.searchsorted(data)

In [213]: labels
Out[213]:
array([4, 4, 4, 3, 2, 4, 4, 2, 3, 4, 4, 2, 4, 4, 4, 4, 4, 2, 3, 3,
       3, 3,
       4, 3, 4, 3, 4, 4, 4, 3, 3, 3, 4, 4, 3, 3, 4, 3, 3, 4, 4, 4,
       4, 4,
       4, 3, 3, 4, 4, 3])
```

这可以与pandas的`groupby`结合使用，对数据进行分箱：

```
In [214]: pd.Series(data).groupby(labels).mean()
Out[214]:
2    498.000000
3   3064.277778
4   7389.035714
dtype: float64
```

## A.7 使用Numba编写快速NumPy函数

Numba是一个开源项目，它使用CPU、GPU或其他硬件为类NumPy数据创建快速函数。它利用LLVM项目将Python代码翻译成编译后的机器码。

为了介绍Numba，让我们考虑一个纯Python函数，它使用`for`循环计算表达式`(x - y).mean()`：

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

这个函数非常慢：

```
In [209]: x = np.random.randn(10000000)

In [210]: y = np.random.randn(10000000)

In [211]: %timeit mean_distance(x, y)
1 loop, best of 3: 2 s per loop

In [212]: %timeit (x - y).mean()
100 loops, best of 3: 14.7 ms per loop
```

NumPy版本快了100多倍。我们可以使用`numba.jit`函数将这个函数转换为编译后的Numba函数：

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

生成的函数实际上比向量化的NumPy版本更快：

```
In [215]: %timeit numba_mean_distance(x, y)
100 loops, best of 3: 10.3 ms per loop
```

Numba无法编译所有纯Python代码，但它支持Python的一个重要子集，这对于编写数值算法非常有用。

Numba是一个功能强大的库，支持不同类型的硬件、编译模式和用户扩展。它还能够编译NumPy Python API的一个重要子集，而无需显式的for循环。Numba能够识别可以编译为机器码的结构，同时对于它不知道如何编译的函数，则替换为对CPython API的调用。Numba的jit函数有一个选项`nopython=True`，它将允许的代码限制为可以编译为LLVM而无需任何Python C API调用的Python代码。`jit(nopython=True)`有一个更短的别名`numba.njit`。

在前面的例子中，我们可以这样写：

```
from numba import float64, njit

@njit(float64(float64[:], float64[:]))
def mean_distance(x, y):
    return (x - y).mean()
```

我鼓励你通过阅读Numba的在线文档来了解更多。下一节将展示一个创建自定义NumPy ufunc对象的示例。

### 使用Numba创建自定义numpy.ufunc对象

`numba.vectorize`函数创建编译后的NumPy ufunc，其行为类似于内置的ufunc。让我们考虑一个`numpy.add`的Python实现：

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
Out[14]: array([  0.,   2.,   4.,   6.,   8.,  10.,  12.,  14.,
       16.,  18.])

In [15]: nb_add.accumulate(x, 0)
Out[15]: array([  0.,   1.,   3.,   6.,  10.,  15.,  21.,  28.,
        36.,  45.])
```

## A.8 高级数组输入与输出

在第4章中，我们了解了使用`np.save`和`np.load`将数组以二进制格式存储在磁盘上。对于更复杂的用法，还有许多额外的选项需要考虑。特别是，内存映射还有一个额外的好处，即允许你对无法放入RAM的数据集执行某些操作。

### 内存映射文件

*内存映射*文件是一种与磁盘上的二进制数据交互的方法，就好像它存储在内存数组中一样。NumPy实现了一个`memmap`对象，它类似于ndarray，允许读取和写入大文件的小段，而无需将整个数组读入内存。此外，`memmap`具有与内存数组相同的方法，因此可以替代许多期望使用ndarray的算法。

要创建新的内存映射，请使用函数`np.memmap`并传递文件路径、dtype、shape和文件模式：

```
In [216]: mmap = np.memmap('mymmap', dtype='float64', mode='w+',
     ...:                 shape=(10000, 10000))

In [217]: mmap
Out[217]:
memmap([[ 0.,  0.,  0., ...,  0.,  0.,  0.],
       [ 0.,  0.,  0., ...,  0.,  0.,  0.],
       [ 0.,  0.,  0., ...,  0.,  0.,  0.],
       ...,
       [ 0.,  0.,  0., ...,  0.,  0.,  0.],
       [ 0.,  0.,  0., ...,  0.,  0.,  0.],
       [ 0.,  0.,  0., ...,  0.,  0.,  0.]])
```

对`memmap`进行切片会返回磁盘上数据的视图：

```
In [218]: section = mmap[:5]
```

如果你将数据赋值给这些视图，数据将被缓冲在内存中，这意味着如果你在另一个应用程序中读取该文件，更改不会立即反映在磁盘文件中。任何修改都可以通过调用`flush`同步到磁盘：

```
In [219]: section[:] = np.random.randn(5, 10000)

In [220]: mmap.flush()

In [221]: mmap
Out[221]:
memmap([[ 0.7584, -0.6605,  0.8626, ...,  0.6046, -0.6212,  2.0542],
       [-1.2113, -1.0375,  0.7093, ..., -1.4117, -0.1719, -0.8957],
       [-0.1419, -0.3375,  0.4329, ...,  1.2914, -0.752 , -0.44  ],
       ...,
       [ 0.    ,  0.    ,  0.    , ...,  0.    ,  0.    ,  0.    ],
       [ 0.    ,  0.    ,  0.    , ...,  0.    ,  0.    ,  0.    ],
       [ 0.    ,  0.    ,  0.    , ...,  0.    ,  0.    ,  0.    ]])

In [222]: del mmap
```

每当内存映射超出作用域并被垃圾回收时，任何更改也会被刷新到磁盘。当*打开现有的内存映射*时，你仍然必须指定dtype和shape，因为文件只是一块二进制数据，没有任何数据类型信息、shape或步长：

```
In [223]: mmap = np.memmap('mymmap', dtype='float64', shape=(10000, 10000))

In [224]: mmap
Out[224]:
memmap([[ 0.7584, -0.6605,  0.8626, ...,  0.6046, -0.6212,  2.0542],
       [-1.2113, -1.0375,  0.7093, ..., -1.4117, -0.1719, -0.8957],
       [-0.1419, -0.3375,  0.4329, ...,  1.2914, -0.752 , -0.44  ],
       ...,
       [ 0.    ,  0.    ,  0.    , ...,  0.    ,  0.    ,  0.    ],
       [ 0.    ,  0.    ,  0.    , ...,  0.    ,  0.    ,  0.    ],
       [ 0.    ,  0.    ,  0.    , ...,  0.    ,  0.    ,  0.    ]])
```

内存映射也适用于结构化或嵌套的dtype，如前面章节所述。

如果你在计算机上运行此示例，你可能需要删除我们上面创建的大文件：

```
In [225]: %xdel mmap
In [226]: !rm mymmap
```

### HDF5和其他数组存储选项

PyTables和h5py是两个Python项目，它们为在高效且可压缩的HDF5格式（HDF代表*分层数据格式*）中存储数组数据提供了NumPy友好的接口。你可以安全地在HDF5格式中存储数百GB甚至TB的数据。要了解更多关于在Python中使用HDF5的信息，我建议阅读[pandas在线文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html#hdf5-pytables)。

## A.9 性能提示

将数据处理代码调整为使用NumPy通常会使事情变得快得多，因为数组操作通常可以替代原本极其缓慢的纯Python循环。以下是一些提示，可帮助你从该库中获得最佳性能：

- 将Python循环和条件逻辑转换为数组操作和布尔数组操作
- 尽可能使用广播
- 使用数组视图（切片）以避免复制数据
- 利用ufunc和ufunc方法

如果你在耗尽NumPy本身提供的功能后仍无法获得所需的性能，请考虑用C、Fortran或Cython编写代码。我在自己的工作中经常使用[Cython](https://cython.org/)，作为一种以通常少得多的开发时间获得类似C性能的方式。

### 连续内存的重要性

虽然这个主题的全部内容超出了本书的范围，但在某些应用中，数组的内存布局会显著影响计算速度。这部分是由于与CPU缓存层级相关的性能差异；访问连续内存块的操作（例如，对C顺序数组的行求和）通常会是最快的，因为内存子系统会将相应的内存块缓冲到低延迟的L1或L2 CPU缓存中。此外，NumPy C代码库中的某些代码路径针对连续情况进行了优化，以避免通用的跨步内存访问。

说一个数组的内存布局是*连续的*，意味着元素在内存中存储的顺序与它们在数组中出现的顺序一致，遵循Fortran（列优先）或C（行优先）顺序。默认情况下，NumPy数组被创建为*C连续*或简称连续。列优先数组，例如C连续数组的转置，因此被称为Fortran连续。这些属性可以通过ndarray的`flags`属性显式检查：

```
In [227]: arr_c = np.ones((100, 10000), order='C')

In [228]: arr_f = np.ones((100, 10000), order='F')

In [229]: arr_c.flags
Out[229]:
  C_CONTIGUOUS : True
  F_CONTIGUOUS : False
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False

In [230]: arr_f.flags
Out[230]:
  C_CONTIGUOUS : False
  F_CONTIGUOUS : True
  OWNDATA : True
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False
```

```
In [231]: arr_f.flags.f_contiguous
Out[231]: True
```

在这个例子中，理论上，对这些数组的行求和，`arr_c`应该比`arr_f`更快，因为行在内存中是连续的。这里我使用IPython中的`%timeit`进行检查（这些结果在你的机器上可能有所不同）：

```
In [232]: %timeit arr_c.sum(1)
237 us +- 1.13 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)

In [233]: %timeit arr_f.sum(1)
339 us +- 5.94 us per loop (mean +- std. dev. of 7 runs, 1000 loops each)
```

当你希望从NumPy中榨取更多性能时，这通常是一个值得投入精力的地方。如果你有一个数组没有所需的内存顺序，你可以使用`copy`并传递'C'或'F'：

```
In [234]: arr_f.copy('C').flags
Out[234]:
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
In [235]: arr_c[:50].flags.contiguous
Out[235]: True

In [236]: arr_c[:, :50].flags
Out[236]:
  C_CONTIGUOUS : False
  F_CONTIGUOUS : False
  OWNDATA : False
  WRITEABLE : True
  ALIGNED : True
  WRITEBACKIFCOPY : False
  UPDATEIFCOPY : False
```

1 一些数据类型在其名称中带有尾随下划线。这是为了避免NumPy特定类型与Python内置类型之间的变量名冲突。

# 附录B. 关于IPython系统的更多信息

> **给早期版本读者的说明**

通过早期版本电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍中的附录B。请注意，GitHub仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中有缺失的材料，请联系编辑arufino@oreilly.com。

在第2章中，我们了解了使用IPython shell和Jupyter notebook的基础知识。在本章中，我们探索IPython系统中一些更深层的功能，这些功能既可以从控制台使用，也可以在Jupyter中使用。

## B.1 使用命令历史

IPython维护一个小型的磁盘数据库，其中包含你执行的每个命令的文本。这服务于多种目的：

-   搜索、补全和执行先前执行过的命令，只需最少的输入
-   在会话之间持久化命令历史
-   将输入/输出历史记录到文件中

这些功能在shell中比在notebook中更有用，因为notebook设计上会记录每个代码单元格的输入和输出。

### 搜索和重用命令历史

IPython shell允许你搜索和执行先前的代码或其他命令。这很有用，因为你可能经常发现自己在重复相同的命令，例如`%run`命令或其他一些代码片段。假设你运行了：

```
In[7]: %run first/second/third/data_script.py
```

然后探索了脚本的结果（假设它成功运行），结果发现你做了一个错误的计算。在弄清楚问题并修改了*data_script.py*之后，你可以开始输入`%run`命令的几个字母，然后按Ctrl-P组合键或向上箭头键。这将搜索命令历史，查找与你输入的字母匹配的第一个先前命令。多次按Ctrl-P或向上箭头键将继续在历史中搜索。如果你错过了想要执行的命令，别担心。你可以通过按Ctrl-N或向下箭头键在命令历史中*向前*移动。这样操作几次后，你可能会开始不假思索地按这些键！

使用Ctrl-R可以给你与Unix风格shell（如bash shell）中使用的`readline`提供的相同部分增量搜索功能。在Windows上，IPython模拟了`readline`功能。要使用此功能，请按Ctrl-R，然后输入你想搜索的输入行中包含的几个字符：

```
In [1]: a_command = foo(x, y, z)
(reverse-i-search)`com': a_command = foo(x, y, z)
```

按Ctrl-R将循环遍历历史中与你输入的字符匹配的每一行。

### 输入和输出变量

忘记将函数调用的结果赋值给变量可能非常烦人。IPython会话将*输入*命令和输出Python对象的引用存储在特殊变量中。前两个输出分别存储在`_`（一个下划线）和`__`（两个下划线）变量中：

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

输入变量存储在名为`_iX`的变量中，其中`X`是输入行号。对于每个输入变量，都有一个对应的输出变量`_X`。因此，在输入行27之后，会有两个新变量`_27`（用于输出）和`_i27`（用于输入）：

```
In [26]: foo = 'bar'

In [27]: foo
Out[27]: 'bar'

In [28]: _i27
Out[28]: u'foo'

In [29]: _27
Out[29]: 'bar'
```

由于输入变量是字符串，它们可以使用Python的`eval`关键字再次执行：

```
In [30]: eval(_i27)
Out[30]: 'bar'
```

这里`_i27`指的是`In [27]`中输入的代码。

几个魔术函数允许你处理输入和输出历史。`%hist`能够打印全部或部分输入历史，带或不带行号。`%reset`用于清除交互式命名空间，并可选择清除输入和输出缓存。`%xdel`魔术函数旨在从IPython机制中移除对*特定*对象的所有引用。有关这两个魔术函数的更多详细信息，请参阅文档。

> 警告

处理非常大的数据集时，请记住IPython的输入和输出历史可能导致那里引用的对象无法被垃圾回收（释放内存），即使你使用`del`关键字从交互式命名空间中删除了变量。在这种情况下，谨慎使用`%xdel`和`%reset`可以帮助你避免遇到内存问题。

## B.2 与操作系统交互

IPython的另一个功能是它允许你访问文件系统和操作系统shell。这意味着，除其他外，你可以像在Windows或Unix（Linux、macOS）shell中一样执行大多数标准命令行操作，而无需退出IPython。这包括shell命令、更改目录以及将命令的结果存储在Python对象（列表或字符串）中。还有命令别名和目录书签功能。

有关调用shell命令的魔术函数和语法的摘要，请参见表B-1。我将在接下来的几节中简要介绍这些功能。

### 表 B-1. IPython 系统相关命令

| 命令 | 描述 |
| :--- | :--- |
| `!cmd` | 在系统 shell 中执行 `cmd` |
| `output = !cmd args` | 运行 `cmd` 并将标准输出存储在 `output` 中 |
| `%alias alias_name cmd` | 为系统（shell）命令定义别名 |
| `%bookmark` | 使用 IPython 的目录书签系统 |
| `%cd directory` | 将系统工作目录更改为传入的目录 |
| `%pwd` | 返回当前系统工作目录 |
| `%pushd directory` | 将当前目录压入栈中并切换到目标目录 |
| `%popd` | 切换到从栈顶弹出的目录 |
| `%dirs` | 返回包含当前目录栈的列表 |
| `%dhist` | 打印访问过的目录历史记录 |
| `%env` | 以字典形式返回系统环境变量 |
| `%matplotlib` | 配置 matplotlib 集成选项 |

### Shell 命令和别名

在 IPython 中以感叹号 `!`（或 bang）开头的一行，会告诉 IPython 在系统 shell 中执行 bang 之后的所有内容。这意味着你可以删除文件（使用 `rm` 或 `del`，取决于你的操作系统）、更改目录或执行任何其他进程。

你可以通过将带有 `!` 转义的表达式赋值给变量，来将 shell 命令的控制台输出存储在变量中。例如，在我通过以太网连接到互联网的 Linux 机器上，我可以将我的 IP 地址获取为一个 Python 变量：

```
In [1]: ip_info = !ifconfig wlan0 | grep "inet "
```

```
In [2]: ip_info[0].strip()
Out[2]: 'inet addr:10.0.0.11  Bcast:10.0.0.255
Mask:255.255.255.0'
```

返回的 Python 对象 `ip_info` 实际上是一个自定义列表类型，其中包含控制台输出的各种版本。

IPython 在使用 `!` 时，还可以替换当前环境中定义的 Python 值。为此，请在变量名前加上美元符号 `$`：

```
In [3]: foo = 'test*'

In [4]: !ls $foo
test4.py  test.py  test.xml
```

`%alias` 魔术函数可以为 shell 命令定义自定义快捷方式。例如：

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

你可以像在命令行上一样，通过用分号分隔来执行多个命令：

```
In [558]: %alias test_alias (cd examples; ls; cd ..)

In [559]: test_alias
macrodata.csv  spx.csv  tips.csv
```

你会注意到，IPython 会在会话关闭后立即“忘记”你交互式定义的任何别名。要创建永久别名，你需要使用配置系统。

### 目录书签系统

IPython 有一个目录书签系统，使你能够为常用目录保存别名，以便轻松跳转。例如，假设你想创建一个指向本书补充材料的书签：

```
In [6]: %bookmark py4da /home/wesm/code/pydata-book
```

完成此操作后，当我们使用 `%cd` 魔术命令时，我们可以使用任何已定义的书签：

```
In [7]: cd py4da
(bookmark:py4da) -> /home/wesm/code/pydata-book
/home/wesm/code/pydata-book
```

如果书签名称与当前工作目录中的目录名冲突，你可以使用 `-b` 标志来覆盖并使用书签位置。使用 `%bookmark` 的 `-l` 选项可以列出你的所有书签：

```
In [8]: %bookmark -l
Current bookmarks:
py4da -> /home/wesm/code/pydata-book-source
```

书签与别名不同，它们会在 IPython 会话之间自动持久化。

## B.3 软件开发工具

除了作为交互式计算和数据探索的舒适环境外，IPython 也可以成为通用 Python 软件开发的有用伙伴。在数据分析应用中，首先拥有*正确*的代码很重要。幸运的是，IPython 紧密集成并增强了内置的 Python `pdb` 调试器。其次，你希望你的代码是*快速*的。为此，IPython 提供了方便的集成代码计时和性能分析工具。我将在此详细概述这些工具。

### 交互式调试器

IPython 的调试器通过制表符补全、语法高亮以及异常回溯中每一行的上下文增强了 `pdb`。调试代码的最佳时机之一是在错误发生后立即进行。`%debug` 命令在异常后立即输入时，会调用“事后”调试器，并将你带入引发异常的堆栈帧：

```
In [2]: run examples/ipython_bug.py
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent
call last)
/home/wesm/code/pydata-book/examples/ipython_bug.py in <module>()
     13     throws_an_exception()
     14 
---> 15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in
calling_things()
     11 def calling_things():
     12     works_fine()
---> 13     throws_an_exception()
     14 
     15 calling_things()

/home/wesm/code/pydata-book/examples/ipython_bug.py in
throws_an_exception()
      7     a = 5
      8     b = 6
----> 9     assert(a + b == 10)
     10 
     11 def calling_things():

AssertionError:
```

```
In [3]: %debug
> /home/wesm/code/pydata-book/examples/ipython_bug.py(9)throws_an_exception()
      8     b = 6
----> 9     assert(a + b == 10)
     10

ipdb>
```

进入调试器后，你可以执行任意 Python 代码并探索每个堆栈帧内的所有对象和数据（这些数据已被解释器“保持存活”）。默认情况下，你从发生错误的最低级别开始。通过按 `u`（向上）和 `d`（向下），你可以在堆栈跟踪的级别之间切换：

```
ipdb> u
> /home/wesm/code/pydata-book/examples/ipython_bug.py(13)calling_things()
     12     works_fine()
----> 13     throws_an_exception()
     14
```

执行 `%pdb` 命令会使 IPython 在任何异常后自动调用调试器，许多用户会发现这种模式很有用。

在开发代码时使用调试器也很有用，特别是当你需要设置断点或单步执行函数或脚本以检查其每一步的行为时。有几种方法可以实现这一点。第一种是使用带有 `-d` 标志的 `%run`，它在执行传入脚本中的任何代码之前调用调试器。你必须立即按 `s`（step）进入脚本：

```
In [5]: run -d examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:1
NOTE: Enter 'c' at the ipdb>  prompt to start your script.
> <string>(1)<module>()

ipdb> s
```

```
--Call--
> /home/wesm/code/pydata-book/examples/ipython_bug.py(1)<module>()
1---> 1 def works_fine():
         2     a = 5
         3     b = 6
```

在此之后，如何浏览文件就取决于你了。例如，在前面的异常中，我们可以在调用 `works_fine` 函数之前设置一个断点，并通过按 `c`（continue）运行脚本直到达到断点：

```
ipdb> b 12
ipdb> c
> /home/wesm/code/pydata-book/examples/ipython_bug.py(12)calling_things()
    11 def calling_things():
2--> 12     works_fine()
    13     throws_an_exception()
```

此时，你可以 `step into` `works_fine()` 或通过按 `n`（next）执行 `works_fine()` 以进入下一行：

```
ipdb> n
> /home/wesm/code/pydata-book/examples/ipython_bug.py(13)calling_things()
    12     works_fine()
---> 13     throws_an_exception()
    14
```

然后，我们可以 `step into` `throws_an_exception` 并进入发生错误的行，并查看作用域中的变量。请注意，调试器命令优先于变量名；在这种情况下，请在变量前加上 `!` 以检查其内容：

```
ipdb> s
--Call--
> /home/wesm/code/pydata-book/examples/ipython_bug.py(6)throws_an_exception()
     5
----> 6 def throws_an_exception():
```

#### 表 B-2. (I)Python 调试器命令

| 命令 | 操作 |
| :--- | :--- |
| h(elp) | 显示命令列表 |
| help command | 显示命令的文档 |
| c(ontinue) | 恢复程序执行 |
| q(uit) | 退出调试器，不再执行任何代码 |
| b(reak) number | 在当前文件的指定行号设置断点 |
| b path/to/file.py:number | 在指定文件的指定行号设置断点 |
| s(tep) | 步入函数调用 |
| n(ext) | 执行当前行，并前进到当前级别的下一行 |
| u(p)/d(own) | 在函数调用栈中向上/向下移动 |
| a(rgs) | 显示当前函数的参数 |
| debug statement | 在新的（递归）调试器中调用语句 statement |
| l(ist) statement | 显示当前栈级别的当前位置和上下文 |
| w(here) | 打印当前位置的完整堆栈跟踪和上下文 |

### 其他使用调试器的方法

还有其他几种调用调试器的有用方式。第一种是使用一个特殊的 `set_trace` 函数（以 `pdb.set_trace` 命名），它基本上是一个“穷人版的断点”。这里有两个小技巧，你可能想放在某个地方供通用使用（可以像我一样将它们添加到你的 IPython 配置文件中）：

```python
from IPython.core.debugger import Pdb

def set_trace():
    Pdb().set_trace(sys._getframe().f_back)

def debug(f, *args, **kwargs):
    pdb = Pdb()
    return pdb.runcall(f, *args, **kwargs)
```

第一个函数 `set_trace` 提供了一种在代码中设置断点的便捷方式。你可以在代码的任何部分使用 `set_trace`，以便在需要临时停止以进行更仔细检查的地方（例如，在异常发生之前）：

```
In [7]: run examples/ipython_bug.py
> /home/wesm/code/pydata-book/examples/ipython_bug.py(16)calling_things()
     15     set_trace()
---> 16     throws_an_exception()
     17
```

按下 `c`（继续）将使代码正常恢复执行，不会造成任何损害。

我们刚才看到的 `debug` 函数使你能够轻松地在任意函数调用上启动交互式调试器。假设我们编写了如下函数，并希望逐步执行其逻辑：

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
---> 2     tmp = x + y
    3     return tmp / z

ipdb>
```

多年来，这两个技巧为我节省了大量时间。

最后，调试器可以与 `%run` 结合使用。通过使用 `%run -d` 运行脚本，你将直接进入调试器，准备好设置任何断点并启动脚本：

```
In [1]: %run -d examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:1
NOTE: Enter 'c' at the ipdb> prompt to start your script.
> <string>(1)<module>()

ipdb>
```

添加 `-b` 和行号可以在启动调试器时已设置好断点：

```
In [2]: %run -d -b2 examples/ipython_bug.py
Breakpoint 1 at /home/wesm/code/pydata-book/examples/ipython_bug.py:2
NOTE: Enter 'c' at the ipdb> prompt to start your script.
> <string>(1)<module>()

ipdb> c
> /home/wesm/code/pydata-book/examples/ipython_bug.py(2)works_fine()
    1 def works_fine():
1--> 2     a = 5
    3     b = 6

ipdb>
```

### 代码计时：%time 和 %timeit

对于更大规模或运行时间更长的数据分析应用，你可能希望测量各个组件或单个语句、函数调用的执行时间。你可能想要一份报告，显示在复杂过程中哪些函数占用了最多时间。幸运的是，IPython 使你能够在开发和测试代码时方便地获取这些信息。

使用内置的 `time` 模块及其函数 `time.clock` 和 `time.time` 手动计时代码通常既繁琐又重复，因为你必须编写相同的、无趣的样板代码：

```python
import time
start = time.time()
for i in range(iterations):
    # some code to run here
elapsed_per = (time.time() - start) / iterations
```

由于这是一个非常常见的操作，IPython 提供了两个魔法函数 `%time` 和 `%timeit` 来为你自动化这个过程。

`%time` 运行一次语句，报告总执行时间。假设我们有一个大型字符串列表，并且想要比较选择所有以特定前缀开头的字符串的不同方法。这是一个包含 600,000 个字符串的列表，以及两种选择仅以 'foo' 开头的字符串的相同方法：

```python
# a very large list of strings
strings = ['foo', 'foobar', 'baz', 'qux',
           'python', 'Guido Van Rossum'] * 100000

method1 = [x for x in strings if x.startswith('foo')]

method2 = [x for x in strings if x[:3] == 'foo']
```

看起来它们在性能上应该差不多，对吧？我们可以使用 `%time` 来确认：

```
In [561]: %time method1 = [x for x in strings if
       x.startswith('foo')]
CPU times: user 0.19 s, sys: 0.00 s, total: 0.19 s
Wall time: 0.19 s

In [562]: %time method2 = [x for x in strings if x[:3] == 'foo']
CPU times: user 0.09 s, sys: 0.00 s, total: 0.09 s
Wall time: 0.09 s
```

`Wall time`（“挂钟时间”的缩写）是主要关注的数字。所以，看起来第一种方法耗时是第二种的两倍多，但这并不是一个非常精确的测量。如果你自己多次尝试 `%time` 这些语句，你会发现结果有些变化。要获得更精确的测量，请使用 `%timeit` 魔法函数。给定一个任意语句，它有一个启发式方法来多次运行该语句，以产生更准确的平均运行时间（这些结果在你的系统上可能不同）：

```
In [563]: %timeit [x for x in strings if x.startswith('foo')]
10 loops, best of 3: 159 ms per loop

In [564]: %timeit [x for x in strings if x[:3] == 'foo']
10 loops, best of 3: 59.3 ms per loop
```

这个看似无害的例子说明，理解 Python 标准库、NumPy、pandas 以及本书中使用的其他库的性能特征是值得的。在更大规模的数据分析应用中，这些毫秒开始累积起来！

`%timeit` 对于分析执行时间非常短的语句和函数特别有用，甚至可以达到微秒（百万分之一秒）或纳秒（十亿分之一秒）级别。这些时间量似乎微不足道，但当然，一个 20 微秒的函数调用 100 万次比一个 5 微秒的函数调用要多花 15 秒。在前面的例子中，我们可以非常直接地比较这两个字符串操作，以了解它们的性能特征：

```
In [565]: x = 'foobar'

In [566]: y = 'foo'

In [567]: %timeit x.startswith(y)
1000000 loops, best of 3: 267 ns per loop

In [568]: %timeit x[:3] == y
1000000 loops, best of 3: 147 ns per loop
```

### 基础性能分析：%prun 和 %run -p

性能分析代码与计时代码密切相关，但前者关注的是确定*时间*花费在何处。Python 主要的性能分析工具是 `cProfile` 模块，它并非 IPython 专有。`cProfile` 在执行程序或任意代码块时，会跟踪每个函数所花费的时间。

使用 `cProfile` 的一种常见方式是在命令行中运行整个程序，并输出每个函数的聚合时间。假设我们有一个脚本，在循环中执行一些线性代数运算（计算一系列 100 × 100 矩阵的最大绝对特征值）：

```python
import numpy as np
from numpy.linalg import eigvals

def run_experiment(niter=100):
    K = 100
    results = []
    for _ in range(niter):
        mat = np.random.randn(K, K)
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

如果你尝试这样做，会发现输出是按函数名排序的。这使得了解时间主要花费在哪里变得有些困难，因此使用 `-s` 标志指定*排序顺序*会很有用：

```
$ python -m cProfile -s cumulative cprof_example.py
Largest one we saw: 11.923204422
    15116 function calls (14927 primitive calls) in 0.720 seconds
```

```
Ordered by: cumulative time

ncalls  tottime  percall  cumtime  percall
filename:lineno(function)
        1    0.001    0.001    0.721    0.721 cprof_example.py:1(<module>)
      100    0.003    0.000    0.586    0.006 linalg.py:702(eigvals)
      200    0.572    0.003    0.572    0.003 {numpy.linalg.lapack_lite.dgeev}
        1    0.002    0.002    0.075    0.075 __init__.py:106(<module>)
      100    0.059    0.001    0.059    0.001 {method 'randn'}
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

输出仅显示了前 15 行。最简单的阅读方式是向下扫描 `cumtime` 列，查看每个函数*内部*花费的总时间。请注意，如果一个函数调用了其他函数，*计时器不会停止*。`cProfile` 记录每个函数调用的开始和结束时间，并据此生成计时结果。

除了命令行用法，`cProfile` 也可以通过编程方式使用，以分析任意代码块，而无需启动新进程。IPython 通过 `%prun` 命令和 `%run` 的 `-p` 选项为此功能提供了便捷的接口。`%prun` 接受与 `cProfile` 相同的“命令行选项”，但会分析任意 Python 语句，而不是整个 `.py` 文件：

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
   100    0.058    0.001    0.058    0.001 {method 'randn' of 'numpy.random.mtrand.RandomState' objects}
   100    0.003    0.000    0.005    0.000 linalg.py:162(_assertFinite)
   200    0.002    0.000    0.002    0.000 {method 'all' of 'numpy.ndarray'}
```

类似地，调用 `%run -p -s cumulative cprof_example.py` 与命令行方法效果相同，只是你无需离开 IPython。

在 Jupyter notebook 中，你可以使用 `%%prun` 魔术命令（两个 `%` 符号）来分析整个代码块。这会弹出一个单独的窗口显示分析输出。这对于快速回答诸如“为什么那个代码块运行时间这么长？”之类的问题可能很有用。

还有其他工具可以帮助你在使用 IPython 或 Jupyter 时更轻松地理解分析结果。其中之一是 SnakeViz，它使用 d3.js 生成分析结果的交互式可视化。

### 逐行分析函数

在某些情况下，你从 `%prun`（或其他基于 `cProfile` 的分析方法）获得的信息可能无法完全说明函数的执行时间，或者结果可能过于复杂，按函数名聚合后难以解释。对于这种情况，有一个名为 `line_profiler` 的小型库（可通过 PyPI 或其他包管理工具获取）。它包含一个 IPython 扩展，启用了一个新的魔术函数 `%lprun`，可以对一个或多个函数进行逐行分析。你可以通过修改 IPython 配置（参见 IPython 文档或本章后面的配置部分）来启用此扩展，添加以下行：

```python
# 要加载的 IPython 扩展的点分模块名称列表。
c.InteractiveShellApp.extensions = ['line_profiler']
```

你也可以运行命令：

```
%load_ext line_profiler
```

`line_profiler` 可以通过编程方式使用（参见完整文档），但当在 IPython 中交互式使用时，它可能最为强大。假设你有一个模块 `prof_mod`，其中包含以下执行一些 NumPy 数组操作的代码（如果你想重现此示例，请将此代码放入新文件 `prof_mod.py`）：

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

如果我们想了解 `add_and_sum` 函数的性能，`%prun` 给出如下结果：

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

在这种情况下，我们想分析 `add_and_sum`，所以我们运行：

```
In [573]: %lprun -f add_and_sum add_and_sum(x, y)
Timer unit: 1e-06 s

File: prof_mod.py
Function: add_and_sum at line 3
Total time: 0.045936 s

Line #      Hits         Time  Per Hit  % Time  Line Contents
=============================================================
     3                                           def add_and_sum(x, y):
     4         1        36510  36510.0    79.5      added = x + y
     5         1         9425   9425.0    20.5      summed = added.sum(axis=1)
     6         1            1      1.0     0.0      return summed
```

这可能更容易解释。在这种情况下，我们分析了语句中使用的同一个函数。查看前面的模块代码，我们可以调用 `call_function` 并对其进行性能分析，同时分析 `add_and_sum`，从而全面了解代码的性能：

```
In [574]: %lprun -f add_and_sum -f call_function call_function()
Timer unit: 1e-06 s

File: prof_mod.py
Function: add_and_sum at line 3
Total time: 0.005526 s

Line #      Hits         Time  Per Hit  % Time  Line Contents
=============================================================
     3                                           def add_and_sum(x, y):
     4         1         4375   4375.0     79.2      added = x + y
     5         1         1149   1149.0     20.8      summed = added.sum(axis=1)
     6         1            2      2.0      0.0      return summed

File: prof_mod.py
Function: call_function at line 8
Total time: 0.121016 s

Line #      Hits         Time  Per Hit  % Time  Line Contents
=============================================================
     8                                           def call_function():
     9         1        57169  57169.0     47.2      x = randn(1000, 1000)
    10         1        58304  58304.0     48.2      y = randn(1000, 1000)
    11         1         5543   5543.0      4.6      return add_and_sum(x, y)
```

根据一般经验，我倾向于使用 `%prun`（cProfile）进行“宏观”性能分析，使用 `%lprun`（line_profiler）进行“微观”性能分析。深入了解这两种工具是值得的。

> **注意**

你必须使用 `%lprun` 明确指定要分析的函数名称，原因在于“追踪”每一行执行时间的开销是相当大的。追踪不相关的函数可能会显著改变分析结果。

## B.4 使用 IPython 进行高效代码开发的技巧

以一种便于开发、调试并最终*交互式使用*的方式编写代码，对许多用户来说可能是一种范式转变。其中涉及一些程序性细节，例如代码重载可能需要一些调整，以及编码风格方面的考虑。

因此，实施本节描述的大多数策略与其说是科学，不如说是一门艺术，需要你进行一些实验，以确定一种对你有效的 Python 代码编写方式。最终，你希望以一种便于迭代使用、并能尽可能轻松地探索程序或函数运行结果的方式来组织代码。我发现，为 IPython 设计的软件比那些仅设计为独立命令行应用程序运行的代码更容易使用。当出现问题，而你必须诊断自己或他人可能在数月或数年前编写的代码中的错误时，这一点变得尤为重要。

### 重载模块依赖项

在 Python 中，当你输入 `import some_lib` 时，`some_lib` 中的代码会被执行，其中定义的所有变量、函数和导入都会存储在新创建的 `some_lib` 模块命名空间中。下次你输入 `import some_lib` 时，你将获得对现有模块命名空间的引用。交互式 IPython 代码开发中潜在的困难出现在，例如，你 `%run` 一个依赖于其他模块的脚本，而你可能已经对这些模块进行了修改。假设我在 *test_script.py* 中有以下代码：

```
import some_lib

x = 5
y = [1, 2, 3, 4]
result = some_lib.get_answer(x, y)
```

如果你执行 `%run test_script.py`，然后修改了 `some_lib.py`，那么下次你执行 `%run test_script.py` 时，你仍然会得到 `some_lib.py` 的*旧版本*，因为 Python 的“一次加载”模块系统。这种行为与一些其他数据分析环境（如 MATLAB）不同，后者会自动传播代码更改。¹ 为了应对这种情况，你有几个选择。第一种方法是使用标准库中 `importlib` 模块的 `reload` 函数：

```
import some_lib
import importlib

importlib.reload(some_lib)
```

这保证了每次运行 `test_script.py` 时，你都会获得 `some_lib.py` 的全新副本。显然，如果依赖关系更深，在各处插入 `reload` 的用法可能会有点棘手。对于这个问题，IPython 有一个特殊的 `dreload` 函数（*不是*魔术函数），用于“深度”（递归）重载模块。如果我运行 `some_lib.py` 然后输入 `dreload(some_lib)`，它将尝试重新加载 `some_lib` 及其所有依赖项。不幸的是，这并非在所有情况下都有效，但当它有效时，它比必须重启 IPython 要好。

### 代码设计技巧

这里没有简单的秘诀，但以下是一些我在自己的工作中发现有效的高级原则。

### 保持相关对象和数据存活

看到为命令行编写的程序具有大致如下的结构并不罕见：

```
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

你看出如果我们在 IPython 中运行这个程序可能会出什么问题了吗？程序运行完毕后，`main` 函数中定义的结果或对象在 IPython shell 中将无法访问。更好的方法是让 `main` 中的代码直接在模块的全局命名空间中执行（或者在 `if __name__ == '__main__':` 块中，如果你希望模块也可以被导入）。这样，当你 `%run` 代码时，你将能够查看 `main` 中定义的所有变量。这等同于在 Jupyter notebook 的单元格中定义顶级变量。

### 扁平优于嵌套

深度嵌套的代码让我想到洋葱的许多层。在测试或调试函数时，你必须剥开多少层洋葱才能到达感兴趣的代码？“扁平优于嵌套”是 Python 之禅的一部分，它也普遍适用于为交互式使用而开发的代码。使函数和类尽可能解耦和模块化，可以使它们更容易测试（如果你正在编写单元测试）、调试和交互式使用。

### 克服对较长文件的恐惧

如果你来自 Java（或其他类似语言）背景，你可能被告知要保持文件简短。在许多语言中，这是合理的建议；过长通常是一个糟糕的“代码异味”，表明可能需要重构或重组。然而，在使用 IPython 开发代码时，处理 10 个虽小但相互关联的文件（每个文件，比如说，少于 100 行）通常比处理两三个较长的文件更让你头疼。更少的文件意味着需要重载的模块更少，编辑时在文件间跳转也更少。我发现维护较大的模块，每个模块都具有高度的*内部*内聚性（代码都与解决同类问题相关），要实用得多，也更符合 Python 风格。当然，在迭代出解决方案后，有时将较大的文件重构为较小的文件是有意义的。

显然，我不支持将这个论点推向极端，即把所有代码都放在一个巨大的文件中。为大型代码库找到合理且直观的模块和包结构通常需要一些工作，但在团队中尤其重要。每个模块应该内部内聚，并且应该尽可能明显地找到负责每个功能领域的函数和类。

## B.5 高级 IPython 功能

充分利用 IPython 系统可能会让你以稍微不同的方式编写代码，或者深入研究配置。

### 使你自己的类对 IPython 友好

IPython 会尽力显示你检查的任何对象的控制台友好字符串表示。对于许多对象，如字典、列表和元组，使用内置的 `pprint` 模块进行漂亮的格式化。然而，在用户定义的类中，你必须自己生成所需的字符串输出。假设我们有以下小类：

```
class Message:
    def __init__(self, msg):
        self.msg = msg
```

如果你这样写了，你会失望地发现你的类的默认输出并不太好：

```
In [576]: x = Message('I have a secret')

In [577]: x
Out[577]: <__main__.Message instance at 0x60ebbd8>
```

IPython 获取由 `__repr__` 魔术方法返回的字符串（通过执行 `output = repr(obj)`）并将其打印到控制台。因此，我们可以为前面的类添加一个简单的 `__repr__` 方法，以获得更有用的输出：

```python
class Message:
    def __init__(self, msg):
        self.msg = msg

    def __repr__(self):
        return 'Message: %s' % self.msg

In [579]: x = Message('I have a secret')

In [580]: x
Out[580]: Message: I have a secret
```

### 配置文件与配置

IPython 和 Jupyter 环境的外观（颜色、提示符、行间距等）和行为的大多数方面都可以通过一个广泛的配置系统进行配置。以下是一些你可以通过配置完成的事情：

-   更改配色方案
-   更改输入和输出提示符的外观，或移除 `Out` 之后和下一个 `In` 提示符之前的空行
-   执行任意的 Python 语句列表（例如，你经常使用的导入语句或任何你希望每次启动 IPython 时发生的事情）
-   启用始终开启的 IPython 扩展，例如 `line_profiler` 中的 `%lprun` 魔术命令
-   启用 Jupyter 扩展
-   定义你自己的魔术命令或系统别名

IPython shell 的配置在特殊的 *ipython_config.py* 文件中指定，这些文件通常位于用户主目录的 *.ipython/* 目录中。配置基于特定的 *配置文件* 进行。当你正常启动 IPython 时，默认会加载存储在 *profile_default* 目录中的 *默认配置文件*。因此，在我的 Linux 操作系统上，我的默认 IPython 配置文件的完整路径是：

```
/home/wesm/.ipython/profile_default/ipython_config.py
```

要在你的系统上初始化此文件，请在终端中运行：

```
ipython profile create default
```

我将省略此文件内容的完整细节。幸运的是，它有注释描述每个配置选项的用途，因此我将留给读者去尝试和自定义。另一个有用的功能是，可以拥有 *多个配置文件*。假设你想为一个特定的应用程序或项目定制一个替代的 IPython 配置。创建一个新的配置文件需要输入以下内容：

```
ipython profile create secret_project
```

完成此操作后，编辑新创建的 *profile_secret_project* 目录中的配置文件，然后像这样启动 IPython：

```
$ ipython --profile=secret_project
Python 3.8.0 | packaged by conda-forge | (default, Nov 22 2019, 19:11:19)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.22.0 -- An enhanced Interactive Python. Type '?' for help.

IPython profile: secret_project
```

一如既往，在线 IPython 文档是了解更多关于配置文件和配置的绝佳资源。

Jupyter 的配置工作方式略有不同，因为你可以将其笔记本用于 Python 以外的语言。要创建一个类似的 Jupyter 配置文件，请运行：

```
jupyter notebook --generate-config
```

这会将一个默认配置文件写入你主目录中的 `.jupyter/jupyter_notebook_config.py` 目录。根据你的需要编辑此文件后，你可以将其重命名为不同的文件，例如：

```
$ mv ~/.jupyter/jupyter_notebook_config.py
~/.jupyter/my_custom_config.py
```

启动 Jupyter 时，你可以添加 `--config` 参数：

```
jupyter notebook --config=~/.jupyter/my_custom_config.py
```

## B.6 结论

当你学习本书中的代码示例并提升你的 Python 编程技能时，我鼓励你继续了解 IPython 和 Jupyter 生态系统。由于这些项目旨在提高用户生产力，你可能会发现一些工具，使你能够比单独使用 Python 语言及其计算库更轻松地完成工作。

你还可以在 [nbviewer 网站](https://nbviewer.jupyter.org/) 上找到大量有趣的 Jupyter 笔记本。

1 由于模块或包可能在特定程序的许多不同地方被导入，Python 会在第一次导入时缓存模块的代码，而不是每次执行模块中的代码。否则，模块化和良好的代码组织可能会导致应用程序效率低下。

# 索引

## 符号

! （感叹号），Shell 命令和别名

!= 运算符，二元运算符和比较，布尔索引，通用函数：快速逐元素数组函数

# （井号），注释

% （百分号），关于魔术命令，基本性能分析：%prun 和 %run -p

%matplotlib 魔术函数，matplotlib API 简介

& 运算符，二元运算符和比较，集合，集合，布尔索引

&= 运算符，集合

() （括号），函数和对象方法调用，元组

* （星号），自省

* 运算符，二元运算符和比较

** 运算符，二元运算符和比较

+ 运算符，二元运算符和比较，元组，连接和组合列表

- 运算符，二元运算符和比较，集合

-= 运算符，集合

. （点），Tab 补全

/ 运算符，二元运算符和比较

// 运算符，二元运算符和比较，数值类型

: （冒号），缩进，而非花括号

; （分号），缩进，而非花括号

< 运算符，二元运算符和比较，通用函数：快速逐元素数组函数

<= 运算符，二元运算符和比较，通用函数：快速逐元素数组函数

== 运算符，二元运算符和比较，通用函数：快速逐元素数组函数

> 运算符，二元运算符和比较，通用函数：快速逐元素数组函数

>= 运算符，二元运算符和比较，通用函数：快速逐元素数组函数

>>> 提示符，Python 解释器

? （问号），自省

@ 符号，线性代数

[] （方括号），元组，列表

\ （反斜杠），字符串，正则表达式

^ 运算符，二元运算符和比较，集合

^= 运算符，集合

_ （下划线），Tab 补全，解包元组，NumPy dtype 层次结构，输入和输出变量

{} （花括号），字典，集合

| 运算符，二元运算符和比较，集合，布尔索引

|= 运算符，集合

~ 运算符，布尔索引

## A

%a 日期时间格式，字符串和日期时间之间的转换

%A 日期时间格式，字符串和日期时间之间的转换

a(rgs) 调试器命令，交互式调试器

abs 函数，通用函数：快速逐元素数组函数，示例：随机游走

accumulate 方法，ufunc 实例方法

累加，汇总和计算描述性统计

add 二元函数，通用函数：快速逐元素数组函数

add 方法，集合，带填充值的算术方法

add_categories 方法，分类方法

add_constant 函数，估计线性模型

add_patch 方法，在子图上注释和绘图

add_subplot 方法，图形和子图

aggfunc 方法，透视表和交叉表

aggregate (agg) 方法，数据聚合，分组转换和“展开”的 GroupBy

聚合（归约），数学和统计方法

%%alias 魔术函数，与操作系统交互-Shell 命令和别名

all 方法，布尔数组方法，数据聚合，ufinc 实例方法

Altair 工具，其他 Python 可视化工具

and 关键字，Tab 补全，布尔值，布尔索引

annotate 函数，在子图上注释和绘图

在 matplotlib 中注释，在子图上注释和绘图

匿名（lambda）函数，匿名（lambda）函数

any 内置函数，Tab 补全

any 方法，布尔数组方法，同时模拟多个随机游走，检测和过滤异常值，数据聚合

Apache ORC 二进制文件格式，以文本格式读写数据

Apache Parquet 二进制文件格式，以文本格式读写数据

Apache Parquet 格式，使用 HDF5 格式

API，pandas 与之交互，与 Web API 交互

append 方法，添加和删除元素，索引对象

文件的追加模式，文件和操作系统

apply 方法，函数应用和映射，唯一值、值计数和成员资格，Apply：通用的 split-apply-combine-示例：分组线性回归，分组转换和“展开”的 GroupBy

applymap 方法，函数应用和映射

arange 函数，导入约定，创建 ndarray

arccos 函数，通用函数：快速逐元素数组函数

arccosh 函数，通用函数：快速逐元素数组函数

arcsin 函数，通用函数：快速逐元素数组函数

arcsinh 函数，通用函数：快速逐元素数组函数

arctan 函数，通用函数：快速逐元素数组函数

arctanh 函数，通用函数：快速逐元素数组函数

argmax 方法，数学与统计方法，示例：随机游走，汇总与计算描述性统计

argmin 方法，数学与统计方法，汇总与计算描述性统计

argpartition 方法，部分排序数组

argsort 方法，间接排序：argsort 和 lexsort，部分排序数组

算术运算

-   DataFrame 与 Series 之间，DataFrame 与 Series 之间的运算
-   具有不同索引的对象之间，算术运算与数据对齐
-   在日期和时间段上，时间段与时间段算术运算-从数组创建 PeriodIndex
-   使用填充值，使用填充值的算术方法
-   与 NumPy 数组，与 NumPy 数组的算术运算

array 函数，创建 ndarray，创建 ndarray

数组（参见 ndarray 对象）

arrow 函数，注释与在子图上绘图

as 关键字，导入

asarray 函数，创建 ndarray

asfreq 方法，时间段频率转换，上采样与插值

assign 方法，方法链技术

关联数组（参见字典）

星号 (*)，自省

astype 方法，ndarray 的数据类型

as_ordered 方法，pandas 中的分类类型，分类方法

as_unordered 方法，分类方法

属性

-   数据类型的，结构化与记录数组
-   DataFrame 数据结构中的，DataFrame
-   隐藏的，Tab 补全
-   ndarray 的，创建 ndarray，重塑数组，跨其他轴广播，连续内存的重要性
-   Python 中的，属性与方法，相关性与协方差
-   Series 数据结构中的，Series

自动魔术功能，关于魔术命令

%automagic 魔术函数，关于魔术命令

average 方法，排序与排名

轴

-   跨轴广播，跨其他轴广播
-   沿轴连接，合并与连接数据集，沿轴连接-沿轴连接
-   重命名轴索引，重命名轴索引
-   选择具有重复标签的索引，具有重复标签的轴索引
-   在数组中交换，转置数组与交换轴

AxesSubplot 对象，图形与子图，刻度、标签和图例

axis 方法，汇总与计算描述性统计

## B

%b 日期时间格式，字符串与日期时间之间的转换

%B 日期时间格式，字符串与日期时间之间的转换

b(reak) 调试器命令，交互式调试器

反斜杠 (\)，字符串，正则表达式

感叹号 (!)，Shell 命令与别名

bar 方法，条形图

条形图，条形图-条形图

barh 方法，条形图

barplot 函数，条形图

基础频率，频率与日期偏移

beta 函数，伪随机数生成

#### 二进制数据格式

-   关于，二进制数据格式
-   文件的二进制模式，文件与操作系统-文件中的字节与 Unicode
-   HDF5 格式，使用 HDF5 格式-使用 HDF5 格式
-   Microsoft Excel 文件，读取 Microsoft Excel 文件-读取 Microsoft Excel 文件

二进制移动窗口函数，二进制移动窗口函数

Python 中的二元运算符与比较，二元运算符与比较，集合

列表的二分查找，二分查找与维护有序列表

二元通用函数，通用函数：快速逐元素数组函数，通用函数：快速逐元素数组函数

绑定，定义，变量与参数传递

分箱连续数据，离散化与分箱

二项分布函数，伪随机数生成

bisect 模块，二分查找与维护有序列表

Bitly 数据集示例，1.来自 Bitly 的 USA.gov 数据-使用 pandas 计算时区

Bokeh 工具，其他 Python 可视化工具

%bookmark 魔术函数，与操作系统交互，目录书签系统

在 IPython 中书签目录，目录书签系统

bool 数据类型，标量类型，布尔值，ndarray 的数据类型

bool 函数，类型转换

布尔数组，布尔数组的方法

布尔索引，布尔索引-布尔索引

花括号 {}，字典，集合

break 关键字，for 循环

广播，ndarray 与，与 NumPy 数组的算术运算，重复元素：tile 和 repeat，广播-通过广播设置数组值

分位数与分箱分析，分位数与分箱分析

build_design_matrices 函数，Patsy 公式中的数据转换

builtins 模块，Patsy 公式中的数据转换

bytes 数据类型，标量类型，字节与 Unicode

## C

%C 日期时间格式，字符串与日期时间之间的转换

C 顺序（行优先顺序），C 与 Fortran 顺序，连续内存的重要性

c(ontinue) 调试器命令，交互式调试器

calendar 模块，日期与时间数据类型和工具

笛卡尔积，itertools 模块，数据库风格的 DataFrame 连接

casefold 方法，字符串对象方法

cat 方法，pandas 中的向量化字符串函数

#### 分类数据

-   基本概述，分类数据-为建模创建虚拟变量
-   分面网格与，分面网格与分类数据
-   Patsy 库与，分类数据与 Patsy-分类数据与 Patsy

Categorical 对象，离散化与分箱，分位数与分箱分析，分类数据-为建模创建虚拟变量

catplot 内置函数，分面网格与分类数据

%cd 魔术函数，与操作系统交互，目录书签系统

ceil 函数，通用函数：快速逐元素数组函数

center 方法，pandas 中的向量化字符串函数

方法链，方法链技术-pipe 方法

chisquare 函数，伪随机数生成

clear 方法，集合

剪贴板，从剪贴板执行代码，从剪贴板执行代码

close 方法，文件与操作系统，文件与操作系统

closed 属性，文件与操作系统

!cmd 命令，与操作系统交互

collections 模块，默认值

冒号 (:)，缩进，而非花括号

matplotlib 中的颜色选择，颜色、标记和线条样式

列优先顺序（Fortran 顺序），C 与 Fortran 顺序，连续内存的重要性

columns 方法，透视表与交叉表

column_stack 函数，连接与拆分数组

combinations 函数，itertools 模块

combine_first 方法，合并与连接数据集，合并重叠数据

合并数据（参见合并数据）

### 命令历史

-   输入与输出变量，输入与输出变量
-   重用，搜索与重用命令历史
-   搜索，搜索与重用命令历史
-   在 IPython 中使用，使用命令历史-输入与输出变量

### 命令

-   调试器，交互式调试器
-   魔术函数，关于魔术命令-关于魔术命令
-   更新包，安装必要的包

Python 中的注释，注释

compile 方法，正则表达式

complex128 数据类型，ndarray 的数据类型

complex256 数据类型，ndarray 的数据类型

complex64 数据类型，ndarray 的数据类型

concat 函数，合并与连接数据集，按索引合并，沿轴连接-沿轴连接，逐列与多函数应用

concatenate 函数，沿轴连接，连接与拆分数组

### 连接

-   沿轴，合并与连接数据集，沿轴连接-沿轴连接
-   列表，连接与合并列表
-   字符串，字符串

conda update 命令，安装必要的包

条件逻辑作为数组操作，将条件逻辑表示为数组操作

IPython 的配置，配置文件与配置-配置文件与配置

配置 matplotlib，matplotlib 配置

contains 方法，pandas 中的向量化字符串函数

连续内存，连续内存的重要性-连续内存的重要性

continue 关键字，for 循环

继续教育，继续你的教育

Python 中的控制流，控制流-三元表达式

协调世界时 (UTC)，时区处理

copy 方法，基本索引与切片，DataFrame

copysign 函数，通用函数：快速逐元素数组函数

corr 聚合函数，二进制移动窗口函数

corr 方法，相关性与协方差

相关性，相关性与协方差-相关性与协方差，示例：分组加权平均与相关性

corrwith 方法，相关性与协方差

cos 函数，通用函数：快速逐元素数组函数

cosh 函数，通用函数：快速逐元素数组函数

count 方法，字符串，元组方法，汇总与计算描述性统计，字符串对象方法-字符串对象方法，pandas 中的向量化字符串函数，数据聚合

cov 方法，相关性与协方差

协方差，相关性与协方差-相关性与协方差

%cpaste 魔术函数，从剪贴板执行代码，关于魔术命令

cProfile 模块，基本性能分析：%prun 和 %run -p-基本性能分析：%prun 和 %run -p

交叉制表，交叉制表：crosstab

crosstab 函数，交叉制表：crosstab

cross_val_score 函数，scikit-learn 简介

CSV 文件，读取和写入文本格式数据，将数据写入文本格式-使用分隔符格式

csv 模块，使用分隔符格式

Ctrl-A 键盘快捷键，终端键盘快捷键

Ctrl-B 键盘快捷键，终端键盘快捷键

Ctrl-C 键盘快捷键，中断运行的代码，终端键盘快捷键

Ctrl-D 键盘快捷键，Python 解释器

Ctrl-E 键盘快捷键，终端键盘快捷键

Ctrl-F 键盘快捷键，终端键盘快捷键

Ctrl-K 键盘快捷键，终端键盘快捷键

Ctrl-L 键盘快捷键，终端键盘快捷键

Ctrl-N 键盘快捷键，终端键盘快捷键，搜索和重用命令历史

Ctrl-P 键盘快捷键，终端键盘快捷键，搜索和重用命令历史

Ctrl-R 键盘快捷键，终端键盘快捷键，搜索和重用命令历史

Ctrl-Shift-V 键盘快捷键，终端键盘快捷键

Ctrl-U 键盘快捷键，终端键盘快捷键

cummax 方法，汇总与计算描述性统计，数据聚合

cummin 方法，汇总与计算描述性统计，数据聚合

cumprod 方法，数学与统计方法，汇总与计算描述性统计，数据聚合

cumsum 方法，数学与统计方法，汇总与计算描述性统计，数据聚合，ufunc 实例方法

花括号 {}，字典，集合

柯里化，柯里化：部分参数应用

cut 函数，离散化和分箱，分位数和分桶分析

c_ 对象，堆叠辅助工具：r_ 和 c_

## D

%d 日期时间格式，日期和时间，字符串和日期时间之间的转换

%D 日期时间格式，日期和时间，字符串和日期时间之间的转换

d(own) 调试器命令，交互式调试器

### 数据聚合

- 关于，数据聚合
- 按列，按列和多函数应用-按列和多函数应用
- 多函数应用，按列和多函数应用-按列和多函数应用
- 返回无行索引的数据，返回无行索引的聚合数据

数据对齐，pandas 库与，算术运算与数据对齐-DataFrame 和 Series 之间的运算

### 使用 Python 进行数据分析

- 关于，为什么选择 Python 进行数据分析？，Python 语言基础、IPython 和 Jupyter Notebooks-Python 语言基础、IPython 和 Jupyter Notebooks
- 胶水代码，Python 作为胶水语言
- MovieLens 1M 数据集示例，MovieLens 1M 数据集-衡量评分分歧
- 需要考虑的限制，为什么不用 Python？
- “两种语言”问题，解决“两种语言”问题
- 美国婴儿姓名数据集示例，1880–2010 年美国婴儿姓名-变成女孩名字的男孩名字（反之亦然）
- 美国联邦选举委员会数据库示例，2012 年联邦选举委员会数据库-按州统计的捐款数据
- 来自 Bitly 的 USA.gov 数据示例，1.来自 Bitly 的 USA.gov 数据-使用 pandas 统计时区
- USDA 食品数据库示例，USDA 食品数据库-USDA 食品数据库

数据清洗和准备（参见数据整理）

数据加载（参见读取数据）

数据操作（参见数据整理）

### 数据选择

- 对于具有重复标签的轴索引，具有重复标签的轴索引
- 在 pandas 库中，索引、选择和过滤-使用 loc 和 iloc 在 DataFrame 上进行选择
- 时间序列数据，索引、选择、子集化

### 数据结构

- 关于，数据结构和序列
- 字典推导式，列表、集合和字典推导式
- 字典，字典-有效的字典键类型
- 列表推导式，列表、集合和字典推导式-嵌套列表推导式
- 列表，列表-切片
- 用于 pandas 库，pandas 数据结构简介-索引对象
- 集合推导式，列表、集合和字典推导式
- 集合，集合-集合
- 元组，元组-元组方法

数据转换（参见转换数据）

### 数据类型

- 属性，结构化和记录数组
- 用于日期和时间数据，日期和时间数据类型与工具
- 定义，ndarray 的数据类型，ndarray 对象内部
- 用于 ndarray，ndarray 的数据类型-ndarray 的数据类型
- 嵌套，嵌套数据类型和多维字段
- NumPy 层次结构，NumPy dtype 层次结构
- 父类，NumPy dtype 层次结构
- 在 Python 中，标量类型-日期和时间

### 数据整理

- 合并和连接数据集，合并和连接数据集-合并重叠数据
- 处理缺失数据，处理缺失数据-填充缺失数据
- 层次化索引，层次化索引-使用 DataFrame 的列进行索引，使用层次化索引重塑
- 数据透视，将“长”格式透视为“宽”格式-将“宽”格式透视为“长”格式
- 重塑数据，使用层次化索引重塑
- 字符串操作，字符串操作-pandas 中的向量化字符串函数
- 转换数据，数据转换-计算指示器/哑变量
- 使用分隔符格式，使用分隔符格式-使用分隔符格式

### 数据库

- DataFrame 连接，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接
- pandas 与数据库交互，与数据库交互
- 在数据库中存储数据，将“长”格式透视为“宽”格式

### DataFrame 数据结构

- 关于，pandas，DataFrame-DataFrame，嵌套数据类型和多维字段
- 数据库风格连接，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接
- 使用列进行索引，使用 DataFrame 的列进行索引
- JSON 数据与，JSON 数据
- Series 与 DataFrame 之间的运算，DataFrame 和 Series 之间的运算
- 可选函数参数，读取和写入文本格式数据
- plot 方法参数，线图
- 可能的数据输入，DataFrame
- 数据排名，排序和排名
- 排序注意事项，排序和排名
- 汇总统计方法，相关性与协方差

DataOffset 对象，使用时区感知时间戳对象的运算

### 数据集

- 合并和连接，合并和连接数据集-合并重叠数据
- MovieLens 1M 示例，MovieLens 1M 数据集-衡量评分分歧
- 美国婴儿姓名示例，1880–2010 年美国婴儿姓名-变成女孩名字的男孩名字（反之亦然）
- 美国联邦选举委员会数据库示例，2012 年联邦选举委员会数据库-按州统计的捐款数据
- 来自 Bitly 的 USA.gov 数据示例，1.来自 Bitly 的 USA.gov 数据-使用 pandas 统计时区
- USDA 食品数据库示例，USDA 食品数据库-USDA 食品数据库

date 数据类型，日期和时间，日期和时间数据类型与工具

日期偏移量，频率和日期偏移量，使用偏移量移动日期-使用偏移量移动日期

日期范围，生成，生成日期范围-生成日期范围

### 日期和时间

- 关于，日期和时间
- 字符串和日期时间之间的转换，字符串和日期时间之间的转换-字符串和日期时间之间的转换
- 数据类型和工具，日期和时间数据类型与工具
- 格式规范，字符串和日期时间之间的转换，字符串和日期时间之间的转换
- 生成日期范围，生成日期范围-生成日期范围
- 时期运算与，时期和时期运算-从数组创建 PeriodIndex

### datetime 数据类型

- 关于，日期和时间，日期和时间数据类型与工具-日期和时间数据类型与工具
- 字符串和日期时间之间的转换，字符串和日期时间之间的转换-字符串和日期时间之间的转换
- 格式规范，字符串和日期时间之间的转换

datetime 模块，日期和时间，日期和时间数据类型与工具

datetime64 数据类型，时间序列基础

DatetimeIndex 类，时间序列基础，生成日期范围，时区本地化和转换

dateutil 包，字符串和日期时间之间的转换

date_range 函数，生成日期范围-生成日期范围

夏令时 (DST)，时区处理

debug 函数，使用调试器的其他方式

%debug 魔术函数，IPython 中的异常，交互式调试器

调试器，IPython，交互式调试器-其他利用调试器的方法
解码方法，字节与Unicode
def关键字，函数，匿名（Lambda）函数
字典的默认值，默认值
defaultdict类，默认值
del关键字，dict，DataFrame
del方法，DataFrame
delete方法，索引对象
分隔格式，处理分隔格式，处理分隔格式-处理分隔格式
dense方法，排序与排名
密度图，直方图与密度图-直方图与密度图
deque（双端队列），添加与移除元素
describe方法，汇总与计算描述性统计，数据聚合
设计矩阵，使用Patsy创建模型描述
det函数，线性代数
IPython的开发工具（参见IPython的软件开发工具）
%dhist魔法函数，与操作系统交互
diag函数，线性代数
Dialect类，处理分隔格式
字典推导式，列表、集合与字典推导式
dict函数，从序列创建字典
字典编码表示，背景与动机
字典（数据结构）
    关于，dict
    从序列创建，从序列创建字典
    DataFrame数据结构作为，DataFrame
    默认值，默认值
    分组使用，使用字典和Series分组
    Series数据结构作为，Series
    有效的键类型，有效的字典键类型
diff方法，汇总与计算描述性统计
difference方法，set，索引对象
difference_update方法，set
维度表，背景与动机
目录，在IPython中书签，目录书签系统
%dirs魔法函数，与操作系统交互
离散化，离散化与分箱
div方法，带填充值的算术方法
divide函数，通用函数：快速逐元素数组函数
divmod函数，通用函数：快速逐元素数组函数
dmatrices函数，使用Patsy创建模型描述
dnorm函数，估计线性模型
dot函数，转置数组与交换轴，线性代数-线性代数
降采样，重采样与频率转换，降采样-开高低收（OHLC）重采样
dreload函数，重新加载模块依赖
drop方法，索引对象，从轴上删除条目
dropna方法，处理缺失数据-过滤缺失数据，示例：使用组特定值填充缺失值，透视表与交叉表
drop_duplicates方法，删除重复项
DST（夏令时），时区处理
dstack函数，连接与拆分数组
dtype（参见数据类型）
dtype属性，NumPy ndarray：多维数组对象，ndarray的数据类型
鸭子类型，鸭子类型
虚拟变量，计算指示器/虚拟变量-计算指示器/虚拟变量，为建模创建虚拟变量，pandas与模型代码之间的接口，分类数据与Patsy
dumps函数，JSON数据
重复数据
- 具有重复标签的轴索引，具有重复标签的轴索引
- 删除，删除重复项
- 具有重复索引的时间序列，具有重复索引的时间序列
duplicated方法，删除重复项
Python中的动态引用，动态引用，强类型

## E

编辑-编译-运行工作流，IPython与Jupyter
教育，继续，继续你的教育
eig函数，线性代数
elif语句，if、elif和else
else语句，if、elif和else
empty函数，创建ndarray-创建ndarray
空命名空间，%run命令
empty_like函数，创建ndarray
encode方法，字节与Unicode
行尾（EOL）标记，文件与操作系统
endswith方法，字符串对象方法，pandas中的向量化字符串函数
enumerate函数，enumerate
%env魔法函数，与操作系统交互
EOL（行尾）标记，文件与操作系统
equal函数，通用函数：快速逐元素数组函数
Python中的错误处理，错误与异常处理-IPython中的异常
转义字符，字符串
ewm函数，指数加权函数
Excel文件（Microsoft），读取Microsoft Excel文件-读取Microsoft Excel文件
ExcelFile类，读取Microsoft Excel文件
Python中的异常处理，错误与异常处理-IPython中的异常
感叹号（!），Shell命令与别名
执行-探索工作流，IPython与Jupyter
exit命令，Python解释器
exp函数，通用函数：快速逐元素数组函数
expanding函数，移动窗口函数
指数加权函数，指数加权函数
extend方法，连接与组合列表
extract方法，pandas中的向量化字符串函数
eye函数，创建ndarray

## F

%F日期时间格式，日期与时间，字符串与日期时间之间的转换
%f日期时间格式，字符串与日期时间之间的转换
fabs函数，通用函数：快速逐元素数组函数
分面网格，分面网格与分类数据
FacetGrid类，分面网格与分类数据
花式索引，花式索引，花式索引等效方法：take和put
FDIC银行倒闭名单，XML与HTML：网页抓取
Feather二进制文件格式，以文本格式读写数据
特征工程，pandas与模型代码之间的接口
联邦选举委员会数据库示例，2012年联邦选举委员会数据库-按州统计的捐款
Figure对象，图形与子图
文件管理
    二进制数据格式，二进制数据格式-读取Microsoft Excel文件
    常用文件方法，文件与操作系统
    设计技巧，克服对较长文件的恐惧
    数组的文件输入与输出，数组的文件输入与输出
    JSON数据，JSON数据-JSON数据
    内存映射文件，内存映射文件
    打开文件，文件与操作系统
    Python文件模式，文件与操作系统
    以文本格式读写数据，以文本格式读写数据-将数据写入文本格式
    将图形保存到文件，将图形保存到文件
    网页抓取，XML与HTML：网页抓取-使用lxml.objectify解析XML
    处理分隔格式，处理分隔格式-处理分隔格式
数据填充
    带填充值的算术方法，带填充值的算术方法
    填充缺失数据，填充缺失数据-填充缺失数据，替换值
    使用组特定值，示例：使用组特定值填充缺失值
fillna方法，处理缺失数据，填充缺失数据-填充缺失数据，替换值，示例：使用组特定值填充缺失值，上采样与插值
fill_value方法，透视表与交叉表
过滤
    缺失数据，过滤缺失数据
    异常值，检测与过滤异常值
    在pandas库中，索引、选择与过滤-使用loc和iloc选择DataFrame
find方法，字符串对象方法-字符串对象方法
findall方法，正则表达式，正则表达式，pandas中的向量化字符串函数
finditer方法，正则表达式
first方法，排序与排名，数据聚合
fit方法，估计线性模型，scikit-learn简介
固定频率，时间序列
flags属性，连续内存的重要性
flatten方法，重塑数组
float数据类型，标量类型，类型转换
float函数，类型转换
float128数据类型，ndarray的数据类型
float16数据类型，ndarray的数据类型
float32数据类型，ndarray的数据类型
float64数据类型，ndarray的数据类型
floor函数，通用函数：快速逐元素数组函数
floordiv方法，带填充值的算术方法
floor_divide函数，通用函数：快速逐元素数组函数
Python中的流程控制，控制流-三元表达式
flush方法，文件与操作系统，内存映射文件
fmax函数，通用函数：快速逐元素数组函数
fmin函数，通用函数：快速逐元素数组函数
for循环，for循环，嵌套列表推导式
format方法，字符串
格式化
    日期与时间，字符串与日期时间之间的转换，字符串与日期时间之间的转换
    字符串，字符串
Fortran顺序（列优先顺序），C与Fortran顺序，连续内存的重要性
频率

### 基础、频率与日期偏移

时间序列基础，生成日期范围

在日期范围、频率与移位、重采样与频率转换之间转换-使用周期进行重采样

日期偏移与，频率与日期偏移

固定，时间序列

周期转换，周期频率转换

季度周期频率，季度周期频率

fromfile函数，为何使用结构化数组？

frompyfunc函数，在Python中编写新的ufunc

from_codes方法，pandas中的分类类型

full函数，创建ndarray

full_like函数，创建ndarray

函数，函数

（另请参阅通用函数）

关于，函数

访问变量，命名空间、作用域与局部函数

匿名，匿名（Lambda）函数

柯里化，柯里化：部分参数应用

错误与异常处理，错误与异常处理

指数加权，指数加权函数

生成器与，生成器-IPython中的异常

使用函数进行分组，使用函数进行分组

lambda，匿名（Lambda）函数

魔术，关于魔术命令-关于魔术命令

命名空间与，命名空间、作用域与局部函数

对象自省，自省

作为对象，函数是对象-函数是对象

部分参数应用，柯里化：部分参数应用

逐行性能分析，逐行性能分析函数-逐行性能分析函数

在Python中，函数与对象方法调用

返回多个值，返回多个值

序列，内置序列函数-reversed

使用函数转换数据，使用函数或映射转换数据

类型推断，读写文本格式数据

使用Numba编写快速NumPy函数，使用Numba编写快速NumPy函数-使用Numba创建自定义numpy.ufunc对象

functools模块，柯里化：部分参数应用

## G

gamma函数，伪随机数生成

生成器

关于，生成器

生成器表达式，生成器表达式

itertools模块与，itertools模块

get方法，默认值，pandas中的向量化字符串函数

GET请求（HTTP），与Web API交互

getattr函数，属性与方法

getroot方法，使用lxml.objectify解析XML

get_chunk方法，分块读取文本文件

get_dummies函数，计算指示变量/虚拟变量，为建模创建虚拟变量，在pandas与模型代码之间接口

get_indexer方法，唯一值、值计数与成员资格，唯一值、值计数与成员资格

get_value方法，使用loc和iloc选择DataFrame

GIL（全局解释器锁），为何不用Python？

global关键字，命名空间、作用域与局部函数

代码粘合剂，Python作为，Python作为粘合剂

greater函数，通用函数：快速逐元素数组函数

greater_equal函数，通用函数：快速逐元素数组函数

格林威治标准时间，时区处理

组键，抑制，抑制组键

组操作

关于，数据聚合与分组操作，高级GroupBy用法

交叉制表，交叉制表：crosstab

数据聚合，数据聚合-返回不带行索引的聚合数据

GroupBy机制，如何思考分组操作-按索引级别分组

数据透视表，数据聚合与分组操作，数据透视表与交叉制表-交叉制表：crosstab

拆分-应用-合并，如何思考分组操作，应用：通用的拆分-应用-合并-示例：组内线性回归

展开的，组转换与“展开的”GroupBy

组加权平均，示例：组加权平均与相关性

groupby函数，itertools模块

groupby方法，分类计算，numpy.searchsorted：在有序数组中查找元素

### GroupBy对象

- 关于，如何思考分组操作-如何思考分组操作
- 按索引级别分组，按索引级别分组
- 使用字典分组，使用字典和Series分组
- 使用函数分组，使用函数分组
- 使用Series分组，使用字典和Series分组
- 遍历组，遍历组
- 优化方法，数据聚合

选择列，选择列或列子集

选择列子集，选择列或列子集

Grouper对象，分组时间重采样

groups方法，正则表达式

## H

%H日期时间格式，日期与时间，字符串与日期时间之间的转换

h(elp)调试器命令，交互式调试器

hasattr函数，属性与方法

hash函数，有效的字典键类型

哈希映射（参见字典）

哈希标记（#），注释

可哈希性，有效的字典键类型

HDF5（层次数据格式5），使用HDF5格式-使用HDF5格式，HDF5与其他数组存储选项

HDFStore类，使用HDF5格式

head方法，DataFrame

heapsort方法，替代排序算法

层次数据格式（HDF5），HDF5与其他数组存储选项

层次索引

关于，层次索引-层次索引

使用DataFrame列，使用DataFrame列进行索引

在pandas中，读写文本格式数据

重新排序与排序级别，重新排序与排序级别

使用层次索引重塑数据，使用层次索引重塑数据

按级别汇总统计，按级别汇总统计

%hist魔术函数，关于魔术命令

hist方法，直方图与密度图

直方图，直方图与密度图-直方图与密度图

histplot方法，直方图与密度图

hsplit函数，连接与拆分数组

hstack函数，连接与拆分数组

HTML文件，XML与HTML：网页抓取-使用lxml.objectify解析XML

HTTP请求，与Web API交互

Hugunin, Jim，NumPy基础：数组与向量化计算

Hunter, John D.，matplotlib，绘图与可视化

## I

%I日期时间格式，日期与时间，字符串与日期时间之间的转换

identity函数，创建ndarray

IDE（集成开发环境），集成开发环境（IDE）与文本编辑器

idxmax方法，汇总与计算描述性统计

idxmin方法，汇总与计算描述性统计

if语句，if、elif与else

iloc运算符，使用loc和iloc选择DataFrame，置换与随机采样

不可变对象，可变与不可变对象，pandas中的分类类型

导入约定

- 用于matplotlib，matplotlib API简介
- 用于模块，导入约定，导入
- 用于Python，导入约定，导入，NumPy ndarray：多维数组对象

importlib模块，重新加载模块依赖项

imshow函数，基于数组的编程

in关键字，添加与删除元素，字符串对象方法

原地排序，排序，更多关于排序

in1d方法，唯一值与其他集合逻辑，唯一值与其他集合逻辑

Python中的缩进，缩进，而非花括号

index方法，字符串对象方法-字符串对象方法，数据透视表与交叉制表

Index对象，Index对象-Index对象

索引与索引

- 具有重复标签的轴索引，具有重复标签的轴索引
- 布尔索引，布尔索引-布尔索引
- 花式索引，花式索引，花式索引等效方法：take和put

按索引级别分组，按索引级别分组

层次索引，读写文本格式数据，层次索引-使用DataFrame列进行索引，使用层次索引重塑数据

Index对象，Index对象-Index对象

整数索引，整数索引陷阱

按索引合并，按索引合并-按索引合并

用于ndarray，基本索引与切片-使用切片进行索引

用于pandas库，索引、选择与过滤-使用loc和iloc选择DataFrame，具有重复标签的轴索引

重命名轴索引，重命名轴索引

时间序列数据，索引、选择、子集化

具有重复索引的时间序列，具有重复索引的时间序列

时间增量与，时间序列

索引运算符，切片

指示变量，计算指示变量/虚拟变量-计算指示变量/虚拟变量

间接排序，间接排序：argsort与lexsort

内连接类型，数据库风格的DataFrame连接

输入变量，输入与输出变量

insert方法，添加与删除元素，Index对象

insort函数，二分查找与维护有序列表

int数据类型，标量类型，类型转换

### int 函数，类型转换

int16 数据类型，ndarray 的数据类型

int32 数据类型，ndarray 的数据类型

int64 数据类型，ndarray 的数据类型

int8 数据类型，ndarray 的数据类型

整数数组，索引，花式索引，花式索引等效操作：take 和 put

整数索引，整数索引的陷阱

集成开发环境（IDE），集成开发环境（IDE）和文本编辑器

交互式调试器，交互式调试器-利用调试器的其他方式

解释型语言，为什么选择 Python 进行数据分析？，Python 解释器

中断运行中的代码，中断运行中的代码

intersect1d 方法，唯一值及其他集合逻辑

intersection 方法，集合-集合，索引对象

intersection_update 方法，集合

时间间隔，时间序列

inv 函数，线性代数

.ipynb 文件扩展名，运行 Jupyter Notebook

### IPython

- %run 命令及，Python 解释器
- 关于，IPython 和 Jupyter
- 高级功能，IPython 高级功能-配置文件和配置
- 书签目录，目录书签系统
- 代码开发技巧，使用 IPython 进行高效代码开发的技巧-克服对长文件的恐惧
- 命令历史记录，使用命令历史记录-输入和输出变量
- 异常处理，IPython 中的异常
- 从剪贴板执行代码，从剪贴板执行代码
- 图形和子图，图形和子图
- 与操作系统交互，与操作系统交互-目录书签系统
- 键盘快捷键，终端键盘快捷键
- 魔术命令，关于魔术命令-关于魔术命令
- matplotlib 集成，Matplotlib 集成
- 对象自省，自省-自省
- %run 命令，%run 命令-中断运行中的代码
- 运行 Jupyter notebook，运行 Jupyter Notebook-运行 Jupyter Notebook
- 运行 shell，运行 IPython Shell-运行 IPython Shell
- shell 命令，Shell 命令和别名
- 软件开发工具，软件开发工具-逐行分析函数性能
- Tab 补全，Tab 补全-Tab 补全

ipython 命令，运行 IPython Shell-运行 IPython Shell

is 关键字，二元运算符和比较

is not 关键字，二元运算符和比较

isalnum 方法，pandas 中的向量化字符串函数

isalpha 方法，pandas 中的向量化字符串函数

isdecimal 方法，pandas 中的向量化字符串函数

isdigit 方法，pandas 中的向量化字符串函数

isdisjoint 方法，集合

isfinite 函数，通用函数：快速的逐元素数组函数

isin 方法，索引对象，唯一值、值计数和成员资格

isinf 函数，通用函数：快速的逐元素数组函数

isinstance 函数，动态引用，强类型

islower 方法，pandas 中的向量化字符串函数

isna 方法，Series，处理缺失数据

isnan 函数，通用函数：快速的逐元素数组函数

isnumeric 方法，pandas 中的向量化字符串函数

issubdtype 函数，NumPy dtype 层级结构

issubset 方法，集合

issuperset 方法，集合

isupper 方法，pandas 中的向量化字符串函数

is_monotonic 属性，索引对象

is_unique 属性，索引对象，具有重复标签的轴索引，具有重复索引的时间序列

iter 函数，鸭子类型

__iter__ 魔术方法，鸭子类型

迭代器协议，鸭子类型，生成器-itertools 模块

itertools 模块，itertools 模块

## J

%j 日期时间格式，字符串和日期时间之间的转换

jit 函数，使用 Numba 编写快速的 NumPy 函数

join 方法，字符串对象方法-字符串对象方法，pandas 中的向量化字符串函数，基于索引合并

join 操作，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接

JSON（JavaScript 对象表示法），JSON 数据-JSON 数据，1.来自 Bitly 的 USA.gov 数据

json 方法，与 Web API 交互

### Jupyter notebook

- 关于，IPython 和 Jupyter
- %load 魔术函数，%run 命令
- 绘图细节，图形和子图
- 运行，运行 Jupyter Notebook-运行 Jupyter Notebook

jupyter notebook 命令，运行 Jupyter Notebook

## K

KDE（核密度估计）图，直方图和密度图

内核，定义，IPython 和 Jupyter，运行 Jupyter Notebook

键值对，dict

IPython 的键盘快捷键，终端键盘快捷键

KeyboardInterrupt 异常，中断运行中的代码

KeyError 异常，集合

keys 方法，dict

关键字参数，函数和对象方法调用，函数

kurt 方法，汇总和计算描述性统计量

## L

l(ist) 调试器命令，交互式调试器

### 标签

- 具有重复标签的轴索引，具有重复标签的轴索引
- 在 matplotlib 中选择，刻度、标签和图例-设置标题、坐标轴标签、刻度和刻度标签

滞后数据，移动（前移和后移）数据

lambda（匿名）函数，匿名（Lambda）函数

### Python 的语言语义

- 关于，语言语义
- 属性，属性和方法
- 二元运算符和比较，二元运算符和比较，集合
- 注释，注释
- 鸭子类型，鸭子类型
- 函数和对象方法调用，函数和对象方法调用
- 导入约定，导入
- 缩进而非花括号，缩进，而非花括号
- 方法，属性和方法
- 可变和不可变对象，可变和不可变对象
- 对象模型，一切皆对象
- 引用，变量和参数传递-动态引用，强类型
- 强类型语言，动态引用，强类型
- 变量和参数传递，变量和参数传递

last 方法，数据聚合

前移数据，移动（前移和后移）数据

左连接类型，数据库风格的 DataFrame 连接

legend 方法，添加图例

在 matplotlib 中选择图例，颜色、标记和线型-添加图例

len 函数，使用函数进行分组

len 方法，pandas 中的向量化字符串函数

less 函数，通用函数：快速的逐元素数组函数

less_equal 函数，通用函数：快速的逐元素数组函数

level 关键字，按索引层级分组

level 方法，汇总和计算描述性统计量

### 层级

- 按索引层级分组，按索引层级分组
- 排序，重新排序和排序层级
- 按层级汇总统计量，按层级汇总统计量

lexsort 方法，间接排序：argsort 和 lexsort

库（参见具体库）

线图，线图-线图

在 matplotlib 中选择线型，颜色、标记和线型

线性代数，线性代数-线性代数

线性回归，示例：分组线性回归，估计线性模型-估计线性模型

Linux，设置 Python，GNU/Linux

列表推导式，列表、集合和字典推导式-嵌套列表推导式

list 函数，二元运算符和比较，列表

### 列表（数据结构）

- 关于，列表
- 添加和删除元素，添加和删除元素
- 组合，连接和组合列表
- 连接，连接和组合列表
- 维护有序列表，二分查找和维护有序列表
- 切片，切片
- 排序，排序
- 二分查找，二分查找和维护有序列表

ljust 方法，字符串对象方法

load 函数，使用数组进行文件输入和输出，高级数组输入和输出

%load 魔术函数，%run 命令

loads 函数，JSON 数据

loc 运算符，DataFrame，使用 loc 和 iloc 选择 DataFrame，添加图例，pandas 与模型代码之间的接口

本地命名空间，命名空间、作用域和本地函数，pandas 入门

将数据本地化到时区，时区本地化和转换

log 函数，通用函数：快速的逐元素数组函数

log10 函数，通用函数：快速的逐元素数组函数

log1p 函数，通用函数：快速的逐元素数组函数

log2 函数，通用函数：快速的逐元素数组函数

logical_and 函数，通用函数：快速的逐元素数组函数，ufunc 实例方法

### logical_not 函数，通用函数：快速逐元素数组函数

logical_or 函数，通用函数：快速逐元素数组函数，通用函数：快速逐元素数组函数

LogisticRegression 类，scikit-learn 简介

LogisticRegressionCV 类，scikit-learn 简介

长格式，将“长”格式转换为“宽”格式

lower 方法，使用函数或映射转换数据，字符串对象方法，pandas 中的向量化字符串函数

%lprun 魔术函数，逐行分析函数性能

lstrip 方法，字符串对象方法，pandas 中的向量化字符串函数

lstsq 函数，线性代数

lxml 库，XML 和 HTML：网页抓取-使用 lxml.objectify 解析 XML

## M

%m 日期时间格式，日期和时间，字符串与日期时间之间的转换

%M 日期时间格式，日期和时间，字符串与日期时间之间的转换

macOS，在 macOS 上设置 Python，macOS 上的 Miniconda

mad 方法，汇总和计算描述性统计量

魔术函数，关于魔术命令-关于魔术命令

（另见特定的魔术函数）

%debug 魔术函数，关于魔术命令

%magic 魔术函数，关于魔术命令

多对多合并，数据库风格的 DataFrame 连接

多对一连接，数据库风格的 DataFrame 连接

map 内置函数，列表、集合和字典推导式，函数是对象

map 方法，函数应用和映射，使用函数或映射转换数据，重命名轴索引

映射

- 使用映射转换数据，使用函数或映射转换数据
- 通用函数，函数应用和映射-排序和排名

margins 方法，数据透视表和交叉表

margins，定义，数据透视表和交叉表

matplotlib 中的标记选择，颜色、标记和线条样式

match 方法，正则表达式，正则表达式，pandas 中的向量化字符串函数

数学内核库 (MKL)，线性代数

matplotlib 库

- 关于，matplotlib，绘图和可视化
- 注释，在子图上添加注释和绘图-在子图上添加注释和绘图
- 颜色选择，颜色、标记和线条样式
- 配置，matplotlib 配置
- 创建图像，使用数组进行面向数组的编程
- 图形，图形和子图-调整子图周围的间距
- 导入约定，matplotlib API 简介
- 与 IPython 集成，Matplotlib 集成
- 标签选择，刻度、标签和图例-设置标题、轴标签、刻度和刻度标签
- 图例选择，颜色、标记和线条样式-添加图例
- 线条样式选择，颜色、标记和线条样式
- 标记选择，颜色、标记和线条样式
- 将绘图保存到文件，将绘图保存到文件
- 子图，图形和子图-调整子图周围的间距，在子图上添加注释和绘图-在子图上添加注释和绘图
- 刻度标记选择，刻度、标签和图例-设置标题、轴标签、刻度和刻度标签

%matplotlib 魔术函数，Matplotlib 集成，与操作系统交互

NumPy 中的矩阵运算，转置数组和交换轴，线性代数

max 方法，数学和统计方法，排序和排名，汇总和计算描述性统计量，数据聚合

maximum 函数，通用函数：快速逐元素数组函数

mean 方法，数学和统计方法，汇总和计算描述性统计量，如何思考分组操作，数据聚合

median 方法，汇总和计算描述性统计量，数据聚合

melt 方法，将“宽”格式转换为“长”格式

memmap 对象，内存映射文件

内存管理

- C 与 Fortran 顺序，C 与 Fortran 顺序
- 连续内存，连续内存的重要性-连续内存的重要性
- 基于 NumPy 的算法和，NumPy 基础：数组和向量化计算

内存映射文件，内存映射文件

merge 函数，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接

mergesort 方法，替代排序算法

合并数据

- 合并有重叠的数据，合并有重叠的数据
- 沿轴连接，沿轴连接-沿轴连接
- 数据库风格的 DataFrame 连接，数据库风格的 DataFrame 连接-数据库风格的 DataFrame 连接
- 基于索引合并，基于索引合并-基于索引合并

meshgrid 函数，使用数组进行面向数组的编程

方法

- 布尔数组的方法，布尔数组的方法
- 分类，分类方法-分类方法
- 链式调用，方法链式调用技术-pipe 方法
- 定义，函数和对象方法调用
- 隐藏，Tab 补全
- 对象自省，自省
- 为 GroupBy 优化，数据聚合
- 在 Python 中，函数和对象方法调用，属性和方法
- 统计，数学和统计方法-数学和统计方法
- 字符串，字符串对象方法-字符串对象方法
- 汇总统计，唯一值、值计数和成员关系-唯一值、值计数和成员关系
- 元组，元组方法
- ufunc 实例方法，ufunc 实例方法-ufunc 实例方法
- pandas 中的向量化字符串方法，pandas 中的向量化字符串函数-pandas 中的向量化字符串函数

Microsoft Excel 文件，读取 Microsoft Excel 文件-读取 Microsoft Excel 文件

min 方法，数学和统计方法，排序和排名，汇总和计算描述性统计量，数据聚合

minimum 函数，通用函数：快速逐元素数组函数

缺失数据

- 关于，处理缺失数据
- 填充，填充缺失数据-填充缺失数据，替换值
- 使用特定于组的值填充，示例：使用特定于组的值填充缺失值
- 过滤掉，过滤缺失数据
- 由哨兵值标记，以文本格式读写数据，处理缺失数据
- 排序注意事项，排序和排名

混合正态分布估计，直方图和密度图

MKL（数学内核库），线性代数

mod 函数，通用函数：快速逐元素数组函数

modf 函数，通用函数：快速逐元素数组函数-通用函数：快速逐元素数组函数

模块

- 导入约定，导入约定，导入
- 重新加载依赖项，重新加载模块依赖项

MovieLens 1M 数据集示例，MovieLens 1M 数据集-衡量评分分歧

移动窗口函数

- 关于，移动窗口函数-移动窗口函数
- 二元，二元移动窗口函数
- 指数加权函数，指数加权函数
- 用户定义，用户定义的移动窗口函数

mro 方法，NumPy dtype 层次结构

MSFT 属性，相关性和协方差

mul 方法，带填充值的算术方法

multiply 函数，通用函数：快速逐元素数组函数

可变对象，可变和不可变对象

## N

n(ext) 调试器命令，交互式调试器

NA 数据类型，处理缺失数据

name 属性，Series，DataFrame

names 属性，布尔索引，结构化和记录数组

命名空间

- 空，%run 命令
- 函数和，命名空间、作用域和局部函数
- NumPy，NumPy ndarray：多维数组对象
- 在 Python 中，动态引用，强类型

NaN（非数字），通用函数：快速逐元素数组函数，Series，处理缺失数据

NaT（非时间），字符串与日期时间之间的转换

ndarray 对象

### NumPy 基础：数组与向量化计算

NumPy ndarray：一个多维数组对象

#### 高级数组输入与输出

HDF5 与其他数组存储选项

#### NumPy 数组的算术运算

#### 面向数组的编程

唯一值与其他集合逻辑

#### 创建 ndarray

数组属性、重塑数组、跨其他轴广播、连续内存的重要性

#### 布尔索引

#### 广播与 NumPy 数组的算术运算

重复元素：tile 和 repeat、广播、通过广播设置数组值

#### C 与 Fortran 内存顺序

连续内存的重要性

#### 数组的连接与拆分

#### 从数组创建 PeriodIndex

### ndarray 的数据类型

#### 花式索引

花式索引的等效方法：take 和 put

#### 数组的文件输入与输出

#### numpy.searchsorted：在有序数组中查找元素

#### 基本索引与切片

使用切片进行索引

#### ndarray 对象内部机制

NumPy dtype 层次结构

#### 线性代数

#### 部分排序数组

#### 伪随机数生成

#### 示例：随机游走

同时模拟多个随机游走

#### 重复元素：tile 和 repeat

#### 数组转置与轴交换

重塑数组

#### 排序

更多关于排序的内容

#### 结构化数组与记录数组

为什么使用结构化数组？

#### 嵌套 dtype 与多维字段

#### 嵌套列表推导式

#### 解包元组

### 使用 lxml.objectify 解析 XML

纽约大都会运输署（MTA）

#### 跨其他轴广播

newaxis 属性

#### pass

“无操作”语句

#### 标量类型、None、处理缺失数据

None 数据类型

#### 命名空间、作用域与局部函数

nonlocal 关键字

#### 伪随机数生成

normal 函数

#### 添加与删除元素

not 关键字

#### Series、处理缺失数据

notna 方法

#### 通用函数：快速逐元素数组函数

not_equal 函数

#### 数组的文件输入与输出

.npy 文件扩展名

.npz 文件扩展名

### 数据聚合

nsmallest 方法

nth 方法

#### 标量类型、None、JSON 数据

null 值

### Numba

- 使用 Numba 创建自定义 ufunc 对象
- 使用 Numba 编写快速 NumPy 函数

#### 数值类型

数值数据类型

### NumPy 库

### NumPy 基础：数组与向量化计算

关于

#### 高级数组输入与输出

HDF5 与其他数组存储选项

#### 高级数组操作

花式索引的等效方法：take 和 put

#### 高级 ufunc 用法

在 Python 中编写新的 ufunc

#### 面向数组的编程

唯一值与其他集合逻辑

#### 广播

通过广播设置数组值

#### 数组的文件输入与输出

#### 线性代数

#### ndarray 对象内部机制

NumPy dtype 层次结构

#### NumPy ndarray：一个多维数组对象

数组转置与轴交换

#### 性能提示

连续内存的重要性

#### 伪随机数生成

#### 示例：随机游走

同时模拟多个随机游走

#### 排序

更多关于排序的内容、numpy.searchsorted：在有序数组中查找元素

#### 结构化数组与记录数组

为什么使用结构化数组？

#### 通用函数：快速逐元素数组函数

#### 使用 Numba 编写快速 NumPy 函数

使用 Numba 创建自定义 numpy.ufunc 对象

## O

### ndarray 的数据类型

object 数据类型

### 自省

对象自省

### 万物皆对象

对象模型

### 使用 lxml.objectify 解析 XML

objectify 函数

### Python 对象

对象

### 开盘-最高-最低-收盘（OHLC）重采样

OHLC（开盘-最高-最低-收盘）重采样

ohlc 聚合函数

### 数据聚合

ohlc 方法

### NumPy 基础：数组与向量化计算

Oliphant, Travis

### 示例：分组线性回归、使用 Patsy 创建模型描述

OLS（普通最小二乘）回归

### 估计线性模型

OLS 类

### 时区处理

Olson 数据库

### 创建 ndarrays

ones 函数

ones_like 函数

### 文件与操作系统、文件中的字节与 Unicode

open 内置函数

### 读取 Microsoft Excel 文件

openpyxl 包

### 与操作系统交互

目录书签系统

操作系统，IPython 与之交互

### 布尔值、布尔索引

or 关键字

### 数据库风格的 DataFrame 连接

外连接类型

### ufunc 实例方法

outer 方法

### 检测与过滤异常值

异常值，检测与过滤

### 输入与输出变量

输出变量

## P

### 字符串与日期时间之间的转换

%p 日期时间格式

#### pandas 中的向量化字符串函数

pad 方法

### 关于魔术命令

%page 魔术函数

### 散点图或点图

pairplot 函数

成对图

### pandas 库

#### pandas

（另见数据整理）

关于，pandas 入门

#### 算术与数据对齐

DataFrame 与 Series 之间的操作

#### 二进制数据格式

读取 Microsoft Excel 文件

#### 分类数据

为建模创建虚拟变量

#### pandas 数据结构简介

Index 对象

#### 从轴上删除条目

drop 方法

#### 索引、选择与过滤

使用 loc 和 iloc 在 DataFrame 上进行选择

#### 函数应用与映射

#### 高级 GroupBy 用法

分组时间重采样

#### 索引、选择与过滤

使用 loc 和 iloc 在 DataFrame 上进行选择、具有重复标签的轴索引

#### 整数索引陷阱

#### 与数据库交互

#### 与 Web API 交互

#### pandas 与模型代码之间的接口

#### JSON 数据

#### 方法链技术

pipe 方法

#### 嵌套 dtype 与多维字段

#### 使用 pandas 和 seaborn 绘图

分面网格与分类数据

#### 排序与排名

#### 读取和写入文本格式数据

将数据写入文本格式

#### 汇总与计算描述性统计

唯一值、值计数与成员资格

#### 重新索引

#### 索引、选择与过滤

使用 loc 和 iloc 在 DataFrame 上进行选择

#### 排序与排名

numpy.searchsorted：在有序数组中查找元素

#### 汇总与计算描述性统计

唯一值、值计数与成员资格

#### 时区本地化与转换

作为时区无关时间

#### pandas 中的向量化字符串函数

#### XML 与 HTML：网页抓取

使用 lxml.objectify 解析 XML

#### 处理分隔符格式

#### 函数与对象方法调用、元组

括号 ()

#### 读取 Microsoft Excel 文件、字符串与日期时间之间的转换

parse 方法

#### 柯里化：部分参数应用

部分参数应用

partial 函数

#### 部分排序数组

partition 方法

#### pass

pass 语句

### %paste 魔法函数，从剪贴板执行代码，关于魔法命令

补丁，定义，注释与在子图上绘图

### Patsy 库

- 关于，使用 Patsy 创建模型描述
- 分类数据与，分类数据与 Patsy
- 使用 Patsy 创建模型描述，使用 Patsy 创建模型描述
- Patsy 公式中的数据转换，Patsy 公式中的数据转换

pct_change 方法，汇总和计算描述性统计，示例：分组加权平均与相关性

%pdb 魔法函数，关于魔法命令，IPython 中的异常，交互式调试器

百分号 (%)，关于魔法命令，基本性能分析：%prun 和 %run -p

percentileofscore 函数，用户定义的移动窗口函数

Pérez, Fernando，IPython 与 Jupyter

句点 (.)，制表符补全

Period 类，时期与时期算术

PeriodIndex 类，时期与时期算术，从数组创建 PeriodIndex

日期和时间的时期

- 关于，时期与时期算术
- 转换频率，时期频率转换
- 将时间戳转换为时期/从时期转换，将时间戳转换为时期（及反向转换）
- 从数组创建 PeriodIndex，从数组创建 PeriodIndex
- 固定时期，时间序列
- 季度时期频率，季度时期频率
- 使用时期进行重采样，使用时期进行重采样

period_range 函数，时期与时期算术，季度时期频率

Perktold, Josef，statsmodels

permutation 函数，伪随机数生成，排列与随机抽样

permutations 函数，itertools 模块

pickle 模块，二进制数据格式

pinv 函数，线性代数

pip 工具，XML 与 HTML：网页抓取

pipe 方法，pipe 方法

pivot 方法，将“长”格式转换为“宽”格式

数据透视表，数据聚合与分组操作，数据透视表与交叉表

数据透视，将“长”格式转换为“宽”格式-将“宽”格式转换为“长”格式

pivot_table 方法，数据透视表与交叉表

plot 函数，颜色、标记与线条样式

plot 方法，线图

Plotly 工具，其他 Python 可视化工具

绘图

- 使用 matplotlib，matplotlib API 入门-matplotlib 配置
- 使用 pandas 和 seaborn，使用 pandas 和 seaborn 绘图-Facet 网格与分类数据

点图，散点图或点图

pop 方法，添加和删除元素，dict-默认值，set

%popd 魔法函数，与操作系统交互

位置参数，函数和对象方法调用，函数

井号 (#)，注释

pow 方法，带填充值的算术方法

power 函数，通用函数：快速逐元素数组函数

pprint 模块，使你的类对 IPython 友好

predict 方法，scikit-learn 简介

准备工作，数据（参见数据整理）

私有属性，制表符补全

私有方法，制表符补全

prod 方法，汇总和计算描述性统计，数据聚合

product 函数，itertools 模块

IPython 配置文件，配置文件与配置

在 IPython 中分析代码性能，基本性能分析：%prun 和 %run -p

逐行分析函数性能，逐行分析函数性能

%prun 魔法函数，关于魔法命令，基本性能分析：%prun 和 %run -p-逐行分析函数性能

伪代码，语言语义

伪随机数生成，伪随机数生成

%pushd 魔法函数，与操作系统交互

put 方法，花式索引等效方法：take 和 put

%pwd 魔法函数，与操作系统交互

.py 文件扩展名，Python 解释器，导入

pyplot 模块，刻度、标签与图例

### Python

- 社区与会议，社区与会议
- 控制流，控制流-三元表达式
- 使用 Python 进行数据分析，为什么选择 Python 进行数据分析？-为什么不选择 Python？，Python 语言基础、IPython 和 Jupyter Notebooks
- 基础库，Python 基础库-statsmodels
- 导入约定，导入约定，导入，NumPy ndarray：多维数组对象
- 安装与设置，安装与设置-集成开发环境（IDE）和文本编辑器
- Python 解释器，Python 解释器
- 语言语义，语言语义-可变与不可变对象
- 标量类型，标量类型-日期和时间

python 命令，Python 解释器

Python 对象

- 属性和方法，属性和方法
- 转换为字符串，字符串
- 定义，一切皆对象
- 格式化，运行 IPython Shell
- 函数作为对象，函数是对象
- 键值对，dict

pytz 库，时区处理

## Q

q(uit) 调试器命令，交互式调试器

qcut 函数，离散化与分箱，分位数与分桶分析，分类数据的计算

qr 函数，线性代数

分位数分析，分位数与分桶分析

quantile 方法，汇总和计算描述性统计，数据聚合

季度时期频率，季度时期频率

问号 (?)，自省

%quickref 魔法函数，关于魔法命令

快速排序方法，替代排序算法

字符串中的引号，字符串

## R

引号前的 r 字符，字符串

R 语言，pandas，statsmodels，处理缺失数据

radd 方法，带填充值的算术方法

rand 函数，伪随机数生成

randint 函数，伪随机数生成

randn 函数，伪随机数生成

random 模块，伪随机数生成-同时模拟多个随机游走

随机数生成，伪随机数生成

随机抽样与排列，示例：随机抽样与排列

随机游走示例，示例：随机游走-同时模拟多个随机游走

range 函数，range，创建 ndarray

rank 方法，排序与排名，数据聚合

pandas 库中的数据排名，排序与排名

ravel 方法，重塑数组

rc 方法，matplotlib 配置

rdiv 方法，带填充值的算术方法

re 模块，函数是对象，正则表达式

read 方法，文件与操作系统

文件的读写模式，文件与操作系统

文件的只读模式，文件与操作系统

读取数据

- Microsoft Excel 文件，读取 Microsoft Excel 文件
- 文本格式，读写文本格式数据-分块读取文本文件

readline 功能，搜索和重用命令历史

readlines 方法，文件与操作系统

read_clipboard 函数，读写文本格式数据

read_csv 函数，文件与操作系统，读写文本格式数据，处理分隔符格式，条形图，逐列和多函数应用

read_excel 函数，读写文本格式数据，读取 Microsoft Excel 文件

read_feather 函数，读写文本格式数据

read_fwf 函数，读写文本格式数据

read_hdf 函数，读写文本格式数据，使用 HDF5 格式

read_html 函数，读写文本格式数据，XML 与 HTML：网页抓取-使用 lxml.objectify 解析 XML

read_json 函数，读写文本格式数据，JSON 数据

read_orc 函数，读写文本格式数据

read_parquet 函数，读写文本格式数据

read_pickle 函数，读写文本格式数据，二进制数据格式

read_sas 函数，读写文本格式数据

read_spss 函数，读写文本格式数据

read_sql 函数，读写文本格式数据，与数据库交互

read_sql_table 函数，读写文本格式数据

read_stata 函数，读写文本格式数据

read_xml 函数，读写文本格式数据

reduce 方法，ufunc 实例方法

reduceat 方法，ufinc 实例方法

归约（聚合），数学与统计方法

Python 中的引用，变量与参数传递-动态引用，强类型

regplot 方法，散点图或点图

regress 函数，示例：分组线性回归

正则表达式

- 作为分隔符传递，读写文本格式数据

字符串操作与正则表达式-正则表达式

reindex方法，重新索引-重新索引，使用loc和iloc选择DataFrame，具有重复标签的轴索引，上采样与插值

reload函数，重新加载模块依赖项

remove方法，添加和删除元素，set

remove_categories方法，分类方法

remove_unused_categories方法，分类方法

rename方法，重命名轴索引

rename_categories方法，分类方法

reorder_categories方法，分类方法

repeat函数，重复元素：tile和repeat

repeat方法，pandas中的向量化字符串函数

replace方法，替换值，字符串对象方法-字符串对象方法，pandas中的向量化字符串函数

requests包，与Web API交互

resample方法，日期范围、频率和移位，重采样与频率转换-开-高-低-收（OHLC）重采样，分组时间重采样

重采样

- 定义，重采样与频率转换
- 下采样与，重采样与频率转换-开-高-低-收（OHLC）重采样
- OHLC，开-高-低-收（OHLC）重采样
- 使用周期，使用周期进行重采样
- 上采样与，重采样与频率转换，上采样与插值

%reset魔术函数，关于魔术命令，输入和输出变量

reset_index方法，将“宽”格式透视为“长”格式，返回不带行索引的聚合数据

reshape方法，花式索引，重塑数组

*rest语法，解包元组

return关键字，函数

重用命令历史，搜索和重用命令历史

reversed函数，reversed

rfind方法，字符串对象方法

rfloordiv方法，带填充值的算术方法

right连接类型，数据库风格的DataFrame连接

rint函数，通用函数：快速逐元素数组函数

rjust方法，字符串对象方法

rpow方法，*带填充值的算术方法*

rstrip方法，*字符串对象方法*，*pandas中的向量化字符串函数*

rsub方法，*带填充值的算术方法*

%run魔术函数

- 关于，*关于魔术命令*
- 异常与，*IPython中的异常*
- 交互式调试器与，*交互式调试器*，*其他利用调试器的方式*
- IPython与，*Python解释器*，*%run命令-中断运行的代码*
- 重用命令历史与，*搜索和重用命令历史*

r_对象，*堆叠辅助工具：r_和c_*

## S

%S日期时间格式，*日期和时间*，*在字符串和日期时间之间转换*

s(tep)调试器命令，*交互式调试器*

sample方法，*置换和随机抽样*，*示例：随机抽样和置换*

save函数，*数组的文件输入和输出*，*高级数组输入和输出*

savefig方法，*将绘图保存到文件*

savez函数，*数组的文件输入和输出*

savez_compressed函数，数组的文件输入和输出

Python中的标量类型，标量类型-日期和时间，使用NumPy数组进行算术运算

散点图矩阵，散点图或点图

散点图，散点图或点图

scikit-learn库，scikit-learn，scikit-learn简介-scikit-learn简介

SciPy库，SciPy

函数作用域，命名空间、作用域和局部函数

脚本语言，为什么选择Python进行数据分析？

Seabold, Skipper, statsmodels

seaborn库，使用pandas和seaborn绘图

search方法，正则表达式，正则表达式

搜索

- 列表的二分查找，二分查找和维护有序列表
- 命令历史，搜索和重用命令历史

searchsorted方法，numpy.searchsorted：在有序数组中查找元素

seed函数，伪随机数生成

seek方法，文件和操作系统，文件和操作系统-文件中的字节和Unicode

语义，语言（参见Python的语言语法）

分号（;），缩进，而非花括号

哨兵值，以文本格式读写数据，处理缺失数据

序列函数，内置序列函数-reversed

序列化（参见存储数据）

Series数据结构

- 关于，pandas，Series-Series
- 重复索引示例，具有重复标签的轴索引
- 使用Series分组，使用字典和Series进行分组
- JSON数据与，JSON数据
- DataFrame与Series之间的操作，DataFrame和Series之间的操作
- plot方法参数，线图
- Series中的数据排序，排序和排名
- 排序注意事项，排序和排名
- Series的汇总统计方法，相关性和协方差

集合推导式，列表、集合和字典推导式

set函数，set，条形图

set字面量，set

集合操作，set-set，唯一值和其他集合逻辑

setattr函数，属性和方法

setdefault方法，默认值

setdiff1d方法，唯一值和其他集合逻辑

集合（数据结构），set-set

setxor1d方法，唯一值和其他集合逻辑

set_categories方法，分类方法

set_index方法，将“长”格式透视为“宽”格式

set_title方法，设置标题、轴标签、刻度和刻度标签，在子图上注释和绘图

set_trace函数，其他利用调试器的方式

set_value方法，使用loc和iloc选择DataFrame

set_xlabel方法，设置标题、轴标签、刻度和刻度标签

set_xlim方法，在子图上注释和绘图

set_xticklabels方法，设置标题、轴标签、刻度和刻度标签

set_xticks方法，设置标题、轴标签、刻度和刻度标签

set_ylim方法，在子图上注释和绘图

shape属性，NumPy ndarray：多维数组对象-创建ndarray，重塑数组

IPython中的shell命令，Shell命令和别名

shift方法，移位（前移和后移）数据

移位时间序列数据，移位（前移和后移）数据-使用偏移量移位日期

shuffle函数，伪随机数生成

副作用，可变和不可变对象

sign函数，通用函数：快速逐元素数组函数，检测和过滤异常值

sin函数，通用函数：快速逐元素数组函数

sinh函数，通用函数：快速逐元素数组函数

size方法，如何思考分组操作

skew方法，汇总和计算描述性统计量

skipna方法，汇总和计算描述性统计量

slice方法，pandas中的向量化字符串函数

切片表示法，切片

切片

- 列表，切片
- ndarray，基本索引和切片-使用切片进行索引
- 字符串，字符串

Smith, Nathaniel, statsmodels

社会保障管理局（SSA），美国婴儿姓名1880–2010

IPython的软件开发工具

- 关于，软件开发工具
- 基本性能分析，基本性能分析：%prun和%run -p-基本性能分析：%prun和%run -p
- 交互式调试器，交互式调试器-其他利用调试器的方式
- 逐行分析函数性能，逐行分析函数性能-逐行分析函数性能
- 计时代码，计时代码：%time和%timeit-计时代码：%time和%timeit

solve函数，线性代数

sort方法，排序，sorted，匿名（Lambda）函数，排序

sorted函数，排序，sorted

排序注意事项

- 在有序数组中查找元素，numpy.searchsorted：在有序数组中查找元素
- 层次化索引，重新排序和排序级别
- 原地排序，排序，更多关于排序
- 间接排序，间接排序：argsort和lexsort
- 缺失数据，排序和排名
- NumPy库，排序，更多关于排序-numpy.searchsorted：在有序数组中查找元素
- pandas库，排序和排名-排序和排名，numpy.searchsorted：在有序数组中查找元素
- 部分排序数组，部分排序数组
- 稳定排序，替代排序算法

sort_index方法，排序和排名

sort_values方法，排序和排名

空格，使用空格构建代码结构，缩进，而非花括号

split连接函数，连接和拆分数组

split函数，连接和拆分数组

split方法，处理分隔符格式，字符串对象方法，字符串对象方法-正则表达式，正则表达式，pandas中的向量化字符串函数

拆分-应用-合并

## T

T 属性，转置数组与交换轴

IPython 中的 Tab 补全，Tab 补全-Tab 补全

制表符，使用制表符构建代码结构，缩进，而非花括号

take 方法，排列与随机抽样，背景与动机，花式索引等效方法：take 和 put

tan 函数，通用函数：快速逐元素数组函数

tanh 函数，通用函数：快速逐元素数组函数

Taylor, Jonathan，statsmodels

tell 方法，文件与操作系统，文件与操作系统

三元表达式，三元表达式

文本编辑器，集成开发环境（IDE）与文本编辑器

文本文件

-   读取，读取和写入文本格式数据-分块读取文本文件
-   文件的文本模式，文件与操作系统-文件中的字节与 Unicode
-   写入，读取和写入文本格式数据-将数据写入文本格式

text 函数，在子图上添加注释和绘图

TextFileReader 类，分块读取文本文件

matplotlib 中的刻度标记选择，刻度、标签和图例-设置标题、坐标轴标签、刻度和刻度标签

tile 函数，重复元素：tile 和 repeat

time 数据类型，日期与时间，日期与时间数据类型和工具

%time 魔术函数，关于魔术命令，计时代码：%time 和 %timeit

time 模块，日期与时间数据类型和工具

时间序列数据

-   关于，时间序列
-   基础概述，时间序列基础-时间序列基础
-   日期偏移量与，频率与日期偏移量，使用偏移量移动日期-使用偏移量移动日期
-   具有重复索引，具有重复索引的时间序列
-   估计时间序列过程，估计时间序列过程
-   频率与，生成日期范围
-   频率与，频率与日期偏移量，重采样与频率转换-使用周期进行重采样
-   索引与，索引、选择、子集化
-   移动窗口函数，移动窗口函数-用户自定义移动窗口函数
-   周期，周期与周期算术-从数组创建 PeriodIndex
-   重采样，重采样与频率转换-使用周期进行重采样
-   选择，索引、选择、子集化
-   移动，移动（超前和滞后）数据-使用偏移量移动日期
-   子集化，索引、选择、子集化
-   时区处理，时区处理-不同时区之间的操作

时区

-   关于，时区处理
-   将数据转换为，时区本地化与转换
-   将数据本地化到，时区本地化与转换
-   不同时区之间的操作，不同时区之间的操作
-   与时间戳对象的操作，与时区感知时间戳对象的操作
-   USA.gov 数据集示例，使用纯 Python 计算时区-使用 pandas 计算时区

时间，程序员与 CPU，为什么不用 Python？

timedelta 数据类型，时间序列-日期与时间数据类型和工具

%timeit 魔术函数，关于魔术命令，连续内存的重要性，计时代码：%time 和 %timeit

Timestamp 对象，时间序列基础，使用偏移量移动日期，与时区感知时间戳对象的操作

时间戳

-   将周期转换为/从，将时间戳转换为周期（及反向转换）
-   定义，时间序列
-   与时区感知对象的操作，与时区感知时间戳对象的操作

timezone 方法，时区处理

计时代码，计时代码：%time 和 %timeit-计时代码：%time 和 %timeit

top 函数，Apply：通用的拆分-应用-组合

to_csv 方法，将数据写入文本格式

to_datetime 方法，在字符串和日期时间之间转换

to_excel 方法，读取 Microsoft Excel 文件

to_json 方法，JSON 数据

to_numpy 方法，DataFrame，pandas 与模型代码之间的接口

to_period 方法，将时间戳转换为周期（及反向转换）

to_pickle 方法，二进制数据格式

to_timestamp 方法，将时间戳转换为周期（及反向转换）

trace 函数，线性代数

### transform 方法、分组转换与“解包”分组操作

#### 转换数据

- 关于，数据转换
- 计算指示变量/虚拟变量，计算指示变量/虚拟变量
- 检测和过滤异常值，检测和过滤异常值
- 离散化和分箱，离散化和分箱
- 在 Patsy 公式中，Patsy 公式中的数据转换
- 排列和随机抽样，排列和随机抽样
- 移除重复项，移除重复项
- 重命名轴索引，重命名轴索引
- 替换值，替换值
- 使用函数或映射，使用函数或映射转换数据

### transpose 方法，转置数组与交换轴

#### 转置数组，转置数组与交换轴

### truncate 方法，索引、选择、子集化

### try/except 块，错误与异常处理

### 元组（数据结构）

- 关于，元组
- 元组的方法，元组方法
- 嵌套元组，解包元组
- 解包元组，解包元组

### “两种语言”问题，解决“两种语言”问题

### 类型转换，类型转换

### 函数中的类型推断，读写文本格式数据

### TypeError 异常，错误与异常处理

### tzinfo 数据类型，日期时间数据类型与工具

### tz_convert 方法，时区本地化与转换

## U

### %U 日期时间格式，日期与时间，字符串与日期时间之间的转换

### %u 日期时间格式，字符串与日期时间之间的转换

### u(p) 调试器命令，交互式调试器

### ufuncs（参见通用函数）

### uint16 数据类型，ndarray 的数据类型

### uint32 数据类型，ndarray 的数据类型

### uint64 数据类型，ndarray 的数据类型

### uint8 数据类型，ndarray 的数据类型

### 一元通用函数，通用函数：快速的逐元素数组函数

### 下划线 (_)，Tab 补全，解包元组，NumPy dtype 层级结构

### 下划线 (_)，输入与输出变量

### Unicode 标准，字符串、字节与 Unicode，文件中的字节与 Unicode

### unicode_ 数据类型，ndarray 的数据类型

### uniform 函数，伪随机数生成

### union 方法，集合-集合，索引对象

### union1d 方法，唯一值及其他集合逻辑

### unique 方法，唯一值及其他集合逻辑，索引对象，唯一值、值计数与成员关系，背景与动机

### 通用函数

- 应用与映射，函数应用与映射
- 综合概述，通用函数：快速的逐元素数组函数
- 使用 Numba 创建自定义对象，使用 Numba 创建自定义 numpy.ufunc 对象
- 实例方法，ufunc 实例方法
- 在 Python 中编写，在 Python 中编写新的 ufuncs

### 解包元组，解包元组

### unstack 方法，使用层级索引重塑

### 解包分组操作，分组转换与“解包”分组操作

### update 方法，dict，set

### upper 方法，字符串对象方法，pandas 中的向量化字符串函数

### 上采样，重采样与频率转换，上采样与插值

### 美国婴儿姓名数据集示例，1880–2010 年美国婴儿姓名

- 变成女孩名字的男孩名字（反之亦然）

### 美国联邦选举委员会数据库示例，2012 年联邦选举委员会数据库

- 按州划分的捐款统计

### USA.gov 数据集示例，1.来自 Bitly 的 USA.gov 数据

- 使用 pandas 统计时区

### USDA 食品数据库示例，USDA 食品数据库

### UTC（协调世界时），时区处理

### UTF-8 编码，文件中的字节与 Unicode

## V

### ValueError 异常，错误与异常处理，ndarray 的数据类型

### values 方法，dict，数据透视表与交叉表

### value_count 方法，离散化与分箱

### value_counts 方法，唯一值、值计数与成员关系，条形图，背景与动机

### var 方法，数学与统计方法，汇总与计算描述性统计数据，数据聚合

### 变量

- 虚拟变量，计算指示变量/虚拟变量，为建模创建虚拟变量，pandas 与模型代码之间的接口，分类数据与 Patsy
- 函数作用域与，命名空间、作用域与局部函数
- 指示变量，计算指示变量/虚拟变量
- 输入变量，输入与输出变量
- 输出变量，输入与输出变量
- 在 Python 中，变量与参数传递，动态引用、强类型
- Shell 命令与，Shell 命令与别名

### 向量化，NumPy 数组的算术运算

### vectorize 函数，在 Python 中编写新的 ufuncs，使用 Numba 创建自定义 numpy.ufunc 对象

### pandas 中的向量化字符串方法，pandas 中的向量化字符串函数

### 可视化工具，其他 Python 可视化工具

### vsplit 函数，数组的连接与拆分

### vstack 函数，数组的连接与拆分

## W

### %w 日期时间格式，日期与时间，字符串与日期时间之间的转换

### %W 日期时间格式，日期与时间，字符串与日期时间之间的转换

### w(here) 调试器命令，交互式调试器

### Wattenberg, Laura，“最后一个字母”革命

### Web API，pandas 与 Web API 交互，与 Web API 交互

### Web 抓取，XML 与 HTML：Web 抓取，使用 lxml.objectify 解析 XML

### where 函数，将条件逻辑表达为数组操作，合并有重叠的数据

### while 循环，while 循环

### 空白字符

- 描述空白字符的正则表达式，正则表达式
- 使用空白字符构建代码，缩进，而非花括号
- 裁剪图形周围的空白，将绘图保存到文件

### %who 魔术函数，关于魔术命令

### %whos 魔术函数，关于魔术命令

### %who_ls 魔术函数，关于魔术命令

### Wickham, Hadley，如何思考分组操作，1880–2010 年美国婴儿姓名

### 通配符表达式，自省

### Williams, Ashley，USDA 食品数据库

### Windows，在 Windows 上设置 Python，Windows 上的 Miniconda

### with 语句，文件与操作系统

### write 方法，文件与操作系统

### 文件的只写模式，文件与操作系统

### writelines 方法，文件与操作系统

### 以文本格式写入数据，读写文本格式数据，将数据写入文本格式

## X

### %x 日期时间格式，字符串与日期时间之间的转换

### %X 日期时间格式，字符串与日期时间之间的转换

### %xdel 魔术函数，关于魔术命令，输入与输出变量

### xlim 方法，刻度、标签与图例

### xlrd 包，读取 Microsoft Excel 文件

### XLS 文件，读取 Microsoft Excel 文件

### XLSX 文件，读取 Microsoft Excel 文件

### XML 文件格式，读写文本格式数据

### XML 文件，XML 与 HTML：Web 抓取，使用 lxml.objectify 解析 XML

### %xmode 魔术函数，IPython 中的异常

## Y

### %Y 日期时间格式，日期与时间，字符串与日期时间之间的转换

### %y 日期时间格式，日期与时间，字符串与日期时间之间的转换

### yield 关键字，生成器

## Z

### %z 日期时间格式，日期与时间，字符串与日期时间之间的转换

### %Z 日期时间格式，日期与时间，字符串与日期时间之间的转换

### “零拷贝”数组视图，ndarray 对象内部机制

### zeros 函数，创建 ndarray

### zeros_like 函数，创建 ndarray

### zip 函数，zip

## 关于作者

**Wes McKinney** 是一位常驻纽约的软件开发者和企业家。2007 年在麻省理工学院完成数学本科学位后，他前往康涅狄格州格林威治的 AQR 资本管理公司从事量化金融工作。由于对繁琐的数据分析工具感到沮丧，他学习了 Python 并开始构建后来成为 pandas 项目的内容。他现在是 Python 数据社区的活跃成员，并倡导在数据分析、金融和统计计算应用中使用 Python。

Wes 后来成为 DataPad 的联合创始人兼首席执行官，该公司的技术资产和团队于 2014 年被 Cloudera 收购。此后，他参与了大数据技术，加入了 Apache 软件基金会的 Apache Arrow 和 Apache Parquet 项目的项目管理委员会。2016 年，他加入了纽约市的 Two Sigma 投资公司，在那里他继续致力于通过开源软件使数据分析变得更快、更简单。

## 版权页

*Python for Data Analysis* 封面上的动物是金尾树鼩（*Ptilocercus lowii*），也被称为笔尾树鼩。金尾树鼩是 *Ptilocercus* 属和 *Ptilocercidae* 科中唯一的物种；所有其他树鼩都属于 *Tupaiidae* 科。树鼩的特征是它们长长的尾巴和柔软的红棕色皮毛。顾名思义，金尾树鼩的尾巴类似于羽毛笔上的羽毛。树鼩是杂食动物，主要以昆虫、水果、种子和小型脊椎动物为食。

这些野生哺乳动物主要分布在印度尼西亚、马来西亚和泰国，以其长期摄入酒精而闻名。研究发现，马来西亚树鼩会花费数小时饮用米拉棕榈自然发酵的花蜜，这相当于饮用约10到12杯酒精含量为3.8%的葡萄酒。尽管如此，没有一只金尾树鼩曾醉倒，这主要归功于它们分解乙醇的惊人能力，其中包括以人类不使用的方式代谢酒精。还有什么比包括人类在内的任何哺乳动物同类更令人印象深刻？那就是它们的脑体质量比。

尽管这些哺乳动物的名字如此，金尾树鼩并非真正的鼩鼱，而是与灵长类动物关系更近。由于这种密切的关系，树鼩已成为医学实验中用于研究近视、心理社会压力和肝炎的灵长类动物替代品。

封面图片来自 *Cassell's Natural History*。封面字体为 URW Typewriter 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。