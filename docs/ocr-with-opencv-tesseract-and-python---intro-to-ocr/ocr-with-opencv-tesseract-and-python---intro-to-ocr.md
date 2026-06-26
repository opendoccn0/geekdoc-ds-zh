# OpenCV、Tesseract 和 Python 的 OCR 实战指南



![](img/2eab67832f74a1787680aac4e4425bcf_0_0.png)


献给我的第一位计算机科学老师，玛拉·伍德。
感谢您在我还是个高中生时为我所做的一切。
请放心，无论您身在何处，您都是我今天这个样子
的重要组成部分和重要原因。

## 配套网站

感谢您购买《*OCR with OpenCV, Tesseract, and Python*》！为了配合本书，我创建了一个配套网站，其中包含：

- **最新的安装说明**，指导您如何为OCR开发配置环境
- 如何在您的系统上使用**预配置的Oracle VirtualBox虚拟机**的说明
- **补充材料**，这些内容无法纳入本书，包括如何使用预配置环境
- **常见问题解答（FAQs）**及其建议的修复和解决方案
- **访问PyImageSearch社区论坛**，讨论OCR以及其他计算机视觉和深度学习主题（仅限*专家版*）

**您可以在此处找到配套网站：**

http://pyimg.co/ocrvm

## 缩写词

- **AMI:** Amazon Machine Image
- **ANSI:** American National Standards Institute
- **API:** application programming interface
- **ALPR:** automatic license plate recognition
- **ANPR:** automatic number plate recognition
- **AWS:** Amazon Web Services
- **BGR:** Blue Green Red
- **CAPTCHA:** Completely Automated Public Turing test to tell Computers and Humans Apart
- **cd:** change directory
- **CV:** computer vision
- **DL:** deep learning
- **DL4CV:** *Deep Learning for Computer Vision with Python*
- **EAST:** efficient and accurate scene text detector
- **FPS:** frames per second
- **GCP:** Google Cloud Platform
- **GUI:** graphical user interface
- **HP:** Hewlett-Packard
- **ISO:** International Organization for Standardization
- **LCD:** liquid crystal display
- **LSTM:** long short-term memory
- **MICR:** magnetic ink character recognition
- **MRZ:** machine-readable zone
- **NLP:** natural language processing
- **NLTK:** Natural Language Toolkit
- **NMS:** non-maximum suppression
- **OCR:** optical character recognition
- **OpenCV:** Open Source Computer Vision Library
- **OSD:** orientation and script detection
- **PSM:** page segmentation method
- **PSM:** page segmentation mode
- **pwd:** present working directory
- **RGB:** Red Green Blue
- **ROI:** region of interest
- **segROI:** segment ROI
- **USB:** Universal Serial Bus
- **UX:** user experience
- **VM:** virtual machine

# 第1章

## 引言

我在2020年新冠病毒（COVID-19）大流行期间创作了这本书及其代码。

就在疫情蔓延到美国东海岸之前，我正计划创建几个简单的光学字符识别（OCR）项目，然后在PyImageSearch.com网站上发布一系列基础OCR教程。于是我坐下来，构思了这些项目，然后尝试开始——但我发现自己即使在处理*简单示例*时，也难以获得合理的OCR准确率。**我知道，如果我连快速上手OCR都感到困难，那么*像你这样的读者*也会遇到同样的困难。**

当我得出这个结论时，COVID-19已经全面爆发。生意变得冷清，没有度假的机会，晚上也没有酒吧或餐馆可去——我甚至无法去当地的漫画店取他们每周为我预留的漫画书！

除了看书和看无聊的真人秀节目，我无事可做，于是自然而然地投入越来越多的时间学习如何使用Tesseract应用OCR。然而，当我发现关于如何*正确*且*准确*地应用Tesseract OCR的资源*少之又少*时，我感到很惊讶。

随着我在这个领域越钻越深，每天积累更多的动力和知识，**我意识到，除了计划发布的OCR教程外，我还*应该*写一本关于这个主题的书。** 在本书之前，*没有*任何书籍或课程是从计算机视觉和深度学习从业者的角度来教授OCR的。大多数现有书籍采用学术方法，主要关注*理论*而非*实践实现*。

当然，教授理论本身没有错——对于学者和研究人员来说，这是必不可少的。**然而，我坚信*实践出真知*。为了有效地*学习*并*记住*你所学的内容：**

- 你需要亲自动手编写代码
- 你需要看到哪些方法*有效*、哪些*无效*的视觉示例
- 你需要模板化的示例，使你能够将OCR应用到自己的项目中
- 你需要一位能一步步指导你的老师

如果你正在阅读这本书，那么你很可能知道我是谁——我叫阿德里安·罗斯布罗克（Adrian Rosebrock）。我运营着PyImageSearch.com，这是网上最受欢迎的计算机视觉（CV）、深度学习（DL）和OpenCV（开源计算机视觉库）网站。**在本书中，我将教你Tesseract和OpenCV OCR。** 准备好了吗？那么让我们开始吧。

### 1.1 本书适合谁

本书适合像你一样的人（**开发者**、**学生**、**研究人员**和**爱好者**），他们希望学习如何成功地将OCR应用到自己的工作、研究和项目中。无论你目前在计算机视觉和OCR方面的经验水平如何，阅读本书后，你都将掌握解决OCR项目所需的知识。

### 1.2 我需要了解计算机视觉和OpenCV吗？

我*强烈建议*你在阅读本书之前，至少了解计算机视觉的基础知识和OpenCV库的基本原理。

我们将使用OpenCV来预处理和后处理OCR结果，因此具备一些OpenCV经验会大有裨益。如果你是OpenCV新手，我建议你阅读我的OpenCV训练营（http://pyimg.co/asw57 [1]）教程，以及我的书《*Practical Python and OpenCV*》，它将教你基础知识（http://pyimg.co/ppao [2]）。

在学习完这两个资源后，你将具备足够的知识来成功阅读本书。

### 1.3 我需要了解深度学习吗？

本书假设你具备机器学习和深度学习的基础知识，这意味着你*不必*理解每个深度学习算法/模型的内部工作原理。但是，你*确实*需要理解模型训练的基本过程和流程。

如果你是深度学习新手，我建议你阅读我的Keras/TensorFlow入门教程，这是我们本书中将主要使用的深度学习包（http://pyimg.co/by6hf [3]）。

为了更深入地理解应用于计算机视觉（CV）和图像理解（包括图像分类、目标检测和分割）的深度学习（DL），请务必阅读我的书《*Deep Learning for Computer Vision with Python*》（DL4CV）（http://pyimg.co/dl4cv [4]）。Keras的创建者弗朗索瓦·肖莱（François Chollet）说：

> “这本书是对计算机视觉实用深度学习的一次精彩、深入的探讨。我发现它是一本平易近人且令人愉快的读物：解释清晰且非常详细。你会发现许多其他书籍或大学课程中很少包含的实用技巧和建议。我强烈推荐它，无论是对从业者还是初学者。”

*至少*，你应该阅读我的Keras/TensorFlow入门教程。如果你有额外的时间和预算，DL4CV是任何对深度学习感兴趣的计算机视觉从业者的下一个合乎逻辑的步骤。

### 1.4 本书组织结构

本书采用线性组织结构，以循序渐进的方式教授OCR。

我们将从一个基本的、最简单的示例开始，使用Tesseract OCR引擎对示例图像应用OCR。我们将检查几个OCR准确率完美的样本图像——同时我们也会看一个结果糟糕的例子。你将能够使用这个模板作为自己项目的起点。

在此基础上，我们将建立Tesseract OCR基础知识，包括通过字符过滤提高准确率、确定和纠正方向，**以及最重要的，各种Tesseract页面分割方法（PSMs），这些方法可以*显著*提高准确率**。你需要知道*如何*以及*何时*使用它们，这正是本书将要教给你的。我们还将学习如何使用Tesseract和深度学习库（如Keras/TensorFlow）训练自定义OCR模型。

在本书结束时，你将掌握一套完整的OCR工具，使你能够成功应对遇到的任何挑战。

### 1.5 总结

我们生活在一个计算机视觉和深度学习的特殊时代——人工智能领域从未像现在这样触手可及。**本书的目标很简单：** 将你从一名OCR初学者，培养成一位能够*自信地*将OCR应用于项目的资深OCR从业者。

你准备好将自己转变为经验丰富的OCR从业者了吗？

请翻页，让我们开始吧！

# 第2章

## 什么是光学字符识别？

**光学字符识别**，简称**OCR**，用于描述将*文本图像*转换为*机器编码文本*的算法和技术（包括电子和机械的）。我们通常从*软件*的角度来理解OCR。也就是说，这些系统：

- i. 接受输入图像（扫描的、拍摄的或计算机生成的）
- ii. 自动检测文本并像人类一样“阅读”它
- iii. 将文本转换为机器可读格式，以便在更大的计算机视觉系统范围内进行搜索、索引和处理

然而，OCR系统也可以是*机械*和*物理*的。例如，你可能熟悉那些**在你书写时自动扫描你笔迹**的电子笔。写完后，你将笔连接到计算机（通过通用串行总线（USB）、蓝牙或其他方式）。然后，OCR软件分析智能笔记录的运动和图像，生成机器可读的文本。

如果你使用过*任何*OCR系统，无论是像Tesseract这样的软件还是物理OCR设备，你都知道OCR系统*远*非完美。但为什么会这样呢？表面上看，OCR是一个如此简单的概念，可以说是*整个*计算机视觉领域中最简单的。**获取文本图像并将其转换为机器可读文本，供软件处理**。然而，自20世纪60年代计算机视觉领域诞生以来[5]，研究人员在创建适用于通用用例的通用OCR系统方面*极其*艰难。

**简单的事实是OCR*很难*。**

人类通过书写进行交流的方式存在如此多的细微差别——我们面临自然语言处理（NLP）的所有问题，再加上计算机视觉系统在从图像中读取文本时永远无法达到100%的准确率。在噪声、书写风格、图像质量等方面存在太多变量。我们距离解决OCR问题还有很长的路要走。

如果OCR已经被解决，这本书就不会存在——你的第一次谷歌搜索就会带你找到那个能让你轻松、自信且准确地将OCR应用于项目的软件包。但现实世界并非如此。虽然我们在解决OCR问题方面做得越来越好，**但仍然需要熟练的从业者来理解如何操作现有的OCR工具**。这就是本书存在的原因——我迫不及待地想与你一起踏上这段旅程。

### 2.1 本章学习目标

在本章中，你将：

- i. 了解什么是OCR
- ii. 简要回顾OCR的历史
- iii. 探索OCR在现实世界中的常见应用
- iv. 了解OCR与方向和脚本检测（OSD）的区别，OSD是许多先进OCR引擎中的常见组件
- v. 了解图像预处理和后处理对提高OCR结果的重要性

### 2.2 OCR简介

我们将从OCR的简要历史开始本节，包括这个计算机视觉子领域是如何形成的。接下来，我们将回顾一些OCR的现实世界应用（其中一些我们将在本书的章节中构建）。然后，我们将简要讨论OSD的概念，这是任何OCR系统的基本组成部分。本章的最后一部分将介绍图像预处理和OCR结果后处理的概念，这是两种用于提高OCR准确性的常用技术。

#### 2.2.1 OCR简史

早期的OCR技术纯粹是机械的，可以追溯到1914年，当时“*伊曼纽尔·戈德堡开发了一种能够读取字符并将其转换为标准电报代码的机器*”[6, 7]。戈德堡在20世纪20年代和30年代继续他的研究，当时他开发了一个系统，用于在缩微胶片（缩小的文档，通常是电影、报纸、期刊等）中搜索字符，然后进行OCR。

1974年，雷·库兹韦尔和库兹韦尔计算机产品公司继续开发OCR系统，主要专注于创建“盲人阅读机”[8]。库兹韦尔的工作引起了行业领导者施乐公司的注意，他们希望进一步将该软件商业化，并开发用于文档理解的OCR应用程序。

惠普（HP）实验室在20世纪80年代开始研究Tesseract。惠普的工作在2005年被开源，迅速成为世界上最受欢迎的OCR引擎。**Tesseract库很可能就是你现在阅读这本书的原因。**

随着深度学习在2010年代彻底改变了计算机视觉领域（以及几乎所有其他计算机科学领域），OCR的准确性从一种称为长短期记忆（LSTM）网络的专用架构中获得了*巨大*的提升。

如今，在2020年代，我们看到OCR已经被谷歌、微软和亚马逊等科技巨头日益商业化，仅举几例[9, 10, 11]。我们生活在一个计算机科学领域的奇妙时代——我们从未拥有过如此强大和准确的OCR系统。但事实仍然是，这些OCR引擎*仍然*需要知识渊博的计算机视觉从业者来操作。**本书将教你如何做到这一点。**

#### 2.2.2 OCR的应用

OCR有许多应用，最初是为了给盲人创建阅读机[12]。自那时起，OCR应用已经*显著*发展，包括（但不限于）：

- 自动车牌识别（ALPR/ANPR）
- 交通标志识别
- 分析和破解网站上的验证码（全自动区分计算机和人类的图灵测试）
- 从名片中提取信息
- 自动读取护照的机读区（MRZ）和其他相关部分
- 从银行支票中解析路由号码、账号和货币金额
- 理解自然场景中的文本，例如你用智能手机拍摄的照片

如果输入图像中有文本，我们很可能可以对其应用OCR——*我们需要知道使用哪些技术！*

#### 2.2.3 方向和脚本检测

在详细讨论OCR之前，我们需要简要介绍**方向和脚本检测（OSD）**，我们将在第8章和第11章更详细地介绍。如果OCR是获取输入图像并返回*人类可读*和*机器可读*格式文本的过程，那么OSD就是分析图像以获取文本元数据的过程，**特别是*方向*和*脚本/书写风格***。

文本的**方向**是输入中文本的角度（以度为单位）。为了获得更高的OCR准确率，我们可能需要应用OSD来确定文本方向，对其进行校正，然后应用OCR。

脚本和书写风格是指用于书面和打字交流的一组字符和符号。我们大多数人都熟悉拉丁字符，它们构成了许多欧洲和西方国家使用的字符和符号；然而，还有*许多*其他形式的书写风格被*广泛使用*，包括阿拉伯语、希伯来语、中文等。拉丁字符与阿拉伯语*非常*不同，而阿拉伯语又与汉字（一种使用汉字的日语书写系统）不同。

OCR系统能够针对特定脚本或书写系统做出的任何规则、启发式或假设，都会使OCR引擎在应用于给定脚本时*更加准确*。因此，我们可以将OSD信息作为提高OCR准确性的前奏。

再次强调，我们将在第8章和第11章更详细地介绍OSD。

#### 2.2.4 预处理和后处理的重要性

许多OCR引擎（无论是Tesseract还是基于云的API）在你能应用计算机视觉和图像处理技术来清理图像时会更准确。

例如，考虑图2.1。作为人类，我们可以在图2.1*（左上）*中看到文本“12-14”，但如果你将同一张图像通过Tesseract OCR引擎运行，你会得到“12:04”*（下方）*。

然而，如果你应用一些基本的图像处理操作，如阈值处理、距离变换和形态学操作，你最终会得到一张清晰的图像（图2.1，*右上*）。当我们把清理后的图像通过Tesseract时，我们正确地获得了文本“12-14”（更多细节请参见第12章）。

我看到计算机视觉和深度学习从业者犯的最常见的错误之一是，他们*假设*他们使用的OCR引擎*也是*一个能够*自动*清理图像的通用图像处理器。得益于Tesseract OCR引擎的进步，OCR系统*可以*进行自动分割和页面分析；然而，这些系统*远*未达到人类的智能水平，人类几乎能瞬间解析复杂背景下的文本。

![](img/2eab67832f74a1787680aac4e4425bcf_22_0.png)

**图 2.1.** *左上：* 原始图像；*右上：* 清理后的图像；*下方：* 终端输出显示“12:04”而非“12-14”。

**OCR引擎应被视为四年级学生，他们能够阅读文本，但经常需要正确的引导。**

作为计算机视觉和深度学习从业者，*你*有责任运用你的CV/DL知识来*辅助*OCR引擎。请记住，如果文本经过适当的清理和分割，OCR系统识别起来会*容易得多*。

**你还应该考虑对OCR识别的文本进行后处理。** OCR系统永远不会100%准确，因此你应该假设会有一些错误。为此，问问自己是否可以应用规则和启发式方法。一些需要考虑的示例问题：

- 我能否应用自动拼写检查来纠正OCR过程中拼写错误的单词？
- 我能否利用正则表达式来确定输出OCR数据中的模式，并*仅*提取我感兴趣的信息（例如，发票上的日期或价格）？
- 我能否利用我的领域知识创建启发式方法，自动为我纠正OCR识别的文本？

创建一个成功的OCR应用程序，既是科学，也是艺术——在本文的其余部分，我将教你这两方面，将你从OCR初学者转变为经验丰富的OCR从业者。

### 2.3 总结

在本章中，你了解了光学字符识别（OCR）领域。根据我的经验，我可以证明**OCR表面上看起来很简单，但当你需要开发一个可工作的系统时，它绝对是一个*充满挑战*的领域。** 请记住，计算机视觉领域已经存在了*超过50年*，但研究人员尚未创建出高度准确的通用OCR系统。通过主要的云服务提供商API，我们当然正在接近目标，但我们还有很长的路要走。

在本文中，我将指导你熟练掌握OCR工具和方法。最终，你将能够成功地将OCR应用于你的项目。

让我们深入Tesseract和OCR的世界吧！

# 第3章

## OCR的工具、库和包

在构建我们的光学字符识别（OCR）项目之前，我们首先需要熟悉可用的OCR工具。

本章将回顾我们将贯穿本文使用的主要OCR引擎、软件和API。这些工具将作为我们构建OCR项目所需的基础。

在本文结束时，你将能够熟练使用所有这些工具，最重要的是，能够在将OCR应用于你的应用程序时使用它们。

### 3.1 章节学习目标

在本章中，你将：

- i. 发现Tesseract OCR引擎，世界上最流行的OCR包
- ii. 学习如何使用Python和`pytesseract`库与Tesseract进行推理
- iii. 理解计算机视觉和图像处理算法对OCR准确性的影响
- iv. 发现可用于OCR的基于云的API

### 3.2 OCR工具和库

我们将从简要讨论Tesseract OCR引擎开始本章，这是一个最初在1980年代开发的OCR包，此后经历了多次修订和更新，现在是世界上最流行的OCR系统。

当然，如果Tesseract只能作为命令行工具使用，那它并没有太大帮助——我们需要编程语言的API来与之交互。幸运的是，几乎*每种*流行的编程语言（Java、C/C++、PHP等）都有Tesseract绑定，但我们将使用Python编程语言。

Python不仅是一种易于（且宽容）编码的语言，而且被许多计算机视觉和深度学习从业者使用，非常适合OCR。为了通过Python与Tesseract OCR引擎交互，我们将使用`pytesseract`。然而，Tesseract和`pytesseract`本身并不足够。OCR的准确性往往*严重依赖*于我们“清理”输入图像的效果，使Tesseract更容易对其进行OCR。

为了清理和预处理我们的图像，我们将使用OpenCV，这是计算机视觉和图像处理的*事实标准*库。我们还将使用机器学习和深度学习Python库，包括scikit-learn、scikit-image、Keras、TensorFlow等，来训练我们自定义的OCR模型。最后，我们将简要回顾基于云的OCR API，这些API将在本文后面介绍。

#### 3.2.1 Tesseract

Tesseract OCR引擎最初由惠普（HP）实验室在1980年代作为闭源软件开发。HP将Tesseract用于他们的OCR项目，大部分Tesseract软件是用C编写的。然而，在Tesseract最初开发时，*很少*对软件进行更新、修补或包含新的最先进OCR算法。Tesseract虽然仍在使用，但在2005年开源之前基本上处于休眠状态。然后，Google从2006年开始赞助Tesseract的开发[13]。你可能在图3.1中认出Tesseract的标志。

![](img/2eab67832f74a1787680aac4e4425bcf_25_0.png)

**图 3.1.** Tesseract OCR标志。

在2000年代末，传统的Tesseract用户和Google的赞助相结合，为该项目注入了新的活力，使得OCR软件得以更新、修补并添加新功能。**最突出的新功能出现在2018年10月，当时发布了Tesseract v4，包括一个基于长短期记忆（LSTM）网络的新型深度学习OCR引擎**[14]。新的LSTM引擎提供了*显著的准确性提升*，使得即使在不良、非理想条件下也能准确地进行OCR文本识别。

此外，新的LSTM引擎在超过123种语言上进行了训练，使得OCR识别*英语以外*的语言（包括基于文字的语言，如中文、阿拉伯文等）变得更加容易。Tesseract长期以来一直是开源OCR的*事实标准*，随着v4的发布，我们现在看到*更多*的计算机视觉开发者使用这个工具。**如果你有兴趣学习如何将OCR应用于你的项目，你需要知道如何操作Tesseract OCR引擎。**

#### 3.2.2 Python

我们将使用Python编程语言[15]进行本文中的所有示例。Python是一种易于学习的语言。它也是计算机视觉、机器学习和深度学习*使用最广泛的语言*——这意味着我们所需的任何额外的计算机视觉/深度学习功能只需一个`import`语句即可获得。由于OCR本质上是一个计算机视觉问题，使用Python编程语言是自然的选择。

#### 3.2.3 PyTesseract

PyTesseract[16]是由Matthias Lee[17]开发的Python包，他是一位计算机科学博士，专注于软件工程性能。PyTesseract库是一个与`tesseract`命令行二进制文件接口的Python包。只需一两个函数调用，我们就可以轻松地将Tesseract OCR应用于我们的OCR项目。

#### 3.2.4 OpenCV

为了提高我们的OCR准确性，我们需要利用计算机视觉和图像处理来“清理”我们的输入图像，使Tesseract更容易正确地OCR图像中的文本。

为了方便我们的计算机视觉和图像处理操作，我们将使用OpenCV库，这是计算机视觉和图像处理的*事实标准*[18]。OpenCV库提供了Python绑定，使其自然地融入我们的OCR生态系统。OpenCV的标志如图3.2所示。

如果你是OpenCV库的新手，我建议你阅读我的OpenCV Bootcamp教程（http://pyimg.co/asw57 [1]），以及*Practical Python*和*OpenCV*（http://pyimg.co/ppao [2]），这是我通过OpenCV库介绍计算机视觉和图像处理的书籍。这两个资源将为你提供足够的OpenCV知识，以便在构建OCR项目时取得成功。

#### 3.2.5 Keras、TensorFlow 和 scikit-learn

有时，仅应用基础的计算机视觉和图像处理操作不足以获得足够的 OCR 准确度。当这种情况出现时，我们就需要应用机器学习和深度学习。

scikit-learn 库是使用 Python 训练机器学习模型时的标准工具包。Keras 和 TensorFlow 则为我们提供了易于使用的 API，以发挥深度学习的全部威力。你可以在图 3.3 中看到这些工具的标志。

