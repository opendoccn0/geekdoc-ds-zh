

# Python图像处理大师课

50+解决方案与技术：运用Numpy、Scipy、Pytorch和Keras解决复杂的数字图像处理挑战

![](img/153f6c46a9f2922da974216665473a78_0_0.png)

桑迪潘·德伊

# Python图像处理大师课

50+解决方案与技术：运用Numpy、Scipy、Pytorch和Keras解决复杂的数字图像处理挑战

桑迪潘·德伊

![](img/153f6c46a9f2922da974216665473a78_1_0.png)

[www.bpbonline.com](http://www.bpbonline.com)

2021年第一版

版权所有 © BPB Publications, India

ISBN: 978-93-89898-64-4

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、分发或传播本出版物的任何部分，也不得将其存储在数据库或检索系统中，但程序清单除外，这些清单可以在计算机系统中输入、存储和执行，但不能通过出版、影印、录音或任何电子和机械手段进行复制。

## 责任限制与免责声明

本书所含信息根据作者和出版商的最佳知识判断是真实准确的。作者已尽一切努力确保这些出版物的准确性，但出版商对于因本书中任何信息引起的任何损失或损害不承担责任。

本书中提及的所有商标均被确认为其各自所有者的财产，但BPB Publications无法保证这些信息的准确性。

分销商：

## BPB PUBLICATIONS

20, Ansari Road, Darya Ganj

New Delhi-110002

电话: 23254990/23254991

## MICRO MEDIA

Shop No. 5, Mahendra Chambers,

150 DN Rd. Next to Capital Cinema,

V.T. (C.S.T.) Station, MUMBAI-400 001

电话: 22078296/22078297

## DECCAN AGENCIES

4-3-329, Bank Street,

Hyderabad-500195

电话: 24756967/24756400

## BPB BOOK CENTRE

376 Old Lajpat Rai Market,

Delhi-110006

电话: 23861747

![](img/153f6c46a9f2922da974216665473a78_4_0.png)

由Manish Jain为BPB Publications出版，地址：20 Ansari Road, Darya Ganj, New Delhi-110002，并由他安排在Mumbai的Repro India Ltd印刷

[www.bpbonline.com](http://www.bpbonline.com)

## 献给

我挚爱的父母，
Shri Sanjit Kumar Dey
Shrimati Sila Dey

以及

我的叔叔和阿姨们

## 关于作者

**桑迪潘·德伊**是一位数据科学家，兴趣广泛，涵盖机器学习、深度学习、图像处理和计算机视觉等主题。他曾在众多数据科学领域工作，例如推荐系统、事件行业预测模型、传感器定位模型、情感分析和设备预测。他获得了马里兰大学巴尔的摩分校的计算机科学硕士学位，并在一些IEEE数据挖掘会议和期刊上发表过论文。他还著有几本图像处理书籍，由一家国际出版机构出版。他在数据科学、机器学习、深度学习、图像处理、自然语言处理、人工智能、算法、统计学、数学及相关课程方面获得了100多个MOOCs的认证。他是data science central和medium.com的常客博主，并且是一位机器学习教育爱好者。

## 关于审稿人

**Jyoti Dabass**是古尔冈The Northcap University的全日制博士生。她的研究兴趣集中在计算机视觉、深度学习、模糊逻辑、机器学习、人工智能、图像处理、计算机辅助诊断和自然语言处理。她获得了法里达巴德J.C. Bose科学技术大学YMCA的硕士学位，并在国际期刊和会议上发表了20多篇论文。她在数据科学、机器学习、深度学习、图像处理及相关课程方面获得了400多个MOOCs的认证。她相信这本书将为你提供足够的实践经验，助你快速开启计算机视觉领域的职业生涯。

## 致谢

在撰写本书的过程中，有几个人我想感谢他们持续给予我的支持。首先，我要感谢我的父母不断鼓励我写这本书——没有他们的支持，我永远无法完成这本书。

我感谢过去几年全球顶尖学校提供的优秀在线课程。其中一些是图像处理（@Coursera by Duke, Northwestern）、计算机视觉与图像分析（@edX by Microsoft）、计算摄影（@Coursera by Georgia Tech）、机器学习（@Coursera by Stanford, University of Toronto; @edX by UCSD）和深度学习（@Coursera by deeplearning.ai; @Udacity by Google）。

我也要感谢BPB Publication的团队（包括Surbhi和Anugraha），他们非常支持，给了我相当长的时间来完成本书的第一部分，并允许我将本书分多部分出版，因为图像处理是一个广泛且活跃的研究领域，不可能在一本书中深入探讨不同类别的问题，尤其是不让它过于冗长。

## 前言

本书通过不同类型的问题涵盖了图像处理的许多不同方面——从标准图像处理到使用机器学习和深度学习模型的最新图像处理进展。关键重点是使用Python库实现不同的算法，以多种方式解决一系列详尽的重要且相关的图像处理问题（具有不同的复杂程度）。

本书描述了解决问题所需的理论概念，从数学角度和直观角度进行讨论，以便读者更容易理解。它通过输入/输出图像演示了在一组彩色图像上运行算法的影响。它还提供了一些来自领先图像处理研究会议/期刊的高级问题的尖端解决方案。每一章之后都附有不少具有挑战性的练习题，为读者提供机会测试他们所学并获得实践经验的技能。

本书采用问题导向的方法——它专注于解决数字图像处理绝大多数领域中许多不同类型（不同难度级别）的问题，解释基本理论，并提供实践实现。考虑到书中需要涵盖的大量主题与保持篇幅可控之间的权衡，本书将分两部分出版。

第一部分将从基础开始，逐步深入解决高级问题。它将从基于基本图像处理和操作技术的问题开始。然后，它将专注于来自信号处理的经典图像处理算法，例如采样、卷积、傅里叶变换、频域滤波等。接着，它将进一步解决图像增强问题，例如使用空域滤波。它还将讨论一些基于机器学习和深度学习模型的方法来解决许多流行的图像处理问题。最后但同样重要的是，它还将包含一些解决面部图像处理问题的部分，例如人脸检测、识别等；这些问题如今正受到图像处理界越来越多的关注。

第二部分将从更高级的概念开始，并假设读者已经具备基本图像处理技术的接触/一些专业知识。它将专注于解决图像恢复、特征提取和图像处理中的变分方法等问题，以及更多基于机器学习/深度学习模型的方法来解决大型图像处理问题。

本书适用于任何希望发展图像处理基本概念并探索更高级问题的人。典型的目标读者是希望学习如何使用Python编写代码来解决一些典型的图像处理/计算机视觉问题。读者应具备Python编程语言的一些知识，并有一定的编程经验。此外，读者最好对计算机中图像的存储/表示有一些基本了解，并具备一些基础数学背景，以便从本书中获得最大收益。

这是本书的第一部分，将包含以下四章，你将学习以下内容：

# 第1章
旨在解决一些入门级的图像和视频处理问题，以帮助理解图像处理的基本概念。它将重点讲解展示图像和视频输入/输出工作原理的问题，如何应用一些基本的图像变换/处理技术，以及几个稍高级的问题（例如，使用上下文感知的图像缩放来移除对象、创建微缩模型效果），并使用流行的Python库，如scikit-image、PIL、opencv-python、scipy、numpy和matplotlib。

## 第2章
将继续讲解更高级的图像变换，例如图像的几何变换，如线性（欧几里得/仿射/透视变换/单应性）和非线性变换（例如，使用逆向映射）。本章我们将探讨的另一组重要图像处理问题是图像哈希（例如，使用加密哈希函数查找重复图像，使用感知哈希函数查找相似图像），并使用hashlib和imagehash库。

## 第3章
将重点讲解信号处理技术，如采样、卷积和离散傅里叶变换，并将它们应用于解决一些流行的图像处理问题（例如，实现频域滤波器，如高斯/巴特沃斯低通/高通滤波器和陷波滤波器，重建/去噪图像），并使用流行的Python库（如scipy和numpy）中的函数。

## 第4章
是前一章的延续，我们将基于这些概念来解决诸如频域中的模板匹配等问题。我们还将重点解决经典的图像处理问题，如使用离散余弦变换和小波变换进行图像去噪和图像压缩，并使用流行的Python库，如scipy、numpy和pywt。

# 第5章
将讨论图像增强问题（例如，使用空间滤波器进行去噪/锐化/增强图像对比度、检测图像边缘等），以及一些应用（例如，使用形态学操作进行指纹清理）。将使用的其他流行Python库包括simpleITK和pytorch。

## 第6章
是前一章的延续，将重点解决更多图像增强问题，例如使用霍夫变换检测形状、从立体图像计算深度图、对HDR图像进行色调映射以及执行分布式图像处理，并使用流行的Python库（如scikitimage、PIL、opencv-python）中的函数。还有一些使用预训练深度神经网络模型（例如，增强低光照图像、去雾化有雾图像以及使用SRGAN创建高质量超分辨率图像）的高级问题，使用深度学习库如tensorflow、keras和pytorch。

# 第7章
将重点解决流行的人脸图像处理问题，从几个基本问题开始，如人脸检测和面部特征（关键点）检测，然后基于这些概念来解决流行的问题，如人脸变形、换脸和人脸解析。我们还将讨论使用预训练深度学习模型进行年龄/性别检测等问题，并开始使用经典机器学习模型解决人脸识别问题，使用dlib、MTCNN、opencv-python、scikit-learn等库，以及使用keras和Microsoft Cognitive Vision API的预训练深度学习模型进行人脸检测/识别。

# 下载代码包和彩色图片：
请按照以下链接下载本书的**代码包**和**彩色图片**：
[https://rebrand.ly/c718b](https://rebrand.ly/c718b)

# 勘误
我们在BPB Publications对自己的工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为我们的订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进在出版过程中可能出现的任何人为错误。为了让我们保持质量并帮助我们联系到任何可能因任何不可预见的错误而遇到困难的读者，请写信给我们：
[errata@bpbonline.com](mailto:errata@bpbonline.com)

BPB Publications大家庭非常感谢您的支持、建议和反馈。

您知道吗？BPB提供其出版的每本书的电子书版本，有PDF和ePub文件可供选择。您可以在[www.bpbonline.com](http://www.bpbonline.com)升级到电子书版本，作为纸质书的客户，您有权获得电子书副本的折扣。请通过[business@bpbonline.com](mailto:business@bpbonline.com)与我们联系以获取更多详情。

您还可以在BPB阅读一系列免费技术文章，注册各种免费通讯，并获得BPB图书和电子书的独家折扣和优惠。

# BPB正在寻找像您这样的作者
如果您有兴趣成为BPB的作者，请访问[www.bpbonline.com](http://www.bpbonline.com)并立即申请。我们已经与成千上万的开发者和技术专业人士合作，就像您一样，帮助他们与全球技术社区分享他们的见解。您可以提交通用申请，申请我们正在招募作者的特定热门主题，或者提交您自己的想法。

本书的代码包也托管在GitHub上。如果代码有更新，将在现有的GitHub仓库中更新。

我们还有其他来自我们丰富的图书和视频目录的代码包可供查看！请查看它们！

# 盗版
如果您在互联网上以任何形式发现我们作品的任何非法副本，如果您能向我们提供位置地址或网站名称，我们将不胜感激。请通过[business@bpbonline.com](mailto:business@bpbonline.com)与我们联系，并提供指向该材料的链接。

# 如果您有兴趣成为作者
如果您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书的写作，请访问

# 评论
请留下评论。一旦您阅读并使用了本书，为什么不在您购买它的网站上留下评论呢？潜在的读者可以看到并利用您的客观意见来做出购买决策，我们BPB可以了解您对我们产品的看法，我们的作者也可以看到他们对本书的反馈。谢谢！

有关BPB的更多信息，请访问

# 目录
- 1. 基础图像和视频处理
    - 简介
    - 结构
    - 目标
    - 问题
    - 在3D中显示RGB图像颜色通道
    - 视频输入/输出
    - 使用scikit-video读写视频文件
    - 使用OpenCV-Python从摄像头捕获视频并提取帧
    - 实现类似Instagram的哥谭滤镜
    - 哥谭滤镜
    - 使用NumPy interp()函数进行插值
    - 使用不同的Python库探索图像操作
    - 使用scikit-image绘制图像蒙太奇
    - 使用SciPy ndimage模块裁剪/调整图像大小
    - 使用OpenCV-Python绘制轮廓
    - 计算图像中的对象数量
    - 使用PIL将带调色板的PNG图像转换为灰度图
    - 将RGB图像转换为灰度图的不同方法
    - 使用scipy.ndimage旋转图像
    - 使用PIL进行图像差异比较
    - 使用scikit-image将RGB转换为HSV和YUV颜色空间
    - 使用OpenCV-Python调整图像大小
    - 使用scikit-image向图像添加徽标
    - 使用OpenCV-Python通过线性变换和伽马校正改变图像的亮度/对比度
    - 使用OpenCV-Python检测颜色并更改对象颜色

## 2. 更多图像变换与操作

- 简介
- 结构
- 目标
- 问题
- 对图像应用欧几里得和仿射变换
- 二维线性几何变换基础
- 使用scipy.ndimage旋转图像
- 使用NumPy翻转和镜像图像
- 使用scipy.ndimage应用仿射变换
- 使用scikit-image和scipy.ndimage实现图像变换（扭曲/逆扭曲）
- 使用scikit-image warp对图像应用平移
- 使用scikit-image warp实现漩涡变换
- 使用scipy.ndimage实现漩涡变换
- 实现弹性变形
- 使用scikit-image进行单应性图像投影
- 使用OpenCV-Python检测颜色并改变物体颜色
- 在HSV颜色空间中检测Covid-19病毒物体的颜色
- 使用哈希查找重复和相似图像
- 使用imagehash的感知哈希函数（pHash）查找相似图像
- 总结
- 问题
- 关键术语
- 参考文献

## 3. 采样、卷积、离散傅里叶、余弦和小波变换

- 简介
- 结构
- 目标
- 问题
- 傅里叶变换基础
- 采样以增加/减少图像分辨率
- 使用DFT和低通滤波器（LPF）对图像进行上采样。
- 使用高斯滤波器进行抗锯齿下采样
- 在频域使用LPF/陷波滤波器对图像去噪
- 使用陷波滤波器去除周期性噪声
- 使用scipy.fftpack的高斯LPF去除椒盐噪声
- 在频域使用LPF模糊图像
- 不同的模糊核和频域卷积
- 使用scipy.ndimage频域滤波器进行模糊处理
    - 使用fourier_gaussian
    - 使用fourier_uniform
    - 使用fourier_ellipsoid
- 使用scipy.fftpack的高斯模糊LPF
- 使用scipy.signal的fftconvolve在频域对彩色图像进行卷积
- 在频域使用高通滤波器（HPF）进行边缘检测
- 同态滤波器的实现
- 总结
- 问题
- 关键术语
- 参考文献

## 4. 离散余弦/小波变换与反卷积

- 简介
- 结构
- 目标
- 在频域使用相位相关进行模板匹配
- 使用离散余弦变换（DCT）进行图像压缩
- JPEG压缩
- 使用离散余弦变换（DCT）进行图像去噪
- 用于图像去模糊的反卷积
- 模糊检测
- 使用SimpleITK反卷积滤波器进行非盲去模糊
- 使用scikit-image恢复模块函数进行非盲去模糊
- 使用小波进行图像去噪
- 小波基础
- 使用pywt的小波进行图像去噪
- 使用scikit-image恢复的小波进行图像去噪
- 使用小波进行图像融合
- 融合算法
- 使用DCT的安全扩频数字水印
- 总结
- 问题
- 关键术语
- 参考文献

## 5. 图像增强

- 简介
- 结构
- 问题
- 使用PIL进行图像增强滤波以去除噪声和平滑
    - BLUR滤波器去除椒盐噪声
    - 高斯BLUR滤波器去除椒盐噪声
    - 中值滤波器去除椒盐噪声
    - 最大值、最小值和众数滤波器去除图像中的异常值
        - 最小值滤波器
        - 最大值滤波器
        - 众数滤波器
- 对图像逐步应用高斯模糊、中值、众数和最大值滤波器
- 使用反锐化掩模锐化图像
    - 使用scikit-image filters模块
    - 使用PIL ImageFilter模块
- 使用SimpleITK进行拉普拉斯锐化
- 使用opencv-python实现反锐化掩模
- 图像平均以去除随机噪声
- 使用曲率驱动算法进行图像去噪
- 各向异性扩散
- 使用opencv-python进行对比度拉伸/直方图均衡化
- 指纹清理和细节特征提取
    - 使用形态学操作清理指纹
    - 从增强的指纹中提取特征（细节）
- 使用LOG/零交叉、Canny与整体嵌套进行边缘检测
    - 计算图像导数
        - 使用LoG/零交叉
            - Marr-Hildreth (LOG) 算法
        - 使用canny和整体嵌套（基于深度学习模型）
            - Canny边缘检测
            - 整体嵌套边缘检测
- 总结
- 问题
- 关键术语
- 参考文献

## 6. 更多图像增强

- 简介
- 结构
- 问题
- 使用霍夫变换和颜色进行物体检测
    - 使用圆霍夫变换统计图像中的圆形物体
    - 使用渐进概率霍夫变换检测直线
    - 使用广义霍夫变换检测任意形状的物体
    - 在HSV颜色空间中检测彩色物体
- 使用OpenCV-python生成物体显著性图、深度图和色调映射（HDR）
    - 创建物体显著性图
    - 从立体图像创建深度图
    - 色调映射和高动态范围（HDR）成像
- 金字塔融合
    - 构建高斯金字塔
    - 构建拉普拉斯金字塔
    - 仅从拉普拉斯金字塔重建图像
    - 使用金字塔融合图像
- 使用深度学习模型（SRGAN）进行图像超分辨率
- 使用CNN进行低光图像增强
- 使用深度神经网络进行真实图像去雾
- 使用Dask进行分布式图像处理
- 总结
- 问题
- 关键术语
- 参考文献

## 7. 人脸图像处理

- 简介
- 结构
- 目标
- 问题
- 使用dlib、scipy.spatial和opencv-python进行人脸变形
- 使用深度学习模型进行面部关键点检测
    - 使用Keras进行面部关键点检测
    - 使用MTCNN进行面部关键点检测
- 实现人脸交换
- 实现人脸解析
- 使用FisherFaces进行人脸识别
- 使用opencv-python的局部二值模式直方图（LBPH）进行人脸识别
- 使用Microsoft Cognitive Vision API进行人脸检测和识别
- 总结
- 问题
- 关键术语
- 参考文献

## 索引

# 第1章

# 基础图像与视频处理

### 简介

图像处理是指使用计算机上的算法和代码对图像进行自动处理、操作、分析和解释。视频处理是图像处理的一个特例，通常使用视频滤波器，其输入和输出信号是视频文件或视频流。图像和视频处理在科学技术的许多学科和领域都有应用，例如电视、摄影、机器人、遥感、医学诊断（CT扫描/X射线/MRI）和工业检测。像Facebook和Instagram这样的社交网络网站，我们日常生活中已经习以为常，每天上传大量图像/视频，是需要使用/创新许多图像/视频处理算法来处理我们上传的图像/视频的典型行业例子。

在本章中，我们将解决一些初始的图像和视频处理问题，这些问题将帮助我们理解图像和视频处理的基本概念。在我们开始处理/分析图像/视频之前，我们需要能够使用合适的数据结构将图像加载到内存中，并且能够将处理后的图像/视频保存回磁盘。同样重要的是能够在计算机屏幕上可视化（绘制）图像（以立即查看图像处理算法对图像的影响）。通常，图像/视频在用于某些复杂图像/视频处理算法（例如分类或分割，你将在后续章节中了解更多）；一些变换/操作技术（例如调整大小/裁剪/改变亮度和对比度）非常有用。同样，作为后处理步骤，我们可能需要应用一些图像/视频操作/变换技术来获得所需的输出。通过图像变换和操作，我们还可以增强图像的外观（例如，通过应用滤镜）。

在本章中，你将学习如何使用不同的Python库进行基本的图像/视频处理、操作和变换。我们将首先通过3D可视化来展示RGB图像的三个通道。接下来，我们将演示如何从摄像头捕获视频并提取帧。然后，我们将展示如何实现类似Instagram的**Gotham**滤镜。最后，我们将探讨以下几个图像操作问题，并了解如何使用Python库解决它们：

-   绘制图像蒙太奇、裁剪/调整图像大小以及绘制轮廓
-   将带调色板的PNG图像转换为灰度图
-   旋转图像并将RGB转换为YUV颜色空间（使用scipy和scikit-image）

### 结构

本章组织如下：

-   目标
-   问题
-   以3D方式显示RGB图像颜色通道
-   视频I/O
-   读写视频文件
-   **使用OpenCV-Python**从摄像头捕获视频并提取帧
-   实现类似Instagram的Gotham滤镜
-   探索图像操作（使用PIL和scipy）
-   使用scikit-image绘制图像蒙太奇
-   使用SciPy ndimage模块裁剪/调整图像大小
-   使用OpenCV-Python绘制轮廓
-   图像中的物体计数
-   使用PIL将带调色板的PNG图像转换为灰度图
-   将RGB图像转换为灰度图的不同方法
-   使用scipy.ndimage旋转图像
-   使用PIL进行图像差异比较
-   使用scikit-image将RGB转换为HSV和YUV颜色空间
-   使用OpenCV-Python调整图像大小
-   使用scikit-image为图像添加徽标
-   使用OpenCV-Python通过线性变换和伽马校正改变图像的亮度/对比度
-   使用OpenCV-Python检测颜色并改变物体颜色
-   使用接缝裁剪移除物体
-   创建微缩模型效果

## 总结

## 问题

## 关键术语

### 参考文献

### 目标

学习本章后，你应该能够：

-   理解Python中的图像/视频存储和数据结构
-   使用不同的Python库进行图像/视频文件I/O
-   编写Python代码进行基本的图像/视频操作

## 问题

## 以3D方式显示RGB图像颜色通道

能够将图像概念化为一个函数并对其进行可视化，以理解其内容并进行进一步分析/处理，这非常有用。灰度图像可以看作是像素位置（$x$, $y$）的二维函数$f(x, y)$，该函数将每个像素映射到其对应的灰度级（例如，[0,255]范围内的整数或等效的[0,1]范围内的浮点数），即：

$f : (x, y) \rightarrow R$

对于RGB图像，有三个这样的函数，可以表示为：

$R(x, y), G(x, y) \text{ 和 } B(x, y)$

分别对应于$R$、$G$和$B$通道。matplotlib库的3D绘图函数可用于绘制这些函数中的每一个。以下Python代码展示了如何在3D中分别绘制RGB通道。

你需要遵循以下步骤：

首先，使用以下代码导入所有必需的包。要读取图像，我们需要scikit-image库的io模块中的imread()函数。对于数组操作，我们需要numpy（因为图像被加载为numpy数组）。要显示图像，我们将使用matplotlib.pylab模块的函数。对于3D绘图，我们需要mpl_toolkits库的mplot3d模块。matplotlib库的其余模块也是绘图所必需的。要在notebook中使用matplotlib显示图像，我们需要使用`%matplotlib inline`——这仅用于显示目的（非交互式/可缩放）。

```python
# 仅在你不是从jupyter notebook运行此代码时注释下一行
%matplotlib inline
from skimage.io import imread
import numpy as np
import matplotlib.pylab as plt
from mpl_toolkits.mplot3d import Axes3D
from matplotlib import cm
from matplotlib.ticker import LinearLocator, FormatStrFormatter
```

接下来，让我们实现一个名为`plot_3d()`的函数，用于绘制某个通道的像素值。它使用`plot_surface()`函数，这是3D绘图的关键函数。根据Matplotlib的文档，我们可以找到关于此函数的以下信息：

```python
Axes3D.plot_surface(X, Y, Z, *args, **kwargs)
创建一个曲面图。
```

从以下代码片段可以看出，Y轴和Z轴分别用于显示图像上的水平轴和垂直轴，而X轴用于显示图像的深度。注意X和Z必须具有相同的维度。`cmap`是用于显示像素不同值的颜色映射，如下所示：

```python
def plot_3d(X, Y, Z, cmap='Reds', title=''):
    """
    此函数绘制通道的3D可视化图
    它显示所有x,y值的(x, y, f(x,y))
    """

    fig = plt.figure(figsize=(15,15))
    ax = fig.gca(projection='3d')

    surf = ax.plot_surface(X, Y, Z, cmap=cmap, linewidth=0,
                           antialiased=False, rstride=2, cstride=2, alpha=0.5)
    ax.xaxis.set_major_locator(LinearLocator(10))
    ax.xaxis.set_major_formatter(FormatStrFormatter('%.02f'))
    ax.view_init(elev=10., azim=5)
    ax.set_title(title, size=20)
    plt.show()
```

让我们首先使用scikit-image库的io模块的`imread()`函数从磁盘读取Lena RGB图像并将其加载到内存中；该函数的描述如下所示：

```python
skimage.io.imread(fname, as_gray=False, plugin=None, flatten=None, **plugin_args)
从文件加载图像。
```

```python
im = imread('images/Img_01_01.jpg')
```

然后，使用Numpy的`arange()`和`meshgrid()`函数创建像素坐标的二维网格（X,Y），如下所示：

```python
Y = np.arange(im.shape[0])
X = np.arange(im.shape[1])
X, Y = np.meshgrid(X, Y)
```

最后，将图像的红色、绿色和蓝色通道分别赋值给变量Z1、Z2和Z3。这些通道使用`plot_3d()`函数以3D方式显示，如下所示：

```python
Z1 = im[...,0]
Z2 = im[...,1]
Z3 = im[...,2]
```

现在，让我们以3D方式可视化图像。以下代码块展示了如何使用前面的函数可视化Lena RGB图像的颜色通道。

你需要使用Z轴作为深度轴，并且Y轴的值从图像高度中减去，只是为了将坐标从左上角移到左中心（否则图像会显得上下颠倒）。

首先使用函数`plot_3d()`可视化红色通道，如下所示：

```python
# 分别绘制图像R、G、B通道的3D可视化图
plot_3d(Z1, X, im.shape[1]-Y, cmap='Reds', title='3D plot for the Red Channel')
```

下图显示了红色通道的3D图：

# 红色通道的3D图

![](img/153f6c46a9f2922da974216665473a78_39_0.png)

再次使用函数`plot_3d()`，这次可视化输入Lena图像的绿色通道，如下所示：

```python
plot_3d(Z2, X, im.shape[1]-Y, cmap='Greens', title='3D plot for the Green Channel')
```

下图显示了绿色通道的3D图：

# 绿色通道的3D图

![](img/153f6c46a9f2922da974216665473a78_40_0.png)

最后，可视化蓝色通道，如下所示：

```python
plot_3d(Z3, X, im.shape[1]-Y, cmap='Blues', title='3D plot for the Blue Channel')
```

下图显示了蓝色通道的3D图：

## 蓝色通道的3D图

![](img/153f6c46a9f2922da974216665473a78_41_0.png)

从前面的图中可以看出，随着每个通道中颜色深度的变化，3D图看起来就像原始的2D图像。现在，作为练习，请你在scikit-image文档中搜索将图像保存到磁盘的函数。

## 视频输入/输出

理解视频是什么、如何进行视频输入/输出，以及如何可视化特定帧以进行进一步分析/处理，这非常有用。视频是一系列图像（也称为帧）以指定的帧率（例如24 fps）按顺序播放。因此，如果你添加另一个维度（即图像播放的时间实例序列），你就得到了视频。

在本节中，我们将演示如何使用Python库函数进行视频输入/输出。首先，为了读取/写入视频，我们将使用scikit-video库的io模块中的函数，并且还将显示从视频中提取的一些帧。接下来，为了从摄像头读取图像，我们将使用opencv-python库的VideoCapture()函数。

## 使用scikit-video读取/写入视频文件

在本节中，我们将首先学习如何使用scikit-video库函数从磁盘加载视频。该库在底层使用FFmpeg软件进行视频输入/输出，因此本节中演示的代码块只有在首先安装了**FFmpeg**，然后安装了scikit-video，以便scikit-video能找到FFmpeg安装的情况下才能工作（请参阅[http://ffmpeg.org/](http://ffmpeg.org/)）。你需要按照以下步骤执行视频输入/输出。

让我们从使用以下代码片段导入所有必需的包开始：

```python
import skvideo.io
import numpy as np
import matplotlib.pylab as plt
```

以下代码片段展示了如何使用FFmpegReader()函数从磁盘读取视频文件（电影*蜘蛛侠3*预告片的一部分），并随机显示视频中的一些帧（图像）。来自文档的FFmpegReader()函数的相关部分如下所示：

```
skvideo.io.FFmpegReader(*args, **kwargs)
Reads frames using FFmpeg
```

随机选择四帧（使用NumPy的`random.choice()`函数），并仅显示这些帧，如下所示：

```python
plt.figure(figsize=(20,10))
# 遍历帧并显示几帧
frame_list = np.random.choice(num_frames, 4)
i, j = 0, 1

for frame in reader.nextFrame():
    if i in frame_list:
        plt.subplot(2,2,j)
        plt.imshow(frame)
        plt.title("Frame {}".format(i), size=20)
        plt.axis('off')
        j += 1
    i += 1
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_45_0.png)

![](img/153f6c46a9f2922da974216665473a78_45_1.png)

![](img/153f6c46a9f2922da974216665473a78_45_2.png)

![](img/153f6c46a9f2922da974216665473a78_45_3.png)

该视频取自YouTube上《蜘蛛侠3》（2007）的预告片，类似这个：[https://www.youtube.com/watch?v=wPosLpgMtTY](https://www.youtube.com/watch?v=wPosLpgMtTY)（这是我几年前使用的那个确切视频，现在我在YouTube上找不到了）。

**二值图像处理**通常是图像处理系统的主要任务之一（例如，形态学图像处理算法通常需要一个二值输入图像作为起点）。

要计算一个二值图像（即，一个只有两个不同灰度值的图像，例如黑色和白色），最简单的方法是使用阈值（高于该阈值的所有像素将为白色，低于该阈值的所有像素将为黑色）。

以下代码块展示了如何对来自前述视频的帧进行阈值处理（使用`filter`模块中的`threshold_otsu()`函数；我们将在本书下一部分的分割章节中详细描述此函数；目前，让我们假设它是一个将灰度图像转换为二值图像的黑盒函数）。

对每个颜色通道应用阈值处理，以从图像帧获得二值帧。

使用`FFmpegWriter()`函数，通过按以下代码片段所示的相同顺序累积二值帧来保存二值视频。

```python
from skimage.color import rgb2gray
from skimage.filters import threshold_otsu

writer = skvideo.io.FFmpegWriter("images/spiderman_binary.mp4",
                                outputdict={})

for frame in skvideo.io.vreader("images/Vid_01_01.mp4"):
    frame = rgb2gray(frame)
    thresh = threshold_otsu(frame)
    binary = np.zeros((frame.shape[0], frame.shape[1], 3),
                      dtype=np.uint8)
    binary[...,0] = binary[...,1] = binary[...,2] = 255*(frame >
                                                          thresh).astype(np.uint8)
    writer.writeFrame(binary)
writer.close()
```

现在，使用以下代码片段读取你刚刚保存的二值视频，然后显示几帧随机帧（就像你上次做的那样），如下所示：

```python
plt.figure(figsize=(20,10))
# 遍历帧并显示几帧
reader = skvideo.io.FFmpegReader("images/spiderman_binary.mp4")
num_frames, height, width, num_channels = reader.getShape()
frame_list = np.random.choice(num_frames, 4)
i, j = 0, 1
for frame in reader.nextFrame():
    if i in frame_list:
        plt.subplot(2,2,j)
        plt.imshow(frame)
        plt.title("Frame {}".format(i), size=20)
        plt.axis('off')
        j += 1
    i += 1
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_48_0.png)

![](img/153f6c46a9f2922da974216665473a78_48_1.png)

![](img/153f6c46a9f2922da974216665473a78_48_2.png)

![](img/153f6c46a9f2922da974216665473a78_48_3.png)

## 使用OpenCV-Python从摄像头捕获视频并提取帧

在这个问题中，你将学习如何使用`cv2`库捕获视频并提取帧。这次我们将捕获用摄像头录制的视频（实时流），例如笔记本电脑的内置摄像头。

请遵循以下步骤：

首先导入所需的库。

如果你使用的是Jupyter notebook，这次使用`%matplotlib notebook`，以获得一个可缩放和可调整大小的notebook，最适合进行交互式工作，如下所示：

```python
# 仅当你不是在jupyter notebook中运行此代码时才注释下一行
# %matplotlib notebook
import cv2
import matplotlib.pyplot as plt
```

正如OpenCV文档中所解释的，要捕获视频，我们需要创建一个`VideoCapture`对象。它的参数可以是设备索引或视频文件的名称。

设备索引只是指定哪个摄像头的数字。通常，一台摄像头连接到计算机，因此只需传递`0`作为参数即可工作（我们可以通过传递`1`来选择第二台摄像头，依此类推）。

你可以使用`isOpened()`方法检查`VideoCapture`对象是否正确初始化（检查它是否返回true）。如果返回true，那么我们可以使用`read()`函数读取第一帧（以及所有后续帧），如下代码块所示。

`read()`函数是从设备捕获数据最方便的方法，它返回刚刚抓取的帧。如果没有抓取到帧（摄像头已断开连接，或者视频文件中没有更多帧），该方法返回false，函数返回一个空图像。

在以下代码片段中，布尔变量`is_capturing`保存是否可以抓取帧，如下所示：

```python
vc = cv2.VideoCapture(0)
plt.ion()
if vc.isOpened(): # 尝试获取第一帧
    is_capturing, frame = vc.read()
    webcam_preview = plt.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
else:
    is_capturing = False
```

一旦第一帧被正确读取，我们就可以在`while`循环中逐帧捕获，条件是是否仍能捕获帧。

以下代码块展示了如何捕获前十帧。

最后，不要忘记在`VideoCapture`对象上调用`release()`函数。

还要注意，OpenCV使用BGR颜色格式，要以真实的RGB颜色显示帧，我们必须使用转换函数`cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)`，如下所示：

```python
# 捕获10帧
frame_index = 1
while is_capturing:
    if frame_index > 10: break
    is_capturing, frame = vc.read()
    image = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB) # 使蓝色图像看起来是真实颜色
    webcam_preview.set_data(image)
    plt.title('Frame {o:d} '.format(frame_index))
    plt.draw()
    frame_index += 1
    try: # 避免由'plt.pause'引起的NotImplementedError
        plt.pause(2)
    except Exception:
        pass
vc.release()
```

如果你的计算机上连接的摄像头设备工作正常，当你运行前面的代码片段时，你应该会在帧中看到你自己的图像。

`cv2.VideoCapture()`函数也可以用于从磁盘读取视频文件，`cv2.VideoWriter()`可以用于将视频文件保存到磁盘。请自行探索这些函数。

## 实现类似Instagram的哥谭滤镜

在本节中，你将学习实现一个类似*Instagram*使用的滤镜，用于增强上传到该网站的图像。下图显示了我们希望通过实现类似Instagram的滤镜来增强的输入图像：

![](img/153f6c46a9f2922da974216665473a78_53_0.png)

## 哥谭滤镜

哥谭滤镜的计算如下（步骤取自对图像应用以下操作：相应的Python代码以及输入和输出图像随操作一起显示（使用以下输入图像）。

让我们从导入所需的库开始。在这个问题中，我们将使用PIL库进行图像处理函数，如下所示：

```python
from PIL import Image
import numpy as np
import matplotlib.pylab as plt
```

```python
im = Image.open('images/Img_01_03.jpg') # 假设像素值在[0,255]范围内
print(np.max(im))
# 255
```

哥谭滤镜有以下步骤需要实现：

首先，需要对输入图像应用中间调红色对比度增强，这是使用NumPy的`interp()`函数完成的，该函数用于实现通道插值。让我们首先了解NumPy插值在一维情况下是如何工作的。以下代码片段说明了这个概念。

## 使用 NumPy interp() 函数进行插值

根据 NumPy 文档，我们得到关于 interp() 函数的以下信息：

```
numpy.interp(x, left=None, right=None, period=None)
```

一维线性插值。返回给定离散数据点函数的一维分段线性插值器，在

![](img/153f6c46a9f2922da974216665473a78_56_0.png)

处求值。

假设我们想要（线性地）插值余弦函数在区间 [0, 2π] 上的值，起始点是函数在该区间内仅提供的十个参考点的实际值。我们可以使用 interp() 函数来计算函数在其余点的值，从给定点的函数值开始，然后应用线性插值。以下代码展示了如何操作。橙色的分段线性曲线显示了由 interp() 函数估计的值，绿色曲线显示了原始的余弦曲线。可以看出，interp() 函数在新点上计算出了函数值的合理估计：

```
# 参考点
x_p = np.linspace(0, 2*np.pi, 10) # 在区间 [0, 2π] 内生成10个均匀间隔的点（数字）序列
# 参考点处的真实值
y_p = np.cos(x_p)
# 测试点
x = np.linspace(0, 2*np.pi, 50) # 在区间 [0, 2π] 内生成50个均匀间隔的测试点（数字）序列
# 所有点处的真实值
y = np.cos(x)
# 所有测试点处的插值
y_interp = np.interp(x, x_p, y_p)
# 现在绘图
plt.figure(figsize=(20,10))
plt.plot(x_p, y_p, 'o', label='参考点')
plt.plot(x, y_interp, '-x', label='插值')
plt.plot(x, y, '--', label='真实值')
plt.legend(prop={'size': 16})
plt.show()
```

考虑以下图表：

![](img/153f6c46a9f2922da974216665473a78_58_0.png)

前面的概念可以类似地用于使用 interp() 函数计算 R（红）通道的通道插值值，这是实现第一步所要求的。图像的红色通道本质上是一个二维数组（矩阵），因此在将函数应用于通道之前，你需要执行以下操作：

首先，将二维数组展平为一维数组（使用 NumPy 的 ravel() 函数）

然后，使用 interp() 函数应用通道插值，以及

最后，将一维数组重塑回图像矩阵（使用 NumPy 的 reshape 函数）。

以下代码块展示了如何使用 np.interp() 函数通过11个参考点（通过指定这些点处的旧值和新红色通道值）来拉伸红色通道直方图：

```
r, g, b = im.split() # 将通道分离为红、绿、蓝
r_old = np.linspace(0,255,11) # 参考点
r_new = [0., 12.75, 25.5, 51., 76.5, 127.5, 178.5, 204., 229.5, 242.25, 255.] # 参考点处的新值
```

```
# 使用插值拉伸红色通道直方图，并获取每个像素的新红色通道值
r1 = Image.fromarray((np.reshape(np.interp(np.array(r).ravel(), r_old, r_new), (im.height, im.width))).astype(np.uint8), mode='L')
```

现在，绘制图像及其红色通道直方图如下：

```
# 使用2x2子图绘图
plt.figure(figsize=(20,15))
plt.subplot(221)
plt.imshow(im)
plt.title('原始图像', size=20)
plt.axis('off')
plt.subplot(222)
im1 = Image.merge('RGB', (r1, g, b))
plt.imshow(im1)
plt.axis('off')
plt.title('红色通道插值后', size=20)
plt.subplot(223)
plt.hist(np.array(r).ravel(), normed=True)
plt.subplot(224)
plt.hist(np.array(r1).ravel(), normed=True)
plt.show()
```

以下图像显示了原始图像和红色通道插值后的图像：

![](img/153f6c46a9f2922da974216665473a78_60_0.png)

![](img/153f6c46a9f2922da974216665473a78_60_1.png)

![](img/153f6c46a9f2922da974216665473a78_60_2.png)

![](img/153f6c46a9f2922da974216665473a78_60_3.png)

使用以下 Python 代码使黑色部分稍微偏蓝。可以看出，蓝色值增加了 7.65，并且使用了函数 np.clip() 来确保新值保持在 0 到 255 之间，如下所示：

```
plt.figure(figsize=(20,10))
plt.subplot(121)
plt.imshow(im1)
plt.title('上一张图像', size=20)
plt.axis('off')
b1 = Image.fromarray(np.clip(np.array(b) + 7.65, 0,
255).astype(np.uint8))
im1 = Image.merge('RGB', (r1, g, b1))
plt.subplot(122)
plt.imshow(im1)
plt.axis('off')
plt.title('变换后', size=20)

plt.tight_layout()
plt.show()
```

以下图像显示了上一张图像和变换后的图像：

![](img/153f6c46a9f2922da974216665473a78_61_0.png)

![](img/153f6c46a9f2922da974216665473a78_61_1.png)

使用以下 Python 代码执行轻微的锐化。使用了 PIL 库 ImageEnhance 类的 enhance() 方法（使用增强因子来锐化图像）。根据 PIL 文档，我们得到以下信息：

```
class PIL.ImageEnhance.Sharpness(image)
此类可用于调整图像的锐度。
```

| image. |
| --- |
| image. image. image. image. |
| image. image. image. image. |
| image. image. image. image. |

matplotlib 库的 pylab 模块用于绘图。subplot() 函数的 Matplotlib 文档部分如下：

```
subplot(nrows, ncols, index, **kwargs)
```

向当前图形添加一个子图。

例如，plt.subplot(121) 创建一个一行两列的子图，并使用第1个（左）列索引进行绘图。函数 imshow() 显示以下图像：

```
from PIL.ImageEnhance import Sharpness
plt.figure(figsize=(20,10))
plt.subplot(121)
plt.imshow(im1)
plt.title('上一张图像', size=20)
plt.axis('off')
im2 = Sharpness(im1).enhance(3.0)
plt.subplot(122)
plt.imshow(im2)
plt.axis('off')
plt.title('变换后', size=20)
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_63_0.png)

提升低中间调的蓝色通道

降低高中间调的蓝色通道，使用以下 Python 代码再次使用通道插值完成，但这次是在 RGB 图像的蓝色通道上进行，如下所示：

```
blue_old = np.linspace(0,255,17) # 参考点处的像素值
blue_new = [0., 11.985, 30.09, 64.005, 81.09, 99.96, 107.1, 111.945,
121.125, 143.055, 147.9, 159.885, 171.105, 186.915, 215.985, 235.875,
255.] # 参考点处的新像素值
# 现在执行蓝色通道插值
b2 = Image.fromarray((np.reshape(np.interp(np.array(b1).ravel(),
blue_old, blue_new), (im.height, im.width))).astype(np.uint8),
mode='L')
```

现在，绘制图像及其蓝色通道直方图如下：

```
plt.figure(figsize=(20,15))
plt.subplot(221)
plt.imshow(im2)
plt.title('上一张图像', size=20)
plt.axis('off')
plt.subplot(222)
im3 = Image.merge('RGB', (r1, g, b2))
plt.imshow(im3)
plt.axis('off')
plt.title('蓝色通道插值后', size=20)
plt.subplot(223)
plt.hist(np.array(b1).ravel(), normed=True)
plt.subplot(224)
plt.hist(np.array(b2).ravel(), normed=True)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_65_0.png)

![](img/153f6c46a9f2922da974216665473a78_65_1.png)

![](img/153f6c46a9f2922da974216665473a78_65_2.png)

![](img/153f6c46a9f2922da974216665473a78_65_3.png)

下图显示了应用 Gotham 滤镜后生成的最终输出图像：

```
plt.figure(figsize=(20,15))
plt.imshow(im3)
plt.axis('off')
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_66_0.png)

## 使用不同的 Python 库探索图像操作

在本节中，你将学习实现一些图像操作/变换/可视化技术，这些技术本身非常有用，并且也经常作为更复杂图像处理任务的基本预处理/后处理步骤。

## 使用 scikit-image 绘制图像蒙太奇

在这个问题中，你将学习如何向图像添加随机噪声（具有不同的方差）以创建噪声图像，然后创建图像的蒙太奇。

你需要执行以下步骤：

让我们从使用以下代码片段导入所需的库/模块/函数开始。同时，使用 skimage.imread() 读取老虎的输入 RGB 图像，如下所示：

```
from skimage.io import imread
from skimage.util import random_noise, montage
import matplotlib.pylab as plt
import numpy as np
im = imread("images/Img_01_04.jpg")
```

现在，使用 scikit-image 模块的函数 random_noise() 通过添加具有给定方差的高斯随机噪声从输入图像创建噪声图像。根据 scikit-image 文档，我们得到关于该函数的以下信息：

```
skimage.util.random_noise(image, mode='gaussian', seed=None,
clip=True, **kwargs)
```

使用前面的函数，通过向输入图像添加不同方差的随机高斯噪声来生成带噪图像。

使用NumPy函数生成九个不同的σ值，范围从0到1（按值递增顺序），如下代码片段所示：

```python
sigmas = np.linspace(0, 1, 9) # create 9 standard deviation values
# in the increasing order starting from 0 to 1
noisy_images = np.zeros((9, im.shape[0], im.shape[1], im.shape[2]))
for i in range(len(sigmas)):
    noisy_images[i,:,:,:] = random_noise(im, var=sigmas[i]**2) # add
    # Gaussian random
    # noise to image with different sigma values
```

使用scikit-image util模块的`montage()`函数创建带噪图像的拼贴图，代码如下。`montage()`函数接收带噪图像的ndarray，并以网格形式显示图像。以下摘自scikit-image文档的内容描述了该函数的输入/输出参数：

```python
skimage.util.montage(images, fill='mean', rescale_intensity=False,
                     grid_shape=None, padding_width=0,
                     multichannel=False)
```

创建多个单通道或多通道图像的拼贴图。

## 噪声拼接图

```python
plt.imshow(noisy_images_montage)
plt.title('Noisy montage', size=30)
plt.axis('off')
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_71_0.png)

## 使用 SciPy ndimage 模块裁剪/调整图像大小

调整图像大小/裁剪图像是一项重要的预处理任务（例如，对于深度学习模型）。在本问题中，你将学习如何使用 `scipy.ndimage` 模块中的 `zoom()` 函数来放大图像，然后如何使用 NumPy ndarray 切片来裁剪图像的一部分，从杜尔迦女神的输入图像开始。你需要遵循以下步骤：

让我们首先使用以下代码片段从相应的 Python 库模块中导入所需的函数：

```python
from scipy import ndimage
import matplotlib.pyplot as plt
from skimage.io import imread
```

读取输入图像，并使用以下代码块中的 `scipy.ndimage.zoom()` 函数来放大图像。

让我们首先理解 `zoom()` 函数。下一节摘自 SciPy 文档，描述了 `zoom()` 函数的参数如下：

```python
scipy.ndimage.zoom(input, zoom, output=None, order=3,
mode='constant', cval=0.0, prefilter=True)
Zoom an array, using spline interpolation of the requested order.
```

使用函数的 "nearest" 模式，这意味着输入将通过复制最后一个像素来扩展。

从以下代码块可以看出，我们可以为每个轴单独指定缩放因子，并且由于我们不想缩放颜色通道，因此该通道的样条插值阶数指定为 1，而宽度和高度维度的缩放因子指定为 2，如下所示：

```python
im = imread('images/Img_01_05.jpg') / 255
zoomed_im = ndimage.zoom(im, (2,2,1), mode='nearest', order=1)
# no zoom on color channel,
# order of the spline interpolation = 1
print(im.shape, zoomed_im.shape)
# (320, 475, 3) (640, 950, 3)
```

最后，使用以下代码块显示原始图像和裁剪了部分图像的放大版本（使用 NumPy ndarray 切片）：

```python
plt.figure(figsize=(20,10))
plt.subplot(121)

plt.imshow(im)
plt.title('Original Image', size=25)
plt.subplot(122)
plt.imshow(zoomed_im[125:325,375:550,:]) # crop the enlarged face
plt.title('Zoomed and Cropped Image', size=25)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_74_0.png)

![](img/153f6c46a9f2922da974216665473a78_74_1.png)

## 使用 OpenCV-Python 绘制轮廓

轮廓可以简单地解释为连接所有连续点（沿边界）的曲线，这些点具有相同的颜色或强度。轮廓是形状分析和目标检测与识别的有用工具。为了获得更好的准确性，建议使用二值图像来查找轮廓。因此，在查找轮廓之前，需要对图像应用阈值处理或 Canny 边缘检测。来自 cv2 文档的这两个函数的输入参数解释如下：

```python
cv2.threshold(img, thresh, maxval, type)
```

对图像应用固定级别阈值以创建二值图像。

```python
Canny(img, threshold1, threshold2, apertureSize = 3, L2gradient = false)
```

使用 Canny 算法在图像中查找边缘。

从前面的代码可以看出，`Canny()` 函数接受输入灰度图像以及双（低和高）滞后阈值作为输入。其思想是，像素值 > 最大阈值的像素将被视为强边缘像素，而像素值介于最小阈值和最大阈值之间的像素将被视为弱边缘像素。

强边缘将包含在边缘图中，而弱边缘将包含在边缘图中，当且仅当它们与强边缘相连时，如下图所示：

![](img/153f6c46a9f2922da974216665473a78_77_0.png)

通常，上限阈值选择为下限阈值的 1.5-2 倍。

以下代码展示了如何使用 `findContours()` 函数计算灰度爱因斯坦图像的轮廓。首先，使用前面两个函数将图像转换为二值图像，然后计算轮廓。另外，我们需要记住，使用 cv2 查找轮廓就像从黑色背景中查找白色物体；要查找的物体应该是白色的，背景应该是黑色的。`findContours()` 函数接受三个参数；来自 cv2 文档的输入参数/返回值解释如下：

```python
cv2.findContours(img, mode, method)
Finds contours in a binary image.
```

以下是需要遵循的步骤：

首先，导入所需的库。使用 OpenCV-Python 的 `imread()` 函数从磁盘读取输入的爱因斯坦图像。OpenCV 以 BGR 格式存储 RGB 图像；为了使用 matplotlib.pylab 模块正确显示它，我们需要在绘制图像之前使用 `cv2.cvtColor()` 函数将其转换为 RGB 格式，如下所示：

```python
import cv2
import numpy as np
import matplotlib.pylab as plt
image = cv2.imread("images/Img_01_06.jpg")
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB) # convert from cv2 BGR to matplotlib RGB
```

将图像转换为灰度，并使用具有适当滞后阈值的 Canny 边缘检测器来查找图像中的边缘。从二值边缘图像中查找轮廓，如下所示：

```python
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
edged = cv2.Canny(gray, 125, 250)
contours_edged, _ = cv2.findContours(edged, cv2.RETR_TREE,
cv2.CHAIN_APPROX_SIMPLE)
print("Number of Contours found with Canny edges = " + str(len(contours_edged)))
# 967
```

使用 Canny 边缘找到的轮廓数 = 967

使用阈值处理从灰度图像计算二值图像。从阈值处理后的图像中查找轮廓，如下所示：

```python
ret, thresh = cv2.threshold(gray, 127, 255, 0)
contours_thresh, _ = cv2.findContours(thresh, cv2.RETR_EXTERNAL,
cv2.CHAIN_APPROX_NONE)
print("Number of Contours found with threshold = " +
str(len(contours_thresh)))
# 640
```

使用阈值找到的轮廓数 = 640

使用 matplotlib.pylab 模块的 `imshow()` 函数显示原始图像、阈值处理后的图像和轮廓图像，如下所示：

```python
plt.figure(figsize=(20,15))
plt.subplot(221), plt.imshow(image), plt.title('Original Image',
size=20), plt.axis('off')
plt.subplot(222), plt.imshow(thresh, cmap='gray'), plt.title
('Threshold Image', size=20), plt.axis('off')

plt.subplot(223), plt.imshow(edged, cmap='gray'), plt.title('Canny
Edges Image', size=20), plt.axis('off')
plt.subplot(224), plt.imshow(cv2.drawContours(np.copy(image),
contours_thresh, -1, (0,255,0), 3))
plt.title('Contour Lines with Threshold Image', size=20), plt.axis
('off')
# (Text(0.5, 1.0, 'Contour Lines with Threshold Image'), (-0.5,
# 639.5, 479.5, -0.5))
```

## 前500条带Canny边缘的轮廓线

![](img/153f6c46a9f2922da974216665473a78_81_0.png)

现在，让我们来看一个计算轮廓的重要应用。

## 图像中的物体计数

现在，你将使用OpenCV-Python的`findContours()`函数来计算图像中的物体数量。以下示例展示了如何从输入图像中计数孟加拉字母。需要遵循以下步骤：

导入所需的库。将图像转换为灰度图，并使用Canny边缘检测器通过cv2函数`Canny()`来查找图像中的边缘，如下所示：

```
import cv2
import numpy as np
import matplotlib.pylab as plt
image = cv2.imread('images/Img_01_12.jpg')
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
edged = cv2.Canny(gray, 75, 150)
```

使用形态学闭运算（`morphologyEx()`函数）来移除图像中的小孔洞，如下所示：

```
thresh = cv2.threshold(gray, 215, 255, cv2.THRESH_BINARY_INV)[1]
kernel = np.ones((2,2),np.uint8)
thresh = cv2.morphologyEx(thresh, cv2.MORPH_CLOSE, kernel)
```

最后，使用`findContours()`函数查找所有物体周围的轮廓，并使用`drawContours()`函数迭代地绘制它们，如下所示：

```
# 查找阈值图像中前景物体的轮廓（即轮廓线）

_, cnts, _ = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)
output = image.copy()

# 遍历轮廓
for c in cnts:
    # 在输出图像上绘制每个轮廓，使用3像素厚的红色轮廓线，
    # 然后一次显示一个输出轮廓
    cv2.drawContours(output, [c], -1, (0, 0, 255), 2)
```

使用以下代码块绘制原始图像、二值图像和输出图像：

```
text = "Found {} objects".format(len(cnts))
cv2.putText(output, text, (50, 220), cv2.FONT_HERSHEY_SIMPLEX,
    0.5, (0, 0, 255), 2)
plt.figure(figsize=(20,7))
plt.subplot(131), plt.imshow(cv2.cvtColor(image,
    cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('Original image',
    size=20)
plt.subplot(132), plt.imshow(thresh, cmap='gray'), plt.axis('off'),
    plt.title('Binary image', size=20)
plt.subplot(133), plt.imshow(cv2.cvtColor(output,
    cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('Counting objects',
    size=20)
plt.show()
```

## 原始图像

![](img/153f6c46a9f2922da974216665473a78_84_0.png)

## 二值图像

![](img/153f6c46a9f2922da974216665473a78_84_1.png)

## 物体计数

![](img/153f6c46a9f2922da974216665473a78_84_2.png)

找到15个物体

## 使用PIL将带调色板的PNG图像转换为灰度图

在本节中，你将了解PIL图像模式以及如何将带调色板的PNG彩色图像转换为灰度图像。从以下代码可以看出，最简单的方法是使用`convert()`函数将图像的模式从`P`（使用颜色调色板的图像）转换为`L`（灰度图像）。步骤如下：

首先，导入所需的库，并使用PIL图像类的方法从磁盘读取图像到图像对象中。使用matplotlib.pylab绘制原始PNG图像，如下所示：

```
#简单方法
import numpy as np
from PIL import Image
import matplotlib.pyplot as plt
img = Image.open('images/img_01_07.png')
print(img.mode)
plt.imshow(img)
plt.axis('off')
plt.title('Original Image')
plt.show()
#P
```

## 原始图像

![](img/153f6c46a9f2922da974216665473a78_86_0.png)

接下来，你需要在图像对象上调用`convert()`方法，如以下代码所示。绘制输出图像如下：

```
img = img.convert('RGB').convert('L')
print(img.mode)
plt.imshow(img, cmap='gray')
plt.axis('off')
plt.title('Grayscale Image')
plt.show()
#L
```

## 灰度图像

![](img/153f6c46a9f2922da974216665473a78_88_0.png)

还有另一种将图像转换为灰度图像的复杂方法。这种方式稍微复杂一些，需要更多的代码行。然而，它将阐明PIL中图像存储格式的概念。以下代码片段使用以下步骤来实现：

首先导入所有所需的库，并定义你的`rgb2gray()`函数，用于从RGB彩色图像计算灰度强度值。读取PNG图像并获取颜色调色板，如下所示：

```
img = img.convert('RGB').convert('L')
print(img.mode)
plt.imshow(img, cmap='gray')
plt.axis('off')
plt.title('Grayscale Image')
plt.show()
```

迭代地，使用PIL图像类的`getpixel()`方法计算图像中每个像素值的颜色调色板索引。

使用计算出的索引从调色板中获取每个像素的R、G和B值（它们存储在连续的位置）。

最后，使用`rgb2gray()`函数（你也可以使用scikit-image.color模块中的相同函数）来计算输出像素的灰度值，该像素对应于图像中的相同位置，如下所示：

```
arr = np.zeros((img.height, img.width)) # 用零值初始化输出图像
for i in range(arr.shape[0]):
    for j in range(arr.shape[1]):
        idx = img.getpixel((j,i)) # 获取调色板中像素的索引
```

```
R, G, B = pal[3*idx], pal[3*idx+1], pal[3*idx+2] # 获取像素的R,G,B值
arr[i,j] = rgb2gray(R, G, B) # 转换为灰度
```

绘制输出图像如下：

```
plt.imshow(arr, cmap='gray')
plt.title('Grayscale Image')
plt.axis('off')
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_91_0.png)

## 将RGB图像转换为灰度图的不同方法

在本节中，你将学习实现六种不同的算法，将RGB彩色图像（具有三个颜色通道的3D图像）转换为灰度（2D）图像。算法描述如下，随后是使用你将实现的`rgb2gray()`函数的直接实现：

- 强度算法：将RGB转换为灰度图像的最简单方法是取三个颜色通道的平均值：
- 亮度：该算法旨在匹配人类对亮度的感知，使用RGB通道的加权组合：0.3R + 0.59G + 0.11B。
- 值：通过取RGB通道的最大值计算：max(R, G, B)。
- 光泽度：它是Hue, Lightness, and Saturation (HLS)颜色空间中的L通道。它计算为RGB最大值和最小值的平均值：(1/2)*(max(R,G,B) + min(R,G,B))。
- Lab L：将图像从RGB转换为Lab颜色空间，并提取L（强度）通道。
- RGB R：从RGB图像中提取红色通道（你也可以等效地提取G/B通道）。

以下是需要遵循的步骤：

首先，导入所需的库，并定义你的`rgb2gray()`函数，该函数实现上述六种算法，并为每种算法返回输出灰度图像，如下所示：

```
import numpy as np
from skimage.color import rgb2lab
from skimage.io import imread
import matplotlib.pylab as plt
```

```
def rgb2gray(img):
    gray_images = {}
    gray_images['intensity'] = np.mean(image, axis=2)
    gray_images['luminance'] = np.average(image, axis=2, weights= [0.3, 0.59, 0.11])
    gray_images['value'] = np.max(image, axis=2)
    gray_images['luster'] = (np.max(image, axis=2) + np.min(image, axis=2)) / 2
    gray_images['Lab L'] = rgb2lab(img)[...,0]
    gray_images['RGB R'] = img[...,0]
    return gray_images
```

读取并绘制原始的Ishihara图像（用于色盲测试）如下：

## 使用 scipy.ndimage 旋转图像

有时，我们可能需要将几何变换作为图像处理任务中的预处理步骤。在本节中，你将学习如何使用 `rotate()` 函数来旋转图像，该函数具有以下签名（根据文档，一些重要参数如下）：

```
scipy.ndimage.rotate(img, angle, mode='constant')
```

将图像逆时针旋转指定角度（使用所请求阶数的样条插值）。

以下是需要遵循的步骤：

从相应的 Python 库模块中导入所需的函数。按如下方式读取老虎的彩色输入图像：

```
from scipy.ndimage import rotate
from skimage.io import imread
im = imread('images/Img_01_04.jpg')
```

应用 `scipy.ndimage` 模块中的 `rotate()` 函数，结合旋转角度值（例如，使用 -45 表示顺时针旋转 45 度）来变换输入图像。按照通常的惯例，逆时针旋转用正角度表示，如下所示：

```
im = rotate(im, -45)
plt.figure(figsize=(5,5))
plt.imshow(im)
plt.axis('off') # 停止显示坐标轴
plt.show()
```

## 使用 PIL 计算图像差异

在实践中，我们经常需要计算两张仅有细微差异的图像之间的差异（例如，实现视频压缩的一种方法是存储一帧以及该帧与其他帧的差异，而不是存储所有帧——如果帧之间差异很小，这种技术可以实现高压缩比）。在本问题中，你将学习如何使用 PIL 库函数来计算两张图像的差异图像。请按照以下步骤进行实现：

使用以下代码片段导入所需的模块以开始：

```
from PIL.ImageChops import difference
from PIL import Image
```

使用 Image 模块的 `open()` 函数读取输入图像。

为了计算差异，输入图像必须具有相同的尺寸。调整第二张图像的大小，使其与第一张图像尺寸相同。

你可以使用 `Image.show()` 函数查看输入图像。它们如下图所示：

```
im1 = Image.open("images/Img_01_08.jpg")

im2 = Image.open("images/Img_01_09.jpg").resize((im1.width,
im1.height))
```

我们想要计算第二张图像与第一张图像之间的差异。

使用 PIL ImageChop 模块的 `difference()` 函数来计算两张图像的差异图像，如下代码块所示。

使用 Image 模块的 `save()` 函数保存差异图像，如下所示：

```
difference(im2, im1).show()
difference(im2, im1).save('images/Img_01_16.jpg')
```

下图展示了输出的差异图像的样子。由于第二张输入图像除了额外的飞鸟对象外，与第一张完全相同，因此在差异输出中，除了这些像素外，所有其他像素都是黑色（零值）：

## 使用 scikit-image 将 RGB 转换为 HSV 和 YUV 色彩空间

将图像从一种色彩空间转换到另一种色彩空间非常有用；它在许多不同的算法中都有应用（例如，分割）。在本问题中，你将学习以下内容：

如何使用 `scikit-image.color` 模块的 `rgb2hsv()` 和 `hsv2rgb()` 函数，将彩色图像从 RGB 色彩空间转换为 HSV 色彩空间，以及反向转换。

你还将看到独立改变图像的 h（色调）、s（饱和度）和 v（明度）通道值的影响。

以下代码演示了从 RGB 到 HSV 色彩空间的转换以及反向转换：

让我们首先使用以下代码片段导入所需的库/模块/函数：

```
from skimage.io import imread
from skimage.color import rgb2hsv, hsv2rgb
import numpy as np
import matplotlib.pyplot as plt
```

读取鹦鹉的输入 RGB 彩色图像，并使用 `skimage.rgb2hsv()` 函数将其转换为 HSV 色彩空间。输入图像如下所示：

使用 NumPy 的 `clip()` 函数确保输出像素值在 [0,1] 范围内，如下所示：

```
im = imread("images/Img_01_11.jpg")
im_hsv = np.clip(rgb2hsv(im), 0, 1)
```

绘制原始输入图像，以及变换后图像的 h、s 和 v 通道。

分别改变 h 和 *v* 通道的值，并转换回 RGB 色彩空间，以观察对输出图像的影响。

使用 Matplotlib 的 `subplots_adjust()` 函数调整子图之间的边距和空白（例如，子图之间的水平和垂直间距指定如下：

```
plt.figure(figsize=(20,12))
plt.subplots_adjust(0,0,1,0.925,0.05,0.05)
```

```
plt.gray()
plt.subplot(231), plt.imshow(im_hsv[...,0]), plt.title('h', size= 20),
plt.axis('off')
plt.subplot(232), plt.imshow(im_hsv[...,1]), plt.title('s', size= 20),
plt.axis('off')
plt.subplot(233), plt.imshow(im_hsv[...,2]), plt.title('v', size= 20),
plt.axis('off')
im_hsv_copy = np.copy(im_hsv)
im_hsv[...,0] /= 4
plt.subplot(234), plt.imshow(np.clip(hsv2rgb(im_hsv), 0, 1)),
plt.title('original image with h=h/4', size=20), plt.axis('off')
im_hsv = im_hsv_copy
im_hsv[...,1] /= 3
plt.subplot(235), plt.imshow(np.clip(hsv2rgb(im_hsv), 0, 1)),
plt.title('original image with s=s/3', size=20), plt.axis('off')
im_hsv = im_hsv_copy
im_hsv[...,2] /= 5
```

```
plt.subplot(236), plt.imshow(np.clip(hsv2rgb(im_hsv), 0, 1)),
plt.title('original image with v=v/5', size=20), plt.axis('off')
plt.show()
```

从以下示例中，你将了解另一种色彩模型 YUV。通道 Y 代表 *亮度分量*（brightness），而 U 和 V 是 *色度*（color）分量。

现在，你将学习如何使用色彩模块函数在 RGB 和 YUV 色彩模型之间进行转换。

首先，让我们使用以下代码行从相应的库中导入额外的所需函数：

```
from skimage.color import rgb2yuv, yuv2rgb
```

读取老虎的 RGB 输入图像，并使用 `skimage.color` 中的 `rgb2yuv()` 函数将其转换为 YUV 图像。下图展示了原始输入图像的样子：

```
im = imread("images/Img_01_04.jpg")
im_Yuv = rgb2yuv(im)
```

绘制原始图像、YUV 图像的亮度（Y）和色度（U, V）通道。

同时，让我们改变 YUV 色彩空间中每个通道的值，并使用 `skimage.color.yuv2rgb()` 函数将图像转换回 RGB 色彩空间，观察图像外观和感觉的影响，如下所示：

```
plt.figure(figsize=(20,15))
plt.subplots_adjust(0,0,1,0.925,0.05,0.05)
plt.gray()

plt.subplot(231), plt.imshow(im_Yuv[...,0]), plt.title('Y', size= 20),
plt.axis('off')
plt.subplot(232), plt.imshow(im_Yuv[...,1]), plt.title('u', size= 20),
plt.axis('off')
plt.subplot(233), plt.imshow(im_Yuv[...,2]), plt.title('v', size= 20),
plt.axis('off')
im_Yuv_copy = np.copy(im_Yuv)
im_Yuv[...,0] /= 2
plt.subplot(234), plt.imshow(np.clip(yuv2rgb(im_Yuv),0,1)),
plt.title('original image with Y=Y/2', size=20), plt.axis('off')
im_Yuv = im_Yuv_copy
im_Yuv[...,1] /= 3
plt.subplot(235), plt.imshow(np.clip(yuv2rgb(im_Yuv),0,1)),
plt.title('original image with u=u/3', size=20), plt.axis('off')
im_Yuv = im_Yuv_copy
im_Yuv[...,2] /= 4
plt.subplot(236), plt.imshow(np.clip(yuv2rgb(im_Yuv),0,1)),
plt.title('original image with v=v/4', size=20), plt.axis('off')
plt.show()
```

通过将Y通道值除以4（`v=v/4`），设置大小为20），关闭坐标轴显示（`plt.axis('off')`）。
plt.show()

![](img/153f6c46a9f2922da974216665473a78_108_0.png)

![](img/153f6c46a9f2922da974216665473a78_108_1.png)

![](img/153f6c46a9f2922da974216665473a78_108_2.png)

![](img/153f6c46a9f2922da974216665473a78_108_3.png)

![](img/153f6c46a9f2922da974216665473a78_108_4.png)

![](img/153f6c46a9f2922da974216665473a78_108_5.png)

从输出结果可以看出，降低Y通道值会降低图像的亮度（不改变颜色），而改变U、V通道则会改变图像的颜色。

## 使用OpenCV-Python调整图像大小

让我们重新审视图像缩放，但这次使用OpenCV-Python并采用不同的插值技术。该函数文档的相关部分如下：

```
cv2.resize(src, dsize, fx, fy, interpolation)
调整图像大小。
```

| 图像。 |
| --- |
| 图像。图像。 |
| 图像。图像。图像。图像。图像。图像。 |
| 图像。图像。图像。图像。图像。图像。 |
| 图像。图像。图像。图像。图像。图像。 |
| 图像。图像。图像。图像。图像。 |

插值标志可以使用以下方法之一：

| 方法： |
| --- |
| 方法：方法：方法：方法：方法：方法： |
| 方法：方法：方法： |
| 方法：方法：方法：方法：方法：方法：方法：方法：方法： |

方法：方法：方法：方法：方法：方法：方法：

方法：方法：方法：方法：方法：方法：方法：

当我们缩小图像时，插值尤其重要，可以避免混叠伪影。不同的插值技术对图像有不同类型的平滑影响。以下代码块通过使用不同的插值技术将图像尺寸（沿垂直和水平方向）放大四倍，演示了插值对小Lena图像的影响。现在，让我们使用OpenCV-Python调整图像大小；你需要遵循以下步骤：

首先导入所需的库。读取输入图像。让我们指定我们将要探索的插值算法，如下所示：

```
import cv2
import matplotlib.pylab as plt
im = cv2.imread("images/Img_01_10.jpg")
interps = ['nearest', 'bilinear', 'area', 'lanczos', 'bicubic']
```

使用每种插值算法调整原始图像大小（将图像放大4倍），并使用以下代码块绘制每种情况下获得的输出图像：

```
i = 1
plt.figure(figsize=(18,12))
for interp in [cv2.INTER_NEAREST, cv2.INTER_LINEAR,
cv2.INTER_AREA, cv2.INTER_LANCZOS4, cv2.INTER_CUBIC]:
```

```
im1 = cv2.resize(im, None, fx=4., fy=4., interpolation = interp) # 4倍
plt.subplot(2,3,i)
plt.imshow(cv2.cvtColor(im1, cv2.COLOR_BGR2RGB))
plt.axis('off')
plt.title(interps[i-1], size=30)
i += 1
print(im.shape, im1.shape)
plt.show()
(55, 55, 3) (220, 220, 3)
```

![](img/153f6c46a9f2922da974216665473a78_111_0.png)

![](img/153f6c46a9f2922da974216665473a78_111_1.png)

![](img/153f6c46a9f2922da974216665473a78_111_2.png)

![](img/153f6c46a9f2922da974216665473a78_111_3.png)

![](img/153f6c46a9f2922da974216665473a78_111_4.png)

## 使用scikit-image为图像添加徽标

向图像添加版权信息的一种常见方法是添加一个小的徽标图像（作为水印）。在本节中，你将学习如何编写代码为图像添加徽标。以下代码块演示了水印过程；以下是步骤（这里，我们假设徽标文本/对象是深色的，徽标背景是浅色的）：

加载所需的库。使用imread()函数从磁盘读取原始图像和徽标图像，如下所示：

```
from skimage.io import imread
from skimage.color import rgb2gray, gray2rgb
import numpy as np
import matplotlib.pylab as plt
# 加载两张图像
img1 = imread('images/Img_01_13.png').astype(np.uint8)
img2 = imread('images/Img_01_14.jpg').astype(np.uint8) # 徽标
```

使用skimage.color的rgb2gray()函数将徽标图像转换为灰度图，然后通过阈值处理转换为二值（掩码）图像，如下所示：

```
# 将徽标放在左上角，因此创建一个ROI
rows, cols, _ = img2.shape
roi = img1[0:rows, 0:cols]
```

```
# 现在创建徽标的掩码及其反掩码
img2gray = (255*rgb2gray(img2)).astype(np.uint8)

mask = 255*(img2gray < 150) #cv2.threshold(img2gray, 10, 255, cv2.THRESH_BINARY)
```

使用二值徽标图像作为掩码图像，反转掩码，并使用NumPy的bitwise_and()函数与从原始图像中提取的感兴趣区域（与掩码形状相同，并基于你想要插入徽标的位置）进行按位与运算，以计算输出图像的背景，如下所示：

```
mask_inv = np.invert(mask) #cv2.bitwise_not(mask)
mask_inv = mask_inv.astype(np.uint8)
# 现在将ROI中的徽标区域涂黑
img1_bg = np.bitwise_and(roi, gray2rgb(mask_inv))
#cv2.bitwise_and(roi,roi,mask = mask_inv)
```

再次，在原始图像和掩码图像之间进行另一次按位运算，以计算输出图像的前景，如下所示：

```
# 从徽标图像中仅获取徽标区域。
img2_fg = np.bitwise_and(img2, gray2rgb(mask)) #
cv2.bitwise_and(img2,img2,mask = mask)
```

最后，将计算出的前景和背景图像相加，以获得修改后的感兴趣区域，并将其分配到原始图像中的相应位置，以获得带水印的图像。绘制输出图像如下：

```
# 将徽标放入ROI并修改主图像
dst = img1_bg + img2_fg
img1[0:rows, 0:cols] = dst
```

```
plt.figure(figsize=(20,20))
plt.imshow(img1)
plt.axis('off')
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_115_0.png)

VGG16: 非洲象, 0.95
VGG19: 非洲象, 0.83
MobileNet: 非洲象, 0.81
Inception: 非洲象, 0.59
ResNet50: 非洲象, 0.69

## 使用OpenCV-Python通过线性变换和伽马校正改变图像的亮度/对比度

对比度/亮度增强是在许多图像处理任务（例如，图像分类）之前非常常用的技术。在本节中，你将学习如何使用OpenCV-Python库函数改善图像的对比度和亮度。

两种常用的图像处理技术（点处理）是乘以常数和加上常数（基本线性变换），如下所示：g(x)=αf(x)+β。参数α>0和β通常分别称为对比度（增益）和亮度（偏置）参数。与之前一样，你可以将f(x)视为源图像像素，将g(x)视为输出图像像素。那么，方便地，我们可以将表达式写为g(i,j)=α·f(i,j)+β，其中i和j表示像素位于第i行和第j列。在这个配方中，你将学习如何使用OpenCV-Python的convertScaleAbs()实现基本线性变换，并查看其对图像的影响；该函数描述如下（来自OpenCV文档）：

```
cv2.convertScaleAbs(src, alpha, beta)
```

在输入图像的每个通道上，该函数依次执行三个操作：缩放、取绝对值、转换为无符号8位类型（对于输入图像I，返回的输出图像是I*alpha+beta）。

| I*alpha+beta). |
|---|
| I*alpha+beta). I*alpha+beta). I*alpha+beta). |
| I*alpha+beta). I*alpha+beta). I*alpha+beta). I*alpha+beta). |
| I*alpha+beta). |

幂律变换 = 也称为γ校正，当γ > 1时将图像向光谱的暗端移动，否则当γ < 1时使图像显得明亮。以下代码块展示了如何使用LUT()函数将图像的查找表更改为具有幂律变换的新查找表。该函数描述如下（来自OpenCV文档）：

```
cv2.LUT(src, lut)
```

在输入图像的每个通道上，该函数依次执行三个操作：缩放、取绝对值、转换为无符号8位类型（对于输入图像I，返回的输出图像是I*alpha+beta）。

| I*alpha+beta). |
|---|
| I*alpha+beta). I*alpha+beta). I*alpha+beta). |
| I*alpha+beta). I*alpha+beta). I*alpha+beta). I*alpha+beta). |
| I*alpha+beta). |

让我们再次从导入所需的库和函数开始。使用OpenCV-Python的函数（前面已描述）来定义`basic_linear_transform()`和`gamma_correction()`函数，分别实现对比度变化和伽马校正，如下代码块所示：

```python
import cv2
import numpy as np
import matplotlib.pylab as plt
alpha, beta, gamma = 1, 0, 1

def basic_linear_transform(img, alpha, beta):
    return cv2.convertScaleAbs(img, alpha=alpha, beta=beta)

def gamma_correction(img, gamma):
    lookup_table = np.empty((1,256), np.uint8)
    for i in range(256):
        lookup_table[0,i] = np.clip(pow(i / 255.0, gamma) * 255.0, 0, 255)
    return cv2.LUT(img, lookup_table)

image = cv2.imread('images/Img_01_01.jpg')
```

通过使用不同的α和β值，调用`basic_linear_transform()`函数来改变输入Lena图像的亮度，如下所示：

```python
plt.figure(figsize=(20,20))
i = 1
for alpha in [0.25, 0.5, 1, 1.5, 2.5]:
    for beta in [0, 0.5, 1, 1.5, 2]:
        image_corrected = basic_linear_transform(image, alpha, beta)
        plt.subplot(5,5,i), plt.imshow(cv2.cvtColor(image_corrected,
        cv2.COLOR_BGR2RGB)), plt.axis('off')
        plt.title(r'$\alpha$={:.2f}, $\beta$={:.2f}'.format(alpha, beta),
        size=20)
        i += 1
plt.suptitle('Basic linear transform to change brightness', size=30)
plt.show()
```

## 改变亮度的基本线性变换

![](img/153f6c46a9f2922da974216665473a78_120_0.png)

使用不同的输入参数γ值调用`gamma_correction()`函数，并绘制输出图像，如下所示：

```python
plt.figure(figsize=(20,20))
i = 1
for gamma in np.linspace(0, 2, 16):
    image_gamma_corrected = gamma_correction(image, gamma)
    plt.subplot(4,4,i), plt.imshow(cv2.cvtColor(image_gamma_corrected,
    cv2.COLOR_BGR2RGB)), plt.axis('off')
    plt.title(r'$\gamma$={:.2f}'.format(gamma))
    i += 1
plt.suptitle('Gamma correction', size=30)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_121_0.png)

## 使用OpenCV-Python检测颜色并改变物体颜色

检测和改变图像中物体颜色的一种简单方法是将图像从RGB颜色空间转换到HSV颜色空间，然后使用色调范围来检测物体。这可以使用OpenCV-Python轻松完成。我们需要指定一个颜色值范围，用于识别和提取我们感兴趣的物体。我们可以改变检测到的物体的颜色，甚至可以使检测到的物体透明。

对于这个问题，我们将使用的输入图像是一匹*棕色的马*在田野中，感兴趣的物体是这匹马。我们将通过在HSV空间中工作来检测*棕色*并将其更改为*黑色*，同时保持图像中的其他部分不变；以下是步骤：

加载所需的库并读取输入图像，如下所示：

```python
import cv2
import numpy as np
import matplotlib.pylab as plt
img = cv2.imread("images/Img_01_18.png")
```

将输入图像从BGR颜色空间转换到HSV颜色空间，如下所示：

```python
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
```

通过选择棕色马可能具有的HSV颜色范围，为马创建一个掩码。从输入图像中提取棕色马，如下所示：

```python
mask = cv2.inRange(hsv, (0, 70, 25), (15, 255, 255))
imask = mask>0
brown = np.zeros_like(img)
brown[imask] = img[imask]
```

通过降低所有HSV通道值将棕色更改为黑色，然后将图像转换回BGR空间。

用于提取对应于彩色物体的像素（通过检查像素值是否在由下限和上限指定的值范围内）的函数描述如下（来自OpenCV文档）：

```
cv2.inRange(src, lowerb, upperb)
```

检查数组元素是否位于另外两个数组的元素之间。

| arrays |
| --- |
| arrays arrays arrays |
| arrays arrays arrays arrays |
| arrays arrays arrays arrays |

```python
black = img.copy()
hsv[...,0:3] = hsv[...,0:3] / 3
black[imask] = cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR)[imask]
black = np.clip(black, 0, 255)
```

最后，使用以下代码块绘制输入图像、提取的棕色马以及马颜色更改为黑色的输出图像：

```python
plt.figure(figsize=(20,10))

plt.subplots_adjust(0,0,1,0.9,0.01,0.075)
plt.subplot(131), plt.imshow(cv2.cvtColor(img,
cv2.COLOR_BGR2RGB)), plt.axis('off'),
plt.title('original', size=20)
plt.subplot(132), plt.imshow(cv2.cvtColor(brown,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('only horse', size=20)
plt.subplot(133), plt.imshow(cv2.cvtColor(black,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('horse color changed', size=20)
plt.suptitle('Detecting and changing object colors with opencv-python', size=25)
plt.show()
```

## 使用opencv-python检测和改变物体颜色

![](img/153f6c46a9f2922da974216665473a78_125_0.png)

![](img/153f6c46a9f2922da974216665473a78_125_1.png)

![](img/153f6c46a9f2922da974216665473a78_125_2.png)

## 使用接缝裁剪移除物体

**接缝裁剪**是一种内容感知的图像缩放技术，通过每次减少图像高度（或宽度）一个像素来缩小图像尺寸。图像中的**垂直接缝**是从顶部到底部连接的像素路径，每行一个像素。**水平接缝**是从左到右连接的像素路径，每列一个像素。

查找和移除接缝（使用动态规划）涉及以下三个部分：

能量计算：能量越高，像素被包含为接缝一部分的可能性就越低。例如，可以使用双梯度能量函数进行能量计算，第(i, j)个像素的能量为e(i, j)。

接缝识别：下一步是找到总能量最小的垂直或水平接缝。这类似于边加权有向图中的经典最短路径问题，但重要的区别在于权重在顶点上而不是边上。目标是找到从顶部行的任意W个像素到底部行的任意W个像素的最短路径。该有向图是无环的，其中从像素(x, y)到像素(x - 1, y + 1)、(x, y + 1)和(x + 1, y + 1)存在向下的边，假设坐标在规定的范围内。此外，接缝不能环绕图像。可以使用动态规划找到最优接缝。第一步是从第二行遍历图像到最后一行，并计算每个像素(i, j)所有可能连接接缝的最小累积能量，如下所示：

接缝移除：最后一步是从图像中移除沿垂直或水平接缝的所有像素。

你也可以使用接缝裁剪来移除图像中的物体或伪影，这是你将学习通过实现接缝裁剪来解决的典型问题。这需要将物体区域赋予较低的权重，因为在接缝裁剪中较低的权重会被优先移除。我们将使用来自NASA公开图像的输入图像；使用与原始输入相同形状的掩码图像来掩码图像中的几个塔状物体，如下所示：

首先导入所需的库。请注意，你必须使用scikit-image版本 < 0.15才能使用接缝裁剪实现，在未来版本中，由于专利原因它已被移除，如下所示：

```python
# pip install scikit-image==0.14.2
import skimage
print(skimage.__version__)
# 0.14.2
from skimage.io import imread
from skimage.color import rgb2gray
from skimage.transform import seam_carve
import matplotlib.pylab as plt
```

读取输入和掩码图像。请注意，掩码图像是一个二值图像，其中黑色像素对应于我们希望从图像中移除的物体。使用以下代码块绘制图像，如下所示：

```python
image = imread('images/Img_01_27.png')
mask_image = rgb2gray(imread('images/Img_01_28.png'))
print(image.shape)
plt.figure(figsize=(20,20))
plt.subplot(121), plt.imshow(image), plt.title('Original Image', size=20)
plt.subplot(122), plt.imshow(mask_image, cmap='gray'), plt.title('Mask for the object to be removed (the towers)', size=20)
plt.tight_layout()
plt.show()
```

(1536, 1079, 3)

使用`skimage.transform`模块中的`seam_carve()`函数，结合输入图像和掩码图像；要求该函数移除120条（最小能量）垂直缝线；使用以下代码片段绘制输出图像。你将得到如下所示的图形，其中所需对象已被移除（且未造成视觉失真/伪影）：

```python
plt.figure(figsize=(10,15))
plt.title('Objects Removed', size=15)
out = seam_carve(image, mask_image, 'vertical', 120)
plt.imshow(out)
plt.show()
```

## 对象已移除

## 创建微缩模型效果

图像中的模糊模式会强烈影响所捕捉场景的感知尺度。模糊在传达所需的尺寸和距离感方面起着重要作用。微缩模型伪造，也称为透视模型效果/错觉，是一种将真实尺寸地点或物体的照片处理成微缩比例模型照片的过程。模糊照片的部分区域模拟了特写摄影中常见的浅景深效果，使场景看起来比实际小得多。

应用近似浅景深的模糊渐变可以诱导微缩效果。当图像较大且从短距离观看时，效果最为逼真。在本问题中，你将学习如何使用PIL库函数在图像中创建微缩模型效果。你需要按照以下步骤进行实现：

- 使用bell whistles掩码来选择应处于焦点的任意对象。我们将使用的二进制掩码中，黑色像素表示需要聚焦的对象，否则为白色像素。
- 对图像应用高斯模糊，并使用掩码从原始图像或模糊图像中选择合适的像素。
- 为模拟景深效果，通过重复对已模糊的图像应用高斯模糊来继续此模糊过程，并使用形态学腐蚀缩放掩码重复此过程。这将在模糊掩码中生成线性渐变。
- 增强图像的颜色和亮度。

让我们首先使用以下代码导入所有需要的库：

```python
from PIL import Image, ImageEnhance, ImageFilter
from scipy.ndimage import binary_erosion
from PIL.ImageFilter import GaussianBlur
import matplotlib.pyplot as plt, numpy as np
```

让我们实现以下函数，通过迭代应用高斯模糊（使用给定半径的`GaussianBlur()`）以及使用形态学腐蚀缩放的掩码来模拟景深效果。每次掩码都会扩大并重复应用高斯模糊，以确保渐变模糊，增加模糊量如下：

```python
def apply_gradient_blur(image, mask, n=10, radius=1):
    mask = mask.convert("1")
    for i in range(n):
        mask = binary_erosion(np.array(mask), structure=np.ones((10, 10)),
                              border_value=1)
        im_blur = image.filter(GaussianBlur(radius=radius))
        image.paste(im_blur, mask=Image.fromarray(mask))
    return image
```

接下来，定义以下函数，使用上述函数创建微缩模型效果：

- 使用`PIL.ImageEnhance`模块的`Color()`和`Contrast()`函数分别增强图像的颜色和对比度。
- 使用上述函数对焦点外区域（即掩码中对应白色像素的区域）应用渐变模糊。
- 将增强后的图像（焦点区域）与模糊图像（焦点外区域）合并如下：

```python
def create_fake_miniature(im, custom_mask, color=1.9, contrast=1.4,
                          blur_radius=1.3):
    # 提高对比度和颜色
    edited = ImageEnhance.Contrast(ImageEnhance.Color(im).enhance(color)).enhance(contrast)

    # 模糊图像并合并
    im_blur = apply_gradient_blur(edited.copy(), mask.copy(), n=50,
                                  radius=blur_radius)
    edited = edited.convert("RGBA")
    edited.paste(im_blur, mask=mask)
    return edited
```

现在，使用PIL的`Image.open()`函数从磁盘读取输入图像和掩码图像（定义需要聚焦的区域）。以图像为输入创建微缩模型效果。使用以下代码片段绘制输入图像：

```python
im = Image.open("images/Img_01_29.png")
mask = Image.open("images/Img_01_30.png")
out = create_fake_miniature(im, mask)
plt.figure(figsize=(20,10))
plt.imshow(im), plt.axis('off'), plt.title('Original image', size=20)
plt.show()
```

原始图像

绘制二进制掩码图像如下：

```python
plt.figure(figsize=(10,10))
plt.imshow(mask), plt.axis('off'), plt.title('(Bell Whistles) Mask image', size=20)
plt.show()
```

## (Bell Whistles) 掩码图像

最后，绘制具有微缩模型效果的输出图像如下：

```python
plt.figure(figsize=(20,10))
plt.imshow(out), plt.axis('off'), plt.title('Fake Miniature image', size=20)
plt.show()
```

## 微缩模型图像

如上图所示，焦点中的建筑物看起来更近，符合预期。

## 总结

在本章中，我们介绍了基本的图像和视频处理技术。至此，你应该能够读取/写入/显示图像/视频，从视频中提取图像帧，裁剪/调整大小/旋转图像，进行不同的几何变换，转换到不同的颜色空间，使用不同的Python库（如opencv-python）更改亮度/对比度。你应该能够解决更高级的问题，如基于颜色的对象检测、使用接缝雕刻的对象移除以及创建微缩模型效果。还有一些其他的Python图像处理库（例如SimpleITK）。尝试使用这些库中的函数实现图像I/O和处理操作。在下一章中，我们将讨论更高级的图像处理问题，并介绍面部图像处理中的一些重大问题。

## 问题

- 直观地展示基本线性变换中的常数α与图像对比度的关系，并绘制不同α值下的颜色通道直方图——你将从下图中注意到，α值的变化会改变颜色通道值的范围（分布）。你应该得到如下所示的图形，使用Lena输入图像：

- 将两张反转图像叠加在一起。使用PIL的`screen()`函数。给定下图所示的输入图像，你应该得到如下所示的输出：

- 使用PIL的`alpha_composite()`和`blend()`函数将透明的狮子PNG图像添加到客厅背景图像中，并比较获得的输出。你应该得到如下所示的图形：

- 从以下两张输入图像开始，即印度地图和印度国旗如下：

- 找到印度地图中的极值点并绘制边界矩形。使用opencv-python移除/替换地图图像的背景，得到如下所示的图形：

- 使用上下文感知图像调整大小（使用接缝雕刻）调整以下输入图像（原始尺寸320 × 480）如下：

## 关键术语

RGB、YUV、Gotham、裁剪、缩放、拼贴、轮廓、旋转、仿射、传递函数、接缝雕刻、伪微缩、目标检测、目标移除

## 参考资料

https://perso.crans.org/frenoy/matlab2012/seamcarving.pdf

http://graphics.berkeley.edu/papers/Held-UBA-2010-03/Held-UBA-2010-03.pdf

https://docs.opencv.org/master/d6/doo/tutorial_py_root.html

https://scikit-image.org/docs/stable/

https://pillow.readthedocs.io/en/stable/

https://sandipanweb.wordpress.com/2017/10/14/seam-carving-using-dynamic-programming-to-implement-context-aware-image-resizing-in-python/

https://www.youtube.com/watch?v=lFoaOM3WJ74

https://www.academia.edu/2793649/Color_to_grayscale_does_the_method_matter_in_image_recognition

## 第2章

## 更多图像变换与处理

### 简介

图像变换是一门转换图像的艺术。通过图像变换和处理，我们可以增强图像的外观。如前一章所述，变换和处理操作也可用作更复杂图像处理任务的预处理步骤。在本章中，我们将基于更高级的图像变换来处理图像处理问题，例如，对图像进行几何变换，如线性（欧几里得/仿射变换）和非线性变换（例如，使用逆向扭曲）。然后，我们将处理与另一种称为投影变换/单应性的线性变换相关的一些问题。这些变换将使用模块函数来实现。

最后，你将学习如何使用加密哈希函数查找重复图像，以及使用感知哈希函数查找相似图像，分别使用 `hashlib` 和 `imagehash` 库。

### 结构

本章组织如下：

- 目标
- 问题
- 对图像应用欧几里得和仿射变换
- 二维线性几何变换基础
- 使用 `scipy.ndimage` 旋转图像
- 使用 NumPy 翻转和翻转图像
- 使用 `scipy.ndimage` 应用仿射变换
- 使用 `scikit-image` 和 `scipy.ndimage` 实现图像变换（扭曲/逆向扭曲）
- 使用 `scikit-image` 的 `warp` 对图像应用平移
- 使用 `scikit-image` 的 `warp` 实现漩涡变换
- 使用 `scipy.ndimage` 实现漩涡变换
- 实现弹性变形
- 使用 `scikit-image` 进行单应性图像投影
- 使用 OpenCV-Python 检测颜色并更改对象颜色
- 使用哈希查找重复和相似图像
- 总结
- 问题
- 关键术语
- 参考资料

### 目标

学习本章后，你应该能够：

- 对图像应用二维线性几何变换（例如，欧几里得和仿射）
- 使用逆向扭曲应用非线性变换
- 使用单应性对图像应用投影变换
- 使用加密哈希函数检测重复图像
- 使用感知哈希函数查找与给定图像相似的图像

## 问题

## 对图像应用欧几里得和仿射变换

在本节中，你将学习二维线性变换（来自射影几何）以及如何将它们应用于图像。让我们首先从你应该了解的基础数学开始，以便在开始实际实现之前理解底层原理。我们将讨论如何对图像应用欧几里得（例如，旋转/反射）和仿射变换。

## 二维线性几何变换基础

这些变换是点变换，因为它们应用于图像中的每个像素（二维中的点，对于灰度图像）。它们是线性的，因为变换可以通过矩阵乘法（和加法）来执行。线性变换有以下四类：

- 欧几里得变换/等距变换
- 相似变换
- 仿射变换
- 单应性变换

所有变换中最简单的是欧几里得/等距变换，它保持欧几里得距离 = *相同* 和 *度量* = 这是一个正交变换，可以表示如下：

ψ(p) = Rp + t

其中 *R* 是一个 2 × 2 正交矩阵，*t* 是一个 2 × 1 平移向量，*p* = [x, y] 是要变换的点。

欧几里得变换的不变量是距离、长度和面积——这些量在等距变换后保持不变。

等距变换有三个自由度（一个对应于旋转矩阵 R 的角度 θ，另外两个对应于沿 x 轴和 y 轴方向的平移，对应于平移向量）。

等距变换的集合构成一个群（在抽象代数意义上），其中群中的单位元对应于 R = I 和 t = o（这里，I 是一个 2 × 2 单位矩阵）。

欧几里得变换中的矩阵 R 是正交的（满足 R^T R = I）。对于旋转，矩阵的行列式为 1，而对于反射，行列式为 -1。

在齐次坐标中，二维中的点 [x, y] 表示为 [x, y, 1]。欧几里得变换的旋转和平移可以通过齐次坐标中的单个 3 × 3 矩阵 H 来捕获，如下图所示。

由等距变换与均匀/各向同性（仅位置）缩放组合而成的变换称为相似变换。它有四个自由度；额外的参数来自各向同性缩放。

仿射变换可以看作是一个非奇异线性变换后跟一个平移。它有六个自由度，非各向同性（非均匀）缩放贡献了额外的两个参数。

投影变换是齐次坐标中的一般非奇异线性变换，它有八个自由度，如下图所示。我们将在本章后面的章节中更详细地讨论这种变换以及如何实现它。

- 等距变换：欧几里得变换
- 相似变换
- 仿射变换
- 投影变换

二维线性几何变换的层次结构如下图所示。如图所示，欧几里得是仿射的特例，而仿射又是透视变换的特例：

## 来自射影几何的二维线性变换

最后，让我们在下图中总结我们之前学到的变换的性质：

| 二维线性几何变换 | 自由度 | 矩阵 | 畸变 | 不变量 |
| :--- | :--- | :--- | :--- | :--- |
| 欧几里得 / 等距 | 3 | $\begin{bmatrix} r_{11} & r_{12} & t_x \ r_{21} & r_{22} & t_y \ 0 & 0 & 1 \end{bmatrix}$ | ![畸变](distortion_euclidean.png) | 长度、角度、面积 |
| 相似 | 4 | $\begin{bmatrix} sr_{11} & sr_{12} & t_x \ sr_{21} & sr_{22} & t_y \ 0 & 0 & 1 \end{bmatrix}$ | ![畸变](distortion_similarity.png) | 角度、长度比 |
| 仿射 | 6 | $\begin{bmatrix} a_{11} & a_{12} & t_x \ a_{21} & a_{22} & t_y \ 0 & 0 & 1 \end{bmatrix}$ | ![畸变](distortion_affine.png) | 平行性、面积比、中点 |
| 投影 | 8 | $\begin{bmatrix} h_{11} & h_{12} & h_{13} \ h_{21} & h_{22} & h_{23} \ h_{31} & h_{32} & h_{33} \end{bmatrix}$ | ![畸变](distortion_projective.png) | 共点性、共线性 |

## 使用 scipy.ndimage 旋转图像

有时，我们可能需要将几何变换作为图像处理任务中的预处理步骤。在本节中，你将学习如何使用 `rotate()` 函数旋转图像，该函数具有以下签名（从文档中获取，显示了一些重要参数）：

```
scipy.ndimage.rotate(img, angle, mode='constant')
```

将图像逆时针旋转指定角度（使用所请求阶数的样条插值）。

以下是需要遵循的步骤：

从相应的 Python 库模块中导入所需的函数。读取以下彩色的老虎输入图像：

```
# comment the next line only if you are not running this code
from jupyter notebook
%matplotlib inline
```

```
from scipy.ndimage import rotate
from skimage.io import imread
import matplotlib.pylab as plt
```

```
im = imread('images/Img_02_04.jpg')
```

应用 `scipy.ndimage` 模块中的 `rotate()` 函数，结合旋转角度值（例如，使用 -45 表示顺时针旋转 45 度）来变换输入图像。按照通常的惯例，逆时针旋转用正角度表示，如下所示：

```
im = rotate(im, -45)
plt.figure(figsize=(5,5))
plt.imshow(im)
plt.axis('off') # stop showing the axes
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_165_0.png)

## 使用 NumPy 翻转和镜像图像

在本问题中，你将学习如何使用 NumPy 的 ndarray 翻转功能来垂直（即翻转）和水平（即镜像）反射图像。你需要遵循以下步骤：

让我们从导入以下所需的库开始：

```
import matplotlib.pyplot as plt
import numpy as np
```

使用 `matplotlib.pylab` 模块中的 `imread()` 函数读取输入图像（水箱前的猫），以获取图像 ndarray：

```
im = plt.imread('images/Img_02_42.jpg')
```

使用 NumPy 的 `flipud()` 函数，通过以下代码行翻转图像 ndarray（垂直反射，上下翻转）。

```
im_flipped = np.flipud(im)
```

使用以下代码片段绘制原始图像和翻转后的图像：

```
plt.figure(figsize=(10, 12))
plt.subplot(211), plt.imshow(im), plt.axis('off'), plt.title ('original',
size=20)
plt.subplot(212), plt.imshow(im_flipped), plt.axis('off'),
plt.title('flipped', size=20) #np.fliplr(im)
plt.show()
```

## 原始图像

![](img/153f6c46a9f2922da974216665473a78_168_0.png)

# 翻转后图像

![](img/153f6c46a9f2922da974216665473a78_168_1.png)

现在，使用 `numpy.fliplr()` 函数，通过以下代码块对另一个输入图像（镜子前的女士）进行镜像（水平反射，左右翻转）：

```
im = plt.imread('images/Img_02_43.jpeg')
im_flipped = np.fliplr(im)
plt.figure(figsize=(15, 12))
plt.subplot(121), plt.imshow(im), plt.axis('off'), plt.title ('original', size=20)
plt.subplot(122), plt.imshow(im_flipped), plt.axis('off'),
plt.title('flopped', size=20) #np.fliplr(im)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_169_0.png)

## 使用 scipy.ndimage 应用仿射变换

在本问题中，我们将演示如何使用 SciPy 库的 `ndimage` 模块函数对图像进行仿射变换。

仿射变换将输入图像中的每个像素 $f(x, y)$ 映射到输出图像中其对应位置 $(x', y') = T(x, y)$。然而，如果变换后的像素坐标落在输出图像中两个像素之间怎么办？这个问题通常通过逆映射（扭曲）来解决。

对于输出图像中位于 $(x', y')$ 的每个像素，其值是从输入图像中对应位置的像素值获得的：

$(x, y) = (x', y')$

如果输入图像中的像素来自两个像素之间，则使用来自邻居的插值（例如，双线性插值）像素值来计算该像素值。

下图展示了前向扭曲和逆向扭曲的概念：

# 前向扭曲

![](img/153f6c46a9f2922da974216665473a78_171_0.png)

# 逆向扭曲

![](img/153f6c46a9f2922da974216665473a78_171_1.png)

### 逆映射

1.  创建一个输出图像
2.  对于输出图像中的每个像素，在输入图像中找到对应的像素
3.  将该输出像素赋予相同的颜色
4.  需要我们反转映射

以下截图显示了每种仿射变换操作的矩阵（M）：

![](img/153f6c46a9f2922da974216665473a78_172_0.png)

从 SciPy 文档中，我们得到关于 `affine_transform()` 函数的以下信息，我们将使用该函数通过传递仿射变换矩阵来实现图像变换（描述了该函数的一些输入参数）：

```
scipy.ndimage.affine_transform(input, matrix, offset=0.0,
    output_shape= None, output=None, order=3, mode='constant',
    cval=0.0, prefilter=True)
```

应用仿射变换。输出图像中位于位置 o 的像素值由输入图像中位于位置 `np.dot(matrix, o) + offset` 的像素值确定（其中 `matrix` 和 `offset` 指的是传递给函数的额外参数）。

按照以下步骤使用 SciPy 库的 `ndimage` 模块实现仿射变换：

首先，使用以下代码片段导入所有需要的 Python 库：

```
# comment the next line only if you are not running this code
from jupyter notebook
%matplotlib inline
from skimage.io import imread
from scipy.ndimage import affine_transform
import numpy as np
import matplotlib.pylab as plt
```

读取图像，并通过传递 3 × 3 变换矩阵（在齐次坐标中）和偏移量来使用 `affine_transform()` 函数执行变换，如下代码块所示。这里，我们将图像沿正方向（逆时针）旋转 45 度，同时沿 x 轴和 y 轴进行剪切（`@` 运算符用于乘以相应的变换矩阵），如下所示：

```
im = imread("images/Img_02_01.jpg")
rot_mat = np.array([[np.cos(np.pi/4),np.sin(np.pi/4), 0],[-np.sin(np.pi/4),np.cos(np.pi/4), 0], [0,0,1]])
shr_mat = np.array([[1, 0.45, 0], [0, 0.75, 0], [0, 0, 1]])
transformed = affine_transform(im, rot_mat@shr_mat, offset=[-im.shape[0]/4+25, im.shape[1]/2-50, 0], output_shape=im.shape)
```

绘制输入和输出图像。下图显示了运行上述代码片段生成的输出图像：

```
plt.figure(figsize=(20,10))
plt.subplot(121), plt.imshow(im), plt.axis('off'), plt.title ('Input
image', size=20)
plt.subplot(122), plt.imshow(transformed), plt.axis('off'),
plt.title('Output image', size=20)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_174_0.png)

![](img/153f6c46a9f2922da974216665473a78_174_1.png)

## 使用 scikit-image 和 scipy.ndimage 实现基于扭曲/逆扭曲的图像变换

在本问题中，我们将演示如何使用更通用的函数调用 `warp()` 来变换图像，该函数对图像应用逆扭曲。

## 使用 scikit-image warp 对图像应用平移

对于平移后的输出图像中的所有可能像素 (x, y)，输入图像中的对应点 (u, v) 可以通过以下方程找到：

其中 $t_x$ 和 $t_y$ 分别表示沿 x 轴和 y 轴的平移量（且 $x(u, v) = x$, $y(u, v) = y$）。我们也可以使用逆扭曲来实现图像变换。使用 `warp` 函数的优点在于它更通用，可用于实现线性（例如，可以通过矩阵乘法实现的变换）和非线性图像变换。我们需要提供执行（逆）变换的函数，而不是变换矩阵。

从 scikit-image 文档中，我们得到关于 `warp()` 函数的以下信息，我们将使用该函数以更通用的方式实现图像变换（该函数的一些输入参数描述如下）：

```
skimage.transform.warp(image, inverse_map, map_args={},
output_shape= None, order=1, mode='constant', cval=0.0, clip=True,
preserve_range=False)
Warp an image according to a given coordinate transformation
```

## 转换

| 转换 |
| --- |
| 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 转换 �

from skimage.io import imread
from skimage.transform import warp
import matplotlib.pylab as plt

接下来，定义 `translate()` 函数，该函数通过使用以下代码片段实现逐像素平移：

```python
def translate(xy, t_x, t_y):
    xy[:, 0] -= t_y
    xy[:, 1] -= t_x
    return xy
```

读取海滩输入图像，并使用 `warp()` 函数，将 `translate` 函数作为参数传递，以平移图像。下图展示了以下代码片段的输出，以及将前述平移应用于输入图像后得到的输出图像：

```python
im = imread('images/Img_02_01.jpg')
im = warp(im, translate, map_args={'t_x':-250, 't_y':200}) #create a dictionary for translation parameters
plt.imshow(im)
plt.title('Translated image', size=20)
plt.show()
```

下图展示了平移后的图像：

## 平移后的图像

![](img/153f6c46a9f2922da974216665473a78_179_0.png)

## 使用 scikit-image warp 实现漩涡变换

在上一小节中，我们已经了解了如何使用 `warp()` 函数来实现线性变换。在本小节中，我们将演示如何使用它来实现一种称为漩涡的非线性变换。

考虑输出图像中的坐标 $(x, y)$。漩涡变换的逆映射首先相对于中心点 $(x_0, y_0)$ 计算其极坐标，如下所示：

$$\theta = \arctan\left(\frac{y}{x}\right)$$
$$\rho = \sqrt{(x - x_0)^2 + (y - y_0)^2}$$

然后，根据以下公式进行变换：

$$r = \ln 2 \cdot \frac{\text{radius}}{5}$$
$$\theta' = \psi + s \cdot e^{-\frac{\rho}{r}} + \theta$$

其中 $\psi$ = 旋转角度，$s$ = 强度。

请按照以下步骤实现漩涡变换：

使用以下代码片段定义 `swirl()` 函数，以实现前述的逐像素变换：

```python
def swirl(xy, xo, yo, R):
    r = np.sqrt((xy[:,1]-xo)**2 + (xy[:,0]-yo)**2)

    a = np.pi*r / R
    xy[:, 1] = (xy[:, 1]-xo)*np.cos(a) + (xy[:, 0]-yo)*np.sin(a) + xo
    xy[:, 0] = -(xy[:, 1]-xo)*np.sin(a) + (xy[:, 0]-yo)*np.cos(a) + yo
    return xy
```

读取狮子的输入图像，这次使用 `warp()` 函数，将 `swirl` 函数作为参数传递，以对图像应用非线性变换。下图展示了以下代码片段的输出：

```python
im = imread('images/Img_02_02.jpg')
print(im.shape)
im1 = warp(im, swirl, map_args={'xo':220, 'yo':360, 'R':650})
plt.figure(figsize=(20,10))
plt.subplot(121), plt.imshow(im), plt.axis('off'), plt.title('Input image', size=20)
plt.subplot(122), plt.imshow(im1), plt.axis('off'), plt.title('Output image', size=20)
plt.show()
# (480, 720, 3)
```

下图展示了生成的输入和输出图像：

![](img/153f6c46a9f2922da974216665473a78_182_0.png)

![](img/153f6c46a9f2922da974216665473a78_182_1.png)

请注意，`yo` 和 `R` 参数被传递给了 `swirl` 函数。更改这些参数的值，并观察对输出图像的影响。

## 使用 scipy.ndimage 实现漩涡变换

在本小节中，我们将演示如何使用 `scipy.ndimage` 中的 `geometric_transform()` 函数来实现与上一小节演示的相同的非线性漩涡变换。

请按照以下步骤实现漩涡变换：

首先，导入所需的库，如下所示：

```python
from scipy import ndimage as ndi
from skimage.io import imread
from skimage.color import rgb2gray
import matplotlib.pylab as plt, numpy as np
```

定义以下实现漩涡变换的函数：

```python
def apply_swirl(xy, xo, yo, R):
    r = np.sqrt((xy[1]-xo)**2 + (xy[0]-yo)**2)
    a = np.pi*r / R
    return ((xy[1]-xo)*np.cos(a) + (xy[0]-yo)*np.sin(a) + xo, -(xy[1]-xo)*np.sin(a) + (xy[0]-yo)*np.cos(a) + yo)
```

读取 Lena 图像并将其转换为灰度图。

调用 `scipy.ndimage` 中的 `geometric_transform()` 函数，并将之前定义的 `apply_swirl()`（将执行实际变换）作为参数传递给该函数。

函数 `apply_swirl()` 接受参数，即 `xo`、`yo` 和 `R`，并从 `geometric_transform()` 函数传递这些参数的值。

最后，使用以下代码片段绘制原始图像和变换后的图像：

```python
im = rgb2gray(imread('images/Img_02_06.jpg'))
print(im.shape)
im1 = ndi.geometric_transform(im, apply_swirl, extra_arguments=
    (100, 100, 250))
plt.figure(figsize=(20,10))
plt.gray()
plt.subplot(121), plt.imshow(im), plt.axis('off'), plt.title('Input image',
    size=20)
plt.subplot(122), plt.imshow(im1), plt.axis('off'), plt.title('Output
    image', size=20)
plt.show()
```

(220, 220)

下图展示了生成的输入和输出图像：

## 输入图像

![](img/153f6c46a9f2922da974216665473a78_185_0.png)

### 输出图像

![](img/153f6c46a9f2922da974216665473a78_185_1.png)

## 实现弹性变形

正如我们所见，可以通过对图像应用位移场来生成图像失真。这是通过为每个像素计算一个相对于原始位置的新目标位置来完成的。位置 $(x, y)$ 处的新目标位置是相对于先前位置给出的。例如，如果 $\Delta x(x, y) = 1$ 且 $\Delta y(x, y) = 0$，这意味着每个像素的新位置都向右移动了 1 个单位。

弹性图像变形是通过以下步骤创建的：

首先，生成随机位移场，即 $\Delta y(x, y) = rand(-1, +1)$ 和 $\Delta x(x, y) = rand(-1, +1)$，其中 $rand(-1, +1)$ 是在 -1 和 +1 之间均匀分布生成的随机数。

然后，将位移场 $\Delta x$ 和 $\Delta y$ 与标准差为 $\sigma$（以像素为单位）的高斯函数进行卷积。

如果 $\sigma$ 很大，结果值会非常小，因为随机值的平均值为 0。如果我们归一化位移场（归一化到范数为 1），那么该场就接近于一个具有随机方向的常数场。

如果 $\sigma$ 很小，归一化后的场看起来就像一个完全随机的场（如图 2 右上角所示）。

对于中间的 $\sigma$ 值，位移场看起来像弹性变形，其中 $\sigma$ 是弹性系数。

然后，将位移场乘以一个缩放因子 $\alpha$，该因子控制变形的强度。

让我们首先导入所需的库，然后开始实现弹性变形函数，使用以下代码片段：

```python
import numpy as np
import matplotlib.pylab as plt
from skimage.color import rgb2gray
from scipy.ndimage import gaussian_filter, map_coordinates
```

定义以下函数以实现弹性变形。

函数 `map_coordinates()` 通过插值将输入数组映射到新的坐标。

坐标数组用于为输出中的每个点找到输入中对应的坐标。

输入在这些坐标处的值由所请求阶数的样条插值确定。

```python
def elastic_transform(image, alpha, sigma):
    random_state = np.random.RandomState(None)
    h, w = image.shape
    dx = gaussian_filter((random_state.rand(*image.shape) * 2 - 1),
    sigma, mode="constant", cval=0) * alpha
    dy = gaussian_filter((random_state.rand(*image.shape) * 2 - 1),
    sigma, mode="constant", cval=0) * alpha
    x, y = np.meshgrid(np.arange(w), np.arange(h))

    indices = np.reshape(y+dy, (-1, 1)), np.reshape(x+dx, (-1, 1))
    distored_image = map_coordinates(image, indices, order=1,
    mode='reflect')
    return distored_image.reshape(image.shape)
```

使用 Matplotlib 的 `imread()` 函数读取一个数字图像（9），并使用 `skimage.color` 的 `rgb2gray()` 函数将其转换为灰度图。

调用 `elastic_transform()` 函数以对图像应用弹性变形。

绘制原始输入图像和变形后的输出图像，如下所示：

```python
img = rgb2gray(plt.imread('images/img_02_22.png'))
img1 = elastic_transform(img, 100, 4)
plt.figure(figsize=(20,10))
plt.subplot(121), plt.imshow(img), plt.axis('off'), plt.title('Original',
size=20)
plt.subplot(122), plt.imshow(img1), plt.axis('off'), plt.title('Deformed',
size=20)
plt.tight_layout()
plt.show()
```

下图展示了原始图像和变形后的图像：

![](img/153f6c46a9f2922da974216665473a78_189_0.png)

![](img/153f6c46a9f2922da974216665473a78_189_1.png)

## 使用 scikit-image 进行单应性图像投影

透视（投影）变换的目标是估计单应性矩阵（一个基于两幅图像间点对应关系的矩阵）。由于该矩阵有八个自由度，你需要至少四对点来计算两幅图像之间的单应性矩阵，如下所示：

![](img/153f6c46a9f2922da974216665473a78_190_0.png)

矩阵 H 可以使用 `ProjectiveTransform` 类的 `estimate()` 方法计算。以下是解决此问题需要遵循的步骤：

首先，使用以下代码片段加载所有必需的库：

```
from skimage.transform import ProjectiveTransform
from skimage.io import imread
import numpy as np
import matplotlib.pylab as plt
from matplotlib.path import Path
```

读取源图像和目标图像：

```
im_src = imread('images/Img_02_04.jpg')
im_dst = imread('images/Img_02_03.jpg')
print(im_src.shape, im_dst.shape)
# (379, 262, 3) (321, 450, 3)
```

创建 `ProjectiveTransform` 类的实例，指定源图像的四个角点和目标图像中的对应点（画布的角点）。使用 `estimate()` 方法，根据源点和目标点估计单应性矩阵 H。该方法的工作原理如下（参考：scikit-image 文档）：

```
skimage.transform.ProjectiveTransform.estimate(src, dst)
```

从一组对应点估计变换，该估计使用总体最小二乘法计算。源坐标和目标坐标的数量必须匹配。在总体最小二乘法的情况下，会形成一个齐次方程组，该方程组的解是矩阵 A 对应于最小奇异值的右奇异向量（已归一化）。

```
pt = ProjectiveTransform()

width, height = im_src.shape[0], im_src.shape[1]
src = np.array([[0., 0.],
               [height-1, 0.],
               [height-1, width-1],
               [0., width-1]])
dst = np.array([[74., 41.],
               [272., 96.],
               [272., 192.],
               [72., 228.]])
pt.estimate(src, dst)

# True
```

使用提供的目标点创建 `matplotlib.path` 模块的 `Path` 类实例，以获取这些点所围成的四边形。

然后，使用 `contains_point()` 方法查找所有位于画布内的像素位置（在目标图像中），方法是创建一个布尔掩码，如下所示：

```
width, height = im_dst.shape[0], im_dst.shape[1]

polygon = dst
poly_path = Path(polygon)

x, y = np.mgrid[:height, :width]
coors = np.hstack((x.reshape(-1, 1), y.reshape(-1,1)))

mask = poly_path.contains_points(coors)
mask = mask.reshape(height, width)

dst_indices = np.array([list(x) for x in list(zip(*np.where(mask > 0)))])
#print(dst_indices)
```

使用 `inverse()` 方法获取源图像中与画布中目标像素位置（索引）对应的像素位置，并从源图像复制相应的像素值。该方法描述如下（来自文档）：

```
skimage.transform.ProjectiveTransform.inverse(coords)
应用逆变换。
```

```
src_indices = np.round(pt.inverse(dst_indices), 0).astype(int)

src_indices[:,0], src_indices[:,1] = src_indices[:,1], src_indices[:,0].copy()
im_out = np.copy(im_dst)
im_out[dst_indices[:,1], dst_indices[:,0]] = im_src[src_indices[:,0], src_indices[:,1]]
```

最后，使用以下代码绘制源图像、目标图像和获得的输出图像；你将得到如下所示的图形：

```
plt.figure(figsize=(30,10))
plt.subplot(131), plt.imshow(im_src, cmap='gray'), plt.axis('off'),
plt.title('Source image', size=30)
plt.subplot(132), plt.imshow(im_dst, cmap='gray'), plt.axis('off'),
plt.title('Destination image', size=30)
plt.subplot(133), plt.imshow(im_out, cmap='gray'), plt.axis('off'),
plt.title('Output image', size=30)
plt.tight_layout()
plt.show()
```

```
# (379, 261, 3) (321, 450, 3)
```

## 使用 OpenCV-Python 检测和改变物体颜色

检测和改变图像中物体颜色的一种简单方法是将图像从 RGB 颜色空间转换到 HSV 颜色空间，然后使用色调范围来检测物体，这可以使用 OpenCV-Python 轻松完成。我们需要指定一个颜色值范围，用于识别和提取我们感兴趣的物体。我们可以改变检测到的物体的颜色，甚至可以使检测到的物体透明。对于这个问题，我们将使用的输入图像是一匹在田野中的棕色马，感兴趣的物体是这匹马。我们将通过在 HSV 空间中工作来检测这匹棕色马，并将其改为黑马，同时保持图像中的其他一切不变；以下是具体步骤：

使用以下代码加载所需的库并读取输入图像：

```
import cv2
import numpy as np
import matplotlib.pylab as plt
img = cv2.imread("images/Img_02_05.png")
```

将输入图像从 BGR 颜色空间转换到 HSV 颜色空间，如下所示：

```
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
```

通过选择棕色马可能具有的 HSV 颜色范围，为马创建一个掩码。

使用以下代码片段从输入图像中提取棕色马：

```
mask = cv2.inRange(hsv, (0, 70, 25), (15, 255, 255))
imask = mask>0

brown = np.zeros_like(img)
brown[imask] = img[imask]
```

通过降低所有 HSV 通道值，然后将图像转换回 BGR 空间，将棕色马的颜色改为黑色。

用于提取对应于彩色物体的像素的函数（通过检查像素值是否在由下限和上限指定的值范围内）描述如下（来自 OpenCV 文档）：

```
cv2.inRange(src, lowerb, upperb)
检查数组元素是否位于另外两个数组的元素之间
```

```
black = img.copy()
hsv[...,0:3] = hsv[...,0:3] / 3
black[imask] = cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR)[imask]
black = np.clip(black, 0, 255)
```

最后，绘制提取的棕色马的输入图像和颜色改变后的马的输出图像：

```
plt.figure(figsize=(20,10))

plt.subplots_adjust(0,0,1,0.9,0.01,0.075)
plt.subplot(131), plt.imshow(cv2.cvtColor(img,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('original', size=20)
plt.subplot(132), plt.imshow(cv2.cvtColor(brown,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('only horse', size=20)
plt.subplot(133), plt.imshow(cv2.cvtColor(black,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('horse color changed', size=20)
plt.suptitle('Detecting and changing object colors with opencv-python', size=25)
plt.show()
```

## 使用 opencv-python 检测和改变物体颜色

![](img/153f6c46a9f2922da974216665473a78_198_0.png)

![](img/153f6c46a9f2922da974216665473a78_198_1.png)

![](img/153f6c46a9f2922da974216665473a78_198_2.png)

## 在 HSV 颜色空间中检测 Covid-19 病毒物体

这里，我们将看到另一个例子，展示如何使用 OpenCV-Python 在 HSV 颜色空间中通过颜色检测物体。你需要指定一个颜色值范围，用于识别和提取你感兴趣的物体。我们将使用一张血细胞内的 Covid-19 病毒图像，并通过其绿色来识别病毒物体，如下所示：

首先，使用 OpenCV-Python 的 `imread()` 函数读取图像，并将 BGR 图像转换为 RGB 图像（以便我们可以使用 `imshow()` 函数正确绘制它）。

接下来，让我们使用 `cv2.cvtColor()` 函数将图像从 RGB 颜色空间转换到 HSV 颜色空间，如下所示：

```
img = cv2.cvtColor(cv2.imread('covid_19_blood.jpg'),
    cv2.COLOR_BGR2RGB)
img_hsv=cv2.cvtColor(img, cv2.COLOR_RGB2HSV)
```

使用 `cv2.inRange()` 函数，通过选择图像中病毒物体可能具有的 HSV 颜色范围，为病毒物体创建一个掩码。

下图展示了一个用于快速颜色查找的 HSV 颜色图。x 轴表示色调，值在 (0,180) 范围内，y 轴(1) 表示饱和度，其值在 (0,255) 范围内，而 y 轴 (2) 对应于 S = 255 和 V = 时的色相值。

要在颜色图中定位特定颜色，只需查找对应的 H 和 S 范围，然后将 V 的范围设置为 (25, 例如，我们感兴趣的 Covid-19 病毒的绿色，可以在 HSV 范围 (30, 23, 10) 到 (80, 255, 255) 内搜索，如这里观察到的。

将使用 OpenCV-Python 的 inRange() 函数进行颜色检测。它接受 HSV 输入图像以及之前定义的颜色范围作为参数。

它返回一个二值掩码，其中白色像素表示范围内的像素，黑色像素表示指定范围外的像素，如下所示：

![](img/153f6c46a9f2922da974216665473a78_200_0.png)

```python
low_green = np.array([30, 25, 10])
high_green = np.array([80, 255, 255])
green_mask = cv2.inRange(img_hsv, low_green, high_green)
```

```python
green = cv2.bitwise_and(img, img, mask=green_mask)
```

使用二值掩码切片绿色病毒对象，创建一个输出图像，并将掩码区域以外的所有位置设置为零，如下所示：

```python
output_img = img.copy()
output_img[np.where(green_mask==0)] = (0,0,0)
```

最后，绘制输入图像、绿色掩码图像以及检测到 Covid-19 病毒对象的输出图像。如果你运行以下代码，你将得到一个类似于输出的图形：

```python
plt.figure(figsize=(20, 8))
plt.gray()
plt.subplots_adjust(0,0,1,0.975,0.05,0.05)
plt.subplot(131), plt.imshow(img), plt.axis('off'), plt.title ('original', size=20)
plt.subplot(132), plt.imshow(green_mask), plt.axis('off'),
plt.title('mask', size=20)
plt.subplot(133), plt.imshow(output_img), plt.axis('off'), plt.title('covi-19 virus cells', size=20)
plt.suptitle('Filtering out the covid-19 virus cells', size=30)
plt.show()
```

## 过滤出 covid-19 病毒细胞

![](img/153f6c46a9f2922da974216665473a78_202_0.png)

![](img/153f6c46a9f2922da974216665473a78_202_1.png)

![](img/153f6c46a9f2922da974216665473a78_202_2.png)

请注意，从上图可以看出，一些病毒对象被血细胞遮挡，因此它们在输出图像中仅部分可见。

## 使用哈希查找重复和相似图像

在本节中，我们将讨论图像搜索中的两个相关问题，即使用基于哈希函数的方法来解决这些问题，尽管所使用的哈希函数在性质上可能大不相同。

第一个问题试图在给定集合中查找重复图像，你将学习如何使用 MD5 密码学哈希函数来解决它。

第二个问题旨在查找与给定图像相似的图像；在这里，你将学习如何使用感知哈希函数来解决这个问题，使用密码学（MD5）哈希函数来查找重复图像。

哈希函数 $h$ 将任意长度的数据字符串映射到固定长度的输出。该函数是确定性的且公开的，但映射应该看起来“随机”。换句话说，$h : \{0, \rightarrow \{0$，对于固定的。在实践中，哈希函数用于摘要大型数据。理想情况下，该函数应具有抗碰撞性。也就是说，对于一个好的哈希函数，应该很难找到两个输入 $m1$ 和 $m2$，使得 $h(m1) =$。

MD5（消息摘要 5）是一种广泛使用的哈希函数，产生 128 位的哈希值，即对于 MD5 消息摘要算法，$d = 128$。该算法接受任意长度的消息作为输入，并产生 128 位的输出作为输入的摘要。尽管 MD5 最初被设计用作密码学哈希函数，但已被发现存在广泛的漏洞。然而，该算法仍用于验证文件的真实性和意外损坏。MD5 相对于其他密码学哈希函数的优点在于，它可以比其他算法更快地实现，并且可以为验证提供显著的性能提升。在这个问题中，你将学习如何使用该算法的 hashlib 实现来检测重复图像，如下所示：

我们将使用图像内容作为 MD5 哈希函数的密钥。

然后计算我们图像集合中所有图像（任何大小）的 128 位十六进制摘要（哈希值）。

如果集合中的任何两个图像彼此相同，则会为它们生成相同的十六进制摘要。通过比较摘要，我们将知道它们是否是重复的，在这种情况下，摘要将完全相同。

然而，MD5 容易受到碰撞攻击。这意味着有可能两张图像不是重复的，但仍然有机会生成相同的摘要（假阳性），但这极其罕见。

例如，我们的 MD5 签名长度为 128 位，两张不同图像的 MD5 摘要偶然相等的概率将是，因此，当我们至少有 264 张图像时，我们可能会看到大约 50% 的碰撞。

换句话说，如果你有 9 万亿个 MD5，那么偶然发生碰撞的机会只有 9 万亿分之一。

因此，在所有实际用途中，它都可以用于查找图像重复项。

按照以下步骤使用哈希查找图像的重复项：

让我们从使用以下代码导入所需的库开始：

```python
import hashlib, os
from glob import glob
import matplotlib.pylab as plt
from skimage.io import imread
from time import time
```

此模块实现了对 RSA 的 MD5 消息摘要算法的接口。它的使用非常简单，如下所示：使用图像内容（作为二进制文件读取）作为密钥创建一个 MD5 对象，并使用 hexdigest() 方法请求其摘要（一种强类型的 128 位校验和，也称为）。

给定任意长度的密钥（即，对于任何大小的图像），MD5 哈希函数将始终返回固定长度（128 位）的摘要。

让我们使用以下代码片段计算图像的十六进制摘要，以十六进制/二进制形式打印摘要，并计算摘要的位长度：

```python
hex_digest = hashlib.md5(open('images/img_02_01.jpg', 'rb').read()).hexdigest()
bin_digest = format(int(str(hex_digest), 16), "040b")
print('MD5 digest = {} ({})'.format(hex_digest, bin_digest))
print('length of hex digest = {} bytes'.format(len(hex_digest)))
```

```python
print('length of bin digest = {} bits'.format(len(bin_digest)))
MD5 digest = 8335f826c77f68640f21bbf9ac784bad
(1000001100110101111110000010011011000
11101111110110100001100100000111100100001101110111111100110101
100011110000100101110101101)
length of hex digest = 32 bytes
length of bin digest = 128 bits
```

如你从前面的输出中所见，摘要的长度为 128 位。

现在，让我们实现以下函数，该函数接受一个目录名作为输入，查找目录中的所有图像（具有 .JPG 和 PNG 扩展名），并返回找到的重复图像列表（作为列表的列表，每个列表包含两个或更多相同的图像）。

如前所述，它计算所有图像的十六进制摘要。

它使用一个 Python 字典，并向其中插入一个项目，键为十六进制摘要，值为具有给定十六进制摘要的文件名列表。

如果已经存在具有相同十六进制摘要的项目，则立即意味着它是一个重复图像，并且文件名将被附加到由十六进制摘要键指向的相应列表中。

最后，具有多个文件名的字典值列表作为重复图像返回，如下所示：

```python
def find_duplicates(dir_name):

def is_image(file_name):
    f = file_name.lower()
    return f.endswith(".png") or f.endswith(".jpg")

hash_keys = dict()
for file_name in glob(dir_name):
    if os.path.isfile(file_name) and is_image(file_name):
        with open(file_name, 'rb') as f:
            file_hash = hashlib.md5(f.read()).hexdigest()
            if file_hash not in hash_keys:
                hash_keys[file_hash] = [file_name]
            else:
                hash_keys[file_hash].append(file_name)
return [hash_keys[file_hash] for file_hash in hash_keys if len(hash_keys[file_hash]) > 1]
```

让我们定义以下函数来显示所有重复图像，通过遍历重复图像列表，将重复图像打印在同一行，并计算每个图像被重复的次数，如下所示：

```python
def show_duplicates(duplicates):
    for duplicated in duplicates:
        try:
            plt.figure(figsize=(20,10))
            plt.subplots_adjust(0,0,1,0.9,0.05,0.05)
            for (i, file_name) in enumerate(duplicated):
                plt.subplot(1, len(duplicated), i+1)
                plt.imshow(imread(file_name))
                plt.title(file_name, size=20)
                plt.axis('off')
            plt.suptitle('{} duplicate images found with MD5 hash'.format(len(duplicated)), size=30)
            plt.show()
        except OSError as e:
            continue
```

最后，调用前面的函数来查找重复图像，并使用以下代码行显示它们：下图展示了代码执行时的输出：

```python
duplicates = find_duplicates('images/*.*')
print(duplicates)
show_duplicates(duplicates)
```

[['images\Img_02_11.jpg', 'images\Img_02_15.jpg', 'images\Img_02_29.jpg'], ['images\Img_02_13.jpg', 'images\Img_02_30.jpg']]

## 使用MD5哈希找到2个重复图像

![](img/153f6c46a9f2922da974216665473a78_209_0.png)

![](img/153f6c46a9f2922da974216665473a78_209_1.png)

## 使用MD5哈希找到3个重复图像

![](img/153f6c46a9f2922da974216665473a78_209_2.png)

![](img/153f6c46a9f2922da974216665473a78_209_3.png)

![](img/153f6c46a9f2922da974216665473a78_209_4.png)

## 使用感知哈希函数（pHash）通过imagehash查找相似图像

在这个问题中，你将学习如何使用图像哈希从图像集合中查找与给定图像相似的图像。然而，这次我们将使用一个不同的哈希函数，称为感知哈希函数，因为像MD5这样的加密哈希函数不适合此目的。

传统加密哈希算法（如MD5）的一个关键特征是它们*对输入极其敏感*，即改变输入的一个比特位就会显著改变输出。对于加密哈希，哈希值是随机的（可以看作是伪随机生成器）——用于生成哈希值的数据就像一个随机种子，因此，相同的数据将生成相同的摘要，但不同的数据将创建不同的摘要。

然而，图像会经历各种操作，如压缩、增强、裁剪和缩放。因此，为了找到与某个图像相似的图像，图像哈希函数应该考虑视觉域中的变化，并根据图像的视觉外观生成哈希值。这样的哈希函数在从集合中识别与给定图像相似的图像时非常有用，因为所有图像都可能经历偶然的变化（如压缩和格式变化、常见的信号处理操作、扫描或水印）。

感知哈希算法描述了一类可比较的哈希函数。图像中的特征用于生成一个独特的（但不是唯一的）指纹，这些指纹是可比较的。换句话说，感知哈希函数在特征相似时是类似的（而加密哈希依赖于输入值的微小变化导致输出值剧烈变化的雪崩效应）。

*pHash*使用了一种稳健的算法。它使用**离散余弦变换**来降低频率（我们将在[第4章，离散余弦/小波变换与](#)中进一步讨论DCT）。以下是计算pHash的步骤：

**降低** 为了简化DCT计算。

**降低** 将图像转换为灰度图。

**计算** 虽然JPEG使用8x8 DCT，但此算法使用32x32 DCT。

**降低** 虽然DCT是32x32，但只保留左上角的8x8并计算平均DCT值（不包括第一个平坦的直流系数）。

**进一步降低** 根据64个DCT值中的每一个是高于还是低于平均值，将64个哈希位设置为0或1（以适应伽马校正和颜色直方图调整）。

**构建** 将64位设置为一个64位整数。

pHash值可以使用*汉明距离*算法进行比较。（只需比较每个比特位并计算差异的数量）

在这个问题中，我们将使用imagehash库的pHash算法实现来计算相似图像。请按照以下步骤实现它：

让我们首先使用以下代码导入所需的库。我们将用于演示的一些图像来自Caltech 101数据集（从以下链接下载：http://www.vision.caltech.edu/Image_Datasets/Caltech101/#Download Caltech101/#Download）

```python
# install image hash with pip, if not already installed
#!pip install imagehash
from PIL import Image
import imagehash
from time import time
import os
from glob import glob
import matplotlib.pylab as plt
```

让我们使用以下代码片段实现以下函数：

它接受两个输入图像和一个哈希函数（默认为pHash）

使用哈希函数的实现为每个输入图像计算64位指纹

并排绘制图像，并将它们的pHash值作为标题

计算图像指纹之间的汉明距离

```python
def plot_images_to_compare(imfile1, imfile2, hashfunc = imagehash.phash):
    img1, img2 = Image.open(imfile1), Image.open(imfile2)
    print('sizes of images = {}, {}'.format(img1.size, img2.size))

    hash1 = hashfunc(img1)
    hash2 = hashfunc(img2)
    plt.figure(figsize=(20,10))
    plt.subplots_adjust(0,0,1,0.95,0.01,0.01)
    plt.subplot(121), plt.imshow(img1), plt.title(str(hash1), size=20),
    plt.axis('off')
    plt.subplot(122), plt.imshow(img2), plt.title(str(hash2), size=20),
    plt.axis('off')
    plt.show()
    print('hash1 = {} ({}), length = {} bits'.format(format
    (int(str(hash1), 16), "040b"), str(hash1), \n    len(format(int(str(hash1), 16), "040b"))))
```

```python
print('hash2 = {} ({}), length = {} bits'.format(format
(int(str(hash2), 16), "040b"), str(hash2), \nlen(format(int(str(hash2), 16), "040b"))))
print('hamming distance =', hash1 - hash2)
```

调用前面的函数来比较两张不同的鸽子图像，第二张图像是通过在第一张图像上添加几笔创建的，如下所示：

```python
plot_images_to_compare('images/img_02_31.jpg',
'images/img_02_32.jpg')
sizes of images = (300, 258), (300, 258)
```

![](img/153f6c46a9f2922da974216665473a78_214_0.png)

hash1 =
10011011010010000110011101100110100101001001100110110011011000
11 (9b4867669499b363), length = 64 bits
hash2 =
10011011010010000110011101100110100101001001100110110011011000
11 (9b4867669499b363), length = 64 bits
hamming distance = 0

正如预期的那样，图像非常相似，两者返回完全相同的pHash指纹，汉明距离为0。

现在，让我们使用以下代码行计算原始鸽子输入图像与其对比度增强版本的pHash值：

```python
plot_images_to_compare('images/img_02_31.jpg',
'images/img_02_43.png')
sizes of images = (300, 258), (300, 258)
```

![](img/153f6c46a9f2922da974216665473a78_215_0.png)

```python
hash1 =
10011011010010000110011101100110100101001001100110110011011000
11 (9b48676694 99b363), length = 64 bits
hash2 =
10011011010010000110011101100110100101001001100111010011011000
11 (9b4867669499d363), length = 64 bits
hamming distance = 2
```

同样，如前所述，图像非常相似，汉明距离为2（pHash指纹仅在2个比特位上不同）。

现在，让我们比较一张自然图像与其水印版本的pHash指纹（注意图像尺寸不同），如下所示：

```python
plot_images_to_compare('images/similar/Img_02_41.jpg',
'images/similar/Img_02_41.png')
sizes of images = (1024, 683), (574, 383)
```

![](img/153f6c46a9f2922da974216665473a78_216_0.png)

```python
hash1 =
10010101100000010110101111010010100100001111001001110010011111
10 (95816bd290f2727e)
hash2 =
100101011000000101101010110100101001000101111001001110010011111
10 (95816ad292f2727e)
hamming distance = 2
```

同样，正如你从前面的输出中看到的，签名仅在2位上有所不同。

最后，让我们使用以下代码行比较两张完全不同图像的pHash指纹：

```
plot_images_to_compare('images/img_02_31.jpg',
'images/img_02_35.jpg')
sizes of images = (300, 258), (399, 174)
```

![](img/153f6c46a9f2922da974216665473a78_217_0.png)

![](img/153f6c46a9f2922da974216665473a78_217_1.png)

```
hash1 =
10011011010010000110011101100110100101001001100110110011011000
11 (9b4867669499b363)
hash2 =
11111111100111100011000000110100100110100010001100100101100001
11 (ff9e30349a232587)
hamming distance = 32
```

正如之前所见，指纹差异很大（正如预期）；它们在指纹位值的一半上有所不同。

现在，让我们实现以下函数来预处理目录中的图像并生成它们的pHash指纹。

与之前一样，创建一个字典，其中每个键对应一个唯一的指纹（哈希值），相应的值是具有相同指纹值的图像列表（稍后转换为图像的NumPy数组）。

按如下方式返回指纹字典：

```
def preprocess_images(dir_name, hashfunc = imagehash.phash):
    image_filenames = sorted(glob(dir_name))
    print('number of images to process = {}'.format(len(image_filenames)))
    images = {}
    for img_file in sorted(image_filenames):
        hash = hashfunc(Image.open(img_file))
        images[hash] = images.get(hash, []) + [img_file]
    for hash in images:
        images[hash] = np.array(images[hash])
    return images
```

最后，让我们实现以下函数：
query_k_similar_images()

它接受一个查询图像文件名、要搜索的图像指纹字典、要查找的与查询图像相似的图像数量以及要使用的哈希函数（默认为pHash）。

它首先计算查询图像的指纹。

然后，它计算查询指纹与我们集合中所有其他指纹的汉明距离。

最后，它按汉明距离递增排序集合中的图像（指纹之间的汉明距离越小，图像越相似），并返回k个最相似的图像。

```
def query_k_similar_images(image_file, images, k=3, hashfunc = imagehash.phash):
    hash = hashfunc(Image.open(image_file))
    hamming_dists = np.zeros(len(images))
    image_files = np.array(list(images.values()))
    hash_values = list(images.keys())
    for i in range(len(image_files)):
        hamming_dists[i] = hash - hash_values[i]
    indices = np.argsort(hamming_dists)
    
    return np.hstack(image_files[indices][:k]), hamming_dists [indices][:k]
```

预处理我们本章的所有输入图像（共42张），并按如下方式测量预处理图像所花费的时间：

```
start = time()
images = preprocess_images('images/*.*')
end = time()
```

```
print('processing time = {} seconds'.format(end-start))
number of images to process = 42
processing time = 0.3982961177825928 seconds
```

现在，定义以下函数以绘制查询图像以及我们函数返回的相似图像，如下所示：

```
def plot_query_returned_images(query, returned):
    n = 1 + len(returned)
    plt.figure(figsize=(20,8))
    plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
    plt.subplot(1,n,1), plt.imshow(Image.open(query)), plt.title ('query image', size=20), plt.axis('off')
    for i in range(len(returned)):
        plt.subplot(1,n,i+2), plt.imshow(Image.open(returned[i])),
        plt.title('returned image {}'.format(i+1), size=20)
        plt.axis('off')
    plt.show()
```

使用一张飞机图像（来自Caltech 101）作为查询图像。

使用以下代码行查找与查询图像最相似的四张图像，并检查返回图像指纹之间的汉明距离：

```
query = 'images/img_02_39.jpg'
found, dists = query_k_similar_images(query, images, k=4)
dists
array([0., 10., 24., 24.])
```

按如下方式绘制查询图像和返回的图像：
plot_query_returned_images(query, found)

下图显示了找到的图像：

![](img/153f6c46a9f2922da974216665473a78_221_0.png)

## 总结

在本章中，我们介绍了不同的几何图像变换（使用扭曲/单应性）和图像哈希技术。到现在，你应该能够理解并能够使用不同的Python库（如numpy）对图像应用不同类型的几何变换（即欧几里得、仿射和非线性变换），并且还有一些其他的Python图像处理库（例如，并尝试使用这些库中的函数实现图像扭曲。我们还讨论了使用库（即hashlib和）来查找重复和相似图像的图像哈希技术。在下一章中，我们将讨论一些经典的图像处理技术（来自图像处理的信号处理对应部分），例如采样、卷积和离散傅里叶变换，并解决基于它们应用的问题。

## 问题

使用SciPy库中的nbdimage模块和affine_transform()函数，提供3x3变换矩阵（在齐次坐标中）和偏移量，以将图像顺时针旋转45度（相对于图像中心），如下图所示：

![](img/153f6c46a9f2922da974216665473a78_223_0.png)

**提示：** 该变换可以看作是由三个连续变换组成的复合变换，如下图所示：

### 正确旋转

- 将中心平移到原点
$$T_1 = \begin{bmatrix} 1 & 0 & -w/2 \\ 0 & 1 & -h/2 \\ 0 & 0 & 1 \end{bmatrix}$$
- 旋转
$$R = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$$
- 平移回中心
$$T_2 = \begin{bmatrix} 1 & 0 & w/2 \\ 0 & 1 & h/2 \\ 0 & 0 & 1 \end{bmatrix}$$

```
$$T = T_2 R T_1$$
```

使用geometric_transform()函数对输入的灰度Lena图像应用以下波浪变换：

```
$$x(u, v) = u - 10\sin\left(\frac{2\pi v}{80}\right)$$
$$y(u, v) = v + 10\sin\left(\frac{2\pi u}{80}\right)$$
```

输出应如下图所示：

![](img/153f6c46a9f2922da974216665473a78_225_0.png)

![](img/153f6c46a9f2922da974216665473a78_225_1.png)

使用scipy.ndimage.affine_transform()函数，通过适当的变换矩阵水平（翻转）和垂直（翻转）反射图像。使用OpenCV-Python的warpAffine()函数重复相同操作。

估计2D几何变换参数，估计下图所示仿射变换的参数（你可以在本章的images文件夹中找到这两张图像）。记住，仿射变换有六个自由度，因此你需要至少三个来自源图像和目标图像的匹配点来估计参数（你将有3x2=6个方程来求解六个未知数，每个点的x和y坐标各有一个方程）。下图显示了三对可能的点：

![](img/153f6c46a9f2922da974216665473a78_226_0.png)

使用scikit-image.transform模块，根据源点和目标点估计变换。然后，使用inverse()方法和warp()对目标图像应用变换的逆变换。*你是否得到了原始的源图像？*

将弹性变形函数扩展到彩色图像，并获得如下所示的变形Lena图像：

![](img/153f6c46a9f2922da974216665473a78_226_1.png)

使用单应性（ProjectiveTransform）替换下图中的涂鸦画布：

![](img/153f6c46a9f2922da974216665473a78_227_0.png)

以及以下画作：

![](img/153f6c46a9f2922da974216665473a78_227_1.png)

## 第三章

## 采样、卷积、离散傅里叶、余弦与小波变换

## 引言

**采样**是一种空间操作，用于选择/剔除图像像素，通常用于增大/减小图像尺寸。相反，卷积是一种局部数学运算，通过将一个像素及其邻域像素的强度值与一个核（通常是一个小的支撑窗口/矩阵）相乘来实现；图像与不同核的卷积会在输出图像中产生不同的效果（例如，模糊、锐化、边缘提取等）。**离散傅里叶变换**背后的基本思想是，一个图像可以被视为一个二维函数，该函数可以表示为沿两个维度的正弦和余弦（傅里叶基/系数）的加权和。DFT是一种极其有用的算法，用于将图像从空间域变换到频域，正如我们将看到的，卷积等操作在频域中可以执行得更快。

在本章中，我们将基于采样、卷积和DFT定理来解决图像处理问题，不一定是按照相同的顺序。这些操作将使用流行的Python库（如NumPy和SciPy）中的函数来实现。

### 结构

本章组织如下：

- 目标
- 问题
- 傅里叶变换基础
- 通过采样增加/降低图像分辨率
- 使用DFT和**低通滤波器**对图像进行上采样
- 使用高斯滤波器进行抗混叠下采样
- 在频域中使用LPF/陷波滤波器对图像进行去噪
- 使用陷波滤波器去除周期性噪声
- 使用scipy fftpack的高斯LPF去除椒盐噪声
- 在频域中使用LPF对图像进行模糊处理
- 不同的模糊核与频域卷积
- 使用scipy.ndimage频域滤波器进行模糊处理
- 使用scipy.fftpack的高斯模糊低通滤波器
- 使用SciPy signal的fftconvolve在频域中对彩色图像进行卷积
- 在频域中使用**高通滤波器**进行边缘检测
- 同态滤波器的实现
- 总结
- 问题
- 关键术语
- 参考文献

### 目标

学习本章后，你应该能够：

- 对图像应用上/下采样，以在不产生伪影的情况下增大/减小图像尺寸。
- 使用不同的核对图像应用空间域和频域卷积。
- 对图像应用不同类型的模糊核。
- 使用频域HPF检测图像中的边缘。
- 对图像应用频域滤波器（例如高斯/巴特沃斯LPF/HPF滤波器）。
- 使用陷波/带阻滤波器去除图像中的噪声。

## 问题

## 傅里叶变换基础

这是一个热身部分，我们将尝试理解DFT的基础知识以及如何使用Numpy的fft模块（或者你也可以使用SciPy的fftpack模块）将其应用于图像。让我们首先从二维DFT及其逆变换的数学定义开始，如下图所示：

### 二维离散傅里叶变换（DFT）

![](img/153f6c46a9f2922da974216665473a78_239_0.png)

### 二维逆离散傅里叶变换（IDFT）

![](img/153f6c46a9f2922da974216665473a78_239_1.png)

如前所述，一个（灰度）图像可以被视为一个二维函数 $f(x,y)$，其中 $(x,y) \in \{0, . . ., M-1\} \times \{0, . . ., N-1\}$。从前面的定义可以看出，DFT将图像的表示从其空间域 $f(x,y)$ 变换到其频域表示 $F(u,v)$，其中 $(u,v) \in \{0, . . ., M-1\} \times \{0, . . ., N-1\}$ 代表频率分量/傅里叶基向量。

现在，让我们按照以下步骤进行实现：

首先，使用以下代码片段导入所有必需的库：

```python
# comment the next line only if you are not running this code
from jupyter notebook
%matplotlib inline
import numpy as np
import numpy.fft as fp
from scipy import signal
import scipy.fftpack
from skimage.io import imread
from skimage.color import rgb2gray
from skimage.metrics import peak_signal_noise_ratio
from scipy.ndimage import convolve
import cv2
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D # noqa: F401 unused
import
from mpl_toolkits.axes_grid1 import make_axes_locatable
from matplotlib.ticker import LinearLocator, FormatStrFormatter
```

定义以下函数，使用matplotlib.pylab的imshow()函数并配以合适的标题来绘制图像：

```python
def plot_image(im, title):
    plt.imshow(im, cmap='gray')
    plt.axis('off')
    plt.title(title, size=20)
```

接下来，定义以下函数来绘制图像的频率（功率）谱。该函数可选择显示颜色条（功率谱颜色映射的值）和坐标轴刻度。

请注意，你应该可视化功率谱的对数，因为对应于图像平均强度（以及其他低频分量）的直流分量值以及非常低频分量的系数值通常远高于自然图像中相对较高频分量的值。

你必须应用numpy.fft.fftshift()函数将频谱移位，将(0,0)系数置于功率谱中心，然后可视化频谱；以下代码显示了NumPy文档中函数签名的相关部分：

```
numpy.fft.fftshift(x, axes=None)
```

将零频率分量移至频谱中心。此函数交换所有列出轴的半空间（默认为所有轴）。

此外，傅里叶变换返回的结果是一个复数数组；复数部分对应于相位，实数部分对应于我们在以下代码中要显示的幅度：

```python
def plot_freq_spectrum(F, title, cmap=plt.cm.gray, show_axis=True, colorbar=False):
    plt.imshow((20*np.log10(0.1 + fp.fftshift(F))).real.astype(int), cmap=cmap)
    if not show_axis:
        plt.axis('off')
    if colorbar:
        plt.colorbar()
    plt.title(title, size=20)
```

现在，让我们创建一些非常基础的图像作为起点，并使用DFT获取它们的功率谱。首先，生成几个

（提示：使用如下所示的掩码图像）

![](img/153f6c46a9f2922da974216665473a78_228_0.png)

你应该得到如下所示的输出图像：

![](img/153f6c46a9f2922da974216665473a78_229_0.png)

使用不同的哈希函数（例如average_hash）和imagehash库查找相似图像，并比较返回的前三张图像的质量。*我们能将这些函数用于指纹图像识别吗？*

使用Caltech 101图像作为图像数据库实现一个图像搜索引擎。使用phash指纹在查询图像执行搜索后返回相似图像。*如何提高搜索速度（思考你可以使用的数据结构）？使用Precision@10和Recall@10指标计算搜索引擎的准确率。*

## 关键术语

单应性，仿射变换，翻转，漩涡，图像哈希，phash，MD5，基于颜色的目标检测

### 参考文献

http://www.vision.caltech.edu/Image_Datasets/Caltech101/

http://cognitivemedium.com/assets/rmnist/Simard.pdf

https://docs.scipy.org/doc/scipy/reference/tutorial/ndimage.html

http://www.cs.cornell.edu/courses/cs1114/2013sp/lectures/CS1114-lec14.pdf

https://www.youtube.com/watch?v=lFoaOM3WJ74/

http://drone.sjtu.edu.cn/dpzou/teaching/course/lecture04-projective_geometry.pdf

https://stackoverflow.com/questions/201705/how-many-random-elements-before-md5-produces-collisions

https://tools.ietf.org/html/rfc1321

https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-046j-design-and-analysis-of-algorithmsspring-2015/lecture-notes/MIT6_046JS15_lec21.pdf

http://users.ece.utexas.edu/~bevans/projects/hashing/introduction.html

http://www.phash.org/

周期性图像（尺寸为100x100），分别包含（等间距的）水平和垂直条纹，使用以下代码块：

```python
h, w = 100, 100
images = list()
im = np.zeros((h,w))
for x in range(h):
    im[x,:] = np.sin(x)
    images.append(im)
im = np.zeros((h,w))
for y in range(w):
    im[:,y] = np.sin(y)
    images.append(im)
```

接下来，让我们生成另一个周期性图像，这次是斜线。使用一个半径为10（以图像中心为中心）的圆形掩模，从该图像创建另一个图像，该掩模会屏蔽半径外的所有像素值，使用以下代码片段：

```python
im = np.zeros((h,w))
for x in range(h):
    for y in range(w):
        im[x,y] = np.sin(x + y)
images.append(im)
im = np.zeros((h,w))
for x in range(h):
    for y in range(w):
        if (x-h/2)**2 + (y-w/2)**2 < 100:
            im[x,y] = np.sin(x + y)
images.append(im)
```

最后，再生成几幅图像；第一幅是填充圆（半径为5），第二幅是边长为10、以图像中心为中心的填充正方形，使用以下代码片段：

```python
im = np.zeros((h,w))
for x in range(h):
    for y in range(w):
        if (x-h/2)**2 + (y-w/2)**2 < 25:
            im[x,y] = 1
images.append(im)
im = np.zeros((h,w))
im[h//2 -5:h//2 + 5, w//2 -5:w//2 + 5] = 1
images.append(im)
```

正如您可能已经注意到的，所有图像都存储在一个列表中，如下所示：

现在，使用numpy.fft的fft2()函数，通过**快速傅里叶**变换算法计算离散傅里叶变换，并绘制使用前面代码块生成的每个输入图像的输出功率谱；该函数的NumPy文档相关部分如下表所示：

| 函数 | 描述 |
|---|---|
| `numpy.fft.fft2(a, s=None, axes=(-2, -1), norm=None)` | 使用快速傅里叶变换（FFT）计算二维离散傅里叶变换。 |

理想情况下，对于图像1和2，水平和垂直周期性图案的离散傅里叶变换（DFT）结果应该是两个分别垂直和水平对齐的点（对应各自的频率）。然而，如前图所示，由于边缘效应，我们得到的是垂直和水平的线（线上的亮点对应各自的频率）。

类似地，对于图像3，周期性对角线图案应该在垂直对角线方向上产生两个对角点，但同样由于边缘效应，我们得到了一些额外的线。如果使用二进制圆形掩模来屏蔽图像3中心圆以外的所有区域，边缘效应会减弱，从而得到输入图像4，我们可以看到沿主对角线的显著白点，这些白点对应频率分量。

现在，让我们尝试理解不同频率分量对图像的贡献。你可能已经猜到，如果我们对功率谱（从图像的DFT获得）进行逆DFT，我们将得到相同的图像（在数值精度范围内）。下图展示了对图像应用傅里叶变换的过程：

然而，*如果我们故意从频谱中移除一些频率分量，然后进行逆离散傅里叶变换（IDFT）以获得重建图像，会发生什么*？以下代码块展示了如果我们只保留前几个频率分量会发生什么。

我们将使用函数`numpy.fft.ifft2()`进行逆傅里叶变换；该函数具有以下签名（摘自NumPy文档）：

```
numpy.fft.ifft2(a, s=None, axes=(-2, -1), norm=None)
```

计算二维逆离散傅里叶变换。

| 变换。 |
|---|
| 变换。变换。变换。变换。变换。 |
| 变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。变换。

现在，为了观察消除频率分量对使用IDFT获得的输出的影响，让我们只选择(0,0)附近几个（绝对）值较小的频率，并阻止所有其他频率。换句话说，迭代地，只允许在(-k1, -k2)和(+k1, +k2)之间，对于不同的k1和k2值，总共允许(2k1 + 1)×(2k2 + 1)个频率，即允许频率(Fx, Fy)满足|Fx|, |Fy| ≤ (k1, k2)，并在使用IDFT变换回空间域之前拒绝此区间之外的所有其他频率。以下代码块正是实现了这一点：

```python
xs = list(map(int, np.linspace(1, h//5, 10)))
ys = list(map(int, np.linspace(1, w//5, 10)))
plt.figure(figsize=(20,8))
plt.gray()
for i in range(10):
    F_mask = np.zeros((h, w))
    F_mask[h//2-xs[i]:h//2+xs[i]+1, w//2-ys[i]:w//2+ys[i]+1] = 1
    F1 = F_shifted*F_mask
    im_out = fp.ifft2(fp.ifftshift(F1)).real #np.abs()
    plt.subplot(2,5,i+1), plt.imshow(im_out), plt.axis('off')
    plt.title('{}x{},PSNR={}'.format(2*xs[i]+1, 2*ys[i]+1,
    round(peak_signal_noise_ratio(im, im_out),2)), size=15)

plt.suptitle('Fourier reconstruction by keeping first few frequency
basis vectors', size=25)
plt.show()
```

下图展示了通过保留前几个频率基向量进行的傅里叶重建。

![](img/153f6c46a9f2922da974216665473a78_250_0.png)

![](img/153f6c46a9f2922da974216665473a78_250_1.png)

![](img/153f6c46a9f2922da974216665473a78_250_2.png)

![](img/153f6c46a9f2922da974216665473a78_250_3.png)

![](img/153f6c46a9f2922da974216665473a78_250_4.png)

![](img/153f6c46a9f2922da974216665473a78_250_5.png)

![](img/153f6c46a9f2922da974216665473a78_250_6.png)

![](img/153f6c46a9f2922da974216665473a78_250_7.png)

![](img/153f6c46a9f2922da974216665473a78_250_8.png)

![](img/153f6c46a9f2922da974216665473a78_250_9.png)

如前图所示，对应于较低频率的系数值保留了平均（粗糙）信息，而随着我们逐步放开越来越高的频率，图像的边缘和更精细的细节被捕捉到，PSNR也随之增加。从最初的89x89个频率开始，我们就可以在没有明显信息损失的情况下重建图像。

如果你将IDFT重建图像的PSNR与从图像功率谱中选择的不同数量的频率分量作图，你将得到如下所示的图形（留给读者作为练习）：

![](img/153f6c46a9f2922da974216665473a78_251_0.png)

或者，你也可以使用`scipy.fftpack`模块中的`fft2()`和`ifft2()`函数；我们将在后面看到。

## 通过采样增加/减少图像的分辨率

如引言部分所述，采样可以通过选择/拒绝图像像素来增加/减少图像的分辨率。在本节中，我们将处理几个问题，第一个要实现的是上采样，第二个要实现的是下采样。

## 使用DFT和低通滤波器（LPF）对图像进行上采样

在这个问题中，我们将看到如何使用DFT对图像进行上采样并提高分辨率。**上采样**通常在空间域中进行，通过最近邻或双线性/双三次插值来猜测未知的像素值。相反，我们在这个问题中的尝试将是使用DFT实现上采样，然后在频域中应用LPF。

为了充分利用这种方法，让我们首先了解如何在空间域和频域中通过卷积实现LPF。如前所述，**滤波**是指变换像素强度值以揭示某些图像特征，如**平滑**或**锐化**。

LPF只允许图像频域表示（通过DFT获得）中的低频通过，并阻止超过截止值的所有高频。LPF可以在空间域中通过与合适的核（例如，盒式或高斯核）进行卷积来实现，其中核窗口在（灰度）图像上滑动（假设图像在两个维度上至少与核一样大）。输出图像中的像素值是通过遍历输入图像的核窗口来计算的，如下图所示：

### 空间卷积

$g(x, y) = f * K = \sum_{u=-h}^{h} \sum_{v=-w}^{w} f(x-u, y-v)K(u, v)$

输出图像 核 $(2h + 1) \times (2w + 1)$ 核

### "valid"模式下的空间卷积

![](img/153f6c46a9f2922da974216665473a78_254_0.png)

在这里，我们将在频域中实现LPF，因为它很快（根据卷积定理，我们只需要进行逐元素乘法运算），如下所示：

### 卷积定理

$f(x, y) * h(x, y) \Leftrightarrow F(u, v) \bullet H(u, v)$

图像 核 图像 核 频谱 频谱

> 空间卷积 = 频域乘法

对于这个问题，我们将使用大小为(220x220)的Lena输入图像，并获得一个大小加倍（440x440）的图像。

首先，读取图像，将其转换为灰度图，并使用以下代码片段通过在每个交替位置填充零行/列来将图像大小加倍：

```python
im = 255*rgb2gray(imread('images/Img_03_01.jpg'))
im1 = np.zeros((2*im.shape[0], 2*im.shape[1]))
```

```python
print(im.shape, im1.shape)
for i in range(im.shape[0]):
    for j in range(im.shape[1]):
        im1[2*i,2*j] = im[i,j]
# (220, 220) (440, 440)
```

我们将使用的LPF核如下所示。可以看到，它在中心具有最高权重（允许最低频率分量通过最多），权重沿矩阵边界逐渐减小：

```python
kernel = [[0.25, 0.5, 0.25], [0.5, 1, 0.5], [0.25, 0.5, 0.25]]
```

### LPF核

![](img/153f6c46a9f2922da974216665473a78_256_0.png)

现在，要在频域中实现滤波器，我们需要将图像与核相乘，为此，核的形状需要与图像的形状完全相等。使用NumPy的`pad()`函数，通过填充函数`pad_with_zeros()`用额外的零填充核：

```python
def pad_with_zeros(vector, pad_width, iaxis, kwargs):
    vector[:pad_width[0]] = 0
    vector[-pad_width[1]:] = 0
    return vector
```

```python
# Now enlarge the kernel to the shape of the image
kernel = np.pad(kernel, (((im1.shape[0]-3)//2,(im1.shape[0]-3)//2+ 1),
((im1.shape[1]-3)//2,(im1.shape[1]-3)//2+1)), pad_with_zeros)
```

现在，使用以下几行代码计算输入图像和扩展核的功率谱。注意核已经是居中的；因此，我们需要在应用DFT之前应用`fftshift()`的逆操作，如下所示：

```python
freq = fp.fft2(im1)
freq_kernel = fp.fft2(fp.ifftshift(kernel))
```

现在，通过在频域中进行逐元素乘法来计算LPF，如下所示：

```python
freq_LPF = freq*freq_kernel # by the Convolution theorem
```

最后，使用逆DFT获得输出图像。注意你需要从复合输出中提取实部（忽略复数伪影），如下所示：

```python
im2 = fp.ifft2(freq_LPF).real
```

让我们使用以下代码块绘制所有输入、核和输出图像及其功率谱：

```python
plt.figure(figsize=(15,10))

plt.gray() # show the filtered result in grayscale
cmap = 'nipy_spectral' #'viridis'
plt.subplot(231), plot_image(im, 'Original Input Image')
plt.subplot(232), plot_image(im1, 'Padded Input Image')
plt.subplot(233), plot_freq_spectrum(freq, 'Original Image Spectrum', cmap=cmap)
plt.subplot(234), plot_freq_spectrum(freq_kernel, 'Image Spectrum of the LPF', cmap=cmap)
plt.subplot(235), plot_freq_spectrum(fp.fft2(im2), 'Image Spectrum after LPF', cmap=cmap)
plt.subplot(236), plot_image(im2.astype(np.uint8), 'Output Image')
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_258_0.png)

![](img/153f6c46a9f2922da974216665473a78_258_1.png)

![](img/153f6c46a9f2922da974216665473a78_258_2.png)

![](img/153f6c46a9f2922da974216665473a78_258_3.png)

![](img/153f6c46a9f2922da974216665473a78_258_4.png)

![](img/153f6c46a9f2922da974216665473a78_258_5.png)

## 使用高斯滤波器进行抗锯齿降采样

要减小图像尺寸，我们需要对图像进行降采样。新小图像中的每个像素对应于原始大图像中的多个像素。从原始图像中丢弃像素可以帮助降低图像分辨率，但这可能引入空间混叠（例如，**摩尔**图案），并导致像素化效果差的输出图像。为防止这种情况，需要在降采样前使用抗锯齿滤波器来去除高于**奈奎斯特**频率的频率分量。

在本问题中，你将学习一种简单的抗锯齿技术，该技术可以通过在降采样前简单地应用低通滤波器来实现。以下是步骤：

导入所需的附加库。读取输入图像并将其转换为浮点数（以便所有像素值介于0和1之间）。这里，我们将使用一张砖墙的RGB彩色图像作为输入。现在，我们的目标是通过将高度和宽度各减小三倍来将图像尺寸减小九倍，如下所示：

```
from skimage.filters import gaussian
from skimage import img_as_float
#im = rgb2gray(imread('images/Img_03_03.jpg'))
im = img_as_float(imread('images/Img_03_08.jpg'))
print(im.shape)
#(480, 720, 3)
```

在降采样之前，应用高斯滤波器（以平滑图像）进行抗锯齿，作为预处理步骤，使用以下代码行。我们将使用`skimage.filters.gaussian()`函数对图像应用高斯模糊，但你也可以尝试使用`scipy.ndimage.gaussian_filter()`函数。

```
im_blurred = gaussian(im, sigma=1.25, multichannel=True)
```

从原始图像中，在x和y方向上每隔三个像素选取一个像素，以计算较小图像中的像素值。比较未使用高斯滤波器（存在混叠）进行降采样所获得的输出图像质量。以下代码块将执行上述步骤：

```
n = 4 # 创建尺寸小16倍的图像
h, w = im.shape[0] // n, im.shape[1] // n
im_small = np.zeros((h, w, 3))
for i in range(h):
    for j in range(w):
        im_small[i,j] = im[n*i, n*j]
im_small_aa = np.zeros((h, w, 3))
for i in range(h):
    for j in range(w):
        im_small_aa[i,j] = im_blurred[n*i, n*j]
```

绘制原始输入图像如下：

```
plt.figure(figsize=(15,15))
plt.imshow(im), plt.title('Original Image', size=15)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_261_0.png)

绘制未使用抗锯齿的降采样图像如下：

```
plt.figure(figsize=(15,15))
plt.imshow(im_small), plt.title('Resized Image (without Anti-aliasing)', size=15)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_262_0.png)

绘制使用抗锯齿的降采样图像如下：

```
plt.figure(figsize=(15,15))
plt.imshow(im_small_aa), plt.title('Resized Image (with Anti-aliasing)', size=15)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_263_0.png)

正如我们在前面的图中看到的，未使用抗锯齿的降采样图像显示摩尔图案在原始图像中不存在，但使用抗锯齿的图像中该图案几乎不存在。由于高斯模糊是低通滤波器，它从原始输入图像中去除了高频分量；因此，根据采样定理，可以实现高于奈奎斯特率的采样率以避免混叠。

## 在频域使用低通滤波器/陷波滤波器对图像进行去噪

在本问题中，我们将学习如何使用一些频域滤波器（例如，高斯低通滤波器和陷波滤波器）从输入图像中去除噪声。我们将首先使用陷波滤波器去除周期性噪声，然后看看如何使用高斯等低通滤波器去除图像中的脉冲噪声。

## 使用陷波滤波器去除周期性噪声

陷波滤波器，也称为带阻/带除滤波器，从图像的频域表示（通过DFT获得）中阻断/拒绝一些选定的频率，因此得名。它对于从图像中去除周期性噪声很有用。在本节中，你将体验如何使用陷波滤波器从图像中去除周期性噪声，如下所示：

对于本节，我们将使用一张被正弦噪声污染的胸部X光图像。首先，像往常一样，读取图像并将其转换为灰度图。接下来，使用`numpy.fft.fft2()`函数通过以下代码块使用DFT获取功率谱：

```
im_noisy = rgb2gray(imread("images/Img_03_23.jpg"))
F_noisy = fp.fft2((im_noisy))
print(F_noisy.shape)
(380, 400)
```

要从功率谱中找出频率，我们需要搜索功率谱中不寻常的亮点；因此，我们需要一个具有更常见轴刻度的图来定位它们。以下代码显示了为此目的稍作修改的`plot_freq_spectrum`函数版本：

```
def plot_freq_spectrum(F, title, cmap=plt.cm.gray):
    plt.imshow((20*np.log10(0.1 + fp.fftshift(F))).real.astype(int),
               cmap=cmap)
    plt.xticks(np.arange(0, im.shape[1], 25))
    plt.yticks(np.arange(0, im.shape[0], 25))
    plt.title(title, size=20)
```

使用以下几行代码绘制原始噪声图像及其功率谱：

```
plt.figure(figsize=(20,10))
plt.subplot(121), plot_image(im_noisy, 'Noisy Input Image')
plt.subplot(122), plot_freq_spectrum(F_noisy, 'Noisy Image Spectrum')
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_266_0.png)

从前面的图中观察到功率谱中有两个不寻常的亮点，它们可能导致正弦噪声。放大图表并标记和定位这些点。下图显示其中一个点位于*你能猜出第二个点的位置吗？*

![](img/153f6c46a9f2922da974216665473a78_267_0.png)

现在，让我们阻断这两个频率（将相应的系数设置为0），并让我们从修改后的谱返回到空间域，使用以下代码检查是否去除了周期性噪声：

```
F_noisy_shifted = fp.fftshift(F_noisy)
F_noisy_shifted[180,210] = F_noisy_shifted[200,190] = 0
im_out = fp.ifft2(fp.ifftshift(F_noisy_shifted)).real #np.abs()
```

让我们绘制获得的输出图像，看看图像是否恢复如下：

```
#print(signaltonoise(im1, axis=None))
plt.figure(figsize=(10,8))
plot_image(im_out, 'Output Image')
plt.show()
```

### 输出图像

![](img/153f6c46a9f2922da974216665473a78_268_0.png)

正如你从前面的输出中看到的，我们通过阻断这两个频率（从而实现陷波滤波器）去除了周期性噪声。

## 使用scipy fftpack的高斯低通滤波器去除椒盐噪声

在本问题中，你将学习如何使用频域中的低通滤波器从图像中去除脉冲（椒盐）噪声。我们将使用`scipy.fftpack`模块中的`fft2()`函数计算图像的功率谱，然后使用高斯低通滤波器去除噪声（通常对应于高频分量），如下所示：

让我们从使用以下代码导入所需的附加库开始：

```
from scipy import ndimage
from scipy import fftpack
from skimage.util import random_noise
```

读取输入的狮子图像，将其转换为灰度图，并使用以下代码片段向图像添加随机脉冲噪声以获得噪声图像。使用`util`模块中的`random_noise()`函数；该函数的描述如下（摘自文档）：

```
skimage.util.random_noise(image, mode='gaussian', seed=None,
clip=True, **kwargs)
向浮点图像添加各种类型的随机噪声。
```

| image. |
| --- |
| image. image. |
| image. image. image. image. image. image. image. image. image. image. image. image. image. |

| image. |
| --- |
| image. image. image. image. |

```
im = rgb2gray(imread('images/lmg_03_02.jpg'))
noisy = random_noise(im, mode='s&p')
```

现在，计算噪声图像的DFT，并在频域中应用标准差为σ的高斯低通滤波器，随后进行IDFT以获得平滑图像，如以下代码块所示。为此目的使用`scipy.ndimage`模块中的`fourier_gaussian()`函数。以下是该函数的描述：

```
scipy.ndimage.fourier.fourier_gaussian(input, sigma, n=-1, axis=-1, output=None)
```

向浮点图像添加各种类型的随机噪声的函数。

| image. |
| --- |
| image. image. image. |
| image. image. image. image. image. image. |

![](img/153f6c46a9f2922da974216665473a78_272_0.png)

![](img/153f6c46a9f2922da974216665473a78_272_1.png)

![](img/153f6c46a9f2922da974216665473a78_272_2.png)

```
im_freq = fftpack.fft2(im)
noisy_freq = fftpack.fft2(noisy)
sigma = 1 #0.1
noisy_smoothed_freq = ndimage.fourier_gaussian(noisy_freq, sigma=sigma)
noisy_smoothed = fftpack.ifft2(noisy_smoothed_freq)
```

现在，使用以下代码行绘制所有图像及其功率谱：

```
fig, ((ax1, ax2), (ax3, ax4), (ax5, ax6)) = plt.subplots(3, 2, figsize=(20,20))
plt.gray() # 以灰度显示滤波结果
ax1.imshow(im), ax1.axis('off'), ax1.set_title('原始图像', size=20)
ax2.imshow((20*np.log10(0.1 + fftpack.fftshift(im_freq))).real.astype(int))
ax2.set_title('原始图像（频谱）', size=20)
ax3.imshow(noisy), ax3.axis('off'), ax3.set_title('含噪图像', size=20)
ax4.imshow((20*np.log10(0.1 + fftpack.fftshift(noisy_freq))).real.astype(int))
ax4.set_title('含噪图像（频谱）', size=20)
# 虚部是伪影
ax5.imshow(noisy_smoothed.real), ax5.axis('off'), ax5.set_title('输出图像（使用低通滤波器）', size=20)
ax6.imshow((20*np.log10(0.1 + fftpack.fftshift(noisy_smoothed_freq))).real.astype(int))
ax6.set_title('输出图像（频谱）', size=20)

plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_273_0.png)

![](img/153f6c46a9f2922da974216665473a78_273_1.png)

![](img/153f6c46a9f2922da974216665473a78_273_2.png)

![](img/153f6c46a9f2922da974216665473a78_273_3.png)

![](img/153f6c46a9f2922da974216665473a78_273_4.png)

![](img/153f6c46a9f2922da974216665473a78_273_5.png)

从上图可以看出，高斯低通滤波器去除了大部分椒盐噪声（白点/黑点），因为它不允许对应噪声的高频通过；然而，这也会平滑掉图像中的一些精细细节。

我们将在后面的章节中看到，去除脉冲噪声的理想滤波器是中值滤波器。

## 在频域中使用低通滤波器模糊图像

低通滤波器会阻挡高频分量，只允许低频分量通过。因此，对图像应用低通滤波器会得到一张去除了精细细节/边缘和噪声/异常值的图像。这个过程被称为**模糊**（或平滑）图像。它可以作为复杂图像处理任务（例如，分类前的图像增强）之前图像预处理的一部分。在这个问题中，你将学习如何使用不同类型的模糊核与图像进行卷积以生成模糊图像。

## 不同的模糊核与频域卷积

应用于图像的模糊可以是以下几种类型：

**边缘模糊** 这种类型的模糊通常通过卷积显式地应用于图像，例如线性滤波器核，如盒式模糊核或高斯核；它们用于平滑/去除图像中不必要的细节/噪声。

**运动模糊** 这种模糊通常在拍摄时相机抖动时产生，即相机/被拍摄物体处于运动状态。我们可以使用一个**点扩散函数**核来模拟这种模糊。

**失焦（散焦）模糊** 当相机拍摄的物体失焦时，也会产生这种模糊；我们也将使用模糊核来模拟这种模糊。

现在，请按照以下步骤创建三种不同类型的核，并将它们应用于图像以查看结果：

首先，让我们定义一个函数，使用以下代码块返回一个用于边缘模糊的二维高斯（边缘）模糊核。注意，它接受高斯函数的标准差（σ）以及要创建的二维核的大小（例如，sz=15 将创建一个 15x15 的核）作为函数的参数。如图所示，首先创建一个一维高斯核，然后取两个这样的核的外积以返回一个二维核，如下所示：

```
def get_gaussian_edge_blur_kernel(sigma, sz=15):
    # 首先创建一个一维高斯核
    x = np.linspace(-10, 10, sz)

    kernel_1d = np.exp(-x**2/sigma**2)
    kernel_1d /= np.trapz(kernel_1d) # 将总和归一化为1.0
    # 从一维核创建一个二维高斯核
    kernel_2d = kernel_1d[:, np.newaxis] * kernel_1d[np.newaxis, :]
    return kernel_2d
```

接下来，定义以下函数以生成运动模糊核。一条给定长度并沿特定方向（角度）的线将用作卷积核，以创建输入图像的运动模糊版本。

该函数接受模糊的长度和角度，以及模糊核的大小作为参数。它使用 OpenCV-Python 的 `warpAffine()` 函数返回一个核矩阵，该矩阵包含一条线（使用给定长度和给定角度的像素值，以矩阵中心为中心），如下所示：

```
def get_motion_blur_kernel(ln, angle, sz=15):
    kern = np.ones((1, ln), np.float32)
    angle = -np.pi*angle/180
    c, s = np.cos(angle), np.sin(angle)
    A = np.float32([[c, -s, 0], [s, c, 0]])
    sz2 = sz // 2
    A[:,2] = (sz2, sz2) - np.dot(A[:,:2], ((ln-1)*0.5, 0))
    kern = cv2.warpAffine(kern, A, (sz, sz), flags=cv2.INTER_CUBIC)
    return kern
```

最后，定义以下函数以生成失焦核（用于模拟图像的散焦）。一个给定半径的圆将用作卷积核。

此函数接受半径 r（散焦半径）和要生成的核的大小作为输入参数，如下所示：

```
def get_out_of_focus_kernel(r, sz=15):
    kern = np.zeros((sz, sz), np.uint8)
    cv2.circle(kern, (sz, sz), r, 255, -1, cv2.LINE_AA, shift=1)
    kern = np.float32(kern) / 255
    return kern
```

接下来，实现以下函数，该函数在频域中使用图像和卷积核在频域中的逐元素乘法执行卷积（记住卷积定理）。该函数还绘制输入图像、核 PSF 以及通过卷积获得的输出图像，如下所示：

```
def dft_convolve(im, kernel):
    F_im = fp.fft2(im)
    #F_kernel = fp.fft2(kernel, s=im.shape)
    F_kernel = fp.fft2(fp.ifftshift(kernel), s=im.shape)
    F_filtered = F_im * F_kernel
    im_filtered = fp.ifft2(F_filtered)
    cmap = 'RdBu'
    plt.figure(figsize=(20,10))
    plt.gray()
    plt.subplot(131), plt.imshow(im), plt.axis('off'), plt.title('输入图像', size=20)

    plt.subplot(132), plt.imshow(kernel, cmap=cmap), plt.title('核', size=20)
    plt.subplot(133), plt.imshow(im_filtered.real), plt.axis('off'),
    plt.title('输出图像', size=20)
    plt.tight_layout()
    plt.show()
```

让我们将边缘模糊核函数应用于图像，并使用以下代码行绘制输入、核和输出的模糊图像：

```
im = rgb2gray(imread('images/img_03_03.jpg'))
kernel = get_gaussian_edge_blur_kernel(25, 25)
dft_convolve(im, kernel)
```

你将得到以下图形：

![](img/153f6c46a9f2922da974216665473a78_280_0.png)

![](img/153f6c46a9f2922da974216665473a78_280_1.png)

![](img/153f6c46a9f2922da974216665473a78_280_2.png)

现在，将运动模糊核函数应用于图像，并使用以下代码行绘制输入、核和输出的模糊图像：

```
kernel = get_motion_blur_kernel(30, 60, 25)
dft_convolve(im, kernel)
```

你将得到以下图形：

![](img/153f6c46a9f2922da974216665473a78_281_0.png)

最后，将失焦核函数应用于图像，并使用以下代码行绘制输入、核和输出的模糊图像。你将得到一个跟在代码块后面的图形：

```
kernel = get_out_of_focus_kernel(15, 20)
dft_convolve(im, kernel)
```

![](img/153f6c46a9f2922da974216665473a78_281_1.png)

## 使用 scipy.ndimage 频域滤波器进行模糊处理

scipy ndimage 模块提供了一系列函数，用于在频域中对图像应用低通滤波器。以下几小节将通过示例演示其中一些滤波器。

## 使用 fourier_gaussian

让我们使用 `scipy.ndimage` 库中的 `fourier_gaussian()` 函数，在频域中使用高斯核进行卷积，如下所示：

首先，读取输入的 Lena 灰度图像，并使用以下代码行通过 FFT 获取其频域表示：

```python
im = imread('images/Img_03_31.png')
freq = fp.fft2(im)
```

现在，使用 `fourier_gaussian()` 函数，通过以下代码块，使用高斯核的不同标准差（σ）值来获取 Lena 图像的模糊版本。绘制输入和输出图像以及功率谱。

```python
fig, axes = plt.subplots(2, 3, figsize=(20,15))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.gray() # show the filtered result in grayscale
axes[0, 0].imshow(im), axes[0, 0].set_title('Original Image', size=20)
axes[1, 0].imshow((20*np.log10(0.1 + fp.fftshift(freq))).real.astype(int)), axes[1, 0].set_title('Original Image Spectrum', size=20)
i = 1
for sigma in [3,5]:
    convolved_freq = ndimage.fourier_gaussian(freq, sigma=sigma)
    convolved = fp.ifft2(convolved_freq).real # the imaginary part is an artifact

    axes[0, i].imshow(convolved)
    axes[0, i].set_title(r'Output with FFT Gaussian Blur, $\sigma$={}'.format(sigma), size=20)
    axes[1, i].imshow((20*np.log10(0.1 + fp.fftshift(convolved_freq))).real.astype(int))
    axes[1, i].set_title(r'Spectrum with FFT Gaussian Blur, $\sigma$={}'.format(sigma), size=20)
    i += 1
for a in axes.ravel():
    a.axis('off')
plt.show()
```

下图显示了上述代码块的输出：

![](img/153f6c46a9f2922da974216665473a78_285_0.png)

![](img/153f6c46a9f2922da974216665473a78_285_1.png)

![](img/153f6c46a9f2922da974216665473a78_285_2.png)

![](img/153f6c46a9f2922da974216665473a78_285_3.png)

![](img/153f6c46a9f2922da974216665473a78_285_4.png)

![](img/153f6c46a9f2922da974216665473a78_285_5.png)

从上图中可以注意到，高斯核的 σ 值越大，输出图像就越模糊，因为低通滤波器（LPF）会阻断更多的高频成分。

## 使用 fourier_uniform

`scipy.ndimage` 模块中的 `fourier_uniform()` 函数实现了一个多维均匀傅里叶滤波器。频率数组会乘以给定尺寸的盒式核的傅里叶变换。以下代码块演示了如何使用低通滤波器（平均滤波器）来模糊 Lena 灰度图像：

如前所述，读取图像并通过 DFT 获取其频域表示。

然后，使用 `fourier_uniform()` 函数，对功率谱应用一个 10x10 的盒式核（由参数指定），以获得平滑的输出，如下所示：

```python
im = imread('images/Img_03_31.png')
freq = fp.fft2(im)
freq_uniform = ndimage.fourier_uniform(freq, size=10)
```

使用以下代码片段绘制输入和模糊后的图像：

```python
fig, (axes1, axes2) = plt.subplots(1, 2, figsize=(20,10))
plt.gray() # show the result in grayscale
im1 = fp.ifft2(freq_uniform)
axes1.imshow(im), axes1.axis('off')
axes1.set_title('Original Image', size=20)
axes2.imshow(im1.real) # the imaginary part is an artifact
axes2.axis('off')
axes2.set_title('Blurred Image with Fourier Uniform', size=20)

plt.tight_layout()
plt.show()
```

下图显示了上述代码块的输出：

![](img/153f6c46a9f2922da974216665473a78_287_0.png)

使用下一个代码块来显示应用盒式核后的图像功率谱，如下所示：

```python
plt.figure(figsize=(10,10))
plt.imshow((20*np.log10(0.1 +
fp.fftshift(freq_uniform))).real.astype(int))
plt.title('Frequency Spectrum with fourier uniform', size=20)
plt.show()
```

下图显示了上述代码块的输出：

![](img/153f6c46a9f2922da974216665473a78_288_0.png)

## 使用 fourier_ellipsoid

使用与上一节相同的代码，只需将一行代码替换为使用椭球核，如下所示，即可生成使用椭球核的模糊输出图像：

如前所述，对图像的功率谱应用 `fourier_ellipsoid()` 函数，并使用以下代码行通过 IDFT 在空间域中获取模糊的输出图像：

```python
freq_ellipsoid = ndimage.fourier_ellipsoid(freq, size=10)
im1 = fp.ifft2(freq_ellipsoid)
```

使用以下代码片段绘制输入和模糊后的图像：

```python
fig, (axes1, axes2) = plt.subplots(1, 2, figsize=(20,10))
axes1.imshow(im), axes1.axis('off')
axes1.set_title('Original Image', size=20)
axes2.imshow(im1.real) # the imaginary part is an artifact
axes2.axis('off')
axes2.set_title('Blurred Image with Fourier Ellipsoid', size=20)
plt.tight_layout()
plt.show()
```

下图显示了上述代码块的输出：

![](img/153f6c46a9f2922da974216665473a78_290_0.png)

同样，使用以下代码片段创建一个类似下图的图形，显示应用椭球核后的图像频谱：

```python
plt.figure(figsize=(10,10))
plt.imshow((20*np.log10(0.1 + fp.fftshift(freq_ellipsoid))).real.astype(int))
plt.title('Frequency Spectrum with Fourier ellipsoid', size=20)
plt.show()
```

下图显示了上述代码块的输出：

![](img/153f6c46a9f2922da974216665473a78_291_0.png)

## 使用 scipy.fftpack 实现高斯模糊低通滤波器

到目前为止，我们一直在使用 `numpy.fft` 模块的二维 FFT 实现。在本节中，你将看到如何使用 `scipy.fftpack` 模块的 `fft2()` 函数来实现相同的目的。以下是步骤：

我们将使用一张人脑的灰度 CT 扫描图像作为输入。使用 FFT 从图像创建二维频率响应数组，如下所示：

```python
#im = rgb2gray(imread('images/Img_03_04.jpg'))
im = rgb2gray(imread('images/Img_03_11.jpg'))
freq = fp.fft2(im)
```

通过取两个一维高斯核的外积，在空间域中创建一个高斯二维核（用作低通滤波器），如下所示：

```python
kernel = np.outer(signal.gaussian(im.shape[0], 1), signal.gaussian
(im.shape[1], 1))
#assert(freq.shape == kernel.shape)
```

使用 DFT 获取高斯核的频率响应，如下所示：

```python
freq_kernel = fp.fft2(fp.ifftshift(kernel))
```

使用卷积定理，通过逐元素乘法在频域中将低通滤波器与输入图像进行卷积：

```python
convolved = freq*freq_kernel # by the Convolution theorem
```

使用 IFFT 获取输出图像。请注意，为了正确显示输出图像，你可能需要缩放输出图像，如下所示：

```python
im_blur = fp.ifft2(convolved).real
im_blur = 255 * im_blur / np.max(im_blur)
```

使用以下代码块绘制图像、高斯核以及在频域中卷积后获得的图像的功率谱。请注意，使用 Matplotlib 颜色图（例如 `coolwarm`）和右侧关联的颜色条，我们可以了解不同坐标处频率响应的值，如下所示：

```python
plt.figure(figsize=(20,20))
plt.subplot(221), plt.imshow(kernel, cmap='coolwarm'), plt.colorbar()
plt.title('Gaussian Blur Kernel', size=20)
# center the frequency response
plt.subplot(222)
plt.imshow((20*np.log10(0.01 +
fp.fftshift(freq_kernel))).real.astype(int), cmap='inferno')
plt.colorbar()
plt.title('Gaussian Blur Kernel (Freq. Spec.)', size=20)
plt.subplot(223), plt.imshow(im, cmap='gray'), plt.axis('off'),
plt.title('Input Image', size=20)
plt.subplot(224), plt.imshow(im_blur, cmap='gray'), plt.axis ('off'),
plt.title('Output Blurred Image', size=20)
plt.tight_layout()
plt.show()
```

下图显示了上述代码块的输出：

![](img/153f6c46a9f2922da974216665473a78_295_0.png)

![](img/153f6c46a9f2922da974216665473a78_295_1.png)

![](img/153f6c46a9f2922da974216665473a78_295_2.png)

![](img/153f6c46a9f2922da974216665473a78_295_3.png)

为了在三维中绘制输入/输出图像和核的功率谱，让我们定义以下函数。我们将使用 `mpl_toolkits.mplot3d` 中的 `plot_surface()` 函数，根据作为二维数组传入的相应 Y 和 Z 值，获取功率谱的三维图，如下所示：

```python
def plot_3d(X, Y, Z, cmap=plt.cm.seismic):
    fig = plt.figure(figsize=(20,20))
    ax = fig.gca(projection='3d')
```

使用以下代码，以3D形式绘制高斯核的频率响应，其中`plot_3d()`函数沿用之前的定义：

```python
Y = np.arange(freq.shape[0]) #-freq.shape[0]//2,freq.shape[0]-
                              freq.shape[0]//2)
X = np.arange(freq.shape[1]) #-freq.shape[1]//2,freq.shape[1]-
                              freq.shape[1]//2)
X, Y = np.meshgrid(X, Y)
Z = (20*np.log10(0.01 + fp.fftshift(freq_kernel))).real
plot_3d(X,Y,Z)
```

下图展示了高斯低通滤波器核的功率谱在3D中的样子：

![](img/153f6c46a9f2922da974216665473a78_297_0.png)

使用以下代码行，以3D形式绘制CT输入图像的功率谱：

```python
Z = (20*np.log10(0.01 + fp.fftshift(freq))).real
plot_3d(X,Y,Z)
```

![](img/153f6c46a9f2922da974216665473a78_298_0.png)

最后，使用以下代码行，以3D形式绘制输出图像（通过将高斯核与输入图像卷积获得）的功率谱：

```python
Z = (20*np.log10(0.01 + fp.fftshift(convolved))).real
plot_3d(X,Y,Z)
```

![](img/153f6c46a9f2922da974216665473a78_299_0.png)

从上述输出图像的频率响应可以看出，高频分量被衰减，导致精细细节的平滑/丢失，从而产生模糊的输出图像。

## 使用scipy.signal中的fftconvolve在频域对彩色图像进行卷积

在本节中，你将学习如何使用`scipy.signal`模块的`fftconvolve()`函数，对RGB彩色输入图像进行频域卷积，生成RGB彩色模糊输出图像。下表描述了该函数（相关部分摘自SciPy文档）：

```
scipy.signal.fftconvolve(in1, in2, mode='full', axes=None)
使用FFT对两个N维数组in1和in2进行卷积，输出大小由mode参数决定。
```

| 参数。 |
| --- |
| 参数。参数。参数。 |
| 参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。 |
| 参数。参数。参数。参数。参数。参数。参数。参数。 |
| 参数。 |
| 参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。参数。 |

卷积模式如下：

输出是输入的完整离散线性卷积（默认）。

输出仅包含不依赖于零填充的元素。`in1`或`in2`中至少有一个在每个维度上必须与另一个一样大。

输出与`in1`大小相同，并且相对于输出居中。

现在，让我们按照以下步骤，使用`fftconvolve()`实现*高斯低通滤波器*和*拉普拉斯高通滤波器*。

首先，导入所需的包并读取老虎的输入RGB图像，使用以下代码行：

```python
from skimage import img_as_float
from scipy import signal
im = img_as_float(plt.imread('images/Img_03_07.jpg'))
```

使用我们之前实现的函数`get_gaussian_edge_blur_kernel()`创建一个大小为15x15、σ = 10的高斯核。

使用`np.newaxis`将核重塑为15x15x1，并使用`signal.fftconvolve()`，模式如下：

```python
kernel = get_gaussian_edge_blur_kernel(sigma=10, sz=15)
im1 = signal.fftconvolve(im, kernel[:, :, np.newaxis], mode='same')
im1 = im1 / np.max(im1)
```

如前所述，上述代码片段中使用的`mode='same'`强制输出形状与输入数组形状相同（即避免边界效应）。

现在，让我们使用拉普拉斯高通滤波器核，并通过以下代码块使用相同的函数应用频域卷积。

请注意，你可能需要缩放/裁剪输出图像，以将其保持在绘制具有浮点像素值的图像所需的[0,1]范围内，如下所示：

```python
kernel = np.array([[0,-1,0],[-1,4,-1],[0,-1,0]])
im2 = signal.fftconvolve(im, kernel[:, :, np.newaxis], mode='same')
im2 = im2 / np.max(im2)
im2 = np.clip(im2, 0, 1)
```

最后，使用以下代码片段绘制使用卷积创建的输入和输出图像。

```python
plt.figure(figsize=(20,10))
plt.subplot(131), plt.imshow(im), plt.axis('off'), plt.title ('original image', size=20)
plt.subplot(132), plt.imshow(im1), plt.axis('off'), plt.title ('output with Gaussian LPF', size=20)
plt.subplot(133), plt.imshow(im2), plt.axis('off'), plt.title ('output with Laplacian HPF', size=20)
plt.tight_layout()
plt.show()
```

下图显示了原始图像以及输出图像：

![](img/153f6c46a9f2922da974216665473a78_304_0.png)

正如预期的那样，高斯低通滤波器使图像模糊，而拉普拉斯高通滤波器提取图像中的精细细节（边缘）（对应于高频）。

## 使用频域中的高通滤波器（HPF）进行边缘检测

高通滤波器是指一类滤波器，它只允许图像频率响应（通过DFT获得）中的高频通过，并阻止所有超过截止值的低频。图像通过逆DFT重建，由于高频分量对应于边缘、细节、噪声等，高通滤波器倾向于提取或增强它们。在本问题中，你将学习如何使用OpenCV-Python的FFT实现来实现几种高通滤波器，如理想高通滤波器、高斯高通滤波器和巴特沃斯高通滤波器。

下图列出了几种流行高通滤波器的频率响应函数$H$：

| 理想高通滤波器 | 高斯高通滤波器 | 巴特沃斯高通滤波器 |
| :--- | :--- | :--- |
| $H(u,v) = \begin{cases} 0 & D(u,v) \leq D_0 \\ 1 & D(u,v) > D_0 \end{cases}$ | $H(u,v) = 1 - e^{-D^2(u,v)/(2D_0^2)}$ | $H(u,v) = \frac{1}{1+\left(\frac{D_0}{D(u,v)}\right)^{2n}}$ |
| $D(u,v) = \sqrt{u^2 + v^2}$ | $D_0 = \text{截止频率}$ | $n: \text{滤波器阶数}$ |

现在，让我们按照以下步骤，使用OpenCV-Python的FFT/IFFT函数实现上述高通滤波器：

首先，定义以下函数以在Python中实现2D DFT。你需要执行以下操作：

将输入图像转换为浮点型

使用`cv2.dft()`函数应用DFT以获得复数输出

将原点从左上角移动到图像中心

提取幅度和相位图像并返回，如下所示：

```python
def dft2(im):
    freq = cv2.dft(np.float32(im), flags = cv2.DFT_COMPLEX_OUTPUT)
    freq_shift = np.fft.fftshift(freq)
    mag, phase = freq_shift[:,:,0], freq_shift[:,:,1]
    return mag + 1j*phase
```

现在，定义以下函数以计算2D-IDFT。步骤如下：

从复数功率谱输入中分离幅度和相位

将幅度提升到接近1的某个幂；大于1的值会增加对比度；小于1的值会降低对比度

将幅度和相位转换为笛卡尔实部和虚部

将笛卡尔分量组合成一个复数图像

将原点从中心移动到左上角

使用`cv2.idft()`计算IDFT以获得复数输出

将复数分量再次组合成空间域图像，如下所示：

`cv2.idft(src, flags, nonzeroRows)`
计算1D或2D数组的逆离散傅里叶变换。

| 数组。 |
| --- |
| 数组。数组。 |

| 数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。数组。 |
| --- |
| 数组。 |
| 数组。数组。数组。数组。数组。数组。数组。数组。数组。 |

默认情况下，`cv2.dft()`和`cv2.idft()`都不会对结果进行缩放。因此，你应该显式地将`DFT_SCALE`传递给dft或idft中的任何一个，以使这些变换互为逆变换，如下所示：

```python
def idft2(freq):
    real, imag = freq.real, freq.imag
    back = cv2.merge([real, imag])
    back_ishift = np.fft.ifftshift(back)
    im = cv2.idft(back_ishift, flags=cv2.DFT_SCALE)
```

现在，让我们使用前面描述的公式来实现上述高通滤波器（HPF）。每个函数接受一个大小参数 `sz`，用于返回给定截止频率 `Do` 的核大小，如下所示：

```python
def ideal(sz, Do):
    h, w = sz
    u, v = np.meshgrid(range(-w//2, w//2), range(-h//2, h//2))
    return np.sqrt(u**2 + v**2) > Do
```

```python
def gaussian(sz, Do):
    h, w = sz
    u, v = np.meshgrid(range(-w//2, w//2), range(-h//2, h//2))
    return 1 - np.exp(-(u**2 + v**2) / (2 * Do**2))
```

```python
def butterworth(sz, Do, n=1):
    h, w = sz
    u, v = np.meshgrid(range(-w//2, w//2), range(-h//2, h//2))
    return 1 / (1 + (Do / (0.01 + np.sqrt(u**2 + v**2)))**(2 * n))
```

实现以下函数，该函数接受一个输入图像、一个高通滤波器函数和一个截止频率列表，用于绘制应用高通滤波器于输入图像后获得的输入/输出图像，以及不同截止频率下高通滤波器的功率谱，如下所示：

```python
def plot_HPF(im, f, Dos):
    freq = dft2(im)
    fig = plt.figure(figsize=(20, 20))
    plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
    i = 1
    for Do in Dos:
        freq_kernel = f(im.shape, Do)
        convolved = freq * freq_kernel  # by the Convolution theorem
        im_convolved = idft2(convolved).real
        im_convolved = (255 * im_convolved / np.max(im_convolved)).astype(np.uint8)
        plt.subplot(2, 2, i)
        last_axes = plt.gca()
        img = plt.imshow((20 * np.log10(0.01 + freq_kernel)).astype(int), cmap='coolwarm')
        divider = make_axes_locatable(img.axes)
        cax = divider.append_axes("right", size="5%", pad=0.05)
        fig.colorbar(img, cax=cax)
        plt.sca(last_axes)
        plt.title('{} HPF Kernel (freq)'.format(f.__name__), size=20)
        plt.subplot(2, 2, i + 2)
        plt.imshow(im_convolved)
        plt.axis('off')
        plt.title(r'output with {} HPF ($D_o$={})'.format(f.__name__, Do), size=20)
        i += 1
    plt.show()
```

实现以下函数，用于绘制应用给定高通滤波器函数（由一组截止频率参数化）于输入图像后获得的输出图像对应的3D频率响应，如下所示：

```python
def plot_HPF_3d(im, f, Dos):
    freq = dft2(im)
    fig = plt.figure(figsize=(20, 10))
    plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
    i = 1
    for Do in Dos:
        freq_kernel = f(im.shape, Do)
        convolved = freq * freq_kernel  # by the Convolution theorem
        Y = np.arange(freq_kernel.shape[0])
        X = np.arange(freq_kernel.shape[1])
        X, Y = np.meshgrid(X, Y)
        Z = (20 * np.log10(0.01 + convolved)).real
        ax = fig.add_subplot(1, 2, i, projection='3d')
        surf = ax.plot_surface(X, Y, Z, cmap=plt.cm.coolwarm, linewidth=0, antialiased=False)
        ax.zaxis.set_major_locator(LinearLocator(10))
        ax.zaxis.set_major_formatter(FormatStrFormatter('%.02f'))
        ax.set_xlabel('F1', size=30)
        ax.set_ylabel('F2', size=30)
        plt.title(r'output with {} HPF (freq)'.format(f.__name__, Do), size=20)
        fig.colorbar(surf, shrink=0.5, aspect=10)
        i += 1
    plt.show()
```

实现以下函数，用于绘制给定核函数大小和截止频率的高通滤波器核的3D功率谱：

```python
def plot_filter_3d(sz, f, Dos, cmap=plt.cm.coolwarm):
    fig = plt.figure(figsize=(20, 10))
    plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
    i = 1
    for Do in Dos:
        freq_kernel = f(sz, Do)
        Y = np.arange(freq_kernel.shape[0])
        X = np.arange(freq_kernel.shape[1])
        X, Y = np.meshgrid(X, Y)
        Z = (20 * np.log10(0.01 + freq_kernel)).real
        ax = fig.add_subplot(1, 3, i, projection='3d')
        surf = ax.plot_surface(X, Y, Z, cmap=cmap, linewidth=0, antialiased=False)
        ax.zaxis.set_major_locator(LinearLocator(10))
        ax.zaxis.set_major_formatter(FormatStrFormatter('%.02f'))
        ax.set_xlabel('F1', size=30)
        ax.set_ylabel('F2', size=30)
        ax.set_title('{} HPF Kernel (freq)'.format(f.__name__), size=20)
        fig.colorbar(surf, shrink=0.5, aspect=10)
        i += 1
```

我们将在此问题中使用灰度摄像师图像，如下所示：

```python
im = plt.imread('images/Img_03_12.png')
im = rgb2gray(im)
```

```python
plt.figure(figsize=(7, 12))
plt.imshow(im)
plt.axis('off')
plt.title('original image')
plt.show()
```

以下代码行显示以下图像：

![](img/153f6c46a9f2922da974216665473a78_312_0.png)

我们将演示几个不同截止频率值下的高通滤波器，如下所示：

```python
Do = [10, 30]
```

使用前面定义的 `plot_HPF()` 函数绘制理想高通滤波器的频率响应以及输入/输出图像，使用以下代码片段：

```python
plot_HPF(im, ideal, Do)
```

![](img/153f6c46a9f2922da974216665473a78_313_0.png)

![](img/153f6c46a9f2922da974216665473a78_313_1.png)

![](img/153f6c46a9f2922da974216665473a78_313_2.png)

![](img/153f6c46a9f2922da974216665473a78_313_3.png)

如上图所示，理想高通滤波器衰减了图像中的低频分量；同时（由于陡峭的0-1过渡），它引入了振铃伪影（图像中陡峭过渡附近的虚假模式）。

接下来，让我们使用前面定义的 `plot_HPF_3d()` 函数绘制不同截止频率下输出图像的频率响应，使用以下代码片段：

```python
plot_filter_3d(im.shape, ideal, Do)
```

![](img/153f6c46a9f2922da974216665473a78_314_0.png)

![](img/153f6c46a9f2922da974216665473a78_314_1.png)

现在，让我们使用 `plot_filter_3d()` 函数绘制不同截止频率下理想高通滤波器核的功率谱：

```python
plot_filter_3d(im.shape, ideal, Do)
```

![](img/153f6c46a9f2922da974216665473a78_315_0.png)

![](img/153f6c46a9f2922da974216665473a78_315_1.png)

接下来，使用 `plot_HPF()` 函数绘制高斯高通滤波器的频率响应以及输入/输出图像，如下所示：

```python
plot_HPF(im, gaussian, Do)
```

![](img/153f6c46a9f2922da974216665473a78_316_0.png)

![](img/153f6c46a9f2922da974216665473a78_316_1.png)

![](img/153f6c46a9f2922da974216665473a78_316_2.png)

![](img/153f6c46a9f2922da974216665473a78_316_3.png)

从上图可以看出，高斯高通滤波器衰减了图像中的低频分量；同时，它消除了理想高通滤波器情况下引入的振铃伪影。

接下来，让我们使用前面定义的 `plot_HPF_3d()` 函数绘制不同截止频率下输出图像的频率响应，使用以下代码：

```python
plot_HPF_3d(im, gaussian, Do)
```

![](img/153f6c46a9f2922da974216665473a78_317_0.png)

![](img/153f6c46a9f2922da974216665473a78_317_1.png)

现在，让我们使用 `plot_filter_3d()` 函数绘制不同截止频率下高斯高通滤波器核的功率谱：

```python
plot_filter_3d(im.shape, gaussian, Do)
```

![](img/153f6c46a9f2922da974216665473a78_317_2.png)

![](img/153f6c46a9f2922da974216665473a78_317_3.png)

接下来，使用 `plot_HPF()` 函数绘制巴特沃斯高通滤波器的频率响应以及输入/输出图像，如下所示：

```python
plot_HPF(im, butterworth, Do)
```

![](img/153f6c46a9f2922da974216665473a78_318_0.png)

![](img/153f6c46a9f2922da974216665473a78_318_1.png)

![](img/153f6c46a9f2922da974216665473a78_318_2.png)

![](img/153f6c46a9f2922da974216665473a78_318_3.png)

接下来，让我们使用前面定义的 `plot_HPF_3d()` 函数绘制不同截止频率下输出图像的频率响应，使用以下代码：

```python
plot_HPF_3d(im, butterworth, Do)
```

![](img/153f6c46a9f2922da974216665473a78_319_0.png)

![](img/153f6c46a9f2922da974216665473a78_319_1.png)

现在，让我们使用 `plot_filter_3d()` 函数绘制不同截止频率下巴特沃斯高通滤波器核的功率谱：

```python
plot_filter_3d(im.shape, butterworth, Do)
```

## 同态滤波器的实现

**同态滤波**是一种用于去除图像中乘性噪声的技术；它最常用于校正图像中的非均匀照明。根据图像形成的光照-反射模型，图像 $f(x, y)$ 可以由以下两个分量表征：

照射到被观察场景上的光源强度。

场景中物体反射的光量。

根据该模型，图像中任意像素的强度（即物体上某点反射的光量）是场景照明与场景中物体反射率的乘积。傅里叶变换在加法下是线性和结合的，但在乘法下不是结合的。因此，傅里叶方法仅在噪声可以建模为原始图像的加性项时，才适用于从图像中去除噪声。

然而，如果图像的缺陷（例如，不均匀照明）必须建模为乘性而非加性，则直接应用傅里叶方法是不合适的。这正是同态滤波器的用武之地；对于这种滤波器，首先通过对数域变换将乘性分量转换为加性分量。然后，在对数域中使用高通滤波器来去除低频照明分量，同时保留高频反射分量。

同态滤波的基本步骤如下图所示，输入图像为 $f(x, y)$，滤波器的输出为 $g(x, y)$：

在本问题中，我们将学习如何使用巴特沃斯高通滤波器实现同态滤波器。以下是您需要遵循的步骤：

首先，让我们使用以下代码行导入实现同态滤波器所需的附加函数：

```
from skimage.filters import sobel, threshold_otsu
```

让我们定义以下实现同态滤波的函数。频域中的同态滤波器 $H(u,v)$ 将表示如下：

其中和是两个合理的参数。

为避免对数域中的未定义操作，向输入添加常数1以确保对数的输入始终 $\ge 1$，最后，从输出中减去该1，如下所示：

```
def homomorphic_filter(im, Do, g_l=0, g_h=1, n=1):

    im_log = np.log(im.astype(np.float)+1)
    im_fft = dft2(im_log)
    H = (g_h - g_l) * butterworth(im.shape, Do, n) + g_l
    #H = np.fft.ifftshift(H)
    im_fft_filt = H*im_fft
    #im_fft_filt = np.fft.ifftshift(im_fft_filt)
    im_filt = idft2(im_fft_filt)
    im = np.exp(im_filt.real)-1
    im = np.uint8(255*im/im.max())
    return im
```

读取输入图像（具有非均匀照明），将其转换为灰度图（确保像素值在0-255范围内），然后通过调用前述函数应用同态滤波器。

此处，用于巴特沃斯滤波器的截止频率（阶数 n= 2）为

和参数分别设置为0.3和（尝试其他值，但注意 >，如下所示：

```
image = rgb2gray(imread('images/Img_03_13.jpg'))
image_filtered = homomorphic_filter(image, Do=30, n=2, g_l=0.3, g_h=1)
```

使用sobel滤波器从原始图像中提取边缘。使用Otsu最优阈值法创建二值边缘图像，如下所示：

```
image_edges = sobel(image)
image_edges = image_edges <= threshold_otsu(image_edges)
```

现在，使用sobel滤波器从经过同态滤波器变换的图像中提取边缘，使用以下代码行：

```
image_filtered_edges = sobel(image_filtered)
image_filtered_edges = image_filtered_edges <= threshold_otsu(image_filtered_edges)
```

最后，绘制输入图像和通过同态滤波器获得的输出图像，以及提取的边缘，如下所示：

```
plt.figure(figsize=(21,17))
plt.gray()
plt.subplots_adjust(0,0,1,0.95,0.01,0.05)
plt.subplot(221), plt.imshow(image), plt.axis('off'), plt.title ('original image', size=20)
plt.subplot(222), plt.imshow(image_filtered), plt.axis('off'),
plt.title('filtered image', size=20)
plt.subplot(223), plt.imshow(image_edges), plt.axis('off'),
plt.title('original image edges', size=20)
plt.subplot(224), plt.imshow(image_filtered_edges), plt.axis ('off'),
plt.title('filtered image edges', size=20)
plt.show()
```

下图显示了输出：

如上图所示，获得的输出图像中的照明更加均匀，从而在原始图像的暗区中呈现出精细的细节/边缘。

## 总结

在本章中，我们涵盖了频域图像处理的基本概念及相关问题，包括采样、卷积和频域滤波器。至此，您应该能够应用不同类型的频域滤波器（例如，低通、高通和陷波滤波器），使用不同的Python库（如opencv-python）将图像与不同的核（例如，模糊核）进行卷积。在下一章中，我们将继续讨论频域图像处理，并探讨一些高级问题，如图像压缩、图像融合和数字水印。

## 问题

证明为以下两张摄影师图像获得的DFT看起来像下一张图中的那些。*你能解释一下区别吗？*

图像 1

图像 2

DFT 1

DFT 2

证明为以下两张图像（一条对角线和一张随机噪声图像）获得的DFT看起来像下面这样。
*你能解释一下原因吗？*

绘制不同低通滤波器核（例如，高斯/盒式核和运动/散焦模糊核）在不同参数值（例如，高斯的σ）下以及不同高通滤波器核的功率谱。*哪个核可能产生以下输出？*

绘制不同模糊核的功率谱；它们应该看起来像下图所示的那些：

频域中的理想、高斯和巴特沃斯低通滤波器定义如下：

| 理想低通滤波器 | 高斯低通滤波器 | 巴特沃斯低通滤波器 |
| :--- | :--- | :--- |
| $H(u,v) = \begin{cases} 0 & D(u,v) > D_0 \\ 1 & D(u,v) \le D_0 \end{cases}$ | $H(u,v) = e^{-D^2(u,v)/(2D_0^2)}$ | $H(u,v) = \frac{1}{1 + \left(\frac{D(u,v)}{D_0}\right)^{2n}}$ |
| $D(u,v) = \sqrt{u^2 + v^2}$ | $D_0 = \text{截止频率}$ | $n: \text{滤波器阶数}$ |

绘制低通滤波器核的功率谱，将它们应用于摄影师图像，并绘制输出图像/功率谱。对于巴特沃斯滤波器，输出应如下图所示：

以下方程定义了拉普拉斯高通滤波器的频率响应函数：$H(u, v) = +$

在频域中实现它（我们已经了解了如何在空间域应用拉普拉斯核）。你在摄像师图像上获得的输出应如下所示。

![](img/153f6c46a9f2922da974216665473a78_333_0.png)

![](img/153f6c46a9f2922da974216665473a78_333_1.png)

![](img/153f6c46a9f2922da974216665473a78_333_2.png)

![](img/153f6c46a9f2922da974216665473a78_333_3.png)

## 关键术语

FFT, DFT, LPF, HPF, Notch, Edge detection, Convolution, Motion blur, Defocus blur, Kernel, Gaussian, Laplacian, Butterworth

### 参考文献

https://docs.scipy.org/doc/scipy/reference/signal.html

https://numpy.org/doc/stable/reference/routines.fft.html

https://sandipanweb.wordpress.com/2020/06/21/fourier-series-and-differential-equations-with-some-applications/

https://matplotlib.org/mpl_toolkits/mplot3d/tutorial.html

https://www.amazon.com/Hands-Image-Processing-Python-interpretation-ebook/dp/B07J664F9S

# 第四章

## 离散余弦/小波变换与反卷积

## 引言

本章是前一章的延续，前一章我们开始讨论基于采样、卷积、DFT和频域滤波器的图像处理问题。在本章中，我们将基于你在前一章学到的概念，从模板匹配开始。我们将学习如何使用频域滤波器，例如，来重建/去噪图像。我们还将学习使用离散余弦和小波变换来解决一些问题（例如，图像去噪和图像压缩）。这些操作将使用流行的Python库（如numpy）中的函数来实现。

### 结构

本章组织如下：

- 目标
- 问题
- 使用频域相位相关的模板匹配
- 使用**离散余弦变换**进行图像压缩
- 使用**离散余弦变换**进行图像去噪
- 用于图像去模糊的反卷积
- 模糊检测
- 使用SimpleITK反卷积滤波器进行非盲去模糊
- 使用scikit-image恢复模块函数进行非盲去模糊
- 使用小波进行图像去噪
- 小波基础
- 使用pywt的小波图像去噪
- 使用scikit-image恢复的小波图像去噪
- 使用小波进行图像融合
- 使用DCT的安全扩频数字水印
- 总结
- 问题
- 关键术语
- 参考文献

### 目标

学完本章后，你应该能够

- 实现模板匹配以在目标图像中查找模板图像模式
- 实现用于乘性噪声去除的同态滤波器
- 使用陷波滤波器/离散余弦/小波变换对图像去噪
- 使用反卷积恢复图像
- 应用小波进行图像融合
- 实现频域数字水印算法

## 使用频域相位相关的模板匹配

**相位相关**是一种可用于估计两个相似图像之间相对平移偏移的方法。它通常用于图像配准，并依赖于图像的频域表示，通常通过快速傅里叶变换计算。下图说明了使用相位相关在目标图像中匹配模板图像的步骤，这是我们在本节中将要解决的问题：

![](img/153f6c46a9f2922da974216665473a78_341_0.png)

现在，让我们开始实现；以下是步骤：

首先，按如下方式导入你将需要的额外函数：

```
import scipy.fftpack as fp
from skimage.color import rgb2gray, gray2rgb
from skimage.draw import rectangle_perimeter
```

按如下方式读取目标图像和模板图像：

```
im = 255*rgb2gray(imread('images/Img_03_04.jpg'))
im_tm = 255*rgb2gray(imread('images/Img_03_22.png'))
```

按如下方式计算两个图像的离散二维傅里叶变换：

```
F = fp.fftn(im)
F_tm = fp.fftn(im_tm, shape=im.shape)
```

通过取第二个结果的复共轭、逐元素地将傅里叶变换相乘并逐元素地归一化该乘积来计算互功率谱。

通过应用逆傅里叶变换获得归一化互相关。

使用argmax()函数计算最佳匹配位置并确定归一化互相关矩阵中的峰值位置，如下所示：

```
F_cc = F * np.conj(F_tm)
c = (fp.ifftn(F_cc/np.abs(F_cc))).real
i, j = np.unravel_index(c.argmax(), c.shape)
print(i, j)
52 174
```

使用以下代码片段在最佳匹配位置周围绘制一个矩形：

```
im2 = (gray2rgb(im)).astype(np.uint8)
rr, cc = rectangle_perimeter((i,j), end=(i + im_tm.shape[0], j + im_tm.shape[1]), shape=im.shape)
for x in range(-2,2):
    for y in range(-2,2):
        im2[rr + x, cc + y] = (255,0,0)
```

绘制模板图像和目标图像以及最佳匹配的位置。同时，绘制互功率谱以可视化峰值，如下所示：

```
plt.figure(figsize=(2,3))
plt.gray()

plt.imshow(im_tm), plt.title('template', size=20), plt.axis('off')
plt.show()
fig, ax = plt.subplots(1, 2, sharey=True, figsize=(12,7))
ax[0].imshow(im), ax[0].set_title('target', size=20)
ax[1].imshow(im2), ax[1].set_title('matched template', size=20)
for a in ax.ravel():
    a.set_axis_off()
plt.tight_layout()
plt.show()
Y = np.arange(F_cc.shape[0])
X = np.arange(F_cc.shape[1])
X, Y = np.meshgrid(X, Y)
```

```
Z = c
plot_3d(X,Y,Z, cmap='YlOrRd') #PiYG
```

### 模板

![](img/153f6c46a9f2922da974216665473a78_344_0.png)

### 目标

![](img/153f6c46a9f2922da974216665473a78_344_1.png)

### 匹配的模板

![](img/153f6c46a9f2922da974216665473a78_344_2.png)

![](img/153f6c46a9f2922da974216665473a78_345_0.png)

## 使用离散余弦变换（DCT）进行图像压缩

DCT用不同频率振荡的余弦函数之和来表示图像（而DFT使用复指数形式的正弦和余弦函数）。以下方程显示了如何计算$N \times N$图像$f(x, y)$的DCT的$(i,j)$项（系数）：

$$D(i,j) = \frac{1}{\sqrt{2N}} C(i)C(j) \sum_{x=0}^{N-1} \sum_{y=0}^{N-1} f(x,y) \cos\left[ \frac{(2x+1)i\pi}{2N} \right] \cos\left[ \frac{(2y+1)j\pi}{2N} \right]$$

$$C(u) = \begin{cases} \frac{1}{\sqrt{2}} & \text{if } u = 0 \\ 1 & \text{if } u > 0 \end{cases}$$

**8x8块DCT：$N = 8$**

在这个问题中，你将学习如何使用DCT实现JPEG压缩。然而，在此之前，让我们看看如何使用Python实现二维DCT，如下所示：

让我们首先从scipy.fftpack模块导入所需的函数，如下所示：

```
from scipy.fftpack import dct, idct
```

定义以下函数以使用scipy.fftpack的dct()和idct()函数实现二维DCT和IDCT。下表（取自SciPy文档的相关部分）描述了函数dct()，如下所示：

```
scipy.fftpack.dct(x, type=2, n=None, axis=-1, norm=None,
overwrite_x=False)
返回任意类型序列x的离散余弦变换。
```

| x. |
|---|
| x. x. x. |

| x. x. x. x. x. x. x. x. x. x. |
|---|
| x. x. x. x. |
| x. x. x. x. x. |
| x. |
| x. x. x. x. |

对于前面显示的DCT方程，我们需要使用norm='ortho'，如下所示：

```
# 实现二维DCT
def dct2(a):
    return dct(dct(a, axis=0, norm='ortho'), axis=1, norm='ortho')
```

```
# 实现二维IDCT
def idct2(a):
    return idct(idct(a, axis=0, norm='ortho'), axis=1, norm='ortho')
```

读取Lena RGB图像并将其转换为灰度。使用前面定义的函数计算图像的二维DCT，然后使用IDCT重建图像，如下所示：

```
im = rgb2gray(imread('images/Img_03_01.jpg'))
imF = dct2(im)
im1 = idct2(imF)
```

检查重建的图像是否与原始图像几乎相等（在数值精度范围内），如下所示：

```
print(np.allclose(im, im1))
```

```
# True
```

使用matplotlib.pylab绘制原始图像和重建图像，如下所示：

```
plt.figure(figsize=(10,5))
plt.gray()
plt.subplot(121), plt.imshow(im), plt.axis('off'), plt.title ('original image', size=15)
plt.subplot(122), plt.imshow(im1), plt.axis('off'),
plt.title('reconstructed image (DCT+IDCT)', size=15)
plt.tight_layout()
plt.show()
```

## 原始图像

![](img/153f6c46a9f2922da974216665473a78_349_0.png)

# 重建图像（DCT+IDCT）

![](img/153f6c46a9f2922da974216665473a78_349_1.png)

## JPEG 压缩

既然我们已经知道如何实现二维 DCT/IDCT，就可以将它们应用于图像压缩了。以下是 JPEG 压缩的基本步骤，为您提供一个概览：

-   图像被分割成 8x8 的块。
-   对每个块应用 DCT，从左到右、从上到下进行处理。
-   每个块通过量化进行压缩。
-   然后，压缩后的块可以存储在大幅减少的空间中，从而实现高度压缩。

下图显示了一个 8x8 图像块的所有 64 个 DCT 基函数。请注意，对于任何 8x8 块，64 个 DCT 系数是基函数线性组合以生成该图像块的系数：

![](img/153f6c46a9f2922da974216665473a78_351_0.png)

在这里，我们将实现一个简化版的 JPEG 压缩，以展示仅用少数几个 DCT 系数就能在图像质量没有明显视觉失真/妥协的情况下表示图像。我们将直接对输入像素应用 8x8 块 DCT（而不是使用 DCT 矩阵并跳过像素级偏移步骤，这是原始方法）。

此外，我们不采用原始的量化方法（即用量化矩阵除以 DCT 矩阵，针对给定的压缩级别），而是使用全局阈值将大多数 DCT 系数置零。

最后，我们将跳过之字形熵编码（霍夫曼编码），并跳过实际的编码理论部分，以存储（压缩）/检索（解压缩）图像。

让我们按照以下步骤进行实现：

读取输入图像，并使用以下代码片段对图像进行就地 8x8 块 DCT：

```
im = rgb2gray(imread('images/Img_03_27.png'))
dct_coeffs = np.zeros(im.shape)
# Do 8x8 DCT on image (in-place)
for i in range(0, im.shape[0], 8):
    for j in range(0, im.shape[1], 8):
        dct_coeffs[i:(i+8),j:(j+8)] = dct2(im[i:(i+8),j:(j+8)])
```

让我们从图像中提取一个 8x8 块，例如索引 (112,112) 处的块，并显示该块的 DCT 系数。

```
index = 112
plt.figure(figsize=(10,6))
plt.gray()
plt.subplot(121), plt.imshow(im[index:index+8,index:index+8]),
plt.title("An 8x8 Image block", size=15)
plt.subplot(122), plt.imshow(dct_coeffs[index:index+8, index: index+8],
vmax= np.max(dct_coeffs)*0.01, vmin = 0, extent=[0, np.pi, np.pi,
0])
plt.title("An 8x8 DCT block", size=15)
plt.show()
```

下图显示了输出结果：

![](img/153f6c46a9f2922da974216665473a78_353_0.png)

使用全局阈值对 DCT 系数进行阈值处理，将所有值小于阈值乘以最大系数值的 DCT 系数置零，使用以下代码。打印此阈值处理后剩余的非零 DCT 系数的百分比。

```
thresh = 0.03
dct_thresh = dct_coeffs * (abs(dct_coeffs) >
(thresh*np.max(dct_coeffs)))
percent_nonzeros = np.sum(dct_thresh != 0.0) /
(im.shape[0]*im.shape[1])
print ("Keeping only {}% of the DCT
coefficients".format(percent_nonzeros*100.0))
Keeping only 5.901336669921875 of the DCT coefficients
```

如上一个输出所示，使用 0.03 的阈值进行阈值处理后，只有约 5.9% 的 DCT 系数是非零的。

让我们使用以下代码块可视化原始 DCT 系数和阈值处理后获得的系数：

```
# Display entire DCT
plt.figure(figsize=(12,7))
plt.gray()
plt.subplot(121), plt.imshow(dct_coeffs,cmap='gray',vmax = np.max
(dct_coeffs)*0.01,vm
in = 0), plt.axis('off')
plt.title("8x8 DCTs of the image", size=15)
plt.subplot(122), plt.imshow(dct_thresh, vmax = np.max(dct_coeffs)
*0.01, vmin = 0), plt.axis('off')
plt.title("Thresholded 8x8 DCTs of the image", size=15)
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_355_0.png)

![](img/153f6c46a9f2922da974216665473a78_355_1.png)

最后，使用以下代码片段，仅使用 5.9% 的非零 DCT 系数，通过 8x8 块 IDCT 重建压缩图像：

```
im_out = np.zeros(im.shape)
for i in range(0, im.shape[0], 8):
    for j in range(0, im.shape[1], 8):
        im_out[i:(i+8),j:(j+8)] = idct2(dct_thresh[i:(i+8),j:(j+8)])
```

使用以下代码绘制原始图像和 DCT 压缩图像以进行比较：

```
plt.figure(figsize=(15,7))
plt.gray()
plt.subplot(121), plt.imshow(im), plt.axis('off'), plt.title ('original image', size=20)
plt.subplot(122), plt.imshow(im_out), plt.axis('off'), plt.title ('DCT compressed image', size=20)
plt.tight_layout()
plt.show()
```

下图并排显示了原始图像和重建（压缩）图像：

![](img/153f6c46a9f2922da974216665473a78_356_0.png)

![](img/153f6c46a9f2922da974216665473a78_356_1.png)

如上图所示，仅通过高效存储约 5.9% 的 DCT 系数，我们就能在图像质量没有明显视觉退化的情况下重建图像（计算 MSE/PSNR 进行定量测量）；从而实现高压缩。

## 使用离散余弦变换（DCT）进行图像去噪

在这个问题中，你将学习如何使用 DCT 对含噪 RGB 图像进行去噪，这次使用 OpenCV-Python 实现，采用一种简单但有效的去噪算法，即使用局部 DCT 阈值处理。该阈值处理在去相关后分别应用于每个颜色通道。由于其简单性和优异性能，该方法可作为比较的基准和新技术性能的下限。以下是摘自 OpenCV 文档的函数描述：

```
cv2.xphoto.dctDenoising(src, sigma, psize)
```

该函数实现了基于 DCT 的简单去噪。

首先，让我们从 `scikit-image.restoration` 模块导入 `estimate_sigma()` 来估计噪声 σ，如下所示：

```
from skimage import img_as_float
from skimage.restoration import estimate_sigma
```

读取老虎的输入 RGB 颜色图像，并将每个通道的像素值缩放到 [0, 1] 范围内。使用 `np.random.standard_normal()` 和 `sigma = 0.25` 添加噪声。将含噪图像裁剪到 0 到 1 之间，因为高斯噪声可能超出此范围。

```
im = img_as_float(imread('images/Img_03_07.jpg'))
sigma = 0.25
noisy = im + sigma * np.random.standard_normal(im.shape)
noisy = np.clip(noisy, 0, 1)
```

使用 `estimate_sigma()` 函数从含噪图像估计标准噪声偏差（σ），如下所示：

```
sigma_est = np.mean(estimate_sigma(noisy, multichannel=True))
print("estimated noise standard deviation = {}".format(sigma_est))
# estimated noise standard deviation = 0.2141135348606509
```

使用 `cv2.xphoto` 中的 `dctDenoising()` 函数获取去噪输出，如下所示：

```
out = noisy.copy()
cv2.xphoto.dctDenoising(noisy, out, sigma_est)
out = np.clip(out, 0, 1)
```

使用 matplotlib 的 `subplot()` 并排绘制原始图像、含噪图像和去噪图像，如以下代码块所示：

```
plt.figure(figsize=(20,10))

plt.subplot(131), plt.imshow(im), plt.axis('off'), plt.title ('original', size=20)
plt.subplot(132), plt.imshow(noisy), plt.axis('off'), plt.title ('noisy', size=20)
plt.subplot(133), plt.imshow(out), plt.axis('off'), plt.title ('denoised (DCT)', size=20)
plt.tight_layout()
plt.show()
```

你应该得到一个类似于下图的图形：

![](img/153f6c46a9f2922da974216665473a78_359_0.png)

## 用于图像去模糊的反卷积

正如我们在前面章节中所见，模糊相当于一个低通滤波器，会衰减图像中的较高空间频率。模糊算子（例如高斯模糊）是线性的，在纯数学意义上仍然是可逆的，但在实际计算这个逆问题时存在根本性的困难。在本节中，我们将尝试解决以下两个问题：

- 如何通过对图像拉普拉斯算子的方差进行简单阈值处理来检测图像是否模糊？
- 如何使用几个反卷积算法，结合 SimpleITK 和 scikit-image 库函数来对模糊图像进行去模糊？

让我们首先使用以下代码块导入本节所需的额外库/模块/函数：

```python
import SimpleITK as sitk
from skimage import restoration
from skimage.metrics import peak_signal_noise_ratio
```

## 模糊检测

在本节中，你将学习如何通过对图像拉普拉斯算子的方差设置阈值来检测图像是否模糊，该方差使用 OpenCV-Python 的 `cv2.Laplacian()` 函数计算。该方法的假设如下：

- 如果图像足够清晰，拉普拉斯算子 $\nabla^2 = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2}$ 将检测到图像中至少足够多的（水平和垂直）边缘，使得输出图像的方差超过某个给定的阈值。
- 相反，如果图像足够模糊，拉普拉斯算子将无法在图像中找到足够的细节，导致输出方差小于给定的阈值。
- 阈值需要仔细选择，并且可能相当敏感。

在本节中，我们将使用一张老虎的灰度图像作为输入图像。我们将生成模糊图像（通过生成不同类型的模糊核并与输入图像进行卷积）来测试我们基于上述方法实现的函数，如下所示：

让我们首先使用以下代码片段，通过 `convolve()` 函数实现二维（空间）卷积。卷积输出被缩放以使其值在 [0,1] 范围内。

```python
from scipy.signal import convolve2d
def convolve(im, kernel):
    im1 = convolve2d(im, kernel, mode='same')
    return im1 / np.max(im1)
```

接下来，实现以下函数，使用前面描述的方法检查图像是否模糊。该函数接受输入图像和要使用的阈值。它返回拉普拉斯算子的方差，以及一个字符串形式的图像是否模糊的信息。

定义一个函数，使用 `matplotlib.pyplot` 的 `imshow()` 绘制模糊的输入图像，如下所示：

```python
def check_if_blurry(image, threshold):
    # compute the Laplacian of the image and then return the focus
    # measure, which is simply the variance of the Laplacian
    var = cv2.Laplacian(image, cv2.CV_64F).var()
    return 'Var Laplacian = {}\n{}'.format(round(var, 6), 'Blurry' if var < threshold else 'Not Blurry')
```

```python
def plot_blurry(im, title):
    plt.imshow(im), plt.axis('off'), plt.title(title, size=20)
```

生成一个大小为 15x15（默认）且 σ = 3 的高斯模糊核。通过执行与该核的卷积来模糊图像。

将阈值定义为 0.01，并在模糊图像上调用 `check_if_blurry()` 函数以获取图像的输出标题（是否模糊，以及拉普拉斯算子的方差）。

将原始图像和模糊图像（以及相应的标题）插入一个列表中，以便稍后绘制它们，如下所示：

```python
threshold = 0.01
imlist = []

im = rgb2gray(imread('images/img_03_07.jpg'))
imlist.append((im, 'original image\n' + check_if_blurry(im, threshold)))

kernel = get_gaussian_edge_blur_kernel(3)
im1 = convolve(im, kernel)
imlist.append((im1, '(edge) blurred image\n' + check_if_blurry(im1, threshold)))
```

生成一个 15x15 的运动模糊核，长度为 9，角度为 45°，使用此核模糊图像，并检查图像是否模糊，如下所示：

```python
kernel = get_motion_blur_kernel(9, 45)
im1 = convolve(im, kernel)
imlist.append((im1, '(motion) blurred image\n' + check_if_blurry(im1, threshold)))
```

最后，生成一个半径为 7 的 15x15 散焦核，并使用此核模糊图像，然后使用你定义的函数检查图像是否模糊，如下所示：

```python
kernel = get_out_of_focus_kernel(7)
im1 = convolve(im, kernel)
imlist.append((im1, '(out-of-focus) blurred image\n' + check_if_blurry(im1, threshold)))
```

使用以下代码块绘制原始图像和模糊图像，以及获得的附加信息，如下所示：

```python
plt.figure(figsize=(20,7))
plt.gray()

for i in range(len(imlist)):
    im, title = imlist[i]
    plt.subplot(1,4,i+1), plot_blurry(im, title)
plt.tight_layout()
plt.show()
```

![模糊检测结果](img/153f6c46a9f2922da974216665473a78_364_0.png)

从上图可以看出，原始图像（被检测为*不模糊*）的拉普拉斯算子方差明显高于模糊图像（正确标记为*模糊*）。

你可能想尝试不同的模糊核和使用的阈值，以检查该方法对阈值的敏感性。

## 使用 SimpleITK 反卷积滤波器进行非盲去模糊

**图像反卷积**指的是一类算法，它们试图从模糊版本 $g$ 以及可能的卷积核 $h$（假设已知或已估计）作为输入，获得清晰图像 $f$。如果模糊核 $h$ 被假定为已知/可用，则该过程称为**非盲**反卷积。在本节中，你将学习如何使用不同的反卷积算法进行非盲去模糊，使用 SimpleITK 库的反卷积滤波器，如下所示：

首先，使用以下代码行读取一张书页图像，并使用散焦核对其进行模糊：

```python
import SimpleITK as sitk
im = rgb2gray(imread('images/img_03_35.png'))
psf = get_out_of_focus_kernel(7, 9).astype(np.float)
im_blur = signal.convolve2d(im, psf, 'same')
im_blur = im_blur / np.max(im_blur)
```

使用**逆滤波器**恢复图像。逆滤波器是最直接的反卷积方法。考虑到空间域中两个图像的卷积等价于两个图像傅里叶变换的乘积（根据卷积定理），逆滤波器包括反转这个乘法。

换句话说，该滤波器计算以下公式所示的内容：

![逆滤波器公式](img/153f6c46a9f2922da974216665473a78_367_0.png)

以下代码使用 `SimpleITK.InverseDeconvolutionImageFilter()` 函数实现直接线性逆反卷积滤波器，如下所示：

```python
tkfilter = sitk.InverseDeconvolutionImageFilter()
tkfilter.SetNormalize(True)
im_res_IN = sitk.GetArrayFromImage(tkfilter.Execute(
    sitk.GetImageFromArray(im_blur),
    sitk.GetImageFromArray(psf)))
```

使用**维纳滤波器**恢复图像。维纳反卷积图像滤波器旨在恢复与模糊核卷积的图像，同时将噪声增强保持在最低限度。

维纳滤波器旨在最小化由低*信噪比*（SNR）频率引起的噪声增强。维纳滤波器核在频域中定义，如下公式所示（SNR 越高，恢复的图像质量越好）：

$$W(u, v) = \frac{H^*(u, v)}{|H(u, v)|^2 + K(u, v)} = \frac{H^*(u, v)}{|H(u, v)|^2 + (1/SNR(u, v))}$$
$$K(u, v) = S_{\eta}(u, v)/S_f(u, v)$$

以下代码使用 `SimpleITK.WienerDeconvolutionImageFilter()` 函数实现维纳滤波器。这里，在模糊后没有向原始图像添加额外的噪声；因此，噪声方差设置为零，如下所示：

```python
tkfilter = sitk.WienerDeconvolutionImageFilter()
tkfilter.SetNoiseVariance(0)
tkfilter.SetNormalize(True)
im_res_WN = sitk.GetArrayFromImage(tkfilter.Execute(
    sitk.GetImageFromArray(im_blur),
    sitk.GetImageFromArray(psf)))
```

使用**吉洪诺夫滤波器**恢复图像。改进估计（去模糊）图像的方法是通过在分母中添加一个正则化项来正则化逆反卷积滤波器。该滤波器最小化以下公式所示的方程：

$$\min_{\hat{f}} \|\hat{f} \otimes h - g\|_{L_2}^2 + \mu\|\hat{f}\|^2$$
$$T(u, v) = \frac{H^*(u, v)}{(|H(u, v)|^2 + \mu)}$$

其中：
- $\hat{f}$ 是未模糊图像 $f$ 的估计
- $h$ 是模糊核
- $g$ 是模糊图像

术语 μ 在此滤波器中被称为**正则化常数**。若将 μ 设为零，则此滤波器等效于逆滤波器。以下代码使用 `SimpleITK.TikhonovDeconvolutionImageFilter()` 函数实现 Tikhonov 意义下的正则化逆卷积滤波器。

此处，正则化常数设为 0.008（尝试不同数值并观察其对返回的去模糊输出图像的影响），代码如下：

```python
tkfilter = sitk.TikhonovDeconvolutionImageFilter()
tkfilter.SetRegularizationConstant(0.008) #0.06
tkfilter.SetNormalize(True)
im_res_TK = sitk.GetArrayFromImage(tkfilter.Execute
(sitk.GetImageFromArray(im_blur),
sitk.GetImageFromArray(psf)))
```

使用 **Richardson-Lucy** 方法恢复图像。此滤波器实现了 Richardson-Lucy 去卷积算法。该算法假设输入图像是由一个具有已知核的线性移不变系统形成的。

**迭代**算法采用贝叶斯方法，在每次迭代中改进估计（去模糊）图像，如下式所示：

$$f_{i+1}(x) = \left[ \left[ \frac{c(x)}{f_i(x) \otimes g(x)} \right] \otimes g(-x) \right] f_i(x)$$

| 符号 | 描述 |
|---|---|
| $\otimes$ | 卷积运算 |
| $g(x)$ | 点扩散函数 (PSF) |
| $c(x)$ | 退化图像 |
| $f_i(x)$ | 第 $i$ 次迭代的去模糊图像 |

以下代码使用 `SimpleITK.RichardsonLucyDeconvolutionImageFilter()` 函数，通过 Richardson-Lucy 去卷积算法对输入图像进行去卷积。此处，迭代次数设为 100。你可以尝试不同的迭代次数，并观察其对输出图像的影响，代码如下：

```python
tkfilter = sitk.RichardsonLucyDeconvolutionImageFilter()
tkfilter.SetNumberOfIterations(100)
tkfilter.SetNormalize(True)
im_res_RL = sitk.GetArrayFromImage(tkfilter.Execute
(sitk.GetImageFromArray(im_blur),
sitk.GetImageFromArray(psf)))
```

最后，绘制所有原始图像、模糊图像以及使用不同去卷积算法得到的去模糊图像，并计算峰值信噪比（PSNR）值（以比较不同去卷积算法得到的去模糊图像质量）。下图展示了输出结果，显示了在当前超参数（例如，Tikhonov 的 $\mu$、Richardson-Lucy 的迭代次数）设置下，哪种算法表现最佳：

```python
plt.figure(figsize=(20, 60))
plt.subplots_adjust(0,0,1,1,0.07,0.07)
plt.gray()
plt.subplot(611), plt.imshow(im), plt.axis('off'), plt.title('Original Image', size=20)
plt.subplot(612), plt.imshow(im_blur), plt.axis('off'), plt.title('Blurred (out-of-focus) Image, PSNR= {:.3f}'.format(peak_signal_noise_ratio(im, im_blur)), size=20)
plt.subplot(613), plt.imshow(im_res_IN, vmin=im_blur.min(), vmax=im_blur.max()), plt.axis('off')
plt.title('Deconvolution using SimpleITK (Inverse Deconv.), PSNR= {:.3f}'.format(peak_signal_noise_ratio(im, im_res_IN)), size=20)
plt.subplot(614), plt.imshow(im_res_WN, vmin=im_blur.min(), vmax=im_blur.max()), plt.axis('off')
plt.title('Deconvolution using SimpleITK (Wiener Deconv.), PSNR= {:.3f}'.format(peak_signal_noise_ratio(im, im_res_WN)), size=20)
plt.subplot(615), plt.imshow(im_res_RL, vmin=im_blur.min(), vmax=im_blur.max()), plt.axis('off')
plt.title('Deconvolution using SimpleITK (Richardson-Lucy), PSNR= {:.3f}'.format(peak_signal_noise_ratio(im, im_res_RL)), size=20)
plt.subplot(616), plt.imshow(im_res_TK, vmin=im_blur.min(), vmax=im_blur.max()), plt.axis('off')
plt.title('Deconvolution using SimpleITK (Tikhonov Deconv.), PSNR= {:.3f}'.format(peak_signal_noise_ratio(im, im_res_TK)), size=20)
plt.show()
```

下图展示了如何在频域中计算约束最小二乘（CLS）滤波器并用其恢复退化图像：

## 约束最小二乘滤波器

g = Hf + n （退化方程）

目标：$\min_{f} \| g - Hf \|_2^2$
约束条件：$\| Cf \|_2^2 < \epsilon$ （平滑性约束）

目标：$\min_{f} (\| g - Hf \|_2^2 + \lambda \| Cf \|_2^2)$
数据保真度 平滑性
拉格朗日乘子

解：$\hat{f} = (H^T H + \lambda C^T C)^+ (H^T g)$
恢复图像 拉格朗日 高通
乘子 滤波器
（正则化参数）

$\hat{F}(u, v) = \frac{H^*(u, v) G(u, v)}{\| H(u, v) \|^2 + \lambda \| C(u, v) \|^2}$
恢复图像
（频域表示）

如我们所见，当 $\lambda=0$ 时，CLS 滤波器变为逆滤波器。参数 $\lambda$（正则化项）控制平滑程度——$\lambda$ 值越高，恢复的图像越平滑。

二维拉普拉斯核 [[0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]] 被用作 CLS 滤波器的高通滤波器约束核（C）。通过使用 `scikit-image.metrics` 模块中的 `compare_psnr()` 函数，将恢复（估计）图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 模糊（失焦）图像，PSNR=14.772

下图展示了如何在频域中计算约束最小二乘（CLS）滤波器并用其恢复退化图像：

![](img/153f6c46a9f2922da974216665473a78_373_0.png)

如我们所见，当 λ=0 时，CLS 滤波器变为逆滤波器。参数 λ（正则化项）控制平滑程度——λ 值越高，恢复的图像越平滑。

二维拉普拉斯核 [[0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]] 被用作 CLS 滤波器的高通滤波器约束核（C）。通过使用 `scikit-image.metrics` 模块中的 `compare_psnr()` 函数，将恢复（估计）图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 使用 SimpleITK 进行去卷积（逆去卷积），PSNR=7.675

下图展示了如何在频域中计算约束最小二乘（CLS）滤波器并用其恢复退化图像：

> 约束最小二乘滤波器

g = Hf + n （退化方程）

目标：min || g - Hf ||^2_2
约束条件：|| Cf ||^2_2 < ε （平滑性约束）

解：f̂ = (H^T H + λ C^T C)^+ (H^T g)
恢复图像 拉格朗日乘子 高通滤波器 （正则化参数）

目标：min ( || g - Hf ||^2_2 + λ || Cf ||^2_2 )
数据保真度 平滑性 拉格朗日乘子

F̂(u, v) = (H*(u, v) G(u, v)) / (|H(u, v)|^2 + λ |C(u, v)|^2)
恢复图像 （频域表示）

如我们所见，当 λ=0 时，CLS 滤波器变为逆滤波器。参数 λ（正则化项）控制平滑程度——λ 值越高，恢复的图像越平滑。

二维拉普拉斯核 [[0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]] 被用作 CLS 滤波器的高通滤波器约束核（C）。通过使用 `scikit-image.metrics` 模块中的 `compare_psnr()` 函数，将恢复（估计）图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 使用 SimpleITK 进行去卷积（维纳去卷积），PSNR=14.755

下图展示了如何在频域中计算约束最小二乘（CLS）滤波器并用其恢复退化图像：

> 约束最小二乘滤波器

g = Hf + n （退化方程）

目标：min || g - Hf ||^2_2
约束条件：|| Cf ||^2_2 < ε （平滑性约束）

解：f̂ = (H^T H + λ C^T C)^-1 (H^T g)
恢复图像 拉格朗日乘子 高通滤波器 （正则化参数）

目标：min (|| g - Hf ||^2_2 + λ || Cf ||^2_2)
数据保真度 平滑性 拉格朗日乘子

F̂(u, v) = (H*(u, v) G(u, v)) / (|| H(u, v) ||^2 + λ || C(u, v) ||^2)
恢复图像 （频域表示）

如我们所见，当 λ=0 时，CLS 滤波器变为逆滤波器。参数 λ（正则化项）控制平滑程度——λ 值越高，恢复的图像越平滑。

二维拉普拉斯核 [[0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]] 被用作 CLS 滤波器的高通滤波器约束核（C）。通过使用 `scikit-image.metrics` 模块中的 `compare_psnr()` 函数，将恢复（估计）图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 使用 SimpleITK 进行反卷积（Richardson-Lucy），PSNR=16.991

下图展示了如何在频域中计算 CLS 滤波器并使用它来恢复退化图像：

![](img/153f6c46a9f2922da974216665473a78_376_0.png)

如我们所见，当 λ=0 时，CLS 滤波器变为逆滤波器。参数 λ（正则化器）控制平滑程度——λ 的值越高，恢复的图像就越平滑。

二维拉普拉斯核 [[0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]] 被用作 CLS 滤波器的高通滤波器约束核 (C)。通过使用 scikit-image.measurement 模块中的 compare_psnr() 函数，将恢复（估计）的图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 使用 SimpleITK 进行反卷积（Tikhonov 反卷积），PSNR=18.303

图像恢复 Python 图像处理手册 第 3 章

下图展示了如何在频域中计算 CLS 滤波器并使用它来恢复退化图像：

![](img/153f6c46a9f2922da974216665473a78_377_0.png)

如我们所见，当 λ=0 时，CLS 滤波器变为逆滤波器。参数 λ（正则化器）控制平滑程度——λ 的值越高，恢复的图像就越平滑。

二维拉普拉斯核 ([0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]) 被用作 CLS 滤波器的高通滤波器约束核 (C)。通过使用 scikit-image.measurement 模块中的 compare_psnr() 函数，将恢复（估计）的图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 使用 scikit-image 恢复模块函数进行非盲去模糊

在本节中，你将学习如何再次使用 *Richardson-Lucy* 算法实现非盲反卷积，但这次使用恢复模块的实现，代码片段如下：

```
from skimage import restoration
im_res_RL = restoration.richardson_lucy(im_blur, psf, iterations=20)
```

绘制输出（去模糊）图像以及 *PSNR* 值。下图显示了输出结果：

```
plt.figure(figsize=(20, 15))
plt.subplots_adjust(0,0,1,1,0.07,0.07)
plt.gray()
plt.imshow(im_res_RL, vmin=im_blur.min(), vmax=im_blur.max()),
plt.axis('off')
plt.title('Deconvolution using skimage (Richardson-Lucy), PSNR= {:.3f}'.format(peak_signal_noise_ratio(im, im_res_RL)), size=20)
plt.show()
```

使用 skimage 进行反卷积（Richardson-Lucy）。PSNR=14.574

图像恢复 Python 图像处理手册 第 3 章

下图展示了如何在频域中计算 CLS 滤波器并使用它来恢复退化图像：

![](img/153f6c46a9f2922da974216665473a78_379_0.png)

如我们所见，当 λ=0 时，CLS 滤波器变为逆滤波器。参数 λ（正则化器）控制平滑程度——λ 的值越高，恢复的图像就越平滑。

二维拉普拉斯核 [[0, 1/4, 0], [1/4, -1, 1/4], [0, 1/4, 0]] 被用作 CLS 滤波器的高通滤波器约束核 (C)。通过使用 scikit-image measurement 模块中的 compare_psnr() 函数，将恢复（估计）的图像（使用不同滤波器获得）与原始图像进行比较，来评估恢复图像的质量。

## 使用小波进行图像去噪

小波是表示和分析多分辨率图像的一种通用方法。它们在图像处理的许多不同领域都有应用，例如图像压缩、去噪等。在本问题中，我们将学习如何使用 pywt 和 scikit-image 实现来使用小波进行图像去噪。让我们首先使用以下代码导入所需的库：

```
import numpy as np
import pywt
from pywt._doc_utils import wavedec2_keys, draw_2d_wp_basis
from skimage.filters import threshold_otsu
from skimage import img_as_float
import matplotlib.pylab as plt
```

## 小波基础

让我们首先尝试理解小波变换的基础知识。以下代码块展示了输入的 ascent 灰度图像如何使用 DWT（在不同级别上）进行变换，以及如何提取近似图像和水平/垂直/对角线细节。

原始图像经过高通滤波，产生三个大图像，每个图像描述原始图像中亮度的局部变化（细节）。然后对其进行低通滤波和降采样，产生一个近似图像；该图像经过高通滤波产生三个较小的细节图像，并经过低通滤波产生左上角的最终近似图像。这是使用以下代码片段完成的：

```
x = pywt.data.ascent().astype(np.float32)
shape = x.shape
plt.rcParams.update({'font.size': 20})

max_lev = 3 # how many levels of decomposition to draw
label_levels = 3 # how many levels to explicitly label on the plots

fig, axes = plt.subplots(4, 2, figsize=[15, 35])
plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
for level in range(0, max_lev + 1):
    if level == 0:
```

```
# show the original image before decomposition
axes[0, 0].set_axis_off()
axes[0, 1].imshow(x, cmap=plt.cm.gray)
axes[0, 1].set_title('Image')
axes[0, 1].set_axis_off()
continue
```

```
# plot subband boundaries of a standard DWT basis

draw_2d_wp_basis(shape, wavedec2_keys(level), ax=axes[level, 0],
                label_levels=label_levels)
axes[level, 0].set_title('{} level\ndecomposition'.format(level))
```

```
# compute the 2D DWT
c = pywt.wavedec2(x, 'db2', mode='periodization', level=level)
# normalize each coefficient array independently for better visibility
c[0] /= np.abs(c[0]).max()
for detail_level in range(level):
    c[detail_level + 1] = [d/np.abs(d).max() >
                           threshold_otsu(d/np.abs(d).max())
                           for d in c[detail_level + 1]]
# show the normalized coefficients
arr, slices = pywt.coeffs_to_array(c)
axes[level, 1].imshow(arr, cmap=plt.cm.gray)
axes[level, 1].set_title('Coefficients\n({} level)'.format(level))
axes[level, 1].set_axis_off()
plt.tight_layout()
plt.show()
```

## 图像

![](img/153f6c46a9f2922da974216665473a78_383_0.png)

## 1 级分解

## 系数（1 级）

![](img/153f6c46a9f2922da974216665473a78_384_0.png)

![](img/153f6c46a9f2922da974216665473a78_384_1.png)

## 2 级分解

## 系数（2 级）

![](img/153f6c46a9f2922da974216665473a78_384_2.png)

![](img/153f6c46a9f2922da974216665473a78_384_3.png)

## 3 级分解

## 系数（3 级）

| aaa | aah | ah | h |
|-----|-----|----|---|
| aav | aad |    |   |
| av  | ad  |    |   |
| v   | d   |    |   |

![](img/153f6c46a9f2922da974216665473a78_385_0.png)

## 使用 pywt 进行小波图像去噪

**小波**通常用于图像去噪；以下是基于小波的图像去噪通常需要遵循的步骤：

第一步是选择小波类型（例如，*双正交*）和分解级别 N。使用这些小波，对图像执行**离散小波变换**。

图像分解后，下一步是确定从 1 到 N 每个级别的阈值。*Birgé-Massart 策略*是选择这些阈值的常用方法。使用此过程，为 *N* 个级别设置单独的阈值。应用这些阈值是信号实际过滤的主要部分。

最后一步是从修改后的级别重建图像。这是使用**逆离散小波变换**完成的。

需要注意的是，选择其他小波、级别和阈值策略可能会导致不同类型的过滤。

在本问题中，我们将向 Lena RGB 图像添加高斯噪声，并使用小波软阈值去除噪声。

按照以下步骤使用 pywt 实现基于小波的去噪：

首先，读取 Lena 的输入图像（220x220）并添加 σ = 0.25 的高斯噪声，如下所示：

```
image = img_as_float(imread('images/Img_03_01.jpg'))
noise_sigma = 0.25 #16.0
image += random.normal(0, noise_sigma, size=image.shape)
```

我们可以使用 pywt 中的 wavedec2() 函数应用多级 2D DWT，使用小波和 = = 7 级，代码片段如下：

```
wavelet = pywt.Wavelet('haar')
levels = int(floor(log2(image.shape[0])))
print(levels)
wavelet_coeffs = pywt.wavedec2(image, wavelet, level=levels)
#7
```

现在，让我们定义以下函数来执行实际的去噪，使用以下代码块。该函数接受给定类型的小波对象和（估计的）噪声标准差作为参数。

然后，它使用 DWT 计算不同级别的系数，并应用软阈值使用估计的噪声计算新系数

最后，它使用新的系数重建图像，并返回如下图像：

```python
def denoise(image, wavelet, noise_sigma):
    levels = int(floor(log2(image.shape[0])))
    wc = pywt.wavedec2(image, wavelet, level=levels)
    nwc = list(map(lambda x: pywt.threshold(x, noise_sigma, mode='soft'), wc))
    arr, coeff_slices = pywt.coeffs_to_array(wc)

    arr = pywt.threshold(arr, noise_sigma, mode='soft')
    nwc = pywt.array_to_coeffs(arr, coeff_slices, output_format='wavedec2')
    return pywt.waverec2(nwc, wavelet)
```

列出所有不同类型的离散小波，我们将对含噪图像应用其中几种，并使用 `denoise()` 函数去除含噪输入RGB图像每个颜色通道的噪声。

请注意，在以下代码片段中，3/2 与原始噪声标准差成正比：

```python
print(pywt.wavelist(kind='discrete'))
wlts = ['bior1.5', 'coif5', 'db6', 'dmey', 'haar', 'rbio2.8', 'sym15'] # pywt.wavelist(kind='discrete')
Denoised={}
for wlt in wlts:
    out = image.copy()
    for i in range(3):
        out[...,i] = denoise(data=image[...,i], wavelet=wlt, noise_sigma=3/2*noise_sigma)
    Denoised[wlt] = np.clip(out, 0, 1)
print(len(Denoised))
```

```
['bior1.1', 'bior1.3', 'bior1.5', 'bior2.2', 'bior2.4', 'bior2.6', 'bior2.8',
'bior3.1', 'bior3.3', 'bior3.5', 'bior3.7', 'bior3.9', 'bior4.4', 'bior5.5',
'bior6.8','coif1', 'coif2', 'coif3', 'coif4', 'coif5', 'coif6', 'coif7', 'coif8',
'coif9', 'coif10', 'coif11', 'coif12', 'coif13', 'coif14', 'coif15', 'coif16',
'coif17', 'db1', 'db2', 'db3', 'db4', 'db5', 'db6', 'db7', 'db8', 'db9',
'db10', 'db11', 'db12', 'db13', 'db14', 'db15', 'db16', 'db17', 'db18',
'db19', 'db20', 'db21', 'db22', 'db23', 'db24', 'db25', 'db26', 'db27',
'db28', 'db29', 'db30', 'db31', 'db32', 'db33', 'db34', 'db35', 'db36',
'db37', 'db38', 'dmey', 'haar', 'rbio1.1', 'rbio1.3', 'rbio1.5', 'rbio2.2',
'rbio2.4', 'rbio2.6', 'rbio2.8', 'rbio3.1', 'rbio3.3', 'rbio3.5', 'rbio3.7',
'rbio3.9', 'rbio4.4', 'rbio5.5', 'rbio6.8', 'sym2', 'sym3', 'sym4', 'sym5',
'sym6', 'sym7', 'sym8', 'sym9', 'sym10', 'sym11', 'sym12', 'sym13',
'sym14', 'sym15', 'sym16', 'sym17', 'sym18', 'sym19', 'sym20']
```

7

最后，绘制所有使用不同小波类型去噪后的输出图像，并比较其质量（可以使用PSNR）。下图显示了获得的结果：

```python
plt.figure(figsize=(15,8))
plt.subplots_adjust(0,0,1,0.9,0.05,0.07)
plt.subplot(241), plt.imshow(np.clip(image,0,1)), plt.axis('off'),
plt.title('original image', size=15)
i = 2
for wlt in Denoised:
    plt.subplot(2,4,i), plt.imshow(Denoised[wlt]), plt.axis('off'),
    plt.title(wlt, size=15)
    i += 1
plt.suptitle('Image Denoising with Wavelets', size=20)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_390_0.png)

## 使用scikit-image修复模块进行小波图像去噪

离散小波变换不具备平移不变性，这可以通过非抽取小波变换（也称为**平稳小波**）来实现，但代价是增加了冗余性（即小波系数多于输入图像像素）。在离散小波变换进行图像去噪的背景下，另一种近似平移不变性的方法是使用称为**循环平移**的技术。这涉及对多个空间位移重复以下三步过程并取平均结果，

- （循环）将信号位移n个单位
- 应用去噪
- 应用逆位移

在本节中，我们将看到，对于二维图像去噪，这种循环平移如何能显著提高质量，其中大部分增益仅通过平均每个轴上*n=0*和*n=1*的位移即可实现，如下所示：

让我们首先使用以下代码片段导入所有需要的模块和函数：

```python
from skimage.restoration import (denoise_wavelet, estimate_sigma)
from skimage import data, img_as_float
from skimage.util import random_noise
from skimage.metrics import peak_signal_noise_ratio
```

读取原始NASA图像（从NASA公共领域图像库下载）并为图像添加随机噪声，如下所示：

```python
original = img_as_float(imread('images/Img_o3_o8.png'))[..., :3]
sigma = 0.12
noisy = random_noise(original, var=sigma**2)
```

估计各颜色通道的平均噪声标准差，如下所示：

```python
sigma_est = estimate_sigma(noisy, multichannel=True,
                          average_sigmas=True)
print(f"Estimated Gaussian noise standard deviation = {sigma_est}")
```

Estimated Gaussian noise standard deviation = 0.11785289331533433

如您在前面的代码中所见，由于裁剪，估计值会比指定的sigma稍小。

现在，使用`skimage.restoration`模块中的`denoise_wavelet()`函数对图像执行小波去噪。使用几种不同的阈值方法，即**贝叶斯收缩**和**视觉收缩**，如下所示：

```python
im_bayes = denoise_wavelet(noisy, multichannel=True,
    convert2ycbcr=True,
    method='BayesShrink', mode='soft',
    rescale_sigma=True)
im_visushrink = denoise_wavelet(noisy, multichannel=True,
    convert2ycbcr=True,
    method='VisuShrink', mode='soft',
    sigma=sigma_est, rescale_sigma=True)
```

**视觉收缩**旨在以高概率消除噪声，但这会导致视觉上过度平滑的外观。重复此过程，指定将阈值分别降低2倍和4倍，如下所示：

```python
im_visushrink2 = denoise_wavelet(noisy, multichannel=True,
    convert2ycbcr=True,
    method='VisuShrink', mode='soft',
    sigma=sigma_est/2, rescale_sigma=True)
im_visushrink4 = denoise_wavelet(noisy, multichannel=True,
    convert2ycbcr=True,
    method='VisuShrink', mode='soft',
    sigma=sigma_est/4, rescale_sigma=True)
```

计算PSNR作为图像质量的指标，如下所示：

```python
psnr_noisy = peak_signal_noise_ratio(original, noisy)
psnr_bayes = peak_signal_noise_ratio(original, im_bayes)
psnr_visushrink = peak_signal_noise_ratio(original, im_visushrink)
psnr_visushrink2 = peak_signal_noise_ratio(original, im_visushrink2)
psnr_visushrink4 = peak_signal_noise_ratio(original, im_visushrink4)
```

绘制输入图像/输出图像及其对应的PSNR值，如下所示：

```python
plt.figure(figsize=(20,20))
plt.subplots_adjust(0,0,1,1,0.05,0.05)
plt.subplot(231), plt.imshow(original), plt.axis('off'), plt.title('Original', size=20)
plt.subplot(232), plt.imshow(noisy), plt.axis('off'),
plt.title('Noisy\nPSNR={:o.4g}'.format(psnr_noisy), size=20)

plt.subplot(233), plt.imshow(im_bayes/im_bayes.max()), plt.axis('off'),
plt.title('Wavelet denoising\n(BayesShrink)\nPSNR={:o.4f}'.format(psnr_bayes), size=20)
plt.subplot(234), plt.imshow(im_visushrink/im_visushrink.max()),
plt.axis('off')
plt.title('Wavelet denoising\n' + r'(VisuShrink, $\sigma=\sigma_{est}$)' + '\nPSNR={:o.4g}'.format(psnr_visushrink), size=20)
plt.subplot(235), plt.imshow(im_visushrink2/im_visushrink2.max()),
plt.axis('off')
plt.title('Wavelet denoising\n' + r'(VisuShrink, $\sigma=\sigma_{est}/2$)' + '\nPSNR={:o.4g}'.format(psnr_visushrink2), size=20)
plt.subplot(236), plt.imshow(im_visushrink4/im_visushrink4.max()),
plt.axis('off')
plt.title('Wavelet denoising\n' + r'(VisuShrink, $\sigma=\sigma_{est}/4$)' + '\nPSNR= {:o.4g}'.format(psnr_visushrink4), size=20)
plt.show()
```

Clipping input data to the valid range for imshow with RGB data ([0..1] for floats or [0..255] for integers).

如果您运行前面的代码块，您将得到以下图形：

![](img/153f6c46a9f2922da974216665473a78_396_0.png)

原始图像

![](img/153f6c46a9f2922da974216665473a78_396_1.png)

含噪图像
PSNR=18.53

![](img/153f6c46a9f2922da974216665473a78_396_2.png)

小波去噪
(贝叶斯收缩)
PSNR=32.5345

![](img/153f6c46a9f2922da974216665473a78_396_3.png)

小波去噪
(视觉收缩, σ = σ_est)
PSNR=29.75

![](img/153f6c46a9f2922da974216665473a78_396_4.png)

小波去噪
(视觉收缩, σ = σ_est/2)
PSNR=31.36

![](img/153f6c46a9f2922da974216665473a78_396_5.png)

小波去噪
(视觉收缩, σ = σ_est/4)
PSNR=27.76

## 基于小波变换的图像融合

**图像融合**是将多个输入图像组合成一个输出图像的过程，该输出图像比任何单个输入图像都能更好地描述场景。一个良好的图像融合方法应具备以下特性：

-   它能保留不同图像上的大部分有用信息。
-   它不会产生可能分散或误导人类观察者或任何后续图像处理步骤的伪影。
-   它必须可靠且稳健。
-   它不应丢弃任何输入图像中包含的任何显著信息。

在本问题中，你将学习如何使用小波变换进行图像融合（小波系数将被融合），具体步骤如下：

首先，让我们使用以下代码片段导入所需的库：

```python
import pywt
import cv2
import numpy as np
```

根据融合方法定义以下系数融合函数：

```python
def fuseCoeff(cooef1, cooef2, method):
    if (method == 'mean'):
        cooef = (cooef1 + cooef2) / 2
    elif (method == 'min'):
        cooef = np.minimum(cooef1,cooef2)
    elif (method == 'max'):
        cooef = np.maximum(cooef1,cooef2)
    else:
        cooef = []
    return cooef
```

指定融合方法（可以是 min 或 mean）：

```python
# Params
fusion_method = 'mean'
```

读取要融合的输入图像。我们将使用同一原始图像的两个不同版本，第一个版本左侧部分模糊，第二个版本右侧部分模糊。

我们的目标是融合这两张图像，使最终图像包含来自两侧的细节：

```python
im1 = cv2.imread('images/Img_03_05.jpg',0)
im2 = cv2.imread('images/Img_03_06.jpg',0)
```

我们需要确保两张图像尺寸相同，因此进行如下调整：

```python
im2 = cv2.resize(im2,(im1.shape[1], im1.shape[0]))
#print(im1.shape, im2.shape)
```

## 融合算法

对每个输入图像执行小波变换以计算相应的系数：

```python
wavelet = 'sym2' #'bior1.1' #'haar' #'db1'
coef1 = pywt.wavedec2(im1[:,:], wavelet)
coef2 = pywt.wavedec2(im2[:,:], wavelet)
#print(coef1[0].shape, len(coef1))
```

对两个图像的每一层执行融合：

```python
fused_coef = []
for i in range(len(coef1)):
    # The first values in each decomposition is the approximation
    # values of the top level
    if(i == 0):
        fused_coef.append(fuseCoeff(coef1[0], coef2[0], fusion_method))
    else:
        # For the rest of the levels we have tupels with 3 coeficents
        c1 = fuseCoeff(coef1[i][0], coef2[i][0],fusion_method)
        c2 = fuseCoeff(coef1[i][1], coef2[i][1], fusion_method)
        c3 = fuseCoeff(coef1[i][2], coef2[i][2], fusion_method)
        fused_coef.append((c1,c2,c3))
```

融合系数后，我们需要使用逆离散小波变换将其转换回图像：

```python
#print(len(fused_cooef))
fused_image = pywt.waverec2(fused_cooef, wavelet)
```

使用以下方法将值归一化为 uint8 格式：

```python
#fused_image = np.multiply(np.divide(fused_image -
np.min(fused_image),(np.max(fused_
image) - np.min(fused_image))),255)
fused_image = 255*fused_image / np.max(fused_image)
fused_image = fused_image.astype(np.uint8)
```

最后，绘制原始图像、平均图像和小波融合图像：

```python
#print(fused_image.shape)
plt.figure(figsize=(20,20))
plt.subplot(221), plt.imshow(im1), plt.axis('off'), plt.title ('Image1',
size=20)
plt.subplot(222), plt.imshow(im2), plt.axis('off'), plt.title ('Image2',
size=20)
#print(np.max(im1), np.max(im2))
plt.subplot(223), plt.imshow(im1//2 + im2// 2), plt.axis('off'),
plt.title('Average Image', size=20)
#cv2.cvtColor(fused_image,cv2.COLOR_BGR2RGB))
plt.subplot(224), plt.imshow(fused_image), plt.axis('off'),
plt.title('Fused Image with Wavelets', size=20)
```

```python
#cv2.cvtColor(fused_image,cv2.COLOR_BGR2RGB))
plt.tight_layout()
plt.show()
```

你将得到如下所示的图像：

![](img/153f6c46a9f2922da974216665473a78_402_0.png)

从上图可以看出，与平均输出相比，使用小波变换进行图像融合时，最终图像中包含了来自两张图像的更多细节（可使用 PSNR 进行比较）。

## 基于 DCT 的安全扩频数字水印

**数字水印**是一种可见或最好是不可见的识别码，它永久嵌入在图像中，并在任何解密过程后仍然存在于图像中。为了有效，水印应具备以下特性：

-   水印应在感知上不可见，或者其存在不应干扰受保护的作品。
-   水印必须难以（希望是不可能）移除。如果只有部分知识可用（例如，水印在图像中的确切位置未知），那么在水印丢失之前，移除或破坏水印的尝试应导致保真度严重下降（例如，对常见信号处理、几何失真和诡计攻击具有鲁棒性）。

在本问题中，我们将实现一种水印技术（基于 DCT），其中水印被构造为一个**独立同分布**的高斯随机向量，并以类似扩频的方式不可感知地插入到数据的感知上最重要的频谱分量中：

在这种机制下插入水印使得水印对信号处理操作（如有损压缩、滤波、数模和模数转换、重新量化等）以及常见的几何变换（如裁剪、缩放、平移和旋转）具有鲁棒性，前提是原始图像可用并且可以成功地与变换后的水印图像进行配准。算法描述如下（随机水印向量 X 被插入到图像向量 V 中以获得）：

```
插入水印
$v'_i = v_i(1 + \alpha x_i)$

提取水印
$x'_i = \left( \frac{v'_i}{v_i} - 1 \right) / \alpha$

评估水印相似度
$\text{sim}(X, X^*) = \frac{X^* \cdot X}{\sqrt{X^* \cdot X^*}} \sim N(0, 1)$
$N\left(0, \sum_{i=1}^n x_i^{*2}\right) = N(0, X^* \cdot X^*)$
```

> sim(X, X*) > 6
> 误报概率
> 极小

> 取自论文
> https://pdfs.semanticscholar.org/ea0f/8aae9a72ca6bb07c14ba9a34fe252bf42672.pdf

从测试图像中提取可能的水印后，我们需要计算其与实际水印的相似度。如果相似度很高（例如 > 6），那么这极不可能是误报，我们可以安全地得出测试图像中存在水印的结论：

让我们从导入所需的库开始：

```python
from scipy.fftpack import dct, idct

from skimage.io import imread
from skimage.color import rgb2gray
import numpy as np
import matplotlib.pylab as plt
from mpl_toolkits.axes_grid1 import make_axes_locatable
```

使用 scipy.fftpack 实现二维 DCT 和 IDCT：

```python
def dct2(a):
    return dct(dct(a.T, norm='ortho').T, norm='ortho')
def idct2(a):
    return idct(idct(a.T, norm='ortho').T, norm='ortho')
```

实现以下函数，将长度为 $k$（作为参数传入）的随机水印嵌入到输入图像中。缩放参数 $a$ 表示水印改变图像的程度。

水印被嵌入到最高值的 DCT 系数中。

你需要返回水印嵌入的索引和系数、生成的随机水印以及输出（带水印的）图像：

```python
def embed(im, k, alpha):
    m, n = im.shape
    d = dct2(im)
    indices = np.dstack(np.unravel_index(np.argsort(d.ravel()), (m, n)))
    [0]
    indices = indices[-(k+1):-1]
    cw = d[indices[:,0], indices[:,1]]
    w = np.random.randn(k)

    #w = w / np.linalg.norm(w)
    ci = cw * (1 + alpha * w)
    d[indices[:,0], indices[:,1]] = ci
    im1 = idct2(d)
    return im1, indices, cw, w
```

现在，实现以下函数以检测图像中是否存在水印。首先，从测试图像中提取可能的水印，然后计算/返回相似度：

```python
def detect(test, indices, cw, w, alpha):
    d = dct2(test)
    testc = d[indices[:,0], indices[:,1]]
    what = (testc/cw - 1) / alpha
    gamma = what@w/(np.linalg.norm(what)) #*np.linalg.norm(w))
    return gamma
```

最后，使用 `embed()` 函数将长度为1000的水印嵌入到灰度 Lena 图像中。然后，通过使用以下代码，按照前面描述的方法，用 `detect()` 函数计算相似度来检测水印的存在：

```python
k = 1000
alpha = 0.1
im = rgb2gray(imread('images/Img_03_01.jpg'))
im = (255*im).astype(np.uint8)
im1, indices, cw, w = embed(im, k=k, alpha=alpha)
print('mean difference={}, max difference={}'.format(np.mean(np.abs(im1-im)), np.max(np.abs(im1-im))))
```

```
mean difference=2.6071608020919417, max difference=14.776609523614354
```

```python
similarity = detect(im1, indices, cw, w, alpha)
print('detected similarity={}'.format(similarity))
```

```
detected similarity=31.766072489910982
```

从上述结果可以看出，相似度为 31.766 >> 因此，我们可以得出结论：该图像包含水印。

绘制原始图像、带水印图像和最大差异图像如下：

```python
fig = plt.figure(figsize=(20,10))
plt.gray()
plt.subplots_adjust(0,0,1,0.925,0.05,0.05)
plt.subplot(131), plt.imshow(im), plt.axis('off'), plt.title('original image {}'.format(im.shape), size=20)
plt.subplot(132), plt.imshow(im1), plt.axis('off'),
plt.title(r'watermarked image: $v_i^{\prime}=v_i.(1+\alpha x_i)$', size=20)
plt.subplot(133)
last_axes = plt.gca()
img = plt.imshow((np.abs(im1-im)).astype(np.uint8))
divider = make_axes_locatable(img.axes)
cax = divider.append_axes("right", size="5%", pad=0.05)
fig.colorbar(img, cax=cax)
plt.sca(last_axes)
plt.axis('off'), plt.title('difference image', size=20)
plt.show()
```

下图显示了绘制结果：

![](img/153f6c46a9f2922da974216665473a78_409_0.png)

## 总结

在本章中，我们涵盖了各种图像处理概念及相关问题，包括去模糊、去噪、模板匹配、逆问题、有损图像压缩和水印。至此，你应该能够使用不同的算法（例如，Richardson-Lucy 算法）对图像进行反卷积/去模糊，并使用不同的技术（例如，DCT/DWT）以及不同的 Python 库（如 opencv-python 和 scikit-image）对图像进行去噪。你还学习了一些高级问题，例如对图像应用 JPEG 压缩和保护扩频水印。在下一章中，我们将开始介绍图像增强技术，并将使用空间卷积来实现空间域滤波器。

## 问题

- 使用鸟类模板图像，通过相位相关从一群鸟的图像中检测最佳匹配的鸟。输出应如下所示：

![](img/153f6c46a9f2922da974216665473a78_411_0.png)

- 使用不同正则化超参数（μ）值的 *Tikhonov* 方法对失焦的书页图像进行去模糊，并绘制所得输出图像的 PSNR。图形应如下所示：

![](img/153f6c46a9f2922da974216665473a78_412_0.png)

- 证明扩频水印在不同类型的图像变换攻击下具有弹性（例如，攻击后检测到的相似度大于用于检测水印存在的阈值值 5，使用直方图均衡化、对比度拉伸等），使用灰度 Lena 输入图像。特别是，在攻击后展示这一点。输出应如下所示：

```
attack:histogram equalization, detected similarity=8.43372733859099
```

### 对带有随机水印的水印图像的攻击：直方图均衡化

![](img/153f6c46a9f2922da974216665473a78_413_0.png)

![](img/153f6c46a9f2922da974216665473a78_413_1.png)

![](img/153f6c46a9f2922da974216665473a78_413_2.png)

```
attack:contrast stretching, detected similarity=7.947703201197259
```

### 对带有随机水印的水印图像的攻击：对比度拉伸

![](img/153f6c46a9f2922da974216665473a78_413_3.png)

![](img/153f6c46a9f2922da974216665473a78_413_4.png)

![](img/153f6c46a9f2922da974216665473a78_413_5.png)

```
attack:enlarge+shrink, detected similarity=19.613932878864617
```

### 对带有随机水印的水印图像的攻击：放大+缩小

![](img/153f6c46a9f2922da974216665473a78_413_6.png)

![](img/153f6c46a9f2922da974216665473a78_413_7.png)

![](img/153f6c46a9f2922da974216665473a78_413_8.png)

### 攻击后检测到的相似度
sim(X,X*), FP threshold=5

![](img/153f6c46a9f2922da974216665473a78_414_0.png)

## 关键术语

DFT, DCT, JPEG compression, watermarking, inverse problems, Tikhonov, convolution, deconvolution, deblurring, Wiener, wavelet, denoising

### 参考文献

- https://pdfs.semanticscholar.org/eaof/8aae9a72ca6bbo7c14ba9a34fe252bf42672.pdf
- https://stackoverflow.com/questions/32664481/matlab-template-matching-using-fft
- https://www.youtube.com/watch?v=SS-8zvevw_c
- https://www.pyimagesearch.com/2015/09/07/blur-detection-with-opencv/
- https://www.youtube.com/watch?v=aVTrlKHucJl
- https://www.youtube.com/watch?v=nn1aFFlKq7O
- http://www-video.eecs.berkeley.edu/~avz/ee225b/still_image_compression.pdf
- https://pywavelets.readthedocs.io/en/latest/

# 第5章

## 图像增强

### 简介

**图像增强**的目标是提高图像质量或使图像的特定特征更加突出。所使用的技术通常是更通用的技术，并且通常不假设存在强大的退化过程模型（与我们将在下一章看到的图像恢复不同）。图像增强技术的一些示例包括去噪/平滑、对比度增强和锐化。用于计算图像梯度/导数（用于边缘检测）的空间滤波技术也可以被视为图像增强技术。

在本章中，我们将学习如何使用经典图像处理技术，基于空间滤波器解决一些流行的图像处理问题（例如，图像去噪、锐化、增强低对比度图像的对比度、检测边缘等），以及一些实际应用，例如指纹清理（使用形态学操作）。所有这些增强操作都将使用来自流行 Python 库（如 PIL 和 scikit-image）的函数来实现。

### 结构

本章组织如下：

- 目标
- 问题
- 使用 PIL 进行噪声去除和平滑的图像增强滤波器
  - 使用 BLUR 滤波器去除椒盐噪声
  - 使用高斯 BLUR 滤波器去除椒盐噪声
  - 使用中值滤波器去除椒盐噪声
  - 使用最大值、最小值和众数滤波器去除图像中的异常值
  - 在图像上逐步应用高斯模糊、中值、众数和最大值滤波器
  - 使用非锐化掩蔽锐化图像
- 使用 scikit-image filters 模块
- 使用 PIL ImageFilter 模块
- 使用 SimpleITK 进行拉普拉斯锐化
- 使用 opencv-python 实现非锐化掩蔽
- 图像平均以去除随机噪声
- 使用曲率驱动算法进行图像去噪
- 使用 opencv-python 进行对比度拉伸/直方图均衡化
- 指纹清理和细节特征提取
  - 使用形态学操作进行指纹清理
  - 从增强后的指纹中提取特征（细节）
- 使用 LOG/过零点和 Canny 与整体嵌套网络进行边缘检测
  - 计算图像导数
  - 使用 LoG/过零点
  - 使用 Canny 和整体嵌套（基于深度学习模型）

## 总结

## 问题

## 关键术语

### 参考文献

## 问题

### 使用 PIL 进行噪声去除和平滑的图像增强滤波器

在本节中，我们将讨论一些空间域滤波器以及如何使用 **Pillow** 库函数实现它们。你将了解线性滤波器，如平均（均值）和高斯（加权均值），以及非线性滤波器，如 **最大值** 和 **最小值** 滤波器。所有滤波器内部都是通过在图像上滑动并应用卷积核窗口来实现的，每个输出像素是输入图像中对应输入像素邻域像素的（线性或非线性）函数。

## 使用模糊滤波器去除椒盐噪声

移动平均或方框滤波器是所有滤波器中最简单的一种。它将每个像素替换为以该像素为中心的正方形区域内像素值的平均值。下图首先通用地定义了线性滤波器，然后将方框滤波器作为一个特例展示：

## 线性滤波器

![](img/153f6c46a9f2922da974216665473a78_424_0.png)

在本问题中，我们将使用 PIL 的 `filter()` 函数将方框模糊滤波器应用于一张带噪声的山魈 RGB 图像，并观察不同噪声水平下的平滑效果，如下所示：

首先，使用以下几行代码导入所需的库：

```python
# comment out the following line of code only if you are not
# running from jupyter notebook
%matplotlib inline
import numpy as np
import matplotlib.pylab as plt
from PIL import Image, ImageFilter
from copy import deepcopy
```

定义以下函数，使用 `matplotlib.pylab` 模块的 `imshow()` 函数来显示图像，如下所示：

```python
def plot_image(image, title=None, sz=20):
    plt.imshow(image)
    plt.title(title, size=sz)
    plt.axis('off')
```

定义以下函数，用于向图像添加*椒盐*（脉冲）噪声。让我们通过接受三个额外的参数（在输入图像（作为第一个参数）之后）使函数更具通用性，即 `prop_noise`（输入像素中将有多少比例是噪声）以及是否对图像应用盐（白色像素）或椒（黑色像素）噪声；默认情况下，两种类型的噪声像素都会添加，如下所示：

```python
def add_noise(im, prop_noise, salt=True, pepper=True):
    im = deepcopy(im)
    n = int(im.width * im.height * prop_noise)
    x, y = np.random.randint(0, im.width, n), np.random.randint(0, im.height, n)
    for (x,y) in zip(x,y):
        im.putpixel((x, y), \
            # generate salt-and-pepper noise
            ((0,0,0) if np.random.rand() < 0.5 else (255,255,255)) if salt and pepper \
            else (255,255,255) if salt \
            else (0, 0, 0)) # if pepper
    return im
```

读取输入图像。对于不同的噪声水平（比例），向输入图像添加脉冲噪声，然后使用 `Image.filter()` 方法配合 `ImageFilter.BLUR` 参数应用模糊滤波器来平滑带噪声的图像。绘制每种情况下获得的输出图像。

如前所述，它通过将每个像素设置为以该像素为中心、向每个方向延伸 `radius` 像素的正方形框内像素的平均值来模糊图像。

支持任意大小的浮点半径，默认半径在以下代码片段中，您将使用一个 3x3 的方框模糊滤波器。

使用一个针对任何半径值都以相对于图像大小的线性时间运行的优化实现，如下所示：

```python
orig = Image.open('images/Img_04_01.jpg')
i = 1
plt.figure(figsize=(12,35))
for prop_noise in np.linspace(0.05,0.3,6):
    # choose random locations inside image
    im = add_noise(orig, prop_noise)
    plt.subplot(6,2,i), plot_image(im, 'Original Image with ' + str(int(100*prop_noise)) + '% added noise')
    im1 = im.filter(ImageFilter.BLUR)
    plt.subplot(6,2,i+1), plot_image(im1, 'Blurred Image')
    i += 2
plt.show()
```

添加了 5% 噪声的原始图像

模糊后的图像

![](img/153f6c46a9f2922da974216665473a78_428_0.png)

![](img/153f6c46a9f2922da974216665473a78_428_1.png)

添加了 10% 噪声的原始图像

模糊后的图像

![](img/153f6c46a9f2922da974216665473a78_428_2.png)

![](img/153f6c46a9f2922da974216665473a78_428_3.png)

添加了 15% 噪声的原始图像

模糊后的图像

![](img/153f6c46a9f2922da974216665473a78_428_4.png)

![](img/153f6c46a9f2922da974216665473a78_428_5.png)

添加了 20% 噪声的原始图像

模糊后的图像

![](img/153f6c46a9f2922da974216665473a78_429_0.png)

![](img/153f6c46a9f2922da974216665473a78_429_1.png)

添加了 25% 噪声的原始图像

模糊后的图像

![](img/153f6c46a9f2922da974216665473a78_429_2.png)

![](img/153f6c46a9f2922da974216665473a78_429_3.png)

添加了 30% 噪声的原始图像

模糊后的图像

![](img/153f6c46a9f2922da974216665473a78_429_4.png)

![](img/153f6c46a9f2922da974216665473a78_429_5.png)

从前面的图中可以看出，噪声比例越小，降噪和平滑效果越好（模糊程度也越低）。

## 使用高斯模糊滤波器去除椒盐噪声

尽管移动平均滤波器简单且快速，但它有两个缺点（可能导致滤波后的图像出现伪影）：

-   它不是各向同性的（即不是圆形对称的），而是沿对角线方向的平滑程度大于沿行和列方向。
-   权重有一个突然的截止，而不是逐渐衰减到零，这会在平滑后的图像中留下不连续性。

为了克服这些缺点，可以计算一个近似于圆形（而非正方形）邻域的格点平均值。这通常使用高斯滤波器实现，高斯滤波器是唯一可分离的滤波器（可以表示为两个一维高斯滤波器的乘积），并且至少在格点近似下是圆形对称的。从中心到核边缘的权重也会衰减到零。下图定义了一个高斯滤波核，并展示了高斯核的 3x3 和 5x5 近似（对于 σ² = 1）：

## 线性滤波器

**高斯滤波器** $w_{kl} = \frac{1}{2\pi\sigma^2} \exp \left\{ \frac{-(k^2+l^2)}{2\sigma^2} \right\}$

![](img/153f6c46a9f2922da974216665473a78_431_0.png)

让我们首先使用以下代码片段再次读取输入的*山魈*图像，并向图像添加固定比例（20%）的脉冲噪声：

```python
im = Image.open('images/Img_04_01.jpg')
im = add_noise(im, prop_noise = 0.2)
```

让我们再次使用 PIL 的 `Image.filter()` 方法，这次使用 `ImageFilter.GaussianBlur` 并设置不同的 `radius` 参数值（从 1 到 3），并使用以下代码片段绘制输出图像：

```python
plt.figure(figsize=(20,15))
i = 1
for radius in np.linspace(1, 3, 12):
    im1 = im.filter(ImageFilter.GaussianBlur(radius))
    plt.subplot(3,4,i)
    plot_image(im1, 'radius = ' + str(round(radius,2)))
    i += 1
plt.suptitle('PIL Gaussian Blur with different Radius', size=30)
plt.show()
```

## 不同半径的 PIL 高斯模糊

![](img/153f6c46a9f2922da974216665473a78_432_0.png)

上图显示了前面代码块的输出。可以看出，使用高斯滤波器时，半径越大，图像变得越平滑，去除了越来越多的噪声，同时也使图像更加模糊。

## 使用中值滤波器去除椒盐噪声

邻域平均可以抑制孤立的超范围噪声，但副作用是它也会模糊突变，如线条特征、尖锐边缘和其他对应于高空间频率的图像细节。非线性中值滤波器通常比线性均值滤波器在保留图像中有用细节方面做得更好，并且它在去除图像中的脉冲噪声方面特别有效。

与**均值**滤波器类似，**中值**滤波器依次考虑图像中的每个像素，并查看其附近的邻域像素，以判断它是否代表其周围环境。它不是简单地将像素值替换为邻域像素值的平均值，而是将其替换为这些值的中值。中值的计算方法是首先将周围邻域的所有像素值按数值顺序排序，然后将被考虑的像素替换为平均像素值，如下所示：

首先，使用以下几行代码读取输入的 Lena 图像，并使用前面定义的函数向图像添加 1% 的随机脉冲噪声：

```python
im = Image.open('images/Img_04_02.jpg')
im = add_noise(im, prop_noise = 0.1)
```

对于不同大小的核窗口 7x7，并使用 PIL 的 `Image.filter()` 方法配合 `ImageFilter.MedianFilter` 以及给定的大小作为参数创建中值滤波器。绘制每种滤波器大小的输出图像。

如前所述，它为给定大小的滑动窗口的每个可能位置选择中值像素值，如下所示：

```python
plt.figure(figsize=(20,10))
plt.subplot(1,4,1)
plot_image(im, 'Input noisy image')
i = 2
for sz in [3,7,11]:
    im1 = im.filter(ImageFilter.MedianFilter(size=sz))
    plt.subplot(1,4,i), plot_image(im1, 'Output (Filter size=' + str(sz) + ')', 20)
    i += 1
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_434_0.png)

从前面的输出可以看出，与均值滤波器相比，中值滤波器产生的模糊较少，但当使用较大的核时，它会在输出图像中产生更多的斑块效应（纹理损失）。

## 最大值、最小值和众数滤波器用于去除图像中的异常值

最大值和最小值是另一对滤波器的例子，与中值滤波器类似，它们对应于滑动窗口中像素的顺序统计量。在本节中，我们将了解如何通过实现来应用最大值、最小值和众数滤波器去除图像中的噪声。

## 最小值滤波器

该滤波器将中心像素替换为运行窗口（邻域）中最暗的像素（即最小值像素）。此滤波器通常用于去除图像中的盐噪声，如下所示：

读取骨骼的输入X光图像，并使用以下代码行仅向图像添加随机盐噪声。

由于我们不想添加椒盐噪声，因此将`add_noise()`函数的相应参数设置为`False`，如下所示：

```
orig = Image.open('images/Img_04_11.jpg')
im = add_noise(orig, prop_noise = 0.2, pepper=False)
```

使用与之前相同的PIL函数对图像应用最小值滤波器，但这次使用对应于不同滤波器核大小的`ImageFilter.MinFilter`参数。使用以下代码片段绘制输出图像：

```
plt.figure(figsize=(20,10))
plt.subplot(1,4,1)
plot_image(im, 'Input noisy image')
i = 2
for sz in [3,7,11]:
    im1 = im.filter(ImageFilter.MinFilter(size=sz))
    plt.subplot(1,4,i), plot_image(im1, 'Output (Filter size=' + str(sz) + ')')
    i += 1
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_438_0.png)

从前面的图中可以看出，最小值滤波器能够去除图像中的盐噪声。

## 最大值滤波器

该滤波器将中心像素替换为邻域中最亮的像素（即最大值像素）。此滤波器通常用于去除图像中的椒噪声，如下所示：

这次使用以下代码行仅向原始X光图像添加随机椒噪声。

由于我们不想添加盐噪声，因此将`add_noise()`函数的相应参数设置为`False`，如下所示：

```
im = add_noise(orig, prop_noise = 0.3, salt=False)
```

使用与之前相同的PIL函数对图像应用最大值滤波器，但这次使用对应于不同滤波器核大小的`ImageFilter.MaxFilter`参数。使用以下代码片段绘制输出图像：

```
plt.figure(figsize=(20,10))
plt.subplot(1,4,1)
plot_image(im, 'Input noisy image')
i = 2
for sz in [3,7,11]:
    im1 = im.filter(ImageFilter.MaxFilter(size=sz))
    plt.subplot(1,4,i), plot_image(im1, 'Output (Filter size=' + str(sz) + ')')
    i += 1
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_440_0.png)

从前面的图中可以看出，最大值滤波器能够去除图像中的椒噪声。

## 众数滤波器

众数滤波器用于通过将像素替换为从特定窗口大小中选择的最频繁出现的像素值（像素邻域的众数值）来去除图像中的噪声。正如您将在以下步骤中看到的，众数滤波器（类似于中值滤波器）在去除噪声的同时保留图像中的锐利边缘方面非常有效：

读取UMBC ITE大楼的输入图像，并使用以下代码行向图像添加10%的椒盐噪声：

```
orig = Image.open('images/Img_04_20.jpg')
im = add_noise(orig, prop_noise = 0.1)
```

使用与之前相同的PIL函数对图像应用众数滤波器，但这次使用对应于不同滤波器核大小的`ImageFilter.ModeFilter`参数。使用以下代码片段绘制输出图像：

```
plt.figure(figsize=(20,20))
plt.subplot(1,3,1)
plot_image(im, 'Input noisy image', 25)
i = 2
for sz in [3,5]:
    im1 = im.filter(ImageFilter.ModeFilter(size=sz))
    plt.subplot(1,3,i), plot_image(im1, 'Output (Filter size=' + str(sz) + ')', 25)
    i += 1
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_442_0.png)

请注意众数滤波器如何通过保持水平和垂直边缘不模糊来去除输入图像中的脉冲噪声，如前面的输出图所示。

## 在图像上渐进应用高斯模糊、中值、众数和最大值滤波器

在这个问题中，我们将对Lena图像渐进地应用高斯、中值、众数和最大值滤波器（对每个滤波器运行四次迭代，每次将滤波器应用于从前一次迭代获得的滤波输出，从输入图像开始）。

我们将为每个滤波器绘制每次迭代的图像，以查看每个偶数次迭代的模糊输出，使用以下代码片段。第i行对应于通过第2*i次渐进应用滤波器获得的输出，如下所示：

```
im = Image.open('images/Img_04_02.jpg')
plt.figure(figsize=(10,15))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
im1 = im.copy()
sz = 5
for i in range(8):
    im1 = im1.filter(ImageFilter.GaussianBlur(radius=sz))
    if i % 2 == 0:
        plt.subplot(4,4,4*i//2+1), plot_image(im1, 'Gaussian Blur' if i == 0 else None, 25)
im1 = im.copy()
for i in range(8):
    im1 = im1.filter(ImageFilter.MedianFilter(size=sz))
    if i % 2 == 0:
        plt.subplot(4,4,4*i//2+2), plot_image(im1, 'Median' if i == 0 else None, 25)
im1 = im.copy()
for i in range(8):
    im1 = im1.filter(ImageFilter.ModeFilter(size=sz))
    if i % 2 == 0:
        plt.subplot(4,4,4*i//2+3), plot_image(im1, 'Mode' if i == 0 else None, 25)
im1 = im.copy()
for i in range(8):
    im1 = im1.filter(ImageFilter.MaxFilter(size=sz))
    if i % 2 == 0:
        plt.subplot(4,4,4*i//2+4), plot_image(im1, 'Max' if i == 0 else None, 25)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_444_0.png)

![](img/153f6c46a9f2922da974216665473a78_445_0.png)

从前面的图中请注意以下几点：

中值滤波器产生了最佳结果，它不像高斯模糊那样过度模糊图像，也不像众数滤波器那样使图像失真/像素化。众数滤波器似乎能更好地保留锐利边缘，但代价是引入了伪影/像素化。

中值和众数滤波器的渐进应用在最后一次迭代时几乎停止改变输出图像，而高斯模糊则始终使图像模糊（最终，它将产生具有均匀颜色/强度的图像）。

## 使用反锐化掩模锐化图像

*反锐化*滤波器是一种简单的锐化算子，它通过从原始图像中减去平滑（未锐化）版本的图像来增强边缘（以及图像中的其他高频分量）。锐化的目的是突出图像中的细节或增强已经模糊的细节。在本节中，您将学习如何使用SimpleITK和opencv-python库函数通过反锐化掩模锐化图像。下图显示了反锐化掩模的基本概念：

```
g(x, y) = f(x, y) - f_{smooth}(x, y)
f_{sharp}(x, y) = f(x, y) + k * g(x, y)
```

### 使用scikit-image filters模块

scikit-image库的filters模块提供了一个`unsharp_mask()`函数，如下所示：

它接受一个`radius`和一个`amount`参数。

根据文档，每个过冲的大小（边缘边框变得多暗或多亮）由参数`amount`控制。

参数`radius`指的是平滑核的半径。

我们也可以将其理解为要添加到边缘的对比度，而边缘轮廓的宽度不受此影响。

让我们从使用以下代码片段导入所需的模块和函数开始：

```
#! pip install --upgrade scikit-image
#import skimage
#skimage.filters.__all__
import numpy as np
import matplotlib.pylab as plt
from skimage.io import imread
```

from skimage.filters import unsharp_mask

以下代码块演示了如何使用 `unsharp_mask()` 函数，并通过为函数参数设置不同的值，来观察当滤波器应用于读取的输入图像时，对输出锐化图像的影响：

```
im = imread('images/Img_04_04.jpg')
im1 = unsharp_mask(im, radius=1, amount=1)

im2 = unsharp_mask(im, radius=5, amount=2)
im3 = unsharp_mask(im, radius=20, amount=3)
```

下图展示了使用上述代码块获得的输出图像。从以下代码中可以看出，`radius` 和 `amount` 参数的值增加得越多，图像就变得越锐化：

```
fig, axes = plt.subplots(nrows=2, ncols=2, sharex=True, sharey=True,
figsize=(20, 12
))
axes = axes.ravel()
axes[0].set_title('Original image', size=20), axes[0].imshow(im)
axes[1].set_title('Enhanced image, radius=1, amount=1.0', size=20),
axes[1].imshow(im1)
axes[2].set_title('Enhanced image, radius=5, amount=2.0', size=20),
axes[2].imshow(im2)
axes[3].set_title('Enhanced image, radius=20, amount=3.0', size=20),
axes[3].imshow(im3)
for ax in axes:
ax.axis('off')
fig.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_449_0.png)

![](img/153f6c46a9f2922da974216665473a78_449_1.png)

![](img/153f6c46a9f2922da974216665473a78_449_2.png)

![](img/153f6c46a9f2922da974216665473a78_449_3.png)

## 使用 PIL ImageFilter 模块

PIL.ImageFilter 模块的 `UnsharpMask()` 函数可用于对图像应用反锐化掩模。

根据文档，要增强的边缘大小受函数的 `radius` 参数影响。

较小的 `radius` 会增强小尺度（精细）细节。较高的 `radius` 值可能会在边缘处产生光晕（物体周围可察觉的微弱光圈）。

`percent` 参数表示反锐化强度，以百分比表示。

导入所需模块并读取输入的花卉图像，如下所示：

```
from PIL import Image, ImageFilter
im = Image.open('images/Img_04_05.jpg')
```

以下 Python 代码块演示了如何使用 `UnsharpMask()` 函数来锐化花卉图像，以及参数值如何影响锐化效果：

```
plt.figure(figsize=(15,16))
plt.subplot(221), plot_image(im, 'original')
im1 = im.filter(ImageFilter.UnsharpMask(radius=2, percent=150))
plt.subplot(222), plot_image(im1, 'unsharp masking, radius=2, percent=150')
im1 = im.filter(ImageFilter.UnsharpMask(radius=5, percent=200))
plt.subplot(223), plot_image(im1, 'unsharp masking, radius=5, percent=200')

im1 = im.filter(ImageFilter.UnsharpMask(radius=10, percent=250))
plt.subplot(224), plot_image(im1, 'unsharp masking, radius=10, percent=250')
plt.tight_layout()
plt.show()
```

下图展示了运行代码后获得的锐化输出图像：

原始图像

![](img/153f6c46a9f2922da974216665473a78_452_0.png)

反锐化掩模，radius=2, percent=150

![](img/153f6c46a9f2922da974216665473a78_452_1.png)

反锐化掩模，radius=5, percent=200

![](img/153f6c46a9f2922da974216665473a78_452_2.png)

反锐化掩模，radius=10, percent=250

![](img/153f6c46a9f2922da974216665473a78_452_3.png)

## 使用 SimpleITK 进行拉普拉斯锐化

SimpleITK 库的 `UnsharpMaskImageFilter()` 也可用于锐化图像。

这是一个边缘增强滤波器。

该滤波器从图像中减去一个平滑版本，以实现前面描述的边缘增强效果。

它具有可配置的 `amount`、`radius`（sigma）和 `threshold`，以及是否将结果值钳制到输出类型的范围。

让我们首先使用以下代码片段导入所需的库和模块：

```
import SimpleITK as sitk
import numpy as np
import matplotlib.pylab as plt
```

读取 UMBC ITE 大楼的输入图像。注意，要读取的图像类型必须指定为浮点数（因为 *反锐化掩模* 滤波器不接受 **uint8** 图像）。

```
image = sitk.ReadImage('images/Img_04_20.jpg', sitk.sitkFloat32)
```

通过调用构造函数创建 `UnsharpMaskImageFilter` 类的对象。设置 `amount` 和 `sigma`（平滑）参数。

然后，在输入图像上执行滤波器以获得输出图像，如下所示：

```
filt = sitk.UnsharpMaskImageFilter()
filt.SetAmount(1.5) # typically set between 1 and 2
filt.SetSigmas(0.15)

sharpened = filt.Execute(image)
```

使用 `GetArrayFromImage()` 函数将输入和输出图像转换为 NumPy 数组，如下所示：

```
np_image = sitk.GetArrayFromImage(image)
np_image = np_image / np_image.max()
np_sharpened = sitk.GetArrayFromImage(sharpened)
np_sharpened = np_sharpened / np_sharpened.max()
```

使用以下代码块绘制输入和输出图像：

```
plt.figure(figsize=(20,10))
plt.gray()
plt.subplots_adjust(0,0,1,1,0.05,0.05)
plt.subplot(121), plot_image(np_image, 'Original Image')
plt.subplot(122), plot_image(np_sharpened, 'Sharpened Image (with UnsharpMask)')
plt.show()
```

## 原始图像

![](img/153f6c46a9f2922da974216665473a78_455_0.png)

# 锐化后的图像（使用 UnsharpMask）

![](img/153f6c46a9f2922da974216665473a78_455_1.png)

## 使用 opencv-python 实现反锐化掩模

让我们通过根据本节开头给出的定义，自己实现反锐化掩模来结束本节。本节中我们将使用的唯一函数是来自 `cv2` 的 `GaussianBlur()`（用于获得平滑的输入图像）和 `addWeighted()`（用于混合两张图像）。

我们将按如下方式使用这些函数：

让我们读取输入图像，并使用 `cv2.GaussianBlur()` 创建一个使用 11 x 11 高斯核（σx = σy = 10）的输入平滑版本：

```
import cv2
im = cv2.imread("images/Img_04_13.png")
im_smoothed = cv2.GaussianBlur(im, (11,11), 10, 10)
```

现在，根据反锐化掩模的定义，我们得到以下公式：

*锐化后* = *原始* + *k*.(*原始* – *平滑*) = (1 + *k*).*原始* – *k*.*平滑*，其中 *k* 是一个常数。

这个方程意味着它等效于以权重 (1+k) 和 -k 分别混合原始输入图像和平滑后的输入图像。

使用 `cv2.addWeighted()` 函数，通过以下代码行获得 $k$ = 3.0 时的输出图像：

```
im1 = cv2.addWeighted(im, 1.0 + 3.0, im_smoothed, -3.0, 0) # im1 = im + 3.0*(im - im_smoothed)
```

使用以下代码片段绘制输入和输出图像：

```
plt.figure(figsize=(20,25))

plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(211), plot_image(cv2.cvtColor(im, cv2.COLOR_BGR2RGB), 'Original Image')
plt.subplot(212), plot_image(cv2.cvtColor(im1, cv2.COLOR_BGR2RGB), 'Sharpened Image')
plt.show()
```

你应该会得到一个类似于下图的图形：

原始图像

![](img/153f6c46a9f2922da974216665473a78_458_0.png)

![](img/153f6c46a9f2922da974216665473a78_458_1.png)

![](img/153f6c46a9f2922da974216665473a78_458_2.png)

![](img/153f6c46a9f2922da974216665473a78_458_3.png)

锐化后的图像

![](img/153f6c46a9f2922da974216665473a78_458_4.png)

![](img/153f6c46a9f2922da974216665473a78_458_5.png)

![](img/153f6c46a9f2922da974216665473a78_458_6.png)

![](img/153f6c46a9f2922da974216665473a78_458_7.png)

## 通过图像平均去除随机噪声

在这个问题中，你将学习如何从一堆带噪声的输入图像中估计出一张无噪声的图像，这些图像都是通过将（独立同分布的）随机噪声值与原始（无噪声）图像像素相加而创建的（这可能是由于测量误差造成的），方法仅仅是计算这些带噪声图像的均值/中位数。设置如下：

设 $X$ 为原始的 $h \times w$ 输入图像，$n$ 张带噪声的输出图像是通过将 $n$ 个（不同的）随机噪声矩阵 $E_k$（其中 $k = 1 \dots n$）与原始图像相加而生成的，$E_k$ 是维度为 $h \times w$ 的随机噪声矩阵，因此带噪声的图像为 $X + E_k$。

让我们假设噪声矩阵 $E_k$ 中的每个元素都是独立同分布的高斯分布，均值为 $0$，即对于所有 $j$，$E(i,j)_k \sim N(0, \sigma^2)$。

这里，$E(i,j)_k$ 表示第 $k$ 个噪声矩阵的元素，其中 $k = 1 \dots n$。

那么，根据以下**中心极限定理**$$\lim_{n \to \infty} \frac{\bar{E}^{(i,j)}}{\frac{\sigma}{\sqrt{n}}} \to 0$$

此处，我们有以下定义：

$$\bar{E}^{(i,j)} = \frac{\sum_{k=1}^{n} E_k^{(i,j)}}{n}$$

，即噪声矩阵中第 $(i, j)$ 个元素对应的均值。

这意味着，如果我们有大量满足独立同分布噪声假设的含噪图像，那么通过对这些含噪图像进行简单的平均，我们就能消除噪声！

如果我们有彩色含噪图像，并且对每个颜色通道分别进行平均，那么根据同样的独立同分布假设，我们就能得到一张（几乎）无噪的图像。

该结论对于任何均值为零（不必是高斯分布）的任意分布噪声都成立，其验证留给读者作为练习。

如果我们使用中位数而非均值来估计无噪图像，在独立同分布噪声下，根据中位数的中心极限定理，类似的结果同样成立。

让我们通过以下代码块导入所有必需的库、模块和函数，开始实现：

```python
from skimage import img_as_float
from skimage.util import random_noise
from skimage.metrics import peak_signal_noise_ratio
from skimage.io import imread
import matplotlib.pylab as plt
import numpy as np
```

从磁盘读取鸟的输入图像，并将其转换为浮点数（以便所有像素值都在 [0, 1] 范围内）。

通过向原始图像添加独立同分布的高斯噪声（均值为零），创建 n（例如 100）张含噪图像，使用以下代码片段：

```python
im = img_as_float(imread('images/Img_04_06.jpg')) # 原始图像
n = 100
images = np.zeros((n, im.shape[0], im.shape[1], im.shape[2]))
sigma = 0.2
for i in range(n):
    images[i,...] = random_noise(im, var=sigma**2)
```

使用 scikit-image 库函数，计算含噪图像的均值和中位数，如下所示：

```python
im_mean = images.mean(axis=0)
im_median = np.median(images, axis=0)
```

将上述两张图像（用作无噪图像的估计）的峰值信噪比与原始无噪图像进行比较。绘制原始图像、一张含噪图像以及输出图像，如下所示：

```python
plt.figure(figsize=(10,10))
plt.subplots_adjust(left=.02, right=.98, bottom=.001, top=.96,
                   wspace=.05, hspace=.01)
plt.subplot(221), plot_image(im, 'Original image')
plt.subplot(222), plot_image(images[0], 'Noisy PSNR: ' +
                            str(round(peak_signal_noise_ratio(im, images[0]),3)))
plt.subplot(223), plot_image(im_mean, 'Mean PSNR: ' +
                            str(round(peak_signal_noise_ratio(im, im_mean),3)))
plt.subplot(224), plot_image(im_median, 'Median PSNR: ' +
                            str(round(peak_signal_noise_ratio(im, im_median),3)))
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_463_0.png)

![](img/153f6c46a9f2922da974216665473a78_463_1.png)

![](img/153f6c46a9f2922da974216665473a78_463_2.png)

![](img/153f6c46a9f2922da974216665473a78_463_3.png)

从上图可以看出，两张估计图像看起来都像原始无噪图像，并且具有较高的峰值信噪比。

现在，绘制给定像素（例如索引为 (100, 100)）处含噪图像各颜色通道的直方图。将每个颜色通道的原始像素值绘制为实线。

将像素的估计值（通过平均得到）绘制为每个颜色通道的实线，如下所示：

```python
plt.figure(figsize=(10,5))
plt.hist(images[:,100,100,0], color='red', alpha=0.2, label='red')
plt.hist(images[:,100,100,1], color='green', alpha=0.2, label='green')
plt.hist(images[:,100,100,2], color='blue', alpha=0.2, label='blue')
plt.vlines(im[100,100,0], 0, 20, color='red', label='original')
plt.vlines(im[100,100,1], 0, 20, color='green', label='original')
plt.vlines(im[100,100,2], 0, 20, color='blue', label='original')
plt.vlines(im_mean[100,100,0], 0, 20, color='red', linestyles='dashed', label='estimated')
plt.vlines(im_mean[100,100,1], 0, 20, color='green', linestyles='dashed', label='estimated')
plt.vlines(im_mean[100,100,2], 0, 20, color='blue', linestyles='dashed', label='estimated')
plt.legend()
plt.grid()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_464_0.png)

从上图可以看出，即使只使用 $n=100$，估计值和 $B$ 值也与原始值和 $B$ 值非常接近。

改变 $n$ 并比较结果（留给读者完成）。

## 基于曲率驱动的图像去噪

在本问题中，你将学习如何使用曲率驱动滤波器和各向异性扩散滤波器来去除含噪图像中的噪声。

图像 $I$ 的梯度 $\kappa$ 定义如下：

$$\kappa(I) = \nabla \cdot \left( \frac{\nabla I}{|\nabla I|} \right)$$
$$= \frac{\partial}{\partial x} \left( \frac{I_x}{\sqrt{I_x^2 + I_y^2}} \right) + \frac{\partial}{\partial y} \left( \frac{I_y}{\sqrt{I_x^2 + I_y^2}} \right)$$
$$= \frac{\sqrt{I_x^2 + I_y^2} \cdot I_{xx} - I_x \cdot \frac{2 \cdot I_x \cdot I_{xx} + 2 \cdot I_y \cdot I_{xy}}{2 \cdot \sqrt{I_x^2 + I_y^2}}}{I_x^2 + I_y^2} + \frac{\sqrt{I_x^2 + I_y^2} \cdot I_{yy} - I_y \cdot \frac{2 \cdot I_x \cdot I_{yx} + 2 \cdot I_y \cdot I_{yy}}{2 \cdot \sqrt{I_x^2 + I_y^2}}}{I_x^2 + I_y^2}$$
$$= \frac{I_x^2 \cdot I_{yy} + I_y^2 \cdot I_{xx} - 2 \cdot I_x \cdot I_y \cdot I_{xy}}{(I_x^2 + I_y^2)^{\frac{3}{2}}}$$

SimpleITK 库的 CurvatureFlowImageFilter 和 MinMaxCurvatureFlowImageFilter 实现了基于曲率驱动的图像去噪算法。灰度输入图像中的等亮度轮廓被视为一个水平集。然后使用基于曲率的速度函数来演化该水平集。

对于速度函数，其中 $\kappa$ 是曲率。

对于速度函数，其中 $\kappa$ 是点 $x$ 处等亮度轮廓的平均曲率，如下式所示：

$$F_{minmax} = \begin{cases} max(\kappa, 0) & Avgstencil(x) \leq Tthreshold \\ min(\kappa, 0) & otherwise \end{cases}$$

基于曲率驱动的图像滤波器的优点在于，它能在平滑仅发生在区域内部的同时，保留清晰的边界。然而，应当注意的是，持续应用此方案最终会导致所有信息被移除，因为每个轮廓都会收缩至零并消失。

MinMaxCurvatureFlowImageFilter 使用最小/最大曲率流对图像进行去噪。

在本节中，我们将使用一张豹子的灰度图像，向其添加随机噪声，并使用曲率驱动滤波器在尽可能保留边缘的同时，有效地去除图像中的噪声，如下所示：

让我们首先导入所需的库，然后使用以下代码行读取输入图像：

```python
import SimpleITK as sitk
import matplotlib.pylab as plt
img = sitk.ReadImage('images/Img_04_11.png', sitk.sitkFloat64)
```

使用 NormalizeImageFilter() 函数，通过将输入图像的均值设为零、方差设为一来进行归一化。使用 ShotNoiseImageFilter() 函数向图像添加散粒噪声，使用以下代码片段。

散粒噪声服从泊松分布，$I$ = 其中是均值为的泊松分布随机变量。因此，噪声依赖于图像中的像素强度，如下所示：

```python
normfilter = sitk.NormalizeImageFilter()
caster = sitk.CastImageFilter()

caster.SetOutputPixelType(sitk.sitkFloat64)

tkfilter = sitk.ShotNoiseImageFilter()
tkfilter.SetScale(0.2)
img_noisy = tkfilter.Execute (img)
img_noisy = sitk.RescaleIntensity(img_noisy)
```

现在使用如下代码所示的函数，从含噪图像中去除噪声。该滤波器有两个参数：要执行的更新迭代次数和每次更新之间的时间步长。

时间步长应*足够小*以确保数值稳定性。当时间步长满足 **Courant-Friedrichs-Levy** 条件时，稳定性得到保证。广义上讲，此条件确保每个轮廓在单次迭代中移动不超过一个网格位置。

每个时间步长。在文献中，时间步长通常由用户指定，并且必须针对具体应用进行手动调整。

该滤波器利用了多线程有限差分求解器层次结构。更新使用 `CurvatureFlowFunction` 对象计算，并采用零通量诺伊曼边界条件，如下所示：

```
tkfilter = sitk.CurvatureFlowImageFilter()
tkfilter.SetNumberOfIterations(50)
tkfilter.SetTimeStep(0.1)
img_res_TK = tkfilter.Execute(img_noisy)
```

接下来，使用 `MinMaxCurvatureFlowImageFilter()` 函数，通过最小/最大曲率流对图像进行去噪。

在最小/最大曲率流中，移动的开启或关闭取决于要移除的噪声的尺度。切换取决于每个点周围半径为 R 的区域的平均图像值。R（模板半径）的选择决定了要移除的噪声的尺度。

阈值 `Tthreshold` 是在点 x 处，沿垂直于梯度的方向，在局部邻域的极值处获得的平均强度，如下所示：

```
tkfilter = sitk.MinMaxCurvatureFlowImageFilter()
tkfilter.SetNumberOfIterations(50)
tkfilter.SetTimeStep(0.1)
tkfilter.SetStencilRadius(4)
img_res_TK1 = tkfilter.Execute(img_noisy)
img_res_TK1 = sitk.RescaleIntensity(img_res_TK1)
```

## 各向异性扩散

各向异性扩散方法旨在减少图像中的噪声（或不需要的细节），同时保留特定的图像特征。对于许多应用，假设明暗过渡（边缘）是值得关注的。标准的各向异性扩散方法会移动并模糊明暗边界。各向异性扩散方法则专门用于保留边缘。

这些方法可以被视为计算图像多尺度描述的工具。将图像 $U(x)$ 嵌入到一个更高维的派生图像函数 $U(x, t)$ 中。这个更高维的函数表示热扩散方程的解，如下所示：

$$\frac{dU(\mathbf{x})}{dt} = \nabla \cdot c \nabla U(\mathbf{x})$$

，其中常数 $c$ 和初始条件 $U(x, 0)$ = 原始图像。

扩展到 $c$ 不是常数而是 $\mathbf{x}$ 的函数的情况，得到以下方程：

$$\frac{dU(\mathbf{x})}{dt} = C(\mathbf{x})\Delta U(\mathbf{x}) + \nabla C(\mathbf{x})\nabla U(\mathbf{x})$$

参数 $C$（电导率）的选择决定了各向异性扩散的强度。通常，$C$ 被选择为图像特征的某种函数，以选择性地保留或移除这些特征。例如，边缘往往比平滑区域更容易被保留，其中 $C$ 根据梯度幅度反比缩放，如以下方程所示：

$$C(\mathbf{x}) = e^{-\left(\frac{\|\nabla U(\mathbf{x})\|}{K}\right)^2}$$

*ITK* 中实现了前述方案的几种变体，作为前述方程的子类。这些方程使用迭代的、有限的前向差分技术求解。

现在，让我们使用几个各向异性扩散滤波器实现，第一个是 `CurvatureAnisotropicDiffusionImageFilter()`，用于噪声去除，使用以下代码片段。

该滤波器使用 ITK 中实现的**修正曲率扩散方程**对标量图像执行各向异性扩散。

该滤波器的默认时间步长设置为理论上稳定的最大值，其中 $N$ 是图像的维度。对于 2D 图像，这意味着有效时间步长低于 0.25。对于 3D 图像，有效时间步长低于 0.125。

```
tkfilter = sitk.CurvatureAnisotropicDiffusionImageFilter()
tkfilter.SetNumberOfIterations(100);
tkfilter.SetTimeStep(0.05);
tkfilter.SetConductanceParameter(3);
img_res_TK2 = tkfilter.Execute(img_noisy)
#img_res_TK1 = sitk.RescaleIntensity(img_res_TK1)
```

接下来，让我们使用 `GradientAnisotropicDiffusionImageFilter()` 函数，通过以下代码块从输入图像中去除噪声并获得输出图像。

该滤波器使用 ITK 中实现的基于经典梯度幅度的方程对标量图像执行各向异性扩散。

在各向异性扩散滤波器层次结构中，时间步长需要由用户显式设置。这里提到的时间步长恰好对应于 ITK 中有限差分更新方程中的 Δt。

求解此类**偏微分方程**的适当时间步长取决于图像的维度和方程的阶数。对于大多数 2D 和 3D 函数，当像素间距为单位值或关闭时，稳定值分别为 0.125 和 0.0625。

通常，您应将时间步长保持在 0.25 以下，其中 *N* 是图像维度的数量。

滤波器会自动尝试将其时间步长约束在稳定值，如果时间步长设置过高，会生成运行时警告。

电导率参数控制电导项的敏感性。作为一般规则，值越低，扩散方程保留图像特征（例如，高梯度/曲率）的能力越强。高值将导致滤波器更容易扩散图像特征。

电导率参数的典型值范围从 0.5 到 2.0，如下所示：

```
tkfilter = sitk.GradientAnisotropicDiffusionImageFilter()

tkfilter.SetNumberOfIterations(100);
tkfilter.SetTimeStep(0.05);
tkfilter.SetConductanceParameter(3);
img_res_TK3 = tkfilter.Execute(img_noisy)
```

最后，让我们绘制原始/有噪声的输入以及使用不同算法获得的所有去噪输出图像，如下所示：

```
plt.figure(figsize=(16,20))
plt.gray()
plt.subplots_adjust(0,0,1,1,0.01,0.05)
plt.subplot(321), plt.imshow(sitk.GetArrayFromImage(img)),
plt.axis('off'), plt.title('Original', size=20)
plt.subplot(322), plt.imshow(sitk.GetArrayFromImage(img_noisy)),
plt.axis('off'), plt.title('Noisy (with added Shot Noise)', size=20)
plt.subplot(323), plt.imshow(sitk.GetArrayFromImage(img_res_TK)),
plt.axis('off'), plt.title('Denoised (with CurvatureFlowImageFilter)',
size=20)
plt.subplot(324), plt.imshow(sitk.GetArrayFromImage(img_res_TK1)),
plt.axis('off'), plt.title('Denoised (with MinMaxCurvatureFlowImageFilter)', size=20)
plt.subplot(325), plt.imshow(sitk.GetArrayFromImage(img_res_TK2)),
plt.axis('off'), plt.title('Denoised (with CurvatureAnisotropicDiffusionImageFilter)', size=20)

plt.subplot(326), plt.imshow(sitk.GetArrayFromImage(img_res_TK3)),
plt.axis('off'), plt.title('Denoised (with GradientAnisotropicDiffusionImageFilter)', size=20)
plt.show()
```

原始图像

![](img/153f6c46a9f2922da974216665473a78_476_0.png)

有噪声（添加了散粒噪声）

![](img/153f6c46a9f2922da974216665473a78_476_1.png)

去噪（使用 CurvatureFlowImageFilter）

![](img/153f6c46a9f2922da974216665473a78_476_2.png)

去噪（使用 MinMaxCurvatureFlowImageFilter）

![](img/153f6c46a9f2922da974216665473a78_476_3.png)

去噪（使用 CurvatureAnisotropicDiffusionImageFilter）

![](img/153f6c46a9f2922da974216665473a78_476_4.png)

去噪（使用 GradientAnisotropicDiffusionImageFilter）

![](img/153f6c46a9f2922da974216665473a78_476_5.png)

## 使用 opencv-python 进行对比度拉伸/直方图均衡化

**直方图均衡化**使用单调和非线性映射，重新分配输入图像中的像素强度值，使得输出图像具有均匀的强度分布（平坦的直方图），从而增强图像的对比度。下图描述了直方图均衡化的变换函数：

![](img/153f6c46a9f2922da974216665473a78_477_0.png)

通常实现此算法需要遵循以下步骤：

首先，计算灰度图像所有像素的**质量函数**（让我们假设像素值为正整数，并且在 [0,255] 之间）。

下一步涉及从计算出的 PMF 计算**累积分布函数**。请注意，每个像素将被分配一个浮点值 $CDF(p)$，该值表示图像中任何像素至少具有值 $p$ 的概率。

因此，$0 \leq CDF(p) \leq 1$，并且它将是像素值的递增函数。

将每个像素 $p$ 的 $CDF(p)$ 从 $[0-1]$ 缩放到 $[0-255]$，并使用缩放后的 CDF 给出的新灰度值重新分配像素。

直方图均衡化实现可以有两种不同的形式：一种是针对整个图像的全局操作，另一种是局部（自适应）操作，通过将图像分成块并对每个块运行直方图均衡化来完成。

在本节中，你将学习如何自己实现前面描述的算法，然后使用函数来实现全局和局部（自适应）直方图均衡化，并在 RGB 和 LAB 颜色空间中增强彩色图像的对比度，如下所示：

让我们从使用以下代码行导入所需的库开始：

```
import numpy as np
import matplotlib.pylab as plt
import cv2
```

定义以下函数，该函数接受一个灰度图像作为参数，计算其像素值（来自集合 $\{0, 1, \dots, 255\}$）的直方图，然后计算其 CDF。它使用指定的颜色（默认为 'r'）绘制直方图和 CDF。

我们将使用此函数分别可视化彩色图像每个颜色通道的直方图，如下所示：

```
def plot_hist(img, col='r'):
    hist,bins = np.histogram(img.flatten(),256,[0,256])
    cdf = hist.cumsum()
    
    cdf_normalized = cdf * hist.max()/ cdf.max()
    plt.plot(cdf_normalized, color = col)
    plt.hist(img.flatten(),256,[0,256], color = col, alpha = 0.1)
    plt.xlim([0,256])
    plt.title('CDF and histogram of the color channels', size=20)
    #plt.legend(('cdf','histogram'), loc = 'upper left')
    return bins, cdf
```

现在，定义以下函数来绘制 RGB 彩色图像，并使用上面描述的函数绘制其每个颜色通道的强度直方图：

```
def plot_img_hist(img, title):
    plt.figure(figsize=(20,10))
    plt.subplot(121), plot_image(img, title)
    plt.subplot(122), plot_hist(img[...,0], 'r'), plot_hist(img[..., 1], 'g'),
    plot_hist(img[...,2], 'b')
    plt.show()
```

读取输入彩色图像，并使用 cvtColor() 函数将其从 BGR 模式转换为 RGB 模式（因为 OpenCV 以 BGR 格式存储图像，但为了使用 matplotlib.pylab 模块的 imshow() 函数以正确的颜色可视化图像，我们需要图像处于 RGB 模式），如下所示：

```
img = cv2.imread('images/Img_04_07.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```

通过使用 NumPy 的 histogram() 函数和 cumsum() 函数计算 CDF，从头开始实现直方图均衡化算法步骤。

使用最小-最大归一化缩放 CDF。

使用以下代码块重新分配像素值以拉伸图像的对比度：

```
img2 = img.copy()
for i in range(3):
    hist,bins = np.histogram(img[...,i].flatten(),256,[0,256])
    cdf = hist.cumsum()
    cdf_m = np.ma.masked_equal(cdf,0)
    cdf_m = (cdf_m - cdf_m.min())*255/(cdf_m.max()-cdf_m.min())
    #cdf_m = 255 * cdf / cdf[-1] # normalize
    cdf = np.ma.filled(cdf_m,0).astype('uint8')
    img2[...,i] = cdf[img[...,i]]
    # use linear interpolation of cdf to find new pixel values
    #img2[...,i] = np.reshape(np.interp(img[...,i].flatten(), bins [:-1],cdf),
    img[...,i].shape)
```

你可以使用 OpenCV-Python 的 equalizeHist() 函数在输入图像上获得相同的输出。

接下来，让我们在 LAB 空间中对同一图像应用对比度增强。回想一下，在 LAB 空间中，只有 *L* 通道对应于强度，其余通道表示像素的颜色。因此，我们只需在 *L* 通道上执行均衡化就足够了。

将输入 RGB 图像转换为 LAB 空间。

仅使用 OpenCV-Python 的 equalizeHist() 函数执行直方图均衡化，并仅重新分配 *L* 通道中的像素强度值，不要触碰颜色通道。

最后，使用以下代码将输出图像从 LAB 转换回 RGB 空间：

```
img_lab = cv2.cvtColor(img, cv2.COLOR_RGB2LAB)
equ = img_lab.copy()
equ[...,0] = cv2.equalizeHist(equ[...,0])
equ = np.clip(cv2.cvtColor(equ, cv2.COLOR_LAB2RGB), 0, 255)
```

到目前为止，我们只实现了直方图均衡化的全局版本。现在让我们实现它的局部（自适应）版本，它通常在避免局部图像特征的过曝/欠曝方面效果更好。

例如，使用 *全局* 算法，我们可能会因为过亮而丢失某些像素的大部分信息，因为其直方图并不局限于特定区域。

为了解决这个问题，使用了自适应直方图均衡化。在此，图像被分成称为 **tiles** 的小块（在 OpenCV 中，默认 tile 大小为 8 x 8）。

然后，像往常一样对每个块进行直方图均衡化。因此，在一个小区域内，直方图将局限于一个小区域（除非存在噪声）。

如果存在噪声，它将被放大。为了避免这种情况，应用了对比度限制。如果任何直方图 bin 超过指定的对比度限制（在 OpenCV 中默认为 **40**），则在应用直方图均衡化之前，这些像素将被裁剪并均匀分布到其他 bin 中。

均衡化后，为了消除 tile 边界处的伪影，应用了双线性插值。

让我们使用 opencv-python 中的函数 `createCLAHE()` 创建一个对比度受限自适应直方图均衡化的对象，如下所示，然后如前所述，仅均衡化 **luminosity** 通道。

```
# create a CLAHE object (Arguments are optional).
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
cl = img_lab.copy()
cl[...,0] = clahe.apply(cl[...,0])
cl = np.clip(cv2.cvtColor(cl, cv2.COLOR_LAB2RGB), 0, 255)
```

现在，绘制低对比度的输入花卉图像及其颜色通道的直方图，如下所示：

```
plot_img_hist(img, 'Original Image')
```

![](img/153f6c46a9f2922da974216665473a78_483_0.png)

![](img/153f6c46a9f2922da974216665473a78_483_1.png)

接下来，绘制通过对每个 RGB 通道分别应用直方图均衡化，然后将它们组合以获得输出 RGB 图像的输出图像，使用以下代码行：

```
plot_img_hist(img2, 'Hist. Equalized')
```

![](img/153f6c46a9f2922da974216665473a78_484_0.png)

![](img/153f6c46a9f2922da974216665473a78_484_1.png)

接下来，绘制通过对 LAB 颜色空间中图像的 luminosity 通道应用直方图均衡化，然后转换回 RGB 颜色空间的输出图像，如下所示：

```
plot_img_hist(equ, 'Hist. Equalized (LAB space)')
```

![](img/153f6c46a9f2922da974216665473a78_484_2.png)

![](img/153f6c46a9f2922da974216665473a78_484_3.png)

最后，绘制通过对 LAB 颜色空间中图像的 luminosity 通道应用直方图均衡化，然后转换回 RGB 颜色空间的输出图像：

```
plot_img_hist(cl, 'Adaptive Hist. Equalized (LAB space)')
```

![](img/153f6c46a9f2922da974216665473a78_485_0.png)

![](img/153f6c46a9f2922da974216665473a78_485_1.png)

从前面的图形可以看出，在对比度增强和保留精细局部特征方面，自适应技术做得最好。

## 指纹清洗和细节点提取

指纹是自动个人识别和验证中最古老、最流行且广泛使用的生物识别技术形式。众所周知，每个人都拥有独特且不可改变的指纹。指纹是指尖表面脊和谷的图案。由于大多数 **自动指纹识别系统** 都基于称为细节点的局部脊特征；因此，准确标记细节点并拒绝错误的细节点非常重要。然而，由于皮肤和印模条件的变化，指纹图像会退化和损坏。因此，在细节点提取之前采用了图像增强技术。自动指纹匹配中的一个关键步骤是从输入指纹图像中可靠地提取细节点。

在这个问题中，你将首先学习使用数学形态学操作对带噪声的二值指纹图像进行一些指纹增强技术。然后，你将学习如何从预处理的指纹图像中提取细节点。

## 使用形态学操作进行指纹清洗

形态学图像处理是指应用一系列与图像特征形状（即形态）相关的非线性运算。这些运算特别适用于二值图像的处理（其中像素表示为0（背景，黑色）或1（前景，白色））。

在形态学运算中，使用一个**结构元素**（一个小的模板图像）来探测输入图像/放置在输入图像的所有可能位置，然后，算法使用集合运算符将其与相应像素的邻域进行比较。形态学运算测试结构元素是否拟合在相应邻域内，或是否命中或与之相交。下图展示了本节将用于清洗/增强指纹图像的基本形态学运算，使用了`scikit-image.morphology`和`scipy.ndimage`模块的形态学函数：

## 基本形态学运算

**腐蚀** $A \ominus B = \{z | (B)_z \subseteq A\}$
收缩（前景）对象

**膨胀** $A \oplus B = \{z | (\hat{B})_z \cap A \neq \emptyset\}$
扩张（前景）对象

## 复合形态学运算

**开运算** $A \circ B = (A \ominus B) \oplus B$

**闭运算** $A \bullet B = (A \oplus B) \ominus B$

| 符号 | 描述 |
| :--- | :--- |
| $A$ | 二值图像（集合） |
| $B$ | 结构元素（SE） |

形态学开运算和闭运算可以顺序使用，以从二值图像中去除噪声（小的前景对象）。这可以作为预处理步骤用于清洗指纹图像。

在本节问题中，我们将从一个带噪声的指纹图像开始，然后使用二值形态学运算符，如开运算、闭运算和骨架化，来清洗/增强图像（读者应注意，指纹增强更为详细和复杂，涉及许多步骤，超出了本节问题的范围；在本节中，我们旨在介绍基本的指纹增强模块）如下：

让我们首先通过以下代码行导入所需的库和模块：

```
from skimage.io import imread
from skimage.color import rgb2gray
import numpy as np
import matplotlib.pylab as plt
from skimage.morphology import binary_opening, binary_closing,
    skeletonize, square
from scipy.ndimage import morphological_gradient
from skimage.filters import threshold_otsu
```

首先，使用阈值处理将灰度输入图像转换为二值图像。这里，将使用手动阈值0.5对图像（像素值在[0, 1]范围内）进行二值化，但您也可以使用像Otsu这样的最优阈值算法来自动获取阈值。

对带噪声的二值指纹输入图像依次进行形态学闭运算和开运算，可以去除图像中的小前景对象（噪声）。

使用骨架化和形态学梯度进一步增强图像，使用以下代码片段：

```
im = rgb2gray(imread('images/lmg_04_09.jpg'))
im[im <= 0.5] = 0 # binarize
im[im > 0.5] = 1
im_o = binary_opening(im, square(2))
im_c = binary_closing(im, square(2))

im_oc = binary_closing(binary_opening(im, square(2)), square(3))
im_s = skeletonize(im_oc)
im_g = morphological_gradient(im_oc.astype(np.uint8), size=(2, 2))
```

绘制二值输入噪声图像以及通过对输入应用单个或一系列形态学运算获得的所有清洗/增强输出图像，如下所示：

```
plt.figure(figsize=(20,12))
plt.gray()
plt.subplot(231), plot_image(im, 'original')
plt.subplot(232), plot_image(im_o, 'opening')
plt.subplot(233), plot_image(im_c, 'closing')
plt.subplot(234), plot_image(im_oc, 'opening + closing')
plt.subplot(235), plot_image(im_s, 'skeletonizing')
plt.subplot(236), plot_image(im_g, 'morphological gradient')
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_490_0.png)

![](img/153f6c46a9f2922da974216665473a78_490_1.png)

![](img/153f6c46a9f2922da974216665473a78_490_2.png)

![](img/153f6c46a9f2922da974216665473a78_490_3.png)

![](img/153f6c46a9f2922da974216665473a78_490_4.png)

![](img/153f6c46a9f2922da974216665473a78_490_5.png)

## 从增强后的指纹中提取特征（细节点）

由于其独特性、紧凑性以及与人类指纹专家所用特征的兼容性，基于细节点的表示已成为最广泛采用的指纹表示方案。指纹的唯一性完全由局部脊线特征及其关系决定。指纹中的脊线和谷线交替出现，以恒定的局部方向流动。

两个最突出的局部脊线特征如下：

- 脊线端点
- 脊线分叉点

**脊线端点**定义为脊线突然终止的点。**脊线分叉点**定义为脊线分叉或发散成支脊线的点。这些特征统称为细节点。细节点模板的泄露被认为不太严重，因为从细节点重建灰度图像并非易事。

大多数指纹提取和匹配技术将特征集限制为两种类型的细节点，即脊线端点和脊线分叉点。一个高质量的指纹通常包含大约40-100个细节点。脊线端点和脊线分叉点这两种类型的细节点各有三个属性，即（x, y）坐标和**局部脊线方向**（θ）。给定指纹的细节点表示，将指纹与数据库进行匹配就简化为点匹配问题。**匹配问题**可以定义为在查询指纹和参考指纹特征集之间寻找匹配程度。

在本节中，您将学习如何从正确增强的指纹图像中提取脊线端点和分叉点特征（即细节点）。请注意，在本节中，指纹脊线将表示为黑色线条，与前一节中的白色线条相反。

让我们首先导入所需的库和模块。在本节中，您将学习如何使用PIL库函数在图像上绘图。

让我们实现一个函数`minutiae_at()`，它接受二值指纹图像的像素和图像内的一个坐标（i, j），并检查该位置的像素是脊线端点还是分叉点，如下所示：

```
from PIL import Image, ImageDraw
cells = [(-1, -1), (-1, 0), (-1, 1), (0, 1), (1, 1), (1, 0), (1, -1), (0, -1), (-1, -1)]

def minutiae_at(pixels, i, j):
    values = [pixels[i + k][j + l] for k, l in cells]
    crossings = 0
    for k in range(0, 8):
        crossings += abs(values[k] - values[k + 1])
    crossings /= 2
    if pixels[i][j] == 1:
        if crossings == 1:
            return "ending"
        if crossings == 3:
            return "bifurcation"
    return "none"
```

接下来，定义以下函数以从增强后的指纹输入图像中提取所有细节点。它使用前面定义的函数来确定脊线端点/分叉点像素，并分别用红色和绿色着色。

细节点以适当的颜色绘制在输入图像上。

请注意，该函数期望脊线为白色，因此输入图像需要先反转，然后进行二值化（使用阈值处理；使用阈值10，假设原始图像中的像素值在[0, 255]范围内）如下：

```
def calculate_minutiaes(im):
    pixels = 255 - np.array(im).T
    pixels = 1.0*(pixels > 10)
    (x, y) = im.size
    result = im.convert("RGB")
    draw = ImageDraw.Draw(result)
    colors = {"ending" : (150, 0, 0), "bifurcation" : (0, 150, 0)}
    ellipse_size = 2
    for i in range(1, x - 1):
        for j in range(1, y - 1):
            minutiae = minutiae_at(pixels, i, j)
            if minutiae != "none":
                draw.ellipse([(i - ellipse_size, j - ellipse_size), (i + ellipse_size, j + ellipse_size)], outline = colors[minutiae])
    del draw
    return result
```

绘制输入图像和提取了细节点的输出图像，如下所示：

```
im = Image.open('images/Img_04_10.jpg').convert("L") # convert to grayscale
out = calculate_minutiaes(im)
plt.figure(figsize=(15,12))
plt.gray()
plt.subplot(121), plot_image(im, 'input thinned')
plt.subplot(122), plot_image(out, 'with minutiaes extracted')
plt.show()
```

## 输入图像细化

## 提取细节特征

![](img/153f6c46a9f2922da974216665473a78_495_0.png)

![](img/153f6c46a9f2922da974216665473a78_495_1.png)

## 使用LoG/过零点、Canny与整体嵌套网络进行边缘检测

边缘是两个具有相对明显灰度特性区域之间的边界。边缘是亮度函数发生突变的像素点。边缘检测器是一组非常重要的局部图像预处理方法，用于定位强度函数的（剧烈）变化。

通常，位于边缘上的点是通过检测以下特征来检测的：

-   一阶导数的局部极大值或极小值
-   二阶导数的过零点

最优的边缘检测算法应满足以下标准：

-   **良好** 最小化假阳性（即虚假边缘）和假阴性（即遗漏真实边缘）的概率。
-   **良好** 检测到的边缘必须尽可能接近真实边缘。
-   **单一** 最小化真实边缘周围的局部极大值数量

在本问题中，首先，你将学习如何使用二阶导数（LoG）的过零点来检测图像中的边缘。接下来，你将学习如何使用深度学习模型进行边缘检测，然后将其与Canny边缘检测器进行比较。

## 计算图像导数

让我们首先尝试理解如何计算图像导数（梯度），以及边缘对图像导数的影响（以便我们可以使用图像导数进行边缘检测）。下图展示了如何使用特定的核/掩模通过卷积运算简单地近似计算图像导数（例如，即方向上的一阶偏导数）：

![](img/153f6c46a9f2922da974216665473a78_498_0.png)

让我们使用上述近似方法来计算一个具有垂直边缘的简单二值图像的导数，并注意其对导数的影响（以便你理解为什么导数用于边缘检测），如下所示：

首先，使用以下代码行导入所需的模块/函数并读取二值黑白图像：

```
from scipy.signal import convolve
from skimage.io import imread
from skimage.color import rgb2gray
```

```
img = rgb2gray(imread('images/img_04_38.png'))
h, w = img.shape
```

构建用于计算一阶（∂f/∂x）和二阶（∂2f /∂x2）导数的核，使用空间卷积，如下所示：

```
kd1 = [[1, -1]]
kd2 = [[1, -2, 1]]
imgd1 = convolve(img, kd1, mode='same')
imgd2 = convolve(img, kd2, mode='same')
```

最后，使用以下代码片段绘制输入图像及其计算出的导数；此外，该图仅显示图像数组的第一行（以便更好地观察边缘像素周围发生的情况）：

```
plt.figure(figsize=(20,10))
plt.gray()
plt.subplot(231), plt.imshow(img), plt.title('image', size=15)
plt.subplot(232), plt.imshow(imgd1), plt.title('1st derivative', size=15)
plt.subplot(233), plt.imshow(imgd2), plt.title('2nd derivative', size=15)
plt.subplot(234), plt.plot(range(w), img[0,:]), plt.title('image function', size=15)
plt.subplot(235), plt.plot(range(w), imgd1[0,:]), plt.title('1st derivative function', size=15)
plt.subplot(236), plt.plot(range(w), imgd2[0,:]), plt.title('2nd derivative function', size=15)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_500_0.png)

![](img/153f6c46a9f2922da974216665473a78_500_1.png)

![](img/153f6c46a9f2922da974216665473a78_500_2.png)

![](img/153f6c46a9f2922da974216665473a78_500_3.png)

![](img/153f6c46a9f2922da974216665473a78_500_4.png)

![](img/153f6c46a9f2922da974216665473a78_500_5.png)

从上图可以看出，在边缘像素周围：

原始图像中的像素强度急剧增加。

导数在该像素处达到最大值。

导数在该像素处有一个过零点。

## 使用LoG/过零点

在本节中，我们将利用导数的过零点特性来寻找图像中的边缘。正如我们在上一节所看到的，在边缘像素处，导数达到最大值（或最小值）。这意味着导数在该点必须为零。然而，我们可能并不总能找到导数为零的离散像素——因此需要寻找过零点（以近似找到梯度幅值极大值/极小值对应的位置）。

然而，这种方法对噪声更敏感（因为它进行了两次微分）。为了应对这一点，我们需要首先平滑图像并去除噪声。因此，可以使用以下两种利用二阶导数来识别边缘存在的方法：

先平滑，然后应用梯度

结合平滑和梯度运算（由于导数的卷积定理，这是可能的，如下图所示）

导数使用拉普拉斯（∇2）算子计算，高斯用于平滑图像。这两者通常组合成一个称为**高斯拉普拉斯**的单一算子。

从而，需要少一次卷积运算。下图描述了LoG算子：

![](img/153f6c46a9f2922da974216665473a78_502_0.png)

![](img/153f6c46a9f2922da974216665473a78_502_1.png)

参数σ是高斯核的尺度/宽度/展布，控制平滑的程度。在图像进行LoG变换后，紧接着进行过零点的连续计算，即可输出图像中的边缘。这通常被称为**Marr-Hildteth (LoG)**，描述如下：

## Marr-Hildteth (LOG) 算法

计算LoG

从每一行和每一列寻找过零点

寻找过零点的斜率

对斜率应用阈值并标记边缘

使用该算法检测到的边缘的明显结构取决于高斯尺度参数σ，如下所示：

**较大** 检测到较大尺度的边缘（减少噪声，但恶化定位，即增加边缘位置的不确定性）

**较小** 检测到更精细的特征

这种方法对角点处理不佳。

LoG的过零点提供了更好的定位，尤其是在边缘不是很尖锐的情况下。

存在噪声抑制与定位之间的权衡。

让我们开始实现，如下所示：

首先使用以下代码块导入所有必需的库：

```
import numpy as np
from scipy import ndimage
from skimage.io import imread
import matplotlib.pyplot as plt
from skimage.color import rgb2gray
```

我们将使用以下老虎图像作为输入，并使用LoG/过零点在其中寻找边缘，如下所示：

![](img/153f6c46a9f2922da974216665473a78_505_0.png)

定义以下函数，该函数给定一个（正值）像素，返回其8邻域中是否存在负值像素，如果存在（意味着存在过零点和边缘），则计算/返回相应边缘的斜率，如下所示：

```
def any_neighbor_neg(img, i, j):
    for k in range(-1,2):
        for l in range(-1,2):
```

```
if im[i+k, j+k] < o:
    return True, img[i, j] - img[i+k, j+k]
return False, None
```

定义以下函数 zero_crossing()，它从一个黑色输出图像开始，对于每个像素，如果满足以下所有条件，则将像素颜色更改为白色（即边缘像素）：

该像素是正像素。

其8邻域中至少有一个负像素。

边缘的斜率（在存在负像素的情况下）高于给定阈值（这仅检测强边缘）。

```
def zero_crossing(img, th):
    out_img = np.zeros(img.shape)
    for i in range(1,img.shape[0]-1):
        for j in range(1,img.shape[1]-1):
            found, slope = any_neighbor_neg(img, i, j)
            if img[i,j] > o and found and slope > th:
                out_img[i,j] = 255
    return out_img
```

最后，读取输入图像并将其转换为灰度图。使用scipy.ndimage模块的gaussian_lapace()函数，应用不同σ值的LoG算子。

使用不同的σ值和对应的阈值，在生成的图像中计算过零点。

请注意，随着σ值的增大，所使用的阈值会减小。

按如下方式绘制每个尺度上找到的边缘：

```python
img = rgb2gray(imread('images/Img_04_18.jpg'))
```

```python
#img = misc.imread('../new images/tagore.png')[...,3]
print(np.max(img))
fig = plt.figure(figsize=(10,16))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.gray() # 以灰度图显示滤波结果
for sigma, thres in zip(range(3,10,2), [1e-3, 1e-4, 1e-5, 1e-6]):
    plt.subplot(3,2,sigma//2)
    result = ndimage.gaussian_laplace(img, sigma=sigma)
    result = zero_crossing(result, thres)
    plt.imshow(result)
    plt.axis('off')
    plt.title('LoG with zero-crossing, sigma=' + str(sigma), size=20)
plt.tight_layout()
plt.show()
```

1.0

LoG with zero-crossing, sigma=3

![](img/153f6c46a9f2922da974216665473a78_508_0.png)

LoG with zero-crossing, sigma=5

![](img/153f6c46a9f2922da974216665473a78_508_1.png)

LoG with zero-crossing, sigma=7

![](img/153f6c46a9f2922da974216665473a78_508_2.png)

LoG with zero-crossing, sigma=9

![](img/153f6c46a9f2922da974216665473a78_508_3.png)

## 使用Canny和整体嵌套（基于深度学习模型）边缘检测

在本节中，你将学习一种基于深度学习的前沿边缘检测技术，名为整体嵌套边缘检测。我们还将把结果与另一种流行的基于梯度的边缘检测算法——**Canny边缘检测**进行比较。让我们首先了解这两种不同的方法。

## Canny边缘检测

它是一种多阶段算法，依赖于寻找图像导数的极值；我们将在此使用OpenCV-Python的实现。它经历以下每个阶段：

噪声抑制：作为一种基于梯度的边缘检测技术，它容易受到图像中噪声的影响。因此，第一步是使用高斯滤波器（例如，5 x 5的核）去除图像中的噪声。

图像强度梯度计算：然后使用Sobel核（通过卷积）在水平和垂直方向上对平滑后的图像进行滤波，以获得水平方向∂I/∂x和垂直方向∂I/∂y的一阶导数。

Sobel垂直和水平核如下所示；它只是导数算子的一种变体：

![](img/153f6c46a9f2922da974216665473a78_510_0.png)

根据这两个图像，每个像素的边缘梯度和方向计算如下：

**边缘梯度** = (G) = +

**角度** θ =

梯度方向始终垂直于边缘。它被四舍五入到四个角度之一，代表水平、垂直和两个**对角线**方向。

**非极大值抑制** 在计算梯度幅值和方向后，对图像进行完整扫描，以移除任何可能不构成边缘的不需要的像素。为此，在每个像素处，检查该像素在其梯度方向的邻域内是否为局部最大值。得到的结果是一幅具有细边缘的二值图像。

**滞后阈值** 这个阶段决定在前一步找到的所有边缘中，哪些是真正的边缘，哪些不是。为此，使用两个阈值，**minVal** 和 **maxVal**。任何强度梯度大于 **maxVal** 的边缘都是确定的边缘。任何低于 **minVal** 的边缘都是确定的非边缘，因此被丢弃。介于这两个阈值之间的边缘根据其连通性被分类为边缘或非边缘。如果它们连接到确定的边缘像素，则被视为边缘的一部分。否则，它们也会被丢弃。

## 整体嵌套边缘检测

**整体嵌套边缘检测** 是一种新的边缘检测算法，它解决了这个长期存在的视觉问题中的两个重要方面：

- 整体图像训练和预测
- 多尺度和多层次特征学习

它使用一个利用全卷积神经网络和深度监督网络的深度学习模型执行图像到图像的预测。

HED自动学习丰富的层次表示（由对侧响应的深度监督引导），这对于解决边缘和物体边界检测中的挑战性歧义非常重要。

它比一些最近的基于CNN的边缘检测算法快几个数量级。

在介绍了HED（和Canny）的所有背景知识后，让我们通过导入opencv-python来开始实现，如下所示：

```python
import cv2
import numpy as np
import matplotlib.pylab as plt
```

首先，你需要从 [http://vcl.ucsd.edu/ed/hed_pretrained_bsds.caffemodel](http://vcl.ucsd.edu/ed/hed_pretrained_bsds.caffemodel) 下载预训练模型，并从相应位置下载prototxt文件（指定HED模型的模型定义）。将它们保存在models文件夹内。

你可以使用这个在线工具可视化网络（即prototxt文件），网络图如下图所示：

![](img/153f6c46a9f2922da974216665473a78_514_0.png)

从上图可以看出，紫色方框代表网络可能的输出（带有检测到的边缘）。有六个这样的输出层，即，..., **sigmoid-dsn5**，最后一层是sigmoid-fuse。

加载输入图像并获取其尺寸，如下所示：

```python
image = cv2.imread('images/Img_04_18.jpg')
(h, w) = image.shape[:2]
```

将图像转换为灰度图，使用高斯模糊进行模糊处理，并使用Canny边缘检测获取边缘，滞后阈值设置为80和150（输入像素值范围在

```python
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
blurred = cv2.GaussianBlur(gray, (5, 5), 0)
canny = cv2.Canny(blurred, 80, 150)
```

HED模型是在仅与当前版本的Caffe框架进行比较时训练的。接收两个输入blob并裁剪第一个以匹配第二个空间尺寸的裁剪层过去是从中心裁剪的。如今，Caffe的层是从左上角进行裁剪的。因此，使用最新版本的Caffe或OpenCV，你将得到带有填充边界的偏移结果。

接下来，我们将用中心裁剪层替换OpenCV的左上角裁剪层。创建一个包含 `getMemoryShapes()` 和 `forward()` 方法的类。

`init()` 方法初始化裁剪的起始和结束（x, y）坐标。

在 `getMemoryShapes()` 方法中，裁剪层将接收两个输入；我们需要裁剪第一个输入blob以匹配第二个的形状，并保持批量大小和通道数不变，计算起始和结束裁剪坐标，并返回体积的形状（我们将在前向传播期间执行实际裁剪）。在 `forward()` 方法中，使用派生的（x, y）坐标执行裁剪。

我们的层接收两个输入。我们需要裁剪第一个输入blob以匹配第二个的形状，使用以下代码行（保持批量大小和通道数不变）；这就是 `getMemoryShapes()` 方法所做的：

```python
#
https://docs.opencv.org/master/dc/db1/tutorial_dnn_custom_layers.html
class CropLayer(object):
    def __init__(self, params, blobs):
        self.xstart = 0
        self.xend = 0
        self.ystart = 0
        self.yend = 0
    def getMemoryShapes(self, inputs):
        inputShape, targetShape = inputs[0], inputs[1]
        batchSize, numChannels = inputShape[0], inputShape[1]
        height, width = targetShape[2], targetShape[3]
        self.ystart = (inputShape[2] - targetShape[2]) // 2
        self.xstart = (inputShape[3] - targetShape[3]) // 2
        self.yend = self.ystart + height
        self.xend = self.xstart + width
        return [[batchSize, numChannels, height, width]]
    def forward(self, inputs):
        return [inputs[0][:,self.ystart:self.yend,self.xstart:self.xend]]
```

接下来，读取你刚刚下载的预训练模型和prototxt文件，如下所示：

```python
prototxt_path = "models/deploy.prototxt"
model_path = "models/hed_pretrained_bsds.caffemodel"
net = cv2.dnn.readNetFromCaffe(prototxt_path, model_path)
```

使用 `dnn_registerLayer()` 将我们的新层注册到模型中，如下所示：

```python
cv2.dnn_registerLayer('Crop', CropLayer)
```

使用 `blobFromImage()` 为整体嵌套边缘检测器从输入图像构建一个blob，如下所示：

```python
blob = cv2.dnn.blobFromImage(image, scalefactor=1.0, size=(w, h),
mean=(104.00698793, 116.66876762, 122.67891434),
swapRB=False, crop=False)
```

将blob设置为网络的输入，并运行前向传播以计算边缘作为输出，如下所示：

```python
net.setInput(blob)
hed = net.forward()
hed = cv2.resize(outs[i][0][0,:,:], (w, h))
hed = (255 * hed).astype("uint8")
```

展示使用 Canny 和整体嵌套边缘检测（Holistically-nested edge detection）获得的输出边缘检测结果，如下所示：

```python
plt.figure(figsize=(20, 8))
plt.gray()
plt.subplots_adjust(0,0,1,0.975,0.05,0.05)
plt.subplot(131), plt.imshow(cv2.cvtColor(image,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('input', size=20)

plt.subplot(132), plt.imshow(canny), plt.axis('off'), plt.title('canny',
size=20)
plt.subplot(133), plt.imshow(hed), plt.axis('off'), plt.title('holistically-
nested',size=20)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_518_0.png)

![](img/153f6c46a9f2922da974216665473a78_518_1.png)

![](img/153f6c46a9f2922da974216665473a78_518_2.png)

## 总结

在本章中，我们专注于解决相当多的图像增强问题。至此，你应该能够将不同类型的空间域滤波器（例如，锐化、自适应直方图均衡化、形态学滤波器等）应用于图像，计算图像导数，检测图像中的边缘，以及使用不同的算法（例如 opencv-python 等不同的 Python 库）对含噪图像进行去噪。在下一章中，我们将继续讨论解决更多图像增强问题，例如使用霍夫变换检测图像中的形状、使用金字塔进行图像融合以及图像超分辨率。

## 问题

使用 PIL.Image 类的单个方法，用 **min** 滤波器对含噪图像进行平滑处理。使用 PSNR 比较每种滤波器的输出质量。

如果一个滤波器对平移后的输入图像（在水平和垂直方向上）的滤波输出，与对原始输入图像应用相同平移后的滤波输出相同，则该滤波器被称为 *平移不变* 滤波器（这可以如下图所示正式定义）：

![](img/153f6c46a9f2922da974216665473a78_520_0.png)

*平均*、*中值*、*最小值*、*最大值* 滤波器中，哪些是 *平移不变* 的？编写一个程序，用给定的输入图像来展示这一点。

你将使用哪些滤波器从给定的输入图像中获得以下输出图像（以增大文本尺寸）？编写代码实现这些滤波器。

![](img/153f6c46a9f2922da974216665473a78_521_0.png)

比较 LaplacianSharpeningImageFilter 与 *它们有何不同*？通过在图像上应用这些滤波器来演示。

绘制二维高斯核及其在空间域和频率域中的导数，即二维和三维。绘图应如下图所示：

![](img/153f6c46a9f2922da974216665473a78_522_0.png)

![](img/153f6c46a9f2922da974216665473a78_522_1.png)

![](img/153f6c46a9f2922da974216665473a78_522_2.png)

![](img/153f6c46a9f2922da974216665473a78_522_3.png)

LoG 算子可以使用由两个高斯函数之差定义的算子来近似——实现 DoG 算子并使用过零点算法来获取图像中的边缘。*你能证明 Log(σ) 的最佳近似是 - 并获得如下图所示的一维图形吗？*

![](img/153f6c46a9f2922da974216665473a78_523_0.png)

高斯金字塔和拉普拉斯金字塔可以使用 scikitimage.transform.pyramid 模块的 pyramid_gaussian() 和 pyramid_laplacian() 函数从输入图像计算得出。使用这些函数直接计算图像金字塔。它们能直接用于融合两个图像吗？

在 HED 预训练网络模型上对老虎输入图像运行前向传播，并从以下所有层提取输出（检测到边缘）：*sigmoid-fuse*，并进行可视化。你的输出应如下图所示：

![](img/153f6c46a9f2922da974216665473a78_524_0.png)

比较 SimpleITK 中的曲率驱动和各向异性扩散滤波器在运行时间和获得的输出图像质量方面的表现（例如，测量...

比较对 Lena 彩色图像应用对比度拉伸和直方图均衡化变换后获得的结果（使用 skimage.exposure 模块中的适当函数）。绘制颜色通道的直方图，并计算输出图像的 PSNR 值（使用 skimage.metrics 模块中的相应函数）。你应该获得如下图所示的图形：

![](img/153f6c46a9f2922da974216665473a78_525_0.png)

![](img/153f6c46a9f2922da974216665473a78_525_1.png)

![](img/153f6c46a9f2922da974216665473a78_525_2.png)

![](img/153f6c46a9f2922da974216665473a78_525_3.png)

## 关键术语

高斯、LoG、Canny、形态学、反锐化掩模、曲率、扩散、直方图均衡化、整体嵌套边缘检测

### 参考文献

https://simpleitk.readthedocs.io/en/v1.2.4/Documentation/docs/source/filters.html

http://image.diku.dk/imagecanon/material/PeronaMalik1990.pdf

https://scikit-image.org/docs/dev/api/skimage.exposure.html

https://arxiv.org/pdf/1504.06375.pdf

https://github.com/s9xie/hed

https://github.com/rtshadow/biometrics

# 第 6 章

# 更多图像增强

## 引言

本章是上一章的延续；我们将探索并学习如何解决更多图像增强问题。我们将学习使用霍夫变换检测图像中的形状、从立体图像计算深度图、为 HDR 图像实现色调映射，以及执行分布式图像处理。我们还将学习如何使用预训练的深度神经网络模型来解决诸如增强低光照图像、去雾化有雾图像以及创建高质量超分辨率图像等问题。实现将使用来自流行 Python 库（如 opencv-python）以及深度学习库（如 TensorFlow、Keras 和 PyTorch）的函数。

### 结构

本章组织如下：

- 目标
- 问题
- 使用霍夫变换和颜色进行目标检测
- 使用圆形霍夫变换统计图像中的圆形对象
- 使用渐进概率霍夫变换检测直线
- 使用广义霍夫变换检测任意形状的对象
- 在 HSV 颜色空间中检测带颜色的对象
- 使用 opencv-python 创建目标显著性图、深度图和色调图（HDR）
- 创建目标显著性图
- 从立体图像创建深度图
- 色调映射和 **高动态范围** 成像
- 金字塔融合
- 使用深度学习模型的图像 **超分辨率**
- 使用 CNN 进行低光照图像增强
- 使用深度神经网络进行真实图像去雾
- 使用 dask 进行分布式图像处理
- 总结
- 问题
- 关键术语
- 参考文献

## 问题

## 使用霍夫变换和颜色进行目标检测

霍夫变换是一种特征提取技术，旨在使用在参数空间中进行的投票过程来寻找特定形状对象的实例。在其最简单的形式中，经典霍夫变换可用于检测图像中的直线，如下所示：

我们可以使用极坐标参数（$\rho$, $\theta$）表示一条直线，其中 $\rho$ 是线段的长度，$\theta$ 是直线与 x 轴之间的角度。

为了探索（$\rho$, $\theta$）参数空间，它首先在 $\rho$, $\theta$ 上创建一个二维直方图。

然后，对于每个 $\rho$ 和 $\theta$ 的值，它计算输入图像中接近对应直线的非零像素数量，并相应地增加位置（$\rho$, $\theta$）处的数组值。

因此，每个非零像素可以被视为对潜在直线候选者进行投票。

最可能的直线对应于获得最高票数的参数值，即二维直方图中的局部最大值。

类似的投票方法可用于在圆的参数空间（例如包含 $\rho$, $\theta$ 和半径 $r$ 的三维参数空间）中寻找最大值。

该方法可以扩展到检测椭圆（和其他曲线），最终可以推广到任何任意形状。

曲线的参数越多，使用霍夫变换检测该曲线在空间和计算上就越昂贵。

在本问题中，你将学习如何使用不同类型的霍夫变换来检测图像中不同形状的对象。你还将看到如何利用对象的颜色来检测对象。

## 使用圆霍夫变换统计图像中的圆形物体

在本节中，你将学习如何使用圆霍夫变换来统计图像中的圆形物体。我们将使用一张患有*溶血性贫血*患者的病理血样电子显微镜图像作为输入图像。你将学习如何使用`scikit-image.transform`模块中的实现，通过圆霍夫变换来统计图像中的血细胞数量，具体步骤如下：

首先，使用以下代码块导入所有需要的库函数：

```python
import numpy as np
import matplotlib.pyplot as plt
from skimage.io import imread
from skimage.color import rgb2gray
from skimage.transform import hough_circle, hough_circle_peaks
from skimage.feature import canny
from skimage.draw import circle_perimeter
from skimage.util import img_as_ubyte
from sklearn.neighbors import KDTree
```

加载输入图像，并使用Canny边缘检测器检测边缘，代码如下：

```python
orig = imread('pathology_hemolyticanaemia.jpg')
h, w = orig.shape[:2]
image = rgb2gray(orig)
edges = canny(image, sigma=1, low_threshold=0.15, high_threshold=0.45)
```

对之前获得的边缘图像应用`hough_circle()`函数，以搜索半径值在10到20像素之间、采用多数投票的圆。

选择最显著的圆，因为我们希望尽可能多地检测到峰值以进行计数；让我们将`total_num_peaks`参数设置为一个较高的值（例如，这将返回400个最显著的圆）。

为避免重复检测同一个细胞，让我们确保两个相邻检测峰值之间存在最小间隔（例如，在水平和垂直方向上均为10像素），使用`min_xdistance`和`min_ydistance`参数，代码如下：

```python
hough_radii = np.arange(10, 20, 1)
hough_res = hough_circle(edges, hough_radii)

accums, cx, cy, radii = hough_circle_peaks(hough_res, hough_radii,
                                          min_xdistance=10,
                                          min_ydistance=10,
                                          #num_peaks=5,
                                          total_num_peaks=400)
```

使用`circle_perimeter()`函数在图像上绘制检测到的圆（峰值）。

遍历圆霍夫变换的参数空间。

为保证最小间隔（例如，任意两个相邻圆之间的距离），使用**KDTree**数据结构（用于更快检索）查询在半径（例如）内找到的所有细胞。如果其中一些细胞之前已被找到，则简单地丢弃它们（每个细胞只计数一次），代码如下：

```python
cells = []
image = orig.copy()
for center_y, center_x, radius in zip(cy, cx, radii):
    circy, circx = circle_perimeter(center_y, center_x, radius,
                                    shape=image.shape)
    if len(cells) > 1:
        tree = KDTree(np.array(cells), leaf_size=2)
        count = tree.query_radius(np.array([[center_y, center_x]]), r=10,
                                  count_only=True)
        if count[0] > 0: continue
    cells.append([center_y, center_x])
    for j in range(-3, 4):
        image[np.minimum(circy+j, h-1), np.minimum(circx+j, w-1)] = (255, 0, 0)
```

最后，使用以下代码片段绘制原始输入图像、使用Canny检测到的边缘以及使用霍夫变换找到的圆，并将找到的唯一细胞圆数量作为图的标题：

```python
print(len(cells))
```

```python
plt.figure(figsize=(20, 8))
plt.gray()
plt.subplots_adjust(0, 0, 1, 0.975, 0.05, 0.05)
plt.subplot(131), plt.imshow(orig), plt.axis('off'), plt.title('original', size=20)
plt.subplot(132), plt.imshow(edges), plt.axis('off'), plt.title('edges with canny', size=20)
plt.subplot(133), plt.imshow(image), plt.axis('off'), plt.title('cells detected', size=20)
```

```python
plt.suptitle('Counting blood-cells with Circle Hough transform, number of cells={}'.format(len(cells)), size=30)
plt.show()
```

400

![](img/153f6c46a9f2922da974216665473a78_538_0.png)

## 使用渐进式概率霍夫变换检测直线

如前所述，**霍夫变换**是一种流行的几何基元提取方法，该变换的主要方面包括参数化、累加器设计、投票模式和峰值检测。概率（或蒙特卡洛）类霍夫变换算法是近期的发展，其目标是在保持误检率和漏检率几乎达到标准霍夫变换所实现水平的同时，最小化投票中使用的点比例，因为通常只需使用输入点的一小部分p进行投票过程，就可能获得与标准霍夫变换相同的结果。

**渐进式概率霍夫变换**是一种自适应概率霍夫变换的新形式，其尝试通过利用可靠检测直线（或一般几何特征）所需投票比例与支持点数量之间的差异，来最小化检测直线（或一般几何特征）所需的计算量。直观上很明显，对于具有强支持的直线（长直线），只需其支持点的一小部分进行投票，相应的累加器箱就会达到一个非偶然的计数。对于较短的直线，则需要更高比例的支持点进行投票。

PPHT反映了算法固有的直线检测过程的渐进性质，它首先找到最长（最显著）的直线，然后继续处理最短的直线。用于投票的点比例无需像概率霍夫变换那样临时指定或使用先验知识，它是输入数据固有复杂性的函数。该算法非常适合具有固定可用处理时间的实时应用，因为投票和直线检测是交错进行的。最显著的特征很可能首先被检测到。实验表明，在许多情况下，PPHT比标准霍夫变换具有优势。

PPHT算法进行如下：

-   重复地，选择一个新的随机点进行投票。
-   投票后，测试以下假设：该计数是否可能由随机噪声引起？
-   该测试需要对每个箱更新进行一次与阈值的比较。当然，阈值会随着投票数量的变化而变化。
-   当检测到一条直线时，支持点会撤回它们的投票。
-   支持该直线的剩余点从尚未投票的点集中移除，然后继续进行另一次随机选择。

PPHT算法具有以下吸引人的特性：

-   一旦累加器的内容允许做出决策，就会检测到一个特征。
-   它是一种随时算法。它可以被中断，仍然输出有用的结果，特别是在允许时间内可以检测到的显著特征。
-   该算法不需要停止规则。当所有点都已投票或已被分配给某个特征时，计算停止。
-   这并不意味着已经执行了完整的霍夫变换。根据数据，可能只有一小部分点进行了投票；其余的点作为已检测特征的支持证据被移除。
-   如果给出了约束条件，例如最小直线长度的形式，则可以在选择投票点之前测试停止规则。

在本节中，你将学习如何使用变换模块的PPHT实现，即函数来检测图像中的直线，具体步骤如下：

首先，使用以下代码导入所需的库和函数：

```python
from skimage.color import rgb2gray
from skimage.transform import probabilistic_hough_line
```

读取UMBC ITE建筑的输入图像并将其转换为灰度图。

使用以下参数值调用`probabilistic_hough_line()`函数：

-   由`line_length`参数指定的检测直线的最小接受长度（增加该参数以提取长直线）。
-   由`line_gap`参数指定的形成直线的像素之间的最大间隔（同样，增加该参数以更积极地合并断开的直线），使用以下代码：

```python
image = rgb2gray(imread('images/Img_04_20.jpg')) # the image have pixel values in the range [0,1]
edges = canny(image, 2, 30/255, 80/255)
lines = probabilistic_hough_line(edges, threshold=20, line_length=20, line_gap=5)
```

最后，使用以下代码片段绘制输入图像、边缘图像和输出图像（使用PPHT检测到的直线）：

```python
fig, axes = plt.subplots(1, 3, figsize=(30, 20), sharex=True, sharey=True)
```

ax = axes.ravel()
plt.gray()
ax[0].imshow(image, cmap=plt.cm.gray)
ax[0].set_title('输入图像', size=25)
ax[1].imshow(edges, cmap=plt.cm.gray)
ax[1].set_title('Canny 边缘', size=25)
ax[2].imshow(edges * o)
for line in lines:
    po, p1 = line
    ax[2].plot((po[0], p1[0]), (po[1], p1[1]), linewidth=5)
ax[2].set_xlim((o, image.shape[1]))
ax[2].set_ylim((image.shape[0], o))
ax[2].set_title('概率霍夫变换', size=25)
for a in ax:
    a.set_axis_off()
plt.axis('off')
plt.tight_layout

![](img/153f6c46a9f2922da974216665473a78_543_0.png)

![](img/153f6c46a9f2922da974216665473a78_543_1.png)

![](img/153f6c46a9f2922da974216665473a78_543_2.png)

## 使用广义霍夫变换检测任意形状的物体

**广义霍夫变换**是指利用模板匹配原理对霍夫变换进行的改进；这种改进使得霍夫变换能够用于检测用其模型描述的任意物体。广义霍夫变换的原始实现使用边缘信息来定义从边缘点方向到形状参考点的映射。参考点可以被视为其局部坐标系的原点。广义霍夫变换衡量一个参考点作为形状局部坐标系原点的合适程度。

本节将展示如何利用任意非解析形状的边界来构建图像空间与霍夫变换空间之间的映射。这种映射可用于在图像中检测该特定形状的实例。此外，形状的变化，如旋转、缩放或图形-背景反转，都对应于该映射的直接变换。然而，最显著的特性是，这些映射可以组合起来，从简单和组成部分形状的映射构建复杂形状的映射。这使得广义霍夫变换成为一种通用变换，可用于查找任意复杂的形状。

在本节中，你将学习如何使用 OpenCV-Python 的 `createGeneralizedHoughBallard()` 函数来检测任意形状（作为模板图像提供），步骤如下：

首先，使用以下代码导入所需的包和函数：

```
from matplotlib.pylab import imshow, title, show
from skimage.filters import threshold_otsu
import cv2
print(cv2.__version__)
# 4.2.0
import numpy as np
import matplotlib.pylab as plt
```

读取输入图像和模板图像，将它们转换为灰度图，并使用 Canny 进行边缘检测，如下所示：

```
orig = cv2.imread('images/Img_04_25.png')
img = cv2.cvtColor(orig, cv2.COLOR_BGR2GRAY)
templ = cv2.imread('images/Img_04_26.png', 0)
edges = cv2.Canny(img, 130, 150)
```

现在，使用 cv2 中的 `createGeneralizedHoughBallard()` 函数在源图像中检测模板形状，并使用以下代码片段检索图像中形状的位置以及相应的投票数：

```
alg = cv2.createGeneralizedHoughBallard()
alg.setTemplate(templ)
[positions, votes] = alg.detect(edges)
```

在包含形状的检测区域周围绘制边界框。请注意，在图像中找到的可能位置（形状可能存在的地方）的坐标代表形状的中心坐标，如下所示：

```
clone = orig.copy() #np.dstack([edges, edges, edges])
for i in range(len(positions[0])):

pos, scale, angle = positions[0][i][:2], positions[0][i][2], positions[0][i][3]
print(pos, scale, angle)
# 需要在此处编写代码，如果角度不为零且缩放比例不为1，则旋转边界矩形
cv2.rectangle(clone, (int(pos[0]) - templ.shape[1]//2, int(pos[1]) - templ.shape[0]//2),
(int(pos[0] + templ.shape[1]//2), int(pos[1] + templ.shape[0]//2)),
(0,0,255), 2)

# [61. 83.] 1.0 0.0
# [60. 84.] 1.0 0.0
```

最后，绘制输入图像和模板图像，以及定义形状在图像中最可能存在区域的边界框（使用 GHT 找到）。

请注意（从下图可以看出），模板图像与图像中存在的模板略有不同（例如，图像中的形状包含一个实心圆）；然而，算法仍然可以正确地在图像中找到形状，如下所示：

```
plt.figure(figsize=(20, 8))
plt.gray()
plt.subplots_adjust(0,0,1,0.975,0.05,0.05)
plt.subplot(131), plt.imshow(img), plt.axis('off'), plt.title ('输入', size=20)
plt.subplot(132), plt.imshow(templ), plt.axis('off'), plt.title ('模板', size=20)

plt.subplot(133), plt.imshow(clone), plt.axis('off'), plt.title ('使用广义霍夫变换进行物体检测', size=20)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_547_0.png)

![](img/153f6c46a9f2922da974216665473a78_547_1.png)

![](img/153f6c46a9f2922da974216665473a78_547_2.png)

## 在 HSV 颜色空间中检测带颜色的物体

在本问题中，你将学习如何使用 OpenCV-Python 在 HSV 颜色空间中利用颜色检测物体。我们在 [第 1 章，基础图像与视频](第 1 章，基础图像与视频) 的问题中已经见过这个，这里我们将重新审视这个问题。你需要指定一个颜色值范围，通过该范围来识别和提取你感兴趣的物体。我们将使用一张血细胞内 Covid-19 病毒的图像，并利用其绿色来识别病毒物体，步骤如下：

首先，使用 OpenCV-Python 的 `imread()` 函数读取图像，并将 BGR 图像转换为 RGB 图像（以便我们可以使用 `imshow()` 函数正确地绘制它）。接下来，让我们使用 `cv2.cvtColor()` 函数将图像从 RGB 转换到 HSV 颜色空间，如下所示：

```
img = cv2.cvtColor(cv2.imread('covid_19_blood.jpg'),
    cv2.COLOR_BGR2RGB)
img_hsv=cv2.cvtColor(img, cv2.COLOR_RGB2HSV)
```

通过选择图像中病毒物体可能具有的 HSV 颜色范围，使用 `cv2.inRange()` 函数为病毒物体创建一个掩码。

下图显示了一个用于快速颜色查找的 HSV 颜色图。x 轴表示色相值，y 轴 (1) 表示 **饱和度**，y 轴 (2) 对应于 **明度** 值，对应于 **S = 255** 和 **V = 255**。

要在颜色图中定位特定颜色，只需查找相应的 H 和 S 范围，然后设置 V 的范围。例如，我们感兴趣的 COVID-19 病毒的绿色，可以在 HSV 范围 **[30, 23, 10]** 到 **[80, 255, 255]** 内搜索，如下图所示。

OpenCV-Python 中的 `inRange()` 函数将用于颜色检测。它接受 HSV 输入图像以及之前定义的颜色范围作为参数。

它返回一个二值掩码，其中白色像素表示范围内的像素，黑色像素表示指定范围外的像素。

![](img/153f6c46a9f2922da974216665473a78_549_0.png)

```
python
low_green = np.array([30, 25, 10])
high_green = np.array([80, 255, 255])
green_mask = cv2.inRange(img_hsv, low_green, high_green)
```

```
green = cv2.bitwise_and(img, img, mask=green_mask)
```

使用二值掩码切片绿色病毒物体，方法是创建一个输出图像，并将其设置为零，除了掩码区域外，如下所示：

```
output_img = img.copy()
output_img[np.where(green_mask==0)] = (0,0,0)
```

最后，绘制输入图像、创建的绿色掩码图像以及检测到 COVID-19 病毒物体的输出图像，如下所示：

```
plt.figure(figsize=(20, 8))
plt.gray()
plt.subplots_adjust(0,0,1,0.975,0.05,0.05)
plt.subplot(131), plt.imshow(img), plt.axis('off'), plt.title ('原始图像', size=20)
plt.subplot(132), plt.imshow(green_mask), plt.axis('off'), plt.title ('掩码', size=20)
plt.subplot(133), plt.imshow(output_img), plt.axis('off'), plt.title ('covi-19 病毒细胞', size=20)
plt.suptitle('过滤 covid-19 病毒细胞', size=30)
plt.show()
```

如果你运行代码，你将得到一个类似于以下输出的图形：

## 过滤新冠病毒细胞

![](img/153f6c46a9f2922da974216665473a78_551_0.png)

![](img/153f6c46a9f2922da974216665473a78_551_1.png)

![](img/153f6c46a9f2922da974216665473a78_551_2.png)

从上图中注意到，一些病毒对象被血细胞遮挡，因此在输出图像中只能部分可见。

## 使用 OpenCV-python 创建对象显著性图、深度图和色调映射（HDR）

## 创建对象显著性图

**显著性图**是一种显示每个像素独特质量的图像。显著性图的目标是简化和/或将图像的表示转换为更有意义且更易于分析的形式。例如，如果一个像素在彩色图像中具有高灰度值或其他独特的颜色质量，该像素的质量将在显著性图中以明显的方式显示出来。显著性是一种图像分割。本质上，显著性是照片或场景中突出的部分，使你的眼脑连接能够快速（且本质上无意识地）聚焦于最重要的区域。

视觉系统为我们提供了海量信息。为了能够实时处理这些信息以生存，人类（和其他动物）已经发展出一种注意力系统，使他们能够通过只关注被观察对象中最显著的部分来过滤掉场景中不重要的部分。

在 OpenCV 的显著性模块中，有三种主要的显著性检测形式，如下所示：

**静态** 这类显著性检测算法依赖于图像特征和统计信息来定位图像中最有趣的区域。

**运动** 这类算法通常依赖于视频或逐帧输入。运动显著性算法处理帧，跟踪移动的对象。移动的对象被认为是显著的。

**对象性** 计算对象性的显著性检测算法生成一组提议或简单的边界框，指示它认为对象可能在图像中的位置。

在本节中，你将学习如何使用 opencv-python 函数，通过静态显著性检测算法来定位图像中最显著的区域，如下所示：

让我们从导入所需的库开始。你需要预先安装 opencv-contrib-python 包，以下代码才能运行：

```
#pip install opencv-python==3.4.2.17 opencv-contrib-python==3.4.2.17
import cv2
import numpy as np
from matplotlib import pylab as plt
```

初始化 OpenCV 的静态细粒度显著性检测器并计算显著性图，如下所示：

```
image = cv2.imread('images/Img_04_24.jpg')
saliency = cv2.saliency.StaticSaliencyFineGrained_create()
(success, saliency_map) = saliency.computeSaliency(image)
```

通过对显著性图进行阈值处理来创建二值图，如下所示：

```
thresh_map = cv2.threshold(saliency_map.astype("uint8"), 0, 255,
cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]
```

使用以下代码片段绘制输入图像、获得的显著性图和之前创建的二值图：

```
# 显示图像

plt.figure(figsize=(20,20))
plt.gray()
plt.subplot(131), plt.imshow(cv2.cvtColor(image,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('input image',
size=20)
plt.subplot(132), plt.imshow(saliency_map), plt.axis('off'),
plt.title('saliency', size=20)
plt.subplot(133), plt.imshow(thresh_map), plt.axis('off'),
plt.title('threshold', size=20)
plt.tight_layout()
plt.show()
```

## 输入图像

# 显著性

# 阈值

![](img/153f6c46a9f2922da974216665473a78_556_0.png)

![](img/153f6c46a9f2922da974216665473a78_556_1.png)

![](img/153f6c46a9f2922da974216665473a78_556_2.png)

## 从立体图像创建深度图

在传统的立体视觉中，使用两个水平位移的相机来获取场景的两个不同视图（作为立体图像），类似于人类的双目视觉。如下图所示：

![](img/153f6c46a9f2922da974216665473a78_557_0.png)

通过比较这两幅图像，可以获得相对深度信息，其形式为*视差*，它编码了对应图像点在水平坐标上的差异。

单个像素在两幅立体图像中的位移量称为**视差**。像素的视差与其在场景中的深度成反比。灰度值编码每个像素的视差。浅灰色值代表高视差，深灰色值代表小视差。生成的图像称为**视差图**。视差图包含足够的信息来生成3D模型。

下图包含相似三角形，其中 x 和 x' 是图像平面上对应于场景点3D的点与其相机中心之间的距离。*B* 是两个相机之间的距离（已知），*f* 是相机的焦距（已知）。利用相似三角形的性质，可以得出以下结果：视差（对应图像点与其相机中心之间的距离差）与场景中点的深度成反比。因此，利用这些信息，我们可以推导出图像中所有像素的深度，如下所示：

## 从视差计算深度

![](img/153f6c46a9f2922da974216665473a78_559_0.png)

在这个问题中，你将学习如何使用 opencv-python 函数从立体图像计算深度图。在以下步骤中，我们将假设立体图像位于共同的图像平面上（否则，我们需要在计算视差之前对图像进行校正，将其投影到共同的图像平面上）：

首先，你需要从以下链接下载金星立体图像对

让我们从将一对立体图像作为灰度图像读取开始，如下所示：

```
import cv2
import matplotlib.pylab as plt
img_left = cv2.imread('images/stereo/imo.ppm', 0)
img_right = cv2.imread('images/stereo/im1.ppm', 0)
```

让我们使用 opencv-python 中的 StereoBM_create() 函数创建一个 StereoBM 对象（用于使用块匹配算法计算立体对应）。

然后，调用 StereoBM 对象的 compute() 方法来计算特定立体对的视差。

参数 numDisparities 表示视差搜索范围，因为每个像素算法将从 0（最小默认视差）到...找到最佳视差。然后可以通过改变最小视差来移动搜索范围。

参数 blockSize 表示算法比较的块的线性大小。大小应为奇数（因为块以当前像素为中心）。较大的块大小意味着更平滑但不太准确的视差图。较小的块大小给出更详细的视差图，但算法找到错误对应的可能性很高。

它找到两幅图像之间的对应匹配。一旦找到匹配，它就如下计算视差：

```
matcher = cv2.StereoBM_create(numDisparities=16, blockSize =15)
disparity = matcher.compute(img_left, img_right)
```

接下来，让我们绘制左右立体图像以及计算出的视差图。

下图包含原始图像和视差图（右）。

如你所见，结果受到高度噪声的污染。通过调整 numDisparities 和...的值，你可以得到更好的结果，如下所示：

```
plt.figure(figsize=(20,20))
plt.gray()
plt.subplot(131), plt.imshow(img_left), plt.axis('off'), plt.title ('left input image', size=20)
plt.subplot(132), plt.imshow(img_right), plt.axis('off'), plt.title('right input image', size=20)
plt.subplot(133), plt.imshow(disparity), plt.axis('off'), plt.title('disparity map', size=20)
plt.tight_layout()
plt.show()
```

左输入图像

右输入图像

视差图

![](img/153f6c46a9f2922da974216665473a78_562_0.png)

![](img/153f6c46a9f2922da974216665473a78_562_1.png)

![](img/153f6c46a9f2922da974216665473a78_562_2.png)

## 色调映射与高动态范围（HDR）成像

**高动态范围**技术用于摄影成像和电影制作，旨在再现比标准数字成像或摄影技术所能实现的更宽的亮度动态范围。标准技术仅允许在特定亮度范围内进行区分。超出此范围，由于亮区没有区分度（一切呈现为纯白），暗区也没有区分度（一切呈现为纯黑），因此看不到任何细节。

图像中色调值（可测量的光强度）的最大值与最小值之比称为**动态范围**，即 $DR = \frac{L_{max}}{L_{min}}$。

由于打印和显示对比度的限制，输入HDR图像扩展的亮度范围必须被压缩才能可见。将HDR图像渲染到标准显示器或打印设备的方法称为色调映射。此方法通过调整图像强度到高电平或高动态范围，降低HDR图像的整体对比度，以便在动态范围较低的设备或打印件上显示，并且可以应用于生成保留局部对比度（或为艺术效果而夸张）的图像。在本问题中，你将学习如何使用**opencv-python**函数对HDR图像应用色调映射。HDR图像中像素的理论最大值可以是任意的。我们假设HDR图像是通过合并多张曝光图像创建的。

OpenCV有四种色调映射算法实现，即：

- Drago
- Durand
- Reinhard
- Mantiuk

我们将在此探讨Drago和Durand色调映射算法；另外两种留给读者作为练习。

不同色调映射算法的通用参数如下所列：

此参数通过应用伽马校正来压缩动态范围，如下所示：

- $\gamma = 1$：不应用校正。
- $\gamma < 1$：使图像变暗。
- $\gamma > 1$：使图像变亮。

此参数用于增加或减少饱和度量。当饱和度高时，颜色丰富而强烈。饱和度值接近零时，颜色会褪色为灰度。

控制对比度（即输出图像的*对数*）。

让我们首先从互联网下载一张免费的HDR图像（.hdr文件）。我们将使用一张大峡谷的HDR图像作为输入，并使用几种色调映射算法来查看它。

导入所需的库；注意以下代码测试时使用的opencv-python库版本：

```python
# https://stackoverflow.com/questions/38926689/open-hdr-files-with-opencv
# pip install opencv-python==3.4.2.17 opencv-contrib-python==3.4.2.17
import cv2
print(cv2.__version__)
# 3.4.2
import numpy as np
#from skimage import img_as_ubyte
import matplotlib.pylab as plt
```

从磁盘读取HDR图像：

```python
hdr_image = cv2.imread("images/hdr/GCanyon_C_YumaPoint_3k.hdr", -1)
```

使用Drago方法的Tonemap获取BGR颜色图像，然后使用以下代码片段将其转换为RGB图像。

由于获得的图像亮度较低，你可以乘以一个正常数（例如3）来增加亮度，如下所示：

```python
tonemap_drago = cv2.createTonemapDrago(1.0, 0.7)
ldr_drago = tonemap_drago.process(hdr_image)
ldr_drago = 3 * ldr_drago
ldr_drago = cv2.cvtColor(ldr_drago, cv2.COLOR_BGR2RGB)
```

现在，使用Durand方法的Tonemap获取BGR颜色图像，如下所示：

```python
tonemap_durand = cv2.createTonemapDurand(1.5,4,1.0,1,1)
ldr_durand = tonemap_durand.process(hdr_image)
ldr_durand = 3 * ldr_durand
ldr_durand = cv2.cvtColor(ldr_durand, cv2.COLOR_BGR2RGB)
```

最后，使用色调映射绘制从HDR图像获得的输出图像，如下所示：

```python
plt.figure(figsize=(20,20))
plt.subplot(211), plt.imshow(ldr_drago), plt.axis('off'), plt.title('Tone mapping with Drago\'s method', size=20)
plt.subplot(212), plt.imshow(ldr_durand), plt.axis('off'), plt.title('Tone mapping with Durand\'s method', size=20)
plt.tight_layout()
plt.show()
```

Clipping input data to the valid range for imshow with RGB data ([0..1] for floats or [0..255] for integers).
Clipping input data to the valid range for imshow with RGB data ([0..1] for floats or [0..255] for integers).

使用Drago方法的色调映射

![](img/153f6c46a9f2922da974216665473a78_568_0.png)

使用Durand方法的色调映射

![](img/153f6c46a9f2922da974216665473a78_568_1.png)

## 金字塔融合

一组具有不同分辨率（全部从给定输入图像获得）的图像，按最大图像在底部、最小图像在顶部堆叠，看起来像一个金字塔，称为**图像金字塔**。你将在此了解两种图像金字塔，即：

- 高斯金字塔
- 拉普拉斯金字塔

图像金字塔的一个应用是图像融合。例如，在图像拼接中，你需要将两张图像堆叠在一起，但由于图像之间的不连续性，效果可能不佳。在这种情况下，使用金字塔进行图像融合可以生成无缝融合，而不会在图像中留下太多数据，如下所示：

我们可以通过从原始图像开始并迭代创建小图像来构建图像的高斯金字塔，首先进行平滑（使用高斯滤波器以避免混叠），然后从上一级图像进行下采样（统称为缩减），每次迭代直到达到最小分辨率。

以这种方式创建的图像金字塔称为高斯金字塔。

这些金字塔适用于跨尺度搜索（例如，模板匹配）、预计算以及通过分别编辑频带进行图像处理任务（例如，图像融合）。

类似地，可以构建图像的拉普拉斯金字塔，从高斯金字塔中最小尺寸的图像开始，然后通过扩展（上采样加平滑）该级别的图像，并将其从高斯金字塔的下一级图像中减去，并重复此过程迭代，直到达到原始图像大小。

高斯金字塔的粗糙层预测下一层更精细层的外观；但此预测并不精确。拉普拉斯金字塔只是存储差异。

在本问题中，我们将看到如何编写Python代码来计算图像金字塔，然后查看图像金字塔在融合两张图像（一张*豹*和一张*美洲虎*（注意斑点不同，因此简单的*融合*不会产生视觉上令人愉悦的输出））中的应用，如下所示：

让我们首先导入所需的库、模块和函数，如下所示：

```python
import numpy as np
import matplotlib.pyplot as plt
from skimage.io import imread
from skimage.color import rgb2gray
from skimage.transform import pyramid_reduce, pyramid_laplacian, pyramid_expand, resize
```

构建高斯金字塔的步骤如下所列：

### 构建高斯金字塔

高斯金字塔可以通过以下步骤计算：

- 从原始图像 $I$ 开始。
- 迭代地计算金字塔每个级别 $k$ 的图像；首先，通过平滑图像（使用高斯滤波器），然后对其进行下采样。
- 在图像尺寸变得足够小（例如 $1 \times 1$）的级别停止。

以下代码块演示了如何使用函数 `get_gaussian_pyramid` 计算和显示这样的高斯金字塔。

从原始图像开始，该函数递归调用 `pyramid_reduce()` 函数以获得平滑和下采样的图像。

随着我们平滑得越来越多，图像中的像素数量逐渐减少。如果我们在每个级别进行下采样，这将导致金字塔表示。

```python
def get_gaussian_pyramid(image):
    rows, cols, dim = image.shape
    gaussian_pyramid = [image]
    while rows > 1 and cols > 1:
        #print(rows, cols)
        image = pyramid_reduce(image, downscale=2)
        gaussian_pyramid.append(image)
        #print(image.shape)
        rows //= 2
        cols //= 2
    return gaussian_pyramid
```

构建拉普拉斯金字塔的步骤如下所列：

## 构建拉普拉斯金字塔

拉普拉斯金字塔可通过以下算法计算：

对于输入图像，构建高斯金字塔……，并从金字塔中最小的图像开始，=

迭代地，计算当前层级图像与通过对高斯金字塔前一层级图像进行上采样然后平滑（使用高斯滤波器）后得到的图像之间的差值图像，即对于每个层级 k>0，

在图像尺寸等于原始图像尺寸的层级停止，如下所示：

计算拉普拉斯金字塔的代码，你可以使用以下函数实现

从原始图像与其平滑版本的差值图像开始，该函数递归地计算下采样和平滑后的图像，并取这两个图像的差值来计算对应每一层的图像。

创建拉普拉斯金字塔的动机是为了实现压缩，因为对于可预测值，压缩率很高

```python
def get_laplacian_pyramid(gaussian_pyramid):
    laplacian_pyramid = [gaussian_pyramid[len(gaussian_pyramid)-1]]
    for i in range(len(gaussian_pyramid)-2, -1, -1):
        image = gaussian_pyramid[i] - \
                resize(pyramid_expand(gaussian_pyramid[i+1]),
                       gaussian_pyramid[i].shape)
        #print(i, image.shape)
        laplacian_pyramid.append(np.copy(image))
    laplacian_pyramid = laplacian_pyramid[::-1]
    return laplacian_pyramid
```

## 仅从拉普拉斯金字塔重建图像

如果我们只有最粗糙的高斯图像和所有拉普拉斯校正图像，我们就可以恢复原始图像。

下图展示了如果我们按照上一节描述的算法构建一个拉普拉斯金字塔，如何仅从其拉普拉斯金字塔重建图像：

## 从拉普拉斯金字塔重建图像

![](img/153f6c46a9f2922da974216665473a78_577_0.png)

expand = 上采样 + 平滑

```python
def reconstruct_image_from_laplacian_pyramid(pyramid):
    i = len(pyramid) - 2
    prev = pyramid[i+1]
    plt.figure(figsize=(20,18))
    j = 1
    while i >= 0:
        prev = resize(pyramid_expand(prev, upscale=2), pyramid[i].shape)
        im = np.clip(pyramid[i] + prev,0,1)
        plt.subplot(3,3,j)
        plt.imshow(im)
        plt.title('Level=' + str(j) + ', ' + str(im.shape[0]) + 'x' + str(im.shape[1]), size=20)
        prev = im
        i -= 1
        j += 1
    plt.suptitle('Image constructed from the Laplacian Pyramid', size=30)
    plt.show()
    return im
```

## 使用金字塔混合图像

假设我们有几个 RGB 彩色输入图像，即 A（苹果）和 B（橙子），以及第三个二值掩码图像，这三个图像尺寸相同。

目标是根据掩码 M 将图像 A 与图像 B 混合（如果掩码图像 M 中的像素值为 1，则表示该像素取自图像 A，否则取自图像 B）。

可以使用以下算法，利用图像 A 和 B 的拉普拉斯金字塔来混合两个图像（通过使用掩码图像高斯金字塔相同层级的权重，对 A 和 B 拉普拉斯金字塔相同层级的图像进行线性组合来计算混合金字塔，然后从拉普拉斯金字塔重建输出图像，如下所示：

## 拉普拉斯金字塔：混合

## 通用方法：

1.  从图像 A 和 B 构建拉普拉斯金字塔 LA 和 LB
2.  从选定的掩码区域 M 构建高斯金字塔 GR
3.  使用 GR 的节点作为权重，从 LA 和 LB 形成组合金字塔 LS：
    -   LS(i,j) = GM(I,j,)*LA(I,j) + (1-GM(I,j))*LB(I,j)
4.  折叠 LS 金字塔以获得最终的混合图像

http://graphics.cs.cmu.edu/courses/15-463/2005_fall/www/Lectures/Pyramids.pdf

现在，让我们使用以下代码，利用我们之前已经定义的函数开始实现该算法：

```python
A = imread('images/Img_04_10.png')[..., :3] / 255
B = imread('images/Img_04_11.png')[..., :3] / 255
M = imread('images/Img_04_12.png')[..., :3] / 255
```

要使用的图像如下：

![](img/153f6c46a9f2922da974216665473a78_580_0.png)

计算待混合输入图像的拉普拉斯金字塔和掩码图像的高斯金字塔，如下所示：

```python
rows, cols, dim = A.shape
pyramidA = get_laplacian_pyramid(get_gaussian_pyramid(A))
pyramidB = get_laplacian_pyramid(get_gaussian_pyramid(B))
pyramidM = get_gaussian_pyramid(M)
```

通过混合输入拉普拉斯金字塔，并使用掩码图像高斯金字塔的权重，创建输出图像的拉普拉斯金字塔，如下所示：

```python
pyramidC = []
for i in range(len(pyramidM)):
    im = pyramidM[i]*pyramidA[i] + (1-pyramidM[i])*pyramidB[i]
    #print(np.max(im), np.min(im), np.mean(im))
    pyramidC.append(im)
```

从获得的拉普拉斯金字塔重建输出图像。

下图显示了输入图像和使用以下代码块生成的输出图像：

```python
im = reconstruct_image_from_laplacian_pyramid(pyramidC)
plt.figure(figsize=(20,10))
plt.imshow(im), plt.axis('off'), plt.title('Blended output image with Pyramid', size=20)
plt.show()
```

C:\Users\Sandipan.Dey\Anaconda3\lib\site-packages\skimage\transform\_warps.py:23: UserWarning: The default multichannel argument (None) is deprecated. Please specify either True or False explicitly. multichannel will default to False starting with release 0.16.
warn('The default multichannel argument (None) is deprecated. Please

下图显示了从拉普拉斯金字塔构建的图像：

![](img/153f6c46a9f2922da974216665473a78_582_0.png)

下图显示了使用金字塔混合的输出图像：

## 使用金字塔混合的输出图像

![](img/153f6c46a9f2922da974216665473a78_583_0.png)

## 使用深度学习模型（SRGAN）的图像超分辨率

**超分辨率**是一种图像处理技术，可以从观测到的低分辨率图像重建高分辨率图像。在这个问题中，你将学习如何使用一个名为**生成对抗网络**的预训练深度学习模型（在 TensorFlow 中），从给定的低分辨率图像创建超分辨率图像，如下所示：

这种公式背后的一般思想是，它允许训练一个生成模型 *G* 来欺骗一个可微的判别器 *D*，该判别器被训练来区分超分辨率图像和真实图像。通过这种方法，生成器可以学习创建与真实图像高度相似的解决方案，从而难以被分类。这鼓励了感知上更优的解决方案，这些解决方案位于自然图像的子空间（流形）中。

下图展示了**生成器**和**判别器网络**的架构，其中标出了每个卷积层对应的**核大小、特征图数量**和**步幅**：

![](img/153f6c46a9f2922da974216665473a78_585_0.png)

图片取自论文：[https://arxiv.org/pdf/1609.04802.pdf](https://arxiv.org/pdf/1609.04802.pdf)

提出了一种由对抗损失和内容损失组成的感知损失函数。

对抗损失使用一个判别器网络，将我们的解决方案推向自然图像流形，该网络被训练来区分超分辨率图像和原始逼真图像。

此外，还使用了内容损失，其动机是感知相似性而非像素空间的相似性。它使用预训练的 VGG 网络 $\phi$ 比较从 $SR$ 和 $HR$ 图像中提取的深度特征。

下图显示了损失函数：

## 对抗网络

$$\min_{\theta_G} \max_{\theta_D} \mathbb{E}_{I^{HR} \sim p_{data}(I^{HR})}[\log D_{\theta_D}(I^{HR})] + \mathbb{E}_{I^{LR} \sim p_G(I^{LR})}[\log(1 - D_{\theta_D}(G_{\theta_G}(I^{LR})))]$$

对抗性极小极大问题

![](img/153f6c46a9f2922da974216665473a78_586_0.png)

![](img/153f6c46a9f2922da974216665473a78_586_1.png)

![](img/153f6c46a9f2922da974216665473a78_586_2.png)

![](img/153f6c46a9f2922da974216665473a78_586_3.png)

所使用的深度残差网络可以从公共基准测试中严重下采样的图像中恢复逼真的纹理。

使用 SRGAN 为生成的超分辨率图像获得的平均意见得分被证明与原始高分辨率图像的得分非常接近。

请按照以下步骤操作：

让我们从导入所需的库、模块和函数开始。

从这里下载压缩的预训练权重文件 https://drive.google.com/open?id=1ugituA3ScttN9Vi-UkALmpOodWQLm8Rv 并解压到 models/srgan 文件夹中。

你需要为TensorFlow启用即时执行模式，并且该模式需在程序的整个生命周期内保持开启。即时执行为TensorFlow提供了一个命令式接口。启用即时执行后，TensorFlow函数会立即执行操作（而不是添加到一个待稍后执行的图中）并返回结果。

```python
import tensorflow as tf
tf.compat.v1.enable_eager_execution()
```

```python
from tensorflow.python.keras.layers import Add, BatchNormalization,
Conv2D, Dense, Flatten, Input, LeakyReLU, PReLU, Lambda
from tensorflow.python.keras.models import Model
from tensorflow.python.keras.applications.vgg19 import VGG19
from PIL import Image
import os
import numpy as np
import matplotlib.pyplot as plt
```

让我们定义以下辅助函数，用于不同层的归一化（缩放）/反归一化/像素重排/上采样：

```python
def normalize_01(x):
    """Normalizes RGB images to [0, 1]."""
    return x / 255.0
```

```python
def normalize_m11(x):
    """Normalizes RGB images to [-1, 1]."""
    return x / 127.5 - 1
```

```python
def denormalize_m11(x):
    """Inverse of normalize_m11."""
    return (x + 1) * 127.5
```

```python
def pixel_shuffle(scale):
    return lambda x: tf.nn.depth_to_space(x, scale)
```

```python
def upsample(x_in, num_filters):
    x = Conv2D(num_filters, kernel_size=3, padding='same')(x_in)
    x = Lambda(pixel_shuffle(scale=2))(x)
    return PReLU(shared_axes=[1, 2])(x)
```

现在，定义以下函数，该函数稍后将被调用以在深度神经网络中创建残差块：

```python
def res_block(x_in, num_filters, momentum=0.8):
    x = Conv2D(num_filters, kernel_size=3, padding='same')(x_in)
    x = BatchNormalization(momentum=momentum)(x)
    x = PReLU(shared_axes=[1, 2])(x)
    x = Conv2D(num_filters, kernel_size=3, padding='same')(x)
    x = BatchNormalization(momentum=momentum)(x)
    x = Add()([x_in, x])
    return x
```

接下来，使用前面定义的残差块来定义超分辨率ResNet（默认情况下它将包含16个残差块）。以下代码片段展示了如何堆叠各层以形成深度神经网络架构。

残差块前后堆叠的Conv2D层中的滤波器数量为16，如下所示：

```python
def sr_resnet(num_filters=64, num_res_blocks=16):
    x_in = Input(shape=(None, None, 3))
    x = Lambda(normalize_01)(x_in)
    x = Conv2D(num_filters, kernel_size=9, padding='same')(x)

    x = x_1 = PReLU(shared_axes=[1, 2])(x)

    for _ in range(num_res_blocks):
        x = res_block(x, num_filters)
        x = Conv2D(num_filters, kernel_size=3, padding='same')(x)
        x = BatchNormalization()(x)
        x = Add()([x_1, x])

    x = upsample(x, num_filters * 4)
    x = upsample(x, num_filters * 4)

    x = Conv2D(3, kernel_size=9, padding='same', activation='tanh')(x)
    x = Lambda(denormalize_m11)(x)
    return Model(x_in, x)
```

`sr_resnet`作为SRGAN模型的一个非常深的**生成器**，如下所示：

```python
generator = sr_resnet
```

为了区分真实的高分辨率（HR）图像和生成的SR样本，训练了一个**判别器网络**。

使用了LeakyReLU激活函数（$\alpha = 0.2$），并且在整个网络中避免了最大池化。

定义一个判别器块，包含一个Conv2D层，后接一个BatchNormalization层。

判别器网络堆叠了八个这样的块（滤波器数量递增），然后是两个全连接层，中间夹着一个LeakyReLU激活函数，如下所示：

```python
LR_SIZE = 24
HR_SIZE = 96
```

```python
def discriminator_block(x_in, num_filters, strides=1, batchnorm=True, momentum=0.8):
    x = Conv2D(num_filters, kernel_size=3, strides=strides, padding='same')(x_in)
    if batchnorm:
        x = BatchNormalization(momentum=momentum)(x)
    return LeakyReLU(alpha=0.2)(x)
```

```python
def discriminator(num_filters=64):
    x_in = Input(shape=(HR_SIZE, HR_SIZE, 3))
    x = Lambda(normalize_m11)(x_in)

    x = discriminator_block(x, num_filters, batchnorm=False)
    x = discriminator_block(x, num_filters, strides=2)

    x = discriminator_block(x, num_filters * 2)
    x = discriminator_block(x, num_filters * 2, strides=2)

    x = discriminator_block(x, num_filters * 4)
    x = discriminator_block(x, num_filters * 4, strides=2)

    x = discriminator_block(x, num_filters * 8)
    x = discriminator_block(x, num_filters * 8, strides=2)

    x = Flatten()(x)
    x = Dense(1024)(x)

    x = LeakyReLU(alpha=0.2)(x)
    x = Dense(1, activation='sigmoid')(x)

    return Model(x_in, x)
```

定义以下函数以获取模型的预测结果；给定一个LR图像，通过以LR图像作为输入在生成器上运行前向传播，获取模型生成的对应SR图像。

函数`resolve_single()`期望单个图像作为输入，而函数`resolve()`期望批量图像输入，如下所示：

```python
def resolve_single(model, lr):
    return resolve(model, tf.expand_dims(lr, axis=0))[0]

def resolve(model, lr_batch):
    lr_batch = tf.cast(lr_batch, tf.float32)
    sr_batch = model(lr_batch)
    sr_batch = tf.clip_by_value(sr_batch, 0, 255)
    sr_batch = tf.round(sr_batch)
    sr_batch = tf.cast(sr_batch, tf.uint8)
    return sr_batch
```

有了前面定义的GAN结构，现在，让我们指向要加载到模型参数中的预训练权重文件，如下所示：

```python
# Location of model weights
weights_dir = 'models/srgan'
weights_file = lambda filename: os.path.join(weights_dir, filename)
```

使用以下代码行实例化生成器类并从预训练权重文件加载权重：

```python
# Generator fine-tuning (GAN)
gan_generator = generator()
gan_generator.load_weights(weights_file('pre_generator.h5'))
```

使用PIL的`open()`函数读取LR输入图像。

使用双三次插值获取4倍分辨率的图像（作为基线HR图像，与通过SRGAN获得的SR图像进行比较）。

使用以下代码片段调用函数`resolve_single()`，以LR输入图像获取X4 SR输出图像。

将输出图像张量转换为NumPy并缩放，如下所示：

```python
lr = Image.open('images/Img_04_19.jpg')
sr = lr.resize((lr.width*4, lr.height*4), Image.BICUBIC)
lr, sr = np.array(lr), np.array(sr)
#print(imfile, sr.shape)
gan_sr = resolve_single(gan_generator, lr)
gan_sr = gan_sr.numpy()
gan_sr = gan_sr / gan_sr.max()
#print(lr.shape, gan_sr.shape)
```

最后，使用以下代码块绘制原始输入图像、通过双三次插值获得的基线HR图像以及通过SRGAN生成的SR图像，并进行比较：

```python
plt.figure(figsize=(2.5, 1.5))
plt.imshow(lr), plt.title('original\n(low resolution)', size=15)
plt.show()
plt.figure(figsize=(15, 9))
plt.subplots_adjust(0,0,1,1,0.05,0.05)
images = [sr, gan_sr]
titles = ['4x high resolution\n(with bicubic interpolation)', ' X4 super resolution\n (with SRGAN)']
positions = [1, 2]
for i, (img, title, pos) in enumerate(zip(images, titles, positions)):
    plt.subplot(1, 2, pos)
    plt.imshow(img)
    plt.title(title, size=20)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_594_0.png)

![](img/153f6c46a9f2922da974216665473a78_594_1.png)

![](img/153f6c46a9f2922da974216665473a78_594_2.png)

从上图可以看出，就输出图像中的细节特征而言，通过SRGAN获得的SR图像质量远优于通过双三次插值获得的HR图像。

## 使用CNN进行低光图像增强

在这个问题中，你将学习如何使用预训练的*基于深度学习的模型*（在Keras中）进行低光/夜间图像增强。这个问题具有挑战性，因为需要同时处理多种因素，包括亮度、对比度、伪影和噪声。为了解决这个任务，提出了多分支低光增强网络，其核心思想是提取不同层次的丰富特征，以便通过多个子网络应用增强。最后，通过多分支融合生成输出图像。通过这种方式，从不同方面改善了图像质量。

下图展示了MBLLEN深度神经网络的架构图：

![](img/153f6c46a9f2922da974216665473a78_595_0.png)

MBLLEN由以下三种类型的模块组成：

## 特征提取模块

## 增强模块

## 融合模块

其核心思想是学习以下过程：

- 通过特征提取模块提取不同层级的丰富特征
- 通过增强模块分别增强多层级特征
- 通过融合模块进行多分支融合以获得最终输出

首先，我们照常导入所需的库、模块和函数。请注意所使用的TensorFlow版本。

下载预训练模型（例如，在LOL数据集上训练的模型，即来自此处的文件 [https://github.com/Lvfeifan/MBLLEN/tree/a297781e7ffooacafoeb258df0259177454f3c29/models](https://github.com/Lvfeifan/MBLLEN/tree/a297781e7ffooacafoeb258df0259177454f3c29/models)），并将其保存在models文件夹中，如下所示：

```python
import tensorflow as tf
print(tf.__version__)
# 2.0.0
import numpy as np
from skimage.io import imread
import matplotlib.pylab as plt
from tensorflow.keras.layers import Input, Conv2D, Conv2DTranspose, Concatenate
from tensorflow.keras.applications.vgg19 import VGG19
from tensorflow.keras.models import Model
```

定义以下函数，该函数定义模型、创建其实例并返回。

增强模块使用了四个堆叠的Conv2D层，后接三个来自tensorflow.keras.layers模块的Conv2DTranspose层。

请注意，所使用的数据格式是`channels_last`，即输入图像的颜色通道需要作为输入张量的最后一个维度，如下所示：

```python
def build_mbllen(input_shape):

    def EM(input, kernal_size, channel):
        conv_1 = Conv2D(channel, (3, 3), activation='relu', padding='same', data_format='channels_last')(input)
        conv_2 = Conv2D(channel, (kernal_size, kernal_size), activation='relu', padding='valid', data_format='channels_last')(conv_1)
        conv_3 = Conv2D(channel*2, (kernal_size, kernal_size), activation='relu', padding='valid', data_format='channels_last')(conv_2)
        conv_4 = Conv2D(channel*4, (kernal_size, kernal_size), activation='relu', padding='valid', data_format='channels_last')(conv_3)
        conv_5 = Conv2DTranspose(channel*2, (kernal_size, kernal_size), activation='relu', padding='valid', data_format='channels_last')(conv_4)
        conv_6 = Conv2DTranspose(channel, (kernal_size, kernal_size), activation='relu', padding='valid', data_format='channels_last')(conv_5)
        res = Conv2DTranspose(3, (kernal_size, kernal_size), activation='relu', padding='valid', data_format='channels_last')(conv_6)
        return res

    inputs = Input(shape=input_shape)
    FEM = Conv2D(32, (3, 3), activation='relu', padding='same', data_format='channels_last')(inputs)
    EM_com = EM(FEM, 5, 8)

    for j in range(3):
        for i in range(0, 3):
            FEM = Conv2D(32, (3, 3), activation='relu', padding='same', data_format='channels_last')(FEM)
            EM1 = EM(FEM, 5, 8)
            EM_com = Concatenate(axis=3)([EM_com, EM1])

    outputs = Conv2D(3, (1, 1), activation='relu', padding='same', data_format='channels_last')(EM_com)
    return Model(inputs, outputs)
```

通过调用`build_mbllen()`函数获取模型实例。

从您下载的预训练模型文件中加载预训练权重（参数值），如下所示：

```python
mblen = build_mbllen((None, None, 3))
mblen.load_weights('models/LOL_img_lowlight.h5')
```

使用scikit-image.io模块的`imread()`函数读取输入的低光照图像。

请注意，图像的像素值范围是[0, 255]，而模型期望其输入范围是[0, 1]。因此，我们需要对图像进行缩放（将像素值除以255）。

此外，使用`np.newaxis`创建一个额外的维度会很有帮助，因为模型期望的输入维度是1 x h x w x c，其中h、w和c分别代表图像的宽度、高度和颜色通道。

运行模型的`predict()`方法，对输入图像进行前向传播以获得增强后的输出图像，如下所示：

```python
img = imread('images/Img_04_27.jpg')
print(img.max())
out_pred = mblen.predict(img[np.newaxis, :] / 255)
out = out_pred[0, :, :, :3]
```

# #255

最后，使用以下代码块通过matplotlib.pylab绘制低光照输入图像和增强后的输出图像：

```python
plt.figure(figsize=(20,10))
plt.subplot(121), plot_image(img, 'low-light input')
plt.subplot(122), plot_image(np.clip(out, 0, 1), 'enhanced output')
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_600_0.png)

## 使用深度神经网络进行真实图像去雾

单幅图像去雾是一个具有挑战性的不适定复原问题；大多数解决此问题的算法都遵循经典的大气散射模型，这是一个基于单次散射和均匀大气介质假设的优雅简化物理模型。真实环境中的雾气构成更为复杂。

在这个问题中，您将学习如何使用一个输入自适应的端到端去雾深度学习预训练模型，即**渐进式特征融合网络**，使用PyTorch对模糊图像进行去雾。该网络采用类似U-Net的编码器-解码器深度学习架构，通过渐进式特征融合，直接学习从观测到的模糊图像到无雾真实图像的高度非线性变换函数。下图展示了该深度神经网络架构：

![](img/153f6c46a9f2922da974216665473a78_601_0.png)

从前面的架构图可以看出：

**编码器**由五个卷积层组成，每个卷积层后都接一个非线性ReLU激活函数。第一层用于从原始观测到的有雾图像I中，在相对较大的局部感受野上聚合信息特征。随后的四层则依次执行下采样卷积操作，以金字塔尺度编码图像信息。

**特征转换**模块由*基于残差*的块组成。非常深的网络的主要好处在于它可以表示非常复杂的函数，并在许多不同的抽象层次上学习特征，但与此同时，在使用前向/反向传播进行训练时，它们常常会遇到梯度消失问题。流行的残差网络允许训练比以前实际可行的更深的网络。

**解码器**由*四个反卷积*层后接一个卷积层组成。与编码器相反，解码器的反卷积层是顺序堆叠的，以恢复图像的结构细节。

让我们从使用以下代码片段导入所需的库、模块和函数开始。

从这里下载预训练的PyTorch模型：https://drive.google.com/drive/folders/198ZP8yV3gl49IdSZHEz9SMmTvppt_agv，并将其保存在models文件夹中，如下所示：

```python
# pip install torch==1.4.0+cpu torchvision==0.5.0+cpu -f https://download.pytorch.org/whl/torch_stable.html
# https://stackoverflow.com/questions/56859803/modulenotfounderror-no-module-named-tools-nnwrap
import torch
import torch.nn as nn
import torch.nn.functional as F
from PIL import Image
from torch.autograd import Variable
from torchvision.transforms import ToTensor, ToPILImage, Normalize, Resize
#from torchviz import make_dot
import matplotlib.pylab as plt
```

定义与深度神经网络中不同层相对应的`ConvLayer`和`UpsampleConvLayer`类。所有层都必须继承PyTorch的`nn.module`类。

每个层需要实现自己的`init()`方法（用于初始化参数/成员变量/层）和`forward()`方法（定义前向传播期间的操作），如下代码块所示：

```python
class ConvLayer(nn.Module):
    def __init__(self, in_channels, out_channels, kernel_size, stride):
        super(ConvLayer, self).__init__()
        reflection_padding = kernel_size // 2
        self.reflection_pad = nn.ReflectionPad2d(reflection_padding)
        self.conv2d = nn.Conv2d(in_channels, out_channels, kernel_size, stride)

    def forward(self, x):
        out = self.reflection_pad(x)
        out = self.conv2d(out)
        return out

class UpsampleConvLayer(torch.nn.Module):
    def __init__(self, in_channels, out_channels, kernel_size, stride):
        super(UpsampleConvLayer, self).__init__()
        reflection_padding = kernel_size // 2
        self.reflection_pad = torch.nn.ReflectionPad2d(reflection_padding)
        self.conv2d = nn.ConvTranspose2d(in_channels, out_channels, kernel_size, stride=stride)

    def forward(self, x):
        out = self.reflection_pad(x)
        out = self.conv2d(out)
        return out
```

接下来，让我们定义一个包含几个`ConvLayer`并在它们之间使用PRELU激活层的类。这个类同样需要像之前一样继承。

定义其`forward()`方法用于前向传播，如下所示：

```python
class ResidualBlock(nn.Module):
```

def __init__(self, channels):
    super(ResidualBlock, self).__init__()
    self.conv1 = ConvLayer(channels, channels, kernel_size=3, stride=1)
    self.conv2 = ConvLayer(channels, channels, kernel_size=3, stride=1)
    self.relu = nn.PReLU()

def forward(self, x):
    residual = x
    out = self.relu(self.conv1(x))
    out = self.conv2(out) * 0.1
    out = torch.add(out, residual)

    return out

现在，让我们定义 MeanShift 类，它继承自 `nn.Conv2d` 类。通过将其参数的 `requires_grad` 设置为 `False` 来冻结 MeanShift 层，如下所示：

```
class MeanShift(nn.Conv2d):
    def __init__(self, rgb_range, rgb_mean, sign):
        super(MeanShift, self).__init__(3, 3, kernel_size=1)
        self.weight.data = torch.eye(3).view(3, 3, 1, 1)
        self.bias.data = float(sign) * torch.Tensor(rgb_mean) * rgb_range
        for params in self.parameters():
            params.requires_grad = False
```

最后，使用之前定义的所有层作为构建块来定义深度神经网络。`Net` 类定义了深度神经网络的架构。

照例，定义其自己的 `init()` 方法。注意它使用了五个 `ConvLayer`，接着是堆叠的 `ResidualBlock`（默认为18个），然后是四个 `UpsampleConvLayer`，最后以一个 `ConvLayer` 作为输出。

注意，要使用的激活函数是 `LeakyRELU`。

定义用于前向传播的 `forward()` 方法。注意它在每个激活函数的末尾使用了双线性上采样，如下所示：

```
class Net(nn.Module):
    def __init__(self, res_blocks=18):
        super(Net, self).__init__()

        rgb_mean = (0.5204, 0.5167, 0.5129)
        self.sub_mean = MeanShift(1., rgb_mean, -1)
        self.add_mean = MeanShift(1., rgb_mean, 1)

        self.conv_input = ConvLayer(3, 16, kernel_size=11, stride=1)
        self.conv2x = ConvLayer(16, 32, kernel_size=3, stride=2)
        self.conv4x = ConvLayer(32, 64, kernel_size=3, stride=2)
        self.conv8x = ConvLayer(64, 128, kernel_size=3, stride=2)
        self.conv16x = ConvLayer(128, 256, kernel_size=3, stride=2)

        self.dehaze = nn.Sequential()
        for i in range(1, res_blocks):
            self.dehaze.add_module('res%d' % i, ResidualBlock(256))

        self.convd16x = UpsampleConvLayer(256, 128, kernel_size=3, stride=2)
        self.convd8x = UpsampleConvLayer(128, 64, kernel_size=3, stride=2)
        self.convd4x = UpsampleConvLayer(64, 32, kernel_size=3, stride=2)
        self.convd2x = UpsampleConvLayer(32, 16, kernel_size=3, stride=2)

        self.conv_output = ConvLayer(16, 3, kernel_size=3, stride=1)

        self.relu = nn.LeakyReLU(0.2)

    def forward(self, x):
        x = self.relu(self.conv_input(x))
        res2x = self.relu(self.conv2x(x))

        res4x = self.relu(self.conv4x(res2x))
        res8x = self.relu(self.conv8x(res4x))
        res16x = self.relu(self.conv16x(res8x))

        res_dehaze = res16x
        res16x = self.dehaze(res16x)
        res16x = torch.add(res_dehaze, res16x)

        res16x = self.relu(self.convd16x(res16x))
        res16x = F.upsample(res16x, res8x.size()[2:], mode='bilinear')
        res8x = torch.add(res16x, res8x)

        res8x = self.relu(self.convd8x(res8x))
        res8x = F.upsample(res8x, res4x.size()[2:], mode='bilinear')
        res4x = torch.add(res8x, res4x)

        res4x = self.relu(self.convd4x(res4x))
        res4x = F.upsample(res4x, res2x.size()[2:], mode='bilinear')
        res2x = torch.add(res4x, res2x)

        res2x = self.relu(self.convd2x(res2x))
        res2x = F.upsample(res2x, x.size()[2:], mode='bilinear')
        x = torch.add(res2x, x)

        x = self.conv_output(x)

        return x
```

现在，让我们指向你下载的预训练模型（检查点）文件。

请注意，模型使用的残差块数量如下代码块所示：

```
rb = 13
checkpoint = "models/I-HAZE_O-HAZE.pth"
```

实例化 `Net()` 类，并使用 `load_state_dict()` 方法从具有预训练权重的检查点加载权重。

开启评估模式（因为我们不打算在这里训练深度神经网络，我们将使用预训练权重），如下所示：

```
net = Net(rb)
net.load_state_dict(torch.load(checkpoint)['state_dict'])
net.eval()
Net(
  (sub_mean): MeanShift(3, 3, kernel_size=(1, 1), stride=(1, 1))
  (add_mean): MeanShift(3, 3, kernel_size=(1, 1), stride=(1, 1))
  (conv_input): ConvLayer(
    (reflection_pad): ReflectionPad2d((5, 5, 5, 5))
    (conv2d): Conv2d(3, 16, kernel_size=(11, 11), stride=(1, 1))
  )
  (conv2x): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(16, 32, kernel_size=(3, 3), stride=(2, 2))
  )
  (conv4x): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(32, 64, kernel_size=(3, 3), stride=(2, 2))
  )
  (conv8x): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(64, 128, kernel_size=(3, 3), stride=(2, 2))
  )
  (conv16x): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(128, 256, kernel_size=(3, 3), stride=(2, 2))
  )
  (dehaze): Sequential(
    (res1): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res2): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res3): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res4): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res5): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res6): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res7): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res8): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (relu): PReLU(num_parameters=1)
    )
    (res9): ResidualBlock(
      (conv1): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
      (conv2): ConvLayer(
        (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
        (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
      )
    )
  )
)
```

## 使用 Dask 进行分布式图像处理

Python 已凭借 NumPy 和 SciPy 等计算库，发展成为数据分析/处理领域的主导语言。然而，这些包并非为扩展到单台机器之外而设计。**Dask** 的开发正是为了原生地扩展这些 Python 包及其周边生态系统。它与现有的 Python 生态系统协同工作，将其扩展到多核机器和分布式集群。

Dask 是一个强大、可扩展且灵活的并行计算库，也是构建分布式应用的平台。它可以被视为 Python 的 *Hadoop/Spark*，然而，它提供了更多功能（例如，通过扩展熟悉的接口（如流行库的并行版本）提供高级并行性，以及通过启用高级网络（如促进实时任务调度）提供低级并行性）。它可以扩展到集群（将计算扩展到多台机器）。它也可以缩减到单台计算机（通过利用多核 CPU 并从磁盘高效流式传输数据）。它可以在分布式集群上运行，但并非必须如此。

在本问题中，你将学习如何使用 Dask 的分布式 Sobel 滤波器实现，以在图像中进行分布式边缘检测。非常大的数据集通常无法将所有数据放入单个文件中，因此可能需要对其进行分区并存储在不同的文件（或有时在不同的机器）上。我们将从模拟前面的场景开始；我们将把一张大图像分割成四个较小的图像部分，这些部分将作为单独的图像存储。你将看到 Dask 如何读取这些图像块、组合图像块，并对每个图像块运行分布式边缘检测滤波器，以获得完整的边缘图像，如下所示：

让我们首先导入所有必需的库、模块和函数。你需要在系统上安装 dask 和 dask_image 库，以下代码才能运行。如果没有安装，请使用 pip 安装，如以下代码开头所示（已注释）：

```
# pip install dask, dask_image
from skimage.io import imread, imsave
from skimage.color import rgb2gray
import numpy as np
import matplotlib.pylab as plt
import dask_image.imread
import dask.array
import dask_image.ndfilters
import os, glob
from IPython.display import display
```

实现以下函数，以创建垂直和水平分割，将图像划分为不重叠的图块（默认为 2x2=4 张图像）。然后，它将这些文件保存到同一文件夹中，对应的分区文件名为“part” + 分区编号后缀附加到原始文件名。该函数接受一个可选参数 plot，如果设置为真，则绘制分区图像，如下所示：

```
def partion_image(imgfile, n_h=2, n_w=2, plot=True):
    im = imread(imgfile)
    h, w, _ = im.shape

    h_s, w_s = h // n_h, w // n_w
    k = 0
    for i in range(n_h):
        for j in range(n_w):
            imsave(imgfile[:-4] + '_part_{:03d}'.format(k) + imgfile[-4:],
                   im[i*h_s:(i+1)*h_s, j*w_s:(j+1)*w_s, :])
            k += 1
    if plot:
        k = 0
        plt.figure(figsize=(20,16))
        plt.subplots_adjust(0,0,1,1,0.05,0.05)
        for i in range(n_h):
            for j in range(n_w):
                im = plt.imread(imgfile[:-4] + '_part_{:03d}'.format(k) + imgfile[-4:])
                plt.subplot(n_h, n_w, k+1), plt.imshow(im), plt.title('image part-{}'.format(k+1), size=20)
                k += 1
        plt.show()
```

```
# 绘制图像
def plot_image(image):
    plt.figure(figsize=(20,20))
    plt.imshow(image, cmap='gray')
    plt.show()
```

调用前面的函数，从一张大型宇航员图像（分辨率为 4200 x 3300）创建图像块，该图像来自 NASA 的公共图像档案 *Apollo 11*，如下所示：

```
imgfile = 'images/Img_04_22.png'
partion_image(imgfile)
```

默认情况下，它会绘制图像块，如下图所示：

![](img/153f6c46a9f2922da974216665473a78_620_0.png)

前面的函数创建了四个分区文件，命名为 ...，放入 images 文件夹中。

现在，使用文件名模式 part，使用 dask_image 的 imread() 函数读取所有图像块，如下所示：

```
filename_pattern = os.path.join('./', imgfile[:-4] + '_part_*' + imgfile[-4:])
partitioned_images = dask_image.imread.imread(filename_pattern)
print(partitioned_images)
```

```
dask.arrayshape=(4, 1650, 2100, 3), dtype=uint8, chunksize=(1, 1650, 2100, 3), chunktype=numpy.ndarray>
```

从前面的输出可以看出，它创建了一个 *shape*=(4, 1650, 2100, 3) 的 dask 数组。这意味着它包含四个图像帧，每个帧有 1650 (=3300/4) 行、2100 (=4200/4) 列和三个颜色通道。

将 RGB 图像块转换为灰度图像块。

将函数应用于多个图像或 dask 块的语法是相同的，这就是为什么 skimage.colors 中的 rgb2gray() 函数可以直接应用于 dask 图像块，无需任何更改。

绘制获得的第一个灰度图像块；注意 dask 能够使用现有的 scikit-image 函数将图像块转换为灰度。

前面的输出显示了网络的架构。

接下来，让我们使用 open() 函数读取有雾的输入图像（从飞机上拍摄的陆地），如下所示：

```
im_path = "images/Img_04_28.jpg"
im = Image.open(im_path)
h, w = im.size
print(h, w)
# 1600 1200
```

准备图像以作为深度神经网络模型的输入；使用 torchvision.transforms 模块中的 ToTensor() 将图像转换为张量对象。

使用输入图像在模型上运行前向传播（如果你使用 GPU，可以使用 cuda() 方法以获得更好的性能）。

使用以下代码块将获得的输出转换为 PIL 图像：

```
imt = ToTensor()(im)
imt = Variable(imt).view(1, -1, w, h)
#im = im.cuda()
with torch.no_grad():
    imt = net(imt)
    out = torch.clamp(imt, 0., 1.)
    out = out.cpu()
```

```
out = out.data[0]
out = ToPILImage()(out)
```

1600 1200

使用深度学习模型可视化输入的模糊图像和输出的去雾图像，如下所示：

```
plt.figure(figsize=(20,10))
plt.subplot(121), plot_image(im, 'hazed input')
plt.subplot(122), plot_image(out, 'de-hazed output')
plt.tight_layout()
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_616_0.png)

```
)
(relu): PReLU(num_parameters=1)
)
(res10): ResidualBlock(
  (conv1): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
  )
  (conv2): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
  )
  (relu): PReLU(num_parameters=1)
)
(res11): ResidualBlock(
  (conv1): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
  )
  (conv2): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
  )
  (relu): PReLU(num_parameters=1)
)
(res12): ResidualBlock(
  (conv1): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
  )
  (conv2): ConvLayer(
    (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
    (conv2d): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1))
  )
  (relu): PReLU(num_parameters=1)
)
)
(convd16x): UpsampleConvLayer(
  (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
  (conv2d): ConvTranspose2d(256, 128, kernel_size=(3, 3), stride=(2, 2))
)
(convd8x): UpsampleConvLayer(
  (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
  (conv2d): ConvTranspose2d(128, 64, kernel_size=(3, 3), stride=(2, 2))
)
(convd4x): UpsampleConvLayer(
  (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
  (conv2d): ConvTranspose2d(64, 32, kernel_size=(3, 3), stride=(2, 2))
)
(convd2x): UpsampleConvLayer(
  (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
  (conv2d): ConvTranspose2d(32, 16, kernel_size=(3, 3), stride=(2, 2))
)
(conv_output): ConvLayer(
  (reflection_pad): ReflectionPad2d((1, 1, 1, 1))
  (conv2d): Conv2d(16, 3, kernel_size=(3, 3), stride=(1, 1))
)
(relu): LeakyReLU(negative_slope=0.2)
)
```

以下是一个**易并行问题**的示例：

```python
result = (rgb2gray(partitioned_images))
print(result.shape)
plot_image(result[0])
```

(4, 1650, 2100)

![](img/153f6c46a9f2922da974216665473a78_622_0.png)

现在，使用以下代码片段，通过`dask.array.block()`函数，从图像块创建合并后的图像。

按如下方式绘制合并后的图像：

```python
data = [result[i, ...] for i in range(result.shape[0])]
data = [data[i:i+2] for i in range(0, len(data), 2)]
combined_image = dask.array.block(data)
print(combined_image.shape)
plot_image(combined_image)
```

(3300, 4200)

![](img/153f6c46a9f2922da974216665473a78_623_0.png)

使用分布式sobel滤波器检测合并图像中的边缘。

让我们通过以下几行代码，可视化dask如何为每个块自动创建计算图：

```python
edges = dask_image.ndfilters.sobel(combined_image)
print(edges)
display(edges.visualize())
```

```
dask.array<_trim, shape=(3300, 4200), dtype=float64, chunksize=(1650, 2100), chunktype=numpy.ndarray>
```

![](img/153f6c46a9f2922da974216665473a78_624_0.png)

上图显示了前述流程的流程图（dask计算图）。很明显，许多步骤可以并行执行。

最后，将输出图像的像素值裁剪到[0,1]范围内，并按如下方式绘制边缘输出图像：

```python
edges = np.clip(edges, 0, 1)
plot_image(edges)
```

![](img/153f6c46a9f2922da974216665473a78_625_0.png)

## 总结

在本章中，我们专注于解决图像增强方面的许多额外问题。至此，你应该能够应用不同类型的霍夫变换来检测图像中的直线/圆形/形状，并使用不同的Python库（如scikit-image）通过图像金字塔混合图像。我们还介绍了基于深度学习的高级图像增强/修复技术，如夜间图像增强、去雾和图像超分辨率。在下一章中，我们将讨论如何解决一些流行的人脸图像处理问题，如人脸检测、解析和识别。

## 问题

使用opencv-python实现基于**加权最小二乘**滤波器的视差图滤波器，以优化本章中使用的立体图像在半遮挡区域和均匀区域的视差图结果。输出应如下所示：

![](img/153f6c46a9f2922da974216665473a78_627_0.png)

使用圆形霍夫变换统计下图中的血细胞数量。你应该得到一个类似下图的结果。注意，存在一些误报（一些不对应血细胞的空心圆）和漏报（一些血细胞未被检测到）。调整圆形霍夫变换的参数以提高检测器的准确率/精确率/召回率。输出应如下所示：

![](img/153f6c46a9f2922da974216665473a78_628_0.png)

## 关键术语

广义霍夫变换、分布式图像处理、深度学习、CNN、SRGAN、金字塔、视差、HDR

### 参考文献

- https://faroit.com/keras-docs/1.2.0/
- https://www.tensorflow.org/api_docs/python/
- https://pytorch.org/docs/stable/index.html
- https://github.com/MIVRC/PFFNet-PyTorch
- https://arxiv.org/pdf/1810.02283.pdf
- http://docs.dask.org/_/downloads/en/stable/pdf/
- https://arxiv.org/pdf/1810.02283.pdf
- https://arxiv.org/pdf/1609.04802.pdf
- https://github.com/krasserm/super-resolution
- https://www.researchgate.net/publication/316202410_Application_of_Biomedical_Image_Processing_in_Blood_Cell_C
- https://github.com/adl1995/generalised-hough-transform
- https://github.com/Lvfeifan/MBLLEN/
- https://www.nasa.gov/apollo11-gallery

# 第7章

## 人脸图像处理

### 简介

**人脸图像处理**是指一个专门研究和分析人脸信息的领域。人脸是计算机需要处理的最重要的对象类别之一。因此，在过去几十年里，人脸图像的自动处理和识别引起了相当大的关注。在本章中，我们将尝试解决一些基本问题，如人脸检测和面部特征（关键点）检测，然后在此基础上解决一些流行问题，如人脸变形、换脸和人脸解析。我们还将尝试使用预训练的深度学习模型解决年龄/性别检测问题，并开始使用经典的机器学习模型处理人脸识别问题。我们将学习如何使用dlib（基于预训练HOG的模型）、MCTNN以及scikit-learn中的机器学习模型和Keras中的预训练深度学习模型等库。此外，我们还将学习如何使用Microsoft认知视觉API进行人脸检测/识别。

### 结构

本章组织如下：

- 目标
- 问题
- 使用dlib、scipy.spatial和opencv-python进行人脸变形
- 使用深度学习模型进行面部关键点检测
- 使用Keras进行面部关键点检测
- 使用MTCNN进行面部关键点检测
- 换脸实现
- 人脸解析实现
- 使用FisherFaces进行人脸识别
- 使用Microsoft认知视觉API进行人脸检测和识别

## 总结

## 问题

## 关键术语

### 参考文献

### 目标

学习本章后，你应该能够

- 应用带有逆向变形的仿射和非线性变换
- 使用单应性变换投影图像
- 实现人脸变形、换脸和解析等图像处理技术

## 问题

### 使用dlib、scipy.spatial和opencv-python进行人脸变形

人脸变形的目标是找到图像中两张人脸的平均值。它不是两张人脸图像的平均，而是一张平均脸的图像。首先想到的可能是一个两步过程，如下所示：

全局对齐两张人脸图像（使用仿射变换进行变形）

然后，进行交叉溶解（使用alpha混合对图像进行线性组合）以创建输出图像

然而，这通常行不通。我们可以采用（局部）特征匹配。例如，为了执行人脸变形，匹配可以在关键点之间进行，如鼻子对鼻子、眼睛对眼睛等——这是一种局部（非参数）变形。以下是使用网格变形算法实现人脸变形的步骤：

定义对应点：人脸变形算法使用一组两张脸共有的特征点将源脸变换为目标脸，这些点可以为每张脸手动创建（或使用面部特征检测自动生成的面部关键点）。你需要找到要对齐的脸之间的点对应关系（例如，使用两张脸中关键点的相同顺序，以一致的方式标记特征点）。

德劳内三角剖分：你需要提供用于变形的点的三角剖分。德劳内三角剖分不会输出非常细长的三角形；因此，该算法通常被使用。在任一点集上计算德劳内三角剖分（不是两个点集，并且在整个变形过程中三角剖分必须相同）。

计算中间（变形后的）脸：在计算整个变形序列之前，先计算源图像和目标图像的中间脸。这涉及计算平均形状（即两张脸中每个关键点位置的平均值），如下所示：

计算变形图像M中特征点的位置。对于源图像中的每个三角形，计算将该三角形的三个角映射到变形图像中对应三角形角点的仿射变换，然后使用刚刚计算的仿射变换将三角形内的所有像素变换到变形图像中。

最后，对这两张图像进行alpha混合，这就是你最终的变形图像。

按照以下步骤实现人脸变形：

首先导入所有需要的库，如下所示：from scipy.spatial import Delaunay
from skimage.io import imread
import scipy.misc
import cv2
import dlib
import numpy as np
from matplotlib import pyplot as plt

使用 dlib 库的人脸检测器和形状预测器，通过实现函数 `extract_landmarks`，可以从人脸中自动计算面部特征点。该函数接受输入图像、一个指示是否添加边界点的布尔标志，以及 dlib 库的 `shape_predictor` 模型路径（即序列化的预训练面部特征点提取器模型的 `.dat` 文件路径）。它使用 dlib 的 `shape_predictor()` 函数（其内部使用了一组回归树集成）来估计从给定检测到的人脸中映射到面部结构/关键点（特征点）的 68 个 (x, y) 坐标的位置，并返回特征点。从人脸中提取的特征点如下图所示：

![](img/153f6c46a9f2922da974216665473a78_641_0.png)

```python
# 使用 dlib 查找 68 个面部特征点
def extract_landmarks(img, add_boundary_points=True,
                      predictor_path='models/shape_predictor_68_face_landmarks.dat'):
    detector = dlib.get_frontal_face_detector()
    predictor = dlib.shape_predictor(predictor_path)
    try:
        # points = stasm.search_single(cv2.cvtColor(img, cv2.COLOR_BGR2GRAY))
        dets = detector(img, 1)
        points = np.zeros((68, 2))
        for k, d in enumerate(dets):
            print("Detection {}: Left: {} Top: {} Right: {} Bottom: {}".format(
                k, d.left(), d.top(), d.right(), d.bottom()))
            # 获取框 d 中人脸的特征点/部分。
            shape = predictor(img, d)
            for i in range(68):
                points[i, 0] = shape.part(i).x
                points[i, 1] = shape.part(i).y
    except Exception as e:
        print('Failed finding face points: ', e)
        return []
    points = points.astype(np.int32)
    return points
```

使用上述函数分别提取源人脸图像和目标人脸图像的特征点，如下所示：

```python
src_path = 'images/Img_02_04.jpg'
dst_path = 'images/Img_02_05.jpg'

src_img = imread(src_path)
dst_img = imread(dst_path)
src_points = extract_landmarks(src_img)
dst_points = extract_landmarks(dst_img)
```

Detection 0: Left: -31 Top: 43 Right: 216 Bottom: 266
Detection 0: Left: 35 Top: 98 Right: 221 Bottom: 284

使用以下函数计算两组点（像素）和两张图像的 alpha 混合：

```python
def weighted_average_points(start_points, end_points, percent=0.5):
    if percent <= 0:
        return end_points
    elif percent >= 1:
        return start_points
    else:
        return np.asarray(start_points*percent + end_points*(1-percent), np.int32)
```

实现以下函数 `bilinear_interpolate()`，对每个图像通道进行插值，如下所示：

```python
def bilinear_interpolate(img, coords):
    int_coords = np.int32(coords)
    xo, yo = int_coords
    dx, dy = coords - int_coords

    # 4 个相邻像素
    q11 = img[yo, xo]
    q21 = img[yo, xo+1]
    q12 = img[yo+1, xo]
    q22 = img[yo+1, xo+1]

    btm = q21.T * dx + q11.T * (1 - dx)
    top = q22.T * dx + q12.T * (1 - dx)
    inter_pixel = top * dy + btm * (1 - dy)

    return inter_pixel.T
```

实现函数 `get_grid_coordinates()`，以生成输入点感兴趣区域（ROI）内所有可能的 (x, y) 网格坐标数组，如下所示：

```python
def get_grid_coordinates(points):
    xmin = np.min(points[:, 0])
    xmax = np.max(points[:, 0]) + 1
    ymin = np.min(points[:, 1])
    ymax = np.max(points[:, 1]) + 1
    return np.asarray([(x, y) for y in range(ymin, ymax)
                       for x in range(xmin, xmax)], np.uint32)
```

实现函数 `process_warp()`，仅在结果图像（`result_img`）的 ROI 内对来自 `src_img` 的每个三角形进行变形，如下所示：

```python
def process_warp(src_img, result_img, tri_affines, dst_points, delaunay):
    roi_coords = get_grid_coordinates(dst_points)
    # 顶点的索引。如果像素不在任何三角形内，则为 -1
    roi_tri_indices = delaunay.find_simplex(roi_coords)

    for simplex_index in range(len(delaunay.simplices)):
        coords = roi_coords[roi_tri_indices == simplex_index]
        num_coords = len(coords)
        out_coords = np.dot(tri_affines[simplex_index], np.vstack((coords.T,
                                                                   np.ones(num_coords))))
        x, y = coords.T
        result_img[y, x] = bilinear_interpolate(src_img, out_coords)
    return None
```

实现 Python 生成器函数 `gen_triangular_affine_matrices()`，以计算从 `dest_points` 到 `src_points` 的每个三角形顶点 (x, y) 的仿射变换矩阵，如下所示：

```python
def get_triangular_affine_matrices(vertices, src_points, dest_points):
    ones = [1, 1, 1]
    for tri_indices in vertices:
        src_tri = np.vstack((src_points[tri_indices, :].T, ones))
        dst_tri = np.vstack((dest_points[tri_indices, :].T, ones))
        mat = np.dot(src_tri, np.linalg.inv(dst_tri))[:2, :]
        yield mat
```

现在，实现函数 `warp_image()`，该函数接受源/目标图像和相应的控制点，并使用定义的函数计算变形后的输出图像以及控制点（面部特征点）的相应 Delaunay 三角剖分，如下所示：

```python
def warp_image(src_img, src_points, dest_points, dest_shape,
               dtype=np.uint8):
    num_chans = 3
    src_img = src_img[:, :, :3]
    rows, cols = dest_shape[:2]
    result_img = np.zeros((rows, cols, num_chans), dtype)
    delaunay = Delaunay(dest_points)
    tri_affines = np.asarray(list(get_triangular_affine_matrices(delaunay.simplices, src_points, dest_points)))
    process_warp(src_img, result_img, tri_affines, dest_points, delaunay)
    return result_img, delaunay
```

如果绘制源人脸图像和目标人脸图像以及面部特征点（由形状预测器预测），你将得到如下所示的图形：

```python
fig = plt.figure(figsize=(20,10))
plt.subplot(121)
plt.imshow(src_img)
for i in range(68):
    plt.plot(src_points[i,0], src_points[i,1], 'r.', markersize=20)
plt.title('Source image', size=20)
plt.axis('off')
plt.subplot(122)
plt.imshow(dst_img)
for i in range(68):
    plt.plot(dst_points[i,0], dst_points[i,1], 'g.', markersize=20)
plt.title('Destination image', size=20)
plt.axis('off')
plt.suptitle('Facial Landmarks computed for the images', size=30)
fig.subplots_adjust(wspace=0.01, left=0.1, right=0.9)
plt.show()
```

下图显示了为图像计算的面部特征点：

## 为图像计算的面部特征点

![](img/153f6c46a9f2922da974216665473a78_647_0.png)

![](img/153f6c46a9f2922da974216665473a78_647_1.png)

最后，计算具有递增 alpha 值（从 0 到 1）的变形图像，以获得具有不同混合比例的变形图像，并对其进行动画处理，以观察从源图像到目标图像的平滑过渡，如下所示：

```python
fig = plt.figure(figsize=(20,20))
# 生成变形帧！
i = 1
for percent in np.linspace(1, 0, 9):
    points = weighted_average_points(src_points, dst_points, percent)
    src_face, src_d = warp_image(src_img, src_points, points, size)
    end_face, end_d = warp_image(dst_img, dst_points, points, size)
    average_face = weighted_average(src_face, end_face, percent)
    average_face = alpha_image(average_face, points) if alpha else average_face

    plt.subplot(3, 3, i)
    plt.imshow(average_face)
    plt.title('alpha=' + str(percent), size=20)
    plt.axis('off')
    i += 1
plt.suptitle('Face morphing', size=30)
fig.subplots_adjust(top=0.92, bottom=0, left=0.075, right=0.925,
                    wspace=0.01, hspace=0.05)
plt.show()
```

下图显示了设置不同 alpha 值的人脸变形效果：

## 人脸变形

![](img/153f6c46a9f2922da974216665473a78_649_0.png)

![](img/153f6c46a9f2922da974216665473a78_649_1.png)

![](img/153f6c46a9f2922da974216665473a78_649_2.png)

![](img/153f6c46a9f2922da974216665473a78_649_3.png)

![](img/153f6c46a9f2922da974216665473a78_649_4.png)

![](img/153f6c46a9f2922da974216665473a78_649_5.png)

![](img/153f6c46a9f2922da974216665473a78_649_6.png)

![](img/153f6c46a9f2922da974216665473a78_649_7.png)

![](img/153f6c46a9f2922da974216665473a78_649_8.png)

运行以下代码，以使用 Delaunay 三角剖分获得的三角形（以面部特征点作为三角形的顶点）来可视化人脸：

```python
fig = plt.figure(figsize=(20,10))
plt.subplot(121)
```

## 图像的德劳内三角剖分

```python
plt.imshow(src_img)
plt.triplot(src_points[:,0], src_points[:,1], src_d.simplices.copy())
plt.plot(src_points[:,0], src_points[:,1], 'o', color='red')
```

```python
plt.title('Source image', size=20)
plt.axis('off')
plt.subplot(122)
plt.imshow(dst_img)
plt.triplot(dst_points[:,0], dst_points[:,1], end_d.simplices.copy())
plt.plot(dst_points[:,0], dst_points[:,1], 'o')
plt.title('Destination image', size=20)
plt.axis('off')
plt.suptitle('Delaunay triangulation of the images', size=30)
fig.subplots_adjust(wspace=0.01, left=0.1, right=0.9)
plt.show()
```

![](img/153f6c46a9f2922da974216665473a78_650_0.png)

![](img/153f6c46a9f2922da974216665473a78_650_1.png)

## 使用深度学习模型进行面部关键点检测

面部关键点是用于标记/识别关键面部属性以及定位/表示面部显著区域（如左/右眼、左/右眉毛、鼻子、嘴巴和下颌线）的关键点/特征。它们已成功应用于人脸对齐、头部姿态估计、人脸交换、眨眼检测等众多领域。在上一个问题中，我们使用了形状预测器来提取面部关键点。在本问题中，我们将使用深度学习（预训练）模型进行面部关键点检测，首先使用 Keras，然后使用 MTCNN 库。

## 使用 Keras 进行面部关键点检测

在本节中，我们将使用一个预训练的 MobileNet 模型来定位面部关键点。该模型由 Junhwan Jang 创建；它在关键点数据集上进行了训练（详情可在他的 GitHub 上找到）。你需要从以下 GitHub 仓库下载（Keras）预训练模型权重文件：

下载模型并将其保存到模型文件夹，记住模型的路径。

按照以下步骤使用预训练模型检测面部关键点：

首先，按如下方式导入所需的库：

```python
import numpy as np
import matplotlib.pylab as plt
import tensorflow as tf
from keras.models import load_model
from keras.utils.generic_utils import custom_object_scope
from keras import backend as K
import cv2
```

一个深度 Mobile Net 神经网络在带标签的面部关键点数据集上进行了训练。预测关键点位置的问题被表述为一个回归问题，使用了 Adam 优化器、MAPE 评估指标，并使用平滑 L1 损失作为损失函数，该损失函数通过 Huber 损失实现。

平滑损失结合了损失函数的优点（对于较大的 x 值具有稳定的梯度，并且在 x 较小时更新过程中的振荡更少）。定义 Huber 损失函数，其形式如下图所示：

### Huber 损失

$$L_{\delta}(x) = \begin{cases} \frac{1}{2}x^2 & \text{for } |x| \leq \delta, \\ \delta(|x| - \frac{1}{2}\delta), & \text{otherwise.} \end{cases}$$

![](img/153f6c46a9f2922da974216665473a78_653_0.png)

```python
huber_delta = 0.5

def smoothL1(y_true, y_pred):
    x = K.abs(y_true - y_pred)
    x = K.switch(x < huber_delta, 0.5 * x ** 2, huber_delta * (x - 0.5 * huber_delta))
    return K.sum(x)
```

定义用于损失函数中不同关键点位置的权重。注意，权重数组被定义为一个大小为 68x2=136 的扁平一维数组，对应于 68 个关键点中每个点的 (x,y) 位置。定义 `mask_weights()` 函数，为不同的关键点分配权重，表示每个关键点预测误差的关键程度，如下所示：

```python
weights = np.empty((136,))
# Outer: Brows: Nose: Eyes: Mouth (0.5 : 1 : 2 : 3 : 1)
weights[0:33] = 0.5
weights[33:53] = 1
weights[53:71] = 2
weights[71:95] = 3
weights[95:] = 1
def mask_weights(y_true, y_pred):
    x = K.abs(y_true - y_pred) * weights
    return K.sum(x)
```

使用 `K.relu()` 函数（文档描述如下）定义激活函数 `relu6()`，其饱和阈值为 6。

```python
tf.keras.backend.relu(x, alpha=0.0, max_value=None, threshold=0)
```

修正线性单元。使用默认值时，它逐元素返回 `max(x, 0)`。该函数如下图所示：

### (Leaky) RELU

$$f(x) = \begin{cases} \text{max\_value}, & x \ge \text{max\_value} \\ x, & \text{threshold} \le x \le \text{max\_value} \\ \text{alpha}*(x-\text{threshold}), & \text{otherwise} \end{cases}$$

![](img/153f6c46a9f2922da974216665473a78_656_0.png)

```python
def relu6(x):
    return K.relu(x, max_value=6)
```

最后，加载预训练模型，读取输入的人脸图像，将其转换为灰度图，并通过在模型上运行前向传播来预测输入人脸中的关键点。返回的关键点位置预测需要重塑为 (68x2) 数组，对应于 68 个关键点的 (x,y) 位置，如下所示：

```python
model = "models/Mobilenet_v1.hdf5"
image_color = cv2.resize(cv2.imread('images/Img_02_04.jpg'), (64, 64))
image_gray = cv2.cvtColor(image_color, cv2.COLOR_BGR2GRAY)
w, h = image_gray.shape
```

```python
with custom_object_scope({'smoothL1': smoothL1, 'relu6': relu6,
'mask_weights': mask_weights, 'tf': tf}):
    sess = load_model(model)
    predictions = sess.predict_on_batch(np.reshape(image_gray, (1, w, h,
    1)))
# Convert predictions to landmarks.
marks = np.array(predictions).flatten()
marks = np.reshape(marks, (-1, 2))
print(marks.shape)
```

```
# (68, 2)
```

现在，使用 `cv2.circle()` 函数用不同的颜色绘制不同的面部关键点，并使用 `matplotlib.pylab` 的 `imshow()` 绘制输入/输出图像，如下所示：

```python
image = image_color.copy()
plt.figure(figsize=(10,5))
plt.subplot(121), plt.imshow(cv2.cvtColor(image,
cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('Original image',
size=20)
for mark in marks[:17]:
    cv2.circle(image, (int(w*mark[0]), int(h*mark[1])), 1, (0,0, 255), -1,
    cv2.LINE_AA)
for mark in marks[17:27]:
    cv2.circle(image, (int(w*mark[0]), int(h*mark[1])), 1, (255,255, 0), -1,
    cv2.LINE_AA)
for mark in marks[27:31]:
    cv2.circle(image, (int(w*mark[0]), int(h*mark[1])), 1, (0,255, 0), -1, cv2.LINE_AA)
for mark in marks[31:36]:
    cv2.circle(image, (int(w*mark[0]), int(h*mark[1])), 1, (0,255, 255), -1, cv2.LINE_AA)
for mark in marks[36:48]:
    cv2.circle(image, (int(w*mark[0]), int(h*mark[1])), 1, (255,255, 255), -1, cv2.LINE_AA)
for mark in marks[48:]:
    cv2.circle(image, (int(w*mark[0]), int(h*mark[1])), 1, (255,0, 255), -1, cv2.LINE_AA)
plt.subplot(122), plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB)), plt.axis('off'), plt.title('Detected Facial Landmarks', size=20)
plt.show()
```

你应该得到一个类似于下图的图形：

![](img/153f6c46a9f2922da974216665473a78_658_0.png)

## 使用 MTCNN 进行面部关键点检测

现在，让我们使用多任务级联卷积网络（MTCNN）模型进行人脸检测。这也是一个深度学习模型，但该模型包含三个卷积网络（P-Net、R-Net 和 O-Net）。

同样，首先按如下方式导入所有必需的库：

```python
from mtcnn import MTCNN
import cv2
from skimage.draw import rectangle_perimeter
import matplotlib.pylab as plt
```

读取输入图像并将其转换为灰度图。MTCNN 接口非常简单——我们只需要用 `MTCNN()` 函数实例化一个检测器对象，并调用其 `detect_faces()` 方法。从以下代码的输出可以看出，它返回图像中检测到的人脸的边界框，以及面部关键点（眼睛、鼻子和嘴巴）的位置：

```python
img = cv2.cvtColor(cv2.imread("images/Img_02_04.jpg"),
cv2.COLOR_BGR2RGB)
detector = MTCNN()
res = detector.detect_faces(img)
print(res)
```

```
[{'box': [12, 12, 214, 275], 'confidence': 1.0, 'keypoints': {'left_eye': (60, 110), 'right_eye': (161, 112), 'nose': (105, 137), 'mouth_left': (65, 204), 'mouth_right': (155, 208)}}]
```

最后，使用 `skimage.draw.rectangle_perimeter()` 函数在检测到的人脸周围绘制边界框，并在人脸图像上绘制提取的面部关键点，如下所示：

```python
plt.figure(figsize=(5,8))
box = res[0]['box']
rr, cc = rectangle_perimeter(box[0:2][::-1], end=box[2:4][::-1], shape=img.shape)
for k in range(-2,2):
    img[rr+k, cc+k] = np.array([255,0,0])
kp = res[0]['keypoints']
plt.plot(kp['left_eye'][0], kp['left_eye'][1], 'co', markersize=12, label='left_eye')
plt.plot(kp['right_eye'][0], kp['right_eye'][1], 'bo', markersize=12, label='right_eye')
plt.plot(kp['nose'][0], kp['nose'][1], 'go', markersize=12, label='nose')
plt.plot(kp['mouth_left'][0], kp['mouth_left'][1], 'mo', markersize=12, label='mouth_left')
plt.plot(kp['mouth_right'][0], kp['mouth_right'][1], 'mo', markersize=12, label='mouth_right')
plt.imshow(img)
plt.legend(loc='best')
plt.axis('off')
plt.title('Facial keypoints with MTCNN', size=20)
```

## 使用MTCNN进行面部关键点检测

![](img/153f6c46a9f2922da974216665473a78_661_0.png)

## 人脸交换的实现

人脸交换是指自动替换照片中的面孔；它将一个人的面部某些部分与另一个人的面部其他部分结合，形成一张新的人脸图像。它可以被视为另一种类型的人脸融合技术。在本节中，我们将再次使用面部地标特征以及单应性变换来创建一个人脸交换滤镜（Snapchat中流行的一种滤镜）。你需要按照以下步骤来实现人脸交换：

首先，像往常一样，使用以下代码导入所有需要的库：

```python
import cv2
import dlib
import numpy as np
import matplotlib.pylab as plt
import imutils
```

使用正面人脸检测器从输入的人脸图像（待交换的）中检测人脸边界框，然后使用形状预测器从每张输入图像中提取68个面部地标。请注意，我们将使用除下颌线（关键点17:68）之外的所有地标点。定义其他常量（羽化量、颜色校正模糊度），以便稍后融合两张人脸，如下所示：

```python
predictor_path = "models/shape_predictor_68_face_landmarks.dat"
detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor(predictor_path)

feather_amount = 11

color_correction_blur = 0.5

# 68 keypoints indices 0:68
# RIGHT_BROW_POINTS 17:22 # LEFT_BROW_POINTS 22:27 # NOSE_POINTS 27:36
# RIGHT_EYE_POINTS 36:42 # LEFT_EYE_POINTS 42:48 # MOUTH_POINTS 48:68

keypoints = list(range(17,68))
left_eye_points, right_eye_points = list(range(42,48)), list(range(36,42))
```

定义以下函数，用于在给定图像上围绕给定点集绘制指定颜色的凸包，如下所示：

```python
def draw_convex_hull(im, points, color):
    points = cv2.convexHull(points)
    cv2.fillConvexPoly(im, points, color=color)
```

定义以下函数，用于通过形状预测器返回给定图像的面部地标，如下所示：

```python
def get_landmarks(img):
    rects = detector(img, 0)
    if len(rects) == 0:
        return -1
    return np.array([[p.x, p.y] for p in predictor(img, rects[0]).parts()])
```

定义以下函数，该函数根据人脸图像及其地标返回人脸掩码。它所做的就是在地标周围绘制一个填充的凸包（用白色填充），平滑该区域，然后返回，如下所示：

```python
def get_face_mask(im, landmarks):
    im = np.zeros(im.shape[:2], dtype=np.float64)
    for group in [keypoints]:
        draw_convex_hull(im, landmarks[group], color=1)
    im = np.array([im, im, im]).transpose((1, 2, 0))
    im = cv2.GaussianBlur(im, (feather_amount, feather_amount), 0) > 0
    im = im * 1.0
    im = cv2.GaussianBlur(im, (feather_amount, feather_amount), 0)
    return im
```

定义以下函数，用于校正变形后的第二张人脸的颜色，给定第一张人脸及其地标。它使用第一张图像中眼睛平均颜色差异的范数来计算模糊量。变形后的第二张人脸的颜色被校正以匹配第一张人脸的颜色，如下所示：

```python
def correct_colours(im1, im2, landmarks1):
    mean_left = np.mean(landmarks1[left_eye_points], axis=0)
    mean_right = np.mean(landmarks1[right_eye_points], axis=0)
    blur_amount = color_correction_blur * np.linalg.norm(mean_left - mean_right)
    blur_amount = int(blur_amount)
    if blur_amount % 2 == 0: # make the blur kernel size odd
        blur_amount += 1
    im1_blur = cv2.GaussianBlur(im1, (blur_amount, blur_amount), 0)

    im2_blur = cv2.GaussianBlur(im2, (blur_amount, blur_amount), 0)
    # avoid division errors
    im2_blur += (128 * (im2_blur <= 1.0)).astype(im2_blur.dtype)
    return (im2.astype(np.float64) * im1_blur.astype(np.float64) / im2_blur.astype(np.float64))
```

定义以下函数，用于在输入图像上绘制地标，给定为图像提取的地标，使用cv.circle()和imshow()，如下所示：

```python
def plot_image_landmarks(img, img_landmarks, swap_img, swap_img_landmarks):
    img = img.copy()
    for mark in img_landmarks.tolist():
        cv2.circle(img, (mark[0], mark[1]), 1, (0,0,255), 2, cv2.LINE_AA)
    swap_img = swap_img.copy()
    for mark in swap_img_landmarks.tolist():
        cv2.circle(swap_img, (mark[0], mark[1]), 1, (0,0,255), 2, cv2.LINE_AA)
    plt.figure(figsize=(15,10))
    plt.subplots_adjust(0,0,1,0.95,0.01,0.01)
    plt.subplot(121), plt.imshow(cv2.cvtColor(img,
cv2.COLOR_BGR2RGB)), plt.axis('off')
    plt.subplot(122), plt.imshow(cv2.cvtColor(swap_img.astype(np.uint8),
cv2.COLOR_BGR2RGB)), plt.axis('off')
    plt.suptitle('Facial landmarks computed for the faces to be
swapped (with dlib shape-predictor)', size=20)
    plt.show()
```

最后，使用前面定义的函数定义人脸交换滤镜。该函数接受两个人脸图像文件作为输入，第二张人脸将替换第一张人脸。首先，从人脸中提取地标并绘制出来。使用图像中的地标点，通过cv2.findHomography()函数（用于将第二张人脸投影到第一张人脸上）计算用于投影变换的单应性矩阵。计算第二张图像的人脸掩码并使用单应性矩阵进行变形。同时，使用单应性矩阵将第二张图像变形到第一张图像上。最后，使用掩码将第一张图像和变形后的第二张图像组合起来，并进行颜色校正，如下所示：

```python
def face_swap_filter(img_file, swap_img_file):
    img = imutils.resize(cv2.imread(img_file), width=400)
    swap_img = imutils.resize(cv2.imread(swap_img_file), width=400)

    img_landmarks = get_landmarks(cv2.cvtColor(img,
cv2.COLOR_BGR2GRAY))
    swap_img_landmarks = get_landmarks(cv2.cvtColor(swap_img,
cv2.COLOR_BGR2GRAY))

    plot_image_landmarks(img, img_landmarks, swap_img,
swap_img_landmarks)

    Hmat, status =
cv2.findHomography(swap_img_landmarks[keypoints],
img_landmarks[keypoints])

    mask = get_face_mask(swap_img, swap_img_landmarks)

    warped_mask = cv2.warpPerspective(mask, Hmat, (img.shape[1],
img.shape[0]))
    combined_mask = np.max([get_face_mask(img, img_landmarks),
warped_mask], axis=0)
    warped_swap = cv2.warpPerspective(swap_img, Hmat, (img.shape[1],
img.shape[0]))
    output_img = np.clip(img * (1.0 - combined_mask) +
warped_swap * combined_mask, 0
, 255)
    warped_corrected_swap = correct_colours(img, warped_swap,
img_landmarks)
    output_img_corrected = np.clip(img * (1.0 - combined_mask) +
warped_corrected_swap * combined_mask, 0, 255)

    return (output_img, output_img_corrected)
```

调用前面的函数并绘制输出图像，即第一张人脸被第二张人脸替换（颜色校正前后），如下所示：

```python
output_img, output_img_corrected = \
face_swap_filter('images/Img_02_07.jpg', 'images/Img_02_08.jpg')
plt.figure(figsize=(15,10))
plt.subplots_adjust(0,0,1,0.925,0.01,0.01)
plt.subplot(121), plt.imshow(cv2.cvtColor(output_img.astype(np.uint8), cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('Before color correction', size=15)
plt.subplot(122),
plt.imshow(cv2.cvtColor(output_img_corrected.astype(np.uint8), cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('After color correction', size=15)

plt.suptitle('Face Swapping Output', size=20)
plt.show()
```

下图显示了为待交换人脸计算的面部地标：

为待交换人脸计算的面部地标（使用dlib形状预测器）

![](img/153f6c46a9f2922da974216665473a78_669_0.png)

![](img/153f6c46a9f2922da974216665473a78_669_1.png)

人脸交换输出

颜色校正前

颜色校正后

![](img/153f6c46a9f2922da974216665473a78_669_2.png)

![](img/153f6c46a9f2922da974216665473a78_669_3.png)

## 人脸解析的实现

人脸解析从人脸图像中计算不同语义组件（例如，眼睛、嘴巴、头发等）的像素级标签图。给定一张输入人脸图像，人脸解析为每个语义组件分配一个像素级标签，例如，头发、面部皮肤、眼睛、鼻子、嘴巴等。在本节中，我们将学习如何使用一个名为BiSeNet的重新训练的深度学习模型来解决人脸解析问题。按照以下步骤实现人脸解析：

从以下链接下载预训练的BiSeNet模型权重（使用Keras训练并保存）和模型结构JSON文件：
https://github.com/shaoanlu/face_toolbox_keras/tree/fb472da7d6138845930bb86ca1993f5aaac6d78e/models/parser 和 。

使用以下代码块导入所有需要的库：

```python
import matplotlib.pylab as plt
from mtcnn import MTCNN
from skimage.io import imread
from skimage.draw import rectangle_perimeter
from skimage.util import crop
import tensorflow as tf
import json
from keras.models import model_from_json
```

from skimage.transform import resize
from skimage.color import rgb2gray
import cv2

from matplotlib.colors import ListedColormap

现在，分别从JSON模型和h5文件中加载JSON模型和权重，如下所示：

```python
with open("models/BiSeNet_keras.json", 'r') as json_file:
    model = json.load(json_file)
    model = model_from_json(model_json, custom_objects={"tf": tf})
    model.load_weights('models/BiSeNet_keras.h5')
```

定义以下函数来（z-score）归一化图像（假设像素值在[0,255]范围内），如下所示：

```python
def normalize_input(x, mean=(0.485, 0.456, 0.406), std=(0.229,
0.224, 0.225)):
    # x should be RGB with range [0, 255]
    return ((x / 255) - mean) / std
```

为标签设置颜色编码，并定义一个函数来显示带颜色编码的解析后人脸，如下所示：

```python
parsing_annos = [
    '0, background', '1, skin', '2, left eyebrow', '3, right eyebrow',
    '4, left eye', '5, right eye', '6, glasses', '7, left ear', '8, right ear',
    '9, earings',
    '10, nose', '11, mouth', '12, upper lip', '13, lower lip',
    '14, neck', '15, neck_l', '16, cloth', '17, hair', '18, hat'
]
```

```python
# https://matplotlib.org/tutorials/colors/colormap-manipulation.html
# https://stackoverflow.com/questions/14777066/matplotlib-discrete-colorbar
```

```python
def show_parsing_with_annos(img, f, ax):
#get discrete colormap
cmap = plt.get_cmap('gist_ncar', len(parsing_annos))
new_colors = cmap(np.linspace(0, 1, len(parsing_annos)))
new_colors[0, :] = np.array([0, 0, 0, 1.])
new_cmap = ListedColormap(new_colors)
# set limits .5 outside true range
mat = ax.matshow(img, cmap=new_cmap, vmin=-0.5, vmax=18.5)
#tell the colorbar to tick at integers
cbar = f.colorbar(mat, ticks=np.arange(0, len(parsing_annos)))
cbar.ax.set_yticklabels(parsing_annos)
ax.axis('off')
```

最后，使用人脸检测器从输入图像中检测人脸（假设输入图像中存在单个人脸），并在BiSeNet模型上运行前向传播以获取每个像素的语义标签。现在，对像素进行颜色编码并标注，以获得解析后的人脸作为输出，如下图所示：

```python
img = imread("images/Img_02_04.jpg")
h, w = img.shape[:2]
detector = MTCNN()
faces = detector.detect_faces(img)
```

```python
for face in faces:
    bb = face['box']
    face = crop(img,((bb[1],h-(bb[1]+bb[3])),(bb[0],w-(bb[0]+bb[2])),(0,0)))

    rr, cc = rectangle_perimeter((bb[1], bb[0]), extent=(bb[3], bb[2]),
                                shape=img.shape)
    for k in range(-1,2):
        img[rr+k, cc+k,:] = [255,0,0]
    # Preprocess input face for parser networks
    orig_h, orig_w = face.shape[:2]
    inp = 255*resize(face, (512,512))
    inp = normalize_input(inp)
    inp = inp[None, ...]
    # Parser networks forward pass
    # Do NOT use bilinear interp. which adds artifacts to the parsing map
    out = model.predict([inp])[0]
    parsing_map = out.argmax(axis=-1)
    parsing_map = cv2.resize(
        parsing_map.astype(np.uint8),
        (orig_w, orig_h),
        interpolation=cv2.INTER_NEAREST)
    f, (ax1, ax2) = plt.subplots(1, 2, figsize=(15,7))
    plt.subplots_adjust(0,0,1,0.95,0.01,0.01)
    ax1.imshow(img), ax1.axis('off'), ax1.set_title('original image',
                                                      size=20)
    show_parsing_with_annos(parsing_map, f, ax2), ax2.set_title('parsed face', size=20)
    plt.show()
```

## 原始图像

![](img/153f6c46a9f2922da974216665473a78_674_0.png)

# 解析后的人脸

![](img/153f6c46a9f2922da974216665473a78_674_1.png)

- 18. 帽子
- 17. 头发
- 16. 衣服
- 15. 颈部侧面
- 14. 脖子
- 13. 下唇
- 12. 上唇
- 11. 嘴巴
- 10. 鼻子
- 9. 耳环
- 8. 右耳
- 7. 左耳
- 6. 眼镜
- 5. 右眼
- 4. 左眼
- 3. 右眉
- 2. 左眉
- 1. 皮肤
- 0. 背景

## 使用FisherFaces进行人脸识别

**人脸识别**问题可以简单地表述如下：

给定一组标有个人身份的人脸图像（学习集）和一组来自同一人群的未标记人脸图像（测试集），识别测试图像中的每个人。在本节中，你将学习如何使用Fisher线性判别分析作为模式分类技术（一种机器学习方法）来解决人脸识别问题。在本书的下一部分，我们将讨论如何使用深度学习模型来解决人脸识别问题，以提高我们方法的准确性。

**Fisher线性判别**是特定类别方法的一个例子，其意义在于它试图塑造散度（方差），使其更可靠地用于分类。

这种方法选择*W*（决策超平面），使得类间散度与类内散度的比值最大化，如下图所示。

它试图找到（*C* – 1）个投影向量，按列排列成一个投影矩阵，其中C是类别数（此处为人或对象）。

# Fisher's LDA

类间散度矩阵

类内散度矩阵

$S_B = \sum_{i=1}^{c} N_i (\mu_i - \mu)(\mu_i - \mu)^T$

$S_W = \sum_{i=1}^{c} \sum_{x_k \in X_i} (x_k - \mu_i)(x_k - \mu_i)^T$

c = 类别数

$W_{opt} = \arg \max_{W} \frac{|W^T S_B W|}{|W^T S_W W|}$

$= [w_1 \ w_2 \ ... \ w_m]$

$S_B$和$S_W$的广义特征向量集

对应于$m$个最大的广义特征值

$\{\lambda_i | i = 1, 2, ..., m\}$，即，$S_B w_i = \lambda_i S_W w_i$，$i = 1, 2, ..., m$

![](img/153f6c46a9f2922da974216665473a78_676_0.png)

- 对于$c$个类别，可以将维度降低到1、2、3、...、$c-1$维
- 最多有$c-1$个不同的解特征值
- 因此可以投影到维度最多为$c-1$的子空间
- 将样本$x_i$投影到线性子空间$y_i = w_{opt}^T x_i$

![](img/153f6c46a9f2922da974216665473a78_676_1.png)

我们将使用Yale人脸数据库中的人脸图像作为输入人脸图像。你可以从以下链接下载数据集：它包含15个人的165张灰度图像。每个对象（人）有11张图像，每张对应不同的面部表情或配置，即，$w/no$和

首先，像往常一样，导入所有需要的库/模块和函数，如下所示：

```python
import cv2
import time
from sklearn.preprocessing import StandardScaler
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.neighbors import KNeighborsClassifier
```

```python
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, accuracy_score
```

首先，我们应该从输入图像中仅提取人脸（去除人脸周围的额外背景/空间）。

在这个问题中，我们将使用OpenCV预训练的HAAR级联分类器模型（使用haarcascade_frontalface_default.xml文件作为输入的CascadeClassifier()函数）从输入人脸图像中进行人脸检测/提取。

定义以下函数get_images_and_labels()，它接受一个输入参数作为人脸图像文件夹。它读取所有输入图像，除了扩展名为（它是重复的，用于任何图像编辑器进行可视化）。函数返回提取的人脸图像及其标签（对象）。使用以下代码块实现该函数：

```python
cascade_path = "models/haarcascade_frontalface_default.xml"
def get_images_and_labels(path):
    faceCascade = cv2.CascadeClassifier(cascade_path)
    image_paths = [os.path.join(path, f) for f in os.listdir(path) if f.startswith('subject') and not f.endswith('glasses.gif')]
    # images will contains face images
    images = np.zeros((15*11, 160*160))

    # labels will contains the label that is assigned to the image
    labels = []
    i = 0
```

```python
for image_path in image_paths:
    # Read the image and convert to grayscale
    image_pil = Image.open(image_path).convert('L')
    # Convert the image format into numpy array
    image = np.array(image_pil, 'uint8')
    # Get the label of the image
    nbr = int(os.path.split(image_path)[1].split(".")[0].replace("subject", ""))
    # Detect the face in the image
    faces = faceCascade.detectMultiScale(image)
    # If face is detected, append the face to images and the label to labels
    (x, y, w, h) = faces[0]
    images[i,:] = np.ravel(cv2.resize(image[y: y + h, x: x + w], (160,160)))
    labels.append(nbr)
    i += 1
# return the images list and labels list
return images, labels
images, labels = get_images_and_labels('images/yalefaces')
```

从165张输入人脸图像中随机选择64张，并使用以下代码片段显示它们：

```python
indices = np.random.choice(165, 64)
plt.figure(figsize=(20,20))

plt.gray()
plt.subplots_adjust(0,0,1,0.925,0.05,0.15)
for i in range(len(indices)):
```

plt.subplot(8,8,i+1), plt.imshow(np.reshape(images[indices[i], :], (160,160))), plt.axis('off')
plt.title(labels[indices[i]], size=20)
plt.suptitle('来自耶鲁人脸数据库的15个不同受试者的人脸', size=25)
plt.show()

![](img/153f6c46a9f2922da974216665473a78_679_0.png)

现在，让我们实现函数 `compute_fisherfaces()`，该函数接受一组训练和测试图像以及真实的标签。

该函数执行以下操作：

首先，使用 `sklearn` 中的 `LinearDiscriminantAnalysis()` 函数实例化一个 LDA 对象。

然后，在训练数据集（提供训练人脸图像和相应的类别标签）上训练 LDA 模型（使用 `fit()` 方法）（使用 `explained_variance_ratio` 查看模型对数据方差的解释程度）。

对于每个类别（受试者），绘制每个受试者的平均脸（Fisher脸）。

从训练和测试图像中提取 Fisher脸（LDA）特征。

使用 `sklearn.neighbors` 模块的 `KNeighborsClassifier()` 在训练人脸的 LDA 特征上训练一个 k-NN 分类器。然后，使用训练好的 k-NN 分类器预测测试数据集的类别（受试者），并使用测试人脸的真实标签计算预测准确率，如下所示：

```
def compute_fisheraces(X_train, X_test, y_train, y_test):

stamp = time.time()
```

```
print('Fitting data into LDA..')
lda = LinearDiscriminantAnalysis()
lda.fit(X_train, y_train)
print(lda.explained_variance_ratio_)
```

```
meanfaces, classes = lda.means_, lda.classes_
```

```
plt.figure(figsize=(20,12))
for i in range(15):
    plt.subplot(3,5,i+1), plt.imshow(np.reshape(meanfaces[i], (160,160))),
    plt.axis('off')
    plt.title(classes[i], size=20)
plt.suptitle('受试者的FisherFaces', size=25)
plt.show()
```

```
X_train = lda.transform(X_train)
X_test = lda.transform(X_test)
```

```
print('Data fitting into LDA finished.')
print('Training process finished in ' + str(round((time.time() - stamp), 5))+' seconds.')
```

```
cls = KNeighborsClassifier(n_neighbors=5)
cls.fit(X_train, y_train)
prediction = cls.predict(X_test)
print('Data prediction finished.')
print('Classification report\n'+classification_report(
    y_test, prediction
))
print(accuracy_score(y_test, prediction))
```

使用 `sklearn.preprocessing` 模块中的 `StandardScaler()` 对输入图像进行 z-score 标准化。

使用 `model_selection` 模块中的 `train_test_split()` 函数将人脸数据集分为两部分，其中 90% 的人脸用于训练数据集，10% 用于测试数据集，如下所示：

```
scaler = StandardScaler()
images = scaler.fit_transform(images)
X_train, X_test, y_train, y_test = train_test_split(images, labels,
test_size=0.1, stratify=labels, random_state=42)
```

调用前面的函数 `compute_fisherfaces()` 来提取 LDA 特征，在其上训练 k-NN 分类器，使用训练好的模型预测测试人脸的类别，并计算预测准确率，如下所示：

```
compute_fisheraces(X_train, X_test, y_train, y_test)
Fitting data into LDA..
[0.234745 0.17225883 0.12595579 0.08408923 0.06826283 0.05255275
0.05051213 0.04835622 0.04042571 0.03456516 0.03072084
0.0218708
0.01971916 0.01596556]
```

## 受试者的FisherFaces

![](img/153f6c46a9f2922da974216665473a78_683_0.png)

Data fitting into LDA finished.
Training process finished in 1.27172 seconds. Data prediction finished.
Classification report

| report |
| --- |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |
| report |

0.8823529411764706

从前面的输出可以看出，对于具有15个受试者的人脸数据集，提取的特征维度为14 = 15-1（最优投影超平面的维度最多为c-1）。

在保留的测试人脸上的面部识别准确率为88.24%。

## 使用 opencv-python 的局部二值模式直方图（LBPH）进行人脸识别

**局部二值模式直方图**算法基于局部二值算子。由于其计算简单和判别能力强，它被广泛用于人脸识别。以下是使用 LBPH 进行人脸识别的步骤：

对每个区域使用局部二值算子。LBP 算子在 3 x 3 的窗口中定义如下：这里，对应于强度为的中心像素，对应于相邻像素的强度。

对于圆形 LBP，邻居 $p, \in P$ 的位置可以通过 $R. \cos(2\pi p/P)$ 和 $y_c - R.\sin(2\pi p/P)$ 计算，其中 $R$ 指的是邻居圆的可变半径，$P$ 是采样点的数量。

使用中值像素值作为阈值，它使用此函数将一个像素与其八个最近的像素进行比较。

如果邻居的值大于或等于中心值，则将其设置为 1，否则设置为 0。

因此，从八个邻居中总共获得 8 个二进制值。

组合这些值后，我们得到一个 8 位二进制数，为了方便起见，将其转换为十进制数。这个十进制数称为像素 LBP 值，其范围是 0-255。

生成 LBP 值后，通过计算区域内相似 LBP 值的数量来创建该区域的直方图。

为每个区域创建直方图后，将所有直方图合并形成一个单一的直方图，这被称为**人脸的特征向量**。

之后，将测试人脸的直方图（例如，使用**欧几里得**距离）与数据库中人脸的直方图进行比较，然后返回直方图最接近（与测试人脸距离最小）的人脸类别（标签）。

LBP 算子对单调灰度变换具有鲁棒性。

在本节中，你将学习如何使用 LBPH 的实现进行人脸识别。以下代码片段在训练人脸上创建并训练模型，并使用训练好的模型预测测试人脸的类别标签。通过比较测试真实标签与预测类别来计算模型的准确率，如下所示：

```
recognizer = cv2.face.LBPHFaceRecognizer_create()
```

```
recognizer.train([np.reshape(im, (160,160)) for im in X_train.tolist()],
np.array(y_train))
correct = 0
for i in range(len(y_test)):
nbr_predicted, conf = recognizer.predict(np.reshape(X_test[i,:],
(160,160)))
nbr_actual = y_test[i]
if nbr_actual == nbr_predicted:
print("{} is Correctly Recognized with confidence
{}".format(nbr_actual, conf
))
correct += 1
else:
print("{} is Incorrectly Recognized as {}".format(nbr_actual,
nbr_predicted))
print('test accuracy = {}'.format(correct/len(y_test)))
# 7 is Correctly Recognized with confidence 60.060702131229704
# 4 is Incorrectly Recognized as 10
# 4 is Correctly Recognized with confidence 38.001703557304054
# 1 is Correctly Recognized with confidence 42.21533783221222
# 2 is Correctly Recognized with confidence 0.0
# 11 is Correctly Recognized with confidence 38.41255543915694
# 7 is Correctly Recognized with confidence 43.037801642508036
# 8 is Correctly Recognized with confidence 50.94998833513459
# 13 is Incorrectly Recognized as 7
# 14 is Incorrectly Recognized as 6
# 15 is Correctly Recognized with confidence 47.2086287559861
# 12 is Correctly Recognized with confidence 55.50225332164219
# 6 is Incorrectly Recognized as 14
# 5 is Correctly Recognized with confidence 26.645841231474027
```

```
# 3 is Correctly Recognized with confidence 51.78069654912484
# 9 is Incorrectly Recognized as 2
# 10 is Correctly Recognized with confidence 38.970157602508884
test accuracy = 0.7058823529411765
```

## 使用 Microsoft 认知视觉 API 进行人脸检测和识别

在本节中，你将学习如何使用 Microsoft Azure 认知视觉 **API** 来解决人脸检测和识别问题。具体来说，我们将使用这些 API 来检测人脸以及人的性别/年龄，并从人脸图像中识别名人。

以下是使用这些 API 需要遵循的步骤：

在网页浏览器中，导航到 You will be redirected to

如果你还没有 Microsoft 账户，请创建一个新的（免费）Microsoft 账户。

登录到该账户，你将被重定向到 [https://portal.azure.com/home/](https://portal.azure.com/home/)，如下图所示：

![](img/153f6c46a9f2922da974216665473a78_689_0.png)

点击 **Cognitive**，您将被重定向到一个如下图所示的网页：

![](img/153f6c46a9f2922da974216665473a78_690_0.png)

现在，在您被重定向到的网页的搜索框中搜索 **Computer Vision**，如下所示：

![](img/153f6c46a9f2922da974216665473a78_690_1.png)

在结果部分（该结果）点击 **Computer Vision**。您将被重定向到一个如下所示的页面：

![](img/153f6c46a9f2922da974216665473a78_691_0.png)

点击 **Create** 按钮，输入一个名称和资源组（可以是任何不存在的），并选择免费层，如下所示：

![](img/153f6c46a9f2922da974216665473a78_691_1.png)

服务创建完成后，点击 **Keys and Endpoint** 获取它们（您将需要它们来调用 API，复制它们），它将如下图所示：

![](img/153f6c46a9f2922da974216665473a78_692_0.png)

密钥是私有的，请妥善保管。

```python
# https://docs.microsoft.com/en-us/azure/cognitive-services/computer-vision/quickstarts/python-disk
import os
import sys
import requests
import cv2
import numpy as np

import matplotlib.pyplot as plt
from PIL import Image
from io import BytesIO
from skimage.color import gray2rgb
```

将您的订阅密钥（用于 **Computer Vision** 服务）和端点（您之前复制的）设置到环境变量中。按如下方式初始化分析 URL：

```python
subscription_key = 'key here>'  # must use your key here, otherwise you will not be able to use the service
endpoint = 'https://xxxxxxxxxxxx.api.cognitive.microsoft.com'
# replace this by your endpoint
```

初始化分析 URL；它将用于调用 API，如下所示：

```python
analyze_url = endpoint + "/vision/v3.0/analyze"
```

定义以下函数，使用适当的视觉 API 来检测人脸并识别相关人员的年龄/性别。

该函数接受一个输入图像作为参数，检测图像中存在的人脸，然后预测相关人员的性别和年龄。

首先，它读取图像并将其转换为字节数组，以便作为图像数据传递给 API。

然后，它使用适当的 *键值* 对构建 headers 和 params 字典（例如，params 字典包含键 visualFeatures，其值意味着我们要求检测人脸并识别人脸特征）。

分析对象包含描述图像的各种字段。图像最相关的标题是从 description 属性中获得的。

使用 request.post() 方法，传入分析 URL 以及 headers、params 和 data，以获取 API 返回的响应 JSON。

最后，对于检测到的每个人脸，它提取相关的边界框矩形坐标并绘制它。它还提取预测的人脸年龄和性别，并使用以下代码块打印它们：

```python
def detect_face_age_geneder(img):

    # Read the image into a byte array
    image_data = open(img, "rb").read()

    headers = {'Ocp-Apim-Subscription-Key': subscription_key, 'Content-Type': 'application/octet-stream'}
    params = {'visualFeatures': 'Faces', "details": "", "language": "en"}
    response = requests.post(analyze_url, headers=headers, params=params, data=image_data)
    response.raise_for_status()
    out = response.json()
    print(out)

    image = Image.open(BytesIO(image_data))
    image = gray2rgb(np.array(image))
    for face in out['faces']:
        age = face["age"]
        gender = face["gender"]
        box = face["faceRectangle"]

        x1, y1, x2, y2 = int(box['left']), int(box['top']), int(box['left'] + box['height']), int(box['top'] + box['width'])
        image = cv2.rectangle(image, (x1, y1), (x2, y2), (0,255,0), 2)
        image = cv2.putText(image, 'age={}'.format(age), (x1, y1-5), cv2.FONT_HERSHEY_SIMPLEX, 1, (255,0,0), 2, cv2.LINE_AA)
        image = cv2.putText(image, gender, (x1, y2+25), cv2.FONT_HERSHEY_SIMPLEX, 1, (255,0,0), 2, cv2.LINE_AA)

    # Display the image and overlay it with the caption.
    plt.figure(figsize=(10,10))
    plt.imshow(image)
    plt.axis("off")
    plt.title('Face Recognition with Microsoft Cognitive Vision API', size=20)
    plt.show()
```

使用 Lena 输入图像作为参数调用前面的函数，以获得模型预测的所需结果，如下所示：

```python
detect_face_age_geneder('images/lmg_04_02.jpg')
```

```json
{'faces': [{'age': 27, 'gender': 'Female', 'faceRectangle': {'left': 67, 'top': 31, 'width': 134, 'height': 141}}], 'requestId': 'd8ca1cfc-88d6-49be-979b-30275d657bfb', 'metadata': {'width': 202, 'height': 277, 'format': 'Jpeg'}}
```

## 使用 Microsoft 认知视觉 API 进行人脸识别

![](img/153f6c46a9f2922da974216665473a78_696_0.png)

接下来，让我们使用该 API 来识别人脸。这次您需要一个不同的分析 URL，如下所示：

```python
analyze_url = endpoint + "/vision/v3.0/models/celebrities/analyze"
```

让我们定义以下函数，使用相应的 API 来识别人脸。

与之前一样，读取输入图像并将其转换为字节数组，准备供 API 使用。

使用适当的 *键值* 对构建 headers 和 params，就像您之前所做的那样。请注意，这次我们需要的键 visualFeatures 对应的值是不同的。

向 API 提交预测请求，并解析模型返回的 JSON 作为响应。

对于输入图像中检测到的每个人脸，获取相应名人的姓名（以及模型对该预测名人姓名的置信度），在图像上绘制姓名字符串，以及获得的人脸边界框，如下所示：

```python
def recognize_celeb_face(img):

    # Read the image into a byte array
    image_data = open(img, "rb").read()
    image = Image.open(BytesIO(image_data))
    headers = {'Ocp-Apim-Subscription-Key': subscription_key, 'Content-Type': 'application/octet-stream'}
    params = {'visualFeatures': 'Categories,Description,Color', "details": "", "language": "en"}
    response = requests.post(analyze_url, headers=headers, params=params, data=image_data)
    response.raise_for_status()
    out = response.json()
    print(out)

    image = gray2rgb(np.array(image))
    for celeb in out['result']["celebrities"]:
        name = celeb["name"].capitalize()
        confidence = celeb["confidence"]
        box = celeb["faceRectangle"]
        x1, y1, x2, y2 = int(box['left']), int(box['top']), int(box['left'] + box['height']), int(box['top'] + box['width'])

        image = cv2.rectangle(image, (x1, y1), (x2, y2), (0,0,255), 2)
        image = cv2.putText(image, name, (x1-5, y1-5), cv2.FONT_HERSHEY_SIMPLEX, 1, (255,0,0), 2, cv2.LINE_AA)
        image = cv2.putText(image, 'conf={:.03f}'.format(confidence), (x1, y2+25), cv2.FONT_HERSHEY_SIMPLEX, 1, (255,0,0), 2, cv2.LINE_AA)

    # Display the image and overlay it with the caption.
    plt.figure(figsize=(10,10))
    plt.imshow(image)
    plt.axis("off")
    plt.title('Face Recognition with Microsoft Cognitive Vision API', size=20)
    plt.show()
```

最后，使用泰戈尔与爱因斯坦的著名图像调用前面的函数，以获得所需的结果，如下所示：

```python
recognize_celeb_face("images/Img_04_21.jpg")
```

```json
{'result': {'celebrities': [{'faceRectangle': {'top': 96, 'left': 415, 'width': 87, 'height': 87}, 'name': 'Albert Einstein', 'confidence': 0.9985173344612122}, {'faceRectangle': {'top': 58, 'left': 83, 'width': 85, 'height': 85}, 'name': 'Rabindranath Tagore', 'confidence': 0.9770157933235168]}], 'requestId': '6co78547-4da7-4f37-9d4b-ccfb1d20a52b', 'metadata': {'width': 654, 'height': 500, 'format': 'Jpeg'}}}
```

下图显示了使用 Microsoft 认知视觉 API 进行人脸识别的结果：

![](img/153f6c46a9f2922da974216665473a78_699_0.png)

## 总结

在本章中，我们讨论了几种解决一些流行的人脸图像处理问题的方法。到现在，您应该能够使用不同的 Python 库（如 opencv-python）以及 Keras 中的预训练深度学习模型，实现不同类型的人脸图像处理技术（使用基本构建块，如人脸检测和面部特征点提取）。您还应该能够实现 FisherFace 算法进行人脸识别，并使用 Microsoft Vision API 来解决人脸检测/识别问题。这是本书第一部分的最后一章。在本书的下一部分，我们将讨论更高级的图像处理问题，如图像恢复、图像分割、特征提取、变分方法以及机器学习/最新深度学习模型的许多其他应用。

## 问题

从以下链接下载卓别林视频后，检测并模糊其面部。对于提取的几帧，你的输出应如下所示：

原始帧

输出帧

![](img/153f6c46a9f2922da974216665473a78_702_0.png)

![](img/153f6c46a9f2922da974216665473a78_702_1.png)

原始帧

输出帧

![](img/153f6c46a9f2922da974216665473a78_702_2.png)

![](img/153f6c46a9f2922da974216665473a78_702_3.png)

原始帧

输出帧

![](img/153f6c46a9f2922da974216665473a78_702_4.png)

![](img/153f6c46a9f2922da974216665473a78_702_5.png)

![](img/153f6c46a9f2922da974216665473a78_703_0.png)

![](img/153f6c46a9f2922da974216665473a78_703_1.png)

![](img/153f6c46a9f2922da974216665473a78_703_2.png)

![](img/153f6c46a9f2922da974216665473a78_703_3.png)

![](img/153f6c46a9f2922da974216665473a78_703_4.png)

![](img/153f6c46a9f2922da974216665473a78_703_5.png)

尝试使用以下链接中提供的 `face_alignment` 库：[https://github.com/1adrianb/face-alignment/](https://github.com/1adrianb/face-alignment/) 来对齐人脸。你也可以使用 `face_alignment` 库函数来获取2D和3D面部关键点（与下图所示进行比较，左侧部分留作练习供你自行完成），其中 *Swami* 如下图所示：

![](img/153f6c46a9f2922da974216665473a78_704_0.png)

将弹性变形函数扩展到彩色图像，并获得如下所示的变形后的Lena图像：

![](img/153f6c46a9f2922da974216665473a78_704_1.png)

使用面部关键点实现Snapchat自拍滤镜，为人脸图像添加胡子和太阳镜。以下是提供的输入图像：

![](img/153f6c46a9f2922da974216665473a78_705_0.png)

输出应如下所示：

![](img/153f6c46a9f2922da974216665473a78_705_1.png)

使用Fisher线性判别分析（LDA）提取2D特征，并在2D坐标中可视化Yale人脸数据集，同时使用k-近邻算法（k-NN）获得分类决策边界。你应该得到如下图所示的图形，包含15个不同的区域，每个区域对应一个不同的人脸类别：

![](img/153f6c46a9f2922da974216665473a78_706_0.png)

使用opencv-python在相同的Yale人脸数据集上执行人脸识别（使用 `cv2.FisherFaceRecognizer_create()` 函数），并计算该算法的准确率。

将你的脸变形为狮子的脸，然后再变回来；取一张你自己的人脸图像和以下狮子图像：

![](img/153f6c46a9f2922da974216665473a78_707_0.png)

自动从你的脸上提取关键点（例如，使用`face_alignment`），并从以下狮子图像中手动提取面部关键点（白色点）的坐标：

![](img/153f6c46a9f2922da974216665473a78_708_0.png)

在变形过程中，你应该得到如下图所示的序列图形（这是我用我自己的脸得到的结果）：

## 人脸变形

![](img/153f6c46a9f2922da974216665473a78_709_0.png)

![](img/153f6c46a9f2922da974216665473a78_709_1.png)

![](img/153f6c46a9f2922da974216665473a78_709_2.png)

![](img/153f6c46a9f2922da974216665473a78_709_3.png)

![](img/153f6c46a9f2922da974216665473a78_709_4.png)

![](img/153f6c46a9f2922da974216665473a78_709_5.png)

![](img/153f6c46a9f2922da974216665473a78_709_6.png)

![](img/153f6c46a9f2922da974216665473a78_709_7.png)

![](img/153f6c46a9f2922da974216665473a78_709_8.png)

![](img/153f6c46a9f2922da974216665473a78_709_9.png)

![](img/153f6c46a9f2922da974216665473a78_709_10.png)

![](img/153f6c46a9f2922da974216665473a78_709_11.png)

![](img/153f6c46a9f2922da974216665473a78_709_12.png)

![](img/153f6c46a9f2922da974216665473a78_709_13.png)

![](img/153f6c46a9f2922da974216665473a78_709_14.png)

![](img/153f6c46a9f2922da974216665473a78_709_15.png)

## 关键术语

Keras, dlib, 面部关键点, 人脸交换, 变形, 人脸解析, 人脸识别, FisherFaces, 微软认知服务

## 参考资料

http://dlib.net/python/index.html

https://github.com/shaoanlu/face_toolbox_keras

https://github.com/oflynned/Snapchat-Filter/

https://kpzhang93.github.io/MTCNN_face_detection_alignment/paper/spl.pdf

http://graphics.cs.cmu.edu/courses/15-463/2011_fall/Lectures/morphing.pdf

https://cseweb.ucsd.edu/classes/wi14/cse152-a/fisherface-pami97.pdf

https://vismod.media.mit.edu/vismod/classes/mas622-00/datasets/

https://www.youtube.com/watch?v=BIMpazoocDE

https://www.youtube.com/watch?v=Gy1jk73UsRI

https://www.youtube.com/watch?v=i_tG7XRLPmU

https://www.amazon.com/Python-Image-Processing-Cookbook-processing/dp/1789537142/

## 索引

A

- 仿射变换
  - 应用于图像 73
  - 使用scipy.ndimage应用
  - 使用scipy.ndimage模块实现 81
- 各向异性扩散方法
- 自动指纹识别系统 267

B

- BayesShrink 213
- 二值图像处理 10
- 模糊卷积
  - 在频域中
- 模糊检测
- 模糊滤波器
  - 用于去除椒盐噪声
- 模糊核
  - 在频域中
- 模糊 142

C

- Canny边缘检测 280
- 中心极限定理（CLT） 251
- 对比度拉伸
  - 使用OpenCV-Python
- 卷积模式
  - full 157.
  - same 157.
  - valid 157.
- Courant-Friedrichs-Levy（CFL） 256
- 病毒对象
  - 使用HSV颜色空间中的颜色进行检测
- 累积分布函数（CDF） 261
- 循环平移 212

D

- Dask
  - 关于 344
  - 用于分布式图像处理
- 解码器 332
- 深度图
  - 从立体图像创建
  - 使用OpenCV-Python 305
- 数字水印
  - 关于 219
  - 使用DCT
- 离散余弦变换（DCT）
  - 关于 103
  - 用于图像压缩 187.
  - 用于图像去噪 193
- 离散傅里叶变换（DFT）
  - 用于图像上采样
- 离散小波变换（DWT） 209
- 视差 306
- 视差图 306
- 分布式图像处理
  - 使用Dask
- 重复图像
  - 使用哈希查找
- 动态范围 309

E

- 边缘模糊 142
- 边缘检测
  - 使用Canny边缘检测 280
  - 使用高通滤波器（HPF），在频域中
  - 使用LoG/过零点 276
  - 使用整体嵌套边缘检测（HED） 280
- 弹性变形
  - 实现 89
- 编码器 331
- 欧几里得变换
  - 应用于图像 73

F

- 人脸检测
  - 使用微软认知视觉API
- 人脸变形
  - 实现
  - 使用dlib 355
  - 使用OpenCV-Python 355
  - 使用scipy.spatial 355
- 人脸解析
  - 实现
- 人脸识别
  - 关于 379
  - 使用FisherFaces
  - 使用局部二值模式直方图（LBPH） 387
  - 使用微软认知视觉API
- 人脸交换
  - 实现
- 面部关键点检测
  - 使用深度学习模型 363
  - 使用Keras
  - 使用MTCNN 369
- 快速傅里叶变换 123
- 特征变换模块 331
- FFmpeg 8
- 滤波 128
- 指纹清理
  - 关于 267
  - 使用形态学操作
- Fisher线性判别（FLD） 380
- 傅里叶变换
  - 基础
- 帧
  - 关于 8
  - 使用OpenCV-Python提取
- 频域
  - 使用LPF/陷波滤波器对图像去噪 135
- 频域卷积
  - 对彩色图像，使用scipy信号中的fftconvolve 158
- 融合算法

G

- 高斯模糊滤波器
  - 应用于图像 243
  - 用于去除椒盐噪声 236
- 高斯模糊低通滤波器
  - 使用scipy.fftpack
- 高斯滤波器
  - 用于带抗锯齿的下采样
- 高斯低通滤波器
  - 用于使用scipy fftpack去除椒盐噪声
- 高斯金字塔
  - 构建 314
- 广义霍夫变换（GHT） 299
- 生成对抗网络（GAN） 319
- 哥谭滤镜
  - 关于 15
  - 实现 14

H

- 高动态范围（HDR） 329
- 高通滤波器（HPF）
  - 关于 157
  - 边缘检测，在频域中
- 直方图均衡化
  - 关于 261
  - 使用OpenCV-Python
- 整体嵌套边缘检测（HED）
- 同态滤波器
  - 关于 171
  - 实现
- 水平接缝 57
- 霍夫变换（HT） 296
- HSV颜色空间
  - 使用颜色检测病毒对象

I

- 照明 171
- 图像
  - 仿射变换，应用于 73
  - 平均，用于去除随机噪声
  - 混合，使用金字塔
  - 模糊，使用频域中的LPF 142
  - 欧几里得变换，应用于 73
  - 翻转，使用NumPy 77
  - 镜像，使用NumPy 77
  - 旋转，使用scipy.ndimage 76
  - 上采样，使用DFT
  - 上采样，使用LPF
- 图像压缩
  - 使用DCT 187
- 图像去模糊
  - 反卷积 194
- 图像反卷积 197
- 图像去噪

## 图像导数
计算 275

## 图像增强滤波器
使用 PIL 进行降噪和平滑 231

## 图像融合
概述 215
方法特性 215
使用小波 215

## 图像操作
- 轮廓，使用 OpenCV-Python 绘制
- 探索，使用 Python 库 23
- 伪微缩效果，创建
- 伽马校正，使用 OpenCV-Python
- 图像，使用 SciPy ndimage 模块裁剪 27
- 图像差异，使用 PIL 41
- 图像增强，使用线性变换 53
- 图像拼接，使用 scikit-image 绘制
- 图像对象，计数 33
- 图像，使用 OpenCV-Python 调整大小 47
- 图像，使用 SciPy ndimage 模块调整大小 27
- 图像，使用 SciPy.ndimage 函数旋转 40
- 标志，使用 scikit-image 添加到图像 49
- 对象颜色，使用 OpenCV-Python 检测
- 对象颜色，使用 OpenCV-Python 修改
- 对象移除，使用接缝雕刻
- PNG 图像，使用 PIL 将调色板转换为灰度
- RGB 图像，转换为灰度 38
- RGB 图像，使用 scikit-image 转换为 HSV 色彩空间
- RGB 图像，使用 scikit-image 转换为 YUV 色彩空间

## 图像投影
使用单应性，使用 scikit-image

## 图像金字塔
概述 312
种类 312

## 图像分辨率
采样 128

## 图像变换
- 实现，使用 scikit-image 进行逆向扭曲 82
- 实现，使用 SciPy.ndimage 进行逆向扭曲 82
- 实现，使用 scikit-image 进行扭曲 82
- 实现，使用 SciPy.ndimage 进行扭曲 82

## 图像平移
- 应用，使用 scikit-image warp 82
- 实现，使用 warp() 函数 83

独立同分布 (i.i.d) 219
逆去卷积 198
逆离散小波变换 (IDWT) 209
迭代算法 199

# J

## JPEG 压缩

# L

## 高斯拉普拉斯 (LoG) 276

## 拉普拉斯金字塔
- 构建 314
- 图像，重建 315

## 线性几何变换
- 基础，在
- 类 73

## 局部二值模式直方图 (LBPH) 386

## 局部脊线
特征 270

## 低光图像增强
使用 CNN

## 低通滤波器 (LPF)
概述 157
用于，上采样图像

# M

## Marr-Hildreth (LoG) 算法 278
匹配问题 271

## 最大值滤波器
概述 239
应用，在图像上 243
用于从图像中移除异常值 238

## 均值滤波器 237

## 中值滤波器
概述 231
应用，在图像上 243
用于移除椒盐噪声 237

## 最小值滤波器
概述 238
用于从图像中移除异常值 238

## 细节提取
概述 267
从增强的指纹中

## 众数滤波器
概述 240
应用，在图像上 243
用于从图像中移除异常值 238

修正曲率扩散方程 (MCDE) 258
莫尔条纹 132
运动模糊 142

## 多分支低光增强网络 (MBLLEN)
模块类型 327

# N

## 非盲去模糊
- 使用 scikit-image 恢复模块函数 204
- 使用 SimpleITK 去卷积滤波器

非盲去卷积 197

## 陷波滤波器
用于，移除周期性噪声

## NumPy
概述 344
用于，翻转图像 78
用于，水平翻转图像 78

NumPy interp() 函数
奈奎斯特频率 132

# O

## 对象颜色
- 检测，使用 OpenCV-Python 95
- 修改，使用 OpenCV-Python 95

## 对象检测
- 圆形对象，使用圆霍夫变换在图像中计数
- 线条，使用 PPHT 检测
- 任意形状，使用广义霍夫变换 (GHT)
- 使用颜色 293
- 使用霍夫变换 293
- 使用 HSV 色彩空间

## 对象显著性图
- 创建 304
- 使用 OpenCV-Python 305

## OpenCV
色调映射算法 309

## OpenCV-Python
- 用于，检测对象颜色 95
- 用于，修改对象颜色 95

OpenCV-Python 函数 309

## OpenCV 的显著性模块
- 运动显著性 304
- 对象性显著性 304
- 静态显著性 304

## 最优边缘检测算法
标准 273

离焦（失焦）模糊 142

# P

Pandas 344
偏微分方程 (PDE) 259

## 感知哈希函数 (pHash)
使用，通过 imagehash 查找相似图像

## 周期性噪声
移除，使用陷波滤波器

## 相位相关
概述 182
用于，在频域中进行模板匹配

Pillow (PIL) 231
点扩散函数 (PSF) 142

## PPHT 算法
概述 297
特性 297

概率质量函数 (PMF) 261
渐进特征融合网络 (PFFNet) 331
渐进概率霍夫变换 (PPHT) 296
金字塔融合 313

## Python 库
用于，探索图像操作 23

# R

## 真实图像去雾
使用深度神经网络 344

反射率 171
正则化常数 199

## RGB 图像颜色通道
显示，在

Richardson-Lucy 算法 199
脊线分叉 270
脊线端点 270

# S

显著性图 304

## scikit-image
用于，使用单应性进行图像投影

## scikit-image warp
- 用于，应用图像平移 82
- 用于，实现漩涡变换 84

scikit-learn 344

## scikit-video
用于，读写视频文件 8

## scipy.ndimage
- 模糊，使用 fourier_ellipsoid 151
- 模糊，使用 fourier_gaussian
- 模糊，使用 fourier_uniform 149
- 模糊，在频域滤波器中 146
- 用于，应用仿射变换
- 用于，实现漩涡变换 87
- 用于，旋转图像 76

接缝雕刻 57
锐化 128

## 相似图像
查找，使用哈希

相似变换 74
平滑 128
平稳小波变换 212

结构元素 (SE) 267

## 超分辨率生成对抗网络 (SRGAN) 319

## 超分辨率图像
创建，使用深度学习模型

超分辨率 (SR) 319

漩涡 84

## 漩涡变换
- 实现 86
- 实现，使用 SciPy.ndimage 87

## 漩涡变换
实现，使用 scikit-image warp 84

# T

## 模板匹配
使用相位相关，在频域中 184

Tikhonov 去卷积 199
图块 264

## 色调映射
使用 OpenCV-Python 305

色调映射 309

## 色调映射算法，参数
- 对比度 311
- 伽马 309
- 饱和度 310

# U

## 反锐化滤波器
概述 243
- 实现，使用 OpenCV-Python 250
- 掩码，在图像上 243
- 使用 PIL ImageFilter 模块 246
- 使用 scikit-image filters 模块 244
- 使用 SimpleITK 248

上采样 128

# V

- 垂直接缝 57

## 视频
- 捕获，从摄像头
- 视频文件
- 读写，使用 scikit-video 8
- 视频 I/O
  - 概述 8
  - 执行

VisuShrink 213

# W

## 水印特性
- 鲁棒性 219
- 不易察觉性 219

## 小波
- 基础 206
- 用于，图像去噪 205
- 使用，用于图像融合 216

Wiener 去卷积 198