

# Python图像处理与计算机视觉大师班

学习高级图像处理技术、计算机视觉基础及应用

![](img/17b0637b2571b87cf33e7a49631647a1_0_0.png)

Sandipan Dey

# Python图像处理与计算机视觉大师班

学习高级图像处理技术、计算机视觉基础及应用

![](img/17b0637b2571b87cf33e7a49631647a1_1_0.png)

Sandipan Dey

# Python图像处理与计算机视觉大师班

学习高级图像处理技术、计算机视觉基础及应用

**第2版**

**Sandipan Dey**

![](img/17b0637b2571b87cf33e7a49631647a1_2_0.png)

www.bpbonline.com

# 第二次修订与更新版 2025

第一版 2021

版权所有 © BPB Publications, India

电子书号：978-93-65896-305

*保留所有权利。*未经出版商事先书面许可，不得以任何形式或任何方式复制、分发或传播本出版物的任何部分，也不得将其存储在数据库或检索系统中，但程序清单除外，这些清单可以在计算机系统中输入、存储和执行，但不能通过出版、影印、录音或任何电子和机械手段进行复制。

# 责任限制与免责声明

本书所含信息在作者和出版商所知范围内真实准确。作者已尽一切努力确保这些出版物的准确性，但对于因本书中任何信息而引起的任何损失或损害，出版商概不负责。

书中提及的所有商标均被确认为其各自所有者的财产，但BPB Publications无法保证这些信息的准确性。

![](img/17b0637b2571b87cf33e7a49631647a1_4_0.png)

www.bpbonline.com

# 献词

谨以此书献给我挚爱的父亲，
我的灵感，我的力量，
以及那位鼓励我
撰写此书的人。
没有他，我一无所有。
没有他，这一切
都不可能实现。

![](img/17b0637b2571b87cf33e7a49631647a1_6_0.png)

# 关于作者

**Sandipan Dey** 是一位作家和数据科学爱好者，兴趣广泛，包括机器学习、深度学习、图像处理和计算机视觉。他曾在数据科学的多个领域工作，例如推荐系统、事件行业预测建模、传感器定位、情感分析和设备预测。他拥有马里兰大学巴尔的摩分校计算机科学硕士学位，并在多个IEEE数据挖掘会议和期刊上发表过研究论文。在软件和IT行业拥有超过10年数据科学家工作经验的同时，他还撰写了多本由国际出版社出版的图像处理书籍。他完成了来自全球领先机构的500多门MOOCs课程，涵盖广泛的主题，包括数据科学、机器学习、深度学习、生成式AI、图像处理、自然语言处理、人工智能、算法、统计学、数学及相关领域。作为机器学习教育的热情倡导者，他经常在博客上分享他的见解、研究和项目。

# 致谢

我向我挚爱的父亲致以最深切的爱、永恒的感激和珍贵的怀念，他已离我而去。没有一天不感受到你缺席的痛楚，但你的爱依然环绕着我，坚定、指引、永恒。你坚定不移的爱、力量和对我的信念，继续激励着我迈出的每一步。我所是的一切，我所取得的一切成就，都承载着你的一部分。你是我最大的灵感，是这段旅程背后的核心，也是这些页面存在的原因。虽然你已不在这里，但你的精神存在于每一个字里。这本书是为你而写，是对你精神的致敬，也是对我们将永远共享的纽带的致敬。

我向我挚爱的母亲表达最深切的感激，她无尽的爱、力量和祝福是我所做一切的基础。

我也感谢BPB Publications在本书最终完成过程中的指导和专业知识。这是一段漫长的修订旅程，审阅者、技术专家和编辑的宝贵参与和协作至关重要。

我还要感谢Coursera和edX等平台上MOOCs提供的大量学习机会。我在图像处理、计算机视觉、机器学习、深度学习、生成式AI及相关领域所修读的广泛课程，在塑造撰写本书所需的知识方面发挥了关键作用。此外，我在科技行业多年的工作经验也极为宝贵，提供了深刻的实践见解和经验教训，极大地丰富和充实了这部作品。最后，我要感谢所有对本书感兴趣的读者，感谢你们的支持使其成为现实。你们的鼓励弥足珍贵。

# 前言

本书旨在满足对实用、问题导向资源日益增长的需求，引导学习者深入现代计算机视觉的高级主题。它旨在建立在基础知识之上，为读者提供一段通过多样化技术——从经典图像处理到前沿的深度学习和生成式AI模型——的实践之旅。

我们有意选择了问题优先的方法，即先介绍现实世界的挑战，然后通过多种方法进行探索。在计算机视觉中，很少有单一的正确方法来解决问题。相反，解决方案通常受到应用背景、数据限制和性能需求等因素的影响。因此，本书并非旨在为每种情况规定最优或最高效的方法，而是旨在让读者接触到广泛的技术。目标是帮助他们培养洞察力和灵活性，以选择——甚至设计——最适合其独特场景的解决方案。

每章的结构都包含必要的背景理论，随后是使用广泛采用的库（如OpenCV、scikit-image、SimpleITK、PyTorch、TensorFlow、Keras等）进行的清晰解释的Python代码演示。鼓励读者将实践示例视为实验、适应和深入学习的跳板，而非固定模板。

鉴于Python动态且不断发展的生态系统，我们承认本书中使用的某些函数或API在未来可能会被弃用或修改。然而，读者不应因此类变化而气馁。一旦理解了核心概念，调整、调试和适应不断发展的库代码不仅变得可行，而且是一个绝佳的学习机会。正是在这种反复排错和探索的过程中，一个人的真正专业知识开始蓬勃发展。

本书假设读者已经熟悉Python编程，并具备图像处理、机器学习、深度学习以及线性代数、微积分和概率论等数学学科的基础知识。对于希望构建或巩固这一基础的读者，强烈建议探索同一作者撰写的配套书籍《Python图像处理大师班》。

最终，本书的目标是引导、启发和赋能。所提供的解决方案是垫脚石，而非终点线。希望读者不仅能获得实用技能，还能在解决视觉问题的过程中培养出乐趣和魅力。图像处理和计算机视觉之旅丰富、充满挑战且极具回报——愿你享受其中的每一步。

欢迎来到大师班。让我们开始这段旅程吧。

# 第1章：图像处理中的图像复原与逆问题

- 本章介绍图像复原和逆问题的基本概念。它从退化模型的数学公式开始，探讨了各种经典和现代的去噪和去模糊技术。关键技术包括加权中值滤波、非盲和盲反卷积（例如，Richardson-Lucy）、全变分

## 第一章：图像处理中的图像复原与逆问题

-   本节在前一章的基础上，深入探讨使用神经网络技术进行图像复原。内容涵盖基于自编码器的去噪、基于GAN的盲去模糊（DeblurGAN）以及多种图像修复方法。主题包括各向异性扩散滤波、使用Keras进行简单的深度图像修复，以及使用DCGAN进行语义修复，并辅以丰富的代码示例以巩固学习。

## 第二章：更多图像复原与图像修复

-   本节在前一章的基础上，深入探讨使用神经网络技术进行图像复原。内容涵盖基于自编码器的去噪、基于GAN的盲去模糊（DeblurGAN）以及多种图像修复方法。主题包括各向异性扩散滤波、使用Keras进行简单的深度图像修复，以及使用DCGAN进行语义修复，并辅以丰富的代码示例以巩固学习。

## 第三章：图像分割

-   分割是计算机视觉中的一个核心问题。本章介绍基础的分割技术，包括灰度级和位平面切片、阈值方法以及基于聚类的分割。还涵盖了MeanShift、分水岭、GrabCut、RandomWalk以及使用Python库（如OpenCV、scikit-learn和scikit-image）进行SLIC/NCut分割等高级算法。

## 第四章：更多图像分割

-   本章将分割扩展到更高级和应用性的主题。内容包括使用经典二元分类器进行人体皮肤检测、标记连通分量，以及使用高斯混合模型进行视频背景分离。探讨了基于深度学习的分割技术，如DeepLabV3+、ENet和Detectron2，以及图像/视频背景替换和使用自编码器进行异常检测等实际任务。

## 第五章：图像特征提取及其应用：图像配准

-   特征检测是许多应用的关键基础。本章回顾关键点检测与描述方法，并重点介绍基于特征的图像对齐与配准。主题包括使用pystackreg、pyelastix、SimpleITK等工具进行刚性和可变形配准，以及使用TensorFlow/Keras的基于深度学习的VoxelMorph模型。

## 第六章：图像特征提取的应用

-   本章展示了特征提取如何驱动现实世界的应用。示例包括使用OpenCV进行图像全景拼接、使用NMF、LBPH和Gabor滤波器进行面部特征分析，以及使用HOG和HAAR-Cascade特征进行行人检测。每个用例都附有端到端的Python代码。

## 第七章：图像分类

-   图像分类是许多人工智能系统的基础。本章将引导你完成整个流程——从使用经典机器学习方法对Fashion-MNIST进行分类，到使用TensorFlow/Keras构建深度学习模型。还演示了使用PyTorch进行迁移学习，以及使用预训练模型在自定义数据集上训练分类器。

## 第八章：目标检测与识别

-   深入探讨使用深度学习进行目标定位。主题包括使用预训练模型、使用迁移学习的YOLOv4、使用Mask R-CNN进行选择性着色等实例级任务、使用DeepFace进行人脸验证，以及条形码/二维码检测。实践示例为构建目标检测项目奠定了坚实基础。

## 第九章：图像处理与计算机视觉在医学影像中的应用

-   探索丰富的医学图像分析世界。本章涵盖使用pydicom、nibabel和ITK等库处理和可视化DICOM和NIfTI格式。内容包括脑部MRI分割、3D渲染、CT重建，以及使用深度卷积神经网络进行肺炎分类——突出了计算机视觉在医疗保健领域的实际影响。

## 第十章：图像处理与计算机视觉在医学影像和遥感中的应用

-   本章涵盖医学和遥感两个主题的应用。医学主题包括使用nnUNet和U-Net进行COVID-19检测、前列腺分割和脑肿瘤分割。遥感主题包括卫星图像分割（例如，FloodNet、SN7）以及使用ResNet101和Fastai进行土地覆盖分类。它展示了视觉系统如何解决消费设备之外的问题。

## 第十一章：图像处理与计算机视觉中的杂项问题

-   这最后一章汇集了计算机视觉的创新和创造性应用。主题包括深度梦境、神经风格迁移、图像着色、使用t-SNE可视化CNN特征、生成3D点云、使用OpenCV进行增强现实、使用MoviePy进行视频编辑、使用GAN-CLS从文本生成图像、无缝克隆，以及基于DALL-E的生成——拓展了计算机视觉的可能性边界。

## 代码包与彩色图片

请通过以下链接下载本书的**代码包**和**彩色图片**：

https://rebrand.ly/j4mhx9r

本书的代码包也托管在GitHub上，地址为 https://github.com/bpbpublications/Image-Processing-and-Computer-Vision-Masterclass-with-Python-2nd-Edition。如果代码有任何更新，将在现有的GitHub仓库中同步更新。

我们丰富的图书和视频目录中提供了代码包，地址为 https://github.com/bpbpublications。欢迎查阅！

## 勘误

我们在BPB Publications为自己的工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为我们的读者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进出版过程中可能出现的人为错误。为了让我们保持质量，并帮助我们联系到任何可能因不可预见的错误而遇到困难的读者，请通过以下方式联系我们：

errata@bpbonline.com

BPB Publications大家庭非常感谢您的支持、建议和反馈。

> 您知道吗？BPB提供每本已出版图书的电子书版本，提供PDF和ePub文件。您可以在 [www.bpbonline.com](http://www.bpbonline.com) 升级到电子书版本，作为纸质书客户，您有权享受电子书副本的折扣。请通过以下方式联系我们：[business@bpbonline.com](mailto:business@bpbonline.com) 了解详情。
在 [www.bpbonline.com](http://www.bpbonline.com)，您还可以阅读一系列免费技术文章，注册各种免费通讯，并获得BPB图书和电子书的独家折扣和优惠。

## 盗版

如果您在互联网上以任何形式发现我们作品的非法副本，如果您能提供位置地址或网站名称，我们将不胜感激。请通过 [business@bpbonline.com](mailto:business@bpbonline.com) 联系我们，并附上相关材料的链接。

## 如果您有兴趣成为作者

如果您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书的创作，请访问 [www.bpbonline.com](http://www.bpbonline.com)。我们已经与成千上万的开发者和技术专业人士合作，帮助他们与全球技术社区分享他们的见解。您可以提交通用申请，申请我们正在招募作者的特定热门主题，或者提交您自己的想法。

## 评论

请留下评论。一旦您阅读并使用了本书，为什么不在您购买它的网站上留下评论呢？潜在的读者可以看到并利用您的客观意见来做出购买决策。我们BPB可以了解您对我们产品的看法，我们的作者也可以看到您对他们书籍的反馈。谢谢！
有关BPB的更多信息，请访问 [www.bpbonline.com](http://www.bpbonline.com)。

## 加入我们的Discord空间

加入我们的Discord工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流活动：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_17_0.png)

## 目录

-   1. 图像处理中的图像复原与逆问题
    -   引言
    -   结构
    -   目标
    -   图像复原的数学模型
    -   图像处理中的逆问题
    -   使用加权中值滤波进行去噪
    -   用于图像复原的非盲反卷积
        -   使用逆滤波器进行图像反卷积
        -   高斯模糊核
        -   模拟散景模糊
        -   使用opencv-python进行维纳反卷积
        -   使用scikit-image进行无监督维纳滤波器反卷积
        -   使用Richardson-Lucy算法进行非盲反卷积
    -   使用Richardson-Lucy算法进行盲反卷积
        -   数学基础
        -   算法概述
        -   代码实现
    -   全变差去噪
        -   使用Rudin-Osher-Fatemi算法进行TV去噪

## Chambolle与Bregman方法在视频去噪中的对比

难度

Split Bregman方法如何发挥作用

- 使用小波进行图像去噪
    - 离散小波变换
    - 使用pywt进行小波去噪
    - 使用scikit-image进行小波去噪
- 使用opencv-python进行非局部均值去噪
- 使用双边滤波器进行去噪
    - 使用SimpleITK
    - 使用opencv-python
- 使用具有马尔可夫随机场先验的MAP贝叶斯方法进行去噪
    - 使用基于梯度的求解器进行优化
        - 定义先验和梯度函数
        - 定义优化的目标函数和梯度
        - 应用优化以恢复含噪图像
        - 使用L-BFGS-B进行最小化
        - 获取最终输出
- 视觉和定量评估
    - 使用核主成分分析进行图像去噪
- 结论
- 关键术语
- 问题
- 参考文献

## 2. 更多图像修复与图像修补

- 引言
- 结构
- 目标
- 使用自编码器进行去噪
    - 稀疏去噪自编码器
    - 使用具有跳跃连接的卷积自编码器进行去噪
    - 使用GCANet进行去雨
- 使用DeblurGAN进行盲去模糊
- 图像修补
    - 使用opencv-python进行修补
    - 使用scikit-learn k-NN回归模型进行修补
- 使用opencv-python进行各向异性扩散图像去噪
    - 使用各向异性扩散进行草图绘制
- 使用keras进行简单的深度图像绘制
- 使用DCGAN进行语义图像修补
- 结论
- 关键术语
- 问题
- 参考文献

## 3. 图像分割

- 引言
- 结构
- 目标
- 灰度级和位平面切片
    - 灰度级切片
    - 增加感兴趣区域内的对比度
    - 位平面切片
- 使用阈值处理对图像进行二值化
    - 使用scikit-image进行阈值处理
        - 全局阈值处理
        - 局部阈值处理
            - 使用SimpleITK进行最大熵阈值处理
            - 使用opencv-python进行自适应阈值处理
- 使用聚类进行分割
    - 使用马氏距离进行聚类
    - K-means与谱聚类对比
- 使用opencv-python和scikit-learn进行均值漂移分割
    - 使用opencv-python进行均值漂移滤波
    - 在lab空间中使用scikit-learn进行均值漂移聚类分割
- 使用opencv-python和SimpleITK进行分水岭分割
    - 使用opencv-python进行分水岭分割
    - 使用SimpleITK进行形态学分水岭分割
- 使用opencv-python进行GrabCut分割
- 使用scikit-image进行随机游走分割
- 使用SimpleITK进行快速行进分割
- 使用scikit-image进行SLIC/NCut分割
    - SLIC分割
    - 归一化割
- RAG合并
- 结论
- 关键术语
- 问题
- 参考文献

## 4. 更多图像分割

引言

- 结构
- 目标
- 使用scikit-learn的二元分类器进行人体皮肤分割
- 使用scikit-image通过标记连通分量进行分割
- 使用opencv-python的GMM进行视频中的前景-背景分离
- 使用DeepLabV3+和ENet进行语义分割
    - *使用预训练的DeepLabV3+ XCeptionNet模型与TensorFlow*
    - *使用opencv-python和预训练的Caffe ENet模型*
- 使用深度学习模型Detectron2进行全景分割
- 使用DeepLabV3模糊和更改图像及视频背景
- 使用H2O的自编码器进行异常值检测
- 结论
- 关键术语
- 问题
- 参考文献

## 5. 图像特征提取及其应用：图像配准

- 引言
- 结构
- 目标
- 不同类型的特征检测器和描述符
- 使用opencv-python的角点检测器
    - *Harris角点检测器*
    - 具有亚像素精度的角点
    - Shi-Tomasi角点检测器
- 图像对齐/匹配：图像配准
    - 基于特征或地标的图像对齐
        - 使用opencv-python的ORB特征
        - 使用scikit-image的ORB特征
        - 使用opencv-python的SURF特征
        - 使用kornia的DISK特征
    - 使用pystackreg进行图像配准以对齐图像颜色通道
    - 使用pyelastix进行可变形图像配准
    - 使用SimpleITK进行图像配准
        - 使用B样条
        - 使用Demons算法
    - 使用tensorflow/keras的VoxelMorph进行深度可变形图像配准
        - 训练用于配准的CNN
        - 使用训练好的CNN进行预测
- 结论
- 关键术语
- 问题
- 参考文献

## 6. 图像特征提取的应用

- 引言
- 结构
- 目标
- 使用opencv-python创建全景图
    - 图像拼接
    - 视频拼接
- 使用Nimfa的NMF提取人脸特征
- 使用opencv-python的LBPH进行人脸识别
    - 人脸识别
    - 适应性
- 使用Gabor滤波器组进行人脸特征提取和识别
    - 使用Gabor滤波器组进行特征提取
        - 使用scikit-image
        - 使用opencv-python
    - 使用opencv-python和scikit-learn的Gabor特征进行人脸识别
        - 使用随机森林集成分类器
        - 使用2-NN分类器
- 使用opencv-python的HOG与HAAR级联特征进行行人检测
    - 提取HOG特征
    - 使用HOG NMS进行行人检测
    - 使用SVM模型进行分类
    - 使用HOG-SVM计算边界框
    - 用于HAAR级联分类器的HAAR类特征
    - 使用HAAR级联分类器计算边界框
    - 行人检测中的HAAR级联与HOG-SVM对比
- 结论
- 关键术语
- 问题
- 参考文献

## 7. 图像分类

引言

结构

目标

使用scikit-learn的机器学习模型对Fashion-MNIST图像进行分类

理解Fashion-MNIST数据集

使用机器学习模型进行分类

高斯朴素贝叶斯模型

使用SGD训练的线性分类器

随机森林集成分类器

使用tensorflow/keras的深度学习模型对Fashion-MNIST图像进行分类

使用tf.keras的预训练模型进行图像分类

tf.keras中流行的预训练模型

使用预训练模型进行图像分类

使用pytorch的迁移学习进行自定义类别的图像分类

理解迁移学习

设置环境

结论

关键术语

问题

参考文献

## 8. 目标检测与识别

引言

结构

目标

使用预训练的深度学习模型进行目标检测

使用opencv-python的MobileNet-SSD

MobileNet-SSD架构

使用gluoncv和mxnet的Yolov3

YOLOv3架构

YOLOv3的优势

使用gluoncv的YOLOv3进行目标检测

使用ultralytics的YOLOv8

YOLOv8架构

Ultralytics YOLOv8模型类型

YOLOv8的优势

使用python的YOLOv8进行目标检测

使用YOLOv4 DarkNet的迁移学习进行自定义目标检测

加载用于迁移学习的预训练权重

配置YOLOv4进行自定义训练

使用Mask R-CNN进行选择性着色

使用DeepFace进行人脸验证

人脸嵌入

相似性度量

使用Python进行条形码和二维码检测

理解条形码和二维码

使用Python库进行编码、检测、解码

在图像上添加条形码/二维码

检测条形码或二维码

结论

关键术语

问题

参考文献

## 9. 图像处理和计算机视觉在医学成像中的应用

- 引言
- 结构
- 目标
- 医学图像处理
    - 使用python库加载和显示不同格式和模态的医学图像
        - DICOM格式
        - NIfTI格式
        - RAW或MetalImage格式
    - 使用matplotlib、vedo和visvis对头部MRI图像进行3D可视化
        - 使用matplotlib
        - 使用visvis库
        - 使用vedo库
    - 使用medpy和itk应用滤波器
        - 使用scipy和medpy应用梯度滤波器
        - 使用ITK应用sigmoid滤波器
        - 使用ITK和opencv-python应用叠加滤波器
    - 使用ITK库进行形态学滤波
    - 使用scikit-image的逆Radon变换进行计算机断层扫描重建
    - 使用medpy的图割算法对脑部MRI图像进行分割
    - 使用tensorflow的XceptionNet对胸部X光片进行肺炎分类
- 结论
- 问题
- 参考文献

## 10. 图像处理和计算机视觉在医学成像与遥感中的应用

- 引言
- 结构
- 目标
- 医学图像处理
    - 使用tensorflow的Covid-Net从X光片检测COVID-19
    - 使用Medical Decathlon数据集的nnUNet进行前列腺图像分割
    - 使用pytorch的U-Net对脑肿瘤进行二元语义分割
        - U-Net：一种卷积神经网络
- 遥感中的计算机视觉和图像处理
    - 使用keras_segmentation库的VGG-UNet对FloodNet图像进行分割
        - VGG-UNet架构
        - FloodNet数据集
    - 使用Fastai ResNet101和EuroSAT数据集进行土地覆盖分类
        - 残差网络
        - EuroSAT数据集
    - 使用Fastai和wandb对SN7数据集进行卫星图像分割
- 结论
- 关键术语
- 问题
- 参考文献

## 11. 图像处理与计算机视觉中的杂项问题

- 引言
- 结构
- 目标
- 使用 PyTorch 进行深度梦境
- 使用感知损失的神经风格迁移
  - *使用预训练的 PyTorch 模型*
  - *使用 PyTorch ONNX 模型进行实时风格迁移*
  - *使用 TensorFlow Hub 进行任意风格的快速迁移*
- 使用预训练 PyTorch 模型进行图像着色
  - *使用 DeOldify*
  - *使用 CIC*
- 使用 t-SNE 在二维中可视化 VGG16 特征并使用 SVM 进行分类
- 从图像创建点云
  - *使用视觉变换器创建深度图*
  - *使用 Open3D 从深度图创建点云*
- 使用 opencv-python 实现增强现实
- 使用 moviepy 嵌入和播放视频
  - *添加字幕*
- 使用 GAN-CLS 从文本生成图像
- 使用无缝克隆进行图像编辑
- 使用 DALL-E 进行图像生成与编辑
  - *零样本文本到图像生成*
  - *如何通过 OpenAI API 使用 DALL-E 2*
  - *使用蒙版编辑图像*
- 结论
- 关键术语
- 问题
- 参考文献

# 索引

# 第 1 章
## 图像处理中的图像复原与逆问题

### 引言

**图像复原**是通过减少噪声、模糊或其他失真来恢复退化图像以增强其质量的过程。图像复原的目标是撤销或补偿损坏或降低图像质量的因素。退化可能由传感器噪声、运动模糊、散焦模糊（相机失焦）、光学像差和环境失真引起。当图像被某种模糊损坏时，可以估计实际的模糊函数——通常建模为**点扩散函数（PSF）**——并通过反卷积技术撤销模糊以恢复原始图像。同样，噪声退化——无论是由电子干扰、低光照条件还是压缩伪影引起——需要去噪方法，如全变分正则化、基于小波的滤波或基于深度学习的复原，来恢复图像细节。人工智能驱动的图像复原的最新进展利用基于变换器的模型、**生成对抗网络（GAN）**和自监督学习来超越传统技术增强图像质量。这些方法在处理复杂退化、盲复原场景和实际应用中表现出卓越的性能。

在本章中，我们将探索并实现基础和现代的图像复原技术，分析它们对不同类型退化的有效性，同时考虑图像处理和计算成像的最新发展。

### 结构

在本章中，我们将探讨以下主题：

- 图像复原的数学模型
- 图像处理中的逆问题
- 使用加权中值滤波进行去噪
- 用于图像复原的非盲反卷积
- 使用 Richardson-Lucy 算法的盲反卷积
- 全变分去噪
- 使用小波进行图像去噪
- 使用 opencv-python 进行非局部均值去噪
- 使用双边滤波器进行去噪
- 使用具有马尔可夫随机场先验的 MAP 贝叶斯方法进行去噪
- 使用核主成分分析对图像进行去噪

### 目标

在本章结束时，我们将能够理解图像复原的基本概念，包括影响图像的退化类型（例如，噪声、模糊）以及复原技术如何旨在逆转这些影响。我们还将识别图像复原中去噪和去模糊问题之间的区别，以及各种算法如何处理这些问题，实现非线性空间滤波技术（如加权中值滤波器）以有效减少图像中的噪声，应用使用 Python 库（例如，**opencv-python**、**SimpleITK**）的非盲反卷积技术来恢复受运动模糊或散焦模糊影响的图像，利用维纳滤波器和逆滤波器等方法，探索盲反卷积方法，包括 Richardson-Lucy 算法，以在模糊核未知时恢复图像，使用**全变分**（**TV**）去噪在去除噪声的同时保留边缘等重要特征，使用 Python 库如 **scikit-image** 或 **SimpleITK**，并实现小波去噪以使用 **pywt** 库在多个频率级别上移除噪声。理解和实现**非局部均值**（**NLM**）滤波和双边滤波，它们考虑空间和强度差异以在保留边缘的同时进行高效去噪。此外，我们将探索具有**马尔可夫随机场**（**MRF**）先验的贝叶斯去噪技术用于概率图像复原，利用核**主成分分析**（**PCA**）进行去噪，该技术将降维技术应用于图像复原问题，并使用流行的 Python 库如 **scikit-image**、**opencv-python**、**SimpleITK**、**scipy.ndimage** 和 **matplotlib** 来实现这些技术并可视化结果。通过掌握这些主题，你将能够熟练掌握如何使用各种现代技术恢复损坏的图像，以及如何在 Python 中有效地实现它们以用于实际应用。

## 图像复原的数学模型

为了形式化图像复原过程，让我们首先检查其基础数学模型，该模型描述了通过退化机制形成观测图像的过程。图像退化模型的一般形式如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_34_0.png)

**图 1.1：** *图像复原问题示意图*

*图 1.1* 表示生成模型 $g(x,y) = f(x,y) \circledast h(x,y) + n(x,y)$，其中：

- $f(x,y)$ 是原始图像（在上图中由 $x$ 表示）
- $h(x,y)$ 是 PSF，一个卷积核
- $\circledast$ 是卷积运算
- $n(x,y)$ 是噪声信号
- $g(x,y)$ 是卷积输出图像（在图中由 $y$ 表示）

当上述模型中不存在噪声时，问题简化为去模糊；有几种非盲和盲去模糊技术（我们将实现其中一些）。

当模糊核不存在时，问题简化为去噪，通常通过空间/频域滤波器完成，让我们从一种此类非线性空间滤波器的通用形式开始。

## 图像处理中的逆问题

图像处理中的逆问题是指通过数学上逆转模糊、噪声和遮挡等失真的影响，从其退化观测中估计原始图像的任务。它被称为逆问题，因为我们不是直接观察原因（例如，运动模糊），而是从退化图像中推断未知参数，本质上是逆转退化过程。虽然图像复原是逆问题的一个子集，但成像中的逆问题还包括超分辨率、图像修复和断层扫描等任务，使其成为一个超越仅恢复图像的更广泛概念。在本节中，我们将专注于退化图像的复原。

如引言部分所述，图像退化可以表示为图像与 PSF 的卷积，加上噪声 $^{[4]}$，因此可以数学建模为 $g = Af_{true} + \eta$，其中 $A$ 是表示与高斯模糊（标准差为 $\sigma$）的二维卷积的矩阵，$\eta$ 表示加性噪声（标准差为 $\theta$）。

这里 $f_{true}$ 是原始图像（我们无法获得），我们只有退化图像 $g$ 和卷积矩阵 $A$（对于非盲卷积）。我们想要获得估计值 $\hat{f}_{true}$。

这类问题通常被称为图像处理中的逆问题，我们的目标是数据估计

## 使用GMRES进行图像复原

从不充分或含噪的观测中恢复图像，这在实践中经常遇到。这是一个不适定问题，由于噪声和信息缺失，解不唯一。因此，我们的目标是获得一个近似解。

在本节中，我们将使用**正规方程**（带**正则化**）来估计原始图像。

让我们首先使用以下代码片段导入所有必需的库：

```python
%matplotlib inline
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage.filters import gaussian_filter
from skimage.metrics import peak_signal_noise_ratio as psnr
from scipy.sparse.linalg import LinearOperator, gmres
import warnings
warnings.filterwarnings('ignore') # 忽略警告
```

让我们使用**scipy.ndimage.filters**模块中的**gaussian_filter()**函数，定义与方差为$\sigma^2$的高斯模糊核的卷积过程。

使用函数**degrade()**实现退化过程，该函数首先应用卷积，然后添加方差为$\theta^2$的标准正态噪声，如以下代码块所示。

初始化$\sigma$和$\theta$变量。

```python
def A(f, sigma):
    return gaussian_filter(f, sigma)
def degrade(f, sigma, theta):
    g = A(f, sigma)
    g += theta*np.random.randn(g.shape[0], g.shape[1])
    return g
sigma, theta = 0.15, 0.075
f_true = rgb2gray(imread('images/beans.jpg'))
g = degrade(f_true, sigma, theta)
```

从退化方程可以看出，它可以表示为一个优化（**最小化**）问题，使用经典的**OLS损失函数**加上一个**岭（$L_2$）惩罚**项：

$$\min_{f} (g - Af)^T(g - Af) + \alpha f^T f$$

通过求解前述正规方程（证明它）来恢复真实图像：

$$f = (A^T A + \alpha I)^{-1} A^T g$$

从观测到的退化图像$g$中逆转退化效应以恢复真实图像$f_\alpha$的过程，作为$(A^T A + \alpha I)f_\alpha = A^T g$的解，通常被称为**反卷积**。

我们可以使用**Krylov**求解器，例如**广义最小残差法（GMRES）**来解决上述问题。

由于$A$的显式矩阵表示过大而不可行，因此向求解器传递一个计算$(A^T A + \alpha I)f_\alpha$的函数：

$$z = A^T A(f, \alpha)$$

它执行以下两步过程：

$$y = A(f)$$
$$z = A^T(y) + \alpha f$$

以下代码片段使用**scipy.sparse.linalg**模块中的函数**gmres()**求解上述方程，并获得原始图像的估计值$\hat{f}$。调用**gmres($A^T A + \alpha I$, $A^T g$)**，使用**GMRES**迭代求解由$(A^T A + \alpha I)f = A^T g$给出的线性方程组，以找到$\hat{f}$。

```python
def ATA(f, alpha=1e-2):
    y = A(f, sigma)
    z = A(y, sigma) + alpha*f
    return z
h, w = g.shape
AL = LinearOperator((w*h,w*h), ATA)
ATg = np.ravel(A(g, sigma))
f_hat = np.reshape(gmres(AL, ATg)[0], (h,w))
```

使用以下代码块绘制退化图像和复原后的图像：

```python
plt.figure(figsize=(20,10))
plt.subplot(121), plt.imshow(g), plt.title('degraded, PSNR: {:.02f}' \n    .format(psnr(f_true, g)), size=20), plt.axis('off')
plt.subplot(122), plt.imshow(f_hat), plt.title('restored, PSNR: {:.02f}' \n    .format(psnr(f_true, f_hat)), size=20), plt.axis('off')
plt.tight_layout()
plt.show()
```

运行上述代码片段后，您应该得到以下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_38_0.png)

**图 1.2：** *使用GMRES方法进行图像复原*

## 使用加权中值滤波进行去噪

当图像（二维或三维信号）通过通信信道传输一定距离时，经常会受到噪声污染。信号获取噪声的最简单模型是加性噪声，形式如下：

$$g(x,y) = f(x,y) + \eta(x,y)$$
*退化信号* &nbsp;&nbsp;&nbsp;&nbsp; *原始信号* &nbsp;&nbsp;&nbsp;&nbsp; *噪声信号*

噪声信号$\eta(x,y)$的基本假设如下：

- 噪声是**加性**的。
- 噪声是一个**随机**信号（具有**0**均值的白高斯噪声）。
- 噪声是一个**高频**信号。

同样，我们的去噪目标是从含噪图像$g(x,y)$中移除噪声$\eta(x,y)$，同时保留大部分重要的信号特征。这里，我们将使用加权中值滤波器来实现这一目标。

简单的**中值滤波器**是一种**非线性**空间滤波器，它用像素周围窗口（块）中一组像素的中值替换每个像素。这具有最小化绝对预测误差的效果。滤波器的输出可以写成如下形式：

$$Y_s = \underset{\theta}{argmin} \sum_{k \in w(s)} |X_k - \theta|$$

其中$w(s)$是围绕像素$s$的窗口。可以证明，当$\theta = \underset{k \in w(s)}{median}(X_k)$时，$Y_s$最小（参见练习中的问题1和参考文献[1]）。

**中值**滤波器对于从图像中移除**椒盐**（s&p）噪声（一种图像噪声，其中随机像素被黑色或白色值替换，类似于散落的盐和胡椒粒）特别有用。**加权中值滤波器**通过允许窗口中的某些像素对输出的影响大于其他像素，推广了中值滤波器。这里，输出写成如下形式：

$$Y_s = \underset{\theta}{argmin} \sum_{k \in w(s)} \alpha_{s-k} |X_k - \theta|$$

其中$\alpha_{s-k}$是**加权因子**，它们决定了$w(s)$中像素对输出的相对影响。一组典型的权重如下所示：

| 1 | 1 | 1 | 1 | 1 |
|---|---|---|---|---|
| 1 | 2 | 2 | 2 | 1 |
| 1 | 2 | 2 | 2 | 1 |
| 1 | 2 | 2 | 2 | 1 |
| 1 | 1 | 1 | 1 | 1 |

**图 1.3：** *加权中值滤波器的示例权重*

这个权重掩码允许更靠近当前像素的像素对输出有更强的影响。

在本节中，我们将实现加权中值滤波器函数，并将其应用于去噪一个被椒盐噪声退化的**集成电路（IC）**灰度图像。

让我们首先使用以下几行代码导入所需的库：

```python
import cv2
from skimage.util import random_noise
```

现在，让我们实现函数**weighted_median()**，该函数对图像应用**加权中值滤波器（WMF）**。该函数接受一个（含噪的）输入图像和一个用于WMF的**权重掩码**。以下是算法工作原理的逐步分解：

1. 它在图像上滑动一个核窗口（实现空间滤波器的标准方法）。
2. 接下来，对于窗口的每个位置，它按降序对窗口中的像素进行排序。然后，它按照与排序像素相同的顺序放置相应的像素权重。

$$X_{(1)}, X_{(2)}, \dots, X_{(p)}$$

$$\alpha_{(1)}, \alpha_{(2)}, \dots, \alpha_{(p)}$$

3. 最后，它通过递增索引$i_m$直到满足以下条件来确定加权中值$X_{(i_m)}$。

$$\sum_{i=1}^{i_m} \alpha_{(i)} \geq \sum_{i=i_m+1}^{p} \alpha_{(i)}$$

让我们使用python函数**weighted_median()**实现上述算法，如下一个代码片段所示。函数**np.argsort()**用于获取窗口中像素的排序索引。函数**np.cumsum()**用于在以下实现中计算权重掩码值的累积和。

```python
def weighted_median(im, mask):
    h, w = im.shape
    sz = mask.shape[0]
    im1 = im.copy()
    mask1 = mask.ravel()
    for i in range(h-sz+1):
        for j in range(w-sz+1):
            win = im[i:i+sz, j:j+sz].ravel()
            indices = np.argsort(win)[::-1]
            win, mask1 = win[indices], mask1[indices]
            csum1, csum2 = np.cumsum(mask1), np.cumsum(mask1[::-1])[::-1]
            k = 0
            while csum1[:k].sum() < csum2[k:].sum():
                k += 1
            im1[i+sz//2, j+sz//2] = win[k]
    return im1
```

现在，读取输入的灰度图像。使用**skimage.util**模块中的函数**random_noise()**向输入图像添加脉冲（**椒盐**）噪声，以获得含噪图像。

使用**numpy切片**构建上述权重掩码，如下一个代码片段所示。随后，通过调用加权中值滤波器函数对退化图像进行去噪（平滑）处理。

**加权中值滤波器**在受损图像上的应用：

```python
im = cv2.imread('images/ic.jpg', 0)
im = im / im.max()
noisy_im = random_noise(im, mode='s&p')
weight_mask = np.ones((5,5))
weight_mask[1:-1,1:-1] = 2
denoised_im = weighted_median(noisy_im, weight_mask)
```

将原始输入图像、含噪（退化）图像和去噪（恢复）输出图像并排绘制。使用 **skimage.util** 模块的 **peak_signal_noise_ratio()** 函数计算**峰值信噪比（PSNR）**，该指标通过比较重建图像与原始图像来衡量图像质量，计算公式为 **PSNR = 10 log10(MAX^2 / MSE)**，其中 **MAX** 是最大像素值，**MSE** 是**均方误差**，分别计算含噪图像和去噪图像的PSNR，并观察到恢复后PSNR显著提升。你应该得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_42_0.png)

*图1.4：使用加权中值滤波器进行图像恢复*

## 用于图像恢复的非盲反卷积

反卷积是卷积的逆运算，它是一种计算密集型的图像处理技术，用于图像恢复。通常，反卷积的目标是在已知 $g$ 和卷积核 $h$ 的情况下，从形如 $g = f \circledast h + \epsilon$ 的卷积方程中求解 $f$ 的（近似）解。在本节中，我们将讨论几种反卷积算法，并假设反卷积是**非盲**的，即描述成像系统如何模糊单个点光源的**点扩散函数（PSF）**（建模系统对理想点输入的响应）和**卷积核** $h(.)$ 是已知的。

## 使用逆滤波器进行图像反卷积

**逆**滤波器是最直接的**反卷积**方法。考虑到**空间域**中两个图像的**卷积**等价于它们在频域中**傅里叶变换**的**乘积**（根据**卷积定理**），逆滤波器试图反转这个乘法运算。

如果在空间域中，卷积运算表示为 $g(x,y) = f(x,y) \circledast h(x,y)$，那么在频域中它可以表示为简单的乘法 $G(u,v) = F(u,v) \times H(u,v)$，其中 $F, H$ 和 $G$ 分别表示 $f$（原始 $M \times N$ 图像）、$h$（卷积核）和 $g$（卷积后的图像）的二维**离散傅里叶变换**（**DFT**，将空间域图像转换为其频率分量，二维计算公式为 $F(u,v) = \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} f(x,y) e^{-2\pi i (\frac{ux}{M} + \frac{vy}{N})}$）（注意这里我们忽略了噪声，噪声对逆滤波器的影响留作练习）。一种简单的图像恢复方法是将模糊图像的DFT乘以 $H(u,v)$ 的逆：

$$\hat{F}(u, v) = \frac{G(u, v)}{H(u, v)} = F(u, v) \times \frac{H(u, v)}{H(u, v)} = F(u, v)$$

下一步是应用二维**IDFT（逆离散傅里叶变换）**，将图像从其频域表示转换回空间域，其二维计算公式为：$$\hat{f}(x, y) = \frac{1}{MN} \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} \hat{F}(u, v) e^{2\pi i \left( \frac{ux}{M} + \frac{vy}{N} \right)}$$，从而从其频域表示中获得恢复的图像 $\hat{f}$。上述方法称为**逆滤波**，其中 $\frac{1}{H(u,v)}$ 是**逆**滤波器。

然而，这种表述的问题在于 $\frac{1}{H(u,v)}$ 可能不存在/计算 $\frac{1}{H(u,v)}$ 在计算上可能不可行（例如，当 $H(u, v) \approx 0$ 时）。理想的（更稳定的）逆滤波器（也称为**伪逆滤波器**）可以近似如下：

$$\hat{F}(u, v) = \begin{cases} \frac{G(u,v)}{H(u,v)}, & \text{如果 } |H(u, v)| \geq \epsilon \\ 0, & \text{否则} \end{cases}$$

**图1.5：** *伪逆滤波器*

其中 $\epsilon$ 是一个小的阈值。另一种补偿 $H$ 中接近零的值的方法是，在使用逆滤波器 $\frac{1}{H(u,v)}$ 进行朴素逆滤波时，直接舍弃超过截止阈值的高频分量（例如，$u^2 + v^2 > \eta$），如下所示：

![](img/17b0637b2571b87cf33e7a49631647a1_45_0.png)

其中 $\eta$ 是高频阈值。

在本节中，我们将使用上述两种方法实现伪逆滤波器，并恢复一幅退化图像。让我们从使用以下代码行导入所需的库开始：

```python
from scipy import signal
import scipy.fftpack as fp
from skimage.io import imread
from skimage.color import rgb2gray
from mpl_toolkits.mplot3d import Axes3D
from matplotlib.ticker import LinearLocator, FormatStrFormatter
```

让我们使用函数 **convolve2d()** 实现频域卷积，注意在执行频域乘法卷积之前，我们必须确保**PSF**（卷积**核**）被正确填充，使其形状与图像形状完全相等。我们还将实现**伪逆滤波器**并使用后处理截止，如下一个代码片段所示：

```python
def convolve2d(im, psf, k):
    M, N = im.shape
    freq = fp.fft2(im)
    assert(k % 2 == 1 and k > 0 and k <= min(M,N))
    # 假设：min(M,N) >= k > 0, k为奇数, kxk核
    psf = np.pad(psf, (((M-k)//2,(M-k)//2+(1-M%2)), ((N-k)//2,(N-k)//2+(1-N%2))), mode='constant')
    freq_kernel = fp.fft2(fp.ifftshift(psf))
    return np.abs(fp.ifft2(freq*freq_kernel))

def inverse_filter_cutoff(y, h, eta):
    Hf = fp.fft2(fp.ifftshift(h))
    M, N = Hf.shape
    u, v = np.meshgrid(range(N), range(M))
    indices = np.sqrt(u**2 + v**2) <= eta
    Hf[indices] = np.ones((M,N))[indices] / Hf[indices]
    Hf[np.sqrt(u**2 + v**2) > eta] = 0
    Yf = fp.fft2(y)
    I = Yf*Hf
    im = np.abs(fp.ifft2(I))
    return im, Hf

def pseudo_inverse_filter(y, h, epsilon):
    Hf = fp.fft2(fp.ifftshift(h))
    M, N = Hf.shape
    Hf[(np.abs(Hf)<epsilon)] = 0
    indices = np.where((np.abs(Hf)>=epsilon))
    Hf[indices] = np.ones((M,N))[indices] / Hf[indices]
    Yf = fp.fft2(y)
    I = Yf*Hf
    im = np.abs(fp.ifft2(I))
    return im, Hf
```

让我们定义以下函数来绘制频率**谱**，包括二维（作为**热图**）和三维（作为**曲面图**）：

```python
def plot_freq_filter(F, title, size=20):
    plt.imshow(20*np.log10( 0.01 + np.abs(fp.fftshift(F))), cmap='inferno')
    plt.title(title, size=size), plt.colorbar(orientation='horizontal')

def plot_freq_spec_3d(freq):
    fig = plt.figure(figsize=(10,10))
    ax = fig.gca(projection='3d')
    Y = np.arange(-freq.shape[0]//2,freq.shape[0]-freq.shape[0]//2)
    X = np.arange(-freq.shape[1]//2,freq.shape[1]-freq.shape[1]//2)
    X, Y = np.meshgrid(X, Y)
    Z = (20*np.log10(0.01 + fp.fftshift(freq))).real
    surf = ax.plot_surface(X, Y, Z, cmap=plt.cm.inferno, linewidth=0, antialiased=True)
    ax.zaxis.set_major_locator(LinearLocator(10))
    ax.zaxis.set_major_formatter(FormatStrFormatter('%.02f'))
    plt.show()
```

现在，让我们创建几幅使用两种不同模糊核的退化（灰度）图像，首先使用**高斯模糊**，然后使用**运动模糊**核，并使用**伪逆**滤波器（使用函数 **inverse_filter_cutoff()** 和 **pseudo_inverse_filter()**）恢复每种情况下的退化版本，使用**PSNR**指标比较去噪图像的质量，并绘制频率谱，使用以下代码片段。

## 高斯模糊核

高斯模糊核（在图像处理中）是一个核（矩阵或二维数组），用于通过高斯分布对像素值进行平均来平滑（或模糊）图像，从而减少噪声和细节。它对周围像素应用加权平均，中心像素权重最高，离中心越远的像素权重越低，遵循高斯（钟形曲线）的形状。

数学上，二维高斯函数定义为：

$$G(x, y) = \frac{1}{2\pi\sigma^2} e^{-\frac{x^2+y^2}{2\sigma^2}}$$

其中：

- $x, y$ 是相对于核中心的像素坐标
- $\sigma$ 是标准差（控制模糊程度）
- $G(x, y)$ 根据像素到中心的距离给出每个像素的权重

核值由此高斯函数导出并归一化，使其总和为1，确保图像亮度不变。图像与此核进行卷积以产生模糊效果。以下Python代码片段展示了如何使用逆滤波器恢复退化图像（使用高斯核模糊）：

```python
(M, N), k, sigma2, nsigma2 = im.shape, 15, 0.125, 0.0025
```

im = rgb2gray(imread('images/house.jpg'))
kernel = np.outer(signal.windows.gaussian(k, sigma2), signal.windows.gaussian(k, sigma2))
im_blur = convolve2d(im, kernel, k) #, mode='same')
im_cor = random_noise(im_blur, var=nsigma2)
freq = fp.fft2(im_cor)
epsilon = 1e-3
eta = 1 / epsilon
kernel = np.pad(kernel, (((M-k)//2,(M-k)//2+1), ((N-k)//2,(N-k)//2+1)), mode='constant')
im_res_cutoff, F_cutoff = inverse_filter_cutoff(im_cor, kernel, eta)
im_res_pseudo, F_pseudo = pseudo_inverse_filter(im_cor, kernel, epsilon)

上述Python代码演示了通过应用**逆**滤波器对退化图像进行图像复原的过程。以下是其工作原理的分解说明：

- **定义图像参数：**
  - **M, N：** 图像的尺寸。
  - **k：** 模糊核的大小。
  - **sigma2：** 用于生成高斯核的标准差（控制模糊强度）。
  - **nsigma2：** 添加到模糊图像上的噪声方差。
- **图像加载与转换：** 图像被加载并使用 **rgb2gray(imread(.))** 转换为灰度图。
- **生成模糊核：** 使用 **signal.windows.gaussian()** 创建一个高斯模糊核，该函数生成一维高斯函数，然后利用高斯函数在二维中的**可分离性**，通过 **np.outer()** 形成二维核。
- **模糊图像：** 使用 **convolve2d()** 将图像与高斯核进行卷积以实现模糊，其中二维卷积在数学上定义为：$(f \circledast h)(x,y) = \sum_m \sum_n f(m,n)h(x-m,y-n)$，其中 $f$ 和 $h$ 分别代表图像和核。
- **添加噪声**：使用 **random_noise()** 向模糊图像添加方差为 **nsigma2** 的随机噪声，以模拟带噪声的退化图像。
- **退化图像的FFT**：使用 **fp.fft2()** 通过**快速傅里叶变换**（FFT）将退化（模糊且带噪）图像变换到频域。
- **逆滤波器应用**：
  - **核填充**：使用 **np.pad()** 将核填充以匹配图像大小。
  - **逆滤波器**：应用以下两种逆滤波器的变体：
    - **截止逆滤波器 (inverse_filter_cutoff())**：此方法应用频域截止，使用核的逆（带有阈值 **eta**）来限制高频噪声。
    - **伪逆滤波器 (pseudo_inverse_filter())**：此方法使用正则化的伪逆方法来稳定求逆过程，使用 **epsilon** 避免除以小值。

两种滤波器都试图消除模糊和噪声退化，从而复原图像。如果你运行上述代码片段，并使用上述两种实现方法绘制退化和复原图像（以及频谱的幅度），你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_50_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_50_1.png)

**图 1.7：** 使用（伪）逆滤波器进行图像复原

如果你以三维方式绘制频谱的幅度，你将得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_50_2.png)

**图 1.8：** 退化图像与复原图像的频谱

正如我们在上一节所看到的，**高斯模糊**核通过将图像与二维高斯函数进行卷积，对图像施加对称的、**各向同性**的平滑效果，该函数为靠近中心的像素分配更高的权重。它通常用于降低噪声或创建柔焦效果。相比之下，**运动模糊**核通过沿特定方向和距离平均像素强度来模拟物体运动或相机抖动的效果。与高斯模糊不同，**运动模糊**是方向性的且**各向异性**的，导致产生拉长的条纹以模拟感知到的运动。它们服务于不同的目的：高斯模糊侧重于均匀平滑，而运动模糊则捕捉运动的方向性。

## 运动模糊核

图像处理中的运动模糊核用于模拟曝光期间相机或物体移动的效果，导致图像沿运动方向出现拖影。它是一个**线性滤波器**，沿模糊方向的直线平均像素值，从而产生运动的外观。

在数学上，**运动模糊**核通常表示为一个二维矩阵，其中非零值在**模糊方向**上形成一条具有相等权重的线。例如，一个简单的大小为 $N \times N$ 的水平运动模糊核可以写成以下矩阵（第一行全为1，矩阵其余元素全为0）：

$$K = \frac{1}{N} \begin{bmatrix} 1 & \cdots & 1 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & 0 \end{bmatrix}$$

在前面的例子中，核的第一行有 $N$ 个非零元素（都等于 $1/N$），模拟沿长度为 $N$ 的水平路径进行均匀平均。图像与该核进行卷积，导致沿指定运动方向产生模糊效果。

对于垂直或对角线运动模糊，核中的非零值将分别沿垂直或对角线排列。通过调整核的方向，可以将一般运动模糊扩展到其他方向。

现在让我们使用以下代码片段，利用运动模糊对图像进行退化，并使用**逆滤波器**进行**（去模糊）**复原：

```
im = rgb2gray(imread('images/car.jpg'))
(M, N), k = im.shape, 21  # k x k kernel
kernel = np.zeros((k, k)) # construct a 21 x 21 motion-blur kernel
kernel[int((k-1)/2), :] = np.ones(k) # fill middle row of kernel matrix with 1s
kernel = kernel / k
im_blur = convolve2d(im, kernel, k)
im_cor = im_blur
freq = fp.fft2(im_cor)
kernel = np.pad(kernel, (((M-k)//2,(M-k)//2+1), ((N-k)//2,(N-k)//2+1)), mode='constant')

epsilon = 10e-3
im_res_pseudo, F_pseudo = pseudo_inverse_filter(im_cor, kernel, epsilon)
```

上述代码片段中的几个步骤需要更多解释：

1. **创建运动模糊核：**
   a. 创建一个 k x k 的零矩阵（**kernel = np.zeros((k, k))**）。
   b. 将该矩阵的中间行填充为1（**kernel[int((k-1)/2), :] = np.ones(k)**）以模拟**水平运动模糊**。
   c. 核通过除以 k 进行归一化，以确保所有元素之和为1，从而确保正确的模糊效果。
2. **模糊图像：**
   a. 使用 **convolve2d()** 将图像与运动模糊核进行卷积以实现模糊。这模拟了图像上的运动模糊效果。
   b. 在这种情况下，没有添加额外的噪声；退化图像 **im_cor** 就是模糊图像。如果你运行上述代码片段，并在**空间**和**频率**域中绘制**运动模糊**和**去模糊**（复原）图像，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_53_0.png)

如果你以三维方式绘制频谱的幅度，你将得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_54_0.png)

**图 1.10：** 图像、模糊核、模糊图像和复原图像的频谱

## 模拟散景模糊

**散景效果**是一种令人愉悦的视觉效果，它通常能增强照片的美感。让我们了解如何创建这种效果。光线（来自光源）被场景中的物体反射，相机镜头将其聚焦到成像平面上。看起来清晰的点是那些落在一定距离范围内的点，其余的点则显得失焦（太远/太近）。在这些点中，亮点（例如光源）产生的弥散圆比暗点产生的更明显（由于对比度效应）。这种现象被称为散景效果。在本节中，你将学习如何使用Python代码和二维卷积来*模拟*这种效果。让我们首先使用以下方式导入所需的库from skimage.color import rgb2gray, rgba2rgb

考虑一个位于黑色图像中心的白色像素。让我们将这个图像在所有方向上移动一个像素，并将结果累加起来。这会将白色像素涂抹到其相邻像素上。

让我们实现函数 **apply_bokeh_blur()** 来模拟这种效果。该函数接受两个参数：一个输入图像和一个二值掩码图像（黑色背景左下角的一个小白色星形/六边形/圆形），两者形状相同。从一个空白的输出图像开始，涂抹效果将在此累积。

对于掩码图像中的每个白色像素 $P(i,j)$，使用函数 **np.roll()** 将输入彩色图像按 $(i,j)$ 移动，使用 **func()**（例如，一个三次函数）增强效果，并将其乘以掩码像素值，然后将结果添加到输出图像中。

最后，对像素值进行归一化，如以下代码片段所示：

```
def func(x):
    return x**3
def apply_bokeh_blur(img, mask):
    h, w = mask.shape
    out = np.zeros(img.shape)
    total = 0
    for i in range(h):
        for j in range(w):
            if mask[i, j] != 0:
                out += mask[i, j] * func(np.roll(img, (i,j), (0,1)))
                total += mask[i, j]
    out /= total
    out /= out.max()
    return out
```

读取圣诞树的输入RGB彩色图像。让我们使用一个黑色图像，左下角有一个小白色星形（掩码）作为掩码图像。使用输入图像和掩码图像调用函数 **apply_bokeh_blur()**，以获得具有所需效果的输出图像。

```
mask = rgb2gray(rgba2rgb(imread('images/xmask.png')))
img = cv2.resize(imread('images/xtree.png') / 255, mask.shape[::-1])
out = apply_bokeh_blur(img, mask)
```

使用 **bokeh blur** 绘制输入图像和输出图像。通过改变掩码的形状（例如，使用六边形掩码代替）来创建视觉上有趣的结果；你应该得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_56_0.png)

*图 1.11：对图像应用散景模糊*

## 使用 opencv-python 进行维纳反卷积

当噪声水平较高时，逆滤波器表现不佳。维纳滤波器是逆滤波器的改进版本，它在频域中工作，并使用先验**正则化**（对信噪比低的高频项进行惩罚）。正则化参数通常需要手动调整。请参考下图了解维纳反卷积的示例：

$$G(u,v) = H(u,v) F(u,v) + N(u,v)$$

目标 $\min_{W} E[(f - \hat{f})^2]$
$= \min_{W} E[|F(u,v) - \hat{F}(u,v)|^2]$ 根据帕塞瓦尔定理

约束条件 $\hat{F}(u,v) = G(u,v)W(u,v)$

解：
$W(u,v) = \frac{H^*(u,v)}{|H(u,v)|^2 + \frac{|N(u,v)|^2}{|F(u,v)|^2}} = \frac{H^*(u,v)}{|H(u,v)|^2 + K}$

$= \frac{1}{H(u,v)} \cdot \frac{|H(u,v)|^2}{|H(u,v)|^2 + \frac{|N(u,v)|^2}{|F(u,v)|^2}}$
逆滤波器 1/SNR

$W(u,v) = \frac{H^*(u,v)}{|H(u,v)|^2 + \lambda |\Lambda_D|^2}$
scikit-image restoration 的 wiener()
平衡拉普拉斯算子的频率响应

**图 1.12：** 维纳反卷积

维纳滤波器的频率响应可以表示为：

$$W(u,v) = \frac{1}{H(u,v)} \frac{1}{1 + 1/(|H(u,v)|^2 SNR)}$$

其中 **SNR**，即**信噪比**，是原始图像（信号）与噪声的频率响应之比。以下是简要说明：

- 首先注意，对于某个频率 $(u,v)$，$\lim_{N(u,v) \to \infty} SNR = 0$ 且 $\lim_{N(u,v) \to 0} SNR = \infty$。
- 当噪声为 **0**（即 $SNR$ 为 $\infty$）时，维纳滤波器简化为*逆滤波器*，即

$$\lim_{N(u,v) \to 0} W(u, v) = \frac{1}{H(u,v)} \cdot \frac{1}{1+0} = \frac{1}{H(u,v)}.$$

- 随着某些频率上噪声的增加，导致 SNR 比率下降，维纳滤波器根据其滤波后的 SNR 比率衰减频率，因为 $\lim_{N(u,v) \to \infty} W(u, v) = \frac{1}{H(u,v)} \cdot \frac{1}{\infty} = 0$。
- $\lambda$ 参数在数据项和正则化项之间进行平衡。

在本节中，我们将再次实现 **维纳滤波器** 来去模糊退化图像，但这次使用 **opencv-python (cv2)** 库函数。它展示了如何使用 DFT 对具有用户定义 **PSF** 的图像应用 **维纳反卷积**。

让我们首先实现函数 **blur_edge()** 来对图像应用 **高斯模糊**。同时，实现函数 **motion_kernel()** 和 **defocus_kernel()** 分别创建运动模糊和散焦模糊核。函数 **deconvolve()** 实现维纳反卷积，如下所示：

```
def blur_edge(img, d=31):
    h, w = img.shape[:2]
    img_pad = cv2.copyMakeBorder(img, d, d, d, d, cv2.BORDER_WRAP)
    img_blur = cv2.GaussianBlur(img_pad, (2*d+1, 2*d+1), -1)[d:-d,d:-d]
    y, x = np.indices((h, w))
    dist = np.dstack([x, w-x-1, y, h-y-1]).min(-1)
    w = np.minimum(np.float32(dist)/d, 1.0)
    return img*w + img_blur*(1-w)
def motion_kernel(angle, d, sz=63):
    kern = np.ones((1, d), np.float32)
    c, s = np.cos(angle), np.sin(angle)
    A = np.float32([[c, -s, 0], [s, c, 0]])
    sz2 = sz // 2
    A[:,2] = (sz2, sz2) - np.dot(A[:,:2], ((d-1)*0.5, 0))
    kern = cv2.warpAffine(kern, A, (sz, sz), flags=cv2.INTER_CUBIC)
    return kern
def defocus_kernel(d, sz=63):
    kern = np.zeros((sz, sz), np.uint8)
    cv2.circle(kern, (sz, sz), d, 255, -1, cv2.LINE_AA, shift=1)
    kern = np.float32(kern) / 255
    return kern
def deconvolve(img, kern):
    kern /= kern.sum()
    kern_pad = np.zeros_like(img)
    kh, kw = kern.shape
    kern_pad[:kh, :kw] = kern
    freq = cv2.dft(img, flags=cv2.DFT_COMPLEX_OUTPUT)
    kern_freq = cv2.dft(kern_pad, flags=cv2.DFT_COMPLEX_OUTPUT, nonzeroRows=kh)
    kern_freq2 = (kern_freq**2).sum(-1)
    kern_wiener = kern_freq / (kern_freq2 + noise)[...,np.newaxis]
    res = cv2.mulSpectrums(freq, kern_wiener, 0)
    res = cv2.idft(res, flags=cv2.DFT_SCALE | cv2.DFT_REAL_OUTPUT)
    res = np.roll(res, -kh//2, 0)
    res = np.roll(res, -kw//2, 1)
    return res
```

将输入图像作为灰度图像读取，并如下所示对图像应用 **高斯模糊**：

```
img = cv2.imread('images/barbara.jpg', cv2.IMREAD_GRAYSCALE)
img = np.float32(img) / 255
img = blur_edge(img)
angle, d, snr = np.deg2rad(135), 22, 25
noise = 10**(-0.1*snr)
```

通过应用 **散焦模糊** 核使图像散焦，然后使用如下定义的 **deconvolve()** 函数恢复散焦图像：

```
kern_defocus = defocus_kernel(d)
img_defocussed = cv2.filter2D(img,-1, kern_defocus) # 应用散焦模糊
res_defocussed = deconvolve(img_defocussed, kern_defocus)
```

接下来，对原始图像应用 **运动模糊**，然后使用如下定义的 **deconvolve()** 函数恢复散焦图像：

```
kern_blur = motion_kernel(angle, d)
img_blur = cv2.filter2D(img,-1, kern_blur) # 应用运动模糊
res_blur = deconvolve(img_blur, kern_blur)
```

绘制原始图像以及散焦和运动模糊核。你应该得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_60_0.png)

**图 1.13：** 带有散焦和运动模糊核的输入（Barbara）图像

现在，如果你绘制散焦、模糊和恢复后的图像，你应该得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_60_1.png)

**图 1.14：** 使用维纳滤波器反卷积恢复散焦/运动/模糊图像

## 使用 scikit-image 的无监督维纳滤波器进行反卷积

无监督维纳算法使用数据学习算法（基于迭代随机 **Gibbs 采样器**）来获得自调谐的正则化参数。该算法基于线性模型，因此速度很快，但可能无法像非线性方法（例如，**TV 恢复**，我们将在本章后面探讨）那样恢复清晰的边缘。

从 **贝叶斯** 的角度来看，反卷积（估计）图像可以定义为后验均值（由所有可能图像按其概率加权求和定义）。但由于精确求和难以处理，该算法使用 **马尔可夫链蒙特卡洛** (MCMC) 模拟从后验分布中抽取图像（更频繁地抽取高概率图像，较少抽取低概率图像），然后计算样本的经验均值。

在本节中，我们将使用 **skimage.resoration** 模块中实现的 **无监督维纳滤波器** 来反卷积和恢复因噪声而退化的图像（我们还将使用 **scipy.signal** 实现的 **维纳滤波器**，我们将把恢复图像质量的比较以及无监督维纳的 Gibbs 采样器参数调优留给感兴趣的读者作为练习）。

让我们首先导入所有需要的库，如下所示：

```
from skimage import color, restoration
from scipy.signal import convolve2d
```

读取 cameraman 灰度图像，并使用 **盒式模糊**（例如，一个 5×5 的全 1 核，除以 25 进行归一化，以将每个像素与其 5×5 邻域进行平均）进行退化，并且

## 使用 Richardson-Lucy 算法进行非盲去卷积

Richardson-Lucy 算法，也称为 **Lucy-Richardson 去卷积** [9]，是一种迭代过程，用于恢复被已知点扩散函数模糊的原始图像。它是一种用于图像复原的迭代**贝叶斯**算法。该算法的迭代更新步骤如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_64_0.png)

由于**点扩散函数（PSF）** $g(x)$ 是已知的，我们只需专注于通过迭代上述方程直至收敛来找到复原后的 $f(x)$。算法启动需要一个复原图像的初始猜测 $f_0(x)$。在后续迭代中，估计值与真实物体的较大偏差在早期阶段会迅速减小，而更精细的细节则在后期迭代中逐渐恢复。该算法的优点包括：如果初始猜测 $f_0(x) \geq 0$，则具有非负性约束；并且在迭代过程中保持总能量守恒。

现在，让我们使用 **skimage.restoration** 模块的实现，通过 **Richardson-Lucy 去卷积**算法来复原一幅退化图像。该算法基于一个 PSF，该 PSF 被描述为光学系统的脉冲响应。模糊图像通过多次迭代逐渐变得清晰，迭代次数（**num_iter**）需要手动调整。

首先，读取输入的 **cameraman** 图像，并将其转换为灰度图。然后，使用一个 5×5 的盒式核对图像进行卷积以使其模糊，并使用函数 **np.random.poisson()** 添加速率参数为 $\lambda$ 的随机**泊松噪声**，从而获得退化图像，如以下代码片段所示：

```python
im = color.rgb2gray(imread('images/cameraman.jpg'))
im_noisy = im.copy()
psf = np.ones((5, 5)) / 25
im_noisy = convolve2d(im_noisy, psf, 'same')
im_noisy += (np.random.poisson(lam=25, size=im.shape) - 10) / 255.
```

接下来，使用 **Richardson-Lucy** 算法（**非盲**版本且已知 **PSF**）复原图像，使用 **scikit-image** 的 restoration 模块中的 **richardson_lucy()** 函数，如以下代码片段所示，尝试不同的迭代次数（例如 20、50 等）。
该函数接受以下参数，相关参数描述如下：

- **image**：退化的输入图像。
- **psf**：点扩散函数（模糊核）。
- **num_iter**：指定更新过程的迭代次数，充当正则化超参数。

该函数返回去卷积（复原）后的图像，如下所示：

```python
deconvolved_RL = restoration.richardson_lucy(im_noisy, psf, num_iter=20)
```

绘制不同迭代次数下的复原图像，以及输入图像和噪声图像。你应该得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_66_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_66_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_66_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_66_3.png)

图 1.17：使用（非盲）Richardson-Lucy 算法复原退化的 cameraman 图像

## 使用 Richardson-Lucy 算法进行盲去卷积

到目前为止，我们讨论了使用**非盲去卷积**技术进行图像复原，其中**点扩散函数（PSF）**是**已知**的。在这种情况下，图像复原简化为一个逆滤波问题。然而，在**盲去卷积**中，**PSF**是**未知**的，我们需要一个迭代算法来同时估计 **PSF** 和潜在（真实）**图像**。**Richardson-Lucy (RL)** 算法最初是为泊松噪声模型下的**最大似然 (ML) 去卷积**开发的，后来通过迭代 PSF 估计框架 [10] 扩展到处理盲去卷积情况。

### 数学基础

在标准的**非盲 Richardson-Lucy** 去卷积中，通过固定**已知的 PSF** 来迭代估计图像。对于观测到的退化图像 $c(x)$，图像更新执行如下：

$$f^{(k+1)}(x) = f^{(k)}(x) \cdot \left( \frac{c(x)}{(f^{(k)}*g)(x)} * g^*(-x) \right) \quad (1)$$

其中：

- $f^{(k)}(x)$：第 $k$ 次迭代时真实图像的估计值，
- $g(x)$：点扩散函数（PSF），
- $*$：卷积算子，
- $g^*(-x)$：翻转后的 PSF。

在**盲 Richardson-Lucy** 算法中，真实图像 $f(x)$ 和 PSF $g(x)$ 都是未知的，通过交替步骤进行估计：

- **图像更新**：固定 PSF $g$，使用公式 (1) 更新 $f$。
- **PSF 更新**：固定图像 $f$，使用类似的更新步骤计算 $g$：

$$g^{(i+1)}(x) = g^{(i)}(x) \cdot \left( \frac{c(x)}{(f*g^{(i)})(x)} * f^*(-x) \right) \quad (2)$$

这种交替过程持续进行若干次外部迭代。迭代索引：

- $k$：图像更新迭代
- $i$：PSF 更新迭代

### 算法概述

在第 $k$ 次外部迭代中，假设当前图像估计值为 $f^k$，算法：

1. 使用当前 PSF 估计值 $g^k$，通过 RL 公式更新 $f^k$。
2. 然后，使用更新后的图像 $f^k$，更新 PSF $g^{k+1}$。
3. 重复此交替过程，直到达到固定迭代次数或收敛。

为图像 $f_0^0(x)$ 和 PSF $g_0^0(x)$ 提供初始猜测，并重复执行上述步骤。

### 代码实现

现在让我们使用 Python 实现**盲 Richardson-Lucy 去卷积**。首先，像往常一样导入所需的库：

```python
from skimage import color, io
from scipy.signal import gaussian, convolve2d
from skimage.metrics import peak_signal_noise_ratio as psnr
import numpy as np
import matplotlib.pyplot as plt
```

定义函数 **richardson_lucy_blind()**，它使用 **Richardson-Lucy (RL) 算法**执行**盲图像去卷积**。在盲去卷积中，**潜在（真实）图像** $f(x)$ 和**点扩散函数（PSF）** $g(x)$ 都是未知的，必须从模糊且带噪声的观测 $b(x)$ 中**同时估计**。
该函数在以下步骤之间交替进行：

- **图像更新**（固定 **PSF** $g$，更新 $f$）。
- **PSF 更新**（固定图像 $f$，更新 $g$）。

这通过 **n_psf_updates** 次外部迭代（即盲更新）完成，并且在每次外部迭代中，图像通过 **n_image_updates** 次内部迭代进行更新（假设当前 PSF 是正确的），如以下代码片段所示。下表总结了函数内部执行的算法步骤：

| 步骤 | 目的 | 公式 |
| :--- | :--- | :--- |
| 图像更新 | 使用当前 PSF $g$ 精炼潜在图像 $f$ | $f^{(k+1)} = f^{(k)} \cdot \left( \frac{b}{f * g} * g^* \right)$ |
| PSF 更新 | 使用当前图像 $f$ 精炼模糊核 $g$ | $g^{(i+1)} = g^{(i)} \cdot \left( \frac{b}{f * g} * f^* \right)$ |
| 归一化 | 确保 PSF 有效性 | $\sum_x g(x) = 1, g(x) \geq 0$ |

**表 1.1：** *函数内部执行的算法步骤*

该函数返回复原后的图像和估计的 PSF，如以下代码片段所示：

```python
def richardson_lucy_blind(b, f_init, g_init,
                        n_psf_updates=10, n_image_updates=10):
    """
    盲 Richardson-Lucy 去卷积（修正版）。
    参数：
        b : 2D np.ndarray
            模糊且带噪声的输入图像。
        f_init : 2D np.ndarray
            真实图像的初始猜测。
        g_init : 2D np.ndarray
            PSF 的初始猜测（必须归一化）。
        n_psf_updates : int
            外部迭代次数（PSF 更新）。
        n_image_updates : int
            内部迭代次数（图像更新）。
    
    返回：
        f : 2D np.ndarray
            复原后的图像。
        g : 2D np.ndarray
            估计的 PSF。
    """
    eps = 1e-7  # 防止除以零的小常数
    f = f_init.copy()
    g = g_init.copy()
```

for i in range(n_psf_updates):
    # --- 固定PSF并更新图像 ---
    for k in range(n_image_updates):
        conv_fg = convolve2d(f, g, mode='same', boundary='wrap')
        relative_blur = b / (conv_fg + eps)
        correction = convolve2d(relative_blur,
                                np.flip(np.flip(g, axis=0), axis=1),
                                mode='same', boundary='wrap')
        f *= correction
    # --- 固定图像并更新PSF ---
    conv_fg = convolve2d(f, g, mode='same', boundary='wrap')
    relative_blur = b / (conv_fg + eps)
    g *= convolve2d(f, relative_blur, mode='valid', boundary='wrap')

    # 归一化PSF以保持能量
    g = np.clip(g, 0, None) # 确保非负
    g /= np.sum(g)
return f, g
```

读取*Lena*灰度图像作为输入。应用 $5 \times 5$ 高斯核（使用函数 **gaussian_kernel()**）对图像进行模糊，并添加高斯噪声（使用函数 **np.random.randn()**）使图像退化，如下方代码片段所示：

```
def gaussian_kernel(size=5, sigma=1):
    """生成二维高斯核。"""
    g1d = gaussian(size, std=sigma)
    kernel = np.outer(g1d, g1d)
    kernel /= np.sum(kernel) # 归一化
    return kernel

im = io.imread('images/lena.jpg', True)
psf_true = gaussian_kernel(5, 5) #np.ones((5,5)) / 25
blurred = convolve2d(im, psf_true, 'same', boundary='wrap')
noisy = blurred + 0.25 * np.random.randn(*blurred.shape)
```

使用退化图像本身初始化图像估计（**f_init**），并使用一个平坦的盒式核初始化PSF估计（**g_init**）作为起点。调用函数 **richardson_lucy_blind()** 对退化图像应用盲反卷积，以同时估计模糊核（**g_estimated**）并恢复图像（**f_restored**），如下方代码片段所示：

```
### 初始猜测
f_init = noisy.copy()
g_init = np.ones((5,5)) / 25  # 平坦猜测
g_init = np.random.random((5, 5))
g_init /= np.sum(g_init)
### 执行盲反卷积
f_restored, g_estimated = richardson_lucy_blind(noisy, f_init, g_init)
```

绘制恢复后的图像以及原始和退化图像（计算PSNR值），你应该会得到如下图所示的图形（注意恢复图像中PSNR的提升）：

![](img/17b0637b2571b87cf33e7a49631647a1_71_0.png)

**图 1.18：** 使用（盲）Richardson-Lucy算法恢复退化的Lena图像

## 全变差去噪

TV去噪是一种经典的图像处理技术，旨在恢复图像的同时保留重要特征（如边缘）。它基于自然图像通常具有稀疏梯度的思想——这意味着它们大多是分段平滑的，在边缘处有急剧的过渡。TV方法试图通过最小化全变差范数来利用这一特性，促进在均匀区域平滑的同时保持尖锐的不连续性。

TV去噪方法假设信号中过高的全变差是由过多/虚假的细节引起的。目标是通过减少（退化）图像的全变差来去除不需要的但保留重要的细节（例如边缘），使其与原始图像保持紧密匹配。这被称为**Rudin-Osher-Fatemi**（ROF）模型[5]。最初的TV正则化方法针对高斯噪声下的图像去噪，但它已发展成为一种更通用的逆问题技术。

在本节中，我们将使用**skimage.restoration**中的函数来实现TV去噪。

## 使用Rudin-Osher-Fatemi算法进行TV去噪

TV正则化是一种最初由*Rudin*、*Osher*和*Fatemi*为**加性高斯白噪声**（AWGN）图像去噪开发的技术。他们提出将去噪图像 u 估计为以下最小化问题的解：

$$\min_{u \in BV(\Omega)} \|u\|_{TV(\Omega)} + \frac{\lambda}{2} \int_{\Omega} (f(x) - u(x))^2 dx$$

其中 $\lambda$ 是一个正参数，这里第一项用于**正则化**，第二项代表**数据保真**项，它依赖于噪声模型。这个 $L_2$-TV 问题被称为 **ROF** 问题。

去噪被作为一个无限维最小化问题来执行，其中搜索空间是所有**有界变差**（BV）图像。$BV(\Omega)$ 指定义在域 $\Omega$ 上的（具有有界变差的）函数族，$TV(\Omega)$ 是域上的全变差，$\lambda$ 是一个惩罚项。当 $u$ 光滑时，全变差等价于梯度幅值的积分：

$$\|u\|_{TV(\Omega)} = \int_{\Omega} \|\nabla u\| dx$$

其中 $\|\cdot\|$ 是欧几里得范数。那么，最小化问题的目标函数变为：

$$\min_{u \in BV(\Omega)} \int_{\Omega} \left[ \|\nabla u\| + \frac{\lambda}{2}(f - u)^2 \right] dx$$

使用**欧拉-拉格朗日方程**最小化上述泛函 $^{[6]}$ 得到以下**偏微分方程（PDE）**：

$$\begin{cases} \nabla \cdot \left( \frac{\nabla u}{\|\nabla u\|} \right) + \lambda(f - u) = 0, & u \in \Omega \\ \frac{\partial u}{\partial n} = 0, & u \in \partial \Omega \end{cases}$$

以下是ROF方程的时间相关版本：

$$\frac{\partial u}{\partial t} = \nabla \cdot \left( \frac{\nabla u}{\|\nabla u\|} \right) + \lambda(f - u)$$

在本节中，你将学习如何使用**scikit-image**实现的TV去噪（使用**Chambolle**提出的算法）对图像进行去噪，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_74_0.png)

TV去噪试图最小化图像的全变差（这大致等价于图像梯度范数的积分），并经常产生卡通般的（分段常数）图像。

让我们从导入所需的库开始，使用以下代码片段。注意**scikit-image**库的版本必须 ≥ 0.14。

```python
import skimage
print(skimage.__version__) # 应该 >= 0.14
from skimage.restoration import denoise_tv_chambolle
# 0.17.2
```

读取图像，将其转换为灰度图，并使用函数 **np.random.normal()** 向图像添加高斯噪声，如下所示：

```python
im = 255*rgb2gray(imread('images/cameraman.jpg'))
noisy = im + np.random.normal(loc=0, scale=im.std() / 4, size=im.shape)
```

使用来自 **scikit-image restoration** 模块的函数 **denoise_tv_chambolle()** 来实现 **TV去噪**。该函数接受以下参数：

- **image**：要进行去噪的输入图像。
- **weight**：去噪权重。较大的权重导致更强的去噪效果（以牺牲对输入图像的保真度为代价）。
- **n_iter_max**：要运行以进行优化的最大迭代步数。

它返回去噪后的图像。以下代码片段展示了如何使用该函数对带噪声的**cameraman**灰度图像进行去噪。去噪强度由权重参数控制；较高的值导致更强的平滑效果。测试了不同的权重值（10、25、50和100）以观察对图像质量的影响：

```
for weight in [10, 25, 50, 100]:
    tv_denoised = denoise_tv_chambolle(noisy, weight=weight)
```

下图显示了原始图像、带噪声图像以及使用不同权重进行TV去噪后的图像：

![](img/17b0637b2571b87cf33e7a49631647a1_76_0.png)

如*图1.20*所示，随着我们不断增加**权重**，我们得到更强的**去噪**效果，但代价是**保真度**下降（例如，**纹理被压平**）。

## Chambolle与Bregman的TV去噪对比

在本节中，我们将使用**skimage.restore**模块函数，通过**分裂Bregman**优化[5]来实现全变差去噪。如前所述，TV去噪（也称为TV正则化）试图通过最小化全变差能量（由**ROF**模型公式化）$\min_u \frac{1}{2} \| u - f \|_2^2 + \lambda \| \nabla u \|_1$ 从带噪声图像（f）中恢复出去噪图像（u）。

- 第一项 $\frac{1}{2} \| u - f \|_2^2$ 鼓励与观测图像相似。
- 第二项 $\| \nabla u \|_1$ 惩罚大的梯度，在平滑噪声的同时保留边缘。
- $\lambda$ 是一个正则化参数，控制两者之间的权衡。

### 难点

$\ell 2$ 项（平滑、可微）和 $\ell 1$ 项（非平滑）的混合使得直接优化变得困难。

### 分裂Bregman方法如何提供帮助

**分裂Bregman**方法通过引入辅助变量 $d \approx \nabla u$ 来重新表述问题，从而将问题分解为更易处理的子问题：

$$\min_u \frac{1}{2} \| u - f \|_2^2 + \lambda \| \nabla u \|_1, \text{ subject to } d = \nabla u$$

这个约束通过**Bregman迭代**被纳入，导致以下**迭代方案**，优化问题以迭代方式求解。分裂Bregman方法将问题分解为更简单的部分：

1. 它引入一个新变量 $d$ 来**分离**图像的梯度。
2. 然后它逐步解决问题，在以下步骤之间交替进行：## 更新图像 $u$（求解一个平滑的最小二乘问题）。
b. 更新梯度 $d$（使用软阈值/收缩规则）。
c. 调整一个辅助变量 $b$（**Bregman 变量**），它引导收敛过程。

这带来了**快速、稳定的优化**——非常适合涉及全变分和稀疏性的问题。

如上一节所述，**Chambolle 算法**求解 **ROF TV 去噪模型**。但它不像 Bregman 方法那样引入辅助变量，而是直接**求解对偶问题**。该方法使用**对偶变量投影**来强制约束，从而避免了 ℓ1 范数的不可微性。它效果良好，且易于实现用于去噪任务。下表比较了这两种方法：

| 特性 | Chambolle 方法 | Split Bregman |
| :--- | :--- | :--- |
| 公式化 | 对偶（求解对偶 ROF 问题） | 带变量分裂的原始问题 |
| 处理约束？ | 是，通过投影（对偶范数 ≤ 1） | 是，通过软阈值 + 惩罚项 |
| 辅助变量？ | 否 | 是（d, b 变量） |
| 灵活性 | 主要用于 TV 去噪 | 更通用（图像修复、压缩感知等） |
| 更新类型 | 梯度下降 + 投影 | 交替最小化（收缩 + 最小二乘） |
| 收敛性 | 对于基础 TV 快速且稳定 | 快速，可扩展到更复杂的问题 |

**表 1.2：** *Chambolle 方法与 split Bregman 的比较*

现在，让我们使用 **skimage.restoration** 模块中对上述算法的实现来恢复一幅退化图像。首先，使用以下代码行导入所需的库：

```
from skimage.restoration import denoise_tv_chambolle, denoise_tv_bregman
```

读取图像，将其转换为灰度图，并向图像添加高斯噪声以创建退化版本，这次使用 **skimage.util** 中的 **random_noise()** 函数，如下所示：

```
img = img_as_float(imread('images/zelda.png'))
noisy = random_noise(img, var=0.02)
noisy = np.clip(noisy, 0, 1)
```

我们将使用 **scikit-image** restore 模块中的函数 **denoise_tv_bregman()** 来实现 **split-Bregman** 方法。该函数接受以下参数：

- **image**：退化的输入图像（使用 **img_as_float** 转换为像素值在 [0,1] 范围内的 **float** 类型）。
- **weight**：去噪权重，正则化参数 lambda 选择为 **2 * weight**。
- **isotropic**：如果为 False，则进行各向异性 TV 去噪。
- **channel_axis**：对于彩色图像，指定颜色通道（例如，最后一个通道，即 -1），TV 去噪将对每个通道分别应用。

该函数返回去噪后的图像。

以下代码片段展示了如何使用该函数对 Zelda 的 RGB 彩色图像进行去噪，使用不同的权重和模式（**各向同性** vs. **各向异性**），然后将其与使用 TV **Chambolle** 方法去噪得到的结果进行比较，并使用 **PSNR** 值（使用 **skimage.metrics** 模块中的 **peak_signal_noise_ratio()** 函数）评估恢复图像的质量：

```
def plot_image(img, title):
    plt.imshow(img), plt.axis('off'), plt.title(title, size=20)
```

```
plt.figure(figsize=(20,22))
plt.subplot(331), plot_image(img, 'Original')
plt.subplot(332), plot_image(noisy, 'Noisy, PSNR: {}' \n                            .format(np.round(psnr(img, noisy),3)))
i = 3
for weight in [0.1, 0.25]:
    tvd_out = denoise_tv_chambolle(noisy, weight=weight, channel_axis=-1)
    plt.subplot(3,3,i)
    plot_image(tvd_out, 'TVD Chambolle (w={}), PSNR: {}' \n                            .format(weight, np.round(psnr(img, tvd_out),3)))
    i += 1
for weight in [10, 7]:
    for isotropic in [False, True]:
        tvd_out = denoise_tv_bregman(noisy, weight=weight, isotropic=isotropic, \n                                    channel_axis=-1)
        plt.subplot(3,3,i)
        plot_image(tvd_out, 'TVD Bregman (w={}), PSNR: {}, iso: {}'.format(weight,\n                            np.round(psnr(img, tvd_out),3), str(isotropic)[0]))
        i += 1
plt.subplots_adjust(wspace=0.05, hspace=0.05, top=0.95, bottom=0, left=0, right=1) plt.show()
```

如果你运行前面的代码片段，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_81_0.png)

**图 1.21：** 对含噪 Zelda 图像的 TV 去噪（使用 scikit-image 的 Chambolle 方法 vs. Bregman 方法）

## 使用小波进行图像去噪

小波为表示和分析多分辨率图像提供了一个强大而通用的框架。图像可以通过对其拉普拉斯金字塔各层求和来重建。小波通过为此类分解提供一个**数学上严谨的基础**来扩展这一思想。**小波**是一种局部的波状振荡，具有**零均值**和**有限能量**，定义在有限持续时间内。

小波 [17] 表示图像中特征的尺度及其位置。与**傅里叶基**中的正弦波不同，小波衰减迅速，能够同时捕获**空间**（或时间）和**频率**信息。这使得它们在表示信号和图像中的突变和局部特征方面特别有效。

形式上，小波构成了 $l^2(\mathbb{R})$（平方可积函数空间）的**标准正交基**，允许函数 $f(t)$ 表示为：$f(t) = \sum_{j,k} c_{j,k} \psi_{j,k}(t)$，其中 $\psi_{j,k}(t) = 2^{j/2} \psi(2^j t - k)$ 是*母小波*的缩放和平移版本，具有**尺度** $j$ 和**平移** $k$。

小波的关键概念是：

- **缩放（伸缩）：** 控制分辨率。缩放因子为 $s > 0$ 的小波是 $\psi(t/s)$。较大的 $s$ 捕获粗糙特征（低频）；较小的 $s$ 捕获精细特征（高频）。
- **平移（位移）：** 沿信号移动小波：$\psi(t - k)$，实现空间或时间上的局部化。
- **二进尺度和平移（2 的幂次）：** 我们不需要连续的尺度平移——二进分解就足够了：$\psi_{j,k}(x) = 2^{j/2} \psi(2^j x - k), j, k \in Z$。

我们不需要在每个可能的尺度上计算小波系数。我们可以选择基于 2 的幂次的尺度，即 $2^j$，平移为 $2^j x$，其中 $j, x \in \{1,2,3, ...\}$，并获得等效的精度。

在**多分辨率分析（MRA）**中，这是小波变换的基础：

- 信号空间被分解为嵌套的子空间 Vj，每个子空间表示特定分辨率或尺度下的信号。
- **尺度函数** $\phi(t)$ 张成**近似**空间 Vj。它捕获信号的**粗糙**（低频）分量。
- 小波函数 ψ(t) 则张成**细节空间** Wj，捕获**高频**或**细节**分量。

因此，离散函数 $f(n)$ 可以近似为缩放和平移的小波 $\psi(n)$ 之和，加上一个粗糙近似 $\phi(n)$，如下图 [8] 所示：

```
$$f(n) = \frac{1}{\sqrt{M}} \sum_k W_{\phi}(j_0, k) \phi_{j_0, k}(n) + \frac{1}{\sqrt{M}} \sum_{j=j_0}^{\infty} \sum_k W_{\psi}(j, k) \psi_{j, k}(n)$$
```

![](img/17b0637b2571b87cf33e7a49631647a1_83_0.png)

这里 $j_0$ 是一个任意的起始尺度，$n = 0, 1, 2, ..., M$。上式表示一维信号 x 的 DWT，而图像是二维信号，我们需要二维 DWT。这个概念通过使用一维小波的**张量积**，**自然地扩展**到图像等二维信号。

二维 DWT 在每个尺度上将图像分解为四个分量：

- **LL**：近似（$\phi \otimes \phi$）
- **LH**：水平细节（$\phi \otimes \psi$）
- **HL**：垂直细节（$\psi \otimes \phi$）
- **HH**：对角细节（$\psi \otimes \psi$）

这是通过沿图像的**行和列**应用一维 DWT 来完成的。

数学上，二维函数 $f(x, y)$ 可以表示为：

$$f(x,y) = \sum_{j,k,l} a_{j,k,l} \phi_{j,k}(x) \phi_{j,l}(y) + \sum_{j,k,l} d_{j,k,l}^H \phi_{j,k}(x) \psi_{j,l}(y) + \sum_{j,k,l} d_{j,k,l}^V \psi_{j,k}(x) \phi_{j,l}(y) + \sum_{j,k,l} d_{j,k,l}^D \psi_{j,k}(x) \psi_{j,l}(y)$$

其中，

- $a_{j,k,l}$：近似系数（LL）
- $d_{j,k,l}^H, d_{j,k,l}^{HV}, d_{j,k,l}^D$：水平、垂直、对角细节系数

## 离散小波变换

**离散小波变换（DWT）**的基本要素是 MRA。关键点在于小波系数以一种方式编码图像的局部信息，使得可以丢弃所有绝对值低于给定阈值的系数，同时仍然能够以可接受的精度重建信号（图像）（允许稀疏表示）。

同样，图像作为一个二维函数，可以表示为近似加上细节的和。二维 DWT 递归地将图像分解为不同尺度/层级（使用奈奎斯特速率进行下采样）的近似和细节（例如，水平、垂直和对角细节）。

类似地，IDWT 从不同尺度（使用上采样）的近似和细节系数重建图像，如下图所示：

## 二维离散小波变换

![](img/17b0637b2571b87cf33e7a49631647a1_85_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_85_1.png)

- $2\downarrow$ — 下采样2倍
- $2\uparrow$ — 上采样2倍
- $\text{rows} \atop X$ — 使用滤波器 $X$ 对输入的行进行卷积。
- $\text{columns} \atop X$ — 使用滤波器 $X$ 对输入的列进行卷积。

**图 1.23：** *使用二维离散小波变换及其逆变换进行图像重建*

因此，小波变换能够实现稀疏表示，并广泛应用于**去噪**、**压缩**、**图像融合**和**特征提取**。

总结来说，基于小波的图像处理一般步骤包括：

- 计算二维**离散小波变换**（DWT）。
- 修改**变换系数**（例如，用于去噪或压缩）。
- 计算**逆离散小波变换**（IDWT）以进行重建。

小波有不同的尺寸和形状；下图展示了一些著名的小波基函数族（还有许多其他族），需要根据应用仔细选择：

| 小波族 | 简称 | 母小波 $\psi(t)$ | 尺度函数 $\phi(t)$ | 关键特性 | 典型应用 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Haar | 'haar' | $\psi(t) = \begin{cases} 1 & 0 \le t < 0.5 \\ -1 & 0.5 \le t < 1 \\ 0 & \text{otherwise} \end{cases}$ | $\phi(t) = \begin{cases} 1 & 0 \le t < 1 \\ 0 & \text{otherwise} \end{cases}$ | 简单、正交、紧支撑 | 基础信号处理、图像压缩 |
| Daubechies | 'dbN' | 通过递归定义；无简单闭式解 | 通过递归定义；无简单闭式解 | 正交、紧支撑、具有不同的消失矩 | 信号和图像压缩、去噪 |
| Symlets | 'symN' | 类似于Daubechies但更对称 | 类似于Daubechies但更对称 | 对称、正交、紧支撑 | 图像处理、去噪 |
| Coiflets | 'coifN' | 设计为 $\psi(t)$ 和 $\phi(t)$ 都具有消失矩 | 设计为 $\psi(t)$ 和 $\phi(t)$ 都具有消失矩 | 正交、紧支撑、尺度函数和小波函数都具有消失矩 | 信号分析、去噪 |
| Biorthogonal | 'bior' | 构造为具有线性相位和对称性 | 构造为具有线性相位和对称性 | 双正交、对称、线性相位 | 图像压缩（例如，JPEG2000） |

**图 1.24：** *小波族*

下图展示了Python包 **pywt** 中的函数 **wavedec2()**（实现**二维DWT**）的工作原理（在 *level = n* 时）：

![](img/17b0637b2571b87cf33e7a49631647a1_88_0.png)

在本节中，我们将了解如何使用小波（**DWT**）对图像进行去噪和恢复，首先使用库 **pywt** 中的DWT实现，然后使用 **skimage.restoration** 中的相应实现。

## 使用 pywt 进行小波去噪

阈值处理是一种非线性技术，但它非常简单，因为它一次处理一个小波系数。关键思想是选择一个阈值（例如，**Donoho-Johnstone 通用阈值**），并将多级DWT得到的小波系数中低于该阈值的系数置零，以从退化的输入图像中去除噪声。

在本节中，你将学习如何使用库 **pywt** 中的函数，通过对退化图像的**小波系数**进行**阈值处理**来对图像进行去噪。小波去噪包含以下步骤：

1. 执行**多级小波分解**（使用 **pywt** 中的 **wavedecn()**）。
2. 确定一种**阈值处理**技术（**软**或**硬**阈值**模式**）。
3. 进行阈值处理（使用 **pywt** 中的 **threshold()** 函数）并重建（使用 **pywt** 中的 **waverecn()**）。

让我们从导入 **pywt** 库开始：

```
import pywt
```

读取**豆子**的灰度输入图像，并通过添加高斯噪声使其退化：

```
noise_sigma = 0.1
im = rgb2gray(imread('images/a.jpg'))
noisy = im + np.random.normal(0, noise_sigma, size=im.shape)
```

让我们使用函数 **wavedecn()** 执行多级小波分解，该函数接受输入图像、小波族名称（**db1**）和分解级数（此处为2）。该函数为n维数据（包括2D、3D等）提供了DWT的通用实现，而 **wavedec2()** 对2D数据（例如灰度图像）执行二维DWT，此外 **wavedecn()** 返回更结构化的系数访问方式。

让我们使用函数 **coeffs_to_array()** 绘制不同尺度下的**近似**和**细节**系数，通过将从 **wavedecn()** 获得的小波系数列表排列到一个数组中，使用以下代码片段：

```
levels = 2
wavelet = 'db1'
coeffs = pywt.wavedecn(im, wavelet=wavelet, level=levels)
arr, _ = pywt.coeffs_to_array(coeffs)
plt.figure(figsize=(20,20))
plt.imshow(arr, cmap='gray')
plt.title('Discrete Wavelet Transform Coefficient for db1 Wavelet for level 3', size=20)
plt.show()
```

如果你运行前面的代码片段，你应该会得到一个类似于下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_90_0.png)

**图 1.26：** 使用db1小波族进行多级小波分解

实现带**阈值处理**的**小波去噪**：定义 **denoise()** 函数，它接受退化图像、要使用的**小波基**名称、**噪声标准差** $\sigma$ 和**阈值处理模式**（硬或软）。

使用 **Donoho-Johnstone 通用阈值** $t_n = \sigma \sqrt{2\log n}$ 对细节（即高频）系数进行阈值处理，这里 $n$ 指的是细节系数中的元素数量。

**硬阈值处理**将低于阈值的系数设置为零，而**软阈值处理**将所有系数向零收缩一个阈值量。下图展示了软阈值和硬阈值处理之间的区别：

| 数据值 (x) | 软阈值处理 | 硬阈值处理 |
| :--- | :--- | :--- |
| 绝对值 < 阈值 (t) | 替换为替代值 | 替换为替代值 |
| 绝对值 ≥ 阈值 (t) | 向零收缩 | 保持不变 |

![](img/17b0637b2571b87cf33e7a49631647a1_91_0.png)

在阈值为 (t) 的软阈值处理中，数据 (x) 被替换为 sgn(x)(|x| − t)+，即用Python表达式 **data/np.abs(data) * np.maximum(np.abs(data) - value, 0)** [18]。

使用适当的参数调用函数 **denoise()**，从退化的**豆子**图像开始，使用以下代码片段获得使用不同类型小波的平滑图像：

```
def denoise(img, wavelet, noise_sigma, mode='soft'):
    levels = int(np.floor(np.log2(img.shape[0])))
    coeffs = pywt.wavedecn(img, wavelet, level=3) #levels)
    threshold = noise_sigma*np.sqrt(2*np.log2(img.size))
    denoised_detail = [{key: pywt.threshold(level[key], value=threshold, mode=mode) for key in level} for level in coeffs[1:]]
    denoised_root = pywt.threshold(coeffs[0], value=threshold, mode=mode)
    denoised_coeffs = [denoised_root] + [d for d in denoised_detail]
    out = pywt.waverecn(denoised_coeffs, wavelet)
    return out
im = rgb2gray(imread('images/beans.jpg'))
noisy = im + np.random.normal(0, noise_sigma, size=im.shape)
im_denoised_haar = denoise(noisy, wavelet='haar', noise_sigma=noise_sigma)
im_denoised_haar_hard = denoise(noisy, wavelet='haar', noise_sigma=noise_sigma, mode='hard')
im_denoised_db6 = denoise(noisy, wavelet='db6', noise_sigma=noise_sigma)
```

使用不同基函数的小波族（例如，**haar**、**db6**、**bior2.8**、**coif2**）和不同的阈值处理模式（**硬** vs. **软**）绘制恢复的图像，以及原始图像和退化图像。你应该会得到一个类似于下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_92_0.png)

**图 1.28：** 使用不同小波族进行硬阈值与软阈值处理的图像去噪

## 使用 scikit-image 进行小波去噪

在本节中，你将学习如何使用 **skimage.restoration** 模块中基于小波的去噪函数。类似于DFT中的频域，小波域是另一个对应于图像稀疏表示的域（其中大部分值为零，真正的随机噪声用许多小值表示）。对于去噪，通常的方法是将所有低于阈值（$t$）的值设置为0。如果使用的阈值较大，它还可以去除图像中更精细的细节。在多通道（3D）输入图像中，小波去噪是在每个颜色平面上分别进行的。

让我们首先从**scikit-image**库的**restoration**模块中导入所需的函数：

```
from skimage.restoration import (denoise_wavelet, estimate_sigma)
```

读取（RGB）彩色输入图像，并使用**random_noise()**函数对其进行高斯噪声降质，如下一个代码片段所示。

使用**skimage.restoration**模块中的**estimate_sigma()**函数来估计噪声标准差（它通过使用基于小波的方法分析降质图像中的高频分量来进行估计），针对不同的颜色通道。

由于**random_noise()**中的截断，估计的标准差预计会比指定的略小。

使用**denoise_wavelet()**函数对降质图像应用小波去噪。以下是它接受的一些参数：

- **image**：要进行去噪的输入图像。
- **sigma**：噪声标准差。它用于计算细节系数阈值。
- **wavelet**：要使用的算法（小波类型），**db1**是默认值。
- **mode**：去噪类型，可以是**soft**或**hard**。软阈值化在给定噪声为加性噪声的情况下，从输入噪声图像中找到原始图像的最佳近似。
- **convert2ycbcr**：设置为**True**，以便在给定多通道（RGB颜色）输入图像时，在**YCbCr**颜色空间中执行小波去噪，通常能产生更好的结果。
- **method**：指要使用的阈值化方法，可以是**BayesShrink**或**VisuShrink**。

**denoise_wavelet()**函数默认应用**BayesShrink**阈值化。在这种自适应阈值化方法中，会为每个小波子带计算单独的阈值。

另一方面，**VisuShrink**阈值化对所有小波细节系数应用单一的通用阈值。它以高概率去除所有具有给定标准差（$\sigma$）的高斯噪声，但也容易产生过度平滑的图像。

使用不同的缩放因子（例如，2、3、4）与估计的$\sigma$（**sigma_est**）来按这些因子降低阈值，并观察对去噪图像的影响。

计算**PSNR**作为给定输入*噪声*图像的去噪输出图像质量的指标。

使用不同的方法和阈值化模式绘制去噪图像，及其**psnr**值，如下所示：

```
original = img_as_float(imread('images/cat.jpg'))
sigma = 0.12
noisy = random_noise(original, var=sigma**2)
sigma_est = estimate_sigma(noisy, average_sigmas=True, channel_axis=-1)
print(f'Estimated Gaussian noise standard deviation = {sigma_est}')
# Estimated Gaussian noise standard deviation = 0.1208983266753569
im_bayes = denoise_wavelet(noisy, convert2ycbcr=True,
    method='BayesShrink', mode='soft', rescale_sigma=True, channel_axis=-1)
psnr_noisy, psnr_bayes = psnr(original, noisy), psnr(original, im_bayes)
for sigma in [sigma_est/2, sigma_est/3, sigma_est/4]:
    im_visushrink = denoise_wavelet(noisy,convert2ycbcr=True,method='VisuShrink',
        mode='soft', sigma=sigma, rescale_sigma=True, channel_axis=-1)
    psnr_visushrink = psnr(original, im_visushrink)
    # 在此处绘制去噪输出图像 im_visushrink 和 psnr_visushrink
    # TODO: 你的代码在这里，现在你可以编写代码来绘制图像。
```

如果你绘制出去噪输出图像，你应该得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_95_0.png)

**scikit-image**内部使用**pywavelets**进行实现。阈值化方法假设使用正交小波变换（例如，**Daubechies - db2, symmlet - sym2**族）；它们之所以可取，原因如下：

- 它们确保输入中的白噪声在子带中仍然是白噪声（与**双正交**小波在子带中产生有色噪声相反）。
- 在**pywavelets**中，正交小波也是标准正交的，因此子带中的噪声方差与输入保持相同。

## 使用opencv-python进行非局部均值去噪

第一种去噪方法的原理建议用附近**（局部）**像素颜色的平均值来替换像素的颜色。虽然简单的局部平均可以减少噪声，但它也往往会模糊重要的图像细节。根据概率论中的**均值方差定律**，对**n个独立**且**同分布（i.i.d.）**的随机变量（每个方差为$\sigma^2$）取平均，得到的均值方差为$\frac{\sigma^2}{n}$，因此标准差为$\frac{\sigma}{\sqrt{n}}$。也就是说，对多个独立噪声观测值取平均可以减少方差——例如，对九个独立像素取平均可以将噪声标准差降低三倍。然而，在真实图像中，与给定像素最相似的像素可能在空间上并不接近它。这一见解是**非局部均值（NLM）**去噪算法的基础，该算法通过扫描图像的更大区域来找到所有与以目标像素为中心的块相似的块，从而改进了局部方法。然后通过计算这些最相似像素的平均颜色（根据这些像素与目标像素的相似性加权）来完成去噪。与局部方法相比，它减少了去噪图像中的细节损失（模糊），但代价是更多的计算时间。形式上，应用于噪声图像$v$的去噪方法$D_h$可以定义为分解$v = D_h v + n(D_h, v)$，其中$h$是一个滤波参数，通常取决于噪声方差$\sigma^2$。理想情况下，$D_h v$比$v$更平滑，而$n(D_h, v)$（即方法猜测的噪声，定义为方法噪声）应该看起来像白噪声的实现[20]。

给定一个噪声图像$v = \{v(i)|i \in I\}$，像素$i$的估计值$NL[v](i)$计算为加权平均值：$NL[v](i) = \sum_{j \in I} w(i,j)v(j)$，其中权重族$\{w(i,j)\}_j$取决于以像素$i$和$j$为中心的邻域（块）$N_i$和$N_j$之间的相似性。这些权重满足通常的条件：$0 \leq w(i,j) \leq 1$且$\sum_j w(i,j) = 1$。两个像素$i$和$j$之间的相似性取决于强度灰度向量$v(N_i)$和$v(N_j)$的相似性，其中$N_k$表示以像素$k$为中心的固定大小的方形邻域（块）。

相似性通常通过块$v(N_i)$和$v(N_j)$之间的**高斯加权欧几里得距离**来衡量，权重计算如下：

$$w(i,j) = \frac{1}{Z(i)} \exp \left( - \frac{\| v(N_i) - v(N_j) \|_2^2}{h^2} \right)$$

其中$Z(i)$是归一化常数，以确保权重之和为1。

总之，**NLM**算法考虑每个像素周围的块，在更大的区域中搜索相似的块，使用基于相似性的权重对它们进行平均，并相应地替换中心像素。与局部方法不同，NLM中的残余噪声往往类似于白噪声——使其在视觉上不那么分散注意力。

在本节中，我们探讨如何应用**OpenCV的cv2.fastNlMeansDenoisingColored()**函数在实践中执行此类去噪。该函数首先将图像从RGB颜色空间转换为CIELAB（**国际照明委员会Lab***，其中**L***表示亮度，**a***和**b***表示颜色对立维度）。然后使用**cv2.fastNlMeansDenoising()**函数分别对**L**和**AB**通道进行去噪。该函数接受以下参数：

- **src**：输入图像，这里使用**Zelda** RGB彩色图像。
- **templateWindowSize**：用于计算权重的模板**块大小**（以像素为单位）。
- **searchWindowSize**：用于计算给定像素加权平均值的窗口大小（窗口越大，滤波器越慢）。
- **h**：控制**L**（亮度）通道的滤波强度。较大的*h*会连同图像细节一起去除噪声。
- **hColor**：与*h*相同，用于颜色分量。对于大多数图像，*hColor = 10*足以在不产生颜色失真的情况下去除彩色噪声。

该函数返回去噪后的图像。

现在让我们继续使用上述函数对噪声彩色输入图像进行去噪。首先加载*Zelda*的RGB彩色图像，并使用**cv2.randn()**对其进行高斯噪声降质，如下所示：

```
import cv2
img = cv2.imread('images/zelda.jpg')
noisy = img + cv2.randn(np.copy(img), (0,0,0),(10,10,10))
```

以下代码片段演示了在噪声彩色输入图像上使用该函数，针对不同的参数**searchWindow**（例如，15、21）和**h**（例如，7、10、15）值。绘制并比较去噪输出图像的质量（使用**PSNR**），并比较去噪所需的时间，你应该得到一个类似于*图1.30*的图形：

```
for sz in [15, 21]:
```

for h in [7, 10, 15]:
    start = time()
    dst = cv2.fastNlMeansDenoisingColored(noisy, None, templateWindowSize=12, searchWindowSize=sz, h=h, hColor=10)
    end = time()
    # 绘制去噪后的输出图像 dst
    # TODO: 在此处编写你的代码

如果你运行上述代码片段，并绘制原始、含噪输入和去噪输出图像，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_99_0.png)

## 使用双边滤波器进行去噪

双边滤波器是一种非线性的、保边降噪的平滑滤波器，常用于图像去噪。与传统的空间滤波器（例如，均值或高斯滤波器）类似，每个像素都会被其邻域像素的（加权）平均值所替代（权重可以来自高斯分布）。然而，与这些滤波器不同的是，双边滤波器不仅根据像素的**空间邻近性**分配权重，还根据它们的**辐射度相似性**（例如，**强度**或**颜色**差异）分配权重，从而能够保留清晰的边缘[19]。该滤波器依赖于两个关键参数：

- **$\sigma_s$（空间参数）**：根据邻域像素的欧几里得距离控制其影响。
- **$\sigma_r$（范围参数）**：根据邻域像素的强度差异控制其影响。

形式上，对于位于 $(i, j)$ 的像素及其位于 $(k, l)$ 的一个邻域像素，分配的权重为：

$$w(i,j,k,l) = \exp\left(-\frac{(i-k)^2 + (j-l)^2}{2\sigma_s^2} - \frac{\| I(i,j) - I(k,l) \|^2}{2\sigma_r^2}\right),$$

其中：

- $I(i,j)$ 和 $I(k,l)$ 是像素 $(i,j)$ 和 $(k,l)$ 处的强度值，
- $\sigma_s$ 是**空间**标准差，
- $\sigma_r$ 是**范围**标准差。

计算所有权重后，$(i, j)$ 处的**去噪像素强度**计算为 $I_D(i,j) = \frac{\sum_{k,l} I(k,l)w(i,j,k,l)}{\sum_{k,l} w(i,j,k,l)}$，其中 $I_D$ 是像素 $(i, j)$ 的去噪强度。

滤波器的行为取决于 $\sigma_r$ 和 $\sigma_s$ 的值：

- 随着 $\sigma_r$ 增加，当 $\sigma_r \to \infty$ 时，滤波器趋近于标准的**高斯模糊**，失去边缘保留能力。
- 随着 $\sigma_s$ 增加，空间邻域增大，导致大尺度结构更加平滑。

在本节中，你将探索如何应用来自 **SimpleITK** 和 **opencv-python** 库的双边滤波来对受损图像进行去噪，同时保持边缘清晰度。

## 使用 SimpleITK

**SimpleITK** 库的 **BilateralImageFilter()** 使用双边滤波，利用**空间**（也称为**定义域**）和**范围**邻域来模糊图像。如前所述，图像定义域中靠近某个像素且在图像范围中与某个像素相似的像素被用于计算滤波值。使用两个高斯核（一个在图像定义域，一个在图像范围）来平滑图像。

结果是在均匀区域平滑但边缘得以保留的图像。结果类似于**各向异性扩散**（参考《Python图像处理大师班》一书中讨论的内容），但其实现是非迭代的。双边滤波的另一个好处是，可以使用任何距离度量来对图像范围进行核平滑。因此，可以将彩色图像作为向量图像进行平滑，使用强度值之间的 **CIE** 距离作为相似性度量（图像定义域的高斯核使用 CIE 距离进行评估）。

让我们像往常一样，首先导入所需的库：

```
import SimpleITK as sitk
```

将输入的 **Zelda** 图像作为灰度图像读取，实例化 **ShotNoiseFilter** 对象以使用**散粒噪声**使图像退化。散粒噪声遵循**泊松**分布，使用以下代码片段：

```
img = sitk.ReadImage('images/zelda.jpg', sitk.sitkUInt8)
sf = sitk.ShotNoiseImageFilter()
noisy = sf.Execute(img)
```

实例化 **BilateralImageFilter** 类的对象：

```
f = sitk.BilateralImageFilter()
```

使用方法 **SetDomainSigma()** 和 **SetRangeSigma()** 分别设置 $\sigma_d$ 和 $\sigma_r$ 参数。**DomainSigma** 以与图像间距相同的单位指定。**RangeSigma** 以强度单位指定。

使用成员函数 **Execute()** 对含噪输入图像应用滤波器，以获得返回的去噪输出。使用几个不同的 $\sigma_d$（与上面定义的 $\sigma_s$ 相同）和 $\sigma_r$ 值，观察这些参数对去噪输出的影响。

使用函数 **show_image()** 绘制图像，代码片段如下所示：

```
def show_image(img, title=None):
    nda = sitk.GetArrayViewFromImage(img)
    plt.imshow(nda, cmap='gray'), plt.axis('off')
    if(title): plt.title(title, size=20)
plt.figure(figsize=(20,17))
plt.subplot(331), show_image(img, 'original')
plt.subplot(332), show_image(noisy, 'noisy')
i = 3
for sigma_d in [5, 10]:
    for sigma_r in [25, 50, 75]:
        f.SetDomainSigma(sigma_d)
        f.SetRangeSigma(sigma_r)
        denoised = f.Execute(noisy)
        plt.subplot(3,3,i), show_image(denoised, 'denoised (sigma_d={}, sigma_r={})'.format(sigma_d, sigma_r))
        i += 1
plt.tight_layout()
plt.show()
```

如果你运行给定的代码片段，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_103_0.png)

**图 1.31：** *使用双边滤波器对灰度 Zelda 图像进行去噪（SimpleITK 的实现）*

## 使用 opencv-python

如前所述，双边滤波在图像的**范围**和**定义域**中都进行操作，而传统滤波器仅在定义域中操作。图像中的两个像素可能因为它们的空间邻近性或像素值的相似性（即，以某种感知上有意义的方式）而彼此接近，这就是为什么双边滤波结合了定义域和范围空间中的滤波。

在本节中，你将探索如何使用 **opencv-python** 实现的双边滤波器来清理退化图像并同时保留边缘。然而，双边滤波器计算成本高，可能较慢。

让我们首先读取 **Zelda** 的 RGB 彩色图像，并使用 **cv2.randn()** 函数向图像添加随机高斯噪声，为每个颜色通道设置标准差，使用接下来的几行代码使图像退化：

```
img = cv2.imread('images/zelda.jpg')
noisy = img + cv2.randn(np.copy(img), (0,0,0), (10,10,10))
```

使用函数 **cv2.bilateralFilter()** 应用双边滤波，该函数接受以下参数：

- **src**：（含噪）输入图像（可以是灰度或彩色）。
- **d**：像素邻域直径（或滤波器大小）。大滤波器（$d > 5$）非常慢，对于实时应用，让我们使用 $d = 5$。
- **sigmaColor**：$\sigma_c$（与前面定义的 $\sigma_r$ 相同），颜色空间中高斯的标准差（较大的值意味着邻域中更远的颜色混合，导致更大面积的半均匀颜色）。
- **sigmaSpace**：$\sigma_s$，坐标空间中高斯的标准差（较大的值表示更远的像素相互影响，前提是它们的颜色接近）。

为简单起见，两个 sigma 参数可以设置为相同的值。小的（例如，$< 10$）值不会有太大影响，而大的（例如，$< 150$）值会有很强的影响（输出图像会显得*卡通化*）。

使用几个不同的参数值 **d**（例如，9,15）、**sigmaColor** 和 **sigmaSpace**（例如，两者都为 75）来观察这些参数对双边去噪的影响，并绘制去噪输出图像：

```
for d in [9, 15]:
    for sigma_c in [75, 180]:
        for sigma_s in [75, 180]:
            dst = cv2.bilateralFilter(noisy,d=d,sigmaColor=sigma_c,sigmaSpace=sigma_s)
            # 在此处绘制去噪输出图像 dst
            # TODO: 在此处编写你的代码...
```

如果你通过运行上述代码片段，绘制使用不同参数值组合的双边滤波获得的去噪输出图像，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_105_0.png)

**图 1.32：** 使用双边滤波器对 Zelda 彩色图像进行去噪（opencv-python 的实现）

## 使用具有 MRF 先验的 MAP 贝叶斯方法进行去噪

在**贝叶斯图像去噪**中，目标是根据观测到的含噪图像 $Y$ 估计**最优**无噪图像 $X$。最优无噪图像被定义为在给定观测到的含噪图像下，使用**贝叶斯定理**最大化**后验概率**的图像：
$$P(X \mid Y) = \frac{P(Y)P(Y \mid X)}{P(X)}$$

## **最大后验概率（MAP）** 估计的干净图像 $\hat{X}_{MAP}$ 由下式给出：

$$\hat{X}_{MAP} = \underset{X}{\text{argmax}} P(X \mid Y) = \underset{X}{\text{argmax}} P(Y)P(Y \mid X)P(X)$$

由于 $P(Y)$ 相对于 $X$ 是常数，这等价于最小化**负对数后验概率**：

$$\hat{X}_{MAP} = \underset{X}{\text{argmin}}(-\log P(Y \mid X) - \log P(X))$$

为了计算后验概率并进行 **MAP** 估计，我们需要首先定义以下两个关键的概率项：

- **似然项** $P(Y \mid X)$：表示噪声模型；描述了含噪观测 $Y$ 是如何从底层的干净图像 $X$ 生成的，在加性白噪声的情况下通常使用高斯分布建模。
- **先验项** $P(X)$：使用**马尔可夫随机场（MRF）**来捕捉关于干净图像平滑性或结构的假设。通常使用4邻域 **MRF 先验**，它满足**马尔可夫性质**——意味着每个像素的值仅取决于其四个直接邻居（上、下、左、右）。

## **假设与噪声模型**

让我们首先定义以下变量以正式定义模型：

- $Y = \{y_i\}$ 是观测到的含噪图像，
- $X = \{x_i\}$ 是未知的真实图像，
- $x_i$ 被建模为具有4邻域依赖性的 **MRF**，
- 噪声被假设为方差为 $\sigma^2$ 的**独立同分布高斯噪声**。

那么**似然模型**变为：

$P(y_i \mid x_i) = N(y_i; x_i, \sigma^2) \Rightarrow -logP(y_i \mid x_i) \propto \sigma^2(y_i - x_i)^2$

## MRF 先验：图像正则化

MRF 先验使用相邻像素上的**成对势函数**定义：

$P(X) \propto exp(-\sum_{(i,j) \in N} V(x_i, x_j))$，其中 $V(x_i, x_j) = g(x_i - x_j)$

函数 $g(u)$ 的不同选择会导致不同的平滑特性：

- **二次先验（此处使用）：** $g_1(u) = |u|^2$
- **Huber 先验：** 对小变化进行二次处理，对大差异进行线性处理（保持边缘），此处
$$g_2(u) = \begin{cases} \frac{1}{2}u^2, & \text{if } |u| \le \gamma \\ \gamma |u| - \frac{1}{2}\gamma^2, & \text{if } |u| > \gamma \end{cases}$$
- **不连续自适应对数先验：** $g_3(u) = \gamma |u| - \gamma^2 log(1+|u|/\gamma)$，适用于清晰边缘。

## 组合的 MAP 估计目标

**MAP** 估计通过最小化负对数后验概率（由似然和先验组合得到）获得，这导致最小化以下能量（或代价）函数：

$\hat{X} = \underset{X}{\text{argmin}} \sum_i \alpha(y_i - x_i)^2 + \sum_{j \in N(i)} g(x_i - x_j)$

其中 $\alpha = \frac{1}{\sigma^2}$ 是一个平衡**保真度**（数据）和**正则性**（平滑度）的参数。

现在，让我们实现一个 **MAP** 贝叶斯去噪算法 [22]，该算法使用上述**噪声模型**与 **MRF 先验**相结合。

## 使用基于梯度的求解器进行优化

让我们首先导入所需的库，如下所示：

```python
from scipy.optimize import minimize
```

为所选先验实现梯度函数 **grad_g()**，并使用 **scipy** 中的 **L-BFGS-B** 优化方法。

## 定义先验和梯度函数

以下代码片段定义了**二次 MRF 先验**函数 $g(u) = |u|^2$ 和相应的梯度 $\nabla g(u) = 2u$：

```python
def g(u):
    return np.sum(u**2)
def grad_g(u):
    return 2*u
```

## 定义优化的目标函数和梯度

对于所选的 $g(.)$ 函数，最小化以下目标函数（使用 **scipy.optimize** 模块中的 **minimize()** 函数）以获得去噪图像：

$\sum \alpha(y_i - x_i)^2 + g(x_i - x_{i1}) + g(x_i - x_{i2}) + g(x_i - x_{i3}) + g(x_i - x_{i4})$

其中 $i1, i2, i3, i4$ 是位置 $i$ 处的4个相邻像素，$y_i, x_i$ 分别表示位置 $i$ 处的含噪和干净像素强度。

在 **comp_obj_fun()** 中定义优化目标（代价）函数，该函数接受输入含噪图像 $Y$ 和输出图像 $X$，以及一个权重 $\alpha$。

函数 $g(\cdot)$ 是一个**正则化器**；例如，$g(u) = u^2$（二次先验）强制执行平滑性。这种分解反映了贝叶斯框架，其中**数据保真度**项 $(y_i - x_i)^2$ 源自似然，而邻域平滑项 $g(x_i - x_{ij})$ 源自**先验**。

$g(.)$ 的作用是通过鼓励相邻像素值相似来促进边缘保持——除了在允许大差异的边缘处，而项 $(y_i - x_i)^2$ 强制执行对观测含噪图像的保真度并有助于去除噪声。

常数 $\alpha$ 用于给噪声去除和边缘保持赋予权重（控制**先验**和**似然**之间的权重）。

定义函数 **compute_grad()** 来计算代价的梯度，它使用函数 **grad_g()** 来计算 $\nabla g(.)$，使用以下代码片段：

```python
def compute_grad(X,Y,alpha):
    X, Y = X.reshape(im_size), Y.reshape(im_size)
    X1, X2, X3, X4 = np.roll(X, -1, 0), np.roll(X, 1, 0), np.roll(X, -1, 1), np.roll(X, 1, 1)
    grad = alpha*grad_g(X-Y) + grad_g((X-X1) + (X-X2) + (X-X3) + (X-X4))
    return grad.ravel()
def compute_obj_fun(X,Y,alpha):
    X, Y = X.reshape(im_size), Y.reshape(im_size)
    X1, X2, X3, X4 = np.roll(X, -1, 0), np.roll(X, 1, 0), np.roll(X, -1, 1), np.roll(X, 1, 1)
    cost =  alpha*g(X-Y) + g(X-X1) + g(X-X2) + g(X-X3) + g(X-X4)
    return cost
```

## 应用优化以恢复含噪图像

读取一艘船的输入灰度图像，并向图像添加椒盐噪声。在开始迭代优化之前，使用以下代码片段将输出图像初始化为零：

```python
original = cv2.imread('images/ship.png', 0)
original = original / original.max()
noisy = random_noise(original, mode='s&p')
denoised = np.zeros_like(noisy)
im_size, alpha = original.shape, 1.5
```

如果你绘制**原始**和**含噪**输入图像，以及**去噪**（黑色）零输出图像的初始化和差异图像（计算为**含噪 - 去噪**）在最开始时，你将得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_110_0.png)

**图 1.33：** 使用迭代 LFBGS-B 优化算法进行图像去噪（从零图像开始）

## 使用 L-BFGS-B 进行最小化

**scipy.optimize** 模块中的 **minimize()** 函数是一个迭代求解器，它使用优化算法（如 **BFGS**、**CG** 或 **L-BFGS-B**）在给定初始猜测和可选梯度（雅可比矩阵）的情况下找到标量函数的最小值。这里我们将使用 **minimize()** 函数来最小化定义的目标函数 **compute_obj_fun**，并将梯度函数 **compute_grad** 作为 *Jacobian* 参数传递给 **minimize()** 函数）。**minimize()** 函数接受以下参数，列出一些相关的参数如下：

- **func**：我们要最小化的目标函数。
- **x_0**：开始时的初始猜测（干净图像）（我们用零初始化）。
- **jac**：计算梯度的函数。
- **args**：要传递给目标函数及其导数的额外参数。
- **method**：要使用的求解器（例如，**L-BFGS-B**）。
- **maxiter**：设置最大迭代次数
- **gtol**：指定收敛的梯度范数容差。

让我们将迭代求解器的最大迭代次数（**maxiter**）和容差（**gtol**）分别设为 4 和 0.1，如以下代码片段所示：

```python
res = minimize(func=compute_obj_fun, x0=denoised.ravel(), jac=compute_grad, method='L-BFGS-B', args=(noisy.ravel(), alpha), options={'maxiter':4, 'gtol':0.1, 'disp': True})
```

## 获取最终输出

获取获得的解（**res**）并将其重塑回原始图像的大小，以获得去噪输出图像：

```python
denoised = res.x.reshape(im_size)
```

## 视觉和定量评估

绘制**去噪**输出图像以及差异图像，并计算 **PSNR** 以衡量图像质量。最终输出应如下图所示，注意去噪图像中 PSNR 的增加：

![](img/17b0637b2571b87cf33e7a49631647a1_111_0.png)

**图 1.34：** 使用迭代 LFBGS-B 优化算法进行图像去噪（4次迭代后的去噪图像）

总结来说，上述方法采用了一种基于马尔可夫随机场先验的贝叶斯方法来对图像进行去噪：

- **似然**：描述了在给定一个去噪候选图像的情况下，观测到的图像出现的可能性。
- **MRF 先验**：鼓励分段平滑性，同时允许不连续性（边缘）。
- **优化**：使用基于梯度的技术来最小化能量。

## 使用核主成分分析对图像进行去噪

**核主成分分析（kPCA）** 是**主成分分析（PCA）** 的一种扩展，PCA 是一种广泛使用的线性降维技术。与局限于线性映射的标准 **PCA** 不同，**kPCA** 通过使用**核**函数引入了非线性。

在 kPCA 中，我们选择一个映射函数 $\Phi$，它在概念上将输入数据转换到一个高维特征空间。然而，**kPCA** 并不显式地计算这种转换，而是使用一个**核**函数 $K = k(\mathbf{x}, \mathbf{y}) = (\Phi(\mathbf{x}), \Phi(\mathbf{y})) = \Phi(\mathbf{x})^T \Phi(\mathbf{y})$，该函数间接地计算特征空间中的内积。这种方法被称为***核技巧***，它避免了在高维（难以处理的）特征空间中进行操作的计算成本。[21]。

使用对偶形式，kPCA 从不实际计算 $\Phi(\mathbf{x})$ 空间中协方差矩阵的特征向量（主成分）和特征值。相反，它使用核技巧来计算数据在主成分上的投影，如下图所示：

$M$ 个中心化观测值 $\mathbf{x}_k$, $k = 1, \dots, M$, $\mathbf{x}_k \in \mathbb{R}^N$, $\sum_{k=1}^M \mathbf{x}_k = 0$

PCA: $C = \frac{1}{M} \sum_{j=1}^M \mathbf{x}_j \mathbf{x}_j^\top$ 协方差矩阵 求解 $\lambda \mathbf{v} = C \mathbf{v}$

![](img/17b0637b2571b87cf33e7a49631647a1_113_0.png)

KPCA: $\Phi: \mathbb{R}^N \to F$, 高维特征空间 $\mathbf{x} \mapsto \mathbf{X}$。

中心化数据假设 $\sum_{k=1}^M \Phi(\mathbf{x}_k) = 0$

$\tilde{C} = \frac{1}{M} \sum_{j=1}^M \Phi(\mathbf{x}_j) \Phi(\mathbf{x}_j)^\top$, 协方差矩阵

![](img/17b0637b2571b87cf33e7a49631647a1_113_1.png)

$\lambda (\Phi(\mathbf{x}_k) \cdot \mathbf{V}) = (\Phi(\mathbf{x}_k) \cdot \tilde{C} \mathbf{V})$ 对于所有 $k = 1, \dots, M$

$\mathbf{V} = \sum_{i=1}^M \alpha_i \Phi(\mathbf{x}_i)$

RBF 核 $K(\mathbf{x}, \mathbf{x}') = \exp\left(-\frac{\|\mathbf{x} - \mathbf{x}'\|^2}{2\sigma^2}\right)$

定义一个 $M \times M$ 矩阵 $K$ 核 $K_{ij} := (\Phi(\mathbf{x}_i) \cdot \Phi(\mathbf{x}_j))$, 核技巧 $M \lambda \alpha = K \alpha$

$(\mathbf{V}^k \cdot \mathbf{V}^k) = 1$ 对于所有 $k = p, \dots, M$

测试点 $\mathbf{x}$ $(kPC)_k(\mathbf{x}) = (\mathbf{V}^k \cdot \Phi(\mathbf{x})) = \sum_{i=1}^M \alpha_i^k (\Phi(\mathbf{x}_i) \cdot \Phi(\mathbf{x}))$ 在 $\mathbf{V}^k$ 上的投影 对应于 $\Phi$ 的非线性主成分 $= \sum_{i=1}^M \alpha_i^n k(\mathbf{x}_i, \mathbf{x})$

图 1.35：使用 kPCA 进行图像去噪

在标准 PCA 中，**主成分（PC）** 的数量受限于输入特征的数量，而在 kPCA 中，成分的数量受限于样本数量（因为它在对偶空间中工作）。许多现实世界的数据集具有大量的样本，因此，通常，使用完整的 kPCA 找到所有成分是浪费计算时间，因为数据主要由前几个成分描述（例如，**n_components** ≤ 100）。

在本节中，你将探索如何使用 **sci-kit-learn 的 decomposition** 模块中的 **KernelPCA** 实现来对损坏的 MNIST 图像（手写数字）进行去噪。其思想是在带噪声的图像上学习一个 PCA 基（使用和不使用核），然后使用这些模型利用学习到的表示来重建干净的图像。

让我们从导入所需的库、模块和函数开始，使用以下代码片段：

```
import numpy as np
import pandas as pd
from sklearn.preprocessing import MinMaxScaler
from sklearn.model_selection import train_test_split
from sklearn.decomposition import PCA, KernelPCA
```

从 **Kaggle** 下载 **mnist** 训练数据：[https://www.kaggle.com/oddrationale/mnist-in-csv](https://www.kaggle.com/oddrationale/mnist-in-csv)，格式为 **.csv** 文件，其中有 60k 行，每*行*有 785 列：最后一列对应于 28×28 手写数字图像的像素值，第一列代表数字的**标签**（类别）（0-9）。

使用 **pandas** 的 **read_csv()** 函数读取 **.csv** 文件，并显示前几行，如下所示：

```
df = pd.read_csv('images/mnist_train.csv')
df.head()
```

![](img/17b0637b2571b87cf33e7a49631647a1_115_0.png)

5 行 × 785 列

**图 1.36：** *MNIST 数字 - 包含 784 列的 Pandas DataFrame（每行代表一个 28 x 28 的数字）*

将图像数据转换为 **numpy** 数组，并使用 **sklearn.preprocessing** 模块中的 **MinMaxScaler()** 缩放像素值，使用以下代码片段：

```
y = np.array(df.label.tolist())
X = df.drop(columns=['label']).values
X = MinMaxScaler().fit_transform(X)
X.shape, y.shape
# ((60000, 784), (60000,))
```

使用 **sklearn.model_selection** 的 **train_test_split()** 函数将数据集拆分为训练集和测试集，分别随机选择 1000 张和 100 张图像。这些图像是无噪声的，我们将使用它们来评估去噪方法的准确性。

此外，让我们创建原始数据集的一个副本，并添加高斯噪声，分别创建训练图像和测试图像的带噪版本，使用以下代码片段：

```
X_train, X_test, y_train, y_test = train_test_split(X, y, stratify=y,
                                random_state=0, train_size=1_000, test_size=100)
rng = np.random.RandomState(0)
noise = rng.normal(scale=0.25, size=X_test.shape)
X_test_noisy = X_test + noise
noise = rng.normal(scale=0.25, size=X_train.shape)
X_train_noisy = X_train + noise
```

这里的目标是证明可以通过从干净（未损坏）的图像中学习 PCA 基来对损坏的图像进行去噪。我们将比较 PCA 和**核 PCA（kPCA）** 的去噪性能。

从 **sklearn.decomposition** 模块实例化 **PCA** 和 **KernelPCA** 类的对象，分别在训练图像上拟合 **PCA** 和 **kPCA** 模型。

**KernelPCA** 构造函数接受以下参数，列出一些相关的参数如下：

- **n_components**：成分数量（我们为 **PCA** 选择了前 30 个 **PCs**，为 **kPCA** 选择了前 400 个 **PCs**，总共有 784 个可能的成分）。
- **kernel**：用于 **kPCA** 的核（这里使用**径向基函数（rbf）** 核，它定义为 $k(x, y) = e^{-\gamma\|x-y\|^2}$）。
- **gamma**：**rbf** 核的核系数 $\gamma$。
- **alpha**：学习逆变换的**岭回归**的超参数（当 **fit_inverse_transform=True** 时）。
- **fit_inverse_transform**：学习逆变换（用于重建）。

使用 **fit()** 方法在训练图像上拟合两个模型，如下所示：

```
pca = PCA(n_components=30)
kernel_pca = KernelPCA(n_components=400, kernel="rbf", gamma=1e-3,
                     fit_inverse_transform=True, alpha=5e-3)
pca.fit(X_train_noisy)
_ = kernel_pca.fit(X_train_noisy)
pca.n_features_in_, kernel_pca.n_features_in_
# (784, 784)
```

现在，让我们将带噪的*测试*图像投影到核空间（使用 **transform()** 函数），然后重建（使用 **inverse_transform()**）图像（注意 **KernelPCA** 同时支持 **transform()** 和 **inverse_transform()**）。由于使用的成分数量少于原始特征的数量，因此这不是精确重建，而是近似重建，即会获得原始测试图像的近似值。通过丢弃在 PCA 中对总体方差贡献最小的成分（在 kPCA 中类似），目的是抑制噪声并保留数据中最重要的结构信息。

对于 **kPCA**，由于使用了非线性核来学习基，并且使用了**核岭回归**来学习映射函数，因此应该会发生更好的重建，如下所示：

```
X_reconstructed_kernel_pca = kernel_pca.inverse_transform(kernel_pca.transform(
    X_test_noisy))
X_reconstructed_pca = pca.inverse_transform(pca.transform(X_test_noisy))
```

让我们使用**均方误差**（MSE）来定量评估图像重建（例如，使用 **np.mean((X_test - X_reconstructed_pca) ** 2))** 计算 **PCA** 的 MSE，类似地计算 **kPCA** 的 MSE。

使用 **plot_digits()** 函数绘制原始（未损坏）和重建的测试数字图像（通过 **PCA** 和 **kPCA** 获得），以及 **MSE** 值。你应该会得到类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_117_0.png)

从前面的输出可以看出，虽然PCA的均方误差（MSE）低于kPCA，但请注意kPCA能更好地去除背景噪声并提供更平滑的图像。
此外，使用**kPCA**进行去噪的结果将取决于超参数**n_components**、**gamma**和**alpha**（调整它们并注意MSE的变化）。

## 结论

在本章中，我们专注于解决图像修复和图像处理逆问题中的诸多问题。至此，你应该能够应用非线性滤波器（如中值和加权中值滤波器）对图像进行去噪，应用非盲反卷积（使用逆滤波器、维纳滤波器）、盲与非盲反卷积（使用RL算法）、TV去噪（使用Chambolle和Bregman算法）、小波去噪、非局部和双边滤波器进行图像修复，以及使用贝叶斯MAP估计和核PCA进行图像去噪，并能运用不同的Python库，如**scikit-image**、**scipy.ndimage**、**SimpleITK**、**opencv-python**、**pywt**和**matplotlib**。
在下一章中，我们将继续讨论解决更多的图像修复和图像修复问题；我们将看到如何应用一些深度神经网络（如自编码器和GAN）来解决图像去模糊和去雨等问题。

## 关键术语

TV去噪、Richardson-Lucy、核PCA、维纳、MAP贝叶斯、小波、反卷积、ROF、Chambolle、Bregman。

## 问题

- 1. 证明以下损失函数的优化（最小化）问题的解由法方程给出：
$$loss_{Ridge} = (g - Af)^T(g - Af) + \alpha f^T f$$
$$f = (A^T A + \alpha I)^{-1} A^T g$$

- 2. 数值分析表明，与使用法方程求解逆问题相比，求解增广方程更为可取，如下式所示，这可以通过**最小二乘求解器（lsqr）**来完成。
$$\begin{pmatrix} A \\ \sqrt{\alpha} I \end{pmatrix} f = \begin{pmatrix} g \\ 0 \end{pmatrix}$$
将其与本章中用于求解法方程的方法在达到收敛所需的迭代次数方面进行比较。

- 3. 当从中位数取值时，绝对偏差之和最小：设$S = \{X_1, X_2, ..., X_n\}$是一组数，使得$X_1 \le X_2 \le \cdots \le X_n$。证明当$\theta = \text{median}(S)$时，$\sum_{k=1}^n |X_k - \theta|$最小。

- 4. 从带噪声的豆子图像开始；可视化**DWT**系数在使用不同阈值进行阈值处理时的变化，并绘制去噪图像**PSNR**的变化，比较硬阈值与软阈值处理，并找到对应于峰值**PSNR**值的阈值；你应该得到一个类似于下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_120_0.png)

- 5. 使用**Savitzky-Golay**滤波器（scipy.signal.savgol_filter）对图像进行去噪。调整*窗口长度*和*多项式阶数*参数，以理解其对平滑效果的影响。

- 6. **噪声对逆滤波器的影响：** 从$G(u,v) = F(u,v)H(u,v) + N(u,v)$开始，其中$N(u,v)$是加性噪声的频谱。证明随着加性噪声增强，使用逆滤波器进行修复会受到严重影响（用示例演示）。维纳滤波器能否解决这个问题？

- 7. 比较使用scipy.signal中的维纳反卷积实现与使用skimage.restoration中的**Wiener-Hunt反卷积**及其无监督版本实现所获得的修复图像质量（例如，使用**PSNR**）。

- 8. 使用skimage.restoration中的denoise_nl_means()和denoise_bilateral()函数，对带噪声的图像应用非局部均值和双边去噪。将结果与使用opencv-python获得的结果进行比较。

- 9. 使用opencv-python的非局部均值去噪实现代码，以3D方式可视化PSNR和去噪所需时间如何随输入参数h和searchWindowSize变化，你应该得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_121_0.png)

尝试更改其他参数的值，以观察对去噪图像质量和计算效率的影响。

- 10. **各向异性扩散**：参考《*Image Processing Masterclass with Python*》（第5章）一书，实现经典的**Perona-Malik**算法来修复退化图像，并将输出与其他修复方法进行比较。

- 11. **Python中的深度逆问题**：按照以下研究论文 https://www1.icsi.berkeley.edu/~stellayu/publication/doc/2020deepInPyISMRM.pdf 中的说明，使用Python包deepinpy实现深度图像重建。

## 参考文献

- 1. https://math.stackexchange.com/questions/113270/the-median-minimizes-the-sum-of-absolute-deviations-the-ell-1-norm/4281480#4281480
- 2. https://www.owlnet.rice.edu/~elec539/Projects99/BACH/proj2/intro.html
- 3. https://www.youtube.com/watch?v=WYtKSZcX944
- 4. http://www0.cs.ucl.ac.uk/staff/S.Arridge/teaching/optimisation/
- 5. https://www.ipol.im/pub/art/2012/g-tvd/article_lr.pdf
- 6. https://mathworld.wolfram.com/Euler-LagrangeDifferentialEquation.html
- 7. https://sipi.usc.edu/database/database.php
- 8. http://leap.ee.iisc.ac.in/sriram/teaching/MLSP_16/refs/W24-Wavelets.pdf
- 9. https://courses.cs.duke.edu/cps258/fall06/references/Nonnegative-iteration/Richardson-alg.pdf
- 10. https://web.archive.org/web/20190110142859/https://pdfs.semanticscholar.org/9e3f/a71e22caf358dbe873e9649f08c205d0c0c0.pdf
- 11. https://www.amazon.com/Python-Image-Processing-Cookbook-processing-ebook/dp/B084ZN7Y5F/
- 12. https://www.amazon.com/Hands-Image-Processing-Python-interpretation-ebook/dp/B07J664F9S/
- 13. https://www.amazon.com/Image-Processing-Masterclass-Python-Techniques-ebook/dp/B08YK4CC7S/
- 14. https://www.scratchapixel.com/lessons/digital-imaging/simple-image-manipulations/bookeh-effect
- 15. https://arxiv.org/pdf/1004.5538.pdf
- 16. https://scikit-image.org/docs/dev/api/skimage.restoration.html
- 17. https://in.mathworks.com/videos/understanding-wavelets-part-1-what-are-wavelets-121279.html
- 18. https://web.stanford.edu/dept/statistics/cgi-bin/donoho/wp-content/uploads/2018/08/denoiserelease3.pdf
- 19. https://users.soe.ucsc.edu/~manduchi/Papers/ICCV98.pdf
- 20. http://www.iro.umontreal.ca/~mignotte/IFT6150/Articles/Buades-NonLocal.pdf
- 21. https://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=C2973F67552E7DD1D2FB5D592DFE9ACB?doi=10.1.1.100.3636&rep=rep1&type=pdf
- 22. https://github.com/wncc/CodeInQuarantine/blob/master/Week_3_ML/denoising-task/task.pdf

# 第2章
更多图像修复与图像修复

### 引言

图像修复和修复是图像处理和计算机视觉中的关键任务，旨在恢复图像中退化或缺失的部分。修复技术通过去除噪声、校正模糊和重建丢失信息来提高图像质量，而修复则侧重于以视觉上合理的方式填充缺失或损坏的区域。

在本章中，我们将继续讨论图像修复，重点解决图像修复问题，使用传统方法和基于深度学习的方法。正如*第1章，图像修复与图像处理中的逆问题*中所解释的，修复是一个填充/替换图像中损坏、缺失或损坏部分的过程。我们将学习如何使用变分方法来解决图像修复问题。然而，本章的主要重点将是使用最近先进的深度学习模型，如自编码器和GAN，来解决图像去噪和修复问题。

### 结构

在本章中，我们将讨论以下主题：

- 使用自编码器进行去噪
- 使用DeblurGAN进行盲去模糊
- 图像修复
- 使用opencv-python进行各向异性扩散去噪
- 使用keras进行简单的深度图像修复
- 使用DCGAN进行语义图像修复

### 目标

在本章结束时，读者将更深入地理解各种图像修复和修复技术，以恢复退化图像和重建缺失区域。你将探索使用自编码器进行去噪、使用DeblurGAN进行盲去模糊以及不同的修复方法。此外，你将获得使用**opencv-python**进行基于各向异性扩散的去噪、使用Keras进行深度图像修复以及使用**深度卷积生成对抗网络（DCGAN）**进行语义修复的实践经验。这些技术将使你掌握在计算机视觉实际应用中有效修复和增强图像的技能。

## 使用自编码器进行去噪

自编码器是一种神经网络，它以无监督的方式学习输入数据的表示（使用其隐藏层$h_{W,b}(x) \approx x$）。换句话说，它学习一个近似于恒等函数的函数，使得输出$\hat{x}$与输入$x$相似（如*图2.1*所示）。通过对网络施加约束，例如，通过具有通过使用比输入维度**更少**的隐藏单元数量，我们可以发现输入数据中有趣的结构（例如，在隐藏单元中学习一个压缩表示，然后重建输出）。请参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_126_0.png)

**图 2.1：** *自编码器的基本架构*

**去噪自编码器**是自编码器的随机版本，它接收被噪声污染的输入，然后通过训练来恢复原始输入，从而学习到良好的表示。我们首先训练一个去噪自编码器，从一组带噪声的和（真实）干净的（训练）输入图像中学习鲁棒的表示，然后利用它在给定带噪声的（测试）输入图像时生成去噪后的输出图像。

## 稀疏去噪自编码器

在稀疏自编码器中，对隐藏单元施加一个**稀疏性约束**，并训练自编码器以发现输入中的有趣结构。当一个隐藏神经元的输出值接近1时，可以认为它是激活的（触发）。相反，如果其输出值接近0，则认为它是不活跃的。该约束要求隐藏神经元在大多数时间保持不活跃状态。参考*图 2.1*：如果 $a_j^{(2)}(x)$ 表示当网络接收到特定输入 $x$ 时，第 $j^{th}$ 个隐藏单元（在隐藏层中，即第2层）的激活值，并且隐藏单元 $j$ 的平均激活值记为 $\hat{\rho}_j = \frac{1}{m} \sum_{i=1}^m a_j^{(2)}x^{(i)}$，那么施加的约束是 $\hat{\rho}_j = \rho$，其中超参数 $\rho$ 代表*稀疏性*。它通常被设置为一个接近0的非常小的值（例如，$\rho = 0.05$）。

为了满足稀疏性约束，大多数隐藏单元的激活值必须接近0，因此在优化目标函数中添加了一个额外的惩罚项，该惩罚项惩罚 $\hat{\rho}_j$ 显著偏离 $\rho$。例如，以下针对每个隐藏单元 $j$ 的 **Kullback-Leibler (KL)** 散度项被作为惩罚项添加到代价函数中：

$$KL(\rho||\hat{\rho}_j) = \rho \log \frac{\rho}{\hat{\rho}_j} + (1 - \rho) \log \frac{1 - \rho}{1 - \hat{\rho}_j}$$

这个惩罚函数具有这样的性质：当 $\hat{\rho}_j = \rho$ 时，$KL(\rho||\hat{\rho}_j) = 0$ 达到最小值。否则，当 $\hat{\rho}_j$ 偏离 $\rho$ 时，它会单调递增。因此，当这个惩罚项被最小化时，它将迫使 $\hat{\rho}_j$ 接近 $\rho$。总体的代价函数是：

$$J_{sparse}(W, b) = J(W, b) + \beta \sum_{j=1}^{s_2} KL(\rho||\hat{\rho}_j)$$

这里，$s_2$ 是隐藏层 $L_2$ 的大小（隐藏单元的数量），$W, b$ 代表通过损失反向传播学习的权重和偏置参数，$\beta$ 是一个控制惩罚（稀疏性）项权重的超参数。

既然我们已经了解了基本概念，现在准备用 **tensorflow** 实现一个**稀疏去噪自编码器**。我们将从 **notMNIST** 输入图像（英文字母）的带噪声版本开始，训练一个自编码器来从输入中重建干净的图像。

像往常一样，让我们从导入所需的 Python 库开始。注意，我们将使用 **tensorflow** v1 的特性，并禁用 v2 的即时执行：

```python
import tensorflow as tf
print(tf.__version__)
# 2.6.0
tf.compat.v1.disable_eager_execution()
import math
import matplotlib.pyplot as plt
import os
import numpy as np
from cv2 import imread
```

让我们使用以下函数 **read_images()** 从相应的文件夹加载输入的 notMNIST 字母（$A-J$）图像。注意，它使用 **os.walk()** 函数搜索10个子文件夹（每个字母一个）中的所有 **png** 图像文件，并存储找到的每张图像及其标签（类别）。请参考以下代码片段：

```python
def read_images(dataset_path = 'images/notmnist'):
    images = []
    labels = []
    label = 0
    classes = sorted(os.walk(dataset_path).__next__()[1])
    for c in classes:
        c_dir = os.path.join(dataset_path, c)
        walk = os.walk(c_dir).__next__()
        for sample in walk[2]:
            if sample.endswith('.png'):
                try:
                    image = imread(os.path.join(c_dir, sample), 0)
                    images.append(image.ravel())
                    labels.append(c)
                except:
                    None
        label += 1
    images = np.asarray(images, dtype=np.uint8)
    return images
```

下一个函数 **kl_divergence()** 实现了 KL 散度函数，这是要添加到优化代价函数中以确保稀疏性的惩罚项：

```python
def kl_divergence(p, p_hat):
    return p * tf.math.log(p) - p * tf.math.log(p_hat) + \
        (1 - p) * tf.math.log(1 - p) - (1 - p) * tf.math.log(1 - p_hat)
```

现在，让我们在开始训练之前，将输入图像中的像素值归一化到 [0,1] 之间，并打乱图像顺序：

```python
x_train = read_images()
x_train = x_train / x_train.max()
np.random.shuffle(x_train)
```

让我们设置超参数值。注意，单个隐藏层 $L_2$ 中的隐藏单元数量选择为200，每个输入图像是28×28。因此，当展平时，输入维度 $n$ 变为784。请参考以下代码片段：

```python
p = 0.01
learning_rate = 1e-3
epochs = 40
batch_size = 100
reg_term_lambda = 2*1e-3
beta = 3
n = 784
n_hidden = 200
```

现在让我们深入实现的核心，按照以下步骤定义模型：

1.  让我们定义 **tensorflow** (v1) 的占位符用于输入（一个用于原始输入 $x$，另一个用于带噪声的版本 $x_{noisy}$）/ 重建输出（$\hat{x}$），以及 **tensorflow** 变量用于存储要学习的权重和偏置参数。使用 **tf.random.normal()** 函数并设置适当的参数来初始化这些变量。
2.  注意我们有几组权重参数（$W_1, W_2$），第一组在输入层和隐藏层之间，另一组在隐藏层和输出层之间。偏置参数也是如此。
3.  使用矩阵乘法计算隐藏层和输出层的前向传播。
4.  计算隐藏单元的平均激活值 $\hat{p}$。
5.  计算 KL 散度惩罚项 $loss_{KL}$，以确保稀疏性。
6.  定义重建的平方损失函数。注意，损失函数使用的是原始图像 $x$ 的重建误差，而不是带噪声的输入，即 $loss_{MSE} = (x - \hat{x})^2$。
7.  在代价函数中添加权重的 $L_2$ 正则化（以防止过拟合）$reg_{L_2}(W)$。
8.  添加一个额外的惩罚项，即 KL 散度 $loss_{KL}$。
9.  代价函数是上述3个函数的总和：$loss = loss_{MSE} + reg_{L_2} + loss_{KL}$。
10. 在前向传播过程中，你需要计算 $\hat{p}$ 值，以便计算稀疏性的惩罚项。
11. 注意我们这里使用 **Adam**（自适应矩估计，使用自适应学习率和动量进行高效的随机梯度下降）优化器（通过反向传播更新参数）。

请参考以下代码片段：

```python
x = tf.compat.v1.placeholder(tf.float32, [None, n])
x_noisy = tf.compat.v1.placeholder(tf.float32, [None, n])
xhat= tf.compat.v1.placeholder(tf.float32, [None, n])
W1 = tf.Variable(tf.random.normal([n, n_hidden], stddev=0.03), name='W1')
b1 = tf.Variable(tf.random.normal([n_hidden]), name='b1')
W2 = tf.Variable(tf.random.normal([n_hidden, n], stddev=0.03), name='W2')
b2 = tf.Variable(tf.random.normal([n]), name='b2')
linear_layer_one_output = tf.add(tf.matmul(x_noisy, W1), b1)
layer_one_output = tf.nn.sigmoid(linear_layer_one_output)
linear_layer_two_output = tf.add(tf.matmul(layer_one_output,W2),b2)
xhat = tf.nn.sigmoid(linear_layer_two_output)
mse_loss = (xhat - x)**2
p_hat = tf.reduce_mean(tf.clip_by_value( \
                layer_one_output,1e-10,1.0),axis=0)
kl = kl_divergence(p, p_hat)
cost = tf.reduce_mean(tf.reduce_sum(mse_loss, axis=1)) + \
            reg_term_lambda*(tf.nn.l2_loss(W1) + tf.nn.l2_loss(W2)) + \
            kl
```

## 使用带跳跃连接的卷积自编码器进行去噪

在本节中，你将学习如何使用一个非常深的全卷积**残差编码器-解码器神经网络（RED-Net）**进行图像去噪和修复。该网络由多个卷积层和转置卷积层组成，使其能够学习从损坏图像（作为输入）到去噪原始图像（作为输出）的端到端映射。卷积层通过捕捉图像内容的抽象来消除损坏。转置卷积层通过上采样特征图来恢复图像细节[1]。
为避免训练困难，卷积层和转置卷积层通过跳跃层连接对称地链接（如下*图2.4*所示），以使训练过程更快收敛并获得更好的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_135_0.png)

**图2.4：** *RED-Net架构*
**来源：** [https://arxiv.org/pdf/1606.08921.pdf](https://arxiv.org/pdf/1606.08921.pdf)

从卷积层到其镜像对应的转置卷积层的跳跃连接具有以下优点：

- 它在反向传播时处理梯度消失问题。
- 跳跃连接将图像细节从卷积层传递到转置卷积层，这有助于恢复干净的图像。

同样，我们将使用**tensorflow**实现这个深度学习模型，这次我们将使用**keras**库函数。让我们从导入所需的库开始：

```python
import tensorflow as tf
from keras import layers, models, initializers
import numpy as np
import cv2
import matplotlib.pyplot as plt
```

让我们详细指导逐步实现，回顾以下内容：

1.  通常，网络中包含以下层：卷积（**Conv2D**）、转置卷积（**Conv2DTranspose**）和逐元素求和（**Add**）。每层之后都接一个**修正线性单元**（**ReLU**）。
2.  添加了一个额外的层**BatchNormalization**。它应用一种变换，使输出均值接近0，输出标准差接近1。该层仅在训练数据与推理数据具有相似统计特性后，在推理期间对其输入进行归一化，并解决**内部协变量偏移**问题。
3.  对于逐元素求和层，输出是两个输入的逐元素和。
4.  学习从损坏图像到干净图像的端到端映射需要估计由卷积和转置卷积核表示的权重Θ。
5.  卷积层作为特征提取单元，保留图像细节并消除损坏。经过卷积层的前向传播后，损坏的输入被转换为干净的输入，尽管可能丢失一些细微细节。然后结合转置卷积层来恢复细节，输出恢复的干净版本。此外，添加了从卷积层到其对应的镜像转置卷积层的跳跃连接。传递的卷积特征图与转置卷积特征图逐元素求和，并在修正后传递到下一层。
6.  用于图像去噪的网络深度从20到30层不等。这是通过for循环实现的，通过迭代添加层组来完成，如下一个代码片段所示，使用**rednet()**函数，该函数返回指定深度的模型，其中**depth**和卷积/转置卷积层的滤波器数量（**n_filters**，默认为128）作为输入参数传递。
7.  请注意，转置卷积有时（错误地）被称为反卷积，因为反卷积意味着去除卷积的影响，而这并非此处的目标。它也被称为上采样卷积，这对于它所执行的任务（即上采样输入特征图）是直观的。

参考以下代码示例：

```python
def rednet(depth=20, n_filters=128, kernel_size=(3, 3),
                     skip_step=2, n_channels=1):
    num_connections = np.ceil(depth / (2 * skip_step))
                       if skip_step > 0 else 0
    x = layers.Input(shape=[None, None, n_channels], name="InputImage")
    y = x
    encoder_layers = []
    with tf.name_scope("REDNet"):
        for i in range(depth // 2):
            with tf.name_scope("EncoderLayer{}".format(i + 1)):
                y = layers.Conv2D(n_filters, kernel_size=kernel_size,
                    kernel_initializer=initializers.glorot_uniform(),
                    padding="same", activation=None, use_bias=False,
                    name="Layer{}_Conv".format(i + 1))(y)
                y = layers.BatchNormalization(name="Layer{}_BatchNorm"
                                              .format(i + 1))(y)
                y = layers.ReLU(name="Layer{}_Actv".format(i + 1))(y)
                encoder_layers.append(y)
        j = int((num_connections - 1) * skip_step)  # Encoder layers count
        k = int(depth-(num_connections-1)*skip_step) # Decoder layers cnt
        for i in range(depth // 2 + 1, depth):
            with tf.name_scope("DecoderLayer{}".format(i + 1)):
                y = layers.Conv2DTranspose(n_filters,
                    kernel_size=kernel_size,
                    kernel_initializer=initializers.glorot_uniform(),
                    padding="same", activation=None, use_bias=False,
                    name="Layer{}_Conv".format(i))(y)
                y = layers.BatchNormalization(name="Layer{}_BatchNorm"
                                              .format(i))(y)
```

现在让我们回顾以下步骤，以学习模型的权重参数：

1.  在数据集上训练模型。让我们在使用**tf.compat.v1.Session()**创建的会话中运行训练**epochs**（例如，运行40个**epochs**），使用以下代码片段。
2.  **session**允许执行图或图的一部分。它为此目的分配资源，并保存中间结果和变量的实际值。
3.  遍历批次，每次使用**x_train[cur:cur+batch_size]**从训练数据集中获取**batch_size=100**张图像。
4.  添加随机高斯噪声（使用**np.random.normal()**函数）以噪声标准差0.15（尝试更改此值）损坏输入图像（$x$）和（当前）批次，$x_{noisy} = x + noise$。
5.  请注意，你需要将$x$和$x_{noisy}$（以批次形式）传递给**tensorflow session.run()**图计算的**feed_dict**，以对应占位符。
6.  计算每个epoch的损失函数值（在批次上取平均），并存储在列表**losses**中。
7.  使用**W1.eval(session)**获取到目前为止学习到的权重。
8.  使用**xhat.eval(session)**，用到目前为止训练的模型预测**去噪**图像（$\hat{x}$）。

参考以下代码片段：

```python
beta*tf.reduce_sum(kl)
optimiser = tf.compat.v1.train.AdamOptimizer(learning_rate=learning_rate,
    beta1=0.9, beta2=0.999, epsilon=1e-08).minimize(cost)
init_op = tf.compat.v1.global_variables_initializer()

losses = []
with tf.compat.v1.Session() as sess:
    sess.run(init_op)
    total_batch = int(len(y_train) / batch_size)
    cur = 0
    for epoch in range(epochs):
        mean_cost = 0
        for i in range(total_batch):
            batch_x = x_train[cur:cur+batch_size]
            noise = np.random.normal(0, 0.15, batch_x.shape)
            batch_x_noisy = batch_x + noise
            _, c = sess.run([optimiser, cost],
                           feed_dict={x: batch_x, x_noisy: batch_x_noisy})
            mean_cost += c / total_batch
        losses.append(mean_cost)
        if((epoch + 1) % 10 == 0):
            input_images = batch_x
            noisy_image = batch_x_noisy
            weight_images = W1.eval(sess).transpose()
            output_images = xhat.eval(feed_dict={x: batch_x,
                                   x_noisy: batch_x_noisy}, session=sess)
            # TODO: plot images here
        cur += batch_size
```

从前面的代码片段可以看出，你可以绘制训练进度（预期**损失**函数值下降）并可视化原始图像和去噪图像（通过模型预测获得），绘图代码留作练习（在前面的代码片段中填写*TODO*部分），如下所示：

1.  绘制**损失**函数值以查看其在**epochs**上的衰减（留作练习，在前面的代码片段中的**TODO**部分插入你的代码。以下*图2.2*显示了运行40个**epochs**后可能看到的输出：

![](img/17b0637b2571b87cf33e7a49631647a1_133_0.png)

**图2.2：** *损失函数值在epochs上的衰减*

2.  绘制原始和带噪声的输入、学习到的权重以及去噪输出（例如，每10个**epochs**一次）。你应该得到一个类似于下图的图形（例如，在40个epochs之后）：

![](img/17b0637b2571b87cf33e7a49631647a1_134_0.png)

## 使用GCANet进行去雨

在本问题中，我们将专注于使用一个*预训练*的深度学习模型（**去雾**网络）对图像进行去雨处理，即输入将是一张雨天环境下的图像，输出将是去除雨纹分量后的图像。给定一张有雾的输入图像，去雾网络试图恢复未损坏的内容。同样，我们不使用传统的手工制作或低级图像先验作为约束，而是直接使用一个名为**门控上下文聚合网络（GCANet）**的端到端深度神经网络来恢复无雾图像。该网络采用了最新的平滑扩张技术来消除由扩张卷积引起的网格伪影，并使用一个门控子网络来融合不同层级的特征。下图*图2.7*展示了该深度神经网络的架构[3]：

![](img/17b0637b2571b87cf33e7a49631647a1_140_1.png)

让我们理解这个模型的工作原理：

- 使用编码器，将有雾的输入图像编码为特征图。接着，聚合更多的上下文信息，并融合不同层级的特征（无需下采样）以增强特征图。
- 使用了平滑的**扩张卷积**（通过扩张卷积层实现）和一个额外的门控子网络。
- 在将增强后的特征图解码回原始图像空间后，计算目标雾气残差。然后，将获得的残差添加到有雾的输入图像中，得到最终的无雾图像。
- 从不同层级提取特征图 $F_l, F_m, F_h$，并输入到门控融合子网络中。门控融合子网络输出三个不同的重要性权重，即 $(M_l, M_m, M_h)$（分别对应三个特征层级）。最后，使用回归得到的重要性权重来（线性地）组合这三个来自不同层级的特征图。

让我们使用PyTorch来实现这个模型。首先导入所需的库：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.autograd import Variable
import numpy as np
from PIL import Image
import os
```

让我们通过以下代码片段，深入探讨使用原始**GCANet**实现[8]的核心部分：

- 下一个代码块中的类**SmoothDilatedResidualBlock**通过堆叠使用**ShareSepConv**类、普通卷积块（**nn.Conv2d**）和实例归一化块（**nn.InstanceNorm2d**，它计算单个样本上每个通道的均值和标准差，并实现特定于实例的归一化）的平滑扩张卷积块，实现了平滑扩张的**ResBlock**（**残差块**是深度神经网络中的一个关键组件，它通过使用**跳跃连接**来缓解**梯度消失**问题，从而帮助训练非常深的模型）。

- 请注意，所有类都继承自**torch.nn.Module**，并实现了几个方法：
    - **__init__()**：在对象实例化时调用的构造函数，它定义了网络的结构并初始化成员变量。
    - **forward()**：此方法用于在块中的层上运行前向传播。

请参考以下代码片段：

```python
class ShareSepConv(nn.Module):
    def __init__(self, kernel_size):
        super(ShareSepConv, self).__init__()
        assert kernel_size % 2 == 1, 'kernel size should be odd!'
        self.padding = (kernel_size - 1) // 2
        weight_tensor = torch.zeros(1, 1, kernel_size, kernel_size)
        weight_tensor[0, 0, (kernel_size - 1) // 2,
                      (kernel_size - 1) // 2] = 1
        self.weight = nn.Parameter(weight_tensor)
        self.kernel_size = kernel_size

    def forward(self, x):
        inc = x.size(1)
        expand_weight = self.weight.expand(inc, 1, self.kernel_size,
                                          self.kernel_size).contiguous()
        return F.conv2d(x, expand_weight, None, 1, self.padding, 1, inc)

class SmoothDilatedResidualBlock(nn.Module):
    def __init__(self, num_channels, dilation=1, groups=1):
        super(SmoothDilatedResidualBlock, self).__init__()
        self.pre_conv1 = ShareSepConv(dilation*2 - 1)
        self.conv1 = nn.Conv2d(num_channels, num_channels, 3, 1,
                               padding=dilation, dilation=dilation, groups=groups, bias=False)
        self.norm1 = nn.InstanceNorm2d(num_channels, affine=True)
        self.pre_conv2 = ShareSepConv(dilation*2 - 1)
        self.conv2 = nn.Conv2d(num_channels, num_channels, 3, 1,
                               padding=dilation, dilation=dilation, groups=groups, bias=False)
        self.norm2 = nn.InstanceNorm2d(num_channels, affine=True)

    def forward(self, x):
        y = F.relu(self.norm1(self.conv1(self.pre_conv1(x))))
        y = self.norm2(self.conv2(self.pre_conv2(y)))
        return F.relu(x+y)

class ResidualBlock(nn.Module):
    def __init__(self, num_channels, dilation=1, groups=1):
        super(ResidualBlock, self).__init__()
        self.conv1 = nn.Conv2d(num_channels, num_channels, 3, 1,
                               padding=dilation, dilation=dilation,
                               groups=groups, bias=False)
        self.norm1 = nn.InstanceNorm2d(num_channels, affine=True)
        self.conv2 = nn.Conv2d(num_channels, num_channels, 3, 1,
                               padding=dilation, dilation=dilation,
                               groups=groups, bias=False)
        self.norm2 = nn.InstanceNorm2d(num_channels, affine=True)

    def forward(self, x):
        y = F.relu(self.norm1(self.conv1(x)))
        y = self.norm2(self.conv2(y))
        return F.relu(x+y)
```

类**GCANet**实现了**GCANet**架构。如*图2.7*所示，该网络首先使用一系列卷积层，接着是一系列**SmoothDilatedResidualBlock**层，然后是一个**ResidualBlock**，最后是一个转置卷积（**nn.ConvTranspose2d**）块，后面跟着一系列卷积块。

```python
class GCANet(nn.Module):
    def __init__(self, in_c=4, out_c=3, only_residual=True):
        super(GCANet, self).__init__()
        self.conv1 = nn.Conv2d(in_c, 64, 3, 1, 1, bias=False)
        self.norm1 = nn.InstanceNorm2d(64, affine=True)
        self.conv2 = nn.Conv2d(64, 64, 3, 1, 1, bias=False)
        self.norm2 = nn.InstanceNorm2d(64, affine=True)
        self.conv3 = nn.Conv2d(64, 64, 3, 2, 1, bias=False)
        self.norm3 = nn.InstanceNorm2d(64, affine=True)
        self.res1 = SmoothDilatedResidualBlock(64, dilation=2)
        self.res2 = SmoothDilatedResidualBlock(64, dilation=2)
        self.res3 = SmoothDilatedResidualBlock(64, dilation=2)
```

python
self.res4 = SmoothDilatedResidualBlock(64, dilation=4)
self.res5 = SmoothDilatedResidualBlock(64, dilation=4)
self.res6 = SmoothDilatedResidualBlock(64, dilation=4)
self.res7 = ResidualBlock(64, dilation=1)
self.gate = nn.Conv2d(64 * 3, 3, 3, 1, 1, bias=True)
self.deconv3 = nn.ConvTranspose2d(64, 64, 4, 2, 1)
self.norm4 = nn.InstanceNorm2d(64, affine=True)
self.deconv2 = nn.Conv2d(64, 64, 3, 1, 1)
self.norm5 = nn.InstanceNorm2d(64, affine=True)
self.deconv1 = nn.Conv2d(64, out_c, 1)
self.only_residual = only_residual
def forward(self, x):
    y = F.relu(self.norm1(self.conv1(x)))
    y = F.relu(self.norm2(self.conv2(y)))
    y1 = F.relu(self.norm3(self.conv3(y)))
    y = self.res1(y1)
    y = self.res2(y)
    y = self.res3(y)
    y2 = self.res4(y)
    y = self.res5(y2)
    y = self.res6(y)
    y3 = self.res7(y)
    gates = self.gate(torch.cat((y1, y2, y3), dim=1))
    gated_y = y1 * gates[:,[0],:,:] + y2 * gates[:, [1], :, :] + \
                         y3 * gates[:, [2], :, :]
    y = F.relu(self.norm4(self.deconv3(gated_y)))
    y = F.relu(self.norm5(self.deconv2(y)))
    if self.only_residual:
        y = self.deconv1(y)
    else:
        y = F.relu(self.deconv1(y))
    return y

除了输入图像外，如果将输入图像中预先计算的边缘作为辅助信息馈送到网络中，通常对网络学习非常有帮助。为此，函数 **edge_compute()** 会预先从图像中计算边缘。

python
def edge_compute(x):
    x_diffx = torch.abs(x[:,:,1:] - x[:,:,:-1])
    x_diffy = torch.abs(x[:,1:,:] - x[:,:-1,:])
    y = x.new(x.size())
    y.fill_(0)
    y[:,:,1:] += x_diffx
    y[:,:,-1] += x_diffx
    y[:,1:,:] += x_diffy
    y[:,:-1,:] += x_diffy
    y = torch.sum(y,0,keepdim=True)/3
    y /= 4
    return y

让我们通过逐步解释接下来的代码片段，来理解如何实例化模型类、加载预训练权重并在模型上运行推理：

1.  将 **GCANet** 类实例化到变量 **net** 中，并使用 **torch.load()** 方法加载预训练模型权重。然后使用 **net.eval()** 将网络设置为评估模式，此时它已准备好进行预测。
2.  读取雨天输入图像（使用 **PIL 的 Image.open()** 方法）。假设图像尺寸是 4 的倍数。如果不是，则相应地调整其大小。
3.  使用 **torch.cat()** 将预先计算的边缘（使用 **edge_compute()**）与有雾的输入图像沿通道维度拼接，以获得模型的最终输入。
4.  根据需要，将 **numpy ndarray** 转换为 **pytorch tensor**（使用 **torch.from_numpy()**），或反向转换（使用 **.numpy()** 方法）。
5.  **torch.no_grad()** 通过临时将所有 **requires_grad** 标志设置为 **False** 来停用自动求导引擎。
6.  在神经网络上运行一次前向传播（使用 **net()**）以预测去雨后的输出图像。
7.  使用以下代码片段绘制输入和输出的去雨图像：

python
model = 'models/wacv_gcanet_derain.pth'
net = GCANet(in_c=4, out_c=3, only_residual=False)
net.float()
net.load_state_dict(torch.load(model, map_location='cpu'))
net.eval()
img_path = 'images/bridge.jpg'
img = Image.open(img_path).convert('RGB')
im_w, im_h = img.size
if im_w % 4 != 0 or im_h % 4 != 0:
    img = img.resize((int(im_w // 4 * 4), int(im_h // 4 * 4)))
img = np.array(img).astype('float')
img_data = torch.from_numpy(img.transpose((2, 0, 1))).float()
edge_data = edge_compute(img_data)
in_data = torch.cat((img_data, edge_data), dim=0) \
                        .unsqueeze(0) - 128
in_data = in_data.float()
with torch.no_grad():
    pred = net(Variable(in_data))
out_img_data = pred.data[0].cpu().float().round().clamp(0, 255)
out_img = Image.fromarray(out_img_data.numpy().astype(np.uint8) \
                          .transpose(1, 2, 0))
plt.figure(figsize=(12,10))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(121), plt.imshow(img.astype(int)), plt.axis('off')
plt.title('original', size=20)
plt.subplot(122), plt.imshow(out_img), plt.axis('off')
plt.title('derained', size=20)
plt.show()

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_147_0.png)

图 2.8：使用预训练的 GCANet 进行去雨

## 使用 DeblurGAN 进行盲去模糊

在本节中，我们将学习如何使用一种名为 **DeblurGAN** 的端到端生成式深度学习模型，来解决单张照片的盲运动去模糊问题。该学习基于条件 **生成对抗网络 (GAN)** 和内容损失。如 *第 1 章，图像恢复与图像处理中的逆问题* 中所述，去模糊问题分为两类：**盲**去模糊和**非盲**去模糊，分别对应于不假设和假设模糊核已知的情况。当模糊函数未知时，盲去模糊算法会同时估计潜在的清晰图像和模糊核（如 **Richardson-Lucy** 算法，在 *第 1 章，图像恢复与图像处理中的逆问题* 中实现）。GAN 是一种无监督机器学习形式，它同时训练两个相互竞争的网络，即判别器和生成器，如 *图 2.9* 所示。它们的角色是：

- **生成器** $G$ 接收噪声作为输入并生成一个样本。生成器的目标是通过生成感知上令人信服、无法与真实样本区分开来的样本来欺骗判别器。
- **判别器** $D$ 接收真实样本和生成的（假）样本，并试图区分它们。判别器的目标是检测生成的假图像，它充当一个二元分类器，当输入是真实图像时输出 1，在假图像的情况下输出 0。

参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_148_0.png)

如果 $x$ 是一张真实图像，$\tilde{x}$ 是由 $G$ 生成的假图像（从噪声 $z$ 生成，即 $\tilde{x} = G(z)$），

- 判别器 $D$ 试图最大化 $D(x)$ 并最小化 $D(\tilde{x})$（或等效地最大化 $1 - D(\tilde{x})$）以检测由 $G$ 生成的*假*图像。
- 生成器 $G$ 试图最大化 $D(\tilde{x})$（或等效地最小化 $1 - D(\tilde{x})$）以欺骗 $D$。

其中我们有：

- $D(x)$：判别器对（真实）图像 x 是**真实**的**概率**的估计（即来自真实数据分布）。
- $D(\tilde{x}) = D(G(z))$：判别器对生成的（假）图像 $\tilde{x}$ 是**真实**的**概率**的估计。

因此，生成器和判别器之间的博弈可以通过以下极小极大目标（在空间中）来表述，也称为**对抗损失**：

$$\min_G \max_D E_{x \sim P_r}[\log(D(x))] + E_{\tilde{x} \sim P_g}[\log(1 - D(\tilde{x}))]$$

其中，$P_r$ 是数据分布，$P_g$ 是由 $\tilde{x} = G(z)$ 定义的模型分布。输入 $z$ 是来自简单噪声分布的样本，$G(z)$ 是生成器在给定输入 $z$ 时输出的（假）图像。GAN 以其生成感知质量良好的样本的能力而闻名。

**条件 GAN (cGAN)** 是 GAN 框架的一种扩展。一个额外的条件信息被输入到判别器和生成器中（如 *图 2.10* 所示），该信息描述了图像的某些方面（例如，如果是 MNIST 图像，$C$ 可以描述数字类别/标签）。这个属性信息被插入到生成器和判别器中。因此，当对抗训练结束后，生成器可以在被要求时生成特定类别的数字。与普通 GAN 不同，cGAN 学习从观测图像 $x$ 和随机噪声向量 $z$ 到 $y$ 的映射，$G: x, z \rightarrow y$。

这里我们有：

- $x$：**条件输入**（例如，一个标签、一张图像或一些观测数据）
- $z$：**随机噪声向量**（用于引入随机性/多样性）
- $y$：目标输出（例如，特定标签的图像、去模糊后的图像、转换后的图像等）

**DeblurGAN**（它实际上是一种**条件 GAN**）的目标是仅给定一张模糊图像 $I_B$ 作为输入（它充当 **cGAN** 的**条件输入**），在没有任何关于模糊核信息的情况下，恢复出清晰图像 $I_S$。去模糊由训练好的 CNN $G_{\theta_G}$ 完成，它充当**生成器**。对于每个 $I_B$，它估计对应的 $I_S$ 图像。此外，在训练阶段，判别器网络 $D_{\theta_D}$ 被引入，两个网络以对抗方式进行训练（即生成器和判别器相互竞争，生成器试图欺骗判别器，而判别器试图区分真实与虚假）。
DeblurGAN 学习：$G(I_{blur}) \rightarrow I_{sharp}$，下表映射了变量：

| 符号 | 在 cGAN 中的含义 | 在 DeblurGAN 中的含义 |
| :--- | :--- | :--- |
| x | 条件输入 | 模糊图像 $I_{blur}$ |
| z | 噪声向量 | 省略（$z = 0$）或忽略 |
| y | 目标输出 | 清晰图像 $I_{sharp}$ |

**表 2.1：变量映射**

**DeblurGAN** 在推理或训练期间不使用噪声向量 z。它是**确定性的**——生成器直接从模糊图像映射到清晰图像（对于给定的模糊，存在*唯一正确*的清晰图像）。
损失函数被表述为**内容损失**（即生成的去模糊图像与真实清晰图像之间的感知差异）和**对抗损失**的组合：

$$L = \underbrace{L_{GAN}}_{\text{对抗损失}} + \lambda \underbrace{L_{\chi}}_{\text{内容损失}}$$
$$\text{总损失}$$

下图展示了生成器网络 $G$ 的架构：

![](img/17b0637b2571b87cf33e7a49631647a1_150_0.png)

从上图可以看出，它包含两个步长为 1 或 2 的*步进卷积块*、九个残差块（**ResBlocks**）和两个转置卷积块。每个 **ResBlock** 由一个卷积层、一个实例归一化层和一个 **ReLU** 激活函数组成。在每个 **ResBlock** 的第一个卷积层之后，添加了概率为 0.5 的 **Dropout** 正则化。此外，引入了一个全局**跳跃**连接，称为 ResOut，CNN 学习一个残差校正 $I_R$ 到模糊图像 $I_B$，因此 $I_S = I_B + I_R$。研究发现，这种表述使得训练更快，并且生成的模型泛化能力更好 [2]。

让我们通过以下代码块导入所有必需的库，开始我们的实现：

```python
import tensorflow as tf
from tensorflow.keras.layers import Input, Conv2D, Activation, Add, \
    UpSampling2D, BatchNormalization, Dropout
from tensorflow.keras.layers import LeakyReLU, Conv2D, Dense, Flatten, \
    Lambda, InputSpec, Layer
from tensorflow.keras.models import Model
import tensorflow.keras.utils as conv_utils
import tensorflow.keras.backend as K
from PIL import Image
import numpy as np
import matplotlib.pylab as plt
from glob import glob
```

让我们按照以下 Python 实现步骤进行，并附上详细说明：

- 参考前面的网络架构。我们将使用 **keras** 实现该网络的一个略微修改版本。
- 以下代码片段中的函数 **res_block()** 使用 **Keras 函数式 API** 实例化一个 Keras Resnet 块。它接受以下参数：一个输入（张量）、滤波器数量、卷积核大小和步长形状、是否使用 dropout，并返回一个 **Keras** 模型。它使用一对 **ReflectionPadding2D** 实例，中间可选一个 **Dropout** 层（以防止过拟合）。
- 函数 **normalize_tuple()** 将单个整数或整数可迭代对象转换为整数元组。
- 注意，这里我们只期望输入图像采用 **channels_last** 图像数据格式（如果要支持其他数据格式，请修改代码），这与 **K.image_data_format()** 相同。

```python
data_format = K.image_data_format()
def res_block(input, filters, kernel_size=(3, 3), strides=(1, 1), \
              dropout=False):
    x = ReflectionPadding2D((1, 1))(input)
    x = Conv2D(filters=filters, kernel_size=kernel_size, \
               strides=strides)(x)
    x = BatchNormalization()(x)
    x = Activation('relu')(x)
    if dropout:
        x = Dropout(0.5)(x)
    x = ReflectionPadding2D((1, 1))(x)
    x = Conv2D(filters=filters, kernel_size=kernel_size, \
               strides=strides,)(x)
    x = BatchNormalization()(x)
    merged = Add()([input, x])
    return merged
def normalize_tuple(value, n):
    return (value,) * n if isinstance(value, int) else tuple(value)
def spatial_reflection_2d_padding(x, padding=((1, 1), (1, 1))):
    #assert len(padding)==2 & len(padding[0])==2 & len(padding[1])==2
    pattern = [[0, 0], list(padding[0]), list(padding[1]), [0, 0]]
    return tf.pad(x, pattern, "REFLECT")
class ReflectionPadding2D(Layer):
    def __init__(self, padding=(1, 1), **kwargs):
        super(ReflectionPadding2D, self).__init__(**kwargs)
        self.data_format = data_format
        if isinstance(padding, int):
            self.padding = ((padding, padding), (padding, padding))
        elif hasattr(padding, '__len__'):
            # assert len(padding) == 2:
            height_padding = normalize_tuple(padding[0], 2)
            width_padding = normalize_tuple(padding[1], 2)
            self.padding = (height_padding, width_padding)
        self.input_spec = InputSpec(ndim=4)
def compute_output_shape(self, input_shape):
    rows = input_shape[1] + self.padding[0][0] + self.padding[0][1] \
                if input_shape[1] is not None else None
    cols = input_shape[2] + self.padding[1][0] + self.padding[1][1] \
                if input_shape[2] is not None else None
    return (input_shape[0], rows, cols, input_shape[3])
def call(self, inputs):
    return spatial_reflection_2d_padding(inputs, padding=self.padding)
def get_config(self):
    config = {'padding': self.padding,
              'data_format': self.data_format}
    base_config = super(ReflectionPadding2D, self).get_config()
    return dict(list(base_config.items()) + list(config.items()))
```

让我们继续下一部分：

- 现在使用前面的 **res_block** 实现生成器模型。注意，这里使用的图像输入形状被硬编码为 (256,256,3)，你可能想尝试不同的尺寸并观察对输出的影响。
- 如模型架构图所示，以下实现使用了九个（**n_blocks_gen=9**）**res_blocks**。
- 注意，**res_blocks** 使用了 dropout（**use_dropout=True**）以防止过拟合。
- 它使用了 **BatchNormalization** 层，而不是实例归一化（要看到区别，我们必须将网络改为使用实例归一化并观察其影响）。
- 它使用了 **UpSampling2D** 层，而不是 **Conv2DTranspose**（找出区别，留作练习）。

```python
n_blocks_gen = 9
def generator_model():
    inputs = Input(shape=(256, 256, 3))
    x = ReflectionPadding2D((3, 3))(inputs)
    x = Conv2D(filters=ngf, kernel_size=(7, 7), padding='valid')(x)
    x = BatchNormalization()(x)
    x = Activation('relu')(x)
    n_downsampling = 2
    for i in range(n_downsampling):
        mult = 2**i
        x = Conv2D(filters=ngf*mult*2, kernel_size=(3, 3), strides=2, \
                   padding='same')(x)
        x = BatchNormalization()(x)
        x = Activation('relu')(x)
    mult = 2**n_downsampling
    for i in range(n_blocks_gen):
        x = res_block(x, ngf*mult, use_dropout=True)
    for i in range(n_downsampling):
        mult = 2**(n_downsampling - i)
        x = UpSampling2D()(x)
        x = Conv2D(filters=int(ngf * mult / 2), kernel_size=(3, 3), \
                   padding='same')(x)
        x = BatchNormalization()(x)
        x = Activation('relu')(x)
    x = ReflectionPadding2D((3, 3))(x)
    x = Conv2D(filters=output_nc, kernel_size=(7, 7), padding='valid')(x)
    x = Activation('tanh')(x)
    outputs = Add()([x, inputs])
    outputs = Lambda(lambda z: z/2)(outputs)
    model = Model(inputs=inputs, outputs=outputs, name='Generator')
    return model
```

让我们回顾以下几点：

- 一旦生成器架构定义完成，我们就准备好加载生成器中的预训练权重并运行图像去模糊。

- 以下代码片段中的函数 **load_image()** 使用 PIL 库的 **Image.open()** 方法，根据给定路径从磁盘打开并加载图像。
- 函数 **preprocess_image()** 对输入图像的像素进行归一化处理（假设像素值在 [0,255] 范围内）。
- 函数 **deprocess_image()** 执行相反的操作：它将归一化的像素值转换回 [0,255] 范围，并将图像类型改回 8 位无符号整数（**np.uint8**）。
- 函数 **deblur()** 接受几个输入参数，第一个是要锐化的模糊图像，第二个是将用于去模糊的预训练 DeblurGAN 模型。该函数预处理模糊的输入图像，加载生成器模型中的预训练权重，并使用生成器预测生成的（去模糊）图像，对其进行反处理并返回。
- 最后，加载原始输入图像及其模糊版本（实现一个自定义模糊核来模拟输入图像的运动模糊版本，参考本章末尾的问题）。以模糊图像作为输入参数调用 **deblur()** 函数，以获得锐化后的输出。

```python
def load_image(path):
    img = Image.open(path)
    return img

def preprocess_image(img):
    img = img.resize((256,256))
    img = np.array(img)
    img = (img - 127.5) / 127.5
    return img

def deprocess_image(img):
    img = img * 127.5 + 127.5
    return img.astype('uint8')

def deblur(blurred, model_path):
    x_test_lst = [preprocess_image(blurred)]
    batch_size = len(x_test_lst)
    x_test = np.array(x_test_lst)
    g = generator_model()
    g.load_weights(model_path)
    generated_images = g.predict(x=x_test, batch_size=1)
    generated = np.array([deprocess_image(img) for img in generated_images])[0]
    return generated

blurred = load_image('images/parrot_blur.jpg')
deblurred = deblur(blurred, 'models/generator.h5')
```

如果你绘制原始图像、模糊图像和去模糊（使用 DeblurGAN）后的图像，你应该会得到以下输出图：

![](img/17b0637b2571b87cf33e7a49631647a1_156_0.png)

**图 2.11：** 使用 DeblurGAN 对图像进行去模糊

## 图像修复

图像修复是图像恢复和保存的一种形式，该技术通常用于修复有缺失区域的图像。给定一张图像及其内部的一个（损坏的）区域 Ω，图像修复方法的目标是修改 Ω 内部的像素值，使得这个修复后的区域不会与其邻近区域（周围环境）显得格格不入。修复的目标要么是恢复损坏的部分，要么是移除输入图像中不需要的元素。区域 Ω 由用户提供，通常是一个二值掩码（其中白色/黑色像素分别代表图像的损坏/未损坏部分，有时则相反）。在本节中，我们将学习如何应用几种修复技术来恢复输入图像的损坏部分，首先使用 **opencv-python** 库的一些变分方法，然后使用 **scikit-learn** 库的基于机器学习的方法。

## 使用 opencv-python 进行修复

目前有多种数字图像修复算法，但 OpenCV 原生提供了其中几种的实现，即：

- **INPAINT_TELEA**：该算法使用**快速行进法（FMM）**来修复图像中的损坏区域。算法从待修复区域的边界开始，然后逐渐向区域内部推进。它首先填充边界上的所有内容。一个（待修复的）像素被其周围小邻域内所有已知像素的（归一化）加权和所替换（邻域中靠近法线/边界轮廓的像素权重更大）。像素被修复后，算法会使用 FMM（将待修复区域视为水平集）前往下一个最近的待修复像素。
- **INPAINT_NS**：该算法基于流体动力学，称为基于**纳维-斯托克斯**的修复。它是一种基于启发式的算法，有几个约束条件：
  - 保持梯度
  - 在平滑区域继续传播颜色信息

**偏微分方程（PDE）** 用于在约束条件下更新区域内的图像强度。它首先沿着边缘从已知区域传播到未知区域（以保持边缘的连续性）。它沿着**等照度线**（连接相同强度像素的轮廓线）传播图像平滑度信息（由拉普拉斯算子估计），同时匹配待修复区域边界的梯度。

- **INPAINT_SHIFTMAP**：该算法搜索图像块的主导对应关系（变换），并尝试使用这些变换无缝地填充待修复区域。
- **INPAINT_FSR**：该算法使用**频率选择性重建（FSR）**，这是一种高质量的信号外推算法。随后，使用已知样本和已重建的像素作为支持，外推失真块的信号。FSR 的一个基本特征是计算在傅里叶域中进行，从而实现了快速实现。这进一步有两个质量配置文件，需要根据重建速度要求选择其一，它们是：**INPAINT_FSR_FAST** 和 **INPAINT_FSR_BEST**。

在本节中，我们将简单地使用上述描述的 **opencv-python** 实现，来修复通过添加随机图案而失真的图像。我们将使用以下两个指标比较不同算法获得的修复输出质量，即：

- **PSNR：** 原始图像 $f$ 和重建图像 $\hat{f}$ 之间的峰值信噪比表示为：

$PSNR(f, \hat{f}) = 10log_{10} \frac{(MAX(\hat{f}))^2}{MSE(f, \hat{f})}$

这里，$MAX(\hat{f}) = 255$ 适用于 uint8 类型的灰度图像，均方误差定义为：

$MSE(f, \hat{f}) = \frac{\| f - \hat{f} \|_F^2}{s}$

其中，$F$ 表示误差图像矩阵 $(f - \hat{f})$ 的**弗罗贝尼乌斯范数**，$s$ 是图像 $f$ 的大小（$s$ = 像素数量）。PSNR 是绝对误差的 $dB$ 表示。

- **结构相似性指数方法（SSIM）**：在这个基于感知的模型中，图像退化被理解为结构信息的感知变化。SSIM 由 [9] 定义：

$SSIM(f, \hat{f}) = [l(f, \hat{f})]_\alpha \cdot [c(f, \hat{f})]_\beta \cdot [s(f, \hat{f})]_\gamma = \frac{(2\mu_f \mu_{\hat{f}} + M_1)(2cov(f, \hat{f}) + M_2)}{(\mu_f^2 + \mu_{\hat{f}}^2 + M_1)(\sigma_f^2 + \sigma_{\hat{f}}^2 + M_2)}$

这里，$\mu, \sigma$ 和 $COV$ 分别表示图像的均值、标准差和协方差，$M_1 = (E_1 F)^2$ 和 $M_2 = (E_2 F)^2$，其中对于灰度图像，使用值 $E_1 = 0.01, E_2 = 0.003$ 和 $F = 255$。

此外，$l$ 指亮度（明度），$c$ 指对比度（像素强度的范围，最暗和最亮区域强度之间的距离），$s$ 指结构（局部亮度模式），其中 $\alpha, \beta$ 和 $\gamma$ 是正常数。

让我们深入以下 Python 实现步骤：

1. 让我们从导入所需的库开始。同时，注意所使用的 **opencv-python (cv2)** 版本。

```python
import numpy as np
from matplotlib import pyplot as plt
import cv2
print(cv2.__version__)
```

2. 读取输入彩色图像和掩码图像（作为灰度图像，使用标志 **cv2.IMREAD_GRAYSCALE**，其值为 0）。

3. 通过使用常数阈值（例如 128）对掩码图像进行阈值处理，创建待修复区域的二值掩码。

4. 通过在每个颜色通道中遮盖相同区域来创建损坏图像 **image_defect**，如下一个代码块所示：

```python
image_orig = cv2.imread('images/house.jpg')
mask = cv2.imread('images/random_mask.jpg', 0)
thres = 128
mask[mask > thres] = 255
mask[mask <= thres] = 0
image_defect = image_orig.copy()
for layer in range(image_defect.shape[-1]):
    image_defect[np.where(mask)] = 0
```

5. 让我们依次在损坏图像上运行前面的算法，并将恢复的图像存储在一个 Python 字典 **images_rec** 中，以算法名称为索引。

6. 算法 **INPAINT_TELEA** 和 **INPAINT_NS** 可以通过函数 **cv2.inpaint()** 访问，而 **INPAINT_SHIFTMAP** 和 **INPAINT_FSR** 可以通过函数 **cv2.xphoto.inpaint()** 访问。

7. 函数 **cv2.inpaint()** 接受以下参数：
   a. **src**：包含损坏/缺失区域的源图像。
   b. **inpaintMask**：指示待修复像素的二值掩码。
   c. **inpaintRadius**：指定用于修复的像素周围圆形邻域的半径。通常使用值 3，特别是当待修复区域狭窄或细长时，因为较小的半径往往在此类情况下能产生更清晰、更少模糊的结果。

-   d. **标志**：**INPAINT_NS**（基于纳维-斯托克斯方程的方法）或 **INPAINT_TELEA**（基于快速行进的方法）。

8.  函数 **cv2.xphoto.inpaint()** 需要一个额外的参数 **dst** 来存储修复后的输出图像。这些算法期望掩码中黑色像素对应于待修复区域 Ω。这就是为什么我们需要反转掩码，因为原始掩码中白色像素对应于 Ω。

```python
images_rec = {}
for algo_name, algo_id in zip(['TELEA', 'NS'], [cv2.INPAINT_TELEA, cv2.INPAINT_NS]):
    images_rec[algo_name] = cv2.inpaint(image_defect, mask, 3, algo_id)
inverse_mask = (255 - mask)
image_rec = np.zeros_like(image_defect, dtype=np.uint8)
for algo_name, algo_id in zip(['SHIFTMAP', 'FSR_FAST', 'FSR_BEST'], [cv2.xphoto.INPAINT_SHIFTMAP, cv2.xphoto.INPAINT_FSR_FAST, cv2.xphoto.INPAINT_FSR_BEST]):
    cv2.xphoto.inpaint(src=image_defect, mask=inverse_mask, dst=image_rec, algorithmType=algo_id)
    images_rec[algo_name] = image_rec.copy()
```

9.  使用 **skimage.metrics** 库中的 **peak_signal_noise_ratio()** 和 **structural_similarity()** 函数，计算原始图像与不同算法恢复图像之间的 PSNR 和 SSIM。

10. 此外，你可以计算不同算法生成修复输出所花费的时间（例如，使用 **time** 模块）。

11. 通过运行一个算法来显示输出的修复图像，并使用以下代码片段中的 **show_recovered_image()** 函数，绘制由 PSNR 和 SSIM 值报告的修复质量。

12. 在使用 **matplotlib** 显示图像之前，请务必将图像颜色空间从 **BGR** 转换为 **RGB**（使用 **cv2.cvtColor()** 函数并传入 **cv2.COLOR_BGR2RGB** 参数），因为图像是通过 **cv2.imread()** 读取的，该函数默认以 **BGR** 颜色空间读取图像。

```python
from skimage.metrics import peak_signal_noise_ratio as psnr, structural_similarity as ssim
def show_recovered_image(im_orig, im_rec, algo_name):
    plt.imshow(im_rec), plt.axis('off')
    plt.title('{} \n PSNR: {:.02f}, SSIM: {:.02f}'.format(algo_name, psnr(im_orig, im_rec), ssim(im_orig, im_rec, data_range=im_rec.max()-im_rec.min(), multichannel=True)), size=20)
```

让我们绘制原始输入图像、二值掩码、退化图像以及通过运行不同修复算法获得的所有恢复图像（使用之前定义的 **show_recovered_image()** 函数）。你应该会得到一个如 *图 2.12* 所示的图形。请注意，修复算法 **FSR_FAST** 在 **PSNR** 和 **SSIM** 指标方面产生了最佳质量的输出：

![](img/17b0637b2571b87cf33e7a49631647a1_162_0.png)

*图 2.12：* 使用 opencv-python 进行图像修复

## 使用 scikit-learn k-NN 回归模型进行修复

在本节中，我们将把图像修复问题表述为一个监督机器学习回归问题。更具体地说，我们将尝试学习一个近似函数 $\hat{f}$ 来表示图像函数 $f: x, y \rightarrow R$，方法是：

-   训练一个监督机器学习模型 $M_{\theta}$，通过最小化损失函数 $L\left(f(x,y), \hat{f}(x,y)\right)$ 来学习函数 $\hat{f}$（通过更新其参数 $\theta$），其中 $(x,y) \in \Omega^{-}$，即对于图像未损坏的区域（$\Omega^{-}$）。例如，对于像线性回归这样的模型，我们可以使用**平方误差和（SSE）**，也称为 $L_2$ 损失函数，定义为 $\| f - \hat{f} \|_2^2$，或者等效地使用除以图像大小得到的 MSE。
-   使用我们刚刚训练的模型 $M_{\theta}$（以及我们刚刚学习的函数 $\hat{f}$），来预测待修复区域 $\Omega$（即图像像素损坏的区域）中所有像素 $(x,y) \in \Omega$ 的像素值 $\hat{f}(x,y)$。

在这里，我们将使用 **k-近邻（kNN）** 回归模型（来自 **scikit-learn** 库的 **neighbors** 模块的 **KNeighborsRegressor**）来学习函数 $\hat{f}$。我们也可以使用任何其他回归模型（例如，尝试使用 MSE 损失函数的普通最小二乘线性回归，以及集成模型随机森林回归，并比较结果）。

首先，让我们按照以下步骤创建一个掩码图像，遮盖需要修复的损坏像素：

-   首先，使用以下代码片段将原始输入和掩码图像读取为 **np.uint8** 数组。
-   注意，这里我们假设输入是灰度图像，因此使用 **cv2.imread** 以模式标志 0（即 **cv2.IMREAD_GRAYSCALE**）读取输入和掩码图像。我们可以通过为每个颜色通道学习一个模型来扩展实现，以修复 RGB 彩色输入图像（参见练习题）。
-   对掩码图像进行阈值处理（例如，使用常数阈值 0.5）以获得二值掩码（这里，修复区域 $\Omega$ 由掩码中的白色像素定义），并将其转换为 **布尔** 数组。假设掩码中的白色像素定义了损坏区域，现在让我们通过关闭相应的像素来创建退化图像（**image_defect**）：

```python
image_orig = cv2.imread('images/lena.jpg', 0)
mask = cv2.imread('images/mask.jpg', 0)
mask = mask / mask.max()
thres = 0.5
mask[mask > thres] = 1
mask[mask <= thres] = 0
mask = mask.astype('bool')
image_defect = image_orig.copy()
for layer in range(image_defect.shape[-1]):
    image_defect[mask] = 0
```

接下来，使用 **scikit-learn** 实例化一个 kNN 回归模型，在已知像素上进行拟合，并预测未知（损坏）的像素，遵循以下步骤：

1.  首先，我们需要预处理图像，使其适合 kNN 回归模型使用（需要分离特征变量和目标变量）。唯一的特征变量（我们将在此用于预测目标像素值）是像素的 $(x, y)$ 坐标。因此，让我们生成图像网格中像素可能具有的所有可能坐标。这正是 **np.meshgrid()** 函数所做的，如下一个代码片段所示。提取网格中所有像素的像素值，注意 $x, y$ 坐标被交换了，你能说出原因吗？
2.  接下来，让我们将图像分为两部分，即训练集和测试集。训练集（**x_train**, **y_train**, **d_train**）将对应于图像中未损坏的区域 $\Omega$（模型将从这里学习像素值与坐标之间的关联）。相反，测试集（**x_test**, **y_test**, **d_test**）将对应于损坏的区域（训练好的模型将在这些坐标上预测像素值）。这就是布尔 **掩码** 将派上用场的地方。分别使用反转的掩码和掩码来获取训练集和测试集。
3.  实例化一个 **KNeighborsRegressor** 类（使用默认参数）并在训练集上训练模型（使用 **fit()** 方法）。
4.  kNN 回归模型使用来自训练集 kNN 像素的 *目标* 变量值的局部插值，来预测测试数据点的目标变量值。
5.  用于预测的邻居数 *k*（**KNeighborsRegressor** 类构造函数中的 **n_neighbors** 参数）默认为 5。尝试更改此超参数（例如，改为 3, 7, 9）并观察对修复结果的（**过拟合** / **欠拟合**）影响。
6.  最后，预测对应于测试集的损坏像素（使用 **predict()** 方法）。再次使用二值 **掩码** 数组创建一个包含已知像素和预测像素的输出图像（**image_out**），这就是最终的修复图像：

```python
from sklearn.neighbors import KNeighborsRegressor
x, y = np.meshgrid(range(image_orig.shape[1]), range(image_orig.shape[0]))
d = image_orig[y, x]
x_train, y_train, d_train = x[~mask], y[~mask], d[~mask]
x_test, y_test, d_test = x[mask], y[mask], d[mask]
image_out = np.zeros_like(image_orig)
d_pred = np.zeros_like(d_test)
model = KNeighborsRegressor()
model.fit(np.vstack((x_train, y_train)).T, d_train)
d_pred = model.predict(np.vstack((x_test, y_test)).T)
image_out[~mask] = image_orig[~mask]
```

现在，将原始图像、损坏图像和修复（恢复）图像并排绘制。你应该得到如下图所示的图表。请注意，该算法能够成功修复损坏的图像。

![](img/17b0637b2571b87cf33e7a49631647a1_166_0.png)

## 使用 opencv-python 进行各向异性扩散图像去噪

在本节中，我们将学习如何使用各向异性（热）扩散方程来对图像进行去噪，同时利用 **opencv-python** 库中的一个扩展图像处理函数来保留边缘。各向同性扩散等同于应用高斯滤波器，正如我们已经看到的，它会使图像模糊而不保留图像中的边缘。它指的是一个均匀的扩散过程，平滑处理在所有方向上均匀应用。这种方法对图像的所有区域一视同仁，通常会导致边缘和平坦区域都被均匀地模糊化。

另一方面，**各向异性扩散**是方向依赖的，允许选择性平滑。它通过减少跨边缘的扩散（或平滑），同时允许在平坦区域内进行扩散，从而保留边缘细节。这种方法有助于增强图像中的重要特征（如边缘），同时减少噪声。各向异性扩散的特点如下：

- 它可用于平滑（去噪）图像，同时保持边缘基本不变（甚至被锐化）。
- 它是**各向异性的**，因为扩散在不同的邻近方向上以不同的速率发生（取决于是否存在边缘）。这是通过*图 2.14*所示的**偏微分方程（PDE）**实现的，其中**电导率**项使用了一个边缘停止函数（核）$g(.)$来阻止沿输入图像中尖锐边缘的扩散。
- 各向异性扩散过程是一个迭代过程，根据**Perona-Malik** *方程 1* 或 *方程 2* [6, 7]，分别使用高斯核或反平方核函数 $g(.)$ 作为电导率函数（$c$），如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_167_0.png)

**图 2.14：** *各向异性扩散方程*
**来源：** http://image.diku.dk/imagecanon/material/PeronaMalik1990.pdf

让我们通过导入所需的库、模块和函数来开始实现，使用以下代码片段：

```python
import numpy as np
import matplotlib.pylab as plt
import cv2
print(cv2.__version__)
from skimage.io import imread
from skimage.util import random_noise
# 4.5.5
```

按照以下步骤使用 **opencv-python** 进行实现：

1.  首先，从磁盘读取输入的 RGB 彩色图像，并使用 **scikit-image** 库的 **util.random_noise()** 函数向其添加随机高斯噪声（方差为 0.05），以获得有噪声的退化图像。
2.  使用 **cv2.GaussianBlur()** 函数对图像应用**高斯模糊**（也可以看作是**各向同性扩散**）以去除噪声，该函数的前两个输入参数分别是输入的有噪声图像和一个表示模糊核大小（11×11）的元组。将函数的第三个参数设置为 0（**OpenCV** 会根据核大小自动计算高斯模糊的方差）。
3.  现在，让我们将去噪输出与使用函数 **cv2.ximgproc.anisotropicDiffusion()** 执行各向异性扩散得到的结果进行比较。
4.  函数 **cv2.ximgproc.anisotropicDiffusion()** 将 Perona-Malik 各向异性扩散应用于有噪声的输入图像。该函数接受以下参数：
    a. **src**：3 通道输入（在我们的例子中，它将是 RGB 彩色有噪声图像 **noisy**）。
    b. **alpha**：每次迭代的时间增量（通常取值在 [0,1] 之间）。
    c. **K**：对图像中边缘的敏感度。
    d. **niters**：运行的迭代次数。
5.  使用 **alpha=0.05** 和 **K=30**，分别进行 5 次和 10 次迭代（以观察在连续迭代中收敛是如何发生的）。尝试不同的参数值，绘制输出的去噪图像，并观察其对去噪输出图像质量（在保留边缘、模糊程度、PSNR、SSIM 方面）的影响，如下所示：

```python
im = imread('images/building.jpeg')
noisy = (255*random_noise(im, var=0.05)).astype(np.uint8)
plt.figure(figsize=(12,13))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.gray()
plt.subplot(221), plt.imshow(noisy), plt.axis('off')
plt.title('Noisy Image', size=20)
output_blur = cv2.GaussianBlur(noisy, (11,11), 0)
plt.subplot(222)
show_recovered_image(im, output_blur, \
                    'gaussian blur: kernel=(11,11)')
niters = [5, 10]
for i in range(2):
    plt.subplot(2,2,i+3)
    output_aniso = cv2.ximgproc.anisotropicDiffusion(noisy, \
                    alpha=0.05, K=30, niters=niters[i])
    show_recovered_image(im, output_aniso, \
                    'anisotropic diffusion: #iter=' + str(niters[i]))
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图表：

![](img/17b0637b2571b87cf33e7a49631647a1_170_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_170_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_170_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_170_3.png)

**图 2.15：** *使用 opencv-python 进行各向异性扩散图像去噪*

从上图可以看出，使用各向异性扩散去噪的图像能更好地保留边缘。

## 使用各向异性扩散生成素描

各向异性扩散可以通过从原始图像中减去扩散后的图像来生成素描（通过不同的迭代次数和变化的参数值，我们可以得到不同尺度空间下的边缘）。以下代码提供了一个简单的实现。让我们逐步理解这个实现：

1.  这次我们将使用来自 **medpy** 库的各向异性扩散实现 **medpy.filter.smoothing.anisotropic_diffusion()**（如果尚未安装，请先安装该库）。
2.  注意，使用的输入图像是一个 4 通道的 **.png** 图像（带有一个额外的透明度通道）。因此，我们需要先使用 **scikit-image** 的 **color** 模块中的 **rgba2rgb()** 函数将其转换为 3 通道图像，然后再将其转换为灰度图像（这是函数 **anisotropic_diffusion()** 的预期输入）。
3.  函数 **edges_with_anisotropic_diffusion()** 通过计算原始图像与扩散图像之间的差异来得到边缘。
4.  函数 **sketch()** 使边缘更加突出（通过将边缘图像与原始图像进行逐元素相乘）以生成输出的素描图。

参考以下 Python 代码片段：

```python
import warnings
warnings.filterwarnings('ignore')
# ! pip install medpy
from medpy.filter.smoothing import anisotropic_diffusion
from skimage.io import imread
from skimage.color import rgb2gray, rgba2rgb
from skimage.filters import gaussian
def sketch(img, edges):
    output = np.multiply(img, edges)
    output[output > 1] = 1
    output[edges == 1] = 1
    return output
def edges_with_anisotropic_diffusion(img, niter=100, \
                                    kappa=50, gamma=0.2):
    img = gaussian(img, sigma=0.5)
    output = img - anisotropic_diffusion(img, niter=niter,\
        kappa=kappa, gamma=gamma, voxelspacing=None, option=1)
    output[output > 0] = 1
    output[output < 0] = 0
    return output
im = rgb2gray(rgba2rgb(imread('images/umbc.png')))
output_aniso = sketch(im, edges_with_anisotropic_diffusion(im))
```

将输入和输出图像并排绘制，你应该会得到如下图所示的图表：

![](img/17b0637b2571b87cf33e7a49631647a1_172_0.png)

**图 2.16：** *使用各向异性扩散生成素描*

## 使用 keras 进行简单的深度图像绘制

在本节中，我们将使用与监督学习图像修复中相同的思想，但这次使用 **keras** 深度神经网络。我们将把整个图像的 RGB 值重建为仅关于像素坐标的函数，$f: R^2 \rightarrow R^3$，并使用一个函数 $\hat{f}$ 来近似这个向量值函数 $f([x\ y]) = [R\ G\ B]$，该函数将通过深度神经网络从图像数据中学习得到，使用平方损失函数，即 $\| f - \hat{f} \|_2^2$。重建将通过该模型的预测来完成，我们将这个过程称为图像的**绘制**，因为它将再现图像的平滑近似，正如我们将看到的那样。

让我们从导入所需的库和模块开始：

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
from tensorflow.keras import backend as K
from keras.utils.vis_utils import plot_model
from PIL import Image
import numpy as np
import matplotlib.pylab as plt
```

现在，让我们逐步了解以下实现过程：

1.  以下代码片段中的函数 **get_data()** 提取特征变量 $x \in R^2$（像素坐标）和目标变量 $y \in R^3$（RGB 像素值），为训练准备数据。
2.  该函数接受一个 **PIL** 图像作为输入，可以使用 **Image.getdata()** 方法提取图像数据，如以下代码片段所示。
3.  提取 **r, g, b** 值。

```python
def get_data(img):
    width, height = img.size
    pixels = img.getdata()
    x_data, y_data = [],[]
    for y in range(height):
        for x in range(width):
            idx = x + y * width
            r, g, b = pixels[idx]
            x_data.append([x / width, y / height])
            y_data.append([r, g, b])
    x_data = np.array(x_data)
    y_data = np.array(y_data)
    return x_data, y_data
im = Image.open("images/me.jpg")
x, y = get_data(im)
```

4.  以下代码片段中的函数 **create_model()** 使用 **keras** Sequential API 定义深度神经网络模型。
5.  该网络由几个全连接（**Dense**）层组成，带有非线性 **Relu** 激活函数。
6.  模型的输入维度（**input_shape**）为 2（即像素的 $x, y$ 坐标）。
7.  模型的输出维度为 3（**Dense(3)**）（即 $R, G, B$ 像素值）。
8.  使用的损失函数是 MSE（**mean_squared_error**），优化器为 **Adam**，这通过 **model.compile()** 方法定义。
9.  函数 **generate_image()** 接受训练好的模型作为输入参数，并重建相同尺寸（给定 **width** 和 **height**）和像素坐标 x 的图像（通过模型预测像素值）。这个嵌套的 **for** 循环使用模型预测的 RGB 值逐像素填充输出图像，从模型的输出重建全彩图像。
    - **idx = x + y * width** 将二维坐标 (x, y) 转换为扁平索引 **idx**，假设 **y_pred** 是像素 RGB 值的扁平列表/数组。
    - **r, g, b = y_pred[idx]** 检索位置 (x, y) 处像素的预测 RGB 值。

现在，请参考以下代码片段：

```python
def create_model():
    model = Sequential()
    model.add(Dense(2, activation='relu', input_shape=(2,)))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(20, activation='relu'))
    model.add(Dense(3))
    model.compile(loss='mean_squared_error', optimizer='adam')
    return model
def generate_image(model, x, width, height):
    img = Image.new("RGB", [width, height])
    pixels = img.load()
    y_pred = model.predict(x)
    for y in range(height):
        for x in range(width):
            idx = x + y * width
            r, g, b = y_pred[idx]
            pixels[x, y] = (int(r), int(g), int(b))
    return img
```

10. 创建模型，并使用 **keras.utils.vis_utils** 模块中的 **plot_model()** 函数绘制模型架构，如下图所示：

```python
m = create_model()
plot_model(m, to_file='images/model_arch.png', show_shapes=True,
           show_layer_names=True)
```

参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_175_0.png)

11. 在创建的数据集上训练模型（使用 **fit()** 方法），训练 10 个 **epochs**，**batch_size** 为 5。
12. 使用模型预测给定坐标的像素 RGB 值。它返回重建（绘制）的图像。
13. 绘制原始输入图像和重建的输出图像，如下所示：

```python
m.fit(x, y, batch_size=5, epochs=10, verbose=1,
      validation_data=(x, y))
out = generate_image(m, x, im.width, im.height)
plt.figure(figsize=(10,10))
plt.subplot(121), plt.imshow(im), plt.axis('off')
plt.title('Original', size=20)
plt.subplot(122), plt.imshow(out), plt.axis('off')
plt.title('Neural Net Painted', size=20)
plt.show()
# Epoch 1/10
# 61440/61440 [==============================] - 125s 2ms/step - loss: 1449.2676 - val_loss: 1249.4037
# Epoch 2/10
# 61440/61440 [==============================] - 120s 2ms/step - loss: 1041.2477 - val_loss: 647.8983
# Epoch 3/10
# 61440/61440 [==============================] - 134s 2ms/step - loss: 539.8658 - val_loss: 321.4036
# Epoch 4/10
# 61440/61440 [==============================] - 145s 2ms/step - loss: 361.0727 - val_loss: 332.0901
# Epoch 5/10
# 61440/61440 [==============================] - 120s 2ms/step - loss: 319.6828 - val_loss: 258.9804
# Epoch 6/10
# 61440/61440 [==============================] - 121s 2ms/step - loss: 299.9219 - val_loss: 260.5214
# Epoch 7/10
# 61440/61440 [==============================] - 140s 2ms/step - loss: 287.6617 - val_loss: 237.3738
# Epoch 8/10
# 61440/61440 [==============================] - 129s 2ms/step - loss: 275.5465 - val_loss: 272.4277
# Epoch 9/10
# 61440/61440 [==============================] - 142s 2ms/step - loss: 269.4614 - val_loss: 253.6740
# Epoch 10/10
# 61440/61440 [==============================] - 129s 2ms/step - loss: 258.9236 - val_loss: 259.6959
```

如果你运行前面的代码片段，你应该会得到类似下图的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_176_0.png)

## 使用 DCGAN 进行语义图像修复

**DCGAN** 在实现普通 GAN 时引入了某些架构约束，并通过更强的表示学习获得了更好的结果。它消除了全连接层（以及损害收敛速度的**全局平均池化**），将其转变为**全卷积**网络，用**步幅卷积**替代了确定性的空间池化函数（如最大池化），允许判别器和生成器分别学习自己的空间下采样和空间上采样。

以下是稳定 **DCGAN** 的架构指南 [4]：

-   在判别器和生成器中分别使用**步幅卷积**和**分数步幅卷积**代替池化层。
-   在生成器和判别器中使用**批归一化**（生成器输出层和判别器输入层除外）。
-   对于更深的架构，去掉全连接隐藏层。
-   对于生成器中的所有层，使用 **ReLU** 激活函数（输出层除外，使用 **Tanh** 激活函数）。
-   对于判别器中的所有层，使用 **LeakyReLU** 激活函数。

下图展示了 DCGAN 生成器架构：

![](img/17b0637b2571b87cf33e7a49631647a1_177_0.png)

**图 2.19：** *DCGAN 生成器架构*
**来源：** [https://arxiv.org/pdf/1511.06434.pdf](https://arxiv.org/pdf/1511.06434.pdf)

在本节中，我们将学习如何使用 DCGAN 在给定部分损坏图像的情况下进行图像补全。让我们了解如何使用 DCGAN 实现语义图像修复：

-   语义图像修复是一项具有挑战性的任务，需要根据可用的视觉数据填充大面积的缺失区域。
-   与传统修复（依赖于边缘或纹理等低级特征）不同，**语义修复**利用对**物体**和**场景**的**高级理解**来合理地重建缺失内容。例如：
    -   如果面部的一部分缺失，语义修复模型可以利用面部通常外观的先验知识来推断并生成眼睛、鼻子或嘴巴。
    -   它不仅仅是填充相似的颜色或纹理——它根据学习到的上下文填充正确的物体部分。
-   给定一个训练好的生成模型，使用**上下文**和**先验损失**在潜在图像流形中搜索损坏图像的最接近编码。然后将该编码传递给生成模型以推断缺失内容。
-   无论缺失内容的结构如何，推断都是可能的。
-   采用向输入数据的反向传播来找到接近提供的损坏图像的编码。
-   为了填充图像中的大面积缺失区域，我们的图像修复方法利用了**生成器** $G$ 和**判别器** $D$，两者都使用未损坏的数据进行训练。在约束到流形的同时，恢复最接近损坏图像的编码 $\hat{z}$，如下图所示。获得 $\hat{z}$ 后，可以使用训练好的生成器生成缺失内容 [5]。

参考下图：

## 图像修复的优化问题

- 寻找 $\hat{z}$ 的过程可以被表述为一个**优化问题**。令 $y$ 为损坏的图像，$M$ 为与图像大小相同的二值掩码，用于指示缺失部分。最接近的编码 $\hat{z}$ 定义为：

$$\hat{z} = \arg \min_{z} \{\underbrace{\mathcal{L}_c(z|y, M)}_{\text{上下文损失}} + \underbrace{\mathcal{L}_p(z)}_{\text{先验损失}}\}$$

- **上下文损失**约束了给定输入损坏图像 $y$ 和孔洞掩码 $M$ 时生成的图像 $z$，而**先验损失**则惩罚**不真实**的图像。
- **加权上下文损失：** 为了填充大的缺失区域，我们需要利用剩余的可用数据。上下文损失旨在捕获此类信息。上下文损失的一个便捷选择是生成样本 $G(z)$ 与输入图像 $y$ 未损坏部分之间的 $l_2$ 范数，但这种损失对每个像素一视同仁，这并不理想。
- 上下文损失的定义基于这样一个假设：一个未损坏像素的重要性与其周围损坏像素的数量正相关。一个远离任何孔洞的像素在修复过程中作用甚微。这一直觉通过重要性加权项 $W$ 来捕获，其定义如下：

![](img/17b0637b2571b87cf33e7a49631647a1_180_0.png)

- 生成 $G(\hat{z})$ 后，可以通过叠加输入中的未损坏像素来获得修复结果。然而，预测的像素可能无法完全保持与周围像素相同的强度，这可以通过**泊松融合**来校正（通过保持 $G(\hat{z})$ 的梯度以保留图像细节，同时调整颜色以匹配输入图像 $\mathcal{Y}$ 中的颜色）。最终的解决方案，即恢复的图像 $\hat{\mathbf{x}}$，可以通过以下方式获得：

![](img/17b0637b2571b87cf33e7a49631647a1_180_1.png)

在本节中，我们将使用一个预训练的 **DCGAN** 模型，该模型使用 **tensorflow** (v1) 在名人面部（**celebA** 数据集）上训练。让我们深入探讨 Python 实现，请遵循以下步骤：

1. 让我们从导入所需的库开始，使用以下代码片段：

```python
import tensorflow.compat.v1 as tf
import numpy as np
import matplotlib.pylab as plt
from glob import glob
from skimage.io import imread
from scipy.signal import convolve2d
```

2. 读取输入的人脸图像并转换为 **uint8** 类型。

3. 使用函数 **gen_mask()** 在图像中心生成方形掩码。默认输入图像大小为 64×64，**scale** 为 0.25，它决定了掩码的大小。

4. 使用创建的掩码，通过逻辑与（&）操作从图像中移除中心方形部分来损坏输入图像，如下所示：

```python
def gen_mask(img_sz = 64, scale = 0.25):
    image_shape = [img_sz, img_sz]
    mask = np.ones(image_shape)
    #assert(scale <= 0.5)
    mask = np.ones(image_shape)
    l = int(img_sz*scale)
    u = int(img_sz*(1.0-scale))
    mask[l:u, l:u] = 0.0
    return mask

imgfilenames = sorted(glob('images/faces' + '/*.png'))
images = np.array([imread(f, pilmode='RGB').astype('float') \
                   for f in imgfilenames]).astype(np.uint8)
masked_images = images.copy()
mask = gen_mask()
mask = (255*mask).astype(np.uint8)
for i in range(len(images)):
    masked_images[i,...] = masked_images[i,...] & \
                          np.expand_dims(mask,2)
masked_images = masked_images.astype(np.float64)
mask = (mask / 255).astype(np.float64)
```

5. 使用函数 **loadpb()** 从 ProtoBuf 文件加载预训练的**图**。它接受几个参数：**filename**（ProtoBuf 图定义的路径）和 **model_name**（分配给加载的图节点名称的前缀）。该函数返回 **graph** 和 **graph_def**，符合 TensorFlow 的定义。

6. 使用函数 **tf.get_tensor_by_name()** 访问 **graph** 对象中对应于输入、输出和损失的张量，如下所示：

```python
def loadpb(filename, model_name='dcgan'):
    with tf.io.gfile.GFile(filename, 'rb') as f:
        graph_def = tf.GraphDef()
        graph_def.ParseFromString(f.read())
    with tf.Graph().as_default() as graph:
        tf.import_graph_def(graph_def,
                            input_map=None,
                            return_elements=None,
                            op_dict=None,
                            producer_op_list=None,
                            name=model_name)
    return graph, graph_def

model_name = 'dcgan'
gen_input, gen_output, gen_loss = 'z:0', 'Tanh:0', 'Mean_2:0'
graph, graph_def = loadpb('models/dcgan-100.pb', model_name)
gi = graph.get_tensor_by_name(model_name+'/' + gen_input)
go = graph.get_tensor_by_name(model_name+'/' + gen_output)
gl = graph.get_tensor_by_name(model_name+'/' + gen_loss)
image_shape = go.shape[1:].as_list()
```

7. 函数 **create_weighted_mask()** 计算重要性加权掩码，如定义所示。

8. 函数 **create_3_channel_mask()** 通过重复单通道创建 3 通道掩码，函数 **binarize_mask** 根据非二值掩码计算二值掩码。

9. 函数 **build_restore_graph()** 为掩码和图像创建占位符，并构建上下文/感知损失和梯度的计算图。请注意，由于 **tensorflow v1** 中未启用*即时执行*，执行只会在创建 **session** 时发生。

10. 函数 **preprocess()** 在将图像和掩码传递给模型之前，将其转换为适当的格式。

11. 函数 **postprocess()** 在执行发生后从输出**张量**中提取修复后的图像，如下所示：

```python
def create_weighted_mask(mask, nsize=7):
    ker = np.ones((nsize,nsize), dtype=np.float32)
    ker = ker/np.sum(ker)
    wmask = mask * convolve2d(1-mask, ker, mode='same', \
                             boundary='symm')
    return wmask

def binarize_mask(mask, dtype=np.float32):
    assert(np.dtype(dtype) == np.float32 or \
           np.dtype(dtype) == np.uint8)
    bmask = np.array(mask, dtype=np.float32)
    bmask[bmask>0] = 1.0
    bmask[bmask<=0] = 0
    if dtype == np.uint8:
        bmask = np.array(bmask*255, dtype=np.uint8)
    return bmask

def create_3_channel_mask(mask):
    return np.repeat(mask[:,:,np.newaxis], 3, axis=2)

def build_restore_graph(graph):
    image_shape = go.shape[1:].as_list()
    with graph.as_default():
        masks = tf.placeholder(tf.float32, [None] + image_shape, \
                              name='mask')
        images = tf.placeholder(tf.float32, [None] + image_shape, \
                               name='images')
        x = tf.abs(tf.multiply(masks, go) - tf.multiply(masks, images))
        context_loss = tf.reduce_sum(tf.reshape(x, \
                                    (tf.shape(x)[0], -1)), 1)
        perceptual_loss = gl
        inpaint_loss = context_loss + l*perceptual_loss
        inpaint_grad = tf.gradients(inpaint_loss, gi)
    return inpaint_loss, inpaint_grad, masks, images

def preprocess(images, imask, useWeightedMask=True, \
              batch_size=64, nsize=15):
    images = images / 127.5-1
    mask = create_3_channel_mask(create_weighted_mask(imask, nsize))
    bin_mask = create_3_channel_mask(binarize_mask(imask, \
                                    dtype='uint8'))
    masks_data = np.repeat(mask[np.newaxis, :, :, :], \
                           batch_size, axis=0)
    num_images = images.shape[0]
    images_data = np.repeat(images[np.newaxis, 0, :, :, :], \
                            batch_size, axis=0)
    ncpy = min(num_images, batch_size)
    images_data[:ncpy, :, :, :] = images[:ncpy, :, :, :].copy()
    return masks_data, images_data

def postprocess(g_out, images_data, masks_data):
    images_out = (np.array(g_out) + 1.0) / 2.0
    images_in = (np.array(images_data) + 1.0) / 2.0
    images_out = np.multiply(images_out, 1-masks_data) + \
                np.multiply(images_in, masks_data)
    return images_out
```

12. 函数 **backprop_to_input()** 是执行实际执行（**sess.run()**）的关键函数，其参数为会话 **sess**。

13. 该函数接受 **tensorflow** 占位符（**images**, **masks**）以及损坏输入图像和掩码的数据（**images_data**, **masks_data**）。

14. 输入的损坏图像和掩码需要传递给占位符的 **feed_dict**。

15. 该函数接受总共 **batch_size**（初始化为 64）个随机输入噪声向量 **z**，每个维度为 **z_dim**（100）。它通过潜在流形迭代执行反向传播（默认运行 **niter** = 200 次），并返回重建的输出图像 **imout**。

16. 函数 **restore_image()** 结合了所有已定义的函数：它首先预处理输入图像/掩码批次，然后构建用于计算的 **tf 图**，接着执行反向传播以获得输出批次，最后对输出进行后处理以将其转换为修复后的图像批次，如 *图 2.21* 所示：

```python
def backprop_to_input(sess, inpaint_loss, inpaint_grad,
                     masks, images, masks_data, images_data, z,
                     niter=200, verbose=True):
    momentum, lr = 0.9, 0.01
    v = 0
    for i in range(niter):
        out_vars = [inpaint_loss, inpaint_grad, go]
        in_dict = {masks: masks_data, gi: z, images: images_data}
        loss, grad, imout = sess.run(out_vars, feed_dict=in_dict)
```

v_prev = np.copy(v)
v = momentum*v - lr*grad[0]
z += (-momentum * v_prev + (1 + momentum) * v)
z = np.clip(z, -1, 1)
if verbose:
    if i % 10 == 0:
        print('Iteration {}: {}'.format(i, np.mean(loss)))
return imout

def restore_image(images, masks, graph, sess):
    masks_data, images_data = preprocess(images, masks)
    inpaint_loss, inpaint_grad, masks, images = \
        build_restore_graph(graph)
    imout = backprop_to_input(sess, inpaint_loss, inpaint_grad, \
        masks, images, masks_data, images_data, z)
    return postprocess(imout, images_data, masks_data), \
        images_data, imout

batch_size, z_dim = 64, 100
z = np.random.randn(batch_size, z_dim)
sess = tf.Session(graph=graph)
inpout, images_data, imout = restore_image(masked_images, \
    mask, graph, sess)

# 迭代 0: 221.28106689453125
# 迭代 10: 137.1205291748047
# 迭代 20: 120.86093139648438
# 迭代 30: 120.55803680419922
# 迭代 40: 118.15397644042969
# 迭代 50: 111.87590026855469
# 迭代 60: 111.30235290527344
# 迭代 70: 109.60200500488281
# 迭代 80: 112.72096252441406
# 迭代 90: 108.38629150390625
# 迭代 100: 106.88809204101562
# 迭代 110: 106.95480346679688
# 迭代 120: 106.71363830566406
# 迭代 130: 105.97818756103516
# 迭代 140: 103.75382995605469
# 迭代 150: 101.30975341796875
# 迭代 160: 104.94699096679688
# 迭代 170: 101.54997253417969
# 迭代 180: 107.21031951904297
# 迭代 190: 103.7147445678711

从前面的输出可以看出，损失值随着迭代次数的增加呈现下降趋势，这意味着我们很可能会为损坏的图像找到更好的重建结果。绘制原始图像、带掩码（损坏）的输入图像以及使用DCGAN修复后的输出图像。你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_186_0.png)

**图 2.21：** *使用DCGAN进行图像修复*

## 结论

在本章中，我们学习了一些更高级的图像修复、去噪、去模糊和图像修复技术。虽然我们学习了如何使用一些变分方法实现（例如，扩散）和机器学习模型（kNN）进行图像修复，但我们学习实现的大多数方法都是基于非常近期的深度学习模型，例如不同类型的自编码器（稀疏、变分）和GAN（DCGAN、CGAN）。到现在为止，你应该能够使用深度学习预训练模型解决图像修复问题，并且能够使用**pytorch**和**tensorflow/keras**库从头开始编写**python**代码来训练模型。在下一章中，我们将开始讨论图像处理中一个全新且非常重要的话题，即图像分割。

> **注意：** 在本章中，我们在几个上下文中使用了“参数”这个术语：
> * 第一个是在编程上下文中：Python函数的参数（arguments）。
> * 第二个是在AI/ML上下文中：机器学习模型的可学习参数（例如，权重和偏置）。

## 关键术语

修复，各向异性扩散，DeblurGAN，DCGAN，条件GAN，堆叠自编码器，稀疏自编码器，kNN回归，纳维-斯托克斯方程，快速行进法

## 问题

1.  一个非常简单的模糊函数：实现一个python函数`get_custom_blurkernel()`来模拟自定义的运动模糊核。实现另一个函数`gen_blurred_image()`，该函数接受一个输入图像文件路径、一个输出图像文件路径以及你的自定义模糊函数，读取输入图像文件，应用模糊核（通过调用作为参数传递的模糊函数）到输入图像，并将输出保存到输出图像文件。绘制输入图像、生成的核以及模糊后的输出图像。
    a. 例如，如果你想用三次样条生成模糊核（例如，**DeblurGAN**的模糊输入图像就是用它创建的），你只需要用返回所需核的函数`get_custom_blurkernel()`来调用函数`gen_blurred_image()`：

    ```
    gen_blurred_image(path_to_input_img, path_to_save_blurred_img, \
                      get_custom_blurkernel)
    ```

    输出将如下图所示：

    ![](img/17b0637b2571b87cf33e7a49631647a1_188_0.png)

    b. 现在，实现论文 https://arxiv.org/pdf/1711.07064.pdf 中的运动模糊核生成算法。用你实现的函数对图像进行模糊处理，并应用**DeblurGAN**来获得图像的锐化版本。

2.  在本章中，我们使用了可用的预训练权重**GCANet**和**DeblurGAN**深度学习模型。现在让我们在自定义标注图像（你需要训练数据集中每张图像的有雾/模糊版本和清晰版本）上训练模型，分别用于去雾和去模糊。请注意，你可以训练一个深度神经网络模型：
    a. 部分训练（使用**迁移学习**），只训练最后几层的权重（当你有较少数量的标注训练图像时，这通常是首选）。
    b. 完全训练（从头开始），当你有大量标注图像时。

    无论如何，或者训练一个非常深的深度学习模型，你都需要一个**GPU**来进行更快的训练（使用**Google Colab**）。

3.  使用opencv-python的**bm3d**实现（`cv2.xphoto.bm3dDenoising()`）进行去噪（注意该算法有专利，你需要使用适当的标志编译OpenCV）。你应该会得到如下图所示的结果：

    ![](img/17b0637b2571b87cf33e7a49631647a1_189_0.png)

    **图 2.23：** *使用不同滤波算法进行图像去噪*

4.  使用**kNN回归器**对给定的二值掩码修复以下RGB彩色图像。你应该会得到如下图所示的结果：

    ![](img/17b0637b2571b87cf33e7a49631647a1_189_1.png)

    **图 2.24：** *使用kNN回归器进行图像修复*

## 参考文献

1.  [https://arxiv.org/pdf/1606.08921.pdf](https://arxiv.org/pdf/1606.08921.pdf)
2.  https://arxiv.org/pdf/1711.07064.pdf
3.  https://arxiv.org/pdf/1811.08747.pdf
4.  https://arxiv.org/pdf/1511.06434.pdf
5.  https://arxiv.org/pdf/1607.07539.pdf
6.  https://authors.library.caltech.edu/6498/1/PERieeetpa mi90.pdf
7.  https://aip.scitation.org/doi/pdf/10.1063/1.4887563
8.  https://github.com/cddlyf/GCANet
9.  https://github.com/aizvorski/video-quality/blob/d16674a14c66d9014ac82fcb7925dbc86e568d7e/ssim.py
10. https://www.youtube.com/watch?v=XOcCXvksbTI

## 加入我们的Discord空间

加入我们的Discord工作区，获取最新更新、优惠、全球科技动态、新发布内容以及与作者的交流会：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_190_0.png)

# 第三章
## 图像分割

## 简介

图像分割是图像处理和计算机视觉中的一项任务，涉及将图像划分为多个段或区域。其目标是将具有相似特征（如颜色、强度、纹理或其他视觉属性）的像素分组在一起。图像分割的目的是简化图像的表示，或使其对后续分析更有意义。从数学上讲，图像分割可以定义为根据某些标准为图像中的每个像素分配标签或标识符的过程。让我们将输入图像表示为 $I$，目标是将其划分为 $N$ 个段。分割任务可以表示为一个函数 $(x, y)$，将图像中的每个像素映射到一个段标签：
$S: (x, y) \rightarrow \{1, 2, ..., N\}$
这里，$N$ 是段的总数，$s = S(x, y) \in \{1, 2, ..., N\}$ 表示分配给像素 $(x, y)$ 的段标签。分割函数 $S$ 通常是通过分析图像中像素的属性来确定的，其目的是将具有相似特征的像素分组到同一个段中。

图像分割有多种方法，从传统方法到深度学习技术。一些常见且流行的方法包括阈值法、基于区域的分割、基于边缘的分割，以及最近的用于语义分割的深度学习**卷积神经网络（CNN）**。
这些方法在复杂性和对不同类型图像及应用的适用性方面各不相同。在本章和下一章中，我们将讨论几种使用上述方法的分割算法，并学习如何使用Python库**scikit-image**、**opencv-python**、**scipy.ndimage**、**SimpleITK**、**tensorflow**、**keras**和**pytorch**中的函数。

### 结构

本章将探讨以下主题：

- 灰度级和位平面切片
- 使用阈值法对图像进行二值化
- 使用聚类进行分割
- 使用opencv-python和scikit-learn进行MeanShift分割
- 使用opencv-python和SimpleITK进行分水岭分割
- 使用opencv-python进行GrabCut分割
- 使用scikit-image进行随机游走分割
- 使用scikit-image的SLIC/NCut算法进行分割

### 目标

在本章结束时，你将学习从基础到高级的各种图像分割技术方法。你将探索基础方法，如灰度级与位平面分割、阈值分割以及基于聚类的分割。此外，你将通过使用**opencv-python**、**scikit-image**和**SimpleITK**等Python库，获得**MeanShift**、**分水岭**、**GrabCut**、**随机游走**和**快速行进**等高级分割技术的实践经验。你还将学习如何应用**简单线性迭代聚类（SLIC）**和**NCut**算法进行分割。这些方法将使你掌握必要的技能，以便为各种图像处理和计算机视觉应用有效地分割图像。

## 灰度级与位平面分割

这些操作对图像应用分段线性变换函数。**灰度级分割**是图像处理中的一种技术，它选择并突出显示输出图像中特定的强度级别或像素值范围，而其余的强度级别则被忽略或抑制。此过程通常用于增强图像中的某些特征或细节。**位平面分割**是一种将图像分解为其位平面分量的技术。

## 灰度级分割

如前所述，此技术用于突出显示图像中特定的强度范围。灰度级（强度级）分割可以采用以下两种方法：

- **无背景**：将感兴趣范围内的所有值显示为一种值（例如白色），将所有其他强度显示为另一种值（例如黑色，即0）（如下图所示）。
- **有背景**：使所需强度范围变亮或变暗，但保持图像中所有其他强度级别不变。

如*图3.1*所示（对于8位灰度图像，我们有 $L = 256$），源图像和目标图像的灰度级分别用 $r$ 和 $s$ 表示。应用点变换 $T$（灰度级分割）以获得目标图像的灰度级 $s = T(r)$。

![](img/17b0637b2571b87cf33e7a49631647a1_194_0.png)

让我们实现灰度级分割，并导入所需的Python库和函数作为开始：

```python
%matplotlib inline
from skimage.io import imread
from skimage.color import rgb2gray
import numpy as np
import matplotlib.pylab as plt
import warnings
warnings.filterwarnings('ignore')
```

函数**gray_level_slice()**接受一个输入灰度图像，以及一个最小和最大像素值作为输入参数。它根据布尔参数**with_background**的值（分别设置为**True/False**，默认值为**False**），应用有/无背景的强度级分割，如前所述，如下代码片段所示。该函数返回灰度级分割后的图像以及通过过滤掉像素范围（作为输入提供）之外的像素而创建的掩码。函数**plot_images()**接受一个图像列表（作为NumPy数组）和相应的标题，并使用**matplotlib.pylab**以这些标题绘制它们：

```python
def gray_level_slice(im, min_pixel, max_pixel, with_background=False):
    im_sliced = im.copy()
    im_mask = (im >= min_pixel) & (im <= max_pixel)
    im_sliced[im_mask] = 255
    if not with_background:
        im_sliced[~im_mask] = 0
    return im_sliced, im_mask

def plot_images(ims, titles, suptitle = None):
    n = len(ims)
    plt.figure(figsize=(15,7))
    plt.gray()
    plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
    for i in range(n):
        plt.subplot(1,n,i+1), plt.imshow(ims[i]), plt.axis('off')
        plt.title(titles[i], size=20)
    if suptitle:
        plt.suptitle(suptitle, size=25)
    plt.show()
```

让我们首先读取图像**coins.png**。使用以下几行代码绘制图像灰度直方图，以确定硬币内的灰度范围：

```python
im = rgb2gray(imread('images/coins.png'))
im = (255 * im / im.max()).astype(np.uint8)

plt.figure(figsize=(5,3))
plt.hist(im.flatten(), bins=100), plt.grid()
plt.title('histogram of gray levels', size=20)
plt.show()
```

如果你运行以下代码片段，你应该会得到如下图所示的图形。如下图所示，大多数像素在100到240之间：

![](img/17b0637b2571b87cf33e7a49631647a1_196_0.png)

图3.2：灰度级的双峰直方图

现在，让我们使用之前实现的函数**gray_level_slice()**，基于像素范围（**min_pixel=90**和**max_pixel=255**）通过灰度级分割找到所有硬币，并将硬币内的像素设置为白色。对于带背景的分割，特别设置**with_background=True**，否则提供的像素范围之外的其余像素将被设置为黑色：

```python
min_pixel, max_pixel = 90, 255
# to improve use median filter on background to remove light gray pixels
# initialise your output images
im_sliced_without_bg, im_mask = gray_level_slice(im, min_pixel, max_pixel)
im_sliced_with_bg, im_mask = gray_level_slice(im, min_pixel, max_pixel, True)

plot_images([im, im_sliced_without_bg, im_sliced_with_bg],
            ['original image', 'without background', 'with background'],
            suptitle = 'gray level slicing with and without background')
```

如果你运行以下代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_197_0.png)

**图3.3：** *灰度级分割*

## 增强ROI内的对比度

灰度级分割用于通过隔离与这些区域对应的像素值来强调图像中的特定区域。让我们将上述实现应用于硬币图像的**感兴趣区域**（ROI）（例如硬币），并使用以下代码片段增加硬币内的对比度。

函数**enhance_image()**，如下代码片段所定义，接受原始图像以及创建的ROI掩码（使用灰度级分割）作为输入，并仅在ROI内增强图像。它对ROI使用非线性变换来提高硬币的对比度（并使用**np.clip()**将像素值限制在[0,255]范围内）。最后，它将背景（掩码外部）设置为另一个灰度级（请注意，将单一灰度级作为背景可能不符合人类视觉习惯）。

```python
def enhance_image(im, im_mask, min_pixel):
    im_enhanced = 0 * im
    im_enhanced[im_mask] = np.clip(np.round((im[im_mask] - min_pixel)**1.1), 0, 255)
    im_enhanced[~im_mask] = 25 # could be any value or another transform
    return im_enhanced

im_enhanced = enhance_image(im, im_mask, min_pixel)
plot_images([im, im_sliced_without_bg, im_enhanced],
            ['original image', 'gray level slicing mask', 'image enhanced'])
```

如果你运行上述代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_198_0.png)

**图3.4：** *增强ROI（掩码）内的对比度*

## 位平面分割

在数字图像处理中，图像中的每个像素都由一个二进制数（由位组成）表示，位平面分割涉及提取所有像素中特定位位置的位值。对于8位图像，有8个位平面（从**最高有效位**（MSB）到**最低有效位**（LSB）），如下图所示。每个位平面代表不同级别的图像细节。我们不是突出显示灰度级范围，而是可以突出显示每个位的贡献。这种方法可用于（有损）图像压缩（通过优先处理和编码包含大部分图像视觉信息的高位平面，同时丢弃或压缩低位平面以减少数据大小）。

高位（最高有效位）包含大部分视觉上显著的数据。低位包含细微的细节。通常，通过隔离图像中像素值的特定位，我们可以突出显示该图像的有趣方面。下图显示了位平面分割的示意图：

## 位平面切片

以下代码片段读取一张灰度图像并执行位平面切片（使用函数 **np.unpackbits()** 从不同位平面提取比特位）。如以下代码所示，较高的位平面包含最多的视觉信息：

```python
im = (255*rgb2gray(imread('images/pattern.jpg'))).astype(np.uint8)
h, w = im.shape
bitplanes = np.unpackbits([im.flatten()], axis=0)

plt.figure(figsize=(15,12))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.gray()
plt.subplot(3,3,1), plt.imshow(im), plt.axis('off')
plt.title('original', size=15)
for i in range(8):
    plt.subplot(3,3,i+2)
    plt.imshow(bitplanes[i,:].reshape(h,w)), plt.axis('off')
    plt.title('bitplane {}'.format(8-i-1))
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的图形：

图 3.6：原始图像与位平面图像

## 使用阈值处理对图像进行二值化

图像阈值处理是图像处理中的一种技术，用于通过将图像分为两部分来分离图像中的对象或区域：**前景**和**背景**。这种分离基于一个**阈值**，强度高于阈值的像素被分配到一个类别（通常称为前景），而低于阈值的像素被分配到另一个类别（通常称为背景）。结果是一张二值图像，其中像素要么是黑色，要么是白色。

## 使用 scikit-image 进行阈值处理

**scikit-image** 库提供了多种阈值处理方法。在这里，你将学习如何使用不同的全局图像阈值算法对图像进行二值化。

## 全局阈值处理

全局图像阈值处理涉及对整个图像应用单个阈值。该阈值基于整个图像的特征确定，并用于将图像分为两个区域：一个高于阈值，一个低于阈值。结果是一张二值图像，像素被分类为前景或背景。

让我们像往常一样，从导入所需的库开始实现，如下所示：

```python
from skimage.io import imread
from skimage.color import rgb2gray
import matplotlib.pylab as plt
from skimage.filters import try_all_threshold, threshold_otsu, rank
```

**skimage.filters** 中的函数 **try_all_threshold()** 是一个用于比较不同全局和局部阈值方法的有用工具。它生成各种阈值方法的视觉比较，使得为特定图像选择合适的方法更容易。

以下是我们将要使用的一些全局图像阈值算法的概述：

- **ISODATA：** 这种**迭代自组织数据分析（ISODATA）**方法将阈值计算为低于阈值的像素平均值与高于阈值的像素平均值之间的平均值。它持续此过程直到收敛。
- **Mean：** 此方法将阈值计算为整个图像的平均强度。强度值高于平均值的像素被分配到一个类别，而低于平均值的像素被分配到另一个类别。
- **Li/Yen：** 这些是最小交叉熵阈值方法，旨在寻找一个使原始图像和二值化图像之间交叉熵最小化的阈值。
- **Minimum**：计算输入图像的直方图并对其进行平滑，直到只有两个最大值。它们之间的最小值作为阈值返回。
- **Otsu**：此方法找到使图像中像素强度的类内方差最小化（或类间方差最大化）的**（最优）**阈值。该算法对于具有双峰直方图的图像效果良好，其中有两个明显的强度峰值对应于前景和背景。

以下是使用阈值算法对图像应用二值分割的步骤：

1. 加载示例图像并将其转换为灰度图。
2. 使用 **try_all_threshold()** 函数生成不同全局阈值方法的视觉比较。
3. 显示使用不同算法生成的二值图像。

```python
img = rgb2gray(imread('images/tagore.jpg'))
img = (255* img / img.max()).astype(np.uint8)

# Here, we specify a radius for local thresholding algorithms.
# If it is not specified, only global algorithms are called.
fig, ax = try_all_threshold(img, figsize=(12, 18), verbose=False)
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的图形：

图 3.7：使用不同算法进行二值阈值处理

对于这个特定的输入图像，**triangle** 和 **Yen** 方法似乎优于其他方法。

## 局部阈值处理

如前所述，全局图像阈值处理涉及对整个图像应用单个阈值。而局部图像阈值处理则为图像的不同区域确定不同的阈值。每个像素的阈值是基于其邻域的局部特征计算的。当图像在不同区域表现出强度或对比度变化时，此方法非常有用。

为了模拟局部强度变化，我们将使用定义的 **add_mult_noise()** 函数，通过以下代码片段向图像添加一个小的乘性（水平斜坡）噪声：

```python
from skimage.morphology import disk

def add_mult_noise(img):
    ramp = np.clip(np.tile(np.linspace(0, 1, img.shape[1]), \
                          (img.shape[0],1)), 0, 255)
    return (img * ramp).astype(np.uint8)

noisy_img = add_mult_noise(img)
```

在这里，我们将讨论如何使用 **Otsu** 阈值算法的**局部**和**全局**版本对图像进行二值化。

要获得局部阈值，首先，使用 **skimage.morphology** 中的函数 **disk()** 创建一个**半径=30**（更改半径以查看对二值输出图像的影响）的邻域圆盘，然后使用函数 **rank.otsu()**，以及输入图像和邻域圆盘。使用局部阈值数组获得二值图像 **local_otsu**。

要使用 Otsu 方法获得全局阈值值（**global_thresh**），请使用 **skimage.filters** 模块中的函数 **threshold_otsu()**，并使用该阈值创建二值图像 **global_otsu**。

最后显示输入和输出图像，注意局部 **otsu** 产生更好的二值输出图像，而使用全局版本获得的图像丢失了大量信息：

```python
radius = 30
footprint = disk(radius)
local_thresh = rank.otsu(noisy_img, footprint)
local_otsu = noisy_img > local_thresh

global_thresh = threshold_otsu(noisy_img)
print(global_thresh)
# 78
global_otsu = noisy_img > global_thresh

fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(12, 12))
ax = axes.ravel()

ax[0].imshow(noisy_img, cmap=plt.cm.gray, aspect='auto')
ax[0].set_title('input', size=20), ax[0].axis('off')
ax[1].imshow(local_otsu, cmap=plt.cm.gray, aspect='auto')
ax[1].set_title('local Otsu', size=20), ax[1].axis('off')
ax[2].hist(noisy_img.ravel(), bins=256)
ax[2].set_title('Histogram', size=20)
ax[2].axvline(global_thresh, color='r')
ax[3].imshow(global_otsu, cmap=plt.cm.gray, aspect='auto')
ax[3].set_title('global Otsu', size=20), ax[3].axis('off')
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的图形：

## 使用 SimpleITK 进行最大熵阈值处理

现在，让我们看看如何使用 **SimpleITK** 库中实现的基于熵的阈值算法。**SimpleITK** 中的 **MaximumEntropyThresholdImageFilter** 是一种基于最大熵的自动阈值算法实现。该算法的目标是找到一个阈值，使得生成的二值图像的熵最大化。熵是衡量不确定性或无序程度的指标，在图像阈值处理的背景下，它反映了像素强度值所携带的信息量。使用**最大熵**作为标准背后的思想是，找到一个阈值，使得从灰度图像转换到二值图像时获得的信息最大化。当图像具有双峰直方图且前景和背景强度明显不同时，该方法往往效果良好。该算法首先计算输入图像的归一化强度直方图，然后计算**累积分布函数（CDF）**，为每个可能的阈值计算输出二值图像的熵，并找到使熵最大化的最优阈值。

以下代码片段首先使用 **sitk.ReadImage()** 函数读取图像，然后使用 **RescaleIntensityImageFilter()** 将强度值缩放到 [0,1] 范围内，接着对缩放后的图像应用 **MaximumEntropyThresholdImageFilter()**，并使用 **Execute()** 函数获取输出图像。接下来，它绘制输入和输出图像。

```python
import SimpleITK as sitk

input_image = sitk.ReadImage('images/tagore.jpg', sitk.sitkFloat32)
rescale = sitk.RescaleIntensityImageFilter()
rescale.SetOutputMaximum(1.0)
input_image = rescale.Execute(input_image)

filter = sitk.MaximumEntropyThresholdImageFilter()
filter.SetOutsideValue(1)
filter.SetInsideValue(0)
output_image = filter.Execute(input_image)
print(filter.GetThreshold())
# 0.6269776821136475
plt.figure(figsize=(20,15))
plt.gray()
plt.subplot(121), plt.imshow(sitk.GetArrayFromImage(input_image))
plt.axis('off'), plt.title('input', size=20)
plt.subplot(122), plt.imshow(sitk.GetArrayFromImage(output_image))
plt.axis('off'), plt.title('thresholded', size=20)
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

**图 3.9：** 使用最大熵阈值处理将灰度图像转换为二值图像

## 使用 opencv-python 进行自适应阈值处理

自适应图像阈值处理是局部图像阈值处理的一种特定实现，其中阈值会根据图像的局部变化进行调整。同样，每个像素的阈值是基于其周围的局部邻域计算的。现在，让我们了解如何使用 **opencv-python** 中的 **cv2.adaptiveThreshold()** 函数执行自适应阈值处理。函数 **cv2.adaptiveThreshold()** 接受一个输入图像、一个 **maxValue**（赋予超过阈值的像素的值）、一个自适应方法（用于计算自适应阈值）、**thresholdType**（应用的阈值类型）、**blockSize**（邻域区域的大小）和 **C**（从均值或加权均值中减去的常数）。自适应方法可以从以下选项中选择：

- **cv2.ADAPTIVE_THRESH_GAUSSIAN_C**：指定自适应阈值计算为邻域值的加权和，其中权重由高斯窗口给出。
- **cv2.ADAPTIVE_THRESH_MEAN_C**：该方法将每个像素的阈值计算为其局部邻域内像素值的均值。
- **cv2.THRESH_BINARY:** 指定值高于阈值的像素被设置为 **maxValue (255)**，其他像素被设置为 0。

尝试不同的 **blockSize** 和 **C** 值，看看它们如何根据输入图像的特性影响自适应阈值处理结果。

以下代码片段使用均值和高斯自适应阈值方法实现自适应阈值处理，并绘制输出二值图像以及输入图像：

```python
import cv2
import numpy as np
import matplotlib.pylab as plt

im = cv2.imread('images/tagore.jpg', 0)

thresh1 = cv2.adaptiveThreshold(im, 255, cv2.ADAPTIVE_THRESH_MEAN_C,
                                cv2.THRESH_BINARY_INV, 21, 10)
thresh2 = cv2.adaptiveThreshold(im, 255,
                                cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                                cv2.THRESH_BINARY_INV, 21, 4)

plt.figure(figsize=(20,12))
plt.gray()
plt.subplot(131), plt.imshow(im), plt.axis('off')
plt.title('input', size=20)
plt.subplot(132), plt.imshow(thresh1), plt.axis('off')
plt.title('adaptive thresholded (mean)', size=20)
plt.subplot(133), plt.imshow(thresh2), plt.axis('off')
plt.title('adaptive thresholded (gaussian)', size=20)
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

**图 3.10：** 使用 opencv-python 进行自适应阈值处理

## 使用聚类进行分割

聚类是机器学习和数据分析中的一种**无监督**技术，它根据相似性或数据中的某些内在结构将数据点分组在一起。聚类的目标是将数据集划分为组或簇，使得同一簇内的数据点彼此之间比与其他簇的数据点更相似。

从数学上讲，聚类可以定义如下。设 $X = \{x_1, x_2, ..., x_n\}$ 是特征空间中的 $n$ 个数据点的集合。聚类的目标是找到 $X$ 的一个划分为 $K$ 个簇 $C = \{C_1, C_2, ..., C_K\}$，其中每个 $C_k$ 代表一个簇。该划分应满足以下标准：

- **簇内同质性：** 同一簇内的数据点彼此之间更相似。
- **簇间异质性：** 来自不同簇的数据点彼此不相似。

现在，关于图像分割，聚类技术可用于将具有相似特征的像素分组到各个区域中。每个像素被视为一个数据点，从像素中提取的特征（如颜色、强度和纹理）作为特征空间中的维度。

使用聚类进行图像分割的步骤包括：

- **特征提取**：从图像中的每个像素提取相关特征。
- **聚类**：应用聚类算法（例如 k-means）根据特征向量对相似像素进行分组。
- **分割**：将每个像素分配到其所属的簇，并将每个簇视为分割图像中的一个区域。

在本节中，你将学习如何：

- 使用 **scikit-learn** 和 **scipy** 库函数实现基于聚类的图像分割
- 将相似图像聚类成组。

## 使用马氏距离进行聚类

**马氏距离**是一种用于量化点与分布之间距离的度量。它是**欧几里得距离**的一种广义形式，但它也考虑了不同特征之间的相关性。当处理特征相关的多元数据时，这种距离度量特别有用。

点 $x$ 与均值为 $\mu$、协方差矩阵为 $\Sigma$ 的分布之间的**马氏距离**（$D_M$）计算如下：

$$D_M(x) = (x - \mu)^T \Sigma^{-1} (x - \mu)$$

在图像分割的背景下，马氏距离可用于根据特征向量对像素进行聚类。以下是使用马氏距离进行图像分割的一般步骤：

- **特征提取**：从图像中的每个像素提取相关特征。这里，我们将使用 RGB 颜色作为特征。因此，特征空间将由 3D 向量组成。每个像素表示为一个特征向量。
- **计算均值和协方差**：计算均值（$\mu$）以及整个图像或预定义区域中特征向量的协方差矩阵（$\Sigma$）。

- **计算马氏距离**：对于每个像素的特征向量，使用前面提到的公式计算其与均值的马氏距离。
- **分割**：根据像素的马氏距离将其分配到不同的分割或聚类中。距离较小的像素更可能属于同一聚类。
- **阈值化或聚类**：应用阈值或使用聚类技术（例如k-means聚类），根据像素的马氏距离将其分组为不同的分割。

让我们从导入所需的库和模块开始实现：

```python
import numpy as np
import scipy
from skimage.io import imread
from skimage.util import crop
import matplotlib.pylab as plt
cdist = scipy.spatial.distance.cdist
```

现在，我们的目标是将RGB彩色辣椒图像分割成两个区域（$K = 2$），例如，一个包含红色蔬菜，另一个包含绿色蔬菜。这将在以下代码片段中定义的函数**cluster_rgb_mahalanobis()**中完成。

我们需要从原始图像中裁剪出两个预定义的子区域，每个子区域作为相应分割的参考。

使用**skimage.util.crop()**函数，通过指定每个轴上的起始和结束索引（由**cluster_sample_locs**给出，作为参数传递给函数**cluster_rgb_mahalanobis()**），从原始图像中裁剪参考图像块。

函数**cluster_rgb_mahalanobis()**反过来使用函数**compute_mahalanobis()**，该函数接受原始图像**I**和预定义的参考图像块**S**，并计算每个像素与预定义（参考块）之间的**马氏距离**。对于一个$m \times n$的图像，我们需要存储$(mn, 2)$个距离值（对于$mn$个像素中的每一个，我们都需要存储到预定义块的马氏距离）。

函数**compute_mahalanobis()**反过来使用函数**mahalanobis()**，首先计算参考块$x$的$\mu, \Sigma$，然后计算像素RGB向量$y$与预定义像素子集（聚类）之间的**马氏距离**。

使用计算出的**马氏距离**的**最小值**，将每个像素分配到其**最近的聚类**，如下代码块所示：

```python
def mahalanobis(y, x):
    cov_x_inv = np.linalg.inv(np.cov(x,rowvar=False))
    return cdist(y, np.reshape(np.mean(x, axis=0), (1, -1)),
                 'mahalanobis', VI=cov_x_inv)

def compute_mahalanobis(I, S):
    R, G, B = I[:,:,0], I[:,:,1], I[:,:,2] #color components
    subset_R, subset_G, subset_B = S[:,:,0], S[:,:,1], S[:,:,2]
    x = np.hstack((subset_R.reshape(-1,1), subset_G.reshape(-1,1),
                    subset_B.reshape(-1,1)))
    y = np.hstack((R.reshape(-1,1), G.reshape(-1,1), B.reshape(-1,1)))
    return mahalanobis(y, x).ravel()

def cluster_rgb_mahalanobis(im, cluster_sample_locs):
    mahal_dist = np.zeros((np.prod(im.shape[:2]), len(cluster_sample_locs)))
    for i in range(len(cluster_sample_locs)):
        im_patch = crop(im, cluster_sample_locs[i], copy=False)
        mahal_dist[:,i] = compute_mahalanobis(im, im_patch)
    ind = np.argmin(mahal_dist, axis=1)
    ind = ind.reshape(im.shape[:2])
    mask = np.zeros(im.shape[:2])
    for k in range(mahal_dist.shape[1]):
        mask[ind == k] = k
    return mask
```

现在，让我们从磁盘读取辣椒图像。
定义小红色和绿色块的位置（将从原始图像中裁剪并用作参考）为**cluster_sample_locs**。

使用前面定义的函数**cluster_rgb_mahalanobis()**，利用**马氏距离**对图像进行分割。函数**cluster_rgb_mahalanobis()**接受输入图像以及分割的预定义参考像素，如下代码片段所示。该函数返回分割掩码。显示分割掩码以及原始RGB图像。

```python
im = imread('images/pepper.png')
cluster_sample_locs = [
    ((36, 150), (115, 90), (0,0)),
    ((127, 70), (143, 60), (0,0))
]
mask = cluster_rgb_mahalanobis(im, cluster_sample_locs)

plt.figure(figsize=(12,6))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(121), plt.imshow(im, aspect='auto'), plt.title('RGB IMAGE')
plt.axis('off')
plt.subplot(122), plt.imshow(mask, cmap='jet', aspect='auto')
plt.colorbar(), plt.title('CLUSTERS'), plt.axis('off')
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_214_0.png)

**图 3.11：** *使用马氏距离进行聚类*

现在，分别显示分割结果，如下图所示（代码留作读者练习）：

![](img/17b0637b2571b87cf33e7a49631647a1_215_0.png)

**图 3.12：** *通过基于马氏距离的聚类获得的两个聚类*

## K-means 与谱聚类

**K-means**聚类是一种流行的无监督机器学习算法，用于将数据集划分为K个不同的、不重叠的子集（聚类）。k-means算法的目标是将每个数据点分配到K个聚类中的一个，以最小化每个聚类内距离的平方和。它广泛应用于图像处理、数据分析和机器学习等各个领域的聚类分析。

**k-means聚类**的一个常见数学公式涉及定义一个**目标函数**，该函数量化聚类内的相似性和聚类间的差异性，如下所示：

$$\text{Minimize} \sum_{k=1}^{K} \sum_{x \in C_k} \| x - \mu_k \|^2$$

这里，$\mu_k$是聚类$C_k$中数据点的均值。该算法旨在最小化目标函数（即K个聚类中每个聚类内距离的平方和）。

以下是k-means聚类算法工作原理的简要概述：

- **初始化**：选择聚类数$K$。在特征空间中随机初始化$K$个聚类质心（你可以使用更好的初始化方法，如**KMeans++**）。
- **分配**：将每个数据点分配到最近的质心。分配基于数据点与每个质心之间的欧几里得距离。
- **更新质心**：将聚类的质心重新计算为分配给每个聚类的所有数据点的均值。
- **重复**：重复步骤2和3，直到收敛。当质心不再显著变化或达到预定义的迭代次数时，即发生收敛。

聚类数（$K$）需要预先指定，并且算法的性能可能对这个选择以及聚类的初始化很敏感。
使用k-means聚类进行图像分割涉及将k-means算法应用于根据像素的颜色或强度值对图像中的像素进行分组。每个聚类代表图像中的一个分割。
这里，我们将使用**scikit-learn**库的k-means聚类实现。
让我们从导入所需的库开始，如下所示：

```python
from sklearn import cluster
from skimage.io import imread
from skimage.color import rgb2gray
from skimage.transform import resize as imresize
from sklearn.utils import shuffle
from sklearn.feature_extraction import img_to_graph
import numpy as np
import matplotlib.pylab as plt
import warnings
warnings.filterwarnings('ignore')
```

以下是使用k-means聚类执行分割的分步指南，如下代码片段所示：

1. 使用**skimage.io.imread()**函数加载图像，我们将使用三个颜色通道作为特征。
2. 使用**np.reshape()**将3D图像数组重塑为2D像素数组。
3. **减少颜色数量**：为了提高算法的性能，使用函数**sklearn.utils.shuffle()**从图像中随机采样一个像素子集（例如1000个像素）。
4. **应用k-means聚类**：从**scikit-learn**创建**KMeans**类的实例（对象）以执行k-means聚类。使用函数**fit()**将模型拟合到采样的像素。
5. 使用函数**predict()**预测图像中所有像素的聚类标签。
6. **生成分割图像**：将原始图像中的每个像素替换为其分配的聚类质心的颜色，如下所示：

```python
im = imread('images/horses.png')[...,:3]

X = np.reshape(im, (-1, im.shape[-1]))
X_sample = shuffle(X, random_state=0)[:1000]
k = 2
kmeans = cluster.KMeans(n_clusters=k, random_state=10)
kmeans.fit(X_sample)
y_pred = kmeans.predict(X).astype(np.uint8)
labels_kmeans = np.reshape(y_pred, im.shape[:2])
```

**谱聚类**是一种基于图的聚类算法，它使用数据点亲和矩阵的谱分解。它对于聚类具有复杂结构的数据集特别有效，包括非凸形状以及形状和大小各异的聚类。
以下是**谱聚类**工作原理的概述，以及我们需要理解的概念：

## 亲和矩阵

给定一个包含数据点的数据集，第一步是构建一个亲和矩阵，用于衡量数据点之间的相似度。常见的亲和度选择包括高斯**径向基函数**（RBF）核或最近邻图。
例如，使用RBF时，我们有，
$A_{ij} = e^{-\frac{\|x_i - x_j\|^2}{2\sigma^2}}$ 且 $A_{ii} = 0$。

## 度矩阵

形成一个对角矩阵D，其中 $D_{ii} = \sum_j A_{ij}$，每个元素 $D_{ii}$ 是亲和矩阵A对应行元素的总和。

## 拉普拉斯矩阵

未归一化的拉普拉斯矩阵可以计算为 $L = D - A$，归一化版本可以计算为 $L_{sym} = I - D^{-1/2}AD^{-1/2}$。

## 谱分解

计算（未归一化）拉普拉斯矩阵的特征向量和特征值。将对应于 $k$ 个最小特征值的 $k$ 个特征向量作为矩阵 $U \in R^{n \times k}$ 的列进行堆叠，其中 $n$ 是数据点的数量，$k$ 是聚类的数量。

## 聚类

将U的每一行向量（即每个数据点在新谱空间中的表示）视为 $R^k$ 中的一个点。对这些行应用k-means（或其他聚类算法）将它们分组为k个簇。这样，原始数据就基于其捕获图结构的低维谱嵌入进行了聚类。

谱聚类背后的关键思想是，特征向量捕获了数据的底层结构，在谱空间中进行聚类可以揭示在原始特征空间中可能难以捕获的复杂结构。

要将谱聚类用于图像分割，你可以将图像中的像素视为数据点，并应用谱聚类算法根据它们的相似度将它们分组为簇。

在以下代码片段中，该算法被配置为使用最近邻图作为亲和度度量（邻居数量为 **n_neighbors= 25**），该片段使用了 **scikit-learn** 中的 **SpectralClustering** 类。方法 **fit_predict()** 用于拟合模型，然后预测图像中像素的标签。
图像被缩小到更小的尺寸以加快执行速度，如下所示：

```python
h, w, _ = im.shape
im_small = imresize(im, (h//4, w//4))
X = np.reshape(im_small, (-1, im.shape[-1]))
spectral = cluster.SpectralClustering(n_clusters=k, eigen_solver='arpack',
                                       affinity="nearest_neighbors",
                                       n_neighbors=25,
                                       assign_labels = 'discretize',
                                       random_state=10)
y_pred = spectral.fit_predict(X).astype(np.uint8)
labels_spectral = np.reshape(y_pred, im_small.shape[:2])
```

如下所示，并排可视化两种聚类算法的二值分割掩码和分割后的原始图像：

```python
plt.figure(figsize=(20,12))
plt.gray()
plt.subplots_adjust(0,0,1,0.96,0.05,0.05)
plt.subplot(221), plt.imshow(labels_kmeans)
plt.title('k-means segmentation (k=2)', size=30), plt.axis('off')
plt.subplot(222), plt.imshow(im.copy()), plt.axis('off')
for l in range(k):
    plt.contour(labels_kmeans == l, colors='r', linewidths=5)
plt.title('k-means contour (k=2)', size=30)
plt.subplot(223), plt.imshow(labels_spectral)
plt.title('spectral segmentation (k=2)', size=30), plt.axis('off')
plt.subplot(224), plt.imshow(im_small.copy()), plt.axis('off')
for l in range(k):
    plt.contour(labels_spectral == l, colors='r', linewidths=5)
plt.title('spectral contour (k=2)', size=30)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_220_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_220_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_220_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_220_3.png)

**图 3.13：** *k-means 与谱聚类的图像分割*

## 使用 opencv-python 和 scikit-learn 进行 MeanShift 分割

**MeanShift** 分割是一种**基于区域**的图像分割，涉及将相似的像素分组到区域中。MeanShift背后的基本思想是将数据点迭代地移向数据分布的众数（峰值），使点收敛到局部最大值。在图像分割的背景下，这意味着将具有相似颜色或强度值的像素分组在一起。该算法用于**非参数聚类**，特别适用于聚类数量事先未知的情况（与**k-means**相反，我们必须事先指定聚类数量）。在本节中，我们将学习如何使用 **opencv-python** 和 **scikit-learn** 库函数实现 MeanShift 分割。

## 使用 opencv-python 进行 MeanShift 滤波

如前所述，MeanShift 算法可用于将相似的像素分组到区域中，从而有效地分割图像。该算法通过迭代地将每个像素移向局部空间和颜色范围内像素的均值，直到收敛。在 **opencv-python** 中，可以使用 MeanShift 滤波函数 **cv2.pyrMeanShiftFiltering()** 来实现该算法。

函数 **cv2.pyrMeanShiftFiltering()** 在图像金字塔上操作。该函数旨在通过处理图像的不同层级或尺度来执行更高效和多尺度的 MeanShift 分割。

该函数实现了算法的滤波阶段，即输出一个滤波后的*色调分离*图像，具有平坦的颜色梯度和精细的纹理。

在输入图像的每个像素 $(X,Y)$ 处，考虑像素在联合空间-颜色 $(sp, sr)$ 超空间中的邻域：

$(x,y): X - sp \le x \le X + sp, \quad Y - sp \le y \le Y + sp, \quad \| (R,G,B) - (r,g,b) \| \le sr$

其中 $(R,G,B)$ 和 $(r,g,b)$ 分别是 $(X,Y)$ 和 $(x,y)$ 处的颜色分量向量。计算邻域上的平均空间值 $(X',Y')$ 和平均颜色向量 $(R',G',B')$，它们成为下一次迭代的邻域中心。

当算法收敛时，初始像素的颜色分量被设置为最终值（最后一次迭代的平均颜色）：

$I(X,Y) \leftarrow (R^*, G^*, B^*)$

函数 **cv2.pyrMeanShiftFiltering()** 接受以下参数作为输入：

- **src**：源图像。
- **sp**：空间窗口半径（空间邻域）。
- **sr**：颜色窗口半径（颜色邻域）。
- **maxLevel**：用于分割的图像金字塔的最大层级。它决定了将使用金字塔的多少层。更高的层级代表图像的更低分辨率。这是一个可选参数，默认值 = 1。当 maxLevel > 0 时，会构建 **maxLevel** +1 层的**高斯金字塔**，并首先在最小层上运行上述过程。接下来，结果被传播到更大的层，并且仅对那些层颜色与金字塔较低分辨率层相差超过 **sr** 的像素再次运行迭代。它有助于创建颜色更清晰的区域边界。
- **termcrit**：迭代过程的终止标准，一个可选参数，通常指定为一个元组（**epsilon**，**max_iterations**），分别表示所需的精度和最大迭代次数。

函数 **cv2.meanShift()** 经常与 **cv2.pyrMeanShiftFiltering()** 函数混淆，但它并非专门设计用于使用传统 MeanShift 分割算法进行图像分割。相反，它通常用于目标跟踪。

让我们演示如何使用以下代码片段，利用函数 **cv2.pyrMeanShiftFiltering()** 进行图像分割。像往常一样，让我们从导入所需的库开始，包括 **opencv-python (cv2)**。

加载一张花朵图像，并使用 **cv2.pyrMeanShiftFiltering()** 执行金字塔均值漂移滤波，其中 *sp* = 20，*sr* = 50。

```python
import cv2
import numpy as np
import matplotlib.pylab as plt

image = cv2.imread('images/coins.jpg')
original = np.copy(image)
shifted = cv2.pyrMeanShiftFiltering(image, 20, 50)
```

将均值漂移图像转换为灰度图，然后应用 **Otsu's**使用函数 **cv2.threshold()** 进行阈值处理。
使用函数 **cv2.findContours()** 在阈值处理后的图像中查找轮廓，遍历这些轮廓，并使用以下代码片段绘制轮廓：

```
gray = cv2.cvtColor(shifted, cv2.COLOR_BGR2GRAY)
mask = np.invert(cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1])
cnts, _ = cv2.findContours(mask.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
print("{} unique contours found".format(len(cnts)))
# 2 unique contours found

for (i, c) in enumerate(cnts):
    ((x, y), _) = cv2.minEnclosingCircle(c)
    cv2.putText(image, "#{}".format(i + 1), (int(x) - 10, int(y)), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)
    cv2.drawContours(image, [c], -1, (0, 255, 0), 2)
```

使用以下代码片段，并排绘制原始图像、MeanShift 分割输出、获得的二值掩码以及叠加在原始图像上的轮廓：

```
plt.figure(figsize=(20,15))
plt.subplot(221), plt.imshow(cv2.cvtColor(original, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('Original image', size=20)
plt.subplot(222), plt.imshow(cv2.cvtColor(shifted, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('With MeanShift', size=20)
plt.subplot(223), plt.imshow(mask, cmap='gray'), plt.axis('off')
plt.title('With MeanShift + Otsu', size=20)
plt.subplot(224), plt.imshow(image), plt.axis('off')
plt.title('With Contours', size=20)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_224_0.png)

**图 3.14：** *使用 opencv-python 进行 MeanShift 滤波*

## 使用 scikit-learn 在 Lab 空间进行 MeanShift 聚类分割

现在让我们演示如何使用 **scikit-learn.cluster** 模块中实现的 MeanShift 聚类。上次我们使用了 RGB 颜色空间，但这次我们将对输入图像使用 **Lab** 颜色空间（**L**：亮度，**a**：绿-红通道，**b**：蓝-黄通道）。

以下是需要遵循的步骤：

1.  加载输入图像并将其展平，使 $m \times n \times 3$ 的图像变为 $mn \times 3$ 的 ndarray。
2.  使用函数 **sklearn.cluster.estimate_bandwidth()** 估计 MeanShift 聚类的带宽参数。**带宽**是 MeanShift 算法中的一个关键参数，它决定了在均值漂移过程中被视为相似点的区域大小。**quantile** 参数控制用于 **KDE**（核密度估计）的样本数据点的比例（分数）：默认值为 0.3，意味着带宽将选择包含 30% 的样本，而 **n_samples** 参数表示用于估计的样本数量（如果为 **None**，则使用所有样本）。
3.  给定估计的带宽，应用 MeanShift 算法（使用函数 **sklearn.cluster.MeanShift()**）对数据点（像素）进行聚类。对于每个数据点，计算一个均值漂移向量，该向量指向指定带宽内数据分布的众数。然后，该点沿此向量的方向移动，如以下代码片段所示。
4.  计算 MeanShift 向量并移动点的过程会重复进行，直到收敛。当 MeanShift 向量变得非常小或达到最大迭代次数时，即发生收敛。
5.  收敛后，算法将每个数据点分配给它收敛到的簇。收敛到相同众数的点被视为同一簇的一部分。
6.  最后，绘制原始图像和分割后的图像，以及 **Lab** 颜色空间的 **a-b** 通道散点图，以可视化 MeanShift 算法如何将相同颜色的像素分组在一起，如以下代码片段所示：

```
import numpy as np
from sklearn.cluster import MeanShift, estimate_bandwidth
import matplotlib.pyplot as plt
from skimage.io import imread
from skimage.color import rgb2lab, label2rgb

image = imread('images/flowers.jpg')
flattened_image = np.reshape(rgb2lab(image), [-1, 3])

# estimate bandwidth
bandwidth = estimate_bandwidth(flattened_image[:, 1:], quantile=.2, n_samples=5000)
ms = MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(flattened_image)
labels = ms.labels_
print(len(np.unique(labels)))
# 7

labels2 = np.reshape(labels, image.shape[:2])
plt.figure(figsize=(15,15))
plt.subplot(221), plt.imshow(image), plt.axis('off')
plt.title('original image', size=20)
plt.subplot(222)
plt.scatter(flattened_image[:,1], flattened_image[:,2], color=np.reshape(image, [-1, 3])/255)
plt.xlabel('a'), plt.ylabel('b'), plt.grid()
plt.title('scattering with a-b', size=20)
plt.subplot(223)
plt.scatter(flattened_image[:,1], flattened_image[:,2], color=np.reshape(label2rgb(labels2, image, kind='avg'), [-1,3])/255, cmap='jet')
plt.xlabel('a'), plt.ylabel('b'), plt.grid()
plt.title('segmenting with a-b', size=20)
plt.subplot(224), plt.imshow(label2rgb(labels2, image, kind='avg'))
plt.axis('off'), plt.title('segmented image with Meanshift', size=20)
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_227_0.png)

**图 3.15：** *使用 scikit-learn 在 Lab 颜色空间进行 MeanShift 分割*

## 使用 opencv-python 和 SimpleITK 进行分水岭分割

分水岭分割是一种用于分割的数字图像处理技术，分割是将图像划分为不同区域或片段的过程。分水岭算法主要被认为是一种基于区域的分割算法。术语 **watershed** 借用自水文学，指分隔两个相邻流域的边界线。在图像处理中，该概念应用于根据图像的 **拓扑** 特征分离不同的对象或区域。

以下是分水岭分割工作原理的简化说明：

- **梯度计算**：第一步涉及计算图像的梯度。梯度表示图像中的强度变化，突出显示强度变化显著的区域。
- **强度标记**：梯度图像中的局部最小值被识别为 **标记**。这些标记作为分割过程的 **种子**。每个标记与图像中的特定区域相关联。
- **标签传播**：从标记开始，标签向外传播到相邻像素。目标是用标签填充图像，模拟地形图中盆地的填充。
- **集水盆地**：随着标签的传播，它们最终在某些点相遇，形成不同集水盆地之间的边界。这些边界对应于所需的分割。
- **分割结果**：分水岭分割的最终结果是将图像划分为由过程中识别的边界分隔的区域。

分水岭分割可以应用于灰度或彩色图像。它在图像中对象边界不清晰或存在显著强度变化的情况下特别有用。然而，分水岭分割可能导致过度分割，即将小细节视为单独的区域。为了解决这个问题，使用了诸如标记控制的分水岭分割等技术，允许用户通过为某些感兴趣区域指定标记来引导分割过程。

在本节中，你将学习如何使用 **opencv-python** 和 **SimpleITK** 等库中分水岭分割算法的不同实现来分割图像。

### 使用 opencv-python 进行分水岭分割

你可以使用 **opencv-python** 库中的 **cv2.watershed()** 函数执行分水岭分割。这里我们将使用该算法将前景对象与背景分离（即获得二值分割）在硬币图像中。让我们通过导入所需的库和模块来开始实现：

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

让我们实现函数 **run_watershed()**，如以下代码片段所示。该函数接受输入图像（待分割）作为输入参数，并逐步执行以下操作：

1.  使用函数 **cv2.cvtColor()** 和标志 **cv2.COLOR_BGR2GRAY** 将输入图像从 BGR 转换为灰度图。
2.  使用 **cv2.threshold()**（使用 **Otsu** 方法 **cv2.THRESH_OTSU**）进行阈值处理以创建二值图像。使用 **cv2.morphologyEx()** 和 **cv2.MORPH_OPEN**（使用 3 × 3 的方形结构元素）执行 **形态学开运算** 以去除噪声和小物体。
3.  使用函数 **cv2.dilate()** **膨胀** 二值图像以获得确定的背景。计算二值图像中的距离变换（使用函数 **cv2.distanceTransform()**）以通过阈值处理找到确定的前景。距离变换计算每个像素到最近的零(**背景**)像素。此函数对于在二值图像中查找到最近边界或物体的距离特别有用。

4.  将二值图像（包含确定的前景位置）转换为8位图像，并通过从确定的背景中减去（使用**cv2.subtract()**）确定的前景来找到未知区域。
5.  使用**连通分量**算法（使用函数**cv2.connectedComponents()**）标记确定的前景区域。将所有标签加1，并将**未知**区域**标记**为0。
6.  使用**标记**应用**分水岭**算法，使用函数**cv2.watershed()**，如下方代码片段所示。
7.  将分水岭边界标记为绿色，并使用函数**cv2.findContours()**在通过阈值处理获得的二值掩模中查找轮廓。然后使用**cv2.drawContours()**将轮廓绘制在原始图像上。注意，这里我们感兴趣的是绘制最内层的轮廓，因此我们使用了从**cv2.findContours()**获得的层次结构信息（使用**mode = cv2.RETR_TREE**），因此我们遍历了轮廓，并仅考虑那些**hierarchy[contour_index][3] (parent)**不为-1的轮廓。

函数**run_watershed()**返回**dist_transform**、**markers**以及在其上绘制了轮廓的最终**image**，如下方代码片段所示。最后，加载输入的硬币图像，并使用函数**run_watershed()**通过分水岭算法对其进行分割。

```python
def run_watershed(image):

    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    # 阈值处理以获得二值图像
    ret, thresh = cv2.threshold(gray,0,255,cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU)

    # 去噪
    kernel = np.ones((3,3),np.uint8)
    opening = cv2.morphologyEx(thresh,cv2.MORPH_OPEN,kernel, iterations = 1)
    # 确定的背景区域
    sure_bg = cv2.dilate(opening,kernel,iterations=3)
    # 查找确定的前景区域
    dist_transform = cv2.distanceTransform(opening, cv2.DIST_L2, 5)
    ret, sure_fg = cv2.threshold(dist_transform,0.0001*dist_transform.max(), 255,0)

    # 查找未知区域
    sure_fg = np.uint8(sure_fg)
    unknown = cv2.subtract(sure_bg, sure_fg)

    # 标记标签
    ret, markers = cv2.connectedComponents(sure_fg)
    # 将所有标签加1，这样确定的背景就不是0，而是1
    markers = markers+1
    # 现在，将未知区域标记为0
    markers[unknown==255] = 0

    markers = cv2.watershed(image,markers)
    image[markers == -1] = [255,0,0]

    # 遍历分水岭算法返回的唯一标签
    for label in np.unique(markers):
        # 如果标签为0，则是“背景”，因此直接忽略
        if label == 0:
            continue
        # 否则，为标签区域分配内存并将其绘制在掩模上
        mask = np.zeros(gray.shape, dtype="uint8")
        mask[markers == label] = 255

        # 在掩模中检测轮廓并获取最大的一个
        contours, hierarchy = cv2.findContours(mask.copy(), cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)
        for i in range(len(contours)):
            # 检查轮廓是否有父级（不是最外层轮廓）
            if hierarchy[0][i][3] != -1:
                color = (0, 255, 0)  # 绿色
                cv2.drawContours(image, contours, i, color, 2, cv2.LINE_8, hierarchy, 0)

    return dist_transform, markers, image
```

```python
# 加载图像
image = cv2.imread('images/coins.jpg')
original = image.copy()
dist_transform, markers, image = run_watershed(image)
```

绘制输入的硬币图像以及分割后的图像，并使用**matplotlib.pylab**绘制物体的轮廓：

```python
plt.figure(figsize=(12,8))
plt.subplot(221), plt.imshow(cv2.cvtColor(original, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('Original image', size=20)
plt.subplot(222), plt.imshow(dist_transform, cmap='Spectral')
plt.axis('off'), plt.title('Distance', size=20)
plt.subplot(223), plt.imshow(markers, cmap='coolwarm'), plt.axis('off')
plt.title('Segmentation Labels', size=20)
plt.subplot(224), plt.imshow(image), plt.axis('off')
plt.title('With Contours', size=20)
plt.tight_layout()
plt.show()
```

如果您运行上述代码片段，您应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_232_0.png)

## 使用SimpleITK的形态学分水岭

**形态学分水岭**算法是基本分水岭算法的扩展或修改。它通常涉及将**形态学操作**（使用称为**结构元素**的预定义形状来探测和变换图像结构的图像处理技术）与**分水岭**算法相结合，以改善分割结果（注意在上一节中，我们显式地、单独地使用了一些形态学操作，如**开运算**、**膨胀**，作为分水岭分割的**预处理**步骤）。它再次基于泛滥和分水岭线的概念，就像水流在地形中流动并汇集在盆地中一样。在图像处理中，灰度强度值被视为地形，并应用分水岭算法根据强度分割不同的区域。

现在，让我们在Python中使用**SimpleITK**实现形态学分水岭分割：

-   导入**SimpleITK**库并为了方便起见将其别名为**sitk**，以及其他所需的库。
-   将鲸鱼的输入图像作为灰度图像读取，我们将再次对此图像执行二值分割，但这次使用**SimpleITK的**分水岭实现。
-   使用**RescaleIntensityImageFilter()**重新缩放输入图像的强度值，应用此滤波器来归一化或调整输入图像的像素强度范围，使其在范围内，如下方代码片段所示：

```python
import SimpleITK as sitk
import numpy as np
import matplotlib.pylab as plt

img = sitk.ReadImage('images/whale.jpg', sitk.sitkFloat64)
rescale = sitk.RescaleIntensityImageFilter()
rescale.SetOutputMaximum(1.0)
img = rescale.Execute(img)
```

-   使用函数**GradientMagnitude()**计算输入图像的梯度幅值，作为**feature_img**。梯度幅值突出了强度变化的区域。
-   基于梯度幅值生成标记。在此示例中，识别出梯度幅值大于平均值的连通分量。
-   使用区域最小值（使用**RegionalMinima()**）作为后续分水岭分割中的标记，以定义初始泛滥点。
-   使用函数**ConnectedComponent()**来识别和标记与检测到的区域最小值相连的各个区域。
-   我们将使用3个额外点作为提示（绘制为洋红色像素在输入图像上），其中几个属于背景，其余一个属于前景物体，让我们在标记图像中指定相应像素的标签（值分别为1和2），如下方代码片段所示。
-   使用梯度幅值和标记应用形态学分水岭分割，使用函数**MorphologicalWatershedFromMarkers()**，该函数接受梯度和标记图像作为输入。
-   使用函数**LabelToRGB()**获取二值分割掩模图像。
-   使用函数**LabelOverlay()**将掩模叠加在输入图像上，并给定**不透明度**。

```python
feature_img = sitk.GradientMagnitude(img)
min_img = sitk.RegionalMinima(feature_img, backgroundValue=0,
                            foregroundValue=1.0, fullyConnected=False,
                            flatIsMinima=True)
marker_img = sitk.ConnectedComponent(min_img)
marker_img *= 0
marker_pts = {(10,10):1, (350,200):2, (500,300):1}
for pt, label in marker_pts.items():
    marker_img[pt] = label
ws = sitk.MorphologicalWatershedFromMarkers(feature_img, marker_img,
                                            markWatershedLine=True, fullyConnected=False)
labels = sitk.LabelToRGB(ws)
overlay = sitk.LabelOverlay(img, ws, opacity=0.001)
labels = rescale.Execute(labels)
overlay = rescale.Execute(overlay)
```

## 使用 opencv-python 进行 GrabCut 分割

**GrabCut** 是一种图像分割算法，它结合了图像聚类和**图割**技术来实现图像分割。该算法旨在自动将图像分割为前景和背景区域。GrabCut 是对基础**图割分割**的改进，因为它结合了数据驱动和用户提供的信息，以获得更好的分割结果。

以下是这些分割技术的简要概述：

- **图割分割：** 基础**图割分割**本质上是一种优化技术，它将图像分割表述为一个**能量最小化**问题。它构建一个图，其中像素是节点，边代表相邻像素之间的关系。目标是找到图中的一个割，使能量最小化，从而将图像分割成不同的区域。**能量函数**通常由两个主要项组成：**数据项**和**平滑项**。

  - **数据项**衡量为图像中每个像素分配特定标签（前景或背景）的成本或可能性。数学上，数据项可以表示为：

    $$D(X) = \sum_{i} D_i(X_i)$$

    这里，$X_i$ 是分配给像素 $i$ 的标签，$D_i(X_i)$ 是将标签 $X_i$ 分配给像素 $i$ 相关的数据成本。

  - **平滑项**（成对项）鼓励相邻像素具有相似的标签，以促进分割的空间一致性。它惩罚相邻像素之间标签的突变。这一项有助于平滑分割边界。数学上，平滑项可以表示为：

    $$S(X) = \sum_{(i,j) \in Nbd} S_{ij}(X_i, X_j)$$

    这里，$S_{ij}(X_i, X_j)$ 是与相邻像素 $i$ 和 $j$ 的标签相关的平滑成本。

  - 图割图像分割问题的**整体能量函数**是**数据项**和**平滑项**的组合：

    $$E(X) = D(X) + \lambda S(X)$$

    这里 $\lambda$ 是一个控制数据项和平滑项之间权衡的参数。优化过程的目标是找到使该能量函数最小化的标签 $X$。然后应用图割算法，如**最大流**/**最小割**算法，来高效地找到**最小化****能量**的最优划分或标签。

- **GrabCut 分割**：GrabCut 是一种交互式分割算法，它将用户输入与迭代优化过程相结合。用户在感兴趣的对象周围提供一个边界框，GrabCut 根据用户输入和图像数据迭代地优化分割。它采用具有图结构的图形模型来表示像素之间的关系，并结合用户涂鸦来指导分割。

  - 最初，像素被分类为：
    - 确定前景（由用户标记）
    - 确定背景（由用户标记）
    - 可能前景
    - 可能背景

  - 确定像素的约束被纳入最小化问题中，以固定它们的标签，确保它们在优化过程中不会被重新分配。

  - **高斯混合模型 (GMM)** 用于对前景和背景进行建模。使用输入的涂鸦（提示），GMM 学习估计**前景**和**背景**的**类条件分布**，即它估计 $P(x \mid foreground)$ 和 $P(x \mid background)$，其中 $x$ 是像素的颜色向量（例如 RGB 值）。

  - 构建一个图，其中：
    - 节点代表像素。
    - 添加两个额外的节点，**源**节点和**汇**节点。每个**前景**像素连接到**源**节点，每个**背景**像素连接到**汇**节点。

  - **能量函数**中的**数据项**对应于给定像素**类别**（**前景**或**背景**）时其**颜色**的**负对数似然**。

  - **平滑项**对应于一个先验，该先验通过倾向于为具有相似颜色的相邻像素分配相似的标签来鼓励空间一致性。

  - 连接像素到源/汇节点的边的**权重**由像素是前景/背景的（后验）概率定义。像素节点之间的边权重由边缘信息或像素相似性定义。如果像素颜色差异很大，它们之间的边将获得较低的权重。

  - 使用**最大流**/**最小割**（**最小割**）算法对图进行分割。它将图切割成两个分区，分离源节点和汇节点，找到使代价函数值最小的割。代价函数是所有被切割边的权重之和。切割后，所有连接到**源**节点的像素成为**前景**，连接到**汇**节点的像素成为**背景**。

  - 这种方法允许**交互式细化**——迭代修改涂鸦可以提高分割的准确性。

让我们从一张待分割的图像开始（例如，来自**伯克利分割数据集**的一朵花），并在感兴趣的对象周围提供一个矩形（**rect**），以提供**前景**提示。然后，**GrabCut** 算法将根据此用户输入迭代地优化分割。使用 **matplotlib.pylab** 中的 **imshow()** 函数显示生成的分割图像。

现在，让我们演示如何使用 **cv2.grabCut()** 函数来实现使用 **GrabCut** 算法的二值分割。**opencv-python** 中的该函数有几个参数来控制算法的行为。以下是主要参数的概述：

- **img**：输入图像（待分割）。
- **mask**：用于初始化和存储分割的掩码图像。它应该是一个与输入图像具有相同高度和宽度的二维数组。掩码通常初始化为零，用户提供**种子**点（矩形或点）来指示前景和背景的初始估计。
- **rect**：一个矩形，一个指定包含感兴趣对象的矩形的元组。元组格式为 **(x, y, width, height)**。此矩形用作**前景**的初始估计。
- **bgdModel** 和 **fgModel**：背景和前景模型。这些是算法内部使用的数组；它们在迭代优化过程中由函数更新。
- **iterCount**：GrabCut 算法将运行以优化分割的迭代次数。更多的迭代次数可能会导致更准确的分割（在以下代码片段中设置为）。
- **mode**：一个可选参数，指定操作模式。它可以取以下值之一：
    - **cv2.GC_INIT_WITH_RECT**：提供的矩形（**rect**）用作初始分割。
    - **cv2.GC_INIT_WITH_MASK**：提供的掩码（**mask**）用作初始分割。
    - 如果为 **None**，函数从内部计算的分割开始（可能不准确）。

绘制获得的图像。下图显示了分割后的输出图像以及输入图像。

```python
plt.figure(figsize=(20,10))
plt.subplot(131), plt.imshow(sitk.GetArrayFromImage(img), cmap='gray')
plt.axis('off')
for pt, label in marker_pts.items():
    plt.scatter(pt[0], pt[1], c=label, s=100, cmap='Spectral')
plt.title('input (with markers)', size=20)
plt.subplot(132), plt.imshow(255*sitk.GetArrayFromImage(labels))
plt.axis('off'), plt.title('segmented', size=20)
plt.subplot(133), plt.imshow(sitk.GetArrayFromImage(overlay))
plt.axis('off'), plt.title('overlayed', size=20)
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_235_0.png)

**图 3.17：** *使用 SimpleITK 进行形态学分水岭分割*

import numpy as np
import cv2
from matplotlib import pyplot as plt

orig = cv2.imread('images/gerbara.png')
img = np.copy(orig)
mask = np.zeros(img.shape[:2],np.uint8)

# 指定感兴趣对象周围的矩形区域 (x, y, 宽度, 高度)
rect = (25,20,400,280)
cv2.grabCut(img, mask, rect, None, None, 5, cv2.GC_INIT_WITH_RECT)

# 修改掩码以获得二值分割结果
mask = np.where((mask==2)|(mask==0),0,1).astype('uint8')
# 将掩码应用于原始图像
img = img * mask[:,:,np.newaxis]

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 7), sharex=True, sharey=True)
cv2.rectangle(orig, (rect[0], rect[1]), (rect[2], rect[3]), (255,0,0), 2)
ax1.imshow(cv2.cvtColor(orig, cv2.COLOR_BGR2RGB)), ax1.axis('off')
ax1.set_title('原始图像（带对象提示矩形）', size=15)
ax2.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB)), ax2.axis('off')
ax2.set_title('使用GrabCut分割的对象', size=15)
plt.tight_layout()
plt.show()

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_240_0.png)

**图 3.18：** *使用opencv-python进行交互式GrabCut分割*

## 使用scikit-image进行随机游走分割

**随机游走**图像分割利用图上随机游走的概念将图像划分为不同的区域。在这种方法中，图像中的每个像素被视为图中的一个节点，像素的强度值或特征决定了节点之间边的权重。随机游走算法随后模拟一个在图上移动的随机游走者，分割结果基于游走者到达不同区域的概率获得。

现在，让我们演示**scikit-image**对随机游走分割算法的实现。首先导入所需的Python库、模块和函数，如下所示：

```
from skimage.segmentation import random_walker
from skimage.io import imread
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.axes_grid1 import make_axes_locatable
```

**scikit-image**中的**random_walker**函数是**skimage.segmentation**模块的一部分。我们将使用此函数进行随机游走图像分割。以下是该函数关键参数的概述：

- **data**：要分割的输入图像（2D灰度图或3D多通道图像）。
- **markers**：与data形状相同的数组，其中标记指示分割区域。它应该是一个整数数组，不同的整数代表不同的区域。通常，你会设置某些像素作为标记（例如，背景和前景标记）来指导分割。
- **beta**：控制平滑项影响的参数。较高的beta值会导致更平滑的分割。根据图像的特性调整此参数。
- **mode**：指定更新规则，默认为**'bf'**（后向/前向），通常比其他更新规则更稳定。
- **channel_axis**：指定多通道图像的通道轴，即-1表示最后一个维度是通道维度。

让我们使用一张白马图像作为输入图像，我们的目标是从背景中分割出马（前景对象）：

- 马的图像被标注（涂鸦），红色和绿色涂鸦分别表示背景和前景区域。通过从空白图像开始，然后用不同的整数（例如1和2）标记相应的像素，创建了**标记**图像，如下列代码片段所示。
- 使用**random_walker()**函数获取分割图像的标签，以及函数为图像中每个像素预测的**前景**和**背景**概率，通过设置参数**return_full_prob=True**获得。

```
img = imread('images/horse.png')[..., :3]
mask = imread('images/mask_horse.png')
markers = np.zeros(img.shape[:2], dtype=np.uint8)
markers[(mask[..., 0] >= 200) & (mask[..., 1] <= 20) & (mask[..., 2] <= 20)] = 1
markers[(mask[..., 0] <= 20) & (mask[..., 1] >= 200) & (mask[..., 2] <= 20)] = 2

# 运行随机游走算法
labels = random_walker(img, markers, beta=1, mode='bf', channel_axis=-1)
labels_prob = random_walker(img, markers, beta=9, mode='bf', channel_axis=-1, return_full_prob=True)
```

- 使用以下代码片段绘制原始图像、分割轮廓、二值分割掩码和前景像素的概率。你应该会得到如下图所示的输出：

```
fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2, figsize=(20, 15), sharex=True, sharey=True)
ax1.imshow(mask, interpolation='nearest'), ax1.axis('off')
ax1.set_title('带标记的原始图像', size=30)
ax2.imshow(img, interpolation='nearest')
ax2.contour(labels, linewidths=5, colors='y'), ax2.axis('off')
ax2.set_title('分割轮廓', size=30)
ax3.imshow(labels,cmap='gray',interpolation='nearest'),
ax3.axis('off')
ax3.set_title('分割结果', size=30)
prob = ax4.imshow(labels_prob[1,...], cmap='Spectral', interpolation='nearest')
ax4.axis('off'), ax4.set_title('分割概率', size=30)
divider = make_axes_locatable(ax4)
cax = divider.new_vertical(size="5%", pad=0.5, pack_start=True)
fig.add_axes(cax)
fig.colorbar(prob, cax=cax, orientation="horizontal")
fig.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_243_0.png)

**图 3.19：** *使用scikit-image进行随机游走分割*

## 使用SimpleITK进行快速行进分割

**快速行进图像分割**是一种基于速度函数演化轮廓以高效分割对象边界的方法。它基于**快速行进方法（FMM）**，这是一种求解**程函方程**的数值技术。程函方程描述了波前或波阵面的演化，其演化方式取决于每一点的局部速度。数学上，程函方程表示为：

$$| \nabla T | = F$$

其中$T$是到达时间（波前到达某一点所需的时间），$| \nabla T |$是$T$的梯度幅值，$F$是速度函数。

在使用FMM进行图像分割的背景下，速度函数表示像素属于特定片段或区域的可能性或置信度。它指导波前的演化，速度较高的区域会更早被波前到达。FMM通过图像演化波前，根据从速度函数获得的信息为像素分配标签。

现在，让我们使用SimpleITK对该算法的实现，在图像上应用快速行进分割。

你需要遵循以下步骤：

1. 让我们首先导入所需的库，并使用以下代码片段定义要使用的函数的参数值：

```
import SimpleITK as sitk
import numpy as np
import matplotlib.pylab as plt

seed_position = (70, 170)
sigma = 0.25
alpha = -3.0
beta = 10.0
stopping_time = 100
```

2. 使用**SimpleITK**的**ReadImage()**函数读取输入的灰度图像。

3. 让我们首先对图像应用滤波器函数**CurvatureAnisotropicDiffusionImageFilter()**，该滤波器用于图像平滑或去噪。它应用各向异性扩散过程，该过程由局部图像结构引导，有助于在减少噪声的同时保留边缘和边界。该滤波器对于增强图像中结构的可见性特别有用。方法**Execute()**将滤波器应用于输入图像以获得平滑后的图像**smoothing_output**，如下列代码片段所示。

4. 接下来，对平滑后的图像应用滤波器函数**GradientMagnitudeRecursiveGaussianImageFilter()**。该滤波器使用递归高斯滤波器计算图像的梯度幅值。该滤波器通常用于强调边缘并突出不同强度级别之间的过渡。

5. 对梯度幅值图像应用**SigmoidImageFilter()**以进行对比度调整或增强特定强度范围。

6. 最后，对图像应用**FastMarchingImageFilter()**函数。**SimpleITK**中的**FastMarchingImageFilter**是该工具包分割模块的一部分，旨在使用**FMM**执行图像分割。你需要为滤波器提供种子点（使用函数**SetTrialPoints()**）。这些是波前将开始演化的初始点。滤波器将这些点设置为已知点，然后迭代更新它们周围的到达时间。

你可以设置其他参数，例如停止值（使用方法**SetStoppingValue()**），以确定波前演化何时应停止。随后你可以应用

**BinaryThresholdImageFilter()** 用于对输出图像进行阈值处理以创建二值图像，如图所示。使用 **plot_image()** 函数显示所有图像，如以下代码片段所示：

```python
def plot_image(img, title, img_type=np.float32):
    im = sitk.GetArrayViewFromImage(img).astype(img_type)
    im = im / im.max()
    plt.imshow(im), plt.axis('off'), plt.title(title, size=20)

input_image = sitk.ReadImage('images/Img_03_09.png', sitk.sitkFloat32)

smoothing = sitk.CurvatureAnisotropicDiffusionImageFilter()
smoothing.SetTimeStep(0.125)
smoothing.SetNumberOfIterations(5)
smoothing.SetConductanceParameter(9.0)
smoothing_output = smoothing.Execute(input_image)

gradient_magnitude = sitk.GradientMagnitudeRecursiveGaussianImageFilter()
gradient_magnitude.SetSigma(sigma)
gradient_magnitude_output = gradient_magnitude.Execute(smoothing_output)
rescale = sitk.RescaleIntensityImageFilter()
gradient_magnitude_output = rescale.Execute(gradient_magnitude_output)

sigmoid = sitk.SigmoidImageFilter()
sigmoid.SetOutputMinimum(0.0)
sigmoid.SetOutputMaximum(255)
sigmoid.SetAlpha(alpha)
sigmoid.SetBeta(beta)
sigmoid_output = sigmoid.Execute(gradient_magnitude_output)

seed_value = 0
fast_marching = sitk.FastMarchingImageFilter()
trialPoint = (seed_position[0], seed_position[1], seed_value)
fast_marching.AddTrialPoint(trialPoint)
fast_marching.SetStoppingValue(stopping_time)
fast_marching_output = fast_marching.Execute(sigmoid_output)

thresholder = sitk.BinaryThresholdImageFilter()
thresholder.SetLowerThreshold(0)
thresholder.SetUpperThreshold(255)
thresholder.SetOutsideValue(0)
thresholder.SetInsideValue(1)
output_image = thresholder.Execute(fast_marching_output)

plt.figure(figsize=(20,15))
plt.gray()
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(231), plot_image(input_image, 'input')
plt.subplot(232), plot_image(smoothing_output, 'smoothed')
plt.subplot(233)
plot_image(gradient_magnitude_output, 'gradient', np.uint8)
plt.subplot(234), plot_image(sigmoid_output, 'sigmoid output')
plt.subplot(235)
plot_image(fast_marching_output, 'segmented (FastMarching)')
plt.subplot(236), plot_image(output_image, 'segmented (binarized)')
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_247_0.png)

**图 3.20：** *使用 SimpleITK 进行快速行进图像分割*

## 使用 scikit-image 进行 SLIC/NCut 分割

在本节中，你将学习更多分割算法，例如基于**超像素（SLIC）**和基于**归一化割（NCut）**的算法。我们将演示如何分别使用 **skimage.segmentation** 和 **skimage.graph** 模块函数来使用这些算法分割图像。

### SLIC 分割

SLIC 是一种在计算机视觉和图像处理中使用的**超像素分割**算法。SLIC 的目标是将像素分组为感知上有意义且空间上紧凑的区域，称为**超像素**。超像素本质上是共享相似颜色和纹理特征的连续像素集合。SLIC 对于将图像分割成具有相似颜色和纹理的区域特别有用。它是 k-means 聚类在空间局部化方式上的扩展。

以下是 SLIC 分割工作原理的简要概述：

- **初始化：** 算法首先采样一组初始聚类中心，这些中心在图像中规则分布。这些初始聚类中心是根据图像强度和空间邻近度的组合确定的。
- **将像素分配给超像素：** 然后，每个像素被分配到 5D 空间中最近的聚类中心，该空间由颜色信息（通常在 RGB 或 LAB 颜色空间中）和空间信息（x, y 坐标）组成。此分配通过考虑像素与聚类中心的颜色相似性和空间邻近性来完成。
- **更新聚类中心：** 初始分配后，通过计算分配给每个聚类的所有像素的平均颜色和位置来更新聚类中心。此步骤有助于细化超像素边界。
- **迭代：** 步骤 2 和 3 迭代重复，直到收敛。当聚类中心和分配在迭代之间没有显著变化时，过程收敛。
- **紧凑性约束：** SLIC 包含一个紧凑性约束，以确保生成的超像素在空间上是紧凑的。这是通过基于 5D 空间中的欧几里得距离惩罚像素与其分配的聚类中心之间的距离来实现的。

该算法的参数包括所需的超像素数量和一个权重因子，该因子控制分配步骤中颜色相似性和空间邻近性之间的权衡。通过调整这些参数，用户可以控制 SLIC 生成的超像素的大小和规则性。SLIC 方法以其在生成视觉上有意义的超像素方面的效率和有效性而闻名。

### 归一化割

使用 **NCut** 进行图像分割是一种旨在根据像素之间的相似性将图像划分为连贯区域的技术。**归一化割**是一种基于图的方法，它考虑了同一段内的相似性以及不同段之间的差异性。

在 Ncut 分割中要最小化的目标函数被定义为平衡簇内高相似性和簇间低相似性的愿望。目标是找到图（代表图像或数据）的一个划分，使归一化割值最小化。

**Ncut** 分割的**目标**函数通常表示如下：

$$NCut(A, B) = \frac{assoc(A, V)}{cut(A, B)} + \frac{assoc(B, V)}{cut(A, B)}$$

其中我们有：

- *cut(A, B)*：簇 $A$ 和 $B$ 之间的割，表示连接 $A$ 中节点到 $B$ 中节点的边的权重之和。
- *assoc(A, V)*：簇 $A$ 与所有顶点 $V$ 的关联，表示连接到 **A** 中节点的边的权重之和。
- **V**：图中所有顶点的集合。

目标是将图划分为不重叠的簇 **A** 和 **B**，使得它们之间的割最小化，同时考虑簇的大小。除以关联项对割值进行归一化，使其独立于簇的大小。

总体目标是找到具有高内部相似性和低外部相似性的簇。分割算法通过解决一个最小化归一化割值的优化问题来实现这一点。在实践中，这通常使用谱方法实现，其中某个矩阵（通常是**图拉普拉斯矩阵**）的特征向量用于表示簇。算法寻求找到满足这些约束并最小化归一化割值的最优划分，从而实现图像的有意义分割。它还惩罚不平衡的划分，阻止其中一个段明显小于另一个段的解决方案。

现在，让我们演示如何使用上述算法的 **scikit-image** 实现来分割包含苹果和橙子的输入图像：

- 我们将使用函数 **segmentation.slic()** 来使用 **SLIC** 分割输入图像。函数的参数 **n_segments** 决定要创建的大致段数，而 **compactness** 控制分割中颜色相似性和空间邻近性之间的平衡。

- 函数 **graph.rag_mean_color()** 是用于图像分割的**区域邻接图**（**RAG**）分析的一部分。RAG 是一种图表示，其中节点对应于图像区域（超像素或段），边连接相邻区域。**rag_mean_color()** 函数专门计算 RAG 中每个区域的平均颜色。该函数返回一个字典，其中键是区域标签，值是平均颜色。

- 使用函数 **graph.cut_normalized()** 通过 **NCut** 算法对图像进行分割。
- 让我们使用以下代码片段绘制原始输入图像以及分割后的图像：

```python
import skimage
print(skimage.__version__)
# 0.21.0

from skimage import graph, segmentation, color
from skimage.io import imread
from matplotlib import pyplot as plt

img = imread('images/apples_oranges.png')[..., :3]
labels_slic = segmentation.slic(img, compactness=30, n_segments=400)
out_slic = color.label2rgb(labels_slic, img, kind='avg')

g = graph.rag_mean_color(img, labels_slic, mode='similarity')
labels_ncut = graph.cut_normalized(labels_slic, g)
out_ncut = color.label2rgb(labels_ncut, img, kind='avg')

fig, ax = plt.subplots(nrows=2, ncols=2, sharex=True, sharey=True,
                       figsize=(20, 15))
ax[0,0].imshow(img), ax[0,0].set_title('Original image', size=20)
ax[0,0].set_axis_off()
ax[0,1].imshow(out_slic)
ax[0,1].set_title('With SLIC superpixelation', size=20)
ax[1,0].set_axis_off(), ax[1,0].imshow(out_ncut)
ax[1,0].set_title('With Normalized-Cut', size=20)
ax[0,1].set_axis_off(), ax[1,1].set_axis_off()
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_252_0.png)

图 3.21：使用 scikit-image 进行 SLIC/NCut 分割

## RAG 合并

RAG 合并是一种用于图像分割的技术，其目标是将图像划分为有意义的区域。RAG 合并涉及构建图像的图表示，其中节点对应于图像区域，边表示区域之间的邻接关系。然后应用合并过程，根据某些标准迭代地合并相似区域。以下是 RAG 合并涉及步骤的基本概述：

- **区域生长**：从图像的初始过分割开始。这可以通过区域生长或超像素算法等技术实现。为每个像素或区域分配一个唯一的标签。
- **构建区域邻接图**：创建一个图，其中每个节点对应一个区域，边连接相邻区域。边的权重可以根据区域之间的相似性度量来定义。该度量可以考虑颜色、纹理或其他特征。
- **迭代合并**：遍历 RAG 的边，并合并满足特定条件的区域。合并标准可以根据相似性度量和阈值来定义。例如，如果相邻区域的颜色相似度高于某个阈值，则合并它们。
- **更新 RAG**：合并后，通过移除合并区域之间的边并为合并区域添加新边来更新 RAG。
- **重复合并**：重复合并过程，直到无法再进行合并或达到预定义的条件。

以下代码片段使用函数 **graph.cut_threshold()** 来合并权重小于阈值（例如，以下代码片段中的 50）的区域。给定图像的标签及其 RAG，该函数通过合并节点间权重小于给定阈值的区域来输出新标签，如以下代码片段所示：

```python
img = io.imread('images/bird.png')[..., :3]

labels_slic = segmentation.slic(img, compactness=30, n_segments=400)
out_slic = color.label2rgb(labels_slic, img, kind='avg')

g = graph.rag_mean_color(img, labels_slic)
labels_rag = graph.cut_threshold(labels_slic, g, 50)
out_rag = color.label2rgb(labels_rag, img, kind='avg')

fig, ax = plt.subplots(nrows=2, ncols=2, sharex=True, sharey=True,
                       figsize=(15, 12))
fig.subplots_adjust(0,0,1,0.95,0.05,0.05)
ax = ax.ravel()
ax[0].imshow(img), ax[0].set_title('Original image', size=20)
ax[1].imshow(segmentation.mark_boundaries(img, labels_slic, color=(0,0,0)))
ax[1].set_title('With SLIC (boundaries marked)', size=20)
ax[2].imshow(out_slic), ax[2].set_title('With SLIC', size=20)
ax[3].imshow(segmentation.mark_boundaries(out_rag, labels_rag,
                                           color=(0,0,0)))
ax[3].set_title('With SLIC + RAG merging', size=20)

for a in ax:
    a.axis('off')

plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_254_0.png)

**图 3.22：** *使用 scikit-image 进行 SLIC 分割/RAG 合并*

## 结论

在本章中，我们探索了广泛的图像分割技术，深入研究了图像处理的复杂性。我们已经了解了 Canny 和 LoG 等边缘检测算法，这些算法可用于基于边缘的分割。我们的主要关注点是基于区域和基于机器学习的分割技术。

我们理解了灰度级和位平面切片的基础概念，阐明了图像中强度级别的重要性。灰度级切片成为一种强大的工具，特别是在应用于感兴趣区域以增强对比度时。

接下来，我们演示了图像二值化，使用 Python 库 scikit-image、SimpleITK 和 opencv-python 采用阈值技术。我们探讨了全局和局部阈值方法，以及最大熵和自适应阈值等高级方法。

本章进一步全面探讨了分割技术，包括基于马氏距离的聚类、k-means 与谱聚类、MeanShift 分割、分水岭分割、GrabCut 分割、RandomWalk 分割和快速行进图像分割。

我们对分割的探索继续深入到 SLIC、NCut 算法和 RAG 合并。本章涵盖的多样化技术为读者提供了图像分割和增强的综合工具包，为跨各种领域的创新应用铺平了道路。

在下一章中，我们将了解深度学习模型的一些高级应用，介绍使用 Detectron2 的语义/全景分割、使用 DeeplabV3 的背景操作以及使用 H2O 自编码器的异常值检测。

## 关键术语

自编码器，MeanShift，分水岭，主动轮廓，阈值处理，马氏距离，GMM

## 问题

1. 使用 `skimage.filters` 模块中的函数 `threshold_local()`，使用几种不同的算法（例如，**mean**、**median**、**niblack** 等）对来自 `skimage.data` 的 **cameraman** 输入图像获取局部二值阈值图像（基于局部像素邻域）。你应该得到如下图所示的图形（例如，块大小为 25）：

### 使用 scikit-image 进行局部阈值处理

![](img/17b0637b2571b87cf33e7a49631647a1_256_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_3.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_4.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_5.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_6.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_7.png)

![](img/17b0637b2571b87cf33e7a49631647a1_256_8.png)

图 3.23：使用 scikit-image 进行局部阈值处理

改变块大小以观察对获得的输出二值图像的影响。

2. 使用 SimpleITK 进行**主动轮廓** **分割**：主动轮廓模型，也称为 **snake**，是一种流行的图像分割方法。其基本思想是在图像内演化一条曲线，以找到分隔不同感兴趣区域的边界。使用 SimpleITK 中的函数 `GeodesicActiveContourLevelSetImageFilter()` 来实现主动轮廓。例如，使用以下输入玫瑰图像，你应该得到如下图所示的分割输出：

![](img/17b0637b2571b87cf33e7a49631647a1_257_0.png)

**图 3.24：** *使用主动轮廓进行分割*

## 参考文献

1. https://www.csd.uoc.gr/~tziritas/papers/segmentSpringer.pdf
2. https://www.iro.umontreal.ca/~mignotte/IFT6150/Articles/SLIC_Superpixels.pdf
3. https://dl.acm.org/doi/pdf/10.1145/1015706.1015720
4. https://people.eecs.berkeley.edu/~malik/papers/SM-ncut.pdf
5. http://vision.cse.psu.edu/people/chenpingY/paper/grady2006random.pdf
6. https://arxiv.org/pdf/1706.05587v3.pdf
7. https://www.youtube.com/watch?v=_HMyj_BIMoI
8. https://www.youtube.com/watch?v=DIODZIwwTK8
9. https://www.youtube.com/watch?v=seJ2jFvVGis
10. https://www.youtube.com/watch?v=PdAXkJObKGA

# 第四章
更多图像分割技术

### 引言

正如*第三章，图像分割*中所讨论的，图像分割是图像处理和计算机视觉中的一项基本任务，它涉及将图像划分为有意义的区域或片段，通常是为了简化分析或提取特定的感兴趣对象。分割的重要性在于它能够实现对视觉数据的更深入理解和交互，为从医学成像到自动驾驶等众多应用奠定了基础。随着**机器学习**（ML）和**深度学习**（DL）工具的日益普及，图像分割已从简单的基于规则的方法演变为高度复杂、数据驱动的方法，能够达到类似人类的准确性。

本章探讨了多种图像分割技术，展示了如何使用现代ML和DL框架进行实际实现。它首先介绍了传统方法，例如使用scikit-learn进行皮肤分割的**二元分类**，以及使用scikit-image的**连通组件标记**，演示了如何将基础技术应用于更简单的分割问题。接着，深入探讨了使用opencv-python中的**GMM**（高斯混合模型）进行视频中的动态**前景-背景分离**，展示了一种用于时间分割的概率方法。

本章随后过渡到更先进的基于DL的方法，首先是**语义分割**，它为图像中的每个像素分配类别标签。探讨了两个强大的框架：使用预训练**DeepLabV3+ XCeptionNet**模型的tensorflow，以及与预训练的caffe **高效神经网络（ENet）**模型配对的opencv-python。在此基础上，使用*Facebook*的**Detectron2**框架演示了**全景分割**——一种结合语义分割和实例分割的综合方法。

除了分割，本章还重点介绍了实际应用，例如使用**DeepLabV3+**模型对图像和视频进行**模糊和更改背景**，以及使用H2O的自编码器进行**异常检测**以识别异常图像。每一节都旨在指导读者完成实现，同时强调所介绍方法的实际权衡和用例。

### 结构

本章涵盖以下主题：

- 使用scikit-learn的二元分类器进行人体皮肤分割
- 使用scikit-image通过标记连通组件进行分割
- 使用opencv-python中的GMM进行视频中的前景-背景分离
- 使用DeepLabV3+和ENet进行语义分割
- 使用深度学习模型Detectron2进行全景分割
- 使用DeepLabV3模糊和更改图像及视频背景
- 使用H2O的自编码器进行异常检测

### 目标

在本章结束时，读者将对传统机器学习和基于深度学习的分割技术有更深入的理解，并具备在现实场景中应对各种分割挑战的知识。你将学习如何使用**scikit-learn**的二元分类器实现图像分割，如何使用**scikit-image**标记连通组件，以及如何使用**opencv-python**分离前景/背景。读者还将学习如何使用**tensorflow/caffe**和**opencv-python**的预训练深度学习模型进行**语义/全景**分割、图像背景修改，以及使用**H2O**库进行异常图像检测。

## 使用scikit-learn的二元分类器进行人体皮肤分割

在本节中，我们的目标是使用**监督机器学习**模型，即**二元分类器**，将人体皮肤作为前景对象从图像中分割出来。该分类器经过训练以区分两个类别（类）：**皮肤**和**非皮肤**。这在各种应用中都很有用，例如识别皮肤病、检测异常、评估护肤品的有效性，或协助内容审核任务（如色情检测）。以下是构建皮肤检测分类器需要遵循的步骤：

1.  **准备训练数据集**：从**UCI机器学习库**（https://archive.ics.uci.edu/dataset/229/skin+segmentation）获取皮肤分割数据集。该数据集包含**正**例和**负**例（即一组RGB像素值及其标签，指示它们是否对应于**人体皮肤**）。

2.  该数据集是通过从不同年龄段（年轻、中年、老年）、地区和性别的面部图像中随机采样R、G和B值收集的。该数据集的维度为245057 x 4，前三列是B、G、R值（分别对应变量x1、x2和x3），第四列是类别标签（**决策变量** y，其中y=1为正例，即**皮肤**样本，y=2为**非皮肤**样本）。下表*表4.1*显示了数据集中样本的大小：

| 总学习样本大小 | 皮肤样本大小 | 非皮肤样本大小 |
|---|---|---|
| 245057 | 50859 | 194198 |

**表4.1：** *数据集中样本的大小*

3.  我们将使用**YCbCr**颜色空间而不是RGB，因为它使用线性变换将RGB值中的**亮度**（明度）与**色度**（颜色信息）分离（从而减少光照变化的影响）。然后，我们将在给定的数据集上训练几个二元分类器，但仅使用色度通道。

4.  让我们从导入所需的库和库**scikit-learn**中对应于二元分类器模型的Python类开始。接下来，加载数据集并将其从**RGB**转换为**YCbCr**颜色空间。我们将仅使用**Cb**和**Cr**通道作为特征来预测标签**皮肤**；因此，删除所有其他列，如以下代码片段所示。此数据集将作为待训练分类器模型的训练数据集：

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.tree import DecisionTreeClassifier
from sklearn.naive_bayes import GaussianNB
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.neighbors import KNeighborsClassifier
from skimage.io import imread
from skimage.color import rgb2ycbcr, gray2rgb
```

```python
df = pd.read_csv('images/Skin_NonSkin.txt', header=None,
                  delim_whitespace=True)
df.columns = ['B', 'G', 'R', 'skin']
df.skin[df.skin == 2] = 0
df['Cb'] = np.round(128 -.168736*df.R -.331364*df.G + .5*df.B) \
           .astype(int)
df['Cr'] = np.round(128 +.5*df.R - .418688*df.G -.081312*df.B) \
           .astype(int)
df.drop(['B','G','R'], axis=1, inplace=True)
df.drop_duplicates(inplace=True)
df.head()
```

参考下图，显示了与**皮肤**对应的前几个像素值（RGB-YCbCr颜色空间转换后）：

| skin | Cb | Cr |
|---|---|---|
| 0 | 1 | 116 | 148 |
| 14 | 1 | 117 | 149 |
| 45 | 1 | 116 | 149 |
| 47 | 1 | 115 | 149 |
| 61 | 1 | 114 | 149 |

**图4.1：** YCbCr颜色空间中的皮肤颜色像素

5.  我们将使用以下监督机器学习模型作为二元分类器。以下是模型的简要描述：

    a. **梯度提升：** 一种**集成学习**模型，它结合了多个弱学习器（通常是决策树）的预测来创建一个强学习器。它按顺序构建树，每棵树都纠正前一棵树的错误。
    b. **决策树：** 一种监督机器学习该模型可用于分类和回归任务。其工作原理是基于特征递归地分割数据集，形成树状结构。每个内部节点代表基于某个特征的决策，每个叶节点代表输出或类别标签。决策树具有可解释性，能够处理数值型和分类型数据。

c. **高斯朴素贝叶斯**：一种基于贝叶斯定理的概率（生成式）分类模型。它（朴素地）假设在给定**类别**标签的条件下，特征是**条件独立**的，并且每个特征的分布是高斯（正态）分布。尽管其简单且基于朴素假设，但在实践中通常表现良好，尤其适用于连续数据。

d. **k近邻（kNN）**：一种简单直观的**基于实例的学习**模型，用于分类和回归。在kNN中，一个对象通过其k个最近邻的多数类别进行分类，其中k是用户定义的参数。其工作原理是特征空间中相似的实例应具有相似的输出值。k的选择影响模型中**偏差**与**方差**之间的**权衡**。

6. 使用**scikit-learn**实现的二元分类器模型。实例化对应每个模型类的对象，并使用**fit()**方法在训练数据集上训练每个模型，如以下代码片段所示：

```
Xy = df.values
X = Xy[:, 1:]
y = Xy[:, 0]

models = (GradientBoostingClassifier(n_estimators=1000,
            max_leaf_nodes=4, max_depth=None,
            random_state=2, min_samples_split=5),
          DecisionTreeClassifier(random_state=0),
          GaussianNB(),
          KNeighborsClassifier(5))
```

```
models = [clf.fit(X, y) for clf in models]
```

7. 训练完成后，我们的模型即可用于预测。要预测图像中的像素是皮肤像素还是非皮肤像素，对于上述每个模型：
    a. 我们需要将像素的**RGB**值转换为**YCbCr**。
    b. 将像素的YCbCr值作为输入传递给模型。
    c. 模型将预测类别标签（使用**predict()**方法，该方法在下一个代码片段的**plot_contours()**函数中调用）。

8. 为**Cb**和**Cr**创建一个值的**网格**，并为每个像素绘制给定Cb、Cr值的预测值（**皮肤**或**非皮肤**）的散点图。将训练数据点叠加绘制在上方。从*图4.2*可以看出，红色小区域表示预测为**皮肤**的像素，同时观察到不同分类器在许多像素上的预测存在差异。

```
def make_meshgrid(x, y, h=.02):
    x_min, x_max = x.min() - 1, x.max() + 1
    y_min, y_max = y.min() - 1, y.max() + 1
    xx, yy = np.meshgrid(np.arange(x_min, x_max, h),
                         np.arange(y_min, y_max, h))
    return xx, yy
def plot_contours(ax, clf, xx, yy, **params):
    Z = clf.predict(np.c_[xx.ravel(), yy.ravel()])
    Z = Z.reshape(xx.shape)
    out = ax.contourf(xx, yy, Z, **params)
    return out
```

```
# Set-up 2x2 grid for plotting.
fig, sub = plt.subplots(2, 2, figsize=(20,20))
plt.subplots_adjust(left=0, right=1, bottom=0, top=0.9,
                    wspace=0.05, hspace=0.08)

X0, X1 = X[:, 0], X[:, 1]
xx, yy = make_meshgrid(X0, X1, h=1)

# title for the plots
titles = ('GradientBoosting',
          'DecisionTree',
          'Gaussian Naive Bayes',
          'kNearestNeighbor')
```

```
for clf, title, ax in zip(models, titles, sub.flatten()):
    ax.scatter(X0, X1, c=y, cmap=plt.cm.coolwarm, s=5)
    plot_contours(ax, clf, xx, yy, cmap=plt.cm.coolwarm, alpha=0.8)
    ax.set_xlim(xx.min(), xx.max())
    ax.set_ylim(yy.min(), yy.max())
    ax.set_xlabel('Cb', size=20)
    ax.set_ylabel('Cr', size=20)
    ax.set_xticks(())
    ax.set_yticks(())
    ax.set_title(title, size=20)

plt.suptitle('Decision Boundaries with different Classifiers',
             size=30)
plt.show()
```

如果运行上述代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_266_0.png)

**图4.2：** 可视化用于预测皮肤/非皮肤像素的二元分类器的决策边界

9. 接下来，加载要分割的输入图像（包含人脸/皮肤），将其转换为YCbCr颜色空间，并预测像素的标签为**皮肤**（1）或**非皮肤**（0）。

10. 对于每个二元分类器，**遮罩**掉预测为**非皮肤**的像素，并获得最终的分割结果，如以下代码片段所示：

```
image = imread('images/players.png')[..., :3]
proc_image = np.reshape(rgb2ycbcr(image), (-1, 3))

fig, sub = plt.subplots(2, 2, figsize=(20,15))
plt.subplots_adjust(left=0, right=1, bottom=0, top=0.95,
                   wspace=0.05, hspace=0.08)

for clf, title, ax in zip(models, titles, sub.flatten()):
    print(title)
```

```
# GradientBoosting/DecisionTree/GaussianNB/kNearestNeighbor
skin = clf.predict(proc_image[..., 1:])
skin = skin.reshape(image.shape[0], image.shape[1])
result = np.bitwise_and(gray2rgb(255*skin).astype(np.uint8),
                        image)

ax.imshow(result), ax.axis('off')
ax.set_title('Skin Detected and Segmented with ' + title,
             size=20)

plt.show()
```

如果运行上述代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_267_0.png)

**图4.3：** 使用二元分类器进行图像中的人体皮肤检测

## 使用scikit-image通过标记连通分量进行分割

在本节中，我们将学习如何通过在**阈值化**的二值图像中寻找**连通分量**来分割图像。连通分量是一组具有相同标签或强度值的相连像素。可以使用多种算法进行连通分量标记，例如：

- **两遍算法**：第一遍为连通分量分配临时标签。第二遍解决标签等价关系并分配最终标签。
- **并查集算法**：也称为不相交集数据结构，它能高效地跟踪连通分量并合并等价标签。

让我们使用**scikit-image.measure**模块的**label()**函数，通过连通分量标记算法来分割图像。首先导入所需的库和函数。以下是需要遵循的步骤：

1. 读取一张陆地图像（来自卫星）作为输入，并使用**skimage.color.rgb2gray()**函数将其转换为灰度图。
2. 应用**Otsu**阈值化以获得二值图像。使用**形态学闭运算**（使用函数**skimage.morphology.closing()**）来闭合区域中的小孔或间隙，平滑对象边界，并连接附近有小间隔的区域（如果有的话）。这对于预处理二值图像和改善对象分割特别有用。
3. 使用函数**clear_border()**移除与图像边框相连的伪影。
4. 使用函数**skimage.measure.label()**标记图像区域，该函数专为二值图像中的连通分量标记设计。它为输入二值图像中的每个连通分量分配一个唯一的标签。**label()**函数接受一个二值图像作为输入，其中像素被分类为**前景**（1）或**背景**（0）。**connectivity**参数定义应考虑哪些像素邻居（例如，使用值2表示**8连通**，使用值1表示**4连通**）。
5. 从以下代码片段可以看出，它找到了1482个区域。绘制输入图像，并使用函数**skimage.color.label2rgb()**将标签叠加在图像上。
6. 使用**skimage.measure.regionprops()**函数遍历找到的区域，并在足够大的区域（例如，**region.area >= 100**）周围绘制矩形。

```
from skimage.filters import threshold_otsu
from skimage.segmentation import clear_border
from skimage.measure import label, regionprops
from skimage.morphology import closing, square
from skimage.color import label2rgb, rgb2gray
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

image = (255*rgb2gray(imread('images/land.png')[..., :3]))
                .astype(np.uint8)

thresh = threshold_otsu(image)
bw = closing(image > thresh, square(3))
cleared = clear_border(bw)

label_image = label(cleared, connectivity=2)
image_label_overlay = label2rgb(label_image, image=image)
print(np.max(label_image))
# 1482

fig, ax = plt.subplots(figsize=(20, 10))
ax.imshow(image_label_overlay, cmap='jet')

for region in regionprops(label_image):
    # take regions with large enough areas
    if region.area >= 100: # and region.area <= 80000:
        # draw rectangle around segmented regions
        minr, minc, maxr, maxc = region.bbox
```

rect = mpatches.Rectangle((minc, minr), maxc-minc, maxr-minr,
                        fill=False, edgecolor='yellow',
                        linewidth=2)
ax.add_patch(rect)

ax.set_axis_off()
plt.tight_layout()
plt.show()

如果你运行前面的代码片段，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_270_0.png)

**图 4.4：** *通过标记连通分量进行分割*

7.  默认情况下，**skimage.measure.label()** 函数将二值图像中值为0的像素视为**背景**像素。你可以通过传递**background**参数的值来覆盖此默认行为（例如，**background=1** 将把值为1的像素视为背景）。
8.  使用学校建筑的输入图像，通过改变二值化的**阈值**、**背景**值以及**matplotlib.pylab.imshow()** 的颜色图（**cmap**），获得不同的分割结果。你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_271_0.png)

图 4.5：通过连通分量标记获得的分割区域着色

## 使用 opencv-python 中的 GMM 进行视频中的前景-背景分离

**背景减除**是计算机视觉中用于将视频流或图像序列中的**前景**（运动物体）与**背景**分离的一种技术。**OpenCV** 提供了多种背景减除算法，其中一种常用的方法是函数 **createBackgroundSubtractorMOG2()**，它实现了一种基于高斯混合模型的背景/前景分割算法。**GMM** 是一种用于表示多个高斯分布混合的概率模型。

在本节中，我们将使用 **opencv-python** 函数 **createBackgroundSubtractorMOG2()** 来演示视频帧中的背景减除。以下是需要遵循的步骤：

1.  让我们从导入所需的库开始实现。
2.  使用 **cv2.VideoCapture()** 读取输入视频流（这里，我们将使用一段学生在走廊走向摄像头的视频）。
3.  使用函数 **cv2.createBackgroundSubtractorMOG2()** 实例化一个 **GMM** 背景减除器对象。该函数接受以下参数：
    a. **history**：用于构建背景模型的先前帧数。较高的值赋予算法更长的记忆，但可能适应变化的速度较慢。默认值为500。
    b. **varThreshold**：像素与模型之间平方**马氏距离**的阈值，用于判断像素是否被背景模型很好地描述。较低的值使算法对变化更敏感。默认值为16（以下代码片段使用值32，并尝试此参数的不同值）。
    c. **detectShadows**：如果为 **True**，算法会检测阴影并在前景掩码中标记它们。默认值为 **True**。
4.  背景减除器维护一个内部的背景模型，对于每个传入的帧，它会将像素值与此模型进行比较。与背景模型显著偏离的像素被视为前景。**detectShadows** 参数有助于区分阴影和实际的前景物体。
5.  在循环中处理每一帧或图像，应用 **GMM** 背景减除器（使用 **apply()** 方法），以获得**前景掩码**。*图 4.6* 显示了为视频中几个不同帧计算的前景掩码。请参考以下代码片段：

```python
import numpy as np
import cv2
import matplotlib.pylab as plt

cap = cv2.VideoCapture('images/Vid_03_01.mp4')
foreground_background = cv2.createBackgroundSubtractorMOG2(
    history=500, varThreshold=32,
    detectShadows=False)
count = 1
while True:
    _, frame = cap.read()
    if frame is None:
        break
    frame = frame.astype(np.uint8)
    foreground_mask = foreground_background.apply(frame)
    foreground_mask = foreground_mask.astype(np.uint8)
    if count in [50, 100, 170]:
        plt.subplot(121)
        plt.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
        plt.axis('off'), plt.title('Original image', size=20)
        plt.subplot(122), plt.imshow(foreground_mask), plt.axis('off')
        plt.title('Motion-based Segmentation with MOG Background'
                  ' Subtraction', size=20)
        plt.suptitle('Frame: ' + str(count), size=30)
        plt.tight_layout()
        plt.show()
    count += 1
cap.release()
```

如果你运行前面的代码片段，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_274_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_274_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_274_2.png)

图 4.6：使用 opencv-python 进行视频中的前景-背景分离

## 使用 DeepLabV3+ 和 ENet 进行语义分割

语义分割是一项计算机视觉任务，旨在将图像中的每个像素分类到**预定义的类别**中，例如**道路**、**行人**、**汽车**等。它被称为**语义**分割，是因为它根据每个像素所代表的物体为其分配含义（即类别标签）。与检测和定位图像中物体的目标检测不同，**语义分割**通过为每个像素分配类别标签，提供了对场景更详细的理解。在本节中，你将学习如何使用几个流行的**预训练**神经网络模型（即 **XCeptionNet** 和 **ENet**）来执行图像的语义分割。

### 使用 TensorFlow 中预训练的 DeepLabV3+ XCeptionNet 模型

**DeepLabV3+** 与 **XceptionNet** 结合是一种语义分割模型，它将 DeepLabV3+ 架构与 XceptionNet 骨干网络相结合。该模型专为像素级分割任务设计，其目标是将图像中的每个像素分类到特定的物体类别中。DeepLabV3+ 是 DeepLabV3 模型的扩展，而 XceptionNet 骨干网络的加入增强了其性能。

以下是关键组件的分解：

- **DeepLabV3+ 架构**：DeepLabV3+ 是 Google 为语义分割任务开发的 DeepLab 架构的演进版本。它包含几个关键特性，包括**空洞**（扩张）卷积、**空洞空间金字塔池化**（ASPP）和解码器模块。这些特性有助于捕获多尺度上下文信息，并提高模型在图像中分割物体的能力。
- **XceptionNet 骨干网络**：XCeptionNet 是一种基于深度可分离卷积的深度神经网络架构。它以其高效性而闻名，并被用作各种计算机视觉任务的骨干网络。在 DeepLabV3+ 的背景下，XceptionNet 作为特征提取器，从输入图像中捕获层次化特征。
- **空洞卷积和 ASPP**：空洞卷积，也称为扩张卷积，在 DeepLabV3+ 中用于在不降低空间分辨率的情况下捕获多尺度信息。ASPP 模块通过并行使用多个空洞卷积率来进一步增强此能力，以在不同空间尺度上捕获信息。
- **解码器模块：** DeepLabV3+ 中的解码器模块负责细化分割输出。它将特征上采样到原始图像分辨率，并将其与早期层的特征相结合，以提高定位精度。

**XceptionNet**，全称 **Extreme Inception**，是一种深度神经网络架构，由 **Keras** 深度学习库的创建者提出。XceptionNet 是一种深度**卷积神经网络**（CNN）架构，常用于计算机视觉和图像处理任务，包括语义分割。下图展示了 XCeptionNet 架构的示意图（摘自相应论文）：

## XceptionNet 架构

![](img/17b0637b2571b87cf33e7a49631647a1_277_0.png)

**图 4.7：** *XceptionNet 架构*
**来源：** [https://arxiv.org/pdf/1610.02357.pdf](https://arxiv.org/pdf/1610.02357.pdf)

如*图 4.7*所示，以下是 XceptionNet 架构的关键组成部分：

- **入口流：** 网络以一个标准的卷积层开始，随后是一系列卷积块。每个块由一个**深度可分离卷积**、**批归一化**和一个**修正线性单元 (ReLU)** 激活函数组成。入口流负责捕捉低级特征。
- **中间流：** 中间流由几个相同的残差块组成。每个残差块包含三个可分离卷积层。中间流通过堆叠这些残差块，帮助网络捕捉更复杂的特征。
- **出口流：** 出口流负责产生网络的最终输出。它由可分离卷积层、**全局平均池化**、全连接层以及用于分类的 **softmax** 激活函数（在图像分类任务中）组合而成。全局平均池化用于减少空间维度，并创建一个与输入大小无关的固定大小表示。
- **深度可分离卷积：** XceptionNet 的核心构建模块是深度可分离卷积。与传统卷积同时处理所有输入通道不同，深度可分离卷积对每个输入通道独立执行空间卷积，然后通过一个 1x1 逐点卷积来混合通道间的信息。这种分解减少了参数数量和计算量，使网络更加高效。
- **跳跃连接：** XceptionNet 在入口流和中间流中都使用了跳跃连接（**残差**连接）。这些连接有助于缓解**梯度消失**问题（该问题发生在**反向传播**过程中梯度变得过小，导致神经网络学习非常缓慢或完全停止学习），从而更容易训练非常深的网络。

XceptionNet 架构以其高效性和在各种计算机视觉任务上的强大性能而闻名。与**InceptionV3** 等传统架构相比，它具有更少的参数，同时达到了有竞争力甚至更优的结果。深度可分离卷积有助于模型高效地捕捉层次特征，使其非常适合图像分类、目标检测和语义分割等任务。

在这里，我们将使用一个预训练的 **DeepLabV3+** 模型，其骨干网络为 **XceptionNet**（已在 **cityscapes** 数据集上训练），来对一张包含交通的道路输入图像进行**语义分割**。

**Cityscapes** 是一个广泛用于城市街景语义理解的数据集。它专门设计用于训练和评估计算机视觉模型，特别是那些针对城市环境中语义分割和目标检测等任务的模型。

以下是关于 Cityscapes 数据集的一些关键细节：

- **内容**：该数据集包含在不同城市拍摄的高质量图像，每张图像都进行了密集的像素级语义分割标注。这意味着图像中的每个像素都被标记了一个特定的类别，表明它属于道路、人行道、建筑物、行人、汽车等。
- **标签**：Cityscapes 提供了包含 20-30 个不同类别的细粒度标注，涵盖了广泛的城市场景元素。部分类别包括**道路**、**人行道**、**建筑物**、**行人**、**汽车**、**公交车**、**交通灯**和**植被**等。图像中的每个像素都被分配了这些类别标签之一。
- **图像类型**：该数据集包含多种图像类型，例如高分辨率图像、立体图像以及在不同天气条件下（例如晴天、雨天）拍摄的图像。这种多样性对于训练能够很好地泛化到不同城市场景的模型非常有价值。
- **用于训练**：研究人员和从业者使用 Cityscapes 数据集来训练和评估语义分割模型。训练过程涉及将图像和相应的像素级标注输入到深度学习模型（如 **ENet**、**U-Net** 或 **DeepLab**）中，以学习像素与语义类别之间的映射关系。然后，训练好的模型可用于预测新图像的语义分割掩码。
- **基准测试**：Cityscapes 也常被用作评估不同计算机视觉模型性能的基准。研究人员可以比较他们的模型在 Cityscapes 测试集上的准确性，该测试集包含训练期间未见过的图像。

现在，让我们学习如何使用预训练模型对图像应用语义分割。你需要遵循以下步骤：

1. 加载所有必需的库以及 **tensorflow**。注意，这里我们需要 tensorflow 版本 1（即使我们安装了版本 2）。因此，使用 **tf.compat.v1** 以保持兼容性。
2. 定义函数 **label_to_color_image()** 以使用**颜色映射表**将**标签**转换为颜色，以及 **visualize_segmentation()** 以显示输入图像以及作为参数传递的分割图，如下面的代码片段所示。定义与语义分割模型输出的**标签**相对应的 **label_names**（将标签 ID 映射到类别名称）。

```python
from PIL import Image
import cv2
import numpy as np
import matplotlib.pylab as plt
from matplotlib import gridspec
import tensorflow
tensorflow.__version__
# 2.13.0
import tensorflow.compat.v1 as tf
from tensorflow.io.gfile import GFile

def label_to_color_image(label):
    if label.ndim != 2:
        raise ValueError('Expected 2-D input label')

    colormap = np.array([
        [128, 64, 128],
        [244, 35, 232],
        [ 70, 70, 70],
        [102, 102, 156],
        [190, 153, 153],
        [153, 153, 153],
        [250, 170, 30],
        [220, 220, 0],
        [107, 142, 35],
        [152, 251, 152],
        [ 70, 130, 180],
        [220, 20, 60],
        [255, 0, 0],
        [ 0, 0, 142],
        [ 0, 0, 70],
        [ 0, 60, 100],
        [ 0, 80, 100],
        [ 0, 0, 230],
        [119, 11, 32],
        [ 0, 0, 0]], dtype=np.uint8)

    if np.max(label) >= len(colormap):
        raise ValueError('label value too large.')

    return colormap[label]

label_names = np.asarray([
    'road', 'sidewalk', 'building', 'wall', 'fence', 'pole',
    'traffic light', 'traffic sign', 'vegetation', 'terrain', 'sky',
    'person', 'rider', 'car', 'truck', 'bus', 'train', 'motorcycle',
    'bicycle', 'void'])

full_label_map = np.arange(len(label_names))\
    .reshape(len(label_names), 1)
full_color_map = label_to_color_image(full_label_map)

def visualize_segmentation(image, seg_map):
    plt.figure(figsize=(20, 15))
    plt.subplots_adjust(left=0, right=1, bottom=0, top=0.95, \
                        wspace=0.05, hspace=0.05)
    plt.subplot(221), plt.imshow(image), plt.axis('off')
    plt.title('input image', size=20)
    plt.subplot(222)
    seg_image = label_to_color_image(seg_map).astype(np.uint8)
    plt.imshow(seg_image), plt.axis('off')
    plt.title('segmentation map', size=20)
    plt.subplot(223), plt.imshow(image)
    plt.imshow(seg_image, alpha=0.7)
    plt.axis('off'), plt.title('segmentation overlay', size=20)
    unique_labels = np.unique(seg_map)
    ax = plt.subplot(224)
    plt.imshow(full_color_map[unique_labels].astype(np.uint8), \
               interpolation='nearest')
    ax.yaxis.tick_right()
    plt.yticks(range(len(unique_labels)), label_names[unique_labels])
    plt.xticks([], [])
    ax.tick_params(width=0.0, labelsize=20), plt.grid('off')
    plt.show()
```

3. **加载预训练的 XceptionNet 模型**：加载预训练的 **XceptionNet** 模型（在 cityscapes 数据集上训练）。你可以从链接 [http://download.tensorflow.org/models/deeplabv3_cityscapes_train_2018_02_06.tar.gz](http://download.tensorflow.org/models/deeplabv3_cityscapes_train_2018_02_06.tar.gz) 下载压缩模型。解压压缩文件，并将文件 **frozen_inference_graph.pb** 放入 **models** 文件夹中。

4. 定义一个函数 **run_semantic_segmentation()**，它接受两个参数：**image**（输入图像）和 **model_path**（预训练模型的路径）。此函数将使用预训练模型对输入**图像**执行语义分割（它接受 **model_path** 作为参数，该参数将是**冻结推理图**的路径）。

5. **加载 tensorflow 图**：创建一个新的 tensorflow 图，并使用提供的 **model_path** 将预训练模型加载到图中。假设模型文件是二进制格式，其内容被读入 **graph_def**。检查图是否成功加载。如果没有，引发一个 **RuntimeError()**，指出在提供的 tar 归档中找不到推理图。

6. 将图导入 tensorflow **会话**，并在上下文中将此图设置为默认图，即，使用加载的图创建一个 tensorflow **会话**（使用 **tf.Session()**）。

7. 获取输入图像的宽度和高度。使用最近邻插值将图像调整为指定的**目标大小** (2049, 1025)。

8. 在预处理后的图像上运行语义分割**推理**。输出存储在 **batch_seg_map** 中。假设输出张量名称为**SemanticPredictions:0**，输入张量名称为 **ImageTensor:0**。

9.  **后处理分割图**：从批量输出中提取分割图。如果分割图只有两个维度，则添加一个额外维度以便后续调整大小。使用最近邻插值将分割图调整回原始图像大小。返回最终的分割图，如下方代码片段所示。

10. 使用函数 **visualize_segmentation()** 可视化分割图及其叠加的分割结果。它还会将标签显示为**图例**。如果你运行下一个代码片段，你将得到一个类似于*图 4.8*所示的图形：

```python
def run_semantic_segmentation(image, model_path):
    graph = tf.Graph()
    graph_def = None
    with GFile(model_path, 'rb') as f:
        graph_def = tf.GraphDef()
        graph_def.ParseFromString(f.read())
    if graph_def is None:
        raise RuntimeError('Cannot find inference graph.')
    with graph.as_default():
        tf.import_graph_def(graph_def, name='')
    sess = tf.Session(graph=graph)

    width, height = image.size
    target_size = (2049, 1025)  # size of Cityscapes images
    resized_image = image.convert('RGB').resize(target_size, Image.ANTIALIAS)
    batch_seg_map = sess.run('SemanticPredictions:0',
            feed_dict={'ImageTensor:0': [np.asarray(resized_image)]})
    seg_map = batch_seg_map[0]  # expected batch size = 1
    if len(seg_map.shape) == 2:
        seg_map = np.expand_dims(seg_map, -1)  # extra dim for resize
    seg_map = cv2.resize(seg_map, (width, height), interpolation=cv2.INTER_NEAREST)
    return seg_map

model = 'models/frozen_inference_graph.pb'
image = 'images/road.png'
image = Image.open(image)
seg_map = run_semantic_segmentation(image, model)
```

```python
visualize_segmentation(image, seg_map)
```

如果你运行前面的代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_284_0.png)

**图 4.8：** *使用 DeepLabV3+/XceptionNet 进行语义分割*

## 使用 opencv-python 和预训练的 Caffe ENet 模型

**高效神经网络**（ENet）模型是一种轻量级且高效的神经网络架构，专为语义分割而设计。ENet 的开发重点在于实现高精度的实时性能，使其适用于自动驾驶、机器人和增强现实等应用。以下是 ENet 的一些关键特性和方面：

- **架构：** ENet 是一种 CNN 架构，利用了不同层的组合，包括卷积层、池化层和跳跃连接。它具有对称的**编码器-解码器**结构。
- **效率：** ENet 的主要目标之一是在保持良好分割性能的同时实现计算高效。它通过各种设计选择来实现这一点，例如**分解卷积**，它将标准卷积分解为一系列更小的卷积以降低计算复杂性。该模型以其在语义分割任务中的速度和有效性而闻名，同时与一些其他深度神经网络相比，其参数数量相对较少。
- **跳跃连接**：ENet 在网络的**编码器**和**解码器**部分之间采用跳跃连接。这些连接有助于保留空间信息，并使网络能够捕获局部和全局上下文。
- **PReLU 激活**：ENet 使用**参数化修正线性单元**（PReLU）激活函数，这可以通过在训练期间允许负值来帮助模型学习更好的表示。
- **空间 Dropout**：ENet 使用空间 Dropout 技术，该技术涉及在训练期间随机丢弃特征图的整个通道。这有助于防止过拟合并提高模型的鲁棒性。
- **多尺度处理**：ENet 在多个尺度上处理输入，捕获图像中的精细和粗糙细节。这是通过在不同分辨率下进行并行处理来实现的。

一旦训练完成，ENet 可用于图像或视频帧的**实时语义分割**，提供视觉内容的逐像素分类。请参考下图：

## ENet 架构

![](img/17b0637b2571b87cf33e7a49631647a1_286_0.png)

| 名称 | 类型 | 输出尺寸 |
|---|---|---|
| initial | | 16 × 256 × 256 |
| bottleneck1.0 | 下采样 | 64 × 128 × 128 |
| 4× bottleneck1.x | | 64 × 128 × 128 |
| bottleneck2.0 | 下采样 | 128 × 64 × 64 |
| bottleneck2.1 | | 128 × 64 × 64 |
| bottleneck2.2 | 空洞 2 | 128 × 64 × 64 |
| bottleneck2.3 | 非对称 5 | 128 × 64 × 64 |
| bottleneck2.4 | 空洞 4 | 128 × 64 × 64 |
| bottleneck2.5 | | 128 × 64 × 64 |
| bottleneck2.6 | 空洞 8 | 128 × 64 × 64 |
| bottleneck2.7 | 非对称 5 | 128 × 64 × 64 |
| bottleneck2.8 | 空洞 16 | 128 × 64 × 64 |
| 重复第 2 部分，不包括 bottleneck2.0 | | |
| bottleneck4.0 | 上采样 | 64 × 128 × 128 |
| bottleneck4.1 | | 64 × 128 × 128 |
| bottleneck4.2 | | 64 × 128 × 128 |
| bottleneck5.0 | 上采样 | 16 × 256 × 256 |
| bottleneck5.1 | | 16 × 256 × 256 |
| fullconv | | C × 512 × 512 |

**图 4.9：** *ENet 架构*
**来源：** [https://sh-tsang.medium.com/reading-enet-real-time-semantic-segmentation-semantic-segmentation-41f26b85468](https://sh-tsang.medium.com/reading-enet-real-time-semantic-segmentation-semantic-segmentation-41f26b85468)

要使用预训练的 ENet 模型（在 cityscapes 数据集上训练）通过 **opencv-python** 进行语义分割，请按照以下步骤操作：

1.  像往常一样，首先导入必要的库/包。
2.  从以下链接下载预训练的 ENet 模型（**enet-model.net**）、cityscape 类别名称（**enet-classes.txt**）和类别的 RGB 颜色值（**enet-colors.txt**）：[https://github.com/simogasp/opencv-semantic-segmentation/tree/master/enet-cityscapes](https://github.com/simogasp/opencv-semantic-segmentation/tree/master/enet-cityscapes) 并将它们保存在 **models** 文件夹中。
3.  加载类别标签名称和标签颜色，如下所示：

```python
# import the necessary packages
import numpy as np
import imutils
import time
import cv2
import matplotlib.pylab as plt
classes = open('images/enet-classes.txt').read().strip().split("\n")
colors = open('images/enet-colors.txt').read().strip().split("\n")
colors = [np.array(c.split(",")).astype("int") for c in colors]
colors = np.array(colors, dtype="uint8")
```

4.  初始化**图例**可视化。遍历类别名称和颜色，在图例上绘制类别名称 + 颜色，使用以下代码片段：

```python
legend = np.zeros(((len(classes) * 25) + 25, 300, 3), dtype="uint8")
for (i, (className, color)) in enumerate(zip(classes, colors)):
    color = [int(c) for c in color]
    cv2.putText(legend, className, (5, (i * 25) + 17),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 0, 255), 2)
    cv2.rectangle(legend, (100, (i * 25)), (300, (i * 25) + 25),
                  tuple(color), -1)
```

5.  使用函数 **cv2.dnn.readNet()** 从磁盘加载序列化模型。
6.  加载输入图像，调整其大小，并使用函数 **cv2.dnn.blobFromImage()** 从中构建一个 **blob**。此函数将用于在将图像输入**深度神经网络**（DNN）以运行语义分割之前对其进行预处理。该函数接受输入图像并执行必要的转换，以创建一个 4 维 **blob**，该 blob 可用作神经网络的输入。

    a. 函数 **cv2.dnn.blobFromImage()** 接受以下参数：
        i. 待分割的输入**图像**。
        ii. **scalefactor**，用于缩放像素值。这里我们使用 1/255 以使像素值在 [0,1] 范围内。
        iii. 输入图像应调整到的空间**尺寸**（请记住，ENet 训练时使用的原始输入图像尺寸为 1024x512，这就是为什么我们需要调整输入图像大小的原因）。
        iv. **swapRB**：**OpenCV** 以 **BGR** 顺序加载图像。而许多预训练的神经网络期望输入图像以 **RGB** 顺序排列，我们需要设置 **swapRB=True** 来自动交换通道。

-   **crop** 表示调整大小后是否裁剪图像。

7. 将图像设置为模型的输入，并对 ENet 神经网络模型执行**前向传播**，使用函数 **net.forward()** 并获取**输出**。

8. 通过**输出**数组的形状推断类别总数以及掩码图像的空间维度。

9. 我们的输出类别 ID 映射的大小将是 *num_classes* x *height* x *width*。因此，让我们使用 **argmax()** 函数来找到图像中每个 (x,y) 坐标处概率最大的类别标签。

10. 给定类别 ID 映射，让我们将每个类别 ID 映射到其对应的颜色。

11. 调整掩码和类别映射的大小，使其尺寸与输入图像的原始尺寸匹配。

12. 计算输入图像与分割掩码的加权组合，以获得叠加图像，如以下代码片段所示：

```
net = cv2.dnn.readNet('models/enet-model.net')
image = cv2.imread('images/traffic.jpg')
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
image = imutils.resize(image, width=500)
blob = cv2.dnn.blobFromImage(image, 1 / 255.0, (1024, 512), 0,
                            swapRB=True, crop=False)

net.setInput(blob)
start = time.time()
output = net.forward()
end = time.time()

(numClasses, height, width) = output.shape[1:4]
classMap = np.argmax(output[0], axis=0)
mask = colors[classMap]

mask = cv2.resize(mask, (image.shape[1], image.shape[0]),
                  interpolation=cv2.INTER_NEAREST)
classMap = cv2.resize(classMap, (image.shape[1], image.shape[0]),
            interpolation=cv2.INTER_NEAREST)
output = ((0.4 * image) + (0.6 * mask)).astype("uint8")
```

13. 最后，可视化叠加图像以及分割掩码输出和输入图像。将类别名称显示为**图例**，如以下代码片段所示。你应该得到一个如*图 4.10*所示的图形。

```
plt.figure(figsize=(20,25))
plt.subplot(311), plt.imshow(image), plt.axis('off')
plt.title('Original Image', size=20)
plt.subplot(312), plt.imshow(output), plt.axis('off')
plt.title('Segmented Image', size=20)
plt.subplot(313), plt.imshow(legend), plt.axis('off')
plt.title('legends', size=20)
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该得到一个类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_290_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_290_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_290_2.png)

图 4.10：使用预训练 ENet 模型（Caffe）进行语义分割

## 使用深度学习模型 Detectron2 进行全景分割

**全景分割**是一种结合了实例分割和语义分割的图像处理/计算机视觉任务。在全景分割中，目标是为图像中的每个像素分配一个唯一的标签，区分 stuff（例如，道路、天空）和 things（例如，物体、人）。此任务统一了语义分割和实例分割的输出，提供了对场景的全面理解。让我们首先尝试理解我们可以拥有的不同类型的基于深度学习的分割模型之间的区别：

-   **语义分割：** 语义分割的目标是将图像中的每个像素分类到预定义的类别或类别中，而不区分同一类别的不同实例。输出是一个逐像素的标签映射，其中每个像素被分配一个类别标签（例如，道路、汽车、人）。
-   **实例分割：** 实例分割的目标是识别和区分同一类别内的单个物体**实例**。它不仅涉及对像素进行分类，还涉及为每个物体实例分配一个**唯一标识符**。输出包括逐像素的类别标签和特定于实例的掩码，这些掩码区分同一类别的不同实例。
-   **全景分割：** 如前所述，全景分割是**语义**分割和**实例**分割的结合。它旨在通过为每个像素分配一个唯一的标签来提供对图像的统一理解，区分 stuff（例如，背景、道路）和 things（例如，物体、人）。输出包括 stuff 类别的语义分割掩码以及 things 类别的实例分割掩码。它将语义分割和实例分割的输出统一到一个映射中。

在这个问题中，你将学习如何使用库 **detectron2** 实现全景分割，这是一个由 **Facebook AI Research (FAIR)** 开发的流行开源深度学习库，用于目标检测和实例分割任务。虽然 **Detectron2** 主要设计用于实例分割（并且你将在练习中使用预训练模型进行实例分割），但你可以通过将其实例分割输出与单独的语义分割模型结合来将其用于全景分割。

让我们演示如何使用该库执行全景分割。我们将安装该库（参考以下链接：[https://github.com/facebookresearch/detectron2/blob/main/INSTALL.md](https://github.com/facebookresearch/detectron2/blob/main/INSTALL.md)）。使用 GPU / TPU（例如，在 Google Colab 上）运行以下代码片段以加快执行速度：

```
# 必须在 colab 中以 GPU / TPU 运行时类型运行
!python -m pip install 'git+https://github.com/facebookresearch/detectron2.git'
```

使用以下代码片段导入库 **detectron2** 以及所需的模块和函数：

```
# 设置 detectron2 日志记录器
import detectron2
from detectron2.utils.logger import setup_logger
setup_logger()

import torch

TORCH_VERSION = ".".join(torch.__version__.split(".")[:2])
CUDA_VERSION = torch.__version__.split("+")[-1]
print("torch: ", TORCH_VERSION, "; cuda: ", CUDA_VERSION)
# torch: 2.6; cuda: cu124

# 导入一些常用库
import numpy as np
import matplotlib.pylab as plt
import os, json, cv2, random
```

```
# 导入一些常用的 detectron2 工具
from detectron2 import model_zoo
from detectron2.engine import DefaultPredictor
from detectron2.config import get_cfg
from detectron2.utils.visualizer import Visualizer
from detectron2.data import MetadataCatalog, DatasetCatalog
```

初始化配置，加载预训练模型的模型权重，并使用接下来的几行代码实例化**预测器 (DefaultPredictor)**：

```
cfg = get_cfg()
cfg.merge_from_file(model_zoo.get_config_file(
    "COCO-PanopticSegmentation/panoptic_fpn_R_101_3x.yaml"))
cfg.MODEL.WEIGHTS = model_zoo.get_checkpoint_url(
    "COCO-PanopticSegmentation/panoptic_fpn_R_101_3x.yaml")
predictor = DefaultPredictor(cfg)
```

读取输入图像（猫和狗），通过调用函数 **predictor()** 运行**推理**，并使用 **Visualizer** 叠加分割标签，使用以下代码片段并绘制获得的结果：

```
im = cv2.imread('cats_dogs.jpg')
panoptic_seg, segments_info = predictor(im)["panoptic_seg"]
v = Visualizer(im[:, :, ::-1], MetadataCatalog.get(cfg.DATASETS.TRAIN[0]),
                scale=0.9)
out = v.draw_panoptic_seg_predictions(panoptic_seg.to("cpu"),
                segments_info)

im = im[:, :, ::-1]
out = out.get_image()[:, :, ::-1]
plt.figure(figsize=(20,10))
plt.subplot(121), plt.imshow(im), plt.axis('off')
plt.title('input image', size=20)
plt.subplot(122), plt.imshow(out), plt.axis('off')
plt.title('Panoptic Segmented + overlayed', size=20)
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该得到一个如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_294_0.png)

图 4.11：使用 Detectron2 进行全景分割

## 使用 DeepLabV3 模糊和更改图像和视频中的背景

DeepLabV3 是一种专为语义图像分割设计的深度学习模型。在本节中，我们将使用此模型在图像（或视频）中实现背景模糊。视频通话（如 Zoom 会议）中的背景模糊通过将焦点保持在说话者身上来增强隐私并减少干扰。以下是处理此任务的一般概述：

-   **物体分割**：使用 **DeepLabV3** 对视频的每一帧执行语义分割。这将为你提供一个指示场景中存在的不同物体的掩码。
-   **识别背景和前景**：一旦你有了分割掩码，识别对应于背景和前景的区域。你可能需要设置阈值或使用一些后处理技术来细化掩码。
-   **应用模糊**：对背景应用模糊效果，同时保持前景（人或主要主体）清晰。你可以使用传统的图像处理技术或其他专为图像操作设计的深度学习模型。
-   **组合帧**：组合修改后的帧以创建具有模糊背景的最终视频。

现在让我们实现前面的步骤，首先导入所需的库和模块。这里我们将使用**pytorch**库来加载并使用一个预训练的**DeepLabV3**模型进行预测。

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import torch
import torchvision
```

现在，请按照以下代码片段所示的步骤操作：

1.  函数**load_model()**可用于加载预训练的**DeepLabV3**模型，该模型使用**ResNet101**作为骨干网络（首次使用时，需从**pytorch**模型中心在本地机器上下载，使用函数**torch.hub.load()**）。
2.  函数**get_pred()**可用于获取语义分割后的输出图像，具体步骤如下：
    a. 首先检查**GPU**是否可用（**torch.cuda.is_available()**）。如果可用，则使用它以获得更快的执行速度。
    b. 应用标准的预处理转换（使用函数**torchvision.transforms.Normalize()**），这是运行推理前必须完成的步骤。
    c. 使用预处理后的输入图像运行模型，获取分割标签并返回这些标签。

```python
def load_model():
    device = "cuda" if torch.cuda.is_available() else "cpu"
    model = torch.hub.load('pytorch/vision:v0.6.0', 'deeplabv3_resnet101', pretrained=True)
    model.to(device).eval()
    return model

def get_pred(img, model):
    device = "cuda" if torch.cuda.is_available() else "cpu"
    imagenet_stats = [[0.485, 0.456, 0.406], [0.485, 0.456, 0.406]]
    preprocess = torchvision.transforms.Compose([
        torchvision.transforms.ToTensor(),
        torchvision.transforms.Normalize(mean=imagenet_stats[0], std=imagenet_stats[1])
    ])
    input_tensor = preprocess(img).unsqueeze(0)
    input_tensor = input_tensor.to(device)
    with torch.no_grad():
        output = model(input_tensor)["out"][0]
        output = output.argmax(0)
    return output.cpu().numpy()
```

现在，让我们按照下一个代码片段所示的步骤进行操作：

1.  使用函数**load_model()**将预训练的**DeepLabV3**模型加载到内存中。
2.  使用**cv2.imread()**读取原始输入图像和新的背景图像（用于替换原始图像的背景）。使用**cv2.cvtColor()**函数将图像从BGR模式转换为RGB模式。如果你想对视频应用背景模糊，首先需要从视频中提取帧，然后对每一**帧**图像应用以下操作。
3.  使用函数**get_pred()**获取分割后的输入图像。分割图像中的具体标签及其含义取决于模型训练所使用的数据集。对于DeepLabV3，它通常在**PASCAL VOC**或**COCO**等数据集上进行训练和评估，这些数据集有预定义的类别标签。
4.  **PASCAL VOC**数据集有20个类别，其中我们感兴趣的类别是：
    a. **0**：背景
    b. **15**：人
    因此，无论何处预测为**人**类别，返回的标签将是15。
5.  为背景像素创建一个二值掩码，并使用该掩码选择背景。
6.  为**opencv-python**的高斯模糊（使用函数**cv2.GaussianBlur()**）定义一个核大小（例如，15×15，如下一个代码片段所示）。
7.  对背景像素应用高斯模糊，获得背景模糊的图像。随后，将掩码在RGB通道上重复。
8.  为了更换背景，再次创建一个二值掩码，选择输入图像中除被识别为**人**（即标签为15）以外的所有像素。将新的背景图像调整为输入图像（帧）的大小。使用**mask**，将输入图像中的背景像素替换为背景图像中对应的像素，如下一个代码片段所示。
9.  使用下一个代码片段绘制输入图像、分割掩码、背景模糊图像以及更换背景后的图像：

```python
model = load_model()

orig = cv2.cvtColor(cv2.imread('images/me.png'), cv2.COLOR_BGR2RGB)
frame = orig.copy()
width, height, channels = frame.shape

bg_image = cv2.imread('images/beach.jpg')
bg_image = cv2.cvtColor(bg_image, cv2.COLOR_BGR2RGB)

labels = get_pred(frame, model)

mask = labels == 0  # background
mask = np.repeat(mask[:, :, np.newaxis], channels, axis=2)
blur_value = (51, 51)

blur = cv2.GaussianBlur(frame, blur_value, 0)
frame[mask] = blur[mask]

mask = labels == 15  # person
mask = np.repeat(mask[:, :, np.newaxis], 3, axis=2)
bg = cv2.resize(bg_image, (height, width))
bg[mask] = frame[mask]
out_frame = bg

plt.figure(figsize=(15, 15))
plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
plt.subplot(221), plt.imshow(orig), plt.axis('off')
plt.title('original', size=20)
plt.subplot(223), plt.imshow(frame), plt.axis('off')
plt.title('blurred background', size=20)
plt.subplot(222), plt.imshow(labels, cmap='gray'), plt.axis('off')
plt.title('mask (from DeepLabV3)', size=20)
plt.subplot(224), plt.imshow(out_frame), plt.axis('off')
plt.title('changed background', size=20)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_298_0.png)

**图 4.12：** *使用 DeepLabV3+ 自动更换背景*

## 使用 H2O 的自编码器进行异常值检测

正如我们在前面章节中看到的，**自编码器**是一种用于**无监督**学习的人工神经网络。它通常被设计为将输入数据编码为低维表示，然后从该表示中重建输入数据。该网络分为**编码器**和**解码器**：

-   **编码器**：网络的这一部分将输入数据压缩为低维表示，通常称为编码或**潜在**空间。
-   **解码器**：网络的这一部分从编码表示中重建输入数据。目标是生成与输入高度匹配的输出。
-   自编码器的训练目标是**最小化****输入**和**重建输出**之间的**差异**。
-   使用自编码器进行异常图像检测涉及训练神经网络以学习**正常**图像的压缩表示，然后使用它来重建新数据。其直觉是，自编码器擅长重建正常模式，但在准确重建异常模式时会遇到困难。因此，**异常**将具有**更高的重建误差**。可以通过测量输入和重建输出之间的差异来检测异常。

在这个问题中，我们将使用Python库**H2O**，它也是一个开源的机器学习平台。它支持用于异常检测的自编码器。以下是使用H2O的自编码器进行异常图像检测的一般步骤概述：

1.  确保你的Python环境中已安装H2O（如果没有，请使用**pip**安装）。
2.  导入**h2o**以及其他所需的包。通过运行以下代码（使用**h2o.init()**）启动一个**H2O集群**：

```python
# pip install h2o
import numpy as np
import matplotlib.pylab as plt
import h2o
from h2o.estimators.deeplearning import H2OAutoEncoderEstimator

h2o.init()
# Checking whether there is an H2O instance running at
# http://localhost:54321 ..... not found.
# Attempting to start a local H2O server...
```

3.  将手写图像（**MNIST**数据集）的图像数据（**训练**和**测试**分区）加载到H2O中（使用**h2o.import_file()**，如下一个代码片段所示）。数据集中的每一行包含一个展平为784维的28x28数字图像。由于我们将进行无监督学习，因此需要移除标签头（使用**pop()**）。

```python
resp = 784
train = h2o.import_file("https://s3.amazonaws.com/h2o-public-test-data/bigdata/laptop/mnist/train.csv.gz")
test = h2o.import_file("https://s3.amazonaws.com/h2o-public-test-data/bigdata/laptop/mnist/test.csv.gz")
train.pop(resp)
test.pop(resp)
```

4.  使用H2O定义并训练一个自编码器模型（实例化一个**H2OAutoEncoderEstimator**对象）。指定编码层的神经元数量少于输入层，迫使模型学习压缩表示（例如，我们的模型具有以下维度：784 64 32 64 784，其中**瓶颈层**的维度为32）。通过**hidden**参数，你可以调整神经元的数量。
5.  使用**train()**函数在训练图像上训练模型，例如训练25个周期，使用下一个代码片段。打印图像重建的模型**MSE（均方误差）**，它衡量原始图像和重建图像像素之间的平均平方差，计算公式如下：

$$MSE = \frac{1}{MN} \sum_{x=0}^{M-1} \sum_{y=0}^{N-1} (I_{original}(x,y) - I_{reconstructed}(x,y))^2$$其中 $M$ 和 $N$ 是图像的尺寸。

```python
ae_model = H2OAutoEncoderEstimator(activation="Tanh",
                                    hidden=[64,32,64],
                                    model_id="ae_model",
                                    epochs=25,
                                    ignore_const_cols=False,
                                    reproducible=True,
                                    seed=1234)
ae_model.train(list(range(resp)), training_frame=train)
ae_model.mse()
# 0.016211654087278905
```

6.  使用训练好的自编码器 **ae_model** 重建测试图像（使用 **predict()** 方法），并衡量重建误差。按重建误差降序排列图像，因为异常值通常具有更高的重建误差。

```python
pred = ae_model.predict(test)
test_rec_error = ae_model.anomaly(test)
test_rec_error = test_rec_error.as_data_frame().values
test_rec_error = test_rec_error.ravel()
indices = np.argsort(test_rec_error)[::-1]
```

7.  最后，可视化前 $k$ 个（例如，$k = 8$）异常值，绘制原始图像及其重建图像，以深入了解检测到的异常，使用以下代码片段：

```python
# 前 k 个异常值
k = 8 #100
test_images = test.as_data_frame().values
pred_images = pred.as_data_frame().values
for i in range(k):
    idx = indices[i]
    k += 1
    plt.figure(figsize=(10,7))
    plt.gray()
    plt.subplot(121), plt.imshow(test_images[idx].reshape(28,28))
    plt.axis('off'), plt.title('original', size=10)
    plt.subplot(122), plt.imshow(pred_images[idx].reshape(28,28))
    plt.axis('off')
    plt.title('reconstructed, loss:{:.03f}' \n              .format(test_rec_error[idx]), size=10)
    plt.tight_layout()
    plt.show()
```

你将得到一个如 *图 4.13* 所示的图形，显示了前几个异常值：

![](img/17b0637b2571b87cf33e7a49631647a1_302_0.png)

你也可以可视化那些被正确重建（具有较低异常值分数）的图像，如 *图 4.14* 所示：

![](img/17b0637b2571b87cf33e7a49631647a1_302_1.png)

## 结论

本章全面概述了图像分割技术，展示了传统机器学习和先进深度学习方法的应用。从基础方法开始，使用 scikit-learn 进行二元分类以实现人体皮肤分割，接着使用 scikit-image 进行连通分量标记以分离图像中的区域。使用 opencv-python 的 GMM 演示了视频中的前景-背景分离，突出了时序分割。

过渡到深度学习，探索了使用两个强大框架的语义分割：使用预训练 DeepLabV3+ XceptionNet 模型的 TensorFlow，以及与预训练 Caffe ENet 模型配对的 OpenCV-python。使用 Detectron2 框架实现了高级全景分割，它结合了语义分割和实例分割。还讨论了实际应用，包括使用 DeepLabV3 在图像和视频中模糊和更换背景，以及使用 H2O 的自编码器进行异常值检测（作为任何图像处理任务的预处理步骤）。

通过将理论见解与实际实现相结合，本章为读者提供了将传统和基于深度学习的分割方法应用于各种现实场景的工具和技术。

## 关键术语

语义分割，全景分割，异常值检测，自编码器，U-Net，XceptionNet，DeepLabV3，GMM

## 问题

1.  使用 k-means 聚类对来自 **Labeled Faces in the Wild (LFW)** 人脸数据集（来自 scikit-learn datasets）的人脸图像进行分组。如果人脸数据集包含 7 个人的人脸，则使用 *k = 7* 个聚类进行 k-means。这次，你需要将每张图像视为一个向量，并根据它们的特征表示进行聚类。以下 *图 4.15* 显示了人脸数据集中的几个样本：

![](img/17b0637b2571b87cf33e7a49631647a1_304_0.png)

**图 4.15：** *LFW 数据集中的几个人脸样本*

使用不同的算法初始化 k-means 的质心（例如，将函数 sklearn.KMeans() 的 init 参数设置为 **random**、**k-means++**、pca.components_ 等），并观察评估聚类质量的指标如何变化。你应该得到如下图所示的基准测试结果：

![](img/17b0637b2571b87cf33e7a49631647a1_304_1.png)

**图 4.16：** *基准测试结果*

最后，使用降维技术（例如 **PCA**）在二维中可视化聚类。你应该得到一个类似 *图 4.17* 的图形（例如，根据其低维表示对应的二维坐标绘制图像）：

![](img/17b0637b2571b87cf33e7a49631647a1_305_0.png)

**图 4.17：** *使用 PCA 在二维中可视化 k-means 获得的聚类*

将（无监督的）聚类标签与真实标签进行比较。我们如何提高聚类的质量？

2.  使用 **SLIC** 和 **NCut** 算法对相同的苹果和橙子图像进行分割。然而，这次，改变函数 skimage.segmentation.slic() 的输入参数，并观察对分割图像的影响。什么参数值会产生以下分割图像？参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_305_1.png)

**图 4.18：** *使用 SLIC/NCut 进行分割*

3.  使用 scipy.ndimage 通过连通分量标记对图像进行分割（提示：使用函数 label()）。计算区域的面积（例如，使用函数 np.bincount()）。绘制获得的区域。对于给定的原始输入图像（如下图所示），你应该得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_306_0.png)

**图 4.19：** *使用 scipy.ndimage 进行连通分量标记分割*

现在，使用 opencv-python 的相同算法实现（例如，使用函数 cv2.connectedComponentsWithStats()）。比较来自不同库实现的结果。

4.  **在自动驾驶汽车数据集上训练 U-Net 模型：**

U-Net 架构是一种为计算机视觉中的语义分割任务设计的 CNN。它以其 U 形结构为特征，包括一个收缩路径（**编码器**）和一个扩展路径（**解码器**）。构建一个 **U-Net** 架构 unet_model（提示：理解构建块并使用以下代码），通过重用 conv_block 和 upsampling_block 组件，使用 keras 函数式 API 定义。

```python
def unet_model(input_size=(96, 128, 3), n_filters=32, \n              n_classes=23):
    
    inputs = Input(input_size)
    #收缩路径
    cblock1 = conv_block(inputs, n_filters)
    cblock2 = conv_block(cblock1[0], 2*n_filters)
    cblock3 = conv_block(cblock2[0], 4*n_filters)
    cblock4 = conv_block(cblock3[0], 8*n_filters, \n                    dropout_prob=0.3)
    cblock5 = conv_block(cblock4[0],16*n_filters, \n                    dropout_prob=0.3, max_pooling=None)

    #扩展路径
    ublock6 = upsampling_block(cblock5[0], cblock4[1], \n                           8 * n_filters)
    ublock7 = upsampling_block(ublock6, cblock3[1],  n_filters*4)
    ublock8 = upsampling_block(ublock7,cblock2[1] , n_filters*2)
    ublock9 = upsampling_block(ublock8,cblock1[1],  n_filters)
    conv9 = Conv2D(n_filters,
                   3,
                   activation='relu',
                   padding='same',
                   kernel_initializer='he_normal')(ublock9)

    conv10 = Conv2D(n_classes, kernel_size=1, \n                padding='same')(conv9)
    model = tf.keras.Model(inputs=inputs, outputs=conv10)

    return model
```

```python
def conv_block(inputs=None, n_filters=32, dropout_prob=0, \n                       max_pooling=True):

    conv = Conv2D(n_filters, 
                  kernel_size = 3,  
                  activation='relu', 
                  padding='same', 
                  kernel_initializer = \n                      tf.keras.initializers.HeNormal())(inputs)

    conv = Conv2D(n_filters, 
                  kernel_size = 3,   
                  activation='relu', 
                  padding='same', \n                  kernel_initializer = \n                      tf.keras.initializers.HeNormal())(conv)
    
    if dropout_prob > 0:      
        conv = Dropout(dropout_prob)(conv)
    if max_pooling:
        next_layer = MaxPooling2D(pool_size=(2,2))(conv)
    else:    
        next_layer = conv
    
    skip_connection = conv
```

```python
return next_layer, skip_connection

def upsampling_block(expansive_input, contractive_input,
                     n_filters=32):

    up = Conv2DTranspose(
        n_filters,
        kernel_size=3,
        strides=(2, 2),
        padding='same')(expansive_input)
    merge = concatenate([up, contractive_input], axis=3)
    conv = Conv2D(n_filters,
                  kernel_size=3,
                  activation='relu',
                  padding='same',
                  kernel_initializer=tf.keras.initializers.HeNormal())(merge)
    conv = Conv2D(n_filters,
                  kernel_size=3,
                  activation='relu',
                  padding='same',
                  kernel_initializer=tf.keras.initializers.HeNormal())(conv)

    return conv
```

使用来自 **lyft-udacity-challenge**（自动驾驶汽车数据集）的 **CameraRGB** 数据集来训练 **U-Net** 模型（该模型包含训练图像以及标注的真实分割标签）。最后，对模型运行推理以分割测试图像。你应该能获得更高质量的分割结果，尤其是在更多的训练轮次之后，如一些示例测试图像所示。请参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_309_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_309_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_309_2.png)

**图 4.20：** *使用 U-Net 进行语义分割*

5. 使用 Detectron2 预训练模型运行实例分割，并使用之前使用的输入图像比较 **实例** 分割与 **全景** 分割。你应该会得到类似下图的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_310_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_310_1.png)

**图 4.21：** *使用 Detectron2 进行实例分割*

现在，在自定义数据集上训练模型并运行推理以获得分割输出。

6. torch.hub 是一个集中式仓库，你可以在其中找到并下载预训练模型，无需从各种外部来源搜索和下载。使用来自 torch.hub 的 **DeepLabV3 ResNet50** 预训练模型（使用函数 torch.hub.load()）对同一图像执行语义分割，以获得类似 *图 4.21* 的输出分割图像：

![](img/17b0637b2571b87cf33e7a49631647a1_311_0.png)

**图 4.22：** 使用来自 torch.hub 的 DeepLabV3/ResNet50 进行语义分割

使用 **Mask R-CNN ResNet50** 预训练模型（使用 torch.hub.load()）对以下图像执行实例分割，以获得类似下图的输出分割图像：

![](img/17b0637b2571b87cf33e7a49631647a1_311_1.png)

**图 4.23：** 使用来自 torch.hub 的 DeepLabV3/ResNet50 进行实例分割

## 参考文献

1. https://openaccess.thecvf.com/content_cvpr_2017/papers/Chollet_Xception_Deep_Learning_CVPR_2017_paper.pdf
2. https://arxiv.org/pdf/1706.05587v3.pdf
3. https://arxiv.org/pdf/1610.02357.pdf
4. https://arxiv.org/abs/1606.02147
5. https://github.com/simogasp/opencv-semantic-segmentation/tree/master/enet-cityscapes

## 加入我们的 Discord 空间

加入我们的 Discord 工作区，获取最新更新、优惠、全球科技动态、新版本发布以及与作者的交流会：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_312_0.png)

# 第 5 章
图像特征提取及其应用：图像配准

### 引言

图像处理和计算机视觉中的特征检测涉及识别图像中的关键结构，如点、边缘或区域，以提取相关信息用于进一步分析。此过程通过将高维、通常冗余的像素数据简化为一组紧凑的特征，从而简化图像，使算法能够更高效地处理。

特征检测是许多任务的基础步骤，包括目标识别、三维重建、图像配准和机器学习，其中提取的特征有助于提高准确性并降低计算复杂度。它在许多应用中起着关键作用，例如机器人技术、自主导航、医学成像和场景理解，因为它专注于视觉数据中最重要的细节。

特征提取是指将输入图像转换为结构化特征向量集的过程。通过仔细选择合适的特征，目标是从图像中捕获特定任务（如图像匹配、对齐和配准）所需的最相关信息，而无需依赖完整的图像内容。这种简化的表示方式使得处理更快、更稳健且更具可扩展性。

### 结构

本章将涵盖以下主题：

- 不同类型的特征检测器和描述符
- 使用 opencv-python 的角点检测器
- 图像对齐/匹配：图像配准
- 使用 pystackreg 进行图像配准以实现图像颜色通道对齐
- 使用 pyelastix 进行可变形图像配准
- 使用 SimpleITK 进行图像配准
- 使用 tensorflow/keras 的 VoxelMorph 进行深度可变形图像配准

### 目标

在本章和下一章中，我们将探索如何从图像中提取最相关的特征，特别是那些携带重要视觉信息的感兴趣关键点。**特征检测**涉及识别这些关键点，一旦检测到，就为每个关键点计算一个**描述符**。局部描述符提供了关键点周围区域的紧凑表示，专注于其在该特定区域中的形状和外观。与提供描述整个图像内容的特征表示（作为单个统一向量或值集）的全局描述符不同，局部描述符由于专注于局部细节，更适合匹配等任务。我们将学习如何计算特征检测器和描述符，并探索这些技术在图像处理中的不同应用。此外，我们将介绍广泛使用的特征检测器，包括 **Harris 角点**、**尺度不变特征变换 (SIFT)**、**方向梯度直方图 (HOG)** 和 **HAAR**，并使用 Python 中的 **scikit-image** 和 **opencv-python (cv2)** 库将它们应用于图像匹配、对齐和目标检测等关键任务。同样，采用问题导向的方法，重点将放在理解核心概念、算法及其实际应用上。

## 不同类型的特征检测器和描述符

在深入探讨之前，让我们先澄清 **特征检测器** 和 **特征描述符** 之间的区别，这是本章将引用的两个基础概念：

- **特征检测器**：特征检测是识别图像中具有独特特征的显著点或区域的过程。这些点通常被称为**关键点**，是根据其在旋转、缩放和视点变化等变换下的独特性和稳定性来选择的。一些流行的特征检测方法包括角点检测器（例如 **Harris** 角点检测器）和斑点检测器（例如 **高斯差分 (DoG)**）。特征检测的输出是一组代表图像中显著点的关键点。
- **特征描述符**：特征描述涉及为每个检测到的**关键点**计算一个紧凑且独特的**表示**，通常基于关键点周围的局部图像区域。这些描述符编码了纹理、强度或梯度模式等信息，并被设计为具有独特性，对尺度、方向和光照变化具有鲁棒性。一些流行的特征描述方法包括 **定向 FAST 和旋转 BRIEF (ORB)**、**二进制鲁棒独立基本特征 (BRIEF)**、**加速鲁棒特征 (SURF)** 和 SIFT。特征描述的输出是一组对应于关键点的特征向量或矩阵，捕获其局部上下文。

总之，**特征检测**是在图像中查找关键点的过程，而**特征描述**涉及为这些关键点计算特征向量。特征检测和描述共同实现了从图像中稳健高效地提取有意义信息，这些信息可用于图像匹配、目标识别以及广泛的其他计算机视觉应用等任务。

特征检测器和描述符大致可分为两类，即：

- **局部特征检测器和描述符**：这些方法专注于专注于从图像中特定、具有区分性的区域提取特征。它们被设计为对几何变换（例如旋转、缩放和视角变化）具有鲁棒性。它们通常被设计用于寻找关键点，例如角点或斑点，这些位置的局部图像结构表现出显著的变化。示例包括Harris角点检测器、**加速段测试特征（FAST）**、**ORB**和**SURF**。一旦定位了这些关键点，局部描述符会将周围的图像信息编码成紧凑、独特的表示形式，通常使用基于梯度或强度的统计信息。局部特征在涉及部分遮挡、视角变化、光照变化或非均匀照明的场景中特别有用——这使得它们成为目标跟踪、匹配和图像配准等应用的理想选择。

- **全局特征描述符**：这些描述符旨在捕获整个图像的信息，提供其内容的整体表示。它们考虑整个图像，并编码诸如颜色直方图、纹理统计信息或深度特征嵌入等信息。示例包括颜色直方图、**广义搜索树（GiST）**、**视觉词袋（BoVW）**以及从预训练神经网络中提取的全局深度特征。当整体内容或场景上下文比特定的局部细节更重要时，全局特征非常有益。它们适用于图像分类、场景识别和大规模图像检索等任务。

在本章中，我们将主要关注**局部特征检测器和描述符**，因为它们为许多现实世界的图像处理任务提供了更精细的控制和更强的鲁棒性，特别是那些涉及图像配准和匹配的任务。下表提供了本章讨论的关键局部特征检测器和描述符的比较概述，突出了它们的优点、局限性和典型用例，以指导为各种图像处理和计算机视觉应用选择合适的方法：

| 特征方法 | 类型 | 不变性 | 优点 | 缺点 | 典型用途 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Harris角点 | 检测器 | 不具备尺度或旋转不变性 | 简单快速；适用于检测结构明确的角点 | 对旋转和尺度变化敏感；不适用于复杂场景 | 基础角点检测，亚像素精化 |
| **加速段测试特征（FAST）** | 检测器 | 不具备尺度或仿射不变性 | 非常快速；非常适合实时应用 | 可能检测到过多角点；不具备旋转或尺度不变性 | 实时角点检测，SLAM（同步定位与建图） |
| **尺度不变特征变换（SIFT）** | 检测器 + 描述符 | 对尺度、旋转和部分仿射变换具有不变性 | 鲁棒且区分度高；匹配性能良好 | 计算成本高；专利限制（现已过期） | 图像匹配，全景拼接，3D重建 |
| **加速鲁棒特征（SURF）** | 检测器 + 描述符 | 对尺度和旋转具有不变性 | 比SIFT更快；对噪声和变换具有鲁棒性 | 仍然相对较慢；区分度不如SIFT | 目标识别，图像配准 |
| **定向FAST和旋转BRIEF（ORB）** | 检测器 + 描述符 | 对旋转具有不变性；部分具备尺度不变性 | 非常快速；开源；结合了FAST + BRIEF | 在宽基线匹配方面不如SIFT/SURF鲁棒 | 实时应用，移动视觉系统 |
| **二进制鲁棒独立基本特征（BRIEF）** | 描述符 | 不具备尺度或旋转不变性 | 紧凑的二进制描述符；匹配速度快 | 需要旋转不变的检测器；对尺度/旋转不鲁棒 | ORB等中的描述符组件 |
| **方向梯度直方图（HOG）** | 描述符 | 部分不变性（对小变形和光照） | 非常适合检测行人等目标 | 不具备旋转或尺度不变性；不是关键点检测器 | 目标检测，尤其是人体 |
| **HAAR特征** | 描述符（与级联分类器一起使用） | 不具备尺度/旋转不变性 | 使用级联分类器进行快速检测；适用于人脸 | 需要大量训练；非通用 | 人脸检测（例如，Viola-Jones算法） |

**表 5.1：** *关键局部特征检测器和描述符的比较概述*

## 使用opencv-python的角点检测器

在本节中，你将学习如何使用两种经典算法检测角点特征，即**Harris角点检测器**和**Shi-Tomasi角点检测器**。这些方法是计算机视觉的基础，广泛应用于图像配准、运动跟踪和目标识别等应用。

> **注意：** Harris和Shi-Tomasi角点检测器都不具备尺度或旋转不变性。它们在没有显著缩放或旋转变换的图像上表现最佳。

## Harris角点检测器

**Harris角点检测器**识别图像中强度在多个方向上发生显著变化的区域。这种行为是**角点**的特征，与边缘或平坦区域（强度变化是单向的或最小的）形成对比。

该算法检查像素值的强度在小窗口内随着其在图像中不同位置移动时如何变化。虽然边缘仅在一个方向上表现出剧烈的强度变化，但角点在多个方向上经历显著的强度变化。该算法计算在不同方向上小偏移（表示为$u$和$v$）的强度变化。这表示为：

$$E(u, v) = \sum_{x,y} w(x,y) \left[ I(x+u, y+v) - I(x,y) \right]^2$$

其中：

- $I(x,y)$：点$(x, y)$处的图像强度
- $w(x,y)$：窗口函数（例如高斯函数），给中心像素更大的权重
- $u, v$：窗口在x和y方向上的偏移

在**边缘**处，该函数仅在一个方向上显著增加。在**角点**处，$E(u, v)$在**所有**方向上都增加，因此将窗口向任何方向移动都会导致大的强度变化，这是Harris角点检测器用于以高精度良好定位角点的关键特征。

对前述方程应用一阶泰勒展开，$I(x + u, y + v) \approx I(x, y) + I_x u + I_y v$，经过一些代数步骤，我们得到以下结果：

$$E(u, v) \approx [u \quad v] \left( \sum_{x,y} w(x,y) \begin{bmatrix} I_x^2 & I_x I_y \\ I_x I_y & I_y^2 \end{bmatrix} \right) \begin{bmatrix} u \\ v \end{bmatrix} \equiv [u \quad v] M \begin{bmatrix} u \\ v \end{bmatrix}$$

其中**结构张量**矩阵为

$$M = \sum_{x,y} w(x,y) \begin{bmatrix} I_x I_x & I_x I_y \\ I_x I_y & I_y I_y \end{bmatrix}$$

这里，$I_x$和$I_y$分别表示图像在x和y方向上的偏导数，你可以使用函数**cv2.Sobel()**来计算它们。

为了确定角点的可能性（即窗口是否包含角点），计算**Harris响应**（一个分数**R**）：

$$R = \det(M) - k(\text{trace}(M))^2$$

其中：

- $\det(M) = \lambda_1 \lambda_2$
- $\text{trace}(M) = \lambda_1 + \lambda_2$
- $\lambda_1$和$\lambda_2$是矩阵$M$的特征值
- $k$是一个可调的灵敏度参数，通常$0.04 \le k \le 0.06$

**解释：**
特征值的大小用于确定一个区域是角点、边缘还是平坦区域：

- 如果$\lambda_1$和$\lambda_2$都很小，则$|R|$很小，该区域是**平坦**的。
- 如果一个特征值大而另一个小，例如$\lambda_1 \gg \lambda_2$或$\lambda_2 \gg \lambda_1$，则$R < 0$，该区域是**边缘**。
- 如果$\lambda_1$和$\lambda_2$都很大且$\lambda_1 \sim \lambda_2$，则$R$很大，该区域是**角点**（如*图5.1*所示）：

## 使用矩阵M的特征值进行Harris角点检测

Harris角点检测算法输出一张灰度图像，其中包含每个像素的角点得分。为了获取图像中的角点，我们需要对输出得分应用合适的阈值进行阈值处理。

现在，是时候进行实现了。让我们从导入所需的库开始：

```python
import numpy as np
import cv2
import matplotlib.pylab as plt
```

使用**opencv-python (cv2)**，可以通过**cornerHarris()**函数检测Harris角点，如下一个代码片段所示。该函数是Harris角点检测算法的实际实现，用于识别图像中像素强度在多个方向上发生显著变化的点——这是角点的一个特征。该函数接受以下参数：

- **img:** 输入图像。它应该是灰度图，并且数据类型为**float32**。这种格式至关重要，因为算法涉及需要浮点精度的微分和矩阵运算。
- **blockSize:** 这是围绕每个像素的邻域（或窗口）的大小，用于计算协方差**M**（参见前述方程）。典型值可能是2或3。它决定了使用多少周围像素来计算梯度结构张量。
- **ksize:** Sobel算子的孔径参数，用于计算图像梯度$I_x$和$I_y$（图像的偏导数）。较大的**ksize**会产生更平滑的梯度估计，但可能会降低对精细细节的敏感度。
- **k:** 这是Harris响应方程中使用的经验常数。

该函数返回一个**角点响应图像**，其中每个像素包含相应的**角点得分R**。

为了检测角点，需要对该响应图像应用阈值以选择最显著的角点。例如，在以下代码片段中，**img[dst > 0.075 * dst.max()] = [0, 255, 0]**通过将强角点——那些**Harris响应**超过最大值7.5%的角点——在原始图像中着色为绿色来突出显示它们：

```python
orig_img = cv2.imread('images/cube.png')
img = orig_img.copy()
gray = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)
gray = np.float32(gray)
dst = cv2.cornerHarris(gray,2,3,0.04)
# dilate to mark the corners
dst = cv2.dilate(dst,None)
# Threshold for an optimal value, it may vary depending on the image.
img[dst>0.075*dst.max()]=[0,255,0]
plt.figure(figsize=(10,8))
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

**图 5.2：** *使用Harris角点检测器检测到的角点*

## 亚像素精度的角点

**cv2.cornerSubPix()**函数可以细化检测到的角点以实现亚像素精度。以下代码示例展示了其工作原理：

1.  首先，我们使用Harris方法检测角点。然后，将这些角点的质心传递给**cornerSubPix()**函数进行进一步细化。在输出中，原始的Harris角点显示为红色，而细化后、更精确的角点显示为绿色。
2.  要使用此函数，我们必须定义停止迭代的标准：在指定的迭代次数后停止，或在达到所需的精度水平时停止。此外，必须指定每个角点周围邻域的大小（例如，5x5的区域），将在其中搜索更精确的角点位置，如下一个代码片段所示：

```python
# find Harris Corners
orig_img = cv2.imread('images/rcube_cropped.png')
img = orig_img.copy()
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
dst = cv2.cornerHarris(gray,2,3,0.04)
dst = cv2.dilate(dst, None)
ret, dst = cv2.threshold(dst,0.01*dst.max(),255,0)
dst = np.uint8(dst)
# find centroids
ret, labels, stats, centroids = cv2.connectedComponentsWithStats(dst)
# define the criteria to stop and refine the corners
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 100, 0.001)
corners = cv2.cornerSubPix(gray,np.float32(centroids), (5,5), (-1,-1), criteria)
# Now draw them
res = np.hstack((centroids,corners))
res = np.int0(res)
img[res[:,1],res[:,0]]=[0,0,255]
img[np.minimum(res[:,3], img.shape[0]-1), np.minimum(res[:,2], img.shape[1]-1)] = [0,255,0]

plt.figure(figsize=(10,8))
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

**图 5.3：** *具有亚像素精度的Harris角点检测*

## Shi-Tomasi角点检测器

*Shi*和*Tomasi*在他们的论文《*Good Features to Track*》中对Harris角点检测器进行了改进。他们没有使用Harris角点评分函数，而是提出了一个更简单的标准（**结构张量**矩阵$M$的最小特征值）：

$$R = \min(\lambda_1, \lambda_2)$$

如果$R$超过给定的阈值，则该点被分类为角点。在这种方法中，只有当两个特征值（$\lambda_1$和$\lambda_2$）都高于最小阈值$\lambda_{min}$时，该点才被视为角点，如下图$\lambda_1 - \lambda_2$空间中图的绿色区域所示：

**图 5.4：** 使用特征值阈值处理的Shi-Tomasi角点检测

这种方法往往能更有效地**排除边缘点**，并为跟踪提供更好的特征质量。**OpenCV**函数**cv2.goodFeaturesToTrack()**用于使用Shi-Tomasi或Harris方法（由布尔标志**useHarrisDetector**指定）检测图像中最强的N个角点。输入图像必须是灰度图。

此函数的关键参数包括：

- **角点数量 (maxCorners):** 指定你想要检测的角点数量（例如，25）。
- **质量水平 (qualityLevel):** 一个介于0和1之间的值，设置一个点被视为角点的最低质量。
- **最小距离 (minDistance):** 检测到的角点之间的最小欧几里得距离。

该函数首先过滤掉低于指定质量水平的角点。然后，剩余的角点根据其质量按降序排序。从最强的角点开始，该函数会消除在指定最小距离内的任何附近角点。最后，它选择并返回前**maxCorners**个最强的角点。

下一个代码片段展示了如何使用**Shi-Tomasi**和**Harris角点检测器**找到最佳角点：

```python
plt.figure(figsize=(10,8))

for useHarrisDetector in [True, False]:
    img = orig_img.copy()
    corners = cv2.goodFeaturesToTrack(gray,25,0.01,10, useHarrisDetector = useHarrisDetector)
    corners = np.int0(corners)
    for i in corners:
        x,y = i.ravel()
        cv2.circle(img,(x,y),3,(0,0,255),-1)
    plt.subplot(1,2,useHarrisDetector+1)
    plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB)), plt.axis('off')
    plt.title(f'useHarrisDetector={useHarrisDetector}', size=20)

plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

*图 5.5：使用opencv-python的Shi-Tomasi与Harris角点检测输出*

## 图像对齐/匹配：图像配准

图像处理中图像配准的目标是通过确定将一个图像中的点映射到另一个图像中对应点的空间变换，将目标图像与源图像对齐。这个过程通常称为对齐，涉及估计变换，而将此变换应用于扭曲图像则称为配准。图像对齐有三种主要方法：

- **基于强度的方法**：直接比较图像之间的像素值，例如使用互信息。
- **基于分割的方法**：对图像中对象的二值分割进行配准。

## 基于特征或地标的图像对齐

我们现在将探讨如何使用几种流行的特征检测（和描述符提取）算法来提取特征，例如**定向FAST和旋转BRIEF（ORB）**、**加速稳健特征（SURF）**和**离散关键点（DISK）**，并利用它们将一张图像与另一张图像对齐。像**ORB**、**二进制稳健不变可伸缩关键点（BRISK）**、**SURF**和**SIFT（尺度不变特征变换）**这类检测器的一个关键优势是它们**对尺度和旋转的不变性**，这意味着即使物体在不同图像中以不同大小或方向出现，它们也能可靠地检测和匹配特征。这种鲁棒性在现实世界的计算机视觉应用中至关重要，例如同步定位与地图构建（SLAM）、三维重建和增强现实。

## 使用opencv-python的ORB特征

ORB是两种高效算法的融合：

- **FAST**用作**关键点定位器**，用于识别图像中稳定且可重复的点。
- **BRIEF**用作**描述符**，提供一个二进制字符串来表征每个关键点周围的邻域。ORB通过添加方向补偿并使用基于学习的方法来提高性能，从而增强了BRIEF，使其既**快速又具有旋转不变性**。

在**ORB**中，这两个组件协同工作如下：

| 组件 | 在ORB中的作用 |
| :--- | :--- |
| 定位器 | 使用FAST基于类角点模式检测关键点，这些模式在平移、旋转和轻微尺度变化下具有鲁棒性。 |
| 描述符 | 使用经过方向调整的BRIEF描述符（BRISK变体）将关键点的视觉上下文捕获为二进制向量。 |

**表5.2：** *定位器和描述符的工作原理*

这里我们将演示如何使用**ORB**特征将几张（**移动的**）图像与一张*《猫和老鼠》*的参考（**固定**）图像对齐。让我们从原始图像（作为固定参考图像）开始，通过分别应用透视变换和仿射变换（使用函数**cv2.warpPerspective()**和**cv2.warpAffine()**，并配合相应的变换矩阵），创建（模拟）几张移动图像，并使用下一个代码片段将它们保存到磁盘。这些变换后的图像稍后将使用ORB特征对齐回参考图像。

```python
im1 = plt.imread('images/tom_jerry.jpg')
# 透视变换的斜率
h, w, _ = im.shape
slope = np.tan(np.radians(30))
perspective_matrix = np.linalg.inv(np.array([[1, 0, 0],
                                            [-slope/3, 1, slope * h / 3],
                                            [-slope/w, 0, 1 + slope/2]]))

im2 = cv2.warpPerspective(im, perspective_matrix, (w,h))
plt.imsave('images/tom_jerry_persp.jpg', im2)

rot = np.array([[np.cos(0.5), -np.sin(0.5), 0],
                [np.sin(0.5), np.cos(0.5), 0],
                [0,0,1]])
tr = np.array([[1,0, 50],[0, 1, -50], [0,0,1]])
sc = np.array([[1.1,0, 0],[0, 1.1, 0], [0,0,1]])

affine_mat = np.linalg.inv(rot @ tr @ sc)
im3 = cv2.warpAffine(im, affine_mat[:2,:], (w,h))
plt.imsave('images/tom_jerry_affine.jpg', im3)

plt.figure(figsize=(15,7))
plt.imshow(np.hstack((im1, im2, im3))), plt.axis('off')
plt.title('原始（固定）图像和移动图像（分别通过透视和仿射变换创建）', size=20)
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图形：

![图5.6：使用opencv-python对图像应用透视和仿射变换](img/17b0637b2571b87cf33e7a49631647a1_327_0.png)

**图5.6：** *使用opencv-python对图像应用透视和仿射变换*

前面的图形（*图5.6*）显示了原始（固定）图像以及从中创建的移动图像，这些移动图像将使用ORB特征与固定图像对齐。

要使用基于特征的方法对齐两张图像，我们需要遵循一系列系统化的步骤，涉及检测和匹配独特的关键点。这里，我们使用**opencv-python**中的**ORB**算法来演示此过程。

基于特征的图像对齐步骤如下：

1.  **加载和预处理图像**：读取参考图像（也称为**固定**图像或模板图像）以及我们希望与此模板对齐的图像（也称为**移动**图像）。将图像转换为灰度图，因为特征检测器通常在单通道图像上运行。
2.  **特征检测和描述**：使用`cv2.ORB_create()`实例化ORB检测器，并设置最大特征数（例如，`MAX_FEATURES = 500`）。然后使用`detectAndCompute()`在两张图像中查找关键点并计算描述符。
3.  **特征匹配**：查找图像之间的匹配特征（关键点）。首先使用函数`cv2.DescriptorMatcher_create()`和`BRUTEFORCE_HAMMING`度量实例化一个**匹配器**对象。也就是说，使用暴力匹配器，以汉明距离作为两个特征描述符之间的相似性度量。然后使用`match()`方法比较移动图像和固定图像的描述符，以找到最佳匹配。
4.  **过滤匹配**：随后根据匹配质量对匹配（关键点）进行排序，并仅保留最佳匹配的前一个百分比（例如，`GOOD_MATCH_PERCENT`）。这有助于减少错误匹配并提高对齐的鲁棒性。
5.  **可视化匹配**：使用函数`cv2.drawMatches()`在图像上绘制并显示良好的匹配。匹配的特征通过绘制连接它们的线显示在*图5.7*中，这直观地确认是否找到了正确的对应关系。
6.  **使用单应性计算对齐**：定义函数**compute_alignment()**，使用它们之间的匹配关键点将移动图像与固定图像对齐。
    a. 它首先从两张图像中提取匹配的关键点坐标，并使用它们通过**cv2.findHomography()**（使用**cv2.RANSAC**使估计对异常值具有鲁棒性）来估计单应性矩阵。
    b. 然后使用函数**cv2.warpPerspective()**对移动图像应用变换（扭曲）。

调用此函数将模拟图像与原始（固定）图像对齐，如下一个代码片段所示：

```python
MAX_FEATURES = 500
GOOD_MATCH_PERCENT = 0.15

# 参考图像
im_ref = cv2.imread('images/tom_jerry.jpg')
# 待对齐的图像
im1 = cv2.imread('images/tom_jerry_persp.jpg')
im2 = cv2.imread('images/tom_jerry_affine.jpg')

# 将图像转换为灰度图
im_ref_g = cv2.cvtColor(im_ref, cv2.COLOR_RGB2GRAY)
im1_g, im2_g = cv2.cvtColor(im1, cv2.COLOR_RGB2GRAY), \
                cv2.cvtColor(im2, cv2.COLOR_RGB2GRAY)

# 检测ORB特征并计算描述符。
orb = cv2.ORB_create(MAX_FEATURES)
keypoints1, descriptors1 = orb.detectAndCompute(im1_g, None)
keypoints2, descriptors2 = orb.detectAndCompute(im2_g, None)
keypoints_ref, descriptors_ref = orb.detectAndCompute(im_ref_g, None)

# 匹配特征。
matcher = cv2.DescriptorMatcher_create(
    cv2.DESCRIPTOR_MATCHER_BRUTEFORCE_HAMMING)
matches1 = matcher.match(descriptors1, descriptors_ref, None)
matches2 = matcher.match(descriptors2, descriptors_ref, None)

# 按分数对匹配进行排序
matches1.sort(key=lambda x: x.distance, reverse=False)
matches2.sort(key=lambda x: x.distance, reverse=False)
# 移除不太好的匹配
num_good_matches = int(len(matches1) * GOOD_MATCH_PERCENT)
matches1 = matches1[:num_good_matches]
num_good_matches = int(len(matches2) * GOOD_MATCH_PERCENT)
matches2 = matches2[:num_good_matches]
# 绘制最佳匹配
```

plt.figure(figsize=(20,15))
im_matches = cv2.drawMatches(im1, keypoints1, im_ref, keypoints_ref, matches1, None)

plt.subplot(211)
plt.imshow(cv2.cvtColor(im_matches,cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('原始图像 vs. 透视变换图像', size=20)
im_matches = cv2.drawMatches(im2, keypoints2, im_ref, keypoints_ref, matches2, None)

plt.subplot(212)
plt.imshow(cv2.cvtColor(im_matches,cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('原始图像 vs. 仿射变换图像', size=20)
plt.show()

def compute_alignment(matches, im, keypoints, keypoints_ref):
    # 提取良好匹配点的位置
    points = np.zeros((len(matches), 2), dtype=np.float32)
    points_ref = np.zeros((len(matches), 2), dtype=np.float32)
    for i, match in enumerate(matches):
        points[i, :] = keypoints[match.queryIdx].pt
        points_ref[i, :] = keypoints_ref[match.trainIdx].pt
    # 寻找单应性矩阵
    h, mask = cv2.findHomography(points, points_ref, cv2.RANSAC)
    # 应用单应性变换
    height, width, channels = im.shape
    im_ref_reg = cv2.warpPerspective(im, h, (width, height))
    # 打印估计的单应性矩阵
    print("\n 估计的单应性矩阵 : \n",  h)
    return im_ref_reg

im1_reg = compute_alignment(matches1, im1, keypoints1, keypoints_ref)
# 估计的单应性矩阵:
# [[ 8.21788026e-01  1.61971819e-03 -2.40068712e+00]
#  [-1.34251105e-01  8.00578888e-01  2.75024081e+01]
#  [-1.52078398e-03  1.31085142e-05  1.00000000e+00]]

im2_reg = compute_alignment(matches2, im2, keypoints2, keypoints_ref)
# 估计的单应性矩阵:
# [[ 9.83624364e-01 -5.34196484e-01  6.76430982e+01]
#  [ 5.43767499e-01  9.74305147e-01 -2.11468782e+01]
#  [ 1.15192040e-04 -3.90720842e-05  1.00000000e+00]]

plt.figure(figsize=(30,15))
plt.subplot(231), plt.imshow(cv2.cvtColor(im_ref, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('原始图像', size=20)
plt.subplot(232), plt.imshow(cv2.cvtColor(im1, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('待对齐图像', size=20)
plt.subplot(233), plt.imshow(cv2.cvtColor(im1_reg, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('对齐后图像', size=20)
plt.subplot(234), plt.imshow(cv2.cvtColor(im_ref, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('原始图像', size=20)
plt.subplot(235), plt.imshow(cv2.cvtColor(im2, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('待对齐图像', size=20)
plt.subplot(236), plt.imshow(cv2.cvtColor(im2_reg, cv2.COLOR_BGR2RGB))
plt.axis('off'), plt.title('对齐后图像', size=20)
plt.show()

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_330_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_330_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_330_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_330_3.png)

**图 5.7：** 使用 opencv-python 通过 ORB 特征匹配对齐图像

上图展示了如何将模拟的移动图像与一张固定图像（汤姆和杰瑞）进行对齐。图中显示了固定图像和移动图像，以及匹配的 ORB 关键点，还有通过应用估计的单应性矩阵进行变换后得到的对齐输出图像。

> 注意：我们可能会有许多不正确的匹配（假阳性），因此我们需要使用一种鲁棒的方法来计算单应性，例如，使用著名的随机采样一致性（RANSAC）算法，它通过迭代选择随机子集并计算最佳拟合变换，同时剔除离群值，从而在匹配的特征点中识别出内点。

## 使用 scikit-image 的 ORB 特征

现在让我们再次演示使用 ORB 特征进行图像匹配，但这次检测和二进制描述符计算算法来自库 **scikit-image** 的 **feature** 模块中的函数（例如，来自 **ORB** 类的 **detect_and_extract()** 方法和 **match_descriptors()** 函数，如下一个代码片段所示，大部分内容不言自明）。与 BRIEF 特征相比，ORB 提供了更好的尺度和旋转不变性，并使用汉明距离进行高效匹配，使其成为实时应用的更合适选择。

```python
import numpy as np
import matplotlib.pyplot as plt
from skimage.feature import (match_descriptors, ORB, plot_matches)
from skimage.io import imread, imsave
from skimage.color import rgb2gray

im1 = imread('images/tom_jerry.jpg')
im2 = imread('images/tom_jerry_persp.jpg')
im3 = imread('images/tom_jerry_affine.jpg')

im1_g, im2_g, im3_g = rgb2gray(im1), rgb2gray(im2), rgb2gray(im3)
descriptor_extractor = ORB(n_keypoints=100)
descriptor_extractor.detect_and_extract(im1_g)
keypoints1, descriptors1 = descriptor_extractor.keypoints, descriptor_extractor.descriptors
descriptor_extractor.detect_and_extract(im2_g)
keypoints2, descriptors2 = descriptor_extractor.keypoints, descriptor_extractor.descriptors
matches12 = match_descriptors(descriptors1, descriptors2, cross_check=True)
descriptor_extractor.detect_and_extract(im3_g)
keypoints3, descriptors3 = descriptor_extractor.keypoints, descriptor_extractor.descriptors
matches13 = match_descriptors(descriptors1, descriptors3, cross_check=True)

fig, axes = plt.subplots(nrows=2, ncols=1, figsize=(20,10))
plt.gray()
plot_matches(axes[0], im1, im2, keypoints1, keypoints2, matches12)
axes[0].axis('off')
axes[0].set_title("使用 ORB 特征的图像匹配：原始图像 vs. "
                  "透视变换图像", size=20)
```

```python
plot_matches(axes[1], im1, im3, keypoints1, keypoints2, matches13)
axes[1].axis('off')
axes[1].set_title("使用 ORB 特征的图像匹配：原始图像 vs. "
                 "仿射变换图像", size=20)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_332_0.png)

**图 5.8：** 使用 scikit-image 通过 ORB 特征匹配对齐图像

## 使用 opencv-python 的 SURF 特征

SURF 算法是一种广泛使用的图像局部特征检测和描述方法。由于其尺度和旋转不变性，它特别有效，使其适用于跨不同视角的鲁棒匹配。在 **OpenCV** 中，可以使用函数 **cv2.xfeatures2d.SURF_create()** 提取 SURF 特征，该函数需要 OpenCV 版本早于 3.4.2.17 或自定义构建的版本，因为该算法受专利保护，并在后续版本中被排除。

**SURF_create()** 包含几个可配置参数，用于控制检测器的行为和灵敏度：

- **hessianThreshold**：此阈值决定了每个关键点位置处 Hessian 矩阵的最小值。较高的值会导致检测到的关键点较少。典型值在 300 到 500 之间（取决于图像对比度）。在本例中，使用的阈值为 400。
- **nOctaves**：指定**高斯金字塔**中的八度数，控制检测特征的尺度。增加此值会检测更大尺度的特征，而减小它则专注于更小的特征（更精细的细节）。默认值为 4。
- **nOctaveLayers**：确定金字塔中每个八度生成多少中间图像。默认设置为 2。
- **extended**：一个布尔值，指定是计算基本（64 元素）还是扩展（128 元素）描述符。默认为 0（基本）。
- **upright**：另一个布尔值，决定是否计算每个特征的方向。将其设置为 1 会禁用方向计算，这会显著加快处理速度，特别是在立体匹配或图像拼接中可以假设方向相似的情况下。

## 关键点检测与匹配

函数 **detectAndCompute()** 可用于从灰度输入图像中定位关键点并生成其描述符。一旦获得描述符，就可以使用 **cv2.BFMatcher()** 执行特征集之间的匹配，这是一个暴力匹配器，它比较描述符并为每个描述符找到最接近的匹配。为了提高准确性，特别是在过滤模糊匹配时，**knnMatch()** 检索按距离递增排序的 k 个最佳匹配。这个过程使得通过单应性估计和变换扭曲来对齐图像成为可能，就像使用 ORB 或 SIFT 等其他特征检测方法一样。

接下来的代码演示了使用 **SURF** 关键点和描述符对齐两张 **康纳克神庙** 图像。下一个代码片段展示了 SURF 在图像配准任务中的实际应用，特别是在处理尺度和旋转变化时：

```python
import numpy as np
# pip install opencv-python==3.4.2.17 opencv-contrib-python==3.4.2.17
import cv2
print(cv2.__version__)
# 3.4.2

from matplotlib import pyplot as plt

img1 = cv2.imread('images/konark_big.jpg') # 查询图像
img2 = cv2.imread('images/konark_small.jpg') # 训练图像

img1_gray = cv2.cvtColor(img1, cv2.COLOR_BGR2GRAY)
img2_gray = cv2.cvtColor(img2, cv2.COLOR_BGR2GRAY)

# 创建一个 SURF 检测器对象
surf = cv2.xfeatures2d.SURF_create(400)
```

# 使用 SURF 寻找关键点和描述符
kp1, des1 = surf.detectAndCompute(img1_gray,None)
kp2, des2 = surf.detectAndCompute(img2_gray,None)

# 使用默认参数的 BFMatcher
bf = cv2.BFMatcher()
matches = bf.knnMatch(des1,des2, k=2)

# 应用比率测试
good = []
for m,n in matches:
    if m.distance < 0.75*n.distance:
        good.append([m])

# cv2.drawMatchesKnn 期望匹配结果为列表的列表。
img3 = cv2.drawMatchesKnn(img1,kp1,img2,kp2,good,None,flags=2)

plt.figure(figsize=(20,10))
plt.imshow(cv2.cvtColor(img3, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('使用 SURF 特征进行图像匹配', size=20)
plt.show()

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_334_0.png)

**图 5.9：** 使用 SURF 特征匹配对齐图像

## 使用 kornia 的 DISK 特征

**DISK（离散关键点）** 是一种学习型的局部特征提取方法，它使用深度神经网络联合检测关键点和计算描述符，并通过基于**策略梯度**的**强化学习**方法进行训练。与**SIFT**或**ORB**等手工设计的方法不同，**DISK** 是端到端训练的，旨在最大化下游匹配性能，使其在图像匹配和定位等各种任务中都非常有效和鲁棒。DISK 流程如下：

- **关键点检测与描述：** 神经网络从输入图像中联合预测关键点和相应的描述符。关键点通过学习的采样策略离散地选择，描述符则从局部图像块中提取。
- **强化学习训练：** 网络使用策略梯度进行训练，直接优化基于成功匹配结果的奖励，而不是启发式方法或代理损失。
- **鲁棒匹配：** 描述符和关键点针对鲁棒性和判别力进行了优化，使其适用于具有挑战性的现实世界图像对齐场景。

在本节中，我们将使用 **kornia** 库进行 DISK 特征提取和匹配。首先，如果尚未安装，请使用 **pip** 安装 **kornia**。导入所有需要的库，包括 **kornia** 和 opencv-python。请在 GPU（例如 Google Colab）上运行以下代码，以获得更快的执行速度：

```
# 在 colab 中运行
# 如果尚未安装库，请取消注释以下两行进行安装
# !pip install kornia
# !pip install kornia_moons --no-deps
import cv2
import kornia as K
import kornia.feature as KF
import matplotlib.pyplot as plt
import numpy as np
import torch
from kornia.feature.adalam import AdalamFilter
from kornia_moons.viz import *

device = K.utils.get_cuda_or_mps_device_if_available()
print(device)
# cuda:0
```

现在，让我们逐步理解以下 Python 实现：

1.  首先，使用 **kornia.io.load_image()** 函数加载要匹配的图像。
2.  使用 **KF.DISK.from_pretrained()** 函数加载一个预训练模型（使用深度图监督进行端到端训练）。
3.  拼接输入图像，并通过在模型上运行前向传播来提取 DISK 特征（这里我们使用了 **num_features=2048** 来检测最多 2048 个特征）。
4.  使用 **laf_from_center_scale_ori()** 函数，根据关键点的中心、尺度和方向创建 **kornia 局部仿射帧（LAF）**。LAF 表示与图像区域相关的局部坐标系，特别用于局部特征提取和匹配，它由中心、尺度和方向定义。它提供了局部图像块的几何描述，允许在不同图像、尺度和方向之间进行鲁棒的特征匹配。
5.  最后，使用 **kornia.feature.match_adalam()** 函数计算描述符匹配，然后应用 **自适应局部仿射匹配（AdaLAM）** 过滤。**AdaLAM** 算法是一种用于局部特征匹配的离群点剔除方法，旨在高效地过滤从描述符获得的匹配中的离群点。该函数接受的参数有：
    a. **desc1 和 desc2**：张量，图像描述符。
    b. **lafs1 和 lafs2**：张量，对应的 **LAFs**。
    c. **config（可选）**：包含 **AdaLAM** 配置的字典，默认为 **None**。
    d. **dm（可选）**：保存 **desc1** 中每个描述符与 **desc2** 中每个描述符之间的距离。如果未提供距离矩阵（**dm**），则使用 **torch.cdist()** 函数计算它。
6.  该函数返回匹配描述符之间的距离，以及索引（这里它找到了初步匹配，如下一个代码片段所示）：

```
img1 = K.io.load_image("images/tom_jerry.jpg", K.io.ImageLoadType.RGB32, device=device)[None, ...]
img2 = K.io.load_image("images/tom_jerry_affine.jpg", K.io.ImageLoadType.RGB32, device=device)[None, ...]

disk = KF.DISK.from_pretrained("depth").to(device)

hw1 = torch.tensor(img1.shape[2:], device=device)
hw2 = torch.tensor(img2.shape[2:], device=device)

adalam_config = KF.adalam.get_adalam_default_config()
adalam_config["force_seed_mnn"] = False
adalam_config["search_expansion"] = 16
adalam_config["ransac_iters"] = 256

num_features = 2048

with torch.inference_mode():
    inp = torch.cat([img1, img2], dim=0)
    features1, features2 = disk(inp, num_features, pad_if_not_divisible=True)
    kps1, descs1 = features1.keypoints, features1.descriptors
    kps2, descs2 = features2.keypoints, features2.descriptors
    lafs1 = KF.laf_from_center_scale_ori(kps1[None], 96 * torch.ones(1, len(kps1), 1, 1, device=device))
    lafs2 = KF.laf_from_center_scale_ori(kps2[None], 96 * torch.ones(1, len(kps2), 1, 1, device=device))
    dists, idxs = KF.match_adalam(descs1, descs2, lafs1, lafs2, hw1=hw1, hw2=hw2, config=adalam_config)

print(f"{idxs.shape[0]} 个初步匹配，使用 DISK AdaLAM")
# 198 个初步匹配，使用 DISK AdaLAM
```

7.  使用 **get_matching_keypoints()** 函数，根据返回的索引提取匹配的关键点。
8.  使用 **cv2.findFundamentalMat()** 函数从匹配点中找出内点。它还从两幅图像中的对应点计算**基础矩阵**（它表示两幅立体图像中对应点之间的内在关系，编码了支配它们对应关系的**对极几何**）。该函数接受多个输入参数，以下是重要的几个：
    a. **points1**：第一幅图像中点的 Numpy 数组。
    b. **points2**：第二幅图像中对应点的 Numpy 数组。
    c. **method**：用于计算基础矩阵的算法，可用的算法有：
        i. **cv2.FM_8POINT**：使用八点算法。此方法需要至少 8 个对应点。
        ii. **cv2.FM_RANSAC**：使用 **RANSAC** 算法。此方法对离群点更鲁棒。
        iii. **cv2.USAC_MAGSAC**：使用 **M-估计随机采样一致性（MAGSAC）** 算法，这是 RANSAC 的扩展，它结合了 M-估计器，M-估计器是数据误差分布的鲁棒估计器。通常，M-估计器比简单的最小二乘法对离群点提供更强的鲁棒性。
    d. **ransacReprojThreshold**：RANSAC 中使用的重投影阈值。这是在 **RANSAC** 算法期间，将一个点对视为**内点**所允许的最大重投影误差。典型值：0.5 到 3.0（这里我们使用了值 0.5，可以更改该值以查看对获得匹配的影响）。
    e. **confidence**：（可选）置信度水平，介于 0 和 1 之间，用于 RANSAC 算法（默认：0.99 或 0.999）。它是算法产生有用结果的概率。
该函数返回：
- **F**：基础矩阵（3×3）。
- **Mask**：**内点掩码**，其中 **1 = 内点，0 = 离群点**。

可以使用函数返回的二进制掩码来识别内点匹配，其中 1 表示内点，0 表示离群点。从下一个代码片段可以看出，在 198 个初步匹配中，只有 71 个被认为是**内点**。
现在，请参考下一个代码片段：

```
def get_matching_keypoints(kp1, kp2, idxs):
    mkpts1 = kp1[idxs[:, 0]]
    mkpts2 = kp2[idxs[:, 1]]
    return mkpts1, mkpts2

mkpts1, mkpts2 = get_matching_keypoints(kps1, kps2, idxs)

Fm, inliers = cv2.findFundamentalMat(
    mkpts1.detach().cpu().numpy(), mkpts2.detach().cpu().numpy(),
    cv2.USAC_MAGSAC, 0.5, 0.999, 100000) # 1.0
inliers = inliers > 0
print(f"{inliers.sum()} 个内点，使用 DISK")
# 71 个内点，使用 DISK
```

9.  最后，使用 **draw_LAF_matches()** 函数绘制检测到的关键点之间的匹配，如下一个代码片段所示：

```
draw_LAF_matches(
    KF.laf_from_center_scale_ori(kps1[None].cpu()),
    KF.laf_from_center_scale_ori(kps2[None].cpu()),
    idxs.cpu(),
    K.tensor_to_image(img1.cpu()),
    K.tensor_to_image(img2.cpu()),
    inliers,
    draw_dict={"inlier_color": (0.2, 1, 0.2),
               "tentative_color": (1, 1, 0.2, 0.3),
               "feature_color": None, "vertical": False},
)
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

## 使用pystackreg进行图像配准以实现图像颜色通道对齐

在本节中，我们将探讨如何利用图像配准库**pystackreg**来对齐错位的颜色通道图像。我们将使用**普罗库丁-戈尔斯基**收藏中的图像作为输入，其中的红、绿、蓝通道是分别拍摄的，通常存在明显的错位。这里将使用**pystackreg**库，通过刚性（平移）变换，将RGB图像的绿色和蓝色颜色通道对齐到一个共同的参考通道——通常是红色通道。以下是颜色通道对齐的步骤：

1.  如果尚未安装，请使用**pip**安装**pystackreg**。导入所需的库和模块。
2.  使用函数**skimage.io.imread()**读取鸟类的RGB图像（颜色通道错位）。将RGB图像分割为其各个通道。
3.  假设颜色通道仅因平移而错位，让我们使用平移变换（实例化一个**StackReg**对象，类型为**StackReg.TRANSLATION**，以应用平移对齐）。
4.  使用方法**register_transform()**来对齐颜色通道。传递给它的第一个参数是固定/参考图像（此处为红色通道），第二个参数是移动图像（此处分别为绿色和蓝色通道）。
5.  将对齐（配准）后的绿色和蓝色通道与参考红色通道合并，以获得颜色通道对齐的图像。使用**skimage.util.crop()**函数裁剪图像（该函数接受一个元组参数，表示从输入**numpy ndarray**的每个轴的左侧和右侧裁剪多少像素），以去除不美观的边框（移除对齐伪影）。

请参考以下Python代码片段：

```python
from pystackreg import StackReg
from skimage import io
from skimage.util import crop

im = io.imread('images/birds.jpg')
r, g, b = im[...,0], im[...,1], im[...,2]

# load reference and "moved" image
# Translational transformation
sr = StackReg(StackReg.TRANSLATION)
g_ = sr.register_transform(r, g)
b_ = sr.register_transform(r, b)

im_rec = im.copy()
im_rec[...,1], im_rec[...,2] = g_, b_

im_rec = crop(im_rec, ((50, 50), (20, 20), (0,0)), copy=False)
plt.figure(figsize=(18,7))
plt.gray()
plt.imshow(np.hstack((r, g, g_, b, b_)), plt.axis('off'))
plt.show()
plt.figure(figsize=(15,8))
plt.subplots_adjust(0,0,1,0.95,0.02,0.02)
plt.subplot(121), plt.imshow(im, aspect='auto'), plt.axis('off')
plt.title('original image', size=20)
plt.subplot(122), plt.imshow(im_rec, aspect='auto'), plt.axis('off')
plt.title('color-corrected image', size=20)
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

前面的*图5.11*展示了原始的颜色通道错位图像、对齐后的绿色和蓝色通道，以及裁剪后的颜色通道对齐（颜色校正）输出图像。可以看出，颜色通道现在对齐得好多了，输出图像看起来比原始输入图像模糊程度大大降低。

## 使用pyelastix进行可变形图像配准

**PyElastix**是**Elastix**非刚性图像配准工具包的Python包装器（接口）。为了正常工作，它需要安装Elastix命令行工具并使其在系统环境变量中可访问。你可以从以下链接下载Elastix：[https://github.com/SuperElastix/elastix/releases/tag/5.1.0](https://github.com/SuperElastix/elastix/releases/tag/5.1.0)。（根据你的操作系统选择正确的ZIP文件并解压。然后，通过将路径字符串追加到**os.environ["PATH"]**，将可执行文件的路径添加到环境变量**PATH**中。接下来，如果尚未安装，请使用**pip**安装**pyelastix**。在这个例子中，我们将使用两张手掌图像（一张作为固定/参考图像，另一张作为移动图像），并使用非刚性（可变形）图像配准将移动图像与固定图像对齐。以下是步骤：

1.  使用函数**imageio.imread()**读取固定（参考）和移动输入图像，并将它们转换为灰度图像。
2.  使用函数**pyelastix.register()**，该函数接受移动图像和固定图像作为参数，以及**parameters**参数。我们将使用通过**pyelastix.get_default_params()**获得的默认配准参数，并将**NumberOfResolutions**设置为3（以控制多分辨率配准级别）。该函数返回配准到固定图像的移动图像，以及位移场（在x和y方向上）。
3.  绘制输入的固定和移动图像（叠加显示）、输出的配准图像和位移场，如以下代码片段所示：

```python
# ! pip install pyelastix
import pyelastix
import os
from skimage.color import rgb2gray
import imageio
import numpy as np
import matplotlib.pylab as plt

os.environ["PATH"] += os.pathsep + 'elastix-5.1.0-win64'

im_fixed = imageio.imread('images/hands1.jpg')
im_moving = imageio.imread('images/hands2.jpg')

im_fixed, im_moving = rgb2gray(im_fixed), rgb2gray(im_moving)

# Get default params and adjust
params = pyelastix.get_default_params()
params.NumberOfResolutions = 3
print(params)
# <10 parameters>
# Metric: 'AdvancedMattesMutualInformation'
# NumberOfHistogramBins: 32
# ImageSampler: 'RandomCoordinate'
# NumberOfSpatialSamples: 2048
# NewSamplesEveryIteration: True
# NumberOfResolutions: 3
# Transform: 'BSplineTransform'
# FinalGridSpacingInPhysicalUnits: 16
# Optimizer: 'AdaptiveStochasticGradientDescent'
# MaximumNumberOfIterations: 500
# Found elastix version: 4.900 in 'elastix.exe'
# Register!
im_reg, field = pyelastix.register(im_moving, im_fixed, params, verbose=0)
```

```python
# Visualize the result
fig = plt.figure(figsize=(15,8));
plt.gray()
plt.clf()
plt.subplot(231); plt.imshow(im_fixed), plt.axis('off')
plt.title('fixed image', size=20)
plt.subplot(232); plt.imshow(im_moving), plt.axis('off')
plt.title('moving image', size=20)
plt.subplot(233); plt.imshow(im_reg), plt.axis('off')
plt.title('registered image', size=20)
plt.subplot(234)
plt.imshow(np.dstack((im_fixed, im_moving, im_reg)))
plt.axis('off'), plt.title('comparing fixed, moving, reg', size=20)
plt.subplot(235); plt.imshow(field[0]), plt.axis('off')
plt.title('field-X', size=20)
plt.subplot(236); plt.imshow(field[1]), plt.axis('off')
plt.title('field-Y', size=20)
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

**图5.12：** *使用pyelastix进行可变形图像配准*

> **注意：** 函数`pyelastix.get_default_params()`**提供了一个默认参数字典，专为使用B样条变换的非刚性图像配准而定制。** 这些参数旨在为通用的可变形配准任务提供一个稳健的起点。我们可以通过修改返回的字典来自定义配准过程的各个方面，例如优化器、相似性度量和插值方法。这种灵活性允许适应特定的配准需求，包括涉及解剖结构变异性的应用（如对齐医学扫描图像），或由于局部变形而需要非刚性对齐的场景。

## 使用SimpleITK进行图像配准

在本节中，我们将使用**SimpleITK**库来执行非刚性配准。**SimpleITK**提供两种非刚性配准方式：

- **基于ITKv4的配准框架**：支持自由形变、基于**B样条**和**Demons**算法。
- **独立的Demons滤波器**：一组独立于配准框架的Demons滤波器（包括**DemonsRegistrationFilter**、**DiffeomorphicDemonsRegistrationFilter**、**FastSymmetricForcesDemonsRegistrationFilter**和**SymmetricForcesDemonsRegistrationFilter**）。

我们将演示如何实现每种方式中的一种非刚性配准方法。

### 使用B样条

B样条在医学和自然图像中建模局部变形方面很受欢迎。然而，它们涉及大量参数，使得变形的优化更加复杂和耗时。为了解决这个问题，采用了**多分辨率B样条**方法，该方法在较低分辨率下以较少的参数开始配准过程。

在初始阶段，变换使用较粗的网格，随着配准的进行，B样条控制点在逐渐更高的分辨率下重新采样。这种自适应策略，结合图像配准过程的多级特性，可以高效地解决广泛的配准问题。

多级配准技术允许在每一级调整各种参数，包括收缩因子、平滑sigma值、采样百分比以及B样条分辨率本身。该过程从低分辨率的B样条变换开始，分辨率在每一级增加，通常每一步翻倍。例如，如果最终分辨率级别设置为5，则每一级的分辨率缩放因子可能从1增加到2、4，依此类推。

在配准的每个阶段监控变换至关重要。当**SetInitialTransformAsBSpline()**中的**inPlace=True**选项被激活时，变换在配准过程中会持续更新，从而可以观察当前的变换，并在需要时在事件命令中应用它。

在处理过程中，为所有图像使用一致的像素类型，可确保在应用组合滤镜（compose filter）等滤镜时保持兼容性，这在合并图像或执行多阶段变换时通常是必需的。

这种自适应B样条方法有助于高效管理复杂的图像变形任务，使配准过程更具可扩展性和灵活性。

接下来的代码片段使用**SimpleITK**中的**BSplineTransform**进行图像配准。需要使用整除运算符（//）来确保所有三幅图像具有相同的像素类型，这是组合滤镜（**sitk.Compose()**）所要求的。

```python
import SimpleITK as sitk
import sys, os

fixed = sitk.ReadImage('images/hands1.jpg', sitk.sitkFloat32)
moving = sitk.ReadImage('images/hands2.jpg', sitk.sitkFloat32)

transform_domain_mesh_size = [2] * fixed.GetDimension()
tx = sitk.BSplineTransformInitializer(fixed, transform_domain_mesh_size)

print(f"Initial Number of Parameters: {tx.GetNumberOfParameters()}")
# Initial Number of Parameters: 50

registration_method = sitk.ImageRegistrationMethod()
registration_method.SetMetricAsJointHistogramMutualInformation()
registration_method.SetOptimizerAsGradientDescentLineSearch(5.0, 100,
                                                            convergenceMinimumValue=1e-4, convergenceWindowSize=5)
registration_method.SetInterpolator(sitk.sitkLinear)
registration_method.SetInitialTransformAsBSpline(tx, inPlace=True,
                                                 scaleFactors=[1, 2, 5])
registration_method.SetShrinkFactorsPerLevel([4, 2, 1])
registration_method.SetSmoothingSigmasPerLevel([4, 2, 1])

outTx = registration_method.Execute(fixed, moving)

resampler = sitk.ResampleImageFilter()
resampler.SetReferenceImage(fixed)
resampler.SetInterpolator(sitk.sitkLinear)
resampler.SetDefaultPixelValue(100)
resampler.SetTransform(outTx)

out = resampler.Execute(moving)

simg1 = sitk.Cast(sitk.RescaleIntensity(fixed), sitk.sitkUInt8)
simg2 = sitk.Cast(sitk.RescaleIntensity(moving), sitk.sitkUInt8)
simg3 = sitk.Cast(sitk.RescaleIntensity(out), sitk.sitkUInt8)

# Visualize the result
fig = plt.figure(figsize=(15,6))
plt.gray()
plt.clf()
plt.subplot(131)
plt.imshow(sitk.GetArrayFromImage(sitk.Compose(simg1, simg2,
                                              simg1 // 2.0 + simg2 // 2.0)))
plt.axis('off'), plt.title('fixed and moving image', size=20)
plt.subplot(132); plt.imshow(sitk.GetArrayFromImage(out)), plt.axis('off')
plt.title('registered image', size=20)
plt.subplot(133)
plt.imshow(sitk.GetArrayFromImage(sitk.Compose(simg1, simg3,
                                              simg1 // 2.0 + simg3 // 2.0)))
plt.axis('off'), plt.title('fixed and registered image', size=20)
plt.suptitle('Image Registration with SimpleITK BSpline', size=22)
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_346_0.png)

**图 5.13：** *使用SimpleITK B样条进行图像配准*

上图显示了配准前后浮动图像叠加在固定图像上的情况——观察配准后图像的对齐效果远优于初始浮动图像。

## 使用Demons算法

在本节中，我们将探讨如何使用**SimpleITK**中的**FastSymmetricForcesDemonsRegistrationFilter()**应用快速对称力Demons算法进行可变形图像配准。与传统算法不同，该方法使用对称力，而非非对称位移假设。该算法的关键参数包括迭代次数（通过**SetNumberOfIterations()**方法配置）和总位移场的高斯平滑标准差（通过**SetStandardDeviations()**设置）。额外的控制选项允许对弹性模型的正则化或粘性模型的更新场进行平滑微调。Demons算法的核心假设是图像中对应点的强度相等。为了解决这一假设问题，在配准前应用了直方图匹配（**HistogramMatchingImageFilter()**）以使图像更具可比性。当强度相似性假设不成立时，这种方法特别有用。此外，可以采用命令设计模式来跟踪配准过程的进度。

下一个代码片段中使用的固定输入图像是**Lena**图像，浮动图像是该图像的扭曲版本。使用**demons**算法将浮动图像与固定图像进行配准。显示配准后的图像，以及固定图像和浮动图像。

现在，让我们深入实现，使用以下代码片段：

```python
import SimpleITK as sitk
import sys, os

fixed = sitk.ReadImage('images/lenag2.png', sitk.sitkFloat32)
moving = sitk.ReadImage('images/lenag1.png', sitk.sitkFloat32)

matcher = sitk.HistogramMatchingImageFilter()
matcher.SetNumberOfHistogramLevels(1024)
matcher.SetNumberOfMatchPoints(7)
matcher.ThresholdAtMeanIntensityOn()
moving = matcher.Execute(moving, fixed)

transformDomainMeshSize = [2] * fixed.GetDimension()
tx = sitk.BSplineTransformInitializer(fixed, transformDomainMeshSize)

print(f"Initial Number of Parameters: {tx.GetNumberOfParameters()}")
# Initial Number of Parameters: 50

# The basic Demons Registration Filter
# Note there is a family of Demons Registration algorithms in
# SimpleITK
demons = sitk.FastSymmetricForcesDemonsRegistrationFilter()
demons.SetNumberOfIterations(200)
# Standard deviation for Gaussian smoothing of displacement field
demons.SetStandardDeviations(1.0)

displacement_field = demons.Execute(fixed, moving)

print(f"Number Of Iterations: {demons.GetElapsedIterations()}")
print(f" RMS: {demons.GetRMSChange()}")
# Number Of Iterations: 200
# RMS: 0.2871094570605489

outTx = sitk.displacement_fieldTransform(displacement_field)

resampler = sitk.ResampleImageFilter()
resampler.SetReferenceImage(fixed)
resampler.SetInterpolator(sitk.sitkLinear)
resampler.SetDefaultPixelValue(100)
resampler.SetTransform(outTx)

out = resampler.Execute(moving)
simg1 = sitk.Cast(sitk.RescaleIntensity(fixed), sitk.sitkUInt8)
simg2 = sitk.Cast(sitk.RescaleIntensity(moving), sitk.sitkUInt8)
simg3 = sitk.Cast(sitk.RescaleIntensity(out), sitk.sitkUInt8)

# Visualize the result
fig = plt.figure(figsize=(15,9))
plt.gray()

plt.clf()
plt.subplot(231); plt.imshow(sitk.GetArrayFromImage(fixed))
plt.axis('off')
plt.title('fixed image', size=20)
plt.subplot(232); plt.imshow(sitk.GetArrayFromImage(moving))
plt.axis('off'), plt.title('moving image', size=20)
plt.subplot(233)
plt.imshow(sitk.GetArrayFromImage(sitk.Compose(simg1, simg2,
                                              simg1 // 2.0 + simg2 // 2.0)))
plt.axis('off'), plt.title('fixed and moving image', size=20)
plt.subplot(234); plt.imshow(sitk.GetArrayFromImage(out)), plt.axis('off')
plt.title('registered image', size=20)
plt.subplot(235)
plt.imshow(sitk.GetArrayFromImage(sitk.Compose(simg1, simg3,
                                              simg1 // 2.0 + simg3 // 2.0)))
plt.axis('off'), plt.title('fixed and registered image', size=20)
plt.suptitle('Image Registration with SimpleITK Demon', size=22)
plt.tight_layout()
plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_348_0.png)

**图 5.14：** 使用SimpleITK Demon进行图像配准

## 使用tensorflow/keras的VoxelMorph进行深度可变形图像配准

图像配准涉及将不同的数据集对齐到一个公共坐标系中。这些对齐可以是简单的刚性变换（如平移和旋转），也可以是更复杂的变换（如仿射（剪切）或单应性变换），甚至是可变形模型。可变形配准的目标是计算源图像和目标图像之间的逐像素位移场。当应用于源图像时，此位移场确保源图像和目标图像尽可能匹配，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_349_0.png)

**图 5.15：** *可变形配准示意图*

在本节中，我们将探讨一种使用**深度学习**进行可变形图像配准的最先进技术。下图展示了为可变形图像配准设计的深度学习流程的训练过程示意图：

## 训练用于配准的CNN

让我们首先了解如何训练一个深度CNN来执行图像配准：

1.  为了执行图像配准，一对图像——一幅源图像（移动图像）和一幅目标图像（固定图像）——被作为输入提供给配准网络，通常是一个**卷积神经网络（CNN）**，例如**U-Net**。该网络处理输入对并生成一个**位移场**，这是一个张量，将源图像中的每个像素 $(x,y)$ 映射到 $(\Delta x, \Delta y)$，即一个位移向量。
2.  利用位移场，可以通过为每个像素计算新的像素坐标 $(x', y') = (x + \Delta x, y + \Delta y)$ 来变换源图像。然后在这些新坐标处对源图像进行采样，以生成变形后的图像。此变换在变形层中执行（如*图5.16*所示）。
3.  为了评估配准质量并为网络提供优化目标，采用了一个**损失**函数。用于图像配准的两个常见损失函数如下（同样见*图5.16*）：
    a.  **均方误差（MSE）**是一种逐像素的损失度量，它逐像素比较两幅图像，并量化两幅图像对应像素强度之间差异的平方的平均值。完美匹配的结果是MSE为0。
    b.  **归一化互相关（NCC）**是一种相似性度量，它评估当一幅图像相对于另一幅图像移动时，两个图像块或信号的对齐程度，作为它们相对位移的函数，类似于两个函数之间卷积的概念。
4.  这些**损失**函数在训练过程中指导网络，通过使用**反向传播**更新CNN的权重，来改善源图像和目标图像的对齐。
5.  要训练可变形图像配准网络，需遍历训练数据集，并对每个源、目标图像对执行步骤1-4。

## 使用训练好的CNN进行预测

给定一对（移动，固定）测试图像，训练好的网络预测配准后的（输出）图像和位移场。
让我们实例化**VoxelMorph**，这是一个用于深度可变形图像配准的**CNN**（卷积神经网络），使用**voxelmorph**库（如果尚未安装，请使用**pip**安装）。按照以下步骤在该网络上运行训练和推理：

1.  我们需要**tensorflow 2.0**（或更高版本）来实现。手写数字数据集**MNIST**（每张数字图像尺寸为28×28）将用作输入数据集。我们将使用一个子集（例如，仅使用标签为8的图像，如下一个代码片段所示）来训练网络。
2.  下一个代码片段从数据集中创建训练/测试划分，并将图像填充到最近的2的幂次方尺寸，即32×32：

```python
# install voxelmorph, it will install dependencies: neurite and pystrum
# !pip install voxelmorph
import os, sys

# third party imports
import numpy as np
import tensorflow as tf

assert tf.__version__.startswith('2.'), 'We need Tensorflow 2.0+'

# local imports
import voxelmorph as vxm
import neurite as ne

from tensorflow.keras.datasets import mnist

# load MNIST data.
# Split the data into train and test.
(x_train_load, y_train_load), (x_test_load, y_test_load) = mnist.load_data()

x_train_load = x_train_load / x_train_load.max()
x_test_load = x_test_load / x_test_load.max()

digit_sel = 8

# extract only instances of the digit 8
x_train = x_train_load[y_train_load==digit_sel, ...]
y_train = y_train_load[y_train_load==digit_sel]
x_test = x_test_load[y_test_load==digit_sel, ...]
y_test = y_test_load[y_test_load==digit_sel]

# let's get some shapes to understand what we loaded.
print('shape of x_train: {}, y_train: {}'.format(x_train.shape, y_train.shape))
# shape of x_train: (5851, 28, 28), y_train: (5851,)

nb_val = 1000  # keep 1,000 subjects for validation
x_val = x_train[-nb_val:, ...]  # this indexing means "the last nb_val
                                # entries" of the zeroth axis
y_val = y_train[-nb_val:]
x_train = x_train[:-nb_val, ...]
y_train = y_train[:-nb_val]

pad_amount = ((0, 0), (2,2), (2,2))

# fix data
x_train = np.pad(x_train, pad_amount, 'constant')
x_val = np.pad(x_val, pad_amount, 'constant')
x_test = np.pad(x_test, pad_amount, 'constant')
# verify
print('shape of training data', x_train.shape)
# shape of training data (4851, 32, 32)
```

3.  让我们创建一个**U-Net**框架（使用函数**voxelmorph.networks.VxmDense()**，指定输入形状和**nbfeatures**来定义编码器和解码器网络中的层）。
4.  要使用的损失函数是**voxelmorph.losses.MSE()**和**voxelmorph.losses.Grad('l2')**，用于计算损失，要使用的优化器是**Adam**。
5.  让我们使用**tf.keras.utils.plot_model()**函数绘制网络架构，使用以下代码片段：

```python
# configure unet input shape (concatenation of moving and fixed images)
ndim = 2
unet_input_features = 2
inshape = (*x_train.shape[1:], unet_input_features)

# configure unet features
nb_features = [
    [32, 32, 32, 32],      # encoder features
    [32, 32, 32, 32, 32, 16] # decoder features
]

# build model using VxmDense
inshape = x_train.shape[1:]
vxm_model = vxm.networks.VxmDense(inshape, nb_features, int_steps=0)

# voxelmorph has a variety of custom loss classes
losses = [vxm.losses.MSE().loss, vxm.losses.Grad('l2').loss]

# usually, we have to balance the two losses by a hyper-parameter
lambda_param = 0.05
loss_weights = [1, lambda_param]

vxm_model.compile(optimizer='Adam', loss=losses, loss_weights=loss_weights)

tf.keras.utils.plot_model(vxm_model, to_file='model.png', show_shapes=True)
```

参考下图，了解深度神经网络（U-Net）框架的架构：

**图5.17：** *U-Net架构*

6.  下一个代码块中显示的函数**plot_history()**可用于可视化损失随训练轮次（训练历史）的下降情况。
7.  函数**vxm_data_generator()**是一个Python生成器（它使用**yield**关键字延迟生成值，通过一次生成一个值而不是将所有值存储在内存中来实现高效的内存使用），它将用于生成**训练**数据（CNN的输入和输出），稍后用于生成**验证**数据。它接收大小为[N,H,W]的数据，并为我们的自定义**voxelmorph**模型生成数据。请注意，我们需要为每个输入和每个输出提供**numpy**数据。
8.  该函数生成元组**(inputs, outputs)**，其中：
    a.  变量**inputs**被赋值为元组**(moving, fixed)**图像，大小分别为**[batch_size, H, W, 1]**和**[batch_size, H, W, 1])**。它作为CNN的输入图像对（此处*H = W = 32*，默认**batch_size=32**）。
    b.  变量**outputs**被赋值为元组**(moved**图像，零梯度**displacement**场)，大小分别为**[batch_size, H, W, 1]**和**[batch_size, H, W, 2]**，用作CNN对应的输出图像对。
9.  U-Net的输出将是**(fixed, φ)**，其中φ是**位移场**（在*x*和*y*方向上）。输出元组中的第一项指的是配准后的图像，我们希望它接近**固定**图像。
10. 位移场初始化为零。在训练过程开始之前，使用函数**ne.plot.slices()**绘制**移动**（待对齐）、**固定**（参考）、目标（配准/对齐）的真实图像以及位移场（例如，在*x*方向上）。

```python
def plot_history(hist, loss_name='loss'):
    plt.figure()
    plt.plot(hist.epoch, hist.history[loss_name], '.-')
    plt.ylabel('loss', size=20)
    plt.xlabel('epoch', size=20)
    plt.grid()
    plt.show()

def vxm_data_generator(x_data, batch_size=32):

    # preliminary sizing
    vol_shape = x_data.shape[1:] # extract data shape
    ndims = len(vol_shape)

    # prepare a zero array the size of the deformation
    zero_phi = np.zeros([batch_size, *vol_shape, ndims])
```

```python
while True:
    # 准备输入：图像尺寸需为 [batch_size, H, W, 1]
    idx1 = np.random.randint(0, x_data.shape[0], size=batch_size)
    moving_images = x_data[idx1, ..., np.newaxis]
    idx2 = np.random.randint(0, x_data.shape[0], size=batch_size)
    fixed_images = x_data[idx2, ..., np.newaxis]
    inputs = [moving_images, fixed_images]

    # 准备输出（“真实”的移动图像）：
    # 当然，我们没有这个，但我们知道我们希望将
    # 生成的移动图像与固定图像进行比较。
    # 我们还希望惩罚变形场。
    outputs = [fixed_images, zero_phi]

    yield (inputs, outputs)

# 让我们测试一下
train_generator = vxm_data_generator(x_train)
in_sample, out_sample = next(train_generator)

print(len(in_sample), in_sample[0].shape)
# 2 (32, 32, 32, 1)

# 可视化
images = [img[0, :, :, 0] for img in in_sample + out_sample]
titles = ['moving', 'fixed', 'moved ground-truth (fixed)', 'zeros']
ne.plot.slices(images, titles=titles, cmaps=['gray'], do_colorbars=True);
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_356_0.png)

**图 5.18：** 使用 U-Net 进行深度图像配准

现在，让我们使用以下代码片段，通过调用模型的 **fit()** 方法，训练模型 10 个 epoch：

```python
nb_epochs = 10
steps_per_epoch = 100
hist = vxm_model.fit(train_generator, epochs=nb_epochs, steps_per_epoch=steps_per_epoch, verbose=2)
# Epoch 1/10
# 1/1 [==============================] - 0s 321ms/step
# 100/100 - 19s - loss: 0.0530 - vxm_dense_transformer_loss: 0.0506 -
# vxm_dense_flow_loss: 0.0481 - 19s/epoch - 194ms/step
# Epoch 2/10
# 1/1 [==============================] - 0s 31ms/step
# 100/100 - 14s - loss: 0.0234 - vxm_dense_transformer_loss: 0.0187 -
# vxm_dense_flow_loss: 0.0954 - 14s/epoch - 137ms/step
# Epoch 3/10
# 1/1 [==============================] - 0s 29ms/step
# 100/100 - 14s - loss: 0.0191 - vxm_dense_transformer_loss: 0.0144 -
# vxm_dense_flow_loss: 0.0941 - 14s/epoch - 135ms/step
# Epoch 4/10
# 1/1 [==============================] - 0s 29ms/step
# 100/100 - 13s - loss: 0.0175 - vxm_dense_transformer_loss: 0.0128 -
# vxm_dense_flow_loss: 0.0940 - 13s/epoch - 128ms/step
# Epoch 5/10
# 1/1 [==============================] - 0s 32ms/step
# 100/100 - 14s - loss: 0.0159 - vxm_dense_transformer_loss: 0.0113 -
# vxm_dense_flow_loss: 0.0924 - 14s/epoch - 137ms/step
# Epoch 6/10
# 1/1 [==============================] - 0s 31ms/step
# 100/100 - 14s - loss: 0.0151 - vxm_dense_transformer_loss: 0.0105 -
# vxm_dense_flow_loss: 0.0922 - 14s/epoch - 139ms/step
# Epoch 7/10
# 1/1 [==============================] - 0s 32ms/step
# 100/100 - 13s - loss: 0.0145 - vxm_dense_transformer_loss: 0.0099 -
# vxm_dense_flow_loss: 0.0924 - 13s/epoch - 129ms/step
# Epoch 8/10
# 1/1 [==============================] - 0s 29ms/step
# 100/100 - 14s - loss: 0.0137 - vxm_dense_transformer_loss: 0.0092 -
# vxm_dense_flow_loss: 0.0907 - 14s/epoch - 142ms/step
# Epoch 9/10
# 1/1 [==============================] - 0s 87ms/step
# 100/100 - 14s - loss: 0.0135 - vxm_dense_transformer_loss: 0.0089 -
# vxm_dense_flow_loss: 0.0912 - 14s/epoch - 139ms/step
# Epoch 10/10
# 1/1 [==============================] - 0s 50ms/step
# 100/100 - 13s - loss: 0.0131 - vxm_dense_transformer_loss: 0.0086 -
# vxm_dense_flow_loss: 0.0913 - 13s/epoch - 127ms/step
```

网络训练完成后，就该使用 **prediction** 来配准/对齐图像了。为此，我们将使用验证数据集中的图像（理想情况下，你应该使用留出的测试数据集，可以自己尝试一下）。从验证数据中生成（**moving**, **fixed**）图像对，作为网络的输入，并在网络（使用 **predict()** 方法）上运行一次前向传播，预测配准后的图像（即与固定图像对齐的移动图像）和位移场。

使用下一个代码片段绘制所有图像，以可视化对齐情况以及光流。此外，绘制损失随训练 epoch 的变化图，以查看在训练阶段 **loss** 函数如何随 epoch 减少。

```python
val_generator = vxm_data_generator(x_val, batch_size=1)
val_input, _ = next(val_generator)
val_pred = vxm_model.predict(val_input)
# 可视化
images = [img[0, :, :, 0] for img in val_input + val_pred] + \
    [np.dstack((val_input[0][0, :, :, 0], val_input[1][0, :, :, 0], \
        val_input[0][0, :, :, 0]/2 + val_input[1][0, :, :, 0]/2))] + \
    [np.dstack((val_input[1][0, :, :, 0], val_pred[0][0, :, :, 0], \
        val_input[1][0, :, :, 0]/2 + val_pred[0][0, :, :, 0]/2))]
titles = ['moving', 'fixed', 'moved', 'flow', 'before reg', 'after reg']
ne.plot.slices(images, titles=titles, cmaps=['gray'], do_colorbars=True, show=False)
ne.plot.flow([val_pred[1].squeeze()], width=5, show=False);
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_358_0.png)

**图 5.19：** *使用 VoxelMorph 进行图像配准*

## 结论

在本章中，我们讨论了各种特征提取技术及其在图像配准等重要图像处理和计算机视觉问题中的应用。你学习了如何使用 scikit-image、SimpleITK、cv2 等 Python 库实现 SURF、BRISK、BRIEF 等特征的提取。

本章详细探讨了图像特征提取及其应用，重点是图像配准。它首先介绍了不同类型的特征检测器和描述符，为有效的图像对齐奠定了基础。重点介绍了特征检测技术，包括 Harris 角点检测器和 Shi-Tomasi 角点检测器，并使用 OpenCV 实现以提取图像中的显著特征。

然后讨论转向图像配准，展示了使用经典和先进技术的实际实现。使用 OpenCV 和 Scikit-image 演示了使用 ORB 特征的配准，而使用 OpenCV 的 SURF 特征和使用 kornia 的 DISK 特征则展示了基于特征匹配的其他鲁棒方法。本章还介绍了使用 pystackreg 库进行颜色通道对齐，以实现错位图像通道的精确配准。

先进的配准技术包括使用 PyElastix 进行可变形图像配准，实现非刚性对齐的灵活变换。本章进一步探讨了使用 SimpleITK 进行配准，详细介绍了使用 B 样条进行平滑、灵活变换的方法，以及基于强度的 Demons 方法。最后，介绍了使用 VoxelMorph 的前沿深度可变形图像配准，利用 TensorFlow/Keras 在医学和其他复杂图像配准任务中实现最先进的结果。通过将传统方法与深度学习方法相结合，本章为读者提供了对特征提取及其应用的全面理解，使他们能够在研究和实际环境中应对各种图像配准挑战。

## 关键术语

Harris 角点，Shi-Tomasi，ORB，SURF，DISK，B 样条，Demons，VoxelMorph。

## 问题

1.  **ORB 的旋转不变性**：证明 ORB 具有旋转不变性。例如，取以下 *Victoria Memorial Hall* 的图像及其旋转版本作为输入图像。选择原始图像中检测到的单个 ORB 特征（例如，其仙女上的特征，将其标记为红色），证明在旋转图像中也能检测到相同的特征。你应该得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_360_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_360_1.png)

**图 5.20：** *ORB 特征的旋转不变性*

类似地，证明 **ORB** 也具有 **尺度不变性**。

2.  **查找近重复图像（可旋转/缩放）**：使用 ORB 特征查找近重复图像，例如从以下 *Victoria Memorial Hall* 和 *Taj Mahal* 的图像中查找。注意，有 2 张独特的图像，所有其他图像都是通过应用旋转/缩放/更改背景获得的。

![](img/17b0637b2571b87cf33e7a49631647a1_360_2.png)

**图 5.21：** *用于近重复图像检测的输入图像*

提取 ORB 特征描述符（例如，50 个特征），并将特征连接起来，从每张图像中获得一个单一向量。现在，使用最近邻算法（例如，来自 sklearn.neighbors.NearestNeighbors 的 ball_tree）查找图像中最接近的描述符，并显示找到的前 4 个（例如，*k* = 4）近重复图像，如下图所示。可以看出，使用 Victoria 图像（描述符向量）进行查询，会检索到所有通过旋转/缩放/更改原始图像背景获得的图像。

## 第六章
图像特征提取的应用

### 引言

正如*第五章，图像特征提取及其应用：图像配准*中所讨论的，图像特征提取涉及识别和编码图像中的重要元素（边缘、角点、斑块、纹理等），以创建一个简化的、信息丰富的表示。它在广泛的计算机视觉应用中发挥着关键作用，使得在静态和动态场景中都能进行对象的检测、识别和分析。通过从图像中分离出关键的视觉属性，特征提取为图像拼接、识别和检测等任务奠定了基础。本章深入探讨了特征提取技术的各种实际应用，重点介绍了它们在解决多媒体、安全和监控等领域的实际问题中的有效性。

### 结构

本章涵盖以下主题：

- 使用opencv-python创建全景图
- 使用Nimfa进行非负矩阵分解提取人脸特征
- 使用opencv-python和LBPH进行人脸识别
- 使用Gabor滤波器组进行人脸特征提取与识别
- 使用opencv-python比较HOG与HAAR-Cascade特征进行行人检测

### 目标

本章探讨图像特征提取技术的多种应用，重点关注其实现和实际效用。关键主题包括：使用opencv-python通过图像和视频拼接创建全景图，利用**非负矩阵分解**（NMF）进行人脸特征提取，以及使用opencv-python实现基于**局部二值模式直方图**（LBPH）的人脸识别。此外，还涵盖了使用**Gabor滤波器组**进行人脸特征提取与识别等高级方法，以及用于行人检测的**HOG**和**HAAR级联**特征的比较分析。学完本章后，你将获得实践经验，并深入了解如何在各种图像处理和计算机视觉任务中有效应用这些技术。

## 使用opencv-python创建全景图

**图像拼接**（也称为**图像镶嵌**）是指将多个重叠图像组合成一个（分段的）全景图像（也称为**图像马赛克**）的图像处理任务。图像拼接有三个主要组成部分：

- 配准图像，使对应特征精确对齐
- 确定相邻图像之间的重叠区域
- 混合重叠区域，以创建连贯、无伪影的合成图像

在本节中，我们将使用**opencv-python**中的**stitching**模块流水线来执行图像拼接，如*图6.1*所示。使用**Stitcher**类，可以配置和移除某些步骤，即根据特定需求调整拼接流水线。流水线中的所有构建模块都在**detail**命名空间中可用，可以单独组合和使用。

*图6.1：图像拼接流水线*

## 图像拼接

以下代码演示了图像拼接，这里我们使用**opencv-python**的**Stitcher.stitch()**方法将十一张图像拼接在一起，得到一张全景图像。涉及的步骤如下：

1. **创建拼接器对象**：如果你使用的是**OpenCV 3.x**，请使用**cv2.createStitcher()**；如果是**OpenCV 4.x**，则使用**cv2.Stitcher_create()**，来实例化一个**Stitcher**对象。如果你有可用的GPU，可以选择性地传递布尔参数**try_use_gpu=True**，这可以显著加速拼接过程。
2. **拼接图像**：在**Stitcher**对象上调用**stitch()**方法，并传递输入图像列表。此方法将尝试对齐并将图像组合成单个全景视图，并返回生成的全景图。
3. **检查拼接状态**：**stitch()**方法返回两个值：一个**状态**码和生成的全景图像。状态码指示拼接过程的成功或失败。根据OpenCV文档，可能的状态码有：
    a. **OK = 0**：拼接成功。
    b. **ERR_NEED_MORE_IMGS = 1**：在图像中检测到的关键点不足，需要额外的输入图像。
    c. **ERR_HOMOGRAPHY_EST_FAIL = 2**：用于单应性估计的**RANSAC**算法（该算法通过迭代选择点对应关系并剔除异常值，稳健地寻找图像之间的最佳变换）失败，可能是由于输入图像之间的关键点不足或匹配不佳。
    d. **ERR_CAMERA_PARAMS_ADJUST_FAIL = 3**：无法从输入图像估计相机参数。在这种情况下，提供更多图像可能会改善关键点检测和估计。
4. **处理全景图中的黑色边框**：即使在成功拼接之后，输出的全景图像通常也会有黑色边框，这是由对齐图像所需的透视变形造成的。要移除这些边框，你可以使用**wand**库的**Image**类中的**trim()**方法。传递参数**color=Color('rgb(0,0,0)')**和**percent_background=0.0**，将全景图像裁剪到其最小边界框，移除黑色区域，如下面的代码片段所示。

通过遵循这些步骤，你可以成功地将图像拼接成全景图，并清理拼接过程中可能产生的任何不必要的背景伪影。首先，让我们使用以下代码片段加载要拼接的图像，并用**matplotlib.pylab**显示它们：

```python
import numpy as np
import glob
import matplotlib.pylab as plt
import cv2
print(cv2.__version__)
# 3.4.2
from wand.image import Image
from wand.color import Color

# grab the paths to the input images and initialize our images list
images = [cv2.imread(img) for img in glob.glob('images/Imgp_*')]
print('Number of images to stitch: {}'.format(len(images)))
# Number of images to stitch: 11
fig = plt.figure(figsize=(20, 15))
for i in range(len(images)):
    plt.subplot(3,4,i+1)
    plt.imshow(images[i])
    plt.axis('off')

fig.subplots_adjust(left=0, right=1, bottom=0, top=0.95,
                    hspace=0.05, wspace=0.05)
plt.suptitle('Images to stitch', size=25)
plt.show()
```

如果你运行前面的代码片段，你应该会得到一个类似下图的图形，其中所有要拼接的图像都显示为子图：

**图6.2：** 11张待拼接的输入图像

现在，按照说明，使用以下代码片段运行**stitcher.stitch()**方法进行图像拼接：

```python
# initialize OpenCV's image stitcher object & perform image stitching
stitcher = cv2.createStitcher()
(status, stitched) = stitcher.stitch(images)
# if status is 0, then image stitching is successful
if status == 0:

    plt.figure(figsize=(20,10))
    plt.imshow(cv2.cvtColor(stitched, cv2.COLOR_BGR2RGB))
    plt.axis('off'), plt.title('Stitched output image', size=20)
    plt.tight_layout()
    plt.show()

    stitched = Image.from_array(stitched)
    stitched.trim(color=Color('rgb(0,0,0)'),
                percent_background=0.0, fuzz=0)
    stitched = np.array(stitched)

    # write the output stitched image to disk
    cv2.imwrite('images/output_panorama.jpg', stitched)
    plt.figure(figsize=(20,10))
    plt.imshow(cv2.cvtColor(stitched, cv2.COLOR_BGR2RGB))
    plt.axis('off')
    plt.title('Stitched output image (after trimming with wand)', size=20)
    plt.show()
```

**图5.22：** *使用ORB特征查找近似重复图像*

## 参考文献

1. https://stackoverflow.com/questions/41692063/what-is-the-difference-between-image-registration-and-image-alignment
2. https://cs.brown.edu/courses/cs129/2012/asgn/proj1/
3. https://www.loc.gov/pictures/search/?q=Prokudin+negative&sp=3&st=grid
4. https://github.com/SuperElastix/elastix/releases/tag/5.1.0
5. https://in.mathworks.com/help/images/ref/imregdemons.html
6. https://www.cs.cmu.edu/~galeotti/methods_course/ITK_Registration.pdf
7. https://openaccess.thecvf.com/content_CVPR_2019/papers/Bharath_MAGSAC_Marginalizing_Sample_Consensus_CVPR_2019_paper.pdf
8. https://stackoverflow.com/questions/37039224/attributeerror-module-object-has-no-attribute-xfeatures2d-python-opencv-2
9. https://dl.acm.org/doi/pdf/10.5555/3495724.3496919

## 加入我们的Discord空间

加入我们的Discord工作区，获取最新更新、优惠、全球科技动态、新版本发布以及与作者的交流会：

https://discord.bpbonline.com

size=20)
plt.tight_layout()
plt.show()
else: # 拼接失败，检测到的关键点不足
    print("图像拼接失败 ({})".format(status))

如果你运行前面的代码片段，你应该会得到一个图形，显示全景图像（包含和不包含边界伪影）如下：

![](img/17b0637b2571b87cf33e7a49631647a1_369_0.png)

## 视频拼接

视频拼接的一种直接方法是按顺序拼接来自输入视频的对应帧。这种方法假设输入视频：

- 具有相同的**每秒帧数 (FPS)**。
- 具有相同的持续时间，即相同的帧数。

拼接两个视频可以通过同步地拼接来自视频的各个帧来简单完成，前提是视频具有相同的 FPS 和长度。下一个代码片段演示了一个使用 **opencv-python** 和 **imageio** 的基本视频拼接流程，包含以下步骤：

1.  **确保帧率一致性**：断言视频具有相同的 FPS。使用 **imageio.get_reader()** 按顺序读取左右视频帧。
2.  **读取和调整帧大小**：将左右视频帧调整为相同的大小，以确保全景视图的一致性。
3.  **拼接帧**：使用 **Stitcher.stitch()** 方法对齐和混合每对帧。
4.  **追加拼接后的帧**：如果拼接成功，则将输出帧追加到输出视频（使用 **imageio.get_writer()** 函数打开，使用与输入视频相同的 FPS）。
5.  **保存最终输出**：处理完所有帧后，关闭写入器并将拼接后的视频保存到磁盘。

现在参考下一个代码片段：

```
import numpy as np
import datetime
import imutils
import time
import cv2
import imageio

stitcher = cv2.Stitcher_create()
total = 0

reader1 = imageio.get_reader('images/vid3.mp4')
reader2 = imageio.get_reader('images/vid4.mp4')
fps1 = reader1.get_meta_data()['fps']
fps2 = reader2.get_meta_data()['fps']

assert(fps1 == fps2)

writer = imageio.get_writer('video_stitched.mp4', fps = fps1)

for i, (left, right) in enumerate(zip(reader1, reader2)):
    # 调整帧大小
    left = imutils.resize(left, width=400)
    right = imutils.resize(right, width=400)
    # 将帧拼接在一起形成全景图
    (status, result) = stitcher.stitch([left, right])

    if status: continue

    # 无法计算单应性
    if result is None:
        print("[INFO] 无法计算单应性")
        break

    writer.append_data(cv2.resize(result, (800, 600)))
```

```
plt.figure(figsize=(20,8))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(131), plt.imshow(left, aspect='auto')
plt.axis('off')
plt.title('左帧', size=20)
plt.subplot(132), plt.imshow(right, aspect='auto')
plt.axis('off'), plt.title('右帧', size=20)
plt.subplot(133), plt.imshow(result, aspect='auto')
plt.axis('off'), plt.title('拼接帧', size=20)
plt.savefig('out_{:03d}.png'.format(i))
plt.close()
writer.close()
```

如果你运行前面的代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_372_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_3.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_4.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_5.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_6.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_7.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_8.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_9.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_10.png)

![](img/17b0637b2571b87cf33e7a49631647a1_372_11.png)

图 6.4：使用 opencv-python 拼接视频帧

对于高级视频拼接，请考虑：

-   **时间一致性**：应用平滑或滤波技术，以避免随时间推移在拼接帧之间出现闪烁或抖动。
-   **全局运动估计**：跨帧跟踪相机或场景运动，以保持对齐连续性。
-   **多相机同步**：通过使用时间戳或运动线索对齐帧，处理多相机系统中的轻微不同步。
-   **随时间变化的曝光补偿**：调整视频持续时间内发生的亮度/光照变化。
-   **拼接失败处理**：当拼接暂时失败时，添加回退机制（例如，重用前一帧或插值）。

上述要点特别关注于确保随时间推移获得平滑、连贯且鲁棒的**视频拼接**输出。

## 使用 Nimfa 进行 NMF 人脸特征提取

NMF 是一种广泛使用的无监督学习技术，它将一个非负矩阵 ($V$) 分解（因式分解）为两个低秩非负矩阵 ($W$ 和 $H$)。这种分解揭示了数据中的潜在结构，并广泛用于图像分析，特别是人脸识别。其核心思想是人脸图像可以表示为稀疏基础特征的加性组合。

请参考下图了解 **NMF** 的数学定义：

### 非负矩阵分解 (NMF)

![](img/17b0637b2571b87cf33e7a49631647a1_374_0.png)

目标是最小化重构误差，通常使用 **Frobenius 范数**来衡量：

$$\min_{W,H} \|V - WH\|_F^2, \text{ so that } W, H \geq 0$$

这种非负性约束导致了数据的基于部分的、加性的表示，使其特别适用于人脸特征提取。

基于 NMF 的人脸特征提取步骤如下：

1.  **数据准备**：收集一组人脸图像，并将每张图像表示为像素矩阵。图像矩阵应为非负值，并且所有图像的矩阵维度应相同。
2.  **数据标准化**：标准化（归一化）图像数据，使其具有零均值和单位方差。此步骤确保 NMF 算法收敛更快并产生更好的结果。
3.  **分量选择**：要提取的分量（或特征）数量是 NMF 中需要选择的重要超参数。你可以使用肘部法则或交叉验证等技术来确定最佳分量数量。
4.  **应用 NMF**：将 NMF 应用于标准化的图像矩阵，将其分解为两个非负矩阵
    i. $W$：基矩阵，包含特征向量（基于部分的特征）
    ii. $H$：系数矩阵（每个基向量的权重），
    它们将每张图像表示为特征的线性组合。
5.  **特征选择**：使用稀疏性或阈值处理来识别 $W$ 中最显著（信息量最大）的基向量（特征），以丢弃噪声或无信息的特征。
6.  **特征提取**：通过将原始图像矩阵与从矩阵 $W$ 中选择的特征向量相乘来提取特征。
7.  **最终归一化**：将特征向量归一化为具有零均值和单位方差，以便用于下游任务。

提取的特征可用于人脸识别任务，例如分类或聚类。总的来说，NMF 可以是一种强大的人脸特征提取技术。

现在，让我们使用 Python 库 **nimfa** 的 **NMF** 实现，从 **CBCL** 人脸数据库中提取人脸特征。Nimfa 包含多种分解方法、初始化方法和质量评分的实现。支持稠密和稀疏矩阵表示。让我们逐步讲解代码：

1.  首先导入所需的包和模块：

```
from os.path import dirname, abspath
from os.path import join
from warnings import warn

import numpy as np
import nimfa
from matplotlib.pyplot import savefig, imshow, set_cmap, show, axis, \
    figure, subplot
from PIL.Image import open, fromarray, new
from PIL.ImageOps import expand
```

2.  从 **MIT-CBCL** 数据库读取人脸图像（从以下链接下载：[http://www.ai.mit.edu/courses/6.899/lectures/faces.tar.gz](http://www.ai.mit.edu/courses/6.899/lectures/faces.tar.gz) 并解压）；每张人脸是大小为 19×19 的灰度图像。

3.  通过沿列堆叠 2429 张展平的图像来创建数据矩阵 $V$。矩阵的形状为 361（像素）x

## 使用 opencv-python 和 LBPH 进行人脸识别

人脸识别是一种生物特征识别技术，它通过分析和比较图像或视频中的面部特征来识别（或验证）个体。其工作原理是检测人脸、对齐人脸、提取独特特征，并将这些特征与已知人脸数据库进行匹配。它广泛应用于安全、身份验证和监控应用中。在本节中，我们将探讨如何使用**局部二值模式直方图（LBPH）**算法来实现一个基本的人脸识别系统。该过程首先通过以下步骤从人脸图像中提取**局部二值模式（LBP）**特征：

- 1. **将人脸划分为区域**：首先将人脸图像划分为一个网格单元，例如，一个 8x8 的网格，产生 $R = 64$ 个区域。每个区域捕获局部纹理信息，这对于识别眼睛、鼻子和嘴巴等关键面部特征至关重要。
- 2. **计算 LBP 直方图**：对于每个单元，计算一个 LBP 直方图。LBP 通过将每个像素与其邻居进行比较来编码像素级纹理，生成一个二进制模式。然后，将所有单元的直方图合并为一个单一的特征向量，并包含空间高级特征，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_379_0.png)

- 3. **空间信息编码**：尽管单个直方图会丢弃空间关系，但组合来自不同单元的直方图可以保留一定程度的空间编码。这种方法通过捕获面部特征在面部内的相对位置，有助于区分各种面部特征。
    - a. **加权直方图**：为了增强判别能力，对面部不同区域的直方图赋予不同的权重：
        - i. 白色区域（例如，眼睛）的权重为 4 倍。
        - ii. 浅灰色区域（例如，嘴巴和耳朵）的权重为 2 倍。
        - iii. 深灰色区域（例如，脸颊和前额）的权重为 1 倍。
        - iv. 黑色区域（例如，鼻子和外侧脸颊）被忽略，权重为 0 倍。

然后将这些加权直方图连接起来形成最终的特征向量。它为面部更具区分性的特征提供了更高的判别能力，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_380_0.png)

## 人脸识别

要执行人脸识别，需要遵循以下步骤：

- 1. **输入与特征提取**：当呈现一张新的人脸时，按照训练期间使用的相同程序提取 LBP 特征。生成的直方图像训练数据一样进行加权和连接。
- 2. **最近邻分类**：系统使用 **k-NN** 算法（通常 $k = 1$，以找到最佳匹配）将提取的直方图与训练集中的直方图进行比较。**卡方（$\chi^2$）距离**通常用作相似性度量，但也可以考虑其他距离度量，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_381_0.png)

- 3. **分类**：系统通过选择具有最小 $\chi^2$ 距离（或其他选定度量）的训练人脸来识别人脸。与最接近匹配相关联的标签作为最终分类返回。

## 适应性

**LBPH** 方法的一个优点是它可以增量更新。随着新的人脸被添加到数据集中，模型不需要像**特征脸**等其他方法那样从头开始重新训练。这使得 LBPH 成为一种灵活且可扩展的人脸识别解决方案。

让我们使用 Python 实现一个具有 LBPH 特征的人脸识别系统。我们将在此处使用 **scikit-learn 的 datasets** 模块中的 **LFW** 数据集。首先导入所需的库、模块和函数，如下所示：

```python
import cv2,os
import numpy as np
from PIL import Image
import pickle, time
import matplotlib.pylab as plt
from sklearn.datasets import fetch_lfw_people
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix
```

现在按照以下列出的步骤操作：

- 1. 使用 **sklearn.datasets** 中的函数 **fetch_lfw_people()** 加载 **LFW** 数据集。让我们确保提取的数据集仅保留那些至少有 **min_faces_per_person=70** 张不同图像的人的人脸。
- 2. 提取的人脸数据集（可通过 **lfw_people.data** 访问）包含 1288 张人脸，每张大小为 50 × 37，属于 7 个不同的人（检查 **lfw_people.target_names** 和 **lfw_people.target** 中的唯一 id 数量）。我们希望将人脸与一个 id 关联起来，也就是说，我们想要预测的标签是给定人脸的**id**。
- 3. 使用 **sklearn.model_selection** 中的函数 **train_test_split()** 将数据集随机分为*训练*集和*测试*集，其中 *测试*集占 25% 的数据（由参数 **test_size=0.25** 指定），如下代码片段所示：

```python
lfw_people = fetch_lfw_people(min_faces_per_person=70, resize=0.4)

n_samples, h, w = lfw_people.images.shape

X = lfw_people.data
n_features = X.shape[1]
```

print(X.shape, h, w)
# (1288, 1850) 50 37
y = lfw_people.target
print(np.unique(y))
# [0 1 2 3 4 5 6]

target_names = lfw_people.target_names
n_classes = target_names.shape[0]
print(target_names)
# ['Ariel Sharon' 'Colin Powell' 'Donald Rumsfeld' 'George W Bush'
#  'Gerhard Schroeder' 'Hugo Chavez' 'Tony Blair']
# print("Total dataset size:")
print("n_samples: %d" % n_samples)
# n_samples: 1288
print("n_features: %d" % n_features)
# n_features: 1850
print("n_classes: %d" % n_classes)
# n_classes: 7

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42)

faces, ids = [], []
for i in range(X_train.shape[0]):
    faces.append(np.reshape(X_train[i,...], (h,w)))
    ids.append(y_train[i])
ids = np.array(ids)

4. 准备好*训练*和*测试*数据集后，我们现在可以使用函数 **cv2.face.LBPHFaceRecognizer_create()** 创建一个LBPH人脸识别器的实例。该函数接受多个参数，我们将使用其默认值：

- a. **radius**：定义构建圆形局部二值模式的半径。较大的半径会产生更平滑的图像，同时捕获更多的空间信息。默认值为1。
- b. **neighbors**：指定用于构建圆形局部二值模式的采样点数量。默认值为8，这在计算成本和准确性之间取得了平衡。增加邻居数量可以提高细节，但也会增加计算要求。
- c. **grid_x 和 grid_y**：这些参数分别确定水平和垂直方向上的单元格数量。默认值8在研究中常用。更多的单元格会产生更精细的网格，并导致更高维的特征向量。
- d. **threshold**：此值设置人脸预测的限制。如果到最近邻的距离超过阈值，识别器将返回-1，表示没有匹配。

> 注意：需要特别注意的是，圆形局部二值模式算法要求输入图像在训练和预测时都必须是灰度图。

5. 让我们使用 **train()** 方法，通过以下代码片段训练模型，该方法接受人脸图像和对应的ID：

```
recognizer = cv2.face.LBPHFaceRecognizer_create()
recognizer.train(faces, ids)
recognizer.save('recognizer_training.yml')
```

6. 现在，让我们使用模型的 **predict()** 方法，通过以下代码片段，从未见过的**测试**数据集中识别人脸：

```
# print("Predicting people's names on the test set")
y_pred = []
for i in range(X_test.shape[0]):
    pred = recognizer.predict(X_test[i,...].reshape((h,w)))
    y_pred.append(pred[0])
```

7. 显示**分类报告**和**混淆矩阵**，以评估人脸识别在测试数据集上的表现：

```
print(classification_report(y_test, y_pred, target_names=target_names))
# Predicting people's names on the test set
#              precision    recall  f1-score   support
#
#  Ariel Sharon       0.77      0.77      0.77        13
#  Colin Powell       0.98      0.90      0.94        60
#  Donald Rumsfeld       0.82      0.67      0.73        27
#  George W Bush       0.92      0.96      0.94       146
#  Gerhard Schroeder       0.68      0.76      0.72        25
#  Hugo Chavez       0.82      0.60      0.69        15
#  Tony Blair       0.80      0.89      0.84        36
#
# accuracy                           0.88       322
# macro avg       0.83      0.79      0.80       322
# weighted avg       0.88      0.88      0.87       322

print(confusion_matrix(y_test, y_pred, labels=range(n_classes)))
# [[10  0  1  1  0  1  0]
#  [ 1 54  1  0  3  1  0]
#  [ 1  0 18  6  1  0  1]
#  [ 0  1  1 140  1  0  3]
#  [ 0  0  1  1 19  0  4]
#  [ 1  0  0  3  2  9  0]
#  [ 0  0  0  2  2  0 32]]
```

8. 使用函数 **plot_gallery()**，通过以下代码片段，绘制**测试**数据集中的12张人脸、它们的*真实*标签以及人脸**识别器**的*预测*结果：

```
def plot_gallery(images, titles, h, w, n_row=3, n_col=4):
    plt.figure(figsize=(1.8 * n_col, 2.4 * n_row))
    plt.subplots_adjust(bottom=0, left=.01, right=.99,
                        top=.90, hspace=.35)
    for i in range(n_row * n_col):
        plt.subplot(n_row, n_col, i + 1)
        plt.imshow(images[i].reshape((h, w)), cmap=plt.cm.gray)
        plt.title(titles[i], size=12)
        plt.xticks(())
        plt.yticks(())

def title(y_pred, y_test, target_names, i):
    pred_name = target_names[y_pred[i]].rsplit(' ', 1)[-1]
    true_name = target_names[y_test[i]].rsplit(' ', 1)[-1]
    return 'predicted: %s\ntrue:      %s' % (pred_name, true_name)

prediction_titles = [title(y_pred, y_test, target_names, i)
                     for i in range(len(y_pred))]

plot_gallery(X_test, prediction_titles, h, w)
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_386_0.png)

**图 6.11：** *使用LBPH进行人脸识别*

从上图可以看出，人脸识别器在**测试**数据集上取得了不错的$F_1$分数，并且我们在*图 6.11*中展示的人脸已被正确识别。最后，让我们使用一张来自数据集外部、同时包含两个主体的图像，并使用识别器来识别人脸，使用以下代码片段。在**识别**人脸之前，我们需要先能够**检测**图像中的人脸。让我们使用**opencv-python**中流行的预训练Haar特征级联分类器（即**cv2.CascadeClassifier()**）进行正面人脸检测。请遵循以下步骤：

1. 使用 **detector.detectMultiScale()** 函数检测人脸，该函数在输入图像中检测不同大小的对象。检测到的对象以矩形列表的形式返回：
    - a. 参数 **scaleFactor=1.2** 指定了在每个图像尺度上图像大小的缩减比例。
    - b. 参数 **minNeighbors=5** 指定了每个候选矩形应具有的邻居数量以保留它。
2. 一旦检测到人脸，就使用**识别器**来识别人脸，如以下代码片段所示：

```
detector = cv2.CascadeClassifier(
    "models/haarcascade_frontalface_default.xml")
im = cv2.imread('images/leaders.jpg')
img = cv2.cvtColor(im, cv2.COLOR_BGR2GRAY)
print(im.shape)
# (190, 265, 3)
all_faces = detector.detectMultiScale(img, scaleFactor=1.2,
                                      minNeighbors=5)
for (x,y,w,h) in all_faces:
    cv2.rectangle(im,(x,y),(x+w,y+h),(225,0,0),2)
    id, conf = recognizer.predict(img[y:y+h,x:x+w])
    cv2.putText(im,str(target_names[id].rsplit(' ', 1)[-1]),
                (x,y+h//5), cv2.FONT_HERSHEY_SIMPLEX,
                0.5, (0, 255, 0), 1, cv2.LINE_AA) # Draw the text
plt.figure(figsize=(10,10))
plt.gray()
plt.imshow(cv2.cvtColor(im, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_387_0.png)

**图 6.12：** *使用Haar级联/LBPH进行人脸检测/识别*

从上图可以看出，人脸被**识别器**正确识别。

## 使用Gabor滤波器组进行人脸特征提取与识别

在本节中，我们将学习如何使用从人脸图像中提取的Gabor滤波器组进行人脸识别。与之前一样，有两个步骤：特征提取和识别。

### 使用Gabor滤波器组进行特征提取

Gabor滤波器广泛用于检测图像中的边缘和纹理变化。当Gabor滤波器应用于特定特征时，它会在该特征的空间位置产生显著的响应。这在处理空间域中的卷积核时特别有用。每个Gabor滤波器由两个分量组成：实部和虚部，它们代表正交的方向。根据具体应用，这些分量可以组合成复数或单独使用，以捕获不同的方向信息，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_388_0.png)

这里，$\lambda$ 是正弦波的波长（$= \frac{1}{f}$，其中 $f$ 是频率），$\theta$ 是方向，$\sigma$ 是高斯包络的标准差，$\gamma$ 是空间纵横比，$\varphi$ 是相位偏移。

Gabor滤波器组通过改变参数 $\lambda$ 和 $\theta$ 来捕获不同的尺度和方向，从而构建而成。这使得滤波器能够响应图像中的各种特征，例如不同角度和频率的边缘与纹理。Gabor滤波器的频率和方向特性与人类视觉系统非常相似。

## 使用 scikit-image

现在，让我们探索如何使用库 **scikit-image** 中的 **filters** 模块来计算 **Gabor滤波器组**。Gabor滤波器在5个尺度和8个方向上进行计算，将每个滤波器与图像进行卷积以获得40个特征（8 × 5 = 40）；以下代码片段中定义的函数 **build_filters()** 使用函数 **skimage.filters.gabor_kernel()**（该函数需要频率和方向作为参数）来计算滤波器组，然后我们对滤波器进行可视化。

同一图像的不同表示（响应矩阵）生成一个特征向量。因此，一个特征向量可能包含均值/相位幅度、局部能量或对应于最大能量的方向。现在，请参考下一个代码片段：

```python
from skimage.filters import gabor_kernel
from scipy.signal import convolve2d

# 5 scales and 8 orientations
def build_filters():
    freqs = []
    filters = []
    for freq in np.arange(0.1, 0.6, 0.12):
        for theta in np.arange(0, np.pi, np.pi / 8):
            kern = np.real(gabor_kernel(freq, theta=theta))
            filters.append(kern)
    return filters

filters = build_filters()

i = 1
plt.figure(figsize=(15, 10))
plt.subplots_adjust(0, 0, 1, 1, 0.05, 0.05)
for f in filters:
    plt.subplot(5, 8, i), plt.imshow(f), plt.axis('off')
    i += 1
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图形，展示了计算出的Gabor滤波器组：

![](img/17b0637b2571b87cf33e7a49631647a1_390_0.png)

**图 6.14：** *使用 scikit-image 生成的 Gabor 核*

## 使用 opencv-python

现在，让我们再次计算Gabor滤波器组，但这次使用函数 **cv2.getGaborKernel()**。下一个代码片段定义了一个函数 **build_filters()**，它返回一个滤波器组，随后定义了另一个函数 **process()**，该函数使用 **cv2.filter2D()** 将获得的滤波器与输入 *Lena* 图像进行卷积，并计算滤波器的最大响应：

```python
import numpy as np
import cv2
import sys

def build_filters():
    filters = []
    ksize = 31
    for theta in np.arange(0, np.pi, np.pi / 16):
        kern = cv2.getGaborKernel((ksize, ksize), 4.0, theta,
                                  10.0, 0.5, 0, ktype=cv2.CV_32F)
        kern /= 1.5 * kern.sum()
        filters.append(kern)
    return filters

def process(img, filters):
    accum = np.zeros_like(img)
    for kern in filters:
        fimg = cv2.filter2D(img, cv2.CV_8UC3, kern)
        np.maximum(accum, fimg, accum)
    return accum

img_fn = 'images/lena.jpg'
img = cv2.imread(img_fn)
filters = build_filters()

res = process(img, filters)
plt.imshow(cv2.cvtColor(res, cv2.COLOR_BGR2RGB))
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_391_0.png)

**图 6.15：** 将Gabor滤波器组应用于Lena图像

## 使用 opencv-python 和 scikit-learn 进行基于Gabor特征的人脸识别

一旦我们知道了如何使用滤波器组从人脸图像中提取Gabor特征，我们就可以将其用于人脸识别。这次让我们使用 **ORL** 人脸数据库（从以下链接下载：[https://www.kaggle.com/datasets/tavarez/the-orl-database-for-training-and-testing](https://www.kaggle.com/datasets/tavarez/the-orl-database-for-training-and-testing) 并提取 **images/orl** 文件夹中的人脸），它包含40个不同对象的10张不同图像（这些图像在不同时间点拍摄，光照、面部表情和面部细节各不相同）。

让我们通过导入所需的库并读取人脸图像来开始我们的实现。请注意，我们将只使用下载数据集中前9个人的90张人脸。

```python
import matplotlib.pyplot as plt
import numpy as np
import cv2
from glob import glob

faces = sorted(glob('images/orl/*_[1-9].jpg'))
len(faces)
# 90
```

现在，请按照以下步骤从人脸图像中提取Gabor特征，并创建一个可供监督式机器学习分类模型使用的数据集：

1.  使用函数 **cv2.getGaborKernel()** 准备滤波器组核，如前所述。
2.  使用多个Gabor滤波器核的实部通过 **cv2.filter2D()** 函数处理图像。提取滤波输出的均值和方差作为特征，然后用于分类，为简单起见，采用最小二乘误差法。因此，每个核生成2个特征，每张人脸图像共有80个特征，最终得到大小为90 × 80的数据集（每列代表一个特征）。
3.  一个人的id/标签可以从文件名的最后一部分找到，如下一个代码片段所示：

```python
ksize = 5  # 9
kernels = []  # Create empty list to hold all kernels to be
              # generated in a loop
sigma, gamma = 1, 0.5
for freq in np.arange(0.1, 0.6, 0.12):
    for theta in np.arange(0, np.pi, np.pi / 8):
        kernel = cv2.getGaborKernel((ksize, ksize), sigma, theta,
                                    1/freq, gamma, 0, ktype=cv2.CV_32F)
        kernels.append(kernel)
X = np.empty((0, 2 * len(kernels)))

y = []
for imfile in faces:
    im = cv2.imread(imfile, 0)
    label = int(imfile.split('_')[-1][0])
    features = []
    for kernel in kernels:
        # Now filter the image and add values to a new column
        fim = cv2.filter2D(im, cv2.CV_8UC3, kernel)
        features.append(np.abs(fim).mean())
        features.append(np.sum(fim**2))  # fim.var()
    X = np.append(X, np.array([features]), axis=0)
    y.append(label)
```

4.  绘制计算出的滤波器组中的滤波器：

```python
X.shape, len(y)
# ((90, 80), 90)
plt.figure(figsize=(8, 5))
plt.gray()
for i in range(len(kernels)):
    plt.subplot(5, 8, i+1), plt.imshow(kernels[i]), plt.axis('off')
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_393_0.png)

**图 6.16：** *使用 opencv-python 生成的 Gabor 滤波器组*

5.  让我们使用以下代码片段可视化单张人脸图像的Gabor特征是什么样子的：

```python
plt.figure(figsize=(15, 10))
im = cv2.imread(faces[0], 0)
label = int(imfile.split('_')[-1][0])
i = 0
plt.subplots_adjust(0, 0, 1, 0.95, 0.025, 0.025)
for kernel in kernels:
    # Now filter the image and add values to a new column
    fim = cv2.filter2D(im, cv2.CV_8UC3, kernel)
    plt.subplot(5, 8, i+1), plt.imshow(fim), plt.axis('off')
    i += 1
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_394_0.png)

6.  一旦使用Gabor特征（的均值和方差）生成了数据集，我们就可以使用 **scikit-learn** 的 **model_selection** 模块中的函数 **train_test_split()** 来对数据集进行常规的 *训练-测试* 划分。

## 使用随机森林集成分类器

首先，让我们使用 **sklearn.ensemble.RandomForestClassifier()** 在训练数据集上训练一个随机森林集成分类器。请遵循以下步骤：

1.  让我们使用分类器（在训练集上训练）来预测测试数据集中人脸的 **标签**（id），使用以下代码片段。
2.  使用 **准确率** 和混淆矩阵评估分类器在未见过的 *测试* 数据集上的性能。

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import plot_confusion_matrix
import warnings
warnings.filterwarnings('ignore')

X_train, X_test, y_train, y_test, indices_train, indices_test = \
    train_test_split(X, y, range(len(y)), test_size=0.25, random_state=1)
clf = RandomForestClassifier(max_depth=2, random_state=1)
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
print('accuracy: {}'.format(sum(y_pred == y_test) / len(y_test)))
# accuracy: 0.8260869565217391
plot_confusion_matrix(clf, X_test, y_test)
```

plt.show()

下图展示了使用随机森林分类器（在未见过的*测试*数据集上）得到的*混淆矩阵*：

![](img/17b0637b2571b87cf33e7a49631647a1_395_0.png)

**图 6.18：** *使用随机森林分类器的混淆矩阵*

如图所示，我们在*测试*数据集上获得了82.6%的准确率。

## 使用2-NN分类器

现在，让我们使用一个不同的分类器，即使用函数**sklearn.neighbors.NearestNeighbors()**的**2-近邻**（2-NN）分类器。使用以下代码片段绘制测试图像，以及*真实标签*和*预测标签（ID）*：

```python
from sklearn.neighbors import NearestNeighbors
neigh = NearestNeighbors(n_neighbors=2, radius=0.4)
neigh.fit(X_train)
nn_indices = neigh.kneighbors(X_test, 2, return_distance=False)
n = len(X_test)

plt.figure(figsize=(20,3))
plt.gray()
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
for i in range(n):
    im = cv2.imread(faces[indices_test[i]], 0)
    plt.subplot(2,n,i+1), plt.imshow(im), plt.axis('off')
    plt.title('True: {}'.format(y_test[i]), size=12)
    im = cv2.imread(faces[indices_train[nn_indices[i][0]]], 0)
    plt.subplot(2,n,i+n+1), plt.imshow(im), plt.axis('off')
    plt.title('NNbr: {}'.format(y[indices_train[nn_indices[i][0]]]), \n              size=11)

plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_396_0.png)

**图 6.19：** *使用2-NN分类器的真实标签与预测人脸标签对比*

## 使用opencv-python的HOG与HAAR级联特征进行行人检测

在本节中，我们将探讨如何使用预训练分类器，通过从图像中提取的两种不同类型的特征（即HOG和HAAR）来检测图像中的人。

## 提取HOG特征

**方向梯度直方图（HOG）**是计算机视觉和图像处理中广泛使用的特征描述符，尤其适用于目标检测任务。HOG最初由*Navneet Dalal*和*Bill Triggs*提出用于*行人检测*，已被证明不仅能有效识别人，还能识别动物、人脸和文本等其他物体。它通过从输入图像中提取梯度方向直方图来工作，这些直方图描述了物体的局部特征。HOG描述符可以通过以下步骤计算：

1.  **梯度计算：** 计算图像中每个像素的梯度幅值和方向。
2.  **方向分箱：** 将图像划分为称为单元格的小连通区域，并为每个单元格创建一个梯度方向直方图。
3.  **块归一化：** 将单元格分组为更大的块，并在每个块内对直方图进行归一化，以适应光照和对比度的变化。

## 使用HOG NMS进行行人检测

要使用HOG-SVM执行行人检测，首先需要计算HOG描述符，它捕获图像局部区域的梯度和边缘信息，使其非常适合检测具有明显形状的物体，如行人。HOG描述符通过在图像上滑动一个固定大小的窗口（通常为64x128像素）来提取，对于多尺度检测，此过程会使用尺度金字塔在图像的各种尺度上重复进行，其中图像被逐步缩小。

## 使用SVM模型进行分类

HOG特征通常通过在图像上滑动一个固定大小的窗口（通常为64x128像素）来计算。由于图像中的物体可能以不同的尺度出现，因此HOG计算会使用*尺度金字塔*在多个级别上进行。图像被反复缩小，缩放因子在1.05到1.2之间，直到窗口无法再放入图像框内。对于每个窗口，提取HOG特征并传递给一个二元**支持向量机（SVM）**分类器。经过训练以区分*行人*和*非行人*的SVM，随后预测一个窗口是否包含感兴趣的目标。如果在任何尺度上检测到行人，分类器将返回该区域的*边界框*。

下图展示了典型的HOG物体（行人）检测工作流程：

![](img/17b0637b2571b87cf33e7a49631647a1_398_0.png)

**图 6.20：** *使用HOG-SVM分类器进行行人检测的示意图*

这种方法比**Viola-Jones Haar级联**检测更准确，但由于多尺度分析，计算复杂度也更高。

## 使用HOG-SVM计算边界框

在本节中，我们将探讨如何在Python中使用**OpenCV**库，通过**HOG-SVM**来检测行人。该过程涉及为每个滑动窗口计算HOG描述符，并使用预训练的SVM分类器预测图像中是否存在人。OpenCV中的**detectMultiScale()**函数通过自动处理多尺度检测并应用**非极大值抑制（NMS）**来消除冗余边界框，从而简化了此过程。让我们从导入所需的库开始：

```python
import numpy as np
import cv2
import matplotlib.pylab as plt
from imutils.object_detection import non_max_suppression
```

请遵循以下步骤，这些步骤将详细解释接下来的Python代码片段：

1.  使用默认的人（行人）检测器（通过**cv2.HOGDescriptor()**）创建一个**HOG**描述符。
2.  使用函数**cv2.HOGDescriptor_getDefaultPeopleDetector()**和**setSVMDetector()**实例化一个预训练的**SVM**检测器。
3.  给定一张行人图像，使用函数**detectMultiScale()**在图像上运行检测，使用空间步长（**winStride**）为4像素（水平和垂直），**尺度**步长为1.02，矩形分组为零（以演示**HOG**可能会在*尺度金字塔*的多个位置进行检测；确切地说，它检测到69个边界框，如下图所示，请参见下一个代码片段的输出）。
4.  在图像上绘制边界框。
5.  接下来，使用**imutils.object_detection**模块中的函数**non_max_suppression()**，以避免在多个时间和尺度上重复检测同一物体。它将检测数量减少到3个。
6.  你也可以使用**MeanShift**分组来消除对同一物体的多次检测（将*布尔*参数**useMeanshiftGrouping=True**传递给函数**detectMultiScale()**）。

```python
def draw_bounding_boxes(img, found_bounding_boxes, title):
    # copy the original image to draw bounding boxes on it for now,
    # as we'll use it again later
    img_with_raw_bboxes = img.copy()

    for (hx, hy, hw, hh) in found_bounding_boxes:
        cv2.rectangle(img_with_raw_bboxes, (hx, hy), \n                      (hx + hw, hy + hh), (0, 0, 255), 2)
    img_with_raw_bboxes = cv2.cvtColor(img_with_raw_bboxes, \n
    cv2.COLOR_BGR2RGB)
    plt.figure(figsize=(20, 12))
    plt.imshow(img_with_raw_bboxes, aspect='auto'), plt.axis('off')
    plt.title(title, size=20)
    plt.show()
```

```python
img = cv2.imread("images/pedestrians.png")
```

```python
hog = cv2.HOGDescriptor()
hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())
```

```python
(found_bounding_boxes, weights) = hog.detectMultiScale(img, \n    winStride=(4, 4), padding=(8, 8), scale=1.1, finalThreshold=0)
print(len(found_bounding_boxes)) # number of boundingboxes
# 69
draw_bounding_boxes(img, found_bounding_boxes, \n    'Boundingboxes found by HOG-SVM without grouping')
```

```python
(found_bounding_boxes, weights) = hog.detectMultiScale(img, \n    winStride=(4, 4), padding=(8, 8), scale=1.1, finalThreshold=0)
print(len(found_bounding_boxes)) # number of boundingboxes
# 69
found_bounding_boxes[:,2] = found_bounding_boxes[:,0] + \n    found_bounding_boxes[:,2]
found_bounding_boxes[:,3] = found_bounding_boxes[:,1] + \n    found_bounding_boxes[:,3]

found_bounding_boxes = non_max_suppression(found_bounding_boxes, \n    probs = weights.ravel(), overlapThresh = 0.2)
found_bounding_boxes[:,2] = found_bounding_boxes[:,2] - \n    found_bounding_boxes[:,0]
found_bounding_boxes[:,3] = found_bounding_boxes[:,3] - \n    found_bounding_boxes[:,1]
print(len(found_bounding_boxes)) # number of boundingboxes
# 3

draw_bounding_boxes(img, found_bounding_boxes, \n    'Boundingboxes found by HOG-SVM after non-max suppression')
```

```python
(found_bounding_boxes, weights) = hog.detectMultiScale(img, \n    winStride=(4, 4), padding=(8, 8), scale=1.01, \n    useMeanshiftGrouping=True)
print(len(found_bounding_boxes)) # number of boundingboxes
# 3
draw_bounding_boxes(img, found_bounding_boxes, \n    'Boundingboxes found by HOG-SVM with meanshift grouping')
```

如果你运行前面的代码片段并绘制边界框在提取的视频帧上进行行人检测后，你应该会得到类似下图所示的结果（分别展示了未使用和使用NMS抑制的结果）：

![](img/17b0637b2571b87cf33e7a49631647a1_402_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_402_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_402_2.png)

**图 6.21：** 用于行人检测的HOG-SVM

## 用于HAAR级联分类器的HAAR-like特征

Haar-like特征在目标检测中非常有效，尤其适用于诸如目标检测（例如，著名的**Viola-Jones**算法所展示的**人脸检测**）等任务。这些特征通过比较图像内相邻矩形区域的亮度来工作，能够捕捉到边缘、线条和纹理等关键模式，这些模式对于区分物体非常有用。为了高效地计算不同尺度和位置的**Haar-like**特征，使用了*积分*图像，这允许在恒定时间内进行快速计算，这是相对于其他特征类型的一个主要优势。

尽管速度快，但每个Haar-like特征本身是弱特征，这意味着它只能提供有限的分类准确性。为了准确检测目标（例如一个人），需要在图像的所有可能位置和尺度上生成大量此类特征。在训练过程中，会使用**AdaBoost** *集成分类器*来筛选海量的特征，选择最具信息量的特征，并将它们组合成一个鲁棒的检测模型。一旦模型训练完成，它就会使用这些选定的特征来扫描图像区域，以高精度识别人脸或其他目标物体。这种快速特征计算与强大集成学习的结合，使得Haar-like特征在实时目标检测任务中特别强大。

## 使用HAAR级联分类器计算边界框

现在，让我们深入演示部分。这次，首先使用预训练的**HAAR-Cascade-AdaBoost**分类器来演示行人检测任务：

1.  从以下链接下载预训练模型（XML文件）：
    https://github.com/opencv/opencv/blob/master/data/haarcascades/haarcascade_fullbody.xml

2.  使用函数**cv2.CascadeClassifier()**执行实际的目标检测，并将其与**HOG-SVM**检测进行比较，如下一个代码片段所示：

```python
ped_cascade = cv2.CascadeClassifier('models/haarcascade_fullbody.xml')

img = cv2.imread("images/pedestrians.png")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
peds = ped_cascade.detectMultiScale(gray, scaleFactor=1.01, minNbr=3)
print(len(peds)) # number of faces detected
# 3
img_haar = img.copy()
```

## 行人检测中的HAAR级联 vs. HOG-SVM

Haar级联更快但精度较低，而HOG-SVM以更高的计算需求为代价，提供了更好的精度和鲁棒性。

Haar级联分类器和HOG-SVM分类器都广泛用于行人检测，但它们在性能和应用上存在显著差异。Haar级联分类器由于使用积分图像进行高效的特征计算，速度更快，因此适用于实时检测任务。然而，它们在准确性方面可能存在问题，特别是在复杂环境中，并且对光照和姿态的变化敏感。

相比之下，HOG-SVM分类器通过梯度分析捕捉详细的形状和纹理信息，从而提供更高的准确性。它们对光照、姿态和背景杂乱的变化更具鲁棒性，使其在复杂场景中的行人检测更可靠。然而，HOG-SVM的计算量更大，导致其性能比Haar级联慢。

现在，让我们使用下一个代码片段来比较这两种方法：

```python
(found_bounding_boxes, weights) = hog.detectMultiScale(img,
winStride=(4, 4), padding=(8, 8), scale=1.01, useMeanshiftGrouping=True)
print(len(found_bounding_boxes)) # number of bounding boxes
# 3
# copy original image to draw bounding boxes on it for now, as we'll
# use it again later
img_hog = img.copy()
for (hx, hy, hw, hh) in found_bounding_boxes:
    cv2.rectangle(img_hog, (hx, hy), (hx + hw, hy + hh), (0, 0, 255), 2)

for (x,y,w,h) in peds:
    img_haar = cv2.rectangle(img_haar,(x,y),(x+w,y+h),(0,0,255),2)

plt.figure(figsize=(15,7))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(121)
plt.imshow(cv2.cvtColor(img_haar, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('Pedestrian detection with HAAR-Cascade-AdaBoost', size=20)
plt.subplot(122)
plt.imshow(cv2.cvtColor(img_hog, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('Pedestrian detection with HOG-SVM-NMS', size=20)
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该会得到类似下图所示的结果，该图展示了HAAR-Cascade-AdaBoost与HOG-SVM的行人检测对比：

![](img/17b037b2571b87cf33e7a49631647a1_405_0.png)

**图 6.22：** *Haar级联与HOG-SVM的行人检测对比*

从上图可以看出，HAAR-Cascade-AdaBoost和HOG-SVM都检测到了行人图像中的所有人。尝试在视频上使用这些行人检测器，并比较它们在准确性和时间复杂度方面的性能。

## 结论

本章继续探索了特征提取的多种技术及其实际应用。首先详细讨论了全景图的创建，包括图像拼接和视频拼接（使用OpenCV-Python），展示了基于特征的图像对齐在制作无缝、沉浸式视觉内容方面的实际应用。介绍了NMF作为提取人脸特征的工具，展示了其在人脸图像分析相关任务中的实用性。广泛涵盖了人脸识别技术（使用手工特征），采用OpenCV-Python的LBPH特征。此外，Gabor滤波器组在人脸特征提取和识别中的应用进一步丰富了本章内容，强调了可用方法的多样性。本章最后对行人检测方法进行了比较分析，使用OpenCV-Python对比了HOG与HAAR级联特征。对HOG NMS的探索以及HAAR级联与HOG SVM的比较，为理解目标检测策略提供了宝贵的见解。

## 关键术语

全景图，NMF，人脸识别，LBPH，Gabor滤波器，HOG，HAAR级联，SVM。

## 问题

1.  **从深度神经网络中提取特征**：深度神经网络学习层次化的表示，这使得它们能够捕捉局部和全局特征。较低层倾向于关注局部细节，而较高层则聚合信息以识别可能跨越整个输入的更复杂结构。

    使用预训练模型（例如，在**imagenet**数据集上训练的torchvision模型）从分类层之前的最后一层提取深度特征（嵌入）。使用以下猫和狗的图像来提取它们各自的深度特征：

    ![](img/17b0637b2571b87cf33e7a49631647a1_407_0.png)

    **图 6.23：** 用于深度特征说明的猫和狗输入图像

    例如，你可以使用深度神经网络架构**ResNet50**来提取对应于每张图像的2048维向量*嵌入*。接下来，使用降维技术**t-分布随机邻域嵌入**（TSNE）——可以随意使用sklearn.manifold模块的实现，将每张图像对应的嵌入降维到2维，并使用散点图在投影维度中可视化图像。将图像叠加在顶部，对应于它们降维后的2D坐标。
    你应该会得到类似下图所示的结果；即使在低维嵌入中，猫和狗也被清晰地分开了，如图所示：

    ![](img/17b0637b2571b87cf33e7a49631647a1_408_0.png)

    **图 6.24：** *使用ResNet嵌入/T-SNE可视化对猫和狗图像进行分类*

2.  **语义图像搜索引擎：** 使用深度图像特征搜索相似图像。从以下链接下载Kaggle快餐数据集：[https://www.kaggle.com/datasets/utkarshsaxenadn/fast-food-classification-dataset](https://www.kaggle.com/datasets/utkarshsaxenadn/fast-food-classification-dataset)。下图显示了数据集中的一些示例图像（你可能需要缩减数据集，例如，首先随机选择81张披萨、汉堡和三明治创建一个小数据集）：

## 第七章
图像分类

### 引言

在本章以及接下来的章节中，我们将从低级图像处理任务过渡到令人兴奋的高级计算机视觉领域，包括图像分类、目标检测/识别以及高级图像解释任务。本章将对计算机视觉中的各种主题进行实用且深入的探讨，引导你逐步掌握更复杂的概念。

图像分类是一项计算机视觉任务，它通过根据图像的视觉内容自动分配预定义标签来对图像进行分类。这是通过训练机器学习模型来识别图像模式或特征来实现的，从而使其能够将新图像分类到预定义的类别中。该任务的目标是教会机器解释和理解图像内容，然后从一组预定义的标签或类别中分配一个类别标签。它超越了基本的图像处理，因为它侧重于高级语义理解或分类。

要使用经典的监督机器学习分类模型对图像进行分类，首先从图像中提取手工特征（如**HOG**、**SIFT**），然后使用分类模型（例如**SVM**、**KNN**、**随机森林**）进行分类。它们学习（手工）特征与相应类别标签之间的统计关系（在**训练**阶段），这使得模型能够基于相似的特征模式对新的（未见过的）图像进行分类（在**测试**阶段）。相比之下，深度学习模型，特别是**卷积神经网络（CNN）**，可以从原始像素数据中自动学习层次特征，无需手动特征提取。流行的CNN架构包括**LeNet-5**、**AlexNet**、**VGG16**、**残差网络（ResNet）**和**EfficientNet**，它们在各种计算机视觉任务中都表现出高准确率。在过去十年中，深度学习因其在图像分类及相关任务中的卓越性能而广受欢迎。

### 结构

本章重点介绍以下主题：

- 使用scikit-learn的机器学习模型对Fashion-MNIST图像进行分类
- 使用tensorflow/keras的深度学习模型对Fashion-MNIST图像进行分类
- 使用tf.keras的预训练模型进行图像分类
- 使用pytorch的迁移学习对自定义类别进行图像分类

### 目标

本章旨在全面理解图像分类技术，从传统的机器学习到最先进的深度学习方法。通过实际示例，你将学习如何使用**scikit-learn**的机器学习模型和**tensorflow**与**keras**的深度学习模型对Fashion-MNIST图像进行分类。接下来，你将学习如何使用**tensorflow/keras**的**预训练**模型进行高效的分类任务，并使用**pytorch**实现**迁移学习**以构建特定应用的自定义分类器。在本章结束时，你将掌握将各种图像分类方法应用于不同图像数据集和问题领域的知识和技能。

## 使用scikit-learn的机器学习模型对Fashion-MNIST图像进行分类

Fashion-MNIST是一个数据集，它为经典的MNIST手写数字数据集提供了一个更具挑战性的替代方案。Fashion-MNIST包含不同类型服装和配饰的灰度图像，每张图像都标有十种产品类型（类别）之一。该数据集通常用于基准测试图像分类算法，并为测试机器学习模型提供了更现实的场景。

在本节中，我们将探讨如何使用**scikit-learn**（一个强大且易于使用的Python机器学习库）对**Fashion-MNIST**数据集执行图像分类。我们将涵盖图像分类的理论方面、分类算法背后的数学基础，并提供带有可运行代码的实际示例。

### 理解Fashion-MNIST数据集

**Fashion-MNIST**数据集类似于手写数字的**MNIST**数据集，但由时尚物品的图像组成。每张图像是28×28像素的灰度图像，有10个服装类别，包括：

- 脚踝靴
- 包
- 外套
- 连衣裙
- 套头衫
- 凉鞋
- 衬衫
- 运动鞋
- T恤/上衣
- 裤子

该数据集包含70,000张图像，每张图像都标有其对应的类别。

本节探讨如何使用**scikit-learn**对Fashion-MNIST数据集执行图像分类。目标是预测图像中的服装或配饰类型。你将学习：

- 如何从**训练**集中**训练**一个机器学习模型
- 使用该模型**预测**来自保留的**测试**集的图像的标签（类别）
- 使用**准确率**指标评估模型在未见数据上的性能（例如，其泛化能力如何）。

现在，请按照给定的步骤使用ML模型实现图像分类：

1. 让我们通过导入以下所需的库、模块和函数来开始实现，如以下代码片段所示：
    a. **urllib.request.urlretrieve**：从互联网下载文件。
    b. **gzip**：提供处理**gzip**压缩文件的功能。
    c. **os**：提供与操作系统交互的方式，例如检查文件是否存在。
    d. **numpy**：Python中用于数值计算的基础包，此处用于数组操作。
    e. **scipy.stats.multivariate_normal**：用于多元正态分布。
    f. **matplotlib.pyplot**：用于创建可视化和绘图。
    g. **warnings.simplefilter**：配置警告过滤器以忽略**FutureWarnings**，所需的库、模块和函数。

现在，以下代码片段演示了如何在Fashion-MNIST训练数据集上训练几个流行的分类模型，并通过比较真实标签与分类模型预测的标签，在测试数据集上评估这些模型：

```
%matplotlib inline
import gzip, os
import numpy as np
from scipy.stats import multivariate_normal
from urllib.request import urlretrieve
import matplotlib.pyplot as plt
import warnings
warnings.simplefilter(action='ignore', category=FutureWarning)
```

你需要遵循以下步骤：

1. **数据下载**：使用函数**download()**从指定的URL下载**Fashion-MNIST**数据集文件。调用该函数以获取训练和测试图像。以下是该函数的详细描述：
    a. **目的**：从指定的URL下载文件。
    b. **参数**：

**图6.25：** *用于图像搜索引擎的快餐Kaggle数据集*

使用预训练的神经网络（例如**EfficientNet**）获取图像的嵌入向量，并使用最近邻算法（例如来自sklearn.neighbors.NearestNeighbors的ball_tree）从搜索图像中查找最近的嵌入向量，并显示找到的前k个（例如k=5）相似图像，如下图所示（以及*NN距离*：距离越低，相似度越高）：

**图6.26：** *使用EfficientNet嵌入向量进行图像检索*

你可以使用你的代码向客户推荐类似的食物项目。如*图6.26*所示，用汉堡图像进行查询会返回5个最相似的食物项目图像（通过在NN-嵌入空间中搜索），除了最后一张图像外，都是汉堡图像。返回的最后一张图像是错误的；它不是汉堡。在训练数据集上微调预训练模型以提高模型的*准确率*，并在保留的*测试*数据集上测试准确率（例如，使用precision-5指标）。

## 参考文献

1. https://www.youtube.com/watch?v=8_P257eFEqA
2. https://www.youtube.com/watch?v=ROgT1XDTX4Q
3. https://www.youtube.com/watch?v=kl6-NHxcn-k
4. https://www.youtube.com/watch?v=qRouVgXb1G4
5. https://www.youtube.com/watch?v=J5-xQJjn82s
6. https://www.youtube.com/watch?v=2qUIz-MCKX0
7. https://pyimagesearch.com/2018/12/17/image-stitching-with-opencv-and-python/
8. http://cbcl.mit.edu/software-datasets/FaceData2.html
9. https://youtu.be/TDmrzvtpwOM

## 加入我们的Discord空间

加入我们的Discord工作空间，获取最新更新、优惠、全球科技动态、新发布内容以及与作者的交流会：

https://discord.bpbonline.com

## 使用机器学习模型进行分类

机器学习模型是一种数学或计算框架，它从数据中学习模式和关系，从而无需显式编程即可进行预测或决策。训练集和测试集是机器学习和统计建模中的关键组成部分。*图 7.2* 展示了我们将要使用的基本机器学习流程。该流程的两个主要阶段如下：

- **训练：** 在训练阶段，机器学习模型从训练集中的带标签样本中学习模式、关系和特征。模型根据输入特征及其对应的标签调整其参数，以减少预测结果与实际结果（即类别标签）之间的差距。
- **评估：** 独立于训练集的保留测试集用于评估模型在新的、未见过的样本上的泛化能力（必须避免用于训练以防止过拟合），方法是将模型**预测**的标签与**真实**标签进行比较。

![](img/17b0637b2571b87cf33e7a49631647a1_418_0.png)

图 7.2：机器学习流程

使用 **scikit-learn**，我们现在将通过以下列出的几个分类模型来实现 Fashion-MNIST 图像分类，并逐一应用这些模型对图像数据集进行分类：

- 高斯朴素贝叶斯
- 随机梯度下降
- 随机森林

## 高斯朴素贝叶斯模型

**高斯朴素贝叶斯**模型假设给定类别 $Y$ 的特征似然 $P(X|Y)$ 服从多元高斯（正态）分布。朴素方面指的是假设特征在给定类别下是（条件）独立的。

对于特征向量 $X = (x_1, x_2, ..., x_n)$ 和类别 $Y = y$，多元高斯分布的**概率密度函数**由下式给出：

$$P(X \mid Y = y) = \frac{(2\pi)^{\frac{n}{2}}}{|\Sigma_y|^{1/2}} e^{-(X-\mu_y)^T \Sigma_y^{-1} (X-\mu_y)}$$

其中，$\mu_y$ 是类别 $y$ 的均值向量，$\Sigma_y$ 是类别 $y$ 的协方差矩阵，$|\Sigma_y|$ 是 $\Sigma_y$ 的行列式。

**朴素假设**：高斯朴素贝叶斯的朴素部分源于假设特征 $x_1, x_2, ..., x_n$ 在给定类别 $y$ 的条件下是独立的。这简化了协方差矩阵 $\Sigma_y$ 为对角矩阵，其方差为

i. 文件名：要下载的文件的名称。
ii. 源：文件所在的基础 URL。默认值是 Fashion-MNIST 数据集的 URL。

c. **功能**：通过将文件名附加到基础源 URL 来构建完整的 URL，并使用 **urlretrieve** 下载它。

2. **数据加载和预处理**：这里有两个阶段：

a. **准备数据集**：在深入分类之前，加载和准备 Fashion-MNIST 数据集至关重要。**scikit-learn** 不直接提供 **Fashion-MNIST** 的访问，因此我们首先需要从提供的指定链接（http://fashion-mnist.s3-website.eu-central-1.amazonaws.com/）下载数据，然后进行处理以供 **scikit-learn** 分类模型使用。

b. **特征提取和预处理**：在应用分类算法之前，我们需要预处理数据。对于图像分类，预处理通常涉及：

i. **归一化**：它涉及将像素值重新缩放到特定范围（例如 0 到 1），以增强机器学习算法的性能。
ii. **展平**：它意味着将 2D 图像转换为 1D 向量，因为大多数传统机器学习算法期望特征向量作为输入。

c. 使用函数 **load_fashion_mnist_images()** 和 **load_fashion_mnist_labels()** 从下载的文件中加载图像和标签数据，分别用于训练和测试数据划分，并执行所需的预处理。该数据集总共包含 70000 张图像，分为 60000 个训练样本和 10000 个测试样本。

d. 现在，让我们详细理解函数 **load_fashion_mnist_images()**：

i. **目的**：从 Fashion-MNIST 文件加载图像数据。
ii. **参数**：这是 **filename**，即包含图像数据的文件的名称。
iii. **功能**：检查文件是否存在于本地。如果不存在，则下载它。它还使用 **gzip** 打开文件进行读取，然后将文件读入 **numpy** 数组，跳过前 16 字节的头部信息（**offset=16**）。它将数据重塑为 2D 数组，其中每行是一个展平的 28×28 图像（784 像素），并将数据归一化到 0 到 1 之间。

e. 加载图像数据时，您需要跳过压缩 **.gz** 文件的头部以访问实际的像素值。**np.frombuffer** 中的 offset 参数用于指定在开始读取数据之前从文件开头跳过多少字节。

i. **对于图像**：头部长度为 16 字节。因此，您使用 **offset=16** 来立即开始读取头部之后的像素数据。
ii. **对于标签**：头部长度为 8 字节。因此，您使用 **offset=8** 来立即开始读取头部之后的标签数据。

现在，请参考下一个代码片段：

```python
# downloads a MNIST data file from zalando research website
def download(filename, source='http://fashion-mnist.s3-website.eu-central-1.amazonaws.com/'):
    print("Downloading %s" % filename)
    urlretrieve(source + filename, filename)

# Invokes download() if necessary, then reads in images
def load_fashion_mnist_images(filename):
    if not os.path.exists(filename):
        download(filename)
    with gzip.open(filename, 'rb') as f:
        data = np.frombuffer(f.read(), np.uint8, offset=16)
    data = data.reshape(-1, 784)
    data = data / data.max() # normalization
    return data

def load_fashion_mnist_labels(filename):
    if not os.path.exists(filename):
        download(filename)
    with gzip.open(filename, 'rb') as f:
        data = np.frombuffer(f.read(), np.uint8, offset=8)
    return data

train_data = load_fashion_mnist_images('train-images-idx3-ubyte.gz')
train_labels = load_fashion_mnist_labels('train-labels-idx1-ubyte.gz')
test_data = load_fashion_mnist_images('t10k-images-idx3-ubyte.gz')
test_labels = load_fashion_mnist_labels('t10k-labels-idx1-ubyte.gz')
print(train_data.shape)
# (60000, 784) ## 60k 28x28 handwritten digits
print(test_data.shape)
# (10000, 784) ## 10k 28x28 handwritten digits
```

这 10 个类别包括 T 恤/上衣、裤子、套头衫、连衣裙、外套、凉鞋、衬衫、运动鞋、包和短靴等物品，如下所示：

```python
products = ['T-shirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat',
           'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']
print(len(products))
#10
```

3. **可视化**：函数 **show_image(x, label)** 根据给定的 1D 向量表示显示图像。该函数还执行以下操作：
    a. 将展平的图像 x 数据重塑回 28×28 像素格式。
    b. 使用 **matplotlib.pylab imshow()** 函数以灰度显示图像。
    c. 将绘图标题设置为来自 products 的相应 **label** 描述。
    d. 移除坐标轴标签以保持清晰。
下一个代码片段执行以下步骤：
    a. 遍历前 100 张测试图像。
    b. 使用函数 **show_image()** 可视化图像，并使用真实标签作为图像标题。
    c. 使用 **plt.subplot()** 将这些图像排列成 10×10 的网格。
    d. 应用 **plt.tight_layout()** 调整间距，并使用 **plt.show()** 显示绘图。

```python
def show_image(x, label):
    plt.imshow(x.reshape((28, 28)), cmap=plt.cm.gray)
    plt.title(products[label], size=15)
    plt.axis('off')

plt.figure(figsize=(20, 20))
for i in range(100):
    plt.subplot(10, 10, i+1)
    show_image(test_data[i, :], test_labels[i])
plt.tight_layout()
plt.show()
```

如果您运行前面的代码片段，您应该会得到类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_417_0.png)

**图 7.1：** *来自 Fashion-MNIST 数据集的带标签的测试图像样本*

对角线上的个体特征。
在训练过程中，模型根据训练数据估计每个类别的**参数**（$\mu_y$ 和 $\Sigma_y$）。
在预测过程中，模型使用**贝叶斯定理**（如图所示）来计算**后验概率**（对于每个类别标签），并将概率最高的类别指定为预测类别：

$$P(Y \mid X) = \frac{P(X \mid Y)P(Y)}{P(X)}$$

这意味着：

$$P(Y = y \mid X) \propto P(X \mid Y = y)P(Y = y)$$
*（仅差一个归一化常数）*

其中 $P(Y \mid X)$ 是给定特征 $X$ 时类别 $Y$ 的**后验概率**，$P(X \mid Y)$ 是给定类别时特征的**似然**，$P(Y)$ 是类别 $Y$ 的**先验**概率，$P(X)$ 是特征的概率。
总而言之，**高斯朴素贝叶斯**利用贝叶斯定理，并假设特征似然服从高斯分布以及朴素独立性，以计算高效的方式进行预测。该模型对于连续特征空间特别有用。高斯朴素贝叶斯是一种**生成模型**，因为它通过学习 $P(X|Y)$ 和 $P(Y)$ 来建模联合概率分布 $P(X,Y)$，从而能够为每个类别生成数据样本。
下一个代码片段展示了我们如何使用高斯生成模型，特别是**高斯朴素贝叶斯分类器**（在这种情况下，我们有 $n = 784$ 维的特征向量 $X$）来对 Fashion-MNIST 图像进行分类。以下是其工作原理：

1. **导入模块：**
   a. 首先从库 **time** 中导入函数 **time**。此函数用于测量训练/预测过程中经过的时间。
   b. 从 **sklearn.naive_bayes** 中导入类 **GaussianNB**。这是基于高斯分布的朴素贝叶斯分类器。其基本假设是特征服从正态分布。
2. **训练模型：**
   a. **start = time()** 在开始训练过程之前记录当前时间。这用于测量训练过程花费的时间。
   b. **GaussianNB(var_smoothing=1e-2)** 实例化一个高斯朴素贝叶斯分类器（**GaussianNB** 类），其中 **var_smoothing** 参数的值为 $1 \times 10^{-2}$。这是一个**正则化**参数；它通过向每个特征的方差添加一个小值来避免数值不稳定（防止除以零）。这有助于确保方差估计不会变为零，这在处理可能具有非常小方差的特征时特别有用。
   c. **clf.fit(train_data, train_labels)** 在训练数据（**train_data**）上训练高斯朴素贝叶斯分类器（**clf**），使用训练标签（**train_labels**）。
   d. **end = time()** 在训练过程完成后立即记录当前时间。现在 **end - start** 将给出训练模型所花费的时间。

3. **可视化学习到的均值：**
   a. **plt.figure(figsize=(20,8))** 创建一个大小为 20 英寸乘 8 英寸的新图形，适合显示多张图像。
   b. 循环遍历产品列表中的 10 个产品类别。
   c. **plt.subplot(2,5,i+1)** 在 2 × 5 的网格（2 行 5 列）中为每个类别创建一个子图，根据 *i + 1* 定位每个子图。
   d. **plt.imshow(np.reshape(clf.theta_[i], (28,28)), cmap=plt.cm.gray)** 显示类别 *i* 的**均值图像**。均值图像来自 **clf.theta_**，其中包含每个类别的特征（像素值）的均值。**np.reshape(clf.theta_[i], (28,28))** 将此均值向量重塑为 28 × 28 像素的图像。**cmap=plt.cm.gray** 参数将颜色映射设置为灰度。
   e. **plt.axis('off')** 隐藏每个子图的坐标轴，以专注于图像本身。
   f. **plt.title(products[i], size=20)** 将每个子图的标题设置为产品列表中的类别名称，清楚地表明显示的均值图像对应于哪个类别。
   g. **plt.show()** 显示包含所有子图的图形。

现在参考下一个代码片段：

```
from time import time
from sklearn.naive_bayes import GaussianNB

start = time()
clf = GaussianNB(var_smoothing=1e-2)
clf.fit(train_data, train_labels)
end = time()
print('Training Time: {} seconds'.format(end-start))
# Training Time: 0.954862117767334 seconds
plt.figure(figsize=(20,8))
for i in range(len(products)):
    plt.subplot(2,5,i+1)
    plt.imshow(np.reshape(clf.theta_[i], (28,28)), cmap=plt.cm.gray)
    plt.axis('off')
    plt.title(products[i], size=20)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_420_0.png)

**图 7.3：** *使用高斯朴素贝叶斯分类器从 Fashion-MNIST 中得到的每个类别标签的均值图像*

现在，使用训练好的高斯朴素贝叶斯分类器预测测试图像的标签，通过计算每个（测试图像，标签）对的 $P(Y|X)$，即 $Prob(label|image)$（使用 **predict()** 方法），并测量计算待预测标签所花费的时间。使用下一个代码片段计算预测准确率（模型正确预测标签的测试图像比例，即预测标签与真实标签相同）。以下是其工作原理的详细解释：

1. **测量预测时间：**
   a. **start = time():** 在使用分类器进行预测之前记录当前时间。这有助于测量在测试数据集上进行预测所需的时间。
   b. **test_predictions = clf.predict(test_data):** 使用训练好的高斯朴素贝叶斯分类器（**clf**）预测测试数据集（**test_data**）的标签。**predict** 方法返回一个包含每个测试样本预测标签的数组。
   c. **end = time():** 在进行预测后立即记录当前时间。
   d. **print('Prediction Time: {} seconds'.format(end-start)):** 通过从结束时间中减去开始时间来计算预测的总时间，并以秒为单位打印此时间。这提供了模型在推理过程中的效率信息。

2. **评估预测准确率：**
   a. **errors = np.sum(test_predictions != test_labels):** 计算错误分类的预测数量。它将预测标签（**test_predictions**）与实际标签（**test_labels**）进行比较，并计算不匹配的数量。**test_predictions != test_labels** 产生一个布尔数组，其中 true 表示预测不正确，然后 **np.sum()** 计算对应于错误数量的 true 值的数量。
   b. **print("The GaussianNB (generative model) makes " + str(errors) + " errors out of 10000"):** 打印高斯朴素贝叶斯分类器在 10,000 个测试样本中犯的错误总数。实际的错误数量被插入到要输出的字符串中。

3. **计算并打印准确率：**
   **t_accuracy = sum(test_predictions == test_labels) / float(len(test_labels)):**
   a. **test_predictions == test_labels:** 产生一个布尔数组，其中 **True** 表示预测正确，**False** 表示预测不正确。
   b. **sum(test_predictions == test_labels):** 计算正确预测的数量（**True** 值的数量）。
   c. **sum(test_predictions == test_labels) / len(test_labels):** 通过将正确预测的数量除以进行的预测总数来计算分类器的准确率。
   d. **t_accuracy:** 存储准确率值，表示所有测试样本中正确预测的比例。

总而言之，下一个代码片段评估了训练好的高斯朴素贝叶斯分类器在**测试**数据集上的性能：

```
start = time()
test_predictions = clf.predict(test_data)
end = time()
print('Prediction Time: {} seconds'.format(end-start))
# Prediction Time: 1.0611958503723145 seconds
errors = np.sum(test_predictions != test_labels)
print("The GaussianNB (generative model) makes " + str(errors) + \
      " errors out of 10000")
# The generative model makes 3285 errors out of 10000
t_accuracy = sum(test_predictions == test_labels) / len(test_labels)
t_accuracy
# 0.6715
```

从前面的代码可以看出，使用 **GaussianNB** 分类器在测试数据集上获得了大约 67% 的准确率，这并不好。让我们尝试几个更多的模型，看看准确率是否会提高。

## 使用 SGD 训练的线性分类器

**scikit-learn** 中的 **SGDClassifier** 是使用 SGD 优化的线性分类器的实现。它是传统梯度下降算法的一个变体，一次处理一个（随机选择的）训练样本，使用计算出的损失的梯度更新参数（权重），使其特别适合大型数据集。
该分类器的目标是确定线性决策边界的最优权重，该边界在输入空间中划分不同类别。让我们回顾一下 **SGDClassifier** 涉及的关键数学概念：

- **线性模型**：**SGDClassifier** 基于一个线性模型，该模型使用以下方程进行二分类（存在两个类别）的预测：
  - **决策函数**：$f(x) = sign(w \cdot x + b)$
    这里 $w$ 是权重向量，$x$ 是输入特征向量，$b$ 是偏置项，$w \cdot x + b$ 表示点积，$sign(\cdot)$ 是符号函数，定义如下：
    $$sign(x) = \begin{cases} -1 & \text{if } x < 0 \\ 0 & \text{if } x = 0 \\ 1 & \text{if } x > 0 \end{cases}$$
    决策函数输出输入特征和权重的线性组合的符号，从而确定预测的类别。
  - **损失函数**：优化过程涉及最小化计算预测误差（即预测标签和真实标签之间的差异）的损失。在 **SGDClassifier** 的情况下，二分类通常使用的损失函数是**铰链损失**。对于一个具有真实（真实标签）$y$ 和分类器预测分数 $f(x)$ 的样本，铰链损失定义为：
    $$L(y, f(x)) = \max(0, 1 - y \cdot f(x))$$
- **正则化**：为了防止过拟合，**SGDClassifier** 通常在目标函数中包含一个正则化项。正则化项鼓励模型使用较小的权重。两种常用的正则化类型是是$L_1$正则化（**Lasso**）和$L_2$正则化（**Ridge**）。正则化后的目标函数变为：

$$J(w) = \text{Hinge Loss} + \alpha \cdot \text{Regularization Term},$$

其中$\alpha$是正则化强度，$J(w)$是**目标函数**。

- **SGD**：优化过程使用随机梯度下降（SGD）进行。每次迭代中权重向量的更新规则为：

$$w_{new} \leftarrow w_{old} - \eta \cdot \nabla J(w_{old})$$

这里$\eta$是学习率，$\nabla J(w_{old})$是目标函数关于权重的梯度。

梯度是基于单个随机选择的训练样本（随机梯度）计算的。这种随机性通常有助于算法逃离局部最小值，并且对于大型数据集来说计算效率很高。

由于我们试图解决的问题是一个*多分类*问题（有十个类别标签），因此使用**一对多（OvA）**技术来训练多个二元分类器，每个分类器专注于区分一个类别与其他类别。最终的类别标签是根据所有分类器中输出最高置信度分数的二元分类器来选择的。

在**scikit-learn**中使用SGD训练进行线性分类器的预测涉及一系列步骤，如下代码片段所示：

1. 首先导入**sklearn.linear_model.SGDClassifier**。
2. 初始化并训练**SGD分类器**。创建**SGDClassifier**类的实例，并使用**fit()**方法在你的训练数据上进行训练。默认的**损失**函数是**hinge**（对于**SGDClassifier**和**linearSVM**分类器都是如此），但你可以根据具体的分类任务进行调整。例如，这里我们将使用修改后的Huber损失，这是一种平滑的变体，结合了二次损失和线性损失。其定义为：

$$Huber(y, f(x)) = \begin{cases} \frac{1}{2}(1 - yf(x))^2, & \text{if } yf(x) \geq -1 \\ -4yf(x), & \text{if } yf(x) < -1 \end{cases}$$

修改后的Huber损失的工作原理如下：

a. 当$y \cdot f(x) \geq -1$时，对于接近边界的预测，损失是**二次**的，即误差呈二次增长。
b. 当$y \cdot f(x) < -1$（意味着分类非常错误）时，损失转变为**线性**惩罚，以避免对大的误差过度惩罚。

下图展示了损失函数的样子：

![](img/17b0637b2571b87cf33e7a49631647a1_424_0.png)

图 7.4：损失函数

3. 使用**time()**函数测量训练时间并计算时间差：

```python
from sklearn.linear_model import SGDClassifier
params = dict({"loss":"modified_huber","penalty":"l2"})
clf = SGDClassifier(**params)
start = time()
clf.fit(train_data, train_labels)
end = time()
print('Training Time: {} seconds'.format(end-start))
#Training Time: 140.620023727417 seconds
```

4. **进行预测**：使用分类器（在训练数据集上训练过）对测试集进行预测，使用**predict()**方法，并测量预测所需的时间：

```python
start = time()
pred_labels = clf.predict(test_data)
end = time()
print('Prediction Time: {} seconds'.format(end-start))
#Prediction Time: 0.07095885276794434 seconds
```

5. **评估模型**：使用准确率指标评估模型的性能。从以下代码片段可以看出，准确率提高到了79.5%：

```python
t_accuracy = sum(pred_labels==test_labels) / float(len(test_labels))
t_accuracy
#0.7958
```

6. 此代码片段使用**scikit-learn**库中的**confusion_matrix()**函数计算分类模型的**混淆矩阵**，并使用**seaborn**库中的**heatmap()**函数进行可视化。

a. **cm = confusion_matrix(test_labels, pred_labels)**：根据真实标签（**test_labels**）和预测标签（**pred_labels**）计算**混淆矩阵**。这里我们有
   i. **test_labels**：测试数据集的真实标签。
   ii. **pred_labels**：分类器对测试数据集的预测标签。
b. **cm**：混淆矩阵，一个二维数组（或矩阵/表格），通过显示**真正例（TP）**、**真负例（TN）**、**假正例（FP）**和**假负例（FN）**的数量来总结分类模型的性能。它总结了模型在一组数据上的预测结果，提供了模型正确或错误分类实例的能力的见解。

7. 对于具有两个以上类别的多分类问题，混淆矩阵是一个方阵，其中每一行对应实际类别，每一列对应预测类别。表格中位置(i, j)的元素表示真实标签为i且预测标签为j的样本数量。换句话说，矩阵中的每个元素显示了当实际类别为i时，模型预测为类别j的频率。
8. 混淆矩阵中的对角线元素代表每个类别的正确预测数量，而非对角线元素代表误分类，如下图所示。
9. **pd.DataFrame(cm, range(10), range(10))**将混淆矩阵数组（**cm**）转换为pandas **DataFrame**（**df_cm**），以便于操作和可视化。
10. **sns.heatmap(df_cm, annot=True, annot_kws={"size": 8}, fmt="g")**使用**seaborn**库创建热力图来可视化混淆矩阵。这里：
    a. **df_cm**：包含混淆矩阵的**DataFrame**。
    b. **annot=True**：将混淆矩阵中的数值添加到热力图的每个单元格中。
    c. **annot_kws={"size": 8}**：将注释的字体大小设置为8。
    d. **fmt="g"**：将注释格式化为显示为通用整数（非科学计数法）。

```python
from sklearn.metrics import confusion_matrix
import pandas as pd
import seaborn as sns

cm = confusion_matrix(test_labels, pred_labels)
df_cm = pd.DataFrame(cm, range(10), range(10))
sns.set(font_scale=1.2)
sns.heatmap(df_cm, annot=True,annot_kws={"size": 8}, fmt="g")
plt.show()
```

如果你运行前面的代码片段，你应该会得到类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_425_0.png)

通过遵循这些步骤，你可以有效地在**scikit-learn**中使用**SGD**训练进行线性分类器的预测。

## 随机森林集成分类器

随机森林是一种**集成学习**技术，它创建多个决策树并结合（例如，使用多数投票）它们的预测以提高准确性和鲁棒性。随机森林的基本构建块是决策树（一种监督机器学习/分类模型，通过基于特征值递归地分割数据来做出决策，每个叶节点代表最终的预测或结果）。以下是创建随机森林模型的方式：

1. **自助聚合（Bagging）**：随机森林采用一种称为**bagging**的技术。在训练数据的不同子集上训练多个决策树，这些子集是通过有放回抽样（**自助法**）得到的。每棵树看到数据集的略微不同的视角，引入了多样性。
2. **特征随机化**：在决策树的每次分割处，考虑原始特征的一个随机子集。这防止单一主导特征影响所有树，并有助于集成的多样性。每次分割考虑的默认特征数量是总特征数量的平方根。
3. **预测聚合（投票）**：对于分类，每棵树预测一个类别，最终预测通常由**多数投票**决定。
4. **决策树训练**：给定一个具有特征$X$和标签$Y$的数据集$D$，每棵决策树$T_i$在来自$D$的自助样本$D_i$上进行训练。在树的每次分割处，考虑特征的一个随机子集。
5. **投票/平均**：对于分类，最终预测$\hat{y}$由多数投票决定：

$$\hat{y} = \underset{y}{argmax} \sum_{i=1}^{N} \mathbb{1}\{T_i(X) = y\}$$

6. **集成效应**：通过聚合多个不同树的预测，集成减少了过拟合，并能很好地泛化到未见过的数据。多样性来自**随机化**和**自助法**。

与单个决策树相比，该模型不太容易**过拟合**。随机森林通过bagging和特征随机化结合了多个决策树的优势，创建了一个稳健且准确的集成模型。单个树引入的多样性，加上多数投票或平均机制，使其成为一个稳健且广泛使用的机器学习算法。

让我们使用以下步骤，通过**scikit-learn**中的随机森林分类器进行分类：

1. 创建**RandomForestClassifier**（从**sklearn.ensemble**模块导入）的实例，并使用**fit()**方法在之前获得的训练集上进行训练。像之前一样测量训练时间（与早期模型的训练时间进行比较）。
2. 调整**n_estimators**参数，它表示森林中树的数量（例如，设置**n_estimators=100**，如下代码片段所示）：

```python
from sklearn.ensemble import RandomForestClassifier
clf = RandomForestClassifier(n_estimators=100, max_depth=20,
                            random_state=0)
```

## 使用tensorflow/keras深度学习模型对Fashion-MNIST图像进行分类

图像分类任务对性能和准确性的更高要求，推动了从传统机器学习向深度学习模型的转变。随着图像数据变得日益复杂和庞大，传统模型由于依赖手工特征工程且捕捉复杂模式的能力有限，常常表现不佳。深度学习模型通过自动学习特征及其层次结构，提供了更强大、更具扩展性的解决方案。尽管传统机器学习模型在过去一直是宝贵的工具，但深度学习的出现为我们处理图像分类任务的方式带来了范式转变。**ImageNet大规模视觉识别挑战赛（ILSVRC）**的错误率在2012年深度学习出现后显著下降，并且此后持续改善，如下图所示。相比之下，人类的表现错误率约为5%。

![](img/17b0637b2571b87cf33e7a49631647a1_430_0.png)

**图7.8：** *ImageNet挑战赛视觉识别错误率*
**来源：** https://www.researchgate.net/figure/Error-rates-on-the-ImageNet-Large-Scale-Visual-Recognition-Challenge-Accuracy_fig1_332452649

即使对于像Fashion-MNIST这样由相对简单、低维图像数据组成的数据集，深度学习模型仍然提供卓越的性能和效率，使其成为实现最先进结果的首选。在本节中，我们将探讨如何利用**tensorflow/keras**的深度学习能力来对Fashion-MNIST图像进行分类并达到高准确率。

一个神经网络通常被认为是一个深度学习模型，当它具有多个隐藏层（深层架构）、采用非线性激活函数、能够学习层次化的特征表示、需要大量训练数据并需要显著的计算资源时。首先，让我们了解深度卷积神经网络的基本概念和组成部分。

**卷积神经网络（CNN）**是一种针对处理结构化网格数据（如图像）而优化的深度神经网络。它们利用卷积层从输入数据中自主学习和自适应地检测空间模式和特征层次结构，得益于参数共享（从而减少参数数量），并扩大感受野以捕获更广泛的上下文信息。现在，让我们回顾一下CNN的基本概念和构建模块：

- **卷积操作：** 卷积层的核心思想是将一组滤波器（核）应用于输入图像。每个滤波器是一个小矩阵，在输入图像上滑动，执行逐元素乘法并求和结果以生成特征图。数学上，卷积操作可以表示为：

$$(I * K)(x, y) = \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} I(x+i, y+j) \cdot K(i, j)$$

其中：
- **I** 是输入图像。
- **K** 是滤波器（核）。

3. 使用分类器（在训练集上训练）对测试集进行预测，使用**predict()**方法。测量预测时间。

```
start = time()
pred_labels = clf.predict(test_data)
end = time()
print('Prediction Time: {} seconds'.format(end-start))
# Prediction Time: 0.7255053520202637 seconds
```

4. 使用相关的评估指标（如**准确率**和**分类报告**）评估模型性能。

    a. **classification_report**：来自**sklearn.metrics**模块的一个函数，生成一份报告，显示分类问题中每个类别的**精确率**、**召回率**、**F1分数**和**支持数**。

    b. **classification_report(test_labels, pred_labels, target_names=products)**：该函数的参数是：
        i. **test_labels**：测试数据集的真实标签。
        ii. **pred_labels**：测试数据集的预测标签。
        iii. **target_names=products**：要在报告中显示的类别名称列表。这应与**test_labels**和**pred_labels**中的类别索引匹配。

    c. **分类报告输出**：**classification_report**函数生成一份报告，包含每个类别的以下评估指标：
        i. **精确率**：正确预测的正样本数与所有预测为正的样本数之比。它回答了这个问题：*在所有被预测为类别X的样本中，有多少实际属于类别X？* 精确率计算公式为：
        $$Precision = \frac{TP}{TP + FP}$$
        ii. **召回率（灵敏度）**：正确预测的正样本数与实际类别中所有样本数之比。它回答了这个问题：*在所有实际属于类别X的样本中，有多少被正确预测为类别X？* 召回率计算公式为：
        $$Recall = \frac{TP}{TP + FN}$$
        iii. **F1分数**：精确率和召回率的调和平均值。它提供了一个平衡精确率和召回率的单一指标。F1分数在处理不平衡数据集时特别有用。计算公式为：
        $$F1\text{-}Score = \frac{2 \times Precision \times Recall}{Precision + Recall}$$
        iv. **支持数**：数据集中该类别的实际出现次数。它表示有多少样本属于每个类别。

通过遵循这些步骤，你可以有效地评估**scikit-learn**中的随机森林分类器在测试数据集上的表现，如下代码片段所示：

```
from sklearn.metrics import classification_report
print(classification_report(test_labels, pred_labels, \n                            target_names=products))
#              precision    recall  f1-score   support
# 
# T-shirt/top       0.82      0.86      0.84      1000
#     Trouser       1.00      0.96      0.98      1000
#     Pullover       0.77      0.79      0.78      1000
#        Dress       0.87      0.91      0.89      1000
#        Coat        0.76      0.82      0.79      1000
#      Sandal       0.97      0.96      0.96      1000
#       Shirt       0.72      0.59      0.65      1000
#     Sneaker       0.93      0.95      0.94      1000
#         Bag       0.95      0.97      0.96      1000
# Ankle boot       0.96      0.95      0.95      1000
#    accuracy                           0.88     10000
#   macro avg       0.87      0.88      0.87     10000
#weighted avg       0.87      0.88      0.87     10000

t_accuracy = sum(pred_labels == test_labels) / float(len(test_labels))
t_accuracy
#0.8751
```

从前面的结果可以看出，测试准确率提高到了87%。下一个代码片段绘制了混淆矩阵，该矩阵显示了每个类别中被正确分类的测试图像，沿对角线分布：

```
cm = confusion_matrix(test_labels, pred_labels)
df_cm = pd.DataFrame(cm, range(10), range(10))
sns.heatmap(df_cm, annot=True,annot_kws={"size": 10}, fmt="g")
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_428_0.png)

以下代码片段绘制了模型错误分类的一些测试图像。输出如下图所示，包括每张图像的真实标签和预测标签。

```
wrong_indices = pred_labels != test_labels
wrong_images, wrong_preds, correct_labs = test_data[wrong_indices], \n                                        pred_labels[wrong_indices], test_labels[wrong_indices]
print(len(wrong_preds))
# 1249
plt.figure(figsize=(20,20))
plt.gray()
j = 1
for i in np.random.choice(len(wrong_preds), 81):
    plt.subplot(9,9,j), plt.imshow(np.reshape(wrong_images[i],(28,28)))
    plt.axis('off')
    plt.title(products[wrong_preds[i]] + '->' + \n          products[correct_labs[i]])
    j += 1
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_429_0.png)

**图7.7：** *使用随机森林分类器错误分类的时尚物品*

## 卷积神经网络（CNN）关键组件

- **卷积层**：卷积层是CNN的核心，通过一组可学习的滤波器（或卷积核）在输入图像上滑动，提取局部特征。每个滤波器在图像上滑动时，会计算其覆盖区域与滤波器权重之间的点积，生成特征图。数学上，对于输入图像 $I$ 和滤波器 $K$，卷积操作定义为：
  $$(I * K)(x, y) = \sum_{i} \sum_{j} I(x+i, y+j) \cdot K(i, j)$$
  其中 $(x, y)$ 表示滤波器在图像中的位置，$M$ 和 $N$ 是滤波器的尺寸。

- **激活函数**：卷积后，应用激活函数（如 **ReLU**）为模型引入非线性。ReLU函数定义为：
  $$ReLU(x) = max(0, x)$$
  该函数有助于模型学习复杂模式。

- **池化层**：池化层降低特征图的空间维度，有助于减少计算量并控制过拟合。最常见的池化操作是最大池化，它保留定义窗口内的最大值。数学上，对于一个2×2的最大池化操作：
  $$max\text{-}pool(x, y) = max\{I(x, y), I(x + 1, y), I(x, y + 1), I(x + 1, y + 1)\}$$
  其中 $I$ 是特征图，$(x, y)$ 是池化窗口的左上角。

- **全连接层**：经过若干卷积层和池化层后，输出被展平并输入到全连接（**密集**）层。这些层基于学习到的特征进行分类。

- **Dropout层**：Dropout层是一种正则化技术，用于神经网络中以防止过拟合并提高模型对未见数据的泛化能力。它在训练和测试阶段的工作方式不同：
  - **训练阶段**：训练期间，每个神经元（或单元）有概率 $p$（**dropout率**）被丢弃（即输出设置为零）。例如，如果dropout率为0.5（或50%），则每个神经元在特定的前向传播中有50%的概率被丢弃。此dropout率对每个神经元和每次前向传播独立应用。
  - **测试阶段**：测试（或**推理**）期间，不应用dropout。所有神经元都被使用，但它们的激活值会按dropout率进行缩放，以考虑它们在训练期间仅部分时间活跃的事实。此缩放是为了保持激活值的平衡。

- **前向传播**：前向传播是指将输入数据通过神经网络传递以获得输出或预测的过程。这涉及从输入层到输出层依次计算每一层的激活值。前向传播可以理解为输入的逐层变换，每一层应用学习到的权重、偏置和激活函数来提取越来越抽象的特征，直到产生最终输出。以下是各层：
  1. **输入层**：输入数据被馈送到网络的输入层。
  2. **隐藏层**：隐藏层中的每个神经元计算其输入的加权和，并应用激活函数以产生输出。
     数学上，对于第 $l$ 层的神经元 $j$：
     $$z_j^{(l)} = \sum_i w_{ij}^{(l)} x_i^{(l-1)} + b_j^{(l)}$$
     其中，$w_{ij}^{(l)}$ 是权重，$x_i^{(l-1)}$ 是来自上一层的输入，$b_j^{(l)}$ 是偏置项。
     应用激活函数 $a_j^{(l)}$：$a_j^{(l)} = \sigma(z_j^{(l)})$，其中 $\sigma$ 是激活函数（例如，**ReLU**、**sigmoid**）。
  3. **输出层**：最后一层计算网络的输出或预测。对于分类问题，这通常是一个 **softmax** 激活函数，用于产生类别概率，如下图所示：
     ![](img/17b0637b2571b87cf33e7a49631647a1_432_0.png)
     *图 7.9：前馈神经网络中的前向传播*

- **反向传播**：反向传播是将误差反向传播通过网络以更新权重和偏置的过程。此步骤涉及使用链式法则计算损失函数相对于每个权重的梯度，如下图 *图 7.10* 所示。反向传播的步骤如下：
  1. **计算损失**：使用损失函数（例如，分类的**交叉熵损失**）计算网络预测与实际目标值之间的损失（或误差）。
  2. **计算梯度**：使用**偏导数的链式法则**计算损失相对于网络中每个权重和偏置的梯度。这涉及将梯度从输出层反向传播到输入层。
     **对于每一层 $l$**：计算损失函数相对于激活值 $\delta_j^{(l)}$ 的梯度：
     $$\delta_j^{(l)} = \frac{\partial L}{\partial z_j^{(l)}} = \frac{\partial L}{\partial a_j^{(l)}} \cdot \frac{\partial a_j^{(l)}}{\partial z_j^{(l)}} = \frac{\partial L}{\partial z_j^{(l)}} \cdot \sigma'\left(z_j^{(l)}\right)$$
     其中 $\sigma'\left(z_j^{(l)}\right)$ 是激活函数的导数。
     计算权重 $w_{ij}^{(l)}$ 和偏置 $b_j^{(l)}$ 的梯度：
     $$\frac{\partial L}{\partial w_{ij}^{(l)}} = \frac{\partial L}{\partial z_j^{(l)}} \cdot \frac{\partial z_j^{(l)}}{\partial w_{ij}^{(l)}} = \delta_j^{(l)} \cdot x_i^{(l-1)}$$
     $$\frac{\partial L}{\partial b_j^{(l)}} = \frac{\partial L}{\partial z_j^{(l)}} \cdot \frac{\partial z_j^{(l)}}{\partial b_j^{(l)}} = \delta_j^{(l)}$$
     下图总结了反向传播算法中神经网络权重更新对应的数学方程：
     ![](img/17b0637b2571b87cf33e7a49631647a1_433_0.png)
     **图 7.10：** *反向传播中神经网络权重更新的数学*

- **反向传播算法**：反向传播是高效执行反向传播过程的算法。它是一种优化算法，利用**偏导数的链式法则**来计算损失函数相对于权重和偏置的梯度。反向传播的步骤如下：
  1. **初始化梯度**：从输出层开始，计算损失函数相对于激活值的梯度。
  2. **反向传播梯度**：使用链式法则将这些梯度逐层反向传播通过网络。
  3. **更新权重和偏置**：使用优化算法（例如，**梯度下降**或**Adam**）利用计算出的梯度更新权重和偏置。例如，在梯度下降中，权重更新方程为：
     $$w_{ij} \leftarrow w_{ij} - \eta \cdot \frac{\partial L}{\partial w_{ij}}$$
     其中，$\eta$ 是学习率。

- **损失函数与优化**：模型通过使用优化算法（如 **SGD** 或 **Adam**）**最小化损失函数 $L$** 来进行训练。对于多分类任务（例如本任务，因为我们有10个类别标签），常用的损失函数是**分类交叉熵**（也称为**softmax损失**），定义为：
  $$Loss = -\sum_{i=1}^{C} y_i \log(p_i)$$
  其中：
  - $C$ 是类别数量。
  - $y_i$ 是真实标签（one-hot编码）。
  - $p_i$ 是类别 $i$ 的预测概率。

以下Python代码片段使用 **tensorflow** 和 **keras** 构建、训练和评估一个用于对Fashion-MNIST数据集图像进行分类的CNN。该代码演示了完整的流程，包括加载数据、预处理、定义CNN模型、训练和评估。

首先，使用以下代码片段导入所需的库。以下列表解释了每个库、模块、类或函数的用途：
- **tensorflow as tf**：导入TensorFlow用于深度学习任务。
- **fashion_mnist**：来自 **Keras** 的数据集模块，提供Fashion-MNIST数据集。
- **Sequential**：**Keras** 中的一种模型类型，其中层按顺序堆叠。
- **Conv2D**：用于从图像中提取特征的卷积层。
- **MaxPooling2D**：用于对特征图进行下采样的层。
- **Dropout**：用于减少过拟合的正则化层。
- **Flatten**：将2D矩阵转换为1D向量。
- **Dense**：用于分类的全连接层。
- **to_categorical**：将整数标签转换为one-hot编码向量。
- **matplotlib.pyplot**：用于绘制训练和验证指标。
- **device_lib**：提供列出可用设备（如GPU）的函数。

```python
import tensorflow as tf
from tensorflow.keras.datasets import fashion_mnist
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Dropout, BatchNormalization, Flatten, Dense
from tensorflow.keras.utils import to_categorical
import matplotlib.pyplot as plt
from tensorflow.python.client import device_lib
```

请注意，**图形处理单元**（GPU）用于训练深度神经网络，因为它们能够高效处理深度学习算法所需的大规模并行性和同步计算，从而显著加速（否则，在CPU上训练过程可能非常慢）。如果您本地机器没有GPU，建议在 **Google Colab** (https://colab.research.google.com/) 中创建一个笔记本，并使用其GPU / TPU运行时运行本节中的代码。

函数 **get_available_gpus()** 可用于检索可用GPU设备的名称，如下一个代码片段所示，其中我们有：
- **device_lib.list_local_devices()**：列出TensorFlow可用的所有设备。

+   - **x.name for x in local_device_protos if x.device_type == 'GPU'**：仅筛选出GPU设备。

现在，请参考下一个代码片段：

```python
def get_available_gpus():
    local_device_protos = device_lib.list_local_devices()
    return [x.name for x in local_device_protos if x.device_type == 'GPU']

print(get_available_gpus())
# ['/device:GPU:0']
```

以下代码片段加载并预处理Fashion-MNIST数据集，使用**Keras Sequential API**（通过**tf.keras.models**）创建一个CNN模型，并显示模型的摘要。让我们详细（逐步）了解其工作原理：

+   - **tf.random.set_seed(221)**：为TensorFlow的伪随机数生成器设置随机种子，以确保在代码的不同运行中随机数序列保持一致。这种做法对于获得**可复现**的结果至关重要。
- **fashion_mnist.load_data()**：加载Fashion-MNIST数据集，并将其分割为训练集和测试集。
- **重塑与归一化**：以下是关键函数：
    - **reshape((60000, 28, 28, 1))**：将训练图像重塑为形状为(60000, 28, 28, 1)的4D张量，其中60000是图像数量，28×28是图像尺寸，1代表单色通道（灰度）。
    - **astype('float32') / 255**：将像素值转换为**float32**类型，并将其归一化到[0, 1]范围。
- **独热编码**：独热编码（**OHE**）是一种将分类标签转换为二进制矩阵表示的方法。每个类别标签由一个二进制向量表示，其中只有一个元素为1（表示该类别的存在），所有其他元素为0（表示该类别的不存在）。
- 对于Fashion-MNIST，有10个（产品）类别。因此，每个标签需要转换为长度为10的向量。以下是几个示例**OHE**向量（来自10个可能的唯一向量）：类别0：[1, 0, 0, 0, 0, 0, 0, 0, 0, 0]，类别3：[0, 0, 0, 1, 0, 0, 0, 0, 0, 0]。我们需要按照以下方式将训练和测试标签转换为**OHE**表示：
    - **to_categorical(train_labels)**：将训练标签的类别标签转换为独热编码格式。
    - **to_categorical(test_labels)**：类似地转换测试标签。
- **构建CNN模型**：这里，
    - **Sequential([...])**：定义一个顺序模型，其中各层按给定顺序堆叠。
    - **Conv2D(64, (3, 3), activation='relu', input_shape=(28, 28, 1))**：第一个卷积层，包含64个大小为3×3的滤波器，使用**ReLU**激活函数，输入形状为28×28像素、1个通道。
    - **MaxPooling2D((2, 2))**：应用2×2窗口的**最大池化**，以降低特征图的维度。
    - **Dropout(0.2)**：在最大池化层之后应用丢弃率为0.2（20%）的丢弃层。
    - **Flatten()**：将上一个卷积层的3D输出展平为1D。
    - **Dense(256, activation='relu')**：全连接层，包含256个神经元和ReLU激活函数。
    - **Dense(10, activation='softmax')**：输出层，包含10个神经元对应10个类别，使用softmax激活函数生成类别概率。

模型架构概览：
函数model.summary()打印模型架构的详细摘要，包括各层、它们的输出形状以及每层的参数数量。这对于理解模型结构并验证其是否按预期构建特别有用。

请参考下一个代码片段：

```python
# 可复现的输出
tf.random.set_seed(1)

# 加载并预处理Fashion-MNIST数据集
(train_images, train_labels), (test_images, test_labels) = fashion_mnist.load_data()

# 重塑并归一化图像
train_images = train_images.reshape((60000, 28, 28, 1)).astype('float32') / 255
test_images = test_images.reshape((10000, 28, 28, 1)).astype('float32') / 255

# 对标签进行独热编码
train_labels = to_categorical(train_labels)
test_labels = to_categorical(test_labels)

# 构建CNN模型
model = Sequential([
    Conv2D(64, (3, 3), activation='relu', input_shape=(28, 28, 1)),
    MaxPooling2D((2, 2)),
    Dropout(0.2),
    Conv2D(256, (3, 3), activation='relu'),
    MaxPooling2D((2, 2)),
    Dropout(0.2),
    Flatten(),
    Dense(256, activation='relu'),
    Dropout(0.4),
    Dense(10, activation='softmax')
])

model.summary()
#Model: "sequential"
#
# Layer (type)                Output Shape              Param #
#=================================================================
# conv2d (Conv2D)             (None, 26, 26, 64)        640
# max_pooling2d (MaxPooling2D) (None, 13, 13, 64)       0
# dropout (Dropout)           (None, 13, 13, 64)        0
# conv2d_1 (Conv2D)           (None, 11, 11, 256)       147712
# max_pooling2d_1 (MaxPooling2D) (None, 5, 5, 256)      0
# dropout_1 (Dropout)         (None, 5, 5, 256)         0
# flatten (Flatten)           (None, 6400)              0
# dense (Dense)               (None, 256)               1638656
# dropout_2 (Dropout)         (None, 256)               0
# dense_1 (Dense)             (None, 10)                2570
#=================================================================
#Total params: 1,789,578
#Trainable params: 1,789,578
#Non-trainable params: 0
```

下图展示了模型的架构（未显示丢弃层）：

![](img/17b0637b2571b87cf33e7a49631647a1_437_0.png)

**图7.11：** *使用Keras顺序模型进行Fashion-MNIST图像分类的示意图*

让我们深入了解接下来的步骤：

+   - **编译模型：**
    - **optimizer='adam'**：指定**Adam**优化器，它在训练过程中自适应调整学习率。
    - **loss='categorical_crossentropy'**：用于**OHE**标签的多类分类的损失函数。
    - **metrics=['accuracy']**：在训练和评估期间监控的指标，此处具体为**准确率**。
- **训练模型：**
    - **model.fit()**：在训练数据上训练模型。
    - **train_images and train_labels**：训练数据和标签。
    - **epochs=5**：训练的轮数（遍历整个数据集的次数）。
    - **batch_size=64**：每次梯度更新的样本数。
    - **validation_split=0.2**：用作验证数据的训练数据比例（20%）。
- **评估模型：**
    - **model.evaluate()**：在测试数据集上评估模型的性能。
    - **test_images and test_labels**：测试数据和标签。
    - **test_loss and test_accuracy**：模型在测试集上的损失和准确率。
    - **print(f'Test accuracy: {test_accuracy:.4f}')**：打印格式化为四位小数的测试准确率。
- **绘制训练和验证准确率：**
    - **plt.plot()**：绘制训练和验证准确率随轮数的变化。
    - **history.history['accuracy']**：训练期间记录的训练准确率。
    - **history.history['val_accuracy']**：训练期间记录的验证准确率。
    - **plt.xlabel() and plt.ylabel()**：分别为x轴和y轴添加标签。
    - **plt.ylim([0, 1])**：设置y轴范围从0到1。
    - **plt.legend(loc='lower right')**：为图表添加图例。
    - **plt.show()**：显示图表。

下一个代码片段编译之前创建的CNN模型，在训练数据集上训练模型，并在留出的测试数据集上评估模型。可以看出，使用深度学习模型在留出数据集上的准确率超过90.3%，高于使用经典机器学习模型获得的准确率。

```python
# 编译模型
model.compile(optimizer='adam',
              loss='categorical_crossentropy',
              metrics=['accuracy'])

# 训练模型
history = model.fit(train_images, train_labels, epochs=5, batch_size=64,
                    validation_split=0.2)
#Epoch 1/5
#750/750 [==============================] - 13s 16ms/step - loss: 0.5117 - accuracy: 0.8145 - val_loss: 0.3266 - val_accuracy: 0.8827
#Epoch 2/5
#750/750 [==============================] - 11s 15ms/step - loss: 0.3381 - accuracy: 0.8767 - val_loss: 0.3064 - val_accuracy: 0.8877
#Epoch 3/5
#750/750 [==============================] - 9s 12ms/step - loss: 0.2940 - accuracy: 0.8932 - val_loss: 0.2921 - val_accuracy: 0.8899
#Epoch 4/5
#750/750 [==============================] - 12s 16ms/step - loss: 0.2659 - accuracy: 0.9023 - val_loss: 0.2563 - val_accuracy: 0.9066
#Epoch 5/5
#750/750 [==============================] - 13s 18ms/step - loss: 0.2428 - accuracy: 0.9091 - val_loss: 0.2494 - val_accuracy: 0.9068
#313/313 [==============================] - 2s 5ms/step - loss: 0.2633 - accuracy: 0.9030
# 评估模型
test_loss, test_accuracy = model.evaluate(test_images, test_labels)
print(f'Test accuracy: {test_accuracy:.4f}')
#Test accuracy: 0.9030

# 绘制训练和验证准确率
plt.plot(history.history['accuracy'], label='accuracy')
plt.plot(history.history['val_accuracy'], label='val_accuracy')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.ylim([0, 1])
plt.legend(loc='lower right')
plt.show()
```

如果你运行前面的代码片段，你应该会得到类似下图的图表：

![](img/17b0637b2571b87cf33e7a49631647a1_438_0.png)

**图7.12：** *训练/验证准确率随训练轮数的增加而提升*

## 使用 tf.keras 预训练模型进行图像分类

预训练模型是先前在大规模数据集上训练过的深度学习模型（例如，**计算机视觉**领域中广泛使用的**数据集：ImageNet、CIFAR-10、CIFAR-100、MS COCO**）。这些模型可以直接使用，将图像分类到它们训练时所用的类别中，也可以针对特定的图像分类任务进行微调。预训练模型的优势在于其能够捕捉图像的高级特征，使其在各种图像分类任务中具有高度的通用性。

预训练模型为图像分类提供了一种强大的方法，显著减少了开发高性能模型所需的时间和资源。**Keras** 为这些模型提供了便捷的接口，使从业者更容易利用深度学习来完成他们的图像分类任务。无论是直接使用还是作为微调的起点，**keras** 中的预训练模型都能加速复杂图像分类解决方案的开发。

## tf.keras 中流行的预训练模型

**tf.keras** 提供了多种最先进的预训练模型，包括：

- **VGG16 和 VGG19**：来自 VGG 团队的模型，以其简洁性和深度而闻名。
- **ResNet50**：来自 *微软* 的模型，以其残差连接而闻名，这有助于训练非常深的网络。
- **InceptionV3**：来自 *谷歌* 的模型，以其高效性和在较少参数下的深度而闻名。
- **MobileNet**：同样来自谷歌，专为移动和嵌入式视觉应用而设计。

## 使用预训练模型进行图像分类

在 **tf.keras** 中使用预训练模型进行图像分类涉及加载预训练模型、将其调整为你的特定任务以及进行预测。在分类之前，图像必须经过预处理以匹配模型期望的输入格式。这通常涉及调整图像大小和缩放像素值。在本示例中，我们将使用几个流行的预训练模型进行图像分类：**VGG16、VGG19、InceptionV3、ResNet50、MobileNet 和 Xception**。

以下 Python 代码片段演示了如何使用 **tf.keras** 中的几个预训练深度学习模型进行图像分类。它涉及加载多个模型、准备图像以进行预测、进行预测以及可视化结果。以下是分步说明：

1. **导入库和函数**：下一个代码片段导入必要的库，包括 **keras**、用于数值运算的 **numpy**、来自 **tf.keras.applications** 的几个预训练模型（**vgg16**、**vgg19**、**inception_v3**、**resnet50**、**mobilenet**、**xception**），以及用于图像处理和可视化的函数，例如：
   a. **load_img, img_to_array**：用于图像预处理的函数。
   b. **decode_predictions**：将模型的预测解码为人类可读标签的函数，具体取决于你使用的模型。

```python
import numpy as np
from tensorflow.keras.applications import vgg16, vgg19, inception_v3, resnet50, mobilenet, xception
from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.preprocessing.image import img_to_array
from tensorflow.keras.applications.imagenet_utils import decode_predictions
import matplotlib.pyplot as plt
import cv2
```

2. **加载预训练模型**：以下代码片段执行定义的步骤：
   a. 加载几个预训练模型（**VGG16、VGG19、InceptionV3、ResNet50、MobileNet、Xception**），其权重在 **ImageNet** 数据集上训练。
   b. 从相应的模型类列表中实例化模型。
   c. 显示 **VGG16** 模型架构的摘要。

```python
vgg16_model = vgg16.VGG16(weights='imagenet')
# Downloading data from https://storage.googleapis.com/tensorflow/keras-
# applications/vgg16/vgg16_weights_tf_dim_ordering_tf_kernels.h5
# 553467096/553467096 [==============================] - 33s 0us/step

vgg16_model.summary()
#Model: "vgg16"
#
# Layer (type)                Output Shape              Param #
#=================================================================
# input_1 (InputLayer)        [(None, 224, 224, 3)]     0
# block1_conv1 (Conv2D)       (None, 224, 224, 64)      1792
# block1_conv2 (Conv2D)       (None, 224, 224, 64)      36928
# block1_pool (MaxPooling2D)  (None, 112, 112, 64)      0
# block2_conv1 (Conv2D)       (None, 112, 112, 128)     73856
# block2_conv2 (Conv2D)       (None, 112, 112, 128)     147584
# block2_pool (MaxPooling2D)  (None, 56, 56, 128)       0
# block3_conv1 (Conv2D)       (None, 56, 56, 256)       295168
# block3_conv2 (Conv2D)       (None, 56, 56, 256)       590080
# block3_conv3 (Conv2D)       (None, 56, 56, 256)       590080
# block3_pool (MaxPooling2D)  (None, 28, 28, 256)       0
# block4_conv1 (Conv2D)       (None, 28, 28, 512)       1180160
# block4_conv2 (Conv2D)       (None, 28, 28, 512)       2359808
# block4_conv3 (Conv2D)       (None, 28, 28, 512)       2359808
# block4_pool (MaxPooling2D)  (None, 14, 14, 512)       0
# block5_conv1 (Conv2D)       (None, 14, 14, 512)       2359808
# block5_conv2 (Conv2D)       (None, 14, 14, 512)       2359808
# block5_conv3 (Conv2D)       (None, 14, 14, 512)       2359808
# block5_pool (MaxPooling2D)  (None, 7, 7, 512)         0
# flatten (Flatten)           (None, 25088)             0
# fc1 (Dense)             (None, 4096)        102764544
# fc2 (Dense)             (None, 4096)        16781312
# predictions (Dense)     (None, 1000)        4097000
#=================================================================
#Total params: 138,357,544
#Trainable params: 138,357,544
#Non-trainable params: 0
# _________________________________________________________________
```

```python
vgg19_model = vgg19.VGG19(weights='imagenet')
#vgg19_model.summary()
```

```python
inception_model = inception_v3.InceptionV3(weights='imagenet')
resnet_model = resnet50.ResNet50(weights='imagenet')
mobilenet_model = mobilenet.MobileNet(weights='imagenet')
xception_model = xception.Xception(weights='imagenet')
```

3. **处理和分类图像**：使用下一个代码片段执行以下步骤：
   a. 遍历图像文件名列表（你想要分类的图像）。
   b. 对于指定列表中的每张图像，加载图像（使用 **load_img()** 函数）并调整为模型期望的输入大小（大多数模型为 224×224 像素）。函数的 **target_size** 参数应与要使用的模型期望的输入大小匹配。
   c. 将图像从 **PIL** Image 转换为 **numpy** 数组（使用 **img_to_array()** 函数），并添加一个额外的维度以创建 **批次**（使用 **np.expand_dims()** 函数），因为 **tf.keras** 模型期望输入以批次形式呈现。
   d. 对于每个模型，图像批次根据该模型的要求进行预处理。这通常涉及以与模型原始训练方式相匹配的方式缩放像素值（使用 **preprocess_input()** 方法）。
   e. 对图像进行分类就像调用模型的 **predict()** 方法（运行一次**前向传播**）一样简单，以预处理后的图像作为输入。模型对输入图像进行预测，输出所有（1000 个）**ImageNet** 类别的概率。

4. **解码预测结果**：预测（概率）被解码为人类可读的类别标签，并为每个模型提取前几个预测结果（例如，**top**）。

5. **可视化**：对于每张输入图像，执行以下步骤：
   a. 调整原始图像大小以供显示，并使用每个模型的前 5 个预测结果进行标注，包括类别标签和相关概率。
   b. 使用文本标注图像，显示每个模型的最高预测结果，包括**标签**和**概率分数**。
   c. 使用 **cv2.putText()** 将此信息添加到图像上。
   d. 使用 **matplotlib** 显示标注后的图像，为清晰起见，将**坐标轴**设置为**关闭**状态，使用以下代码片段：

```python
modules = [vgg16, vgg19, inception_v3, resnet50, mobilenet, xception]
models = [vgg16_model, vgg19_model, inception_model, resnet_model,
          mobilenet_model, xception_model]
```

for img in ['clock.jpg', 'bee.jpg', 'peacock.jpg',
            'zebra.jpg', 'elephant.jpg', 'broccoli.jpg']:

    img = 'images/' + img
    # 以PIL格式加载图像
    original = load_img(img, target_size=(224, 224))
    numpy_image = img_to_array(original)
    image_batch = np.expand_dims(numpy_image, axis=0)

    labels = {}
    for i in range(len(modules)):
        module, model = modules[i], models[i]
        # 为VGG模型准备图像
        processed_image = module.preprocess_input(image_batch.copy())
        # 获取每个类别的预测概率
        predictions = model.predict(processed_image)
        labels[model.name] = decode_predictions(predictions)
    numpy_image = np.uint8(img_to_array(original)).copy()
    numpy_image = cv2.resize(numpy_image,(900,900))
    y = 40
    for model in models:
        cv2.putText(numpy_image, "{}: {}, {:.2f}".format(
                model.name,
                labels[model.name][0][0][1],
                labels[model.name][0][0][2]),
                (350, y), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 3)
        y += 35
    numpy_image = cv2.resize(numpy_image, (700,700))

    plt.figure(figsize=[10,10])
    plt.imshow(numpy_image)
    plt.axis('off')
    plt.show()

如果你运行前面的代码片段，你应该会得到一个类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_442_0.png)

## 使用PyTorch进行迁移学习以实现自定义类别的图像分类

仅靠预训练模型无法对它们最初未训练过的自定义类别进行分类。为了使其适应新任务，需要使用**迁移学习**——这涉及重用预训练模型学到的特征，并在新的、特定任务的数据集上对其进行微调。在本节中，我们将演示如何使用**PyTorch**实现**迁移学习**，以执行自定义类别的图像分类。我们将使用一个**预训练模型**作为**特征提取器**，并在其之上训练一个新的分类器（例如，流行的**ResNet**模型）。在我们开始之前，请确保你已安装**PyTorch**（**pip install torch**）。

## 理解迁移学习

**迁移学习**是深度学习中的一项强大技术，它涉及从一个**预训练模型**开始，并将其适应到一个**新的**但**相关的**任务。对于图像分类，这意味着利用模型从像ImageNet这样大型且多样化的数据集中获得的知识，并将其应用于将图像分类到自定义类别中。

迁移学习通常涉及两个主要步骤：

1.  **特征提取**：在特征提取中，预训练模型的层被**冻结**，除了最后一层（或几层），这些层被替换为针对新任务定制的新层。
2.  **微调**：在微调中，模型的一部分（通常是最后一部分，很少是整个模型）随后在新数据集上进行训练，允许模型调整其权重以适应新任务。

**PyTorch**，一个流行的深度学习库，提供了一种易于访问且高效的方式来实现迁移学习。本节将演示如何使用PyTorch进行迁移学习，以实现自定义类别的图像分类。迁移学习的优点如下：

- **效率**：从头开始训练一个深度学习模型需要大量的计算资源和时间。迁移学习允许你利用现有模型，以更少的计算努力实现高性能。
- **数据需求**：深度学习模型通常需要大量数据进行训练。迁移学习使你能够使用较小的数据集实现高性能。

## 设置环境

你需要在**Google Colab**上运行本节中的代码，使用其**GPU / TPU**运行时来加速**迁移学习**所需的训练过程。首先，我们需要准备数据集，如下所述。

**上传数据集**
按照以下步骤进行数据上传/提取：

1.  首先通过以下链接从**Kaggle**下载压缩的图像数据集：[https://www.kaggle.com/amadeus1996/fruits-360-transfer-learning-using-keras/data](https://www.kaggle.com/amadeus1996/fruits-360-transfer-learning-using-keras/data)。
2.  将**.tar**文件上传到你的Google Drive。
3.  使用以下命令挂载你的Google Drive：

```
from google.colab import drive
drive.mount("/content/drive")
```

4.  使用终端shell中的以下命令序列提取包含图像数据的**.tar**文件的内容（首先取消注释，然后运行）：

```
!tar -xvf /content/drive/MyDrive/256_ObjectCategories.tar
```

5.  然后使用以下三个命令为每个动物类别在images内创建子目录：

```
!mkdir images/goat!mkdir images/elk!mkdir images/raccoon
```

6.  使用最后三个命令将图像从提取的存档中的特定文件夹复制到各自的类别目录：

```
!cp -r 256_ObjectCategories/085.goat/* images/goat
!cp -r 256_ObjectCategories/065.elk/* images/elk
!cp -r 256_ObjectCategories/168.raccoon/* images/raccoon
```

该数据集包含**山羊**、**麋鹿**和**浣熊**的图像——这些是我们旨在使用**迁移学习**进行图像分类的自定义类别。

**使用预训练的ResNet-18模型**
**ResNet-18**模型是一个深度CNN，属于**ResNet**系列（其架构如下图所示）。它旨在解决非常深的神经网络所面临的一些挑战，例如**梯度消失**和随着深度增加而性能下降的问题。它结合了**残差学习**来解决与深度神经网络相关的训练挑战。它使用带有**恒等快捷连接**的**残差块**，使其更容易训练和优化，即使与**ResNet**系列中更深的模型相比，它的层数更少。它的架构平衡了性能和计算效率，使其成为计算机视觉各种应用的热门选择。参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_444_0.png)

**图 7.14：** *ResNet-18 模型架构*

以下Python代码片段演示了如何使用**PyTorch**进行迁移学习来对自定义图像数据集进行分类。该代码有效地展示了如何利用预训练的**ResNet-18**模型，通过**迁移学习**使用**PyTorch**将图像分类到自定义类别中。迁移学习通过**微调**在一个大型通用数据集上预训练的模型，可以在相对较小的数据集上显著提高模型性能。该代码可以分解为以下关键步骤：

## 1. 导入库：

```
import torch
import torch.nn as nn
import torch.optim as optim
from torch.optim import lr_scheduler
import torchvision
from torchvision import datasets, models, transforms
import numpy as np
import os, time, copy
from shutil import copyfile
import matplotlib.pyplot as plt
```

## 2. 准备数据集：

a. 函数**create_training_validation_dataset()**将图像数据集组织成**训练集**和**验证集**。
b. 它定义了三个类别（'raccoon', 'goat', 'elk'），对应于新的类别，并为每个类别创建单独的**训练集**和**验证集**目录（分别为**images/train**和**images/valid**）。
c. 它将每个类别的图像随机分成**训练集**（80%）和**验证集**（20%），并将图像复制到相应的目录（使用函数**copyfile()**）。

现在，参考以下代码片段：

```
def create_training_validation_dataset():
    classes = ['raccoon', 'goat', 'elk']
    if not os.path.exists('images/train'):
        os.makedirs('images/train')
    for label in classes:
        if not os.path.exists(os.path.join('images/train', label)):
            os.makedirs(os.path.join('images/train', label))
    if not os.path.exists('images/valid'):
        os.makedirs('images/valid')
    for label in classes:
        if not os.path.exists(os.path.join('images/valid', label)):
            os.makedirs(os.path.join('images/valid', label))
    for label in classes:
        images = os.listdir(os.path.join('images/', label))
        train_indices = np.random.choice(len(images),
                                        int(0.8*len(images)), replace=False)
        valid_indices = list(set(range(len(images))) -
                            set(train_indices))
        print(len(images), len(train_indices), len(valid_indices))
        for index in train_indices:
            copyfile(os.path.join('images/', label, images[index]),
                     os.path.join('images/train/', label, images[index]))
        for index in valid_indices:
            copyfile(os.path.join('images/', label, images[index]),
                     os.path.join('images/valid/', label, images[index]))

create_training_validation_dataset()
#140 112 28
#112 89 23
#101 80 21
```

## 3. 数据增强和归一化：

a. 对**训练集**应用变换，例如**调整大小**、随机

## 4. **加载数据集**：

- a. 使用 **pytorch** 的 **ImageFolder** 从目录结构加载图像，并应用已定义的变换（**data_transforms**）。
- b. 为训练集和验证集创建 **DataLoader** 对象，以便按批次迭代数据。
- c. **data_dir**：存储图像数据的目录。
- d. **DataLoader**：一个字典，将 **train** 和 **valid** 映射到 **DataLoader** 对象。
    - i. **torch.utils.data.DataLoader**：一个 **pytorch** 类，用于按批次加载数据并管理数据的打乱和并行加载。
    - ii. **batch_size=4**：每个批次的样本数量。
    - iii. **shuffle=True**：在每个训练周期（epoch）打乱数据，这通常用于训练以确保小批量数据的多样性。
    - iv. **num_workers=4**：用于数据加载的子进程数量。这通过利用多个 CPU 核心来加速数据加载。

## 5. **设置计算设备**：

- a. 训练将在 **GPU** 上进行。否则，速度会太慢。
- b. **torch.device**：确定用于计算的设备。
- c. **"cuda:0"**：如果可用，则使用第一个 GPU。
- d. **"cpu"**：如果没有可用的 GPU，则回退到 CPU。
- e. **device**：存储选定的计算设备。这确保了模型和数据被移动到适当的硬件（例如，本例中的 GPU）上进行训练。

以下代码片段是使用 **pytorch** 训练和验证深度学习模型的数据准备流程的一部分。它设置了用于数据增强的图像变换，从指定目录加载数据集，创建用于高效数据处理的数据加载器，计算数据集大小，并选择适当的计算设备。此设置对于高效有效地训练机器学习模型至关重要。

```python
data_transforms = {
    'train': transforms.Compose([
        transforms.Resize(224),
        transforms.RandomResizedCrop(224),
        transforms.RandomHorizontalFlip(),
        transforms.ToTensor(),
        transforms.Normalize([0.485, 0.456, 0.406],
                             [0.229, 0.224, 0.225])
    ]),
    'valid': transforms.Compose([
        transforms.Resize(256),
        transforms.CenterCrop(224),
        transforms.ToTensor(),
        transforms.Normalize([0.485, 0.456, 0.406],
                             [0.229, 0.224, 0.225])
    ])
}
```

```python
data_dir = 'images'
image_datasets = {x: datasets.ImageFolder(os.path.join(data_dir, x),
                data_transforms[x]) for x in ['train', 'valid']}
dataloaders = {x: torch.utils.data.DataLoader(image_datasets[x],
                batch_size=8, shuffle=True, num_workers=4)
                for x in ['train', 'valid']}
dataset_sizes = {x: len(image_datasets[x]) for x in ['train', 'valid']}
class_names = image_datasets['train'].classes
device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")
device
#device(type='cuda', index=0)
```

## 6. 可视化图像：

- a. 函数 **next(iter(dataloaders['train']))** 从训练数据加载器中检索下一批图像（注意这里的 **batch_size** 是 4）及其对应的类别标签：**inputs** 变量是一批图像，**classes** 变量包含对应的类别索引。
- b. **torchvision.utils.make_grid(inputs)**：将一批图像组合成一个网格图像，这对于一次可视化多张图像很有用。
- c. **plt.imshow()** 函数旨在使用 **matplotlib** 将 **pytorch tensor** 显示为图像。它还处理图像的归一化和反归一化。
    - i. **.numpy()** 将 **pytorch tensor** 转换为 **numpy** 数组。
    - ii. **.transpose((1, 2, 0))** 将数组形状从 *(C,H,W)* 即 (通道数, 高度, 宽度) 更改为 *(H,W,C)* 即 (高度, 宽度, 通道数)，这是使用 **matplotlib.pylab** 显示图像所必需的。
    - iii. **反归一化图像**：**mean**（均值）和 **std**（标准差）值用于逆转应用于图像的归一化。
    - iv. **np.clip()** 确保反归一化后的像素值在有效范围 [0,1] 内。

```python
def imshow(inp, title=None):
    inp = inp.numpy().transpose((1, 2, 0))
    mean = np.array([0.485, 0.456, 0.406])
    std = np.array([0.229, 0.224, 0.225])
    inp = std * inp + mean
    inp = np.clip(inp, 0, 1)
    plt.imshow(inp)
    plt.axis('off')
    if title is not None:
        plt.title(title)

inputs, classes = next(iter(dataloaders['train']))
out = torchvision.utils.make_grid(inputs)

plt.figure(figsize=(10,5))
imshow(out, title=[class_names[x] for x in classes])
plt.show()
print(class_names, classes)
```

```
# ['elk', 'goat', 'raccoon'] tensor([2, 0, 2, 1])
```

如果你运行前面的代码片段，你应该会得到一个类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_448_0.png)

**图 7.15：** 训练图像示例

## 7. 训练模型：

现在，是时候进行训练了。接下来的 Python 代码片段定义了一个函数 **train_model()**，该函数将用于在指定的训练周期数内**训练**和**验证**一个 **pytorch** 模型（具有 **ResNet-18** 骨干网络和预训练的 **ImageNet** 权重）。该函数处理训练和验证阶段，更新模型权重，并根据验证准确率跟踪性能最佳的模型。以下是代码各部分的详细说明：

- a. 函数 **train_model()** 接受以下参数：
    - o **model**：要训练的神经网络模型（具有预训练权重）（使用**迁移学习**）。
    - o **criterion**：用于计算损失的**损失函数**。
    - o **optimizer**：用于更新模型参数的**优化算法**。
    - o **scheduler**：用于在训练期间调整学习率的**学习率调度器**。
    - o **num_epochs**：模型将被训练的**训练周期数**。

- b. **训练初始化**：变量 **best_model_wts** 被初始化为预训练模型的当前状态字典。它将被更新以保存训练期间性能最佳模型的权重。变量 **best_acc** 用于跟踪达到的最高**验证准确率**。

- c. **训练周期**：它遍历每个训练周期。
    - o **if (epoch + 1) % 10 == 0**：每 10 个周期打印一次当前的**训练周期**编号和总周期数。这有助于监控训练进度，而不会使输出变得杂乱。
    - o **if phase == 'train'**：将模型设置为训练模式（使用 **model.train()**，这会启用训练特有的行为，如 **dropout** 和 **batch normalization** 更新等），否则设置为评估模式（使用 **model.eval()**）。
    - o **inputs, labels = inputs.to(device), labels.to(device)**：将数据移动到计算设备（**CPU** 或 **GPU**）。
    - o **optimizer.zero_grad()**：清除旧的梯度以防止累积。
    - o **with torch.set_grad_enabled(phase == 'train')**：仅在训练阶段启用梯度计算。
    - o **outputs = model(inputs)**：执行模型的**前向传播**。
    - o **_, preds = torch.max(outputs, 1)**：获取**预测的类别标签**（对应于**最高概率**）。
    - o **loss = criterion(outputs, labels)**：计算损失。
    - o **if phase == 'train'**：仅在训练阶段执行**反向传播**和模型**参数更新**。
        - **loss.backward()**：计算梯度。
        - **scheduler.step()**：更新学习率。
        - **optimizer.step()**：更新模型参数。
    - o **running_loss** 累积当前**训练周期**的损失，**running_corrects** 统计到目前为止的正确预测数量。

```python
def train_model(model, criterion, optimizer, scheduler, num_epochs=25):
    since = time.time()
    best_model_wts = copy.deepcopy(model.state_dict())
    best_acc = 0
    for epoch in range(num_epochs):
        if (epoch + 1) % 10 == 0:
            print('Epoch {}/{}'.format(epoch + 1, num_epochs))
            print('-' * 10)
        for phase in ['train', 'valid']:
            if phase == 'train':
                model.train()
            else:
                model.eval()
            running_loss, running_corrects = 0, 0
            for inputs, labels in dataloaders[phase]:
                inputs, labels = inputs.to(device), labels.to(device)
                optimizer.zero_grad() # zero the parameter gradients
                with torch.set_grad_enabled(phase == 'train'):
                    outputs = model(inputs)
                    _, preds = torch.max(outputs, 1)
                    loss = criterion(outputs, labels)
                    if phase == 'train':
                        loss.backward()
                        scheduler.step()
                        optimizer.step()
                running_loss += loss.item() * inputs.size(0)
                running_corrects += torch.sum(preds == labels.data)
            epoch_loss = running_loss / dataset_sizes[phase]
            epoch_acc = running_corrects.double() / dataset_sizes[phase]
            if (epoch + 1) % 10 == 0:
                print('{} Loss: {:.4f} Acc: {:.4f}'.format(
                        phase, epoch_loss, epoch_acc))
            if phase == 'valid' and epoch_acc > best_acc:
                best_acc = epoch_acc
                best_model_wts = copy.deepcopy(model.state_dict())
    time_elapsed = time.time() - since
    print('Training complete in {:.0f}m {:.0f}s'.format(
            time_elapsed // 60, time_elapsed % 60))
    print('Best val Acc: {:4f}'.format(best_acc))
```

model.load_state_dict(best_model_wts)
return model

d. **模型准备**：使用以下步骤设置模型：

- i. **models.resnet18(weights=models.ResNet18_Weights.DEFAULT)**：加载在**ImageNet**上预训练权重的**ResNet-18**模型。
- ii. **冻结与解冻层**：通过设置**requires_grad=False**，冻结除模型最后一个**全连接（FC）层**外所有层对应的参数。这意味着在反向传播过程中不会计算这些参数的梯度，因此它们在训练过程中不会被更新。同时，解冻最终FC层的参数，允许它们在训练过程中被更新。这通常是为了使用**迁移学习**对模型进行微调，以适应新的分类任务。
- iii. **num_features = base_model.fc.in_features**：获取全连接层的输入特征数。该值对应于网络中前一层的输出特征数。
- iv. **base_model.fc = nn.Linear(num_features, 3)**：用一个新的具有3个输出特征的层替换现有的**FC**层。这通常是为了使模型适应具有3个类别的新分类任务，即匹配自定义数据集中的类别标签数（本例中为3，分别是山羊、麋鹿和浣熊）。
- v. 如果可用，将模型移至**GPU**。

e. **训练设置**：以下步骤概述了如何使用迁移学习为图像分类设置训练过程：

- o 使用函数**nn.CrossEntropyLoss()**定义一个**损失**函数（分类**交叉熵**损失，常用于多类分类任务，衡量**预测类别概率**与**真实类别标签**之间的差异）和一个**SGD**优化器。
- i. **lr=0.01**：将**学习率**设置为0.01。
- ii. **momentum=0.9**：为**SGD**优化器设置**动量**。动量有助于加速梯度向量朝正确方向更新，从而实现**更快的收敛**。
- o 实现一个**学习率调度器**，以在训练周期内调整学习率。
- i. **lr_scheduler.StepLR**：按固定间隔乘以指定因子来调整学习率的学习率调度器。
- ii. **step_size=10**：设置每次学习率衰减之间的周期数。
- iii. **gamma=0.5**：设置学习率衰减的因子。例如，如果学习率为0.01，则在10个周期后将降至0.005。

请参考以下代码片段：

```python
torch.set_warn_always(False)
torch.manual_seed(121)  # set the random seed for reproducibility
base_model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT)
# Freeze all layers
for param in base_model.parameters():
    param.requires_grad = False

# Unfreeze last layer
for param in base_model.fc.parameters():
    param.requires_grad = True

num_features = base_model.fc.in_features
base_model.fc = nn.Linear(num_features, 3)
base_model = base_model.to(device)

criterion = nn.CrossEntropyLoss()
# Observe that all parameters are being optimized
optimizer = optim.SGD(base_model.fc.parameters(), lr=0.01, momentum=0.9)
# Decay LR by a factor of 0.1 every 7 epochs
exp_lr_scheduler = lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.5)
```

- o 训练模型指定的**周期**数（50），根据**训练**数据集上计算的**损失**调整模型的**权重**，并在**验证**数据集上评估模型性能。从以下代码片段的输出可以看出，报告的最高验证准确率超过93%：

```python
base_model = train_model(base_model, criterion, optimizer, exp_lr_scheduler, num_epochs=50)
#Epoch 10/50
#----------
#train Loss: 0.4501 Acc: 0.8327
#valid Loss: 0.2535 Acc: 0.9306
#Epoch 20/50
#----------
#train Loss: 0.4113 Acc: 0.8292
#valid Loss: 0.2905 Acc: 0.9167
#Epoch 30/50
#----------
#train Loss: 0.4864 Acc: 0.7972
#valid Loss: 0.2858 Acc: 0.9028
#Epoch 40/50
#----------
#train Loss: 0.4445 Acc: 0.8078
#valid Loss: 0.2868 Acc: 0.9028
#Epoch 50/50
#----------
#train Loss: 0.5053 Acc: 0.7829
#valid Loss: 0.2809 Acc: 0.9028
#Training complete in 5m 55s
#Best val Acc: 0.930556
```

8. **模型评估与可视化**：以下是在保留的**验证**数据集上评估模型的步骤，以及支持性的可视化：
   - o 训练结束后，保存性能最佳的模型权重，并在后续需要进一步评估或**推理**（**模式**更改为**评估**）时重新加载。
   - o 使用函数**visualize_model()**可视化模型在验证数据集上的预测结果，并标注标签。它显示来自验证数据集的图像，标注通过将图像作为输入在模型上运行**前向传播**获得的预测标签，如以下代码片段所示。从下图可以看出，所有6张图像都被模型正确分类。

```python
torch.save(base_model.state_dict(), 'models/resnet18_trans_learn.pth')
base_model.load_state_dict(torch.load('models/resnet18_trans_learn.pth', map_location='cpu'))
base_model.eval()

def visualize_model(model, num_images=6):
    model.eval()
    images_so_far = 0

    fig = plt.figure(figsize=(6,9))
    plt.subplots_adjust(0,0,1,0.925,0.05,0.08)

    with torch.no_grad():

        for i, (inputs, labels) in enumerate(dataloaders['valid']):
            inputs, labels = inputs.to(device), labels.to(device)
            outputs = model(inputs)
            _, preds = torch.max(outputs, 1)

            for j in range(inputs.size()[0]):
                images_so_far += 1
                plt.subplot(num_images//2, 2, images_so_far)
                plt.axis('off')
                plt.title('{}'.format(class_names[preds[j]]), size=15)
                imshow(inputs.cpu().data[j])

                if images_so_far == num_images:
                    plt.suptitle('predicted with Resnet-18 using transfer'
                                'learning', size=15)
                    plt.show()
                    return

visualize_model(base_model)
```

如果运行上述代码片段，您应该会得到类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_453_0.png)

图 7.16：使用迁移学习进行推理

## 9. 使用未见过的图像进行测试：

最后，让我们使用模型对一些未见过的测试图像进行分类，并使用以下代码片段可视化获得的结果：

```python
from PIL import Image
import glob
import torch.nn.functional as F
from torch.autograd import Variable

loader = transforms.Compose([
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
])
plt.figure(figsize=(20,25))
plt.subplots_adjust(0,0,1,0.925,0.05,0.08)
plt.suptitle('Test images predicted with Resnet18 using'
             'transfer learning', size=20)

i = 1
for img in glob.glob('images/test/*.jpg'):
    image = Image.open(img)
    image = loader(image).float()
    image = Variable(image, requires_grad=False)
    image = image.unsqueeze(0)
    out = base_model(image.to(device))
    y_prob = F.softmax(out, dim=1)
    prob, pred = torch.max(y_prob, 1)
    plt.subplot(5,3,i), plt.imshow(Image.open(img)), plt.axis('off')
    plt.title('{}, prob={:.4g}'.format(class_names[pred], round(prob.data.cpu().numpy()[0],3)), size=20)
    i += 1

plt.show()
```

如果运行上述代码片段，您应该会得到如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_454_0.png)

**图 7.17：** 使用迁移学习进行分类（ResNet-18/ImageNet）

运行完代码后，应使用函数 `torch.cuda.empty_cache()` 释放 **GPU** 中未使用的内存：

```python
torch.cuda.empty_cache()
```

## 结论

本章全面概述了图像分类技术，从使用 **scikit-learn** 对 **Fashion-MNIST** 图像进行分类的传统机器学习模型开始，接着是使用 **tensorflow** 和 **keras** 的深度学习方法。它探讨了 **tensorflow** / **keras** 中预训练模型在高效准确分类方面的强大功能，并展示了使用 **pytorch** 进行自定义类别分类的迁移学习的多功能性。通过整合这些技术，读者可以将广泛的图像分类方法应用于解决从基础数据集到复杂、特定领域任务的各种现实世界问题。

## 关键术语

图像分类，预训练模型，迁移学习，VGG-16，ResNet。

## 问题

- 1. 流行的预训练模型（例如，来自 **VGG**、**ResNet** 的模型）

家庭）是否可用于分类**Fashion-MNIST**图像？如果可以，如何操作？使用迁移学习和/或微调（例如，冻结模型的最后几层并在Fashion-MNIST上训练以更新权重）来分类图像，并比较模型在不同训练轮次下的相对性能。你应该得到一个类似于[https://www.researchgate.net/figure/Comparison-of-the-accuracy-rate-in-the-Fashion-MNIST-dataset_fig5_351955214](https://www.researchgate.net/figure/Comparison-of-the-accuracy-rate-in-the-Fashion-MNIST-dataset_fig5_351955214)的图表，如下所示：

![](img/17b0637b2571b87cf33e7a49631647a1_455_0.png)

**图 7.18：** 用于Fashion-MNIST分类的深度学习模型准确率
**来源：** [https://www.researchgate.net/publication/351955214_The_microscopic_visual_forms_in_architectural_art_design_following_deep_learning](https://www.researchgate.net/publication/351955214_The_microscopic_visual_forms_in_architectural_art_design_following_deep_learning)

2.  在使用PyTorch进行迁移学习和微调时，通过更新**CNN**的所有权重参数（不冻结任何层）来训练模型。验证准确率是否提高？尝试*超参数调优*（例如，更改*轮次*、*学习率*、*批大小*等）以观察其对*验证准确率*的影响。

## 参考文献

- [https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=WSL-Ubuntu&target_version=2.0&target_type=runfile_local](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=WSL-Ubuntu&target_version=2.0&target_type=runfile_local)
- [https://www.researchgate.net/figure/Error-rates-on-the-ImageNet-Large-Scale-Visual-Recognition-Challenge-Accuracy_fig1_332452649](https://www.researchgate.net/figure/Error-rates-on-the-ImageNet-Large-Scale-Visual-Recognition-Challenge-Accuracy_fig1_332452649)
- [https://stackoverflow.com/questions/67905185/module-keras-engine-has-no-attribute-layer](https://stackoverflow.com/questions/67905185/module-keras-engine-has-no-attribute-layer)
- [https://ieeexplore.ieee.org/document/726791](https://ieeexplore.ieee.org/document/726791)
- [https://www.deeplearningbook.org/](https://www.deeplearningbook.org/)

## 加入我们的Discord空间

加入我们的Discord工作区，获取最新更新、优惠、全球科技动态、新发布内容以及与作者的交流会：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_456_0.png)

# 第8章
目标检测与识别

### 引言

在不断发展的计算机视觉领域，**目标检测与识别**在使机器能够解释和理解视觉数据方面发挥着至关重要的作用。这些任务构成了许多现实世界应用的基础，例如自动驾驶、安全监控、医学成像、零售分析和人机交互。

**目标检测**不仅仅是识别图像中物体的存在——它还通过为每个检测到的实例绘制**边界框**来**定位**它们。例如，在街景中，目标检测模型可以识别汽车、行人和交通标志，同时指出它们在图像中的精确位置。这种**分类**和**定位**的双重任务使得目标检测比单纯的识别更复杂、更强大。一些流行且广泛使用的目标检测模型包括**单次多框检测器（SSD）**、**Faster R-CNN**、**Mask R-CNN**、**你只需看一次（YOLO）**、**RetinaNet**等。

另一方面，**目标识别**指的是识别和分类图像或视频中物体的任务。它涉及确定存在哪些物体，而不一定提供精确的位置。一个关键的例子是**人脸识别**，它从已知身份中识别人，而**人脸验证**则确定两张人脸图像是否属于同一个人。人脸识别系统可以在图像中识别特定个体，即使没有标记他们的精确位置。相比之下，**目标检测**涉及通过绘制边界框来识别和确定图像或视频中多个物体的位置。**目标定位**侧重于精确定位图像中的单个物体，而**检测**则扩展了这一概念，处理多个物体并为每个物体分配标签。

在接下来的章节中，我们将探讨目标检测和识别背后的原理和方法，演示如何使用Python实现它们，并回顾流行的模型和库。无论你是寻求基础知识的初学者，还是探索高级工具的经验丰富的从业者，本章都将指导你了解这些重要计算机视觉任务的理论和实践方面。

### 结构

在本章中，我们将涵盖以下主题：

- 使用预训练深度学习模型进行目标检测
- 使用YOLOv4 DarkNet进行迁移学习的自定义目标检测
- 使用Mask R-CNN进行选择性着色
- 使用DeepFace进行人脸验证
- 使用Python进行条形码和二维码检测

### 目标

在本章中，我们将深入探讨使用Python和深度学习进行目标检测和识别的关键应用。你将学习如何使用预训练模型执行目标检测，以及如何使用**YOLOv4**和**DarkNet**框架构建自定义目标检测器。本章还探讨了通过使用**Mask R-CNN**进行选择性着色的实例分割。我们介绍了使用**DeepFace**库进行人脸验证，强调了在确定两张人脸图像是否属于同一个人至关重要的实际场景。最后，你将学习如何使用专门的Python库检测**条形码**和**二维码**。通过实践导向、应用驱动的方法，本章将为你提供解决视觉识别和检测中实际问题的基本工具和技术。

## 使用预训练深度学习模型进行目标检测

目标检测是计算机视觉的一个关键领域，涉及识别和定位图像或视频中的物体。随着深度学习的兴起，目标检测的准确性和效率显著提高，预训练的目标检测模型已广泛可用，使开发者通常无需从头构建模型就能取得令人印象深刻的结果。
如前所述，目标检测结合了计算机视觉中的两个基本任务：

- **分类**：识别图像中的物体是什么。
- **定位**：识别物体在图像中的位置。

这项任务具有挑战性，因为它要求系统不仅要检测物体，还要在它们周围绘制边界框。以下是一些最先进的目标检测模型描述：

- **Faster R-CNN**：**Faster R-CNN**模型通过引入**区域提议网络（RPN）**，改进了其前身**R-CNN**（使用带有外部区域提议的多阶段流程）和**Fast R-CNN**（通过在整个图像上应用CNN来加速检测）。区域提议是可能包含物体的候选边界框，随后进行细化和分类，传统方法如选择性搜索用于生成区域提议，而RPN通过共享全卷积特征几乎无成本地生成这些提议，使系统比传统方法（如选择性搜索）更快、更准确（https://github.com/rbgirshick/py-faster-rcnn）。

- **YOLO**：**你只需看一次（YOLO）**模型是一个实时、端到端的目标检测模型，它将检测视为单个**回归**问题，在一次网络传递中同时预测边界框和类别概率（https://github.com/AlexeyAB/darknet）。YOLO有多个版本，包括YOLOv1、v2（YOLO9000）、v3、v4、v5、v6、v7、v8，以及专门的变体如YOLO-NAS和YOLOX，每个版本都在准确性、速度或易用性方面有所改进。与R-CNN系列相比，YOLO由于其单阶段架构而显著更快，而R-CNN变体通常更准确但更慢，因为它们有区域提议和细化步骤。
- **SSD**：**SSD**模型是一个高效的模型，它通过使用应用于特征图的小型卷积滤波器为一组固定的默认边界框预测类别分数和框偏移，从而消除了单独的物体提议生成步骤的需要（https://github.com/balancap/SSD-Tensorflow）。

以下是比较Faster R-CNN、YOLO和SSD关键特性的表格：

| 特性 | Faster R-CNN | YOLO | SSD |
| :--- | :--- | :--- | :--- |
| **架构类型** | 两阶段（区域提议 + 检测） | 单阶段（端到端回归） | 单阶段（端到端检测） |
| **速度** | 较慢（由于区域提议和两个阶段） | 较快（实时检测） | 较快（实时，但比YOLO稍慢） |
| **区域提议** | 使用RPN | 不使用区域提议；直接边界框预测 | 使用默认框并与物体宽高比匹配 |
| **检测质量** | 高精度，对小物体更好 | 对小物体精度较低，但速度快 | 平衡速度和准确性，对中等物体效果好 |
| **应用** | 适用于对目标检测精度要求高，而速度不是最重要的场景 | 实时应用，如自动驾驶、监控 | 适用于需要良好准确性的实时应用 |
| **训练复杂度** | 复杂（需要两个独立的网络，RPN和检测网络） | 简单（端到端训练） | 中等（单个网络，但需要多个默认框） |
| **实时性能** | 非实时（比YOLO和SSD慢） | 实时（可处理30+ FPS） | 实时（可处理30+ FPS） |
| **用例** | 高精度，特别是在细粒度目标检测中 | 实时应用的快速检测 | 平衡速度和准确性，常用于移动设备和嵌入式系统 |
| **流行变体** | Faster R-CNN, Mask R-CNN（实例分割） | YOLOv3, YOLOv4, YOLOv5 | SSD300, SSD512 |

**表 8.1：** *Faster R-CNN、YOLO和SSD的比较*

有各种预训练的深度学习模型可用于目标检测，每个模型都有独特的特点。本节演示使用三个流行的（预训练）模型进行目标检测：**MobileNet-SSD**（使用**caffe/opencv-python**）、**YOLOv3**（使用**gluoncv/mxnet**）和**YOLOv8**（使用**ultralytics**框架）。在练习中，你将被要求使用**Faster**演示图像中的目标检测

## 使用 opencv-python 的 MobileNet-SSD

目标检测任务中最高效的架构之一是 **MobileNet-SSD**，它在**速度**和**精度**之间取得了平衡，使其成为在计算资源有限的设备（如智能手机和物联网设备）上进行移动和实时应用的理想选择。让我们首先探讨 MobileNet-SSD 的架构、其优势，然后我们将演示如何使用 **opencv-python** 的预训练模型进行目标检测。

## MobileNet-SSD 架构

以下要点分解了其关键组件以及它们如何协同工作：

-   **MobileNet**：这是一个为移动和嵌入式视觉应用设计的轻量级深度神经网络。与 **VGG** 或 **ResNet** 等重型模型不同，**MobileNet** 使用**深度可分离卷积**，将常规卷积分解为两个独立的操作：
    -   **深度卷积**：对每个输入通道应用单个滤波器（空间卷积）。
    -   **逐点卷积**：应用 1×1 卷积来组合深度卷积的输出。
    -   这种架构显著降低了计算成本，使其适用于资源受限的设备。
-   **SSD**：SSD 是一种目标检测算法，它在网络的单次前向传播中同时预测目标类别和边界框。SSD 将图像划分为网格，并为每个网格单元预测多个边界框以及每个类别的概率。与 **Faster R-CNN** 等其他模型中使用的区域提议网络不同，**SSD** 消除了对单独区域提议的需求，使其更快、更高效。
-   **MobileNet-SSD**：MobileNet-SSD 将 **MobileNet** 作为骨干特征提取器的效率与 **SSD** 检测头相结合。这种组合产生了一个轻量级、快速且精度合理的模型，特别适用于嵌入式系统、实时视频处理和资源有限的应用。下图展示了 **MobileNet-SSD** 目标检测器的架构：

![](img/17b0637b2571b87cf33e7a49631647a1_460_0.png)

**图 8.1：** *MobileNet SSD 架构*

来源：https://www.mdpi.com/2078-2489/11/7/365

下一个 Python 脚本使用预训练的 **MobileNet-SSD** 模型对图像执行目标检测。以下是详细步骤：

1.  **导入必要的包**：首先，使用以下代码片段导入以下列出的包（以及使用每个包的目的）：
    a.  **opencv-python (cv2)**：用于图像处理和模型加载。
    b.  **numpy**：用于数值计算。
    c.  **imutils**：用于图像缩放。
    d.  **Pillow (PIL)**：用于处理图像绘制和文本叠加任务。

```python
import cv2
from PIL import Image, ImageDraw, ImageFont
import imutils
import colorsys
import numpy as np
import matplotlib.pylab as plt
import time
```

2.  **模型和配置**：定义要使用的预训练 **MobileNet-SSD** 模型及其 **prototxt** 文件的路径。同时设置一个置信度阈值以过滤掉弱检测结果。以下解释每个组件：
    a.  **prototxt**：定义了 MobileNet-SSD 模型的架构。
    b.  **model**：这是在 COCO 数据集上训练的预训练 MobileNet-SSD 模型。

3.  **标签和颜色**：MobileNet-SSD 可以检测不同的目标类别。**labels** 列表定义了类别名称列表，而 **colors** 列表定义了唯一的 **色相-饱和度-值 (HSV)** 元组列表，每个类别一个。
    a.  **labels**：MobileNet-SSD 可以检测的类别名称列表。
    b.  **colors**：使用 HSV 元组为每个类别标签生成唯一的颜色，使得在图像中更容易区分不同的目标。

4.  **加载模型**：使用 **opencv-python** 的 **cv2.dnn.readNetFromCaffe()** 函数，从磁盘加载预训练的序列化 MobileNet-SSD (**caffe**) 模型。这会加载模型架构和预训练的模型**权重**。

5.  **预处理输入图像**：使用 **opencv-python** 的 **imread()** 函数加载输入图像，将其调整为固定的**宽度**（同时保持**宽高比**，即**高度**会自动调整，使图像不会看起来被拉伸或挤压）。使用 **cv2.dnn.blobFromImage()** 函数创建一个 **4D blob**——一个格式为 **(batch_size, channels, height, width)** 的图像批次，用于馈送到深度神经网络模型。该函数执行均值减法并将图像调整为 300×300 像素（这是 MobileNet-SSD 期望的输入尺寸）。

6.  **运行目标检测**：一旦创建了 **blob**，使用 **net.setInput()** 和 **net.forward()** 方法将其传递给网络（运行前向传播）并获取检测结果。

7.  **处理检测结果**：遍历检测结果，根据**置信度分数**过滤掉弱检测结果。
    a.  **置信度**：过滤掉置信度分数低于 0.3 的检测结果。
    b.  **边界框**：计算每个检测到的目标的边界框坐标。

8.  **绘制边界框和标签**：一旦获得有效的检测结果，使用 **PIL** 在图像上绘制边界框和标签，以获得更好的文本渲染效果，它确保比 **opencv-python** 的原生 **putText()** 方法更平滑的文本渲染。

9.  **显示输出图像**：最后，显示带有检测到的目标的图像。*图 8.2* 展示了标注后的输出图像。

现在，请参考以下代码片段：

```python
prototxt = 'models/MobileNetSSD_deploy.prototxt.txt'
model = 'models/MobileNetSSD_deploy.caffemodel'
conf = 0.3
labels = ["background", "aeroplane", "bicycle", "bird", "boat",
         "bottle", "bus", "car", "cat", "chair", "cow", "diningtable",
         "dog", "horse", "motorbike", "person", "pottedplant", "sheep",
         "sofa", "train", "tvmonitor"]

HSV_tuples = [(x/len(labels), 0.8, 0.8) for x in range(len(labels))]
colors = list(map(lambda x: colorsys.hsv_to_rgb(*x), HSV_tuples))

net = cv2.dnn.readNetFromCaffe(prototxt, model)
image = cv2.imread('images/dog_cycle.jpg')
image = imutils.resize(image, width=400)
(h, w) = image.shape[:2]
blob = cv2.dnn.blobFromImage(cv2.resize(image, (300, 300)), 0.007843,
                            (300, 300), 127.5)

net.setInput(blob)
detections = net.forward()

for i in np.arange(0, detections.shape[2]):
    # extract the confidence
    confidence = detections[0, 0, i, 2]
    if confidence > conf:
        # extract the index of the class label from the `detections`,
        # compute(x, y)-coordinates of the bounding box for the object
        idx = int(detections[0, 0, i, 1])
        box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
        (startX, startY, endX, endY) = box.astype("int")

        # draw the prediction on the image
        label = "{}: {:.2f}%".format(labels[idx], confidence * 100)
        color = tuple([int(255*x) for x in colors[idx]])
        y = startY - 15 if startY - 15 > 15 else startY + 15
        pil_im = Image.fromarray(cv2.cvtColor(image,cv2.COLOR_BGR2RGB))
        thickness = (image.shape[0] + image.shape[1]) // 300
        font = ImageFont.truetype("arial.ttf", 15)
        draw = ImageDraw.Draw(pil_im)
        label_size = draw.textsize(label, font)

        if startY - label_size[1] >= 0:
            text_origin = np.array([startX, startY - label_size[1]])
        else:
            text_origin = np.array([startX, startY + 1])
        for i in range(thickness):
            draw.rectangle([startX + i, startY + i, endX - i, endY - i],
                          outline=color)

        draw.rectangle([tuple(text_origin), tuple(text_origin +
                          label_size)], fill=color)
        draw.text(text_origin, label, fill=(0, 0, 0), font=font)
        del draw
```

## 使用 GluonCV 和 MXNet 的 YOLOv3

在本节中，我们将演示如何使用强大的 **YOLOv3** 模型，配合 **GluonCV** 工具包和 **MXNet** 框架进行目标检测。该框架提供了高级、高效且灵活的 API，以及预训练的最先进模型，可用于快速原型开发和部署。如前所述，**YOLOv3** 是最受欢迎的端到端目标检测模型之一，因为它在速度和精度之间取得了平衡。它能实时处理图像，只需一次神经网络前向传播即可做出预测，因此得名 **You Only Look Once**。现在，我们将探讨 YOLOv3 的架构，强调其优势，并通过 Python 代码演示如何将其应用于目标检测任务。

## YOLOv3 架构

YOLOv3 是 YOLO 系列目标检测模型的第三次迭代，旨在通过预测边界框和类别概率来检测图像中的多个物体。它的工作原理是将图像划分为网格，并为每个网格单元生成边界框坐标和类别标签。
与之前的版本相比，YOLOv3 在以下方面进行了改进：

- **多尺度预测**：YOLOv3 在三个不同的尺度上预测边界框，使其能够检测大小不同的物体。
- **边界框预测**：它为每个边界框预测四个坐标（x、y、宽度和高度），并使用 **锚框** 来提高定位精度。
- **特征提取器（Darknet-53）**：YOLOv3 使用 **Darknet-53**（一个由残差连接构建的 53 层 CNN，仅使用 3×3 和 1×1 卷积）作为其骨干网络，与早期版本（YOLOv2 使用 Darknet-19）相比，它更深、更强大。

下图展示了 YOLOv3 的架构：

![](img/17b0637b2571b87cf33e7a49631647a1_464_0.png)

图 8.3：YOLOv3 架构
来源：https://www.researchgate.net/publication/340019698_Fabric_defect_detection_using_the_improved_YOLOv3_model

## YOLOv3 的优势

YOLOv3 的优势在于：

- **速度**：YOLOv3 以其速度著称，适用于实时目标检测。
- **高精度**：虽然更快的模型可能会牺牲一些精度，但 YOLOv3 在速度和精度之间取得了良好的平衡。
- **单阶段检测**：与两阶段检测器（如 Faster R-CNN）不同，YOLOv3 在一次前向传播中做出预测，从而缩短了推理时间。

**GluonCV** 和 **MXNet** 是开源库，分别用于促进计算机视觉领域的深度学习和通用 **GPU** 加速计算。以下几点更清晰地概述了它们在深度学习生态系统中的特性和作用：

- **MXNet**：Apache MXNet 是一个灵活、高效且可扩展的深度学习框架，支持快速的模型训练和推理。它旨在兼顾开发者友好性和高性能，支持多种编程语言，包括 Python、C++、Scala 和 R。MXNet 以其在内存和计算速度方面的效率而闻名，适用于从移动设备到分布式 GPU 集群的各种深度学习任务。
- **GluonCV**：GluonCV 是一个建立在 MXNet 深度学习框架之上的综合性计算机视觉工具包。GluonCV 为物体检测、分割、姿态估计等任务提供了预训练模型。MXNet 是一个灵活高效的深度学习框架，支持动态计算图，使其成为研究和生产应用的理想选择。

## 使用 GluonCV 的 YOLOv3 进行目标检测

在接下来的演示中，我们将使用 GluonCV 中提供的预训练 YOLOv3 模型来检测图像中的物体。接下来的 Python 代码片段将允许我们加载一个预训练的 YOLOv3 模型，使用该模型处理输入图像，并显示检测到的物体。

1. **安装所需的库**：首先，你需要安装 **gluoncv** 库和 **mxnet**（如果尚未安装）。可以使用 **pip install** 进行安装。
2. **导入必要的包**：下一步是从 **gluoncv** 和 **matplotlib** 导入所需的模块：
   a. **gluoncv 的 model_zoo**：提供对预训练模型的访问，包括 YOLOv3。
   b. **gluoncv 的 data.transforms.presets**：包含根据模型要求预处理输入图像的实用函数。
   c. **matplotlib.pylab**：用于显示结果图像。

> 注意：依赖项提醒：GluonCV 需要 PyTorch 版本 ≥1.4.0 且 <2.0.0。如果你的 PyTorch 版本不在此范围内，你可能需要使用 **pip** 或 **conda** 进行升级。

```
# !pip install gluoncv
# !pip install mxnet
from gluoncv import model_zoo, data, utils
from matplotlib import pyplot as plt
```

3. **加载预训练的 YOLOv3 模型**：加载一个以 **Darknet-53** 为骨干网络的预训练 **YOLOv3** 模型（使用 **model_zoo.get_model()**），该模型已在 **PASCAL VOC** 数据集上进行训练。这里的 **yolo3_darknet53_voc** 指的是在 **VOC** 数据集上训练的、使用 **Darknet-53** 的 YOLOv3 模型，该数据集包含物体类别。

```
net = model_zoo.get_model('yolo3_darknet53_voc', pretrained=True)
```

4. **预处理输入图像**：加载输入图像，并使用 **gluoncv** 的预设转换应用 YOLOv3 特定的预处理：
   a. **load_test()**：此函数处理图像加载和调整大小，将图像转换为 YOLOv3 所需的输入格式。
   b. **short=512**：将图像的较短边调整为 512 像素，同时保持 **宽高比**（即图像 **宽度** 与 **高度** 的比例）。
   c. 预处理后的图像存储在变量 x 中，将用作模型的输入。原始图像（调整大小后）存储在变量 img 中，用于可视化。从下一个代码片段可以看出，预处理后的图像 **x** 的形状为 (1, 3, 512, 512)：

```
x, img = data.transforms.presets.yolo.load_test('images/dog_cycle.jpg', short=512)
print('Shape of pre-processed image:', x.shape)
# Shape of pre-processed image: (1, 3, 512, 683)
```

5. **运行目标检测**：将预处理后的图像 **x** 传递给模型，并运行一次 **前向传播**（使用函数 **net()**），以获取检测到的物体的 **类别 ID**、**分数**（置信度）和 **边界框**：
   a. **class_IDs**：包含每个检测到的物体的预测类别 ID。
   b. **scores**：包含预测的置信度分数。
   c. **bounding_boxes**：包含每个检测到的物体的边界框坐标。

6. **可视化结果**：最后，我们通过在图像上绘制边界框和类别标签来可视化检测到的物体：
   a. **utils.viz.plot_bbox()**：这是库 **gluoncv** 中的一个实用函数，用于在图像上绘制边界框和标签。
   b. **img**：绘制边界框的原始图像。
   c. **bounding_boxes[0]**：**YOLOv3** 预测的边界框。
   d. **scores[0]**：每个边界框的置信度分数。
   e. **class_IDs[0]**：检测到的物体的类别 ID。
   f. **net.classes**：YOLOv3 训练时所用的物体类别列表。
   g. **linewidth=6**：设置边界框线条的宽度。
   h. **fontsize=20**：设置类别标签的字体大小。

7. **显示输出**：使用 **matplotlib.pylab** 显示带有边界框的图像。这将显示带有检测到物体的图像，每个物体都被一个边界框包围，并标注其 **预测类别** 和 **置信度分数**。

```
class_IDs, scores, bounding_boxes = net(x)

plt.figure(figsize=(10,10))
utils.viz.plot_bbox(img, bounding_boxes[0], scores[0], class_IDs[0], \
                    class_names=net.classes, ax=plt.gca(), \
                    linewidth=6, fontsize=20)
plt.axis('off')
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_466_0.png)

**图 8.4**：*使用 gluoncv 的 YOLOv3 检测物体*

## 使用 ultralytics 的 YOLOv8

在本节中，我们将深入探讨 **YOLOv8**，这是 YOLO 系列中的尖端模型之一，通过 **ultralytics** 包实现。YOLOv8 在其前代模型的基础上进行了改进，提供了更快的推理速度、更高的精度和更简洁的接口。这使其适用于实时和高性能的目标检测任务。

我们将探讨YOLOv8的架构，介绍其安装过程，并解释如何训练、评估模型以及使用该模型进行图像中的目标检测。为了展示其实际应用，我们将逐步分解一个Python代码示例。

## YOLOv8 架构

YOLOv8是YOLO系列的最新迭代版本之一，延续了其作为最快、最精确目标检测模型之一的传统。YOLOv8在以下方面进行了显著增强：

- **精度**：YOLOv8在目标定位和分类方面优于之前的版本。
- **速度**：通过优化，YOLOv8速度更快，尤其是在使用GPU时。
- **灵活性**：它支持多种输入图像尺寸，并且可以高效地部署在CPU和GPU环境中。

## Ultralytics YOLOv8 模型类型

**ultralytics** 包提供了多种 **YOLOv8** 模型尺寸，从追求速度的 **YOLOv8n (nano)** 到追求精度的 **YOLOv8x (extra-large)**。这些模型尺寸允许用户根据其用例在 **快速推理** 或 **更高精度** 之间进行选择，如下图所示：

| 模型 | 尺寸 | 参数量 (M) | FLOPs (B) | 速度 (ms) | 精度 (mAP) | 用例 |
|---|---|---|---|---|---|---|
| **YOLOv8n** | 纳米 | ~ 3.2M | ~ 8.7B | 最快 (~2ms) | 较低 | 实时应用、边缘设备、移动应用 |
| **YOLOv8s** | 小型 | ~ 11.2M | ~ 28.6B | 快速 (~3ms) | 中等 | 无人机、嵌入式系统、速度关键任务 |
| **YOLOv8m** | 中型 | ~ 25.9M | ~ 78.9B | 均衡 (~5ms) | 良好 | 速度与精度均衡的通用目标检测 |
| **YOLOv8l** | 大型 | ~ 43.7M | ~ 165.2B | 较慢 (~5ms) | 高 | 工业自动化、安防摄像头 |
| **YOLOv8x** | 超大 | ~68.2M | ~ 257.8B | 最慢 (~12ms) | 最高 | 高精度应用、研究、医学成像 |

**表 8.2：** *ultralytics YOLOv8 模型的速度与精度权衡*

## YOLOv8 的优势

YOLOv8的优势如下所列：

- **端到端模型处理**：它将训练、验证和预测全部集成在一个API中。
- **轻量级**：模型 **YOLOv8n (nano)** 以 **低内存** 需求提供 **高速** 目标检测。
- **易于使用**：该模型可以快速部署在各种平台上，包括移动和边缘设备。

## 使用 Python 和 YOLOv8 进行目标检测

现在，让我们演示如何使用 **ultralytics** 包和YOLOv8进行目标检测。接下来的Python代码片段将用于演示使用YOLOv8进行目标检测。让我们了解其工作原理：

1.  **检查GPU可用性**：函数 **torch.cuda.is_available()** 在系统拥有支持 **CUDA** 的 **GPU** 时返回 **True**，否则返回 **False**。
2.  **加载YOLOv8模型**：从 **ultralytics** 库导入YOLO模块并加载 **YOLOv8n (nano)** 模型。**yolov8n.pt** 文件是为轻量级快速目标检测设计的预训练模型。当你调用 **YOLO("yolov8n.pt")** 时，**ultralytics** 库会检查 **yolov8n.pt** 是否存在于缓存中。如果不存在，它会自动从官方 **Ultralytics** 模型中心下载预训练权重。然后加载预训练的 **YOLOv8n** 模型，该模型针对速度和高效推理进行了优化。
3.  **训练YOLOv8模型**：该模型在 **COCO8** 数据集（**Ultralytics** 提供的 **COCO** 数据集的一个小型样本版本）上使用 **model.train()** 方法训练100个周期，图像大小调整为640x640像素。此函数的 **data** 参数指向包含数据集配置的 **YAML** 文件。**device** 参数确保模型在可用时运行在 **GPU** 上，否则默认使用CPU（你必须在GPU上训练以避免训练非常缓慢：如果你没有本地配置的支持 **CUDA** 的 **GPU** 或 **NVIDIA** 显卡，请使用 **Google Colab**，因为它提供对强大GPU/TPU的免费访问以运行深度学习模型）。以下是该函数的输入参数列表：
    a. **data="coco8.yaml"**：指定数据集配置文件的路径。**coco8** 数据集是COCO数据集的一个小子集，通常用于快速测试。
    b. **epochs=100**：设置训练模型的周期数。一个周期是遍历整个数据集一次。
    c. **imgsz=640**：在训练期间将图像大小调整为640x640像素，以标准化输入尺寸，从而获得更好的精度。
    d. **device=0**：如果可用，则在GPU上运行训练（0指第一个GPU）。如果没有GPU可用，则在CPU上运行。

训练过程包括：

a. 加载YAML文件中指定的数据集。
b. 训练模型指定的周期数。
c. 记录训练结果，包括损失和精度等指标。

请参考以下代码片段：

```python
import torch
print(torch.cuda.is_available())
# True

from ultralytics import YOLO
# 加载模型
model = YOLO("yolov8n.pt")

# 训练模型
train_results = model.train(
    data="coco8.yaml",  # 数据集YAML路径
    epochs=100,  # 训练周期数
    imgsz=640,  # 训练图像大小
    device=0 if torch.cuda.is_available() else "cpu",  # 运行设备，
    # 即 device=0 或 device=0,1,2,3 或 device=cpu
)
```

请参考下图查看训练过程的进展：

![](img/17b0637b2571b87cf33e7a49631647a1_469_0.png)

**图 8.5：使用 ultralytics 训练 YOLOv8**

4.  **评估模型**：模型训练完成后，需要在验证数据集上进行评估以衡量其性能。**model.val()** 方法在验证数据集上运行评估，并返回性能评估指标字典，例如 **精确率**、**召回率**、**F1分数**、**mAP50**（在 **IoU** 阈值为0.50时的平均精度均值：它评估模型在检测与真实值重叠至少50%的目标时的准确性）、**速度指标**（包括 **推理时间**、**非极大抑制** 时间）等。这些指标有助于评估模型学习检测目标的效果。
5.  **在图像上执行目标检测**：在这里，我们使用训练好的 **YOLOv8** 模型对输入（测试）图像执行目标检测。模型处理图像并输出预测结果，包括检测到的目标的边界框、置信度分数和类别标签。

    a. **model("images/dog_cycle.jpg")**：对指定图像执行目标检测并返回检测结果。
    b. **results[0].show()**：显示在检测到的目标周围绘制了边界框和类别标签的图像。YOLOv8使用其内置方法自动处理可视化。

检测过程包括：
a. 预处理输入图像（调整大小、归一化等）。
b. 将图像输入YOLOv8模型以预测边界框和类别标签。
c. 在原始图像上绘制边界框并显示结果。

现在让我们使用（之前训练好的）模型进行 **推理**：使用它来检测测试图像中的目标，以测试图像作为输入对模型运行 **前向传播**，如下一个代码片段所示：

```python
# 在验证集上评估模型性能
metrics = model.val()

# 在图像上执行目标检测
results = model("images/dog_cycle.jpg")
results[0].show()
```

下图显示了获得的带有检测目标的标注图像。如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_470_0.png)

**图 8.6：** *使用 ultralytics 和 YOLOv8 检测目标*

## 使用 YOLOv4 Darknet 进行迁移学习的自定义目标检测

预训练的目标检测模型可能并不总是足够，因为它们是在通用数据集上训练的，可能无法识别自定义目标，因此迁移学习是使模型适应新的、特定类别的一个好选择。在本节中，我们将介绍在 **Google Colab** 中使用YOLOv4通过 **迁移学习** 创建自定义目标（**浣熊**）检测器的过程（在 [https://colab.research.google.com/](https://colab.research.google.com/) 创建一个笔记本并按照以下列出的步骤操作）。**YOLOv4** 同样是一个高效的端到端目标检测模型，在速度和精度之间提供了出色的权衡。按照列出的步骤设置环境、训练模型，并使用 **浣熊检测** 数据集在未见过的图像上进行测试：

1.  **设置环境**：首先克隆YOLOv4仓库并在Google Colab中设置依赖项（使用Google Colab在GPU上训练模型）。YOLOv4是在 **Darknet** 框架中实现的，我们

## 为迁移学习加载预训练权重

**YOLOv4** 支持**迁移学习**，这使我们能够**微调**在大型数据集（如**COCO：通用物体上下文数据集**）上预训练的模型。这显著减少了为自定义数据集训练所需的时间（相比从头开始训练）。现在，让我们按照以下步骤操作：

1.  **下载预训练权重**：我们需要下载预训练模型 **yolov4.conv.137**，并使用终端中的以下命令将其复制到正确的文件夹（**build/darknet/x64**）。这些权重将用于初始化训练网络。

```
!wget -P build/darknet/x64/
#https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v3_optimal/yolov4.conv.137
```

2.  **挂载 Google Drive 以获取数据**：由于我们的数据集存储在 Google Drive 中，我们需要将其直接挂载到 Colab 中，以便访问你的训练图像和标签。

```
# Load the Drive helper and mount
from google.colab import drive

# This will prompt for authorization.
drive.mount('/content/drive')
# Mounted at /content/drive
```

现在，Google Drive 中的文件可以从 Colab 访问了，请将图像/文本标注复制到模型所需的正确路径（**build/darknet/x64/data/obj/**）：

```
%cp -r "/content/drive/MyDrive/racoon/." build/darknet/x64/data/obj/
```

此命令将图像/相应的标注从 Google Drive 复制到 Colab 文件夹，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_474_0.png)

使用以下命令验证图像和标注（.txt）文件的数量是否完全相同（总共 196 个）：

```
bash
%ls -1 build/darknet/x64/data/obj/*.jpg | wc -l
#196
%ls -1 build/darknet/x64/data/obj/*.txt | wc -l
#196
```

3.  **准备图像列表**：要训练 **YOLOv4**，我们需要两个文本文件（**train.txt** 和 **valid.txt**），其中列出了训练和验证图像的路径。让我们随机划分数据集，每张图像有 80% 的概率被分配到**训练**数据集，20% 的概率被分配到**验证**数据集，由一个设置了种子的随机数生成器决定以确保可重复性，如下一个代码片段所示：

```
python
import os, fnmatch
import numpy as np

train_file = open("build/darknet/x64/data/train.txt", "w")
valid_file = open("build/darknet/x64/data/valid.txt", "w")
listOfFiles = os.listdir('build/darknet/x64/data/obj/')
pattern = "*.jpg"
np.random.seed(24) # for reproducibility
for f_name in listOfFiles:
    if fnmatch.fnmatch(f_name, pattern):
        if np.random.rand(1) < 0.8:
            train_file.write("build/darknet/x64/data/obj/"+f_name+"\n")
            #print ("data/obj/"+f_name)
        else:
            valid_file.write("build/darknet/x64/data/obj/"+f_name+"\n")

train_file.close()
valid_file.close()
```

此脚本将图像文件随机分配到 **train.txt** 和 **valid.txt** 中。

4.  **验证数据**：要验证每个数据集中的图像数量，你可以统计 **train.txt** 和 **valid.txt** 文件中的行数，如下所示：

```
python
# Count number of files
```

将需要从源代码构建。

2.  **克隆 Darknet 仓库**：运行以下命令克隆官方 YOLOv4 Darknet GitHub 仓库：

```
# run in google colab (you could run on WSL too)
!git clone https://github.com/AlexeyAB/darknet/
%cd darknet/
```

使用前面的命令，首先将 Darknet 仓库克隆到当前工作目录，然后导航到 **Darknet** 目录。

3.  **安装依赖项**：修改 **Makefile** 以启用 GPU 和 **opencv**，然后运行 make 来创建 darknet 可执行文件：

```
!apt install libopencv-dev python-opencv ffmpeg
```

4.  **OpenCV** 将有助于图像增强和其他预处理任务。现在，让我们修改 Darknet **Makefile** 以启用 GPU、CUDNN 和 OpenCV：

```
!sed -i 's/OPENCV=0/OPENCV=1/g' Makefile
!sed -i 's/GPU=0/GPU=1/g' Makefile
!sed -i 's/CUDNN=0/CUDNN=1/g' Makefile
# %cat Makefile
```

5.  **构建 Darknet**：进行这些更改后，构建 Darknet 框架（使用所示的 **make** 命令）。此过程将编译支持 OpenCV、GPU 和 CUDNN 的 Darknet，从而显著加快训练和推理速度。

```
!make
```

6.  **下载/准备数据集**：在此步骤中，我们将为自定义物体检测设置数据集。从一个浣熊图像数据集开始，这些图像已标注边界框，用于训练 **YOLOv4** 模型。（压缩的）数据集可以从本书的 GitHub 仓库下载（**https://github.com/sandipan/Book-BPB600/blob/main/Chapter08/images/raccoons.zip**，下载并解压）。图像中包含一个或多个自定义物体（**浣熊**）实例。

每张图像都有一个同名的对应 **text** 文件，其中精确指定了 YOLOv4 Darknet 模型接受的格式的**边界框**，格式为 **[class, x, y, width, height]**。

在此标注中，

a.  前两个坐标 (x, y) 代表**边界框**的**中心**。
b.  接下来的两个分别代表边界框的**宽度**和**高度**。

这里我们为你提供了标注图像（以及用于训练图像的物体真实标签和边界框）。在练习部分，你将探索如何使用互联网上可用的工具手动/自动/半自动地标注和提取自己图像中的边界框坐标。

由于我们将使用 **Google Colab** 来训练 **YOLOv4 Darknet** 模型，我们需要将标注图像上传到 **Google Drive**，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_472_0.png)

从上图可以看出，Google Drive 中包含一个名为 **raccoon** 的文件夹，其中上传了所有图像和相应的真实标注文本（包含边界框坐标）。其中一张图像、真实类别（id 0，我们只想检测一个自定义类别 **浣熊**）和相应的标注边界框（归一化）坐标显示在右侧的 *图 8.8* 中。

7.  **定义类别**：由于我们检测的是浣熊，我们需要创建一个列出物体类别的文件（在我们的例子中，只有一个类别）。让我们创建一个类别标签文件，如下所示：

```
python
all_classes = """Raccoon"""

file = """text_file = open("build/darknet/x64/data/obj.names", "w");
            text_file.write(all_classes);text_file.close()"""

exec(file)
%cat build/darknet/x64/data/obj.names
# Raccoon
```

这将创建 **obj.names** 文件，其中列出了所有物体类别，在本例中为 **Raccoon**。

8.  **定义数据文件**：我们需要创建一个文件 **build/darknet/x64/data/obj.data**（使用以下命令），其中指定有关数据的信息（例如，类别数量、训练和验证数据的路径），以及模型检查点保存的位置），如下所示：

```
python
obj_data = """
classes= 1
train = build/darknet/x64/data/train.txt
valid = build/darknet/x64/data/valid.txt
names = build/darknet/x64/data/obj.names
backup = build/darknet/x64/backup/
"""

file = """text_file = open("build/darknet/x64/data/obj.data", "w");
            text_file.write(obj_data);text_file.close()"""

exec(file)
%cat build/darknet/x64/data/obj.data
classes= 1
train = build/darknet/x64/data/train.txt
valid = build/darknet/x64/data/valid.txt
names = build/darknet/x64/data/obj.names
backup = build/darknet/x64/backup/
```

这里的训练和验证文本文件（分别是 **train.txt** 和 **valid.txt**）列出了**训练**集和**验证**集图像的名称，而 **backup** 表示训练期间保存模型检查点的位置。它还指定了我们有一个要检测的单一物体类别（**classes=1**）。

## 为自定义训练配置 YOLOv4

YOLOv4 需要进行配置以匹配您数据集中的目标类别数量。我们将从复制默认配置文件开始，然后为我们的自定义训练任务进行编辑。请按照以下准备步骤操作：

1.  **编辑 YOLOv4 配置文件**：将默认的 **yolov4.cfg** 文件复制为 **yolov4_train.cfg**，并为您的自定义训练进行必要的更改：

```
%cp cfg/yolov4.cfg cfg/yolov4_train.cfg
!sed -i 's/batch=1/batch=8/g' cfg/yolov4_train.cfg
!sed -i 's/subdivisions=1/subdivisions=2/g' cfg/yolov4_train.cfg
!sed -i 's/classes=80/classes=1/g' cfg/yolov4_train.cfg
!sed -i 's/filters=255/filters=18/g' cfg/yolov4_train.cfg
!sed -i 's/max_batches = 500200/max_batches = 2000/g' cfg/yolov4_train.cfg
!sed -i 's/steps=400000,450000/steps=1800,2200/g' cfg/yolov4_train.cfg
```

2.  从前面的代码可以看出，超参数值的更改方式如下：

    a. **batch**：设置为 8（较小的值）以加快收敛速度（同时也因为**训练**图像数量较少）。作为练习，请尝试使用 3 个不同的值（即 16、8 和 4）并观察其对训练的影响。
    b. **subdivisions**：设置为 2，以减少 GPU 内存负载。
    c. **classes**：对于浣熊检测设置为 1（需要将类别数更改为 1，因为我们这里只对检测单个目标感兴趣，而原始配置文件中是 80）。
    d. **filters**：设置为 18，计算公式为 (classes + 5) × 3 = (1 + 5) × 3。
    e. **max_batches**：设置为 2000（建议至少为 **2000*类别数**），模型检查点将分别在批次 500、1000 和 2000 时保存。
    f. **steps**：设置为 1800 和 2200 用于学习率衰减。

我们拥有的图像总数为 196 张，其中 151 张用于训练，其余用于验证。用于训练 YOLOv4 模型的配置文件相关部分（包含部分超参数）如下：

```
[net]
# Training
batch=8
subdivisions=2
width=416
height=416
channels=3
momentum=0.949
decay=0.0005
angle=0
saturation = 1.5
exposure = 1.5
hue=.1

learning_rate=0.0013
burn_in=1000
max_batches = 2000
policy=steps
steps=1800,2200
scales=.1,.1

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=1024
activation=leaky

[convolutional]
size=1
stride=1
pad=1
filters=18
activation=linear

[yolo]
mask = 6,7,8
anchors = 12, 16, 19, 36, 40, 28, 36, 75, 76, 55, 72, 146, 142, 110, 192, 243, 459, 401
classes=1
```

图 8.9：YOLOv4 配置文件

现在我们可以开始在我们的标注图像上训练模型，使用预训练权重进行初始化，使用以下代码行。

3.  **训练模型**：现在我们准备好训练自定义的 YOLOv4 模型了。执行以下命令开始训练：

```
!./darknet detector train build/darknet/x64/data/obj.data cfg/yolov4_train.cfg build/darknet/x64/yolov4.conv.137 -dont_show
```

此命令使用数据集、配置文件和预训练权重来训练模型。下图显示了几次训练迭代：

![](img/17b0637b2571b87cf33e7a49631647a1_476_0.png)

图 8.10：YOLOv4 的训练迭代

完成 2000 个批次可能需要大约 30 分钟到 1 小时，最终，模型权重将存储在提供的 **backup** 文件夹中的一个文件（**yolov4_train_final.weights**）中。

4.  **模型选择/测试模型/预测**：现在，让我们使用刚刚训练好的模型进行预测：
    a. 由于批次大小 8 和细分大小 2 导致了更高的准确性（以**交并比**或 **IOU** 衡量），因此选择相应的模型作为最佳拟合模型。
    b. 保存的最终模型检查点（**yolov4_train_final.weights**）可用于预测（使用未见过的图像 **racoons.jpg**，您需要先将其上传到 **colab**），使用以下命令。
    c. 标注后的输出将保存为同一目录中的 **predictions.jpg**。如果您想将结果保存到特定文件，可以将输出重定向到文件。

```
!./darknet detector test build/darknet/x64/data/obj.data cfg/yolov4_train.cfg \
    build/darknet/x64/backup/yolov4_train_final.weights \
    -dont_show /content/raccoons.jpg
# Predictions
# Raccoon: 79%
# Raccoon: 75%
# Raccoon: 99%
```

如果您运行前面的代码片段，您应该会看到浣熊目标被检测到，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_477_0.png)

从前面的图中可以看出，测试图像中的所有 3 只浣熊都被模型检测到了，置信度分别为 79%、75% 和 99%，即使其中几只是*部分遮挡*的。

## 使用 Mask R-CNN 进行选择性着色

**Mask R-CNN** 是一个强大的深度学习模型，用于**实例分割**，它不仅能检测图像中的目标，还能为每个单独的目标实例生成高质量的**像素级分割掩码**。它建立在 **Faster R-CNN** 的目标检测能力之上，并将其扩展到包括精确的分割。让我们首先熟悉关键术语和组件：

- **目标检测**：通过预测边界框和类别标签来识别和定位图像中的目标。
- **实例分割**：一项更细粒度的任务，为每个检测到的目标创建像素级掩码，甚至可以区分同一类别的重叠实例。
- **骨干网络**：通常是一个深度 CNN（例如，带有 **FPN** 的 **ResNet-50** 或 **ResNet-101**），用于从输入图像中提取丰富的层次特征。
- **区域提议网络 (RPN)**：从骨干特征生成候选目标区域（区域提议）。
- **RoIAlign**：这是对早期 **RoIPool** 的关键改进，**RoIAlign** 使用双线性插值精确地保留空间位置，这对于像掩码预测这样的像素级任务至关重要。
- **边界框和掩码预测**：模型同时预测目标类别、细化边界框，并为每个目标生成二进制掩码（分割）。

该模型是 **Faster R-CNN** 模型的扩展，添加了一个与边界框识别并行的预测目标掩码的分支。在本节中，我们将使用 **Mask R-CNN** 模型来检测图像中的目标并生成实例分割掩码。然后，这些掩码将用于对检测到的目标进行选择性着色，同时将背景保留为灰度。

这里我们将使用 **mrcnn** 库，这是 **Mask R-CNN** 模型在 **keras** 和 **tensorflow** 中的一个实现，用于目标检测和实例分割，支持训练、推理和可视化。您可以通过克隆官方的 Mask R-CNN GitHub 仓库并安装其依赖项来安装 **mrcnn** 库，方法如下：

```
# clone the repository
git clone https://github.com/matterport/Mask_RCNN.git
cd Mask_RCNN
# install required packages
pip install -r requirements.txt
# install the library
python setup.py install
```

以下 Python 代码片段使用 **Mask R-CNN** 对图像中检测到的目标执行选择性着色。以下是实现选择性着色的分步说明：

1.  **加载 Mask R-CNN 模型和权重**：像往常一样，首先导入必要的库，如 mrcnn、**numpy** 和 **matplotlib**。然后，下载在 **COCO** 数据集（包含 80 个目标类别）上预训练的 Mask R-CNN 权重，并将其保存在 **COCO_MODEL_PATH** 指定的位置。这些权重将用于初始化模型以进行推理或微调。

```
from mrcnn import utils, visualize
import mrcnn.model as modellib
from mrcnn.config import Config
import os
import numpy as np
```

```
COCO_MODEL_PATH = "models/mask_rcnn_coco.h5"
if not os.path.exists(COCO_MODEL_PATH):
    utils.download_trained_weights(COCO_MODEL_PATH)
# Downloading pretrained model to models/mask_rcnn_coco.h5 ...
# ... done downloading pretrained model!
```

## 2. 如果你想训练 Mask R-CNN 模型，我们需要为在 MS COCO 上的训练提供一个配置对象。

- a. 配置类必须继承自基础 **Config** 类，并覆盖针对 COCO 数据集的特定值。
- b. 为配置类赋予一个易于识别的名称（例如，**CocoConfig**，如接下来的代码片段所示）。
- c. 根据 GPU 的可用内存及其能容纳的图像数量，调整 **IMAGES_PER_GPU**。
- d. 将可用 GPU 的数量指定为 **GPU_COUNT**。
- e. 将类别数量（包括背景）指定为 **NUM_CLASSES**（COCO 有 80 个类别 + 1 个 **Background** 类别）。

## 3. 由于我们将使用该模型进行**推理**，因此无需训练，让我们定义 **InferenceConfig** 类：

- a. 将批处理大小设置为 1，因为我们将一次对一张图像进行推理（通常，**BATCH_SIZE = GPU_COUNT * IMAGES_PER_GPU**），如接下来的代码片段所示：

```python
class CocoConfig(Config):
    NAME = "coco"
    IMAGES_PER_GPU = 1
    NUM_CLASSES = 81

class InferenceConfig(CocoConfig):
    GPU_COUNT = 1
    IMAGES_PER_GPU = 1
    BATCH_SIZE = 1
```

- b. 让我们使用接下来的代码片段显示 **config** 文件：

```python
config = InferenceConfig()
config.display()
# Configurations:
# BACKBONE                    resnet101
# BACKBONE_STRIDES            [4, 8, 16, 32, 64]
# BATCH_SIZE                  1
# BBOX_STD_DEV                [0.1 0.1 0.2 0.2]
# COMPUTE_BACKBONE_SHAPE      None
# DETECTION_MAX_INSTANCES     100
# DETECTION_MIN_CONFIDENCE    0.7
# DETECTION_NMS_THRESHOLD     0.3
# FPN_CLASSIF_FC_LAYERS_SIZE  1024
# GPU_COUNT                   1
# GRADIENT_CLIP_NORM          5.0
# IMAGES_PER_GPU              1
# IMAGE_MAX_DIM               1024
# IMAGE_META_SIZE             93
# IMAGE_MIN_DIM               800
# IMAGE_MIN_SCALE             0
# IMAGE_RESIZE_MODE           square
# IMAGE_SHAPE                 [1024 1024   3]
# LEARNING_MOMENTUM           0.9
# LEARNING_RATE               0.001
# LOSS_WEIGHTS                {'rpn_class_loss': 1.0,
#                              'rpn_bbox_loss': 1.0,
#                              'mrcnn_class_loss': 1.0,
#                              'mrcnn_bbox_loss': 1.0,
#                              'mrcnn_mask_loss': 1.0}
# MASK_POOL_SIZE              14
# MASK_SHAPE                  [28, 28]
# MAX_GT_INSTANCES            100
# MEAN_PIXEL                  [123.7 116.8 103.9]
# MINI_MASK_SHAPE             (56, 56)
# NAME                        coco
# NUM_CLASSES                 81
# POOL_SIZE                   7
# POST_NMS_ROIS_INFERENCE     1000
# POST_NMS_ROIS_TRAINING      2000
# ROI_POSITIVE_RATIO          0.33
# RPN_ANCHOR_RATIOS           [0.5, 1, 2]
# RPN_ANCHOR_SCALES           (32, 64, 128, 256, 512)
# RPN_ANCHOR_STRIDE           1
# RPN_BBOX_STD_DEV            [0.1 0.1 0.2 0.2]
# RPN_NMS_THRESHOLD           0.7
# RPN_TRAIN_ANCHORS_PER_IMAGE 256
# STEPS_PER_EPOCH             1000
# TOP_DOWN_PYRAMID_SIZE       256
# TRAIN_BN                    False
# TRAIN_ROIS_PER_IMAGE        200
# USE_MINI_MASK               True
# USE_RPN_ROIS                True
# VALIDATION_STEPS            50
# WEIGHT_DECAY                0.0001
```

## 4. 在推理模式下（使用 **mode="inference"**）创建 Mask R-CNN 模型对象，使用 **config**。加载在 **MS COCO** 上训练的权重（使用 **load_weights()** 方法）。

```python
model = modellib.MaskRCNN(mode="inference", model_dir='.', config=config)
model.load_weights(COCO_MODEL_PATH, by_name=True)
```

## 5. 接下来的代码片段列出了 COCO 类别名称；列表中有 81 个类别。列表中的索引即为其 ID。例如，你可以使用 **class_names.index('teddy bear')** 获取 **teddy bear** 类别的 ID。

```python
class_names = ['BG', 'person', 'bicycle', 'car', 'motorcycle', 'airplane',
               'bus', 'train', 'truck', 'boat', 'traffic light',
               'fire hydrant', 'stop sign', 'parking meter', 'bench', 'bird',
               'cat', 'dog', 'horse', 'sheep', 'cow', 'elephant', 'bear',
               'zebra', 'giraffe', 'backpack', 'umbrella', 'handbag', 'tie',
               'suitcase', 'frisbee', 'skis', 'snowboard', 'sports ball',
               'kite', 'baseball bat', 'baseball glove', 'skateboard',
               'surfboard', 'tennis racket', 'bottle', 'wine glass', 'cup',
               'fork', 'knife', 'spoon', 'bowl', 'banana', 'apple',
               'sandwich', 'orange', 'broccoli', 'carrot', 'hot dog', 'pizza',
               'donut', 'cake', 'chair', 'couch', 'potted plant', 'bed',
               'dining table', 'toilet', 'tv', 'laptop', 'mouse', 'remote',
               'keyboard', 'cell phone', 'microwave', 'oven', 'toaster',
               'sink', 'refrigerator', 'book', 'clock', 'vase', 'scissors',
               'teddy bear', 'hair drier', 'toothbrush']
len(class_names)
# 81
```

## 6. **选择性着色（色彩飞溅效果）**：选择性着色的关键在于 **color_splash()** 函数。该函数接受一个**图像**和一个分割**掩码**（由 **Mask R-CNN** 模型生成）作为输入，并仅对检测到的对象选择性地应用颜色，而图像的其余部分保持灰度。让我们逐步了解该函数的工作原理：

- a. **灰度转换**：首先使用 **skimage.color.rgb2gray()** 函数将图像转换为灰度。但是，它不是转换为单通道，而是使用 **skimage.color.gray2rgb()** 函数转换为 3 通道灰度图像，确保其保持与原始 RGB 图像相同的形状。
- b. **掩码创建**：使用 Mask R-CNN 返回的掩码来确定检测到的对象的位置。沿实例维度（**axis=-1**）对 **mask** 求和，将所有检测到的对象掩码合并为单层。此掩码是二进制的，其中对应于任何检测到的对象的像素值为 **True**，背景值为 **False**。
- c. **使用 Mask R-CNN 进行对象检测**：当图像传递给模型时，它会执行检测并在结果字典中返回以下信息：
    - i. **ROIs**：检测到的对象的边界框。
    - ii. **masks**：指示每个检测到的对象位置的布尔掩码。
    - iii. **class_ids**：与检测到的对象对应的类别 ID。
    - iv. **scores**：检测到的对象的置信度分数。
- d. **选择性着色**：然后，该函数选择性地保留掩码为 **True** 的区域（即检测到对象的位置）的原始颜色值，并在掩码为 **False** 的区域（即背景）应用灰度版本：

```python
def color_splash(image, mask):
    gray = skimage.color.gray2rgb(skimage.color.rgb2gray(image)) * 255
    mask = (np.sum(mask, -1, keepdims=True) >= 1)
    return np.where(mask, image, gray).astype(np.uint8) \
           if mask.shape[0] > 0 else gray
```

## 7. **色彩飞溅的可视化**：函数 **show_image()** 显示获得的输出图像（带有色彩飞溅效果）。它并排绘制以下三张图像：

- a. **原始图像**：全彩的输入图像。
- b. **掩码**：突出显示检测到的对象的二进制掩码。
- c. **飞溅**：选择性着色的结果，其中检测到的对象保持彩色，而其余部分为灰度。

该函数允许基于特定对象类别进行**选择性对象着色**。例如，如果你想仅突出显示 **bus**，它会检查哪些检测到的对象与 **标签 'bus'** 匹配，并将其他对象的 **mask** 清零，如 *图 8.12* 所示。

```python
def show_image(image, mask_rcnn_res, class_names, label='all'):

    if label != 'all':
        class_names = np.array(class_names)
        idx = np.where(class_names[mask_rcnn_res['class_ids']] != \
                       label)
        mask_rcnn_res['masks'][...,idx] = 0

    mask = np.zeros(image.shape[:2])
    for i in range(mask_rcnn_res['masks'].shape[2]):
        mask += mask_rcnn_res['masks'][...,i]
    splash = color_splash(image, mask_rcnn_res['masks'])

    plt.figure(figsize=(20,10))
    plt.gray()

    plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
    plt.subplot(131), plt.imshow(image), plt.axis('off')
```

plt.title('原始图像', size=20)
plt.subplot(132), plt.imshow(mask), plt.axis('off')
plt.title('掩膜 R-CNN 检测到的对象{}'.format(
    ' if label == 'all' else ' (' + label + ' ) '), size=20)
plt.subplot(133), plt.imshow(splash), plt.axis('off')
plt.title('检测到的对象的选择性着色', size=20)
plt.show()

这确保了只有指定的对象类别（例如，公交车）会保留颜色，而所有其他对象和背景将以灰度显示。

8.  **在示例图像上执行**：最后，代码加载一个样本图像并运行 **Mask R-CNN** 模型来检测对象（使用 **model.detect()**）。检测到的对象通过选择性颜色泼溅效果进行可视化，特别关注在 **show_image()** 调用中定义的 'bus' 类，如下方代码片段所示。下一张图（*图 8.12*）显示了带有颜色泼溅的输出图像，以及使用 Mask R-CNN 模型获得的输入图像和掩膜。

```
image = skimage.io.imread('images/bus.jpg')
results = model.detect([image], verbose=1)
show_image(image, results[0], class_names, 'bus')
# Processing 1 image
# image            shape: (340, 510, 3)       min:    0.00000
# max:  255.00000 uint8
# molded_images    shape: (1, 1024, 1024, 3)  min: -123.70000
# max:  150.10000 float64
# image_metas      shape: (1, 93)             min:    0.00000
# max: 1024.00000 float64
# anchors          shape: (1, 261888, 4)      min:   -0.35390
# max:    1.29134 float32
```

如果你运行前面的代码片段，你应该会得到类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_482_0.png)

## 使用 DeepFace 进行人脸验证

人脸验证涉及通过比较面部特征来确定两张图像是否属于同一个人。**人脸验证**和**人脸识别**是面部分析中密切相关但不同的任务。人脸验证和人脸识别的区别如下：

-   **人脸验证**确定两张图像是否属于同一个人，产生二元输出（匹配或不匹配）。它使用相似性度量（如余弦距离或欧几里得距离）比较两个输入，更简单，常用于智能手机解锁或在线身份验证等应用。
-   相比之下，**人脸识别**从已知的身份集合中识别图像中的人，需要嵌入向量数据库并解决分类问题。它输出身份（或“未知”），用于安全监控、照片库中的标记以及在公共场所识别个人等任务。
-   虽然验证涉及**成对**比较，但识别涉及**一对多**匹配，使其更复杂。
-   两项任务通常都依赖于在大规模人脸数据集（如 **VGGFace2** 或 **MS-Celeb-1M**）上训练的基于深度学习的特征提取器。

在本节中，我们将学习如何使用 **DeepFace** 框架进行人脸验证，探索其底层的数学基础，并演示使用预训练的 **VGGFace2** 模型的实现，包括详细步骤和 Python 代码。

## 人脸嵌入向量

**DeepFace** 使用深度卷积神经网络提取人脸嵌入向量，这些是表示面部特征的高维向量。这些嵌入向量编码了判别性特征，例如面部关键点的形状、纹理和其他独特特征。

从数学上讲，输入图像 $x$ 的嵌入向量 $f(x)$ 生成为：$f(x) = CNN(x; \theta)$，其中 $\theta$ 是网络的学习权重。

## 相似性度量

两个嵌入向量 $f(x_1)$ 和 $f(x_2)$ 使用距离度量进行比较：

-   **余弦距离：** $d_{cosine} = 1 - \frac{f(x_1) \cdot f(x_2)}{\|f(x_1)\| \|f(x_2)\|}$
-   **欧几里得距离：** $d_{euclidean} = \| f(x_1) - f(x_2) \|$

较低的距离表示较高的相似性。

现在让我们用 Python 实现人脸验证。该实现包括加载预训练的 **VGGFace2** 模型、检测图像中的人脸、提取嵌入向量，并使用相似性度量验证匹配。

让我们逐步浏览以下 Python 代码，详细解释其工作原理：

1.  **导入所需库：** 首先使用以下代码片段导入所需的库、模块和函数：
    a. 库 **opencv_python (cv2)** 用于读取图像和使用 **Haar 级联**检测人脸。
    b. **Keras/TensorFlow** 用于处理深度学习模型（本例中为 **VGGFace2**）。

```
import numpy as np
import matplotlib.pyplot as plt
import cv2
import time
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.layers import Convolution2D, LocallyConnected2D, \
    MaxPooling2D, Flatten, Dense, Dropout
from tensorflow.keras.preprocessing.image import load_img, save_img, \
    img_to_array
from tensorflow.keras.preprocessing import image
import os
```

2.  **确认 GPU 可用性：** 以下代码片段确保 **GPU** 可用于模型推理，以免推理速度过慢：

```
import tensorflow as tf
tf.config.list_physical_devices('GPU')
```

```
# [PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
```

3.  **使用 tf.keras 顺序 API 定义模型架构：**

```
model = Sequential()
model.add(Convolution2D(32, (11, 11), activation='relu', \
                      name='C1', input_shape=(152, 152, 3)))
model.add(MaxPooling2D(pool_size=3, strides=2, padding='same', \
                      name='M2'))
model.add(Convolution2D(16, (9, 9), activation='relu', name='C3'))
model.add(LocallyConnected2D(16, (9, 9), activation='relu', name='L4'))
model.add(LocallyConnected2D(16, (7, 7), strides=2, activation='relu',\
                            name='L5'))
model.add(LocallyConnected2D(16, (5, 5), activation='relu', name='L6'))
model.add(Flatten(name='F0'))
model.add(Dense(4096, activation='relu', name='F7'))
model.add(Dropout(rate=0.5, name='D0'))
model.add(Dense(8631, activation='softmax', name='F8'))
```

4.  **输入和输出：**
    a. **输入层：** model.layers[0].input 定义了神经网络的输入。
    b. **输出层：** model.layers[-3].output 获取倒数第三层的输出，该输出代表人脸嵌入向量（人脸的紧凑数值表示）。

5.  **模型摘要：** 显示加载模型的架构。

```
deepface_model = Model(inputs=model.layers[0].input, \
                      outputs=model.layers[-3].output)
deepface_model.summary()
# Model: "model"
#
# Layer (type)                Output Shape              Param #
# ==================================================================
# C1_input (InputLayer)       [(None, 152, 152, 3)]     0
# C1 (Conv2D)                 (None, 142, 142, 32)      11648
# M2 (MaxPooling2D)           (None, 71, 71, 32)        0
# C3 (Conv2D)                 (None, 63, 63, 16)        41488
# L4 (LocallyConnected2D)     (None, 55, 55, 16)        62774800
# L5 (LocallyConnected2D)     (None, 25, 25, 16)        7850000
# L6 (LocallyConnected2D)     (None, 21, 21, 16)        2829456
# F0 (Flatten)                (None, 7056)              0
# F7 (Dense)                  (None, 4096)              28905472
# ==================================================================
# Total params: 102,412,864
# Trainable params: 102,412,864
# Non-trainable params: 0
#
```

6.  **加载 VGGFace2_DeepFace 模型的预训练权重，使用以下代码行：**

```
model.load_weights("models/VGGFace2_DeepFace_weights_val-0.9034.h5")
```

7.  **用于人脸检测的 Haar 级联分类器：** 在我们可以将一张人脸与另一张进行验证之前，我们需要先检测人脸。这里使用 OpenCV 预训练的 Haar 级联 XML 文件来检测图像中的人脸。使用以下代码片段检查它是否位于其库目录中。如果 Haar 级联文件缺失，代码将引发错误。

```
opencv_home = cv2.__file__
folders = opencv_home.split(os.path.sep)[0:-1]
path = folders[0]
for folder in folders[1:]:
    path = path + "/" + folder
```

detector_path = path+"/data/haarcascade_frontalface_default.xml"

if os.path.isfile(detector_path) != True:
    raise ValueError("Confirm that opencv is installed on your environment! Expected path ", detector_path," violated.")
else:
    detector = cv2.CascadeClassifier(detector_path)
    print("haarcascade is okay")
# haarcascade is okay

8.  下一个代码片段定义了一个函数 **detect_face()**，该函数将在**验证**之前执行人脸**检测**。以下是该函数的逐步工作原理：

-   a. **读取图像**：使用 **cv2.imread()** 加载输入图像。
-   b. **人脸检测**：使用 **Haar Cascade** 分类器（**detector.detectMultiScale()**）检测图像中的人脸：
    -   i. **1.2** 是缩放因子（在每个缩放步骤中将图像缩小 20%）。
    -   ii. **5** 是一个区域被视为人脸所需检测到的最小相邻矩形数量。
-   c. **裁剪检测到的人脸**：提取第一个检测到的人脸的边界框坐标 (x, y, w, h)。计算一个边距（当前设置为 0）并用于调整裁剪，确保其保持在图像边界内。
-   d. **调整人脸大小**：将裁剪后的人脸重新缩放至目标尺寸 152×152 像素。
-   e. **转换为数组**：使用 **tensorflow.keras.preprocessing** 模块中的 **image.img_to_array()** 将调整大小后的人脸转换为数值数组。
-   f. **归一化像素**：将像素值除以 255，将其缩放到 0 到 1 之间。
-   g. **返回预处理后的人脸**：生成的数组已准备好作为输入传递给人脸验证神经网络。

```
def detect_face(img_path, target_size=(152, 152)):

    img = cv2.imread(img_path)
    faces = detector.detectMultiScale(img, 1.2, 5)

    if len(faces) > 0:
        x,y,w,h = faces[0]
        margin = 0
        x_margin = w * margin / 100
        y_margin = h * margin / 100

        if y-y_margin > 0 and y+h+y_margin < img.shape[1] and \
           x-x_margin > 0 and x+w+x_margin < img.shape[0]:
            detected_face = img[int(y-y_margin):int(y+h+y_margin), \
                               int(x-x_margin):int(x+w+x_margin)]
        else:
            detected_face = img[int(y):int(y+h), int(x):int(x+w)]

        detected_face = cv2.resize(detected_face, target_size)

        img_pixels = image.img_to_array(detected_face)
        img_pixels = np.expand_dims(img_pixels, axis = 0)

        img_pixels /= 255  # normalize in [0, 1]

        return img_pixels
    else:
        raise ValueError("Face could not be detected in ", img_path, \
                ". Please confirm that the picture is a face photo.")
```

## 8. 计算相似度/距离度量：

-   a. **余弦距离**使用函数 **find_cosine_distance()** 计算，即 **1 - 余弦相似度**。它比较嵌入空间中两个向量之间的角度，值越接近 0 表示相似度越高。
-   b. **欧几里得距离**使用函数 **find_euclidean_distance()** 计算，衡量嵌入空间中两点之间的直线距离，同样，距离越低表示相似度越高。

```
def find_cosine_distance(source_representation, test_representation):
    a = np.matmul(np.transpose(source_representation), \
                  test_representation)
    b = np.sum(np.multiply(source_representation, \
                          source_representation))
    c = np.sum(np.multiply(test_representation, test_representation))
    return 1 - (a / (np.sqrt(b) * np.sqrt(c)))

def find_euclidean_distance(source_representation,test_representation):
    euclidean_distance = source_representation - test_representation
    euclidean_distance = np.sum(np.multiply(euclidean_distance, \
                                          euclidean_distance))
    euclidean_distance = np.sqrt(euclidean_distance)
    return euclidean_distance

def l2_normalize(x):
    return x / np.sqrt(np.sum(np.multiply(x, x)))
```

9.  使用如下定义的函数 **verify_face()** 验证人脸，该函数接受以下输入参数：

-   a. **dataset**：一个图像**对**列表及其**真实**标签（匹配为 **True**，不匹配为 **False**）。
-   b. **threshold**：一个余弦距离值；如果两张图像之间的距离低于此阈值，则认为它们匹配。

10. 以下是解释函数 **verify_face()** 工作原理的详细步骤：

-   a. **提取嵌入**：从输入图像对中**检测**人脸并计算两张图像的**嵌入**。
-   b. **计算距离**：计算嵌入之间的**欧几里得距离**（或者你也可以计算余弦距离，但匹配的**阈值**可能会不同）。
-   c. **匹配预测**：如果**余弦距离****低于****阈值**，则图像被分类为**匹配**。否则，它们被分类为**不匹配**。
-   d. **打印结果**：输出相似度分数和预测结果。

现在，参考以下代码片段：

```
def verify_face(dataset, threshold=0.5):

    for case in dataset:

        img1_path = case[0]
        img2_path = case[1]
        target = case[2]

        print(f"{img1_path} and {img2_path}")
        img1 = detect_face(img1_path)
        img2 = detect_face(img2_path)

        fig = plt.figure()
        fig.add_subplot(1,2,1)
        plt.imshow(img1[0][:, :, ::-1]), plt.axis("off")
        fig.add_subplot(1,2,2)
        plt.imshow(img2[0][:, :, ::-1]), plt.axis("off")
        plt.show(block=True)

        img1_embedding = deepface_model.predict(img1)[0] # 4096 dim
        img2_embedding = deepface_model.predict(img2)[0] # 4096 dim

        euclidean_l2_distance = find_euclidean_distance( \
                        l2_normalize(img1_embedding), \
                        l2_normalize(img2_embedding))

        print("Euclidean L2 distance: ", euclidean_l2_distance)
        print("Actual: ", target, end = '')

        verified = euclidean_l2_distance <= threshold
        # verified = cosine_distance < threshold # 0.16

        print(" - Predicted: ", verified)
        print("----------------------------------------")
```

## 11. 运行验证

-   a. **dataset**：包含图像文件路径对及其真实标签。
-   b. 调用函数 **verify_face()**，以 **dataset** 作为输入，评估每一对（如图所示，有五对人脸图像需要验证），并打印相似度分数及预测结果：

```
dataset = [
    # face image-pairs of same persons, expecting matches (True)
    ['images/fcr/mom/mom1.png', 'images/fcr/mom/mom2.png', True],
    ['images/fcr/dad/dad1.png', 'images/fcr/dad/dad2.png', True],
    # face-pairs of different persons, expecting mismatches (False)
    ['images/fcr/mom/mom1.png', 'images/fcr/dad/dad1.png', False],
    ['images/fcr/mom/mom1.png', 'images/fcr/me/me.png' , False],
    ['images/fcr/dad/dad1.png', 'images/fcr/me/me.png', False]
]

verify_face(dataset, 0.66)
# images/fcr/mom/mom1.png and images/fcr/mom/mom2.png
```

如果你运行前面的代码片段，你应该会得到以下结果。请注意，前两个人脸图像对将产生**匹配**（属于**同一个人的脸**），而后三对则产生**不匹配**（属于**不同人的脸**）。
参考下图，验证结果为匹配，验证器正确地判定该人脸图像对属于同一个人。然后提供输出。

![](img/17b0637b2571b87cf33e7a49631647a1_487_0.png)

**图 8.13：** *人脸验证中的匹配*

### 输出：

```
# 1/1 [==============================] - 79s 79s/step
# 1/1 [==============================] - 0s 149ms/step
# Euclidean L2 distance: 0.6139698
# Actual: True - Predicted: True
# -----------------------------------
# images/fcr/dad/dad1.png and images/fcr/dad/dad2.png
```

参考下图，再次产生匹配（真阳性）：

![](img/17b0637b2571b87cf33e7a49631647a1_488_0.png)

**图 8.14：** *人脸验证中的匹配*

### 输出：

```
# 1/1 [==============================] - 0s 174ms/step
# 1/1 [==============================] - 0s 176ms/step
# Euclidean L2 distance: 0.6548197
# Actual: True - Predicted: True
# -----------------------------------
# images/fcr/mom/mom1.png and images/fcr/dad/dad1.png
```

参考下图，产生不匹配（真阴性）：

![](img/17b0637b2571b87cf33e7a49631647a1_488_1.png)

**图 8.15：** *人脸验证中的不匹配*

### 输出：

```
# 1/1 [==============================] - 0s 176ms/step
# 1/1 [==============================] - 0s 158ms/step
# Euclidean L2 distance: 0.7342232
# Actual: False - Predicted: False
# -----------------------------------
# images/fcr/mom/mom1.png and images/fcr/me/me.png
```

参考下图，再次产生不匹配：

![](img/17b0637b2571b87cf33e7a49631647a1_488_2.png)

**图 8.16：** *人脸验证中的不匹配*

# 1/1 [==============================] - 0s 166ms/step
# 1/1 [==============================] - 0s 459ms/step
# 欧氏L2距离：0.8190897
# 实际：False - 预测：False
# -----------------------------------
# images/fcr/dad/dad1.png 和 images/fcr/me/me.png

参考下图，结果再次出现不匹配：

![](img/17b0637b2571b87cf33e7a49631647a1_489_0.png)

图8.17：人脸验证中的不匹配

```
# 1/1 [==============================] - 0s 168ms/step
# 1/1 [==============================] - 0s 164ms/step
# 欧氏L2距离：0.8458919
# 实际：False - 预测：False
# -----------------------------------
```

从前面的输出可以看出，属于同一个人的人脸对被验证为**True**，而不同的人被验证为**False**。
总而言之，前面的代码使用预训练的**VGGFace2**模型构建了一个人脸验证流程。关键步骤包括：

1. 人脸**检测**（OpenCV Haar级联）。
2. 人脸**预处理**（调整大小、归一化）。
3. **嵌入**提取。
4. 使用**余弦**距离和**欧氏**距离进行相似度计算。

它展示了如何基于学习到的嵌入来验证人脸，并解释相似度度量。

## 使用Python进行条形码和二维码检测

**条形码**和**快速响应**（QR）码已成为各行各业快速、高效、可靠地存储和检索数据不可或缺的工具，涵盖零售、物流、医疗保健、制造和广告等领域。这些代码只需使用相机或扫描仪扫描视觉图案，即可实现信息的快速无误输入。随着计算机视觉在自动化和数据处理中的日益普及，使用**pyzbar**和**qrcode**等库，通过Python检测和解码这些代码变得非常容易。
在本节中，我们将了解条形码和二维码的基础知识，解释可用于检测和解码它们的Python库，并通过实际示例演示如何在图像和实时视频流中检测和处理这些代码。

## 理解条形码和二维码

条形码和二维码都是数据编码方法的类型，用于以可扫描和机器读取的视觉格式存储信息。以下是关于它们的一些细节。

### 条形码：

- **定义**：条形码是一种以机器可读格式对数据进行视觉编码的系统。传统条形码是线性的或一维的（1D），这意味着它们使用不同的线宽和间距沿单个轴存储信息。这限制了它们可以表示的数据量。常见的条形码类型包括：
    - **通用产品代码（UPC）**：广泛用于零售业的产品识别。
    - **欧洲商品编号（EAN）**：UPC的国际通用变体。
    - **Code 128**：用于运输和跟踪的高密度条形码。
- **用例**：通常用于零售业的库存跟踪、销售点定价等。通常，条形码编码产品编号、序列号或其他识别信息。
- **容量**：数据容量有限，通常编码数字或少量字符。

### 二维码：

- **定义**：二维码是一种**二维（2D）**条形码，可以在垂直和水平方向上存储数据，它能容纳的数据量远超传统条形码。它能容纳的数据量远超传统条形码，并支持更广泛的内容类型，例如URL、联系人详情（vCards）、文本，甚至是图像或文档等二进制数据。
- **用例**：用于广泛的应用，包括营销、产品标签、票务和个人识别。二维码可以编码URL、联系信息、文本等等。
- **容量**：与条形码相比，数据容量高得多。一个二维码可以存储高达几千字节的数据。

主要区别在于：

- **维度**：条形码是1D的，而二维码是2D的。
- **数据容量**：二维码可以存储比条形码更多的数据。
- **数据类型**：二维码可以编码各种类型的数据，而条形码则更受限制。
- **纠错**：二维码具有纠错能力，即使部分损坏或遮挡，仍然可以扫描。

下表总结了**条形码**和**二维码**的异同：

| 方面 | 条形码（1D） | 二维码（2D） |
| :--- | :--- | :--- |
| **结构** | 线性（仅水平） | 矩阵（水平+垂直） |
| **数据容量** | 低（通常为数字或有限字符） | 高（可存储数千个字符） |
| **编码数据类型** | 主要为数字或有限字母数字 | 文本、数字、URL、vCards、二进制数据 |
| **读取方向** | 单方向（水平） | 双方向（水平和垂直） |
| **纠错** | 无或非常有限 | 内置纠错（可恢复） |
| **扫描速度** | 快 | 快 |
| **用例** | 零售、库存、物流 | 移动支付、营销、票务、个人ID |
| **扫描便捷性** | 需要正确方向 | 可从任何角度扫描 |
| **视觉尺寸** | 外观较小，但数据多时更长 | 数据量大时更紧凑 |
| **在移动设备中的普及度** | 较少使用 | 在智能手机中广泛采用 |
| **需要互联网？** | 否 | 否（但通常链接到在线资源） |
| **机器可读？** | 是 | 是 |

表8.3：条形码和二维码的异同

## 使用Python库进行编码、检测、解码

Python提供了多个库来简化条形码和二维码的检测任务。这些库处理检测和解释代码所需的复杂图像处理和解码工作。最常用的Python库包括：

- **opencv-python**：一个用于图像处理和计算机视觉的综合库。
- **pyzbar**：**ZBar**库的封装，可以检测和解码条形码和二维码。
- **python-barcode**：一个可用于创建/生成**US**条形码的库。
- **qrcode**：一个流行的生成二维码的库。
- 首先使用**pip**安装上述库（如果尚未安装）。接下来，使用以下代码片段导入所有需要的库：

```
#! pip install python-Levenshtein
#! pip install python-barcode
#! pip install qrcode
#! conda install pyzbar
# 在64位Windows 64位Python上安装Microsoft Visual C++ 64位
# 链接：https://www.microsoft.com/en-us/download/details.aspx?id=40784
from PIL import ImageFont, ImageDraw, Image
from pyzbar import pyzbar
import cv2
import numpy as np
import barcode
import qrcode
from barcode.writer import ImageWriter
import matplotlib.pylab as plt
```

## 将条形码/二维码添加到图像

此代码片段演示了如何生成条形码和二维码，然后将它们添加到现有图像中，该图像是书籍*Image Processing Masterclass with Python*的封面。以下是代码的详细分解：

1. **生成条形码：**
    a. `barcode.get('ean13', str('123456789012'), writer=ImageWriter())` 使用**ImageWriter**为数字'123456789012'创建一个**EAN-13**条形码，以输出图像文件。
    b. **bar1.save('images/bar1')** 将生成的条形码图像保存到指定路径。

```
import barcode
bar1 = barcode.get('ean13', str(9789389898644), writer=ImageWriter())
bar1.save('images/bar1.png')
```

2. **生成二维码：** 创建一个**qrcode.QRCode**对象，并设置特定参数，如版本、纠错级别、方块大小和边框。**qr.add_data(u'...')** 向二维码添加数据。数据是Unicode字符串，表明该代码可以处理非ASCII字符。以下是该函数接受的参数列表：
    a. **version:**
        i. 范围从1到40，控制二维码大小（例如，版本1是21×21矩阵，版本2是25×25，版本3是29×29，依此类推）。
        ii. 当设置为**None**时，大小会根据数据量使用**fit=True**参数自动调整。
    b. **fill_color 和 back_color:**
        i. 这些参数更改二维码及其背景的颜色。
        ii. 使用默认图像工厂时，接受**RGB**颜色元组。
    c. **error_correction levels:** 这定义了应用于二维码的纠错量，使其即使部分损坏也能被扫描。可用级别有：
        i. **ERROR_CORRECT_L:** 纠正高达7%的错误。
        ii. **ERROR_CORRECT_M (默认):** 纠正高达15%的错误。
        iii. **ERROR_CORRECT_Q:** 纠正高达25%的错误。
        iv. **ERROR_CORRECT_H:** 纠正高达30%的错误。
    d. **box_size:** 指定二维码中每个单独方块（正方形）的大小，以像素为单位。
    e. **border:** 定义二维码周围边框的厚度，以方块为单位。默认值为4，这是二维码规范允许的最小值。
    f. **qr.make(fit=True):** 此方法配置二维码的大小以自动适应正在编码的数据。
    g. **qr1 = qr.make_image(fill_color="black", back_color="white")** 使用指定颜色从二维码生成图像。
    h. **qr1.save('images/qr1.png')** 将生成的二维码图像保存到指定路径。

```
qr = qrcode.QRCode(
    version=1,
    error_correction=qrcode.constants.ERROR_CORRECT_L,
    box_size=10,
    border=4,
)
qr.add_data(u'\u09b9\u09be: Image Processing MasterClass (BPB)\n\u09b8\u09be\u09a7\u09be\u09b0\u09a8 \u099f\u09bf')
```

## 检测条形码或二维码

以下代码片段演示了如何使用 **opencv-python (cv2)**、**pyzbar** 和 **PIL** 等 Python 库来检测和标注图像中的条形码和二维码。以下是代码工作原理的逐步说明：

1.  **加载输入图像：** **im_bar = cv2.imread('images/book_cover_barcode.png')** 将图像文件加载到内存中。
2.  **转换图像颜色空间：** **cv2_im_rgb = cv2.cvtColor(im_bar, cv2.COLOR_BGR2RGB)** 将图像从 BGR（蓝、绿、红——OpenCV 的默认颜色空间）转换为 RGB 颜色空间。
3.  **将 OpenCV 图像转换为 PIL 图像：** **pil_im = Image.fromarray(cv2_im_rgb)** 将 RGB 图像（一个 NumPy 数组）转换为 PIL 图像对象，从而允许进行更复杂的图像操作和绘图。
4.  **检测条形码：** **barcodes = pyzbar.decode(im_bar)** 使用 **pyzbar** 库检测并解码原始图像中的任何条形码（请注意，它使用的是原始的 BGR 图像）。
5.  **处理每个检测到的条形码：** 代码遍历每个检测到的条形码，并为每个条形码执行以下操作：
    a. 提取条形码的边界框（**barcode.rect**）并解码其数据（**barcode.data.decode("utf-8")**）和类型（**barcode.type**）。
    b. 构造一个包含条形码数据和类型的文本字符串。
    c. 使用 **ImageDraw.Draw(pil_im)** 和 **ImageFont.truetype**（用于自定义字体样式）将边界框、多边形（如果条形码不是完美的矩形）和文本标注绘制到 **PIL** 图像上。
6.  **将 PIL 图像转换回 OpenCV 图像：** `im_out = cv2.cvtColor(np.array(pil_im), cv2.COLOR_RGB2BGR)` 将修改后的 PIL 图像（RGB 格式）转换回 NumPy 数组，然后转换为 BGR 颜色空间以兼容 OpenCV。
7.  **保存标注后的图像：** `cv2.imwrite('images/book_cover_barcode_detected.png', im_out)` 将标注后的图像保存到文件。在此过程中，代码还会将检测到的条形码数量以及每个条形码的信息（类型和数据）打印到终端。此脚本对于需要直接从图像中扫描和处理条形码的应用程序非常有用，例如库存管理、零售结账系统和文档跟踪。

```python
im_bar = cv2.imread('images/book_cover_barcode.png')
cv2_im_rgb = cv2.cvtColor(im_bar, cv2.COLOR_BGR2RGB)
pil_im = Image.fromarray(cv2_im_rgb)
barcodes = pyzbar.decode(im_bar)
print('Number of barcodes found: {}\n'.format(len(barcodes)))
# loop over the detected barcodes
i = 1
for barcode in barcodes:
    (x, y, w, h) = barcode.rect

    barcodeData = barcode.data.decode("utf-8")
    barcodeType = barcode.type

    text = u"{} ({})".format(barcodeData, barcodeType)

    draw = ImageDraw.Draw(pil_im)
    font = ImageFont.truetype("images/kalpurush.ttf", size=50,
                              layout_engine=ImageFont.Layout.RAQM)

    draw.line(barcode.polygon, width=15)
    draw.polygon(barcode.polygon, outline='#0000ff')
    draw.rectangle(((x, y), (x + w, y + h)), outline='#ff0000', width=10)
    draw.text((x - 200, y + h + 1), text, font=font, fill=(0,255,0,255),
              stroke_width=2)

    print("{}. Found barcode\n\ntype: {} \ndata:\n{}\n"
          .format(i, barcodeType, barcodeData))

    i += 1

im_out = cv2.cvtColor(np.array(pil_im), cv2.COLOR_RGB2BGR)
cv2.imwrite('images/book_cover_barcode_detected.png', im_out)
# Number of barcodes found: 2
# 1. Found barcode
# type: QRCODE
# data:
# বই: Image Processing MasterClass (BPB)
# সম্পাদন ত
# 2. Found barcode
# type: EAN13
# data:
# 9789389898644
# True
```

```python
plt.figure(figsize=(20,10))
plt.subplot(131), plt.imshow(im_orig), plt.title('original', size=20)
plt.axis('off')
plt.subplot(132), plt.imshow(cv2.cvtColor(im_bar, cv2.COLOR_BGR2RGB))
plt.title('with barcode / qrcode added', size=20), plt.axis('off')
plt.subplot(133), plt.imshow(cv2.cvtColor(im_out, cv2.COLOR_BGR2RGB))
plt.title('barcode / qrcode detected', size=20), plt.axis('off')
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_495_0.png)

## 结论

本章涵盖了使用最先进的深度学习模型进行目标检测和识别的各种方法。首先介绍了使用预训练的 **MobileNet-SSD** 模型（配合 **opencv-python**）进行推理，该模型轻量级且非常适合移动应用。接着探讨了使用 **YOLOv3** 进行目标检测，利用 **gluoncv** 和 **mxnet** 库展示了 YOLO 在实时检测多个目标方面的效率。此外，还通过 **ultralytics** API 介绍了最新的 **YOLOv8** 模型，强调了其用于快速目标检测的简化方法。

本章还深入探讨了自定义目标检测，展示了如何使用 **YOLOv4** 进行迁移学习，以便为特定的检测任务微调模型。随后探讨了用于实例分割的 **Mask R-CNN**，解释了如何将其用于对检测到的目标应用选择性颜色效果。最后，本章概述了条形码和二维码检测，概述了如何使用 **pyzbar** 等库来检测和解码图像中的这些代码，强调了实际的现实世界应用。

## 关键术语

目标检测，YOLOv3/v4/v8，MobileNet，Mask R-CNN

## 问题

1.  **使用** keras_vggface **进行人脸识别：** 使用 Keras VGGFace 模型构建一个简单的名人人脸识别系统。你需要加载一个预训练的 VGGFace 模型，处理一张名人的输入图像，并使用函数 decode_predictions() 来识别人脸。

**提示：** 以下是关键步骤：

-   a. 安装并导入所需的库，例如 keras_vggface、keras_applications 等。
-   b. 使用 VGGFace(model='vgg16', include_top=True) 加载 VGGFace 模型。
-   c. 预处理输入的人脸图像，将其调整为 224×224，转换为 numpy 数组，扩展维度，并使用 keras_vggface.utils.preprocess_input() 方法进行预处理。
-   d. 通过模型传递图像来预测人脸身份，并使用 decode_predictions() 获取预测的前几个身份。
-   e. 显示图像和预测的名称，例如，打印前 5 个预测结果及其置信度分数。

例如，以 SRK 的人脸图像作为输入，首先裁剪图像并预测名人的名字，得到如下所示的输出：

![](img/17b0637b2571b87cf33e7a49631647a1_496_0.png)

2.  探索以下在线标注工具：

-   a. **labelImg** (https://github.com/HumanSignal/labelImg)
-   b. **VIA** (https://www.robots.ox.ac.uk/~vgg/software/via/)
-   c. **labelme** (http://labelme.csail.mit.edu/Release3.0/)
-   d. **imagetagger** (https://github.com/bit-bots/imagetagger)

学习如何使用它们手动标注图像，并提取与你想要使用 **YOLOv4 Darknet** 模型检测的自定义对象相对应的边界框，然后准备训练数据集（确保标注文本格式与模型接受的格式相同）。此外，使用 roboflow (https://app.roboflow.com/) 自动/半自动地标注自定义图像（例如，尝试浣熊），如下图所示：

## 3. 针对以下浣熊图像及给定的、对应于物体边界框的标注文本（适用于 **YOLOv4 Darknet** 模型），编写代码绘制边界框。对于给定的输入图像，你应该得到如图所示并排显示的标注输出图像。

## 4. **交并比 (IoU)：** IoU 是一种广泛用于评估目标检测模型性能的指标。它衡量模型预测的边界框与真实（ground-truth）边界框的匹配程度。IoU 的计算方式是预测边界框与真实边界框的交集面积与两个框覆盖的总面积之比。计算 IoU 的公式如下：

$$IoU = \frac{重叠区域面积}{并集面积}$$

其中，

- **重叠区域面积：** 预测边界框与真实边界框相交的区域。
- **并集面积：** 两个边界框覆盖的总面积。

在目标检测中，IoU 有助于确定检测到的物体是否正确。

- **高 IoU（接近 1）：** 预测结果与真实值非常接近。
- **低 IoU（接近 0）：** 预测结果与真实值相差甚远。
- **阈值设定**：通常，会使用一个 IoU 阈值（例如 0.5）来确定检测结果是被分类为**真正例 (TP)** 还是**假正例 (FP)**。当预测边界框与真实框的 IoU 高于阈值时，被视为真正例；如果低于阈值，则为假正例。
- **IoU** 用于计算精确率、召回率和**平均精度均值 (mAP)** 等评估指标，这些指标常用于衡量模型的性能。

在本练习中，你将完成以下函数 `compute_iou()` 的实现，该函数接受两个边界框作为参数，并返回计算出的这两个边界框的 IoU：

```python
def compute_iou(box1, box2):
    """
    Computes Intersection over Union (IoU) between box1 & box2.
    Arguments:
    box1, box2 -- List or tuple containing coordinates of the
                  bounding boxes in the format: (x_min, y_min, x_max, y_max)
    Returns:
    iou -- Intersection over Union (IoU) value
    """
    iou = None

    ### ***Your Code Here*** ###

    return iou

# Example usage
box1 = [50, 50, 150, 150]  # Ground truth bounding box
box2 = [100, 100, 200, 200]  # Predicted bounding box

# test your implementation
iou_value = compute_iou(box1, box2)
# print(f"IoU: {iou_value}") # uncomment to print
# IoU: 0.14285714285714285  # you should obtain this IoU value
```

## 5. **使用 YOLOv5 和 Tesseract OCR 进行车牌检测**：使用预训练（微调）的 **YOLOv5** 模型和 **Tesseract OCR**（一个开源的光学字符识别引擎，通过基于神经网络的识别流程检测字符形状，从而从图像中提取文本）实现一个完整的车牌检测与识别流程。以下是你的实现步骤指南：

- **下载数据集**：使用来自 **Kaggle** 的车牌检测数据集：[https://www.kaggle.com/datasets/andrewmvd/car-plate-detection](https://www.kaggle.com/datasets/andrewmvd/car-plate-detection)（标注格式为 **PASCAL VOC**）
- **设置 YOLOv5**：
    - 克隆 YOLOv5：`!git clone https://github.com/ultralytics/yolov5`
    - 安装依赖：`!pip install -r yolov5/requirements.txt`
- **准备数据集**：
    - 将 XML 标注转换为 **YOLO** 格式（.txt 文件）。
    - 划分为训练集和验证集。
    - 创建一个 `data.yaml` 文件，包含 1 个类别：['licence']。
- **使用迁移学习训练 YOLOv5：**
    - 从以下链接下载预训练的检查点（例如 `yolov5m6.pt`）：[https://github.com/ultralytics/yolov5/releases](https://github.com/ultralytics/yolov5/releases)
    - 在你的数据集上进行微调：`!python train.py --img 1280 --batch 4 --epochs 20 --data bgr.yaml --weights yolov5m6.pt`
- **检测车牌：** 使用你的微调模型对测试图像运行推理：`!python detect.py --source /path/to/image --weights best.pt`
- **使用 Tesseract 应用 OCR**
    - 安装 OCR 工具：`!sudo apt install tesseract-ocr`，`!pip install pytesseract`
    - 裁剪检测到的车牌区域并提取文本：使用函数 `pytesseract.image_to_string()`
- 显示最终图像，展示检测到的车牌和识别出的文本。你应该得到如下图所示的结果：

*图 8.22：使用 YOLO-V5 + tesseract 进行车牌检测并提取数字和字母*

## 6. **使用 PyTorch 中的 Faster R-CNN 进行目标检测：** 演示使用 PyTorch 中 `torchvision.models.detection` 模块的预训练 **Faster R-CNN** 模型在图像中进行目标检测。你的解决方案应加载图像，执行推理，并使用适当的阈值设定和颜色编码，用边界框和类别标签可视化检测到的目标。对于左侧的输入图像，你应该使用预训练的 Faster R-CNN 模型得出右侧的检测目标，如下图所示：

*图 8.23：使用 PyTorch 中预训练的 faster R-CNN 进行目标检测*

## 参考文献

1. https://app.roboflow.com/sandipan/racoon-detection-with-yolov4/
2. https://developer.nvidia.com/cuda-downloads
3. https://sandipanweb.wordpress.com/2022/01/17/custom-object-detection-with-transfer-learning-with-pre-trained-yolo-v4-model/
4. https://ieeexplore.ieee.org/document/7485869
5. https://arxiv.org/pdf/2004.10934
6. https://arxiv.org/pdf/1512.02325
7. https://www.youtube.com/watch?v=CgLp7cW5QJU
8. https://www.youtube.com/watch?v=Wq_vAWQ0Y_w
9. https://www.youtube.com/watch?v=xr_wpaGxlTk
10. https://www.youtube.com/watch?v=w5nHj1e5nfI
11. https://www.youtube.com/watch?v=2xNXWy7ubKs

# 第 9 章
## 图像处理与计算机视觉在医学成像中的应用

### 引言

*医学成像*是指用于创建人体内部视觉表示以进行临床分析和医疗干预的技术与流程。成像技术的快速发展极大地改变了医学诊断领域，使得更早的检测、更精确的分析、增强的环境监测以及改善的患者预后成为可能。本章探讨图像处理和计算机视觉技术在医学成像中的多样化应用，展示这些工具如何协助解读复杂的医学数据并自动化关键的临床任务。

本章涵盖医学图像处理的关键任务，包括使用 **pydicom**、**nibabel** 和 **itk** 等库加载和可视化 **DICOM** 和 **NIfTI** 等专业格式，以及通过 **matplotlib**、**vedo** 和 **visvis** 等工具对 MRI 数据进行 3D 可视化，以更好地理解解剖结构。它还探讨了使用滤波器、形态学操作以及使用逆 Radon 变换进行 **CT** 重建的图像增强技术。介绍了先进的分割方法，例如用于脑部 **MRI** 的图割算法，以及像 **XceptionNet** 这样的深度学习模型，突出了图像处理在提高临床决策和诊断准确性方面的关键作用。

### 结构

在本章中，我们将涵盖医学图像处理的以下主题：

- 医学图像处理：
    - 使用 pydicom、nifti、itk 库加载和显示不同格式和模态的医学图像
    - 使用 matplotlib、vtk、vedo 和 visvis 对头部 MRI 图像进行 3D 可视化
    - 使用 medpy 和 itk 应用滤波器
    - 使用 itk 库进行形态学滤波
    - 使用 scikit-image 通过逆 Radon 变换进行计算机断层扫描重建
    - 使用 medpy 的图割算法对脑部 MRI 图像进行分割
    - 使用 tensorflow 的 XceptionNet 对胸部 X 光片进行肺炎分类

### 目标

本章探讨医学成像中的图像处理技术，涵盖可视化、滤波、分割和机器学习应用，以增强医学诊断。它讨论了关键库如 **pydicom**、**medpy** 和深度学习模型如 **XceptionNet** 的使用，以改进分析和患者预后。通过连接基本概念和实际实现，本章提供了一个为通过创新的图像处理技术应对医学影像领域的挑战奠定了坚实的基础。本章结束时，你将掌握关键的图像处理技术和深度学习应用，用于分析和增强医学图像，以提高诊断准确性和结果。

## 医学图像处理

图像处理在医疗领域的应用彻底改变了医疗专业人员诊断、治疗和管理疾病的方式。随着技术的进步，图像处理技术已成为医学影像中不可或缺的工具，能够从人眼通常无法察觉的图像中提取有价值的信息。本节探讨图像处理在医疗领域的各种应用，重点介绍其对改善患者护理和治疗结果的影响。

医学图像处理在现代医疗保健中扮演着至关重要的角色，它能够实现复杂医疗数据的可视化、分析和解读。它涉及对医学图像的分析和操作，用于多种目的，包括诊断、治疗计划和研究。它涵盖了一系列技术，从基本的图像增强到复杂的特征提取和模式识别。其主要目标是提高图像中重要特征的可见性，从而促进更准确、更高效的诊断。图像处理在医疗领域的关键应用包括：用于增强异常检测的诊断成像、用于分析解剖结构的图像分割、用于手术规划的三维重建、用于提高诊断准确性的**计算机辅助诊断**（CAD），以及通过安全图像传输实现远程患者护理的远程医疗。

首先，让我们定义本节将频繁使用的几个术语：

- **像素与体素：**
    - 图像元素（像素）是指二维图像的最小单位，代表平面图像中的一个点，例如来自 MRI 或 CT 扫描的一个切片。
    - 体积元素（体素）是像素的三维等效物，代表三维空间中的一个值，例如体积扫描（如完整的三维 MRI 或 CT 扫描）中的一个立方体，包含深度信息。
    - 像素是二维的，而体素将这一概念扩展到了三维。

**成像模态**：不同的医学成像模态用于可视化人体的各个方面。每种模态专门用于捕获特定类型的组织或异常。常见的模态包括：

- X射线：利用电离辐射捕获骨骼等致密结构的二维图像。
- 计算机断层扫描（CT）：通过组合多个X射线图像生成详细的横断面三维图像，常用于诊断内部损伤和癌症。CT 切片就像观察身体的一个薄层，将切片堆叠在一起可以得到三维视图——非常适合骨骼、肺部和器官成像。
- 磁共振成像（MRI）：使用强磁场和射频波生成大脑、肌肉和韧带等软组织的详细三维图像。MRI 切片也是一个二维层，但它比 CT 显示更多的软组织细节，并且不使用辐射。
- 超声：使用高频声波产生实时图像，常用于胎儿成像和检查心脏等软组织。
- 正电子发射断层扫描（PET）：使用放射性示踪剂显示体内的代谢和功能过程，通常与 CT 结合用于癌症检测。

这些模态在分辨率、对比度以及最适合可视化的组织类型上各不相同，具体取决于临床需求。

本节涵盖了一系列处理各种格式和模态医学图像所必需的技术，例如**医学数字成像和通信（DICOM）**、**神经影像学信息技术计划（NIfTI）**和**分割与配准工具包（ITK）**。我们将从一些经典的图像处理技术开始，然后介绍最近先进的深度学习模型（使用 **tensorflow** 和 **pytorch**）在医学图像分析中的应用。关键主题包括加载和显示医学图像、头部 MRI 图像的三维可视化以及应用高级滤波器。形态学滤波和使用逆拉东变换的 CT 重建进一步提高了图像质量以用于诊断目的。探索了图割等分割技术，以从医学扫描中提取有意义的结构。此外，像 **XceptionNet** 这样的深度学习模型用于肺炎分类，展示了人工智能在放射图像分析中的强大能力。本章将为你提供必要的工具和技术，以应对医学领域广泛的图像处理任务，并提供 Python 中的实践实现。

## 使用 Python 库加载和显示不同格式和模态的医学图像

医学影像是现代诊断和治疗计划的基石，为人体解剖和病理学提供了关键见解。**MRI**、**CT**、**USG** 和 **PET** 等成像模态的进步彻底改变了放射学、肿瘤学、神经学等领域的临床实践。要有效地处理这些丰富的数据，必须拥有能够处理各种图像格式和模态的强大工具和库。

医学图像通常以专门的格式存储，这些格式不仅编码像素数据，还编码重要的元数据，如患者信息、图像采集参数和空间方向。在这些格式中，**DICOM**、**NIfTI** 和 **ITK** 在不同的成像领域被广泛使用。这些格式的复杂性，加上不同模态（例如 MRI、CT 或 PET）的特定要求，使得需要使用专门的库来读取、操作和可视化此类数据。

在本节中，让我们探讨如何使用 Python 库（如用于 DICOM 图像的 **pydicom**、用于 NIfTI 图像的 **nibabel** 和用于 ITK 兼容图像数据的 **SimpleITK**）高效地加载、处理和显示来自不同格式和模态的医学图像。这些库为处理医学图像数据提供了无缝接口，允许研究人员和临床医生提取、操作和可视化图像像素及相关的元数据：

- **pydicom** 是一个广泛使用的 Python 包，用于处理 **DICOM** 文件，这是存储医学影像信息的标准格式。它能够轻松提取像素数据、元数据以及仿射变换或切片位置等复杂属性。
- **nibabel** 专注于 **NIfTI** 和 **Analyze** 等格式，这些格式在神经影像学中常用于存储三维和四维数据集，使其成为处理脑部体积扫描、fMRI 数据和其他类似数据集的理想选择。
- **SimpleITK** 和更广泛的 **ITK** 生态系统支持各种医学图像格式，包括 **NIfTI** 和 **DICOM**，同时提供用于图像配准、分割和分析的额外工具。

在本节中，我们将涵盖以下基础技术：

- 加载不同格式的医学图像并访问图像元数据和像素数组。
- 可视化二维和三维医学图像以进行解读和手动审查。
- 处理跨 **DICOM**、**NIfTI** 和 **MetaImage** 格式的 **MRI**、**CT** 和 **PET** 等图像**模态**。

本节结束时，你将掌握如何处理跨各种格式和模态的医学影像数据的实用知识，利用 Python 丰富的库来简化医学图像分析的工作流程。

## DICOM 格式

DICOM 是存储、传输和管理医学图像及相关元数据的标准格式。它确保了医学成像设备、工作站和医疗系统之间的互操作性。每个 DICOM 文件都包含像素数据（来自 MRI、CT 和 X 射线等模态的图像）和元数据，例如患者详细信息、图像采集参数和空间方向。DICOM 文件使用结构化的标签系统存储元数据，支持丰富的诊断信息，并可集成到**图像存储与传输系统（PACS）**中。

DICOM 的主要特点包括：

- 跨设备和系统的互操作性。
- 存储患者、研究和成像详细信息的丰富元数据。
- 支持来自各种模态的二维、三维和四维图像。
- 与 PACS 集成，用于图像存储和检索。

然而，DICOM 文件可能很大且复杂，需要专门的工具进行处理、操作和确保隐私。尽管存在这些挑战，DICOM 仍然是现代医疗保健中的关键标准。

接下来的 Python 代码演示了如何加载和显示以 DICOM 格式存储的医学图像。该代码利用 **pydicom** 库读取 DICOM 文件，并使用 **matplotlib** 进行可视化。以下是该代码如何工作的详细分步说明：

## 安装所需库

**pydicom** 库用于在 Python 中读取和处理 DICOM 文件。使用 **pip** 安装该库，它提供了从 DICOM 文件中提取元数据和像素数据的功能。你也可以用它来操作和可视化图像。

## 导入必要模块

- **glob**：此模块允许你查找所有匹配指定模式的文件路径。此处用于在目录中搜索 DICOM 文件。
- **pydicom**：此模块用于读取 DICOM 文件，这些文件包含元数据（例如，患者信息、扫描参数）和图像像素数据。
- **matplotlib.pyplot**：用于可视化医学图像。**plt.imshow()** 将把 MRI 的每个切片显示为一张图像。

## 设置绘图环境

- **plt.figure(figsize=(10,20))**：此命令创建一个用于绘图的新图形，尺寸为 10 单位宽、20 单位高。较大的尺寸适合以网格布局显示多张图像。
- **plt.gray()**：此命令将颜色映射设置为灰度，适用于大多数医学图像，如通常以灰度表示的 MRI 和 CT 扫描。
- **plt.subplots_adjust(0,0,1,0.95,0.01,0.01)**：调整子图的间距，以移除图像之间不必要的填充。这为大量图像创建了更紧凑的显示效果。

## 加载 DICOM 文件

- **glob()**：此函数在指定目录中查找所有匹配给定模式（'MR*'）的 DICOM 文件，如下一个代码片段所示。它返回一个匹配模式的文件路径列表。在此例中，它查找 MRI 扫描切片，这些切片通常以 MR 为前缀。
- **pydicom.read_file(dfile)**：此函数将每个 DICOM 文件读入一个 **pydicom** 数据集对象。该数据集包含图像数据以及元数据，如患者信息和扫描参数。
- **mr_scan = [...]**：此列表推导式遍历所有匹配的 DICOM 文件，将它们读入一个名为 **mr_scan** 的列表。**mr_scan** 中的每个元素都是一个代表 MRI 切片的 **pydicom** 对象。

## 按切片位置排序切片

来自医学成像（尤其是 MRI 或 CT）的 DICOM 文件通常包含一系列代表身体部位横截面的图像切片。这些切片需要根据其沿特定轴（例如，从头到脚）的位置以正确的顺序显示。

- **slice.SliceLocation**：每个 DICOM 文件包含指定切片位置的元数据（通常是 **SliceLocation** 属性）。此信息有助于确保切片以正确的顺序显示。
- **sorted(mr_scan, key=lambda slice: slice.SliceLocation)**：此命令按 **SliceLocation** 属性对 **mr_scan** 列表进行排序，确保切片从扫描顶部（例如，头顶）到底部（例如，颈部底部）有序排列。现在，列表 **mr_scan_ordered** 包含了正确顺序的切片，使用以下代码片段：

```python
#! pip install pydicom
from glob import glob
import pydicom

mr_scan = [pydicom.read_file(dfile) \
           for dfile in sorted(glob('images/dicom/MR*.dcm'))]
mr_scan_ordered = sorted(mr_scan, \
                         key=lambda slice: slice.SliceLocation)
```

## 显示切片

- **dicom_file.pixel_array**：此属性将图像数据从 DICOM 文件中提取为 NumPy 数组。DICOM 图像以这种数组格式存储像素值。**pixel_array** 属性可以直接访问此图像数据。
- **plt.subplot(4,8,i)**：此命令将图形划分为 4 行 8 列的网格。变量 **i** 跟踪当前子图，从 1 开始，每次循环迭代递增。这允许在网格中显示最多 32 个切片。
- **plt.imshow()**：此命令在当前子图中显示图像（切片）。变量 **mr** 保存从 DICOM 文件中提取的像素数据。
- **plt.axis('off')**：此命令从绘图中移除坐标轴和标签，使图像更易于查看，而不会因不必要的坐标轴刻度和标签而使显示显得杂乱。
- **plt.suptitle()**：为整个图形添加标题，为显示的图像提供上下文。在此例中，标题为 **Full head MRI scan DICOM files**，字体大小为 15。
- **plt.show()**：最后，此命令渲染并显示绘图。整套 MRI 切片将以网格格式显示。

```python
plt.figure(figsize=(12,4))
plt.gray()
plt.subplots_adjust(0,0,1,0.95,0.01,0.01)
i = 1
for dicom_file in ct_scan_ordered:
    plt.subplot(4,8,i), plt.imshow(dicom_file.pixel_array )
    plt.axis('off')
    i += 1
plt.suptitle('Full head MRI scan DICOM files', size=15)
plt.show()
```

如果你运行前面的代码片段，你将得到一个类似于下图的图形，它可视化了与全头部 MRI 扫描对应的 DICOM 文件：

![](img/17b0637b2571b87cf33e7a49631647a1_511_0.png)

图 9.1：全头部 MRI 扫描 DICOM 文件

## NIfTI 格式

NIfTI 是神经成像中广泛使用的文件格式，用于存储 3D 和 4D 医学成像数据，特别是 MRI 和 fMRI 等模态。它能高效处理体数据，并包含一个紧凑的头部，其中包含图像元数据，如维度和用于将体素数据映射到现实世界坐标的仿射变换矩阵。NIfTI 文件可以压缩，并且与许多神经成像分析工具（如 FSL 和 SPM）兼容。虽然主要用于大脑研究，但 NIfTI 对体数据的关注使其在其他医学成像模态中的通用性较低。

下一个 Python 代码片段使用 **nibabel** 库来加载和可视化以 NIfTI 格式存储的医学图像，该格式通常用于存储 MRI 和其他类型的 3D 医学图像。以下是代码如何逐步工作的详细解释：

## 1. 导入和加载 NIfTI 图像

- **nibabel**：这是一个 Python 包，用于处理神经成像文件格式，如 **NIfTI**（.nii, .nii.gz 文件），以及其他格式如 **Analyze** 和 **DICOM**。它通常用于加载、操作和保存 3D 或 4D 医学成像数据。
- **nifti = nib.load('images/201_t2w_tse.nii.gz')**：此命令从给定路径加载 NIfTI 文件。文件 **201_t2w_tse.nii.gz** 是一个压缩的 NIfTI 文件（**.gz** 扩展名表示 **gzip** 压缩）。函数 **nib.load()** 读取图像并返回一个 **Nifti1Image** 对象，该对象包含图像数据和元数据，如体素维度、方向和仿射变换。

## 2. 检查 NIfTI 图像数据和元数据

- **print(nifti)**：此命令打印关于 NIfTI 对象的基本信息，包括元数据，如仿射变换矩阵和文件结构。
- **nifti.shape**：返回图像的形状，告诉你每个维度有多少个体素（3D 像素）。例如，给定的 MRI 脑部扫描的形状为 (256, 256, 27)，这意味着 x 和 y 轴各有 256 个体素（每个切片为 256×256），z 轴（深度）有 27 个切片。
- **nifti.header.get_data_shape()**：这是使用 NIfTI 文件头部获取图像形状的另一种方式。头部存储有关图像的元数据，如数据类型、维度和缩放因子。

## 3. 将 NIfTI 图像转换为 NumPy 数组

- **nifti.get_fdata()**：此函数从 NIfTI 对象中提取图像数据并将其作为 NumPy 数组返回。**get_fdata()** 方法将数据转换为浮点数组，便于进一步分析和可视化。NIfTI 图像通常存储在 3D（或 4D）数组中。
- **print(image_array.dtype, image_array.shape)**：此命令打印提取的图像数组的数据类型（例如，**float64**）和形状。例如，对于给定的 3D 脑部 MRI，形状为 (256, 256, 27)，这意味着共有27个切片，每个切片为256×256体素。

```python
#!pip install nilabel
import nibabel as nib
nifti = nib.load('images/201_t2w_tse.nii.gz')
print(nifti.shape) # 获取图像形状
# (256, 256, 27)
print(nifti.header.get_data_shape()) # 另一种获取图像形状的方式
# (256, 256, 27)
image_array = nifti.get_fdata()
print(image_array.dtype, image_array.shape)
# float64 (256, 256, 27)
```

## 4. 创建用于可视化的子图网格：

- a. **plt.subplots(3, 9, figsize=(12, 4))**：此命令使用 **matplotlib** 创建一个子图网格。在此例中，它创建了一个3×9的网格（共27个子图）。每个子图将用于显示3D MRI体数据中的一个切片。
- b. **figsize=(12, 4)**：指定图形尺寸（单位为英寸，宽度12，高度4），以确保网格足够大，能容纳所有子图。
- c. **plt.subplots_adjust()**：调整子图之间的间距以减少填充。这有助于最大化利用空间，去除图像之间多余的边距。

## 5. 显示切片：

- a. **slice_counter = 0**：此变量用于跟踪要显示的3D图像的哪个切片（沿z轴）。切片沿第三轴索引（**image_array[:,:,slice]**）。
- b. 嵌套循环遍历网格的行和列，将每个MRI切片填充到对应的子图中。
- c. **axis[i][j].imshow(image_array[:,:,slice_counter], cmap="bone")**：这使用 **imshow()** 将当前切片显示为2D图像。该切片是从 **NumPy** 数组 **image_array** 中沿z轴（**[:,:,slice_counter]**）提取的横截面。**cmap='bone'** 选项应用了一种带有蓝色色调的灰度颜色图，常用于医学成像以增强对比度和细节。
- d. **axis[i][j].axis('off')**：隐藏每个子图的坐标轴和刻度，以提供干净的图像显示。

现在，请参考以下代码片段：

```python
fig, axis = plt.subplots(3, 9, figsize=(12, 4))
plt.subplots_adjust(0,0,1,0.9,0.01,0.01)
slice_counter = 0
for i in range(3):
    for j in range(9):
        if slice_counter < image_array.shape[-1]:
            axis[i][j].imshow(image_array[:,:,slice_counter], cmap='bone')
            slice_counter+=1
            axis[i][j].axis('off')
plt.suptitle('Full head MRI scan NIfTI files', size=15)
plt.show()
```

如果你运行上述代码片段，你将得到一个类似下图的图形，该图可视化了与完整头部MRI扫描对应的NIfTI文件：

![](img/17b0637b2571b87cf33e7a49631647a1_514_0.png)

**图 9.2：** 完整头部MRI扫描NIfTI文件

## RAW 或 MetaImage 格式

**MetaImage** 格式用于存储医学图像，特别是3D和4D成像，如CT和MRI扫描。它由两个文件组成：

- 一个 **.mhd**（Metaimage头文件）文件，包含元数据（图像维度、数据类型、体素间距）。
- 一个 **.raw** 文件，以二进制格式保存未压缩的像素数据。

该格式被称为RAW，因为图像数据未经压缩存储，这使得处理大型数据集变得快速简便。由于其简单性、灵活性以及与 **SimpleITK** 和 **itk** 等库的兼容性，它在医学研究中被广泛使用，尽管缺乏压缩会导致文件尺寸较大。

以下Python代码使用 **SimpleITK** 库读取和显示医学图像，该库常用于处理DICOM、NIfTI和MetaImage等医学图像格式。以下是代码的工作原理：

1. **加载图像：**
   - a. 函数 **load_itk()** 在下一个代码片段中定义，它使用 **SimpleITK的ReadImage()** 函数读取医学图像文件（本例中为 **.mhd** 文件）。
   - b. **SimpleITK** 能处理多种医学图像格式，能够读取图像数据（例如像素值）和元数据（例如原点和间距）。
   - c. 加载的图像（**itkimage**）随后使用 **sitk.GetArrayFromImage()** 转换为NumPy数组。这将医学图像转换为可以在Python中轻松操作的格式。
   - d. 数组被重新排序，使轴的顺序为z, y, x（**轴状位、冠状位、矢状位**平面），这更适合可视化和操作。

> **注意：** 要成功使用SimpleITK.ReadImage()加载MetaImage，**.mhd和.raw文件必须位于同一目录中。** 如果 **.raw文件缺失或未在预期路径找到，图像加载将失败。** 使用此函数时，请确保将它们放在一起。

2. **检索元数据（原点和间距）：**
   - a. **原点：** 代码使用 **itkimage.GetOrigin()** 提取扫描的原点。原点定义了图像起点（第一个体素的坐标）在现实世界中的空间位置。这对于将图像与物理坐标对齐很有用。
   - b. **间距：** 间距使用 **itkimage.GetSpacing()** 检索。间距表示沿每个轴（z, y, x）相邻体素之间的物理距离。此元数据对于在体素空间（图像中的离散坐标）和现实空间（毫米或其他单位）之间进行转换至关重要。

```python
#!pip install SimpleITK
import SimpleITK as sitk
import numpy as np
import matplotlib.pylab as plt

def load_itk(filename):
    itkimage = sitk.ReadImage(filename)
    ct_scan = sitk.GetArrayFromImage(itkimage)
    origin = np.array(list(reversed(itkimage.GetOrigin())))
    spacing = np.array(list(reversed(itkimage.GetSpacing())))
    return ct_scan, origin, spacing

ct, _, _ = load_itk('images/chest_ct.mhd')

print(ct.shape)
#(112, 256, 256)
```

3. **可视化CT扫描：** 将CT扫描（体积图像）加载到 **ct** NumPy数组后，代码继续使用 **matplotlib** 逐片可视化它。

   - a. **ct.shape[0]** 表示扫描中的切片数量（沿z轴）。
   - b. 一个for循环遍历CT扫描的每个切片，对于每个切片，**plt.imshow(ct[i])** 显示2D横截面图像。
   - c. 图形以7×16网格显示，即7行16列的子图，并使用 **plt.axis('off')** 隐藏坐标轴标签。

此工作流程是处理3D医学图像数据（如CT或MRI扫描）的典型方式，你需要处理和可视化切片或执行进一步分析：

```python
plt.figure(figsize=(14,7))
plt.gray()
plt.subplots_adjust(0,0,1,0.95,0.01,0.01)
for i in range(ct.shape[0]):
    plt.subplot(7,16,i+1), plt.imshow(ct[i]), plt.axis('off')
plt.suptitle('Chest CT-scan mhd (raw) files', size=15)
plt.show()
```

如果你运行上述代码片段，你应该会得到一个类似下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_517_0.png)

*图 9.3：胸部CT扫描 .mhd (.raw) 文件*

## 使用matplotlib、vedo和visvis进行头部MRI图像的3D可视化

在本节中，你将学习如何使用各种Python库以3D方式可视化头部MRI图像。

### 使用matplotlib

接下来的Python代码使用 **matplotlib** 的3D绘图功能可视化3D头部MRI图像。以下是代码的详细工作原理（分步说明）：

1. **加载MRI图像：**
   - a. 函数 **load_itk(filename)** 负责从文件加载MRI图像。
   - b. 它使用 **SimpleITK**（导入为 **sitk**），通过函数 **sitk.ReadImage(filename)** 读取图像，并使用 **sitk.GetArrayFromImage()** 将其转换为NumPy数组（用于体素强度的3D数组）。这使得操作和可视化更加容易。
   - c. 图像被重塑，使其轴正确对齐：(z, y, x)。这些轴分别代表图像的深度（z轴）、高度（y轴）和宽度（x轴）。
   - d. 该函数还提取MRI数据的空间原点（第一个体素的物理坐标，使用函数 **itkimage.GetOrigin()**）和体素间距（每个方向上相邻像素/体素之间的物理距离，使用函数 **itkimage.GetSpacing()**）。

2. **3D绘图函数**：使用 *Marching Cubes* 算法创建体积图像的3D表面图，以下是其详细工作原理：
   - a. 该函数接收3D数组 **ct**（CT扫描数据集）和一个阈值（本例中为1150）。此阈值定义了渲染3D表面的强度级别。
   - b. 它使用 **skimage** 库中的函数 **measure.marching_cubes()**，该函数用于从标量值的3D数组（如CT图像数据）中提取3D表面。Marching cubes算法通过检测体积数据中指定阈值处的轮廓来生成表面（三角形网格）。它返回：
     - i. **verts**：三角形在3D空间中的顶点。
     - ii. **faces**：构成三角形面的顶点索引。

3. **渲染3D表面**：一旦计算出顶点和面，下一步就是渲染3D表面：
   - a. **mpl_toolkits.mplot3d.art3d** 中的 **Poly3DCollection** 被用于从顶点和面创建多边形集合。

b. 通过将三角形面组装成多边形，创建一个半透明（**alpha = 0.1**）的表面。
c. **face_color = [0.5, 0.5, 1]**：定义一种浅蓝色。
d. **ax.add_collection3d(mesh)**：将网格添加到3D坐标轴。
e. 然后设置坐标轴范围以匹配图像数据的尺寸（因为CT图像可能不是立方体）。
f. 最后，调用**plt.show()**来显示渲染的CT扫描3D可视化。

## 4. 理解可视化过程：

a. **阈值处理**：阈值（本例中为1150）对于定义CT图像的哪些部分将被可视化至关重要。在CT数据中，体素强度以亨氏单位（HU）测量，对应于不同的组织密度。选择合适的阈值可以隔离特定的解剖结构，如骨骼、软组织或充气空间。
b. **移动立方体算法**：该算法通过识别体素强度跨越阈值的位置，从体数据集中提取3D表面。结果是一组三角形表面，可以作为网格进行可视化。
c. **3D绘图**：使用**Poly3DCollection**绘制生成的表面，并使用**matplotlib的**3D绘图功能进行交互式显示。

请参考以下代码片段：

```
from mpl_toolkits.mplot3d.art3d import Poly3DCollection
import numpy as np
from skimage import measure
import pydicom
import matplotlib.pylab as plt
import SimpleITK as sitk
```

```
def load_itk(filename):
    itkimage = sitk.ReadImage(filename)
    ct_scan = sitk.GetArrayFromImage(itkimage)
    origin = np.array(list(reversed(itkimage.GetOrigin())))
    spacing = np.array(list(reversed(itkimage.GetSpacing())))
    return ct_scan, origin, spacing
def plot_3d(image, threshold=-300):
    verts, faces, _, _ = measure.marching_cubes(image, threshold)
    fig = plt.figure(figsize=(10, 10))
    ax = fig.add_subplot(111, projection='3d')
    mesh = Poly3DCollection(verts[faces], alpha=0.1)
    face_color = [0.5, 0.5, 1]
    mesh.set_facecolor(face_color)
    ax.add_collection3d(mesh)
    ax.set_xlim(0, image.shape[0])
    ax.set_ylim(0, image.shape[1])
    ax.set_zlim(0, image.shape[2])
    ax.set_title(f'3D plot with Marching Cubes algorithm'
                 '(level={threshold})', size=15)
    plt.show()

ct, _, _ = load_itk('images/FullHead.mhd')
plot_3d(ct, 1150)
```

如果您运行上述代码，您应该会获得如下图所示的3D可视化：

![](img/17b0637b2571b87cf33e7a49631647a1_520_0.png)

**图 9.4：** *使用matplotlib对完整头部mhd文件进行3D可视化*

## 使用visvis库

接下来的Python代码利用**visvis**库，以及**skimage**库中的**measure.marching_cubes_lewiner()**，来可视化3D医学图像，特别是CT扫描。以下是代码如何完成此任务的详细分解：

1. 首先，导入**visvis**库（如果尚未安装，请先使用**pip**安装），这是一个Python的可视化库。它提供2D和3D绘图工具，特别适用于可视化体数据，如医学图像。
2. 使用函数**load_itk()**（之前已定义）读取metaimage（**.mhd**）格式的医学图像文件。该函数返回图像数据（**ct**），以及图像的原点和间距。
3. 使用模块**skimage.measure**中的**marching_cubes_lewiner()**函数，对加载的CT图像数据运行移动立方体算法，并使用以下输入参数：
    a. **ct**：我们想要提取表面网格的3D体数据（**CT扫描**）
    b. **1150**：这是用于确定体积表面的阈值值。它有助于在此特定强度级别提取等值面（表示体积内所有具有相同强度值的点）。在医学成像中，此值可能对应于特定的组织类型或密度（例如骨骼），并返回以下输出：
        i. **verts**：表示等值面的网格顶点。
        ii. **faces**：连接顶点以形成3D表面的**面**。
        iii. **normals**：面的**法线**，可用于光照计算。
        iv. **values**：顶点处的原始体素**值**。

## 4. 可视化3D网格：

a. 函数**vv.mesh()**使用提取的顶点、**面**、**法线**和**值**作为参数创建3D网格可视化，以渲染CT扫描的等值面。

b. 最后，函数**vv.use()**设置当前可视化环境，**Run()**启动事件循环，允许用户与3D可视化进行交互（例如，旋转、缩放等），并激活可视化窗口。

```
import visvis as vv
ct, _, _ = load_itk('FullHead.mhd')
verts, faces, normals, values = measure.marching_cubes_lewiner(ct, 1150)
vv.mesh(verts, faces, normals, values)
vv.use().Run()
```

如果您运行上述代码，它应该会弹出一个包含如下图所示3D可视化的窗口：

![](img/17b0637b2571b87cf33e7a49631647a1_522_0.png)

**图 9.5：** *使用visvis库对完整头部mhd文件进行3D可视化*

## 使用vedo库

接下来的Python代码片段利用**vedo**库，该库专为科学可视化——特别是3D图形——而设计，用于以3D方式渲染医学图像。以下是此代码如何进行3D可视化的分步说明：

1. 首先，导入**vedo**库（如果尚未安装，请使用**pip**安装），这是一个强大的Python 3D可视化工具。它提供了一个高级接口，用于渲染和与3D几何体交互。
2. 使用库**skimage**中的函数**measure.marching_cubes()**读取数据，并从体数据（本例中为存储在变量**ct**中的CT图像）中提取3D表面网格，参数值与上一节相同，返回定义表面的网格顶点（**verts**）和连接这些顶点以形成多边形网格的面（**faces**）。
3. **创建多边形网格**：使用**vedo**中的**Mesh**类，从提取的顶点和面创建一个**Mesh**对象。**Mesh**对象将表示从医学图像中提取的顶点和面定义的3D结构。
    a. **.c('jet')**方法将网格的颜色映射设置为'jet'颜色映射，这是一种广泛用于可视化标量场的颜色映射。这增强了基于强度的网格不同区域的视觉区分。
    b. **method.alpha(1.0)**将**Mesh**的透明度设置为完全不透明（1.0表示无透明度）。
    c. 最后，**method.show()**在3D查看器中渲染网格。这会打开一个交互式窗口，用户可以在其中操作视图（例如，通过旋转、缩放、平移等）。

```
from vedo import *
verts, faces, _, _ = measure.marching_cubes(ct, 1150)
Mesh([verts, faces]).c('jet').alpha(1.0).show()
```

如果您运行上述代码，它应该会弹出一个包含如下图所示3D可视化的窗口：

![](img/17b0637b2571b87cf33e7a49631647a1_524_0.png)

**图 9.6：** *使用vedo库对完整头部mhd文件进行3D可视化*

## 使用medpy和itk应用滤波器

如前所述，医学图像处理是疾病诊断和分析的关键工具。通过应用各种滤波器，我们可以提取特征、增强图像，并将标签与扫描混合以获得见解。本节讨论使用**medpy**、**itk**和**scipy**等库对医学图像应用**梯度**、**S形**和**叠加**滤波器。它演示了如何处理3D医学图像（例如，CT和MRI模态），并应用这些滤波器进行可视化和分析。

### 使用scipy和medpy应用梯度滤波器

梯度滤波器通过计算相邻像素之间强度值的变化来检测图像中的边缘和特征。在本节中，我们将使用模块**scipy.ndimage.filters**中的函数**generic_gradient_magnitude()**，以及流行的算子**Prewitt**和**Sobel**，来计算图像的梯度，如下一个代码片段所示。以下是详细的代码分解：

1. **加载图像：** 使用**medpy**中的**load()**函数加载压缩的医学图像**b0.nii.gz**（**NIfTI-1**格式），这通常表示扩散MRI（**dMRI**）研究中的基线（非扩散加权）图像。

该函数同时返回图像数据（表示三维体数据）及其头文件。

2. **梯度幅值计算：** 函数 **generic_gradient_magnitude()** 计算图像的梯度幅值。首先应用 *Prewitt* 算子，这是一种简单的边缘检测滤波器。Prewitt 算子通过将图像与两个近似于 x 和 y 方向强度梯度的 3×3 核进行卷积来检测边缘：
**G_x** = [[-1, 0, 1], [-1, 0, 1], [-1, 0, 1]]，**G_y** = [[1, 1, 1], [0, 0, 0], [-1, -1, -1]]，边缘幅值计算为 √|G| = G_x² + G_y²。结果存储在 **data_output** 中。

3. **可视化：** 使用 **matplotlib.pylab** 显示滤波后的图像。比较原始图像和应用梯度滤波器后的结果。

4. **Sobel 滤波器应用：** *Prewitt* 滤波器的替代方案是 *Sobel* 滤波器，它对边缘更敏感。*Sobel* 算子通过将图像与两个近似于 x 和 y 方向强度梯度的 3×3 核进行卷积来检测边缘：
**G_x** = [[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]]，**G_y** = [[1, 2, 1], [0, 0, 0], [-1, -2, -1]]，边缘幅值同样计算为 √|G| = G_x² + G_y²。以与 *Prewitt* 类似的方式应用此滤波器，并将输出并排显示以进行比较。

5. **梯度滤波器可视化：** 比较 **Prewitt** 和 **Sobel** 滤波器有助于我们更清晰地可视化医学图像中的边缘。Sobel 通常对噪声更敏感，但提供更明显的边缘检测。Prewitt 更简单，但可能遗漏精细细节。

6. **示例输出：**
    a. **Prewitt 滤波器输出：** 显示更基本的边缘。
    b. **Sobel 滤波器输出：** 捕获更精细的细节，对医学图像分析更稳健。

现在，请参考以下代码片段：

```python
import scipy
from scipy.ndimage.filters import generic_gradient_magnitude, prewitt, sobel
from medpy.io import load, save
from medpy.core import Logger
data_input, header_input = load('images/b0.nii.gz')
# prepare result image
data_output = scipy.zeros(data_input.shape, dtype=scipy.float32)

# apply the gradient magnitude filter
generic_gradient_magnitude(data_input, prewitt, output=data_output)

plt.figure(figsize=(20,7))
plt.bone()
plt.subplot(131), plt.imshow(data_input), plt.axis('off')
plt.title('original', size=20)
plt.subplot(132), plt.imshow(data_output), plt.axis('off')
plt.title('output gradient prewitt', size=20)

# alternative to prewitt is sobel
generic_gradient_magnitude(data_input, sobel, output=data_output)

plt.subplot(133), plt.imshow(data_output), plt.axis('off')
plt.title('output gradient sobel', size=20)
plt.tight_layout()
plt.show()
```

如果您运行上述代码片段，您将获得如下图所示的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_526_0.png)

**图 9.7：** *使用 scipy/medpy 从 NIfTI 图像计算梯度*

## 使用 ITK 应用 sigmoid 滤波器

*Sigmoid* 滤波器通常用于增强图像的对比度，特别是在医学成像中，针对特定的强度范围进行分析。**itk** 库提供了一个强大的 **sigmoid** 滤波器，可通过其 **alpha** 和 **beta** 参数进行高度定制，如下一个代码片段所示。以下是详细的代码分解：

1. **读取图像：** 使用 **itk.ImageFileReader[ImageType]**（以选择正确的 C++ 类）的 Python 风格模板实例化，读取 PNG 格式的 *脑质子密度* 图像切片（一种 MRI 图像，基于氢质子的浓度显示大脑的横截面视图，主要提供不同质子密度组织之间的对比度）。

2. **Sigmoid 滤波器设置**：对输入图像应用 **SigmoidImageFilter**。该滤波器通过将值映射到指定范围（在此例中为 0 到 1）来调整像素强度，从而改善对比度。

3. **Alpha 和 beta 值**：可以通过更改 **alpha**（*对比度*）和 **beta**（*中点强度*）值来调整滤波器的响应。更高的 **alpha** (α) 会导致更高的对比度。比较使用不同 **alpha** 参数值获得的输出。

4. **Sigmoid 滤波器可视化**：**sigmoid** 滤波器通过改善对比度显著增强了医学图像中的感兴趣区域。当试图在 CT 或 MRI 扫描中突出显示特定组织类型或异常时，这尤其有用。

现在，请参考下一个代码片段：

```python
PixelType = itk.UC
Dimension = 2

ImageType = itk.Image[PixelType, Dimension]

reader = itk.ImageFileReader[ImageType].New()
reader.SetFileName('images/BrainProtonDensitySlice6.png')
input = reader.GetOutput()

sigmoidFilter = itk.SigmoidImageFilter[ImageType, ImageType].New()
sigmoidFilter.SetInput(input)
sigmoidFilter.SetOutputMinimum(0)
sigmoidFilter.SetOutputMaximum(1)

beta = 128
plt.figure(figsize=(20,7))
plt.subplots_adjust(0,0,1,0.9,0.05,0.05)
plt.subplot(1,3,1), plt.imshow(itk.GetArrayFromImage(input))
plt.axis('off'), plt.title('input', size=15)
i = 2
for alpha in [1.2, 1.5]:
    sigmoidFilter.SetAlpha(alpha)
    sigmoidFilter.SetBeta(beta)
    output = sigmoidFilter.GetOutput()
    plt.subplot(1,3,i), plt.imshow(itk.GetArrayFromImage(output))
    plt.axis('off')
    plt.title(r'$\alpha$={}'.format(alpha), size=15)
    i += 1
plt.suptitle('Applying Sigmoid Filter on an Image with itk', size=20)
plt.show()
```

如果您运行上述代码片段，您将获得如下图所示的图形（具有不同值的 sigmoid 滤波器）：

![](img/17b0637b2571b87cf33e7a49631647a1_528_0.png)

**图 9.8：** 使用 ITK 在脑质子密度切片图像上应用 sigmoid 滤波器

## 使用 ITK 和 opencv-python 应用叠加滤波器

叠加滤波器用于将医学图像与其对应的标签（例如分割掩码）混合，增强可视化效果并有助于解释解剖结构。在处理带注释的医学图像（如肿瘤分割或器官勾画）时，这一点至关重要，如下一个代码片段所示。以下是详细的代码分解：

1. **加载图像和标签数据：** 使用 **nibabel** 库加载与前列腺多参数 MRI 扫描对应的 3D 医学图像以及相关的标签文件。这里的标签代表 *分割掩码*（例如前列腺边界）。

```python
import nibabel as nib
import itk
import cv2
import numpy as np

prostate_images = nib.load('images/prostate_00.nii.gz').get_fdata()
prostate_images = (255*prostate_images / prostate_images.max()).astype(np.uint8)
prostate_labels = nib.load('images/label_prostate_00.nii.gz').get_fdata().astype(np.uint8)
print(prostate_images.shape, prostate_labels.shape)
# (320, 320, 15, 2) (320, 320, 15)
```

2. **标签转换**：将分割掩码（标签图像）转换为 **itk.LabelMap**。此步骤为将标签叠加到原始图像上做准备。

3. **叠加滤波器应用**：**LabelMapOverlayImageFilter** 将标签图与相应的医学图像混合。函数 **SetOpacity(0.5)** 以 50% 的 *不透明度* 混合标签，以实现清晰的可视化。

4. **叠加滤波器可视化**：输出提供了对解剖结构（*图像*）及其注释标签（*分割*）的清晰理解，使其更易于分析。这在肿瘤检测等任务中尤为重要，将分割结果叠加在扫描图像上可以提高清晰度。

现在，请参考以下代码片段：

```python
LabelType = itk.ctype("unsigned long")
LabelObjectType = itk.StatisticsLabelObject[LabelType, Dimension]
LabelMapType = itk.LabelMap[LabelObjectType]

i = 8
converter = itk.LabelImageToLabelMapFilter[ImageType, LabelMapType].New()
converter.SetInput(itk.GetImageFromArray(prostate_labels[...,i]))

RGBImageType = it.Image[itk.RGBPixel[PixelType], Dimension]
overlayFilter = itk.LabelMapOverlayImageFilter[LabelMapType, ImageType, RGBImageType].New()
overlayFilter.SetInput(converter.GetOutput())
overlayFilter.SetFeatureImage(itk.GetImageFromArray(prostate_images[...,i,0]))
overlayFilter.SetOpacity(0.5)

plt.figure(figsize=(20,7))
plt.gray()
plt.subplot(131), plt.imshow(prostate_images[...,i,0]), plt.axis('off')
plt.title('input (prostate CT)', size=20)
plt.subplot(132), plt.imshow(prostate_labels[...,i]), plt.axis('off')
plt.title('label', size=20)
plt.subplot(133)
plt.imshow(cv2.rotate(itk.GetArrayFromImage(overlayFilter.GetOutput()), cv2.ROTATE_90_CLOCKWISE))
plt.axis('off')
plt.title('overlay', size=20)
plt.tight_layout()
plt.show()
```

## 使用 ITK 库进行形态学滤波

形态学滤波是图像处理中一种强大的技术，用于从图像中提取和分析结构信息。它在医学成像领域尤为有效，能够帮助突出感兴趣的特征（如器官和组织），同时抑制噪声。*形态学*操作基于图像中物体的形状，利用集合论来定义诸如**膨胀、腐蚀、开运算**和**闭运算**等操作。这些操作通常应用于二值图像或灰度图像，可用于多种任务，包括分割、降噪和特征提取。

形态学操作依赖于一个**结构元素**（SE - 一种小形状或模板）来探测和变换图像。两种基本操作是：

-   **膨胀：** 此操作会增加二值图像中*前景*物体的尺寸。形式上，对于二值图像 *A* 和结构元素 *B*，膨胀可定义为：

    $$A \oplus B = z \in Z^n \mid (B_z \cap A \neq \Phi)$$

    其中，$B_z$ 是结构元素 $B$ 经点 $z$ 平移后的结果。

-   **腐蚀：** 此操作会减小二值图像中*前景*物体的尺寸。其定义为：

    $$A \ominus B = z \in Z^n \mid (B_z \subseteq A)$$

    本质上，腐蚀会移除物体边界上的像素。此外，**孔洞填充**也可被视为一种形态学操作，用于填充物体内部的小间隙或孔洞。这在医学成像中很重要，可以确保结构的连续性，特别是在处理表示解剖区域的二值掩模时。

以下 Python 代码展示了如何使用 **itk** 库实现形态学操作。接下来的代码片段对一张灰度医学图像应用*膨胀*和*腐蚀*操作，并填充一张二值医学图像中的孔洞。让我们一步步详细理解这段代码：

1.  首先导入所需的库，包括 **itk**（用于图像处理）和 **matplotlib**（用于可视化），代码如下：

    ```
    #! pip install itk
    import itk
    import matplotlib.pylab as plt
    ```

2.  **膨胀和腐蚀：**
    a. **设置图像和结构元素：** 定义输入和输出图像路径，以及结构元素的半径。像素类型设置为 *unsigned char*（8位），图像维度设置为 2（用于二维图像）。使用球形创建一个指定半径的结构元素。
    b. **读取输入图像：** 实例化一个 **ITK** 图像读取器（**ImageFileReader**），用于读取指定的输入图像文件（一个 CT 切片）。
    c. **腐蚀操作**：ITK 使用 C++ 风格的模板，在 Python 中通过方括号暴露。实例化一个灰度腐蚀滤波器（由模板类 **itk.GrayscaleErodeImageFilter** 实现），包含三个模板参数：
        i. **ImageType** — 输入图像类型，例如：**itk.Image[itk.UC, 2]**（*unsigned char*，二维）
        ii. **ImageType** — 输出图像类型，通常与输入相同，但 **ITK** 允许在需要时使用不同类型。
        iii. **StructuringElementType** — 形态学结构元素的类型。

        它使用半径为 2 的*圆形 SE* 对输入图像应用*腐蚀*操作，
        i. 使用 Python 风格的模板语法，为 **ITK** 的 **FlatStructuringElement** 类定义特定维度的类型别名，从而创建扁平形态学结构元素。
        ii. 通过其 Python 接口，使用 **ITK** 工厂方法 **StructuringElementType.Ball()** 创建。

        > **注意：理解 ITK 工厂方法**
        >
        > 在 **ITK** 中，滤波器和读取器等对象是使用工厂方法 **.New()** 创建的，而不是标准构造函数。这种方法返回一个智能指针，确保高效的内存管理，并允许 **ITK** 在运行时动态管理对象创建。

        此操作的输出存储在 **output_erosion** 中，使用以下代码片段：

        ```
        itk.auto_progress(2)
        input_image = "images/cthead15.png"
        output_image = "images/output.png"
        radius = 5
        PixelType = itk.UC
        Dimension = 2

        ImageType = itk.Image[PixelType, Dimension]
        ReaderType = itk.ImageFileReader[ImageType]
        reader = ReaderType.New()
        reader.SetFileName(input_image)

        StructuringElementType = itk.FlatStructuringElement[Dimension]
        structuringElement = StructuringElementType.Ball(radius)
        input = reader.GetOutput()
        GrayscaleFilterType = itk.GrayscaleErodeImageFilter[ImageType, \
                                ImageType, StructuringElementType]
        grayscaleFilter = GrayscaleFilterType.New()
        grayscaleFilter.SetInput(input)
        grayscaleFilter.SetKernel(structuringElement)
        output_erosion = grayscaleFilter.GetOutput()
        ```

    d. **膨胀操作**：与*腐蚀*类似，实例化一个灰度*膨胀*滤波器（**GrayscaleDilateImageFilter**）对输入图像应用膨胀，生成另一个输出图像。
    e. **SetInput()** 方法为 **grayscaleFilter** 设置输入图像，而 **SetKernel()** 方法指定滤波器在形态学操作期间将使用的结构元素。
    f. **写入输出图像**：使用 **ITK** 图像写入器（**ImageFileWriter**）将腐蚀操作的输出写入指定的输出文件。

    ```
    GrayscaleFilterType = itk.GrayscaleDilateImageFilter[ImageType, \
                                ImageType, StructuringElementType].New()
    grayscaleFilter = GrayscaleFilterType.New()
    grayscaleFilter.SetInput(input)
    grayscaleFilter.SetKernel(structuringElement)
    output_dilation = grayscaleFilter.GetOutput()

    WriterType = itk.ImageFileWriter[ImageType]
    writer = WriterType.New()
    writer.SetFileName(output_image)
    writer.SetInput(output_erosion)
    writer.Update()
    ```

    如果你运行前面的代码片段，并将输入图像与应用形态学腐蚀和膨胀操作后得到的输出图像并排显示，你应该会得到如下所示的图形：

    ![](img/17b0637b2571b87cf33e7a49631647a1_534_0.png)

    **图 9.10：** *使用 itk 对 CT 图像应用灰度膨胀/腐蚀*

3.  **孔洞填充**：同样，读取一张二值图像，并实例化一个投票二值迭代孔洞填充滤波器（**VotingBinaryIterativeHoleFillingImageFilter**）。该滤波器基于邻域像素的*多数投票*来填充二值图像中的小孔洞。
    a. **SetRadius()** 方法设置滤波器在投票过程中考虑每个像素周围的邻域半径。半径决定了在每个维度上检查多少像素。较大的半径考虑更宽的邻域，可能导致更积极的孔洞填充。
    b. **SetMajorityThreshold()** 方法设置将背景像素变为前景所需的最小邻域前景像素数。例如，如果阈值设置为 10，则任何被 10 个或更多前景邻居包围的背景像素都将被填充。
    c. **SetBackgroundValue()** 方法定义二值图像中哪个像素值被视为背景。通常设置为 0，意味着值为 0 的像素被视为背景和孔洞填充的候选者。
    d. **SetForegroundValue()** 方法指定代表前景的像素值（通常为 1 或 255），这是分配给填充像素的值。
    e. **SetMaximumNumberOfIterations()** 方法设置滤波器将执行的最大迭代次数。滤波器会迭代应用投票规则，直到所有可填充的孔洞被处理或达到此迭代限制，有助于避免过度计算或无限循环。
    f. 使用 **matplotlib.pylab** 显示输入图像和不同半径值下的孔洞填充操作结果。

    现在，参考以下代码片段：

    ```
    import itk
    import matplotlib.pylab as plt

    PixelType = itk.UC
    Dimension = 2

    ImageType = itk.Image[PixelType, Dimension]
    reader = itk.ImageFileReader[ImageType].New()
    reader.SetFileName('images/BinaryThresholdImageFilter.png')
    input = reader.GetOutput()

    radius = 5
    binaryFilter = itk.VotingBinaryIterativeHoleFillingImageFilter[\
                                ImageType].New()
    binaryFilter.SetInput(input)

    plt.figure(figsize=(20,7))
    plt.gray()
    plt.subplots_adjust(0,0,1,0.9,0.05,0.05)
    plt.subplot(1,3,1), plt.imshow(itk.GetArrayFromImage(input))
    plt.axis('off'), plt.title('input', size=15)
    i = 2
    for radius in [3, 5]:
        binaryFilter.SetRadius(radius)
        binaryFilter.SetMajorityThreshold(10)
        binaryFilter.SetBackgroundValue(0);
        binaryFilter.SetForegroundValue(255);
        binaryFilter.SetMaximumNumberOfIterations(20);
        output = binaryFilter.GetOutput()
        plt.subplot(1,3,i), plt.imshow(itk.GetArrayFromImage(output))
        plt.axis('off'),  plt.title('radius={}'.format(radius), size=15)
        i += 1
    plt.suptitle('Iterative Hole Filling with itk', size=20)
    ```

plt.show()

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_536_0.png)

图 9.11：使用 itk 进行迭代孔洞填充

## 使用 scikit-image 进行逆 Radon 变换的计算机断层扫描重建

**计算机断层扫描**（CT）是一种关键的医学成像技术，它能生成人体的横断面图像。其工作原理是从身体周围的不同角度捕获多张 X 光图像，然后将它们重建以形成详细的内部视图。重建过程在数学上非常复杂，因为它涉及将二维投影（*正弦图*）转换为三维图像。CT 图像重建中最常用的技术之一是 *逆 Radon 变换*。

CT 重建背后的理论基于 *Radon 变换*。该变换将二维对象（图像）转换为一组一维投影。这些投影是通过沿不同角度的平行线对图像进行积分而获得的。*逆 Radon 变换*，通常称为 *滤波反投影*，是从正弦图重建原始图像的过程。现在，让我们尝试理解其背后的数学细节：

-   **Radon 变换**：Radon 变换通过沿不同角度的直线积分，将图像转换为其投影数据。数学上，对于表示原始图像的函数 $f(x,y)$，角度 $\theta$ 的 *Radon 变换* $R_f(\theta, t)$ 由下式给出：

$$R_f(\theta, t) = \int_{-\infty}^{\infty} f(x\cos\theta + y\sin\theta)dx$$

其中 $\theta$ 是 *投影角度*，$t$ 是该 *角度* 下直线的 *位置*。结果是一个 *正弦图*，它表示图像在不同角度下的投影。

-   **逆 Radon 变换**：为了从 *正弦图* 重建图像，使用 *逆 Radon 变换*。该过程的一种简单形式称为 *反投影*，它涉及将每个投影“涂抹”回图像域。然而，仅使用 *反投影* 会导致重建图像模糊。为了抵消这一点，在反投影之前应用一个滤波步骤，称为 **滤波反投影**（FBP）。数学上，*Radon 变换* 的 *逆* 由下式给出：

$$f(x,y) = \int_{0}^{\pi} R_f(\theta, x\cos\theta + y\sin\theta)d\theta$$

滤波在 *傅里叶域* 中使用 *高通滤波器*（例如，*斜坡滤波器*）进行。这确保了图像中的高频分量（边缘）得到增强，从而产生更清晰的重建。

以下 Python 代码演示了如何使用 **skimage** 库提供的 *Radon 变换* 和 *逆 Radon 变换* 实现来执行 CT 重建。让我们逐步讲解以下代码片段并解释每个步骤：

1.  **首先导入必要的库：**
    a.  模块 **skimage.transform** 中的函数 **radon()** 和 **iradon()** 分别用于应用 *Radon* 和 *逆 Radon 变换*。
    b.  **skimage.io** 中的函数 **imread()** 用于加载 CT 图像。
    c.  库 **numpy** 用于数值运算，**matplotlib** 用于可视化图像。

2.  **加载 CT 图像**：使用 **imread()** 加载 CT 图像，该函数读取存储在 'images/cthead15.png' 文件中的图像。第二个参数 **as_gray=1** 将图像转换为灰度图。

3.  **设置投影角度范围**：*for* 循环为投影角度设置两个不同的增量（$d\theta = 5^\circ$ 和 $1^\circ$）。变量 $\theta$ 包含从 $0^\circ$ 到 $180^\circ$ 的角度集合，间隔由 $d\theta$ 定义。角度步长越小，重建越详细。

4.  **应用 Radon 变换（生成正弦图）**：**radon()** 函数计算图像 **im** 的 *Radon 变换*，生成一个 *正弦图*。正弦图是图像在 $\theta$ 指定的不同角度下所有一维投影的集合。

5.  **可视化正弦图**：使用 **pcolor()** 可视化 *正弦图*。正弦图表示图像的一维投影，**inferno** 颜色映射增强了对比度。

6.  **使用简单反投影重建图像（层析图）**：函数 **iradon()** 用于从 *正弦图* 重建原始图像，不应用任何滤波器。这个过程称为 **简单反投影**，结果是一个模糊的图像，称为 **层析图**。

7.  **使用滤波反投影（FBP）重建图像**：这里，函数 **iradon()** 使用带有 **ramp** 滤波器的 FBP 重建图像。**ramp** 滤波器去除低频分量并增强边缘，与 **简单反投影** 相比，产生更清晰、更锐利的图像。

8.  最后，确保使用 **plt.tight_layout()** 正确设置子图的布局间距，并显示包含所有图像（输入 CT 图像、*正弦图*、*层析图* 和 *滤波反投影*）的最终图形。

现在，参考以下代码片段：

```python
from skimage.transform import radon, iradon
from skimage.io import imread
import numpy as np
import matplotlib.pylab as plt
import warnings
warnings.filterwarnings('ignore')

im = imread('images/cthead15.png', 1)
for dθ in [5, 1]:
    θ = np.arange(0., 180., dθ)
    plt.figure(figsize=(20,6))
    plt.gray()
    plt.subplot(141), plt.imshow(im, aspect='auto'), plt.axis('off')
    plt.title('input CT image', size=20)
    sinogram = radon(im, theta=θ)
    plt.subplot(142), plt.pcolor(sinogram, cmap='inferno')
    plt.title(f'sinogram (radon), with {len(θ)} θs', size=20)
    recons_im = iradon(sinogram, theta=θ, filter_name=None)
    plt.subplot(143), plt.pcolor(recons_im), plt.axis('off')
    plt.title('laminogram (recons. iradon)', size=20)
    recons_im = iradon(sinogram, theta=θ, filter_name='ramp')
    plt.subplot(144), plt.pcolor(recons_im), plt.axis('off')
    plt.title('filtered backproj (recons. iradon)', size=20)
    plt.tight_layout()
    plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_540_0.png)

**图 9.12：** 使用 scikit-image 进行逆 Radon 变换的 CT 重建

## 使用 medpy 的图割算法进行脑部 MRI 图像分割

在医学图像处理中，分割是将图像划分为不同区域的过程，这些区域通常对应于不同的解剖结构或组织类型。对于脑部 MRI 图像，分割对于识别肿瘤、病变和特定的脑结构至关重要。一种强大的分割方法是 *图割* 算法，它将问题建模为一个图，其中节点代表像素或区域，边代表它们之间的关系（例如，强度差异）。目标是找到一个 *最小割*，通过该割将 *前景* 与 *背景* 最佳地分离。

本节重点介绍如何使用 Python 中的 **medpy** 库，利用图割算法对脑部 MRI 图像进行分割。该过程涉及以下关键组件，它们构成了基于图的分割方法的基础：

-   **图像的图表示**：在图割方法中，图像被表示为一个图 $G = (V, E)$，其中 $V$ 是节点集（每个节点对应于图像中的一个 *像素* 或 *体素*），$E$ 是连接节点的边集。每个节点都与其相邻节点相连，并且有两个特殊节点称为 *源* 和 *汇*，分别代表 *前景* 和 *背景*。

-   **能量最小化**：分割问题被表述为一个 *能量最小化* 问题，其目标是找到一个节点标签（*前景* 或 *背景*）的分配，以最小化一个预定义的能量函数。*总能量* 由两项组成：
    -   **数据项 $D(p)$**：衡量分配给像素 $p$ 的标签（*前景* 或 *背景*）与观测强度或先验知识（例如，标记）的匹配程度。
    -   **平滑项 $S(p, q)$**：鼓励相邻像素 $p$ 和 $q$ 被分配相同的标签，特别是当它们的强度相似时。总能量由下式给出：

$$E(L) = \sum_{p} D(p) + \sum_{(p,q)} S(p, q)$$

其中：

-   $L$ 是像素上的标签分配（*前景* 或 *背景*）。
-   $D(p)$ 是像素 $p$ 的数据项，可以基于 *标记*（用户定义的种子）或强度值。
-   $S(p, q)$ 是相邻像素 $p$ 和 $q$ 之间的 *平滑* 项，它鼓励相似像素之间标签的一致性（鼓励空间连贯性）。目标是 *最小化* 这个 *能量*，以找到图像的最优标签分配。

-   **最小割/最大流**：分割问题通过使用*最大流/最小割*算法。该算法寻找将*源*（前景）与*汇*（背景）分离的*最小割*，这对应于最优分割。此方法通过最小化能量函数来高效地找到全局最优解。

现在，让我们使用Python中**medpy**库的图割分割算法实现来分割几个MRI示例图像，如以下代码片段所示。以下是详细步骤：

1.  **导入所需库**：首先，使用以下代码片段导入必要的库。**medpy**库提供了加载医学图像和应用*图割分割*的工具。**split_marker()**函数用于将*标记*图像分离为*前景*和*背景*区域。

```python
from medpy import graphcut, filter
from medpy.graphcut.wrapper import split_marker
from medpy.core import ArgumentError, Logger
from medpy.io import load, save
import scipy
import numpy as np
import matplotlib.pylab as plt
import logging, os
```

2.  **带标签的图割分割**：**graphcut_label()**函数使用图割算法对图像进行分割，首先从标记区域生成图，然后应用*最小割*算法，根据图像强度和边界项将*前景*与*背景*分离。它依赖于作为参数传递的以下图像：一个提供初始标签（例如，超像素或标记区域）的*区域*图像，一个作为强度参考的*附加*图像，以及一个指示已知前景和背景体素的*标记*图像。该函数的工作原理如下：
    a. 首先初始化一个**Logger**类来监控算法的进度。
    b. 输入图像加载如下：
        i. **b0.nii.gz**：要分割的主要区域图像，
        ii. **b1000.nii.gz**：提供额外强度信息的辅助图像，
        iii. **b0markers.nii.gz**：包含手动标记的*前景*和*背景*区域的*标记*图像，它指导图的构建和分割过程。
    c. **boundary_term**选择为**boundary_stawiaski**，基于**Stawiaski**方法，该方法计算相邻像素之间的平滑度成本。边界函数在原始图像中充当边缘检测器。从概念上讲，它通过计算局部对比度并为不相似像素之间的边缘分配更高的权重（能量惩罚）来充当边缘检测器，从而抑制跨越强边界的分割。
    d. **split_marker()**函数将*标记*图像分离为两部分：
        i. **fgmarkers_image_data**：*前景*标记。
        ii. **bgmarkers_image_data**：*背景*标记。
        这些标记为分割算法提供硬约束，并通过指示图像的哪些区域已知是前景和背景来指导分割过程。
    e. 函数**graphcut.graph_from_labels()**从标记的图像数据和标记生成图。该图基于强度差异（边界项）表示像素之间的关系。附加的图像数据用作边界项函数的输入，以影响边权重。
    f. **maxflow()**函数计算图中的*最大流*，这对应于图中的*最小割*。此步骤解决*能量最小化*问题，通过将*前景*与*背景*分离来产生二值分割。
    g. 分割结果应用于区域图像。每个像素根据图割的结果被标记为前景（1）或背景（0）。**filter.relabel_map()**函数相应地更新图像标签。
    h. 最后，将分割后的图像与原始图像和标记图像一起显示。

```python
def graphcut_label(region, additional, marker):

    logger = Logger.getInstance()
    logger.setLevel(logging.INFO)
    boundary_term = graphcut.energy_label.boundary_stawiaski
    logger.info('Selected boundary term: stawiaski')

    region_image_data, reference_header = load(region)
    badditional_image_data, _ = load(additional)
    markers_image_data, _ = load(marker)
    markers_image_data = np.squeeze(markers_image_data)
    region_image_data_orig = region_image_data.copy()

    fgmarkers_image_data, bgmarkers_image_data = split_marker(markers_image_data)

    # check if all images dimensions are the same
    if not (badditional_image_data.shape == region_image_data.shape == fgmarkers_image_data.shape == bgmarkers_image_data.shape):
        logger.critical('Not all images are of same shape.')
        raise ArgumentError('Not all images are of same shape.')

    # recompute the label ids to start from id = 1
    region_image_data = filter.relabel(region_image_data)

    gcgraph = graphcut.graph_from_labels(region_image_data,
                                fgmarkers_image_data,
                                bgmarkers_image_data,
                                boundary_term = boundary_term,
                                boundary_term_args = (badditional_image_data))
                                # second is directedness of graph , 0)

    del fgmarkers_image_data
    del bgmarkers_image_data

    maxflow = gcgraph.maxflow()
    # apply results to the region image
    mapping = [0] # no region with id 1 exists in mapping
                # entry used as padding
    mapping.extend([0 if gcgraph.termtype.SINK == gcgraph.what_segment(int(x) - 1) else 1 for x in scipy.unique(region_image_data)])
    region_image_data = filter.relabel_map(region_image_data, mapping)

    plt.figure(figsize=(20,7))
    plt.gray()
    plt.subplot(141), plt.imshow(region_image_data_orig)
    plt.axis('off'), plt.title('input', size=20)
    plt.subplot(142), plt.imshow(badditional_image_data)
    plt.axis('off'), plt.title('additional', size=20)
    plt.subplot(143), plt.imshow(markers_image_data)
    plt.axis('off'), plt.title('marker', size=20)
    plt.subplot(144), plt.imshow(region_image_data), plt.axis('off')
    plt.title('output graphcut segmentation', size=20)
    plt.tight_layout()
    plt.show()

graphcut_label('b0.nii.gz', 'b1000.nii.gz', 'b0markers.nii.gz')
```

如果你运行前面的代码，你应该会得到一个类似于下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_545_0.png)

**图 9.13：** 使用medpy对脑部MRI图像应用图割分割

3.  **图割体素分割：** 下一个代码片段中定义的**graphcut_voxel()**函数对基于3D体素的医学图像执行图割分割，其中分割在整个体积上计算，而不是逐片进行。
    a. **图构建：** 函数**graphcut.graph_from_voxels()**从体素数据生成图，其中边界项由**boundary_difference_power**定义，基于体素强度差异。图在3D中构建，*sigma*参数控制强度变化的影响，有效地调整分割的*平滑度*。
    b. **通过最大流进行分割**：使用相同的*最大流*算法来计算*最小割*，并根据强度梯度和标记约束将3D体素图像分割为*前景*和*背景*区域。

现在，请参考下一个代码片段：

```python
def graphcut_voxel(input, marker):

    logger = Logger.getInstance()
    logger.setLevel(logging.INFO)
    boundary_term = graphcut.energy_voxel.boundary_difference_power
    badditional_image_data, reference_header = load(input)
    markers_image_data, _ = load(marker)
    markers_image_data = np.squeeze(markers_image_data)
    fgmarkers_image_data, bgmarkers_image_data = split_marker(markers_image_data)
    # check if all images dimensions are the same
    if not (badditional_image_data.shape == fgmarkers_image_data.shape == bgmarkers_image_data.shape):
        raise ArgumentError('Not all images are of same shape.')
    # extract spacing if required
    spacing = header.get_pixel_spacing(reference_header)
    sigma = 10
    gcgraph = graphcut.graph_from_voxels(fgmarkers_image_data,
                                        bgmarkers_image_data,
                                        boundary_term = boundary_term,
        boundary_term_args = (badditional_image_data, sigma, spacing))

    maxflow = gcgraph.maxflow()
    # reshape results to form a valid mask
    result_image_data = scipy.zeros(bgmarkers_image_data.size, dtype=scipy.bool_)
    for idx in range(len(result_image_data)):
        result_image_data[idx] = 0 if gcgraph.termtype.SINK == gcgraph.what_segment(idx) else 1
    result_image_data = result_image_data.reshape(bgmarkers_image_data.shape)
    return result_image_data, badditional_image_data, markers_image_data
```

c. **可视化与输出**：为了有效地可视化分割输出，我们需要将结果掩码与原始体积图像混合以创建

清除覆盖层，显示下一个代码片段。以下是解释代码工作原理的详细步骤：

i. 调用 **graphcut_voxel()** 函数，传入体数据图像及其对应的标记图像，返回一个二值分割掩膜（**result_image_data**），以及原始强度图像（**badditional_image_data**）。
ii. 创建一个空的RGB图像，其中*红色*和*蓝色*通道用掩膜填充（以*品红色*高亮显示分割区域）。
iii. 使用40%掩膜和60%图像的混合比例，将此掩膜与灰度图像（转换为RGB）进行*混合*。
iv. 结果是一个合成图像，清晰地显示了分割区域与解剖结构的对应关系，使视觉检查变得简单直观。

现在，参考下一个代码片段：

```
result_image_data, badditional_image_data, markers_image_data = \
    graphcut_voxel('images/b1000.nii.gz', \
                   'images/b0markers.nii.gz')

# save resulting mask
result_image_data_out = np.zeros((result_image_data.shape[0], \
                                 result_image_data.shape[1], 3))
result_image_data_out[..., 0] = result_image_data_out[..., 2] \
    = 255*result_image_data
output = (0.4 * result_image_data_out + \
          0.6 * gray2rgb(badditional_image_data)).astype(np.uint8)
plt.figure(figsize=(20,7))
plt.gray()
plt.subplot(131), plt.imshow(badditional_image_data)
plt.axis('off'), plt.title('input', size=20)
plt.subplot(132), plt.imshow(markers_image_data)
plt.axis('off'), plt.title('marker', size=20)
plt.subplot(133), plt.imshow(output), plt.axis('off')
plt.title('output graphcut voxel segmentation', size=20)
plt.tight_layout()
plt.show()
```

如果你运行前面的代码片段，你应该会得到一个类似于下图的图形：

![](img/17b0637b2571b87cf33e7a49631647a1_548_0.png)

图割分割是分割复杂医学图像（如脑部MRI）的强大工具。通过将问题表述为图问题，它利用全局优化技术来产生高度准确的分割结果。**medpy**库为2D和3D医学图像提供了图割分割的高效实现，使其成为医学图像分析的宝贵工具。

## 使用XceptionNet和TensorFlow进行胸部X光肺炎分类

肺炎是一种严重的感染，会导致一个或两个肺部的气囊发炎，是全球疾病和死亡的主要原因之一。胸部X光图像通常用于诊断肺炎，而深度学习等自动化方法可以显著提高诊断的速度和准确性。在本节中，我们将讨论**XceptionNet**（一种强大的CNN）在使用胸部X光图像进行肺炎分类中的应用。此任务使用公开可用的*Kaggle*数据集**(chest-xray-pneumonia)**进行，我们将演示使用TensorFlow框架在Python中的完整工作流程，解释如何使用XceptionNet进行肺炎检测。以下是需要执行的详细步骤列表：

1.  **设置Kaggle账户**：对于此问题，我们将使用来自**Kaggle**的公开数据集（一个供数据科学家和机器学习从业者访问广泛可用的公共数据集、参与竞赛、共享代码并在全球社区内协作的平台）。访问[https://www.kaggle.com/](https://www.kaggle.com/)并创建一个新账户（如果你还没有的话）。

2.  我们将使用*Google Colab*来演示Python代码，我们需要能够从Colab内部访问*Kaggle*公共数据集**chest-xray-pneumonia**。为此，我们将使用**kaggle公共API**。

3.  第一步是从你的个人资料中创建一个新的*令牌*，如下图所示。它将作为**kaggle.json**文件下载到你的本地机器。现在你需要将**.json**文件上传到*Google Colab*，以便能够使用*Kaggle API*。

![](img/17b0637b2571b87cf33e7a49631647a1_549_0.png)

4.  首先在*Google Colab*上创建一个新的笔记本（例如，**pneumonia_classification.ipynb**）。你可以使用**google.colab**模块中的**files.upload()**函数，将*Kaggle API令牌*（包含访问Kaggle数据集凭证的**kaggle.json**文件）从本地机器上传到*Google Colab*，如下代码片段所示：

```
# import function to upload files (upload kaggle.json)
from google.colab import files
# Upload Kaggle key
files.upload()
```

5.  如果你在Colab的笔记本中运行前面的命令，应该会打开一个“打开文件”对话框控件，你可以从中选择本地机器上正确路径的**json**文件，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_550_0.png)

**图9.16：** *将Kaggle json（令牌）上传到Google Colab*

6.  在Colab环境中安装**Kaggle CLI**（使用以下代码行，通过**pip**），这允许你直接从*Kaggle*下载数据集。**-q**标志以安静模式运行安装，意味着它不显示详细的安装日志。

```
!pip install -q Kaggle
```

7.  运行以下命令以：

    a. 使用以下shell命令创建一个隐藏的**.kaggle**目录来存储*Kaggle* API密钥：!mkdir ~/.kaggle。

    b. 使用以下shell命令将上传的**kaggle.json**文件复制到**.kaggle**目录：!cp kaggle.json ~/.kaggle/。

    c. 使用以下命令更改**kaggle.json**文件的权限，确保只有用户可读（安全措施）：!chmod 600 ~/.kaggle/kaggle.json

```
! mkdir ~/.kaggle
! cp kaggle.json ~/.kaggle/
! chmod 600 ~/.kaggle/kaggle.json
```

8.  在控制台中运行以下命令以：

    a. 使用*Kaggle CLI*下载胸部X光肺炎数据集。数据集ID **paultimothymooney/chest-xray-pneumonia**用于标识该数据集。

    b. 将下载的数据集解压到当前工作目录。它将创建一个文件夹**chest_xray**并在文件夹内解压**zip**文件（如下图所示）。这使得文件（X光图像）可供进一步处理。

![](img/17b0637b2571b87cf33e7a49631647a1_551_0.png)

要运行的命令如下：

```
!kaggle datasets download -d paultimothymooney/chest-xray-pneumonia
!unzip chest-xray-pneumonia.zip
```

9.  在Google Colab中使用以下*魔术*命令，确保环境使用**tensorflow 2.x**版本。如果需要，它会切换**tensorflow**版本，确保你使用的是**tensorflow 2.x**而不是像**tensorflow 1.x**这样的旧版本。此命令特定于Colab，有助于轻松管理**tensorflow**版本。

```
%tensorflow_version 2.x
```

10. 让我们使用以下代码片段导入所需的Python库、模块和函数：

```
import tensorflow as tf
from tensorflow import keras
from keras.preprocessing.image import img_to_array, array_to_img
from keras import backend as K
from sklearn.utils import class_weight
from sklearn.metrics import confusion_matrix

from PIL import Image
import cv2
import numpy as np
```

```
from IPython.display import display
import matplotlib.pyplot as plt
import matplotlib.cm as cm
import pathlib, gc
```

11. 定义以下常量，例如：

    a. **IMG_HEIGHT, IMG_WIDTH**：这些定义了每张胸部X光图像将被调整到的目标*高度*和*宽度*（150×150像素）。
    b. **BATCH_SIZE**：指定神经网络在单个步骤（或*批次*）中将处理的图像数量。较大的批次大小允许更多的并行计算，而较小的批次大小可以更节省内存。
    c. **RESCALE**：常量**1./255**用于将**uint8**转换为范围在[0,1]内的**float32**。

```
RESCALE    = 1./255
BATCH_SIZE = 64
IMG_HEIGHT, IMG_WIDTH = 150, 150
IMG_SHAPE  = (IMG_HEIGHT, IMG_WIDTH, 3)
TARGET_SIZE = (IMG_HEIGHT, IMG_WIDTH)
SHUFFLE_BUFFER_SIZE = 6000
```

12. 以下代码片段中定义的**reset_graph()**函数将用于重置当前**tensorflow**

## 13. 调用函数 **reset_graph()** 以确保在开始新的模型训练或推理之前环境是干净的，避免先前模型或图导致的内存泄漏和冲突。

```python
def reset_graph(model=None):
    if model:
        try:
            del model
        except:
            return False
    K.clear_session()
    gc.collect()
    return True

reset_graph()
```

## 14. 下一个代码片段设置目录，为训练深度学习模型做准备：

- a. **pathlib.Path** 用于定义训练、测试和验证数据集的文件路径。
- b. 数据集由三个子集组成：**train**、**test** 和 **validation**；每个子集位于 **chest_xray/** 目录中。这些路径稍后将用于加载图像。

## 15. 它还计算了数据集相关的统计信息（例如，**train_data_count**、**test_data_count**、**val_data_count**、**TOTAL_IMAGE_COUNT** 等）。

```python
root_dir = "./"
dataset_root_dir = r"chest_xray/"
# input dir
train_dir = pathlib.Path(dataset_root_dir + r"train")
test_dir = pathlib.Path(dataset_root_dir + r"test")
val_dir = pathlib.Path(dataset_root_dir + r"val")
# output dir
output_dir = root_dir + r"data/output/"
output_figures_dir = output_dir + "figures"

temp = root_dir
for d in output_figures_dir.split('/'):
    temp += d + "/"
    if not os.path.exists(temp):
        os.mkdir(temp)

train_data_count = len(list(train_dir.glob('*/*.jpeg')))
test_data_count = len(list(test_dir.glob('*/*.jpeg')))
val_data_count = len(list(val_dir.glob('*/*.jpeg')))

TOTAL_IMAGE_COUNT = train_data_count + test_data_count + val_data_count
STEPS_PER_EPOCH = np.ceil(TOTAL_IMAGE_COUNT/BATCH_SIZE)
```

## 16. 使用以下代码片段中定义的函数 **preprocess_image()** 预处理图像：

- a. **tf.image.decode_jpeg(img, channels=3)**：此函数将输入的 JPEG 编码图像文件解码为 3 通道（RGB）图像 *tensor*。
- b. **tf.image.resize(img, [IMG_HEIGHT, IMG_WIDTH])**：将图像调整为指定的 *高度* 和 *宽度*（本例中为 150×150）。
- c. **img /= 255.0**：将图像数据归一化到 0 到 1 之间的范围。图像像素值通常在 [0,255] 范围内，因此除以 255 将它们缩放到 [0,1] 范围，这有助于训练过程，因为神经网络在归一化数据上表现更好。

## 17. 使用函数 **load_image_train()** 和 **load_image_test()** 分别加载 *训练/测试* 图像和标签。

- a. 这些函数接受输入图像并返回预处理后的图像和相应的标签。
- b. **tf.io.read_file(file_path)**：从输入图像路径读取图像。
- c. 函数 **get_label()** 对 *肺炎* 类返回 1，对 *正常* 类返回 0。
- d. **tf.strings.split(file_path, '/')**：使用 '/' 作为分隔符将文件路径字符串拆分为组件。这用于根据文件所属的目录识别文件属于 **NORMAL** 还是 **PNEUMONIA** 类。

现在，请参考下一个代码片段：

```python
def preprocess_image(img):
    img = tf.image.decode_jpeg(img, channels=3)
    img = tf.image.resize(img, [IMG_HEIGHT, IMG_WIDTH])
    img /= 255.0 # Normalize to [0, 1] range
    return img

def get_label(file_path):
    parts = tf.strings.split(file_path, '/')
    return parts[-2] == CLASS_NAMES

def decode_img(img):
    img = tf.image.decode_jpeg(img, channels=3)
    img = tf.image.convert_image_dtype(img, tf.float32)
    return tf.image.resize(img, (IMG_HEIGHT, IMG_WIDTH),
                          method=tf.image.ResizeMethod.NEAREST_NEIGHBOR)

def load_image_train(file_path):
    label = get_label(file_path)
    img = tf.io.read_file(file_path)
    img = decode_img(img)
    return img, label

def load_image_test(file_path):
    label = get_label(file_path)
    img = tf.io.read_file(file_path)
    img = decode_img(img)
    return img, label
```

## 18. 使用以下代码片段创建 *训练* 批次：

- a. **tf.data.Dataset.list_files(str(train_dir/'*/*.jpeg'))**：从训练目录中找到的所有 JPEG 文件创建一个 **tensorflow** 数据集。路径包括 **/*.jpeg** 以确保它找到嵌套文件夹中的所有 JPEG 图像。
- b. **.map(load_image_label)**：将数据集中的每个文件路径映射到 **load_image_train()** 函数，该函数加载和预处理图像及其相应的标签。
- c. **.batch(BATCH_SIZE)**：将图像和标签分组为大小为 64 的批次（如前所定义）。这允许一次使用多个图像进行高效训练。

## 19. 此过程也对 *验证* 和 *测试* 数据集重复进行，如下一个代码片段所示：

```python
train_dir_ = str(train_dir/'*/*')
val_dir_ = str(val_dir/'*/*')
test_dir_ = str(test_dir/'*/*')

train_dataset = tf.data.Dataset.list_files(train_dir_)
train_dataset = train_dataset.shuffle(SHUFFLE_BUFFER_SIZE)
train_dataset = train_dataset.map(load_image_train,
                                num_parallel_calls=tf.data.experimental.AUTOTUNE)
train_dataset = train_dataset.batch(BATCH_SIZE)

val_dataset = tf.data.Dataset.list_files(val_dir_)
val_dataset = val_dataset.shuffle(SHUFFLE_BUFFER_SIZE)
val_dataset = val_dataset.map(load_image_test)
val_dataset = val_dataset.batch(val_data_count)

test_dataset = tf.data.Dataset.list_files(test_dir_)
test_dataset = test_dataset.shuffle(SHUFFLE_BUFFER_SIZE)
test_dataset = test_dataset.map(load_image_test)
test_dataset = test_dataset.batch(test_data_count)
train_dataset, val_dataset, test_dataset
```

现在，我们将使用流行的 *XceptionNet* 模型（在 *ImageNet* 上预训练），并通过训练其顶部添加层的参数来应用 *迁移学习*。**XceptionNet** 是一个基于 *深度可分离卷积* 的深度卷积神经网络，它提高了效率和性能，优于标准卷积。如图 9.18 所示（默认输入图像大小为 299×299×3，尽管这里我们将使用不同的输入形状），其结构包括：

- **入口流**：初始卷积层，后跟 *残差* 连接和 *可分离* 卷积，对输入进行下采样。
- **中间流**：一系列重复的 *深度可分离* 卷积块，每个块都有 *残差* 连接，专注于特征提取。
- **出口流**：最终的 *可分离* 卷积集，后跟 *全局平均池化* 和用于分类的全连接层。这种设计允许以更少的参数进行高效学习，同时保持高准确性。

请参考下图：

## XceptionNet 架构

![](img/17b0637b2571b87cf33e7a49631647a1_557_0.png)

参考：https://www.researchgate.net/figure/ception-architecture-35_fig4_350331747

**图 9.18：** *XceptionNet 架构*
**来源：** [https://www.researchgate.net/figure/ception-architecture-35_fig4_350331747](https://www.researchgate.net/figure/ception-architecture-35_fig4_350331747)

现在，让我们深入探讨我们的 Python 实现，以下是详细的代码分解：

## 1. 让我们使用下一个代码片段构建 **XceptionNet** 模型：

- a. 函数 **tf.keras.applications.Xception()** 加载预训练的 **XceptionNet** 模型，该模型已在 ImageNet 数据集上训练过。**include_top=False** 参数意味着排除最终分类层（**顶部**），因为我们要为肺炎分类添加自己的自定义层。
- b. **input_shape=(IMG_HEIGHT, IMG_WIDTH, 3)：** 指定图像的输入形状为 (150,150,3) —— 150×150 像素，3 个颜色通道（RGB）。
- c. **weights='imagenet'：** 使用在 **ImageNet** 数据集上预训练的权重。
- d. **base_model.trainable = False：** 冻结基础模型，意味着其预训练权重在训练期间不会更新。这允许网络使用从 ImageNet 预先学习的特征，同时我们只训练新添加的层。

## 2. 在神经网络顶部添加自定义层：

- a. 函数 **models.Sequential()** 创建一个顺序模型，意味着层按顺序一个接一个地堆叠。
- b. **base_model：** 预训练的 **XceptionNet** 模型是这个新模型的第一层。
- c. **layers.GlobalAveragePooling2D()：** 通过对该映射中的所有值求平均，将每个特征图缩减为单个数字。这减少了空间维度。并使网络能够专注于最重要的全局特征。

d. **layers.Dense(1, activation='sigmoid')**：添加一个具有1个输出神经元的全连接层（用于**二元分类**）。*sigmoid*激活函数用于生成0到1之间的概率值，其中接近0的值表示*正常*，接近1的值表示*肺炎*。

现在，请参考下一个代码片段：

```
inputs = tf.keras.Input(shape=IMG_SHAPE)
x = keras.applications.xception.Xception(
    input_tensor = inputs, # 将输入传递给input_tensor
    include_top = False,
    weights = 'imagenet'
)
x.trainable = False
```

```
# 使用x.output展平基础模型
x = tf.keras.layers.BatchNormalization()(x.output)
x = tf.keras.layers.Flatten()(x)
x = tf.keras.layers.Dense(2, activation='softmax')(x)

model = tf.keras.Model(inputs, x)
```

接下来，让我们使用下一个代码片段，在胸部X光片的*训练*数据集上训练这个模型，调整类别不平衡问题，并跟踪性能。请遵循以下步骤：

+   1. **设置学习率和优化器：**
    a. **INITIAL_LEARNING_RATE = 1e-4**：将学习率设置为0.0001。学习率控制模型权重相对于梯度的调整幅度。
    b. **optimizer = tf.keras.optimizers.Adam(learning_rate=INITIAL_LEARNING_RATE)**：初始化**Adam**优化器，这是一种自适应优化算法，根据动量和**均方根传播**（**RMSProp**是一种自适应优化算法，通过维护平方梯度的移动平均值来调整每个参数的学习率，以提高收敛稳定性）来调整学习率。它以最小的调优改善性能。

+   2. **定义损失函数和评估指标：**
   a. 使用更通用的*分类交叉熵*（使用**loss = 'categorical_crossentropy'**）作为**损失**函数，这适用于多类分类问题。你也可以使用'**binary_crossentropy**'，因为我们有一个二元分类问题（可以自行尝试）。
   b. 使用准确率（**metrics = ['accuracy']**）作为*训练*和*验证*期间的性能指标。

+   3. **编译模型：** 使用**model.compile()**编译模型，指定**损失**函数（**categorical_crossentropy**）、优化器（**Adam**）和评估指标（**accuracy**）。完成此步骤后，模型将准备好进行训练。

+   4. **计算类别权重：**
   a. 通过迭代**train_dataset**并找到概率最高的类别，提取与*最大预测概率*（使用**np.argmax()**）对应的类别标签。
   b. 使用**class_weight.compute_class_weight()**方法计算类别权重，以处理*类别不平衡*。**balanced**选项根据类别频率的倒数调整权重。
   c. 将计算出的类别权重转换为一个字典，将每个类别映射到其权重。

+   5. **训练模型：**
   a. 将初始轮数（**INITIAL_EPOCH**）设置为10，意味着模型将在数据集上进行10个完整的训练周期。
   b. 使用**model.fit()**开始训练模型，并使用以下函数参数：

+   i. **train_dataset**：用于拟合模型的训练数据。
ii. **class_weight = classweights**：用于处理*类别不平衡*的类别权重。
iii. **shuffle = True**：每个周期打乱训练数据集，以获得更好的泛化能力。
iv. **validation_data = val_dataset**：提供验证数据集用于性能评估。
v. **epochs = INITIAL_EPOCH**：训练模型的周期数。
vi. **verbose = 1**：在训练期间显示详细的进度。

6. **绘制学习曲线**：根据**model.fit()**返回的**history**对象，使用**plot_learning_curves(history)**绘制*训练*和*验证*的**准确率**和**损失**随**周期**变化的曲线，如下一个代码片段所示：

```
INITIAL_LEARNING_RATE = 1e-4
optimizer = tf.keras.optimizers.Adam(learning_rate=INITIAL_LEARNING_RATE)
loss = 'categorical_crossentropy'
metrics = ['accuracy']
model.compile(
    loss=loss,
    optimizer=optimizer,
    metrics=metrics
)

y_labels = np.argmax(next(iter(train_dataset))[1].numpy(), axis=1)
classweights = class_weight.compute_class_weight(
    class_weight = "balanced",
    classes = np.unique(y_labels),
    y = y_labels
)
classweights = dict(zip(np.unique(y_labels), classweights))

INITIAL_EPOCH = 10
history = model.fit(
    train_dataset,
    class_weight = classweights,
    shuffle = True,
    validation_data = val_dataset,
    epochs = INITIAL_EPOCH,
    verbose = 1
)

plot_learning_curves(history)
```

如果你运行前面的代码来训练模型，你应该会得到以下图表，显示*训练*和*验证***损失**如何下降，以及*训练*和*验证***准确率**在训练周期内如何变化：

![](img/17b0637b2571b87cf33e7a49631647a1_562_0.png)

**图 9.19：** *训练/验证损失和准确率随周期变化*

下一个代码片段评估模型在（保留的）*测试*数据集上的性能，计算**损失**和**准确率**，然后打印这些**指标**。它有助于评估模型对未见数据的泛化能力。同样，请遵循以下步骤：

+   1. **提取测试数据：** 使用**next(iter(test_dataset))**从测试数据集（**test_dataset**）中检索下一批数据，该数据集包含图像（**x_test**）及其对应的标签（**y_test**），这是一个Python*迭代器*（可以使用Python*生成器*进行惰性求值和高效的内存处理）。
2. 使用函数**model.evaluate()**在*测试*数据集上评估训练好的模型，该函数接受以下参数：
   i. **x_test.numpy()**, **y_test.numpy()**：测试图像和标签被转换为NumPy数组，然后传递给评估函数。
   ii. **verbose=0**：抑制评估过程的输出（静默模式）。如果设置为1，它将在评估期间显示一个进度条。该函数返回一个**列表（score）**，其中：

+   a. **score[0]**代表*测试*数据集上的**损失**（在这种情况下是*分类交叉熵*）。
b. **score[1]**代表*测试*数据集上的**准确率**。

现在，请参考下一个代码片段：

```
x_test, y_test = next(iter(test_dataset))
score = model.evaluate(x_test.numpy(), y_test.numpy(), verbose=0)
print('Model Loss: {}, Accuracy: {}'.format(score[0], score[1]))
```

如果你运行前面的代码片段，你应该会得到如下输出：

![](img/17b0637b2571b87cf33e7a49631647a1_563_0.png)

下一个代码片段对*测试*数据进行*预测*，提取*预测*和*真实*类别标签，并生成一个比较两者的*混淆矩阵*。它将矩阵作为图像文件保存在指定位置（**confusion_matrix_file**）。混淆矩阵通过展示每个类别的*真正例*、*假正例*、*真负例*和*假负例*，直观地显示了模型的性能。请遵循以下步骤：

+   1. **对测试数据进行预测：**
    a. 使用训练好的模型，通过函数**model.predict()**，对*测试*数据集（**x_test**）的类别标签进行*预测*。
    b. 将测试数据转换为NumPy数组（使用函数**numpy()**），以便输入模型。
    c. 输出**y_pred**将是一个包含每个类别概率的数组。

2. **提取预测的类别标签**：使用函数**np.argmax()**，沿给定轴提取最高概率的索引：

+   a. **axis=1**：沿列（**类别**）提取每张图像的最大值索引，
    b. 结果**y_pred_classes**是*测试*数据集中每张图像的*预测*类别标签。

3. **提取真实类别标签 y_true**：

```
from sklearn.metrics import confusion_matrix
y_pred = model.predict(x_test.numpy())
y_pred_classes = np.argmax(y_pred, axis = 1)
y_true = np.argmax(y_test.numpy(), axis = 1)
```

现在，使用函数**sklearn.metrics.confusion_matrix(y_true, y_pred)**或函数**sklearn.metrics.ConfusionMatrixDisplay(model, x_test, y_test)**来显示混淆矩阵，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_564_0.png)

## 结论

本章探讨了图像处理与计算机视觉在医学影像中的多样化应用，重点关注关键挑战与解决方案。内容涵盖DICOM和NIfTI等多种图像格式的处理、使用**matplotlib**、**visvis**和**vedo**等工具进行MRI扫描的3D可视化，以及利用**medpy**和**itk**等库应用滤波器与形态学操作。此外，还探索了高级技术，包括通过逆Radon变换进行CT重建、使用图切割分割脑部MRI图像，以及应用**XceptionNet**等深度学习模型进行疾病检测，重点阐述了这些技术对提升诊断准确性的深远影响。

## 问题

1.  将**DICOM**格式的医学图像转换为**NIfTI**格式（提示：使用dicom2nifti库）。
2.  使用可视化工具包（Python库vtk）加载并渲染以metaImage（.mhd）格式存储的全头部MRI扫描。可遵循以下步骤：
    i.  使用vtkMetaImageReader加载代表全头部MRI扫描的3D .mhd文件。
    ii. 使用体绘制（vtkGPUVolumeRayCastMapper）或切片（vtkImageReslice或vtkImageViewer2）进行体积渲染。
    iii. 在交互式窗口中显示3D图像，并设置合适的方位与灰度映射。

**提示：**

-   使用vtkRenderWindowInteractor实现交互功能。
-   应用vtkPiecewiseFunction和vtkColorTransferFunction来控制不透明度与灰度查找。

若对FullHead.mhd进行可视化，其渲染效果应如下所示：

![](img/17b0637b2571b87cf33e7a49631647a1_571_0.png)

图9.24：头部图像渲染

## 参考文献

1.  https://www.researchgate.net/publication/28359596_Interactive_Liver_Tumor_Segmentation_Using_Graph-cuts_and_Watershed
2.  https://github.com/mateuszbuda/brain-segmentation-pytorch/tree/master
3.  https://arxiv.org/pdf/1610.02391
4.  https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/inference_example_Prostate.md
5.  https://www.nature.com/articles/s41592-020-01008-z
6.  https://link.springer.com/chapter/10.1007/978-3-319-24574-4_28
7.  http://medicaldecathlon.com/
8.  https://ieeexplore.ieee.org/document/8099678
9.  https://www.youtube.com/watch?v=_eYIh7fxucM
10. https://www.youtube.com/watch?v=EzTsOSJRGwE

+   11. https://www.youtube.com/watch?v=hcqnEkfs6u8
12. https://www.youtube.com/watch?v=eCaXIPKz7yc
13. https://www.youtube.com/watch?v=bU-KxXNUQ80
14. https://github.com/divamgupta/image-segmentation-keras
15. https://www.youtube.com/watch?v=pFKARAl-wzA
16. https://www.youtube.com/watch?v=eW6LWmkigrc

## 加入我们的Discord空间

加入我们的Discord工作区，获取最新动态、优惠、全球科技热点、新发布内容以及与作者的交流会：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_572_0.png)

## 第10章
图像处理与计算机视觉在医学影像和遥感中的应用

### 引言

在本章中，我们将探讨计算机视觉技术在两个关键领域的高级应用：**医学影像**和**遥感**。我们继续探索用于医学影像的计算机视觉模型，通过使用最先进的深度学习模型来解决疾病检测和解剖结构分割等挑战。这些解决方案展示了计算机视觉如何辅助诊断和治疗规划。在遥感领域的计算机视觉和图像处理方面，我们首先关注使用**VGG-UNet**对**FloodNet**图像进行分割，以及对易发洪水区域的监测和管理。我们还研究了使用**Fastai的ResNet101**应用于**EuroSAT**数据集的土地覆盖分类问题，展示了如何利用卫星图像来理解和管理自然资源及环境变化。

通过这些示例，本章全面展示了现代图像处理和机器学习技术如何助力解决医疗保健和环境监测领域的现实世界问题。它强调了计算机视觉在从复杂图像数据集中提取可操作见解方面的关键作用，从而增强决策和规划能力。

### 结构

本章涵盖以下主题：

- 医学图像处理
- 遥感中的计算机视觉与图像处理

### 目标

学完本章后，你将能够应用深度学习和计算机视觉技术来解决医学影像和遥感领域的现实世界问题。你将理解U-Net、nnUNet、CovidNet和ResNet101等模型如何用于疾病检测、器官和肿瘤分割、环境监测以及土地覆盖分类等任务。通过使用TensorFlow、**pytorch**、**fastai**和**keras_segmentation**等库的实践示例，你将获得构建和评估图像分析流程的实用技能，这些流程有助于医疗诊断和自然资源管理。

## 医学图像处理

本章在*第9章，图像处理与计算机视觉在医学影像中的应用*的基础上，通过图像处理和计算机视觉的视角，进一步探索医学图像分析的高级技术。它深入探讨了最先进的语义分割方法，包括用于前列腺图像分割的**nnUNet**和用于检测脑肿瘤的**UNet**，重点介绍了这些模型如何有效地从复杂的医学扫描中提取临床相关的结构。此外，本章还探讨了深度学习应用，如**Covid-Net**用于在胸部X光片中识别**COVID-19**，展示了人工智能在现代诊断成像中的变革性作用。

## 使用Covid-Net和TensorFlow从X光片检测COVID-19

全球COVID-19大流行凸显了快速准确病毒检测的重要性，尤其是在医学影像领域。在可用的诊断工具中，**胸部X光片（CXR）**和**CT扫描**等放射影像在识别与COVID-19相关的肺部异常方面发挥了关键作用。利用深度学习模型，如专门为从医学影像中检测COVID-19而设计的卷积神经网络（**CNN**）**COVID-Net**，为自动化这一过程提供了强大的解决方案。

在本节中，我们将探讨如何使用预训练的COVID-Net模型从胸部CT扫描中检测COVID-19。以下代码示例展示了完整的工作流程：加载模型、预处理输入图像、运行推理以及使用Grad-CAM可视化结果。这为应用深度学习进行医学图像分类和解释模型输出以洞察决策过程提供了实用入门。涉及的关键步骤概述如下：

1.  **导入所需库**：让我们像往常一样，首先导入所需的库。请注意，这里我们将使用**tensorflow**版本**1.15**。我们将使用Google Colab进行实现，并使用GPU运行时以加快执行速度。创建一个新的笔记本。在Colab上复制粘贴并运行以下代码：

```
# run in google colab
import os
import cv2
import numpy as np
#!pip install tensorflow==1.15
import tensorflow as tf
import matplotlib.pyplot as plt
#!pip install gdown
```

2.  **下载数据集**：本示例中使用的数据集来自**Kaggle的COVIDx-CT**数据集。该数据集包含标记为**正常**、**（非COVID-19）肺炎**或**COVID-19**的CT扫描图像，使其成为训练和测试旨在从CT图像中检测COVID-19的模型的合适选择。可以使用**Kaggle CLI**下载该数据集，在控制台中运行以下命令：

```
! pip install kaggle
! mkdir ~/.kaggle
! cp kaggle.json ~/.kaggle/
! chmod 600 ~/.kaggle/kaggle.json
! kaggle datasets download hgunraj/covidxct
!unzip covidxct -d covidxct
%cd kaggle/input/covidxct/
! unzip val_COVIDx_CT-2A.txt.zip
% cd ../
```

该数据集由CT扫描图像和相应的标签组成，这些标签指示图像的类别。这种标记对于监督学习任务至关重要，模型在此任务中学习根据提供的真实标签对图像进行分类。

3.  **下载预训练模型**：为了节省时间和计算资源，我们使用一个名为**COVID-Net CT-2 S**的预训练模型。模型文件托管在Google Drive上，可以使用其各自的ID进行下载。

```
# Model name
MODEL_NAME = 'COVID-Net CT-2 S'
# Model location
MODEL_DIR = 'kaggle'
META_NAME = 'model.meta'
CKPT_NAME = 'model'
# Model IDs in Google Drive
MODEL_IDS = {
    'COVID-Net CT-2 L': (
        '1YQxVRYJ37nPSCtjUU9WWlXWRWYvZkKPl',
        '1EgelTN_fyku2m2fALqpJvfjkuQ7Wqqdg',
        '12BhWk_KiQ-hX--Qb7ASdPQTUOfOPccQE'),
    'COVID-Net CT-2 S': (
        '1zKTSxAhRrFhJxUnCcAf73WEZ7OcqvMre',
        '1CSYekjpU1qYXxuOkjL0fBuzBIkvFXAqw',
        '12uiQc5QePuqg2ErRF8llrL1vD9aFliiJ')
}
!gdown --id {MODEL_IDS[MODEL_NAME][0]}
!gdown --id {MODEL_IDS[MODEL_NAME][1]}
!gdown --id {MODEL_IDS[MODEL_NAME][2]}
```

这些文件包含在新图像上运行模型所需的*架构*、*检查点*（权重）和*元数据*。
我们将在此使用的预训练模型是**COVID-Net CT-2 S**，这是一个专为从胸部CT扫描中检测COVID-19和评估严重程度而设计的深度学习模型。它的功能如下：

1.  **COVID-19检测**：它对给定的CT扫描切片是否显示COVID-19感染迹象进行分类。
2.  **严重程度评估**：除了二元检测（COVID阳性或阴性）外，该模型还经过训练以估计感染的*严重程度*（例如，*轻度*、*中度*或*重度*），使其可用于临床分诊和监测疾病进展。
3.  **模型变体-S**：**CT-2 S**中的“S”指的是模型的*小型*变体，其架构更紧凑。它针对更快的推理和更低的计算成本进行了优化，使其适合在资源受限的环境中部署。**COVID-Net CT-2 S**是更广泛的**COVID-Net**计划的一部分，并在**COVIDx-CT**数据集上进行了训练，该数据集包含带有专家注释的CT扫描图像，标注了COVID-19的存在和严重程度。**COVID-Net CT-2**的关键组成部分是：

## 4. **加载模型**：要加载模型，需使用 **tensorflow** 的底层 API。模型保存为一个定义*计算图*的 *MetaGraph*（**.meta**）文件，以及一个包含训练好的*权重*的 *checkpoint*（**.ckpt**）文件。下一个代码片段中定义的函数 `load_graph()` 会创建一个新的 **tensorflow** *图*和*会话*，并使用 **import_meta_graph()** 从指定的 **.meta** 文件加载已保存模型的元图。它返回*图*、*会话*和*saver*对象以供后续使用。

以下代码片段中定义的 **create_session()** 函数设置并配置一个 **tensorflow** *会话*，以执行计算图。以下是代码的详细工作原理：

- a. **tf.ConfigProto()**：此行创建一个配置对象（**config**），允许自定义 TensorFlow 会话的各种设置。这些设置有助于控制 **tensorflow** 如何与 CPU、GPU、内存等系统资源交互。
- b. **config.gpu_options.allow_growth = True**：默认情况下，**tensorflow** 在启动会话时会分配所有可用的 GPU 内存。如果并非所有内存都需要，这有时会导致内存浪费。**allow_growth = True** 设置允许 TensorFlow 动态分配 GPU 内存，这意味着它只会分配模型所需的内存量，并在需要更多时逐渐增长。这确保了更好的 GPU 内存管理。
- c. **tf.Session(config=config)**：此行使用先前定义的配置创建一个 **tensorflow** 会话（**sess**）。**tensorflow** 中的会话用于运行计算图中定义的操作或计算（例如，加载数据、进行预测等）。会话是在可用硬件（CPU 或 GPU）上实际执行图中计算的组件。

> **注意：** 在 TensorFlow 1.x 中，会话对于在计算图中运行操作至关重要——例如加载数据、进行预测以及在可用硬件（CPU 或 GPU）上执行其他计算。然而，从 TensorFlow 2.x 开始，默认启用即时执行。这意味着计算在 Python 中被调用时立即执行，在大多数用例中无需显式管理会话。

> **重要提示：** 如果你正在运行此代码，请确保使用的是 TensorFlow 1.x，因为它依赖于手动会话处理，这与 TensorFlow 2.x 不兼容，除非进行修改。

会话对象（**sess**）被返回，允许代码的其他部分与此会话交互并使用它来运行 **tensorflow** 操作（例如*推理*或模型*训练*），如下一个代码片段所示：

```python
def load_graph(meta_file):
    graph = tf.Graph()
    with graph.as_default():
        # Create session and load model
        sess = create_session()
        # Load meta file
        print('Loading meta graph from ' + meta_file)
        saver = tf.train.import_meta_graph(meta_file,
                                           clear_devices=True)
    return graph, sess, saver
```

```python
def create_session():
    config = tf.ConfigProto()
    config.gpu_options.allow_growth = True
    sess = tf.Session(config=config)
    return sess
```

- d. 一旦从元图文件恢复了图，就使用函数 **load_ckpt()** 从检查点 **ckpt** 加载预训练权重：

```python
def load_ckpt(ckpt, sess, saver):
    # Load weights
    if ckpt is not None:
        print('Loading weights from ' + ckpt)
        saver.restore(sess, ckpt)
```

- e. 以下代码片段定义了在*预训练* COVID-19 检测模型上运行*推理*所需的*数据*和关键*张量变量*的位置：

```python
# Data location
IMAGE_DIR = 'kaggle/input/covidxct/2A_images'
LABEL_FILE = 'kaggle/input/covidxct/val_COVIDx_CT-2A.txt'
# Tensor names
IMAGE_INPUT_TENSOR = 'Placeholder:0'
TRAINING_PH_TENSOR = 'is_training:0'
FINAL_CONV_TENSOR = 'resnet_model/block_layer4:0'
CLASS_PRED_TENSOR = 'ArgMax:0'
CLASS_PROB_TENSOR = 'softmax_tensor:0'
LOGITS_TENSOR = 'resnet_model/final_dense:0'
# Class names, in order of index
CLASS_NAMES = ('Normal', 'Pneumonia', 'COVID-19')
```

- f. 下一个代码片段创建模型元图和检查点文件的完整路径，从元图文件（**meta_file**）加载 TensorFlow 图和会话（**sess**），并从检查点（**ckpt**）恢复模型的权重：

```python
# Create full paths
meta_file = os.path.join(MODEL_DIR, META_NAME)
ckpt = os.path.join(MODEL_DIR, CKPT_NAME)
# Load metagraph and create session
graph, sess, saver = load_graph(meta_file)
# Load checkpoint
with graph.as_default():
    load_ckpt(ckpt, sess, saver)
```

此过程恢复了完整的模型，现在可以用于推理。

## 5. **预处理 CT 图像：** 在将图像输入模型之前，需要进行预处理。CT 扫描图像是灰度的，需要调整为模型预期的输入尺寸（例如，512×512 像素）。应用边界框以使模型专注于特定的感兴趣区域。

```python
def load_and_preprocess(image_file, bbox=None, width=512,
                       height=512):
    # Load and crop image
    image = cv2.imread(image_file, cv2.IMREAD_GRAYSCALE)
    if bbox is not None:
        image = image[bbox[1]:bbox[3], bbox[0]:bbox[2]]
    image = cv2.resize(image, (width, height), cv2.INTER_CUBIC)
    # Convert to float in range [0, 1] and stack to 3-channel
    image = image.astype(np.float32) / 255.0
    image = np.expand_dims(np.stack((image, image, image),
                                   axis=-1), axis=0)
    return image
```

## 6. **load_labels()** 函数负责从标签文件加载图像文件名、其关联的类别标签和边界框。此信息随后用于代码后续部分的模型推理和可视化。以下是该函数工作原理的分解：

- a. 函数接受一个参数 **label_file**，这是一个文本文件的路径，包含图像的标签、类别和边界框。
- b. 它返回三个列表：
    - i. **fnames:** 图像文件名列表。
    - ii. **classes:** 每个图像对应的类别标签列表。
    - iii. **bboxes:** 每个图像的边界框列表。

```python
def load_labels(label_file):
    fnames, classes, bboxes = [], [], []
    with open(label_file, 'r') as f:
        for line in f.readlines():
            fname, cls, xmin, ymin, xmax, ymax = \
                line.strip('\n').split()
            fnames.append(fname)
            classes.append(int(cls))
            bboxes.append((int(xmin), int(ymin),
                int(xmax), int(ymax)))
    return fnames, classes, bboxes
```

## 7. 使用以下代码行从数据集中选择第一张图像，检索相应的类别标签（**cls**）和边界框（**bbox**），并预处理图像。然后从标签文件（**LABEL_FILE**）加载图像文件名、类别和边界框。

```python
idx = 0
image_file = os.path.join(IMAGE_DIR, filenames[idx])
cls, bbox = classes[idx], bboxes[idx]
image = load_and_preprocess(image_file, bbox)
filenames, classes, bboxes = load_labels(LABEL_FILE)
```

## 8. **运行推理：** 一旦模型加载完毕且图像预处理完成，我们就可以运行*推理*并使用 *Grad-CAM* 可视化结果，Grad-CAM 会突出显示图像中模型认为对其*分类**重要*的区域。
**run_inference()** 函数负责使用在 **tensorflow** 会话中加载的预训练模型对一张或多张图像执行推理。它以批处理方式处理图像，将它们输入模型，并返回*预测的*类别*标签*及其相应的*置信度分数*，如下一个代码片段所示：

```python
def run_inference(graph, sess, images, batch_size=1):

    # Create feed dict
    feed_dict = {TRAINING_PH_TENSOR: False}
    # Run inference
    with graph.as_default():
        classes, confidences = [], []
        num_batches = int(np.ceil(images.shape[0]/batch_size))
        for i in range(num_batches):
            # Get batch and add it to the feed dict
            feed_dict[IMAGE_INPUT_TENSOR] = \
                images[i*batch_size:(i + 1)*batch_size, ...]
```

## 将图像输入模型进行预测
preds, probs = sess.run([CLASS_PRED_TENSOR, CLASS_PROB_TENSOR], feed_dict=feed_dict)

## 将结果添加到列表中
classes.append(preds)
confidences.append(probs)

classes = np.concatenate(classes, axis=0)
confidences = np.concatenate(confidences, axis=0)
return classes, confidences

9.  **Grad-CAM 概述：** Grad-CAM 是一种技术，有助于可视化图像中对模型决策过程影响最大的区域。这在医学影像中特别有用，因为它可以揭示模型是否关注临床相关区域（例如，受 COVID-19 影响的区域），并提供模型为何将图像分类为 COVID-19 *阳性*的见解。下一个代码片段中定义的 **make_gradcam_graph()** 函数通过添加操作来计算预测类别分数相对于最后一个卷积层特征图的梯度，从而增强现有的 TensorFlow 图：

```python
def make_gradcam_graph(graph):
    with graph.as_default():
        # Get required tensors
        final_conv = graph.get_tensor_by_name(FINAL_CONV_TENSOR)
        logits = graph.get_tensor_by_name(LOGITS_TENSOR)
        preds = graph.get_tensor_by_name(CLASS_PRED_TENSOR)
        # Get gradient
        top_class_logits = logits[0, preds[0]]
        grads = tf.gradients(top_class_logits, final_conv)[0]
        # Compute per-channel average gradient
        pooled_grads = tf.reduce_mean(grads, axis=(0, 1, 2))
    return final_conv, pooled_grads
```

10. **生成 Grad-CAM 热力图：** 让我们使用梯度和卷积层激活来计算 Grad-CAM 热力图。热力图突出了图像中对模型决策过程影响最大的区域。

    以下代码块中定义的函数 **run_gradcam()** 为给定的输入图像生成 Grad-CAM 热力图——使用最后一个卷积层（**final_conv**）的激活（用于确定模型关注图像的哪些部分）——梯度值（**pooled_grads**，相对于预测类别计算得出，用于衡量最后一个卷积层中每个通道的重要性）——在运行模型及其计算的 **tensorflow** 会话（**sess**）之上：

```python
def run_gradcam(final_conv, pooled_grads, sess, image):
    with graph.as_default():
        final_conv_out, pooled_grads_out, class_pred, class_prob = sess.run(
            [final_conv, pooled_grads, CLASS_PRED_TENSOR, CLASS_PROB_TENSOR],
            feed_dict={IMAGE_INPUT_TENSOR: image, TRAINING_PH_TENSOR: False})
        final_conv_out = final_conv_out[0]
        class_pred = class_pred[0]
        class_prob = class_prob[0, class_pred]
        # Compute heatmap as gradient-weighted mean of activations
        for i in range(pooled_grads_out.shape[0]):
            final_conv_out[..., i] *= pooled_grads_out[i]
        heatmap = np.mean(final_conv_out, axis=-1)
        # Convert to [0, 1] range
        heatmap = np.maximum(heatmap, 0)/np.max(heatmap)
        # Resize to image dimensions
        heatmap = cv2.resize(heatmap, (image.shape[2], image.shape[1]))
        return heatmap, class_pred, class_prob
```

11. 以下代码片段首先设置 **Grad-CAM** 所需的元素，提取最后一个卷积层并计算梯度，然后在输入图像上运行 Grad-CAM，生成一个显示分类重要区域的 **热力图**，以及 *预测类别*（**class_pred**）及其 *置信度分数*（**class_prob**）：

```python
final_conv, pooled_grads = make_gradcam_graph(graph)
heatmap, class_pred, class_prob = run_gradcam(final_conv, pooled_grads, sess, image)
```

12. **可视化预测结果**：获得 **热力图** 后，我们可以将其叠加在原始 CT 扫描图像上，如下方代码片段所示：

```python
# Show image
fig, ax = plt.subplots(1, 2, figsize=(9, 5))
plt.subplots_adjust(0,0,1,0.9,0.05,0.05)
plt.subplots_adjust(hspace=0.01)
ax[0].imshow(image[0]), ax[0].axis('off')
ax[0].set_title('input CT image', size=10)
ax[1].imshow(image[0]), ax[1].axis('off')
ax[1].set_title('Covid-Net CT classification', size=10)
ax[1].imshow(heatmap, cmap='jet', alpha=0.4)
plt.suptitle('Predicted Class: {} ({:.3f} confidence), True Class: '
             '{}'.format(CLASS_NAMES[class_pred], class_prob, CLASS_NAMES[cls]), size=12)
```

```python
print('**DISCLAIMER**')
print('Do not use this prediction for self-diagnosis. '
      'You should check with your local authorities for '
      'the latest advice on seeking medical assistance.')
plt.show()
```

如果您运行前面的代码片段，您应该会得到一个类似于下图的图形。这将使医疗专业人员能够解释模型的决策，并验证高亮区域是否对应于实际的 COVID-19 异常。

![](img/17b0637b2571b87cf33e7a49631647a1_585_0.png)

**图 10.1：** *使用 Covid-Net 进行 CT 图像分类并叠加类别激活图*

## 使用 nnUNet 和 Medical Decathlon 数据集进行前列腺图像分割

前列腺癌是全球影响男性最常见的恶性肿瘤之一。在医学图像中准确分割前列腺对于有效的诊断、治疗计划和监测至关重要。深度学习模型，特别是卷积神经网络（CNN），在医学图像分割任务中已展现出显著的成功。本节探讨 **nnUNet**（一个强大且灵活的生物医学图像分割框架）在使用 **Medical Decathlon** 数据集进行前列腺图像分割任务中的应用。

**nnUNet** 框架（如 *图 10.2* 所示）利用 **U-Net** 架构，该架构由一个 *编码器-解码器* 结构组成。编码器通过下采样捕获 *上下文*，而解码器通过上采样实现精确的 *定位*。请参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_586_0.png)

*图 10.2：nnU-Net 架构*

**来源：** https://www.researchgate.net/figure/figure-supplement-1-Diagram-of-the-nnU-net-architecture-used-for-HiippUnfold-This-119_fig2_366312394

**Medical Decathlon** 数据集包含各种医学成像任务，包括前列腺分割。它提供了多样化的标注数据集，适用于训练和验证机器学习模型。对于前列腺分割，该数据集包括 *多模态 MRI 扫描*，可捕获有关前列腺解剖结构的详细信息。

现在让我们探索如何使用预训练的 **nnUNet** 模型进行前列腺图像分割，使用 **nnunet** 库。使用 Google Colab 运行此示例（创建一个新笔记本并复制粘贴代码）。按照给定的步骤操作：

1.  首先导入必要的库。这里使用 **nibabel** 库来加载和保存 **NIfTI** 图像，**glob** 有助于检索文件路径，**matplotlib** 用于可视化，**skimage.color** 辅助将标签图像转换为 RGB 格式。如果尚未安装，请使用 **pip** 安装 **nnunet** 库。

```python
# run in colab
#! pip install nnunet
import nibabel as nib
from glob import glob
from skimage import color
import matplotlib.pylab as plt
```

2.  从 **Medical Decathlon** 数据集（如 *图 10.3* 所示）复制前列腺数据集（**Task05_Prostate.tar**），该数据集通过以下（*Google Drive*）链接共享：[https://drive.google.com/drive/folders/1HqEgzS8BV2c7xYNrZdEAnrHk7osJJ-2](https://drive.google.com/drive/folders/1HqEgzS8BV2c7xYNrZdEAnrHk7osJJ-2)，将其复制到您的 Google Drive 并重命名为 **Task05_Prostate.tar**：

![](img/17b0637b2571b87cf33e7a49631647a1_588_0.png)

**图 10.3：** 从 Google Drive 复制前列腺（Medical Decathlon）数据集

3.  **挂载** Google Drive 到 Google Colab 环境，以便从 Colab 访问前列腺数据集，运行以下代码片段：

```python
from google.colab import drive
drive.mount('/content/drive/')
```

4.  从存储在 Google Drive 上的 **.tar** 文件中提取前列腺分割数据集的内容：

```bash
!tar xvf drive/MyDrive/Task05_Prostate.tar
```

5.  **nnUNet 命令**：在 shell 上逐一运行以下命令，说明如下：

    a. **nnUNet_convert_decathlon_task**：将前列腺数据集转换为 **nnUNet** 格式。
    b. **nnUNet_download_pretrained_model**：下载专门为 *前列腺分割* *微调* 过的预训练模型。
    c. **nnUNet_print_pretrained_model_info**：打印有关下载的预训练模型的详细信息。
    d. **nnUNet_predict**：使用指定的模型对 *测试* 图像运行 *推理*，并将分割后的图像输出到指定目录（**output_dir**，由 **-o** 开关指定）。

```bash
!nnUNet_convert_decathlon_task -i Task05_Prostate
!nnUNet_download_pretrained_model Task005_Prostate
!nnUNet_print_pretrained_model_info Task005_Prostate
```

## 使用PyTorch的U-Net进行脑肿瘤的二元语义分割

医学影像中的*二元语义分割*，特别是在脑部图像中，对于诊断和理解各种神经系统疾病（如肿瘤、病变和其他异常）起着至关重要的作用。此过程涉及将图像中的每个像素分类为两类之一：*感兴趣区域*（例如，*肿瘤*）或*背景*。本章探讨了脑部成像中二元语义分割的方法、挑战和应用，深入介绍了最新的技术进展和实用的Python代码示例。

### U-Net：一种卷积神经网络

如前所述，CNN是大多数图像处理任务的支柱。在二元语义分割中，CNN可以被调整以对图像中的每个像素进行分类。**U-Net**是一种专门为医学图像分割设计的CNN，在该领域已显示出显著的成功。

### U-Net架构

U-Net的架构是对称的，包含一个用于捕获上下文的收缩路径和一个用于精确定位的对称扩展路径。这种设计对于医学图像分割任务特别有效。以下是关键组件：

- U-Net模型在**编码**和**解码**路径中包含四个级别的块。
- **编码**路径中的每个块包含两个带有**批归一化**和**ReLU**激活（**修正线性单元**，神经网络中定义为 $f(x) = max(0, x)$ 的激活函数）的*卷积*层，后接一个*最大池化*层。
- 在**解码**路径中，*上卷积*层取代了*最大池化*。滤波器的数量在块中逐步增加：32、64、128和256个滤波器，而瓶颈层使用512个滤波器。
- **跳跃连接**：将*编码*层与其对应的*解码*层连接起来，以保留空间信息。
- 输入是一个3通道的脑部**MRI**（**磁共振成像**）切片，代表增强前、**FLAIR**（**液体衰减反转恢复**）和增强后序列。
- 输出是一个单通道概率**图**，用于识别异常区域，可以使用阈值技术将其转换为二元分割掩码，如下图所示：

![](img/17b0637b2571b87cf33e7a49631647a1_592_0.png)

**图 10.5：** U-Net架构

以下Python代码演示了使用**pytorch hub**中的预训练U-Net模型对脑部MRI图像进行脑肿瘤分割（您可以从*kaggle*的*脑部MRI分割数据集*下载图像：[https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation)），展示了如何将深度学习应用于从医学扫描中提取肿瘤区域。让我们分解涉及的关键步骤：

1. **加载预训练的U-Net模型：**
   这里，**torch.hub.load()**函数从一个仓库加载预训练的**U-Net**模型。U-Net架构广泛用于医学图像分割，特别是像脑肿瘤分割这样的任务。该模型的参数如下：
   a. **in_channels=3**：输入由3个通道组成，对应于RGB图像。
   b. **out_channels=1**：输出将具有单个通道，其中包含*肿瘤*的*概率图*（概率较高的区域对应于异常组织）。
   c. **init_features=32**：这是第一层中使用的*卷积滤波器*的数量。在U-Net模型的每个下采样阶段，滤波器的数量会加倍。
   d. **pretrained=True**：这表明模型已经*预训练*，意味着权重已经使用相关数据集进行了优化，使其无需进一步训练即可产生准确的预测。

2. **预处理输入图像**：在将MRI图像输入预训练的U-Net模型进行脑肿瘤分割之前，必须对输入进行预处理，使其符合模型的要求。这涉及加载、转换和格式化图像，解释如下：
   a. **加载图像**：使用**PIL**库从文件系统加载MRI图像，并转换为RGB格式（使用函数**convert('RGB')**），确保其匹配模型预期的输入（3个通道）。
   b. **预处理**：使用**transforms.ToTensor()**将输入图像转换为张量，该函数将像素值归一化到[0,1]范围。这是必要的，因为神经网络期望输入图像为值在归一化范围内的张量。
   c. **批处理输入**：将图像转换为张量后，**unsqueeze(0)**函数添加一个*批次*维度。这是因为PyTorch中的模型期望输入形状为**[batch_size, channels, height, width]**。

3. **处理GPU加速**：如果GPU可用，输入图像张量和模型都会使用**to('cuda')**移动到GPU。这允许更快的计算，利用GPU加速进行*推理*过程中的*前向传播*。

4. **执行推理（分割）**：一旦MRI切片被预处理且模型准备就绪，我们进入推理步骤以获得肿瘤分割。在此阶段，模型用于*预测*图像中肿瘤区域的存在，而不更新任何权重。关键步骤如下：
   a. **禁用梯度**：**torch.no_grad()**上下文确保在*推理*期间*不计算梯度*。这减少了内存消耗并加快了过程，因为*预测*不需要梯度计算。
   b. **模型预测**：模型接收输入*批次*并执行*前向传播*，生成输出，即表示*概率图*的单通道图像。输出中的值在0到1之间，其中较高的值表示MRI切片中该区域存在肿瘤的*可能性*更高。

5. **后处理输出**：从模型获得原始预测后，需要进行后处理以将其转换为可用且视觉可解释的格式。以下步骤概述了如何规范化、二值化输出，并准备与输入图像并排可视化：

```
!nnUNet_predict -i
$nnUNet_raw_data_base/nnUNet_raw_data/Task005_Prostate/imagesTs/ -o
output_dir -t 5 -m 3d_fullres
```

6. 使用**glob**函数从各自的目录（**Task05_Prostate/imagesTs/**和**output_dir**）收集原始*输入测试*图像和*分割*输出图像的路径。

7. 使用函数**nibabel.load()**加载*测试*图像及其对应的*分割*输出。

8. 创建一个图形来显示图像。原始前列腺MRI切片使用**bone colormap**显示，这增强了骨骼结构的对比度。

9. 使用**skimage.color**模块中的**label2rgb()**函数可视化分割输出图像。此函数为不同标记的区域分配不同的颜色（例如，红色、蓝色和绿色），以便在原始图像的背景下清晰可视化。**alpha**参数控制叠加层的透明度，如下一个代码片段所示：

```
nifiles = glob('Task05_Prostate/imagesTs/*.nii.gz')
nifiles_seg = glob('output_dir/*.nii.gz')
i, j = 1, 10
nifti = nib.load(nifiles[i]).get_fdata()
nifti_seg = nib.load(nifiles_seg[i]).get_fdata()
plt.figure(figsize=(20,7))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
plt.subplot(131), plt.imshow(nifti[...,j,0], cmap='bone')
plt.axis('off')
plt.title('Prostate input 0', size=20)
plt.subplot(132), plt.imshow(nifti[...,j,1], cmap='bone')
plt.axis('off')
plt.title('Prostate input 1', size=20)
plt.subplot(133)
plt.imshow(color.label2rgb(nifti_seg[...,j], \n                           nifti[...,j,0] / nifti[...,j,0].max(), \n                           colors=[(255,0,0),(0,0,255),(0,255,0)], \n                           alpha=0.01, bg_label=0, bg_color=None))
plt.axis('off'), plt.title('Segmented output with UNet', size=20)
plt.show()
```

如果您运行前面的代码片段，您应该会得到如下图所示的图形，左侧显示输入图像通道（0和1），右侧显示叠加的输出彩色编码分割标签，并排显示：

![](img/17b0637b2571b87cf33e7a49631647a1_590_0.png)

**图 10.4：** *使用U-Net进行语义分割*

## 归一化输入图像
输入图像被转换为NumPy数组，并通过将所有像素值除以最大像素值进行归一化。这确保了像素值范围在0到1之间。

## 转换预测掩码
模型的输出是单通道概率图。函数**torch.round()**用于将输出值四舍五入为0或1，从而将*概率图*转换为*二值掩码*（1表示*肿瘤*区域，0代表*正常*组织）。

**函数.squeeze()**从输出张量中移除不必要的维度。

结果使用**.cpu().numpy()**转换为NumPy数组，该操作首先将数据移回CPU（如果它在GPU上）。

## 为预测掩码着色
来自**skimage.color**的**gray2rgb()**函数将灰度单通道掩码转换为3通道掩码，以便更好地可视化，其中肿瘤区域可以用不同的颜色显示。

## 存储结果
最后，归一化的输入图像和预测的二值掩码分别存储在**inputs**和**pred_masks**列表中。这些列表用于存储目录**images/brain_mri/*.tif**中所有图像的结果，从而允许对多个MRI切片进行批量处理。

```python
import torch
import numpy as np
from PIL import Image
from torchvision import transforms
from glob import glob
from skimage.color import gray2rgb

model = torch.hub.load('mateuszwbuda/brain-segmentation-pytorch',
                       'unet', in_channels=3, out_channels=1,
                       init_features=32, pretrained=True)

inputs, pred_masks = [], []
for f in glob('images/brain_mri/*.tif'):
    input_image = Image.open(f).convert('RGB')
    preprocess = transforms.Compose([
        transforms.ToTensor(),
        transforms.Normalize,
    ])
    input_tensor = preprocess(input_image)
    input_batch = input_tensor.unsqueeze(0)

    if torch.cuda.is_available():
        input_batch = input_batch.to('cuda')
        model = model.to('cuda')
    with torch.no_grad():
        output = model(input_batch)

    in_img = np.array(input_image)
    in_img = in_img / in_img.max()
    pred_mask = gray2rgb(torch.round(output[0]).squeeze()
                         .cpu().numpy())

    inputs.append(in_img)
    pred_masks.append(pred_mask)
```

遍历此处获得的输入图像和预测掩码列表，使用以下代码片段显示图像（其中4张）及其预测的（二值）肿瘤掩码，以获得类似*图10.6*的图形：

```python
import matplotlib.pylab as plt

plt.figure(figsize=(10,5))
for i in range(len(inputs)):
    plt.subplot(2,4,i+1), plt.imshow(inputs[i]), plt.axis('off')
    plt.subplot(2,4,i+5), plt.imshow(pred_masks[i]), plt.axis('off')
plt.suptitle('brain images and predicted tumor masks', size=15)
plt.tight_layout()
plt.show()
```

如果运行前面的代码片段，你应该会得到如下图形：

![使用预训练U-Net模型预测脑肿瘤掩码](img/17b0637b2571b87cf33e7a49631647a1_597_0.png)

**图10.6：** 使用预训练U-Net模型预测脑肿瘤掩码

# 遥感中的计算机视觉与图像处理

遥感，即通过卫星或航空影像收集地球表面信息，已成为环境监测（例如，森林砍伐、荒漠化以及气候变化对冰川和冰盖的影响）、农业（如作物监测、土壤特性分析和水资源管理）、城市规划（例如，提供详细的土地利用和土地覆盖图、监测城市扩张和评估基础设施发展）、灾害管理（即预警系统、损害评估、规划恢复工作等）以及许多其他领域的关键工具。图像处理在增强、解释和分析遥感数据方面发挥着关键作用，能够为各种应用提取有价值的信息。利用现代计算机视觉和图像处理技术，极大地增强了大规模解释和分析遥感数据的能力。

在本节中，我们将探讨计算机视觉在遥感中的三个关键应用：

- **使用keras_segmentation库的VGG-UNet对FloodNet图像进行分割：** FloodNet是一个专注于洪水事件检测和分割的数据集。我们将使用VGG-UNet架构，将VGG16作为特征提取器与U-Net解码器结合，对洪水影响区域进行像素级分割。
- **使用Fastai ResNet101和EuroSAT数据集进行土地覆盖分类：** EuroSAT数据集包含按不同土地覆盖类别标注的卫星图像。使用**Fastai**库，我们将采用基于ResNet101的模型，以高精度对这些土地覆盖类型进行分类。
- **使用Fastai和Weights & Biases以及FloodNet数据集进行卫星图像分割：** 我们将再次使用FloodNet数据集，通过**Fastai**对卫星图像进行语义分割。此外，我们将集成**Weights & Biases (wandb)**，以无缝跟踪训练指标、可视化模型性能并监控随时间变化的进展，从而改进实验管理。

## 使用keras_segmentation库的VGG-UNet对FloodNet图像进行分割

洪水检测是遥感中的一项关键任务，特别是在灾害管理、城市规划和预警系统中。语义分割，即对图像进行像素级分类，在从卫星图像中识别洪水影响区域方面发挥着至关重要的作用。本节介绍了一种基于深度学习的方法，使用**VGG-UNet**模型和**FloodNet**数据集进行洪水分割。该模型利用VGG-16主干网络（作为编码器）和U-Net风格解码器的组合，执行精确的洪水区域分割。

如前所述，*语义分割*指的是将图像中的每个像素分类为几个预定义类别之一的任务。从数学上讲，语义分割可以表述为像素级的多分类问题。给定输入图像 $I \in R^{H \times W \times C}$，其中 $H$ 是高度，$W$ 是宽度，$C$ 是通道数（例如，RGB），目标是预测一个分割掩码 $M \in R^{H \times W \times K}$，其中 $K$ 是类别数（例如，在二值分割情况下为*被淹没*和*未被淹没*）。

## VGG-UNet架构

VGG-UNet是一种混合架构（如*图10.7*所示），它将VGG-16卷积神经网络与U-Net架构相结合：

- VGG-16通过应用一系列卷积层充当特征提取器（*编码器*），在增加特征深度的同时降低空间分辨率。
- U-Net *解码器*使用*转置卷积*将这些特征*上采样*回原始分辨率，从而允许*像素级分类*。U-Net的核心思想是通过结合来自早期层的低级特征和来自更深层的高级特征来实现精确定位。这是通过使用*跳跃连接*实现的，该连接将*编码器*和*解码器*路径中对应的特征图进行拼接。
- 该架构适用于分割任务，特别是医学成像和遥感。其成功在于结合了来自深层的语义信息和来自浅层的空间信息。

参考下图：

![使用VGG-UNet编码器解码器进行语义分割的示意图](img/17b0637b2571b87cf33e7a49631647a1_600_0.png)

**图10.7：** *使用VGG-UNet编码器解码器进行语义分割的示意图*
**来源：** [https://www.researchgate.net/figure/Block-diagram-of-implemented-VGG-UNet_fig1_363529612](https://www.researchgate.net/figure/Block-diagram-of-implemented-VGG-UNet_fig1_363529612)

## FloodNet数据集

FloodNet数据集包含航空图像及其对应的分割掩码，标注了以下10个语义类别：

- 背景
- 建筑物被淹没
- 建筑物未被淹没
- 道路被淹没
- 道路未被淹没
- 水体
- 树木
- 车辆
- 水池
- 草地

它专为*EarthVision 2021*挑战赛设计，并提供这是一个应用深度学习模型进行洪水检测的独特机会。数据集被划分为*训练*集和*测试*集，图像在实验中被调整为512×512像素。现在，让我们演示如何使用**keras_segmentation**库（如果尚未安装，请使用**pip**安装）中的VGG-UNet模型对FloodNet图像进行分割。以下代码需要在Google Colab中运行；它展示了从数据集准备到分割结果的整个流程。以下是您需要遵循的步骤：

1.  首先，从以下Google云端硬盘链接获取公开可用的数据集**FloodNet Challenge @ EARTHVISION 2021 - Track 1**：[https://drive.google.com/drive/folders/1sZZMJkbqJNbHgebKvHzcXYZHJd6ss4tH](https://drive.google.com/drive/folders/1sZZMJkbqJNbHgebKvHzcXYZHJd6ss4tH)（复制到您的Google云端硬盘）
2.  将您的Google云端硬盘映射到您的Google Colab环境，并访问数据集，如前所述。
3.  使用以下代码片段中定义的函数**resize_and_save()**，将FloodNet数据集中（对应不同类别标签的）*训练*和*测试*图像调整为512×512的大小，并以训练模型所需的格式将它们本地保存在Google Colab环境中：

```python
# run in colab
import numpy as np
import matplotlib.pylab as plt
from skimage.io import imread
from skimage.color import label2rgb
import os
#!pip install keras_segmentation
from keras_segmentation.models.unet import vgg_unet

RESIZE = (512,512)
temp_root="/content/drive/MyDrive/FloodNet Challenge @ EARTHVISION 2021 - Track 1"
local_root = "/content/512_Images"

def resize_and_save(path, resize=RESIZE, samples='all'):
    if len(os.listdir(os.path.join(local_root, path))) == 0:
        print(f"{path} --> Saving...\n")
        if samples == 'all':
            samples = len(os.listdir(os.path.join(temp_root, path)))
        for img_name in tqdm(os.listdir(os.path.join(temp_root, path))[:samples]):
            img = cv2.imread(os.path.join(temp_root, path, img_name))
            img = cv2.resize(img, RESIZE)
            cv2.imwrite(os.path.join(local_root, path, img_name), img)
    else:
        print(f"{path} --> images are already saved")

os.makedirs("/content/512_Images/Train/Labeled/Flooded/image", exist_ok=True)
os.makedirs("/content/512_Images/Train/Labeled/Non-Flooded/image", exist_ok=True)
os.makedirs("/content/512_Images/Train/Labeled/Flooded/mask", exist_ok=True)
os.makedirs("/content/512_Images/Train/Labeled/Non-Flooded/mask", exist_ok=True)
os.makedirs("/content/512_Images/Train/Unlabeled/image", exist_ok=True)
os.makedirs("/content/512_Images/Test/image", exist_ok=True)
resize_and_save("Train/Labeled/Flooded/image")
resize_and_save("Train/Labeled/Non-Flooded/image")
resize_and_save("Train/Labeled/Flooded/mask")
resize_and_save("Train/Labeled/Non-Flooded/mask")
resize_and_save("Train/Unlabeled/image")
resize_and_save("Test/image")
```

4.  初始化具有10个类别的VGG-UNet模型，这些类别对应于不同类型的洪水和非洪水区域，输入图像大小为512×512。
5.  在标注图像上*训练*模型5个周期（可选地将训练数据集划分为*训练*集和*验证*集，在训练时使用*验证*集进行*模型评估*），如以下代码片段所示：

```python
model = vgg_unet(n_classes=10, input_height=512, input_width=512)
model.train(
    train_images = "512_Images/Train/Labeled/All/image",
    train_annotations = "512_Images/Train/Labeled/All/mask",
    #validate=True,
    #val_images = "512_Images/Val/Labeled/All/image",
    #val_annotations = "512_Images/Val/Labeled/All/mask",
    checkpoints_path = "models/vgg_unet_1",
    epochs=5
)
```

6.  创建一个名为**out**的文件夹，用于存储*测试*图像的预测分割结果。
7.  使用下一个代码片段遍历*测试*图像，为每张图像生成并保存*预测分割掩码*（使用**predict_segmentation()**方法获得）作为文件。
8.  使用下一个代码片段可视化原始图像、预测掩码和叠加图像，清晰地展示模型在分割洪水区域方面的表现：

```python
folder = '512_Images/Test/image'
for f in os.listdir(folder):
    out = model.predict_segmentation(out_fname=os.path.join('out/', f))
for f in os.listdir(folder):
    test_img = imread(os.path.join('512_Images/Test/image/', f))
    test_mask = imread(os.path.join('out/', f), 1)
    test_img = test_img / test_img.max()
    test_mask = test_mask / test_mask.max()
    if len(np.unique(test_mask)) > 1:
        plt.figure(figsize=(20,10))
        plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
        plt.subplot(131), plt.imshow(test_img), plt.axis('off')
        plt.title('input (test)', size=20)
        plt.subplot(132), plt.imshow(test_mask, cmap='jet')
        plt.axis('off')
        plt.title('predicted segmentation mask\n with PSP-UNet'
                  ' (trained only for 5 epochs)', size=20) #cividis
        plt.subplot(133), plt.imshow(label2rgb(test_mask, test_img))
        plt.axis('off'), plt.title('overlayed mask', size=20)
        plt.show()
```

如果您运行前面的代码片段，您应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_603_0.png)

**图 10.8：** *使用VGG-UNet对FloodNet数据集中的样本图像进行分割*

本节展示了使用VGG-UNet在卫星图像中进行精确洪水分割的应用，这有助于及时的灾害管理。

## 使用Fastai ResNet101和EuroSAT数据集进行土地覆盖分类

土地覆盖分类对于理解和管理地球表面特征至关重要，特别是在农业、城市规划和环境监测方面。遥感数据，如卫星图像，为这些任务提供了宝贵的信息。在本节中，我们将重点介绍使用**EuroSAT**数据集和**ResNet101**架构应用深度学习技术进行土地覆盖分类。深度学习，特别是卷积神经网络（CNN），已被证明在图像分类任务中非常有效。*ResNet101*是一种流行的CNN架构，它引入了残差连接来解决*梯度消失*问题，从而允许训练更深的网络。我们将使用**Fastai**库演示*土地覆盖分类*，该库简化了最先进深度学习技术的应用。

我们将使用在**ImageNet**上*预训练*的**ResNet101**，并使用**Fastai**库在**EuroSAT**数据集上对其进行*微调*。它提供了用于*迁移学习*、*数据增强*和*模型解释*的高效工具，能够以最小的努力实现高性能。

## 残差网络

**ResNet**架构由*何恺明等人*（2016）提出，引入了*残差连接*，绕过某些层，从而能够训练更深的网络。这有助于缓解*梯度消失*问题，因为在*反向传播*过程中，梯度可以更容易地流经网络。其核心思想是每个块学习一个*残差函数 F*，使得输出计算为：*输出 = 激活函数(输入 + F(输入, W))*，其中*F(输入, W)*是该块学习的*残差函数*，*W*表示可训练参数。这种表述通过允许模型仅学习相对于恒等映射的残差（或差异），有助于训练更深的网络。**ResNet101**有101层，并利用这些*残差连接*在保持高效训练的同时实现高性能。

## EuroSAT数据集

*EuroSAT*数据集基于*Sentinel-2*卫星图像，涵盖10个类别的*土地利用*和*土地覆盖*。这些类别包括*住宅区*、*工业区*、*森林*、*农业区*、*水体*等。该数据集提供RGB和多光谱图像，分辨率为每像素10米，使其适用于遥感分类任务。现在，让我们逐步讲解以下代码演示，详细解释每个步骤以彻底理解实现。同样，在Google Colab（[https://colab.research.google.com/](https://colab.research.google.com/)）上运行代码。请遵循以下步骤：

1.  使用*魔法*命令**%reload_ext autoreload**，如以下代码块所示，以确保如果任何外部库或代码文件被修改，它们会被重新加载到会话中。使用**pip**安装**Fastai**。
2.  导入必要的库：
    a.  **fastai.vision**：包含用于图像分类的工具。
    b.  **error_rate**：用于评估模型性能的指标，定义为1-*准确率*。
    c.  **zipfile**、**urllib**、**os**：用于下载和解压数据集的实用程序。

```python
# run in colab
# !pip install fastcore==1.3.19 Fastai==2.2.5
# import the required libraries
%reload_ext autoreload
%autoreload 2
from fastai.vision import * # import the vision module
from fastai.metrics import error_rate # import evaluation metric
import zipfile # import module to unzip the data
```

## 使用 Fastai 和 wandb 对 SN7 数据集进行卫星图像分割

卫星图像分割是遥感和**地理信息系统（GIS）**领域的一项关键任务。分割有助于识别不同的土地覆盖类型，例如*建筑物、水体、道路、植被*等，这些信息可应用于城市规划、农业和环境监测。在本节中，我们将介绍如何使用 **SN7** 数据集、**Fastai** 库以及用于实验跟踪的 *Weights and Biases*（**wandb**）来实现二元卫星图像分割（即将地球表面特征分为两类，即*建筑物*和*土地*）。

**SpaceNet 7**（**SN7**）数据集专注于多时相城市发展，特别是从多光谱卫星图像中随时间提取建筑物轮廓。由于卫星图像之间在光照、阴影和分辨率方面存在巨大差异，这项任务颇具挑战性。

我们将使用带有 **ResNet34** 编码器的 **U-Net** 架构，再次利用*迁移学习*在我们的卫星数据上*微调*模型。我们将再次使用 Google Colab 来运行以下实现。请遵循以下步骤：

- 1. 让我们从导入必要的库开始，如下一个代码片段所示：
    - a. **Fastai.vision.all** 包含用于视觉相关深度学习任务的工具。
    - b. **wandb** 用于实验跟踪和可视化指标。
    - c. **rasterio**、**geopandas** 和 **shapely** 处理卫星图像格式，例如地理空间数据处理和几何图形。

```python
# run in colab
import os
#!pip install rasterio geopandas shapely wandb -Uqq
from fastai.vision.all import *
from tqdm import tqdm
from pdb import set_trace
from pprint import pprint
import wandb
from fastai.callback.wandb import *
import rasterio
from rasterio.plot import reshape_as_image
import rasterio.mask
from rasterio.features import rasterize
```

3. 从下一个代码片段中提供的公共 URL 下载压缩的 EuroSAT 数据集，将其保存为 **2750.zip**，然后解压缩文件，如下列代码片段所示：

```python
url = 'http://madm.dfki.de/files/sentinel/EuroSAT.zip'
urllib.request.urlretrieve(url,"2750.zip")
zf = zipfile.ZipFile("2750.zip")
zf.extractall()
```

4. 定义当前工作目录（**data_path**）并将 **path** 设置为指向数据集所在的文件夹。

5. 使用函数 **get_transforms()** 生成*数据增强*变换。在这种情况下，它应用随机*垂直翻转*但禁用*扭曲*（*透视变形*）到图像上，以在*训练*数据中创建变化，如下一个代码片段所示。

6. 方法 **ImageDataBunch.from_folder()** 从文件夹加载图像。它接受以下参数：

- a. **train = "."**：表示所有图像都在同一个文件夹中，并且将通过拆分数据创建一个*验证*集。
- b. **valid_pct=0.2**：保留 20% 的数据用于*验证*。
- c. **ds_tfms = tfms**：应用*数据增强*变换。
- d. **size=224**：将图像调整为 224×224 像素。
- e. **bs=32**：将*批量*大小设置为 32。

7. 方法 **.normalize(imagenet_stats)** 根据 **ImageNet** 数据集的*均值*和*标准差*对图像进行归一化。

8. 方法 **.show_batch()** 显示一个 5x5 图像的*批次*及其各自的标签。

9. 函数 **cnn_learner()** 使用*预训练*的 ResNet101 模型（**models.resnet101**）创建一个*学习器*对象（**learn**），其中 **metrics=error_rate** 将评估指标设置为*错误率*。

10. **learn.summary()** 打印模型架构的摘要。

```python
data_path = os.getcwd()
path = datapath4file(data_path+'/2750')
tfms = get_transforms(flip_vert=True, max_warp = 0.)
data = ImageDataBunch.from_folder(path, train = ".",
                                  valid_pct=0.2, ds_tfms = tfms,
                                  size=224, bs = 32)
                                  .normalize(imagenet_stats)
# data.show_batch(rows=5, figsize=(15,15))
learn = cnn_learner(data, models.resnet101, metrics=error_rate)
# print(learn.summary())
```

11. 方法 **learn.lr_find()** 运行*学习率查找器*以确定*最佳学习率*。

12. **Fastai** 库提供了一个**学习率查找器**（**LR finder**），它有助于确定训练深度学习模型的最佳学习率。函数 **learn.recorder.plot(suggestion=True)** 绘制学习率图表并建议合适的学习率，它运行一个 *LR 范围测试*，并使用基于*梯度*行为的方法建议一个*最佳学习率*：

```python
learn.lr_find()
learn.recorder.plot(suggestion=True)
#Min numerical gradient: 1.20E-03
#Min loss divided by 10: 6.92E-03
```

运行这些代码行会生成如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_608_0.png)

**图 10.9：** *使用 Fastai 寻找最佳学习率*

从上图可以看出，

- a. **最佳 LR 之前：** 损失保持在高位（LR 太小，学习缓慢）。
- b. **最佳 LR：** 损失急剧下降。
- c. **最佳 LR 之后：** 损失飙升（由于 LR 过高导致*训练不稳定*）。

13. 接下来，将*学习率*设置为找到的*最佳*值（**lr = 1.20E-03**）。

14. 使用 **one-cycle** 策略*训练*模型若干个周期，该策略在训练期间动态调整学习率，使用函数 **learn.fit_one_cycle()**，如下列代码片段所示：

```python
lr = 1.20E-03
learn.fit_one_cycle(6, slice(lr))
```

下表列出了训练/验证损失、错误率以及运行每个周期所需的时间。如果你运行前面的代码，你将得到一个类似下面的表格：

| epoch | train_loss | valid_loss | error_rate | time |
|---|---|---|---|---|
| 0 | 0.353621 | 0.196879 | 0.065741 | 04:46 |
| 1 | 0.271100 | 0.150675 | 0.048519 | 04:54 |
| 2 | 0.169197 | 0.119906 | 0.032778 | 04:55 |
| 3 | 0.133454 | 0.077560 | 0.026296 | 04:55 |
| 4 | 0.090694 | 0.074163 | 0.023704 | 04:55 |
| 5 | 0.093963 | 0.064720 | 0.020926 | 04:55 |

**图 10.10：** *训练/验证损失随周期下降*

15. 函数 **learn.freeze()** 冻结早期层的权重，以便只有最后几层被*微调*。

16. 函数 **learn.lr_find()** 再次运行学习率查找器，用于*微调*最后几层：

```python
learn.freeze()
learn.lr_find()
```

17. **ClassificationInterpretation.from_learner(learn)** 创建一个解释对象来分析模型的性能。

18. **interp.top_losses()** 找到损失最高的样本，即模型表现最差的地方：

```python
interp = ClassificationInterpretation.from_learner(learn)
losses,idxs = interp.top_losses()
len(data.valid_ds)==len(losses)==len(idxs)
# True
```

19. 绘制*混淆矩阵*，它通过显示每个类别有多少样本被正确分类以及有多少被错误分类来直观地表示模型的性能：

```python
interp.plot_confusion_matrix(figsize=(6,6), dpi=100)
```

如果你运行前面的代码片段，你应该会得到一个类似下面的混淆矩阵图：

![](img/17b0637b2571b87cf33e7a49631647a1_610_0.png)

**图 10.11：** EuroSAT 土地覆盖数据集多类别分类的混淆矩阵

20. 列出最混淆的类别对，即模型在区分两个类别时犯错最多的地方。

```python
interp.most_confused(min_val=5)
# [('PermanentCrop', 'HerbaceousVegetation', 11),
# ('River', 'Highway', 9),
# ('AnnualCrop', 'PermanentCrop', 8),
# ('PermanentCrop', 'AnnualCrop', 5)]
```

21. **learn.export()** 导出训练好的模型以供后续使用。

22. **learn.show_results()** 显示来自*验证*集的样本图像以及**预测**和**真实**标签。

```python
learn.export()
learn.show_results(rows=6, figsize=(15,15))
```

运行前面的代码片段以获得如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_611_0.png)

**图 10.12：** *使用 ResNet101 的 EuroSat 测试数据集的真实值与预测土地覆盖类别标签*

在本节中，我们演示了使用 **ResNet101** 进行*土地覆盖分类*的应用，使用了 **EuroSAT** 数据集。我们利用 **Fastai** 库加载数据、应用数据增强并微调预训练模型。EuroSAT 数据集提供了多种土地覆盖类型，使其成为训练深度学习模型以识别不同表面特征的理想数据集。通过这个例子，我们展示了 CNN（特别是 ResNet101）如何有效地对卫星图像进行分类，这在遥感和环境监测领域具有广泛的应用。

import pandas as pd
import geopandas as gpd
from shapely.geometry import mapping, Point, Polygon
from shapely.ops import cascaded_union
warnings.filterwarnings("ignore")
path = Path('/content/train')
Path.BASE_PATH = path

2. 我们的数据存储在 **AWS 云**上。接下来的部分是设置从 AWS 下载数据。它将 *AWS 凭证* 写入配置文件，以便安全地访问 **SN7** 数据集。

3. 你必须使用自己的 *AWS 凭证*，即 **aws_access_key_id** 和 **aws_secret_access_key**，才能访问该数据集。请参考这篇文章：
**https://docs.aws.amazon.com/keyspaces/latest/devguide/access.credentials.html**

```
text = """
[default]
aws_access_key_id = XXXXXXXXXXXXXX
aws_secret_access_key = XXXXXXXXXXXXXXXXXXXX
"""
path = "/content/config/awscli.ini"
with open(path, 'w') as f:
    f.write(text)
!cat /content/config/awscli.ini

!export AWS_SHARED_CREDENTIALS_FILE=/content/drive/My\n                            Drive/config/awscli.ini
path = "/content/config/awscli.ini"
os.environ['AWS_SHARED_CREDENTIALS_FILE'] = path
print(os.environ['AWS_SHARED_CREDENTIALS_FILE'])
```

4. 首先，在 Colab 中安装 **AWS CLI** 对应的 Python 库（使用 **pip**）。

5. 接下来的 **AWS CLI** 命令从 **AWS S3** 存储桶下载并解压 **SN 7** 数据集：

```
!pip install awscli
!aws s3 cp s3://spacenet-
dataset/spacenet/SN7_buildings/tarballs/SN7_buildings_train.tar.gz .
!aws s3 cp s3://spacenet-
dataset/spacenet/SN7_buildings/tarballs/SN7_buildings_train_csvs.tar.gz .
!aws s3 cp s3://spacenet-
dataset/spacenet/SN7_buildings/tarballs/SN7_buildings_test_public.tar.gz .
```

```
!mv SN7_buildings_train.tar.gz drive/MyDrive
!tar xvf SN7_buildings_train.tar.gz
!tar xvf SN7_buildings_train_csvs.tar.gz
!tar xvf SN7_buildings_test_public.tar.gz
```

6. 在 Colab 中使用 GPU 运行时以加快执行速度。使用以下代码片段验证 **pytorch** 是否能在 GPU 上运行：

```
try:
    print(torch.cuda.get_device_properties(0))
except:
    print("No CUDA device available.")
```

7. 接下来，使用以下代码片段定义几个关键超参数：

- a. **BATCH_SIZE**：每个训练 *批次* 处理的图像数量。
- b. **TILES_PER_SCENE**：每个场景的图像 *切片* 数量。
- c. **ARCHITECTURE**：用于 *编码器* 的架构（**ResNet34**）。
- d. **EPOCHS**：训练 *轮次* 的数量。
- e. **CLASS_WEIGHTS**：为处理 *类别不平衡* 而分配给每个类别的权重。由于 *建筑* 像素比 *土地* 像素少，因此建筑被赋予更高的权重。
- f. **LR_MAX**：训练循环中使用的最大 *学习率*。
- g. **ENCODER_FACTOR**：此因子用于降低 *编码器* 的学习率。

```
BATCH_SIZE = 12 # 3 for xresnet50, 12 for xresnet34 -Tesla P100 (16GB)
TILES_PER_SCENE = 16
ARCHITECTURE = xresnet34
EPOCHS = 40
CLASS_WEIGHTS = [0.25,0.75]
LR_MAX = 3e-4
ENCODER_FACTOR = 10
CODES = ['Land','Building']
# Weights and Biases config
config_dictionary = dict(
    bs=BATCH_SIZE,
    tiles_per_scene=TILES_PER_SCENE,
    architecture = str(ARCHITECTURE),
    epochs = EPOCHS,
    class_weights = CLASS_WEIGHTS,
    lr_max = LR_MAX,
    encoder_factor = ENCODER_FACTOR
)
```

8. 在以下代码片段中定义函数 **generate_mask()**，用于从 shapefile、矢量文件（**shp** 或 **geojson**）和相应的栅格卫星图像生成二值 **掩码**。

- a. **rasterio.open(raster_path)**：读取卫星图像。
- b. **gpd.read_file(shape_path)**：读取建筑物轮廓 shapefile。
- c. **poly_from_utm()**：此函数将建筑物多边形转换为图像的坐标系。
- d. **rasterize**：将矢量几何图形（*多边形*）转换为 *栅格化掩码*（逐像素分类）。

9. **save_masks()** 函数遍历每个场景目录中的所有卫星图像，并调用 **generate_mask()** 函数为每张图像生成 *二值掩码*。这些掩码表示图像中建筑物或其他感兴趣对象的存在。如果掩码已存在，则函数跳过该图像；否则，它会创建掩码并将其保存在同一场景内的 **binary_mask** 文件夹中。二值掩码对于训练分割模型至关重要，因为它们作为每张卫星图像的 *真实标签*。

```
def generate_mask(raster_path, shape_path, output_path=None, \n                  file_name=None):
    #load raster
    with rasterio.open(raster_path, "r") as src:
        raster_img = src.read()
        raster_meta = src.meta
    #load o shapefile Json
    train_df = gpd.read_file(shape_path)
    #Verify crs
    if train_df.crs != src.crs:
        print(" Raster crs : {}, Vector crs : {}."
              "\n Convert vector and raster to the same CRS." \n              .format(src.crs,train_df.crs))
    #Function that generates the mask
    def poly_from_utm(polygon, transform):
        poly_pts = []
        poly = cascaded_union(polygon)
        for i in np.array(poly.exterior.coords):
            poly_pts.append(~transform * tuple(i))
        new_poly = Polygon(poly_pts)
        return new_poly

    poly_shp = []
    im_size = (src.meta['height'], src.meta['width'])
    for num, row in train_df.iterrows():
        if row['geometry'].geom_type == 'Polygon':
            poly = poly_from_utm(row['geometry'], src.meta['transform'])
            poly_shp.append(poly)
        else:
            for p in row['geometry']:
                poly = poly_from_utm(p, src.meta['transform'])
                poly_shp.append(poly)
    if len(poly_shp) > 0:
        mask = rasterize(shapes=poly_shp, out_shape=im_size)
    else:
        mask = np.zeros(im_size)

    # Save or show mask
    mask = mask.astype("uint8")
    bin_mask_meta = src.meta.copy()
    bin_mask_meta.update({'count': 1})
    if (output_path != None and file_name != None):
        os.chdir(output_path)
        with rasterio.open(file_name, 'w', **bin_mask_meta) as dst:
            dst.write(mask * 255, 1)
    else:
        return mask
```

```
def save_masks():
  for scene in tqdm(path.ls().sorted()):
    for img in (scene/'images_masked').ls():
      shapes = scene/'labels_match'/(img.name[:-4]+\n                                    '_Buildings.geojson')
      if not os.path.exists(scene/'binary_mask'/img.name):
        if not os.path.exists(scene/'binary_mask'):
          os.makedirs(scene/'binary_mask')
        generate_mask(img, shapes, scene/'binary_mask', img.name)

save_masks()
```

10. 函数 **get_masked_images()** 从指定目录（**Path**）中检索包含卫星图像和相应 **掩码**（标注数据）的卫星图像列表。它返回每个场景的前 **n** 张图片。这些图像稍后将用于训练分割模型。

```
python
def get_masked_images(path:Path, n=1)->list:
    files = []
    for folder in path.ls():
        files.extend(get_image_files(path=folder, \n                                   folders='images_masked')[:n])
    return files

masked_images = get_masked_images(path, 1)
sample_scene = (path/'L15-0683E-1006N_2732_4164_13')
```

如果你将前面的示例场景与其 *真实掩码* 并排绘制，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_617_0.png)

**图 10.13：** SN7 数据集中的一个示例训练图像及其对应的 GT 分割掩码

11. 下一个函数 **cut_tiles()** 将大图像分割成 *更小的切片*，这使得训练更高效，并帮助模型专注于 *局部区域*：

```
python
def cut_tiles(tile_size:int):
    "Cuts large images & masks into equal tiles & saves them to disk"
    masked_images = get_masked_images(path, 5)
    for fn in tqdm(masked_images):
        scene = fn.parent.parent
        if not os.path.exists(scene/'img_tiles'):
            os.makedirs(scene/'img_tiles')
        if not os.path.exists(scene/'mask_tiles'):
            os.makedirs(scene/'mask_tiles')
        # Create mask for current image
        img = np.array(PILImage.create(fn))
        msk_fn = str(fn).replace('images_masked', 'binary_mask')
        msk = np.array(PILMask.create(msk_fn))
        x, y, _ = img.shape
        # Cut tiles and save them
        for i in range(x//tile_size):
            for j in range(y//tile_size):
                img_tile = img[i*tile_size:(i+1)*tile_size,
                               j*tile_size:(j+1)*tile_size]
                msk_tile = msk[i*tile_size:(i+1)*tile_size,
                               j*tile_size:(j+1)*tile_size]
                Image.fromarray(img_tile)
                    .save(f'{scene}/img_tiles/{fn.name[:-4]}_{i}_{j}.png')
                Image.fromarray(msk_tile)
                    .save(f'{scene}/mask_tiles/{fn.name[:-4]}_{i}_{j}.png')

TILE_SIZE = 255
cut_tiles(TILE_SIZE)
```

如果你运行给定的代码，你应该会获得从场景中切割出的更小的切片，如下所示：

![](img/17b0637b2571b87cf33e7a49631647a1_618_0.png)

**图 10.14：** *从原始场景中切割出的示例切片的预测掩码*

12. 定义 **DataBlock** 对象，它组织数据集用于训练，定义图像及其分割掩码的处理方式，参数如下：

- a. **ImageBlock()** 定义输入图像，**MaskBlock** 定义二值分割掩码。
- b. **get_items** 指定如何获取输入图像。

## 13. 接下来，为*训练*和*验证*配置数据加载流程：
- a. 从图块**DataBlock**构建**DataLoaders**，加载*图像*和*掩码*对，应用必要的转换，并将数据*批处理*以用于模型训练。
- b. **vocab**属性指定了模型在分割任务中应预测的类别（*土地*、*建筑*）。此设置对于高效处理训练数据流程至关重要，这是训练分割模型的关键。

```python
tfms = [Dihedral(0.5),        # Horizontal and vertical flip
        Rotate(max_deg=180, p=0.9), # Rotation in any direction
        Brightness(0.2, p=0.75),
        Contrast(0.2),
        Saturation(0.2),
        Normalize.from_stats(*imagenet_stats)]

# Independent variable is Image, dependent variable is Mask
tiles = DataBlock(
    blocks = (ImageBlock(), MaskBlock(codes=CODES)),
    get_items=get_undersampled_tiles, # Collect undersampled tiles
    get_y=get_y,            # Get dependent variable: mask
    splitter=FuncSplitter(valid_split), # Split into train / valid
    batch_tfms=tfms # Transforms (GPU): augmentation,normalization
)
dls = tiles.dataloaders(path, bs=BATCH_SIZE)
dls.vocab = CODES
```

下一个代码块使用**Fastai**库为**U-Net**模型设置学习配置。它设置了一个U-Net分割模型，使用*加权交叉熵损失*来处理*类别不平衡*，使用*Adam优化器*和特定的评估指标。它还包括在训练期间基于*Dice系数*保存最佳模型的功能。

## 14. **weights = Tensor(CLASS_WEIGHTS).cuda():** 将**CLASS_WEIGHTS**（一个包含每个类别权重的列表）转换为**pytorch** *张量*，并使用**.cuda()**将其移动到GPU（如果可用）。这些权重将在训练期间用于赋予不同类别不同的重要性，这在类别不平衡的情况下特别有用（例如，当一个类别比另一个类别普遍得多时）。

## 15. **loss_func = CrossEntropyLossFlat(axis=1, weight=weights):** 使用*交叉熵*损失创建一个**损失**函数。
- a. **axis=1:** 表示类别维度是第二维（即模型输出每个像素上每个类别的*概率*）。
- b. **weight=weights:** 应用之前定义的类别权重，根据每个类别的重要性调整*损失*计算。此**损失**函数将帮助模型学习在训练期间优先考虑（赋予更多重要性）*代表性不足的类别*（例如，*建筑*）。

## 16. **learn = unet_learner(dls, ...)**: 使用提供的配置初始化一个U-Net模型学习器，以及以下参数：
- a. **dls**: 包含*训练*和*验证*数据集的**DataLoaders**对象。
- b. **ARCHITECTURE**: 指定要使用的模型架构（在本例中为**xResNet34**）。
- c. **loss_func**: 设置之前创建的自定义加权**交叉熵**损失函数。
- d. **opt_func=Adam**: 指定用于训练的优化器（Adam优化器）。
- e. **metrics=[Dice(), foreground_acc]**: 定义在训练期间要监控的自定义评估指标。
- f. **Dice()**: 衡量**Dice**系数，这是一个评估*预测*和*真实*分割掩码之间*重叠*的指标。其范围从0（无重叠）到1（完美匹配），使其成为评估分割准确性的有用指标。数学上，**Dice**系数计算为 $\frac{2|A \cap B|}{|A|+|B|}$，其中 $A$ 是预测像素集，$B$ 是真实像素集，$|\cdot|$ 表示集合中的像素数量。
- g. **foreground_acc**: 这是一个自定义指标，通过仅计算*前景*（非背景）像素（在本例中为*建筑*类别）的准确性来评估模型性能。
- h. **self_attention=False**: 表示此模型中未使用*自注意力*层。
- i. **cbs=[SaveModelCallback(...)]**: 包括模型*训练*的*回调*，例如基于*Dice*指标*保存* *最佳模型*。

```python
weights = Tensor(CLASS_WEIGHTS).cuda()
loss_func = CrossEntropyLossFlat(axis=1, weight=weights)

learn = unet_learner(dls,           # DataLoaders
                     ARCHITECTURE,  # xResNet34
                     loss_func=loss_func, # Weighted cross entropy loss
                     opt_func = Adam,      # Adam optimizer
                     metrics = [Dice(), foreground_acc], # Custom metrics
                     self_attention = False,
                     cbs = [SaveModelCallback(
                         monitor='dice',
                         comp=np.greater,
                         fname='best-model'
                     )]
                    )
```

下一个代码片段集成了**Weights & Biases (W&B)**，用于在深度学习模型训练期间进行实验跟踪和日志记录。请按照以下步骤（17-22）操作：

## 17. 首先在Colab中使用**pip**安装**wandb**库。
## 18. **wandb.login()**: 提示登录W&B账户。这是进行身份验证并将训练指标、配置和结果记录到W&B仪表板所必需的。
## 19. **wandb.init(project="spacenet7", config=config_dictionary)**: 初始化一个新的W&B运行以进行跟踪，它接受以下参数：
- a. **project="spacenet7"**: 命名当前运行将被记录到的项目。这有助于将不同的实验组织在同一个项目下。
- b. **config=config_dictionary**: 传递一个包含实验*超参数*和设置的配置字典。此信息将被记录到W&B以供参考。
## 20. **learn.unfreeze()**: 解冻模型的层，允许在训练期间更新所有参数。这通常在初始训练冻结层之后进行，以进一步*微调*模型。

## 21. **learn.fit_one_cycle(...)**: 使用*单周期训练策略*开始模型训练，参数如下：
- a. **EPOCHS**: 训练周期数。
- b. **lr_max=slice(lr_max/ENCODER_FACTOR, lr_max)**: 指定*学习率调度*。它使用切片将学习率逐渐增加到最大值（**lr_max**），然后降低，以优化训练稳定性和性能。
- c. **cbs=[WandbCallback()]**: 包括*W&B回调*，以便在训练期间将指标和其他训练信息记录到*W&B仪表板*。

## 22. **wandb.finish()**: 完成当前的W&B运行。此命令停止日志记录，并将任何剩余的指标或结果上传到W&B服务器。

```python
#!pip install wandb --upgrade
# Log in to your W&B account
wandb.login()
wandb.init(project="spacenet7", config=config_dictionary)
learn.unfreeze()
learn.fit_one_cycle(
    EPOCHS,
    lr_max=slice(lr_max/ENCODER_FACTOR, lr_max),
    cbs=[WandbCallback()]
)
wandb.finish()
```

## 23. 使用下一行代码，检索*验证数据集*（**dls.valid**）的*预测概率*（**probs**）、*真实目标*（**targets**）、*预测类别*（**preds**）和*相关损失*（**losses**），同时解码预测并在输出中包含损失：

```python
probs,targets,preds,losses = learn.get_preds(dl=dls.valid,
    with_loss=True, with_decoded=True, act=None)
```

如果你绘制原始图像和**Fastai**预测的将给定样本图像的分割掩码并排显示，你应该得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_624_0.png)

**图 10.15：** *使用 Fastai/U-Net 对 SN7 数据集中的样本图像进行分割*

## 结论

本章探讨了图像处理在医学成像和遥感领域的多样化应用，重点关注这两个领域的关键挑战和解决方案。研究了用于疾病检测的深度学习模型，如 **XceptionNet** 和 **Covid-Net**。本章还涵盖了使用 **nnUNet** 进行前列腺分割以及使用 **U-Net** 进行脑肿瘤检测，强调了这些技术对提高诊断准确性的影响。

在遥感方面，本章探讨了使用 **VGG- U-Net** 对 **FloodNet** 图像进行分割，使用 **Fastai 的 ResNet101** 在 **EuroSAT** 数据集上进行土地覆盖分类，以及使用 **Fastai** 和 **wandb** 结合 **FloodNet** 数据集进行卫星图像分割。这些技术展示了图像处理在环境监测和资源管理方面的强大能力，为医疗保健和遥感应用提供了宝贵的见解。

## 关键术语

U-Net, Covid-Net, VGG-Unet, Fastai, nnUNet, FloodNet, Resnet101

## 问题

1.  理解 Fastai 中的 *最优学习率查找器* 是如何工作的（参考 *arxiv 论文 [17]*）。你能否自己实现它，为给定训练数据集上的深度学习模型找到最佳学习率？
2.  使用 *迁移学习* 结合 Mask R-CNN 和 **Medical Decathlon** 数据集进行 **脑肿瘤检测**：从 [http://medicaldecathlon.com/](http://medicaldecathlon.com/) 的 Google Drive 下载数据集 Task01_BrainTumour.tar。在这个练习问题中，你将学习如何使用 *迁移学习* 结合 *Mask R-CNN* 模型执行 *自定义目标检测和实例分割*。首先从训练数据集中随机选择 2000 张图像及其标签，并从标签创建 *标注 json*（例如，定义一个函数来创建 *标注* 和 *边界框*）。你应该得到如下所示的带标注图像：

![](img/17b0637b2571b87cf33e7a49631647a1_625_0.png)

**图 10.16：** 使用迁移学习结合 Mask R-CNN 进行脑肿瘤检测

将带标注的图像分为两组：*训练集* 和 *验证集*。定义一个函数 `load_image_dataset()` 来加载 *训练* 和 *验证* 图像以及 *标注*。应该只有一个对应于我们想要检测的 *肿瘤* 的类别。定义一个函数 `display_image_samples()` 来显示带有标注的图像，你应该得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_626_0.png)

在带标注的图像上 *训练* 模型（例如，训练 10 个 epoch），*冻结* 除 *头部* 层之外的所有层。训练完成后，使用模型进行 *推理*，以 *预测* *测试* 图像（来自保留数据集）的 *肿瘤* 区域（以及 *边界框*），并将其叠加在实际标签之上（使用 *第 8 章，目标检测与识别* 中的 `color_spalsh()` 函数）。对于给定的 *测试* 图像，你应该得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_626_1.png)

3.  实现一个函数来计算模型在上一题测试图像上的 **交并比 (IoU)**，以评估模型。请记住，IoU 衡量的是预测边界框和真实边界框之间的重叠程度。它被定义为预测框和真实框之间的重叠面积除以并集面积。

## 参考文献

1.  https://github.com/mateusbuda/brain-segmentation-pytorch/tree/master
2.  https://arxiv.org/pdf/2003.09871
3.  https://arxiv.org/pdf/1610.02391
4.  https://www.nature.com/articles/s41592-020-01008-z
5.  https://link.springer.com/chapter/10.1007/978-3-319-24574-4_28
6.  http://medicaldecathlon.com/
7.  https://ieeexplore.ieee.org/document/8099678
8.  https://github.com/chrieke/awesome-satellite-imagery-datasets
9.  https://www.youtube.com/shorts/UWFxyZYHIio
10. https://www.youtube.com/watch?v=pFKARAl-wzA
11. https://www.youtube.com/watch?v=AwjAp_6K958
12. https://www.youtube.com/watch?v=J87VNteZ6RI
13. https://www.youtube.com/watch?v=X3uuRQ7UolI
14. https://www.youtube.com/watch?v=XBAB7m_ckuY
15. https://www.youtube.com/watch?v=Uji-tBivDeo
16. https://www.youtube.com/watch?v=eW6LWmkigrc
17. https://arxiv.org/pdf/1506.01186

## 加入我们的 Discord 空间

加入我们的 Discord 工作区，获取最新更新、优惠、全球科技动态、新版本发布以及与作者的交流会：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_628_0.png)

# 第 11 章
## 图像处理与计算机视觉中的杂项问题

### 引言

在前面的章节中，我们探讨了广泛的图像处理和计算机视觉问题，包括图像恢复、分割、特征提取、分类和目标检测，以及它们在各个领域的应用。在本章中，我们将关注图像处理和计算机视觉中一系列多样而迷人的杂项问题。我们的重点将扩展到应用于创造性任务和分析任务的前沿深度学习技术，例如深度生成艺术（例如，深度梦境和风格迁移）、黑白图像的伪彩色化，以及使用降维方法可视化图像特征。我们还将深入 3D 计算机视觉领域，学习如何从图像生成点云。此外，本章将指导你使用网络摄像头实现一个基本的虚拟现实 (VR) 应用程序，并演示将视频嵌入图像以及使用 Python 库为视频添加字幕的技术。最后，我们将探索使用生成式 AI 从文本合成图像的激动人心的领域，利用 OpenAI 的 DALL-E 模型将自然语言描述转化为生动、逼真的图像。我们还将研究生成式 AI 技术如何用于将多个克隆对象无缝地融合到图像中，完成我们对这些引人入胜且非传统的图像处理挑战的探索。

### 结构

本章涵盖以下主题：

- 使用 pytorch 进行深度梦境
- 使用感知损失进行神经风格迁移
- 使用预训练 pytorch 模型进行图像着色
- 使用 t-SNE 在 2D 中可视化 VGG16 特征并使用 SVM 进行分类
- 从图像创建点云
- 使用 opencv-python 实现增强现实
- 使用 moviepy 嵌入和播放视频片段
- 使用 GAN-CLS 从文本生成图像
- 使用无缝克隆进行图像编辑
- 使用 Dall-E 进行图像生成和编辑

### 目标

在本章结束时，你应该能够应用深度学习技术，使用深度梦境和神经风格迁移进行创造性图像变换，使用预训练的 PyTorch 模型执行图像着色，并使用 t-SNE 可视化高维图像特征以使用 SVM 进行分类。你还将学习从 2D 图像生成 3D 点云，使用 OpenCV 构建基本的增强现实应用程序，以及使用 MoviePy 通过嵌入片段或添加字幕来操作视频内容。此外，你将能够使用 GAN-CLS 和 DALL-E 等模型从文本合成图像，并通过先进的克隆技术执行无缝图像编辑。

## 使用 pytorch 进行深度梦境

Deep Dream 是一个计算机视觉程序（由 *Google* 创建），它使用卷积神经网络来寻找并增强（放大）图像中的模式，产生算法性的空想性错视，在刻意过度处理的图像中创造出梦幻般的致幻外观。然而，经过足够的反复迭代，即使最初缺乏所寻求特征的图像也会被调整到足以产生某种形式的空想性错视，从而通过算法生成迷幻和超现实的图像。Deep Dream 使用梯度上升优化——类似于反向传播的逆过程——不是为了训练模型，而是为了修改输入图像，使某些神经元激活最大化。整个过程中网络权重保持固定；只有输入图像的像素值被更新，这使得该过程更类似于特征可视化而非训练。Deep Dream 的 CNN 必须首先进行训练。训练过程基于重复和分析。例如，为了让 Deep Dream 理解和识别猫，神经网络必须被输入数百万张猫图像的示例。在本节中，我们将使用一个在 **ImageNet** 数据集上预训练的 **VGG16** 深度神经网络模型（其架构如下图所示）。

## VGG16

![](img/17b0637b2571b87cf33e7a49631647a1_632_0.png)

图 11.1：VGG16 架构

深度梦境（Deep dreaming）是一种梯度上升过程，旨在最大化特定**深度神经网络（DNN）**层激活值的 $L_2$ 范数。从数学上讲，其目标是优化输入图像 $I$，以最大化网络中特定层 $l$ 的激活值 $a_l(I)$。最常见的目标函数是：

$$\text{maximize } \max_I \|a_l(I)\|_2^2$$

这通过梯度上升来实现，其中图像按如下方式迭代更新：

$$I_{t+1} = I_t + \eta \cdot \nabla_I \|a_l(I_t)\|_2^2$$

其中：

- $I_t$ 是第 $t$ 次迭代时的输入图像，
- $\eta$ 是学习率（步长），
- $a_l(I_t)$ 是给定图像 $I_t$ 时第 $l$ 层的激活值，
- $\nabla_{I}\|a_{l}(I_{t})\|_{2}^{2}$ 是相对于输入图像的梯度。
- **抖动（Jitter）：** 在计算梯度之前，通过随机抖动（对图像进行小的随机偏移）来偏移图像。
- **梯度归一化：** 在应用更新之前，对梯度的大小进行归一化，以防止更新爆炸。
- **八度缩放（Octave scaling）：** 在多个尺度（八度）上应用优化。

以下是一些简单实用的技巧，有助于获得视觉上吸引人的输出图像：

**引导深度梦境（Guided Deep Dream）** 是深度梦境的一个变体，它使用单独的**引导图像**（也称为控制图像）来指导图像修改过程。它不是简单地放大原始图像中的特征，而是调整*输入*，使其在选定层的神经激活值与*引导图像*的激活值相似，从而有效地最大化由引导图像激活的滤波器。这是通过对输入图像进行梯度上升来实现的，允许输出融合来自两张图像的风格或结构元素。这里，通过在源图像上进行梯度上升来最小化两个激活值之间的差异：$I_{new} = I + \eta \cdot \nabla_{I}loss(A_{l}(I), A_{l}(G))$。此外，可以通过迭代地将输出图像作为下一轮梦境的输入来创建**循环幻觉**，从而导致视觉模式逐渐增强和演变。

现在，让我们继续使用 Python 实现引导深度梦境。为此，请仔细遵循概述的分步过程，该过程将指导你完成图像准备、选择神经网络层以及应用基于梯度的优化来合成最终的类梦境输出：

1. 让我们从导入所需的库开始。

```python
import torch
from torchvision import transforms, models
from torch.autograd import Variable
from IPython.display import clear_output
from PIL import Image
import scipy.ndimage as ndimage
import numpy as np
import matplotlib.pylab as plt
```

2. 使用以下代码片段中的函数 **show_image_tensor()** 来显示作为函数输入提供的图像张量。在绘制图像之前，它会重塑张量并对其进行反归一化，将其转换为 NumPy 数组，并将像素值缩放到 [0,255] 之间。函数 **clear_output(wait=True)** 清除 jupyter notebooks 中的当前单元格输出，在下一个输出出现后平滑地更新它——这在循环中的动态显示中很有用。

```python
def show_image_tensor(img):
    mean = np.array([0.485, 0.456, 0.406]).reshape([1, 1, 3])
    std = np.array([0.229, 0.224, 0.225]).reshape([1, 1, 3])
    img = img[0].transpose(1, 2, 0)
    img = std * img + mean
    img = np.clip(np.uint8(img*255), 0, 255)
    plt.figure(figsize=(15,15))
    plt.imshow(img), plt.axis('off'), plt.title('Guided Deep Dream', size=20)
    plt.show()
    clear_output(wait=True)
```

3. 定义函数 **step_next()**，该函数通过应用前面描述的前两个技巧来实现基本的梯度上升步骤。该函数接受输入图像（**img**）、**模型**（预训练的 VGG16）和控制图像（**guide**）作为输入参数。它还接受一个 **objective_func**，用于计算激活值与从引导图像中提取的特征之间的 $L_2$ 距离，以及参数 **end_layer**，该参数指定在预训练模型的哪一层进行激活最大化。此外，根据需要，可以向函数传递可选参数，如 **learning_rate**。

4. 对输入图像在 x 和 y 方向上应用小的随机循环移位（抖动）（使用 **np.roll()**），以在优化过程中鼓励空间多样性。

5. 将图像转换为**张量**，并在可用时将其发送到 GPU。

6. 在输入图像和控制图像上调用函数 **forward()**，以通过模型层运行前向传播，直到 **end_layer**，分别生成激活值和引导特征。

7. 反向传播需要在图像本身上执行，这就是为什么我们需要定义几个带有 **requires_grad=True** 的变量，以启用梯度计算。

8. 使用函数 **objective_func()** 来最大化当前图像的激活值与引导图像特征中其最佳匹配对应物之间的点积。

9. 计算激活值和引导特征之间的 $L_2$ 距离。使用函数 **backward()** 运行反向传播。

10. **执行梯度上升**：使用梯度以及适当的学习率更新输入图像。

11. 在每个 **show_every** 间隔显示更新后的图像。

现在，请参考下一个代码片段：

```python
def forward(model, x, end):
    layers = list(model.features.children())
    last = len(layers)
    for index in range(min(end, last)):
        model = layers[index]
        x = model(x)
    return x

def objective_func(activations, guide_features):
    x, y = activations.data[0].cpu().numpy(), \
           guide_features.data[0].cpu().numpy()
    ch, w, h = x.shape
    x, y = x.reshape(ch, -1), y.reshape(ch, -1)
    sim = x.T.dot(y)
    diff = y[:, sim.argmax(1)]
    diff = torch.Tensor(np.array([diff.reshape(ch, w, h)]))
    return diff

def step_next(img, model, guide, end_layer=30, distance=objective_func,
              max_jitter=30, learning_rate=0.05, num_iterations=20,
              show_every=10):
    mean = np.array([0.485, 0.456, 0.406]).reshape([3, 1, 1])
    std = np.array([0.229, 0.224, 0.225]).reshape([3, 1, 1])

    for i in range(num_iterations):
        shift_x, shift_y = np.random.randint(-max_jitter,
                                            max_jitter + 1, 2)
        img = np.roll(np.roll(img, shift_x, -1), shift_y, -2)

        model.zero_grad()
        img_tensor = torch.Tensor(img)
        guide_tensor = torch.Tensor(guide)

        if torch.cuda.is_available():
            img_tensor = img_tensor.cuda()
            guide_tensor = guide_tensor.cuda()

        img_variable = Variable(img_tensor, requires_grad=True)
        guide_variable = Variable(guide_tensor, requires_grad=True)

        act_value = forward(model, img_variable, end_layer)
        guide_features = forward(model, guide_variable, end_layer)

        diff_out = distance(act_value, guide_features)
        act_value.backward(diff_out)

        ratio = np.abs(img_variable.grad.data.cpu().numpy()).mean()
        learning_rate_eff = learning_rate / ratio
        img_variable.data.add_(img_variable.grad.data * learning_rate_eff)

        img = img_variable.data.cpu().numpy()  # b, c, h, w
        img = np.roll(np.roll(img, -shift_x, -1), -shift_y, -2)
        img[0, :, :, :] = np.clip(img[0, :, :, :], -mean / std,
                                  (1 - mean) / std)

        if i == 0 or (i + 1) % show_every == 0:
            show_image_tensor(img)

    return img
```

12. 最后，是时候将前面的实现整合到函数 **deep_dream()** 中了。让我们使用函数 **step_next()** 通过称为**八度**的不同尺度来实现梯度上升。

13. 从 **torchvision.models** 加载预训练的 **vgg16** 模型并打印模型结构。请注意，包括非线性 **ReLU** 激活层在内，网络中有30层。

```python
def deep_dream(model, base_img, end_layer=30,
               octave_n=6, octave_scale=1.4, control=None,
               distance=objective_func):

    octaves = [base_img]
    for i in range(octave_n - 1):
        octaves.append(ndimage.zoom(octaves[-1], (1, 1, 1.0 / octave_scale,
                                                1.0 / octave_scale), order=1))

    detail = np.zeros_like(octaves[-1])
    for octave, octave_base in enumerate(octaves[::-1]):
        h, w = octave_base.shape[-2:]
        if octave > 0:
            h1, w1 = detail.shape[-2:]
            detail = ndimage.zoom(detail, (1, 1, 1.0 * h / h1, 1.0 * w / w1),
                                 order=1)
        input_oct = octave_base + detail
        out = step_next(input_oct, model, control, end_layer=end_layer,
                       distance=distance)
        detail = out - octave_base

model = models.vgg16(pretrained=True)
# model # 打印模型结构
```

14. 使用 **torchvision.transforms** 模块来组合对图像的变换，首先将图像转换为 **pytorch张量**，然后使用 **transforms.Normalize()** 函数对张量进行归一化，该函数接受用于归一化的RGB颜色通道的均值和标准差。

15. 使用 **PIL** 库的 **Image.open()** 方法读取输入图像和引导图像，并应用组合好的变换。

16. 请注意，默认情况下，图像数据格式是 **批次、通道、高度、宽度 (BCHW)** 维度。**unsqueeze()** 函数在第一个（$0^{th}$）维度上为批次创建了一个额外的维度。

```python
img_transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
])
input_img = np.array(Image.open('images/bbt.jpg'))
guide_img = np.array(Image.open('images/cat.jpg'))
```

```python
input_tensor = img_transform(input_img).unsqueeze(0)
guide_tensor = img_transform(guide_img).unsqueeze(0)
```

下图展示了我们将要使用的输入图像（来自电视剧《生活大爆炸》）和控制（引导）图像（一只猫）：

![](img/17b0637b2571b87cf33e7a49631647a1_638_0.png)

**图 11.2：** *使用pytorch进行引导式深度梦境的输入和引导图像*

17. 如果可用，请使用GPU（通过函数 **torch.cuda.is_available()** 检查可用性）。
18. 函数 **model.cuda()** 默认将模型发送到当前设备（例如，如果可用，则为GPU）。
19. 我们希望更新图像，但不希望改变模型参数（保持它们固定）。这就是在下一个代码片段中通过 **param.requires_grad = False** 实现的：

```python
if torch.cuda.is_available():
    model = model.cuda()
for param in model.parameters():
    param.requires_grad = False
```

20. 现在，我们已准备好调用之前实现的 **deep_dream()** 函数，传入加载的模型、输入图像和控制图像，以及激活最大化的层。输出中生成的细节复杂度取决于我们尝试最大化哪一层的激活。较高的层产生复杂的特征，而较低的层则增强边缘和纹理，赋予图像一种印象派的感觉。

21. 下面的代码行首先使用VGG16的初始层之一（第8层），导致输出中产生类似边缘的特征；然后使用VGG16的深层之一（第26层），导致输出中产生来自引导图像的复杂特征（例如，猫的眼睛），如下图所示。

22. 使用GPU（例如，在Google Colab上运行）以加速代码执行。

```python
deep_dream(model, input_tensor.numpy(), 8, control=guide_tensor.numpy())
# 第8层
deep_dream(model, input_tensor.numpy(), 26, control=guide_tensor.numpy())
# 第26层
```

如果你运行前面的代码，你应该会得到如下图形：

![](img/17b0637b2571b87cf33e7a49631647a1_639_0.png)

**图 11.3：** *使用pytorch的引导式深度梦境*

## 使用感知损失的神经风格迁移

**神经风格迁移** (NST) 是一种深度学习技术，它将一张图像的艺术风格应用到另一张图像上，同时保留其内容结构。与依赖*逐像素损失*的传统方法不同，NST使用从预训练卷积神经网络（如VGG19）的高级特征图计算出的*感知损失*。SNT损失函数的关键组成部分包括*内容损失*，它衡量内容图像和风格化图像的高级特征图之间的差异；以及*风格损失*，它使用深层特征图的Gram矩阵来捕捉风格图像的纹理和风格模式。此外，有时会使用*全变分损失*来鼓励空间平滑性并去除噪声。

感知损失优于传统的逐像素损失，因为它们能更好地捕捉高级语义，确保生成的图像既保持有意义的内容又保持风格结构。这种方法由*Gatys等人*（2016年）提出，并通过使用前馈神经网络和先进的损失函数为实时应用进行了进一步改进。

## 使用预训练的pytorch模型

在本节中，我们将讨论如何使用深度学习实现NST。目标是将一张图像的**内容**与另一张图像的**风格**融合，生成一张新图像，该图像继承了内容图像的结构元素和风格图像的美学品质。在深入探讨深度学习模型之前，让我们先澄清以下关键概念：

- NST通过组合一张**内容**图像 (C) 和一张**风格**图像 (S) 来工作。
- 算法生成第三张图像 G，它将 C 的内容与 S 的风格融合。与大多数通过调整权重来训练模型的深度学习应用不同，NST直接优化图像像素以最小化一个复合损失函数。
- NST通常使用**预训练的CNN**（例如，VGG16或VGG19）进行特征提取——这是**迁移学习**的一个经典例子，其中在一个任务（例如，图像分类）上训练的模型被重新用于不同的任务（风格迁移）。

- **NST中的损失函数**：NST依赖于一个由以下组成部分构成的**元损失函数**：
  - **内容损失**：CNN的较早层检测低级特征（例如，边缘），而较深层捕捉高级特征。**中间层**是捕捉**图像内容**的理想选择，使其成为衡量内容相似性的好选择。为了计算内容损失，我们比较内容图像 $a^{(C)}$ 和生成图像 $a^{(G)}$ 在选定隐藏层的特征激活：

    $$\mathcal{L}_{\text{content}}(C, G) = \frac{1}{4 n_C n_W n_H} \sum_{\text{all entries}} (a^{(C)} - a^{(G)})^2$$

    这里，$n_W$、$n_H$ 和 $n_C$ 分别是选定隐藏层的宽度、高度和通道数。内容损失衡量 $a^{(C)}$ 和 $a^{(G)}$ 之间的差异。最小化此损失可确保 $G$ 保留 $C$ 的内容结构。
  - **风格损失**：为了捕捉风格，我们首先需要计算Gram矩阵 $G$，通过计算展开特征的点积矩阵，并衡量不同滤波器响应之间的**相关性**，从而有效地捕捉纹理和风格模式。隐藏层 $l$ 的风格损失可以表示为：

    $$\mathcal{L}_{\text{style}}^{l}(S, G) = \frac{1}{4n_C^2(n_W n_H)^2} \sum_{i=1}^{n_C} \sum_{j=1}^{n_C} (\mathcal{G}_{ij}^{(S)} - \mathcal{G}_{ij}^{(G)})^2$$

    $$\mathcal{L}_{\text{style}}^{l}(S, G) = \sum_{l} \lambda^{l} \mathcal{L}_{\text{style}}^{l}(S, G)$$

    $\mathcal{G}$：Gram矩阵
    $l$：层

    我们希望最小化图像 $S$ 和 $G$ 的Gram矩阵之间的距离。整体加权风格损失（我们希望最小化的）如上式所示，通过对各层 $l$ 的风格损失求和来表示。这里，$\lambda^{l}$ 代表层 $l$ 的权重。请记住：

    图像的风格可以使用隐藏层激活的Gram矩阵来表示。然而，通过组合多个不同层的这种表示，我们可以获得更好的结果。这与内容表示形成对比，后者通常只使用单个隐藏层就足够了。

    最小化风格损失将使图像 $G$ 遵循图像 $S$ 的风格。

- **整体损失（感知损失）：** 一个同时最小化风格和内容成本的代价函数如下：

    $$\mathcal{L}_{\text{total}}(G) = \alpha \mathcal{L}_{\text{content}}(C, G) + \beta \mathcal{L}_{\text{style}}(S, G)$$

    这个损失函数也称为**感知损失**函数 [3]，它依赖于预训练损失网络的高级特征，而不是低级的逐像素损失。

    有时，为了鼓励输出图像 $G$ 的空间平滑性，还会在感知损失的右侧凸组合中添加一个全变分正则化项 $TV(G)$。下图展示了神经网络的架构以及它通常是如何训练的：

- 这里，损失网络 ($\Phi$) 是一个在ImageNet 数据集。

- 内容表示取自 **relu3_3** 层。
- 风格表示取自 **relu1_2**、**relu2_2**、**relu3_3** 和 **relu4_3** 层。

![](img/17b0637b2571b87cf33e7a49631647a1_643_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_643_1.png)

**图 11.4：** 用于 NST 的图像转换网络
**来源：** https://cs.stanford.edu/people/jcjohns/papers/eccv16/JohnsonECCV16.pdf

然而，在本节中，我们将不使用迁移学习（如果我们使用一张内容图和一张风格图，并通过反向传播迭代更新以降低感知损失来获得风格化图像，这将特别慢）。
相反，我们将使用一些预训练的 PyTorch 模型，每个模型都经过训练以应用特定的风格图像，例如，糖果、波浪等。
由于每个神经网络模型已经过训练并专门用于特定的*风格*图像，我们将不再需要风格图像。我们只需要向预训练的神经网络（具有特定风格）提供一张*内容*图像输入，并运行特定风格迁移的推理（这将很快）。这种方法能够使用深度学习实现实时艺术风格迁移。现在，请按照以下步骤操作：

1. 让我们从导入额外的所需库、模块、函数和类开始，使用以下代码片段：

```
import cv2
import torch.nn.functional as F
import torchnet as tnt
import torchfile
from skimage.io import imread
import os, time
```

2. 下一个代码片段中的 **forward()** 函数在给定预处理后的输入图像 **x** 和模型参数 **params** 的情况下，对预训练模型执行前向传播。

3. 内部函数 **g()** 通过网络层的名称，从预训练模型中提取对应于某一层的*权重*和*偏置*值。

4. **stylize()** 函数使用变换 **tr** 预处理输入图像，并以该图像作为输入在预训练模型上运行前向传播。我们有一个对应于每种风格的预训练模型。因此，使用相应的预训练模型对输入图像运行前向传播，将输出具有相应风格的风格化图像。

5. **tnt.transform.compose()** 函数创建一系列变换（例如，缩放、转置、创建张量、添加新维度等），应用于输入图像。

6. **load_params()** 函数从磁盘加载预训练的 **torch** 模型作为 Python 字典，并将值转换为 **torch** 张量和 **torch** 变量。

现在，请参考下一个代码片段：

```python
def forward(x, params):
    def g(f, y, name, stride=1, padding=0):
        return f(y, params['%s.weight'%name], params['%s.bias'%name],
                stride, padding)

    x = F.relu(g(F.conv2d, x, 'c1', 1, 4))
    x = F.relu(g(F.conv2d, x, 'c2', 2, 1))
    x = F.relu(g(F.conv2d, x, 'c3', 2, 1))
    for i in range(1, 6):
        x += g(F.conv2d, F.relu(g(F.conv2d, x, 'r%d.c1'%i, padding=1)),
               'r%d.c2'%i, padding=1)
    x = F.relu(g(F.conv_transpose2d, x, 'd1', 2, 1))
    x = F.relu(g(F.conv_transpose2d, x, 'd2', 2, 1))
    return g(F.conv2d, x, 'd3', 1, 4).clamp(0,255)

tr = tnt.transform.compose([
    lambda x: cv2.resize(x, (0,0), fx=0.5, fy=0.5),
    lambda x: x.transpose(2, 0, 1).astype(np.float32),
    torch.from_numpy,
    lambda x: x.contiguous().unsqueeze(0),
])

def stylize(im, params):
    return forward(Variable(tr(im)), params)

def load_params(filename, verbose=False):
    params = torch.load(filename)
    for k,v in sorted(params.items()):
        params[k] = Variable(v)
    return params
```

7. 接下来，初始化风格数组（'**candy**'、'**wave**' 等）和相应的预训练模型。
8. 使用 **skimage.io** 模块中的 **imread()** 函数加载输入图像。
9. 对于每个预训练模型，执行以下操作：
    a. 使用 **load_params()** 函数加载参数。
    b. 使用 **stylize()** 函数在模型上运行前向传播。
    c. 使用转换将获得的风格化输出转换为 NumPy 数组，作为后处理步骤。
    d. 使用 **time.time()** 函数计算风格化图像所需的时间（推理耗时）。
    e. 最后，绘制输入图像和输出的风格化图像。

现在，请参考下一个代码片段：

```python
styles = ['wave', 'candy', 'feathers']
model_path = 'models/'
models = ['wave.pth', 'candy.pth', 'feathers.pth']

tr_backward = tnt.transform.compose([
    lambda x: x.byte().numpy(),
    lambda x: x.transpose(1,2,0),
])

im = imread('images/victoria.jpg')

def plot_image(im, title):
    plt.imshow(im), plt.axis('off')
    plt.title(title, size=20)

plt.figure(figsize=(20,15))
plt.subplot(2,2,1), plot_image(im, 'Input Image')

for k in range(len(models)):
    params = load_params(os.path.join(model_path, models[k]))
    start = time.time()
    stylized = stylize(im, params)
    output = tr_backward(stylized.data[0])
    end = time.time()
    print("Neural style transfer took {:.4f} seconds"
          .format(end - start))
    plt.subplot(2,2,k+2)
    plot_image(output, 'Neural Style Transfer Output with Style: ' +
               styles[k])

plt.tight_layout()
plt.show()
# Neural style transfer took 1.6850 seconds
# Neural style transfer took 1.6790 seconds
# Neural style transfer took 1.6181 seconds
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_647_0.png)

**图 11.5：** *使用 PyTorch 预训练模型的 NST*

## 使用 pytorch ONNX 模型进行实时风格迁移

**开放神经网络交换格式 (ONNX)** 是一种用于表示机器学习模型的开放标准格式。**torch.onnx 模块**可以将 PyTorch 模型导出为 ONNX。然后，该模型可以被众多支持 ONNX 的运行时中的任何一个使用 [7]。

在本节中，我们将探讨如何使用 **onnxruntime** 库导入预训练的 **onnx** 模型，使用以下代码片段。ONNX Runtime 是一个用于机器学习模型推理和训练的跨平台加速器。请按照以下步骤实现实时风格迁移：

1. 如果尚未安装，请先使用 **pip** 安装 **onnxruntime**。导入该库。
2. 加载输入（*内容*）图像并对其进行预处理：例如，使用 **cv2.resize()** 调整大小（注意，此处输入内容图像的大小需要为 224×224），通过添加批次维度将其转换为 **BCHW** 格式等，以便模型可以将其作为输入使用。
3. 加载预训练的 **onnx** 模型以应用马赛克风格，方法是使用输入*内容*图像在网络上运行预测（前向传播）。
4. 最后，对从神经网络获得的输出进行后处理，以获得最终的风格化图像。

现在，请参考下一个代码片段：

```python
#!pip install onnxruntime
import onnxruntime

content_image = plt.imread('images/me.jpg')
x = cv2.resize(content_image, (224,224))
x = np.array(x).astype('float32')
x = np.transpose(x, [2, 0, 1])
x = np.expand_dims(x, axis=0)
ort_session = onnxruntime.InferenceSession('models/mosaic-9.onnx')
ort_inputs = {ort_session.get_inputs()[0].name: x}
ort_outs = ort_session.run(None, ort_inputs)
img_out_y = ort_outs[0].squeeze()
result = np.clip(img_out_y, 0, 255)
result = result.transpose(1,2,0).astype("uint8")
stylized_image = Image.fromarray(result)
```

如果你将输入内容图像和输出风格化图像并排绘制，你应该会得到下图：

![](img/17b0637b2571b87cf33e7a49631647a1_648_0.png)

## 使用 TensorFlow Hub 进行任意风格的快速风格迁移

如前所述，如果两张图像的高级特征（由图像识别系统提取）在欧几里得距离上接近，则它们在*内容*上相似。相反，如果两张图像的低级特征表现出相似的空间统计特性（通常使用 Gram 矩阵来捕获特征相关性进行测量），则它们在*风格*上相似。以下是一些需要考虑的关键点：

- **传统的 NST** 实现依赖于迭代优化过程，该过程更新生成的图像以匹配内容图像和固定的风格图像。虽然这种方法有效，但计算成本高昂，并且没有学习可重用的绘画风格表示。为了解决这个限制，使用了一个单独的风格迁移网络 $T(\cdot)$：
  - 通常实现为具有**编码器-解码器**架构的 CNN。
  - 使用固定的*风格*图像和感知损失目标，学习从内容图像到风格化图像的转换。
  - 网络的参数通过使用一组摄影图像作为内容来最小化目标进行训练。
  - 训练后，给定内容图像 $c$，网络可以立即产生风格化输出 $\hat{x} = T(c)$。这实现了**实时推理**，但需要为每种独特的风格训练一个单独的模型。
  - 生成的网络可以以快得多的速度对图像进行艺术渲染，但必须为每种绘画风格学习一个单独的网络（正如我们在最后几个实现中看到的那样）。
- 然而，为每种绘画风格训练一个新的网络效率低下且浪费，因为绘画风格具有共同的视觉模式、颜色分布和构成语义。
- 消除这种浪费的一个技巧是构建一个**风格迁移**

## 网络采用典型的编码器/解码器架构，但针对每种绘画风格专门调整了条件实例归一化参数。

- 为此，为了对未见过的绘画风格（先前从未观察到的）执行风格化，使用了一个额外的**风格预测网络** $P(\cdot)$。它以任意风格图像 $s$ 作为输入，并为风格迁移网络 $T(\cdot)$ 预测归一化常数的嵌入向量 $\vec{S}$，该网络将照片转换为风格化的表示。

- *内容*损失和*风格*损失源自 VGG 图像分类网络表示空间中的距离。风格预测网络主要遵循 **Inception-v3** 架构。下图展示了该模型的架构 [1]：

![](img/17b0637b2571b87cf33e7a49631647a1_650_0.png)

**图 11.7：** 快速风格迁移的模型架构
**来源：** https://arxiv.org/pdf/1705.06830.pdf

在本节中，我们将再次使用预训练模型，这次来自 TensorFlow Hub (**magenta**)。然而，这次我们可以将任意风格输入图像与内容输入图像一起输入网络，以获得任意风格化效果。让我们逐步演示如何使用预训练神经网络进行快速风格迁移：

1. 让我们从导入所需的库（例如 **tensorflow2**）和所有相关依赖项开始，使用以下代码片段：

```python
import tensorflow as tf
import tensorflow_hub as hub

print("TF Version: ", tf.__version__)    # 2.8.0
print("TF-Hub version: ", hub.__version__) # 0.9.0
print("Eager mode enabled: ", tf.executing_eagerly()) # True
print("GPU available: ", tf.test.is_gpu_available()) # False
```

2. 使用 **tensorflow_hub** 模块加载预训练模型，使用以下代码片段：

```python
hub_handle = 'https://tfhub.dev/google/magenta/arbitrary-image-stylization-v1/256/2'
hub_module = hub.load(hub_handle)
```

3. 使用 **load_image()** 函数加载和预处理图像：
   a. 将图像转换为 **float32** NumPy 数组。
   b. 添加批次维度。
   c. 归一化到 [0,1] 范围。

4. **Content_image**、**style_image** 和 **stylized_image** 都应为 BHWC 格式的 4-D 张量，形状为 **[batch_size, image_height, image_width, 3]**。

```python
def load_image(image_path, image_size=(256, 256), preserve_aspect_ratio=True):
    img = plt.imread(image_path).astype(np.float32)[np.newaxis, ...]
    img = img / img.max()
    img = tf.image.resize(img, image_size, preserve_aspect_ratio=True)
    return img

content_image = load_image('images/me.jpg', (512,512))
style_image = load_image('images/bharatmata.png')
```

5. 最后，通过使用以下代码块调用 **hub_module()** 函数，传入输入的内容和风格图像，运行*推理*并获得预测的风格化图像：

```python
start = time.time()
outputs = hub_module(tf.constant(content_image), tf.constant(style_image))
stylized_image = outputs[0]
print('Time taken to run inference: {}'.format(time.time() - start))
# Time taken to run inference: 5.438430309295654
```

如果你使用以下给定的内容图像，以及以下两个不同的风格图像（即 *abstraction* 和 *Bharatmata*）运行预测，并绘制输入的内容、风格和输出的风格化图像，你应该会得到如下输出图：

![](img/17b0637b2571b87cf33e7a49631647a1_652_0.png)

**图 11.8：** 使用来自 TensorFlow Hub 的预训练模型进行快速神经风格迁移

## 使用预训练的 pytorch **模型**进行图像着色

在本节中，你将学习如何使用几种不同的预训练 **pytorch** 模型，给定一张黑白（灰度）图像，自动获得一张逼真的彩色图像。通常，采用**自监督学习**的计算机视觉流程涉及执行两项任务：一项*前置任务*和一项*真实（下游）任务*。自监督模型通过从输入数据生成自己的训练标签来学习有用的表示。**图像着色**非常适合这种方法，因为模型可以在训练期间使用全彩图像训练，从灰度输入（亮度）预测颜色通道（色度），但在推理时仅使用灰度图像。图像着色是自监督学习中的一个经典前置任务，其目标是为灰度图像重建合理的颜色信息。

由于灰度与颜色之间的映射本质上是模糊且非确定性的（例如，一辆车可能是红色、蓝色或绿色），同一输入可能存在多种有效的着色结果。因此，该任务是欠定的，模型必须学习关于世界的先验知识以选择逼真的输出。对于可能呈现多种颜色的对象，网络可能会平均这些可能性，产生中性（例如，灰白色）的输出。最近的研究通过使用潜在变量和变分自编码器提高了结果的多样性。

### 使用 DeOldify

对于给定的像素图像，自动着色可以简单地看作是从 $\mathbb{R}^N$ 到 $\mathbb{R}^{N\times3}$ 的回归（涉及从亮度预测 RGB 值）。但使用*亮度-色度*颜色空间（旨在分别提取*亮度*：强度和*色度*：颜色信息，分别编码在第一个分量和另外两个分量中），问题可以简化为从 $\mathbb{R}^N$ 到 $\mathbb{R}^{N\times2}$ 的回归。

存在几种不同的亮度-色度颜色空间，例如 CIELAB（**国际照明委员会 Lab** - 一个感知均匀的颜色空间，其中 **L** 代表亮度，**a** 和 **b** 代表颜色对立维度）、YUV（**亮度 (Y)** 和 **色度 (U, V)** - 一种将亮度 (Y) 与颜色分量 (U, V) 分离的颜色空间，用于视频和图像压缩中的高效编码）等等。

设 $u$ 为大小为 $N$ 的灰度图像。直接从 $YUV$ 空间中提取第一个分量，$u_Y = u$，并学习一个变换 $F: R^N \rightarrow R^{2 \times N}$，使得 $(\hat{u}_U, \hat{u}_V) = F(u_Y)$，其中 $\hat{u}_U$ 和 $\hat{u}_V$ 是 YUV 空间中估计的第二和第三个分量。这个问题的欠定结构导致了无穷多的解，这很好地模拟了自动着色问题的模糊特征。目标是从所有可能的解中选择一个逼真的解。以下是 DeOldify 的几个关键方面：

- DeOldify 建立在将着色与分类联系起来的思想之上，但置于*迁移学习*的背景下。
- 它是一种端到端的基于 CNN 的方法。原始方法以三个不同版本呈现：*视频*、*稳定*和*艺术*。
- 使用 **GAN** 对图像进行着色。生成器为灰度输入添加颜色，而判别器（批评器）批评生成的颜色并将其分类为*假*或*真*。
- 该方法使用预训练的 **ResNet**（ResNet34 用于视频/稳定版，ResNet101 用于艺术版）作为其网络架构的主干（对应于编码部分），训练期间用于优化的损失函数涉及预训练 VGG 网络的中间特征图。
- 损失函数的灵感来源于风格迁移中使用的特征重建损失。
- 整个网络是一个 **U-Net**，这是分割问题的经典架构。
- *生成器*是一个预训练的 U-Net，经过修改以包含**谱归一化**和**自注意力**。
- 该方法取得了非常出色的结果。更令人惊讶的是，它在视频上也产生了非常好的时间一致性结果，而只是逐帧处理，没有添加任何时间稳定过程。

下图展示了该网络的架构 [4]：

![](img/17b0637b2571b87cf33e7a49631647a1_655_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_655_1.png)

**图 11.9：** *DeOldify 模型的架构*
**来源：** https://www.ipol.im/pub/art/2022/403/article_lr.pdf

- 网络从 $R$、$G$ 和 $B$ 预测归一化的分量 $U$ 和 $V$，并且在将图像转换回 $RGB$ 后应用反归一化过程（因为预训练的 **ResNet/VGG** 要求其输入图像为 $RGB$ 格式）。

该模型还使用了以下技术：

- **自注意力层：** 通过允许任何像素影响任何其他像素，增强了网络建模长程空间依赖性的能力。其残差实现允许可选集成。参考下图：

## 11.3 图像着色

### 11.3.1 使用 DeOldify 进行图像着色

**图 11.10：** *自注意力层示意图*

- **常规训练：** 用于训练的损失函数灵感来源于特征重建损失，定义如下，采用 $\ell_1$ 损失（对异常值不那么敏感）：

$$\ell(x, y) = \lambda_0 \|x - y\|_1 + \sum_{j \in J} \lambda_j \|\phi_j(x) - \phi_j(y)\|_1$$

$\phi$：预训练的 VGG 网络
$x$：输入图像

- **渐进式训练：** 在训练过程中，图像尺寸逐步增大。其基本思想是，先在小图像上训练，让网络学习大规模图像结构，随着训练图像分辨率的提高，网络将学习越来越小的结构。

- **谱归一化：** 添加到除最后一个上采样层卷积之外的所有卷积层，以稳定网络训练。它能提供更稳定的结果。

- **后处理：** 在推理阶段，预测的彩色图像被转换为 YUV 格式，仅保留色度分量 $U$ 和 $V$。然后，这些分量与从原始灰度图像得到的亮度分量 Y 拼接，得到的图像再转换回 *RGB* 格式。

- **NoGAN 训练**：结合了有监督的分类器训练和*对抗训练*。训练一个二元分类器来检测*真实的*与*生成的*着色。这个判别器随后在 GAN 框架中被重用。它并非从一开始就依赖对抗损失，而是定期评估中间生成器模型，从而在不进行完整对抗循环的情况下进行优化。

GAN 框架鼓励生成器学习哪些颜色能使图像看起来逼真。如果它反复分配不真实的色调（例如，所有衣服都是棕色），判别器就会察觉。随着时间的推移，两个模型都会改进，产生越来越逼真的着色。因此，简单的直觉是，GAN 正在有效地为你学习损失函数。现在，让我们探索如何使用预训练的 **DeOldify** 模型 [6] 为灰度图像着色，请遵循以下步骤：

1. 首先克隆所需的仓库并导航到所需文件夹。

```
!git clone https://github.com/jantic/DeOldify.git DeOldify
%cd DeOldify
```

2. 让我们首先设置要加载预训练（**pytorch**）模型的设备，设备选项有 CPU、GPU0、...、GPU7（取决于你拥有的 GPU 数量），使用 **deoldify.device**。

3. 从 **deoldify.visualize** 模块导入所有内容，以可视化输出的着色模型。

```
#!pip install ffmpeg-python
#!pip install yt_dlp
from deoldify import device
from deoldify.device_id import DeviceId
device.set(device=DeviceId.CPU)
from deoldify.visualize import *
```

4. 调用函数 **get_image_colorizer()** 获取 **colorizer** 的 **artistic** 版本实例，使用以下代码行：

```
colorizer = get_image_colorizer(artistic=True)
```

5. 最后，使用 **colorizer** 对象的 **get_transformed_image()** 方法获取输出的着色图像。该方法接受灰度输入图像文件名，以及 **render_factor** 和 **watermarked** 参数。
    a. **render_factor** 参数的默认值经过精心选择，应该适用于大多数场景。这决定了图像着色部分的渲染分辨率。
    b. 较低的分辨率渲染更快，颜色也往往看起来更鲜艳。特别是较旧和质量较低的图像，通常通过降低渲染因子会受益。
    c. 较高的渲染因子通常更适合较高质量的图像，但颜色可能会略微变淡。
    d. **watermarked** 布尔参数默认选择 **True**，会在图像左下角放置一个调色板水印图标。这旨在作为一种标准方式，向查看图像的其他人传达该图像是由 AI 着色的。

6. 将输入的灰度图像与输出的着色图像并排绘制。

```
render_factor = 35
imfile = '../images/butterfly.jpg'
out_img_deoldify = colorizer.get_transformed_image(imfile, \n                render_factor=render_factor, watermarked=False)

plt.figure(figsize=(15,7))
plt.gray()
plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
plt.subplot(121), plt.imshow(plt.imread(imfile)), plt.axis('off'), \nplt.title('original', size=20)
plt.subplot(122), plt.imshow(out_img_deoldify), plt.axis('off'), \nplt.title('colorized (DeOldify)', size=20)
plt.rcParams.update({'font.size': 15,})
plt.text(475, 20, 'render_factor: ' + str(render_factor), color='white', \n         backgroundcolor='black')
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

**图 11.11：** 使用 DeOldify 进行图像着色

### 11.3.2 使用 CIC 进行图像着色

**彩色图像着色 (CIC)** 是另一种全自动方法，能为灰度图像产生鲜艳且逼真的着色。这个着色任务被视为自监督特征学习的强大前置任务，充当跨通道编码器 [2]。让我们看看以下几点：

- 使用的颜色空间是 CIELAB 颜色空间。给定一个具有强度通道 $X$（$L$）的输入灰度图像，目标是学习到两个相关颜色通道 $Y$（$ab$）的映射。
- 网络架构如下图所示。每个 **conv** 层指的是一个由 2 或 3 个重复的**卷积**和 **ReLU** 层组成的块，后跟一个 **BatchNorm** 层。网络没有池化层，仅在 **conv** 块之间根据需要使用空间下采样或上采样。

**图 11.12：** *CIC 的网络架构*
**来源：** [https://arxiv.org/pdf/1603.08511.pdf](https://arxiv.org/pdf/1603.08511.pdf)

- 简单的 $L_2$ 损失对颜色化问题固有的模糊性和多模态性质不鲁棒（导致平均效应，倾向于产生灰暗、不饱和的结果）。因此，改用多项式分类（*交叉熵*）损失。该问题被视为多项式分类（在像素尺度上）。
- **ab** 输出空间被量化为网格大小为 10 的箱，并保留 $Q = 313$ 个值，即那些在色域内的值。对于给定的输入 $X$，学习一个映射 $\hat{Z} = G(X)$ 作为可能颜色的概率分布，其中 $Q$ 是量化 **ab** 值的数量，$Z$ 是使用软编码方案从真实颜色 $Y$ 转换而来的向量。
- 在输出空间中选择 $Y_{h,w}$ 的 5 个最近邻，并使用高斯核（$\sigma = 5$）根据它们与真实值的距离按比例加权。
- 通过在训练时根据像素颜色的稀有性重新加权每个像素的损失来解决类别不平衡问题。
- 最后，概率分布 $\hat{Z}$ 通过函数 $\hat{Y} = H(\hat{Z})$ 映射到颜色值 $\hat{Y}$（在 **ab** 空间中）。
- **类别概率到点估计：** 可以选择每个像素预测分布的众数（提供鲜艳但有时空间不一致的结果）或均值（产生空间一致但不饱和的结果）。

- 使用**感知真实性**（通过 **Amazon Mechanical Turk** 或 **AMT** 评估，这是一种众包评估方法，由人类标注者评估生成图像或视频的真实性）和**语义可解释性**（使用 VGG 分类）指标进行模型评估。通过将伪造的着色图像输入 VGG 分类器进行测试。如果分类器表现良好，则意味着着色是准确的。
- 该模型通常能对旧的黑白照片产生良好的着色，即使这些旧照片的低级图像统计与现代照片的统计差异很大。

这里我们将仅使用预训练的 CIC 模型，通过以下代码片段对灰度图像进行着色。请遵循以下步骤，使用 CIC 获得着色的灰度图像：

1. 首先克隆所需的仓库并导航到所需文件夹。

```
!git clone https://github.com/richzhang/colorization.git
!pip install requirements.txt
%cd colorization
```

2. 从 **colorizers** 模块导入所有内容。加载 **eccv16()** 和 **siggraph17()** 着色模型，使用*预训练*权重。
3. 如果可用，将模型移动到 *GPU*。
4. 使用以下代码片段加载并预处理输入的灰度图像，并在可用时移动到 GPU：

```
from colorizers import *
colorizer_eccv16 = eccv16(pretrained=True).eval()
colorizer_siggraph17 = siggraph17(pretrained=True).eval()
if torch.cuda.is_available():
    colorizer_eccv16.cuda()
    colorizer_siggraph17.cuda()
img = load_img(imfile)[...,:3]
(tens_l_orig, tens_l_rs) = preprocess_img(img, HW=(256,256))
if torch.cuda.is_available():
```

tens_l_rs = tens_l_rs.cuda()

+   5. 使用预处理后的输入调用着色模型。着色器输出256×256的*ab*图。
6. 后处理、调整大小并与原始*L*通道拼接，然后将它们移至CPU。
7. 绘制输入灰度图像和使用上述两种模型获得的输出彩色图像。

```
out_img_eccv16 = postprocess_tens(tens_l_orig, colorizer_eccv16(tens_l_rs).cpu())
out_img_siggraph17 = postprocess_tens(tens_l_orig, colorizer_siggraph17(tens_l_rs).cpu())
```

```
plt.figure(figsize=(20,7))
plt.subplots_adjust(0, 0, 1, 0.95, 0.05, 0.05)
plt.subplot(131), plt.imshow(img), plt.axis('off')
plt.title('original', size=20)
plt.subplot(132), plt.imshow(out_img_eccv16), plt.axis('off')
plt.title('colorized (ECCV 16)', size=20)
plt.subplot(133), plt.imshow(out_img_siggraph17), plt.axis('off')
plt.title('colorized (SIGGRAPH 17)', size=20)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_662_0.png)

## 使用t-SNE在二维空间中可视化VGG16特征并用SVM进行分类

在本节中，我们将学习如何使用预训练的深度神经网络模型VGG16从图像中提取特征，并使用一种称为t-SNE的降维技术在二维空间中可视化这些特征。我们将使用来自*Kaggle*的*狗*与猫数据集中的图像。我们将看到VGG16特征保留了图像之间的语义相似性，即来自同一类别（类别）的图像在二维空间中会显得更近，而来自不同类别的图像通常会相距更远。现在，请按照以下步骤进行演示：

+   1. 让我们从以下链接下载图像数据集开始：[https://www.kaggle.com/c/dogs-vs-cats](https://www.kaggle.com/c/dogs-vs-cats)。
    a. 首先，如果你还没有Kaggle账户，你需要创建一个。
    b. 登录你的Kaggle账户，创建一个API令牌并将其下载为**JSON**文件。
    c. 使用Google Colab：
        i. 导航到[https://colab.research.google.com/](https://colab.research.google.com/)并在浏览器中打开它。
        ii. 创建一个笔记本，上传Kaggle API令牌**JSON**文件。
        iii. 如果尚未安装，你需要安装**kaggle**包。
        iv. 输入以下命令并运行以下载数据集：

```
! pip install kaggle
! mkdir ~/.kaggle
! cp kaggle.json ~/.kaggle/
! kaggle competitions download -c dogs-vs-cats
! unzip dogs*.zip
! unzip train.zip
```

一个**zip**文件将被下载，解压它，它将创建几个**zip**文件**train.zip**和**test.zip**。解压缩**train.zip**图像；它将创建以*cat*（**cat*.jpg**）和*dog*（**dog*.jpg**）开头的图像文件，分别对应猫和狗的图像。训练档案包含约25,000张狗和猫的图像。

+   2. 在创建的Colab笔记本中运行以下所有代码，将运行时类型设置为**GPU**以加速处理。
3. 让我们从使用以下代码片段导入所需的库开始：

```
import tensorflow
import tensorflow.keras
from tensorflow.keras.preprocessing import image
from tensorflow.keras.applications.imagenet_utils import \
    decode_predictions, preprocess_input
from tensorflow.keras.models import Model
from tensorflow.keras.applications import VGG16
from tensorflow.keras.preprocessing import image
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.metrics import classification_report, \
    confusion_matrix, ConfusionMatrixDisplay
from sklearn.manifold import TSNE
import matplotlib.pylab as plt
from matplotlib.offsetbox import OffsetImage, AnnotationBbox
import numpy as np
import pandas as pd
from glob import glob
from random import choices
```

4. 现在，让我们使用下一个代码片段加载在**imagenet**图像上预训练的VGG16模型。这里我们将使用来自模块**tensorflow.keras.applications**的预训练VGG16模型。下图展示了深度神经网络的架构及其不同的层：

![](img/17b0637b2571b87cf33e7a49631647a1_664_0.png)

**图11.14：** *VGG-16架构（Keras）*

a. 使用**VGG16()**实例化一个在**imagenet**上预训练的VGG16模型。
b. 注意参数**include_top**设置为**True**，这将包括最后两个全连接（**fc**）层；我们将使用最后一个作为特征提取器。
c. 使用**Model()**创建一个Keras模型，该模型接受与原始VGG16模型相同的输入，但输出来自第二个全连接层的激活。使用函数**model.get_layer()**按名称（**fc2**）提取对应层的特征（一个维度为4096的向量），如下代码片段所示：

```
model = VGG16(weights='imagenet', include_top=True)
feat_extractor = Model(inputs=model.input, \
                     outputs=model.get_layer("fc2").output)
# feat_extractor.summary()
```

5. 通过遍历**train**文件夹读取图像文件名，使用库**glob**中的函数**glob()**按文件扩展名（例如，仅**jpg**图像）进行过滤。
6. 使用**np.random.choices()**函数从所有图像中随机选择*n* = 1024张猫图像和*n* = 1024张狗图像。将相应的基本事实标签（类别名称）存储在变量**labels**中。这里我们仅随机选择2048张图像用于演示目的。

```
n = 1024
np.random.seed(1)
labels = ['cat']*n + ['dog']*n
images = np.random.choice(glob('train/cat*.jpg'), n, replace=False).tolist() + \
        np.random.choice(glob('train/dog*.jpg'), n, replace=False).tolist()
len(images)
# 2048
```

7. 使用**load_img()**函数加载所选图像（调整为224×224×3，由**target_size**指定）。创建一个大小为2048的批次，并使用**predict()**函数通过预训练的VGG16网络运行*前向传播*，从**fc2**层提取所有图像的特征（每张2048张图像的特征向量长度为4096），如下代码块所示：

```
x = np.zeros((len(images),224,224,3))
for i in range(len(images)):
    x[i] = image.load_img(images[i], target_size=(224,224))
feats = feat_extractor.predict(x)
print(feats.shape)
# (2048, 4096)
```

8. 现在，让我们介绍一种流行的*无监督*和*非参数*降维算法，称为**t-SNE**，常用于在二维空间中可视化高维特征向量：

+   a. 该算法保留局部结构（邻域），并最小化高维和低维成对亲和度之间的*KL散度*。优化使用梯度更新，如*图11.15*所示。
    b. 困惑度是一个关键的超参数，它决定了考虑的最近邻数量。
    c. 该算法模拟粒子系统中的吸引力和排斥力，将相似的数据点放置在彼此附近。

下图显示了**t-SNE**的数学模型：

![](img/17b0637b2571b87cf33e7a49631647a1_666_0.png)

**图11.15：** *用于非参数降维的t-SNE*

**来源：**
https://www.jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf

9. 这里，我们将使用模块**sklearn.manifold**中的函数**TSNE()**，使用以下代码片段将特征向量的维度从4096降低到2（设置**n_components=2**）。让我们使用嵌入的随机初始化，将**perplexity**设置为3（尝试此超参数的不同值，看看对降维的影响），并将**learning_rate**设置为**auto**：

```
tsne = TSNE(n_components=2, learning_rate='auto', init='random', perplexity=3)
feats_2d = tsne.fit_transform(np.array(feats))
df = pd.DataFrame({'tsne-2d-one': feats_2d[:,0], 'tsne-2d-two': feats_2d[:,1], \
                   'label': labels})
df.head()
```

下图显示了**DataFrame**，其中每个数据点是图像的二维**t-SNE**表示，以及基本事实标签。

| | tsne-2d-one | tsne-2d-two | label |
|---|---|---|---|
| 0 | 15.748092 | 9.109365 | cat |
| 1 | 19.970919 | -15.171882 | cat |
| 2 | 33.246052 | 10.163391 | cat |
| 3 | 11.935716 | -7.471368 | cat |
| 4 | 34.340569 | -4.774371 | cat |

**图11.16：** *包含二维t-SNE特征和类别标签的DataFrame*

现在，让我们使用以下代码片段探索是否可以使用这些二维特征正确分类猫和狗。以下是代码的详细解释：

+   1. 将样本图像拆分为*训练*和*测试*数据集（使用模块**sklearn.model_selection**中的**train_test_split()**函数）。
2. 在训练集上使用*线性*核训练支持向量机分类器（从**sklearn.svm**实例化**SVC()**）

数据集（带有训练标签）。

3.  使用分类器对象的 **predict()** 方法，对未见过的*测试*图像进行*预测*，以确定其类别。
4.  显示*混淆矩阵*和*分类报告*，以评估分类器的性能。
5.  可以看到，在小规模测试样本上，准确率相当高（92%）。

现在，请参考以下代码片段：

```
X = df.values
X = X[:, :2]
y = df.label.values
X_train, X_test, y_train, y_test = train_test_split(X, y,
                                                    test_size=0.33, random_state=42)
clf = SVC(kernel="linear").fit(X_train, y_train)
y_pred = clf.predict(X_test)
cm = confusion_matrix(y_test, y_pred, labels=clf.classes_)
disp = ConfusionMatrixDisplay(confusion_matrix=cm,
                              display_labels=clf.classes_)
disp.plot()
plt.show()
print(classification_report(y_test, y_pred))
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

![](img/17b0637b2571b87cf33e7a49631647a1_669_0.png)

precision    recall  f1-score   support

         cat       0.91      0.93      0.92       346
         dog       0.93      0.90      0.92       330

    accuracy                           0.92       676
   macro avg       0.92      0.92      0.92       676
weighted avg       0.92      0.92      0.92       676

**图 11.17：** *添加标题*

6.  最后，绘制通过 **t-SNE** 对 **VGG16** 特征向量进行降维后得到的二维点。根据点的类别标签使用不同的颜色。使用 **AnnotationBbox()** 在图上绘制与二维点对应的一些图像，如以下代码片段所示。
7.  注意这些点在二维空间中是如何被很好地区分开的。对应猫图像的点位于一侧，而对应狗图像的点位于另一侧。
8.  使用训练好的 **SVC** 分类器绘制决策面和决策边界（此部分留作练习）。你应该会得到类似下面*图 11.18*的图形。

现在，请参考以下代码片段：

```
plt.figure(figsize=(20,20))
ax = plt.gca()
sns.scatterplot(x="tsne-2d-one", y="tsne-2d-two", hue="label",
                palette=sns.color_palette("hls", 10), data=df, legend="full", alpha=0.7)
```

```
artists = []
x, y = np.atleast_1d(df['tsne-2d-one'].values, df['tsne-2d-two'].values)
for i, row in df.iterrows():
    if random() > 0.95: # plot images 5% of the times
        ab = AnnotationBbox(OffsetImage(
            cv2.resize(plt.imread(images[i]), (50,50)), zoom=1),
            (row['tsne-2d-one'],row['tsne-2d-two']), xycoords='data', frameon=False)
        artists.append(ax.add_artist(ab))
ax.update_datalim(np.column_stack([x, y]))
ax.autoscale()
```

请参考下图：

![](img/17b0637b2571b87cf33e7a49631647a1_670_0.png)

**图 11.18：** 使用SVC的二元猫狗分类器的决策面/决策边界

## 从图像创建点云

**点云**是空间中离散的数据点集合。这些点可以代表一个三维形状或物体。每个点的位置都有其笛卡尔坐标集（x, y, z）。与二维图像相比，三维点云数据提供了丰富的几何、形状和尺度信息。它受光照变化和遮挡的影响较小，因此在场景理解方面具有极高的价值。三维点云语义分割广泛应用于自动驾驶、机器人和增强现实等领域。例如，在自动驾驶汽车的背景下，它有助于车辆解释和理解其周围环境。

在本节中，你将学习如何从图像创建**点云**。我们将分两步进行：

1.  从给定的输入 **RGB** 图像创建**深度图**（密集预测）**RGB-D** 图像。
2.  从**深度图**生成**点云**。

## 使用视觉变换器创建深度图

**密集预测**或**深度图**表示场景点到相机的距离。在本节中，我们将使用一个预训练的**视觉变换器**架构，具体是**单目深度估计（MiDaS）**，它在生成密集深度预测方面非常有效。该架构擅长消除复杂视觉内容的歧义，并生成细粒度的深度估计。以下*图 11.19*展示了该深度学习模型的架构[10]：

![](img/17b0637b2571b87cf33e7a49631647a1_671_0.png)

*图 11.19：用于密集预测的视觉变换器*

**来源：** [https://arxiv.org/pdf/2103.13413.pdf](https://arxiv.org/pdf/2103.13413.pdf)

以下是对上图的简要说明：

-   输入图像通过提取*不重叠的图块*，然后对其展平表示进行线性投影（例如，使用 *DPT-Large*），被转换为*标记*（橙色）。
-   图像嵌入通过*位置嵌入*进行增强，并添加一个与图块无关的*读取标记*（红色）。
-   标记通过多个*变换器*阶段传递，并在多个分辨率（绿色）下重新组装成类似图像的表示（特征图）。
-   *融合模块*（紫色）逐步融合和上采样表示，以生成细粒度的预测。
-   *融合块*使用*残差卷积*单元组合特征，并对特征图进行上采样。

现在，让我们深入了解实际实现，需要遵循以下关键步骤：

1.  首先，像往常一样导入所需的库和模块。

```
import open3d as o3d
import torch
import cv2
from glob import glob
import matplotlib.pylab as plt
```

2.  **MiDaS** ([https://pytorch.org/hub/intelisl_midas_v2/](https://pytorch.org/hub/intelisl_midas_v2/)) 从单张图像估计相对逆深度。它依赖于 **timm** 库，因此需要先安装。
3.  使用 **glob.glob()** 函数遍历文件夹，从文件夹 **images/pcl/input** 中逐个读取 **JPEG** 图像。
4.  加载一个预训练模型（例如，**MiDaS v3 - Large**，它提供更高的精度但推理速度较慢）。
5.  根据使用的是大型还是小型模型，加载并应用适当的图像变换（例如，调整大小和归一化）。
6.  如果可用，将模型和张量移动到 **GPU**，以加快处理速度。
7.  生成深度图预测，并将其调整回原始图像分辨率。
8.  使用 **plt.imsave()** 保存生成的深度图。

现在，请参考以下代码片段：

```
#! pip install timm
model_type = "DPT_Large"

for filename in glob('images/pcl/input/*.jpg'):

    img = cv2.imread(filename)
    img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

    midas = torch.hub.load("intel-isl/MiDaS", model_type)

    device = torch.device("cuda") if torch.cuda.is_available() else \
                        torch.device("cpu")
    midas.to(device)
    midas.eval()

    midas_transforms = torch.hub.load("intel-isl/MiDaS", "transforms")

    transform = midas_transforms.dpt_transform
    input_batch = transform(img).to(device)
    with torch.no_grad():
        prediction = midas(input_batch)
        prediction = torch.nn.functional.interpolate(
            prediction.unsqueeze(1),
            size=img.shape[:2],
            mode="bicubic",
            align_corners=False,
        ).squeeze()

    output = prediction.cpu().numpy()
    img = img / img.max()
    output = cv2.normalize(output, None, 0, 1, norm_type=cv2.NORM_MINMAX,
                           dtype=cv2.CV_32F)
    plt.imsave('images/pcl/col_{}'.format(filename.split('/')[-1]), img)
    plt.imsave('images/pcl/depth_{}'.format(filename.split('/')[-1]), output)
```

## 使用Open3D从深度图创建点云

现在，让我们学习如何使用 **Open3D** 库从**深度图**图像创建**点云**。这个过程涉及结合颜色和深度数据，以产生场景的三维空间表示。让我们逐步进行：

1.  第一步是使用 **open3d.geometry** 模块中的 **RGBDImage.create_from_color_and_depth()** 函数，将一张RGB图像与其对应的深度图像（在上一节中为给定输入图像获得）结合起来。这创建了一个RGB-D图像，其中深度被编码为一个额外的通道。
2.  让我们使用以下代码片段可视化几张RGB图像的**深度图**：

```
for imf in ['victoria', 'whale']:
    im = plt.imread("images/pcl/col_{}.jpg".format(imf))
    color_raw = o3d.io.read_image("images/pcl/col_{}.jpg".format(imf))
    depth_raw = o3d.io.read_image("images/pcl/depth_{}.jpg".format(imf))
    rgbd_image = o3d.geometry.RGBDImage.create_from_color_and_depth(color_raw, depth_raw)

    plt.figure(figsize=(15,10))
    plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
    plt.subplot(121), plt.title('input color image', size=20), plt.imshow(im)
    plt.subplot(122)
    plt.title('depth-map image obtained with deep learning model', size=20)
    plt.imshow(rgbd_image.depth, cmap='nipy_spectral'), plt.axis('off')
    plt.show()
```

如果你运行上述代码片段，你应该会得到如下图所示的结果：

## 11.2.2 从深度图创建点云

**图 11.20：** *使用 Open3D 从深度图创建点云*

3.  有了 **RGB-D** 图像后，我们现在来计算其**点云**。要计算的点云也称为2.5D**点云**，因为它是由2D深度图像估计的，而不是像*LIDAR*这样的全3D传感器。以下是计算点云的步骤：

    a.  **深度相机标定：** 首先，让我们标定（估计**内参**）深度相机，以计算相机矩阵，然后用它来计算点云。这里，我们将使用Open3D内置的常见设备（如*PrimeSense*）的内参。标定矩阵*M*是一个3×3矩阵，如*图 11.21*所示。

    b.  **点云计算：** 使用*图 11.21*中所示的公式，将深度像素(*u*, *v*)从深度图像的2D坐标系转换到深度相机的3D坐标系(*x*, *y*, *z*)，其中*depth*(*x*, *y*)是从深度图像获得的(*x*, *y*)处的深度值[9]。

4.  让我们使用函数**o3d.camera.PinholeCameraIntrinsic()**打印获得的相机内参。可以看到，相机在x和y轴上的焦距均为525，光心位于(319.5, 239.5)。

```python
camera_intrinsic = o3d.camera.PinholeCameraIntrinsic(
    o3d.camera.PinholeCameraIntrinsicParameters.PrimeSenseDefault)
print(camera_intrinsic.intrinsic_matrix)
# [[525.  0. 319.5]
# [  0. 525. 239.5]
# [  0.   0.   1. ]]
```

5.  使用类**o3d.geometry.PointCloud**的工厂（静态）方法**create_from_rgbd_image()**，从输入**RGBD**图像和相机内参矩阵创建**点云**，如以下代码片段所示。给定图像坐标(*u*, *v*)处的深度值*d*，对应的3D点(*x*, *y*, *z*)按*图 11.21*所示计算。

6.  **后处理**：翻转返回的点云（使用*反射矩阵*）。否则，它将是倒置的。

7.  可视化从RGBD图像创建的点云，如*图 11.22*所示。

```python
pcd = o3d.geometry.PointCloud.create_from_rgbd_image(rgbd_image,
    camera_intrinsic)
pcd.transform([[1, 0, 0, 0], [0, -1, 0, 0], [0, 0, -1, 0], [0, 0, 0, 1]])
vis = o3d.visualization.Visualizer()
vis.create_window()
vis.add_geometry(pcd)
o3d.visualization.ViewControl.set_zoom(vis.get_view_control(), 0.5)
vis.run()
```

如果你运行前面的代码片段，你应该会得到如下图形：

**图 11.22：** 使用 Open3D 生成点云

## 11.3 使用 opencv-python 实现增强现实

**增强现实**（AR）旨在将虚拟信息（例如文本、图形等）与真实世界对象集成，以增强环境。它增加了用户与真实世界交互的价值，这与**虚拟现实**（VR）中的模拟相反。AR使用现有的真实世界环境并添加额外的虚拟信息；换句话说，它向用户在其自然环境中呈现虚拟对象。例如，正在查看其智能手机/平板电脑屏幕的用户将能够使用AR增强应用程序查看他们正在查看的事物的增强信息。

在本节中，我们将使用**opencv-python**创建从网络摄像头（例如笔记本电脑摄像头）获得的（实时）AR增强帧。一个3D马模型对象将根据书的位置和方向，被添加到视频帧中书的表面之上（用作*标记*图像——一个预定义的、可识别的图像，用作在相机帧内放置虚拟对象的参考点）。以下是创建AR增强*网络摄像头*环境的关键步骤：

1.  使用**opencv-python**开始用网络摄像头捕获视频帧。
2.  将书的正面（对应于*标记*图像）放在相机前（以不同的姿态），以便可以检测到它。
3.  通过在书的表面之上添加3D*对象*模型的投影来增强网络摄像头环境。

现在，让我们仔细执行以下详细步骤，以设置*标记*图像并加载用于AR的3D模型对象：

1.  首先导入实现所需的库。

```python
import numpy as np
import cv2
import matplotlib.pylab as plt
from IPython.display import display, Image
```

2.  使用下一行代码指定*标记*图像文件（一本书的封面JPEG图像）和*3D对象模型*（一个**Wavefront OBJ**文件）：

```python
marker, model3d = 'images/book_cover.jpg', 'models/horse.obj'
```

下图显示了书的封面图像，将用作视频帧中的*标记*，以及3D*马*对象模型（将被渲染并投影到帧上），用于创建AR增强环境：

3.  以下代码片段中定义的类**OBJ**在实例化时加载一个**Wavefront OBJ**文件（构造函数**init()**实现了一个简化的OBJ文件解析器）。

4.  从*图 11.24*所示的Wavefront OBJ文件格式（一种广泛使用的纯文本文件格式，用于表示3D几何）可以看出，一个3D模型OBJ文件包含不同的部分，如**顶点(v)**、**顶点法线(vn)**、**纹理坐标(vt)**、**面(f)**等，这些需要分别处理和存储。以'#'开头的行表示注释，在解析OBJ文件时将被忽略。

5.  类OBJ将用于加载3D马模型对象。文件内容的部分如图所示（它显示了用文本编辑器打开*obj*文件时的样子）：

现在，请参考下一个代码片段：

```python
class OBJ:
    def __init__(self, filename, swapyz=False):
        self.vertices = []
        self.normals = []
        self.texcoords = []
        self.faces = []
        for line in open(filename, "r"):
            if line.startswith('#'): continue
            values = line.split()
            if not values: continue
            if values[0] == 'v':
                v = list(map(float, values[1:4]))
                if swapyz:
                    v = v[0], v[2], v[1]
                self.vertices.append(v)
            elif values[0] == 'vn':
                v = list(map(float, values[1:4]))
                if swapyz:
                    v = v[0], v[2], v[1]
                self.normals.append(v)
            elif values[0] == 'vt':
                self.texcoords.append(map(float, values[1:3]))
            elif values[0] == 'f':
                face = []
                texcoords = []
                norms = []
                for v in values[1:]:
                    w = v.split('/')
                    face.append(int(w[0]))
                    if len(w) >= 2 and len(w[1]) > 0:
                        texcoords.append(int(w[1]))
                    else:
                        texcoords.append(0)
                    if len(w) >= 3 and len(w[2]) > 0:
                        norms.append(int(w[2]))
                    else:
                        norms.append(0)
                self.faces.append((face, norms, texcoords))
```

创建AR环境包括以下步骤：

a. 识别参考平面（*标记*图像）。
b. 估计*单应性*（以将表面坐标系转换到目标帧坐标系）。
c. 计算*3D投影矩阵*（从*单应性*和*相机参数*）。
d. 将3D模型对象投影到视频帧（像素空间）并绘制它。

在将3D对象投影到视频帧之前，我们必须在视频帧内找到并抓取参考平面（书）表面（对应于*标记*图像）。我们将使用特征提取和匹配（使用**ORB**旋转不变快速特征检测器和描述符）来实现目标书表面的识别。从匹配点，我们可以估计*投影变换矩阵*。这些正是在步骤6.*a*和6.*b*中分别精确完成的。

让我们开始实现前面的步骤*a-d*，遵循以下步骤：

1.  定义函数**render()**，该函数将加载的3D **obj**模型渲染（投影）到当前视频**帧**中。
    a. 我们希望在参考表面（**标记**）的中间渲染模型。为此，模型点必须偏移宽度和高度的一半。

## 1. 3D **obj** 模型已加载，只需使用正确的**投影**矩阵（通过矩阵乘法，使用函数 **cv2.perspectiveTransform()**）将对应的**点**投影到视频**帧**上。

## 2. 投影完成后，使用函数 **cv2.fillConvexPoly()** 为投影后的马模型面填充颜色（例如，使用 *奶油色* 或 *巴洛米诺色*），该函数会用给定颜色（由BGR值指定）填充由输入点（**dst**）定义的凸多边形，并绘制在输入**帧**上。

现在，请参考以下代码片段：

```python
def render(frame, obj, projection, marker, feature_pts):

    for pt in np.reshape(feature_pts.astype('int32'), (-1,2)):
        frame = cv2.circle(frame, pt, 1, (0,0,255), 2)

    vertices = obj.vertices
    scale_matrix = np.eye(3) # * 3
    h, w = marker.shape

    for face in obj.faces:
        face_vertices = face[0]
        points = np.array([vertices[vertex - 1] for vertex in face_vertices])
        points = np.dot(points, scale_matrix)
        points = np.array([[p[0] + w / 2, p[1] + h / 2, p[2]] for p in points])
        dst = cv2.perspectiveTransform(points.reshape(-1, 1, 3), projection)
        cv2.fillConvexPoly(frame, np.int32(dst), (135,181,222))
    return frame
```

## 3. 定义函数 **compute_projection_matrix()** 来计算3D投影矩阵，给定*相机*标定矩阵 $A$ （**camera_parameters**）和估计的*单应性矩阵* $H$，如下一个代码片段所示。*图 11.25* 展示了计算3D投影矩阵所需的数学原理（我们需要确保为最终矩阵计算的旋转基向量是正交归一化的）：

![](img/17b0637b2571b87cf33e7a49631647a1_683_0.png)

**图 11.25：** *给定相机标定和单应性矩阵计算3D投影矩阵*
**来源：** https://bitesofcode.wordpress.com/2018/09/16/augmented-reality-with-python-and-opencv-part-2/

## 4. 该函数计算绕 $x$ 和 $y$ 轴的旋转以及平移，然后如上图所示对向量进行归一化。

## 5. 接下来，它计算从参考表面（**世界坐标**）到当前帧（**相机坐标**）的正交归一化基和3D投影矩阵。

```python
def compute_projection_matrix(A, H):

    H = H * (-1)
    R_t = np.dot(np.linalg.inv(A), H)
    R_1, R_2, R_3 = R_t[:, 0], R_t[:, 1], R_t[:, 2]
    l = np.sqrt(np.linalg.norm(R_1, 2) * np.linalg.norm(R_2, 2))
    R_1, R_2, t = R_1 / l, R_2 / l, R_3 / l
    c = R_1 + R_2
    p = np.cross(R_1, R_2)
    d = np.cross(c, p)
    R_1 = np.dot(c / np.linalg.norm(c, 2) + d / np.linalg.norm(d, 2), 1 / np.sqrt(2))
    R_2 = np.dot(c / np.linalg.norm(c, 2) - d / np.linalg.norm(d, 2), 1 / np.sqrt(2))
    R_3 = np.cross(R_1, R_2)
    projection = np.stack((R_1, R_2, R_3, t)).T
    return np.dot(A, projection)
```

最后，下一个代码片段定义了函数 **add_augmented_reality()**，它通过将投影的3D模型对象（**model3d**）添加到网络摄像头视频帧中的参考书表面（**marker**）上来创建AR环境（结合了前面描述的所有步骤）。以下是代码的详细分步解析：

- 1. 首先，让我们使用 **OBJ** 类构造函数（通过 **swapyz=True** 指定轴交换）从 **.obj** 文件加载3D模型。使用 **cv2.imread()** 函数加载灰度 **marker** 图像（书的封面 - 目标表面图像）。这是将在视频流中搜索的参考表面。
- 2. 使用函数 **cv2.ORB_create()** 实例化*有向BRIEF (ORB)* 关键点检测器。使用 **detectAndCompute()** 方法为 **marker** 图像提取特征（关键点）并计算相应的描述符。
- 3. 使用 **cv2.BFMatcher()** 实例化一个基于汉明距离的*暴力描述符匹配器*对象。
- 4. 使用 **cv2.VideoCapture()** 开始从网络摄像头捕获视频，并实时迭代读取帧（直到我们读取完总共 **max_num_frames** 帧）。此时，你需要将对应于marker图像的表面（这里是书的封面）以不同的姿态面向摄像头。
- 5. 读取*当前帧*，提取关键点和描述符，并将描述符与之前计算的 *marker* 描述符进行匹配，以识别和检测每帧中的书表面。按它们的距离排序（距离越低，匹配越好）。
- 6. 如果找到足够的匹配（匹配数量必须大于 **min_matches**，即有效识别所需的最小匹配数，这里选择为10），则使用函数 **cv2.findHomography()** 和 *RANSAC* 算法估计 **单应性** 矩阵（用于从属于参考 *marker* 的 **src_pts** 和属于 *当前帧* 的 **dst_pts** 进行投影变换），以保留提供正确估计的良好匹配（*内点*）并过滤掉剩余的不良匹配（*外点*），由返回的 **mask** 指定。
- 7. 使用函数 **compute_projection_matrix()**（从 **homography** 矩阵和 **camera_parameters**）计算3D投影矩阵，并使用之前定义的函数 **render()** 将3D模型对象投影到帧中已识别的参考表面上（以进行AR增强）。用红色圆圈在帧上绘制对应于良好匹配的关键点。
- 8. 将当前输入帧保存到输入路径（"images/ar/input/"），将AR增强后的输出帧保存到输出路径（"images/ar/output/"）。
- 9. 下一个代码块中定义的以下 **camera_parameters**（相机标定矩阵）效果良好；可以对其进行调整，甚至可以估计以获得更好的投影。

现在，请参考以下代码片段：

```python
min_matches = 10
camera_parameters = np.array([[800, 0, 320], [0, 800, 240], [0, 0, 1]])

def add_augmented_reality(marker, model3d, max_num_frames=100):
    obj = OBJ(model3d, swapyz=True)
    marker = cv2.imread(marker, 0)
    orb = cv2.ORB_create()
    kp_marker, des_marker = orb.detectAndCompute(marker, None)
    bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
    cap = cv2.VideoCapture(0)
    display_handle=display(None, display_id=True)
    num_frames = 0
    try:
        while True:
            ret, frame = cap.read()
            if not ret:
                print("Unable to capture video")
                return
            in_frame = frame.copy()
            kp_frame, des_frame = orb.detectAndCompute(frame, None)
            matches = bf.match(des_marker, des_frame)
            matches = sorted(matches, key=lambda x: x.distance)
            if len(matches) > min_matches:
                src_pts = np.float32([kp_marker[m.queryIdx].pt for m in matches]).reshape(-1, 1, 2)
                dst_pts = np.float32([kp_frame[m.trainIdx].pt for m in matches]).reshape(-1, 1, 2)
                homography, mask = cv2.findHomography(src_pts, dst_pts, cv2.RANSAC, 5.0)
                if homography is not None:
                    try:
                        projection = compute_projection_matrix(camera_parameters, homography)
                        frame = render(frame, obj, projection, marker, dst_pts[mask])
                    except Exception as err:
                        print(err)
                        pass
                cv2.imwrite('images/ar/input/frame_{:03d}.jpg'.format(num_frames), in_frame)
                cv2.imwrite('images/ar/output/frame_{:03d}.jpg'.format(num_frames), frame)
                out_frame = np.concatenate((in_frame, frame), axis=1)
                _, out_frame = cv2.imencode('.jpeg', out_frame)
                display_handle.update(Image(data=out_frame.tobytes()))
                if num_frames > max_num_frames: break
                num_frames += 1
            else:
                print("Not enough matches found: {}/{}".format(len(matches), min_matches))
    except KeyboardInterrupt:
        pass
    finally:
        cap.release()
        display_handle.update(None)
```

## 10. 使用参考表面图像和3D模型obj路径调用函数 **add_augmented_reality()**。

## 使用 moviepy 嵌入和播放视频

在本节中，我们将探讨如何使用 **moviepy** 库函数将视频片段嵌入到图像的不同区域，并创建一个合成视频片段以同时显示所有片段。请按照以下步骤操作以实现相同效果：

1.  让我们首先使用以下代码片段导入所需的库：

```python
# ! pip install moviepy
from moviepy.editor import *
from moviepy.video.tools.segmenting import findObjects
from moviepy.video.tools.subtitles import SubtitlesClip
import cv2
import numpy as np
import matplotlib.pylab as plt
from glob import glob
```

2.  加载包含我们希望显示视频片段区域的图像。显示该图像。

```python
image = "images/screen.png"
plt.figure(figsize=(10,10))
plt.imshow(cv2.cvtColor(cv2.imread(image), cv2.COLOR_BGR2RGB)),
plt.axis('off')
plt.title('Original image', size=25)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图像。该图像包含5个区域，因此我们可以在这些区域中嵌入5个不同的视频片段并同时播放它们。

![](img/17b0637b2571b87cf33e7a49631647a1_689_0.png)

**图 11.28：** 用于嵌入视频片段的封面图像

3.  使用 **moviepy** 的 **video.tools.segmenting** 模块中的 **findObjects()** 函数定位图像中的区域；它接受一个由输入图像（包含多个区域）实例化的 **ImageClip** 对象作为输入，并返回一个区域列表，每个区域代表屏幕上的一个独立对象（正如从以下代码片段的输出中可以看到的，它如预期般找到了区域）。

4.  让我们使用视频输入路径中的 **glob.glob()** 函数，找到我们希望嵌入到找到的5个区域中的5个视频文件的路径。

```python
im = ImageClip(image)
regions = findObjects(im)
print(len(regions), im.size)
# 5, (930, 773)
video_files = sorted(glob('images/vid/in/V*.mp4'))[:5]
```

## 添加字幕

如果我们愿意，可以为合成视频添加字幕。让我们使用以下函数 **create_subtitle_file()** 在输出文件夹中创建一个虚拟字幕 **.srt** 文件：

```python
def create_subtitle_file():
    with open('images/vid/out/subtitles.srt', 'w') as f:
        for i in range(20):
            f.write('{}\n00:00:{:02d},000 --> 00:00:{:02d},000\nComposite video subtitle {}\n\n'.format(i+1, i, i+1, i+1))

create_subtitle_file()
```

现在，让我们深入研究下一个代码片段（它实际执行视频嵌入），并逐步了解其工作原理：

1.  让我们加载5个视频文件；我们使用的视频帧率不同（前两个是60 fps，其余的是20 fps）。
2.  让我们首先从视频中创建5个时长相同（例如，前20秒，使用 **subclip()** 方法）且帧率相同（每秒20帧，使用 **set_fps()** 方法）的短视频片段（通过实例化 **VideoFileClip** 对象），并将视频片段保存在输出文件夹中，如下所示的代码片段所示。
3.  将每个视频片段放入其先前获得的相应区域中。
4.  从先前创建的字幕 **.srt** 文件实例化一个 **SubtitlesClip** 对象，以便我们可以为合成输出视频添加字幕。
5.  实例化一个 **CompositeVideoClip** 对象，并将视频片段与字幕结合。缩小视频（使用 **resize()**，以加速）并将合成视频保存在输出文件夹中。
6.  将合成视频文件附加到视频文件列表中。
7.  请注意，这个特定的合成过程需要相当长的时间，因此请耐心等待，直到它创建出输出视频。

现在，请参考下一个代码片段：

```python
frame_rate = 20
n_secs = 20
clips = [VideoFileClip(vf, audio=False).subclip(0, n_secs).set_fps(frame_rate) \
                for vf in video_files]

comp_clips = [c.resize(r.size)
              .set_mask(r.mask)
              .set_pos(r.screenpos)
              for c,r in zip(clips,regions[:len(clips)])]

generator = lambda txt: TextClip(txt, font='Georgia-Regular', \
                                 fontsize=24, color='white')
subtititles = SubtitlesClip("images/vid/out/subtitles.srt", generator)

cc = CompositeVideoClip(comp_clips + [subtititles.set_pos(('center','bottom'))],
                        size=im.size)
cc.resize(0.6).write_videofile("images/vid/out/composition.mp4", fps=frame_rate)

for i in range(len(clips)):
    clips[i].write_videofile('images/vid/out/Vid_{:02d}.mp4'.format(i))
    clips[i].reader.close()

video_files += ["images/vid/out/composition.mp4"]
```

8.  我们可以使用属性 **.fps (=20.0)** 双重检查输出视频片段是否具有相同的帧率，使用 **.duration** 查找片段的持续时间，并通过将它们相乘来计算每个创建的片段中的总帧数 **(=400)**（如下所示的代码块所示）。

9.  以下代码块查找片段中的最小帧数：

```python
video_clips = sorted(glob('images/vid/out/V*.mp4'))
min_len = np.inf
for c in video_clips:
    clip = VideoFileClip(c)
    num_frames = int(clip.fps * clip.duration)
    print(clip.fps, num_frames)
    # 20.0 400
    min_len = min(min_len, num_frames)
    clip.reader.close()
print(min_len)
```

10. 选择一个随机 **索引**。使用 **opencv-python** 捕获视频，并从输入视频片段和输出合成视频中提取特定的帧 **索引**（通过使用 **cv2.CAP_PROP_POS_FRAMES** 和 **index** 参数调用 **.set()** 方法）。

11. 绘制每个视频片段以及输出合成视频片段在所选索引处的帧，并显示它们，如下所示的代码块所示。

12. 使用 **VideoCapture.get()** 方法，分别使用参数 **cv2.CAP_PROP_FRAME_WIDTH**、**cv2.CAP_PROP_FPS** 和 **cv2.CAP_PROP_FRAME_COUNT**，提取视频的帧尺寸、帧率和帧数。从下一个代码片段的输出中可以看出，输出合成视频的 **fps** 为20.0，总帧数为400。

13. 从输入和输出合成视频片段中显示了第230帧，从 *图 11.29* 可以看出，字幕已添加到输出片段中。

```python
index = np.random.choice(min_len, 1)[0]
print(index)
# 230
plt.figure(figsize=(20,10))
plt.subplots_adjust(0,0,1,0.95,0.05,0.05)
i = 1
for vid in video_clips:
    cap = cv2.VideoCapture(vid)
    cap.set(cv2.CAP_PROP_POS_FRAMES, index)
    _, frame = cap.read()
    plt.subplot(2,3,i), plt.axis('off')
    plt.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB), aspect='auto')
    i += 1
    cap.release()

plt.suptitle('Frame {} from the video clips'.format(index), size=25)
plt.show()
cap = cv2.VideoCapture('images/vid/out/composition.mp4')
width  = cap.get(cv2.CAP_PROP_FRAME_WIDTH)
height = cap.get(cv2.CAP_PROP_FRAME_HEIGHT)
fps = cap.get(cv2.CAP_PROP_FPS)
total_frames = cap.get(cv2.CAP_PROP_FRAME_COUNT)

cap.set(cv2.CAP_PROP_POS_FRAMES, index)
_, frame = cap.read()
plt.figure(figsize=(20,15))
plt.imshow(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)), plt.axis('off')
plt.title('Frame {} from the composite video clip'.format(index), size=25)
plt.show()
```

如果你运行前面的代码片段，你应该会得到如下图所示的图像：

![](img/17b0637b2571b87cf33e7a49631647a1_693_0.png)

**图 11.29：** 使用 moviepy 嵌入视频片段

## 使用 GAN-CLS 从文本生成图像

在本节中，你将学习如何使用一种名为**条件潜在空间生成对抗网络（GAN-CLS）**的生成式深度学习模型，根据给定的文本描述生成鸟类图像。该模型是**深度卷积生成对抗网络（DC-GAN）**的增强版本，它整合了**文本输入**，而不仅仅是类别标签，从而能够生成与给定句子视觉匹配的图像[14]。它已在**Caltech-UCSD鸟类**数据集（每张图像附带五个文本描述）上进行了训练。

**GAN-CLS**是**生成式人工智能**的一个例子，这是一类能够基于学习到的数据模式创建新内容（如图像、文本或音频）的机器学习模型。在本例中，它生成与文本描述相对应的图像。

该系统围绕**条件GAN框架**构建，其中**生成器**和**判别器**都以编码后的文本特征为条件。文本使用混合字符级卷积-循环神经网络进行处理，该网络将句子转换为一个有意义的特征向量，捕捉其视觉本质。该模型解决了两个关键子问题：

- 学习一个能捕捉关键视觉细节的文本特征表示。
- 利用这些特征合成一张逼真的鸟类图像。

该模型与条件GAN的主要区别在于，它以文本描述为条件，而不是类别标签。

## 生成器网络（G）

生成器从以下步骤开始：

- 从标准正态分布中采样一个随机噪声向量 **z**。
- 使用文本编码器 **φ(t)** 将输入文本 **t** 编码为特征向量。
- 压缩 **φ(t)** 并将其与 **z** 连接。
- 将此组合输入馈送到一个**反卷积神经网络**，该网络输出一张合成图像。
- 这个过程称为**前馈推理**，生成器在此过程中学习生成看起来像输入文本所描述的真实鸟类的图像。

## 匹配感知判别器（D）

判别器使用三种类型的输入进行训练：

- 与匹配文本配对的真实图像（应被分类为*真实*）。
- 由G生成的、与任意文本配对的假图像（应被分类为*虚假*）。
- 与*不匹配*文本配对的真实图像（也应被分类为*虚假*）。
- 通过这样做，判别器不仅检查视觉真实性，还检查图像与描述的匹配程度。这种**匹配感知机制**有助于生成器学习更好地对齐图像与文本。

## MSGAN：防止模式崩溃

为了解决一个常见的GAN问题——**模式崩溃**（即生成器只学会生成少数几种输出），**模式寻求GAN（MSGAN）**在损失函数中引入了一个正则化项。这鼓励生成器通过探索更多仍能匹配文本的可能输出，来创建更多样化的图像。

下图展示了GAN-CLS模型架构及其算法：

![](img/17b0637b2571b87cf33e7a49631647a1_696_0.png)

```
Algorithm GAN-CLS training algorithm with step size α,
using minibatch SGD for simplicity.

1: Input: minibatch images x, matching text t, mismatching t̂,
    number of training batch steps S
2: for n = 1 to S do
3:   h ← φ(t) {Encode matching text description}
4:   ĥ ← φ(t̂) {Encode mis-matching text description}
5:   z ~ N(0, 1)^Z {Draw sample of random noise}
6:   x̂ ← G(z, h) {Forward through generator}
7:   s_r ← D(x, h) {real image, right text}
8:   s_w ← D(x, ĥ) {real image, wrong text}
9:   s_f ← D(x̂, h) {fake image, right text}
10:  L_D ← log(s_r) + (log(1 - s_w) + log(1 - s_f))/2
11:  D ← D - α∂L_D/∂D {Update discriminator}
12:  L_G ← log(s_f)
13:  G ← G - α∂L_G/∂G {Update generator}
14: end for
```

**图 11.30:** 用于文本到图像生成的GAN-CLS算法
**来源:** http://proceedings.mlr.press/v48/reed16.pdf

想象一下用一句话描述一只鸟——比如*一只红头黄腹的小鸟*。GAN-CLS获取这个描述，并尝试**将其可视化为图像**，就像一位数字艺术家在绘制你所描述的内容。它通过两个网络来实现这一点：

- **生成器**试图根据你的描述绘制这只鸟。
- **判别器**对这幅画进行评判，它会说：
    - 这看起来很真实且与描述相符，或者
    - 这是假的，或者
    - 这张图像与描述不符。

随着时间的推移，生成器通过试图欺骗判别器来提高自己的技能，学会绘制更逼真、更匹配的鸟类图像。MSGAN通过鼓励生成器不要重复自己，而是从不同的文本输入中产生更多样化的图像，增加了一层创造力。

整个系统是**生成式人工智能**的一个典型例子，机器不仅仅是在分析数据，而是在创造全新的、以前不存在的内容——连接了自然语言和视觉想象。

现在，让我们开始演示，这里我们将使用一个预训练的生成器模型。为了更快的推理速度，请在*GPU*上运行以下代码（例如，在Google Colab上，先挂载你的Google Drive，将预训练模型上传到*gdrive*，然后从Colab访问它们）。现在请仔细遵循以下步骤：

1. 首先导入文本到图像合成所需的库、模块和函数。

```
import tensorflow as tf
print(tf.__version__)
# 2.8.0
from tensorflow.keras.utils import array_to_img
import nltk
from nltk.tokenize import word_tokenize
import gensim
```

2. 首先下载**word2vec**预训练的Google新闻语料库（包含30亿个运行词）词向量模型（300维的300万个英语词向量），例如，从以下仓库下载：[https://github.com/mmihaltz/word2vec-GoogleNews-vectors](https://github.com/mmihaltz/word2vec-GoogleNews-vectors) 并解压以提取**models**文件夹内的.bin文件（约3.4 GB）。它将用于提取与输入文本描述相对应的潜在嵌入向量，生成器模型稍后将使用这些向量生成相应的图像。

3. 使用**gensim.models.KeyedVectors**模块中的函数**load_word2vec_format()**加载二进制**word2vec**格式文件。

4. 加载预训练的生成器模型（从此处下载：https://github.com/AloneTogetherY/text-to-image-synthesis/tree/master/trained_model）以从文本描述生成鸟类图像。

```
nltk.download('punkt')
model = gensim.models.KeyedVectors.load_word2vec_format( \
    'models/GoogleNews-vectors-negative300.bin', binary=True)
gen_model = tf.keras.models.load_model('models/bird_model.h5')
gen_model.compile()
```

5. 函数**create_sent_vector()**接受一个**句子**（文本描述）并返回相应的*嵌入*，作为一个300维向量，如下代码片段所示。嵌入是通过计算其中存在的单词的**word2vec**嵌入的平均值来得到的。

6. 函数**generate_word_vectors_from_desc()**接受一个与我们想要生成的鸟类图像相对应的文本描述（**text_desc**），将其复制**n_samples**次并转换为潜在嵌入。这样做是因为我们希望生成器为给定的输入文本生成**n_sample**张图像。

```
def create_sent_vector(sent):
    result_array = np.empty((0, 300))
    for word in word_tokenize(sent):
        result_array = np.append(result_array, [model[word]], axis=0)
    final = np.mean(result_array, axis=0).astype('float32')
    return final

def generate_word_vectors_from_desc(text_desc, n_samples):
    vectors = []
    for i in range(n_samples):
        v = create_sent_vector(text_desc)
        vectors.append(v)
    return np.asarray(vectors), np.asarray([])
```

7. 以下代码片段中定义的函数**generate_latent_points()**接受生成器输入的潜在嵌入维度**latent_dim**，以及生成器需要针对输入文本描述**text_desc**输出的样本数量**n_samples**。

8.  它通过从标准正态分布中采样，创建一个大小为 **nsamples × latentdim** 的输入 **x_input**，并使用函数 **generate_word_vectors_from_desc()** 计算 **n_samples** 个句子嵌入向量 **text_captions**。它们将被返回，并用作生成器模型进行图像合成的输入。

```python
def generate_latent_points(latent_dim, n_samples, text_desc):
    x_input = tf.random.normal([n_samples, latent_dim])
    text_captions, labels = generate_word_vectors_from_desc(
                                text_desc, n_samples)
    return [x_input, text_captions]
```

9.  通过运行生成器模型的前向传播，以给定的 **test_input**（由输入文本描述创建）为条件来生成图像。绘制生成的 **n_sample** 张图像。请注意，生成器模型需要以 **training=False** 模式运行。

```python
def generate_images(model, test_input, text_desc):
    plt.figure(figsize=[15, 3])
    plt.subplots_adjust(0,0,1,0.925,0.05,0.05)
    predictions = model(test_input, training=False)
    for i in range(predictions.shape[0]):
        plt.subplot(1, 9, i+1)
        plt.imshow(array_to_img(predictions.numpy()[i]))
    plt.suptitle('Generative adversarial text to image synthesis\nText: {}' 
                 .format(text_desc), size=15) # Text to image synthesis with GAN
    plt.show()
```

10. 最后，使用预训练的生成器 **gen_model** 调用函数 **generate_images()**，并从输入 **text_desc** 生成潜在点。从给定输入文本生成的输出图像（黄色鸟）如下所示：

```python
desc = 'This bird is completely yellow' # 'This bird is green'
# desc = 'This bird has white breast with brown feathers'
# desc = 'This bird has white breast with blue feathers'
generate_images(gen_model, generate_latent_points(100, 9, text_desc), 
                 text_desc)
```

如果你运行前面的代码片段，你应该会得到9张如下面图像所示的生成的鸟图像，它们对应于文本描述：

![](img/17b0637b2571b87cf33e7a49631647a1_700_0.png)

**图 11.31：** 使用GAN进行文本到图像合成

11. 这个预训练模型仅训练了960个epoch，因此很可能会出现模式坍塌问题 [14]。为了生成质量更好的图像，需要对GAN-CLS模型进行更多epoch的训练 [11]。这留作练习。
12. 另外，请注意你可能需要从输入文本中移除停用词；相应的 **word2vec** 嵌入可能不存在于预训练的 **word2vec** 模型中。你也可以使用其他词嵌入模型。

## 使用无缝克隆进行图像编辑

在本节中，我们将探讨如何使用 **泊松融合**（一种在OpenCV中实现的技术）将对象（如人物或任何纹理块）从一张图像（源）无缝克隆到另一张（目标）图像中。主要挑战是使源对象的边界在目标图像上看起来真实且无缝，同时不破坏源对象。**泊松图像编辑**是一种梯度域编辑和融合技术，可以将对象（纹理）从源图像（由掩码图像捕获）无缝克隆到目标图像中。它不是简单地复制像素值，而是专注于将源对象的 **梯度（强度变化）** 复制到目标图像的掩码区域。此方法确保：

- 源对象的内部纹理和着色得以保留。
- 边界像素与目标图像的周围环境平滑对齐。

本质上，这是一种引导插值，因为源像素的克隆值是通过将边缘像素的值插值到目标图像的掩码区域中找到的，并由源图像的梯度提供指导。无缝克隆完成后，掩码区域内源图像和输出图像的梯度将相同。此外，目标图像和输出图像在掩码区域边界处的强度也将相同。

从数学上讲，这是一个超定系统的优化（最小化）问题（如下图 *图 11.32* 所示）。边缘像素充当约束，其值被锚定到它们在目标图像中的值，而对于目标图像中的每个掩码像素，我们必须求解两个方程：将其x和y梯度分别设置为等于源图像的相应梯度。最小化解向量中的误差是一个线性回归问题，可以通过伪逆的正规方程求解。一旦获得像素的解向量，它就会覆盖目标图像的掩码部分，克隆过程即告完成。

下图展示了源图像块 g 如何与目标图像 f*（在区域 Ω 上）无缝集成，通过泊松求解器 [13] 获得新的图像块 f（在区域 Ω 上）作为解：

### 引导插值

![](img/17b0637b2571b87cf33e7a49631647a1_702_0.png)

$f^*$ 在 $\Omega$ 上的膜插值 $f$

求解 $\min_f \iint_{\Omega} |\nabla f - \mathbf{v}|^2$，其中 $f|_{\partial\Omega} = f^*|_{\partial\Omega}$

根据欧拉-拉格朗日方程

$\Delta f = \nabla \cdot \mathbf{v}$ 在 $\Omega$ 上，其中 $f|_{\partial\Omega} = f^*|_{\partial\Omega}$，
泊松方程狄利克雷边界条件

**图 11.32：** 引导插值
**来源：** https://www.cs.jhu.edu/~misha/Fall07/Papers/Perez03.pdf

让我们从导入所需的库开始，注意所使用的 **opencv-python** 版本。函数 **plot_images()** 使用 **matplotlib.pylab** 模块的 **imshow()** 将源图像、目标图像、掩码图像和输出图像并排绘制。

```python
import cv2
print(cv2.__version__) # make sure the major version of OpenCV is >= 3
# 4.8.0
import numpy as np
import matplotlib.pylab as plt

def plot_images(src, dst, mask, output):
    plt.figure(figsize=(20,10))
    plt.subplot(131)
    plt.imshow(cv2.cvtColor(dst, cv2.COLOR_BGR2RGB), aspect='auto')
    plt.axis('off'), plt.title('Destination Image', size=20)
    plt.subplot(132), plt.imshow(cv2.cvtColor((0.6*src + 0.4*mask) 
            .astype(np.uint8), cv2.COLOR_BGR2RGB), aspect='auto')
    plt.axis('off'), plt.title('Source Image (with mask)', size=20)
    plt.subplot(133), plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB), 
            aspect='auto'), plt.axis('off')
    plt.title('Output Image with Seamless Cloning', size=20)
    plt.tight_layout()
    plt.show()
```

现在，请按照以下步骤进行无缝克隆的演示：

1.  这里，我们有一个包含瀑布的目标图像，蜘蛛侠站在瀑布前。我们还有5张不同的源图像，每张都有一个对应于蜘蛛侠在图像中位置的掩码。
2.  现在，我们将使用 *seamless cloning*，在源图像中掩码区域的引导下，将每个源对象（蜘蛛侠）与目标图像进行迭代融合，如下图 11.33 和 11.34 所示。
3.  我们将使用 **cv2.seamlessClone()** 函数，该函数接受源图像（**src**）和目标图像（**dst**），以及 **src_mask** 和参数 **center**，该参数指定掩码对象应放置在目标图像中的哪个位置进行融合。
4.  由于在每种情况下要融合的对象都是实心的，因此使用 **NORMAL_CLONE**。请注意，粗糙的源掩码也包括了相应源图像中的背景，这些背景与目标图像中相应位置的背景融合得很好，这是简单的复制粘贴无法做到的（尝试将 **NORMAL_CLONE** 更改为 **MIXED_CLONE** 并解释哪种在此处效果更好）。

现在，请参考下面的代码片段：

```python
# read source and destination images
from skimage.exposure import equalize_adapthist
dst = cv2.imread("images/1.jpeg")
centers = {2:(200,350), 3:(350,745), 4:(800,125), 5:(850,750), 6:(500,125)}
# read the mask image
for i in range(2,7):
    src = cv2.imread(f"images/{i}.jpeg")
    src = equalize_adapthist(src.astype(np.uint8))
    src = (255*src/src.max()).astype(np.uint8)
    src_mask = cv2.imread(f"images/{i}_mask.jpg")
    # this is where the CENTER of the airplane will be placed
    center = centers[i]
```

## 无缝克隆。
output = cv2.seamlessClone(src, dst, src_mask, center, cv2.NORMAL_CLONE)
# 显示结果
plot_images(src, dst, src_mask, output)
dst = output

请参考下图，该图展示了通过迭代地将每个源图像与目标图像进行无缝克隆后获得的混合图像：

![](img/17b0637b2571b87cf33e7a49631647a1_704_0.png)

再次参考下图，该图展示了使用无缝克隆将更多源图像（带蒙版）混合到目标图像中的情况：

# 目标图像

# 源图像（带蒙版）

# 无缝克隆输出图像

![](img/17b0637b2571b87cf33e7a49631647a1_705_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_705_1.png)

![](img/17b0637b2571b87cf33e7a49631647a1_705_2.png)

![](img/17b0637b2571b87cf33e7a49631647a1_706_0.png)

![](img/17b0637b2571b87cf33e7a49631647a1_706_1.png)

**图 11.34：** 使用无缝克隆将物体（蜘蛛侠）插入图像

下图展示了经过多次混合和无缝克隆步骤后创建的最终输出图像：

![](img/17b0637b2571b87cf33e7a49631647a1_707_0.png)

**图 11.35：** 使用 opencv-python 进行无缝克隆的图像编辑

## 使用 DALL-E 进行图像生成与编辑

**DALL-E** 是由 OpenAI 开发的**生成式 AI 模型**，它能根据自然语言提示创建和编辑图像。它属于**大型语言模型（LLMs）**类别，使用与 GPT-3 类似的**仅解码器 Transformer 架构**。该模型在数亿个*文本-图像对*上进行了训练，使其能够生成与提示中描述的含义和风格相对应的高质量图像。DALL-E 能够组合不相关的概念、对现有图像应用变换，并渲染反映文本输入的想象场景。它将提示和图像（如果提供）作为单个最多 1,280 个 token 的流输入，并学习使用*最大似然估计*逐个生成每个 token。

OpenAI 于 2021 年初推出了初代 DALL-E，随后在 2022 年推出了 **DALL-E 2**，它能生成更逼真、更详细的图像，分辨率提高了 4 倍。2023 年底发布的 **DALL-E 3** 显著提升了*提示理解*和*图像质量*，并与 **ChatGPT (GPT-4-turbo)** 紧密集成。此版本支持**修复**（通过点击编辑图像区域），提供了一种对话式和直观的方式来生成或修改视觉内容。

## 零样本文本到图像生成

给定一个图像描述作为提示，DALL-E 模型可以生成图像，无需任何额外的特定任务训练。这种能力被称为零样本推理。即使模型以前从未见过提示中的确切短语，它也能生成高质量、上下文准确的图像。

## 如何通过 OpenAI API 使用 DALL-E 2

要使用 DALL-E 2 API 进行程序化图像生成，请按照以下步骤操作：

1.  **创建 OpenAI 账户：**
    访问 [https://platform.openai.com/signup](https://platform.openai.com/signup) 并使用您的电子邮件地址注册，或使用现有的 Google 或 Microsoft 账户登录。
2.  **获取 API 密钥：**
    验证您的电子邮件并登录后，访问 API 仪表板 [https://platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys) 以生成您的秘密 API 密钥，您将在代码中使用它来验证 API 调用。
3.  **检查免费额度：**
    OpenAI 通常为新用户提供前几个月的**免费试用额度**（例如价值 5 美元）。这些额度可用于 OpenAI 的所有模型，包括 DALL-E 2。您可以在 https://platform.openai.com/account/usage 查看您的额度余额。
4.  **购买额度（如果需要）：**
    一旦您的免费额度用完，您可以从 https://platform.openai.com/account/billing 购买额外的额度。定价基于使用量且透明。

> **注意：目前，DALL-E 3 仅可通过 ChatGPT 界面访问，无法通过 API 访问。**

现在，让我们使用 DALL-E 2 API 按照以下步骤演示文本到图像的合成：

1.  使用 **pip** 安装库 **openai**
2.  使用您自己的 API 密钥使以下示例工作。
3.  让我们从导入所需的库并提供您自己的 API 密钥开始。

```python
# pip install openai==0.28

import openai  # 用于进行 API 调用的 OpenAI Python 库
import requests  # 用于下载图像
import os  # 用于访问文件路径
from PIL import Image  # 用于打印和编辑图像

# 设置 API 密钥
openai.api_key = 'XXXXXX'  # 在此处使用您自己的 API 密钥，替换 XXXXXX
```

4.  使用 API **openai.Image.create()**，它接受以下参数：
    a.  **prompt** 文本作为要生成的图像的描述（尽可能具体），如图所示（这里，我们希望模型生成一张冬季维多利亚纪念堂的照片）。
    b.  **n = 1**，即要生成的图像数量。
    c.  **size**，即要生成的图像尺寸（此处为 1024×1024）。该 API 允许您生成几种预定义尺寸的图像。
    d.  **response_format="url"** 指定输出可以从返回的 **url** 下载。
    e.  **style = 'natural'** 指定我们想要一张自然的图像（而不是，例如，数字艺术）。

```python
prompt = "冬季维多利亚纪念堂的照片。 \n        前面停着一辆黄色的出租车，上面覆盖着雪。 \n        右边，一个男孩正在自拍。"

# 调用 OpenAI API
generation_response = openai.Image.create(
    prompt=prompt,
    n=1,
    size="1024x1024",
    response_format="url",
    style = 'natural'
)

generated_image_name = "opeani_generated_image.png"
generated_image_filepath = os.path.join('images/', generated_image_name)
generated_image_url = generation_response["data"][0]["url"]
# 从响应中提取图像 URL
generated_image = requests.get(generated_image_url).content
# 下载图像

with open(generated_image_filepath, "wb") as image_file:
    image_file.write(generated_image)  # 将图像写入文件

display(Image.open(generated_image_filepath))
```

下图展示了使用上述 **prompt** 通过 API 生成的输出：

![](img/17b0637b2571b87cf33e7a49631647a1_711_0.png)

**图 11.36：** 使用 DALL-E OpenAI API 进行文本到图像生成

## 使用蒙版编辑图像

这种 DALL-E 训练过程不仅允许它从头开始生成图像，还允许它以与文本提示一致的方式重新生成现有图像的特定部分或区域（由蒙版定义）。这个过程称为**修复**。

DALL-E 的训练过程使模型能够理解图像的哪些部分保持不变，哪些部分根据**蒙版**和**新提示**重新生成。蒙版图像定义了要编辑的区域：蒙版中的**透明（或黑色）区域**是 DALL-E 将重新生成的区域，而图像中的其他所有部分保持不变。

以下代码片段演示了如何使用适当的蒙版和重写的提示，将先前生成的图像中的出租车替换为一只猫，同时保持图像的其他部分不变。

下图显示了用于重新生成图像一部分的蒙版，其中透明部分将由模型重新生成。从二值蒙版生成这样的蒙版需要一些努力；此任务留作读者的练习。

![](img/17b0637b2571b87cf33e7a49631647a1_712_0.png)

**图 11.37：** *为使用 DALL-E 生成的图像创建编辑蒙版*

请注意，提示现在提到了一只大橙猫。用于编辑图像（即重新生成蒙版中透明部分对应的区域）的 API 是 **openai.Image.create_edit()**，它接受要编辑的输入图像以及蒙版（带有要编辑的透明区域）和提示。

让我们使用下一个代码片段生成一张尺寸为 1024×1024 的此类图像，生成的图像结果的 URL 将被返回。输出图像如*图 11.38*所示：

```python
prompt = "冬季维多利亚纪念堂的照片。 \n    前面坐着一只大橙猫。 \n    右边，一个男孩正在自拍。"
```

response = openai.Image.create_edit(
    image=open("images/openai_generated_image.png", "rb"),
    mask=open("images/openai_mask.png", "rb"),
    prompt=prompt,
    n=1,
    size="1024x1024"
)
image_url = response.data[0].url
with open('images/openai_edited_image.png','wb') as f:
    f.write(requests.get(image_url).content)

display(Image.open(('images/openai_edited_image.png')))

下图展示了使用上述提示词通过API生成的输出：

![](img/17b0637b2571b87cf33e7a49631647a1_713_0.png)

**图 11.38：** 使用DALL-E OpenAI API进行图像编辑

## 结论

在本章中，我们探讨了计算机视觉和图像处理中的一些更高级技术，包括深度生成艺术、图像伪彩色化、文本到图像合成以及无缝克隆。迄今为止，我们主要处理的是二维图像处理，但在本章中，我们学习了一些三维图像处理/计算机视觉技术，例如生成三维点云和加载/投影三维对象。至此，你也应该能够使用网络摄像头实现基本的增强现实应用。你还学习了如何使用先进的GAN模型进行文本到图像的合成，以及自然语言处理方法（使用**gensim**库），例如如何从文本句子创建句子嵌入，这是解决文本到图像合成问题的关键部分。除了**opencv-python**，我们还学习了如何使用其他库，例如**moviepy**（一个用于视频/电影编辑的重要库）。最后，我们学习了如何使用生成式AI模型进行文本到图像的翻译，以及使用**OpenAI**的尖端**DALL-E 2**模型进行图像编辑。

## 关键术语

艺术风格迁移，DeOldify，CIC，Deep Dream，泊松融合，增强现实，视觉Transformer，GAN-CLS，MSGAN

## 问题

1.  **受控** vs. **非受控深度梦境**：修改PyTorch的深度梦境代码，使其在没有任何控制（引导）图像的情况下工作，即仅最大化**VGG16**预训练网络（在**ImageNet**上预训练）特定层的激活值。
    展示当使用以下迪士尼卡通（米老鼠和唐老鸭）输入图像时，无引导与有引导的深度梦境输出将如下图所示，当你使用以下花朵图像作为控制图像（用于引导深度梦境）、VGG16预训练权重，并最大化第26层的激活值时。尝试改变用于梯度上升的激活层，并观察对输出的影响，例如，选择较浅层与较深层时会发生什么？

    ![](img/17b0637b2571b87cf33e7a49631647a1_715_0.png)

    **图 11.39：** 使用VGG-16的引导与非引导深度梦境

2.  使用**GoogleNet**（Inception V3）的深度梦境：实例化带有预训练权重的torch-vision.models中的inception_v3类，并修改深度梦境代码以使用inception_v3代替Vgg16（基础架构如下图所示）。

    ![](img/17b0637b2571b87cf33e7a49631647a1_716_0.png)

    **图 11.40：** *Inception V3模型架构*

    在Inception A、B、C、D、E层执行深度梦境（你可能需要使用pytorch *钩子*）。你可以使用以下代码片段获取对应的层号：

    ```
    model = models.inception_v3(pretrained=True)
    l = list(model.modules())
    for x in [248, 229, 190, 159, 128, 97, 84, 62, 40]:
        print(x, l[x]._get_name())
    # 248 InceptionE
    # 229 InceptionD
    # 190 InceptionC
    # 159 InceptionC
    # 128 InceptionC
    # 97 InceptionC
    # 84 InceptionB
    # 62 InceptionA
    # 40 InceptionA
    ```

    你应该获得如下图所示的输出，输入图像为天空：

    ![](img/17b0637b2571b87cf33e7a49631647a1_717_0.png)

    **图 11.41：** *使用GoogleNet进行深度梦境*

3.  比较并展示使用不同着色算法对相同灰度图像进行着色后获得的彩色图像输出。对于给定的输入图像，你应该获得如下图所示的图形（提示：你可能需要实现几个Python函数get_deoldify_output()和get_cic_output()）：

    ![](img/17b0637b2571b87cf33e7a49631647a1_717_1.png)

    **图 11.42：** *比较图像着色模型*

4.  调整**DeOldify**算法的render_factor超参数（例如，从20改为40），并观察从给定的输入灰度图像开始，对生成的彩色图像的影响。
    对于render_factor的不同值（按递增顺序），你应该获得如下图所示的图形：

    ![](img/17b0637b2571b87cf33e7a49631647a1_718_0.png)

    **图 11.43：** 使用图像着色模型DeOldify进行超参数调优

    比较使用**DeOldify**着色器不同版本（artistic、stable等）获得的着色输出图像。从黑白（灰度）视频中提取帧，并使用不同版本进行着色。
    现在，从一张彩色图像（真实值）开始。将其转换为灰度图像，并使用前述算法自动为图像着色。计算原始准确率（定义见此处：[https://arxiv.org/pdf/1603.08511.pdf](https://arxiv.org/pdf/1603.08511.pdf)），定义为在$ab$颜色空间（将RGB转换为Lab）中，预测像素颜色在真实值$L_2$距离阈值（选择0到150之间的阈值）内的百分比。

5.  使用neural-style库，从内容图像和风格输入图像开始，通过神经风格迁移（NST）获得风格化图像。请注意，它使用迭代更新来修改输出图像，因此你应该在GPU上运行，否则会非常慢。（提示：使用以下命令设置库并下载模型）

    ```
    bash
    #!pip install neural-style
    #!neural-style -download_models models/
    !neural-style -style_image starry_night.jpg -content_image metro.png \
        -output_image output.png -model_file nin_imagenet.pth \
        -gpu 0 -backend cudnn -num_iterations 1000 -seed 123
    -content_layers relu0,relu3,relu7,relu12
    -style_layers relu0,relu3,relu7,relu12 -content_weight 10
    -style_weight 500 -image_size 512 -optimizer adam
    ```

    使用给定的内容（地铁）和风格（梵高的星夜）图像，你应该获得如下图所示的输出。注意使用的命令行参数，其中许多是模型的超参数（例如，content_weight、style_weight、optimizer），调整它们以观察对生成图像的影响。参考下图：

    ![](img/17b0637b2571b87cf33e7a49631647a1_719_0.png)

    ![](img/17b0637b2571b87cf33e7a49631647a1_719_1.png)

    ![](img/17b0637b2571b87cf33e7a49631647a1_719_2.png)

    ![](img/17b0637b2571b87cf33e7a49631647a1_719_3.png)

    **图 11.44：** *使用neural-style库进行NST*

    接下来，使用它将多个风格图像与一个内容图像结合，一旦你从所示输入开始，你应该获得如下图所示的图形：

    ![](img/17b0637b2571b87cf33e7a49631647a1_720_0.png)

    参考这篇论文[https://arxiv.org/pdf/1703.06953.pdf](https://arxiv.org/pdf/1703.06953.pdf)（该论文引入了一个**CoMatch**层，该层学习匹配目标风格的二阶特征统计）以及这个pytorch实现[https://github.com/zhanghang1989/PyTorch-Multi-Style-Transfer](https://github.com/zhanghang1989/PyTorch-Multi-Style-Transfer)来实现**MSGNet**。从一张火车图像作为内容和糖果风格图像开始，获得如下图所示的艺术风格迁移输出图像：

    ![](img/17b0637b2571b87cf33e7a49631647a1_720_1.png)

    最后，使用**MSGNet**进行更快的推理和更高质量的风格化输出图像，支持多个风格图像。

6.  **使用扩散模型进行图像到视频生成：**

    实现一个流程，使用预训练的扩散模型将单个静态图像转换为短视频。使用🤗 **Hugging Face** diffusers库和Stability AI的Stable Video Diffusion (**SVD**)模型。你的实现应完成以下步骤：

    - 加载一个适合将静态图像转换为视频的预训练SVD模型。
    - 预处理一个样本图像（例如，你选择的照片或经典图像如Lena）。
    - 使用模型生成一系列帧。
    - 将生成的帧导出为视频文件（例如，.mp4）。

    **提示：**

    - 使用diffusers中的DiffusionPipeline类加载模型。
    - 该模型接受16位浮点张量，设计用于在支持CUDA的设备上运行。
    - 使用load_image()和export_to_video()等实用函数来简化你的流程。

    **可选挑战：**

    - 尝试不同的图像分辨率，观察其对输出的影响。
    - 改变输出帧数和帧率（fps）以创建不同长度和速度的视频。
    - 替换图像为自定义输入，并适当调整大小。

## 参考文献

1. [https://arxiv.org/pdf/1705.06830.pdf](https://arxiv.org/pdf/1705.06830.pdf)
2. [https://arxiv.org/pdf/1603.08511.pdf](https://arxiv.org/pdf/1603.08511.pdf)

+   3. https://cs.stanford.edu/people/jcjohns/papers/eccv16/JohnsonECCV16.pdf
4. https://www.ipol.im/pub/art/2022/403/article_lr.pdf
5. https://www.researchgate.net/publication/329610370_Hands-on_Image_Processing_in_Python
6. https://github.com/jantic/DeOldify
7. https://github.com/onnx/models/tree/main/vision/style_transfer/fast_neural_style
8. https://www.jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf
9. https://cs.gmu.edu/~xzhou10/doc/kinect-study.pdf
10. https://arxiv.org/pdf/2103.13413.pdf
11. https://github.com/AloneTogetherY/text-to-image-synthesis
12. https://bitesofcode.wordpress.com/2018/09/16/augmented-reality-with-python-and-opencv-part-2/
13. https://www.cs.jhu.edu/~misha/Fall07/Papers/Perez03.pdf
14. http://proceedings.mlr.press/v48/reed16.pdf
15. https://arxiv.org/pdf/1903.05628.pdf
16. https://www.youtube.com/watch?v=cwe0nBqkDWk
17. https://www.youtube.com/watch?v=98ZYF9M-4Js
18. https://www.youtube.com/shorts/hpaaT5yaaeE
19. https://www.youtube.com/watch?v=bxzuCmcHlO4
20. https://www.youtube.com/watch?v=d2CSrDKs6Jw
21. https://www.youtube.com/watch?v=XBTaE32-wL4
22. https://www.youtube.com/watch?v=eL33bEyy88o
23. https://www.youtube.com/watch?v=4-_Fc5S4rNE
24. https://www.youtube.com/watch?v=qdDIW4g9Yik
25. https://www.youtube.com/watch?v=QFml23buJqQ
26. https://www.youtube.com/watch?v=23nHljrSh3I
27. https://www.youtube.com/watch?v=8mWaFrCFdCw
28. https://arxiv.org/abs/2102.12092

## 加入我们的 Discord 空间

加入我们的 Discord 工作区，获取最新动态、优惠、全球科技要闻、新发布内容以及与作者的交流会：

https://discord.bpbonline.com

![](img/17b0637b2571b87cf33e7a49631647a1_723_0.png)

# 索引

### A

- 自适应阈值 132
- 自适应阈值，实现 132, 133
- 自适应阈值，方法 132
- 各向异性扩散 98
- 各向异性扩散，特性 99
- 各向异性扩散，实现 100, 101
- 各向异性扩散，步骤 101, 102
- 增强现实，架构 544
- 增强现实，分解 549-551
- 增强现实，实现 544, 545
- 增强现实，预防 546-548
- 增强现实，步骤 546
- 增强现实 (AR) 543
- 自编码器 66

### B

- 背景减除 181
- 背景减除，步骤 181, 182
- 条形码/二维码，方面 393
- 条形码/二维码，区别 392
- 双边滤波器 49
- 双边滤波器，配置 49
- 双边滤波器，库
    - Opencv-Python 51
    - SimpleITK 49
- 二值语义分割 477
- 位平面切片 124
- 位平面切片，实现 124, 125
- 散景模糊 18
- 散景模糊，配置 18, 19
- 脑部 MRI 435
- 脑部 MRI，方法 436
- 脑部 MRI，步骤 436-442

### C

- Chambolle 33
- 彩色图像着色，要点 530, 531
- 彩色图像着色，步骤 531, 532
- Cityscapes 数据集 186
- Cityscapes 数据集，术语
    - 基准测试 187
    - 内容 186
    - 图像 186
    - 标签 186
    - 从业者/研究人员 186
- 聚类 133
- 聚类，标准
    - 异质性 134
    - 同质性 134
- 聚类，类型
    - K-均值 138
    - 马氏距离 134
- 卷积神经网络，概念
    - 激活函数 320
    - 反向传播 322
    - 反向传播过程 321
    - 卷积操作 319
    - Dropout 层 320
    - 前向传播过程 320
    - 全连接层 320
    - 损失函数 323
    - 池化层 320
- 卷积神经网络，实现 324-326
- 卷积神经网络，目的 323
- 卷积神经网络，步骤 327, 328
- 颜色通道对齐 236
- 颜色通道对齐，步骤 236, 237
- 彩色图像着色 (CIC) 529
- 计算机断层扫描 (CT) 432
- 计算机视觉 482
- 计算机视觉，应用 482
- 条件生成对抗网络 (cGAN) 84
- 连通域 178
- 连通域，算法
    - 两遍扫描法 178
    - 并查集 179
- 连通域，步骤 179, 180
- 卷积神经网络 (CNN) 319
- 角点检测器 217
- 角点检测器，方法
    - Harris 角点检测器 217
    - Shi-Tomasi 221
    - 亚像素精度 220
- COVID-Net 464
- COVID-Net，确保 466-472
- COVID-Net，步骤 465
- 计算机断层扫描，架构 433
- 计算机断层扫描，步骤 433, 434

### D

- DALL-E 566
- DALL-E，架构 566
- DALL-E，演示 567, 568
- DALL-E，实现 569, 570
- DALL-E，步骤 567
- DCGAN 107
- DCGAN，指南 107
- DCGAN，实现 108, 109
- DCGAN，步骤 110-113
- DeblurGAN 83
- DeblurGAN，配置 85, 86
- DeblurGAN，实现 86-88
- DeblurGAN，要点 89, 90
- 反卷积 9
- 反卷积，要点
    - 散景模糊 18
    - 高斯模糊核 12
    - 逆滤波器 9
    - Richardson-Lucy 算法 24
    - 无监督维纳滤波 23
    - 维纳滤波器 19
- Deep Dream 508
- Deep Dream，架构 510
- Deep Dream，配置 508, 509
- Deep Dream，实现 510-514
- DeepFace 383
- DeepLabV3 198
- DeepLabV3+ 184
- DeepLabV3+，组件 184
- DeepLabV3，方法
    - 模糊处理 198
    - 合并帧 198
    - 识别背景 198
    - 目标分割 198
- DeepLabV3，实现 198, 199
- DeepLabV3，步骤 199, 200
- 去噪自编码器 67
- DeOldify 525
- DeOldify，方面 526
- DeOldify，预防 528, 529
- DeOldify，技术 527, 528
- DICOM 409
- DICOM，特性 409
- DICOM，实现 410-412
- 离散小波变换 (DWT) 38
- DISK (离散关键点) 232
- DISK，步骤 233-236
- DISK，术语 232
- 离散小波变换，演示 38-41
- 离散小波变换，术语
    - Pywt 41, 42
    - Scikit-Image 44

### E

- 高效神经网络 (ENet) 191
- 高效神经网络，特性
    - CNN 架构 191
    - 效率 191
    - 多尺度处理 191
    - PReLU 191
    - 跳跃连接 191
    - 空间 Dropout 191
- 高效神经网络，实现 192-194
- EuroSAT 数据集 487
- EuroSAT 数据集，步骤 487-491

### F

- 人脸识别 271
- 人脸识别，步骤 271, 272
- 人脸识别，术语
    - 分类 273
    - 特征提取 273
    - 邻域分类 273
- 人脸验证 383
- 人脸验证，实现 384-389
- 人脸验证/识别，区别 383
- Fashion-MNIST 298
- Fashion-MNIST，架构 299
- Fashion-MNIST，步骤
    - 数据下载 300
    - 数据加载/预处理 300, 301
    - 可视化 302, 303
- 快速行进方法 (FMM) 159
- 特征描述 215
- 特征检测器 214
- 特征检测器，类型 215
- 洪水检测 482
- FloodNet，类别 484
- FloodNet，实现 484-486
- 快速行进方法，架构 160
- 快速行进方法，确定 161, 162
- 快速行进方法，步骤 160, 161

### G

- Gabor 特征 281
- Gabor 特征，步骤 282-284
- Gabor 特征，术语
    - 2-NN 分类器 285
    - 集成分类器 284
- Gabor 滤波器 279
- Gabor 滤波器，特性
    - OpenCV-Python 280, 281
    - Scikit-Image 279
- Gabor 滤波器，图示 279
- GAN-CLS 557
- GAN-CLS，配置 557
- GAN-CLS，确保 558, 559
- GAN-CLS，步骤 559-561
- 生成对抗网络，确保 83, 84
- 高斯模糊核 12
- 高斯模糊核，分解 13, 14
- 高斯模糊核，实现 14, 15
- GCANet 77
- GCANet，配置 77, 78
- GCANet，图示 81, 82
- GCANet，实现 78-81
- 生成对抗网络 (GAN) 83
- 全局阈值 126
- 全局阈值，算法
    - ISODATA 127
    - Li/Yen 127
    - 均值 127
    - 最小值 127
    - Otsu 127
- 全局阈值，架构 127
- 全局阈值，步骤 127
- GrabCut 153
- GrabCut，参数 155, 156
- GrabCut 分割 154
- GrabCut 分割，实现 154, 155
- GrabCut，技术
    - GrabCut 分割 154
    - 图割分割 153
- 梯度滤波器 423
- 梯度滤波器，分解 423, 424
- 图割分割 153
- 图割分割，配置 153
- 灰度级切片 120
- 灰度级切片，方法
    - 带背景 121
    - 不带背景 121
- 灰度级切片，实现 121-123
- 高斯朴素贝叶斯 305
- 高斯朴素贝叶斯，配置 305
- 高斯朴素贝叶斯，实现 306, 307
- 高斯朴素贝叶斯，预防 308, 309

### H

- H2O 202
- H2O，实现 202-204
- HAAR 级联 290
- HAAR 级联，架构 291
- HAAR 级联，演示 291
- HAAR 级联/HOG-SVM，预防 291-293
- Harris 角点检测器 217
- Harris 角点检测器，配置 217, 218
- Harris 角点检测器，确定 218, 219
- 方向梯度直方图 (HOG) 286
- 方向梯度直方图，配置 286, 287
- 方向梯度直方图，实现 287, 288
- 方向梯度直方图，步骤 286
- 人体皮肤分割 172
- 人体皮肤分割，步骤 173-177

### I

- 图像对齐 222
- 图像对齐，方法
    - 基于强度 223
    - 基于地标 223
    - 基于分割 223
- 图像对齐，演示 226-228
- 图像对齐，步骤 225, 226

## 图像修复
- 图像修复 91
- 图像修复，方法
  - k-近邻算法 (kNN) 96
  - OpenCV-Python 91
- 图像配准 246
- 图像配准，实现 247
- 使用CNN的图像配准，预防 247-251
- 图像复原 3
- 图像拼接 260
- 图像拼接，组件 260
- 图像拼接，演示 262, 263
- 图像拼接，步骤 261, 262
- 图像阈值处理 126
- 图像阈值处理，算法
  - 全局阈值处理 126
  - 局部阈值处理 129
- 逆滤波器 9
- 逆滤波器，实现 9-12
- 逆问题 3
- 逆问题，配置 4-6

### K
- Keras 103
- Keras，实现 103-106
- Keras，模块 103
- 核主成分分析 (kPCA) 57
- K-Means 138
- K-Means，过程
  - 分配 138
  - 质心，更新 138
  - 初始化 138
  - 重复 138
- K-Means，步骤 139
- k-近邻算法 (kNN) 96
- kNN，实现 97, 98
- kNN，步骤 96
- kPCA，配置 57-59

### L
- 土地覆盖分类 487
- 土地覆盖分类，术语
  - EuroSAT 数据集 487
  - 残差网络 487
- 局部二值模式直方图 (LPPH) 271
- 局部阈值处理 129
- 局部阈值处理，实现 129, 130
- LPPH，实现 274-277

### M
- 机器学习模型 304
- 机器学习模型，阶段
  - 评估 304
  - 训练 304
- 机器学习模型，术语
  - 高斯朴素贝叶斯 305
  - 随机森林 313
  - SGD分类器 309
- 马氏距离 134
- 马氏距离，实现 135-137
- 马氏距离，概述 134, 135
- MAP，库
  - 最终输出，检索 56
  - 梯度函数 54, 55
  - L-BFGS-B，最小化 56
  - 含噪图像 55
  - 定量评估 57
- MAP，概率 53
- Mask R-CNN 376
- Mask R-CNN，组件 376, 377
- Mask R-CNN，实现 377-382
- Matplotlib 417
- Matplotlib，步骤 417-419
- 最大熵阈值处理 130
- 最大熵阈值处理，架构 131
- 最大熵阈值处理，实现 131, 132
- 最大后验概率 (MAP) 53
- 均值漂移聚类 144
- 均值漂移聚类，步骤 144, 145
- 均值漂移滤波 142
- 均值漂移滤波，实现 143, 144
- 均值漂移滤波，参数 142, 143
- 均值漂移分割 141, 142
- 均值漂移分割，函数
  - 均值漂移聚类 144
  - 均值漂移滤波 142
- 中值滤波器 6
- 中值滤波器，配置 7
- 中值滤波器，步骤 7, 8
- 医学图像处理 406, 407
- 医学图像处理，架构 408
- 医学图像处理，库
  - DICOM 409
  - MetalImage 415
  - NIfTI 412
- 医学图像处理，章节 407, 408
- 医学图像处理，术语
  - nibabel 409
  - pydicom 409
  - SimpleITK 409
- MetalImage 415
- MetalImage，实现 415, 416
- MobileNet-SSD 354
- MobileNet-SSD，组件
  - MobileNet 355
  - MobileNet-SSD 355
  - SSD 355
- MobileNet-SSD，实现 356, 357
- 形态学滤波 428
- 形态学滤波，实现 428-432
- 形态学滤波，操作 428
- 形态学分水岭 150, 151
- 形态学分水岭，实现 151, 152
- 运动模糊核 15
- 运动模糊核，配置 15-17
- 运动模糊核，步骤 16
- Moviepy 552
- Moviepy，实现 554, 555
- Moviepy，步骤 552, 553
- MRI图像，库
  - Matplotlib 417
  - Vedo 421
  - Visvis 420

### N
- NCut，架构 163
- NCut，配置 164
- NCut，演示 164, 165
- 神经风格迁移 (NST) 515
- NIfTI 412
- NIfTI，步骤 412-414
- 非负矩阵分解 (NMF) 267
- NMF，实现 268-271
- NMF，步骤
  - 成分选择 268
  - 数据归一化 268
  - 数据准备 267
  - 特征提取 268
  - 特征选择 268
  - 最终归一化 268
- 归一化割 (NCut) 163
- NST，实现 515-517
- NST，步骤 518, 519

### O
- 目标检测 352
- 目标检测，特征 353
- 目标检测，基础
  - 分类 353
  - 定位 353
- 目标检测，模型
  - Faster R-CNN 353
  - SSD 353
  - YOLO 353
- ONNX，步骤 521
- OpenCV-Python 46
- OpenCV-Python 91
- OpenCV-Python，算法 91, 92
- OpenCV-Python，配置 51, 52
- OpenCV-Python，实现 47, 48
- OpenCV-Python，实现 93-95
- OpenCV-Python，指标
  - PSNR 92
  - SSIM 93
- 开放神经网络交换格式 (ONNX) 521
- ORB，算法 223
- ORB，演示 224
- 使用Scikit-Image的ORB，利用 229
- 定向FAST旋转BRIEF (ORB) 223
- 叠加滤波器 426
- 叠加滤波器，分解 426, 427

### P
- 全景分割 195
- 全景分割，演示 196, 197
- 行人检测 286
- 肺炎 442
- 肺炎，演示 452-454
- 肺炎，流程
  - 入口 450
  - 出口 450
  - 中间 450
- 肺炎，实现 442-449
- 肺炎，预防 451
- 预训练模型 329
- 预训练模型，演示 330-333
- 预训练模型，状态 330
- 前列腺 473
- 前列腺，实现 474-476
- 点扩散函数 (PSF) 26
- PSF算法，假设 27
- PSF算法，实现 27-30
- PSF，图示 26, 27
- PyElastix 238
- PyElastix，步骤 238, 239
- Pytorch，模型
  - 彩色图像着色 (CIC) 529
  - DeOldify 525

### Q
- 二维码，演示 394-396
- 二维码，实现 396-398
- 二维码，库 393, 394
- 二维码，类型
  - 条形码 392
  - 二维码 392
- 快速响应 (QR) 码 391

### R
- RAG合并 165, 166
- RAG合并，实现 166, 167
- RAG合并，概述 166
- 随机森林 313
- 随机森林，评估 316, 317
- 随机森林，步骤 314-316
- 随机森林，术语
  - 自助聚合 314
  - 特征随机化 314
  - 预测聚合 314
  - 树训练 314
  - 投票/平均 314
- 随机游走分割 157
- 随机游走分割，参数 157, 158
- 随机游走分割，实现 158, 159
- RED-Net 73
- RED-Net，实现 73, 74
- RED-Net，步骤 75, 76
- 感兴趣区域 (ROI) 123
- ResNet-18模型 336
- ResNet-18模型，实现 336-342
- 理查森-露西算法 24
- 理查森-露西算法，实现 25
- ROFA，配置 31-33
- ROI，确保 123, 124
- Rudin-Osher Fatemi算法 (ROFA) 30

### S
- 卫星图像分割 492, 493
- 卫星图像分割，实现 493-499
- Scikit-Image 44
- Scikit-Image，参数 45
- Scikit-Image，实现 45, 46
- 无缝克隆 561, 562
- 无缝克隆，配置 562
- 无缝克隆，演示 563-565
- 语义分割 183, 184
- 语义分割，模型
  - DeepLabV3+ 184
  - XceptionNet 184
- 语义分割，步骤 187-190
- SGD分类器 309
- SGD分类器，概念
  - 线性模型 309
  - 正则化 310
  - SGD 310
- SGD分类器，实现 310-312
- Shi-Tomasi 221
- Shi-Tomasi，参数 221, 222
- Sigmoid滤波器 424
- Sigmoid滤波器，分解 425
- SimpleITK 49, 240
- SimpleITK，实现 50, 51
- SimpleITK，方法
  - B样条 241, 243
  - Demons 243
- SLIC分割 162
- SLIC分割，架构 162, 163
- SLIC分割，过程
  - 聚类中心 163
  - 紧凑性约束 163
  - 初始化 163
  - 迭代 163
  - 超像素 163
- 稀疏自编码器 67
- 稀疏自编码器，配置 67-69
- 稀疏自编码器，实现 69
- 稀疏自编码器，步骤 70, 71
- 谱聚类 139
- 谱聚类，概念 140
- 谱聚类，实现 140, 141
- 分裂布雷格曼 34
- 分裂布雷格曼，特性 34
- 分裂布雷格曼，实现 35, 36
- 亚像素精度 220
- 亚像素精度，实现 220, 221
- SURF 230
- SURF，实现 231
- SURF，参数 230, 231

### T
- TensorFlow Hub 522
- TensorFlow Hub，演示 523, 524
- TensorFlow Hub，要点 522, 523
- 全变分 (TV) 去噪 30
- 迁移学习 334
- 迁移学习，优点
  - 数据需求 335
  - 效率 335
- 迁移学习，步骤 335
  - 特征提取 335
  - 微调 335
- TV去噪，函数
  - Chambolle 33
  - Rudin-Osher Fatemi算法 (ROFA) 30

### U
- U-Net 477
- U-Net，架构 477
- U-Net，组件 477
- U-Net，实现 478-481
- 无监督维纳 23
- 无监督维纳，实现 23

### V
- Vedo 421

### V

- Vedo，实现 422
- VGG16 532
- VGG16，实现 532-535
- VGG16，预防 536, 537
- VGG-UNet 483
- VGG-UNet，配置 483
- 视频拼接 264
- 视频拼接，方法 264
- 视频拼接，步骤 264, 265
- 视频拼接，术语
    - 时间补偿 267
    - 失败处理 267
    - 运动估计 267
    - 多相机同步 267
    - 时间一致性 267
- Visvis 420
- Visvis，实现 420, 421

### W

- 分水岭分割 147
- 分水岭分割，演示 148, 150
- 分水岭分割，步骤 148
- 分水岭分割，术语
    - 集水盆地 147
    - 梯度计算 147
    - 强度标记 147
    - 标签传播 147
    - 分割结果 147
- 小波 36
- 小波，架构 37
- 小波，概念
    - 二进尺度 37
    - 缩放 37
    - 平移 37
- 小波，实现 37
- 维纳滤波器，实现 19-21

### X

- XceptionNet 184
- XceptionNet，组件
    - 深度可分离卷积 186
    - 入口流 185
    - 出口流 185
    - 中间流 185
    - 跳跃连接 186

### Y

- Yolov3 359
- Yolov3，优势
    - 高精度 360
    - 单阶段检测 360
    - 速度 360
- Yolov3，架构 359
- Yolov3，实现 359
- Yolov3，预防 361, 362
- Yolov3，角色
    - GluonCV 361
    - MXNet 360
- YOLOv4 368
- YOLOv4，确保 368-370
- YOLOv4，预防 373-376
- YOLOv4，步骤 371-373
- YOLOv8 363
- YOLOv8，优势 364
- YOLOv8，架构 363
- YOLOv8，实现 364-367
- YOLOv8，模型 364
- YOLOv8，术语
    - 精度 363
    - 灵活性 363
    - 速度 363