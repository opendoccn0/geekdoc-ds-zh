

# 用于数据分析和可视化的核心Python库

利用 Pandas、NumPy、Matplotlib、Seaborn、Julius AI 和无代码工具进行数据获取、可视化与统计分析

Abhinaba Banerjee

[www.orangeava.com](http://www.orangeava.com)

[OceanofPDF.com](http://OceanofPDF.com)

版权所有 © 2024 Orange Education Pvt Ltd, AVA™

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或综述中嵌入简短引文。

在本书的编写过程中，我们已尽一切努力确保所呈现信息的准确性。然而，本书所含信息按“原样”出售，不附带任何明示或暗示的保证。无论是作者，还是 Orange Education Pvt Ltd 及其经销商和分销商，均不对因本书直接或间接造成的任何损害或声称造成的损害承担责任。

Orange Education Pvt Ltd 已尽力通过适当使用大写字母来提供本书中提及的所有公司和产品的商标信息。然而，Orange Education Pvt Ltd 无法保证此信息的准确性。在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

首次出版：2024年4月

出版方：Orange Education Pvt Ltd, AVA™

地址：9, Daryaganj, Delhi, 110002, India

275 New North Road Islington Suite 1314 London, N1 7AA, United Kingdom

ISBN: 978-81-97081-91-0

[www.orangeava.com](http://www.orangeava.com)

[OceanofPDF.com](http://OceanofPDF.com)

## 献词

献给我挚爱的父母：

Dipti Banerjee 和 Ajoy Kumar Banerjee

我的力量与支持系统

[OceanofPDF.com](http://OceanofPDF.com)

## 关于作者

Abhinaba Banerjee 拥有法国里尔 IESEG 管理学院商业大数据分析理学硕士学位，以及印度加尔各答 MAKAUT（前西孟加拉理工大学）电子与通信工程学士和硕士学位。他曾在法国的金融科技和社交媒体初创公司工作，目前在安得拉邦政府担任数据分析师。他还在通信工程和信号处理领域发表过一些研究论文。

他经常在 Medium 上分享博客，创建项目，并在 Twitter 等社交媒体平台上发布内容。你可以在 Twitter/X 上通过 @abhi2652254 找到他。

在空闲时间，他喜欢听关于历史、科技和恐怖故事的播客。

[OceanofPDF.com](http://OceanofPDF.com)

## 关于技术审校者

Sarika 是一位多才多艺的数据科学家，拥有超过11年的跨领域经验。她拥有印度班加罗尔 IIIT 的机器学习与人工智能研究生文凭，以及利物浦大学的机器学习与人工智能硕士学位，在统计分析、机器学习和数据可视化方面拥有坚实的基础。目前在一家领先的科技公司工作，Sarika 凭借其出色的分析能力和对细节的关注而迅速晋升。她的职业生涯致力于确保数据驱动解决方案的准确性、可靠性和效率，从开发预测模型到优化决策流程。除了技术技能，Sarika 还是一位有效的沟通者和协作者，能够弥合技术与非技术利益相关者之间的鸿沟。

工作之外，Sarika 热衷于紧跟数据科学和技术的最新发展。她通过博客分享自己的专业知识，涵盖机器学习算法和数据可视化等多个主题。Sarika 参加过多次黑客马拉松，利用她在数据科学、机器学习和人工智能方面的专业知识来开发创造性的解决方案和原型。

在空闲时间，Sarika 喜欢探索户外、在健身房锻炼以及与家人和朋友共度美好时光。她对平衡生活方式的承诺反映了她自律、坚韧和全面发展的价值观。

LinkedIn 个人资料：[https://www.linkedin.com/in/sarika-srivastava-3553708a](https://www.linkedin.com/in/sarika-srivastava-3553708a)

Medium：[https://sarika-srivastava.medium.com/](https://sarika-srivastava.medium.com/)

GitHub：[https://github.com/sarika1101/](https://github.com/sarika1101/)

[OceanofPDF.com](http://OceanofPDF.com)

## 致谢

开启撰写《用于数据分析和可视化的核心Python库》的旅程，是我专业写作生涯迄今为止最棒的任务，我必须说，我非常享受其中。我非常感谢社区、工具创建者以及其他作家，没有他们，我无法按照自己的意愿完成这本书。

首先，非常感谢数据社区和那些为我的知识做出重大贡献并为撰写本书奠定必要基础的优秀专业人士。特别感谢相关的数据分析 GitHub 仓库、Python 文档以及一些帮助我理解本书内容细节的真实项目。此外，技术审校者对技术细节和理论解释的细致关注是宝贵的输入。他们的奉献和专业知识是改进章节内容和保持质量的宝贵财富。

感谢我的家人，谢谢你们持续的支持。特别要表达对我母亲 Dipti Banerjee 的深深感激，她的不断鼓励在整个写作过程中真是救星。我还要感谢我的父亲 Ajoy Kumar Banerjee，在整个过程中他提供了坚定的支持。

感谢出版公司所有以各种方式做出贡献的人，你们的共同努力帮助事情一天天变得完美。我感谢为创作《用于数据分析和可视化的核心Python库》所贡献的协作精神。

最后，感谢读者，感谢你们选择本书作为学习的首选资源。愿它成为你掌握使用 Python 进行数据准备和分析之旅的宝贵伴侣。

[OceanofPDF.com](http://OceanofPDF.com)

## 前言

在使用各种编码和无编码工具进行数据分析的世界里，事物的发展速度前所未有。因此，跟上最新的工具、技术和工具对于构建和贡献优秀项目至关重要。那么，让我们开始探索《用于数据分析和可视化的核心Python库》——在这里，你们，读者们，将通过各种真实项目深入学习数据分析，并将其应用到工作场所，构建个人项目，并使用各种代码、低代码和无代码工具改善日常生活。

本书包含九章，将帮助你全面了解数据准备、数据预处理、数据分析和数据可视化的细节。它涵盖了广泛的主题，逐步呈现各种内容。无论你是希望通过构建项目来扩展技能的专业开发者，还是愿意学习并应用数据分析知识的新手，本书都有适合每个人的内容。

### 第1章. 使用Python进行数据分析和数据可视化简介

本章首先介绍数据分析和可视化的主题、数据分析的重要性以及数据分析在决策中的作用。它涵盖了数据分析过程的主要步骤、数据可视化的细节、相关工具和

## 第2章 数据
本章深入探讨数据质量的重要性，讨论获取数据的各种方式，解释并演示如何使用不同的Python库和工具进行网络爬取，最后说明如何确保数据质量。

## 第3章 数据清洗与准备
本章详细解释数据清洗与准备的过程，阐述其重要性，识别并修正数据中的错误（如处理缺失值、不一致性和异常值），以及数据转换、数据集成和一些专门用于数据清洗的库。

## 第4章 探索性数据分析
本章讨论探索性数据分析，强调其重要性及涉及的步骤。内容涵盖各种探索方法，包括描述性统计、相关性分析和降维。此外，还探讨了各种可视化方法、聚类分析以及一些自动化探索性数据分析的低代码库，并通过实际案例解释帮助读者理解如何处理问题并尝试解决。

## 第5章 统计分析
本章帮助你理解统计分析、其重要性及涉及的步骤。通过真实数据演示各种统计方法和技术，如描述性统计、概率分布和统计检验。此外，还涵盖各种用于统计分析的库，并帮助理解变量间关系的确定。

## 第6章 时间序列分析与预测
本章为你提供时间序列分析与预测的知识及其重要性。讨论了季节性、趋势、噪声、自相关、偏自相关、白噪声和可视化等主题。本章使用真实数据集演示了不同的时间序列算法，如简单移动平均、指数平滑、自回归和ARIMA。还探讨了如何确定所创建模型的参数和性能指标，最后讨论了一些自动化时间序列库。

## 第7章 信号处理
本章演示信号处理和理解音频数据的重要性，包括采样率、振幅、位深度、波形和频谱图。涵盖各种音频信号处理技术，并演示如何使用Python库执行这些技术，以及进行语音识别和转录。

## 第8章 使用Python分析真实世界数据集
本章指导你理解真实世界数据集、其特征、处理数据集的技术、深入的数据分析以及使用Python对真实世界数据集进行统计分析。还讨论了其他低代码和无代码工具，如Julius、Gigasheet、Mito、PivotTableJs、Drawdata、PyGWalker等。

## 附录A Python速查表
本章以速查表的形式介绍Python编程语言，这将在你尝试解决数据分析、数据清洗和数据可视化问题时提供优势。涵盖各种Python基础知识，如数据类型、注释技术、语法和关键字、各种运算符、控制结构（如循环和条件语句）、数据结构（如列表、集合、字典和元组）、构建函数、匿名lambda函数、面向对象编程系统（OOPS）和异常。

本书是一本实践指南，充满了实际示例、真实场景以及各种无代码和低代码工具，这些工具将在构建项目时提高效率并减少工作时间。我希望这段通过Python和其他工具进行数据分析和清洗的旅程，能帮助你构建最佳的数据分析应用程序，同时提升你的编程技能。编码愉快！

## 下载代码包和彩色图片
请按照以下链接或扫描二维码下载本书的代码包和图片：

https://github.com/OrangeAVA/Ultimate-Python-Libraries-for-Data-Analysis-and-Visualization

本书的代码包和图片也托管在 https://rebrand.ly/gqfkrhd

如果代码有任何更新，将在现有的GitHub仓库中进行更新。

## 勘误
我们在Orange Education Pvt Ltd为自己的工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进在出版过程中可能出现的任何人为错误。为了让我们保持质量并帮助我们联系到可能因任何不可预见的错误而遇到困难的读者，请写信给我们：

[errata@orangeava.com](mailto:errata@orangeava.com)

非常感谢您的支持、建议和反馈。

## 你知道吗
你知道Orange Education Pvt Ltd提供每本出版书籍的电子书版本，有PDF和ePub文件可供选择吗？你可以在[www.orangeava.com](http://www.orangeava.com)升级到电子书版本，作为印刷书的客户，你有权享受电子书副本的折扣。请通过以下方式联系我们：[info@orangeava.com](mailto:info@orangeava.com)了解详情。

你还可以阅读一系列免费技术文章，注册各种免费通讯，并获得AVA™书籍和电子书的独家折扣和优惠。

## 盗版
如果你在互联网上以任何形式发现我们作品的任何非法副本，如果你能提供位置地址或网站名称，我们将不胜感激。请通过[info@orangeava.com](mailto:info@orangeava.com)联系我们，并附上相关材料的链接。

## 你有兴趣与我们合作著书吗？
如果你在某个主题上有专业知识，并且有兴趣撰写或参与一本书的写作，请写信给我们。我们正在努力帮助开发者和技术专业人士了解全球正在发生的技术进步和创新，并建立一个相信知识通过与他人分享和学习而获得的最佳的社区。请联系我们，了解我们的受众需求以及你如何能参与这场教育改革。我们也欢迎技术专家的想法，并帮助他们为其领域构建学习和发展内容。

## 评论
请留下评论。一旦你阅读并使用了这本书，为什么不留下评论呢？潜在的读者可以看到并利用你公正的意见来做出购买决定。Orange Education希望了解你对我们产品的看法，我们的作者也可以从你的反馈中学习。谢谢！

有关Orange Education的更多信息，请访问[OceanofPDF.com](http://OceanofPDF.com)

## 目录
1. 使用Python进行数据分析和数据可视化简介
   - 简介
   - 结构
   - 定义数据分析
   - 数据分析的重要性
   - 数据分析在决策中的作用
   - 数据分析的类型及其在决策中的应用
   - 数据分析过程的关键步骤
   - 数据分析中使用的工具和技术
   - 理解数据可视化
   - 数据可视化的重要性
   - 有效数据可视化的原则
   - 数据可视化基础
   - 选择正确的可视化
   - Python和Anaconda安装
   - Anaconda安装
   - 数据探索与分析
   - 结论
   - 关键词
2. 数据获取
   - 简介
   - 结构

## 3. 数据清洗与准备

## 引言

## 结构

## 数据清洗与准备简介

## 数据清洗与准备的重要性

### 识别与修复数据中的错误

## 数据验证

## 处理缺失值

## 处理不一致性和异常值

## 数据转换

## 创建新变量

## 标准化

## 归一化

## 标准化与归一化

## 特征工程技术

- 对数变换
- 平方根变换

## 数据集成

- 拼接
- 合并
- 连接

### 数据清洗的实用工具库

- Pyjanitor
- Ftfy
- Polars

### 确保数据的一致性和可比性

- 数据一致性
- 数据可比性

## 结论

## 4. 探索性数据分析

## 引言

## 结构

### 探索性数据分析简介

### 探索性数据分析的重要性

### 完整的探索性数据分析流程

## 用于探索的数据分析方法

- 描述性统计
- 数据分布分析
  - 直方图
  - 核密度估计图
  - 经验累积分布函数图
  - QQ图
- 相关性分析
  - 斯皮尔曼相关系数
- 降维

### 数据探索的可视化

- 单变量分析
- 双变量分析
- 多变量分析

### 识别模式与趋势

- 聚类分析

### 自动化探索性数据分析工具（pandas profiling 和 D-tale）

- D-tale
- Pandas-profiling

## 案例研究

- 零售销售数据集的探索性数据分析
- 医疗保健数据集的探索性数据分析
- 金融数据集的探索性数据分析
- 制造业数据集的探索性数据分析

## 结论

## 探索性数据分析的未来方向

## 关键词

## 5. 统计分析

## 引言

## 结构

## 统计分析简介

## 统计分析的重要性

## 统计分析工作流程

- 数据探索
- 变量选择
- 统计检验
- 结果解释
- 报告与可视化

## 统计方法与技术

- 描述性统计
- 概率分布
- 统计检验
- 假设检验

## 统计分析库

### 确定变量之间的关系

## 对未来事件进行预测

## 结论

## 参考文献

## 关键词

## 6. 时间序列分析与预测

## 引言

## 结构

## 理解时间序列分析与预测

## 时间序列分析与预测的重要性

## 时间序列分析

- 时间序列数据的类型
- 平稳性与非平稳性
- 趋势、季节性和噪声
- 自相关与偏自相关
  - 自相关
  - 偏自相关
- 白噪声

### 时间序列数据可视化

## 时间序列预测

- 简单移动平均
- 指数平滑
- 自回归
- ARIMA
- FbProphet
- 用于时间序列预测的深度学习

## 时间序列预测模型的评估

- 探索时间序列模型中的参数
- 衡量模型准确性的性能指标

### 自动化时间序列库

## 结论

## 参考文献

## 关键词

## 7. 信号处理

## 引言

## 结构

## 信号处理简介

### 信号处理及其在数据分析中的重要性概述

### 音频信号处理简介及其应用

- 理解音频数据
  - 音频数据
- 音频数据处理的Python库简介
- 音频信号处理技术
  - 各种音频信号处理技术简介
  - 使用Python实现这些技术
- 语音识别与转录
  - 语音识别与转录中使用的技术
  - 语音识别与转录的Python代码示例演练

## 结论

## 8. 使用Python分析真实世界数据集

## 引言

## 结构

## 概述：使用Python分析真实世界项目

## 理解真实世界数据集

- 真实世界数据集的特征
- 处理真实世界数据集的复杂性

### 使用Python进行探索性数据分析和可视化

- Julius简介
  - Julius作为AI工具的概述
  - 使用Julius进行探索性数据分析和可视化
- 使用无代码或低代码工具进行数据分析
  - Gigasheet
  - Mito
  - PivotTableJS
  - Drawdata
  - PyGWalker
  - Visual Python

## 结论

## 附录A Python速查表

## 引言

## 结构

### Python基础

- 控制结构
  - While循环
  - For循环
  - 控制语句
- 数据结构
  - 列表
  - 元组
  - 字典
  - 集合
- 函数
  - 定义函数
  - Lambda匿名函数
  - 内置函数
- 面向对象编程系统
  - 定义类、创建对象、实例变量和方法
- 异常
  - 定义异常、使用try、except和finally处理异常

## 结论

## 参考文献

## 索引

# 第1章

# 使用Python进行数据分析和数据可视化简介

## 引言

数据分析和可视化是人工智能时代最核心的技能，个人和组织都在利用它们来提升盈利能力。随着Python、R等开源编程语言以及Pandas、NumPy、Matplotlib、Seaborn等众多库的出现，数据分析和可视化操作已普及至大众。如今，任何人都可以学习使用Python编程，并在职业生涯中脱颖而出。本章《使用Python进行数据分析和数据可视化》将阐述数据分析的概念、其重要性、在决策中的作用、涉及的各种工具和技术、数据可视化的重要性、数据可视化的最佳实践、Python和Anaconda的安装，以及一个解决现实数据分析问题的用例。

## 结构

本章我们将讨论以下主题：

- 数据分析的定义
- 数据分析的重要性
- 数据分析在决策中的作用
- 数据分析过程的关键步骤
- 理解数据可视化
- 数据可视化的重要性
- 有效数据可视化的原则
- Python 和 Anaconda 安装
- 数据探索与分析

## 数据分析的定义

探索、处理和建模数据是获取相关信息并辅助决策的过程。信息从数据中通过统计方法和其他分析方法提取。数据分析通过检查数据来发现模式、趋势和洞见，以做出更智能、更明智的决策。理解并利用业务的“什么、哪里、何时以及如何”，能让企业运营得更好。利益相关者将能够做出数据驱动的决策，以最大化收入并在市场中竞争。数据分析的利益相关者来自广泛的行业，包括科技、医疗保健、体育、金融、营销、销售、人力资源和国防等，仅举几例。

## 数据分析的重要性

数据分析是做出明智决策最重要的技术，无论是对个人利益相关者、跨国公司、学生、研究人员，还是任何每天处理数据的人。它有助于从复杂、庞大、静态或动态的数据中获取有价值的洞见和模式。高质量的数据分析操作有助于揭示数据中隐藏的趋势和模式，理解机遇，并降低风险，以确保业务顺利运行。与几十年前常见的直觉方法相比，它更多是一种数据驱动、客观和基于证据的方法。如今，许多公司正转向数据分析，因为他们已经坐拥太字节或拍字节的数据却未能加以利用。他们在人才、利润和硬件方面拥有资源，但无法理解其绩效指标方面出了什么问题，因此他们一直在大力投资数据分析及相关技术，以提升其市场价值。此外，随着高速互联网的出现、硬件成本的降低，以及计算机科学和算法领域的大量研发，有更多途径可以利用数据来提高利润。没有数据分析，错误决策的风险很大，最终可能导致失败。

## 数据分析在决策中的作用

数据分析目前在所有领域都有助于做出明智的决策。其核心在于，数据分析有助于将原始、杂乱的数据转化为可操作的洞见，以做出明智的决策。数据分析可以支持公司探索新的市场机会、增强运营灵活性并提高盈利能力。通过识别需求领域并创建针对特定需求的干预措施，数据分析还可以协助公共部门改善公共服务的交付，从而改善公共生活、提高生活水平并促进国家经济。因此，决策者应理解数据分析的重要性，以做出明智的选择，从而改善所有利益相关者的结果。

## 数据分析的挑战及克服策略

可供分析的大量数据在处理时可能令人不知所措，如果管理不善，可能导致错误的决策。数据应完整且准确才能进行分析。因此，应事先明确界定手头的问题，例如，我们试图回答什么问题，在处理数据时需要填补哪些空白，最终的利益相关者是谁，他们是否朝着正确的方向寻求问题的解决。这些关键问题需要得到解答，然后才能进行数据收集和数据分析。数据还应从正确的来源收集，以避免在数据的准确性或清洁度方面出现任何问题。接下来，数据分析师必须使用正确的分析工具和技术来回答利益相关者寻求的问题。这样问题将得到解决，所有必要的问题都将得到回答。

## 数据分析的类型及其在决策中的应用

使用了多种类型的数据分析，即描述性分析、预测性分析和规范性分析。描述性分析提供了关于频率分布、集中趋势和数据离散度的洞见。这有助于突出数据中隐藏的模式和趋势，帮助专家利益相关者理解复杂的数据集，例如，探索多个肺部X光图像数据集，根据描述性分析结果了解患者是否可能患有肺癌。这里的利益相关者——医生，可以借助数据分析师及其结果来优化他们的诊断程序。预测性分析有助于预测或预测未来趋势。统计检验和相关性用于对数据集执行预测性分析。以前面的X光图像为例，可以在患有和未患有肺癌的患者的X光图像数据集上训练机器学习算法，以开发一个预测模型，该模型可以准确预测患者是否存在肺癌。规范性分析是医生可以给肺癌患者的建议。他们可以根据肺癌的阶段以及描述性分析之前提供的其他参数，为每位患者制定个性化的治疗计划。这些例子是为了在现实场景中展示描述性、预测性和规范性分析的概念。当然，实际情况比提供的例子更复杂。

## 数据分析过程的关键步骤

数据分析过程涉及几个关键步骤，如下所示：

- 数据收集：涉及从各种来源收集相关信息，包括数据库、API、电子表格、调查和开源数据网站等。网络爬虫是收集数据的一种选择。
- 数据清理和准备：处理缺失值、消除重复项、处理异常值以及将数据转换为可分析格式的方法。
- 数据探索：这是使用描述性统计、可视化和摘要检查数据集的过程，以获得理解并发现潜在模式。
- 数据建模和分析：使用各种统计方法，如相关性、t检验、z检验、机器学习算法和其他数学模型，提取关于数据集的详细信息，并为利益相关者提供一些关键问题的答案。
- 数据可视化：使用图表、图形、图表、热图和其他数据的视觉表示，有效地向利益相关者传达洞见，并为仪表板创建叙述。这种方法使得传达关于数据的事实变得更容易。下一节将深入讨论数据可视化。

## 数据分析中使用的工具和技术

数据分析中使用的工具和技术众多。编程主要使用R和Python等语言。然而，也使用其他编程语言，如MATLAB、Scala和Octave。为了理解数据集中更复杂的模式、趋势和关系，使用了多种统计方法，如相关性，以及多种检验，如t检验、z检验、假设检验等，以详细执行数据分析。此外，还有各种图形、地图、图表和绘图，以视觉方式呈现结果，并提供更好的数据解释和表示。此外，最终结果使用机器学习算法、数据挖掘和预测建模技术进行预测和分类。还有许多其他好的技术可以帮助决策者解决问题。尽管如此，使用正确的工具和技术解决问题取决于数据分析师和数据科学家。如果问题得到正确回答，那么每个人都会满意，无论是客户、数据分析师、私营企业还是任何公共组织。

## 理解数据可视化

数据可视化是指使用包括图表、地图、图形、绘图、热力图和信息图在内的视觉组件来描绘数据。它是一种强大的方法，有助于使复杂的知识更易于理解和接受。数据可视化使得识别模式、趋势和关联变得简单，从而提升理解力和决策能力。

## 数据可视化的重要性

数据可视化是进行数据分析时最重要的技术之一，因为它就像客户与数据分析师之间的桥梁。使用数据可视化的一些原因包括：

-   简化复杂性：可视化简化了数据集的复杂性，使理解数据中潜在的模式和趋势变得更加容易。
-   增强决策能力：可视化使决策者能够比以往更快地理解信息并得出结论。
-   揭示洞察和模式：数据可视化有助于识别隐藏的趋势、模式和相关性，而这些可能通过基础的数据探索不易察觉。
-   支持叙事：可视化最适合用于叙事，数据分析师可以更互动、更简洁地向客户展示他们的发现。
-   促进数据探索：数据可视化有助于在数据分析师获得一些结果后，以一种来回的方式探索数据，这样他们可以回到数据中，更深入地挖掘理解之前无法实现的复杂细节。
-   改善数据沟通：如果创建得当，数据可视化可以以一种合理的方式向非技术受众传达大量信息，带有图表和绘图的仪表板，如果以正确的方式呈现，可以为团队和项目带来奇迹。

## 有效数据可视化的原则

要创建有效的可视化，遵循某些原则很重要：

-   清晰性：可视化应清晰地传达结果，没有任何混淆或模糊。
-   简洁性：如果视觉表示保持简单，没有任何术语，这本身就能回答很多问题。
-   相关性：视觉内容应为正确的受众回答正确的问题，一切都会顺利。
-   准确性：可视化应准确地表示相关数据，而不是其他数据集。
-   一致性：为了讲述一个故事，绘图、地图、图表和图形应保持一致的流程，为客户或利益相关者构建一个同步的叙述，否则在解释图像本身时可能会丢失很多信息。
-   交互性：如果可视化具有交互性，可以使用户能够与之互动，例如，提供一个滑块来检查图表中的变化，引入一个下拉菜单用于各种类别，等等。
-   情境化：包括类别的图例、不同元素的颜色和注释，以提供更好的数据理解背景。

## 数据可视化的基础

数据可视化有一些基础，如下所示：

## 选择正确的可视化

有各种可视化图表、绘图、图形和地图，它们具有不同的表示目的。因此，最好为正确的视觉叙事选择正确的绘图。一些常见的可视化如下：

-   条形图：条形图显示类别的频率或分布，用于比较分类数据。它们非常适合在多个类别或组之间进行比较。
-   折线图：折线图用于展示随时间变化的趋势和变化。它们非常适合显示具有明确时间或顺序的连续数据。
-   饼图：饼图用于显示某事物作为整体的构成。它们可用于显示数据集中不同类别的百分比和比例。
-   散点图：散点图用于显示两个连续变量之间的关系。它们有助于发现数据中的异常值、相关性和模式。
-   直方图：直方图用于显示连续数据集的分布情况。它们显示数据点在预定义的箱或区间内的频率。
-   热力图：热力图用于可视化数据表或矩阵。它们使用颜色渐变来表示值，这使得识别变量之间的模式或联系变得更加简单。

## Python 和 Anaconda 安装

Python 是用于数据分析和机器学习的最流行的编程语言。虽然也使用其他语言，如 R、Scala、MATLAB 和 Octave，但 Python 是一种开源编程语言，更容易学习，拥有庞大的贡献者社区，以及许多其他有用的库，使其成为初学者和高级程序员的首选。Anaconda 是 Python 的一个免费发行版，包含流行的数据分析包，如 pandas、NumPy、matplotlib、seaborn、SciPy 等。这里将介绍 Python 的安装，包括安装 Anaconda、创建环境以及使用相关命令从头开始设置环境。

## Anaconda 安装

安装 Anaconda 是设置执行数据分析环境的第一步。在此之前，让我们了解一下为什么 Anaconda 更好且更灵活。Anaconda 易于设置和安装，它还有一个名为 Anaconda Navigator 的 GUI 界面，帮助初学者开始处理数据和制作可视化。其次，Anaconda 提供了一个名为 conda 的包管理工具，使得安装、更新和管理包变得更加容易。它还有助于为不同的项目单独创建环境。这样，多个版本的 Python 和库可以安装在隔离的环境中，而不会相互干扰。最后，有一些预装的包，如 scikit-learn、pandas、NumPy、Plotly、seaborn、Matplotlib、SciPy 等，这使得数据科学任务更加无缝和灵活。

Anaconda 安装步骤：

-   访问 Anaconda 网站并下载软件。
-   双击下载的文件。
-   按照说明完成安装过程。
-   通过转到程序 > Anaconda Prompt 打开 Anaconda 提示符。
-   接下来，在提示符中依次键入以下内容以验证 Python 和 Anaconda 是否已安装：

```
python --version
conda --version
```

如果你发现可以看到版本，那么 Python 和 Anaconda 都已成功安装。

接下来，让我们使用以下步骤设置一个环境：

## 使用命令设置环境

在 Anaconda 提示符中键入以下内容：

```
conda create --name myenv python=3.9 pandas numpy matplotlib scipy plotly seaborn
```

这将创建一个名为 myenv 的新环境，使用 Python 3.9 版本，并安装包 pandas、numpy、matplotlib、scipy、plotly 和 seaborn。

现在 myenv 环境已创建，让我们通过键入以下命令来激活它：

```
conda activate myenv
```

myenv 环境现在已激活。

然后我们可以键入 Jupyter notebook 来打开浏览器，以便我们开始解决数据分析问题。下一节是一个用例，用于进入数据探索和分析的世界。

## 数据探索和分析

这个用例的目标是解释与数据探索和分析相关的基本函数、库和其他工具。此外，还整理了一些关于 Jupyter Notebook 的解释以提高清晰度。这里有一个 IPL（印度超级联赛）从 2008 年到 2023 年的逐球记录数据集（结果不包含在数据集中）。展示了一些初步分析以理解逐步过程。

Jupyter 在浏览器中运行后，它看起来会像图 1 所示。

![图 1](img/047682dbefd0f3ef8657502a0801d589_53_0.png)

## 图 1.1：Jupyter Notebook 界面展示

顶部有各种字段，例如和。这些字段在 Jupyter Notebook 的使用中各有其功能。

点击“文件”选项后，界面如[图](#)所示。

![](img/047682dbefd0f3ef8657502a0801d589_54_0.png)

## 图 1.2：点击“文件”选项后的界面展示

其中包含诸如创建新笔记本、打开现有笔记本、保存、下载、重命名、恢复到特定时间点检查点等选项。此选项为我们提供了正确处理笔记本以及创建和打开笔记本的功能。

![](img/047682dbefd0f3ef8657502a0801d589_55_0.png)

## 图 1.3：点击“编辑”选项后的界面展示

顾名思义，“编辑”选项有助于复制、粘贴和删除单元格。单元格是编写代码的独立框。单元格也可以根据需要向上或向下移动。下一个选项是“视图”选项。

![](img/047682dbefd0f3ef8657502a0801d589_56_0.png)

## 图 1.4：点击“视图”选项后的界面展示

点击“切换页眉”将移除页眉（Jupyter 数据分析和数据可视化代码），再次点击则会恢复。点击“切换工具栏”将保留或移除包含等选项的选项栏。

![](img/047682dbefd0f3ef8657502a0801d589_56_1.png)

## 图 1.5：点击“单元格”选项后的界面展示

“插入”选项将在上方或下方插入一个单元格。“单元格”选项将运行所有单元格，或运行单个单元格，或运行所有单元格，或运行所有单元格并等等。这些是你在 Jupyter Notebook 上进行 Python 编程时可以探索的一些选项。你也可以在 Jupyter 上安装 R 编程语言来执行数据分析操作。

要开始数据分析操作，让我们导入已安装的包，如 pandas、numpy、matplotlib 和 seaborn。之前使用 conda 安装了多个包。

```
import pandas as pd
```

pd 是 pandas 库的别名

```
# Load the IPL dataset
df = pd.read_csv('IPL_Ball_by_Ball_2008_2022.csv')
```

数据集使用 pd.read_csv() 函数加载。此函数仅适用于加载 .csv 文件。要加载 .xlsx 或 .xls 文件，应使用 pd.read_excel() 函数。数据集也可以是 .html、.json 或 .xls 格式，因此我们可以根据需要更改函数。主要在本练习或后续章节中，我们将使用 .csv 文件作为数据输入。这里，变量 df 是一个数据框，它是 pandas 中的一种数据集格式。数据框是一种由 pandas 库处理的数据结构。它是一个二维表格格式，包含行和列，与 Excel 或 Google 表格完全一样。处理数据框的一些最常用方法如下。

```
# Display the first few rows of the dataset
df.head()
```

![](img/047682dbefd0f3ef8657502a0801d589_58_0.png)

## 图 1.6：IPL 数据集的前 5 条记录

通过 df.head() 我们获取数据框 df 的前 5 行。要获取后 5 行，使用 df.tail()。如果我们想要前 10 条记录，则使用 df.head(10)。

![](img/047682dbefd0f3ef8657502a0801d589_58_1.png)

## 图 1.7：IPL 数据集的前 10 条记录

```
df.columns
Index(['ID', 'innings', 'overs', 'ballnumber', 'batter', 'bowler', 'non-striker', 'extra_type', 'batsman_run', 'extras_run', 'total_run', 'non_boundary', 'isWicketDelivery', 'player_out', 'kind', 'fielders_involved', 'BattingTeam'],
      dtype='object')
```

df.columns 给出数据框中的列列表。这里，所有相关列都找到了，从局数到轮数到球数到击球手到击球手得分到额外得分等等。列名目前看起来是相关的。但如果需要，我们稍后可以重命名它们。接下来，让我们检查一下数据框中存在的行数和列数。

```
num_rows, num_cols = df.shape
print("Number of rows:", num_rows)
print("Number of columns:", num_cols)
```

输出：

Number of rows: 225954
Number of columns: 17

我们看到有 17 列和 225954 行，每一行对应每场比赛中投出的每一个球。所以，如果我们考虑 1 个赛季，总共有 40 场比赛，每场比赛有 240 个球被投出（6*20* 2 局，意味着每轮 6 个球，20 轮），整个锦标赛中我们应该有 9600 个球。当然，我们没有考虑额外的球，而且 IPL 规则和赛制也随时间发生了变化。数字总会有所不同。

```
data_types = df.dtypes
print(data_types)
```

输出：

![](img/047682dbefd0f3ef8657502a0801d589_60_0.png)

如图所示，属性（构成数据框的列或特征）的数据类型大多是整数，有些是对象（字符串数据类型）类型，例如涉及的守场员等。

extra_type 对象特征有类别，例如宽球、腿侧球、无接触球、跑垒等。接下来，让我们检查每个属性中的缺失值数量。这些是默认存在的数据类型，稍后可能需要更改数据类型以进行正确的数据分析。

```
missing_values = df.isnull().sum()
print(missing_values)
```

```
In [8]: missing_values = df.isnull().sum()
       print(missing_values)

       ID                     0
       innings                0
       overs                  0
       ballnumber             0
       batter                 0
       bowler                 0
       non-striker            0
       extra_type        213905
       batsman_run            0
       extras_run             0
       total_run              0
       non_boundary           0
       isWicketDelivery       0
       player_out        214803
       kind              214803
       fielders_involved 217966
       BattingTeam            0
       dtype: int64
```

## 图 1.9：每个变量的缺失值数量

大部分缺失值存在于变量和中。

接下来是数据框的描述性统计。

```
df.describe()
```

![](img/047682dbefd0f3ef8657502a0801d589_62_0.png)

## 图 1.10：每个数值变量的描述性统计

df.describe() 为我们提供了数据集中数值变量的描述性统计。ID 列可以忽略，因为它不提供任何价值。我们将在下一节中删除它。total_run 列确实为我们提供了大量信息。击球手平均每球得分为 1.24 分，最高为 6 分，因为通过击打 1 个球最多可以得 6 分。Total_run 每球为 1.31 分。IsWicketdelivery 表示该球是出局球还是非出局球，即投球手是否能在该球中取得出局（如果是，则为 1，否则为 0）。它是一个二元变量。

```
df['non_boundary'].value_counts()
```

输出：

```
0    225933
1        21
```

如图所示，大部分得分来自边界球，在 225933 条记录或球中，击出了边界球（4 分或 6 分）。显然，在 T20 比赛中，大部分得分来自边界球，无论是 4 分还是 6 分。

```
df['isWicketDelivery'].value_counts()
```

输出：

```
0    214803
1     11151
```

大部分球是非出局球，原因显而易见，因为如果大部分球都是出局球，那么得分将会非常少。在前面的两个代码片段中，.value_counts() 给出了每个类别的记录数。df['isWicketDelivery'].value_counts() 表示有多少球是非出局球，有多少球是出局球。

前面的代码片段是我们进行的数据探索和分析。在接下来的章节中，我们将深入探讨 pandas、numpy、scipy、plotly、matplotlib 的各种函数，以演示更有效的数据探索、分析和可视化技术。一些可视化代码如下：

```
import matplotlib.pyplot as plt
# Filter data for player scores
player_scores = df['batsman_run']
# Plot histogram
plt.hist(player_scores, bins=20, edgecolor='black')
plt.xlabel('Player Scores')
plt.ylabel('Frequency')
plt.title('Distribution of Player Scores')
plt.show()
```

输出：

## 图 1.11：球员得分分布

Matplotlib 库是 Python 中的一个数据可视化库，在此代码中用于找出击球手每次得分的频率区间。这里最高频的得分是 0 分，意味着大多数球是未得分的（零分球），其次是单跑得分，然后是 2 分和 3 分，因为在 T20 赛制中击球手通常不会频繁跑动。边界球（4 分和 6 分）的数量很多，因为在 20 个回合中，每支球队都希望在最短时间内获得最高得分。该图是一个直方图。X 轴标签显示球员得分，Y 轴标签是频率，标题是球员得分分布。

下一个代码片段演示了使用 Seaborn 库找出 IPL 中累计得分最高的球员。

```python
import seaborn as sns
# Group data by batsman and calculate total runs
batsman_runs = df.groupby('batter')['batsman_run'].sum().reset_index()
# Sort data by total runs
batsman_runs = batsman_runs.sort_values(by='batsman_run', ascending=False).head(10)
# Create a bar chart
plt.figure(figsize=(10, 6))
sns.barplot(x='batsman_run', y='batter', data=batsman_runs, palette='viridis')
plt.xlabel('Total Runs')
plt.ylabel('Batsman')
plt.title('Top 10 Batsmen by Total Runs')
plt.show()
```

输出：

## 图 1.12：所有 IPL 比赛中累计得分前 10 的球员

此代码使用 `.groupby()` 方法和 Seaborn 库来找出所有赛季累计得分最高的球员。Virat Kohli、Shikhar Dhawan 和 David Warner 是 IPL 赛季中累计得分前三的球员。顾名思义，`groupby` 根据类别（此处为球员）对数据进行分组，并计算每位击球手的总得分。然后使用 `.sort_values()` 方法按降序排序（例如此处的前 10 名球员）。Seaborn 创建了一个水平条形图，X 轴表示总得分，Y 轴表示球员。前 10 名球员中有 9 人的总得分超过 5000 分。Virat Kohli 作为“得分机器”，总得分超过 6000 分。这表明 Seaborn 可用于创建各种颜色、纹理和类型的可视化图表，以回答许多相关的业务问题。

下一个代码使用饼图回答关于出局类型的问题。它展示了 IPL 中投球手导致的各种出局方式的分布。

```python
dismissals = df['kind'].value_counts()
# Create a pie chart
plt.figure(figsize=(8, 8))
plt.pie(dismissals, labels=dismissals.index, autopct='%1.1f%%',
        startangle=90)
plt.title('Distribution of Dismissal Types')
plt.axis('equal')
plt.show()
```

输出：

## 图 1.13：各出局类型的饼图分布

图 1.13 中的饼图显示了出局类型（接杀、投杀、跑杀、LBW 等）。饼图清楚地显示，超过 65.3% 的出局是接杀，18.6% 是投杀，9.6% 是跑杀，6.5% 是其他类型。这反映了比赛赛制的特点。这是 T20 比赛，因此击球手从第一球开始就会进攻，他们也容易被接杀。当然，他们也能得分。投球手投球出色，击球手被投杀，这意味着击球手并非在防守，而是全力进攻以尽可能多得分。代码使用 `.pie()` 方法创建饼图。此处数据分析用例的主要目的不仅是初步介绍数据分析流程的方法论，还在于展示如何将这种分析用于回答现实问题，例如击球手对阵特定投球手的表现、4 分和 6 分球占总得分的大部分、接杀是最常见的出局方式等等。

## 结论

本章涵盖了数据分析的基础知识、其重要性、数据分析决策的意义、用于执行数据分析的工具和技术、数据分析步骤、数据可视化及其重要性、有效数据可视化的原则、各种图表和地图的解释、Python 和 Anaconda 的安装、环境设置、Anaconda Jupyter 的使用指南，以及迈向数据分析、探索和可视化世界的基石。下一章将深入探讨 Pandas、NumPy、Matplotlib、Seaborn、SciPy、Bokeh、statsmodels 等更具体和深入的主题。

## 关键词

数据分析、数据可视化、Python、Anaconda、Jupyter Notebook、数据分析实际用例、数据框、Pandas、NumPy、Matplotlib、饼图、条形图、直方图

# 第 2 章

## 数据获取

## 简介

数据获取是从不同来源收集数据的过程。数据可以从普通政府网站、开源网站（如世界银行、联合国、世界实时数据网站等）收集，也可以使用各种 API（如 IMDB、Mercedes Benz、Cricinfo 等），还可以从维基百科、Twitter、Amazon、eBay 等网站获取，以及从 SurveyMonkey 等调查网站收集数据。此外，还有大量类似网站涵盖各个领域，有助于为数据分析和数据科学项目获取数据。本章我们将介绍探索各种网站以获取分析数据的过程，或仅了解使用 beautifulsoup 等库进行网页抓取的过程。

## 结构

本章将讨论以下主题：

- 数据质量的重要性
- 获取数据的不同方式
- 从调查中收集数据
- 从网站抓取数据
- 使用 API 获取数据
- 使用专用库和 API 访问数据
- 确保数据质量

## 数据质量的重要性

数据质量是确保分析万无一失和正确决策的最重要因素。不良数据不仅会扭曲结果，还会破坏数据分析和数据建模以进行预测的整个目的。任何高质量数据都应准确、完整、一致，并且在需要跟踪数据随时间变化时应具有时间属性。这将有助于产生可操作的见解，并维护数据和使用该数据的分析师的可信度。

## 获取数据的不同方式

获取数据有多种方式，包括从调查中收集数据、从网站抓取数据以及通过 API（应用程序编程接口）访问数据。

## 从调查中收集数据

如今，各种网站（如 SurveyMonkey、Google Forms、Qualtrics、Typeforms 等）都会创建调查。这些调查由不同的人填写，具体取决于调查的目标。调查包含一系列多选题，或者仅基于可能性提供答案（1 到 10 之间的数字越高，可能性越大）。当然，调查针对特定受众以获得高质量的回复。因此，收集到的调查数据可以以各种格式（如电子表格或数据库）访问，以便进一步分析。这类获取的数据有助于了解现实数据集可能是什么样子。例如，大学生准备一份问卷并在同事中分享以进行调查，这是大型项目的一部分，这很常见。例如，有一个项目旨在分析考试前一天进行体育运动如何影响考试成绩。以电子表格形式获取的数据有助于了解有多少学生在考试前一天进行体育运动但仍然取得好成绩。另一方面，另一类学生可能不进行体育运动但考试成绩也不好。可以引入各种因素来设计问题，以推断体育运动如何正面或负面影响一个人的考试成绩。这只是一个非常简单的例子，用于解释从调查结果获取数据的整个概念。

## 从网站抓取数据

网页抓取是指使用Beautiful Soup等特定库自动从网站提取数据。使用这些库编写的Python代码有助于浏览网页，精确识别正确数据，并将其提取为结构化格式，如文本、JSON类型数据、表格数据等。例如，我们可以每天访问CNBC、BBC、NDTV、Times of India等新闻网站，获取特定新闻文章，并根据我们的需求阅读这些新闻。在获取表格数据（如亚马逊评论数据、产品详情数据，甚至是来自维基百科的数据，如过去10年各国经济增长百分比）时，它是一个非常便捷的自动化工具。这有助于预测未来几年的结果。此外，在疫情期间，研究人员从各种网站获取COVID数据，进行精彩的分析和可视化，解决了诸如COVID在地理区域的传播、哪些因素对疾病传播影响更大，以及它如何影响不同人口统计因素（如年龄、地点、性别认同、天气条件等）的人们等问题。

## 使用API获取数据

许多网站和服务的数据可以通过API（应用程序编程接口）访问和提取。提取的数据通常以键值对（.json文件格式）或表格格式呈现。使用API可以实现实时数据访问、身份验证和数据一致性。开发者使用各种工具（无论是编码工具还是非编码工具）来自动化数据获取过程。例如，使用Python中的requests库来访问和获取数据以供后续使用。然而，必须理解的是，开发者发出的请求数量在超过一定限制后可能会被阻止。

## 用于网页抓取的库

用于网页抓取的一些库包括Beautiful Soup和Selenium。此外，我们还将演示使用pandas方法（如pandas.read_html()）从网站提取数据。Beautiful Soup是一个易于使用的库，用于提取HTML和XML数据。然而，对于更大更复杂的网站，它使用起来较慢，这时Selenium就派上用场了。Selenium更像是一个网络自动化工具，可以抓取动态生成的网站或需要用户交互的网站。但是，与Beautiful Soup相比，它使用起来非常复杂。另一方面，Requests比Selenium使用起来简单，但比Beautiful Soup复杂。Requests是另一个用于发出HTTP请求的库。它用于需要身份验证或特殊请求头的网站。

致读者的说明：特别是第2章，我们提取了人均GDP数据、人口数据、运行边际数据、AQI数据、奢侈品价格数据等。我们在大约6到7个月前执行了代码并提取了数据。那时的数字是不同的，现在我们运行代码，数字也不同了，所以请意识到这一点。

## 使用Beautiful Soup和Selenium创建的网页抓取工具

本节将介绍使用Beautiful Soup从各种网站获取数据，无论是表格数据、键值格式（.json）数据还是基于文本的数据。在第一个示例中，我们将查看这个网站[https://worldpopulationreview.com/country-rankings/gdp-per-capita-by-country](https://worldpopulationreview.com/country-rankings/gdp-per-capita-by-country)，提取以美元计算的最高人均GDP（国内生产总值）值和最低人均GDP值。代码如下：

```python
from bs4 import BeautifulSoup
import requests
import json

# Send a GET request to the target URL
response = requests.get('https://worldpopulationreview.com/country-rankings/gdp-per-capita-by-country')
# Create a BeautifulSoup object to parse the HTML content
soup = BeautifulSoup(response.content, 'html.parser')

# Locate the table elements
tables = soup.find_all('table')

# Function to extract data from a table
def extract_table_data(table):
    headers = [header.text for header in table.select('tr:nth-of-type(1) th')]
    data_rows = table.select('tr:nth-of-type(n+2)')

    data = []
    for row in data_rows:
        row_data = [cell.text for cell in row.select('td')]

        row_dict = {headers[i]: row_data[i] for i in range(len(headers))}
        data.append(row_dict)

    return data

# Scrape the data from the tables
output = {
    "Top 10 Countries with the Highest GDP per Capita (US Dollars)": extract_table_data(tables[0]),
    "10 Countries with the Lowest GDP per Capita in the World (US Dollars)": extract_table_data(tables[1]),
}

# Print the extracted data as JSON
print(json.dumps(output, indent=2))
```

代码解释：

BeautifulSoup库从HTML和XML文件中提取数据，requests库用于发出HTTP请求，json库用于处理JSON数据。.get请求检索网站的HTML内容。然后代码创建一个BeautifulSoup对象来解析HTML内容。这允许代码从HTML内容中提取数据。然后定位网站上的表格元素。需要从网站提取两个表格，一个用于人均GDP最高的前10个国家，另一个用于人均GDP最低的前10个国家。下图显示了人均GDP最高的国家的表格格式。

### 最大胜利

| 胜者 | 分差 | 目标 | 局数 | 对手 | 场地 | 比赛日期 | 记分卡 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 印度 | 317分 | 391 | 22.0 | 对阵斯里兰卡 | 特里凡得琅 | 2023年1月15日 | ODI # 4505 |
| 澳大利亚 | 309分 | 400 | 21.0 | 对阵荷兰 | 德里 | 2023年10月25日 | ODI # 4681 |
| 津巴布韦 | 304分 | 409 | 25.1 | 对阵美国 | 哈拉雷 | 2023年6月26日 | ODI # 4601 |
| 印度 | 302分 | 358 | 19.4 | 对阵斯里兰卡 | 万克赫德 | 2023年11月2日 | ODI # 4690 |
| 新西兰 | 290分 | 403 | 28.4 | 对阵爱尔兰 | 阿伯丁 | 2008年7月1日 | ODI # 2727 |
| 澳大利亚 | 275分 | 418 | 37.3 | 对阵阿富汗 | 珀斯 | 2015年3月4日 | ODI # 3623 |
| 南非 | 272分 | 400 | 29.0 | 对阵津巴布韦 | 贝诺尼 | 2010年10月22日 | ODI # 3061 |
| 南非 | 258分 | 302 | 20.1 | 对阵斯里兰卡 | 帕尔 | 2012年1月11日 | ODI # 3225 |
| 印度 | 257分 | 414 | 43.1 | 对阵百慕大 | 西班牙港 | 2007年3月19日 | ODI # 2542 |
| 南非 | 257分 | 409 | 33.1 | 对阵西印度群岛 | 悉尼 | 2015年2月27日 | ODI # 3616 |
| 澳大利亚 | 256分 | 302 | 14.0 | 对阵纳米比亚 | 波切夫斯特鲁姆 | 2003年2月27日 | ODI # 1970 |
| 印度 | 256分 | 375 | 36.5 | 对阵香港 | 卡拉奇 | 2008年6月25日 | ODI # 2716 |
| 巴基斯坦 | 255分 | 338 | 23.4 | 对阵爱尔兰 | 都柏林（马拉海德） | 2016年8月18日 | ODI # 3767 |
| 斯里兰卡 | 245分 | 300 | 26.3 | 对阵印度 | 沙迦 | 2000年10月20日 | ODI # 1552 |

图2.1：人均GDP最高的国家以及每个行所在的表格元素（例如，第一行是人均GDP最高的摩纳哥，然后是列支敦士登，依此类推）

代码定义了函数extract_table_data()。该函数接受一个表格元素作为输入，并返回一个字典列表。列表中的每个字典代表表格中的一行。字典包含表格中的数据，如国家名称、人均GDP和排名。

然后代码为网站上的每个表格调用extract_table_data()函数。这从表格中提取数据并将其存储在字典列表中。创建了一个名为output的字典。该字典包含两个表格。字典的键是表格的名称，字典的值是包含表格数据的字典列表。

然后最终数据以JSON格式提取。数据如图2.2所示。

```json
{
    "Top 10 Countries with the Highest GDP per Capita (US Dollars)": [
        {
            "Rank": "1",
            "Country/Territory": "Monaco",
            "GDP per Capita (US$)": "234,317"
        },
        {
            "Rank": "2",
            "Country/Territory": "Liechtenstein",
            "GDP per Capita (US$)": "169,260"
        },
        {
            "Rank": "3",
            "Country/Territory": "Luxembourg",
            "GDP per Capita (US$)": "133,175"
        },
        {
            "Rank": "4",
            ...
        }
    ]
}
```

图2.2：主JSON文件内的字典列表，显示了人均GDP最高的结果

下图是从网站中提取的包含人均GDP最低国家详细信息的字典列表：

![](img/047682dbefd0f3ef8657502a0801d589_87_0.png)

图 2.3：主JSON文件中的第二个字典，显示人均GDP最低的国家

在下一个示例中，我们将使用Beautiful Soup从网站的新闻文章中提取基于文本的数据。

该文章包含文章标题、日期、时间戳和文章内容。这些是我们将从CNBC文章中提取的主要信息。让我们查看以下代码：

```python
import requests
from bs4 import BeautifulSoup
```

```python
url = "https://www.cnbctv18.com/business/vedanta-will-be-a-trillion-dollar-company-in-next-10-years-says-anil-agarwal-16819691.htm"

# Send a request to the website
response = requests.get(url)

# Parse the HTML code
soup = BeautifulSoup(response.content, "html.parser")

# Find the text that you want to extract
articles = soup.find("div", class_=["jsx-1801027680 new-article", "jsx-1801027680 art-page-wrapper"])

# Iterate through all the articles and extract the text
for article in articles:
    text = article.text
    # Print the text
    print(text)
```

代码解释：

此代码用于从网站提取文本。代码首先导入requests和BeautifulSoup库。这些库用于向网站发送请求并解析HTML。然后，像之前一样使用.get()方法提取网站的HTML内容。这次提取的不是表格数据，而是文本数据。接着，代码使用BeautifulSoup库解析HTML代码。变量soup是一个BeautifulSoup对象，包含解析后的HTML代码。

然后，代码使用find()方法查找要提取的文本。find()方法接受一个CSS选择器作为输入，并返回匹配该选择器的第一个元素。在这个例子中，CSS选择器是class_=[“jsx-2597938882 nart-para”, “jsx-2597938882”]。此CSS选择器匹配包含要提取文本的元素。

CSS（层叠样式表）选择器div选择HTML文档中的所有div元素。div选择器是用于在HTML文档中选择元素的工具。它可用于选择各种用途的元素，例如提取数据、格式化文本或添加JavaScript事件。

![](img/047682dbefd0f3ef8657502a0801d589_89_0.png)

图 2.4：识别网站中用于提取文章文本的div元素

然后，代码遍历所有文章，并使用text属性提取文本。text属性返回元素的文本内容。

最终输出的文本数据包含文章标题、日期、时间戳和文章内容，如下所示：

![](img/047682dbefd0f3ef8657502a0801d589_90_0.png)

图 2.5：从网站进行网络抓取后的最终文本数据

Beautiful Soup的下一个示例将从网站[https://www.moneycontrol.com/news/business/startup/dropout-to-data-scientist-indian-firms-open-to-hiring-non-tech-candidates-with-relevant-skills-10708001.html](https://www.moneycontrol.com/news/business/startup/dropout-to-data-scientist-indian-firms-open-to-hiring-non-tech-candidates-with-relevant-skills-10708001.html)提取一篇文章。

结果将包含文章名称和文章内容。

```python
import requests
from bs4 import BeautifulSoup
url = "https://www.moneycontrol.com/news/business/startup/dropout-to-data-scientist-indian-firms-open-to-hiring-non-tech-candidates-with-relevant-skills-10708001.html"
response = requests.get(url)
soup = BeautifulSoup(response.content, "html.parser")
# Find the text that you want to extract
article = soup.find("div", class_=["display: block;",
"page_left_wrapper"])
if article:
    title = article.find("h1", class_="article_title artTitle")
    subtitle = article.find("h2", class_="article_desc")
    author = article.find("div", class_="article_author")
    date = article.find("div", class_="article_schedule")
    contents = article.find("div", class_="content_wrapper arti-flow")
    if title:
        print("Title:", title.text.strip())
    else:
        print("Title not found.")
    if author:
        print("Author:", author.text.strip())
    else:
        print("Author not found.")
    if date:
        print("Date:", date.text.strip())
    else:
        print("Date not found.")
    if contents:
        print("Contents:", contents.text.strip())
    else:
        print("Contents not found.")
else:
    print("Article not found.")
```

代码解释：

代码首先导入requests库以发出HTTP请求，并导入BeautifulSoup库以解析HTML。接下来，requests.get()方法请求URL，这是moneycontrol网站上的一篇文章。response对象是包含文章HTML内容的结果。

然后，使用BeautifulSoup库解析response的HTML内容。因此，这里我们得到了包含文章HTML内容的soup。

代码的下一行使用find()方法查找具有class属性display:block和page_left_wrapper的div元素。此元素包含文章的主要内容。网站的截图和HTML内容如下所示：

![](img/047682dbefd0f3ef8657502a0801d589_93_0.png)

如果find()方法返回None值，则表示未找到文章。否则，代码将提取文章标题、文章副标题、作者、日期和文章内容。

因此，要从网站提取每个变量，例如，如果我们正在提取文章标题，则使用find()方法来识别具有class属性article_title artTitle的h1元素。以下截图解释了此概念。

![](img/047682dbefd0f3ef8657502a0801d589_94_0.png)

图 2.7：识别具有class属性的文章标题h1元素

类似地，其他变量如副标题具有class属性article_desc的h2元素，作者变量具有class属性article_author的div元素，日期变量具有class属性article_schedule的div元素，内容变量具有class属性content_wrapper arti-flow的div元素。每个变量的文本被打印到控制台，如[图](#)所示。

最终输出文本包含文章标题、副标题、作者姓名、日期和时间以及文章内容。

![](img/047682dbefd0f3ef8657502a0801d589_95_0.png)

图 2.8：从网站网络抓取的最终输出文本

下一个代码是Selenium库的演示，用于从网站[https://www.luxepolis.com/all-brands/louis-vuitton/?product_condition=2732](https://www.luxepolis.com/all-brands/louis-vuitton/?product_condition=2732)提取表格数据。

```python
from bs4 import BeautifulSoup
import pandas as pd
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import TimeoutException
url = "https://www.luxepolis.com/all-brands/louis-vuitton/?product_condition=2732"

# Set up the Selenium WebDriver
options = webdriver.ChromeOptions()
options.add_argument("--headless")
driver = webdriver.Chrome(options=options)
driver.get(url)
# Initialize the DataFrame and wait for the content to load
data = []
try:
    wait = WebDriverWait(driver, 60) # Increase the timeout value to 60 seconds
    wait.until(EC.presence_of_element_located((By.CSS_SELECTOR,
        ".product-listing")))
    # Parse the HTML content using BeautifulSoup
    soup = BeautifulSoup(driver.page_source, 'html.parser')
    # Find the elements and extract the required data
    elements = soup.select(".product-listing")
    for element in elements:
        title_element = element.select_one(".prd-brand")
        price_element = element.select_one(".price.dis-price-label")
        emi_available_element = element.select_one(".emi-avl.pull-left")
        if title_element and price_element:
            title = title_element.text.strip()
            price = price_element.text.strip()
            emi_available = bool(emi_available_element)
            data.append([title, price, emi_available])
except TimeoutException:
    print("The website took too long to load. Please try again later.")

finally:
    # Create a DataFrame and display the results
```

```python
df = pd.DataFrame(data, columns=["Product Name", "Product Price",
"EMI Available"])
print(df)
# Close the WebDriver
driver.quit()
```

代码解释：

该代码首先导入必要的库，包括`pandas`和`Selenium`。Selenium是一个用于自动化网页浏览器任务的工具。它可以用来打开网站、浏览页面以及与页面上的元素进行交互。

Selenium打开Luxepolis网站并等待内容加载。内容加载完成后，Selenium使用`BeautifulSoup`库来解析HTML。

`BeautifulSoup`库从页面上的每个产品列表中提取产品名称、产品价格和EMI可用性信息。

让我们理解这段代码。

```python
# Set up the Selenium WebDriver
options = webdriver.ChromeOptions()
options.add_argument("--headless")
driver = webdriver.Chrome(options=options)
driver.get(url)
# Initialize the data frame and wait for the content to load
data = []
```

```python
try:
    wait = WebDriverWait(driver, 60) # Increase the timeout value to 60 seconds

    wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, ".product-listing")))
```

首先，设置Selenium WebDriver。`options`参数指定你希望以无头模式运行WebDriver。`get()`方法在WebDriver中打开Luxepolis网站。

`wait`变量是一个`WebDriverWait`对象。该对象允许你在继续之前等待某个条件满足。在这个例子中，条件是CSS选择器为`.product-listing`的元素出现在页面上。`wait.until()`方法将等待条件满足，最多等待60秒。如果60秒后条件仍未满足，将引发异常。

接下来，让我们理解这段代码块，并识别网站中的产品名称、价格和EMI可用性元素。

```python
elements = soup.select(".product-listing")
for element in elements:
    title_element = element.select_one(".prd-brand")
    price_element = element.select_one(".price.dis-price-label")
    emi_available_element = element.select_one(".emi-avl.pull-left")
    if title_element and price_element:
        title = title_element.text.strip()
```

```python
price = price_element.text.strip()
emi_available = bool(emi_available_element)
data.append([title, price, emi_available])
```

`elements`变量是页面上所有具有CSS选择器`.product-listing`的元素列表。`for`循环遍历`elements`列表，并从每个产品中提取产品名称、价格和EMI可用性信息。

`select_one()`方法返回匹配指定选择器的第一个元素。`text.strip()`方法移除文本开头和结尾的任何空白字符。`bool()`函数将元素转换为布尔值。

![](img/047682dbefd0f3ef8657502a0801d589_99_0.png)

图2.9：网页的HTML内容，右侧蓝色高亮部分显示了网站上产品的主要内容。

最终数据使用`pandas.DataFrame()`对象转换为数据框格式。最终输出数据如下截图所示：

| | Product Name | Product Price | EMI Available |
|---|---|---|---|
| 0 | Louis Vuitton | INR30,000 | True |
| 1 | Louis Vuitton | INR130,000 | True |
| 2 | Louis Vuitton | INR135,000 | True |
| 3 | Louis Vuitton | INR47,000 | True |
| 4 | Louis Vuitton | INR74,000 | True |
| 5 | Louis Vuitton | INR129,000 | True |
| 6 | Louis Vuitton | INR122,500 | True |
| 7 | Louis Vuitton | INR12,500 | True |
| 8 | Louis Vuitton | INR65,000 | True |
| 9 | Louis Vuitton | INR155,000 | True |
| 10 | Louis Vuitton | INR230,000 | True |
| 11 | Louis Vuitton | INR74,000 | True |
| 12 | Louis Vuitton | INR128,000 | True |
| 13 | Louis Vuitton | INR20,000 | True |
| 14 | Louis Vuitton | INR30,000 | True |
| 15 | Louis Vuitton | INR23,000 | True |
| 16 | Louis Vuitton | INR24,000 | True |
| 17 | Louis Vuitton | INR90,900 | True |
| 18 | Louis Vuitton | INR143,300 | True |
| 19 | Louis Vuitton | INR119,000 | True |
| 20 | Louis Vuitton | INR30,800 | True |
| 21 | Louis Vuitton | INR109,600 | True |
| 22 | Louis Vuitton | INR38,000 | True |
| 23 | Louis Vuitton | INR20,000 | True |
| 24 | Louis Vuitton | INR40,000 | True |
| 25 | Louis Vuitton | INR130,000 | True |

图2.10：从Luxepolis数据集中提取的最终输出数据集

使用`pandas.read_html()`方法访问表格数据。

这里，我们使用`pandas.read_html()`方法从著名的板球网站提取表格数据，如下所示：

https://www.espncricinfo.com/records/largest-margin-of-victory-by-runs-283902

网站上的表格如下截图所示：

![](img/047682dbefd0f3ef8657502a0801d589_101_0.png)

```python
import requests
```

```python
import pandas as pd
url = "https://www.espncricinfo.com/records/largest-margin-of-victory-by-runs-283902"
response = requests.get(url)
df = pd.read_html(response.content)[0]
df.columns = ["Winner", "Margin", "Target", "Overs",
"Opposition", "Ground", "Match Date", "Scorecard"]
df
```

代码解释：

前面的代码使用`requests`库向Cricinfo网站发送HTTP请求。然后使用`pd.read_html()`方法识别HTML表格并将其读入pandas数据框。

此函数可用于快速从网站获取表格，而无需像我们之前使用`BeautifulSoup`和`Selenium`那样去弄清楚如何抓取网站的HTML内容。

最终输出数据如[图](https://example.com)所示。它显示了以最大分差获胜的板球ODI比赛详情。我们可以稍后使用获得的此数据集进行一些数据分析。

| | Winner | Margin | Target | Overs | Opposition | Ground | Match Date | Scorecard |
|---|---|---|---|---|---|---|---|---|
| 0 | India | 317 runs | 391 | 22.0 | v Sri Lanka | Thiruvananthapuram | 15 Jan 2023 | ODI # 4505 |
| 1 | Australia | 309 runs | 400 | 21.0 | v Netherlands | Delhi | 25 Oct 2023 | ODI # 4681 |
| 2 | Zimbabwe | 304 runs | 409 | 25.1 | v U.S.A. | Harare | 26 Jun 2023 | ODI # 4601 |
| 3 | India | 302 runs | 358 | 19.4 | v Sri Lanka | Wankhede | 2 Nov 2023 | ODI # 4690 |
| 4 | New Zealand | 290 runs | 403 | 28.4 | v Ireland | Aberdeen | 1 Jul 2008 | ODI # 2727 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 95 | India | 181 runs | 312 | 42.3 | v Namibia | Pietermaritzburg | 23 Feb 2003 | ODI # 1964 |
| 96 | England | 181 runs | 369 | 39.0 | v New Zealand | The Oval | 13 Sep 2023 | ODI # 4643 |
| 97 | Australia | 180 runs | 255 | 27.4 | v Bangladesh | Darwin | 30 Aug 2008 | ODI # 2758 |
| 98 | Sri Lanka | 180 runs | 321 | 31.5 | v South Africa | Colombo (RPS) | 20 Jul 2013 | ODI # 3392 |
| 99 | Pakistan | 180 runs | 339 | 30.3 | v India | The Oval | 18 Jun 2017 | ODI # 3894 |

100 rows × 8 columns

图2.12：最终输出数据框

使用`pandas.read_html()`方法访问人口数据。

这里，我们使用`pandas.read_html()`方法提取2022年和2023年每个国家的人口表格数据以及连续年份的人口变化百分比。使用的链接是：

https://en.wikipedia.org/wiki/List_of_countries_by_population_(United_Nations)

维基百科数据如下所示：

| | Country / Area | UN continental region[4] | UN statistical subregion[4] | Population (1 July 2022) | Population (1 July 2023) | Change |
|---|---|---|---|---|---|---|
| 1 | India | Asia | Southern Asia | 1,417,173,173 | 1,428,627,663 | +0.81% |
| 2 | China[6] | Asia | Eastern Asia | 1,425,887,337 | 1,425,671,352 | -0.02% |
| 3 | United States | Americas | Northern America | 338,289,857 | 339,996,564 | +0.50% |
| 4 | Indonesia | Asia | South-eastern Asia | 275,501,339 | 277,534,123 | +0.74% |
| 5 | Pakistan | Asia | Southern Asia | 235,824,863 | 240,485,658 | +1.98% |
| 6 | Nigeria | Africa | Western Africa | 218,541,212 | 223,804,632 | +2.41% |
| 7 | Brazil | Americas | South America | 215,313,498 | 216,422,446 | +0.52% |
| 8 | Bangladesh | Asia | Southern Asia | 171,186,373 | 172,954,319 | +1.03% |
| 9 | Russia | Europe | Eastern Europe | 144,713,314 | 144,444,359 | -0.19% |
| 10 | Mexico | Americas | Central America | 127,504,126 | 128,455,567 | +0.75% |
| 11 | Japan | Asia | Eastern Asia | 123,951,692 | 123,294,513 | -0.53% |
| 12 | Ethiopia | Africa | Eastern Africa | 123,379,925 | 126,527,060 | +2.55% |
| 13 | Philippines | Asia | South-eastern Asia | 115,559,009 | 117,337,368 | +1.54% |
| 14 | Egypt | Africa | Northern Africa | 110,990,103 | 112,716,599 | +1.56% |

图2.13：维基百科数据集

```python
import requests
import pandas as pd
url =
"https://en.wikipedia.org/wiki/List_of_countries_by_population_(United_Nations)"
response = requests.get(url)
df = pd.read_html(response.content)[0]
df.columns = ["Country/Area", "UN continental region", "UN statistical region", "Population (1 July 2022)", "Population (1 July 2023)", "Change"]
df
```

代码解释：
```

`requests`库用于向维基百科网站发送HTTP请求。其代码模式与之前在Cricinfo网站中使用的类似，但最重要的是要按照维基百科网站中列名的正确顺序进行排列。最终结果如下所示：

| | 国家/地区 | 联合国大陆区域 | 联合国统计区域 | 人口（2022年7月1日） | 人口（2023年7月1日） | 变化 |
|---|---|---|---|---|---|---|
| 0 | 世界 | NaN | NaN | 7.975105e+09 | 8.095042e+09 | +1.50% |
| 1 | 印度 | 亚洲 | 南亚 | 1.417173e+09 | 1.428628e+09 | +0.81% |
| 2 | 中国[a] | 亚洲 | 东亚 | 1.425887e+09 | 1.425671e+09 | -0.02% |
| 3 | 美国 | 美洲 | 北美 | 3.382899e+08 | 3.399966e+08 | +0.50% |
| 4 | 印度尼西亚 | 亚洲 | 东南亚 | 2.755013e+08 | 2.775341e+08 | +0.74% |
| ... | ... | ... | ... | ... | ... | ... |
| 234 | 福克兰群岛（英国） | 美洲 | 南美 | 3.780000e+03 | 3.791000e+03 | +0.29% |
| 235 | 纽埃 | 大洋洲 | 波利尼西亚 | 1.934000e+03 | 1.935000e+03 | +0.05% |
| 236 | 托克劳（新西兰） | 大洋洲 | 波利尼西亚 | 1.871000e+03 | 1.893000e+03 | +1.18% |
| 237 | 梵蒂冈城[x] | 欧洲 | 南欧 | 5.100000e+02 | 5.180000e+02 | NaN |
| 238 | 皮特凯恩群岛（英国） | 大洋洲 | 波利尼西亚 | NaN | NaN | NaN |

239行 × 6列

图2.14：由前述代码提取的数据框输出

从[图](https://example.com)中可以看出，前5名列表中的大多数国家都经历了正向的人口增长，除了……亚洲、美洲、大洋洲、欧洲和非洲等大陆区域也包含在数据中，连同联合国统计……

[OceanofPDF.com](https://oceanofpdf.com)

## 使用专用库和API访问数据

在本节中，我们将使用`pynytimes`库来访问著名作家斯蒂芬先生的书籍详情，例如书评、出版日期、书名、书籍摘要、作者姓名和ISBN。我们使用的API来自《纽约时报》。因此，您必须在此处注册（创建一个账户）[https://developer.nytimes.com/get-started](https://developer.nytimes.com/get-started)，并按照前述链接中的说明点击新建应用（在右上角）。您可以为应用命名任何名称，但最好命名为与书评或影评相关的内容。您创建的应用负责生成您的API密钥，您绝不能与他人分享。话虽如此，让我们查看代码并提取一些书评。

```
!pip install pynytimes
```

首先安装`pynytimes`库，以使用API提取相关数据。

```
from pynytimes import NYTAPI
nyt = NYTAPI("YOUR API KEY", parse_dates=True)
# 按作者（名和姓）获取评论
reviews = nyt.book_reviews(author="Stephen King")
```

## 代码说明：

该代码根据`pynytimes`库的文档使用，以提取作者的书籍详情。您也可以提取文章搜索、影评、头条新闻、最多浏览的文章和分享内容。结果如下所示，以字典列表的形式呈现，其中每个字典包含所有……

```
[{'url': 'http://www.nytimes.com/2011/11/13/books/review/11-22-63-by-stephen-king-book-review.html', 'publication_dt': datetime.date(2011, 11, 13), 'byline': 'ERROL MORRIS', 'book_title': '11/22/63', 'book_author': 'Stephen King', 'summary': 'Stephen King's time traveler tries to undo some painful history.', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9780307951434', '9780606351461', '9781442344280', '9781442344303', '9781442391635', '9781444727326', '9781451627282', '9781451627299', '9781451627305', '9781451651645', '9781501120602', '9781594135590']}, {'url': 'http://www.nytimes.com/2011/10/31/books/stephen-kings-11-23-63-review.html', 'publication_dt': datetime.date(2011, 10, 31), 'byline': 'JANET MASLIN', 'book_title': '11/22/63', 'book_author': 'Stephen King', 'summary': 'Stephen King's latest novel, "11/22/63," tells of a schoolteacher who travels back to 1958 to alter history, and falls in love as well.', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9780307951434', '9780606351461', '9781442344280', '9781442344303', '9781442391635', '9781444727326', '9781451627282', '9781451627299', '9781451627305', '9781451651645', '9781501120602', '9781594135590']}, {'url': 'http://www.nytimes.com/2004/01/04/books/the-quest-for-the-north-central-positronics.html', 'publication_dt': datetime.date(2004, 1, 4), 'byline': "ANDREW O'HEHIR", 'book_title': 'Wolves of the Calla', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9781884841137']}, {'url': 'http://www.nytimes.com/1993/10/24/books/in-short-fiction-284093.html', 'publication_dt': datetime.date(1993, 10, 24), 'byline': 'RICHARD E. NICHOLLS', 'book_title': 'Nightmares and Dreamscapes', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9781451627305']}, {'url': 'http://www.nytimes.com/2001/11/04/books/in-brief-fiction-poetry-851302.html', 'publication_dt': datetime.date(2001, 11, 4), 'byline': 'MARY ELIZABETH WILLIAMS', 'book_title': 'Black House', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9780375504396']}, {'url': 'http://www.nytimes.com/1990/05/13/books/armageddon-complete-and-uncut.html', 'publication_dt': datetime.date(1990, 5, 13), 'byline': 'ROBERT KIELY', 'book_title': 'The Stand', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9781884848083']}, {'url': 'http://www.nytimes.com/1990/09/02/books/scared-but-safe.html', 'publication_dt': datetime.date(1990, 9, 2), 'byline': 'ANDY SOLOMON', 'book_title': 'Four Past Midnight', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9780671691172']}, {'url': 'http://www.nytimes.com/1991/10/20/books/2-defending-stephen-king-075091.html', 'publication_dt': datetime.date(1991, 10, 20), 'byline': '', 'book_title': 'Needful Things', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9780385199576']}]
```

图2.15：斯蒂芬·金所著书籍的详情

例如，列表中的以下字典包含书名《Nightmares and Dreamscapes》以及其他出版日期、ISBN号、署名和评论的详情。然而，该链接位于付费墙之后，因此任何感兴趣的人都可以付费订阅并阅读评论。

```
{'url': 'http://www.nytimes.com/1993/10/24/books/in-short-fiction-284093.html', 'publication_dt': datetime.date(1993, 10, 24), 'byline': 'RICHARD E. NICHOLLS', 'book_title': 'Nightmares and Dreamscapes', 'book_author': 'Stephen King', 'summary': '', 'uuid': '00000000-0000-0000-0000-000000000000', 'uri': 'nyt://book/00000000-0000-0000-0000-000000000000', 'isbn13': ['9781441615299']}
```

## 访问股票市场数据

此程序用于抓取苹果公司在2020年1月1日至2020年12月31日期间的股票市场数据。为此，需要安装`yfinance`库。这是一个开源工具，使用雅虎公开可用的API进行研究和教育……

```
!pip install yfinance
import yfinance as yf
# 定义股票代码和日期范围
symbol = "AAPL"
start_date = "2020-01-01"
end_date = "2020-12-31"
# 获取历史股票数据
stock_data = yf.download(symbol, start=start_date, end=end_date)
# 显示股票数据
stock_data
```

## 使用API提取空气质量指数数据

在本节中，我们将提取全球各大首都城市的空气质量指数（AQI）数据。网站[https://aqicn.org/api/](https://aqicn.org/api/)用于获取API。代码首先导入`requests`库，以便向网站发起HTML请求。需要访问WAQI API以获取每个用户的唯一API密钥。WAQI API是一个免费的API，提供全球城市的空气质量数据。

接下来，代码定义了一个全球城市列表，用于获取AQI。最后，代码遍历城市列表并获取每个城市的AQI数据。代码首先为每个城市构建一个API URL。API URL包含城市名称和API。然后，代码向API URL发起`requests.get()`请求。`requests.get()`方法返回一个Response对象，其中包含来自API的响应。

代码随后解析响应对象以获取AQI数据。AQI数据存储在data中。如果data字典中的status键等于ok，则代码打印每个城市的AQI。否则，代码打印一个错误。

```python
import requests
#https://aqicn.org/api/
#https://aqicn.org/data-platform/token/
# Replace ‘YOUR_API_KEY’ with the API key you received from the WAQI API website
api_key = “YOUR_API_KEY”
# List of cities to fetch AQI data for
cities = [‘New York’, ‘Los Angeles’, ‘London’, ‘Tokyo’, ‘Beijing’, “Paris”, “Berlin”, “Stockholm”, “Warsaw”, “Sofia”, “New Delhi”, “Dhaka”, “Bangkok”]
# Fetch AQI data for each city and display the result
for city in cities:
    api_url = f"https://api.waqi.info/feed/{city}/?token={api_key}"
    response = requests.get(api_url)
    data = response.json()
    if data['status'] == 'ok':
        aqi = data['data']['aqi']
        print(f"Air Quality Index for {city}: {aqi}")
    else:
        print(f"Error fetching data for {city}: {data['status']}")
```

```
Air Quality Index for New York: 21
Air Quality Index for Los Angeles: 66
Air Quality Index for London: 42
Air Quality Index for Tokyo: 22
Air Quality Index for Beijing: 53
Air Quality Index for Paris: 61
Air Quality Index for Berlin: 43
Air Quality Index for Stockholm: 22
Air Quality Index for Warsaw: 74
Air Quality Index for Sofia: 27
Air Quality Index for New Delhi: 134
Air Quality Index for Dhaka: 144
Air Quality Index for Bangkok: 65
```

图2.17：主要国家首都城市的空气质量指数

## 确保数据质量

确保数据质量是确保数据准确、完整和的过程。它将帮助用户了解数据是否适合后续阶段的分析和建模目的。这涉及数据验证、清洗和数据转换等步骤，具体说明如下：

## 数据验证与清洗

数据验证是确保获取的数据准确、完整且一致可用的过程。它需要检查数据中的错误、缺失值、重复项和其他问题。数据清洗有助于纠正或删除错误、处理缺失值、删除重复项以及解决数据集中的不一致性。为了在分析前提高数据质量，可以使用多种技术，包括数据剖析、异常值检测和数据。数据验证和验证是迭代过程，需要对收集的数据进行彻底分析和评估。

## 数据集成与转换

数据集成涉及将来自多个来源的数据组合成一个统一的数据集用于分析。数据转换是对数据集执行操作，使其准备好用于训练机器学习模型，例如，在需要时将数据类型从字符串更改为整数，进行归一化和标准化，以及清理数据以消除异常等。

## 结论

这标志着数据获取章节的结束，在本章中我们学习了可以使用API、调查和各种其他网站收集数据的各种来源。我们还学习了用于从网站提取数据的各种Python库，例如和等。还有其他工具，如`pandas.read_json()`，可用于从网站提取数据。我们探索了表格数据和基于文本的数据。我们已经从全球经济、人口、体育、奢侈品牌、书籍、股票和一些新闻文章等所有领域提取了数据。在下一章中，我们将深入探讨数据清洗和准备的概念，届时我们将探索pandas、numpy、pyjanitor、scipy等库，并使用它们来修复数据错误和不一致性，转换适合分析的数据等。我们将研究各种用例，以应用和构建我们的数据从脏版本。

## 关键词

本章的一些相关关键词如下：

数据获取、网络爬虫、python、BeautifulSoup、Requests、Selenium、Scrapy、LXML、XPATH、CSS选择器、JSON、CSV、API、MySQL

# 第3章

# 数据清洗与准备

## 引言

数据清洗和准备是在进入探索性数据分析阶段之前清洗和转换脏数据的过程。这是数据科学工作流程中最重要的步骤，它确保数据被清洗和准备好，以便在后续阶段进行分析和建模。本章将解释数据清洗和准备及其重要性。接下来，本章将介绍数据清洗的步骤，其中包括数据验证、处理缺失值、检测异常值等。在解释了数据清洗步骤之后，我们将深入探讨数据准备的数据转换主题，如标准化、归一化和一些特征工程技术。接下来，我们将理解数据可比性和数据一致性的主题。对于每个主题，我们将使用Python编程语言和相关库，如和等。我们将探索这些库并使用它们来解决用例，以识别现实生活中的问题并使用

## 结构

在本章中，我们将讨论以下主题：

- 数据清洗与准备简介
- 数据清洗与准备的重要性
- 识别和修复数据中的错误
- 数据验证
- 处理缺失值
- 处理不一致性和异常值
- 数据转换
- 创建新变量
- 标准化

## 归一化

特征工程技术

数据整合

拼接

合并

连接

数据清洗的额外库

数据可比性与数据一致性

## 数据清洗与准备简介

数据清洗与准备是数据分析过程中的基础步骤。原始数据大多包含错误、不一致、缺失值等问题，这些问题可能会影响分析的准确性。数据清洗旨在识别并修正这些错误，而数据准备则侧重于将数据转换为便于分析的格式。最终准备好的数据应当是准确、完整、一致且

## 数据清洗与准备的重要性

数据清洗与准备对于进行可靠且有意义的分析至关重要。低质量的数据可能导致有偏差或错误的结果，影响分析的整体完整性和有效性。清洗和准备数据有助于消除数据收集或存储过程中可能产生的错误、不一致性和异常值。它还包括处理缺失值，确保数据格式正确，并解决任何数据质量问题。

## 识别与修正数据中的错误

识别与修正数据中的错误是数据清洗过程中的关键步骤，它有助于通过消除重复或不正确的数据来提高数据集的质量。在接下来的子章节中，我们将探讨数据验证、处理缺失值以及处理异常值的技术。我们将研究识别和替换缺失值的技术，或者在必要时完全移除缺失值。我们还将研究各种异常值检测技术，并在数据集上进行实验。

## 数据验证

数据验证是检查原始数据是否存在错误、不一致、缺失值等。它涉及验证数据是否遵循某些规则、约束或预定义的标准。常用的数据验证技术包括范围检查、格式检查和一致性检查。例如，检查数值数据是否在预期范围内，或验证日期格式是否正确，或数据集中的数据类型是否正确（例如，字符串、浮点数、整数、布尔值等），或验证数据集中是否存在缺失值或重复行。这些是我们需要执行的一些数据验证测试，旨在识别数据集中的潜在错误，同时确保数据准确性。

## 处理缺失值

缺失值是现实世界数据集中的常见问题。处理缺失值对于防止有偏差或不完整的分析至关重要。有多种方法可以处理缺失值，例如删除法、插补法，或者也可以使用多重插补等高级技术。删除法涉及移除包含缺失值的行或列，而插补法则涉及根据数据中的模式来估计缺失值。方法的选择取决于缺失数据的性质和分析目标。为了检测和处理缺失值，我们可以使用以下一些技术。所使用的数据集是2008年至2022年的IPL比赛数据集。该数据集包含每场IPL比赛的详细信息，从场地、赛季、比赛编号、球队名称、掷硬币决定、获胜球队、分差、最佳球员等等。该数据框有950行和20列。以下代码用于演示。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
# Reading a CSV file into a Pandas DataFrame
data = pd.read_csv('IPL_Matches_2008_2022.csv')
# Checking the first few rows of the DataFrame
data.head()
```

| ID | City | Date | Season | MatchNumber | Team1 | Team2 | Venue | TossWinner | TossDecision | SuperOver | WinningTeam |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1312200 | Ahmedabad | 2022-05-29 | 2022 | Final | Rajasthan Royals | Gujarat Titans | Narendra Modi Stadium, Ahmedabad | Rajasthan Royals | bat | N | Gujarat Titans |
| 1 | 1312199 | Ahmedabad | 2022-05-27 | 2022 | Qualifier 2 | Royal Challengers Bangalore | Rajasthan Royals | Narendra Modi Stadium, Ahmedabad | Rajasthan Royals | field | N | Rajasthan Royals |
| 2 | 1312198 | Kolkata | 2022-05-25 | 2022 | Eliminator | Royal Challengers Bangalore | Lucknow Super Giants | Eden Gardens, Kolkata | Lucknow Super Giants | field | N | Royal Challengers Bangalore |
| 3 | 1312197 | Kolkata | 2022-05-24 | 2022 | Qualifier 1 | Rajasthan Royals | Gujarat Titans | Eden Gardens, Kolkata | Gujarat Titans | field | N | Gujarat Titans |
| 4 | 1304116 | Mumbai | 2022-05-22 | 2022 | 70 | Sunrisers Hyderabad | Punjab Kings | Wankhede Stadium, Mumbai | Sunrisers Hyderabad | bat | N | Punjab Kings |

图 3.1：数据框的前五行

接下来，我们使用以下代码检查缺失值的数量：

```python
# Check for missing values
print(data.isnull().sum())
```

`.isnull()` 是一个函数，它返回 True/False，表示是否存在空值，而 `sum()` 返回 True 值的总数。

```
ID 0
City 51
Date 0
Season 0
MatchNumber 0
Team1 0
Team2 0
Venue 0
TossWinner 0
TossDecision 0
SuperOver 4
WinningTeam 4
WonBy 0
Margin 18
method 931
Player_of_Match 4
Team1Players 0
Team2Players 0
Umpire1 0
Umpire2 0
dtype: int64
```

图 3.2：每个变量的缺失值数量（method 变量的缺失值最多）

我们现在将对 Margin 变量的缺失值进行插补。我们可以使用均值或中位数进行插补。当分布均匀（不太偏斜）或没有异常值时，使用均值。对于分布偏斜的情况，则使用中位数。

我们将使用直方图检查 Margin 的偏度。我们还将使用偏度函数检查偏度。

```python
sns.histplot(data['Margin'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_129_0.png)

图 3.3：Margin 变量的直方图

前面的直方图清楚地表明分布是右偏的，因为数据主要分布在左侧，尾部在右侧。

接下来，我们将使用偏度函数进行检查。

```python
skewness = data['Margin'].skew()
print("Skewness:", skewness)
Output:
```

Skewness: 2.6535823950532107

偏度的条件如下：

- 偏度 > 0：右偏分布
- 偏度 < 0：左偏分布
- 偏度接近 0：近似对称分布

偏度 > 0，所以是右偏分布，与直方图一致，因此我们将使用中位数进行插补。

现在让我们用中位数填充 Margin 变量的缺失值。代码如下：

```python
# Fill missing values with the median (Imputation)
data['Margin'].fillna(data['Margin'].median(), inplace=True) # Impute with median
data.head()
```

Margin 变量的缺失值已被中位数替换。`.fillna()` 函数用于执行此操作。

| ID | City | Date | Season | MatchNumber | Team1 | Team2 | Venue | TossWinner | TossDecision | SuperOver | WinningTeam | WonBy | Margin |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1312200 | Ahmedabad | 2022-05-29 | 2022 | Final | Rajasthan Royals | Gujarat Titans | Narendra Modi Stadium, Ahmedabad | Rajasthan Royals | bat | N | Gujarat Titans | Wickets | 7.0 |
| 1312199 | Ahmedabad | 2022-05-27 | 2022 | Qualifier 2 | Royal Challengers Bangalore | Rajasthan Royals | Narendra Modi Stadium, Ahmedabad | Rajasthan Royals | field | N | Rajasthan Royals | Wickets | 7.0 |
| 1312198 | Kolkata | 2022-05-25 | 2022 | Eliminator | Royal Challengers Bangalore | Lucknow Super Giants | Eden Gardens, Kolkata | Lucknow Super Giants | field | N | Royal Challengers Bangalore | Runs | 14.0 |
| 1312197 | Kolkata | 2022-05-24 | 2022 | Qualifier 1 | Rajasthan Royals | Gujarat Titans | Eden Gardens, Kolkata | Gujarat Titans | field | N | Gujarat Titans | Wickets | 7.0 |
| 1304116 | Mumbai | 2022-05-22 | 2022 | 70 | Sunrisers Hyderabad | Punjab Kings | Wankhede Stadium, Mumbai | Sunrisers Hyderabad | bat | N | Punjab Kings | Wickets | 5.0 |

图 3.4：Margin 变量中的缺失值已被替换

我们将删除 method 变量，因为它在950行中有931个条目缺失。我们不会处理其他变量，因为我们可能会丢失重要信息。

如果像 method 变量一样有大量缺失值，也可以删除所有行。

```python
# Drop missing values
data_drop = data.dropna(subset=['method'])
data_drop.head()
```

这可以使用 `.dropna()` 方法完成。它将删除所有至少有一个单元格缺失的行。

## 处理不一致性和异常值

数据录入错误、测量错误和系统缺陷是可能导致数据不一致或不正确的几个例子。通常，数值异常值是指偏离均值超过三个标准差的数据点。维护数据完整性需要识别和处理异常和差异。

可以采用数据剖析、数据可视化和统计方法等技术来检测不一致性和异常值。其中一种方法是视觉识别，即绘制数据图并简单地寻找与其他数据不同的数据点，例如，使用箱线图可以识别异常值。这里，箱线图用于查看数据从最小值到最大值的分布情况。它还提供了关于中位数（第50百分位数）、第25百分位数和第75百分位数的信息。

```python
# 使用箱线图进行异常值检测
# 绘制箱线图
sns.boxplot(data['Margin'])
```

这里，我们使用Seaborn库来绘制箱线图。本例中使用Margin变量在箱线图中展示并识别异常值。

![](img/047682dbefd0f3ef8657502a0801d589_133_0.png)

图3.6：显示IPL数据集中Margin值范围的箱线图

从图中可以看出，大多数Margin结果在0到40之间，其中40是最大值，0是最小值。75%的数据低于18（近似值），25%的数据低于5（近似值）。最大分差是140。如果我们进一步观察，会发现有从40到140的数值。大于120的数值是异常值，因为它们与最小到最大的范围不相关。

## 四分位距（IQR）技术

另一种常用于检测和处理异常值的技术是四分位距（IQR）技术。该技术通过将数据点与四分位数进行比较来识别异常值。IQR是分布的第75百分位数和第25百分位数之差。异常值通常定义为小于第25百分位数 - 1.5 * IQR或大于第75百分位数 + 1.5 * IQR的数据点。

```python
# 异常值检测
# IQR技术
# 绘制'Margin'列的分布图
plt.hist(data['Margin'])
plt.xlabel("Margin")
plt.ylabel("Frequency")
plt.title("Distribution of Margin Values")
plt.show()
# 使用四分位距（IQR）识别异常值
Q1 = data['Margin'].quantile(0.25)
Q3 = data['Margin'].quantile(0.75)
IQR = Q3 - Q1
# 将异常值定义为超出1.5 IQR范围的值
outliers = data[data['Margin'] < Q1 - 1.5 * IQR]
outliers = pd.concat([outliers, (data[data['Margin'] > Q3 + 1.5 * IQR])])
# 打印异常值
outliers
```

前面的代码使用第一四分位数和第三四分位数（第25百分位数和第75百分位数）计算四分位距。然后根据Q1-1.5*IQR和Q3+1.5*IQR的值计算异常值。这里Q1是第25百分位数，Q3是第75百分位数。我们还绘制了一个直方图，让我们了解数据的分布情况。大部分数据集中在0到60之间。异常值出现在120-140之后。

![](img/047682dbefd0f3ef8657502a0801d589_135_0.png)

图3.7：Margin变量的直方图

以下截图显示了数据框中Margin变量中检测到的异常值。它遵循上述Q1-1.5*IQR和Q3+1.5*IQR值的公式。

| 获胜队伍 | 获胜方式 | 分差 |
| :--- | :--- | :--- |
| 加尔各答骑士队 | 得分 | 54.0 |
| 旁遮普国王队 | 得分 | 54.0 |
| 古吉拉特泰坦队 | 得分 | 62.0 |
| 加尔各答骑士队 | 得分 | 52.0 |
| 金奈超级国王队 | 得分 | 91.0 |

图3.8：数据框中的异常值

## Z分数技术

一种称为z分数异常值检测技术的统计技术使用标准差来寻找异常值。z分数的计算方法是首先从每个数据点中减去均值，然后将结果除以标准差。z分数为三或以上通常被视为异常值。

```python
import numpy as np
# 计算z分数
z_scores = np.abs(data['Margin'] - data['Margin'].mean()) / data['Margin'].std()
# 将异常值定义为距离均值超过3个标准差的数据点
outliers = z_scores[z_scores > 3]
outliers
```

前面代码中的z分数技术使用了统计学中的(x-μ)/σ公式。这里，σ是标准差，μ是均值，x是数据点。以下截图显示了使用z分数技术检测到的异常值数据点集合。第一列是数据框的索引号，第二列给出了用于检测异常值的值>3的数字。

```
19	3.418054
80	3.186927
147	3.279378
166	3.002025
188	3.695407
242	4.666141
273	3.926534
329	5.960453
346	3.002025
364	3.695407
383	3.002025
388	5.868002
396	3.140701
453	5.590650
468	3.695407
544	3.510505
597	5.220846
604	3.186927
605	3.233152
629	3.186927
709	3.002025
713	4.342563
729	3.140701
826	3.741632
877	3.464279
887	3.464279
894	4.065210
949	5.683101
Name: Margin, dtype: float64
```

图3.9：使用z分数技术进行异常值检测

```python
data.iloc[list(outliers.index)]
```

使用前面的代码，我们将看到包含异常值索引的数据框。

| ID | City | Date | Season | MatchNumber | Team1 | Team2 | Venue | TossWinner | TossDecision | SuperOver | WinningTeam |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 19 | 1304101 | Navi Mumbai | 2022-05-08 | 2022 | 55 | Chennai Super Kings | Delhi Capitals | Dr DY Patil Sports Academy, Mumbai | Delhi Capitals | field | N | Chennai Super Kings |
| 80 | 1254106 | Sharjah | 2021-10-07 | 2021 | 54 | Kolkata Knight Riders | Rajasthan Royals | Sharjah Cricket Stadium | Rajasthan Royals | field | N | Kolkata Knight Riders |
| 147 | 1216524 | NaN | 2020-10-27 | 2020/21 | 47 | Sunrisers Hyderabad | Delhi Capitals | Dubai International Cricket Stadium | Delhi Capitals | field | N | Sunrisers Hyderabad |
| 166 | 1216540 | NaN | 2020-10-12 | 2020/21 | 28 | Royal Challengers Bangalore | Kolkata Knight Riders | Sharjah Cricket Stadium | Royal Challengers Bangalore | bat | N | Royal Challengers Bangalore |

图3.10：带有索引的异常值

还有其他异常值检测技术，如图基围栏法，它与IQR技术类似，但使用不同的阈值来定义异常值。图基围栏法将1.5*IQR定义为下限异常值，3*IQR定义为上限异常值。还有一些机器学习异常值检测方法，如孤立森林和局部异常因子。

## 数据转换

数据转换用于改变变量的尺度或分布，或将一种数据类型转换为另一种。这里，可以通过取对数来转换数值变量以减少偏度。分类变量可以转换为虚拟变量。在需要时，也可以创建新变量以方便使用。标准化和归一化技术也用于数据转换，将数据转换为适合处理的尺度。

## 创建新变量

创建新变量是为了更好地理解数据，并从现有变量中引入新的功能。它们有助于解决与数据分析和清理相关的问题。以下示例代码帮助我们理解新变量的创建。数据是一个保险数据集，包含年龄、性别、BMI、子女数量、吸烟者（是/否）、地区和费用等变量。

```python
# 将CSV文件读入Pandas DataFrame
data = pd.read_csv('insurance.csv')
# 检查DataFrame的前几行
data.head()
```

数据框看起来像以下截图：

| | age | sex | bmi | children | smoker | region | charges |
|---|---|---|---|---|---|---|---|
| 0 | 19 | female | 27.900 | 0 | yes | southwest | 16884.92400 |
| 1 | 18 | male | 33.770 | 1 | no | southeast | 1725.55230 |
| 2 | 28 | male | 33.000 | 3 | no | southeast | 4449.46200 |
| 3 | 33 | male | 22.705 | 0 | no | northwest | 21984.47061 |
| 4 | 32 | male | 28.880 | 0 | no | northwest | 3866.85520 |

## 图 3.11：保险数据框

假设我们想创建一个新列。

```python
# 将函数应用于某一列
data['new_charges'] = data['charges'].apply(lambda x: x * 2)
data['new_charges']
```

它通过使用数据框内的 lambda 函数对 charges 变量进行平方，并创建一个名为 new_charges 的新变量，然后使用 `.apply()` 函数来创建一个新列。

新的数据框包含了 new_charges 变量，如图 3.11 所示。

| | age | sex | bmi | children | smoker | region | charges | new_charges |
|---|---|---|---|---|---|---|---|---|
| 0 | 19 | female | 27.900 | 0 | yes | southwest | 16884.92400 | 33769.84800 |
| 1 | 18 | male | 33.770 | 1 | no | southeast | 1725.55230 | 3451.10460 |
| 2 | 28 | male | 33.000 | 3 | no | southeast | 4449.46200 | 8898.92400 |
| 3 | 33 | male | 22.705 | 0 | no | northwest | 21984.47061 | 43968.94122 |
| 4 | 32 | male | 28.880 | 0 | no | northwest | 3866.85520 | 7733.71040 |

## 图 3.12：创建 new_charges 变量后的数据框

我们也可以使用分箱技术将年龄分类到不同的类别中，例如青年、成年和老年。

```python
# 创建一个名为 'AgeGroup' 的新特征
data['AgeGroup'] = data['age'].apply(lambda x: 'Young' if x < 30 else 'Adult' if x < 50 else 'Senior')
```

新创建的数据框如下：

| | age | sex | bmi | children | smoker | region | charges | new_charges | AgeGroup |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 19 | female | 27.900 | 0 | yes | southwest | 16884.92400 | 33769.84800 | Young |
| 1 | 18 | male | 33.770 | 1 | no | southeast | 1725.55230 | 3451.10460 | Young |
| 2 | 28 | male | 33.000 | 3 | no | southeast | 4449.46200 | 8898.92400 | Young |
| 3 | 33 | male | 22.705 | 0 | no | northwest | 21984.47061 | 43968.94122 | Adult |
| 4 | 32 | male | 28.880 | 0 | no | northwest | 3866.85520 | 7733.71040 | Adult |

## 图 3.13：创建 AgeGroup 变量后的数据框

有一种技术叫做独热编码，它应用于分类变量，将其转换为虚拟变量。每个类别都有其虚拟变量，例如，如果我们想表示“黑发”，那么黑发为 1，非黑发为 0。这些数字只是用于识别类别的标签，它们没有像 1 到 5 星评价那样的序数关系，对于 5 星评价，我们会写积极的词语，而对于 1 星评价，我们会使用不那么积极的词语。

它主要用于机器学习建模，因为它们不是数值变量，无法找到任何数学关系。通过这种方式，可以识别分类变量在行中是存在还是不存在。

```python
# 对 'Smoker' 列进行独热编码
data = pd.get_dummies(data, columns=['smoker'], dtype=int)
```

`.get_dummies()` 函数用于转换为虚拟变量。

| | age | sex | bmi | children | region | charges | new_charges | AgeGroup | smoker_no | smoker_yes |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 19 | female | 27.900 | 0 | southwest | 16884.92400 | 33769.84800 | Young | 0 | 1 |
| 1 | 18 | male | 33.770 | 1 | southeast | 1725.55230 | 3451.10460 | Young | 1 | 0 |
| 2 | 28 | male | 33.000 | 3 | southeast | 4449.46200 | 8898.92400 | Young | 1 | 0 |
| 3 | 33 | male | 22.705 | 0 | northwest | 21984.47061 | 43968.94122 | Adult | 1 | 0 |
| 4 | 32 | male | 28.880 | 0 | northwest | 3866.85520 | 7733.71040 | Adult | 1 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 1333 | 50 | male | 30.970 | 3 | northwest | 10600.54830 | 21201.09660 | Senior | 1 | 0 |
| 1334 | 18 | female | 31.920 | 0 | northeast | 2205.98080 | 4411.96160 | Young | 1 | 0 |
| 1335 | 18 | female | 36.850 | 0 | southeast | 1629.83350 | 3259.66700 | Young | 1 | 0 |
| 1336 | 21 | female | 25.800 | 0 | southwest | 2007.94500 | 4015.89000 | Young | 1 | 0 |
| 1337 | 61 | female | 29.070 | 0 | northwest | 29141.36030 | 58282.72060 | Senior | 0 | 1 |

1338 行 × 10 列

## 图 3.14：smoker 变量的虚拟变量表示

smoker 变量是一个分类变量，其布尔表示为 Yes 或 No，因此前面的输出数据框清楚地显示了新变量 smoker_yes 和 smoker_no，在个人是吸烟者的地方为 1，在个人是非吸烟者的地方为 0。

## 标准化

标准化是一种数据转换技术，将原始数据转换为均值为 0、标准差为 1 的数据。这是通过从数据点中减去数据的均值，然后除以标准差来实现的。当数据遵循正分布时，该技术很有用。以下代码演示了这一概念。标准化是在 age 变量上进行的。

```python
# 标准化序列
s_standardized = (data['age'] - data['age'].mean()) / data['age'].std()
print(s_standardized)
```

标准化后的数据格式如下：

```
0         -1.438227
1         -1.509401
2         -0.797655
3         -0.441782
4         -0.512957
          ...
1333       0.768185
1334      -1.509401
1335      -1.509401
1336      -1.295877
1337       1.551106
Name: age, Length: 1338, dtype: float64
```

## 图 3.15：数据框中 age 变量的标准化

## 归一化

归一化将数据缩放到固定范围（通常为 0 到 1）。它通过减去数据的最小值，然后除以范围来实现。当数据不包含异常值时，归一化更易于处理，因为异常值可能会使缩放值产生偏差。公式为 (x-xmin)/(xmax-xmin)，其中 xmax 和 xmin 是数据集的最大值和最小值。以下代码对 age 变量进行归一化。

```python
# 归一化序列
s_normalized = (data['age'] - data['age'].min()) / (data['age'].max() - data['age'].min())
print(s_normalized)
```

age 变量的归一化 pandas 序列。

```
0         0.021739
1         0.000000
2         0.217391
3         0.326087
4         0.304348
          ...
1333      0.695652
1334      0.000000
1335      0.000000
1336      0.065217
1337      0.934783
Name: age, Length: 1338, dtype: float64
```

## 图 3.16：归一化后的数据

## 标准化与归一化

数据分布通过将均值设为 0、标准差设为 1 来改变。当你知道分布是正态分布时，标准化很有用。然而，这并非总是强制性的。此外，与归一化不同，标准化没有边界范围，因此不受异常值的影响。

相比之下，归一化将数据的范围移动，使其位于 0 和 1 或 -1 和 1 之间。在这种情况下，数据的分布是未知的。由于范围限制（如 [0,1] 或 [-1,+1]），异常值会影响它。

## 特征工程技术

有一些特征工程技术，如对数变换、平方根变换和多项式变换。这些技术的详细解释如下：

## 对数变换

对数变换用于处理偏斜数据。它有助于处理大值、减少偏斜度，并将数据转换为更接近正态或高斯分布。以下代码显示数据框中的 charges 变量是右偏的，即大多数数据集中在左侧，因此需要进行对数变换。

```python
import numpy as np
import matplotlib.pyplot as plt

# 执行对数变换
data_log = np.log(data['charges'])

# 定义一个绘图网格
fig, axs = plt.subplots(nrows=1, ncols=2)

# 创建直方图
axs[0].hist(data['charges'], edgecolor='black')
axs[1].hist(data_log, edgecolor='black')

# 为每个直方图添加标题
axs[0].set_title('原始数据')
axs[1].set_title('对数变换后的数据')

# 显示绘图
plt.show()
```

`np.log()` 函数用于执行对数变换。然后使用 matplotlib 的 pyplot 模块中的 `subplots()` 函数设置一个绘图网格（1 行 2 列）。此函数返回一个 Figure 对象和一个包含创建的子图 Axes 实例的 Numpy 数组，分别存储在 fig 和 axs 中。使用 Axes 实例的 hist 函数创建原始数据和对数变换后数据的直方图。`edgecolor` 参数设置为 'black'，以便更好地可视化单个条形。然后使用 Axes 实例的 `set_title` 函数为直方图添加标题。

以下是显示原始数据和对数变换后数据的一组绘图。

## 平方根变换

平方根变换是一种用于减少数据偏度的数据转换方法。当数据略微向右偏斜时，特别适用此方法。

平方根变换涉及对数据集中的每个数据点取平方根。这有助于减少方差，使数据更接近正态分布。以下代码展示了平方根变换操作。

```python
import numpy as np
import matplotlib.pyplot as plt
# Perform the square root transformation
data_sqrt = np.sqrt(data['charges'])
# Define a grid of plots
fig, axs = plt.subplots(nrows=1, ncols=2)
# Create histograms
axs[0].hist(data['charges'], edgecolor='black')
axs[1].hist(data_sqrt, edgecolor='black')
# Add a title to each histogram
axs[0].set_title('Original Data')
axs[1].set_title('Square Root Transformed Data')
# Display the plots
plt.show()
```

上述代码结构与对数变换代码相同。一些变量名和 `np.sqrt()` 函数名有所不同。

原始数据是右偏的，平方根变换后的数据也呈中度右偏，但已接近正态分布。由于原始数据是右偏而非左偏，其效果不如对数变换版本。不过，为了理解概念，使用现有数据并调用 `.sqrt()` 函数是可行的。

通常，如果进行比较，对数变换的效果优于平方根变换。对数变换能比平方根变换更好地压缩高值。然而，平方根变换仅适用于值 >=0 的情况，而对数变换在值 = 0 时无法使用。

## 数据集成

数据集成是将来自不同来源的数据组合起来，以获得数据集的综合视图。这在数据分析中通常是必要的，因为它有助于处理完整的数据集。使用 pandas 进行数据集成时，会用到诸如合并和连接等多种操作。

## 连接

pandas 中的 `concat` 函数用于将一个数据框的行连接到另一个数据框的末尾，从而返回一个新对象。如果任一数据框中存在缺失的列或行，则这些单元格将被 NaN 替换。

以下代码解释了两个数据框连接的概念。这里，每个数据框有 3 行，并且也定义了索引。

```python
import pandas as pd
df1 = pd.DataFrame({'Column1': ['A0', 'A1', 'A2'],
                    'Column2': ['B0', 'B1', 'B2'],
                    'Column3': ['C0', 'C1', 'C2'],
                    'Column4': ['D0', 'D1', 'D2']},
                   index=[0, 1, 2])
df2 = pd.DataFrame({'Column1': ['A3', 'A4', 'A5'],
                    'Column2': ['B3', 'B4', 'B5'],
                    'Column3': ['C3', 'C4', 'C5'],
                    'Column4': ['D3', 'D4', 'D5']},
                   index=[3, 4, 5])
result = pd.concat([df1, df2])
result
```

结果数据框显示第二个数据框被放置在第一个数据框下方。

| | Column1 | Column2 | Column3 | Column4 |
|---|---|---|---|---|
| 0 | A0 | B0 | C0 | D0 |
| 1 | A1 | B1 | C1 | D1 |
| 2 | A2 | B2 | C2 | D2 |
| 3 | A3 | B3 | C3 | D3 |
| 4 | A4 | B4 | C4 | D4 |
| 5 | A5 | B5 | C5 | D5 |

第二个连接代码展示了其中一个数据框中缺失列的情况。

```python
df1 = pd.DataFrame({'Column1': ['A0', 'A1', 'A2'],
                    'Column2': ['B0', 'B1', 'B2'],
                    'Column3': ['D0', 'D1', 'D2']},
                   index=[0, 1, 2])
df2 = pd.DataFrame({'Column1': ['A3', 'A4', 'A5'],
                    'Column2': ['B3', 'B4', 'B5'],
                    'Column4': ['C3', 'C4', 'C5'],
                    'Column3': ['D3', 'D4', 'D5']},
                   index=[3, 4, 5])
result = pd.concat([df1, df2])
result
```

结果数据框的前 3 行在第 4 列中包含 NaN 值。

| | Column1 | Column2 | Column3 | Column4 |
|---|---|---|---|---|
| 0 | A0 | B0 | D0 | NaN |
| 1 | A1 | B1 | D1 | NaN |
| 2 | A2 | B2 | D2 | NaN |
| 3 | A3 | B3 | D3 | C3 |
| 4 | A4 | B4 | D4 | C4 |
| 5 | A5 | B5 | D5 | C5 |

`concat` 函数也可用于沿列轴连接数据框。

```python
df3 = pd.DataFrame({'Column4': ['C0', 'C1', 'C2'],
                    'Column3': ['D0', 'D1', 'D2']},
                   index=[0, 1, 2])
# Concatenating the data frames along the column axis
result = pd.concat([df1, df3], axis=1)
result
```

结果连接数据框是基于并排追加列创建的。参数 `axis = 1` 用于实现此目的。

| | Column1 | Column2 | Column3 | Column4 | Column3 |
|---|---|---|---|---|---|
| 0 | A0 | B0 | D0 | C0 | D0 |
| 1 | A1 | B1 | D1 | C1 | D1 |
| 2 | A2 | B2 | D2 | C2 | D2 |

## 合并

pandas 中的合并操作通过使用一个或多个键连接行，将数据框组合成一个数据框。它类似于 SQL 中的 JOIN 操作。

以下代码解释了合并函数。

```python
# Creating the first DataFrame
df1 = pd.DataFrame({
    'Employee': ['Tom', 'Ben', 'Tom', 'Suzy'],
    'Department': ['IT', 'Marketing', 'IT', 'R&D']
})

# Creating the second DataFrame
df2 = pd.DataFrame({
    'Employee': ['Tom', 'Suzy'],
    'Salary': [8000, 10000]
})

merged_df = pd.merge(df1, df2, on='Employee')
merged_df
```

此代码有两个数据框 `df1` 和 `df2`，其中 `df1` 包含员工姓名和部门，`df2` 包含员工姓名和薪水。合并操作用于在 Employee 列上组合两个数据框，就像我们在 SQL 中使用 JOIN 一样。

结果数据框如下：

| | Employee | Department | Salary |
|---|---|---|---|
| 0 | Tom | IT | 8000 |
| 1 | Tom | IT | 8000 |
| 2 | Suzy | R&D | 10000 |

下一个合并操作是 pandas 的左连接操作。这里，我们像之前一样合并 `df1` 和 `df2`，但只考虑 `df1` 的所有行以及 `df1` 和 `df2` 之间的公共行。

```python
merged_df = pd.merge(df1, df2, on='Employee', how='left')
merged_df
```

上述代码与之前相同，但添加了 `how='left'` 参数，该参数考虑左侧数据框的所有行。如果我们使用 `how='right'`，则会考虑右侧数据框的所有行。

| | Employee | Department | Salary |
|---|---|---|---|
| 0 | Tom | IT | 8000.0 |
| 1 | Ben | Marketing | NaN |
| 2 | Tom | IT | 8000.0 |
| 3 | Suzy | R&D | 10000.0 |

## 连接

`.join()` 函数用于基于索引组合数据框。它与前面提到的 `.merge()` 函数非常相似，但它使用索引而不是 `.merge()` 函数中的列来连接数据框。它执行左连接，如上所述，如果某些行没有匹配项，则结果为 NaN。

```python
left = pd.DataFrame({'A': ['A0', 'A1', 'A2']}, index=['x', 'y', 'z'])
right = pd.DataFrame({'B': ['B0', 'B1', 'B2']}, index=['x', 'a', 'b'])
joined = left.join(right)
joined
```

上述代码使用了 `.join()` 函数，数据框 `left` 和 `right` 基于索引进行连接。

| | A | B |
|---|---|---|
| x | A0 | B0 |
| y | A1 | NaN |
| z | A2 | NaN |

## 数据清洗的额外库

数据清洗和准备过程通常由传统的 Python 库（如 pandas、numpy 等）完成，但也存在其他库，例如 polars，它们是前者的优秀替代品。因此，让我们简要讨论其中一些。

## Pyjanitor

Pyjanitor 是一个开源的 Python 库，构建于 R 语言的 Janitor 包之上。它借助链式方法执行数据清洗过程，包括移除、重命名、删除列、处理缺失值等操作。这与 R 语言中使用的管道操作符非常相似。以下链接精彩地展示了 Pyjanitor 包的使用方法。

https://www.analyticsvidhya.com/blog/2022/04/a-complete-guide-to-pyjanitor-for-data-cleaning/

## Ftfy

ftfy 库的名称意为“为你修复文本”，它有助于解决与 Unicode 编码和解码相关的问题。这在 .xlsx 或 .csv 文件中非常常见，其中一些文本会被转换为无关内容。此时，如果对这些文本使用 ftfy 库，就能获得干净的文本，从而进行分析。以下链接展示了该库的使用方法。

https://pypi.org/project/ftfy/

## Polars

Polars 是 pandas 的替代库，用于比传统 pandas 库更快地处理数据。与 pandas 不同，Polars 不为数据框使用索引，它支持比 pandas 更多的并行操作。此外，Polars 支持惰性求值，通过检查查询并进行优化来帮助高效利用内存。相比之下，pandas 使用急切求值技术，它在不检查或优化查询的情况下进行求值，从而增加了内存使用。以下链接对 Polars 和 pandas 的比较进行了更详细的解释：

https://towardsdatascience.com/pandas-vs-polars-a-syntax-and-speed-comparison-5aa54e27497e

## 确保数据一致性和可比性

在多个访问点或实例中保持统一且准确的数据可被视为一致的数据。这可能涉及处理格式变化、重复数据和缺失值。一致的信息能提高准确性和可用性，对于做出明智决策可能至关重要。

另一方面，数据可比性的目标是确保使用不同方法或来源收集的数据能够进行有意义的比较。这通常涉及标准化数据格式、大小和单位，以及纠正可能因不同元数据或数据收集方法而产生的任何差异。

## 数据一致性

数据一致性确保没有冲突或矛盾的信息，并且数据准确可靠。一致性检查通过比较来自不同数据集或同一数据集的数据来发现差异并加以修正。这可能涉及交叉验证数据、确认变量之间的关系以及识别数据中的任何不一致之处。

数据一致性检查可以使用数据剖析、数据可视化和统计分析等方法进行。数据剖析通过提供数据的摘要统计和描述性信息，提供对数据特性的更深入了解。数据可视化技术（如散点图和箱线图）可用于定位潜在的差异或异常值。相关性分析或假设检验等统计分析技术可以进一步验证数据的相关性和一致性。

## 数据可比性

数据可比性是指比较和分析来自不同来源或不同时期数据的能力。实现数据可比性需要对齐数据格式、解决数据定义或单位上的差异，以及协调不同数据集中的变量。

标准化和归一化对于实现数据可比性至关重要。如果使用相似的格式、命名规则和数据类型，数据集可以轻松地进行组合和比较。此外，解决测量不一致或考虑通货膨胀有助于确保数据在时间上具有可比性。

## 结论

在本章中，我们探讨了为分析而清洗和准备数据的过程。数据清洗和准备是数据分析工作流程中的关键步骤，因为它们确保数据准确、一致且适合分析。我们讨论了与数据清洗和准备相关的各种技术和概念，包括识别和修复错误、转换数据、数据归一化、数据集成以及确保数据一致性和可比性。

数据清洗涉及识别和解决数据集中的错误、不一致性和缺失值。我们讨论了处理缺失数据、处理异常值以及处理不一致数据等技术。通过应用这些技术，我们可以提高数据质量，并降低分析结果出现偏差或错误的风险。

数据准备涉及将数据转换为适合分析的格式。我们讨论了数据格式化和标准化、数据集成和合并以及数据转换和特征工程等技术。这些技术有助于协调数据、解决数据集之间的差异，并基于领域知识或数据洞察创建新变量。

数据归一化是数据准备中的一个重要步骤，尤其是在处理具有不同尺度或测量单位的变量时。我们讨论了归一化技术，如最小-最大缩放和 z 分数，它们将变量转换到共同尺度，便于进行公平比较。

在处理多个数据集或在不同时间点收集的数据时，确保数据一致性和可比性至关重要。我们讨论了标准化、数据剖析和统计分析等技术，以确保数据在不同来源或时期之间保持一致、可比和可靠。

在本章中，我们提供了代码示例，并讨论了使用 NumPy、Pandas 等流行库进行数据清洗和准备任务，还简要介绍了 Pyjanitor 和 Ftfy 库。这些库提供了强大的函数和方法，能够高效地处理数据清洗和准备的各个方面。

通过投入时间和精力清洗和准备数据，我们可以确保后续分析基于准确、一致和可靠的数据。这提高了分析结果的质量和完整性，并能够基于可信的洞察做出明智的决策。

在下一章中，我们将深入探讨探索性数据分析技术，这有助于我们更深入地理解数据、识别模式并发现有意义的洞察。

## 第四章

## 探索性数据分析

## 引言

探索性数据分析是数据分析过程中最重要的一步。它涉及在进行更深入的分析或构建预测模型之前，调查和理解数据集中的模式和关系。EDA 帮助分析师获得洞察、发现数据质量问题，并选择最佳的数据准备方案。本章将解释 EDA 及其在数据科学中进行的过程，包括各种数据分析探索方法，如描述性统计、数据分布分析、相关性分析、降维、一些可视化技术、时间序列分析、一些自动 EDA 工具（如 pandas profiling 和 d-tale），以及一些实际用例。然而，可视化和时间序列的主题也将在单独的章节中详细讨论。

## 结构

在本章中，我们将讨论以下主题：

- 探索性数据分析简介
- EDA 的重要性
- 完整的 EDA 流程
- 用于探索的数据分析方法
- 描述性统计
- 数据分布分析
- 相关性分析
- 降维
- 用于探索数据的可视化
- 单变量可视化
- 双变量可视化
- 多变量可视化
- 识别模式和趋势
- 聚类分析
- 自动 EDA 工具（pandas profiling 和 d-tale）
- 案例研究

## 探索性数据分析（EDA）简介

探索性数据分析是一种总结数据重要特性、揭示潜在模式并识别异常值或异常情况的方法。它涉及使用图表、图形和统计度量来可视化数据，以揭示有意义的信息。

## EDA 的重要性

EDA 通过识别缺陷并在整个数据分析过程中做出明智且智能的决策来理解数据。它识别缺失值、异常值和其他异常情况，并进行特征选择和工程，为高级统计分析奠定坚实的基础。

## 整个 EDA 流程

EDA 流程通常包括以下步骤：

- 数据收集：从各种来源（如网络爬虫、数据库、访问 API、调查等）收集相关数据集。
- 数据清理：通过处理缺失值、异常值、异常情况、删除重复项等来预处理数据。
- 数据探索：使用描述性统计、可视化、相关性分析和其他分析技术从数据中获取相关见解。
- 假设生成：根据初步发现和观察到的模式制定假设。
- 总结与见解：总结从 EDA 流程中得出的关键发现和见解。

## 用于探索的数据分析方法

用于探索的数据分析方法包括描述性统计、数据分布分析、相关性分析和降维。各个主题将结合代码进行解释。

## 描述性统计

描述性统计是数据分析和机器学习建模的基础模块。它有助于使用相关的 Python 库来总结数据。可以使用 Pandas 库将其应用于各种数据集和变量。计算数据的集中趋势（均值、中位数、众数）和数据的变异性（方差和标准差）。

为了演示描述性统计的概念，我们使用从 [https://www.kaggle.com/datasets/joebeachcapital/qs-world-university-rankings-2024](https://www.kaggle.com/datasets/joebeachcapital/qs-world-university-rankings-2024) 检索的 QS 世界大学排名 2024 数据。

```python
import pandas as pd
df = pd.read_csv('2024 QS World University Rankings 1.1 (For qs.com).csv')
df.head()
```

| 2024 RANK | 2023 RANK | Institution Name | Country Code | Country | SIZE | FOCUS | RES. | AGE | STATUS | ... | International Faculty Rank | International Students Score | International Students Rank | International Research Network |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Massachusetts Institute of Technology (MIT) | US | United States | M | CO | VH | 5 | B | ... | 56 | 88.2 | 128 | |
| 2 | 2 | University of Cambridge | UK | United Kingdom | L | FC | VH | 5 | A | ... | 64 | 95.8 | 85 | |
| 3 | 4 | University of Oxford | UK | United Kingdom | L | FC | VH | 5 | A | ... | 110 | 98.2 | 60 | |
| 4 | 5 | Harvard University | US | United States | L | FC | VH | 5 | B | ... | 210 | 66.8 | 223 | |

图 4.1：数据框的前 5 行

```python
df = df.drop(index=0)
df.info()
```

第一行被删除，因为它重复了。

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1497 entries, 1 to 1497
Data columns (total 29 columns):
 #   Column                    Non-Null Count  Dtype 
---  ------                    --------------  ----- 
 0   2024 RANK                 1497 non-null   object
 1   2023 RANK                 1415 non-null   object
 2   Institution Name          1497 non-null   object
 3   Country Code              1497 non-null   object
 4   Country                   1497 non-null   object
 5   SIZE                      1474 non-null   object
 6   FOCUS                     1496 non-null   object
 7   RES.                      1410 non-null   object
 8   AGE                       1471 non-null   object
 9   STATUS                    1455 non-null   object
 10  Academic Reputation Score 1497 non-null   object
 11  Academic Reputation Rank  1497 non-null   object
 12  Employer Reputation Score 1496 non-null   object
 13  Employer Reputation Rank  1496 non-null   object
 14  Faculty Student Score     1473 non-null   object
 15  Faculty Student Rank      1473 non-null   object
 16  Citations per Faculty Score 1473 non-null object
 17  Citations per Faculty Rank 1473 non-null  object
 18  International Faculty Score 1371 non-null object
 19  International Faculty Rank 1371 non-null  object
 20  International Students Score 1417 non-null object
 21  International Students Rank 1417 non-null object
 22  International Research Network Score 1493 non-null object
 23  International Research Network Rank 1493 non-null object
 24  Employment Outcomes Score 1473 non-null   object
 25  Employment Outcomes Rank  1473 non-null   object
 26  Sustainability Score      1397 non-null   object
 27  Sustainability Rank       1397 non-null   object
 28  Overall SCORE             1497 non-null   object
dtypes: object(29)
memory usage: 339.3+ KB
```

图 4.2：所有属性的数据类型和总行数

前面的截图是 `df.info()` 的输出，它显示了所有变量的详细信息、它们的数据类型（大多数是 object 数据类型，我们将根据需要将其更改为 float 或 integer）、具有值的条目数量（也让我们了解缺失值的数量）。它还显示数据中有 29 列。

有几列具有数值，但它们都表示为 object，因此我们需要将其更改为 float 数据类型。object 数据类型意味着变量是字母数字。对于机器学习模型或任何分析目的，我们需要整数/浮点格式的数值数据和分类格式的分类数据，这些数据稍后可以使用独热编码转换为数值形式。通过将变量转换为各自的数据类型，数据分析和 ML 模型训练变得更容易。

```python
df['Sustainability Score'] = df['Sustainability Score'].astype(float)
```

`.describe()` 方法用于获取数据框中列的描述性统计信息。

```python
df['Sustainability Score'].describe()
```

描述性统计的结果如下。

```
count       1397.000000
mean          25.429349
std           31.014888
min            1.000000
25%            1.400000
50%            8.400000
75%           42.600000
max          100.000000
Name: Sustainability Score, dtype: float64
```

图 4.3：找到了可持续性得分变量的描述性统计

最高分是 100，但中位数位于 8.4。平均值为 25.42，最小值为 1。前 25%（第 75 百分位数）的数据得分超过 42.6。这表明大多数得分低于 42，只有少数大学具有良好的可持续性得分。

此外，描述性统计也可以使用以下代码计算：

```python
df['Sustainability Score'].mean()
df['Sustainability Score'].median()
df['Sustainability Score'].std()
df['Sustainability Score'].mode()
```

`.mode()` 对象通常用于查找类别的频率，即它们用于分类变量而不是数值变量。

## 数据分布分析

Python 中的数据分布分析是观察数据内的分布和关系。通常，使用 Pandas、Numpy 和 Seaborn 库来执行操作。使用直方图、KDE 图（核密度估计）、ECDF（经验累积分布函数）图、小提琴图、QQ 图（分位数-分位数图）、箱线图和地毯图等分布来详细研究数据。

# 直方图

直方图通过数值变量的分布来表示数据。我们使用 Seaborn 中的 `.histplot()` 对象来绘制。

```python
import seaborn as sns
sns.histplot(df['Sustainability Score '])
```

可持续性得分的直方图如下所示：

![](img/047682dbefd0f3ef8657502a0801d589_194_0.png)

图 4.4：可持续性得分的直方图分布

## 核密度估计图

核密度估计图用于通过连续概率分布曲线来表示数据。我们使用 `kdeplot()` 函数来创建该图。

```python
sns.kdeplot(df['Sustainability Score '])
```

![](img/047682dbefd0f3ef8657502a0801d589_196_0.png)

图 4.5：可持续性得分的核密度估计图

## 经验累积分布函数图

经验累积分布函数图表示数据集中低于每个唯一值的观测值的比例或计数。我们使用 `ecdfplot()` 函数来创建该图。观测值被直接可视化，即没有分箱或平滑参数。

```python
sns.ecdfplot(df['Sustainability Score '])
```

![](img/047682dbefd0f3ef8657502a0801d589_199_0.png)

图 4.6：可持续性得分的经验累积分布函数图

## Q-Q 图

Q-Q 图是一种概率图，通过绘制两个概率分布的分位数来比较它们。

```python
import scipy.stats as stats
import matplotlib.pyplot as plt
stats.probplot(df['Sustainability Score '], dist="norm", plot=plt)
plt.show()
```

这段代码展示了如何使用 `stats` 库和 `.probplot()` 函数，并采用正态分布。图示如下。

![](img/047682dbefd0f3ef8657502a0801d589_201_0.png)

图 4.7：可持续性得分的 Q-Q 图

## 相关性分析

相关性分析是探索性数据分析的重要组成部分，它用于确定两个变量或数据集之间是否存在关系，以及这种关系的强弱程度。理解变量之间的相关性对于理解数据集内部的固有模式和联系至关重要。例如，我们需要分析学生考试成绩与学习时间的相关性，或者学生考试成绩与课堂参与度（即学生提问并参与课程相关讨论）的相关性。

正相关意味着两个变量相互增加，相反，负相关则表示一个变量增加时，另一个变量减少。

https://www.kaggle.com/datasets/vikasukani/diabetes-data-set?select=diabetes-dataset.csv

接下来，我们以用于测试和解释的糖尿病数据集为例。代码如下。

```python
import pandas as pd
# 加载数据集
df = pd.read_csv('diabetes-dataset.csv')
df.head()
```

| | Pregnancies | Glucose | BloodPressure | SkinThickness | Insulin | BMI | DiabetesPedigreeFunction | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 2 | 138 | 62 | 35 | 0 | 33.6 | 0.127 | 47 | 1 |
| 1 | 0 | 84 | 82 | 31 | 125 | 38.2 | 0.233 | 23 | 0 |
| 2 | 0 | 145 | 0 | 0 | 0 | 44.2 | 0.630 | 31 | 1 |
| 3 | 0 | 135 | 68 | 42 | 250 | 42.3 | 0.365 | 24 | 1 |
| 4 | 1 | 139 | 62 | 41 | 480 | 40.7 | 0.536 | 21 | 0 |

图 4.8：糖尿病数据集的前 5 行，所有变量均为数值型

在该数据集中，所有变量都是数值型的（无论是整数还是浮点数），但 `Outcome` 变量是 1 或 0，表示如果为 1 则该人可能患有糖尿病，为 0 则表示可能不患有糖尿病。葡萄糖、血压、皮肤厚度、胰岛素等属性会影响患者患糖尿病的概率。这个数据集非常适合解释相关性分析的概念，因为所有这些属性以及后续的相关性数字可以帮助我们理解患者是否患有糖尿病。

我们首先检查数据集的数据类型，以识别是否存在任何不匹配的数据类型，例如，数值型但被识别为对象类型。

```python
print(df.dtypes)
```

```
Pregnancies                     int64
Glucose                         int64
BloodPressure                   int64
SkinThickness                   int64
Insulin                         int64
BMI                           float64
DiabetesPedigreeFunction      float64
Age                             int64
Outcome                         int64
dtype: object
```

图 4.9：数据集的数据类型被识别为数值型

Pandas 中有一个 `corr()` 方法用于计算排除 NA/空值后的成对相关性。该方法返回一个相关矩阵，这是一个显示变量之间相关系数的表格。表格中的每个单元格显示了两个变量之间的相关性。

```python
# 计算相关矩阵
corr_matrix = df.corr()
```

所有变量的相关矩阵如下图所示。

| | Pregnancies | Glucose | BloodPressure | SkinThickness | Insulin | BMI | DiabetesPedigreeFunction | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| Pregnancies | 1.000000 | 0.120405 | 0.149672 | -0.063375 | -0.076600 | 0.019475 | -0.025453 | 0.539457 | 0.224437 |
| Glucose | 0.120405 | 1.000000 | 0.138044 | 0.062368 | 0.320371 | 0.226864 | 0.123243 | 0.254496 | 0.458421 |
| BloodPressure | 0.149672 | 0.138044 | 1.000000 | 0.198800 | 0.087384 | 0.281545 | 0.051331 | 0.238375 | 0.075958 |
| SkinThickness | -0.063375 | 0.062368 | 0.198800 | 1.000000 | 0.448859 | 0.393760 | 0.178299 | -0.111034 | 0.076040 |
| Insulin | -0.076600 | 0.320371 | 0.087384 | 0.448859 | 1.000000 | 0.223012 | 0.192719 | -0.085879 | 0.120924 |
| BMI | 0.019475 | 0.226864 | 0.281545 | 0.393760 | 0.223012 | 1.000000 | 0.125719 | 0.038987 | 0.276726 |
| DiabetesPedigreeFunction | -0.025453 | 0.123243 | 0.051331 | 0.178299 | 0.192719 | 0.125719 | 1.000000 | 0.026569 | 0.155459 |
| Age | 0.539457 | 0.254496 | 0.238375 | -0.111034 | -0.085879 | 0.038987 | 0.026569 | 1.000000 | 0.236509 |
| Outcome | 0.224437 | 0.458421 | 0.075958 | 0.076040 | 0.120924 | 0.276726 | 0.155459 | 0.236509 | 1.000000 |

图 4.10：各列的成对相关性

相关性值介于 -1 和 1 之间。接近 1 的数字表示正相关，意味着两个变量同时增加（或减少）；如果数字更接近 -1，则表示两个变量呈负相关（一个增加，另一个减少）。如果数字为 0，则变量之间没有正相关或负相关，即不存在关系。

如果我们逐个单元格观察这些数字，较高的葡萄糖水平会导致糖尿病患者概率升高，相关系数为 0.4584。较高的胰岛素水平与较高的皮肤厚度成正比（相关系数为 0.4488）。随着年龄增长，皮肤厚度降低（相关系数为 -0.111）。

## 斯皮尔曼相关性

斯皮尔曼相关性不假设线性关系或正态分布，它基于每个变量的排序值而非原始数据。它主要用于计算有序变量的相关系数。

```python
# 计算斯皮尔曼相关矩阵
spearman_corr_matrix = df.corr(method='spearman')
print("\nSpearman Correlation Matrix: ")
spearman_corr_matrix
```

相关矩阵如下所示。

![](img/047682dbefd0f3ef8657502a0801d589_206_0.png)

图 4.11：各列的斯皮尔曼相关性

让我们使用 Seaborn 的热力图函数来查看相关矩阵。

```python
import seaborn as sns
f, ax = plt.subplots(figsize = (12,10))
sns.heatmap(df.corr(),
annot = True,
linecolor = 'r',
linewidths = .5,
fmt = '.1f',
ax = ax);
```

相关矩阵以热力图的形式表示，如下图所示。这些数字与我们之前使用的 `df.corr()` 函数的结果相同。

## 降维

降维是通过获取一组主变量来减少随机变量数量的过程。有时数据集具有大量特征，我们需要减少特征，以便移除不相关特征，同时保留特征中的大部分信息以供进一步分析。

降维分为特征选择和特征提取。

主成分分析（PCA）是一种常见的降维技术。它是一种统计技术，通过正交变换将数据集的n维数据转换为一组新的n维数据。它分析的数据中，观测值由许多相互关联的定量因变量描述。它从数据中提取重要信息，并将信息显示为一组正交变量。

让我们通过一些代码来理解PCA技术的工作原理。

```
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
```

这里使用了sklearn库，其中包含用于标准化特征的StandardScaler函数和用于执行PCA操作的PCA函数。

由于数据框已从之前的相关性分析中获得，接下来我们继续将目标变量（Outcome）从主数据框（df）中分离出来。

```
# 将特征与目标列（'Outcome'）分离
X = df.drop('Outcome', axis=1)
y = df['Outcome']
```

这样我们就有了一个单独的变量y，它是输出属性。

接下来，我们继续对特征进行标准化，因为PCA会受到特征尺度的影响。我们将特征标准化为均值为0，标准差为1。

```
# 标准化特征
scaler = StandardScaler()
X = scaler.fit_transform(X)
```

然后，将PCA技术应用于X变量，将数据的维度降低到2个主成分。

```
# 应用PCA
pca = PCA(n_components=2) # 我们将其降低到2个主成分
X_pca = pca.fit_transform(X)
# 打印解释方差比
print('Explained variance ratio: ', pca.explained_variance_ratio_)
Explained variance ratio: [0.26153728 0.21691186]
```

解释方差比告诉我们每个主成分可以解释多少方差。由于维度从4减少到2，部分方差也随之丢失。

最后，可视化数据。

```
# 可视化结果
plt.scatter(X_pca[:, 0], X_pca[:, 1], c=y)
plt.xlabel('First Principal Component')
plt.ylabel('Second Principal Component')
plt.show()
```

两个成分的散点图如下所示。

图4.13：将维度降低到2个成分后的PCA可视化

代码使用散点图来表示这两个维度。X_pca与两个维度以及输出变量一起使用。数据点被两种颜色区分，并且大部分聚集在图的中间。

## 用于探索数据的可视化

探索性数据分析（EDA）涉及许多步骤，从数据准备到描述性统计，再到相关性分析、聚类分析、可视化等等。可视化构成了EDA的重要部分，其中使用图形、图表等向受众讲述故事。它们不仅在视觉上令人愉悦，而且借助图表、图形和绘图来解释数字。它们帮助分析师和管理者根据视觉洞察做出明智的决策。例如，任何电子游戏的销量都可以通过饼图中表示的因素来理解。通过查看饼图本身，管理者可以就如何提高下一季度的销量做出明智的决策。

## 单变量分析

单变量分析是最简单的数据分析形式，其中被分析的数据只包含一个变量。由于只有一个变量，它与原因或关系无关。单变量分析的主要目的是描述数据并找出其中存在的模式。让我们为一直在使用的糖尿病数据集中的葡萄糖变量创建一个直方图。

```
# 绘制'Glucose'列的直方图
plt.hist(df['Glucose'], bins=10, alpha=0.5)
plt.title('Histogram for Glucose')
plt.xlabel('Glucose')
plt.ylabel('Frequency')
plt.show()
```

直方图表示如下所示。

图4.14：使用直方图进行单变量分析

前面的直方图显示，大多数葡萄糖水平大约在80到150个单位之间。该图是左偏的，大部分数据集中在右侧。

## 双变量分析

顾名思义，双变量分析涉及两个变量，我们找出它们之间的关系。以下是糖尿病数据集中葡萄糖和胰岛素变量的散点图（一种常见的双变量图）。

```
#双变量分析
# 'Glucose'和'Insulin'的散点图
sns.scatterplot(x='Glucose', y='Insulin', data=df)
plt.title('Scatter plot of Glucose and Insulin')
plt.show()
```

我们这里使用的散点图函数很简单，并且已经使用了胰岛素和葡萄糖这两个变量进行了测试。现在让我们看看这个图作为可视化图表是什么样子。

图4.15：使用散点图进行双变量分析

前面的散点图显示出非常接近的线性关系，但不是直接的线性关系。正如我们在单变量分析中观察到的，大部分数据集中在80到150个葡萄糖单位之间。胰岛素摄入量随着葡萄糖水平的增加而增加，但在开始时也存在一些异常值，即葡萄糖为0且胰岛素水平为0的情况。在顶部也有几个异常值。

## 多变量分析

在多变量分析中，我们关注多个变量，并试图理解它们之间的关系。在这种情况下，我们将测试4个变量，即怀孕次数、葡萄糖、血压和胰岛素，这些变量与目标结果变量密切相关，并理解它们之间的关系。我们使用了pairplot()函数来执行此操作。

```
#多变量分析
# 'Pregnancies', 'Glucose', 'BloodPressure', 'Insulin'的配对图
sns.pairplot(df[['Pregnancies', 'Glucose', 'BloodPressure', 'Insulin']])
plt.show()
```

seaborn库有pairplot()函数，可用于执行多变量分析。配对图如下所示。

图4.16：使用配对图进行多变量分析

前面的配对图显示了这4个变量之间的关系。共有16个图，但由于空间限制，前面的截图中无法显示所有图。可以在自己的系统中轻松测试以获得更好的理解。

并非所有子图都是相关的，例如，葡萄糖与怀孕次数的图没有给我们任何信息，因为散点子图没有遵循任何特定的正或负关系，怀孕次数与血压与胰岛素以及其他一些图也是如此。葡萄糖和胰岛素显示出正相关关系（非常接近线性关系）。

通过这种方式，我们可以同时研究和观察多个变量之间的关系。

## 识别模式和趋势

为了识别数据集中的模式和趋势，必须有某种技术来理解这些模式的过程。例如，在无监督机器学习技术中，事先没有指定目标，因此算法需要理解并分组相似类型的数据点，例如聚类。

## 聚类分析

如前所述，聚类分析是一种将数据集分类为组或簇的技术，其中相似的数据点被放置在一个组中，而不相似的数据点被放置在其他组中。K-means聚类是最广泛使用的聚类方法之一。K-means技术将一组n个数据集划分为k个子集（或将每个数据集分配给具有最近均值或质心的簇）。

让我们使用sklearn库在糖尿病数据集上应用K-means聚类。

```python
from sklearn.cluster import KMeans
```

```python
# 将特征与目标列（'Outcome'）分离
X = df.drop('Outcome', axis=1)
```

```python
# 应用K-means聚类
kmeans = KMeans(n_clusters=2, random_state=0) # 我们选择2个簇
kmeans.fit(X)
```

```python
# 打印簇中心
print('Cluster centers: ', kmeans.cluster_centers_)
```

```
Cluster centers: [[ 0.97680787  0.39379477  0.38518391 -0.21659583 -0.16202733  0.08989272
   0.00323192  1.05962701]
 [-0.51678214 -0.20833791 -0.20378231  0.11459045  0.08572088 -0.04755792
  -0.00170985 -0.56059778]]
```

由于我们仍在使用糖尿病数据集，我们需要专注于从sklearn库导入KMeans函数。我们将特征（X）和目标列分离。然后，我们对特征应用K-means聚类。`n_clusters`参数是要形成的簇的数量和要生成的质心数量。`random_state`参数用于结果的可重复性。接下来，我们打印簇中心。接下来，我们需要可视化这些簇。

```python
# 可视化簇
plt.scatter(X[:,1], X[:,4], c=kmeans.labels_, cmap='viridis')
```

```python
# 绘制簇中心
plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1],
            s=300, c='red')
plt.title('Clusters of Patients')
plt.xlabel('Glucose')
plt.ylabel('Insulin')
plt.show()
```

在可视化的第一行代码中，我们将所有数据点保持在两种不同颜色（黄色和紫色）的2个簇中。数据点并非完全分离，但可以整体理解。本例中考虑了葡萄糖和胰岛素变量。这就是为什么使用`X[:,1]`和`X[:,4]`。聚类有2000个`kmeans.labels_`。

![K-Means聚类操作展示](img/047682dbefd0f3ef8657502a0801d589_224_0.png)

图4.17：K-Means聚类操作展示

在下一部分中，聚类操作形成了2个组，如2个大红点所示。大多数黄色点与左边的红点在一起，其他点与紫色点在一起（如图4.17所示）。

## 自动EDA工具（pandas profiling和D-tale）

到目前为止，我们主要处理的是探索性数据分析及其步骤，如描述性统计、相关性分析、聚类分析、可视化、数据分布分析、特征工程等。所有这些技术都可以使用dtale和pandas-profiling库一起实现。让我们详细讨论这些库。

## D-tale

D-tale是一个自动EDA库，于2020年2月推出，用于方便地可视化Pandas数据框，并支持各种交互式绘图、3D绘图、热图、特征之间的相关性、构建自定义图表等等。所有这些操作通常由不同的函数执行，但D-tale在一个界面中完成了所有这些工作。代码演示如下。

```python
import dtale
d = dtale.show(df)
d.open_browser()
```

我们只需安装dtale库，就可以执行操作并获得相关结果，如下图所示。

| | Pregnancies | Glucose | BloodPressure | SkinThickness | Insulin | BMI | DiabetesPedigreeFunction | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 2 | 138 | 62 | 35 | 0 | 33.60 | 0.13 | 47 | 1 |
| 1 | 0 | 84 | 82 | 31 | 125 | 38.20 | 0.23 | 23 | 0 |
| 2 | 0 | 145 | 0 | 0 | 0 | 44.20 | 0.63 | 31 | 1 |
| 3 | 0 | 135 | 68 | 42 | 250 | 42.30 | 0.37 | 24 | 1 |
| 4 | 1 | 139 | 62 | 41 | 480 | 40.70 | 0.54 | 21 | 0 |
| 5 | 0 | 173 | 78 | 32 | 265 | 46.50 | 1.16 | 58 | 0 |
| 6 | 4 | 99 | 72 | 17 | 0 | 25.60 | 0.29 | 28 | 0 |
| 7 | 8 | 194 | 80 | 0 | 0 | 26.10 | 0.55 | 67 | 0 |
| 8 | 2 | 83 | 65 | 28 | 66 | 36.80 | 0.63 | 24 | 0 |
| 9 | 2 | 89 | 90 | 30 | 0 | 33.50 | 0.29 | 42 | 0 |
| 10 | 4 | 99 | 68 | 38 | 0 | 32.80 | 0.15 | 33 | 0 |
| 11 | 4 | 125 | 70 | 18 | 122 | 28.90 | 1.14 | 45 | 1 |
| 12 | 3 | 80 | 0 | 0 | 0 | 0.00 | 0.17 | 22 | 0 |
| 13 | 6 | 166 | 74 | 0 | 0 | 26.60 | 0.30 | 66 | 0 |
| 14 | 5 | 110 | 68 | 0 | 0 | 26.00 | 0.29 | 30 | 0 |
| 15 | 2 | 81 | 72 | 15 | 76 | 30.10 | 0.55 | 25 | 0 |
| 16 | 7 | 195 | 70 | 33 | 145 | 25.10 | 0.16 | 55 | 1 |
| 17 | 6 | 154 | 74 | 32 | 193 | 29.30 | 0.84 | 39 | 0 |
| 18 | 2 | 117 | 90 | 19 | 71 | 25.20 | 0.31 | 21 | 0 |
| 19 | 3 | 84 | 72 | 32 | 0 | 37.20 | 0.27 | 28 | 0 |
| 20 | 6 | 0 | 68 | 41 | 0 | 39.00 | 0.73 | 41 | 1 |
| 21 | 7 | 94 | 64 | 25 | 79 | 33.30 | 0.74 | 41 | 0 |

图4.18：D-tale网页表示

上图展示了使用D-tale库后数据框的外观。它看起来非常描述性和清晰。可以看到特征，并且在顶部可以观察到行数（2000）和列数（9）。

![左上角的播放按钮提供了功能列表](img/047682dbefd0f3ef8657502a0801d589_229_0.png)

图4.19：左上角的播放按钮提供了功能列表

这些功能包括自定义过滤器、数据框函数、清理列、合并和堆叠、描述、时间序列分析、特征分析、高亮显示等。如果我们向下拖动滑块，可以找到更多特征。

现在让我们探索一些功能，看看它与传统EDA技术相比如何。

| Pregnancies | Glucose | BloodPressure | SkinThickness | Insulin |
| :--- | :--- | :--- | :--- | :--- |
| 2 | 138 | 列 "BloodPressure" | | 0 |
| 0 | 84 | • 数据类型: int64 | | 125 |
| 0 | 145 | • 异常值数量: 125 | | 0 |
| 0 | 135 | • 偏度: -1.85 (高度偏斜) | | 250 |
| 1 | 139 | • 峰度: 5.33 (尖峰分布) | | 480 |
| 0 | 173 | | | 265 |
| 4 | 99 | | | 0 |
| 8 | 194 | | | 0 |
| 2 | 83 | | | 66 |
| 2 | 89 | | | 0 |
| 4 | 99 | | | 0 |
| 4 | 125 | | | 122 |
| 3 | 80 | | | 0 |
| 6 | 166 | | | 0 |
| 5 | 110 | | | 0 |
| 2 | 81 | | | 76 |
| 7 | 195 | | | 145 |
| 6 | 154 | | | 193 |
| 2 | 117 | | | 71 |
| 3 | 84 | | | 0 |
| 6 | 0 | | | 0 |
| 7 | 94 | | | 79 |

图4.20：列的详细信息

如果我们仔细观察，可以得到变量的数据类型、异常值数量、偏度和峰度。还有各种功能，如删除、替换、重命名、隐藏、重复项和变量描述。

我们还可以根据特定属性汇总数据，例如，我们试图找出每个年龄的平均BMI。因此，我们可以在这里使用汇总数据的技术。

![从Actions选项卡汇总数据](img/047682dbefd0f3ef8657502a0801d589_231_0.png)

图4.21：从Actions选项卡汇总数据

在此之后，将出现以下选项卡，然后我们可以输入所需的变量并执行Groupby操作，就像我们在Pandas中使用`.groupby()`函数或通常在SQL中所做的那样。

![汇总数据选项中的Groupby选项](img/047682dbefd0f3ef8657502a0801d589_232_0.png)

图4.22：汇总数据选项中的Groupby选项

完成此操作后，我们得到如下结果。

| | Age | BMI |
|---|---|---|
| 0 | 21 | 28.12 |
| 1 | 22 | 29.71 |
| 2 | 23 | 31.22 |
| 3 | 24 | 33.02 |
| 4 | 25 | 31.56 |
| 5 | 26 | 36.31 |
| 6 | 27 | 32.01 |
| 7 | 28 | 34.22 |
| 8 | 29 | 33.63 |
| 9 | 30 | 29.68 |
| 10 | 31 | 34.20 |
| 11 | 32 | 34.03 |
| 12 | 33 | 31.38 |
| 13 | 34 | 30.13 |
| 14 | 35 | 34.41 |
| 15 | 36 | 33.66 |
| 16 | 37 | 31.89 |
| 17 | 38 | 35.14 |
| 18 | 39 | 31.52 |
| 19 | 40 | 36.34 |
| 20 | 41 | 35.15 |

图4.23：每个年龄的平均BMI

我们还可以使用Visualize选项卡执行许多操作。

![Visualize选项卡操作](img/047682dbefd0f3ef8657502a0801d589_234_0.png)

图4.24：Visualize选项卡操作

我们可以使用D-tale库进行相关性分析、缺失值分析、预测能力评分和时间序列分析等操作，这些功能非常便捷，因为所有这些都集成在一个库中。

我们还可以使用D-tale库中的众多其他函数进行测试，因此留给读者自行探索更多功能。

## Pandas-profiling

这是一个Python自动探索性数据分析库，它能生成交互式HTML报告，并涵盖数据集的各个方面。它处理缺失值，提供数据集的描述性统计信息，如均值、众数、中位数、偏度、标准差等，以及直方图等图表。

让我们通过以下代码演示其用法。

```
#importing required packages
import pandas_profiling
import numpy as np
```

```
#descriptive statistics
pandas_profiling.ProfileReport(df)
```

这段代码的解释非常直接。运行最后一行代码后，我们会得到以下截图以及每个变量的大量其他信息。

![](img/047682dbefd0f3ef8657502a0801d589_237_0.png)

图4.25：数据集的详细信息

在前面的截图中，我们看到了行数、列数、缺失值数量、缺失百分比、重复行数、重复信息等。它还给出了数值型和分类型变量的数量。如果我们点击“警报”选项，会有一些有趣的细节。

![](img/047682dbefd0f3ef8657502a0801d589_238_0.png)

图4.26：数据集的一些统计数字

从前面的截图中，我们看到有36.5%的重复行，这个比例很高。关于高度相关的变量，有一些有趣的结果，例如“怀孕次数”与“年龄”高度相关，“皮肤厚度”与“胰岛素水平”高度相关。一些变量中存在零值，例如“皮肤厚度”有28.6%的零值，“胰岛素”有47.8%的零值。

在变量部分，我们可以更深入地探索每个属性，例如葡萄糖水平。

![](img/047682dbefd0f3ef8657502a0801d589_239_0.png)

图4.27：糖尿病数据集葡萄糖水平的详细信息

葡萄糖水平变量有136个不同的值，均值为...，最大葡萄糖水平为...，有13个零值，且没有缺失值。

我们还有一个由库生成的热力图，非常方便。

![](img/047682dbefd0f3ef8657502a0801d589_240_0.png)

图4.28：显示数值间相关性的数据集热力图

我们还有关于首行和末行、重复行、缺失值计数等详细信息。

总的来说，这些自动EDA库在处理具有许多特征的数据集并节省时间方面是救星。然而，传统的EDA方法并未过时，因为它不仅为用户提供了学习曲线，还帮助我们在数据科学生命周期中前进时添加更多特征。传统EDA在处理更大、更复杂的...方面也并非那么有帮助。

## 案例研究

探索性数据分析可用于理解数据、发现模式、识别异常值、进行相关性分析和聚类分析。以下是一些例子，用以说明在行业层面通常进行的实际应用案例。

## 零售销售数据集的EDA

在零售销售的情况下，我们需要理解过去几年或几个月的销售模式、随时间变化的客户行为、所使用的营销策略及其对业务的影响、更可能被购买或不太可能被购买的产品等等。当然，我们执行了本章讨论的所有EDA技术，但最重要的是，上述模式或趋势必须放在首位，并且它们应该是识别业务问题和解决问题的锚点。例如，我们看到在节日期间，某些服装主要由年轻人购买（但也有中年人和老年人），因此这些特定的服装可以提供更多的折扣和促销活动，并搭配一些其他配饰，如鞋子、钱包、皮带、帽子等。这可以通过每件商品的销售价值来识别，并且可以进行相关性分析。这样，客户在需要时也会对其他商品更感兴趣。在这里，客户在需要时会持续回到商店购买特定商品。

## 医疗保健数据集的EDA

对于医疗保健，深入了解患者的健康数据和生活方式选择非常重要，例如他/她锻炼多少、吸烟程度、饮酒量、是否过度工作、是否有压力、通常情绪是否愉快、血糖水平、血压水平、身高、体重等等。如果研究得当，这些因素能充分说明一个人的身体、心理和情感健康状况。我们研究的糖尿病数据集帮助我们理解了葡萄糖水平与一个人患糖尿病概率之间的相关性。可能还有其他导致糖尿病的因素未包含在数据集中。如果我们进一步探索，例如，对大量学习而不参与户外活动、与朋友交谈或旅行的学生，与既学习又参与这些活动的学生进行大量实验。考虑到两者几乎具有相同的平均...，后者的压力水平低于前者。这些也可以在不同年龄、国籍、性别、从事各种工作的专业人士中进行。

## 金融数据集的EDA

如果我们探索金融市场，那么我们可以确定投资领域，并了解更多关于货币和金融...的知识。这包括分析股票价格数据、识别趋势、了解从高度经验到中等经验的投资者所做的投资并向他们学习，同时理解公司在市场表现良好、出现...或特殊情况（如战争、大流行等）时的表现。

## 制造业数据集的EDA

在制造业领域，了解生产时间、生产量、资源使用和原材料状态等因素非常重要。这些要点有助于识别资源和时间利用效率低下的问题，从而随时间推移进行改进。决策可以据此进行。例如，如果有一家芯片制造工厂每天生产10万片芯片，但机械问题将其限制在10万片，而实际上可以增加到20万片，那么专业人士可以优化机械和工作量，进行一些高效的改变以提高产能。这样就能满足更多需求。

## 结论

探索性数据分析的主题已经得到了相当详细的探讨，所涵盖的步骤大多与行业实践相契合。

本章涵盖了从描述性统计到数据分布分析、相关性分析、降维、各种可视化技术（如单变量、双变量和多变量分析）、聚类分析以及一些自动EDA工具（如d-tale和...）等多个主题。这些概念是数据科学生命周期的支柱，在处理数据集和数据建模时占据了大部分时间。

EDA在数据分析过程中的重要性

EDA占据了数据科学生命周期的大部分时间和精力，因为我们必须深入理解数据以提取洞察、识别数据质量问题（如缺失数据、数据类型不匹配）、识别数据列中的异常值、某些...中缺失的重要列等等。所有这些都为数据准备或为公司做出明智的商业决策这一最终目标做出了贡献。所有这些因素使得EDA成为整个数据科学生命周期的支柱。

## 探索性数据分析的未来方向

本章最后将讨论探索性数据分析、可视化、各种统计技术、数据清洗以及各种在市场中产生重大影响的自动EDA和可视化工具。近年来，各种AI聊天机器人工具也呈现出上升趋势，例如ChatGPT、Bard、Perplexity、Bing AI、Phind、Claude等，它们在执行EDA、数据清洗与准备、数据建模、机器学习技术等繁重操作方面表现出色。然而，我们必须永远记住，这一切都取决于开发者将什么样的产品带入市场或计划带入市场，以便他们能够利用这些工具来创建产品。因此，他们必须清楚地了解后台正在发生什么。

在下一章中，我们将探讨假设检验、一些预测建模、回归分析与检验，以及理解置信度的概念。我们将基于本章内容，进一步深入挖掘EDA无法提供给我们的更多重要见解。

## 关键词

探索性数据分析，数据可视化，相关性分析，直方图，核密度估计图，小提琴图，热力图，降维，主成分分析，聚类分析，自动EDA工具，D-tale，Pandas profiling

# 第5章

# 统计分析

## 引言

统计学是数据科学的主要基础，无论是数据清洗、数据准备，还是进行探索性数据分析，没有这里提到的所有技术，我们都无法提前进行任何思考。对于任何数据科学家或数据分析师来说，应用统计技术并深入理解数据至关重要。在本章中，我们将从上一章探索性数据分析结束的部分继续。我们将详细涵盖描述性统计的主题，如均值、中位数、众数、方差和标准差，并探索正态分布、泊松分布、拉姆达分布、二项分布、长尾分布、学生t检验等分布。我们还将学习并实践统计实验和显著性检验，如学生t检验、假设检验、A/B检验、回归自由度、Fisher检验和方差分析等。除了Pandas和Numpy等传统包之外，还有一些库如PyMC3。与之前的章节一样，我们不仅将学习理论概念，还将使用它们来解决问题，就像我们之前做的用例一样。

## 结构

在本章中，我们将讨论以下主题：

-   统计分析简介
-   统计分析的重要性
-   统计分析工作流程
-   数据探索
-   变量选择
-   统计检验
-   结果解释
-   报告与可视化
-   统计方法与技术
-   描述性统计
-   概率分布
-   统计检验
-   统计分析库
-   确定变量间的关系
-   对未来事件进行预测

## 统计分析简介

统计分析是一种用于从数据中提取有意义的隐藏见解的技术，这些见解无法通过其他方式获得。它使用统计检验等技术来分析数据，使用变量确定关系，并进行预测。在本章中，我们将探索各种统计检验、分布和描述性统计，以解释统计分析的概念，并演示代码片段的使用，以理解现实生活中的问题解决。

## 统计分析的重要性

统计分析被广泛应用于医疗保健、交通、法律、供应链、金融、社会科学、国防、技术、制造、保险、营销等各个领域。它通过利用隐藏见解、各种统计检验方法和预测建模来帮助做出数据驱动的决策。这样，可以做出更好的决策，同时优化复杂的工作流程。

## 统计分析工作流程

这是一个使用各种统计技术系统地分析数据的过程，以便将结果传达给利益相关者以进行进一步决策。步骤如下：

## 数据探索

数据需要探索以了解各种数据分布、识别异常值和检测缺失值。然后可以使用各种图表、绘图和图形来更好地传达结果。这些包括箱线图、小提琴图、直方图、散点图、饼图等。

## 变量选择

根据手头的问题定义，必须识别用于分析的相关变量。这可以包括识别因变量和自变量，以及消除非必要变量。这样，可以了解自变量是否足够正确以影响因变量。这也有助于理解变量所涉及的复杂建模，例如它们之间的关系。

## 统计检验

统计检验对于分析变量关系并从中提取见解至关重要。有t检验、卡方检验、相关性检验、方差分析、回归分析、ADF检验等，根据数据类型和需要解决的问题来使用。这些检验有助于理解变量关系、评估统计显著性并验证假设。

## 结果解释

执行统计检验时，会输出p值、置信区间、统计度量、检验结果等结果，以帮助为解决业务问题做出有洞察力的决策。执行的检验取决于所解决问题的类型。

## 报告与可视化

统计分析结果必须借助报告和可视化进行无缝沟通。这包括各种图表、绘图、表格和图形，并提供清晰的解释。有饼图、直方图、热力图、折线图、条形图、小提琴图、箱线图等，以帮助正确理解数据和见解。

## 统计方法与技术

统计分析是数据分析的支柱，有助于做出明智的决策以解决业务问题。有描述性统计和推断性统计。参数和非参数方法也被使用。为了继续前进，我们将使用2023年所有国家的数据集。它包含人口、失业率、人均GDP、森林覆盖率、出生率、生育率、婴儿死亡率等变量。

我们将加载数据并进行基本探索，包括缺失值检测、识别数据类型等。代码如下：

```python
import pandas as pd
import numpy as np

df = pd.read_csv('world-data-2023.csv')
df.head()
```

| | 国家 | 密度 (P/Km2) | 缩写 | 农业用地(%) | 土地面积(Km2) | 军队规模 | 出生率 | 电话区号 | 首都/主要城市 | 二氧化碳排放量 | ... | 自费医疗支出 | 医生... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 阿富汗 | 60 | AF | 58.10% | 6,52,230 | 3,23,000 | 32.49 | 93.0 | 喀布尔 | 8,672 | ... | 78.40% | 0... |
| 1 | 阿尔巴尼亚 | 105 | AL | 43.10% | 28,748 | 9,000 | 11.78 | 355.0 | 地拉那 | 4,536 | ... | 56.90% | 1... |
| 2 | 阿尔及利亚 | 18 | DZ | 17.40% | 23,81,741 | 3,17,000 | 24.28 | 213.0 | 阿尔及尔 | 1,50,006 | ... | 28.10% | 1... |
| 3 | 安道尔 | 164 | AD | 40.00% | 468 | NaN | 7.20 | 376.0 | 安道尔城 | 469 | ... | 36.40% | 3... |
| 4 | 安哥拉 | 26 | AO | 47.50% | 12,46,700 | 1,17,000 | 40.73 | 244.0 | 罗安达 | 34,693 | ... | 33.40% | 0... |

图5.1：数据集的前5行

```python
df.dtypes
```

| 列名 | 类型 |
|---|---|
| 国家 | object |
| 人口密度（人/平方公里） | object |
| 缩写 | object |
| 农业用地（%） | object |
| 国土面积（平方公里） | object |
| 军队规模 | object |
| 出生率 | float64 |
| 国际电话区号 | float64 |
| 首都/主要城市 | object |
| 二氧化碳排放量 | object |
| 消费者物价指数 | object |
| 消费者物价指数变化（%） | object |
| 货币代码 | object |
| 生育率 | float64 |
| 森林覆盖率（%） | object |
| 汽油价格 | object |
| 国内生产总值 | object |
| 初等教育毛入学率（%） | object |
| 高等教育毛入学率（%） | object |
| 婴儿死亡率 | float64 |
| 最大城市 | object |
| 预期寿命 | float64 |
| 孕产妇死亡率 | float64 |
| 最低工资 | object |
| 官方语言 | object |
| 自付医疗支出 | object |
| 每千人医生数 | float64 |
| 人口 | object |
| 人口：劳动力参与率（%） | object |
| 税收收入（%） | object |
| 总税率 | object |
| 失业率 | object |
| 城市人口 | object |
| 纬度 | float64 |
| 经度 | float64 |

图 5.2：数据集的数据类型

大多数变量的数据类型是 object，因此我们需要将它们转换为浮点型变量。

```
columns = ['Land Area(Km2)','Agricultural Land(%)','Armed Forces size', 'Population', 'Urban_population', 'Co2-Emissions', 'CPI Change (%)', 'Forested Area (%)', 'Gasoline Price','GDP', 'Gross primary education enrollment (%)','Gross tertiary education enrollment (%)','Minimum wage','Total tax rate', 'Unemployment rate', 'Out of pocket health expenditure','Population: Labor force participation (%)']
```

```
for col in columns:
    df[col] = df[col].str.replace(',', '')
    df[col] = df[col].str.replace('$', '')
    df[col] = df[col].str.replace('%', '')
for col in columns:
    df[col] = pd.to_numeric(df[col])
```

数据类型已转换为浮点型。在原始数据集中，存在需要移除的逗号、百分号和美元符号。经过此操作后，所有数据类型均为浮点型。

然后我们删除不相关的列，如下所示：

```
df.drop(columns=['Latitude', 'Longitude', 'Calling Code'], inplace=True)
```

之后，我们创建一个直方图来表示数据。

```
import matplotlib.pyplot as plt
import seaborn as sns
```

```
# 直方图
df.hist(bins=50, figsize=(20,15))
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_266_0.png)

数据集每个属性的直方图表示让我们对每个变量以及它们在每个国家的表示方式有了基本的了解。接下来，我们将检查热力图以了解变量之间的相关性。

```
f, ax = plt.subplots(figsize = (12,10))
sns.heatmap(df.loc[:, ['Land Area(Km2)','Agricultural Land(%)',
'Population', 'Urban_population', 'Co2-Emissions', 'Forested
Area(%)', 'GDP', 'Unemployment rate', 'Out of pocket health expenditure', 'Population: Labor force participation (%)']].corr(),
annot = True,
linecolor = 'r',
linewidths = .5,
fmt = '.1f',
ax = ax);
plt.show()
```

相关矩阵或热力图的目标是识别变量之间的关系。

![](img/047682dbefd0f3ef8657502a0801d589_267_0.png)

从前面的热力图中，我们可以发现城市人口与碳排放、城市人口与国内生产总值、国土面积之间存在一些高度正相关关系，以及一些负相关变量，例如森林覆盖率与失业率成反比，与劳动力成反比等等。

## 描述性统计

描述性统计涉及使用均值和标准差等指标来总结和描述数据。这些统计提供了对数据的集中趋势、变异性和分布的见解。以下代码使用 `.describe()` 方法计算上述指标。

```
df.describe()
```

有 23 个相关的数值型浮点变量具有描述性统计。

| | 农业用地（%） | 国土面积（平方公里） | 军队规模 | 出生率 | 二氧化碳排放量 | 消费者物价指数变化（%） | 生育率 | 森林覆盖率（%） | 汽油价格 | 国内生产总值 | 预期寿命 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 计数 | 188.000000 | 1.940000e+02 | 1.710000e+02 | 189.000000 | 1.880000e+02 | 179.000000 | 188.000000 | 188.000000 | 175.000000 | 1.930000e+02 | 187.000000 |
| 均值 | 39.117553 | 6.896244e+05 | 1.592749e+05 | 20.214974 | 1.777992e+05 | 6.722346 | 2.698138 | 32.015426 | 1.002457 | 4.772959e+11 | 72.279679 |
| 标准差 | 21.783052 | 1.921609e+06 | 3.806288e+05 | 9.945774 | 8.387903e+05 | 24.450414 | 1.282267 | 23.791331 | 0.368858 | 2.172173e+12 | 7.483661 |
| 最小值 | 0.600000 | 0.000000e+00 | 0.000000e+00 | 5.900000 | 1.100000e+01 | -4.300000 | 0.980000 | 0.000000 | 0.000000 | 4.727146e+07 | 52.800000 |
| 25% | 21.700000 | 2.382825e+04 | 1.100000e+00 | 11.300000 | 2.304250e+03 | 1.000000 | 1.705000 | 11.000000 | 0.755000 | 8.454620e+09 | 67.000000 |
| 50% | 39.600000 | 1.195110e+05 | 3.100000e+04 | 17.950000 | 1.230300e+04 | 2.300000 | 2.245000 | 32.000000 | 0.980000 | 3.438723e+10 | 73.200000 |
| 75% | 55.375000 | 5.242560e+05 | 1.420000e+05 | 28.750000 | 6.388425e+04 | 4.250000 | 3.597500 | 48.175000 | 1.240000 | 2.340940e+11 | 77.500000 |
| 最大值 | 82.600000 | 1.709824e+07 | 3.031000e+06 | 46.080000 | 9.893038e+06 | 254.900000 | 6.910000 | 98.300000 | 2.000000 | 2.142770e+13 | 85.400000 |

8 行 × 23 列

图 5.5：数据集的描述性统计

在前面的表格中，我们可以观察到最小值、最大值、均值、中位数（第 50 百分位数）、标准差、第 25 和第 75 百分位数。如果我们把一个变量与另一个变量关联起来，这些值将更有意义。例如，在前面的热力图中，我们发现了正相关和负相关的变量，尽管有些变量与任何变量都不相关。例如，记录的最大生育率为 6.91，接近 7，最小值为 1。另一个例子是农业用地百分比的中位数为 39.6%，最大值为 82.6%。

## 偏度

偏度衡量的是一个以均值为中心的实值随机变量分布的不对称性。简单来说，它衡量数据点偏离正态分布的程度。如果我们测量所有浮点型变量的偏度，会发现有正值也有负值。如果偏度小于零，则曲线的左尾比右尾长；如果偏度大于零，则数据分布的右尾比左尾长。如果偏度为零，则数据完全对称，这在现实数据中相当不可能。然后使用 `skew()` 方法来计算偏度。

```
df.skew()
```

```
Agricultural Land (%)                     0.090844
Land Area (Km2)                           5.569313
Armed Forces size                         5.107848
Birth Rate                                0.578672
Co2-Emissions                             9.573513
CPI Change (%)                            8.357341
Fertility Rate                            0.947643
Forested Area (%)                         0.518495
Gasoline Price                            0.034371
GDP                                       8.578927
Gross primary education enrollment (%)   -0.995059
Gross tertiary education enrollment (%)   0.623984
Infant mortality                          1.158554
Life expectancy                          -0.528048
Maternal mortality ratio                  2.171510
Minimum wage                              2.202087
Out of pocket health expenditure          0.567070
Physicians per thousand                   1.007845
Population                                8.390096
Population: Labor force participation (%) -0.015166
Total tax rate                            3.944664
Unemployment rate                         1.356911
Urban_population                          8.306802
dtype: float64
```

图 5.6：浮点型变量的偏度指数

在像城市人口、总税率、失业率、最低工资等正偏态变量中，均值大于中位数，较小值的数量多于较大值的数量。直方图绘制

为了更好地理解偏度，每个变量如图5.7所示。

```python
sns.histplot(df['Urban_population'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_272_0.png)

图5.7：城市人口变量的直方图

上图呈右偏分布，意味着大部分数据集中在较低的范围内。

```python
sns.histplot(df['Total tax rate'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_273_0.png)

图5.8：总税率变量的直方图

如上图所示，总税率变量也呈右偏分布。

```python
sns.histplot(df['Unemployment rate'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_274_0.png)

图5.9：失业率变量的直方图

大多数国家的失业率在2%到12%之间，且呈右偏分布。

```python
sns.histplot(df['Minimum wage'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_275_0.png)

图5.10：最低工资变量的直方图

大多数国家的最低工资在1美元到3美元之间，数据呈右偏分布。

```python
sns.histplot(df['Population'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_276_0.png)

图5.11：人口变量的直方图

大多数国家的人口低于2亿，这在上图的直方图中得以体现，且该分布也呈右偏。

像预期寿命和小学毛入学率（%）这样的负偏变量，其数据向左偏斜，中位数大于均值，存在大量较大的值和较少的小值。

为了更好地理解，下面用直方图表示一些左偏变量。

```python
sns.histplot(df['Life expectancy'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_277_0.png)

图5.12：预期寿命变量的直方图

预期寿命变量呈左偏分布，几乎所有国家的预期寿命都超过70岁。

```python
sns.histplot(df['Gross primary education enrollment (%)'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_278_0.png)

图5.13：小学毛入学率（%）变量的直方图

这个小学毛入学率百分比也呈左偏分布。

现在来看一个具有对称分布的变量，即劳动力参与率。

```python
sns.histplot(df['Population: Labor force participation (%)'])
plt.show()
```

![](img/047682dbefd0f3ef8657502a0801d589_279_0.png)

图5.14：人口：劳动力参与率（%）变量的直方图

上图显示了一个几乎对称的分布，这表明大多数国家的劳动力市场参与率平均值维持在60%到65%之间。

## 峰度

峰度可以定义为分布的尾部与正态分布尾部的差异程度。

如果变量具有高峰度，则其分布比正态分布具有更重的尾部和更尖锐的峰值。这也意味着数据中存在更多的异常值。这种峰度称为尖峰分布。

如果变量具有低峰度，则其分布比正态分布具有更轻的尾部和更平坦的峰值。与前者相比，变量中的异常值也更少。这种峰度称为平峰分布。

中峰型变量的峰度值接近于零，或与正态分布具有相同的峰度。

以下代码使用`.kurtosis()`方法执行该操作。

```python
df.kurtosis()
```

```
Agricultural Land( %)                     -0.947000
Land Area(Km2)                             35.995016
Armed Forces size                          31.240094
Birth Rate                                 -0.821027
Co2-Emissions                             102.748248
CPI Change (%)                             76.336706
Fertility Rate                             -0.044592
Forested Area (%)                          -0.451377
Gasoline Price                             -0.001026
GDP                                        78.039315
Gross primary education enrollment (%)      7.967330
Gross tertiary education enrollment (%)    -0.503396
Infant mortality                            0.574173
Life expectancy                            -0.397122
Maternal mortality ratio                    4.871665
Minimum wage                                4.243033
Out of pocket health expenditure           -0.323330
Physicians per thousand                     0.834057
Population                                 75.571246
Population: Labor force participation (%)  -0.306967
Total tax rate                             30.931631
Unemployment rate                           1.880398
Urban_population                           81.149152
dtype: float64
```

图5.15：浮点型变量的峰度

我们观察到存在许多负值，这意味着它们是平峰分布，变量中没有太多异常值。有些变量具有非常高的值（尖峰分布），数据中存在更多异常值。

## 概率分布

概率分布是数学函数，描述随机变量在某个范围内可能取到的每一个值及其可能性。它们用于建模现象，以理解事件发生的概率估计。

概率分布有两种类型，即离散型和连续型。离散概率分布也称为概率质量函数，而连续概率分布称为概率密度函数。

我们将讨论一些分布，如正态分布、均匀分布、泊松分布、拉姆达分布、二项分布等。

## 正态分布

正态分布是一条对称曲线，形状非常类似于钟形，因此有时也被称为钟形曲线。

正态分布的分布关于均值对称，即一半的值低于均值，一半的值高于均值。曲线的峰值集中在均值周围，增加均值会使曲线向右移动，减少均值会使曲线向左移动。标准差是数据围绕均值的离散程度，即如果标准差小，曲线就窄；如果标准差大，则离散程度更大，曲线更宽。

![](img/047682dbefd0f3ef8657502a0801d589_283_0.png)

图5.16：不同标准差值的图形表示

在上图中，我们有各种标准差值，可以看到标准差值越高（由sigma表示），曲线相对于较低标准差值就越宽越平。标准差值越小，曲线越陡峭。

正态分布的代码如下：

```python
import matplotlib.pyplot as plt
import numpy as np

data = np.random.normal(loc=0.0, scale=1.0, size=10000)
plt.hist(data, bins=30)
plt.show()
```

前面的代码使用了numpy库以及normal()函数，其中数据点数量作为size参数，使用了30个bin并创建了直方图。也使用了matplotlib库。

![](img/047682dbefd0f3ef8657502a0801d589_285_0.png)

图5.17：数据的正态分布

在上图的分布曲线中，我们可以看到均值在0处，大部分数据集中在均值周围。曲线是对称的，因此没有偏度，大多数值聚集在中心均值附近。

![](img/047682dbefd0f3ef8657502a0801d589_286_0.png)

图5.18：68-95-99.7法则（经验法则）

最小值和最大值范围大约从-3.5到3.3。

[https://builtin.com/data-science/empirical-rule](https://builtin.com/data-science/empirical-rule)

## 均匀分布

均匀分布定义了在给定连续值范围上的等概率。这里，它主要依赖于最小值和最大值。

分布中的最大值。均值 = (a+b)/2，其中a和b分别为最小值和最大值，方差 = (b-a)^2/12，该分布是对称的，大部分值位于中间，两端逐渐减少至最小值和最大值。

代码实现如下：

```python
from scipy.stats import uniform
# 从均匀分布生成随机变量

data = uniform.rvs(size = 100000, loc = 5, scale=10)

# 绘制结果
sns.set_style('whitegrid')
sns.histplot(data, bins = 30, color = 'k')
plt.xlabel('interval')
plt.show()
```

使用scipy库导入uniform函数。使用seaborn库通过直方图函数可视化结果。

![](img/047682dbefd0f3ef8657502a0801d589_288_0.png)

图5.19：数据的均匀分布

数据范围大约从2到17，并遵循对称曲线。如果我们尝试连接最小值和最大值，它看起来像一个盒子。

它用于对具有固定可能性的随机变量进行建模。如果一个随机事件在某个范围内任何位置发生的概率相等，则可以使用均匀分布来表示可能结果的概率。

## 泊松分布

泊松分布是一种概率分布，描述在固定时间或空间间隔内特定事件发生的次数。该分布使用一个称为lambda的参数定义，该参数是观察期间的预期发生次数。

它用于对以恒定速率独立发生的事件进行建模，也可用于预测事件在给定时间内发生的概率。

代码实现如下：

```python
from scipy.stats import poisson
data_poisson = poisson.rvs(mu=3, size=10000)
plt.hist(data_poisson, bins=30)
plt.show()
```

使用了scipy和matplotlib库。此处使用泊松函数。

![](img/047682dbefd0f3ef8657502a0801d589_290_0.png)

图5.20：数据的泊松分布

前面的泊松分布显示了数据的分布情况。

## Lambda分布

Lambda分布这里是指数分布曲线。代码实现如下：

```python
from scipy.stats import expon
data_expon = expon.rvs(scale=1,loc=0,size=1000)
ax = sns.distplot(data_expon, kde=True, bins=100, color='skyblue',
hist_kws={"linewidth": 15,'alpha':1})
ax.set(xlabel='Exponential Distribution', ylabel='Frequency')
```

使用了scipy和seaborn库。使用了expon函数。

![](img/047682dbefd0f3ef8657502a0801d589_291_0.png)

图5.21：指数分布

数据使用expon.rvs()函数生成，箱体大小为

## 二项分布

二项分布是指只有两种可能的互斥结果的情况，例如成功或失败、收益或损失、赢或输，并且所有试验中成功和失败的概率相同。

代码实现如下：

```python
from scipy.stats import binom
data_binom = binom.rvs(n=10,p=0.8,size=10000)
plt.hist(data_binom, bins=30)
plt.show()
```

此处的编码模式与前面的分布相同，我们使用scipy和matplotlib库。使用了binom函数，箱体大小为

![](img/047682dbefd0f3ef8657502a0801d589_293_0.png)

图5.22：二项分布

前面图表中的二项分布显示了从1到10的试验频率。最大频率出现在第8次试验，其次是第9次试验，然后是第7次。

[OceanofPDF.com](http://OceanofPDF.com)

## 统计检验

Python中的统计分析中的统计检验涉及多种统计检验，以做出明智的决策。Python有一些库，如scipy.stats和statsmodels，有助于进行统计检验。在接下来的统计检验子模块中，我们将基于国家数据集处理一些用例，并理解重要特征，如Shapiro Wilk p值、假设检验、方差分析（ANOVA）、卡方检验等。

## Shapiro Wilk检验

我们已经从国家数据集准备好了数据框，并计算了劳动力参与率和失业率变量之间的相关性。这里的目的是通过用例理解Shapiro-Wilk检验的使用。代码实现如下：

```python
correlation = df['Unemployment rate'].corr(df['Population: Labor force participation (%)'])
print('Correlation:', correlation)
```

相关性：-0.4341421526724244

前面的代码显示了变量之间的相关性，相关系数为-0.43。

接下来的代码显示了使用scipy和statsmodels库执行Shapiro-Wilk检验。

```python
import scipy.stats as stats
from scipy.stats import shapiro, pearsonr, ttest_ind, mannwhitneyu
from statsmodels.tsa.stattools import adfuller
```

```python
# 对'失业率'进行正态性检验
stat, p = shapiro(df['Unemployment rate'])
```

```python
print('失业率：', '统计量=%.2f, p=%.2f' % (stat, p))
```

```python
if p > 0.05:
    print('样本看起来服从高斯分布')
else:
    print('样本看起来不服从高斯分布')
```

结果：

失业率：统计量=0.87, p=0.00

## 样本看起来不服从高斯分布

前面的代码一起导入了scipy库中的mannwhiteneyu函数。statsmodels库导入了adfuller函数。

要理解Shapiro-Wilk检验背后的理论和条件，它由数据科学家和统计学家执行，以检查数据是否正态分布。结果返回一个统计量和一个p值。p值用于理解是否拒绝或接受原假设。如果p值较低（通常<0.05），则我们拒绝原假设，并可以得出结论数据不是正态分布的；否则，如果p值较高，则我们接受原假设，并可以说数据是正态分布的。

前面代码的结果显示p值为0.00，数据不是高斯（正态）分布的。

然而，需要注意的是，p值并不支持备择假设的存在。它仅推断在原假设下观察到的数据发生的可能性。如果我们拒绝原假设，那么我们不能直接总是支持备择假设。

[OceanofPDF.com](http://OceanofPDF.com)

# 假设检验

假设检验是基于样本数据对总体进行推断的统计技术。它涉及比较两个假设，即原假设（H0）和备择假设（H1）。对于原假设（H0），没有显著差异或效应；相反，在备择假设（H1）中，存在显著差异或效应。

假设检验中会发生两种错误，即第一类错误和第二类错误。

当原假设为真但被拒绝时，发生第一类错误，这意味着假阳性。在这里，机器学习模型预测输出为正，而实际为负。犯第一类错误的概率是alpha或显著性水平。它是当原假设为真时拒绝原假设的最大可接受概率。显著性水平为0.05或5%。

当原假设未被拒绝但为假时——假阴性情况——发生第二类错误。在这种情况下，机器学习模型预测输出为负，而实际为正。Beta代表犯第二类错误的可能性。统计检验的功效，衡量当原假设为假时成功拒绝原假设的可能性，等于1 - beta。研究人员可以通过增加样本量或显著性水平来降低第二类错误的可能性。

# 单样本t检验

假设检验单样本的代码实现如下：

```python
from scipy import stats
```

```python
# 单样本t检验
t_statistic, p_value = stats.ttest_1samp(df['Unemployment rate'], 0.0)
print('t统计量：', t_statistic)
print('p值：', p_value)
```

结果：

t统计量：19.417670076487422
p值：2.32361093809253e-47

在单样本t检验中，t统计量值通过样本均值与假设的总体均值的差异程度来衡量。如果t统计量值大于临界值或p值<0.05，则我们拒绝原假设。相反，如果t统计量值小于临界值或p值>0.05，则我们未能拒绝原假设。在这种情况下，p值<0.05，因此我们拒绝原假设。

## 单样本独立t检验

独立样本t检验是一种参数检验，用于比较两个独立组的均值。它用于检验两组均值之间是否存在统计学上的显著差异。在这种情况下，我们创建一个包含两组和特定分数的数据框。然后，我们对两组中的数字进行分类，然后执行独立

```python
df = pd.DataFrame({
    'group': ['A', 'A', 'A', 'A', 'A', 'B', 'B', 'B', 'B', 'B'],
    'score': [371, 542, 275, 389, 2145, 1459, 153, 874, 321, 525]
})
group_A = df[df['group'] == 'A']['score']
group_B = df[df['group'] == 'B']['score']
```

```python
t_statistic, p_value = ttest_ind(group_A, group_B)
```

```python
print('t-statistic:', t_statistic)
print('p-value:', p_value)
```

结果：

```
t-statistic: 0.18480230929708708
p-value: 0.8579830736566254
```

在这种情况下，p值大于0.05，因此我们无法拒绝原假设。条件与单样本检验相同。

## 卡方检验

用于确定两个分类变量之间是否存在显著关系的统计检验称为卡方检验。它用于假设检验中，以根据特定假设比较观测数据与期望数据。

通过对比列联表中每个类别的观测频率与如果类别之间没有关联时我们预期的频率，生成卡方检验统计量。

代码实现如下：

```python
# 使用创建的虚拟数据进行卡方检验
from scipy.stats import chi2_contingency

# 样本数据框
data = {'Rain': ['Yes', 'No', 'Yes', 'No', 'Yes', 'No', 'Yes'],
        'Temperature': ['High', 'Low', 'High', 'High', 'Low', 'Low', 'High']}
df1 = pd.DataFrame(data)
#print(df1)

contingency_table = pd.crosstab(df1['Rain'], df1['Temperature'])
```

```python
chi2, p, dof, expected = chi2_contingency(contingency_table)
print('Chi-square statistic:', chi2)
print('p-value:', p)
```

获得的结果：
卡方统计量：0.10937499999999994
p值：0.7408568142938687

结果包含卡方统计量和p值。这里的p值 >= 0.05，因此我们无法拒绝原假设，并且通过卡方检验可知变量降雨和温度彼此独立。

## 方差分析

方差分析是用于检验两个或多个均值之间差异的统计方法。方差分析检验两个或多个总体均值相等的假设。方差分析通过比较不同因素水平下的响应变量均值来评估一个或多个因素的重要性。原假设指出所有总体均值相等，而备择假设指出至少有一个不同。

要执行方差分析，scipy库使用`f_oneway`函数，该函数执行单因素方差分析。使用包含A和B两组的数据框。

```python
df = pd.DataFrame({
    'group': ['A', 'A', 'A', 'A', 'A', 'B', 'B', 'B', 'B', 'B'],
    'score': [371, 542, 275, 389, 2145, 1459, 153, 874, 321, 525]
})
group_A = df[df['group'] == 'A']['score']
group_B = df[df['group'] == 'B']['score']

fvalue, pvalue = stats.f_oneway(group_A, group_B)
print(fvalue, pvalue)
```

结果：

```
0.03415189352153622 0.8579830736566272
```

方差分析的主要输出统计量是F值。它是组间变异性与组内变异性的比率。较大的F值表明组间差异更大，并表明自变量对因变量有显著影响。如果p值 < 0.05，则观察到的组均值差异不太可能是偶然发生的，可以拒绝组均值无差异的原假设。

在前面的代码结果中，p值 > 0.05，意味着可以接受原假设。

## 回归分析

回归分析是一种统计检验技术，帮助我们理解因变量与一个或多个自变量之间的关系。其基本思想是理解自变量是否能够预测因变量。让我们使用代码来理解相关的输出统计量。

```python
import statsmodels.api as sm
X = sm.add_constant(df['Population: Labor force participation (%)']) # 添加常数项
model = sm.OLS(df['Unemployment rate'], X).fit()
print_model = model.summary()
print(print_model)
```

在前面的代码中，我们试图理解劳动力参与率与失业率之间的关系。这里使用了`add_constant()`函数。OLS函数（普通最小二乘法）与`fit`方法一起用于创建模型。模型摘要如下：

```
OLS Regression Results
==============================================================================
Dep. Variable:       Unemployment rate   R-squared:                       0.186
Model:                            OLS   Adj. R-squared:                  0.182
Method:                 Least Squares   F-statistic:                     44.14
Date:                Wed, 30 Aug 2023   Prob (F-statistic):           3.05e-10
Time:                        19:47:25   Log-Likelihood:                -563.83
No. Observations:                 195   AIC:                             1132.
Df Residuals:                     193   BIC:                             1138.
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                       coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const               19.8782      2.003      9.926      0.000      15.928      23.828
Population: Labor force participation (%)  -0.2095      0.032     -6.643      0.000      -0.272      -0.147
==============================================================================
Omnibus:                       78.547   Durbin-Watson:                   1.896
Prob(Omnibus):                  0.000   Jarque-Bera (JB):              222.298
Skew:                           1.740   Prob(JB):                     5.35e-49
Kurtosis:                       6.904   Cond. No.                         405.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

图5.23：回归模型摘要

输出统计量包括R平方、F统计量、对数似然、系数、p值和调整后的R平方。输出统计量定义如下：

系数：在这种情况下，系数是常数和劳动力参与率，它们代表在假设所有其他变量保持不变的情况下，自变量每变化一个单位时因变量的变化。如果系数在统计上显著，则该变量可以称为模型中的良好预测因子。

t统计量：该值由系数除以其标准误计算得出。较大的t统计量值证明它反对原假设（即系数为零，或自变量对因变量没有影响）。

p值：较小的p值（通常 < 0.05）证明有证据反对原假设，并且也表明自变量（劳动力参与率）是模型中的良好预测因子。

F统计量：该数字评估回归模型的整体显著性。它将没有预测变量的模型与实际模型进行对比。如果F统计量的p值较低，则拒绝原假设（即没有预测变量的模型与完整模型一样好地拟合数据），表明至少有一个预测变量与因变量密切相关。

R平方统计量：R平方统计量说明了因变量方差中可由自变量解释的百分比。如果R平方值接近1，则模型可能解释了因变量方差的很大一部分。

## ADF检验统计量

增广迪基-福勒检验是一种统计检验，用于确定给定时间序列是否平稳，我们将在[第6章：时间序列](第6章：时间序列)中进一步探讨这一点。ADF检验统计量是一个负数，如果它更偏向负侧，则拒绝原假设的概率更高，并且时间序列是平稳的概率也更高。代码实现如下：

## 统计分析库

统计分析库是一组内置函数，用户可利用它们进行更深入的数据分析。这些库包含预先编写的代码以执行特定任务。用于统计分析的相关库包括 Pandas、Numpy、scipy、statsmodel、scikit-learn、PyMC3、Pingouin 和 PyStan。由于我们在前面章节以及本章中已频繁使用 Pandas 和 Numpy，此处将不再赘述，转而简要介绍其他库。

## Scipy

Scipy 库基于 Numpy 构建，提供了更多统计与科学计算功能。它适用于复杂的统计分析，包含优化、统计函数、信号处理、线性代数、文件输入/输出以及一些特殊函数等模块。

## Statsmodels

Statsmodels 是一个完整的统计建模与检验库。它提供了广泛的统计功能，例如用于将模型拟合到数据的普通最小二乘函数、拟合后获取结果摘要、互相关函数等。此外，它还具备模型可视化和诊断能力。

## Scikit-learn

Scikit-learn 是一个机器学习库，同时也包含统计功能。这些功能包括：用于将数据集划分为训练集和测试集的 `train_test_split()` 函数、用于将模型拟合到数据的 `model.fit()`、用于对给定数据进行预测的 `model.predict()`、用于计算分类算法在给定测试数据和标签上平均准确率的 `model.score()`、用于通过超参数调优提升模型性能的 `GridSearchCV()`、用于通过将数据集划分 k 次并训练和测试模型 k 次来计算交叉验证分数的 `cross_val_score()`，以及用于发现最终结果中分类不匹配从而评估模型性能的 `confusion_matrix()`。

## PyMC3

PyMC3 是一个支持贝叶斯推断的概率编程库。它允许灵活指定概率模型，并使用马尔可夫链蒙特卡洛（MCMC）采样进行贝叶斯推断。PyMC3 能够估计后验分布并量化不确定性。常用函数如下：

- `pm.Model()` 用于实例化模型，
- `pm.Normal()` 用于创建正态随机变量，
- `pm.HalfNormal()` 用于定义半正态随机变量，
- `pm.sample()` 用于使用 MCMC 从后验分布中抽取样本，
- `pm.traceplot()` 用于绘制模型参数的后验分布和样本路径，
- `pm.summary()` 用于生成常见后验统计量的文本输出。

https://sjster.github.io/introduction_to_computational_statistics/docs/Production/PyMC3.html

## Pingouin

Pingouin 是一个基于 Python 3 编写的统计包，依赖于 Pandas 和 Numpy。它执行简单和复杂的统计运算，通常用于提供比 scipy 和 statsmodels 更详细的统计输出。Pingouin 中的一些统计函数包括：

- `pg.ttest()` 输出 T 值、p 值、自由度、效应量（Cohen's d）、统计功效和贝叶斯因子（BF10），
- 方差分析（ANOVA），其中使用 `dframe.anova()` 函数，
- `dframe.pairwise_corr()` 用于成对相关分析，
- 偏相关分析，使用 `dframe.pcorr()` 函数，
- 使用 `.normality()` 函数检验数据的正态性。

## PyStan

PyStan 是一个用于贝叶斯推断的工具，具有名为 Stan 的 Python 接口。Stan 是一个用于高性能统计计算和统计建模的前沿框架。在社会科学、工程和商业的众多领域，PyStan 被用于统计建模、数据分析和预测。常用函数包括：用于编译 Stan 模型的 `StanModel()`、用于从模型中抽取样本的 `sampling()`、用于从拟合对象中提取样本的 `extract()`、用于将拟合对象转换为 pandas 数据框的 `to_frame()`，以及用于构建 Stan 模型的 `build()`。

这些库提供了大量工具和函数，以支持统计分析的各个方面。它们简化了统计方法的实现，提供了高效的计算，并增强了对数据的探索和理解。通过利用这些库，分析师和数据科学家可以执行稳健的统计分析，并从数据中得出有意义的见解。

## 确定变量间的关系

统计分析有助于确定变量之间的关系。变量之间存在相关性和依赖性，以理解它们如何相互作用和影响。相关分析、回归分析和各种假设检验技术可用于理解这些关系的重要性。

在相关分析中，我们理解变量之间直接或间接的关系以及关系的强度。数值变量之间可能存在高度正相关、高度负相关，或完全不相关。

回归分析有助于确定目标变量与一个或多个自变量之间的关系。它使我们能够理解改变自变量对因变量的影响。回归分析有助于预测因变量，识别目标变量预期值与观测值之间的误差，并检验关系的方向和强度。

当检验分类变量与连续因变量之间的关系时，使用方差分析（ANOVA）。它有助于确定因变量的均值在自变量的多个类别之间是否存在显著差异。ANOVA 有助于确定哪些组在统计上彼此不同，并阐明分类变量的影响。

使用这些检验之一也有助于通过比较特征之间的关系来确定数据中相关和不相关的特征。可以移除多重共线性特征。

## 对未来事件进行预测

统计分析帮助我们基于历史数据和提取的模式进行未来预测。这涉及使用预测建模技术和统计算法来预测未来事件。时间序列分析、回归分析和机器学习算法可用于预测建模。

时间序列分析用于基于历史时间数据预测事件。它使用趋势、季节性等进行准确预测。ARIMA、SARIMA、指数平滑等算法可用于预测。这在金融领域被广泛用于预测未来股票价格并规划投资。在销售领域，公司试图预测销售数字以规划未来投资。通过这种方式，他们不仅可以关注自己的产品，还可以吸引新客户并留住老客户。时间序列预测有广泛的应用，我们可以在下一章进一步探讨。

如前所述，回归分析检验自变量与目标变量之间的关系。回归模型的参数可以调整以获得目标变量的预测值。

## 结论

统计数据分析是一个广阔的领域，本章通过一个国家的使用案例，介绍了各种统计检验技术和分布。它还解释了当今行业中使用的一些相关统计库和函数。我们需要探索、深入挖掘并尝试各种真实世界的数据集，以提高我们的统计检验技能并打下坚实的基础。祝分析愉快！

至此，统计数据分析章节结束。在下一章中，我们将理解和探索时间数据以预测未来事件。我们将学习趋势、季节性、因果关系等概念，并使用各种算法进行实践，以及在它们之间进行比较分析。此外，还有一些性能指标可以帮助检查时间序列模型的性能，以及在这种情况下哪些算法表现更好。我们将使用一个真实案例来进行这些操作。

## 参考文献

正态分布参考：
https://numpy.org/doc/stable/reference/random/generated/numpy.random.normal.html

均匀分布参考：https://sid-sharma1990.medium.com/probability-distributions-1-uniform-distribution-f75cd22ebf0a

泊松分布参考：
https://medium.com/@snehabajaj108/the-poisson-exponential-distribution-using-python-2e9959fdcbbc7

Lambda分布参考：
https://www.datacamp.com/tutorial/probability-distributions-python
https://medium.datadriveninvestor.com/mathematics-for-machine-learning-part-5-8df72392ec10

二项分布：
https://github.com/mandliya/ml/blob/master/maths/Probability/Probability.ipynb
https://stackoverflow.com/questions/69290701/difference-between-scipy-stats-binom-and-np-random-binomial

## 关键词

统计分析，变量转换，变量选择，统计检验，数据可视化，偏度，直方图，概率分布，正态分布，假设检验，方差分析，t检验，卡方检验，单样本t检验，回归，statsmodels，scipy

# 第6章

## 时间序列分析与预测

## 引言

时间序列分析与预测领域对于理解和预测时间数据中的模式至关重要。在本章中，我们将从平稳性、自相关、偏自相关、残差、季节性以及其他重要算法等概念开始，探索相关的概念和技术。我们将研究时间序列数据，并探索自回归（AR）、ARIMA、SARIMA、FBprophet和LSTM（长短期记忆网络）等各种算法，并对它们进行比较分析。还有一些性能指标，如均方误差（MSE）、均方根误差（RMSE）、平均绝对误差（MAE）等，我们将使用这些指标来比较模型。我们还将使用一些真实案例，如销售数据、股票数据和天气数据，来联系实际的时间序列预测是如何工作的。

## 结构

在本章中，我们将讨论以下主题：

- 理解时间序列分析与预测
- 时间序列分析与预测的重要性
- 时间序列分析
- 时间序列数据的类型
- 平稳性与非平稳性
- 趋势、季节性和噪声
- 自相关与偏自相关
- 白噪声
- 时间序列数据可视化
- 时间序列预测
- 简单移动平均
- 指数平滑
- 自回归（AR）
- ARIMA
- FbProphet
- 用于时间序列预测的深度学习（CNN和LSTM）
- 时间序列预测模型的评估
- 探索模型中的参数
- 衡量模型准确性的性能指标
- 自动时间序列库

## 理解时间序列分析与预测

时间序列分析是处理时间或趋势分析的统计技术。它提供了数据之间额外的信息源和依赖关系。它可以应用于股票市场分析、经济预测、销售预测分析、天气预测和预算分析等。线性回归模型和自回归积分移动平均（ARIMA）模型是主要用于预测相关数据的模型。ARIMA模型利用过去的数据进行未来预测。存在各种隐藏的趋势和模式，如季节性、趋势和滞后，这些有助于利用数据，从而可以得出更多的推论，使预测结果变得更容易。

时间序列分析帮助我们理解数据特定行为背后的原因。另一方面，预测有助于在拥有过去数据的情况下理解未来可能发生什么。例如，从时间域的销售数据中，我们可以推断出哪些产品购买量更大，哪些产品是捆绑购买的，用户在节日季节如何购买，比如购买衣服和配饰，或者只买衣服而较少购买配饰，等等。这为时间序列预测铺平了道路，数据分析师和数据科学家可以预测买家在下一季购买产品时将遵循哪种模式，哪些产品可能卖得更多，哪些产品可能卖得更少，等等。

在本章中，我们将深入挖掘数据中的各种潜在模式，并使用各种时间序列建模技术进行探索。我们还将利用一些自动时间序列Python库来推进案例研究。

## 时间序列分析与预测的重要性

时间序列分析和预测在金融、保险、社会科学、供应链、气候等多个领域都非常重要。智能决策和战略规划是完美分析和预测的结果。无论是预测特定商店的未来销售额，还是股票市场预测，或者预测与天气相关的活动，预测和时间序列分析都至关重要。

时间序列分析和预测还有助于理解和建模动态系统。时间序列模型捕捉数据中的时间依赖性，从而描述、解释和预测系统的动态。这些模型帮助我们理解系统的行为及其对各种因素的响应。

总之，时间序列分析和预测是理解和预测时间数据的强大工具。它们提供了关于数据中模式、趋势和动态的宝贵见解，这对于智能决策和战略规划至关重要。随着时间序列数据的数量和复杂性不断增长，时间序列分析和预测的重要性只会增加。

## 时间序列分析

我们可以基于多种特征进行时间序列分析，例如数据是否平稳、理解数据中的趋势、季节性和噪声、自相关、白噪声，以及可视化时间序列数据。这些属性在我们尝试探索时间序列数据时至关重要，它们为我们提供了通过常规方法无法搜索到的隐藏模式和见解。

## 时间序列数据的类型

时间序列数据可以根据观测值的类型和时间间隔的规律性进行分类。不同类型的时间序列数据如下：

- 单变量时间序列数据：这种数据具有按时间顺序记录的单个（变量）观测值。一个完美的例子可以是商店中某个产品的每日销售数据记录。
- 多变量时间序列数据：顾名思义，这种数据涉及多个属性。当前数据不仅依赖于过去的数据，还依赖于其他变量。例如，特定产品的销售数据、某些相关产品的销售数据，比如如果一个人买了板球拍，那么他/她也可能买板球、三柱门、击球手佩戴的护具等。考虑季节性数据也可以作为例子，客户在一年中的特定时间根据某个节日购买特定产品。客户在特定场合购买多种产品。
- 连续时间序列数据：这种数据在连续的时间间隔内具有连续的记录。例如，跟踪特定公司的股票市场数据。

离散时间序列数据：数据点出现在不同的时间点。例如，一天中特定小时的每日温度数据。

规则与不规则时间序列数据：对于规则时间序列数据，观测点以固定间隔记录，例如每30分钟、每小时、每天或每周。对于不规则时间序列数据，观测数据点以随机或不规则的时间间隔记录。例如，如果发生地震，数据点会在随机的时间间隔被记录。

事件时间序列数据：事件时间序列数据基于特定事件，数据点在事件发生的时间戳处记录。例如，地震数据或特定节日期间的产品购买数据。

度量时间序列：数据点基于度量指标以固定时间间隔收集。例如，每秒测量一次的系统CPU利用率构成一个度量时间序列。

面板数据：在面板数据中，也可以称为纵向或横截面时间序列数据，多个实体随时间被观测。例如，使用所有标普500公司全年的每日收盘价创建面板数据。

宽格式：在这种数据格式中，每个变量有单独的列，每行对应一个时间戳。在这种情况下，变量的数量较少。

长格式：在这种数据格式中，有许多行和许多变量。每个观测值由一个唯一的行表示，并且有单独的列用于时间戳、实体和其他变量值。

在接下来的小节中，我们将探讨平稳性、自相关、偏自相关、季节性、趋势、白噪声等概念，以及如增广迪基-富勒（ADF）检验等用于检验时间序列数据平稳性的测试。

## 平稳性与非平稳性

平稳时间序列是指其统计特性（如均值、方差等）随时间保持不变的时间序列。

强平稳性：该随机过程的无条件联合概率分布在过程进行中不会改变。因此，均值和方差等变量也随时间保持不变。例如，如果我们从时间序列中取任意两部分，它们应该具有相同的分布。

弱平稳性：当一个过程表现出弱平稳性时，均值、方差和自相关在整个过程中保持一致。对于弱平稳时间序列，可以考虑股票价格数据的每日变化。实际价格可能会波动，但从一天到下一天的变化或回报可能具有恒定的均值和方差。

依赖于时间的非平稳序列在建模时间序列时需要考虑太多参数，因此平稳性至关重要。非平稳序列可以使用函数轻松转换为平稳序列。

相反，非平稳性指的是统计特性随时间变化的时间序列。

要检查给定的时间序列是否平稳，有几种方法，包括：

-   目视检查：绘制时间序列数据并目视检查其趋势、季节性或统计特性随时间的变化。这可以包括绘制序列本身、滚动均值或自相关函数。
-   增广迪基-富勒（ADF）检验：ADF检验是一种统计分析，用于确定时间序列是否包含单位根，单位根表示非平稳性。它将时间序列具有单位根因此是非平稳的零假设与平稳性的备择假设进行对比。如果检验统计量小于临界值，则拒绝零假设并表明平稳性。该检验已在第5章：统计检验中展示。

在我们深入探讨ADF检验和对各个参数及输出值的分析之前，让我们先了解一下数据集。该数据集来自UC Irvine数据仓库。它包含使用多传感器设备在意大利城市记录的每小时响应数据。数据以Excel格式存在。我们将其转换为数据框。数据的顶部如图6.1所示。数据记录于2004年3月至2005年2月，使用化学传感器设备测量空气质量。记录了CO、非甲烷烃、苯、总氮氧化物和二氧化氮的平均浓度。

| 日期 | 时间 | CO(GT) | PT08.S1(CO) | NMHC(GT) | C6H6(GT) | PT08.S2(NMHC) | NOx(GT) | PT08.S3(NOx) | NO2(GT) | PT08.S4(NO2) | PT08.S5(O3) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2004-03-10 | 18:00:00 | 2.6 | 1360.00 | 150 | 11.881723 | 1045.50 | 166.0 | 1056.25 | 113.0 | 1692.00 | 1267.50 |
| 2004-03-10 | 19:00:00 | 2.0 | 1292.25 | 112 | 9.397165 | 954.75 | 103.0 | 1173.75 | 92.0 | 1558.75 | 972.25 |
| 2004-03-10 | 20:00:00 | 2.2 | 1402.00 | 88 | 8.997817 | 939.25 | 131.0 | 1140.00 | 114.0 | 1554.50 | 1074.00 |
| 2004-03-10 | 21:00:00 | 2.2 | 1375.50 | 80 | 9.228796 | 948.25 | 172.0 | 1092.00 | 122.0 | 1583.75 | 1203.25 |
| 2004-03-10 | 22:00:00 | 1.6 | 1272.25 | 51 | 6.518224 | 835.50 | 131.0 | 1205.00 | 116.0 | 1490.00 | 1110.00 |

图6.1：数据框的前五行

日期和时间戳变量被合并，然后转换为日期时间数据类型。

```python
df['DateTime'] = df['Date'].astype(str) + ' ' + df['Time'].astype(str)
df['DateTime'] = pd.to_datetime(df['DateTime'])
```

```python
#transforming DateTime column into index
df = df.set_index('DateTime')
```

图6.2：转换后的数据，日期时间列作为索引

前面的截图显示了转换为日期时间数据类型的数据，并将其作为索引，以便于后续更好的数据分析和预测。

现在我们将探索使用Python进行ADF检验的代码片段。使用statsmodels包导入adfuller函数。

```python
from statsmodels.tsa.stattools import adfuller
```

```python
# Perform Augmented Dickey-Fuller test
result = adfuller(df["NO2(GT)"])
```

```python
# Extract the p-value from the test result
p_value = result[1]
```

```python
# Check if the series is stationary based on the p-value

if p_value < 0.05:
    print("The time series is stationary.")
else:
    print("The time series is non-stationary.")
```

数据框是df，NO2(GT)是二氧化氮气体的记录变量。我们将使用p值检验技术来推断数据是否平稳。在这种情况下，p值 < 0.05，这表明可以拒绝零假设，推断NO2(GT)数据是平稳的。

## 趋势、季节性和噪声

时间序列中的季节性指的是在一年中某些固定间隔发生的变化。任何在一年内发生的可预测模式都可以称为季节性。季节性发生在电子商务领域、销售领域、金融股票价格领域、交通领域、气候变化等不同类型的数据集中。季节性可以是加法和乘法的。在加法季节性中，随时间的变化在绝对值上具有相同的幅度。在乘法季节性中，变化随时间增加或减少。

时间序列有三个组成部分：季节性、趋势和噪声。这些可以使用statsmodels库中的seasonal_decompose()函数找到。季节性、趋势和残差的代码片段如下：

```python
from statsmodels.tsa.seasonal import seasonal_decompose
```

```python
# assuming ‘df’ is your DataFrame and ‘time_series_column’ is the column with the time series data
decomposed = seasonal_decompose(df['NO2(GT)'],model='additive',
extrapolate_trend='freq', period=1)
decomposed.plot()
plt.show()
```

```python
trend = decomposed.trend
seasonal = decomposed.seasonal
```

```python
residual = decomposed.resid
```

使用了seasonal_decompose()函数，并使用了加法季节性，这意味着随时间的变化在绝对值上具有相同的幅度。在乘法季节性中，变化随时间增加或减少。所有图表如下所示：

## 自相关与偏自相关

自相关和偏自相关是识别时间序列数据模式的两个工具。它有助于识别数据中的模式和依赖关系。

## 自相关

自相关是一种统计关系，它给出了时间序列数据与其自身滞后值之间的相关性。它衡量当前值与前一个值的偏离程度。

例如，有一个每日降雨量测量（假设单位为厘米）的时间序列，今天的降雨量水平的自相关与昨天的水平、前天的水平等相关。如果自相关性高，那么连续几天的降雨量水平必然相似。

代码片段如下：

```python
# NO2水平的自相关
plot_acf(df["NO2(GT)"],lags=20,title="NO2")
plt.show()
```

使用了`plot_acf()`函数，并设置了20个滞后阶数。

相关性结果显示，前几个滞后阶数具有高且正的相关值，并且在统计上是显著的，因为它穿过了阴影线，这意味着NO2水平在几天内保持不变。相关值从第0阶滞后到第5阶滞后持续下降，并保持在...

## 偏自相关

偏自相关是衡量时间序列观测值之间在调整了其他更短滞后项存在后的相关性，这些观测值之间相隔k个时间单位。

在偏自相关中，计算的是滞后值与观测值之间的直接关系。代码片段如下：

```python
# NO2水平的偏自相关
plot_pacf(df["NO2(GT)"],lags=20)
plt.show()
```

使用了`plot_pacf()`函数，滞后阶数为...

前几个滞后阶数和值具有较高的相关值，并随着滞后阶数的增加而减小。

## 白噪声

白噪声是一种在所有频率上具有相等幅度的随机信号。它通常在信号处理和时间序列分析中用作参考或基线。在Python中，你可以使用各种库（如NumPy和Matplotlib）来生成和可视化白噪声。代码片段如下：

```python
import numpy as np
import matplotlib.pyplot as plt
```

```python
# 定义采样率和持续时间
sample_rate = 1000
duration = 1.0
```

```python
# 生成时间数组
t = np.arange(int(sample_rate * duration)) / sample_rate
```

```python
# 生成白噪声
noise = np.random.normal(0, 1, len(t))
```

```python
# 绘制白噪声
plt.plot(t, noise)
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.title('White Noise')
plt.show()
```

这段代码使用`arange`函数生成一个时间数组`t`来表示时间。然后，它使用NumPy的`random.normal`函数生成白噪声，该函数生成服从均值为0、标准差为1的高斯分布的随机数。最后，它使用Matplotlib的`plot`函数绘制白噪声。

生成的图显示了一个在所有频率上具有相等幅度的随机信号，代表白噪声。由于幅度是从随机正态分布中生成的，因此每次都会生成不同的模式。

白噪声本质上是随机的，没有任何特定的模式或趋势。它通常用作比较的参考信号，或作为模拟和...中的随机性来源。

## 可视化时间序列数据

数据框可以使用热力图表示，如图所示。然而，我们在前面的章节中也展示了NO2的季节性、趋势和残差的可视化表示。从热力图中，我们可以提取空气质量测量中其他实体之间的相关性。代码片段如下：

```python
f, ax = plt.subplots(figsize = (12,10))
sns.heatmap(df.corr(),
annot = True,
linecolor = 'r',
linewidths = .5,
fmt = '.1f',
ax = ax);
```

前面的代码使用Seaborn库和`heatmap()`函数来表示数据框。线条颜色为红色，`annot`参数设置为True。

## 数据的季节性、趋势和残差图

观测值、季节性、趋势和残差的所有图如图6.3所示。我们也可以使用以下代码片段观察单个图：

```python
level = decomposed.observed
level.plot();
```

NO2(GT)变量的观测值可视化如下。

时间序列数据中的趋势是递增或递减的模式。可以通过节日期间购买模式的递增趋势和正常期间的递减趋势来理解。此外，如果我们尝试与意大利城市空气质量水平的例子相关联，我们可以看到NO2水平从2004年11月到2005年3月呈上升趋势。代码片段如下：

```python
trend=decomposed.trend
trend.plot();
```

使用`trend`对象来查找时间序列的趋势。

趋势图显示在2004年4月至2005年9月之间有一致的图，并显示从2004年10月到2005年3月呈上升趋势。数据的季节性可以解释如下：

```python
seasonality = decomposed.seasonal
seasonality.plot();
```

使用`seasonal`对象来查找时间序列的季节性。

时间序列数据中没有季节性。时间序列数据的残差可以使用以下代码片段找到：

```python
residual = decomposed.resid
residual.plot();
```

使用`resid`对象来查找时间序列的残差。

对于残差，时间序列数据中存在随机变化，但如图所示，时间序列数据中没有变化。我们可以将观测值、趋势、季节性和残差这四个组成部分连接成一个数据框。

```python
component = pd.concat([level, trend, seasonality, residual],axis=1)
component.head(10)
```

使用`concat`函数组合所有四个组成部分，数据框的前10条记录如图6.8所示。

| 日期时间 | NO2(GT) | 趋势 | 季节性 | 残差 |
|---|---|---|---|---|
| 2004-03-10 18:00:00 | 113.0 | 113.0 | 0.0 | 0.0 |
| 2004-03-10 19:00:00 | 92.0 | 92.0 | 0.0 | 0.0 |
| 2004-03-10 20:00:00 | 114.0 | 114.0 | 0.0 | 0.0 |
| 2004-03-10 21:00:00 | 122.0 | 122.0 | 0.0 | 0.0 |
| 2004-03-10 22:00:00 | 116.0 | 116.0 | 0.0 | 0.0 |
| 2004-03-10 23:00:00 | 96.0 | 96.0 | 0.0 | 0.0 |
| 2004-03-11 00:00:00 | 77.0 | 77.0 | 0.0 | 0.0 |
| 2004-03-11 01:00:00 | 76.0 | 76.0 | 0.0 | 0.0 |
| 2004-03-11 02:00:00 | 60.0 | 60.0 | 0.0 | 0.0 |
| 2004-03-11 03:00:00 | -200.0 | -200.0 | 0.0 | 0.0 |

观测值是趋势、季节性和残差这三个组成部分。连接后的数据有前10行，在数据开始时没有季节性，但如果我们进一步探索，数据中可能存在季节性。

所有四个组成部分都以图形方式显示。时间序列数据的季节性可以帮助提高预测模型的准确性，并做出更准确的...

## 时间序列预测

时间序列预测是对各类数据集的结果进行预测，例如，特定公司的销售预测和股票价格预测。这将帮助投资者了解公司在股票市场的表现，从而做出明智的决策；天气预测可以预报近期可能发生的自然灾害等等。我们将研究各种预测模型，并将其应用于示例数据集，以了解它们的表现。一些时间序列预测模型包括简单移动平均（SMA）、指数平滑、自回归、移动平均、ARMA、ARIMA，以及一些深度学习模型。

## 简单移动平均

简单移动平均（SMA）是一种时间序列预测模型，它使用时间序列中一组数据点在一段时间内的平均值。这里，取一个数据点窗口，该窗口从原始数据点集合中移动。它被称为移动平均，是因为新的数据点出现，使得旧的数据点消失，不再用于计算。它是现有预测算法中最基础的一种，确实有助于揭示数据中的潜在趋势。

在下面的代码片段中，我们将探索SMA模型，并可视化预测值。

```
train_size = int(len(df) * 0.7)
train_set, test_set = df[:train_size], df[train_size:]
#Simple Moving Average
#https://www.kaggle.com/code/gauravduttakiit/timeseries-forecasting-
with-simple-moving-average
y_observed_sma = df[“NO2(GT)”].copy()
ma_window = 3
y_observed_sma[‘sma_forecast’] =
df[“NO2(GT)”].rolling(ma_window).mean()
y_observed_sma[‘sma_forecast’][train_size:] =
y_observed_sma[‘sma_forecast’][train_size-1]
plt.figure(figsize=(20,5))
plt.grid()
plt.plot(train_set[‘NO2(GT)’], label=’Train’)
plt.plot(test_set[‘NO2(GT)’], label=’Test’)
plt.plot(y_observed_sma[‘sma_forecast’], label=’Simple moving average forecast’)

plt.legend(loc=’best’)
plt.title(‘Simple Moving Average Method’)
plt.show()
```

前面的代码使用了基于70:30比例划分的训练集和测试集。训练数据占数据的70%，测试数据占30%。使用了`rolling()`函数，窗口大小为3天，意味着对于时间序列中的每个点，使用过去3天的观测值。窗口大小参数可以根据需要进行更改，我们可以根据需求观察变化。较小的窗口大小会非常紧密地跟踪数据，也能捕捉到波动；相反，较大的窗口大小则不会紧密跟踪数据，具有更平滑的通用趋势。

使用matplotlib函数可视化了观测数据和预测数据。

图6.13：SMA模型的可视化

蓝线是训练数据，橙线是测试数据，黄线是简单移动平均预测值。

## 指数平滑

指数平滑是一种时间序列预测模型，它计算过去数据点的加权平均值，权重随着数据点变旧而呈指数级下降。最新的观测值比旧的观测值被赋予更高的重要性。

指数平滑方法有不同的类型，例如简单指数平滑、双重指数平滑（也称为霍尔特方法）和三重指数平滑（也称为霍尔特-温特斯方法）。

我们将通过以下代码来理解指数平滑时间序列模型的实现。

```
from statsmodels.tsa.api import SimpleExpSmoothing
#https://analyticsindiamag.com/hands-on-guide-to-time-series-analysis-
using-simple-exponential-smoothing-in-python/

#First Model
model1 =
SimpleExpSmoothing(df[‘NO2(GT)’]).fit(smoothing_level=0.2,optimized
=False)
model_fit1 = model1.forecast(3).rename(‘alpha=0.2’)

#Second Model
model2 =
SimpleExpSmoothing(df[‘NO2(GT)’]).fit(smoothing_level=0.8,optimized
=False)
model_fit2 = model2.forecast(3).rename(‘alpha=0.8’)

#Third Model
model3 = SimpleExpSmoothing(df[‘NO2(GT)’]).fit()
model_fit3 =
model3.forecast(3).rename(‘alpha=%s’%model3.model.params[‘smoothin
g_level’])

#After creating the models we visualize the plots

ax = df[‘NO2(GT)’].plot(marker=‘o’, color=‘black’, figsize=(12,8),
legend=True)

#Plot for alpha =0.2
model_fit1.plot(marker=‘+’, ax=ax, color=‘red’, legend=True)
model1.fittedvalues.plot(marker=‘+’, ax=ax, color=‘blue’)

#Plot for alpha = 0.8
model_fit2.plot(marker=‘o’, ax=ax, color=‘blue’, legend=True)
model2.fittedvalues.plot(marker=‘o’, ax=ax, color=‘red’)

#Plot for alpha=Optimized by the statsmodel
model_fit3.plot(marker='*', ax=ax, color='green', legend=True)
model3.fittedvalues.plot(marker='*', ax=ax, color='green')
plt.show()
```

图6.14：指数平滑模型及其不同alpha值预测的可视化

我们通过改变alpha参数（0.2、0.8和优化模型）来使用指数平滑模型。接近0的值意味着过去的观测值权重更高，接近1的值意味着当前观测值权重更高，即当前观测值对预测的影响更大。这里有三个模型和可视化。我们使用`SimpleExpSmoothing`函数，`smoothing_level`是平滑参数，步数是预测的步数。平滑参数被更改为0.8，优化值为0.50。

## 自回归（AR）

自回归（AR）模型用于建模和预测时间序列数据。一个n阶的AR模型是一种时间序列模型，它使用前一个时间戳的数据点作为回归方程的输入，以预测下一步。

在AR(n)模型中，预测变量是前n个数据的线性函数。例如，一个AR(1)模型将是：

Yt = α + β*Y(t-1) + εt

这里，Yt是时间戳t的输出，α是常数，β是前一个值的系数，εt是误差。

以下代码片段演示了阶数为(1,0,0)的AR(1)模型。

```
from statsmodels.tsa.arima.model import ARIMA
# Fit the AR model (let's assume we're fitting an AR(1) model)
model = ARIMA(df[<NO2(GT)>], order=(1, 0, 0))
model_fit = model.fit()
# Make a forecast
forecast = model_fit.forecast(steps=5)
print(<Forecast: , forecast)
```

输出：

```
Forecast: 2005-04-04 15:00:00   147.587421
2005-04-04 16:00:00   131.166890
2005-04-04 17:00:00   117.760660
2005-04-04 18:00:00   106.815399
2005-04-04 19:00:00    97.879349
Freq: H, Name: predicted_mean, dtype: float64
```

ARIMA模型是从statsmodels库导入的。这里使用了ARIMA（自回归积分移动平均）模型和`forecast()`方法。预测是针对接下来的5个时间步进行的。

如果我们使用`model_fit.summary()`方法观察模型，会得到如下结果：

## SARIMAX 结果

| 因变量： | NO2(GT) | 观测数量： | 9357 |
| :--- | :--- | :--- | :--- |
| 模型： | ARIMA(1, 0, 0) | 对数似然值 | -53459.778 |
| 日期： | 2023年9月24日，星期日 | AIC | 106925.555 |
| 时间： | 12:01:20 | BIC | 106946.987 |
| 样本： | 2004-03-10 | HQIC | 106932.834 |
| | - 2005-04-04 | | |
| 协方差类型： | opg | | |

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 常数项 | 58.1359 | 8.426 | 6.900 | 0.000 | 41.622 | 74.650 |
| ar.L1 | 0.8164 | 0.011 | 73.742 | 0.000 | 0.795 | 0.838 |
| sigma2 | 5371.0784 | 77.770 | 69.063 | 0.000 | 5218.651 | 5523.506 |

| Ljung-Box (L1) (Q): | 680.10 | Jarque-Bera (JB): | 29184.65 |
| :--- | :--- | :--- | :--- |
| Prob(Q): | 0.00 | Prob(JB): | 0.00 |
| 异方差性 (H): | 1.13 | 偏度： | -0.95 |
| Prob(H) (双侧): | 0.00 | 峰度： | 11.44 |

图6.15：自回归模型的摘要

模型摘要的P值为0，小于0.05，表明NO2水平变量是平稳的。

## ARIMA

ARIMA（自回归积分移动平均）是一种时间序列预测模型，包含三个组成部分：自回归（AR）指当前观测值基于先前数据点计算得出；积分（I）指使时间序列平稳所需的非季节性差分次数；移动平均（MA）给出先前滞后误差的线性组合。

ARIMA模型通常表示为ARIMA(p,d,q)，其中p是AR项的阶数，d是使时间序列平稳所需的差分次数，q是MA项的阶数。

我们将学习如何选择p和q的值，并通过参数构建ARIMA模型。由于数据已经平稳，我们将不再进行ADF检验。我们将对数据进行自相关和偏自相关分析，分别确定q和p的值。为确定d的值，我们使用差分技术。相关代码如下：

```python
plt.rcParams.update({'figure.figsize':(9,7), 'figure.dpi':120})
# Original Series
#https://analyticsindiamag.com/quick-way-to-find-p-d-and-q-values-for-arima/
fig, (ax1, ax2, ax3) = plt.subplots(3)
ax1.plot(df['NO2(GT)']); ax1.set_title('Original Series');
ax1.axes.xaxis.set_visible(False)
# 1st Differencing
ax2.plot(df['NO2(GT)'].diff()); ax2.set_title('1st Order Differencing');
ax2.axes.xaxis.set_visible(False)
# 2nd Differencing
ax3.plot(df['NO2(GT)'].diff().diff()); ax3.set_title('2nd Order Differencing')
plt.show()
```

原始NO2水平变量与一阶差分和二阶差分一起绘制。主要目标是确定使差分水平噪声较小的d的最优值。上述代码的绘图如下。

![](img/047682dbefd0f3ef8657502a0801d589_368_0.png)

图6.16：用于确定d的NO2水平变量差分图

从上述图中，我们可以观察到一阶和二阶差分图看起来非常相似，因此我们无法完全确定是取1还是2，但让我们先固定d为一阶差分，之后我们也可以尝试二阶差分。

自相关图也用于检查原始图上的差分值。

```python
from statsmodels.graphics.tsaplots import plot_acf
fig, (ax1, ax2, ax3) = plt.subplots(3)
plot_acf(df['NO2(GT)'], ax=ax1)
plot_acf(df['NO2(GT)'].diff().dropna(), ax=ax2)
plot_acf(df['NO2(GT)'].diff().diff().dropna(), ax=ax3)
```

plot_acf()函数用于进行一阶和二阶差分。

![](img/047682dbefd0f3ef8657502a0801d589_369_0.png)

图6.17：一阶差分和二阶差分的ACF图

为确定p的值，我们需要使用偏自相关（PACF）。偏自相关函数图可用于绘制时间序列与其滞后之间的相关性，同时忽略其他中间滞后。此图将让我们了解自回归部分中不必要的滞后。代码片段如下：

https://analyticsindiamag.com/quick-way-to-find-p-d-and-q-values-for-arima/

```python
from statsmodels.graphics.tsaplots import plot_pacf
plot_pacf(df['NO2(GT)'].diff().dropna())
```

plot_pacf()函数用于执行偏自相关函数。

![](img/047682dbefd0f3ef8657502a0801d589_371_0.png)

图6.18：偏自相关图

我们可以将p的值取为1，因为第二个滞后比第一个滞后表现更好，且在限制范围内。不过，如果我们仔细观察，第五个滞后比前四个滞后都表现更好，因此我们也可以考虑将p取为5。

为确定q的值，我们需要使用自相关（ACF）。它帮助我们理解从平稳序列中消除自相关所需的移动平均量。代码如下：

```python
plot_acf(df['NO2(GT)'].diff().dropna())
```

plot_acf()函数用于对NO2水平变量执行ACF图操作。ACF图如下：

![](img/047682dbefd0f3ef8657502a0801d589_372_0.png)

图6.19：自相关图

这里我们可以观察到有两个滞后超出了显著性限制，因此q的最优值可以取为2。

接下来，我们使用p = 1, d = 1, 和 q = 2的值构建ARIMA模型。

```python
# Fit the AR model (let's assume we're fitting an AR(1) model)
model = ARIMA(df['NO2(GT)'], order=(1, 1, 2))
model_fit = model.fit()
# Make a forecast
forecast = model_fit.forecast(steps=5)
print('Forecast:', forecast)
```

输出：

```
Forecast: 2005-04-04 15:00:00    156.726490
2005-04-04 16:00:00    152.392795
2005-04-04 17:00:00    148.767562
2005-04-04 18:00:00    145.734973
2005-04-04 19:00:00    143.198144
Freq: H, Name: predicted_mean, dtype: float64
```

模型已为接下来的五个步骤创建。接下来，我们使用model_fit.summary()函数观察模型的摘要。

```python
model_fit.summary()
```

## SARIMAX 结果

| 因变量： | NO2(GT) | 观测数量： | 9357 |
| :--- | :--- | :--- | :--- |
| 模型： | ARIMA(1, 1, 2) | 对数似然 | -52756.665 |
| 日期： | 2023年9月24日，星期日 | AIC | 105521.329 |
| 时间： | 18:16:42 | BIC | 105549.905 |
| 样本： | 2004年3月10日 - 2005年4月4日 | HQIC | 105531.034 |
| 协方差类型： | opg | | |

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ar.L1 | 0.8365 | 0.015 | 54.101 | 0.000 | 0.806 | 0.867 |
| ma.L1 | -1.3401 | 0.018 | -73.473 | 0.000 | -1.376 | -1.304 |
| ma.L2 | 0.3652 | 0.015 | 24.210 | 0.000 | 0.336 | 0.395 |
| sigma2 | 4626.8545 | 29.347 | 157.661 | 0.000 | 4569.336 | 4684.373 |

| Ljung-Box (L1) (Q): | 2.44 | Jarque-Bera (JB): | 57442.17 |
| :--- | :--- | :--- | :--- |
| Prob(Q): | 0.12 | Prob(JB): | 0.00 |
| 异方差性 (H): | 1.09 | 偏度： | -2.37 |
| Prob(H) (双侧): | 0.01 | 峰度： | 14.18 |

图6.20：模型摘要

p值仍然是0，AIC值从之前的模型（106925）降低到105521。

我们也可以使用p = 1, d = 2, 和 q = 2的值进行测试。

```python
# Fit the AR model (let's assume we're fitting an AR(1) model)
model = ARIMA(df['NO2(GT)'], order=(1, 2, 2))
model_fit = model.fit()
# Make a forecast
forecast = model_fit.forecast(steps=5)
print('Forecast:', forecast)
```

输出：

```
Forecast: 2005-04-04 15:00:00    167.111512
2005-04-04 16:00:00    167.054147
2005-04-04 17:00:00    167.054739
2005-04-04 18:00:00    167.061655
2005-04-04 19:00:00    167.069261
Freq: H, Name: predicted_mean, dtype: float64
```

预测值基本保持在167左右。模型摘要如下：

```python
model_fit.summary()
```

model_fit.summary()函数用于获取模型摘要，模型截图如下：

![](img/047682dbefd0f3ef8657502a0801d589_376_0.png)

图6.21：更改p、d和q值后的模型摘要

此模型中的P值 < 0.05，使其具有统计显著性，AIC值从之前的模型增加到105842。AIC是赤池信息准则，有助于解释线性回归的强度。它解释了拟合优度。较低的AIC意味着模型优于较高的AIC模型。

这里有一篇很好的文章来解释ARIMA模型参数。

https://analyzingalpha.com/interpret-arima-results

https://www.machinelearningplus.com/time-series/arima-model-time-series-forecasting-python/

预测图可以通过以下代码表示：

```python
# Actual vs Fitted
from statsmodels.graphics.tsaplots import plot_predict
plot_predict(model_fit, dynamic = False)
plt.show()
```

plot_predict()函数用于绘制预测值。

![](img/047682dbefd0f3ef8657502a0801d589_378_0.png)

图6.22：使用ARIMA模型的预测图

[OceanofPDF.com](http://OceanofPDF.com)

## FbProphet

FbProphet 是一种灵活高效的时间序列预测算法，基于加性模型，其中非线性趋势通过年度、每周和每日季节性进行拟合。它还将节假日因素纳入考量以执行预测操作。该算法基于贝叶斯方法，也为预测中的不确定性估计提供了空间。

https://pypi.org/project/fbprophet/

## 用于时间序列预测的深度学习（CNN 和 LSTM）

考虑到我们正在处理的数据类型和时间序列预测问题，使用卷积神经网络（CNN）和长短期记忆网络（LSTM）进行深度学习的时间序列预测非常有用。以下是 CNN 和 LSTM 算法在时间序列预测中的定义和应用。

卷积神经网络（CNN）是一类主要用于分析视觉数据的深度学习模型，但它们也可用于预测时间序列数据。CNN 被设计用于从输入数据中自动且自适应地学习特征的空间层次结构。

被称为长短期记忆网络（LSTM）的循环神经网络（RNN）架构被开发出来，以更精确地模拟时间序列及其长期依赖关系。由于 LSTM 具有反馈连接，与标准的前馈神经网络相比，它是一台“通用计算机”（它可以执行图灵机能执行的任何计算）。除了处理单个数据点（如图像）外，它还能处理整个数据序列，例如音频或视频。由于它能够将数据在“记忆”中保持很长时间，因此非常适合时间序列预测。

CNN-LSTM 模型是一种结合了 CNN 和 LSTM 优点的深度学习模型。CNN 擅长学习数据中的空间层次结构或空间关系，这使得它们非常适合时间序列数据，其中时间模式可以被视为“空间”模式。另一方面，LSTM 被设计用于通过存储过去数据点的信息来从数据序列中学习，这使得它们成为时间序列预测的理想选择。

## 时间序列预测模型的评估

评估时间序列预测模型是模型构建过程中的一个重要步骤。它有助于理解模型在进行未来预测时的性能和准确性。评估过程通常包括在训练集上训练一组模型，并在未见过的测试集上评估其准确性。有几种指标用于评估时间序列预测模型的性能，包括平均绝对百分比误差（MAPE）、平均误差（ME）、平均绝对误差（MAE）、平均百分比误差（MPE）、均方根误差（RMSE）、误差的一阶自相关（ACF1）、实际值与预测值之间的相关性（corr）、最小-最大误差（minmax）。

## 探索时间序列模型中的参数

时间序列模型是用于时间数据分析和预测的统计工具。这些模型基于这样的理念：数据点代表一系列随机变量的实现，表明存在一个潜在的随机过程。

当时间序列模型涉及各种参数时，我们需要针对模型和数据探索相关要点。其中一些如下：

-   趋势：趋势定义为时间序列中持续的上升或下降运动。趋势可以是概率性的或确定性的，识别数据中的趋势有助于揭示数据中的隐藏模式，用于长期分析和预测。
-   季节性：季节性主要指数据在时间上的季节性变化。在这种情况下，我们可以识别客户的购买模式，或一年中某些情况下股票价格的涨跌，或影响世界各地各种地方的气候变化。
-   属性之间的相关性：存在时间序列变量相关的情况。

ARIMA（自回归积分移动平均）模型具有 p（自回归阶数）、d（差分阶数）和 q（移动平均阶数）参数，这些参数被迭代地改变，我们可以构建更好的模型。

对于像 CNN（卷积神经网络）和 LSTM（长短期记忆网络）这样的深度学习模型，层数、每层的神经元数量、激活函数类型和学习率等参数是需要考虑的重要因素。

参数选择的过程本质上是迭代的。我们可能从一些参数的初始值开始，然后随着时间的推移迭代地改变以提高模型性能。

## 衡量模型准确性的性能指标

在时间序列预测的背景下，使用许多性能指标来评估模型的准确性。这些指标将预测值与观测值进行比较，并给出预测质量的定量度量。我们将讨论 MAPE、MAE、MSE 和 RMSE 如下：

-   平均绝对百分比误差（MAPE）：MAPE 是衡量预测模型预测准确性的指标。它以百分比表示准确性，定义为公式 MAPE = mean(abs((observed value - forecast value) / observed value)) * 100。MAPE 越低，模型的性能越好。
-   平均误差（ME）：ME 是预测误差的平均值，其中预测误差是观测值与预测值之差除以样本总数。正的 ME 表示预测值低于实际值，而负的 ME 表示预测值高于实际值。接近零的 ME 表明预测是无偏的。
-   平均绝对误差（MAE）：MAE 在不考虑方向的情况下，计算一组预测值之间差异的平均大小。在测试样本中，预测值与观测值之间绝对差值的平均值对所有单个方差赋予相等的权重。
-   均方误差（MSE）：MSE 是预测值与观测值之差的平方。它经常与 MAE 和 RMSE 一起使用。我们将使用哪种性能指标取决于预测模型和手头的问题。
-   均方根误差（RMSE）：RMSE 是衡量模型预测值与观测值之间差异的常用指标。它是定义时间段内预测值与实际观测值之间平方差的平均值的平方根。RMSE = sqrt(mean((actual - forecasted)^2))
-   误差的一阶自相关（ACF1）：ACF1 衡量一个值与其前一个（滞后一个时间单位）值之间的相关性。在此背景下，它衡量一个误差与下一个时间点的误差之间的相关性。

这些指标在预测的准确性和性能方面有不同的要求。我们主要使用 MAE、MSE、RMSE、ACF1 等，但我们也根据问题和预测的需要使用其他性能指标。

## 自动时间序列库

自动时间序列库是帮助自动化时间序列预测过程的工具。它们执行数据准备、特征工程、模型选择和评估等操作。由于这些工具已经以快速且有组织的方式覆盖了所有上述操作，并且只需最少的人工干预，因此它们有助于节省大量时间，并开发出准确的时间序列模型。这样，与传统的时间序列预测相比，就有了更好预测的途径。

之前已经讨论过的一个库是 fbprophet，其算法基于加性模型，其中非线性趋势通过年度、每周和每日季节性进行拟合。它还将节假日因素纳入考量以执行预测操作。还有一些其他库，我们将研究 atspy、auto-ts、statsforecast、pmdarima、ts-automl、tsfresh、sktime、Arch 时间序列金融库和 pyflux。

Atsypy 是一个使用 Python 的自动化时间序列模型。它具有各种自动化时间序列模型，如下图所示：

## 6.23 自动化模型

Atspy 提供的自动化模型

https://github.com/firmai/atspy

Auto_TS 是一个库，它使用单行代码自动化构建多个时间序列模型的过程。它支持 ARIMA、季节性 ARIMA、Prophet 和 scikit-learn 机器学习等模型。它还具有 Dask 来处理数百万行数据。

https://github.com/AutoViML/Auto_TS

Statsforecast 库提供了 AutoARIMA、AutoETS、AutoCES、MSTL 和 Theta 模型的快速且准确的实现。这些模型利用了时间序列数据中的自相关性。这里有一篇关于 Statsforecast 使用的非常好的博客。

https://github.com/Nixtla/statsforecast

Pmdarima 库是 R 包 “forecast” 的 Python 封装，并提供了自动 ARIMA 功能。它自动为给定的时间序列选择最佳的 ARIMA 模型。这里也有一篇非常好的文章来解释 pmdarima 的使用。

https://github.com/alkaline-ml/pmdarima

https://towardsdatascience.com/efficient-time-series-using-pythons-pmdarima-library-f6825407b7f0

Ts-automl 是一个使用机器学习提供自动化时间序列预测的库。它为不同类型的模型提供了不同的管道类，例如慢速、快速和平衡。

https://github.com/MMurilloGlez/ts-automl

Tsfresh 是一个用于时间序列自动化特征提取和选择的库。它自动从时间序列中提取大量特征，并为建模选择最相关的特征。

https://github.com/blue-yonder/tsfresh

Sktime 为多个时间序列学习任务提供了统一的接口。目前，这包括时间序列分类、回归、聚类、标注和预测。它包含时间序列算法和与 scikit-learn 兼容的工具，用于构建、调整和验证时间序列模型。

https://github.com/sktime/sktime

Arch 是一个时间序列金融库，有助于金融股票价格预测和金融计量经济学。它缩写为自回归条件异方差（ARCH），用 Python 编写（使用 Cython 和/或 Numba 来提高性能）。

https://github.com/bashtage/arch

PyFlux 是一个开源的时间序列 Python 库，拥有大量现代时间序列模型以及灵活的推断选项（频率派和贝叶斯派），这些选项可以应用于这些模型。

https://github.com/RJT1990/pyflux

这些是少数几个自动化时间序列预测模型，有助于节省时间和资源，并改善时间序列预测的工作流程。它还有助于提高预测的准确性。

OceanofPDF.com

## 结论

本章涵盖了时间序列分析和预测的必要性、时间序列数据的特性，包括季节性、趋势、平稳性、白噪声、不同类型的时间序列数据以及时间序列的可视化。当探索这些数据特性时，我们可以获得更深入的见解，这是直接数据分析无法做到的。我们使用了来自加州大学欧文分校数据仓库的真实数据集来分析意大利某城市空气质量的时间序列数据。在此基础上，我们测试了 AR、MA、ARMA、ARIMA、指数平滑、Fbprophet 和 LSTM 等算法。所有代码均使用 Python 编写，我们还讨论了相关参数（如趋势、季节性等）的调整。我们还学习了时间序列预测模型的一些重要性能指标，包括 MAE、MSE、RMSE 等。此外，我们还学习了一些非常有趣且高效的自动化时间序列库，它们不仅为我们节省了大量时间和资源，还使模型更加准确。在下一章中，我们将使用 Python 库对语音和音频数据进行数据分析。

OceanofPDF.com

## 参考文献

白噪声

https://medium.com/@ms_somanna/guide-to-adding-noise-to-your-data-using-python-and-numpy-c8be815df524

OceanofPDF.com

## 关键词

时间序列预测、季节性、趋势、可视化、AR、ARMA、ARIMA、指数平滑、自相关、偏自相关、平稳性、自动化时间序列库

OceanofPDF.com

## 第 7 章

## 信号处理

OceanofPDF.com

## 引言

Python 在数据分析中被广泛使用，也可用于音频信号分析。在本章中，我们将更深入地探讨使用 Python 进行信号处理。

这本详尽的书籍将为您提供对音频信号、其各种表示形式以及用于操作它们的方法的深入理解。它还将涵盖使用 HuggingFace 包和 Python 进行音频数据转换、转录、语音识别和文本到语音分析。

我们将主要关注时域和频域表示的基本概念，这些是音频信号分析的基础。此外，我们还将了解如何在这两个域中查看这些信号。本章还将介绍傅里叶变换，这是在时域和频域之间导航的关键数学工具。

完成本章后，读者将能够处理音频信号并创建他们的应用程序，无论是文本到语音、自动语音识别还是转录。

OceanofPDF.com

## 结构

在本章中，我们将讨论以下主题：

- 信号处理简介
- 信号处理及其在数据分析中的重要性简述
- 音频信号处理及其应用简介
- 理解音频数据
- 音频数据基础：采样率、振幅、位深度、波形和频谱图
- 音频数据处理的 Python 库简介
- 音频信号处理技术
- 各种音频信号处理技术简介
- 使用 Python 实现这些技术
- 语音识别与转录
- 语音识别与转录中使用的技术
- 语音识别与转录的 Python 代码示例演练

[OceanofPDF.com](http://OceanofPDF.com)

## 信号处理简介

信号处理是工程学的一个重要分支，涉及信号的分析、解释和操作。在此背景下，信号可以是任何承载信息的东西，例如音频、语音、图像，甚至是金融股票市场数据。该领域分为模拟信号处理和数字信号处理，后者由于廉价硬件和数字技术的兴起而被广泛使用。信号处理的主要目标是从这类数据中提取有用信息，并将其转换为更易于解释的格式。该学科在各个领域都有广泛应用，包括电信、图像处理、地震学，甚至在医学领域用于处理 ECG、EEG 和 MRI。

OceanofPDF.com

## 信号处理及其在数据分析中的重要性简述

信号处理是数据科学、工程学以及处理信号提取、分析和操作的其他领域的基础学科。信号是任何随时间或空间变化的信息，无论是音频、视频、温度数据、股票市场数据等。

信号处理对于数据分析至关重要，因为它使我们能够从非结构化数据中获得可操作的见解，并将这些见解应用于实际。它是我们日常使用的广泛技术的基础，包括计算机、收音机、手机和智能设备。

在时间序列数据的背景下，信号处理用于分析模式和趋势，以根据历史数据点预测未来值。这在金融和天气预测等各个行业中尤为重要，因为准确的预测可以带来显著的成本节约和效率提升。

信号处理还涉及各种预处理和过滤技术，以提高数据质量。移动平均、滚动窗口以及不同类型的滤波器（如高通滤波器）等技术用于平滑时间序列数据并减少噪声的影响。

此外，在频域和时域中研究信号依赖于听觉信号分析。对关于时间的信号和数据点进行分析被称为时域分析。另一方面，频域分析则考察信号在频率方面的表现。通过这些研究，可以发现数据中那些在原始数据中并不立即显现的重要模式和特征。

信号处理的应用多种多样，跨越多个领域。例如，在物联网（IoT）中，信号处理用于从传感器数据中提取有价值的信息，从而产生可操作的见解。在医疗保健和生物医学应用中，各种信号处理技术有助于检测患者身体的不同异常，评估和诊断患者的健康状况，并据此规划治疗方案。此外，还有环境监测、天气预报和工业自动化等领域，数据由传感器捕获后进行分析。

随着数字世界的持续扩展，信号处理面临着新的挑战和机遇。来自各种设备和平台的不断增长的数据源，可能促使信号处理结合分布式计算、优化或机器学习等技术进行自我革新。

总之，信号处理是一门关键学科，在数据分析中发挥着举足轻重的作用。它提供了从原始数据中提取有意义信息的工具和技术，使我们能够理解周围的世界并做出明智的决策。

https://www.datacamp.com/tutorial/a-data-scientists-guide-to-signal-processing
https://theconversation.com/signal-processing-a-field-at-the-heart-of-science-and-everyday-life-89267
https://signalprocessingsociety.org/our-story/signal-processing-101
OceanofPDF.com

## 音频信号处理及其应用简介

音频信号处理，也称为音频处理，是解释和操纵听觉信号以改变其声音或从中提取信息的方法。它可以在时域或频域中进行，并且可以应用于模拟信号和数字信号。

随着20世纪初电话、留声机和收音机的引入，音频信号现在可以被发送和存储。这标志着音频信号处理历史的开端。20世纪中叶，贝尔实验室在信号处理理论及其音频应用的发展中发挥了重要作用。该领域早期对通信理论、采样理论和脉冲编码调制（PCM）的贡献，由克劳德·香农和哈里·奈奎斯特等先驱奠定，成为其基石。

模拟音频信号是一种连续信号，在电电压或电流方面等同于空气中的声波。模拟信号处理的下一步是使用物理电路修改连续信号，以调整其电压、电流或电荷。历史上，在数字技术广泛使用之前，修改信号的唯一方法是通过模拟电路。

自数字技术发展以来，许多应用现在更倾向于使用数字信号处理。然而，由于模拟技术经常产生难以用数字处理复制的非线性结果，它在音乐应用中仍然经常被优先选择。

音频信号处理具有广泛的应用。这些应用可以包括音频数据存储、音频数据处理、数据压缩、音乐信息检索、自动语音识别、文本到语音处理、声学检测和噪声消除等等。

自动语音识别（ASR）是音频信号处理的另一个重要应用。它有助于从语音信号中提取信息，然后将其转换为可识别的文本。语音识别技术存在于许多应用中，从智能手机上的“语音转文本”应用程序到为残障人士设计的识别程序。

总而言之，音频信号处理是一个综合性的领域，应用范围广泛，从音乐和娱乐到电信和医疗保健。随着技术的不断发展，音频信号处理的重要性和影响力可能会进一步增加。

https://signalprocessingsociety.org/our-story/signal-processing-101
https://www.coursera.org/lecture/audio-signal-processing/introduction-to-audio-signal-processing-fHha1
https://www.ee.iitb.ac.in/student/~daplab/publications/chapter9-prao.pdf
OceanofPDF.com

## 理解音频数据

音频数据是一个迷人而复杂的领域，涉及对声音信号的研究和操纵。它对于许多应用至关重要，包括语音识别、音频流媒体，甚至医疗诊断。让我们来探讨一下音频数据的基础知识及其数字表示方式，以便您能完全理解这个概念。

由于音频传输是模拟的，因此在幅度和时间上都是连续的。现实世界的声音是由穿过介质（如空气）的波产生的。麦克风捕捉这些波并将其转换为电信号。该信号精确地反映了原始声波的频率和幅度。

为了将此模拟信号转换为数字格式，使用了采样。采样涉及以称为采样率的规则间隔测量信号的幅度。音频的常见采样率为44.1 kHz，这意味着信号每秒被测量44,100次。每次测量称为一个样本。

采样后，数字音频数据通常存储在WAV或MP3等文件格式中。这些格式不仅包含实际的音频数据，还包含元数据，例如通道数（单声道或立体声）、采样率和位深度。位深度是指用于表示每个样本的位数。更高的位深度允许更精确地表示音频信号，但也会导致文件大小更大。

理解音频数据还涉及理解如何操纵和处理它。例如，音频数据可以被过滤以去除某些频率，或者可以被放大以增加音量。这些操作通常使用数字信号处理（DSP）技术执行。

最后，重要的是要注意，音频数据可以通过多种方式进行分析和解释。例如，可以使用频谱图来可视化音频信号随时间变化的频率内容。机器学习算法也可以应用于音频数据，用于语音识别或音乐流派分类等任务。

总而言之，解读音频数据包括一系列步骤，包括录制声波、将其转换为数字格式、处理和修改它们，以及解释结果。这是一个迷人的领域，有许多用途，从娱乐到医疗。

https://towardsdatascience.com/understanding-audio-data-fourier-transform-fft-spectrogram-and-speech-recognition-a4072d228520
OceanofPDF.com

## 音频数据

音频数据的几个概念帮助我们理解数据并从中得出决策：采样率、幅度、位深度、波形和频谱图。让我们逐一探讨这些概念，以了解音频数据的基础知识。

### 采样率

采样率通常以千赫兹为单位，是每秒记录的音频样本数。每个样本代表音频在特定时刻的幅度。采样率越高，音频的表示就越精确，从而获得更高的分辨率。

奈奎斯特-香农采样定理指出，要准确重建任何所需带宽的信号，采样频率必须大于被采样信号最高频率的两倍。如果使用较低的采样率，原始信号的信息可能无法从采样信号中完全恢复。

### 幅度和位深度

数字音频中的幅度通常以分贝（dB）为单位表示。它定义了声波的大小，我们通常将其理解为音量。幅度越高，声音越大。

位深度是指用于表示音频每个样本的位数。在数字音频中，位是一个二进制信息单位，其值可以是0或1。位深度决定了可以分配给每个样本的可能幅度值的数量。位深度越高，音频的分辨率和动态范围就越大。

### 波形

波形是音频信号的图形表示。在音频的背景下，它们表示声音信号的幅度如何随时间变化。它们可用于识别音频片段中的响亮部分、安静部分和静音部分。

### 频谱图

频谱图是声音或其他信号中频率谱随时间变化的视觉表示。这个频率图有助于识别可以操纵和调整的区域，以理解音频并重新创建新的音频。频谱图在信号处理领域被广泛使用，是一个有用的分析工具。

## Python音频数据处理库简介

Python中的音频处理涉及对音频信号的操纵、分析和理解。Python中有多个库可用于音频数据处理，每个库都有其优势和适用场景。我们将主要使用Librosa库来加载数据，并解释振幅、频率、时域、频谱图、波形和采样率等概念。

Librosa是用于音乐和音频的Python包。

https://librosa.org/

我们将参考HuggingFace音频课程来创建代码、进行可视化并解释概念。还有一些其他包，例如PyAudio、pydub、pyAudioAnalysis、pyAudioProcessing、TorchAudio、Essentia和SoundFile等。

https://huggingface.co/learn/audio-course/chapter1/audio_data
https://pypi.org/project/PyAudio/
https://github.com/jiaaro/pydub
https://github.com/tyiannak/pyAudioAnalysis
https://github.com/jsingh811/pyAudioProcessing
https://github.com/pytorch/audio
https://github.com/MTG/essentia
https://github.com/bastibe/python-soundfile

入门代码如下。我们导入librosa库，然后从数据集中加载小号声音并进行可视化。matplotlib库用于数据可视化。

```python
import librosa
array, sampling_rate = librosa.load(librosa.ex("trumpet"))
```

```python
import matplotlib.pyplot as plt
import librosa.display
plt.figure().set_figwidth(12)
librosa.display.waveshow(array, sr=sampling_rate)
```

数据在时域中进行可视化。使用librosa中的waveshow函数来表示波形。

![](img/047682dbefd0f3ef8657502a0801d589_414_0.png)

图7.1：小号音频的时域数据表示

上图的y轴为振幅，x轴为时间。采样率为22050 Hz或22.05 KHz，每个时间点是信号采样时获得的单个采样值。

我们还可以查看array变量，它是一个numpy数组。

```python
array[:5]
array([-1.4068246e-03, -4.4607770e-04, -4.1098156e-04, 9.9922603e-05,
       4.3147978e-05], dtype=float32)
```

对于频域表示，我们将使用离散傅里叶变换将时域信号转换为频域信号。这里，我们将使用numpy库中的函数。我们将查看声音数据中的8192个样本，然后使用窗函数来识别信号中存在的频率分量。

```python
import numpy as np
dft_input = array[:8192]
# calculate the DFT
window = np.hanning(len(dft_input))
windowed_input = dft_input * window
dft = np.fft.rfft(windowed_input)
```

dft变量是一个由实部和虚部组成的复数数组。

```python
print(dft)
[-2.18180002e-04+0.00000000e+00j -2.04155426e-05-1.08952556e-03j
 9.24083484e-04+1.93526629e-04j ... -8.31871101e-08+3.38487353e-06j
 -3.02099704e-06-3.69307347e-06j  3.64474469e-06+0.00000000e+00j]
```

我们将查看dft变量的各个实部和虚部分量。

```python
# get the amplitude spectrum in decibels
amplitude = np.abs(dft)
amplitude_db = librosa.amplitude_to_db(amplitude, ref=np.max)
amplitude_db
array([-80., -80., -80., ..., -80., -80., -80.])
```

numpy中的abs()函数用于查找dft变量中每个分量的绝对值（振幅）。librosa.amplitude_to_db()用于将振幅值转换为分贝刻度。

```python
# get the frequency bins
frequency = librosa.fft_frequencies(sr=sampling_rate,
                                    n_fft=len(dft_input))
#Visualizing the frequency domain
plt.figure().set_figwidth(12)
plt.plot(frequency, amplitude_db)
plt.xlabel("Frequency (Hz)")
plt.ylabel("Amplitude (dB)")
plt.xscale("log")
```

librosa.fft_frequencies()函数用于获取频率箱，这意味着使用采样率和声音信号的长度来获得将用于表示频率的每个分量。频域表示的绘图如下所示：

![](img/047682dbefd0f3ef8657502a0801d589_417_0.png)

图7.2：小号音频数据的频域数据表示

上图表示了长度为8192的音频文件中存在的各种频率分量的强度。频率值在x轴上，它们的振幅在y轴上。

频率值由frequency变量表示。

```python
frequency
array([0.00000000e+00, 2.69165039e+00, 5.38330078e+00, ...,
       1.10196167e+04, 1.10223083e+04, 1.10250000e+04])
```

我们将使用librosa库观察频谱图。它绘制了音频信号的频率、振幅和时间表示。短时傅里叶变换用于获取多个DFT，其中只使用一小段时间，然后将得到的频谱堆叠在一起形成频谱图。

```python
#Spectrogram
D = librosa.stft(array)
S_db = librosa.amplitude_to_db(np.abs(D), ref=np.max)
plt.figure().set_figwidth(12)
librosa.display.specshow(S_db, x_axis="time", y_axis="hz")
plt.colorbar()
```

specshow()函数用于表示频谱图。使用amplitude_to_db()函数创建分贝刻度。频谱图表示如下：

![](img/047682dbefd0f3ef8657502a0801d589_418_0.png)

图7.3：小号音频数据的频谱图表示

在上图中，x轴表示时间，y轴表示以Hz为单位的频率。颜色的强度给出了每个时间点上频率分量的振幅或功率，以分贝（dB）为单位。

频谱图是通过获取通常持续几毫秒的音频短片段，并计算每个片段的离散傅里叶变换以获得其频谱来创建的。然后，将得到的频谱在时间轴上堆叠在一起以创建图像。此图像中的每个垂直切片对应于从顶部看到的单个频率。默认情况下，librosa.stft()将音频信号分成2048个样本的段，这在频率分辨率和时间分辨率之间取得了良好的平衡。

接下来，我们将研究梅尔频谱图。它类似于频谱图，但频率以非线性刻度表示。这样，可视化将更容易理解与人类听觉相关的感知。人类听觉系统对低频变化比高频更敏感，并且这种敏感度随着频率的增加而对数下降。

要创建梅尔频谱图，使用STFT就像创建频谱图一样，即将音频分成短片段以获得一系列频谱。然后，每个频谱通过一组称为梅尔滤波器组的滤波器，将频率转换为梅尔刻度。

```python
#Mel Spectrogram
S = librosa.feature.melspectrogram(y=array, sr=sampling_rate,
n_mels=128, fmax=8000)
S_dB = librosa.power_to_db(S, ref=np.max)
```

```python
plt.figure().set_figwidth(12)

librosa.display.specshow(S_dB, x_axis="time", y_axis="mel",
                       sr=sampling_rate, fmax=8000)
plt.colorbar()
```

在前面的代码中，参数n_mels是要使用的梅尔频带数量。梅尔频带是一组频率范围，使用一组滤波器将频谱划分为感知上有意义的频带，这些滤波器的形状和间距被选择来模拟人耳对不同频率的响应方式。n_mels的常见值为40或128。fmax表示我们关心的最高频率（以Hz为单位）。

就像常规频谱图一样，梅尔频谱图表示了振幅、时间和频率。振幅通常被称为对数梅尔频谱图，因为转换为分贝涉及对数刻度。前面的示例使用了librosa.power_to_db()，因为librosa.feature.melspectrogram()创建的是功率频谱图。

## 音频信号处理技术

音频信号的电子处理是音频信号处理的核心重要性，有时也简称为音频。这些信号是由压缩和稀疏组成的纵波，作为声波的电子表示在大气中传播。音频信号可以用模拟或数字格式描述，并且可以在任一域中进行处理。数字处理器使用数学方法处理电信号的数字表示，而模拟处理器则直接处理信号。

## 各种音频信号处理技术简介

处理音频信号的技术有着悠久的历史；它们对于电话、留声机以及早期无线电的发明至关重要。随着时间的推移，数字音频编码和音频数据压缩取得了重大进展。这些进展包括改进的离散余弦变换编码、自适应差分脉冲编码调制、差分脉冲编码调制和线性预测编码。

音频信号处理的应用包括以下领域：

- 数据压缩与存储：由于音频信号可能很大，因此有效存储它们非常重要。通过使用诸如音频数据压缩之类的方法，可以在不明显降低质量的情况下减小音频文件的大小。
- 音乐信息检索：这是从音乐文件中获取相关数据的过程，例如流派、节奏、情绪等。
- 语音处理：这是解释和分析口语的过程。语音识别、语音合成和语音到文本转换等应用使用了该领域的技术。
- 噪声消除：为了减少不需要的噪声并提高音频信号的质量，该技术创建一个“反噪声”信号。
- 音频合成：音频合成是通过电子方式创建音频信号的过程。合成器是一种执行此操作的乐器。合成器可以产生原始声音或模仿现有声音。
- 音频效果：这些效果修改音频源（如乐器）的声音。失真、滤波器、调制、音高、时间和动态效果（如音量踏板和压缩器）是常见效果的例子。

音频信号处理学科也利用了深度学习技术。这些方法已应用于跟踪、定位、环境声音检测、音乐信息检索和语音。此外，它们还应用于音频的合成和操作，包括源分离和音频增强。

音频信号处理是我们日常生活中至关重要的一部分。音频信号处理方法使我们能够并提高与智能设备交互的效率，包括我们听的音乐、拨打的电话以及发出的语音指令。

## 使用 Python 实现这些技术

我们之前使用了快速傅里叶变换（FFT）技术在频域中表示信号。我们也可以使用 MFCC 来表示信号。梅尔频率倒谱系数（MFCC）是一些特征，通常在 10 到 20 之间，用于表征频谱包络的一般形式。MFCC 是自动语音识别的有效特征，因为它们可用于表示“语音包络”。

以下是 MFCC 计算过程的详细说明：

- 信号分帧：计算 MFCC 的第一步是将连续的音频信号分成短帧（通常为 20-40 毫秒）。这假设信号中的频率是平稳的，即它们不会随时间变化。
- 应用傅里叶变换：对每一帧应用傅里叶变换，将信号从时域转换到频域。这会产生一个频谱，显示每个频率在信号中的强度。
- 应用梅尔滤波器组：然后将频谱通过一组称为梅尔滤波器组的滤波器。梅尔标度是一种感知音高的标度，近似于人耳对不同频率的响应。滤波器组中的每个滤波器都是一个三角形带通滤波器，它允许特定范围内的频率通过，并衰减该范围之外的频率。结果是一组频谱系数，表示每个梅尔频带中的功率。
- 取对数：然后对每个频谱系数取对数。这一步是基于人类对声音强度的感知是对数的观察。
- 应用离散余弦变换（DCT）：最后，对对数频谱系数应用 DCT 以产生 MFCC。DCT 是一种线性变换，用于去相关对数频谱系数并减少其维度。结果是一组 MFCC，以紧凑的形式表示功率谱的形状。

带通滤波器是一种允许特定频率范围内的信号通过，同时衰减（不允许）该范围之外频率信号的设备或过程。在音频信号处理的上下文中，带通滤波器用于从音频中隔离特定的频率范围。

梅尔滤波器组是一系列用于估计梅尔频率倒谱系数（MFCC）的带通滤波器。梅尔滤波器组中的每个滤波器都是一个三角形带通滤波器，它衰减其通带之外的频率，同时允许其内的频率通过。滤波器沿梅尔标度均匀分布，梅尔标度是一种模拟人耳对不同频率反应的音高感知标度。结果是一组频谱系数，表示每个梅尔频带中的功率。

我们将观察使用 Librosa 库实现 MFCC 的编码。

### 梅尔频率倒谱系数（MFCC）

```python
import librosa

y, sr = librosa.load(librosa.ex("trumpet"))
# 计算 MFCC
mfcc = librosa.feature.mfcc(y=y, sr=sr, n_mfcc=13)

# 打印 MFCC 矩阵的形状
print(mfcc.shape)
```

输出：

(13,230)

我们首先使用 librosa.load() 加载之前的代码中的“小号”声音。这给出了变量 y（音频时间序列）和 sr（采样率）。然后我们使用 librosa.feature.mfcc() 函数计算 mfcc。该函数接受音频时间序列（y）、采样率（sr）和 mfcc 数量（n_mfcc）作为输入参数。mfcc.shape 给出了 MFCC 矩阵的形状，即 13 行和 230 列。

接下来，我们以频谱图的形式对其进行可视化。

```python
import librosa.display
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 4))
librosa.display.specshow(mfcc, x_axis='time')
plt.colorbar()
plt.title('MFCC')
plt.tight_layout()
plt.show()
```

MFCC 使用 librosa.display.specshow() 函数显示。该函数创建一个频谱图，其中 x 轴代表时间，y 轴代表不同的 MFCC。每个点的颜色代表特定时间特定 MFCC 的振幅。

图 7.5：小号音频数据的 MFCC 频谱图表示

x 轴是时间变量，其中图像中的每一列代表音频信号中的不同时间帧。音频信号被分成短帧（通常为 20-40 毫秒），并为每一帧计算 MFCC。

y 轴是不同的 MFCC。图像的每一行是一个单独的 MFCC。我们在前面的代码中总共计算了 13 个 MFCC。

对于颜色，图像中每个点的每个颜色代表特定时间的特定振幅。颜色标度是频谱图侧面的图例。较深的颜色代表较低的振幅，较亮的颜色代表较高的振幅。

## 语音识别与转录

语音识别，也称为自动语音识别，是一种将语音转换为书面文本的技术。它是一个跨学科领域，涵盖电气工程、计算机科学和语言学。众多行业都能从这项技术中受益，包括医疗保健、自动化客户服务、语音助手（如 Siri）以及转录服务。

谈到语音识别，转录是指将可听的语音转换为书面或印刷文本的行为。转录有两种类型：自动转录，即机器识别并转录语音；以及手动转录，即人工听取语音并输入文本。如今，各种人工智能工具也能将语音转录为文本。

## 语音识别与转录中使用的技术

语音识别和转录技术已经历了演变。早期系统基于简单的模式匹配技术，但现代系统使用更复杂的机器学习方法。以下是语音识别和转录中使用的一些关键技术：

### 声学建模

声学建模是为语言中每个独特声音创建统计表示的任务。声学建模最常见的方法涉及隐马尔可夫模型，该模型使用统计方法来表示语音的不同状态及其之间的转换。

### 语言建模

预测词序列可能性的过程被称为语言建模。这对于语音识别至关重要，因为它有助于系统区分发音相似的词序列。在语言建模中，n-gram 模型以及更近期的基于神经网络的模型被频繁使用。

### 特征提取

将原始音频信号转换为一组捕捉语音本质特征的过程被称为特征提取。在语音识别中，梅尔频率倒谱系数是一种常用的特征。它提供了声音频谱包络的紧凑表示，有助于区分音素或离散的声音单元。

### 深度学习

由于深度学习的使用，语音识别算法现在比以前工作得更好。因为它们能够处理序列数据，循环神经网络，特别是长短期记忆网络被广泛使用。最新的 Transformer 模型利用自注意力机制，已展示出更令人鼓舞的结果。

### 端到端模型

端到端模型，如 Attend and Spell 模型，通过直接将音频数据转录为文本，有助于简化语音识别流程。这些模型消除了对独立声学和语言模型的需求，使系统更简单，并可能更准确。

总之，随着深度学习和机器学习的发展，语音识别和转录领域的发展速度前所未有。这些创新可能会彻底改变我们与机器交流的方式，并处理大量的口语数据。

## 语音识别与转录的 Python 代码示例详解

以下是语音识别和转录的代码实现。我们将使用 Huggingface Transformers 库来创建语音识别和转录模型。

我们将使用 automatic-speech-recognition 管道来转录一段关于支付账单的音频录音，使用与 datasets 库中相同的模型。

https://huggingface.co/learn/audio-course/chapter2/asr_pipeline

该数据集在 Huggingface 网站的 datasets 部分如下所示。

![](img/047682dbefd0f3ef8657502a0801d589_436_0.png)

图 7.6：Huggingface 网站上显示的 MINDS-14 数据集部分

让我们从以下代码开始，但在此之前，请确保安装了 transformers 库。最好使用 conda 或 pip 创建一个单独的环境，以避免以后与系统 python 出现任何依赖问题。

https://it.engineering.oregonstate.edu/sites/it.engineering.oregonstate.edu/files/pages/virtualenv/files/python-guide.pdf

https://www.geeksforgeeks.org/python-virtual-environment/

```
!pip install –upgrade transformers
```

```
from datasets import load_dataset
from transformers import pipeline
cls = pipeline(“automatic-speech-recognition”)
minds = load_dataset(“PolyAI/minds14”, name=”en-AU”, split=”train”)
minds
```

```
Output:
Dataset({
features: [‘path’, ‘audio’, ‘transcription’, ‘english_transcription’,
‘intent_class’, ‘lang_id’],
num_rows: 654
})
```

minds 变量是一个包含 654 个条目的字典数据集文件。然后我们可以使用其中的任何条目进行探索。变量 cls 是使用从 transformers 库导入的 pipeline 对象创建的自动语音识别模型。

```
example = minds[500]
cls(example["audio"]["array"])
```

Output:

```
{'text': 'WHAT ONOTHEN I VILENT'}
```

变量 example 是我们之前定义的 minds 变量中的第 501 个条目。

如果我们对 example 进行转录，会得到这个结果。

```
example["english_transcription"]
```

Output:

'yes I recognize the payment'

转录结果与我们之前得到的结果非常不同，并且从 cls() 传递给管道后得到的结果来看并不清晰。

我们可以尝试对数据集的德语部分进行此操作。我们将加载 “de-DE” 子集。

```
from datasets import load_dataset
from datasets import Audio
minds = load_dataset("PolyAI/minds14", name="de-DE", split="train")
minds = minds.cast_column("audio", Audio(sampling_rate=16_000))
example = minds[500]
example["transcription"]
```

Output:

ich habe bitte eine Frage ich würde gerne eine Rechnung bezahlen wie kann ich das bitte machen

让我们像之前一样创建自动语音识别管道。

```
from transformers import pipeline
cls = pipeline("automatic-speech-recognition",
model="maxidl/wav2vec2-large-xlsr-german")
cls(example["audio"]["array"])
```

Output:

```
{'text': 'ruscott ich habe bitte eine frage ich würde gern eine rechnung bezahlen wie kann nich das bitte machen'}
```

数据已经从 MINDS 数据集中提供给我们，我们可以使用 pipeline() 创建 ASR 模型。这里使用了现成的模型 maxidl/wav2vec2-large-xlsr-german。

## 结论

在本章中，我们开始探索音频信号处理，深入了解理解音频数据的复杂性、定义它的参数以及用于处理它的技术。我们还深入探讨了自动语音识别和转录的领域，讨论了它们的基本原理以及在 Python 中的实际实现。

我们首先揭开了音频数据的神秘面纱，讨论了它的数字表示以及表征它的各种参数，例如采样率、位深度、振幅、频谱图、梅尔频谱图和倒谱。理解这些参数至关重要，因为它们直接影响音频的质量以及我们可以从中提取的信息类型。

接下来，我们深入探讨了音频信号处理的核心技术。我们探索了傅里叶变换，这是一种允许我们检查音频频率分量的数学工具，以及梅尔频率倒谱系数，这是一种提供音频频谱包络紧凑表示的特征。我们为每种技术提供了 Python 代码示例，展示了如何利用 librosa 和 numpy 等库来实现这些技术并可视化其结果。

本章的最后一部分致力于使用 transformers 库构建自动语音识别和转录管道，并利用了 MINDS-14 数据集。我们讨论了这些领域使用的基本技术，包括声学建模、语言建模、特征提取以及深度学习模型的使用。我们还提供了构建端到端自动语音识别管道的 Python 代码，展示了这些技术的实际应用。

在下一章中，我们将使用真实数据解决现实问题。我们将执行数据分析、统计数据分析、数据准备和数据清理技术，为后续建模准备数据。我们还将使用一些人工智能工具进行数据分析，以跟上最新的工具、趋势，并当然提高效率和性能。

## 第八章

## 使用Python分析真实世界数据集

## 引言

Python因其可读性、适应性以及用于数据处理和分析的庞大可用模块库，已成为数据分析领域的行业领导者。本章“项目实践”的目标是引导你了解Python在分析真实世界数据中的实用应用，重点介绍如何利用Python从复杂数据中提取有价值的见解。

Python的数据分析能力广泛而多样，涵盖医疗记录、环境数据、社交媒体分析和电子商务等多个领域。我们将深入探讨实际案例，展示如何运用Python分析海量数据、识别趋势并进行预测。

我们将探索Pandas、NumPy、Matplotlib、Seaborn、scikit-learn和SciPy等Python库在真实世界数据分析项目中的应用。这些库提供了数据处理、分析和可视化功能，使Python成为数据科学的强大工具。

在本章中，我们还将介绍一款名为Julius的AI工具，它可以与Python配合用于数据分析。Julius提供了先进的分析能力，以增强数据分析任务。结合Python强大的库和Julius的AI驱动洞察，将成为任何数据分析师的强大工具。此外，我们还将探讨无代码和低代码工具，包括Mito、Draw Data、PyGWalker等，以应用于数据分析项目。

## 结构

在本章中，我们将讨论以下主题：

-   概述：使用Python分析真实世界项目
-   理解真实世界数据集
-   真实世界数据集的特征
-   处理真实世界数据集的复杂性
-   使用Python进行探索性数据分析和可视化
-   Julius简介
-   Julius作为AI工具概述
-   使用Julius进行探索性数据分析和可视化
-   使用无代码或低代码工具进行数据分析

## 概述：使用Python分析真实世界项目

为了弥合理论知识与真实世界数据分析场景之间的差距，本章“项目实践”旨在提供实用的Python应用。目标是让读者全面了解Python和AI工具Julius如何协同工作，使数据分析师的工作更加顺畅高效。

Python以其简单高效而闻名，广泛应用于科学计算、网络开发和数据分析等多个领域。Python的适应性使得包括金融、医疗保健以及谷歌和亚马逊等数字巨头在内的各行各业的企业，能够分析庞大的数据集并从中提取有价值的见解。

本章将演示如何处理真实世界的数据集，这些数据集通常杂乱、不完整且规模庞大。它将引导读者完成数据分析的端到端流程，从数据获取和清洗到探索性分析、统计推断以及预测模型的创建。重点将放在将这些方法应用于读者在职业生涯中可能遇到的数据集上。

除了Python，本章还介绍了Julius，这是一款增强数据分析和可视化的AI工具。这里的目的是展示Julius如何与Python集成，提供更精简、更强大的数据分析工作流程。读者将了解Julius如何协助自动化任务、提供AI驱动的洞察以及创建高级可视化。

本章的最终目标不仅是提供知识，还要激发读者处理真实数据的信心。通过实际案例和动手项目，读者将学会应用Python和Julius做出数据驱动的决策。本章是前面章节讨论概念的总结，侧重于应用而非理论。

在本章结束时，读者应能胜任自己的数据分析项目。他们将清楚地了解如何在现实世界中应用Python，以及如何利用Julius的能力来增强他们的数据分析和可视化。对于任何希望将Python技能应用于现实世界数据并在其领域产生影响的人来说，本章都是必不可少的。

## 理解真实世界数据集

真实世界数据集，通常称为“原始”数据，是直接从各种来源收集的未处理数据点的集合。当得到正确处理和检查时，这些未经修改和分析的数据集可以产生丰富的信息。有效的数据分析始于对真实世界数据集的理解，尤其是在Python中，Python以其处理和分析此类数据的能力而闻名。

与用于教育目的的整洁打包的示例数据集不同，真实世界数据集通常带有反映现实世界中数据收集和处理实际情况的复杂性和挑战。它们可能规模庞大，包含数百万甚至数十亿个数据点，并且通常杂乱无章、结构混乱。它们可能包含缺失、不一致或错误的值，如果不进行彻底的清洗和预处理，就难以理解和分析。

真实世界数据集可以来自各种来源，例如社交媒体源、机器日志、业务交易记录、医疗记录、世界银行和联合国等数据库网站、政府门户以及物联网设备中的传感器数据。它们也可以有多种格式，包括文本、图像、音频、视频等。数据的类型及其格式在很大程度上取决于数据来源和收集数据的具体应用。

真实世界数据集之所以有价值，是因为它们可以产生可应用于现实世界情况的见解。通过分析这些数据库，我们可以发现模式、趋势、相关性和异常，这些发现可以帮助环境科学、商业和医疗保健等多个领域的决策者。

总之，了解真实世界数据集是数据科学家和分析师的一项基本能力。尽管这些数据集存在困难和复杂性，但它们包含了大量数据，如果利用得当，可以产生深刻的见解，并在各种现实世界场景中支持明智的决策。

## 真实世界数据集的特征

真实世界数据集是丰富的信息来源，提供了自然发生的情况、行为、事件和交互的快照。它们具有以下几个关键特征：

-   **多样的数据类型和格式：** 真实世界数据集通常包含各种类型和格式的数据，包括数值型、分类型、文本、图像、音频和视频。这种多样性可以提供对研究现象更全面的视角，但也给数据处理和分析带来了挑战。
-   **数据量大：** 这些数据集通常规模庞大，有时包含数百万甚至数十亿个数据点。庞大的数据量可以为分析提供更强的统计效力，但也需要更多的计算资源和高效的数据处理技术。
-   **杂乱且无结构：** 与学术环境中使用的干净、结构化的数据集不同，真实世界数据集通常杂乱且无结构。它们可能包含缺失值、异常值、不一致性和错误，这些都需要在数据预处理期间加以解决。
-   **时间和空间维度：** 真实世界数据集通常具有时间和空间维度，捕捉跨越时间和空间的数据。这可以为分析提供有价值的背景，但也引入了额外的复杂性，例如时间自相关和空间依赖性。
-   **可能存在偏差：** 这些数据集可能受到各种形式偏差的影响，包括选择偏差、测量偏差和混杂因素。在数据分析中，需要仔细考虑和解决这些偏差，以确保结果的有效性和可靠性。

这些特征为数据分析带来了机遇和挑战。理解这些特征对于有效处理真实世界数据集并从中提取有意义且可操作的见解至关重要。

## 处理现实世界数据集中的复杂性

当我们对现实世界的数据集进行探索性数据分析（EDA）时，需要应对数据集中各种复杂性和错综之处。我们需要进行数据分析和可视化，但在此之前，还需要进行数据转换、清洗和准备工作，以消除数据中的异常和脏数据部分。

处理现实世界数据复杂性的首要步骤之一是处理缺失值。缺失值可能由于数据录入错误、调查时信息遗漏，或数据未被录入等原因产生。缺失值的处理方式取决于我们试图解决的问题。例如，如果缺失值的百分比非常低（<5%），我们可以将其删除，尽管我们仍需与客户重新确认他们想要的分析类型。在某些情况下，我们可以用均值或中位数（对于数值型数据）替换缺失值，或用众数（对于分类型数据）替换。也存在可以通过数据插补来填充缺失值单元格的情况。`.isnull()` 函数用于检查缺失值。

有时我们需要探索数据集中每个变量的数据类型。我们可能会轻易发现数值型数据被标记为字符串数据类型。我们可以使用 pandas 库中的 `dtypes()` 函数来查找每个变量的数据类型，并将其转换为正确的数据类型。我们可以使用 `.to_numeric()` 等函数将其转换为数值型变量，使用 `.to_string()` 转换为字符串变量，以进行数据类型转换。

分析数据中的唯一值可能有助于你理解其内部的变异性。例如，通过查看某一列的唯一值，你可以确定该列（显示特定特征的类别）中有多少个类别。Python 中可以使用 Pandas 包的 `nunique()` 函数来确定每个变量中存在多少个唯一值。

最后，数据可视化是理解现实世界数据集复杂性的有效方法。可视化可能有助于发现数据中那些在原始数值数据中可能不明显的模式、趋势和异常值。Python 的许多工具，如 Matplotlib 和 plotly，可用于创建各种视觉上吸引人且具有教育意义的数据可视化图表。

总之，处理现实世界数据集的复杂性涉及数据清洗、理解数据类型、探索唯一值和数据可视化的结合。Python 凭借其强大的库和函数，提供了一个全面的工具包，可以高效有效地执行这些任务。

https://ecoagi.ai/articles/exploratory-data-analysis-python-pandas

OceanofPDF.com

## 使用 Python 进行探索性数据分析和可视化

在本节中，我们将探讨一个世界银行数据集的 EDA 和可视化。该数据包含 2022 年的名义 GDP、人均 GDP、人口、GDP 增长率（%）以及该国 GDP 在世界经济中的份额（%）。我们将逐步进行数据分析和可视化。选择世界银行的数据集是为了分析非常新鲜且与现实世界紧密相连的数据。

因此，我们从 Python 代码开始，并相应地逐步进行。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

我们安装相关的库，接下来，加载 Excel 文件并显示数据的前五行。

```python
# Create a DataFrame
df = pd.read_excel('GDP data.xlsx')
df.head(5)
```

数据框的前五行如下。我们现在可以开始探索数据了。

```python
df.head(5)
```

| # | 国家 | GDP（名义值，2022） | GDP | GDP（增长率） | 人口（2022） | 人均 GDP | 世界 GDP 份额 |
|---|---|---|---|---|---|---|---|
| 0 | 17 | 沙特阿拉伯 | 1108150000000 | 1.108 万亿 | 0.0874 | 36408820 | 30436 | 0.0110 |
| 1 | 167 | 科摩罗 | 1242519407 | 12.4 亿 | 0.0239 | 836774 | 1485 | 0.0000 |
| 2 | 166 | 格林纳达 | 1256413185 | 12.6 亿 | 0.0580 | 125438 | 10016 | 0.0000 |
| 3 | 16 | 印度尼西亚 | 1319100000000 | 1.319 万亿 | 0.0531 | 275501339 | 4788 | 0.0131 |
| 4 | 15 | 西班牙 | 1397510000000 | 1.398 万亿 | 0.0545 | 47558630 | 29385 | 0.0139 |

图 8.1：数据集的前五行

前面的数据并未按名义 GDP、人均 GDP 或人口进行任何排序。随着我们深入探讨，我们将进行进一步分析。

```python
print(df.info())
```

数据框 df 的主要信息如下：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 177 entries, 0 to 176
Data columns (total 8 columns):
 #   Column                    Non-Null Count  Dtype  
---  ------                    --------------  -----  
 0   #                         177 non-null    int64  
 1   Country                   177 non-null    object 
 2   GDP (nominal, 2022)       177 non-null    int64  
 3   GDP                       177 non-null    object 
 4   GDP (growth)              177 non-null    float64
 5   Population (2022)         177 non-null    int64  
 6   GDP per capita            177 non-null    int64  
 7   Share of World GDP        177 non-null    float64
dtypes: float64(2), int64(4), object(2)
memory usage: 11.2+ KB
None
```

图 8.2：数据框的信息

该数据集包含 177 个国家，值得庆幸的是，没有缺失值。变量 GDP 和 GDP（名义值，2022）是相同的，因此我们可以从数据框中删除 GDP 变量。每个变量的数据类型也无需更改。

```python
df = df.drop(['GDP'], axis=1)
```

删除 GDP 变量后，我们可以检查每个数值型变量的描述性统计信息。

```python
print(df.describe())
```

`.describe()` 函数给出了数据框的描述性统计信息。

```
       #  GDP (nominal, 2022)  GDP (growth)  Population (2022)  GDP per capita  Share of World GDP
count  177.000000  1.770000e+02  177.000000  1.770000e+02  177.000000  177.000000
mean    89.000000  5.588979e+11    0.041038  4.368887e+07  16825.977401    0.005554
std     51.239633  2.404638e+12    0.066641  1.560540e+08  23072.367011    0.023913
min      1.000000  6.034939e+07   -0.291000  1.131200e+04    238.000000    0.000000
25%     45.000000  1.356313e+10    0.023900  2.388992e+06   2322.000000    0.000100
50%     89.000000  4.575234e+10    0.039300  9.038309e+06   6728.000000    0.000500
75%    133.000000  3.010250e+11    0.058100  3.347587e+07  20795.000000    0.003000
max    177.000000  2.546270e+13    0.578000  1.425887e+09 127046.000000    0.253200
```

图 8.3：数据框数值型数据的描述性统计信息

我们可以从图 8.3 中提取一些信息。例如，在名义 GDP 列中，75% 的国家名义 GDP 低于 3 万亿美元，而底部的 25% 名义 GDP 低于 1350 亿美元。我们还可以看到，75% 的国家对名义 GDP 的贡献份额低于 0.03%。美国做出了最大贡献，达到了惊人的 25.32%。这表明世界上大部分财富由少数国家控制，而大多数国家是贫穷的。尽管如此，我们可以通过分析每个国家的人均 GDP 来得出更全面的结论。人均 GDP 是一个国家发展水平的直接指标，如果存在人口众多但人均 GDP 很低的国家，这一点就很明显。

为此，我们可以查看某些变量（如人均 GDP 和人口）的双变量分析图表。

```python
sns.pairplot(df)
plt.show()
```

前面的代码有助于创建数值型变量之间的散点图。我们将查看一些我们认为变量之间存在关系的图表，无论是正相关还是负相关。

![](img/047682dbefd0f3ef8657502a0801d589_461_0.png)

图 8.4 中第一行的第 4 个图表是人均 GDP 和人口。如果我们仔细观察，可以看到人口较少的国家人均 GDP 非常高。人均 GDP 定义为名义 GDP 除以该国人口。因此，在这种情况下，每个人拥有大量的财富，就国家的发展。如果我们再看图表，会发现有两个异常值，它们的人均GDP非常低。

如果我们再看世界GDP份额和人口的图表（第二组图表中的第四个），我们可以看到这两个国家是，即它们人口众多，且对世界GDP的贡献超过15%，它们是美国和印度。印度是一个人口异常值，但其世界GDP份额可能无法被视为。也许在几年内，我们可以看到印度成为世界名义GDP的重要贡献者。

读者们，你们也可以使用其他各种变量进行更多分析。

让我们对变量进行相关矩阵热力图分析，以获得相关性的数值。

```
columns_of_interest = [‘GDP (nominal, 2022)’, ‘GDP (growth)’,
‘Population (2022)’, ‘GDP per capita’, ‘Share of World GDP’]
corr_matrix = df[columns_of_interest].corr()
sns.heatmap(corr_matrix, annot=True)
plt.show()
```

`df.corr()`函数用于创建相关矩阵。

![](img/047682dbefd0f3ef8657502a0801d589_463_0.png)

图8.5：相关矩阵热力图

从前面的热力图来看，世界GDP份额与人口之间，以及名义GDP与人均GDP之间存在最大相关系数0.58。人均GDP与世界GDP份额的系数值为。如果我们观察负相关系数，GDP增长较快的国家名义GDP较低，原因显而易见，因为较大的经济体无法像较小的经济体那样快速增长。总会有一个饱和点或平台期，较大的经济强国会达到并减缓增长，甚至经济收缩，例如日本正在发生的情况。

我们可以看看名义GDP最高的前10个国家。

```
# 按GDP排名的前10个国家
top_gdp_countries = df.sort_values(by='GDP (nominal, 2022)', ascending=False).head(10)
plt.figure(figsize=(12, 6))
sns.barplot(x='Country', y='GDP (nominal, 2022)', data=top_gdp_countries, palette='viridis')
plt.title('Top 10 Countries by GDP (Nominal) in 2022')
plt.ylabel('GDP (Nominal) in Billion USD')
plt.xticks(rotation=45, ha='right')
plt.show()
```

`.sort_values()`函数用于按名义GDP降序排列国家。条形图如下所示。

![](img/047682dbefd0f3ef8657502a0801d589_465_0.png)

图8.6：名义GDP最高的10个国家

前面的条形图显示了名义GDP最高的10个国家。我们可以很容易地从这张图中看出，这10个国家占据了世界GDP的大部分。这可以通过饼图来证明，以显示世界GDP的百分比份额。

让我们看看名义GDP最低的10个国家。

```
# 按GDP排名的后10个国家
top_gdp_countries = df.sort_values(by='GDP (nominal, 2022)', ascending=True).head(10)
plt.figure(figsize=(12, 6))
sns.barplot(x='Country', y='GDP (nominal, 2022)',
            data=top_gdp_countries, palette='viridis')
plt.title('Top 10 Countries by GDP (Nominal) in 2022')
plt.ylabel('GDP (Nominal) in Billion USD')
plt.xticks(rotation=45, ha='right')
plt.show()
```

这是相同的代码，只是将升序设置为。条形图如下：

![](img/047682dbefd0f3ef8657502a0801d589_466_0.png)

图8.7：名义GDP最低的10个国家

这是一个有趣的概念，我们可以在这里找到。这些国家都是太平洋岛国，人口非常少。这并不意味着它们都是贫穷或政治或社会动荡的国家。由于人口少，它们的产量也很少，并且与较大的国家贸易不多。因此，它们的名义GDP最低。

我们可以对数据集进行一些统计数据分析。为此，我们正在安装`statsmodels`和`scipy`包。

```
from scipy import stats
from sklearn.linear_model import LinearRegression
from statsmodels.stats.outliers_influence import variance_inflation_factor
# 变量重要性
model = LinearRegression()
model.fit(df[[‘Population (2022)’]], df[‘GDP per capita’])
print(‘R-squared:’, model.score(df[[‘Population (2022)’]], df[‘GDP per capita’]))
Output:
R-squared: 0.0024223163260445046
```

这里，正在使用机器学习库`scikit-learn`中的`LinearRegression`类创建一个线性回归模型。该模型将用于基于自变量（‘人口’）预测因变量（‘人均GDP’）。

在模型上调用了`fit()`方法，该方法接受自变量（‘Population (2022)’）和因变量（‘GDP per capita’）作为。这一步在提供的数据上训练线性回归模型，试图找到基于人口的、使人均GDP预测值与实际值之间差异最小化的最佳拟合线。

`score`方法用于计算模型的R平方（决定系数）。R平方是一个统计量，表示因变量（‘人均GDP’）中可由自变量（‘人口’）预测的方差比例。它的值在0到1之间，其中1表示完美拟合。

在这种情况下，R平方值为0.0024。较高的R平方值通常表示模型对数据的拟合更好。在回归的背景下，它代表了人均GDP的方差中由人口解释的比例。

我们可以通过以下示例代码来研究假设检验。

```
# 假设检验
alpha = 0.05
# Shapiro-Wilk正态性检验
shapiro_test = stats.shapiro(df[‘GDP per capita’])
print(‘Shapiro-Wilk normality test:’, shapiro_test)
if shapiro_test[1] > alpha:
    print(‘GDP per capita follows normal distribution’)
else:
    print(‘GDP per capita does not follow normal distribution’)
```

输出：
Shapiro-Wilk normality test: ShapiroResult(statistic=0.704981803894043, pvalue=2.031437959347131e-17)
GDP per capita does not follow normal distribution

变量`alpha`设置为。这是假设检验的显著性水平。在假设检验中，显著性水平（通常用alpha表示）是当原假设为真时拒绝它的概率。一个常见的选择是0.05，这意味着当原假设为真时，有5%的机会拒绝它。

正在对DataFrame的‘人均GDP’列执行Shapiro-Wilk正态性检验。此检验检查给定样本是否遵循正态分布。检验结果存储在变量中。

Shapiro-Wilk检验的结果被打印到控制台。它通常包括一个检验统计量和一个。在这种情况下，输出只是包含这些值的元组。

然后代码检查从Shapiro-Wilk检验获得的p值是否大于显著性水平。如果p值大于，代码打印‘人均GDP遵循正态分布’，表明没有足够的证据拒绝数据遵循正态分布的原假设。如果p值小于或等于，代码打印‘人均GDP不遵循正态分布’，表明有证据拒绝原假设。

p值 < alpha，这表明人均GDP不遵循正态分布。

我们也可以使用以下代码检查t检验。

```
# 均值差异的t检验
t_test = stats.ttest_ind(df[‘GDP per capita’][df[‘Country’] == ‘USA’],
df[‘GDP per capita’][df[‘Country’] == ‘India’])
print(‘t-test:’, t_test)
if t_test[1] > alpha:
    print(‘No significant difference in means’)
else:
    print(‘Significant difference in means’)
Output:
t-test: TtestResult(statistic=nan, pvalue=nan, df=nan)
Significant difference in means
```

该代码正在对‘美国’和‘印度’国家的‘人均GDP’值进行均值差异的t检验。使用`scipy.stats`模块中的`ttest_ind`函数进行独立双样本t检验。

t检验的结果存储在变量中，这是一个包含检验统计量和的元组。

然后代码检查从t检验获得的p值是否大于显著性水平。如果p值大于alpha，代码打印

## Julius 简介

Julius 是一款专注于数据分析的 AI 工具。它可以帮助我们生成图表、图形、数据透视表等。它还可以清理和准备数据以供使用。总而言之，它有助于数据清理、数据预处理、数据可视化等等，而且无需编写任何代码。我们只需上传 Excel 或 CSV 或任何数据文件，然后针对该文件提问，瞧，结果就出来了。

## Julius 作为 AI 工具概述

Julius 将数小时的 Excel 工作缩短为几分钟。Julius 的功能包括数据可视化、数据清理和预处理、创建动画、复杂的统计分析，当然，还可以像我们在 ChatGPT、Bard 或其他 AI 工具中使用提示词一样进行提问。

网站的演示见 [图](https://example.com)

![](img/047682dbefd0f3ef8657502a0801d589_474_0.png)

图 8.8：Julius 的演示，展示用户如何给出提示并获得结果

从前面的截图中我们可以看到，用户要求创建一个逻辑回归模型，然后生成一份分类报告。当然，一如既往，提示词越详细、越具体，我们得到的结果就越好。因此，用户指示 Julius 将数据拆分为训练数据和测试数据，并获取报告。我们看到，分类报告是按照指示准确生成的。而且，我们完全不需要编码，但我们需要了解后台的工作原理，以便能够给出更高质量的提示词以获得准确的结果。

这些是针对随时间变化的能源数据分析以及生成患者洞察的用例。如果有人选择使用该工具并专注于分析特定领域（如医疗保健、能源、金融、零售、营销、人力资源等）的数据，这些都是非常好的用例。

https://julius.ai/use_cases/energy

https://julius.ai/use_cases#/patients

## 使用 Julius 进行探索性数据分析和可视化

那么，我们已经了解了 Julius 是什么以及它的功能。是时候动手实践，处理相同的数据，并输出一些结果了。让我们从向 Julius 询问一些关于 GDP 数据的基本事实开始，看看它会给我们什么。

我们询问了 Julius 关于数据的描述性统计信息，这就是我们得到的结果。

```python
sheet_name = 'Sheet2'
df = dataframes[sheet_name]
descriptive_stats = df.describe(include='all').transpose()
print(descriptive_stats)
```

| | count | unique | top | freq | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|---|---|---|
| # | 177.0 | | | 89.0 | 51.2396330978277 | 1.0 | 45.0 | 89.0 | 133.0 | 177.0 |
| Country | 177.0 | 177 | Saudi Arabia | 1 | | | | | | | |
| GDP (nominal, 2022) | 177.0 | | | 558897877581.6328 | 2404638439587.5806 | 60349391.0 | 13563132057.0 | 45752336036.0 | 301025000000.0 | 25000000000000.0 |
| GDP | 177.0 | 169 | 115 billion | 3 | | | | | | | |
| GDP (growth) | 177.0 | | | 0.04103841807909606 | 0.06664141230381408 | -0.291 | 0.0239 | 0.0393 | 0.0581 | 0.263 |
| Population (2022) | 177.0 | | | 43688866.220338985 | 156054011.52471521 | 11312.0 | 2388992.0 | 9038309.0 | 33475870.0 | 1425893465.0 |
| GDP per capita | 177.0 | | | 16825.977401129945 | 23072.367010953225 | 238.0 | 2322.0 | 6728.0 | 20795.0 | 127000.0 |
| Share of World GDP | 177.0 | | | 0.00555367231638418 | 0.023912501498478594 | 0.0 | 0.0001 | 0.0005 | 0.003 | 0.25 |

图 8.9：Julius 生成的数据描述性统计

这段代码是由 Julius 编写的，和我们之前写的代码一样。它为我们节省了大量的人力时间。让我们看看 Julius 为我们写的总结。

数据集的描述性统计信息已计算完毕。以下是发现的总结：

“#”列的值范围从 1 到 177，平均值为 89，表明它可能是一个索引或排名。

共有 177 个不同的国家。

“GDP (nominal, 2022)”列显示 GDP 值范围广泛，平均值约为 5589 亿，最大值为 25.46 万亿，表明各国经济存在显著差异。

“GDP (growth)”列的值在 -29.1% 到 57.8% 之间，平均增长率为 4.1%。

人口数字也差异很大，平均值约为 4370 万，标准差显著，表明在人口规模方面存在多样化的国家集合。

GDP (nominal, 2022)、Population (2022) 和 GDP per capita 的分布已可视化：

![](img/047682dbefd0f3ef8657502a0801d589_479_0.png)

图 8.10：GDP (nominal, 2022)、Population (2022) 和 GDP per capita 的分布

GDP (nominal, 2022) 分布呈现右偏分布，表明少数国家拥有非常高的 GDP，而大多数国家的 GDP 较低。

Population (2022) 分布也是右偏的，表明大多数国家人口较少，少数国家人口非常多。

GDP per capita 分布似乎也是右偏的，大多数国家的人均 GDP 较低，而人均 GDP 较高的国家较少。

我们得到的结果再好不过了。该工具详细解释了一切，我们无需再问任何问题。在数据分析和可视化方面，它确实是一颗瑰宝。

我们将看到 Julius 编写的代码和创建的饼图，以显示名义 GDP 最高的前 10 个国家的 GDP 占比。

```python
# Sorting the dataframe by GDP (nominal, 2022) to get the top 10 countries
top_countries = df.sort_values(by='GDP (nominal, 2022)', ascending=False).head(10)
# Plotting the pie chart for the % share of World GDP of the top 10 countries
plt.figure(figsize=(10, 10))
plt.pie(top_countries['Share of World GDP'], labels=top_countries['Country'], autopct='%1.1f%%', startangle=140)
plt.title('Top 10 Countries by % Share of World GDP')
plt.axis('equal') # Equal aspect ratio ensures that pie is drawn as a circle.
plt.show()
```

这里使用了 pandas 的 `.sort_values()` 方法，将各国的名义 GDP 按降序排列。然后绘图就很简单了，可以创建饼图。

## 图 8.11：按世界GDP份额分布

全球约99%的GDP由这10个国家获取。财富分配存在显著失衡，较贫穷的国家仍然落后。

接下来，我们查看前10个国家的人均GDP。

## 图 8.12：按人均GDP分布

从前面的饼图中，我们可以看到大多数国家是欧洲国家，它们拥有非常高的生活水平，这反映在每个公民所拥有的财富（人均GDP）上。卡塔尔是一个石油资源丰富的国家，新加坡和美国则是发达国家。

## 图 8.13：按最大GDP增长率分布的国家

从前面的饼图中，我们可以看到所有国家的规模都较小，即人口较少，这就是为什么我们能看到较高的GDP增长率。此可视化有助于快速识别哪些国家相对于其同行正在经历最快速的经济扩张。

## GDP增长最慢的10个国家

## 图 8.14：按最小GDP增长率分布的国家

我们可以看到一些来自非洲的国家，如摩洛哥、苏丹和中非共和国，它们的GDP增长最低。但令人惊讶的是日本也出现在名单上，其经济每年都在萎缩或变小。

## 使用无代码或低代码工具进行数据分析

在数据分析领域，无代码和低代码工具的出现彻底改变了企业运营和决策的方式。这些工具使数据分析民主化，不仅让数据科学家和IT专业人员能够使用，也让各个部门的个人都能使用。

无代码工具是允许用户在不编写一行代码的情况下开发应用程序或执行复杂任务的平台。它们通常使用图形用户界面，例如拖放构建器，使非技术用户能够创建应用程序或分析数据。

另一方面，低代码工具需要一些编码，但比传统开发少得多。它们提供预构建的组件和用于应用程序开发的可视化界面，减少了所需的手动编码量并加速了开发过程。

有一些工具，如Gigasheet、Mito、PivotTableJS、Drawdata、PyGWalker、Visual Python、TF Playground和ydata-Profiling，它们是无代码工具。这些工具对于基于数据科学的项目非常有用，可以提高效率和生产力。我们将通过每个工具的一些特性和一些演示来深入了解这些工具。

## Gigasheet

Gigasheet是一个基于浏览器的无代码工具，用于分析数据。它可以处理多达10亿+行数据，并使用AI进行数据分析。它是Excel和Pandas的结合，为数据消费提供了很大的空间。它还可以用于分组、绘图、合并、排序和描述性统计。

它还可以从AWS S3、Drive、数据库等导入数据。

Gigasheet还提供了一个API，有助于自动化重复任务和安排导入导出。

## Mito

Mito是一个开源工具，可以在Jupyter Notebook的电子表格界面中分析数据，无需编写任何代码。它有助于代码生成。

安装过程如下：

```
!python -m pip install mitosheet
```

激活过程如下；我们在Jupyter中写入这两个命令。

```
!python -m jupyter nbextension install --py --user mitosheet
!python -m jupyter nbextension enable --py --user mitosheet
```

数据格式如下所示。我们需要安装mitosheet，然后使用以下代码：

```
import mitosheet
mitosheet.sheet(analysis_to_replay="id-xrfnfteibq")
```

## 图 8.15：Mitosheet数据表示

我们还可以通过点击AI选项来提供提示以获取结果。表示的截图如下。

## 图 8.16：支持AI选项的Mitosheet数据表示

这是Mito自动生成的代码。

```
from mitosheet.public.v3 import *; # Analysis Name:id-xrfnfteibq;
import pandas as pd
# Imported Sheet2 from GDP data.xlsx
sheet_df_dictionay = pd.read_excel(r'GDP data.xlsx', engine='openpyxl',
sheet_name=['Sheet2'], skiprows=0)
Sheet2 = sheet_df_dictionay['Sheet2']
```

## PivotTableJS

PivotTableJS为Jupyter Notebooks创建数据透视表、聚合和图表。表示如下。

## 图 8.17：PivotTable JS数据表示

在前面的截图中，我们使用PivotTable JS工具创建了一个数据透视表。在生成透视和聚合时，它是一个非常方便的工具。

## Drawdata

Drawdata是一个在Jupyter中绘制数据集的工具。我们需要安装drawdata包。

```
!python -m pip install drawdata
```

绘制数据的代码如下。

```
from drawdata import draw_scatter
draw_scatter()
```

draw_scatter()函数用于创建数据，然后我们可以从Jupyter下载它。

## 图 8.18：使用Draw Data生成数据

画笔被随机用来画线，然后下载.json文件。它是字典（键值对）格式。看起来很不错，是生成数据的好工具。

## PyGWalker

PyGWalker是一个开源工具，可以将pandas数据框转换为Tableau风格的界面以进行数据探索。我们使用的代码如下。

```
!pip install pygwalker
import pygwalker as pyg
walker = pyg.walk(df)
```

我们需要安装pygwalker库，然后导入pygwalker模块。.walk()方法用于创建Tableau界面。

## 图 8.19：PyGWalker创建的Tableau界面

前面的截图显示创建的界面看起来与Tableau完全一样。每个国家的名义GDP按降序显示。

当我们想在Jupyter上尝试各种可视化时，它是一个极好的工具，而且只需几行代码就能创建界面。

## Visual Python

Visual Python是一个基于GUI的Python代码生成器，用于数据科学，是Jupyter Lab、Jupyter Notebook和Google Colab的扩展。

https://visualpython.ai/visualpython-desktop

还有一些其他工具，如pandas-profiling、d-tale、sweetviz和autoviz，在前几章中已经详细解释和演示。我们也可以尝试这些工具。

https://opendatascience.com/top-low-code-and-no-code-platforms-for-data-science-in-2023/

https://www.linkedin.com/pulse/rise-no-codelow-code-data-analysis-tools-insights-every-shivam-bansal/

https://www.blog.dailydoseofds.com/p/8-immensely-powerful-no-code-tools

https://www.blog.dailydoseofds.com/p/gigasheet-effortlessly-analyse-upto

https://www.blog.dailydoseofds.com/p/mito-just-got-supercharged-with-ai

https://www.blog.dailydoseofds.com/p/a-no-code-tool-to-create-charts-and

https://www.blog.dailydoseofds.com/p/drawdata-the-coolest-tool-to-create

https://www.blog.dailydoseofds.com/p/the-pandas-dataframe-extension-every

https://www.blog.dailydoseofds.com/p/this-gui-tool-can-possibly-save-you

## 结论

利用Python分析真实世界的数据集使我们能够获得有价值的见解并做出数据驱动的决策。Python作为一种通用且广泛使用的语言，提供了各种库和工具，可以简化和简化数据分析过程。

在本章中，我们学习了如何使用pandas等库进行数据操作，以及seaborn进行数据可视化。我们看到了这些工具如何与Python结合使用来加载、清理、预处理和可视化数据，使其更易于理解和解释。

我们处理了一个关于国家GDP的真实世界数据集，并得出了许多数据驱动的见解。我们还进行了统计数据分析以及探索性数据分析。

此外，我们还尝试了AI、无代码和低代码工具，如Julius、PyGWalker、Visual Python、PivotTable JS、Draw Data、Mito等。这些工具非常高效且富有成效，可以为每项任务节省大量人力时间。在下一章也是最后一章中，我们将查看附录，其中将包含对Python编程和数据分析至关重要的各种Python函数和包。

## 附录

## A Python 速查表

## 简介

这是本书的最后一章，在这里，我们将了解 Python 中使用的函数，无论是从数据分析的角度还是从简单的编程角度来看。这将是一个全面的速查表，包含 Python 语法、关键字、数据类型、内置函数和其他相关内容的精炼概述。

Python 是一种非常灵活的编程语言，拥有庞大的贡献者社区，以其简洁性和可读性著称，其应用范围从 Web 开发到人工智能。本章中的速查表将对你的 Python 使用非常方便，无论你是初学者还是需要复习概念的行业专业人士。

速查表将涵盖 Python 编程基础、各种数据类型、控制结构、函数、类以及更多概念。还包括 Python 文件处理和异常处理等技术，以及深入探讨构建数据科学产品和人工智能应用所需的库和工具。

请记住，虽然这个速查表提供了坚实的基础，但学习 Python 的最佳方式是通过构建项目、练习面试题和参与开源贡献。将本指南作为起点；不要害怕尝试、犯错并从中学习。编码愉快！

## 结构

在本章中，我们将讨论以下主题：

- Python 基础
- Python 语法和关键字
- Python 数据类型
- 创建、命名和使用变量
- 算术、比较、逻辑和赋值运算符
- 创建单行和多行注释
- 控制结构
- 条件语句
- 循环和控制语句，如 break、continue 和 pass
- 数据结构
- 列表
- 元组
- 字典
- 集合
- 函数
- 定义函数
- 匿名 lambda 函数
- 内置函数
- 面向对象编程系统 (OOPS)
- 定义类、创建对象、实例变量和方法
- 异常
- 定义异常、使用 try、except、finally 处理异常

## Python 基础

Python 基础包括基本的 Python 语法和关键字，存在的数据类型如布尔型、数值型和字符串型，创建、命名和使用变量，算术、逻辑、比较和赋值运算符，以及创建单行和多行注释。这些概念是任何 Python 程序员日常使用的。它们构成了 Python 编程的基础。

Python 内置关键字如下：
False, Class, finally, is, return, None, continue, for, lambda, try, True, def, from, nonlocal, while, and, del, global, not, with, as, elif, if, or, yield, assert, else, import, pass, break, except, in, raise

对于各种 Python 数据类型，有数值型、复数型、布尔型和对象型。

```
x = 10 # int
y = 20.5 # float
z = 1j # complex
s = “hello” # str
b = True # bool
```

Python 变量在赋值时创建。这很简单，但在创建变量时需要遵循一些规则。Python 中的变量名可以是任意长度，可以由大写和小写字母 (A-Z, a-z)、数字 (0-9) 和下划线字符组成。但是，它们不能以数字开头。

```
x = 5
y = "John"
print(x)
print(y)
```

算术运算符有 +, -, *, /, %, **, 和 //。

逻辑运算符有 and, not, or。

比较运算符有 ==, !=, >, <, >=, 和 <=。

赋值运算符有 =, +=, -=, *=, /=, %=, //=, **=, &=, |=, ^=, >>=, 和 <<=。

```
x = 5 (赋值运算符)
x+=5 (加法赋值) # 等同于 x = x+5
x-=5 (减法赋值) # 等同于 x = x-5
x*=5 (乘法赋值) # 等同于 x = x*5
x/=5 (除法赋值) # 等同于 x = x/5
x//=5 (整除赋值) # 等同于 x = x //5
x%=5 (取模赋值) # 等同于 x = x%5 (返回除法的余数)
x**=5 (幂赋值) # 等同于 x = x**5
#(将变量提升到右侧值的幂次)
```

我们可以使用 # 符号进行单行注释，使用 ''' 或 """ 进行多行注释。

```
# 这是一个单行注释
```

```
'''
这是一个
多行注释
'''
```

```
"""
这也是一个
多行注释
"""
```

## 控制结构

Python 控制结构包含条件语句，如 if、elif 和 else 语句，以满足特定条件。流程结构如下：

```
x = 10
if x > 5:
    print("x is greater than 5")
```

如果我们检查 elif 语句，那么：

```
x = 10
if x > 10:
    print("x is greater than 10")
elif x == 10:
    print("x is equal to 10")
```

要么使用 if 语句满足第一个条件，要么使用 elif 语句满足下一个条件。如果没有任何条件满足，则不会打印任何内容。如果我们想在没有任何条件满足时打印内容，我们也可以添加一个 else 语句，如下所示：

```
x = 10
if x > 10:
    print("x is greater than 10")
elif x == 10:
    print("x is equal to 10")
else:
    print("X is less than 10")
```

在这种情况下，只有 if 条件和 else，其中一个会被满足，不需要 elif 语句。

Python 中使用两种循环：while 循环和 for 循环。

## While 循环

```
i = 1
while i <= 10:
    print(i)
    i += 1
```

while 循环遍历一个代码块并累加直到达到指定数字。如果不使用 i+=1，那么循环将进入无限循环，循环将持续进行。

## For 循环

```
for i in range(1, 11):
    print(i)
```

Python 中的 for 循环遍历一个序列（无论是列表、元组还是字符串）。在这种情况下，range 函数给出 1 到 10 的输出，不包括 11。

## 控制语句

有像 break、continue 和 pass 这样的语句，用于离开循环或继续下一次迭代。

```
# 在 while 循环中使用 break
counter = 0
while True:
    print(f"Current counter value: {counter}")
    # 当计数器达到 3 时中断循环
    if counter == 3:
        print("Breaking out of the loop.")
        break
    # 增加计数器
    counter += 1
# 输出:
# Current counter value: 0
# Current counter value: 1
# Current counter value: 2
# Current counter value: 3
# Breaking out of the loop.
```

在代码中，while True 创建了一个无限循环。当计数器变量达到 3 时，break 语句退出循环。

Python 中的 continue 关键字用于 for 和 while 循环中，以跳过当前迭代中循环内的其余代码，并移动到下一次迭代。

```
# 示例：在循环中跳过奇数
for i in range(1, 11):
    # 跳过偶数
    if i % 2 != 0:
        continue
    # 这部分代码将被奇数跳过
    print(f"Even number: {i}")
print("Loop finished")
```

for 循环从 1 迭代到 10。然后使用 if 语句检查奇数，并找到 continue 关键字。当前迭代中循环内的代码被跳过，并移动到下一次迭代。然后只打印偶数，并打印 Loop finished 语句。continue 语句通过根据条件跳过特定迭代来帮助控制循环的流程。

pass 关键字被放置为一个代码块，当我们不执行任何操作时使用。

```
def process_data(data):
    # 检查数据是否有效
    if data is None:
        # 如果数据是 None，暂时不做任何操作
        pass
    else:
        # 处理数据
        print(f"Processing data: {data}")
# 示例用法
process_data(None)
process_data("Hello, World!")
```

在示例中，process_data() 函数检查提供的数据是否为 None。pass 语句用于表示不需要采取任何操作。

## 数据结构

Python 中的数据结构主要包括列表、字典、集合、元组，每种数据结构都有相应的方法，我们将在下文中列出。它们都是内置的，并在应用时提供各种功能。

## 列表

列表是方括号内由逗号分隔的异构元素（如整数、浮点数、布尔值、字符串数据类型）的集合。

```
numbers = [1, 2, 3, 4, 10]
names = ['Jenny', 'Sam', 'Alexis']
mixed = ['Jenny', 1, 2]
list_of_lists = [['a', 1], ['b', 2]]
```

`list_of_lists` 变量也称为嵌套列表（列表中的列表）。

以下是列表的几种方法，附有示例和说明。

将元素 `x` 添加到列表末尾

```
my_list = [1, 2, 3]
my_list.append(4)
print(my_list)
# Output: [1, 2, 3, 4]
```

通过从可迭代对象添加元素来扩展列表。

```
my_list = [1, 2, 3]
my_list.extend([4, 5, 6])
print(my_list)
# Output: [1, 2, 3, 4, 5, 6]
```

`insert(i, x)` 在列表的指定索引 `i` 处插入元素 `x`

```
my_list = [1, 2, 3]
my_list.insert(1, 4)
print(my_list)
# Output: [1, 4, 2, 3]
```

从列表中移除第一个出现的元素 `x`

```
my_list = [1, 2, 3, 2]
my_list.remove(2)
print(my_list)
# Output: [1, 3, 2]
```

移除并返回索引 `i` 处的元素。如果未提供 `i`，则移除并返回最后一个元素。

```
my_list = [1, 2, 3]
popped_element = my_list.pop(1)
print(popped_element)
# Output: 2
```

返回元素第一次出现的索引

```
my_list = [1, 2, 3, 2]
index_of_2 = my_list.index(2)
print(index_of_2)
# Output: 1
```

返回元素 `x` 在列表中出现的次数。

```
my_list = [1, 2, 3, 2]
count_of_2 = my_list.count(2)
print(count_of_2)
# Output: 2
```

按升序对列表元素进行排序。

```
my_list = [3, 1, 4, 1, 5, 9, 2]
my_list.sort()
print(my_list)
# Output: [1, 1, 2, 3, 4, 5, 9]
```

反转列表的元素。

```
my_list = [1, 2, 3]
my_list.reverse()
print(my_list)
# Output: [3, 2, 1]
```

## 元组

元组是不可变的数据，这意味着我们无法在创建后修改元组的元素。

返回元组中指定值 `x` 第一次出现的索引。也可以提供 `start` 和 `end` 参数来指定搜索范围。

```
my_tuple = (10, 20, 30, 20, 40, 20, 50)
index_of_20 = my_tuple.index(20)
print(index_of_20)
# Output: 1
# 指定 start 和 end 参数
my_tuple = (10, 20, 30, 20, 40, 20, 50)
index_of_20_after_index_2 = my_tuple.index(20, 2)
print(index_of_20_after_index_2)
# Output: 3
```

## 字典

字典是键值对形式的数据结构。键通常被索引且是唯一的。字典用“{}”表示，由冒号分隔的键值对组成。

以下是字典可以使用的一些方法。

它从字典中移除所有项目。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
my_dict.clear()
print(my_dict)
# Output: {}
```

返回字典的浅拷贝。

```
original_dict = {'a': 1, 'b': 2, 'c': 3}
copied_dict = original_dict.copy()
print(copied_dict)
# Output: {'a': 1, 'b': 2, 'c': 3}
```

返回指定键的值。如果未找到键，则返回默认值，如果未提供默认值则返回 `None`。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
value_of_b = my_dict.get('b')
print(value_of_b)
# Output: 2
```

```
value_of_d = my_dict.get('d', 'Key not found')
print(value_of_d)
# Output: 'Key not found'
```

以元组形式返回字典的内容。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
dict_items = my_dict.items()
print(dict_items)
# Output: dict_items([('a', 1), ('b', 2), ('c', 3)])
```

给出字典的键。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
dict_keys = my_dict.keys()
print(dict_keys)
# Output: dict_keys(['a', 'b', 'c'])
```

给出字典的值

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
dict_values = my_dict.values()
print(dict_values)
# Output: dict_values([1, 2, 3])
```

移除具有特定键的元素并返回其值。如果未找到键，则引发 `KeyError`，如果提供了默认值则返回该值。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
popped_value = my_dict.pop('b')
print(popped_value)
# Output: 2
```

```
# 使用默认值
my_dict = {'a': 1, 'b': 2, 'c': 3}
popped_value = my_dict.pop('d', 'Key not found')
print(popped_value)
# Output: 'Key not found'
```

移除并返回最后插入的键值对（作为元组）。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
popped_item = my_dict.popitem()
print(popped_item)
# Output: ('c', 3)
```

使用另一个字典或键值对的可迭代对象来更新字典。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
new_dict = {'b': 4, 'd': 5}
my_dict.update(new_dict)
print(my_dict)
# Output: {'a': 1, 'b': 4, 'c': 3, 'd': 5}
```

返回特定键的值。如果未找到键，则插入该键并设置为默认值，如果未提供默认值则设置为 `None`。

```
my_dict = {'a': 1, 'b': 2, 'c': 3}
value_of_d = my_dict.setdefault('d', 0)
print(value_of_d)
# Output: 0
```

## 集合

集合是无序的数据类型集合，可以迭代和修改，且不包含重复元素。

```
S = {1,2,3} #这是一个集合
```

集合中使用的一些方法如下。

将指定元素添加到集合中。

```
my_set = {1, 2, 3}
my_set.add(4)
print(my_set)
# Output: {1, 2, 3, 4}
```

从可迭代对象（例如列表、集合）向集合添加元素。

```
my_set = {1, 2, 3}
my_set.update([3, 4, 5])
print(my_set)
# Output: {1, 2, 3, 4, 5}
```

从集合中移除指定元素。如果元素不存在，则引发 `KeyError`。

```
my_set = {1, 2, 3, 4, 5}
my_set.remove(3)
print(my_set)
# Output: {1, 2, 4, 5}
```

如果存在，则从集合中移除指定元素。如果未找到元素，则不会引发错误。

```
my_set = {1, 2, 3, 4, 5}
my_set.discard(3)
print(my_set)
# Output: {1, 2, 4, 5}
```

从集合中移除并返回一个任意元素。如果集合为空，则引发 `KeyError`。

```
my_set = {1, 2, 3, 4, 5}
popped_element = my_set.pop()
print(popped_element)
print(my_set)
# Output: (一个任意元素)
# Output: 移除该元素后的集合
```

从集合中移除所有元素。

```
my_set = {1, 2, 3, 4, 5}
my_set.clear()
print(my_set)
# Output: set()
```

`union(set)` 返回一个新集合，包含两个集合中的所有（唯一）元素。

```
set1 = {1, 2, 3}
set2 = {3, 4, 5}
union_set = set1.union(set2)
# 或者：union_set = set1 | set2
print(union_set)
# Output: {1, 2, 3, 4, 5}
```

`intersection(set)` 返回一个新集合，包含两个集合的公共元素。

```
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
intersection_set = set1.intersection(set2)
# 或者：intersection_set = set1 & set2
print(intersection_set)
# Output: {3, 4}
```

## 函数

Python 中的函数使用 `def` 关键字创建，后跟函数名，然后是一组包含参数的括号。其主要目的是将问题分解成更小的部分，并在以后重用代码。

## 定义函数

这是一个基本示例，用于理解 Python 中函数的工作原理。

```
def add_numbers(num1, num2):
    sum = num1 + num2
    return sum
```

函数名是 `add_numbers`，有参数 `num1` 和 `num2` 用于将它们相加。目的是将两个数字相加。最后返回 `sum` 变量。

我们可以通过以下方式调用函数：

```
print(add_numbers(3, 5))
# Output: 8
```

我们需要使用函数 `add_numbers` 并传递两个数字，例如本例中的 `3` 和 `5`。结果是两个数字的和。

## Lambda 匿名函数

Lambda 函数用于创建匿名的短生命周期函数。它使用 `lambda` 关键字创建，后跟参数。当使用 `def` 关键字创建函数显得冗余时，可以使用它。

```python
# 常规函数定义
def add(x, y):
    return x + y

# 等效的 lambda 函数
lambda_add = lambda x, y: x + y

# 使用两个函数
result1 = add(3, 5)
result2 = lambda_add(3, 5)

print("常规函数的结果:", result1)
print("Lambda 函数的结果:", result2)
```

在前面的代码片段中，`add` 是一个普通函数，`lambda_add` 是等效的 lambda 函数。

Lambda 函数也常与 `sorted()` 或 `map()` 等函数一起使用。

```python
# 表示姓名和年龄的元组列表
people = [("Akshay", 25), ("Ravi", 15), ("Rahul", 35)]
```

```python
# 根据第二个元素（年龄）对元组列表进行排序
sorted_people = sorted(people, key=lambda person: person[1])
```

```python
print("排序后的人员:", sorted_people)
```

在前面的代码中，lambda 函数用作 `sorted()` 函数的 `key` 参数。

该 lambda 函数提取每个元组的第二个元素（索引 1），即年龄。

代码的输出结果如下。

```
排序后的人员: [('Ravi', 15), ('Akshay', 25), ('Rahul', 35)]
```

排序后的元组列表按年龄升序排列。

## 内置函数

内置函数是安装 Python 编译器时就已经提供的函数。Python 有很多内置函数，如下所示：

- `print()` - 将指定消息打印到屏幕。
- `len()` - 返回对象的长度。
- `type()` - 返回对象的类型。
- `int()`、`float()`、`str()` - 转换对象类型。
- `range()` - 生成一个数字序列。
- `list()`、`tuple()`、`dict()`、`set()` - 转换为列表、元组、字典、集合。
- `input()` - 允许用户输入。

还有许多其他内置函数，有助于执行操作以解决问题。

## 面向对象编程系统

面向对象编程系统（OOPS）是一种使用对象、类和方法来创建和组织代码的编程系统。在 Python 中，一切都是对象。

## 定义类、创建对象、实例变量和方法

Python 中的类是创建对象的主要模板。对象是类的实例。类定义了该类型所有对象共有的属性和行为。

我们将通过一段参考代码来逐一理解这些概念。

```python
# 在 Python 中定义一个类
class Vehicle:
    # 这是构造函数
    def __init__(self, name, color):
        self.name = name # 实例变量
        self.color = color # 实例变量

    # 这是一个实例方法
    def get_info(self):
        return f"Vehicle [Name: {self.name}, Color: {self.color}]"

# Python 中的继承
class Car(Vehicle):
    def __init__(self, name, color, company):
        # 调用父类的构造函数
        super().__init__(name, color)
        self.company = company # 额外的实例变量

    # 重写 get_info 方法
    def get_info(self):
        return f"Car [Name: {self.name}, Color: {self.color}, Company: {self.company}]"

# 创建一个对象（类的实例）
vehicle = Vehicle("Vehicle1", "Red")
print(vehicle.get_info()) # 输出: Vehicle [Name: Vehicle1, Color: Red]

# 创建派生类的对象
car = Car("Car1", "Blue", "Company1")
print(car.get_info()) # 输出: Car [Name: Car1, Color: Blue, Company: Company1]
```

在前面的 Python 程序中：

`Vehicle` 是一个类，它有两个实例变量：`name` 和 `color`，以及一个实例方法：`get_info()`。

`Car` 是一个继承自 `Vehicle` 类的类。它添加了一个实例变量：`company`，并重写了 `get_info` 方法。

类的实例（或对象）通过调用类（就像函数调用一样）并向该方法传递任何必需的参数来创建。

实例方法是类的一部分函数，它们可以访问类的实例变量。

继承是一种从现有类派生新类的机制。派生类（子类）继承基类（父类）的属性和方法。

Python 中的多态性通过在派生类中重写方法来体现。派生类可以提供其对基类已有方法的实现。

## 异常

Python 中的异常是可能改变程序控制流的情况。它们在错误发生时被触发，并在代码中显示出来。它们由 `try`、`except`、`else` 和 `finally` 关键字、`assert` 语句以及 Python 解释器处理。

## 定义异常、使用 try、except 和 finally 处理异常

`try` 块用于测试代码块是否有错误，`except` 块处理错误，而 `finally` 块无论 `try` 和 `except` 块的结果如何都会执行代码。

这是一个示例代码。

```python
try:
    print(1 / 0)
except ZeroDivisionError:
    print('不能除以零！')
finally:
    print('这行代码总会被执行。')
```

我们执行了除以零的操作，并在 `except` 块中捕获了 `ZeroDivisionError`。

我们可以使用 `raise` 关键字来引发异常。它通常与异常类型或异常实例作为参数一起使用。

```python
raise ValueError('发生了一个值错误。')
```

我们可以通过在 `except` 子句中提供异常类型的元组来捕获多个异常。

```python
try:
    # 可能引发异常的代码
    pass
except (TypeError, ValueError) as e:
    print(f'捕获到一个异常: {e}')
```

Python 有几个内置异常，例如 `ValueError`、`TypeError`、`KeyError` 等。每个错误都有其发生的场景。

## 结论

这标志着 Python 速查表的结束，我们涵盖了从 Python 基础到各种运算符，再到控制结构、循环、数据类型、数据结构及其函数，以及如何定义函数、lambda 函数、OOPS（面向对象编程系统）和异常。在前面的章节中，我们已经介绍了很多关于 pandas、numpy、matplotlib、seaborn 等库的函数，以展示数据分析、数据清洗、数据可视化和统计分析。

在前面的章节中，我们还介绍了使用 BeautifulSoup 和 Pandas 从各种网站抓取数据的 Web 抓取技术。我们还包含了时间序列分析及相关软件包，以及一些自动化工具。我们还介绍了一些无代码和低代码工具，如 Julius、d-tale、pandas-profiling、sweetviz 等。

我希望我在编写这本书时做得很好，更希望我的读者在阅读这本书后会非常满意并在职业生涯中有所成长。我始终乐于接受建议和建设性的批评，以便我能学习并做出更多贡献。

## 参考资料

- https://static.realpython.com/python-cheat-sheet.pdf
- https://ehmatthes.github.io/pcc_3e/cheat_sheets/
- https://www.codewithharry.com/notes/
- https://www.datacamp.com/cheat-sheet/getting-started-with-python-cheat-sheet
- https://ehmatthes.github.io/pcc_3e/
- https://hackr.io/blog/python-cheat-sheet
- https://www.pythoncheatsheet.org/cheatsheet/exception-handling
- https://www.geeksforgeeks.org/python-exception-handling/
- https://realpython.com/python-exceptions/
- https://www.coursera.org/tutorials/python-exception-cheat-sheet
- https://realpython.com/python3-object-oriented-programming/
- https://www.learnbyexample.org/python-classes-and-objects/

## 索引

### 符号

- `.groupby()` 方法
- `.isnull()` 函数
- `.pie()` 方法
- `.sort_values()` 方法

## A

- **Anaconda**
  - 关于
  - 环境，使用
  - 安装步骤
- **ARIMA（自回归积分滑动平均模型）**
- **ASR（自动语音识别）**
  - 关于
  - Python 代码，实现
  - ASR，技术
    - 声学，建模
    - 深度，学习
    - 端到端模型
    - 特征，提取

## A

语言，建模 [188](188)
音频数据
关于 [176](176)
Python 库，操作
音频数据，概念
振幅，位深度 [176](176)
采样率 [176](176)
频谱图 [177](177)
波形 [177](177)
音频信号
关于 [183](183)
处理技术 [184](184)
Python，实现
音频信号，领域
音频效果 [184](184)
音频合成 [184](184)
数据存储，压缩 [184](184)
音乐信息检索 [184](184)
噪声消除 [184](184)
语音，处理 [184](184)
音频信号，MFCCs 方法
离散余弦变换，应用 [185](185)
傅里叶变换，应用 [185](185)
对数，取对数 [185](185)
梅尔滤波器组，应用 [185](185)
信号，分帧 [185](185)
增广迪基-福勒 (ADF) 检验 [129](129)
自动时间序列库

## B

- 带通滤波器 [185](185)
- beautiful soup [21](21)
- Beautiful Soup [29](29)
- BeautifulSoup

## C

卷积神经网络 (CNNs) [164](164)
相关矩阵 [83](83)

## D

- 数据获取，方式
  - API，使用 [23](23)
  - 数据调查，收集 [22](22)
  - 网站，爬取 [23](23)
- 数据分析
  - 关于 [2](2)
  - 决策应用 [4](4)
  - 决策，作用 [3](3)
  - 函数，库探索 [9](9)
  - 重要性 [3](3)
  - 策略，挑战 [3](3)
  - 工具，技术 [5](5)
- 数据分析，探索方法
  - 相关性分析
  - 数据分布分析 [77](77)
  - 描述性统计
  - 降维
  - 斯皮尔曼相关系数 [83](83)
- 数据分析，关键步骤
  - 数据收集 [4](4)
  - 数据，探索 [4](4)
  - 数据，建模 [4](4)
  - 数据准备，清洗 [4](4)
  - 数据，可视化 [5](5)
- 数据分布分析
  - 关于 [77](77)
  - ECDF（经验累积分布函数） [78](78)
  - 直方图 [77](77)
  - KDE（核密度估计） [77](77)
  - 分位数-分位数图 [79](79)
- 数据错误，修复 [47](47)
- 数据错误，技术
  - 数据验证 [47](47)
  - 不一致性，异常值处理 [52](52)
  - 缺失值，处理
- 数据集成
  - 关于 [64](64)
  - concat 函数，使用
  - join() 函数，使用 [68](68)
  - merge 操作，使用 [67](67)
- 数据准备
  - 关于 [46](46)
  - 数据，确保 [69](69)
  - 重要性 [46](46)
- 数据准备，库
  - ftfy [69](69)
  - Polars [69](69)
  - Pyjanitor [68](68)
- 数据准备，技术
  - 数据可比性 [70](70)
  - 数据一致性 [70](70)
- 数据质量
  - 关于 [22](22)
  - 专用库，访问
- 数据转换
  - 关于 [56](56)
  - 归一化 [60](60)
  - 标准化 [59](59)
  - 变量，创建
- 数据转换，特征
  - 对数变换
  - 平方根变换 [63](63)
- 数据可视化 [5](5)
- 数据可视化，原则
  - 准确性 [6](6)
  - 清晰性 [6](6)
  - 一致性 [6](6)
  - 情境化 [7](7)
  - 交互性 [6](6)
  - 相关性 [6](6)
  - 简洁性 [6](6)
- 数据可视化，原因
  - 简化复杂性 [6](6)
  - 数据沟通，改进 [6](6)
  - 决策，增强 [6](6)
  - 促进数据，探索 [6](6)
  - 洞察，模式揭示 [6](6)
  - 支持，叙事 [6](6)
- 数据可视化，类型
  - 条形图 [7](7)
  - 热力图 [7](7)
  - 直方图 [7](7)
  - 折线图 [7](7)
  - 饼图 [7](7)
  - 散点图 [7](7)
- df.columns [13](13)
- df.describe() [15](15)
- df.head() [12](12)

## E

EDA，案例研究
- 数据集，制造业 [100](100)
- 金融数据集 [99](99)
- 医疗保健数据集 [99](99)
- 零售销售 [99](99)
EDA 数据探索，类型
- 双变量分析 [87](87)
- 聚类分析 [90](90)
- 多变量分析 [88](88)
- 趋势，模式识别 [89](89)
- 单变量分析 [86](86)
EDA（探索性数据分析）
- 关于 [73](73)
- 数据，探索 [85](85)
- 重要性 [73](73)
EDA，过程步骤
- 数据，清洗 [73](73)
- 数据，收集 [73](73)
- 数据，探索 [73](73)
- 假设生成 [74](74)
- 洞察，总结 [74](74)
EDA，工具
- D-tale
- Pandas，分析
EDA 与 Python，可视化
确保数据质量 [43](43)
确保数据质量，步骤
- 数据集成 [44](44)
- 数据验证 [43](43)
指数平滑 [154](154)
extract_table_data() [26](26)
extra_type 对象 [14](14)

## F

Ftfy [45](45)

## H

Huggingface [189](189)
HuggingFace [171](171)
假设检验
- 关于 [125](125)
- 方差分析 (ANOVA) [127](127)
- 卡方检验 [126](126)
- 独立 t 检验 [126](126)
- 回归分析 [128](128)
假设检验，统计量
- 系数 [128](128)
- F 统计量 [129](129)
- p 值 [129](129)
- R 平方统计量 [129](129)
- t 统计量 [129](129)

## I

四分位距 (IQR) 技术 [53](53)

## J

Julius
- 关于 [208](208)
- AI 工具，使用 [209](209)
- 数据分析，可视化
- 无代码，低代码工具 [215](215)
- 统计学 [211](211)
Julius，特性
- Drawdata [218](218)
- Gigasheet [215](215)
- Mito [216](216)
- PivotTableJS [217](217)
- PyGWalker [219](219)
- Visual Python [219](219)
Jupyter Notebook，功能
- 编辑选项 [11](11)
- 文件选项 [10](10)
- 插入选项 [11](11)
- 视图选项 [11](11)

## K

峰度 [115](115)

## L

librosa [178](178)
Librosa [186](186)
librosa.fft_frequencies() [180](180)
线性回归 [205](205)

## M

边际
- minds 变量 [191](191)

## N

np.log() 函数 [61](61)
Numpy [45](45)

## P

- pairplot() 函数 [88](88)
- Pandas [45](45)
- pandas.read_html() [38](38)
- pd.read_csv() 函数 [12](12)
- pipeline() 函数 [192](192)
- Polars [45](45)
- 主成分分析 (PCA) [83](83)
- 概率分布 [116](116)
- 概率分布，类型
  - 二项分布 [122](122)
  - Lambda 分布 [121](121)
  - 正态分布
  - 泊松分布 [120](120)
  - 均匀分布 [120](120)
- Pyjanitor [45](45)
- PyMC3 [102](102)
- pynytimes 库 [40](40)
- Python
  - 关于 [7](7)
  - Anaconda [8](8)
  - Matplotlib 库 [17](17)

## R

真实世界数据集
- 关于 [196](196)
- 复杂性，处理 [198](198)
- Python，分析 [195](195)
真实世界数据集，特性
- 偏见主题，包括 [197](197)
- 异构 [196](196)
- 大规模 [196](196)
- 混乱，非结构化 [196](196)
- 时间，空间方面 [196](196)
循环神经网络 (RNN) [164](164)
requests [38](38)
Requests [24](24)
requests.get() [30](30)

## S

scipy [121](121)
Scipy [45](45)
Scrapy [23](23)
seasonal_decompose() 函数 [142](142)
selenium [33](33)
Selenium [23](23)
信号处理
- 关于 [172](172)
- 音频信号，处理 [175](175)
- 自动语音识别 (ASR) [174](174)
- 数据分析，重要性 [173](173)
简单移动平均 (SMA) [152](152)
偏度 [50](50)
specshow() [181](181)
统计分析
- 关于 [103](103)
- 事件预测，进行 [133](133)
- 重要性 [103](103)
- 技术
- 变量，确定 [132](132)
- 工作流程 [103](103)
统计分析，库
- Pingouin [131](131)
- PyMC3 [131](131)
- PyStan [131](131)
- Scikit-learn [130](130)
- Scipy [130](130)
- Statsmodels [130](130)
统计分析，方法
- 描述性统计
- 假设检验 [125](125)
- 概率分布 [116](116)
- 统计检验
统计分析工作流程，步骤
- 数据，探索 [104](104)
- 统计检验 [104](104)
- 变量，选择 [104](104)
统计检验
- 关于 [104](104)
- 结果，解释 [104](104)
- 可视化，报告 [104](104)
statsmodels [102](102)

## T

时间序列分析
- 关于 [137](137)
- 自相关 [147](147)
- 数据，可视化
- 特征 [137](137)
- 重要性 [137](137)
- 偏自相关 [148](148)
- 季节性 [141](141)
- 平稳性，非平稳性
- 趋势，使用
- 白噪声 [149](149)
时间序列分析，类型
- 连续时间序列 [138](138)
- 离散时间序列 [138](138)
- 事件时间序列 [138](138)
- 不规则，规则时间序列 [138](138)
- 长格式 [138](138)
- 度量时间序列 [138](138)
- 多变量时间序列 [138](138)
- 面板数据 [138](138)
- 单变量时间序列 [138](138)
- 宽格式 [138](138)
时间序列预测
- 关于 [151](151)
- ARIMA（自回归积分滑动平均模型）
- 自回归 (AR)
- CNN 和 LSTM，学习 [164](164)
- 指数平滑
- FbProphet [164](164)
- 模型，评估 [165](165)
- 参数，探索 [166](166)
- 简单移动平均 (SMA) [152](152)
时间序列预测，模型
- ACF1 [167](167)
- MAPE（平均绝对百分比误差） [166](166)
- 平均绝对误差 (MAE) [166](166)
- 平均误差 (ME) [166](166)
- 均方误差 (MSE) [166](166)
- RMSE（均方根误差） [166](166)
时间序列预测，参数
- 属性，相关性 [165](165)
- 季节性 [165](165)
- 趋势 [165](165)
时间序列非平稳，性质
- 增广迪基-福勒 (ADF) 检验 [139](139)
- 目视检查 [139](139)
时间序列平稳，性质

## W

- 等待变量 [34](https://example.com/34)
- 网页抓取
    - 库，使用 [24](https://example.com/24)
    - 工具，使用

## Z

- Z分数技术

[OceanofPDF.com](https://oceanofpdf.com)