如果你是机器学习和深度学习的新手，我建议你学习 PyImageSearch Gurus 课程 (http://pyimg.co/gurus [19]) 中的课程，或者阅读我广受欢迎的深度学习书籍《*Python 计算机视觉深度学习*》(http://pyimg.co/dl4cv [4])。

#### 3.2.6 云端 OCR API

有时，无论进行多少图像处理/清理，或者组合使用多少 Tesseract 选项，都无法获得准确的 OCR 结果：

- 也许 Tesseract 从未在你输入图像中的字体上进行过训练
- 也许没有现成的预训练模型能够正确识别你图像中的文本位置
- 或者，开发一个自定义 OCR 流程可能需要你付出太多努力，而你正在寻找一条捷径

当这类情况出现时，你应该考虑使用基于云的 OCR API，例如 Microsoft Azure Cognitive Services、Amazon Rekognition 和 Google Cloud Platform (GCP) API。流行 API 的标志如图 3.4 所示。这些 API 在*海量*文本数据集上进行过训练，有可能让你以*极少*的努力就能准确地对复杂图像进行 OCR。

当然，缺点在于：

i. 这些是付费 API，意味着你需要付费才能使用它们
ii. 需要互联网连接才能向它们提交图像并获取结果
iii. 网络连接意味着从提交图像到获得 OCR 结果之间会存在延迟，这可能使其无法用于实时应用
iv. 你无法“拥有”整个 OCR 流程。你将被锁定在用于 OCR 的供应商那里。

话虽如此，这些 OCR API 在开发你的 OCR 项目时可以*非常有用*，因此我们将在本书后面的部分介绍它们。

### 3.3 总结

在本章中，你了解了本书中将使用的工具、编程语言和库的概览。如果你觉得可用的工具数量让你感到不知所措，*别担心*，我们将系统地逐步讲解每一个工具，将你的知识从 OCR 初学者提升到能够自信地将 OCR 应用于自己项目的资深从业者。在下一章中，你将通过使用 Tesseract 创建你的第一个 OCR 项目来开始建立这种信心。

# 第 4 章

## 安装 OCR 工具、库和包

既然我们已经有机会回顾了本书中将使用的计算机视觉、深度学习和 OCR 工具，接下来让我们开始*配置*用于 OCR 的开发环境。一旦你的机器配置完成，我们就可以开始编写 Python 代码来执行 OCR，为你开发自己的 OCR 应用程序铺平道路。

### 4.1 本章学习目标

在本章中，你将：

i. 学习如何在你的机器上安装 Tesseract OCR 引擎
ii. 学习如何创建 Python 虚拟环境（Python 开发中的最佳实践）
iii. 安装运行本书示例（以及开发你自己的 OCR 项目）所需的必要 Python 包

### 4.2 OCR 开发环境配置

在本节的第一部分，你将学习如何在你的系统上安装 Tesseract OCR 引擎。然后，你将学习如何创建 Python 虚拟环境，并安装 OpenCV、PyTesseract 以及所有其他用于 OCR、计算机视觉和深度学习的必要 Python 库。

#### 4.2.1 关于安装说明的说明

Tesseract OCR 引擎已经存在了 30 多年。Tesseract OCR 的安装说明相当稳定。因此，我已将步骤包含在本书中。

话虽如此，操作系统和支持库*可以*并且*确实*会发生变化。要获取最新的安装说明，请务必参考本书的配套网站 ([http://pyimg.co/ocrvm](http://pyimg.co/ocrvm))，该网站将始终提供最新的安装指南。

那么，让我们在你的系统上安装 Tesseract OCR 引擎吧！

#### 4.2.2 安装 Tesseract

在本节中，你将学习如何在你的机器上安装 Tesseract。

##### 4.2.2.1 在 macOS 上安装 Tesseract

如果你使用 Homebrew 包管理器 ([https://brew.sh](https://brew.sh) [20])，在 macOS 上安装 Tesseract OCR 引擎相当简单。

如果尚未安装，请使用上面的链接在你的系统上安装 Homebrew。

然后，你只需使用 `brew` 命令安装 Tesseract：

```
$ brew install tesseract
```

只要上述命令没有报错退出，你现在应该已经在你的 macOS 机器上安装了 Tesseract。

##### 4.2.2.2 在 Ubuntu 上安装 Tesseract

在 Ubuntu 18.04 上安装 Tesseract 很简单——我们只需要使用 `apt-get`：

```
$ sudo apt install tesseract-ocr
```

`apt-get` 包管理器将自动安装 Tesseract 所需的任何先决条件库或包。

##### 4.2.2.3 在 Windows 上安装 Tesseract

请注意，PyImageSearch 团队和我*不*正式支持 Windows，使用我们预配置的 Jupyter/Colab Notebooks 的客户除外，你可以在 http://pyimg.co/bookweeklylearning 找到这些笔记本。这些笔记本可以在所有环境中运行，包括 macOS、Linux 和 Windows。

**我们反而建议使用基于 Unix 的机器，例如 Linux/Ubuntu 或 macOS**，这两者都更适合开发计算机视觉、深度学习和 OCR 项目。

话虽如此，如果你希望在 Windows 上安装 Tesseract，我们建议你遵循 Tesseract 团队整理的官方 Windows 安装说明：http://pyimg.co/cl46k。

但再次请注意，如果你在使用 Windows 时遇到问题，我们将无法为你提供支持。

##### 4.2.2.4 在 Raspberry Pi OS 上安装 Tesseract

从技术上讲，*可以*在你的 Raspberry Pi 的 Raspberry Pi OS 操作系统上安装 Tesseract；然而，这个过程有点繁琐且容易出错。

我们没有在本书中包含 Tesseract 和 Raspberry Pi OS 的说明（这些说明肯定会随时间变化），而是选择将这些安装说明放在本书的配套网站上，以确保安装指南能够保持最新。

你可以在这里访问 Tesseract 和 Raspberry Pi OS 的安装说明：http://pyimg.co/ocrpi。

##### 4.2.2.5 验证你的 Tesseract 安装

假设你已成功在你的操作系统上安装了 Tesseract，你可以使用 `tesseract` 命令来验证 Tesseract 是否已安装：

```
$ tesseract -v
tesseract 4.1.1
 leptonica-1.79.0
  libgif 5.2.1 : libjpeg 9d : libpng 1.6.37 : libtiff 4.1.0 : zlib 1.2.11
  libwebp 1.1.0 : libopenjp2 2.3.1
 Found AVX2
 Found AVX
 Found FMA
 Found SSE
```

你的输出应该与我的类似。

#### 4.2.3 为 OCR 创建 Python 虚拟环境

Python 虚拟环境是 Python 开发的最佳实践，我们建议使用它们以获得更可靠的开发环境。

安装 Python 虚拟环境所需的必要包，以及创建你的第一个 Python 虚拟环境，可以在 PyImageSearch 博客上的 *pip Install OpenCV* 教程 (http://pyimg.co/y8t7m [21]) 中找到。我们建议你按照该教程创建你的第一个 Python 虚拟环境。

#### 4.2.4 安装 OpenCV 和 PyTesseract

现在你的 Python 虚拟环境已经创建并准备就绪，我们可以安装 OpenCV 和 PyTesseract，后者是与 Tesseract OCR 引擎交互的 Python 包。

两者都可以使用以下命令安装：

```
$ workon <name_of_your_env> # 如果使用虚拟环境则需要
$ pip install numpy opencv-contrib-python
$ pip install pytesseract
```

接下来，我们将安装 OCR、计算机视觉、深度学习和机器学习所需的其他 Python 包。

#### 4.2.5 安装其他计算机视觉、深度学习和机器学习库

现在让我们安装一些其他支持性的计算机视觉和机器学习/深度学习包，这些包将在本书的其余部分中用到：

```
$ pip install pillow scipy
$ pip install scikit-learn scikit-image
$ pip install imutils matplotlib
$ pip install requests beautifulsoup4
$ pip install h5py tensorflow textblob
```

这个列表可能会随时间变化，因此请务必参考本书的配套网站 (http://pyimg.co/ocrvm)，以获取最新的安装说明。

#### 4.2.6 用于OCR的预配置虚拟机

配置你的开发机器可能是一个耗时且繁琐的过程，*尤其*当你刚接触计算机视觉、深度学习和OCR领域时。

你购买本书时，包含了一个预配置的Ubuntu VirtualBox虚拟机（VM），其中已预装了本书所需的所有必要库和包。

你只需：

- i. 下载与你购买相关的`VirtualMachine.zip`文件
- ii. 安装VirtualBox软件（http://pyimg.co/9pvc7）（该软件可在macOS、Linux和*Windows*上运行）
- iii. 安装VirtualBox扩展包
- iv. 将虚拟机导入VirtualBox
- v. 启动虚拟机

只要你有快速的互联网连接，你可以在五分钟内使用虚拟机并开始运行OCR。

**此外，如果你在配置开发环境时遇到任何问题，我们*强烈建议*使用虚拟机来入门。** 你总可以稍后回到你的开发环境并进行调试。

不要让开发环境配置问题阻碍你学习OCR——**现在就使用虚拟机开始吧！**

### 4.3 总结

在本章中，你学习了如何在你的机器上安装Tesseract OCR引擎。你还学习了如何安装执行OCR、计算机视觉和图像处理所需的Python包。

既然你的开发环境已经配置好，我们将在下一章编写OCR代码！

# 第5章

## 你的第一个Tesseract OCR项目

我第一次使用Tesseract光学字符识别（OCR）引擎是在我大学本科期间。

我当时正在上我的第一门计算机视觉课程。我们的教授希望我们为最终项目研究一个具有挑战性的计算机视觉课题，扩展现有研究，然后撰写一篇关于我们工作的正式论文。我很难决定一个项目，所以我去见了教授，他是一位经常从事计算机视觉和机器学习在医学应用方面的海军研究员。他建议我研究*自动处方药识别*，即自动识别图像中处方药的过程。我思考了片刻，然后回答：

> “难道你不能直接OCR药片上的印记来识别它吗？”

我仍然记得我教授脸上的表情。

他笑了，嘴角左边露出一丝微笑，知道我将要遇到的问题，并回答说*“要是那么简单就好了。但你很快就会明白的。”*

然后我回到家，立即开始使用Tesseract库，阅读手册/文档，并尝试通过命令行OCR一些示例图像。但我发现自己很吃力。有些图像被正确OCR了，而另一些则返回了完全无意义的内容。

## 为什么OCR这么难？为什么我如此挣扎？

我花了一整晚，熬夜到深夜，继续用各种图像测试Tesseract——我绞尽脑汁，也无法分辨出Tesseract能正确OCR的图像与失败的图像之间的规律。*这到底是什么黑魔法？！*

不幸的是，我看到许多计算机视觉从业者在刚开始学习OCR时也有同样的感觉——也许你自己也感受过：

- i. 你在你的机器上安装了Tesseract
- ii. 你按照通过Google搜索找到的教程中的几个基本示例操作
- iii. 示例返回了正确的结果
- iv. ……但当你将相同的OCR技术应用于你的图像时，你得到了不正确的结果

听起来很熟悉？

问题在于这些教程没有系统地教授OCR。它们会向你展示*如何*做，但不会向你展示*为什么*——这个关键信息能让你辨别OCR问题中的规律，从而正确地解决它们。

在本章中，你将构建你的第一个OCR项目。它将作为你执行OCR所需的“基础”Python脚本。在本书中，我们将扩展本章所学的内容，执行各种图像预处理技术，添加各种功能，并在此基础上获得更高的OCR准确率。在此过程中，我将指出我们*如何*完成这些任务以及*为什么*这样做。

**在本书结束时，你将有信心将OCR应用到你的项目中。**

让我们开始吧。

### 5.1 章节学习目标

在本章中，你将：

- i. 获得使用Tesseract对图像进行OCR的实践经验
- ii. 学习如何将`pytesseract`包导入你的Python脚本
- iii. 使用OpenCV从磁盘加载输入图像
- iv. 通过`pytesseract`库将图像传递给Tesseract OCR引擎
- v. 将OCR后的文本结果显示到我们的终端

### 5.2 Tesseract入门

在本章的第一部分，我们将回顾本项目的目录结构。然后，我们将实现一个简单的Python脚本，该脚本将：

- i. 通过OpenCV从磁盘加载输入图像
- ii. 通过Tesseract和`pytesseract`对图像进行OCR
- iii. 将OCR后的文本显示到我们的屏幕上

我们将在本章结束时讨论OCR后的文本结果。

#### 5.2.1 项目结构

```
|-- pyimagesearch_address.png
|-- steve_jobs.png
|-- whole_foods.png
|-- first_ocr.py
```

我们的第一个项目在组织方式上非常直接。在章节目录中，你会找到三个用于OCR测试的示例PNG图像和一个名为`first_ocr.py`的Python脚本。

让我们在下一节直接深入我们的Python脚本。

#### 5.2.2 使用Tesseract进行基本OCR

让我们开始你的第一个Tesseract OCR项目！打开一个新文件，命名为`first_ocr.py`，并插入以下代码：

```python
# import the necessary packages
import pytesseract
import argparse
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input image to be OCR'd")
args = vars(ap.parse_args())
```

你在这个脚本中注意到的第一个Python `import`是`pytesseract`（[http://pyimg.co/7faq2](http://pyimg.co/7faq2) [16]），这是一个Python绑定，直接与运行在你系统上的Tesseract OCR应用程序连接。`pytesseract`的强大之处在于我们能够与Tesseract交互，而不是像在`pytesseract`出现之前那样依赖丑陋的`os.cmd`调用。得益于其强大和易用性，我们将在本书中经常使用`pytesseract`！

> **注5.1。** *请参考第3章，其中根据需要讨论了OCR所需的工具、库和包。我的团队提供了两个预加载和预配置的环境，其中包含Tesseract、PyTesseract以及一整套其他开源软件，以最大化你的学习体验。第一个环境是用于在本地机器上使用的虚拟机（VM）VirtualBox。第二个环境是用于在亚马逊网络服务（AWS）上使用的亚马逊机器镜像（AMI），用于我们的一些章节，这些章节需要比VM VirtualBox所能提供的更密集的资源。我强烈建议你使用VM和AMI来专注于学习OCR和计算机视觉，而不是练习成为你计算机的系统管理员。我的团队投入了大量时间和精力来创建VM和AMI，以确保每个预配置环境与所有书籍章节完全兼容。请充分利用这些资源！本书发布时，详细信息将在本书的配套网站上提供。*

我们的脚本使用Python的`argparse`接口需要一个命令行参数。通过在执行此示例脚本时直接在终端中提供`--image`参数和图像文件路径值，Python将动态加载你选择的图像。我在本章的项目目录中提供了三个示例图像供你使用。我也强烈鼓励你尝试通过这个Python示例脚本使用Tesseract来OCR你的图像！

现在我们已经处理了导入和唯一的命令行参数，让我们进入有趣的部分——使用Python进行OCR：

```python
# load the input image and convert it from BGR to RGB channel
# ordering
image = cv2.imread(args["image"])
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# use Tesseract to OCR the image
text = pytesseract.image_to_string(image)
print(text)
```

这里，**第14行和第15行**从磁盘加载我们的输入`--image`并交换颜色通道顺序。**Tesseract期望RGB格式的图像**；然而，OpenCV以BGR顺序加载图像。这不是问题，因为我们可以使用OpenCV的`cv2.cvtColor`调用来修复它——只是要特别注意何时使用RGB（红绿蓝）与BGR（蓝绿红）。

## 5.2. Tesseract 入门

> **备注 5.2.** *我还想指出，很多时候你在网络上看到的 Tesseract 示例，会使用 `PIL` 或 `pillow` 来加载图像。这些包以 RGB 格式加载图像，因此不需要转换步骤。*

最后，**第 18 行**对我们的输入 RGB `image` 执行 OCR，并将结果作为字符串存储在 `text` 变量中。

既然 `text` 现在是一个字符串，我们可以将其传递给 Python 内置的 `print` 函数，并在终端中查看结果（**第 19 行**）。本书后续的示例将解释如何用文本本身标注输入图像（即，使用 OpenCV 将 `text` 结果叠加到输入 `--image` 的副本上，并在屏幕上显示）。

我们完成了！

等等，真的吗？

哦，是的，如果你没注意到的话，使用 PyTesseract 进行 OCR 就像调用一个函数那么简单，前提是你已经以正确的 RGB 顺序加载了图像。那么现在，让我们检查一下结果，看看它们是否符合我们的预期。

#### 5.2.3 Tesseract OCR 结果

让我们测试一下新实现的 Tesseract OCR 脚本。打开你的终端，并执行以下命令：

```
$ python first_ocr.py --image pyimagesearch_address.png
PyImageSearch
PO Box 17598 #17900
Baltimore, MD 21297
```

在图 5.1 中，你可以看到我们的输入图像，它在灰色、略带纹理的背景上包含了 PyImageSearch 的地址。正如命令和终端输出所示，Tesseract 和 `pytesseract` 都正确地 OCR 了文本。

![](img/2eab67832f74a1787680aac4e4425bcf_40_0.png)

**图 5.1.** 一张略有噪点的 PyImageSearch 公司地址图片。

让我们尝试另一张图片，这次是史蒂夫·乔布斯的旧名片：

```
$ python first_ocr.py --image steve_jobs.png
Steven P. Jobs
Chairman of the Board

Apple Computer, Inc.

20525 Mariani Avenue, MS: 3K
Cupertino, California 95014
408 973-2121 or 996-1010.
```

图 5.2 中史蒂夫·乔布斯的名片被正确 OCR *尽管*输入图像存在一些扫描文档 OCR 中常见的困难，包括：

- 纸张因年代久远而泛黄
- 图像上的噪点，包括斑点
- 文字开始褪色

![](img/2eab67832f74a1787680aac4e4425bcf_41_0.png)

**图 5.2.** 包含公司地址的史蒂夫·乔布斯 Apple Computer Inc. 名片。图片来源：http://pyimg.co/sjbiz。

尽管存在所有这些挑战，Tesseract 仍然能够正确 OCR 这张名片。但这引出了一个问题——**OCR *真的这么简单*吗？** 我们只需要打开一个 Python shell，导入 `pytesseract` 包，然后对输入图像调用 `image_to_string` 就行了吗？不幸的是，OCR 并没有那么简单（如果真是这样，这本书就没有必要了）。举个例子，让我们将相同的 `first_ocr.py` 脚本应用于一张更具挑战性的 Whole Foods 收据照片：

```
$ python first_ocr.py --image whole_foods.png
aie WESTPORT CT 06880

yHOLE FOODS MARKE
399 post RD WEST ~ ;

903) 227-6858

BACON LS NP

365
pacon LS N
```

图 5.3 中的 Whole Foods 杂货店收据使用 Tesseract 没有被正确 OCR。你可以看到 Tesseract 输出了一堆乱码。在本书后续内容中，你将学习如何 OCR 这些具有挑战性的图像——**最终学会如何构建自己的完整 OCR 项目！**

![](img/2eab67832f74a1787680aac4e4425bcf_42_0.png)

**图 5.3.** 一张 Whole Foods 杂货店收据。这张图片对 Tesseract 构成了有趣的挑战，我们将在接下来的章节中克服这些挑战。

### 5.3 总结

在本章中，你使用了 Tesseract OCR 引擎、`pytesseract` 包（用于与 Tesseract OCR 引擎交互）和 OpenCV 库（用于从磁盘加载输入图像）创建了你的第一个 OCR 项目。

然后，我们将基本的 OCR 脚本应用于三个示例图像。我们的基本 OCR 脚本对前两个图像有效，但对最后一个图像效果极差。那么，这是为什么呢？为什么 Tesseract 能*完美地* OCR 前两个示例，却在第三个图像上*彻底失败*？秘密在于图像预处理步骤，以及底层的 Tesseract 模式和选项。

在整本书中，你将学习如何像真正的 OCR 从业者一样操作 Tesseract OCR 引擎——但一切都始于第一步。

恭喜你开始了这段旅程！我迫不及待地想在我们学习更多内容时陪伴你。

# 第 6 章

## 使用 Tesseract 检测和 OCR 数字

在上一章中，我们实现了我们的第一个 OCR 项目。我们看到 Tesseract 在一些图像上效果很好，但在其他示例上返回了完全无意义的内容。成为一名成功的 OCR 从业者的一部分就是认识到，当你看到 Tesseract 输出这种乱码、无意义的内容时，这意味着 (1) 你的图像预处理技术和 (2) 你的 Tesseract OCR 选项的某种组合是不正确的。

Tesseract 是一个工具，就像任何其他软件包一样。就像数据科学家不能简单地将数百万条客户购买记录导入 Microsoft Excel 并期望 Excel *自动*识别购买模式一样，**期望 Tesseract 自动弄清楚你需要 OCR 什么并正确输出是不现实的。**

相反，你应该学习如何为手头的任务正确配置 Tesseract。例如，假设你被要求创建一个计算机视觉应用程序来**自动 OCR 名片上的电话号码。**

你会如何构建这样一个项目？你会尝试 OCR *整个*名片，然后使用正则表达式和后处理模式识别的组合来解析出数字吗？

或者你会退后一步，审视 Tesseract OCR 引擎本身——**是否可以告诉 Tesseract *只* OCR 数字？**

事实证明是可以的。这就是我们本章将要介绍的内容。

### 6.1 本章学习目标

在本章中，你将：

- i. 获得从输入图像 OCR 数字的实践经验
- ii. 扩展我们之前的 OCR 脚本以处理数字识别
- iii. 学习如何配置 Tesseract 仅 OCR 数字
- iv. 通过 `pytesseract` 库将此配置传递给 Tesseract

### 6.2 使用 Tesseract 进行数字检测和识别

在本章的第一部分，我们将回顾数字检测和识别，包括我们可能希望*仅* OCR 数字的现实世界问题。然后，我们将回顾我们的项目目录结构，并向你展示如何使用 Tesseract 进行数字检测和识别。我们将通过回顾我们的数字 OCR 结果来结束本章。

#### 6.2.1 什么是数字检测和识别？

顾名思义，数字识别是 OCR 并*仅*识别数字的过程，有意忽略其他字符。数字识别通常应用于现实世界的 OCR 项目（其中一些可以在图 6.1 中看到），包括：

- 从名片中提取信息
- 构建智能水表读数器
- 银行支票和信用卡 OCR

我们的目标是“穿透”非数字字符的“噪音”。我们将“聚焦”于数字。幸运的是，一旦我们向 Tesseract 提供正确的参数，完成这个数字识别任务就相对容易了。

![](img/2eab67832f74a1787680aac4e4425bcf_46_0.png)

#### 6.2.2 项目结构

让我们回顾一下这个项目的目录结构：

```
|-- apple_support.png
|-- ocr_digits.py
```

我们的项目包含一个测试图像（`apple_support.png`）和我们的 `ocr_digits.py` Python 脚本。该脚本接受一个图像和一个可选的“仅数字”设置，并相应地报告 OCR 结果。

#### 6.2.3 使用 Tesseract 和 OpenCV OCR 数字

我们现在准备好使用 Tesseract OCR 数字了。打开一个新文件，将其命名为 `ocr_digits.py`，并插入以下代码：

#### 6.2.4 数字OCR结果

现在我们已准备好使用Tesseract进行数字OCR。

打开终端并执行以下命令：

```
$ python ocr_digits.py --image apple_support.png
1-800-275-2273
```

作为`ocr_digits.py`脚本的输入，我们提供了一张类似名片的示例图片，其中包含文本"*Apple Support*"以及相应的电话号码（图6.2）。我们的脚本能够正确识别电话号码，将其显示在终端中，同时忽略"*Apple Support*"文本。

![](img/2eab67832f74a1787680aac4e4425bcf_48_0.png)

**图6.2.** Apple支持部门的名片。

通过命令行或使用`image_to_string`函数使用Tesseract的一个问题是，很难调试Tesseract*如何*得出最终输出。

一旦我们积累了更多使用Tesseract OCR引擎的经验，我们将转向可视化调试，并最终通过置信度/概率分数过滤掉无关字符。目前，请注意我们提供给Tesseract以实现目标（即数字识别）的选项和配置。

如果你想OCR*所有字符*（而不仅限于数字），可以将`--digits`命令行参数设置为≤0的任何值：

```
$ python ocr_digits.py --image apple_support.png --digits 0
a
Apple Support
1-800-275-2273
```

注意"*Apple Support*"文本现在与电话号码一起包含在OCR输出中。**但输出中的那个"a"是怎么回事？它从哪里来的？**

我们将在第14章学习如何定位文本和可视化调试OCR输出。输出中的"a"是Tesseract将Apple标志*顶部*的叶子误认为是字母（图6.3）。

![](img/2eab67832f74a1787680aac4e4425bcf_49_0.png)

**图6.3.** Apple标志*顶部*的叶子使Tesseract误认为是字母。

### 6.3 总结

在本章中，你学习了如何配置Tesseract和`pytesseract`以仅OCR*数字*。然后我们扩展了第5章的Python脚本来处理数字OCR。

在本书中，你将需要密切关注我们提供给Tesseract的`config`和`options`。通常，能否成功将OCR应用于Tesseract项目取决于提供正确的配置集。

在下一章中，我们将继续探索Tesseract选项，学习如何对自定义字符集进行白名单和黑名单设置。

# 第7章

## 使用Tesseract进行字符白名单和黑名单设置

在上一章中，你学习了如何从输入图像中仅OCR*数字*。但如果你想对字符过滤过程进行更细粒度的控制呢？

例如，在构建发票应用程序时，你可能不仅需要提取数字和字母，还需要提取特殊字符，如美元符号、小数分隔符（即句点）和逗号。为了获得更细粒度的控制，我们可以应用**白名单**和**黑名单**，这正是本章的主题。

### 7.1 章节学习目标

在本章中，你将学习：

- i. 白名单和黑名单的区别
- ii. 白名单和黑名单如何用于OCR问题
- iii. 如何使用Tesseract应用白名单和黑名单

### 7.2 用于OCR的字符白名单和黑名单

在本章的第一部分，我们将讨论白名单和黑名单的区别，这是使用Tesseract进行OCR时两种常见的字符过滤技术。然后，我们将回顾我们的项目并实现一个可用于白名单/黑名单过滤的Python脚本。接着，我们将检查字符过滤工作的结果。

#### 7.2.1 什么是白名单和黑名单？

为了说明白名单和黑名单的工作原理，让我们考虑一位在Google工作的系统管理员。Google是全球*最*受欢迎的网站[22]——互联网上几乎每个人都使用Google——但随着其流行度而来的是可能试图攻击它、使其服务器瘫痪或破坏用户数据的恶意用户。**系统管理员需要*黑名单*行为恶意的IP地址，同时允许所有其他有效的传入流量。**

现在，假设这位系统管理员需要为Google自己的内部使用和测试配置一个开发服务器。**这位系统管理员需要阻止所有传入的IP地址，*除了*Google开发者的*白名单*IP地址。**

用于OCR目的的字符白名单和黑名单概念是相同的。**白名单指定了OCR引擎*仅*允许识别的字符列表——如果字符不在白名单上，它*不能*包含在输出OCR结果中。**

白名单的反面是黑名单。**黑名单指定了*在任何情况下*都不能包含在输出中的字符。**

在本章的其余部分，你将学习如何使用Tesseract应用白名单和黑名单。

#### 7.2.2 项目结构

让我们从回顾本章的目录结构开始：

```
|-- invoice.png
|-- pa_license_plate.png
|-- whitelist_blacklist.py
```

本章将实现`whitelist_blacklist.py` Python脚本，并使用两张图片——一张发票和一张车牌——进行测试。让我们深入代码。

#### 7.2.3 使用Tesseract进行字符白名单和黑名单设置

现在我们将学习如何使用Tesseract OCR引擎进行字符白名单和黑名单设置。在项目目录结构中打开`whitelist_blacklist.py`文件，并插入以下代码：

```python
# import the necessary packages
import pytesseract
```

## 7.2. 为OCR设置字符白名单与黑名单

```python
import argparse
import cv2

# 构建参数解析器并解析参数
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="待OCR处理的输入图像路径")
ap.add_argument("-w", "--whitelist", type=str, default="",
    help="白名单字符列表")
ap.add_argument("-b", "--blacklist", type=str, default="",
    help="黑名单字符列表")
args = vars(ap.parse_args())
```

我们的导入部分没有什么特别之处——再次使用了PyTesseract和OpenCV。白名单和黑名单功能是通过PyTesseract基于字符串的配置选项内置的。

我们的脚本接受一个输入`--image`路径。此外，它还接受两个可选的命令行参数，用于直接从终端驱动白名单和黑名单功能：

- `--whitelist`：一个字符串，包含允许通过并出现在结果中的字符
- `--blacklist`：*绝不*应包含在结果中的字符

`--whitelist`和`--blacklist`参数的`default`值均为空字符串，这样我们可以选择使用其中一个、两个都不用，或者两个都用，作为Tesseract OCR配置的一部分。

接下来，让我们加载图像并构建Tesseract OCR `options`：

```python
# 加载输入图像，交换通道顺序，并将我们的
# Tesseract OCR选项初始化为空字符串
image = cv2.imread(args["image"])
rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
options = ""

# 检查是否提供了白名单字符集，
# 如果是，则更新我们的options字符串
if len(args["whitelist"]) > 0:
    options += "-c tessedit_char_whitelist={}".format(
        args["whitelist"])

# 检查是否提供了黑名单字符集，
# 如果是，则更新我们的options字符串
if len(args["blacklist"]) > 0:
    options += "-c tessedit_char_blacklist={}".format(
        args["blacklist"])
```

第18和19行以RGB格式加载我们的`--image`。我们的`options`变量首先被初始化为空字符串（**第20行**）。

然后，如果`--whitelist`命令行参数包含至少一个我们希望仅允许用于OCR的字符，它将被追加到`-c tessedit_char_whitelist=`后面，作为我们`options`的一部分（**第24–26行**。

类似地，如果我们通过`--blacklist`参数屏蔽任何字符，`options`将被追加`-c tessedit_char_blacklist=`，后面跟着任何*在任何情况下*都不会出现在我们结果中的字符（**第30–32行**）。

再次强调，我们的`options`字符串可以包含白名单字符、黑名单字符，或者两者都不包含。这将在结果部分的示例中变得更加明显。

最后，我们调用PyTesseract的`image_to_string`执行OCR：

```python
# 使用Tesseract对输入图像进行OCR
text = pytesseract.image_to_string(rgb, config=options)
print(text)
```

在我们调用`image_to_string`时，唯一的新参数是`config`参数（**第35行**）。注意我们如何传递已拼接好的Tesseract `options`。白名单和黑名单OCR字符的结果通过脚本的最后一行打印出来。

#### 7.2.4 使用Tesseract结果进行白名单和黑名单设置

我们现在准备应用Tesseract的白名单和黑名单功能。打开终端并执行以下命令：

```
$ python whitelist_blacklist.py --image pa_license_plate.png
PENNSYLVANIA

ZIW*4681

visitPA.com
```

正如终端输出所示，我们有一张宾夕法尼亚州的车牌（图7.1），除了车牌号码之间的星号（*）之外，所有内容都被正确OCR识别了——这个特殊符号被错误地OCR识别了。利用一些领域知识，我们知道车牌不能包含*作为字符，因此一个简单的解决方案是**黑名单**这个*：

```
$ python whitelist_blacklist.py --image pa_license_plate.png --blacklist "*#"
PENNSYLVANIA

ZIW4681

visitPA.com
```

![](img/2eab67832f74a1787680aac4e4425bcf_54_0.png)

图7.1. 用于测试Tesseract白名单和黑名单功能的宾夕法尼亚州车牌图像。

如`--blacklist`命令行参数所示，我们屏蔽了两个字符：

- 上面的*
- 以及#符号（一旦你屏蔽了*，Tesseract会尝试将特殊符号标记为#，因此我们*同时*屏蔽了两者）

**通过使用*黑名单*，我们的OCR结果现在正确了！**

让我们尝试另一个例子，这是一张发票，包括发票号码、开票日期和到期日期：

```
$ python whitelist_blacklist.py --image invoice.png
Invoice Number 1785439
Issue Date 2020-04-08
Due Date 2020-05-08

| DUE | $210.07
```

Tesseract已经能够正确OCR图7.2中发票的所有字段。有趣的是，它甚至将*底部*框的边缘识别为竖线（|），这对于多列数据可能有用，但在此例中只是一个意外的巧合。

## 第7章. 使用Tesseract设置字符白名单与黑名单

![](img/2eab67832f74a1787680aac4e4425bcf_55_0.png)

现在假设我们只想过滤出*仅*价格信息（即数字、美元符号和小数点），以及发票号码和日期（数字和破折号）：

```
$ python whitelist_blacklist.py --image invoice.png \
    --whitelist "0123456789.-"
1785439
2020-04-08
2020-05-08

210.07
```

结果正如我们所料！我们现在成功使用*白名单*提取了发票号码、开票日期、到期日期和价格信息，同时丢弃了其余内容。

如果需要，我们也可以*结合*使用白名单和黑名单：

```
$ python whitelist_blacklist.py --image invoice.png \
    --whitelist "0123456789.-" --blacklist "0"
1785439
22-4-8
22-5-8

21.7
```

这里我们白名单了数字、小数点和破折号，同时黑名单了数字0，正如输出所示，我们得到了发票号码、开票日期、到期日期和价格，但由于黑名单，所有出现的0都被忽略了。

当你对要OCR的图像或文档结构有*先验*知识时，使用白名单和黑名单是一种简单而有效的提高OCR输出结果的方法。在尝试提高项目OCR准确性时，它们应该是你的首选。

### 7.3 总结

在本章中，你学习了如何使用Tesseract OCR引擎应用白名单和黑名单字符过滤。

**白名单指定了OCR引擎*仅*允许识别的字符列表**——如果一个字符不在白名单上，它*不能*包含在输出OCR结果中。白名单的反面是黑名单。**黑名单指定了*在任何情况下*都不能包含在输出中的字符。**

使用白名单和黑名单是一种简单而强大的技术，你可以将其应用于OCR应用。要使白名单和黑名单生效，你需要一个具有可靠模式或结构的文档或图像。例如，如果你正在构建一个基本的收据扫描软件，你可以编写一个白名单，*仅*允许数字、小数点、逗号和美元符号。

如果你构建了一个自动车牌识别（ALPR）系统，你可能已经注意到Tesseract有时会“混淆”，并输出图像中*不存在*的特殊字符。我们将在“OCR实践者”套件的“*使用ANPR/ALPR进行车牌OCR*”章节中进行此操作。在这种情况下，你可以将这些字符加入黑名单，防止它们出现在输出中（正如我们在结果部分所学的那样）。

在下一章中，我们将继续构建Tesseract OCR知识，这次将注意力转向检测和纠正文本方向——这是提高OCR准确性的一个重要预处理步骤。

## 第8章：使用Tesseract校正文本方向

任何OCR系统的一个关键组成部分是**图像预处理**——你提供给OCR引擎的输入图像质量越高，OCR输出结果就越好。第11章和第12章将详细回顾用于OCR应用的图像预处理，但在我们深入探讨之前，我们首先需要回顾可以说是*最重要的*预处理步骤：**文本方向**。

文本方向指的是图像中文本的旋转角度。如果文本有显著的旋转，给定的单词、句子或段落对OCR引擎来说就会像乱码。OCR引擎是智能的，但和人类一样，它们没有被训练来阅读倒置的文本！

因此，为OCR准备图像数据的一个关键第一步是检测文本方向（如果有的话），然后校正文本方向。之后，你就可以将校正后的图像呈现给OCR引擎（并理想地获得更高的OCR准确率）。

### 8.1 本章学习目标

在本章中，你将学习：

- i. 方向和脚本检测（OSD）的概念
- ii. 如何使用Tesseract检测文本脚本（即书写系统）
- iii. 如何使用Tesseract检测文本方向
- iv. 如何使用OpenCV自动校正文本方向

### 8.2 什么是方向和脚本检测？

在我们使用Tesseract自动检测和校正文本方向之前，我们首先需要讨论**方向和脚本检测（OSD）**的概念。正如我们将在第11章看到的，Tesseract有几种不同的模式，你可以在自动检测和OCR文本时使用。其中一些模式对输入图像执行完整的OCR，而其他模式则输出元数据，如文本信息、方向等（即你的OSD模式）。我们将在本书后面详细讨论这些模式；目前，请理解Tesseract的OSD模式将给你两个输出值：

- **文本方向：** 输入图像中文本的估计旋转角度（以度为单位）。
- **脚本：** 图像中文本预测的“书写系统”。

图8.1展示了不同文本方向的示例。当处于OSD模式时，Tesseract将检测这些方向并告诉我们如何校正方向。

![](img/2eab67832f74a1787680aac4e4425bcf_59_0.png)

**书写系统是一种传达信息的视觉方法，但与语音不同，书写系统还包括“存储”和“知识传递”的概念。**

当我们用笔在纸上书写时，我们使用的字符是脚本/书写系统的一部分。这些字符可以被我们和其他人阅读，从而传递和转移来自作者的知识。此外，这些知识被“存储”在纸上，这意味着如果我们去世了，留在纸上的知识可以传递给其他能够阅读我们的脚本/书写系统的人。

图8.1还提供了各种脚本和书写系统的示例，包括拉丁文（用于英语和其他语言的脚本）和辅音音素文字（用于希伯来语等语言的脚本）。当置于OSD模式时，Tesseract会自动检测输入图像中文本的书写系统。

如果你是脚本/书写系统概念的新手，我强烈建议阅读维基百科上关于这个主题的优秀文章（http://pyimg.co/5pirs [23]）。这是一篇很棒的读物，涵盖了书写系统的历史及其演变。

### 8.3 使用Tesseract检测和校正文本方向

现在我们了解了OSD的基础知识，让我们继续使用Tesseract检测和校正文本方向。我们将从快速回顾我们的项目目录结构开始。然后，我将向你展示如何实现文本方向校正。我们将以讨论我们的结果来结束本章。

#### 8.3.1 项目结构

让我们深入了解这个项目的目录结构：

```
|-- images
|   |-- normal.png
|   |-- rotated_180.png
|   |-- rotated_90_clockwise.png
|   |-- rotated_90_counter_clockwise.png
|   |-- rotated_90_counter_clockwise_hebrew.png
|-- detect_orientation.py
```

所有用于检测和校正文本方向的代码都包含在`detect_orientation.py` Python脚本中，并在下一节中实现，代码少于35行，包括注释。我们将使用项目文件夹中包含的`images/`中的一部分来测试代码。

#### 8.3.2 实现我们的文本方向和校正脚本

让我们开始使用Tesseract和OpenCV实现我们的文本方向校正器。

打开一个新文件，将其命名为`detect_orientation.py`，并插入以下代码：

```
# import the necessary packages
from pytesseract import Output
import pytesseract
import argparse
import imutils
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
	help="path to input image to be OCR'd")
args = vars(ap.parse_args())
```

你一开始可能不认识的一个导入是PyTesseract的`Output`类（[http://pyimg.co/xrafb](http://pyimg.co/xrafb) [16]）。这个类简单地指定了四种数据类型，包括我们将利用的`DICT`。

我们唯一的命令行参数是待OCR的输入`--image`；现在让我们加载输入：

```
# load the input image, convert it from BGR to RGB channel ordering,
# and use Tesseract to determine the text orientation
image = cv2.imread(args["image"])
rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
results = pytesseract.image_to_osd(rgb, output_type=Output.DICT)

# display the orientation information
print("[INFO] detected orientation: {}".format(
	results["orientation"]))
print("[INFO] rotate by {} degrees to correct".format(
	results["rotate"]))
print("[INFO] detected script: {}".format(results["script"]))
```

**第16行和第17行**加载我们的输入`--image`并交换颜色通道，使其与Tesseract兼容。

然后，我们对`rgb`图像**应用方向和脚本检测（OSD）**，同时指定我们的`output_type=Output.DICT`（**第18行**）。然后我们在终端中显示方向和脚本信息（包含在`results`字典中），包括：

- 当前方向
- 旋转图像多少度可以校正其方向
- 检测到的脚本类型，例如拉丁文或阿拉伯文

有了这些信息，接下来我们将校正文本方向：

```
27  # rotate the image to correct the orientation
28  rotated = imutils.rotate_bound(image, angle=results["rotate"])
29  
30  # show the original image and output image after orientation
31  # correction
32  cv2.imshow("Original", image)
33  cv2.imshow("Output", rotated)
34  cv2.waitKey(0)
```

使用我的imutils `rotate_bound`方法（[http://pyimg.co/vebvn](http://pyimg.co/vebvn) [24]）我们旋转图像，确保整个图像在结果中保持完全可见（**第28行**）。如果我们使用OpenCV通用的`cv2.rotate`方法，图像的角部就会被裁剪掉。最后，我们显示原始图像和旋转后的图像，直到按下按键（**第32–34行**）。

#### 8.3.3 文本方向和校正结果

我们现在准备好应用文本OSD了！打开终端并执行以下命令：

```
$ python detect_orientation.py --image images/normal.png
[INFO] detected orientation: 0
[INFO] rotate by 0 degrees to correct
[INFO] detected script: Latin
```

图8.2展示了我们的脚本和方向检测的结果。注意输入图像*没有*被旋转，这意味着方向是0°；不需要旋转校正。然后脚本被检测为“拉丁文”。

![](img/2eab67832f74a1787680aac4e4425bcf_63_0.png)

图8.2。这是我一篇关于自编码器的博客文章[25]的截图，它已经正确定向。因此，使用Tesseract校正文本方向后，输入与输出相同。

让我们尝试另一张图片，这张图片的文本是旋转的：

```
$ python detect_orientation.py --image images/rotated_90_clockwise.png
[INFO] detected orientation: 90
[INFO] rotate by 270 degrees to correct
[INFO] detected script: Latin
```

图8.3显示了包含旋转文本的原始输入图像。使用OSD模式下的Tesseract，我们可以检测到输入图像中文本的方向是90°——我们可以通过将图像旋转270°（即−90°）来校正这个方向。并且再次，检测到的脚本是拉丁文。

## 8.3. 使用 Tesseract 检测和纠正文本方向

![](img/2eab67832f74a1787680aac4e4425bcf_64_0.png)

我们将以最后一个非拉丁文本的例子来结束本节：

```
$ python detect_orientation.py \
    --image images/rotated_90_counter_clockwise_hebrew.png
[INFO] detected orientation: 270
[INFO] rotate by 90 degrees to correct
[INFO] detected script: Hebrew
```

图 8.4 展示了我们的输入文本图像。我们随后检测出文字（希伯来文），并通过将文本旋转 90° 来纠正其方向。

![](img/2eab67832f74a1787680aac4e4425bcf_65_0.png)

**图 8.4.** Tesseract 可以通过 OSD 检测到这张希伯来文输入图像被旋转了 270°。我们使用 OpenCV 将图像旋转 90° 来纠正这个方向问题。

如你所见，Tesseract 使得文本 OSD 变得非常简单！

### 8.4 总结

在本章中，你学习了如何使用 Tesseract 的方向和文字检测（OSD）模式来执行自动文本方向检测和纠正。

OSD 模式为我们提供了图像中文本的元数据，包括**估计的文本方向**和**文字/书写系统检测**。文本方向指的是图像中文本的角度（以度为单位）。在执行 OCR 时，我们可以通过纠正文本来获得更高的准确率。另一方面，文字检测指的是文本的书写系统，可能是拉丁文、汉字、阿拉伯文、希伯来文等。

# 第 9 章

## 使用 Tesseract 进行语言翻译和 OCR

在上一章中，你学习了如何使用 Tesseract 的方向和文字检测（OSD）模式来检测图像中文本的方向以及文字/书写系统。既然我们能够检测文本的书写系统，这就引出了一个问题：

> “是否可以使用 OCR 和 Tesseract 将文本从一种语言**翻译**成另一种语言？”

简短的回答是，是的，这是可能的——但我们需要 `textblob` 库的一点帮助，这是一个流行的 Python 文本处理包 [26]。在本章结束时，你将能够自动将 OCR 识别的文本从一种语言翻译成另一种语言。

### 9.1 章节学习目标

在本章中，你将：

- i. 学习如何使用 `TextBlob` Python 包翻译文本
- ii. 实现一个 Python 脚本，该脚本先对文本进行 OCR，然后进行翻译
- iii. 回顾文本翻译的结果

### 9.2 OCR 与语言翻译

在本章的第一部分，我们将简要讨论 `textblob` 包以及如何使用它来翻译文本。然后，我们将回顾我们的项目目录结构，并实现我们的 OCR 和文本翻译 Python 脚本。最后，我们将讨论我们的 OCR 和文本翻译结果来结束本章。

#### 9.2.1 使用 textblob 将文本翻译成不同语言

为了将文本从一种语言翻译成另一种语言，我们将使用 `textblob` Python 包 [26]。如果你已经按照第 3 章的开发环境配置说明操作，那么你的系统上应该已经安装了 `textblob`。如果没有，你可以使用 `pip` 安装它：

```
$ pip install textblob
```

安装 `textblob` 后，你应该运行以下命令来下载 `textblob` 用于自动分析文本的自然语言工具包（NLTK）语料库：

```
$ python -m textblob.download_corpora
```

接下来，你应该通过打开一个 Python shell 来熟悉这个库：

```
$ python
>>> from textblob import TextBlob
>>>
```

注意我们是如何导入 `TextBlob` 类的——这个类使我们能够自动分析一段文本的标签、名词短语，当然，还有语言翻译。一旦实例化，我们就可以调用 `TextBlob` 类的 `translate()` 方法来执行自动文本翻译。让我们现在就用 `TextBlob` 来做这件事：

```
>>> text = u"おはようございます。"
>>> tb = TextBlob(text)
>>> translated = tb.translate(to="en")
>>> print(translated)
Good morning.
>>>
```

注意我已成功将日语短语“*早上好*”翻译成了英语。

#### 9.2.2 项目结构

让我们首先回顾一下本章的项目目录结构：

```
|-- comic.png
|-- ocr_translate.py
```

我们的项目包含一张有趣的卡通图片，这是我用一个名为 Explosm [27] 的漫画工具生成的。我们基于 `textblob` 的 OCR 翻译器位于 `ocr_translate.py` 脚本中。

#### 9.2.3 实现我们的 OCR 和语言翻译脚本

我们现在准备好实现我们的 Python 脚本了，该脚本将自动对文本进行 OCR 并将其翻译成我们选择的语言。打开项目目录结构中的 `ocr_translate.py` 并插入以下代码：

```
1  # import the necessary packages
2  from textblob import TextBlob
3  import pytesseract
4  import argparse
5  import cv2
6
7  # construct the argument parser and parse the arguments
8  ap = argparse.ArgumentParser()
9  ap.add_argument("-i", "--image", required=True,
10     help="path to input image to be OCR'd")
11 ap.add_argument("-l", "--lang", type=str, default="es",
12     help="language to translate OCR'd text to (default is Spanish)")
13 args = vars(ap.parse_args())
```

我们从导入开始，其中 `TextBlob` 是这个脚本中最值得注意的。然后，我们深入到命令行参数解析过程。我们有两个命令行参数：

- `--image`：要进行 OCR *和*翻译的输入图像路径
- `--lang`：将 OCR 文本翻译成的语言——默认是西班牙语（`es`）

使用 `pytesseract`，我们将对输入图像进行 OCR：

```
15 # load the input image and convert it from BGR to RGB channel
16 # ordering
17 image = cv2.imread(args["image"])
18 rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
19 
20 # use Tesseract to OCR the image, then replace newline characters
21 # with a single space
22 text = pytesseract.image_to_string(rgb)
23 text = text.replace("\n", " ")
24 
25 # show the original OCR'd text
26 print("ORIGINAL")
27 print("========")
28 print(text)
29 print("")
```

在加载并将 `--image` 转换为 RGB 格式（**第 17 和 18 行**）之后，我们通过 `pytesseract` 将其发送到 Tesseract 引擎（**第 22 行**）。我们的 `textblob` 包不知道如何处理 `text` 中存在的换行符，所以我们用空格来 `replace` 它们（**第 23 行**）。

打印出我们原始的 OCR `text` 后，我们将继续**将字符串翻译成我们想要的语言**：

```
31 # translate the text to a different language
32 tb = TextBlob(text)
33 translated = tb.translate(to=args["lang"])
34 
35 # show the translated text
36 print("TRANSLATED")
37 print("============")
38 print(translated)
```

**第 32 行**构建了一个 `TextBlob` 对象，将原始 `text` 传递给构造函数。然后，**第 35 行**将 `tb` 翻译成我们想要的 `--lang`。最后，我们在终端中打印出 `translated` 结果（**第 36–38 行**）。

就是这么简单。只需记住翻译引擎的复杂性。底层的 `TextBlob` 引擎类似于 Google Translate 等服务，尽管可能没那么强大。当 Google Translate 在 2000 年代中期推出时 [28, 29]，它远不如今天这样完善和准确。有些人可能会认为 Google Translate 是黄金标准。根据你的 OCR 翻译需求，如果你发现 `textblob` 不适合你，你可以换成调用 Google Translate REST API。

#### 9.2.4 OCR 语言翻译结果

我们现在准备好使用 Tesseract 对输入图像进行 OCR，然后使用 `textblob` 翻译文本了。要测试我们的自动 OCR 和翻译脚本，请打开一个终端并执行图 9.1（右）所示的命令。这里，我们*左侧*的输入图像包含英文感叹句，“*You told me learning OCR would be easy!*”（你告诉我学习 OCR 会很容易！）。这张图像是使用 Explosm 漫画生成器 [27] 生成的。正如我们的终端输出所示，我们成功地将文本翻译成了西班牙语、德语和阿拉伯语（一种*从右到左*的语言）。

![](img/2eab67832f74a1787680aac4e4425bcf_72_0.png)

**图 9.1.** Tesseract 进行 OCR 和 `textblob` 进行翻译的结果，将感叹句“*You told me learning OCR would be easy!*”翻译成其西班牙语、德语和阿拉伯语等效表达。

一旦你使用 `textblob` 包，OCR 和翻译文本就变得相当容易了！

### 9.3 总结

在本章中，你学习了如何使用 Tesseract、Python 和 `textblob` 库来自动进行 OCR 和文本翻译。使用 `textblob`，翻译文本就像调用一个函数一样简单。

在下一章中，你将学习如何使用 Tesseract *自动* OCR 非英语语言，包括非拉丁文字系统（例如阿拉伯语、中文等）。

## 第 10 章

## 使用 Tesseract 处理非英语语言

在上一章中，你学习了如何 OCR 文本并将其翻译成其他语言。但如果你想 OCR 非英语语言的文本呢？你需要采取哪些步骤？Tesseract 如何处理世界上无数种书面/印刷语言？

我们将在本章中回答这些问题。

### 10.1 本章学习目标

在本章中，你将：

- i. 学习如何配置 Tesseract 以支持多种语言
- ii. 如何向 Tesseract 添加语言包
- iii. 验证 Tesseract 对非英语语言的支持
- iv. 实现一个 Python 脚本来 OCR 非英语文本

### 10.2 Tesseract 与非英语语言

本节涵盖了使用 Tesseract 处理多种语言的细微差别，包括如何配置你的 Tesseract 开发环境以支持多种语言（如果默认安装中未包含此支持）。

#### 10.2.1 为多种语言配置 Tesseract

从技术上讲，Tesseract *应该* 已经配置为处理多种语言，包括非英语语言；然而，根据我的经验，多语言支持有时可能不太稳定。例如，如果你通过 Homebrew 在 macOS 上安装了 Tesseract，你的 Tesseract 语言包应该位于：

```
/usr/local/Cellar/tesseract/<version>/share/tessdata
```

其中 `<version>` 是你安装的 Tesseract 版本号，你可以使用 `tab` 键自动补全以获取 macOS 机器上的完整路径。然而，在其他操作系统上，特别是 Linux/Ubuntu，我在通过 `apt-get` 安装 Tesseract 后，更难找到语言包。

在本章的剩余部分，你将发现我推荐的万无一失的方法来为多种语言配置 Tesseract。

#### 10.2.2 向 Tesseract 添加语言包

我发现的配置 Tesseract 多语言支持的最*万无一失*的方法是：

- i. 手动下载 Tesseract 的语言包
- ii. 将 `TESSDATA_PREFIX` 环境变量设置为指向包含语言包的目录。

第一步是克隆 Tesseract 的 GitHub `tessdata` 仓库（[pyimg.co/3kjh2](https://pyimg.co/3kjh2)），其中包含 Tesseract 传统和较新的 LSTM OCR 引擎的训练模型。可以使用以下命令下载该仓库：

```
$ git clone https://github.com/tesseract-ocr/tessdata
```

请注意，在撰写本文时，生成的 `tessdata` 目录大小约为 4.85GB，因此请确保你的硬盘有足够的空间。

接下来，切换目录（`cd`）到 `tessdata` 目录，并使用 `pwd` 命令确定该目录的*完整系统路径*：

```
$ cd tessdata/
$ pwd
/Users/adrianrosebrock/Desktop/tessdata
```

你的 `tessdata` 目录路径将与我的不同，**因此请务必运行上述命令以确定你机器的*特定*路径！** 从那里，你只需要将 `TESSDATA_PREFIX` 环境变量设置为指向你的 `tessdata` 目录，从而允许 Tesseract 找到语言包：

```
$ export TESSDATA_PREFIX=/Users/adrianrosebrock/Desktop/tessdata
```

> **备注 10.1.** *我们上面克隆的 GitHub 仓库中的英语语言模型与 Debian 和 Ubuntu 上 Tesseract 的默认模型不同。因此，请确保不要使用当前终端窗口运行其他章节的代码，而是使用新的终端窗口，以便你的结果与书中的结果一致。*

同样，你的完整路径将与我的不同，因此请仔细检查并反复检查你的文件路径。

#### 10.2.3 `textblob` 包与本章的关系

我们在上一章的第 9.2.1 节中安装了 `textblob` 包。这个包与 OCR 包含不同语言单词和短语的各种图像完全无关。

相反，`textblob` 包假设你*已经*有一个文本字符串变量。当给定一个文本字符串时，该包可以*独立于*图像、照片或 Tesseract 包将文本转换为另一种语言。再次强调，可以将此工具想象成在线的 Google 翻译服务。图 10.1 有助于可视化这种关系。

![](img/2eab67832f74a1787680aac4e4425bcf_76_0.png)

我们将在本章中使用 `textblob` 包将 Tesseract 支持的语言的非英语 OCR 文本*转换回英语*，以证明 Tesseract 工作正常。如果你的母语不是英语，请修改 `--to` 命令行参数，通过 `textblob` 将 OCR 文本翻译为你选择的语言。

#### 10.2.4 验证 Tesseract 对非英语语言的支持

此时，你应该已经正确配置了 Tesseract 以支持非英语语言，但作为健全性检查，让我们使用 `echo` 命令验证 `TESSDATA_PREFIX` 环境变量是否设置正确：

```
$ echo $TESSDATA_PREFIX
/Users/adrianrosebrock/Desktop/tessdata
```

请仔细检查并反复检查 `tessdata` 目录的路径是否有效！从那里，你可以提供 `--lang` 或 `-l` 命令行参数，指定你希望 Tesseract 在 OCR 时使用的语言：

```
$ tesseract german.png stdout -l deu
```

这里，我正在 OCR 一个名为 `german.png` 的文件，其中 `-l` 参数表示我希望 Tesseract OCR 德语文本（`deu`）。要确定给定语言的正确三字母国家/地区代码（也称为语言代码），你应该：

- i. 检查 `tessdata` 目录
- ii. 参考 Tesseract 文档，其中列出了 Tesseract 支持的语言和相应的代码：http://pyimg.co/q3qok [30]
- iii. 使用以下网页确定语言主要使用国家的国家代码：http://pyimg.co/f87c0 [31]
- iv. 最后，如果你仍然无法推导出正确的语言代码，请使用一点“Google 技巧”并搜索你所在地区的三字母国家代码（搜索“Tesseract <语言名称> code”也没有坏处）。

只要有一点耐心，加上一些练习，你就能使用 Tesseract OCR 非英语语言的文本。

### 10.3 Tesseract、多种语言与 Python

在上一节中，我们学习了如何为非英语语言配置 Tesseract。我们还学习了如何使用 `tesseract` 二进制文件（通过命令行）OCR 多种语言。本节将向我们展示如何结合使用 Tesseract 和 `pytesseract` 来 OCR 非英语语言。

#### 10.3.1 项目结构

在编写任何代码之前，让我们先回顾一下我们的项目目录结构：

```
|-- images
|   |-- arabic.png
|   |-- german.png
|   |-- german_block.png
|   |-- swahili.png
|   |-- vietnamese.png
|-- ocr_non_english.py
|-- README.txt
```

我们的项目包含一组 `images/`，我们将对其进行 OCR。文件名表示图像中单词/短语/文本块的母语。我们的驱动脚本 `ocr_non_english.py` 执行 OCR，然后将 OCR 文本翻译成我们首选的语言。

#### 10.3.2 实现我们的 Tesseract 非英语语言脚本

我们现在准备实现 Tesseract 的非英语语言支持。在项目目录中打开 `ocr_non_english.py` 文件，并插入以下代码：

```
# import the necessary packages
from textblob import TextBlob
import pytesseract
import argparse
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input image to be OCR'd")
ap.add_argument("-l", "--lang", required=True,
    help="language that Tesseract will use when OCR'ing")
ap.add_argument("-t", "--to", type=str, default="en",
    help="language that we'll be translating to")
```

我们这里的关键导入是 `pytesseract` —— 我们用于与 Tesseract 交互的 Python 接口。此时，你应该已经按照本章前面讨论的指南，在系统上下载了 Tesseract 语言包（约 4.85GB）。

其次，我们将使用 `textblob` 包将 OCR 识别出的文本翻译回一种对我们有意义的语言（在我的例子中是英语，因为这是我阅读、书写和使用的语言）。

同样，`textblob` 包不具备任何图像处理能力，它更类似于使用在线的基于文本的翻译服务，例如 Google 翻译。不同之处在于，`textblob` 可以在我们的本地机器上执行自然语言翻译，因为它不是一个网络服务。

我们的脚本接受四个命令行参数：

- `--image`：要进行 OCR 识别的输入图像路径。
- `--lang`：你希望 Tesseract 使用哪种语言进行 OCR。
- `--to`：你希望通过 `textblob` 将 Tesseract 识别结果翻译成的目标语言。
- `--psm`：Tesseract 的页面分割模式（PSM）。我们的 `默认` 值是 PSM 13，它将图像视为单行文本。对于今天最后一个例子，我们将使用 PSM 3 对一整块德语文本进行 OCR，这是一种全自动页面分割模式，不包含方向和脚本检测（OSD）。

现在我们已经处理了导入和命令行参数，让我们**使用 Tesseract 兼容的语言之一对图像进行 OCR：**

```python
# load the input image and convert it from BGR to RGB channel
# ordering
image = cv2.imread(args["image"])
rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# OCR the image, supplying the country code as the language parameter
options = "-l {} --psm {}".format(args["lang"], args["psm"])
text = pytesseract.image_to_string(rgb, config=options)

# show the original OCR'd text
print("ORIGINAL")
print("========")
print(text)
print("")
```

在以 RGB 格式加载图像后（**第 21 和 22 行**），我们组装了 Tesseract 选项（**第 25 行**）。这些 `options` 包括：

- `-l`：语言代码；很多时候语言代码等同于国家/地区代码，但并非总是如此。
- `--psm`：Tesseract 的页面分割模式。

**第 26 行** 使用我们的 `options` 对图像进行 OCR，本章的关键选项是 Tesseract 兼容的语言代码。注意我们如何将相应的 `args` 直接传递给这些参数。

生成的原始 `text` 通过 **第 31 行** 打印到我们的终端。请记住，这个原始文本是 OCR 识别的，但尚未翻译。

你知道越南语短语 "*Tôi mến bạn*" 的意思吗？无论你回答“是”还是“否”，让我们将那个 `text` 翻译回一种我们能理解的语言（我们的语言）：

```python
# translate the text to a different language
tb = TextBlob(text)
translated = tb.translate(to=args["to"])

# show the translated text
print("TRANSLATED")
print("============")
print(translated)
```

就像在第 9 章一样，我们使用 `textblob` 将图像翻译成我们想要的 `--to` 语言。作为复习，我们只需创建一个 `TextBlob` 对象，并使用 `to` 参数调用 `translate`（**第 35 和 36 行**）。然后我们打印出 `translated` 结果。

就我而言，我非常想知道 "*Tôi mến bạn*" 用英语（我的母语）是什么意思，这样下次我去越南时就不会让自己难堪了。让我们在下一节中找出答案！

#### 10.3.3 Tesseract 与非英语语言结果

让我们让 Tesseract 处理非英语语言吧！打开一个终端并执行以下命令：

```
$ python ocr_non_english.py --image images/german.png --lang deu
ORIGINAL
========
Ich brauche ein Bier!

TRANSLATED
=========
I need a beer!
```

在图 10.2 中，你可以看到一张包含文本 “Ich brauche ein Bier!” 的输入图像，这是德语，意思是 “I need a beer!”。通过传入 `--lang deu` 标志，我们能够告诉 Tesseract OCR 识别德语文本，然后我们将其翻译成英语。

![](img/2eab67832f74a1787680aac4e4425bcf_81_0.png)

**图 10.2.** 我们 OCR 识别的德语文本示例。

让我们尝试另一个例子，这次是斯瓦希里语输入文本：

```
$ python ocr_non_english.py --image images/swahili.png --lang swa
ORIGINAL
========
Jina langu ni Adrian

TRANSLATED
==========
My name is Adrian
```

`--lang swa` 标志表明我们想要 OCR 识别斯瓦希里语文本（图 10.3）。Tesseract 正确 OCR 识别了文本 “Jina langu ni Adrian”，翻译成英语是 “My name is Adrian”。

![](img/2eab67832f74a1787680aac4e4425bcf_81_1.png)

**图 10.3.** 我们 OCR 识别的斯瓦希里语文本示例。

我们的下一个例子将是图 10.4。我们将 OCR 识别越南语文本，这是一种与前面例子不同的文字/书写系统：

```
$ python ocr_non_english.py --image images/vietnamese.png --lang vie
ORIGINAL
=======
Tôi mến bạn..

TRANSLATED
==========
I love you..
```

![](img/2eab67832f74a1787680aac4e4425bcf_82_0.png)

**图 10.4.** 我们 OCR 识别的越南语文本示例。

通过指定 `--lang vie` 标志，Tesseract 能够成功 OCR 识别越南语短语 “*Tôi mến bạn*”，翻译成英语是 “*I love you*”。多么有用啊！现在我需要练习这个短语的发音，这样当我们计划去越南旅行时，我就可以在我妻子耳边低语了！

让我们尝试最后一个例子，这次是阿拉伯语。你可以在图 10.5 中看到阿拉伯语。

![](img/2eab67832f74a1787680aac4e4425bcf_82_1.png)

```
(ocr) pyimagesearch:tesseract-non-english$ python ocr_non_english.py --image images/arabic.png --lang ara
ORIGINAL
=======
أنا أتحدث القليل من العربية فقط..

TRANSLATED
==========
I only speak a little Arabic ..
```

**图 10.5.** 使用 Tesseract 的多语言支持 OCR 识别阿拉伯语文本，然后使用 `textblob` 包翻译回英语的示例。

使用如图 10.5 所示的 `--lang ara` 标志，我们能够告诉 Tesseract OCR 识别阿拉伯语文本。这里我们可以看到阿拉伯文字 “أنا أتحدث القليل من العربية فقط” 大致翻译成英语是 “*I only speak a little Arabic*”。

正如你所学到的，OCR 识别非英语语言的最大挑战是配置你的 `tessdata` 和语言包——之后，OCR 识别非英语语言就像设置正确的国家/地区/语言代码一样简单！

### 10.4 总结

在本章中，你学习了如何配置 Tesseract 以 OCR 识别非英语语言。大多数 Tesseract 安装会自然地处理多种语言，无需额外配置；然而，在某些情况下，你需要：

i. 手动下载 Tesseract 语言包
ii. 将 `TESSDATA_PREFIX` 环境变量设置为指向语言包
iii. 验证语言包目录是否正确

未能完成上述三个步骤可能会阻止你使用 Tesseract 处理非英语语言，*因此请确保你严格遵循本章中的步骤！* 只要你这样做，OCR 识别非英语语言就不应该有任何问题。

# 第 11 章

## 使用 Tesseract 选项改进 OCR 结果

大多数 Tesseract 入门教程会为你提供在机器上安装和配置 Tesseract 的说明，提供一两个如何使用 `tesseract` 二进制文件的例子，然后可能还会介绍如何使用 `pytesseract` 等库将 Tesseract 与 Python 集成——**这些入门教程的问题在于，它们未能捕捉到页面分割模式（PSM）的重要性。**

在完成这些指南后，计算机视觉/深度学习从业者会留下这样的印象：OCR 识别图像，无论它多么简单或复杂，都像打开一个 shell、执行 `tesseract` 命令并提供输入图像的路径一样简单（即，无需额外的选项或配置）。

很多时候（对于复杂图像几乎*总是*如此），Tesseract 要么：

i. 无法对图像中的*任何*文本进行光学字符识别（OCR），返回空结果
ii. 尝试 OCR 识别文本，但结果大错特错，返回无意义的结果

事实上，这就是我大学刚开始接触 OCR 工具时的情况。我读了一两个在线教程，浏览了文档，当无法获得正确的 OCR 结果时，很快就感到沮丧。我完全*不知道*如何以及何时使用不同的选项。见鬼，我甚至不知道一半的选项控制着什么，因为文档如此稀疏，没有提供具体的例子！

**我犯的错误，也许是我现在看到的 OCR 新手从业者最大的问题之一，就是没有完全理解 Tesseract 的页面分割模式如何能够*显著*影响 OCR 输出的准确性。**

在使用 Tesseract OCR 引擎时，*你绝对必须变得熟练*掌握*Tesseract的页面分割模式*至关重要——没有它们，你很快就会感到沮丧，并且无法获得高精度的OCR结果。

在本章中，你将全面了解Tesseract的14种页面分割模式，包括：

- 它们的作用
- 如何设置它们
- 何时使用每种模式（从而确保你能够正确地对输入图像进行OCR）

让我们开始吧！

### 11.1 章节学习目标

在本章中，你将：

- 了解什么是页面分割模式（PSMs）
- 发现选择不同的PSM模式如何导致*正确*与*错误*的OCR结果
- 回顾Tesseract OCR引擎内置的14种PSM模式
- 查看每种PSM模式的实际应用示例
- 发现我在使用这些PSM时的技巧、建议和最佳实践

### 11.2 Tesseract页面分割模式

在本章的第一部分，我们将讨论什么是页面分割模式（PSMs）、它们为何重要，以及它们如何*显著*影响我们的OCR准确性。

接下来，我们将回顾本章的项目目录结构，然后探索Tesseract OCR引擎内置的14种PSM模式。

本章最后将讨论我在使用Tesseract应用各种PSM时的技巧、建议和最佳实践。

#### 11.2.1 什么是页面分割模式？

我看到OCR初学者无法获得正确OCR结果的首要原因，是他们使用了错误的页面分割模式。引用Tesseract文档的话来说，默认情况下，**Tesseract在分割输入图像时，期望输入的是一个*文本页面* [32]。**

这个“文本页面”的假设极其重要。如果你正在对书本中扫描的章节进行OCR，默认的Tesseract PSM模式可能对你很有效。但如果你试图只对*单行文本*、*单个单词*甚至*单个字符*进行OCR，那么这个默认模式将导致空字符串或无意义的结果。

把Tesseract想象成你成长过程中的大哥。他真心关心你，希望你快乐——但与此同时，他也很乐意把你推倒在沙坑里，让你满嘴是沙，却不会伸手拉你起来。

我有时觉得这是一个用户体验（UX）问题，Tesseract开发团队或许可以改进。只需添加一条简短的消息，比如：

> “没有得到正确的OCR结果？尝试使用不同的页面分割模式。你可以通过运行 `tesseract --help-extra` 查看所有PSM模式。”

也许他们甚至可以链接到一个教程，用易于理解的语言解释每种PSM。这样，最终用户就能更成功地将Tesseract OCR引擎应用到自己的项目中。

但在那之前，Tesseract的页面分割模式，尽管是获得高OCR准确性的*关键*方面，对许多OCR新手来说却有些神秘。他们不知道它们是什么、如何使用、为什么重要——**许多人甚至不知道在哪里可以找到各种页面分割模式！**

要列出Tesseract中的14种PSM，只需向`tesseract`可执行文件提供`--help-psm`参数：

```
$ tesseract --help-psm
Page segmentation modes:
  0    Orientation and script detection (OSD) only.
  1    Automatic page segmentation with OSD.
  2    Automatic page segmentation, but no OSD, or OCR. (not implemented)
  3    Fully automatic page segmentation, but no OSD. (Default)
  4    Assume a single column of text of variable sizes.
  5    Assume a single uniform block of vertically aligned text.
  6    Assume a single uniform block of text.
  7    Treat the image as a single text line.
  8    Treat the image as a single word.
  9    Treat the image as a single word in a circle.
 10    Treat the image as a single character.
 11    Sparse text. Find as much text as possible in no particular order.
 12    Sparse text with OSD.
 13    Raw line. Treat the image as a single text line, bypassing hacks that are Tesseract-specific.
```

然后，你可以通过为`--psm`参数提供相应的整数值来应用给定的PSM模式。

例如，假设我们有一个名为`input.png`的输入图像，我们想使用PSM模式7，该模式用于OCR单行文本。我们调用`tesseract`的方式如下：

```
$ tesseract input.png stdout --psm 7
```

在本章的其余部分，我们将回顾Tesseract的14种PSM模式中的每一种。你将获得使用每种模式的实践经验，并在本章结束时，对使用Tesseract OCR引擎正确OCR图像的能力感到*更加*自信。

#### 11.2.2 项目结构

与本书中大多数包含一个或多个Python脚本的项目不同，本章是极少数*不*使用Python的章节之一。相反，我们将使用`tesseract`可执行文件来探索每种页面分割模式。

请记住，本章旨在理解PSM并获得使用它们的第一手经验。一旦你对它们有了深入的理解，这些知识可以直接应用到Python中。在Python中设置PSM非常简单，就像设置一个选项变量一样——*再简单不过了，真的只需要敲几下键盘！*

因此，我们将首先从`tesseract`可执行文件开始。在本书的其余部分，你将看到*许多*关于如何在Python中应用各种PSM的示例。

话虽如此，让我们看看我们的项目目录结构：

```
|-- psm-0
|   |-- han_script.jpg
|   |-- normal.png
|   |-- rotated_90.png
|-- psm-1
|   |-- example.png
|-- psm-3
|   |-- example.png
|-- psm-4
|   |-- receipt.png
|-- psm-5
|   |-- receipt_rotated.png
|-- psm-6
|   |-- sherlock_holmes.png
|-- psm-7
|   |-- license_plate.png
|-- psm-8
|   |-- designer.png
|-- psm-9
|   |-- circle.png
|   |-- circular.png
|-- psm-10
|   |-- number.png
|-- psm-11
|   |-- website_menu.png
|-- psm-13
|   |-- the_old_engine.png
```

如你所见，我们有13个目录，每个目录中都有一个示例图像，用于突出显示何时使用该特定PSM。

但是等等……我在本章前面不是说Tesseract有*14*种，而不是*13*种页面分割模式吗？如果是这样，为什么没有14个目录？

答案很简单——其中一种PSM在Tesseract中尚未实现。它本质上只是一个未来潜在实现的占位符。

让我们开始探索Tesseract的页面分割模式吧！

#### 11.2.3 PSM 0. 仅方向和脚本检测

`--psm 0`模式*不*执行OCR，至少在本书上下文中我们理解的OCR意义上是这样。当我们想到OCR时，我们想到的是一种能够定位输入图像中的字符、识别它们，然后将它们转换为机器编码字符串的软件。

方向和脚本检测（OSD）会检查输入图像，但它不返回实际的OCR文本，而是返回两个值：

i. 页面的方向，以度为单位，其中`angle = {0, 90, 180, 270}`
ii. 脚本（即图形符号/书写系统 [33]）的置信度，例如拉丁文、汉字、西里尔文等。

最好通过一个例子来理解OSD。看看图11.1，其中有三个示例图像。第一个是我第一本书《实用Python与OpenCV》(http://pyimg.co/ppao [2])中的一段文字。第二个是同一段文字，这次顺时针旋转了90°，最后一张图像包含汉字。

## 第11章. 使用Tesseract选项改进OCR结果

![](img/2eab67832f74a1787680aac4e4425bcf_89_0.png)

让我们首先对图11.1中*左上角*所示的`normal.png`图像应用`tesseract`：

```
$ tesseract normal.png stdout --psm 0
Page number: 0
Orientation in degrees: 0
Rotate: 0
Orientation confidence: 11.34
Script: Latin
Script confidence: 8.10
```

这里我们可以看到，Tesseract已确定此输入图像未旋转（即0°），并且脚本被正确检测为拉丁文。

现在让我们对同一图像进行90°旋转，如图11.1（*右上角*）所示：

```
$ tesseract rotated_90.png stdout --psm 0
Page number: 0
```

## 11.2. Tesseract 页面分割模式

```
Orientation in degrees: 90
Rotate: 270
Orientation confidence: 5.49
Script: Latin
Script confidence: 4.76
```

Tesseract 已确定输入图像被旋转了 90°，为了纠正图像，我们需要将其旋转 270°。同样，脚本被正确检测为拉丁文。

作为最后一个示例，我们现在将 Tesseract OSD 应用于汉字图像（图 11.1，底部）：

```
$ tesseract han_script.jpg stdout --psm 0
Page number: 0
Orientation in degrees: 0
Rotate: 0
Orientation confidence: 2.94
Script: Han
Script confidence: 1.43
```

请注意，脚本已被正确标记为汉字。

你可以将 `--psm 0` 模式视为一种“元信息”模式，Tesseract 仅向你提供输入图像的脚本和旋转信息——**应用此模式时，Tesseract *不会* OCR 实际文本并将其返回给你。**

如果你只需要文本的元信息，使用 `--psm 0` 是正确的模式；然而，很多时候我们需要 OCR 后的文本本身，这种情况下你应该使用本章介绍的其他 PSM 模式。

#### 11.2.4 PSM 1. 带 OSD 的自动页面分割

Tesseract 关于 `--psm 1` 的文档和示例并不完整，因此很难提供关于此方法的详细研究和示例。我对 `--psm 1` 的理解是：

- i. 应执行用于 OCR 的自动页面分割
- ii. 并且应在 OCR 过程中推断和利用 OSD 信息

然而，如果我们使用此模式将图 11.1 中的图像通过 `tesseract` 处理，你会发现没有 OSD 信息：

```
$ tesseract example.png stdout --psm 1
Our last argument is how we want to approximate the contour. We use cv2.CHAIN_APPROX_SIMPLE to compress horizontal, vertical, and diagonal segments into their end-points only. This saves both computation and memory. If we wanted all the points along the contour, without compression, we can pass in cv2. CHAIN_APPROX_NONE; however, be very sparing when using this function. Retrieving all points along a contour is often unnecessary and is wasteful of resources.
```

这个结果让我认为 Tesseract 一定是在内部执行了 OSD，但没有将其返回给用户。根据我的实验和使用 --psm 1 的经验，我认为 --psm 2 可能没有完全工作/实现。

简单来说：在我所有的实验中，我找不到 --psm 1 获得其他 PSM 模式无法获得的结果的情况。如果我将来发现这种情况，我将更新本节并提供具体示例。但在此之前，我认为不值得在你的项目中应用 --psm 1。

#### 11.2.5 PSM 2. 自动页面分割，但无 OSD 或 OCR

--psm 2 模式在 Tesseract 中未实现。你可以通过运行 `tesseract --help-psm` 命令查看模式二的输出来验证这一点：

```
$ tesseract --help-psm
Page segmentation modes:
...
  2    Automatic page segmentation, but no OSD, or OCR. (not implemented)
...
```

目前尚不清楚 Tesseract 是否或何时会实现此模式，但目前你可以安全地忽略它。

#### 11.2.6 PSM 3. 完全自动页面分割，但无 OSD

PSM 3 是 Tesseract 的默认行为。如果你运行 tesseract 二进制文件时没有明确提供 `--psm`，则将使用 `--psm 3`。

在此模式下，Tesseract 将：

- i. 自动尝试分割文本，将其视为具有多个单词、多行、多段落的适当“页面”文本
- ii. 分割后，Tesseract 将 OCR 文本并将其返回给你

然而，重要的是要注意 Tesseract *不会*执行任何方向/脚本检测。要收集该信息，你需要运行 `tesseract` 两次：

- i. 一次使用 `--psm 0` 模式收集 OSD 信息
- ii. 然后再次使用 `--psm 3` OCR 实际文本

以下示例展示了如何获取一段文本并使用两个单独的命令应用 OSD 和 OCR：

```
$ tesseract example.png stdout --psm 0
Page number: 0
Orientation in degrees: 0
Rotate: 0
Orientation confidence: 11.34
Script: Latin
Script confidence: 8.10

$ tesseract example.png stdout --psm 3
Our last argument is how we want to approximate the contour. We use cv2.CHAIN_APPROX_SIMPLE to compress horizontal, vertical, and diagonal segments into their end-points only. This saves both computation and memory. If we wanted all the points along the contour, without compression, we can pass in cv2. CHAIN_APPROX_NONE; however, be very sparing when using this function. Retrieving all points along a contour is often unnecessary and is wasteful of resources.
```

同样，如果你只需要 OCR 后的文本，可以跳过第一个命令。

#### 11.2.7 PSM 4. 假设为单列可变大小文本

使用 `--psm 4` 的一个好例子是当你需要 OCR 列数据并要求文本按行连接时（例如，你在电子表格、表格或收据中找到的数据）。

例如，考虑图 11.2，这是一张杂货店的收据。让我们尝试使用默认（`--psm 3`）模式 OCR 此图像：

## 第 11 章. 使用 Tesseract 选项改进 OCR 结果

![](img/2eab67832f74a1787680aac4e4425bcf_93_0.png)

图 11.2. 我们将要 OCR 的 Whole Foods Market 收据。

```
$ tesseract receipt.png stdout
ee

OLE
YOSDS:

cea eam

WHOLE FOODS MARKET - WESTPORT,CT 06880
399 POST RD WEST - (203) 227-6858

365
365
365
365

BACON LS
BACON LS
BACON LS
BACON LS

BROTH CHIC
```

## 11.2. Tesseract 页面分割模式

FLOUR ALMOND
CHKN BRST BNLSS SK

HEAVY CREAM
BALSMC REDUCT

BEEF GRND 85/15
JUICE COF CASHEW C

DOCS PINT ORGANIC

HNY ALMOND BUTTER

wee TAX

.00

BAL

NP 4.99
NP 4.99
NP 4.99
NP 4.99
NP 2.19
NP 91.99
NP 18.80
NP 3.39
NP. 6.49
NP 5.04
ne £8.99
np £14.49
NP 9.99

101.33

aaa AAAATAT

ie

效果不太好。使用默认的 `--psm 3` 模式，Tesseract 无法推断出我们正在查看列数据，并且同一行的文本应该*关联在一起*。

为了解决这个问题，我们可以使用 `--psm 4` 模式：

```
$ tesseract receipt.png stdout --psm 4
WHOLE
FOODS.

cea eam

WHOLE FOODS MARKET - WESTPORT,CT 06880
```

## 第 11 章. 使用 Tesseract 选项改进 OCR 结果

```
399 POST RD WEST - (203) 227-6858

365 BACONLS NP 4.99

365 BACON LS NP 4.99

365 BACONLS NP 4.99

365 BACONLS NP 4.99
BROTH CHIC NP 2.19

FLOUR ALMOND NP 91.99

CHKN BRST BNLSS SK NP 18.80
HEAVY CREAM NP 3.39

BALSMC REDUCT NP 6.49

BEEF GRND 85/15 NP 6.04
JUICE COF CASHEW C NP £8.99
DOCS PINT ORGANIC NP 14.49
HNY ALMOND BUTTER NP 9.99
wee TAX = 00 BAL 101.33
```

如你所见，这里的要好得多。Tesseract 能够理解文本应该按行分组，从而允许我们 OCR 收据中的项目。请务必参考“OCR Practitioner Bundle”以获取收据解析和 OCR 的完整实现。

#### 11.2.8 PSM 5. 假设为单个统一的垂直对齐文本块

关于 --psm 5 的文档有点令人困惑，因为它指出我们希望 OCR 单个垂直对齐的文本块。问题在于“垂直对齐文本”的实际含义有点模糊（因为没有 Tesseract 示例展示垂直对齐文本的示例）。

对我来说，垂直对齐文本要么放置在页面顶部、页面中心、页面底部。图 11.3 展示了垂直对齐（左）、居中对齐（中）和底部对齐（右）的文本示例。

![](img/2eab67832f74a1787680aac4e4425bcf_95_0.png)

## 11.2. Tesseract 页面分割模式

然而，在我自己的实验中，我发现 --psm 5 的工作方式类似于 --psm 4，*仅适用于旋转的图像*。考虑图 11.4，其中我们有一张顺时针旋转 90° 的收据，以查看此示例的实际效果。

![](img/2eab67832f74a1787680aac4e4425bcf_96_0.png)

让我们首先应用默认的 --psm 3：

```
$ tesseract receipt_rotated.png stdout
WHOLE
FOODS.
(mM AR K E T)

WHOLE FOODS MARKET - WESTPORT,CT 06880
399 POST RD WEST - (203) 227-6858

365 BACON LS

365 BACON LS

365 BACON LS

365 BACON LS

BROTH CHIC

FLOUR ALMOND

CHKN BRST BNLSS SK

HEAVY CREAM

BALSMC REDUCT
```

## 第11章 使用Tesseract选项改进OCR结果

```
BEEF GRND 85/15

JUICE COF CASHEW C

DOCS PINT ORGANIC

HNY ALMOND BUTTER
TAX =.00 BAL

NP 4.99
NP 4.99
NP 4.99
NP 4.99
NP 2.19
NP 1.99
NP 18.80
NP 3.39
NP 6.49
NP 8.04
NP 8.99
NP 14.49
NP 9.99

101.33
```

同样，我们在这里的结果并不理想。虽然Tesseract可以纠正旋转，但我们没有得到收据的逐行元素。

为了解决这个问题，我们可以使用 `--psm 5`：

```
$ tesseract receipt_rotated.png stdout --psm 5
WHOLE FOODS MARKET - WESTPORT, CT 06880

399 POST RD WEST - (203) 227-6858
* 365 BACONLS NP 4.99 F
* 365 BACON LS NP 4.99 F
* 365 BACONLS NP 4.99 F
* 365 BACONLS NP 4.99 F
* BROTH CHIC NP 2.19 F
* FLOUR ALMOND NP 1.99 F
* CHKN BRST BNLSS SK NP 18.80 F
* HEAVY CREAM NP 3.39 F
* BALSMC REDUCT NP 6.49 F
* BEEF GRND 85/15 NP 8.04 F
* JUICE COF CASHEW C NP 8.99 F
* DOCS PINT ORGANIC NP 14.49 F
* HNY ALMOND BUTTER NP 9.99

TAX = 00 BAL 101.33
```

现在，我们在旋转的收据图像上的OCR结果*好得多*了。

## 11.2. Tesseract页面分割模式

#### 11.2.9 PSM 6. 假设为单一均匀文本块

我喜欢使用 `--psm 6` 来OCR简单书籍的页面（例如，平装小说）。书籍中的页面往往在整个书籍中使用单一、一致的字体。同样，这些书籍遵循简单的页面结构，这使得Tesseract易于解析和理解。

这里的关键词是***均匀文本***，意思是文本是单一字体，没有任何变化。

下图展示了将Tesseract应用于一本福尔摩斯小说（图11.5）中单一均匀文本块，并使用默认 `--psm 3` 模式的结果：

```
$ tesseract sherlock_holmes.png stdout
CHAPTER ONE

Mr. Sherlock Holmes

Mr. Sherlock Holmes, who was usually very late in the morn-
ings, save upon those not infrequent occasions when he
was up all night, was seated at the breakfast table. I stood upon
the hearth-rug and picked up the stick which our visitor had left
behind him the night before. It was a fine, thick piece of wood,
bulbous-headed, of the sort which is known as a "Penang lawyer."
Just under the head was a broad silver band nearly an inch across.
"To James Mortimer, M.R.C.S., from his friends of the C.C.H.,"
was engraved upon it, with the date "1884." It was just such a
stick as the old-fashioned family practitioner used to carry--dig-
nified, solid, and reassuring.

"Well, Watson, what do you make of it?"

Holmes was sitting with his back to me, and I had given him no
sign of my occupation.

"How did you know what I was doing? I believe you have eyes in
the back of your head."

"I have, at least, a well-polished, silver-plated coffee-pot in front
of me," said he. "But, tell me, Watson, what do you make of our
visitor's stick? Since we have been so unfortunate as to miss him
and have no notion of his errand, this accidental souvenir becomes of importance. Let me hear you reconstruct the man by an examination of it."
```

**图11.5.** 书中一页，*《巴斯克维尔的猎犬与恐惧谷》*（[34]中第6页）。

为了节省本书篇幅，我从上述输出中删除了许多换行符。如果你在自己的系统上运行上述命令，你会看到输出比文本中显示的要*乱得多*。

通过使用 `--psm 6` 模式，我们能更好地OCR这个大文本块：

```
$ tesseract sherlock_holmes.png stdout --psm 6
CHAPTER ONE
Mr. Sherlock Holmes
Mr. Sherlock Holmes, who was usually very late in the morn-
ings, save upon those not infrequent occasions when he
was up all night, was seated at the breakfast table. I stood upon
the hearth-rug and picked up the stick which our visitor had left
behind him the night before. It was a fine, thick piece of wood,
bulbous-headed, of the sort which is known as a "Penang lawyer."
Just under the head was a broad silver band nearly an inch across.
"To James Mortimer, M.R.C.S., from his friends of the C.C.H.,"
was engraved upon it, with the date "1884." It was just such a
stick as the old-fashioned family practitioner used to carry--dig-
nified, solid, and reassuring.

"Well, Watson, what do you make of it?"

Holmes was sitting with his back to me, and I had given him no
sign of my occupation.

"How did you know what I was doing? I believe you have eyes in
the back of your head."

"I have, at least, a well-polished, silver-plated coffee-pot in front
of me," said he. "But, tell me, Watson, what do you make of our
visitor's stick? Since we have been so unfortunate as to miss him
and have no notion of his errand, this accidental souvenir be-
comes of importance. Let me hear you reconstruct the man by an
examination of it."
```

这个输出中的错误少得多，从而证明了 `--psm 6` 可用于OCR均匀文本块。

#### 11.2.10 PSM 7. 将图像视为单行文本

当你处理*单行*均匀文本时，应使用 `--psm 7` 模式。例如，假设我们正在构建一个自动车牌识别系统，需要OCR图11.6中的车牌。

![](img/2eab67832f74a1787680aac4e4425bcf_100_0.png)

图11.6. 我们将要OCR的车牌。

让我们先从使用默认的 `--psm 3` 模式开始：

```
$ tesseract license_plate.png stdout
Estimating resolution as 288
Empty page!!
Estimating resolution as 288
Empty page!!
```

默认的Tesseract模式失败了，完全无法OCR车牌。

然而，如果我们使用 `--psm 7` 并告诉Tesseract将输入视为单行均匀文本，我们就能获得正确的结果：

```
$ tesseract license_plate.png stdout --psm 7
MHOZDW8351
```

我在“OCR Practitioner”套件的“使用ANPR/ALPR进行车牌OCR”章节中展示了如何构建一个完整的ANPR系统——如果你有兴趣了解更多关于OCR的内容，请务必参考该章节。

#### 11.2.11 PSM 8. 将图像视为单个单词

如果你有*单个单词*的均匀文本，你应该考虑使用 `--psm 8`。一个典型的用例是：

- i. 对图像应用文本检测
- ii. 遍历所有文本感兴趣区域
- iii. 提取它们
- iv. 将每个单独的文本感兴趣区域传递给Tesseract进行OCR

例如，让我们考虑图11.7，这是一张店面照片。我们可以尝试使用默认的 `--psm 3` 模式来OCR这张图像：

![](img/2eab67832f74a1787680aac4e4425bcf_101_0.png)

**图11.7.** 一张店面照片。

```
$ tesseract designer.png stdout
MS atts
```

但不幸的是，我们得到的全是乱码。
为了解决这个问题，我们可以使用 `--psm 8`，告诉Tesseract绕过任何页面分割方法，而是将此图像视为单个单词：

```
$ tesseract designer.png stdout --psm 8
Designer
```

果然，`--psm 8` 能够解决问题！
此外，你可能会发现 `--psm 7` 和 `--psm 8` 可以互换使用的情况——两者功能相似，因为我们分别处理的是*单行*或*单个单词*。

#### 11.2.12 PSM 9. 将图像视为圆形中的单个单词

我花了几个小时研究 `--psm 9` 模式，但老实说，*我搞不懂它是干什么的*。我搜索了谷歌并阅读了Tesseract文档，但一无所获——我找不到一个关于圆形PSM预期用途的*具体例子*。
在我看来，有两种方式可以解释这个参数（图11.8）：

- i. 文本实际上在圆圈*内部*（*左*）
- ii. 文本*环绕*一个不可见的圆形/弧形区域（*右*）

![](img/2eab67832f74a1787680aac4e4425bcf_102_0.png)

第二种可能性对我来说*大得多*，但无论我怎么尝试，都无法让这个参数工作。我认为可以安全地假设这个参数很少使用，甚至可能从未使用过——而且，其实现可能有点问题。如果可以的话，我建议避免使用这个PSM。

#### 11.2.13 PSM 10. 将图像视为单个字符

当你*已经从图像中提取出每个单独的字符*后，应将图像视为单个字符进行处理。

回到我们的ANPR示例，假设你已经在输入图像中定位了车牌，然后提取了车牌上的*每个单独字符*——接着你可以使用 `--psm 10` 将每个字符分别通过Tesseract进行OCR识别。

图11.9展示了数字2的示例。让我们尝试使用默认的 `--psm 3` 来OCR它：

![](img/2eab67832f74a1787680aac4e4425bcf_103_0.png)

图11.9. 被纯黑色背景包围的数字"2"。

```
$ tesseract number.png stdout
Estimating resolution as 1388
Empty page!!
Estimating resolution as 1388
Empty page!!
```

Tesseract尝试应用自动页面分割方法，但由于实际上没有"文本页面"，默认的 `--psm 3` 失败并返回空字符串。

我们可以通过使用 `--psm 10` 将输入图像视为单个字符来解决这个问题：

```
$ tesseract number.png stdout --psm 10
2
```

果然，`--psm 10` 解决了这个问题！

#### 11.2.14 PSM 11. 稀疏文本：按任意顺序查找尽可能多的文本

当图像中包含大量需要提取的文本时，检测稀疏文本会很有用。使用此模式时，你通常不关心文本的*顺序/分组*，而是关心*文本本身*。

如果你正在执行信息检索（即文本搜索引擎），通过OCR识别图像数据集中所有能找到的文本，然后通过信息检索算法（tf-idf、倒排索引等）构建基于文本的搜索引擎，那么这些信息会很有用。

图11.10展示了稀疏文本的示例。这里我们有一张来自PyImageSearch（http://pyimg.co/getstarted [35]）"入门"页面的截图。该页面提供了按热门计算机视觉、深度学习和OpenCV主题分组的教程。

![](img/2eab67832f74a1787680aac4e4425bcf_104_0.png)

图11.10. 来自PyImageSearch.com的稀疏文本。

让我们尝试使用默认的 --psm 3 来OCR这个主题列表：

```
$ tesseract website_menu.png stdout
How Do | Get Started?
Deep Learning
Face Applications

Optical Character Recognition (OCR)

Object Detection
```
Object Tracking
Instance Segmentation and Semantic
Segmentation
Embedded and lol Computer Vision
Computer Vision on the Raspberry Pi
Medical Computer Vision
Working with Video
Image Search Engines
Interviews, Case Studies, and Success Stories
My Books and Courses

虽然Tesseract可以OCR文本，但存在一些不正确的行分组和额外的空白。额外的空白和换行是Tesseract自动页面分割算法工作方式的结果——这里它试图推断文档结构，而实际上*没有文档结构*。

为了解决这个问题，我们可以使用 `--psm 11` 将输入图像视为稀疏文本：

```
$ tesseract website_menu.png stdout --psm 11
How Do | Get Started?

Deep Learning

Face Applications

Optical Character Recognition (OCR)

Object Detection

Object Tracking

Instance Segmentation and Semantic

Segmentation

Embedded and lol Computer Vision

Computer Vision on the Raspberry Pi

Medical Computer Vision

Working with Video

Image Search Engines
```

这次Tesseract的结果好多了。

#### 11.2.15 PSM 12. 带OSD的稀疏文本

`--psm 12` 模式本质上与 `--psm 11` 相同，但现在增加了OSD（类似于 `--psm 0`）。

话虽如此，我在让这个模式正常工作时遇到了很多问题，并且找不到一个实际的例子，其结果与 `--psm 11` 有显著差异。

我觉得有必要说明 `--psm 12` 的存在；然而，在实践中，如果你想复制 `--psm 12` 的预期行为，你应该使用 `--psm 0`（用于OSD）后跟 `--psm 11`（用于OCR稀疏文本）的组合。

#### 11.2.16 PSM 13. 原始行：将图像视为单行文本，绕过Tesseract特有的处理技巧

有时，OSD、分割和其他Tesseract特有的内部预处理技术会*损害*OCR性能，原因可能是：

+   i. 降低准确性
ii. 完全检测不到文本

通常，当文本被紧密裁剪、文本是计算机生成/以某种方式风格化的，或者是Tesseract可能无法自动识别的字体时，就会发生这种情况。**当这种情况发生时，考虑将 `--psm 13` 作为"最后手段"。**

要查看此方法的实际效果，请看图11.11，其中包含以风格化字体键入的文本 "*The Old Engine*"，类似于旧式报纸的字体。

![](img/2eab67832f74a1787680aac4e4425bcf_106_0.png)

**图11.11.** 文本在旧报纸中可能出现的样子。

让我们尝试使用默认的 `--psm 3` 来OCR这张图片：

```
$ tesseract the_old_engine.png stdout
Warning. Invalid resolution 0 dpi. Using 70 instead.
Estimating resolution as 491
Estimating resolution as 491
```

Tesseract未能OCR图像，返回空字符串。

现在让我们使用 --psm 13，绕过所有页面分割算法和Tesseract预处理函数，从而将图像视为单行原始文本：

```
$ tesseract the_old_engine.png stdout --psm 13
Warning. Invalid resolution 0 dpi. Using 70 instead.
THE OLD ENGINE.
```

这次我们能够使用 --psm 13 正确OCR文本！

使用 --psm 13 有时可能有点取巧，所以请先尝试穷尽其他页面分割模式。

#### 11.2.17 PSM模式的技巧、建议和最佳实践

习惯Tesseract中的页面分割模式需要*练习*——没有其他办法。我*强烈建议*你：

+   i. 多次阅读本章
ii. 运行本章文本中包含的示例
iii. 然后开始用你自己的图像进行练习

不幸的是，Tesseract没有包含太多关于其PSM模式的文档，也没有具体、易于参考的示例。本章是我尽最大努力为你提供尽可能多的PSM信息，包括你会想要使用每个PSM的实际、真实世界示例。

话虽如此，以下是一些技巧和建议，帮助你快速上手PSM：

+   • 始终从默认的 --psm 3 开始，看看Tesseract输出什么。在最好的情况下，OCR结果是准确的，你就完成了。在最坏的情况下，你现在有了一个需要超越的基线。
- 虽然我提到过 `--psm 13` 是一种"最后手段"类型的模式，但我建议也第二个应用它。这个模式效果出奇地好，*尤其*是如果你已经预处理了图像并二值化了文本。如果 `--psm 13` 有效，你可以停止，或者专注于模式4-8，因为很可能其中一个可以替代13。
- 接下来，应用 `--psm 0` 来验证旋转和书写系统是否被正确检测。如果没有，期望Tesseract在无法正确检测旋转角度和书写系统的图像上表现良好是不合理的。
- 假设书写系统和角度被正确检测，你需要遵循本章中的指南。具体来说，你应该专注于PSM 4-8和10-11。避免使用PSM 1、2、9和12，除非你认为它们有特定的用例。
- 最后，你可能想考虑暴力尝试。按顺序尝试每种模式1-13。这是一种"把意大利面扔到墙上看看什么能粘住"的技巧，但你偶尔会走运。

**如果你发现无论使用什么页面分割模式，Tesseract都没有给你想要的准确性，不要惊慌或沮丧——这都是过程的一部分。** OCR是一门艺术，也是一门科学。列奥纳多·达·芬奇并不是一开始就画出了*蒙娜丽莎*。这是一项需要练习才能掌握的技能。

我们只是触及了OCR可能性的皮毛。本书的其余部分将更深入地探讨，并帮助你更好地磨练这门艺术。

### 11.3 总结

在本章中，你学习了Tesseract的14种页面分割模式（PSM）。应用正确的PSM对于正确OCR输入图像*至关重要*。

简单来说，你对PSM的选择可能意味着图像被准确OCR与从Tesseract返回*无结果*或*无意义结果*之间的区别。

Tesseract内部的14种PSM中的每一种都对你的输入图像做出了假设，例如一个文本块（例如，扫描的章节）、单行文本（可能是章节中的单个句子），甚至是单个单词（例如，车牌/号码牌）。

获得准确OCR结果的关键是：

+   i. 使用OpenCV（或你选择的图像处理库）清理输入图像，去除噪声，并可能将文本从背景中分割出来
ii. 应用Tesseract，注意使用与任何预处理输出相对应的正确PSM模式

例如，如果你正在构建一个自动车牌识别器（我们将在“OCR从业者”系列的“使用ANPR/ALPR进行车牌OCR”章节中实现），那么我们会利用OpenCV首先检测图像中的车牌。这可以通过图像处理技术或专用的目标检测器来实现，例如HOG + 线性SVM [36]、Faster R-CNN [37]、SSD [38]、YOLO [39]等。

一旦我们检测到车牌，我们就会将字符从车牌中分割出来，使得字符在黑色背景上呈现为白色（前景）。

最后一步是将二值化的车牌字符传递给Tesseract进行OCR。我们对页面分割模式（PSM）的选择将是*正确*与*错误*结果之间的区别。

由于车牌可以被视为“单行文本”或“单个单词”，我们可能需要尝试`--psm 7`或`--psm 8`。`--psm 13`*可能*也有效，但使用默认设置（`--psm 3`）在这里不太可能奏效，因为我们*已经*对图像质量进行了大量预处理。

**我强烈建议你花相当多的时间探索本章中的所有示例，甚至回头再读一遍——从Tesseract的页面分割模式中可以学到很多知识。**

然后，开始将各种PSM模式应用于你自己的图像。在此过程中记录你的结果：

- 它们符合你的预期吗？
- 你得到了正确的结果吗？
- Tesseract是否未能OCR图像，返回了空字符串？
- Tesseract是否返回了完全无意义的结果？

你对PSM的实践越多，获得的经验就越多，这将使你*更容易*在自己的项目中正确应用OCR。

# 第12章

## 使用基础图像处理改进OCR结果

在上一章中，你学习了如何通过提供适当的页面分割模式（PSM）来提高Tesseract OCR的准确性。PSM允许你根据特定的图像及其捕获环境选择分割方法。

然而，有时仅更改PSM模式是不够的，你需要使用一些计算机视觉和图像处理技术在将图像传递给Tesseract OCR引擎*之前*清理图像。

具体使用*哪些*图像处理算法或技术*在很大程度上*取决于你的具体情况、项目要求和输入图像；然而，话虽如此，**在OCR*之前*应用图像处理来清理图像以积累经验仍然很重要。**

本章将为你提供这样一个示例。然后，你可以将此示例作为起点，使用基础图像处理为OCR清理你的图像。

### 12.1 章节学习目标

在本章中，你将：

- i. 学习基础图像处理如何*显著*提高Tesseract OCR的准确性
- ii. 了解如何应用阈值处理、距离变换和形态学操作来清理图像
- iii. 比较应用图像处理流程*之前*和*之后*的OCR准确性
- iv. 了解在哪里学习为你的特定应用构建图像处理流程

### 12.2 图像处理与Tesseract OCR

我们将从回顾项目目录结构开始本章。然后，我们将查看一个示例图像，无论使用何种PSM模式，Tesseract OCR都无法正确OCR该输入图像。接着，我们将应用一些图像处理和OpenCV来预处理和清理输入，使Tesseract能够成功OCR图像。最后，我们将了解在哪里可以提升你的计算机视觉技能，以便你能构建有效的图像处理流程，就像本章中的这个一样。让我们开始吧！

#### 12.2.1 项目结构

让我们从回顾项目目录结构开始：

```
|-- challenging_example.png
|-- process_image.py
```

本项目涉及一个我在Stack Overflow上收集的具有挑战性的示例图像（图12.1）。`challenging_example.png`在当前状态下完全无法与Tesseract配合工作（即使使用Tesseract v4的深度学习能力）。为了解决这个问题，我们将开发一个图像处理脚本`process_image.py`，为图像进行预处理，使其能够成功地被Tesseract OCR。

![](img/2eab67832f74a1787680aac4e4425bcf_111_0.png)

```
pyimagesearch:~$ tesseract challenging_example.png stdout --psm 8
Warning: Invalid resolution 0 dpi. Using 70 instead.
12:04
```

图12.1. 此图像发布在Stack Overflow上（http://pyimg.co/wzafk [40]），社区贡献者讨论了多种解决方案。我们将使用同一张图像来学习使用OpenCV进行预处理和清理的技术，以确保Tesseract OCR成功。

#### 12.2.2 当Tesseract自身无法OCR图像时

在本章中，我们将对图12.1中的图像进行OCR。作为人类，我们可以轻松地看到这张图像包含文本“12-14”，但对于计算机来说，它带来了几个挑战，包括：

- 复杂的、有纹理的背景
- 背景不一致——*左侧*明显比*右侧*亮
- 背景中的文本带有一定的斜面，可能使得前景文本与背景的分割更加困难
- 图像*顶部*有许多黑色斑块，也使得文本分割更具挑战性

为了演示在当前状态下分割这张图像有多困难，让我们对原始图像应用Tesseract：

```
$ tesseract challenging_example.png stdout
Warning: Invalid resolution 0 dpi. Using 70 instead.

Estimating resolution as 169
```

使用默认的PSM模式（`--psm 3`；全自动页面分割，但无OSD），**Tesseract完全无法OCR该图像，返回空输出。**

如果你尝试第11章中的各种PSM设置，你会发现唯一能返回*任何输出*的PSM模式之一是`--psm 8`（将图像视为单个单词）：

```
$ tesseract challenging_example.png stdout --psm 8
Warning: Invalid resolution 0 dpi. Using 70 instead.
T2eti@ce
```

不幸的是，无论使用何种PSM模式，Tesseract在当前状态下完全无法OCR这张图像，要么什么也不返回，要么返回完全无意义的内容。那么，在这些情况下我们该怎么办？我们是否将这张图像标记为“无法OCR”，然后继续下一个项目？

**别急——我们只需要一点图像处理。**

#### 12.2.3 为OCR实现图像处理流程

在本节中，我将向你展示如何使用OpenCV库设计一个巧妙的图像处理流程，来帮助我们预处理和清理输入图像。结果将是一张更清晰的图像，Tesseract可以正确地进行OCR。

我通常不包含图像子步骤的结果。但在这里我会包含，因为我们将执行的图像处理操作会改变图像在每个步骤的外观。你将看到阈值处理、形态学操作等的子步骤图像结果，以便你可以轻松地跟随操作。

话虽如此，打开一个新文件，将其命名为`process_image.py`，并插入以下代码：

```
# import the necessary packages
import numpy as np
import pytesseract
import argparse
import imutils
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input image to be OCR'd")
args = vars(ap.parse_args())
```

导入我们的包（包括用于流程的OpenCV和用于OCR的PyTesseract）后，我们解析输入的`--image`命令行参数。

现在让我们深入了解图像处理流程：

```
# load the input image and convert it to grayscale
image = cv2.imread(args["image"])
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# threshold the image using Otsu's thresholding method
thresh = cv2.threshold(gray, 0, 255,
    cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]
cv2.imshow("Otsu", thresh)
```

这里我们加载输入`--image`并将其转换为灰度图（**第15和16行**）。使用我们的`gray`图像，我们应用Otsu自动阈值算法，如**图12.2**所示（**第19和20行**）。鉴于我们通过`cv2.THRESH_BINARY_INV`标志反转了二值阈值，我们希望OCR的文本现在是白色（前景），并且我们开始看到部分背景被移除。

在我们的图像准备好进行OCR之前，还有很多工作要做，那么让我们看看接下来会发生什么：

```python
# apply a distance transform which calculates the distance to the
# closest zero pixel for each pixel in the input image
dist = cv2.distanceTransform(thresh, cv2.DIST_L2, 5)

# normalize the distance transform such that the distances lie in
# the range [0, 1] and then convert the distance transform back to
# an unsigned 8-bit integer in the range [0, 255]
dist = cv2.normalize(dist, dist, 0, 1.0, cv2.NORM_MINMAX)
dist = (dist * 255).astype("uint8")
cv2.imshow("Dist", dist)

# threshold the distance transform using Otsu's method
dist = cv2.threshold(dist, 0, 255,
    cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]
cv2.imshow("Dist Otsu", dist)
```

**第25行**对我们的`thresh`图像应用了距离变换，使用了5 x 5的`maskSize`——这个计算确定了输入图像中每个像素到最近的0像素（黑色）的距离。随后，我们将`dist`归一化并缩放到[0, 255]的范围（**第30和31行**）。距离变换开始揭示数字本身，因为前景像素到背景像素之间存在*较大的距离*。距离变换还有一个额外的好处，就是可以清理图像背景中的大部分噪声。关于此变换的更多细节，请参考OpenCV文档：http://pyimg.co/ks3wp [41]。

接下来，我们*再次*应用Otsu阈值方法，但这次是针对`dist`图（**第35和36行**），其结果如图12.3所示。请注意，我们没有使用反二值化阈值（我们去掉了标志中的_INV部分），因为我们希望文本保持在前景（白色）。

**图12.3.** 对我们的图像应用距离变换开始揭示数字本身。

让我们继续清理前景：

```python
# apply an "opening" morphological operation to disconnect components
# in the image
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (7, 7))
opening = cv2.morphologyEx(dist, cv2.MORPH_OPEN, kernel)
cv2.imshow("Opening", opening)
```

应用开运算形态学操作（即先膨胀后腐蚀）可以断开连接的斑块并移除噪声（**第41和42行**）。图**12.4**展示了我们的开运算有效地将“1”字符与图像*顶部*的斑块（*品红色圆圈*）断开。

**图12.4.** 通常，处理流程涉及形态学操作，例如开运算（先膨胀后腐蚀）。

此时，我们可以从图像中提取轮廓并进行过滤，以*仅*显示数字：

```python
# find contours in the opening image, then initialize the list of
# contours which belong to actual characters that we will be OCR'ing
cnts = cv2.findContours(opening.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
chars = []

# loop over the contours
for c in cnts:
    # compute the bounding box of the contour
    (x, y, w, h) = cv2.boundingRect(c)

    # check if contour is at least 35px wide and 100px tall, and if
    # so, consider the contour a digit
    if w >= 35 and h >= 100:
        chars.append(c)
```

在二值图像中提取轮廓意味着我们想要找到所有孤立的前景斑块。**第47和48行**找到了所有轮廓（包括字符和噪声）。

在找到*所有*轮廓（`cnts`）之后，我们需要确定*哪些要丢弃*以及*哪些要添加到我们的字符列表中*。**第53–60行**遍历`cnts`，过滤掉宽度不足35像素且高度不足100像素的轮廓。通过测试的轮廓被添加到`chars`列表中。

现在我们已经分离出了字符轮廓，让我们清理周围区域：

```python
# compute the convex hull of the characters
chars = np.vstack([chars[i] for i in range(0, len(chars))])
hull = cv2.convexHull(chars)

# allocate memory for the convex hull mask, draw the convex hull on
# the image, and then enlarge it via a dilation
mask = np.zeros(image.shape[:2], dtype="uint8")
cv2.drawContours(mask, [hull], -1, 255, -1)
mask = cv2.dilate(mask, None, iterations=2)
cv2.imshow("Mask", mask)

# take the bitwise of the opening image and the mask to reveal *just*
# the characters in the image
final = cv2.bitwise_and(opening, opening, mask=mask)
```

为了消除字符周围的所有斑块，我们：

- 计算将包围*所有*数字的凸包（**第63和64行**）
- 为掩码分配内存（**第68行**）
- 绘制数字的凸包（**第69行**）
- 放大（膨胀）掩码（**第70行**）

这些凸包掩码操作的效果如图12.5（上）所示。通过**第75行**计算按位与（`opening`和`mask`之间），清理了我们的`opening`图像，并生成了仅包含数字、没有背景噪声的`final`图像，如图12.5（下）所示。

**图12.5.** *上：* 字符轮廓的凸包`mask`。*下：* 计算`opening`和`mask`按位与后的`final`结果。

**我们的图像处理流程到此结束——我们现在拥有了一张干净的图像，可以很好地与Tesseract配合使用。** 让我们执行OCR并显示结果：

```python
# OCR the input image using Tesseract
options = "--psm 8 -c tessedit_char_whitelist=0123456789"
text = pytesseract.image_to_string(final, config=options)
print(text)

# show the final output image
cv2.imshow("Final", final)
cv2.waitKey(0)
```

利用我们在第7章和第11章学到的Tesseract选项知识，我们构建了`options`设置（**第78行**）：

- **PSM：** “将图像视为单个单词”
- **白名单：** 结果中只会出现数字0-9（没有符号或字母）

使用我们的设置对图像进行OCR（**第79行**）后，我们在终端显示`text`，并在屏幕上保留所有流程步骤图像（包括`final`图像），直到按下按键（**第83和84行**）。

#### 12.2.4 基本图像处理与Tesseract OCR结果

让我们测试一下我们的图像处理程序。打开终端并启动`process_image.py`脚本：

```
$ python process_image.py --image challenging_example.png
1214
```

**成功！** 通过使用一些基本的图像处理和OpenCV库，我们能够清理输入图像，然后使用Tesseract正确地进行OCR，*即使*Tesseract无法对原始输入图像进行OCR！

#### 12.2.5 我应该如何提高我的图像处理流程技能？

计算机视觉的关键在于为手头的特定任务使用正确的工具。你是否希望向你的工具库中添加更多的计算机视觉工具，以便构建有效的图像处理流程，从而提高你的OCR或其他项目的准确性？

掌握计算机视觉需要时间、学习以及接触许多实际且具有挑战性的问题。就像你花了10年时间收集车库或棚子里的所有工具一样，你的计算机视觉工具库不会在一夜之间装满。如果你投资于自己的教育，并参与诸如Stack Overflow、Reddit和PyImageSearch社区论坛上讨论的项目，你仍然可以取得进步。

如果你需要帮助来提升图像处理技能，我建议你阅读我的OpenCV入门书籍《Practical Python and OpenCV + Case Studies》（http://pyimg.co/ppao [2]）。要获得计算机视觉领域广度和深度的详细教育，包括高级技术和概念，你应该加入PyImageSearch Gurus课程（http://pyimg.co/gurus [19]）。

PyImageSearch社区论坛可以在你购买PyImageSearch.com的最高级别产品（例如PyImageSearch Gurus）时访问。在论坛内，终身学习者们每天都在讨论和协作解决具有挑战性的问题和潜在的解决方案，他们优先考虑自己的教育和职业发展。有时项目是PyImageSearch博客文章、课程或章节的衍生品，与他们的挑战相关。其他时候，成员们讨论高级Kaggle竞赛或他们在工作或自由职业中负责的项目。立即加入PyImageSearch社区！请发送电子邮件到我的收件箱，我的一位招生顾问将帮助你开始：http://pyimg.co/contact。

### 12.3 总结

在本章中，你了解到使用 Tesseract OCR 引擎获得足够的 OCR 精度时，基本的图像处理可能是一个*要求*。

虽然第 11 章介绍的页面分割模式（PSMs）在应用 Tesseract 时*极其重要*，但有时仅靠 PSMs 本身并不足以对图像进行 OCR。**通常，当输入图像的背景复杂，而 Tesseract 的基本分割方法无法正确地将前景文本与背景分割开时，就会发生这种情况。** 当这种情况发生时，你需要开始应用计算机视觉和图像处理来清理输入图像。

并非所有用于 OCR 的图像处理流程都相同。对于这个特定的例子，我们可以结合使用阈值处理、距离变换和形态学操作。然而，你的示例图像可能需要对这些操作的参数进行额外调整，或者需要完全不同的图像处理操作！

在下一章中，你将学习如何使用拼写检查算法进一步改进 OCR 结果。

## 第 13 章

## 使用拼写检查改进 OCR 结果

在第 9 章中，你学习了如何使用 `textblob` 库和 Tesseract 自动 OCR 文本，然后将其翻译成另一种语言。本章也将使用 `textblob`，但这次是通过自动拼写检查 OCR 文本来提高 OCR 精度。

**期望*任何* OCR 系统，即使是先进的 OCR 引擎，达到 100% 的准确率是不现实的。** 这在实践中不会发生。不可避免地，输入图像中的噪声、Tesseract 未训练过的非标准字体，或不理想的图像质量都会导致 Tesseract 出错，错误地 OCR 一段文本。

当这种情况发生时，你需要创建规则和启发式方法来提高输出 OCR 质量。你应该首先查看的规则和启发式方法之一是**自动拼写检查**。例如，如果你正在 OCR 一本书，你可以使用拼写检查作为在 OCR 过程后自动纠正的尝试，从而创建一个更好、更准确的数字化文本版本。

### 13.1 本章学习目标

在本章中，你将：

- i. 学习如何使用 `textblob` 包进行拼写检查
- ii. OCR 一段包含拼写错误的文本
- iii. 自动纠正 OCR 文本的拼写

### 13.2 OCR 与拼写检查

我们将从回顾项目目录结构开始本章。然后，我将向你展示如何实现一个 Python 脚本，该脚本可以自动 OCR 一段文本，然后使用 `textblob` 库对其进行拼写检查。一旦我们的脚本实现完成，我们将其应用于我们的示例图像。最后，我们将讨论拼写检查的准确性，包括与自动拼写检查相关的一些局限性和缺点。

#### 13.2.1 项目结构

我们的 OCR 拼写检查器的项目目录结构非常简单：

```
|-- comic_spelling.png
|-- ocr_and_spellcheck.py
```

这里我们只有一个 Python 脚本，`ocr_and_spellcheck.py`。该脚本执行以下操作：

- 1. 从磁盘加载 `comic_spelling.png`
- 2. OCR 图像中的文本
- 3. 对其应用拼写检查

通过应用拼写检查，我们理想情况下能够提高脚本的 OCR 精度，*无论*：

- 1. 输入图像本身存在拼写错误
- 2. Tesseract 错误地 OCR 了字符

#### 13.2.2 实现我们的 OCR 拼写检查脚本

让我们开始实现我们的 OCR 和拼写检查脚本。

打开一个新文件，将其命名为 `ocr_and_spellcheck.py`，并插入以下代码：

```python
# import the necessary packages
from textblob import TextBlob
import pytesseract
import argparse
```

**第 2-5 行**导入了我们所需的 Python 包。你应该注意到 `textblob` 包的使用，我们在第 9 章中曾用它将 OCR 文本从一种语言翻译成另一种语言。我们将在本章中使用 `textblob`，**但这次是使用它的自动拼写检查实现。**

**第 8-11 行**解析我们的命令行参数。我们只需要一个参数 `--image`，即输入图像的路径：

接下来，我们可以从磁盘加载图像并对其进行 OCR：

```python
5  import cv2
6
7  # construct the argument parser and parse the arguments
8  ap = argparse.ArgumentParser()
9  ap.add_argument("-i", "--image", required=True,
10     help="path to input image to be OCR'd")
11 args = vars(ap.parse_args())
```

**第 15 行**使用提供的路径从磁盘加载输入 `image`。然后，我们将颜色通道顺序从 BGR（OpenCV 的默认顺序）转换为 RGB（Tesseract 和 `pytesseract` 所期望的）。

图像加载后，我们调用 `image_to_string` 对图像进行 OCR。然后，我们在屏幕上显示拼写检查*之前*的 OCR 文本（**第 19-25 行**）。

```python
13 # load the input image and convert it from BGR to RGB channel
14 # ordering
15 image = cv2.imread(args["image"])
16 rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
17
18 # use Tesseract to OCR the image
19 text = pytesseract.image_to_string(rgb)
20
21 # show the text *before* ocr-spellchecking has been applied
22 print("BEFORE SPELLCHECK")
23 print("==================")
24 print(text)
25 print("\n")
```

然而，可能存在拼写错误，例如用户在创建图像时拼写错误，或由 Tesseract 错误地 OCR 一个或多个字符引起的“打字错误”——要解决这个问题，我们需要利用 `textblob`：

```python
27 # apply spell checking to the OCR'd text
28 tb = TextBlob(text)
29 corrected = tb.correct()
```

**第 28 行**从 OCR 文本构建一个 TextBlob 对象。然后，我们通过 correct() 方法（第 29 行）应用自动拼写检查纠正。纠正后的文本（即拼写检查后）随后显示在终端（第 32-34 行）。

```python
30
31  # show the text after ocr-spellchecking has been applied
32  print("AFTER SPELLCHECK")
33  print("==================")
34  print(corrected)
```

#### 13.2.3 OCR 拼写检查结果

我们现在准备对示例图像应用 OCR 拼写检查。

打开终端并执行以下命令：

```
$ python ocr_and_spellcheck.py --image comic_spelling.png
BEFORE SPELLCHECK
==================
Why can't yu
spel corrctly?

AFTER SPELLCHECK
==================
Why can't you
spell correctly?
```

图 13.1 显示了我们的示例图像（通过 Explosm 漫画生成器 (http://explosm.net/rcg [27]) 创建），其中包含拼写错误的单词。使用 Tesseract，我们可以 OCR 出带有原始拼写错误的文本。

![](img/2eab67832f74a1787680aac4e4425bcf_123_0.png)

图 13.1. 显示我们将要 OCR 的文本的 Explosm 漫画。

需要注意的是，这些拼写错误是*故意*引入的——在你的 OCR 应用中，这些拼写错误可能自然存在于你的输入图像中，*或者* Tesseract 可能错误地 OCR 了某些字符。

正如我们的输出所示，我们能够使用 `textblob` 纠正这些拼写错误，将单词“*yu* ⇒ *you*”、“*spel* ⇒ *spell*”和“*corrctly* ⇒ *correctly*”进行了纠正。

#### 13.2.4 局限性和缺点

拼写检查算法最大的问题之一是**大多数拼写检查器需要*一些*人工干预才能准确。** 当我们犯拼写错误时，我们的文字处理器会自动检测错误并提出候选修正——通常是拼写检查器*认为*我们想要拼写的两三个单词。除非我们拼错了一个单词，否则十有八九，我们可以在拼写检查器提出的候选词中找到我们*想要*使用的单词。

我们可能选择*移除*那个人工干预部分，而是允许拼写检查器根据内部拼写检查算法使用它认为最可能的单词。我们冒着将只有轻微拼写错误的单词替换为在句子或段落原始上下文中没有意义的单词的风险。因此，在依赖*完全自动*的拼写检查器时，你应该谨慎。存在将错误的单词（相对于正确但有轻微拼写错误的单词）插入到输出 OCR 文本中的风险。

如果你发现拼写检查损害了你的 OCR 精度，你可能需要：

- i. 研究除 `textblob` 库中包含的通用拼写检查算法之外的替代拼写检查算法
- ii. 用基于启发式的方法（例如，正则表达式匹配）替代拼写检查
- iii. 允许拼写错误存在，记住任何 OCR 系统都不是 100% 准确的

### 13.3 总结

在本章中，你学习了如何通过应用自动拼写检查来改进 OCR 结果。**虽然我们的方法在特定示例中效果很好，*但它可能在其他情况下效果不佳*！** 请记住，拼写检查算法通常需要少量的人工干预。大多数拼写检查器会自动检查文档中的拼写错误，然后向人类用户*提出*一系列候选修正。最终的拼写检查决定权在*人类*手中。

## 第13章 通过拼写检查改进OCR结果

当我们移除人工干预环节，转而让拼写检查算法自行选择其认为最合适的修正时，那些仅有轻微拼写错误的词语可能会被替换成在原始句子语境中毫无意义的词语。在您自己的OCR应用中使用拼写检查，尤其是*自动*拼写检查时，请务必谨慎——在某些情况下，它有助于提高OCR的准确性，但在其他情况下，它可能会损害准确性。

## 第14章 使用OpenCV在图像中查找文本块

到目前为止，本书一直依赖Tesseract OCR引擎来*检测*输入图像中的文本，但正如我们在第12章所发现的，**有时Tesseract需要在我们实际进行OCR之前得到一点帮助。**

本章将更深入地探讨这一想法，展示计算机视觉和图像处理技术如何用于在复杂的输入图像中*定位*文本区域。一旦我们定位了文本，就可以从输入图像中提取文本感兴趣区域（ROI），然后使用Tesseract对其进行OCR。

作为一个案例研究，我们将开发一个计算机视觉系统，该系统能够自动定位护照扫描件中的机读区（MRZ）。MRZ包含护照持有人的姓名、护照号码、国籍、出生日期、性别和护照有效期等信息。

通过自动OCR该区域，我们可以帮助TSA（美国运输安全管理局）工作人员和移民官员更快速地处理旅客，减少排队时间（更不用说等待排队带来的压力和焦虑了）。

### 14.1 本章学习目标

在本章中，您将：

- i. 学习如何使用图像处理技术和OpenCV库在输入图像中定位文本
- ii. 提取定位的文本并使用Tesseract进行OCR
- iii. 构建一个示例护照阅读器项目，能够自动检测、提取并OCR护照图像中的MRZ

### 14.2 使用图像处理在图像中查找文本

在本章的第一部分，我们将简要回顾什么是护照MRZ。然后，我将向您展示如何实现一个Python脚本来检测和提取输入图像中的MRZ。一旦MRZ被提取出来，我们就可以使用Tesseract对其进行OCR。

#### 14.2.1 什么是机读区？

护照是一种看起来像小笔记本的旅行证件。该证件由您所在国家的政府签发，包含识别您个人身份的信息，包括您的姓名、地址等。

您通常在国际旅行时使用护照。一旦您到达目的地国家，移民官员会检查您的护照，验证您的身份，然后在您的护照上盖上入境日期的印章。

在您的护照内部，您会找到您的个人身份信息（图14.1）。如果您查看护照的*底部*，您会看到2-3行固定宽度的字符。

1型护照有三行，每行30个字符，而3型护照有两行，每行44个字符。

这些行被称为您护照的**MRZ**。

MRZ编码了您的个人身份信息，包括：

- 姓名
- 护照号码
- 国籍
- 出生日期/年龄
- 性别
- 护照有效期

在计算机和MRZ出现之前，TSA工作人员和移民官员必须审查您的护照并繁琐地验证您的身份。这是一项耗时的任务，不仅对官员来说单调乏味，对那些不得不耐心地在长长的移民队伍中等待的旅客来说也令人沮丧。

MRZ允许TSA工作人员快速扫描您的信息，验证您的身份，然后让您更快地通过队伍，从而减少排队长度（更不用说减轻旅客和官员双方的压力了）。

在本章的其余部分，您将学习如何使用OpenCV和Tesseract实现一个自动护照MRZ扫描器。

![](img/2eab67832f74a1787680aac4e4425bcf_128_0.png)

**图14.1.** 护照显示*底部*有3行固定宽度的字符。

#### 14.2.2 项目结构

在我们构建MRZ阅读器并扫描护照图像之前，让我们先回顾一下本项目的目录结构：

```
|-- passports
|   |-- passport_01.png
|   |-- passport_02.png
|-- ocr_passport.py
```

这里我们只有一个Python脚本，`ocr_passport.py`，顾名思义，它用于从磁盘加载护照图像并进行扫描。

在`passports`目录中，我们有两张图片，`passport_01.png`和`passport_02.png`——这些图片包含示例扫描的护照。我们的`ocr_passport.py`脚本将从磁盘加载这些图片，定位它们的MRZ区域，然后进行OCR。

#### 14.2.3 在护照图像中定位MRZ

让我们学习如何使用OpenCV和图像处理来定位护照图像的MRZ。

在您的项目目录结构中打开`ocr_passport.py`文件，并插入以下代码：

```
1 # import the necessary packages
2 from imutils.contours import sort_contours
3 import numpy as np
4 import pytesseract
5 import argparse
6 import imutils
7 import sys
8 import cv2
9
10 # construct the argument parser and parse the arguments
11 ap = argparse.ArgumentParser()
12 ap.add_argument("-i", "--image", required=True,
13     help="path to input image to be OCR'd")
14 args = vars(ap.parse_args())
```

我们从**第2-8行**开始导入所需的Python包。到本书的这个阶段，这些导入对您来说应该已经相当熟悉了。唯一的例外可能是**第2行**的`sort_contours`导入——这个函数是做什么的？

`sort_contours`函数将接受一组使用OpenCV的`cv2.findContours`函数找到的输入轮廓。然后，`sort_contours`将对这些轮廓进行排序，可以是水平方向（*从左到右*或*从右到左*）或垂直方向（*从上到下*或*从下到上*）。

我们执行这个排序操作是因为OpenCV的`cv2.findContours`不保证轮廓的顺序。我们需要*显式地对它们进行排序*，以便能够访问护照图像*底部*的MRZ行。执行此排序操作将使检测MRZ区域*容易得多*（正如我们将在本实现的后面看到的）。

**第11-14行**解析我们的命令行参数。这里只需要一个参数，即输入`--image`的路径。

处理完导入和命令行参数后，我们可以继续加载输入图像并为MRZ检测做准备：

```
16 # load the input image, convert it to grayscale, and grab its
17 # dimensions
18 image = cv2.imread(args["image"])
19 gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
20 (H, W) = gray.shape
21
22 # initialize a rectangular and square structuring kernel
23 rectKernel = cv2.getStructuringElement(cv2.MORPH_RECT, (25, 7))
24 sqKernel = cv2.getStructuringElement(cv2.MORPH_RECT, (21, 21))
25
26 # smooth the image using a 3x3 Gaussian blur and then apply a
27 # blackhat morphological operator to find dark regions on a light
28 # background
29 gray = cv2.GaussianBlur(gray, (3, 3), 0)
30 blackhat = cv2.morphologyEx(gray, cv2.MORPH_BLACKHAT, rectKernel)
31 cv2.imshow("Blackhat", blackhat)
```

**第18和19行**从磁盘加载我们的输入`image`，然后将其转换为灰度图，以便我们可以对其应用基本的图像处理程序（再次记住，我们的目标是*无需*利用机器学习来检测护照的MRZ）。然后我们在**第20行**获取输入图像的空间尺寸（宽度和高度）。

**第23和24行**初始化两个核，我们稍后将在应用形态学操作时使用，特别是闭运算。目前，请注意第一个核是矩形的，宽度大约是高度的3倍。第二个核是正方形的。这些核将使我们能够闭合MRZ字符之间的间隙和MRZ行之间的开口。

**第29行**应用高斯模糊以减少高频噪声。然后我们在**第30行**对模糊的灰度图像应用黑帽形态学操作。

黑帽操作用于在浅色背景（即护照背景）上揭示深色区域（即MRZ文本）。由于护照文本在浅色背景上总是黑色的（至少在这个数据集中），黑帽操作是合适的。图14.2显示了应用黑帽操作的输出。

在图14.2中，*左侧*显示了我们的原始输入图像，而*右侧*显示了黑帽操作的输出。请注意，在此操作之后，文本变得非常清晰，而大部分背景噪声已被移除。

## 14.2. 使用图像处理在图像中查找文本

MRZ检测的下一步是使用Scharr算子计算黑帽图像的梯度幅值表示：

```python
# compute the Scharr gradient of the blackhat image and scale the
# result into the range [0, 255]
grad = cv2.Sobel(blackhat, ddepth=cv2.CV_32F, dx=1, dy=0, ksize=-1)
grad = np.absolute(grad)
(minVal, maxVal) = (np.min(grad), np.max(grad))
grad = (grad - minVal) / (maxVal - minVal)
grad = (grad * 255).astype("uint8")
cv2.imshow("Gradient", grad)
```

**第35和36行**计算黑帽图像沿x轴的Scharr梯度，这揭示了图像中不仅在浅色背景下显得暗，而且在梯度上存在垂直变化的区域，例如MRZ文本区域。然后，我们获取此梯度图像，并使用最小/最大缩放将其缩放回[0, 255]的范围（**第37–39行**）。生成的梯度图像随后显示在我们的屏幕上（图14.3）。

下一步是尝试检测MRZ的实际*行*：

```python
# apply a closing operation using the rectangular kernel to close
# gaps in between letters -- then apply Otsu's thresholding method
grad = cv2.morphologyEx(grad, cv2.MORPH_CLOSE, rectKernel)
thresh = cv2.threshold(grad, 0, 255,
    cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]
cv2.imshow("Rect Close", thresh)
```

```python
# perform another closing operation, this time using the square
# kernel to close gaps between lines of the MRZ, then perform a
# series of erosions to break apart connected components
thresh = cv2.morphologyEx(thresh, cv2.MORPH_CLOSE, sqKernel)
thresh = cv2.erode(thresh, None, iterations=2)
cv2.imshow("Square Close", thresh)
```

首先，我们使用矩形核应用闭运算（**第44–46行**）。此闭运算旨在闭合MRZ字符之间的间隙。然后，我们使用Otsu方法应用阈值处理，自动对图像进行二值化（图14.3）。我们可以看到，阈值图中包含了MRZ的每一行。

接着，我们使用方形核的闭运算来闭合实际行之间的间隙（**第52行**）。`sqKernel`是一个*21 x 21*的核，它试图闭合行之间的间隙，从而产生一个对应于MRZ的大矩形区域。

然后执行一系列腐蚀操作，以分离在闭运算过程中可能连接起来的连通分量（**第53行**）。这些腐蚀也有助于去除与MRZ无关的小斑点。

这些操作的结果可以在图14.3中看到。注意MRZ区域是图像*底部*三分之一处的一个大矩形斑块。

现在我们的MRZ区域可见了，让我们在`thresh`图像中查找轮廓——这个过程将使我们能够检测并提取MRZ区域：

```python
# find contours in the thresholded image and sort them from bottom
# to top (since the MRZ will always be at the bottom of the passport)
cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
cnts = sort_contours(cnts, method="bottom-to-top")[0]

# initialize the bounding box associated with the MRZ
mrzBox = None
```

**第58–61行**在阈值图像中检测轮廓。然后我们按*从下到上*的顺序对它们进行排序。你可能会问，为什么是*从下到上*？

很简单：MRZ区域总是位于输入护照图像的*底部*三分之一处。我们利用这个*先验*知识来利用图像的结构。如果我们知道要寻找一个*总是*出现在图像*底部*的大矩形区域，***为什么不先从底部开始搜索呢？***

在应用图像处理操作时，始终看看是否有办法利用你对问题的了解。不要过度复杂化你的图像处理流程。利用任何领域知识来简化问题。

**第64行**初始化`mrzBox`，即与MRZ区域关联的边界框。

我们将在以下代码块中尝试找到`mrzBox`：

```python
# loop over the contours
for c in cnts:
    # compute the bounding box of the contour and then derive the
    # how much of the image the bounding box occupies in terms of
    # both width and height
    (x, y, w, h) = cv2.boundingRect(c)
    percentWidth = w / float(W)
    percentHeight = h / float(H)

    # if the bounding box occupies > 80% width and > 4% height of the
    # image, then assume we have found the MRZ
    if percentWidth > 0.8 and percentHeight > 0.04:
        mrzBox = (x, y, w, h)
        break
```

我们在**第67行**开始循环遍历检测到的轮廓。我们计算每个轮廓的边界框，然后确定边界框占据图像的百分比（**第72和73行**）。

我们计算边界框的大小（相对于原始输入图像）以过滤我们的轮廓。请记住，我们的MRZ是一个跨越护照几乎整个宽度的大矩形区域。

因此，**第77行**利用这一知识，确保检测到的边界框*至少*跨越图像宽度的80%以及高度的4%。只要当前边界框区域通过这些测试，我们就更新`mrzBox`并从循环中`break`。

我们现在可以继续处理MRZ区域本身：

```python
# if the MRZ was not found, exit the script
if mrzBox is None:
    print("[INFO] MRZ could not be found")
    sys.exit(0)

# pad the bounding box since we applied erosions and now need to
# re-grow it
(x, y, w, h) = mrzBox
pX = int((x + w) * 0.03)
pY = int((y + h) * 0.03)
(x, y) = (x - pX, y - pY)
(w, h) = (w + (pX * 2), h + (pY * 2))

# extract the padded MRZ from the image
mrz = image[y:y + h, x:x + w]
```

**第82–84行**处理未找到MRZ区域的情况——这里，我们退出脚本。如果意外地将*不*包含护照的图像传递给脚本，或者护照图像质量低/噪声太大，导致我们的基本图像处理流程无法处理，就可能发生这种情况。

假设我们*确实*找到了MRZ，下一步是填充边界框区域。我们执行此填充是因为在尝试检测MRZ本身时（回到**第53行**），我们应用了一系列腐蚀操作。

然而，我们需要填充此区域，以使MRZ字符不接触ROI的边界。如果字符接触图像边界，Tesseract的OCR过程可能不准确。

**第88行**解包边界框坐标。然后我们在每个方向上填充MRZ区域3%（**第89–92行**）。

一旦MRZ被填充，我们使用数组切片从图像中提取它（**第95行**）。

提取MRZ后，最后一步是应用Tesseract进行OCR：

```python
# OCR the MRZ region of interest using Tesseract, removing any
# occurrences of spaces
mrzText = pytesseract.image_to_string(mrz)
mrzText = mrzText.replace(" ", "")
print(mrzText)

# show the MRZ image
cv2.imshow("MRZ", mrz)
cv2.waitKey(0)
```

**第99行**对护照的MRZ区域进行OCR。然后我们显式地从MRZ文本中移除任何空格（**第100行**），因为Tesseract在OCR过程中可能意外地引入了空格。

然后，我们通过将OCR后的`mrzText`显示到终端，然后将最终的`mrz` ROI显示到屏幕上来结束我们的护照OCR实现。你可以在图14.4中看到结果。

**图14.4.** 从我们的图像处理流程中提取的MRZ结果。

#### 14.2.4 文本斑块定位结果

我们现在准备测试我们的文本定位脚本。

打开一个终端并执行以下命令：

```
$ python ocr_passport.py --image passports/passport_01.png
P<GBRJENNINGS<<PAUL<MICHAEL<<<<<<<<<<<<<<<<<<<
0123456784GBR5011025M0810050<<<<<<<<<<<<<<<00
```

图**14.5** *（左）*显示了我们的原始输入图像，而图**14.5** *（右）*显示了通过我们的图像处理流程提取的MRZ。我们的终端输出表明，我们已使用Tesseract正确地OCR了MRZ区域。

**图14.5.** 原始图像和从我们的图像处理流程中提取的MRZ结果。

让我们尝试另一张护照图像，这是一张Type-1护照，有三行MRZ而不是两行：

### 14.3 总结

在本章中，你学习了如何实现一个OCR系统，该系统能够定位、提取并识别护照机读区中的文本。

当你构建自己的OCR应用时，不要盲目地将Tesseract扔进去看效果。相反，应像计算机视觉从业者一样仔细审视问题。

问问自己：

- 我能否使用图像处理来定位图像中的文本，从而减少对Tesseract文本定位的依赖？
- 我能否使用OpenCV函数自动提取这些区域？
- 需要哪些图像处理步骤来检测文本？

本章介绍的图像处理流程是你可以构建的此类文本定位流程的一个*示例*。它*并非*适用于所有情况。然而，计算梯度并使用形态学操作来闭合文本中的间隙，在数量惊人的应用中都能奏效。

在下一章中，你将学习如何*仅*使用OpenCV（即不使用Tesseract）进行OCR。

# 第15章

## 使用模板匹配进行OCR

在上一章中，我们学习了如何使用基本的图像处理技术和OpenCV库来检测和定位图像中的文本。然而，这引出了一个问题：

> “能否使用OpenCV对图像进行OCR，还是我们**必须**在每次想要OCR一段文本时都使用Tesseract？”

**简单的事实是，在某些情况下，Tesseract可能有些大材小用。** 就像我们可以使用OpenCV检测和定位文本一样，在某些情况下，我们也可以使用OpenCV进行OCR——*我们需要知道应用哪些算法以及调用哪些OpenCV函数*。

在本章的剩余部分，你将学习如何*仅*使用OpenCV（即不使用Tesseract）通过一种称为**模板匹配**的计算机视觉技术来OCR文本。该技术可应用于Tesseract可能大材小用的项目中。

### 15.1 本章学习目标

在本章中，你将：

i. 了解OCR-A和OCR-B字体
ii. 构建一个能够OCR信用卡号码的OCR系统
iii. 利用模板匹配来OCR信用卡上的字符

### 15.2 通过模板匹配进行OCR

在本章的第一部分，我们将讨论OCR-A和OCR-B字体，包括这些字体背后的历史、它们存在的原因，以及它们如何使计算机视觉从业者开发OCR应用变得更加容易。

接下来，我们将回顾项目目录结构，然后实现一个使用OpenCV通过模板匹配执行OCR的Python脚本。最后，我们将讨论实验结果来结束本章。

> 注15.1. 本章内容最初出现在我的PyImageSearch教程《使用OpenCV和Python进行信用卡OCR》(http://pyimg.co/hfvvi [42])中。

#### 15.2.1 OCR-A、OCR-B和MICR E-13B字体

**OCR-A**字体（图15.1，*左*）设计于20世纪60年代末，旨在让当时的人类和OCR算法都能轻松识别字符。该字体得到了标准组织的支持，包括美国国家标准协会（ANSI）和国际标准化组织（ISO）。

尽管现代OCR系统不需要像**OCR-A**这样的专用字体，但该字体仍被政府机构和金融公司在身份证件、对账单和信用卡上广泛使用。事实上，有许多专门为OCR设计的新字体，包括**OCR-B**（图15.1，*右*）和**MICR E-13B**（图15.2，*下*）。

虽然你可能不常写纸质支票，但下次你写的时候，你会看到**MICR E-13B**字体用于支票的*底部*，包含你的路由号码和账号（图15.2）。MICR代表磁性墨水字符识别码；它是一种双传感器技术。磁性传感器和视觉传感器（摄像头和扫描仪）通过自动检测这些字符并对其进行OCR来读取你的支票。

**上述每种字体都有一个共同的重要特点——*它们是专门为易于且可靠的OCR而设计的*。** 在本章的剩余部分，我们将使用OCR-A字体（一种常见于借记卡/信用卡正面的字体）创建一个基于模板匹配的OCR系统。

#### 15.2.2 项目结构

现在让我们回顾一下项目目录结构：

```
|-- images
|   |-- credit_card_01.png
|   |-- credit_card_02.png
|   |-- credit_card_03.png
|   |-- credit_card_04.png
|-- ocr_a_reference.png
|-- ocr_template_match.py
```

我们的项目包含四个信用卡样本`images/`、OCR-A参考图像（`ocr_a_reference.png`）以及我们自定义的OpenCV模板匹配Python脚本（`ocr_template_match.py`）。

我们的Python脚本将加载参考图像，提取字符作为模板，然后将模板匹配应用于任何输入的信用卡`images/`。让我们深入实现细节。

#### 15.2.3 使用模板匹配和OpenCV进行信用卡OCR

本节将使用Python和OpenCV实现我们的模板匹配算法，以自动识别信用卡上的数字。

为了实现这个目标，我们需要应用几种图像处理操作，包括阈值处理、计算梯度、形态学操作以及轮廓检测和提取。其中许多技术在第14章中已经使用过，因此请确保在继续之前*先*阅读那一章。

由于将应用许多图像处理操作来检测和提取信用卡号码，我包含了大量输入图像在通过我们的图像处理流程时的截图。这些截图将让你更深入地了解如何将基本图像处理技术链接在一起，形成一个类似于第12章流程的流程。

让我们开始吧——在项目目录中打开`ocr_template_match.py`文件并跟随操作：

```python
# import the necessary packages
from imutils.contours import sort_contours
import numpy as np
import argparse
import imutils
import sys
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input image")
ap.add_argument("-r", "--reference", type=str,
    default="ocr_a_reference.png",
    help="path to reference OCR-A image")
args = vars(ap.parse_args())
```

**第2-7行**处理我们的导入。除了OpenCV和NumPy，我们还需要imutils的`sort_contours`函数。同样，模板匹配内置于OpenCV中，连同我们所有的图像处理流程算法。

我们有两个命令行参数：

- `--image`：要进行OCR的图像路径。
- `--reference`：参考图像的路径——默认是OCR-A字体图像。该图像包含与输入图像相同字体的数字0-9，使我们能够使用参考图像中的数字作为模板。

我们不仅要OCR信用卡号码，还要检测信用卡类型：

```python
# define a dictionary that maps the first digit of a credit card
# number to the credit card type
FIRST_NUMBER = {
    "3": "American Express",
    "4": "Visa",
    "5": "MasterCard",
    "6": "Discover Card"
}
```

信用卡的`FIRST_NUMBER`决定了其类型，如美国运通、VISA、万事达或发现卡。第20-25行的字典用作我们的信用卡类型查找字典。

现在，让我们通过加载参考OCR-A图像来开始我们的图像处理流程：

```python
# load the OCR-A reference image from disk, convert it to grayscale,
# and threshold it, such that the digits appear as white on a black
# background
ref = cv2.imread(args["reference"])
ref = cv2.cvtColor(ref, cv2.COLOR_BGR2GRAY)
ref = cv2.threshold(ref, 10, 255, cv2.THRESH_BINARY_INV)[1]
```

首先，我们加载参考OCR-A图像（第30行），然后将其转换为灰度图（第31行）。接着，我们执行二值反阈值处理（第32行）。现在我们有了`ref`图像（图15.3），可以提取轮廓了：

## 15.2. 通过模板匹配进行OCR文字识别

**图15.3.** OCR-A字体，前景为数字*0–9*。我们将提取每个模板数字，并使用OpenCV通过模板匹配执行信用卡OCR。

```python
# 在OCR-A图像中查找轮廓并按从左到右排序
refCnts = cv2.findContours(ref.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)
refCnts = imutils.grab_contours(refCnts)
refCnts = sort_contours(refCnts, method="left-to-right")[0]

# 初始化一个字典，将数字名称映射到相应的参考ROI
digits = {}

# 遍历OCR-A参考轮廓
for (i, c) in enumerate(refCnts):
    # 计算数字的边界框，提取它，并将其调整为固定大小
    (x, y, w, h) = cv2.boundingRect(c)
    roi = ref[y:y + h, x:x + w]
    roi = cv2.resize(roi, (57, 88))

    # 更新digits字典，将数字名称映射到ROI
    digits[i] = roi
```

在**第35和36行**，我们查找`ref`图像中存在的轮廓。将轮廓从*左到右*排序（[http://pyimg.co/sbm9p](http://pyimg.co/sbm9p) [43]）确保列表索引等于每个数字。我们的`digits`字典（**第42行**）很快将数字映射到其提取的参考ROI。

遍历每个排序后的`refCnts`，我们确定轮廓的边界框并继续提取`roi`（**第45–49行**。将`roi`调整为已知尺寸后，我们将其添加到`digits`字典（**第50–53行**）。我们的尺寸是每个模板*57 x 88*像素。同样，键`i`将是数字*0–9*，值将是模板`roi`本身。

**此时，我们已完成从参考图像中提取数字并将其与相应的数字名称关联。**

我们的下一个目标是在输入`--image`中隔离16位信用卡号码。在启动模板匹配以识别每个数字之前，我们需要找到并隔离这些数字。这些图像处理步骤非常有趣且富有洞察力，特别是如果你以前从未开发过图像处理管道，所以请务必密切关注。

让我们继续加载输入`--image`：

```python
# 加载输入图像，调整其大小，并将其转换为灰度图
image = cv2.imread(args["image"])
image = imutils.resize(image, width=400)
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
cv2.imshow("Gray", gray)

# 初始化一个矩形（宽大于高）以从图像其余部分隔离信用卡号码
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (13, 7))

# 应用顶帽（白帽）形态学运算以在深色背景上找到浅色区域（即信用卡号码）
tophat = cv2.morphologyEx(gray, cv2.MORPH_TOPHAT, kernel)
cv2.imshow("Tophat", tophat)
```

我们的输入`--image`预计是一张信用卡。所有信用卡尺寸相同，但图像分辨率可能不同。第57行将信用卡图像调整为已知宽度，同时保持纵横比，随后第58行将图像转换为灰度图。

使用矩形核（第63行），我们应用顶帽形态学运算以在深色背景上揭示浅色区域（即信用卡号码），如图15.4（底部）所示。

给定我们的`tophat`图像，让我们计算沿*x*方向的梯度：

```python
# 计算blackhat图像的Scharr梯度，并将结果缩放到范围[0, 255]
grad = cv2.Sobel(tophat, ddepth=cv2.CV_32F, dx=1, dy=0, ksize=-1)
grad = np.absolute(grad)
(minVal, maxVal) = (np.min(grad), np.max(grad))
grad = (grad - minVal) / (maxVal - minVal)
grad = (grad * 255).astype("uint8")
cv2.imshow("Gradient", grad)

# 使用矩形核应用闭运算以帮助闭合信用卡数字之间的间隙，然后应用Otsu阈值法对图像进行二值化
grad = cv2.morphologyEx(grad, cv2.MORPH_CLOSE, kernel)
thresh = cv2.threshold(grad, 0, 255,
    cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]
cv2.imshow("Rect Close", thresh)
```

我们隔离数字的下一步是计算`tophat`图像在*x*方向的Scharr梯度，并将结果存储为`grad`（**第72行**）。计算`grad`数组中每个元素的绝对值后，我们应用最小-最大归一化并将值缩放到范围[0–255]（**第73–76行**）。有关我们缩放后的Scharr梯度图像的示例，请参见图**15.5**（*顶部*），您会注意到前景斑块之间存在间隙的证据。

**图15.5.** *顶部：* 已在*x*方向计算Scharr梯度。*底部：* 已应用闭运算和阈值处理。

我们管道中的下一步是闭合间隙。**第82–84行**应用闭运算（使用与**第63行**完全相同的矩形核），然后应用Otsu阈值法（图15.5，*底部*）。现在我们取得了一些进展。大多数信用卡/借记卡有四组数字，构成16位信用卡号码。这些轮廓现在非常明显且相连——让我们利用我们的OpenCV轮廓知识来提取它们：

```python
# 在图像中查找轮廓并按从上到下排序
cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
cnts = sort_contours(cnts, method="top-to-bottom")[0]

# 初始化对应于数字组的轮廓
locs = None
```

在这里，我们查找图像中的所有轮廓，并使用我的imutils排序技术（http://pyimg.co/sbm9p [43]）将它们从*上到下*排序。我们还初始化一个变量`locs`，用于保存信用卡号码组位置的边界框坐标列表。现在让我们来填充`locs`：

```python
# 遍历轮廓
for i in range(0, len(cnts) - 4):
    # 抓取我们正在查看的轮廓子集，并初始化y坐标值的总差异
    subset = cnts[i:i + 4]
    yDiff = 0

    # 遍历轮廓子集
    for j in range(0, len(subset) - 1):
        # 计算每个轮廓的边界框坐标
        (xA, yA, wA, hA) = cv2.boundingRect(subset[j])
        (xB, yB, wB, hB) = cv2.boundingRect(subset[j + 1])

        # 计算边界框y坐标之间的绝对差，并将其添加到y坐标差累加器
        yDiff += np.abs(yA - yB)

    # 如果y坐标之间的差异小于5像素，那么我们知道我们找到了数字组
    if yDiff < 5:
        locs = [cv2.boundingRect(c) for c in subset]
        break

# 如果组位置为None，那么我们无法在信用卡图像中找到数字，因此退出脚本
if locs is None:
    print("[INFO] digit groups could not be found")
    sys.exit(0)
```

在我之前的信用卡OCR博客文章（http://pyimg.co/hfvvi [42]）中，我使用了一种纵横比方法来确定四位数字组的位置。如果您感兴趣，请参考该方法。

但让我们在本书中学习一种不同的方法。这种方法依赖于我们已将轮廓从*上到下*排序在`cnts`列表中的事实。以四个为一组遍历轮廓（**第97行**），我们首先抓取一个轮廓`subset`（一次四个），并初始化*y*坐标值的总差异（**第100和101行**）。

这里`yDiff`的思路是，我们知道我们的四个轮廓将具有几乎相同的*y*坐标，因为它们都位于横跨信用卡的同一水平线上。为了确定当前轮廓`subset`的`yDiff`，我们：

- 遍历轮廓`subset`（**第104行**）
- 计算成对轮廓的边界框（**第106和107行**）
- 计算其各自边界框*y*坐标值之间的绝对差（**第112行**）

现在，如果*y*坐标之间的差异小于5像素，那么轮廓是水平排列的，这意味着我们找到了四位数字组。我们相应地填充`locs`并`break`出轮廓循环（**第116–118行**）。但如果找不到这样的轮廓组，我们退出脚本（**第122–124行**）。

给定我们的数字位置，现在让我们对它们进行排序并开始隔离每个数字：

```python
# 将数字位置从左到右排序，然后初始化已分类数字的列表
locs = sorted(locs, key=lambda x:x[0])
output = []

# 遍历4组，每组4个数字
for (gX, gY, gW, gH) in locs:
    # 初始化组数字列表
    groupOutput = []

    # 从灰度图像中提取4位数字的组ROI，并应用阈值处理以将数字与信用卡背景分割
    group = gray[gY - 5:gY + gH + 5, gX - 5:gX + gW + 5]
    group = cv2.threshold(group, 0, 255,
        cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]

    # 检测组中每个单独数字的轮廓，然后将数字轮廓从左到右排序
    digitCnts = cv2.findContours(group.copy(), cv2.RETR_EXTERNAL,
        cv2.CHAIN_APPROX_SIMPLE)
```

## 15.2. 通过模板匹配进行OCR文本识别

```python
digitCnts = imutils.grab_contours(digitCnts)
digitCnts = sort_contours(digitCnts, method="left-to-right")[0]
```

从这里开始，重要的是要记住 `locs` 是一个包含四个边界框坐标的列表。每个位置包含四个数字（4 x 4 = 16个数字）。我们希望信用卡号码按*从左到右*的顺序排列，因此**第128行**根据x坐标对 `locs` 进行排序。我们在**第129行**初始化 `output` 列表，用于保存每个分类后的数字（使用OpenCV进行模板匹配是我们的分类手段）。

从**第132行**开始，我们遍历四个 `locs` 中的每一个；这是一个相当大的循环，一直延伸到**第181行**，请耐心等待。在循环内部，我们首先：

- 初始化 `groupOutput`，这个值很快将保存通过模板匹配确定的该组四个字符的字符串（**第134行**）
- 使用边界框坐标，通过5像素填充和NumPy切片从 `gray` 图像中提取 `group` ROI（**第139行**）
- 通过Otsu方法进行二值化阈值处理（**第140和141行**）

这三个步骤最终得到一个 `group` ROI，如图15.6所示。给定我们二值化的 `group` ROI，我们继续在其中提取轮廓并按*从左到右*排序（**第145–148行**）。让我们遍历每个单独的数字轮廓并执行模板匹配：

```python
# loop over the digit contours
for c in digitCnts:
    # compute the bounding box of the individual digit, extract
    # the digit, and resize it to have the same fixed size as
    # the reference OCR-A images
    (x, y, w, h) = cv2.boundingRect(c)
    roi = group[y:y + h, x:x + w]
    roi = cv2.resize(roi, (57, 88))

    # initialize a list of template matching scores
    scores = []

    # loop over the reference digit name and digit ROI
    for (digit, digitROI) in digits.items():
        # apply correlation-based template matching, take the
        # score, and update the scores list
        result = cv2.matchTemplate(roi, digitROI, cv2.TM_CCOEFF)
        (_, score, _, _) = cv2.minMaxLoc(result)
        scores.append(score)

    # the classification for the digit ROI will be the reference
    # digit name with the *largest* template matching score
    groupOutput.append(str(np.argmax(scores)))
```

![](img/2eab67832f74a1787680aac4e4425bcf_151_0.png)

**图15.6.** 从输入信用卡中提取单个数字组进行OCR的示例。

遍历我们的 `digitCnts`，我们：

- 计算其边界框并提取数字 `roi`（**第155和156行**）
- 将 `roi` 调整为57 x 88像素（**第157行**）——与我们之前为模板设置的尺寸相同
- 初始化一个列表来保存我们的模板匹配 `scores`（**第160行**）。分数越高，越可能是正确的模板
- 遍历每个 *模板* `digits`，并通过 `cv2.matchTemplate` 应用基于相关性的模板匹配，将每个模板匹配 `score` 添加到 `scores` 列表中（**第163–168行**）。

> **备注 15.2.** *模板匹配通常依赖于一种称为滑动窗口的常见图像处理技术。模板图像 `digitROI` 从左到右、从上到下在图像上滑动，寻找图像的匹配区域；这种循环和像素比较的方法通常计算量很大且耗时。在这种情况下，图像 `roi` 与 `digitROI` 具有相同的尺寸，因此没有滑动。我们首先查找组轮廓，然后查找数字轮廓，接着提取数字ROI的方法，节省了大量时间，否则将是一个极其缓慢的算法，需要将10个 `digitROI` 图像滑动到整个输入图像上。*

给定我们每个数字0-9的 `scores`，然后我们确定*最大的相应数字模板分数*。这个数字被附加到我们的 `groupOutput` 字符串中（**第172行**）。

瞧！我们已经使用模板匹配对一个数字组执行了OCR！让我们显示结果：

```python
# draw the digit classifications around the group
cv2.rectangle(image, (gX - 5, gY - 5), (gX + gW + 5, gY + gH + 5),
    (0, 0, 255), 2)
cv2.putText(image, "".join(groupOutput), (gX, gY - 15),
    cv2.FONT_HERSHEY_SIMPLEX, 0.65, (0, 0, 255), 2)

# update the output digits list
output.extend(groupOutput)

# determine the card type
cardType = FIRST_NUMBER.get(output[0], "Unknown")

# display the output credit card information to the screen
print("Credit Card Type: {}".format(cardType))
print("Credit Card #: {}".format("".join(output)))
cv2.imshow("Image", image)
cv2.waitKey(0)
```

OCR组结果与一个包围框一起绘制（**第175–178行**）。然后我们更新 `output` 数字列表（**第181行**）。信用卡类型根据 `output` 中的第一个数字并使用我们的 `FIRST_NUMBER` 字典查找值来确定（**第184行**）。结果包括：

- 信用卡类型
- 信用卡号码
- 带注释的输出 `image`

... 显示在我们的终端和OpenCV图形用户界面（GUI）窗口中，以结束脚本。

#### 15.2.4 信用卡OCR结果

我们现在准备好使用OpenCV和模板匹配来OCR信用卡了！打开一个终端，导航到此项目的目录，并通过命令行参数更改输入 `--image` 来执行以下命令：

```
$ python ocr_template_match.py --image images/credit_card_01.png
Credit Card Type: Visa
Credit Card #: 4000123456789010

$ python ocr_template_match.py --image images/credit_card_02.png
Credit Card Type: Visa
Credit Card #: 4020340002345678

$ python ocr_template_match.py --image images/credit_card_03.png
Credit Card Type: MasterCard
Credit Card #: 5412751234567890

$ python ocr_template_match.py --image images/credit_card_04.png
Credit Card Type: MasterCard
Credit Card #: 5476767898765432
```

查看我们的结果：

- credit_card_01.png：卡号100%正确，卡类型假设正确，因为未显示标志（图15.7，左上）
- credit_card_02.png：卡号和卡类型100%正确（图15.7，右上）
- credit_card_03.png：卡号和卡类型100%正确（图15.7，左下）
- credit_card_04.png：卡号和卡类型100%正确（图15.7，右下）

![](img/2eab67832f74a1787680aac4e4425bcf_153_0.png)

正如这些结果所示，我们通过模板匹配的信用卡OCR系统运行得相当好！模板匹配是一种简单、有效的方法，可以使用OpenCV的基本计算机视觉/图像处理技术执行OCR。

### 15.3 总结

在本章中，你学习了如何*仅*使用OpenCV（即不使用Tesseract）来OCR文本。我们使用模板匹配完成了这项任务，这是OpenCV库中实现的一个简单而有效的算法。

顾名思义，模板匹配是接受一个输入字符，然后将其与一组参考图像（即模板）进行匹配的过程。如果给定的输入字符与模板充分匹配，我们可以将输入字符标记为模板的相应字符。

也就是说，模板匹配并不完美，可能容易出现错误匹配。模板匹配在以下情况下效果最佳：

i. 你的输入图像是在光线良好的受控环境中捕获的
ii. 这些图像具有足够的对比度，使得前景字符可以轻松地从背景中分割出来
iii. 存在一组参考字符（即模板），以便我们可以轻松地将输入字符与其相应的模板匹配

只要满足所有这些条件，通过模板匹配进行OCR可能是一个可行的选择，让你可以避免使用Tesseract。

在下一章中，我们将学习如何OCR数字传感器仪表（如仪表和恒温器）上常见的7段显示器。准备好了解更多时，请翻页！

# 第16章

## 使用基础图像处理进行字符OCR识别

到目前为止，在本书中，你已经学习了如何使用Tesseract OCR引擎和OpenCV内部实现的图像处理操作来OCR识别字符。

本章关于数字识别的内容，聚焦于你在闹钟、恒温器、数字水表等设备上看到的7段显示器。它解释了如何巧妙地运用图像处理操作，使其性能*超越*Tesseract，并将实现解决方案所需的时间减少*多个*数量级。

Tesseract是一个优秀的开源OCR引擎。任何机器学习或深度学习模型最大的问题在于，*它的表现完全取决于其训练数据的质量*。**对Tesseract（或任何其他OCR引擎）在训练过程中未曾“见过”的文本进行OCR识别，会*显著*降低模型准确泛化到你的文本的概率。**

例如，Tesseract OCR引擎*并未*在7段显示器字体上进行训练。如果我们想将Tesseract用于此应用，我们需要：

- i. 使用Tesseract，但接受将会有许多错误数字分类的事实
- ii. 在一个示例7段显示器数据集上训练和微调Tesseract模型

这两种选择都不理想。在第一种情况下，我们希望OCR系统尽可能准确——仅仅接受会有大量误分类的结果，对于我们这些计算机视觉和OCR从业者来说是难以接受的。

训练和微调Tesseract模型也不是一个好选择——这样做是一个繁琐的过程，包括收集训练数据集、进行标注，然后经历令人沮丧且容易出错的实际训练Tesseract模型的过程。

**幸运的是，有一个解决方案——而且它依赖于基础的图像处理函数。** 在本章的剩余部分，你将学习如何仅使用图像处理技术来OCR识别7段数字显示器。

当你在OCR项目中遇到类似问题时，花点时间考虑一下Tesseract OCR引擎（或任何其他OCR引擎）是否是最佳解决方案。**很可能，一点基础的OpenCV知识就能解决问题，将你需要投入的工作量和精力减少一个数量级甚至更多。**

### 16.1 本章学习目标

在本章中，你将：

- 了解什么是7段数字显示器
- 实现一个Python脚本，用于可视化7段显示器显示的数字0-9
- 学习如何使用OpenCV和基础图像处理程序来识别7段显示器上的每个数字
- 实现Python辅助函数，以方便识别数字
- 将所有部分组合起来，实现一个完整的7段显示器识别流程

### 16.2 使用图像处理OCR识别7段数字显示器

在本章的第一部分，我们将回顾什么是7段显示器。然后，我们将回顾项目的目录结构，注意那些将帮助我们识别7段显示器上数字的Python脚本和工具。

接下来，我们将创建一个Python脚本，用于可视化7段显示器上的数字。这个脚本将为我们实现第二个Python脚本做好准备，后者将实际*识别*这些数字。

最后，我们将把所有部分组合起来，创建完整的7段数字识别流程。

#### 16.2.1 7段显示器

你可能已经熟悉7段显示器，即使你不认识这个特定术语。一个很好的例子是你经典的数字闹钟（图16.1，左）。闹钟上的每个数字都由一个7段组件表示（图16.1，右）。

![](img/2eab67832f74a1787680aac4e4425bcf_158_0.png)

**图16.1。** *左：* 一个经典的数字闹钟，包含四个7段显示器来表示时间。*右：* 一个单独的7段显示器示例。每个段可以被“打开”或“关闭”以表示特定的数字（来源：[Wikipedia [44]](https://en.wikipedia.org/wiki/Seven-segment_display)）。

7段显示器总共可以呈现128种可能的状态，如图16.2所示。我们的目标是编写OpenCV和Python代码来识别图像中这10种数字状态中的每一种。

![](img/2eab67832f74a1787680aac4e4425bcf_158_1.png)

**图16.2。** *左：* 一个7段显示器能够呈现128种可能的状态（来源：[Wikipedia [45]](https://en.wikipedia.org/wiki/Seven-segment_display)）。*右：* 对于数字识别任务，我们只需要识别其中的10种状态。

#### 16.2.2 项目结构

在我们继续深入之前，让我们花点时间回顾一下项目的目录结构：

```
|-- pyimagesearch
|   |-- __init__.py
|   |-- seven_segment
|   |   |-- __init__.py
|   |   |-- recognize.py
|   |   |-- segments.py
|-- alarm_clock.png
|-- ocr_7segment_display.py
|-- visualize_digits.py
```

本章我们将要回顾两个Python脚本：

- i. `visualize_digits.py`：一个可视化脚本，我们将用它来理解7段显示器，包括如何推导出一个用于正确OCR识别显示器的图像处理函数。
- ii. `ocr_7segment_display.py`：运用我们从前一个脚本中学到的知识，然后将其应用于OCR识别7段显示器。

`alarm_clock.png`图像包含一张数字闹钟的照片，正如你可能猜到的，它包含一个带有7段显示器的LCD（液晶显示器）。

#### 16.2.3 实现我们的7段可视化工具

在直接进入7段显示器识别系统之前，我认为退一步，用Python脚本实际*可视化*每个段是很重要的。这样，我们将对当前问题有更深入的理解，并更有能力实现解决方案。

首先打开`pyimagesearch`子模块`seven_segment`中的`segments.py`文件。在`segments.py`中，你将找到以下代码：

```python
# define a dictionary that maps each possible digit to which segments
# are "on"
DIGITS = {
    0: (1, 1, 1, 0, 1, 1, 1),
    1: (0, 0, 1, 0, 0, 1, 0),
    2: (1, 0, 1, 1, 1, 0, 1),
    3: (1, 0, 1, 1, 0, 1, 1),
    4: (0, 1, 1, 1, 0, 1, 0),
    5: (1, 1, 0, 1, 0, 1, 1),
    6: (1, 1, 0, 1, 1, 1, 1),
    7: (1, 0, 1, 0, 0, 1, 0),
    8: (1, 1, 1, 1, 1, 1, 1),
    9: (1, 1, 1, 1, 0, 1, 1),
}

# use the digits dictionary to define an inverse dictionary which maps
# segments that are turned on vs. off to their corresponding digits
DIGITS_INV = {v:k for (k, v) in DIGITS.items()}
```

**第3-14行**定义了一个查找字典，其中：

- i. *键*是实际的数字，*0-9*。
- ii. *值*是一个7元组，其中值为1表示给定的段被**打开**，而值为0表示给定的段被**关闭**。

我们将在本节后面的`visualize_digits.py`脚本中使用`DIGITS`字典，以更好地理解7段显示器以及如何推导出OCR识别它们的函数。

接下来，**第18行**定义了一个*反转*键值关系的字典。在`DIGITS_INV`中，字典的*键*是7段数组。数组中的1表示给定的段是**打开**的，而0表示该段是**关闭**的。`DIGITS_INV`字典的值是实际的数字，*0-9*。

一旦我们识别出闹钟图像中的段，我们就可以将数组传递给`DIGITS_INV`字典以获取数字值。

定义了`DIGITS`和`DIGITS_INV`字典后，让我们继续看`visualize_digits.py`脚本，它将把10个可能的数字中的每一个绘制到我们的屏幕上。

打开`visualize_digits.py`文件并插入以下代码：

```python
# import the necessary packages
from pyimagesearch.seven_segment import DIGITS
import numpy as np
import cv2

# initialize the dimensions of our example image and use those
# dimensions to define the width and height of each of the
# 7 segments we are going to examine
(h, w) = (470, 315)
(dW, dH, dC) = (int(w * 0.25), int(h * 0.15), int(h * 0.075))
```

**第2-4行**导入了我们所需的Python包。注意我们从`pyimagesearch`的`seven_segments`子模块导入了新定义的`DIGITS`字典。我们将使用这个字典在示例图像上绘制每个数字。

接下来，**第9行**定义了我们将用于可视化数字的画布的高度和宽度。然后我们使用这些尺寸来推导每个段的宽度和高度。

处理完这些初始化工作后，我们就可以定义`segments`本身了：

```python
# define the set of 7 segments
segments = [
    ((0, 0), (w, dH)),  # top
    ((0, 0), (dW, h // 2)),  # top-left
    ((w - dW, 0), (w, h // 2)),  # top-right
    ((0, (h // 2) - dC), (w, (h // 2) + dC)),  # center
    ((0, h // 2), (dW, h)),  # bottom-left
    ((w - dW, h // 2), (w, h)),  # bottom-right
    ((0, h - dH), (w, h))  # bottom
]
```

查看这个列表，你可以看到`segments`列表中的七个条目对应于显示屏上的每个段。

现在，让我们使用`segments`来绘制每个单独的0-9数字：

```python
# loop over the digits and associated 7 segment display for that
# particular digit
for (digit, display) in DIGITS.items():
    # allocate memory for the visualization of that digit
    vis = np.zeros((h, w, 3))

    # loop over the segments and whether or not that particular
    # segment is turned on or not
    for (segment, on) in zip(segments, display):
        # verify that the segment is indeed on
        if on:
            # unpack the starting and ending (x, y)-coordinates of
            # the current segment, then draw it on our visualization
            # image
            ((startX, startY), (endX, endY)) = segment
            cv2.rectangle(vis, (startX, startY), (endX, endY),
                (0, 0, 255), -1)

    # show the output visualization for the digit
    print("[INFO] visualization for '{}'".format(digit))
    cv2.imshow("Digit", vis)
    cv2.waitKey(0)
```

**第25行**开始遍历我们的`DIGITS`字典。然后我们分配一个空的RGB图像，以便可视化我们正在绘制的当前`digit`。

我们在**第31行**开始另一个`for`循环，这个循环同时遍历`segments`和当前数字的`display`。

如果当前段是`on`状态，我们就为当前`segment`绘制一个矩形区域，表明它确实是开启的（**第33-39行**）。

#### 16.2.4 在7段数码管上可视化数字

要可视化我们的7段数码管可以渲染的10个数字中的每一个，只需打开终端并执行以下命令：

```
$ python visualize_digits.py
[INFO] visualization for '0'
[INFO] visualization for '1'
[INFO] visualization for '2'
[INFO] visualization for '3'
[INFO] visualization for '4'
[INFO] visualization for '5'
[INFO] visualization for '6'
[INFO] visualization for '7'
[INFO] visualization for '8'
[INFO] visualization for '9'
```

查看图16.3中我们脚本的输出，你会看到背景是*黑色*的。同时，前景数字被绘制为*红色*——现在暂停一下，思考一下你将如何实现一个图像处理管道来识别这些数字中的每一个，而*不*利用任何形式的机器学习或深度学习。

![](img/2eab67832f74a1787680aac4e4425bcf_162_0.png)

你是否感到有点困惑？

解决方案是：

- i. 遍历数字的每个段
- ii. 计算每个段中前景和背景像素的数量
- iii. 如果段中有足够数量的像素是“前景”，则将该段标记为“开启”
- iv. 对所有7个段重复此过程。然后使用`DIGITS_INV`（我们在上一节的`segments.py`中定义）来确定数字是什么

正如我们将在本章其余部分看到的，实现我们的7段数字识别系统将*不需要*任何机器学习/深度学习——我们将能够使用基本的图像处理技术以及OpenCV库来实现所有这些。

#### 16.2.5 创建我们的7段数字识别器

让我们开始实现`recognize_digit`，顾名思义，这是一个辅助函数，用于根据输入的7段数码管ROI识别数字。

`recognize_digit`方法位于`pyimagesearch`的`seven_segment`子模块的`recognize.py`文件中。现在打开`recognize.py`文件并插入以下代码：

```python
# import the necessary packages
from .segments import DIGITS_INV
import cv2

def recognize_digit(roi, minArea=0.4):
    # grab the dimensions of the ROI and use those dimensions to
    # define the width and height of each of the 7 segments we are
    # going to examine
    (h, w) = roi.shape[:2]
    (dW, dH, dC) = (int(w * 0.25), int(h * 0.15), int(h * 0.075))
```

**第2和3行**指的是我们的导入。我们导入`DIGITS_INV`字典（它以7元组段作为输入并输出OCR识别的数字），而不是`DIGITS`字典（它使用数字键和7元组值）。

然后我们开始定义`recognize_digits`函数。这个函数要求我们传入`roi`，即我们从闹钟中提取的当前7段数码管的感兴趣区域。

此外，我们可以传入`minArea`来确定给定段是“开启”还是“关闭”。这里，`minArea = 0.4`，如果给定段中40%或更多的像素是前景，我们将把该段标记为“开启”。

**第9和10行**获取ROI尺寸，然后使用这些尺寸推导出7段数码管上每个组件的宽度和高度（类似于我们在上一节所做的）。

像上一节一样，我们定义包含显示屏上7个段位置的`segments`列表：

## 16.2. 使用图像处理OCR识别7段数码管显示

```python
# define the set of 7 segments
segments = [
    ((0, 0), (w, dH)),  # top
    ((0, 0), (dW, h // 2)),  # top-left
    ((w - dW, 0), (w, h // 2)),  # top-right
    ((0, (h // 2) - dC), (w, (h // 2) + dC)),  # center
    ((0, h // 2), (dW, h)),  # bottom-left
    ((w - dW, h // 2), (w, h)),  # bottom-right
    ((0, h - dH), (w, h))  # bottom
]

# initialize an array to store which of the 7 segments are turned
# on versus not
on = [0] * len(segments)
```

`on`列表指示给定段是“开启”还是“关闭”。该列表用零初始化，每个可能的`segment`对应一个零。

我们下面的`for`循环将更新`on`列表，如果段被认为是“开启”的，则将给定条目设置为`1`：

```python
# loop over the segments
for (i, ((startX, startY), (endX, endY))) in enumerate(segments):
    # extract the segment ROI, count the total number of
    # thresholded pixels in the segment, and then compute
    # the area of the segment
    segROI = roi[startY:endY, startX:endX]
    total = cv2.countNonZero(segROI)
    area = (endX - startX) * (endY - startY)

    # if the total number of non-zero pixels is greater than the
    # minimum percentage of the area, mark the segment as "on"
    if total / float(area) > minArea:
        on[i] = 1

# OCR the digit using our dictionary
digit = DIGITS_INV.get(tuple(on), None)

# return the OCR'd digit
return digit
```

我们在**第28行**开始遍历每个段。使用起始和结束(x, y)坐标，我们提取段ROI（`segROI`），然后计算两个值：

- i. `total`：`segROI`中前景像素（即任何像素值大于零）的总数
- ii. `area`：`segROI`中像素的总数，无论它们是前景还是背景

然后我们计算前景像素总数与面积像素的比率，如果该百分比大于`minArea`，我们认为该段是“开启”的（第38和39行）。

一旦`on`列表被填充，我们就在`DIGITS_INV`字典中查找7段条目。如果当前`on`列表有对应条目，我们就会得到数字——否则，我们会得到一个`None`值，表示该数字无法被OCR识别。

最后，数字被返回给调用函数。

#### 16.2.6 使用图像处理和OpenCV进行数字OCR

实现了我们的`recognize_digit`函数后，我们可以转向7段数码管识别管道的驱动程序`ocr_7segment_display.py`。这个脚本负责：

- i. 从磁盘加载我们的输入图像
- ii. 在输入图像中定位数字
- iii. 提取每个数字并对其进行二值化，使得前景数字在黑色背景上显示为白色
- iv. 将ROI传递给`recognize_digit`工具以识别7段数码管数字

我们已经花了相当多的时间来实现辅助函数和工具，所以我们的`ocr_7segment_display.py`脚本将相当简单。现在让我们开始实现这个脚本：

```python
# import the necessary packages
from pyimagesearch.seven_segment import recognize_digit
import argparse
import imutils
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input 7-segment display image")
args = vars(ap.parse_args())
```

## 16.2. 使用图像处理识别七段数码管显示

第2至5行导入了我们所需的Python包。其中最重要的是`recognize_digit`函数，我们在上一节中已经实现了它——这个方法是我们脚本的核心，负责识别七段数码管中的每一个数字。

然后，我们解析命令行参数。这里只需要一个参数`--image`，即输入图像的路径。

接下来，我们可以加载图像并进行预处理：

```python
# load the input image from disk
image = cv2.imread(args["image"])

# pre-process the image by resizing it, converting it to grayscale,
# blurring it, and thresholding it
image = imutils.resize(image, width=400)
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
blurred = cv2.GaussianBlur(gray, (5, 5), 0)
thresh = cv2.threshold(blurred, 0, 255,
    cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]
```

第14行从磁盘加载输入图像。然后我们通过以下步骤对其进行预处理：

- 转换为灰度图
- 应用5x5核的高斯模糊
- 使用Otsu自动方法进行阈值处理

结果是一幅二值图像，清晰地显示了数字作为*前景*（图16.4）。

![](img/2eab67832f74a1787680aac4e4425bcf_166_0.png)

让我们开始处理`thresh`图像：

```python
# find contours in the edge map, then sort them by their size in
# descending order
cnts = cv2.findContours(thresh.copy(), cv2.RETR_LIST,
    cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
cnts = sorted(cnts, key=cv2.contourArea, reverse=True)

# initialize the list of OCR'd digits
digits = []
```

第26和27行在阈值图像中查找轮廓。然后我们获取并按面积排序，使*最大*的轮廓位于列表的*最前面*。

我们还初始化了一个列表`digits`来存储OCR识别出的数字。

现在我们进入数字识别阶段：

```python
# loop over the contours
for c in cnts:
    # compute the bounding box of the contour, and then determine if
    # the bounding box passes our width and height tests
    (x, y, w, h) = cv2.boundingRect(c)
    passWidth = (w >= 50 and w <= 70)
    passHeight = (h >= 95 and h <= 115)

    # verify that the contour passes both tests
    if passWidth and passHeight:
        # extract the ROI of the digit and then recognize it
        roi = thresh[y:y + h, x:x + w]
        digit = recognize_digit(roi)

        # verify that our digit was OCR'd
        if digit is not None:
            # update our list of digits and draw the digit on the
            # image
            digits.append(digit)
            cv2.rectangle(image, (x, y), (x + w, y + h),
                (0, 255, 0), 2)
            cv2.putText(image, str(digit), (x - 10, y - 10),
                cv2.FONT_HERSHEY_SIMPLEX, 0.65, (0, 255, 0), 2)
```

第35行遍历我们检测到的每个轮廓。对于每个轮廓，我们计算其边界框，然后过滤轮廓，确保它们既不太小也不太大（第38-40行）。

只要当前轮廓通过了宽度和高度测试（第43行），我们就从`thresh`图像中提取数字的感兴趣区域（ROI），然后调用我们的`recognize_digit`函数。

只要`digit`不是`None`（意味着我们能够识别该数字），我们就：

- 用OCR识别出的数字更新我们的`digits`列表
- 在`image`上绘制数字的边界框矩形
- 在`image`上绘制OCR识别出的数字

我们最后的代码块显示OCR识别出的时间以及最终的输出图像。

```python
# display the time to our screen
formattedTime = "{}:{}{}" if len(digits) == 3 else "{}{}:{}{}"
formattedTime = formattedTime.format(*digits)
print("[INFO] OCR'd time: {}".format(formattedTime))

# show the output image
cv2.imshow("Image", image)
cv2.waitKey(0)
```

要查看我们脚本的实际运行效果，让我们进入下一节。

#### 16.2.7 七段数码管OCR结果

准备好看看我们的七段数码管OCR流程是否有效了吗？让我们一探究竟。

打开终端并执行以下命令：

```
$ python ocr_7segment_display.py --image alarm_clock.png
[INFO] OCR'd time: 9:24
```

如图16.5所示，我们已经能够正确检测并OCR识别每个字符。时钟显示9:24，这正是应用我们数字OCR流程得到的精确结果。

![](img/2eab67832f74a1787680aac4e4425bcf_168_0.png)

图16.5。我们使用基本的图像处理技术正确OCR识别了七段数码管显示。

虽然我们在识别闹钟数字的背景下实现了七段数码管识别流程，但同样的流程也可以用于识别其他七段数码管显示，例如数字水流量计、电表等上的显示。

#### 16.2.8 应用建议

如果你需要在OCR项目中实现七段数码管显示识别系统，我建议将项目分为两个阶段：

- **阶段一：** 定位数字本身，提取它们，并进行二值化处理
- **阶段二：** 识别数字

**在这种情况下，识别数字往往是*简单*的部分。** 你可能会花费更多时间编写代码和训练模型来定位数字本身。

在本章中，我们能够处理整个图像并基于轮廓进行过滤。然而，如果你的输入图像更复杂，可以考虑尝试定位显示数字的LCD屏幕。

LCD屏幕：

i. 是矩形的，有四个角
ii. 通常周围有边框/轮廓，为屏幕与容纳电子元件的其他外壳之间提供对比度

作为计算机视觉从业者，矩形物体是我们的朋友——只要显示屏与其余外壳之间有足够的对比度，它们通常很容易通过边缘检测、阈值处理、轮廓处理来检测。

即使在光照条件多变的非理想条件下，简单的HOG + 线性SVM检测器[36]（在PyImageSearch Gurus课程 http://pyimg.co/gurus [19]中介绍）也能轻松检测到屏幕本身。

### 16.3 总结

在本章中，你学习了如何使用OpenCV和基本的图像处理操作来识别七段数码管显示。虽然从技术上讲我们*可以*使用Tesseract来实现这样的解决方案，但由于以下原因，该流程的实现将花费*显著*更多的时间：

i. Tesseract没有在七段数码管字符上进行过训练
ii. Tesseract无法以足够的精度识别每个数字
iii. 为了处理这个事实，我们需要收集一个七段数码管数据集，进行标注，并训练/微调Tesseract来识别这些数字

以上将是一个耗时且繁琐的过程。

相反，我们应用了基本的阈值处理和形态学操作来确定七段数码管中哪些段是“亮”的，哪些是“灭”的。然后，我们在一个Python字典数据结构中查找亮/灭的段，以快速确定实际的数字——*无需机器学习！*

在处理OCR项目时，务必花点时间考虑是否可以通过先应用一些基本的图像处理来简化流程。虽然像Tesseract这样的工具可能让任何问题看起来都像“钉子”，但有些可能是“螺丝”——不要拿起锤子，而是拿起螺丝刀。这将带来更快、更高效的解决方案。

# 第17章

## 使用Tesseract进行文本边界框定位和OCR

在第16章中，你学习了如何使用基本的图像处理和计算机视觉函数（包括边缘检测、阈值处理、轮廓处理等）来检测图像中的文本。这些方法在*控制*光照条件的环境中可以工作得非常好。

但是，在*无法*控制光照的环境中呢？当这种情况发生时，你用于边缘检测或阈值处理的任何硬编码值都可能导致文本在背景中丢失或在前景中被冲淡。简而言之，你精心设计的OCR流程将会失败，而你将束手无策。

许多现实世界的OCR应用要求它们具有鲁棒性，并能在各种情况和场景下工作。**幸运的是，我们可以利用深度学习，只需几行代码就能准确地定位和检测输入图像中的文本！**

本章将探讨如何使用Tesseract OCR引擎来检测*未旋转*的文本边界框。然后，在第18章中，你将学习如何使用OpenCV来生成*旋转*的文本边界框。

这两种文本检测器结合使用，将使你能够在许多现实场景中定位文本，*无需*依赖在光照条件变化时容易失败的硬编码图像处理流程。

### 17.1 本章学习目标

在本章中，你将：

i. 学习如何使用Tesseract和`pytesseract`内部的文本检测函数
ii. 创建一个简单的Python函数来使用Tesseract执行文本检测

### 17.2 使用Tesseract进行文本定位与OCR

在本教程的第一部分，我们将讨论文本检测与定位的概念。

随后，我们将使用Tesseract实现文本定位与检测。我们的Python脚本将能够加载输入图像，检测文本区域，然后对每个区域内的文本进行OCR识别。

最后，我们将回顾我们的工作成果。

#### 17.2.1 什么是文本定位与检测？

**文本检测是定位*图像中文本位置*的过程。** 因此，你可以将文本检测视为**目标检测**的一种专门形式。

在目标检测中，我们的目标是检测并计算图像中所有物体的*边界框*，并确定每个边界框的*类别标签*，类似于图17.1（*左*）。

![](img/2eab67832f74a1787680aac4e4425bcf_173_0.png)

在文本检测中，我们的目标是自动计算图像中每个文本区域的边界框（图17.1，*右*）。一旦我们获得了每个文本区域，就可以对其进行OCR识别。

为了便于自动文本检测，`pytesseract` Python库包含一个名为`image_to_data`的特殊函数。该函数使用底层的Tesseract OCR引擎和一个预训练的基于深度学习的文本检测器来定位输入图像中的文本。使用这个模型，我们将能够轻松地检测输入图像中的文本。

我们将在后面更详细地介绍文本检测和定位的概念，包括相关的一些挑战以及用于文本检测的模型架构。**目前，请理解文本检测是定位输入图像中文本边界框位置的过程。**

#### 17.2.2 项目结构

在我们开始实现使用Tesseract进行文本检测的Python脚本之前，让我们先回顾一下我们的项目目录结构：

```
|-- pyimagesearch
|   |-- __init__.py
|   |-- helpers.py
|-- apple_support.png
|-- localize_text_tesseract.py
```

我们的项目结构以`pyimagesearch`模块的一个新成员开始，即一个名为`helpers.py`的简单文件。该脚本包含一个名为`cleanup_text`的实用工具函数，它将允许我们从字符串中剥离非ASCII字符，以便使用OpenCV的`cv2.putText`函数在图像上绘制字符串（OpenCV的`cv2.putText`函数不支持非ASCII字符）。

然后我们有`localize_text_tesseract.py`文件。该脚本将从磁盘加载`apple_support.png`图像，然后使用Tesseract的基于深度学习的文本检测器来定位输入图像中*文本的位置*。

运行`localize_text_tesseract.py`的结果是一个边界框列表，这些边界框指定了图像中文本区域的(x, y)坐标。

这些生成的边界框将是*未旋转的*，这意味着边界框不会贴合/旋转到文本区域本身。我们将在下一章介绍*旋转*边界框的文本检测。

#### 17.2.3 使用OpenCV绘制OCR识别的文本

到目前为止，在本书中我们只是将OCR识别的文本*打印*到终端。但如果我们想使用OpenCV的`cv2.putText`函数将OCR识别的文本*绘制*在图像上呢——这可能吗？

答案是*肯定的*，但我们需要稍微小心一点。OpenCV只支持基本的ASCII字符。任何Unicode文本，或包含基本ASCII集之外字符的文本，都将显示为问号（即?）。

由于我们不希望输出包含问号，让我们定义一个辅助函数，在将文本绘制到图像上之前，从字符串中剥离非ASCII字符。（别担心，任何包含非ASCII字符的OCR识别文本仍将保存在单独的变量中。）

请打开`pyimagesearch`模块中的`helpers.py`文件，并插入以下代码：

```python
def cleanup_text(text):
    # strip out non-ASCII text so we can draw the text on the image
    # using OpenCV
    return "".join([c if ord(c) < 128 else "" for c in text]).strip()
```

`cleanup_text`函数非常简单。它需要一个参数`text`。然后我们通过计算字符的序数值来剥离任何非ASCII字符，如果该值小于`128`（任何大于或等于`128`的序数值不被视为ASCII集的一部分），则将其移除。

清理后的文本随后返回给调用函数。

#### 17.2.4 使用Tesseract实现文本定位与OCR

我们现在准备使用Tesseract实现文本检测和定位。打开项目目录结构中的`localize_text_tesseract.py`脚本，让我们开始工作。

```python
# import the necessary packages
from pytesseract import Output
from pyimagesearch.helpers import cleanup_text
import pytesseract
import argparse
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input image to be OCR'd")
ap.add_argument("-c", "--min-conf", type=int, default=0,
    help="minimum confidence value to filter weak text detection")
args = vars(ap.parse_args())
```

我们首先导入所需的Python包，即用于Tesseract绑定的`pytesseract`和用于OpenCV绑定的`cv2`。由于我们将在输出图像上绘制OCR识别的文本，我们还需要在上一节中定义的`cleanup_text`辅助工具。

接下来，我们解析命令行参数：

- `--image`：我们将执行OCR的输入图像路径
- `--min-conf`：可以提供一个最小置信度阈值来过滤弱文本检测。默认情况下，我们将阈值设置为0，以便返回所有检测结果

接下来，让我们将输入`--image`通过`pytesseract`处理：

```python
# load the input image, convert it from BGR to RGB channel ordering,
# and use Tesseract to localize each area of text in the input image
image = cv2.imread(args["image"])
rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
results = pytesseract.image_to_data(rgb, output_type=Output.DICT)
```

**第18行和第19行**加载输入`--image`并将颜色通道顺序从BGR（OpenCV的默认值）转换为RGB（与Tesseract和`pytesseract`兼容）。

然后我们使用Tesseract和`image_to_data`函数检测和定位文本（**第20行**）。该函数返回`results`，我们现在将对其进行后处理：

```python
# loop over each of the individual text localizations
for i in range(0, len(results["text"])):
    # extract the bounding box coordinates of the text region from
    # the current result
    x = results["left"][i]
    y = results["top"][i]
    w = results["width"][i]
    h = results["height"][i]

    # extract the OCR text itself along with the confidence of the
    # text localization
    text = results["text"][i]
    conf = int(results["conf"][i])
```

遍历文本定位结果（**第23行**），我们首先提取边界框坐标（**第26-29行**）。

要获取OCR识别的`text`本身，我们使用"text"键和索引从`results`字典中提取信息（**第33行**）。这是识别出的文本字符串。

类似地，**第34行**提取文本定位的置信度（*检测到的*文本的置信度）。

接下来，我们将过滤弱检测结果并标注我们的`image`：

```python
    # filter out weak confidence text localizations
    if conf > args["min_conf"]:
        # display the confidence and text to our terminal
        print("Confidence: {}".format(conf))
        print("Text: {}".format(text))
        print("")

        # strip out non-ASCII text so we can draw the text on the image
        # using OpenCV, then draw a bounding box around the text along
        # with the text itself
        text = cleanup_text(text)
        cv2.rectangle(image, (x, y), (x + w, y + h), (0, 255, 0), 2)
        cv2.putText(image, text, (x, y - 10), cv2.FONT_HERSHEY_SIMPLEX,
            1.2, (0, 0, 255), 3)

# show the output image
cv2.imshow("Image", image)
cv2.waitKey(0)
```

将置信度与我们的`--min-conf`命令行参数进行比较，确保置信度足够高（**第37行**）。

在我们的终端中，我们`print`信息用于调试/信息目的，包括置信度和文本本身（**第39-41行**）。

然后我们调用`cleanup_text`函数从`text`中剥离任何非ASCII字符，以便我们可以在输出`image`上绘制文本。

从`text`中消除了特殊字符后，我们现在将标注输出图像。**第47行**在检测到的文本周围绘制一个边界框，**第48行和第49行**在边界框区域上方绘制`text`本身。

最后，我们将Tesseract文本定位脚本的输出显示在屏幕上。

#### 17.2.5 文本定位与OCR结果

现在，我们已准备好使用Tesseract的预训练模型来检测文本了！打开终端并执行`localize_text_tesseract.py`脚本：

```
$ python localize_text_tesseract.py --image apple_support.png
Confidence: 26
Text: a

Confidence: 96
Text: Apple

Confidence: 96
Text: Support

Confidence: 96
Text: 1-800-275-2273
```

在图17.2中，你可以看到Tesseract已经检测到了所有文本区域并对每个区域进行了OCR。结果看起来不错，但Tesseract为什么将苹果标志中的叶子识别为“a”呢？

![](img/2eab67832f74a1787680aac4e4425bcf_178_0.png)

如果你查看我们的终端输出，会发现该特定文本区域的*置信度较低*。
我们可以通过提供一个`--min-conf`值来简单地改进Tesseract的文本检测结果：

```
$ python localize_text_tesseract.py --image apple_support.png --min-conf 50
Confidence: 96
Text: Apple

Confidence: 96
Text: Support

Confidence: 96
Text: 1-800-275-2273
```

在图17.3中，我们过滤掉了所有置信度≤50的文本检测和OCR结果，正如结果显示的那样，低质量的文本区域已被过滤掉。

![](img/2eab67832f74a1787680aac4e4425bcf_179_0.png)

**图17.3.** 通过设置置信度阈值，我们可以消除误检测，如图17.2所示。

在使用Tesseract开发文本检测和OCR应用程序时，可以考虑使用`image_to_data`函数——它非常易于使用，使文本定位变得轻而易举。

### 17.3 总结

在本章中，你学习了如何使用Tesseract来：

- i. 从磁盘加载输入图像
- ii. *自动*检测和定位文本
- iii. 对检测到的文本区域进行OCR

使用Tesseract执行文本检测和OCR的好处在于，我们只需*一次函数调用*即可完成，使其使用起来极其简单。

话虽如此，Tesseract的文本检测模型只生成*未旋转*的边界框——如果我们想要*旋转*的边界框以适应文本区域呢？别担心，我们将在下一章介绍这个主题。

# 第18章

## 使用OpenCV进行旋转文本边界框定位

在上一章中，我们学习了如何使用Tesseract在不受约束的真实世界图像中定位文本。这种方法非常易于实现，只需*一次函数调用*，然后使用一个基本的`for`循环遍历结果即可。

然而，虽然Tesseract内置的文本检测器易于使用，但它只能生成*未旋转*的文本边界框，这意味着如果输入图像中的文本是倾斜的，Tesseract文本检测器可能无法检测到这种倾斜。

在某些情况下，这种行为是完全可以接受的——但在其他情况下，我们需要更多的灵活性。这就是OpenCV文本检测器的用武之地，它基于EAST架构[46]构建。

使用OpenCV的文本检测器，我们将能够检测输入图像中的*旋转*文本。虽然OpenCV的文本检测器需要一些额外的代码，但代码本身相当基础且易于理解。

本章将全面介绍如何使用OpenCV进行旋转文本边界框定位——让我们开始吧！

### 18.1 本章学习目标

在本章中，你将：

- i. 了解自然场景文本检测为何如此具有挑战性
- ii. 回顾EAST深度学习文本检测器架构
- iii. 创建辅助函数以方便旋转文本检测
- iv. 使用OpenCV实现EAST文本检测器
- v. 查看将EAST文本检测器应用于真实世界图像的结果

### 18.2 使用OpenCV和EAST检测旋转文本

在本章的第一部分，我们将探讨为什么在自然场景图像中检测文本会如此具有挑战性。

接下来，我们将简要回顾EAST文本检测器架构[46]，我们为何使用它，以及该算法的新颖之处。

最后，我们将介绍我的Python和OpenCV文本检测实现，以便你可以开始将文本检测应用于你的项目和应用程序。

#### 18.2.1 为什么自然场景文本检测如此具有挑战性？

在受约束和受控的环境中检测文本通常可以使用基于启发式的方法来完成，例如利用梯度信息或文本通常分组为段落且字符出现在直线上的事实。在图18.1中，我们看到了我们想要OCR的更具挑战性的自然场景。

![](img/2eab67832f74a1787680aac4e4425bcf_183_0.png)

**然而，自然场景文本检测有所不同——*而且更具挑战性。*由于廉价数码相机的普及，更不用说现在几乎每部智能手机都有摄像头，我们需要高度关注图像拍摄的条件——以及我们可以和不可以做出哪些假设。**

我在此包含了Celine Mancas-Thillou和Bernard Gosselin在其2007年的优秀论文《自然场景文本理解》[47]中描述的自然场景文本检测挑战的总结版本：

- **图像/传感器噪声：** 手持相机的传感器噪声通常高于传统扫描仪。此外，廉价相机通常会对原始传感器的像素进行插值以产生真实颜色。
- **视角：** 自然场景文本的视角可能自然地不与文本平行，使得文本更难识别。
- **模糊：** 不受控制的环境往往会导致模糊，特别是如果最终用户使用的智能手机没有某种形式的稳定功能。
- **光照条件：** 我们无法对自然场景图像中的光照条件做出任何假设。可能接近黑暗，相机的闪光灯可能开着，或者阳光可能很强烈，使整个图像饱和。
- **分辨率：** 并非所有相机都是生而平等的——我们可能需要处理分辨率不达标的相机。
- **非纸质物体：** 大多数（但不是所有）纸张不反光（至少在你试图扫描的纸张的上下文中）。自然场景中的文本可能是反光的，包括标志、标牌等。
- **非平面物体：** 考虑一下当你将文本包裹在瓶子上时会发生什么——表面上的文本会变得扭曲和变形。虽然人类可能仍然能够轻松地“检测”和阅读文本，但我们的算法将会很吃力。我们需要能够处理此类用例。
- **未知布局：** 我们无法使用任何*先验*信息来为我们的算法提供文本所在位置的“线索”。

正如我们将了解到的，OpenCV基于EAST的文本检测器实现相当强大，即使文本模糊、反光或部分遮挡，也能进行定位（图18.2）。如果你对自然场景图像中文本检测相关的挑战有进一步兴趣，我建议阅读Mancas-Thillou和Gosselin的工作[47]。

172

第18章. 使用OpenCV进行旋转文本边界框定位

![](img/2eab67832f74a1787680aac4e4425bcf_185_0.png)

**图18.2.** OpenCV的EAST场景文本检测器甚至能在模糊和遮挡的图像中进行检测。

#### 18.2.2 EAST深度学习文本检测器

自OpenCV 3.4.2和OpenCV 4发布以来，我们现在可以使用一种名为EAST的基于深度学习的文本检测器，它基于Zhou等人2017年的论文《EAST：一种高效准确的场景文本检测器》[46]。在图18.3中，我们看到了EAST文本检测全卷积网络的可视化。

我们将该算法称为“EAST”，因为它是：**E**fficient and **A**ccurate **S**cene **T**ext detection pipeline（高效准确的场景文本检测流程）。

根据作者的说法，EAST流程能够在720p图像上检测任意方向的单词和文本行，并且可以以每秒13帧（FPS）的速度运行。

也许最重要的是，由于深度学习模型是端到端的，因此可以绕过其他文本检测器通常应用的计算成本高昂的子算法，包括候选聚合和单词分割。

有关EAST的更多详细信息，包括架构设计和训练方法，请参阅作者的出版物[46]。

#### 18.2.3 项目结构

让我们来查看一下这个项目的目录结构：

```
|-- images
|   |-- car_wash.png
|   |-- sign.jpg
|   |-- store_front.jpg
|-- ../models
|   |-- east
|   |   |-- frozen_east_text_detection.pb
|-- pyimagesearch
|   |-- __init__.py
|   |-- east
|   |   |-- __init__.py
|   |   |-- east.py
|-- localize_text_opencv.py
```

我们的 `images` 目录包含几个示例图像，我们将对它们应用 OpenCV 的 EAST 文本检测器。

`models` 目录包含实际的 EAST 架构定义和模型权重。我们将使用 OpenCV 从磁盘加载这个模型，然后利用它进行文本检测。

`pyimagesearch` 的 `east` 子模块包含 `east.py`。这个文件存储了 `decode_predictions` 辅助函数，该函数接受 EAST 模型的输出，解析它，并返回一个包含输入图像中文本边界框位置以及每个检测相关概率的二元组。

最后，`localize_text_opencv.py` 作为驱动脚本，将所有部分粘合在一起，从而允许我们检测图像中的文本。

#### 18.2.4 创建我们的旋转文本检测器辅助函数

为了便于旋转边界框文本检测，我们首先需要实现几个辅助变量和实用函数，以使处理 EAST 文本检测器的结果更简单、更简洁、更直观。

这些辅助变量和方法将位于 `pyimagesearch` 库的 `east` 子模块中的 `east.py` 文件中。

请打开 `east.py`，让我们开始工作：

```python
# import the necessary packages
import numpy as np

# define the two output layer names for the EAST detector model that
# we are interested -- the first is the output probabilities and the
# second can be used to derive the bounding box coordinates of text
EAST_OUTPUT_LAYERS = [
	"feature_fusion/Conv_7/Sigmoid",
	"feature_fusion/concat_3"]
```

我们这里唯一需要的 Python 导入是 NumPy，我们将用它进行基本的数学运算。

然后是 **第 7-9 行** 的 `EAST_OUTPUT_LAYERS`：

- i. 第一层是我们的 sigmoid 输出激活，它给出一个区域包含文本的概率。
- ii. 第二层是表示图像“几何形状”的输出特征图——我们将能够使用这个几何形状来推导输入图像中文本的边界框坐标。

让我们继续定义 `decode_predictions` 函数：

```python
def decode_predictions(scores, geometry, minConf=0.5):
	# grab the number of rows and columns from the scores volume, then
	# initialize our set of bounding box rectangles and corresponding
	# confidence scores
	(numRows, numCols) = scores.shape[2:4]
	rects = []
	confidences = []
```

此方法接受两个必需参数，后跟一个可选的第三个参数：

- i. scores：包含给定区域包含文本的概率。
- ii. geometry：用于推导输入图像中文本边界框坐标的映射。
- iii. minConf：用于过滤弱文本检测的置信度值。任何对应概率 < minConf 的文本检测都将被过滤掉。

从那里，我们获取 scores 体积的维度（第 15 行），然后初始化两个列表：

- i. rects：存储文本区域的边界框 (x, y) 坐标。
- ii. confidences：存储与 rects 中每个边界框相关的概率。

现在让我们循环遍历 scores 中的行数：

```python
	# loop over the number of rows
	for y in range(0, numRows):
		# extract the scores (probabilities), followed by the
		# geometrical data used to derive potential bounding box
		# coordinates that surround text
		scoresData = scores[0, 0, y]
		xData0 = geometry[0, 0, y]
		xData1 = geometry[0, 1, y]
		xData2 = geometry[0, 2, y]
		xData3 = geometry[0, 3, y]
		anglesData = geometry[0, 4, y]

		# loop over the number of columns
		for x in range(0, numCols):
			# grab the confidence score for the current detection
			score = float(scoresData[x])

			# if our score does not have sufficient probability,
			# ignore it
			if score < minConf:
				continue
```

第 20 行开始一个 for 循环，我们用它来提取当前行 y 的概率分数和几何数据。这些数据将使我们能够推导出图像中文本的（潜在）边界框坐标。

然后我们在第 32 行开始一个内部 for 循环，这次循环遍历 scores 矩阵中的列数。

我们获取当前文本检测的置信度分数（即概率）（第 34 行）。如果分数小于我们的 minConf，我们就丢弃该区域作为弱检测（第 38 和 39 行）。

接下来，我们可以开始计算旋转文本边界框：

```python
			# compute the offset factor as our resulting feature
			# maps will be 4x smaller than the input image
			(offsetX, offsetY) = (x * 4.0, y * 4.0)

			# extract the rotation angle for the prediction and
			# then compute the sin and cosine
			angle = anglesData[x]
			cos = np.cos(angle)
			sin = np.sin(angle)

			# use the geometry volume to derive the width and height
			# of the bounding box
			h = xData0[x] + xData2[x]
			w = xData1[x] + xData3[x]

			# use the offset and angle of rotation information to
			# start the calculation of the rotated bounding box
			offset = ([
				offsetX + (cos * xData1[x]) + (sin * xData2[x]),
				offsetY - (sin * xData1[x]) + (cos * xData2[x])])
```

EAST 文本检测器在图像通过网络时自然会减小体积大小——我们的体积大小比输入图像小 4 倍，所以我们乘以四来缩放图像（第 43 行）。

使用当前行的 anglesData，我们提取旋转角度，然后计算余弦和正弦（第 47-49 行）。

然后我们使用从几何矩阵获得的数据计算边界框的高度和宽度（第 53 和 54 行）。

现在我们有了偏移值和正弦/余弦，我们可以计算边界框的偏移和旋转角度（第 58-60 行）。

快完成了！只需要再处理几个操作：

```python
			# derive the top-right corner and bottom-right corner of
			# the rotated bounding box
			topLeft = ((-sin * h) + offset[0], (-cos * h) + offset[1])
			topRight = ((-cos * w) + offset[0], (sin * w) + offset[1])

			# compute the center (x, y)-coordinates of the rotated
			# bounding box
			cX = 0.5 * (topLeft[0] + topRight[0])
			cY = 0.5 * (topLeft[1] + topRight[1])

			# our rotated bounding box information consists of the
			# center (x, y)-coordinates of the box, the width and
			# height of the box, as well as the rotation angle
			box = ((cX, cY), (w, h), -1 * angle * 180.0 / np.pi)

			# update our detections and confidences lists
			rects.append(box)
			confidences.append(score)

		# return a 2-tuple of the bounding boxes and associated
		# confidences
		return (rects, confidences)
```

**第 64 和 65 行** 计算（旋转）文本边界框的 *右上角* 和 *右下角*。给定 *左上角* 和 *右下角* 坐标，然后我们计算边界框的 *中心* (*x*, *y*) 坐标（**第 69 和 70 行**）。

然后我们构建一个 `box` 元组，它包含三个值：

- i. 边界框的 *中心* (*x*, *y*) 坐标。
- ii. 宽度和高度。
- iii. 文本边界框的旋转角度。

`box` 元组被附加到 `rects` 列表，同时我们将相应的文本检测概率添加到 `confidences` 列表（**第 78 和 79 行**）。

最后，我们向调用函数返回 `rects` 和 `confidences` 的二元组（**第 83 行**）。

#### 18.2.5 使用 OpenCV 实现 EAST 文本检测器

有了我们的辅助变量和函数准备就绪，让我们将用于使用 OpenCV 执行 EAST 文本检测的驱动脚本组合在一起。正如我们将看到的，大部分艰苦的工作是在上一节中定义 `decode_predictions` 函数——我们其余的实现将相对简单。

## 第18章 使用OpenCV进行旋转文本边界框定位

在你的项目目录结构中打开 `localize_text_opencv.py` 文件，并插入以下代码行：

```python
# import the necessary packages
from pyimagesearch.east import EAST_OUTPUT_LAYERS
from pyimagesearch.east import decode_predictions
import numpy as np
import argparse
import time
import cv2
```

**第2-7行** 负责我们所需的Python导入。我们需要 `EAST_OUTPUT_LAYERS` 来获取文本检测深度神经网络的输出，然后使用 `decode_predictions` 来解析网络的输出。如果需要回顾此函数，请参考前面的章节。

接下来，让我们解析命令行参数：

```python
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
    help="path to input image")
ap.add_argument("-e", "--east", required=True,
    help="path to input EAST text detector")
ap.add_argument("-w", "--width", type=int, default=320,
    help="resized image width (should be multiple of 32)")
ap.add_argument("-t", "--height", type=int, default=320,
    help="resized image height (should be multiple of 32)")
ap.add_argument("-c", "--min-conf", type=float, default=0.5,
    help="minimum probability required to inspect a text region")
ap.add_argument("-n", "--nms-thresh", type=float, default=0.4,
    help="non-maximum suppression threshold")
args = vars(ap.parse_args())
```

我们的命令行参数包括：

- `--image`：包含我们想要检测的文本的输入图像路径
- `--east`：EAST场景文本检测器模型文件
- `--width`：调整后的图像宽度（必须是32的倍数）
- `--height`：调整后的图像高度（同样，必须是32的倍数）
- `--min-conf`：用于过滤弱文本检测的概率阈值
- `--nms-thresh`：应用非极大值抑制（http://pyimg.co/fz1ak [48]）以抑制重叠边界框的阈值

### 18.2 使用OpenCV和EAST检测旋转文本

命令行参数处理完毕后，让我们从磁盘加载输入 `--image`：

```python
25  # load the input image and grab the image dimensions
26  image = cv2.imread(args["image"])
27  (origH, origW) = image.shape[:2]
28
29  # set the new width and height and then determine the ratio in change
30  # for both the width and height
31  (newW, newH) = (args["width"], args["height"])
32  rW = origW / float(newW)
33  rH = origH / float(newH)
```

**第26行** 加载我们的图像。然后我们立即获取图像的高度和宽度。

**第31行** 设置图像的*新*宽度和高度，同时记住EAST文本检测器要求输入图像的空间尺寸是32的倍数。

然后我们计算*原始*宽度和高度与*新*宽度和高度之间的比率（**第32和33行**）。当我们需要将预测的边界框坐标缩放回输入图像的空间尺寸范围时，我们将需要这些比率。

现在我们准备加载EAST文本检测器：

```python
35  # load the pre-trained EAST text detector
36  print("[INFO] loading EAST text detector...")
37  net = cv2.dnn.readNet(args["east"])
38
39  # construct a blob from the image and then perform a forward pass of
40  # the model to obtain the two output layer sets
41  blob = cv2.dnn.blobFromImage(image, 1.0, (newW, newH),
42      (123.68, 116.78, 103.94), swapRB=True, crop=False)
43  start = time.time()
44  net.setInput(blob)
45  (scores, geometry) = net.forward(EAST_OUTPUT_LAYERS)
46  end = time.time()
47
48  # show timing information on text prediction
49  print("[INFO] text detection took {:.6f} seconds".format(end - start))
```

**第37行** 使用OpenCV的 `readNet` 函数加载EAST文本检测模型定义和权重。

然后我们通过以下步骤从输入图像准备 `blob`：

i. 将其分别调整为 `newW` 和 `newH`
ii. 将通道顺序从BGR交换为RGB
iii. 执行均值减法

一旦 `blob` 构建完成，我们就可以使用 `net` 进行推理。首先，我们将网络的输入设置为我们的 `blob`。然后我们计时推理所需的时间，从 `EAST_OUTPUT_LAYERS` 获取 `scores` 和 `geometry`。

处理 `scores` 和 `geometry` 由我们方便的 `decode_predictions` 方法（我们在前面章节中定义的）完成：

```python
# decode the predictions form OpenCV's EAST text detector and then
# apply non-maximum suppression (NMS) to the rotated bounding boxes
(rects, confidences) = decode_predictions(scores, geometry,
    minConf=args["min_conf"])
idxs = cv2.dnn.NMSBoxesRotated(rects, confidences,
    args["min_conf"], args["nms_thresh"])
```

解析 `rects` 和 `confidences` 后，我们需要应用非极大值抑制（**第55和56行**），简称NMS。

NMS算法的详细回顾超出了本教程的范围，但目前请理解，目标检测算法（例如，HOG + 线性SVM、Faster R-CNN、YOLO、SSD等）倾向于在对象周围产生*多个*边界框。

这种行为非常正常，因为它指示了图像中特定对象的“热点”。目标检测器的“眼睛”越接近对象，模型就越可能将该区域报告为对象。

为了避免每个文本定位出现多个边界框，我们应用NMS来抑制弱的、重叠的边界框，***从而将多个边界框合并为一个置信的边界框。***

如果你想了解更多关于NMS的信息，请参考PyImageSearch博客上的以下教程：

i. *Python中用于目标检测的非极大值抑制*：http://pyimg.co/fz1ak [48]
ii. *Python中（更快的）非极大值抑制*：http://pyimg.co/gwunq [49]

最后，我们可以完成文本检测模型结果的处理：

```python
# ensure that at least one text bounding box was found
if len(idxs) > 0:
    # loop over the valid bounding box indexes after applying NMS
    for i in idxs.flatten():
        # compute the four corners of the bounding box, scale the
        # coordinates based on the respective ratios, and then
        # convert the box to an integer NumPy array
        box = cv2.boxPoints(rects[i])
        box[:, 0] *= rW
        box[:, 1] *= rH
        box = np.int0(box)

        # draw a rotated bounding box around the text
        cv2.polylines(image, [box], True, (0, 255, 0), 2)

# show the output image
cv2.imshow("Text Detection", image)
cv2.waitKey(0)
```

**第59行** 进行快速检查，以验证是否至少找到了一个文本边界框。如果是，我们遍历应用NMS后所有有效的边界框索引。

我们计算每个边界框的旋转文本区域的四个角点，将坐标缩放回原始输入图像的空间尺寸，然后将边界框转换为NumPy数组。

`cv2.polylines` 函数在图像上绘制旋转的文本边界框。

最后，**第74和75行** 展示了我们辛勤工作的成果。

#### 18.2.6 旋转文本边界框结果

现在我们准备测试我们的OpenCV和EAST文本检测器！打开终端并执行以下命令：

```
$ python localize_text_opencv.py --east ../models/east/frozen_east_text_detection.pb --image images/car_wash.png
[INFO] loading EAST text detector...
[INFO] text detection took 0.145262 seconds
```

如你所见，我们的EAST文本检测器在CPU上运行大约需要0.15秒（在后面的“OCR实践者”套件中，你将学习如何在GPU上运行EAST检测器，并*显著*提高你的FPS吞吐率）。

应用EAST文本检测器的输出可以在图18.4（*左上*）中看到。注意我们如何能够检测到洗车标志上的每一段文本。

![](img/2eab67832f74a1787680aac4e4425bcf_195_0.png)

![](img/2eab67832f74a1787680aac4e4425bcf_195_1.png)

![](img/2eab67832f74a1787680aac4e4425bcf_195_2.png)

图18.4。*左上*：一个洗车店，文本周围有边界框。*右上*：一个停车标志，上面写着“ALTO”，这是西班牙语停车标志上的文字。*底部*：一个房地产经纪公司Saxons的标志，文本周围有边界框。

让我们尝试一张不同的图像，这是一张停车标志：

```
$ python localize_text_opencv.py --east ../models/east/frozen_east_text_detection.pb --image images/sign.jpg
[INFO] loading EAST text detector...
[INFO] text detection took 0.144139 seconds
```

将EAST检测器应用于我们的停车标志图像的输出可以在图18.4（右上）中看到。同样，我们的文本检测模型正确地定位了标志上的文本“ALTO”（意思是“停止”）。

让我们看最后一张图像：

```
$ python localize_text_opencv.py --east ../models/east/frozen_east_text_detection.pb --image images/store_front.jpg
```

请查看图18.4 *（底部）*——EAST文本检测模型能够定位建筑本身上的每一段文字，这再次证明了EAST作为自然场景文本检测器的实用性。

### 18.3 总结

在本章中，你学习了如何使用OpenCV的EAST文本检测器自动检测自然场景图像中的文本。

与Tesseract的文本检测器（上一章已介绍）不同，OpenCV的EAST模型能够检测输入图像中*旋转的*文本，这使得EAST模型更加强大和稳健。

然而，同时使用OpenCV和EAST是有代价的，即*代码复杂性*。使用OpenCV和EAST实现自动文本检测所需的代码量是Tesseract版本的3-4倍。

在实现你的文本检测流程时，我通常建议从Tesseract文本检测器模型开始，*尤其*是如果你的项目中已经在使用Tesseract或`pytesseract`。

在输入图像样本上运行标准的Tesseract文本检测器并验证结果。如果你发现输入图像中有相当一部分包含旋转文本，或者Tesseract的文本定位器未能达到最佳效果，那么可以考虑换用OpenCV的文本检测器。这样，你或许能提高文本检测的准确性。

但同时使用OpenCV和EAST最大的缺点可能是你*只能*获得文本边界框——**EAST并不提供实际的OCR识别文本。**

那么，如何使用OpenCV和EAST获取OCR识别的文本呢？我将在下一章回答这个问题。

# 第19章

## 完整的文本检测与OCR流程

在上一章中，我们学习了如何使用OpenCV的EAST文本检测模型*自动*检测自然场景图像中的文本。该模型使我们能够检测输入图像中*旋转的*文本（不同于Tesseract内置的文本检测器，它只能返回*未旋转的*文本边界框）。

然而，虽然EAST模型可以提供旋转的文本边界框，但同时使用OpenCV和EAST存在几个缺点：

- 需要3-4倍的代码来定位文本
- 只返回边界框位置（即，没有OCR识别的文本本身）
- 如果你需要OCR识别的文本，你需要对每个文本ROI调用Tesseract

此时，你不得不问自己：

> “OpenCV的EAST文本检测器是否比Tesseract库内置的标准文本检测器获得了更高的文本定位精度？”

如果答案是*否*，那么我建议你参考第17章并使用Tesseract文本检测器——它更易于使用，需要更少的代码，不依赖外部文件（即模型权重和架构定义）。此外，你将能够在*同一个*函数调用中执行*文本定位和OCR识别*。

话虽如此，如果你对上述问题的回答是“是”，并且发现OpenCV和EAST获得了更好的文本定位结果，那么你现在需要添加实际的OCR组件。**一旦文本被定位，你就需要应用Tesseract对每个文本ROI进行OCR识别**——这*正是*本章要介绍的内容。

### 19.1 本章学习目标

在本章中，你将：

- i. 学习如何使用OpenCV的EAST文本检测器检测输入图像中的文本
- ii. 从EAST模型中提取检测到的文本ROI
- iii. 预处理文本ROI
- iv. 使用Tesseract OCR引擎对文本ROI进行OCR识别

### 19.2 构建完整的文本检测与OCR流程

在本章的第一部分，你将学习使用OpenCV和EAST结合文本检测和OCR流程所需的步骤。

然后，我们将回顾项目目录结构，并使用Python实现这些步骤中的每一步。

本章最后将回顾我们流程的文本检测和OCR结果。

#### 19.2.1 如何结合OpenCV进行文本检测与OCR

正如我们在第18章所学，EAST文本检测器可用于检测真实世界、自然场景图像中的文本[46]。

EAST检测器返回（旋转的）文本边界框的(x, y)坐标。然而，EAST*并不*实际OCR每个单独ROI中的文本。**要对每个ROI进行OCR识别，我们需要利用Tesseract。**

图19.1展示了我们文本检测与OCR流程的五个步骤：

- **步骤1：** 加载输入图像
- **步骤2：** 应用EAST文本检测器定位输入图像中的文本
- **步骤3：** 遍历每个单独的文本ROI并提取它们
- **步骤4：** 获取文本ROI并将其传递给Tesseract进行OCR识别
- **步骤5：** 显示最终的文本检测和OCR结果

这看起来可能是一个复杂的过程，但实际上，它并不比我们在前面章节中看到的需要多很多额外代码。诀窍在于正确地将所有部分粘合在一起，我将在本章的剩余部分向你展示如何做到这一点。

#### 19.2.2 项目结构

在我们开始实现文本检测与OCR流程之前，让我们先回顾一下项目结构：

```
|-- images
|   |-- car_wash.png
|   |-- sign.jpg
|   |-- store_front.jpg
|-- ../models
|   |-- east
|   |   |-- frozen_east_text_detection.pb
|-- pyimagesearch
|   |-- __init__.py
|   |-- helpers.py
|   |-- east
|   |   |-- __init__.py
|   |   |-- east.py
|-- detect_and_ocr.py
```

与上一章类似，我们有一个`images`目录，包含本项目的示例图像。

然后我们有一个Python脚本`detect_and_ocr.py`，它将负责*同时*检测输入图像中的文本，然后对其进行OCR识别。

正如我们将看到的，由于我们使用了第18章的EAST文本检测器，大部分繁重的工作已经为我们完成了。我们现在要做的就是获取检测到的文本位置，然后将它们传递给Tesseract以获得最终的OCR识别文本。

#### 19.2.3 实现我们的文本检测与OCR流程

准备好使用OpenCV进行文本识别了吗？在你的项目目录结构中打开`detect_and_ocr.py`脚本，让我们开始工作：

```python
# import the necessary packages
from pyimagesearch.east import EAST_OUTPUT_LAYERS
from pyimagesearch.east import decode_predictions
from pyimagesearch.helpers import cleanup_text
import pytesseract
import numpy as np
import argparse
import time
import cv2
```

**第2-9行**处理了我们所需的Python包。由于我们使用的是EAST文本检测器，我们需要导入`EAST_OUTPUT_LAYERS`和`decode_predictions`函数来对EAST模型的结果进行后处理。

`cleanup_text`函数（在第17章中定义）负责解析和清理文本，以便我们可以使用OpenCV的`cv2.putText`函数将其绘制在输出图像上。

最后一个值得注意的导入是`pytesseract`，它将负责对每个文本区域进行OCR识别。

接下来是我们的命令行参数：

```python
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
	help="path to input image")
ap.add_argument("-e", "--east", required=True,
	help="path to input EAST text detector")
ap.add_argument("-w", "--width", type=int, default=320,
	help="resized image width (should be multiple of 32)")
ap.add_argument("-t", "--height", type=int, default=320,
	help="resized image height (should be multiple of 32)")
ap.add_argument("-c", "--min-conf", type=float, default=0.5,
	help="minimum probability required to inspect a text region")
ap.add_argument("-n", "--nms-thresh", type=float, default=0.4,
	help="non-maximum suppression threshold")
ap.add_argument("-p", "--padding", type=float, default=0.0,
	help="amount of padding to add to each border of ROI")
ap.add_argument("-s", "--sort", type=str, default="top-to-bottom",
	help="whether we sort bounding boxes left-to-right or top-to-bottom")
args = vars(ap.parse_args())
```

除了最后两个，所有这些命令行参数都与上一章使用的相同：

## 19.2. 构建完整的文本检测与OCR流程

- `--image`：包含待检测文本的输入图像路径。
- `--east`：EAST场景文本检测器模型文件。
- `--width`：调整后的图像宽度（必须是32的倍数）。
- `--height`：调整后的图像高度（同样，必须是32的倍数）。
- `--min-conf`：用于过滤弱文本检测结果的概率阈值。
- `--nms-thresh`：应用非极大值抑制（http://pyimg.co/fz1ak [48]）以抑制重叠边界框时的阈值。
- `--padding`：在调用Tesseract之前，应用于每段文本的填充量（类似于我们在第14章护照MRZ检测中应用的填充）。
- `--sort`：我们希望将文本边界框从*左到右*还是从*上到下*排序。

处理完命令行参数后，让我们继续准备输入图像以进行推理：

```
31  # load the input image and grab the image dimensions
32  image = cv2.imread(args["image"])
33  (origH, origW) = image.shape[:2]
34  
35  # set the new width and height and then determine the ratio in change
36  # for both the width and height
37  (newW, newH) = (args["width"], args["height"])
38  rW = origW / float(newW)
39  rH = origH / float(newH)
```

**第32行**从磁盘加载我们的输入图像。然后我们获取图像的原始高度和宽度。

由于我们使用的是EAST文本检测器，所有输入到EAST模型的图像宽度和高度必须是32的倍数。**第37行**分别设置`newW`和`newH`，同时计算*原始*宽度和高度与*新*宽度和高度之间的比率。当我们需要将预测的边界框坐标缩放回输入图像的空间维度范围时，我们将需要这些比率。

以下代码块与我们在第18章应用EAST文本检测器时的代码块相同：

```
41  # load the pre-trained EAST text detector
42  print("[INFO] loading EAST text detector...")
43  net = cv2.dnn.readNet(args["east"])
```

## 第19章. 完整的文本检测与OCR流程

```
45  # construct a blob from the image and then perform a forward pass of
46  # the model to obtain the two output layer sets
47  blob = cv2.dnn.blobFromImage(image, 1.0, (newW, newH),
48      (123.68, 116.78, 103.94), swapRB=True, crop=False)
49  start = time.time()
50  net.setInput(blob)
51  (scores, geometry) = net.forward(EAST_OUTPUT_LAYERS)
52  end = time.time()
53
54  # show timing information on text prediction
55  print("[INFO] text detection took {:.6f} seconds".format(end - start))
```

在这个代码块中，我们：

i. 从磁盘加载EAST文本检测器
ii. 通过将输入`image`调整为`newW`和`newH`维度、交换颜色通道顺序并执行均值减法，从输入图像构建一个`blob`
iii. 将`blob`设置为EAST模型的输入
iv. 执行网络的前向传播，获得我们的输出`scores`和`geometry`预测
v. 计时推理所花费的时间

现在我们有了来自EAST文本检测器的`scores`和`geometry`，我们需要对它们进行后处理：

```
57  # decode the predictions form OpenCV's EAST text detector and then
58  # apply non-maximum suppression (NMS) to the rotated bounding boxes
59  (rects, confidences) = decode_predictions(scores, geometry,
60      minConf=args["min_conf"])
61  idxs = cv2.dnn.NMSBoxesRotated(rects, confidences,
62      args["min_conf"], args["nms_thresh"])
63
64  # initialize our list of results
65  results = []
```

**第59和60行**解码来自EAST模型的输出，得到两个列表：

i. `rects`：文本在输入图像中的边界框位置
ii. `confidences`：文本检测的相应概率

然后我们应用非极大值抑制来抑制弱的、重叠的文本边界框。

## 19.2. 构建完整的文本检测与OCR流程

请务必参考前一章的第18.2.4节，了解`decode_predictions`函数的详细演练，以及应用非极大值抑制重要性的概述。

现在让我们遍历每个结果文本边界框：

```
67  # loop over the valid bounding box indexes after applying NMS
68  for i in idxs.flatten():
69      # compute the four corners of the bounding box, scale the
70      # coordinates based on the respective ratios, and then
71      # convert the box to an integer NumPy array
72      box = cv2.boxPoints(rects[i])
73      box[:, 0] *= rW
74      box[:, 1] *= rH
75      box = np.int0(box)
76  
77      # we can only OCR *normal* bounding boxes (i.e., non-rotated
78      # ones), so we must convert the bounding box
79      (x, y, w, h) = cv2.boundingRect(box)
```

**第72–75行**提取*旋转*边界框的坐标。然后我们使用旋转边界框来计算标准的、*未旋转*的边界框（**第79行**）。

我们担心的一个问题是文本可能接触到每个ROI的边界。如果文本*确实*接触到ROI的边界，那么Tesseract可能无法准确地对该区域进行OCR。

为了解决这个问题，我们可以通过一个（可选的）`--padding`百分比量来填充ROI：

```
81  # in order to obtain a better OCR of the text we can potentially
82  # apply a bit of padding surrounding the bounding box -- here we
83  # are computing the deltas in both the x and y directions
84  dX = int(w * args["padding"])
85  dY = int(h * args["padding"])
86  
87  # apply padding to each side of the bounding box
88  startX = max(0, x - dX)
89  startY = max(0, y - dY)
90  endX = min(origW, x + w + (dX * 2))
91  endY = min(origH, y + h + (dY * 2))
92  
93  # extract the padded ROI
94  paddedROI = image[startY:endY, startX:endX]
```

**第84和85行**计算在*x*和*y*方向上的填充量。**第88–91行**将填充应用于坐标，而**第94行**提取填充后的ROI。

现在我们有了`paddedROI`，我们需要做的就是对该区域进行OCR：

## 第19章. 完整的文本检测与OCR流程

```
96  # use Tesseract to OCR the ROI
97  options = "--psm 7"
98  text = pytesseract.image_to_string(paddedROI, config=options)
99
100 # add the rotated bounding box and OCR'd text to our results list
101 results.append((box, text))
```

第97行指示Tesseract我们希望使用`--psm 7`，它将图像视为*单行文本*。这个假设是合理的，因为EAST文本检测器将为输入图像中检测到的每个单词或文本行生成一个边界框。

我们在第11章介绍了PSM模式，因此如果您想了解更多关于为什么`--sm 7`是此处合适选择的信息，请务必参考前面的章节。

第98行对`paddedROI`进行OCR。然后我们构建一个由旋转边界`box`坐标和OCR得到的`text`组成的2元组——然后将此元组添加到`results`列表中。

根据我们的`results`，我们现在可以将边界框位置从*上到下*或从*左到右*排序：

```
103 # check to see if we should sort the bounding boxes (and associated
104 # OCR'd text) from top-to-bottom
105 if args["sort"] == "top-to-bottom":
106     results = sorted(results, key=lambda y: y[0][0][1])
107
108 # otherwise, we'll sort them left-to-right
109 else:
110     results = sorted(results, key=lambda x: x[0][0][0])
```

如果我们按*从上到下*排序，我们根据每个边界框的*左上角y坐标*值进行排序。如果我们想按*从左到右*排序，则根据边界框的*左上角x坐标*值进行排序。

最后一步是显示文本检测和OCR结果：

```
112 # loop over the results
113 for (box, text) in results:
114     # display the text OCR'd by Tesseract
115     print("{}\n".format(text))
116
117     # draw a rotated bounding box around the text
118     output = image.copy()
119     cv2.polylines(output, [box], True, (0, 255, 0), 2)
120
121     # strip out non-ASCII text so we can draw the text on the image
122     # using OpenCV, then draw the text on the output image
123     text = cleanup_text(text)
```

124     (x, y, w, h) = cv2.boundingRect(box)
125     cv2.putText(output, text, (x, y - 20), cv2.FONT_HERSHEY_SIMPLEX,
126         1.2, (0, 0, 255), 3)
127 
128     # 显示输出图像
129     cv2.imshow("Text Detection", output)
130     cv2.waitKey(0)

**第116行**遍历我们排序后的`results`。我们将边界框区域的OCR文本显示在终端中。

接下来，我们克隆原始图像（以便在其上绘制），并在`output`图像上可视化旋转的文本边界框。

然后，我们调用`cleanup_text`函数，从OCR文本中剥离任何非ASCII字符，以便可以使用`cv2.putText`函数。

最后，我们将文本检测和OCR过程的输出显示在屏幕上。

#### 19.2.4 使用OpenCV结果进行文本检测和OCR

既然我们已经实现了OpenCV OCR流程，让我们看看它的实际效果。首先打开终端并执行以下命令：

```
$ python detect_and_ocr.py --east
    ../models/east/frozen_east_text_detection.pb --image
    images/car_wash.png
[INFO] loading EAST text detector...
[INFO] text detection took 0.148255 seconds
ARBOR

CAR

WASH
```

对`car_wash.png`图像应用文本检测和OCR的结果如图19.2所示。请注意，它们不仅能够*检测*图像中的文本，还能对其进行*OCR*！

# 第19章 完整的文本检测和OCR流程

![](img/2eab67832f74a1787680aac4e4425bcf_207_0.png)

让我们检查另一张图片：

```
$ python detect_and_ocr.py --east
../models/east/frozen_east_text_detection.pb --image
images/store_front.jpg
[INFO] loading EAST text detector...
[INFO] text detection took 0.143814 seconds
ESTATE
AGENTS
SAXONS
```

图19.3显示了对我们的店面图像应用文本检测和OCR的输出。在上一章中，我们只能检测图像中的文本——但通过应用Tesseract并使用正确的PSM，我们现在可以对文本进行OCR了！

![](img/2eab67832f74a1787680aac4e4425bcf_208_0.png)

![](img/2eab67832f74a1787680aac4e4425bcf_208_1.png)

![](img/2eab67832f74a1787680aac4e4425bcf_208_2.png)

图19.3。*左上角：* “ESTATE”已被OCR并用绿色框标出。*右上角：* 显示了“AGENTS”的OCR结果。*底部：* 我们看到了“SAXONS”的OCR结果。

### 19.3 总结

在本章中，你学习了如何应用OpenCV的EAST和Tesseract来执行：

- 文本检测
- 文本识别

为了完成这项任务，我们：

- 利用了OpenCV的EAST文本检测器，使我们能够应用深度学习来定位输入图像中的文本区域
- 提取了由EAST模型检测到的每个单独的文本ROI
- 将这些单独的ROI输入Tesseract以获得最终的OCR结果

是否使用这里介绍的文本检测流程或其他文本检测流程取决于你的任务。对于简单、直接的应用，我总是倾向于选择“反脆弱性”——Tesseract简单的文本检测过程是自包含的，不需要其他依赖项，并且使用起来极其简单。

另一方面，OpenCV的EAST文本检测器能够生成旋转的边界框，在某些情况下，其性能可能优于Tesseract文本检测器。当出现这种情况时，你应该考虑使用OpenCV和EAST模型，即使它需要额外的代码和模型文件。

# 第20章

## 结论

恭喜你完成了《使用Tesseract、OpenCV和Python进行OCR》！这是一段相当长的旅程，我感到非常荣幸能陪伴你走过这条漫长而曲折的道路。通过阅读本书，你学到了很多东西，我希望你对自己所学的内容感到满意。让我们花点时间回顾一下你新获得的知识。在本书中，你学习了：

- 什么是光学字符识别
- 可用于光学字符识别（OCR）的工具、库和包
- 如何为OCR配置开发环境
- Tesseract OCR引擎的基础知识
- 如何使用Tesseract检测数字
- 如何使用Tesseract设置字符白名单和黑名单
- 如何使用Tesseract对非英语语言进行OCR
- 如何使用Tesseract的页面分割模式（PSM）来改进OCR结果
- 如何使用OpenCV和基本图像处理来改进OCR结果
- 如何对OCR文本进行拼写检查
- 用于检测和定位图像中文本的基本图像处理算法
- 如何使用模板匹配和图像处理技术执行OCR
- 使用Tesseract进行文本边界框定位
- 使用OpenCV进行旋转文本边界框定位
- 如何使用OpenCV和Tesseract构建完整的文本检测和OCR流程

## 那么，下一步是什么？

至此，你已经具备了足够的知识，可以开始将OCR应用到你的项目中。

我建议你使用本书中的章节及其相关代码，作为你项目的*模板/起点*。

首先在你的图像上运行示例代码并记录结果，同时记住你可能需要调整图像处理函数的参数，尝试不同的Tesseract PSM模式，并使用大量的`cv2.imshow`调用来直观地调试你的OCR流程。

请记住，没有现成的OCR解决方案能够适用于*每一张*输入图像——如果有的话，这本书就没有必要了。你的第一次谷歌搜索就会找到解决方案。

相反，OCR仍然是一个远未解决的问题。然而，正如本书中的示例所示，如果我们花时间学习、尝试不同的解决方案，并保持积极的态度和一点决心，我们*可以*成功地将OCR应用到我们的项目中。

当你不可避免地在OCR项目中遇到准确性问题时，不要感到沮丧。相反，深呼吸，回到本书——这里提供的技巧、诀窍和技术将帮助你完成项目。

**作为下一步，我建议你阅读第二卷，“OCR实践者”合集**——这一卷更深入地探讨了导致OCR达到前所未有准确性的深度学习模型。

## 致谢

再次感谢你允许我向你讲解OCR、Tesseract和OpenCV。如果你对本书有任何问题或反馈，请通过我们的问题跟踪器（在配套网站内）或通过[ask.me@pyimagesearch.com](mailto:ask.me@pyimagesearch.com)给我发邮件。请放心，我或我的团队成员会及时回复你。

另外，请考虑每周加入我，获取新的教程、源代码/预训练模型、Jupyter Notebooks和视频教程，地址是[http://pyimg.co/bookweeklylearning](http://pyimg.co/bookweeklylearning)。

此致，
— *Adrian Rosebrock*，首席PyImageSearcher、开发者和作者
— *Abhishek Thanki*，开发者和质量保证
— *Sayak Paul*，开发者和深度学习研究员
— *Jon Haase*，技术项目经理

## 参考文献

- [1] Adrian Rosebrock. *OpenCV Tutorials, Resources, and Guides*. https://www.pyimagesearch.com/opencv-tutorials-resources-guides/. 2020 (引用页码：2, 13).
- [2] Adrian Rosebrock. *Practical Python and OpenCV + Case Studies, 4th Ed*. PyImageSearch, 2019. URL: https://www.pyimagesearch.com/practical-python-opencv/ (引用页码：2, 13, 75, 76, 105).
- [3] Adrian Rosebrock. *Keras Tutorial: How to get started with Keras, Deep Learning, and Python*. https://www.pyimagesearch.com/2018/09/10/keras-tutorial-how-to-get-started-with-keras-deep-learning-and-python/. 2018 (引用页码：3).
- [4] Adrian Rosebrock. *Deep Learning for Computer Vision with Python, 3rd Ed*. PyImageSearch, 2019. URL: https://www.pyimagesearch.com/deep-learning-computer-vision-python-book/ (引用页码：3, 14).
- [5] Seymour A Papert. “The summer vision project”. In: (1966) (引用页码：5).
- [6] Wikipedia Contributors. *Optical character recognition*. https://en.wikipedia.org/wiki/Optical_character_recognition. 2020 (引用页码：6).
- [7] S.V. Dhavale. *Advanced Image-Based Spam Detection and Filtering Techniques*. Advances in Information Security, Privacy, and Ethics (1948-9730). IGI Global, 2017. ISBN: 9781683180142. URL: https://books.google.co.in/books?id=InFxDgAAQBAJ (引用页码：6).
- [8] Wikipedia Contributors. *Optical character recognition*. https://en.wikipedia.org/wiki/Optical_character_recognition#Blind_and_visually_impaired_users. 2020 (引用页码：7).

## 参考文献

[9] Google 开发者。*Google Vision API*。https://cloud.google.com/vision。2020（引用见第7页）。

[10] Microsoft 开发者。*Microsoft Cognitive Services*。https://azure.microsoft.com/en-us/services/cognitive-services/。2020（引用见第7页）。

[11] Amazon 开发者。*Amazon Rekognition*。https://aws.amazon.com/rekognition/。2020（引用见第7页）。

[12] Herbert F Schantz。“OCR，光学字符识别的历史”。收录于：*Manchester Center, VT: Recognition Technologies Users Association*（1982）（引用见第7页）。

[13] Wikipedia 贡献者。*Tesseract (software)*。https://en.wikipedia.org/wiki/Tesseract_(software)。2020（引用见第12页）。

[14] *Tesseract release notes Oct 29 2018 - V4.0.0*。https://tesseract-ocr.github.io/tessdoc/ReleaseNotes#tesseract-release-notes-oct-29-2018---v400。2018（引用见第12页）。

[15] *Python*。https://www.python.org。2020（引用见第13页）。

[16] Matthias A Lee 等。*Python Tesseract*。https://github.com/madmaze/pytesseract。2020（引用见第13、26、48页）。

[17] *Matthias Lee*。https://matthiaslee.com。2020（引用见第13页）。

[18] G. Bradski。“OpenCV 库”。收录于：*Dr. Dobb's Journal of Software Tools*（2000）（引用见第13页）。

[19] Adrian Rosebrock。*PyImageSearch Gurus*。https://www.pyimagesearch.com/pyimagesearch-gurus/。2020（引用见第14、105、156页）。

[20] *Homebrew*。https://brew.sh。2020（引用见第18页）。

[21] Adrian Rosebrock。*pip install opencv*。https://www.pyimagesearch.com/2018/09/19/pip-install-opencv/。2018（引用见第20页）。

[22] Wikipedia 贡献者。*List of most popular websites*。https://en.wikipedia.org/wiki/List_of_most_popular_websites。2020（引用见第38页）。

[23] Wikipedia 贡献者。*List of writing systems*。https://en.wikipedia.org/wiki/List_of_writing_systems。2020（引用见第47页）。

[24] Adrian Rosebrock。*Rotate images (correctly) with OpenCV and Python*。https://www.pyimagesearch.com/2017/01/02/rotate-images-correctly-with-opencv-and-python/。2017（引用见第49页）。

[25] Adrian Rosebrock。*Autoencoders for Content-based Image Retrieval with Keras and TensorFlow*。https://www.pyimagesearch.com/2020/03/30/autoencoders-for-content-based-image-retrieval-with-keras-and-tensorflow/。2020（引用见第50页）。

[26] *TextBlob: Simplified Text Processing*。https://textblob.readthedocs.io/en/dev/。2020（引用见第55、56页）。

[27] *Cyanide and Happiness* (Explosm.net)。http://explosm.net/。2020（引用见第57、59、110页）。

[28] Google 开发者。*Google Translate*。https://translate.google.com。2020（引用见第58页）。

[29] Wikipedia 贡献者。*Wikipedia: Google Translate*。https://en.wikipedia.org/wiki/Google_Translate。2020（引用见第58页）。

[30] *Tesseract Support for Different Languages*。https://github.com/tesseract-ocr/tesseract/blob/master/doc/tesseract.1.asc。2020（引用见第64页）。

[31] *List of Country Codes*。https://www.iban.com/country-codes。2020（引用见第64页）。

[32] *Improving the quality of the output*。https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html。2020（引用见第73页）。

[33] Wikipedia 贡献者。*Writing system*。https://en.wikipedia.org/wiki/Writing_system#General_properties。2020（引用见第75页）。

[34] Arthur Conan Doyle。*The Hound of the Baskervilles & the Valley of Fear*。Pan Macmillan, 2016（引用见第86页）。

[35] Adrian Rosebrock。*Start Here with Computer Vision, Deep Learning, and OpenCV*。https://www.pyimagesearch.com/start-here/。2020（引用见第91页）。

[36] Navneet Dalal 和 Bill Triggs。“用于人体检测的方向梯度直方图”。收录于：*Proceedings of the 2005 IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR'05) - Volume 1 - Volume 01*。CVPR '05。Washington, DC, USA: IEEE Computer Society, 2005, pages 886–893。ISBN: 0-7695-2372-2。DOI: 10.1109/CVPR.2005.177。URL: http://dx.doi.org/10.1109/CVPR.2005.177（引用见第96、156页）。

[37] Shaoqing Ren 等。“Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks”。收录于：*CoRR* abs/1506.01497 (2015)。arXiv: 1506.01497。URL: http://arxiv.org/abs/1506.01497（引用见第96页）。

[38] Wei Liu 等。“SSD: Single Shot MultiBox Detector”。收录于：*CoRR* abs/1512.02325 (2015)。arXiv: 1512.02325。URL: http://arxiv.org/abs/1512.02325（引用见第96页）。

[39] Joseph Redmon 等。“You Only Look Once: Unified, Real-Time Object Detection”。收录于：*CoRR* abs/1506.02640 (2015)。arXiv: 1506.02640。URL: http://arxiv.org/abs/1506.02640（引用见第96页）。

[40] *Remove background noise from image to make text more clear for OCR*。https://stackoverflow.com/questions/33881175/remove-background-noise-from-image-to-make-text-more-clear-for-ocr。2020（引用见第98、101页）。

[41] OpenCV。*Miscellaneous Image Transformations*。https://docs.opencv.org/4.4.0/d7/d1b/group__imgproc__misc.html#ga8a0b7fdfcb7a13dde018988ba3a43042。2020（引用见第101页）。

[42] Adrian Rosebrock。*Credit card OCR with OpenCV and Python*。https://www.pyimagesearch.com/2017/07/17/credit-card-ocr-with-opencv-and-python/。2017（引用见第128、136页）。

[43] Adrian Rosebrock。*Sorting Contours using Python and OpenCV*。https://www.pyimagesearch.com/2015/04/20/sorting-contours-using-python-and-opencv/。2015（引用见第132、135页）。

[44] user:h2g2bob。*A 7 segment display with labels*。https://en.wikipedia.org/wiki/File:7_segment_display_labeled.svg。2006（引用见第145页）。

[45] Wikipedia 贡献者。*All 128 possible states of a Seven-segment display*。https://en.wikipedia.org/wiki/File:7-segment.svg。2010（引用见第145页）。

[46] Xinyu Zhou 等。“EAST: An Efficient and Accurate Scene Text Detector”。收录于：*CoRR* abs/1704.03155 (2017)。arXiv: 1704.03155。URL: http://arxiv.org/abs/1704.03155（引用见第169、170、172、173、186页）。

[47] Celine Mancas Thillou 和 Bernard Gosselin。“自然场景文本理解”。收录于：*Vision Systems*。由 Goro Obinata 和 Ashish Dutta 编辑。Rijeka: IntechOpen, 2007。第16章。DOI: 10.5772/4966。URL: https://doi.org/10.5772/4966（引用见第170、171页）。

[48] Adrian Rosebrock。*Non-Maximum Suppression for Object Detection in Python*。https://www.pyimagesearch.com/2014/11/17/non-maximum-suppression-object-detection-python/。2014（引用见第178、180、189页）。

[49] Adrian Rosebrock。*(Faster) Non-Maximum Suppression in Python*。https://www.pyimagesearch.com/2015/02/16/faster-non-maximum-suppression-python/。2015（引用见第180页）。