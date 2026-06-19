

Joseph Awange
Béla Paláncz
Lajos Völgyesi

# 混合成像与可视化

运用 *Mathematica* 与 *Python* 实现机器学习

第二版

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_0_0.png)

Springer

Joseph Awange • Béla Paláncz
Lajos Völgyesi

# 混合成像与可视化

运用 *Mathematica* 与 *Python* 实现机器学习

第二版

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_2_0.png)

Joseph Awange
土地测量与地理信息学系
香港理工大学
香港特别行政区

Béla Paláncz
大地测量与测量系
土木工程学院
布达佩斯技术与经济大学
布达佩斯，匈牙利

Lajos Völgyesi
大地测量与测量系
土木工程学院
布达佩斯技术与经济大学
布达佩斯，匈牙利

ISBN 978-3-031-72816-7      ISBN 978-3-031-72817-4 (电子书)
https://doi.org/10.1007/978-3-031-72817-4

© 编者（如适用）与作者，根据与 Springer Nature Switzerland AG 签订的独家许可协议，2020, 2025

本作品受版权保护。所有权利均由出版商独家且完全授权，无论涉及材料的全部或部分，特别是翻译权、转载权、插图重用权、朗诵权、广播权、以缩微胶片或任何其他物理方式复制的权利，以及信息存储与检索、电子改编、计算机软件，或以目前已知或未来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的担保。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本 Springer 印记由注册公司 Springer Nature Switzerland AG 出版
注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

如果处置本产品，请回收纸张。

# 第一版前言

计算机视觉是人工智能的一个子领域，它使得理解数字图像（如照片）的内容成为可能。目前，机器学习在应对计算机视觉相关任务带来的挑战方面取得了令人瞩目的进展，有望带来进一步的显著突破。

谈及计算机视觉，通常会出现两类书籍：（i）由专家（通常是学者）撰写的、面向学生和从业者的参考型教科书；以及（ii）由专家（通常是开发人员和工程师）撰写的、面向从业者的编程导向书籍（即实践手册）。前者主要关注通用方法和理论（数学），而不关注问题的实际考量和方法的应用（代码）；后者则主要关注技术和解决实际问题的考量，重点在于代码示例和标准库。

尽管基于编程的书籍会简要介绍相关理论（数学）的技术，但它们可能不适合作为主要参考书。在这方面，机器学习专家 Jason Brownlee 博士（他通过实践教程教导开发者如何从现代机器学习方法中获得结果）推荐了 Richard Szeliski（2010；《计算机视觉：算法与应用》）的著作，因为它提供了简短、专注且可读的计算机视觉入门，包含相关理论，且不会过于深奥。对于程序员，他建议 Jan Erik Solem（2012；《用Python编程计算机视觉》），因为它专注于使用标准（或足够接近）的 Python 库进行实际的计算机视觉技术。对于那些想亲自动手实践计算机视觉的人来说，这是一个极好的起点。

因此，我们的贡献旨在成为这两类书籍之间的桥梁。一方面，它像一本程序员的书籍，通过大量示例展示了许多不同的技术，并对不同方法背后的数学原理进行了详细讨论。算法的代码以 *Python* 和 *Mathematica* 两种形式给出。此外，由于最新版本的 *Mathematica* 11 集成了 *Python*，大多数代码被融合为混合代码。*Mathematica* 是一个功能极其强大的平台，拥有有趣且令人愉悦的语言，但价格昂贵且闭源。*Python* 是一种便捷、强大的语言，拥有开发者社区的大量支持。自这两种语言诞生以来，人们就一直试图将它们结合起来，以便利用两种语言的集成优势。

本书分为五章。第一章处理视觉对象的降维技术，除了标准方法外，还包括独立成分分析、自编码和分形压缩。第二章讨论分类方法，包括支持向量分类。第三章展示了不同的聚类技术，如层次聚类、基于密度的带噪声应用空间聚类和谱聚类。第四章介绍了不同的回归技术，其中也讨论了不同的稳健回归模型，如期望最大化、RANSAC 和符号回归。最后一章深入探讨了神经网络在计算机视觉中的应用。除了标准的网络类型，还讨论了深度学习和卷积网络。在每一章的末尾，从不同的实际角度对所考虑的方法进行了比较和评估。

# 第二版前言

《混合成像与可视化》第二版增加了四个新主题：Fisher判别法，这是一种线性判别方法，可以提供对象的最优分离（第2.6节）；以及将时间序列转换为图像，从而使得利用卷积神经网络有效分类时间序列成为可能（第3.6节）。优化超参数是机器学习中的一项重要任务，通常使用随机全局方法。其中，介绍了新颖的黑洞算法，并将其与其他更常用的方法进行了比较（第6章）；还介绍了ChatGPT，这是一种在过去两年非常流行的新型生成式人工智能技术，并展示了其能力（第7章）。

第2.6节介绍的Fisher判别法可用作监督学习分类器。给定带标签的数据，分类器可以找到一组权重来绘制决策边界，从而对数据进行分类。Fisher线性判别试图找到一个向量，以最大化投影数据类别之间的分离度，类似于支持向量机（SVM）方法。在现实世界中，线性判别通常不够复杂，无法有效分离数据集。为了处理非线性分离，应使用不同核函数的Fisher判别法。本节给出了不同的示例来演示此技术。

第3.6节讨论的将时间序列转换为图像的方法，在时间序列的分类和聚类中都很有用，因为卷积神经网络（CNN）可以非常有效地处理图像。本节介绍了格拉姆角场方法，并通过一个简单示例进行了演示。第6章介绍的超参数优化对于高效使用机器学习（ML）算法非常重要，尽管它需要大量的计算负荷。问题源于两个方面：（a）基本算法需要重复多次；（b）在大多数情况下，存在多个局部最优解，因此应采用全局优化方法。通过图像分类问题的案例，展示了不同全局优化技术的效率。

最后，第7章介绍了当今最热门的AI话题——ChatGPT，讨论并展示了其原理和应用领域。或许最令人困惑的问题是如何利用它来编写计算机代码并获取其详细含义的解释。然而，人们应当记住，一个人在计算机编程方面的经验越丰富，越能清晰地定义所需代码的特性，ChatGPT生成的结果就越有效。

作者：

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_7_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_7_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_7_2.png)

**Joseph L. Awange**
香港理工大学
香港

**Béla Paláncz**
布达佩斯技术与经济大学
匈牙利

**Lajos Völgyesi**
布达佩斯技术与经济大学
匈牙利

布达佩斯 – 香港
2025年3月

# 致谢（第一版）

本研究部分由国家研究、发展与创新办公室（NKFIH）资助，项目编号为124286。第一作者还要衷心感谢*Heck教授*和*Hansjörg Kutterer教授*（德国卡尔斯鲁厄理工学院（KIT））在其洪堡研究奖学金期间（2019年7月至9月）提供的接待，感谢*Y. Fukuda教授*（日本京都大学）在其日本学术振兴会（JSPS）奖学金期间（2019年10月至12月）提供的接待，以及感谢肯尼亚马塞诺大学的*H. Othieno教授*在其访问期间（2019年12月至2020年1月）提供的接待。本书的部分内容是在这些访问期间撰写的。他还要感谢*I. Fitzsimons教授*（澳大利亚科廷大学地球与行星科学学院院长）的支持和激励，使本版得以准备完成。他还要感谢洪堡基金会的支持，使他得以在KIT停留，以及JSPS的支持，使他得以在京都大学停留。他对所有人说，“ahsante sana”（斯瓦希里语，意为非常感谢）。特别感谢*Cecilia Xia博士*在本书准备过程中提供的帮助，尤其是在*Python*代码方面。

作者高度赞赏并衷心感谢Wolfram Research的*Daniel Lichtblau博士*在阅读本书草稿并提供宝贵意见和建议方面所付出的时间和努力。

谨以此书纪念*Béla Paláncz教授*。本书是对这位杰出数学家的谦卑致敬，他在本第二版完成前几个月不幸辞世。我们深切怀念他。Joseph L. Awange（香港理工大学；香港）和*Lajos Völgyesi*（布达佩斯技术与经济大学；匈牙利），2025年3月。

# 目录

- 引言 ........................................................................................................ xvii
- 1 降维 ............................................................................................ 1
    - 1.1 主成分分析 ........................................................................ 1
        - 1.1.1 主成分 ............................................................................ 2
        - 1.1.2 奇异值分解 .............................................................. 5
        - 1.1.3 Karhunen-Loeve分解 .......................................................... 5
        - 1.1.4 PCA与总体最小二乘 ................................................................. 6
        - 1.1.5 图像压缩 .............................................................................. 8
        - 1.1.6 彩色图像压缩 ................................................................... 12
        - 1.1.7 Python中的图像压缩 .............................................................. 13
    - 1.2 独立成分分析 ................................................................... 15
        - 1.2.1 独立成分分析 ....................................................... 16
        - 1.2.2 通过ICA进行图像压缩 .................................................................. 17
    - 1.3 离散傅里叶变换 ............................................................................. 21
        - 1.3.1 通过DFT进行数据压缩 ................................................................... 22
        - 1.3.2 DFT图像压缩 ..................................................................... 25
    - 1.4 离散小波变换 ........................................................................... 28
        - 1.4.1 离散小波变换的概念 .............................................. 29
        - 1.4.2 二维离散小波变换 ........................................................... 33
        - 1.4.3 DWT图像压缩 ................................................................... 36
    - 1.5 径向基函数 ..................................................................................... 38
        - 1.5.1 RBF近似 ............................................................................. 39
        - 1.5.2 RBF图像压缩 ..................................................................... 42
    - 1.6 自编码 .................................................................................................. 46
        - 1.6.1 自编码的概念 ..................................................................... 46
        - 1.6.2 简单示例 .................................................................................... 50
        - 1.6.3 图像压缩 .......................................................................... 51
    - 1.7 分形压缩 ....................................................................................... 55
        - 1.7.1 分形压缩的概念 55
        - 1.7.2 示例说明 56
        - 1.7.3 使用Python进行图像压缩 61
        - 1.7.4 加速分形码本计算 66
    - 1.8 降维方法比较 72
        - 1.8.1 图像质量度量 72
        - 1.8.2 比较不同图像 73
        - 1.8.3 曼陀罗图像压缩 73
- 参考文献 77

## 2 分类 79

- 2.1 K近邻分类 79
    - 2.1.1 小型数据集 80
    - 2.1.2 空地与住宅用地 87
- 2.2 逻辑回归 92
    - 2.2.1 鸢尾花数据集 93
    - 2.2.2 数字识别 97
- 2.3 基于树的模型 102
    - 2.3.1 今天打网球吗？ 102
    - 2.3.2 雪人与骰子 108
- 2.4 支持向量分类 113
    - 2.4.1 间隔最大化 117
    - 2.4.2 特征空间映射 120
    - 2.4.3 学习棋盘格 124
- 2.5 朴素贝叶斯分类器 127
    - 2.5.1 今天打网球吗？ 128
    - 2.5.2 斑马、大猩猩、马和企鹅 131
- 2.6 Fisher判别分析 134
    - 2.6.1 线性Fisher判别 135
    - 2.6.2 带核的Fisher判别 137
    - 2.6.3 使用多项式核 138
    - 2.6.4 在R³中使用核 142
- 2.7 分类方法比较 144
- 参考文献 150

## 3 聚类 151

- 3.4.1 非线性数据集Moons 182
- 3.4.2 图像着色 186
- 3.5 聚类方法比较 187
    - 3.5.1 聚类分析质量度量 187
    - 3.5.2 最优聚类数 188
    - 3.5.3 鹦鹉图像分割 193
- 3.6 将时间序列转换为图像 198
    - 3.6.1 格拉姆角场 198
    - 3.6.2 数值示例 199
    - 3.6.3 比较两个时间序列 200
- 参考文献 202

# 4 回归

- 4.1 K近邻回归 206
    - 4.1.1 分析KNeighbors回归器 206
    - 4.1.2 曲面重建 213
- 4.2 线性回归模型 217
    - 4.2.1 小型数据集 218
    - 4.2.2 普通最小二乘（OLS）的推广 222
    - 4.2.3 岭回归 225
    - 4.2.4 Lasso回归 429
    - 4.2.5 弹性网络回归 233
    - 4.2.6 图像拼接 235
- 4.3 非线性回归模型 239
    - 4.3.1 多项式回归 240
    - 4.3.2 支持向量回归（SVR） 243
    - 4.3.3 土星环边界 249
- 4.4 稳健回归模型 253
    - 4.4.1 局部回归（loess） 254
    - 4.4.2 期望最大化 261
    - 4.4.3 最大似然估计 271
    - 4.4.4 用于线性模型的RANSAC 276
    - 4.4.5 将激光雷达点云拟合到斜坡 280
- 4.5 符号回归模型 284
    - 4.5.1 单变量模型 285
    - 4.5.2 曲面拟合 289
- 4.6 回归方法比较 295
- 参考文献 300

# 5 神经网络

- 5.1 单层感知机 301
    - 5.1.1 单层感知机分类器 302
- 5.2 多层感知机 308
    - 5.2.1 多层感知机分类器 309
    - 5.2.2 多层感知机回归器 313
- 5.3 Hopfield网络 317

## 5.3.1 数字恢复

318

### 5.3.2 退化图像的重建

328

## 5.4 无监督网络

333

### 5.4.1 示例说明

335

### 5.4.2 鸢尾花数据集

338

### 5.4.3 泰森多边形网格

342

### 5.4.4 稳健回归

346

### 5.4.5 Kohonen 映射

349

### 5.4.6 将球体拟合到点云数据

352

## 5.5 循环网络

354

### 5.5.1 序列到序列

357

### 5.5.2 时间序列预测

359

### 5.5.3 一个简单的光学字符识别

366

## 5.6 深度神经网络

372

### 5.6.1 Dropout

372

### 5.6.2 ReLU

374

### 5.6.3 Softmax 层

375

### 5.6.4 交叉熵损失

376

### 5.6.5 随机梯度下降

377

### 5.6.6 批处理

377

### 5.6.7 小批量

378

### 5.6.8 GPU

378

### 5.6.9 双螺旋分类

378

## 5.7 卷积神经网络

383

### 5.7.1 计算机视觉中的问题

383

### 5.7.2 通过自编码器进行特征提取

384

### 5.7.3 感受野

387

### 5.7.4 图像卷积

389

### 5.7.5 空间池化

392

### 5.7.6 通过 CNN 进行特征提取

394

### 5.7.7 图像分类

395

### 5.7.8 图像聚类

400

### 5.7.9 目标定位与识别

402

### 5.7.10 猫还是狗？

408

## 5.8 神经网络比较

412

参考文献

420

# 6 超参数优化

421

## 6.1 数据

421

## 6.2 分类模型

423

## 6.3 分类质量

425

## 6.4 超参数优化

425

## 6.5 优化方法

428

### 6.5.1 模拟退火

428

### 6.5.2 差分进化

428

### 6.5.3 随机搜索

429

### 6.5.4 黑洞算法

430

参考文献

434

# 7 ChatGPT

435

## 7.1 生成式人工智能

435

## 7.2 训练

438

## 7.3 Transformer

439

## 7.4 模型统计

440

## 7.5 惊人且有趣的例子

441

### 7.5.1 诗歌

442

### 7.5.2 笑话

444

### 7.5.3 谜语

444

### 7.5.4 计算机代码

444

### 7.5.5 视觉

447

## 7.6 展望与最终评述

449

参考文献

450

# 引言

# 1 计算机视觉与机器学习

计算机视觉（也称为机器视觉；Jain 等人，1995）是一个多学科领域，广义上是人工智能和机器学习的一个子领域，其目标之一是从图像中提取有用信息。因此，计算机视觉的一个基本问题是尝试通过使用专门的方法和通用学习算法（例如，Hartley 和 Zisserman，2003；见图 1），从给定的一组图像中理解，即“看到”现实世界的结构。其应用在 Jähne 和 Haußecker（2000）中有详细记载，例如在人体运动捕捉（Moeslund 和 Granum，2001）中得到应用。随着大量无人机（UAV）或无人机（见 Awange，2018；Awange 和 Kiema，2019）的出现，计算机视觉凭借其智能能力（Al-Kaff 等人，2018）在无人机领域确立了其权威地位。关于计算机视觉的出版物比比皆是，例如关于图像处理算法（例如，Parker，2011；Al-Kaff 等人，2018）、计算机视觉中的模式识别/语言（例如，Chen，2015）、特征提取（Nixon 和 Aguado，2012）等。

另一方面，*机器学习*（ML）是计算机利用统计技术从给定数据中学习特定且复杂的任务，这些数据被区分为已学习和已定义的类别（Anantrasirichai 等人，2018，2019）。它们已被广泛应用于例如滑坡研究（Yilmaz，2010）、植被（Brown 等人，2008）、地震（Adeli 和 Panakkat，2009）、地表分类（Li 等人，2014）以及火山形变分类（Anantrasirichai 等人，2018，2019）。Lary 等人（2016）对其应用进行了很好的阐述。

传统上，计算机视觉的贡献主要分为两类：*基于教科书的*，侧重于[方法和理论](https://example.com)而非实用性；以及*基于编程的*，侧重于解决问题的技术和实用性。几乎没有一本书试图将两者结合起来；即一方面是方法/理论，另一方面是技术/实用性（即代码）。本书试图通过将计算机视觉视为一个机器学习问题（图 1），并忽略我们所知的关于图像创建的一切来填补这一缺失的空白。例如，它没有利用我们对透视投影的理解。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_16_0.png)

**图 1** 计算机视觉、人工智能与机器学习之间的关系

通常，图像处理链包含五个不同的任务：预处理、数据缩减、分割、目标识别和图像理解。优化技术作为一组辅助工具，可用于图像处理链的所有步骤，见图 2。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_16_1.png)

**图 2** 包含五个不同任务的图像处理链

许多流行的计算机视觉应用都涉及尝试识别照片中的事物；例如：

- 1. 目标分类：这张照片中有什么大类别的物体？
- 2. 目标识别：这张照片中是给定物体的哪种类型？
- 3. 目标验证：照片中是否有该物体？
- 4. 目标检测：照片中的物体在哪里？
- 5. 目标关键点检测：照片中物体的关键点是什么？
- 6. 目标分割：图像中哪些像素属于该物体？以及
- 7. 目标识别：这张照片中有什么物体，它们在哪里？

让我们考虑一些应用机器学习技术解决这些计算机视觉问题的例子。

# 示例 1（分割作为聚类）

分割是将图像划分为相对于某个标准具有一致性的区域的任何操作。一个例子是分离不同的纹理。下面是一张突出显示细菌的图像（图 3）。现在，我们希望移除背景，以便获得关于细菌大小和形状的清晰信息（图 4）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_17_0.png)

图 3 原始图像

```
RemoveBackground[img, {"Foreground", "Uniform"}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_17_1.png)

图 4 移除背景后的细菌图像

# 示例 2（目标识别作为分类）

目标检测和识别确定图像中特定目标的位置，可能还包括其方向和尺度，并对其进行分类。在下面的图像中，我们可以获取图像目标（汽车）的类型信息（图 5）以及可能的子类概率。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_18_0.png)

图 5 原始图像

```
⇒ data=ImageIdentify[img, car(WORD), 10, "Probability"]
⇐ <|convertible → 0.725076,saloon → 0.150854,coupe → 0.0760313,
    station wagon → 0.0414005,hatchback → 0.00342106,
    limousine → 0.00153371,automobile → 1.|>
```

# 示例 3（图像理解作为关键点检测）

图像的关键点可以表征图像的主要特征位置。此信息可用于进一步的图像处理操作，如图像变换、分类和聚类。考虑下面图 6 中的图像。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_18_1.png)

图 6 大教堂的原始图像

让我们找出图像的前 30 个最重要的关键点（图 7）。

```
⇒ HighlightImage[img, ImageKeypoints[img, "MaxFeatures" → 30]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_18_2.png)

图 7 前 30 个最重要的关键点

## 2 Python 与 Mathematica

在本书中，我们采用 *Python*（例如，参见 Lutz 2001；Oliphant 2007）和 *Mathematica*（例如，Maeder 1991）以及它们的混合使用，因为 *Python* 代码可以直接从 *Mathematica* 中运行。因此，有必要对它们进行简要讨论。本节将专门介绍这两种语言。

*Python* 无疑是目前数据科学项目中最流行的语言，而 *Wolfram 语言* 在这方面则相对小众。因此，与 *Mathematica* 相比，*Python* 可能为读者所熟知。鉴于 *Wolfram 语言*（广泛应用于学术界，尤其是物理学、数学和金融分析）已有超过 30 年的历史，它实际上比 *R* 和 *Python* 都要古老。

*Wolfram 语言* 的总体原则是每个函数都非常高级，并尽可能实现自动化。例如，`Classify[]` 函数会自动为用户选择方法。不过，用户也可以手动设置，例如 `Method → "RandomForest"`。*Mathematica* 中使用的神经网络函数以 MxNet 作为后端，其使用方式类似于 *Python* 中的 *Keras*，尽管界面更美观。总的来说，*Wolfram* 中的*机器学习*（ML）函数给人一种黑箱的感觉，尽管也存在一些更底层的函数。因此，不应盲目相信 `Predict` 和 `Classify` 函数提供的自动解决方案就是最优解。它们通常远非如此，充其量只是提供了一个可以依赖的基线解决方案。然后，人们总是可以使用更底层的函数，用 *Wolfram* 或 *Python* 构建自己的定制化 ML 解决方案。不过，*Mathematica* 的这项能力在 2019 年发布的最新版本中已得到显著提升。

*Mathematica* 拥有非常好的文档系统，涵盖了所有内置函数。此外，文档本身以笔记本形式呈现，因此用户可以直接在文档中快速尝试某些操作。*Mathematica* 的文档确实很好，但 *Python* 拥有更大的社区和更广泛的支持网络，因此很可能找到给定问题的答案。此外，人们还可以通过 *Kaggle* 等网站学到很多东西。相比之下，*Wolfram Mathematica* 社区较小，因此更难找到相关信息，尽管 stack exchange 上的 *Mathematica* 社区（https://mathematica.stackexchange.com）确实很有帮助。

那么，让我们来谈谈房间里的大象：价格。*Mathematica* 不是免费的，实际上相当昂贵。由于 *Mathematica* 从一开始就包含所有函数，因此无需像 *Matlab* 那样购买额外的“工具箱”。现在，我们按不分先后的顺序列出两种语言的一些要点。

## Wolfram Mathematica

- 自然语言解释
- 模式匹配功能强大且突出，例如在函数声明中
- 交互式且非常好的文档
- 一致性
- 符号化，可以将任何内容传递给函数（有很多优点，但也使得调试更困难）
- 更高级的笔记本
- 无需虚拟环境和依赖项
- 在所有操作系统上运行方式相同
- 大多数情况下只有一种明显的方法来完成任务，例如绘图
- 动态和操作函数以实现更多交互性
- 内置知识
- 索引从 1 开始
- 即时 API（尽管仅在 *Wolfram Cloud* 或自己的 *Wolfram Enterprise Cloud* 中）
- 难以找到工作 / 难以招聘到懂 *Wolfram* 的人

## Python

- “总有相应的包可用”
- 更接近最新技术
- 代码更易于阅读和维护
- 调试信息通常更有帮助
- 免费
- 通过 *Kaggle* 学习
- 部署训练好的模型有多种可能性
- 大量在线课程、播客和其他资源
- 使用 google-colab 或 *Kaggle* 在没有本地 GPU 的情况下学习 ML
- pandas 比 *Mathematica* 中的“Dataset”更易于使用
- 社区更大，因此更容易获得支持。

学习另一种语言通常有益于一个人对编程的整体理解。因此，学习 *Wolfram* 可能是一个不错的补充。我们使用 *Wolfram* 语言进行想法的快速原型设计，并且经常利用 *Wolfram* 语言的内置知识提出有趣的数据组合或特征工程。此外，快速的 `Manipulate` 很有趣，并且可以极大地帮助更好地理解问题和数据。

在 *Mathematica* 中，只需一行代码，就可以将我们的模型部署为应用程序编程接口（API）或 Web 应用程序，尽管仅限于 *Wolfram* 基础设施，这可能不适合自己的基础设施或策略。此外，高级函数 `Classify` 和 `Predict` 过于黑箱化，甚至标准的 scikit learn 算法性能都优于它们。

总的来说，我们希望这两种语言能够相互启发，因为 *jupyter notebook* 肯定受到了 *Mathematica* 的启发。另一方面，如果 *Wolfram* 继续试图独自完成所有事情并将用户锁定在其基础设施中，它的未来将会很艰难。因此，结合这两种语言在未来将越来越富有成效。更多详情请参见：*Wolfram Language (Mathematica) vs. Python for Data Science Projects, 2019, ATSEDA AB* (https://atseda.com/en/blog/2019/02/12/mathematica - and - python)

## 引言部分的参考文献

Adeli H, Panakkat A (2009) A probabilistic neural network for earthquake magnitude prediction. Neural Netw 22(7):1018–1024. https://doi.org/10.1016/j.neunet.2009.05.003
Al-Kaff A, Martín D, García F, de la Escalera A, Armingol JM (2018) Survey of computer vision algorithms and applications for unmanned aerial vehicles. Expert Syst Appl 92:447–463. https://doi.org/10.1016/j.eswa.2017.09.033
Antrasirichai N, Biggs J, Albino F, Hill P, Bull D (2018) Application of machine learning to classification of volcanic deformation in routinely generated insar data. J Geophys Res Solid Earth 123(8):6592–6606. https://doi.org/10.1029/2018JB015911
Antrasirichai N, Biggs J, Albino F, Bull D (2019) A deep learning approach to detecting volcano deformation from satellite imagery using synthetic datasets. Remote Sens Environ 230. https://doi.org/10.1016/j.rse.2019.04.032
Awange JL (2018) GNSS Environmental sensing. Revolutionizing environmental monitoring. Springer, Heidelberg
Awange JL and Kiema JBK (2019) Environmental geoinformatics. Extreme hydro-climatic and food security challenges: exploiting the big data. Springer, Heidelberg.
Brown M, Lary D, Vrieling A, Stathakis D, Mussa H (2008) Neural networks as a tool for constructing continuous ndvi time series from AVHRR and MODIS. Int J Remote Sens 29(24):7141–7158. https://doi.org/10.1080/01431160802238435
Hartley R, Zisserman A (2003) Multiple view geometry in computer vision, 2nd edn. Cambridge University Press, Cambridge, UK
Jähne B, Haußecker H (2000) Computer vision and applications. A guide for students and practitioners. Academic Press, Elsevier, London
Jain R, Kasturi R, Schunck BG (1995) Machine vision. McGraw-Hill, London
Lary DJ, Alavi AH, Gandomi AH, Walker AL (2016), Machine learning in geosciences and remote sensing. Geosci Front 7(1):3–10. https://doi.org/10.1016/j.gsf2015.07.003, special Issue: Progress of Machine learning in Geosciences
Li C, Wang J, Wang L, Hu L, Gong P (2014) Comparison of classification algorithms and training sample sizes in urban land classification with landsat thematic mapper imagery. Remote Sens 6(2):964–983. https://doi.org/10.3390/rs6020964
Lutz M (2001) Programming Python, 2nd edn. O’Reilly, Newton, MA
Maeder RE (1991) Programming in Mathematica, 2nd edn. Addison-Wesley Longman, Boston, MA
Moeslund TB, Granum E (2001) A survey of computer vision-based human motion capture. Comput Vis Image Understand 81:231–268. https://doi.org/10.1006/cviu.2000.0897
Nixon M, Aguado A (2012) Feature extraction and image processing for computer vision, 3rd edn. Academic Press, Elsevier, London
Oliphant TE (2007) Python for scientific computing. Comput Sci Eng 9(3): 10–20. https://doi.org/10.1109/MCSE2007.58
Parker JR (2011) Algorithms for image processing and computer vision, 2nd edn. Wiley, Indianapolis, IN
Yilmaz I. (2010) Comparison of landslide susceptibility mapping methodologies for Koyulhisar, Turkey: conditional probability, logistic regression, artificial neural networks, and support vector machine. Environ Earth Sci 61(4) 821–836. https://doi.org/10.1007/s12665-009-0394-9

## 第一章
### 降维

本章我们将讨论一些重要的有损数据缩减方法，这些方法在机器学习以及数字图像处理和可视化中都非常重要。

降维是一种使用更少的特征（即维度）来表示给定数据集的方法，同时仍然能捕捉原始数据有意义的特性。这相当于移除不相关或冗余的特征，或者仅仅是噪声数据，以创建一个具有更少变量的模型。降维涵盖了预处理过程中使用的一系列特征选择和数据压缩方法。虽然降维方法在操作上有所不同，但它们都通过变量提取或组合，将高维空间转换为低维空间。

高维数据集给机器学习算法带来了一些实际问题，例如计算时间增加、大数据存储空间需求等。但最大的问题可能是预测模型的准确性下降。在高维数据集上训练的统计和机器学习模型通常泛化能力较差。

所有这些技术都分别通过 Python 和 Mathematica 代码进行了演示。

## 1.1 主成分分析

#### 基本理论

主成分分析（PCA）是一种众所周知且广泛使用的技术，适用于各种应用，如降维、数据压缩、特征提取和可视化（Preisendorfer 1988）。其基本思想是将数据集从许多相关坐标投影到更少的不相关坐标（称为主成分）上，同时仍然保留数据中存在的大部分变异性（Baeriswyl and Rebertez 1997; Haroon and Rasul 2009）。另一方面，它通过将复杂的相互关系简化为两个或多个新变量，允许进行适当的检验（例如，Stathis and Myronidis 2009; Awange et al. 2019）。PCA 已广泛应用于许多领域，例如气候和水储量变化研究（Jolliffe and Cadima 2016; Hu et al. 2017; Anyah et al. 2018; Awange et al. 2016）、水文气象学（Awange et al. 2014），甚至在教学研究中（Awange et al. 2017）。PCA 存在多种变体，例如旋转 PCA（RPCA；Agutu et al. 2017, 2019）。PCA、其变体以及其更高版本“独立成分分析（ICA）”的详细内容在 Forootan (2016) 中有充分介绍，特别是在图像压缩方面，Martín-Clemente and Hornillo-Mellado (2006) 有专门论述。下文将介绍其原理及其在数据压缩中的应用。

### 1.1.1 主成分

主成分分析是一种统计过程，它将可能具有相关变量的数据转换为一组线性不相关的变量（例如，Widman and Schär 1997）。

我们寻求矩阵 $X$ 的列的线性组合，形式为

$$\sum_{j=1}^{p} a_j x_j = X a$$

具有最大方差，

$$\text{Var}(X a) = a^T S a$$

其中 $S$ 是与由 $X$ 的行向量组成的数据集相关的*协方差矩阵*。为了使此问题有明确的解，必须施加一个额外的限制，最常见的限制是使用单位范数向量，即要求 $a^T a = 1$。该问题等价于寻找 $S$ 的*特征向量*。让我们考虑一个大小为两行的 $X$ 矩阵，

```
$\Rightarrow$ X=N[{{1, 2}, {2, 3}, {4, 10}}];X//MatrixForm
$\Leftarrow$ $\begin{pmatrix} 1. & 2. \\ 2. & 3. \\ 4. & 10. \end{pmatrix}$
```

首先，我们定义一个函数，用于标准化列向量（零均值，单位方差）。

```
std[data_] := Module[{datatr = Transpose[data]}, Transpose[N[Table[Standardize[datatr[[i]]], {i, 1, Length[datatr]}]]]];
```

应用此函数，我们得到具有单位方差的中心化列向量

```
Xstd=std[X];Xstd//MatrixForm
```

```
(-0.872872  -0.688247)
(-0.218218  -0.458831)
( 1.091089   1.147079)
```

图 1.1 表明，在行向量的二维表示中，两个坐标都显著参与，

```
MatrixPlot[Xstd]//Binarize
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_24_0.png)

我们计算协方差矩阵（n 是行向量的数量）

```
n=3;
```

```
S=(Xstd//Transpose).Xstd/(n-1);MatrixForm[S]
```

```
( 1.       0.976221)
( 0.976221 1.      )
```

协方差矩阵显示了二维空间中不同坐标之间的强相关性。

或者，我们可以使用内置函数

```
Covariance[Xstd]
```

```
{{1.,0.976221},{0.976221,1.}}
```

协方差矩阵的特征值，

```
Eigenvalues[S]
```

```
{1.97622,0.023779}
```

特征值差异很大。特征向量是

```
Eigenvectors[S]
```

```
{{-0.707107,-0.707107},{0.707107,-0.707107}}
```

那么 $X$ 矩阵的*主成分*是

```
$\Rightarrow$ pc=Xstd.Eigenvectors[S];pc//MatrixForm
$\Leftarrow$ \begin{pmatrix} 0.130549 & 1.103878 \\ -0.170139 & 0.478746 \\ 0.039590 & -1.582624 \end{pmatrix}
```

这意味着主成分是 $X$ 在由特征向量定义的空间中的投影。图 1.2 显示了第二个坐标的主导地位

```
$\Rightarrow$ MatrixPlot[pc]//Binarize
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_25_0.png)

图 1.2 $X$ 投影到特征空间中的元素的密度图

主成分也可以通过内置函数计算

```
$\Rightarrow$ z=PrincipalComponents[Xstd];MatrixForm[z]
$\Leftarrow$ \begin{pmatrix} 1.103878 & 0.130549 \\ 0.478747 & -0.170139 \\ -1.582624 & 0.039590 \end{pmatrix}
```

可以意识到列向量的顺序是不同的。

```
$\Rightarrow$ Map[Reverse[#]&,z]//MatrixForm
$\Leftarrow$ \begin{pmatrix} 0.130549 & 1.103878 \\ -0.170139 & 0.478746 \\ 0.039590 & -1.582624 \end{pmatrix}
```

在特征空间中，坐标之间实际上没有相关性

```
$\Rightarrow$ Correlation[z]//MatrixForm
$\Leftarrow$ \begin{pmatrix} 1. & 1.66533 \times 10^{-16} \\ 1.66533 \times 10^{-16} & 1. \end{pmatrix}
```

反向投影可以计算为

```
$\Rightarrow$ pc.Inverse[Eigenvectors[S]]==Xstd
$\Leftarrow$ True
```

主成分也可以通过其他方式计算。一种非常稳健的技术是*奇异值分解*。

### 1.1.2 奇异值分解

奇异值分解（SVD；例如，Grafarend and Awange 2003）是一种计算方法，通常用于计算数据集的主成分。使用 SVD 执行 PCA 是一种高效且数值稳健的技术。此外，它们之间的密切关系可以引导我们直观理解 PCA 实际上做了什么，并帮助我们获得对该技术的额外见解。使用内置函数

```
$\Rightarrow$ {u, s, v} = SingularValueDecomposition[Xstd];
```

其中

```
$\Rightarrow$ u//MatrixForm
$\Leftarrow$ \begin{pmatrix} 0.555249 & 0.598636 & 0.577350 \\ 0.240809 & -0.780178 & 0.577350 \\ -0.796058 & 0.181542 & 0.577350 \end{pmatrix}
```

```
$\Rightarrow$ s//MatrixForm
$\Leftarrow$ \begin{pmatrix} 1.988075 & 0. \\ 0. & 0.218078 \\ 0. & 0. \end{pmatrix}
```

```
$\Rightarrow$ v//MatrixForm
$\Leftarrow$ \begin{pmatrix} -0.707107 & -0.707107 \\ -0.707107 & 0.707107 \end{pmatrix}
```

那么主成分，

```
$\Rightarrow$ u.s//MatrixForm
$\Leftarrow$ \begin{pmatrix} 1.103878 & 0.130549 \\ 0.478746 & -0.170139 \\ -1.582624 & 0.039590 \end{pmatrix}
```

### 1.1.3 Karhunen-Loeve 分解

Karhunen–Loeve 分解通常用于降低数据的维度，并在前几个成分中捕捉最重要的变化。现在主成分可以计算为

```
$\Rightarrow$ KL=KarhunenLoeveDecomposition[ Transpose[Xstd],
    Standardized $\rightarrow$ True ] [[1]] // Transpose; MatrixForm[KL]
$\Leftarrow$ $\begin{pmatrix} 1.103878 & 0.130549 \\ 0.478747 & -0.170139 \\ -1.582624 & 0.039590 \end{pmatrix}$
```

让我们将 $X$ 的行向量的分量视为二维点的 $(x, y)$ 坐标。然后我们可以可视化原始和投影后的 $X$ 矩阵的行向量，见图 1.3。

```
$\Rightarrow$ Join[z,First[z]]
$\Leftarrow$ {{1.10388,0.130549},{0.478746,-0.170139},
    {-1.58262,0.0395904},1.10388,0.130549}
$\Rightarrow$ p0=Show[{ListPlot[Join[z,{First[z]}]],
    PlotRange $\rightarrow$ All,PlotStyle $\rightarrow$ {PointSize $\rightarrow$ Large,Red},
    AspectRatio $\rightarrow$ 0.65],ListPlot[Join[Xstd,{First[Xstd]}]],
    PlotRange $\rightarrow$ All, PlotStyle $\rightarrow$ {PointSize $\rightarrow$ Large,Blue},
    AspectRatio $\rightarrow$ 0.65]},PlotRange $\rightarrow$ All,Frame $\rightarrow$ True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_27_0.png)

图 1.3 $X$ 矩阵的行向量作为二维点。蓝点代表原始向量，红点代表投影后的向量

### 1.1.4 PCA 与总体最小二乘

你可以很容易地意识到，在特征空间中，投影点的*近似表示*可以用比原始空间更少的坐标来实现。也就是说，在这个例子中，可以只考虑红点的*第一个*坐标，即 $x$ 坐标，因为 $y$ 坐标可以忽略不计。

让我们将原始蓝点视为线性回归问题的数据点。那么，作为回归线的 PCA 的主导特征向量最小化了原始空间中垂直于模型线的误差，因此它提供了*总体最小二乘*（TLS）解。

例如，如果我们考虑主导特征向量，即

## 1.1 主成分分析

```
⇒ EigenvectorsX=Transpose[{Transpose[Eigenvectors[S]][[2]],{0,0}}]
⇐ {{-0.707107,0},{-0.707107,0}}
```

并将对象投影回原始空间，我们得到TLS解的一条直线，见图1.4。

```
⇒ XstdX=z.PseudoInverse[EigenvectorsX]
⇐ {{-0.780559,-0.780559},{-0.338525,-0.338525},{1.11908,1.11908}}
```

```
⇒ p1=Show[{p0,ListPlot[XstdX,Joined → True,PlotStyle → Green]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_28_0.png)

图1.4 主特征向量（绿线）为蓝色数据点提供了TLS解。

为了说明这种情况，让我们根据定义计算TLS。为了计算总最小二乘，令 $\Delta x_i$ 和 $\Delta y_i$ 表示第 $i$ 个点的误差分量，则需要最小化的目标函数为

$$\sum_{i=1}^n \Delta x_i^2 + \Delta y_i^2$$

约束条件为

$$y_i - \Delta y_i = \alpha(x_i - \Delta x_i) + \beta \quad i=1,...,n$$

由于约束是线性的，消去 $\Delta y_i$，得到

$$\sum_{i=1}^n \Delta x_i^2 + \left(y_i - \alpha(x_i - \Delta x_i) - \beta\right)^2$$

考虑原始蓝色点的坐标，

```
⇒ {x,y}=Transpose[Xstd];
```

目标函数为，

```
⇒ obj=Apply[Plus,Table[Δx_i^2+(y[[i]]-α(x[[i]]-Δx_i)-β)^2,{i,1,n}]];
```

现在未知变量不仅是参数 $(\alpha, \beta)$，还包括调整量 $\Delta x_i$。

```
⇒ vars=Join[Table[{Δx_i},{i,1,n}],{α,β}]//Flatten;
```

让我们使用内置的优化方法，

```
⇒ AbsoluteTiming[sol=NMinimize[obj,vars];]
⇐ {0.0592062,Null}
```

那么解为

```
⇒ sol
⇐ {0.0475579, {Δx_1 → -0.0923122, Δx_2 → 0.120307,
    Δx_3 → -0.0279946, α → 1, β → 1.4957 × 10^-16}}
```

图1.5显示了拟合直线 $y(x) = x$

```
⇒ Show[{pl,Plot[x,{x,-1,1.2},PlotStyle → {Dashed,Blue}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_29_0.png)

图1.5 主特征向量的直线（绿线）和拟合的TLS虚线蓝线。

### 1.1.5 图像压缩

在图像数据缩减的情况下，我们可以做同样的事情。让我们考虑以下图像，见图1.6。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_30_0.png)

⇒ image=

**图1.6 待压缩图像的密度图**

图像数据

```
⇒ M=ImageData[image];
⇒ Dimensions[M]
⇐ {180,180}
```

使用的存储空间为

```
⇒ org=ByteCount[M]
⇐ 259352
```

让我们标准化列向量

```
⇒ Xstd=std[M];
```

协方差矩阵为

```
⇒ S=Covariance[Xstd];
```

特征值为

```
⇒ ES=Eigenvalues[S];
```

它们的数量，

```
⇒ Dimensions[ES]
⇐ {180}
```

让我们显示这些（180个）特征值，见**图1.7**。

```
⇒ ListPlot[Take[ES,{1,20}],Joined → True,Frame → True,
    PlotStyle → {Red,Thin},PlotRange → All]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_31_0.png)

图1.7 特征值

### 特征向量

```
EV=Eigenvectors[S];
```

让我们从180个特征向量中取9个，这意味着0.05%

```
n=9;
EVC=Transpose[Take[EV, {1,n}]];
Dimensions[EVC]
{180,9}
```

图像缩减意味着将标准化的图像矩阵投影到特征空间，

```
MM=Xstd.EVC;
```

让我们将其投影回原始空间，见图1.8

```
Mv=MM.PseudoInverse[EVC];
imageR=Image[Mv]//ImageAdjust
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_31_1.png)

图1.8 压缩后的图像，压缩率为95%

我们将图像数据存储在特征空间中

```
comp95=ByteCount[MM]
13432
```

因此缩减率为

```
⇒ 1-comp95/org//N
⇐ 0.948209
```

或者，考虑所用特征向量的比例，

```
⇒ 1-9/180.
⇐ 0.95
```

一个压缩率较低（75%）的图像见图1.9

```
⇒ n=45;
```

因为

```
⇒ 1-45./180
⇐ 0.75
```

那么

```
⇒ EVC=Transpose[Take[EV, {1,n}]];
```

在特征空间中进行图像缩减

```
⇒ MM=Xstd.EVC;
```

让我们将其投影回原始空间

```
⇒ Mv=MM.PseudoInverse[EVC];
⇒ imageR45=Image[Mv]//ImageAdjust
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_32_0.png)

图1.9 压缩后的图像，压缩率为75%

**备注**

如果我们从标准化形式将图像矩阵变换回去，可以获得更好的质量。

### 1.1.6 彩色图像压缩

对于RGB图像，应该映射所有三个颜色通道矩阵。然而，使用*Mathematica*内置函数，我们可以轻松解决这个问题，因为该函数可以缩减列表中的向量。例如，如果我们有一个包含 $n$ 个 $m$ 维向量的列表，那么总共有 $nm = n \times m$ 个元素。可以将这些 $nm$ 个元素划分为 $r \times q = nm$，然后将每个长度为 $q$ 的向量缩减为长度为 $qR < q$ 的向量。因此，缩减后的元素数量为 $nmR = r \times qR < r \times q = nm$。

让我们考虑以下图像

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_33_0.png)

图1.10 待压缩的彩色图像

图像数据结构通过以下方式获得

```
⇒ data=ImageData[img];data//Dimensions
⇐ {168,250,3}
```

元素数量（$nm$），

```
⇒ vector=Flatten[data];
⇒ Dimensions[vector]
⇐ {126000}
```

令 $q = 30$，

```
⇒ dvector=Partition[vector,30];
```

现在，我们希望将原始图像（图1.10）缩减为小十倍的图像，$nm = 126000 \rightarrow nmR = 12600$。让我们使用内置函数DimensionReduce，采用主成分分析方法，

```
⇒ autoencoder=DimensionReduce[dvector,3,
    Method → "PrincipalComponentsAnalysis"]
⇐ DimensionReducerFunction[
    Input type: NumericalVector (Length: 30)
    Output dimension: 3
]
```

每个长度为30的向量将被缩减为长度为3的向量（编码），

```
⇒ reduced=autoencoder[dvector];
⇒ Dimensions[reduced]
⇐ {4200,3}
```

### 重建（解码）

```
⇒ reconstructed = autoencoder[reduced, "OriginalVectors"];
⇒ Dimensions[reconstructed]
⇐ {4200,30}
```

### 将元素组织成彩色图像数据结构

```
⇒ diti=Partition[Partition[Flatten[reconstructed],3],250];
⇒ diti//Dimensions
⇐ {168,250,3}
```

那么重建后的图像仅需要原始存储空间的10%，见图1.11。

```
⇒ img090=Image[diti]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_34_0.png)

图1.11 从数据重建的彩色图像，压缩率为90%

### 1.1.7 Python中的图像压缩

让我们用Python代码解决同样的问题。
要在Mathematica中使用Python，我们启动一个Python会话，

```
⇒ session=
    StartExternalSession[<|"System" → "Python",
    "Version" → "3.5.4","Executable" →
    "C:\Users\Ben\AppData\Local\Programs\Python\Python35\n    python.exe"|>]//Quiet
```

```
⇐ ExternalSessionObject[
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_34_1.png)

### 设置

```
# import packages needed for this section
from sklearn.decomposition import PCA
from sklearn.preprocessing import normalize
import scipy.io as sio
import matplotlib.image as image
import pandas as pd
import matplotlib.pyplot as plt
```

### 加载图像数据

```
# Image is stored in MATLAB dataset
X = sio.loadmat('M:\ex7faces.mat')
X = pd.DataFrame(X['X'])
# Normalize data by subtracting mean and scaling
X_norm = normalize(X)
```

### 运行PCA

```
# Set pca to find principal components that explain 99%
# of the variation in the data
pca = PCA(.99)
# Run PCA on normalized image data
lower_dimension_data = pca.fit_transform(X_norm)
# Lower dimension data from 5000x1024 to 5000x353
lower_dimension_data.shape
```

⇐ {5000,353}

### 重建图像

```
# Project lower dimension data onto original features
approximation = pca.inverse_transform(lower_dimension_data)
# Approximation is 5000x1024
approximation.shape
# Reshape approximation and X_norm to 5000x32x32 to display
# images
approximation = approximation.reshape(-1,32,32)
X_norm = X_norm.reshape(-1,32,32)
```

### 显示图像

以下代码将原始图像与其99%方差对应的图像并排显示（图1.12）。由于*matplotlib*显示图像的方式，图片可能会旋转。如果你真的想修复这个问题，可以使用for循环转置X_norm和approximation的每一行。

for i in range(0, X_norm.shape[0]):
    X_norm[i,] = X_norm[i,].T
    approximation[i,] = approximation[i,].T
fig4, axarr = plt.subplots(3, 2, figsize=(8, 8))
axarr[0, 0].imshow(X_norm[0,], cmap='gray')
axarr[0, 0].set_title('原始图像')
axarr[0, 0].axis('off')
axarr[0, 1].imshow(approximation[0,], cmap='gray')
axarr[0, 1].set_title('99% 变化')
axarr[0, 1].axis('off')
axarr[1, 0].imshow(X_norm[1,], cmap='gray')
axarr[1, 0].set_title('原始图像')
axarr[1, 0].axis('off')
axarr[1, 1].imshow(approximation[1,], cmap='gray')
axarr[1, 1].set_title('99% 变化')
axarr[1, 1].axis('off')
axarr[2, 0].imshow(X_norm[2,], cmap='gray')
axarr[2, 0].set_title('原始图像')
axarr[2, 0].axis('off')
axarr[2, 1].imshow(approximation[2,], cmap='gray')
axarr[2, 1].set_title('99% 变化')
axarr[2, 1].axis('off')
plt.show()

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_36_0.png)

## 1.2 独立成分分析

### 基本理论

独立成分分析（ICA）最初是为了解决与鸡尾酒会问题密切相关的问题而发展起来的。随着近年来人们对ICA兴趣的增加，很明显这一原理还有许多其他有趣的应用。ICA的另一个非常不同的应用是特征提取。数字信号处理中的一个基本问题是为图像、音频或其他类型的数据找到合适的表示，以便进行压缩和去噪等任务。数据表示通常基于（离散）线性变换，参见（Hyvärinen 和 Oja 2000）。

### 1.2.1 独立成分分析

让我们从技术上将独立成分分析（ICA）视为一种非负矩阵分解方法，它将一个维度为 $n \times m$ 的非负 $M$ 矩阵分解为维度分别为 $n \times k$ 和 $k \times m$ 的 $S$ 和 $A$ 矩阵，使得

$\text{Norm}(M - S \times A) \rightarrow \min$

对于固定的 $k \leq \max(n,m)$。这里 $k$ 是独立成分向量的数量。更高的 $k$ 值提供更好的拟合。

对于分解，可以使用所谓的 *FastICA* 算法，参见（Hyvärinen 和 Oja, 1997）。让我们看一个例子。

```
RandomSeed[1234];
R=RandomReal[{0,1},{6,5}];MatrixForm[R]
```

$\begin{pmatrix} 0.841172 & 0.830508 & 0.418279 & 0.874579 & 0.659077 \\ 0.340847 & 0.806480 & 0.502507 & 0.587620 & 0.961298 \\ 0.279034 & 0.189383 & 0.328972 & 0.946375 & 0.194114 \\ 0.488847 & 0.023039 & 0.349878 & 0.013693 & 0.156696 \\ 0.771758 & 0.114210 & 0.617770 & 0.959671 & 0.121220 \\ 0.715040 & 0.040767 & 0.081169 & 0.546480 & 0.264697 \end{pmatrix}$

让我们使用由 Antonov (2016) 编写的 *Mathematica* 包中实现的 *FastICA* 算法。

```
Import["https://raw.githubusercontent.com/antononcube/MathematicaForPrediction/master/IndependentComponentAnalysis.m"]
```

令 $k = 4$

```
k=4;
{S,A}=IndependentComponentAnalysis[Transpose[R],k,
  PrecisionGoal -> 12];
```

那么

```
Norm[R-Transpose[S.A]]/Norm[R]
0.64741
```

其中

```
Transpose[S.A]//MatrixForm
```

$\begin{pmatrix} 0.496913 & 0.486248 & 0.074020 & 0.530320 & 0.314818 \\ -0.095124 & 0.370509 & 0.066536 & 0.151649 & 0.525327 \\ 0.331211 & 0.241559 & 0.381149 & 0.998552 & 0.246291 \\ 0.082743 & -0.383065 & -0.056227 & -0.392412 & -0.249409 \\ 0.452686 & -0.204862 & 0.298698 & 0.640599 & -0.197851 \\ 1.004190 & 0.329912 & 0.370315 & 0.835626 & 0.553843 \end{pmatrix}$

让我们增加 $k$ 的值。

```
k=5;
{S,A}=IndependentComponentAnalysis[Transpose[R],k,
    PrecisionGoal -> 12];
Norm[R-Transpose[S.A]]/Norm[R]
0.585572
```

所以我们得到了更好的拟合。进一步增加 $k$

```
k=6;
{S,A}=IndependentComponentAnalysis[Transpose[R],k,
    PrecisionGoal -> 12];
Norm[R-Transpose[S.A]]/Norm[R]
1.03105 × 10^{-15}
```

我们得到了矩阵 $R$ 的相当完美的重构。

### 1.2.2 通过ICA进行图像压缩

现在让我们考虑以下图像（图 1.13），

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_38_0.png)

图 1.13 128×128的原始灰度图像（距离图像）

图像矩阵是，

```
R=ImageData[imgR];
Dimensions[R]
{128,128}
```

首先我们考虑 $k = 20$，那么

```
{S,A}=IndependentComponentAnalysis[Transpose[R],20,
    PrecisionGoal -> 15];
```

拟合的误差，

```
Norm[R-Transpose[S.A]]/Norm[R]
0.204661
```

其中

```
Dimensions[S]
{128,20}
Dimensions[A]
{20,128}
```

重构的图像是（图 1.14）

```
imdata=Transpose[S.A];
Image[imdata]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_39_0.png)

图 1.14 使用 $k = 20$ 重构的图像

让我们增加 $k = 50$

```
{S,A}=IndependentComponentAnalysis[Transpose[R],50,
    PrecisionGoal -> 15];
```

现在误差降低了

```
Norm[R-Transpose[S.A]]/Norm[R]
0.117028
```

那么

```
Dimensions[S]
{128,50}
Dimensions[A]
{50,128}
```

图像是（图 1.15），

```
imdata=Transpose[S.A];
imgC=Image[imdata]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_40_0.png)

图 1.15 使用 k = 50 重构的图像

重构图像的质量可以通过卷积来提高（图 1.16），

```
GaussianFilter[imgC,1.]//ImageAdjust
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_40_1.png)

图 1.16 使用 k = 50 并通过卷积改进后的重构图像

现在让我们使用 *Python*。我们的图像是著名的（图 1.17）

```
lena=Import["G:\lena.png"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_41_0.png)

图 1.17 原始图像

```
Dimensions[ImageData[lena]]
{512,512,4}
```

### Python

```
Off[Syntax::stresc]
session=StartExternalSession[<|"System" -> "Python",
   "Version" -> "3.5.4","Executable" -> "C:\Users\Bela\AppData\Local\Programs\Python\Python35\python.exe"|>]//Quiet
```

由 Treadway (2018) 开发的代码，

```
# load packages
from sklearn.decomposition import FastICA
from pylab import *
from skimage import data, io, color
```

让我们使用 $k=20$ 和 $k=50$，

```
ica = FastICA(n_components = 50)
```

```
emc2_image = io.imread("G:\lena.png", as_grey = True)
ica.fit(emc2_image)
```

```
emc2_image_ica = ica.fit_transform(emc2_image)
emc2_restored = ica.inverse_transform(emc2_image_ica)
```

```
io.imshow(emc2_restored)
show()
```

结果可以在下面看到（图 1.18 和 1.19）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_42_0.png)

图 1.18 压缩后的图像，k = 20

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_42_1.png)

图 1.19 压缩后的图像，k = 50

## 1.3 离散傅里叶变换

### 基本理论

数字信号处理领域严重依赖于频域中的操作（即傅里叶变换）。例如，几种有损图像和声音压缩方法采用离散傅里叶变换：信号被切割成短段，每段进行变换，然后丢弃那些被认为不可察觉的高频傅里叶系数。解压缩器基于这个减少的傅里叶系数数量计算逆变换。

通常，*离散傅里叶变换*（DFT）将一个实数列表映射到另一个复数列表。在我们的情况下——图像压缩——我们有等间距的实数强度值。无论如何，结果将是复数。

### 1.3.1 通过DFT进行数据压缩

首先让我们考虑*一维压缩*的基本思想。我们有一个实数列表

```
u={1,1,2,2,1,1,0,0};
```

现在，让我们进行它的傅里叶变换

```
v=Fourier[{1,1,2,2,1,1,0,0}]
{2.82843 +0. I,-0.5+1.20711 I,0.+0. I,0.5 -0.207107 I,
    0. +0. I,0.5 +0.207107 I,0.+0. I,-0.5-1.20711 I}
```

复数元素的绝对值和幅角，

```
vAbs=Abs[v]
{2.82843,1.30656,0.,0.541196,0.,0.541196,0.,1.30656}
vArg=Arg[v]
{0.,1.9635,0.,-0.392699,0.,0.392699,0.,-1.9635}
```

该变换是可逆的

```
InverseFourier[vAbs Exp[I vArg]]
1.,1.,2.,2.,1.,1.,0.,-1.57009 × 10⁻¹⁶
```

将接近零的元素替换为0。

```
Chop[%]
{1.,1.,2.,2.,1.,1.,0,0}
```

对于数据压缩，让我们消除代表高频的元素（替换为零），即绝对值较小的元素。在这种情况下，压缩后的列表只包含三个非零元素，而不是六个，

```
vvAbs=Map[If[#<0.6,0,#]&,vAbs]
{2.82843,1.30656,0,0,0,0,0,1.30656}
```

将此列表转换回得到

```
uu=InverseFourier[vvAbs Exp[I vArg]]//Chop
{0.646447,1.35355,1.85355,1.85355,1.35355,0.646447,
    0.146447,0.146447}
```

图 1.20 显示了两个列表的可视化

```
ListPlot[{u,uu},Joined -> True,Frame -> True]
```

## 1.3 离散傅里叶变换

在二维情况下，该技术非常相似。让我们考虑一个非常简单的二值矩阵

```
Face= [matrix data]
```

它是以下图像（图 1.21）的数据集

```
Image[Face]
```

让我们对其进行 DFT 并可视化傅里叶系数的绝对值，见图 1.22

```
FaceFu=Fourier[Face];
AbsFaceFu=Abs[FaceFu];
ListPlot3D[AbsFaceFu,PlotRange -> {0,4}]
```

让我们看看这些值的直方图，见图 1.23

```
data=Flatten[AbsFaceFu];
Histogram[data]
```

我们可以看到有很多小的元素和少数大的元素。让我们去掉大的元素，例如那些大于 0.5 的，见图 1.24

```
M=AbsFaceFu;
Do[If[AbsFaceFu[[i,j]]>0.5,M[[i,j]]=AbsFaceFu[[i,j]],
    M[[i,j]]=0],{i,1,20},{j,20}]
ListPlot3D[M,PlotRange -> {0,2}]
```

**图 1.24** 保留的非零 DFT 系数的绝对值

零元素的数量

```
⇒ n0=Select[Flatten[M], #==0&]//Length
⇐ 359
```

这意味着在 400 个系数的总数中，大约有 90% 被考虑

```
⇒ n0/(20 × 20)
⇐ 0.8975
```

应用逆变换，压缩后的图像可以在[图 1.25](#fig-1-25)中看到

```
⇒ Chop[InverseFourier[M Exp[I Arg[FaceFu]]]] // Image
```

**图 1.25** 压缩 90% 后的图像

### 1.3.2 DFT 图像压缩

现在我们可以将此技术用于压缩数字图像，见[图 1.26](#fig-1-26)

**图 1.26 待压缩的图像**

图像数据的矩阵

```
⇒ M=ImageData[img];
⇒ M//Dimensions
⇐ {148,223,3}
```

我们只考虑第一个颜色通道，见[图 1.27](#fig-1-27)

```
⇒ MM=Table[First[M[[i,j]]],{i,1,148},{j,1,223}];
⇒ Dimensions[MM]
⇐ {148,223}
```

那么图像是，

```
⇒ imgK=Image[MM];imgK//BrightnessEqualize
```

**图 1.27 使用图像数据的单个颜色通道**

让我们对图像数据进行 DFT

```
⇒ dft=Fourier[MM];
```

系数的绝对值和幅角

```
⇒ abs=Abs[dft];
⇐ arg=Arg[dft];
```

[图 1.28](#figure-1-28) 显示了 DFT 系数的绝对值

```
⇒ ListPlot3D[abs,PlotRange → {0,1.5}]
```

让我们考虑直方图，见图 1.29

```
data=Flatten[Abs];
Histogram[data]
```

我们消除——用零替换——小于 0.2 的系数，见图 1.30。

```
M=abs;
Do[If[abs[[i,j]]>0.2,M[[i,j]]=abs[[i,j]],M[[i,j]]=0],
  {i,1,148},{j,1,223}]
ListPlot3D[M,PlotRange -> {0,1.5}]
```

图 1.30 大于 0.2 的 DFT 系数的绝对值

现在可以计算图像数据矩阵中零的数量

```
⇒ data=Flatten[M];
⇒ n0=Select[data,#==0&]//Length
⇐ 31165
```

这意味着大约 95% 的压缩率，因为

```
⇒ 1.-n0/(148 223)
⇐ 0.0557205
```

压缩后的图像是（图 1.31），

```
⇒ Chop[InverseFourier[M Exp[I arg]]] // Image//BrightnessEqualize
```

图 1.31 经过约 95% 压缩后重建的图像

## 1.4 离散小波变换

### 基本理论

离散小波变换将图像的信息投影到由小波基构建的*标准正交子空间*中。这些基函数的系数表示*局部*细节。非常小的系数可以设置为零，而不会显著改变图像的其他部分。零的数量越多，压缩比就越大。

### 1.4.1 离散小波变换的概念

让我们考虑一个由函数计算出的离散信号

```
=> f[x_]:=Sin[20 x] Log[x]^2
```

离散值的列表是

```
=> u=N[Table[f[i],{i,1/32,1,1/32}]]
<= {7.02779,7.29508,5.346,2.58784,0.057173,-1.60163,-2.17964,
-1.84287,-0.98427,-0.044889,0.636128,0.90238,0.781799,0.426935,
0.0285651,-0.261377,-0.372927,-0.320387,-0.173266,-0.0146507,
0.0940374,0.130003,0.10599,0.0538185,0.00504998,-0.0222418,
-0.0265446,-0.017396,-0.00642286,-0.000413988,0.0005056,0.}
```

让我们将其可视化，见图 1.32

```
=> p0=ListPlot[u,PlotStyle -> {Red,Thin},Joined -> True,
Frame -> True,PlotRange -> All]
```

这可以被视为维度为 $2^5 = 32$ 的 $V_5$ 空间中的一个向量。使用 DWT，这个向量可以投影到空间 $V_4$ 中，$V_4$ 是 $V_5$ 的一个正交子空间。这是使用标准正交小波基完成的。

有许多不同类型的标准正交小波，例如经典 Haar 小波、Daubechies 小波和基于 B 样条的 Battle-Lemarié 小波，见图 1.33–1.35，

```
=> Plot[WaveletPsi[HaarWavelet[],x],{x,-1,2},Exclusions -> None]
```

图 1.33 经典 Haar 小波

```
Plot[WaveletPsi[DaubechiesWavelet[4],x],{x,-3,4},PlotRange -> All]
```

图 1.34 4 阶 Daubechies 小波

```
Plot[WaveletPhi[BattleLemarieWavelet[3,10],x],{x,-10,10},
PlotRange -> All]
```

图 1.35 基于 3 阶 B 样条的 Battle-Lemarié 小波，在等间距区间 {-10, 10} 上求值

这里我们使用最简单的一种，*Haar 小波族*。设 $n$ 是分解（细化）的层级，

```
n = 1;
```

使用 Haar 小波基对信号 u 进行 DWT，

```
⇒ dwd = DiscreteWaveletTransform[u,HaarWavelet[],n]
```

```
⇐ DiscreteWaveletData[...]
```

这种正交分解可以通过小波树可视化，见图 1.36

```
⇒ dwd["TreeView"]
```

维度为 $2^4 = 16$ 的 $V_4$ 空间中的投影向量

```
⇒ p1=Normal[dwd];
⇒ p1[[1]]
⇐ {0} -> {10.1278, 5.61007, -1.09209, -2.84435, -0.727726, 1.08789,
    0.854704, -0.164623, -0.490247, -0.132877, 0.158421, 0.113001,
    -0.0121564, -0.0310707, -0.00483438, 0.000357513}
```

及其残差

```
⇒ p1[[2]]
⇐ {1} -> {-0.189, 1.95032, 1.17295, -0.238134, -0.664243, -0.188269,
    0.250927, 0.20502, -0.0371513, -0.112158, -0.0254319, 0.0368906,
    0.0192982, -0.00646902, -0.00424891, 0.000357513}
```

见图 1.37，它显示了投影信号及其在 $V_4^\perp$ 中的残差，$V_4^\perp$ 是 $V_4$ 的标准正交空间

```
⇒ GraphicsGrid[
    {{ListPlot[p1[[1]][[2]]]/1.5, PlotStyle -> {Red}, Joined -> True,
      Frame -> True, PlotRange -> {-3, 11}, AspectRatio -> 1.5},
     ListPlot[p1[[2]][[2]]]/1.5, PlotStyle -> {Blue, Thin},
      Joined -> True, Frame -> True, PlotRange -> {-3, 11},
      AspectRatio -> 1.5}}]
```

我们可以看到 $V_4^\perp$ 中的残差相当大。因此我们需要更深层次的分解（更高层级的细化）。

```
⇒ n = 2;
⇒ dwd = DiscreteWaveletTransform[u,HaarWavelet[],n]
⇐ DiscreteWaveletData[...]
```

这种正交分解可以通过小波树可视化（图 1.38），

```
⇒ dwd["TreeView"]
```

投影向量将进一步投影到 $V_3$ 正交子空间，该空间与 $V_4$ 空间正交，

```
⇒ p2=Normal[dwd];
⇒ p2[[1]]
```

其残差是

```
⇒ p2[[2]]
```

## 1.4 离散小波变换

然后，投影向量将进一步投影到 $V_3$ 正交子空间，该空间与 $V_4$ 空间正交，

其残差见图 1.39

```
⇒ GraphicsGrid[
    {{ListPlot[p2[[3]][[2]]/1.5,PlotStyle → {Red},Joined → True,
    Frame → True,PlotRange → {-3,12},AspectRatio → 1.5],
    ListPlot[p2[[4]][[2]]/1.5,PlotStyle → {Green,Thin},
    Joined → True,Frame → True,PlotRange → {-3,12},
    AspectRatio → 1.5],ListPlot[p1[[2]][[2]]/1.5,
    PlotStyle → {Blue,Thin},Joined → True,Frame → True,
    PlotRange → {-3,12},AspectRatio → 1.5]}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_54_0.png)

### 1.4.2 二维离散小波变换

对于由矩阵表示的二维离散信号，我们可以类似地进行处理。假设信号 J 由一个 32×32 元素的数组表示。第一步是将 32 行作为一维信号进行变换（投影）。结果将是两个 32×16 元素的数组（$J_h$ 和 $J_g$），其中 $J_h$ 的行是投影到 $V_4$ 空间的信号，而 $J_g$ 的行是 $V_4^\perp$ 中的残差（图 1.40）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_55_0.png)

**图 1.40** 创建二维图像框的第一步

在接下来的步骤中，我们可以对矩阵 J_h 和 J_g 的列进行投影，见**图 1.41**

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_55_1.png)

**图 1.41** 下一步是列的投影

让我们用一张图片来说明这个过程，见**图 1.42**

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_55_2.png)

**图 1.42** 网球运动员玛蒂娜·辛吉斯

我们定义一个投影函数如下

```
H[s_] := Module[{sV, dV}, sV = Map[Apply[Plus, #] &, Partition[s, 2]] / 2;
    dV = Map[Apply[Subtract, #] &, Partition[s, 2]] / 2; Join[sV, dV]]
```

让我们将此函数应用于图像，但在此之前，我们将其调整为 128×128 大小的灰度图像（**图 1.43**）。

```
AA = ImageResize[A, {128, 128}];
    hingis = ColorConvert[AA, "GrayScale"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_56_0.png)

图 1.43 调整大小并“灰度化”后的图像

检查维度并分配图像数据

```
⇒ ImageData[hingis]//Dimensions
⇐ {128,128}
⇒ Hingis=ImageData[hingis];
```

现在我们可以执行第一步，投影行

```
⇒ ImageBox1=Partition[Flatten[Map[H,Hingis]],128];
⇐ ImageBox1=Table[If[j>64,If[j==65,63,(63-ImageBox1[[i,j]])/1.5],
    ImageBox1[[i,j]]],{i,1,128},{j,1,128}];
```

结果见图 1.44

```
⇒ ListDensityPlot[ImageBox1//Reverse,Mesh → False,
    ColorFunction → GrayLevel]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_56_1.png)

图 1.44 行投影后的图像

然后让我们投影列

```
⇒ ImageBox2=
    Transpose[Partition[Flatten[Map[H,Transpose[ImageBox1]]],128]];
```

```
ImageBox21=Table[If[i>64||j>64,If[j==65||i==65,63,
(63-ImageBox2[[i,j]])/1.5],ImageBox2[[i,j]]],{i,1,128},
{j,1,128}];
```

结果见图 1.45

```
p2=ListDensityPlot[
    ImageBox2//Reverse,Mesh -> False,ColorFunction -> GrayLevel]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_57_0.png)

图 1.45 中的图像大小为 64×64，这意味着原始 128×128 图像的压缩形式。

### 1.4.3 DWT 图像压缩

现在让我们将此技术应用于一张 288×492 大小的彩色图像，见图 1.46。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_57_1.png)

```
img=
```

现在我们可以使用四阶 *DaubechiesWavelet* 系列，以确保更好的质量，因为与 Haar 小波相反，该系列满足一些平滑条件。让我们使用 $n = 2$ 精度，

```
⇒ dwd=DiscreteWaveletTransform[img,DaubechiesWavelet[4],2];
```

图像框可以在 [图 1.47](#fig-1-47) 中看到

```
⇒ z=WaveletImagePlot[dwd]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_58_0.png)

**图 1.47** DWT 的图像框

让我们显示压缩后的图像，见 [图 1.48](#fig-1-48)

```
⇒ hu=ImageData[z];hu//Dimensions
⇐ {288, 492, 3}
⇒ Take[hu, {5, 72}, {5, 120}]//Image//ImageAdjust
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_58_1.png)

**图 1.48** 压缩后的图像

压缩比

```
⇒ 1 - 1. / 2^4
⇐ 0.9375
```

这意味着大约 94%。
为了获得更美观的残差图像，我们可以引入以下函数，

```
⇒ imgFunc[img_, {___, 1|2|3}] :=
    Composition[Sharpen[#, 0.5]&, ImageAdjust[#, {0, 1}]&, ImageAdjust,
    ImageApply[Abs, #1]&][img]
imgFunc[img_, wind_] := Composition[ImageAdjust,
    ImageApply[Abs, #1]&][img]
```

然后我们得到漂亮的图像框，见图 1.49

```
⇒ z=WaveletImagePlot[dwd, Automatic, imgFunc[#1, #2]&,
    BaseStyle → Red, ImageSize → 500]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_59_0.png)

图 1.49 着色的图像框

## 1.5 径向基函数

### 基本理论

径向基方法（RBF）是核方法之一，可用于*近似*由值给出的数据或函数，特别是在我们没有规则网格而是*多维散点数据*的情况下。RBF 方法采用所谓的径向基函数的线性组合来执行基本的局部近似。该方法也应用于机器学习，即作为人工神经网络（ANN）的激活函数。
RBF 的广泛成功应用基于一个理论事实，即径向基函数，像代数多项式和 ANN 的 sigmoid 激活函数一样，是所谓的*通用逼近器*。

### 1.5.1 RBF 近似

设 $\varphi(x)$ 是一个非常数、有界且单调递增的连续函数。设 $I_m$ 表示一个 $m$ 维单位超立方体，其中 $x \in I_m$。考虑该超立方体上的连续函数空间 $C(I_m)$，那么对于任何 $g(x) \in C(I_m)$ 和 $\epsilon > 0$，存在一个整数 $n$ 以及实常数 $b_i$ 和 $w_i$，使得

$$G(x) = \sum_{i=1}^{n} c_i \varphi(w_i^T x + b_i)$$

其中 $G(x)$ 独立于 $g(x)$，并且对于所有 $x \in I_m$，

$$|G(x) - g(x)| < \epsilon$$

换句话说，形式为 $G(x)$ 的函数在 $C(I_m)$ 中是稠密的。RBF 方法采用 $\varphi(x)$ 基函数的线性组合，

$$f(x) = \sum_{i=1}^{n} c_i \varphi(\|x - x_i\|)$$

系数 $c_i$ 可以通过求解以下线性方程组从已知数据对 $f(x_i) = f_i$ 计算得出，

$$Mc = \begin{pmatrix} \varphi(\|x_1 - x_1\|) & \varphi(\|x_1 - x_2\|) & \cdots & \varphi(\|x_1 - x_n\|) \\ \varphi(\|x_2 - x_1\|) & \varphi(\|x_2 - x_2\|) & \cdots & \varphi(\|x_2 - x_n\|) \\ \vdots & \vdots & \ddots & \vdots \\ \varphi(\|x_n - x_1\|) & \varphi(\|x_n - x_2\|) & \cdots & \varphi(\|x_n - x_n\|) \end{pmatrix} \begin{pmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \end{pmatrix} = \begin{pmatrix} f_1 \\ f_2 \\ \vdots \\ f_n \end{pmatrix} = f$$

让我们考虑一个一维问题。函数是，

$$f(x) = x \sin(x)$$

我们生成 $n = 10$ 个点 $x_i \in [1/2, 3]$，$i = 1, 2, ..., n$（图 1.50）

```
=> data=Table[{i 0.3, i 0.3 Sin[i 0.3]}, {i, 1, 10}]
<= {{0.3, 0.0886561}, {0.6, 0.338785}, {0.9, 0.704994}, {1.2, 1.11845},
    {1.5, 1.49624}, {1.8, 1.75293}, {2.1, 1.81274}, {2.4, 1.62111},
    {2.7, 1.15393}, {3., 0.42336}}
=> pl=ListPlot[data, Filling -> Axis]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_61_0.png)

为了近似该函数，我们使用*薄板样条*（TPS），它是径向基函数家族的一种类型，其中基函数为，

$$\varphi(r) = r^{2\beta} \log(r)$$

其中 $r = \|x - x_i\|$。

图 1.51 显示了在 $\beta = 1$ 情况下，位于 $x_i = 1.5$ 和 $x_i = 1.8$ 位置的两个基函数，

```
TPSpline = Function[x, xi, If[x \neq xi, Abs[x-xi]^2 Log[Abs[x-xi]], 0]]
Function[x, xi, If[x \neq xi, Abs[x-xi]^2 Log[Abs[x-xi]], 0]]
Plot[{TPSpline[x, 1.5], TPSpline[x, 1.8]}, {x, 0.3, 3},
    PlotRange \to {-0.5, 0.5}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_61_1.png)

将坐标数据分离成两个数组，

```
np = Length[data]; datax = Transpose[data][[1]];
    datay = Transpose[data][[2]];
```

线性方程组的矩阵是

```
M = Table[First[TPSpline[datax[[i]], datax[[j]]]],
    {i, 1, np}, {j, 1, np}];
```

## 1.5 径向基函数

该矩阵的条件数相对较高

```
⇒ Norm[Inverse[M]] Norm[M]
⇐ 308.843
```

因此，为了计算系数，我们使用伪逆，

```
⇒ c = PseudoInverse[M].datay
⇐ {1.94971, -2.26345, -0.412961, -0.419176, -0.282941,
    -0.22277, -0.224389, -0.178729, -1.23521, 1.00129}
```

系数如图 1.52 所示

```
⇒ ListPlot[c, Filling → Axis]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_62_0.png)

近似函数可以计算为一个表达式，

```
⇒ f = First[c.Map[TPSpline[x, #] &, datax]]
⇐ 1.94971 If[x ≠ 0.3, Abs[x - 0.3]² Log[Abs[x - 0.3]], 0]
```

或者以函数形式给出，它提供了非常好的近似，见图 1.53

```
⇒ g[x_] := First[c.Map[TPSpline[x, #] &, datax]]
```

例如

```
⇒ g[1.75]
⇐ 1.72293
⇒ Show[{Plot[x Sin[x], {x, 0.5, 3}, PlotStyle → Red],
    Plot[g[x], {x, 0.5, 3}, PlotRange → {0, 3}], p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_63_0.png)

图 1.53 RBF 近似。

### 1.5.2 RBF 图像压缩

图像压缩方法试图在不丢失正确重建图像所需基本信息的情况下，减少图像的必要数据量。让我们考虑以下图像，图 1.54

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_63_1.png)

图 1.54 一只小松鼠

图像尺寸

```
⇒ M = ImageData[img]; M // Dimensions
⇐ {180, 180}
```

图 1.55 显示了灰度图像的强度值

```
⇒ SListPlot[Flatten[M], PlotStyle → PointSize[Tiny], Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_64_0.png)

图像大小为 180×180，即 32,400 个像素。为了创建压缩图像，一些非白色像素将被随机白化。这些像素将被赋予像素值 1。让我们初始化一个矩阵 MR 为

```
MR = M;
SeedRandom[4567]
```

然后随机白化，假设 60,000 个像素，

```
Do[MR[[RandomInteger[
    {1, 180}], RandomInteger[{1, 180}]]] = 1., {i, 1, 60000}];
```

图 1.56 显示了随机执行 6×10⁴ 次白化过程后的图像，

```
Image[MR]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_64_1.png)

现在，剩余黑色像素的坐标将被归一化，见图 1.57

```
⇒ dataz = {}; dataxy = {};
⇒ Do[If[MR[[i, j]] != 1., AppendTo[dataxy, {i/180., j/180.}];
    AppendTo[dataz, MR[[i, j]]]], {i, 1, 180}, {j, 1, 180}]
⇒ ListPlot[dataxy, Frame → True, AspectRatio → 1,
    PlotStyle → PointSize[Tiny]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_65_0.png)

图 1.57 具有归一化坐标的黑色像素

这些像素将作为基点，它们的强度代表要近似的函数值。它们的数量是

```
⇒ nj = Length[dataxy]
⇒ 5091
```

仅占总像素数（32,400）的

```
⇒ Length[dataxy]/(32400) 100.
⇒ 15.713
```

百分比。这可以视为大约 85% 的压缩率。现在，我们将从这些像素重建原始图像。让我们采用 TPS 近似

$$\varphi(r) = r^{2\beta} \log(r)$$

其中 $\beta = 2$，

```
⇒ TPSpline2 =
    Function[x, xi, If[x ≠ xi, Norm[x - xi, 2]^4 Log[Norm[x - xi, 2]], 0]]
⇐ Function[x, xi, If[x ≠ xi, Norm[x - xi, 2]^4 Log[Norm[x - xi, 2]], 0]]
```

我们可以使用并行计算来计算系数矩阵的元素，

```
⇒ DistributeDefinitions[TPSpline2]
⇐ {TPSpline2}
```

```
⇒ M = ParallelTable[TPSpline2[dataxy[[i]], dataxy[[j]]],
    {i, 1, nj}, {j, 1, nj}];
```

使用伪逆

```
⇒ PM = PseudoInverse[M];
```

然后我们计算系数，见图 1.58。

```
⇒ c = PM.dataz;
⇒ ListPlot[c, Filling → Axis]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_66_0.png)

让我们定义重建（近似）函数为

```
⇒ g[x_, y_] := c.Map[TPSpline2[{x, y}, #] &, dataxy]
```

现在通过并行计算生成 $10^4$ 个像素值，我们得到重建图像，见图 1.59

```
⇒ DistributeDefinitions[g]
⇐ {g, c, TPSpline, datax}
⇒ RImage = ParallelTable[g[x, y], {x, 0, 1, 0.01}, {y, 0, 1, 0.01}];
⇒ Image[RImage]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_66_1.png)

不言而喻，重建图像不如原始图像有吸引力，但不要忘记，在原始图像的情况下，需要存储 32,400 个强度值*加上*它们的 (x, y) 坐标，而对于重建图像，只存储了 5091 个系数，即大约 85% 的压缩率。

## 1.6 自编码

### 基本理论

自编码器类似于其他降维技术，如主成分分析。它们创建一个空间，在其中保留数据的本质部分，同时移除非本质（或噪声）部分。自编码器有两个部分：

- a) 编码器：这是网络中将输入压缩为更少比特数的部分。这些更少比特数所表示的空间称为“潜在空间”，最大压缩点称为瓶颈。这些代表原始输入的压缩比特一起称为输入的“编码”。
- b) 解码器：这是网络中使用编码信息重建输入图像的部分。

让我们看一个例子来更好地理解这个概念。

### 1.6.1 自编码的概念

假设我们有以下二维数据集 (xᵢ, yᵢ)

```
⇒ x = Range[-1, 1, 0.1];
    y = Map[2# + RandomReal[{-0.2, 0.2}] &, x];
```

或

```
⇒ vectors = Transpose[{x, y}];
```

见图 1.60 中这些点的可视化，

```
⇒ p0 = ListPlot[vectors, PlotStyle → Red, PlotMarkers → *,
    AspectRatio → 1.5, AxesLabel → {"x", "y"}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_68_0.png)

现在我们希望使用由参数 $W_1$ 和 $b_1$ 表示的线性映射将二维集合降为一维，即 $(x_i, y_i) \rightarrow z_i$

$$z_i = W_1 \begin{pmatrix} x_i \\ y_i \end{pmatrix} + b_1$$

我们称之为*编码*。*逆映射*类似地为

$$\begin{pmatrix} \tilde{x}_i \\ \tilde{y}_i \end{pmatrix} = W_2 z_i + b_2$$

我们称之为*解码*。

最优参数可以通过最小化总误差来计算，即

$$G(W_1, W_2, b_1, b_2) = \sum_{i=1}^N \left( \begin{pmatrix} \tilde{x}_i \\ \tilde{y}_i \end{pmatrix} - \begin{pmatrix} x_i \\ y_i \end{pmatrix} \right)^2 = \sum_{i=1}^N \left( W_2 z_i + b_2 - \begin{pmatrix} x_i \\ y_i \end{pmatrix} \right)^2 = \sum_{i=1}^N \left( W_2 \left( W_1 \begin{pmatrix} x_i \\ y_i \end{pmatrix} + b_1 \right) + b_2 - \begin{pmatrix} x_i \\ y_i \end{pmatrix} \right)^2$$

在我们的例子中

```
⇒ G = Total[MapThread[((w21 (w1 #1 + w2 #2 + b1) + b21 - #1)^2 + (w22 (w1 #1 + w2 #2 + b1) + b22 - #2)^2) &, {x, y}]];
```

最小化误差

```
⇒ sol = NMinimize[G, {w1, w2, w21, w22, b1, b2, b21, b22}]
```

```
⇐ {0.0367586,
    {w1 → -0.378812, w2 → -0.755743, w21 → -0.530069, w22 → -1.05751,
    b1 → 0.160262, b2 → 0.0952464, b21 → 0.0900884, b22 → 0.166903}}
```

参数为

```
⇒ {W1, W2, W21, W22, B1, B2, B21, B22} =
    {w1, w2, w21, w22, b1, b2, b21, b22} /. sol[[2]];
```

然后映射到一维

```
⇒ encoding = Map[W1 #[[1]] + W2 #[[2]] + B1 &, vectors];
```

逆映射为

```
⇒ decoding = Map[{W21 # + B21, W22 # + B22} &, encoding];
```

让我们可视化结果，见图 1.61

```
⇒ p1 = ListPlot[decoding, PlotStyle → Blue,
    PlotMarkers → ●, AspectRatio → 1.5];
⇒ Show[{p0, p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_69_0.png)

使用此技术有两个效果：*我们可以降低输入对象的维度（编码），并且还可以从输出中消除噪声（解码）*。让我们对原始数据拟合一条直线，见图 1.62。

```
⇒ b = Fit[vectors, {1, a}, a]
⇐ -0.0128264 + 1.98551 a
```

可视化它，见图 1.62

```
⇒ Show[{p0, p1, Plot[b, {a, -1, 1}, PlotStyle → {Thin, Red}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_70_0.png)

图 1.62 解码后的数据点位于拟合原始红点的最小二乘线上

该概念可以扩展到使用带有激活函数的神经网络进行非线性多维映射，见图 1.63。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_70_1.png)

图 1.63 自编码器的原理

该网络表示输入层和输出层之间的恒等函数，$x_i \rightarrow (x')_i$，而隐藏层表示输入的降维特征，见图 1.64

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_70_2.png)

图 1.64 自编码器的编码器部分

### 1.6.2 简单示例

让我们通过 *Mathematica* 的内置函数来解决上一节讨论的问题。

```
=> vectors
<= {{-1.,-1.92412},{-0.9,-1.77127},{-0.8,-1.72194},{-0.7,-1.34765},
    {-0.6,-1.10272},{-0.5,-0.8349},{-0.4,-0.930942},
    {-0.3,-0.516347},{-0.2,-0.333443},{-0.1,-0.159662},
    {0.,-0.0867159},{0.1,0.159127},{0.2,0.327988},{0.3,0.40351},
    {0.4,0.829282},{0.5,0.896315},{0.6,1.00913},{0.7,1.48511},
    {0.8,1.71077},{0.9,1.85131},{1.,2.19269}}
```

使用内置函数，

```
=> autoencoder=DimensionReduction[vectors,1,Method -> "AutoEncoder"]
<= DimensionReducerFunction[
    Input type: NumericalVector (Length: 2)
    Output dimension: 1
]
```

将其用于编码

```
=> reduced=autoencoder[vectors]
<= {{2.11631},{1.91152},{1.76693},{1.43337},{1.17505},{0.903404},
    {0.843341},{0.486353},{0.261511},{-0.00218918},{-0.291566},
    {-0.560727},{-0.781182},{-0.940042},{-1.3241},{-1.4775},
    {-1.66034},{-2.07668},{-2.33208},{-2.53274},{-2.86254}}
```

以及解码

```
=> reconstructed = autoencoder[reduced, "OriginalVectors"]
<= {{-0.986715,-1.95732},{-0.896418,-1.77797},
    {-0.832666,-1.65133},{-0.692416,-1.35956},
    {-0.583796,-1.13359},{-0.469578,-0.895981},
    {-0.444323,-0.843443},{-0.294219,-0.531176},
    {-0.200175,-0.332512},{-0.0995873,-0.160038},
    {0.0156269,-0.115671},{0.120819,0.12227},
    {0.206976,0.317154},{0.26906,0.457587},
    {0.419156,0.797099},{0.479107,0.932707},
    {0.550563,1.09434},{0.713275,1.46239},
    {0.813087,1.68816},{0.891509,1.86555},{1.0204,2.15709}}
```

原始数据集和重构数据集的可视化结果见图 1.65。

## 1.6 自编码

```
⇒ p1 = ListPlot[reconstructed, PlotStyle → Blue,
    PlotMarkers → ●, AspectRatio → 1.5];
⇒ Show[{p0,p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_72_0.png)

图 1.65 原始数据（红色星号）和重构数据（蓝色圆点）

### 1.6.3 图像压缩

让我们考虑一张狒狒的图像（图 1.66）

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_72_1.png)

⇒ img=

图 1.66 待压缩的狒狒图像

让我们采用第 1.1.5 节介绍的方法。图像数据结构

```
⇒ data=ImageData[img];data//Dimensions
⇐ {160,160,3}
```

第一个元素向量（像素向量），

```
⇒ data[[1,1]]
⇐ {0.392157,0.337255,0.152941}
```

令 $q = 3$，

```
=> vector=Flatten[data,1];
```

则

```
=> Dimensions[vector]
<= {25600,3}
```

且

```
=> vector[[1]]
<= {0.392157,0.337255,0.152941}
```

让我们使用内置函数 `DimensionReduce` 和 `AutoEncoder` 方法，将长度为 3 的向量降维到长度为 2 的向量（编码）

```
=> autoencoder=DimensionReduction[vector,2,Method -> "AutoEncoder"]
<= DimensionReducerFunction[
Input type: NumericalVector (Length: 3)
Output dimension: 2
]
```

降维后的向量列表

```
=> reduced=autoencoder[vector];
=> Dimensions[reduced]
<= {25600,2}
```

重构（解码）

```
=> reconstructed = autoencoder[reduced, "OriginalVectors"];
=> Dimensions[reconstructed]
<= {25600,3}
```

重构图像矩阵

```
=> diti=Partition[reconstructed,160];
=> diti//Dimensions
<= {160,160,3}
```

例如，原始图像的第一个像素向量 `data[[1,1]] = {0.392157,0.337255,0.152941}` 可以与重构图像的对应向量进行比较，

```
=> diti[[1,1]]
<= {0.399873,0.330421,0.1686}
```

从 $(1-2/3) = 1/3 = 33\%$ 压缩数据重构的图像可视化（图 1.67）。

```
=> img2=Image[diti]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_74_0.png)

图 1.67 从 33% 压缩数据重构的图像

让我们使用 1–1/3 = 2/3 = 66% 的压缩率重复此过程（图 1.68），

```
⇒ autoencoder=DimensionReduction[vector,1,Method → "AutoEncoder"]
⇐ DimensionReducerFunction[
    Input type: NumericalVector (Length: 3)
    Output dimension: 1
]
⇒ reduced=autoencoder[vector];
⇒ Dimensions[reduced]
⇐ {25600,1}
⇒ reconstructed = autoencoder[reduced, "OriginalVectors"];
⇒ diti=Partition[reconstructed,160];
⇒ img1=Image[diti]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_74_1.png)

图 1.68 从 66% 压缩数据重构的图像

最后，让我们采用 90% 的压缩率（图 1.69），遵循第 1.1.5 节介绍的策略

```
⇒ vector=Flatten[data];
⇒ Dimensions[vector]
⇐ {76800}
⇒ dvector=Partition[vector,30];
⇒ autoencoder=DimensionReduction[dvector,3,Method → "AutoEncoder"]
```

```
← DimensionReducerFunction[
    Input type: NumericalVector (Length: 30)
    Output dimension: 3
]
```

```
⇒ reduced=autoencoder[dvector];
⇒ Dimensions[reduced]
← {2560,3}
⇒ reconstructed = autoencoder[reduced, "OriginalVectors"];
⇒ Dimensions[reconstructed]
← {2560,30}
⇒ diti=Partition[Partition[Flatten[reconstructed],3],160];
⇒ diti//Dimensions
← {160,160,3}
⇒ diti[[1,1]]
← {0.347188,0.304335,0.110974}
⇒ img090=Image[diti]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_75_0.png)

**图 1.69** 从 90% 压缩数据重构的图像

图 1.70 展示了原始图像以及从不同压缩率数据重构的图像，

```
⇒ GraphicsGrid[{{img, img2, img1, img090}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_75_1.png)

**图 1.70** 原始图像以及从 33%、66% 和 90% 压缩数据重构的图像

## 1.7 分形压缩

### 基本理论

通过使用一组几何变换，可以在已知这些变换参数的情况下重构图像。该过程的压缩比可以通过这些参数的数量与图像像素信息数量的比值来衡量。

该过程基于两个理论概念：
a) 压缩变换理论，
b) 压缩映射不动点定理

压缩映射总是使点彼此靠近（通过某个小于 1 的因子），而压缩映射定理阐述了一个直观上显而易见的事实：如果一个变换是压缩的，那么从任意初始点开始重复应用它，我们都会收敛到一个唯一的不动点。

### 1.7.1 分形压缩的概念

该算法包含两个步骤。第一步是*编码*。待压缩的图像（值域图像）应被下采样为一个更小的图像（定义域图像），见图 1.71。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_76_0.png)

我们将这两幅图像的元素（通常是 4×4 块）称为 $R_{k,l}$ 和 $D_{i,j}$。我们为值域图像的每个元素，从定义域图像的元素集合中寻找最佳的*映射*变换，该变换提供

$\|R_{k,l} - (a D_{i,j} + t)\| \rightarrow \min_D$

条件为 $0 \leq \alpha \leq 1$ 和 $-255 \leq t \leq 255$（灰度图像）。
这意味着我们需要从 $D_{i,j} \in D$ 的集合中，为所有 $R_{k,l}$ 找到最优的 $(\alpha, t)$ 参数。这是一个计算量非常大的任务。结果是一个包含最优 $(\alpha, t)_{k,l}$ 对的*分形码本*（FCB）。
下一步是使用分形码本重构值域图像，即*解码*。由于 FCB 中的映射是压缩的，且它们的不动点是值域图像的块，因此以下映射序列将产生值域图像的近似：

- 1) 从一个像素随机生成的值域图像 $R_0$ 开始，
- 2) 使用下采样创建对应的定义域图像 $D_0$
- 3) 将 FCB 的映射应用于 $D_0$，创建一个新的值域图像 $R_1$
- 4) 重复步骤 2) 和 3)，创建序列 $R_0$, $R_1$, $R_2$, ..., $R_n \rightarrow R$

通常 $n = 7 - 8$ 次迭代就足够了。

### 1.7.2 示例说明

让我们看一个例子来说明 *Mathematica* 如何实现这个算法。由于编码在计算上是一个非常繁重的任务，我们使用一个简单的片段图像。
我们的图像见图 1.72

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_77_0.png)

### Mathematica

这将是值域图像。我们将其下采样为 12×12 的图像。这将是定义域图像，见图 1.73

```
⇒ imgD=ImageResize[imgR, {12,12}]//Round
```

## 1.7 分形压缩

现在我们考虑2×2的块，并将两幅图像分别划分为12×12=144和6×6=36个块（图1.74和图1.75）。

```
⇒ imgRP=ImagePartition[imgR, 2];
⇒ Grid[imgRP, Spacings → {0.8, 0.1}]
```

图1.74 值域图像的2×2图像块

```
⇒ imgDP=ImagePartition[imgD, 2];
⇒ Grid[imgDP, Spacings → {0.8, 0.1}]
```

图1.75 定义域图像的2×2图像块

我们将这些块放入两个列表RP和DP中。

```
⇒ RP=Flatten[Table[ImageData[imgRP[[i,j]]],{i,1,12},{j,1,12}],1];
⇒ Length[RP]
⇐ 144
⇒ DP=Flatten[Table[ImageData[imgDP[[i,j]]],{i,1,6},{j,1,6}],1];
⇒ Length[DP]
⇐ 36
```

以下是计算值域块（RP）和定义域块（DB）的函数。

```
=> RangeBlocks[imgR_]:=Module[{imgRP,RP},
    imgRP=ImagePartition[imgR, 2];
    RP=Flatten[Table[ImageData[imgRP[[i,j]]],{i,1,12},
    {j,1,12}],1]];
```

```
=> RangeBlocks[imgR][[105]]//MatrixForm
```

```
<= \begin{pmatrix} 1. & 1. \\ 1. & 0. \end{pmatrix}
```

```
=> DomainBlocks[imgR_]:=Module[{imgD,imgDP,DP},
    imgD=ImageResize[imgR,{12,12}]//Round;
    imgDP=ImagePartition[imgD, 2];
    DP=Flatten[Table[ImageData[imgDP[[i,j]]],{i,1,6},
    {j,1,6}],1]];
```

```
=> DomainBlocks[imgR][[10]]//MatrixForm
```

```
<= \begin{pmatrix} 0. & 0. \\ 0. & 1. \end{pmatrix}
```

下一个模块是一个函数，用于为给定的值域块（RB）计算最佳的定义域块（DB）。输入是值域图像的一个给定块（Ri），输出是定义域图像块中的一个块，该块能以最佳方式拟合给定的输入块。我们应该使用约束最小化来找到最佳（最优参数 $\alpha$ 和 $t$）。尽管问题是线性的，但这里采用了局部非线性方法，因为它需要的编程工作量较少，但同时也需要更多的计算能力。

```
=> BestDomain[Ri_,DP_]:=Module[{sD,sG,j,minD,sl,smin,sindex,best},
    sD={};
    Do[sG=Norm[\[Alpha] DP[[j]]+t IdentityMatrix[2]-Ri];
    minD=FindMinimum[{sG,0. <= \[Alpha] <= 1.,-255. <= t <= 255.},
    {{\[Alpha],0.5},{t,0.}},MaxIterations -> 15]//Quiet;
    AppendTo[sD,minD],{j,1,36}];
    sl=Map[First[#]&,sD];
    smin=Min[sl];
    sindex=Position[sl,n_ /; n==smin]//Flatten;
    best=sD[[First[sindex]]];
    {First[sindex],{\[Alpha],t}/.best[[2]]}]
```

例如

```
=> AbsoluteTiming[BestDomain[RP[[35]],DP]]
```

```
<= {0.72433,{3,{0.5,0.}}}
```

这次计算耗时0.7秒，结果3是定义域图像中最优块的编号，0.5和0是确保与值域图像块35实现最佳拟合的最优参数。计算分形码本意味着为值域图像的每个块从定义域图像块中找到最优的匹配块。让我们使用并行计算。

```
⇒ FractalCodeBook[RP_, DP_, n1_, n2_] :=
    ParallelMap[BestDomain[#, DP] &, RP[[n1 ;; n2]]]
⇒ DistributedDefinitions[BestDomain, RP0,DP0]
```

对于144个值域图像块，此过程耗时不到30秒。

```
⇒ s=AbsoluteTiming[FractalCodeBook[RP0,DP0,1,144]]
⇐ {28.4507,{{1,{0.996886,0.00313009}},{1,{0.996886,0.00313009}},
    {1,{0.996886,0.00313009}},{27,{0.999875,0.0000625009}},
    {3,{0.5,0.}},{3,{0.5,0.}},{3,{0.5,0.}},{3,{0.5,0.}},
    {27,{0.999875,0.0000625009}},{1,{0.996886,0.00313009}},
    {1,{0.996886,0.00313009}},{1,{0.996886,0.00313009}},
    ……
    {21,{0.999875,0.0000625009}},{1,{0.996886,0.00313009}},
    {1,{0.996886,0.00313009}},{1,{0.996886,0.00313009}}}}
```

有了这些匹配对，我们就得到了值域图像的FCB。

```
⇒ S=Map[Flatten[#]&,s[[2]]];
```

现在我们可以使用这些最优参数对的集合来重建值域图像。让我们从一个随机生成的像素图像开始，见图1.76。

```
⇒ SeedRandom[1234]
⇒ imgRN=Image[Table[RandomReal[],{i,1,24},{j,1,24}]]
```

图1.76 24×24像素的初始值域图像

下一个模块可以实现迭代函数系统。

```
⇒ FractalDecoding[img0_,FCB_,m_]:=Module[
    {S,u,imgR,imgDP0,DP0,RP1,ImageRP1,k,i1,j1,j},
    S={img0};
    Do[u=Last[S];
    imgR=ImageResize[u,{12,12}]//Round;
    imgDP0=ImagePartition[imgR, 2];
    DP0=Flatten[Table[ImageData[imgDP0[[i1,j1]]],{i1,1,6},
    {j1,1,6}],1];
    RP1={};
    Do[AppendTo[RP1,FCB[[j,2]] DP0[[FCB[[j,1]]]]+FCB[[j,3]]
    IdentityMatrix[2]],{j,1,144}];
    ImageRP1=ImageAssemble[Partition[Map[Image[#,RP1]&,12]];
    AppendTo[S,ImageRP1],{k,1,m}];
    S]
```

让我们使用它。

```
⇒ z=FractalDecoding[imgRN,S,5];
```

结果，即迭代序列的元素，可以在图1.77中看到。

```
⇒ g=GraphicsGrid[Partition[z,3]]
```

图1.77 经过5次迭代步骤后的图像序列

最后一张图像可以通过二值化那些不具有二值的像素来稍微改进，见图1.78。

```
⇒ gc=Closing[z//Last,DiskMatrix[0.9]]//Round
```

图1.78 重建结果

### 1.7.3 使用Python进行图像压缩

现在让我们在*Python*中应用这个算法。这段代码比*Mathematica*代码快得多，因此可以处理正常尺寸的图像。

```
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
from scipy import ndimage
from scipy import optimize
import numpy as np
import math
```

处理彩色图像的通道，[图1.79](#fig-1-79)。

```
def get_greyscale_image(img):
    return np.mean(img[:,:,:2], 2)
```

```
def extract_rgb(img):
    return img[:,:,0], img[:,:,1], img[:,:,2]
```

```
def assemble_rbg(img_r, img_g, img_b):
    shape = (img_r.shape[0], img_r.shape[1], 1)
    return np.concatenate((np.reshape(img_r, shape),
                           np.reshape(img_g, shape),
                           np.reshape(img_b, shape)), axis=2)
```

### 变换

```
def reduce(img, factor):
    result = np.zeros((img.shape[0] // factor,
                       img.shape[1] // factor))
    for i in range(result.shape[0]):
        for j in range(result.shape[1]):
            result[i,j] = np.mean(img[i*factor:(i+1)*factor,
                                      j*factor:(j+1)*factor])
    return result
```

```
def rotate(img, angle):
    return ndimage.rotate(img, angle, reshape=False)
```

```
def flip(img, direction):
    return img[::direction,:]
```

```
def apply_transformation(img, direction, angle, contrast=1.0,
                        brightness=0.0):
    return contrast*rotate(flip(img,direction),angle)+brightness
```

### 对比度和亮度

```
def find_contrast_and_brightness1(D, S):
    # 固定对比度，只拟合亮度
    contrast = 0.75
    brightness = (np.sum(D - contrast*S)) / D.size
    return contrast, brightness
```

```
def find_contrast_and_brightness2(D, S):
    # 拟合对比度和亮度
    A = np.concatenate((np.ones((S.size, 1)), np.reshape(S,
    (S.size, 1))), axis=1)
    b = np.reshape(D, (D.size,))
    x, _, _, _ = np.linalg.lstsq(A, b)
    #x = optimize.lsq_linear(A, b, [(-np.inf, -2.0),
    (np.inf, 2.0)]).x
    return x[1], x[0]
```

### 灰度图像的压缩

```
def generate_all_transformed_blocks(img, source_size,
                                    destination_size,step):
    factor = source_size // destination_size
    transformed_blocks = []
    for k in range((img.shape[0]-source_size)//step+1):
        for l in range((img.shape[1]-source_size)//step+1):
            # 提取源块并将其缩减为
            # 目标块的形状
            S = reduce(img[k*step:k*step+source_size,
            l*step:l*step+source_size], factor)
            # 生成所有可能的变换块
            for direction, angle in candidates:
                transformed_blocks.append((k,l,direction,angle,
                apply_transformation(S, direction, angle)))
    return transformed_blocks
```

## 1.7 分形压缩

```python
def compress(img, source_size, destination_size, step):
    transformations = []
    transformed_blocks = generate_all_transformed_blocks(img,
        source_size, destination_size, step)
    for i in range(img.shape[0] // destination_size):
        transformations.append([])
        for j in range(img.shape[1] // destination_size):
            print(i, j)
            transformations[i].append(None)
            min_d = float('inf')
            # 提取目标块
            D = img[i*destination_size:(i+1)*destination_size,
                j*destination_size:(j+1)*destination_size]
            # 测试所有可能的变换并选择最佳的一个
            for k,l,direction,angle,S in transformed_blocks:
                contrast,brightness = find_contrast_and_brightness2(D,S)
                S = contrast*S + brightness
                d = np.sum(np.square(D - S))
                if d < min_d:
                    min_d = d
                    transformations[i][j]=(k,l,direction,angle,contrast,
                        brightness)
    return transformations
```

```python
def decompress(transformations, source_size, destination_size,
    step, nb_iter=8):
    factor = source_size // destination_size
    height = len(transformations) * destination_size
    width = len(transformations[0]) * destination_size
    iterations = [np.random.randint(0, 256, (height, width))]
    cur_img = np.zeros((height, width))
    for i_iter in range(nb_iter):
        print(i_iter)
        for i in range(len(transformations)):
            for j in range(len(transformations[i])):
                # 应用变换
                k,l,flip,angle,contrast,brightness = transformations[i][j]
                S = reduce(iterations[-1][k*step:k*step+source_size,
                    l*step:l*step+source_size], factor)
                D = apply_transformation(S,flip,angle,contrast,brightness)
                cur_img[i*destination_size:(i+1)*destination_size,
                    j*destination_size:(j+1)*destination_size] = D
        iterations.append(cur_img)
        cur_img = np.zeros((height, width))
    return iterations
```

## 彩色图像的压缩

```python
def reduce_rgb(img, factor):
    img_r, img_g, img_b = extract_rgb(img)
    img_r = reduce(img_r, factor)
    img_g = reduce(img_g, factor)
    img_b = reduce(img_b, factor)
    return assemble_rbg(img_r, img_g, img_b)
```

```python
def compress_rgb(img, source_size, destination_size, step):
    img_r, img_g, img_b = extract_rgb(img)
    return [compress(img_r,source_size,destination_size,step),
        compress(img_g, source_size, destination_size, step),
        compress(img_b, source_size, destination_size, step)]
```

```python
def decompress_rgb(transformations, source_size,
    destination_size, step, nb_iter=8):
    img_r = decompress(transformations[0], source_size,
        destination_size, step, nb_iter)[-1]
    img_g = decompress(transformations[1], source_size,
        destination_size, step, nb_iter)[-1]
    img_b = decompress(transformations[2], source_size,
        destination_size, step, nb_iter)[-1]
    return assemble_rbg(img_r, img_g, img_b)
```

## 绘制结果

```python
def plot_iterations(iterations, target=None):
    # 配置绘图
    plt.figure()
    nb_row = math.ceil(np.sqrt(len(iterations)))
    nb_cols = nb_row
    # 绘图
    for i, img in enumerate(iterations):
        plt.subplot(nb_row, nb_cols, i+1)
        plt.imshow(img, cmap='gray', vmin=0, vmax=255,
            interpolation='none')
        if target is None:
            plt.title(str(i))
        else:
            # 显示均方根误差
            plt.title(str(i) + ' (' + '{0:.2f}'.format
                (np.sqrt(np.mean(np.square(target - img)))) + ')')
        frame = plt.gca()
        frame.axes.get_xaxis().set_visible(False)
        frame.axes.get_yaxis().set_visible(False)
    plt.tight_layout()
```

## 参数

```python
directions = [1, -1]
angles = [0, 90, 180, 270]
candidates = list(zip(directions, angles))
```

## 灰度图像测试

```
⇒ Import["M:\me.jpg"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_85_0.png)

图 1.79 待压缩的图像

```
⇒ ImageData[%]//Dimensions
⇐ {256,256,3}
```

## 1.7 分形压缩

值域图像块：8×8，定义域图像块：4×4，迭代次数：8

```python
def test_greyscale():
    img = mpimg.imread('M:\me.jpg')
    img = get_greyscale_image(img)
    img = reduce(img, 4)
    plt.figure()
    plt.imshow(img, cmap='gray', interpolation='none')
    transformations = compress(img, 8, 4, 8)
    iterations = decompress(transformations, 8, 4, 8)
    plot_iterations(iterations, img)
    plt.show()
```

```python
test_greyscale()
```

结果如图 1.80 所示。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_86_0.png)

RGB 图像测试（见图 1.81）

```python
def test_rgb():
    img = mpimg.imread('M:\me.jpg')
    img = reduce_rgb(img, 4)
    transformations = compress_rgb(img, 8, 4, 8)
    retrieved_img = decompress_rgb(transformations, 8, 4, 8)
    plt.figure()
    plt.subplot(121)
    plt.imshow(np.array(img).astype(np.uint8),
               interpolation='none')
    plt.subplot(122)
    plt.imshow(retrieved_img.astype(np.uint8),
               interpolation='none')
    plt.show()
```

```python
test_rgb()
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_87_0.png)

⇒ cimg=

使用低通滤波器可以稍微改善此结果（见图 1.82）

```
⇒ LowpassFilter[cimg, 0.99]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_87_1.png)

⇐

### 1.7.4 加速分形码本计算

如果我们只使用*定义域块中的一些代表性元素*，而不是全部原始元素，就可以改进分形码本的计算。一种可能的解决方案是对原始定义域块进行*聚类*，并仅考虑聚类的中心元素。不言而喻，质量将无法与使用原始定义域块时相比。计算时间和解码质量之间需要权衡。在这种情况下，解码算法也需要进行一些修改。

另一种可能性是采用*通过神经网络进行无监督聚类*，并使用码本向量作为新定义域块中的元素。

总而言之，应用这些技术有时可以将计算速度提高两个数量级。

作为一个*说明性示例*，压缩了一张 128×128 的灰度图像（图 1.83）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_88_0.png)

图 1.83 128×128 的原始灰度图像（值域图像）

```
⇒ R=ImageData[imgR];
⇒ Dimensions[R]
⇐ {128,128}
```

图像块的大小为 4×4，因此值域块的数量为 32×32 = 1024，见图 1.84。

```
⇒ imgRP=ImagePartition[imgR,4];
⇒ Grid[imgRP, Spacings → {0.8, 0.1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_88_1.png)

图 1.84 自编码器的编码器部分

```
⇒ RP=Flatten[Table[ImageData[imgRP[[i,j]]],{i,1,32},{j,1,32}],1];
⇒ Length[RP]
⇐ 1024
```

定义域图像大小为 64×64，见图 1.85，定义域块中的块数量为 16×16 = 256，见图 1.86。

```
⇒ imgD=ImageResize[imgR,{64,64}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_89_0.png)

图 1.85 64×64 的定义域图像

```
⇒ imgDP=ImagePartition[imgD,4];
⇒ Grid[imgDP, Spacings → {0.8, 0.1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_89_1.png)

图 1.86 原始定义域块

```
⇒ DP=Flatten[Table[ImageData[imgDP[[i,j]]],{i,1,16},{j,1,16}],1];
⇒ Length[DP]
⇐ 256
```

为了将定义域块的数量从 256 减少到 5，采用了*聚类*方法，并将聚类的中心视为修改后定义域块的元素。这意味着编码过程中原本的 1024×256 = 262 144 个计算周期可以减少到 1024×5 = 5120 个周期。

```
⇒ clusters=FindClusters[DP,5,PerformanceGoal → "Quality"];
⇒ Length[clusters]
⇐ 5
```

缩减后定义域块的五个元素的图像矩阵，

```
⇒ centers=Map[Mean[#]&,clusters];
⇒ Map[TableForm[#]&,centers]
⇐ { 0.422460  0.412478  0.413119  0.413155
    0.431943  0.412299  0.404777  0.429162
    0.423922  0.418004  0.418966  0.439929
    0.445954  0.451266  0.462888  0.473939 ,

    0.148366  0.155065  0.138235  0.251144
    0.143954  0.136928  0.131046  0.236765
    0.133660  0.127124  0.142157  0.226797
    0.160294  0.140686  0.132353  0.210784 ,

    0.681618  0.692927  0.706583  0.716352
    0.687535  0.713725  0.720483  0.727556
    0.692787  0.713796  0.718943  0.720483
    0.706583  0.723284  0.719083  0.713235 ,

    0.774292  0.736383  0.682353  0.606536
    0.748148  0.667102  0.593028  0.525054
    0.492810  0.382135  0.373856  0.335512
    0.367756  0.280610  0.302397  0.281917 ,

    0.074510  0.058823  0.027451  0.427451
    0.776471  0.384314  0.019608  0.392157
    0.984314  0.988235  0.764706  0.674510
    0.952941  0.964706  0.980392  0.980392 }
```

现在，模块也需要稍作修改，即

```
⇒ RangeBlockes[imgR_]:=Module[{imgRP,RP},
    imgRP=ImagePartition[imgR, 4];
    RP=Flatten[Table[ImageData[imgRP[[i,j]]],{i,1,32},{j,1,32}],1]];

⇒ DomainBlockes[imgR_]:=Module[{imgD,imgDP,DP},
        imgD=ImageResize[imgR,{64,64}];
    imgDP=ImagePartition[imgD, 4];
    DP=Flatten[Table[ImageData[imgDP[[i,j]]],{i,1,16},{j,1,16}],1]];
```

## 1 降维

```mathematica
BestDomain[Ri_, DP_] := Module[{sD, sG, j, minD, s1, smin, sindex, best},
    sD = {};
    Do[sG = Norm[α DP[[j]] + t IdentityMatrix[4] - Ri];
       minD = FindMinimum[{sG, 0. ≤ α ≤ 1., -255. ≤ t ≤ 255.},
         {{α, 0.5}, {t, 0.}}, MaxIterations → 15] // Quiet;
       AppendTo[sD, minD], {j, 1, 5}];
    s1 = Map[First[#] &, sD];
    smin = Min[s1];
    sindex = Position[s1, n_ /; n == smin] // Flatten;
    best = sD[[First[sindex]]];
    {First[sindex], {α, t} /. best[[2]]}]
]
```

即便如此，计算分形码本仍然耗时很长，这本可以通过并行计算来缩短，

```mathematica
RP0 = RP; DP0 = centers;
FractalCodeBook[RP_, DP_, n1_, n2_] :=
    ParallelMap[BestDomain[#, DP] &, RP[[n1 ;; n2]]]
DistributeDefinitions[BestDomain, RP0, DP0]
AbsoluteTiming[s = FractalCodeBook[RP0, DP0, 1, 1024];]
(* {1332.06, Null} *)
```

得到匹配对、最优对之后，就得到了距离图像的分形码本，

```mathematica
S = Map[Flatten[#] &, s];
```

现在我们可以使用这些最优参数对集合来重建距离图像。让我们从一个随机生成的像素图像开始。

```mathematica
SeedRandom[1234];
imgRN = Image[Table[RandomReal[], {i, 1, 128}, {j, 1, 128}]];
```

然而，解码模块也必须进行修改。理论上，我们应该在解码循环的每一步都进行聚类，以找到实际迭代图像的实际聚类中心。为了避免这种情况，我们使用了最接近固定中心的当前小块（4×4）进行变换。不言而喻，这一操作进一步降低了编码图像的质量。为了补偿这种负面影响，我们在每个迭代步骤中都使用了全局非线性滤波器。

```mathematica
FractalDecoding[img0_, FCB_, m_] :=
    Module[{S, u, imgR, imgDP0, DP0, RP1, ImageRP1, k, i1, j1, j, z},
      S = {img0};
      Do[u = Last[S];
         imgR = ImageResize[u, {64, 64}];
         imgDP0 = ImagePartition[imgR, 4];
         DP0 = Flatten[Table[ImageData[imgDP0[[i1, j1]]],
           {i1, 1, 16}, {j1, 1, 16}], 1];
         RP1 = {};
         Do[AppendTo[RP1,
           FCB[[j, 2]] Flatten[Nearest[DP0, centers[[FCB[[j, 1]]]]], 1] +
           FCB[[j, 3]] IdentityMatrix[4]], {j, 1, 1024}];
         z = ImageAssemble[Partition[Map[Image[#] &, RP1], 32]];
         ImageRP1 = NonlocalMeansFilter[z, 1.5, 0.07, 4];
         AppendTo[S, ImageRP1], {k, 1, m}];
      S]
```

让我们使用新的解码模块，结果如图 1.87 所示。

```mathematica
z = FractalDecoding[imgRN, S, 6];
g = GraphicsGrid[Partition[z, 3]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_92_0.png)

质量远非完美，但计算量已从二十五万次循环减少到五千次。此外，图像可以稍微锐化一些，这能提供稍好的质量。要比较原始图像和解码后的图像，请参见图 1.88。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_92_1.png)

## 1.8 降维方法比较

### 1.8.1 图像质量度量

比较复原结果需要一种图像质量度量。两种常用的度量是均方误差和峰值信噪比。两幅图像 $g(x,y)$ 和 $f(x,y)$ 之间的均方误差（MSE）为：

$$e_{MSE} = \frac{1}{MN} \sum_{n=1}^{N} \sum_{m=1}^{M} \left( f(x,y) - g(x,y) \right)^2$$

均方误差的一个问题是它强烈依赖于图像的强度缩放。峰值信噪比（PSNR）通过根据图像范围缩放 MSE 来避免这个问题：

$$PSNR = -10 \log_{10} \frac{e_{MSE}}{S^2}$$

其中 $S$ 是最大像素值。PSNR 以分贝（dB）为单位。PSNR 度量也并非理想，但被广泛使用。其主要缺点是信号强度被估计为 $S^2$，而不是图像的实际信号强度。PSNR 是比较同一图像复原结果的良好度量，但不同图像之间的 PSNR 比较是没有意义的。一幅 PSNR 为 20 dB 的图像可能看起来比另一幅 PSNR 为 30 dB 的图像好得多。图 1.89 展示了不同图像质量的 PSNR，

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_93_0.png)

MSE 和 PSNR 是在量化（即浮点像素值转换为整数）之后、但在强度范围裁剪之前计算的。对于 RGB 图像，我们考虑像素 RGB 强度向量的范数。

### 1.8.2 比较不同图像

如前所述，PSNR 适合比较复原结果，但比较不同图像则没有意义。为此，我们使用 *Mathematica* 的内置函数来计算两幅图像之间的距离（图 1.90）。

可以使用不同的距离度量，这里我们使用基于 *256-bin* 直方图的归一化差异图像熵。

这种度量最初是为灰度图像开发的。一种直观的方法是将图像视为像素袋并计算

$$H = -\sum_k p_k \log_2(p_k)$$

其中 $k \in K$ 是灰度级数，$p_k$ 是与灰度级 $k$ 相关的概率。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_94_0.png)

```mathematica
ImageDistance[
    im1, im2, DistanceFunction -> "DifferenceNormalizedEntropy"]
(* 0.966133 *)
```

### 1.8.3 Mandala 的压缩

我们将比较两种方法，即主成分分析（PCA）和离散小波变换（DWT）压缩方法。由于计算时间可以忽略不计，我们将考虑不同压缩比下的图像质量。

所考虑的图像是一个曼陀罗，见图 1.91。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_94_1.png)

#### PCA 方法

图像的大小

```mathematica
data = ImageData[img]; data // Dimensions
(* {338, 338, 3} *)
```

元素的数量，

```mathematica
vector = Flatten[data]; Dimensions[vector]
(* {342732} *)
```

让我们进行分区

```mathematica
dvector = Partition[vector, 338];
```

338 个长度为 338 的向量将被缩减为 338 个长度为 85 的向量，这对应于约 75% 的压缩率，因为 1 – 85/338 ~0.75。让我们使用内置函数，

```mathematica
decoder = DimensionReduction[dvector, 85,
    Method → "PrincipalComponentsAnalysis", TargetDevice → "GPU"];
```

应用解码器函数，

```mathematica
reduced = decoder[dvector];
```

我们得到缩减后的数据集，

```mathematica
Dimensions[reduced]
(* {1014, 85} *)
```

重建（解码）可以这样进行

```mathematica
reconstructed = decoder[reduced, "OriginalVectors"];
```

重建数据集的大小，

```mathematica
Dimensions[reconstructed]
(* {1014, 338} *)
```

将元素组织成彩色图像数据结构

```mathematica
datarec = Partition[Partition[Flatten[reconstructed], 3], 338];
datarec // Dimensions
(* {338, 338, 3} *)
```

然后是重建的图像，见图 1.92。

```mathematica
img75 = Image[datarec]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_96_0.png)

让我们计算 PSNR 值。计算 PSNR 的函数见第 1.7.2 节，

```mathematica
PSNR[data100_, datacomp_, n_, m_] := Module[{d1, d2, eMSE, S, i, j},
  d1 = Flatten[Table[Norm[data100[[i, j]]], {i, 1, n}, {j, 1, m}]];
  d2 = Flatten[Table[Norm[datacomp[[i, j]]], {i, 1, n}, {j, 1, m}]];
  eMSE = Total[MapThread[(#1 - #2)^2 &, {d1, d2}]]/n/m;
  S = Max[Join[d1]];
  -10 Log[10, eMSE/S^2]];
PSNR[data, datarec, 338, 338]
(* 33.0012 *)
```

我们可以通过内置的计算图像距离函数来比较原始图像和重建图像，见第 1.7.2 节，

```mathematica
ImageDistance[img, img75, DistanceFunction -> "DifferenceNormalizedEntropy"]
(* 0.643046 *)
```

对于约 94% 的压缩率，也可以进行类似的计算。

#### 离散小波变换

75% 压缩率下的相应小波压缩，

```mathematica
dwd = DiscreteWaveletTransform[img, DaubechiesWavelet[4], 1];
```

为了获得残差图像的精美图像，我们可以引入以下函数，

```mathematica
imgFunc[img_, {___, 1 | 2 | 3}] := Composition[Sharpen[#, 0.5] &, ImageAdjust[#, {0, 1}] &, ImageAdjust, ImageApply[Abs, #1] &][img]
imgFunc[img_, wind_] := Composition[ImageAdjust, ImageApply[Abs, #1] &][img]
```

然后是图像框，见图 1.93。

```mathematica
WaveletImagePlot[dwd, Automatic, imgFunc[#1, #2] &, BaseStyle -> Red, ImageSize -> 338]
```

## 第2章
分类

机器学习分类是帮助机器检测数据中的模式，并基于这些通过算法学习到的模式进行预测的不同算法。

机器学习的算法类别包括监督学习、无监督学习和强化学习。机器学习分类属于监督学习范畴。这种方法的主要优势在于它使用带标签的数据集来训练算法。

由于机器学习能独立确定新数据何时输入系统，并根据分类确定数据输入与输出之间的关系，系统会根据其检测到的模式持续自我更新。最重要的技术分别通过Python和Mathematica代码进行演示。

## 2.1 K-近邻分类

#### 基本理论

K-近邻分类是最简单的、纯粹由数据驱动的算法，可用于分类或回归任务。在地球科学文献中，它被称为Voronoi多边形，而在数值模拟中，则被称为Dirichlet单元（Müller and Guido 2017）。

要将其用于分类，需要将一组现有的示例数据标记为训练集，其中所有数据的类别都是已知的。每当给出一个没有标签的新数据点时，它会与已标记的现有数据点进行比较，然后选取最相似（根据给定度量最接近）的数据点（即最近邻），并考虑它们的标签。我们查看已知数据集中最相似的前$k$个数据点；这就是$k$的来源（$k$通常是一个小于20的整数）。最后，对这$k$个最相似的数据点进行多数投票，这个多数结果将成为被要求分类的数据的新类别，参见图2.1。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_101_0.png)

通常，$k$是一个需要自适应调整的超参数，它取决于数据以及数据中结构的存在。寻找$k$最优值的常用方法是使用交叉验证过程。在n折交叉验证中，原始训练数据集被划分为n个子集。在一个特殊情况下（留一法），从原始数据集中选择一个单独的观测点作为验证点。从n个子集中选取一个作为验证数据来测试模型，其余的n-1个子集用作训练数据。计算验证误差，该过程重复n次，平均验证误差用作指定参数$k$的单次交叉验证误差估计。该过程针对不同的调整参数$k$值重复进行，选择提供最低交叉验证误差的模型作为最优（$k$）模型。

该算法的优点是精度高、对异常值不敏感，并且对数据没有特殊假设。然而，它计算成本高且需要大量内存。

### 2.1.1 小型数据集

作为第一个例子，我们考虑来自Python mglearn包的一个小型数据集。对于Mathematica，我们可以将数据写入一个ASCII文件（Navlani 2018）。

要在Mathematica中使用Python，我们启动一个Python会话，

```
⇒ session=
    StartExternalSession[<|"System" → "Python",
    "Version" → "3.5.4","Executable" →
    "C:\Users\Ben\AppData\Local\Programs\Python\Python35\n    python.exe"|>]//Quiet

⇐ ExternalSessionObject[
```

重建的图像（图1.94），

```
⇒ img75W=dwd[{{0}},
    {"Rules", "Inverse", "Image"}][[1,2]]//RemoveBackground
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_97_1.png)

图1.94 DWT的重建图像

让我们计算图像质量指标，

```
⇒ PSNR[data, ImageData[img75W], 338, 338]
⇐ 16.054
```

以及

```
⇒ ImageDistance[
    img, img75W, DistanceFunction → "DifferenceNormalizedEntropy"]
⇐ 0.484494
```

对于约94%的压缩率也可以进行类似的计算。表1.1显示了不同压缩方法在不同压缩比下产生的图像。该表表明PCA方法优于DWT。

### 表1.1 比较压缩图像

| 方法 | 压缩75% | 压缩94% |
| :--- | :--- | :--- |
| PCA | ![image](image1) | ![image](image2) |
| DWT | ![image](image3) | ![image](image4) |

这个结论可以通过PSNR值来验证——更高的值表示更好的质量，然而图像距离的值与此陈述相矛盾（表1.2）。这并不奇怪，因为熵对于彩色（多通道）图像来说并不是完美的度量标准。

### 表1.2 比较压缩图像的质量

| 方法 | 压缩率 | PSNR | 图像距离 |
| :--- | :--- | :--- | :--- |
| PCA | 75 | 33 | 0.64 |
| DWT | 75 | 16 | 0.48 |
| PCA | 94 | 22 | 0.71 |
| DWT | 94 | 15 | 0.52 |

## 参考文献

Agutu NO, Awange JL, Zerihun A, Ndehedehhe CE, Kuhn M, Fukuda Y (2017) Assessing multi-satellite remote sensing, reanalysis, and land surface models’ products in characterizing agricultural drought in East Africa. Remote Sens Environ 194:287–302. https://doi.org/10.1016/j.rse.2017.03.041

Agutu NO, Awange JL, Ndehedehhe C, Kirimi F, Kuhn M (2019) GRACE-derived groundwater changes over Greater Horn of Africa: temporal variability and the potential for irrigated agriculture. Sci Total Environ. https://doi.org/10.1016/j.scitotenv.2019.07.273

Antonov A (2016) Independent Component Analysis Mathematica package, source code Mathematica for Prediction at GitHub package IndependentComponentAnalysis.m. https://raw.githubusercontent.com/antononcube/MathematicaForPrediction/master/IndependentComponentAnalysis.m

Anyah RO, Forootan E, Awange JL, Khaki M (2018) Understanding linkages between global climate indices and terrestrial water storage changes over Africa using GRACE products. Sci Total Environ 635:1405–1416. https://doi.org/10.1016/j.scitotenv.2018.04.159

Awange JL, Anwar AHMF, Forootan E, Nikraz H, Khandu, Walker J (2017) Enhancing civil engineering surveying learning through workshops. J Survey Eng. https://doi.org/10.1061/(ASCE)SU.1943-5428.0000211

Awange JL, Forootan E, Kuhn M, Kusche J, Heck B (2014) Water storage changes and climate variability within the Nile Basin between 2002 and 2011. Adv Water Resour 73:1–25. https://doi.org/10.1016/j.advwatres.2014.06.010

Awange JL, Khandu, Forootan E, Schumacher M., Heck B (2016) Exploring hydro-meteorological drought patterns over the Greater Horn of Africa (1979-2014) using remote sensing and reanalysis products. Adv Water Resour 94:45–59. https://doi.org/10.1016/j.advwatres.2016.04.005

Awange JL, Saleem A, Sukhadiya R, Ouma YO, Hu K (2019) Physical dynamics of Lake Victoria over the past 34 years (1984–2018): is the lake dying? Sci Total Environ. https://doi.org/10.1016/j.scitotenv.2018.12.051

Baeriswyl PA, Rebetez M (1997) Regionalization of precipitation in Switzerland by means of principal component analysis. Theoret Appl Climatol 58(1–2):31–41

Forootan E (2016) Statistical signal decomposition techniques for analyzing time-variable satellite gravity data. Dissertation, DGK Reihe C Heft No 763. Munchen

Grafarend EW, Awange JL (2003) Nonlinear analysis of the three-dimensional datum transformation (conformal group C7). J Geodesy 76:66–76. https://doi.org/10.1007/s00190-002-0299-9

Haroon MA, Rasul G (2009) Principal component analysis of summer rainfall and outgoing long-wave radiation over Pakistan. Pak J Meteorol 5(10)

Hyvärinen A, Oja E (1997) A fast fixed-point algorithm for independent component analysis. Neural Comput 9(7):1483–1492

Hyvärinen A, Oja E (2000) Independent component analysis: algorithms and applications. Neural Netw 13(4–5): 411–430. https://www.cs.helsinki.fi/u/ahyvarin/papers/NN00new.pdf

Hu K, Awange JL, Forootan E, Goncalves RM, Fleming K (2017) Hydrogeological characterization of groundwater over Brazil using remotely sensed and model products. Sci Total Environ 599:372–386. https://doi.org/10.1016/j.scitotenv.2017.04.188

Jolliffe TI, Cadima J (2016) Principal component analysis: a review and recent developments. Philos Trans A Math Phys Eng Sci 374(2065). https://doi.org/10.1098/rsta.2015.0202

Martín-Clemente R, Hornillo-Mellado S (2006) Image processing using ICA: a new perspective. IEEE MELECON 2006, May 16-19, Benalmádena (Málaga), Spain, pp 502–505. https://people.math.carleton.ca/~smills/2014-15/STAT5703-inter%202015/Pdf%20Notes/01653148-ICAonImage.pdf

Preisendorfer RW (1988) Introduction. In. C. Mobley (ed) Principal component analysis in meteorology and oceanography. Elsevier, Amsterdam, pp 1–9

Treadway A (2018) What is Independent Component Analysis (ICA)? in R-bloggers. https://www.r-bloggers.com/ica-on-images-with-python/

## 2.1 K近邻分类

待分类的数据元素由二维向量表征。

然而，如果文件较短，我们不会将数据写入文件。这些元素的标签为：

```
y = {1,0,1,0,0,1,1,0,1,1,1,1,0,0,1,1,1,0,0,1,0,0,0,0,1,0}
```

这意味着我们有两个类别。让我们可视化这些数据，参见图2.2。

```
class1 = Pick[X, y, 0];
class2 = Pick[X, y, 1];
p0 = ListPlot[{class1, class2}, PlotStyle -> {Green, Red}, Frame -> True,
    Axes -> None, PlotMarkers -> {Automatic, Medium}, AspectRatio -> 1]
```

图2.2 小型数据集

让我们首先使用 *Mathematica* 进行分类。

## Mathematica

我们为 *Mathematica* 准备数据，格式为 元素 → 标签：

```
trainingData = Thread[X -> y];
```

首先，我们使用穷举搜索技术（“扫描”）在整个数据集上采用 $k=1$ 近邻：

```
c1 = Classify[trainingData, Method -> {"NearestNeighbors", "NeighborsNumber" -> 1, "NearestMethod" -> "Scan"}];
```

结果如图2.3所示。

```
p1 = Show[{DensityPlot[c1[{u, v}], {u, 7.5, 12}, {v, -1, 6}, ColorFunction -> "CMYKColors"], p0}]
```

让我们研究近邻数量对分类质量的影响。我们将考虑 $k=3$ 和 $k=9$ 个近邻。

```
c3 = Classify[trainingData, Method -> {"NearestNeighbors", "NeighborsNumber" -> 3, "NearestMethod" -> "Scan"}];
```

```
c9 = Classify[trainingData, Method -> {"NearestNeighbors", "NeighborsNumber" -> 9, "NearestMethod" -> "Scan"}];
```

结果如图2.4所示。

```
p3 = Show[{DensityPlot[c3[{u, v}], {u, 7.5, 12}, {v, -1, 6}, ColorFunction -> "CMYKColors"], p0}];
```

```
p9 = Show[{DensityPlot[c9[{u, v}], {u, 7.5, 12}, {v, -1, 6}, ColorFunction -> "CMYKColors"], p0}];
```

```
GraphicsGrid[{{p3, p9}}]
```

我们可以将数据元素的标签与使用不同近邻数量的方法提供的标签进行比较。k = 1 时给出了最佳结果。

```
y1 = Map[c1[#]&, X]
{1,0,1,0,0,1,1,0,1,1,1,1,0,0,1,1,1,0,0,1,0,0,0,1,0}
y3 = Map[c3[#]&, X]
{1,0,1,0,1,1,1,0,1,1,1,0,0,0,1,1,1,0,0,1,0,0,0,1,0}
y9 = Map[c9[#]&, X]
{1,0,1,0,1,1,1,0,1,1,1,0,0,0,1,1,1,0,0,1,0,0,0,1,0}
```

误差的范数为：

```
Norm[y - y1]
0
Norm[y - y3]
√2
Norm[y - y9]
√2
```

这个结果表明，k = 1 是最佳解决方案。然而，第三种（k = 9）似乎更稳健，因为不同的数据元素远离两个类别的边界，因此这种配置对特征向量的测量误差不那么敏感。

## Python

让我们使用 Python 来实现 k = 1：

```
from sklearn.neighbors import KNeighborsClassifier
clf = KNeighborsClassifier(n_neighbors=1).fit(X, y)
prediction = clf.predict(X)
prediction
```

```
{1,0,1,0,0,1,1,0,1,1,1,1,0,0,1,1,1,0,0,1,0,0,0,0,1,0}
yP1 = prediction;
```

然后计算误差向量：

```
Norm[y - yP1]
0
```

我们得到了相同的结果。

在这个例子中只使用了训练集。现在让我们也使用一个测试集，以检查我们分类器的泛化能力。这在 *Python* 中很容易实现。

```
from sklearn.model_selection import train_test_split
X, y = mglearn.datasets.make_forge()
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0)
```

整个数据集已被随机分割。

```
X_train
{{8.9223,-0.639932},{8.73371,2.49162},{9.32298,5.09841},
{7.99815,4.85251},{11.033,-0.168167},{9.17748,5.09283},
{11.564,1.33894},{9.15072,5.49832},{8.3481,5.13416},
{11.9303,4.64866},{8.10623,4.28696},{8.67495,4.47573},
{9.67285,-0.202832},{9.50169,1.93825},{8.69289,1.54322},
{9.96347,4.59677},{9.50049,-0.264303},{9.25694,5.13285},
{8.68937,1.4871}}
Xtrain = X_train;
```

```
X_test
{{11.5416,5.21116},{10.0639,0.990781},{9.49123,4.33225},
{8.18378,1.29564},{8.30989,4.80624},{10.2403,2.45544},
{8.34469,1.63824}}
Xtest = X_test;
```

```
y_train
{0,0,1,1,0,1,0,1,1,1,0,1,0,0,0,1,0,1,0}
ytrain = y_train;
```

```
y_test
{1,0,1,0,1,1,0}
ytest = y_test;
```

因此，我们现在训练集中有19个元素，测试集中有7个元素。

## Mathematica

现在使用训练集，我们创建一个具有3个近邻的分类器。

```
trainingData = MapThread[#2 -> #1&, {ytrain, Xtrain}];
ctrained = Classify[trainingData, Method -> {"NearestNeighbors",
    "NeighborsNumber" -> 3, "NearestMethod" -> "Scan"}];
```

在训练数据上测试分类器：

```
ctraining = ClassifierMeasurements[ctrained, trainingData]
```

```
ClassifierMeasurementsObject[...]
```

分类器在训练集上的准确率：

```
ctraining["Accuracy"]
0.947368
```

混淆矩阵显示了被错误分类的元素数量作为非对角线元素，参见图2.5。

```
ctraining["ConfusionMatrixPlot"]
```

现在让我们看看未参与训练过程的测试集的相同统计数据。

```
testingData = MapThread[#2 -> #1&, {ytest, Xtest}];
ctest = ClassifierMeasurements[ctrained, testingData]
```

```
ClassifierMeasurementsObject[...]
```

测试集的准确率如图2.6所示：

```
ctest["Accuracy"]
0.857143
ctest["ConfusionMatrixPlot"]
```

图2.6 测试集的混淆矩阵

## Python

训练分类器（Groswami 2018）：

```
from sklearn.neighbors import KNeighborsClassifier
clf = KNeighborsClassifier(n_neighbors=3).fit(X_train, y_train)
```

在训练集上的预测结果：

```
prediction = clf.predict(X_train)
prediction
```

```
{0,0,1,1,0,1,0,1,1,1,1,1,0,0,0,1,0,1,0}
```

可以看到只有一个元素被错误分类。

```
ytrain
{0,0,1,1,0,1,0,1,1,1,1,0,1,0,0,0,1,0,1,0}
```

在测试集上的预测结果：

```
prediction = clf.predict(X_test)
prediction
```

```
{1,0,1,0,1,0,0}
```

```
ytest
{1,0,1,0,1,1,0}
```

同样，只有一个元素被错误分类。准确率也可以像在 *Mathematica* 中那样类似地计算。

训练集上的准确率：

```
print("Test set score: {:.2f}".format(clf.score(X_train, y_train)))
```

```
print("Test set score: {:.2f}".format(clf.score(X_test, y_test)))
Test set score: 0.86
```

两种代码提供了相同的结果。

### 2.1.2 空置地与住宅用地

有两类RGB图像，分别是空置地和住宅用地，参见图2.7和图2.8。

### 空置地

### 住宅区

我们希望设计一个K近邻分类器，将图像分为这两类，即空置地或住宅区。从图像中可以看出，这个分类问题并非易事。这些图像是不同尺寸的RGB图像。将这些图像作为名义数据转换为数值数据的特征向量是合理的。可以使用第1章讨论的降维方法之一。对于两个类别（空置地和住宅用地），训练集中有12张图像，测试集中有4张图像。采用自编码将图像转换为大小为64个元素的特征向量。

让我们创建训练数据：

```
lands = Join[vacant, residential];
```

由于它们具有不同的原始尺寸，我们将其尺寸统一为256×256：

```
landsReduced = Map[ImageResize[#, {256, 256}]&, lands];
```

现在，我们可以减小数据尺寸。在这里，需要在尺寸和保留特征特性之间进行权衡。我们这里使用的特征提取方法是 *t-SNE（t分布随机邻域嵌入）* 方法，它需要大量计算，因此我们使用GPU（图形处理单元）而不是CPU（中央处理单元）：

```
reduced = DimensionReduce[landsReduced, 64, Method -> "TSNE",
    TargetDevice -> "GPU"];
```

因此我们有32个大小为64的向量：

```
Dimensions[reduced]
{32, 64}
```

空置地图像的向量为：

```
V = Take[reduced, {1, 16}];
```

类似地，住宅区图像的向量为：

```
R = Take[reduced, {17, 32}];
```

让我们将空置地标记为0，住宅用地标记为1：

```
yV = Table[0, {i, 1, 16}];
yR = Table[1, {i, 1, 16}];
```

为了训练，我们从两个类别中随机选择12个特征向量：

```
SeedRandom[1035];
VTR = RandomSample[V, 12];
RTR = RandomSample[R, 12];
```

剩余的向量代表测试集：

```
VTE = Complement[V, VTR];
RTE = Complement[R, RTR];
```

然后是训练集：

```
Xtrain = Join[VTR, RTR];
```

相应的标签：

```
ytrain = Join[Table[0, {i, 1, 12}], Table[1, {i, 1, 12}]]
```

## 2.1 K-近邻分类

类似地，测试集，

```
Xtest = Join[VTE, RTE];
```

对应的标签，

```
ytest = Join[Table[0, {i, 1, 4}], Table[1, {i, 1, 4}]]
```

让我们将这些集合保存为*Python*的*mtx*文件，

```
Export["G:\\Xtrain.mtx", Xtrain];
Export["G:\\Xtest.mtx", Xtest];
Export["G:\\ytrain.mtx", {ytrain}];
Export["G:\\ytest.mtx", {ytest}];
```

现在，数据准备完成后，让我们开始分类。

## *Mathematica*

使用*k = 1*个邻居进行训练过程，

```
trainingData = MapThread[#1 -> #2 &, {Xtrain, ytrain}];
AbsoluteTiming[c = Classify[trainingData,
    Method -> {"NearestNeighbors", "NeighborsNumber" -> 1}];]
```

检查训练集上的准确率，见**图 2.9**

```
ctraining = ClassifierMeasurements[c, trainingData]
```

```
ctraining["Accuracy"]
```

```
ctraining["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_110_0.png)

图 2.9 *k = 1*时训练集的混淆矩阵

训练集上的误差，

```
yTR = Map[c[#] &, Xtrain]
```

```
Norm[yTR - ytrain]
```

让我们检查分类器在测试集上的准确率和混淆矩阵（见图 2.10），

```
testingData = MapThread[#1 -> #2 &, {Xtest, ytest}];
ctest = ClassifierMeasurements[c, testingData]
```

```
ctest["Accuracy"]
```

```
ctest["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_111_0.png)

图 2.10 *k = 3*时测试集的混淆矩阵

```
yTE = Map[c[#] &, Xtest]
```

```
Norm[yTE - ytest]
```

表 2.1 显示了不同邻居数量下的结果。

表 2.1 *Mathematica*的结果

| 邻居数 | 时间 [秒] | 训练集准确率 | 测试集准确率 |
| :--- | :--- | :--- | :--- |
| 1 | 0.78 | 1.00 | 1.00 |
| 2 | 0.80 | 0.92 | 0.88 |
| 3 | 0.76 | 0.88 | 0.88 |
| 4 | 0.86 | 0.83 | 0.75 |

## Python

```python
import numpy as np
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

训练的输入数据

```python
Xtrain = mmread('G:\\Xtrain.mtx')
y = mmread('G:\\ytrain.mtx')
ytrain = y[0]
```

训练过程

```python
from sklearn.neighbors import KNeighborsClassifier
clf = KNeighborsClassifier(n_neighbors=1).fit(Xtrain, ytrain)
```

训练集上的预测准确率

```python
prediction = clf.predict(Xtrain)
prediction
```

训练集上的误差

```python
Norm[ytrain - prediction]
```

训练集上的准确率

```python
print("Training set score: {:.2f}".format(clf.score(Xtrain, ytrain)))
```

Training set score: 1.00

测试集上的误差

```python
Xtest = mmread('G:\\Xtest.mtx')
y = mmread('G:\\ytest.mtx')
ytest = y[0]
```

```python
prediction = clf.predict(Xtest)
prediction
```

```python
Norm[prediction - ytest]
```

测试集上的准确率

```python
print("Test set score: {:.2f}".format(clf.score(Xtest, ytest)))
```

Test set score: 1.00

备注

*Mathematica*和*Python*给出了相同的结果。应该记住，由于训练集和测试集的元素是随机选择的，因此新运行的结果可能不同。

## 2.2 逻辑回归

### 基本理论

让我们考虑一个由向量 $z_i = \{x_1, x_2, \dots, x_m\}$ 表征并标记为 $y_i$ 的元素。逻辑回归可以被视为一种特殊的浅层神经网络，其中激活函数是sigmoid函数，见图 2.11 (Brownlee 2016)。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_113_0.png)

sigmoid函数的输出可以解释为特定样本属于类别1的概率，

$$\phi(z_i) = \frac{1}{1 + \text{Exp}(-z)} = P(y = 1 | z : w).$$

给定其由权重 $w$ 参数化的特征向量 $z$。由于该方法本质上是一种二元分类技术，有时会添加一个阈值函数（单位阶跃或Heaviside）。代价函数是对数似然函数，需要最大化以获得最优权重，

$$\mathcal{L}(w) = \ln L(w) = \sum_{i=1}^{n} \left[ y_i \ln(\phi(z_i)) + (1 - y_i) \ln(1 - \phi(z_i)) \right].$$

在*Mathematica*和*Python*中，目标函数可以通过L1和L2正则化项进行扩展，

$$\mathcal{L}_R(w) = \ln L(w) + \lambda_1 \sum_{i=1}^{n} |w_i| + \frac{\lambda_2}{2} \sum_{i=1}^{n} w_i^2.$$

其中 $\lambda_i$ 是正则化参数 (Prince 2012)。

*备注*
基本思想仅适用于二元分类。然而，有可能将二元技术推广，例如通过多个连续步骤。该技术被称为*一对多*：假设有 $k$ 个类别，我们从两个类别开始，一个标签为1，另一个标签为(2, 3, ... $k$)，然后再次是两个类别，一个标签为2，其他标签为(3,..$k$)。
该算法的优点是计算成本低、易于实现且知识表示易于解释。然而，它容易出现准确率低的情况。
作为第一个例子，让我们考虑*Iris分类*问题。

### 2.2.1 Iris数据集

现在，我们有150个样本，两个特征：花瓣长度和花瓣宽度，以及三个目标集：Iris-setosa (0)、Iris-versicolor (1) 和 Iris-virginica (2)。让我们从*Python*开始。

## Python

让我们读取要分类的元素（$X$）及其标签（$y$），

```python
from sklearn import datasets
iris = datasets.load_iris()
```

```python
X = iris.data[:, [2, 3]]
y = iris.target
```

将 $X$ 保存为*Mathematica*的文件，

```python
import numpy as np
```

```python
np.savetxt('M:\\dataX.txt', X, fmt='%.2e')
```

训练*Python*回归器，

```python
from sklearn.linear_model import LogisticRegression
lr = LogisticRegression(C=100.0, random_state=1).fit(X, y)
```

*Python*的结果

```python
lr.predict(X[:150, :])
```

## 2.2 逻辑回归

```mathematica
p0 = ListPlot[{data0, data1, data2}, PlotStyle -> {Green, Blue, Red},
    Frame -> True, Axes -> None, PlotMarkers -> {Automatic},
    AspectRatio -> 0.9, FrameLabel -> {"petallength", "petal width"},
    Frame -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_116_0.png)

训练集，

```mathematica
dataTrain = Map[{#[[1]], #[[2]]} -> #[[3]] &, dataT];
```

训练过程，

```mathematica
c = Classify[dataTrain, Method -> "LogisticRegression",
    PerformanceGoal -> "Quality"];
```

然后，分类器在训练集上的准确率

```mathematica
ClassifierMeasurementsObject[...]
```

以及

```mathematica
ctraining["Accuracy"]
0.96
```

图 2.13 展示了混淆矩阵，

```mathematica
ctraining["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_117_0.png)

图 2.13 训练集的混淆矩阵

让我们可视化这三个类别，见图 2.14，

```mathematica
Show[{DensityPlot[c[{u, v}], {u, 0, 7}, {v, -1, 4.5},
    ColorFunction -> "CMYKColors", PlotPoints -> 50], p0},
  AspectRatio -> 1.2]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_117_1.png)

图 2.14 鸢尾花数据集的三个类别

分类的误差可以通过误分类元素的范数来表征

```mathematica
yP = Map[c[#] &, Join[{data0, data1, data2}]] // Flatten;
Norm[yTR - yP]
√6
```

我们得到了相同的结果。

### 2.2.2 数字识别

数字被表示为大小为 26×16 的灰度图像，像素值 ∈ [0,1]。例如，让我们考虑数字 2，

```mathematica
⇒ image = 2;
⇒ dataD = ImageData[image];
⇒ Dimensions[dataD]
⇐ {20, 16}
```

让我们可视化数字 2 的图像（图 2.15），

```mathematica
⇒ MatrixPlot[dataD]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_118_0.png)

我们的训练集是，

```mathematica
⇒ digitset =
{2 → 2, 5 → 5, 4 → 8, 0 → 0, 2 → 2, 7 → 7, 5 → 5, 1 → 1, 3 → 3,
0 → 0, 3 → 3, 9 → 9, 6 → 6, 2 → 2, 8 → 8, 2 → 2, 0 → 0, 4 → 4,
6 → 6, 1 → 1, 1 → 1, 7 → 7, 8 → 8, 5 → 5, 0 → 0, 4 → 4, 7 → 7,
4 → 6, 0 → 0, 2 → 2, 5 → 5, 3 → 3, 1 → 1, 5 → 5, 6 → 6, 7 → 7,
5 → 5, 4 → 4, 1 → 1, 9 → 9, 3 → 3, 6 → 6, 8 → 8, 0 → 0, 9 → 9,
3 → 3, 0 → 0, 3 → 3, 7 → 7, 4 → 4, 4 → 4, 3 → 3, 8 → 8, 0 → 0,
4 → 4, 1 → 1, 3 → 3, 7 → 7, 6 → 6, 4 → 4, 7 → 7, 2 → 2, 7 → 7,
2 → 2, 5 → 5, 2 → 2, 0 → 0, 9 → 9, 8 → 8, 9 → 9, 8 → 8, 1 → 1,
6 → 6, 4 → 4, 8 → 8, 5 → 5, 8 → 8, 0 → 0, 6 → 6, 7 → 7, 4 → 4,
5 → 5, 8 → 8, 4 → 4, 3 → 3, 1 → 1, 5 → 5, 1 → 1, 9 → 9, 9 → 9,
9 → 9, 2 → 2, 4 → 4, 7 → 7, 3 → 3, 1 → 1, 9 → 9, 2 → 2, 9 → 9,
6 → 6};
```

其中包含 100 个元素。

现在，为了提高泛化能力，我们在测试集之外引入了一个*验证集*。验证集将被包含在训练过程中，但其误差仅被监控，不会影响分类器的参数变化。这种技术可以阻碍过拟合，类似于正则化。我们随机选择这三个集合。

```mathematica
⇒ RandomSeed[1234];
⇒ trainingset = RandomSample[digitset, 70];
⇒ validationset = RandomSample[digitset, 15];
⇒ testset = RandomSample[digitset, 15];
```

### Mathematica

现在，使用验证集进行训练的结果，

```mathematica
⇒ logistic = Classify[trainingset, ValidationSet → validationset,
    Method → "LogisticRegression", PerformanceGoal → "Quality"]
⇐ ClassifierFunction[...]
```

在训练数据上测试分类器

```mathematica
⇒ ctraining = ClassifierMeasurements[logistic, trainingset]
⇐ ClassifierMeasurementsObject[...]
⇒ ctraining["Accuracy"]
⇐ 1.
```

混淆矩阵见图 2.16

```mathematica
⇒ ctraining["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_119_0.png)

图 2.16 训练集上的混淆矩阵

在测试数据上测试分类器

```mathematica
⇒ ctesting = ClassifierMeasurements[logistic, testset]
⇐ ClassifierMeasurementsObject[...]
⇒ ctesting["Accuracy"]
⇐ 0.866667
```

混淆矩阵（图 2.17），

```mathematica
⇒ ctesting["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_120_0.png)

图 2.17 测试集上的混淆矩阵

这里我们使用数字图像作为名义输入，没有采用数值编码。

### Python

现在我们使用 75 个元素作为训练集，25 个元素作为测试集。没有验证集。

```mathematica
⇒ Xtrain = RandomSample[digitset, 75];
⇒ Xtest = Complement[digitset, Xtrain];
```

数字图像的大小有些不同，这就是为什么我们应该使用调整大小的过程。调整大小后的灰度图像大小为 16×20。因此，我们为每个数字使用一个大小为 320 的特征向量。训练集的元素和标签（数值编码）。

```mathematica
⇒ Xtra =
    Map[Flatten[ImageData[ImageResize[#[[1]], {16, 20}]], 1] &, Xtrain];
⇒ ytra = Map[#[[2]] &, Xtrain];
```

类似地，对于测试集，

```mathematica
⇒ Xtes =
    Map[Flatten[ImageData[ImageResize[#[[1]], {16, 20}]], 1] &, Xtest];
⇒ ytes = Map[#[[2]] &, Xtest];
```

将这些数据保存给 *Python*，

```mathematica
⇒ Export["Xtest.mtx", Xtes];
⇒ yy = {ytes};
⇒ Export["ytest.mtx", yy];
⇒ Export["Xtrain.mtx", Xtra];
⇒ yy = {ytra};
⇒ Export["ytrain.mtx", yy];
```

表示数字图像的大小为 320 的特征向量，

```mathematica
⇒ Xtra // Dimensions
<= {75, 320}
```

准备读取 *.mtx 文件，

```python
import numpy as np
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

读取数据，

```python
X = mmread('Xtrain.mtx')
y = mmread('ytrain.mtx')
yy = y[0]
```

训练过程，

```python
from sklearn.linear_model import LogisticRegression
lr = LogisticRegression(C=100., random_state=1).fit(X, yy)
```

*Python* 的预测

```python
ytr = lr.predict(X)
```

```python
ytr
<= {0, 9, 7, 7, 7, 4, 1, 2, 5, 1, 1, 5, 0, 0, 1, 3, 7, 0, 1, 1, 8, 9, 8, 9, 4,
    0, 6, 5, 5, 5, 7, 3, 8, 6, 9, 8, 7, 9, 1, 9, 5, 6, 8, 6, 4, 1, 7, 2, 6, 6,
    0, 2, 2, 0, 5, 9, 1, 3, 3, 7, 4, 2, 4, 2, 5, 3, 7, 2, 8, 4, 0, 3, 5, 8, 2}
```

```mathematica
⇒ yP = %;
```

原始训练标签

```mathematica
⇒ yy
<= {0, 9, 7, 7, 7, 4, 1, 2, 5, 1, 1, 5, 0, 0, 1, 3, 7, 0, 1, 1, 8, 9, 8, 9, 4,
    0, 6, 5, 5, 5, 7, 3, 8, 6, 9, 8, 7, 9, 1, 9, 5, 6, 8, 6, 4, 1, 7, 2, 6, 6,
    0, 2, 2, 0, 5, 9, 1, 3, 3, 7, 4, 2, 4, 2, 5, 3, 7, 2, 8, 4, 0, 3, 5, 8, 2}
⇒ yT = %;
```

误差是

```mathematica
⇒ Norm[yP - yT]
<= 0
```

训练集上的准确率

```python
print("Training set score: {:.2f}".format(lr.score(X, yy)))
Training set score: 1.00
```

*Python* 在测试集上的结果，

```mathematica
Xt = mmread('Xtest.mtx')
yt = mmread('ytest.mtx')
yt
<= {4, 1, 9, 4, 9, 6, 6, 0, 7, 8, 3, 9, 6, 3, 3, 4, 6, 8, 2, 2, 3, 4, 8, 5, 0}
⇒ yT = First[%];
```

```python
yte = lr.predict(Xt)
yte
<= {4, 1, 9, 1, 9, 6, 8, 0, 7, 8, 3, 9, 6, 3, 5, 4, 1, 8, 3, 2, 3, 4, 8, 5, 4}
```

```mathematica
⇒ yP = %;
```

测试集上的误差

```mathematica
⇒ Total[MapThread[If[Abs[#1 - #2] > 0, 1, 0] &, {yT, yP}]]
<= 6
```

以百分比表示

```mathematica
⇒ 100 - 6/25 * 100
<= 76
```

使用内置函数计算测试集上的准确率

```python
print("Test set score: {:.2f}".format(lr.score(Xt, yt[0])))
Training set score: 0.76
```

*Mathematica* 提供了稍好的结果，因为它使用了验证集，而 *Python* 的参数 C=100 表示正则化，也在测试集上带来了一定的改进（Fortuner 2019）。

## 2.3 基于树的方法

### 基本理论

*决策树*是最常用的非参数分类技术之一。对于非参数模型，模型没有需要估计的参数，应用的算法占主导地位。基于数据中的特征，决策树模型学习一系列问题来推断样本的类别标签。在此过程中，数据将被依次分割，以减少由数据熵度量的数据不纯度。数据混合程度越高，熵就越高。信息增益是根据给定属性对样本进行划分所引起的熵的预期减少量。其思想是从混合类别开始，继续划分，直到每个节点达到其最纯净类别的观测值（Dangeti 2017）。

该算法的优点是计算成本低、易于实现且知识表示易于解释。然而，它容易出现准确率低的情况。

进一步的特点是：模型的形状不是预先定义的；模型根据数据拟合出最佳可能的分类。当大多数变量本质上是分类变量，并且在决策树中优雅地处理异常值和缺失值时，它能提供最佳结果。

可以通过使用权重或采用称为*随机森林方法*的*树模型集成*来提高决策树分类器的性能。

这可以被视为决策树的集成，其算法基本如下：

- 1) 从训练集中有放回地随机选择大小为 $n$ 的样本，
- 2) 执行决策树计算，
- 3) 重复步骤 1) - 2) $k$ 次，
- 4) 聚合每棵树的预测，通过多数投票分配类别标签。

*优点*：低方差、稳健的模型、对过拟合不太敏感。最重要的参数是树的数量（Skerritt 2018）。

### 2.3.1 今天打网球吗？

*解释性示例*
在下面的例子中，响应变量只有两个类别：是否打网球。当天气展望是下雨、湿度高且风力弱时，约翰会打网球吗？表 2.2 是根据不同日期记录的各种条件编制的。
以下信息可用，

## 2.3 基于树的方法

表 2.2 使用 *Mathematica* 得到的结果

| 日期 | 天气 | 湿度 | 风力 | 是否进行活动 |
|---|---|---|---|---|
| D1 | 晴天 | 高 | 弱 | 否 |
| D2 | 晴天 | 高 | 强 | 否 |
| D3 | 多云 | 高 | 弱 | 是 |
| D4 | 雨天 | 高 | 弱 | 是 |
| D5 | 雨天 | 正常 | 弱 | 是 |
| D6 | 雨天 | 正常 | 强 | 否 |
| D7 | 多云 | 正常 | 强 | 是 |
| D8 | 晴天 | 高 | 弱 | 否 |
| D9 | 晴天 | 正常 | 弱 | 是 |
| D10 | 雨天 | 正常 | 弱 | 是 |
| D11 | 晴天 | 正常 | 强 | 是 |
| D12 | 多云 | 高 | 强 | 是 |
| D13 | 多云 | 正常 | 弱 | 是 |
| D14 | 雨天 | 高 | 强 | 否 |

*特征* $\rightarrow$ 天气：取值 $\rightarrow$ 晴天、雨天、多云，
湿度：取值 $\rightarrow$ 高、正常，
风力：取值 $\rightarrow$ 弱、强，
*类别* $\rightarrow$ 是否进行活动：取值 $\rightarrow$ 是、否。

训练样本显示有 9 个 **是** 对比 5 个 **否**。

我们的训练集有 14 个元素。每个输入元素由一个包含 3 个元素（天气、湿度和风力）的非数值特征向量表征。输出是二元的（是、否），表示输入属于“进行活动”集合或不属于。

预测问题是：输入元素（雨天，高，弱）是否属于“进行活动”集合？让我们根据*第一个特征*天气将训练集的元素分开。我们得到三个子集（取值）：晴天、多云和雨天。集合*晴天*可以根据第二个特征*湿度*进行分类，而集合*雨天*可以根据第三个特征*风力*进行分类。这样我们得到五个集合：前两个在*湿度*特征上是*纯净的*，第三个在*天气*上是纯净的，最后两个在*风力*上是纯净的。参见图 2.18。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_125_0.png)

树的评估如图 2.19 所示，根据结果预测为是。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_125_1.png)

让我们用 *Mathematica* 来解决这个问题。根据表 2.2 的输入-输出对如下。

### *Mathematica*

```
⇒ dataTraining={{"Sunny","High","Weak"} → "No",
    {"Sunny","High","Strong"} → "No",
    {"Overcast","High","Weak"} → "Yes",
    {"Rain","High","Weak"} → "Yes",
    {"Rain","Normal","Weak"} → "Yes",
    {"Rain","Normal","Strong"} → "No",
    {"Overcast","Normal","Strong"} → "Yes",
    {"Sunny","High","Weak"} → "No",
    {"Sunny","Normal","Weak"} → "Yes",
    {"Rain","Normal","Weak"} → "Yes",
    {"Sunny","Normal","Strong"} → "Yes",
    {"Overcast","High","Strong"} → "Yes",
    {"Overcast","Normal","Weak"} → "Yes",
    {"Rain","High","Strong"} → "No"};
⇒ TableForm[dataTraining,TableAlignments → {Right,Center}]
⇐ {Sunny,High,Weak} → No
    {Sunny,High,Strong} → No
    {Overcast,High,Weak} → Yes
    {Rain,High,Weak} → Yes
    {Rain,Normal,Weak} → Yes
    {Rain,Normal,Strong} → No
    {Overcast,Normal,Strong} → Yes
    {Sunny,High,Weak} → No
    {Sunny,Normal,Weak} → Yes
    {Rain,Normal,Weak} → Yes
    {Sunny,Normal,Strong} → Yes
    {Overcast,High,Strong} → Yes
    {Overcast,Normal,Weak} → Yes
    {Rain,High,Strong} → No
```

让我们创建一个分类函数，

```
⇒ c=Classify[dataTraining,Method → "DecisionTree",
    PerformanceGoal → "Quality"]
⇐ ClassifierFunction
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_126_0.png)

将我们的数据作为分类器的输入，

```
⇒ c[{"Rain","High","Weak"}]
⇐ Yes
```

除了是或否，我们也可以得到概率，

```
⇒ c[{"Rain","High","Weak"},"Probabilities"]
⇐ <|No → 0.142857, Yes → 0.857143|>
```

也可以获取关于分类过程以及分类器的更多信息，

```
⇒ ClassifierInformation[c]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_127_0.png)

分类过程的准确率以及混淆矩阵也可以轻松计算（图 2.20），

```
⇒ cm=ClassifierMeasurements[c,dataTraining]
⇐ ClassifierMeasurementsObject[...]
```

```
⇒ cm["Accuracy"]
⇐ 1.
⇒ cm["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_127_1.png)

图 2.20 混淆矩阵

现在让我们使用 *Python* 来解决这个问题。

为了用 *Python* 解决问题，我们将数据集从名义值转换为数值，例如

```
⇒ dataX=Map[#[[1]]&,dataTraining]/.{"Sunny" → 0.1,
"Overcast" → 0.2,"Rain" → 0.3,"High" → 1.,
"Normal" → .1,"Weak" → 2.,"Strong" → 2.1}
⇐ {{0.1,1.,2.},{0.1,1.,2.1},{0.2,1.,2.},{0.3,1.,2.},{0.3,1.1,2.},
{0.3,1.1,2.1},{0.2,1.1,2.1},{0.1,1.,2.},{0.1,1.1,2.},
{0.3,1.1,2.},{0.1,1.1,2.1},{0.2,1.,2.1},{0.2,1.1,2.},
{0.3,1.,2.1}}
```

类似地，输出是二元值，

```
⇒ datay=Map[#[[2]]&,dataTraining]/.{"Yes" → 1,"No" → 0}
⇐ {0,0,1,1,1,0,1,0,1,1,1,1,1,0}
```

让我们为 *Python* 系统保存这些数据，

```
⇒ Export["G:\Xdata.txt",dataX];
⇒ Export["G:\ydata.txt",datay];
```

从 txt 文件读取数据，

```
X=[i for i in range(14)]
f=open('G:\Xdata.txt','r')
for i in range(0,14):
    X[i]=list(ast.literal_eval(f.readline()))
```

```
X
⇐ {{0.1,1.,2.},{0.1,1.,2.1},{0.2,1.,2.},{0.3,1.,2.},{0.3,1.1,2.},
{0.3,1.1,2.1},{0.2,1.1,2.1},{0.1,1.,2.},{0.1,1.1,2.},
{0.3,1.1,2.},{0.1,1.1,2.1},{0.2,1.,2.1},{0.2,1.1,2.},
{0.3,1.,2.1}}
```

```
y=[i for i in range(14)]
f=open('G:\ydata.txt','r')
for i in range(0,14):
    y[i]=int(f.readline())
```

```
y
⇐ {0,0,1,1,1,0,1,0,1,1,1,1,1,0}
```

训练分类器，

```
from sklearn.tree import DecisionTreeClassifier
tree=DecisionTreeClassifier(criterion='gini',max_depth=4,
random_state=1).fit(X,y)
```

在我们的例子中，输入特征向量是 {Rain,High,Weak}→{0.3,1.,2.}。那么分类器的预测是，

```
import numpy as np
X_new=np.array([[0.3,1.,2.]])
prediction=tree.predict(X_new)
prediction
```

这意味着：进行活动！

### 2.3.2 雪人和骰子

我们希望将图像分为两个不同的类别：雪人和骰子，参见图 2.21 和 2.22。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_129_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_129_1.png)

这些由 64×64 像素图像矩阵表示的图片的特征提取，是通过使用二阶 Daubechies 滤波器的小波变换进行的，然后对频谱的七个不重叠频带采用平均技术。例如，让我们考虑一张图像的灰度版本（见图 2.23），

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_129_2.png)

创建图像矩阵的列表形式，

```
⇒ dims = Flatten[ImageData[im]]
```

使用 6 级细化的离散傅里叶变换，

```
⇒ wtr=DiscreteWaveletTransform[dims,DaubechiesWavelet[2],6]
```

```
⇐ DiscreteWaveletData[...]
```

绘制不同细化级别（图 2.24）的小波变换系数，

```
⇒ WaveletListPlot[wtr,Ticks → Full]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_130_0.png)

第 $i$ 级系数 $W_{i,j}$，$j = 1,2,3, ...n_i$ 的能量含量可以表示为，

$$\left| \log \left[ \frac{1}{n_i} \sum_{j=1}^{n_i} W_{i,j}^2 \right] \right|$$

这可以代表图像特征向量的第 $i$ 个分量。例如，考虑第一级

```
⇒ Normal[wtr][[2]][[1]]
⇐ {1}
```

相应的系数是（图 2.25），

```
⇒ ListPlot[Normal[wtr][[2]][[2]],Joined → True,
   PlotStyle → Purple,PlotRange → All,AspectRatio → 0.2]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_130_1.png)

这一级的能量含量，即特征向量的第一个元素，可以计算为

```
⇒ Log[Apply[Plus, Normal[wtr][[2]][[2]]^2] / Length[Normal[wtr][[2]][[2]]]] // Abs
⇐ 5.97594
```

因为

```
⇒ Map[#[[1]]&, Normal[wtr]]
⇐ {{0}, {1}, {0,0}, {0,1}, {0,0,0}, {0,0,1}, {0,0,0,0}, {0,0,0,1},
    {0,0,0,0,0}, {0,0,0,0,1}, {0,0,0,0,0,0}, {0,0,0,0,0,1}}
```

那么图像的特征向量是，参见图 2.24，

```
⇒ Map[Abs[Log[Apply[Plus, Normal[wtr][[2]][[2]]^2] / Length[Normal[wtr][[2]][[2]]]]]
    &, {2,4,6,8,10,11,12}]
⇐ {5.97594, 3.93134, 2.74834, 1.71002, 0.515124, 2.58898, 0.746729}
```

因此，这些特征向量的维度是七，$n = 7$。雪人的特征向量，

```
⇒ Snowman=Import["M:\Snowman.dat"];
⇒ Dimensions[Snowman]
⇐ {10,7}
```

以及骰子的特征向量，

```
⇒ DiCes=Import["G:\Dice.dat"];
```

雪人类别的输出值为 1，骰子类别的输出值为 0。

```
⇒ dataSetSnowman=Map[# -> 1&, SnowMan];
⇒ dataSetDice=Map[# -> 0&, DiCes];
```

从 10 - 10 张图像中，前 7 - 7 张被视为训练集的元素，最后 3 - 3 张代表测试集。

```
⇒ trainingData=Join[RandomSample[dataSetSnowman,7],
    RandomSample[dataSetDice,7]];
```

首先我们使用 *Mathematica* 解决这个问题。

### **Mathematica**

让我们创建一个分类函数，采用随机森林方法，

```
⇒ c=Classify[trainingData, Method -> "RandomForest",
    PerformanceGoal -> "Quality"]
⇐ ClassifierFunction[...]
```

## 2.3 基于树的方法

分类过程的准确率以及混淆矩阵也可以在训练数据上轻松计算，参见图 2.26

```
⇒ cm=ClassifierMeasurements[c,trainingData]
← ClassifierMeasurementsObject[Classifier: RandomForest
Number of test examples 14]
```

```
⇒ cm["Accuracy"]
← 1.
```

```
⇒ cm["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_132_0.png)

图 2.26 训练集的混淆矩阵

测试数据的相同信息，参见图 2.27

测试集

```
⇒ dataTest=Complement[Join[dataSetSnowman,dataSetDice],
trainingData];
⇒ cm=ClassifierMeasurements[c,dataTest]
```

```
⇒ ClassifierMeasurementsObject[Classifier: RandomForest
Number of test examples 6]
```

```
⇒ cm["Accuracy"]
← 1.
```

```
⇒ cm["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_133_0.png)

## Python

首先，我们应该为 *Python* 保存数据集，

```
⇒ Xtrain=Map[#[[1]]&,trainingData];
⇒ ytrain=Map[#[[2]]&,trainingData];
⇒ Xtest=Map[#[[1]]&,dataTest];
⇒ ytest=Map[#[[2]]&,dataTest];
⇒ Export["Xtr.mtx",Xtrain];
⇒ Export["Xte.mtx",Xtest];
⇒ Export["ytr.mtx",{ytrain}];
⇒ Export["yte.mtx",{ytest}];
```

这是临时保存！

准备将 *.mtx* 文件读入 *Python*，

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

```
Xtrain=mmread('Xtr.mtx')
ytra=mmread('ytr.mtx')
```

由于 *mtx* 处理的是矩阵，要获取向量，我们将其视为矩阵的“第一个”元素

```
ytrain=ytra[0]
```

测试集同理，

```
Xtest=mmread('Xte.mtx')
ytre=mmread('yte.mtx')
```

```
ytest=ytre[0]
```

使用随机森林分类器，

```
from sklearn.ensemble import RandomForestClassifier
rf_fit = RandomForestClassifier(n_estimators=5000,
    criterion="gini",max_depth=5,min_samples_split=2,
    bootstrap=True,max_features='auto',random_state=42,
    min_samples_leaf=1).fit(Xtrain,ytrain)
```

在训练集上进行预测

```
ytr=rf_fit.predict(Xtrain)
```

```
ytr
```

⇐ {1,1,1,1,1,1,1,0,0,0,0,0,0}
⇒ y=%;

分类器在训练集上的误差

⇒ Norm[ytrain-y]
⇐ 0

测试集同理

```
yte=rf_fit.predict(Xtest)
```

```
yte
```

⇐ {1,1,1,0,0,0}
⇒ y=%;

分类器的误差

⇒ Norm[ytest-y]
⇐ 0

或者，我们可以使用评分。

```
print("Training set score:
    {:.2f}".format(rf_fit.score(Xtrain, ytrain)))
```

Training set score: 1.00

```
print("Test set score:
    {:.2f}".format(rf_fit.score(Xtest, ytest)))
```

Test set score: 1.00

## 2.4 支持向量分类

### 基本理论

支持向量分类本质上是一种二元分类方法。我们可以将其用于线性和非线性情况。当要分类的特征向量是表示许多特征的长向量时，它尤其有用。我们可以将其用于线性和非线性分类。当要分类的特征向量是包含许多特征的长向量时，它尤其有用（Christianini 等人，2000）。

### 线性分类器

分类器可以表示为

$$y = w^T x$$

其中 $x$ 代表要分类的特征向量，$y$ 是代表类别的标签，$w$ 是作为分类器参数的权重向量。

该方法可应用于线性可分集合。对于 AND $(x_1, x_2)$ 逻辑函数，我们有一个线性可分问题。决策线为 $y = \alpha + \beta x_1 + \gamma x_2$，参见图 2.28，

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_135_0.png)

SVC 提供了*间隔最大化*，参见图 2.29。从无限的决策边界中，我们选择最稳健、对测量误差最不敏感的那一个，参见图 2.29（Kecman 2011）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_135_1.png)

### 非线性分类器

SVC 也可用于非线性问题。以 XOR $(x_1, x_2)$ 为例，参见表 2.3。

表 2.3 XOR 逻辑表

| $x_1$ | $x_2$ | $y$ |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

我们有一个线性不可分问题，参见图 2.30

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_136_0.png)

然而，为了得到一个线性问题，让我们引入一个新变量 $x_3 = x_1 x_2$，参见表 2.4

表 2.4 带有附加变量的 XOR 逻辑表

| $x_1$ | $x_2$ | $x_3$ | $y$ |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

我们现在有一个 3D 问题。因此，可以用一个 2D 超平面进行线性分离，参见图 2.31

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_137_0.png)

很多时候，在高维空间中表示的非线性问题可以被视为线性问题。这就是*核技巧*的基本思想。*核方法*采用向更高维度的投影，在那里问题是线性可分的

$$K(x_1, x_2) = (x_1, x_2, x_1x_2)$$

有不同类型的核，例如：

RBF 核

$$K(x_1, x_2) = \exp\left(-\gamma|x_1 - x_2|^2\right)$$

多项式核

$$K(x_1, x_2) = \gamma(c + x_1x_2)^d$$

Sigmoid 核

$$K(x_1, x_2) = \tanh(c + \gamma x_1x_2)$$

*方法特点*

**优点：** 准确率高，对异常值不敏感，对数据无假设，实际上对所有类型的问题都有效

**缺点：** 计算成本高，需要大量内存

**适用于：** 数值型、名义型值

### 2.4.1 间隔最大化

对于要分类的 2D 向量，我们首先在线性可分问题的情况下演示间隔最大化。让我们考虑来自 Python 仓库 mglearn 的一个小数据集。参见图 2.32。

```
import mglearn
X,y= mglearn.datasets.make_forge()
X
```

```
← {{9.96347,4.59677},{11.033,-0.168167},{11.5416,5.21116},
{8.69289,1.54322},{8.10623,4.28696},{8.30989,4.80624},
{11.9303,4.64866},{9.67285,-0.202832},{8.3481,5.13416},
{8.67495,4.47573},{9.17748,5.09283},{10.2403,2.45544},
{8.68937,1.4871},{8.9223,-0.639932},{9.49123,4.33225},
{9.25694,5.13285},{7.99815,4.85251},{8.18378,1.29564},
{8.73371,2.49162},{9.32298,5.09841},{10.0639,0.990781},
{9.50049,-0.264303},{8.34469,1.63824},{9.50169,1.93825},
{9.15072,5.49832},{11.564,1.33894}}
⇒ u=%;
```

标签是

```
y
```

```
← {1,0,1,0,0,1,1,0,1,1,1,1,0,0,1,1,1,0,0,1,0,0,0,0,1,0}
⇒ v=%;
```

### Mathematica

让我们将它们可视化，参见图 2.33

```
⇒ class1={};class2={};
⇒ MapThread[If[#1==0,AppendTo[class1,#2],
    AppendTo[class2,#2]]&,{v,u}];
⇒ p0=ListPlot[{class1,class2},PlotStyle → {Green,Red},
    Frame → True,Axes → None,PlotMarkers → {Automatic,Large},
    AspectRatio → 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_139_0.png)

让我们使用逻辑回归。为了演示 SVC 的效率，首先让我们使用

```
⇒ trainingData=MapThread[#1 → #2&, {u,v}];
⇒ c1=Classify[trainingData, Method → "LogisticRegression",
    PerformanceGoal → "Quality"];
```

结果可以在图 2.34 中看到

```
⇒ p1=Show[{DensityPlot[c1[{x,y}], {x,7.5,12}, {y,-1,6},
    ColorFunction → "CMYKColors", PlotPoints → 50], p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_139_1.png)

这看起来是最佳解，但由于属于不同类别的某些数据点非常接近决策线，因此它对测量误差非常敏感！使用带有线性核的 SVC，我们可以得到分类误差，但解是稳健的，参见图 2.34

```
⇒ c2=Classify[trainingData,Method → {"SupportVectorMachine",
    "KernelType" → "Linear"},PerformanceGoal → "Quality"];
⇒ p2=Show[{DensityPlot[c2[{x,y}],{x,7.5,12},{y,-1,6},
    ColorFunction → "CMYKColors",PlotPoints → 80],p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_140_0.png)

图 2.34 线性 SVC 并不完美，但由于它最大化了间隔，因此稳健得多

现在，我们使用 *Python*。

### Python

训练并使用预测，我们得到标签（Malik 2018）。

```
from sklearn.svm import LinearSVC
svcreg=LinearSVC(C=1000).fit(X,y)
pu=svcreg.predict(X)
pu
```

⇐ {1,0,1,0,0,1,1,0,1,1,1,0,0,0,1,1,1,0,0,0,1,0,0,0,0,1,0}
⇒ vP=%;

### *Python* 线性 SVC 的误差

```
⇒ Norm[v-vP]
⇐ 1
```

### *Mathematica* 的误差

```
⇒ Norm[v-vM]
```

现在让我们考虑一个线性不可分的问题，参见图2.35。

### 2.4.2 特征空间映射

创建两个集合，参见图2.35。

```
data1=RandomVariate[MultinormalDistribution[{{0,0}, IdentityMatrix[2]}], 500];
data2 =Transpose[
  {#radius *Cos[#angle],#radius* Sin[#angle]}&@<|
    "radius" -> RandomReal[{{5, 8},500}],
    "angle" -> RandomReal[{{0, 2 Pi},500}]|>];
totalset=Join[Map[# -> 1&,data1],Map[# -> 2&,data2]];
```

让我们将它们可视化。

```
p0=ListPlot[{data1,data2},PlotStyle -> {Blue,Red},
  PlotMarkers -> {Automatic,Small},Frame -> True,AspectRatio -> 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_141_0.png)

将总数据集划分为训练集和测试集。

```
Length[totalset]
1000
SeedRandom[1234]
trainingset=RandomSample[totalset,700];
testset=RandomSample[totalset,300];
```

## 2.4 支持向量分类

### Mathematica

让我们使用RBF核。

```
⇒ c2=Classify[trainingset, Method → {"SupportVectorMachine",
    "KernelType" → "RadialBasisFunction",
    "GammaScalingParameter" → 1},PerformanceGoal → "Quality"]
```

```
⇐ ClassifierFunction[...]
```

计算训练集上的准确率和混淆矩阵（图2.36）

```
⇒ ctraining=ClassifierMeasurements[c2,trainingset]
```

```
⇒ ClassifierMeasurementsObject[...]
```

```
⇒ ctraining["Accuracy"]
⇒ 0.998571
⇒ ctraining["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_142_0.png)

类似地，对于测试集（图2.37），

```
⇒ ctest=ClassifierMeasurements[c2,testset]
```

```
⇒ ClassifierMeasurementsObject[...]
```

```
⇒ ctest["Accuracy"]
⇒ 1
⇒ ctest["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_143_0.png)

让我们可视化分类结果，参见图2.38。

```
p2=Show[{DensityPlot[c2[{x,y}],{x,-8,8},{y,-9,9},
    ColorFunction -> "CMYKColors",PlotPoints->50],p0},
    AspectRatio -> 1.1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_143_1.png)

现在我们可以用*Python*解决同样的问题。

### **Python**

为*Python*保存随机生成的数据集，

```
X=Map[#[[1]]&,totalset];
y=Map[#[[2]]&,totalset];
Export["G:\dataX.txt",X];
Export["G:\datay.txt",y];
```

## 2.4 支持向量分类

从txt文件读取数据

```
X=[i for i in range(1000)]
f=open('G:\dataX.txt','r')
for i in range(0,1000):
    X[i]=list(ast.literal_eval(f.readline()))
```

```
y=[i for i in range(1000)]
f=open('G:\datay.txt','r')
for i in range(0,1000):
    y[i]=int(f.readline())
```

将数据集划分为训练集和测试集，

```
from sklearn.metrics import
    accuracy_score,classification_report
from sklearn.model_selection import train_test_split
x_train,x_test,y_train,y_test =
    train_test_split(X,y,train_size = 0.7,random_state=42)
```

这是一个支持线性、多项式和RBF核的通用SVC类，而不仅仅是线性的（参见之前的LinearSVC）（Ilango 2017）。

```
# RBF Kernel
from sklearn.svm import SVC
svm_rbf_fit =
    SVC(kernel='rbf',C=1.0,gamma=0.1).fit(x_train,y_train)
```

关于训练的信息

```
print ("\nSVM RBF Kernel Classifier - Train accuracy:",round
    (accuracy_score(y_train,svm_rbf_fit.predict(x_train)),3))
print ("\nSVM RBF Kernel Classifier - Train
    Classification Report\n",classification_report
    (y_train,svm_rbf_fit.predict(x_train)))
```

SVM RBF核分类器 - 训练准确率：
1

SVM RBF核分类器 - 训练分类报告

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 1 | 1.00 | 1.00 | 1.00 | 350 |
| 2 | 1.00 | 1.00 | 1.00 | 350 |
| 平均/总计 | 1.00 | 1.00 | 1.00 | 700 |

关于测试集的信息

```
print ("\nSVM RBF Classifier - Test accuracy:",round
    (accuracy_score(y_test,svm_rbf_fit.predict(x_test)),3))
print ("\nSVM RBF Classifier - Test Classification Report\n",
    classification_report(y_test,svm_rbf_fit.predict(x_test)))
```

SVM RBF核分类器 - 测试准确率：
1.0

SVM RBF核分类器 - 测试分类报告

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 1 | 1.00 | 1.00 | 1.00 | 150 |
| 2 | 1.00 | 1.00 | 1.00 | 150 |
| 平均/总计 | 1.00 | 1.00 | 1.00 | 300 |

### 2.4.3 学习棋盘格

让我们考虑一个2×2的棋盘。训练点由区间[-1,1]×[-1, 1]上的均匀分布随机数生成，参见图2.39。

```
⇒ M={{1,-1},{-1,1}};
⇒ p1=
    Rotate[MatrixPlot[M,ColorRules → {1 → Black,-1 → White}],Pi/2]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_145_0.png)

使用400个随机样本创建训练集，参见图2.40。

```
⇒ xym={};zm={};
⇒ SeedRandom[2538]
⇒ Do[x1=Random[Real,{-0.9995,0.9995}];
    x2=Random[Real,{-0.9995,0.9995}];
    If[x1 x2>0,z=1,z=-1];AppendTo[xym,{x1,x2}];
    AppendTo[zm,z],{k,1,400}];
```

准备数据以便显示

```
⇒ data=Transpose[Join[Transpose[xym],{zm}]];
⇒ data1=Map[Drop[#,-1]&,Select[data,#[[3]]>0&]];
    data2=Map[Drop[#,-1]&,Select[data,#[[3]]<0&]];
```

## 2.4 支持向量分类

```
p2=ListPlot[{data1,data2},PlotMarkers -> {"\[FilledUpTriangle]", "\[FilledRectangle]"},PlotStyle -> {Hue[.0],Hue[.7]}, Frame -> True,AspectRatio -> 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_146_0.png)

图2.40 棋盘问题的生成随机点

让我们使用相同的高斯（RBF）核，增益 $\beta = 20$

$K(u, v) = Exp(-\beta (u-v)(u-v))$

```
beta=20;
```

训练数据

```
trainingData=MapThread[#1 -> #2&, {xym, zm}];
```

### Mathematica

然后训练分类器，

```
ChessSVC=Classify[trainingData,Method -> {"SupportVectorMachine", "KernelType" -> "RadialBasisFunction", "GammaScalingParameter" -> beta},PerformanceGoal -> "Quality"]
```

ClassifierFunction[...]

在训练集上测试分类器（图2.41）

```
ctestings=ClassifierMeasurements[ChessSVC,trainingData]
```

ClassifierMeasurementsObject[...]

```
ctestings["Accuracy"]
```

```
ctestings["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_147_0.png)

现在让我们可视化解决方案。零等高线代表聚类的边界，参见图2.42

```
p4=DensityPlot[-Sign[ChessSVC[{u,v}]],{u,-1,1},{v,-1,1},
    PlotPoints -> 100,ColorFunction -> GrayLevel,Mesh -> False,
    Axes -> True,AxesStyle -> {{Green,Thick},{Green,Thick}}];
Show[{p4,p2}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_147_1.png)

### 为Python保存数据

```
dataX=xym;
dataX=xym;
Export["dataX.mtx",dataX];
Export["datay.mtx",{datay}];
```

### Python

```
# RBF Kernel
from sklearn.svm import SVC
```

## 2.5 朴素贝叶斯分类器

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

```
dataX=mmread('dataX.mtx')
datay=mmread('datay.mtx')
```

```
datay=datay[0]
```

```
svm_rbf_fit = SVC(kernel='rbf',C=100.0,gamma=20.).fit(dataX,datay)
```

```
print("Training set score: {:.2f}".format(svm_rbf_fit.score(dataX, datay)))
Training set score: 1.00
```

让我们看看是否有错误（误标记）

```
prediction=svm_rbf_fit.predict(dataX)
prediction
```

```
⇐ {1,1,-1,1,1,-1,1,-1,1,1,1,-1,-1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,
-1,-1,1,-1,1,-1,1,-1,1,-1,1,-1,1,-1,-1,-1,1,1,1,-1,1,-1,-1,-1,-1,-1,
-1,-1,1,-1,1,-1,1,1,1,-1,1,1,-1,-1,-1,1,1,-1,-1,1,-1,1,-1,-1,
1,1,1,-1,-1,-1,1,-1,-1,-1,1,-1,1,1,-1,-1,-1,1,1,1,-1,
1,-1,-1,1,-1,-1,-1,1,-1,1,1,-1,1,-1,-1,1,1,1,
....
-1,-1,1,1,-1,1,1,-1,-1,1,1,-1,-1,-1,-1,1,1,-1,1,1,-1,
-1,-1,1,1,1,-1,-1,-1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1}
```

```
⇒ yP=%;
⇒ Norm[Flatten[datay]-yP]
⇐ 0
```

## 2.5 朴素贝叶斯分类器

### 基本理论

贝叶斯定理提供了一种从 $P(c)$、$P(x)$ 和 $P(x|c)$ 计算后验概率 $P(c|x)$ 的方法（James et al. 2013）。看下面的方程：

> $$P(c|x) = \frac{P(x|c)P(c)}{P(x)}$$

$P(c|x)$ 是给定预测变量（$x$，属性）时类别（$c$，目标）的后验概率。
$P(c)$ 是类别的先验概率。
$P(x|c)$ 是似然，即给定类别时预测变量的概率。
$P(x)$ 是预测变量的先验概率。

解释性示例
当*天气晴朗*时，John会打网球吗？

### 2.5.1 今天打网球吗？

可以通过考虑表2.5 a、b和c来跟踪计算，这些表可用于计算在晴天打球的概率。

用于计算晴天打球概率的表2.5 a、b和c

| 天气 | 打球 |
|---|---|
| 晴朗 | 否 |
| 多云 | 是 |
| 雨天 | 是 |
| 晴朗 | 是 |
| 晴朗 | 是 |
| 多云 | 是 |
| 雨天 | 否 |
| 雨天 | 否 |
| 晴朗 | 是 |
| 雨天 | 是 |
| 晴朗 | 否 |
| 多云 | 是 |
| 多云 | 是 |
| 雨天 | 否 |

| 频率表 | | |
|---|---|---|
| 天气 | 否 | 是 |
| 多云 | | 4 |
| 雨天 | 3 | 2 |
| 晴朗 | 2 | 3 |
| 总计 | 5 | 9 |

| 似然表 | | | | |
|---|---|---|---|---|
| 天气 | 否 | 是 | | |
| 多云 | | 4 | =4/14 | 0.29 |
| 雨天 | 3 | 2 | =5/14 | 0.36 |
| 晴朗 | 2 | 3 | =5/14 | 0.36 |
| 全部 | 5 | 9 | | |
| | | =5/14 | =9/14 | |
| | | 0.36 | 0.64 | |

特征 → 天气：晴朗、雨天、多云
类别 → 否、是

- 步骤1：将数据集转换为频率表
- 步骤2：创建似然表
- 步骤3：现在，使用朴素贝叶斯方程计算每个类别的后验概率。后验概率最高的类别是预测结果，例如，

他们在晴天打球的概率是多少？
P(是|晴朗) = P(晴朗|是)×P(是)/P(晴朗) = ?

P(晴朗|是) = 3/9= 0.33 - 他们打了9次球，其中有3天是晴天
P(晴朗) = 5/14 = 0.36 - 总共14天中有5天是晴天
P(是) = 9/14 = 0.64 他们在14天中打了9次球

## 2.5 朴素贝叶斯分类器

那么
P(Yes|Sunny) = 0.33×0.64/0.36 = 0.60
让我们使用 *Mathematica* 来解决这个问题。

## Mathematica

```
⇒ dataTraining={"Sunny" → "No","Overcast" → "Yes","Rainy" → "Yes",
    "Sunny" → "Yes","Sunny" → "Yes","Overcast" → "Yes",
    "Rainy" → "No","Rainy" → "No","Sunny" → "Yes","Rainy" → "Yes",
    "Sunny" → "No","Overcast" → "Yes","Overcast" → "Yes",
    "Rainy" → "No"};
⇒ TableForm[dataTraining,TableAlignments → {Left,Center}]
⇐ Sunny → No
    Overcast → Yes
    Rainy → Yes
    Sunny → Yes
    Sunny → Yes
    Overcast → Yes
    Rainy → No
    Rainy → No
    Sunny → Yes
    Rainy → Yes
    Sunny → No
    Overcast → Yes
    Overcast → Yes
    Rainy → No
```

## 训练分类器

```
⇒ c=Classify[dataTraining,Method → {"NaiveBayes"},
    PerformanceGoal → "Quality"]
⇐ ClassifierFunction[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_150_0.png)

将我们的数据作为分类器的输入，

```
⇒ c[{"Sunny"}]
⇐ {Yes}
```

除了是或否，我们也可以得到概率

```
⇒ c[{"Sunny"},"TopProbabilities"]
⇐ {{Yes → 0.58296,No → 0.41704}}
```

## 测试分类器（图 2.43）

```
⇒ cm=ClassifierMeasurements[c,dataTraining]
⇐ ClassifierMeasurementsObject[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_150_1.png)

130

2 分类

```
⇒ cm["Accuracy"]
⇐ 0.714286
⇒ ctesting["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_151_0.png)

图 2.43 训练集的混淆矩阵

错误，被错误分类的数据确实是 4 个（1, 3, 10, 11）。

计算出的标签

```
⇒ Map[c[[[1]]]&,dataTraining]
⇐ {Yes,Yes,No,Yes,Yes,Yes,No,No,Yes,No,Yes,Yes,Yes,No}
```

原始标签

```
⇒ Map[#[[2]]&,dataTraining]
⇐ {No,Yes,Yes,Yes,Yes,Yes,No,No,Yes,Yes,No,Yes,Yes,No}
```

**Python**

为了用 *Python* 解决这个问题，我们将数据集从名义值转换为数值

```
⇒ dataX=Map[#[[1]]&,dataTraining]/.
    {"Sunny" → 0,"Overcast" → 1,"Rainy" → 2}
⇐ {0,1,2,0,0,1,2,2,0,2,0,1,1,2}
⇒ datay=Map[#[[2]]&,dataTraining]/.{"Yes" → 1,"No" → 0}
⇐ {0,1,1,1,1,1,0,0,1,1,0,1,1,0}
```

```
import numpy as np
```

然后是输入和输出数据

```
X=np.array
    ([[0],[1],[2],[0],[0],[1],[2],[2],[0],[2],[0],[1],[1],[2]])
```

```
y=np.array([0,1,1,1,1,1,0,0,1,1,0,1,1,0])
```

加载分类器

## 2.5 朴素贝叶斯分类器

```
from sklearn.naive_bayes import GaussianNB
```

训练分类器 (Sunil 2017)

```
clf=GaussianNB().fit(X,y)
```

在我们的例子中：输入：Sunny→0

```
prediction=clf.predict(0)
prediction
```

⇐ 1

输出是：1→Play。
概率是，

```
prediction=clf.predict_proba(0)
prediction
```

⇐ {(0.290031, 0.709969)}

### 2.5.2 斑马、大猩猩、马和企鹅

让我们考虑动物的图像，见图 2.44

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_152_0.png)

我们有四个类别。

## Mathematica

```
⇒ animals=Join[zebra,gorilla,penguin,hourse];
⇐ trainingSet=MapThread[#1 → #2&,
    {animals,{Z,Z,Z,Z,Z,G,G,G,G,G,P,P,P,P,P,H,H,H,H,H}}];
```

现在，我们使用 GPU，

```
⇒ c=Classify[trainingSet,Method → "NaiveBayes" ,
    PerformanceGoal → "Quality",TargetDevice → "GPU"]
⇐ ClassifierFunction[
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_153_0.png)

```
⇒ ClassifierInformation[c]
```

分类的准确率是

```
⇒ ctesting = ClassifierMeasurements[c, trainingSet]
⇐ ClassifierMeasurementsObject[
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_153_1.png)

```
⇒ ctesting["Accuracy"]
⇐ 1.
```

混淆矩阵在训练集上（图 2.45）

```
⇒ ctesting["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_153_2.png)

图 2.45 混淆矩阵

## 2.5 朴素贝叶斯分类器

让我们用图像测试我们的分类器，见图 2.46

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_154_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_154_1.png)

⇒ imgNew01= ; imgNew01= ;

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_154_2.png)

imgNew03= ;

图 2.46 测试图像

```
⇒ c[imgNew01, "Probabilities"]
⇐ <|G → 2.68033*10^-287, H → 0., P → 1., Z → 0.|>
⇒ c[imgNew02, "Probabilities"]
⇐ <|G → 4.24751*10^-141, H → 3.00681*10^-116, P → 1., Z → 5.07884*10^-142 |>
⇒ c[imgNew03, "Probabilities"]
⇐ <|G → 9.40641*10^-119, H → 1., P → 3.53518*10^-95, Z → 8.81794*10^-162 |>
```

鹈鹕是类别中的异类，与企鹅类别相似。穿着星形服装的马被识别为小时。

## Python

为了使用 Python，我们需要图像预处理。我们将使用向量来表示图像的特征。因此，我们需要降低图像的维度 (Hsu et al. 2017)。

```
⇒ animalsReduced=Map[ImageResize[#,{256,256}]&,animals];
⇒ dataX= DimensionReduce[animalsReduced, Method → "TSNE",
    PerformanceGoal → "Quality"];
```

类别是 Z,G,P,H→{0,1,2,3}

```
⇒ datay={{0,0,0,0,0,0,1,1,1,1,1,1,2,2,2,2,2,2,3,3,3,3,3}};
```

## Python 的数据

```
⇒ Export["dataX.mtx",dataX];
⇒ Export["datay.mtx",datay];
```

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

```
dataX=mmread('dataX.mtx')
datay=mmread('datay.mtx')
```

```
datay=datay[0]
```

```
from sklearn.naive_bayes import GaussianNB
clf=GaussianNB().fit(dataX,datay)
```

```
print("Training set score:
{:.2f}".format(clf.score(dataX, datay)))
```

⇐ Training set score: 1.00

让我们看看是否有错误（错误标记）

```
prediction=clf.predict(dataX)
prediction
```

⇐ {0,0,0,0,0,1,1,1,1,1,2,2,2,2,2,3,3,3,3,3}

⇒ yP=%;
⇒ Norm[Flatten[datay]-yP]
⇐ 0

现在我们检查测试图像。

⇒ {t1,t2,t3} = Map[ImageResize[#,{256,256}]&,
{imgNew01,imgNew02,imgNew03}];
⇒ testXT = DimensionReduce[{t1,t2,t3},Method → "TSNE",
PerformanceGoal → "Quality"];
⇒ Export["testXTk.mtx",testXT];

```
testXT=mmread('testXTk.mtx')
```

```
prediction=clf.predict(testXT)
prediction
```

⇐ {3,3,3}

## 2.6 Fisher 判别分析

Fisher 线性判别对于分类问题有什么意义？
Fisher 线性判别可以用作监督学习分类器。
给定标记数据，分类器可以找到一组权重来绘制决策边界，从而对数据进行分类。Fisher 线性判别试图找到一个向量，使投影数据的类别间分离最大化，类似于支持向量机（SVM）方法。
这里介绍的技术由 Murrell 等人于 2011 年发表。

### 2.6.1 线性 Fisher 判别

我们遵循 Mika 等人 (1999) 的方法构建 Fisher 线性判别，即最大化以下公式的向量 $\omega$：

$$J(\omega) = \frac{\omega^T S_B \omega}{\omega^T S_W \omega},$$

其中类间和类内散布矩阵定义为：

$$S_B = \sum_c N_c (\mu_c - \mu)(\mu_c - \mu)^T \quad \text{and} \quad S_W = \sum_c \sum_{i \in c} (x_i - \mu_c)(x_i - \mu_c)^T,$$

其中 $\mu$ 是 $x_i$ 的均值，$\mu_c$ 是类 $c$ 内 $x_i$ 的均值。

为了理解散布矩阵的含义，我们需要一个测试数据集（图 2.47）；通常的选择是两组具有椭圆形状的正态分布点。这两个椭圆集被旋转并相互平移，然后调整为组合均值为零。这些命令生成两个椭圆数据集。正（蓝色）和负（紫色）数据集用于训练 Fisher 判别器。

```
EllipsePoint[]:=Module[{},t=RandomReal[{0,Pi}];
    r=RandomReal[NormalDistribution[0,0.5]];
    {2 r Cos[t],r Sin[t]}];
Xn=Table[EllipsePoint[]-{1,1},{1000}];
rm=RotationMatrix[Pi/3];
Xp=Table[rm.EllipsePoint[]+{1,1},{1000}];
mu=Mean[Join[Xn,Xp]];
Xn=Map[#-mu&,Xn];
Xp=Map[#-mu&,Xp];
X=Join[Xn,Xp];
ListPlot[{Xn,Xp},PlotStyle -> PointSize[0.01],
    PlotRange -> {{-5,5},{-5,5}},AspectRatio -> 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_157_0.png)

图 2.47 待分类的数据点

现在我们可以计算这些二维数据集的类间和类内散布矩阵，并绘制它们对潜在投影判别器的作用。Fisher 线性判别器是使散布比率最大化的向量，Fisher 分离平面垂直于 Fisher 判别器。这些命令生成散布矩阵并绘制它们对所有单位向量的作用。

```
=> Mv[v_]:=Outer[Times,v,v];
Action[m_,v_]:=(2/Length[X]) v.m.v;
u[t_]:={Cos[t],Sin[t]};
Sb=Length[Xn] Mv[Mean[Xn]-Mean[X]]+Length[Xp] Mv[Mean[Xp]-Mean[X]];
Sw=Apply[Plus,Map[Mv,Map[#-Mean[Xn]&,Xn]]]+Apply[Plus,
    Map[Mv,Map[#-Mean[Xp]&,Xp]]];
PolarPoints[m_]:=Table[Action[m,u[t]] u[t],{t,0,2 Pi,0.01}];
SbPoints=Table[Action[Sb,u[t]] u[t],{t,0,2 Pi,0.01}];
SwPoints=Table[Action[Sw,u[t]] u[t],{t,0,2 Pi,0.01}];
SrPoints=Table[(Action[Sb,u[t]]/Action[Sw,u[t]]) u[t],
    {t,0,2 Pi,0.01}];
{mr,mt}=FindMaximum[Action[Sb,u[theta]]/Action[Sw,u[theta]],
    {theta,0}];
mt=theta/.mt;
BestProjector=Table[r u[mt],{r,-2 mr,2 mr,0.01}];
BestSeparator=Table[r u[mt+Pi/2],{r,-2 mr,2 mr,0.01}];
ListPlot[{Xn,Xp,SbPoints,SwPoints,SrPoints,BestProjector,
    BestSeparator},PlotStyle -> PointSize[0.006],
    PlotRange -> {{-5,5},{-5,5}},AspectRatio -> 1]//
Quiet
```

此脚本用于生成散度矩阵并绘制其对所有单位向量的作用（图 2.48）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_158_0.png)

曲线显示了散度矩阵对单位向量的作用。棕色线是 Fisher 投影向量，蓝色线是 Fisher 线性判别器。

### 2.6.2 带核函数的 Fisher 判别

在现实世界中，线性判别器通常不够复杂，无法有效分离数据集。为了处理非线性分离问题，我们考虑一个从样本空间 $X$ 到特征空间 $F$ 的映射 $\Phi$。假设 $F$ 中的 Fisher 线性判别器 $w$ 可以表示为 $F$ 中样本点的线性组合，我们要求：

$$w = \sum_{i=1}^{l} \alpha_i \Phi(x_i)$$

用 $\alpha$ 表示，目标函数 $J(\alpha)$ 现在为

$$J(\alpha) = \frac{\alpha^T S_B^\Phi \alpha}{\alpha^T S_W^\Phi \alpha}$$

类间散度现在由下式给出：

$$S_B^\Phi = (M_1 - M_2)(M_1 - M_2)^T \quad \text{其中} \quad (M_i)_j = \frac{1}{l_i} \sum_{k=1}^{l_i} <\Phi(x_j), \Phi(x_k^i)>,$$

其中 $M_i$ 是长度为 $l = l_1 + l_2$ 的向量，$<\Phi(x_j), \Phi(x_k)>$ 表示新特征空间 $F$ 中数据点之间的内积。

类内散度由下式给出：

$$S_W^\Phi = K_1 (I - 1_{l_1}) K_1^T + K_2 (I - 1_{l_2}) K_2^T \quad \text{其中} \quad K_i = [ <\Phi(x_j), \Phi(x_k^i)> ],$$

其中 $1_{l_i}$ 是一个所有元素都设为 $1/l_i$ 的单位矩阵，$K_i$ 是特征空间中维度为 $l \times l_i$ 的内积矩阵。$S_B^\Phi$ 和 $S_W^\Phi$ 的推导可以在 Mika (2002) 等文献中找到，但需要注意的重要一点是，向量表示法现在适用于由 $R^l$ 中数据向量张成的空间，并且不需要 $\Phi$ 的显式形式。散度矩阵可以通过内积 $K_{jk} = <\Phi(x_j), \Phi(x_k)>$ 来计算，并且来自 $X$ 的新测试数据点 $x$ 可以通过计算

$$<w, \Phi(x)> = \sum_{i=1}^l \alpha_i <\Phi(x_i), \Phi(x)>.$$

投影到 $F$ 中的 $\omega$ 上（用于未来的分类）。

投影系数 $\alpha_i$ 是通过最大化 $J(\alpha)$ 从训练集中计算出来的。然而，散度矩阵现在的维度是 $l \times l$，因此上一节中 $2 \times 2$ 情况下采用的简单技术将不再适用。为了最大化 $J(\alpha)$，我们现在必须找到

$$A = (S_W^\Phi + \lambda I)^{-1} S_B^\Phi,$$

的主特征向量，其中 $\lambda I$ 是一个正则化对角项，用于提高逆计算的数值稳定性，详见 Mika (2002)。

Fisher 判别现在被置于一个设置中，其中分类的性质（线性或非线性）完全由 $K(x, y) = <\Phi(x), \Phi(y)>$ 的规范来控制。映射 $K: X \times X \rightarrow R$ 称为核函数，可以根据手头的问题进行构造，而无需指定 $\Phi$。

### 2.6.3 使用多项式核函数

在许多模式识别问题中，训练数据需要一个非线性分离面。对于每个特定问题，我们可以设计一些从输入空间 $X$（原始数据的定义域）到特征空间 $F$ 的适当变换 $\Phi(x)$。必须选择函数 $\Phi$，使得 $F$ 中的超平面对应于 $X$ 中某类期望的曲面。分析师如何选择 $\Phi$？上一节的 Fisher 公式告诉我们，我们不需要显式地构造 $\Phi$，而只需要一个内积或核函数 $K(x_i, x_j)$。由 $K(x_i, x_j) = x_i \cdot x_j$ 给出的传统内积提供了线性 Fisher 判别器。如果 $X$ 本身恰好是一个点积空间，那么两个流行的非线性核是 d 次多项式 $K(x_i, x_j) = (1 + x_i \cdot x_j)^d$ 和径向基函数 $K(x_i, x_j) = e^{-\gamma (x_i - x_j) \cdot (x_i - x_j)}$。

让我们解决一个非线性分类问题。我们使用极坐标形状，叶形线和星形线，来构造两类观测值。每个观测值由一个二维特征向量和一个类别分配来表征。选择这些类别是为了使它们不能通过线性训练，但可以通过非线性核进行训练。在接下来的所有图中，正样本为蓝色，负样本为黄色（图 2.49）。

这里使用了计算 Fisher 判别器的第三方包：

```
Needs["MathKFD`"];
?TrainKFD
```

> Symbol

{\alpha, \beta} = TrainKFD[K, X, y] 在特征空间（核 K，训练数据 X，训练标签 y）中训练一个 Fisher 判别器。乘子向量 \alpha 通过最大化比率 (\alpha^T B \alpha)/(\alpha^T W \alpha) 来计算，其中 B 是由核 K 诱导的特征空间中的类间散度，W 是类内散度。还计算了马氏偏差 \beta = (\mu_+ \sigma_- + \mu_- \sigma_+)/(\sigma_+ + \sigma_-)。返回乘子向量和偏差 {\alpha, \beta}，以便后续对单个数据点 x 的分类可以通过 \alpha \cdot x - \beta 实现。

```
⇒ FoliumPoint[]:=Module[{t,r},t=(2 RandomInteger[]-1)
    RandomReal[NormalDistribution[Pi/4,0.2]];
    r=RandomReal[NormalDistribution[0.5,0.2]]
    (4 Cos[t] Sin[t] Sin[t]);{r Cos[t],r Sin[t]}];
AstroidPoint[]:=Module[{t,r},
    t=RandomReal[UniformDistribution[{0,2 Pi}]];
    r=RandomReal[NormalDistribution[0.0,0.2]];
    {r Sin[t] Abs[Sin[t]],r Cos[t] Abs[Cos[t]]}];
n=500;
rm=RotationMatrix[-Pi/4];
X=Join[Table[FoliumPoint[].rm,{n/2}],
    Table[(AstroidPoint[]+{1,0}).rm,{n/2}]];
y=Join[Table[1,{n/2}],Table[-1,{n/2}]];
XTest=Join[Table[FoliumPoint[].rm,{n/2}],
    Table[(AstroidPoint[]+{1,0}).rm,{n/2}]];
yTest=Join[Table[1,{n/2}],Table[-1,{n/2}]];
DataPlotKFD[X,y,XTest,yTest]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_161_0.png)

图 2.49 训练和测试数据集

接下来的任务是从训练集中构建一个 Fisher 判别器，并用它来对测试集进行分类。我们选择一个非线性核并训练一个核化的 Fisher 判别器。然后，因为我们的数据来自 $R^2$，我们能够查看 Fisher 判别曲线。

```
⇒ kf=PolynomialKernel[#1,#2,3]&;
{α,β}=TrainKFD[kf,X,y];
ContourPlotKFD[kf,X,y,α,β,XTest,yTest]
```

训练集和测试集被重新计算，现在分别为蓝色和紫色（见图 2.50）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_162_0.png)

图 2.50 带有 Fisher 判别曲线的训练和测试数据集

通常，我们的数据集不在 $R^2$ 中，我们将无法在样本空间中查看分离边界。但是，我们总是可以通过生成在特征空间中投影到 Fisher 判别器上的直方图来查看分类器的性能。我们可以提供一个柱状图函数，显示测试数据集上的 Fisher 分类直方图（见图 2.51）。马氏分类边界用向上箭头标记。除了直方图外，还报告了每个样本的特征数、使用的核、训练和测试数据中正负样本的数量，以及分类实现的三个简单成功统计量。灵敏度衡量正测试样本的分类成功率，特异性衡量负测试样本的成功率，准确度衡量所有测试样本的成功率。

```
BarChartKFD[kf, x, y, α, β, XTest, yTest, "KDF Classification"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_163_0.png)

图 2.51 投影到 Fisher 判别特征空间的数据分布直方图

### 2.6.4 在 $R^3$ 中使用核函数

在下面的非线性示例中，我们首先使用 16 次多项式核来为训练数据找到一个合理的分离面（见图 2.52）。然而，仍然有一两个正样本被错误分类为负样本。以下命令生成 3D 中的两类数据，这些数据可以通过多项式曲面分离。正类是关于原点的正态分布，并沿 $y$ 轴向上平移。负类是 x-y 平面上的二次曲线，每个点都围绕 $y$ 轴随机旋转。数据被生成，然后训练一个 Fisher 判别器，并与训练数据一起在 3D 中绘制。

```
⇒ len=500;
Xp=Map[#+{0,0.1,0}&, RandomReal[NormalDistribution[0,0.03],
    {len/2,3}]];
Xn=Table[{RandomReal[NormalDistribution[i/len-1/4,0.02]],
    RandomReal[NormalDistribution[(2i/len-1/2)²-1/6,0.01]],0}.
    RotationMatrix[RandomReal[{0,2Pi}],{0,1,0}],{i,len/2}];
X=Join[Xp,Xn];
y=Join[Table[1,{len/2}],Table[-1,{len/2}]];
kf=PolynomialKernel[#1,#2,16]&;
{α,β}=TrainKFD[kf,X,y];
ContourPlot3DKFD[kf,X,y,α,β,X,y]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_164_0.png)

图 2.52 使用16次多项式核的Fisher判别进行非线性分类。粉色点和蓝色点的位置以及决策面的位置表明了最优分离。

使用相同的数据训练并显示径向基判别器（图 2.53）。参数为 $\gamma = 2$ 的径向基核表现要好得多，完全分离了训练集。

```
=> kf=RBFKernel[#1,#2,2]&;
{α,β}=TrainKFD[kf,X,y];
ContourPlot3DKFD[kf,X,y,α,β,X,y]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_165_0.png)

图 2.53 使用径向基核的Fisher判别进行非线性分类。

## 2.7 分类方法比较

我们在此考虑了四种绘画风格：现代主义、印象主义、抽象主义和超现实主义（分别见图 2.54、2.55、2.56 和 2.57）。所有类别各有15幅图像，从每个类别中随机选择10幅图像作为训练集，使用整个集合来测试所创建的分类器。我们考虑并比较了五种分类方法，依据是它们的训练运行时间以及在测试集上的性能质量。即使对人类来说，这也不是一项简单的任务，但一些机器学习算法可以表现得相当好。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_165_1.png)

⇒ 现代主义={

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_165_2.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_166_0.png)

图 2.54 15幅现代主义类型绘画收藏。

⇒ 印象主义={

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_166_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_167_0.png)

图 2.55 15幅印象主义类型绘画收藏。

⇒ 抽象主义={

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_167_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_168_0.png)

⇒ 超现实主义={

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_168_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_169_0.png)

准备训练集，

```
⇒ s=Table[Table[i,{i,1,4}],{j,1,10}]//Transpose//Join//Flatten
⇐ {1,1,1,1,1,1,1,1,1,1,2,2,2,2,2,2,2,2,2,2,
    3,3,3,3,3,3,3,3,3,3,4,4,4,4,4,4,4,4,4,4}
⇒ v=Map[RandomSample[#,10]&,
    {Modernism,Impressionism,Abstract,Surrealism}]//Flatten;
⇒ data=MapThread[#1 → #2&,{v,s}];
```

分类过程，

```
⇒ AbsoluteTiming[c=Classify[data,Method → "LogisticRegression"]]
⇐ {9.71596,ClassifierFunction[...]}
```

准备测试集，

```
⇒ s=Table[Table[i,{i,1,4}],{j,1,15}]//Transpose//Join//Flatten
⇐ {1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,
    3,3,3,3,3,3,3,3,3,3,3,3,3,3,3,4,4,4,4,4,4,4,4,4,4,4,4,4,4,4}
⇒ v=Join[{Modernism,Impressionism,Abstract,Surrealism}]//Flatten;
⇒ dataTotal=MapThread[#1 → #2&,{v,s}];
```

测试过程，

```
⇒ cm = ClassifierMeasurements[c, dataTotal]
⇐ ClassifierMeasurementsObject[...]
```

分类函数在整个数据集上的准确率（图 2.58）

```
⇒ cm["Accuracy"]
⇐ 0.9
```

混淆矩阵，

```
⇒ cm["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_170_0.png)

图 2.58 分类函数在整个数据集上的混淆矩阵。

从测试集中随机选择的单个对象的隶属概率（图 2.59），

```
⇒ p=RandomSample[Modernism,1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_170_1.png)

图 2.59 从现代主义收藏中随机选择的绘画。

```
⇒ Map[c[p,{"Probability",#}]&,{1,2,3,4}]//Flatten
⇐ {0.758568, 0.0887136, 0.100931, 0.0517867}
```

结果是不同收藏的隶属函数的概率值。

表 2.6 显示了不同方法在测试集上的结果，

表 2.6 分类方法比较

| 方法 | 运行时间 [秒] | 准确率 |
| :--- | :---: | :---: |
| 最近邻 | 9.0 | 0.82 |
| 逻辑回归 | 9.9 | 0.90 |
| 决策树 | 9.0 | 0.82 |
| 支持向量分类 | 9.9 | 0.87 |
| 朴素贝叶斯 | 9.0 | 0.82 |

我们可以看到，逻辑回归和支持向量分类的性能最好，但它们的训练过程运行时间稍长。

## 参考文献

Brownlee J (2016) Logistic regression for machine learning. https://machinelearningmastery.com/logistic-regression-for-machine-learning/
Christianini N, Shawe-Taylor J (2000) Support vector machines and other kernel-based, learning methods. Cambridge University Press, Cambridge, New York
Dangeti P (2017) Statistics for machine learning. Packt, Birmingham-Mumbai
Fortuner B (2019) Logistic regression. In: Machine Learning Cheatsheet. https://ml-cheatsheet.readthedocs.io/en/latest/logistic_regression.html
Hsu SC, Chen IC, Huang CL (2017) Image classification using Naive Bayes classifier with pairwise local observations. J Inf Sci Eng 32. https://pdfs.semanticscholar.org/0dc3/4e186e8680336e88c3b5e73cde911a8774b8.pdf
Ilango G (2017) Image classification using Python and Scikit-learn. https://gogul09.github.io/software/image-classification-python
James D, Witten D, Hastie T, Tibshirani R (2013) An introduction to statistical learning with applications in R. Springer, Heidelberg
Kecman V (2001) Learning and soft computing. The MIT Press, Cambridge
Malik U (2018) Implementing SVM and Kernel SVM with Python's Scikit-Learn. https://stackabuse.com/implementing-svm-and-kernel-svm-with-pythons-scikit-learn/
Mika S, Ratsch G, Weston J, Schölkopf B, Müller KR (1999) Fisher discriminant analysis with kernels. In: Neural Networks for Signal Processing IX, Proceedings of the 1999 IEEE Signal Processing Society Workshop, Madison, WI, IEEE, pp 41–48
Mika S (2002) Kernel Fisher discriminants, Ph.D. thesis, Elektrotechnik und Informatik der Technischen Universität Berlin
Müller AC, Guido S (2017) Introduction to machine learning with Python. O’ Reilly Media, Sevastopol, CA
Murrell H, Hashimoto K, Takatori D (2011) Fisher discriminant with Kernel. Mathematica J 13:1–17
Navlani A (2018) KNN classification using Scikit-learn. https://www.datacamp.com/community/tutorials/k-nearest-neighbor-classification-scikit-learn
Prince SJD (2012) Computer vision: models, learning and inference. Cambridge University
Skerritt B (2018) What is a decision tree in machine learning? https://hackernoon.com/what-is-a-decision-tree-in-machine-learning-15ce51dc445d
Sunil R (2017) 6 easy steps to learn naive Bayes algorithm (with codes in Python and R). https://www.analyticsvidhya.com/blog/2017/09/naive-bayes-explained/

# 第3章
## 聚类

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_172_0.png)

聚类是指用于发现未标记数据中簇的算法。属于同一簇的数据点表现出相似的特征，而来自不同簇的数据点彼此不相似。识别这些簇导致将数据点分割成若干不同的组。由于组是从数据本身识别出来的，与分类相反，聚类被认为是无监督学习。

属于同一簇的相对同质的数据点可以用单个簇代表来概括，这使得数据缩减成为可能。聚类也可用于识别与其他簇不同的异常观测值，例如离群点和噪声。最重要的技术分别通过Python和Mathematica代码进行演示。

## 3.1 K均值聚类

#### 基本理论

无监督学习的目标是发现数据中隐藏的模式或结构，其中不存在目标变量来执行分类或回归方法。无监督学习方法通常更具挑战性，因为结果是主观的，并且分析没有简单的目标，例如预测类别或连续变量。这些方法是作为探索性数据分析的一部分来执行的。此外，由于没有普遍接受的机制来执行结果验证，评估从无监督学习方法获得的结果可能很困难（Han等人，2012）。尽管如此，无监督学习方法如今在各个领域的重要性日益增长，正如许多研究人员目前积极从事该主题的研究所证明的那样。

*K-Means*聚类算法是一个迭代过程，将簇的中心或质心移动到其组成点的平均位置，

## 3.1 KMeans 聚类

通过迭代地将实例重新分配到最近的簇，直到簇中心的数量不再发生显著变化或达到迭代次数上限。基于原型的聚类意味着每个簇由一个原型表示，该原型可以是具有连续特征的相似点的质心（平均值），也可以是分类特征情况下的中心点（最具代表性或最频繁出现的点）。虽然 *K-Means* 在识别球形簇方面表现非常出色，但该聚类算法的一个缺点是 *必须先验地指定簇的数量 K*。不恰当的 *K* 值选择可能导致聚类性能不佳。本章后续将讨论 *用于计算轮廓系数作为离群值指标的轮廓法*，这些是评估聚类质量以帮助确定最优簇数 *K* 的有用技术（Vanderplas 2016）。

*K-Means* 的一个问题是可能会出现一个或多个空簇。请注意，*K-Medoids* 或 *Fuzzy C-means* 不存在此问题。当样本数量很多、簇数不多且元素的几何形状平坦（这基本上意味着簇可以很容易地分离）时，可以采用此方法。当使用欧几里得距离度量将 *K-Means* 应用于现实世界数据时，其动机是确保特征在同一尺度上进行测量，并在必要时进行标准化或最小-最大缩放（*在 Python 中标准化*）。简而言之，*K-Means* 在样本多、簇少且几何形状平坦的情况下很有用。

### 3.1.1 小型数据集

使用来自 Python 存储库的小型数据集的简单介绍性示例，参见图 3.1。

### Python

在 *Mathematica* 中启动 Python 会话，

```
⇒ session=
    StartExternalSession[<|"System" → "Python",
    "Version" → "3.5.4","Executable" →
    "C:\Users\Ben\AppData\Local\Programs\Python\Python35\n    python.exe"|>]//Quiet

← ExternalSessionObject[
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_173_0.png)

读取必要的程序，

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
import numpy as np
```

导入 K-Means 聚类函数。

```
from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans
```

读取数据集，并在假设三个簇的情况下进行聚类，

```
X, y = make_blobs(random_state=1)
kmeans = KMeans(n_clusters=3).fit(X)
pre= kmeans.predict(X)
pred=np.array([pre])
```

将数据和生成的标签写入文件以供 *Mathematica* 使用。

```
mmwrite('labels.mtx',pred)
mmwrite('dataX',X)
```

簇的中心坐标，

```
cent= kmeans.cluster_centers_
cent
```

将 Python 结果读入 *Mathematica* 进行可视化，参见图 3.1。

```
⇒ centers=%;
⇒ labels=Import["labels.mtx"]//Flatten;
⇒ datap=Import["dataX.mtx"];
⇒ p0=ListPlot[datap,
    Frame → True,PlotMarkers → "\[DifferenceDelta]",Axes → None]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_174_0.png)

计算属于不同簇的元素，

```
⇒ dataC=MapThread[Flatten[{#1,#2}]&,{datap,labels}];
⇒ dataC1=Map[Most,Select[dataC,#[[3]]==0&]];
⇒ dataC2=Map[Most,Select[dataC,#[[3]]==1&]];
⇒ dataC3=Map[Most,Select[dataC,#[[3]]==2&]];
```

可视化不同的簇及其质心，参见图 3.2，

```
⇒ Show[{p0,ListPlot[{dataC1,dataC2,dataC3},Frame → True,
    PlotMarkers → Automatic,Axes → None],
  ListPlot[centers,PlotMarkers → "♦",
    PlotStyle → {Black,Large}]},AspectRatio → 0.7]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_175_0.png)

图 3.2 使用 *Python* 进行聚类并显示簇质心的结果

可以通过计算 *轮廓系数* 来评估聚类性能，

$$s = (b - a) / \max(a, b).$$

其中 $a$ 是样本与同一簇中所有其他点之间的平均距离，$b$ 是样本与最近簇中所有其他点之间的平均距离。*Python* 有一个内置函数。

```
from sklearn import metrics
s=metrics.silhouette_score(X,prediction,'euclidean')
s
```

⇐ 0.769709

关于轮廓系数的更详细解释，请参见第 6 章第 3 节。现在让我们使用 *Mathematica* 来计算簇。

### **Mathematica**

同样假设三个簇，

```
⇒ clusters=FindClusters[datap,3,Method → "KMeans",
    PerformanceGoal → "Quality"];
```

簇的中心是，

```
⇒ centers=Map[Mean[#]&,clusters]
⇐ {{-1.47108,4.33722},{-10.0494,-3.85954},{-6.58197,-8.17239}}
```

让我们可视化簇及其质心，参见图 3.3。

```
⇒ Show[{p0,ListPlot[clusters,Frame → True,
    PlotMarkers → Automatic,Axes → None],ListPlot[centers,
    PlotMarkers → "▲",PlotStyle → {Black,Large}]},
    AspectRatio → 0.7]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_176_0.png)

可以采用更复杂的方法来找到不同簇的边界。我们可以定义一个聚类函数，例如

```
⇒ clustersF=ClusterClassify[datap,3,Method → "KMeans",
    PerformanceGoal → "Quality"]
```

```
⇐ ClassifierFunction[...]
```

让我们在两个点 (-6, -8) 和 (-5, -1) 上测试它。第一个点以概率 1 属于第一个簇，

```
⇒ clustersF[{-6,-8},"Probabilities"]//Normal
⇐ 1 → 1.,2 → 3.92839 × 10⁻³⁶,3 → 4.92367 × 10⁻¹⁰
```

而第二个点部分属于第一个簇（0.31），部分属于第二个簇（0.67）。这些概率可以被视为隶属函数值。

```
⇒ clustersF[{-5,-1},"Probabilities"]//Normal
⇐ {1 → 0.305066,2 → 0.665971,3 → 0.0289628}
```

让我们可视化簇区域，参见图 3.4

```
pD=DensityPlot[clustersF[{x,y}],{x,-12,2},{y,-12,7},
    PlotPoints -> 100];
Show[{pD,p0,ListPlot[clusters,Frame -> True,
    PlotMarkers -> Automatic,Axes -> None],
    ListPlot[centers,PlotMarkers -> "♦",PlotStyle -> {Black,Large}]],
    AspectRatio -> 0.7]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_177_0.png)

图 3.4 显示该问题是线性可分的。在三个区域的公共顶点处只有一个元素的隶属度为 (1/3,1/3,1/3)。

为了计算 *Mathematica* 结果的轮廓系数，我们将其标签保存到文件中，

```
index=Map[#-1&,ClusteringComponents[datap,3,1,Method -> "KMeans",
    PerformanceGoal -> "Quality"]]
```

```
{0,1,1,1,2,2,2,1,0,0,1,1,2,0,2,2,2,0,1,1,2,1,2,0,1,
 2,2,0,0,2,0,0,2,0,1,2,1,1,1,2,2,1,0,1,1,2,0,0,0,0,
 1,2,2,2,0,2,1,1,0,0,1,2,2,1,1,2,0,2,0,1,1,1,2,0,0,
 1,2,2,0,1,0,1,1,2,0,0,0,0,1,0,2,0,0,1,1,2,2,0,2,0}
```

```
Export["pred.mtx",{index}]
```

```
pred.mtx
```

并将其读入 *Python*，

```
index=mmread('pred.mtx')
```

然后我们可以使用 *Python* 的内置函数，

```
ind=index[0]
from sklearn import metrics
s=metrics.silhouette_score(X,ind,'euclidean')
s
```

```
0.769709
```

这意味着在三个簇的情况下，Python 和 Mathematica 提供了相同的聚类质量。

现在让我们尝试用五个簇进行聚类。

```
⇒ clusters=FindClusters[datap,5,Method → "KMeans",
    PerformanceGoal → "Quality"];
```

簇的中心，

```
⇒ centers=Map[Mean[#]&,clusters]
⇐ {{-1.47108,4.33722},{-9.8649,-4.74746},{-11.0221,-3.37753},
    {-9.3663,-3.32909},{-6.58197,-8.17239}}
```

图 3.5 显示了结果，

```
⇒ Show[{p0,ListPlot[clusters,Frame → True,PlotMarkers → Automatic,
    Axes → None],
    ListPlot[centers,PlotMarkers → "▲",PlotStyle → {Black,Large}]],
    AspectRatio → 0.7]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_178_0.png)

图 3.5 五个簇情况下的聚类结果

为了可视化结果，我们执行与三个簇情况相同的步骤。

```
⇒ clustersF=ClusterClassify[datap,5,Method → "KMeans",
    PerformanceGoal → "Quality"]
⇐ ClassifierFunction[...]
```

```
⇒ clustersF[{-6,-8},"Probabilities"]//Normal
⇐ {1 → 1., 2 → 3.34515 × 10⁻⁵⁷, 3 → 9.54873 × 10⁻²³,
    4 → 2.77988 × 10⁻¹⁴, 5 → 3.27983 × 10⁻¹³}
```

```
⇒ clustersF[{-5,-1},"Probabilities"]//Normal
```

← {1 → 0.00221919, 2 → 0.00757256,
    3 → 1.97708 × 10⁻¹¹, 4 → 0.990203, 5 → 5.05125 × 10⁻⁶ }
⇒ pD=DensityPlot[clustersF[{x,y}],{x,-12,2},{y,-12,7},
    PlotPoints → 100];

**图 3.6** 展示了结果，

⇒ Show[{pD,p0,ListPlot[clusters,Frame → True,
    PlotMarkers → Automatic,Axes → None],
    ListPlot[centers,PlotMarkers → "★",PlotStyle → {Black,Large}]],
    AspectRatio → 0.7]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_179_0.png)

图 3.6 五个聚类及其边界的结果

现在，轮廓系数的值小于三个聚类的情况，表明聚类质量较差，聚类之间的分离度较低。

⇒ index=Map[#-1&,ClusteringComponents[datap,5,1,
    Method → "KMeans",PerformanceGoal → "Quality"]];
⇒ Export["pred.mtx",{index}]
← pred.mtx

index=mmread('pred.mtx')

ind=index[0]
s=metrics.silhouette_score(X, ind, 'euclidean')
s

← 0.638162

正如我们现在所看到的，与三个聚类的情况相比，聚类的质量并不那么好。因此，轮廓系数是寻找合适聚类数量的一个指标（Okabe 和 Yamada 2018）。

### 3.1.2 图像聚类

作为一个图像示例，让我们考虑三种动物的图像：斑马、大猩猩和企鹅，见图 3.7。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_180_0.png)

首先，让我们使用 *Mathematica*。

## Mathematica

为了使用数值数据，我们采用特征提取来降低维度，使用 *t-SNE*（*t* 分布随机邻域嵌入）。有一类用于可视化的算法称为流形学习算法，它们允许更复杂的映射，并且通常能提供更好的可视化效果。一个特别有用的算法是 *t-SNE* 算法。它计算训练数据的新表示，但不允许转换新数据。这意味着该算法不能应用于测试集，而只能转换其训练过的数据，参见第 1 章。流形学习对于探索性数据分析很有用，但如果最终目标是监督学习，则很少使用。

现在，*t-SNE* 背后的思想是找到数据的二维表示，尽可能保留点之间的距离。

⇒ animals=Join[zebra,gorilla,penguin];

由于图像尺寸不同，我们将它们调整为 396×512 的大小，

⇒ animalsReduced=Map[ImageResize[#, {392, 512}]&, animals];

让我们用二维向量来表示它们，见图 3.8。由于降维算法耗时，我们使用 GPU 而不是 CPU。

⇒ reduced=
    DimensionReduce[animals, 2, Method → "TSNE", TargetDevice → "GPU"];

然后可视化结果，

⇒ pani=ListPlot[MapThread[Labeled[#1, #2]&, {reduced, animalsReduced}], Frame → True, PlotRange → All]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_181_0.png)

可以看出，不同物种被相当清晰地聚类到不同的组中。可以很容易地计算出各组的中心，

⇒ centersM=Map[Mean[#]&,Partition[reduced,5]]
⇐ {{144.597,147.594},{-276.146,-35.0111},{131.549,-112.583}}

因此，这里我们没有使用任何聚类算法，因为聚类已经非常清晰。让我们为 *Python* 保存图像的降维坐标。

⇒ X=reduced
⇐ {{180.106,145.609},{130.228,160.8},{149.597,103.534},
  {101.513,128.057},{161.541,199.97},{-324.505,-35.4624},
  {-266.282,-34.5745},{-292.198,0.989372},{-284.038,-71.5398},
  {-213.707,-34.4679},{79.1827,-89.9688},{189.736,-93.374},
  {132.477,-94.0187},{109.039,-136.691},{147.311,-148.862}}
⇒ Export["dataX.mtx",X]
⇐ dataX.mtx

并将文件读入 *Python*。

X=mmread('dataX.mtx')

在 Python 中，我们使用三个聚类，

import numpy as np

不用说，我们得到了与使用 *Mathematica* 相同的结果，

kmeans = KMeans(n_clusters=3).fit(X)
prediction= kmeans.predict(X)
prediction

⇐ {0,0,0,0,0,1,1,1,1,1,2,2,2,2,2}

## 3.2 层次聚类

cent= kmeans.cluster_centers_
cent

⇐ {{144.597,147.594},{-276.146,-35.0111},{131.549,-112.583}}
⇒ centersP=%;

聚类的质量同样可以由轮廓系数来指示，

from sklearn import metrics
s=metrics.silhouette_score(X,prediction,'euclidean')
s

⇐ 0.779621

*Python* 的结果可以在图 3.9 中看到。

⇒ Show[{pani,ListPlot[centersM,PlotMarkers → "▲",
  PlotStyle → {Blue,Large}],ListPlot[centersP,
  PlotMarkers → "▼",PlotStyle → {Red,Large}]},AspectRatio → 0.7]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_182_0.png)

图 3.9 使用 *KMeans 聚类* 对二维特征向量进行聚类的结果（*K* = 3）

## 3.2 层次聚类

### 基本理论

层次聚类是识别数据集中分组的另一种方法。它不需要像 K-Means 聚类方法那样指定要生成的聚类数量。层次或凝聚聚类通过创建*聚类树（树状图）*在不同尺度上对数据进行分组。这个树状图，见图 3.10，表示了从一个聚类（步骤 4 - {a,b,c,d,e}）到 $n$ 个聚类（n 是要聚类的元素数量）（步骤 0 - {a}, {b}, {c}, {d}, {e}）的所有可能聚类。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_183_0.png)

用户可以决定聚类的*连接水平*，这将确定聚类的数量（James 等人 2013）。
首先，让我们使用与上一节相同的数据集。

### 3.2.1 小型数据集的树状图

从 Python 仓库加载数据集和聚类函数。

```python
from sklearn.datasets import make_blobs
from scipy.cluster.hierarchy import linkage
import numpy as np
from sklearn.cluster import AgglomerativeClustering
```

数据集

```python
X, y = make_blobs(random_state=1)
```

```python
X
```

⇐ {{-0.794152,2.10495},{-9.15155,-4.81286},{-11.4418,-4.45781},
{-9.76762,-3.19134},{-4.53656,-8.40186},{-6.26302,-8.10666},
{-6.38481,-8.47303},{-9.20491,-4.57688},{-2.76018,5.55121},
{-1.17104,4.33092},{-10.0364,-5.56912},{-9.87589,-2.82386},
{-8.87629,-3.54445},{-6.02606,-5.96625},{-7.04747,-9.27525},
{-1.37397,5.29163},{-6.25393,-7.10879},{0.0852519,3.64528}}
⇒ datap=%;

为了说明树状图，我们可以使用 *Mathematica* 函数，

```mathematica
⇒ Needs["HierarchicalClustering`"]
```

## 3.2 层次聚类

DendrogramPlot[datap, TruncateDendrogram -> 18, HighlightLevel -> 3, Orientation -> Left]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_184_0.png)

图 3.11 make_blobs 数据集的树状图，阴影部分表示三个聚类的情况

图 3.11 清楚地显示，一个聚类的连接度非常高，而三个聚类（阴影部分）的连接度则明显降低。

让我们首先使用 Python，在分析树状图并决定使用三个聚类之后。

## Python

使用 Python 代码，我们得到三个聚类的标签，

X, y = make_blobs(random_state=1)
ac = AgglomerativeClustering(n_clusters=3,
    affinity='euclidean', linkage='complete')
labels = ac.fit_predict(X)
prediction=labels
prediction

{1, 2, 2, 2, 0, 0, 0, 2, 1, 1, 2, 2, 0, 1, 0, 0, 0, 1, 2, 2, 0, 2, 0, 1, 2, 0,
 0, 1, 1, 0, 1, 1, 0, 1, 2, 0, 2, 2, 2, 0, 0, 2, 1, 2, 2, 0, 1, 1, 1, 1, 2,
 0, 0, 0, 1, 0, 2, 2, 1, 1, 1, 2, 0, 0, 2, 2, 0, 1, 0, 1, 2, 2, 2, 0, 1, 1, 2,
 0, 0, 1, 2, 1, 2, 2, 0, 1, 1, 1, 1, 2, 1, 0, 1, 1, 2, 2, 0, 0, 1, 0, 1}

labels=%;

让我们可视化聚类，见图 3.12

p0=ListPlot[datap, Frame -> True, PlotMarkers -> "A", Axes -> None]
dataC=MapThread[Flatten[{#1, #2}]&, {datap, labels}];
dataC1=Map[{#[[1]], #[[2]]}&, Select[dataC, #[[3]]==0&]];
dataC2=Map[{#[[1]], #[[2]]}&, Select[dataC, #[[3]]==1&]];
dataC3=Map[{#[[1]], #[[2]]}&, Select[dataC, #[[3]]==2&]];
Show[{p0, ListPlot[{dataC1, dataC2, dataC3}, Frame -> True,
 PlotMarkers -> Automatic, Axes -> None]}, AspectRatio -> 0.7]

## 3.2 层次聚类

聚类的质量，

```python
from sklearn import metrics
s=metrics.silhouette_score(X,prediction,'euclidean')
s
```

⇐ 0.769709

现在让我们假设两个簇，见图 3.13。

```mathematica
⇒ DendrogramPlot[datap,TruncateDendrogram → 18,HighlightLevel → 2, Orientation → Left]
```

使用 Python 预测标签，

```python
X, y = make_blobs(random_state=1)
ac = AgglomerativeClustering(n_clusters=2,
    affinity='euclidean',linkage='complete')
labels = ac.fit_predict(X)
prediction=labels
prediction
```

⇐ {1,0,0,0,0,0,0,0,1,1,0,0,0,1,0,0,0,1,0,0,0,0,0,1,0,
    0,0,1,1,0,1,1,0,1,0,0,0,0,0,0,0,0,1,0,0,0,1,1,1,1,
    0,0,0,0,1,0,0,0,1,1,0,0,0,0,0,0,1,0,1,0,0,0,0,1,1,
    0,0,0,1,0,1,0,0,0,1,1,1,1,0,1,0,1,1,0,0,0,0,1,0,1}

可视化结果，见图 3.14。

```mathematica
⇒ dataC=MapThread[Flatten[{#1,#2}]&,{datap,labels}];
⇒ data1=Map[{#[[1]],#[[2]]}&,Select[dataC,#[[3]]==0&]];
⇒ data2=Map[{#[[1]],#[[2]]}&,Select[dataC,#[[3]]==1&]];
⇒ Show[{p0,ListPlot[{data1,data2},Frame → True,
    PlotMarkers → Automatic,Axes → None]},AspectRatio → 0.7]
```

聚类的质量几乎相同，稍差一些，

```python
from sklearn import metrics
s=metrics.silhouette_score(X,prediction,'euclidean')
```

⇐ 0.765825

然而，使用四个簇时，其中一个簇只包含一个元素，见图 3.15。

```mathematica
⇒ DendrogramPlot[datap,TruncateDendrogram → 18,HighlightLevel → 4,
    Orientation → Left]
```

图 3.15 假设四个簇的树状图

```python
X, y = make_blobs(random_state=1)
ac = AgglomerativeClustering(n_clusters=4,
                            affinity='euclidean', linkage='complete')
labels = ac.fit_predict(X)
prediction=labels
prediction
```

⇐ {0,2,2,2,1,3,3,2,0,0,2,2,1,0,1,3,3,0,2,2,3,2,3,0,2,
1,3,0,0,1,0,0,1,0,2,3,2,2,2,3,3,2,0,2,2,3,0,0,0,0,
2,1,3,3,0,3,2,2,0,0,2,3,3,2,2,3,0,3,0,2,2,3,3,0,0,
2,3,3,0,2,0,2,2,3,0,0,0,0,2,0,3,0,0,2,2,3,1,0,3,0}

图 3.16 显示了结果，表明线性可分问题变成了非线性可分问题。

```mathematica
⇒ labels=%;
⇒ dataC=MapThread[Flatten[{#1,#2}]&,{datap,labels}];
⇒ dataC1=Map[{#[[1]],#[[2]]}&,Select[dataC,#[[3]]==0&]];
⇒ dataC2=Map[{#[[1]],#[[2]]}&,Select[dataC,#[[3]]==1&]];
⇒ dataC3=Map[{#[[1]],#[[2]]}&,Select[dataC,#[[3]]==2&]];
⇒ dataC4=Map[{#[[1]],#[[2]]}&,Select[dataC,#[[3]]==3&]];
⇒ Show[{p0,ListPlot[{dataC1,dataC2,dataC3,dataC4},Frame → True,
PlotMarkers → Automatic,Axes → None]},AspectRatio → 0.7]
```

图 3.16 使用 Python 进行层次聚类在 k = 4 时的结果

聚类的质量现在看起来更差了，

```python
from sklearn import metrics
s=metrics.silhouette_score(X,prediction,'euclidean')
s
```

⇐ 0.651076

### 3.2.2 图像分割

我们的问题是计算岩石试件横截面不同区域的大小，这指示了不同矿物成分的浓度。经过酸处理后，基本上有三个簇：蓝色、黄色和棕色。然而像素的强度不同，见图 3.17。

⇒ img=

图 3.17 岩石试件制备横截面的数字图像

现在我们将使用层次聚类来找到三个不同的簇，以及与不同矿物成分面积成比例的元素数量。不言而喻，这是一种二维方法，仅为真实的三维情况提供粗略估计。

首先让我们显示不同像素的 RGB 向量，见图 3.18。

```mathematica
⇒ pv=ImageData[img];
⇒ X=Flatten[pv,1];ListPointPlot3D[X,PlotStyle → {PointSize[0.001]},
    AxesLabel → {Red,Green,Blue},BoxRatios → {1,1,1}]
```

图 3.18 图像在 RGB 颜色空间中的像素向量

## Mathematica

在 *Mathematica* 中，我们可以使用内置函数来解决这个问题。

```mathematica
⇒ c0=FindClusters[X,3];
```

图 3.19 显示了 RGB 空间中三个不同的像素集。

```mathematica
⇒ ListPointPlot3D[c0,PlotStyle → {PointSize[0.001]},
   AxesLabel → {Red,Green,Blue},BoxRatios → {1,1,1}]
```

属于不同簇的像素数量可以很容易地计算出来。

```mathematica
⇒ n1=Length[c0[[1]]]
⇐ 14 002

⇒ n2=Length[c0[[2]]]
⇐ 10 057

⇒ n3=Length[c0[[3]]]
⇐ 2341
```

像素总数，

```mathematica
⇒ n=n1+n2+n3
⇐ 26 400
```

双重检查

```mathematica
⇒ n==200 × 132
⇐ True
```

然后也可以计算面积的比例

```mathematica
⇒ {n1,n2,n3}/n//N
⇐ {0.530379, 0.380947, 0.0886742}
```

为了可视化分割后的图像，需要对像素进行标记

```mathematica
⇒ Xn=MapThread[(#1 → #2) &, {X,Map[ToString[#]&,Range[n]]}];
```

现在我们再次进行聚类，并带上相应的标签

```mathematica
⇒ cl=FindClusters[Xn,3];
```

三个簇是

```mathematica
⇒ cl1=Map[ToExpression[#]&,cl[[1]]];
⇒ cl2=Map[ToExpression[#]&,cl[[2]]];
⇒ cl3=Map[ToExpression[#]&,cl[[3]]];
```

我们使用以下颜色来可视化不同的簇：簇 1 → 红色，簇 2 → 绿色，簇 3 → 蓝色
然后我们相应地给像素着色

```mathematica
⇒ pc=Table[0,{n}];
⇒ Do[If[MemberQ[cl1,i],pc[[i]]={1.,0.,0.}];
If[MemberQ[cl2,i],pc[[i]]={0.,1.,0}];
If[MemberQ[cl3,i],pc[[i]]={0,0,1}],{i,1,n}]
```

以矩阵形式

```mathematica
⇒ pcdata=Partition[pc,200];
⇒ Dimensions[pcdata]
⇐ {132,200,3}
```

然后分割后的图像就出来了，见图 3.20。

```mathematica
⇒ pgnew=Image[pcdata]
```

图 3.20 分割后的图像

原始图像和分割后的图像可以在图 3.21 中看到。

```mathematica
⇒ {img,pgnew}
```

图 3.21 原始图像和分割后的图像

## Python

要在 *Python* 中解决这个问题，我们将像素的 RGB 向量集导出到一个文件中

```mathematica
⇒ Export["dataX.mtx",X]
⇐ dataX.mtx
```

加载必要的程序

```python
from numpy import array, matrix
from scipy.io import mmread, mmwrite
import numpy as np
```

加载聚类函数（Pestunova 等人，2015 年），

```python
from scipy.cluster.hierarchy import linkage
import numpy as np
from sklearn.cluster import AgglomerativeClustering
```

读取数据集

```python
X=mmread('dataX.mtx')
```

假设三个簇来预测标签

```python
ac = AgglomerativeClustering(n_clusters=3,
    affinity='euclidean',linkage='complete')
labels = ac.fit_predict(X)
prediction=labels
prediction
```

⇐ {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0

结果与*Mathematica*的结果不同。

```
⇒ Length[total]
⇐ 26 400
```

创建分割图像，

```
⇒ cluster1={};cluster2={};cluster3={};
⇒ Do[Which[total[[i]]==0,AppendTo[cluster1,i],total[[i]]==1,
    AppendTo[cluster2,i],total[[i]]==2,AppendTo[cluster3,i]],
    {i,1,26400}];
⇒ pc=Table[0,{n}];n
⇐ 26 400
⇒ Do[If[MemberQ[cluster1,i],pc[[i]]={1,0.,0.}];
    If[MemberQ[cluster2,i],pc[[i]]={0.,1,0}];
    If[MemberQ[cluster3,i],pc[[i]]={0,0,1}],{i,1,n}]
```

以矩阵形式表示

```
⇒ pcdata=Partition[pc,200];
⇒ Dimensions[pcdata]
⇐ {132,200,3}
```

那么分割后的图像如下（图 3.22）

```
⇒ pgnew=Image[pcdata]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_193_0.png)

原始图像与分割图像（图 3.23）

```
⇒ {img, pgnew}
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_194_0.png)

图 3.23 通过 Python 得到的原始图像与分割图像

Python 的结果看起来更“一致”，多样性更少，对比图 3.23 和图 3.24

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_194_1.png)

图 3.24 通过 Mathematica 得到的分割图像

总的来说，层次聚类可以成功地用于图像分割（Galbiati 2009）。

## 3.3 基于密度的带噪声空间聚类应用

### 基本理论

*基于密度的带噪声空间聚类应用*（DBSCAN）是一种聚类算法，它将点（见图 3.25）分组在一起，这些点要么是紧密聚集的（核心点，红色 A），要么是从核心点可达的（黄色点，B），同时将位于低密度区域的孤立点（蓝色 N）标记为离群点。

当聚类数量不多、几何形状不平坦但聚类形状任意，以及存在离群点时，该算法很有用。

有两个参数：红色圆圈的半径和*红色（A）点的最小数量*。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_195_0.png)

这些参数是该方法的弱点，因为结果对这些参数值非常敏感（Müller and Guido 2017）。

### 3.3.1 Moons 数据集

一个简单的入门示例展示了该方法的*积极特性*。让我们考虑来自 Python 仓库的月亮数据集，

```
from sklearn.datasets import make_moons
X, y =make_moons(n_samples=200,noise=0.05,random_state=0)
```

二维数据点是

```
X
```

⇐ {{0.816805,0.521645},{1.6186,-0.379829},{-0.0212695,0.273728},
{-1.02181,-0.07544},{1.76655,-0.170699},{1.88203,-0.0423845},
{0.974816,0.209994},{0.887988,-0.489367},{0.898652,0.366378},
{1.11639,-0.534604},{-0.3638,0.827902},{0.247024,-0.238567},
....
{0.424479,0.932688},{0.808614,0.535999},{0.940009,0.271114},
{-0.0160918,0.373696},{-0.536334,0.860268},{1.88282,0.244356},
{0.175752,-0.007231},{0.124236,1.0079},{1.62153,-0.223285}}
⇒ trainX=%;
```

为了可视化它们，我们使用它们的标签，

```
y
```

```
← {0,1,1,0,1,1,0,1,0,1,0,1,1,1,0,0,0,1,0,0,1,1,0,1,0,1,1,1,1,
    0,0,0,1,1,0,1,1,0,0,1,1,0,0,1,1,0,1,1,0,1,0,0,1,
    0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,1,1,0,1,0,0,1,1,0,1,1,1,0,0,
    0,1,1,0,0,1,0,1,1,1,1,0,1,1,1,0,0,0,1,0,0,1,0,0,0,0,0,0,1,
    0,1,1,0,0,0,1,0,1,0,0,1,1,1,0,0,0,1,1,1,1,0,1,0,1,1,0,0,0,
    0,1,1,0,1,1,1,0,0,1,1,0,1,1,0,0,1,1,0,1,1,1,0,1,1,1,0,0,0,
    1,1,1,0,0,0,1,0,1,1,1,0,0,1,0,0,0,0,0,1,0,1,1,0,1}
```

```
⇒ clusters=%;
⇒ total=MapThread[{#1,#2}&,{trainX,clusters}];
⇒ clust1=Select[total,#[[2]]==0&];
⇒ clust2=Select[total,#[[2]]==1&];
⇒ pclust1=Map[#[[1]]&,clust1];
⇒ pclust2=Map[#[[1]]&,clust2];
```

然后图 3.26 显示了两个数据集，

```
⇒ p0=ListPlot[{pclust1,pclust2},PlotStyle → {Pink,Green}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_196_0.png)

首先让我们尝试通过*K-Means 聚类*来分离这两个集合。在这种情况下，需要给出聚类的数量。

### **Mathematica**

使用*Mathematica*，我们得到，

```
⇒ c=FindClusters[trainX,2,Method → "KMeans"];
```

图 3.27 显示该方法仅提供线性分离，

```
⇒ ListPlot[{c[[1]],c[[2]]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_197_0.png)

图 3.27 通过 K-Mean 聚类的月亮数据集

对于*层次聚类*，我们不需要预先指定聚类的数量（图 3.28），

```
Needs["HierarchicalClustering`"]
DendrogramPlot[trainX, TruncateDendrogram -> 10, HighlightLevel -> 2]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_197_1.png)

图 3.28 聚类后的月亮数据集的树状图

```
XN=MapThread[(#1 -> ToString[#2])&, {trainX, Range[Length[trainX]]}];
```

使用两个聚类，我们再次得到基本线性的分离，见图 3.29。

```
c=FindClusters[XN,2]
{{1,3,4,11,15,17,19,20,23,25,30,31,32,34,35,39,40,42,43,46,48,51,
54,56,57,59,60,62,64,66,67,69,70,72,74,76,77,79,82,85,86,88,91,
94,99,100,103,105,106,107,108,110,111,112,113,114,117,120,121,
122,123,124,125,126,132,133,138,142,143,144,145,149,150,154,156,
159,160,163,167,171,172,173,174,178,179,180,182,186,187,189,190,
191,192,193,195,196,199},
{2,5,6,7,8,9,10,12,13,14,16,18,21,22,24,26,27,28,29,33,36,37,38,
41,44,45,47,49,50,52,53,55,58,61,63,65,68,71,73,75,78,80,81,83,
84,87,89,90,92,93,95,96,97,98,101,102,104,109,115,116,118,119,
127,128,129,130,131,134,135,136,137,139,140,141,146,147,148,151,
152,153,155,157,158,161,162,164,165,166,168,169,170,175,176,177,
181,183,184,185,188,194,197,198,200}}
```

让我们将其可视化，见图 3.29，

```
⇒ c1=Map[ToExpression[#]&,c[[1]]]; c2=Map[ToExpression[#]&,c[[2]]];
⇒ C1=Map[trainX[[#]]&,c1];
⇒ C2=Map[trainX[[#]]&,c2];
⇒ ListPlot[{C1,C2}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_198_0.png)

图 3.29 层次聚类的结果

对于 DBSCAN，同样不需要知道聚类的数量，

```
⇒ c=FindClusters[trainX,Method → "DBSCAN"];
⇒ Length[c]
⇐ 2
```

结果近乎完美，见图 3.30。

```
⇒ ListPlot[{c[[1]],c[[2]]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_198_1.png)

图 3.30 DBSCAN 聚类的结果

一些“错误聚类”的点可以被视为噪声，即离群点。
让我们可视化聚类的区域和边界。数据元素的标签是，

```
⇒ index=Table[0,{i,1,200}];
⇒ Do[If[MemberQ[c[[2]],trainX[[i]]],index[[i]]=1],{i,1,200}];
⇒ index
⇐ {0,1,1,0,1,1,0,1,0,1,0,1,1,1,0,0,0,1,0,0,1,1,0,1,0,1,1,1,1,
    0,0,0,1,1,0,1,1,1,0,0,0,1,1,0,0,1,1,0,1,1,0,1,0,0,1,
    0,0,1,0,1,0,1,0,0,1,0,0,1,0,1,1,1,0,1,0,0,1,1,0,1,1,1,0,0,
    0,1,1,0,0,1,0,1,1,1,1,0,1,1,1,0,0,0,1,0,0,1,0,0,0,0,0,1,
    0,1,1,0,0,0,1,0,1,0,0,1,1,1,0,0,0,1,1,1,1,0,1,0,1,1,0,0,0,
    0,1,1,0,1,1,1,0,0,1,0,1,1,0,0,1,1,0,1,1,1,0,0,0,0,
    1,1,1,0,0,0,1,0,1,1,1,0,0,1,0,0,0,0,0,1,0,1,1,0,1}
```

现在我们定义一个聚类函数，

```
⇒ f=ClusterClassify[trainX,Method → "DBSCAN"]
⇐ ClassifierFunction[...]
```

然后图 3.31 显示了结果

```
⇒ Show[{DensityPlot[f[{u,v}],{u,-1.1,2.1},{v,-0.7,1.2},
    PlotPoints → 50],p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_199_0.png)

不幸的是，对于第一个坐标 $x \geq 1$，两个聚类之间的边界实际上为零，这使得该方法对噪声或测量误差非常敏感。

我们将在下一节看到，*谱聚类*可以最大化这个边界，从而得到一个稳健的聚类。

### Python

现在我们使用 Python，参数为 ε = 0.2 和 min_samples = 5。让我们加载聚类函数，

```
from sklearn.cluster import DBSCAN
db = DBSCAN(eps=0.2, min_samples=5,metric='euclidean')
```

训练该方法，

```
y_db=db.fit_predict(X)
```

得到的标签是，

```
y_db
```

⇐ {0,1,1,0,1,1,0,1,0,1,0,1,1,1,0,0,0,1,0,0,1,1,0,1,0,1,1,1,1,
0,0,0,1,1,1,1,1,0,0,1,1,0,0,1,1,0,0,0,1,1,0,1,1,0,1,0,0,1,
0,0,1,0,1,0,1,0,0,0,1,0,0,1,1,1,1,0,0,1,0,0,1,1,1,1,0,0,
0,1,1,0,0,1,0,1,1,1,1,0,1,1,1,0,0,0,1,0,0,1,0,0,0,0,0,1,
0,1,1,0,0,0,1,0,1,0,0,1,1,1,0,0,0,1,1,1,1,0,1,0,1,1,0,0,0,
0,1,1,0,1,1,1,0,0,1,0,1,1,0,0,1,1,0,1,1,1,0,1,1,0,0,0,0,
1,1,1,0,0,0,1,0,1,1,1,0,0,1,0,0,0,0,0,1,0,1,1,0,1}
⇒ yP=%;
```

我们可以比较两个代码的误差。

Python 误差
⇒ Norm[yP-y]
⇐ 0

Mathematica 误差
⇒ Norm[index-y]
⇐ 2

正如预期的那样，Mathematica 提供了四个错误的、错误聚类的点。

### 3.3.2 脑部 MRI 分割

医学图像处理是当今最具挑战性和新兴的领域。磁共振成像（MRI）是开发分类系统的基础。从磁共振（MR）脑部图像中提取、识别和分割感染区域是一个重要但枯燥且耗时的任务，由放射科医生或临床专家执行，最终的分类准确性仅取决于他们的经验。为了克服这些限制，有必要使用计算机辅助技术。

提高分类准确率的效率并降低识别复杂度在医学影像中扮演着重要角色。
让我们考虑一个脑部MRI，见图3.32。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_201_0.png)

图3.32 脑部MRI图像

让我们采用DBSCAN方法的不同参数值，以研究它们对聚类的影响（Qixiang et al. 2003）。
过低的邻域半径（ε）和过少的邻居数量会导致产生过多的聚类，见图3.33。

```
⇒ ClusteringComponents[img01,Method → {"DBSCAN",
    "NeighborsNumber" → 3,"NeighborhoodRadius" → 0.01}]//Colorize
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_201_1.png)

图3.33 DBSCAN方法在ε = 0.01且NeighborsNumber = 3时的结果

增加最小邻居数量会导致聚类更加碎片化。最小邻居数的最优值大约是数据维度加一，或更高。在我们的案例中，设为2+2=4，且ε = 0.1，见图3.34。

```
⇒ ClusteringComponents[img01,Method → {"DBSCAN",
    "NeighborsNumber" → 4,"NeighborhoodRadius" → 0.1}]//Colorize
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_202_0.png)

图3.34 DBSCAN方法在ε = 0.1且NeighborsNumber = 4时的结果

现在我们只得到了少数几个聚类。然而，将ε减小到0.053，我们可以得到一个更真实的分割，见图3.35。

```
⇒ ClusteringComponents[img01,Method → {"DBSCAN",
    "NeighborsNumber" → 4,"NeighborhoodRadius" → 0.053}]//Colorize
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_202_1.png)

图3.35 DBSCAN方法在ε = 0.053且最小邻居数 = 4时的结果

毫无疑问，DBSCAN方法参数的适当调整是其最薄弱的环节。

## 3.4 谱聚类

### 基本理论

它利用数据相似性（亲和性）矩阵的谱（特征值）在聚类之前进行降维，以便在更低维度上进行聚类。执行谱聚类需要三个主要步骤（Han et al. 2017）：

1.  为我们要聚类的$N$个对象创建一个相似性图。
2.  计算其亲和性矩阵的前$k$个特征向量，为每个对象定义一个特征向量。
3.  在这些特征上运行$k$-means，将对象分成$k$个类别。

图3.36展示了谱聚类方法的通用框架。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_203_0.png)

图3.36 谱聚类方法的框架

谱聚类在图像处理等高维应用中非常有效。理论上，在满足某些条件时它能很好地工作。然而，可扩展性是一个挑战。在大型矩阵上计算特征向量代价高昂。谱聚类可以与其他聚类方法结合，例如双聚类（Aoullay 2018）。

### 3.4.1 非线性数据集 Moons

现在我们将解决上一节讨论的月亮聚类问题。

加载必要的程序，

```python
from numpy import array, matrix
from scipy.io import mmread, mmwrite
import numpy as np
```

加载数据集。现在我们考虑更多的数据。

```python
from sklearn.datasets import make_moons
X, y = make_moons(n_samples=1500,noise=0.05,random_state=0)
```

为*Mathematica*提供数据，

```python
mmwrite('pubi.mtx',X)
```

```python
mmwrite('puba.mtx',[y])
```

为*Mathematica*读取数据

```mathematica
⇒ trainX=Import["pubi.mtx"];
⇒ clusters=Import["puba.mtx"];
```

为可视化准备数据，

```mathematica
⇒ total=MapThread[{#1,#2}&,{trainX,First[clusters]}];
⇒ clust1=Select[total,#[[2]]==0&];
⇒ clust2=Select[total,#[[2]]==1&];
```

```mathematica
⇒ pclust1=Map[#[[1]]&,clust1];
⇒ pclust2=Map[#[[1]]&,clust2];
```

两个聚类可以在图3.37中看到。

```mathematica
⇒ p0=ListPlot[{pclust1,pclust2},PlotStyle → {Pink,Green}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_204_0.png)

让我们尝试通过*谱聚类*来分离这两个集合。在这种情况下，需要给出聚类的数量。

### *Mathematica*

对于这种方法，我们不需要给出聚类的数量。为了构建相似性图，可以预先指定一个参数ε-邻域。每个顶点都连接到落在半径为ε的球内的顶点，其中ε是一个需要调整的实数值，以捕捉数据的局部结构。

```mathematica
⇒ c=FindClusters[trainX,
    Method → {"Spectral","NeighborhoodRadius" → 0.047}];
⇒ n=Length[c]
⇐ 3

⇒ ListPlot[Table[c[[i]],{i,1,n}]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_205_0.png)

图3.38 ε = 0.047时聚类后的月亮数据集

然而，仅凭这个参数无法完全控制过程，见图3.38，因为其中涉及了*K-Means聚类*。因此，指定聚类数量可能更有效，见图3.39。

```mathematica
⇒ c=FindClusters[trainX,2,Method → "Spectral"];
⇒ n=Length[c]
⇐ 2
⇒ ListPlot[Table[c[[i]],{i,1,n}]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_205_1.png)

图3.39 两个聚类（n = 2）时聚类后的月亮数据集

为了可视化聚类的区域和边界，我们计算聚类数据元素的标签。

```mathematica
⇒ index=Table[0,{i,1,1500}];
⇒ Do[If[MemberQ[c[[2]],trainX[[i]]],index[[i]]=1],{i,1,1500}];
⇒ cuki=MapThread[Flatten[{#1,#2}]&,{trainX,index}];
```

图3.40显示了两个聚类的区域。可以看出，边界被最大化了，因此这个结果比上一节中DBSCAN方法提供的结果更稳健。

```mathematica
Show[{p0,ListDensityPlot[cuki,Mesh -> None,
    InterpolationOrder -> 0,ColorFunction -> "SouthwestColors"],p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_206_0.png)

**图3.40** 两个聚类（$n = 2$）时月亮数据集的聚类区域

### Python

现在让我们加载相应的*Python*聚类程序，

```python
from sklearn import cluster
spectral = cluster.SpectralClustering(n_clusters=2,
    eigen_solver='arpack',affinity="nearest_neighbors")
```

在大型矩阵上计算特征值通常需要缩放（Luxburg 2007）。因此，先进行缩放，然后进行预测，我们得到

```python
from sklearn.preprocessing import StandardScaler
X = StandardScaler().fit_transform(X)
spectral.fit(X)
y_pred = spectral.labels_.astype(np.int)
```

误分类元素的范数，

```python
import numpy
```

```python
from numpy import linalg as LA
```

```python
LA.norm(y_pred-y)
```

⇐ 0.

### 3.4.2 图像着色

作为谱聚类的一个应用，让我们考虑一个着色问题。图3.41显示了一幅灰度图像，我们希望对其进行着色。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_207_0.png)

图3.41 一幅灰度图像

这可以使用Mathematica的内置函数完成，见图3.42。

```mathematica
Colorize[img]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_207_1.png)

图3.42 通过Mathematica内置函数着色的灰度图像

然而，我们希望使用谱聚类方法来解决这个问题。让我们考虑图像的数据矩阵

```mathematica
imgData=ImageData[img];
imgData[[1,2]]
0.619608
{m,n}=Dimensions[imgData]
{107,150}
```

我们收集像素值

```mathematica
index={};value={};
Do[AppendTo[index,{i,j}];
   AppendTo[value,imgData[[i,j]]],{i,1,m},{j,1,n}]
mn=Dimensions[value]
{16050}
```

然后让我们对它们进行聚类，创建一个聚类函数

```mathematica
⇒ c=ClusterClassify[value,Method → "Spectral"]
```

```mathematica
⇐ ClassifierFunction[...]
```

我们为数据元素分配标签

```mathematica
⇒ cucu=Map[c[#]&,value];
```

使用与七个聚类对应的以下颜色，

```mathematica
⇒ colorVector={{0.1`,0.5`,0.3`},{1,0.9`,0.32`},{0.75`,0.65`,0.1`},
    {0.45`,0.53`,0.4`},{0.86`,0.33`,0.41`},{0.14`,0.84`,0.63`},
    {0.42`,0.36`,0.75`}};
```

```mathematica
⇒ szin=Map[RGBColor[#]&,colorVector]
```

```mathematica
⇐ { , , , , , , }
```

可以根据聚类为数据元素分配不同的颜色，

```mathematica
⇒ colorData={};
⇒ Do[AppendTo[colorData,colorVector[[cucu[[i]]]]],{i,1,First[mn]}];
```

将着色的像素排列成107×150的矩阵形式

```mathematica
⇒ cacaData=Partition[colorData,150];
```

我们得到了灰度图像的着色形式，见图3.43

```mathematica
⇒ Image[cacaData]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_208_0.png)

图3.43 通过谱聚类着色的灰度图像

## 3.5 聚类方法比较

### 3.5.1 聚类分析质量的度量

轮廓分析可用于研究所得聚类之间的分离距离。轮廓图展示了每个样本点与其所在簇中其他点的接近程度，从而提供了一种直观评估聚类数等参数的方法。该度量的取值范围为[-1, 1]。

聚类性能可通过以下公式计算评估：

$$s_i = \frac{b - a_i}{\max(a_i, b)}$$

其中 $a_i$ 是第 $i$ 个样本与其所在簇中所有其他点的平均距离，$b$ 是该样本与最近邻簇中所有其他点的平均距离。轮廓系数的平均值称为轮廓分数。*Python* 有一个内置函数

```python
from sklearn import metrics
s=metrics.silhouette_score(X, prediction, 'euclidean')
s
```

轮廓系数（即这些值）接近1表明样本远离相邻簇。值为0表示样本位于两个相邻簇的决策边界上或非常接近该边界，而负值则表明这些样本可能被分配到了错误的簇。

### 3.5.2 最优聚类数

在此示例中，轮廓分析用于选择最优的聚类数。轮廓图显示，对于给定数据，聚类数 $n_{clusters}$ 为3、5和6都是不佳的选择，因为存在轮廓分数低于平均水平的簇，并且轮廓图的大小波动很大。在决定选择2还是4时，轮廓分析则显得更为模棱两可。

此外，从轮廓图的厚度可以直观地看出簇的大小。当 $n_{clusters}$ 等于2时，簇0的轮廓图较大，这是因为3个子簇被合并成了一个大簇。然而，当 $n_{clusters}$ 等于4时，所有轮廓图的厚度大致相似，因此簇的大小也相近，这一点也可以从右侧的带标签散点图中得到验证。

## 3.5 聚类方法比较

```python
from __future__ import print_function

from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_samples, silhouette_score

import matplotlib.pyplot as plt
import matplotlib.cm as cm
import numpy as np

# Generating the sample data from make_blobs
# This particular setting has one distinct cluster and
# 3 clusters placed close
# together.
X, y = make_blobs(n_samples=500,
                  n_features=2,
                  centers=4,
                  cluster_std=1,
                  center_box=(-10.0, 10.0),
                  shuffle=True,
                  random_state=1)  # For reproducibility

range_n_clusters = [2, 3, 4, 5, 6]

for n_clusters in range_n_clusters:
    # Create a subplot with 1 row and 2 columns
    fig, (ax1, ax2) = plt.subplots(1, 2)
    fig.set_size_inches(18, 7)

    # The 1st subplot is the silhouette plot
    # The silhouette coefficient can range
    # from -1, 1 but in this example all
    # lie within [-0.1, 1]
    ax1.set_xlim([-0.1, 1])
    # The (n_clusters+1)*10 is for inserting blank space
    # between silhouette
    # plots of individual clusters, to demarcate them clearly.
    ax1.set_ylim([0, len(X) + (n_clusters + 1) * 10])

    # Initialize the clusterer with n_clusters value and
    # a random generator
    # seed of 10 for reproducibility.
    clusterer = KMeans(n_clusters=n_clusters, random_state=10)
    cluster_labels = clusterer.fit_predict(X)

    # The silhouette_score gives the average value for
    # all the samples.
    # This gives a perspective into the density and
    # separation of the formed
    # clusters
    silhouette_avg = silhouette_score(X, cluster_labels)
    print("For n_clusters =", n_clusters,
          "The average silhouette_score is :", silhouette_avg)

    # Compute the silhouette scores for each sample
    sample_silhouette_values = silhouette_samples(X, cluster_labels)

    y_lower = 10
    for i in range(n_clusters):
        # Aggregate the silhouette scores for samples belonging to
        # cluster i, and sort them
        ith_cluster_silhouette_values = sample_silhouette_values[cluster_labels == i]

        ith_cluster_silhouette_values.sort()

        size_cluster_i = ith_cluster_silhouette_values.shape[0]
        y_upper = y_lower + size_cluster_i

        color = cm.nipy_spectral(float(i) / n_clusters)
        ax1.fill_betweenx(np.arange(y_lower, y_upper),
                           0, ith_cluster_silhouette_values,
                           facecolor=color, edgecolor=color, alpha=0.7)

        # Label the silhouette plots with their cluster numbers at the middle
        ax1.text(-0.05, y_lower + 0.5 * size_cluster_i, str(i))

        # Compute the new y_lower for next plot
        y_lower = y_upper + 10  # 10 for the 0 samples

    ax1.set_title(
        "The silhouette plot for the various clusters.")
    ax1.set_xlabel("The silhouette coefficient values")
    ax1.set_ylabel("Cluster label")

    # The vertical line for average silhouette score of all the values
    ax1.axvline(x=silhouette_avg, color="red", linestyle="--")

    ax1.set_yticks([])  # Clear the yaxis labels / ticks
    ax1.set_xticks([-0.1, 0, 0.2, 0.4, 0.6, 0.8, 1])

    # 2nd Plot showing the actual clusters formed
    colors = cm.nipy_spectral(cluster_labels.astype(float) / n_clusters)
    ax2.scatter(X[:, 0], X[:, 1], marker='.', s=30, lw=0, alpha=0.7,
                c=colors, edgecolor='k')

    # Labeling the clusters
    centers = clusterer.cluster_centers_
    # Draw white circles at cluster centers
    ax2.scatter(centers[:, 0], centers[:, 1], marker='o',
                c="white", alpha=1, s=200, edgecolor='k')

    for i, c in enumerate(centers):
        ax2.scatter(c[0], c[1], marker='$%d$' % i, alpha=1,
                    s=50, edgecolor='k')

    ax2.set_title("The visualization of the clustered data.")
    ax2.set_xlabel("Feature space for the 1st feature")
    ax2.set_ylabel("Feature space for the 2nd feature")

    plt.suptitle(("Silhouette analysis for KMeans clustering on sample data "
                  "with n_clusters = %d" % n_clusters),
                 fontsize=14, fontweight='bold')

    plt.show()
```

当 n_clusters = 2 时
平均轮廓分数为：0.7049787496083261

当 n_clusters = 3 时
平均轮廓分数为：0.5882004012129721

当 n_clusters = 4 时
平均轮廓分数为：0.6505186632729437

当 n_clusters = 5 时
平均轮廓分数为：0.56376469026194

当 n_clusters = 6 时
平均轮廓分数为：0.4504666294372765

结果可见于图3.44、3.45、3.46、3.47和3.48。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_212_0.png)

图3.44 聚类数为2时样本数据的KMeans聚类轮廓分析

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_213_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_213_1.png)

图3.45 聚类数为3时样本数据的KMeans聚类轮廓分析

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_213_2.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_213_3.png)

图3.46 聚类数为4时样本数据的KMeans聚类轮廓分析

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_214_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_214_1.png)

### 3.5.3 鹦鹉图像分割

让我们考虑以下鹦鹉图像（图3.49），

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_215_0.png)

图3.49 待分割的鹦鹉图像

分割是通过采用不同方法的像素聚类来完成的。图像数据的大小

```
⇒ datap=ImageData[img];
⇒ Dimensions[datap]
⇐ {526,800,3}
```

### 聚类RGB像素向量

```
⇒ X = Flatten[datap, 1];Dimensions[X]
⇐ {420800,3}
```

首先我们使用KMeans方法。考虑3个聚类

```
⇒ XC=FindClusters[X,3,Method → "KMeans"];
```

在RGB颜色空间中可视化聚类后的RGB像素向量（图3.50）

```
⇒ ListPointPlot3D[XC, PlotStyle → PointSize[0.001],
  AxesLabel → {Red, Green, Blue}, BoxRatios → {1, 1, 1}]
```

## 采用聚类进行分割

```mathematica
AbsoluteTiming[c=ClusteringComponents[
    img,3,Method -> "KMeans",PerformanceGoal -> "Quality"];
{0.835659,Null}
```

让我们为分割后的图像着色（图 3.51）

```mathematica
Colorize[c, ColorFunction -> "RoseColors",
    ColorRules -> {0 -> Black}]
```

图 3.51 使用 3 个聚类分割后的图像

聚类的质量可以通过计算聚类的轮廓系数来确定。这里我们使用内置的 *Python* 函数。

## 聚类的标签

```mathematica
=> index=Map[#-1&,c]//Flatten;
=> index//Dimensions
<= {420800}
```

## 聚类的数量

```mathematica
=> nc=Max[index]+1
<= 3
```

## 为 *Python* 保存数据

```mathematica
=> Export["predi.mtx",{index}]
<= predi.mtx
=> Export["predX.mtx",X]
<= predX.mtx
```

## 在 *Python* 中读取数据，

```python
from numpy import array, matrix
from scipy.io import mmread, mmwrite
import numpy as np
```

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_samples, silhouette_score
```

```python
index=mmread('predi.mtx')
```

```python
X=mmread('predX.mtx')
```

然后我们可以应用 *Python* 的内置函数，

```python
ind=index[0]
from sklearn import metrics
```

```python
s=silhouette_score(X,ind,'euclidean',sample_size=20000)
s
```

<= 0.457202

除了应用不同的聚类方法（如 DBSCAN 和谱聚类）外，还进行了不同固定聚类数量的进一步 KMeans 聚类。对于后两种方法，聚类数量由方法本身自动确定。结果汇总在表 3.1 和表 3.2 中。

## 表 3.1 分类方法比较

| 方法 | 运行时间 [秒] | 轮廓系数 | 聚类数量 |
|---|---|---|---|
| KMeans | 0.77 | 0.43 | 2 |
| KMeans | 0.84 | 0.46 | 3 |
| KMeans | 1.25 | 0.44 | 4 |
| KMeans | 1.55 | 0.46 | 5 |
| DBSCAN | 1.63 | 0.14 | 2 (自动) |
| 谱聚类 | 2.83 | 0.35 | 2 (自动) |

## 表 3.2 分割后的图像

| 方法 | 分割后的图像 | 方法 | 分割后的图像 |
|---|---|---|---|
| KMeans 聚类=2 | ![image](image_1) | KMeans 聚类=3 | ![image](image_2) |
| KMeans 聚类=4 | ![image](image_3) | KMeans 聚类=5 | ![image](image_4) |
| DBSCAN 聚类=4 | ![image](image_5) | 谱聚类 聚类=5 | ![image](image_6) |

考虑到外观质量、聚类过程的运行时间和轮廓系数，具有 2 个聚类的 KMeans 方法似乎是最佳选择。

## 3.6 将时间序列转换为图像

将时间序列转换为图像在时间序列的分类和聚类中都很有用，因为卷积神经网络可以非常有效地处理图像。

有许多应用，例如，可以通过处理图像来检测飞机某个部件的异常行为并提前更换，甚至可以在着陆和起飞过程中识别异常！

在起飞/着陆期间，检测系统会记录某些重要的飞行参数，如高度和速度。这些记录是时间序列，可以转换为图像（见图 3.52）。这些图像将作为卷积神经网络的输入，然后该网络可以判断起飞/着陆期间是否发生异常。这里的卷积神经网络基本上是基于输入图像进行分类。

有许多经典技术可以执行此转换过程，例如

- 递归图，
- 格拉姆角场，
- 马尔可夫转移场。

这里我们将讨论格拉姆角场方法。

### 3.6.1 格拉姆角场

格拉姆角场方法为时间序列的每个 $(x_i, x_j)$ 元素创建一个时间相关性矩阵。首先，它将时间序列重新缩放到范围 $[a, b]$，其中 $-1 \le a < b \le 1$。然后，通过取其反余弦值来计算缩放后时间序列的极坐标。最后，对于格拉姆角求和场 (GASF)，它计算角度之和的余弦值；对于格拉姆角差场 (GADF)，它计算角度之差的正弦值，参见例如 Wang 和 Oates (2015)。

GADF 的算法如下：
假设给定一个时间序列，
$$X = \{x_1, x_2, ..., x_N\}.$$

归一化值表示为 $\hat{x}_i$
$$\hat{x}_i = \frac{(x_i - x_{\min}) + (x_i - x_{\max})}{x_{\max} - x_{\min}}.$$

第二步是将归一化时间序列中的每个值转换为极坐标。
我们使用以下变换：
$$\phi_i = \arccos(\hat{x}_i)$$
$$r_i = \frac{t_i}{N},$$
其中 $t_i \in N$ 表示数据点 $x_i$ 的时间戳。
最后，GADF 方法定义了其自身的“特殊”内积为：
$$G_{i,j} = <x_i, x_j> = \sin(\phi_i - \phi_j)$$

以下代码可以执行此算法：

```mathematica
=> scaling[x_,max_,min_]:=((x-min)+(x-max))/(max-min)
=> GADF[X_,t_]:=Module[{nm,min,max,meanS,\[Phi]m,rm,GADfm,i,j,img},
    nm=Length[t];
    min=Min[X];max=Max[X];
    meanS=Map[scaling[#,min,max]&,X];
    \[Phi]m = Map[ArcCos[#]&,meanS];
    rm=Map[#,t]/nm;
    GADfm=Table[1,{i,1,nm},{j,1,nm}];
    Do[GADfm[[i,j]]=Sin[\[Phi]m[[i]]-\[Phi]m[[j]]],{i,1,nm},{j,1,nm}];
    img=Image[GADfm]//Colorize];
```

### 3.6.2 数值示例

为了说明此方法，让我们考虑以下时间序列，

```mathematica
=> nm1=1000;)
=> data1=Table[(Sin[3i 0.01]+Sin[7i 0.01])/Sin[i 0.01],{i,1,1000}];)
```

```mathematica
⇒ ListPlot[data1, Joined → True]
```

见图 3.53，

图 3.53 示例时间序列，其中自变量通常是时间

应用上述格拉姆角差场 (GADF) 的算法，我们得到时间序列的图像表示，见图 3.54。

```mathematica
⇒ tm=Table[i, {i, 1, n1}];)
⇒ im1=GADF[data1, tm]
```

图 3.54 通过格拉姆角差场 (GADF) 计算得到的时间序列图像表示

### 3.6.3 比较两个时间序列

让我们稍微修改一下我们的示例时间序列，将参数 p1 改为 2.9997（而不是 3），p2 改为 7.0001（而不是 7）（图 3.55）。

```mathematica
⇒ z=1000;p1=2.9997;p2=7.0001;p3=1;
⇒ data2=Table[(Sin[p1 i 0.01]+Sin[p2 i 0.01])/Sin[p3 i 0.01],
    {i,1,z}];
```

```mathematica
⇒ ListPlot[data2, Joined → True]
```

图 3.55 稍作修改的时间序列

现在，将其转换为图像

```mathematica
⇒ im2=GADF[data2, tm];
```

这两幅图像非常相似（图 3.56），

```mathematica
⇒ GraphicsGrid[{{im1, im2}}]
```

图 3.56 通过格拉姆角差场 (GADF) 计算得到的两个相似时间序列的图像表示。（在第一幅图中，红色区域有黄色的短水平线）

让我们使用自编码器技术将图像维度降低到 2，

```mathematica
⇒ reduced=DimensionReduce[{im1, im2}, 2, Method → "AutoEncoder"];
```

为了使两幅图像更易区分，让我们将第二幅图像中的蓝色改为绿色（图 3.57 和 3.58），

```mathematica
⇒ im12={im1, ImageRecolor[im2, Blue → Green]}
```

图 3.57 该图显示了通过降维后从图像形式计算得到的两个时间序列的表示

```mathematica
⇒ ListPlot[MapThread[Labeled[#1,#2]&, {reduced, iml2}], Frame → True, PlotStyle → Red]
```

图 3.58 该图表示了两个不同时间序列在其图像变换的二维子空间中的表示

不言而喻，也可以使用更高阶的降维技术。此技术可用于时间序列的分类和聚类。

## 参考文献

Aoullay A (2018) Spectral clustering for beginners. https://towardsdatascience.com/spectral-clustering-for-beginners-d08b7d25b4d8
Fernandez A (2019) From time to space! Time series converted into images to train CNNs. https://datascience.aero/time-space-time-series-train-cnn/
Galbiati J, Allende H, Becerra C (2009) Dynamic image segmentation method using hierarchical clustering. In: CIARP 2009: progress in pattern recognition, image analysis, computer vision, and applications, pp 177–184 https://link.springer.com/content/pdf/10.1007%2F978-3-642-10268-4_21.pdf

## 参考文献

Han J, Kamber M, Pei J (2012) 数据挖掘：概念与技术，第3版。Elsevier，阿姆斯特丹。
https://jakevdp.github.io/PythonDataScienceHandbook/05.11-k-means.html

James G, Witten D, Hastie T, Tibshirani R (2013) 统计学习导论。Springer，柏林

Luxburg vU (2007) 谱聚类教程，统计与计算 17(4):1–32
http://www.kyb.mpg.de/fileadmin/user_upload/files/publications/attachments/Luxburg07_tutorial_4488%5b0%5d.pdf

Müller AC, Guido S (2017) Python机器学习入门。O’Reilly，塞瓦斯托波尔

Okabe M, Yamada S (2018) 使用提升约束K均值算法进行聚类？Front.Robot. AI, 2018年3月8日。
https://www.frontiersin.org/articles/10.3389/frobt.2018.00018/full

Pestunova I A, Rylkova SA, Berikov VB (2015) 用于多光谱图像分割的层次聚类算法，光电子学、仪器仪表与数据处理，51(4):1–10
https://www.researchgate.net/publication/283762749_Hierarchical_clustering_algorithms_for_segmentation_of_multispectral_images

Qixiang Y, Wen G, Wei Z (2003) 使用基于密度的聚类进行彩色图像分割。见：国际会议论文集 3:II- 401-4 卷.2，2003年8月
https://www.researchgate.net/publication/4028066_Color_image_segmentation_using_density-based_clustering

VanderPlas J (2016) 深入解析：K均值聚类。见：Python数据科学手册。O’Reilly，塞瓦斯托波尔。https://jakevdp.github.io/PythonDataScienceHandbook/05.11-k-means.html

Wang Z, Oates T (2015) 将时间序列编码为图像以进行视觉检查和分类，使用平铺卷积神经网络。见：AAAI研讨会

## 第4章
回归

回归是一种理解自变量或特征与因变量或结果之间关系的方法。一旦估计出因变量与自变量之间的关系，就可以预测结果。回归是统计学中的一个研究领域，构成了机器学习中预测模型的关键部分。它被用作预测建模中预测连续结果的方法，因此在预测和从数据中预测结果方面具有实用性。机器学习回归通常涉及在数据点中绘制一条最佳拟合线。通过最小化每个点与直线之间的距离来实现最佳拟合线。

回归是监督型机器学习的主要应用之一。回归是预测建模问题。监督型机器学习作为一种方法在两种情况下都是不可或缺的，因为分类和回归模型都依赖于带标签的输入和输出训练数据。训练数据的特征和输出必须带标签，以便模型能够理解其关系。

机器学习回归模型主要用于预测分析，以预测趋势和结果。回归模型将被训练以理解不同自变量与结果之间的关系。因此，模型可以理解可能导致期望结果的许多不同因素。由此产生的模型可以以多种方式和在各种环境中使用。可以从新的、未见过的数据中预测结果，可以预测和考虑市场波动，并且可以通过调整不同的自变量来测试活动。

## 4.1 K近邻回归

### 基本理论

如前一章所述，K近邻可用于聚类以及回归。基本上，该算法包含以下步骤：

- 1. 考虑特征空间中的实际数据点，
- 2. 计算其与每个数据点的距离，
- 3. 选择K个最近邻的平均值，作为下一个预测值。

在最后一步中，可以使用加权平均，其中权重是距离的倒数。这意味着距离更近的点对预测结果有更强的影响（Kanevski等人，2009年）。

在*Mathematica*中启动Python会话，

```
=> session=
StartExternalSession[<|"System" -> "Python",
"Version" -> "3.5.4","Executable" ->
"C:\Users\Ben\AppData\Local\Programs\Python\Python35\npython.exe"|>]//Quiet
```

```
<= ExternalSessionObject[
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_226_0.png)

### 4.1.1 分析KNeighbors回归器

我们将说明邻居数量对预测的影响。首先，我们说明该方法产生的是一个非平滑的预测器。用于预测函数 $y=f(X)$ 的训练和测试数据。

让我们从*Python*仓库下载一个小数据集，并将其分配为训练集和测试集，

```
import mglearn
X, y = mglearn.datasets.make_wave(n_samples=40)
from sklearn.model_selection import train_test_split
X_train, X_test, y_train,
y_test= train_test_split(X, y,random_state=0)
```

我们将这些值分配给*Mathematica*变量，以确保它们在*Mathematica*中也能进一步使用

```
X_train
<= {{0.085407},{1.85038},{-2.41397},{1.39196},{-0.35908},{0.645269},
{2.79379},{-1.17455},{-1.1723},{0.60669},{-1.72597},{-2.06403},
{0.14854},{-1.90905},{2.69331},{2.19706},{-2.60969},{2.70429},
{-1.80196},{1.99466},{-1.9769},{-0.26358},{-2.6515},{-0.801829},
{-2.16304},{-1.25263},{1.24844},{1.1054},{0.591951},{-0.752759}}
=> Xtrain=%;
```

```
X_test
<= {{-1.24713},{0.671117},{1.71106},{-2.06389},{-2.87649},
{-1.89957},{0.554487},{2.81946},{-0.40833},{-2.7213}}
=> Xtest=%;
```

```
y_train
<= {0.697986,1.87665,-1.41502,0.779321,0.0939886,0.0352788,
0.868933,0.0844854,0.0945257,1.00032,-1.5137,-2.47196,
-0.527347,-1.67303,1.53708,1.49417,-0.47411,0.331226,
-1.13455,0.754188,-2.08582,-0.986181,-1.52731,0.0975635,
-1.12469,-0.340907,0.229562,0.254389,0.0349788,-0.448221}
=> ytrain=%;
```

```
y_test
<= {0.372991,0.217782,0.966954,-1.38774,-1.0598,
-0.90497,0.436558,0.778964,-0.541146,-0.956521}
=> ytest=%;
```

### Mathematica

让我们可视化这两个集合。训练集

```
=> training=Map[Flatten[#,1]&,Transpose[Join[{Xtrain,ytrain}]]];
```

测试集

```
=> test=Map[Flatten[#,1]&,Transpose[Join[{Xtest,ytest}]]];
```

图4.1显示了用于训练（绿色圆盘）和测试（红色方块）的数据集。

```
=> p0=ListPlot[{training,test},PlotStyle -> {Green,Red},Frame -> True,
Axes -> None,PlotMarkers -> {Automatic,Large},AspectRatio -> 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_228_0.png)

采用 $k = 3$ 个邻居，预测函数 $f$ 为，

```
⇒ datatraining=Flatten[Xtrain] → Flatten[ytrain];
⇒ f=Predict[datatraining,Method → {"NearestNeighbors",
    "NeighborsNumber" → 3},PerformanceGoal → "Quality"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_228_1.png)

预测函数如图4.2所示，清楚地表明预测函数提供了局部的、分段的近似。

```
⇒ Show[{p0,Plot[f[x],{x,-3,3},PlotStyle → {Thin,Blue}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_228_2.png)

测试集上的预测误差可以可视化，见图4.3。

```
⇒ ftest=PredictorMeasurements[f,Flatten[Xtest] → ytest];
```

```
⇒ ftest["ComparisonPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_229_0.png)

图4.3 使用 $k = 3$ 个邻居在测试集上的预测误差

通常通过计算预测器的分数来衡量预测函数 $f(X)$ 的有效性，

$$\text{Score}(f) = 1 - \frac{\sum_{i=1}^{n} (y_i - f(X_i))^2}{\sum_{i=1}^{n} (y_i - \text{Mean}(y_i))^2}$$

分数越接近1.00，预测越好。这可以为训练集和测试集分别计算。

在我们的例子中，对于测试集，

```
⇒ u=Total[Map[#^2&,ytest-Map[f[#]&,Flatten[Xtest]]]]
⇐ 1.08677
```

以及

```
⇒ v=Total[Map[#^2&,ytest-Mean[ytest]]]
⇐ 6.56328
```

因此，测试集的分数为

```
⇒ 1-u/v
⇐ 0.834417
```

类似地，对于训练集，

# 4 回归

```
⇒ u=Total[Map[#²&,ytrain-Map[f[#]&,Flatten[Xtrain]]]]
⇐ 6.32668
```

以及

```
⇒ v=Total[Map[#²&,ytrain-Mean[ytrain]]]
⇐ 35.0381
```

那么训练集的得分是

```
⇒ 1-u/v
⇐ 0.819434
```

这两个得分彼此接近，因此预测是合适的。

## Python

加载过程，并在训练集上使用 $k = 3$ 进行预测（Singh 2018），

```
from sklearn.neighbors import KNeighborsRegressor
reg=KNeighborsRegressor(n_neighbors=3).fit(X_train,y_train)
prediction=reg.predict(X_test)
prediction
```

```
⇐ {-0.0539654,0.35686,1.13672,-1.89416,-1.13881,
    -1.63113,0.35686,0.912414,-0.446804,-1.13881}
```

结果与 *Mathematica* 的结果相同

```
⇒ Map[f[#] &, Flatten[Xtest]]
⇐ {-0.0539654,0.35686,1.13672,-1.89416,-1.13881,
    -1.63113,0.35686,0.912414,-0.446804,-1.13881}
```

现在让我们计算得分（Chen and Shah, 2018）。

```
print("Training set score: {:.2f}".
    format(reg.score(X_train, y_train)))
print("Test set score: {:.2f}".
    format(reg.score(X_test, y_test)))
```

```
Training set score: 0.82
Test set score: 0.83
```

现在我们将研究邻居数量对预测质量的影响。这里我们计算邻居 $k = 1$ 和 $k = 9$ 的测试集和训练集得分。

## Mathematica

## 4.1 K近邻回归

```
⇒ f=Predict[datatraining,Method → {"NearestNeighbors",
    "NeighborsNumber" → 1},PerformanceGoal → "Quality"]
```

```
⇐ PredictorFunction[...]
```

```
⇒ Show[{p0,Plot[f[x],{x,-3,3},PlotStyle → {Thin,Blue}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_231_0.png)

图 4.4 使用 k = 1 个邻居的K近邻回归预测

在这种情况下，训练集上没有误差，因此其得分为 1。

测试集上的得分

```
⇒ u=Total[Map[#²&,ytest-Map[f[#]&,Flatten[Xtest]]]]
⇐ 4.25309
```

以及

```
⇒ v=Total[Map[#²&,ytest-Mean[ytest]]]
⇐ 6.56328
```

那么

```
⇒ 1-u/v
⇐ 0.351987
```

现在对于 k = 9，

```
⇒ f=Predict[datatraining,Method → {"NearestNeighbors",
    "NeighborsNumber" → 9},PerformanceGoal → "Quality"]
```

```
⇐ PredictorFunction[...]
```

结果可以在图 4.5 中看到，这表明 k 值的增加可以在一定程度上“平滑”预测函数。

```
⇒ Show[{p0,Plot[f[x],{x,-3,3},PlotStyle → {Thin,Blue}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_232_0.png)

图 4.5 使用 $k = 9$ 个邻居的K近邻回归预测

测试集上的得分

```
⇒ u=Total[Map[#²&,ytest-Map[f[#]&,Flatten[Xtest]]]]
⇐ 2.27008
```

以及

```
⇒ v=Total[Map[#²&,ytest-Mean[ytest]]]
⇐ 6.56328
```

那么

```
⇒ 1-u/v
⇐ 0.654124
```

类似地，对于训练集，

```
⇒ u=Total[Map[#²&,ytrain-Map[f[#]&,Flatten[Xtrain]]]]
⇐ 9.51641
```

以及

```
⇒ v=Total[Map[#²&,ytrain-Mean[ytrain]]]
⇐ 35.0381
```

那么训练集的得分是

```
⇒ 1-u/v
⇐ 0.728399
```

所以我们又出现了轻微的*过拟合*，然而，得分值低于 $k = 3$ 的情况。

## **Python**

使用 *Python*，我们得到相同的结果。对于 $k = 1$，

## 4.1 K近邻回归

```
reg=KNeighborsRegressor(n_neighbors=1).fit(X_train,y_train)
```

```
print("Training set score: {:.2f}".
      format(reg.score(X_train, y_train)))
print("Test set score: {:.2f}".
      format(reg.score(X_test, y_test)))
```

Training set score: 1.00
Test set score: 0.35

对于 $k=9$，

```
reg=KNeighborsRegressor(n_neighbors=9).fit(X_train,y_train)
```

```
print("Training set score: {:.2f}".
      format(reg.score(X_train, y_train)))
print("Test set score: {:.2f}".
      format(reg.score(X_test, y_test)))
```

Training set score: 0.73
Test set score: 0.65

### 4.1.2 曲面重建

让我们考虑一个简单的曲面重建问题。
我们考虑一个一般的二阶曲面，见图 4.6。

```
⇒ t[x_,y_]:=ax+by+cx²+dxy+ey²
```

使用特定的参数值，我们创建合成数据集，

```
⇒ p1=Plot3D[t[x,y]/.{a → 1,b->11,c → 3,d → -4,
      e → -1},{x,-10,10},{y,-10,10},Mesh → 8,ColorFunction → Hue,
      MeshShading → {{Yellow,Orange},{Pink,Red}},BoxRatios → {1,1,1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_234_0.png)

让我们在 $[-10,10]\times[-10, 10]$ 区域的 $[x, y]$ 栅格上使用带有正态随机误差 $\mathcal{N}(0,30)$ 的测量函数数据值。误差直方图可以在图 4.7 中看到。

```
mathematica
Lerror=RandomVariate[NormalDistribution[0,30],{21,21}];
Histogram[Flatten[Lerror,1]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_234_1.png)

那么“测量”数据是

```
mathematica
dataPoints=Flatten[Table[{i,j,Lerror[[i+11,j+11]]+t[i ,j]}/.
{t -> 1,b -> 11,c -> 3,d -> -4,e -> -1}],{i,-10,10},{j,-10,10}],1];
```

图 4.8 显示了生成的带噪声数据点与原始曲面，

```
mathematica
p2=ListPointPlot3D[dataPoints,BoxRatios -> {1, 1, 1},
PlotStyle -> Blue];
Show[{p1,p2}]
```

## 4.1 K近邻回归

215

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_235_0.png)

图 4.8 数据值

现在，让我们基于这些带噪声的数据点重建原始曲面。为了使用线性模型，我们转换变量，

```
transform[r_, s_] = {r, s, r s, r^2, s^2}
{r, s, r s, r^2, s^2}
```

因此，我们不再使用具有两个变量的非线性模型，而是现在拥有一个具有五个变量的线性模型。使用 *Mathematica*，训练数据集是

```
ySet = Table[transform[i, j], {i, -10, 10}, {j, -10, 10}];
trainingdata = MapThread[#1 -> #2[[3]] &, {Flatten[ySet, 1], dataPoints}];
trainingdata[[1]]
{-10, -10, 100, 100, 100} -> -303.836
```

现在让我们使用 *k* = 3 的K近邻回归，

```
c = Predict[trainingdata, Method -> {"NearestNeighbors", "NeighborsNumber" -> 3}]
PredictorFunction[...]
```

这个函数可以应用于原始数据集，例如

```
c[transform[1, 1]]
20.1957
```

图 4.9 显示了近似的曲面，

```
p3 = Plot3D[c[transform[x, y]], {x, -10, 10}, {y, -10, 10}, BoxRatios -> {1, 1, 1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_236_0.png)

图 4.9 K近邻近似

我们可以比较近似曲面和原始曲面，见图 4.10。

```
Show[{p1, p3}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_236_1.png)

图 4.10 K近邻回归近似与原始曲面

近似误差分布的直方图可以在图 4.11 中看到。

```
error=Table[(t[x,y]/.{a -> 1,b -> 11,c -> 3,d -> -4,e -> -1})-c[transform[x,y]],{x,-10,10},{y,-10,10}];
Histogram[Flatten[Error,1]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_237_0.png)

图 4.11 在 $k = 3$ 情况下K近邻回归方法的近似误差

备注
曲面可以通过卷积进行平滑。

## 4.2 线性回归模型

### 基本理论

让我们假设我们有一个随机变量 $Y$ 的观测值 $\{y_1, y_2, \dots, y_n\}$，我们希望基于 $p$ 个独立解释随机变量 $\{X_1, X_2, \dots, X_p\}$ 的观测值 $\{\{x_{11}, x_{21}, \dots, x_{n,1}\}, \{x_{12}, x_{22}, \dots, x_{n,2}\}, \dots, \{x_{1p}, x_{2p}, \dots, x_{n,p}\}\}$ 来预测它。我们最初的假设是 $X_i$ 是独立的。矩阵形式的问题表示为：

$$y = \beta X + \epsilon$$

然后需要最小化以下目标，

$$\frac{1}{n} \sum_{i=1}^n \epsilon_i^2 = \frac{1}{n} \sum_{i=1}^n (y_i - \beta X_i)^2$$

以找到系数 $\beta$。这种技术是*普通最小二乘法 (OLS)*，并且可以从*最大似然法*推导出来，假设 $\epsilon_i$ 具有零均值的正态分布。使用 OLS 时，当独立性假设不再成立时，困难开始出现。使用*机器学习*术语，可能会发生过拟合，并且可以通过*正则化*来解决。我们试图通过向 OLS 目标函数引入惩罚项来处理问题。其思想是惩罚回归使用了太多相关的解释变量，如下所示（Zelesny 2016）：

## 4.2 线性回归模型

$$\frac{1}{n}\sum_{i=1}^{n}(y_i - \beta X_i)^2 + \lambda P_{\alpha}$$

其中

$$P_{\alpha} = \frac{1}{n}\sum_{j=1}^{p}\frac{1}{2}(1-\alpha)\beta_j^2 + \alpha|\beta_j|$$

当 $\lambda = 0$ 时，我们得到*普通最小二乘法*；否则，$\lambda > 0$，并且
如果 $\alpha = 0$，则为岭回归（L2范数正则化）
如果 $\alpha = 1$，则为Lasso回归（L1范数正则化）
如果 $\alpha \in (0,1)$，则为弹性网络回归（L2和L1范数混合正则化）

实际上，通常这意味着我们试图限制拟合函数的梯度。

### 4.2.1 小型数据集

让我们使用之前的小型数据集，但现在有60个元素，将其划分为训练集和测试集，

```python
import mglearn
from sklearn.model_selection import train_test_split
X, y = mglearn.datasets.make_wave(n_samples=60)
X_train, X_test, y_train,
y_test= train_test_split(X, y,random_state=0)
```

让我们也为*Mathematica*保存这些集合

```mathematica
X_train
```

$\Leftarrow$ {{2.45592},{-1.89087},{2.19706},{-1.90905},{-2.60969},{2.81751},
{-2.7213},{-2.79367},{0.5874},{-0.40833},{-2.46904},{0.0854066},
{-1.89957},{-2.06403},{-1.97686},{-1.17455},{1.6508},{0.671117},
{2.63699},{0.60669},{-1.72597},{1.71106},{-2.41397},{0.148539},
{0.975134},{0.280262},{-1.8241},{1.1054},{2.70429},{1.99466},
{-1.12973},{-0.26358},{-2.6515},{-0.801829},{-1.17232},
{-2.16304},{-1.25263},{1.24844},{-0.359085},{2.53125},
{0.591951},{-0.752759},{2.36896},{0.120408},{-1.44732}}
$\Rightarrow$ Xtrain=%;

```mathematica
X_test
```

$\Leftarrow$ {{-1.80196},{1.85038},{-1.04802},{0.554487},{2.81946},
{1.39196},{2.79379},{-2.72864},{-2.26777},{-1.24713},
{-2.06389},{-2.87649},{0.645269},{-0.0289385},{2.69331}}
$\Rightarrow$ Xtest=%;

```mathematica
y_train
```

$\Leftarrow$ {1.19813,-1.58832,1.2032,-1.27708,-0.83685,0.731414,-0.08137,
-0.447131,0.652134,-1.25636,-1.72409,0.979232,-0.945758,
-2.37365,-1.07676,-0.326911,0.250925,0.962506,1.01581,0.292629,
-1.30838,0.799001,-0.913907,0.261344,0.400123,0.239382,
-1.54665,0.812638,0.500159,1.07384,-0.025655,-0.385754,
-0.701173,0.13369,-0.196128,-0.752409,-0.746469,0.449716,
-0.934165,0.826142,1.17396,-1.18073,1.28948,0.77614,-0.751506}
$\Rightarrow$ ytrain=%;

```mathematica
y_test
```

$\Leftarrow$ {-1.11948,0.381098,-0.491317,0.658232,1.39516,
0.137729,0.950818,-1.03732,-1.71132,-0.178514,
-1.32036,-0.486472,-0.721426,-0.323096,0.709459}
$\Rightarrow$ ytest=%;

然后让我们可视化这两个集合，参见图4.12。

```mathematica
$\Rightarrow$ training=Map[Flatten[#,1]&,Transpose[Join[{Xtrain,ytrain}]]];
$\Rightarrow$ test=Map[Flatten[#,1]&,Transpose[Join[{Xtest,ytest}]]];
$\Leftarrow$ p0=ListPlot[{training,test},PlotStyle $\rightarrow$ {Green,Red},Frame $\rightarrow$ True,
Axes $\rightarrow$ None,PlotMarkers $\rightarrow$ {Automatic,Large},AspectRatio $\rightarrow$ 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_239_0.png)

图4.12 训练集（绿色）和测试集（红色）的数据点

### Mathematica

为了拟合回归线，我们使用*Mathematica*简单的`LinearModelFit`函数

```mathematica
$\Rightarrow$ lm=LinearModelFit[training,x,x];
$\Rightarrow$ model=lm//Normal
$\Leftarrow$ -0.0171112+0.441537 x
```

两种形式都可用于计算模型参数的近似值，

```mathematica
$\Rightarrow$ lm[0]
$\Leftarrow$ -0.0171112
```

或

```mathematica
$\Rightarrow$ model/.x $\rightarrow$ 0
$\Leftarrow$ -0.0171112
```

或者，也可以使用*Mathematica*的通用预测模型

```mathematica
$\Rightarrow$ datatraining=Flatten[Xtrain] $\rightarrow$ Flatten[ytrain];
$\Rightarrow$ plm=Predict[datatraining,Method $\rightarrow$ "LinearRegression"]
$\Leftarrow$ PredictorFunction[...]
```

线性模型的参数是：

截距，

```mathematica
$\Rightarrow$ plm[0]
$\Leftarrow$ -0.0193265
```

和系数，

```mathematica
$\Rightarrow$ plm[1]-plm[0]
$\Leftarrow$ 0.431938
```

更简单的方式，作为纯函数，

```mathematica
$\Rightarrow$ PredictorInformation[plm,"Function"]
$\Leftarrow$ -0.0193265+0.431938 #1&
```

### Python

使用*Python*，我们加载模型并进行预测（VanderPlas 2016），

```python
from sklearn.linear_model import LinearRegression
lr=LinearRegression().fit(X_train,y_train))
```

参数是

```python
print(lr.coef_)
← [0.44153666]
```

```python
print(lr.intercept_)
← -0.01711124414733381
```

例如，在 $x = 0.1$ 处的输入预测输出，

```python
po=lr.predict(0.1)
po
← (0.0270424)
```

输出可以赋值给*Mathematica*变量，

```mathematica
$\Rightarrow$ s=%;
```

并验证

```mathematica
$\Rightarrow$ lm[0.1]==First[s]
$\Leftarrow$ True
```

让我们将线性模型与数据点一起可视化，参见图4.13

```mathematica
$\Rightarrow$ Show[{p0,Plot[model,{x,-3,3}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_241_0.png)

比较训练集和测试集的效率（得分），

```python
print("Training set score: {:.2f}".format(reg.score(X_train, y_train)))
print("Test set score: {:.2f}".format(reg.score(X_test, y_test)))

Training set score: 0.66
Test set score: 0.69
```

将数据与预测值进行比较，并查看标准差，参见图4.14。

```mathematica
Show[{p0,Plot[{
    plm[x],
    plm[x]+StandardDeviation[plm[x,"Distribution"]],
    plm[x]-StandardDeviation[plm[x,"Distribution"]]},
    {x,-3,3},
    PlotStyle -> {Blue,Gray,Gray},
    Filling -> {2 -> {3}},
    Exclusions -> False,
    PerformanceGoal -> "Speed",
    PlotLegends -> {"Prediction","Confidence Interval"}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_242_0.png)

图4.14 拟合的线性模型，标准误差作为置信区间

模型参数的统计分析，参见表4.1

```mathematica
lm[{"ParameterConfidenceIntervalTable"},ConfidenceLevel->.99][[1]]
```

表4.1 线性模型的统计信息

| | 估计值 | 标准误差 | 置信区间 |
|---|---|---|---|
| 1 | -0.0171112 | 0.0854872 | {-0.247508, 0.213285} |
| x | 0.4415370 | 0.0484137 | { 0.311057, 0.572016} |

### 4.2.2 普通最小二乘法（OLS）的推广

当特征向量的维度很高时，OLS可能表现不佳。现在我们从*Python*仓库加载波士顿房价数据（Sargent and Stachurski 2017），

```python
import mglearn
import numpy as np
from sklearn.model_selection import train_test_split
X, y = mglearn.datasets.load_extended_boston()
X_train, X_test, y_train, y_test=
train_test_split(X, y,random_state=0)
```

```python
X_train
```

为*Mathematica*保存这些数据，

```mathematica
$\Rightarrow$ Xtrain=%;
Dimensions[Xtrain]
$\Leftarrow$ {379,104}
```

#### 训练集

```python
np.savetxt('M:\daTaXtrain.txt',X_train,fmt='%.5e')
```

```mathematica
$\Rightarrow$ XtrainT=Import["M:\daTaXtrain.txt","Table"];
Dimensions[XtrainT]
$\Leftarrow$ {379,104}
```

```python
np.savetxt('M:\daTaytrain.txt',y_train,fmt='%.5e')
```

```mathematica
$\Rightarrow$ ytrain=Import["M:\daTaytrain.txt","Table"];
```

#### 测试集

```python
np.savetxt('M:\daTaXtest.txt',X_test,fmt='%.5e')
```

```mathematica
$\Rightarrow$ Xtest=Import["M:\daTaXtest.txt","Table"];
```

```python
np.savetxt('M:\daTaytest.txt',y_test,fmt='%.5e')
```

```mathematica
ytest=Import["M:\daTaytest.txt","Table"];
```

在这种情况下，特征的数量（输入向量的维度）

```mathematica
$\Rightarrow$ Length[XtrainT[[1]]]
$\Leftarrow$ 104
```

我们有

```mathematica
$\Rightarrow$ Length[XtrainT]
$\Leftarrow$ 379
```

训练集中的元素，以及

```mathematica
$\Rightarrow$ Length[Xtest]
$\Leftarrow$ 127
```

测试集中的元素。

### Python

让我们尝试使用OLS回归

```python
from sklearn.linear_model import LinearRegression
lr=LinearRegression().fit(X_train,y_train)
```

现在系数向量包含104个元素

```python
lr.coef_
```

$\Leftarrow$ {-402.752,-50.071,-133.317,-12.0021,-12.7107,28.3053,54.492,
-51.7339,25.2603,36.4991,-10.1039,-19.6289,-21.3677,14.6474,
2895.05,1510.27,117.995,-26.5658,31.2488,-31.4464,45.2536,
⋮
143.234,-15.6741,-14.9732,-28.613,-31.252,24.5648,-17.8048,
4.03508,1.71068,34.4735,11.2186,1.14302,3.73717,31.3846}

$\Rightarrow$ coeffOLS=%;

```python
lr.intercept_
```

$\Leftarrow$ 31.6452

$\Rightarrow$ interceptOLS=%;

```python
print("Training set score: {:.2f}".
format(lr.score(X_train, y_train)))
print("Test set score: {:.2f}".
format(lr.score(X_test, y_test)))
```

Training set score: 0.95

Test set score: 0.61

### Mathematica

让我们也使用*Mathematica*来解决这个问题。

```mathematica
$\Rightarrow$ training=Map[Flatten[#,1]&,Transpose[Join[{XtrainT,ytrain}]]];
$\Rightarrow$ test=Map[Flatten[#,1]&,Transpose[Join[{Xtest,ytest}]]];
```

```mathematica
$\Rightarrow$ Dimensions[XtrainT]
$\Leftarrow$ {379,104}
```

模型输入变量的虚拟向量，

```mathematica
$\Rightarrow$ xx=Table[Subscript[x, i],{i,1,104}];
$\Rightarrow$ lm=LinearModelFit[training,xx,xx];
```

> MessageTemplate[LinearModelFit,rank]
设计矩阵的秩104小于模型中的项数105。基于此的模型和结果可能包含显著的数值误差。
{2,64,22,17.155778988823209065,Local}

设计矩阵是秩亏的，因此问题是病态的。

```mathematica
$\Rightarrow$ model=lm//Normal
$\Leftarrow$ {31.6407-402.622x₁-50.0681x₂-133.298x₃+18.1894x₄-12.7088x₅+
28.3039x₆+54.4875x₇-51.726x₈+25.2658x₉+36.4825x₁₀-10.1001x₁₁-
19.6246x₁₂-21.3651x₁₃+14.6492x₁₄+2894.85x₁₅+1509.1x₁₆+118.007x₁₇-
...
28.6087x₉₄-31.2507x₉₅+24.5645x₉₆-17.7924x₉₇+4.03026x₉₈+1.71074x₉₉+
34.4687x₁₀₀+11.2162x₁₀₁+1.1435x₁₀₂+3.73481x₁₀₃+31.3843x₁₀₄}
```

这个问题可以通过使用正则化来解决。有L2（岭回归）、L1（Lasso回归）正则化以及这两者的组合（弹性网络回归）。

### 4.2.3 岭回归

为了引入L2正则化，我们使用*Python*的岭回归，它使用正则化参数*alpha*，其默认值为*alpha = 1*。这个*alpha*对应于第4.2节定义中使用的*λ*。

### Python

```python
from sklearn.linear_model import Ridge
ridge=Ridge().fit(X_train,y_train)
```

模型系数，

```python
ridge.coef_
```

# 4 回归

```
coeffRidge = {-1.45195, -1.55626, -1.4585, -0.128253, -0.0852752, 8.3226, 0.254138,
    -4.94126, 3.90318, -1.05389, -1.58274, 1.02803, -4.0136, 0.436959,
    0.00361746, -0.874004, 0.745133, -1.48861, -1.67522, -1.44622,
    ...,
    1.82299, 1.97807, 1.82834, -7.13688, 1.10266, 1.42156, -1.31292,
    -6.76976, 1.82608, -2.35757, 0.0345818, 1.19002, -6.29852, 10.3651}
```

```
interceptRidge = 21.4172
```

### 比较训练集和测试集的得分

```
print("Training set score: {:.2f}".
      format(ridge.score(X_train, y_train)))
print("Test set score: {:.2f}".
      format(ridge.score(X_test, y_test)))
```

训练集得分：0.89
测试集得分：0.75

有了显著的改善，因为训练得分和测试得分彼此更接近了，比之前（见第4.2.2节）要好。
让我们增加正则化参数。使用 *alpha* = 10 的岭回归。

```
from sklearn.linear_model import Ridge
ridge10=Ridge(alpha=10).fit(X_train,y_train)
```

```
ridge10.coef_
```

```
coeffRidge10 = {-0.81369, 0.647624, -0.809069, 0.311198, -0.685926, 4.38593, -0.147446,
    -2.44272, 0.846353, -1.14693, -2.33239, 1.0695, -3.98476, -0.596589,
    0.00293204, -0.522603, 0.140364, -0.647905, -0.76348, -0.749429,
    ...,
    0.627694, 0.235255, 1.33926, -1.88592, 0.392763, -0.442962, -0.451262,
    -2.05805, -1.49556, -1.76754, -2.03784, 1.08037, -3.94939, 0.142122}
```

```
interceptRidge10 = 25.0084
```

```
print("Training set score: {:.2f}".
      format(ridge10.score(X_train, y_train)))
print("Test set score: {:.2f}".
      format(ridge10.score(X_test, y_test)))
```

## 4.2 线性回归模型

训练集得分：0.79
测试集得分：0.64

让我们展示不同回归器的系数：普通最小二乘法（OLS）、*alpha* = 1 和 *alpha* = 10 的岭回归，见图4.15，

```
p1=ListPlot[{coeffOLS,coeffRidge,coeffRidge10},
    PlotStyle -> {Green,Red,Blue},Frame -> True,Axes -> None,
    PlotMarkers -> {Automatic},AspectRatio -> 0.7,
    PlotRange -> {-30,30}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_247_0.png)

可以清楚地看到，岭回归将系数的值保持在最窄的区间内。

在 *Mathematica* 中，岭回归可以直接使用L2正则化，但是 *Python* 和 *Mathematica* 中的正则化参数量级并不一致。为了得到相似的结果，在 *Mathematica* 中应该使用比 *Python* 中高得多的值。

### Mathematica

训练集

```
ytrain=Flatten[ytrain];
datatraining=MapThread[#1 -> #2&,{XtrainT,ytrain}];
pr=Predict[datatraining,
    Method -> {"LinearRegression","L2Regularization" -> 900}]
```

```
PredictorFunction[
    Input type: NumericalVector (Length: 104)
    Method: LinearRegression
]
```

训练集得分，

```
u=Total[Map[#&,ytrain-Map[pr[#]&,XtrainT]]]
```

```
7775.53
```

以及

```
v=Total[Map[#&,ytrain-Mean[ytrain]]]
```

```
32331.8
```

那么训练集得分为

```
1-u/v
```

```
0.759509
```

测试集，

```
ytest=Flatten[ytest];
u=Total[Map[#&,ytest-Map[pr[#]&,Xtest]]]
```

```
3972.83
```

以及

```
v=Total[Map[#&,ytest-Mean[ytest]]]
```

```
10375.8
```

那么测试集得分为

```
1-u/v
```

```
0.617105
```

这些得分接近 *Python (alpha =10)* 的结果，即 (0.79 和 0.64)。

模型参数，

```
prI=PredictorInformation[pr,"Function"];
coeffT=Sort[Map[Reverse[#]&,Partition[Most[
    Cases[prI,_?NumberQ,Infinity]],2]],#1[[1]]<#2[[1]]&];
coeff=Drop[coeffT,{1,1}]
```

```
{{1,-0.81873},{2,0.386539},{3,-0.412599},{4,0.2587},{5,-0.466501},
    {6,4.71972},{7,-0.2042},{8,-0.674577},{9,0.12333},{10,-0.263636},
    {11,-1.32976},{12,0.672956},{13,-2.15085},{14,-0.652742},
    ...,
    {96,-0.317175},{97,-0.0253841},{98,-1.32674},{99,-1.09009},
    {100,-0.7421},{101,-2.02978},{102,0.568134},{103,-2.19772}}
```

截距值，

```
intersect=Total[coeffT[[1]]]
```

这意味着 *Mathematica* 中 L2 正则化 = 900 给出了与 *Python* 中 *alpha* =10 相似的结果。然而，一些系数差异相当大，见图4.16。

```
p1P=ListPlot[{coeffRidge10},PlotStyle -> {Blue},Frame -> True,
    Axes -> None,PlotMarkers -> {Automatic},AspectRatio -> 0.7,
    PlotRange -> {-10,10}];

Show[{p1P,ListPlot[Drop[coeff,{1,1}],PlotStyle -> Brown,
    Frame -> True,Axes -> None,PlotMarkers -> "▼",
    AspectRatio -> 0.7,PlotRange -> {-10,10}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_249_0.png)

图 4.16 *Mathematica* Ridge = 900 的系数（棕色 ▼）和 *Python* Ridge = 10 的系数（蓝色 ▼）

### 4.2.4 Lasso 回归

我们已经看到 *Lasso 回归* 使用 L1 正则化。现在让我们用 *Python* 代码来应用它，

```
from sklearn.linear_model import Lasso
lasso=Lasso().fit(X_train,y_train)
```

```
print("Training set score: {:.2f}".format(lasso.score(X_train, y_train)))
print("Test set score: {:.2f}".format(lasso.score(X_test, y_test)))
```

训练集得分：0.29
测试集得分：0.21

结果相当糟糕。让我们将 *alpha* 从 1 降低到 0.01，同时设置 *max_iter* = 10000。

```
lasso=Lasso(alpha=0.01,max_iter=100000).fit(X_train,y_train)
```

```
print("Training set score: {:.2f}".format(lasso.score(X_train, y_train)))
print("Test set score: {:.2f}".format(lasso.score(X_test, y_test)))
```

训练集得分：0.90
测试集得分：0.77

线性模型的系数为

```
lasso.coef_
```

```
{0.,0.,0.,0.,0.,0.,0.,0.,0.,-1.30684,10.9466,0.,0.,0.,-0.315327,0.,0.,0.,0.,0.,0.,0.,0.,-8.91227,0.,0.,0.,0.,2.09534,0.,0.,0.,0.,0.,0.,0.,0.,0.,0.,0.,0.,0.,0.,-4.0825,0.,6.66788,0.,0.,0.,0.,-4.40105,-2.1055,3.7759,0.,4.3838,0.,0.,0.18662,0.,-1.17594,-4.29006,0.,0.,-2.21607,0.,-1.8821,0.,0.,29.7405,-2.08168,0.,-12.0013,-11.1479,-11.6601,13.1169,-11.1537,0.,0.,3.47563,0.,0.,0.,-8.5663,0.,0.,0.,0.,-7.38806,0.,0.,1.00758,0.,0.,-7.5907,1.61169,0.,0.,-17.4313,0.,0.,0.,0.28683,-8.15767,17.4965}
```

非零系数的数量为，

```
Select[c,#!=0.&]//Length
```

```
33
```

让我们比较 *alpha* = 10 的回归模型与上述 Lasso 回归模型的系数大小，见图4.17

```
Show[{p1P,ListPlot[Drop[c,{1,1}],PlotStyle -> Brown,Frame -> True,
Axes -> None,PlotMarkers -> "▼",
AspectRatio -> 0.7,PlotRange -> {-20,20}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_251_0.png)

可以看到 Lasso 回归（L1 正则化）消除了大部分系数。从104个系数中只有33个是非零的，见图4.17。然而，这些非零系数的绝对值比 alpha = 10 的回归情况要高。

### Mathematica

现在让我们尝试直接使用 *L1 正则化* 的 *Mathematica*

```
pL=Predict[datatraining, Method -> {"LinearRegression",
    "L1Regularization" -> 10},PerformanceGoal -> "Quality",
    TimeGoal -> 60]
```

```
PredictorFunction[
    Input type: NumericalVector (Length: 104)
    Method: LinearRegression
]
```

训练集得分，

```
u=Total[Map[#²&,ytrain-Map[pL[#]&,XtrainT]]]
```

```
5059.41
```

以及

```
v=Total[Map[#²&,ytrain-Mean[ytrain]]]
```

```
32331.8
```

那么训练集得分为

```
1-u/v
```

```
0.843516
```

测试集，

```
ytest=Flatten[ytest];
u=Total[Map[#^2&,ytest-Map[pL[#]&,Xtest]]]
```

```
2569.9
```

以及

```
v=Total[Map[#^2&,ytest-Mean[ytest]]]
```

```
10375.8
```

那么测试集得分为

```
1-u/v
```

```
0.710339
```

这些值比 *Python* 的结果（0.9 vs. 0.84 和 0.77 vs. 0.71）稍差一些。
让我们看看系数。

```
f=Information[pL,"Function"]
```

```
23.5728+3.18472#6-0.304832#8+0.000527495#9-0.191188#11-2.00723#13+53.8063#17-19.0575#21+0.00832541#27+0.16029#31-11.2083#38-5.24492#44+0.000561929#45+0.745482#55+0.58123#57-0.0175075#60-0.133877#61-0.425707#63-0.0774075#66-4.20621#68+27.9787#69-3.19814#73-11.3455#74+3.25528#75-37.2008#76-1.6242#78-1.91935#83-0.478329#84-0.842248#86-1.34194#87-0.603847#88+0.000478878#90+0.000330873#91+0.000244214#92+0.236073#93-2.79445#98-0.285828#103+3.25104#104&
```

```
coeffT=Sort[Map[Reverse[#]&,Partition[Most[Cases[f,_?NumberQ,Infinity]],2]],#1[[1]]<#2[[1]]&];
coeff=Drop[coeffT,{1,1}]
```

```
{{-19.0575,17},{-11.3455,73},{-11.2083,31},{-5.24492,38},{-4.20621,66},{-3.19814,69},{-2.79445,93},{-2.00723,11},{-1.91935,78},{-1.6242,76},{-1.34194,86},{-0.842248,84},{-0.603847,87},{-0.478329,83},{-0.425707,61},{-0.304832,6},{-0.285828,98},{-0.191188,9},{-0.133877,60},{-0.0774075,63},{-0.0175075,57},{0.000244214,91},{0.000330873,90},{0.000478878,88},{0.000527495,8},{0.000561929,44},{0.00832541,21},{0.16029,27},{0.236073,92},{0.58123,55},{0.745482,45},{3.18472,23.5728},{3.25104,103},{3.25528,74},{27.9787,68},{53.8063,13}}
```

```
intersect=Total[coeffT[[1]]]
```

```
37.7992
```

现在我们有稍多一些（37 >33）的非零系数

```
Length[coeffT]
```

## 4.2 线性回归模型

但其中一些系数非常小，

```
⇒ Select[coeffT,Abs[[[2]]]>0.001&]//Length
```

```
← 36
```

### 4.2.5 弹性网络回归

#### Mathematica

弹性网络回归是岭回归和Lasso回归的结合。在 *Mathematica* 中，我们同时使用L2和L1正则化。

```
⇒ prL=Predict[datatraining,Method → {"LinearRegression",
    "L2Regularization" → 900,"L1Regularization" → 0.06,
    "OptimizationMethod" → "OrthantWiseQuasiNewton"},
    PerformanceGoal → "Quality"]
```

```
← PredictorFunction[
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_253_0.png)

训练集的得分，

```
⇒ u=Total[Map[#&,ytrain-Map[prL[#]&,XtrainT]]]
```

```
← 8806.36
```

以及

```
⇒ v=Total[Map[#&,ytrain-Mean[ytrain]]]
```

```
← 32331.8
```

那么训练集的得分是

```
⇒ 1-u/v
```

```
← 0.727625
```

对于测试集，

```
⇒ ytest=Flatten[ytest];
```

```
⇒ u=Total[Map[#&,ytest-Map[prL[#]&,Xtest]]]
```

```
← 3731.26
```

以及

```
⇒ 1-u/v
```

```
← 0.640388
```

系数为

```
⇒ f=PredictorInformation[prL,"Function"]
⇒ coeff=Select[Norm/@Most[Cases[f,_?NumberQ,Infinity]],
    Head[#]==Real&]
```

```
← {25.5063,0.0439521,2.22507×10⁻³⁰⁸,0.848023,0.26222,0.43368,0.26408,
    0.398289,4.52831,0.260777,0.599958,0.051432,0.268433,1.16701,
    0.565828,1.88054,0.604317,518.553,1.29274,14.1373,1.74552,
    :
    0.0387509,0.257668,0.694943,0.0950763,0.347543,0.0770126,
    1.12994,1.00366,0.640493,1.85389,0.478793,1.90365,1.05287}
```

#### Python

现在我们在 *Python* 中使用 *弹性网络回归*，即使用交叉验证技术（ElasticNetCV）的一个特殊变体。

```
import mglearn
X, y = mglearn.datasets.load_extended_boston()
from sklearn.model_selection import train_test_split
X_train, X_test, y_train,
    y_test= train_test_split(X,y,random_state=0)
from sklearn.linear_model import ElasticNetCV
regr=ElasticNetCV(cv=5,max_iter=10000,
    random_state=0).fit(X_train,y_train)
regr.coef_
```

```
← {-1.54547,-1.77251,-1.27239,0.,0.,9.04924,0.,-5.29649,5.07603,
    -0.310374,-0.695627,0.514146,-3.55111,0.,0.,-0.532312,0.161229,
    -1.44735,-1.1207,-1.5445,0.,-2.01746,-1.56299,-1.34282,-1.24166,
    :
    0.,1.29412,1.92353,2.27019,1.3436,-8.46854,0.657055,1.29418,
    -1.13382,-8.34995,1.80211,-1.95155,0.,1.2551,-6.57106,12.9617}
```

非零系数为，

```
⇒ coeffs=%;
⇒ Select[coeffs,Abs[#]>0.001&]//Length
← 86
```

```
regr.intercept_
```

```
← 20.5038
```

得分为

```
print("Training set score: {:.2f}".
      format(regr.score(X_train, y_train)))
print("Test set score: {:.2f}".
      format(regr.score(X_test, y_test)))
```

```
Training set score: 0.89
Test set score: 0.76
```

在这种情况下，*Python* 似乎比 *Mathematica* 更好，而对于 *Python*，Lasso提供的得分比弹性网络略高。

### 4.2.6 图像拼接

在图像处理中，一个常见问题是图像的 *几何变换*。为此，我们需要一个具有已知参数的变换模型。通常，我们必须根据对应点的坐标来确定模型的参数。作为说明，让我们考虑两张我们想要拼接在一起的图像，见图4.18。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_255_0.png)

让我们找出两张图像的对应点，见图4.19。使用 *Mathematica* 内置函数

```
⇒ z = ImageCorrespondingPoints[i1, i2, MaxFeatures → 15]
← {{{227.711,146.822},{258.595,167.002},{201.128,98.6972},
    {195.17,157.643},{197.124,132.347},{230.874,129.912},
    {264.313,140.17},{248.203,132.659},{246.535,97.1216},
    {176.331,112.359}},
   {{92.2366,154.393},{122.395,169.871},{62.6775,110.729},
    {59.3557,169.953},{60.2872,142.867},{93.5135,137.431},
    {125.084,144.26},{110.181,138.568},{107.16,104.919},
    {35.2501,122.952}}}
⇒ GraphicsGrid[{{HighlightImage[i1,z],HighlightImage[i2,z]}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_256_0.png)

图4.19 两张图像的对应点

我们可以根据对应点计算线性几何变换的参数，问题是超定的，我们使用 *RANSAC回归* 方法。

#### Mathematica

我们可以找到两张图像之间的线性几何变换，

```
⇒ tf=FindGeometricTransform[z[[1]],z[[2]],Method → "RANSAC"][[2]]

← TransformationFunction[{{0.540548, 0.00736743, 152.465}, {-0.135901, 0.932523, -0.20188}, {-0.0016377, 0.000289486, 1.}}]
```

然后可以相应地变换第二张图像，见图4.20。

```
⇒ {w,h}=ImageDimensions[i2];
⇒ i2t=ImagePerspectiveTransformation[i2,tf,DataRange → Full, PlotRange → {{0,First@tf[[w,0]]},{0,h}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_256_1.png)

图4.20 变换后的第二张图像

然后可以将第一张图像和变换后的第二张图像拼接起来，见图4.21。

```
⇒ ImageCompose[i2t, {i1,1}, Round@({w,h}/2)]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_256_2.png)

图4.21 拼接后的图像

#### Python

我们为 *Python* 保存两张图像对应点的坐标

```
⇒ Export["cuki.mtx",z[[2]]]
← cuki.mtx
⇒ Export["caki.mtx",z[[1]]]
← caki.mtx
```

现在可以从scikit-image包（skimage）加载线性几何变换

```
import math
import numpy as np
from skimage import transform as tf
```

加载对应点的坐标

```
src = mmread('cuki.mtx')
dst = mmread('caki.mtx')
```

计算变换参数并检查，

```
tform3=tf.ProjectiveTransform()
tform3.estimate(src, dst)
```

```
← True
```

参数为，

```
tform3.params
```

```
← {0.637741,0.0541895,160.326},
   {-0.123859,1.08258,-8.99475},{-0.0016613,0.000519999,1.07164}}
← jj=%;
```

然后是变换矩阵，

```
⇒ jj//MatrixForm
```

```
← \begin{pmatrix} 0.637741 & 0.0541895 & 160.326 \ -0.123859 & 1.08258 & -8.99475 \ -0.0016613 & 0.000519999 & 1.07164 \end{pmatrix}
```

对应的函数

```
⇒ tlft=LinearFractionalTransform[jj]
```

```
← TransformationFunction \begin{bmatrix} 0.637741 & 0.0541895 & 160.326 \ -0.123859 & 1.08258 & -8.99475 \ -0.0016613 & 0.000519999 & 1.07164 \end{bmatrix}
```

现在我们可以变换第二张图像，见图4.22。

```
⇒ i2t=ImagePerspectiveTransformation[i2,tlft,DataRange → Full,
    PlotRange → {{0,First@tlft[[w,0]]},{0,h}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_258_0.png)

图4.22 通过Python变换后的第二张图像

变换后的第二张图像将被拼接，见图4.23。

```
⇒ ImageCompose[i2t, {i1,1}, Round@({w,h}/2)]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_258_1.png)

图4.23 通过Python拼接后的图像

可以看出，两个代码计算出的变换矩阵的值不同。即使在对 *Python* 结果进行归一化之后，我们得到的矩阵也不同，

```
⇒ %//MatrixForm
← \begin{pmatrix} 0.595107 & 0.0505669 & 149.608 \ 0.115579 & 1.01021 & 8.39344 \ 0.00155024 & 0.000485237 & 1. \end{pmatrix}
```

在这种情况下，*Mathematica* 提供了稍好的质量，见图4.24

```
⇒ {img1,img2}
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_259_0.png)

图4.24 通过 *Mathematica*（左）和 *Python*（右）拼接后的图像

## 4.3 非线性回归模型

### 基本理论

让我们假设我们从一个随机变量 $Y$ 获得了观测值 $\{y_1, y_2, \dots, y_n\}$，我们感兴趣的是基于 $p$ 个独立解释随机变量 $\{X_1, X_2, \dots, X_p\}$ 的观测值 $\{\{x_{11}, x_{21}, \dots, x_{n,1}\}, \{x_{12}, x_{22}, \dots, x_{n,2}\}, \dots, \{x_{1p}, x_{2p}, \dots, x_{n,p}\}\}$ 来预测 $Y$。我们最初的假设是 $X_i$ 变量是独立的。现在我们正在寻找数据点的近似形式：

$$Y = \mathcal{F}(\beta X) + \epsilon$$

其中 $\mathcal{F}()$ 是其参数的非线性函数，即参数 $\beta$ 以及 $X$ 的函数。

然而有时，非线性仅存在于 $X$ 变量中，例如

$$Y = \beta \mathcal{F}(X) + \epsilon$$

## 4.3 非线性回归模型

在这种情况下，模型是非线性的，尽管这是一个线性回归问题，因为模型是**非线性函数**的线性组合，它具有线性系数 $\beta$，这些系数需要被估计。

第一个问题比第二个问题困难得多，并且常常导致对未知参数或系数的非线性全局优化任务。这里我们只讨论两种类型的模型，即多项式回归和更一般的支持向量回归，根据所使用的核函数类型，它既可以属于第一类也可以属于第二类。

### 4.3.1 多项式回归

这种类型的回归属于第二类，因为函数是基本函数的线性组合，这些基本函数是多项式。让我们考虑代数多项式。

在 *Python* 中生成合成数据集，

```python
import numpy as np
X = np.sort(5 * np.random.rand(40, 1), axis=0)
y = np.sin(X).ravel()
y[::5] += 3 * (0.5 - np.random.rand(8))
```

将其保存以供 *Mathematica* 使用

```python
np.savetxt('M:\dX.txt',X,fmt='%.5e')
np.savetxt('M:\yX.txt',y,fmt='%.5e')
```

将数据导入 *Mathematica*，

```mathematica
Xt=Import["M:\dX.txt","Table"];
yt=Import["M:\yX.txt","Table"];
```

#### Mathematica

让我们可视化数据，参见**图 4.25**。

```mathematica
data=Transpose[{Flatten[Xt],Flatten[yt]}];
p0=ListPlot[data,Frame -> True,PlotStyle -> Tiny,Axes -> None]
```

可以拟合一阶模型，

```mathematica
⇒ fitL=Fit[data,{1,x},x]
⇐ 1.3023 -0.449007 x
```

二阶模型，

```mathematica
⇒ fitP2=Fit[data,1,x,x²,x]
⇐ 0.356727 + 0.722628x - 0.235229x²
```

而使用三阶多项式的模型，

```mathematica
⇒ fitP3=Fit[data,1,x,x²,x³,x]
⇐ -0.617649 + 2.83055x - 1.29828x² + 0.144008x³
```

图 4.26 显示了拟合到数据集的不同多项式，二阶模型似乎是最好的（参见红线）。

```mathematica
⇒ Show[{p0,Plot[fitP3,{x,0,40},PlotStyle → {Thin,Red}],
    Plot[fitP2,{x,0,40},PlotStyle → {Thin,Black}],
    Plot[fitL,{x,0,40},PlotStyle → {Thin,Green}]}]//Quiet
```

显然，三阶模型提供了最佳的拟合。

#### Python

现在我们可以使用带有多项式特征模型的线性回归，

```python
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
```

准备二阶回归，

```python
regr = LinearRegression()
quadratic = PolynomialFeatures(degree=2)
X_quadratic = quadratic.fit_transform(X)
```

模型参数的估计

```python
clf=LinearRegression().fit(X_quadratic,y)
```

然后是截距，即零阶项的值，

```python
clf.intercept_
```

⇐ 0.356727

高阶项的系数是，

```python
clf.coef_
```

⇐ {0., 0.722627, -0.235229}

我们得到了与 *Mathematica* 给出的相同的模型，

⇒ fitP2
⇐ 0.356727 + 0.722628x - 0.235229x²

让我们预测 *x = 20* 处的函数值

```python
clf.predict(quadratic.fit_transform(20))
```

⇐ {-79.2822}

使用 *Mathematica*，

⇒ fitP2/.x → 20
⇐ -79.2823

三阶模型的估计类似

```python
regr = LinearRegression()
cubic = PolynomialFeatures(degree=3)
X_cubic = cubic.fit_transform(X)
```

```python
clf=LinearRegression().fit(X_cubic,y)
```

```python
clf.intercept_
```

⇐ -0.617648

```python
clf.coef_
```

⇐ {0., 2.83055, -1.29828, 0.144008}

```python
clf.predict(cubic.fit_transform(20))
```

⇐ {688.745}

使用 *Mathematica*，

⇒ fitP3/.x → 20
⇐ 688.746

### 4.3.2 支持向量回归 (SVR)

回归问题是在训练样本的基础上，寻找一个函数来近似从输入域到实数的映射。我们将假设输出与其训练值之间的差异称为输出的残差，作为该点拟合精度的指示。我们必须决定如何衡量这种精度的重要性，因为小的残差可能是不可避免的，而我们希望避免大的残差。损失函数决定了这种度量。每种损失函数的选择都会导致不同的整体回归策略。例如，最小二乘回归使用残差平方和（Christianini and Shawe-Taylor 2000）。

尽管有几种不同的方法是可能的，但我们将通过引入一个阈值测试精度 $\varepsilon$ 来提供回归泛化的分析，超过该阈值我们认为发生了错误。因此，我们的目标是提供一个界限，即随机抽取的测试点精度小于 $\varepsilon$ 的概率。

线性 $\varepsilon$-不敏感损失函数 $L^\varepsilon(x, y, f)$ 定义为

$L^\varepsilon(x, y, f) = (|y - f(x)|)_\varepsilon = \max(0, |y - f(x)| - \varepsilon)$

其中 $f$ 是定义在域 $X$ 上的实值函数，$x \in X$ 且 $y \in \mathbb{R}$。类似地，二次 $\varepsilon$-不敏感损失由下式给出

$L_{2}^{\varepsilon}(x, y, f) = (|y - f(x)|)_{\varepsilon}^{2}$

这个损失函数决定了偏离真实 $f(x)$ 的程度将受到多大的惩罚；对于小于 $\varepsilon$ 的偏差，不考虑惩罚。以下是损失函数的外观，参见图 4.27。线性 $\varepsilon$-不敏感损失函数在不同坐标系中的表示。$(x, y)$ 系统中的零误差范围（左），$(y, L^{\varepsilon})$ 系统中的误差变化（右）。后一个图表示了零误差范围之外的误差的线性变化。

图 4.27 $\varepsilon$-不敏感损失函数

例如，图 4.28 显示了 $\varepsilon=1$ 情况下的损失函数，

```mathematica
$\Rightarrow \varepsilon = 1;$
$\Rightarrow$ Plot[If[Abs[x]<$\varepsilon$, 0, Abs[x]-$\varepsilon$]], {x, -3, 3}]
```

图 4.28 $\varepsilon$-不敏感损失函数

这里，类似于支持向量分类器 (SVC)，我们也可以使用不同类型的核，例如多项式核，

$K(u, v) = (a + \langle u, v \rangle)^{d}$

其中 $d > 0$，是核的阶数。

属于径向基函数 (RBF) 族的*高斯核*也是一种常用的核类型，

$K(u, v) = \text{Exp}(-\beta |u - v|)$

让我们使用 *Python* 来使用多项式核和 RBF 核近似我们的数据集。

#### Python

加载 SVR 过程并对其进行参数化 (Kak 2018)，

```python
from sklearn.svm import SVR
import numpy as np
```

```python
svr_poly = SVR(kernel='poly', C=1e2, degree=3)
svr_rbf = SVR(kernel='rbf', C=1e3, gamma=0.3)
```

估计模型的系数，并将它们定义为预测函数，然后将它们应用于数据集的输入，我们得到

```python
y_poly = svr_poly.fit(X, y).predict(X)
y_rbf= svr_rbf.fit(X, y).predict(X)
```

为 *Mathematica* 提供结果

```mathematica
y_poly
```

```mathematica
← {0.833111,0.832611,0.831791,0.828543,0.826287,0.824534,0.824498,
0.823624,0.818742,0.81791,0.817593,0.815605,0.815078,0.809572,
0.789117,0.787873,0.787766,0.776232,0.733654,0.717255,0.705538,
0.634705,0.576441,0.572947,0.554049,0.546224,0.516203,0.313593,
0.230771,-0.0328292,-0.10323,-0.313898,-0.560151,-0.589567,
-0.606949,-1.07855,-1.10354,-1.2002,-1.26313,-1.72156}
⇒ ypoly=%;
```

让我们可视化 SVR 在三阶多项式核情况下提供的结果，参见图 4.29。

```mathematica
⇒ Show[{p0,ListPlot[Transpose[{Flatten[Xt],ypoly}],
Joined → True,PlotStyle → {Thin,Red}]}]
```

图 4.29 多项式核情况下的 SVR 近似

类似地

```mathematica
y_rbf
<= {-0.467642,0.117965,0.332581,0.632064,0.723807,0.772499,0.773344,
    0.792888,0.868541,0.877645,0.880909,0.89914,0.903411,0.937855,
    0.99157,0.993151,0.993282,1.00383,1.01165,1.00725,1.00208,
    0.937755,0.848987,0.84285,0.808327,0.793426,0.733453,0.280319,
    0.10125,-0.364257,-0.460335,-0.688867,-0.871518,-0.888746,
    -0.898533,-1.07061,-1.07526,-1.08928,-1.09505,-1.05904}
=> yrbf=%;
```

图 4.30 显示了 RBF 核情况下的近似。

```mathematica
=> Show[{p0,ListPlot[Transpose[{Flatten[Xt],yrbf}],
    Joined -> True,PlotStyle -> {Thin,Red}]}]
```

图 4.30 使用 RBF 核的 SVR 近似

可以看出，RBF 核提供了比多项式核更好的近似，这通常是正确的。

#### Mathematica

Mathematica 也能够使用 SVR，并且有一个额外的优势。也就是说，结果，即近似函数本身，可以以符号方式、解析形式定义。因此，它可以集成到任何其他高级编译代码中。

然而，Mathematica 没有内置的 SVR 函数，但有许多第三方代码。这里我们使用 Heikki Ruskeepää (2017) 开发的过程。

第一个模块执行任何用户定义核的 SVR，但以多项式或高斯作为基本核。该模块提供了解析形式

## 4.3 非回归模型

近似函数以及支持向量点的编号。

```
⇒ supportVectorRegression[data_, kernel_, {param_, c_, ε_},
    scaling_:False]:=Module[{m=Length[data],xx=N[Most/@data],
    yy=N[Last/@data],αα, α, ββ, β, zz, k, obj, val, sol, posα, posβ, sv, b, f},
    αα=Array[α,m];
    ββ=Array[β,m];
    zz=Table[ToExpression["x"<>ToString[i]],{i,Length[xx[[1]]]}];
    Switch[kernel,"polynomial",k[x_,z_]:=(1+x.z) ^ param,
        "Gaussian",k[x_,z_]:=Exp[-Total[(x-z) ^ 2]/(2param ^ 2)];
    obj=-Total[(αα-ββ) yy]-ε Total[αα+ββ]-
        1/(2c)Total[αα ^ 2 + ββ ^ 2] - 0.5Sum[(α[i]-β[i]) (α[j]-
        β[j])k[xx[[i]],xx[[j]]],{i,m},{j,m}];
    {val,sol}=FindMaximum[{obj,Total[αα-ββ]==0,Thread[αα>=0],
        Thread[ββ>=0]},Join[αα,ββ],Method → {"InteriorPoint",
        "Scaling" → scaling},AccuracyGoal → 8];
    posα=Flatten@Position[αα/.sol,z_/;z>10^-6];
    posβ=Flatten@Position[ββ/.sol,z_/;z>10^-6];
    sv=Sort@Join[posα,posβ];
    b=Mean@Table[yy[[i]]+ε+α[i]/c-Sum[(β[j]-α[j])k[xx[[i]],xx[[j]]],
        {j,m}],{i,posα}];
    f=Chop[(Sum[(β[i]-α[i])k[xx[[i]],zz],{i,m}]+b)/.sol,10^-6];
    {f,sv}]
```

第二个模块提供了带有ε-不敏感区域和支持向量点的近似曲线可视化。

```
⇒ supportVectorRegressionPlot[fit_, data_, sv_, ε_, opts___] :=
    Module[{xdata, ydata}, {xdata, ydata} = N[data];
    Show[ListPlot[data, PlotRange → All,
        PlotStyle → {Black, PointSize[Medium]}],
        Graphics[Circle[#, Offset[4]] & /@ (data[[sv]])],
        Plot[fit, {x1, Min@xdata, Max@xdata}, PlotStyle → Magenta],
        Plot[{fit + ε, fit - ε}, {x1, Min@xdata, Max@xdata},
            PlotStyle → {{Darker[Green], Dashing[Small]}}], opts]]
```

让我们使用多项式核，三阶模型。

```
⇒ {fit, sv} = supportVectorRegression[data, "polynomial",
    {3, 100, 0.3}] // Quiet
```

```
← { - 0.570647 - 2.49887(1 + 0.683345 x1)³ - 5.51006 (1 + 0.73845 x1)³ -
6.67777(1 + 0.762618 x1)³ - 10.9886(1 + 0.875769 x1)³ -
11.4699(1 + 0.892358 x1)³ + 69.1679(1 + 0.898521 x1)³ -
:
1.11172(1 + 4.56326 x1)³ + 0.350979(1 + 4.60986 x1)³,
{5,7,8,9,10,11,12,13,14,15,16,17,18,19,
20,21,26,31,33,34,35,37,38,39}}
```

图4.31展示了近似函数。

```
⇒ Show[{p0,supportVectorRegressionPlot[fit,data,sv,0.3],p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_268_0.png)

图4.31 使用三阶多项式核的近似

位于不敏感区域内的数据点不会影响残差，即损失函数值。
现在，让我们使用高斯核。

```
⇒ {fit,sv}=
supportVectorRegression[data,"Gaussian",{2,1000,0.3}]//Quiet
```

```
← {-1.2209 - 66.4909 e^(-1/8(0.0554427-x1)²) - 9.6771 e^(-1/8(0.683345-x1)²) -
36.3709 e^(-1/8(0.73845-x1)²) - 47.0074 e^(-1/8(0.762618-x1)²) - 88.4341 e^(-1/8(0.875769-x1)²) -
93.3876 e^(-1/8(0.892358-x1)²) + 712.9156 e^(-1/8(0.898521-x1)²) - 104.9449 e^(-1/8(0.935335-x1)²) -
:
35.1427 e^(-1/8(4.02302-x1)²) + 34.6850 e^(-1/8(4.05113-x1)²) + 34.2259 e^(-1/8(4.06756-x1)²),
{1,5,7,8,9,10,11,12,13,14,15,16,17,
18,19,20,21,26,31,32,33,34,35}}
```

图4.32展示了结果。

```
⇒ Show[{p0,supportVectorRegressionPlot[fit,data,sv,0.3],p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_269_0.png)

图4.32 高斯核情况下SVR的近似

*Mathematica* 为两种不同的核提供了几乎相同的近似，而 *Python* 代码在高斯核的情况下可以适当地近似数据集（Liu et al. 2018）。

### 4.3.3 土星环的边界

这个例子说明，有时可以避免回归，我们可以将插值作为回归的一个特例来使用。这可以通过消除“错误”数据，即所谓的异常值来实现。让我们考虑一张来自2016年卡西尼号的航天器视角图像，显示了土星的北半球。图片来自NASA/JPL – Caltech/空间科学研究所（图4.33）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_269_1.png)

图4.33 土星的北半球。图片来自NASA/JPL – Caltech/空间科学研究所

利用这张图像，我们希望通过拟合一条曲线来猜测环的外边界。为了获得边界上的一些点，我们首先移除图像的背景，见图4.34。

```
⇒ img1=RemoveBackground[img]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_270_0.png)

图4.34 移除背景后的图像

然后我们寻找这张图像的一些关键点，见图4.35。

```
⇒ corners=ImageCorners[img1,MaxFeatures → 40];
⇒ hu=HighlightImage[img1,corners]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_270_1.png)

图4.35 带有关键点的图像

为了选择周长上的点，我们计算这些点的凸包。

```
⇒ Needs["ComputationalGeometry`"]
```

内置函数将提供角点的编号。

```
⇒ convexhull=ConvexHull[corners]
⇐ {34,27,7,20,19,11,15,32,40,37,9,13,23,18,35}
```

这些点的坐标是：

```
⇒ pp=Map[corners[[#]]&,convexhull]
⇐ {{746.5,271.5},{738.5,284.5},{708.5,317.5},{625.5,367.5},
    {511.5,403.5},{232.5,403.5},{130.5,368.5},{44.5,214.5},
    {60.5,188.5},{88.5,158.5},{224.5,88.5},{618.5,87.5},
    {676.5,113.5},{691.5,122.5},{742.5,170.5}}
```

因此我们选择了周长上的点，见图4.36。

```
⇒ hu=HighlightImage[img1,pp]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_271_0.png)

让我们将一个椭圆拟合到这些周长点上。椭圆的一般形式为：
$$Ax^2 + Bxy + Cy^2 + Dx + Ey + F = 0$$

### 备注

对于有噪声的数据，应考虑约束条件：
$$B^2 - 4AC < 0$$

使用 *Mathematica*，

```
⇒ lin=#1^2,#1,#2,2#1#2,#2^2&@@@pp;
⇒ lm=LinearModelFit[lin,{1,a,b,c,d},{a,b,c,d}]
⇐ FittedModel[-71352.4-0.246181a+214.937b+507.896c-0.0396957d]
⇒ lm["ParameterTable"]
```

| | 估计值 | 标准误差 | t-统计量 | P-值 |
|---|---|---|---|---|
| 1 | -71352.4 | 99.228 | -719.076 | 6.65759×10⁻²⁵ |
| a | -0.246181 | 0.000555238 | -443.379 | 8.38011×10⁻²³ |
| b | 214.937 | 0.460803 | 466.439 | 5.04728×10⁻²³ |
| c | 507.896 | 0.39964 | 1270.88 | 2.2389×10⁻²⁷ |
| d | -0.0396957 | 0.000394002 | -100.75 | 2.27349×10⁻¹⁶ |

```
⇒ pa=lm["BestFitParameters"];
⇒ w[x_,y_]:=pa.{1,x^2,x,y,2xy}-y^2;
⇒ cc=ContourPlot[w[x,y]==0,{x,0,800},{y,0,500},
    ContourStyle → {Thick,Red},Epilog → Point[points]];
```

### 模型方程

```
⇒ TraditionalForm[-w[x,y]==0]
⇒ 0.246181x²+0.0793913xy-214.937x+y²-507.896y+71352.4==0
⇒ Show[{img1,cc}]
```

结果如图4.37所示。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_272_0.png)

或者，与其将椭圆拟合到这些点上，我们展示一种更通用的技术来估计周长的其他点，作为替代方案可以是参数回归，或者在我们的情况下是插值。我们寻找函数

$x = x(t)$

$y = y(t)$

其中 $(x(t), y(t))$ 是周长上点的坐标。我们将使用连接凸包相邻点的直线段的长度，见图4.38。

```
HighlightImage[img1, PlanarGraphPlot[corners, convexhull]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_272_1.png)

让我们计算属于不同点的这些参数值。闭合凸包，

```
data=Join[pp, {First[pp]}];
```

然后参数值为：

```
n=Length[data];
```

```
=> t={0};
    Do[t=AppendTo[t,Last[t]+Norm[data[[i+1]]-data[[i]]]],{i,1,n-1}]
```

将这些参数分配给 $x_i$ 和 $y_i$ 坐标，我们得到 $(x_i, t_i)$ 和 $(y_i, t_i)$ 的列表。

```
=> dataxt=MapThread[{#1,#2[[1]]}&,{t,data}];
=> datayt=MapThread[{#1,#2[[2]]}&,{t,data}];
```

现在我们对 $x(t)$ 和 $y(t)$ 使用插值而不是回归。

```
=> xatInt=Interpolation[dataxt,InterpolationOrder -> 3];
=> yatInt=Interpolation[datayt,InterpolationOrder -> 2];
```

然后我们可以使用参数图来可视化外边界线，见图4.39。

```
=> par=ParametricPlot[{xatInt[u],yatInt[u]},{u,0,Max[t]},
    PlotStyle -> {Thick,Red}];
=> Show[{hu,par}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_273_0.png)

图4.39 估计的土星环边界线

插值不需要假设椭圆。

## 4.4 稳健回归模型

### 基本理论

*稳健拟合* 指的是一种估计技术，它不仅能够抵抗数据集中的小规模噪声，而且偶尔也能抵抗大规模测量误差（异常值），从而准确地估计模型参数。*异常值的定义* 并不容易。也许从实际的角度来看，我们可以说，那些出现在数据集中会导致参数估计结果发生剧烈变化的数据点可以被标记为异常值。

基本上有两种不同的方法来处理异常值：

## 4.4 稳健回归模型

a) 降低异常值的权重，
b) 剔除异常值。

降低异常值的权重意味着我们不会将标记为异常值的某些数据点直接剔除，而是在参数估计过程中，在目标函数中以较低的权重考虑它们。这种技术就是*局部回归*方法。

另一种技术则试图识别那些在参数估计过程中“制造麻烦”的数据点。所谓麻烦，是指它们在数据集中的存在会显著改变参数估计的结果。这种技术的代表之一是*RANdom SAmple Consensus*（RANSAC）方法。

这两种技术都在某种程度上消除了异常值。然而，在存在异常值的情况下，也使用一些更温和的方法。

在回归模型中，估计参数最简单且比最小二乘估计对异常值更不敏感的方法是使用*最小绝对偏差*。即便如此，粗大误差（异常值）仍然可能对模型产生相当大的影响，这促使人们研究更稳健的方法。

1973年，Huber引入了回归的ML估计（Huber 1973）。ML代表“最大似然类型”。该方法对响应变量中的异常值具有稳健性。这可以被视为普通最小二乘法的推广，因为它可以应用于任何误差分布。误差分布可以通过*期望最大化*方法进行估计（Awange et al. 2018）。

### 4.4.1 局部回归（loess）

让我们使用提供臭氧浓度、太阳辐射、温度和风力强度之间关系的环境数据集。

```
⇒ env=Rest[Import["M:\environmental.txt","Table"]];
⇒ {no,ozone,radiation,temperature,wind}=env//Transpose;
```

这里我们考虑臭氧浓度与风力强度之间的关系，见图4.40。

```
⇒ data=Transpose[{wind,ozone}];
⇒ pdata=ListPlot[data,AspectRatio → 1,PlotRange → All,
    AxesOrigin → {0,0},PlotStyle → PointSize[0.02],
    Frame → True, FrameLabel → {"wind","ozone concentration"}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_275_0.png)

图4.40 臭氧浓度与风力强度之间的关系

### Mathematica

我们通过一个$p$阶多项式曲线局部处理数据。归一化的[-1, 1]数据值将被加权，见下图4.41，

```
Plot[T[u], {u, -1, 1}, Frame -> True,
FrameLabel -> {"Normalized data value", "Local weight"}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_275_1.png)

图4.41 数据点在相对位置(0,0)周围的局部权重值

执行局部一阶或二阶回归的*Mathematica*函数是，

```
localRegress[data_, localpols_, α_, λ_] :=
Module[{xx, ff, a, b, n, x, q, xwei, y}, {xx, ff} = data; a = Min[xx];
b = Max[xx]; n = Length[xx]; x = Range[a, b, (b - a)/(localpols - 1)];
q = Floor[α n]; xwei = {#, Table[ww[i, #, xx, q], {i, n}]} & /@ x;
Interpolation[{#[[1]], Normal[LinearModelFit[data, y^Range[0, λ],
y, Weights -> #[[2]] + 10^-15]] /. y -> #[[1]]} & /@ xwei]
```

其中输入参数为：

*data* – $(x, y)$ 数据对

*localpols* – 区间内应用的局部点数

*α* – 平滑参数，*α* ≤ 1。较小的值导致较少的平滑，而接近1则导致较强的平滑

*λ* – *局部多项式*的阶数（1或2）

让我们使用一阶和二阶多项式应用该方法，

```
⇒ {fit1,fit2}=
    {localRegress[data,20,0.9,1],localRegress[data,20,0.9,2]};
```

图4.42显示了结果

```
⇒ GraphicsGrid[{Map[Show[{pdata,Plot[#[x],{x,2,21},
    PlotStyle → {Thin,Red}]//Quiet}]&,{fit1,fit2}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_276_0.png)

图4.42 使用一阶和二阶多项式的局部回归

让我们为*Python*保存这些数据

```
⇒ Export["M:\wind.mtx",{wind}];
⇒ Export["M:\ozone.mtx",{N[ozone]}];
```

### Python

在*scikit*中没有这样的“内置”函数。但是可以使用*loess.py*函数。让我们加载一些必要的程序（Mayorov 2018），

```
import numpy as np
import pandas as pd
import scipy
import matplotlib.pyplot as plt
import seaborn as sns
```

该函数的定义是

```
import numpy as np
import pandas as pd
import scipy
```

```
def loc_eval(x, b):
    """
    使用局部加权回归参数评估 'x'。
    loess 中使用的多项式阶数从 b 推断。
    假设 'x' 是一个标量。
    """
    loc_est = 0
    for i in enumerate(b): loc_est+=i[1]*(x**i[0])
    return(loc_est)

def loess(xvals, yvals, alpha, poly_degree=1):
    """
    对 xvals 和 yvals 执行局部加权回归。
    `loess` 函数内部使用的变量：
        n       => xvals 中的数据点数
        m       => LOESS 评估点数
        q       => 用于每个局部加权回归的数据点数
        v       => 用于评估 LOESS 的 x 值位置
        locsDF=> 包含每个位置 v 的局部回归详细信息
        evalDF=> 包含每个 v 的实际 LOESS 输出
        X       => n-by- (poly_degree+1) 设计矩阵
        W       => 每个局部回归的 n-by-n 对角权重矩阵
        y       => yvals
        b       => 局部回归系数估计值。
                    b = `(X^T*W*X)^T*W*y`。注意在最近的 numpy 版本中 `@`
                    替代了 `np.dot`。
        local_est => 局部回归的响应
    """
    # 按 xvals 对数据集排序。
    all_data = sorted(zip(xvals, yvals), key=lambda x: x[0])
    xvals, yvals = zip(*all_data)

    locsDF = pd.DataFrame(
                columns=[
                    'loc','x','weights','v','y','raw_dists',
                    'scale_factor','scaled_dists'
                    ])

    evalDF = pd.DataFrame(
                columns=[
                    'loc','est','b','v','g'
                    ])

    n = len(xvals)
    m = n + 1
    q = int(np.floor(n * alpha) if alpha <= 1.0 else n)
    avg_interval = ((max(xvals)-min(xvals))/len(xvals))
    v_lb = max(0,min(xvals)-(.5*avg_interval))
    v_ub = (max(xvals)+(.5*avg_interval))
    v = enumerate(np.linspace(start=v_lb, stop=v_ub,
                    num=m), start=1)
```

```
for i in v:
    iterpos = i[0]
    iterval = i[1]
    # 确定 iterval 的 q 个最近的 xvals。
    iterdists = sorted([(j, np.abs(j-iterval)) \n            for j in xvals], key=lambda x: x[1])
    _, raw_dists = zip(*iterdists)
    # 通过第 q 个最近的 raw_dist 缩放局部观测值。
    scale_fact = raw_dists[q-1]
    scaled_dists = [(j[0],(j[1]/scale_fact)) \n            for j in iterdists]
    weights = [(j[0],((1-np.abs(j[1]**3))**3 \n            if j[1]<=1 else 0)) for j in scaled_dists]

    # 从每个元组中移除 xvals：
    _, weights     = zip(*sorted(weights,
                        key=lambda x: x[0]))
    _, raw_dists   = zip(*sorted(iterdists,
                        key=lambda x: x[0]))
    _, scaled_dists = zip(*sorted(scaled_dists,
                        key=lambda x: x[0]))

    iterDF1 = pd.DataFrame({
                'loc'          :iterpos,
                'x'            :xvals,
                'v'            :iterval,
                'weights'      :weights,
                'y'            :yvals,
                'raw_dists'    :raw_dists,
                'scale_fact'   :scale_fact,
                'scaled_dists' :scaled_dists
                })

    locsDF    = pd.concat([locsDF, iterDF1])
    W         = np.diag(weights)
    y         = yvals
    b         = np.linalg.inv(X.T @ W @ X) @ (X.T @ W @ y)
    local_est = loc_eval(iterval, b)
    iterDF2   = pd.DataFrame({
                'loc':[iterpos],
                'b'  :[b],
                'v'  :[iterval],
                'g'  :[local_est]
                })
    evalDF = pd.concat([evalDF, iterDF2])

# 重置返回的 DataFrame 的索引。
locsDF.reset_index(inplace=True)
locsDF.drop('index', axis=1, inplace=True)
locsDF['est'] = 0; evalDF['est'] = 0
locsDF = locsDF[['loc','est','v','x','y','raw_dists',
        'scale_fact','scaled_dists','weights']]
```

## 重置 evalDF 的索引

```python
evalDF.reset_index(inplace=True)
evalDF.drop('index', axis=1, inplace=True)
evalDF = evalDF[['loc','est', 'v', 'b', 'g']]

return(locsDF, evalDF)
```

## 导入数据文件

```python
import numpy as np
from numpy import array, matrix
from scipy.io import mmread, mmwrite

xv=mmread('M:\wind.mtx')
xvals=xv[0]

yv=mmread('M:\ozone.mtx')
yvals=yv[0]
```

## 使用线性局部回归

```python
regsDF, evalDF = loess(xvals, yvals, alpha=.9, poly_degree=1)
```

## 预测的 "wind" 值

```python
l_x=evalDF['v'].values
l_x
```

<= {2.21712,2.38438,2.55164,2.71889,2.88615,3.05341,3.22067,3.38793,
3.55519,3.72245,3.88971,4.05697,4.22423,4.39149,4.55875,4.726,
4.89326,5.06052,5.22778,5.39504,5.5623,5.72956,5.89682,6.06408,
:
18.274,18.4413,18.6085,18.7758,18.943,19.1103,19.2776,19.4448,
19.6121,19.7793,19.9466,20.1138,20.2811,20.4484,20.6156,20.7829}
=> u=%;

## 预测的 "ozone" 值

```python
l_y=evalDF['g'].values
l_y
```

<= {117.46,115.406,113.357,111.315,109.279,107.251,105.23,103.219,
101.217,99.2251,97.2435,95.2725,93.3119,91.3615,89.4207,87.489,
85.566,83.6514,81.7446,79.8453,77.953,76.0674,74.1876,72.3127,
:
17.8324,17.6265,17.4198,17.2126,17.0051,16.7974,16.5898,16.3824,
16.1755,15.9692,15.7637,15.5592,15.3557,15.1536,14.9531,14.7544}
=> v=%;

让我们在 *Mathematica* 中可视化结果，见图 4.43。

```mathematica
p1=ListPlot[Transpose[{u,v}],
    PlotStyle -> {Thin,Red},Joined -> True];
Show[{pdata,p1}]
```

![图 4.43 使用一阶局部多项式的局部回归](img/d6024d26b2bfb5e1c9aa1346722d3c00_280_0.png)

图 4.43 使用一阶局部多项式的局部回归

我们可以对二阶多项式进行同样的操作

```python
regsDF, evalDF = loess(xvals, yvals, alpha=.9, poly_degree=2)

l_x=evalDF['v'].values
l_x
```

<= {2.21712,2.38438,2.55164,2.71889,2.88615,3.05341,3.22067,3.38793,
3.55519,3.72245,3.88971,4.05697,4.22423,4.39149,4.55875,4.726,
4.89326,5.06052,5.22778,5.39504,5.5623,5.72956,5.89682,6.06408,
:
18.274,18.4413,18.6085,18.7758,18.943,19.1103,19.2776,19.4448,
19.6121,19.7793,19.9466,20.1138,20.2811,20.4484,20.6156,20.7829}
=> u=%;

```python
l_y=evalDF['g'].values
l_y
```

<= {35.951,132.584,129.252,125.958,122.703,119.488,116.315,113.187,
110.105,107.071,104.085,101.148,98.2602,95.4215,92.6315,89.8898,
87.1962,84.5504,81.952,79.4004,76.8951,74.4355,72.0205,69.6488
:
19.3864,19.41,19.4416,19.4814,19.5295,19.586,19.6512,19.7252,
19.8083,19.9007,20.0026,20.1143,20.2362,20.3688,20.5126,20.6683}
=> v=%;

```mathematica
p1=ListPlot[Transpose[{u,v}],
    PlotStyle -> {Thin,Red},Joined -> True];
```

结果见图 4.44。

```mathematica
Show[{pdata,p1}]
```

![图 4.44](img/d6024d26b2bfb5e1c9aa1346722d3c00_281_0.png)

## 4.4 稳健回归模型

### 4.4.2 期望最大化

该技术本质上是一种软双向聚类方法，可用于异常值剔除。
让我们考虑以下合成数据集，见图 4.45。

```mathematica
data=Map[#, (Sqrt[10] x^(7/9)) +
    RandomReal[{-2.6,1.9}]/.x -> #&,Range[0.2,30,0.1]];
dataAlt=Map[If[RandomInteger[{0,1}]==1&&#[[2]]>10.5,
    {#[[1]],1.5 #[[2]]},#]&,data];
pL=ListPlot[dataAlt,AxesLabel -> {"x","y"},PlotRange -> All,
    PlotStyle -> PointSize[0.012],AspectRatio -> 1,Frame -> True]
```

![图 4.45](img/d6024d26b2bfb5e1c9aa1346722d3c00_282_0.png)

作为初步方法，让我们采用普通最小二乘法（OLS），

```mathematica
ye=Fit[dataAlt, {1,x,Sqrt[x]},x]
```

<= 1.37543 +1.33926 Sqrt[x]+0.177643 x

近似的误差

```mathematica
ε =Map[#[[2]]-ye/.x -> #[[1]]&,dataAlt];
```

让我们为 *Python* 保存生成的合成数据，

```mathematica
m=Partition[ ε ,1];(*data for Python*)
```

误差分布不是高斯分布（图 4.46）。

```mathematica
pH=Histogram[ ε ,Automatic,"PDF"]
```

![图 4.46](img/d6024d26b2bfb5e1c9aa1346722d3c00_282_1.png)

第二个峰值表明存在异常值。我们假设存在两个高斯分布的混合。一个是内点数据的误差分布，另一个是异常点数据的误差分布。然后，*期望最大化*算法将识别出两个不同分布的元素。结果将是一个取值在 [0, 1] 之间的隶属函数。

## 期望最大化（EM）算法

让我们考虑一个由以下形式的混合模型表示的双分量高斯混合，

$N_{12}(x) = \eta_1 N(\mu_1, \sigma_1, x) + \eta_2 N(\mu_2, \sigma_2, x)$

其中

$N(\mu_i, \sigma_i, x) = \frac{e^{-\frac{(x-\mu_i)^2}{2\sigma_i^2}}}{\sqrt{2\pi}\sigma_i}, \quad i=1,2$

并且 $\eta_i$ 是受以下条件约束的隶属权重

$\eta_1 + \eta_2 = 1$

如果我们知道所有 $x_i$ 元素的隶属关系，那么我们就可以计算两个分布的参数（$\mu$, $\sigma$），例如 $\mu_1$

$\mu_1 = \frac{1}{n_1} \sum_{i}^{n_1} x_{i,1}$

以及 $\sigma_1$

$\sigma_1^2 = \frac{1}{n_1} \sum_{i}^{n_1} (x_{i,1} - \mu_1))^2$

![图 4.47](img/d6024d26b2bfb5e1c9aa1346722d3c00_283_0.png)

在这种情况下，我们知道黄色元素属于第一个分布，蓝色元素属于第二个分布，见图 4.47。

现在让我们假设我们知道参数，并希望猜测隶属函数的值，这意味着 $x_i$ 元素属于各分布的概率。

![图 4.48](img/d6024d26b2bfb5e1c9aa1346722d3c00_283_1.png)

一个白色元素属于黄色分布和蓝色分布的可能性有多大？（见图 4.48）。

$x_i$ 属于第一个分布的概率是（贝叶斯统计）

$$P\left(N\left(\mu_1, \sigma_1\right) \mid x_i\right) = \frac{P\left(x_i \mid N\left(\mu_1, \sigma_1\right)\right) P\left(N\left(\mu_1, \sigma_1\right)\right)}{P\left(x_i \mid N\left(\mu_1, \sigma_1\right)\right) P\left(N\left(\mu_1, \sigma_1\right)\right) + P\left(x_i \mid N\left(\mu_2, \sigma_2\right)\right) P\left(N\left(\mu_2, \sigma_2\right)\right)}$$

其中 $x_i$ 是可观测事件，$N(\mu_1, \sigma_1)$ 是假设。此外

$$P\left(x_i \mid N\left(\mu_1, \sigma_1\right)\right) = \frac{\mathrm{e}^{-\frac{\left(x-\mu_1\right)^2}{2 \sigma_1^2}}}{\sqrt{2 \pi} \sigma_1}$$

$x_i$ 属于第二个分布的概率是，

$$P\left(N\left(\mu_2, \sigma_2\right) \mid x_i\right) = 1 - P\left(N\left(\mu_1, \sigma_1\right) \mid x_i\right)$$

因此我们面临一个先有鸡还是先有蛋的问题。因此，我们可以对参数进行重新估计，例如，

$$\mu_1 = \frac{\sum_i x_i P\left(N\left(\mu_1, \sigma_1\right) \mid x_i\right)}{\sum_i P\left(N\left(\mu_1, \sigma_1\right) \mid x_i\right)}$$

以及

$$\sigma_1^2 = \frac{\sum_i\left(x_i-\mu_1\right)^2 P\left(N\left(\mu_1, \sigma_1\right) \mid x_i\right)}{\sum_i P\left(N\left(\mu_1, \sigma_1\right) \mid x_i\right)}$$

为了评估该算法，我们开始猜测参数值 $(\mu_1, \sigma_1)$ 和 $(\mu_2, \sigma_2)$。算法的进展过程见图 4.49。

![图 4.49 EM 算法的进展过程。](img/d6024d26b2bfb5e1c9aa1346722d3c00_285_0.png)

图 4.49 EM 算法的进展过程。
图采用自 https://www.youtube.com/watch?v=REypj2sy_5U

## Mathematica

该算法已在 *Mathematica* 中实现，参见 Fox 等人 (2013) 的 *Mathematica Demonstration* 项目。代码经过修改并在此处应用。在下一节中，我们将说明此函数的工作原理。

```mathematica
ExpectationMaximization[samples_,niter_,init_]:=
    Module[{sim,data,updates},
        sim=samples;
        problists[θ_,y_]:=Block[{probs,totalprobs},
            probs=Table[θ[[3,i]]*Map[PDF[Apply[NormalDistribution,
                θ[[i]]],#]&,y],{i,2}];
            totalprobs=Total[probs];
            Map[#/totalprobs&,probs]];
        pi[j_,p_]:=Mean[p[[j]]];
        emu[sim_,j_,p_]:=Total[sim*p[[j]]]/Total[p[[j]]];
        emstd[sim_,j_,u_List,p_]:=Total[(sim-u[[j]])^2*p[[j]]]/
            Total[p[[j]]];
        em[params_,sim_]:=Module[{theprobs,mus,vars,probs},
            theprobs=problists[params,sim];
            mus=Map[emu[sim,#,theprobs]&,{1,2}];
```

## 4.4 稳健回归模型

首先，我们需要通过EM算法计算两个高斯分布的参数。考虑到模型误差的直方图，我们猜测两个高斯分布的参数为

```
⇒ {Δ,param}=ExpectationMaximization[ ε ,100,
    {{6.5,1.6},{-0.5,1.25},{0.5,0.5}}];
```

参数值的结果

```
⇒ {{μ1,σ1},{μ2,σ2},{η1,η2}}=Last[param]
⇐ {{5.42244,0.918888},{-0.697125,1.67744},{0.113917,0.886083}}
```

这些可以以表格形式显示，见表4.2。第一列包含隶属函数或混合参数的值，

```
⇒ Grid[{{Panel[TableForm[param[[-1,1;;2]],
    TableHeadings → {param[[-1,3]], {"μ", "σ"}}]]}}]
```

表4.2 第一次迭代后高斯混合模型的参数

| | μ | σ |
|---|---|---|
| 0.113917 | 5.42244 | 0.918888 |
| 0.886083 | -0.697125 | 1.67744 |

图4.50显示了两个簇的密度函数。

```
⇒ p3=Plot[{param[[-1,3,1]]*PDF[Apply[NormalDistribution,
    param[[-1,1]]],x],param[[-1,3,2]]*PDF[Apply[NormalDistribution,
    param[[-1,2]]],x]}, {x,-4.5,8.2}, PlotStyle → {{Red},{Blue}},
    PerformanceGoal → "Speed", PlotRange → All];
⇒ Show[{pdata,p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_286_0.png)

现在，我们将数据样本的混合体分离为两个簇：离群值簇和内点簇。簇的隶属值在输出 $\Delta_i$ 中，$i = 1, 2$。

为了获得布尔（清晰）聚类，让我们对隶属值进行四舍五入。

```
⇒ S1=Round[Δ[[1]]];S2=Round[Δ[[2]]];
```

那么第一个簇中的元素是

```
⇒ XYZOut=Map[dataAlt[[#]]&,Position[S1,1]//Flatten];
```

元素的数量

```
⇒ Length[XYZOut]
⇐ 35
```

类似地，第二个簇中的元素

```
⇒ XYZIn=Map[dataAlt[[#]]&,Position[S2,1]//Flatten];
```

元素的数量

```
⇒ Length[XYZIn]
⇐ 264
```

让我们可视化这两个簇，内点和离群值，见图4.51。

```
⇒ pOut=ListPlot[XYZOut,AxesLabel → {"x","y"},PlotRange → All,
    PlotStyle → Red,AspectRatio → 1];
⇒ pIn=ListPlot[XYZIn,AxesLabel → {"x","y"},PlotRange → All,
    PlotStyle → Blue,AspectRatio → 1];
⇒ Show[{pIn,pOut},PlotRange → All,Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_287_0.png)

图4.51 第一次迭代后的内点（蓝色）和离群值（红色）点

有一些点被错误地聚类了。让我们再进行一次迭代以改进离群值的剔除。我们只考虑内点并进行新的回归，

```
⇒ ye=Fit[XYZIn,{1,x,√x},x]
⇐ 0.542728 +2.31778 √x -0.0603389 x
```

误差是，

```
⇒ ε =Map[#[[2]]-ye/.x → #[[1]]&,XYZIn];
```

图4.52显示了误差的直方图，

```
⇒ pH1=Histogram[ ε ,Automatic,"PDF"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_288_0.png)

让我们执行一个新的期望最大化步骤，

```
⇒ {Δ,param}=ExpectationMaximization[ ε ,100,{{5,0.5},{0,1.25},
{0.1,0.9}}]//Quiet;
```

参数值的结果

```
⇒ {{μ1,σ1},{μ2,σ2},{η1,η2}}=Last[param]
⇐ {{5.41711,0.337091},{-0.0827596,1.26902},{0.0150475,0.984952}}
```

这些可以以表格形式显示，见表4.3

```
⇒ Grid[{{Panel[TableForm[param[[-1,1;;2]],
TableHeadings → {param[[-1,3]],{"μ","σ"}}]]}}]
```

表4.3 第二次迭代后高斯混合模型的参数

| | μ | σ |
|---|---|---|
| 0.0150475 | 5.41711 | 0.337091 |
| 0.984952 | -0.0827596 | 1.26902 |

然后可以计算两个簇的元素。离群值，

```
⇒ S1=Round[Δ[[1]]];S2=Round[Δ[[2]]];
⇒ XYZOut1=Map[XYZIn[[#]]&,Position[S1,1]//Flatten];
⇒ Length[XYZOut1]
⇐ 4
```

内点

```
⇒ XYZIn1=Map[XYZIn[[#]]&,Position[S2,1]//Flatten];
⇒ Length[XYZIn1]
⇐ 260
```

图4.53显示了离群值和内点，

```
⇒ pOut=ListPlot[XYZOut1,AxesLabel → {"x","y"},PlotRange → All,
    PlotStyle → Red,AspectRatio → 1];
⇒ pIn=ListPlot[XYZIn1,AxesLabel → {"x","y"},PlotRange → All,
    PlotStyle → Green,AspectRatio → 1];
⇒ Show[{pIn,pOut,pIn1,pOut1},PlotRange → All,Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_289_0.png)

图4.53 第二次迭代后的内点（绿色）和离群值（红色）直方图

实际上我们现在没有离群值了。让我们对内点进行最小二乘估计，

```
⇒ ye=Fit[XYZIn1,{1,x,√x},x]
⇐ 0.165426 +2.6727 √x-0.128973 x
```

图4.54显示了估计的回归线

```
⇒ Show[{pIn,pOut,pIn1,pOut1,Plot[ye,{x,0,30},
    PlotStyle → {Red,Thin}]},PlotRange → All,Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_290_0.png)

图4.54 通过*期望最大化*算法剔除离群值后的回归线

# Python

在 *Python* 中，我们可以使用 *高斯混合* 方法来聚类表示正态分布混合的数据。让我们读取原始合成数据集

```
Export["G:\cuki.mtx",m];
```

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

```
caki=mmread('G:\cuki.mtx')
```

加载 *GaussianMixture* 过程，

```
import numpy as np
from sklearn.mixture import GaussianMixture
```

此方法也可应用于多分量混合。让我们分离混合体，

```
gmm=GaussianMixture(n_components=2).fit(caki)
```

标签是簇的清晰隶属值。零代表内点，一代表离群值，

```
labels=gmm.predict(caki)
labels
```

```
← {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,为了找到最优参数，我们应该最大化似然（ML）函数

$$\mathcal{L} = \prod_{i=1}^{\mathbb{N}} PDF = \prod_{i=1}^{\mathbb{N}} \frac{\mathrm{e}^{-\frac{\left(y_{i}-\left(a+b \sqrt{x_{i}}+c x_{i}\right)-\mu\right)^{2}}{2 \sigma^{2}}}}{\sqrt{2 \pi} \sigma}$$

或者

$$\log \mathcal{L}\left(x_{i}, \theta\right)=-\sum_{i \in \mathbb{N}} \log \left(N(\mu, \sigma, x_{i})\right)-\log (\sqrt{2 \pi} \sigma)$$

其中 $\theta$ 代表我们模型的参数，$\theta = (a, b, c)$。

否则，我们应该最小化

$$\log \mathcal{L}\left(x_{i}, \theta\right)=\sum_{i \in \mathbb{N}}\left(y_{i}-\left(a+b \sqrt{x_{i}}+c x_{i}\right)-\mu\right)^{2}$$

如果 $\mu = 0$，那么这就是最小二乘法。

让我们在我们的案例中验证一下。第 $i$ 个数据点的误差是

$$\Delta_{i}=y_{i}-\left(a+b \sqrt{x_{i}}+c x_{i}\right)$$

我们使用上一节生成的合成数据。

误差作为待估计参数 $(a, b, c)$ 的函数，

```
=> dL=Map[#[[2]]-(a+b Sqrt[#[[1]]]+c #[[1]]) &,dataAlt];
```

例如，第一个是，

```
=> dL[[1]]
<= 0.0732648 -a-0.447214 b-0.2 c
```

不言而喻，从另一个角度来看，这是一个关于参数的超定线性系统。

## Mathematica

让我们采用最大似然技术。假设正态分布，需要最大化的似然函数是，

```
=> LL=LogLikelihood[NormalDistribution[0,1],dL];
```

然后

```
=> NMaximize[LL,{a,b,c}]
<= {-1227.01, {a -> 1.37543,b -> 1.33926,c -> 0.177643}}
```

因此，我们得到了与最小二乘法情况相同的结果，参见第 4.4.2 节开头的 OLS 解。

## 4.4 稳健回归模型

当误差分布不满足条件时，我们可以考虑误差分布可以用高斯分布的混合来近似，

$$D = \sum_{i \in \mathbb{N}} N_i(\mu_i, \sigma_i)$$

最简单的情况是两个分量。双分量高斯混合的似然函数可以写为，

$$\log \mathcal{L}(x_i, \theta) = \sum_{i \in \mathbb{N}_1} \log(N(\mu_1, \sigma_1, x_i)) + \sum_{i \in \mathbb{N}_2} \log(N(\mu_2, \sigma_2, x_i))$$

其中，其中一个分量的似然函数可以如下展开。

让我们使用 EM 算法第二次迭代步骤的结果。那么内点的误差函数是，

```
=> dL1=Map[# [[2]] -(a+b Sqrt[# [[1]]] + c # [[1]]) &,XYZIn1];
```

例如，第一个元素是，

```
=> dL1[[1]]
<= 0.0732648 -a-0.447214 b-0.2 c
```

高斯分布的估计参数，见表 4.3，是。

```
=> \mu=-0.083;\sigma=1.269;
```

那么似然函数是

```
=> LL1=LogLikelihood[NormalDistribution[\mu, \sigma],dL1];
```

类似地，对于外点，

```
=> dL2=Map[# [[2]] -(a+b Sqrt[# [[1]]]+c # [[1]]) &,XYZOut1];
=> \mu = 5.417; \sigma = 0.337;
=> LL2=LogLikelihood[NormalDistribution[\mu, \sigma],dL2];
```

为了找到参数，让我们最大化似然函数之和，

```
=> NMaximize[LL1+LL2,{a,b,c}]
<= {-431.008, {a -> 0.474593,b -> 2.47132,c -> -0.0922543}}
```

然后近似

```
=> ye1=a+b\sqrt{x}+c x/.%[[2]]
<= 0.474593 +2.47132\sqrt{x}-0.0922543 x
```

让我们将这个函数与 EM 解一起显示，见图 4.56。

```
⇒ Show[{pL,Plot[yel,{x,0,30},PlotStyle → {Purple,Thin}],
Plot[ye,{x,0,30},PlotStyle → {Red,Thin}]},PlotRange → All,
Frame → True,Axes → False,AspectRatio → 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_294_0.png)

混合模型的 ML 方法可以通过检查来获得误差分布的均值和标准差，而无需 EM。

## Python

现在让我们在 *Python* 中使用 ML 算法。我们将使用 EM 数据集，例如，第一个元素。

```
⇒ XYZIn1[[1]]
⇐ {0.2,0.0732648}
```

让我们为 *Python* 保存数据集，

```
⇒ {xx,yy}=Transpose[XYZIn1];
⇒ Export["G:\zcuki.mtx",{xx}];
⇒ Export["G:\ycuki.mtx",{yy}];
```

读取数据的准备

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

加载数据集

```
xcaki=mmread('G:\zcuki.mtx')
ycaki=mmread('G:\ycuki.mtx')
```

对于 ML 算法，需要全局优化方法

```
import numpy as np
from scipy.optimize import minimize
import scipy.stats as stats
```

让我们为 ML 过程定义一个 Python 函数。

```
def regressLL(params):
    a0 = params[0]
    a1 = params[1]
    a2 = params[2]
    sd = params[3]
    yPred=a0+ a1*xcaki**0.5+a2*xcaki
    logLik = -np.sum(stats.norm.logpdf(ycaki,loc=yPred,scale=sd))
    return(logLik)
```

猜测待估计参数的初始值

```
initParams=np.array([1,2,0,1])
```

通过 Nelder-Mead 方法最小化负 ML 函数。

```
results = minimize(regressLL,initParams,method='nelder-mead')
```

然后结果

```
results.x
```

← {0.16537,2.67272,-0.128974,1.25777}
⇒ g=%;
⇒ ye=g[[1]]+g[[2]]√x+g[[3]]x
← 0.16537+2.67272√x-0.128974x

图 4.57 显示了估计的回归函数

```
⇒ Show[{pL,Plot[ye,{x,0,30},
    PlotStyle → {Red,Thin}]}],PlotRange → All,Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_295_0.png)

图 4.57 基于 EM 数据使用 Python 代码的 ML 解

### 4.4.4 线性模型的 RANSAC

RANSAC 方法被证明在检测和消除外点方面是成功的。基本的 RANSAC 算法如下，

- 1) 选择一个用于拟合的模型类型（$\mathcal{M}$）
- 2) 输入数据为
    $\mathbf{dataQ}$ - 被外点污染的数据（基数（$\mathbf{dataQ}$）= $n$）
    $s$ - 每个子集所需的数据元素数量
    $N$ - 从数据中抽取的子集数量
    $\tau$ - 定义数据元素 $d_i \in \mathbf{dataQ}$ 是否与模型 $\mathcal{M}$ 一致的阈值

*备注*

通常 $s$ 可以是导致模型未知参数确定系统的最小数据数量。
从数据中抽取的子集数量 $N$ 应选择得足够高，以确保至少有一个随机样本子集不包含外点（概率为 $p$，通常设置为 0.99）。令 $u$ 表示任何选定数据点是内点的概率，$v = 1 - u$ 表示观察到外点的概率。那么迭代次数 $N$ 可以计算为

$$N = \frac{\log(1-p)}{\log(1-(1-v)^s)}$$

- 3) MaximalConsensusSet $\leftarrow \emptyset$
- 4) 迭代 $N$ 次：
    - a) ConsensusSet $\leftarrow \emptyset$ （这将包含内点）
    - b) 随机抽取一个包含 $s$ 个元素的子集，并估计模型 $\mathcal{M}$ 的参数
    - c) 对于每个数据元素 $d_i \in \mathbf{dataQ}$：
        如果 agree ($d_i, \mathcal{M}, \tau$)，则 ConsensusSet $\leftarrow d_i$ （局部模型误差的最大级别（阈值），这是该方法的一个关键参数）
    - d) 如果 cardinality (maximalConsensusSet) < cardinality(ConsensusSet)，
        maximalConsensusSet $\leftarrow$ ConsensusSet
- 5) 使用 maximalConsensusSet 估计模型参数。

为了说明该方法，让我们使用 *Housing data set*。从这个多元数据集中，我们将只考虑单变量问题（LSTAT）

## 4.4 稳健回归模型

并应用 *Python* 线性回归模型。我们这里专注于消除外点。

加载数据集，

```
import pandas as pd
df = pd.read_csv('https://raw.githubusercontent.com/rasbt/'
    'python-machine-learning-book-2nd-edition'
    '/master/code/ch10/housing.data.txt',
    header=None,
    sep='\s+')
df.columns=['CRIM','ZN','INDUS','CHAS','NOX','RM','AGE',
    'DIS','RAD','TAX','PTRATIO','B','LSTAT','MEDV']
X = df[['LSTAT']].values
y = df['MEDV'].values
```

其中 MEDV 是业主自住房屋的中位数价值（单位：$1000），LSTAT 是低地位人口的百分比。

为 *Mathematica* 保存它

```
np.savetxt('G:\daTaX.txt',X,fmt='%.5e')
```

⇒ trainX=Import["G:\daTaX.txt","Table"];

以及

```
np.savetxt('G:\daTay.txt',y,fmt='%.5e')
```

⇒ trainy=Import["G:\daTay.txt","Table"];

然后

⇒ TrainX=Flatten[trainX];Trainy=Flatten[trainy];
⇒ data=Transpose[{TrainX,Trainy}];

让我们可视化数据，见图 4.58。

```
⇒ p0=ListPlot[data,Frame → True,
    FrameLabel → {" percentage of lower status of the population",
    "median value of owner occupied homes in $1000"},
    PlotStyle → PointSize[0.01]]
```

## 4.4 稳健回归模型

RANSAC方法总是需要一种回归方法，该方法应集成到RANSAC算法中，参见步骤4以及Python代码。在此示例中，为简单起见，我们采用线性回归（Straw 2009）。

### Python

让我们加载相关过程

```python
from sklearn.linear_model import LinearRegression
from sklearn.linear_model import RANSACRegressor
```

我们需要对RANSAC回归器函数进行参数化，包括将线性回归作为估计方法。最敏感的参数是阈值。使用过高的阈值，训练集中可能会保留过多的异常值；使用过低的阈值，则可能将内点数据点也一并剔除。

```python
ransac=RANSACRegressor(LinearRegression(),max_trials=100,
    min_samples=50,loss='absolute_loss',
    residual_threshold=5.0,random_state=0).fit(X,y)
```

该过程将“标记”内点作为活动数据点

```python
inlier_mask=ransac.inlier_mask_
```

保存内点用于线性回归

```python
np.savetxt('G:\maskedX.txt',X[inlier_mask],fmt='%.5e')
```

```python
np.savetxt('G:\maskedy.txt',y[inlier_mask],fmt='%.5e')
```

将数据读入 *Mathematica*，

```mathematica
⇒ Xinliers=Flatten[Import["G:\maskedX.txt","Table"]];
⇒ yinliers=Flatten[Import["G:\maskedy.txt","Table"]];
```

组合数据点并显示它们，参见图4.59。

```mathematica
⇒ datainliers=Transpose[{Xinliers,yinliers}];
⇒ pinliers=ListPlot[datainliers,
    Frame → True,PlotStyle → {Red,PointSize[0.01]}];
⇒ Show[{p0,pinliers}]
```

现在我们可以通过 *Mathematica* 对内点拟合一条直线，参见图4.60。

### *Mathematica*

```mathematica
⇒ lm=LinearModelFit[datainliers,x,x];
⇒ model=lm//Normal
⇐ 29.8819 -0.746351 x
⇒ p1=Plot[model,{x,0,40}];
⇒ Show[{p0,pinliers,p1}]
```

图4.60 对内点（红色）拟合直线

### 4.4.5 将激光雷达点云拟合到斜坡

户外激光扫描测量在匈牙利布达佩斯的一个丘陵公园进行，参见图4.61。测试区域位于一个陡坡上，覆盖着茂密但低矮的植被。

图4.61 布达佩斯的测试区域

根据制造商的技术规格（图4.62），扫描仪的测量范围为120米，测距误差为±2毫米。

图4.62 位于测量陡坡顶部的扫描仪，背景中不同尺寸的白色球体用作控制点

扫描参数设置为1/2分辨率，相当于3mm/10m的点间距。此次测量产生了1.788亿个点，耗时5分半钟。测试数据集是从点云中裁剪出来的；此外，还进行了进一步的重采样以减小数据量。最终数据集以ASCII格式构成，仅保留了x、y、z坐标（无强度值）。让我们加载测量数据：

```mathematica
⇒ XYZ=Import["G:\output_41_392.dat"];
⇒ n=Length[XYZ]
⇐ 41392
```

剔除损坏的数据点，

```mathematica
⇒ XYZP=Select[XYZ,And[NumberQ[#[[1]]],NumberQ[#[[2]]],
    NumberQ[#[[3]]]]&];
⇒ n=Length[XYZP]
⇐ 33292
```

图4.63显示了测量的点云

```mathematica
⇒ pS=ListPointPlot3D[XYZP,PlotStyle → Blue,BoxRatios → {1,1,1}]
```

图4.63 测量的激光雷达点

将数据整理为 ((x, y), z) 格式

```mathematica
⇒ XY=Map[{#[[1]],#[[2]]}&,XYZP];
⇒ Z=Map[#[[3]]&,XYZP];
```

导出给 *Python*，

```mathematica
⇒ Export["G:\lidarxy.mtx",XY];
⇒ Export["G:\lidarz.mtx",{Z}];
```

准备读取数据

```python
import numpy as np
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

将数据读入 *Python*

```python
X=mmread('G:\lidarxy.mtx')
yy=mmread('G:\lidarz.mtx')
```

```python
y=yy[0]
```

我们使用Python代码来剔除异常值，但这次使用较低的阈值，设为0.2，

```python
ransac=RANSACRegressor(LinearRegression(),max_trials=100,
min_samples=50,loss='absolute_loss',residual_threshold=0.2,
random_state=0).fit(X,y)
```

该过程将“标记”内点作为活动数据点，

```python
inlier_mask=ransac.inlier_mask_
```

保存内点用于线性回归

```python
np.savetxt('G:\LmaskedX.txt',X[inlier_mask],fmt='%.5e')
```

```python
np.savetxt('G:\Lmaskedy.txt',y[inlier_mask],fmt='%.5e')
```

将数据读入 *Mathematica*，

```mathematica
⇒ Xinliers=Import["G:\LmaskedX.txt","Table"];
⇒ yinliers=Flatten[Import["G:\Lmaskedy.txt","Table"]];
```

内点的数量

```mathematica
⇒ Length[Xinliers]
⇐ 13267
```

现在我们可以通过OLS对内点拟合一个平面，

```mathematica
⇒ z=Fit[XYZPIn,{1,x,y},{x,y}]
⇐ 202.723 +0.0817325 x+0.543778 y
```

**图4.64** 显示了拟合的平面，作为被植被覆盖的斜坡

```mathematica
⇒ ppS=Plot3D[z,{x,0,10},{y,0,10},BoxRatios → {1,1,1}];
⇒ Show[{pS,ppS}]
```

图4.64 拟合的斜坡，不包含作为异常值的植被点

## 4.5 符号回归模型

### 基本理论

在*传统回归*中，模型 $y = f(w, x)$ 是预先指定的，参数（$w$）需要从数据（$x_i, y_i$）中估计。而在*符号回归*中，模型的结构不是固定的，结果是一系列具有不同复杂度和误差的函数。这些函数主要是通过遗传算法自动生成的。

该算法将搜索一组基本函数（构建块）和系数（权重），以在给定的 $y_i$ 和 $x_i$ 对的情况下最小化误差 $\varepsilon$。

标准的基本函数包括常数、加法、减法、乘法、除法、正弦、余弦、正切、指数、幂、平方根等。为了进行遗传编程，个体（竞争函数）应由二叉树表示。二叉树的叶子称为终端节点，由变量和常数表示，而其他节点，即所谓的非终端节点，则由函数表示。让我们看一个简单的例子。考虑

$$\beta_i(\mathbf{x}) = x_1 x_2 + 1 \frac{1}{2} x_3.$$

其二叉树表示如图4.65所示，

**图4.65** 基本函数 $\beta_i(x)$ 的二叉树表示

由二叉树表示的函数有两个重要特征：复杂度和适应度。我们将复杂度定义为表示该函数所需的二叉树中的节点数，而适应度基本上是一个损失函数，表征函数拟合的好坏。

遗传算法试图通过变异和交叉操作，从一代到下一代，最小化这个误差，以提高由个体（竞争函数）组成的种群的适应度。变异是对二叉树结构进行的合格随机改变，应用于个体中随机选择的子树。该子树从个体中移除，并替换为一个新随机创建的子树。此操作导致一个略有（甚至显著）不同的基本函数。

代表有性生殖的“交叉”操作可以比单独的变异更有效地加速函数适应度的提高。它是基于适应度，随机组合两个不同的基本函数（父代），以创建新一代函数，使其比原始函数更优。为了进行交叉，应随机选择两个父代树中的交叉点（非终端节点）。然后，属于这些节点的子树将被交换，从而产生后代。

复杂度和适应度是相互冲突的特征，导致一个多目标问题，因此我们没有单一的解，而是一组最优解。帕累托前沿代表了最优解，它们随着表达式复杂度和最大预测误差的变化而变化。

### 4.5.1 单变量模型

考虑一个函数

$y(x) = \sin(2x) + x \exp(\cos(x)), \quad x \in [-10, 10]$。

让我们生成500个带有正态分布噪声的数据点：

```mathematica
data=Table[{x, Sin[2x]+x Exp[Cos[x]]+
    RandomVariate[NormalDistribution[0, 1.5]]},
    {x, RandomReal[{-10, 10}, 500]}];
```

图4.66显示了合成数据集，

```mathematica
p0=ListPlot[data]
```

## Mathematica

我们采用符号回归生成10,000个模型候选，

```
⇒ fit = FindFormula[data,x,10000, All,PerformanceGoal → "Quality",
    SpecificityGoal → 1];
⇒ fitN=fit//Normal//Normal;
```

例如，第一个模型是

```
⇒ fitN[[1]]
⇐ 0.0460717 + 0.975718x + 1.14309x Cos[x] + 0.570206x Cos[x]² →
    <| Score → -1.55681, Error → 2.61224, Complexity → 24 |>
```

该模型的误差

```
⇒ fitN[[1]][[2]][[2]]
⇐ 2.61224
```

该模型的复杂度

```
⇒ fitN[[1]][[2]][[3]]
⇐ 24
```

前64个模型的误差和复杂度，

```
⇒ Candidates=Map[{#[[2]][[2]],#[[2]][[3]]}&,fitN]
⇐ {{2.61224,24},{4.0778,12},{4.07834,12},{3.98106,13},
    {4.05985,13},{3.96751,14},{3.97264,14},{3.98505,14},
    {3.21578,24},{3.29983,24},{4.53344,13},{2.51369,37},
    :
    {62.2607,1},{62.2691,1},{62.3413,1},{62.236,3},{63.3603,5},
    {62.8032,6},{64.3349,6},{61.5377,9},{61.54,9},{209.445,3}}
⇒ Length[Candidates]
```

## 4.5 符号回归模型

```
← 64
⇒ p2=ListPlot[Candidates,PlotStyle → {PointSize[0.015],Blue},
    AxesLabel → {"Error","Complexity"}];
```

计算最佳模型，我们将找到模型凸包上最接近理想点 (0,0) 的点。

```
⇒ cH=ConvexHullMesh[Candidates];
```

这些模型代表了帕累托前沿，见图4.67。

```
⇒ ParetoFront=MeshCoordinates[RegionBoundary[cH]]
← {{2.61224,24.},{4.0778,12.},{2.51369,37.},{2.51708,37.},
    {2.52518,37.},{2.53109,37.},{2.53592,37.},{2.53873,37.},
    {2.56256,37.},{2.5822,37.},{2.58571,37.},{2.58605,37.},
    {2.62998,37.},{2.71137,37.},{2.79758,37.},{2.8496,37.},
    {2.87629,37.},{3.01352,37.},{3.14217,37.},{25.3261,1.},
    {62.2566,1.},{62.2607,1.},{62.2691,1.},{62.3413,1.},{209.445,3.}}
```

```
⇒ p1=ListPlot[ParetoFront,PlotStyle → {PointSize[0.015],Red}];
⇒ Show[{p2,p1,cH,p2,p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_307_0.png)

图4.67 候选模型的帕累托前沿（红点）

最佳模型（红色）在具有相同复杂度的模型中提供了最小的误差。这些模型的集合被称为*帕累托前沿*。
*理想点*是点 (0, 0)。用户可以从帕累托前沿中选择最接近该点的模型。

```
⇒ Map[Norm[{(0,0)-#},1]&,ParetoFront]
← {24.,12.,37.,37.,37.,37.,37.,37.,37.,37.,37.,37.,37.,
    37.,37.,37.,37.,37.,37.,25.3261,62.2566,62.2607,62.2691,62.3413,209.445}
⇒ Norm[{{0,0}-ParetoFront[[2]]},1]
← 12.
```

最优模型，即在复杂度和误差之间的折衷，是第6个，

```
⇒ modelOptimal=
    Select[fitN,{#[[2]][[2]],#[[2]][[3]]}==ParetoFront[[2]]&]
⇐ {1.28998 x+x Cos[x] → <|Score → -1.62928,
    Error → 4.0778,Complexity → 12|>}
⇒ fitOpt=(modelOptimal//Normal)[[1,1]]
⇐ 1.28998 x+x Cos[x]
```

图4.68显示了该模型

```
⇒ Show[{p0,Plot[fitOpt,{x,-10,10},PlotStyle → {Thin,Red}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_308_0.png)

图4.68 “最优”模型的近似，模型误差与模型复杂度之间的折衷

另一方面，具有最小误差的模型，

```
⇒ modelHighAccuracy=
    Select[fitN,{#[[2]][[2]],#[[2]][[3]]}==ParetoFront[[3]]&]
⇐ {-0.00564615+1.02953 x Cos[x]+9.83944 Sin[0.179446 x]-
    1.60851 Sin[0.447786 x]+1.83557 Sin[2.15024 x] →
    <|Score → -1.84151,Error → 2.51369,Complexity → 37|>}
⇒ fitHigh=(modelHighAccuracy//Normal)[[1,1]]
⇐ -0.00564615+1.02953 x Cos[x]+9.83944 Sin[0.179446 x]-
    1.60851 Sin[0.447786 x]+1.83557 Sin[2.15024 x]
```

图4.69显示了具有最小误差的模型

```
⇒ p1=Plot[fitHigh,{x,-10,10},PlotStyle → {Thin,Red}];
⇒ Show[{p0,p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_309_0.png)

图4.69 提供最小误差但复杂度更高的模型

### 4.5.2 曲面拟合

此示例演示了使用*符号回归器*来拟合符号关系。让我们基于以下关系创建一些合成数据：

$z(x, y) = x^2 - y^2 + y - 1$。

图4.70显示了原始曲面

```
pi=Plot3D[x^2-y^2+y-1,x,-1,1,y,-1,1,BoxRatios -> 1,1,0.8]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_309_1.png)

图4.70 待近似的曲面

## Python

加载一些基本函数（Stephens 2016）

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
from math import exp, sin, cos
function_set = ['add','sub','mul','div','sqrt','log','abs',
                'neg','inv','max','min','sin','cos','exp']
```

导入*Python符号回归器*

```
from gplearn.genetic import SymbolicRegressor
import numpy as np
from sklearn.utils.random import check_random_state
```

在[-1,1]×[-1,1]的10×10网格上使用函数 $z(x,y) = x^2 - y^2 + y - 1$ 创建数据集

```
x0 = np.arange(-1, 1, 1/10.)
x1 = np.arange(-1, 1, 1/10.)
x0, x1 = np.meshgrid(x0, x1)
y_truth = x0**2 - x1**2 + x1 - 1
```

```
rng = check_random_state(0)
X_train = rng.uniform(-1,1,100).reshape(50,2)
y_train = X_train[:,0]**2 - X_train[:,1]**2 + X_train[:,1]-1
```

参数化回归器并运行它，

```
est_gp = SymbolicRegressor(population_size=5000,
                         generations=20, stopping_criteria=0.01,
                         p_crossover=0.7, p_subtree_mutation=0.1,
                         p_hoist_mutation=0.05, p_point_mutation=0.1,
                         max_samples=0.9, verbose=1,
                         parsimony_coefficient=0.01,
                         random_state=0).fit(X_train, y_train)
```

| 代 | 长度 | 适应度 | 长度 | 适应度 | OOB适应度 | 剩余时间 |
|---|---|---|---|---|---|---|
| 0 | 38.13 | 458.57768152 | 5 | 0.32066597 | 0.55676354 | 1.61m |
| 1 | 9.97 | 1.70232723 | 5 | 0.32020176 | 0.62478715 | 1.16m |
| 2 | 7.72 | 1.94456344 | 11 | 0.23953666 | 0.53314818 | 57.92s |
| 3 | 5.41 | 0.99015681 | 7 | 0.23567635 | 0.71990626 | 49.56s |
| 4 | 4.66 | 0.89444336 | 11 | 0.10394641 | 0.10394641 | 43.49s |
| 5 | 5.41 | 0.94024238 | 11 | 0.06080204 | 0.06080204 | 38.96s |
| 6 | 6.78 | 1.09535926 | 11 | 0.00078147 | 0.00078147 | 35.26s |

最优模型可以以解析形式打印出来，

```
print(est_gp._program)
```

sub(add(-0.999, X1), mul(sub(X1, X0), add(X0, X1)))

这意味着

⇒ (y-0.999) - (y-x) (x+y) //Expand

```
⇐ -0.999+x²+y-y²
```

这些结果相当好，然而，在更复杂的函数和有噪声的环境中，*gplearn* 的表现不太高效。在这种情况下，建议使用第三方系统 *Eureqa*，它具有 *Python API* (https://en.wikipedia.org/wiki/Eureqa)。

## Mathematica

对于多变量问题，第三方 *Mathematica* 函数 (sym.m) 由 https://github.com/paulknysh/sym (Knysh 2018) 提供

```
⇒ Get["M:\sym.m"]
```

现在我们生成400个带噪声的数据点，见图4.71。

```
⇒ data=Flatten[Table[x, y, x²-y²+y-1+
    RandomVariate[NormalDistribution[0,0.1]],x,
    RandomReal[-1,1,20],y,RandomReal[-1,1,20]],1];
⇒ Show[{pi,ListPointPlot3D[data,PlotStyle → {Black,Black,Black}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_311_0.png)

让我们定义误差函数，

```
⇒ Error[model_]:=Mean@Table[Abs[data[[i,3]]-model/.
    {x → data[[i,1]],y → data[[i,2]]}],{i,Length[data]}]
```

真实但“未知”的连续模型

```
⇒ modi=x²-y²+y-1
⇐ -1+x²+y-y²
```

它提供了最小的误差

```
⇒ Error[modi]
⇐ 0.0817619
```

运行时间受限

```
⇒ time=500;
```

用于并行计算的核心数

```
⇒ ncores=6;
```

基本函数，

```
⇒ uops={#²&,Sin[#]&,Cos[#]&,Exp[x]&};
```

基本操作，

```
⇒ bops={Times,Plus,Subtract,Divide,Power};
```

基本变量，

```
⇒ vars:=1,x,y,x²,y²;
```

用于构建表达式的最大操作数

```
⇒ nops=7;
```

函数 `Search` 提供了一百个最佳解。最佳解意味着具有较小误差的解。

```
⇒ output=Search[time,ncores,uops,bops,vars,nops];//Quiet
```

随机生成的函数数量

```
⇒ output[[2]]
⇐ 612838
```

前一百个解及其误差

```
⇒ output[[1]]//TableForm
⇐ 0.081762    -1+x²+y-y²
0.081762    -1+x²+y-y²
0.127189    -1+x⁴+y-y⁴
0.157028    -1+x⁴+y-y²
0.159399    -1+x²+y-y⁴
0.222972    y-y³-(y²)ˣ
0.228777    y-((y²)ˣ)ˣ³
0.240802    y-(y²)ˣ
0.241115    y-y²-(y²)^(2x²)
0.241115    y-y²-(y²)ˣ
```

## 4.5 符号回归模型

293

| 拟合度 | 模型 |
| :--- | :--- |
| 0.276070 | $x^2+(-1+y)(1+y^2)$ |
| 0.285933 | $-(1-x^2)^2+y+xy-y^2$ |
| 0.286231 | $-1+x^4+y$ |
| 0.286231 | $-1+x^4+y$ |
| 0.286231 | $-1+x^4+y$ |
| 0.286231 | $-1+x^4+y$ |
| 0.286231 | $-1+x^4+y$ |
| 0.286231 | $-1+x^4+y$ |
| 0.287780 | $y-y^2-y^{x^8}$ |
| 0.288424 | $-1+y-y^4$ |
| 0.288424 | $-1+y-y^4$ |
| 0.288424 | $-1+y-y^4$ |
| 0.288424 | $-1+y-y^4$ |
| 0.288424 | $-1+y-y^4$ |
| 0.288424 | $-1+y-y^4$ |
| 0.288531 | $-(1-y)^2-y+x^4y^2$ |
| 0.289361 | $-1+y-y^6$ |
| 0.289502 | $-1+y-y^2+x^2y^4$ |
| 0.291606 | $-1+x^4+y$ |
| 0.296542 | $y-(y^2)^{x^6}$ |
| 0.296917 | $-1+x^2-(-y+y^2)^2$ |
| 0.299028 | $-1+x^{(4(1+y^2))}+y$ |
| 0.300774 | $-1+x^8+y$ |
| 0.300774 | $-1+x^8+y$ |
| 0.300774 | $-1+x^8+y$ |
| 0.300774 | $-1+x^8+y$ |
| 0.300774 | $-1+x^8+y$ |
| 0.307047 | $-(x^2)^4+y$ |
| 0.309605 | $x^4-(x^2)^{(2x^2y)}$ |
| 0.309605 | $x^4-(x^2)^{(x^2y)}$ |
| 0.314205 | $-1+x^4-x^8+y$ |
| 0.315808 | $y-(-1+x^2-y^4)^2$ |
| 0.318623 | $y-((y^2)y^2)^{y^2}$ |
| 0.320814 | $-1+x^6+y$ |
| 0.327563 | $-(x^2)^4+y$ |
| 0.333546 | $y-(y^{x^2})^{x^4}$ |
| 0.334012 | $-1+y-y^2+y^4$ |
| 0.334480 | $-(x^2)^4+y$ |
| 0.336557 | $(-1+y)(y^3)^{x^4}$ |
| 0.338168 | $-1+x^4+y+x^4y^2$ |
| 0.338454 | $y-(y^2)^{x^2}$ |
| 0.338454 | $y-(y^2)^{x^2}$ |
| 0.338454 | $y-(y^2)^{x^2}$ |
| 0.338454 | $y-(y^2)^{x^2}$ |
| 0.344800 | $y-(1-x^2+y^2)^2$ |
| 0.347203 | $-1+y-x^2y^4$ |
| 0.347222 | $-1+(x^2/y^4)x^8y$ |
| 0.347675 | $-1+y$ |
| 0.347675 | $-1+y$ |
| 0.347675 | $-1+y$ |
| 0.347675 | $(-y+y^2)/y$ |
| 0.347675 | $(-y+y^2)/y$ |
| 0.347675 | $(-y^2+y^3)/y^2$ |
| 0.347675 | $-1+y$ |
| 0.347675 | $-1+y$ |
| 0.347675 | $-1+y$ |
| 0.347675 | $(-x^2+x^2y)/x^2$ |
| 0.347675 | $(-y+y^2)/y$ |
| 0.347675 | $(-y+y^2)/y$ |
| 0.349789 | $-1+y-y^2$ |
| 0.349789 | $-1+y-y^2$ |
| 0.349789 | $-1+y-y^2$ |
| 0.349789 | $-1+y-y^2$ |
| 0.349789 | $-1+y-y^2$ |
| 0.349789 | $-1+y-y^2$ |
| 0.349955 | $-1+(1+x^2)y-y^2$ |
| 0.350446 | $-1+y-x^2y^2$ |
| 0.352353 | $-1+x^2+y$ |
| 0.352353 | $-1+x^2+y$ |
| 0.352353 | $-1+x^2+y$ |
| 0.352353 | $-1+x^2+y$ |
| 0.352353 | $-1+x^2+y$ |
| 0.352353 | $-1+x^2+y$ |
| 0.352353 | $x^2-(y-y^2)/y$ |
| 0.353078 | $-1+y+x^2y^4$ |
| 0.353967 | $-1+y-(y^4)^{(1/x^4)}$ |
| 0.356288 | $-1+(x^4)^x y$ |
| 0.357408 | $x^2-(x^2)^{(2x^2y)}+y$ |
| 0.359356 | $y-y^2-y^{x^2}$ |
| 0.360486 | $-1+y-x^2y^2$ |
| 0.360547 | $(-1+y)(1+y^4)$ |
| 0.362652 | $-1+y+x^2y^2$ |
| 0.363021 | $-1+y+x^4y^8$ |
| 0.364334 | $-1+x^2+y+xy^2$ |
| 0.364334 | $-1+x^2+y+xy^2$ |
| 0.364987 | $(-1+x^2)(1-y)$ |
| 0.364987 | $(-1+x^2)(1-y)$ |
| 0.364987 | $(-1+x^2)(1-y)$ |
| 0.365459 | $-1+y/(1+y^2)$ |
| 0.366168 | $-1+x^2(x^2+y-y^2)$ |

### 最佳模型

```
=> model=output[[1]][[1]][[2]]
<= -1+x^2+y-y^2
```

此系统不能用于解决严肃问题。*Mathematica* 中用于符号回归的最佳软件是 DataModeler。([http://www.evolved-analytics.com/](http://www.evolved-analytics.com/))

## 4.6 回归方法比较

配准两张胸部图像意味着将它们对齐，使得共同特征重叠，并且如果存在差异，则强调这些差异，使其肉眼可见。我们将对齐两张图像的过程称为图像配准。在配准图像时，我们正在确定一个几何变换，将一张图像对齐以适应另一张图像。由于多种原因，简单的图像减法并不奏用。

假设我们有同一受试者的两张胸部区域图像，但在不同时间拍摄，例如，六个月前（图 4.72）和昨天（图 4.73）。我们需要将六个月前的图像（我们称之为源图像，图 4.74）与昨天获取的图像（目标图像，图 4.75）对齐。

我们将在此比较线性回归方法与符号回归技术。

让我们将目标图像视为

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_315_0.png)

图 4.72 参考图像

要与目标图像对齐的源图像

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_315_1.png)

图 4.73 源图像

### 几何线性回归变换

可以使用内置的 *Mathematica* 函数进行自动配准，

```
imgR=ImageAlign[imgT,imgS,Background -> Black,
Method -> "Keypoints",TransformationClass -> "Affine"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_316_0.png)

图 4.74 源图像

让我们将目标图像与配准后的图像进行比较

```
GraphicsGrid[{{HighlightImage[imgT, imgR]}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_316_1.png)

图 4.75 目标图像和配准后的图像（红色轮廓）

测试图像和配准图像强度差异的范数的最大值，

```
ImageDifference[imgT,imgR]//ImageData//Max
```

```
0.941176
```

作为替代方法，让我们尝试找到几何变换的参数。这种回归技术需要对应点，即源图像和目标图像的关键点。

关键点与兴趣点是同一回事。它们是空间位置，或图像中定义图像中有趣或突出内容的点。关键点之所以特殊，是因为无论图像如何变化……无论图像是旋转、缩小/放大、平移（顺便说一句，所有这些都将是仿射变换）还是受到扭曲（即投影变换或单应性），在与原始图像比较时，你都应该能够在此修改后的图像中找到相同的关键点。

让我们使用内置函数

```
z = ImageCorrespondingPoints[imgT, imgS];
```

这些对应点的数量，

```
⇒ Length[z[[1]]]
⇐ 100
```

我们可以在两张图像中可视化这些点（图 4.76）

```
⇒ GraphicsGrid[
    {{HighlightImage[imgT, z[[1]]], HighlightImage[imgS, z[[2]]]}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_317_0.png)

我们可以找到两张图像之间的线性几何变换，

```
⇒ {error, tf} = FindGeometricTransform[z[[1]], z[[2]]], Method → "RANSAC"]
⇐ {0.397242, TransformationFunction[
    (1.040321    0.108086    -24.011696
     -0.130625   1.042260     17.502997
     9.41017×10⁻⁷ -5.13586×10⁻⁶ 1.)]}
```

然后可以相应地变换源图像（图 4.77），

```
⇒ {w, h} = ImageDimensions[imgS];
⇒ imgR = ImagePerspectiveTransformation[imgS, tf, DataRange → Full]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_317_1.png)

让我们将目标图像与配准后的图像进行比较（图 4.78）

```
⇒ GraphicsGrid[{{HighlightImage[imgT, imgR]}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_318_0.png)

图 4.78 目标图像和配准后的图像（红色轮廓）

测试图像和配准图像强度差异的范数的最大值，

```
⇒ ImageDifference[imgT, imgR]//ImageData//Max
⇐ 0.941176
```

### 符号回归变换

众所周知，符号回归可以提供具有不同复杂度的不同模型（线性和非线性）。现在我们应该考虑将源图像 (η, ξ) 映射到目标或参考图像 (x, y) 的函数，即

(η, ξ) → (x, y)。

我们定义两个需要通过非线性回归确定的函数，

x = f(η, ξ)

和

y = g(η, ξ)。

这里我们可以再次使用对应的关键点，例如以 (η, ξ, x) 的形式。

```
⇒ fx=MapThread[({#2,#[[1]]}&//Flatten)&,z];
⇒ fy=MapThread[({#2,#[[2]]}&//Flatten)&,z];
```

为 Eureqa 软件保存数据

```
⇒ Export["M:\dataX.dat", fx];
⇒ Export["M:\dataY.dat", fy];
```

x = f(η, ξ) 的结果可以在表 4.4 中看到。第一个模型是帕累托最优——最接近帕累托前沿 (0,0) 点的模型。

### 表 4.4 $x = f(\eta, \xi)$ 的解

| 函数 $x = f(\eta, \xi)$ 的模型 | 拟合度 | 复杂度 | 备注 |
| :--- | :--- | :--- | :--- |
| $1.04\eta + 0.1093\xi - 24.02$ | 0.042 | 9 | 帕累托最优 |
| $1.04\eta + 0.109\xi - 25.2 / \eta - 23.6$ | 0.041 | 14 | |
| $1.05\eta + 0.11\xi - 1.5610^{-5}\eta^2 - 24.7$ | 0.041 | 15 | |
| $1.04\eta + 0.109\xi + 0.281\sin(93.8\xi) - 23.9$ | 0.038 | 19 | |
| $1.04\eta + 0.109\xi + 0.142\sin(\xi) + 0.288\sin(1.07\eta\xi) - 24$ | 0.038 | 27 | |

考虑到 $y = g(\eta, \xi)$ 的帕累托最优解也是

$x = f(\eta, \xi) = 1.04 \eta + 0.1083 \xi - 24.02$。
$y = g(\eta, \xi) = -0.131 \eta + 1.04 \xi - 17.4$。

现在我们可以对源图像执行变换以获得配准图像（图 4.79）

```
⇒ fg[x_, y_] := {1.04 x + 0.1083 y - 24.02, -0.131 x + 1.04 y + 17.4}
imgR = ImageForwardTransformation[imgS, fg[#[[1]], #[[2]]] &, DataRange -> Full, Background -> Black]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_319_0.png)

图 4.79 通过符号回归得到的配准图像

让我们将配准后的图像与目标图像进行比较（图 4.80），

```
⇒ GraphicsGrid[{{HighlightImage[imgT, imgR]}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_319_1.png)

图 4.80 目标图像和配准后的图像（红色轮廓）

## 第5章
神经网络

神经网络是一种机器学习程序或模型，它通过模拟生物神经元协同工作以识别现象、权衡选项并得出结论的过程，以类似于人脑的方式做出决策。

每个神经网络都由多层节点或人工神经元组成——一个输入层、一个或多个隐藏层以及一个输出层。每个节点都与其他节点相连，并有其自身的关联权重和阈值。如果任何单个节点的输出高于指定的阈值，该节点就会被激活，将数据发送到网络的下一层。否则，不会有数据传递到网络的下一层。

神经网络依赖训练数据来学习，并随着时间的推移提高其准确性。一旦经过微调以达到高精度，它们就成为计算机科学和人工智能中的强大工具，使我们能够高速度地对数据进行分类和聚类。与人类专家的手动识别相比，语音识别或图像识别等任务可能只需几分钟，而不是数小时。

神经网络有时被称为人工神经网络（ANNs）。它们是机器学习的一个子集，是深度学习模型的核心。

最重要的技术和网络类型分别通过Python以及Mathematica代码进行演示。

## 5.1 单层感知机

#### 基本理论

神经网络是一种用于分类、聚类以及回归的特殊非线性模型。单层网络有$m$个输入节点加上一个虚拟输入，称为偏置。这些输入值的加权线性组合进入激活节点，在那里它将被所谓的激活函数（大多数是非线性的）转换。如果这个激活函数是一个阈值函数，我们称该网络（Sullivan 2017）为*感知机*类型网络。转换后的信号将是网络的输出。在监督学习的情况下，该输出将与标记的输出值进行比较。在训练过程中，网络的权重将被修改，以最小化实际输出与标记输出之间的偏差，见图5.1。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_322_0.png)

在*Mathematica*中启动Python会话，

```mathematica
session = 
 StartExternalSession[<|"System" -> "Python",
   "Version" -> "3.5.4", "Executable" -> 
    "C:\Users\Ben\AppData\Local\Programs\Python\Python35\n     python.exe"|>] // Quiet
```

```mathematica
ExternalSessionObject[
 SummaryPanel[<|System: Python, EvaluationCount: None,
   UUID: 7b76966c2-ebb7-4ee8-bb25-02322d1456a8|>]]
```

### 5.1.1 单层感知机分类器

这里我们采用这样的网络进行分类。

##### **Python**

让我们加载一个*感知机*类型单层网络的*Python*代码。

```python
import numpy as np

class Perceptron(object):
    """Perceptron classifier.

    Parameters
    ----------
    eta : float
      Learning rate (between 0.0 and 1.0)
    n_iter : int
      Passes over the training dataset.
    random_state : int
      Random number generator seed for random weight
      initialization.

    Attributes
    ----------
    w_ : 1d-array
      Weights after fitting.
    errors_ : list
      Number of misclassifications (updates) in each epoch.

    """
    def __init__(self, eta=0.01, n_iter=50, random_state=1):
        self.eta = eta
        self.n_iter = n_iter
        self.random_state = random_state

    def fit(self, X, y):
        """Fit training data.

        Parameters
        ----------
        X : {array-like}, shape = [n_samples, n_features]
          Training vectors, where n_samples is the number of samples and
          n_features is the number of features.
        y : array-like, shape = [n_samples]
          Target values.

        Returns
        -------
        self : object

        """
        rgen = np.random.RandomState(self.random_state)
        self.w_ = rgen.normal(loc=0.0, scale=0.01, size=1 + X.shape[1])
        self.errors_ = []

        for _ in range(self.n_iter):
            errors = 0
            for xi, target in zip(X, y):
                update = self.eta * (target - self.predict(xi))
                self.w_[1:] += update * xi
                self.w_[0] += update
                errors += int(update != 0.0)
            self.errors_.append(errors)
        return self

    def net_input(self, X):
        """Calculate net input"""
        return np.dot(X, self.w_[1:]) + self.w_[0]

    def predict(self, X):
        """Return class label after unit step"""
        return np.where(self.net_input(X) >= 0.0, 1, -1)
```

数据从*Python*仓库`mglearn`下载，并保存以便用*Mathematica*进行可视化，

```python
import mglearn
import numpy as np
X, y = mglearn.datasets.make_forge()
np.savetxt('M:\dataX.txt',X,fmt='%.5e')
```

如果文件很短，我们就不将数据写入文件。因此，对于标签，

```python
y
```

```mathematica
← {1,0,1,0,0,1,1,0,1,1,1,1,0,0,1,1,1,0,0,1,0,0,0,0,1,0}
⇒ v=%;
```

我们将标签(1, 0)重新标记为(1, −1)，以更好地适应阈值函数

```mathematica
⇒ z=Map[If[#==0,-1,1]&,v]
← {1,-1,1,-1,-1,1,1,-1,1,1,1,1,-1,-1,1,1,1,-1,-1,1,-1,-1,-1,-1,-1,-1}
```

导入数据集并进行可视化，见图5.2。

```mathematica
⇒ u=Import["M:\dataX.txt","Table"];
```

待分类的数据集可以进行标准化，这意味着将`list`的元素进行平移和重新缩放，使其具有零均值和单位样本方差。

```mathematica
⇒ uu=Standardize[u];
⇒ class1={};class2={};
⇒ MapThread[If[#1==-1,AppendTo[class1,#2],AppendTo[class2,#2]]&,{z,uu}];
⇒ p0=ListPlot[{class1,class2},PlotStyle → {Green,Red},Frame → True,
    Axes → None,PlotMarkers → {Automatic,Large},AspectRatio → 1]
```

测试图像与已注册图像强度差异的范数的最大值，

```mathematica
=> ImageDifference[imgT, imgR] // ImageData // Max
<= 1.
```

*结论*

符号回归比线性回归花费的时间要长得多，尽管它可以提供比线性回归更好的结果（见表1.1，复杂度高于帕累托解的解）。因此，如果线性回归给出了一个可接受的方法，那么这就是合适的选择。

## 参考文献

Awange J, Palánez B, Lewis R H, Völgyesi L (2018) Mathematical geosciences, hybrid symbolic-numeric methods. Springer, Heidelberg
Chen G H, Shah D (2018) Explaining the success of nearest neighbor methods in prediction, The essence of knowledge. Boston, Delft
Christianini N, Shawe-Taylor J (2000) Support vector machines and other kernel-based, learning methods. Cambridge University Press, Cambridge, New York
Fox A, Smith J, Ford R, Doe J (2013) Expectation maximization for Gaussian mixture distributions. Wolfram Demonstration Project
Huber P J (1973) Robust regression asymptotics, conjectures and Monte Carlo. Ann Stat 1:799–821
Kak A (2018) NonlinearLeastSquares 2.0.0, Python Software Foundation.
https://pypi.org/project/NonlinearLeastSquares/
Kanevski M, Pozdnoukhov A, Timonin V (2009) Machine learning for spatial environmental data. CRC, Taylor & Francis Group, Boca Raton, FL
Knysh P (2018) sym: a Mathematica package for generating symbolic models from data.
https://github.com/paulknysh/sym
Liu HH, Chang LC, Li CW, Yang CH (2018) Particle swarm optimization-based support vector regression for tourist arrivals forecasting. Computat Intell Neurosci 6076475, 13 pages.
https://doi.org/10.1155/2018/6076475
https://www.hindawi.com/journals/cin/2018/6076475/
Mayorov N (2018) Robust nonlinear regression in scipy, SciPy Cookbook.
https://scipy-cookbook.readthedocs.io/items/robust_regression.html
http://shop.oreilly.com/product/0636920034919.do
Ruskeepää H (2017) Method of support vector regression.
http://demonstrations.wolfram.com/MethodOfSupportVectorRegression/
Sargent JS, Stachurski J (2017) Linear regression in Python. Lectures in Quantitative Economics.
https://lectures.quantecon.org/py/ols.html
Singh A (2018) A practical introduction to K-nearest neighbors algorithm for regression (with Python code). https://www.analyticsvidhya.com/blog/2018/08/k-nearest-neighbor-introduction-regression-python/
Stephens T (2016) gplearn, Genetic Programming in Python.
https://gplearn.readthedocs.io/en/stable/
Straw A (2009) RANSAC, SciPy Cookbook.
https://scipy-cookbook.readthedocs.io/items/RANSAC.html
VanderPlas J (2016) In depth: linear regression, Python Data Science Handbook

## 5.1 单层感知机

让我们使用*Python*处理重新标记的数据

```
yy=[1,-1,1,-1,-1,1,1,-1,1,1,1,1,-1,-1,
1,1,1,-1,-1,1,-1,-1,-1,-1,-1,1,-1]
```

训练过程

```
ppn=Perceptron(eta=0.5,n_iter=5000).fit(X,yy)
```

让我们使用训练好的网络进行预测

```
ppn.predict(X))
```

⇐ {1,-1,1,-1,1,1,1,-1,1,1,1,1,-1,-1,1,1,1,-1,-1,1,-1,-1,-1,-1,-1,1,-1}
⇒ zP=%;

训练过程中的分类误差

⇒ zP-z
⇐ {1,-1,1,-1,-1,1,1,-1,1,1,1,1,-1,-1,1,1,1,-1,-1,1,-1,-1,-1,-1,-1,1,-1}

只有一个元素被错误分类。

现在我们使用*Mathematica*，采用一个“更柔和”的阈值函数作为激活函数，参见图5.3 (Freeman 1994)。

```
⇒ Plot[Tanh[x],{x,-3,3}]
```

为了使用这一层，我们定义一个特殊的层，

```
myL=ElementwiseLayer[Tanh[#]&]
```

### Mathematica

让我们构建一个具有二维输入的单层网络，

```
net=NetInitialize@NetChain[
    {LinearLayer[1,"Input" -> 2,"Biases" -> -1],myL}]
```

准备训练输入→输出数据，

```
trainingData=MapThread[#2 -> {#1}&,{z,uu}];
```

然后让我们训练网络，

```
trained=NetTrain[net,trainingData,MaxTrainingRounds -> 10000]
```

```
zu=Map[trained[#]&,uu]//Flatten//Round
```

```
{1,-1,1,-1,0,1,1,-1,1,1,1,0,-1,-1,1,1,1,-1,-1,1,-1,-1,-1,-1,1,0}
```

网络的误差是

```
zu=z
```

```
{0,0,0,0,1,0,0,0,0,0,0,-1,0,0,0,0,0,0,0,0,0,0,0,0,0,1}
```

现在我们有三个元素被错误分类，参见图5.4。

```
Show[{p0,DensityPlot[trained[{x,y}],{x,-1.4,2.4},{y,-2,1.5},
    PlotPoints -> 250,ColorFunction -> "CMYKColors"],p0}]
```

图5.4 分类结果

使用更陡峭的激活函数（参见图5.5），我们可以得到更稳健的结果（图5.6）。

```
Plot[Tanh[5 x], {x, -3, 3}]
```

图5.5 修改后的激活函数

```
myL = ElementwiseLayer[Tanh[5 #] &]
```

```
ElementwiseLayer[Function: tanh(5x) Output: tensor]
```

```
net = NetInitialize@NetChain[{LinearLayer[1, "Input" -> 2, "Biases" -> -1], myL}]
```

```
NetChain[Input port: vector (size: 2) Output port: vector (size: 1) Number of layers: 2]
```

```
trained1 = NetTrain[net, trainingData, MaxTrainingRounds -> 10000]
```

```
NetChain[Input port: vector (size: 2) Output port: vector (size: 1) Number of layers: 2]
```

```
⇒ zu=Map[trained[#]&,uu]//Flatten//Round
⇐ {1,-1,1,-1,1,1,1,-1,1,1,1,-1,-1,1,1,1,-1,-1,1,-1,-1,-1,-1,-1}

⇒ zu=-z
⇐ {0,0,0,0,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0}

⇒ Show[{p0,DensityPlot[trained1[{x,y}],{x,-1.4,2.4},{y,-2,1.5},
PlotPoints → 250,ColorFunction → "CMYKColors"],p0}]
```

参见图5.6。

仍然有一个元素被错误分类，但两个类别之间有相当大的间隔，因此解决方案更稳健。

## 5.2 多层感知机

### 基本理论

使用多于一层，我们可以显著提高网络非线性映射的效率（图5.7）。例如，线性不可分的分类问题可以使用多层神经网络来解决，参见第5.2.1节。然而，优化网络权重的训练算法应该与单层网络的情况不同且更复杂。我们应该记住，网络训练是一个多变量、全局优化问题，它有更多的局部最优解，变量数量与网络中的权重数量一样多。最流行的训练方法之一是反向传播技术，它可以利用实际激活函数的特性 (Deshpande 2017)。

## 5.2 多层感知机

### 5.2.1 多层感知机分类器

### Python

加载一些标准程序

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
import numpy as np
```

让我们考虑月牙形数据集（来自*Python sklearn.dataset库*的人工数据集），它代表一个线性不可分的问题 (Chollet 2018)。

```
from sklearn.datasets import make_moons
X, y =make_moons(n_samples=100,noise=0.25,random_state=3)
```

为*Mathematica*保存坐标对，

```
mmwrite('pubi.mtx',X)
```

将数据导入*Mathematica*，

```
⇒ trainX=Import["pubi.mtx"];
```

数据点的标签

```
y
```

⇐ {1,1,0,1,1,1,1,0,0,0,1,0,1,1,0,1,1,0,1,0,1,0,0,0,1,
1,0,1,0,1,0,0,0,0,1,0,1,1,0,0,0,0,0,0,1,1,1,1,1,0,
1,1,1,1,0,1,1,1,1,1,0,1,1,1,0,1,0,0,0,0,1,1,0,1,
1,0,1,1,0,1,0,1,0,0,0,0,0,0,1,0,0,1,0,0,0,1,1,0,0}

让我们可视化数据集

```
⇒ cluster=%;total=MapThread[{#1,#2}&,{trainX,cluster}];
⇒ clust1=Select[total,#[[2]]==0&];
```

```
⇒ clust2=Select[total,#[[2]]==1&];
⇒ pclust1=Map[#[[1]]&,clust1];
⇒ pclust2=Map[#[[1]]&,clust2];
```

图5.8显示了两个簇，

```
⇒ p0=Show[{ListPlot[pclust1,PlotStyle → {Green,PointSize[0.017]}],
    ListPlot[pclust2,PlotStyle → {Red,PointSize[0.017]}]}]
```

### 加载网络分类器

```
from sklearn.neural_network import MLPClassifier
import mglearn
```

使用*有限内存Broyden-Fletcher-Goldfarb-Shanno* (LBFGS) Saputro and Widyaningsih (2017) 方法优化网络权重。

```
mlp = MLPClassifier(solver='lbfgs', random_state=0).fit(X,y)
```

让我们预测训练集的成员资格

```
cupi=mlp.predict(X)
cupi
```

⇐ {1,1,0,1,1,1,1,0,0,0,1,0,1,1,0,1,1,0,1,0,1,0,0,0,1,
    1,0,1,0,1,0,0,0,0,1,0,1,1,0,0,0,0,0,0,1,1,1,1,1,0,
    1,1,1,1,0,1,1,1,1,1,0,1,1,1,0,1,0,0,0,0,1,1,0,1,
    1,0,1,1,0,1,0,1,0,0,0,0,0,1,0,0,1,0,0,0,1,1,0,0}

### 将结果与训练标签进行比较

```
⇒ zu=%;
⇒ zu-cluster
```

```
← {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,

## 5.2 多层感知机

Sigmoid层，

```
myL=ElementwiseLayer[(Tanh[2#]+1)/2&]
```

让我们定义以下网络

```
net=NetInitialize@NetChain[{LinearLayer[15,"Input" \[Rule] 2],myL, LinearLayer[15],ElementwiseLayer[Ramp],LinearLayer[1]}, "Input" \[Rule] {2}]
```

网络的可视化，参见

```
NetGraph[net]
```

训练集的准备

```
trainingset=Map[#[[1]] \[Rule] (#[[2]])&,total];
```

计算得到的标签

```
uu=Map[#[[1]]&,trainingset];
zu=Map[NetTrain[#]&,uu]//Flatten//Round
```

⇐ {1, 1, 0, 1, 1, 1, 1, 0, 0, 0, 1, 0, 1, 1, 0, 1, 1, 0, 1, 0, 1, 0, 0, 0, 1,
1, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 1, 1, 1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 0,
1, 1, 1, 1, 0, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 0, 0, 0, 0, 0, 1, 1, 0, 1,
1, 0, 1, 1, 0, 1, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 1, 1, 0}

误差

⇒ zu-cluster
⇐ {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0}

让我们可视化结果，参见图5.11。

```
⇒ Show[{p0, DensityPlot[trained[{x, y}] // Flatten // Round, {x, -1.4, 1.8},
{y, -0.6, 1.5}, PlotPoints → 50], p0}, AspectRatio → 0.9]
```

图5.11 通过*Mathematica*进行分类的结果

### 5.2.2 多层感知机回归器

神经网络也可以高效地用于回归（Melnikov 2017）。让我们用一个单变量函数的回归来说明这种能力。

**Python**
加载*Python*回归器

```
from sklearn.neural_network import MLPRegressor
import numpy as np
import matplotlib.pyplot as plt
import random
```

生成自变量的点

```
x=np.arange(0.,1.,0.01).reshape(-1,1)
```

函数值

```
y=np.sin(0.3*np.pi*x).ravel()+np.cos(3*np.pi*x*x).ravel()+
np.random.normal(0,0.15,x.shape).ravel()
y
```

⇐ {0.90955,1.11354,1.1036,0.94152,0.651125,0.756493,1.08785,0.96283,
0.90550,1.05755,1.08715,0.89628,1.21879,1.12197,1.35395,1.32278,
1.06119,1.33492,0.98626,1.16188,0.87097,1.39854,1.12806,0.97950,
1.51184,1.41921,1.57758,1.29661,1.34853,1.02236,0.81539,0.63867,
0.519081,0.516352,0.360143,0.064391,0.14143,-0.305298,-0.388398}

⇒ g=%;

让我们可视化数据点，参见图5.12。

⇒ ListPlot[g]

我们考虑一个具有tanh(x)激活函数的12层神经网络。
使用相同的LBFGS优化方法来训练网络（Raschka 2018）。

```
nn=MLPRegressor(hidden_layer_sizes=(12),activation='tanh',
solver='lbfgs').fit(x,y)
```

让我们将这些测试点作为输入值来使用它

```
test_x=np.arange(-0.01,1.02,0.01).reshape(-1,1)
test_y=nn.predict(test_x)
```

可视化

```
fig = plt.figure()
```

```
ax1=fig.add_subplot(111)
```

```
ax1.scatter(x,y,s=5,c='b',marker="o",label='real')
```

错误信息并不意味着有问题。

```
ax1.plot(test_x,test_y,c='r',label='NN Prediction')
```

结果可以在图5.13中看到。

```
plt.show()
```

### Mathematica

训练数据（图5.14）

```
⇒ yp=g;n= Length[yp];
⇒ xp=Table[i 0.01,{i,1,n}];
⇒ data=Transpose[{xp,yp}];
⇒ p0=ListPlot[data,Frame → True,Axes → None]
```

图5.14 训练数据

```
⇒ trainingdata=Map[{#[[1]]} → {#[[2]]}&,data];
```

### 初始化网络

```
⇒ net=NetInitialize@NetChain[{LinearLayer[12,"Input" → 1],
    ElementwiseLayer[Tanh],LinearLayer[5],
    ElementwiseLayer[Tanh],LinearLayer[1]},"Input" → {1}]
```

```
⇒ NetGraph[net]
```

### 训练网络

```
⇒ trained=NetTrain[net,trainingdata]
```

*Mathematica*的结果可以在图5.15中看到。

```
⇒ Show[{p0,Plot[trained[u],{u,0,1},PlotStyle → Red]},
    Frame → True,Axes → None]
```

图5.15 通过*Mathematica*进行函数逼近

## 5.3 Hopfield网络

### 基本理论

这种最简单的动态网络基本上是为了解决分类问题而开发的（Haykin 2009）。其目的是避免训练过程中的迭代。然而，将训练好的网络用于分类（识别）时，需要连续映射。该网络有一层，每个节点除了自身的节点外，还接收来自其他节点输出的反馈，参见图5.16中$n = 2$个节点的情况

图5.16 $n = 2$个节点的离散Hopfield网络

该网络表示一种自联想记忆，这意味着其输出与其输入相关联，在我们的情况下

$$\begin{pmatrix} x1(t+1) \\ x2(t+1) \end{pmatrix} = \psi \left( W \begin{pmatrix} x1(t) \\ x2(t) \end{pmatrix} \right)$$

其中$W$是由网络的固定点表示的常数权重矩阵，$\psi$是作为激活函数的*符号*函数。对于一个固定点向量

$x_F = \psi(Wx_F)$。

该向量应该是元素为1或$-1$的双极向量。让我们考虑在不进行迭代的情况下计算权重矩阵。作为一个例子，让两个固定点为

$a = \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix}$ 和 $b = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}$。

那么，权重矩阵$W$可以计算为这些向量外积的和，即

$W = a a^T + b b^T = \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix} (1 \times 1 - 1) + \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix} (1 - 1 \times 1) = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & -2 \\ 0 & -2 & 2 \end{pmatrix}$。

将网络应用于其中一个固定点，例如

$\psi(Wa) = \psi \begin{pmatrix} 2 \\ 4 \\ -4 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix} = a$。

当输入向量接近其中一个固定点时，网络输出将收敛到该固定点向量。然而，对于某个输入向量，可能会得到一个未知的输出。

### 5.3.1 数字的恢复

第一个基本示例说明了如何从其退化的数字图像中恢复一个数字。我们考虑数字0、1和2作为网络的平衡点，并尝试识别不完美的数字，这些数字可能类似于平衡（吸引子）数字（Srinivasan et al. 1993）。

### Python

加载处理数组的程序

```
import numpy as np
from neupy import algorithms
```

一个$5 \times 5$分辨率的零数字的二进制图像，采用双极表示。在*Python*中，我们应该使用二进制表示，而不是双极表示

```
zero=np.matrix([
    0, 1, 1, 1, 0,
    1, 0, 0, 0, 1,
    1, 0, 0, 0, 1,
    1, 0, 0, 0, 1,
    1, 0, 0, 0, 1,
    0, 1, 1, 1, 0
])
```

向量形式

```
zero
```

```
⇐ {{0,1,1,1,0,1,0,0,0,1,1,0,0,0,1,1,0,0,0,1,1,0,0,0,1,0,1,1,1,0}}
⇒ zero=%;
```

让我们在*Mathematica*中可视化它，参见图5.17。

```
⇒ Partition[zero//Flatten,5]//MatrixForm
```

$$\begin{pmatrix}
0 & 1 & 1 & 1 & 0 \\ 1 & 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0
\end{pmatrix}$$

```
⇒ MatrixPlot[%,Mesh → True]
```

**图5.17** 零数字，使用*Python*

类似地，数字1和2可以表示为（图5.18）

```
one=np.matrix([
    0, 0, 1, 0, 0,
    0, 1, 1, 0, 0,
    1, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0
])
```

```
one
```

← {{0,0,1,0,0,0,1,1,0,0,1,0,0,1,0,0,0,0,1,0,0,0,0,1,0,0,0,0,1,0,0}}
⇒ one=%;
⇒ Partition[one//Flatten,5]//MatrixForm
\begin{pmatrix} 0 & 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \end{pmatrix}
⇒ MatrixPlot[%,Mesh → True]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_340_0.png)

```python
two=np.matrix([
    0, 1, 1, 0, 0,
    1, 0, 0, 1, 0,
    0, 0, 0, 1, 0,
    0, 1, 1, 0, 0,
    1, 0, 0, 0, 0,
    1, 1, 1, 1, 1
])
```

```python
two
```

← {{0,1,1,0,0,1,0,0,1,0,0,0,0,1,0,0,1,1,0,0,1,0,0,0,0,1,1,1,1,1}}
（见图 5.19）
⇒ two=%;
⇒ Partition[two//Flatten,5]//MatrixForm
\begin{pmatrix} 0 & 1 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 \\ 1 & 1 & 1 & 1 & 1 \end{pmatrix}
⇒ MatrixPlot[%,Mesh → True]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_341_0.png)

图 5.19 使用 Python 表示的数字 2

为 Python 准备定点数据

```python
data = np.concatenate([zero, one,two], axis=0)
```

加载离散 Hopfield 网络并进行训练

```python
dhnet = algorithms.DiscreteHopfieldNetwork(mode='sync')
dhnet.train(data)
```

让我们尝试使用训练好的网络来识别一个不完美的数字零，见图 5.20。

```python
half_zero=np.matrix([
    0, 1, 1, 1, 0,
    1, 0, 0, 0, 1,
    1, 0, 0, 0, 1,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0
    ])
```

```python
half_zero
```

⇐ {{0,1,1,1,0,1,0,0,0,1,1,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0}}
⇒ halfzero=%;
⇒ Partition[halfzero//Flatten,5]//MatrixForm
⇒ MatrixPlot[%,Mesh → True]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_342_0.png)

图 5.20 不完美的数字 0

现在让我们使用 Hopfield 网络来尝试恢复该数字

```python
result = dhnet.predict(half_zero)
result
```

⇐ {{0, 1, 1, 1, 0, 1, 0, 0, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0, 0, 1, 0, 1, 1, 1, 0}}

结果如图 5.21 所示。

```mathematica
⇒ z=%;
⇒ Partition[z//Flatten,5]//MatrixForm
```

```mathematica
(0 1 1 1 0)
(1 0 0 0 1)
(1 0 0 0 1)
(1 0 0 0 1)
(1 0 0 0 1)
(0 1 1 1 0)
```

```mathematica
⇒ MatrixPlot[%,Mesh → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_342_1.png)

图 5.21 恢复的数字 0

现在让我们对一个退化的数字 2 进行同样的尝试，见图 5.22。

## 5.3 Hopfield 网络

```python
half_two=np.matrix([
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    0, 1, 1, 0, 0,
    1, 0, 0, 0, 0,
    1, 1, 1, 1, 1
])
```

```python
half_two
```

⇐ {{0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,0,0,1,0,0,0,0,1,1,1,1,1}}
⇒ z=%;
⇒ Partition[z//Flatten,5]//MatrixForm

```mathematica
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 \\
1 & 1 & 1 & 1 & 1
\end{pmatrix}
```

```mathematica
⇒ MatrixPlot[%,Mesh → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_343_0.png)

结果见图 5.23。

```python
result = dhnet.predict(half_two)
result
```

```python
result
```

⇐ {{0,1,1,0,0,1,0,0,1,0,0,0,0,1,0,0,1,1,0,0,1,0,0,0,0,1,1,1,1,1}}
⇒ z=%;
⇒ Partition[z//Flatten,5]//MatrixForm

```mathematica
\begin{pmatrix}
0 & 1 & 1 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 & 0 \\
0 & 1 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 \\
1 & 1 & 1 & 1 & 1
\end{pmatrix}
```

```mathematica
MatrixPlot[%,Mesh -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_344_0.png)

图 5.23 恢复的退化数字 2

现在让我们尝试一个不同的图像，见图 5.24。

```python
half_what=np.matrix([
    1, 1, 1, 0, 0,
    0, 0, 0, 1, 0,
    0, 0, 0, 1, 0,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    0, 0, 0, 0, 0
])
```

```python
half_what
```

```python
{{1,1,1,0,0,0,0,0,1,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0}}
```

```python
z=%;
```

```python
Partition[z//Flatten,5]//MatrixForm
```

```mathematica
\begin{pmatrix} 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{pmatrix}
```

```mathematica
MatrixPlot[%,Mesh -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_344_1.png)

图 5.24 作为输入的“什么”的一部分（一个待识别的未知图像）

## 5.3 Hopfield 网络

使用我们的网络，我们得到一个未知的平衡“数字”，见图 5.25

```python
result = dhnet.predict(half_what)
result
```

```python
result
```

⇐ {{0,0,1,0,0,1,1,1,0,0,1,0,1,0,0,0,1,1,0,0,1,0,1,0,0,1,1,1,1,1}}
⇒ z=%;
⇒ Partition[z//Flatten,5]//MatrixForm

```mathematica
(
0 0 1 0 0
1 1 1 0 0
1 0 1 0 0
0 1 1 0 0
1 0 1 0 0
1 1 1 1 1
)
⇒ MatrixPlot[%,Mesh → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_345_0.png)

未知的定点！我们可以使用异步网络方法来解决这个问题。

```python
from neupy import environment
environment.reproducible()
```

此外，让我们使用 400 次迭代进行识别

```python
dhnet.mode='async'
dhnet.n_times=400
```

```python
result = dhnet.predict(half_what)
result
```

```python
result
```

⇐ {{0,0,1,0,0,0,1,1,0,0,1,0,1,0,0,0,0,1,0,0,0,1,0,0,0,0,1,0,0}}

现在，我们可以找到一个合适的定点，见图 5.26。

```mathematica
⇒ z=%;
⇒ Partition[z//Flatten,5]//MatrixForm
```

```mathematica
MatrixPlot[%,Mesh -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_346_0.png)

## Mathematica

Hopfield 网络在最新版本的 *Mathematica* 14.0 中未实现。以下语句可以在 *Mathematica* 14.0 中使用 *Neural Networks Application Package* 进行评估。

加载包

```mathematica
<<NeuralNets`
```

此函数将二进制输入转换为双极输入

```mathematica
fun[u_] := Map[If[# == 0, -1, #] &, u]
```

训练集，

```mathematica
x = Map[fun[#] &, {zero, one, two}]
{{-1, 1, 1, 1, -1, 1, -1, -1, -1, 1, 1, -1, -1, -1, 1,
  1, -1, -1, -1, 1, 1, -1, -1, -1, 1, 1, 1, 1, -1},
 {-1, -1, 1, -1, -1, 1, 1, -1, -1, -1, 1, -1, 1, -1, -1,
  -1, -1, 1, -1, -1, -1, -1, -1, 1, -1, -1},
 {-1, 1, 1, -1, -1, 1, 1, -1, -1, 1, -1, -1, -1, -1, 1, -1,
  -1, 1, 1, 1, -1, -1, 1, -1, -1, -1, -1, 1, 1, 1, 1}}
```

生成的网络

```mathematica
hop = HopfieldFit[x]
Hopfield[W, {NetType -> Discrete,
  CreationDate -> {2018, 10, 19, 10, 31, 38.4608273}}]
```

解决重建问题，见图 5.27 和 5.28

## 5.3 Hopfield 网络

```mathematica
⇒ halfzeroM=fun[halfzero]
⇐ {-1,1,1,1,-1,1,-1,-1,-1,-1,1,1,-1,-1,-1,-1,1,-1,
    -1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1}

⇒ hop[halfzeroM]
⇐ {{-1.,1.,1.,1.,-1.,1.,-1.,-1.,-1.,-1.,1.,1.,-1.,-1.,-1.,-1.,1.,-1.,
    1.,1.,-1.,-1.,-1.,-1.,1.,1.,-1.,-1.,-1.,-1.,1.,-1.,1.,1.,1.,-1.}}

⇒ Partition[%//Flatten,5]
⇐ {{-1.,1.,1.,1.,-1.},{1.,-1.,-1.,-1.,1.},{1.,-1.,-1.,-1.,1.},
    {1.,-1.,-1.,-1.,1.},{1.,-1.,-1.,-1.,1.},{-1.,1.,1.,1.,-1.}}

⇒ MatrixPlot[%,Mesh → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_347_0.png)

```mathematica
⇒ halftwoM=fun[halfwo]
⇐ {-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,
    -1,-1,1,1,-1,-1,1,-1,-1,-1,-1,-1,1,1,1,1,1,1,1}

⇒ hop[halftwoM]
⇐ {{-1.,1.,1,-1.,-1.,1.,1,-1.,-1.,1.,1,-1.,-1.,-1.,-1.,1.,-1.,
    -1.,1.,1.,-1.,-1.,-1.,1.,-1.,-1.,-1.,-1.,-1.,1.,1.,1.,1.,1.,1.}}

⇒ Partition[%//Flatten,5]
⇐ {{-1.,1.,1,-1.,-1.},{1.,1,-1.,-1.,1.},{-1.,-1.,-1.,1.,-1.},
    {-1.,1.,1.,-1.,-1.},{1.,-1.,-1.,-1.,-1.},{1.,1.,1.,1.,1.}}

⇒ MatrixPlot[%,Mesh → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_347_1.png)

Mathematica Hopfield 函数无需任何修改即可解决第三个问题，但它提供了不同的定点。异步网络识别的是数字 1，而现在我们得到的是数字 2，见图 5.29

```mathematica
⇒ halfwhatM=fun[halfwhat]
⇐ {1,1,1,-1,-1,-1,-1,-1,1,-1,-1,-1,-1,1,-1,-1,
    -1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1}

⇒ hop[halfwhatM]
⇐ {{-1,1,1,1,-1,-1,-1,-1,1,-1,-1,-1,-1,-1,-1,1,-1,
    -1,-1,1,1,-1,-1,1,-1,-1,-1,-1,1,1,1,1,1}}

⇒ Partition[%//Flatten,5]
⇐ {{-1,1,1,-1,-1},{1,-1,-1,1,-1},{-1,-1,-1,1,-1},
    {-1,1,1,-1,-1},{1,-1,-1,-1,-1},{1,1,1,1,1}}

⇒ MatrixPlot[%,Mesh → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_348_0.png)

图 5.29 重建了“什么”的一部分（Mathematica 对 5.24 中输入的响应）

### 5.3.2 退化图像的重建

我们创建一个具有三个定点的 Hopfield 网络。状态向量有 400 个元素，代表大小为 20×20 的二值化图像。这些图像是人脸、剑和小屋，见图 5.30。

加载图像

```mathematica
⇒ H1=Import["M:\Pink\Head.dat"];
⇒ S1=Import["M:\Pink\Sword.dat"];
⇒ P1=Import["M:\Pink\Home.dat"];
```

转换为二进制形式

```mathematica
⇒ H1=H1/.{255 → 1};S1=S1/.{255 → 1};P1=P1/.{255 → 1};
⇒ H1//MatrixForm
```

## 5.3 霍普菲尔德网络

$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 \\
1 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 0 & 0 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 0 & 0 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 1 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 \\
1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1
\end{pmatrix}
$$

```mathematica
p1=ListDensityPlot[
    H1//Reverse,ColorFunction -> GrayLevel,Mesh -> True];
p2=ListDensityPlot[
    S1//Reverse,ColorFunction -> GrayLevel,Mesh -> True];
p3=ListDensityPlot[
    P1//Reverse,ColorFunction -> GrayLevel,Mesh -> True];
GraphicsGrid[{{p1,p2,p3}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_349_0.png)

退化的图像见图 5.31。

```mathematica
Hd=Import["M:\Pink\Head4.dat"];
Sd=Import["M:\Pink\Sword4.dat"];
Pd=Import["M:\Pink\Home4.dat"];
Hd=Hd/.{255 -> 1};Sd=Sd/.{255 -> 1};Pd=Pd/.{255 -> 1};
p1d=ListDensityPlot[
    Hd//Reverse,ColorFunction -> GrayLevel,Mesh -> True];
p2d=ListDensityPlot[
    Sd//Reverse,ColorFunction -> GrayLevel,Mesh -> True];
p3d=ListDensityPlot[
    Pd//Reverse,ColorFunction -> GrayLevel,Mesh -> True];
GraphicsGrid[{{p1d,p2d,p3d}}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_350_0.png)

## 为 *Python* 保存数据

```mathematica
P1n={Flatten[H1]};P2n={Flatten[S1]};P3n={Flatten[P1]};
Pdn={Flatten[Hd]};P2d={Flatten[Sd]};P3d={Flatten[Pd]};
Export["cuki1.mtx",P1n];
Export["cuki2.mtx",P2n];
Export["cuki3.mtx",P3n];
Export["cuki11.mtx",Pdn];
Export["cuki21.mtx",P2d];
Export["cuki31.mtx",P3d];
```

## **Python**

## 加载基础程序和数据集

```python
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

```python
caki1=mmread('cuki1.mtx')
caki2=mmread('cuki2.mtx')
caki3=mmread('cuki3.mtx')
caki11=mmread('cuki11.mtx')
caki21=mmread('cuki21.mtx')
caki31=mmread('cuki31.mtx')
```

```python
data = np.concatenate([caki1, caki2,caki3], axis=0)
```

## 训练网络 (Shevchuk 2015)

```python
dhnet = algorithms.DiscreteHopfieldNetwork(mode='sync')
dhnet.train(data)
```

重建退化的图像，见图 5.32、5.33 和 5.34。

```python
t=dhnet.predict(caki11)
mmwrite('cico.mtx',t)
```

```mathematica
z=Import["cico.mtx"];
pp=Partition[Reverse[Flatten[z]],20];
ListDensityPlot[pp,ColorFunction -> GrayLevel,Mesh -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_351_0.png)

图 5.32 重建的人脸

```python
t=dhnet.predict(caki21)
mmwrite('cico.mtx',t)
```

```mathematica
z=Import["cico.mtx"];
pp=Partition[Flatten[z],20]//Transpose//Reverse;
ListDensityPlot[pp,ColorFunction -> GrayLevel,Mesh -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_351_1.png)

图 5.33 重建的剑

```python
t=dhnet.predict(caki31)
mmwrite('cico.mtx',t)
```

```mathematica
z=Import["cico.mtx"];
z=%;
pp=Partition[Flatten[z],20]//Reverse;
ListDensityPlot[pp,ColorFunction -> GrayLevel,Mesh -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_351_2.png)

图 5.34 重建的小屋

## Mathematica

在 *Mathematica* 的情况下，我们需要像素值的双极表示

```mathematica
H1b=H1/.{255 -> 1,0 -> -1};S1b=S1/.{255 -> 1,0 -> -1};
P1b=P1/.{255 -> 1,0 -> -1};
```

## 训练数据的准备

```mathematica
x=Map[Partition[#,20]&, {H1b,S1b,P1b}];
xv = Map[Flatten, x, {1}];
```

## 训练霍普菲尔德网络

```mathematica
hopD = HopfieldFit[xv]
Hopfield[W, {NetType -> Discrete,
    CreationDate -> {2016,10,27,13,6,47.0610803}}]
```

## 退化数据的准备

```mathematica
Hdb=Hd/.{255 -> 1,0 -> -1};Sdb=Sd/.{255 -> 1,0 -> -1};
Pdb=Pd/.{255 -> 1,0 -> -1};
xd=Map[Partition[#,20]&, {Hdb,Sdb,Pdb}];
```

重建的图像见图 5.35、5.36 和 5.37。

```mathematica
x1v = Map[Flatten, xd, {1}][[1]];
y1=hopD[x1v];
ListDensityPlot[Partition[First[y1],20],
    FrameTicks -> None,Mesh -> True,ColorFunction -> GrayLevel]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_352_0.png)

```mathematica
x2v = Map[Flatten, xd, {1}][[2]];
y2=hopD[x2v];
ListDensityPlot[Partition[First[y2],20],
    FrameTicks -> None,Mesh -> True,ColorFunction -> GrayLevel]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_352_1.png)

```mathematica
x3v = Map[Flatten, xd, {1}][[3]];
y3=hopD[x3v];
ListDensityPlot[Partition[First[y3],20],
    FrameTicks -> None,Mesh -> True,ColorFunction -> GrayLevel]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_353_0.png)

图 5.37 重建的小屋

对于小屋识别，属于迭代步骤 1、26、52、78 和 104 之一的图像见图 5.38，展示了识别过程的演变。

```mathematica
y3T=hopD[x3v,Trajectories -> True][[1]];
yy3=Map[Partition[#,20]&,
    {y3T[[1]],y3T[[26]],y3T[[52]],y3T[[78]],y3T[[104]]}];
yyg=(ListDensityPlot[#1,DisplayFunction -> Identity,
    FrameTicks -> None,Mesh -> True,
    ColorFunction -> GrayLevel]&)/@yy3;Show[GraphicsGrid[{yyg}]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_353_1.png)

图 5.38 小屋的重建步骤

## 5.4 无监督网络

## 基本理论

这类网络代表了一种无监督学习技术，与聚类非常相似。网络试图在数据集中找到聚类及其聚类中心 (Usama et al. 2017)。最简单的方法是所谓的*竞争学习*方法。基本算法如下：

- 1) 随机生成 $K$ 个码本向量，代表 $K$ 个聚类的中心，$w_i = 1,2,...K$
- 2) 从 $M$ 个总元素中随机选择一个数据元素 $x_k$，并计算它到每个中心的距离，
- 3) 假设获胜的码本向量，即最接近数据点的码本是第 $i$ 个码本
- 4) 然后我们修改这个码本向量的位置为
$$w_i^{new} = w_i^{old} + \Delta(n)(x_k - w_i^{old})$$

见图 5.39

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_354_0.png)

这意味着这个码本向量将向 $x_k$ 数据元素移动一点，其中 $\Delta(n)$ 是步长，它可能取决于当前的迭代步数

- 5) 重复步骤 1) - 4) $M$ 次。
- 6) 重复步骤 1) - 5)，直到码本向量的位置不再发生变化

## 备注

- a) 该算法最小化所有码本向量的距离之和 (Shevchuk 2017)，
$$S(w_1, w_2, ..., w_K) = \sum_{i=1}^{K} \sum_{k=k_i}^{M_i} (x_{i,k} - w_i)$$
- b) 可能会出现一些码本向量从未获胜，因此没有数据元素属于它们。这些被称为死码本。

### 5.4.1 示例说明

让我们考虑以下简单的数据集，并对其进行可视化，见图 5.40。

```mathematica
x={{0.1961`,0.9806`},{-0.1961`,0.9806`},{0.9806`,0.1961`},
{0.9806`,-0.1961`},{-0.5812`,-0.8137`},{-0.8137`,-0.5812`}};
p1=ListPlot[x,PlotStyle -> {PointSize[0.025],RGBColor[1,0,0]},
Frame -> True,Axes -> None]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_355_0.png)

## Mathematica

加载包

```mathematica
<<NeuralNetworks`
```

让我们初始化网络，假设三个聚类

```mathematica
unsup=InitializeUnsupervisedNet[x,3];
```

训练过程，见图 5.41。

```mathematica
{unsup,fitrecord}=
UnsupervisedNetFit[x,unsup,50,ReportFrequency -> 5];
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_355_1.png)

在此过程中，所有簇中元素到其对应码本中心的距离之和将被最小化。在我们的例子中，最小值为：

```
⇒ UnsupervisedNetDistance[unsup,x]
⇐ 0.185535
```

图 5.42 展示了移动码本中心的轨迹：

```
⇒ NetPlot[fitrecord,x]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_356_0.png)

三个中心的坐标：

```
⇒ unsup[[1]]
⇐ {{-0.680196,-0.71353},{0.980579,-0.0326197},{-0.0156818,0.980122}}
```

## Python

加载过程和数据

```python
import numpy as np
from neupy import algorithms, environment
environment.reproducible()

input_data = np.array([
    [0.1961, 0.9806],
    [-0.1961, 0.9806],
    [0.9806, 0.1961],
    [0.9806, -0.1961],
    [-0.5812, -0.8137],
    [-0.8137, -0.5812],
])
input_data
```

```
⇐ {{0.1961,0.9806},{-0.1961,0.9806},{0.9806,0.1961},
    {0.9806,-0.1961},{-0.5812,-0.8137},{-0.8137,-0.5812}}
```

加载网络算法并参数化函数：

## 5.4 无监督网络

```python
sofmnet = algorithms.SOFM(
    n_inputs=2,
    n_outputs=3,
    step=0.5,
    show_epoch=100,
    shuffle_data=True,
    verbose=True,
    learning_radius=0,
    features_grid=(3, 1),
)
```

主要信息
[ALGORITHM] SOFM
[OPTION] verbose = True
[OPTION] epoch_end_signal = None
[OPTION] show_epoch = 100
[OPTION] shuffle_data = True
[OPTION] step = 0.5
[OPTION] train_end_signal = None
[OPTION] n_inputs = 2
[OPTION] distance = euclid
[OPTION] features_grid = [3, 1]
[OPTION] grid_type = rect
[OPTION] learning_radius = 0
[OPTION] n_outputs = 3
[OPTION] reduce_radius_after = 100
[OPTION] reduce_std_after = 100
[OPTION] reduce_step_after = 100
[OPTION] std = 1
[OPTION] weight = Normal(mean=0, std=0.01)

训练过程

```python
sofmnet.train(input_data,epochs=100)
```

码本向量的坐标，x 和 y 坐标的列表

```python
sofmnet.weight[0:2, :]
```

```
⇐ {{-0.0126041,-0.705751,0.9806},{0.9806,-0.689149,-0.0227187}}
```

图 5.43 展示了码本向量：

```
⇒ Show[{p1,ListPlot[Transpose[%],PlotStyle → Blue]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_357_0.png)

图 5.43 结果中心（蓝色）

数据元素的隶属函数：

```python
list1=[]
for data in input_data:
    list1.append(sofmnet.predict(np.reshape(data, (2, 1)).T))
```

```python
list1
```

```
⇐ {{1,0,0}},{{1,0,0}},{{0,0,1}},{{0,0,1}},{{0,1,0}},{{0,1,0}}
```

这意味着，例如，第一个元素（参见输入数组 -[0.1961, 0.9806]）属于第一个集合 (1,0,0)。

### 5.4.2 鸢尾花数据集

让我们使用无监督网络对鸢尾花数据集进行聚类。我们考虑两个特征：花瓣宽度和花瓣长度。

加载过程

```python
import numpy as np
from sklearn import datasets

from neupy import algorithms, environment
environment.reproducible()
```

数据集

```python
iris = datasets.load_iris()
```

考虑两个特征

```python
X=iris.data[:,[2,3]]
y=iris.target
```

为 *Mathematica* 保存数据：

```python
np.savetxt('M:\dataX.txt',X,fmt='%.2e')
```

数据元素的标签

```
⇐ {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,

## 5.4 无监督网络

```mathematica
data0 = Map[{#[[1]], #[[2]]} &, Select[datat, #[[3]] == 0 &]];
data1 = Map[{#[[1]], #[[2]]} &, Select[datat, #[[3]] == 1 &]];
data2 = Map[{#[[1]], #[[2]]} &, Select[datat, #[[3]] == 2 &]];
p0 = ListPlot[{data0, data1, data2}, PlotStyle -> {Green, Red, Blue},
   Frame -> True, Axes -> None, PlotMarkers -> {Automatic},
   AspectRatio -> 0.9, FrameLabel -> {"petallength", "petal width"},
   Frame -> True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_359_0.png)

图 5.44 待聚类的数据集

## Python

### 参数设置

```python
sofmnet = algorithms.SOFM(
    n_inputs=2,
    n_outputs=3,
    step=0.4,
    show_epoch=100,
    shuffle_data=True,
    verbose=True,
    features_grid=(3, 1),
)
```

```
Main information
[ALGORITHM] SOFM
[OPTION] verbose = True
[OPTION] epoch_end_signal = None
[OPTION] show_epoch = 100
[OPTION] shuffle_data = True
[OPTION] step = 0.4
[OPTION] train_end_signal = None
[OPTION] n_inputs = 2
[OPTION] distance = euclid
[OPTION] features_grid = [3, 1]
[OPTION] grid_type = rect
[OPTION] learning_radius = 0
[OPTION] n_outputs = 3
[OPTION] reduce_radius_after = 100
[OPTION] reduce_std_after = 100
[OPTION] reduce_step_after = 100
[OPTION] std = 1
[OPTION] weight = Normal(mean=0, std=0.01)
```

### 训练网络

```python
sofmnet.train(X, epochs=1500)
```

```
Start training
[TRAINING DATA] shapes: (150, 2)
[TRAINING] Total epochs: 1500
-------------------------------------------------------------------
|     Epoch |   Train err |   Valid err |        Time |
-------------------------------------------------------------------
|         1 |     0.46922 |           - |      47 ms |
|        10 |     0.24516 |           - |      47 ms |
|       200 |     0.24426 |           - |      47 ms |
|       300 |     0.23746 |           - |      47 ms |
|       400 |     0.24027 |           - |      47 ms |
|       500 |     0.23996 |           - |      47 ms |
|       600 |     0.23709 |           - |      47 ms |
|       700 |     0.23738 |           - |      47 ms |
|       800 |     0.23862 |           - |      47 ms |
|       900 |     0.23704 |           - |      47 ms |
|      1000 |     0.23334 |           - |      47 ms |
|      1100 |     0.23588 |           - |      47 ms |
|      1200 |     0.23366 |           - |      47 ms |
|      1300 |     0.23544 |           - |      47 ms |
|      1400 |     0.23598 |           - |      47 ms |
|      1500 |     0.23438 |           - |      47 ms |
-------------------------------------------------------------------
```

码本向量 $(x_1,x_2,x_3)$ 和 $(y_1,y_2,y_3)$ 的坐标

```python
sofmnet.weight[0:2, :]
```

```mathematica
{{1.45812, 4.26827, 5.61301}, {0.242962, 1.34391, 2.03483}}
c = Transpose[%];
```

### 训练后元素的标签结果

```python
list1 = []
for data in X:
    list1.append(sofmnet.predict(np.reshape(data, (2, 1)).T))
```

```python
list1
```

```mathematica
{{{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}},
    {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}},
    {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}}, {{1, 0, 0}},
    :
    {{0, 0, 1}}, {{0, 0, 1}}, {{0, 0, 1}}, {{0, 0, 1}}, {{0, 0, 1}},
    {{0, 0, 1}}, {{0, 0, 1}}, {{0, 0, 1}}, {{0, 0, 1}}, {{0, 0, 1}}}
```

```mathematica
yy = Map[Flatten[#] &, %];
```

```mathematica
{{1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0},
    {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0},
    {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0}, {1, 0, 0},
    :
    {0, 1, 0}, {0, 0, 1}, {0, 0, 1}, {0, 0, 1}, {0, 0, 1}, {0, 0, 1},
    {0, 0, 1}, {0, 0, 1}, {0, 0, 1}, {0, 0, 1}, {0, 0, 1}, {0, 0, 1}}
```

```mathematica
yyy = Map[#[[0, 1, 2]] &, yy]
```

```mathematica
{0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,

### 5.4.3 Voronoi 网格

假设我们希望将一组点（见图 5.46）划分为十个子集，同时保留原始拓扑结构。

加载数据集

```
⇒ dataQ=Import["M:\f_01_05.dat"]/1000;
```

```
import numpy as np
from sklearn import datasets

from neupy import algorithms, environment
environment.reproducible()
```

```
from numpy import array, matrix
from scipy.io import mmread, mmwrite
```

```
⇒ dataQ2=Map[{#[[1]],#[[2]]}&,dataQ];
⇒ p0=ListPlot[dataQ2]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_363_0.png)

图 5.46 待聚类的数据集

```
⇒ Export["cuki.mtx",dataQ2]
⇒ cuki.mtx
```

### Python

将数据集读入 Python

```
caki=mmread('cuki.mtx')
```

参数化函数

```
sofmnet = algorithms.SOFM(
    n_inputs=2,
    n_outputs=10,
    step=0.4,
    show_epoch=20,
    shuffle_data=True,
    verbose=True,
    features_grid=(5, 2),
)
```

我们有两个输入和十个输出。

```
Main information
[ALGORITHM] SOFM
[OPTION] verbose = True
[OPTION] epoch_end_signal = None
[OPTION] show_epoch = 20
[OPTION] shuffle_data = True
[OPTION] step = 0.4
[OPTION] train_end_signal = None
[OPTION] n_inputs = 2
[OPTION] distance = euclid
[OPTION] features_grid = [5, 2]
[OPTION] grid_type = rect
[OPTION] learning_radius = 0
[OPTION] n_outputs = 10
[OPTION] reduce_radius_after = 100
[OPTION] reduce_std_after = 100
[OPTION] reduce_step_after = 100
[OPTION] std = 1
[OPTION] weight = Normal(mean=0, std=0.01)
```

### 训练过程

```
sofmnet.train(caki,epochs=50)
```

```
Start training
[TRAINING DATA] shapes: (2670, 2)
[TRAINING] Total epochs: 50
--------------------------------------------------
| Epoch | Train err | Valid err | Time |
--------------------------------------------------
| 1 | 0.022902 | - | 1 sec |
| 20 | 0.022270 | - | 858 ms |
| 40 | 0.021920 | - | 889 ms |
| 50 | 0.021701 | - | 858 ms |
--------------------------------------------------
```

```
list1=[]
for data in caki:
    list1.append(sofmnet.predict(np.reshape(data, (2, 1)).T))
```

### 元素的标签（图 5.47）

```
← {{{0,0,0,0,1,0,0,0,0,0}},{{0,0,0,0,1,0,0,0,0,0}},
    {{0,0,0,0,1,0,0,0,0,0}},{{0,0,0,0,1,0,0,0,0,0}},
    {{0,0,0,0,1,0,0,0,0,0}},{{0,0,0,0,1,0,0,0,0,0}},
    OutputSizeLimit`Skeleton [2658],
    {{0,0,0,0,0,0,0,0,1,0}},{{0,0,0,0,0,0,0,0,1,0}},
    {{0,0,0,0,0,0,0,0,1,0}},{{0,0,0,0,0,0,0,0,1,0}},
    {{0,0,0,0,0,0,0,0,1,0}},{{0,0,0,0,0,0,0,0,1,0}}}
    large output show less show more show all set size limit...
```

```
⇒ yy=Map[Flatten[#]&, %];
⇒ yyy=Map[#[[0,1,2,3,4,5,6,7,8,9]]&, yy];
```

### 码本向量的坐标，(x1,...,x10) 和 (y1,...,y10)

```
sofmnet.weight[0:2, :]
```

```
← {{-0.124046,-0.0830807,0.00767717,-0.0265025,-0.15188,
    -0.0204085,0.0463383,-0.10913,0.0576955,-0.0427581},
    {-0.0684907,-0.139941,-0.131987,-0.0525824,0.0128014,
    0.100778,0.0636908,0.0709744,-0.0357107,0.010534}}
```

```
⇒ cc=Transpose[%];
⇒ p1=ListPlot[{cc},PlotStyle → Red];
⇒ p2=Show[{p0,p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_365_0.png)

图 5.47 得到的码本向量（红色）

有了码本向量的坐标，我们就可以识别属于不同簇的点，见图 5.48。

```
⇒ datat=MapThread[Join[#1,{#2}]&,{dataQ2,yyy}];
⇒ index=Range[10]-1;
⇒ fata={};
⇒ Do[AppendTo[fata,Map[
    {#[[1]],#[[2]]}&,Select[datat,#[[3]]==index[[i+1]]&]]],{i,0,9}]
⇒ p10=ListPlot[fata,Frame → True,Axes → None];
⇒ P=Show[{p0,p1,p10}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_365_1.png)

图 5.48 十个簇

我们可以通过剖分，即生成 *Voronoi 网格*，得到相同的子集，见图 5.49。

将一个平面用 *n* 个点划分为凸多边形，使得每个多边形恰好包含一个生成点，并且给定多边形中的每个点都比任何其他点更靠近其生成点。Voronoi 图有时也被称为 *Dirichlet 剖分*。这些单元被称为 *Dirichlet 区域*、*Thiessen 多面体* 或 *Voronoi 多边形*。

### **Mathematica**

```
⇒ ki=VoronoiMesh[cc,MeshCellStyle → {{1,All} → White,
    {0,All} → Black},AspectRatio → 0.8];
⇒ Show[{ki,P}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_366_0.png)

图 5.49 得到的中心点（蓝色）

## **5.4.4 稳健回归**

无监督神经网络可以应用于“消除”异常值，以便将函数拟合到点云。让我们考虑以下点云，见图 5.50。

```
⇒ Clear[sinc]
⇒ sinc[x_]/;x!=0:=Sin[x]/x
⇒ sinc[x_]/;x==0:=1
⇒ SeedRandom[2];data=Table[{x,sinc[x]+2
    Random[NormalDistribution[0,0.1]]},{x,-10,10,0.05}];
⇒ pdata=ListPlot[data,AspectRatio → 0.8,PlotRange → {-0.7,1.6},
    Epilog → {Green,Map[Point,data]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_367_0.png)

我们希望使用非参数回归来近似这些点。让我们采用具有 16 个码本的聚类。

```
Export["cuki.mtx", data]
cuki.mtx
```

### Python

```
caki=mmread('cuki.mtx')
```

```
sofmnet = algorithms.SOFM(
    n_inputs=2,
    n_outputs=16,
    step=0.4,
    show_epoch=50,
    shuffle_data=True,
    verbose=True,
    features_grid=(8, 2),
)
```

```
Main information
[ALGORITHM] SOFM
[OPTION] verbose = True
[OPTION] epoch_end_signal = None
[OPTION] show_epoch = 50
[OPTION] shuffle_data = True
[OPTION] step = 0.4
[OPTION] train_end_signal = None
[OPTION] n_inputs = 2
[OPTION] distance = euclid
[OPTION] features_grid = [8, 2]
[OPTION] grid_type = rect
[OPTION] learning_radius = 0
[OPTION] n_outputs = 16
[OPTION] reduce_radius_after = 100
[OPTION] reduce_std_after = 100
[OPTION] reduce_step_after = 100
[OPTION] std = 1
[OPTION] weight = Normal(mean=0, std=0.01)
```

```
sofmnet.train(caki,epochs=500)
```

```
Start training
[TRAINING DATA] shapes: (401, 2)
[TRAINING] Total epochs: 500
---------------------------------------------------
| Epoch | Train err | Valid err | Time |
---------------------------------------------------
| 1 | 0.57089 | - | 156 ms |
| 50 | 0.25336 | - | 125 ms |
| 100 | 0.25626 | - | 140 ms |
| 150 | 0.25190 | - | 140 ms |
| 200 | 0.24566 | - | 140 ms |
| 250 | 0.24918 | - | 140 ms |
| 300 | 0.24723 | - | 125 ms |
| 350 | 0.24588 | - | 125 ms |
| 400 | 0.24669 | - | 125 ms |
| 450 | 0.24495 | - | 156 ms |
| 500 | 0.24450 | - | 156 ms |
---------------------------------------------------
```

码本向量的坐标见图 5.51。

```
sofmnet.weight[0:2, :]
```

```
← {{7.02132,2.09913,0.730749,3.40938,4.61752,8.1838,-8.37554,
-1.97268,9.39964,-0.662101,-9.4911,-4.68233,-7.17876,-3.25931,
5.82016,-5.90641},{0.133833,0.434031,0.803546,-0.0647337,
-0.192478,0.0401029,0.200271,0.504017,-0.0313606,0.904776,
-0.032679,-0.261859,0.0245919,0.0110725,-0.0613287,-0.0200913}}
⇒ cc=Transpose[%];
⇒ p1=ListPlot[{cc},PlotStyle → Red];
⇒ Show[{PP,p1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_369_0.png)

图 5.51 原始函数与码本向量（红色）

### 5.4.5 Kohonen 映射

为了提高聚类效率，我们不仅修改获胜码本向量，还修改其邻域内的其他码本向量，但权重不同（较小）。为此，需要定义当前获胜码本向量的邻域拓扑。这种二维邻域拓扑称为 Kohonen 映射（有时称为自组织映射 SOM），见图 5.52。该图说明了 2×3 = 6 个码本向量的拓扑结构。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_369_1.png)

图 5.52 2×3 = 6 个码本向量的拓扑结构

属于邻域拓扑的码本向量的修改是加权的，如图 5.53 所示。邻域码本向量的权重由一个矩阵表示

## 5.4 无监督网络

$$\boldsymbol{\Omega}_{i,j} = \begin{pmatrix} 6 & 4 & 2 & 3 & 4 \\ 4 & 2 & \mathbf{0} & \mathbf{1} & \mathbf{2} \\ 5 & 3 & \mathbf{1} & \mathbf{2} & \mathbf{3} \end{pmatrix}$$

矩阵元素表示到获胜码本向量的距离。码本向量的权重可以计算为

$$w_{i,j}^{new} = w_{i,j}^{old} + \eta(n)e^{-\xi(n)\Omega_{i,j}}\left(x_k - w_{i,j}^{old}\right)$$

其中 $e^{-\xi(n)\Omega_{i,j}}$ 是邻域函数。例如，让我们考虑以下点集，见图 5.53。

```
⇒ angles=Table[Pi/200. i,{i,0,99}];
⇒ x=Map[{Cos[#],Sin[#]}RandomReal[{0.9,1.1}]&,angles];
⇒ p1=ListPlot[x,PlotRange → {{0,1},{0,1}},
    PlotStyle → {PointSize[0.01],RGBColor[0,0,0]},AspectRatio → 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_370_0.png)

我们希望用十个码本向量来表示这些点的拓扑结构。

# **Mathematica**

首先，让我们使用标准的竞争学习技术（不使用SOM）和六个码本向量。初始化并训练网络

```
⇒ unsup=InitializeUnsupervisedNet[x,6];
⇒ {unsup,fitrecord}=UnsupervisedNetFit[x,unsup,100,
    ReportFrequency → 1];//Quiet
```

图 5.54 显示了结果。

```
⇒ p3=ListPlot[unsup[[1]],PlotRange → {{0,1},{0,1}},
    PlotStyle → {PointSize[0.02],RGBColor[1,0,0]}];
⇒ Show[{p3,p1},AspectRatio → 1,PlotRange → All]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_371_0.png)

现在，让我们使用竞争学习（SOM）和以下对称邻域定义

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_371_1.png)

其中向量的元素表示到获胜码本向量的相对距离

```
⇒ unsup=InitializeUnsupervisedNet[x,6,SOM → {6,1}];
⇒ {som,fitrecord}=UnsupervisedNetFit[x,6,100,SOM → {6,1}]
```

图 5.55 显示了结果

```
⇒ p6=NetPlot[som,x];
⇒ p7=ListPlot[som[[1]],PlotRange → {{0,1},{0,1}},
    PlotStyle → {PointSize[0.02],RGBColor[1,0,0]}];
⇒ Show[{p6,p7},AspectRatio → 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_372_0.png)

图 5.55 使用SOM技术的码本向量

### 5.4.6 将球体拟合到点云数据

让我们考虑一个由低分辨率传感器导致不连续效应的数据云。在我们的案例中，原始物体是一个半径为 R = 0.152 m 的球体，放置在真实世界位置 x = 0, y = 0，物体距离为 z = 3 m。测量数据

```
⇒ dataQ=Import["G:\f_01_05.dat"]/1000;
```

数据点的数量是，

```
⇒ n=Length[dataQ]
⇐ 2670
```

图 5.56 显示了测量点以及待估计的球体

```
⇐ p1=ListPointPlot3D[dataQ,
    PlotStyle → Directive[Blue,PointSize[0.006)],Axes → False,
    Boxed → False,PlotRange → {{-0.2,0.2},{-0.2,0.2},{2.8,3.2}},
    BoxRatios → {1,1,1}];
⇒ a0=a;b0=b;c0=c;d0=d;R0=R;
⇒ p2=Graphics3D[{Specularity[White,30],Orange,Opacity[0.1],
    Sphere[{a,b,c},R ]/.{a → a0,b → b0,c → c0,R → R0},
    PlotRange → {{-0.2,0.2},{-0.2,0.2},{2.8,3.2}},
    Axes → False,BoxRatios → {1,1,1}];
⇒ Show[{p1,p2}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_373_0.png)

**图 5.56** 测量数据与待估计物体

# *Mathematica*

我们尝试用25个码本向量来表示测量点，这些向量位于5×5的对称SOM中

```
⇒ {som, fitrecord}=
    UnsupervisedNetFit[dataQ, 25, 100, SOM → {5, 5}]; //Quiet
```

让我们显示码本向量和待估计的球体，见**图 5.57**。

```
⇒ p3=ListPointPlot3D[dataSOM,
    PlotStyle → Directive[Red], BoxRatios → {1, 1, 1}];
⇒ Show[{p2, p3}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_373_1.png)

**图 5.57** 码本向量与精确目标物体

现在我们可以使用这些代表测量数据点云的码本向量来估计未知参数 (a, b, c, R)，而不是使用原始测量数据。这个例子表明，无监督网络也可以被视为一种降维方法。

## 5.5 循环网络

### 基本理论

到目前为止，我们讨论的网络可以独立于训练中引入的顺序来学习输入-输出对。然而，有时我们需要预测序列。例如，假设我们有两个序列。一个输入序列

$x = \{1, 2, 3, 2, 1, 3\}$

和一个输出序列

$y = \{2, 3, 1, 1, 3, 2\}$;

不言而喻，标准网络无法学习这种关系，因为普通网络没有记忆，对于这样的网络，这个任务包含矛盾。例如，学习 $y_1$，$(1\rightarrow2)$ 与学习 $y_5$，$(3\rightarrow2)$ 相矛盾。为了解决这个问题，我们需要一个能够记住先前输出的网络。因此，网络需要记忆。这不是静态的，不像Hopfield网络的联想记忆。前面章节已经讨论过的Hopfield网络是循环网络的一种特殊类型，其中所有连接都是对称的，并且它不能处理序列（Freeman 1994）。最简单的循环网络是Jordan网络，见图 5.58。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_375_0.png)

这意味着网络的输出不仅取决于输入，还取决于先前的输出。因为

$$h(t) = \sigma_h (w_x x(t) + w_h y(t-1) + b_h)$$
$$y(t) = \sigma_y (w_y h(t) + b_y)$$

其中激活函数，例如

$$\sigma_{(\cdot)}(u) = \frac{1}{1+e^{-u}}$$

因此

$$y(t) = \sigma_y (w_y \sigma_h (w_x x(t) + w_h y(t-1) + b_h) + b_y) = g(x(t), y(t-1))$$

输出是一个非线性函数 (g(●))，它表示网络结构及其参数，以及实际输入 x(t) 和先前的输出。这个网络可以被推广，见图 5.59

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_376_0.png)

图 5.59 无偏置的广义循环网络

如今，对于循环过程有更复杂的模型，长短期记忆（LSTM）和门控循环单元（GRU）。让我们考虑Elman网络（图 5.60），它在反馈方面与Jordan网络略有不同，即

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_376_1.png)

图 5.60 Elman网络

在此背景下，我们可以将 $x(t)$ 视为输入，$h(t)$ 视为状态，$y(t)$ 视为输出。标准循环神经网络（RNN）中的新状态可以计算为

$h(t) = \sigma_h(w_x x(t) + w_h h(t-1) + b_h)$

RNN与LSTM和GRU之间的主要区别在于如何计算 $h(t)$。后两种技术以比RNN更复杂的方式计算新状态。这些技术极大地改进了网络的训练过程。

### 5.5.1 序列到序列

Mathematica

让我们使用RNN技术解决上面介绍的序列输入-序列输出问题，见图 5.61。输入和输出序列

```
⇒ x={{1},{2},{3},{2},{1},{3}}; y={{2},{3},{1},{1},{3},{2}};
```

我们考虑以下模型

y(t) = g(y(t-1), x(t), x(t-1))

这意味着 n_a = 1, n_b = 2 和 n_k = 0。我们的多层网络有一个包含2个节点的隐藏层，节点包含sigmoid激活函数。

这里我们使用带有神经网络应用程序的Mathematica 10，

```
⇒ <<NeuralNetworks`
⇒ Clear[model1,fitrecord];
```

训练过程可以在图 5.61 上看到。

```
⇒ {model1,fitrecord}=
    NeuralARXFit[x,y,{1,2,0},FeedForwardNet,{2},1000];//Quiet
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_377_0.png)

网络信息

```
⇒ NetInformation[model1]
```

NeuralARX模型，具有1个输入信号和1个输出信号。回归器定义为：na = 1, nb = 2, nk = 0。从回归器到输出的映射由一个前馈网络定义，该网络创建于2018-10-25 12:19。网络有3个输入和1个输出。它由1个隐藏层组成，包含2个神经元，激活函数为Sigmoid类型。

让我们使用我们的网络，

```
NetOut=NetPredict[x,y,model1]
{{3.04076},{3.},{1.},{1.},{3.},{2.}}
```

输出序列的第一个元素是错误的，因为它的计算基于未知的 u(0) 和 y(0) 值。现在让我们用LSTM模型（Rohrer 2017）来解决这个问题。更多模型在 *Mathematica* 11 中。输入和输出序列是

```
X=Partition[Flatten[x],1]
{{1},{2},{3},{2},{1},{3}}
Y=Flatten[y]
{2,3,1,1,3,2}
```

然后训练集

```
train={X -> Y}
{{{1},{2},{3},{2},{1},{3}} -> {2,3,1,1,3,2}}
```

我们使用一个带有线性输出的单LSTM层，

```
netLSTM=NetInitialize@NetChain[{LongShortTermMemoryLayer[1], LinearLayer[6]},"Input" -> {6,1},"Output" -> 6]
NetChain[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_378_0.png)

网络的图

```
NetGraph[netLSTM]
NetGraph[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_378_1.png)

训练网络

```
pLSTM=NetTrain[netLSTM,train]//Quiet
NetChain[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_378_2.png)

测试网络

### 5.5.2 时间序列预测

本问题研究的是一个航空公司乘客预测问题。给定年份和月份，任务是预测以千为单位的国际航空公司乘客数量。数据范围从1949年1月到1960年12月，共12年，包含144个观测值。该数据集可从DataMarket网页免费下载为CSV文件，文件名为"international-airline-passengers.csv"。
该示例来源于：https://machinelearningmastery.com/time-series-prediction-lstm-recurrent-neural-networks-python-keras/ (Brownlee 2016)。

## Python

加载数据并可视化，见图5.62。

```python
import pandas
import matplotlib.pyplot as plt
dataset = pandas.read_csv('M:\international-airline-passengers.csv', usecols=[1],
engine='python', skipfooter=3)
plt.plot(dataset)
plt.show()
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_379_0.png)

我们可以将问题重新表述为一个回归问题，即：给定本月的乘客数量（以千为单位），下个月的乘客数量会是多少？我们可以编写一个简单的函数，将单列数据转换为两列数据集：第一列包含本月（t）的乘客数量，第二列包含待预测的下个月（t+1）的乘客数量。在开始之前，让我们先导入所有打算使用的函数和类。这假设了一个已安装Keras深度学习库的可用SciPy环境 (Chollet 2017)。

```python
# LSTM for international airline passengers problem with
#   regression framing
import numpy
import matplotlib.pyplot as plt
from pandas import read_csv
import math
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import mean_squared_error

# convert an array of values into a dataset matrix
def create_dataset(dataset, look_back=1):
    dataX, dataY = [], []
    for i in range(len(dataset)-look_back-1):
        a = dataset[i:(i+look_back), 0]
        dataX.append(a)
        dataY.append(dataset[i + look_back, 0])
    return numpy.array(dataX), numpy.array(dataY)

# fix random seed for reproducibility
numpy.random.seed(7)

# load the dataset
dataframe = read_csv('M:\international-airline-passengers.csv',
    usecols=[1], engine='python', skipfooter=3)
dataset = dataframe.values
dataset = dataset.astype('float32')

# normalize the dataset
scaler = MinMaxScaler(feature_range=(0, 1))
dataset = scaler.fit_transform(dataset)

# split into train and test sets
train_size = int(len(dataset) * 0.67)
test_size = len(dataset) - train_size
train, test = dataset[0:train_size,:], dataset[train_size:len(dataset),:]
```

```python
# reshape into X=t and Y=t+1
look_back = 1
trainX, trainY = create_dataset(train, look_back)
testX, testY = create_dataset(test, look_back)
# reshape input to be [samples, time steps, features]
trainX = numpy.reshape(trainX, (trainX.shape[0], 1, trainX.shape[1]))
testX = numpy.reshape(testX, (testX.shape[0], 1, testX.shape[1]))

# create and fit the LSTM network
model = Sequential()
model.add(LSTM(4, input_shape=(1, look_back)))
model.add(Dense(1))
model.compile(loss='mean_squared_error', optimizer='adam')
model.fit(trainX, trainY, epochs=100, batch_size=1, verbose=0)

# make predictions
trainPredict = model.predict(trainX)
testPredict = model.predict(testX)

# invert predictions
trainPredict = scaler.inverse_transform(trainPredict)
trainY = scaler.inverse_transform([trainY])
testPredict = scaler.inverse_transform(testPredict)
testY = scaler.inverse_transform([testY])

# calculate root mean squared error
trainScore = math.sqrt(mean_squared_error(trainY[0], trainPredict[:,0]))
print('Train Score: %.2f RMSE' % (trainScore))
testScore = math.sqrt(mean_squared_error(testY[0], testPredict[:,0]))
print('Test Score: %.2f RMSE' % (testScore))

# shift train predictions for plotting
trainPredictPlot = numpy.empty_like(dataset)
trainPredictPlot[:, :] = numpy.nan
trainPredictPlot[look_back:len(trainPredict)+look_back, :] = trainPredict

# shift test predictions for plotting
testPredictPlot = numpy.empty_like(dataset)
testPredictPlot[:, :] = numpy.nan
testPredictPlot[len(trainPredict)+(look_back*2)+1:len(dataset)-1, :] = testPredict

# plot baseline and predictions
plt.plot(scaler.inverse_transform(dataset))
plt.plot(trainPredictPlot)
plt.plot(testPredictPlot)
plt.show()
```

训练集得分：22.92 RMSE

测试集得分：47.53 RMSE

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_382_0.png)

图5.63显示了在训练集上的拟合（蓝色在橙色上）以及在测试集上的预测（蓝色在绿色上）。对于*Mathematica*，输入的训练和测试数据与*Mathematica*变量相关联

```mathematica
trainY = {{118.,132.,129.,121.,135.,148.,148.,136.,119.,104.,118.,115.,
126.,141.,135.,125.,149.,170.,170.,158.,133.,114.,140.,145.,
150.,178.,163.,172.,178.,199.,199.,184.,162.,146.,166.,171.,
180.,193.,181.,183.,218.,230.,242.,209.,191.,172.,194.,196.,
196.,236.,235.,229.,243.,264.,272.,237.,211.,180.,201.,204.,
188.,235.,227.,234.,264.,302.,293.,259.,229.,203.,229.,242.,
233.,267.,269.,270.,315.,364.,347.,312.,274.,237.,278.,284.,
277.,317.,313.,318.,374.,413.,405.,355.,306.,271.}};
trainY = Flatten[%];
```

```mathematica
testY = {{301.,356.,348.,355.,422.,465.,467.,404.,347.,305.,336.,340.,
318.,362.,348.,363.,435.,491.,505.,404.,359.,310.,337.,360.,
342.,406.,396.,420.,472.,548.,559.,463.,407.,362.,405.,417.,
391.,419.,461.,472.,535.,622.,606.,508.,461.,390.}};
testY = Flatten[%];
```

## Mathematica

让我们使用内置函数。数据集的长度为

```mathematica
ntrain = Length[trainY]
```

94

```mathematica
ntest = testY // Length
```

我们平移并缩放数据集的元素，使其具有零均值和单位样本方差，

```mathematica
traintestY = Join[trainY, testY];
traintestYS = Standardize[traintestY];
trainYS = Take[traintestYS, {1, 94}];
testYS = Take[traintestYS, {95, 140}];
```

我们的RNN模型是

$y(t+1) = g(y(t), y(t-1))$

现在创建训练集

```mathematica
yout = Take[trainYS, {3, 94}];
yin1 = Take[trainYS, {2, 93}];
yin2 = Take[trainYS, {1, 92}];
dataTrain = MapThread[{#2, #3} -> #1 &, {yout, yin2, yin1}];
```

使用内置的*Predict*函数进行训练（图5.64）

```mathematica
p = Predict[dataTrain, Method -> "NeuralNetwork",
    PerformanceGoal -> "Quality", TimeGoal -> 30]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_383_0.png)

```mathematica
PredictorInformation[p]
```

## 预测器信息

| 输入时间 | 数值向量（长度：2） |
| 方法 | 神经网络 |
| 标准差 | 0.302 ±0.037 |
| 损失 | 0.0185 ±0.079 |
| 单次评估时间 | 1.89 毫秒/样本 |
| 批量评估速度 | 112. 样本/秒 |
| 预测器内存 | 2.12. MB |
| 使用的训练样本数 | 92 个样本 |
| 训练时间 | 35.5 秒 |

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_384_0.png)

```mathematica
pm = PredictorMeasurements[p, dataTrain]
```

```mathematica
PredictorMeasurementsObject[...]
```

```mathematica
pm["ComparisonPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_385_0.png)

为了可视化结果，我们需要重新缩放数据。训练好的数据

```mathematica
trainedY = MapThread[p[{#1, #2}] &, {yin2, yin1}];
```

均值和方差

```mathematica
me = Mean[traintestY]; vari = Variance[traintestY];
```

那么训练集的重新缩放后的预测值为

```mathematica
cumi = trainedY * Sqrt[vari] + me;
```

原始值

```mathematica
trainY;
```

因此训练值的RMSE为

```mathematica
Sqrt[Total[MapThread[
(#1 - #2) &, Drop[trainY, 1, 2], cumi]] / Length[cumi]]
```

23.4732

这与*Python*的值（22.92）非常接近，见上文。

让我们绘制训练集的输出值和预测值以进行可视化

```mathematica
pll = ListPlot[{yout, trainedY}, Joined -> True];
```

现在，我们检查测试集。计算预测值

```mathematica
youtT = Take[testYS, {3, 46}];
yin1T = Take[testYS, {2, 45}];
yin2T = Take[testYS, {1, 44}];
dataTest = MapThread[{#2, #3} -> #1 &, {youtT, yin2T, yin1T}];
testedY = MapThread[p[{#1, #2}] &, {yin2T, yin1T}];
Xtest = Range[93, 136];
XYtest = Transpose[{Xtest, youtT}];
XYtrainPredict = Transpose[{Xtest, testedY}];
```

可视化测试值及其预测值

```mathematica
p22 = ListPlot[
    {XYtest, XYtrainPredict}, Joined -> True, PlotStyle -> {Blue, Red}];
```

图5.65显示了结果，

```mathematica
Show[{p11, p22}, PlotRange -> All, Frame -> True, Axes -> None]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_386_0.png)

### 5.5.3 一个简单的光学字符识别

光学字符识别问题接收一个包含字符序列的图像，并返回字符列表。一种简单的方法是预处理图像以生成仅包含单个字符的图像，然后进行分类。这是一种脆弱的方法，在诸如连笔手写体等字符连在一起的领域完全失效。

## Mathematica

首先，生成训练和测试数据，这些数据由单词图像和相应的单词字符串组成：

## 5.5 循环网络

```
⇒ imgMap =
<| " " → , "a" → a, "b" → b, "c" → c, "d" → d,
"e" → e, "f" → f, "g" → g, "h" → h, "i" → i, "j" → j,
"k" → k, "l" → l, "m" → m, "n" → n, "o" → o, "p" → p,
"q" → q, "r" → r, "s" → s, "t" → t, "u" → u, "v" → v,
"w" → w, "x" → x, "y" → y, "z" → z |>;
```

例如，第二个元素

```
⇒imgMap[[2]]
⇐ a
```

它是一张图片（图 5.66），

```
⇒ Head[%]
⇐ Image
```

其尺寸为 15×9

```
⇒ ImageData[imgMap[[2]]]//Dimensions
⇐ {15, 9}
```

像素值为

```
⇒ ImageData[imgMap[[2]]]//MatrixForm
⇐ 
(1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000)
1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000
1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000
1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000
1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000
1.000, 0.890, 0.498, 0.000, 0.000, 0.420, 0.929, 1.000, 1.000
1.000, 0.443, 0.274, 0.808, 0.765, 0.094, 0.463, 1.000, 1.000
1.000, 1.000, 1.000, 0.957, 0.863, 0.420, 0.216, 0.984, 1.000
1.000, 0.839, 0.120, 0.000, 0.298, 0.074, 0.216, 0.984, 1.000
0.972, 0.120, 0.498, 0.992, 1.000, 0.659, 0.172, 0.984, 1.000
0.964, 0.120, 0.533, 0.984, 0.812, 0.094, 0.216, 0.984, 1.000
1.000, 0.678, 0.000, 0.000, 0.047, 0.572, 0.216, 0.984, 1.000
1.000, 1.000, 0.976, 0.933, 0.996, 1.000, 1.000, 1.000, 1.000
1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000
(1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000)
```

```
⇒ MatrixPlot[%]
```

现在，我们从包含超过 4 万个单词的英语词汇表中，随机生成最大长度为七个字符的单词，

```
Length[WordList[]]
40127
maxLen=7;
wordList=ToLowerCase[Select[WordList[],
    StringLength[#]<=maxLen&&LetterQ[#]&]];
SeedRandom[1234];
wordList=RandomSample[StringPadRight[wordList,maxLen]];
dataset=Dataset@Map[<|"Input" -> ImageAssemble[Lookup[imgMap,
    Characters[#]]],"Output" -> StringTrim[#]|>&,wordList];
```

生成的输入-输出数据集的元素数量，

```
Length[dataset]
16022
```

其外观如下

```
Short[dataset]
```

| 输入 | 输出 |
|---|---|
| tool | tool |
| gingery | gingery |
| its | Its |
| beacon | beacon |
| ghee | ghee |
| source | source |
| fathead | fathead |
| bollix | bollix |
| belated | belated |
| edge | edge |
| rancher | rancher |
| paltry | paltry |
| viper | viper |
| backlog | backlog |
| hit | hit |
| atrial | atrial |
| catboat | catboat |
| algebra | algebra |
| siphon | siphon |
| garden | garden |

输入是图像，输出是字符串。输入图像的尺寸为 15×(7×9) = 15×63（见图 5.67）

```
⇒ ImageData[dataset[[1]][[1]]]//MatrixPlot
```

图 5.67 作为图像的输入字符串

```
⇒ dataset[[1]][[2]]//Head
⇐ String
```

我们定义一个网络，它接收一张图像，然后让我们将宽度维度视为序列维度。对于该网络，输入图像将使用以下编码器进行编码

```
enc=NetEncoder[{"Image",{63,15},"Grayscale"}]
```

| 类型 | 图像 |
|---|---|
| 图像尺寸 | {63,15} |
| 色彩空间 | 灰度 |
| 颜色通道 | 1 |
| 平均图像 | 无 |
| 方差图像 | 无 |
| 输出 | 3-张量{尺寸: 1x15x63} |

这将把输入图像编码为尺寸如下的张量

```
enc[dataset[[1]][[1]]]//Dimensions
{1,15,63}
```

定义一个网络，它接收一张图像，然后将宽度维度视为序列维度。该网络在宽度维度上产生一个概率向量序列。长度为字符集（包括空白符）的概率向量将提供一个字符序列。例如，让我们定义以下解码器

```
dec=NetDecoder[{"CTCBeamSearch",{"a","b","c"}}]
```

| 类型 | CTCBeamSearch |
|---|---|
| 标签 | {a, b, c} |
| 束宽 | 100 |

将解码器应用于概率向量序列：

```
dec[{{0.2,0.4,0.3,0.1},{0.5,0.3,0.1,0.1}}]
{b,a}
```

结果是最可能的字符序列。概率较低的序列也可以获得——前四个。值越低，概率越高。

```
dec[{{0.2,0.4,0.3,0.1},{0.5,0.3,0.1,0.1}},
  {"TopNegativeLogLikelihoods",4}]
{{b,a} -> 1.60944,{b} -> 1.66073,{a} -> 1.77196,{c,a} -> 1.89712}
```

在我们的例子中，所有字符都被考虑，

```
chars=CharacterRange["a","z"]
{a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z}
Length[chars]
26
```

解码器为

```
decoder=NetDecoder[{"CTCBeamSearch",chars,"BeamSize" -> 50}]
```

| 类型 | CTCBeamSearch |
|---|---|
| 标签 | {a,b,c,d,<<18>>,w,x,y,z} |
| 束宽 | 50 |

现在我们可以定义我们的网络，其中包含 `GatedRecurrentLayer`，表明这是一个循环类型的网络，

```
ocrNet=NetChain[{ConvolutionLayer[20,3],BatchNormalizationLayer[],
    Ramp,PoolingLayer[2],ConvolutionLayer[15,3],
    BatchNormalizationLayer[],Ramp,PoolingLayer[2],FlattenLayer[1],
    TransposeLayer[],GatedRecurrentLayer[19],GatedRecurrentLayer[19],
    NetMapOperator[LinearLayer[Length[chars]+1]],SoftmaxLayer[]},
    "Input" -> NetEncoder[{"Image",{63,15},"Grayscale"}],
    "Output" -> decoder]
```

为了评估网络的输入如何拟合所需的输出，我们定义一个损失函数。

```
loss=CTCLossLayer["Target" -> NetEncoder[{"Characters",chars}]]
```

将数据集分为测试集和训练集。

```
{testData,trainData}=
    TakeDrop[dataset,Ceiling[Length[dataset]/10]];
Length[trainData]
14419
Length[testData]
1603
trainNet=NetTrain[ocrNet,trainData,LossFunction -> loss,
    MaxTrainingRounds -> 20,ValidationSet -> testData]
```

在来自测试集的图像（见上文）上评估训练好的网络，输入为

```
testIms=Normal@testData[1;;10,"Input"]
{"tool", "gingery", "its", "beacon", "ghee", "source", "fathead", "bollix", "belated", "edge"}
trainNet[testIms]
```

```
← {{t,o,l},{g,i,n,g,e,r,y},{i,t,s},{b,e,a,c,o,n},
    {g,h,e},{s,o,u,r,c,e},{f,a,t,h,e,a,d},
    {b,o,l,i,x},{b,e,l,a,t,e,d},{e,d,g,e}}
```

获取一张图像的前 5 个解码结果，以及每个解码结果的负对数似然值

```
⇒ trainNet[somber,
    {"TopNegativeLogLikelihoods", 5}]
← {{s,o,m,b,e,r} → 0.00501868,{s,o,m,u,b,e,r} → 8.53219,
    {u,o,m,b,e,r} → 8.6011,{s,o,m,b,h,e,r} → 8.76271,
    {w,o,m,b,e,r} → 8.92553}
```

或

```
⇒ dataset[[18]][[1]]
← algebra
⇒ trainNet[dataset[[18]][[1]], {"TopNegativeLogLikelihoods", 5}]
← {{a,l,g,e,b,r,a} → 0.00695273,{l,g,e,b,r,a} → 7.21149,
    {t,l,g,e,b,r,a} → 8.16581,{a,l,c,e,b,r,a} → 8.59214,
    {l,g,e,b,r,a} → 7.21149}
```

我们可以将此示例扩展用于车牌识别！

## 5.6 深度神经网络

### 基本理论

具有更多隐藏层的深度神经网络（DNN）性能较差，因为与传统的浅层网络相比，它们更可能代表过拟合和较弱的学习性能。这里我们讨论一些提高 DNN 性能的新技术（Banerjee 2018）。

### 5.6.1 Dropout

最具代表性的解决方案是 dropout，它只训练随机选择的部分节点，而不是整个网络。它非常有效，同时实现起来并不复杂。下面的图 5.68 解释了 dropout 的概念。以一定的百分比随机选择一些节点，并将其输出设置为零以使这些节点失活。

下次训练

图 5.68 Dropout 是随机选择一些节点，并将其输出设置为零以使这些节点失活

在 *Mathematica* 中的技术实现，

```
⇒ drop=DropoutLayer[0.65,"Input" → NetEncoder["Image"],
    "Output" → NetDecoder["Image"]]
```

该层通过随机且独立地将每个像素的各个颜色分量置零来作用于图像 3-张量（图 5.69）：

```
⇒ drop[![RGB Image](image4.png),NetEvaluationMode→"Train"]
```

### 5.6.2 ReLU

在此上下文中，梯度在概念上可被视为类似于反向传播算法中的增量。在使用反向传播算法的训练过程中，梯度消失现象发生在输出误差更可能无法到达更远的节点时。反向传播算法通过将输出误差反向传播到隐藏层来训练神经网络。然而，由于误差几乎无法到达第一个隐藏层，权重无法得到调整。因此，靠近输入层的隐藏层无法得到充分训练。如果隐藏层无法被训练，那么增加它们就没有意义，参见图5.70。

解决梯度消失问题的代表性方案是使用*修正线性单元*（ReLU）函数作为激活函数。已知它比sigmoid函数能更好地传递误差。ReLU函数定义为 $f(x) = \max(x, 0)$。在*Mathematica*中有一个内置函数，参见图5.71，

```
Plot[Ramp[x], {x, -2, 2}]
```

ReLU(x) 与 UnitStep(x) 函数相关，即

```
⇒ Simplify[Ramp[x]-x UnitStep[x]]
⇐ 0
```

### 5.6.3 Softmax 层

在分类情况下，网络*Softmax层*产生的概率向量被转换为实际类别，

$$v = \begin{bmatrix} 2 \\ 1 \\ 0.1 \end{bmatrix} \Rightarrow \varphi(v) = \begin{bmatrix} \frac{e^2}{e^2+e^1+e^{0.1}} \\ \frac{e^1}{e^2+e^1+e^{0.1}} \\ \frac{e^{0.1}}{e^2+e^1+e^{0.1}} \end{bmatrix} = \begin{bmatrix} 0.6590 \\ 0.2424 \\ 0.0986 \end{bmatrix}$$

# Mathematica

```
⇒ softmax=SoftmaxLayer["Input" → {3}]
⇐ SoftmaxLayer[...]
⇒ softmax[{2,1,0.1}]
⇐ {0.659001, 0.242433, 0.0985659}
```

### 5.6.4 交叉熵损失

让我们考虑一个新的损失函数 $H(y, d)$，称为*交叉熵函数*。从技术上讲，我们可以用以下方式计算这个函数，
$$H(y, d) = -d \operatorname{Log}(y) - (1-d) \operatorname{Log}(1-y)$$

图5.72显示了这个函数，其中 $d$ 是样本输出，而 $y$ 是介于0和1之间的网络输出。这就是为什么这个目标损失函数常与Softmax层配合使用。

```
Plot[{-Log[y], -Log[1-y]}, {y, 0, 1}, Frame -> True, FrameLabel -> {"y"}, PlotLegends -> {"d = 1 -> -Log(y)", "d = 0 -> -Log(1-y)"}]
```

如果网络有 $M$ 个输出节点，
$$H = \sum_{i=1}^{M} (-d_i \ln(y_i) - (1-d_i) \ln(1-d_i))$$

# Mathematica

```
loss = CrossEntropyLossLayer["Probabilities"]
loss[<|"Input" -> {0.2, 0.7}, "Target" -> {0.3, 0.8}|>]
loss = MeanSquaredLossLayer["Input" -> {2}]
```

```
=> loss[<|"Input" -> {0.2, 0.7}, "Target" -> {0.3, 0.8}|>]
<= 0.01
```

交叉熵损失函数比均方根误差（RMSE）对误差更敏感，主要用于分类任务。

### 5.6.5 随机梯度下降

反向传播技术使用梯度方法为每个训练样本修改网络的权重，

$$w_{i+1} = w_i - \left( \frac{dR(w)}{dw} \right)_{w=w_i} \quad \xi = w_i + \Delta w_i$$

其中 $R$ 是误差函数。该算法遍历训练集，但不是顺序遍历，而是随机选取实际样本。我们称之为*随机学习*。另一种技术是，当算法遍历训练集时，它对每个训练样本执行上述更新。然而，样本在每次遍历时可以随机打乱。这被称为*随机梯度方法*（SGD）。在这两种情况下，每个样本都会计算误差并立即更新权重。

### 5.6.6 批处理

遍历训练集中所有样本一次称为一个周期（epoch）。在*批处理方法*中，每次权重更新是根据所有训练数据的误差计算的，并使用权重更新的平均值来调整权重。这种方法使用所有训练数据，并且*在一个周期内只更新一次*。一个周期后第 $i$ 个权重的更新为

$$w_{i+1} = w_i + \frac{1}{N} \sum_{j=1}^{N} (\Delta w_i)_j$$

ADAM方法（*自适应矩估计*）是SGD方法+*动量*技术的改进版本。在这个优化算法中，使用了*梯度*和*梯度二阶矩*的运行平均值。

### 5.6.7 小批量

小批量方法是SGD和批处理方法的结合。它选择训练数据集的一部分，并使用批处理方法进行训练。因此，它计算所选数据的权重更新，并使用平均权重更新来训练神经网络。例如，如果从100个训练数据点中任意选择20个数据点，则对这20个数据点应用批处理方法。在这种情况下，总共执行五次权重调整来完成所有数据点的训练过程（一个周期）（5 = 100/20）。

小批量方法在选择适当数量的数据点时，兼具两种方法的优点：来自SGD的速度和来自批处理的稳定性。因此，它经常用于处理大量数据的深度学习中。

### 5.6.8 GPU

1) 神经网络中计算密集的部分由多个矩阵乘法组成，这些乘法可以并行计算，

CPU核心一次串行处理一个任务，因此通常受限于核心数量（最多12个）进行同时处理，而GPU则可以有数千个核心。

2) CPU的设计比GPU更通用，而GPU的架构更简单，基本上只使用浮点表示来处理少数几种算法。

### 5.6.9 双螺旋分类

让我们使用深度神经网络（Hu and Yuan 2016）来解决双螺旋分类问题。

```
⇒ spirals=Import["M:\spiral.dat"];
⇒ n=Length[spirals]
⇐ 194
```

## 5.6 深度神经网络

```
⇒ s1={};s2={};
⇒ Do[If[spirals[[i,3]]==0,AppendTo[s1,{spirals[[i,1]],
    spirals[[i,2]]}],AppendTo[s2,{spirals[[i,1]],
    spirals[[i,2]]}]],{i,1,n}]
```

双螺旋的可视化，参见图5.73

```
⇒ S1=ListPlot[s1,PlotStyle → {RGBColor[1,0,0],
    PointSize[0.02]},AspectRatio → 1];
⇒ S2=ListPlot[s2,PlotStyle → {RGBColor[0,0,1],
    PointSize[0.015]},AspectRatio → 1];
⇒ pspiral=Show[{S1,S2},PlotRange → All]
```

# Mathematica

训练集的元素是坐标作为输入，标签（0或1）作为输出值，

```
⇒ S1=Map[# → {0}&,s1];S2=Map[# → {1}&,s2];
⇒ trainingdata=Join[S1,S2];
```

网络，

```
⇒ net=NetChain[{16,Ramp,16,Ramp,16,Ramp,16,
    ElementwiseLayer[1+Tanh[#]&],1},"Input" → {2},"Output" → {1}]
```

```
NetChain[
  Input vector(size: 2)
  1 LinearLayer vector(size: 16)
  2 Ramp vector(size: 16)
  3 LinearLayer vector(size: 16)
  4 Ramp vector(size: 16)
  5 LinearLayer vector(size: 16)
  6 Ramp vector(size: 16)
  7 LinearLayer vector(size: 16)
  8 1+Tanh[x] vector(size: 16)
  9 LinearLayer vector(size: 1)
  Output vector(size: 1)
]
```

```
net=NetChain[{16,Ramp,16,Ramp,16,Ramp,16,
  ElementwiseLayer[1+Tanh[#]&],1},"Input" -> {2},"Output" -> {1}]
```

```
NetGraph[net]
```

```
net=NetInitialize[net];
```

我们使用RMSProp方法训练网络，这是一种使用从梯度幅度的指数平滑平均值导出的自适应学习率的随机梯度下降，

```
trained=NetTrain[net,trainingdata,BatchSize -> 32,
  MaxTrainingRounds -> 2000,Method -> "RMSProp",
  TargetDevice -> "GPU"];
```

```
trained[s1]
{{0.00577259},{0.00549066},{0.00632614},{0.00683176},{0.00553894},
 {0.0056929},{0.00560635},{0.00548553},{0.0054264},{0.00556308},
 {0.00656038},{0.00603347},{0.00658998},{0.00693081},{0.00613347},
 M
 {0.0036745},{0.00316484},{0.00299972},{0.00296793},{0.00299105},
 {0.0031051},{0.00339055},{0.00375449},{0.00428277},{0.0051856}}
```

```
trained[s2]
{{1.01079},{1.00865},{1.00976},{1.01042},{1.00991},{1.01131},
 {1.00825},{1.00825},{1.00989},{1.00782},{1.00986},{1.01162},
 {1.0114},{1.01157},{1.0099},{1.00786},{1.01065},{1.00889},
 M
 {1.01245},{1.01273},{1.01338},{1.01434},{1.01556},{1.01702},
 {1.01867},{1.0187},{1.01828},{1.01813},{1.01826},{1.01874}}
```

两个类别的边界点，参见图5.74。

```
Show[{pspiral,Quiet[ContourPlot[trained[{x,y}]=={0.5},
  {x,-1.01,1.01},{y,-1.01,1.01},ContourStyle -> {Thin,Green}]]}]
```

## Python

导出 *Python* 数据

```
⇒ Export["M:\spiralom.csv",spirals];
```

此处我们使用 Keras 包 (Sharma 2017)

```
import numpy as np
import pandas as pd
np.random.seed(4375689)
```

```
from keras.models import Sequential
from keras.layers import Dense
from keras.optimizers import RMSprop
```

加载数据

```
train_data = pd.read_csv('M:\spiralom.csv').values
train_X = train_data[:,0:2]
train_y = train_data[:,2]
```

我们的网络结构

```
model = Sequential()
model.add(Dense(16, activation='relu', input_shape=(2,)))
model.add(Dense(16, activation='relu'))
model.add(Dense(16, activation='relu'))
model.add(Dense(16, activation='relu'))
model.add(Dense(1, activation='sigmoid'))
```

```
model.compile(loss='binary_crossentropy',optimizer=RMSprop(),
              metrics=['accuracy'])
```

## 训练网络

```
history = model.fit(train_X, train_y, batch_size=32,
    epochs=2000, verbose=0)
```

```
half_whascore = model.evaluate(train_X, train_y, verbose=0)
```

```
score
```

⇐ {0.086479,1.}

```
u=model.predict(train_X)
u
```

⇐ {2.0923×10⁻⁶,0.999854,0.000068496,0.993133,0.0000125849,
    0.995349,3.65539×10⁻⁶,0.996501,3.36894×10⁻⁶,0.999897,3.90718×10⁻⁶,
    0.999797,0.00007199,0.99995,0.00268287,1.,0.000811408,0.999999,
    :
    0.995914,3.40173×10⁻¹¹,0.998619,1.22405×10⁻¹²,0.999704,2.72944×10⁻¹²,
    0.999982,5.83677×10⁻¹¹,0.999997,4.11347×10⁻⁷,0.995909,0.000571957}

```
⇒ z=Flatten[Round[%]]
```

⇒ {0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1,0

## 5.7 卷积神经网络

### 基本理论

卷积神经网络（CNN）是一种相对较新的机器学习技术，它将传统的浅层神经网络与计算机视觉映射方法（作为特征提取）相结合。

### 5.7.1 计算机视觉中的问题

计算机视觉的基本问题：图像的通用识别，包括分类（监督学习）和聚类（无监督学习），以及单张图像中的目标识别与定位（图 5.75、5.76 和 5.77）。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_403_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_403_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_403_2.png)

图 5.77 图像中的目标定位与识别。图片中有什么物体？它们在哪里？

我们如何通过神经网络来解决这些问题？

### 5.7.2 通过自编码器进行特征提取

如何在网络中表示输入图像？我们在第一章已经了解了降维方法的细节。如前所述，自编码器神经网络是一种无监督学习算法，它应用反向传播，并将目标值设置为等于输入值，参见图 5.78。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_404_0.png)

图 5.78 自编码器训练原理

当网络在输入层和输出层之间表示恒等函数时（$x_i \rightarrow (x'_i)$），*隐藏层*表示输入的降维特征，参见图 5.79。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_404_1.png)

图 5.79 自编码器的应用

让我们考虑以下两组图像（图 5.80 和 5.81）：

```
persons=Map[ImageResize[#,{28,28}]&,
{
  [Image Grid 1]
}];
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_405_0.png)

```
flowers=
{
  [Image Grid 2]
}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_405_1.png)

```
mixed=Join[persons,flowers];
```

我们尝试用一个二维数值向量来表征图像的特征，这意味着自编码器网络的隐藏层中有两个节点。我们使用内置函数

```
reduced = DimensionReduce[mixed, 2, Method -> "AutoEncoder"];
```

让我们可视化降维后的数据集，参见图 5.82。

```
ListPlot[MapThread[Labeled[#1, #2] &, {reduced, mixed}],
  PlotStyle -> PointSize[0.001]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_406_0.png)

图 5.82 由降维向量表示的图像聚类

为了使两个聚类更容易分离，我们采用极坐标系，

```
reducedPolar=
Map[ArcTan[#[[1]]/\sqrt{#[[1]]^2+#[[2]]^2}],\sqrt{#[[1]]^2+#[[2]]^2}]&, reduced];
```

图 5.83 显示了变换后的图像聚类

```
Show[{ListPolarPlot[MapThread[Labeled[
#1, #2] &, {reducedPolar, mixed}],PlotStyle -> PointSize[0.001],
AspectRatio -> 0.7],Plot[2.2x-20,{x,0,17},
PlotStyle -> {Red,Thick}]},PlotRange -> {-17,17}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_407_0.png)

图 5.83 转换到极坐标系的图像聚类

现在几乎可以进行线性分离了！然而，两个聚类中都有一些图像被错误地聚类了。
还有另一种方法来表征数字图像的特征。

### 5.7.3 感受野

一方面，*Hubel* 和 *Wiesel* 在 20 世纪 50 年代和 60 年代的研究表明，猫和猴子的视觉皮层包含神经元，这些神经元单独对视觉场的小区域（称为感受野）做出反应，其大小和位置在皮层上系统性地变化，形成视觉空间的完整映射，参见图 5.84。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_408_0.png)

图 5.84 感受野示意图

另一方面，在计算机视觉中，传统上特征提取是基于像素表示的。然而，计算机很难理解原始感觉输入数据的含义，例如这张表示为像素值集合的图像。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_408_1.png)

图 5.85 图像结构不同层级的特征表示（不同层级的物体类型）

这两个事实促使了在深度学习中应用复杂映射来表示数字图像的特征。

卷积神经网络通过将所需的复杂映射分解为一系列嵌套的简单映射来解决此任务（图 5.85）。

### 5.7.4 图像卷积

在图像分析和图像处理中，有许多操作用于检测数字图像的不同特征。其中之一是卷积操作，可以使用不同类型的滤波器来执行。

卷积通过使用输入数据的小方块来学习图像特征，从而保留像素之间的空间关系。我们不会在此深入探讨卷积的数学细节，但会尝试理解它如何在图像上工作。

我们知道，每张图像都可以看作是一个像素值矩阵。考虑一个 5×5 的图像，其像素值仅为 0 和 1（注意，对于灰度图像，像素值范围是 0 到 255，下面的绿色矩阵是一个特殊情况，其中像素值仅为 0 和 1），参见图 5.86。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_409_0.png)

图 5.86 二值图像矩阵

同时，考虑另一个 3×3 矩阵（图 5.87）：

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_409_1.png)

图 5.87 卷积滤波器（核矩阵）

然后，5×5 图像和 3×3 矩阵的卷积可以如图 5.88 所示进行计算。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_410_0.png)

图 5.88 卷积过程示意图。考虑图像和卷积滤波器对应元素的乘积和求和，即
4 = 1×1 + 1×0 + 1×1 +
0×0 + 1×1 + 1×0 +
0×1 + 0×0 + 1×1
3 = 1×1 + 1×0 + 0×1 +
1×0 + 1×1 + 1×0 +
0×1 + 1×0 + 1×1

让我们考虑一个使用不同滤波器进行卷积的例子。滤波器的核矩阵为：*边缘检测*：M1 和 *锐化*

```
⇒ M1= \begin{pmatrix} 0 & 1 & 0 \ 1 & -4 & 1 \ 0 & 1 & 0 \end{pmatrix} ; M2= \begin{pmatrix} 0 & -1 & 0 \ -1 & 5 & -1 \ 0 & -1 & 0 \end{pmatrix} ;
```

```
⇒ imB=Import["L:\BudapestCNN.jpg"]
```

参见图 5.89

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_410_1.png)

图 5.89 原始图像

```
⇒ ImageData[imB]//Dimensions
⇐ {267, 474, 3}
```

让我们使用不同的核。
边缘检测（图 5.90），

```
⇒ im1=ImageConvolve[imB,M1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_411_0.png)

图 5.90 检测到的边缘

锐化（图 5.91），

```
⇒ im2=ImageConvolve[imB,M2]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_411_1.png)

图 5.91 锐化后的图像

模糊（图 5.92），

```
⇒ im3=Blur[imB,5]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_411_2.png)

图 5.92 模糊后的图像

```
⇒ Map[(ImageData[#]//Dimensions)&,{im1,im2,im3}]
⇐ {{267,474,3},{267,474,3},{267,474,3}}
```

卷积操作的结果，输出矩阵被称为*卷积特征*或*特征图*。

备注

在训练 CNN 时，核矩阵的元素也是参数，应该像网络的权重一样进行计算。

### 5.7.5 空间池化

另一种映射操作是*空间池化*（也称为*子采样*或*下采样*）。此操作降低了每个特征图的维度，但保留了最重要的信息。空间池化可以是不同类型：最大池化、平均池化、求和池化等。

在*最大池化*（最常用）中，我们定义一个空间邻域（例如，一个 2×2 的窗口），并从该窗口内的修正特征图中取出最大的元素。

我们也可以不取最大元素，而是取该窗口中所有元素的平均值（平均池化）或总和。在实践中，最大池化已被证明效果更好。

图 5.93 下面显示了使用 2×2 窗口对*修正特征*图（在卷积 + ReLU 操作后获得）进行最大池化操作的示例。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_412_0.png)

让我们考虑以下图像矩阵：

```
M = \begin{bmatrix} 1 & 1 & 2 & 4 \ 5 & 6 & 7 & 8 \ 3 & 2 & 1 & 0 \ 1 & 2 & 3 & 4 \end{bmatrix}
```

在 *Mathematica* 中通过 *PoolingLayer* 应用池化，

## 5.7 卷积神经网络

```
⇒ pool=PoolingLayer[{2,2},2,"Input" → {1,4,4}]
⇐ PoolingLayer[...]
```

池化后的结果图像矩阵

```
⇒ Flatten[pool[M],1]//MatrixForm
⇐ (6. 8. \n 3. 4.)
```

让我们将此池化操作应用于原始的布达佩斯图像，图 5.89。其原始尺寸为

```
⇒ ImageData[imB]//Dimensions
⇐ {267,474,3}
⇒ pool=PoolingLayer[2,2,"Input" → NetEncoder["Image"],
"Output" → NetDecoder["Image"],"Function" → Max]
⇐ PoolingLayer[...]
```

结果如图 5.94 所示。

```
⇒ imRP=pool[imB]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_413_0.png)

图 5.94 最大池化的结果

缩小后的图像尺寸为

```
⇒ ImageData[imRP]//Dimensions
⇐ {64,64,3}
```

### 5.7.6 通过 CNN 进行特征提取

上述概念被整合到卷积神经网络中，而传统网络基本上将分类与特征提取分开进行，特征提取例如通过基于像素、傅里叶以及小波变换来实现，见图 5.95。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_414_0.png)

卷积层生成称为特征图的新图像。特征图突出了原始图像的独特特征，见图 5.96。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_414_1.png)

下面的图 5.97 展示了特征映射的序列以及全连接分类层（FC）的特征向量。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_415_0.png)

图 5.98 展示了 CNN 的详细结构，

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_415_1.png)

### 5.7.7 图像分类

让我们看一个 CNN 分类的例子。我们假设有三个簇：球、人和花，见图 5.99、5.100 和 5.101。

```
⇒ Clear[persons,flowers,balls];
```

让我们为这些簇的元素打上标签，

```
⇒ balls=Map[ImageResize[#,{32,32}] → ball &,
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_415_2.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_416_0.png)

图 5.99 球的簇

```
⇒ persons=Map[ImageResize[#,{32,32}] → person &,
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_416_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_416_2.png)

图 5.100 人的簇

```
⇒ flowers=Map[ImageResize[#,{32,32}] → flower &,
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_416_3.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_417_0.png)

训练集为

```
⇒ trainingData=Join[flowers,persons,balls];
⇒ classes = Union@Values[trainingData]
⇐ {ball,flower,person}
```

我们采用一个简单的 CNN

```
⇒
lenet = NetChain[
{
ConvolutionLayer[20,3], (*第一次卷积 ⇒ 20 个特征图像*)
ElementwiseLayer[Ramp], (*激活函数 (ReLU) ⇒ 非线性，稀疏性*)
PoolingLayer[2,2], (*最大池化 ⇒ 下采样*)
ConvolutionLayer[30,3], (*第二次卷积 ⇒ 50 个特征图像*)
ElementwiseLayer[Ramp], (*激活函数 (ReLU) ⇒ 非线性，稀疏性*)
PoolingLayer[2,2], (*最大池化 ⇒ 下采样*)
FlattenLayer[], (*展平 ⇒ 图像转为向量*)
DotPlusLayer[400], (*第一个全连接层 ⇒ 从图像特征得到特征向量*)
ElementwiseLayer[Ramp], (*激活函数 (ReLU) ⇒ 非线性，稀疏性*)
DotPlusLayer[3], (*第二个全连接层 ⇒ 类别预测*)
SoftmaxLayer[] (*归一化*)
},
"Input"->NetEncoder[{"Image",{32,32}}], (*编码器 ⇒ 图像转为张量*)
"Output"->NetDecoder[{"Class",classes}] (*解码器 ⇒ 张量转为类别*)
]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_418_0.png)

让我们训练网络，

```
⇒ lenet=NetInitialize[lenet];
⇒ classifier = NetTrain[lenet, trainingData,MaxTrainingRounds → 200]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_418_1.png)

测试集为（图 5.102），

```
⇒ testDataBalls = Map[ImageResize[#, {32, 32}] &,
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_418_2.png)

```
⇒ testDataPersons = Map[ImageResize[#, {32, 32}] &,
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_418_3.png)

```
⇒ testDataFlowers = Map[ImageResize[#, {32, 32}] &,
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_418_4.png)

```
⇒ testData=Join[testDataPersons,testDataFlowers,testDataBalls]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_418_5.png)

图 5.102 包含所有三个不同类别对象的测试集

让我们使用 CNN 分类器，

```
⇒ classifier[testData]
```

```
← {person,person,person,person,person,person,person,flower,flower,
    flower,flower,flower,ball,person,person,ball,ball,ball}
```

我们可以看到 *SoftMax* 层的详细输出，即

```
⇒ probabilities[i_Image] := Dataset[MapAt[Style[#, Bold, Red] &,
    #, Position[#, Max[#]]] &[classifier[i, "Probabilities"]]]
```

例如

```
⇒ probabilities[![img](image_url)]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_419_0.png)

| ball | 0.000014616 |
| flower | 0.0000032324 |
| person | **0.999982** |

让我们为测试簇创建一个 *分类器函数*（图 5.103），

```
⇒ TestDataL = {
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_419_1.png)

图 5.103 三组的测试集

```
⇒ cm = ClassifierMeasurements[classifier, testDataL]
```

```
⇐ ClassifierMeasurementsObject[![img](image_url)]
```

CNN 在测试簇上的总体准确率为，

```
⇒ cm["Accuracy"]
⇐ 0.777778
```

也可以提供特殊统计数据，

```
Dataset[
    Transpose@AssociationThread[{"Precision","Recall","FScore"},
        cm[{"Precision","Recall","FScore"}]/.
        {x_/;x>.75 :> Style[x,Darker@Green],
         x_/;x<.5 :> Style[x,Darker@Red]}]]
```

| | Precision | Recall | FScore |
|---|---|---|---|
| ball | 1. | 0.666667 | 0.8 |
| flower | 1. | 0.666667 | 0.8 |
| person | 0.6 | 1. | 0.75 |

混淆矩阵以图形方式探讨分类结果（图 5.104）。

```
cm["ConfusionMatrixPlot"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_420_0.png)

图 5.104 测试集分类结果的混淆矩阵

### 5.7.8 图像聚类

正如我们所学，聚类是一种无监督技术。现在我们考虑它的一个特殊情况。我们有一个簇和一个未包含在其中的元素。让我们找到簇中与这个被排除图像“最接近”的元素。让我们考虑狗图像的数据集（图 5.105），

```
dataset=
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_421_0.png)

图 5.105 用于聚类的狗图像

让我们为这个数据集训练一个降维函数。现在我们使用 10 个元素的数值向量，

```
⇒ dr=DimensionReduction[dataset,10]
← DimensionReducerFunction[...]
```

我们在这个降维空间中生成一个函数，该函数可以找到与原始数据集中某个元素最接近的元素，

```
⇒ nf=Nearest[dr[dataset] → Automatic]
← NearestFunction[...]
```

使用此函数，显示数据集中最近图像的函数：

```
⇒ nearestdog=dataset[[First@nf[dr[#]]]]&;
```

在不在数据集中的图像上使用此函数（图 5.106）：

```
⇒ nearestdog[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_421_1.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_421_2.png)

```
⇒ nearestdog[...]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_421_3.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_421_4.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_422_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_422_1.png)

图 5.106 狗的图像以及 *Nearest* 函数提供的最近图像

### 5.7.9 目标定位与识别

目标检测问题可以作为分类问题或回归问题来处理。作为分类问题，图像被分成小块，每个小块将通过分类器以确定该块中是否存在目标。然后，将边界框分配到被分类为高概率存在目标的块周围。
在回归方法中，整个图像将通过卷积神经网络，直接为图像中的目标生成一个或多个边界框。
这里我们介绍一个使用 *You Only Look Once* (YOLO) 方法的微型版本（Redmon 2017）的目标检测器。

Hyperlink["https://arxiv.org/pdf/1506.02640.pdf"]
https://arxiv.org/pdf/1506.02640.pdf

微型 YOLO v1 由 9 个卷积层和 3 个全连接层组成。每个卷积层包含卷积、*leaky ReLU* 和最大池化操作。前 9 个卷积层可以理解为特征提取器，而后三个全连接层可以视为预测边界框的“回归头”。
*Mathematica* 中没有原生的 leaky ReLU 层，但可以使用 *ElementwiseLayer* 轻松构建。

```
leayReLU[alpha_]:=ElementwiseLayer[Ramp[#]-alpha*Ramp[-#]&]
```

有了这个，YOLO 网络可以构建为

```
YOLO=NetInitialize@NetChain[{ElementwiseLayer[2.*#-1.6],
    ConvolutionLayer[16,3,"PaddingSize" -> 1],leayReLU[0.1],
    PoolingLayer[2,"Stride" -> 2],ConvolutionLayer[32,3,
    "PaddingSize" -> 1],leayReLU[0.1],PoolingLayer[2,"Stride" -> 2],
    ConvolutionLayer[64,3,"PaddingSize" -> 1],leayReLU[0.1],
```

## 5.7 卷积神经网络

```
PoolingLayer[2, "Stride" -> 2], ConvolutionLayer[128, 3,
"PaddingSize" -> 1], LeakyReLU[0.1], PoolingLayer[2, "Stride" -> 2],
ConvolutionLayer[256, 3, "PaddingSize" -> 1], LeakyReLU[0.1],
PoolingLayer[2, "Stride" -> 2], ConvolutionLayer[512, 3,
"PaddingSize" -> 1], LeakyReLU[0.1], PoolingLayer[2, "Stride" -> 2],
ConvolutionLayer[1024, 3, "PaddingSize" -> 1], LeakyReLU[0.1],
ConvolutionLayer[1024, 3, "PaddingSize" -> 1], LeakyReLU[0.1],
ConvolutionLayer[1024, 3, "PaddingSize" -> 1], LeakyReLU[0.1],
FlattenLayer[], LinearLayer[256], LinearLayer[4096], LeakyReLU[0.1],
LinearLayer[1470]], "Input" -> NetEncoder[{"Image", {448, 448}}]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_423_0.png)

训练YOLO网络非常耗时。我们将使用预训练的权重。预训练权重可以下载为一个172 Mb的二进制文件。

使用`NetExtract`和`NetReplacePart`，我们可以将预训练权重加载到我们的模型中，

```
⇒ modelWeights[net_, data_] := Module[{newnet, as, weightPos, rule,
layerIndex, linearIndex}, layerIndex =
Flatten[Position[NetExtract[
net, All], _ConvolutionLayer | _LinearLayer]];
linearIndex = Flatten[Position[NetExtract[net, All], _LinearLayer]];
as = Flatten[Table[{{n, "Biases"} -> Dimensions@NetExtract[net,
{n, "Biases"}], {n, "Weights"} -> Dimensions@NetExtract[net,
{n, "Weights"}]}, {n, layerIndex}], 1];
weightPos = #++(1, 0) & /@ Partition[Prepend[Accumulate[
Times@@@as[[All, 2]]]], 0), 2, 1];
rule = Table[as[[n, 1]] -> ArrayReshape[Take[data, weightPos[[n]]],
as[[n, 2]]], {n, 1, Length@as}];
newnet = NetReplacePart[net, rule];
newnet = NetReplacePart[newnet, Table[
{n, "Weights"} -> ArrayReshape[NetExtract[newnet,
{n, "Weights"}], Reverse@Dimensions[NetExtract[newnet,
{n, "Weights"}]]], {n, linearIndex}]];
newnet]
```

```
⇒ data =
BinaryReadList["G:\Pink\yolo-tiny.weights", "Real32"][[5 ;; -1]];
YOLO = modelWeights[YOLO, data];
```

该网络的输出是一个包含1470个元素的向量，其中包含了不同类别预测边界框的坐标和置信度。tiny YOLO v1是在PASCAL VOC数据集上训练的，该数据集包含20个类别：

```
⇒ labels = {"aeroplane", "bicycle", "bird", "boat", "bottle", "bus", "car",
"cat", "chair", "cow", "diningtable", "dog", "horse", "motorbike",
"person", "pottedplant", "sheep", "sofa", "train", "tvmonitor"};
```

网络输出向量的信息组织方式如下，见图5.107。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_424_0.png)

输出向量被分为三部分，分别给出概率、置信度和边界框坐标。这三部分中的每一部分又进一步被划分为49个小区域，对应于每个网格单元的预测。每个49个单元格将有两个边界框预测。在后处理步骤中，我们从网络获取这个1470维的向量输出，以生成概率高于某个阈值的边界框。重叠的边界框将使用*非极大值抑制*方法来解决。

```
⇒ coordToBox[center_, boxCord_, scaling_: 1] := Module[{bx, by, w, h},
(*convert from {centerx, centery, width, height} to Rectangle object*)
bx = (center[[1]] + boxCord[[1]])/7.;
by = (center[[2]] + boxCord[[2]])/7.;
w = boxCord[[3]]*scaling;
h = boxCord[[4]]*scaling;
Rectangle[{bx - w/2, by - h/2}, {bx + w/2, by + h/2}]]
```

```
nonMaxSuppression[boxes_, overlapThreshold_, confidThreshold_] := Module[{lt = Length@boxes, boxesSorted, boxi, boxj},
(*non-max suppression to eliminate overlapping boxes*)
boxesSorted = GroupBy[boxes, #class &][All, SortBy[#prob &] /* Reverse];
Do[Do[boxi = boxesSorted[[c, n]];
If[boxi["prob"] != 0, Do[boxj = boxesSorted[[c, m]];
(*if two boxes overlap largely, kill the box with low confidence*)
If[RegionMeasure[RegionIntersection[boxi["coord"],
boxj["coord"]]]/RegionMeasure[
RegionUnion[boxi["coord"], boxj["coord"]]] >=
overlapThreshold, boxesSorted =
ReplacePart[boxesSorted, {c, m, "prob" -> 0}];
{m, n + 1, Length[boxesSorted[[c]]]]}],
{n, 1, Length[boxesSorted[[c]]]}], {c, 1, Length@boxesSorted}];
boxesSorted[All, Select[#prob > 0 &]]]
labelBox[class_ -> box_] := Module[{coord, textCoord},
(*convert class -> boxes to labeled boxes*) coord = List@@box;
textCoord = {(coord[[1, 1]] + coord[[2, 1]])/2., coord[[1, 2]] - 0.04};
{{GeometricTransformation[Text[Style[labels[[class]], 25, Yellow],
textCoord], ReflectionTransform[{0, 1}, textCoord]]},
EdgeForm[Directive[Red, Thick]], Transparent, box}]
drawBoxes[img_, boxes_] := Module[{labeledBoxes},
(*draw boxes with labels*) labeledBoxes =
labelBox /@ Flatten[Thread /@ Normal@boxes[All, All, "coord"]];
Graphics[GeometricTransformation[{Raster[ImageData[img], {{0, 0},
{1, 1}}], labeledBoxes}, ReflectionTransform[{0, 1}, {0, 1/2}]]]]
postProcess[img_, vec_, boxScaling_: 0.7, confidentThreshold_: 0.15,
overlapThreshold_: 0.4] := Module[{grid, prob, confid, boxCoord,
boxes, boxNonMax}, grid = Flatten[Table[{i, j}, {j, 0, 6}, {i, 0, 6}], 1];
prob = Partition[vec[[1 ;; 980]], 20];
confid = Partition[vec[[980 + 1 ;; 980 + 98]], 2];
boxCoord = ArrayReshape[vec[[980 + 98 + 1 ;; -1]], {49, 2, 4}];
boxes = Dataset@Select[
Flatten@Table[<|"coord" -> coordToBox[grid[[i]], boxCoord[[i, b]],
boxScaling], "class" -> c, "prob" -> If[# <= confidentThreshold, 0, #] &@
(prob[[i, c]]*confid[[i, b]])|>, {c, 1, 20}, {b, 1, 2}, {i, 1, 49}],
#prob >= confidentThreshold &];
boxNonMax = nonMaxSuppression[boxes, overlapThreshold,
confidentThreshold];
drawBoxes[Image[img], boxNonMax]]
```

让我们测试一下我们的CNN，见图5.108。

```
⇒ urls = {"http://i.imgur.com/n2u0N3K.jpg",
"http://i.imgur.com/Bpb60U1.jpg", "http://i.imgur.com/CMZ6Qer.jpg",
"http://i.imgur.com/lnEE8C7.jpg"};
imgs = Import /@ urls
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_426_0.png)

**图 5.108** YOLO网络的测试图像

结果可以在**图 5.109**中看到。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_426_1.png)

**图 5.109** YOLO网络的结果。由于白马的面部不清晰，网络未能正确识别该物体

更多的测试图像及其结果可以在以下图中看到（图5.110、5.111、5.112和5.113）。

k = {

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_427_0.png)

}

图 5.110 马的测试图像

```
⇒ With[{i = ImageResize[#, {448, 448}]}, postProcess[i, YOLO[i]]] & /@ k
```

{

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_427_1.png)

}

图 5.111 马类物体的识别与定位

以及更多测试图像，

⇐ {

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_427_2.png)

}

图 5.112 用于定位和识别的未来测试图像

```
⇒ With[{i = ImageResize[#, {448, 448}]}, postProcess[i, YOLO[i]]] & /@ imgs // ImageCollage
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_428_0.png)

图 5.113 YOLO网络的结果

### 5.7.10 猫还是狗？

为了演示创建和使用CNN的*Python*代码，我们引入另一个例子，一个简单的二元分类问题，即猫和狗图像的分类，见[图 5.114](#fig-5-114)。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_429_0.png)

图 5.114 使用标记的猫和狗照片进行简单的二元分类问题

Python代码的详细解释可以在 https://github.com/venkateshtata/cnn_medium./blob/master/cnn.py 找到。

我们的训练集有47-47张图像，测试集有15-15张图像。

首先，让我们导入所有需要的Keras包，我们将用它们来构建我们的CNN。确保每个包都已安装：*Keras*使用*Tensorflow*后端和*Theano*后端。

```
# Importing the Keras libraries and packages
from keras.models import Sequential
from keras.layers import Conv2D
from keras.layers import MaxPooling2D
from keras.layers import Flatten
from keras.layers import Dense
```

让我们通过定义层、激活函数等来创建CNN的结构。

```
# Initialising the CNN
classifier = Sequential()
# Step 1 - Convolution
classifier.add(Conv2D(32, (3, 3), input_shape = (64, 64, 3), activation = 'relu'))
# Step 2 - Pooling
classifier.add(MaxPooling2D(pool_size = (2, 2)))
# Adding a second convolutional layer
classifier.add(Conv2D(32, (3, 3), activation = 'relu'))
classifier.add(MaxPooling2D(pool_size = (2, 2)))
# Step 3 - Flattening
classifier.add(Flatten())
# Step 4 - Full connection
classifier.add(Dense(units = 128, activation = 'relu'))
classifier.add(Dense(units = 1, activation = 'sigmoid'))
```

我们将确定训练算法的类型以及损失函数。

```
# Compiling the CNN
classifier.compile(optimizer = 'adam', loss = 'binary_crossentropy', metrics = ['accuracy'])
```

现在将加载训练集和测试集的图像。

```python
# 第二部分 - 将CNN拟合到图像上
from keras.preprocessing.image import ImageDataGenerator
train_datagen = ImageDataGenerator(rescale = 1./255,
    shear_range = 0.2,
    zoom_range = 0.2,
    horizontal_flip = True)
test_datagen = ImageDataGenerator(rescale = 1./255)
training_set = train_datagen.flow_from_directory(
    'M:/training_setA/training_set',
    target_size = (64, 64),
    batch_size = 32,
    class_mode = 'binary')
test_set = test_datagen.flow_from_directory(
    'M:/test_setA/test_set',
    target_size = (64, 64),
    batch_size = 32,
    class_mode = 'binary')
```

Found 94 images belonging to 2 classes.
Found 30 images belonging to 2 classes.

然后让我们训练网络。测试集将被用作验证集。

```python
classifier.fit_generator(training_set,
    steps_per_epoch = 94,
    epochs = 5,
    verbose=0,
    validation_data = test_set,
    validation_steps = 30)
```

让我们检查在训练集上的分类结果。

```python
score = classifier.predict_generator(training_set)
score
```

```
⇐ {0.999554,0.998548,0.999348,0.000058611,8.1634 × 10⁻⁸,0.98943,
0.998358,6.60737 × 10⁻⁷,0.000125519,0.999842,0.999999,0.999987,
1.,0.99537,0.991236,0.999861,0.0000295078,0.000749577,
0.00086288,1.17531 × 10⁻⁴,0.997258,0.999844,0.767423,1.,
0.0000296309,0.000494728,2.25211 × 10⁻⁶,0.000480905,0.999989}
```

```mathematica
⇒ ntest=Flatten[%];
⇒ ntest//Length
⇐ 94

⇒ cat={};dog={};
⇒ Do[If[ntest[[i]]>=0.5,AppendTo[dog,ntest[[i]]],
    AppendTo[cat,ntest[[i]]]],{i,1,94}];
⇒ dog//Length
⇐ 47
⇒ cat//Length
⇐ 47
```

这意味着在训练集上的分类是完美的，100%。现在让我们检查测试（验证）集。

```python
score = classifier.predict_generator(test_set)
score
```

```
⇐ {{0.999985},{1.},{1.},{0.648371},{0.999989},{0.999998},
    {0.999977},{0.999992},{0.999999},{0.0274209},{0.00695746},
    {0.000578081},{0.00398403},{0.0000143432},{0.0062359},
    {0.303308},{0.995697},{0.340169},{0.6462},{0.547773},
    {0.356563},{0.989602},{0.105532},{0.999998},{0.957598},
    {0.952294},{0.663439},{0.99315},{0.0863328},{0.418782}}
```

```mathematica
⇒ ntest=Flatten[%];
⇒ ntest//Length
⇐ 30

⇒ cat={};dog={};
⇒ Do[If[ntest[[i]]>=0.5,AppendTo[dog,ntest[[i]]],
    AppendTo[cat,ntest[[i]]]],{i,1,30}];
⇒ dog//Length
⇐ 18
⇒ cat//Length
⇐ 12
```

这意味着有6张猫的图像被分类为狗的图像。因此分类的得分是

```mathematica
⇒ (1.-6/30) 100
⇐ 80
```

即在测试（验证）集上为80%。
由于测试集被用作验证集，让我们在更多的测试样本上测试我们的CNN（图5.115）：

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_431_0.png)

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_431_1.png)

图5.115 未参与训练过程的更多图像

对图像cat3进行预测，

```python
# 第三部分 - 进行新的预测
import numpy as np
from keras.preprocessing import image
test_image = image.load_img('M:/cat_3.jpg',
    target_size = (64, 64))
test_image = image.img_to_array(test_image)
test_image = np.expand_dims(test_image, axis = 0)
result = classifier.predict(test_image)
result
```

```
⇐ {{0.}}
```

对图像dog1进行预测，

```python
# 第三部分 - 进行新的预测
import numpy as np
from keras.preprocessing import image
test_image = image.load_img('M:/dog_1.jpg', target_size = (64, 64))
test_image = image.img_to_array(test_image)
test_image = np.expand_dims(test_image, axis = 0)
result = classifier.predict(test_image)
result
```

```
⇐ {{1.}}
```

## 5.8 神经网络的比较

这里我们将比较霍普菲尔德网络（HN）和卷积神经网络（CNN）的性能。
加载数据。
从Wolfram存储库获取MNIST数据集，

```mathematica
⇒ testData = ResourceData["MNIST", "TestData"];
```

我们将只使用其中有限的一部分，即随机选择300个数字

```mathematica
⇒ data=RandomSample[testData,300];
```

并选择数字零，

```mathematica
⇒ zero=Select[data,#[[2]]==0&]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_432_0.png)

以及数字一，

```mathematica
⇒ one=Select[data,#[[2]]==1&]
```

```
⇐ { / →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1,
/ →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1,
/ →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1,
/ →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1, / →1,
/ →1, / →1 };
```

让我们分别提取数字

```mathematica
⇒ z=Map[#[[1]]&,zero];
⇒ o=Map[#[[1]]&,one];
```

### HN的数据准备

对于HN数据，我们采用数据降维。每个数字将由一个二维向量表示，

```mathematica
⇒ dr=DimensionReduction[Join[z,o],2]
```

```
⇐ DimensionReducerFunction[...]
```

为了获得数字图像的坐标，我们应用降维函数，

```mathematica
⇒ zz=dr[z];
⇒ oo=dr[o];
```

让我们显示对应的点（图5.116）

```mathematica
⇒ ListPlot[{zz,oo},Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_433_0.png)

### 为HN保存数据

```mathematica
⇒ Export["M:\dataZero.dat",zz];
⇒ Export["M:\dataOne.dat",oo];
```

### 霍普菲尔德解法

下一部分应在*Mathematica* 10.3版本中评估

```mathematica
⇒ ZZ=Import["M:\dataZero.dat"];
⇒ OO=Import["M:\dataOne.dat"];
```

我们将使用16个数字进行训练，8个进行测试。

```mathematica
⇒ zz=Take[ZZ,{1,16}];
⇒ oo=Take[OO,{1,16}];
```

让我们计算训练样本的平均值作为霍普菲尔德网络的平衡点，

```mathematica
⇒ Zeq=Mean[zz]
⇐ {11.7345,0.060569}
⇒ Qeq=Mean[oo]
⇐ {-8.47825,-0.279838}
```

训练元素和两个平衡点（图5.117）

```mathematica
⇒ Show[{ListPlot[{zz,oo},Frame → True],ListPlot[{{Zeq},
    {Qeq}},PlotStyle → {Black,Black},PlotMarkers → {"Ø","Ø"}]}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_434_0.png)

加载神经网络包，

```mathematica
<<NeuralNets`
```

我们将使用具有饱和线性激活函数的连续霍普菲尔德网络，这是双曲正切函数的近似（图5.118）

```mathematica
⇒ Plot[{Tanh[x],SaturatedLinear[x]},{x,-2,2}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_435_0.png)

这意味着网络的输出将接近值{1, 1}和{-1,-1}。让我们训练网络

```mathematica
⇒ hop=HopfieldFit[{Zeq,Qeq},
    NetType → Continuous,Neuron → SaturatedLinear]
⇐ Hopfield[W,{NetType → Continuous,WorkingPrecision → 4,
    CreationDate → {2018,12,2,19,18,27.6219413},Dt → 0.00474777,
    Neuron → SaturatedLinear}]
```

将其应用于一个元素

```mathematica
⇒ hop[zz[[11]]]
⇐ {{1.02087,1.0112}}
```

以及

```mathematica
⇒ hop[oo[[11]]]
⇐ {{-1.02096,-0.996912}}
```

让我们可视化两个输入元素之一的轨迹。起始点（图5.119），

```mathematica
⇒ zz[[11]]
⇐ {18.7954,10.5539}
⇒ Show[NetPlot[hop,{zz[[11]]}],ImageSize → 300]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_436_0.png)

图5.119 零数字训练集中第11个元素的轨迹

该图显示了轨迹如何收敛到代表零数字的平衡点(1,1)。

同样有趣的是观察训练元素的能量值如何收敛到两个平衡点(-1, -1), (1,1)（图5.120），

```mathematica
⇒ NetPlot[hop,Join[zz,oo],DataFormat → Surface,
    BoxRatios → {1, 0.7, 0.4},PlotRange → Automatic]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_436_1.png)

图5.120 训练集的轨迹收敛到两个平衡点

我们如何测试数字呢？

让我们考虑测试元素，

```mathematica
⇒ zztest=Take[ZZ,{17,24}];
⇒ ootest=Take[OO,{17,24}];
⇒ Map[hop[#]&,Join[zztest,ootest]]
```

```
← {{{-1.00816,-0.979095}},{{1.02095,1.00143}},{{1.01302,0.979066}},
{{1.02089,1.00209}},{{1.0209,0.998232}},{{1.02089,0.989609}},
{{1.02094,0.999123}},{{1.02093,1.00526}},{{-1.0209,-0.997295}},
{{-1.02091,-1.00132}},{{-1.02096,-0.994779}},
{{-1.02026,-0.979135}},{{-1.02091,-0.996598}},
{{-1.0209,-0.994331}},{{-1.0209,-0.999966}},
{{-1.02096,-0.997844}}}
```

零测试集中的第一个元素被错误解释了，这并不奇怪，参见下图（图5.121）

```mathematica
⇒ zztest[[1]]
← {-3.12604,4.44976}
⇒ ListPlot[{zztest,ootest,{Zeq},{Qeq}},Frame → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_437_0.png)

图5.121 测试集

左上象限（蓝色）中的一个零元素

```mathematica
⇒ zztest[[1]]
← {-3.12604,4.44976}
```

太接近代表一的平衡点，因此它被“错误分类”

```mathematica
⇒ hop[zztest[[1]]]
← {{{-1.00816,-0.979095}}}
```

### 卷积网络解法

训练集

```mathematica
⇒ zero= { 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0,
0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0,
0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0, 0 →0,}
```

0 →0, 0 →0, 0 →0 };

⇒ one= { / →1, / →1, / →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1, | →1

## 5.8 神经网络比较

```
⇒ NetGraph[NetTake[net,{6,11}]]
```

```
⇐ NetGraph[...]
```

```
⇒ trainingset=Join[Map[Take[#,{1,16}]&,{zero,one}]]//Flatten
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_439_0.png)

训练网络。
训练的参数。

```
⇒ result=NetTrain[net, trainingset, All, MaxTrainingRounds → 20]
```

```
⇐ NetTrainResultsObject
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_439_1.png)

训练后的网络，

```
⇒ AbsoluteTiming[trained=
    NetTrain[net, trainingset, MaxTrainingRounds → 20];]
```

```
⇐ {0.867204,Null}
```

```
⇒ testset=
    Map[#[[1]]&,Flatten[Join[Map[Take[#,{17,24}]&,{zero,one}]]]]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_439_2.png)

```
⇒ trained[testset]
```

```
⇐ {1,0,0,0,0,0,0,0,1,1,1,1,1,1,1}
```

第一个元素在这里也被错误解释了。
总结一下，CNN和HN提供了相同的结果，并且训练所需时间非常短，两种情况都少于1秒。然而，CNN不需要数据缩减。

## 参考文献

Banerjee T (2018) 深度学习与计算机视觉：为Wolfram神经网络库转换模型。Wolfram博客，https://blog.wolfram.com/2018/12/06/deep-learning-computer-vision-converting-models-for-the-wolfram-neural-net-repository/

Brownlee J (2016) 使用Python和Keras的LSTM循环神经网络进行时间序列预测。https://machinelearningmastery.com/time-series-prediction-lstm-recurrent-neural-networks-python-keras/

Chollet F (2017) Keras：Python深度学习库。Keras文档，https://keras.io/

Chollet F (2018) 《Python深度学习》。Manning出版社，纽约州谢尔特岛

Deshpande M (2017) 感知器：第一批神经网络。https://pythonmachinelearning.pro/perceptrons-the-first-neural-networks/

Freeman JA (1994) 《使用Mathematica模拟神经网络》。Addison-Wesley出版社，马萨诸塞州雷丁

Haykin S (2009) 《神经网络与学习机器》，第三版。Prentice Hall出版社，纽约

Hu X, Yuan Y (2016) 基于深度学习的ALS点云DTM提取分类。遥感 8:730

Melnikov O (2017) 使用MLPRegressor拟合简单数据时遇到的问题。stackoverflow。https://stackoverflow.com/questions/41069905/trouble-fitting-simple-data-with-mlpregressor

Raschka S (2018) 神经网络 - 多层感知器。https://rasbt.github.io/mlxtend/user_guide/classifier/MultiLayerPerceptron/

Redmon J (2017) YOLO（一种计算机视觉目标检测模式）的Mathematica实现，使用神经网络进行目标检测和定位，Mathematica Stack Exchange网络。https://mathematica.stackexchange.com/questions/141598/object-detection-and-localization-using-neural-network

Rohrer B (2017) 循环神经网络（RNN）和长短期记忆（LSTM）。https://www.youtube.com/watch?v=WCUNPb-5EYI

Saputro DRS, Widyaningsih P (2017)：用于地理加权序数逻辑回归模型（GWOLR）参数估计的有限内存Broyden-Fletcher-Goldfarb-Shanno（L-BFGS）方法。见：AIP会议论文集 1868, 040009 (2017)；https://doi.org/10.1063/1.4995124 在线发布：2017年8月4日 https://aip.scitation.org/doi/pdf/10.1063/1.4995124?class=pdf

Sharma A (2017) 使用Python和Keras的卷积神经网络。DataCamp https://www.google.hu/search?q=convolution+network+in+Python&oq=convolution+network+in+Python&aqs=chrome..69i57j0l3.14671j0j7&sourceid=chrome&ie=UTF-8

Shevchuk Y (2015) 离散Hopfield网络 – NeuPy。http://neupy.com/2015/09/20/discrete_hopfield_network.html

Shevchuk Y (2017) 自组织映射及其应用，NeuPy，Python中的神经网络。http://neupy.com/2017/12/09/sofm_applications.html

Srinivasan J, Han YK, Ong SH (1993) 使用Hopfield神经网络进行图像重建。图像与视觉计算 11(5):279–282。https://www.sciencedirect.com/science/article/pii/0262885693900052

Sullivan J (2017) 从零开始构建神经网络：感知器线性分类器。https://jtsulliv.github.io/perceptron/

Usama M 等 (2017)：用于网络的无监督机器学习：技术、应用和研究挑战。https://arxiv.org/pdf/1709.06599.pdf

# 第6章
## 超参数优化

采用逻辑回归方法进行分类问题。通过AudioEncoding进行降维后，应用不同类型的最小化算法（如模拟退火、差分进化和随机搜索方法）计算使分类准确率最大化的超参数。比较了这些方法的效率。

超参数是用于控制学习过程的不同参数值，对机器学习模型的性能有显著影响。

这意味着在优化过程中，我们使用选定的超参数值训练模型并预测目标特征。然后我们评估预测误差并将其反馈给优化器。优化器将决定检查哪些值并再次迭代。你将学习如何基于实际示例创建目标函数。

这里采用三种全局优化技术来演示在Wolfram Mathematica中实现的逻辑回归操作。

## 6.1 数据

我们有16张空置土地和16张住宅用地的图像（图6.1）

```
⇒ vacant=
{ [Image 1], [Image 2], [Image 3], [Image 4], [Image 5], [Image 6],
[Image 7], [Image 8], [Image 9], [Image 10], [Image 11], [Image 12],
[Image 13], [Image 14], [Image 15], [Image 16] }
```

```
⇒ residential=
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_442_0.png)

**图 6.1** 空置和住宅用地区域

### 组装和调整图像大小

```
⇒ lands=Join[vacant,residential];
⇒ landsReduced=Map[ImageResize[#,{1024,1024}]&,lands];
```

### 采用基于神经网络的自编码器方法，将图像尺寸缩减为2D向量

```
⇒ reduced=DimensionReduce[landsReduced,2,Method -> "AutoEncoder"];
⇒ Length[reduced]
⇐ 32
```

两组向量如下（**图 6.2**）

```
⇒ reduced1=Take[reduced,{1,16}];
⇒ reduced2=Take[reduced,{17,32}];
⇒ p0=ListPlot[{reduced1,reduced2},PlotStyle -> {Green,Red},
    Frame -> True,Axes -> None,PlotMarkers -> {Automatic,Medium},
    AspectRatio -> 1]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_443_0.png)

图 6.2 绿色点代表空置土地类别的元素（图片），而红色方块代表住宅土地类别的元素

## 6.2 分类模型

逻辑回归使用数值特征的线性组合来建模每个类别的对数概率；

$x = \{x_1, x_2, ..., x_n\}, \log(P(class = k | x)) \propto x.\theta^{(k)}, \text{其中 } \theta^{(k)} = \{\theta_1, \theta_2, ..., \theta_m\}$

对应于类别 $k$ 的参数。参数矩阵 $\theta = \{\theta^{(1)}, \theta^{(2)}, ..., \theta^{(nclass)}\}$ 的估计通过最小化损失函数完成

$\sum_{i=1}^{m} -\log(P_{\theta}(class = y_i | x_i)) + \lambda_1 \sum_{i=1}^{n} |\theta_i| + \frac{\lambda_2}{2} \sum_{i=1}^{n} \theta_i^2$

我们的目标是找到最优参数 $\lambda_1$ 和 $\lambda_2$，以最大化分类准确率！我们考虑两个简单集合的标签值

```
⇒ label=Join[Table[0,16],Table[1,16]]
⇐ {0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1}
⇒ class=MapThread[#1 → #2&, {reduced,label}];
```

作为示例，让我们选取两个值

⇒ λ1=0.5 ; λ2=0.5;

那么分类函数是

```
⇒ c=Classify[class,Method → {"LogisticRegression",
    "L1Regularization" → λ1, "L2Regularization" → λ2},
    PerformanceGoal → "Quality"]//Quiet;
```

32个元素中三个随机元素的隶属度值为，

```
⇒ c[reduced[[1]],"Probabilities"]
⇐ <|0 → 0.997425,1 → 0.00257522|>

⇒ c[reduced[[13]],"Probabilities"]
⇐ <|0 → 0.600702,1 → 0.399298|>

⇒ c[reduced[[24]],"Probabilities"]
⇐ <|0 → 0.0221989,1 → 0.977801|>
```

让我们以图形方式显示结果（图6.3）。

```
⇒ r1=Transpose[reduced];
⇒ u1=Min[r1[[1]]]
⇐ -1.54493

⇒ u2=Max[r1[[1]]]
⇐ 2.68087

⇒ v1=Min[r1[[2]]]
⇐ -2.19399

⇒ v2=Max[r1[[2]]]
⇐ 3.15745

⇒ Show[{DensityPlot[c[{u,v}],{u,u1,u2},{v,v1,v2},
    ColorFunction → "CMYKColors",PlotPoints → 100],p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_444_0.png)

图 6.3 黑色区域代表住宅土地类别，而蓝色区域代表空置土地类别

## 6.3 分类质量

```
⇒ cm=ClassifierMeasurements[c,class]
```

参见图 6.4。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_445_0.png)

图 6.4 该矩阵的第一行显示，在16个空地类别的学习集元素中，有4个被错误分类；而根据第二行，在16个住宅类别的元素中，只有1个

```
⇒ cm["Accuracy"]
⇐ 0.84375
```

## 6.4 超参数优化

我们正在寻找能使分类准确率最大化的模型参数 $\lambda_1$ 和 $\lambda_2$。目标函数为，

```
⇒ G[{l1_,l2_}]:=Module[{λ1,λ2,c},
    λ1=l1;λ2=l2;
    c=ClassifierMeasurements[
    Classify[class,Method → {"LogisticRegression",
    "L1Regularization" → l1,"L2Regularization" → l2},
    PerformanceGoal → "Quality"],class];
    c["Accuracy"]]
```

例如，

```
⇒ G[{0.5,0.3}]
⇐ 0.84375
```

让我们展示我们的目标函数。准备目标函数的合适形式（参见图 6.5、6.6 和 6.7）

```
⇒ F=Flatten[
    Table[{{0.1 i,0.1 j},G[{0.1 i,0.1 j}]},{i,0,10},{j,0,10}],1];
⇒ f=Interpolation[F]
⇐ InterpolatingFunction[...]
```

```
⇒ H[{u_,v_}]:=f[u,v]
⇒ ContourPlot[H[{x,y}],{x,0,1},{y,0,1},
    FrameLabel → {"λ₁","λ₂"},ContourLabels → True]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_446_0.png)

图 6.5 该图显示了超参数区域（浅黄色），其中分类准确率最高，约为0.94

```
⇒ Plot3D[H[{x,y}],{x,0,1},{y,0,1}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_447_0.png)

图 6.6 此图与图 6.5 一样清晰地表明，准确率与超参数的函数存在多个局部最优值（最大值）

```
ContourPlot[H[{x,y}],{x,0.,0.25},{y,0.,0.35},
FrameLabel -> {"λ1","λ2"},ContourLabels -> True,
Contours -> 15,MaxRecursion -> 5,PlotPoints -> 100]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_447_1.png)

图 6.7 此图放大了局部最大值的区域

这些图清楚地表明存在多个局部最大值，因此需要一种全局技术！

## 6.5 优化方法

通常有高效的HPO（超参数优化）方法可用，参见 Bischl 等人 (2023)。此处采用了以下不同的标准全局优化方法来寻找全局最大值。

### 6.5.1 模拟退火

让我们使用内置函数

```
⇒ s=AbsoluteTiming[NMaximize[{H[{u,v}],0 ≤ u ≤ 1,0 ≤ v ≤ 1},
    {u,v},Method → "SimulatedAnnealing"]]
⇐ {0.2192,{0.946825,{u → 0.0489546,v → 0.242952}}}
```

运行时间

```
⇒ AbsoluteTiming[sol=Reap[NMaximize[{H[{u,v}],0 ≤ u ≤ 1,0 ≤ v ≤ 1},
    {u,v},EvaluationMonitor: → Sow[{u,v}],
    Method → "SimulatedAnnealing"]];]
⇐ {0.0283513,Null}
```

函数值和解

```
⇒ sol[[1]]
⇐ {0.946825,{u → 0.0489546,v → 0.242952}}
```

迭代次数

```
⇒ {hist}=sol[[2]];
⇒ Length[hist]
⇐ 59
```

### 6.5.2 差分进化

让我们使用内置函数

```
⇒ s=AbsoluteTiming[NMaximize[{H[{u,v}],0 ≤ u ≤ 1,0 ≤ v ≤ 1},
    {u,v},Method → "DifferentialEvolution"]]
⇐ {0.32028,{0.946825,{u → 0.0489546,v → 0.242952}}}
```

运行时间

```
⇒ AbsoluteTiming[sol=Reap[NMaximize[{H[{u,v}],0 ≤ u ≤ 1,0 ≤ v ≤ 1},
    {u,v},EvaluationMonitor: → Sow[{u,v}],
    Method → "DifferentialEvolution"]];]
⇐ {0.334691,Null}
```

函数值和解

```
⇒ sol[[1]]
⇐ {0.946825,{u → 0.0489546,v → 0.242952}}
```

迭代次数

```
⇒ {hist}=sol[[2]];
⇒ Length[hist]
⇐ 1429
```

### 6.5.3 随机搜索

让我们使用内置函数

```
⇒ s=AbsoluteTiming[NMaximize[{H[{u,v}],0 ≤ u ≤ 1,0 ≤ v ≤ 1},
    {u,v},Method → "RandomSearch"]]
⇐ {0.400395,{0.946825,{u → 0.0489546,v → 0.242952}}}
```

运行时间

```
⇒ AbsoluteTiming[sol=Reap[NMaximize[{H[{u,v}],0 ≤ u ≤ 1,0 ≤ v ≤ 1},
    {u,v},EvaluationMonitor: → Sow[{u,v}],
    Method → "RandomSearch"]];]
⇐ {0.364035,Null}
```

函数值和解

```
⇒ sol[[1]]
⇐ {0.946825,{u → 0.0489546,v → 0.242952}}
```

迭代次数

```
⇒ {hist}=sol[[2]];
⇒ Length[hist]
⇐ 106
```

三种全局优化方法的结果总结在表 6.1 中。

表 6.1 三种全局优化方法的结果
| 方法 | 迭代次数 | 时间 [秒] |
|---|---|---|
| 模拟退火 | 59 | 0.037 |
| 差分进化 | 1429 | 0.435 |
| 随机搜索 | 106 | 0.346 |

```
⇒ pp1=ListPlot[{{0.0489546,0.242952}},PlotStyle → {Blue, "+"}];
⇒ Show[{pp,pp1}]
```

参见图 6.8。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_450_0.png)

图 6.8 结果与图 6.7 所示相同

每个内置算法都找到了相同的最大值。

### 6.5.4 黑洞算法

此外，让我们使用黑洞算法，参见其二维情况的代码：

```
⇒ BlackHole02[fit_, xmin1_, xmin2_, xmax1_, xmax2_, ns_, ni_] :=
Module[{stars, starsfit, blackhole, opt, optloc, radius, popdist,
swallowed, newpositions, remainedstars, newstars, begl, sol, i, j, n},
sol = {}; n = 1;
stars =
stars =
Partition[Flatten[Table[{RandomReal[{xmin1, xmax1}],
RandomReal[{xmin2, xmax2}]}, {i, 1, ns}]], 2];
While[n < ni,
starsfit=Map[fit[#]&,stars];
blackhole=First[Position[starsfit,Max[starsfit]]//Flatten];
opt=fit[stars[[blackhole]]];
optloc=stars[[blackhole]];
radius=starsfit[[blackhole]]/Total[starsfit];
popdist=Map[Sqrt[Norm[{optloc-#}]]&,stars];
swallowed=Complement[Map[Position[popdist,#]&,Select[popdist,
#<=radius&]]//Flatten,{blackhole}];
If[swallowed=={},
newpositions=Map[(#+RandomReal[] (stars[[blackhole]]-#))&,
stars];
stars=newpositions,remainedstars=Complement[stars,
Map[stars[[#]]&,swallowed]];
newstars=Union[remainedstars,
Table[{RandomReal[{xmin1,xmax1}],RandomReal[{xmin2,xmax2}]},
{i,1,Length[swallowed]}]];
stars=newstars];
AppendTo[sol,optloc];n++];sol]
```

其中
*fit* – 需要最大化的适应度函数
*xmin1, xmin2* – 搜索空间的边界
*xmax1, xmax2* – 搜索空间的边界
*ns* – 星星数量
*ni* – 迭代次数

```
⇒ s=AbsoluteTiming[BlackHole02[H,0.,0.,1.,1.,50,100]];
```

计算时间

```
⇒ s[[1]]
⇐ 0.165423
```

函数值和解

```
⇒ Last[s[[2]]]
⇐ {0.0515758,0.241226}

⇒ H[%]
⇐ 0.946798
```

```
⇒ ListPlot[Map[Norm[#]&,s[[2]]],Joined → True,PlotRange → All,
ImageSize → 350,Frame → True,
FrameLabel → {"Number of Iteration","Norm of Solution"}]
```

参见图 6.9。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_452_0.png)

图 6.9 黑洞算法的性能

```
⇒ H[{0.0489546, 0.242952}]
⇐ 0.946825
```

现在让我们使用最优超参数进行分类

```
⇒ c=Classify[class, Method → {"LogisticRegression",
    "L1Regularization" → λ1, "L2Regularization" → λ2},
    PerformanceGoal → "Quality"]//Quiet;
```

从32个元素中随机选取的三个元素的隶属度值

```
⇒ c[reduced[[1]], "Probabilities"]
⇐ <|0 → 0.999991, 1 → 9.08865 * 10^-6|>

⇒ c[reduced[[13]], "Probabilities"]
⇐ <|0 → 0.766444, 1 → 0.233556|>

⇒ c[reduced[[24]], "Probabilities"]
⇐ <|0 → 0.00125124, 1 → 0.998749|>
```

让我们以图形方式显示结果（参见图 6.10）

```
⇒ r1=Transpose[reduced];
⇒ u1=Min[r1[[1]]]
⇐ -1.54493

⇒ u2=Max[r1[[1]]]
⇐ 2.68087

⇒ v1=Min[r1[[2]]]
⇐ -2.19399

⇒ v2=Max[r1[[2]]]
⇐ 3.15745

⇒ Show[{DensityPlot[c[{u, v}], {u, u1, u2}, {v, v1, v2},
    ColorFunction → "CMYKColors", PlotPoints → 100], p0}]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_453_0.png)

图 6.10 当 λ1 = 0.0489546 且 λ2= 0.24295 时的最优分类结果

分类质量（图 6.11）

```
⇒ cm=ClassifierMeasurements[c,class]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_453_1.png)

图 6.11 混淆矩阵

```
⇒ cm["Accuracy"]
⇐ 0.9375
```

## 参考文献

Bischl B, Binder M, Lang M, Pielok T, Richter J, Coors S, Thomas J, Ullmann T, Becker M, Boulesteix A-L, Deng D, Lindauer M (2023): Hyperparameter optimization, foundations, algorithms, best practices, and open challenges. Metrics WIRES Data Mining Knowl Discov. https://doi.org/10.1002/widm.1484

## 第7章
ChatGPT

> “ChatGPT基于神经网络的概念——该概念最初于1940年代被发明，作为大脑运作方式的理想化模型。我本人在1983年首次编程实现了一个神经网络——但它并未产生任何有趣的结果。然而40年后，随着计算机速度实际上提升了百万倍，网络上出现了数十亿页的文本，并且经过一系列工程创新，情况已截然不同。而且——令所有人惊讶的是——一个比1983年我所拥有的网络大十亿倍的神经网络，竟然能够完成曾被认为是人类独有的任务：生成有意义的人类语言。” Stephen Wolfram (2023)

这个简称来源于：ChatGPT → 聊天生成预训练转换器

## 7.1 生成式人工智能

合成数据是指并非由现实世界事件（如搜索引擎）生成，而是人工生成的信息。ChatGPT与搜索引擎的区别可见表7.1。

表7.1 ChatGPT与搜索引擎的区别

| 方面 | ChatGPT | 搜索引擎 |
| :--- | :--- | :--- |
| 交互本质 | 自然语言转换 | 提供链接/文档列表 |
| 信息检索方式 | 基于上下文生成响应 | 检索已存在的网页/文档 |
| 数据来源 | 预训练模型和知识 | 网页内容的实时索引 |

什么是生成式人工智能，它如何工作？——图灵讲座，爱丁堡大学Mirella Lapata教授

在图7.1中，太阳位于右上角。图7.1、7.2、7.3和7.4展示了生成式人工智能如何生成现实中不存在但与我们预期相似的图形对象（联想记忆）。生成式人工智能还能创造仅存在于我们想象中的对象，参见图7.5，其灵感来源于电影《黑客帝国》。

```
⇒ ImageSynthesize[,3]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_456_0.png)

```
⇒ ImageSynthesize["a kid's drawing of a plane"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_456_1.png)

```
⇒ ImageSynthesize["image of a bridge in London"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_457_0.png)

**图7.3 生成一座伦敦桥梁**

```
ImageSynthesize["photo realistic image of the face of an Italian woman"]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_457_1.png)

**图7.4 意大利女性**

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_457_2.png)

**图7.5 黑客帝国中的错误**

## 7.2 训练

训练过程的基础可见于图7.6，它展示了神经网络如何学习在文本中创建后续词语。文本“cat sat on a”有97%的概率可以接续单词“mat”。该网络的输入层包含待续写的文本（单词是输入层节点（橙色）的输入），而预测的后续词则是输出层节点（蓝色）的输出。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_458_0.png)

图7.6 训练原理

实际训练包含两个阶段

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_458_1.png)

## 7.3 转换器

转换器是一个巨大的网络，参见图7.7，它展示了转换器的结构，这可能是大型语言模型（LLM）最重要的部分。该图提供了比图7.6所示原理更详细的信息。以GPT2模型为例，展示了存储在Wolfram Mathematica神经网络库中的真实网络（转换器）结构及其运作方式。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_459_0.png)

图7.7 转换器网络

它总是生成下一个词（子词：标记）。让我们考虑一个早期的模型GPT2

```
⇒ model=NetModel[{"GPT2 Transformer Trained on WebText Data",
    "Task" → "LanguageModeling"}]
```

440

7 ChatGPT

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_460_0.png)

← Netchain[

]

这确实是一个巨大的网络

⇒ Information[model]

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_460_1.png)

←

让我们尝试续写句子“The weather is”

```
⇒ Row[{Style[Text@"The weather is",15],Spacer[10],
    Dataset[ReverseSort[Association[model["The weather is",
    {"TopProbabilities",5}]]],
    ItemDisplayFunction → (PercentForm[#,2]&)]}]
```

| getting | 4.1% |
| not | 3.7% |
| good | 3.1% |
| so | 2.7% |
| pretty | 2.4% |

“The weather is”

生成的下一个词的数量是（图7.8），

```
⇒ model["The weather is","Probabilities"]//Length
⇐ 50205
```

```
⇒ Take[ReverseSort@model["The weather is","Probabilities"],10]
⇐ <| getting → 0.0405166, not → 0.0366202, good → 0.031316,
    so → 0.0266264, pretty → 0.0243185, going → 0.024033,
    still → 0.0222684, very → 0.0212776, always → 0.0186226,
    a → 0.0185681|>
```

```
⇒ ListLogLogPlot[%]
```

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_461_0.png)

```
⇒ model["The weather is"]
⇐ getting

⇒ "The weather is"<>" getting"
⇐ The weather is getting

⇒ model[%]
⇐ better

⇒ Nest[StringJoin[#,model[#]]&,"The weather is",10]
⇐ The weather is getting better and the sun is getting brighter.

⇒ SystemOpen["https://www.youtube.com/watch?v=_6R7Ym6Vy_I"]
```

## 7.4 模型的统计数据

不同版本GPT的统计数据总结于图7.9。

| 模型 | 架构 | 参数数量 | 训练数据 | 发布日期 | 训练成本 |
|---|---|---|---|---|---|
| GPT-1 | 12层、12头的转换器解码器（无编码器），后接线性-softmax。 | 1.17亿 | BookCorpus：4.5 GB文本，来自7000本未出版的各种类型书籍。 | 2018年6月11日 | 在8个P600 GPU上训练30天，或1 petaFLOP/s-day。 |
| GPT-2 | GPT-1，但修改了归一化方式 | 15亿 | WebText：40 GB文本，800万文档，来自Reddit上获赞的4500万网页。 | 2019年2月14日（初始/有限版本）和2019年11月5日（完整版本） | “数十petaflop/s-day”，或1.5e21 FLOP。 |
| GPT-3 | GPT-2，但修改以允许更大规模扩展 | 1750亿 | 4990亿个标记，包括CommonCrawl（570 GB）、WebText、英文维基百科和两个书籍语料库（Books1和Books2）。 | 2020年5月28日 | 3640 petaflop/s-day（表D.1），或3.1e23 FLOP。 |
| GPT-3.5 | 未公开 | 1750亿 | 未公开 | 2022年3月15日 | 未公开 |
| GPT-4 | 同样使用文本预测和RLHF进行训练；接受文本和图像作为输入。更多细节未公开。 | 未公开。估计1.7万亿 | 未公开 | 2023年3月14日 | 未公开。估计2.1e25 FLOP。 |

图7.9 Open AI “GPT-n”系列不同版本的统计数据

## 7.5 惊人且有趣的例子

### 7.5.1 诗歌

```
⇒ LLMSynthesize["Write a song lyrics in the style of Nick Cave?"]
```

⇐ (第一段)
在阴影笼罩的城市街道
恶魔与天使相遇之处
我栖身于深邃的阴影
一个秘密渗透的世界
(副歌)
哦，黑暗在我血脉中萦绕
当我的心在干旱平原跳动
迷失在我绝望的深渊
我只是尼克·凯夫巢穴中的一个灵魂
(第二段)
我走过闹鬼的厅堂
被遗忘的呼唤所困扰
低语在夜色中回响
腐朽的灵魂在悲恸中挣扎
(副歌)
哦，黑暗在我血脉中萦绕
当我的心在干旱平原跳动
迷失在我绝望的深渊
我只是尼克·凯夫巢穴中的一个灵魂
(桥段)
破碎的圣徒在鹅卵石上
寻找救赎以赎罪
恋人们的幽灵交织
他们的爱化为尘埃，崇高而凄美
(副歌)
哦，黑暗在我血脉中萦绕
当我的心在干旱平原跳动
迷失在我绝望的深渊
我只是尼克·凯夫巢穴中的一个灵魂
(第三段)
在一个破碎梦想的世界
一切皆非表象所见
我漫游于绯红的天空
溺毙于诗意的谎言
(副歌)
哦，黑暗在我血脉中萦绕
当我的心在干旱平原跳动
迷失在我绝望的深渊
我只是尼克·凯夫巢穴中的一个灵魂
(尾声)
所以我要起舞，起舞直至晨光
在恶魔的臂弯中我将找到慰藉
在阴影的拥抱中，我将坚守立场
只是尼克·凯夫土地上另一个迷失的灵魂

### 7.5.2 笑话

```
⇒ LLMSynthesize["给我讲一个关于醉汉的笑话，并解释为什么它是个笑话"]
⇐ 为什么醉汉要带梯子去酒吧？
   因为他听说酒水是“on the house”（在房子上/免费）！
```

解释：
这个笑话依赖于双关语。在这个语境中，“on the house”这个短语通常意味着酒水是免费的。然而，醉汉从字面上误解了它，以为酒水在建筑物的顶部，所以他带了个梯子去够它们。幽默之处在于他解释的荒谬性及其行为。

### 7.5.3 谜语

```
⇒ FindbyProperty=LLMFunction
   ["什么东西是`1`和`2`和`3`"]
⇐ LLMFunction[
   Content: 什么东西是1和2和3
   Parameters: 1, 2, 3
   ]
```

```
⇒ FindbyProperty["不能走路","经常哭","经常睡觉"]
⇐ "婴儿"
```

### 7.5.4 计算机代码

⇒ LLMSynthesize
["编写一个Mathematica代码，用于最小化一个包含三个半径分别为2、3和4的圆的正方形的尺寸。该代码应计算这些圆的圆心坐标和正方形的边长，并绘制圆以及正方形"]

⇐ 这是一个解决该问题的Mathematica代码：

```mathematica
(*定义圆的半径*)
r1=2;
r2=3;
r3=4;
(*定义圆心坐标和正方形边长的变量*)
x1,y1=x[1],y[1];
x2,y2=x[2],y[2];
x3,y3=x[3],y[3];
s=s;
(*定义要最小化的目标函数*)
objective=s;
(*定义约束条件*)
constraints={
    (*圆包含在正方形内*)
    x1-r1>=-s/2,x1+r1<=s/2,y1-r1>=-s/2,y1+r1<=s/2,
    x2-r2>=-s/2,x2+r2<=s/2,y2-r2>=-s/2,y2+r2<=s/2,
    x3-r3>=-s/2,x3+r3<=s/2,y3-r3>=-s/2,y3+r3<=s/2,
    (*圆不重叠*)
    (x1-x2)²+(y1-y2)²>=(r1+r2)²,
    (x1-x3)²+(y1-y3)²>=(r1+r3)²,
    (x2-x3)²+(y2-y3)²>=(r2+r3)²
};
```

```mathematica
(* 求解优化问题 *)
sol = NMinimize[
    {objective, constraints}, {x1, x2, x3, y1, y2, y3, s}];
(* 提取解 *)
{x1sol, x2sol, x3sol, y1sol, y2sol,
    y3sol, ssol} = {x1, x2, x3, y1, y2, y3, s} /. sol[[2]];
(* 打印解 *)
Print["圆1的圆心: (", x1sol, ",", y1sol, ")"];
Print["圆2的圆心: (", x2sol, ",", y2sol, ")"];
Print["圆3的圆心: (", x3sol, ",", y3sol, ")"];
Print["正方形的边长: ", ssol];
(* 绘制圆和正方形 *)
circle1 = Graphics[{Circle[{x1sol, y1sol}, r1], Red}];
circle2 = Graphics[{Circle[{x2sol, y2sol}, r2], Green}];
circle3 = Graphics[{Circle[{x3sol, y3sol}, r3], Blue}];
square = Graphics[{EdgeForm[Black], FaceForm[None],
    Rectangle[{-ssol/2, -ssol/2}, {ssol/2, ssol/2}]}];
Show[{circle1, circle2, circle3, square}, Axes -> True,
    PlotRange -> All]
```

该代码将圆的半径定义为`r1`、`r2`和`r3`。然后定义了圆心坐标（`x1`、`x2`、`x3`、`y1`、`y2`、`y3`）和正方形边长（`s`）的变量。

要最小化的目标函数是正方形的边长。约束条件确保圆包含在正方形内且不重叠。

该代码使用`NMinimize`求解优化问题，并提取解。然后打印圆的圆心坐标和正方形的边长。

最后，该代码使用`Graphics`绘制圆和正方形，每个圆使用不同的颜色。`Show`函数组合各个图形对象，并显示带有坐标轴和合适绘图范围的图形。

圆1的圆心: (-3.61931,-3.85845)
圆2的圆心: (2.97487,-2.97487)
圆3的圆心: (-1.97487,1.97487)
正方形的边长: 11.9497

见图7.10。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_467_0.png)

图7.10 由GPT生成并评估的计算机代码

### 7.5.5 视觉

```
⇒ ImageSynthesize["展示一只带着降落伞跳跃的绿色老鼠"]
```

见图7.11。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_467_1.png)

图7.11 由生成式AI制作的带着降落伞跳跃的绿色老鼠图像

⇒ ImageSynthesize["一幅达利风格的猫的画作"]

见图7.12。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_468_0.png)

图7.12 由生成式AI制作的达利风格的猫的画作图像

⇒ ImageSynthesize["一个坐在火箭上飞向月球的大脑"]

见图7.13。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_468_1.png)

图7.13 由生成式AI制作的坐在火箭上飞向月球的大脑图像

⇒ ImageSynthesize["一只戴着帽子、抽着雪茄的猫"]

见图7.14。

![](img/d6024d26b2bfb5e1c9aa1346722d3c00_469_0.png)

图7.14 由生成式AI制作的戴着帽子、抽着雪茄的猫的图像

## 7.6 展望与最终评论

生成模型是一种机器学习模型，旨在学习数据的潜在模式或分布，以生成新的、相似的数据。本质上，这就像教计算机根据它以前见过的东西来构思自己的数据。这种模型的意义在于其创造能力，这在从艺术到科学的各个领域都有着广泛的影响。

除了像GPT这样的LLM（大型语言模型）之外，生成式AI也有不同的模型。例如，参见麻省理工学院深度学习导论6.S191：第4讲深度生成建模（讲师：Ava Amini）。

变分自编码器（VAEs）是一种自编码器，它生成输入数据的压缩表示，然后解码以生成新数据。它们通常用于图像去噪或生成与输入数据共享特征的新图像等任务。

生成对抗网络（GANs）由两个神经网络组成，生成器和判别器，它们一起训练。生成器试图生成数据，而判别器试图区分真实数据和生成的数据。随着时间的推移，生成器变得如此出色，以至于判别器无法分辨差异。GANs在图像生成任务中很受欢迎，例如创建逼真的人脸或艺术品。例如，在水文气候应用中，Wang等人（2025）引入了DownGAN生成对抗网络，该网络将重力恢复与气候实验（GRACE）总水储量异常（TWSA）从300公里降尺度到25公里，以长江流域（YRB）和尼罗河流域（NRB）为例。

```
⇒ SystemOpen["https://www.youtube.com/watch?v=3G5hWM6jqPk"]
```

经典计算机在处理这些海量数据时，会被指数级计算所压垮……此外，人工智能和机器学习算法需要并行计算，因此量子处理是完美的候选者。

人工智能对人类未来的影响是什么？毫无疑问，它可以用于好的方面，但也可以用于坏的方面，就像核能一样：人工智能是我们这个时代的核弹——亨利·基辛格。

# 参考文献

Wang, J., Shen, Y., Awange, J., Tabatabaeiasl, M., Song, Y., & Liu, C. (2025). A novel generative adversarial network and downscaling scheme for GRACE/GRACE-FO products: Exemplified by the Yangtze and Nile River Basins. *Science of the Total Environment*, *969*, 178874. https://doi.org/10.1016/j.scitotenv.2025.178874

Wolfram S (2023) What is ChatGPT doing ... and why does it work?, Copyright © 2023 Stephen Wolfram, LLC