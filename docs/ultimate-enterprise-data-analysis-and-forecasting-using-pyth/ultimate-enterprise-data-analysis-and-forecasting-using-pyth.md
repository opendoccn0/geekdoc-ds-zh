

# 终极指南

# 使用Python进行企业级数据分析与预测

利用Azure时间序列洞察和AWS预测组件等云平台，结合Python进行深度学习建模，实现时间序列分析与预测

![](img/2118351f9a7fcd5d9f31c52b02964470_0_0.png)

Shanthababu Pandian

# 使用Python进行企业级数据分析与预测

利用Azure时间序列洞察和AWS预测组件等云平台，结合Python进行深度学习建模，实现时间序列分析与预测

Shanthababu Pandian

![](img/2118351f9a7fcd5d9f31c52b02964470_2_0.png)

[www.orangeava.com](http://www.orangeava.com)

版权所有 © 2023 Orange Education Pvt Ltd, AVA™

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或综述中嵌入简短引文。

本书的编写已尽一切努力确保所呈现信息的准确性。然而，本书所含信息按“原样”出售，不附带任何明示或暗示的保证。作者、**Orange Education Pvt Ltd** 或其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害负责。

**Orange Education Pvt Ltd** 已尽力通过适当使用大写字母提供本书中提及的所有公司和产品的商标信息。然而，**Orange Education Pvt Ltd** 无法保证此信息的准确性。本出版物中使用的一般性描述名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

**首次出版：** 2023年12月

**出版方：** Orange Education Pvt Ltd, AVA™

**地址：** 9, Daryaganj, Delhi, 110002

**ISBN：** 978-81-19416-44-8

[www.orangeava.com](http://www.orangeava.com)

# 献词

献给我挚爱的父母：
Shri Pandian Marimuthu Subbiah
Smt Muthulekshmi Pandian

# 关于作者

**Shanthababu Pandian** 拥有电子与通信工程学士学位，随后在印度一所著名大学获得了三个硕士学位——MTech、MBA和M.S.。此外，他完成了德克萨斯大学的人工智能与机器学习研究生课程，以及印度理工学院古瓦哈提分校的数据科学研究生认证。凭借超过21年的信息技术（IT）领域丰富经验，Shanthababu专长于数据工程与分析解决方案、使用敏捷方法论进行开发与实施，以及为英国和美国地区的各种客户构建商业智能（BI）和数据科学产品的复杂数据模型。作为其职责的一部分，Shanthabu习惯于与关键利益相关者和业务团队联络，收集和引导需求，并根据交付框架设计经济高效的数据建模解决方案。他擅长在管理利益相关者和领导不同地点的项目团队成员的同时，缓解项目交付风险。

- 技术作者，任职于：
  - Analytics Vidhya：
    - https://www.analyticsvidhya.com/blog/author/shanthababu/
  - Data Science Central
    - https://www.datasciencecentral.com/author/shanthababup/
- 与以下数据行业进行技术作者合作：
  - Octopus Data Inc. 中国广东省深圳市
  - dezyre.com (https://www.projectpro.io/)
  - neptune.ai
  - StrictlyByTheNumbers.com
  - Shanthababu’s AI Views: https://shanthababu.com/blog-2/
- Packt Publications（英国伯明翰）技术书籍审稿人。审阅了国际作者撰写的30多本关于各种技术方面的书籍
- AIML领域的国内外技术演讲者，已发表40多场网络研讨会
- 印度泰米尔纳德邦多所工程和技术机构的技术导师

# 关于技术审稿人

**S.Ponmalar** 是一名拥有超过25年信息与通信工程领域（包括光通信、网络、机器学习和计算机视觉）实践和领域经验的学者。她获得了安娜大学信息与通信工程博士学位。她是一名公认的导师，指导许多硕士和博士研究生。她在许多知名期刊和会议上发表了30多篇研究论文。她对紧跟最新趋势和技术的兴趣，促使她阅读和审阅来自不同出版商的文章和书籍。

**Vidhya Veerabahu** 是斯里佩兰布杜尔Sri Venkateswara工程学院的IT教授兼系主任。凭借在数据科学和自然语言处理（NLP）领域超过23年的经验，她是这些领域的专家。她使用统计、语义和上下文方法来自动化教育领域的各种特定流程。此外，她还开发了多个智能移动应用程序，为社会挑战提供解决方案，并帮助组织分析趋势以做出更好的决策。她在国际期刊和会议上发表和展示了40多篇论文。

# 前言

本书涵盖了使用Python语言进行时间序列分析和预测的各个方面，从行业角度强调了时间序列分析对于深入分析和预测的重要性，并提供了实时用例和必要示例。本书的主要目标是提供一套详细的时间序列分析和预测方法包，这在当前数字市场中至关重要，并利用AIML视角的各种技术来增长业务机会。本书旨在连接跨多个行业的时间序列和预测问题陈述，并展示如何使用当前可用的工具、技术和成功案例证据来提供解决方案。本书承诺，在阅读结束时，读者将理解时间和预测技术，并学习如何分析、设计和维护解决方案。通过这种方式，读者可以遵循正确的路径来处理时间序列组件，使用Python包进行处理，并理解数据以进行分析和生产性解决方案，例如预测或预报。

本书涵盖了数据分析师、数据科学家和机器学习工程师参与时间序列分析和预测相关项目的期望。本书有助于那些对时间序列分析感兴趣的人。本书首先介绍了Python及其基本包。然后深入探讨了时间序列数据分析和模型的各个方面，包括传统方法和机器学习方法，随后介绍了它们在云环境中的实现。

本书分为四个部分和11章。它将涵盖所有内容，从Python及其用于数据科学和机器学习的基本包介绍开始。本书将探讨各种时间序列分析和预测技术，以及在Azure和AWS环境中实现时间序列分析。各章详细信息如下所列。

**第1章. Python及其在DS和ML项目中的关键包介绍**：本章将讨论Python及其库的基础知识。它将从Python的IDE和Jupyter Notebook的安装、使用和优势开始，以构建时间序列分析和预测解决方案。

## 第1章 用于数据科学和机器学习的Python

本章将快速概述支持数据科学和机器学习实现的软件包及其重要性，并提供包括数据结构、文件操作、Pandas、NumPy、Matplotlib、SciKit-Learn和Statsmodel等软件包在内的示例代码片段。本章将增强你对Python及其特性的信心。

## 第2章 用于时间序列数据分析的Python

本章将讨论数据分析及其益处。它将深入探讨为何Python是数据分析的最佳选择。同时，本章还将涵盖时间序列数据管理。进一步的讨论将围绕时间序列分析中的数据清洗、准备和整理的各个方面展开。本节将涵盖时间序列分析的数据准备、将字符串数据转换为日期时间格式、重采样和频率转换技术、生成日期范围、时区处理以及周期算术技术。本章将强调数据可视化在时间序列分析中的重要性。它将帮助发现时间序列分析中数据挖掘的范围，并理解与时间序列和预测相关的分析统计基础。本章还将涵盖时间序列的探索性数据分析（EDA），并提供示例代码片段以理解所有提及的概念。

## 第3章 时间序列分析及其组成部分

本章将帮助读者理解时间序列分析的背景。本章将涵盖时间序列分析的重要性及其意义。同时，将通过经典示例及其区别，详细讲解时间序列的组成部分——趋势、季节性、周期性模式和不规则性。时间序列分析中数据的性质特定于其组成部分的分类。本章重点在于识别时间序列数据集中的白噪声。还将涵盖数据平稳性的关键检验——ADF检验和KPSS检验。本章还将讨论如何处理时间序列分析中的非平稳数据以及使时间序列平稳的技术。本章将讨论时间序列中的ACF和PACF是什么，以及它们如何帮助确定AR、MA和ARMA模型的阶数，并提供示例代码片段以更好地理解所有提及的概念。

## 第4章 各行业的时间序列分析与预测机会

本章将帮助读者理解时间序列分析和预测的机会与范围，并学习如何实施。清晰理解时间序列分析对商业和行业都有帮助。本章将涵盖时间序列分析在预测中的优势。还将涵盖零售业的需求预测和价格预测，以及医疗保健领域的诊断和用药规划预测。本章还将讨论汽车行业的异常检测、预测性维护、时间序列分析和销售预测。本章还将探讨时间序列预测的挑战和主要缺点。

## 第5章 探索时间序列分析与预测的各个方面

本章将帮助读者理解从统计推断开始的时间序列分析的详细研究。涵盖时间序列的统计特性。讨论时间序列中的形态。探讨时间序列的幂变换、对数变换和Box-Cox变换。本章将探索预测指标，概述朴素预测和各种预测指标。我们还将了解单变量和多变量模型、通用的预测方法类型，以及传统方法和机器学习方法的时间序列分析。本章还将包括示例代码片段，以更好地理解所有提及的概念。

## 第6章 探索时间序列模型——AR、MA、ARMA和ARIMA

本章将帮助读者探索各种时间序列模型及其实施。它将详细讨论各种模型：自回归模型-AR(p)、移动平均模型-MA(q)、ARMA（AR + MA）。本章将指导如何逐步计算AR和MA，包括训练模型、预测和验证。它还将解释ARIMA为何出现并进行详细研究。本章还将涵盖残差分析、绘图和缩放技术。包括上述方法的用例和示例代码片段，以理解所有提及的概念。

## 第7章 理解时间序列分析中的指数平滑和ETS方法

本章将帮助读者理解时间序列分析中的指数平滑和ETS方法、它们的特征和各种类型。它将解释什么是指数平滑以及如何计算。还将涵盖指数平滑如何用于预测目的。本章还将深入探讨ETS（误差、趋势、季节性），如何选择最佳ETS模型以及为何实施ETS模型。本章将讨论更多模型，包括简单移动平均（SMA）、指数加权移动平均（EWMA）、单指数平滑（SES）、霍尔特线性趋势模型和温特斯模型，并提供示例代码片段以理解所有提及的概念。

## 第8章 探索向量自回归及其子集（VAR、VMA和VARMA）

本章将帮助读者理解各种向量自回归方法以及在时间序列问题中使用VAR模型的基本要求。它将涵盖VAR和AR之间的区别。还将讨论用于多变量时间序列的子类型，如VA-VAR、VMA、VARMA和VARMAX。本章将涵盖向量自回归的特征及其实施。本章还将讨论ARIMA的扩展——带有外生变量的季节性自回归积分移动平均（SARIMA）和分数自回归积分移动平均（FARIMA）。提供示例代码片段以理解所有提及的概念。

## 第9章 用于时间序列分析和预测的深度学习

本章将帮助读者理解深度学习是否适用于时间序列预测。它将讨论深度学习在时间序列预测中的可解释性和前景。本章将涵盖基本概念，如激活函数，并解释神经网络如何学习。它将深入探讨用于时间序列预测的各种深度学习模型，如ANN、CNN、RNN和LSTM。本章将重点理解多层感知机、CNN、长短期记忆网络（LSTM）及其用例，并将包括示例代码片段以更好地理解所有提及的概念。

## 第10章 Azure时间序列洞察

本章将帮助读者理解Azure时间序列洞察及其重要性。它探讨了这如何是一项完全托管的分析、存储和可视化服务，用于在云中管理物联网规模的时间序列数据。本章将进一步讨论与各行业相关的工业物联网Azure时间序列洞察Gen2。同时，本章将涵盖使用Azure时间序列洞察进行数据探索和可视化异常检测等主题。本章还将提供关于规划和准备Azure时间序列洞察Gen2环境的最佳实践见解。它将包括Gen1和Gen2之间的比较，探讨它们的能力、关键优势和关键任务。

## 第11章 AWS Forecast

本章将帮助读者理解Amazon Forecast及其重要性。它将涵盖Amazon Forecast的工作原理，深入探讨其功能，并探索时间序列预测原理。本章还将指导读者为Amazon Forecast设置权限。它将逐步讲解为Amazon Forecast的未来进行导入、构建、评估和清理的过程。本章将讨论算法，然后是为Amazon Forecast准备和清理数据的步骤。本章将强调Amazon Forecast的最佳实践。

## 下载代码包和彩色图片

请按照以下链接或扫描二维码下载本书的*代码包和图片*：

https://github.com/ava-orange-education/Ultimate-Enterprise-Data-Analysis-and-Forecasting-using-Python

![](img/2118351f9a7fcd5d9f31c52b02964470_13_0.png)

本书的代码包和图片也托管在 https://rebrand.ly/5e9b56

![](img/2118351f9a7fcd5d9f31c52b02964470_13_1.png)

如果代码有任何更新，将在现有的 GitHub 仓库中进行更新。

## 勘误

我们为在 **Orange Education Pvt Ltd** 的工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为我们的订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进在出版过程中可能出现的任何人为错误。为了让我们保持质量并帮助我们联系到任何可能因任何不可预见的错误而遇到困难的读者，请通过以下方式写信给我们：

[errata@orangeava.com](mailto:errata@orangeava.com)

我们非常感谢您的支持、建议和反馈。

## 你知道吗

你知道 Orange Education Pvt Ltd 提供其出版的每本书的电子书版本，有 PDF 和 ePub 文件可供选择吗？您可以在 [www.orangeava.com](http://www.orangeava.com) 升级到电子书版本，作为纸质书客户，您有权享受电子书副本的折扣。请通过以下方式联系我们：[info@orangeava.com](mailto:info@orangeava.com) 了解更多信息。

在 [www.orangeava.com](http://www.orangeava.com)，您还可以阅读一系列免费技术文章，注册各种免费通讯，并获得 AVA™ 书籍和电子书的独家折扣和优惠。

## 盗版

如果您在互联网上以任何形式发现我们作品的任何非法副本，如果您能向我们提供位置地址或网站名称，我们将不胜感激。请通过 [info@orangeava.com](mailto:info@orangeava.com) 联系我们，并提供指向该材料的链接。

## 您有兴趣与我们合作著书吗？

如果您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书的编写，请通过 [business@orangeava.com](mailto:business@orangeava.com) 写信给我们。我们正在致力于帮助开发者和技术专业人士了解全球正在发生的技术进步和创新，并建立一个相信知识最好通过与他人分享和学习来获得的社区。请联系我们，了解我们的受众需求以及您如何能成为这场教育改革的一部分。我们也欢迎技术专家的想法，并帮助他们为其领域构建学习和发展内容。

## 评论

请留下评论。一旦您阅读并使用了本书，为什么不留下评论呢？潜在的读者可以看到并利用您的公正意见来做出购买决定。我们 Orange Education 很想知道您对我们产品的看法，我们的作者也可以从您的反馈中学习。谢谢！有关 Orange Education 的更多信息，请访问 [www.orangeava.com](http://www.orangeava.com)。

## 目录

1.  Python 及其在数据科学和机器学习项目中的关键包简介
    - 简介
    - 结构
    - Python 编程语言简介
    - Python 的主要特性
    - Python 编程 IDE 及比较
        - Jupyter Notebook
        - PyCharm
        - Spyder
    - 安装 Jupyter notebook
    - Python 库
        - Pandas
            - Panel + Data = Pandas
            - 重塑 DataFrame
            - 合并 DataFrame
            - 处理分类数据
            - 编码
        - 日期和时间数据
            - 转换数据类型
        - NumPy
    - Python 统计库
    - 在 Python 中处理各种文件
    - 结论
    - 要点回顾

2.  用于时间序列数据分析的 Python
    - 简介
    - 结构
    - 数据分析及其好处
        - 好处
    - 高级分析
    - Python - 数据分析的最佳选择
    - 时间序列数据
    - 时间序列数据管理
    - 数据生命周期管理 (DLM)
        - 数据获取或收集
        - 数据摄入
        - 数据转换
        - 数据存储
        - 可操作信息
        - 数据修复
        - 数据清理和准备
        - 处理缺失和重复数据
        - 处理统一格式
        - 处理分类列
        - 数据转换
        - 处理时间序列数据
    - 探索性数据分析 (EDA)
        - 时间序列的 EDA
    - 结论
    - 要点回顾

3.  时间序列分析及其组成部分
    - 简介
    - 结构
    - 时间序列数据分析
    - 时间序列数据的重要性
        - 趋势
        - 季节性
    - 时间序列数据的组成部分
        - 平稳性与非平稳性
        - 增广迪基-福勒 (ADF) 检验
        - Kwiatkowski–Phillips–Schmidt–Shin (KPSS) 检验
        - 将非平稳数据转换为平稳数据
    - 结论
    - 要点回顾

4.  各行业的时间序列分析与预测机会
    - 简介
    - 结构
    - TSA&F 的机会和范围
    - 价格预测的范围
    - 医疗诊断预测的范围
    - 预测性维护的范围
    - TSA&F 的挑战
    - 案例研究
        - 零售业价格预测及用例
            - EDA 和平稳性分析
        - 医疗诊断预测及用例
        - 预测性维护和异常检测用例
    - 结论
    - 要点回顾

5.  探索时间序列分析与预测的各个方面
    - 简介
    - 结构
    - 理解时间序列分析 (TSA)
    - 统计分析
        - 集中趋势的度量
        - 变异性的度量
        - 箱线图
        - 直方图
        - 推断统计
        - 回归分析
        - 线性模型
        - 假设检验
    - 置信区间
        - 电机速度的置信区间评估
    - 研究时间序列的形状
    - TSA&F 的变换
        - Box-Cox 变换
    - 朴素预测概述
    - 结论
    - 要点回顾

6.  探索时间序列模型 - AR、MA、ARMA 和 ARIMA
    - [简介](Introduction)
    - [结构](Structure)
    - [概述和时间序列模型](Overview and time series models)
    - [TSA&F 的统计模型](Statistical models for TSA&F)
        - [自回归 (AR) 模型](Autoregressive (AR) Model)
    - [自回归 (AR) 实现](Autoregressive (AR) Implementation)
        - [P 值分析](Analysis of the P-value)
        - [使用 Python 进行 TSA&F 的自回归模型](Auto-regression model for TSA&F with Python)
    - [移动平均 (MA) 模型](Moving Average (MA) Model)
        - [移动平均 (MA) 实现](Moving Average (MA) Implementation)
    - [ARMA 模型](ARMA Model)
        - [自回归积分移动平均 (ARIMA)](Auto-Regressive Integrated Moving Average (ARIMA))
        - [时间序列分析与预测流程工作流](Time Series Analysis and Forecasting Process Workflow)
        - [模型的适用性](Pertinency of the model)
    - [结论](Conclusion)
    - [要点回顾](Points to remember)

7.  理解 TSA 中的指数平滑和 ETS 方法
    - [简介](Introduction)
    - [结构](Structure)
    - [理解指数平滑](Understanding Exponential Smoothing)
        - [使用 Excel 实现指数平滑](Exponential Smoothing implementation using Excel)
    - [指数平滑类型](Exponential Smoothing types)
        - [使用 Excel 进行 TSA&F 的三重指数平滑模型](Triple Exponential Smoothing Model for TSA&F using Excel)
        - [使用 Python 实现 SES 和 DES 模型](SES and DES Model implementation using Python)
        - [误差-趋势-季节性 (ETS)](Error - Trend-Seasonality (ETS))
        - [指数加权移动平均 (EWMA)](Exponentially Weighted Moving Averages (EWMA))
    - [EWMA 的优点](Benefits of EWMA)
        - [EWMA 的局限性](Limitations of EWMA)
        - [使用 Excel 的 TSA&F EWMA 模型（简单方法）](EWMA Model for TSA&F with Excel (simple method))
        - [使用 Python 实现 EWMA 模型](EWMA Model implementation using Python)
    - [结论](Conclusion)
    - [要点回顾](Points to remember)

8.  探索向量自回归及其子集 (VAR、VMA 和 VARMA)
    - [简介](Introduction)

### 结构

理解向量自回归

使用Python实现VAR

1. 分析时间序列数据及其特征
2. 使用ADF方法检验数据平稳性
   增广迪基-富勒（ADF）检验
3. 训练集-测试集划分
4. 重新运行ADF检验
5. 应用VAR算法
6. 最优阶数（p）选择过程
7. 残差序列相关性分析 [ScoR]
8. 构建预测VAR模型
9. 模型评估

向量自回归移动平均（VARMA）

使用Python实现VARMA

带外生回归变量的向量自回归移动平均（VARMAX）

使用Python实现VARMAX

季节性自回归积分移动平均（SARIMA）

使用Python实现SARIMA

使用Python实现SARIMAX

分数自回归积分移动平均模型（FARIMA）

结论

要点回顾

## 9. 用于时间序列分析和预测的深度学习

引言

结构

时间序列分析中的深度学习

- 神经网络
  - 人工神经网络（ANN）
  - 长短期记忆网络（LSTM）
  - 卷积神经网络（CNN）
  - 循环神经网络（RNN）
- 时间反向传播（BPTT）

结论

要点回顾

## 10. Azure 时间序列洞察

- 引言
- 结构
- 先决条件
- 理解 Azure - 时间序列洞察（Azure-TSI）Gen2 组件
- Azure TSI 的组件及其主要任务
  - *Azure TSI – 版本（Gen 1 和 Gen 2）*
- Azure TSI – 功能
- 探索 Azure TSI 数据存储
- Azure TSI 高级架构
- 创建 Azure IoT 中心实例
- 创建 Azure TSI Gen2 环境
- 探索 Azure TSI 资源管理器
- 结论
- 要点回顾

## 11. AWS Forecast

- 引言
- 结构
- 先决条件
- 理解 Amazon Forecast 服务（AFS）
- Amazon Forecast 服务工作流程
  - *数据准备*
    - *Forecast 的数据集指南*
    - *数据质量*
  - *导入数据*
  - *训练数据*
  - *预测创建与选择*
  - *检索预测*
  - *Amazon Forecast 的编排*
- 结论
- 要点回顾

## 索引

## 第1章

### Python及其在DS和ML项目中的关键包简介

### 引言

朋友们，大家好！希望你们都清楚，本书的重点是各种时间序列分析和预测技术及其使用Python语言的实现。Python语言在当前场景下需求旺盛且功能强大，不仅用于构建Web应用程序，还用于实现人工智能/机器学习分析和高级分析产品。在深入探讨本书的目标之前，让我带你们了解一些构建时间序列与预测模型并进行分析所需的Python编程语言基础知识。请注意，在整本书中，我们将“时间序列分析和预测”简称为“TS&F”，以便快速参考内容。

本章的主要目标是讨论Python及其库的基础知识，特别针对编程新手。

### 结构

在本章中，我们将讨论以下主题：

- Python编程语言简介
- Python的关键特性
- Python编程IDE及比较
- 安装Jupyter notebook
- Python库
  - Pandas
  - 日期和时间数据
  - NumPy
- Python统计库
- 在Python中处理各种文件

### Python编程语言简介

你可以在Google上找到多种答案，但我的直接回答是“*Python是一种非常简单、类似英语的通用编程语言*”。

它的设计基础理念是强调代码可读性，通过使用显著的缩进，让任何水平的程序员都能轻松阅读。与Java编程语言类似，Python是一种动态类型、垃圾回收的语言，支持多种编程模式，包括结构化、面向对象、函数式编程等等。这对于所有目的都适用，特别是，它是一种解释型语言，这意味着代码可以在编写后立即执行。

你可能会有很多问题，比如“*Python能做什么以及为什么使用Python？*”让我们快速探讨一下这些要点。

Python由Guido van Rossum创建，并于1991年发布。它像其他编程语言一样，被用于Web开发、软件开发、数学建模，并且经常用于系统脚本。

### Python的关键特性

以下是Python的关键特性：

- 它可以支持并运行在多个平台上
  - Windows、Linux、Mac – Web应用程序、机器学习编程
  - Raspberry Pi – 物联网编程
- 它的语法非常简单，类似于英语，因此开发者可以编写直接且易于理解的代码。
- 与C、C++和Java等其他编程语言相比，它需要更少的代码行数来完成需求。
- 它提供了健壮的标准库，如Pandas、NumPy、Scikit-learn等。
- 它属于解释型类别，这使得调试和执行变得容易。
- 它同时支持面向对象和面向过程编程，使其具有可移植性和可扩展性。

从人工智能/机器学习的角度来看，Python简单、强大、易于编写和阅读、结构良好且可扩展。

虽然市场上有许多编程语言支持机器学习编程，但Python提供了以下模块，这些模块增强了机器学习模型，并能在任何环境（从开发到生产）中轻松管理代码。

- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- TensorFlow 和 Keras
- PyTorch

要开发编程脚本，我们需要一个IDE（集成开发环境）。让我们从当前场景中开发者和从业者非常熟悉的环境开始，使用Jupyter notebook演示他们的Python代码。它提供了一种非常简单易懂的方式，逐单元格执行代码并获取输出。这允许开发者确认他们模块和产品的目标和目的。

让我们简要关注一下安装和使用方面，这非常简单易行。

以下主题将帮助你学习如何安装Anaconda，它会安装Python以及一系列对数据科学、机器学习和深度学习有用的辅助包。

### Python编程IDE及比较

在软件行业中，我们使用特定的环境来构建软件，这些环境通常被称为IDE（集成开发环境）。在这里，我们进行编码、调试、编译、测试等。Python也不例外。市场上有多种工具可用。

让我分享一下安装Jupyter Notebook的步骤，这个notebook在Azure环境中以Azure Data Brick的名称提供，

在AWS环境中，这个notebook以Sage Maker IDE的名称提供，因此这个Jupyter Notebook将帮助你们所有人理解如何在实时场景中编写和执行代码。

尽管我们有其他基于可用性的选择，以下是一些流行的Python IDE：

- Jupyter Notebook
- PyCharm
- Spyder
- Microsoft Visual Studio
- PyDev

### Jupyter Notebook

如前所述，Jupyter Notebook是每个人的最爱，也是人工智能/机器学习行业中最广泛使用的编辑器之一。它基于浏览器，允许你创建、操作和使用扩展名为.ipynb的notebook文档。它最适合解释型语言环境。专门针对人工智能/机器学习和数据科学产品开发，Jupyter Notebook非常合适，所有云环境（Azure、AWS和GCP）都在其环境中使用它。如果我们使用Jupyter Notebook在本地开发任何东西，那么在云上实施项目将更容易。

其特点如下：

- 支持Markdown – 这对各种文档目的很有帮助。
- 易于创建和编辑代码 – 一种简单的方式来加载数据并进行操作。
- 非常适合初学者/从业者构建数据科学/机器学习解决方案。

### PyCharm

PyCharm是另一个用于Python编程的知名IDE。它易于编码、分析和调试，提供出色的图形可视化，并且是一个集成的单元测试器和调试器。它提供与版本控制系统的集成，这是一个加分项，并支持Web开发以及Django。

其特点如下：

- 智能代码导航和自动代码补全
- 作为“错误高亮”一部分的出色错误检测和纠正
- 强大的调试器
- 分布式开发支持

### Spyder

Spyder 代表科学 Python 开发环境。这是另一个开源项目，是实验室开发中出色的 IDE，最适合用于构建科学程序、数据科学和机器学习解决方案的 Python 环境。它支持包括 Windows、Linux 和 MacOS X 在内的多个平台。其功能如下：

- 可定制的语法高亮功能
- 出色的交互式和执行环境
- 与 IPython 控制台高度集成且功能强大
- 自动代码完成功能极大地帮助了开发者
- 在多语言编辑器和自动代码补全模式下表现出色

### 安装 Jupyter notebook

对于 Windows 系统

1.  链接：[https://www.anaconda.com/products/distribution](https://www.anaconda.com/products/distribution)。

![](img/2118351f9a7fcd5d9f31c52b02964470_27_0.png)

*图 1.1：Anaconda 下载链接*

2.  点击 `Download` 按钮。
3.  Anaconda 将开始下载，并可用于安装。

![](img/2118351f9a7fcd5d9f31c52b02964470_28_0.png)

*图 1.2：可安装的 Anaconda*

4.  双击可安装的 Anaconda。经过几次简单的点击，Anaconda 将成功安装在您的桌面上。

![](img/2118351f9a7fcd5d9f31c52b02964470_28_1.png)

*图 1.3：桌面上的 Anaconda*

5.  点击 Anaconda 图标。

![](img/2118351f9a7fcd5d9f31c52b02964470_28_2.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_29_0.png)

*图 1.4：Anaconda 在桌面上加载*

![](img/2118351f9a7fcd5d9f31c52b02964470_29_1.png)

*图 1.5：Anaconda Navigator 启动*

6.  点击确定。这将带您进入 **ANACONDA NAVIGATOR**。

![](img/2118351f9a7fcd5d9f31c52b02964470_30_0.png)

*图 1.6：Anaconda Navigator*

7.  在这里您可以找到多个 IDE 选项，例如：

- Jupyter Lab
- Jupyter Notebook
- Spyder

Jupyter Notebook IDE 是一个流行的选择。

8.  点击 `Jupyter Notebook` 下方的 Launch 按钮，并等待浏览器打开。

9.  您将看到三个标签页 - `Files`、`Running` 和 `Cluster`。让我们关注 `File` 标签页。点击 `New`。

![](img/2118351f9a7fcd5d9f31c52b02964470_31_0.png)

*图 1.7：Jupyter 环境（文件夹/结构）– Notebook 选项*

10. 您可以看到选项：`Text File`、`Folder` 和 `Terminal`。点击 `Folder`。

![](img/2118351f9a7fcd5d9f31c52b02964470_31_1.png)

*图 1.8：Jupyter notebook 环境*

11. 点击 `Rename` 并输入所需的名称。

![](img/2118351f9a7fcd5d9f31c52b02964470_31_2.png)

*图 1.9：Jupyter notebook 环境（为文件夹命名）*

12. 您的文件夹已准备就绪。

![](img/2118351f9a7fcd5d9f31c52b02964470_32_0.png)

*图 1.10：Jupyter notebook 环境（文件夹已准备就绪）*

13. 点击 **New**。从以下菜单中，点击 **Python 3**。

![](img/2118351f9a7fcd5d9f31c52b02964470_32_1.png)

*图 1.11：Jupyter notebook 环境（创建新文件）*

14. 用于编程的新窗口已准备就绪。

![](img/2118351f9a7fcd5d9f31c52b02964470_33_0.png)

*图 1.12：Jupyter notebook 环境（新文件已准备就绪）*

### Python 库

现在是时候探索 Python 中的各种库了。每个数据科学家/机器学习工程师都应该了解 Pandas 和 NumPy 的功能及其能力，它们支持构建机器学习解决方案。
在我们开始任何 AIML 项目之前，掌握这些库以处理来自不同格式的多个来源的数据非常重要。
您需要将所有必要的数据汇集到一处，并为数据分析和可视化目的进行整理。

#### Pandas

我们可以如下定义 Pandas：

**Panel + Data = Pandas**

![](img/2118351f9a7fcd5d9f31c52b02964470_34_0.png)

*图 1.13：Pandas Logo ()*

Pandas 具有以下特点：

- 它为数据分析提供了定义良好的数据结构，其功能非常强大。
- 它通过使用类似于 SQL 的简单命令来转换非常复杂的操作。
- 连接、过滤和分组数据所需的工作量极少。
- 它提供了一种组织和执行时间序列功能的方法。
- 索引和重新索引是简单的命令。
- 它允许对数据及其结构进行重塑、排序、聚合和迭代。
- 我们可以根据需求轻松地对数据进行切片和切块。
- 命令执行快速且高效。
- 它从数据处理的角度提供了广泛的支持，包括数据操作、缺失数据和使用简单代码行清理数据。
- 高度能够处理表格数据、有序、无序和时间序列数据，是处理无标签数据的理想选择。

下图展示了 Pandas 的突出特点。

![](img/2118351f9a7fcd5d9f31c52b02964470_35_0.png)

*图 1.14：Pandas - 突出特点（来源：DataScienceCentral.com - 大数据分析与新闻）*

### Series 和 DataFrame

首先，让我们了解 Pandas 中的 **Series** 和 **DataFrame**。这些是 Pandas 数据结构中的主要组成部分。简单来说，Series 类似于字典，而合并 Series 集合则会得到一个 DataFrame。生成的 DataFrame 是一个结构化的数据集，可用于进一步分析。

**Series：** 它只包含一列和一行，形式为具有固定长度和相同数据类型的一维数组。我们可以简单地说它本质上是同质的。

**DataFrame：** 这是具有多列和相应行的 Series 集合，是具有固定长度和不同数据类型的二维数组，我们可以说它本质上是异构的。

两者都是矩形表格形式的数据。

### 构建 Series

```
import pandas as pd
series_dict={1:"C",2:"C++",3:"Java",4:"Python"}
series_obj=pd.Series(series_dict)
series_obj
```

### 输出

```
1       C
2       C++
3       Java
4       Python
dtype: object
```

### 构建 DataFrame

```
import pandas as pd
Eno=[100, 101,102, 103, 104,105]
Empname=["John","Peter","Julia","Bell","Andrew","Shantha"]
Eno_Series = pd.Series(Eno)
Empname_Series = pd.Series(Empname)
df = {"Eno": Eno_Series, "Empname": Empname_Series }
employee = pd.DataFrame(df)
employee
```

### 输出

| | Eno | Empname |
|---|---|---|
| 0 | 100 | John |
| 1 | 101 | Peter |
| 2 | 102 | Julia |
| 3 | 103 | Bell |
| 4 | 104 | Andrew |
| 5 | 105 | Shantha |

*图 1.15：Pandas – series + series = dataframe*

让我们快速讨论一下 Pandas 的一些高级功能。如前所述，Pandas 是一个非常强大的库，它加速了机器学习生命周期中的数据预处理。我们可以在数据框中执行以下功能（参见 [图 1.16](Figure 1.16)），并通过应用简单代码执行各种数据分析。

![](img/2118351f9a7fcd5d9f31c52b02964470_38_0.png)

*图 1.16：Pandas 的高级功能（来源：DataScienceCentral.com - 大数据分析与新闻）*

### 重塑 DataFrame

在数据分析过程中处理数据时，重塑是一项必要的操作。有多种方法可以重塑数据框。我们将通过示例逐一介绍。

![](img/2118351f9a7fcd5d9f31c52b02964470_38_1.png)

*图 1.17：Pandas - 重塑 DataFrame 选项（来源：DataScienceCentral.com - 大数据分析与新闻）*

```
import pandas as pd
import numpy as np
#building the Dataframe
IPL_Team = {"IPL Team": ["CSK", "RCB", "KKR", "MI", "SRH",
"PK", "RR", "DC", "CSK", "RCB", "KKR", "MIS", "SRH","PK", "RR",
"DC"],
"Year":
[2021,2021,2021,2021,2021,2021,2021,2021,2022,2022,2022,2022,2022
,2022,2022,2022],
"Points":[23,43,45,65,76,34,23,78,89,76,92,87,50,45,67,89]}
IPL_Team_df = pd.DataFrame(IPL_Team)
print(IPL_Team_df)
```

### 输出

| IPL Team | Year | Points |
|---|---|---|
| CSK | 2021 | 23 |
| RCB | 2021 | 43 |
| KKR | 2021 | 45 |
| MI | 2021 | 65 |
| SRH | 2021 | 76 |
| PK | 2021 | 34 |
| RR | 2021 | 23 |
| DC | 2021 | 78 |
| CSK | 2022 | 89 |
| RCB | 2022 | 76 |

*图 1.18：Pandas - 重塑 DataFrame 输出*

- Groupby

### 合并DataFrame

合并DataFrame是用于将不同方面的DataFrame组合起来的重要功能之一，如下图所示。

![](img/2118351f9a7fcd5d9f31c52b02964470_47_0.png)

图1.25：Pandas - 合并DataFrame（来源：DataScienceCentral.com - 大数据分析新闻）

#### 连接

这是DataFrame非常简单直接的操作。使用此函数并配合参数，例如将`ignore_index`设为True。

```python
#Dataframe -1
import pandas as pd
Eno=[100, 101,102, 103, 104,105]
Empname= ["John","Peter","Julia","Bell","Andrew","Shantha"]
Eno_Series = pd.Series(Eno)
Empname_Series = pd.Series(Empname)
df = { "Eno": Eno_Series, "Empname": Empname_Series }
employee1 = pd.DataFrame(df)
employee1

#Dataframe -2
Eno1=[106, 107,108, 109, 110]
Empname1= ["James", "John", "Philp","David","Donald"]
Eno_Series1 = pd.Series(Eno1)
Empname_Series1 = pd.Series(Empname1)
df = { "Eno": Eno_Series1, "Empname": Empname_Series1 }
employee2 = pd.DataFrame(df)
employee2
```

![](img/2118351f9a7fcd5d9f31c52b02964470_48_0.png)

#### 连接操作

```python
df_concat = pd.concat([employee1, employee2],
ignore_index=True)
df_concat
```

| | Eno | Empname |
|---|---|---|
| 0 | 100 | John |
| 1 | 101 | Peter |
| 2 | 102 | Julia |
| 3 | 103 | Bell |
| 4 | 104 | Andrew |
| 5 | 105 | Shantha |
| 6 | 106 | James |
| 7 | 107 | John |
| 8 | 108 | Philp |
| 9 | 109 | David |
| 10 | 110 | Donald |

图1.27：Pandas - 合并DataFrame（连接后的DataFrame）（来源：DataScienceCentral.com - 大数据分析新闻）

#### 带键选项的连接操作

```python
frames_collection = [employee1,employee2]
df_concat_keys = pd.concat(frames_collection, keys=["Section-A", "Section-B"])
df_concat_keys
```

| | | Eno | Empname |
|---|---|---|---|
| Section-A | 0 | 100 | John |
| | 1 | 101 | Peter |
| | 2 | 102 | Julia |
| | 3 | 103 | Bell |
| | 4 | 104 | Andrew |
| | 5 | 105 | Shantha |
| Section-B | 0 | 106 | James |
| | 1 | 107 | John |
| | 2 | 108 | Philp |
| | 3 | 109 | David |
| | 4 | 110 | Donald |

图1.28：Pandas - 合并DataFrame - 带键的连接DataFrame

#### 合并

我们可以通过一个共同的特征/列将两个不同的DataFrame链接起来进行合并。为此，我们必须将DataFrame的名称和共同列作为“on”参数传递。

```python
#Dataframe -1
Eno1=[106, 107,108, 109, 110]
Empname1= ["James", "John", "Philp","David","Donald"]
Eno_Series1 = pd.Series(Eno1)
Empname_Series1 = pd.Series(Empname1)
df = { "Eno": Eno_Series1, "Empname": Empname_Series1 }
employee2 = pd.DataFrame(df)
employee2

#Dataframe -2
Eno1=[106, 107,108, 109, 110]
Designation= ["UX Programmer", "Data Architect", "Project Lead","Data Analyst","Business Data Analyst"]
Eno_Series1 = pd.Series(Eno1)
Designation_Series1 = pd.Series(Designation)
df = { "Eno": Eno_Series1, "Designation": Designation_Series1 }
Designation_df = pd.DataFrame(df)
Designation_df
```

![](img/2118351f9a7fcd5d9f31c52b02964470_52_0.png)

*图1.29：Pandas - 合并DataFrame（合并前的DataFrame）*

```python
df_merge_columns = pd.merge(employee2, Designation_df, on="Eno")
df_merge_columns
```

![](img/2118351f9a7fcd5d9f31c52b02964470_53_0.png)

这与SQL非常相似。它提供了不同的选项，如左连接、右连接和外连接，并带有额外的参数`how="连接类型"`。[连接类型：outer, inner, left, right]。现在让我们来试试。

#### 定义两个DataFrame

```python
df1 = pd.DataFrame({"Eno": [100,101,102,103,104],"Ename": ["James", "John", "Philp","David","Donald"]})
df2 = pd.DataFrame({"Eno": [100,101,102,103,105],"Salary": [1000, 1200, 1500, 1750,2000],"Designation": ["UI Developer", "Sr.Business Analyst", "Program Head", "Project Lead","System Manager"]})
print(df1,"\n###########################")
print(df2)
```

![](img/2118351f9a7fcd5d9f31c52b02964470_54_0.png)

图1.31：用于连接的Pandas示例DataFrame。

#### 简单连接

用于使用两个DataFrame中都存在的共同列来连接两个DataFrame。

```python
df_join = pd.merge(df1, df2, left_on="Eno", right_on="Eno")
df_join
```

#### 完全外连接

```python
df_outer = pd.merge(df1, df2, on="Eno", how="outer")
df_outer
```

#### 左外连接

```python
df_left = pd.merge(df1, df2, on="Eno", how="left")
df_left
```

#### 右外连接

```python
df_right = pd.merge(df1, df2, on="Eno", how="right")
df_right
```

#### 内连接

```python
df_inner = pd.merge(df1, df2, on="Eno", how="inner")
df_inner
```

![](img/2118351f9a7fcd5d9f31c52b02964470_55_0.png)

**注意：** 我们也可以通过指定`right_on`或`left_on`列来合并DataFrame。

#### JOIN

我们还有其他简单的选项来连接DataFrame。`join()`将根据索引执行左连接。

```python
df1 = pd.DataFrame({"Eno": [100,101,102,103,104],"Ename":
["James", "John", "Philp","David","Donald"]},
index = ["0", "1", "2", "3","4"])
df2 = pd.DataFrame({"Salary": [1000, 1200, 1500,
1750,5000],"Designation": ["UI Developer", "Sr.Business Analyst",
"Program Head", "Project Lead","Data Architect"]},
index = ["0", "1", "2", "3","4"])
df1.join(df2)
```

| | 员工编号 | 员工姓名 | 薪资 | 职位 |
|---|---|---|---|---|
| 0 | 100 | James | 1000 | UI 开发工程师 |
| 1 | 101 | John | 1200 | 高级业务分析师 |
| 2 | 102 | Philip | 1500 | 项目总监 |
| 3 | 103 | David | 1750 | 项目负责人 |
| 4 | 104 | Donald | 5000 | 数据架构师 |

*图 1.33：Pandas 示例 DataFrame 的不同连接方式（使用索引）*

### 处理分类数据

分类变量是一组可以轻松标记且具有一组可能值的值。它们可以是数值型或字符串型。例如，地点、职位、等级、年龄、性别以及许多其他列。
我们可以进一步将分类数据分为有序数据、名义数据和连续数据。

- **有序数据**：具有适当的内在顺序，例如等级和职位。
- **名义数据**：这里没有内在顺序。
- **连续数据**：它由具有特定边界的无限数量的值组成，可以是数值、日期或时间数据类型。

![](img/2118351f9a7fcd5d9f31c52b02964470_57_0.png)

图 1.34：分类数据类型。（来源：DataScienceCentral.com - 大数据分析新闻）

### 编码

在处理分类数据时，将分类数据转换为数值数据是一个不可避免且至关重要的活动。
我们有以下编码技术：

- 独热编码
- 有序编码
- 虚拟编码
- 标签编码
- 目标编码
- 均值编码

**独热编码：** 在特征工程中，将给定数据转换为合理的形式对于解释数据和提高数据透明度至关重要。这涉及为分类特征的每个级别创建一个新变量。在这里，可以根据预期值的存在与否，将类别映射为 0 或 1 的二进制变量。

![](img/2118351f9a7fcd5d9f31c52b02964470_58_0.png)

*图 1.35：分类数据编码（独热编码）（来源：DataScienceCentral.com - 大数据分析新闻）*

```python
data=pd.DataFrame({"City":
["Chennai","Bangalore","Delhi","Mumbai","Bangalore","Delhi",
"Chennai","Mumbai","Kolkata","Cochin"]})
data

#Create object for one-hot encoding
import category_encoders as ce
encoder=ce.OneHotEncoder(cols="City",handle_unknown="return_nan",return_df=True,use_cat_names=True)
data_encoded = encoder.fit_transform(data)
data_encoded
```

![](img/2118351f9a7fcd5d9f31c52b02964470_58_1.png)

| | 城市 | 城市_1 | 城市_2 | 城市_3 | 城市_4 | 城市_5 | 城市_6 | 城市_7 |
|---|---|---|---|---|---|---|---|---|
| 0 | Chennai | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 1 | Bangalore | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 2 | Delhi | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 3 | Mumbai | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| 4 | Bangalore | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | Delhi | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 6 | Chennai | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 7 | Mumbai | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| 8 | Kolkata | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 |
| 9 | Cochin | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 |

图 1.36：分类数据编码（独热编码）– 输出结果

- **虚拟编码：** 这与独热编码非常相似。如上所述，分类变量被转换为等效的二进制值，作为单独的列，也称为虚拟变量。它是独热编码技术的改进版本。简单来说，它使用 N-1 个特征来表示数据集中的 N 个类别。

### 日期和时间数据

本书主要关注时间序列分析。在深入探讨之前，让我们先处理日期和时间数据。我们可以使用 Pandas 包附带的专用日期时间库，将其作为日期时间对象使用。

### Python 日期时间类

- **datetime：** 用于按年、月、日、小时、秒和微秒操作日期和时间
- **date：** 用于操作日期（年、月、日）
- **time：** 用于操作时间 –（时、分、秒、毫秒）
- **Timedelta：** 测量日期和时间间隔
- **tzinfo：** 处理时区

![](img/2118351f9a7fcd5d9f31c52b02964470_60_0.png)

图 1.37：Pandas - 日期和时间功能（来源：DataScienceCentral.com - 大数据分析新闻）

### 日期和时间格式

| %a | 星期的缩写 | Mon, Tue, Wed, Thu, Fri |
| %A | 星期的全称 | Monday and Tuesday |
| %d | 月份中的日期 | 01-31 |
| %b | 月份的缩写 | Feb |
| %B | 月份的全称 | February |
| %y | 年份的缩写 | 23 |
| %Y | 年份的全称 | 2023 |
| %H | 小时 | 00-23 |
| %M | 分钟 | 0-59 |
| %S | 秒 | 0-59 |
| %Z | 时区 | CST |

表 1.1：Pandas - 日期和时间格式

```python
import pandas as pd
date=pd.to_datetime("16th December,2004")
date
```

### 输出

```
Timestamp('2004-12-16 00:00:00')
```

```python
import datetime
x = datetime.datetime.now()
print(x)
```

### 输出

```
2023-03-05 21:09:34.896421
```

```python
import datetime
x = datetime.datetime.now()
print(x.year)
print(x.strftime("%a"))
print(x.strftime("%A"))
print(x.strftime("%d"))
print(x.strftime("%b"))
print(x.strftime("%B"))
print(x.strftime("%y"))
print(x.strftime("%Y"))
print(x.strftime("%H"))
print(x.strftime("%M"))
print(x.strftime("%S"))
print(x.strftime("%Z"))
```

### 输出

```
2023
Sun
Sunday
05
Mar
March
23
2023
22
08
37
```

### 转换数据类型

数据转换是任何编程语言中的常见做法，Python 也不例外。它提供了各种转换函数，用于将一种数据类型转换为另一种数据类型。

### Python 中的类型转换

以下是 Python 中的类型转换：

- **显式类型转换：** 开发人员必须在开发过程中根据需求编写代码来更改数据类型。
- **隐式类型转换：** Python 可以自动转换数据类型，无需任何手动干预。

### 显式类型转换

```python
### Type conversion in Python
strA = "2022" #String type
### printing string value converting to int
intA = int(strA,10)
print ("Into integer : ", intA)
### printing string converting to float
floatA = float(strA)
print ("into float : ", floatA)
```

### 输出

```
Into integer : 2022
into float : 2022.0
```

```python
### initializing string
strA = "Python"
ListA = list(strA)
print ("Converting string to list :", (ListA))
tupleA = tuple(strA)
print ("Converting string to tuple :", (tupleA))
```

### 输出

```
Converting string to list : ['P', 'y', 't', 'h', 'o', 'n']
Converting string to tuple : ('P', 'y', 't', 'h', 'o', 'n')
```

其他一些函数包括：
**dict()**：用于将元组转换为字典。
**str()**：用于将整数转换为字符串。

### 隐式类型转换

```python
a = 100
print("a is of type:",type(a))
b = 100.6
print("b is of type:",type(b))
c = a + b
print(c)
print("c is of type:",type(c))
```

### 输出

```
a is of type: <class 'int'>
b is of type: <class 'float'>
200.6
c is of type: <class 'float'>
```

[NumPy](https://numpy.org/)

### 数值 Python - NumPy

![](img/2118351f9a7fcd5d9f31c52b02964470_64_0.png)

*图 1.38：* NumPy 标志（来源：DataScienceCentral.com - 大数据分析新闻）

继 Pandas 之后，NumPy 是一个强大的包，用于快速操作，这对于处理涉及大量数值数据的科学应用中的数据结构和各种算法是必需的。

以下是 NumPy 的特性：

- NumPy 的数组只是一个称为 `ndarray` 的对象，它支持多维数组操作。
- NumPy 允许我们以快速的处理能力重塑、切片和切分任何大小的数组。
- 它执行各种数值函数、三角函数（如 sin、cos、tan、均值、中位数等）以及复杂的数学实现。
- 它为线性代数、统计学、概率论、傅里叶变换、拉普拉斯变换等提供了出色的支持。
- NumPy 与 Python 环境中的其他包（如 SciPy 和 Matplotlib）紧密协作。

### NumPy 能做什么

NumPy 的功能如下图所示。让我们逐一讨论。

![](img/2118351f9a7fcd5d9f31c52b02964470_65_0.png)

图 1.39：NumPy 功能（来源：DataScienceCentral.com - 大数据分析新闻）

### 数组的维度

#### 一维

```python
import numpy as np
print("1-D")
a = np.array([200,400,600,800,1000])
print (a)
```

### 输出

```
1-D
[ 200 400 600 800 1000]
```

```python
print("n-D")
a = np.array([[500, 1000], [2000, 4000]])
print (a)
```

### 输出

```
n-D
[[ 500 1000]
 [2000 4000]]
```

#### 维度数量

##### 查找给定数组的维度

```python
x = np.array(1)
y = np.array([5, 10, 15, 20, 25])
z = np.array([[2, 4, 6], [8, 16, 32]])
print("No of Dimension(s):",x.ndim)
print("No of Dimension(s):",y.ndim)
print("No of Dimension(s):",z.ndim)
```

### 输出

```
No of Dimension(s): 0
No of Dimension(s): 1
No of Dimension(s): 2
```

##### 查找数组的类型

```python
arr = np.array([10, 20, 30, 40, 50])
```

### 输出

```
[10 20 30 40 50]
<class 'numpy.ndarray'>
```

### 通过指定索引值访问数组元素

```
arr = np.array([10, 20, 30, 40, 50])
print(arr[0])
```

### 输出

```
10
```

### 输出

```
print(arr[3])
40
```

### 通过指定索引范围切片数组元素

```
import numpy as np
arr = np.array([101, 201, 301, 401, 501, 601, 701])
print(arr[1:4])
```

### 输出

```
[201 301 401]
```

### NumPy 特有的数据类型对象

NumPy 有其内置的数据类型。

![](img/2118351f9a7fcd5d9f31c52b02964470_68_0.png)

图 1.40：NumPy 功能（内置数据类型）（来源）

### 查找 ndarray 的形状和重塑

#### a. 数组的形状

数组有一个返回数组维度的属性。

```
import numpy as np
a = np.array([[4,8,12],[5,10,15],[20,25,30],[30,35,40]])
print ("Shape of the array:",a.shape)
a = np.array([[10,20,30,40],[30,40,50,60],[40,45,50,50]])
print ("Shape of the array:",a.shape)
```

### 输出

```
Shape of the array: (4, 3)
Shape of the array: (3, 4)
```

#### b. 重塑数组

你可以通过简单的步骤轻松调整数组大小。

```
import numpy as np
a = np.array([[5,10,15],[40,50,60]])
b = a.reshape(3,2)
print ("Array a(Actual shape):\n",a)
print ("Shape of the array:\n",a.shape)
print ("Array b(After reshape):\n",b)
print ("After Re-shape of the array:\n",b.shape)
```

### 输出

```
Array a(Actual shape):
[[ 5 10 15]
 [40 50 60]]
Shape of the array:
(2, 3)
Array b(After reshape):
[[ 5 10]
 [15 40]
 [50 60]]
After Re-shape of the array:
(3, 2)
```

### 将列表和元组转换为 ndarray

#### (a) 列表转换为数组

```
import numpy as np
x = [5,10,15]
print("As-List:",x)
a = np.asarray(x)
print("As-Array:",a)
```

### 输出

```
As-List: [5, 10, 15]
As-Array: [ 5 10 15]
```

#### (b) 元组转换为数组

```
import numpy as np
x = (2,4,6)
print("Tuple:",x)
a = np.asarray(x)
print("As Array:",a)
```

### 输出

```
Tuple: (2, 4, 6)
As Array: [2 4 6]
```

### 数组连接与分割

#### (a) 连接数组

使用 `concatenate` 函数，我们可以将两个或多个数组连接成一个数组。

```
import numpy as np
arr1 = np.array([100, 200, 300])
arr2 = np.array([400, 500, 600])
print(arr1)
print(arr2)
arr = np.concatenate((arr1, arr2))
print("Concatenated Array :",arr)
```

### 输出

```
[100 200 300]
[400 500 600]
Concatenated Array : [100 200 300 400 500 600]
```

#### (b) 分割数组

我们可以使用 `split()` 函数将数组分割成小数组。

```
import numpy as np
arr = np.array([20, 25, 30, 35, 40, 45,50,55])
print("Actual Array:",arr)
newarr = np.array_split(arr, 4)
print("Splitting into 4")
print("Split:",newarr)
```

### 输出

```
Actual Array: [20 25 30 35 40 45 50 55]
Splitting into 4
Split: [array([20, 25]), array([30, 35]), array([40, 45]), array([50, 55])]
```

### 创建具有范围的数组

- 起始值、停止值、步长值

```
import numpy as np
x = np.arange(1000,2000,100)
print (x)
```

### 输出

```
[1000 1100 1200 1300 1400 1500 1600 1700 1800 1900]
```

### 数组乘法

我们可以对行数和列数相等的数组执行简单的乘法运算。这称为广播。

- 数组形状相同
- 数组的维数和长度相同

```
a = np.array([1,2,3,4])
b = np.array([2,2,2,2])
print (a)
print (b)
c = a * b
print("Array Multiplication\n")
print (c)
```

### 输出

```
[1 2 3 4]
[2 2 2 2]
Array Multiplication
[2 4 6 8]
```

### NumPy – 数学函数

NumPy 支持大多数数学运算，使我们更容易处理数字。它们包括：

- 算术运算
- 统计函数
- 三角函数
- 线性代数

#### 算术运算

在这些运算期间，数组应具有相同的形状/大小，并符合数组广播规则。

```
a = np.array([4,8,12])
b = np.array([5,5,5])
print ("Array-A:",a)
print ("Array-B:", b)
print ("A+B of arrays:",np.add(a,b))
print ("A-B of arrays:",np.subtract(a,b))
print ("A*B of arrays:", np.multiply(a,b))
print ("A/B of arrays:", np.divide(a,b))
```

### 输出

```
Array-A: [ 4 8 12]
Array-B: [5 5 5]
A+B of arrays: [ 9 13 17]
A-B of arrays: [-1 3 7]
A*B of arrays: [20 40 60]
A/B of arrays: [0.8 1.6 2.4]
```

#### 统计函数

NumPy 支持以下统计函数：

- 最小值
- 最大值
- 百分位数
- 标准差
- 方差

```
import numpy as np
a = np.array([[10,15,20],[4,8,12],[5,15,20]])
print ("Given array is:")
print("-----------------------")
print (a)
print ("Maximum :",np.amax(a))
print ("Minimum :",np.amin(a))
print ("Standard Deviation :",np.std(a))
print ("Variance :",np.var(a))
print("Percentile :",np.percentile(a, 4))
print("-----------------------")
```

### 输出

```
Given array is:
-------------------
[[10 15 20]
 [ 4 8 12]
 [ 5 15 20]]
Maximum : 20
Minimum : 4
Standard Deviation : 5.566655577722377
Variance : 30.98765432098765
Percentile : 4.32
```

#### 线性代数

NumPy 包通过 **numpy.linalg** 库提供线性代数函数，例如矩阵和向量乘积、矩阵特征值、求解方程和矩阵求逆。让我们看几个示例。

```
import numpy.matlib
import numpy as np
import numpy.linalg as npla
a = np.array([[5,10],[15,20]])
b = np.array([[3,6],[9,12]])
print("Matrix and vector products")
print("***************************")
print ("Dot Operation:", np.dot(a,b))
print("***************************")
print ("vdot :",np.vdot(a,b))
print("***************************")
print("Matrix eigenvalues")
print(npla.linalg.eig(a))
print("***************************")
print(npla.linalg.eigvals(a))
print("***************************")
print("Solving equations and inverting matrices")
print(npla.linalg.solve(a, b))
print("***************************")
print(npla.linalg.inv(a))
```

### 输出

```
Matrix and vector products
***************************
Dot Operation: [[105 150]
 [225 330]]
***********************************
vdot : 450
***************************
Matrix eigenvalues
(array([-1.86140662, 26.86140662]), array([[-0.82456484,
-0.41597356], [ 0.56576746, -0.90937671]]))
***********************************
[-1.86140662 26.86140662]
***********************************
Solving equations and inverting matrices
[[6.00000000e-01 1.77635684e-16]
 [4.99600361e-17 6.00000000e-01]]
***********************************
[[-0.4 0.2]
 [ 0.3 -0.1]]
```

### NumPy 与 Matplotlib

为了创建各种图表，NumPy 与 Matplotlib 库协同工作，使我们能够创作出有趣的作品。

#### 绘图 – 折线图

```
import numpy as np
from matplotlib import pyplot as plt
x = np.arange(1,11)
#simple linear equation
y = 5 * x + 2
plt.title("Matplotlib demo")
plt.xlabel("height")
plt.ylabel("weight")
plt.plot(x,y)
plt.show()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_75_0.png)

图 1.41：NumPy 功能（折线图）

#### 绘图 - 正弦波形

```
import numpy as np
import matplotlib.pyplot as plt
x = np.arange(0, 6 * np.pi, 0.5)
y = np.sin(x)
plt.title("Sine Wave Form")
plt.plot(x, y)
plt.show()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_76_0.png)

图 1.42：NumPy 功能（正弦波形）

#### 绘制条形图

```
from matplotlib import pyplot as plt
x = [15,25,30]
y = [20,25,35]
x2 = [9,5,16]
y2 = [5,10,6]
plt.bar(x, y, align = "center")
plt.bar(x2, y2, align = "center")
plt.ylabel("Performance")
plt.xlabel("Slots")
plt.show()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_77_0.png)

**图 1.43：** *NumPy 功能（条形图）*

**处理字符串数组：** NumPy 库提供了各种字符串函数来处理字符串值。

![](img/2118351f9a7fcd5d9f31c52b02964470_77_1.png)

**图 1.44：** *NumPy 功能（字符串函数）*
*（来源：DataScienceCentral.com - 大数据分析新闻）*

```
import numpy as np
print("Capitalize (Welcome to Python):",np.char.capitalize("Welcome to Python"))
print("Title (Welcome to Python):",np.char.title("Welcome to Python"))
print("Lower (PYTHON):",np.char.lower(["PYTHON"]))
print("Upper (python):",np.char.upper("python"))
print("Split (hello how are you?):",np.char.split ("hello how are you?"))
print("Split (Python,Pandas,NumPy):",np.char.split ("Python,Pandas,NumPy", sep = ","))
print("Strip (welcome watts):",np.char.strip("welcome watts","w"))
print("Join (dmy):",np.char.join(":","dmy"))
print("Join (dmy):",np.char.join([":","-"],["dmy","ymd"]))
print("Replace Python is a programming language:",
np.char.replace ("Python is a programming language","programming","powerful is programming"))
print("Concatenate two strings Hello,Mr.Babu:",np.char.add (["Hello"],["Mr.Babu"]))
print("Concatenation example [Hello, Hi],[ Shantha, Babu]:",np.char.add(["Hello", "Hi"],[" Shantha ", " Babu"]))
```

### 输出

```
Capitalize (Welcome to Python): Welcome to python
Title (Welcome to Python): Welcome To Python
Lower (PYTHON): ['python']
Upper (python): PYTHON
Split (hello how are you?): ['hello', 'how', 'are', 'you?']
Split (Python,Pandas,NumPy): ['Python', 'Pandas', 'NumPy']
Strip (welcome watts): elcome watts
Join (dmy): d:m:y
Join (dmy): ['d:m:y' 'y-m-d']
Replace Python is a programming language: Python is a powerful programming language
Concatenate two strings Hello,Mr.Babu: ['HelloMr.Babu']
Concatenation example [Hello, Hi],[ Shantha, Babu]: ['Hello Shantha ' 'Hi Babu']
```

NumPy 还有更多功能。我们已经学习了在数据科学和机器学习项目特定实现中处理时最重要的那些。

数据集。

### Python 统计库

Python 编程语言通过特定的统计库为统计分析提供了广泛的支持，这些库将协助你处理数据。由于数据科学和机器学习产品需要更多的数学支持来验证各种问题陈述，这个特定的库在解决统计问题方面提供了广泛的支持。
让我们来了解一下关于统计的一些高级要求。

- **总体**：在统计术语中，总体指的是选择和检查你感兴趣分析的总体中可计数子集的过程。
- **样本**：简单来说，就是总体的一个子集。
- **异常值**：它是从大多数数据总体中脱颖而出的数据点，简单来说，就是“异类”。

以上是统计学的定量方法，这意味着它可以通过数字汇总的数据来表示，有时也通过图表、分布曲线、图形和其他图表来表示。

谈到集中趋势度量，我们都熟悉以下基本统计计算：
- 均值
    - 加权均值
    - 几何均值
    - 调和均值
- 中位数
- 众数

让我们在这里尝试其中几个。

```python
_list = [15,20,50,16,10,25,60,70,20,60,35,51,50]
#mean
x = statistics.mean(_list)
print("mean :",x)
print("***********************************")
#median
y = statistics.median(example_list)
print("median :",y)
print("***********************************")
#mode
z = statistics.mode(example_list)
print("mode :",z)
print("***********************************")
#stdev
a = statistics.stdev(example_list)
print("stdev :",a)
print("***********************************")
#variance
b = statistics.variance(example_list)
print("variance :",b)
```

### 输出

```
mean : 37.07692307692308
***********************************
median : 35
***********************************
mode : 20
***********************************
stdev : 20.536396707884023
***********************************
variance : 421.7435897435897
```

还有更多高级概念，我们将在后续章节中讨论。

### 在 Python 中处理各种文件

与其他语言（如 C、C++ 和 Java）相比，Python 具有出色的文件处理技术。这个过程非常直接。我们将在这里讨论其中几种。

Python 中的文件处理包括三个步骤：**打开**、**写入/读取**和**关闭**。

- **open() 函数**：如果你熟悉其他编程语言中的文件操作，这非常简单。对于新手来说，理解起来应该也不难。在执行文件操作之前，我们必须通过传递文件位置的路径来打开特定文件。借助 **open()**，你可以打开文件，它将可用于进一步操作。

### 语法

```python
fp = open(filename, mode)
f.write(<<content>>)
f.read()
f.close()
```

**filename** 文件路径及文件扩展名

Python 文件操作模式中的文件操作模式：

- **r** - 用于读取操作
- **w** - 用于写入操作
    - 如果文件不存在，则创建一个新文件
    - 如果文件已存在并包含一些数据，则将被覆盖
- **a** - 用于向现有文件追加内容，不会覆盖现有数据
- **r+** 和 **w+** - 用于在文件中同时执行读取和写入操作，之前的数据（如果有的话）将被覆盖
- **a+** 用于向现有文件追加内容并从文件读取数据

### 打开、写入、读取和追加

```python
import pandas as pd
f= open("sample.txt","w+")
f.write("Welcome to Python\n")
f.write("******************Pandas******************\n")
f.write("Provides data structures of high-level and a wide variety of tools for analysis\n")
f.write("Ability to translate complex operations with data using one or two commands.\n")
f.write("Methods for grouping, combining data, and filtering, as well as time-series functionality.\n")
f.write("Re-indexing, Iteration, Sorting, Aggregations, Concatenations and Visualizations")
f.close()
f=open("sample.txt", "r")
contents =f.read()
print(contents)
```

### 输出

```
Welcome to Python
******************Pandas******************
Provides data structures of high-level and a wide variety of tools for analysis
Ability to translate complex operations with data using one or two commands.
Methods for grouping, combining data, and filtering, as well as time-series functionality.
Re-indexing, Iteration, Sorting, Aggregations, Concatenations and Visualizations
```

```python
f.close()
f=open("sample.txt", "a+")
f.write("\n******************Pandas - Append ******************\n")
f.close()
f=open("sample.txt", "r")
contents =f.read()
print(contents)
```

### 输出

```
Welcome to Python
******************Pandas******************
Provides data structures of high-level and a wide variety of tools for analysis
Ability to translate complex operations with data using one or two commands.
Methods for grouping, combining data, and filtering, as well as time-series functionality.
Re-indexing, Iteration, Sorting, Aggregation, Concatenation and Visualizations
******************Pandas - Append ******************
```

```python
f.close()
```

### 处理文件的其他方法

使用 `with open(...)` 选项使得使用 Python 语言向文件读写数据变得简单直接。

```python
with open("sample.txt", 'a+') as f:
    data = '\n some data to be written on the file.'
    f.write(data)
f.close()
with open('sample.txt', 'r') as f:
    data = f.read()
data
```

### 输出

```
'Welcome to Python\n**********************Pandas**********************\nProvides data structures of high-level and a wide variety of tools for analysis\nAbility to translate complex operations with data using one or two commands.\nMethods for grouping, combining data, and filtering, as well as time-series functionality.\nRe-indexing, Iteration, Sorting, Aggregation, Concatenation and Visualizations\n**********************Pandas - Append**********************\n\n some data to be written to the file'
```

在 Python 中读取不同的文件格式：

- CSV（逗号分隔值）
    ```python
    df = pd.read_csv("/Project/Product_details.csv")
    ```
- XLSX
    ```python
    df = pd.read_excel("/Project/train.xlsx", sheetname = "Product_details")
    ```
- 纯文本（txt）
    ```python
    f = open("test.txt", "r")
    ```
- JSON
    ```python
    df = pd.read_json("/Project/Product_details.json")
    ```
- XML
    ```python
    import xml.etree.ElementTree as xmlFile
    tree = xmlFile.parse("/Project/Product_details.xml")
    ```
- HTML
- 图像以及更多格式

### 结论

在本章中，我们从零开始讨论了 Python 编程的各个方面，包括 Python 编程语言及其重要特性。我们还了解了市场上可用的各种 IDE 及其特性和优势。我们提供了 Anaconda 的详细安装步骤，并学习了环境探索。
然后我们转向了主要的 Python 库，如 Pandas、NumPy 和 Statsmodel，通过广泛且独特的编码和输出示例来更好地理解每个子主题。我们还涵盖了文件处理。
本章将为初学者和实践者理解 Python 编程奠定坚实的基础。在下一章中，我们将讨论使用 Python 进行数据分析和高级数据分析。我们还将涉及时间序列和数据准备，并提供 **EDA**（探索性数据分析）的详细研究。

### 要记住的要点

在本章中，重要的是要记住一些在整个本书中都会派上用场且有用的事情。
如前所述，“*Python 是一种非常简单、通用的编程语言*”。因此，对于一个优秀的程序员来说，编写和理解代码应该不是什么大问题。此外，完成复杂需求所需的代码行数会更少，正如我们在 TS&F 的详细研究中所看到的。它提供了强大且标准的库，如 Pandas、NumPy 和 Scikit-learn。

#### Pandas

- 它为数据分析提供了定义良好的数据结构。
- 它通过使用像 SQL 这样的简单命令来转换非常复杂的操作。
- 它提供数据的索引、重新索引、重塑、排序、聚合和迭代。
- 这允许根据我们的需求对数据进行切片和切块。

### NumPy

- 它支持多维数组操作。
- 我们可以使用快速处理能力来重塑、切片和切块任何大小的数组。
- 我们可以执行各种数值函数、三角函数、线性代数、统计学、概率论、傅里叶变换、拉普拉斯变换等等。

## 第二章

### 用于时间序列数据分析的Python

### 引言

在上一章中，我们讨论了Python编程的各个方面及其重要特性。我们涵盖了主要的Python库，包括Pandas、NumPy和Statsmodel，并提供了大量且详尽的示例。本章将详细讨论**数据分析**以及Python编程。然后，我们将转向**时间序列数据准备、管理及其特性**。重点将特别放在时间序列分析中的数据修复方面，包括数据清洗、准备、整理和数据可视化。我们将探索数据挖掘在时间序列分析中的应用范围。理解统计学对于分析以及与时间序列和预测分析的连接至关重要。此外，我们还将探讨探索性数据分析（EDA）在时间序列中的应用范围，并结合经典示例。

### 结构

在本章中，我们将讨论以下主题：

- 数据分析及其益处
- Python——数据分析的最佳选择
- 数据准备与管理
- 数据修复技术
    - 清洗/净化
    - 整理
- 时间序列分析中的数据可视化
- 探索性数据分析

### 数据分析及其益处

数据分析是一套流程分析，使企业能够从其业务领域各种上游应用程序中提取的数据中获得实时洞察。在数据分析过程中，数据分析师处理数据，并通过应用业务规则将其转化为有意义的形式。数据分析的结果将根据客户的需求和要求，通过从数据中提取洞察，以以下格式呈现：

- 带/不带自定义计算的表格格式
- 带/不带自定义计算的丰富可视化

这个过程并非简单地从任何给定数据源呈现数据。我们将在本章后面详细探讨涉及的过程和步骤。通常，结果将涉及业务的性质、其绩效以及应对未来挑战的解决方案。结果会因业务类型及其流程而异。一些领域示例包括**制造业、零售业、消费品、保险业、银行业、金融业**等。

**注意：** 数据分析帮助企业协同工作以获得更好的解决方案。主要目标是从历史数据分析业务绩效，并改进未来的业务流程和发现新机会。

### 益处

以下是数据分析的主要益处：

- 有助于整体业务绩效，并从历史数据中理解过去的成功和失败路径。
- 为组织提供宝贵的建议和指导，以做出更好的决策并改进战略计划。
- 帮助基于产品的组织改进其个性化产品在市场上的质量和服务。
- 改善客户行为并提高工作效率

![](img/2118351f9a7fcd5d9f31c52b02964470_87_0.png)

图2.1：数据分析的益处

**注意：数据分析与数据分析的区别**
直接的回答是两者非常相似，只有细微差别。

- **数据分析**是一个涉及数据收集、处理和验证以发现洞察的过程。
- **数据分析**则将分析结果向前推进，**使用商业智能工具（Power BI、Tableau等）**做出有价值的商业决策。

### 高级分析

高级分析也涉及一系列流程，从数据收集、应用数据分析技术，到根据问题陈述构建预测、分类和聚类模型的算法。企业使用这些策略来改进其决策过程并制定未来战略。我们将从*第5章，探索时间序列分析和预测的各个方面*开始，从**TS&F**的角度讨论这一点。

### Python——数据分析的最佳选择

在*第1章，Python及其在DS和ML项目中的关键包简介*中，我们讨论了各种Python包和经典示例。现在，让我们借助Python生态系统中可用的特定面向数据的库，讨论为什么Python是数据分析的最佳选择。

![](img/2118351f9a7fcd5d9f31c52b02964470_88_0.png)

*图2.2：Python生态系统*

Python是最流行的解释型编程语言之一，主要用于Web开发和脚本编写。因此，它也被称为**脚本语言**。在过去十年中，Python社区在Python的新版本中构建了众多库，涵盖了更广泛的数学和科学计算方面。特别是，Python中构建了强大的算法来支持数据科学、机器学习、深度学习和AI子集。Python完全支持AIML生命周期中的所有主要组，如下所示：

- 源数据识别（提供者）
- 数据准备
- 数据转换
- 建模与计算
- 呈现（消费者）

### 时间序列数据

在开始探索时间序列和数据管理之前，让我们先了解Python中的数据类型。Python提供了一系列内置数据类型，称为**标量类型**，包括**int**、**float**、**str**、**bytes**、**bool**、**date-time**和**none**。由于本书的范围精确地集中在**日期**和**时间**上，我们将首先专注于理解日期和时间数据类型，然后深入探讨时间序列数据及其管理。

Python的datetime内置类型提供以下数据类型：

- Datetime
- Date
- Time

在Python中处理日期和时间：

```
from datetime import datetime, date, time
my_dt=datetime(2023,3,30,10,10,10)
print(my_dt)

print("Date components")
print("************************")
print("Day:",my_dt.day)
print("Month:",my_dt.month)
print("Year:",my_dt.year)
print("Time components")
print("************************")
print("Hour:",my_dt.hour)
print("Minutes:",my_dt.minute)
print("Seconds:",my_dt.second)
print("************************")
print("Date:",my_dt.date())
print("Day:",my_dt.strftime("%d/%m/%Y"))
print("Day:",datetime.strptime("20230330","%Y%m%d"))
```

### 输出

```
Date components
*************************
Day: 30
Month: 3
Year: 2023
Time components
*************************
Hour: 10
Minutes: 10
Seconds: 10
*************************
Date: 2023-03-30
Day: 30/03/2023
Day: 2023-03-30 00:00:00
```

### 时间序列数据管理

让我们从行业角度理解时间序列数据及其管理。时间序列数据是收集带时间戳数据的过程，这些数据根据时间段进行查询和索引。

这些数据点是从来源在固定间隔期内获得的顺序量，用于跟踪一段时间内的变化。你可以通过在图表上绘制点来表示这一点，其中一个轴代表时间。

时间序列数据在所有领域都可观察到，并且随着时间的推移呈指数级增长。各行各业的众多Web应用程序通过手动或通过制造仪器、传感器设备（IoT）和信号系统生成数据。这些数据不断以时间序列数据的形式，连同时间戳一起传输或发送到PaaS架构的落地层。

时间序列分析的示例包括：

- 天气与预测
    - 降雨量测量
    - 温度读数
    - 空气污染水平
    - 风速
- 医疗保健
    - 心率监测
    - 脑部监测
    - 血压追踪
    - 体重追踪
    - 胆固醇测量
- 股票、销售与营销
    - 年度零售销售额
    - 季度销售额
    - 股票价格
    - 自动化股票交易
- 制造业
    - 异常检测
    - 行业预测
    - 生产率
    - 设备效率
- 媒体与娱乐
    - 月度订阅用户
    - 最常观看的电影
    - 网络剧评分
- 银行与金融服务
    - 利率
    - 国内生产总值率
    - 用于欺诈检测的异常检测

### 数据生命周期管理（DLM）

让我们来了解针对规则间隔或不规则数据集的数据生命周期管理。

我们知道，时间序列数据是纯粹的时间依赖型，并且在不同的时间线上具有持久性。它以规则间隔增长，并且是基于事件驱动的。我们将在[第3章，时间序列分析及其组成部分](第3章，时间序列分析及其组成部分)中更详细地讨论这一点。

关于时间序列数据的数据生命周期管理与应用管理不同，因为数据以各种时间框架流入数据平台。时间序列数据高度复杂。时间序列数据在短短几秒内就能生成数百万个数据点。

获取数据、摄入数据、转换数据、存储数据以及提供数据以提取洞察并采取可操作信息的过程是持续不断的。随后是数据归档和数据删除。毫无疑问，数据管理生命周期应包括数据保护和数据治理功能。详细过程超出了本书的范围，让我们来了解一下这个生命周期的概览。

*图2.4：数据生命周期管理*

### 数据获取或收集

数据获取是数据管理生命周期的第一阶段，并由后续阶段决定。数据源自各种数据源，例如应用程序数据库、数据仓库以及设备（物联网）产生的数据等。

### 数据摄入

摄入是数据管理生命周期中继收集阶段之后的主要部分。摄入数据到数据平台的过程可能很简单，它要么是拉取方法，要么是推送方法，将数据带入暂存区。根据云技术选择（Azure、AWS和GCP），将根据需求配置组件，将数据带入数据库、数据仓库或数据湖。

### 数据转换

转换过程是数据摄入之后的一项重要任务。根据业务规则，数据工程师将对摄入的数据应用ETL或ELT任务，同时进行数据清洗、整理，并准备要存储在存储层的黄金数据集。

### 数据存储

转换过程之后，黄金数据集必须存储在数据存储层，该层可以是数据库、数据仓库或数据湖。

### 可操作信息

一旦黄金数据集可用，数据分析团队（BI-商业智能）或高级数据分析团队（数据科学家和机器学习工程师）将根据业务需求和要求消费数据，并从数据集中提取可操作项。

**注意：数据生命周期管理（DLM）**是一个顺序过程，包括获取数据、摄入数据、转换数据、存储数据以及提供数据以提取洞察并持续采取可操作信息。这可以通过Azure、AWS和GCP等云环境来演示。

### 数据修复

数据修复是一个主要且强制性的过程，通过对从不同来源收集的原始数据实施某些规则和程序来实现。它涉及一系列过程，包括**数据清洗、数据整理、准备一个组织良好的数据集**以及**适应数据质量、策略、治理要求**和**推荐指南**。

简单来说，我们可以说数据修复是**为了业务利益而纠正原始数据源中的错误**。借助这些经过处理的数据，我们可以启用数据分析和高级分析，并从数据中提取洞察。随后，我们可以演示预测、分类、聚类和预测。

任何组织都需要数据修复过程，以确保数据的最佳净化和法律合规性，并构建数据平台解决方案。

在某些情况下，数据修复是必要的。它们是：

- 人为错误
- 设备生成的错误
- 业务变化
- 发现新机会
- 识别风险和缓解措施

如果一个组织计划整合其数据并识别业务挑战、机会、风险和战略路线图，它可能会采用数据修复技术，将新的清洗数据带到新的存储环境中，并实施数据分析和高级数据分析，正如我们之前讨论的那样。

*图2.5：数据修复的好处*

到目前为止，我们已经讨论了数据修复，现在让我们关注其中涉及的过程和技术以及示例。

**注意：** 数据修复是一个明确定义的过程，旨在提高数据质量。该过程包括**数据清洗、数据整理和准备一个组织良好的数据集**。数据修复的主要目标是帮助组织利用数据做出更好的决策，无论数据是以冷存储还是热存储的形式存在。

### 数据清洗和准备

数据清洗和净化是数据分析师和数据科学家参与的关键过程的一种架构方法，旨在消除数据冗余、缺失值、不规则格式、异常值、异常记录以及其他可能导致可视化或建模过程中出现问题的因素。最终，这个过程提高了整体结果。

特别是在数据科学和机器学习生命周期中，几乎40%到45%的时间线将需要用于数据清洗（或）净化、转换、重塑和重新排列数据以进行进一步处理。

我们将肯定会利用Python强大的Pandas和NumPy库，正如我们在[第1章，Python及其在DS和ML项目中的关键包介绍](第1章，Python及其在DS和ML项目中的关键包介绍)中讨论的那样，来清洗和准备数据。

当我们开始检查清洗和准备过程时，我们可以利用Python库提供的以下方法（或）技术列表：

- 处理缺失和重复数据
- 处理统一格式
- 处理分类列
- 转换数据

### 处理缺失和重复数据

在数据分析和数据科学领域，处理来自数据源的缺失数据总是具有挑战性，因为这会影响结果和模型准确性，导致数据质量差。借助适当的技术，我们可以改进模型，使其更准确和有效。在处理缺失数据时，必须实施某些练习来处理这种情况。

- **查找空值**
  在Python中，检测数据框对象中任何列或数据类型的缺失值更容易。Pandas库提供以下函数来查找空值或缺失值：`isnull()`和`notnull()`。这些也可以用于序列。

```python
import pandas as pd
import numpy as np
my_series=pd.Series(['C','C++','Python',np.nan,'Golang'])
print(my_series)
```

### 输出

```
0         C
1        C++
2     Python
3        NaN
4     Golang
dtype: object
```

检查是否有任何NaN

```python
my_series.isnull()
```

### 输出

```
0    False
1    False
2    False
3     True
4    False
dtype: bool
```

该序列中的第四个值是空值。
由于序列中的第四个值是空值，我们可以选择移除它或用适当的值填充。让我们先尝试移除它。

```
my_series.dropna()
0          C
1        C++
2     Python
4     Golang
dtype: object
```

让我们在定义的数据集 **Advertising.csv** 上执行此操作，找出整个数据集中的空值。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_Advertising = pd.read_csv("Advertising.csv")
df_Advertising.head(5)
```

### 输出

Out[2]:

| | Sno | TV | Radio | Newspaper | Sales |
|---|---|---|---|---|---|
| 0 | 1 | 230.1 | 37.8 | 69.2 | 22.1 |
| 1 | 2 | 44.5 | 39.3 | 45.1 | 10.4 |
| 2 | 3 | 17.2 | 45.9 | 69.3 | 9.3 |
| 3 | 4 | 151.5 | 41.3 | 58.5 | 18.5 |
| 4 | 5 | 180.8 | 10.8 | 58.4 | 12.9 |

图 2.6：广告数据集（前5行）

找出数据集中是否存在任何空值。

```
df_Advertising.isnull().any()
```

### 输出

```
Sno          False
TV           True
Radio        True
Newspaper    True
Sales        True
dtype: bool
```

我们观察到 **TV**、**Radio** 和 **Newspaper** 列存在空值。让我们统计空值的数量。

```
print("Null Count(TV) :",df_Advertising['TV'].isnull().sum())
print("Null Count(Radio) :",df_Advertising['Radio'].isnull().sum())
print("Null Count(Newspaper) :",df_Advertising['Newspaper'].isnull().sum())
```

### 输出

```
Null Count(TV) : 8
Null Count(Radio) : 5
Null Count(Newspaper) : 7
```

尝试使用热力图查看这些空值，你可以观察到如下图所示的黄色线条。

```
sns.heatmap(df_Advertising.isnull(), yticklabels=False, cbar=True, cmap='viridis')
```

![](img/2118351f9a7fcd5d9f31c52b02964470_100_0.png)

#### 过滤缺失数据

缺失值可以通过使用 Pandas 库提供的 `dropna` 或 `notnull` 选项进行过滤。`dropna` 和 `notnull` 方法有助于从数据集中移除空行。

```
import pandas as pd
import numpy as np
from numpy import nan as NA
data=pd.Series(["C","C++",NA,"Python",NA,"Ruby","Java",".Net"])
print("Actual data")
print("================")
print(data)
```

### 输出

```
Actual data
=============
0          C
1        C++
2        NaN
3     Python
4        NaN
5       Ruby
6       Java
7       .Net
dtype: object
```

#### 应用 dropna 和 notnull 方法：

```
print("Impact of dropna method")
print("========================")
print(data.dropna() )
print("Impact of  notnull method")
print("========================")
print(data[data.notnull()])
```

### 输出

```
Impact of dropna method
========================
0          C
1        C++
3     Python
5       Ruby
6       Java
7       .Net
dtype: object
Impact of notnull method
========================
0          C
1        C++
3     Python
5       Ruby
6       Java
7       .Net
dtype: object
```

在广告数据集上尝试此操作，如下所示：

```
import pandas as pd
import numpy as np
from numpy import nan as NA
df_Advertising_cleaned = df_Advertising.dropna()
print("Null Count(TV) :",df_Advertising_cleaned['TV'].isnull().sum())
print("Null Count(Radio) :",df_Advertising_cleaned['Radio'].isnull().sum())
print("Null Count(Newspaper) :",df_Advertising_cleaned['Newspaper'].isnull().sum())
```

### 输出

```
Null Count(TV) : 0
Null Count(Radio) : 0
Null Count(Newspaper) : 0
```

你可以观察到所有空值都已被移除，并存储在新的数据框 **df_Advertising_cleaned** 中。

尝试使用热力图查看数据集中是否仍然存在空值，你可以观察到如下图所示，没有黄色线条。

```
sns.heatmap(df_Advertising_cleaned.isnull(),yticklabels=False,cbar=True,cmap='viridis')
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_102_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_103_0.png)

图 2.8：使用热力图查找数据清理后是否存在空值

#### 填充缺失数据

前面示例中提供的解决方案在实时场景中并非精确的解决方案，因为我们会丢失数据。我们可以填充数据以保留数据量，而不是移除行。Pandas 提供了 **fillna()** 方法来处理这种情况。

```
import pandas as pd
import numpy as np
from numpy import nan as NA
data=pd.Series(["C","C++",NA,"Python",NA,"Ruby","Java",".Net"])
print("Actual data")
print("================")
print(data)
```

### 输出

```
Actual data
================
0          C
1       C++
2       NaN
3    Python
4       NaN
5      Ruby
6      Java
7      .Net
dtype: object
print("Impact of dropna method")
print("========================")
print(data.fillna("N/A"))
Impact of dropna method
========================
0         C
1       C++
2       N/A
3    Python
4       N/A
5      Ruby
6      Java
7      .Net
dtype: object
```

我们将把这种方法应用于 df_Advertising 数据集。这里，我们不用 N/A，而是用 0、特定值和 `mean()` 选项来填充。

```
df_Advertising["TV"].fillna(int(df_Advertising["TV"].mean()), inplace=True)
df_Advertising["Radio"].fillna(0, inplace=True)
df_Advertising["Newspaper"].fillna(4, inplace=True)
df_Advertising["Sales"].fillna(method="ffill",inplace=True)
print("Null Count(TV) :",df_Advertising['TV'].isnull().sum())
print("Null Count(Radio) :",df_Advertising['Radio'].isnull().sum())
print("Null Count(Newspaper) :",df_Advertising['Newspaper'].isnull().sum())
print("Null Count(Sales) :",df_Advertising['Sales'].isnull().sum())
```

### 输出

```
Null Count(TV) : 0
Null Count(Radio) : 0
Null Count(Newspaper) : 0
Null Count(Sales) : 0
sns.heatmap(df_Advertising.isnull(),yticklabels=False,cbar=True,cmap='viridis')
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_105_0.png)

#### 移除重复项

此方法可以直接从数据框中移除行，只需使用 `drop_duplicates()`。
让我们看看给定的数据集。

![](img/2118351f9a7fcd5d9f31c52b02964470_106_0.png)

图 2.10：广告数据集中的重复行（来自 .csv 文件）

```
df_Advertising.shape
```

### 输出

(204, 5)

请移除重复项。

```
df_Advertising.drop_duplicates()
```

| Sno | TV | Radio | Newspaper | Sales |
|---|---|---|---|---|
| 0 | 1 | 230.1 | 37.8 | 69.2 | 22.1 |
| 1 | 2 | 44.5 | 39.3 | 45.1 | 10.4 |
| 2 | 3 | 17.2 | 45.9 | 69.3 | 9.3 |
| 3 | 4 | 151.5 | 41.3 | 58.5 | 18.5 |
| 4 | 5 | 180.8 | 10.8 | 58.4 | 12.9 |
| ... | ... | ... | ... | ... | ... |
| 195 | 196 | 38.2 | 3.7 | 13.8 | 7.6 |
| 196 | 197 | 94.2 | 4.9 | 8.1 | 9.7 |
| 197 | 198 | 177.0 | 9.3 | 6.4 | 12.8 |
| 198 | 199 | 283.6 | 42.0 | 66.2 | 25.5 |
| 199 | 200 | 232.1 | 8.6 | 8.7 | 13.4 |

200 行 × 5 列

*图 2.11：从广告数据集中移除重复项后（来自数据框）*

### 处理统一格式

在数据分析中处理数据时，数据的格式起着重要作用。任何格式问题都可能使数据分析变得困难。因此，我们必须在继续之前始终修复这些问题。

最佳可能的解决方案是将受影响的单元格转换为有意义的格式，或者在最坏的情况下，我们可以移除该特定行。但请记住，这不是最佳实践，因为在数据分析和机器学习中不建议丢失数据。

#### 格式转换

在大多数情况下，需要对基于日期的列进行格式修正。让我们看一个经典的例子。

加载 `diesel_price.csv` 并找出列的数据类型：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_Dateformat = pd.read_csv("diesel_price.csv")
df_Dateformat.head()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_108_0.png)

找出数据类型。我们可以观察到 `sale_Date` 是对象类型。

```
df_Dateformat.dtypes
```

### 输出

```
Sale_Date                    object
Diesel price (in US$)    float64
dtype: object
```

使用 Pandas 将数据类型更改为 datetime，以便进行进一步的数据分析。

```
df_Dateformat['Sale_Date'] = 
pd.to_datetime(df_Dateformat.Sale_Date)
print (df_Dateformat)
```

### 输出

```
Sale_Date    Diesel price (in US$)
0  2022-04-16                  5.00
1  2022-04-17                  6.00
2  2022-04-18                  5.60
3  2022-04-18                  5.12
4  2022-04-21                  5.10
5  2022-04-22                  5.34
6  2022-04-24                  5.45
7  2022-04-25                  5.32
8  2022-04-26                  6.17
9  2022-04-26                  6.08
10 2022-04-29                  5.95
11 2022-04-30                  5.13
12 2022-02-05                  4.99
```

将 **Sale_Date** 的格式更改为 %m/%d/%Y（我们在[第1章：Python及其在数据科学和机器学习项目中的关键包介绍](Chapter 1, Introduction to Python and its key packages for DS and ML Projects)中讨论了多种选项）。

```
df_Dateformat['Sale_Date']=df_Dateformat['Sale_Date'].dt.strftime('%m/%d/%Y')
print (df_Dateformat)
```

### 输出

```
Sale_Date    Diesel price (in US$)
0  04/16/2022                  5.00
1  04/17/2022                  6.00
2  04/18/2022                  5.60
3  04/18/2022                  5.12
4  04/21/2022                  5.10
5  04/22/2022                  5.34
6  04/24/2022                  5.45
7  04/25/2022                  5.32
8  04/26/2022                  6.17
9  04/26/2022                  6.08
10 04/29/2022                  5.95
11 04/30/2022                  5.13
12 02/05/2022                  4.99
```

验证格式更改后销售日期列的数据类型：

```
df_Dateformat.dtypes
```

### 输出

```
Sale_Date datetime64[ns]
Diesel price (in US$) float64
dtype: object
```

### 处理分类列

在数据分析和数据科学中，分类数据类型（请参阅[第1章：Python及其在数据科学和机器学习项目中的关键包介绍](https://example.com)中的变量数据类型）是一组预定义的值或值组。当从各种来源捕获数据时，我们会发现各种各样的分类数据，例如性别、教育资格、国家名称、城市名称、制造商名称等。

让我们在这里使用 **Manufacturers_products.csv** 进行探索。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_Manufacturers_products = pd.read_csv("Manufacturers_products.csv")
df_Manufacturers_products.head()
```

### 输出

| | Product Name | Manufacturer_name |
|---|---|---|
| 0 | TV | Samsung |
| 1 | TV | Sony |
| 2 | TV | LG |
| 3 | TV | Videocon |
| 4 | TV | Thomson |

图 2.13：Manufacturers_products 数据框

```
categoricalData = pd.get_dummies(df_Manufacturers_products,
columns=['Product Name'])
categoricalData.head()
```

### 输出

| | Manufacturer_name | Product Name_Air Conditioners | Product Name_Computer monitors | Product Name_Digital Cameras | Product Name_Home theater systems | Product Name_Laptops | Product Name_Memory chips | Product Name_Mobile | Product Name_Refrigerators | Product Name_Small appliances |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Samsung | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | Sony | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | LG | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | Videocon | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | Thomson | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

图 2.14：将 Manufacturers_products 转换为虚拟变量后的数据框

### 数据转换

数据转换是数据分析中常用的过程。让我们看几个例子。

**列标题转换：** 当从不同来源的数据集捕获数据时，我们可能会遇到一些数据集，它们可能没有合适的列名（不易理解），或者文件的第一行信息可以忽略不计。这可能会在处理文件以进行进一步分析时导致错误和挑战。我们可以通过为列标题赋予新名称来处理这种情况，以便于文件处理。

让我们加载 **World_Test_cricket_points_table.csv** 文件。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_World_Test_cricket_points =
pd.read_csv("World_Test_cricket_points_table.csv")
df_World_Test_cricket_points.head()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_112_0.png)

我们可以观察到该数据框没有合适的列名。在识别出行值的含义后，为每一列命名。

```
new_names = {'0': 'Country', '1': 'PCT (%)', '2': 'Points', '3': 'Series', '4': 'Won', '5': 'Lost', '6': 'Drawin'}
df_World_Test_cricket_points.rename(columns=new_names, inplace=True)
df_World_Test_cricket_points.head()
```

现在，我们可以观察到具有合适列标题的 World_Test_cricket_points 数据框。

![](img/2118351f9a7fcd5d9f31c52b02964470_113_0.png)

**字符串转换：** 在某些情况下，我们必须处理行中的字符串值以保持一致性。这一最佳实践将有助于数据分析师和数据科学家。我们有责任为数据分析简化它们。这是一个最常遇到的经典示例。在给定的示例中，制造商的名称应保持一致且拼写正确。突出显示的制造商名称拼写正确。

| | | |
|---|---|---|
| Thomsan | Samsung | LG |
| **Thomson** | Samsang | L-G |
| Thomsoon | Samsong | LG |
| | Shamsung | L G |
| | | L@G |

*表 2.2：products.csv 文件中的制造商名称*

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_products = pd.read_csv("products.csv")
df_products.head(10)
```

### 输出

| | Product Name | Manufacturer_name |
|---|---|---|
| 0 | TV | Samsung |
| 1 | TV | Sony |
| 2 | TV | LG |
| 3 | TV | Thomsan |
| 4 | TV | Thomson |
| 5 | Mobile | L-G |
| 6 | Memory chips | Samsong |
| 7 | Digital Cameras | Shamsung |
| 8 | Laptops | Samsung |
| 9 | Home theater systems | L-G |

图 2.17：数据框中的制造商名称

```
### Correcting Manufacturer name
df_products['Manufacturer_name'] =
df_products['Manufacturer_name'].str.replace(
    'Samsang|Samsong|Shamsung', 'Samsung')
df_products['Manufacturer_name'] =
df_products['Manufacturer_name'].str.replace(
    'L-G|L@-G', 'LG')
df_products['Manufacturer_name'] =
df_products['Manufacturer_name'].str.replace(
    'Thomsan|Thomsoon', 'Thomson')
df_products.head(10)
```

### 输出

| | Product Name | Manufacturer_name |
|---|---|---|
| 0 | TV | Samsung |
| 1 | TV | Sony |
| 2 | TV | LG |
| 3 | TV | Thomson |
| 4 | TV | Thomson |
| 5 | Mobile | LG |
| 6 | Memory chips | Samsung |
| 7 | Digital Cameras | Samsung |
| 8 | Laptops | Samsung |
| 9 | Home theater systems | LG |

图 2.18：数据框中更正后的制造商名称

**查找异常值：** 数据的分布在数据分析和机器学习中起着至关重要的作用，因为它会影响结果，特别是在模型评估过程中。模型可能会过拟合或欠拟合，此问题的根本原因是来自源的数据未得到妥善管理，导致数据集中存在异常数据。Python 可视化库 matplotlib.pyplot 用于以可视形式查找这些异常值。使用 Pandas 可以移除或缩放它们以修复异常值。让我们尝试使用 voters list.csv，其中选民的年龄显得异常且不切实际。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_voterslist = pd.read_csv("voters list.csv")
df_voterslist.head(10)
```

### 输出

| | Name | Age | Gender |
|---|---|---|---|
| 0 | Raja | 30 | Male |
| 1 | Georgia | 45 | Male |
| 2 | Juliet | 67 | Female |
| 3 | Lily | 89 | Female |
| 4 | Olive | 45 | Male |
| 5 | Emmett | 65 | Male |
| 6 | Miles | 76 | Female |
| 7 | Oscar | 12 | Male |
| 8 | William | 125 | Male |
| 9 | Acharya | 2 | Male |

图 2.19：选民名单数据框

```
import statsmodels as sm
from scipy import stats
sns.boxplot(x=df_voterslist["Age"])
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_118_0.png)

图 2.20：选民名单数据中的异常值

我们可以观察到，在前面的箱线图中，箱体内的年龄范围是25到78，并且我们看到在120和155附近有两个黑点；这是不现实的数据。这是错误的数据，我们应该按如下方式修正它。

让我们设置一个阈值。

```
z_scores = stats.zscore(df_voterslist["Age"])
age_z_scores = np.abs(z_scores)
filtered_entries = (age_z_scores < 1.5 )
new_df_voterslist = df_voterslist[filtered_entries]
```

现在让我们尝试使用两个图。

```
sns.boxplot(x=new_df_voterslist["Age"])
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_119_0.png)

图 2.21：选民名单数据中异常值微调后

### 处理时间序列数据

数据缺失值的根本原因可能是源应用程序本身的数据损坏、人为错误或未能记录正确的数据。

到目前为止，我们已经讨论了如何处理文本、数值和分类数据类型。本书的主要目标是涵盖时间序列数据。因此，让我们探讨当遇到缺失或损坏的值时，如何处理时间序列数据。

与其他数据类型相比，时间序列数据集中的缺失值可以通过更简单的方式处理，即删除包含缺失值的记录或填补缺失信息。我们必须记住，删除或移除数据可能会导致丢失统计参考信息，如相关性和分布。我们可以采用填补缺失值的方法，这将大有帮助。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_products = pd.read_csv("diesel_price.csv")
df_products.head(10)
```

### 输出

| | Sale_Date | Diesel price (in US$) |
|---|---|---|
| 0 | 16-04-2022 | 5.00 |
| 1 | 17-04-2022 | 6.00 |
| 2 | 18-04-2022 | 5.60 |
| 3 | 18-04-2022 | 5.12 |
| 4 | 21-04-2022 | 5.10 |
| 5 | 22-04-2022 | 5.34 |
| 6 | 24-04-2022 | 5.45 |
| 7 | 25-04-2022 | NaN |
| 8 | 26-04-2022 | 6.17 |
| 9 | 26-04-2022 | NaN |

*图 2.22：diesel_price 数据框*

让我们使用折线图来查找缺失值。

```
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_121_0.png)

在时间序列中，我们可以使用前向填充、后向填充和滚动统计方法来填充缺失值，如下所示。

**前向填充（LOCF）：** 这是一种简单的方法，将之前的有效值携带、复制并向前替换后续的缺失值。

```
df_products["Diesel price"] = df_products["Diesel price"].ffill()
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_122_0.png)

**图 2.24：** *通过 LOCF 填充的 diesel_price*

**后向填充（NOCB）：** 这是一种简单的方法，将后续的有效值复制并替换之前的缺失值。

```
df_products["Diesel price"] = df_products["Diesel price"].bfill()
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_123_0.png)

**图 2.25：** 通过 NOCB 填充的 diesel_price

**滚动统计：** 这是一种通过聚合之前的非缺失值来填补缺失值的统计方法。我们有简单移动平均和加权移动平均（WA）技术。

**P<sub>t</sub>= (P<sub>1</sub>+ P<sub>2</sub>+ P<sub>3</sub>+ P<sub>4</sub>+ P<sub>5</sub>+ P<sub>6</sub>+.......... P<sub>t-n</sub>)/n**

```
df_products["Diesel price"] = df_products["Diesel price"].rolling(window=4).mean()
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_124_0.png)

**插值：** 这种方法假设数据点范围之间存在关系，并涉及查找和填充缺失值。这种统计方法使用过去和未来的数据点，有三种不同的方法：线性、样条和时间。

- **线性：** 基于数据点的关系和范围，估计值并统计地填充数据。

```
df_products["Diesel price-linear"]= df_products["Diesel price"].interpolate(option="linear")
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_124_1.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_125_0.png)

图 2.27：通过插值 - 线性填充的 diesel_price

- **样条：** 最小化整体曲率，估计值并统计地填充数据。

```
df_products["Diesel price-spline"]= df_products["Diesel price"].interpolate(option="spline")
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_125_1.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_126_0.png)

图 2.28：通过插值 - 样条填充的 diesel_price

- **时间：** 关注附近的点，估计值并统计地填充数据。

```
df_products["Diesel price-time"]= df_products["Diesel price"].interpolate(option="time")
df_products.plot.line()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_126_1.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_127_0.png)

**注意：** 数据清洗和准备是数据分析和高级数据分析中的一项主要活动。由于数据集中存在不同的数据类型，清洗过程非常繁琐。Python 编程语言提供了一个优秀的特性来实现处理缺失和重复数据、统一格式、分类列、数据转换和时间序列数据。

### 探索性数据分析（EDA）

EDA 是机器学习生命周期中的主要阶段之一。简单来说，它是一种统计方法，用于分析数据集特征，并使用各种数据可视化方法以丰富的统计图形形式进行可视化。

EDA 主要用于通过应用 Pandas、NumPy、统计和数据可视化库，从每一行和单元格单独或组合形式分析和理解数据集的特征。这些见解帮助我们发现图形或可视化表示中的模式、趋势和统计摘要。

EDA 过程在机器学习实施的数据准备阶段消耗了主要精力和必要步骤。

在 EDA 过程中，我们有三种不同的分析，如下所示。根据这些分析的性质，我们可以使用特定的可视化技术提取见解。

- 单变量分析
- 双变量分析
- 多变量分析

![](img/2118351f9a7fcd5d9f31c52b02964470_128_0.png)

**单变量分析：** 简单来说，单变量分析意味着处理一个变量或列。该分析展示了单列的性质，并借助直方图、折线图、散点图、箱线图、小提琴图、条形图和饼图告诉我们数据是如何分布的。

我们将使用 `diesel_price.csv` 文件中的 `diesel_price` 来探索各种图表和模式。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_products = pd.read_csv("diesel_price.csv")
```

**直方图：** 我们可以在下图中清楚地找到 `diesel_price` 的分布。

**X轴：** 是 Y 轴中值的区间。

**Y轴：** 显示值在 X 区间中出现的次数。

```
plt.hist(df_products["Diesel price"])
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_129_0.png)

**折线图：** 我们可以在下图中清楚地找到 diesel_price 的上下波动。

```
plt.plot(df_products["Diesel price"])
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_130_0.png)

**图 2.32：** *折线图中的 diesel_price*

**散点图：** 该图以图形方式描绘了数据相对于 Y 轴的分布，并显示了给定列的单个解释的分布情况。

```
plt.scatter(df_products.index, df_products["Diesel price"])
```

### 输出

**箱线图：** 该图通过四分位数以图形方式描绘数值分组。箱线图是五个数据的顺序形式摘要——最小值、第一四分位数（Q1）、中位数（Q2）、第三四分位数（Q3）和最大值。箱体从Q1延伸到Q3，中位数（Q2）处有一条线。在我们的案例中，这个Q2将高于5.0。须线从箱体边缘延伸，以显示该列数值的范围。

```python
plt.boxplot(df_products["Diesel price"])
```

### 输出

**图2.34：** *柴油价格的箱线图*

**小提琴图：** 它有助于理解变量的密度，我们可以在[图2.35](#)中观察到这一点，Y轴在5到5.5之间。

```python
plt.violinplot(df_products["Diesel price"])
```

### 输出

**双变量分析：** 与单变量分析类似，双变量分析处理两个变量或列。此分析展示了两列之间的相关性。我们应将其称为特征或属性。在数据科学和机器学习中，此技术用于在模型构建的特征选择过程中识别因变量和自变量之间的关系。

我们将借助voter list.csv进行探索，并绘制以下图表：散点图、箱线图、小提琴图和条形图。

#### 条形图

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_voterslist = pd.read_csv("voters list.csv")
sns.barplot(x='Gender',y='Age',data=df_voterslist )
sns.countplot(x='Gender',data=df_voterslist)
```

### 输出

图2.36：选民名单 – 条形图中的性别与年龄

### 箱线图

```python
sns.boxplot( x=df_voterslist["Age"], y=df_voterslist["Gender"],
data=df_voterslist, )
plt.show()
```

### 输出

图2.37：选民名单 – 箱线图中的性别与年龄

#### 小提琴图

```python
sns.violinplot(x="Gender", y="Age",
data=df_voterslist,palette='rainbow')
```

### 输出

图2.38：选民名单 – 小提琴图中的性别与年龄

#### 散点图

```python
plt.scatter(df_voterslist["Age"],df_voterslist["Gender"], c ="blue")
```

### 输出

图2.39：选民名单 – 散点图中的性别与年龄

#### 时间序列的EDA

对时间序列数据执行EDA是数据科学家和机器学习工程师的一项必备技能。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_products = pd.read_csv("diesel_price.csv")
df_products.head(10)
```

### 输出

| | Sale_Date | Diesel price | City |
|---|---|---|---|
| 0 | 16-04-2022 | 5.00 | Chennai |
| 1 | 17-04-2022 | 6.00 | Bangalore |
| 2 | 18-04-2022 | 5.60 | Delhi |
| 3 | 18-04-2022 | 5.12 | Mumbai |
| 4 | 21-04-2022 | 5.10 | Mumbai |
| 5 | 22-04-2022 | 5.34 | Chennai |
| 6 | 24-04-2022 | 5.45 | Bangalore |
| 7 | 25-04-2022 | 4.00 | Bangalore |
| 8 | 26-04-2022 | 6.17 | Chennai |
| 9 | 26-04-2022 | 4.60 | Delhi |

图2.40：柴油价格数据框

**箱线图：** 使用箱线图，我们可以分析不同城市的柴油价格。我们的观察是，德里的数值低于其他城市。

```python
sns.boxplot( x=df_products["City"], y=df_products["Diesel price"], data=df_products, )
plt.show()
```

### 输出

*图2.41：柴油价格数据框的箱线图*

**散点图：** 使用散点图，我们可以分析不同日期的柴油价格。我们的观察是，5月9日柴油价格较高，为8美元，而德里在4月16日的数值较低。

```python
plt.scatter(df_products["Diesel price"],df_products["Sale_Date"],
    c ="blue")
```

### 输出

**图2.42：** 柴油价格销售日期与价格的散点图

**条形图：** 与前面的示例类似，在条形图中绘制柴油价格销售日期与价格。

```python
sns.barplot(x='Diesel price', y='Sale_Date', data=df_products)
```

### 输出

*图2.43：柴油价格销售日期与价格的条形图*

**小提琴图：** 使用小提琴图，我们可以分析不同城市的柴油价格。我们的观察是，金奈的价格在4美元到8.6美元之间，孟买在4美元到6美元之间。

```python
sns.violinplot(x="City", y="Diesel price",
data=df_products,palette='rainbow')
```

### 输出

**图2.44：** *柴油价格销售日期与价格的小提琴图*

**注意：** 我们已经讨论了处理数据并将其以精确格式呈现以获取洞察的各种技术。探索可视化方法总能给我们带来更清晰的认识。在EDA过程中，有三种不同类型的分析——单变量、双变量和多变量分析。根据这些技术的性质，我们可以使用各种可视化技术提取洞察。

### 结论

在本章中，我们详细讨论了数据分析的目标及其好处，以及为什么Python是数据分析和数据科学方面的最佳选择。我们介绍了时间序列数据，并深入探讨了时间序列数据管理和数据生命周期管理（DLM）流程。我们涵盖了数据修复，以及关于数据清洗和准备的专门部分，包括处理缺失和重复数据、统一格式、分类列和数据转换。

详细研究了探索性数据分析，包括单变量和双变量分析。在接下来的章节中，我们将深入探讨以EDA为重点的多变量分析。我们还研究了各种数据，包括时间序列数据以及带有输出的经典示例。本章将为初学者和从业者提供对Python数据分析的扎实理解。在下一章中，我们将讨论时间序列分析的背景及其重要性，以及时间序列组成部分和AR、MA和ARMA基础的详细讲解。

### 要点回顾

在本章中，重要的是要记住一些在整个本书中都很有用且实用的要点：

- Python是一种强大的编程语言，支持大规模数据分析和数据科学项目。重要的是要理解Python是数据分析、时间序列数据和数据管理的最佳选择。
- 了解数据生命周期管理（DLM）的概念、其不同阶段及其重要性非常重要。
- 理解数据修复的意义及其重要性。
- 理解如何处理数据以及各种数据清洗过程和准备工作，以用于分析和高级分析目的，这一点至关重要。
- 探索性数据分析（EDA）和各种可视化技术以及如何将其应用于数据集的主题很重要。我们还应该学习生成各种图表和图形，以获取数据洞察，为进一步分析做准备。

## 第3章
### 时间序列分析及其组成部分

### 引言

在上一章中，我们讨论了数据分析、数据管理及其生命周期，探讨了数据修复技术及其重要性。在处理数据以及各种数据清洗过程和准备工作以用于数据分析和高级分析目的、EDA方面，本章将帮助我们理解时间序列分析的背景及其重要性。我们将通过经典示例详细讲解时间序列组成部分趋势、季节性、周期性模式和不规则性。我们将学习数据平稳性的关键测试——ADF和KPSS检验。我们还将涵盖处理时间序列分析中非平稳数据的技术以及使时间序列平稳的方法。我们将深入理解时间序列中的ACF和PACF，以及它如何帮助我们理解时间序列数据及其平稳性。

### 结构

在本章中，我们将讨论以下主题：

- 理解时间序列分析（TSA）
- 时间序列数据的重要性
- 时间序列组成部分
    - 趋势、季节性和周期性模式
- 数据平稳性检验
    - ADF检验
    - KPSS检验
- 将非平稳数据转换为平稳数据

### 时间序列数据分析

我们在*第2章：Python时间序列数据分析*中讨论了时间序列数据管理及其经典示例。现在，让我们结合一些基础知识重新回顾本章内容，并深入探讨细节。

在时间序列分析（TSA）中，数据点是按固定时间间隔从各种来源准备的序列化数据，或用于跟踪一段时间内的变化。你可以通过基于时间的不同图表来表示这些数据——时间间隔可以是分钟、小时、天、周、月和年。

时间序列分析是提取有见地的、可深入分析的统计信息，并以有意义的方式呈现的一个明确定义的步骤。

时间序列分析的数据来源遍布所有领域，并且每时每刻都在急剧增长。无数的Web应用程序通过人工干预、制造仪器生成海量数据。各种信号系统和传感器设备也在生成数据。近年来，工业物联网（IIoT）设备不断从制造设备中提取数据，甚至医疗保健、制药、银行和金融服务领域的应用程序也在生成海量数据，并将它们连同时间戳一起传输，这些都将作为时间序列数据分析来利用。从监控系统中捕获的最有价值的数据被用于时间序列分析，以预测和预报业务解决方案。

| Sale_Date | Diesel price | City |
| :--- | :--- | :--- |
| 16-04-2022 | 5 | Chennai |
| 17-04-2022 | 6 | Bangalore |
| 18-04-2022 | 5.6 | Delhi |
| 18-04-2022 | 5.12 | Mumbai |
| 21-04-2022 | 5.1 | Mumbai |
| 22-04-2022 | 5.34 | Chennai |
| 24-04-2022 | 5.45 | Bangalore |
| 25-04-2022 | 4 | Bangalore |
| 26-04-2022 | 6.17 | Chennai |
| 26-04-2022 | 4.6 | Delhi |
| 29-04-2022 | 3.2 | Delhi |
| 30-04-2022 | 5.13 | Chennai |
| 02-05-2022 | 4.99 | Chennai |
| 03-05-2022 | 5.2 | Chennai |
| 04-05-2022 | 6.08 | Bangalore |
| 05-05-2022 | 5.95 | Mumbai |
| 06-05-2022 | 5.13 | Bangalore |
| 07-05-2022 | 4.8 | Mumbai |
| 08-05-2022 | 5.1 | Bangalore |
| 09-05-2022 | 8 | Chennai |

图 3.1：示例时间序列数据

### 时间序列数据的重要性

时间序列分析的主要目标是识别时间序列变量、观测序列，并通过预测未来值来进行预测。它作为带有时间戳数据的预测和预报分析的支柱。它将是具有模式的历史数据，受不同时期变量的影响，以及过去数据如何影响未来。我们识别并展示了许多基于时间的分析及其结果，揭示了业务过去行为、成就、预测以及未来运营规划的多个阶段和优势。

![](img/2118351f9a7fcd5d9f31c52b02964470_147_0.png)

图 3.2：基于时间的分析和结果

注意：时间序列可以定义为完全依赖于时间的、定义明确的数据集合，其中时间作为独立变量（或属性）来估计因变量。它可以定义为在时间 t1, t2, t3 的变量 X1, X2, X3，用数学方程表示为 X=F(t)。

### 时间序列数据的特征和组成部分

到目前为止，我们已经讨论了时间序列数据的各个方面，在我们进行分析和应用算法之前，让我们重点关注时间序列数据的特征。在数据科学或机器学习中处理数据时，在深入预测和预报等分析范围之前，我们需要理解一些基本特征。

我们需要关注以下三个特征并理解其核心：

- 平稳性
- 趋势
- 季节性

### 平稳性

平稳性是时间序列的基本特征；顾名思义，它意味着分析是稳定的，即时间序列数据的均值和方差不随时间变化。所有引用时间序列的基础和高级时间序列数据建模都应该是**平稳的**，这将在后续章节中详细讨论。

平稳性使我们能够包含序列的时间基准频率效应，如前所述，可以是年、月、周、日、小时和分钟。

平稳性有两种类型：一种是严格平稳（或强平稳），另一种是弱平稳。

- **严格平稳性**：在此过程中，概率分布在时间上是相同的，并且当在时间上移动时分布不会改变，也称为强平稳。
- **弱平稳性**：在此过程中，均值和方差随时间变化，在时间轴上不是恒定的。也称为宽平稳（WSS）或弱平稳。

从数据的特征中推导出时间序列的组成部分，让我们讨论如下：

### 趋势

趋势描述了时间序列数据旅程中增加或减少的线性行为，最终使我们能够捕捉时间序列数据的方向，这一特征有助于更好的未来预测，并且趋势是可预测的。简而言之，它代表了时间序列形式的**持续和长期变化**。

我们可以根据数据的行为将趋势组成部分分为两种不同类型：**长期趋势**和**季节性趋势**。

- **长期趋势**：这种趋势在上升和下降方向之间波动，记录由自然（温度、降雨量和风速）、人工干预（Web应用程序访问）或自动化制造设备（物联网）生成或创建的无尽数据。它可以增加或减少顺序。
- **季节性趋势**：这通常是一种季节性模式；其中某些模式每年会在预定的时间间隔发生。让我们详细讨论这种类型。

### 季节性

季节性，这个词本身就意味着一个间隔内的模式，通常是在一年内或更短的时间内。这种特征的图形表示是钟形曲线或锯齿形可视化。季节性帮助我们预测一个好的预测模型，即季节性每年都会发生，就像节日时段一样——**圣诞节、新年、感恩节和排灯节**是季节性的很好例子，制造商和零售商已经能够妥善规划并致力于在这些节日期间提高产品产量和增加销售额。

### 时间序列数据的组成部分

当我们谈论时间序列数据的组成部分时，我们之前讨论的所有特征也属于这个组成部分，此外，还有两个主要组成部分，即周期性和不规则性，解释如下：

- **周期性**：没有固定的时间间隔，运动及其模式具有不确定性。
- **不规则性**：在短时间内出现的意外情况、事件和峰值。它可能是随机的残差波动。在国家的关键时期，必需品的成本会上升。

| | 趋势 | 季节性 | 周期性 | 不规则性 |
|---|---|---|---|---|
| 时间 | 固定时间间隔 | 固定时间间隔 | 非固定时间间隔 | 非固定时间间隔 |
| 持续时间 | 长期和短期 | 短期 | 长期和短期 | 规则/不规则 |
| 预测能力 | 可预测 | 可预测 | 具有挑战性 | 具有挑战性 |
| 可视化 | ![趋势](image1) | ![季节性](image2) | ![周期性](image3) | ![不规则性](image4) |

图 3.3：时间序列数据的特征和组成部分

**注意：** 时间序列指的是在定义的时间段内观察和记录的连续数据点。从监控系统中捕获的最有价值的数据被用于时间序列分析，以预测和预报业务解决方案。时间序列组成部分根据数据的性质进行分类。其主要组成部分是平稳性、趋势、季节性、周期性和不规则性。

在时间序列预测中，**白噪声**是一个重要概念。如果变量彼此独立且具有零均值的相同分布，则该时间序列被称为白噪声。它是一个无法预测的随机数序列。

### 平稳性与非平稳性

在时间序列分析中，数据应该是平稳的，如果不是，我们必须使它们平稳。三个主要的统计组成部分用于检查平稳性——均值、方差和协方差。有各种统计检验可用于检验时间序列数据的平稳性。非平稳性的根本原因是**均值**不是常数，**方差**随时间间隔变化，**协方差**依赖于时间。

我们有以下选项来检查平稳性：

- 可视化
- 统计
    - 时间序列数据摘要

### 时间序列数据的特定检验

*图 3.4* 展示了非平稳和平稳时间序列数据的表示。我们可以探索这两种数据模型的特征，以详细理解它们。

![](img/2118351f9a7fcd5d9f31c52b02964470_151_0.png)

*图 3.4：非平稳与平稳时间序列数据*

非平稳和平稳时间序列数据的特征如下：

- **均值：** 根据时间序列分析，均值应随时间保持恒定。
  - 平稳性 – 是，它是恒定的。
  - 非平稳性 – 否，它不是恒定的。它可能增加或减少。
- **方差：** 根据时间序列分析，数据的离散程度应随时间保持恒定。
  - 平稳性 – 是，它随时间保持恒定。
  - 非平稳性 – 否，它不是恒定的，随时间变化。
- **协方差：** 众所周知，协方差是两个变量之间的关系，每个变量都依赖于另一个。
  - 平稳性 – 离散程度与时间无关。
  - 非平稳性 – 离散程度随时间增加而趋于接近。

![](img/2118351f9a7fcd5d9f31c52b02964470_152_0.png)

*图 3.5：非平稳与平稳时间序列数据的特征*

在将时间序列数据用于进一步分析之前，我们必须检验其平稳性。
有多种统计检验可用于检查平稳性。
以下检验被广泛使用：

- 增广迪基-福勒检验
- KPSS检验

### 增广迪基-福勒检验

ADF检验是用于检查时间序列数据平稳性的广泛使用的检验，它检验数据中存在单位根的原假设，并基于以下假设。

- 原假设
  - 序列具有**单位根**，否则序列是非平稳的。
- 备择假设
  - 序列**没有单位根**，否则序列是平稳的。

这里的p值是假设检验的边际显著性和事件的概率，在时间序列数据分析的平稳性中，关于“α”有两种可能性。α= 0.05（明确的显著性水平）。

- p值 > 0.05 未能拒绝原假设
- p值 <= 0.05 接受备择假设

让我们尝试使用柴油价格数据集找出p值：

```python
### Load the library - Numpy, Panda, Statsmodels and Matplotlib
import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.tsa.stattools import adfuller
import matplotlib.pyplot as plt
%matplotlib inline
df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.head()
```

### 输出

| Sale_Date | Diesel price |
|---|---|
| 16-04-2022 | 5.00 |
| 17-04-2022 | 6.00 |
| 18-04-2022 | 5.60 |
| 18-04-2022 | 5.12 |
| 21-04-2022 | 5.10 |

*图 3.6：柴油价格数据集*

将**Sale_Date**列转换为日期格式：

```python
df_diesel_price["Sale_Date"] = pd.to_datetime(df_diesel_price["Sale_Date"], infer_datetime_format=True)
index = df_diesel_price.set_index(["Sale_Date"])
from datetime import datetime
index.head()
```

### 输出

| Sale_Date | Diesel price |
|---|---|
| 2022-04-16 | 5.00 |
| 2022-04-17 | 6.00 |
| 2022-04-18 | 5.60 |
| 2022-04-18 | 5.12 |
| 2022-04-21 | 5.10 |

*图 3.7：柴油价格数据集（日期格式化后）*

柴油价格与日期的可视化：

```python
print("\t\t\t\t***********************************")
print("\t\t\t\t Visualization of Diesel Price Vs Date ")
print("\t\t\t\t***********************************")
plt.figure(figsize=(12,5))
plt.xlabel("Sale_Date")
plt.ylabel("Diesel price")
plt.plot(index)
```

### 输出

```
]: [<matplotlib.lines.Line2D at 0x1d09e6715e0>]
```

![](img/2118351f9a7fcd5d9f31c52b02964470_156_0.png)

*图 3.8：柴油价格数据集可视化*

让我们对数据集应用迪基-福勒检验：

```python
print("***********************************")
print("Dickey-fuller Test - Result")
print("***********************************")
### calling adfuller function for diesel price with autolag='AIC'
df_adftest = adfuller(df_diesel_price["Diesel price"], autolag='AIC')
### getting output from df_adftest
dfoutput = pd.Series(df_adftest[0:4], index=['Test Statistic', 'p-value', '#lags used', 'Observation numbers for test'])
for key, value in df_adftest[4].items():
    dfoutput['critical value (%s)' % key] = value
print(dfoutput)
```

### 输出

```
***********************************
Dickey-Fuller Test - Result
***********************************
Test Statistic                    -0.859970
p-value                            0.800869
#lags used                         8.000000
Observation numbers for test      11.000000
critical value (1%)               -4.223238
critical value (5%)               -3.189369
critical value (10%)              -2.729839
dtype: float64
```

#### 观察

增广迪基-福勒检验：检验统计量值-0.859970不小于不同百分比下的临界值（1% => -4.22，5% => -3.18，10% => -2.72）。在这种情况下，我们不能拒绝原假设，并且可以得出结论：数据不是平稳的。

### KPSS检验

KPSS是用于检验时间序列是否平稳的最常见统计检验之一。与ADF类似，此检验也用于检验原假设。

在应用时间序列模型之前，这种平稳性检查是强制性的，因此此活动是为了检查给定数据集是否平稳，如果不是，则模型（AR、MA、ARMA和ARIMA）不能在非平稳时间序列数据上进行预测。

KPSS检验与ADF检验在假设方面是相反的：

- 原假设
  - 序列**没有单位根**，否则序列是平稳的。
- 备择假设
  - 序列具有**单位根**，否则序列是非平稳的。

让我们使用KPSS检查平稳性：

```python
from statsmodels.tsa.stattools import kpss
print("***************************")
print("KPSS Test - Results          ")
print("***********************************")
kpsstest = kpss(df_diesel_price["Diesel price"], regression="c", nlags="auto")
kpss_output = pd.Series(kpsstest[0:3], index=["Test Statistic", "p-value", "#Lags Used"])
for key, value in kpsstest[3].items():
    kpss_output["Critical Value (%s)" % key] = value
print(kpss_output)
```

### 输出

```
***********************************
KPSS Test - Results
***********************************
Test Statistic            0.195304
p-value                   0.100000
#Lags Used                0.000000
Critical Value (10%)      0.347000
Critical Value (5%)       0.463000
Critical Value (2.5%)     0.574000
Critical Value (1%)       0.739000
dtype: float64
```

#### 观察

检验统计量为0.195304
临界值（10%）为0.34700，（5%）为0.463000，（2.5%）为0.574000
p值为0.1
检验统计量 < 临界值
p值 > 0.05。
根据结果，不能拒绝原假设。因此，序列是平稳的。

**注意：** 时间序列数据应该是平稳的，如果不是，我们必须使其平稳。
非平稳的根本原因是什么？数据本身有三个主要的统计组成部分，即均值、方差和协方差。均值可能不是恒定的，方差可能随时间间隔变化，协方差可能依赖于时间。
我们如何检查这种平稳性？答案很简单，使用像ADF和KPSS这样的统计检验来测试可用数据是否平稳。ADF检验数据中存在单位根的原假设，而KPSS检验与ADF检验在假设方面是相反的，显然，我们正在检验原假设和备择假设以定义数据是平稳还是非平稳。

### 将非平稳数据转换为平稳数据

到目前为止，我们已经讨论了如何执行统计检验来检查平稳性，并使用了柴油价格及其可视化作为示例以更好地理解。现在让我们讨论如何将给定数据集的非平稳转换为平稳，以便在后续阶段应用时间序列建模。
要将非平稳转换为平稳，我们有三种不同的转换方法，如下所列：

- 差分
- 去趋势
- 变换

### 差分

这是一种通过计算序列中连续项之间的差值来转换时间序列数据集的方法，它消除了序列中变化的均值，并用于消除序列对时间的依赖性。这种方法稳定了时间序列的含义，在此转换过程中减少了趋势和季节性的结构。我们可以将一阶差分写成如下形式：

```
Y_t = Y_t - Y_{t-1}
```

如前所述，其中Y_t = 随时间变化的值。
同样，我们可以定义**季节性差分**，它被计算为当前观测值与先前观测值之间的差值：

```
Y_t = Y_t - Y_{t-n}
```

让我们尝试使用我们的柴油价格数据集来实现这一点：

df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.head()
df_diesel_price["Sale_Date"]=pd.to_datetime(df_diesel_price["Sale_Date"],infer_datetime_format=True)
index=df_diesel_price.set_index(["Sale_Date"])
df_diesel_price["Sale_Date"].plot()

![](img/2118351f9a7fcd5d9f31c52b02964470_160_0.png)

图 3.9：差分前柴油价格数据集的可视化

```
df_diesel_price["Sale_Date"] = df_diesel_price["Sale_Date"] - df_diesel_price["Sale_Date"].shift(1)
df_diesel_price["Sale_Date"].plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_161_0.png)

图 3.10：差分后柴油价格数据集的可视化

### 去趋势

顾名思义，就是移除数据中的趋势。此过程的主要原因是为了更容易地观察给定时间序列数据中的子趋势，并识别这些子集是季节性趋势还是周期性趋势。在此去趋势过程中，我们可以通过去趋势或模型拟合来进行。

![](img/2118351f9a7fcd5d9f31c52b02964470_161_1.png)

图 3.11：柴油价格去趋势

### 通过差分方法去趋势

在此方法中，我们将创建一个新数据集，简单地获取当前观测值与前一个观测值之间的差值。

$Y'_t = Y_t - Y_{t-1}$

图 3.12 展示了如何使用差分对时间数据序列进行去趋势。

| Sale_Date | Diesel price | Detrend by a differencing |
| :--- | :--- | :--- |
| 16-04-2022 | 5 | 0 |
| 17-04-2022 | 6 | 1 |
| 18-04-2022 | 5.6 | -0.4 |
| 18-04-2022 | 5.12 | -0.48 |
| 21-04-2022 | 5.1 | -0.02 |
| 22-04-2022 | 5.34 | 0.24 |
| 24-04-2022 | 5.45 | 0.11 |
| 25-04-2022 | 4 | -1.45 |
| 26-04-2022 | 6.17 | 2.17 |
| 26-04-2022 | 4.6 | -1.57 |
| 29-04-2022 | 3.2 | -1.4 |
| 30-04-2022 | 5.13 | 1.93 |
| 02-05-2022 | 4.99 | -0.14 |
| 03-05-2022 | 5.2 | 0.21 |

图 3.12：通过差分方法去趋势后的柴油价格数据集

```
df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.head()
```

| Sale_Date | Diesel price | Detrend by a differencing |
|---|---|---|
| 0 | 16-04-2022 | 5.00 | 0.00 |
| 1 | 17-04-2022 | 6.00 | 1.00 |
| 2 | 18-04-2022 | 5.60 | -0.40 |
| 3 | 18-04-2022 | 5.12 | -0.48 |
| 4 | 21-04-2022 | 5.10 | -0.02 |

图 3.13：通过差分方法去趋势后的柴油价格数据框

让我们绘制柴油价格：

```
df_diesel_price["Diesel price"].plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_163_0.png)

图 3.14：柴油价格图

让我们绘制通过差分方法去趋势后的柴油价格：

```
df_diesel_price["Detrend by a differencing"].plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_164_0.png)

### 通过模型拟合方法去趋势

在此方法中，我们将创建一个新数据集，使用线性回归模型为数据集中的每个观测值获取预测值，并计算观测值（原始值）与线性回归模型预测值之间的差值作为去趋势数据。

```
import numpy as np
import pandas as pd
import seaborn as sns
import warnings
import matplotlib.pyplot as plt
import seaborn as sns
import statsmodels.api as sm
warnings.filterwarnings('ignore')
```

```
from sklearn.linear_model import LinearRegression
df_diesel_price = pd.read_csv("diesel_price.csv")
```

向现有数据框添加 1 个滞后项，创建一列并应用简单的线性回归算法：

```
df_diesel_price['Lag_1'] = df_diesel_price['Diesel price'].shift(1)
X = df_diesel_price.loc[:, ['Lag_1']]
X.dropna(inplace=True)
y = df_diesel_price.loc[:, 'Diesel price']
y, X = y.align(X, join='inner')
model = LinearRegression()
model.fit(X, y)
y_pred = pd.Series(model.predict(X), index=X.index)
```

你可以参考 [图 3.13](Figure 3.13)：*通过差分方法去趋势后的柴油价格数据框*，在合并新的预测列后，数据框如下所示：

| Sale_Date | Diesel price | Detrend by a differencing | Predicted values |
| :--- | :--- | :--- | :--- |
| 2022-04-16 | 5.00 | 0.00 | 5.26 |
| 2022-04-17 | 6.00 | 1.00 | 6.09 |
| 2022-04-18 | 5.60 | -0.40 | 5.76 |
| 2022-04-18 | 5.12 | -0.48 | 5.36 |
| 2022-04-21 | 5.10 | -0.02 | 5.35 |

*图 3.16：通过模型拟合方法去趋势后的柴油价格图*

```
df_diesel_price["Detrend After Predicted"].plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_166_0.png)

**图 3.17：** 通过模型拟合方法去趋势后的柴油价格图

[图 3.18](Figure 3.18) 展示了如何将非平稳转换为平稳：

![](img/2118351f9a7fcd5d9f31c52b02964470_167_0.png)

图 3.18：将非平稳转换为平稳

### 变换

在此技术中，对时间序列数据应用某些变换，如下所示：

- 幂变换
- 对数变换
- 平方根
- 立方根

**幂变换：** 平方根变换和对数变换属于一类称为幂变换的变换。

**平方根：** 这是一种直接的方法，对柴油价格列应用 NumPy sqrt 函数。

```
#Transformation - Square Root
df_log=np.sqrt(df_diesel_price["Diesel price"])
```

```
df_diff_diesel_price=df_log.diff().dropna()
```

应用平方根后的新数据框：

```
df_diff_diesel_price.head(5)
1    0.213422
2   -0.083058
3   -0.103690
4   -0.004424
5    0.052526
Name: Diesel price, dtype: float64
```

**注意：5 的平方根是 0.213422**

让我们绘制 df_diff_diesel_price：

```
df_diff_diesel_price.plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_168_0.png)

*图 3.19：变换 - 平方根图（将非平稳转换为平稳）*

**对数变换：** 这是一种直接的方法，对柴油价格列应用对数函数。这里，每个变量 x 被替换为 log(x)，并绘制折线图和直方图。

```
from matplotlib import pyplot
from math import exp
from numpy import log
print("\t\t\t**************************************************")
print("\t\t\t    Before and After Log - Transformation")
print("\t\t\t              Data Distribution")
print("\t\t\t**************************************************")
fig, ax = plt.subplots(2, 2)
### line plot
ax[0,0].plot(df_diesel_price["Diesel price"])
ax[0, 0].set_title('Before Transformation')
### histogram
ax[0,1].hist(df_diesel_price["Diesel price"])
ax[0,1].set_title('Before Transformation - Hist')
ax[1,0].plot(log(df_diesel_price["Diesel price"]))
ax[1,0].set_title('After Log Transformation')
### histogram
ax[1,1].hist(log(df_diesel_price["Diesel price"]))
ax[1,1].set_title('After Log Transformation - Hist')
#plotting the graphs in grid format
for axf in ax.flat:
    axf.set(xlabel='x-label', ylabel='y-label')
for axf in ax.flat:
    axf.label_outer()
```

下图展示了用于查看数据原始分布和对数变换后分布的图表。

```
**************************************************
Before and After Log - Transformation
Data Distribution
**************************************************
```

![](img/2118351f9a7fcd5d9f31c52b02964470_170_0.png)

**图 3.20：** 对数变换 - （将非平稳转换为平稳）和直方图

**立方根：** 这也与变量中的对数和平方根变换非常相似。

```
print("\t\t\t***************************************************")
print("\t\t\t      Before and After Cube root - Transformation")
print("\t\t\t***************************************************")
fig, ax = plt.subplots(2, 2)
### line plot
ax[0,0].plot(df_diesel_price["Diesel price"])
ax[0,0].set_title('Before Transformation')
### histogram
ax[0,1].hist(df_diesel_price["Diesel price"])
ax[0,1].set_title('Before Transformation - Hist')
ax[1,0].plot(np.cbrt(df_diesel_price["Diesel price"]))
ax[1,0].set_title('After Log Transformation')
### histogram
ax[1,1].hist(np.cbrt(df_diesel_price["Diesel price"]))
ax[1,1].set_title('After Cube Root Transformation - Hist')
#plotting the graphs in grid format
for axf in ax.flat:
    axf.set(xlabel='x-label', ylabel='y-label')
for axf in ax.flat:
    axf.label_outer()
```

下图展示了用于查看数据原始分布和立方根变换后分布的图表。

![](img/2118351f9a7fcd5d9f31c52b02964470_171_0.png)

**图 3.21：** 立方根变换 - （将非平稳转换为平稳）和直方图

**注意：** 在时间序列分析中，将非平稳数据转换为平稳数据是一项强制性任务，我们有三种不同的方法来将数据转换为平稳状态。差分法和去趋势法——使用差分方法，模型拟合法。变换法包括幂变换（对数变换和平方根变换）以及立方根变换。

在我们探讨AR、MA和ARMA模型之前，你应该理解相关函数。

- 自相关函数（ACF）
- 偏自相关函数（PACF）

### 自相关函数（ACF）

它衡量给定时间序列数据与该时间序列数据在不同间隔上的滞后版本之间的关联程度。简单来说，就是时间序列数据中两个值之间的相关系数。对于白噪声样本，除了0阶滞后外，所有滞后阶数的系数值都近似为0。该函数关于正负滞后是对称的。

```python
from statsmodels.graphics.tsaplots import plot_acf
plot_acf(df_diesel_price["Diesel price"])
plt.show()
plot_acf(df_diesel_price["Diesel price"], lags=30)
plt.show()
```

下图展示了自相关函数（ACF）的绘图：

![](img/2118351f9a7fcd5d9f31c52b02964470_173_0.png)

*图 3.22：柴油价格的ACF*

[图 3.23](Figure 3.23) 展示了30阶滞后的自相关函数（ACF）绘图：

![](img/2118351f9a7fcd5d9f31c52b02964470_174_0.png)

图 3.23：柴油价格30阶滞后的ACF

### 偏自相关函数（PACF）

偏自相关函数比自相关函数更难理解一些，它衡量的是平稳时间序列与其自身滞后值之间的偏相关性。它反映了时间序列中一个观测值与之前时间步的观测值之间的关系，并剔除了中间观测值的影响。

```python
from statsmodels.graphics.tsaplots import plot_pacf
plt.rc("figure", figsize=(8,5))
plot_acf(df_diesel_price["Diesel price"])
pyplot.show()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_175_0.png)

图 3.24：柴油价格10阶滞后的PACF

### 结论

在本章中，我们详细讨论了时间序列分析及其重要性。我们探讨了各种时间序列组成部分——趋势、季节性和周期性模式——以及它们之间的比较。深入研究了平稳和非平稳时间序列数据，以及影响其特征的因素和检验方法ADF与KPSS，并附有经典示例。

我们使用样本数据集及其可视化，尝试了将非平稳时间序列转换为平稳时间序列的各种技术——差分、去趋势和变换。我们还介绍了ACF和PACF，以及如何通过标准示例和输出结果来处理时间序列数据。

本章将为理解时间序列数据及其组成部分、特征，以及分析数据并将其转换为平稳形式的各种技术提供坚实的基础。

在下一章中，我们将讨论时间序列分析和预测的机遇与范围，以及它在商业和工业中的益处，例如零售业的价格预测、医疗保健领域的诊断和用药规划预测。我们还将讨论网络安全中的异常检测和汽车行业的预测性维护。本章还涵盖了时间序列预测的挑战和主要缺点。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

- 通过经典示例理解时间序列分析及其重要性。
- 时间序列组成部分根据数据的性质进行分类。其主要组成部分是平稳性、趋势、季节性、周期性和不规则性。
- 非平稳性的根本原因是什么，给定数据中的统计组成部分**均值、方差和协方差**是什么。
- 使用**ADF**和**KPSS**等统计检验来检查平稳性技术，以评估给定数据是否平稳。
- ADF检验评估数据中存在单位根的原假设，而KPSS检验在假设方面与ADF检验相反。
- 我们通过ADF和KPSS检验原假设（H0）和备择假设（HA），以定义数据是平稳还是非平稳。
- 在时间序列分析中，将非平稳数据转换为平稳数据是一项强制性任务。我们有三种不同的方法来将数据转换为平稳状态。差分法和去趋势法——使用差分方法，模型拟合法。变换法包括幂变换（对数变换和平方根变换）以及立方根变换。

## 第4章

### 时间序列分析与预测在各行业中的机遇

### 引言

在上一章中，我们非常详细地讨论了时间序列分析的背景及其重要性。我们通过经典示例，深入理解了时间序列的组成部分：趋势、季节性、周期性模式和不规则性。我们使用ADF和KPSS技术测试了数据的平稳性，探讨了将非平稳过程转换为平稳过程的技术，以及理解时间序列中的ACF和PACF，及其如何帮助理解时间序列数据及其平稳性视角。本章将帮助我们理解时间序列分析和预测在商业和工业中的机遇与范围，时间序列分析在预测中的益处，零售业的需求预测和价格预测，医疗保健领域的疾病诊断和用药规划预测，以及异常检测——网络安全、预测性维护，还有时间序列预测的挑战和主要缺点。

### 结构

在本章中，我们将讨论以下主题：

- 时间序列分析与预测（TSA&F）的机遇与范围
- 时间序列分析在预测中的范围与益处
- 时间序列预测的挑战与主要缺点
- TSA&F案例研究
    - 零售业的价格预测
    - 医疗保健领域的诊断预测
    - 预测性维护与异常检测

#### TSA&F的机遇与范围

时间序列分析和预测是基于历史时间戳数据的最佳机遇。它涉及通过历史时间序列分析构建时间序列分析和模型，以驱动未来的决策策略。

TSA&F的机遇广泛且无限。以下领域正在利用其历史数据以获取益处并增强商业机会：

- 业务发展及其流程
- 医疗保健与医疗器械
- 银行与金融服务
- 天气预报与安全测量
- 制造流程与质量控制
- 零售产品、服务与预测
- 市场营销与销售分析及预测
- 预算与经济增长预测
- 订单管理与库存预测
- 社交媒体分析与预测

#### TSA&F的机遇

![](img/2118351f9a7fcd5d9f31c52b02964470_179_0.png)

*图 4.1：TSA&F的机遇*

本章将从范围和用例的角度，探讨前述列表中一些主要领域的TSA&F功能模型和实现。

良好的预测依赖于干净、带时间戳的数据，并能识别历史数据中的真实趋势和模式。分析师可以区分随机波动和异常值，并能将真正的洞见与季节性变化区分开来。时间序列分析的主要目标是展示基于数据的结果以及数据随时间的变化，数据的变化为我们指明了正确的方向，并引导我们进行合适的预测。

有许多类型的TSA&F技术可用，如下所示：

- 自回归（AR）
- 移动平均（MA）
- 自回归移动平均（ARMA）
- 自回归积分移动平均（ARIMA）
- 季节性自回归积分移动平均（SARIMA）

![](img/2118351f9a7fcd5d9f31c52b02964470_180_0.png)

#### 价格预测的范围

让我们了解价格预测是如何工作的。
我们知道机器学习模型在价格预测过程中同时使用数据分析和算法。
在数据分析中，我们研究历史数据中的价格，以及各个国家的经济增长率和其他密切相关因素，并制定一个近似的价格值。
所有这些步骤都考虑了各种内部和外部因素，包括季节和需求，并从中试图找出消费者最可能购买什么。这可能是任何东西，比如家庭用品、在特定区域购买房屋、喜欢的汽车、摩托车、服装选择、食物和电影票。

根据消费者的选择，价格将在所有行业中被确定。

![](img/2118351f9a7fcd5d9f31c52b02964470_181_0.png)

**图 4.3：** *价格预测的范围*

在机器学习过程中，我们可以使用回归分析，无论是单变量还是多变量线性回归。在这里，我们预测的是一个自变量与一个或多个因变量之间的关系。其中价格是自变量，其他变量是因变量。自动化价格预测旨在开发一个模型，该模型能够在任何时间点无需任何人工输入即可找到最佳价格点。如果您正在寻找一种基于数据的可靠定价策略，那么这就是适合您的方法。

### 价格预测中预测的好处：

- 更好地了解消费者群体
- 增加公司收入和边际利润
- 了解竞争对手的优势和劣势
- 预测财务风险并缓解相关流程
- 根据消费者对产品和服务的反应来差异化定价

### 医疗诊断中预测的范围

在医疗保健行业，*健康预测*具有极高的价值，其最大需求是预测任何诊所的住院和门诊患者的未来健康事件或情况，从而为健康服务和医疗保健需求提供价值。

除了来自真实来源的可信赖和可靠数据，以及为特定健康状况的预测选择正确的分析工具和技术并保持一致性外，还需要处理和实施健康预测。

创建*机器学习*模型并通过诊所和医院的个性化治疗和医疗建议提供远程医疗流程和服务的机会，可以降低风险并为患者提供适当的治疗。

![](img/2118351f9a7fcd5d9f31c52b02964470_183_0.png)

图 4.4：医疗诊断中预测的范围

健康预测描述了保障健康所必需的主要问题，这些问题是基于健康数据的属性以及分类和期望，这些因素影响着健康预测方法和治疗选择。请记住，没有单一的方法来推导健康预测方法，因为它取决于多种因素，因此通常接受并遵循多种方法来预测特定的健康状况。对于映射健康预测方法和通常应用于医疗保健问题和挑战的特定方法，没有确定的时间框架。

### 医疗保健中预测的好处：

- 为以患者为中心的服务提供高质量和持续的医疗服务
- 提供保护性和无风险的护理，诊断准确率高
- 通过洞察驱动的方法大幅改进诊断和服务
- 显著提高运营能力和成本效益
- 为个体人群提供个性化和定制化的医疗服务

### 预测性维护的范围

在制造业中，确定设备的状况和性能是主要活动，这就是所谓的预测性维护；在这里，设备被评估何时应进行维护。因此，它最大限度地减少了意外的设备停机时间，延长了设备生命周期，降低了维护成本，响应了工作订单管道并加强了供应链等等。

我们知道工业革命在过去许多年已经到来，现在我们都处于工业4.0时代，即智能工厂、自主系统、物联网、工业物联网和机器学习赋能的时代。由于这种赋能，制造业的预测性维护、生产力和质量都得到了很大提高。

### 连接点

![](img/2118351f9a7fcd5d9f31c52b02964470_185_0.png)

*图 4.5：制造业中的连接点*

在机械设备中使用物联网或工业物联网传感器，并通过可编程接口控制器实现从这些传感器收集结果数据，数据以时间序列顺序收集和存储。借助数据分析生命周期，数据经过预处理、清理、分析，并应用于建模技术，然后提取洞察和预测，这些洞察和预测用于提供必要的维护决策。

分析决定性地帮助我们获得有关设备及其整体状态的更多信息、洞察和预测。这将帮助制造车间运营团队在制造工厂发生意外异常之前确定设备的运行状况，并防止意外损失，从而提高服务和设备的质量。

预防性维护的主要目标是减少资产退化、减少停机时间和降低维护成本。
预防性维护是计划性维护，旨在提高公司资产、设备和基础设施的生存能力。它是维护设备或系统以防止故障的过程。该过程涉及一般维护，如清洁、润滑、更换和维修。
制造业中最广泛使用的传感器是热传感器和振动计。这些传感器与服务器设施一起安装在设备上，当设备通风口有过热危险时提供自动警报。振动计连接到离心泵电机上，根据历史数据识别加速度的异常峰值。

### 预测性维护系统

![](img/2118351f9a7fcd5d9f31c52b02964470_186_0.png)

图 4.6：预测性维护系统

### 预测性维护的好处：

- 高质量且面向服务的单个设备，性能得到改进
- 保护性和无风险的设备，具有高绩效
- 防止设备故障并减少维护停机时间
- 降低备件成本并改善供应链管理
- 提高运营和维护效率

### TSA&F 的挑战

任何技术或技术在处理不可预测和不确定的情况时都有其局限性和挑战，就机器学习中的时间序列预测技术而言，也不例外。
对于何时应该或不应该使用时间序列分析和预测，没有明确的规则；这完全取决于数据和您能支持的模型。我们必须记住，并非所有机器学习模型都适用于每个数据集。此外，对于问题陈述和提出问题并获得答案的能力，数据分析和机器学习团队必须清楚地理解并选择时间序列分析和预测。
无论在任何领域，TSA&F 的主要挑战如下：

- **数据充分性和准确性：** 对于 TSA&F，我们肯定需要大量数据来获得准确性，因此数据收集是一项繁琐的任务。如果手头的数据量不够大，那么准确性可能就值得怀疑。
- **假设：** 由于我们考虑的是任何预测方法的历史数据，这会导致假设或粗略计算。这种方法在最坏的情况下会使我们的预测不准确。
- **数据敏感性和异常值：** 有时历史数据中可能存在敏感的异常值，我们不可避免地需要将其从数据集中移除并继续使用，因为它可能会影响我们的分析和预测结果。
- **更多的测试和训练：** 与其他数据源和问题陈述相比，TSA&F 可能需要更多的数据和精力来测试和训练模型。

![](img/2118351f9a7fcd5d9f31c52b02964470_188_0.png)

*图 4.7：TSA&F 的挑战*

### 案例研究

这里解释一些关于 TSA&F 的案例研究。

#### 零售业中的价格预测和用例

每个商业领域都必须在这个巨大的市场需求中找到一种可持续发展的方式，并与其他竞争对手保持高度竞争力。客户倾向于坚持使用特定产品，这是因为市场上提供的产品和服务列表中有多种好处和选择可供挑选。这可能是因为价格降到了他们的预算范围内，他们可以轻松地从市场（无论是实体店还是在线商店）获得这些产品，并享受额外的优惠和返现选项。

但零售商和卖家必须提供尽可能优惠的价格，同时保证所需的利润价格预测；这应该是一个对公司具有竞争力的价格，并能满足所有市场需求。

价格预测是任何行业，特别是零售业中的主要工作之一。这个关键因素与在高度竞争的市场中增加客户对产品的参与度以及对制造商和生产商的忠诚度成正比。

产品的价格应反映商品和服务的价格，使用从内部历史数据中收集的与早期销售相关的精确数据，并用于预测预期销售。客户更有可能信任产品和公司的业务流程。

数据分析和机器学习帮助我们使用各种工具和技术来预测价格。价格预测使用不同的算法，根据产品的特性、需求和趋势来分析其在市场中的产品和服务。最终，机器学习模型预测并推荐价格，以在不同层面上吸引客户并最大化销售额。我们将在接下来的章节中讨论本章的理论部分，并深入探讨技术实现。

三种基本的价格预测类型如下：

- 定性技术
- 时间序列分析与预测
- 因果模型

我们有一系列经过验证的高级技术可用于预测，如下所示，大多数行业都在使用它们。我们将在接下来的章节中详细讨论所有TSA&F技术。

### 让我们讨论如何为价格预测创建工作流程：

这种价格预测也称为**预测性定价**或**价格预测**。通常，这对我们大多数人来说可能是持怀疑态度的。因此，请记住，价格预测是对当前情况下客户对预期产品和服务需求数量的估计，以及在一段时间内提供的销售或服务将是季节性和常规性的。在预测市场上任何高需求产品的价格时，所有这些因素都必须考虑在内。

![图4.8：零售中的价格预测及用例](img/2118351f9a7fcd5d9f31c52b02964470_190_0.png)

这还将包括产品成本以及公司推导出的估计利润。
要构建工作流程，以下是您需要处理并创建价格预测的典型步骤：

- 收集历史数据需求和销售报告（数据集）
- 列出产品和服务
- 估算当前市场对产品和服务的需求
- 确定产品或服务的成本
- 使用所需步骤建立机器学习流程（此流程在所有用例中通用）

![图4.9：用于预测的机器学习生命周期流程](img/2118351f9a7fcd5d9f31c52b02964470_191_0.png)

### 探索性数据分析和平稳性分析

在[第2章，用于时间序列数据分析的Python](第2章，用于时间序列数据分析的Python)和[第3章，时间序列分析及其组成部分](第3章，时间序列分析及其组成部分)中，我们详细讨论了时间序列分析和数据平稳性测试方法的各个方面，将非平稳过程转换为平稳过程，以及大量的示例代码和可视化。
给定的柴油价格数据集如[图4.10](图4.10)所示，我们对此非常熟悉。预测将由与日期相关的历史数据决定。

| 销售日期 | 柴油价格 |
|---|---|
| 2022-04-16 | 5 |
| 2022-04-17 | 6 |
| 2022-04-18 | 5.6 |
| 2022-04-18 | 5.12 |
| 2022-04-21 | 5.1 |
| 2022-04-22 | 5.34 |
| 2022-04-24 | 5.45 |
| 2022-04-25 | 4 |
| 2022-04-26 | 6.17 |
| 2022-04-26 | 4.6 |
| 2022-04-29 | 3.2 |

*图4.10：柴油价格数据集*

将线性回归算法应用于给定数据集后，每一行的预测价格结果将如[图4.11](图4.11)所示。

| 销售日期 | 柴油价格 | 预测值 |
|---|---|---|
| 2022-04-16 | 5 | 5.26 |
| 2022-04-17 | 6 | 6.09 |
| 2022-04-18 | 5.6 | 5.76 |
| 2022-04-18 | 5.12 | 5.36 |
| 2022-04-21 | 5.1 | 5.35 |
| 2022-04-22 | 5.34 | 5.55 |
| 2022-04-24 | 5.45 | 5.64 |
| 2022-04-25 | 4 | 4.43 |
| 2022-04-26 | 6.17 | 6.24 |
| 2022-04-26 | 4.6 | 4.93 |
| 2022-04-29 | 3.2 | 3.76 |

*图4.11：包含预测列的柴油价格数据集*

**价格预测系统的优势：**

- 使用数据科学技术在单一位置分析多个数据源并提取洞察和关联性
- 以高精度改进价格预测和利润率
- 理解产品和服务的价格波动
- 机器学习算法有助于定期观察价格波动并预测价格

### 医疗保健领域的诊断预测及用例

在上一节中，我们讨论了零售领域的价格预测以及柴油价格预测。现在，医疗保健领域的诊断预测是TSA&F方面的另一个主要优势。让我们将经典用例引入医疗保健领域。

在医疗保健行业，随着人类寿命在个体和群体水平上的延长，数据分析和机器学习技术已经发生了潜在的重大变革。本质上，它以趋势和模式的形式识别洞察，帮助我们更快地诊断和预防疾病，提高患者的生活质量和宝贵的护理。

在医疗保健领域，需要借助大量周期性和趋势的时间序列方法进行准确的预测。很可能，ARIMA通常用于短期预测。因此，为了进一步扩展预测并提高准确性，提出的混合模型整合了**ARIMA**和**自适应滤波**方法。这里，首先使用ARIMA模型识别给定时间序列数据的趋势及其模型参数。然后，通过自适应滤波方法对这些参数进行校正以减少噪声。

![图4.12：使用逻辑回归进行医疗保健诊断](img/2118351f9a7fcd5d9f31c52b02964470_195_0.png)

我们知道，我们吃的食物被分解成多个层次的葡萄糖，这些葡萄糖会释放到血液中。当血糖水平升高时，表明你的胰腺释放胰岛素，这可能会使患者的生命面临危险问题的风险，包括中风、视力、肾脏和心脏疾病。

对于我们的用例，我们将使用`diabetes_analysis.csv`文件。在此分析中，让我们仅考虑几列，并使用逻辑回归预测患者是否患有糖尿病。

| 怀孕次数 | BMI | 皮肤厚度 | 胰岛素 | 葡萄糖 | 血压 | 年龄 | 葡萄糖 | 糖尿病 |
|---|---|---|---|---|---|---|---|---|
| 6 | 33.6 | 35 | 0 | 148 | 72 | 50 | 148 | 1 |
| 1 | 26.6 | 29 | 0 | 85 | 66 | 31 | 85 | 0 |
| 8 | 23.3 | 0 | 0 | 183 | 64 | 32 | 183 | 1 |
| 1 | 28.1 | 23 | 94 | 89 | 66 | 21 | 89 | 0 |
| 0 | 43.1 | 35 | 168 | 137 | 40 | 33 | 137 | 1 |

*图4.13：diabetes_analysis.csv 数据框*

在删除列之前，让我们了解所有列之间的关系，下面的热力图显示，葡萄糖和糖尿病之间存在高度相关性（0.49）：

![图4.14：diabetes_analysis.csv 数据框热力图](img/2118351f9a7fcd5d9f31c52b02964470_196_0.png)

因此，移除相关性较低的列，保留数据框中的其余列：

| | 葡萄糖 | 血压 | 年龄 | 糖尿病 |
|---|---|---|---|---|
| 0 | 148.0 | 72.0 | 50 | 1 |
| 1 | 85.0 | 66.0 | 31 | 0 |
| 2 | 183.0 | 64.0 | 32 | 1 |
| 3 | 89.0 | 66.0 | 21 | 0 |
| 4 | 137.0 | 40.0 | 33 | 1 |
| ... | ... | ... | ... | ... |
| 763 | 101.0 | 76.0 | 63 | 0 |
| 764 | 122.0 | 70.0 | 27 | 0 |
| 765 | 121.0 | 72.0 | 30 | 0 |
| 766 | 126.0 | 60.0 | 47 | 1 |
| 767 | 93.0 | 70.0 | 23 | 0 |

**图 4.15：** 删除列后的 diabetes_analysis 数据框

分析各列，并使用随机森林分类器找出列集合中重要特征的诊断信息。

![](img/2118351f9a7fcd5d9f31c52b02964470_198_0.png)

**图 4.16：** *diabetes_analysis 中的重要特征*

完成所有这些分析后，你将得到如下预测结果，这有助于我们理解散点图可视化，你可以对应理解蓝色和橙色分别代表实际值和预测值。

```
array([0, 0, 1, 0, 1, 1, 1, 0, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0,
       1, 1, 0, 1, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0,
       0, 1, 0, 0, 1, 1, 0, 0, 0, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0,
       0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 1,
       1, 0, 0, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 1, 0, 0, 1,
       0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1,
       1, 0, 0, 1, 0, 0, 0, 1, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
       1, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 1, 1,
       1, 0, 1, 0, 1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0], dtype=int64)
```

**图 4.17：** *diabetes_analysis 预测结果*

*图 4.18* 展示了 diabetes_analysis 的预测结果：

![](img/2118351f9a7fcd5d9f31c52b02964470_199_0.png)

*图 4.18：散点图中的 diabetes_analysis 预测结果*

当然，我们可以使用以下机器学习模型来预测患者是否患有糖尿病：

- 决策树分类器
- AdaBoost 分类器
- 梯度提升分类器
- K-近邻分类器

### 医疗诊断中预测的好处：

- 糖尿病的早期预测有助于改善治疗
- 实验结果和糖尿病预测显示出很高的准确率
- 预测有助于我们对糖尿病类型进行分类并选择适当的治疗方法
- 研究人员有机会比较和区分患者的血糖水平，并监测器官功能。

### 预测性维护和异常检测用例

在制造业中，确定设备的状况和性能是主要活动；这就是所谓的预测性维护。有各种组件和参数帮助我们监控每项性能。

- 振动传感器
- 声音传感器
- 电流传感器
- 热传感器

![](img/2118351f9a7fcd5d9f31c52b02964470_200_0.png)

**图 4.19：** 制造业传感器

机器学习流程的预测性维护和异常检测在图 4.20 的框图中进行了说明。这与其他机器学习生命周期过程非常相似。观察连接到电机的传感器发出的声音并发现异常：

![](img/2118351f9a7fcd5d9f31c52b02964470_200_1.png)

**图 4.20：** 机器学习流程的预测性维护和异常检测

图 4.21 描绘了在电机中观察到的异常：

![](img/2118351f9a7fcd5d9f31c52b02964470_201_0.png)

**图 4.21：** 电机中的异常观察

这里我们有振动传感器的读数和以秒为单位的时间观察。我们可以看到在第 45 秒出现了一个峰值，传感器的读数为 2.5 Hz，这是一个异常。

![](img/2118351f9a7fcd5d9f31c52b02964470_202_0.png)

**图 4.22：** *振动与时间的可视化*

这里我们有温度传感器的读数和以秒为单位的时间观察。我们可以看到在第 80 分钟出现了一个峰值，温度传感器的读数为 35°C。

![](img/2118351f9a7fcd5d9f31c52b02964470_203_0.png)

**图 4.23：** 温度与时间的可视化

同样，我们可以绘制其他参数的图表，并衡量制造工厂中设备的性能。

### 预测性维护和异常检测的好处：

- 定期监控设备性能和健康状况
- 从可视化中清晰地捕捉到异常检测
- 减少维护停机时间和成本

### 结论

在本章中，我们讨论了各个行业的时间序列分析和预测机会。我们理解了时间序列分析与预测的机遇和范围。我们对使用柴油销售进行价格预测及其成果和效益、使用糖尿病进行医疗诊断预测及其在医疗行业的效益，以及制造业中的预测性维护进行了详细的研究，同时还探讨了时间序列分析与预测面临的挑战。

我们尝试了来自不同领域的各种案例研究：价格预测、医疗诊断预测、预测性维护和异常检测。

本章将提供对时间序列分析和预测机会及其执行的扎实理解。

在下一章中，我们将了解时间序列中的统计推断及其特性，探索时间序列的幂变换、对数变换和 Box-Cox 变换的形状。我们还将探索预测指标，并理解朴素预测、单变量模型和多变量模型。

### 要点回顾

在本章中，重要的是要记住以下几点，这些内容将在本书中随时用到：

- 各个行业的时间序列分析和预测机会
    - 医疗保健和医疗仪器
    - 制造流程和质量控制
    - 零售产品、服务和预测
- 范围
    - 价格预测及其效益
    - 医疗诊断预测及其效益
    - 预测性维护
- 时间序列分析与预测面临的挑战
- 各种案例研究
    - 零售中的价格预测
    - 医疗诊断预测
    - 预测性维护和异常检测

## 第 5 章

### 探索时间序列分析和预测的各个方面

### 引言

在上一章中，我们详细讨论了各个行业的时间序列分析和预测机会。详细的研究范围和用例，包括价格预测、医疗诊断预测以及制造业中的预测性维护。时间序列分析与预测的挑战和益处。本章将帮助我们理解时间序列分析的统计推断和时间序列的统计特性。深入研究时间序列中的形状并探索预测指标。概述朴素预测和预测指标。理解单变量和多变量模型。快速了解各种类型的预测方法和时间序列分析。

### 结构

在本章中，我们将讨论以下主题：

- 理解时间序列分析（TSA）
- 时间序列中的统计推断及其特性
- 研究时间序列中的形状
    - 幂变换
    - 对数变换
    - Box-Cox 变换
- 变换
    - 时间序列的 Box-Cox 变换
- 探索预测指标和朴素预测
- 理解单变量和多变量模型

#### 理解时间序列分析（TSA）

我们从*第 1 章，Python 及其用于数据科学和机器学习项目的关键包简介*开始就一直在讨论时间序列分析，这基本上是数据点在数量和质量上的顺序排列，这些数据是从各种来源在一段时间或间隔内收集和预处理的。间隔可以是分钟、小时、天、周、月和年。我们可以使用 Python 库生成各种可视化图表。时间序列分析采取明确的步骤来提取见解，并以重要的方法推导统计推断及其特性。

无数的网络应用程序通过人工干预生成大量数据；它们可能存在于商业、社交和教育特定的应用程序中，例如银行、股票、在线交易、Facebook、Twitter、Gmail、拍卖网站以及大学和学校网站。制造业设备可以捕获温度、声音、振动、电流等数据，并通过相应的传感器设备传输，这些设备就是工业物联网（IIoT）设备。这些设备不断地从设备中提取数据，在医疗保健领域，设备也有助于我们将带有时间戳的数据传输到数据分析服务器。我们将利用所有这些数据进行时间序列数据分析。让我们了解一般的统计分析，并探索时间序列中的统计推断及其特性。

统计推断是一种数学方法，将其应用于数据并分析数据集潜在的推断属性。通常，它指的是为此练习考虑的样本总体的属性，例如，通过测试均值、中位数、众数、四分位距、标准差、方差和假设检验（Z、F 和 T）并推导估计值。

#### 统计分析

统计学是数学的一个分支，也是数据分析、数据科学和机器学习的支柱（*图 5.1*）。我们使用各种数据集进行了多次统计分析，并使用数值数据绘制了趋势和模式。它可以分为两个主要部分：**描述性统计**和**推断性统计**。这也被称为定量分析。

### 描述性统计

描述性统计是一种通过统计方式描述数据集特征并展示其含义的技术。它从数值计算、表格和可视化图表的角度，对每一列进行度量和描述，从而刻画总体的特征。该技术进一步分为三类：分布、集中趋势度量和离散程度度量。借助描述性统计，我们可以描述数据集中的单个样本乃至整个总体。

让我们使用 Pandas 对柴油数据集进行描述性统计分析。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.describe()
```

| | 柴油价格 |
|---|---|
| count | 33.000000 |
| mean | 6.205152 |
| std | 1.612116 |
| min | 3.200000 |
| 25% | 5.120000 |
| 50% | 5.950000 |
| 75% | 7.080000 |
| max | 9.590000 |

*图 5.3：柴油数据集的描述性统计*

按价格分组并查找描述性统计：

```python
grouped_data = df_diesel_price.groupby(["Diesel price"])
grouped_data["Diesel price"].describe().head()
```

| 柴油价格 | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| 3.20 | 1.0 | 3.20 | NaN | 3.20 | 3.20 | 3.20 | 3.20 | 3.20 |
| 4.00 | 1.0 | 4.00 | NaN | 4.00 | 4.00 | 4.00 | 4.00 | 4.00 |
| 4.60 | 1.0 | 4.60 | NaN | 4.60 | 4.60 | 4.60 | 4.60 | 4.60 |
| 4.80 | 1.0 | 4.80 | NaN | 4.80 | 4.80 | 4.80 | 4.80 | 4.80 |
| 4.99 | 1.0 | 4.99 | NaN | 4.99 | 4.99 | 4.99 | 4.99 | 4.99 |

*图 5.4：按价格分组的柴油数据集描述性统计*

### 集中趋势度量

均值、中位数和众数是集中趋势度量的组成部分，各有其特点。

```python
df_diesel_price["Diesel price"].mean()
```

**输出：**
6.205151515151515

```python
df_diesel_price["Diesel price"].median()
```

**输出：**
5.95

```python
df_diesel_price["Diesel price"].mode()
```

**输出：**
0 5.10
1 5.13

### 离散程度度量

我们可以使用极差、方差、标准差和四分位距来计算数据集的离散程度。

```python
df_diesel_price["Diesel price"].var()
```

**输出：**
2.60

```python
df_diesel_price["Diesel price"].std()
```

**输出：**
1.61

```python
df_diesel_price["Diesel price"].quantile([.25, .5, .75])
```

**输出：**
0.25    5.12
0.50    5.95
0.75    7.08
Name: Diesel price, dtype: float64

```python
df_diesel_price["Diesel price"].max()
```

**输出：**
9.59

```python
df_diesel_price["Diesel price"].min()
```

**输出：**
3.2

```python
print("########################################")
print("          集中趋势度量          ")
print("均值:",np.mean(df_diesel_price["Diesel price"],
axis=0))
print("中位数:",np.median(df_diesel_price["Diesel price"],
axis=0))
#print("众数:",np.mode(df_diesel_price["Diesel price"],
axis=0))
print("########################################")
print("\n########################################")
print("          离散程度度量          ")
print("方差:",df_diesel_price["Diesel price"].var())
print("标准差:", np.std(df_diesel_price["Diesel price"], axis=0, ddof=1))
print("极差:", np.ptp(df_diesel_price["Diesel price"], axis=0))
print("四分位距:",np.quantile(df_diesel_price["Diesel price"],[.25, .5, .75], axis=0))
print("########################################")
```

**输出：**
```
########################################
        集中趋势度量
均值: 6.205151515151515
中位数: 5.95
########################################
########################################
        离散程度度量
方差: 2.5989195075757574
标准差: 1.6121164683656568
极差: 6.39
四分位距: [5.12 5.95 7.08]
########################################
```

### 箱线图

箱线图是一种描述性统计图，用于表示数据在数据集中的分布情况，具体展示了最小值、最大值、中位数、下四分位数和上四分位数这五个不同的点，并便于从图中识别异常值。

```python
sns.boxplot(x="Diesel price",data=df_diesel_price)
```

### 直方图

直方图是一种描述性统计图，用于表示数据在数据集中的单变量分布情况。它绘制了每个区间内的频率和变量计数。

```python
df_diesel_price["Diesel price"].hist()
```

### 推断统计

推断的含义是**猜测**。推断统计这一术语指的是基于概率，将样本总体从数据集中转化为预测。这里从数据集中随机抽取一个样本，将其视为总体以进行推断，该推断将被视为对样本总体的预测。在本练习中，数据分析师将处理一个小样本而非整个总体，因为概率是来自总体的概括性结果。我们应该记住，推断统计的准确性完全取决于数据样本，而该样本代表了更大的总体。

该技术进一步分为三类，包括回归分析、假设检验和置信区间。

### 回归分析

回归模型展示了因变量与单个自变量或一组自变量之间的关系。其中，因变量总是根据自变量的变化或反应而变化。回归分析进一步分为最小二乘、有序、线性-简单、多元和逻辑回归。其中最广泛使用的是线性回归。

#### 线性模型

直线方程为 Y = mX+b。

| Y | = | m | X | + | b |
|---|---|---|---|---|---|
| 因变量 | | 斜率 | 自变量 | | 截距 |

*图 5.9：回归分析 - 线性方程（简单）*

其中，因变量标记为 Y，是被预测的变量；其他自变量标记为 X1, X2.... Xn，用于多元回归。

Y = β0 + β1X1 + β2X2 + ⋯ βkXk +error noise

| y = | b₀ + b₁*x₁ + b₂*x₂ + ... + bₙ*xₙ |
|---|---|
| ↓ | ↓ | ↓ | ↓ |
| 因变量 | 自变量 | 自变量 | 自变量 |

*图 5.11：回归分析 - 线性方程（多元）*

#### 逻辑模型

在逻辑模型中，输入可以是连续的或离散的，并处理分类因变量。变量的性质可以是二元格式，如是/否、男/女、0/1，并拟合到 **Sigmoid 曲线**，在基于概率的分类模型中非常强大。

### 假设检验

假设检验用于检验从较大总体数据集中抽取的样本所做的假设，并做出统计决策。最终的假设是基于检验结果的值得出的，它可能是一个单尾或双尾的临界区域，并伴有置信区间。
在假设检验中，我们有 Z 检验、T 检验和 F 检验，每种检验都有其特点。

**T 检验：** T 检验可以根据情况作为单组或配对组进行。具体来说，当数据样本量小于 30 时使用，并用于比较样本和总体的均值，同时总体方差未知的情况。

### 条件

- 原假设 (H0): μ =μ₀
- 备择假设 (H1): μ>μ₀

#### 单样本 T 检验

```python
import scipy.stats as stats
import pandas as pd
print("######################")
print("单样本 T 检验")
print("######################")
t_statistic, p_value =
stats.ttest_1samp(a=df_diesel_price["Diesel price"],
popmean=6.2)
print("统计量:",round(t_statistic,2))
print("p 值:",round(p_value,2))
```

**输出：**
```
######################
单样本 T 检验
######################
统计量 : 0.02
p 值: 0.99
```

单样本 T 检验观察结果：
由于 p 值大于 0.05，我们接受**原假设**并拒绝**备择假设**。要理解原假设和备择假设，请参阅 [第 3 章 - 时间序列分析及其组成部分](第 3 章 - 时间序列分析及其组成部分)。

### 双样本T检验

```python
import scipy.stats as stats
df_diesel_price_set1 = np.array([5,6,5.6,5.12,5.1,5.34,5.45,4,6.17,4.6,3.2,5.13,4.99,5.2,6.08,5.95,5.13,4.8])
df_diesel_price_set2 = np.array([5.1,5.67,5.98,6.04,6.89,7.37,7.85,8.64,9.59,9.11,9.27,9.36,7.69,6.27])
print("###########################")
print("Mean for price set 1 and 2")
print("###########################")
print(np.mean(df_diesel_price_set1))
print(np.mean(df_diesel_price_set2))
print("\n\n###########################")
print("Two-Sample T-Test")
print("###########################")
stats.ttest_ind(a=df_diesel_price_set1, b=df_diesel_price_set2, equal_var=True)
```

### 输出

```
###########################
Mean for price set 1 and 2
###########################
5.158888888888889
7.487857142857142

###########################
Two-Sample T-Test
###########################
Ttest_indResult(statistic=-5.684148079534916, pvalue=3.38088331693646e-06)
```

双样本 *t* 检验观察结果：

- H(0) => μ1 = μ2 (集合1的均值等于集合2)
- H(A) => μ1 ≠ μ2 (集合1的均值不等于集合2)

此处，由于p值 (3.38088) 大于 alpha = 0.05 且均值不相等，因此我们无法拒绝原假设。

**Z检验：** 当样本总体中存在以下条件时，使用此检验：

- 如果样本量大于或等于30
- 当数据服从正态分布时
- 样本和总体的均值相等
- 当总体方差已知时

### 条件

- 原假设：H0 μ=μ0
- 备择假设：H1 μ>μ0

如果z统计量大于z临界值，则**拒绝原假设**。

### 单样本Z检验

```python
import pandas as pd
from scipy import stats
from statsmodels.stats import weightstats as stests
ztest, pval = stests.ztest(df_diesel_price["Diesel price"], x2=None, value=6.2)
print("###########################")
print("   One-sample Z test   ")
print("###########################")
print(float(pval))
if pval<0.05:
    print("p-value <0.05 \nReject null hypothesis")
else:
    print("p-value >0.05 \nAccept null hypothesis")
```

### 输出

```
###########################
   One-sample Z test   
###########################
0.9853542637672824
p-value >0.05
Accept null hypothesis
```

**双样本Z检验**，类似于这里的T检验，用于判断两组的总体样本均值是否相等。

```python
ztest, pval1 = stests.ztest(df_diesel_price_set1, x2=df_diesel_price_set2, value=0, alternative='two-sided')
print("###########################")
print("   Two-sample Z test   ")
print("###########################")
print(float(pval1))
if pval<0.05:
    print("p-value <0.05 \nReject null hypothesis")
else:
    print("p-value >0.05\nAccept null hypothesis")
```

### 输出

```
###########################
   Two-sample Z test   
###########################
1.3146633287005285e-08
p-value >0.05
Accept null hypothesis
```

**F检验：** 当两个样本的方差存在差异时，我们必须使用F检验。

### 条件

- 原假设(H0) $\sigma_1^2=\sigma_2^2$
- 备择假设(H1) $\sigma_1^2>\sigma_2^2$

```python
import numpy as np
import scipy.stats

print("###########################")
print(" Variance of set 1 and 2")
print("###########################")
print(np.var(df_diesel_price_set1))
print(np.var(df_diesel_price_set2))
f_test = np.var(df_diesel_price_set1, ddof=1)/np.var(df_diesel_price_set2, ddof=1)
nun = np.array(df_diesel_price_set1).size-1
dun = np.array(df_diesel_price_set2).size-1
p_value = 1-scipy.stats.f.cdf(f_test, nun, dun)
print("\n#######################")
print("   F test   ")
print("#######################")
print(float(p_value))
if p_value<0.05:
    print("p-value <0.05 \nReject null hypothesis")
else:
    print("p-value >0.05\nAccept null hypothesis")
```

### 输出

```
###########################
The variance between sets 1 and 2
###########################
0.5110987654320989
2.175831122448979

###########################
   F test   
###########################
0.9971210073821054
p-value >0.05
Accept null hypothesis
```

p值为0.997，因此接受原假设，集合1和集合2的方差不相等。

**方差分析 (ANOVA) 检验：** 这是一种参数检验，用于检验三个或更多组之间是否存在统计学上的显著差异。我们可以将此检验视为**总检验**，因为它检验的是作为多个组的整体样本中的差异，并显示出哪个组是不同的。

### 条件

- 原假设：H0 $\mu_1 = \mu_2 = \mu_3 = ... = \mu_n$
- 备择假设：H1 - 其中一组的均值与其他组不同。

```python
### 导入库
from scipy.stats import f_oneway
df_diesel_price_set1 = np.array([5,6,5.6,5.12,5.1,5.34,5.45,4,6.17])
df_diesel_price_set2 = np.array([4.6,3.2,5.13,4.99,5.2,6.08,5.95,5.13,4.8])
df_diesel_price_set3 = np.array([5.1,5.67,5.98,5.34,5.45,4,6.17])
df_diesel_price_set4 = np.array([7.37,7.85,8.64,9.59,9.11,9.27])
print("###########################")
print("       Mean for all 4 sets       ")
print("###########################")
print(np.mean(df_diesel_price_set1))
print(np.mean(df_diesel_price_set2))
print(np.mean(df_diesel_price_set3))
print(np.mean(df_diesel_price_set4))
print("\n\n###########################")
print("The one-way ANOVA Test")
print("###########################")
f_oneway(df_diesel_price_set1, df_diesel_price_set2, df_diesel_price_set3, df_diesel_price_set4)
```

### 输出

```
###########################
       Mean for all 4 sets       
###########################
5.308888888888889
5.0088888888888885
5.387142857142857
8.638333333333334
###########################
The one-way ANOVA Test
###########################
F_onewayResult(statistic=32.931723147830255, pvalue=3.6217439172213854e-09)
```

p值大于0.05，因此我们将接受原假设。

**注意：** 统计学是数学的一个分支，也是数据分析的支柱。它可以分为两个主要部分：描述性统计和推断性统计。这也被称为定量分析。描述性统计：分布、集中趋势度量和变异性。推断性统计：回归、不同的假设检验和置信区间。

### 置信区间

在统计学中，有三种类型的统计区间：置信区间、预测区间和容忍区间。在本书中，我们将重点关注置信区间。我们拥有介于数据和数据样本之间的区间，这些区间包含真实的总体。

这种统计区间用于估计样本的未知总体值并估计均值。置信区间有两种类型，即z区间和t区间。

| z- 区间 | 总体标准差 |
| t- 区间 | 样本标准差 |

**z- 区间** (总体标准差)：这是一个参数，定义为参数与统计量之间的差异，由总体中的单个样本计算得出。

![](img/2118351f9a7fcd5d9f31c52b02964470_226_0.png)

图5.13：总体标准差

x-总体的单个值
n-总体中的值计数
μ -总体平均值

**t- 区间 (样本标准差)：** 它具有更大的变异性，由总体中的个体计算得出，并取决于样本。样本标准差大于总体标准差。

![](img/2118351f9a7fcd5d9f31c52b02964470_226_1.png)

图5.14：样本标准差

$\bar{x}$ - 样本平均值
$x$ - 样本的单个值
$n$- 样本中的值计数

### 电机速度的置信区间评估

对于一个简单的用例，假设制造工厂中电机的速度，生产线-1的差异为960 rpm和980 rpm，生产线-2的差异为1080 rpm和1100 rpm。在这两种情况下，rpm是相同的。随着样本数量的增加，置信区间的长度会减小。

![](img/2118351f9a7fcd5d9f31c52b02964470_227_0.png)

图5.15：电机速度的置信区间评估

统计区间提供了一种量化基于随机数据样本对总体标量量不确定性的方法。统计区间是一个范围，包含下限和上限，预期以一定的置信度包含真实的总体值。

### 研究时间序列的形状

在时间序列分析中，数据点是按固定间隔从各种来源准备的数量序列，或跟踪一段时间内的变化。我们已经讨论了不同时间间隔的可视化技术——分钟、小时、天、周、月和年。当我们想要对时间进行分类时对于时间序列数据，我们有多种可用选择，其中包括K近邻算法（KNN），它支持处理更大量的数据，并采用不同的弹性距离度量方法来识别数据集中的类别，具体如下供我们参考。

- 动态时间规整（**DTW**）
- 时间规整编辑（**TWE**）
- 复杂度不变距离（**CID**）

我们知道，时间序列数据具有高维性，需要大量的训练时间、空间复杂度、高计算内存以及分类精度，才能满足从数据集中提取洞察的需求。在这种情况下，Ye和Keogh提出了**Shapelets**概念，以解决这些限制和挑战。该概念比其他分类算法更准确、更快。

在这个概念中，形状可以被转换为一维时间序列数据描述。在此案例中，我们从不同物种中采集了叶片样本。下图[图5.16](Figure 5.16)展示了马鞭草叶片作为时间序列形状的Shapelets。对这些Shapelets的详细研究超出了本章范围，因为目前仍有大量研发工作正在进行。这仅仅是您对Shapelets概念的一个初步了解。

![](img/2118351f9a7fcd5d9f31c52b02964470_229_0.png)

**图5.16：** *马鞭草叶片作为时间序列形状的Shapelets*

### 用于TSA&F的变换

在时间序列分析与预测（TSA&F）中，数据变换是推荐的操作，旨在去除噪声并改进时间序列预测。我们在[第3章，时间序列分析及其组成部分](Chapter 3, Time Series Analysis and Its Components)中讨论了各种变换，如幂变换、对数变换、平方根变换和立方根变换。在本章中，我们将看到一些更高级的版本。

在这种技术中，对时间序列数据应用特定的变换，具体技术如下：

- 幂变换
- 对数变换
- 平方根变换
- 立方根变换

**幂变换：** 平方根变换和对数变换属于一类称为幂变换的变换。

**平方根变换：** 这是一种直接的方法，对柴油价格列应用NumPy的sqrt函数。

```
#变换 - 平方根
df_log=np.sqrt(df_diesel_price["Diesel price"])
df_diff_diesel_price=df_log.diff().dropna()
```

应用平方根变换后的新数据框

```
df_diff_diesel_price.head(5)
1    0.213422
2   -0.083058
3   -0.103690
4   -0.004424
5    0.052526
Name: Diesel price, dtype: float64
```

**注意：** 5的平方根是0.213422

让我们绘制df_diff_diesel_price

```
df_diff_diesel_price.plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_231_0.png)

**图5.17：** *变换 - 平方根图（将非平稳序列转换为平稳序列）*

**对数变换：** 这是一种直接的方法，对柴油价格列应用对数函数。这里，每个变量x被替换为log(x)，并绘制折线图和直方图。

```
from matplotlib import pyplot
from math import exp
from the numpy import log

print("\t\t\t***************************************************")
print("\t\t\t      对数变换前后")
print("\t\t\t              数据分布")
print("\t\t\t***************************************************")

fig, ax = plt.subplots(2, 2)
```

```
### 折线图
ax[0,0].plot(df_diesel_price["Diesel price"])
ax[0, 0].set_title('变换前')
### 直方图
ax[0,1].hist(df_diesel_price["Diesel price"])
ax[0,1].set_title('变换前 - 直方图')
ax[1,0].plot(log(df_diesel_price["Diesel price"]))
ax[1,0].set_title('对数变换后')
### 直方图
ax[1,1].hist(log(df_diesel_price["Diesel price"]))
ax[1,1].set_title('对数变换后 - 直方图')
### 以网格格式绘制图形
for axf in ax.flat:
    axf.set(xlabel='x轴标签', ylabel='y轴标签')
for axf in ax.flat:
    axf.label_outer()
```

*图5.18*展示了查看原始数据和对数变换后数据分布的图形。

```
************************************
对数变换前后
数据分布
************************************
```

![](img/2118351f9a7fcd5d9f31c52b02964470_233_0.png)

图5.18：对数变换 - （将非平稳序列转换为平稳序列）及直方图

**立方根变换：** 这也与对数变换和平方根变换非常相似。

```
print("\t\t\t***************************************************")
print("\t\t\t    立方根变换前后")
print("\t\t\t***************************************************")
fig, ax = plt.subplots(2, 2)
### 折线图
ax[0,0].plot(df_diesel_price["Diesel price"])
ax[0,0].set_title('变换前')
### 直方图
ax[0,1].hist(df_diesel_price["Diesel price"])
```

```
ax[0,1].set_title('变换前 - 直方图')
ax[1,0].plot(np.cbrt(df_diesel_price["Diesel price"]))
ax[1,0].set_title('立方根变换后')
### 直方图
ax[1,1].hist(np.cbrt(df_diesel_price["Diesel price"]))
ax[1,1].set_title('立方根变换后 - 直方图')
### 以网格格式绘制图形
for axf in ax.flat:
    axf.set(xlabel='x轴标签', ylabel='y轴标签')
for axf in ax.flat:
    axf.label_outer()
```

下图5.19展示了查看原始数据和立方根变换后数据分布的图形。

![](img/2118351f9a7fcd5d9f31c52b02964470_234_0.png)

图5.19：立方根变换 - （将非平稳序列转换为平稳序列）及直方图

### Box-Cox变换

这种变换是一种高度可配置的数据变换方法，通过为lambda（λ）配置不同的值，可以产生不同的变换结果，包括对数变换和平方变换，其范围从-1到1，间隔为0.5。序列的结果是线性和均匀分布的，具体取决于数据是来自设备生成还是人工干预。

scipy.stats库提供了一个**Box-Cox**函数，根据lambda的值，我们可以为样本数据集提取不同的变换和分布。

| Lambda (λ) 值 | 变换模式 |
| :--- | :--- |
| -1.0 | 倒数变换 |
| -0.5 | 倒数平方根变换 |
| 0.0 | 对数变换 |
| 0.5 | 平方根变换 |
| 1.0 | 无变换 |

*表5.1：Box-Cox变换*

### Box-Cox变换实现：

```
print("########################################")
print("Box-Cox变换实现 (Lambda -1)  ")
print("########################################")
df_diesel_price["Diesel price"] =
boxcox(df_diesel_price["Diesel price"], lmbda=-1)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

### 输出

```
########################################
Box-Cox变换实现 (Lambda -1)
#########################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_236_0.png)

图5.20：Box-Cox变换实现 (Lambda -1)

```
print("#########################")
print("Box-Cox变换实现 (Lambda -0.5)")
print("#########################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=-0.5)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"])
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"])
pyplot.show()
```

### 输出

```
#########################
Box-Cox变换实现 (Lambda -0.5)
#########################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_237_0.png)

```
from scipy.stats import boxcox
from matplotlib import pyplot
print("################################################################")
print("Box-Cox变换实现 (Lambda 0.0 )")
print("################################################################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=0.0)
pyplot.figure(1)
### 折线图
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
### 直方图
```

```
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

### 输出

```
##################################################
Box-Cox 变换实现 (Lambda 0.0 )
##################################################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_238_0.png)

图 5.22：Box-Cox 变换实现 (Lambda 0.0)

```
print("##################################################")
print("Box-Cox 变换实现 (Lambda 0.5)  ")
print("##################################################")
df_diesel_price["Diesel price"] =
boxcox(df_diesel_price["Diesel price"], lmbda=0.5)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
###############################################
Box-Cox 变换实现 (Lambda 0.5)
###############################################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_239_0.png)

图 5.23：Box-Cox 变换实现 (Lambda 0.5)

```
print("###############################################")
print("Box-Cox 变换实现 (Lambda 1.0)  ")
print("###############################################")
df_diesel_price["Diesel price"] =
boxcox(df_diesel_price["Diesel price"], lmbda=1.0)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
###############################################
```

### Box-Cox 变换实现 (Lambda 1.0)

![](img/2118351f9a7fcd5d9f31c52b02964470_240_0.png)

**注意：** 数据转换是推荐的操作，旨在消除噪声并改进时间序列预测。有多种转换技术可供选择，例如幂变换、对数变换、平方根变换和立方根变换，而 Box-Cox 变换是一种高度可配置的数据转换方法，通过为 Lambda ($\lambda$) 设置不同的配置值，可以实现不同的转换效果。

**预测指标：** 预测的可靠性由预测的准确性以及用于精确衡量这些因素的指标集来决定。这类指标衡量预测误差，并基于分析或模型结果中实际值与其预期预测之间的差异计算得出。

![](img/2118351f9a7fcd5d9f31c52b02964470_241_0.png)

**图 5.25：** *预测指标*

**预测指标 – 内在指标：** 在这种技术中，内部因素起着主要作用，例如公司平均销售额、学生身高、以厘米为单位的降雨量等。

**尺度依赖型：** 这是尺度依赖型指标，误差指标以单位表示，易于计算和解读洞察。它通常以销售额、单位、英寸、厘米、长度和高度等原始数据的形式呈现。

绝对误差

- 平均绝对误差 (MAE)
- 中位数绝对误差 (MdAE)

平方误差

- 均方误差 (MSE)
- 均方根误差 (RMSE)

**百分比误差：** 这些指标用于比较不同的时间序列因素，与尺度无关，专门用于比较不同时间序列因素之间的性能并评估预测效果。

百分比误差

- 平均绝对百分比误差 (MAPE)
- 中位数绝对百分比误差 (MdAPE)

对称误差

- 对称平均绝对百分比误差 (SMAPE)

**预测指标 – 外在指标：** 在这种技术中，度量来自外部参考，预测是基于外部因素的影响得出的。

**相对误差**

- 平均相对绝对误差 (MAE)
- 中位数相对绝对误差 (MdRAE)
- 几何平均相对绝对误差

尺度化误差

- 平均绝对尺度化误差 (MASE)

### 朴素预测概述

朴素预测方法是预测过去发生的事情会再次发生。如果产品的销售额去年是 100 万，那么对未来销售额的预期也会设定为相同的结果。因此，这种方法并不准确，也没有考虑许多影响因素。如你所知，我们在预测时必须计算误差。这种方法的计算公式非常简单。

让我们考虑 `年份`、`月份`、`地区` 和 `手机销售额`（`实际值`）以及一些数据。

| 年份 | 月份 | 地区 | 手机销售额 (实际值) |
|---|---|---|---|
| 2021 | 一月 | 金奈 | 10235 |
| 2021 | 二月 | 金奈 | 10336 |
| 2021 | 三月 | 金奈 | 10534 |
| 2021 | 四月 | 金奈 | 10338 |
| 2021 | 五月 | 金奈 | 10139 |
| 2021 | 六月 | 金奈 | 10200 |
| 2021 | 七月 | 金奈 | 10541 |
| 2021 | 八月 | 金奈 | 10602 |
| 2021 | 九月 | 金奈 | 10743 |

图 5.26：朴素预测 – 示例数据集

**手机销售额 (预测值)：** 如前所述，预测过去发生的事情会再次发生，参见 [图 5.27](Figure 5.27)。

| 年份 | 月份 | 地区 | 手机销售额 (实际值) | 手机销售额 (预测值) |
|---|---|---|---|---|
| 2021 | 一月 | 金奈 | 10235 | |
| 2021 | 二月 | 金奈 | 10336 | 10235 |
| 2021 | 三月 | 金奈 | 10534 | 10336 |
| 2021 | 四月 | 金奈 | 10338 | 10534 |
| 2021 | 五月 | 金奈 | 10139 | 10338 |
| 2021 | 六月 | 金奈 | 10200 | 10139 |
| 2021 | 七月 | 金奈 | 10541 | 10200 |
| 2021 | 八月 | 金奈 | 10602 | 10541 |
| 2021 | 九月 | 金奈 | 10743 | 10602 |
| 2021 | 十月 | 金奈 | 10144 | 10743 |
| 2021 | 十一月 | 金奈 | 10245 | 10144 |
| 2022 | 十二月 | 金奈 | 10546 | 10245 |
| 2022 | 一月 | 金奈 | 10747 | 10546 |
| 2022 | 二月 | 金奈 | 10848 | 10747 |

图 5.27：朴素预测 – 带预测值的示例数据集

让我们使用 Excel 公式 **ABS (Dn-En) /Dn*100** 和 **=AVERAGE (Fn : Fn)** 来计算绝对百分比误差和平均绝对百分比误差。上述公式的结果是，一个包含 **绝对百分比误差序列** 的新列显示在 [图 5.28](#) 中。

| 年份 | 月份 | 地区 | 手机销售额 (实际值) | 手机销售额 (预测值) | 绝对百分比误差 |
|---|---|---|---|---|---|
| 2021 | 一月 | 金奈 | 10235 | | |
| 2021 | 二月 | 金奈 | 10336 | 10235 | 0.9772 |
| 2021 | 三月 | 金奈 | 10534 | 10336 | 1.8796 |
| 2021 | 四月 | 金奈 | 10338 | 10534 | 1.8959 |
| 2021 | 五月 | 金奈 | 10139 | 10338 | 1.9627 |
| 2021 | 六月 | 金奈 | 10200 | 10139 | 0.5980 |
| 2021 | 七月 | 金奈 | 10541 | 10200 | 3.2350 |
| 2021 | 八月 | 金奈 | 10602 | 10541 | 0.5754 |
| 2021 | 九月 | 金奈 | 10743 | 10602 | 1.3125 |
| 2021 | 十月 | 金奈 | 10144 | 10743 | 5.9050 |
| 2021 | 十一月 | 金奈 | 10245 | 10144 | 0.9858 |
| 2022 | 十二月 | 金奈 | 10546 | 10245 | 2.8542 |
| 2022 | 一月 | 金奈 | 10747 | 10546 | 1.8703 |
| 2022 | 二月 | 金奈 | 10848 | 10747 | 0.9310 |
| 2022 | 三月 | 金奈 | 10280 | 10848 | 5.5253 |
| 2022 | 四月 | 金奈 | 10550 | 10280 | 2.5592 |
| 2022 | 五月 | 金奈 | 10751 | 10550 | 1.8696 |
| 2022 | 六月 | 金奈 | 10252 | 10751 | 4.8673 |
| 2022 | 七月 | 金奈 | 10345 | 10252 | 0.8990 |

*图 5.28：朴素预测 – 带绝对百分比误差的示例数据集*

平均绝对百分比误差：**2.2613**

同样的方法将使用 **ABS (Dn-En)** 公式计算数据集的绝对偏差，平均绝对偏差 **AVERAGE (Gn : Gn)**。

| 年份 | 月份 | 地区 | 手机销售额 (实际值) | 手机销售额 (预测值) | 绝对百分比误差 | 绝对偏差 |
|---|---|---|---|---|---|---|
| 2021 | 一月 | 金奈 | 10235 | | | |
| 2021 | 二月 | 金奈 | 10336 | 10235 | 0.9772 | 101 |
| 2021 | 三月 | 金奈 | 10534 | 10336 | 1.8796 | 198 |
| 2021 | 四月 | 金奈 | 10338 | 10534 | 1.8959 | 196 |
| 2021 | 五月 | 金奈 | 10139 | 10338 | 1.9627 | 199 |
| 2021 | 六月 | 金奈 | 10200 | 10139 | 0.5980 | 61 |
| 2021 | 七月 | 金奈 | 10541 | 10200 | 3.2350 | 341 |
| 2021 | 八月 | 金奈 | 10602 | 10541 | 0.5754 | 61 |
| 2021 | 九月 | 金奈 | 10743 | 10602 | 1.3125 | 141 |
| 2021 | 十月 | 金奈 | 10144 | 10743 | 5.9050 | 599 |
| 2021 | 十一月 | 金奈 | 10245 | 10144 | 0.9858 | 101 |
| 2022 | 十二月 | 金奈 | 10546 | 10245 | 2.8542 | 301 |
| 2022 | 一月 | 金奈 | 10747 | 10546 | 1.8703 | 201 |
| 2022 | 二月 | 金奈 | 10848 | 10747 | 0.9310 | 101 |
| 2022 | 三月 | 金奈 | 10280 | 10848 | 5.5253 | 568 |
| 2022 | 四月 | 金奈 | 10550 | 10280 | 2.5592 | 270 |
| 2022 | 五月 | 金奈 | 10751 | 10550 | 1.8696 | 201 |
| 2022 | 六月 | 金奈 | 10252 | 10751 | 4.8673 | 499 |
| 2022 | 七月 | 金奈 | 10345 | 10252 | 0.8990 | 93 |

### 图 5.29：朴素预测法 – 带绝对偏差的样本数据集

平均绝对偏差：**235.11**

| 年份 | 月份 | 地区 | 移动设备销售额（实际值） | 移动设备销售额（预测值） | 绝对百分比误差 | 绝对偏差 |
|---|---|---|---|---|---|---|
| 2021 | 一月 | 金奈 | 10235 | | | |
| 2021 | 二月 | 金奈 | 10336 | 10235 | 0.9772 | 101 |
| 2021 | 三月 | 金奈 | 10534 | 10336 | 1.8796 | 198 |
| 2021 | 四月 | 金奈 | 10338 | 10534 | 1.8959 | 196 |
| 2021 | 五月 | 金奈 | 10139 | 10338 | 1.9627 | 199 |
| 2021 | 六月 | 金奈 | 10200 | 10139 | 0.5980 | 61 |
| 2021 | 七月 | 金奈 | 10541 | 10200 | 3.2350 | 341 |
| 2021 | 八月 | 金奈 | 10602 | 10541 | 0.5754 | 61 |
| 2021 | 九月 | 金奈 | 10743 | 10602 | 1.3125 | 141 |
| 2021 | 十月 | 金奈 | 10144 | 10743 | 5.9050 | 599 |
| 2021 | 十一月 | 金奈 | 10245 | 10144 | 0.9858 | 101 |
| 2021 | 十二月 | 金奈 | 10546 | 10245 | 2.8542 | 301 |
| 2022 | 一月 | 金奈 | 10747 | 10546 | 1.8703 | 201 |
| 2022 | 二月 | 金奈 | 10848 | 10747 | 0.9310 | 101 |
| 2022 | 三月 | 金奈 | 10280 | 10848 | 5.5253 | 568 |
| 2022 | 四月 | 金奈 | 10550 | 10280 | 2.5592 | 270 |
| 2022 | 五月 | 金奈 | 10751 | 10550 | 1.8696 | 201 |
| 2022 | 六月 | 金奈 | 10252 | 10751 | 4.8673 | 499 |
| 2022 | 七月 | 金奈 | 10345 | 10252 | 0.8990 | 93 |
| | | | 平均绝对百分比误差 | | 2.2613 | 235.11 平均绝对偏差 |

### 图 5.30：朴素预测法 – 带平均绝对偏差的样本数据集

### 结论

在本章中，我们探讨了时间序列分析和预测的各个方面，理解了时间序列分析的概念。我们研究了主要的统计学及其描述性统计和推断性统计两大分支，以及样本。在这些分支下，我们研究了分布、集中趋势和变异性的度量，以及在推断性统计下的回归分析、各种假设，以及样本代码和结果。我们理解了时间序列形状的研究，重新审视了时间序列分析中的变换，以及带有经典示例的 Box-Cox 变换。

概述了预测指标和朴素预测技术。本章将为统计学及其在时间序列分析和预测中的作用提供坚实的理解。

在下一章中，我们将讨论各种时间序列模型及其实施过程，包括自回归模型 - AR(p)、移动平均模型 - MA(q) 和 ARMA (AR + MA)，以及经典的解释和示例。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

- 通过经典示例理解时间序列分析及其重要性。
- 通过清晰的草图详细研究统计分析及其特征。
- 深入探索描述性和推断性统计分析，并结合样本。
- 研究时间序列的形状，并以马鞭草叶作为时间序列形状分析的形状基元。
- 重新审视时间序列分析和预测技术的变换（幂、对数、平方根），并详细研究 Box-Cox 变换技术。
- 探索预测指标，如内在和外在指标及其层次结构。
- 在电机分析速度下解释和评估置信区间。
- 概述朴素预测法，并结合移动设备销售和预测进行简单实施。

## 第 6 章

### 探索时间序列模型 - AR、MA、ARMA 和 ARIMA

### 引言

在上一章中，我们通过清晰的草图和解释，详细研究了统计分析及其特征，并结合经典示例探索了描述性和推断性统计的深入分析。我们还研究了时间序列分析和预测技术的变换，以及 Box-Cox 变换技术和预测指标。本章将帮助我们探索各种时间序列模型及其实施，包括自回归、移动平均、ARMA 和 ARIMA。理解残差分析、绘图和缩放技术。

### 结构

在本章中，我们将讨论以下主题：

- 时间序列模型概述及其优势
- 详细研究以下模型
    - 自回归 (AR)
    - 移动平均 (MA)
    - 自回归移动平均 (ARMA)
    - 自回归积分移动平均 (ARIMA)

### 概述和时间序列模型

到目前为止，我们已经讨论了时间序列的各个方面，以及使用历史时间序列进行分析和预测，并理解了趋势和模式，如季节性、周期性和规律性。本章将讨论机器学习模型的重要领域。一组用于时间序列数据的机器学习模型可以有多种形式、过程和目的，以实现最终结果。所有这些模型都用于研究数据点如何在相同时间内与其他变量相关联和比较。所有这些模型都用于基于历史数据集预测值。它们是非常常见的类型，包括以下几种：

- 自回归 (AR)
- 移动平均 (MA)
- 自回归移动平均 (ARMA)
- 自回归积分移动平均 (ARIMA)

我们应该记住，所有这些模型对于用于分析和预测的相同数据集不会产生相同的结果。在我们开始构建模型之前，必须考虑一些参数，并开始构建模型的工作。

- **数据量：** 在数据分析和预测中，更大的数据量将创造更多机会来构建一个更稳定的模型，进行更多的测试和调整。
- **时间范围大小：** 预测所需的时间范围——较短的时间范围通常比较长的时间范围更容易预测——并且置信度更高。
- **预测更新频率：** 预测可能需要随着时间的推移频繁更新，或者可能只需要进行一次并保持静态。如果我们需要更高的准确性，预测应该频繁更新，以便结果准确并具有完美的预测。
- **频率的顺序：** 频率的顺序，以适当的采样率上下波动，在建模时提供了优势。

![图 6.1：影响时间序列分析和预测的因素](img/2118351f9a7fcd5d9f31c52b02964470_249_0.png)

### 用于 TSA&F 的统计模型

我们在[第 5 章，探索时间序列分析和预测的各个方面](第 5 章)中讨论了统计学以及它们与时间序列分析的密切关系。这里进一步探讨时间序列模型如何与线性回归和时间序列数据点之间的相关性相关联，所有这些模型都是经过传统验证的 TSA&F 方法技术。

在我们深入研究所有这些模型之前，我们应该理解一个关键点，即所有这些模型（AR、MA、ARMA 和 ARIMA）都是彼此的扩展版本，并从各种有益的角度丰富了能力，图 6.2 代表了这一点。在一个简单的方程中，我们可以将这些模型表示如下：

- AR (p-滞后)
- MA (q-滞后)
- AR+MA=ARMA (p-滞后) +(q-滞后)
- AR+I+MA=ARIMA [ (p-滞后) +d-阶差分+(q-滞后)]

每个模型在时间序列分析和预测中都有其假设、优势、挑战和有趣的部分。

![图 6.2：影响时间序列分析和预测的因素](img/2118351f9a7fcd5d9f31c52b02964470_250_0.png)

### 自回归 (AR) 模型

在这个模型中，我们可以使用线性回归模型中的滞后值-p 作为过去的观测值来预测序列中的下一个值。完全依赖于 p 值。这个模型非常简单且预测准确。它基于这样的假设：先前值的观测有助于我们预测下一步，并解释线性回归模型并展示它们之间的相关性，因此这个模型也被称为**自相关**和**序列相关**，因为时间序列数据是按顺序结构排列的。这种相关性可以是**正相关**、**负相关**或**零相关**。

当前值和先前值朝同一方向一起变化，那么将得到正相关。如果两者方向相反，则可能是负相关，否则相关性为零，则没有相关性。

自回归模型假设先前时间步的观测值有助于预测下一个时间步的值。它可以用以下数学公式表示：

$$Y_t = C + \sum \beta_i Y_{t-i} + \varepsilon_t$$

$$Y_t = C + \alpha_1 Y_{t-1} + \alpha_2 Y_{t-2} + \alpha_3 Y_{t-3} + \dots + \alpha_n Y_{t-n} + \varepsilon_t$$

其中，

- $Y_{t-1}$ -> 代表 Y 的先前值
- n -> 过去的值
- C -> 常数
- $\alpha$ -> 每个 'n' 的系数
- $\varepsilon_t$ -> 时间误差或残差

### 自回归 (AR) 的优势

- 它可以从给定的数据集中准备重复出现的模式
- 适用于手头数据量较小的数据集和预测
- 最适合给定数据集中缺乏随机性的情况
- 适用于投资分析、定性方法和市场研究的模型

### 自回归 (AR) 的局限性

- 这个模型完全依赖于自相关系数，这个因子在分析和模型中应大于 0.5。如果小于大于0.5，则不适合进行任何进一步分析。

- 预测依赖于历史数据，并与经济状况相关。

### 自回归（AR）实现

让我们使用柴油价格数据集，通过简单的步骤来实现AR模型。给定如[图6.3](Figure 6.3)所示的数据集：

| 销售日期 | 柴油价格 |
|---|---|
| 2022-04-16 | 5 |
| 2022-04-17 | 6 |
| 2022-04-18 | 5.6 |
| 2022-04-18 | 5.12 |
| 2022-04-21 | 5.1 |
| 2022-04-22 | 5.34 |
| 2022-04-24 | 5.45 |
| 2022-04-25 | 4 |
| 2022-04-26 | 6.17 |
| 2022-04-26 | 4.6 |
| 2022-04-29 | 3.2 |

图6.3：柴油价格数据集

设Y为价格，并保持滞后阶数(p)为3，将计算Y<sub>t-1</sub>、Y<sub>t-2</sub>、Y<sub>t-3</sub> [1, 2 和 3]，结果如[图6.4](#)所示：

| 销售日期 | 柴油价格 | Y<sub>t-1</sub> | Y<sub>t-2</sub> | Y<sub>t-3</sub> |
| :--- | :--- | :--- | :--- | :--- |
| 2022-04-16 | 5 | | | |
| 2022-04-17 | 6 | 5 | | |
| 2022-04-18 | 5.6 | 6 | 5 | |
| 2022-04-18 | 5.12 | 5.6 | 6 | 5 |
| 2022-04-21 | 5.1 | 5.12 | 5.6 | 6 |
| 2022-04-22 | 5.34 | 5.1 | 5.12 | 5.6 |
| 2022-04-24 | 5.45 | 5.34 | 5.1 | 5.12 |
| 2022-04-25 | 4 | 5.45 | 5.34 | 5.1 |
| 2022-04-26 | 6.17 | 4 | 5.45 | 5.34 |
| 2022-04-26 | 4.6 | 6.17 | 4 | 5.45 |
| 2022-04-29 | 3.2 | 4.6 | 6.17 | 4 |
| 2022-04-30 | 5.13 | 3.2 | 4.6 | 6.17 |
| 2022-05-02 | 4.99 | 5.13 | 3.2 | 4.6 |
| 2022-05-03 | 5.2 | 4.99 | 5.13 | 3.2 |
| 2022-05-04 | 6.08 | 5.2 | 4.99 | 5.13 |
| 2022-05-05 | 5.95 | 6.08 | 5.2 | 4.99 |
| 2022-05-06 | 5.13 | 5.95 | 6.08 | 5.2 |
| 2022-05-07 | 4.8 | 5.13 | 5.95 | 6.08 |
| 2022-05-08 | 5.1 | 4.8 | 5.13 | 5.95 |

*图6.4：应用Yt-1、Yt-2、Yt-3后的柴油价格数据集*

应用滞后项后，让我从上表中移除空单元格，最终用于我们分析的数据集如[图6.5](#)所示：

| 销售日期 | 柴油价格 | Y_{t-1} | Y_{t-2} | Y_{t-3} |
| :--- | :--- | :--- | :--- | :--- |
| 2022-04-18 | 5.12 | 5.6 | 6 | 5 |
| 2022-04-21 | 5.1 | 5.12 | 5.6 | 6 |
| 2022-04-22 | 5.34 | 5.1 | 5.12 | 5.6 |
| 2022-04-24 | 5.45 | 5.34 | 5.1 | 5.12 |
| 2022-04-25 | 4 | 5.45 | 5.34 | 5.1 |
| 2022-04-26 | 6.17 | 4 | 5.45 | 5.34 |
| 2022-04-26 | 4.6 | 6.17 | 4 | 5.45 |
| 2022-04-29 | 3.2 | 4.6 | 6.17 | 4 |
| 2022-04-30 | 5.13 | 3.2 | 4.6 | 6.17 |
| 2022-05-02 | 4.99 | 5.13 | 3.2 | 4.6 |
| 2022-05-03 | 5.2 | 4.99 | 5.13 | 3.2 |
| 2022-05-04 | 6.08 | 5.2 | 4.99 | 5.13 |
| 2022-05-05 | 5.95 | 6.08 | 5.2 | 4.99 |
| 2022-05-06 | 5.13 | 5.95 | 6.08 | 5.2 |
| 2022-05-07 | 4.8 | 5.13 | 5.95 | 6.08 |

*图6.5：柴油价格最终数据集*

一旦获得最终数据集，我们就必须进行数据分析。为此，我们必须执行以下步骤以在Excel中启用**数据分析工具库**。

**步骤1：** 转到“文件”菜单并选择**选项**子菜单。

![](img/2118351f9a7fcd5d9f31c52b02964470_256_0.png)

图6.6：步骤1 - Excel中的数据分析工具库

步骤2：在Excel选项弹出窗口中，选择**加载项**，并在活动或非活动列表下勾选**Excel数据分析工具库**。选择此加载项并单击确定。

![](img/2118351f9a7fcd5d9f31c52b02964470_256_1.png)

图6.7：步骤2 - Excel中的数据分析工具库

步骤3：转到“数据”主菜单，检查“数据分析”选项卡是否可用，然后您就可以进行AR分析了。

![](img/2118351f9a7fcd5d9f31c52b02964470_257_0.png)

如需更多参考，请使用以下Microsoft（在Excel中加载分析工具库）：

https://support.microsoft.com/en-us/office/load-the-analysis-toolpak-in-excel-6a63e598-cd6d-42e3-9317-6b40ba1a66b4

让我们开始AR分析。选择“数据”主菜单，然后单击如图6.9所示的“数据分析”选项卡：

![](img/2118351f9a7fcd5d9f31c52b02964470_258_0.png)

**图6.9：** 步骤4 - Excel中的数据分析工具库

单击**数据分析**选项卡后，您将看到一个**数据分析**弹出屏幕，如[图6.10](#figure-610)所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_258_1.png)

**图6.10：** 步骤5 - Excel中的数据分析工具库

选择我们计划应用于**自回归**模型的数据集，并从列表中选择**回归**，如[图6.11](#figure-611)所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_259_0.png)

图6.11：步骤6 - Excel中的数据分析工具库

![](img/2118351f9a7fcd5d9f31c52b02964470_259_1.png)

图6.12：工具库 - 数据分析选项

配置回归分析的输入、输出、残差和新工作表：

![](img/2118351f9a7fcd5d9f31c52b02964470_260_0.png)

**图6.13：** *步骤7 - Excel中的数据分析工具库（配置回归模型）*

对于我们的分析，我们将执行以下配置：

- 输入区域 -> 柴油价格
- 输出区域 -> 所有三个滞后项
- 标志 -> 勾选
- 置信区间 -> 勾选
- 残差 -> 勾选
- 新工作表 Ply -> 指定目标新工作表（Regression-1）

![](img/2118351f9a7fcd5d9f31c52b02964470_261_0.png)

配置完成后，单击确定，Excel将创建[图6.15](Figure 6.15)向您展示统计摘要。

![](img/2118351f9a7fcd5d9f31c52b02964470_261_1.png)

### P值分析

统计显著性的条件是，p值 < Alpha (α) [α=0.05]
α是系数，可以描述为具有p值滞后的自回归模型。在AR模型中，一系列滞后项将被视为预测变量，并用于以序列方法拟合**Y**<sub>t</sub>方程中的因变量。

从[图6.16](Figure 6.16)中，具有3个滞后的回归-1，我们可以观察到**Y**<sub>t-3</sub>大于α。

**Y**<sub>t-3</sub> = 0.294391737

因此将得出结论，此回归分析*统计不显著*。

![](img/2118351f9a7fcd5d9f31c52b02964470_262_0.png)

通过忽略**Y**<sub>t-3</sub>滞后范围，重复前面的回归配置步骤进行第二次回归分析。

在[图6.17](Figure 6.17)中，具有2个滞后的回归-2，我们可以观察到**Y**<sub>t-2</sub>大于α

**Y**<sub>t-2</sub> = 0.626017112

因此将得出结论，此回归分析*统计不显著*。

![](img/2118351f9a7fcd5d9f31c52b02964470_263_0.png)

**图6.17：** *AR – 回归-2，具有p和α的统计摘要分析*

通过忽略Y<sub>t-2</sub>和Y<sub>t-3</sub>滞后范围，重复前面的回归配置步骤进行第三次回归分析。

从[图6.18](Figure_6.18)中，具有1个滞后的回归-3，我们可以观察到**Y<sub>t-1</sub>**小于α

**Y<sub>t-1</sub> = 5.96E-09**

![](img/2118351f9a7fcd5d9f31c52b02964470_264_0.png)

*图6.18：AR – 回归-3，具有p和α的统计摘要分析*

因此将得出结论，此回归分析**统计显著**

让我们通过在以下方程中应用值来预测新的柴油价格：

$$Y_t = C + \alpha_1 Y_{t-1} + \alpha_2 Y_{t-1} + \alpha_3 Y_{t-1} + ... + \alpha_n Y_{t-n} + \varepsilon_t$$

对于滞后=1

$Y_t = C + \alpha_1 Y_{t-1}$ **(1)** $Y_{t-1} = 7.5$

C= 1.03020319

α1= 0.294391737

将这些值应用于*方程(1)*：

$$Y_t = 3.238141217$$

#### 使用Python进行TSA&F的自回归模型

让我们使用Python分析自回归模型，

```python
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot
#load dataset for analysis
df_diesel_price = pd.read_csv('diesel_price AR.csv',
header=0, index_col=0)
df_diesel_price.head()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_265_0.png)

*图6.19：柴油价格数据集*

**折线图：** 此图表示给定数据集的折线图，用于理解数据集中不同日期的数据。

```python
print("###############################################")
print("    Line Plot for the Diesel Price     ")
print("###############################################")
df_diesel_price.plot()
pyplot.show()
```

###############################################
    Line Plot for the Diesel Price     
###############################################

![](img/2118351f9a7fcd5d9f31c52b02964470_266_0.png)

*图6.20：柴油价格折线图*

**对数图：** 此图表示x轴和y轴上的对数刻度。x轴上的柴油价格(t)与y轴上前一天的柴油价格(t-1)。我们能够观察到数据中存在最小的相关性。如果我们有大量数据，相关性的表示会更明显。

```python
from pandas.plotting import lag_plot
```

### 柴油价格的滞后图

```python
print("###############################################")
print("    Lag plot for the Diesel Price     ")
print("###############################################")
lag_plot(df_diesel_price)
pyplot.show()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_267_0.png)

*图 6.21：柴油价格的滞后图*

**使用3个滞后阶数的自相关：** 除了绘图方法，我们还可以使用统计检验来测试相关性。让我们在数据集上使用`corr()`函数，计算滞后变量与观测值之间的相关性。该检验会生成两个变量的相关性表，并将如前所述，以正相关、负相关和零相关的形式展示，其特定范围在0.5到-0.5之间。

以下代码帮助我们创建柴油价格(t)与前一天柴油价格(t-1)的矩阵

```python
values = pd.DataFrame(df_diesel_price.values)
dataframe = pd.concat([values.shift(3), values.shift(2), values.shift(1), values], axis=1)
print("########################################")
print("    Autocorrelation using 3 lags (corr())      ")
print("########################################")
dataframe.columns = ['t-1', 't+1', 't+2', 't+3']
result = dataframe.corr()
print(result)
print("########################################")
```

### 输出

```
########################################
    Autocorrelation using 3 lags (corr())      
########################################
          t-1       t+1       t+2       t+3
t-1  1.000000  0.850301  0.735969  0.698860
t+1  0.850301  1.000000  0.838991  0.737966
t+2  0.735969  0.838991  1.000000  0.836193
t+3  0.698860  0.737966  0.836193  1.000000
########################################
```

前面的矩阵显示，观测值与滞后=1的值之间存在强正相关（0.85），高于其他组合。

**自相关（AR）图：** 让我们为每个滞后变量绘制相关系数，这是寻找随时间变化的历史数据与预测建模之间关系的最佳实践：

```python
from pandas.plotting import autocorrelation_plot
print("\t########################################")
print("            Autocorrelation (AR) Plots            ")
print("\t########################################")
autocorrelation_plot(df_diesel_price)
pyplot.show()
########################################
```

### 自相关（AR）图

#################################################################

![](img/2118351f9a7fcd5d9f31c52b02964470_269_0.png)

*图 6.22：自相关（AR）图*

- x轴 -> 滞后阶数
- y轴 -> 相关系数 [范围在-1到1之间]
- 实线和虚线表示95%和99%置信区间

观察：高于实线和虚线的相关值比低于它们的值更显著。

让我们使用`plot_acf()`绘制自相关函数，其中水平轴为滞后阶数，垂直轴为相关性。

```python
from pandas import read_csv
from matplotlib import pyplot
print("\t#################################################################")
print("\tAutocorrelation (AR) Plot using ACF function   ")
print("\t#################################################################")
from statsmodels.graphics.tsaplots import plot_acf
plot_acf(df_diesel_price, lags=31)
pyplot.show()
```

### 输出

```
###########################################
    Autocorrelation (AR) Plot using ACF function
###########################################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_270_0.png)

*图 6.23：使用ACF函数的自相关（AR）图*

让我们使用代码进行自回归（AR）并绘制测试和预测结果。

### 自回归（AR）

```python
#Including libraries for Auto-regression (AR)
print("\t\tAuto-regression (AR)")
print("\t\t######################\n")
from statsmodels.tsa.ar_model import AutoReg
from sklearn.metrics import mean_squared_error
from math import sqrt
### load dataset
series = pd.read_csv('diesel_price AR.csv', header=0, index_col=0, parse_dates=True, squeeze=True)
### split dataset for test and train
X = series.values
train, test = X[1:len(X)-5], X[len(X)-5:]
### Implementing Auto-regression using AutoReg algorithm
model = AutoReg(train, lags=10)
model_fit = model.fit()
print("\t########################################")
print("\t   Coefficient for the taken sample for AR   ")
print("\t########################################")
print('\t %s' % model_fit.params)
### make predictions
start=len(train)
end=len(train)+len(test)-1
predictions = model_fit.predict(start, end, dynamic=False)
#looping the prediction
print("\t########################################")
print("\t            Predicted Vs Expected            ")
print("\t########################################")
for i in range(len(predictions)):
    print('\tpredicted=%f, expected=%f' % (predictions[i], test[i]))
rmse = sqrt(mean_squared_error(test, predictions))
print("\t########################################")
print("\tTest RMSE: %.3f" % rmse)
print("\t########################################")
print("\t########################################")
print("\tTest MSE: %.3f" % test_score)
print("\t########################################")
```

### 输出

自回归（AR）

########################

##################################################
用于AR的样本系数
##################################################
[-4.42837797  0.88085754
-0.18652467  0.3274679  -0.32614067  0.3361129
0.25017828  0.22951608  0.04673161  0.11385048  0.27097321]
##################################################
预测值 vs 期望值
##################################################
predicted=9.970689, expected=9.270000
predicted=11.540870, expected=9.360000
predicted=12.922754, expected=7.690000
predicted=15.048094, expected=6.270000
predicted=17.460997, expected=7.080000
##################################################
测试 RMSE: 6.595
##################################################
##################################################
测试 MSE: 0.947
##################################################

### 绘制测试值与预测值

```python
print("\t##################################################")
print("\t          Plotting Test Vs predictions          ")
print("\t##################################################")
def plot_test_predict(x):
    return x
predictions = list()
for x in test_X:
    y = plot_test_predict(x)
    predictions.append(y)
test_score = mean_squared_error(test_y, predictions)
### plot predictions vs expected
pyplot.plot(test_y, color="red")
pyplot.plot(predictions, color="green")
plt.legend(["predictions", "test"], loc="lower right")
pyplot.show()
```

### 输出

```
##################################################
            Plotting Test Vs predictions
##################################################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_273_0.png)

图 6.24：AR - 绘制测试值与预测值

**注意：** 使用自回归（AR）模型，我们可以使用线性回归模型中的滞后值-p作为过去的观测值输入，来预测序列中的下一个值。这完全取决于p值。这个模型非常简单且预测准确。它假设前一个时间步的观测值对于预测下一步的值是有用的。它可以用数学公式 Yt=C+ Σ βiYt-i+εt 表示。使用Excel中的数据分析工具包，我们能够非常快速地构建模型。

### 移动平均（MA）模型

该模型将考虑用于预测的M值（一组值）的数据平均值，这将使用以下公式手动计算：

![](img/2118351f9a7fcd5d9f31c52b02964470_274_0.png)

i → 1.....n
n → 移动平均中的周期数
X → 该周期的需求

我们遵循三种不同的方法来应用MA模型。让我们详细讨论它们：简单移动平均（SMA）、累积移动平均（CMA）和指数移动平均（EMA）。

### 移动平均（MA）的优点

- 非常适合短期预测，灵活、易于使用并能构建趋势
- 它在进行预测时高度支持减少异常值的影响
- 它在进行预测时支持对近期值赋予比旧值更高的重要性
- SMA方法比其他复杂方法提供更快的解决方案，并且已在许多实时应用中得到验证

### 移动平均（MA）的局限性

- 在操作上，由于应用程序中流数据的快速变化，该技术响应较慢。
- 由于其性质，未来的预测无法捕捉周期性模式。

由于底线历史数据点并非实时应用的标志，且在预测时存在差距。

### 移动平均（MA）实现

让我们使用柴油价格数据集，通过简单的步骤来实现MA模型。给定数据集，如*图6.25*所示。

| 销售日期 | 柴油价格 |
|---|---|
| 2022-04-16 | 5 |
| 2022-04-17 | 6 |
| 2022-04-18 | 5.6 |
| 2022-04-18 | 5.12 |
| 2022-04-21 | 5.1 |
| 2022-04-22 | 5.34 |
| 2022-04-24 | 5.45 |
| 2022-04-25 | 4 |
| 2022-04-26 | 6.17 |
| 2022-04-26 | 4.6 |
| 2022-04-29 | 3.2 |
| 2022-04-30 | 5.13 |
| 2022-05-02 | 4.99 |

**图6.25：** *柴油价格数据集*

设Y为价格，并使用AVERAGE函数计算4天后的简单预测，结果如[图6.26](Figure 6.26)所示：

| | A | B | C | H | I |
|---|---|---|---|---|---|
| 1 | 销售日期 | 柴油价格 | 4天后 | | |
| 2 | 2022-04-16 | 5 | | | |
| 3 | 2022-04-17 | 6 | | | |
| 4 | 2022-04-18 | 5.6 | | | |
| 5 | 2022-04-18 | 5.12 | | | |
| 6 | 2022-04-21 | 5.1 | =AVERAGE(B3:B5) | | |
| 7 | 2022-04-22 | 5.34 | AVERAGE(number1, [number2], ...) | | |
| 8 | 2022-04-24 | 5.45 | 5.1867 | | |
| 9 | 2022-04-25 | 4 | 5.2967 | | |
| 10 | 2022-04-26 | 6.17 | 4.9300 | | |
| 11 | 2022-04-26 | 4.6 | 5.2067 | | |
| 12 | 2022-04-29 | 3.2 | 4.9233 | | |
| 13 | 2022-04-30 | 5.13 | 4.6567 | | |
| 14 | 2022-05-02 | 4.99 | 4.3100 | | |
| 15 | 2022-05-03 | 5.2 | 4.4400 | | |
| 16 | 2022-05-04 | 6.08 | 5.1067 | | |
| 17 | 2022-05-05 | 5.95 | 5.4233 | | |
| 18 | 2022-05-06 | 5.13 | 5.7433 | | |
| 19 | 2022-05-07 | 4.8 | 5.7200 | | |
| 20 | 2022-05-08 | 5.1 | 5.2933 | | |
| 21 | 2022-05-09 | 5.67 | 5.0100 | | |
| 22 | 2022-05-10 | 5.98 | 5.1900 | | |

图6.26：使用Average函数实现MA

历史价格和未来价格的折线图如[图6.27](#)所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_279_0.png)

**图6.27：** *MA实现 - 历史价格和未来价格的折线图*

让我们用数学方法做更多事情。MA方法的公式如下：

$$Y_t = C + \varepsilon_t + \Theta_1 \varepsilon_{t-1} + \Theta_2 \varepsilon_{t-2} + ... + \Theta_q \varepsilon_{t-q}$$

其中，

- $\Theta_i$ -> 系数
- $\varepsilon_t$ -> 白噪声
- $q$ -> 移动平均模型的阶数

一个非常简单的方法是使用Excel表格实现MV，就像我们之前为AM模型所做的那样。

让我们开始MA分析。选择`数据`主菜单，然后点击`数据分析`选项卡，如[图6.28](#)所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_280_0.png)

**图6.28：** *步骤1 - 从数据菜单中选择数据分析选项*

点击数据分析选项卡后，您将看到一个`数据分析`弹出窗口，如[图6.29](Figure 6.29)所示。

![](img/2118351f9a7fcd5d9f31c52b02964470_281_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_281_1.png)

**图6.29：** *步骤2 - 从数据分析中选择移动平均模型*

配置输入、输出、残差和用于回归分析的新工作表。[图6.30](Figure_6.30)显示了移动平均模型输入配置弹出窗口。

![](img/2118351f9a7fcd5d9f31c52b02964470_282_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_282_1.png)

图6.30：步骤3 - 配置移动平均模型

对于我们的分析，我们将进行以下配置：

- 输入区域 -> 柴油价格
- 输出区域 ->
- 标志位于第一行 -> 勾选
- 间隔 -> 数字
- 标准误差 -> 勾选
- 图表输出 -> 勾选

图6.31显示了移动平均模型有效输入配置弹出窗口。

![](img/2118351f9a7fcd5d9f31c52b02964470_283_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_283_1.png)

图6.31：步骤4 - 配置移动平均模型（有效输入）

配置完成后，点击确定，Excel将创建图6.32，向您显示间隔的预测值和标准误差列，以及图表[实际值 vs 预测值]

| 销售日期 | 柴油价格 | 预测价格 | 标准误差 |
| :--- | :--- | :--- | :--- |
| 2022-04-16 | 5 | #N/A | #N/A |
| 2022-04-17 | 6 | #N/A | #N/A |
| 2022-04-18 | 5.6 | 5.53 | #N/A |
| 2022-04-18 | 5.12 | 5.57 | #N/A |
| 2022-04-21 | 5.1 | 5.27 | 0.28 |
| 2022-04-22 | 5.34 | 5.19 | 0.29 |
| 2022-04-24 | 5.45 | 5.30 | 0.16 |
| 2022-04-25 | 4 | 4.93 | 0.55 |
| 2022-04-26 | 6.17 | 5.21 | 0.78 |
| 2022-04-26 | 4.6 | 4.92 | 0.80 |
| 2022-04-29 | 3.2 | 4.66 | 1.03 |
| 2022-04-30 | 5.13 | 4.31 | 0.98 |
| 2022-05-02 | 4.99 | 4.44 | 1.02 |
| 2022-05-03 | 5.2 | 5.11 | 0.57 |
| 2022-05-04 | 6.08 | 5.42 | 0.50 |
| 2022-05-05 | 5.95 | 5.74 | 0.40 |

*图6.32：移动平均模型输出 - 预测价格和标准误差*

预测值是通过使用=AVERAGE(B2:B4)公式计算过去3个值的平均值得到的，标准误差是通过=SQRT(SUMXMY2(B4:B6, C4:C6)/3)公式计算的：

![](img/2118351f9a7fcd5d9f31c52b02964470_285_0.png)

图6.33：移动平均模型输出 - 预测价格和标准误差及其公式

图6.34显示了使用移动平均模型的实际值与预测值的折线图。

![](img/2118351f9a7fcd5d9f31c52b02964470_285_1.png)

图6.34：移动平均模型输出 - 折线图

使用这个MV模型，我们可以通过参考图表来更好地预测未来，图表显示移动平均值是基于先前值变化的，同样地，我们可以预测第5天、第7天和第9天作为间隔，并使用我们在前面步骤中所做的简单过程进行预测。

采用类似的方法，我们可以使用Excel表格和Python代码构建简单移动平均（SMA）、累积移动平均（CMA）和指数移动平均（EMA）模型。

**简单移动平均（SMA）：** 在此模型中，一个周期内的数值数量除以所考虑的总周期数。简而言之，是指在指定周期内的平均值，以及在计算过程中具有恒定大小M的滑动窗口。

$$SMA = \left\{ \frac{X_1 + X_{t-1} + X_{t-2} + X_{t-3} + \dots + X_{M-(n-1)}}{M} \right\}$$

在以下计算中，M始终为3。

![](img/2118351f9a7fcd5d9f31c52b02964470_286_0.png)

*图6.35：柴油价格数据集的SMA计算及其公式*

*图6.36*显示了使用SMA模型的实际值与预测值的折线图。

![](img/2118351f9a7fcd5d9f31c52b02964470_287_0.png)

图6.36：柴油价格数据集的SMA折线图

此处，图表展示了柴油价格的走势，它基于历史值预测并忽略了每日价格波动。

### 使用Python实现SMA

让我们使用Python代码和柴油数据集来实现SMA模型，并绘制折线图以理解其走势。

```
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot
#load dataset for SMA model analysis
df_diesel_price_MA = pd.read_csv('diesel_price MA - Python.csv', header=0, index_col=0)
df_diesel_price_MA['SMA-1'] = df_diesel_price_MA.Diesel_price.rolling(3, min_periods=1).mean()
df_diesel_price_MA['SMA-2'] = df_diesel_price_MA.Diesel_price.rolling(5, min_periods=1).mean()
colors = ['green', 'red', 'blue']
df_diesel_price_MA.plot(color=colors, linewidth=3, figsize=(12,6))
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(labels =['Diesel Price', '3-Days SMA', '5-Day SMA'], fontsize=14)
plt.title('Diesel_price', fontsize=20)
plt.xlabel('Sale_Date', fontsize=16)
plt.ylabel('Diesel_price', fontsize=16)
print("\t\t\t########################################")
print("\t\t\t     Simple Moving Average (SMA): - Plot")
print("\t\t\t########################################")
```

########################################
     Simple Moving Average (SMA): - Plot
########################################

![](img/2118351f9a7fcd5d9f31c52b02964470_289_0.png)

图6.37：使用Python代码绘制的柴油价格SMA折线图（3天和5天）

我们能够观察到SMA的3天和5天间隔，以及历史数据集。

**累积移动平均（CMA）：** 简单来说，CMA是先前数据的无权重平均值，并随着时间间隔*t*延续到当前数据。其中，窗口的大小随着时间的推移而发展和增大。

在以下计算中，M不断增加。

$$CMA = \left\{ \frac{X_1 + X_2 + X_3 + ... + X_t}{M} \right\}$$

![](img/2118351f9a7fcd5d9f31c52b02964470_290_0.png)

图 6.38：CMA 模型输出 – 预测价格及公式

图 6.39 展示了使用 CMA 模型得到的实际值与预测值的折线图。

![](img/2118351f9a7fcd5d9f31c52b02964470_290_1.png)

图 6.39：柴油价格数据集的 CMA 模型折线图

### 使用 Python 实现 CMA

让我们使用 Python 代码，结合柴油数据集来实现 CMA 模型，并绘制折线图以理解其变动趋势。

```
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot
#load dataset for CMA model analysis
df_diesel_price_CMA = pd.read_csv("diesel_price CMA.csv",
header=0, index_col=0)
df_diesel_price_CMA.index.name = 'Sale_Date'
df_diesel_price_CMA['average_price'] =
df_diesel_price_CMA.mean(axis=1)
df_diesel_price_CMA['CMA'] =
df_diesel_price_CMA.average_price.expanding().mean()
df_diesel_price_CMA[['average_price',
'CMA']].plot(color=colors, linewidth=3, figsize=(12,6))
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(labels =['Average price', 'Cumulative Moving
Average'], fontsize=14)
plt.title('Diesel', fontsize=20)
plt.xlabel('Sala_Date', fontsize=16)
plt.ylabel('Diesel Price', fontsize=16)
print("\t\t##########################################
########")
print("\t\t          Cumulative Moving Average Plot for
Diesel          ")
print("\t\t##########################################
########")
```

##########################################
########
          Cumulative Moving Average Plot for Diesel          
##########################################
########

![](img/2118351f9a7fcd5d9f31c52b02964470_292_0.png)

图 6.40：使用 Python 代码绘制的柴油价格数据集 CMA 模型折线图

**指数移动平均 (EMA)：** 该模型对变化的反应更快，比其他方法（SMA 和 CMA）更敏感。由于此方法用于过滤噪声并勾勒出近期时刻的轮廓，因此每个数据点的权重会随时间逐渐减小。

该方法的数学表示如下：

$$EMA = \begin{cases} x_0 & t=0 \\ \beta x_t + (1-\beta)EMA_{t-1} & t>0 \end{cases}$$

- $\beta$ 是平滑因子 [取值范围从 0 到 1]。
- $x_t$ 是时间(t)期间数据集中的观测值。

在以下计算中，当前和先前数据点的平滑因子分别为 0.1 和 0.9：

![](img/2118351f9a7fcd5d9f31c52b02964470_293_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_293_1.png)

图 6.41：EMA 模型输出 – 预测价格及公式

图 6.42 展示了使用 EMA 模型得到的实际值与预测值的折线图。

![](img/2118351f9a7fcd5d9f31c52b02964470_293_2.png)

图 6.42：柴油价格数据集的 EMA 模型折线图

### 使用 Python 实现 EMA

让我们使用 Python 代码，结合柴油数据集来实现 EMA 模型，并绘制折线图以理解其变动趋势。

```
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot
#load dataset for EMA model analysis
df_diesel_price_EMA = pd.read_csv("diesel_price EMA.csv",
header=0, index_col=0)

df_diesel_price_EMA.index.name = 'Sale_Date'
df_diesel_price_EMA['average_price'] =
df_diesel_price_EMA.mean(axis=1)
df_diesel_price_EMA['EMA'] =
df_diesel_price_EMA.average_price.expanding().mean()
### smoothing factor - 0.1,0.25,.5
df_diesel_price_EMA['EMA_0.1'] =
df_diesel_price_EMA.average_price.ewm(alpha=0.1,
adjust=False).mean()
df_diesel_price_EMA['EMA_0.25'] =
df_diesel_price_EMA.average_price.ewm(alpha=0.25,
adjust=False).mean()
df_diesel_price_EMA['EMA_0.5'] =
df_diesel_price_EMA.average_price.ewm(alpha=0.5,
adjust=False).mean()

colors = ['orange','blue', 'green', 'red']
df_diesel_price_EMA[['average_price',
'EMA_0.1','EMA_0.25','EMA_0.5']].plot(color=colors,
linewidth=3, figsize=(12,6))
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(labels =['Average price',
'EMA_0.1','EMA_0.25','EMA_0.5'], fontsize=14)
plt.title('Diesel', fontsize=20)
plt.xlabel('Sala_Date', fontsize=16)
plt.ylabel('Diesel Price', fontsize=16)
print("\t\t########################################################################################")
print("\t\t          Exponential Moving Average Plot for Diesel          ")
print("\t\t########################################################################################")
```

########################################################################################
          Exponential Moving Average Plot for Diesel
########################################################################################

![](img/2118351f9a7fcd5d9f31c52b02964470_295_0.png)

*图 6.43：* 使用 Python 代码绘制的柴油价格数据集 EMA 模型折线图（EMA .1, .25, .5）

[图 6.43](Figure_6.43) 展示了平滑因子为 .1、.25 和 .5 的 EMA 及其变动。

到目前为止，我们已经讨论了 AR 和 MA 模型及其实现。现在让我们关注 ARMA 模型。

**注意：** 移动平均 (MA) 模型在预测时总是考虑所考虑的 M 值（一组值）的数据平均值，这将使用以下公式 **MA = Σ Xi/n** 手动计算。我们可以遵循其子集中的任何技术——简单移动平均 (SMA)、累积移动平均 (CMA) 和指数移动平均 (EMA)。这个模型非常简单且预测准确。与 AR 模型类似，我们可以在 Excel 中使用分析工具库，并且可以非常快速地构建模型。

### ARMA 模型

该模型结合了自回归和移动平均模型，并基于过去值进行预测，这与 AR 和 MA 模型非常相似，

![](img/2118351f9a7fcd5d9f31c52b02964470_296_0.png)

图 6.44：ARMA 模型

有时在使用 AR 和 MA 模型时会出现准确性问题，这就是引入 ARMA (p,q) 的原因，它也被称为“自回归移动平均”模型。在这个模型中，涉及两个不同的多项式过程，一部分用于自回归，另一部分用于移动平均。此模型仅适用于平稳数据。

该模型的数学表示如下：

$$Y_t = C + \sum \beta_i Y_{t-i} + \varepsilon_t + \sum_{i=1}^{q} \theta_i \varepsilon_{t-i}$$

其中，

$$\sum \beta_i Y_{t-i} + \varepsilon_t$$ 代表 AR 模型

$$\sum_{i=1}^{q} \theta_i \varepsilon_{t-i}$$ 代表 MV 模型

ARMA 模型最适合预测平稳数据序列。因此，为了支持平稳和非平稳序列以实现高灵活性和准确性，开发了 ARIMA。

### 自回归积分移动平均 (ARIMA)

这里我们有三个主要组成部分：AR、MA 和积分，以增强模型对平稳和非平稳序列的处理能力。我们应该始终记住，在时间序列分析 (TSA) 中，非平稳数据应转换为平稳数据以进行分析和预测。

在此模型中，自回归 (AR) 部分构成回归分析，帮助我们指示数据集中其他变化因素对因变量的影响强度，而移动平均 (MA) 则通过研究近期值相对于旧值的变化，帮助我们从其自身序列中预测未来时间序列的变动。

这里主要的工具过程是积分 (I)，借助差分步骤，通过移除季节性并生成趋势分量来生成平稳时间序列数据。更多详情请参考 [第 3 章，时间序列分析及其组成部分](Chapter 3, Time Series Analysis and Its Components)。

该模型表示为 **ARIMA(p, d, q)**，因为它整合了 AR、MA 模型和差分步骤。

- p-> 滞后观测值的数量和滞后阶数
- d-> 差分阶数
- q-> 移动平均阶数

### ARIMA(p, d, q)

![](img/2118351f9a7fcd5d9f31c52b02964470_298_0.png)

**使用Python实现ARIMA：** 实现过程简单易行。我们可以从`statsmodels`库中获取相关功能，步骤如下：

- 调用`ARIMA()`函数，并传入`p`、`d`和`q`参数来创建模型对象
- 通过调用模型对象的`fit()`函数来准备训练数据
- 通过调用`predict()`函数并指定预测所需的参数

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline
df_diesel_price_ARIMA = pd.read_csv("diesel_price ARIMA.csv", header=0, index_col=0)
df_diesel_price_ARIMA["Diesel_price"].plot(figsize=(8,5))
```

![](img/2118351f9a7fcd5d9f31c52b02964470_299_0.png)

图6.46：柴油价格数据集折线图

```python
from statsmodels.graphics.tsaplots import plot_acf,plot_pacf
import statsmodels.api as sm
print("################################################################")
print("            Plotting ACF and PACF - given dataset              ")
print("################################################################")
fig = plt.figure(figsize=(12,8))
ax1 = fig.add_subplot(211)
fig = sm.graphics.tsa.plot_acf(df_diesel_price_ARIMA["Diesel_price"].dropna(),lags=20,ax=ax1)
ax2 = fig.add_subplot(212)
fig = sm.graphics.tsa.plot_pacf(df_diesel_price_ARIMA["Diesel_price"].dropna(),lags=25,ax=ax2)
```

################################################################
            绘制给定数据集的ACF和PACF图              
################################################################

![](img/2118351f9a7fcd5d9f31c52b02964470_300_0.png)

图6.47：柴油价格数据集的自相关和偏自相关图

使用`statsmodels`构建ARIMA模型，参数为`(p=1, q=0, d=0)`，你可以对不同的`p`、`q`和`d`值进行类似的试验。

```python
from statsmodels.tsa.arima.model import ARIMA
print("###############################################")
print("              ARIMA Model Building              ")
print("###############################################")
model = ARIMA(df_diesel_price_ARIMA['Diesel_price'], order=(1,0,0))
model_fit=model.fit()
model_fit.summary()
```

```
###############################################
              ARIMA模型构建              
###############################################
```

### SARIMAX结果

| 因变量： | Diesel_price | 观测值数量： | 260 |
| :--- | :--- | :--- | :--- |
| 模型： | ARIMA(1, 0, 0) | 对数似然值 | -159.659 |
| 日期： | 2023年6月8日，星期四 | AIC | 325.319 |
| 时间： | 00:35:33 | BIC | 336.001 |
| 样本： | 0 | HQIC | 329.613 |
| | - 260 | | |
| 协方差类型： | opg | | |

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| const | 6.7619 | 0.372 | 18.154 | 0.000 | 6.032 | 7.492 |
| ar.L1 | 0.6760 | 0.075 | 8.999 | 0.000 | 0.529 | 0.823 |
| sigma2 | 1.2544 | 0.186 | 6.761 | 0.000 | 0.891 | 1.618 |

| Ljung-Box (L1) (Q)： | 3.15 | Jarque-Bera (JB)： | 202.66 |
| :--- | :--- | :--- | :--- |
| Prob(Q)： | 0.08 | Prob(JB)： | 0.00 |
| 异方差性 (H)： | 0.00 | 偏度： | -0.02 |
| Prob(H) (双侧)： | 0.00 | 峰度： | 7.32 |

图6.48：使用Python代码得到的ARIMA输出结果

```python
model_fit.forecast(100)
```

### 输出

```
260    6.761891
261    6.761891
262    6.761891
263    6.761891
264    6.761891
...
355    6.761891
356    6.761891
357    6.761891
358    6.761891
359    6.761891
Name: predicted_mean, Length: 100, dtype: float64
```

### 基于绘图的实际值与预测值对比

```python
df_diesel_price_EMA['forecast']=model_fit.predict(start=10,end=100,dynamic=True)
df_diesel_price_EMA[['Diesel_price','forecast']].plot(figsize=(12,8))
print("\t\t\t########################################")
print("\t\t\t 实际值与预测值对比图 ")
print("\t\t\t########################################")
```

########################################
实际值与预测值对比图
########################################

![](img/2118351f9a7fcd5d9f31c52b02964470_303_0.png)

图6.49：ARIMA实际值与预测值对比图

### 时间序列分析与预测流程

到目前为止，我们已经讨论了各种时间序列分析与预测方法及其经典案例。图6.50展示了完整的时间序列分析与预测流程，以便清晰理解。

![](img/2118351f9a7fcd5d9f31c52b02964470_304_0.png)

图6.50：时间序列分析与预测流程

### 模型的适用性

在时间序列分析与预测模型中，我们有多种选择，但必须在合适的场景选择合适的模型，这是数据科学家和机器学习工程师的一项关键任务。以下是一些要点：

如果你相信在时间序列数据中，前一个值 $Y_{t-1}$ 对下一个值有直接影响，那么你会选择自回归（**AR**）模型。

如果你相信差分的加权和 $\sum \theta_i \epsilon_t$ 对给定时间序列有直接影响，那么你会选择移动平均（**MA**）模型。

关于ARIMA，我们之前已经讨论过，在**ARIMA** [$\sum \beta_i Y_{t-i} + \epsilon_t + \sum \theta_i \epsilon_{t-i}$] 中，**AR**、**MA**和**积分**方面的结合增强了模型对平稳和非平稳序列的整体处理能力。我们应该记住，在时间序列分析中，非平稳数据应始终转换为平稳数据以进行分析和预测。

### 结论

在本章中，我们详细讨论了用于时间序列分析与预测的统计模型及其重要性，并给出了清晰的示例。我们探讨了关键参数的考量以及如何开始构建模型。

我们探索了从AR、MR、ARMR到ARIMA的各种统计模型，并清晰地解释了它们的优点和局限性。

我们使用示例数据集，通过Excel和Python代码，对AR、MR和ARIMA模型进行了实验和实现，并进行了可视化。

本章将为时间序列分析与预测的统计模型、局限性、优点、特性以及各种数据实现技术提供扎实的理解。

在下一章中，我们将讨论时间序列分析中的指数平滑和ETS方法，以及它们的特性、重要性和各种类型。随后将探讨ETS（误差、趋势、季节性）、指数加权移动平均（EWMA）、单指数平滑（SES）、霍尔特线性趋势和温特斯模型。

### 要点回顾

在本章中，记住以下几点将对全书内容大有裨益：

- 理解用于时间序列分析与预测的不同统计模型及其重要性，并辅以清晰示例。
- 探索了与统计模型密切相关的各种参数，包括数据量、时间范围大小、预测更新频率和频率的顺序。
- 理解用于时间序列分析与预测的不同统计模型及其优点和局限性。
    - AR（p-滞后）
    - MR（q-滞后）
    - AR+MR=ARMR（p-滞后）+（q-滞后）
    - AR+I+MR=ARIMA [（p-滞后）+d-阶差分+（q-滞后）]
- 详细研究移动平均（MA）模型及其子类型：简单移动平均（SMA）、累积移动平均（CMA）和指数移动平均（EMA）模型。
- 自回归积分移动平均（ARIMA）的工作原理、时间序列分析与预测流程。

## 第7章

### 理解时间序列分析中的指数平滑和ETS方法

### 引言

在上一章中，我们详细讨论了用于时间序列分析与预测的统计模型及其重要性，并给出了清晰的示例。我们探讨了关键参数的考量以及如何开始构建模型。我们探索了从AR、MR、ARMR到ARIMA的各种统计模型，并清晰地解释了它们的优点和局限性。我们使用示例数据集，通过Excel和Python代码，对AR、MR和ARIMA模型进行了实验和实现，并进行了可视化。本章将帮助我们探索时间序列分析中的指数平滑和ETS方法，以及它们的特性和各种类型。ETS（误差、趋势、季节性）。讨论更多模型——简单移动平均（SMA）、指数加权移动平均（EWMA）、单指数平滑（SES）、霍尔特线性趋势模型和温特斯模型。

### 结构

在本章中，我们将讨论以下主题：

- 理解指数平滑及其类型
- ETS技术
- ETS特性和类型
- 详细研究SMA、EWMA和SES
- 霍尔特线性趋势模型

#### 理解指数平滑

指数平滑是使用单变量时间序列数据进行时间序列分析和预测的强大方法之一，它使用指数窗口函数。其工作原理是为过去的观测值分配指数递减的权重，以此作为滞后项加权线性组合的预测值，其假设是未来值在某种程度上会接近近期的过去值。当时间序列因子随时间变化缓慢时，这种方法最为适用，这也是为什么它在模式上可能表现为季节性或系统性趋势。此方法无噪声或噪声极低。

此技术仅需三类数据：

- 需要最近时期的预测数据点。
- 需要该时期的实际数据点。
- 需要适当的平滑常数。

在过程结束时，一个**权重因子**反映了给定数据点相对于近期数据值的权重。

从数学上，我们可以用以下公式表示此方法：

$$F_t = \alpha A_{t-1} + (1 - \alpha) F_{t-1}$$

- Ft -> 预测需求
- α -> 平滑常数
- At-1 -> 实际需求 [上一时期]
- Ft-1 -> 预测需求 [上一时期]

### 指数平滑的优点

- 它通过考虑实际预测值与实际发生值之间的差异，从给定的数据序列中产生准确的预测。
- 在此方法中，近期的观测值扮演着重要角色，因为随机和噪声变化被忽略了。
- 使用单变量时间序列数据和平滑常数，它易于学习和应用。

### 指数平滑的局限性

- 适用于短期预测，前提是数据序列不存在周期性变化。
- 在预测给定时间序列数据中存在的季节性变化数据点时，它会表现出不准确的结果。

### 使用 Excel 实现指数平滑

让我们使用我们的柴油价格数据集，通过简单的步骤来实现 AR 模型。给定数据集，如*图 7.1*所示：

| Sale_Date | Diesel price |
|---|---|
| 16-04-2022 | 5 |
| 17-04-2022 | 6 |
| 18-04-2022 | 5.6 |
| 18-04-2022 | 5.12 |
| 21-04-2022 | 5.1 |
| 22-04-2022 | 5.34 |
| 24-04-2022 | 5.45 |
| 25-04-2022 | 4 |
| 26-04-2022 | 6.17 |
| 26-04-2022 | 4.6 |
| 29-04-2022 | 3.2 |

图 7.1：柴油价格数据集

数据集准备好后，我们必须开始进行数据分析。为此，我们必须按照以下步骤在 **Excel** 中启用 **数据分析工具库**。我们在 [第 6 章，探索时间序列模型 - AR, MA, ARMA, 和 ARIMA](第 6 章，探索时间序列模型 - AR, MA, ARMA, 和 ARIMA) 中详细讨论了这一点。

MS-Excel 也提供了实现 **指数平滑** 的选项。让我们探索如何做到这一点。

让我们开始指数平滑分析。选择 `数据` 主菜单，然后点击 `数据分析` 选项卡，如 [图 7.2](图 7.2) 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_311_0.png)

*图 7.2：步骤-1 从数据菜单中选择数据分析选项*

点击 `数据分析` 选项卡后，您将看到一个 `数据分析` 弹出屏幕，如 [图 7.3](图 7.3) 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_312_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_312_1.png)

**图 7.3：** 步骤-2 从数据分析中选择指数平滑模型

配置指数平滑的输入、输出、阻尼因子和新工作表。

![](img/2118351f9a7fcd5d9f31c52b02964470_313_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_313_1.png)

图 7.4：步骤-3 配置指数平滑模型

对于我们的分析，我们将遵循以下配置：

- 输入区域 -> 柴油价格
- 输出区域 -> 取决于输入
- 阻尼因子 -> 0 到 1 之间的范围（平滑图形）
- 标准误差 -> 勾选
- 图表输出 -> 勾选

![](img/2118351f9a7fcd5d9f31c52b02964470_314_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_314_1.png)

*图 7.5：步骤-4 配置指数平滑模型（有效输入）*

配置完成后，点击确定，Excel 将创建 [图 7.6](图_7.6) 向您显示预测值和标准误差列，以及图表 [实际值 vs 预测值]。

预测值使用公式 =0.5*B4+0.5*C3 计算，标准误差使用公式 =SQRT(SUMXMY2(B5:B7,C4:C6)/3) 计算。

| Sale_Date | Diesel_price | Forecasting | Standard Errors |
| :--- | :--- | :--- | :--- |
| 16-04-2022 | 5 | #N/A | #N/A |
| 17-04-2022 | 6 | 6.00 | #N/A |
| 18-04-2022 | 5.6 | 5.80 | #N/A |
| 18-04-2022 | 5.12 | 5.46 | #N/A |
| 21-04-2022 | 5.1 | 5.28 | 0.50 |
| 22-04-2022 | 5.34 | 5.31 | 0.45 |
| 24-04-2022 | 5.45 | 5.38 | 0.23 |
| 25-04-2022 | 4 | 4.69 | 0.80 |
| 26-04-2022 | 6.17 | 5.43 | 1.17 |
| 26-04-2022 | 4.6 | 5.02 | 1.26 |
| 29-04-2022 | 3.2 | 4.11 | 1.43 |
| 30-04-2022 | 5.13 | 4.62 | 1.29 |
| 02-05-2022 | 4.99 | 4.80 | 1.22 |
| 03-05-2022 | 5.2 | 5.00 | 0.67 |
| 04-05-2022 | 6.08 | 5.54 | 0.70 |
| 05-05-2022 | 5.95 | 5.75 | 0.70 |
| 06-05-2022 | 5.13 | 5.44 | 0.75 |
| 07-05-2022 | 4.8 | 5.12 | 0.56 |
| 08-05-2022 | 5.1 | 5.11 | 0.51 |

**图 7.6：** 指数平滑模型输出 – 预测价格和标准误差

预测值和标准误差的计算如 [图 7.7](图 7.7) 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_316_0.png)

图 7.7：指数平滑模型输出 – 预测价格和标准误差及公式

图 7.8 显示了指数平滑模型的折线图（实际值 vs. 预测值）。

![](img/2118351f9a7fcd5d9f31c52b02964470_316_1.png)

图 7.8：指数平滑模型输出 – 折线图（实际值 vs. 预测值）

尝试将阻尼因子更改为 0.7 和 0.9 并运行指数平滑。根据阻尼因子，alpha 值会进行调整，并且随着阻尼因子值的增加，图形的线条会变得更平滑。

- **波动性较大的数据**
  - 如果阻尼因子较低（~0.1），则 alpha 较高（~0.9）
- **波动性较小的数据**
  - 如果阻尼因子较高（~0.9），则 alpha 较低（~0.1）

### 指数平滑的类型

指数平滑方法进一步分为三种方法，用于估计指数平滑。它们如下：

- 一次指数平滑
- 二次指数平滑
- 三次指数平滑

![](img/2118351f9a7fcd5d9f31c52b02964470_317_0.png)

*图 7.9：指数平滑方法的类型*

- **一次指数平滑 (SES)：** 此方法用于没有季节性模式或趋势的单变量时间序列数据。它有一个称为平滑因子的单一参数，用 alpha (α) 表示，范围在 0 到 1 之间，用于控制过去观测值的影响，其影响随着基础指数平滑方法呈指数递减。

数学上用以下公式表示：

$s_t = \alpha x_t + (1 - \alpha)s_{t-1}$

其中，

- $s_t$ -> 当前平滑统计量（$x_t$ 的）
- $s_{t-1}$ -> 先前的平滑统计量
- $\alpha$ -> 平滑因子（范围 0 到 1）
- $t$ -> 时间

**二次指数平滑 (DES)：** 名称意味着两个参数在此平滑方法中起着至关重要的作用，并且最适合具有线性趋势但没有季节性模式的数据。这些参数是 alpha($\alpha$) 和 beta($\beta$)，第一个用于水平，第二个用于趋势。

此方法展示了具有线性和指数趋势的平滑。它分别以加法和乘法两种独立的方式支持这两种趋势。

- 加法趋势：具有线性趋势的 DES。
- 乘法趋势：具有指数趋势的 DES。

这也称为**二阶指数平滑**技术。

数学上用以下公式表示：

$Y_{t+1} = L_t + (h)T_t$
$L_t = \alpha Y_t + (1 - \alpha)(L_{t-1} + T_{t-1})$
$T_t = \beta(L_t - L_{t-1}) + (1 - \beta)T_{t-1}$

其中，

- $L$ -> 水平
- $T$ -> 趋势
- $Y_{t+1}$ -> 时间 $t+1$ 的值
- $L_t$ -> 时间 $t$ 的水平值
- $T_t$ -> 时间 $t$ 的趋势值

### 三次指数平滑（TES）

这也是指数平滑技术的扩展之一，除了 alpha($\alpha$) 和 beta($\beta$) 之外，还有 gamma($\gamma$)。它支持具有趋势和季节性模式的单变量时间序列数据的季节性，并控制对季节性成分的影响。此方法也称为 **Holt-Winters** 指数平滑。

- Alpha($\alpha$) -> 水平参数
- Beta($\beta$) -> 趋势参数
- Gamma($\gamma$) -> 季节性参数
- h -> 预测范围

- 加法趋势：具有线性季节性的 TES。
- 乘法趋势：具有指数季节性的 TES。

数学公式如下：

```
$S_0=x_0$

$S_t= \alpha x_t/C_{t-L}+(1- \alpha)(S_{t-1}+b_{t-1})$

$b_t= \beta(S_t-S_{t-1})+(1- \beta)b_{t-1}$

$C_t= \gamma x_t/S_t+(1- \gamma)C_{t-L}$
```

其中，

- $\alpha$ -> 平滑因子（范围 0 到 1）
- $\beta$ -> 趋势平滑因子（范围 0 到 1）
- $\gamma$ -> 季节性变化平滑因子（范围 0 到 1）
- t -> 时间段
- $b_t$ -> 时间“t”的趋势最佳估计值
- $C_t$ -> 时间“t”的季节性校正因子
- $S_t$ -> 平滑统计量
- $S_{t-1}$ -> 上一个平滑统计量

### 使用 Excel 进行时间序列分析与预测的三次指数平滑模型

季节性柴油数据集如 *图 7.10* 所示：

| 日期 | 柴油价格 |
| :--- | :--- |
| 2022-04-16 | 7.25 |
| 2022-04-17 | 7.07 |
| 2022-04-18 | 6.25 |
| 2022-04-19 | 5.75 |
| 2022-04-20 | 5.53 |
| 2022-04-21 | 5.81 |

*图 7.10：季节性柴油数据集*

[图 7.11](Figure 7.11) 展示了柴油数据集的折线图，以理解时间序列数据。

![](img/2118351f9a7fcd5d9f31c52b02964470_321_0.png)

图 7.11：季节性柴油数据集图表

TES 技术使用季节-1 并找到一些初始值，以预测季节-2。

**步骤-1：** 确定周期并找出季节的长度。在我们的例子中，一个季节有四个周期。季节-1 的结束是第四个周期。

**步骤-2：** 让我们从 5.5 L_t 和 T_t 1.2 开始，并计算 L_t + T_t。

![](img/2118351f9a7fcd5d9f31c52b02964470_321_1.png)

图 7.12：为柴油数据集初始化 Lt、Tt 和 Lt+Tt

**步骤-3：** 使用 `=B2/AVERAGE(B2:B5)` 公式找到季节性，如下所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_322_0.png)

图 7.13：从柴油数据集中找到第一个季节性

第一个季节性因子在步骤 3 中得出：

![](img/2118351f9a7fcd5d9f31c52b02964470_322_1.png)

图 7.14：从柴油数据集中得出第一个季节性

### 步骤-4：找到第二个季节的预测值。

让我们计算水平（Lt）、趋势（Tt）、Lt、Tt 和 dt/Lt 的总和。

水平（Lt）：使用 `= (O5*B6) / L2+ (1-O5) * J5` 公式：

![](img/2118351f9a7fcd5d9f31c52b02964470_322_2.png)

图 7.15：从柴油数据集中计算水平（Lt）

为季节性柴油数据集计算的水平（Lt）如 [图 7.16](#) 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_323_0.png)

趋势（Tt）：使用 `=O6*(H6-H5)+(1-O6)*I5` 公式：

![](img/2118351f9a7fcd5d9f31c52b02964470_323_1.png)

为季节性柴油数据集计算的趋势（Tt）如 [图 7.18](#) 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_324_0.png)

图 7.18：从柴油数据集中得出的趋势（Tt）

Lt+Tt：使用 `=H6+I6` 公式：

![](img/2118351f9a7fcd5d9f31c52b02964470_324_1.png)

图 7.19：从柴油数据集中计算水平（Lt）+ 趋势（Tt）

dt/Lt：使用 `=B6/H6` 公式：

![](img/2118351f9a7fcd5d9f31c52b02964470_324_2.png)

图 7.20：从柴油数据集中计算 dt/Lt

为季节性柴油数据集计算的 dt/Lt 如 [图 7.21](Figure 7.21) 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_325_0.png)

第二个季节的季节性因子 `=O7*K6+ (1-O7) *L2`

![](img/2118351f9a7fcd5d9f31c52b02964470_325_1.png)

所有值都已准备好，可以计算数据集中的其余行。

![](img/2118351f9a7fcd5d9f31c52b02964470_325_2.png)

**步骤-6：** 将单元格拖动到数据集的底部。

| | 时间段 | Ft | Lt | Tt | Lt+Tt | dt/Lt | St |
|---|---|---|---|---|---|---|---|
| 季节-1 | 1 | | | | | | 1.10 |
| | 2 | | | | | | 1.07 |
| | 3 | | | | | | 0.95 |
| | 4 | | 5.5 | 1.2 | 6.7 | | 0.87 |
| 季节-2 | 5 | 7.38 | 5.86 | 0.78 | 6.64 | 0.94 | 1.02 |
| | 6 | 7.13 | 5.86 | 0.39 | 6.25 | 0.99 | 1.02 |
| | 7 | 5.94 | 5.86 | 0.39 | 6.25 | 1.07 | 1.02 |
| | 8 | 5.46 | 5.86 | 0.39 | 6.25 | 1.08 | 1.02 |
| 季节-3 | 9 | 6.39 | 5.86 | 0.39 | 6.25 | 1.03 | 1.02 |
| | 10 | 6.39 | 5.86 | 0.39 | 6.25 | 0.96 | 1.02 |
| | 11 | 6.39 | 5.86 | 0.39 | 6.25 | 0.99 | 1.02 |
| | 12 | 6.39 | 5.86 | 0.39 | 6.25 | 1.17 | 1.02 |
| 季节-4 | 13 | 6.39 | 5.86 | 0.39 | 6.25 | 1.25 | 1.02 |
| | 14 | 6.39 | 5.86 | 0.39 | 6.25 | 1.16 | 1.02 |
| | 15 | 6.39 | 5.86 | 0.39 | 6.25 | 1.06 | 1.02 |
| | 16 | 6.39 | 5.86 | 0.39 | 6.25 | 0.97 | 1.02 |

图 7.24：TES 数据集

现在，让我们将预测值添加到折线图中并查看结果。图 7.25 显示了根据先前计算得出的三次指数平滑预测。

![](img/2118351f9a7fcd5d9f31c52b02964470_326_0.png)

图 7.25：TES 折线图

### 使用 Python 实现 SES 和 DES 模型

使用 diesel_price TES – Python.CSV 文件将实现 SES 和 DES。

```python
#load basic libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
#load statsmodels
from statsmodels.tsa.api import ExponentialSmoothing, SimpleExpSmoothing, Holt
%matplotlib inline

df_diesel_price = pd.read_csv('diesel_price TES - Python.CSV', header=0, index_col=0)
df_diesel_price.head()
```

### 输出

| 日期 | 柴油价格 |
| :--- | :--- |
| 2022-04-16 | 7.25 |
| 2022-04-17 | 7.07 |
| 2022-04-18 | 6.25 |
| 2022-04-19 | 5.75 |
| 2022-04-20 | 5.53 |

图 7.26：柴油价格数据集

```python
pl = df_diesel_price.plot()
pl.set_xlabel("Year")
pl.set_ylabel("Diesel Price")
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_329_0.png)

图 7.27：柴油价格数据集折线图（理解线性度和季节性）

### 计算 SES、DES 和预测

```python
#α Smoothing factor (Range 0 to 1)
alpha = 0.90
#β Trend smoothing factor (Range 0 to 1)
beta = 0.10

print("########################################")
print("Smoothing factor :",alpha)
print("Trend smoothing factor :",beta)
print("########################################")

print("########################################")
print("Adding two columns for this analysis - SES and DES")
print("########################################")

#SES column initialization
df_diesel_price["SES"] = 0.00

#DES column initialization
df_diesel_price["DES"] = 0.00

#DES column
df_diesel_price["SES"][0] = df_diesel_price["Diesel_price"][0]

#SES and DES column calculations
df_diesel_price["DES"][0] = df_diesel_price["Diesel_price"][1] - df_diesel_price["Diesel_price"][0]
x = 1
while x < 50:
    x += 1
    for i in range(1,50):
        #SES calculation
        #Lt = αYt + (1 - α) (Lt-1 + Tt-1) ==> Calculation
        df_diesel_price["SES"][i] = alpha * df_diesel_price["Diesel_price"][i] + (1-alpha) * (df_diesel_price["SES"][i-1] + df_diesel_price["DES"][i-1])
        #DES calculation
        #Tt = β(Lt - Lt-1) + (1 - β)Tt-1 ==> Calculation
        df_diesel_price["DES"][i] = beta * ( df_diesel_price["SES"][i] - df_diesel_price["SES"][i-1] ) + (1-beta) * df_diesel_price["DES"][i-1]

df_diesel_price["Forecast"] = 0.00
#Forecasting Calculation
for i in range(2,50):
    #Yt+1 =Lt +(h)Tt
    df_diesel_price["Forecast"][i] = df_diesel_price["SES"][i-1] + df_diesel_price["DES"][i-1]

df_diesel_price.head(5)
```

### 输出

```
########################################
        Smoothing factor : 0.9
    Trend smoothing factor  : 0.1
########################################
########################################
Adding two columns for this analysis - SES and DES
#################################################################
```

| 日期 | 柴油价格 | SES | DES | 预测 |
| :--- | :--- | :--- | :--- | :--- |
| 2022-04-16 | 7.25 | 7.250000 | -0.180000 | 0.000000 |
| 2022-04-17 | 7.07 | 7.070000 | -0.180000 | 0.000000 |
| 2022-04-18 | 6.25 | 6.314000 | -0.237600 | 6.890000 |
| 2022-04-19 | 5.75 | 5.782640 | -0.266976 | 6.076400 |
| 2022-04-20 | 5.53 | 5.528566 | -0.265686 | 5.515664 |

*图 7.28：包含 SES、DES 和预测的柴油价格数据集*

### 计算绝对误差

```python
print("#################################################################")
print("Adding Absolute Error column for this analysis using Actuals and Forecast")
print("#################################################################")
#new Absolute-Error column
df_diesel_price["Absolute-Error"] = 0.00
for i in range(1,50):
    df_diesel_price["Absolute-Error"][i] = abs(df_diesel_price["Diesel_price"][i] - df_diesel_price["Forecast"][i])
df_diesel_price.head(10)
#################################################################
```

使用实际值和预测值为此分析添加绝对误差列

| 日期 | 柴油价格 | SES | DES | 预测值 | 绝对误差 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 16-04-2022 | 7.25 | 7.250000 | -0.180000 | 0.000000 | 0.000000 |
| 17-04-2022 | 7.07 | 7.070000 | -0.180000 | 0.000000 | 7.070000 |
| 18-04-2022 | 6.25 | 6.314000 | -0.237600 | 6.890000 | 0.640000 |
| 19-04-2022 | 5.75 | 5.782640 | -0.266976 | 6.076400 | 0.326400 |
| 20-04-2022 | 5.53 | 5.528566 | -0.265686 | 5.515664 | 0.014336 |
| 21-04-2022 | 5.81 | 5.755288 | -0.216445 | 5.262881 | 0.547119 |
| 22-04-2022 | 6.26 | 6.187884 | -0.151541 | 5.538843 | 0.721157 |
| 23-04-2022 | 6.32 | 6.291634 | -0.126012 | 6.036343 | 0.283657 |

图 7.29：带有绝对误差的柴油价格数据集

```
pl = df_diesel_price.plot()
pl.set_xlabel("Year")
pl.set_ylabel("Diesel Price")
```

![](img/2118351f9a7fcd5d9f31c52b02964470_333_0.png)

*图 7.30：最终数据集中各列的折线图*

### 注意：

- 指数平滑技术需要三个主要数据量来进行分析和预测——最近时期的数据点、该时期的实际数据点以及适当的平滑常数。每种指数平滑类型都是独特的，并具有特定的参数（alpha、beta 和 gamma）。
- 指数平滑具有主要优点和局限性，因为时间序列数据更平滑，且不易受异常值影响。它通过考虑实际预测与实际发生情况之间的差异，从给定的数据序列中产生准确的预测。使用单变量时间序列数据和平滑常数，它易于学习和应用。关于局限性，这适用于短期预测目的以及数据序列中不存在周期性变化的情况，并且在预测给定时间序列数据中存在的季节性变化数据点时，它会表现出不准确的结果。

### 误差-趋势-季节性 (ETS)

误差-趋势-季节性模型用于时间序列分解。它将时间序列分解为三个组成部分：**误差 (E)**、**趋势 (T)** 和 **季节性 (S)**。专门用于单变量预测，并侧重于趋势和季节性组成部分。所有这些因素都用于平滑时间序列数据并进行预测。

ETS 模型是一系列时间序列模型，其底层状态空间模型包含一个水平分量、一个趋势分量 (T)、一个季节性分量 (S) 和一个误差项 (E)。

![](img/2118351f9a7fcd5d9f31c52b02964470_334_0.png)

*图 7.31：误差-趋势-季节性*

在进行时间序列分析和预测时，这种 ETS 方法有助于我们更好地理解时间序列数据，例如分解后的趋势、季节性和噪声等组成部分。

### ETS 特性

误差-趋势-季节性具有明确的分类法，每个组成部分都有其特性。分类法包括加法 (A)、乘法 (M)、加法阻尼 (Ad) 和乘法阻尼 (Md)。

**加法 (A)：** 当季节性变化在记录时间内相对恒定时。

**乘法 (M)：** 当季节性数据变化在记录时间内增加时。

加法/乘法阻尼 (Ad/Md)：当数据具有趋势和季节性组成部分，并且能够分离季节性、水平和阻尼趋势时。

- **误差：** 可以是加法或乘法。
- **趋势：** 可以是无、加法、加法阻尼、乘法或乘法阻尼。
- **季节性：** 可以是无、加法或乘法。

基于分类法组成部分，我们可以开发 30 种具有不同误差、趋势和季节性类型的 ETS 模型。

![](img/2118351f9a7fcd5d9f31c52b02964470_335_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_335_1.png)

*图 7.32：ETS 模型的加法 (15) 和乘法 (15) 组合*

ETS 在时间序列分析和预测中支持的不同时间序列场景。

### 时间序列场景

![](img/2118351f9a7fcd5d9f31c52b02964470_336_0.png)

图 7.33：时间序列场景

### ETS 模型类型

- 指数趋势法：也称为**指数平滑法**。
- 简单指数平滑法：也称为**单指数平滑**。
- Holtz-Winter 季节性法：也称为**三重指数平滑**。
- Holt 线性趋势法：也称为**双指数平滑**。

由于所有这些技术都使用单变量时间序列数据的季节性以及趋势、误差和季节性模式，因此它们将被视为 ETS 模型，并且本章前面已经通过经典示例详细讨论了所有方法。

### 使用 Python 实现 ETS 模型

```
#load basic libraries
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

```
from statsmodels.tsa.exponential_smoothing.ets import ETSModel
%matplotlib inline
#load diesel_price ETS - Python.csv file
df_diesel_price = pd.read_csv("diesel_price ETS - Python.csv", header=0, index_col=0)
df_diesel_price.head()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_337_0.png)

```
print("########################################")
print("          Diesel Price  line plot          ")
print("########################################")
df_diesel_price.plot()

########################################
          Diesel Price  line plot
```

##################################################

![](img/2118351f9a7fcd5d9f31c52b02964470_338_0.png)

图 7.35：柴油价格折线图

```
import statsmodels as sm
import statsmodels.api as sm
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline
print("##################################################")
print("    Diesel Price - Decomposition ETS (additive)    ")
print("##################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"], model = 'additive', extrapolate_trend='freq', period=2)
fig = decomposition.plot()
```

```
plt.rcParams['figure.figsize'] = [10,5]
```

```
#####################################################################
          Diesel Price - Decomposition ETS (additive)
#####################################################################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_339_0.png)

图 7.36：柴油价格 - 分解 ETS（加法）

```
print("#####################################################################")
print("          Diesel Price - Decomposition ETS (multiplicative)          ")
print("#####################################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"],
model = 'multiplicative',extrapolate_trend='freq', period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
#####################################################################
```

### 柴油价格 - 分解 ETS（乘法）

#################################################################

![](img/2118351f9a7fcd5d9f31c52b02964470_340_0.png)

**图 7.37：柴油价格 - 分解 ETS（乘法）**

```
print("#################################################################")
print("    Diesel Price - Decomposition ETS (additive damped)")
print("#################################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"],
model = 'additivedamped',extrapolate_trend='freq', period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
```

#################################################################

### 柴油价格 - 分解 ETS（加法阻尼）

#################################################################

### 柴油价格 - ETS分解（加性阻尼）

```python
print("##############################################################")
print("    Diesel Price - Decomposition ETS (multiplicativedamped)")
print("##############################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"],
model = 'multiplicativedamped', extrapolate_trend='freq',
period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
```

##############################################################
#######
柴油价格 - ETS分解（乘性阻尼）
##############################################################
#######

**图 7.39：** *柴油价格 - ETS分解（乘性阻尼）*

**注意：** ETS模型将时间序列分解为三个分量：误差（E）、趋势（T）和季节性（S），它专门用于单变量预测，并专注于趋势和季节性分量。所有这些因素都用于平滑时间序列数据并进行预测。

#### ETS模型的类型

- 指数趋势法：也称为**指数平滑法**
- 简单指数平滑法：也称为**单指数平滑**
- 霍尔特-温特季节性方法：也称为**三指数平滑**
- 霍尔特线性趋势法：也称为**双指数平滑**

### 指数加权移动平均（EWMA）

我们在[第6章，探索时间序列模型 - AR、MA、ARMA和ARIMA](第6章，探索时间序列模型 - AR、MA、ARMA和ARIMA)中讨论了EMA，而EWMA是EMA的扩展和一种统计度量，它假设给定数据集中的观测值服从正态分布。该方法根据过去数据的权重进行考虑。当数据老化时，移动平均会赋予较低的权重，并且权重随时间呈指数级下降。

指数加权引入了参数alpha(α)，它决定了EWMA计算中的当前数据点，该计算用于使用时间序列分析数据构建波动率模型。

从数学上讲，我们可以用以下公式表示该方法：

EWMA(t) = α * x(t) + (1- α) * EWMA(t-1)

- EWMA(t) -> 时间t的移动平均
- Alpha(α) -> 混合参数的度 [范围0到1]
- x(t) -> 信号值
- EWMA(t-1) -> 时间t-1的移动平均

该方法本质上是一个递归函数，因此当前观测值是使用前一个观测值计算的，这有助于权重随时间呈指数级下降。

EWMA(t) = α * x(t) + (1- α) * (α * x(t-1)+(1- α)* EWMA(t-2))

EWMA(t) = α * x(t) + (1- α) * (α * x(t-1)+(1- α)*( α * x(t-2)+(1- α )*EWMA(t-3)))

### EWMA的优点

- 它减少了给定时间序列数据集中的噪声，使数据更平滑。
- 它们能够快速检测到微小的变化，但对较大的变化响应较慢。
- 结果数据受异常值的影响不大，因为每个数据点都是在指数加权和移动平均方法中计算的。

### EWMA的局限性

- 数据集应具有连续数据以用于模型构建
- 适用于微小变化，不适合较大的变化过程
- 它减少了给定时间序列数据集中的噪声，使数据更平滑

### 使用Excel的EWMA模型用于TSA&F（简单方法）

使用Alpha(α) 0.3，通过Excel实现EWMA，使用柴油数据集。

| 日期 | 柴油价格 |
| :--- | :--- |
| 2022-04-16 | 7.25 |
| 2022-04-17 | 7.07 |
| 2022-04-18 | 6.25 |
| 2022-04-19 | 5.75 |
| 2022-04-20 | 5.53 |
| 2022-04-21 | 5.81 |
| 2022-04-22 | 6.26 |

图 7.40：柴油数据集

#### 步骤 -1：

在给定的数据集中应用公式 EWMA(t) = α * x(t) + (1- α) * EWMA(t-1)。=G1*C4+ (1-G1) *C3。

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 日期 | 柴油价格 | EWMA (0.3) | EWMA (0.97) | | Alpha(α) | 0.3 |
| 2022-04-16 | 7.25 | 7.25 | | | | |
| 2022-04-17 | 7.07 | 7.20 | | | | |
| 2022-04-18 | 6.25 | 6.91 | 6.92 | | | |
| 2022-04-19 | 5.75 | 6.56 | 6.57 | | | |
| 2022-04-20 | 5.53 | 6.25 | 6.26 | | | |
| 2022-04-21 | 5.81 | 6.12 | 6.12 | | | |
| 2022-04-22 | 6.26 | 6.16 | 6.16 | | | |
| 2022-04-23 | 6.32 | 6.21 | 6.21 | | | |
| 2022-04-24 | 6.06 | 6.16 | 6.17 | | | |

图 7.41：柴油数据集 – EWMA计算（Alpha =0.3）

图 7.42显示了使用EWMA折线图（Alpha =0.3）的实际值与预测值折线图。

图 7.42：柴油数据集 – EWMA折线图（Alpha =0.3）

#### 步骤 -2：

| 日期 | 柴油价格 | EWMA (0.3) | EWMA (0.97) |
|---|---|---|---|
| 2022-04-16 | 7.25 | 7.25 | |
| 2022-04-17 | 7.07 | 7.20 | |
| 2022-04-18 | 6.25 | 6.91 | 6.92 |
| 2022-04-19 | 5.75 | 6.56 | 6.57 |
| 2022-04-20 | 5.53 | 6.25 | 6.26 |
| 2022-04-21 | 5.81 | 6.12 | 6.12 |
| 2022-04-22 | 6.26 | 6.16 | 6.16 |
| 2022-04-23 | 6.32 | 6.21 | 6.21 |
| 2022-04-24 | 6.06 | 6.16 | 6.17 |
| 2022-04-25 | 5.63 | 6.00 | 6.01 |
| 2022-04-26 | 5.8 | 5.94 | 5.94 |

*图 7.43：柴油数据集 – EWMA计算（Alpha =0.97）*

*图 7.44* 显示了使用EWMA折线图（Alpha =0.97）的实际值与预测值折线图。

图 7.44：柴油数据集 – EWMA折线图（Alpha =0.97）

### 使用Python实现EWMA模型

```python
#load required libraries
import numpy as np
import pandas as pd
from statsmodels.tsa.seasonal import seasonal_decompose
df_diesel_price = pd.read_csv("diesel_price EWMA - Python.csv", header=0, index_col=0)
df_diesel_price.plot()
```

图 7.45：柴油数据集 –折线图

```python
print("################################################################")
print("    Diesel Price - EWMA (alpha=0.3,0.6 and 0.9)      ")
print("################################################################")
df_diesel_price["EWMA(0.3)"] = df_diesel_price["Diesel_price"].ewm(alpha=.3, adjust=False).mean()
df_diesel_price["EWMA(0.5)"] = df_diesel_price["Diesel_price"].ewm(alpha=.5, adjust=False).mean()
df_diesel_price["EWMA(0.9)"] = df_diesel_price["Diesel_price"].ewm(alpha=.9, adjust=False).mean()
df_diesel_price.head(5)
```

```
################################################################
    Diesel Price - EWMA (alpha=0.3,0.6 and 0.9)
################################################################
```

| 日期 | 柴油价格 | EWMA(0.3) | EWMA(0.5) | EWMA(0.9) |
|---|---|---|---|---|
| 2022-04-16 | 5.00 | 5.0000 | 5.0000 | 5.0000 |
| 2022-04-17 | 6.00 | 5.3000 | 5.5000 | 5.9000 |
| 2022-04-18 | 5.60 | 5.3900 | 5.5500 | 5.6300 |
| 2022-04-19 | 5.12 | 5.3090 | 5.3350 | 5.1710 |
| 2022-04-20 | 5.10 | 5.2463 | 5.2175 | 5.1071 |

图 7.46：柴油数据集 – EWMA值

```python
print("################################################################")
print(" Diesel Price - EWMA (alpha=0.3,0.6 and 0.9) line plot ")
print("################################################################################")
df_diesel_price.plot()
################################################################################
Diesel Price - EWMA (alpha=0.3,0.6 and 0.9) line plot
################################################################################
```

图 7.47：柴油数据集 – EWMA值（折线图）

**图 7.48：** *柴油数据集 – EWMA值（来自Excel的折线图）*

**注意：** EWMA方法根据过去数据的权重进行考虑。当数据老化时，移动平均会赋予较低的权重，并且权重随时间呈指数级下降。

指数加权引入了参数alpha(α)，它决定了EWMA计算中的当前数据点，该计算用于使用时间序列分析数据构建波动率模型。

### 结论

在本章中，我们详细讨论了使用单变量时间序列数据的各种强大时间序列分析和预测方法，包括指数平滑及其子类型SES、DES和TES，以及使用Excel和Python的实现。

我们探讨了TSA&F的所有技术和要求，例如需要最近时期的预测数据点、该时期的实际数据点以及适当的平滑常数来构建模型。

指数平滑、指数加权移动平均的优点和局限性，以及使用Excel工具“Excel中的分析工具库”和Python代码的模型实现。

我们详细研究了误差-趋势-季节性（ETS）及其特征、分类和类型。ETS在时间序列分析和预测中支持的不同时间序列场景。

本章将为TSA&F的统计模型指数平滑提供坚实的理解，包括其局限性、优点、特征以及使用数据实现它们的各种技术。

在下一章中，我们将讨论各种向量自回归方法以及使用VAR模型解决时间序列问题的基本要求。VAR与AR的区别。向量自回归的子类型、特征和实现。

### 需要记住的要点

在本章中，重要的是要记住一些要点，这些要点将在本书中随时用到：

## 第八章

### 探索向量自回归及其子集（VAR、VMA 和 VARMA）

### 引言

在上一章中，我们详细讨论了时间序列分析中的指数平滑、ETS 和 EWMA 模型及其特性，以及 SES、DES 和 TES 的子类型，并使用样本数据集以及 Excel 和 Python 代码进行了实现和可视化。本章将帮助我们探索向量自回归（VAR）方法以及使用 VAR 模型解决时间序列问题的基本要求。我们将探讨其子类型，详细研究其特性，并扩展 ARIMA——季节性自回归积分移动平均（SARIMA）与外生变量，以及分数自回归积分移动平均（FARIMA）。

### 结构

在本章中，我们将讨论以下主题：

- 向量自回归方法及其基本要求
- AR 与 VAR 的区别
- 多变量时间序列分析与预测
    - VAR
    - VMA
    - VARMA
    - VARMAX
- SARIMA 和 FARIMA

到目前为止，我们已经讨论了各种单变量时间序列分析、预测技术及其优点和局限性。当我们需要处理多变量时间序列时，我们有特定的技术；它们是 **VAR、VMA** 和 **VARMA**。

### 理解向量自回归

我们已经讨论了单变量时间序列数据，它只包含一个时间相关变量，我们已经分析了它们并得出了预测结果。而在多变量讨论中，时间序列数据包含多个时间相关变量，每个变量不仅依赖于其过去的观测值，还依赖于其他变量，并且也有当前的观测值。VAR 模型有严格的要求，如下所述：“两个或更多的时间序列变量以及它们之间的关系。”

本章主要关注向量自回归（VAR）模型及其子类型，当处理两个或更多相互影响的时间序列变量时，该模型是最佳选择。也就是说，它涉及时间序列数据之间的动态关系和双向运动行为，特别是为基于“宏观经济”的预测设计预测工具。

VAR 模型通过理解变量之间的动态协作，为因变量提供有效建议，非常适合预测多个变量。该模型有效地处理股票交易、经济和货币通胀率行为，因为它能够演示预测任何平稳或非平稳的时间序列变量。

### VAR 与其他 TSA&F 模型的区别

VAR 模型与其他主要模型（如 AR、MA 和 ARIMA）不同，所有这些模型都用于单变量时间序列数据和单向模型，因变量受其过去值的影响，而 VAR 模型处理多变量时间序列数据和双向模型，因变量受其过去值或变量的影响。

### 从 AR 方程数学推导 VAR

自回归（AR）模型可以用以下方程表示。我们在[第六章：探索时间序列模型 - AR、MA、ARMA 和 ARIMA](第六章：探索时间序列模型 - AR、MA、ARMA 和 ARIMA)中讨论过这一点。

$$Y_t = C + \alpha_1 Y_{t-1} + \alpha_2 Y_{t-1} + \alpha_3 Y_{t-1} + \dots + \alpha_n Y_{t-n} + \varepsilon_t$$

我们理解 VAR 是一个包含两个或更多相互影响的时间序列变量的多变量时间序列。因此，VAR 模型方程可以写成时间序列数据集中两个或更多因变量的扩展形式。

让我们考虑 Y1 和 Y2 作为时间序列变量，在计算 Y1(t) 变量时，模型将使用两个变量（Y1 和 Y2）的滞后值。

例如，具有两个时间序列变量（Y1 和 Y2）的 VAR(1) 模型的方程将写成以下方程：

$$Y_{1,t} = C_1 + \alpha_{11,1} Y_{1,t-1} + \alpha_{12,1} Y_{2,t-1} + \varepsilon_{1,t}$$
$$Y_{2,t} = C_2 + \alpha_{21,1} Y_{1,t-1} + \alpha_{22,1} Y_{2,t-1} + \varepsilon_{2,t}$$

其中，

- $Y_{\{1,t-1\}}$ -> Y1 的第一个滞后值
- $Y_{\{2,t-1\}}$ -> Y2 的第一个滞后值
- n -> 过去值
- C -> 常数
- $\alpha$ -> 每个‘n’的系数
- $\varepsilon_t$ -> 时间误差或残差

我们可以用向量表示 Y1 和 Y2：

$$\begin{pmatrix} Y_{1,t} \\ Y_{2,t} \end{pmatrix} = \begin{pmatrix} C_1 \\ C_2 \end{pmatrix} + \begin{pmatrix} \alpha_{11} & \alpha_{12} \\ \alpha_{21} & \alpha_{22} \end{pmatrix} \begin{pmatrix} Y_{1,t-1} \\ Y_{2,t-1} \end{pmatrix} + \begin{pmatrix} \varepsilon_1 \\ \varepsilon_2 \end{pmatrix}$$

对于具有 Y1 和 Y2 时间序列变量的 VAR(2)，模型的方程如下：

$$Y_{1,t} = C_1 + \alpha_{11,1} Y_{1,t-1} + \alpha_{12,1} Y_{2,t-1} + \alpha_{11,2} Y_{1,t-2} + \alpha_{12,2} Y_{2,t-2} + \varepsilon_{1,t}$$
$$Y_{2,t} = C_2 + \alpha_{21,1} Y_{1,t-1} + \alpha_{22,1} Y_{2,t-1} + \alpha_{21,2} Y_{1,t-2} + \alpha_{22,2} Y_{2,t-2} + \varepsilon_{2,t}$$

从前面的方程中，我们可以理解模型的方程如何随着变量和滞后/p 值的增加而增加。因此，方程的长度随着变量数量的增加而直接成比例地增加。

### 向量自回归（VAR）的优点

- 能够处理时间序列数据中相互关联的 VAR(1) 和 VAR(2) 的动态关系
- 由于是多变量模型，适合获得更好的预测性能
- 获取复杂时间序列数据行为的高度灵活方法
- 适用于预测金融、营销策略和经济增长的合适模型

### 向量自回归（VAR）的局限性

- VAR 模型不负责数据中的非线性和基础结构变化
- 为了处理上述情况，我们需要额外的努力来测试稳定性和非线性

### 使用 Python 实现 VAR

让我们使用 Python 构建 VAR 模型；这里，我们采用了股票买卖数据进行分析。VAR 实现涉及以下步骤：

1. 分析时间序列数据及其特性
2. 使用 ADF 方法测试数据平稳性
3. 训练-测试集划分
4. 重新运行 ADF 测试
5. 最优阶数（p）选择过程
6. 应用 VAR 算法
7. 残差序列相关性分析 [ScoR]
8. 构建预测 VAR 模型
9. 模型评估

![](img/2118351f9a7fcd5d9f31c52b02964470_356_0.png)

图 8.1：VAR 实现流程

### 1. 分析时间序列数据及其特性

导入所有需要的库：

```
##############################
#Import all the required libraries#
##############################
### Import pandas,numpy and matplot libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline

### Import Statsmodels,adf and eval measures libraries
from statsmodels.tsa.api import VAR
from statsmodels.tsa.stattools import adfuller
from statsmodels.tools.eval_measures import rmse, aic
df_Stock_Buy_Selling = pd.read_csv('Stock_Buy_Selling.csv')
df_Stock_Buy_Selling.head()
```

### 准备数据集

| | 日期 | 买入股票金额 | 卖出股票金额 |
|---|---|---|---|
| 0 | 2021年1月1日 | 1518.43 | 3593.48 |
| 1 | 2021年1月2日 | 1517.35 | 3593.19 |
| 2 | 2021年1月3日 | 1517.87 | 3618.81 |
| 3 | 2021年1月4日 | 1521.39 | 3622.37 |
| 4 | 2021年1月5日 | 1532.26 | 3654.15 |

图 8.2：股票买卖数据集

准备数据集：

```python
print("######################")
print("Preparing the dataset")
print("######################")
df_Stock_Buy_Selling = df_Stock_Buy_Selling[["Buy_stock_amount","Selling_stock_amount"]]
df_Stock_Buy_Selling.head()
```

| | 买入股票金额 | 卖出股票金额 |
|---|---|---|
| 0 | 1518.43 | 3593.48 |
| 1 | 1517.35 | 3593.19 |
| 2 | 1517.87 | 3618.81 |
| 3 | 1521.39 | 3622.37 |
| 4 | 1532.26 | 3654.15 |

图 8.3：股票买卖数据集

数据集可视化：

```python
print("\t\t\t\t****************************************************")
print("\t\t\t\t   Visualization of Stock Buy and Selling")
print("\t\t\t\t****************************************************")
df_Stock_Buy_Selling.plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_359_0.png)

**图 8.4：** *股票买卖图*

我们可以看到，买入和卖出金额具有高度相关性。我们理解这两个变量都在稳步增长，而卖出金额有一些减少。检查时间序列模式及其对数值。

```python
print("\t\t\t\t****************************************************")
print("\t\t\t\t Pattern of TS in their log values of Stock Buy and Selling data ")
print("\t\t\t\t****************************************************")
data = np.log(df_Stock_Buy_Selling).diff().dropna()
data.plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_360_0.png)

*图 8.5：股票买卖图*

在这里，我们可以观察到买入和卖出之间的关系同样紧密，并遵循相同的线性模式，表明两者相互依赖。

### 2. 使用ADF方法检验数据平稳性

在分析和预测时间序列数据之前，必须检查其是否平稳。我们在[第3章：时间序列分析及其组成部分](第3章：时间序列分析及其组成部分)中讨论过这一点。

平稳性是时间序列的基本特征；顾名思义，它意味着分析是稳定的，即时间序列数据的均值和方差不随时间变化。所有涉及时间序列的基础和高级数据建模都应是**平稳的**，这将在后续章节中详细讨论。

平稳性使我们能够包含序列的时间基础频率效应，如前所述，包括年、月、周、日、小时和分钟。

#### 增广迪基-福勒（ADF）检验

ADF检验是用于检查时间序列数据平稳性的广泛使用的检验，它检验数据中存在单位根的原假设，并基于以下假设：

- 原假设（H0）
  - 序列具有**单位根**，否则序列是非平稳的
- 备择假设（HA）
  - 序列**没有单位根**，否则序列是平稳的

这里的p值是假设检验的边际显著性和事件概率；在时间序列数据分析的平稳性中，关于“α”，p值有两种可能性。α= 0.05（明确的显著性水平）。

- p值 > 0.05 未能拒绝（H0）
- p值 <= 0.05 接受（H1）

让我们尝试使用股票买卖数据集找出p值。

```python
print("****************************************************")
print("Dickey-fuller Test - Result- Buy_stock_amount")
print("****************************************************")
df_adftest = adfuller(df_Stock_Buy_Selling["Buy_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("****************************************************")
print("Dickey-fuller Test - Result (Selling_stock_amount)")
print("****************************************************")
df_adftest = adfuller(df_Stock_Buy_Selling["Selling_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
```

### 输出

```
****************************************************
Dickey-fuller Test - Result- Buy_stock_amount
****************************************************
Test Statistics                     2.727828
p-value                             0.999088
#lags used                          4.000000
Observation numbers for test      194.000000
critical value (1%)                 -3.464515
critical value (5%)                 -2.876556
critical value (10%)                -2.574775
dtype: float64
```

#### 观察

检验统计量为 2.727828
临界值（1%）为 -3.464515，（5%）为 -2.876556，（10%）为 -2.574775
p值为 0.1
检验统计量 > 临界值
p值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。

### 输出

```
****************************************************
Dickey-fuller Test - Result (Selling_stock_amount)
****************************************************
Test Statistics                     -0.345914
p-value                             0.918745
#lags used                       4.000000
Observation numbers for test    194.000000
critical value (1%)             -3.464515
critical value (5%)             -2.876556
critical value (10%)            -2.574775
dtype: float64
```

#### 观察

检验统计量为 -0.345914
临界值（1%）为 -3.464515，（5%）为 -2.876556，（10%）为 -2.574775
p值为 0.918745
检验统计量 > 临界值
p值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。
由于两个变量都是非平稳的，我们将分割数据集，取训练数据集，并对数据集进行一阶差分，然后重新运行ADF检验。

### 3. 训练-测试集划分

```python
print("###########################")
print("       Train-Test Split       ")
print("###########################")
test_split = 70
train = df_Stock_Buy_Selling[:-test_split]
test = df_Stock_Buy_Selling[-test_split:]
### Check size
print("Train dataset size:",df_train.shape)
print("Test dataset size:",df_test.shape)
```

### 输出

```
###########################
       Train-Test Split       
###########################
Train dataset size: : (129, 2)
Test dataset size: : (70, 2)
```

应用diff()函数沿给定轴计算训练数据集的一阶离散差分。

```python
print("###########################")
print("   Applying 1st difference        ")
print("###########################")
df_differ = df_train.diff().dropna()
df_differ.head()
```

### 输出

![](img/2118351f9a7fcd5d9f31c52b02964470_364_0.png)

| | 买入股票金额 | 卖出股票金额 |
|---|---|---|
| 1 | -1.08 | -0.29 |
| 2 | 0.52 | 25.62 |
| 3 | 3.52 | 3.56 |
| 4 | 10.87 | 31.78 |
| 5 | 10.74 | 32.89 |

图 8.6：股票买卖一阶差分数据集

### 4. 重新运行ADF检验

```python
print("************************************************************")
print("Re-run Dickey-fuller Test - Result- Buy_stock_amount")
print("************************************************************")
df_adftest = adfuller(df_differ["Buy_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("************************************************************")
print("Re-run Dickey-fuller Test - Result (Selling_stock_amount)")
print("************************************************************")
df_adftest = adfuller(df_differ["Selling_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
```

### 输出

```
************************************************************
Re-run Dickey-fuller Test - Result- Buy_stock_amount
************************************************************
Test Statistics                     -5.352843
p-value                              0.000004
#lags used                           3.000000
Observation numbers for test       124.000000
critical value (1%)                 -3.484220
critical value (5%)                 -2.885145
critical value (10%)                -2.579359
```

#### 观察

检验统计量为 -5.352843
临界值（1%）为 -3.484220，（5%）为 -2.885145，（10%）为 -2.579359
p值为 0.000004
检验统计量 < 临界值
p值 < 0.05。
根据结果，拒绝原假设。因此，该序列是平稳的。

```
************************************************************
重新运行迪基-富勒检验 - 结果（卖出股票数量）
************************************************************
检验统计量                    -1.104614
p值                             0.713228
使用的滞后阶数                  9.000000
检验的观测值数量              118.000000
临界值（1%）                -3.487022
临界值（5%）                -2.886363
临界值（10%）               -2.580009
dtype: float64
```

#### 观察

检验统计量为 -1.104614
临界值（1%）为 -3.487022，（5%）为 -2.886363，（10%）为 -2.580009
p值为 0.713228
检验统计量 > 临界值
p值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。

### 5. 应用VAR算法

```
print("************************************************************")
print("       构建VAR模型并总结       ")
print("****************************************************")
var_model = VAR(train)
VAR_results = var_model.fit(5)
VAR_results.summary()
```

```
****************************************************
       构建VAR模型并总结
****************************************************
```

```
回归结果摘要
=============================
模型:                  VAR
方法:                 OLS
日期:           Fri, 30, Jun, 2023
时间:                 01:34:44

方程数量:      2.00000    BIC:              10.5841
观测值数量:                125.0000    HQIC:             10.3423
对数似然值:      -972.789    FPE:              26301.2
AIC:                  10.1769    Det(Omega_mle):   22886.8

买入股票数量方程的结果
======================================
                  系数  标准误      t统计量      概率
----------------------------------------------------------------
常数项              -8.054644    6.241317     -1.291      0.197
L1.Buy_stock_amount  1.104450    0.091551     12.064      0.000
L1.Selling_stock_amount  0.029362    0.032138      0.914      0.361
L2.Buy_stock_amount -0.106893    0.139745     -0.765      0.444
L2.Selling_stock_amount -0.067499    0.036673     -1.841      0.066
L3.Buy_stock_amount  0.166618    0.140154      1.189      0.235
L3.Selling_stock_amount -0.011132    0.037068     -0.300      0.764
L4.Buy_stock_amount -0.192696    0.090272     -2.135      0.033
L4.Selling_stock_amount  0.065118    0.032926      1.978      0.048
================================================================

卖出股票数量方程的结果
=========================================
                  系数  标准误      t统计量      概率
----------------------------------------------------------------
常数项              -1.515808   18.081774     -0.084      0.933
L1.Buy_stock_amount  0.256539    0.265232      0.967      0.333
L1.Selling_stock_amount  0.539063    0.093106      5.790      0.000
L2.Buy_stock_amount -0.373243    0.404857     -0.922      0.357
L2.Selling_stock_amount  0.266555    0.106246      2.509      0.012
L3.Buy_stock_amount -0.536521    0.406040     -1.321      0.186
L3.Selling_stock_amount  0.169385    0.107389      1.577      0.115
L4.Buy_stock_amount  0.651524    0.261529      2.491      0.013
L4.Selling_stock_amount  0.035254    0.095391      0.370      0.712
================================================================

残差相关矩阵
                  Buy_stock_amount  Selling_stock_amount
Buy_stock_amount          1.000000             -0.213597
Selling_stock_amount     -0.213597              1.000000
```

图 8.7：VAR模型摘要

### 6. 最优阶数（p）选择过程

VAR模型最优阶数的选择，要么通过迭代拟合递增阶数的VAR模型，要么使用`select_order(maxlags)`方法，然后选择使VAR模型AIC最小或AIC下降的阶数作为最佳拟合。
我们在这里尝试两种方法。

#### 迭代法

```
print("**************************************************")
print("        使用迭代法选择VAR模型的阶数（P）  ")
print("**************************************************")
for i in range(1,10):
    VAR_results = var_model.fit(i)
    print("***************************")
    print("阶数 =", i)
    print("AIC: ", VAR_results.aic)
    print("BIC: ", VAR_results.bic)
    print("***************************")
```

```
********************************************************************************
使用迭代法选择VAR模型的阶数（P）
********************************************************************************
********************************************************************************

阶数 = 1
AIC: 10.349366797840396
BIC: 10.483055716461628
********************************************************************************
********************************************************************************

阶数 = 2
AIC: 10.206042474464235
BIC: 10.429994213555464
********************************************************************************
********************************************************************************

阶数 = 3
AIC: 10.225571325080146
BIC: 10.540713759185866
********************************************************************************
********************************************************************************

阶数 = 4
AIC: 10.176869167828809
BIC: 10.58414634600034
********************************************************************************
********************************************************************************

阶数 = 5
AIC: 10.149485037266157
BIC: 10.649857573099307
********************************************************************************
```

图 8.8：最优阶数（p）选择过程 VAR -I

```
*************************
阶数 = 6
AIC:  10.155201687131003
BIC:  10.74964716062436
*************************

*************************
阶数 = 7
AIC:  10.168084326759509
BIC:  10.857597698415228
*************************

*************************
阶数 = 8
AIC:  10.221372940824974
BIC:  11.006966978430668
*************************

*************************
阶数 = 9
AIC:  10.290962763511747
BIC:  11.173668482059394
*************************
```

图 8.9：最优阶数（p）选择过程 VAR -II

在前面的输出中，AIC在滞后5阶时降至最低，然后从滞后6阶开始上升，因此选择滞后5阶。

#### select_order(maxlags) 方法

最优阶数（p）→（* 标记最小值）见图

```
print("****************************************************")
print("      使用select_order选择VAR模型的阶数（P）      ")
print("****************************************************")
Order_of_VAR_model= var_model.select_order()
Order_of_VAR_model.summary()
```

```
****************************************************
      使用select_order选择VAR模型的阶数（P）
****************************************************
```

#### VAR阶数选择（* 标记最小值）

| | AIC | BIC | FPE | HQIC |
|---|---|---|---|---|
| 0 | 21.13 | 21.18 | 1.508e+09 | 21.15 |
| 1 | 10.47 | 10.61 | 3.516e+04 | 10.53 |
| 2 | 10.34 | 10.58* | 3.095e+04 | 10.44* |
| 3 | 10.36 | 10.69 | 3.148e+04 | 10.49 |
| 4 | 10.29 | 10.72 | 2.948e+04 | 10.46 |
| 5 | 10.26 | 10.78 | 2.862e+04 | 10.47 |
| 6 | 10.25* | 10.87 | 2.839e+04* | 10.50 |
| 7 | 10.26 | 10.98 | 2.877e+04 | 10.55 |
| 8 | 10.30 | 11.11 | 2.997e+04 | 10.63 |

图 8.10：用于选择最优阶数（p）的VAR阶数选择

### 7. 残差序列相关性分析 [ScoR]

使用**杜宾-沃森统计量（DWS）**方法分析残差的序列相关性，用于检查残差中是否存在任何剩余的模式，主要用于加强模型和预测。
DWS的值可以在0到4之间变化。

- DWS -> 越接近2， -> 不存在序列相关性。
- DWS -> 越接近0 -> 存在正序列相关性。
- DWS -> 越接近4 -> 存在负序列相关性。

```
print("************************************************************")
print("使用杜宾-沃森统计量分析残差的序列相关性")
print("************************************************************")
from statsmodels.stats.stattools import durbin_watson
ScoR_DWS = durbin_watson(VAR_results.resid)
for col, val in zip(df_Stock_Buy_Selling.columns, ScoR_DWS):
    print(adjust(col), ':', round(val, 2))
```

```
************************************************************
使用杜宾-沃森统计量分析残差的序列相关性
************************************************************
Buy_stock_amount : 1.87
Selling_stock_amount : 2.04
```

序列相关性分析显示两个变量的结果均表现良好。

### 8. 构建预测VAR模型

从前面的数据中找到滞后阶数以进行预测。

```
print("************************************************************")
print("从VAR模型中获取滞后阶数 ")
print("************************************************************")
lag_order = VAR_results.k_ar
print("滞后阶数 :",lag_order)
```

### 输出

```
***********************************
从VAR模型中获取滞后阶数
***********************************
滞后阶数 : 4
print("***********************************")
print("使用滞后阶数构建预测 ")
print("***********************************")
forecast_input = df_differ.values[-lag_order:]
forecast_input
***********************************
使用滞后阶数构建预测
***********************************
array([[14.08, 59.92],
       [13.74, 77.56],
       [14.26,  2.15],
       [14.7, 39.55]])
print("***********************************")
print("用于分析的预测数据集 ")
print("***********************************")
fc_Stock_Buy_Selling = VAR_results.forecast(y=forecast_input,
                                            steps=test_split)
df_Stock_Buy_Selling_forecast = pd.DataFrame(fc_Stock_Buy_Selling,
             index=df_Stock_Buy_Selling.index[-test_split:],
             columns=df_Stock_Buy_Selling.columns + '_2d')
df_Stock_Buy_Selling_forecast
***********************************
用于分析的预测数据集
***********************************
```

| | Buy_stock_amount_2d | Selling_stock_amount_2d |
|---|---|---|
| 129 | 10.287239 | 35.877458 |
| 130 | 4.874545 | 29.918678 |
| 131 | -5.912631 | 29.765257 |
| 132 | -15.193986 | 30.697767 |
| 133 | -24.478311 | 31.694967 |
| ... | ... | ... |
| 194 | -227.615044 | 85.000887 |
| 195 | -227.969646 | 84.974838 |
| 196 | -228.306695 | 84.942605 |
| 197 | -228.627264 | 84.904524 |
| 198 | -228.932362 | 84.860906 |

70 行 × 2 列

图 8.11：预测数据集

```
print("****************************************************")
print("    股票买卖预测图              ")
print("****************************************************")
df_Stock_Buy_Selling_forecast.plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_377_0.png)

图 8.12：股票买卖预测图

### 9. 模型评估

```
forcast_actual=df_Stock_Buy_Selling_forecast["Buy_stock_amount_2d"] - df_Stock_Buy_Selling["Buy_stock_amount"]
forcast_data=df_Stock_Buy_Selling_forecast["Buy_stock_amount_2d"]
actual_data=df_Stock_Buy_Selling["Buy_stock_amount"]
me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual)/actual_data)    # MPE
rmse = np.mean((forcast_actual)**2)**.5    # RMSE

print("***************************")
print("       模型评估      ")
print("***************************")
print("均值 :",me)
print("MAE (平均绝对误差)  :",mae)
print("MPE (平均百分比误差) :",mpe)
print("RMSE (均方根误差) :",rmse)
```

### 输出

```
***************************
    模型评估
***************************
均值 : -3585.6982402764497
MAE (平均绝对误差) : 3585.6982402764497
MPE (平均百分比误差) : -1.0477819392347547
RMSE (均方根误差) : 3607.4479295363303
```

**注意：** VAR模型最适合预测多个变量；该模型能有效处理股票交易、经济和货币通胀率行为，因为它能够演示任何平稳或非平稳时间序列变量的预测。还有其他版本，包括门限VAR、向量误差修正模型。在此模型中，预测依赖于历史数据并与经济状况相关。该模型不负责处理数据中的非线性和基础结构变化。

### 向量自回归移动平均（VARMA）

VARMA模型是“ARMA”模型的扩展，但该模型专门用于多元时间序列数据及其预测。它包含两个主要组成部分，即**向量自回归（VAR）**和**向量移动平均（VMA）**，类似于ARMA模型。ARMA的简化格式用于分析多元时间序列。

向量自回归移动平均（VARMA）模型也可用于构建**向量自回归（VAR）**或**向量移动平均（VMA）**模型。

**VAR模型**是**AR模型**的典型广义模型，专门用于多元时间序列建模，在构建模型时考虑**滞后阶数‘p’**，且时间序列是平稳的。

**VMA模型**是**MA模型**的典型广义模型，专门用于多元时间序列建模，在构建模型时考虑**移动平均阶数‘q’**，且时间序列是平稳的。

VARMA模型是VAR和VMA模型的组合，专门用于多元时间序列建模，在构建模型时同时考虑滞后阶数、移动平均和阶数。

要将**VARMA**模型构建为**VAR**和**VMA**模型，VARMA模型的简单配置如下：

- **VAR模型** -> 将**q**参数设置为0，**VARMA**模型即作为VAR
- **VMA模型** -> 将**p**参数设置为0，**VARMA**模型即作为VMA

![](img/2118351f9a7fcd5d9f31c52b02964470_379_0.png)

*图 8.13：用于构建VAR和VMA的VARMA配置*

### 向量自回归（VARMA）的优势

- 适用于排除趋势和季节性成分的多元时间序列数据
- 与其他模型相比，具有在减少时间框架的同时提高模型性能的能力
- 获取复杂多元时间序列数据行为的高度灵活方法
- 适用于微观经济分析和战略规划、高度复杂的定性方法和市场研究的适当模型

### 向量自回归（VARMA）的局限性

- VARMA分析的数据要求是大量数据以构建和演示模型。
- 在选择滞后长度（p或q）时应有主要考虑。
- 根据滞后的数量，无论是低量还是高量都会影响模型准确性和不准确的预测结果。

### 从AR和MA方程数学推导VARMA

众所周知，VAR是AR的广义模型

$Y_t = C + \alpha_1 Y_{t-1} + \alpha_2 Y_{t-1} + \alpha_3 Y_{t-1} + \dots + \alpha_n Y_{t-n} + \varepsilon_t$ (AR)
$Y_{1,t} = C_1 + \alpha_{11,1} Y_{t-1,1} + \alpha_{12,1} Y_{t-1,2} + \varepsilon_{1,t}$ (VAR)

众所周知，VMA是MA的广义模型

$Y_t = C + \Theta_1 \varepsilon_{t-1} + \Theta_2 \varepsilon_{t-2} + \dots + \Theta_n \varepsilon_{t-n}$ (MA)
$Y_{1,t} = C_{11} + \Theta_{11} \varepsilon_{t-1,1} + \Theta_{12} \varepsilon_{t-2}$ (VMA)

VARMA(p,q) $\rightarrow$ VAR + VMA

$Y_t = C + \sum \beta_i Y_{t-1} + \varepsilon_t + \sum_{i=1}^q \theta_i \varepsilon_{t-i}$ (ARMA)
$Y_{1,t} = C + C_1 + \alpha_{11,1} Y_{t-1,1} + \alpha_{12,1} Y_{t-1,2} + \varepsilon_{1,t} + C_{11} + \Theta_{11} \varepsilon_{t-1,1} + \Theta_{12} \varepsilon_{t-2}$ (VARMA)

### 使用Python实现VARMA

让我们使用股票交易状态数据集进行此实现。

```
###########################
#导入所有需要的库#
###########################
import pandas as pd
import numpy as np
import statsmodels.api as sm
from statsmodels.tsa.stattools import adfuller
from statsmodels.tsa.api import VAR
from statsmodels.tools.eval_measures import rmse, aic
from pmdarima import auto_arima
from statsmodels.tsa.stattools import adfuller
from statsmodels.tools.eval_measures import mse,rmse
from statsmodels.tsa.statespace.varmax import VARMAX,VARMAXResults
import matplotlib.pyplot as plt
%matplotlib inline
print("****************************************************")
print("       加载股票交易状态数据       ")
print("****************************************************")
df_Stock_Exchange_Status = pd.read_csv("Stock_Exchange_Status.csv")
df_Stock_Exchange_Status.head()
```

加载股票交易状态数据

| 日期 | 开盘股票指数 | 最高股票指数 | 最低股票指数 | 收盘股票指数 |
|---|---|---|---|---|
| 0 06/30/2023 | 17134.96 | 17233.68 | 17134.96 | 17203.80 |
| 1 06/29/2023 | 16927.29 | 17073.84 | 16914.32 | 17061.21 |
| 2 06/28/2023 | 16940.69 | 16951.88 | 16877.96 | 16926.33 |
| 3 06/27/2023 | 16869.52 | 16987.83 | 16865.20 | 16963.37 |
| 4 06/26/2023 | 16865.40 | 16909.75 | 16805.16 | 16857.36 |

图 8.14：股票交易状态数据集

为后续分析准备数据集。

```
print("########################################")
print("           准备数据集       ")
print("########################################")
```

df_Stock_Exchange_Status =
df_Stock_Exchange_Status[["Open_Stock_Rate","Max__Stock_Rate"
,"Min__Stock_Rate","Close__Stock_Rate"]]
df_Stock_Exchange_Status.head()

```
###########################################
        准备数据集
###########################################
```

| | Open_Stock_Rate | Max__Stock_Rate | Min__Stock_Rate | Close__Stock_Rate |
|---|---|---|---|---|
| 0 | 17134.96 | 17233.68 | 17134.96 | 17203.80 |
| 1 | 16927.29 | 17073.84 | 16914.32 | 17061.21 |
| 2 | 16940.69 | 16951.88 | 16877.96 | 16926.33 |
| 3 | 16869.52 | 16987.83 | 16865.20 | 16963.37 |
| 4 | 16865.40 | 16909.75 | 16805.16 | 16857.36 |

图 8.15：股票交易所状态数据集 – 为 VARMA 准备

```
print("*******************************************")
print("    股票交易所状态可视化    ")
print("*******************************************")
df_Stock_Exchange_Status.plot()
```

```
*******************************************
        股票交易所状态可视化
*******************************************
```

![](img/2118351f9a7fcd5d9f31c52b02964470_383_0.png)

图 8.16：股票交易所状态图

### 平稳性检验 - Dickey-fuller 检验

```
print("****************************************************")
print("Dickey-fuller 检验 - 结果 - Open_Stock_Rate")
print("****************************************************")
df_adftest =
adfuller(df_Stock_Exchange_Status["Open_Stock_Rate"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("\n")
print("****************************************************")
print("Dickey-fuller 检验 - 结果 (Max__Stock_Rate )")
print("****************************************************")
```

```
df_adftest =
adfuller(df_Stock_Exchange_Status["Max__Stock_Rate"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("\n")
print("****************************************************")
print("Dickey-fuller 检验 - 结果 - Min__Stock_Rate ")
print("****************************************************")
df_adftest =
adfuller(df_Stock_Exchange_Status["Min__Stock_Rate"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("\n")
print("****************************************************")
print("Dickey-fuller 检验 - 结果 (Close__Stock_Rate)")
print("****************************************************")
df_adftest =
adfuller(df_Stock_Exchange_Status["Close__Stock_Rate"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
****************************************************
Dickey-fuller 检验 - 结果 - Open_Stock_Rate
```

```
************************************************************
Test Statistic                     7.137927
p-value                            1.000000
#lags used                         9.000000
Observation numbers for test      12.000000
critical value (1%)               -4.137829
critical value (5%)               -3.154972
critical value (10%)              -2.714477
dtype: float64
```

#### 观察

检验统计量为 7.137927
临界值 (1%) 为 -4.137829, (5%) 为 -3.154972, (10%) 为 -2.714477
p 值为 1.00
检验统计量 > 临界值
p 值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。

```
************************************************************
Dickey-fuller 检验 - 结果 (Max__Stock_Rate )
************************************************************
Test Statistic                     1.318857
p-value                            0.996712
#lags used                         9.000000
Observation numbers for test      12.000000
critical value (1%)               -4.137829
critical value (5%)               -3.154972
critical value (10%)              -2.714477
dtype: float64
```

#### 观察

检验统计量为 1.318857
临界值 (1%) 为 -4.137829, (5%) 为 -3.154972, (10%) 为 -2.714477
p 值为 0.996712
检验统计量 > 临界值
p 值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。

```
****************************************************
Dickey-fuller 检验 - 结果 - Min__Stock_Rate
****************************************************
Test Statistic                     1.182309
p-value                            0.995861
#lags used                         9.000000
Observation numbers for test      12.000000
critical value (1%)               -4.137829
critical value (5%)               -3.154972
critical value (10%)              -2.714477
dtype: float64
```

#### 观察

检验统计量为 1.182309
临界值 (1%) 为 -4.137829, (5%) 为 -3.154972, (10%) 为 -2.714477
p 值为 0.995861
检验统计量 > 临界值
p 值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。

```
****************************************************
Dickey-fuller 检验 - 结果 (Close__Stock_Rate)
****************************************************
Test Statistic                     1.934322
p-value                            0.998581
#lags used                         9.000000
Observation numbers for test      12.000000
critical value (1%)               -4.137829
critical value (5%)               -3.154972
critical value (10%)              -2.714477
dtype: float64
```

#### 观察

检验统计量为 1.934322
临界值 (1%) 为 -4.137829, (5%) 为 -3.154972, (10%) 为 -2.714477
p 值为 0.998581
检验统计量 > 临界值
p 值 > 0.05。
根据结果，无法拒绝原假设。因此，该序列是非平稳的。

让我们为该数据集确定 VARMA(p,q) 的阶数。

```
print("****************************************************")
print(" Auto ARIMA 检验 - 对 (Open_Stock_Rate)")
print("****************************************************")
auto_arima(df_Stock_Exchange_Status["Open_Stock_Rate"],
error_action='ignore', trace=True,suppress_warnings=True,
maxiter=10,seasonal=True, m=4)
****************************************************
Auto ARIMA 检验 - 对 (Open_Stock_Rate)
****************************************************
执行逐步搜索以最小化 aic
ARIMA(2,1,2)(1,0,1)[4] intercept   : AIC=272.419, Time=0.12 sec
ARIMA(0,1,0)(0,0,0)[4] intercept   : AIC=262.261, Time=0.01 sec
ARIMA(1,1,0)(1,0,0)[4] intercept   : AIC=264.982, Time=0.05 sec
ARIMA(0,1,1)(0,0,1)[4] intercept   : AIC=264.675, Time=0.07 sec
ARIMA(0,1,0)(0,0,0)[4]             : AIC=261.820, Time=0.01 sec
ARIMA(0,1,0)(1,0,0)[4] intercept   : AIC=264.233, Time=0.04 sec
ARIMA(0,1,0)(0,0,1)[4] intercept   : AIC=264.161, Time=0.04 sec
ARIMA(0,1,0)(1,0,1)[4] intercept   : AIC=265.641, Time=0.08 sec
```

```
ARIMA(1,1,0)(0,0,0)[4] intercept   : AIC=263.096, Time=0.03 sec
ARIMA(0,1,1)(0,0,0)[4] intercept   : AIC=262.758, Time=0.05 sec
ARIMA(1,1,1)(0,0,0)[4] intercept   : AIC=264.825, Time=0.05 sec
最佳模型:  ARIMA(0,1,0)(0,0,0)[4]
总拟合时间: 0.602 秒
print("************************************************************")
print(" Auto ARIMA 检验 - 对 (Max__Stock_Rate)")
print("************************************************************")
auto_arima(df_Stock_Exchange_Status["Max__Stock_Rate"],
           error_action='ignore', trace=True,
           suppress_warnings=True, maxiter=10,seasonal=True, m=4)
************************************************************
Auto ARIMA 检验 - 对 (Max__Stock_Rate)
************************************************************
执行逐步搜索以最小化 aic
ARIMA(2,0,2)(1,0,1)[4] intercept   : AIC=465.598, Time=0.17 sec
ARIMA(0,0,0)(0,0,0)[4] intercept   : AIC=296.526, Time=0.02 sec
ARIMA(1,0,0)(1,0,0)[4] intercept   : AIC=301.230, Time=0.08 sec
ARIMA(0,0,1)(0,0,1)[4] intercept   : AIC=282.941, Time=0.05 sec
ARIMA(0,0,0)(0,0,0)[4]             : AIC=492.981, Time=0.01 sec
ARIMA(0,0,1)(0,0,0)[4] intercept   : AIC=280.356, Time=0.03 sec
ARIMA(0,0,1)(1,0,0)[4] intercept   : AIC=286.232, Time=0.03 sec
ARIMA(0,0,1)(1,0,1)[4] intercept   : AIC=292.787, Time=0.06 sec
ARIMA(1,0,1)(0,0,0)[4] intercept   : AIC=279.698, Time=0.03 sec
```

### 自动 ARIMA 测试 - 针对 (Min__Stock_Rate)

```
ARIMA(1,0,1)(1,0,0)[4] intercept : AIC=290.370, Time=0.07 sec
ARIMA(1,0,1)(0,0,1)[4] intercept : AIC=279.870, Time=0.05 sec
ARIMA(1,0,1)(1,0,1)[4] intercept : AIC=307.377, Time=0.07 sec
ARIMA(1,0,0)(0,0,0)[4] intercept : AIC=278.525, Time=0.04 sec
ARIMA(1,0,0)(0,0,1)[4] intercept : AIC=279.082, Time=0.10 sec
ARIMA(1,0,0)(1,0,1)[4] intercept : AIC=316.621, Time=0.08 sec
ARIMA(2,0,0)(0,0,0)[4] intercept : AIC=279.409, Time=0.04 sec
ARIMA(2,0,1)(0,0,0)[4] intercept : AIC=2987.952, Time=0.03 sec
ARIMA(1,0,0)(0,0,0)[4] : AIC=inf, Time=0.01 sec
Best model: ARIMA(1,0,0)(0,0,0)[4] intercept
Total fit time: 0.985 seconds
```

```
print("****************************************************")
print(" Auto ARIMA Test - on (Min__Stock_Rate)")
print("****************************************************")
auto_arima(df_Stock_Exchange_Status["Min__Stock_Rate"],
           error_action='ignore', trace=True,
           suppress_warnings=True, maxiter=10,seasonal=True, m=4)
```

```
Perform stepwise search to minimize aic
ARIMA(2,1,2)(1,0,1)[4] intercept : AIC=269.834, Time=0.13 sec
ARIMA(0,1,0)(0,0,0)[4] intercept : AIC=261.359, Time=0.01 sec
ARIMA(1,1,0)(1,0,0)[4] intercept : AIC=264.497, Time=0.05 sec
ARIMA(0,1,1)(0,0,1)[4] intercept : AIC=264.064, Time=0.06 sec
ARIMA(0,1,0)(0,0,0)[4] : AIC=261.512, Time=0.01 sec
ARIMA(0,1,0)(1,0,0)[4] intercept : AIC=263.216, Time=0.03 sec
ARIMA(0,1,0)(0,0,1)[4] intercept : AIC=262.796, Time=0.04 sec
ARIMA(0,1,0)(1,0,1)[4] intercept : AIC=264.544, Time=0.05 sec
ARIMA(1,1,0)(0,0,0)[4] intercept : AIC=262.515, Time=0.03 sec
ARIMA(0,1,1)(0,0,0)[4] intercept : AIC=262.118, Time=0.03 sec
ARIMA(1,1,1)(0,0,0)[4] intercept : AIC=264.499, Time=0.03 sec
Best model:  ARIMA(0,1,0)(0,0,0)[4] intercept
Total fit time: 0.492 seconds
```

### 自动 ARIMA 测试 - 针对 (Close__Stock_Rate)

```
print("************************************************************")
print(" Auto ARIMA Test - on (Close__Stock_Rate)")
print("************************************************************")
auto_arima(df_Stock_Exchange_Status["Close__Stock_Rate"],
           error_action='ignore', trace=True,
           suppress_warnings=True, maxiter=10,seasonal=True, m=4)
```

```
************************************************************
Auto ARIMA Test - on (Close__Stock_Rate)
************************************************************
Perform stepwise search to minimize aic
ARIMA(2,1,2)(1,0,1)[4] intercept    : AIC=271.551, Time=0.13 sec
ARIMA(0,1,0)(0,0,0)[4] intercept    : AIC=263.004, Time=0.01 sec
ARIMA(1,1,0)(1,0,0)[4] intercept    : AIC=266.085, Time=0.06 sec
ARIMA(0,1,1)(0,0,1)[4] intercept    : AIC=265.776, Time=0.07 sec
ARIMA(0,1,0)(0,0,0)[4]              : AIC=262.925, Time=0.01 sec
ARIMA(0,1,0)(1,0,0)[4] intercept : AIC=264.904, Time=0.06 sec
ARIMA(0,1,0)(0,0,1)[4] intercept : AIC=263.647, Time=0.07 sec
ARIMA(0,1,0)(1,0,1)[4] intercept : AIC=266.137, Time=0.09 sec
ARIMA(1,1,0)(0,0,0)[4] intercept : AIC=264.204, Time=0.03 sec
ARIMA(0,1,1)(0,0,0)[4] intercept : AIC=263.978, Time=0.04 sec
ARIMA(1,1,1)(0,0,0)[4] intercept : AIC=266.035, Time=0.06 sec
Best model: ARIMA(0,1,0)(0,0,0)[4]
Total fit time: 0.659 seconds
```

尝试对股票交易状态进行一阶差分。

```
print("****************************************************")
print("    1st order difference Stock Exchange Status      ")
print("****************************************************")
df_SES_transformed = df_Stock_Exchange_Status.diff().dropna()
df_SES_transformed.head()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_391_0.png)

将划分数据集：

### 划分测试集和训练集

```
print("***********************************")
print("    Split Test and Train          ")
print("***********************************")
tt_split = 12
train = df_SES_transformed[0:-tt_split]
test = df_SES_transformed[-tt_split:]
test.head()
```

```
***********************************
    Split Test and Train          
***********************************
```

| | Open_Stock_Rate | Max__Stock_Rate | Min__Stock_Rate | Close__Stock_Rate |
|---|---|---|---|---|
| 10 | -259.02 | -49.85 | -169.86 | 54.47 |
| 11 | 49.36 | -168.78 | -81.21 | -214.36 |
| 12 | 33.19 | 79.43 | 162.21 | 116.39 |
| 13 | -102.14 | -116.22 | -114.76 | -72.89 |
| 14 | -27.18 | -51.26 | -45.65 | -94.78 |

图 8.18：股票交易状态测试数据

```
train.head()
```

| | Open_Stock_Rate | Max__Stock_Rate | Min__Stock_Rate | Close__Stock_Rate |
|---|---|---|---|---|
| 1 | -207.67 | -159.84 | -220.64 | -142.59 |
| 2 | 13.40 | -121.95 | -36.36 | -134.88 |
| 3 | -71.17 | 35.95 | -12.76 | 37.04 |
| 4 | -4.12 | -78.08 | -60.04 | -106.01 |
| 5 | 52.43 | 8.08 | 18.09 | 6.35 |

图 8.19：股票交易状态训练数据

使用 SES_transformed 数据构建 VARMA 模型。

### 构建 VARMA 模型

```
print("***********************************")
print("    Build VARMA model              ")
print("***********************************")
model = VARMAX(df_SES_transformed, order=(1,2), trend='c')
SES_results = model.fit(maxiter=1000, disp=False)
SES_results.summary()
```

状态空间模型结果

| 因变量： | ['Open_Stock_Rate', 'Max__Stock_Rate', 'Min__Stock_Rate', 'Close__Stock_Rate'] | 观测数： | 21 |
| :--- | :--- | :--- | :--- |
| 模型： | VARMA(1,2) | 对数似然 | -359.424 |
| | + 截距 | AIC | 842.849 |
| 日期： | 2023年7月2日，星期日 | BIC | 907.609 |
| 时间： | 20:01:21 | HQIC | 856.903 |
| 样本： | 0 | | |
| | -21 | | |
| 协方差类型： | opp | | |

| Ljung-Box (L1) (Q): | 0.12, 0.01, 0.54, 0.78 | Jarque-Bera (JB): | 0.48, 0.79, 0.18, 0.54 |
| :--- | :--- | :--- | :--- |
| Prob(Q): | 0.73, 0.91, 0.46, 0.38 | Prob(JB): | 0.79, 0.67, 0.91, 0.76 |
| 异方差性 (H): | 0.89, 1.46, 4.23, 0.82 | 偏度： | 0.02, -0.31, -0.22, 0.32 |
| Prob(H) (双侧): | 0.88, 0.63, 0.08, 0.80 | 峰度： | 2.26, 2.28, 3.13, 2.53 |

图 8.20：股票交易状态摘要 - I

#### Open_Stock_Rate 方程的结果

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | -26.4423 | 0.022 | -1228.810 | 0.000 | -26.484 | -26.400 |
| L1.Open_Stock_Rate | 0.3801 | 0.178 | 2.132 | 0.033 | 0.031 | 0.729 |
| L1.Max__Stock_Rate | -2.0393 | 0.137 | -14.883 | 0.000 | -2.308 | -1.771 |
| L1.Min__Stock_Rate | -0.2523 | 0.111 | -2.274 | 0.023 | -0.470 | -0.035 |
| L1.Close__Stock_Rate | 0.9941 | 0.080 | 12.451 | 0.000 | 0.838 | 1.151 |
| L1.e(Open_Stock_Rate) | 1.5728 | 0.065 | 24.324 | 0.000 | 1.446 | 1.700 |
| L1.e(Max__Stock_Rate) | -0.6907 | 0.029 | -24.203 | 0.000 | -0.747 | -0.635 |
| L1.e(Min__Stock_Rate) | -1.6018 | 0.041 | -38.748 | 0.000 | -1.683 | -1.521 |
| L1.e(Close__Stock_Rate) | 3.5070 | 0.028 | 123.260 | 0.000 | 3.451 | 3.563 |
| L2.e(Open_Stock_Rate) | 2.6029 | 0.058 | 44.759 | 0.000 | 2.489 | 2.717 |
| L2.e(Max__Stock_Rate) | -1.6251 | 0.048 | -34.184 | 0.000 | -1.718 | -1.532 |
| L2.e(Min__Stock_Rate) | -2.3133 | 0.137 | -16.836 | 0.000 | -2.583 | -2.044 |
| L2.e(Close__Stock_Rate) | 5.7198 | 0.080 | 71.407 | 0.000 | 5.563 | 5.877 |

#### Max__Stock_Rate 方程的结果

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 截距 | -7.2487 | 0.017 | -428.247 | 0.000 | -7.282 | -7.216 |
| L1.Open_Stock_Rate | 1.7647 | 0.063 | 28.028 | 0.000 | 1.641 | 1.888 |
| L1.Max__Stock_Rate | -0.2821 | 0.045 | -6.304 | 0.000 | -0.370 | -0.194 |
| L1.Min__Stock_Rate | -1.2963 | 0.073 | -17.798 | 0.000 | -1.439 | -1.154 |
| L1.Close__Stock_Rate | 0.6506 | 0.142 | 4.577 | 0.000 | 0.372 | 0.929 |
| L1.e(Open_Stock_Rate) | 0.0676 | 0.035 | 1.913 | 0.056 | -0.002 | 0.137 |
| L1.e(Max__Stock_Rate) | -0.0421 | 0.069 | -0.612 | 0.541 | -0.177 | 0.093 |
| L1.e(Min__Stock_Rate) | -0.1588 | 0.119 | -1.339 | 0.180 | -0.391 | 0.074 |
| L1.e(Close__Stock_Rate) | 0.9156 | 0.032 | 28.856 | 0.000 | 0.853 | 0.978 |
| L2.e(Open_Stock_Rate) | -0.9347 | 0.073 | -12.826 | 0.000 | -1.078 | -0.792 |
| L2.e(Max__Stock_Rate) | 0.9743 | 0.043 | 22.566 | 0.000 | 0.890 | 1.059 |
| L2.e(Min__Stock_Rate) | 1.0277 | 0.122 | 8.404 | 0.000 | 0.788 | 1.267 |
| L2.e(Close__Stock_Rate) | -1.7293 | 0.113 | -15.299 | 0.000 | -1.951 | -1.508 |

图 8.21：股票交易状态摘要 - II

### 方程 Min__Stock_Rate 的结果

| | coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| Intercept | -24.6559 | 0.027 | -899.122 | 0.000 | -24.710 | -24.602 |
| L1.Open_Stock_Rate | 1.6445 | 0.090 | 18.333 | 0.000 | 1.469 | 1.820 |
| L1.Max__Stock_Rate | -1.2831 | 0.068 | -18.799 | 0.000 | -1.417 | -1.149 |
| L1.Min__Stock_Rate | -1.2497 | 0.074 | -16.781 | 0.000 | -1.396 | -1.104 |
| L1.Close__Stock_Rate | 0.9347 | 0.114 | 8.191 | 0.000 | 0.711 | 1.158 |
| L1.a(Open_Stock_Rate) | 0.6536 | 0.171 | 3.815 | 0.000 | 0.318 | 0.989 |
| L1.a(Max__Stock_Rate) | -1.1483 | 0.055 | -20.764 | 0.000 | -1.257 | -1.040 |
| L1.a(Min__Stock_Rate) | -0.6665 | 0.060 | -11.019 | 0.000 | -0.785 | -0.548 |
| L1.a(Close__Stock_Rate) | 2.7675 | 0.072 | 38.390 | 0.000 | 2.626 | 2.909 |
| L2.a(Open_Stock_Rate) | 0.5008 | 0.140 | 3.586 | 0.000 | 0.227 | 0.774 |
| L2.a(Max__Stock_Rate) | 0.1768 | 0.059 | 2.988 | 0.003 | 0.061 | 0.293 |
| L2.a(Min__Stock_Rate) | 0.1713 | 0.076 | 2.258 | 0.024 | 0.023 | 0.320 |
| L2.a(Close__Stock_Rate) | 0.9466 | 0.066 | 14.424 | 0.000 | 0.818 | 1.075 |

### 方程 Close__Stock_Rate 的结果

| | coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| Intercept | -9.0389 | 0.041 | -220.847 | 0.000 | -9.119 | -8.959 |
| L1.Open_Stock_Rate | 1.7605 | 0.074 | 23.752 | 0.000 | 1.615 | 1.906 |
| L1.Max__Stock_Rate | 0.6448 | 0.048 | 13.411 | 0.000 | 0.551 | 0.739 |
| L1.Min__Stock_Rate | -1.2578 | 0.152 | -8.261 | 0.000 | -1.556 | -0.959 |
| L1.Close__Stock_Rate | -0.0925 | 0.237 | -0.391 | 0.696 | -0.557 | 0.372 |
| L1.a(Open_Stock_Rate) | -0.6065 | 0.138 | -4.385 | 0.000 | -0.878 | -0.335 |
| L1.a(Max__Stock_Rate) | -0.4047 | 0.205 | -1.978 | 0.048 | -0.806 | -0.004 |
| L1.a(Min__Stock_Rate) | 1.1238 | 0.075 | 15.018 | 0.000 | 0.977 | 1.271 |
| L1.a(Close__Stock_Rate) | -0.2348 | 0.082 | -2.871 | 0.004 | -0.395 | -0.075 |
| L2.a(Open_Stock_Rate) | -1.2457 | 0.146 | -8.550 | 0.000 | -1.531 | -0.960 |
| L2.a(Max__Stock_Rate) | 1.2852 | 0.151 | 8.539 | 0.000 | 0.990 | 1.580 |
| L2.a(Min__Stock_Rate) | 1.3698 | 0.069 | 19.778 | 0.000 | 1.234 | 1.506 |
| L2.a(Close__Stock_Rate) | -2.5765 | 0.077 | -33.654 | 0.000 | -2.727 | -2.426 |

图 8.22：股市状态摘要 -III

#### 误差协方差矩阵

| | coef | std err | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| sqrt.var.Open_Stock_Rate | 81.4816 | 0.022 | 3772.846 | 0.000 | 81.439 | 81.524 |
| sqrt.cov.Open_Stock_Rate.Max__Stock_Rate | 30.4300 | 0.031 | 984.839 | 0.000 | 30.369 | 30.491 |
| sqrt.var.Max__Stock_Rate | 14.7340 | 0.018 | 798.987 | 0.000 | 14.698 | 14.770 |
| sqrt.cov.Open_Stock_Rate.Min__Stock_Rate | 47.7842 | 0.022 | 2127.105 | 0.000 | 47.740 | 47.828 |
| sqrt.cov.Max__Stock_Rate.Min__Stock_Rate | 4.3539 | 0.011 | 391.094 | 0.000 | 4.332 | 4.376 |
| sqrt.var.Min__Stock_Rate | 20.9913 | 0.047 | 450.008 | 0.000 | 20.900 | 21.083 |
| sqrt.cov.Open_Stock_Rate.Close__Stock_Rate | 5.3082 | 0.051 | 103.409 | 0.000 | 5.208 | 5.409 |
| sqrt.cov.Max__Stock_Rate.Close__Stock_Rate | 13.7195 | 0.021 | 663.374 | 0.000 | 13.679 | 13.760 |
| sqrt.cov.Min__Stock_Rate.Close__Stock_Rate | 12.1041 | 0.066 | 182.105 | 0.000 | 11.974 | 12.234 |
| sqrt.var.Close__Stock_Rate | 0.5482 | 0.154 | 3.569 | 0.000 | 0.247 | 0.849 |

图 8.23：股市状态摘要 -IV

从模型结果中找出预测值。

```
print("************************************************************")
print("      Stock Exchange Status Forecasting values")
print("************************************************************")
```

```
df_SES_forecast = SES_results.forecast(10)
df_SES_forecast
```

********************************************************************************
股市状态预测值
********************************************************************************

| | Open_Stock_Rate | Max__Stock_Rate | Min__Stock_Rate | Close__Stock_Rate |
|---|---|---|---|---|
| 21 | -166.116682 | -26.563700 | -121.755816 | -0.688856 |
| 22 | -21.655558 | -129.591574 | -98.744912 | -155.538566 |
| 23 | 99.897015 | 17.895678 | 84.040938 | 7.874464 |
| 24 | -38.340346 | 60.177035 | 18.990617 | 71.927074 |
| 25 | -97.024531 | -69.704042 | -121.424809 | -68.276510 |
| 26 | 41.587529 | -45.829864 | -6.838464 | -65.741920 |
| 27 | 19.198573 | 45.161337 | 49.637914 | 49.308549 |
| 28 | -74.748739 | -18.371234 | -66.978750 | -13.119605 |
| 29 | -13.534122 | -55.690468 | -52.562275 | -67.014948 |
| 30 | 28.625492 | 9.110713 | 27.597134 | 3.541514 |

图 8.24：股市状态预测数据集

```
print("********************************************************************************")
print("    Stock Exchange Status Forecasting Plot")
print("********************************************************************************")
df_SES_forecast.plot()
```

********************************************************************************
股市状态预测图
********************************************************************************

![](img/2118351f9a7fcd5d9f31c52b02964470_396_0.png)

图 8.25：股市状态预测图

### 逆转换过程

我们使用一阶差分进行预测；数据集需要逆转换以比较实际值和预测值。

```
print("************************************************************")
print(" Build the forecast values from the Ist difference ")
print("************************************************************")

df_SES_forecast['Open_Stock_Rate1d'] = \
(df_Stock_Exchange_Status
['Open_Stock_Rate'].iloc[-tt_split-1]-
df_Stock_Exchange_Status
['Open_Stock_Rate'].iloc[-tt_split-2]) + df_SES_forecast
['Open_Stock_Rate'].cumsum()
df_SES_forecast['Open_Stock_Rate_Forecast'] = \
df_Stock_Exchange_Status['Open_Stock_Rate'].iloc[-tt_split-1]
+ df_SES_forecast
['Open_Stock_Rate'].cumsum()
df_SES_forecast['Max__Stock_Rate1d'] = \
(df_Stock_Exchange_Status
['Max__Stock_Rate'].iloc[-tt_split-1]-
df_Stock_Exchange_Status
['Max__Stock_Rate'].iloc[-tt_split-2]) + df_SES_forecast
['Max__Stock_Rate'].cumsum()
df_SES_forecast['Max__Stock_Rate_Forecast'] = \
df_Stock_Exchange_Status['Max__Stock_Rate'].iloc[-tt_split-1] + df_SES_forecast
['Max__Stock_Rate'].cumsum()
df_SES_forecast['Min__Stock_Rate1d'] = \
(df_Stock_Exchange_Status
['Min__Stock_Rate'].iloc[-tt_split-1]-
df_Stock_Exchange_Status
['Min__Stock_Rate'].iloc[-tt_split-2]) + \
df_SES_forecast['Min__Stock_Rate'].cumsum()
df_SES_forecast['Min__Stock_Rate_Forecast'] = \
df_Stock_Exchange_Status['Min__Stock_Rate'].iloc[-tt_split-1]
+ df_SES_forecast['Min__Stock_Rate'].cumsum()
df_SES_forecast['Close__Stock_Rate1d'] = \
(df_Stock_Exchange_Status['Close__Stock_Rate'].iloc[-
tt_split-1]-
df_Stock_Exchange_Status['Close__Stock_Rate'].iloc[-tt_split-
2]) + df_SES_forecast['Close__Stock_Rate'].cumsum()
df_SES_forecast['Close__Stock_Rate_Forecast'] = \
df_Stock_Exchange_Status['Close__Stock_Rate'].iloc[-tt_split-
1] + df_SES_forecast['Close__Stock_Rate'].cumsum()
print("****************************************************
****
****************")
print("股市状态预测 - 逆转换过程后    ")
print("****************************************************
****
****************")
df_SES_forecast
```

```
print("****************************************************
****
***********")
print("   股市状态实际值与预测值对比 - Open_Stock_Rate    ")
print("****************************************************
****
***********")
df_Stock_Exchange_Status['Open_Stock_Rate'][-tt_split:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Open_Stock_Rate_Forecast"].plot(legend=True)
```

股市状态实际值与预测值对比 - Open_Stock_Rate

![](img/2118351f9a7fcd5d9f31c52b02964470_398_0.png)

图 8.26：股市状态实际值与预测值对比 - Open_Stock_Rate

```
print("****************************************************
****
***********")
```

### 使用实际值和预测值评估模型：股票交易所状态

```
print("    Stock Exchange Status Actual Vs Forecasting - Max__Stock_Rate    ")
print("**************************************************")
print("****")
print("***********")
df_Stock_Exchange_Status['Max__Stock_Rate'][-tt_split:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Max__Stock_Rate_Forecast"].plot(legend=True)
print("**************************************************")
print("*******")
```

股票交易所状态实际值与预测值对比 - Max__Stock_Rate
**************************************************
*******

![](img/2118351f9a7fcd5d9f31c52b02964470_399_0.png)

*图 8.27：股票交易所状态实际值与预测值对比 - Max__Stock_Rate*

```
print("**************************************************")
print("****")
print("***********")
print("    Stock Exchange Status Actual Vs Forecasting - Max__Stock_Rate    ")
print("**************************************************")
print("****")
print("**********")
df_Stock_Exchange_Status['Min__Stock_Rate'][-tt_split:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Min__Stock_Rate_Forecast"].plot(legend=True)
*******************************************************
       *******
```

股票交易所状态实际值与预测值对比 - Max__Stock_Rate

```
*******************************************************
       *******
```

![](img/2118351f9a7fcd5d9f31c52b02964470_400_0.png)

**图 8.28：股票交易所状态实际值与预测值对比 - Max__Stock_Rate**

```
print("*******************************************************
     ******
     **********")
print("   Stock Exchange Status Actual Vs Forecasting -
Close__Stock_Rate    ")
print("*******************************************************
     ******
     **********")
df_Stock_Exchange_Status['Close__Stock_Rate'][-nobs:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Close__Stock_Rate_Forecast"].plot(legend=True)
```

*********************************************************************************
**********
股票交易所状态实际值与预测值对比 -
Close__Stock_Rate
*********************************************************************************
**********

![](img/2118351f9a7fcd5d9f31c52b02964470_401_0.png)

**图 8.29：股票交易所状态实际值与预测值对比 - Close__Stock_Rate**

### 使用实际值和预测值评估模型：股票交易所状态

```
print("*********************************************************************************
******
**********")
print("    Model Evaluation  (Stock Exchange Status)   -
Open_Stock_
RateId    ")
print("*********************************************************************************
******
**********")
forcast_actual=df_SES_forecast["Open_Stock_RateId"] -
df_Stock_Exchange_Status["Open_Stock_Rate"]
forcast_data=df_SES_forecast["Open_Stock_Rate1d"]
actual_data=df_Stock_Exchange_Status["Open_Stock_Rate"]
me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual)/actual_data)
rmse = np.mean((forcast_actual)**2)**.5
print("Mean :",me)
print("MAE (Mean absolute error) :",mae)
print("MPE (Mean Percentage Error) :",mpe)
print("RMSE (Root Mean Squared Error) :",rmse)
```

```
****************************************************
**********

    模型评估（股票交易所状态）  -
    Open_Stock_Rate1d

****************************************************
**********
```

```
Mean : -16511.796682144053
MAE (Mean absolute error)  : 16511.796682144053
MPE (Mean Percentage Error) : -1.0022724210314726
RMSE (Root Mean Squared Error) : 16511.796682144053
```

```
print("****************************************************
******
**********")
print("    Model Evaluation (Stock Exchange Status)  -
Max__Stock_Rate    ")
print("****************************************************
******
**********")
forcast_actual=df_SES_forecast["Max__Stock_Rate1d"] -
df_Stock_Exchange_Status["Max__Stock_Rate"]
forcast_data=df_SES_forecast["Max__Stock_Rate1d"]
actual_data=df_Stock_Exchange_Status["Max__Stock_Rate"]
me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual)/actual_data)
rmse = np.mean((forcast_actual)**2)**.5
print("Mean :",me)
print("MAE (Mean absolute error)  :",mae)
print("MPE (Mean Percentage Error) :",mpe)
print("RMSE (Root Mean Squared Error) :",rmse)
```

```
********************************************************************************
        ********

模型评估（股票交易所状态）   - Max__Stock_Rate
********************************************************************************
        ********

Mean : -16327.973700180823
MAE (Mean absolute error)  : 16327.973700180823
MPE (Mean Percentage Error) : -0.9900289769591621
RMSE (Root Mean Squared Error) : 16327.973700180823
```

```
print("********************************************************************************
******
**********")
print("    Model Evaluation (Stock Exchange Status)   - Min__Stock_Rate       ")
print("********************************************************************************
******
**********")
forcast_actual=df_SES_forecast["Min__Stock_RateId"] - df_Stock_Exchange_Status["Min__Stock_Rate"]
forcast_data=df_SES_forecast["Min__Stock_RateId"]
actual_data=df_Stock_Exchange_Status["Min__Stock_Rate"]
me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual)/actual_data)
rmse = np.mean((forcast_actual)**2)**.5
print("Mean :",me)
print("MAE (Mean absolute error)  :",mae)
print("MPE (Mean Percentage Error) :",mpe)
print("RMSE (Root Mean Squared Error) :",rmse)
```

```
********************************************************************************
        ********
```

模型评估（股票交易所状态） - Min__Stock_Rate

********************************************************************************

********

Mean : -16306.745815538612

MAE (Mean absolute error) : 16306.745815538612

MPE (Mean Percentage Error) : -0.9961438799171045

RMSE (Root Mean Squared Error) : 16306.745815538612

```
print("********************************************************************************")
print("******")
print("**********")
print("    Model Evaluation (Stock Exchange Status) - Close__Stock_Rate    ")
print("********************************************************************************")
print("******")
print("**********")
forcast_actual=df_SES_forecast["Close__Stock_RateId"] - df_Stock_Exchange_Status["Close__Stock_Rate"]
forcast_data=df_SES_forecast["Close__Stock_RateId"]
actual_data=df_Stock_Exchange_Status["Close__Stock_Rate"]
me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual)/actual_data)
rmse = np.mean((forcast_actual)**2)**.5
print("Mean :",me)
print("MAE (Mean absolute error) :",mae)
print("MPE (Mean Percentage Error) :",mpe)
print("RMSE (Root Mean Squared Error) :",rmse)
```

********************************************************************************

********

模型评估（股票交易所状态） - Close__Stock_Rate

********************************************************************************

********

Mean : -16332.20885554582

MAE (Mean absolute error) : 16332.20885554582

MPE (Mean Percentage Error) : -0.9925896373524122

RMSE (Root Mean Squared Error) : 16332.20885554582

**注意：** VARMA 模型是 “ARMA” 模型在多元时间序列数据上的扩展。它包含两个主要组成部分，即向量自回归（VAR）和向量移动平均（VMA），类似于 ARMA 模型。向量自回归移动平均（VARMA）模型也可用于构建向量自回归（VAR）和向量移动平均（VMA）模型。通过 VARMA，我们可以通过简单地调整模型参数来构建 VAR 或 VMA 模型。

- VAR 模型 => 将 **q** 参数设置为 0，VARMA 模型即充当 VAR。
- VMA 模型 => 将 **p** 参数设置为 0，VARMA 模型即充当 VMA。

### 带有外生回归变量的向量自回归移动平均（VARMAX）

VARMAX 是 ARMA 和 VARMA 模型的进一步扩展，它引入了称为**外生变量**（也称为协变量）的变量。外生变量是一种特殊变量，它在模型外部单独确定，然后传递给主模型。这里，“X” 代表一个外生变量。主模型是我们用于分析的实际多元时间序列数据，称为**内生数据**，以区别于外生序列。这个 VARMAX 也可以用于在有外生变量且没有趋势和季节性成分的情况下，对 VARX 和 VMAX 进行建模。

VARMAX 模型有助于构建系统中内生变量之间的动态关系，这些变量可以是因变量，也可以是自变量和因变量。这有助于许多基于微观经济和金融的多元时间序列分析，因为所有这些应用都涉及向量时间序列数据中外生和内生成分之间的同期关系。

在此模型中，订单可以通过选项集合自动确定，因为这些模型是根据AR或MA的阶数以及两者与外生变量来定义的，同时也可以进行非自动的阶数选择，如下图8.30所示。

![](img/2118351f9a7fcd5d9f31c52b02964470_406_0.png)

### 使用Python实现VARMAX

让我们使用股票买卖数据集，并为VARMAX模型构建设置p=1，q=2；考虑来自VAR模型实现代码的df_train数据集。

```
VARMAX_results=VARMAX(df_train, order=(1, 2))
VARMAX_model=VARMAX_results.fit(disp=False)
VARMAX_model.summary()
```

### 状态空间模型结果

| 因变量： | ['Buy_stock_amount', 'Selling_stock_amount'] | 观测数量： | 129 |
| :--- | :--- | :--- | :--- |
| 模型： | VARMA(1,2) | 对数似然值 | -2511.970 |
| | + 截距 | AIC | 5057.939 |
| 日期： | Mon, 03 Jul 2023 | BIC | 5106.556 |
| 时间： | 01:57:50 | HQIC | 5077.693 |
| 样本： | 0 | | |
| | - 129 | | |
| 协方差类型： | opg | | |

| Ljung-Box (L1) (Q): | 9.27, 81.09 | Jarque-Bera (JB): | 20.25, 2.89 |
| :--- | :--- | :--- | :--- |
| Prob(Q): | 0.00, 0.00 | Prob(JB): | 0.00, 0.24 |
| 异方差性 (H): | 3.80, 6.63 | 偏度： | 0.14, 0.23 |
| Prob(H) (双侧): | 0.00, 0.00 | 峰度： | 4.92, 2.43 |

*图 8.31: VARMAX - 股票买卖 – 摘要 I*

#### Buy_stock_amount 方程的结果

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| 截距 | 2124.6367 | 20.133 | 105.529 | 0.000 | 2085.176 | 2164.097 |
| L1.Buy_stock_amount | 2.9376 | 0.064 | 46.220 | 0.000 | 2.813 | 3.062 |
| L1.Selling_stock_amount | -1.3025 | 0.029 | -45.590 | 0.000 | -1.358 | -1.246 |
| L1.e(Buy_stock_amount) | -2.8548 | 0.058 | -48.840 | 0.000 | -2.969 | -2.740 |
| L1.e(Selling_stock_amount) | 1.4301 | 0.035 | 41.440 | 0.000 | 1.362 | 1.498 |
| L2.e(Buy_stock_amount) | -4.5204 | 0.098 | -46.052 | 0.000 | -4.713 | -4.328 |
| L2.e(Selling_stock_amount) | 2.6746 | 0.053 | 50.867 | 0.000 | 2.572 | 2.778 |

#### Selling_stock_amount 方程的结果

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| 截距 | 4927.9871 | 11.513 | 428.053 | 0.000 | 4905.423 | 4950.551 |
| L1.Buy_stock_amount | 4.8525 | 0.144 | 33.632 | 0.000 | 4.570 | 5.135 |
| L1.Selling_stock_amount | -2.1752 | 0.064 | -33.858 | 0.000 | -2.301 | -2.049 |
| L1.e(Buy_stock_amount) | -6.6424 | 0.141 | -47.017 | 0.000 | -6.919 | -6.366 |
| L1.e(Selling_stock_amount) | 3.3892 | 0.055 | 61.133 | 0.000 | 3.281 | 3.498 |
| L2.e(Buy_stock_amount) | -8.3567 | 0.242 | -34.523 | 0.000 | -8.831 | -7.882 |
| L2.e(Selling_stock_amount) | 4.8850 | 0.099 | 49.224 | 0.000 | 4.691 | 5.080 |

*图 8.32: VARMAX - 股票买卖 – 摘要 II*

#### 误差协方差矩阵

| | 系数 | 标准误 | z | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| sqrt.var.Buy_stock_amount | 15.1218 | 0.497 | 30.415 | 0.000 | 14.147 | 16.096 |
| sqrt.cov.Buy_stock_amount.Selling_stock_amount | 16.9644 | 1.601 | 10.598 | 0.000 | 13.827 | 20.102 |
| sqrt.var.Selling_stock_amount | 29.7222 | 0.521 | 57.007 | 0.000 | 28.700 | 30.744 |

*图 8.33: VARMAX - 股票买卖 – 摘要 III*

### 预测与绘图

```
VARMAX_model_forecast=VARMAX_model.forecast(10)
```

```
VARMAX_model_forecast
```

| | Buy_stock_amount | Selling_stock_amount |
|---|---|---|
| 129 | 2910.386358 | 6447.970162 |
| 130 | 2946.983160 | 6259.374810 |
| 131 | 2628.796908 | 5612.640483 |
| 132 | 2536.471245 | 5475.438487 |
| 133 | 2443.963178 | 5325.875418 |
| 134 | 2367.019529 | 5202.315160 |
| 135 | 2301.928896 | 5097.718987 |
| 136 | 2246.956685 | 5009.388187 |
| 137 | 2200.522469 | 4934.775986 |
| 138 | 2161.300788 | 4871.753191 |

*图 8.34: VARMAX - 股票买卖 – 预测*

```
VARMAX_model_forecast.plot()
```

![](img/2118351f9a7fcd5d9f31c52b02964470_410_0.png)

*图 8.35: VARMAX - 股票买卖 – 绘图*

### 季节性自回归积分移动平均（SARIMA）

SARIMA是另一种用于单变量时间序列分析和预测的统计技术，是ARIMA的扩展；它用于具有季节性的时间序列。顾名思义，它们将ARIMA模型与季节性水平相结合。它由自回归(P)、差分(D)和移动平均(Q)分量以及季节性水平(s)组成。

参数集与ARIMA类似，为**AR(p)**、**I(d)**和**MA(q)**，此外，参数m或s代表**季节性周期的长度**。

当数据集表现出强烈的季节性模式时，SARIMA模型比ARIMA模型具有一些优势。该数据能够处理复杂的季节性，并且存在多种季节性模式，如每周、每月、每季度和每年的模式。

另一方面，它在模型构建期间需要更多参数，这是扩展模型计算速度的一个挑战部分，不适合基本数据趋势和季节性变化，并且总是假设季节性模式水平随时间保持一致。

我们有SARIMAX模型，它是SARIMA模型的扩展，在构建模型时包含了外生变量。

### 使用Python实现SARIMA

让我们将`Stock_Buy_SARIMAX`作为单变量时间序列数据，并假设数据集中的季节性模式水平随时间保持一致。

```
#load SARIMA libraries
from statsmodels.tsa.statespace.sarimax import SARIMAX
from random import random
#load Stock_Buy_SARIMA data
df_Stock_Buy_SARIMA = pd.read_csv("Stock_Buy_SARIMAX.csv")
print("**********************")
print(" Stock Buy data       ")
print("**********************")
df_Stock_Buy_SARIMA.head()
```

**********************
Stock Buy data
**********************

| | 日期 | Buy_stock_amount |
|---|---|---|
| 0 | 01-01-2021 | 1518.43 |
| 1 | 02-01-2021 | 1517.35 |
| 2 | 03-01-2021 | 1517.87 |
| 3 | 04-01-2021 | 1521.39 |
| 4 | 05-01-2021 | 1532.26 |

*图 8.36: 股票买入数据集*

```
print("****************************************************")
print(" Visualization of Stock Buy plot (Actual) ")
print("****************************************************")
df_Stock_Buy_SARIMA["Buy_stock_amount"].plot()

****************************************************
Visualization of Stock Buy plot (Actual)
****************************************************
```

![](img/2118351f9a7fcd5d9f31c52b02964470_413_0.png)

*图 8.37: 股票买入（实际） – 绘图*

```
#apply SARIMAX model on df_Stock_Buy_SARIMA
SARIMA_results=SARIMAX(df_Stock_Buy_SARIMAX['Buy_stock_amount'], order=(1, 1, 1), seasonal_order=(1, 1, 1, 2))
SARIMA_results_fit = SARIMA_results.fit(disp=False)
SARIMA_results_forecast=SARIMA_results_fit.forecast(10)
SARIMAX_results_forecast
199    4085.218820
200    4118.427420
201    4151.800550
202    4173.171884
Name: predicted_mean, dtype: float64
print("****************************************************")
print(" Visualization of Stock Buy plot (Forecasting) ")
print("****************************************************")
SARIMA_results_forecast.plot()
****************************************************
Visualization of Stock Buy plot (Forecasting)
```

![](img/2118351f9a7fcd5d9f31c52b02964470_414_0.png)

*图 8.38: 股票买入（预测） – 绘图 (SARIMA)*

### 使用Python实现SARIMAX

让我们将`Stock_Buy_SARIMA`数据集作为内生变量，将`Stock_Sell_SARIMAX`数据集作为外生变量，用于此分析和模型构建。

```
#load SARIMA libraries
from statsmodels.tsa.statespace.sarimax import SARIMAX
from random import random
#load Stock_Buy_SARIMAX data
df_Stock_Buy_SARIMA = pd.read_csv("Stock_Buy_SARIMA.csv")
#load Stock_Buy_SARIMAX data [exogenous variable]
df_Stock_Sell_SARIMAX = pd.read_csv("Stock_Sell_SARIMAX.csv")
#apply SARIMAX model on df_Stock_Buy_SARIMA and
df_Stock_Sell_SARIMAX [exogenous ]
SARIMAX_results=SARIMAX(df_Stock_Buy_SARIMA['Buy_stock_amount'], exog=df_Stock_Sell_SARIMAX['Selling_stock_amount'],
```

order=(1, 1, 1), seasonal_order=(0, 0, 0, 0))
SARIMAX_results_fit = SARIMAX_results.fit(disp=False)
SARIMAX_results_forecast=SARIMAX_results_fit.predict(len(df_Stock_Buy_SARIMA['Buy_stock_amount']),
len(df_Stock_Buy_SARIMA['Buy_stock_amount']) +
len(df_Stock_Sell_SARIMAX['Selling_stock_amount']) - 1,
exog=df_Stock_Buy_SARIMA['Buy_stock_amount'].values)
SARIMAX_results_forecast
199    4501.191145
200    4540.925977
201    4580.115347
203    4655.400355
...
393    8345.656679
Name: predicted_mean, Length: 199, dtype: float64
print("**************************************************")
print(" 股票买入图可视化（预测） ")
print("**************************************************")
SARIMAX_results_forecast.plot()

**************************************************
股票买入图可视化（预测）
**************************************************

![](img/2118351f9a7fcd5d9f31c52b02964470_416_0.png)

图 8.39：股票买入与卖出（预测）—— 绘图（SARIMAX）

### 分数自回归积分滑动平均模型（FARIMA）

分数自回归积分滑动平均模型（FARIMA）是一种时间序列模型，是ARIMA的广义形式，它允许非整数差分参数值，并处理时间序列数据中的非高斯特征。该模型专门用于建模具有“长记忆”特性的时间序列预测，其中长记忆均值的衰减过程将比指数衰减过程慢得多。它可被称为FARIMA或ARFIMA。

### FARIMA 或 ARFIMA

![](img/2118351f9a7fcd5d9f31c52b02964470_417_0.png)

参数集为 **AR(p)**、**I(d)** 和 **MA(q)**，与ARIMA类似，只是在构建模型时允许差分(d)取分数值。简而言之，它允许分数阶的积分 **I(d)**，因为对短记忆过程进行分数积分可以得到长记忆过程。

AR和MA的数学表示如下方程：

$$Y_t = C + \sum \beta_i Y_{t-i} + \varepsilon_t \text{ (AR)}$$
$$Y_t = C + \sum \Theta_i \varepsilon_{t-i} \text{ (MA)}$$

FARIMA的数学表示如下方程

$$(1 - \sum_{i=1}^n \beta_i Y^i)(1 - Y)^d X_t = (1 - \sum_{i=1}^n \Theta_i Y^i) + \varepsilon_t$$

- $(1 - \sum_{i=1}^n \beta_i Y^i)$ 代表AR模型。
- $(1 - \sum_{i=1}^n \Theta_i Y^i)$ 代表MA模型。
- **d** 代表分数差分。
- **X_t** 代表生成的时间序列。

克服给定时间序列数据中过度的差异。它还提出了一种集成学习策略，通过建立平均、投票和堆叠，然后结合预测结果，以提高模型的并发性和准确性。

**注意：** SARIMA用于单变量时间序列，是ARIMA的扩展；它用于具有季节性的时间序列。其参数集与ARIMA一样为AR(p)、I(d)和MA(q)，此外，参数 **m** 或 **s** 代表 **季节性周期的长度**。

SARIMAX模型是SARIMA模型的扩展，它在构建模型时包含了外生变量。

FARIMA是一种时间序列模型，是ARIMA的广义形式，它允许非整数差分参数值，并处理时间序列数据中的非高斯特征。该模型专门用于建模具有**长记忆**特性的时间序列预测。

### 结论

在本章中，我们详细讨论了使用单变量和多变量时间序列数据的各种扩展版本的时间序列分析和预测模型，包括VAR、VMA、VARMA及其优点、局限性以及使用Python代码的实现。

讨论了SARIMA统计技术及其如何用于单变量时间序列分析和预测，详细研究了其组成部分，如自回归、差分和滑动平均，以及季节性水平及其季节性周期长度概念的表示，以及使用Python代码的实现。

我们探讨了外生回归变量以及VARMAX和SARIMAX模型，这个VARMAX也可以用于建模带有外生变量且没有趋势和季节性成分的VARX和VMAX，以及使用Python代码的实现。

我们理解了FARIMA如何作为一种时间序列模型，以及它如何通过允许非整数差分参数值和处理时间序列数据中的非高斯特征，从ARIMA广义化而来，用于长记忆，并理解了该模型在缓慢衰减过程方面的工作原理。

本章将提供对VAR、VMA、VARMA、VARMAX、SARIMA、SARIMAX和FARIMA时间序列模型、它们的局限性、优点以及使用数据集实现它们的各种方法的扎实理解。

在下一章中，我们将讨论用于时间序列预测的深度学习，以及深度学习在时间序列分析与预测方面的前景。理解用于时间序列预测的激活函数和深度学习技术（ANNs、CNNs、RNNs和LSTMs），以及多层感知机、CNN、长短期记忆网络（LSTMs）和混合模型。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

- VAR模型处理多变量时间序列数据和双向模型，因变量受其自身过去值或另一个变量的影响。
- 还有其他版本，包括阈值VAR和向量误差修正模型。
- VAR模型不负责处理数据中的非线性和基础结构变化。
- VARMA模型是**ARMA**模型的扩展，但该模型专门用于多变量时间序列数据及其预测。
- VARMA包含两个主要组成部分，即向量自回归（VAR）和向量滑动平均（VMA），类似于ARMA模型。
- VARMA模型也可用于构建向量自回归（VAR）或向量滑动平均（VMA）模型。
- VAR模型通常是AR模型的广义模型。
- VMA模型通常是MA模型的广义模型。
- 从VARMA模型构建VAR和VMA。
  - VAR模型 -> 将“q”参数设置为0，VARMA模型即作为VAR
  - VMA模型 -> 将“p”参数设置为0，VARMA模型即作为VMA
- VARMAX是ARMA和VARMA模型的进一步扩展，包含了称为外生变量的变量，也称为协变量。这里，“X”代表外生变量。
- VARMAX也可用于建模带有外生变量且没有趋势和季节性成分的VARX和VMAX。
- 当数据集表现出强烈的季节性模式时，SARIMA模型比ARIMA模型有一些优势。该数据能够处理复杂的季节性，以及多种季节性模式，如每周、每月、每季度和每年的模式。
- SARIMAX方法能够构建带有外生变量的其他模型，如ARX、MAX、ARMAX和ARIMAX。
- FARIMA是ARIMA的广义形式，它允许非整数差分参数值，处理时间序列数据中的非高斯特征，并用于长记忆。它也可被称为ARFIMA。
- 简而言之，它允许分数阶的积分I(d)，因为对短记忆过程进行分数积分可以得到长记忆过程。

## 第9章

### 用于时间序列分析与预测的深度学习

### 引言

在上一章中，我们详细讨论了向量自回归（VAR）方法及其子类型，随后研究了其实现。我们探讨了使用单变量和多变量时间序列数据的各种扩展版本的时间序列分析和预测模型，包括VAR、VMA和VARMA及其优点、局限性和实现。此外，我们还实验了VARMAX、SARIMAX和FARIMA模型。
本章将帮助我们探索深度学习为何适用于时间序列预测。本章将涵盖激活函数的基本概念，以及用于时间序列预测的深度学习模型——ANNs、CNNs、RNNs和LSTMs的详细研究，以及上述模型的用例和示例代码片段。

### 结构

在本章中，我们将讨论以下主题：

- 时间序列分析中的深度学习
- 激活函数
- 探索用于时间序列预测的各种深度学习模型
  - ANN
  - CNN
  - RNN
  - LSTM

### 时间序列分析中的深度学习

在我们探讨深度学习在时间序列分析与预测（TSA&F）中的应用之前，让我们先理解什么是深度学习以及其原理，以便我们能对此有清晰的认识，并专注于时间序列中的深度学习。

### 深度学习简介

深度学习是人工智能的一个子集，也是机器学习的一部分，它处理结构化和非结构化的数据格式，如图像、视频、文本等。它能够从给定数据中识别复杂的模式，原始数据可以是文本、图像、音频、视频和其他复杂数据，从而以增强的性能非常准确地产生洞察和预测。

深度学习与神经网络紧密合作。其结构复制了人类大脑的工作和思考方式。最近的技术发展和云服务提供了强大的网络、高速度和计算能力，以帮助数据分析和机器学习算法呈指数级执行。关于深度学习模型构建，它促进了大量的图像分类、语音识别和翻译。

![](img/2118351f9a7fcd5d9f31c52b02964470_423_0.png)

*图 9.1：人工智能家族*

总体而言，深度学习在处理复杂的维度模型方法时非常有效，因为在处理机器学习模型时，特征选择的复杂性是一个挑战，而在性能方面，深度学习远优于机器学习。

![](img/2118351f9a7fcd5d9f31c52b02964470_424_0.png)

*图 9.2：性能图：机器学习 vs. 深度学习*

当数据量呈指数级增长、数据高度复杂且数据性质为非线性时，深度学习进入了时间序列分析的领域。由于机器学习技术在模型性能和准确性方面变得低效，因此深度学习对于TSA&F是必要的，而深度学习在这种情况下表现要好得多，原因如下。

-   首先，分析和预测对数据平稳性没有主要要求。
-   无需评估给定数据集的缺失数据和数据季节性，深度学习算法能够处理缺失数据、处理季节性并进行预测。
-   无需像AR、MA、ARIMA和VARMA时间序列模型那样寻找p阶。
-   它能够自动学习复杂的映射关系，并在实现模型时支持从简单I/O到多I/O。
-   它可以从数据集中自动学习特征，不需要特征工程阶段。
-   在处理多变量时，它能够处理特征之间的非线性关系。
-   在使用循环神经网络（RNNs）和长短期记忆（LSTM）算法进行时间序列分析和预测时，它能够处理序列数据。

### 神经网络

在人工智能概念中，神经网络是关键组件，它帮助使用数据构建模型，并以受人类大脑启发的方式指导决策。这个网络由节点（或称为神经元）在分层结构中互连，通常类似于人类大脑。

### 激活函数

激活函数在神经网络中起着至关重要的作用，主要地，它通过内部复杂的加权和计算以及额外添加偏置来帮助模型决定一个神经元是否应该被激活。这个激活函数的输出可能是一个小值或更大的值。如果输入超出了限制，它不会触发；否则，它会正常工作。

我们首先应该理解激活函数的目的。它将非线性引入神经网络的输出，以帮助学习数据集中高度复杂的模式，这在机器学习模型中是不可行的，并支持半结构化和非结构化数据集。

它是如何工作的？

我们知道，在任何编程语言中，任何函数都用于接收值并在我们调用函数时执行一系列操作，同样，激活函数接收网络中前一个单元的输出信号，并将其转换为可以作为输入馈送到网络中下一个单元的某种形式。

它负责定义来自一个单元的输入加权和如何被接收以及如何转换为输出。

我们知道在网络层中有输入层、隐藏层和输出层。所有这些层都是紧密耦合的，所有隐藏层通常使用相同的激活函数，而输出层通常使用与前面层不同的激活函数。这种方法取决于构建模型所需的预测目标。

所有这些函数都是典型的数学方程，它们控制神经网络的输出，并充当开关来激活或停用神经元以获得所需的输出。在神经网络中，输入的加权和通过激活函数传递，并用以下方程表示：

Y = AF ($\sum$ (WTs*I/P + B))

其中，

-   AF -> 激活函数
-   WTs -> 权重
-   I/P -> 输入
-   B -> 偏置

![](img/2118351f9a7fcd5d9f31c52b02964470_426_0.png)

*图 9.3：简单的激活函数*

在我们接下来的章节中具体处理隐藏层之前，让我们先关注主要的激活函数，以便我们清晰理解：

**线性激活函数：** 这个激活函数是一个基本且简单的直线函数，与加权神经元的输入总和成正比，由以下方程表示。

F(x) = Kx

其中K是一个常数值。

它为神经元提供了一系列激活值，并将一组神经元连接在一起。下降将基于激活值在恒定梯度上进行。如果存在任何预测误差，通过反向传播完成的变化是恒定的，不依赖于输入变化来消除梯度。

线性激活函数由*图 9.4*表示：

![](img/2118351f9a7fcd5d9f31c52b02964470_427_0.png)

*图 9.4：线性激活函数*

**Sigmoid函数（逻辑激活函数）：** Sigmoid函数是“深度学习工程”中的一个特殊函数，由于其特性。它是非线性的，范围从0到1，并且不是以零为中心的。由于其饱和梯度的特性，它会杀死梯度。因此，在梯度下降期间没有变化，并且在反向传播期间简化。在这种情况下，神经网络拒绝进一步学习，性能急剧下降。

在特定条件下，大的负数变为“0”，大的正数变为“1”。它适用于逻辑回归模型，其中我们必须预测二进制形式的输出，要么是0，要么是1。

数学上由以下方程表示：
$$Sigmoid(z) = \frac{1}{1 + e^{-z}}$$

Sigmoid函数由*图 9.5*表示：

![](img/2118351f9a7fcd5d9f31c52b02964470_428_0.png)

**Softmax激活函数（逻辑激活函数）：** 这是另一个通用格式的激活函数，用于多类分类。输出（$e^{z^j}$）以向量符号表示，每个可能结果的概率如下：

$$\sigma(z)_i = \frac{e^{zi}}{\sum_{j=i}^{k} e^{zj}}$$

-   对于 i=1,2,3,........ K
-   z = (z1,z2,..........zk)

其中，

-   σ -> Softmax AF
-   z -> 输入向量
-   ezi -> 输入向量的标准指数函数
-   K -> 多类分类器中的类别数
-   ezj -> 输出向量的标准指数函数

此函数应针对下溢（~0）和上溢（~较大值）进行稳定，并在*图 9.6*中表示。

![](img/2118351f9a7fcd5d9f31c52b02964470_430_0.png)

从特性上看，Sigmoid和Softmax是相似的，但它们之间仍然存在差异，**Sigmoid**激活函数专门用于神经网络输出需要是连续的情况，而另一个是分类的（**Softmax**）。

**Tanh函数：** 这个函数也类似于逻辑**Sigmoid**激活函数，tanh函数的范围是从-1到1。它本质上是非线性的，范围从-1到1，并且以零为中心，因此你可以将输出值强烈地映射为负、中性或正。神经网络的隐藏层，由于其值位于-1和0之间或非常接近它，有助于集中数据并使下一层的学习比其他函数更容易。由于这个特性，这种非线性总是存在。

$$\sigma(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}}$$其中，

- σ -> Softmax 激活函数
- z -> 输入向量

Tanh 函数如图 9.7 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_431_0.png)

**修正线性单元（ReLU）函数：** 这是一个非常简单的函数，它有助于解决使用 sigmoid 激活函数时观察到的一些优化问题。这是最常用的激活函数，用于隐藏层，并且不易出现梯度消失问题。

其定义如下方程：

```
Relu(x)= Max(0,x)
```

其中，该函数对负值为零，然后对正值线性增长，如图 9.8 所示。

![](img/2118351f9a7fcd5d9f31c52b02964470_432_0.png)

图 9.8：Relu 函数

ReLU 有两种额外的激活函数，它们定义如下：

- Leaky ReLU
- 指数线性单元（ELU）

**Leaky ReLU：** 这个版本的 ReLU 具备 ReLU 的所有特性，并且得到了很大改进，它永远不会出现“死亡 ReLU”问题。

**ELU（指数线性单元）：** ELU 也是 ReLU 的一个大幅改进的变体，它没有“死亡 ReLU”情况，并且输出更接近零均值。

### 人工神经网络（ANN）

ANN 算法总是处理结构化数据，其功能类似于人脑。它对大量数据执行复杂的计算，属于机器学习和深度学习模型。它源于人脑系统的概念，以及它在生物神经网络格式中的工作方式，尽管它们并不等同，但可能存在各自的优缺点。

它由多个相互连接且组织良好的节点组成，这些节点分布在不同的层中。所有信息流经这些节点，并在训练过程中加强连接，以从输入数据中学习模式、进行预测和分类。

![](img/2118351f9a7fcd5d9f31c52b02964470_433_0.png)

*图 9.9：* ANN 的简单架构

ANN 的架构如*图 9.9*所示。ANN 由三层组成。这些层如下：

- 输入层
- 隐藏层
- 输出层

**输入层：** 网络的输入，可以是馈送到隐藏层的不同格式的数据。

**隐藏层：** 这是中间层，根据配置可以是一层或多层。它执行各种计算，以从输入馈送中提取隐藏的特征和模式。

**输出层：** 隐藏层的输出在隐藏层中经过一系列转换后馈送到输出层，最终将结果作为输出馈送到该层。

整个流程的性能以传递函数的形式表示，即输入的加权和，并包含一个偏置，由以下公式表示：

$$\sum_{i=1}^{n} (w_i * x_i) + b$$

**前馈传播：** 这是一个非常基础的 ANN，数据沿单一方向传播，仅向前传播，经过输入层、隐藏层，然后通过输出层退出。这种传播方式称为前馈传播，通常在这种神经网络中没有反向传播。

**反向传播：** 如果神经网络的输出被识别出任何错误，则应用反向传播，根据前向传播获得的错误率调整网络中连接的权重。这种来回馈送过程将持续进行，直到神经网络以最小的错误率获得正确的输出。

### 长短期记忆（LSTM）

通常，LSTM 在记忆中存储信息，非常类似于计算机内存，它具有写入、读取和删除信息的能力。

LSTM 用于构建 RNN 的构建模块，因为它具有自己的记忆能力，而不是像 RNN 那样。它在反向传播过程中调整权重，这有助于 RNN 将新信息包含在网络中。我们可以说这种方法扩展了 RNN，并扩展了记忆。最终，这个附加功能使 RNN 能够在训练期间长时间记住输入。

**注意：** 深度学习相对于机器学习技术有其优势，它可以处理缺失数据，自行发现特征并进行学习，因此不需要特定的 EDA 和特征工程过程，并且它还能够处理复杂和大型数据。此外，它可以处理结构化、半结构化和非结构化数据，处理序列数据。ANN 算法是一个非常基础的深度学习模型，它处理结构化数据，其功能类似于人脑。

让我们使用 ANN 和 LSTM 模型进行柴油价格预测。数据集如下图所示：

| Sale_Date | Diesel_price |
|---|---|
| 2022-04-16 | 3.65 |
| 2022-04-17 | 3.95 |
| 2022-04-18 | 3.86 |
| 2022-04-18 | 4.06 |
| 2022-04-21 | 3.83 |
| 2022-04-22 | 4.38 |
| 2022-04-24 | 4.48 |
| 2022-04-25 | 4.52 |
| 2022-04-26 | 4.79 |
| 2022-04-26 | 4.52 |
| 2022-04-29 | 4.05 |
| 2022-04-30 | 4.73 |
| 2022-05-02 | 4.42 |
| 2022-05-03 | 4.02 |
| 2022-05-04 | 4.06 |

图 9.10：柴油价格 .csv 文件

```
#fundamental libraries
import pandas as pd
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt
#Keras libraries
from keras.models import Sequential
from keras.layers import Dense
from keras.callbacks import EarlyStopping
from keras.optimizers import Adam
from keras.layers import LSTM
from tensorflow.keras.callbacks import EarlyStopping
#sscikit learn  libraries
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import r2_score
%matplotlib inline
print("########################################")
print("Importing all required libraries")
print("########################################")
```

### 输出

```
########################################
Importing all required libraries
########################################
```

```
print("########################################")
print("loading data from drive successfully")
print("########################################")
df_diesel_price = 
pd.read_csv('/content/drive/MyDrive/diesel_price.csv')
```

### 输出

```
########################################
loading data from the drive successfully
########################################
df_diesel_price.head()
```

| Sale_Date | Diesel_price |
|---|---|
| 2022-04-16 | 3.65 |
| 2022-04-17 | 3.95 |
| 2022-04-18 | 3.86 |
| 2022-04-18 | 4.06 |
| 2022-04-21 | 3.83 |

图 9.11：柴油价格数据集

```
print("###########################")
print("Line Plotthe Diesel price")
print("###########################")
plt.figure(figsize=(8,5))
plt.plot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.title('Day vs Diesel Price')
```

```
###########################
Line Plot the Diesel price
```

### 日期 vs 柴油价格

![](img/2118351f9a7fcd5d9f31c52b02964470_439_0.png)

图 9.12：柴油价格折线图

```
print("###########################")
print("Box Plot the Diesel price")
print("###########################")
plt.figure(figsize=(8,5))
plt.boxplot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('diesel_price')
plt.title('Day vs Diesel Price')
```

![](img/2118351f9a7fcd5d9f31c52b02964470_440_0.png)

图 9.13：柴油价格箱线图

```
print("###########################")
print("       Diesel Dataset Split       ")
print("###########################")
train_ds = df_diesel_price["Diesel_price"].iloc[0:49].values
test_ds = df_diesel_price["Diesel_price"].iloc[49:99].values
```

```
###########################
       Diesel Dataset Split       
###########################
```

```
print("###########################")
print("       Diesel train dataset       ")
print("###########################")
train_ds
```

### 输出

```
###########################
```

### 柴油列车数据集

```
array([3.65, 3.95, 3.86, 4.06, 3.83, 4.38, 4.48, 4.52, 4.79,
       4.52, 4.05,
       4.73, 4.42, 4.02, 4.06, 4.68, 3.88, 4.59, 4.23, 4.35,
       4.43, 4.71,
       4.65, 4.38, 4.29, 4.69, 4.23, 4.05, 3.86, 4.18, 4.54, 4.6,
       4.19,
       4.28, 3.91, 4.19, 4.2, 4.79, 4.3, 4.71, 3.85, 4.3, 4.18,
       4.51,
       3.81, 4.03, 4.51, 4.2, 4.47])
print("###########################")
print("       柴油测试数据集       ")
print("###########################")
test_ds
```

### 输出

```
###########################
       柴油测试数据集
###########################
array([4.14, 4.39, 3.96, 4.47, 4.61, 4.41, 4.76, 3.86, 4.43,
       4.07, 4.6,
       4.32, 4.47, 4.2, 4.24, 4.21, 4.37, 4.4, 4.33, 4.73, 3.87,
       4.69,
       4.06, 3.91, 4.67, 4.78, 4.37, 4.61, 4.05, 4.49, 4.26,
       4.38, 4.25,
       4.05, 4.21, 3.9, 4.04, 4.05, 4.58, 4.56, 4.25, 4.04, 4.03,
       4.39,
       4.47, 4.18, 4.35, 4.02, 4.76, 4.51])
print("######################################################################")
print("       为模型构建 X_train, Y_train, X_test 和 Y_test       ")
print("######################################################################")
X_train = train_ds[:-1]
y_train = train_ds[1:]
X_test = test_ds[:-1]
y_test = test_ds[1:]
```

```
##############################################################################################################
##############################################################################################################

            为模型构建 X_train, Y_train, X_test 和 Y_test

##############################################################################################################
##############################################################################################################
```

```
print("X_train")
X_train
X_train
array([3.65, 3.95, 3.86, 4.06, 3.83, 4.38, 4.48, 4.52, 4.79,
       4.52, 4.05,
       4.73, 4.42, 4.02, 4.06, 4.68, 3.88, 4.59, 4.23, 4.35,
       4.43, 4.71,
       4.65, 4.38, 4.29, 4.69, 4.23, 4.05, 3.86, 4.18, 4.54, 4.6,
       4.19,
       4.28, 3.91, 4.19, 4.2, 4.79, 4.3, 4.71, 3.85, 4.3, 4.18,
       4.51,
       3.81, 4.03, 4.51, 4.2 ])
```

```
print("Y_train")
Y_train
array([3.95, 3.86, 4.06, 3.83, 4.38, 4.48, 4.52, 4.79, 4.52,
       4.05, 4.73,
       4.42, 4.02, 4.06, 4.68, 3.88, 4.59, 4.23, 4.35, 4.43,
       4.71, 4.65,
       4.38, 4.29, 4.69, 4.23, 4.05, 3.86, 4.18, 4.54, 4.6, 4.19,
       4.28,
       3.91, 4.19, 4.2, 4.79, 4.3, 4.71, 3.85, 4.3, 4.18, 4.51,
       3.81,
       4.03, 4.51, 4.2, 4.47])
```

```
print("X_test")
X_test
array([4.14, 4.39, 3.96, 4.47, 4.61, 4.41, 4.76, 3.86, 4.43,
       4.07, 4.6,
       4.32, 4.47, 4.2, 4.24, 4.21, 4.37, 4.4, 4.33, 4.73, 3.87,
       4.69,
       4.06, 3.91, 4.67, 4.78, 4.37, 4.61, 4.05, 4.49, 4.26,
       4.38, 4.25,
       4.05, 4.21, 3.9, 4.04, 4.05, 4.58, 4.56, 4.25, 4.04, 4.03,
       4.39,
       4.47, 4.18, 4.35, 4.02, 4.76])
print("Y_test")
Y_test
array([4.39, 3.96, 4.47, 4.61, 4.41, 4.76, 3.86, 4.43, 4.07,
       4.6, 4.32,
       4.47, 4.2, 4.24, 4.21, 4.37, 4.4, 4.33, 4.73, 3.87, 4.69,
       4.06,
       3.91, 4.67, 4.78, 4.37, 4.61, 4.05, 4.49, 4.26, 4.38,
       4.25, 4.05,
       4.21, 3.9, 4.04, 4.05, 4.58, 4.56, 4.25, 4.04, 4.03, 4.39,
       4.47,
       4.18, 4.35, 4.02, 4.76, 4.51])
print("####################################################################")
print("        使用各种参数构建模型        ")
print("####################################################################")
annmodel = Sequential()
annmodel.add(Dense(12, input_dim=1, activation='relu'))
annmodel.add(Dense(1))
annmodel.compile(loss='mean_squared_error', optimizer='adam')
early_stop = EarlyStopping(monitor='loss', patience=2, verbose=1)
history = annmodel.fit(X_train, y_train, epochs=200, batch_size=1, verbose=1, callbacks=[early_stop], shuffle=False)
```

####################################################################
        使用各种参数构建模型        
####################################################################

```
Epoch 1/200
48/48 [==============================] - 1s 2ms/step - loss: 31.2311
Epoch 2/200
48/48 [==============================] - 0s 2ms/step - loss: 17.1333
Epoch 3/200
48/48 [==============================] - 0s 1ms/step - loss: 8.4328
Epoch 4/200
48/48 [==============================] - 0s 2ms/step - loss: 3.5479
Epoch 5/200
48/48 [==============================] - 0s 1ms/step - loss: 1.2557
Epoch 6/200
48/48 [==============================] - 0s 2ms/step - loss: 0.4139
Epoch 7/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1802
Epoch 8/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1311
Epoch 9/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1229
Epoch 10/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1217
Epoch 11/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1216
Epoch 12/200
48/48 [==============================] - 0s 2ms/step - loss: 0.1215
Epoch 13/200
48/48 [==============================] - 0s 2ms/step - loss: 0.1215
Epoch 14/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1214
Epoch 15/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1214
Epoch 16/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1214
Epoch 17/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1213
Epoch 18/200
48/48 [==============================] - 0s 2ms/step - loss: 0.1213
Epoch 19/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1212
Epoch 20/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1212
Epoch 21/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1211
Epoch 22/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1211
Epoch 23/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1210
Epoch 24/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1210
Epoch 25/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1210
```

```
2/2 [==============================] - 0s 5ms/step
2/2 [==============================] - 0s 6ms/step
R平方分数（训练集）：-0.17
R平方（测试集）：-0.43
########################################
print("########################################")
print("          LSTM - 数据集准备          ")
print("########################################")
X_train_lmse = X_train.reshape(X_train.shape[0], 1, 1)
X_test_lmse = X_test.reshape(X_test.shape[0], 1, 1)
print("########################################")
print('LSTM训练集形状：', X_train_lmse.shape)
print('LSTM测试集形状：', X_test_lmse.shape)
print("########################################")
########################################
          LSTM - 数据集准备
########################################
########################################
LSTM训练集形状： (48, 1, 1)
LSTM测试集形状： (49, 1, 1)
########################################
print("########################################")
print("          使用各种参数构建模型          ")
print("          (LSTM)          ")
print("########################################")
lstm_model = Sequential()
lstm_model.add(LSTM(7, input_shape=(1,
X_train_lmse.shape[1]), activation='relu',
kernel_initializer='lecun_uniform', return_sequences=False))
lstm_model.add(Dense(1))
lstm_model.compile(loss='mean_squared_error',
optimizer='adam')
early_stop = EarlyStopping(monitor='loss', patience=2,
verbose=1)
history_lstm_model = lstm_model.fit(X_train_lmse, y_train,
epochs=200, batch_size=1, verbose=1, shuffle=False,
callbacks=[early_stop])
```

```
##################################################
    使用各种参数构建模型
##################################################
```

```
Epoch 1/200
48/48 [==============================] - 1s 2ms/step - loss: 42.7310
Epoch 2/200
48/48 [==============================] - 0s 2ms/step - loss: 37.0054
Epoch 3/200
48/48 [==============================] - 0s 2ms/step - loss: 32.5832
Epoch 4/200
48/48 [==============================] - 0s 2ms/step - loss: 29.0786
Epoch 5/200
48/48 [==============================] - 0s 2ms/step - loss: 26.2598
Epoch 6/200
48/48 [==============================] - 0s 2ms/step - loss: 23.9736
Epoch 7/200
48/48 [==============================] - 0s 2ms/step - loss: 22.1074
Epoch 8/200
48/48 [==============================] - 0s 2ms/step - loss: 20.5729
Epoch 9/200
48/48 [==============================] - 0s 2ms/step - loss: 19.2985
Epoch 10/200
48/48 [==============================] - 0s 2ms/step - loss: 18.2255
Epoch 11/200
```

48/48 [==============================] - 0s 2ms/step - loss: 17.3053
Epoch 12/200
48/48 [==============================] - 0s 2ms/step - loss: 16.4963
Epoch 13/200
48/48 [==============================] - 0s 2ms/step - loss: 15.7568
Epoch 14/200
48/48 [==============================] - 0s 2ms/step - loss: 15.0284
Epoch 15/200
48/48 [==============================] - 0s 2ms/step - loss: 14.1705
Epoch 16/200
48/48 [==============================] - 0s 2ms/step - loss: 12.7024
Epoch 17/200
48/48 [==============================] - 0s 2ms/step - loss: 9.5004
Epoch 18/200
48/48 [==============================] - 0s 2ms/step - loss: 4.8610
Epoch 19/200
48/48 [==============================] - 0s 2ms/step - loss: 1.6010
Epoch 20/200
48/48 [==============================] - 0s 2ms/step - loss: 0.4225
.
.
.
.
.
.
.
.
.
Epoch 190/200
48/48 [==============================] - 0s 3ms/step - loss: 0.0964
Epoch 191/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0961
Epoch 192/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0958
Epoch 193/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0955
Epoch 194/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0952
Epoch 195/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0949
Epoch 196/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0946
Epoch 197/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0943
Epoch 198/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0940
Epoch 199/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0938
Epoch 200/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0935
print("###########################")
print("        The R2 score        ")
print("###########################")

y_pred_test_lstm = lstm_model.predict(X_test_lmse)
y_train_pred_lstm = lstm_model.predict(X_train_lmse)
print("The R2 score on the Train set is:\t{:0.3f}".format(r2_score(y_train, y_train_pred_lstm)))
print("The R2 score on the Test set is:\t{:0.3f}".format(r2_score(y_test, y_pred_test_lstm)))

### 输出

```
###########################
    The R2 score
###########################
2/2 [==============================] - 0s 7ms/step
2/2 [==============================] - 0s 5ms/step
The R2 score on the Train set is: -0.128
The R2 score on the Test set is: -0.369
```

```
anntest_mse = annmodel.evaluate(X_test, y_test, batch_size=1)
lstm_test_mse = lstm_model.evaluate(X_test_lmse, y_test, batch_size=1)
print("###############################################################")
print("          Model Evaluation process (ANN and LSTM)")
print("###############################################################")
print('ANN: %f'%anntest_mse)
print('LSTM: %f'%lstm_test_mse)
print("###############################################################")
```

### 输出

```
49/49 [==============================] - 0s 1ms/step - loss: 0.0942
49/49 [==============================] - 0s 1ms/step - loss: 0.0900
###############################################################
    Model Evaluation process (ANN and LSTM)
###############################################################
ANN: 0.094176
LSTM: 0.090001
###############################################################
print("##############################################################")
print("        Model Prediction process (ANN and LSTM)")
print("##############################################################")
ann_y_pred_test = annmodel.predict(X_test)
lstm_y_pred_test = lstm_model.predict(X_test_lmse)
print("##############################################################")
```

### 输出

```
##############################################################
        Model Prediction process (ANN and LSTM)
##############################################################
2/2 [==============================] - 0s 6ms/step
2/2 [==============================] - 0s 5ms/step
##############################################################
print("##############################################################")
print("        Line plot for ANN's Prediction for Diesel price")
print("##############################################################")
plt.figure(figsize=(8, 5))
plt.plot(y_test, label='True')
plt.plot(y_pred_test_nn, label='ANN')
plt.title("ANN's Prediction for Diesel price")
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.legend()
plt.show();
```

### 输出

```
##############################################################
######
    Line plot for ANN's Prediction for Diesel price
##############################################################
######
```

![](img/2118351f9a7fcd5d9f31c52b02964470_453_0.png)

图 9.14：ANN 对柴油价格预测的折线图

```
print("##############################################################")
print("    Line plot for LSTM's Prediction for Diesel price    ")
print("##############################################################")
plt.figure(figsize=(8, 5))
plt.plot(y_test, label='True')
plt.plot(lstm_y_pred_test, label='LSTM')
plt.title("LSTM's Prediction for Diesel price ")
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.legend()
plt.show();
```

### 输出

```
###################################################################################################
#######
    Line plot for LSTM's Prediction for Diesel price
###################################################################################################
#######
```

![](img/2118351f9a7fcd5d9f31c52b02964470_454_0.png)

*图 9.15：LSTM 对柴油价格预测的折线图*

### 卷积神经网络 (CNN)

CNN 模型架构专门设计用于处理和预测使用图像、音频和视频的半结构化和非结构化数据。时间序列分析和预测通常取决于数据集的质量。我们已经在[第 3 章，时间序列分析及其组成部分](第 3 章，时间序列分析及其组成部分)中讨论了时间序列数据的重要性和组成部分。

在计算机科学中，图像是一个巨大的像素值矩阵，其大小取决于图像的大小和其中的颜色。每个像素值取决于像素的强度和图像的颜色组成。像素值范围可以从 0 到 255，这是对图像（或）帧的普遍理解。此外，它取决于通道数，可以是一个或三个。假设灰度图像只有一个通道，而彩色图像有三个通道，包括红色、蓝色和绿色。CNN 模型可以根据通道数以及图像宽度和长度的维度，将每个图像识别为像素值矩阵。

关于 CNN 输入，对于计算机视觉 - 图像矩阵作为输入，对于时间序列分析预测 - 一维数组作为输入。

让我们了解 CNN 的组成部分，并将其用于时间序列分析和预测：

- 卷积层
- 池化层
- 全连接层

**卷积层：** 该层通过将输入矩阵乘以特征矩阵来提取输入图像的重要特征，然后滤波器矩阵在输入矩阵上滑动并提取图像的较小子部分。根据滤波器矩阵的类型，有助于我们从早期阶段的输出中提取不同类型的特征。[图 9.16](图 9.16) 显示了对 6×6 图像的滤波器操作。

![](img/2118351f9a7fcd5d9f31c52b02964470_456_0.png)

**阶段 -1：** 从输入图像中提取特征并保持像素关系。

**阶段 2：** 通过以小方块的形式在输入数据上滑动来学习特征。

**填充：** 在我们进行这个缩小过程时，图像角落可能会丢失数据，因此我们必须通过添加额外的“零”边框来填充它们。这个过程在 CNN 模型中称为“填充”。我们可以将这种零填充视为超参数调整。这有助于适当地控制输出图像的大小。我们有一个简单的公式来查找图像的输出大小。

### 图像的输出大小

$$\left( \frac{N - F + 2P}{S} \right) + 1$$

- N->图像尺寸
- F->滤波器尺寸
- P->填充量
- S->步幅

步幅是CNN滤波器的一个参数，它决定了在图像或视频上的移动方式。如果步幅设置为1，那么滤波器将每次移动一个像素或单位，如图9.16所示。

### 池化层

**池化技术：** 如果图像尺寸较大，池化技术可以帮助我们进一步减小结果矩阵，使用不同的池化技术，如下所示：

- 求和池化
- 平均池化
- 最大池化

池化后，图像尺寸显著减小。

**求和池化：** 这种池化方法是将特征图中的所有元素求和，是一种直接的方法。

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 20 |   |
|----|---|
|    |   |

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 20 | 15 |
|----|----|
|    |    |

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 20 | 15 |
|----|----|
| 10 |    |

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 20 | 15 |
|----|----|
| 10 | 19 |

*图9.17：CNN - 池化层（求和池化）*

**最大池化：** 这种技术的基本思想是从图像中找到最大像素，并对输入图像和隐藏层输出矩阵进行下采样。在这里，我们通过降低图像的维度来减小图像。池化技术简单地丢弃最小值并选取最大值。

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 8 |   |
|---|---|
|   |   |

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 8 | 7 |
|---|---|
|   |   |

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 8 | 7 |
|---|---|
| 4 |   |

| 3 | 8 | 0 | 7 |
|---|---|---|---|
| 4 | 5 | 3 | 5 |
| 2 | 1 | 6 | 9 |
| 3 | 4 | 3 | 1 |

| 8 | 7 |
|---|---|
| 4 | 9 |

*图9.18：CNN - 池化层（最大池化）*

**平均池化：** 平均池化是直接计算平均像素并保留块中所有元素的信息。这种技术考虑了像素中的所有信息。

![](img/2118351f9a7fcd5d9f31c52b02964470_462_0.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_462_1.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_462_2.png)

![](img/2118351f9a7fcd5d9f31c52b02964470_462_3.png)

*图9.19：CNN - 池化层（平均池化）*

**全连接层：** 池化过程之后，池化矩阵被展平，结果矩阵被输入到**全连接层**，该层通过其神经网络来识别图像。从全连接层，我们可以组合所有这些特征来创建一个模型。

**添加激活函数：** 最后，我们必须根据问题陈述添加一个激活函数，例如**SIGMOID**或**SOFTMAX**，来对最终输出进行分类。

*图9.20*展示了CNN架构。

![](img/2118351f9a7fcd5d9f31c52b02964470_463_0.png)

*图9.20：CNN架构*

让我们使用ANN和LSTM模型进行柴油价格预测。数据集如下图所示：

| Sale_Date | Diesel_price |
|---|---|
| 2022-04-16 | 3.65 |
| 2022-04-17 | 3.95 |
| 2022-04-18 | 3.86 |
| 2022-04-18 | 4.06 |
| 2022-04-21 | 3.83 |
| 2022-04-22 | 4.38 |
| 2022-04-24 | 4.48 |
| 2022-04-25 | 4.52 |
| 2022-04-26 | 4.79 |
| 2022-04-26 | 4.52 |
| 2022-04-29 | 4.05 |
| 2022-04-30 | 4.73 |
| 2022-05-02 | 4.42 |
| 2022-05-03 | 4.02 |
| 2022-05-04 | 4.06 |

### 图9.21：柴油价格.csv文件

```python
#fundamental libraries
import tensorflow as tf
import matplotlib.pyplot as plt
import matplotlib.pyplot as plt
%matplotlib inline
import warnings
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

#Keras libraries
from keras.callbacks import EarlyStopping
from keras.optimizers import Adam
from keras.layers import LSTM
from tensorflow.keras.callbacks import EarlyStopping
from keras import optimizers
from keras.utils import plot_model
from keras.models import Sequential, Model
from keras.layers.convolutional import Conv1D, MaxPooling1D
from keras.layers import Dense, LSTM, RepeatVector,
TimeDistributed, Flatten
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
import plotly.graph_objs as go
from plotly.offline import init_notebook_mode, iplot

%matplotlib inline
warnings.filterwarnings("ignore")
init_notebook_mode(connected=True)

import itertools
import warnings
warnings.filterwarnings('ignore')
print("####################################")
print("Importing all required libraries")
print("####################################")
```

### 输出

```python
##########################
Importing all required libraries
##########################

print("##########################")
print("loading data from drive successfully")
print("##########################")
df_diesel_price = 
pd.read_csv('/content/drive/MyDrive/diesel_price.csv')
```

### 输出

```python
##########################
loading data from drive successfully
##########################

df_diesel_price.head()
```

| Sale_Date | Diesel_price |
|---|---|
| 2022-04-16 | 3.65 |
| 2022-04-17 | 3.95 |
| 2022-04-18 | 3.86 |
| 2022-04-18 | 4.06 |
| 2022-04-21 | 3.83 |

图9.22：柴油价格数据集

```python
print("###########################")
print("Line Plot the Diesel price")
print("###########################")
plt.figure(figsize=(8,5))
plt.plot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.title('Day vs Diesel Price')
```

绘制柴油价格折线图

![](img/2118351f9a7fcd5d9f31c52b02964470_468_0.png)

图9.23：柴油价格数据集

```python
print("####################################")
print("          Split the dataset          ")
print("####################################")
X_train, X_test, Y_train, Y_test = \ntrain_test_split(df_diesel_price["Diesel_price"],df_diesel_price["Diesel_price"], test_size=0.5, random_state=0)
print("Train Dataset Shape ", X_train.shape)
print('Test Dataset  Shape', X_test.shape)
X_train.head()
```

### 输出

```python
####################################
          Split the dataset          
####################################
Train Dataset Shape (49,)
```

```python
Test Dataset Shape (50,)
90    4.04
59    4.60
0     3.65
34    3.91
28    3.86
Name: Diesel_price, dtype: float64
print("###############################################")
print("       Shaping the Dataset for model building")
print("###############################################")
X_train_series = X_train.values.reshape((X_train.shape[0], 1))
X_test_series = X_test.values.reshape((X_test.shape[0], 1))
```

### 输出

```python
print("###############################################")
print("       Model build using various parameters")
print("###############################################")
model_cnn = Sequential()
model_cnn.add(Conv1D(filters=64, kernel_size=2, activation='relu', input_shape=(X_train_series.shape[0],X_train_series.shape[1])))
model_cnn.add(MaxPooling1D(pool_size=2))
model_cnn.add(Flatten())
model_cnn.add(Dense(50, activation='relu'))
model_cnn.add(Dense(1))
lr = 0.0003
adam = optimizers.Adam(lr)
model_cnn.compile(loss='mse', optimizer=adam)
model_cnn.summary()
###############################################
```

```
Model build using various parameters
##################################################
Model: "sequential_12"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
conv1d_2 (Conv1D)           (None, 48, 64)            192       
max_pooling1d_6 (MaxPooling (None, 24, 64)            0         
flatten_6 (Flatten)         (None, 1536)              0         
dense_27 (Dense)            (None, 50)                76850     
dense_28 (Dense)            (None, 1)                 51        
=================================================================
Total params: 77,093
Trainable params: 77,093
Non-trainable params: 0
_________________________________________________________________
```

```python
print("####################################")
print("          Model fit                ")
print("####################################")
model_cnn = tf.keras.Sequential([tf.keras.layers.Dense(100),tf.keras.layers.Dense(10),tf.keras.layers.Dense(1)])
model_cnn.compile(loss=tf.keras.losses.mae, optimizer=tf.keras.optimizers.Adam(),metrics=['mae'])
model_cnn.fit(X_train, Y_train, epochs=100)
```

```
####################################
          Model fit                
####################################
Epoch 1/100
2/2 [==============================] - 1s 6ms/step - loss: 4.0077 - mae: 4.0077
Epoch 2/100
```

```
2/2 [==============================] - 0s 8ms/step - loss: 3.5000 - mae: 3.5000
Epoch 3/100
2/2 [==============================] - 0s 9ms/step - loss: 2.9875 - mae: 2.9875
Epoch 4/100
2/2 [==============================] - 0s 7ms/step - loss: 2.4793 - mae: 2.4793
Epoch 5/100
2/2 [==============================] - 0s 5ms/step - loss: 1.9655 - mae: 1.9655
Epoch 6/100
2/2 [==============================] - 0s 4ms/step - loss: 1.4470 - mae: 1.4470
Epoch 7/100
2/2 [==============================] - 0s 7ms/step - loss: 0.9223 - mae: 0.9223
Epoch 8/100
2/2 [==============================] - 0s 6ms/step - loss: 0.3900 - mae: 0.3900
Epoch 9/100
2/2 [==============================] - 0s 7ms/step - loss: 0.1297 - mae: 0.1297
Epoch 10/100
2/2 [==============================] - 0s 9ms/step - loss: 0.4401 - mae: 0.4401
Epoch 11/100
2/2 [==============================] - 0s 8ms/step - loss: 0.5539 - mae: 0.5539
Epoch 12/100
2/2 [==============================] - 0s 7ms/step - loss: 0.5197 - mae: 0.5197
Epoch 13/100
2/2 [==============================] - 0s 7ms/step - loss: 0.3762 - mae: 0.3762
Epoch 14/100
2/2 [==============================] - 0s 5ms/step - loss: 0.1500 - mae: 0.1500
Epoch 15/100
2/2 [==============================] - 0s 5ms/step - loss: 0.1143 - mae: 0.1143
Epoch 16/100
2/2 [==============================] - 0s 6ms/step - loss: 0.2522 - mae: 0.2522
Epoch 17/100
2/2 [==============================] - 0s 6ms/step - loss: 0.2610 - mae: 0.2610
Epoch 18/100
2/2 [==============================] - 0s 7ms/step - loss: 0.1675 - mae: 0.1675
Epoch 19/100
2/2 [==============================] - 0s 6ms/step - loss: 0.0474 - mae: 0.0474
Epoch 20/100
2/2 [==============================] - 0s 7ms/step - loss: 0.1626 - mae: 0.1626
.
.
.
.
.
Epoch 95/100
2/2 [==============================] - 0s 5ms/step - loss: 0.0089 - mae: 0.0089
Epoch 96/100
2/2 [==============================] - 0s 5ms/step - loss: 0.0084 - mae: 0.0084
Epoch 97/100
2/2 [==============================] - 0s 5ms/step - loss: 0.0103 - mae: 0.0103
Epoch 98/100
2/2 [==============================] - 0s 5ms/step - loss: 0.0112 - mae: 0.0112
Epoch 99/100
2/2 [==============================] - 0s 5ms/step - loss: 0.0096 - mae: 0.0096
Epoch 100/100
2/2 [==============================] - 0s 7ms/step - loss: 0.0110 - mae: 0.0110
<keras.callbacks.History at 0x7ef371546140>
print("###########################")
print("    模型评估       ")
print("###########################")
model_cnn.evaluate(X_test, Y_test)
model_evaluation_cnn = model_cnn.evaluate(X_test, Y_test, verbose=1)
print('CNN 模型测试准确率:', model_evaluation_cnn[1])

### 输出

```
###########################
    模型评估
###########################
2/2 [==============================] - 0s 4ms/step - loss: 0.0167 - mae: 0.0167
2/2 [==============================] - 0s 8ms/step - loss: 0.0167 - mae: 0.0167
CNN 模型测试准确率: 0.016665244475007057
print("###########################")
print("    模型预测       ")
print("###########################")
y_pred = model_cnn.predict(X_test, verbose=0)
print(y_pred)

### 输出

```
###########################
    模型预测
###########################
[[4.2193966]
 [4.047749 ]
 [3.8665652]]
[ 4.724805 ]
[ 4.352901 ]
[ 4.3719726]
[ 3.8856373]
[ 4.638981 ]
[ 4.3910446]
[ 4.171717 ]
[ 4.5817647]
[ 4.0286775]
[ 4.467333 ]
[ 4.019141 ]
[ 4.49594 ]
.
.
.
.
.
[ 4.3624377] ]

### 循环神经网络 (RNN)

RNN 是深度学习的主要模型之一，也是一种强大的神经网络类型，它非常适合处理时间序列数据或序列数据。与其他深度学习模型相比，它能帮助我们更有效地在时间序列数据或序列数据中提供预测结果。基本上，这源于前馈网络，并且它展示了与人类大脑功能相似的行为。RNN 模型出现在我们的日常生活中，例如 Siri 和 Google Translate。

这种 RNN 非常适合顺序数据，这意味着有序数据在顺序上彼此相关。最被接受的顺序数据类型是时间序列数据，其中一系列数据点以规则的时间间隔（可以是分钟、小时、天、周、月和年）彼此相关。

RNN 源于前馈网络。基于前馈神经网络的特性，信息单向移动，这意味着从输入层到输出层，并通过隐藏层。简单来说，信息直接穿过神经网络。

我们知道前馈神经网络没有记忆功能，无法记住它们接收到的输入，也无法预测接下来会发生什么，以及比我们讨论的其他神经网络更早的细节。它只保留当前输入的细节，而不保留任何其他细节。
但 RNN 会保留当前输入以及它从先前输入中学到的信息，因为信息在这个模型中存在的循环中循环，这种能力帮助模型做出决策。[图 9.24](#) 展示了 FF-NN 和 R-NN 的结构。

![](img/2118351f9a7fcd5d9f31c52b02964470_475_0.png)

在这里，我们可以观察到 RNN 有两个输入：分别是当前输入和最近的过去输入。这是一个重要的特性，因为序列输入数据包含关键信息，而循环输入包含过去的信息。此外，RNN 对当前和先前的输入应用权重，并且它们可以随时间调整权重以进行反向传播和梯度下降。所有这些主要特性在其他深度学习模型中是不可行的。
RNN 具有短期记忆。为了实现该模型，我们可以将其与 LSTM 结合，因为 LSTM 具有长期记忆。最终模型将能够学习长期依赖关系，这一特性使得 RNN 模型比以前更智能，并记住过去的信息以帮助合理地决定下一个估计值。
RNN 与 LSTM 一起用于对时间序列数据进行排序和准确预测。
根据输入和输出，RNN 被分为以下类型。

- 一对一
- 一对多
- 多对一
- 多对多

**一对一：** 这是一种在传统神经网络中使用的非常简单的架构。名称意味着输入和输出都只有一个。

**一对多：** 这也是一种简单的架构，具有单个输入和多个输出。

**多对一：** 这与前一种正好相反。它意味着在某个时间步或之后，由多个输入产生单个输出。

**多对多：** 这是一个强大的网络，具有多个输入，并且输出和复杂性都高于我们讨论的其他类型。

![](img/2118351f9a7fcd5d9f31c52b02964470_476_0.png)

*图 9.25：循环神经网络 – 类型*

### 时间反向传播 (BPTT)

当我们将 RNN 应用于时间序列分析和预测问题陈述时，我们必须将反向传播算法与 RNN 结合起来，这个特定的过程被称为“**时间反向传播**”。

在理解 BPTT 的概念之前，我们必须了解前向传播和反向传播是如何工作的。通常，在神经网络中，前向传播用于从模型获取输出并验证和收集误差（导数误差），随后反向传播用于反向穿过我们的神经网络以找到误差并调整权重，以及减少与权重相关的误差，本质上是从权重中减去这个误差值，这就是神经网络在训练过程中通过来回移动进行学习的方式。请参考神经网络[图 9.9：ANN 的简单架构](#)以获得更好的理解。

在处理时间序列数据时，让我们假设一对一类型的 RNN，一次将一个输入发送到神经网络，并获得一个输出。在反向传播期间，它同时使用当前和先前的输入作为神经网络的输入，这被称为一个**时间步**。因此，有多个时间序列数据点同时进入“RNN”。

### 时间反向传播 (BPTT)

![](img/2118351f9a7fcd5d9f31c52b02964470_477_0.png)

*图 9.26：时间反向传播 (BPTT)*

让我们使用 RNN 和 LSTM 模型进行柴油价格预测。数据集如下图所示。
```

| 销售日期 | 柴油价格 |
|---|---|
| 2022-04-16 | 3.65 |
| 2022-04-17 | 3.95 |
| 2022-04-18 | 3.86 |
| 2022-04-18 | 4.06 |
| 2022-04-21 | 3.83 |
| 2022-04-22 | 4.38 |
| 2022-04-24 | 4.48 |
| 2022-04-25 | 4.52 |
| 2022-04-26 | 4.79 |
| 2022-04-26 | 4.52 |
| 2022-04-29 | 4.05 |
| 2022-04-30 | 4.73 |
| 2022-05-02 | 4.42 |
| 2022-05-03 | 4.02 |
| 2022-05-04 | 4.06 |

图 9.27：柴油价格 .csv 文件

```python
#fundamental libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers
%matplotlib inline
import warnings

#Keras libraries
from keras.layers import Dense,LSTM
from keras import metrics
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import r2_score
from keras.callbacks import EarlyStopping
from keras.optimizers import Adam
from keras.layers import LSTM
from keras import optimizers
from keras.utils import plot_model
from keras.models import Sequential, Model
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
import plotly.graph_objs as go
warnings.filterwarnings('ignore')
print("####################################")
print("Importing all required libraries")
print("####################################")
```

### 输出

```
####################################
Importing all required libraries
####################################
```

```python
print("####################################")
print("loading data from drive successfully")
print("####################################")
```

```python
df_diesel_price = pd.read_csv('/content/drive/MyDrive/diesel_price.csv')
```

### 输出

```
###########################
loading data from drive successfully
###########################
```

```python
df_diesel_price.head()
```

| 销售日期 | 柴油价格 |
|---|---|
| 2022-04-16 | 3.65 |
| 2022-04-17 | 3.95 |
| 2022-04-18 | 3.86 |
| 2022-04-18 | 4.06 |
| 2022-04-21 | 3.83 |

*图 9.28：柴油价格数据集*

```python
print('###########################')
print('Line Plot the Diesel price')
```

```python
print("####################################")
plt.figure(figsize=(8,5))
plt.plot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.title('Day vs Diesel Price')
```

```
####################################
Line Plot the Diesel price
####################################
```

![](img/2118351f9a7fcd5d9f31c52b02964470_481_0.png)

**图 9.29：柴油价格折线图**

```python
print("####################################")
print("        Diesel Dataset Split        ")
print("####################################")
train_ds = df_diesel_price["Diesel_price"].iloc[0:50].values
test_ds = df_diesel_price["Diesel_price"].iloc[50:100].values
```

```
####################################
```

### 柴油数据集划分

```python
print("############################################################")
print("        For Model build X_train,Y_train,X_test and Y_test        ")
print("############################################################")
X_train = train_ds[:-1]
y_train = train_ds[1:]
X_test = test_ds[:-1]
y_test = test_ds[1:]
```

```
############################################################
        For Model build X_train,Y_train,X_test and Y_test
############################################################
```

```python
print("############################################################")
print("        Model build using various parameters        ")
print("############################################################")
rnnmodel = Sequential()
rnnmodel.add(LSTM(5,activation = 'tanh',input_shape = (1,1),recurrent_activation= 'hard_sigmoid'))
rnnmodel.add(Dense(1))
rnnmodel.compile(loss= 'mean_squared_error',optimizer = 'rmsprop', metrics=[metrics.mae])
rnnmodel.summary()
```

### 输出

```
############################################################
        Model build using various parameters
############################################################
Model: "sequential_20"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
lstm_17 (LSTM)              (None, 5)                 140       
_________________________________________________________________
dense_20 (Dense)            (None, 1)                 6         
=================================================================
Total params: 146
Trainable params: 146
Non-trainable params: 0
```

```python
print("########################################")
print("          Fitting the Model            ")
print("########################################")
rnnmodel.fit(tf.expand_dims(X_test, axis=-1), y_test,
epochs=100)
```

```
########################################
          Fitting the Model            
########################################
Epoch 1/100
2/2 [==============================] - 0s 11ms/step - loss: 16.3245 - mean_absolute_error: 4.0320
Epoch 2/100
2/2 [==============================] - 0s 10ms/step - loss: 16.2496 - mean_absolute_error: 4.0227
Epoch 3/100
2/2 [==============================] - 0s 9ms/step - loss: 16.1750 - mean_absolute_error: 4.0134
Epoch 4/100
2/2 [==============================] - 0s 10ms/step - loss: 16.1006 - mean_absolute_error: 4.0041
Epoch 5/100
2/2 [==============================] - 0s 10ms/step - loss: 16.0266 - mean_absolute_error: 3.9949
Epoch 6/100
2/2 [==============================] - 0s 9ms/step - loss: 15.9527 - mean_absolute_error: 3.9856
Epoch 7/100
2/2 [==============================] - 0s 12ms/step - loss: 15.8791 - mean_absolute_error: 3.9764
Epoch 8/100
2/2 [==============================] - 0s 9ms/step - loss: 15.8056 - mean_absolute_error: 3.9671
Epoch 9/100
2/2 [==============================] - 0s 9ms/step - loss: 15.7322 - mean_absolute_error: 3.9579
Epoch 10/100
...
Epoch 95/100
2/2 [==============================] - 0s 11ms/step - loss: 10.7414 - mean_absolute_error: 3.2671
Epoch 96/100
2/2 [==============================] - 0s 13ms/step - loss: 10.6940 - mean_absolute_error: 3.2599
Epoch 97/100
2/2 [==============================] - 0s 12ms/step - loss: 10.6466 - mean_absolute_error: 3.2526
Epoch 98/100
2/2 [==============================] - 0s 11ms/step - loss: 10.5991 - mean_absolute_error: 3.2452
Epoch 99/100
2/2 [==============================] - 0s 10ms/step - loss: 10.5517 - mean_absolute_error: 3.2379
Epoch 100/100
2/2 [==============================] - 0s 10ms/step - loss: 10.5038 - mean_absolute_error: 3.2306
<keras.callbacks.History at 0x799c4af8e140>
```

```python
print("########################################")
print("          Model Prediction process          ")
print("########################################")
y_pred_test_nn = rnnmodel.predict(X_test)
y_train_pred_nn = rnnmodel.predict(X_train)
print("R Square score (Train set):\t{:0.2f}".format(r2_score(y_train, y_train_pred_nn)))
print("R Square (Test set):\t{:0.2f}".format(r2_score(y_test, y_pred_test_nn)))
print("########################################")
```

```
########################################
          Model Prediction process
########################################
2/2 [==============================] - 0s 6ms/step
2/2 [==============================] - 0s 6ms/step
R Square score (Train set): -0.85
R Square (Test set): -1.21
########################################
```

```python
test_mse = model.evaluate(X_test, y_test, batch_size=1)
print("########################################")
print(" Model Evaluation process (ANN and LSTM) ")
print("#####################################################################")
print('ANN: %f', rnntest_mse)
print("#####################################################################")
```

### 输出

```
49/49 [==============================] - 0s 2ms/step - loss: 0.3066 - mae: 0.3066
#####################################################################
Model Evaluation process (ANN and LSTM)
#####################################################################
ANN: %f [0.3065764307975769, 0.3065764307975769]
#####################################################################
```

```python
plt.figure(figsize=(8,5))
plt.plot(y_test,label = 'Test')
plt.plot(Predict, label = 'Prediction')
plt.legend(loc='best')
plt.show()
```

### 结论

在本章中，我们深入探讨了深度学习及其算法，例如人工神经网络（ANN）、长短期记忆网络（LSTM）、卷积神经网络（CNN）和循环神经网络（RNN），以及不同的激活函数。

我们讨论了深度学习的定义及其性能，从而理解了它如何处理结构化和非结构化数据格式，如图像、视频、文本等。我们可以关联并看到深度学习如何与神经网络紧密协作。其结构如何复制人脑的工作和思考方式。

我们探索了激活函数的工作原理及其不同类型，例如线性激活、Sigmoid、Softmax、Tanh和修正线性单元（ReLU）函数。

我们探索了人工神经网络（ANN）的架构，以及它如何处理结构化数据，其功能类似于人脑，并使用Python代码实现了其应用。

我们理解了CNN模型的工作原理，包括其清晰的架构图和CNN的组成部分，并将其用于时间序列分析和预测。包括卷积层、池化层和全连接层。我们使用Python代码，以柴油价格数据集为例，演示了经典方法中的CNN实现。

我们理解了RNN模型在深度学习中的重要作用，其强大的特性使其完美适用于时间序列数据或序列数据。与其他深度学习模型相比，它能更有效地帮助我们在时间序列数据或序列数据中提供预测结果，并使用Python代码进行了实现。

本章将提供对激活函数、ANN、CNN和RNN模型以及时间序列数据的扎实理解，包括它们的局限性、优势、不同类型及其实施方法。

在下一章中，我们将探索和理解Microsoft Azure时间序列洞察组件及其重要性。Azure TSI如何作为一项完全托管的分析、存储和可视化服务，处理来自物联网的近实时数据，以及如何在云环境中扩展它们以实现行业效益。进一步讨论Azure时间序列洞察Gen2在工业物联网中针对各种行业的应用。使用Azure时间序列洞察进行数据探索和视觉异常检测。规划和准备Azure时间序列洞察Gen2环境的最佳实践。Gen1与Gen2的比较。探索一系列功能、关键优势和关键任务。

### 要点回顾

在本章中，记住以下几点将对全书内容大有裨益：

- 什么是深度学习？
  - 深度学习是人工智能的一个子集，也是机器学习的一部分，它处理结构化和非结构化数据格式，如图像、视频、文本等。
- 深度学习是如何工作的？
  - 其结构复制了人脑的工作和思考方式。最近的技术发展和云服务提供了强大的网络、高速度和计算能力，帮助数据分析和机器学习算法呈指数级执行。
- 为什么深度学习比机器学习模型表现更好？
  - 对于给定的数据集，无需评估缺失数据和数据季节性，深度学习算法能够处理缺失数据、处理季节性并进行预测。
  - 无需像AR、MA、ARIMA和VARMA时间序列模型那样寻找p阶。
  - 它能够自动学习复杂的映射关系，在实现模型时支持从简单I/O到多I/O。
  - 它可以从数据集中自动学习特征，无需特征工程阶段。
- 什么是激活函数及其类型？
  - 激活函数在神经网络中起着至关重要的作用，它主要帮助模型通过内部复杂的加权和计算，并额外添加偏置，来决定一个神经元是否应该被激活。
    - 线性激活函数
    - Sigmoid函数（逻辑激活函数）
    - Softmax激活函数（逻辑激活函数）
    - Tanh函数
    - 修正线性单元（ReLU）函数
      - 带泄漏的ReLU
      - 指数线性单元（ELU）
- 激活函数是如何工作的？
  - 激活函数接收网络中前一个单元的输出信号，并将其转换为某种形式，作为输入馈送到网络中的下一个单元。
- 什么是人工神经网络（ANN）
  - ANN算法总是处理结构化数据，其功能类似于人脑。
  - 它由多个相互连接并组织成不同层的节点组成。
  - 所有信息流经这些节点，并在训练期间加强连接，以从输入数据中学习模式、进行预测和分类。
- 什么是卷积神经网络（CNN）
  - CNN模型架构专为使用图像、音频和视频的半结构化和非结构化数据处理及预测应用而设计。时间序列分析和预测通常取决于数据集的质量。
  - CNN的组成部分
    - 卷积层
    - 池化层
    - 全连接层
- 什么是循环神经网络（RNN）
  - RNN是深度学习的主要模型之一，也是一种强大的神经网络类型，完美适用于时间序列数据或序列数据。
  - 基本上，它源自前馈网络，并展示了与人脑功能相似的行为。
  - RNN分为以下类型
    - 一对一
    - 一对多
    - 多对一
    - 多对多
- 什么是时间反向传播（BPTT）
  - 当我们将RNN应用于时间序列分析和预测问题时，必须将反向传播算法与RNN结合使用，这个特定过程称为“时间反向传播”。

## 第10章

### Azure时间序列洞察

### 引言

在上一章中，我们深入探讨了深度学习及其在时间序列分析和预测中的有效性，以及为什么深度学习适用于时间序列预测。我们探索了激活函数的基本概念，并全面学习了深度学习模型——特别是用于时间序列预测的人工神经网络（ANN）、卷积神经网络（CNN）、循环神经网络（RNN）和长短期记忆网络（LSTM）。

本章将帮助我们探索和理解Microsoft Azure时间序列洞察组件及其重要性。我们将学习Azure TSI如何作为一项完全托管的分析、存储和可视化服务，处理来自物联网的近实时数据，以及如何在云环境中扩展它们以实现行业效益。此外，我们将讨论Azure时间序列洞察Gen2在工业物联网中针对各种行业的应用。本章还涵盖了使用Azure时间序列洞察进行数据探索和视觉异常检测。在本章末尾，我们将学习规划和准备Azure时间序列洞察Gen2环境的最佳实践，比较Gen1与Gen2，并探索一系列功能、关键优势和关键任务。

### 结构

在本章中，我们将讨论以下主题：

- 理解Azure - 时间序列洞察（Azure TSI）组件
- Azure-TSI组件的重要性及探索Azure-TSI Gen2
- 用于工业物联网的Azure-TSI Gen2 – 数据分析架构
- 规划和准备Azure-TSI Gen2环境的最佳实践

### 前提条件

关于本章，我们假设读者对云环境（如Azure和AWS）有良好的理解，因为*第10章*和*第11章*侧重于基于时间序列的组件。让我们详细讨论它们。

### 理解 Azure - 时序洞察 (Azure-TSI) Gen2 组件

Microsoft Azure 为多个平台提供各种服务，例如数据分析、数据科学、机器学习、AI 终端等，这些服务都具备强大的组件。

Azure TSI 是一项 Azure 云服务，它能有效地与持续变化且带有时间戳的实时数据集成，这些数据来自与机械设备良好连接的各种行业特定传感器。这种数据可以大规模生成，并为数据分析和预测提供了机会。这可以通过 Azure TSI 来演示。

Azure TSI Gen2 是一项专为工业物联网 (IIoT) 部署设计的分析服务。Azure TSI 提供了一套强大的 API，用于从车间应用中提取明确的行业制造数据，以与当前的工作流集成，从而演示各种数据分析功能，特别是时序分析。

Azure TSI 用于构建通过 IIoT 收集的数据的数据存储、数据可视化和查询，从而进行时序分析和预测。

Azure TSI 收集并存储数据，然后对其进行处理，接着查询并构建不同规模层级的 IoT 数据的各种可视化图表，*图 10.1* 展示了 Azure TSI 的简单架构。

![](img/2118351f9a7fcd5d9f31c52b02964470_493_0.png)

Azure TSI 是一个完全托管的云分析解决方案，提供存储、数据可视化和查询服务，有助于在近乎实时的情况下并发地探索和分析各种 IoT 事件。它可以优化我们的时序数据及其分析，并帮助检测隐藏的趋势、识别异常，并对各种行业问题陈述进行根本原因分析 (RCA)。

### Azure 时序模型

Azure 时序模型是 Azure TSI 的核心单元，它帮助我们在 Azure 环境中收集、整合、管理、维护和改进用于分析的时序数据集。
以下是主要功能：

- 帮助我们创建和管理所有数学计算方面，例如统计和概率函数。
- 定义和配置数据集关系和实例。

### Azure TSI 的组件及其主要工作

Azure TSI 提供以下四个组件，用于从各种数据源消费数据以演示时序数据分析，并使用通过 IIoT 和应用程序（基于事件）消费的数据。

- **集成：** 从本地环境到云环境的数据集成活动至关重要。Azure TSI 广泛地提供了这种便利，特别是通过允许在 Azure IoT Hub 的帮助下连接两端，集成使用 IIoT 设备生成的数据，这些数据以整洁的行列格式呈现。Azure Event Hub 与应用程序连接，从源收集事件，从消息队列中解析它们为 JSON 格式，并将其转换为具有整洁行列数据的结构。它具有在列式存储中链接和索引元数据以及数据的能力。
- **存储：** 来自本地环境的数据以特定格式（如 CSV、XML 和 JSON 结构）被消费，之后数据需要被清洗、整理，然后存储在列式存储中。Azure TSI 还负责通过构建可视化和查询数据来保留系统中需要保留的微调数据。在 Azure TSI 中，数据默认存储在 SSD 存储模型上，并使用 Data Lake Storage Gen2，具有更快的数据检索速度和高效的 400 天数据保留策略，支持对长达 400 天的历史数据进行查询。
- **数据可视化：** 在集成和存储组件的帮助下，从本地数据源获取所需数据并将其存储为列式存储的 SSD 存储中，然后就可以构建可视化图表以便于视觉分析，Azure TSI 通过 TSI 资源管理器提供此功能。
- **查询服务：** 然而，Azure TSI 还通过 TSI 资源管理器和 API 提供查询服务，这有助于我们将时序数据作为服务器层集成到自定义应用程序中。

![](img/2118351f9a7fcd5d9f31c52b02964470_495_0.png)

*图 10.2：Azure TSI 的组件*

**注意：** Azure TSI 提供平台即服务 (PaaS)，它将启用数据的收集、处理和适当存储，然后从不同规模的 IoT 设备分析和查询数据。
在 Azure TSI 中，使用了固态设备 (**SSD**) 存储模型，这比 HDD 更先进，所有数据都存储在闪存芯片中，即使没有电源供应，数据也可以保留。它没有活动部件，更节能且更耐磨损。

### Azure TSI – 版本（Gen 1 和 Gen 2）

当前的 Azure TSI 版本是 Gen 2，之前我们有 Gen 1，但对此版本的支持将持续到 2025 年 3 月（参考 [https://learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-overview](https://learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-overview)）。
让我们专注于 Gen 2，而不是 Gen 1。

Azure TSI Gen 2 为特定于 IoT 的分析服务提供高度可扩展和端到端的解决方案，具有丰富的可视化和 API 以集成客户应用程序。

Azure TSI Gen2 负责通过高度情境化和优化的时序分析和预测来微调数据。它更快地从本地环境收集数据，使用适当的技术进行处理，并将其存储以供正确使用，从而加速从各种 IoT 设备和基于事件的应用程序生成的数据构建复杂查询和丰富的可视化图表。

Azure TSI Gen2 设计得非常灵活，提供临时数据探索和操作分析，例如抑制的趋势和异常，以及实验性根本原因分析，这是工业 IoT 部署和增强的迫切需求。

由 IoT/IIoT 设备生成的数据被 Azure TSI 收集和存储，并用于构建查询和可视化大量的时序数据。

### Azure TSI – 功能

在 Azure 环境中，每个组件都有其功能，Azure TSI 有其特定的功能来满足行业需求。图 10.3 精确地展示了这些功能。

![](img/2118351f9a7fcd5d9f31c52b02964470_496_0.png)

- **快速入门和使用：** 关于 Azure TSI，它不需要直接的数据准备过程，连接到具有大量事件的 IoT 中心或事件中心要快得多。连接后，您可以开始与传感器数据交互，验证您的 IoT 解决方案，并在不编写代码的情况下进行可视化。Azure TSI 为用户提供了一个非常细粒度的、自由文本的查询环境。
- **近乎实时的洞察分析：** Azure TSI 能够以极低的延迟摄取每天由 IoT 和应用程序事件生成的数百万数据。Azure TSI 分析帮助您从收集和存储的传感器数据中提取和探索洞察。最终，它用于发现隐藏的趋势和异常，进行根本原因分析实验，并极大地避免代价高昂的停机时间，这是 Azure TSI 的一项昂贵功能。它支持利用强大的交叉相关技术在历史和实时数据之上发现数据中的隐藏趋势。
- **创新的自定义解决方案：** 通过将 Azure TSI 与客户关键应用程序数据连接，您可以使用 Azure TSI 的 REST API 创建新的、创新的分析自定义解决方案。在消费层，客户可以通过个性化的可视化和实践来探索洞察并构建新的解决方案。
- **可扩展性：** Azure TSI 旨在支持不同规模和保留期限的 IoT。入口流量可以从每天 100 万到 1 亿个事件不等，保留期限为 31 天。

**注意：** 在 Azure TSI 中，我们有以下组件，每个组件执行一项主要任务：集成、存储、数据可视化和查询服务。借助所有这些组件，Azure TSI 在时序分析领域具有出色的能力，例如快速入门和使用数据、执行近乎实时的洞察分析、构建新的创新自定义解决方案以及对现有解决方案的高可扩展性。

### 探索 Azure TSI 数据存储

Azure TSI 的工作方式与其他存储（如 Azure SQL、Azure DW 等）以及 Azure 存储帐户非常相似。正如我们研究时序数据集的各个方面（这些方面必须用于 TSA&F）一样，这在 Azure 中也不例外，并在将数据存储到 Azure TSI 时考虑一些主要因素。

Azure TSI 提供了两种不同的存储功能来处理云环境中的数据，例如内置 Data Lake Storage Gen2 的热存储和冷存储，每种存储都有其优势。

### 冷存储
我们可以按照常规方法，在订阅和特定区域中创建一个新的 Azure 存储资源，并将其附加到 Azure TSI Gen2。物联网和事件数据将定期发送到冷存储，这些数据将以时间顺序在 Azure 存储账户中保留两份副本，并无限期存储在 Azure 存储账户中，同时进行适当分区，以优化操作期间的高性能查询。

### 温存储
这是可选存储，因此可以根据需要启用或禁用。你可以禁用它并利用冷存储中的数据，其中数据保留时间可配置为 7 到 31 天，并且根据需求，我们可以调整这些时间线。

此存储中的数据可通过时间序列查询 API、TSI 资源管理器或 Power BI 连接器访问。访问费用免费，没有分配限制，但在一个实例中，只允许 30 个并发请求。

每当启用温存储时，所有可用数据都会流入你的环境，无论事件时间戳如何，流数据摄入管道的构建方式是为了摄入近实时流数据，而不是历史数据。

保留期过后，温存储中的数据将不再可用。保留期的计算基于事件被索引存储的时间。

如果你将保留期配置为 5 天，即使你存储了 8 天已摄入和索引的数据，5 天后你将无法访问或对数据执行任何预测。但你可以从冷存储中查询。

Azure TSI Gen2 具有良好分区和索引的数据，以优化查询性能。我们知道，如果数据已索引，你可以从温存储和冷存储中查询数据。

我们可以在处理数据时配置警报作为通知。数据捕获量和处理速度可能会影响数据可用性和分区数量。

![图 10.4：Azure TSI 数据存储和处理工作流](img/2118351f9a7fcd5d9f31c52b02964470_499_0.png)

**注意：** Azure TSI 提供两种不同的存储功能，例如**温存储和冷存储**。

**冷存储：** 物联网和事件数据将定期发送到冷存储，这些数据将以时间顺序在 Azure 存储账户中保留两份副本，并无限期存储在 Azure 存储账户中，同时进行适当分区，以优化操作期间的高性能查询。

**温存储：** 这是可选存储，因此可以根据需要启用或禁用。你可以禁用它并利用冷存储中的数据。在此，数据保留时间可配置为 7 到 31 天。

### Azure TSI 的高级架构

图 10.5 展示了 Azure TSI 在实际场景中实现的高级架构。

1. 数据源
   1a. 由制造设备、卫星和医疗设备生成的实时数据通过工业物联网设备传输，并带有时间戳用于时间序列分析。
   1b. 由各种应用程序生成的实时数据，带有时间戳用于时间序列分析，这些应用程序可以是社交媒体、零售等。

2. Azure IoT Hub 和 Azure Event Hub
   2a. 从工业物联网设备传输的数据通过 Azure IoT Hub 配置为获取 Azure 环境。它充当数据集成管道，连接 Azure TSI 平台和设备。它从源获取数据并将其传递给 Azure TSI。
   2b. 从应用程序到特定事件的数据传输通过 Azure Event Hub 配置为获取 Azure 环境。它充当数据集成管道，连接 Azure TSI 平台和应用程序。它从源获取数据并将其传递给 Azure TSI。

### 3. Azure Time Series Insights

由于 Azure TSI 具有查询能力，Azure TSI 中的数据可用于构建各种可视化以进行分析。它提供折线图、正弦图、热图等。

### 4. Power BI

此外，数据可用于在 Power BI 环境中进行高质量和丰富的可视化开发。

### 5. Azure Databricks 和机器学习

以 Azure TSI 作为服务层，数据可以使用 Azure Databricks 和 Azure 机器学习功能进一步处理，以构建复杂的数据分析和模型，将实时数据作为流分析的一部分。

### 6. 仪表板

洞察和智能——来自整体架构的结果。

![图 10.5](img/2118351f9a7fcd5d9f31c52b02964470_500_0.png)

### Azure TSI 服务的优势：

- 主要优势是减少服务数量、架构复杂性和成本。
- 它取代了 Azure 流分析服务、Azure 数据库和内置存储 Data Lake Storage Gen2。
- 数据收集、准备和聚合得到简化，并支持实时分析。
- 提供可视化功能以构建和预览折线图和热图。
- 提供查询功能以访问数据，并通过 API 暴露相同数据。
- 避免昂贵的停机时间，这是 Azure TSI 最昂贵的功能。

*图 10.6* 展示了架构修改——通过引入 Azure Time Series Insights 并用单独的 Azure SQL 存储替换 Azure Stream Analytics 服务，实现近实时流数据分析。

![图 10.6：使用 Azure Stream Analytics 和 Azure TSI（流数据）的架构修改](img/2118351f9a7fcd5d9f31c52b02964470_501_0.png)

### 注意：

- Azure TSI 服务的优势：
- 减少服务数量和架构复杂性及成本。
- 它用内置存储 Data Lake Storage Gen2 取代了 Azure 流分析服务和 Azure 数据库。
- 简化数据处理系统并支持实时分析。
- 提供可视化、查询功能以通过 API 访问数据。
- 避免昂贵的停机时间，这是 Azure TSI 昂贵的功能。

### 创建 Azure IoT hub 实例

按照以下步骤创建 Azure IoT hub：

1. 登录 Azure 门户
2. 你将进入 Azure 门户，如*图 10.7*所示：

![图 10.7：Azure 环境](img/2118351f9a7fcd5d9f31c52b02964470_502_0.png)

3. 你可以在搜索文本框中搜索所需的 Azure 服务/组件，或从可用列表中点击。
4. 点击 **Azure IoT Hub** ![Azure IoT Hub 图标](icon.png)

![图 10.8：在 Azure 门户中搜索 Azure IoT Hub](img/2118351f9a7fcd5d9f31c52b02964470_503_0.png)

5. 一旦你从上一个屏幕点击 Azure IoT Hub 图标，门户将带你进入 IoT Hub 工作区，在那里你可以看到现有 IoT Hub 的列表以及创建新 IoT Hub 的配置。

6. 点击 + 创建菜单

![图 10.9：Azure IoT Hub 环境](img/2118351f9a7fcd5d9f31c52b02964470_503_1.png)

7. 一旦你点击创建 Azure IoT Hub 菜单，门户将带你进入 IoT Hub 配置屏幕，在那里你需要提供以下详细信息：
   a. 资源组
   b. IoT hub 名称
   c. 层
   d. 每日消息限制

8. 资源组（从列表中选择所需的资源组）

![图 10.10](img/2118351f9a7fcd5d9f31c52b02964470_504_0.png)

9. 我们需要提供一个有效的 IoT hub 名称

![图 10.11](img/2118351f9a7fcd5d9f31c52b02964470_504_1.png)

10. 我们必须从列表中选择适当的**层**类型：

![图 10.12：Azure IoT Hub - 配置 – 层选择](img/2118351f9a7fcd5d9f31c52b02964470_505_0.png)

11. 我们必须选择适当的**每日消息限制**：

![图 10.13：Azure IoT Hub - 配置 – 每日消息限制](img/2118351f9a7fcd5d9f31c52b02964470_506_0.png)

12. 一旦所有配置完成，点击 **创建** 按钮。

13. Azure 门户将验证所有配置，并需要几秒钟完成。

![图 10.14](img/2118351f9a7fcd5d9f31c52b02964470_506_1.png)

### 创建 Azure TSI Gen2 环境

让我们按照以下步骤创建 Azure TSI 环境：

1.  登录 Azure 门户。
2.  您将进入如图 10.24 所示的 Azure 门户界面：

![](img/2118351f9a7fcd5d9f31c52b02964470_512_0.png)

图 10.24：Azure 环境

3.  您可以在搜索框中搜索 Azure TSI，然后从列表中找到 TSI，如图 10.25 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_512_1.png)

图 10.25：在 Azure 门户中搜索 Azure TSI

4.  点击上一屏幕列表中的 Azure TSI 后，门户将带您进入 TSI 环境，在那里您可以看到现有的 TSI 列表以及用于创建新 TSI 的配置选项。
5.  点击 `+ Create` 菜单。

![](img/2118351f9a7fcd5d9f31c52b02964470_513_0.png)

图 10.26：Azure TSI 环境

6.  在 Azure TSI 环境中点击创建后，门户将带您进入 TSI 配置屏幕，您需要提供以下详细信息：
    - a. 资源组
    - b. 环境名称
    - c. 层
    - d. 属性名称
    - e. 冷存储

![](img/2118351f9a7fcd5d9f31c52b02964470_513_1.png)

图 10.27：Azure TSI 配置

7.  资源组（从列表中选择所需的资源组）。

![](img/2118351f9a7fcd5d9f31c52b02964470_514_0.png)

图 10.28：Azure TSI 配置 – 资源组

8.  我们需要提供有效的环境名称和层（Gen2）。

![](img/2118351f9a7fcd5d9f31c52b02964470_514_1.png)

图 10.29：Azure TSI 配置 – 层

9.  我们需要适当配置冷存储：
    - a. 存储帐户名称
    - b. 存储帐户类型
    - c. 存储帐户复制
    - d. Data Lake Storage Gen2（已启用/已禁用）

![](img/2118351f9a7fcd5d9f31c52b02964470_515_0.png)

图 10.30：Azure TSI 配置 – 冷存储

10. 我们需要适当配置热存储：
    - a. 启用热存储（是/否）
    - b. 数据保留时间（以天为单位）

![](img/2118351f9a7fcd5d9f31c52b02964470_515_1.png)

图 10.31：Azure TSI 配置 – 热存储（默认）

11. 已将热存储配置为 20 天。

![](img/2118351f9a7fcd5d9f31c52b02964470_516_0.png)

图 10.32：Azure TSI 配置 – 热存储（20 天）

12. 为 TSI 配置 `Event Source`（事件源是向您的 Time Series Insights 环境馈送数据的 IoT Hub 或 Event Hub。）
    - a. 源类型：IoT/Event
    - b. 名称
    - c. IoT/Event Hub 名称
    - d. IoT/Event 访问策略名称
    - e. IoT/Event 消费者组
    - f. 启动选项和时间戳

![](img/2118351f9a7fcd5d9f31c52b02964470_517_0.png)

图 10.33：Azure TSI 配置 – Event Source（默认设置）

13. 为 TSI 配置 `Event Source`（事件源是向您的 Time Series Insights 环境馈送数据的 IoT Hub 或 Event Hub。）
    - a. 源类型：IoT Hub
    - b. 名称：`testtsidemo`
    - c. IoT/Event Hub 名称：`tsidemo`
    - d. IoT/Event 访问策略名称：`Device`
    - e. IoT/Event 消费者组：`$Default`
    - f. 启动选项和时间戳：适当设置

![](img/2118351f9a7fcd5d9f31c52b02964470_518_0.png)

图 10.34：Azure TSI 配置 – Event Source（IoT Hub 名称及其他详细信息）

14. 点击 **Review + Create** 按钮。

![](img/2118351f9a7fcd5d9f31c52b02964470_518_1.png)

图 10.35：Azure TSI 配置 – 已完成

15. 点击 **Review + Create** 按钮后，门户将审核配置并提交部署。

![](img/2118351f9a7fcd5d9f31c52b02964470_519_0.png)

图 10.36：Azure TSI 配置 – 审核和部署初始化

16. 部署正在进行中。

![](img/2118351f9a7fcd5d9f31c52b02964470_519_1.png)

图 10.37：Azure TSI 配置 – 审核完成且部署进行中

17. 部署完成。

![](img/2118351f9a7fcd5d9f31c52b02964470_520_0.png)

图 10.38：Azure TSI 配置 – 审核和部署完成

18. Azure TSI 环境已就绪。

![](img/2118351f9a7fcd5d9f31c52b02964470_520_1.png)

图 10.39：Azure TSI (tsidemo) 已准备就绪，可供使用

19. Azure TSI 环境配置检查。

![](img/2118351f9a7fcd5d9f31c52b02964470_521_0.png)

图 10.40：Azure TSI (tsidemo) 配置检查

### 探索 Azure TSI Explorer

Azure TSI 是一个完全托管的环境，用于即时探索和分析数十亿个 IoT 和事件。

Azure TSI Explorer 由以下七个元素组成：

- **环境面板：** 用于显示所有 Azure TSI 环境。
- **导航栏：** 帮助我们在“模型”和“分析”页面之间切换。
- **层次结构树和搜索面板：** 帮助我们选择和搜索要映射的特定数据元素。
- **时间序列井：** 显示当前选定的数据元素。
- **图表面板：** 显示当前工作图表。
- **时间线：** 帮助我们修改数据元素和图表的工作周期。
- **应用栏：** 提供用户管理选项，并允许我们更改它们和设置。

![](img/2118351f9a7fcd5d9f31c52b02964470_522_0.png)

图 10.41：Azure TSI Explorer

图 10.42 展示了在 Azure TSI Explorer 环境中准备的各种可视化效果。

![](img/2118351f9a7fcd5d9f31c52b02964470_522_1.png)

图 10.42：Azure TSI Explorer – 各种可视化效果

Azure TSI Gen2 提供以下面板，用于选择构建可视化效果的时间段。

![](img/2118351f9a7fcd5d9f31c52b02964470_522_2.png)

图 10.43：Azure TSI Explorer – 面板

借助 Azure TSI Explorer，我们能够从 Azure IoT Hub 和 Azure Event Hub 接收的数据中构建各种可视化图表。使用 C# 查询 Azure TSI 环境中的数据，请参考微软链接：[https://learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-update-query-data-csharp](https://learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-update-query-data-csharp)

### 结论

在本章中，我们详细探讨了 Azure Time Series Insights (TSI) 及其在行业中的重要性，以及它如何紧凑而便捷地处理来自物联网和基于事件的应用程序的数据。我们研究了如何为各种数据分析功能（特别是时间序列分析）配置 Azure TSI Gen2 以提供分析服务。

我们分别从集成、存储、数据可视化和查询服务的角度，明确讨论了 Azure TSI 的组件及其主要工作。

我们深入研究了 Azure TSI 的能力，并从快速入门与体验、近实时洞察分析、创新自定义解决方案以及可扩展性等方面，对每个子主题进行了详细阐述，获益匪浅。

我们通过清晰的图示和深入的阐述，理解了 Azure TSI 数据存储的工作原理及其类别，包括冷存储和温存储。

我们从行业角度，端到端地讨论了 Azure TSI 实现的高层架构。

我们详细介绍了如何创建 Azure IoT Hub 实例和 Azure TSI Gen2 环境、将它们集成，并探索 Azure TSI Explorer 的步骤。

本章将从时间序列分析的角度，为读者提供对 Azure TSI 及其架构优势和能力的扎实理解。

在下一章中，我们将讨论 **Amazon Forecast** 服务及其重要性。我们将探索 Amazon Forecast 的功能和能力，以及它如何在时间序列预测领域发挥作用。我们还将重点关注 Amazon Forecast 的最佳实践。

### 要点回顾

在本章中，记住以下几点将对全书内容大有裨益：

- Azure TSI Gen2 是一项专为工业物联网 (IIoT) 部署设计的分析服务。
- Azure TSI 提供了一套强大的 API，用于从车间应用程序中提取明确的工业制造数据，以与当前工作流集成，从而展示各种数据分析功能，特别是时间序列分析。
- Azure TSI 收集并存储数据，然后进行处理，接着查询并构建不同规模层级的物联网数据可视化。
- Azure TSI 的主要组件如下：
    - 集成
    - 存储
    - 数据可视化
    - 查询服务
- Azure TSI – 能力
    - 快速入门与体验
    - 近实时洞察分析
    - 创新自定义解决方案
    - 可扩展性
- 在 Azure TSI 中，数据默认存储在基于 SSD 的存储模型上，并使用 Data Lake Storage Gen2，具有更快的数据检索速度和高效的 400 天数据保留策略，支持对长达 400 天的历史数据进行查询。
    - 冷存储
    - 温存储 (7-31 天)
- Azure TSI - 高层架构包含以下模块：
    - 数据源
    - Azure IoT Hub 和 Azure Event Hub
    - Azure Time Series Insights
    - Power BI
    - Azure Databricks 和机器学习
    - 仪表板
- Azure TSI 服务的优势：
    - 简化架构并降低成本
    - 缩短数据收集、准备、聚合的过程，并支持实时分析。
    - 提供便捷的可视化功能
    - 通过强大的 API 暴露数据
    - 避免高昂的停机时间

## 第 11 章
AWS Forecast

### 简介

在上一章中，我们详细探讨了 Microsoft Azure 时间序列洞察组件及其重要性。我们了解了 Azure TSI 如何作为一项完全托管的分析、存储和可视化服务，处理来自物联网的近实时数据，以及如何在云环境中为行业利益扩展它们。我们进一步讨论了面向工业物联网的 Azure 时间序列洞察 Gen2 在不同行业中的应用。本章还涵盖了使用 Azure Time Series Insights 进行数据探索和视觉异常检测。在本章末尾，我们学习了规划和准备 Azure 时间序列洞察 Gen2 环境的最佳实践。我们还比较了 Gen1 和 Gen2，并探讨了一系列功能、关键优势和主要工作。

本章将帮助读者理解 Amazon Forecast 及其重要性。我们将了解 Amazon Forecast 的工作原理，研究其功能，探索使用 Amazon Forecast 进行时间序列预测的原则。我们将学习为 Amazon Forecast 设置权限。逐步介绍在 Amazon Forecast 中导入、构建、评估和清理的过程。本章还将讨论 Amazon Forecast 的算法及其最佳实践。最后，我们将为 Amazon Forecast 准备和清理数据。

### 结构

在本章中，我们将讨论以下主题：

- 理解 Amazon Forecast
- Amazon Forecast 的工作原理
- Amazon Forecast 的主要功能
- 设置 Amazon Forecast
- Amazon Forecast 算法
- 最佳实践

### 前提条件

关于本章，我们假设读者了解 Azure 和 AWS 等云环境，因为 *第 10 章，Azure Time Series Insights* 和 *第 11 章，AWS Forecast* 侧重于基于时间序列的组件。让我们详细讨论它们。

### 理解 Amazon Forecast 服务 (AFS)

在我们之前的所有章节中，我们讨论了许多预测技术，准确性对于做出任何商业决策都很重要，最终它有助于我们发展业务。即使我们有特定的服务可以帮助我们以最小的努力实现目标，那也能为我们节省额外的成本和时间。这是 AWS 实施 Amazon Forecast 专门用于时间序列分析和预测的重要策略之一。

从高层次的理解来看，Amazon Forecast 在内部使用机器学习算法和一系列流程，帮助我们预测未来的业务结果，例如买家、卖家、资源计划、市场上的产品需求以及整体财务表现。在内部，它检测模式并对未来的各个方面进行预测，包括趋势、季节性、客户扩展以及在市场中获取新客户。

Amazon Forecast 是一项完全托管的服务，它构建了一种方法，利用统计和机器学习算法处理历史和近实时数据，无需任何机器学习经验即可提供相当准确的时间序列预测。

如前所述，在 *第 4 章：各行业的时间序列分析与预测机会* 中有许多用例，包括银行、金融、物流、零售和医疗保健。您也可以使用预测来预测特定领域的指标。

Amazon Forecast 服务包含多种统计算法，例如指数平滑、ARMA、ARIMA 和非参数时间序列 (NPTS)，以及来自“深度学习”算法家族的 DeepAR+ 和 CNN-QR（CNN 的分位数回归版本）。

### Amazon Forecast 服务工作流程

Amazon Forecast 工作流程通常类似于机器学习工作流程，包含多个阶段，如图 11.1 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_528_0.png)

图 11.1：Amazon Forecast 工作流程

图 11.2 展示了使用 AWS 组件进行 Amazon Forecasting 的高层架构：

![](img/2118351f9a7fcd5d9f31c52b02964470_529_0.png)

*图 11.2：使用 AWS 组件进行 Amazon Forecasting 的高层架构*

### 数据准备

所有数据分析和机器学习数据准备都属于阶段 -1。即使在 Amazon Forecast 工作流程中，当您准备时间序列数据集时，数据准备也是一项主要任务。这是一个耗时的过程，因为高质量的时间序列是预测准确性的关键体现。

在 AFS 中，输入数据集合称为 **数据集组**，这是一个用于组织您的输入数据集、预测器和预测的逻辑容器。此容器用于训练您的预测模型，称为 **预测器**。

每个 **数据集组** 最多可以包含四个或少于四个数据集，如下所示：

- 目标时间序列数据集
- 相关时间序列数据集（可选）
- 项目元数据数据集（可选）
- 特征化数据集（可选）

![](img/2118351f9a7fcd5d9f31c52b02964470_530_0.png)

*图 11.3：Amazon Forecast – 数据集组*

**目标时间序列数据集：** 此数据集是历史时间序列数据输入，包含目标特征、关键观测值、事件和时间戳。此数据集是必需的，因为它指明了我们需要预测的目标字段。[图 11.4](Figure_11.4) 展示了我们用于此目的的目标时间序列数据集的示例数据。

| 日期 | 柴油价格 |
|---|---|
| 2022-04-16 | 5 |
| 2022-04-17 | 6 |
| 2022-04-18 | 5.6 |
| 2022-04-19 | 5.12 |
| 2022-04-20 | 5.1 |
| 2022-04-21 | 5.34 |
| 2022-04-22 | 5.45 |
| 2022-04-23 | 4 |
| 2022-04-24 | 6.17 |
| 2022-04-25 | 4.6 |
| 2022-04-26 | 3.2 |
| 2022-04-27 | 5.13 |
| 2022-04-28 | 4.99 |
| 2022-04-29 | 5.2 |
| 2022-04-30 | 6.08 |

*图 11.4：数据集组 - 目标时间序列数据集*

**相关时间序列数据集（可选）：** 此数据集包含未包含在目标时间序列数据集中的额外时间序列数据，这些数据可能会提高我们最终预测器的准确性。以下数据集包含相关时间序列数据集，并且还包含额外的维度。

| 日期 | 柴油价格 | 地点 |
| :--- | :--- | :--- |
| 2022-04-16 | 5 | 纽约 |
| 2022-04-17 | 6 | 纽约 |
| 2022-04-18 | 5.6 | 芝加哥 |
| 2022-04-19 | 5.12 | 休斯顿 |
| 2022-04-20 | 5.1 | 旧金山 |
| 2022-04-21 | 5.34 | 费城 |
| 2022-04-22 | 5.45 | 圣地亚哥 |
| 2022-04-23 | 4 | 纽约 |
| 2022-04-24 | 6.17 | 芝加哥 |
| 2022-04-25 | 4.6 | 芝加哥 |
| 2022-04-26 | 3.2 | 旧金山 |
| 2022-04-27 | 5.13 | 旧金山 |
| 2022-04-28 | 4.99 | 费城 |
| 2022-04-29 | 5.2 | 费城 |
| 2022-04-30 | 6.08 | 芝加哥 |
| 2022-05-01 | 5.95 | 休斯顿 |
| 2022-05-02 | 5.13 | 休斯顿 |
| 2022-05-03 | 4.8 | 圣地亚哥 |

图 11.5：数据集组 - 相关时间序列数据集

**项目元数据数据集（可选）：** 此类数据集包含数据集中一个或多个数据的分类特征，为目标时间序列数据集中的项目提供有价值的背景信息。数据的值在一段时间内保持不变。如前所述，此类数据集是可选的，其价值在于为数据集组添加了用于详细分析的维度。它包含关于目标时间或相关时间序列数据集的元数据信息，作为维度因子。

在我们的案例中，地理边界和地理边界代码充当柴油定价目标列的元数据。

| 日期 | 柴油价格 | 地理边界 | 地理边界代码 |
|---|---|---|---|
| 2022-04-16 | 5 | 纽约 | 1 |
| 2022-04-17 | 6 | 纽约 | 1 |
| 2022-04-18 | 5.6 | 芝加哥 | 2 |
| 2022-04-19 | 5.12 | 达拉斯 | 3 |
| 2022-04-20 | 5.1 | 旧金山 | 4 |
| 2022-04-21 | 5.34 | 费城 | 5 |
| 2022-04-22 | 5.45 | 圣路易斯 | 6 |
| 2022-04-23 | 4 | 纽约 | 1 |
| 2022-04-24 | 6.17 | 芝加哥 | 2 |
| 2022-04-25 | 4.6 | 芝加哥 | 2 |
| 2022-04-26 | 3.2 | 旧金山 | 4 |
| 2022-04-27 | 5.13 | 旧金山 | 4 |
| 2022-04-28 | 4.99 | 费城 | 5 |
| 2022-04-29 | 5.2 | 费城 | 5 |
| 2022-04-30 | 6.08 | 芝加哥 | 2 |

图 11.6：数据集组 - 项目元数据数据集

**特征工程数据集（可选）：** 这些数据集是基于前图 11.6 中提到的地点或地理边界，为每个项目构建的内置相关时间序列。

Amazon Forecast 提供以下类型的特征工程数据集：

- 节假日特征
    - 基于地点的节假日信息列表
- 天气指数
    - 基于地点的天气信息列表

### Forecast 数据集指南

在为 Amazon Forecast 准备数据集时，我们必须遵循标准、最佳实践和指南，以确保数据集导入过程成功，这包括以下指南。

### 文件格式

- 支持以下格式：
    - 逗号分隔值 (CSV) 格式（默认）
    - Parquet 格式

### 文件名

文件名遵循通常的格式。

- 文件名中必须至少包含一个字母字符。
- 文件名不应仅包含数字。

### 文件分区

- 不支持对处理数据进行文件分区，特别是 Parquet 文件。

### 数据集表头

- 在处理过程中，建议忽略 CSV 文件中的表头。
- Parquet 文件必须包含表头。
- 值不应使用冒号、制表符、空格或任何其他字符分隔，只允许使用逗号

### 数据集状态

- 在导入和训练操作之前，数据集的状态必须为 ACTIVE。

### 数据格式和时间戳

Amazon Forecast 服务支持标准时间戳格式 “yyyy-MM-dd”，其中 “HH:mm:ss” 是可选的。例如，2023-01-02 20:10:00

### 数据集中属性的顺序

**模式定义** 中指定的属性顺序应与您要导入的输入文件中的列顺序相匹配。适用于 CSV 和 Parquet 文件。

### 数据集中属性的顺序

![](img/2118351f9a7fcd5d9f31c52b02964470_536_0.png)

**数据集更新：** 数据集导入任务必须根据 Amazon Forecast 中的以下场景进行处理，以实现“全量和增量”数据集更新：

- **全量数据集更新**
    - 首次将数据集导入 Amazon Forecast 时，应始终是全量导入过程，后续导入可以是全量或增量数据集更新过程。
    - 一旦执行全量更新，整个数据集将被新导入的数据替换。
- **增量数据集更新**
    - 当执行增量过程时，将从当前活动的数据集中读取关键信息，包括时间戳和地理位置等列。不要在增量数据集更新中包含所有这些信息。
- 在这两种情况下，我们都必须在 “Forecast API” 中指定导入模式。

### 数据集中的地理位置信息

当您在数据集中使用 “天气指数” 时，必须包含地理位置属性，建议关联您的时间序列数据集。此属性应在地理位置属性类型中使用模式进行定义。此地理位置将采用两种不同的格式，如下所示：

- 邮政编码或邮编 – 取决于具体国家
- 纬度和经度 - 十进制格式的纬度和经度

### Amazon Forecast 数据集指南

![](img/2118351f9a7fcd5d9f31c52b02964470_538_0.png)

*图 11.8：Amazon Forecast – 数据集指南*

### 数据质量

数据质量在数据科学和机器学习中起着至关重要的作用，因为它会影响预测和预报的结果。Amazon Forecast 可以在一定程度上帮助我们应对这些挑战。这是一个使用直方图并专门针对时间序列数据集评估以下内容的简单练习。
数据集的密度：如果数据密度较高，则预测更准确，否则预测将是一项具有挑战性的任务。最终，这将帮助我们识别数据点的分布、缺失值和集中度。我们可以通过一个简单的直方图来识别这一点，如 *图 11.9* 所示。
有关数据清洗和准备以及 EDA 过程的更多信息，请参阅 *第 2 章：用于时间序列数据分析的 Python*。

![](img/2118351f9a7fcd5d9f31c52b02964470_539_0.png)

*图 11.9：数据集的密度*

### 导入数据

*图 11.10* 展示了 Amazon Forecast 数据集组：

![](img/2118351f9a7fcd5d9f31c52b02964470_539_1.png)

图 11.10：Amazon Forecast 数据集组

图 11.11 展示了 Amazon Forecast 数据集组以及可用的预测领域：

![](img/2118351f9a7fcd5d9f31c52b02964470_540_0.png)

图 11.11：Amazon Forecast 数据集组 – 可用预测领域

图 11.12 展示了 Amazon Forecast 数据集组配置：

![](img/2118351f9a7fcd5d9f31c52b02964470_540_1.png)

图 11.12：Amazon Forecast 数据集组 – 配置

### 训练数据

导入时间序列数据集后，数据将在 Amazon Forecast 中进行训练。在 Amazon Forecast 工作流中训练数据的过程被称为“预测器”。此预测器用于生成预测。默认情况下，Amazon Forecast 可以通过为每个时间序列数据集应用最佳算法组合来创建具有最高精度的预测器。
我们需要配置以下值：

- 数据集组及目标时间序列数据集
- 预测频率，支持小时、天、周和 HH:mm:ss 格式
- 预测范围，用于指定预测长度

*图 11.13* 展示了 Amazon Forecast 数据集详情配置：

![](img/2118351f9a7fcd5d9f31c52b02964470_541_0.png)

*图 11.13：Amazon Forecast 数据集详情 - 配置*

在 Amazon Forecast 中，我们可以使用控制台或 API（CreateDataset）创建数据集组，并配置以下详细信息：

- 频率或间隔
- 时区信息
- 领域或自定义领域
    - （AF 提供了合理的领域以简化您的工作）
- 数据集类型
- 地理位置
- 数据集架构（架构构建器或 JSON 架构）

*图 11.14* 展示了 Amazon Forecast 数据集导入详情配置：

![](img/2118351f9a7fcd5d9f31c52b02964470_542_0.png)

*图 11.14：Amazon Forecast 数据集导入详情 - 配置*

*图 11.15* 展示了 Amazon Forecast 数据集架构配置：

![](img/2118351f9a7fcd5d9f31c52b02964470_542_1.png)

*图 11.15：数据集架构（架构构建器或 JSON 架构）*

*图 11.16* 展示了 Amazon Forecast 数据集架构构建器：

![](img/2118351f9a7fcd5d9f31c52b02964470_542_2.png)

*图 11.16：数据集架构（架构构建器）*

*图 11.17* 展示了 Amazon Forecast 数据集 JSON 架构：

![](img/2118351f9a7fcd5d9f31c52b02964470_543_0.png)

*图 11.17：数据集架构（JSON 架构）*

![](img/2118351f9a7fcd5d9f31c52b02964470_544_0.png)

*图 11.18：预测器配置*

自动预测器和可选设置如 *图 11.19* 所示：

![](img/2118351f9a7fcd5d9f31c52b02964470_544_1.png)

*图 11.19：预测器配置 - 自动预测器和可选设置*

### 预测的创建与选择

根据数据组中目标时间序列数据集的数量，在此过程中将在预测组下创建相应数量的预测。
我们需要配置以下值：

- 预测名称
- 预测器名称（在前面的步骤中配置）
- 预测类型
    - 我们可以配置最多 5 个分位数值，范围从 .01 到 .99
    - 我们可以在配置中提供“均值”作为预测类型
    - 默认情况下，预测值为 .10、.50 和 .90 分位数

![](img/2118351f9a7fcd5d9f31c52b02964470_545_0.png)

*图 11.20：预测配置*

*图 11.21* 展示了预测输出及 .10 到 .95 的范围：

![](img/2118351f9a7fcd5d9f31c52b02964470_546_0.png)

*图 11.21：预测输出*

### 获取预测

Amazon Forecast 帮助我们通过简单的配置来查看和分析上一步生成的预测，如 *图 11.21* 所示。通过提供目标预测、开始日期、结束日期以及针对哪一列，点击“获取预测”按钮即可获取配置值的预测，如 *图 11.22* 所示：

#### 预测查询

创建预测后，Amazon Forecast 会生成您的预测。使用预测查询来查找您的预测。

#### 预测详情

**预测**
选择您要用于查看预测的预测。

**开始日期**
这是您要查看的预测的开始日期。该日期必须晚于您项目的最早条目。

**结束日期**
这是您要查看的预测的结束日期。该日期应早于您项目的最新条目加上预测范围。

选择您要用于查询预测的键/筛选器。

| 预测键 | 值 |
| :--- | :--- |
| | 使用 24 小时格式。 |
| | 使用 24 小时格式。 |

*图 11.22：获取预测 - 查看和分析生成的预测*

*图 11.23* 展示了获取的预测可视化：

![](img/2118351f9a7fcd5d9f31c52b02964470_548_0.png)

*图 11.23：获取预测 - 查看和分析生成的预测*

### Amazon Forecast 的编排

我们已经讨论了端到端的 Amazon Forecast 工作流。关于此服务，多个任务在内部被完美编排，因此我们无需规划和处理这些任务列表。图 11.24 展示了各个阶段：

![](img/2118351f9a7fcd5d9f31c52b02964470_548_1.png)

*图 11.24：Amazon Forecast 的编排*

### Amazon Forecast 的优势：

- 它使用机器学习算法来学习每个项目，并使用最佳算法组合来分析每个考虑的项目。
- 此服务会为导入的数据自动构建最优模型。
- 它支持可解释性，并为此生成报告，这将是理解预测受影响评级的额外优势。
- 工作流可通过 AWS 控制台或 Amazon Forecast API 访问
- 它提供了 **AutoPredictor** 功能，通过为每个数据集中的每个时间序列应用最佳技术来创建更准确的预测。
- 基础设施挑战由 Amazon 管理，这是一项完全托管的服务。

### 结论

在本章中，我们详细讨论了 Amazon Forecast 工作流及其在行业中的重要配置细节，以及它如何紧凑且方便地处理时间序列数据集。

我们探讨了 Amazon Forecast 工作流如何为分析服务配置各个阶段，并附有清晰的图表和详细的说明。

我们讨论了数据准备过程和最佳实践，以及 Amazon Forecast 如何在内部编排多个阶段的概述。

我们精确地研究了数据组和 Amazon Forecast 的优势。我们了解了关于 Forecast 数据集指南的每一个细节。

我们详细介绍了如何进行数据准备、导入数据、训练数据、创建预测、选择过程以及获取预测的步骤。

### 需要记住的要点

在本章中，重要的是要记住一些在整个本书中都很有用的事项：

- Amazon Forecast 是一项完全托管的服务，因此基础设施挑战由 Amazon 自身负责管理。
- Amazon Forecast 工作流易于配置，并将内部处理大多数任务。
- 数据准备过程和最佳实践，以实现准确的预测
- 工作流的每个阶段都非常重要且易于实现
    - 数据准备
    - 导入数据
    - 训练数据
    - 预测创建和选择过程
    - 获取预测
- Amazon Forecast 的优势
    - 完全托管的服务
    - 通过以下方式轻松访问
        - AWS 控制台
        - Amazon Forecast API
    - 它提供了 **AutoPredictor** 功能预测

## 索引

### 符号

二阶指数平滑技术 235

### A

- 绝对误差
    - 计算 244-246
- 激活函数
    - 关于 315
    - 工作原理 315, 316
- 高级分析 56
- 备择假设 159
- Amazon Forecast 数据集
    - 关于 402
    - 数据格式和时间戳 403
    - 数据集属性顺序 403
    - 数据集地理位置信息 404
    - 数据集头 403
    - 数据集状态 403
    - 数据集更新 404
    - 文件格式 403
    - 文件名 403
    - 文件分区 403
- Amazon Forecast 服务 (AFS)
    - 关于 398
    - 数据导入 406-409
    - 数据准备 399
    - 数据训练 409, 410
    - 创建预测 410, 411
    - 获取预测 411, 412
    - 选择预测 410, 411
    - 编排 413
    - 编排优势 413
    - 工作流 399
- 方差分析 (ANOVA) 检验 163, 165
- 人工神经网络 (ANN) 320
    - 架构 321
    - 反向传播 322
    - 前馈传播 321
    - 隐藏层 321
    - 输入层 321

### A

- 输出层 321
- 增广迪基-福勒（ADF）检验
    - 关于 107-110
    - 观察 110
- 增广迪基-福勒（ADF）检验 267, 269
- 自相关 185
- 自相关函数（ACF） 123, 124
- AutoPredictor 特性 413
- 自回归（AR）模型
    - 关于 185, 199
    - 优点 186
    - 实现 186-192
    - 局限性 186
    - p值分析 192-194
    - 测试图，与预测对比 201, 202
    - 使用 Python 195-198
- 自回归积分滑动平均（ARIMA）
    - 关于 219, 220
    - 预测流程工作流 224
    - 使用 Python 实现 220-224
    - 模型适用性 225
    - 时间序列分析 224
- 自回归滑动平均（ARMA）模型 218, 219
- 平均池化 341
- Azure IoT 中心实例
    - 创建 375-383
- Azure 时间序列洞察（Azure-TSI）
    - 功能 370, 371
    - 数据存储，探索 371-373
    - 高级架构 373, 374
    - 服务优势 374, 375
- Azure 时间序列洞察（Azure-TSI）组件
    - 关于 368
    - 数据集成 368
    - 数据存储 368
    - 数据可视化 369
    - 查询服务 369
- Azure 时间序列洞察（Azure-TSI）第一代
    - 组件 369
- Azure 时间序列洞察（Azure-TSI）第二代
    - 组件 367-370
    - 环境，创建 383-391
- Azure 时间序列模型
    - 关于 368
    - 功能 368
- Azure TSI 资源管理器
    - 元素 392
    - 探索 392-394

### B

- 时间反向传播（BPTT） 354
- 双变量分析
    - 关于 92
    - 条形图 93
    - 箱线图 93
    - 散点图 94
    - 小提琴图 94
- Box-Cox 变换 172, 176
- 箱线图 154

### C

- 分类数据
    - 连续数据 25
    - 名义数据 25
    - 有序数据 25
    - 处理 25
- 分类列
    - 处理 77
- 集中趋势度量 152
- 特征，时间序列数据
    - 季节性 104
    - 平稳性 103
    - 趋势 104
- 云表头转换 78, 79
- 组件，时间序列数据
    - 偏自相关函数（PACF） 124
    - 增广迪基-福勒（ADF）检验 107-110
    - 自相关函数（ACF） 123, 124
    - Kwiatkowski-Phillips-Schmidt-Shin（KPSS）检验 111
    - 非平稳数据，转换为平稳数据 112, 113
    - 平稳性，与非平稳性对比 105-107
- 置信区间
    - 关于 165
    - 评估 166
    - t区间 165
    - z区间 165
- 卷积神经网络（CNN）
    - 关于 338
    - 卷积层 339
    - 全连接层 342
    - 池化层 340
- 立方根 121-123
- 累积移动平均（CMA）
    - 关于 202, 212, 213
    - 使用 Python 实现 214

### D

- 数据分析
    - 关于 54-56
    - 优点 55
- 数据分析 56, 57
- 数据清洗与准备
    - 关于 64
    - 重复数据，处理 65
    - 缺失数据，处理 65
- DataFrame
    - 关于 12, 13
    - 构建 13
    - 合并 18
    - 连接 19
    - 连接操作 20
    - 连接操作，使用键选项 20
    - 定义 22
    - 全外连接 23
    - groupby 特性 16
    - iMELT 特性 18
    - 内连接 24
    - 连接 24
    - 左外连接 23
    - 合并 21, 22
    - Pivot 特性 18
    - 重塑 14
    - 右外连接 23
    - 简单连接 23
    - stack 特性 17
    - 转置特性 16
    - unstack 特性 17
- 数据生命周期管理（DLM）
    - 关于 61
    - 可操作信息 63
    - 数据获取 62
    - 数据收集 62
    - 数据摄入 62
    - 数据存储 62
    - 数据转换 62
- 数据准备，Amazon Forecast 服务（AFS）
    - 关于 399
    - 数据质量 405
- 数据修复 63, 64
- 数据集组
    - 关于 400
    - 特征化数据集 402
    - 项目元数据数据集 402
    - 相关时间序列数据集 401
    - 目标时间序列数据集 400
- 数据集更新
    - 全量数据集更新 404
    - 增量数据集更新 404
- 数据转换
    - 关于 78
    - 云表头转换 78, 79
    - 异常值，查找 81, 83
    - 字符串转换 79
- 数据类型转换
    - 关于 30
    - 显式类型转换 30
    - 隐式类型转换 30, 31
    - 在 Python 中 30
- 数据整理 64
- 日期和时间数据
    - 关于 27
    - 格式 28
    - Python datetime 类 27
- 深度学习
    - 关于 313, 314
    - 在时间序列分析中 313
- 描述性统计 150-152
- 双指数平滑（DES）方法 234, 235
- 双指数平滑（DES）模型
    - 使用 Python 实现 241
- 虚拟编码 27
- 虚拟变量 27
- 重复数据
    - 移除 73, 74
- Durbin Watson 统计量（DWS） 276

### E

- 编码 26
- 编码技术
    - 虚拟编码 27
    - 独热编码 26
- 内生 301
- 误差-趋势-季节性（ETS）
    - 关于 246
    - 特征 246, 247
    - 使用 Python 实现 248, 252
    - 类型 248
- Excel
    - 用于实现指数平滑 229-233
    - 用于指数加权移动平均（EWMA） 254, 255
    - 用于三重指数平滑（TES）模型 236-240
- 外生 301
- 显式类型转换 30
- 探索性数据分析（EDA）
    - 关于 89
    - 双变量分析 92
    - 用于时间序列数据 95, 98
    - 单变量分析 89
- 指数线性单元（ELU） 320
- 指数加权移动平均（EWMA）
    - 关于 253
    - 优点 253
    - 使用 Python 实现 256, 258
    - 局限性 254
    - 使用 Excel 254, 255
- 指数移动平均（EMA）
    - 关于 202, 215, 216
    - 使用 Python 实现 216, 218
- 指数平滑
    - 关于 228
    - 优点 228, 229
    - 使用 Excel 实现 229-233
    - 局限性 229
    - 类型 233
- 指数平滑，方法
    - 双指数平滑（DES） 234, 235
    - 单指数平滑（SES） 234
    - 三重指数平滑（TES） 235
- 指数平滑，类型
    - 双指数平滑（DES）模型，使用 Python 实现 241
    - 单指数平滑（SES）模型，使用 Python 实现 241, 242
    - 三重指数平滑（TES）模型，使用 Excel 236-240

### F

- 特征化数据集 402
- 预测指标 176-178
- 格式转换 74
- 分数自回归积分滑动平均模型（FARIMA） 308, 309
- F检验 162
- 全量数据集更新 404
- 全连接层 342

### G

- groupby 特性 16

### H

- 医疗保健预测
    - 关于 139-143
    - 优点 132, 143
    - 范围 131, 132
- 直方图 155
- Holt-Winters 指数平滑 235
- 假设检验
    - 关于 158
    - 方差分析（ANOVA）检验 163, 165
    - F检验 162
    - 单样本T检验 158
    - T检验 158
    - 双样本T检验 159, 160
    - 双样本Z检验 161
    - Z检验 160

### I

- iMELT 特性 18
- 隐式类型转换 30, 31
- 增量数据集更新 404
- 推断统计 156
- 插值 87
- 项目元数据数据集 402

### J

- Jupyter notebook
    - 安装 6-10
- Jupyter Notebook
    - 关于 4
    - 特性 5

### K

- Kwiatkowski-Phillips-Schmidt-Shin（KPSS）检验
    - 关于 111
    - 观察 112

### L

- 最近观测值向前填充（LOCF） 85
- Leaky ReLU 320
- 线性 87
- 线性激活函数 316
- 线性模型 157
- 逻辑模型 158
- 对数变换 120, 121
- 长短期记忆（LSTM） 322

### M

- 最大池化 340
- 缺失数据
    - 填充 71, 72
    - 过滤 68-70
- 移动平均（MA）模型
    - 关于 202
    - 优点 202, 203
    - 实现 203-209
    - 局限性 203

### N

- 朴素预测
    - 概述 178-180
- 神经网络
    - 关于 315
    - 激活函数 315
    - 线性激活函数 316
    - 修正线性单元（ReLU）函数 319, 320
    - sigmoid 函数 317
    - softmax 激活函数 318
    - tanh 函数 319
- 下一观测值向后填充（NOCB） 86
- 非平稳性
    - 特征 106
    - 与平稳性对比 105
- 非平稳数据
    - 转换为平稳数据 112, 113
- 非平稳数据，方法
    - 去趋势，通过差分法 115, 116
    - 去趋势 114
    - 去趋势，通过模型拟合法 117, 118
    - 差分 113
    - 变换 119
- 原假设 159
- 空值
    - 查找 65-68

### NumPy

- 关于 32
- 算术运算 40
- 数组维度 33
- 数组元素，切片 35
- 数组列表，转换 37
- 数组重塑，查找 36
- 数组形状，查找 36
- 数组类型，查找 34
- 条形图绘制 45
- 数据类型对象 35
- 维度 34
- 特性 32
- 连接数组 38
- 线性代数 42
- 折线图绘制 43
- 数学函数 40
- 数组乘法 39
- 范围数组，创建 39
- 正弦波形图绘制 44
- 分割数组 38
- 统计函数 41
- 字符串数组，处理 45, 47
- 元组数组，转换 37

### O

- Omnibus 检验 163
- 独热编码 26
- 异常值
    - 查找 81, 83

### P

- 填充 339
- 偏自相关函数（PACF） 124
- Pandas
    - 分类数据，处理 25
    - DataFrame 12
    - 编码 26
    - 特性 12, 14
    - Series 12
- Pivot 特性 18
- 池化技术
    - 平均池化 341
    - 最大池化 340

### P

- 池求和 340

- 幂变换
    - 关于 119
    - 对数变换 120, 121
    - 平方根 119

- 预测性维护
    - 关于 132
    - 优势 134
    - 范围 132-134

- 预测性维护与异常检测
    - 关于 143-145
    - 优势 146

- 预测性定价 137

- 预测变量 400

- 价格预测
    - 关于 136
    - 优势 131
    - 探索性数据分析与平稳性分析 138, 139
    - 范围 130, 131
    - 类型 136
    - 工作流，创建 137

- 定价预测 137

- p值分析 192-194

- PyCharm 5
    - 功能 5

- Python
    - 功能 3
    - 文件处理方法 51, 52
    - 文件处理技术 49
    - 用于实现自回归积分滑动平均模型 (ARIMA) 220-224
    - 用于实现累积移动平均模型 (CMA) 214
    - 用于实现双指数平滑 (DES) 模型 241
    - 用于实现误差-趋势-季节性 (ETS) 模型 248, 252
    - 用于实现指数加权移动平均模型 (EWMA) 256, 258
    - 用于实现指数移动平均模型 (EMA) 216, 218
    - 用于实现季节性自回归积分滑动平均模型 (SARIMA) 304, 306
    - 用于实现简单移动平均模型 (SMA) 211, 212
    - 用于实现单指数平滑 (SES) 模型 241
    - 用于实现向量自回归 (VAR) 模型 263
    - 用于实现带外生回归变量的向量自回归滑动平均模型 (VARMAX) 281-303
    - 用于自回归 (AR) 模型 195-198

- Python datetime 类 27

- Python 集成开发环境 (IDE)
    - 关于 4
    - Jupyter Notebook 4
    - PyCharm 5
    - 科学 Python 开发环境 (Spyder) 5

- Python 库
    - 关于 11
    - 数据类型转换 30
    - 日期和时间数据 27
    - Pandas 11
- Python 编程语言 2
- Python 统计库 47, 48

### Q

- 定量分析 165

### R

- 修正线性单元 (ReLU) 函数
    - 关于 319, 320
    - 指数线性单元 (ELU) 320
    - 带泄漏的 ReLU 320
- 循环神经网络 (RNN)
    - 关于 352, 353
    - 多对多 353
    - 多对一 353
    - 一对多 353
    - 一对一 353
- 回归分析 157
- 相关时间序列数据集 401
- 滚动统计 86

### S

- 科学 Python 开发环境 (Spyder)
    - 关于 5
    - 功能 5
- 脚本语言 57
- 季节性自回归积分滑动平均模型 (SARIMA)
    - 关于 304
    - 使用 Python 实现 304, 306
- 季节性差分 113
- 季节性 104
- 自适应滤波方法 140
- 序列相关 185
- 序列
    - 关于 12, 13
    - 构建 13
- Sigmoid 函数 317
- 简单移动平均模型 (SMA)
    - 关于 202, 210
    - 使用 Python 实现 211, 212
- 单指数平滑 (SES) 方法 234
- 单指数平滑 (SES) 模型
    - 使用 Python 实现 241, 242
- Softmax 激活函数 318
- 固态设备 (SSD) 369
- 样条 87
- 堆叠特征 17
- 平稳性
    - 关于 103
    - 特征 106
    - 严平稳 104
    - 与非平稳性对比 105
    - 宽平稳 104
- 统计分析
    - 关于 150
    - 箱线图 154
    - 集中趋势度量 152
    - 置信区间 165
    - 描述性统计 150-152
    - 直方图 155
    - 假设检验 158
    - 推断统计 156
    - 线性模型 157
    - 回归分析 157
    - 变异性度量 153
- 时间序列分析与预测 (TSA&F) 的统计模型
    - 关于 184
    - 自回归 (AR) 模型 185
- 字符串转换 79
- 池求和 340

### T

- Tanh 函数 319
- 目标时间序列数据集 400
- 时间 88
- 时间序列分析
    - 示例 59
- 时间序列分析与预测 (TSA&F)
    - 关于 128
    - 优势 128
    - 挑战 134, 135
    - 类型 129
- 时间序列分析与预测 (TSA&F)，案例研究
    - 关于 135
    - 医疗保健预测 139-142
    - 预测性维护与异常检测 143-145
    - 价格预测 136
- 时间序列分析 (TSA) 101, 149, 150
- 时间序列数据
    - 关于 57, 58, 95, 102, 103
    - 条形图 97
    - 箱线图 96
    - 特征 103
    - 组成部分 103, 105
    - 处理 83-85
    - 散点图 96
    - 小提琴图 97
- 时间序列数据管理 59-61
- 时间序列数据准备 54
- 时间序列模型
    - 概述 183
- 时间序列形状 166, 167
- t区间 165
- 变换
    - 立方根 121-123
    - 幂变换 119
- 转置特征 16
- 趋势
    - 长期趋势 104
    - 季节性趋势 104
- 三指数平滑 (TES) 方法 235
- 三指数平滑 (TES) 模型
    - 使用 Excel 实现 236-240
- 时间序列分析与预测 (TSA&F) 变换
    - 关于 167
    - Box-Cox 变换 172, 176
    - 立方根 170, 171
    - 对数变换 169, 170
    - 幂变换 168
    - 平方根 168
- 双样本 Z 检验 161

### U

- 统一格式
    - 处理 74-77
- 单变量分析
    - 关于 89
    - 箱线图 91
    - 直方图 90
    - 折线图 90
    - 散点图 91
    - 小提琴图 92
- 解堆叠特征 17

### V

- 变异性度量 153
- 带外生回归变量的向量自回归滑动平均模型 (VARMAX)
    - 关于 280, 301
    - 优势 281
    - 从 AR 和 MA 方程数学推导 281
    - 使用 Python 实现 281-303
    - 局限性 281
    - 变换过程，求逆 294, 297, 300
- 向量自回归 (VAR) 模型
    - 关于 261
    - 优势 263
    - 从 AR 方程数学推导 262, 263
    - 使用 Python 实现 263
    - 局限性 263
- 向量自回归 (VAR) 模型，实现
    - ADF 检验，重新运行 271, 272
    - 数据平稳性检验，使用 ADF 267
    - 预测，构建 277
    - 模型评估 279
    - 最优阶数选择过程 274, 275
    - 残差序列相关性 (ScoR) 分析 276
    - 时间序列数据分析 264-266
    - 训练-测试集划分 270
    - 应用 VAR 算法 273

### W

- 宽平稳 (WSS) 104

### Z

- z区间 165