

# 使用Python进行图像处理

一种实用方法

由
**Irshad Ahmad Ansari**
**Varun Bajaj** 编辑

![](img/46264a05a534b6eda30404030d74db15_0_0.png)

# 使用Python进行图像处理

一种实用方法

**在线访问：** [https://doi.org/10.1088/978-0-7503-5924-5](https://doi.org/10.1088/978-0-7503-5924-5)

# 使用Python进行图像处理

一种实用方法

**编辑**
**Irshad Ahmad Ansari**
*ABV-印度信息技术与管理学院，瓜廖尔，印度*

**Varun Bajaj**
*莫拉纳·阿扎德国家技术学院，博帕尔，印度*

**IOP** 出版社，布里斯托尔，英国

© IOP Publishing Ltd 2024

版权所有。未经出版商事先许可，或法律明确允许或在与相关权利组织达成协议的条款下，不得以任何形式或任何方式（电子、机械、影印、录制或其他方式）复制、存储于检索系统或传播本出版物的任何部分。根据版权许可机构、版权结算中心和其他复制权利组织颁发的许可条款，允许多份复制。

如需在上述规定之外使用IOP Publishing内容，可向 [permissions@ioppublishing.org](mailto:permissions@ioppublishing.org) 提出请求。

Irshad Ahmad Ansari 和 Varun Bajaj 已根据1988年《版权、设计和专利法》第77条和第78条，主张其作为本作品编辑被识别的权利。

ISBN 978-0-7503-5924-5 (电子书)
ISBN 978-0-7503-5922-1 (印刷版)
ISBN 978-0-7503-5925-2 (myPrint)
ISBN 978-0-7503-5923-8 (mobi)

DOI 10.1088/978-0-7503-5924-5

版本：20240701

IOP 电子书

英国图书馆编目出版数据：本书的编目记录可从英国图书馆获取。

由IOP Publishing出版，该公司为伦敦物理学会全资所有

IOP Publishing, No.2 The Distillery, Glassfields, Avon Street, Bristol, BS2 0GR, UK

美国办事处：IOP Publishing, Inc., 190 North Independence Mall West, Suite 601, Philadelphia, PA 19106, USA

献给我可爱的女儿‘Eimaan’

—Irshad Ahmad Ansari

献给我的父亲已故的Mahendra Bajaj和家人。

—Varun Bajaj

# 目录

前言 xiii

致谢 xv

编辑简介 xvi

撰稿人列表 xviii

撰稿人简介 xxi

## 1 使用Python进行图像分析和处理的基础 1-1
Akanksha Dixit

- 1.1 引言 1-1
- 1.2 图像分析和处理 1-2
  - 1.2.1 应用 1-4
- 1.3 Python—特性、应用 1-4
  - 1.3.1 Python 1-4
  - 1.3.2 Python应用 1-5
  - 1.3.3 Python库 1-5
- 1.4 OpenCV包 1-6
  - 1.4.1 OpenCV安装 1-7
  - 1.4.2 从包中导入模块 1-7
  - 1.4.3 使用不同库读取和显示图像 1-7
  - 1.4.4 图像属性 1-11
  - 1.4.5 图像分辨率： 1-12
  - 1.4.6 以灰度模式打开 1-13
  - 1.4.7 保存图像 1-14
- 1.5 一些Python代码和解释 1-14
  - 1.5.1 图像锐化 1-14
  - 1.5.2 图像缩放 1-17
  - 1.5.3 图像模糊 1-19
  - 1.5.4 图像水印 1-22
- 1.6 结论 1-26
- 参考文献 1-26

## 2 使用Python语言进行数字图像处理 2-1
Devanand Bhonsle, Ravi Mishra, Swati Hadke, Anupama Mohabansi, Prajakta Upadhye and Sheetal Mungale

- 2.1 引言 2-1
- 2.2 Python及其用于图像处理的库
  - 2.2.1 OpenCV
  - 2.2.2 NumPy
- 2.3 使用不同库进行图像处理的各种操作
  - 2.3.1 使用OpenCV进行读取、显示和保存操作
  - 2.3.2 OpenCV中的图像处理应用
- 2.4 结论
- 参考文献

## 3 Python中图像分割技术的回顾与实现

Siddharth Bhalerao, Sourabh Sahu and Saurabh Tewari

- 3.1 引言
- 3.2 基于阈值的图像分割
- 3.3 Python实现
- 3.4 边缘检测
- 3.5 基于机器学习的图像分割
- 3.6 无监督和半监督机器学习方法
- 3.7 使用KMC的聚类算法
- 3.8 使用Python实现
- 3.9 总结
- 参考文献

## 4 使用区域生长算法进行数字图像分割

Amin Sakhaei and Zahra Ghanbari

- 4.1 引言
- 4.2 图像分割的预处理方法
  - 4.2.1 转换为灰度
  - 4.2.2 缩放
  - 4.2.3 直方图均衡化
  - 4.2.4 边缘检测
  - 4.2.5 平滑滤波
  - 4.2.6 零填充
- 4.3 图像分割方法
- 4.4 提出的方法
  - 4.4.1 预处理Python代码（缩放和直方图均衡化）
  - 4.4.2 预处理Python代码（边缘检测和模糊） 4-15
  - 4.4.3 区域生长Python代码 4-18
  - 4.4.4 组合Python代码 4-21
- 4.5 结论 4-22
- 致谢 4-23
- 参考文献 4-23

## 5 OCT图像中的视网膜层分割 5-1

P V Sudeep, V R Deepthi and G Sreelekha

- 5.1 引言 5-1
- 5.2 相关工作 5-3
- 5.3 使用U-Net模型进行视网膜层分割 5-6
- 5.4 设计周期 5-7
  - 5.4.1 问题定义 5-7
  - 5.4.2 数据收集和预处理 5-7
  - 5.4.3 模型定义 5-11
  - 5.4.4 模型训练 5-15
  - 5.4.5 实验结果 5-19
- 5.5 结论 5-22
- 致谢 5-22
- 参考文献 5-22

## 6 使用Python中的小波阈值技术进行图像去噪 6-1

Devanand Bhonsle, Shruti Tiwari, Roshni Rahangdale, Manjushree Nayak, Ruhi Uzma Sheikh and Anu G Pillai

- 6.1 引言 6-1
- 6.2 文献综述 6-2
- 6.3 方法论 6-3
  - 6.3.1 小波变换 6-3
  - 6.3.2 离散小波变换 6-4
  - 6.3.3 小波分解 6-4
  - 6.3.4 小波重构 6-6
  - 6.3.5 基于小波的去噪技术 6-7
  - 6.3.6 硬阈值 6-8
  - 6.3.7 软阈值 6-9
  - 6.3.8 小波族 6-9
- 6.4 阈值选择 6-12
  - 6.4.1 Sure shrink 6-12
  - 6.4.2 Bayes shrink 6-13
- 6.5 图像去噪的Python代码 6-13
- 6.6 结果与讨论 6-15
- 参考文献 6-16

## 7 mpMRI中前列腺癌外周带和中央腺体区域的分割：与深度神经网络U-Net及其高级模型的比较分析

Anil B Gavade, Rajendra B Nerli, Pushkar Bansidhar Patil, Richa Ravi Siddannavar, Venkata Siva Prasad Bhagavatula and Priyanka A Gavade

- 7.1 引言 7-2
- 7.2 文献综述 7-4
- 7.3 材料 7-6
  - 7.3.1 数据集详情 7-6
  - 7.3.2 参考仓库详情 7-7
- 7.4 方法论 7-8
  - 7.4.1 分割模型 7-8
  - 7.4.2 分类模型 7-13
  - 7.4.3 算法 7-16
  - 7.4.4 评估指标 7-17
- 7.5 结果 7-18
  - 7.5.1 分割结果 7-18
  - 7.5.2 分类结果 7-20
- 7.6 结论 7-23
  - 7.6.1 未来工作范围 7-23
- 参考文献 7-23

## 8 光学字符识别：将图像转换为文本

Nikhil Kushwaha, Om Asati and Mainak Sadhya

- 8.1 引言 8-1
- 8.2 实现 8-2
  - 8.2.1 OCR模型结构（流程图） 8-2
  - 8.2.2 解释 8-2
- 8.3 模型部署 8-13
  - 8.3.1 预测步骤 8-13
  - 8.3.2 图像预测的Python代码 8-15
- 8.4 模型测试 8-17
  - 8.4.1 TEST1 8-17
  - 8.4.2 TEST2 8-17
  - 8.4.3 TEST3 8-18
  - 8.4.4 TEST4 8-18
- 8.5 结论 8-19
- 参考文献 8-19

## 9 使用二进制神经网络和CT图像自动识别COVID-19

Rajveer S Lalawat and Varun Bajaj

- 9.1 引言 9-1
- 9.2 相关工作 9-3
- 9.3 方法论 9-5
  - 9.3.1 数据集 9-5
  - 9.3.2 二进制神经网络 (BNNs) 9-5
- 9.4 二进制层实现 9-6
  - 9.4.1 QuantConv2D (QC) 9-8
  - 9.4.2 批归一化 (BN) 9-9
  - 9.4.3 最大池化层 (MPLs) 9-9
  - 9.4.4 全连接层 (FCLs) 9-10
  - 9.4.5 量化密集层 (QD) 9-10
  - 9.4.6 激活函数 9-11
- 9.5 结果 9-12
  - 9.5.1 Python伪代码 9-12
- 9.6 结论 9-17
- 参考文献 9-17

## 10 图像去斑点方法的回顾与实现

Rishab Sarkar and P V Sudeep

- 10.1 引言 10-1
- 10.2 斑点噪声 10-2
  - 10.2.1 医学图像中斑点噪声的特征 10-3
  - 10.2.2 斑点噪声模型 10-4
- 10.3 斑点噪声抑制方法 10-7
  - 10.3.1 传统去斑点方法 10-7

## 10.3.2 数据驱动的去斑点方法 10-15

10.4 实验结果 10-28

10.5 结论 10-28

致谢 10-30

参考文献 10-31

## 11 图像处理与机器学习技术在精准农业植被覆盖分类中的应用

Atiya Khan, C H Patil, Amol D Vibhute and Shankar Mali

11.1 引言 11-2

11.2 通过人工智能革新农业中的作物分类 11-4

11.3 数据收集与预处理 11-5

11.3.1 研究区域 11-5

11.3.2 数据集收集 11-5

11.3.3 感兴趣区域（AOI）的定位与选择及NDVI时间序列数据提取 11-7

11.4 特征提取与选择 11-8

11.5 方法论 11-14

11.5.1 数据加载与预处理： 11-14

11.5.2 使用深度学习模型 11-16

11.6 利用先进机器学习技术优化农业 11-22

11.7 机器学习在精准农业中的应用 11-23

11.7.1 作物产量预测 11-23

11.7.2 土壤湿度估算 11-24

11.7.3 作物病害检测 11-24

11.7.4 杂草检测与管理 11-24

11.7.5 精准畜牧业 11-25

11.8 机器学习在农业中的挑战与机遇 11-25

11.8.1 局限性与挑战 11-26

11.9 结论 11-27

参考文献 11-28

## 前言

Python在图像处理应用中的发展极为迅速，这得益于其开源特性和卓越的库支持。在图像处理领域工作的专业人士、学生和研究人员发现使用现有的库非常有帮助。他们甚至可以创建自己的库并供他人使用。这些特性使得Python的受欢迎程度得到了显著提升。

图像处理是一项相当复杂的计算。通过使用基于矩阵的计算可以高效地完成。此外，机器学习和人工智能领域的发展也极大地促进了图像处理领域的进步。过去，Python已被证明是实现这种结合（即机器学习支持的图像处理）的绝佳平台。

Python提供了许多预训练的机器学习模型。通过少量的迁移学习，这些模型可以轻松用于不同的图像处理任务。图像去噪、字符识别和图像锐化等应用是受此升级影响的一些领域。

本书旨在汇集图像处理领域的最新趋势，并为在该领域工作的读者、学生和研究人员提供实践指导。本书包含以示例为导向的图像处理应用和机器学习模型讲解。使用Python进行实现工作，以使本书对广大读者有用。

第1章介绍了不同的Python库及其在图像处理领域的应用。第2章对图像处理操作（如去噪、图像分割、边缘检测、物体识别、图像锐化、分类、特征检测与匹配、图像分析与处理）进行了方法论研究。第3章介绍了使用Python实现三种不同图像分割技术的分步过程。第4章探讨了改进图像不同区域分割的过程。因此，对测试图像进行了自适应等预处理，然后使用8邻域执行区域生长算法以生成新像素。第5章讨论了视网膜层分割的原理，并详细阐述了OCT图像中视网膜层分割的深度学习方法设计周期。第6章提供了基于小波软阈值技术的去噪方法。第7章对包括U-Net、3D U-Net、V-Net和nU-Net在内的各种深度学习架构进行了比较评估，结果显示nnU-Net在准确分割外周带（PZ）和中央腺体（CG）区域的前列腺癌方面表现出优越的性能。第8章描述了光学字符识别（OCR）提取图像文本内容的工作原理以及卷积神经网络（CNN）的实现。第9章基于人工智能（AI）和二进制神经网络（BNN），利用计算机断层扫描（CT）图像对冠状病毒病（COVID-19）进行分类。第10章回顾了过去开发的重要图像去斑点方法。第11章阐述了利用图像处理和机器学习进行精准农业所涉及的各种数据收集、预处理、特征提取、模型训练和预测阶段。

## 致谢

Ansari博士向他的妻子、家人和老师们表示衷心的感谢，感谢他们持续的支持和鼓励。

Bajaj博士向他的母亲Prabha、妻子Anuja和女儿Avadhi、Avyana表示由衷的感谢，感谢她们在完成这本关于《Python图像处理：实践方法》的重要书籍过程中给予的出色支持和鼓励。他最深切的感谢献给他的岳父和岳母，感谢他们持续的激励。这本书是真诚努力的成果，只有在家人巨大的支持下才能完成。

我们衷心感谢ABV-IIITM Gwalior的S N Singh教授和Maulana Azad国家技术学院（MANIT）Bhopal的Karunesh Kumar Shukla教授的支持和鼓励。我们要感谢我们所有的朋友、祝福者以及所有激励我们做得更多、更好的人。我们真诚地感谢所有为本书撰写相关理论背景和应用的撰稿人。

我们谦逊地感谢John博士和IOP的所有编辑人员，感谢他们出色的支持、必要的帮助、赞赏和快速响应。我们也希望感谢IOP给予我们这个机会，与一家信誉良好的出版商合作，为一个相关主题做出贡献。最后，我们要感谢所有以各种方式帮助我们编辑这本书的人。

Bajaj博士特别感谢他的家人，在他编辑这本书的整个过程中给予的鼓励。本书衷心献给他的父亲，他在本书完成之前已先行前往天堂。

最后但同样重要的是，我们还要感谢上帝赐予我们祝福和力量，使我们能够完成这种新颖而高质量的工作。

Irshad Ahmad Ansari
Varun Bajaj

## 编者简介

## Irshad Ahmad Ansari

**Irshad Ahmad Ansari**（博士，IEEE高级会员20）自2023年6月起在印度ABVIIITM Gwalior电气与电子工程系担任一级助理教授。他于2010年在印度勒克瑙的Gautam Buddh技术大学（前北方邦技术大学）获得电子与通信工程学士学位，并于2012年在印度旁遮普邦贾朗达尔的Dr B R Ambedkar国家技术学院（NIT）获得控制与仪器仪表硕士学位。他于2017年在印度鲁尔基理工学院完成博士学位，获得人力资源发展部（MHRD）教学助理奖学金，随后加入韩国光州科学技术院担任博士后研究员。之后，他加入PDPM IIITDMJ担任二级助理教授。他的主要研究兴趣包括信号与图像处理、电子设计、机器学习、生物医学信号处理、计算机视觉等。他作为IEEE、IOP Publishing、Elsevier和Springer等主要国际出版商的活跃技术审稿人做出贡献。他拥有超过70篇出版物，其中包括29篇SCI/SCIE期刊论文、28篇国际会议论文、4本编辑书籍和6个书籍章节。他的出版物的引用影响约为1200次引用，h指数为19，i10指数为27（Google Scholar 2023年12月）。他指导了三名（已授予学位）博士生和14名硕士生。他被美国斯坦福大学列为全球前2%的研究人员/科学家（2023年10月）。

## Varun Bajaj

**Varun Bajaj**（博士，IEEE高级会员20）自2024年1月起在印度博帕尔的Maulana Azad国家技术学院电子与通信工程系担任副教授。他于2021年7月至2024年1月在印度贾巴尔普尔的印度信息技术、设计与制造学院（IIITDM）电子与通信工程系担任副教授。他于2014年3月至2021年7月在IIITDM Jabalpur担任助理教授。他还在2013年9月至2014年3月期间在IIITDM Jabalpur担任访问教师。他于2009年至2010年在印度印多尔的Shri Vaishnav技术与科学学院电子与仪表系担任助理教授。他于2014年在印度印多尔理工学院电气工程系获得博士学位。他于[此处原文不完整]在印度印多尔的Shri Govindram Seksaria技术与科学学院获得微电子与VLSI设计荣誉硕士学位。

## 贡献者列表

**Om Asati**
PDPM印度信息技术设计与制造学院，贾巴尔普尔，印度

**Varun Bajaj**
莫拉纳·阿扎德国家技术学院，博帕尔 462003，中央邦，印度

**Venkata Siva Prasad Bhagavatula**
美敦力公司，海得拉巴，印度

**Siddharth Bhalerao**
知识之河技术与科学学院，印度

**Devanand Bhonsle**
SSTC，比莱，印度

**V R Deepthi**
国家技术学院卡利卡特分校，卡利卡特，印度

**Akanksha Dixit**
PDPM IIITDM贾巴尔普尔，中央邦，印度

**Anil B Gavade**
电子与通信系，KLS Gogte技术学院，贝拉加维，卡纳塔克邦，印度

**Priyanka Gavade**
计算机科学与工程系，KLE协会M.S. Sheshgiri工程与技术学院，贝拉加维，卡纳塔克邦，印度

**Zahra Ghanbari**
生物医学工程系，阿米尔卡比尔技术大学，德黑兰，伊朗

**Swati Hadke**
GHRCE，那格浦尔，印度

**Atiya Khan**
计算机科学学院，Vishwanath Karad博士MIT世界和平大学，浦那，马哈拉施特拉邦，印度

**Nikhil Kushwaha**
印度信息技术设计与制造学院，贾巴尔普尔，印度

**Rajveer S Lalawat**
PDPM IIITMJ，贾巴尔普尔，印度

**Shankar Mali**
计算机科学学院，Vishwanath Karad博士MIT世界和平大学，浦那，马哈拉施特拉邦，印度

**Ravi Mishra**
GHRCE，那格浦尔，印度

**Anupama Mohabansi**
GHRCE，那格浦尔，印度

**Sheetal Mungale**
GHRCE，那格浦尔，印度

**Manjushree Nayak**
NIST（自治），贝汉普尔，奥里萨邦，印度

**Rajendra B Nerli**
泌尿科，JN医学院，印度

**Chandrashekhar H Patil**
计算机科学学院，Vishwanath Karad博士MIT世界和平大学，浦那，马哈拉施特拉邦，印度

**Pushkar Bansidhar Patil**
电子与通信系，KLS Gogte技术学院，贝拉加维，卡纳塔克邦，印度

**Anu G Pillai**
卡林加大学，赖布尔，恰蒂斯加尔邦，印度

**Roshni Rahangdale**
SSTC，比莱，恰蒂斯加尔邦，印度

**Mainak Sadhya**
印度信息技术设计与制造学院，贾巴尔普尔，印度

**Sourabh Sahu**
知识之河技术与科学学院，印度

**Amin Sakhaei**
生物医学工程系，阿米尔卡比尔技术大学，德黑兰，伊朗

**Rishab Sarkar**
国家技术学院卡利卡特分校，卡利卡特，印度

**Ruhi Uzma Sheikh**
ACET，那格浦尔，马哈拉施特拉邦，印度

**Richa Ravi Siddannavar**
电子与通信系，KLS Gogte技术学院，贝拉加维，卡纳塔克邦，印度

**G Sreelekha**
国家技术学院卡利卡特分校，卡利卡特，印度

**P V Sudeep**
国家技术学院卡利卡特分校，卡利卡特，印度

**Saurabh Tewari**
知识之河技术与科学学院，印度

**Shruti Tiwari**
SSTC，比莱，恰蒂斯加尔邦，印度

**Prajakta Upadhye**
GHRCE，那格浦尔，印度

**Amol D Vibhute**
Symbiosis计算机研究学院（SICSR），Symbiosis国际（认定）大学，浦那，马哈拉施特拉邦，印度

## 贡献者简介

**Om Asati**

![](img/46264a05a534b6eda30404030d74db15_21_0.png)

我是一名学生，目前就读于PDPM印度信息技术、设计与制造学院贾巴尔普尔分校（IIITDMJ）二年级。我正在攻读电子与通信工程（ECE）技术学士（BTech）学位。

我于2003年9月17日出生于中央邦的恰塔尔普尔，那里是我的家乡。

在IIITDMJ，我一直在学习与电子学、通信系统和信号处理相关的各种课程。该学院专注于信息技术、设计和制造，为我提供了这些领域的全面教育。

作为BTech项目的二年级学生，我已经有机会参与学术研究、与同学合作，并从事实践项目。我得以探索自己在电子与通信工程领域的兴趣。

随着我继续我的学术之旅，我对未来的机遇感到兴奋。我希望能为该领域做出重大贡献，并利用我的知识和技能对社会产生积极影响。

总的来说，我为成为PDPM IIITDMJ的学生感到自豪，我正在追求我对电子与通信工程的热情，并期待着未来。

**Venkata Siva Prasad Bhagavatula**

![](img/46264a05a534b6eda30404030d74db15_21_1.png)

**Venkata Siva Prasad Bhagavatula** 在印度海得拉巴的美敦力创新与工程中心担任首席系统工程师。Venkata Siva Prasad Bhagavatula 在达尔瓦德的卡纳塔克大学获得了仪器工程学士学位，并在英国利物浦约翰摩尔大学获得了数据科学理学硕士（在线）学位。他持有一项专利，并在医疗保健行业的研发部门以不同角色参与了四个新产品的发布。他在硬件和系统工程领域拥有19年的经验。他的主要工作领域是系统工程。他的主要兴趣包括医疗设备、数据科学以及机器学习在医学成像中的应用。

**Siddharth Bhalerao**

![](img/46264a05a534b6eda30404030d74db15_21_2.png)

**Siddharth Bhalerao 博士** 目前在印度贾巴尔普尔的知识之河技术与科学学院计算机科学与工程系（CSE）担任助理教授。他在PDPM印度信息技术与科学学院贾巴尔普尔分校获得了博士学位。他在博帕尔的拉吉夫·甘地技术大学获得了电子与通信工程学士学位和数字通信硕士学位。他的研究兴趣包括信号与图像处理、水印、物联网（IoT）、人工智能和机器学习。

**Devanand Bhonsle**

![](img/46264a05a534b6eda30404030d74db15_22_0.png)

**Devanand Bhonsle 博士** 分别于2004年、2008年和2019年从赖布尔的Pt. RSSU、比莱的CSVTU获得了电子与电信工程的学士、硕士和博士学位。他自2005年7月起在比莱的Shri Shankaracharya技术校区工程学院担任高级助理教授。他拥有18年的经验。他的研究兴趣包括信号处理和图像处理。他在各种同行评审期刊上发表/合著了30篇论文。他撰写了8个书籍章节和1本书，并在国内外会议上发表了30篇论文。

**V R Deepthi**

![](img/46264a05a534b6eda30404030d74db15_22_1.png)

**V R Deepthi** 于2005年从印度泰米尔纳德邦滕卡西的S Veerasamy Chettiar工程与技术学院获得了计算机科学与工程学士学位，并于2015年从印度喀拉拉邦卡利卡特的国家技术学院获得了计算机科学与工程硕士学位。她于2009年加入喀拉拉邦特里凡得琅工程学院计算机科学与工程系担任讲师，目前在该系担任助理教授。她的研究兴趣包括机器学习和深度学习技术在生物医学图像分析中的应用。

**Akanksha Dixit**

![](img/46264a05a534b6eda30404030d74db15_22_2.png)

**Akanksha Dixit** 分别于2009年和2012年从印度博帕尔的拉吉夫·甘地技术大学获得了电子与通信工程学士学位和嵌入式系统与VLSI设计硕士学位。她曾在印度贾巴尔普尔的知识之河技术与科学学院担任助理教授。她目前是印度贾巴尔普尔PDPM-印度信息技术、设计与制造学院的研究员。她的研究兴趣包括生物医学信号处理、机器学习和深度神经网络。

## 阿尼尔·B·加瓦德

**阿尼尔·B·加瓦德博士**是电子与通信工程领域一位成就卓著的研究员和教育家。他于2000年获得印度达尔瓦德卡纳塔克大学仪器工程学士学位。随后，他继续深造，于2005年完成数字电子技术硕士学位。2019年，他成功获得印度贝拉加维维斯韦斯瓦拉亚理工大学博士学位，专业方向为应用深度学习技术进行卫星影像的土地利用/土地覆盖分类。他目前在印度卡纳塔克邦贝拉加维的KLS Gogte技术学院电子与通信系担任副教授。他通过在知名期刊上发表论文以及参与各种国际和国内会议，为学术界做出了重要贡献。他的研究兴趣主要围绕可解释人工智能、以人为中心的人工智能、计算机视觉和机器感知。

## 普里扬卡·A·加瓦德

**普里扬卡·A·加瓦德**分别于2007年和2009年获得印度卡纳塔克邦维斯韦斯瓦拉亚理工大学计算机科学与工程学士和硕士学位。她目前在图像处理和深度学习领域从事研究工作。她目前是KLE理工大学M.S.谢什吉里工程技术学院的助理教授。普里扬卡·加瓦德在各类同行评审期刊上发表/合著了五篇论文。此外，她还在国际会议上发表了约两篇论文。

## 扎赫拉·甘巴里

**扎赫拉·甘巴里**于2005年获得伊朗马什哈德费尔多斯大学电子工程学士学位。2011年，她获得伊朗德黑兰谢里夫理工大学生物医学工程硕士学位。2020年，她获得伊朗德黑兰阿米尔卡比尔理工大学生物医学工程博士学位。她曾在萨贾德理工大学、伊玛目礼萨国际大学和卡亚姆高等教育学院担任兼职教授。此外，她曾在伊朗德黑兰阿尔扎赫拉大学电气工程与计算机工程系任教（2016-2021年）。目前，她是伊朗马什哈德费尔多斯大学、伊朗德黑兰沙希德·贝赫什提大学和伊朗德黑兰阿米尔卡比尔理工大学的兼职教授。她发表了14篇以上期刊和会议论文，以及8个书籍章节。她的研究和教学兴趣包括生物医学信号与图像处理、神经科学、认知科学、模拟与数字电子学。

## 斯瓦蒂·哈德克

**斯瓦蒂·哈德克**是印度马哈拉施特拉邦阿姆拉瓦蒂G H Raisoni大学电子与电信工程学科的研究学者。她于2011年获得印度那格浦尔RTMNU大学工程学士学位。2015年获得印度那格浦尔RTMNU大学技术硕士学位。自2011年9月至今，她在印度那格浦尔GHRIET担任助理教授。她在各类知名国际和国内出版商的期刊/会议上发表/合著了9篇研究论文。她的研究兴趣包括视频镜头边界检测、嵌入式系统和人工智能等。

## 阿蒂亚·汗

**阿蒂亚·汗**是印度马哈拉施特拉邦浦那Vishwanath Karad MIT世界和平大学计算机科学学院的博士研究生。她是印度马哈拉施特拉邦那格浦尔G H Raisoni工程学院的助理教授。她获得印度马哈拉施特拉邦那格浦尔RTMNU大学计算机应用硕士（计算机科学）研究生学位。她拥有18年以上的学术经验，在本科和研究生层面从事教学、研究和创新工作，并为Scopus、SCIE和UGC索引的10多篇同行评审期刊、书籍章节和会议论文做出了贡献。她的研究兴趣领域包括地理信息系统、高光谱-多光谱遥感、模式识别和图像处理。

## 尼基尔·库什瓦哈

我是**尼基尔·库什瓦哈**，目前在印度中央邦贾巴尔普尔PDPM印度信息技术、设计与制造学院攻读电子与通信工程学士学位。

我于2002年4月29日出生于印度恰蒂斯加尔邦的孔达加翁。从小，我就对电子设备及其复杂的工作原理产生了浓厚的兴趣，激发了探索其无限可能性的渴望。这种与生俱来的好奇心和热情促使我攻读电子与通信工程学士学位，让我能够更深入地探索电子与通信工程领域。

作为PDPM印度信息技术、设计与制造学院贾巴尔普尔分校的学生，我有幸受益于一个培养和支持性的学术环境。该学院以其对学术卓越、创新和设计的承诺而广为人知。我能够接触到尖端技术和最先进的实验室，这使我能够培养实践技能并获得宝贵的实践经验，为未来的挑战和机遇做好准备。

除了学术追求外，我还积极参与学院内的课外活动和倡议。我是多个学生组织和俱乐部的积极成员，与志同道合的人合作，为创新项目做出贡献。我出色的人际交往能力和团队协作能力赢得了同学和教授的尊重和钦佩。

展望未来，我的最终目标是利用我的知识和技能，在电子与通信工程领域产生重大影响。我渴望为尖端技术的发展做出贡献，并应对现实世界的挑战。凭借我坚定不移的奉献精神、对学术卓越的承诺以及对知识的渴望，我有望成为电子行业受人尊敬的专业人士。

## 拉吉维尔·辛格·拉拉瓦特

**拉吉维尔·辛格·拉拉瓦特**于2013年获得印度萨格尔政府英迪拉·甘地工程学院电子与通信工程学士学位，2019年获得印度瓜廖尔ABV印度信息技术与管理学院技术硕士学位。他曾在印度卡纳塔克邦班加罗尔的Sion半导体私营有限公司担任设计工程师。他目前是印度贾巴尔普尔482005 PDPM印度信息技术、设计与制造学院电子与通信工程系的博士研究生（邮箱：21pece05@iiitdmj.ac.in）。

## 尚卡尔·马利

**尚卡尔·马利教授**目前在Vishwanath Karad MIT世界和平大学计算机科学系担任教授。他还兼任MIT-WPU的IQAC主任。他拥有23年教授MCA和MSc（计算机科学）学生的经验。他于2011年获得索拉普尔大学计算机科学博士学位，并于2004年通过计算机科学SET考试。他指导的两名学生已成功从浦那萨维特里拜·普勒大学获得博士学位。他目前在浦那MIT世界和平大学指导两名博士生。他的研究领域包括数字图像处理、模式识别和自然语言处理。

# 使用Python进行图像处理

## 拉维·米什拉

**拉维·米什拉博士**自2019年7月起在印度马哈拉施特拉邦阿姆拉瓦蒂G H Raisoni大学电子与电信工程系担任教职。他于2010年2月至2019年7月在SSTC担任高级助理教授，2009年8月至2010年2月在DIMAT赖布尔担任高级讲师。他还于2006年1月至2008年3月在Indus Global Software Solutions担任研发主管。他于2002年获得印度赖布尔BIT电子与电信工程学士学位，2008年获得浦那COE电子与电信工程硕士学位。他于2017年获得印度比拉斯布尔C V Raman大学博士学位。他在IEEE和Springer等各类知名国际出版商的期刊/会议上发表/合著了77篇研究论文。他的研究兴趣包括视频镜头边界检测、基于物联网的应用设计和无人机应用。他拥有441次引用，h指数为10，i-10指数为10。他指导了24名技术硕士研究生，目前有8名博士研究生在他的指导下。他在浦那COE攻读技术硕士期间获得了MHRD奖学金。

## 阿努帕玛·莫哈班西

**阿努帕玛·莫哈班西女士**于2007年获得印度那格浦尔Ramdeobaba Kamla Neharu工程学院（RTMNU）电子工程学士学位，2015年获得G H Raisoni女子工程学院（RTMNU）无线通信与计算硕士学位。她正在印度那格浦尔G H Raisoni工程技术学院攻读无线通信博士学位。她的第2章已发表在《认知传感器：第1卷》一书中，并有一项题为“人工智能和物联网模型在土壤监测和作物管理中的功效”的已授权专利。最近，她在印度那格浦尔G H Raisoni工程技术学院（GHRIET）担任助理教授，拥有8年的教学经验。

## 希塔尔·蒙加莱

**希塔尔·蒙加莱女士**于2014年获得印度拉吉夫·甘地技术大学数字通信技术硕士学位，2006年获得印度那格浦尔Rashtrasant Tukadoji Maharaj大学电子工程学士学位。她在印度那格浦尔G H Raisoni工程学院电子与电信工程系担任助理教授。她在各类工程学院拥有总计15年的教学经验。她拥有三项专利和两项版权。她发表了八篇以上国际期刊论文和会议论文。

## Manjushree Nayak

**Manjushree Nayak 博士**目前在奥里萨邦贝汉普尔的 NIST 科学技术学院（自治）计算机科学与工程系担任副教授。此前，她曾在恰蒂斯加尔邦赖布尔的 MATS 大学 MSIT 系担任助理教授。她在学术和行政管理领域拥有 18 年的工作经验。她已完成计算机应用与信息技术博士学位。她的研究兴趣领域包括大数据、机器学习、软计算、无线传感器网络、物联网、深度学习和数据分析。她已出版两本书，并在国内外期刊上发表了超过 25 篇论文。她是 IEEE、IGI Global 和 Oxford 等多家知名期刊的审稿人。她曾在国内外会议上发表过 5 次以上主旨/受邀演讲，并主持过多次技术会议。她是印度科学大会、国际工程师协会、计算机科学教师协会和科学出版协会的终身会员。

## Rajendra B Nerli

**Rajendra B Nerli 博士**是一位杰出的泌尿科医生，目前担任多个重要职位，包括临床服务主任、KLE 肾脏基金会主任，以及 KLE 高等教育与研究学院 JN 医学院泌尿科教授。他拥有广泛的学术背景，包括 MS、MCH、博士学位和 MBA，专攻小儿泌尿科、女性泌尿科和泌尿肿瘤学。Nerli 博士对该领域做出了显著贡献，他在贝拉加维领导了肾脏移植项目，并在 JN 医学院建立了 MCH 培训项目。他的卓越成就获得了多项著名奖项的认可，包括卡纳塔克邦 Rajyotsava 奖、Doctor Joshi 金牌奖以及 Pinnamaneni 金牌奖和演讲奖。他在印度泌尿学会、美国泌尿学会、国际尿控学会和国际儿科肿瘤学会等专业协会中享有盛誉。Nerli 博士拥有令人印象深刻的出版记录，已撰写超过 350 篇论文，并参与了 10 本书的章节编写。

## 使用 Python 进行图像处理

## Chandrashekhar Himmatrao Patil

**Chandrashekhar Himmatrao Patil 博士**于 2016 年获得浦那大学的 MCA 学位和浦那 Bharati Vidyapeeth 认可大学的计算机科学博士学位。他于 2008 年加入计算机科学系（现为 Dr Vishwanath Karad MIT 世界和平大学）担任教职。自 2008 年 12 月以来，他一直在计算机科学与应用系工作，目前担任副教授。他的研究兴趣包括模式识别、图像处理、传感数据分析和卫星图像处理。Patil 博士在各种高影响因子、同行评审的期刊上发表/合著了七篇论文。Patil 博士撰写了两本书的章节，并在国际会议上发表了约 45 篇论文。Patil 博士已获得两项专利和三项版权。

## Pushkar Bansidhar Patil

**Pushkar Bansidhar Patil**目前在梅赛德斯-奔驰印度研发公司担任研究生工程师培训生。他已成功完成卡纳塔克邦贝尔高维 K L S Gogte 技术学院的电子与通信工程学士学位。Pushkar 在工程学习期间积极参与多个项目，在人工智能、机器学习和深度学习领域获得了丰富的经验。这些项目极大地激发了他对该领域的兴趣，激励他进一步探索并为人工智能、机器学习和深度学习的进步做出贡献。

## Anu G Pillai

**Anu G Pillai**在赖布尔卡林加大学电气工程系担任助理教授。她于 2004 年获得中央邦博帕尔 Rajiv Gandhi Prodhogiki Vishwavidyalay 附属的政府理工学院（Durg）电气工程文凭，并于 2007 年从 Bhilai MPCCET 获得电气工程学士学位，随后于 2014 年从 Bhilai SSTC 获得电力系统工程硕士学位。她在学士学位（最后一年）的大学考试中获得第二名，随后在硕士学位中获得荣誉。目前，她正在赖布尔卡林加大学攻读电气工程博士学位。她于 2008 年 6 月至 2022 年 11 月在 Bhilai SSTC 电气工程系担任助理教授。她在著名的国际和国内期刊及会议上发表了超过 20 篇论文，包括 Scopus 期刊。她还参加了 AICTE Parakh 项目培训，并是参与构建 AICTE 评估问题的专家之一。她的研究兴趣包括可再生能源、电网集成和电能质量。她是卡林加大学电气工程系的 IQAC 协调员，也是工程研究与出版研究所（IFERP）和 IAENG 的专业会员。

## Roshni Rahangdale

**Roshni Rahangdale**于 2002 年获得 Durg BIT 的电气工程学士学位，并于 2010 年获得 Bhilai SSTC 的电气工程硕士学位。她正在 Durg BIT 攻读博士学位。目前，她在 Bhilai SSTC 电气工程系担任助理教授，拥有 20 年的总工作经验。她的研究兴趣包括电力系统保护、数字继电保护、电能质量和电力系统暂态。

## Mainak Sadhya

我是 **Mainak Sadhya**，目前是 PDPM 印度信息、技术、设计与制造学院（IIITDMJ）贾巴尔普尔分校的二年级学生。我正在电子与通信工程系攻读技术学士学位。我于 2002 年 12 月 24 日出生，家乡是贾巴尔普尔。我已完成位于贾巴尔普尔的基督教会男子高级中学的学业。

在 IIITDMJ，我一直在学习与电子、通信系统和信号处理相关的各种科目，这些被认为是该领域的支柱。该学院专注于信息技术、设计和制造，为我提供了这些领域的全面教育。

作为技术学士二年级学生，我已经有机会参与学术活动、与同学合作并参与实践项目。我得以在电子与通信工程领域探索自己的兴趣。

我对未来的机遇感到兴奋，我将继续我的学术之旅。我希望为该领域做出重大贡献，并利用我的知识和技能对社会产生积极影响。我真的很期待看到未来会怎样，我会继续更加努力，实现我的抱负以及父母寄予我的梦想。

总的来说，我很自豪能成为 PDPM IIITDMJ 的学生，追求我对电子与通信工程的热情，并期待着未来。

## Sourabh Sahu

**Sourabh Sahu 博士**从斋浦尔 MNIT 获得电子与通信工程硕士学位和博士学位。他精通 Python（包括用于机器学习和深度学习算法的 Tensorflow、Scikit-Learn 和 Keras）、C 和 C++，以及各种数值计算工具，如 OptiFDTD、Lumerical MODE Solver、MATLAB、SCILAB。他目前在贾巴尔普尔 GGITS 电子与通信工程系担任副教授，此前曾在贾巴尔普尔工程学院（根据 TEQIP-III 项目）担任助理教授，并在赖布尔 NIT 担任临时教员。他是 TEQIP-III 协作研究计划（CRS）下研究项目的获得者，总资助金额为印度人力资源发展部提供的 19.45 万卢比。他在国际和国内知名索引期刊和会议上发表了超过 17 篇研究论文。他还担任过多家期刊的审稿人。他的研究兴趣包括为预测性数据分析设计、预处理、验证、调试和建模人工智能和机器学习算法。

## Amin Sakhaei

**Amin Sakhaei**目前是伊朗德黑兰阿米尔卡比尔技术大学生物医学工程专业的高年级本科生。此前，他在德黑兰沙希德·贝赫什提大学认知与脑科学研究所（ICBS）担任研究实习生，积累了经验。在此期间，他在 Reza Khosrowabadi 博士的指导下工作。

目前，Amin 正沉浸在虚假记忆和生物医学图像处理的研究中。他在 Zahra Ghanbari 博士的实验室中进行这项研究。他的主要研究兴趣包括医学和生物医学图像与信号处理、深度学习、认知神经科学、记忆和大脑连接。

## Rishab Sarkar

**Rishab Sarkar**毕业于印度西孟加拉邦加尔各答大学，获得电子与通信工程学士学位。他于 2022 年完成本科学业，目前正在印度喀拉拉邦卡利卡特国家技术学院攻读信号处理硕士学位。他的研究兴趣围绕着医学成像中的计算方法、医学图像分析、计算机视觉和机器学习等前沿领域。

# 使用Python进行图像处理

## Ruhi Uzma Sheikh

**Ruhi Uzma Sheikh** 于2005年在赖布尔的Pt. Ravi Shankar Shukla大学获得电气与电子工程学士学位，2010年在比莱的CSVTU获得电力系统工程硕士学位，并于2021年在博帕尔（中央邦）塞霍尔的Sri Satya Sai技术与医科大学获得电气工程博士学位。她目前在那格浦尔的RTM那格浦尔大学担任助理教授，拥有16年的教学经验。她在各种期刊和会议上发表了30篇研究论文。她的研究兴趣是能源管理和智能电网应用的实时应用。

## Richa Ravi Siddannavar

**Richa Ravi Siddannavar** 是一位崭露头角的工程师，拥有卡纳塔克邦贝尔高维的K L Sogte技术学院电子与通信工程学士学位。在工程学习期间，她参与了涉及植物细胞核分割、医生手写识别和前列腺癌检测的项目，展现了她对人工智能、机器学习和深度学习的热情。凭借对这些领域及其广泛应用的浓厚兴趣，Richa旨在在人工智能、机器学习和深度学习领域建立成功的职业生涯。她精通这些技术，并渴望为前沿研究和创新做出贡献。

## G Sreelekha

**G Sreelekha 博士** 于1997年在印度喀拉拉邦特里凡得琅工程学院获得电子与通信工程学士学位，2000年在印度喀拉拉邦科钦科学与技术大学获得数字电子学硕士学位，并于2009年在印度喀拉拉邦卡利卡特国家技术学院获得博士学位。她于2000年加入卡利卡特国家技术学院电子与通信工程系担任讲师，目前在该系担任教授。她的主要研究兴趣是图像和视频压缩、生物医学信号处理、数字信号处理的高效架构以及机器学习。Sreelekha博士在各种高影响因子、同行评审期刊上发表/合著了14篇论文，并在各种国际会议上发表了28篇论文。她是IEEE、电子、信息与通信工程师学会的高级会员。

## P V Sudeep

P V Sudeep 博士目前在印度喀拉拉邦卡利卡特国家技术学院电子与通信工程系担任助理教授。他在印度蒂鲁吉拉帕利的NIT获得博士学位，在喀拉拉大学获得硕士和学士学位。研究兴趣在于医学成像的计算方法、医学图像分析、计算机视觉、自然语言处理和机器学习领域。他在各种高影响因子、同行评审的国际期刊和会议上发表了多篇研究文章。他还是IEEE和ISTE等多个专业组织的成员。他还担任多个知名同行评审期刊的审稿人和编委会成员，以及多个国际会议的技术委员会成员。

## Saurabh Tewari

Saurabh Tewari 博士于2012年在北方邦技术大学获得电气与电子工程学士学位。他于2013年通过GATE考试，并加入拉吉夫甘地石油技术学院石油工程项目攻读硕士学位。他于2015年完成石油工程硕士学位，并于2021年从RGIPT获得博士学位。他的工业经验包括在海军船坞担任8个月的HSE官员。他还在2021年服务于Algo8 AI Private Limited（一家加拿大公司）。他目前在贾巴尔普尔的Gyan Ganga教育集团计算机科学系担任副教授。他是人工智能和数据驱动模型的专家。他曾于2019年在埃及苏伊士大学的欧洲地球科学家与工程师协会部门杂志上被介绍为青年石油研究员。他还赢得了由石油工程师协会组织的2019年南亚太平洋地区论文竞赛一等奖，并被选为代表南亚地区参加2019年美国ATCE国际论文竞赛。他被提名为2018-19年度SPE ADIPEC青年专业人士。他还于2006年在环境意识竞赛中获得全印第一名，并从‘JIM CORBET’获得金牌。他拥有六篇国际期刊论文和一篇国内期刊论文。

## Shruti Tiwari

Shruti Tiwari 博士分别于2007年、2009年和2021年在赖布尔的Pt. RSSU获得学士学位，在比莱的CSVTU获得硕士和博士学位，专业为电气与电子工程和电气工程。她自2007年7月起在比莱的Shri Shankaracharya技术校区工程学院担任高级助理教授。她拥有15年的经验。她的研究兴趣包括能源管理系统、可持续能源和信号处理。她在各种同行评审期刊上发表/合著了多篇论文。她的工作已获得专利。她撰写了一本书章节和一本书，并在国家/国际会议上发表论文。

## Prajakta Upadhye

**Prajakta Upadhye 女士** 于2014年在那格浦尔的Rashtrasant Tukadoji Maharaj大学获得电子（通信）硕士学位，并于2003年在阿默拉瓦蒂大学获得电子与电信学士学位。她目前在那格浦尔的GH Raisoni工程技术学院电子与电信系担任助理教授，总共有12年的工作经验。她的研究兴趣包括图像处理和物联网应用。Prajakta Upadhye在各种期刊和会议上发表/合著了三篇论文。她撰写了一本书章节并拥有一项专利。她是印度技术教育学会、工程师学会（印度）和国际工程师协会专业学会的会员。

## Amol D Vibhute

**Amol D Vibhute 博士** 在印度马哈拉施特拉邦奥兰加巴德的Dr Babasaheb Ambedkar Marathwada大学计算机科学与技术系获得计算机科学博士学位（地理空间技术领域）、计算机科学硕士和哲学硕士学位。他是印度马哈拉施特拉邦浦那的Symbiosis国际（认定）大学Symbiosis计算机研究学院的助理教授。他在研究、创新和本科/研究生教学方面拥有超过8.5年的学术经验。他的六项印度专利处于授权阶段，一项国际专利已获得授权，他发表/合著了超过65篇被Scopus/SCIE/UGC索引的知名国际期刊、书籍章节和会议论文。根据谷歌学术、Scopus和Web of Science，他目前的研究论文引用次数分别超过600+、242和104，h指数分别为13、7和5。他的专业领域是高光谱-多光谱遥感、地理信息系统以及土壤、作物、城市区域等的遥感。他的研究兴趣包括地理空间技术、数字图像处理、模式识别、大数据分析、物联网、机器学习和人工智能。他是ISPRS、IAEng、CSTA、IACSIT和ISCA的会员。

# 使用Python进行图像处理

一种实践方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第1章

## 使用Python进行图像分析和处理的基础

Akanksha Dixit

数字图像在图像处理过程中被分析和处理，主要目的是提高其质量或获取数据以供后续使用。使用各种基于计算机的算法分析和处理图像，通常称为图像处理。它包括多种功能，如图像存储、信息提取、表示、增强和图像解释等。对于这类图像任务，Python成为一个可接受的选择。本章除了提供使用Python包进行实际图像处理的入门知识外，还对图像处理的各个方面进行了基本概述。此处，所有代码示例均使用Python 3编写。本章介绍了不同的Python库，并编写了Python代码来使用这些库分析图像。

### 1.1 引言

图像几乎无处不在。人类可以在几秒钟内轻松识别图像或物体，但对于计算机来说，以类似方式识别图像是一个需要学习的任务。计算机将数字图像视为0和1的矩阵[1, 2]。图像中最小的组成部分是像素。数字图像是作为像素的集合创建的。每个像素中的通道数各不相同。当图片是彩色的时，它有三个通道：红色、绿色和蓝色，而单色图像则只有一个通道[3]。

数字图像由像素组成；这些像素在二维中表示为f(hr, vr)，即该位置(hr, vr)处像素的振幅或强度[4]。如果矩阵定义了图像，那么hr代表行，vr代表列，如图1.1所示，而f(hr, vr)是该像素的位置，给出一个称为强度的值。函数f(hr, vr)取决于照明a(hr, vr)和反射率b(hr, vr)。

### 1.2 图像分析与处理

本章定义了图像，以及如何使用Python编程语言处理这些图像。有许多Python库[5]可用于图像处理。本章使用了其中一些，例如OpenCV、matplotlib和NumPy。

在深入探讨图像的分析和处理之前，理解什么是图像处理以及它如何融入更宏大的体系至关重要。图像处理最常见的名称是“数字图像处理”，而其最常应用的领域是“计算机视觉”。计算机视觉（CV）和图像处理方法都需要输入图像；相比之下，计算机视觉的输出可以是图像的某些特征或信息，而图像处理的输出也是一幅图像。

图像分析涉及将图像分解为其各个组成部分，以从中获取可用信息。可以纳入图像分析的任务包括识别形状、识别边缘、去除噪声、计数对象、计算纹理分析的统计数据以及确定图像质量。

“图像分析”这一术语范围广泛，包含多种方法，其中大多数属于以下类别之一：图像增强、图像分割、区域分析和噪声去除。

图像处理是对图像应用的过程，以获得期望的输出。需要修改或改变图像以获得期望的输出。一些图像处理操作包括图像裁剪、图像缩放、图像滤波等。要增加或减少图像的大小，会使用图像缩放功能。图像裁剪用于从图像中选择任何所需的区域。

图像处理主要涉及以下步骤（图1.2）：

1.  **输入获取/存储：** 必须使用相机拍摄图像并将其保存在设备（硬盘）上。图像应保存为具有.jpeg、.png等文件格式的文件。
2.  **加载到内存并保存到磁盘：** 必须使用数据结构从磁盘读取图像并将其保存在内存中。这里使用numpy ndarray数据结构来组织图像数据。
3.  **处理、增强和恢复：** 有许多预处理算法应用于图像。例如，使用图像滤波来增强质量。对图像应用一些变换以进行采样和处理。有时图像需要因噪声退化而进行恢复。
4.  **分割：** 这是一个用于从图像中提取一些有趣或有用区域（称为对象）的过程。
5.  **信息提取与表示：** 图像以某些替代形式表示，例如，从图像中计算一些手工特征用于图像处理。通过深度学习，一些特征（权重和偏置）在神经网络的隐藏层中自动计算。
6.  **图像理解与解释：** 可以借助一些过程更好地理解图像，例如图像分类（例如，图像是猫还是狗）和对象识别（例如，在每张图像中找到汽车对象的位置）。

#### 1.2.1 应用

- **图像校正、锐化和分辨率校正：** 现代技术使得增强老照片的质量成为可能。这些技术包括锐化、缩放、边缘检测和高动态范围编辑。所有这些操作都有助于增强图像。
- **编辑应用和社交媒体上的滤镜：** 如今，许多编辑和社交媒体应用都提供滤镜。通过使用这些滤镜，图像在视觉上更具吸引力。滤镜通常是一组操作的集合，这些操作改变图像的颜色和其他元素，使其具有独特的外观。滤镜是图像处理的一个有趣应用。
- **医疗技术：** 图像处理在医疗行业用于各种任务，包括PET扫描、X射线成像、医学CT扫描、紫外线成像、癌细胞图像处理等等。将图像处理引入医疗技术领域极大地改进了诊断程序。我们可以使用某个来源[10]的插图，并观察处理后的图像，它要好得多，可用于更好的诊断。
- **计算机/机器视觉：** 计算机视觉是图像处理最迷人和最实用的应用之一。让计算机看见、识别对象并处理整个环境是通过计算机视觉完成的。计算机视觉对于自动驾驶汽车、无人机和其他设备至关重要。障碍物检测、路径识别和环境理解都因使用CV而变得更加容易。

### 1.3 Python——特性、应用

#### 1.3.1 Python

Python是当今最适应性强、最动态的编程语言之一。它是一种健壮、流行的、面向对象的解释型高级编程语言。这使得开发简单和复杂的过程成为可能。此外，它支持多种编程语言，包括Java++和JSON。许多企业将其用作后端编程语言。

##### 1.3.1.1 Python特性

Python提供了几个实用的特性，使其有别于其他编程语言并广受欢迎。它提供动态内存分配，允许过程式编程，并且是面向对象的。下面讨论一些基本特性。

1.  **易于学习和使用**
    Python是一种对初学者友好的语言。与其他编程语言相比，它易于使用和学习。此外，即使对于初学者来说，在Python中编码高级算法（包括高级AI、机器学习和数据可视化）也很容易。
2.  **跨平台语言**
    Python可以安装在任何系统上，例如Windows、Linux、UNIX和Macintosh等。因此，可以得出结论，Python是一种可移植的语言。而且使用Python非常容易上手。
3.  **免费和开源**
    Python是免费且非常易于获取的。可以从其官方网站[www.python.org](http://www.python.org)下载。
4.  **大型标准库**
    它拥有许多标准库，这是Python发展如此迅速的主要原因之一。有许多现成的库（例如，Opencv、Scikit-image、Matplotlib等）可用于机器学习和网络开发等各个领域。

#### 1.3.2 Python应用

- 桌面GUI
- 音频和视频应用
- 图像预处理
- 网络开发
- 游戏开发
- 数据科学和数据可视化
- CAD应用
- 机器学习和人工智能
- 商业应用

#### 1.3.3 Python库

1.  OpenCV
2.  Numpy
3.  Matplotlib
4.  Scikit-Image
5.  Scipy
6.  Pillow/PIL
7.  SimpleITK
8.  Mahotas

# 使用Python进行图像处理

Python中的Matplotlib模块可用于创建2D图形和绘图。Python包NumPy用于以数组形式存储图像，NumPy ndarray数据结构用于组织图像数据。业界领先的机器学习（ML）库是开源的，名为Scikit-learn。它用于创建用于图像处理的机器学习模型。NumPy和数据科学的许多函数已被改进并添加到SciPy中。OpenCV、Mahotas和Scikit-image库用于不同的图像处理算法（图1.3）。

这些是一些命令[7]，用于使用pip（标准包管理器）安装Python库。PIP是一个工具，用于安装Python包和依赖项。

```
>> pip install opencv-python.
>> pip install numpy.
>> pip install scipy.
>> pip install scikit-image.
>> pip install matplotlib.
>> pip install pillow.
>> pip install simpleITK
```

### 1.4 OpenCV包

OpenCV是一个具有实时计算机视觉功能的开源库包。涉及机器学习和图像处理的应用程序使用它。Python是它支持的众多编程语言之一。由于其BSD许可证（伯克利源代码分发），它对学术和商业用途都是免费的。

有许多平台可以进行Python编程[7]，例如Jupyter Notebook、Python Shell、PyCharm和Visual Studio Code。Jupyter Notebook是一个广泛使用的交互式计算平台。关于安装Anaconda Navigator—Jupyter Notebook，请参考：
https://docs.anaconda.com/free/anaconda/install/windows/
https://docs.jupyter.org/en/latest/install/notebook-classic.html

#### 1.4.1 OpenCV安装

```
pip install opencv-python
```

在Anaconda Navigator—Jupyter Notebook中运行此命令。

#### 1.4.2 从包中导入模块

Python包包含许多模块，而Python模块可能包含多个类、函数、变量等。简单来说，Python包就是一个包含不同模块作为文件的文件夹。在Python中，包是一组包含预编写程序的模块。这些包使我们能够完全或部分地导入模块。导入模块的工作方式如下：

```
> import cv2
> from PIL import Image
> import numpy as np
> from matplotlib import pyplot as plt
> from matplotlib import image as mpimg
> from skimage import io
> from warnings import filterwarnings
> import tensorflow as tf
> from tensorflow import io
> from tensorflow import image
```

#### 1.4.3 使用不同库读取和显示图像

数字图像可以分为彩色图像、灰度图像、二值图像和多光谱图像等不同类别。彩色图像包含每个像素的颜色信息。灰度图像只有灰色阴影，而二值图像只有黑色和白色两种颜色。从各种电磁波长捕获图像数据的照片被称为多光谱图像。考虑图1.4中的图像，这是一张花的图像。该图像从本地目录读取。

- 使用OpenCV库

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_41_0.png)

**图1.4.** 使用cv2的花图像。

```
# cv2.imread(image_path_with_file_extension, flag)

# cv2.imshow(image title, image path variable)

# 导入库
import cv2
import numpy as np
##### 读取图像
image = cv2.imread("3n.jpg", -1)
# 显示图像
cv2.imshow('flower', image)
# 等待按键
cv2.waitKey(0)
# 关闭所有窗口
cv2.destroyAllWindows()
```

注意：由于图像在此情况下已存在于工作目录中，因此只需要图像名称和扩展类型。但是，如果图像缺失，则应定义来自本地计算机驱动器甚至互联网的绝对路径。

```
image = cv2.imread('C:\Users\spl014\Pictures\3n.jpg', -1)
```

生成一个GUI窗口来显示图像以供屏幕使用。GUI窗口屏幕的标题（以字符串格式提供）必须是第一个参数。cv2.imshow()方法允许我们在弹出窗口中显示图片。但是，如果尝试关闭窗口，用户可能会感觉被窗口困住。因此，采用了一个简单的‘waitKey’方法来解决这个问题。在新单元格中运行代码：

```
# 显示图像
cv2.imshow('flower', img)
# 等待按键
cv2.waitKey(0)
# 关闭所有窗口
cv2.destroyAllWindows()
```

在这种情况下，窗口将保持打开状态，直到我们使用‘waitKey’中的参数‘0’将其关闭。时间也可以指定为毫秒（而不是0秒），表示应该打开多长时间。要从屏幕或内存中关闭或移除GUI窗口，请使用cv2.destroyAllWindows()方法。

- 使用Matplotlib库

此模块的主要目的是数据可视化。但是，使用绘图技术，可以图形化地检查图像，每个像素位于2D x-y轴上。

```
# 使用matplotlib库导入图像
from matplotlib import image as mpimg
##### 读取图像
ima = mpimg.imread("3n.jpg")
# 从matplotlib库导入绘图函数
from matplotlib import pyplot as plt
plt.title("flower")
plt.xlabel("X_axis")
plt.ylabel("Y_axis")
# 使用matplotlib库显示图像
plt.imshow(ima)
plt.show()
```

上述代码的输出可以在图1.5中观察到。
如果使用cv2读取图像并需要使用Matplotlib显示（图1.6），则输出为：

```
plt.imshow(ima)
```

输出：（图1.6）

- 使用Pillow库

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_43_0.png)

**图1.5.** 使用Matplotlib的花图像。

![](img/46264a05a534b6eda30404030d74db15_43_1.png)

**图1.6.** 使用Matplotlib显示图像。

```
# 使用PIL库导入图像
from PIL import Image
# 打开图像
img = Image.open("flowerr.jpg")
img.show()
```

图像使用操作系统的内置照片程序显示。此库通常提供易于使用的图像处理方法。
输出：（图**1.7**）

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_44_0.png)

图1.7. 使用pillow的花图像。

#### 1.4.4 图像属性

**形状：** 图像总是有形状的。可以将其视为图像边界的长度，包括其高度和宽度。以下代码显示了一张花图像的形状，为512×512，具有3个通道。

```
# 导入所有必要的库
import cv2
import numpy as np
##### 读取图像
im = cv2.imread('3n.jpg', -1)
# 显示图像的形状
print(im.shape)
```

输出：(512, 512, 3)

上述代码是打印图像形状的最简单方法，但是，为了更好地理解，也可以通过其标识来提取图像形状。在下一个代码中，考虑了三个参数；高度、宽度和通道，分别用于显示图像的高度、图像的宽度和图像中的通道数。

```
height, width, channel = im.shape
print("Dimensions of the image is:", height, "pixels_Width:", width,
"Number of Channels:", channel)
```

输出：Dimensions of the image is: 512 pixels_Width: 512 Number of Channels : 3

对于彩色图像，它总是返回三个值，包括图像的高度、宽度和通道数。如果处理灰度图像，则将返回图像的高度和宽度，其形状为2，但如果在代码中只定义了高度和宽度变量而没有定义通道，那么在这种情况下会出现值错误，提示“没有足够的值可以解包”，这意味着函数的预期变量是三个，但只定义了两个变量。

**类型：** 图像的类型也可以使用‘type’方法找到。此方法可用于了解图像数据的表示方式。

```
# 导入所有必要的库
import cv2
import numpy as np
##### 读取图像
im = cv2.imread('3n.jpg', -1)
# 显示图像的形状和类别
print(im.shape)

print(type(im))

输出 (512, 512, 3)
<class 'numpy.ndarray'>
```

**图像像素值：** 小样本组合形成图像。这些样本被称为像素。如果将图像放大到尽可能大以便更好地理解。可以看到图像被分解成许多方块。当这些方块全部组合在一起时，它们就构成了图像。
矩阵是表示图像的最直接方式之一。更好的是，矩阵用于生成和保存图像。

```
# 导入所有必要的库
import cv2
import numpy as np
##### 读取图像
image = cv2.imread("3n.jpg", -1)
# 以矩阵形式显示图像
print(image)

输出：
[[105 101 106 ...  57  56  55]
 [109 105 110 ...  56  55  54]
 [115 112 121 ...  55  55  53]
 ...
 [127 122 116 ...  95  97 100]
 [131 123 115 ...  99 100 103]
 [131 122 112 ... 102 103 105]]
```

## 1.4.5 图像分辨率：

图像中的像素数量可以称为其分辨率。当图像中有更多像素时，图像质量会提高。图像的形状表示图像中存在多少行和列。图像的分辨率决定了它有多少细节。更多的视觉细节意味着“更高的分辨率”。
通过将列数乘以行数，可以获得图像中的总像素数。一个尺寸为320乘以240像素的图像，

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_46_0.png)

**图 1.8.** 图像分辨率 512×512。

![](img/46264a05a534b6eda30404030d74db15_46_1.png)

**图 1.9.** 灰度模式下的图像。

例如，一张图像总共有76,800个像素。图1.8展示了分辨率为512×512的图像，图1.9展示了灰度模式下的图像。

```python
image = cv2.resize(img, (512, 512))
```

#### 1.4.6 以灰度模式打开

```python
import cv2
img = cv2.imread('C:\Users\spl014\Pictures\3n.jpg', cv2.IMREAD_GRAYSCALE)
```

图1.9展示了灰度模式下的图像。

#### 1.4.7 保存图像

在图像处理应用中处理图像时，经常需要保存最终结果图像或保留图像变换的中间结果。使用OpenCV Python时，图像存储在NumPy ndarray中。使用OpenCV Python库的`cv2.imwrite()`函数将图像存储到本地文件系统。

将图像写入指定文件位置的语法如下：

```python
cv2.imwrite('/path/to/destination/image.png', image)

# 导入所有必要的库
import cv2
import numpy as np

# 读取并显示图像
image = cv2.imread("3n.jpg", -1)
cv2.imshow('flower_Image', image)

# 等待按键
cv2.waitKey(0)

# 写入图像
cv2.imwrite("saved_flower_Image.jpg", image)
```

**注意：运行上述代码后，请关闭图像窗口，然后屏幕上才会显示真正的响应。**

`cv2.imwrite()`返回true表明文件已成功写入指定路径。如果未指定路径，则图像将保存到当前文件目录。读取`imwrite()`的返回值至关重要，因为偶尔可能有多种因素导致磁盘写入操作失败，从而使图像未保存到磁盘。

输出：saved_flower_Image.jpg

### 1.5 一些Python代码和解释

#### 1.5.1 图像锐化

了解内核用于各种图像处理任务[6]，例如图像模糊、图像锐化、浮雕、边缘检测等，对领域的新研究者是有益的。有一些常见的内核类型，如下所示：

- 卷积矩阵。
- 掩码。
- 矩阵/数组。

为了执行模糊、锐化、浮雕、边缘检测等操作，必须将内核应用于图像像素。

要执行模糊、锐化、浮雕、边缘检测等操作，需要将内核函数与测试图像进行卷积。卷积（模糊、锐化等）有一个通用公式，如公式(1.1)所示。

$$g(x, y) = \omega * f(x, y) = \sum_{dx=-a}^{a} \sum_{dy=-b}^{b} w(dx, dy) f(x + dx, y + dy) \quad (1.1)$$

其中$f(x, y)$是原始图像，$g(x, y)$是滤波后的图像，$\omega$是滤波内核。滤波内核的每个分量的值范围为$-a \leqslant dx \leqslant a$和$-b \leqslant dy \leqslant b$。

**内核如下所示：**（图1.10）

Python需要一个`filter2D()`函数来锐化图像。在此函数中，需要传递三个重要参数，如下所示：

- src：这是将被锐化的图像，即源图像。

| 操作 | 内核 $\omega$ | 结果 $g(x,y)$ |
| :--- | :--- | :--- |
| 图像恒等 | $\begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ | ![image](image_1) |
| 图像边缘检测 | $\begin{bmatrix} 1 & 0 & -1 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix}$ | ![image](image_2) |
| | $\begin{bmatrix} 0 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 0 \end{bmatrix}$ | ![image](image_3) |
| | $\begin{bmatrix} -1 & -1 & -1 \\ -1 & 8 & -1 \\ -1 & -1 & -1 \end{bmatrix}$ | ![image](image_4) |
| 图像锐化 | $\begin{bmatrix} 0 & -1 & 0 \\ -1 & 5 & -1 \\ 0 & -1 & 0 \end{bmatrix}$ | ![image](image_5) |

**图 1.10.** 图像锐化内核。

- *ddepth*：这个整数表示输出图像的预期深度。此数字将设置为-1。这样，编译器就知道输出图像将与输入图像具有相同的深度。
- *kernel*：这是将用于处理图像的内核。要锐化图像，需要以下内核。

$$Sharpen\_kernel = \begin{bmatrix} 0 & -1 & 0 \\ -1 & 5 & -1 \\ 0 & -1 & 0 \end{bmatrix}$$

##### 图像锐化Python代码

```python
# 导入所有必要的库

import cv2
import numpy as np
from matplotlib import pyplot as plt

# 绘制图形
fig = plt.figure(figsize=(15, 8))
# 设置绘图变量的值
row = 2
column = 2
# 将图像加载到系统内存
imagee = cv2.imread("3n.jpg", -1)
# 图像显示窗口
cv2.imshow('flower', image)
# 等待按键
cv2.waitKey(0)
# 关闭所有窗口
cv2.destroyAllWindows()
# 使用不同的内核锐化图像
sharphen_kernel1 = np.array([[0, -1, 0],
                            [-1, 5, -1],
                            [0, -1, 0]])
edgedetection_kernel1 = np.array([[0, -1, 0],
                                   [-1, 4, -1],
                                   [0, -1, 0]])
edgedetection_kernel2 = np.array([[-1, -1, -1],
                                  [-1, 8, -1],
                                  [-1, -1, -1]])
identity_kernel1 = np.array([[0, 0, 0],
                            [0, 1, 0],
                            [0, 0, 0]])
sharphen_image1 = cv2.filter2D(src=imagee, ddepth=-1, kernel=sharphen_kernel1)
edgedetected_image1 = cv2.filter2D(src=imagee, ddepth=-1,
                                   kernel=edgedetection_kernel1)
edgedetected_image2 = cv2.filter2D(src=imagee, ddepth=-1,
                                   kernel=edgedetection_kernel2)
identity_image1 = cv2.filter2D(src=imagee, ddepth=-1, kernel=identity_kernel1)

# 在第1个位置添加子图
fig.add_subplot(row, column, 1)

# 显示锐化图像
plt.imshow(sharphen_image1)

plt.title("sharphen_image")

# 用于第2个位置的子图
fig.add_subplot(row, column, 2)

# 显示边缘检测1图像
plt.imshow(edgedetected_image1)

plt.title("edgedetected_image1")

# 用于第3个位置的子图
fig.add_subplot(row, column, 3)

# 显示边缘检测2图像
plt.imshow(edgedetected_image2)

plt.title("edgedetected_image2")

# 用于第4个位置的子图
fig.add_subplot(row, column, 4)

# 显示恒等图像
plt.imshow(identity_image1)

plt.title("identity_image")
```

上述代码的输出可以在图1.11中看到。

#### 1.5.2 图像缩放

缩放图像是调整图像大小的过程。对于许多机器学习和图像处理应用，缩放是有帮助的[8]。它有助于减少图像中的像素数量，这有几个优点，例如，它可以减少训练神经网络的时间，因为图像的像素密度会增加输入节点的数量，从而增加模型的复杂性。此外，它便于图像缩放。图像需要放大或缩小以达到合适的大小。为了缩放图像，OpenCV为我们提供了多种插值技术。

**用于缩放的插值技术：**

- cv2.INTER_AREA：当需要缩小图像时，使用此方法。
- cv2.INTER_CUBIC：虽然较慢，但更有效。
- cv2.INTER_LINEAR：当需要放大时，主要使用此方法。在OpenCV中，默认使用此插值方法。

**语法：** cv2.resize(source, dsize, dest, fx, fy, interpolation)

**图像缩放参数：**

- source：这是输入图像数组，可以是8位、浮点型或单通道。
- dsize：这是输出数组的大小。
- dest：这定义了输出数组。
- fx：这定义了水平轴的比例因子。
- fy：这定义了垂直轴的比例因子。
- interpolation：这可以是上述任何一种插值方法。

##### 图像缩放的Python代码

```python
# 导入所有必要的库

import cv2
import numpy as np
import matplotlib.pyplot as plt
# 读取并显示图像

ima = cv2.imread("3n.jpg", -1)

cv2.imshow('flower', ima)

# 等待直到按下任意键
cv2.waitKey(0)
# 关闭所有窗口
cv2.destroyAllWindows()
# 图像缩放操作
half_image = cv2.resize(ima, (256, 256), fx=0.5, fy=0.5)
bigger_image = cv2.resize(ima, (1000, 2000))

stretch_image = cv2.resize(ima, (790, 520),
                           interpolation=cv2.INTER_LINEAR)
# 为缩放后的图像命名
Image_Titles = ["OriginalImage", "HalfImage", "BiggerImage",
                "stretchedImage"]
Resized_images = [ima, half_image, bigger_image, stretch_image]
Imagecount = 4
# 在单个窗口中显示所有缩放后的图像
for i in range(Imagecount):
    plt.subplot(2, 2, i + 1)
    plt.title(Image_Titles[i])
    plt.imshow(Resized_images[i])

plt.show()
```

上述代码的输出可以在图1.12中看到。

#### 1.5.3 图像模糊

模糊图像意味着降低其清晰度或细节清晰度。使用不同的低通滤波器核来实现这一点[8]。

**模糊的优点：**

-   它有助于减少噪声。由于噪声被认为是高频信号，我们可以通过使用低通滤波器核来降低噪声。
-   它有助于使图像聚焦。
-   强度较低的边缘被消除。
-   它有助于在必要时隐藏细节。例如，当警方故意遮盖受害者的面部时，模糊处理至关重要。

![](img/46264a05a534b6eda30404030d74db15_53_0.png)

![](img/46264a05a534b6eda30404030d74db15_53_1.png)

![](img/46264a05a534b6eda30404030d74db15_53_2.png)

![](img/46264a05a534b6eda30404030d74db15_53_3.png)

图1.12. 图像缩放。

## 用于模糊图像的滤波器类型：

-   高斯模糊：使用高斯函数对图像进行模糊处理，从而产生高斯模糊。这是图形软件中常用的工具，通常用于减少视觉细节和噪声。在实施我们的深度学习或机器学习模型之前，它也被用作预处理阶段。
-   高斯核（3×3）示例 1/16 \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 1 \end{bmatrix}
-   中值模糊：中值滤波器是一种流行的方法，用于从图像或信号中去除噪声，它使用非线性数字滤波。在数字图像处理中，中值滤波非常常见，因为它在降低噪声的同时有时能保留边缘。这是消除椒盐噪声的最佳算法之一。
-   双边模糊：双边滤波器是一种非线性、降噪、保边的图像平滑滤波器。它用相邻像素强度值的加权平均值代替每个像素的强度值。这个权重可能基于高斯分布。因此，锐利的边缘得以保留，而强大的边缘被丢弃。

##### 图像模糊的Python代码

```python
# 导入所有必要的库
import cv2
import numpy as np
# 读取并显示图像
image = cv2.imread("3n.jpg", -1)
cv2.imshow('Original_Image', image)

# 等待直到按下任意键
cv2.waitKey(0)

# 使用高斯模糊滤波器
Gaussian = cv2.GaussianBlur(image, (7, 7), 0)
# 显示高斯模糊后的图像
cv2.imshow('Gaussian_Blurring_Image', Gaussian)
# 等待直到按下任意键
cv2.waitKey(0)

# 使用中值模糊滤波器
median = cv2.medianBlur(image, 5)
# 显示中值模糊后的图像
cv2.imshow('Median_Blurring_Image', median)

# 等待直到按下任意键
cv2.waitKey(0)

# 使用双边模糊滤波器
bilateral = cv2.bilateralFilter(image, 9, 75, 75)
# 显示双边模糊后的图像
cv2.imshow('Bilateral_Blurring_Image', bilateral)
# 等待直到按下任意键
cv2.waitKey(0)
# 关闭所有窗口
cv2.destroyAllWindows()
# 保存所有滤波后的图像
cv2.imwrite("OriginalImage.jpg", image)
cv2.imwrite("GaussianBlurringImage.jpg", Gaussian)
cv2.imwrite("MedianBlurringImage.jpg", median)
cv2.imwrite("BilateralBlurringImage.jpg", bilateral)
```

上述代码的输出可以在图1.13中看到。

![](img/46264a05a534b6eda30404030d74db15_55_0.png)

**图1.13.** 图像模糊 1. 原始图像 2. 高斯模糊 3. 中值模糊 4. 双边模糊。

#### 1.5.4 图像水印

数据安全可以通过多种技术实现，例如访问控制、哈希和密码学。其中一种使用的方法是水印。使用数字水印技术，可以将隐蔽的版权声明或其他验证消息嵌入到数字音频、视频或图像信号和文档中[9]。当前用于给图像添加水印的技术之一是LSB（最低有效位），因为它简单且精确。数字图像允许直接将信息插入到每个像素中，或者仔细计算图像中较繁忙的部分，将这些消息隐藏在不太显眼的位置（图1.14）。

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_56_0.png)

##### 图像水印的Python代码

```python
# 导入所有必要的库

from PIL import Image
import matplotlib.pyplot as plt
import numpy as np
%matplotlib inline

# 使用binarize函数根据阈值将图像转换为二进制形式
def binarize(image_to_transform, threshold):
    # 转换为灰度图
    output_image = image_to_transform.convert("L")
    for x in range(output_image.width):
        for y in range(output_image.height):
            if output_image.getpixel((x, y)) < threshold:
                output_image.putpixel((x, y), 0)
            else:
                output_image.putpixel((x, y), 255)
    return output_image
```

```python
# 转换为二进制形式（像素值低于128的将变为0[黑色]，高于128的将变为255[白色]）
Watermark_Img = binarize(Watermark_Img, 128)
plt.imshow(Watermark_Img, cmap='gray')
```

![](img/46264a05a534b6eda30404030d74db15_57_0.png)

```python
# 将封面图像展平并转换为numpy数组
Cover_array = np.array(list(Cover_img.getdata()))
# 将水印图像展平并转换为numpy数组
Water_array = np.array(list(Watermark_Img.getdata()))
```

```python
# 通过根据水印图像的像素强度添加0或1的值来给原始图像添加水印
for p in range(1000000):
    bin1 = bin(Cover_array[p])[2:-1]
    x = bin(Water_array[p])[2]
    bin1 += x
    Cover_array[p] = int(bin1, 2)

# 将添加水印后的数组转换为图像
Cover_array = Cover_array.reshape(1000, 1000)
enc_img = Image.fromarray(Cover_array.astype('uint8'), Cover_img.mode)
plt.imshow(enc_img, cmap='gray')
```

![](img/46264a05a534b6eda30404030d74db15_58_0.png)

```python
# 从添加水印的图像中提取水印
Ext_array = np.array(list(enc_img.getdata()))
for p in range(1000000):
    if bin(Ext_array[p])[-1] == '1':
        Ext_array[p] = 255
    else:
        Ext_array[p] = 0

# 显示提取的水印
Ext_array = Ext_array.reshape(1000, 1000)
enc_img1 = Image.fromarray(Ext_array.astype('uint8'), Watermark_Img.mode)
plt.imshow(enc_img1, cmap='gray')
```

![](img/46264a05a534b6eda30404030d74db15_58_1.png)

### 1.6 结论

本章介绍了图像的基本概念，以及图像分析和处理的不同方面。随后，介绍了最广泛使用的Python图像处理包OpenCV，以及其他不同的Python库。利用这些库，我们可以通过图像大小、形状和类别等属性来分析图像，并执行一些基本操作，如读取、显示、写入和保存图像。最后，讨论了一些图像处理操作，如图像缩放、图像模糊、图像锐化和图像水印，并提供了相应的Python代码。请记住，本章仅涉及图像处理（分析和处理）的皮毛，这个领域还有更多内容需要学习，远非一章所能涵盖。

## 参考文献

- [1] Awcock G J and Thomas R 1995 *Applied Image Processing* (Basingstoke: Macmillan) pp 111–8
- [2] Petrou M M and Petrou C 2010 *Image Processing: The Fundamentals* (New York: Wiley)
- [3] Koschan A and Abidi M 2008 *Digital Color Image Processing* (New York: Wiley)
- [4] Russ J C 2006 *The Image Processing Handbook* (Boca Raton, FL: CRC Press)
- [5] https://packaging.python.org/tutorials/installing-packages/
- [6] Russo F 2002 *An image enhancement technique combining sharpening and noise reduction* IEEE Trans. Instrum. Meas. **51** 824–8
- [7] Jungo A and Scheidegger O 2021 *A Python package for data handling and evaluation in deep learning-based medical image analysis* Comput. Methods Prog. Biomed. **198** 105796
- [8] Kinser J M 2014 *Image Operators: Image Processing in Python* (Boca Raton, FL: CRC Press)
- [9] Dey S 2018 *Hands-On Image Processing with Python: Expert Techniques for Advanced Image Analysis and Effective* (Birmingham: Packt Publishing)
- [10] López A F J 2016 *Teaching image processing in engineering using Python* IEEE Rev. Iberoam. Tecnol. Aprendiz. **11** 129–36

# 使用Python进行图像处理

一种实用方法

Irshad Ahmad Ansari 和 Varun Bajaj

# 第2章

## 使用Python语言进行数字图像处理

Devanand Bhonsle, Ravi Mishra, Swati Hadke, Anupama Mohabansi, Prajakta Upadhye 和 Sheetal Mungale

本章对图像处理进行了方法论研究，该研究可用于各种应用。输出图像的质量必须始终是输入图像的增强版本。图像质量会因多种原因而下降，其中噪声信号的引入起着重要作用。在图像采集过程中，可能会引入一些不需要的信号，这些信号会降低图像质量。因此，需要去除这些噪声信号。然而，完全消除噪声信号的干扰是具有挑战性的。尽管如此，可以将其影响降低到各种应用可接受的程度。为了去除这些噪声信号，需要研究不同噪声信号的特性，这有助于研究人员为特定噪声信号选择合适的滤波器。然而，应用滤波技术可能会导致重要信息的抑制，如边缘、脊线、轮廓和其他可能对图像处理各种应用有帮助的细微细节。因此，目标是在不牺牲图像细微细节的情况下减少噪声信号。图像去噪是一项预处理任务。现在，该图像已准备好进行其他操作，如图像分割、边缘检测、物体识别、图像锐化、分类、特征检测与匹配、图像分析与处理等。要执行所有上述操作，MATLAB是用于图像处理的流行工具箱。然而，也可以使用其他软件完成，并且可以使用各种编程语言编写代码。Python是可用于图像处理的语言之一。

### 2.1 引言

图像处理是一个被广泛探索的研究领域，因为它在各个领域都有应用。一些最常见的应用领域包括遥感、天文学、军事、国防、核医学、工业、监控、执法、医学、天气预报等等[1, 2]。对于所有这些应用，都需要包含重要信息的图像。这些信息可能体现在精细结构、边缘、脊线、轮廓、颜色和其他细节方面[3]。有时很难从图像中检索所有信息，因此需要以某种方式处理图像，以便在保留图像细节的同时，抑制或移除其中的不需要信号。为此，需要通过应用各种滤波器和算子进行一些处理。这种处理被称为“图像处理”。在深入探讨图像处理的概念之前，有必要理解图像的定义[4]。在我们的日常生活中，我们都使用相机拍照。早期的相机是模拟的，但如今使用的是数码相机。任何模拟信号都可以通过采样和量化技术转换为数字信号。数字图像将图像表示为一组数字，这些数字在数字计算机中进行处理和存储。数字图像被分成称为图像元素或像素的小单元。像素是任何数字图像的最小部分，它们以矩阵形式排列。每个像素有两个坐标，$x$ 和 $y$，并表示为 $f(x, y)$，其中 f 是灰度图像中从0到255的整数值。0代表黑色，而255代表白色像素。在0到255之间存在具有不同强度的灰色像素[4]。

图像处理是一种方法，通过这种方法对图像进行处理，使其质量根据应用需求得到提高。例如，在医学成像系统中，如超声图像[3]、计算机断层扫描图像[2]、磁共振图像；由于各种现象[4]，在医学图像采集过程中会引入噪声。超声图像可能受到斑点噪声的影响，这是乘性噪声的一个例子[1, 2]。它以不同的量与随机像素相乘。斑点是超声图像的固有特性，是由成像系统使用的超声信号衍射引入的。计算机断层扫描图像可能受到高斯噪声的干扰，高斯噪声属于加性噪声。它与像素值相加并破坏图像。MRI图像受到莱斯噪声的影响，其特性与斑点噪声和高斯噪声完全不同[1–3]。根据前面的讨论，很明显噪声信号会影响图像，导致图像质量下降和有价值信息的抑制。噪声信号的抑制是最重要的预处理任务之一，称为图像去噪。去噪是通过根据噪声信号的特性对图像应用各种算子来完成的。这种技术称为滤波，使用滤波器完成[5]。然而，图像去噪不仅仅是处理；还有其他不同的技术可用于提取重要信息。图像处理通常分为三个层次：低级、中级和高级图像处理[4]。

**低级图像处理：** 在这个层次，输入和输出都是图像。以下过程属于此类别：

- 图像去噪
- 边缘检测
- 对比度增强
- 图像锐化

**中级图像处理：** 在这个层次，输入是图像，但输出是图像属性。例如：

- 图像分割
- 物体识别
- 图像描述

**高级图像处理：** 这个层次涉及从一组已识别的物体中获取意义。它与计算机视觉相关。

根据前面的讨论，图像处理是一个非常广泛的领域，它在各种应用领域中被广泛使用[6]。因此，不可能在一章中解释所有主题。本章讨论了使用Python语言的图像处理操作。图像处理和计算机视觉依赖于一组算法，而skimage的主要包只提供了有限数量的实用程序。要获得更多功能，必须导入以下子包之一（Data、Color、Exposure、Filters等）。[https://scikit-image.org/docs/dev/api/skimage.html](https://scikit-image.org/docs/dev/api/skimage.html) 是用于从中导入图像和数据的库。

### 2.2 Python及其用于图像处理的库

Python由Guido Van Rossum创建，是一种高级、通用的编程语言。它可用于为小型和大型项目编写程序代码。它易于初学者理解[7]。它支持面向对象和函数式编程类型。Python软件基金会是一个全球社区，负责管理和指导Python的开发资源。Python具有以下特点：

- 它是一种通用编程语言。
- 它属于高级编程类别。
- 它拥有全面的标准库。
- 在这个程序中，可以为小型和大型项目编写代码。
- 它支持面向对象编程。
- 它也支持函数式编程。

Python中有许多库；其中一些库可用于处理图像数据并对其进行分析。OpenCV就是其中之一。

#### 2.2.1 OpenCV

OpenCV，即Open Source Computer Vision Library的缩写，是一个免费访问的软件库，主要专注于计算机视觉和机器学习任务。其主要目标是提供一个为计算机视觉应用量身定制的综合框架，并促进机器感知无缝集成到商业产品中。OpenCV在BSD许可证下分发，允许企业

#### 2.2.1 OpenCV

OpenCV 是一个开源的计算机视觉和机器学习软件库。它对学术和商业用途均免费。它提供 C++、Python、Java 和 MATLAB 接口，并支持 Windows、Linux、Android 和 Mac OS。OpenCV 的设计注重计算效率，并高度关注实时应用。该库使用优化的 C/C++ 编写，能够利用多核处理能力。凭借这一优势，OpenCV 如今成为构建实时计算机视觉应用的高实用性选择。

OpenCV 是一个跨平台库，允许开发者根据具体需求方便地使用和修改其源代码。该库提供了超过 2500 种优化算法。这些算法涵盖了经典和前沿技术，使该库成为计算机视觉和机器学习任务的全面资源。这些算法赋予用户广泛的能力，包括但不限于人脸检测、识别、物体识别、视频中的人体动作分类、相机运动跟踪、物体跟踪、3D 物体模型提取、从立体相机生成 3D 点云、通过图像拼接创建高分辨率全景图像、数据库图像搜索、闪光摄影中的红眼消除、眼动跟踪、场景识别、为增强现实应用放置标记等等。OpenCV 拥有一个庞大且活跃的用户社区，超过 47,000 名成员，估计下载量超过 1800 万次。它被公司、研究小组和政府组织广泛采用。OpenCV 网站链接：https://opencv.org/about/。该库提供了超出预期的广泛功能。它提供了众多能力，包括图像显示和应用各种滤波器后的恢复。其功能和多功能性确实非常出色。

#### 2.2.2 NumPy

NumPy 在 Python 科学计算生态系统中占据着基础包的关键地位。它涵盖了广泛的功能，包括强大的 N 维数组结构、高级广播功能以及用于整合 C/C++ 和 Fortran 代码的无缝集成工具。此外，NumPy 还为线性代数、傅里叶变换操作和随机数生成等任务提供了基本能力。尽管其主要关注点是科学应用，但 NumPy 可以高效地处理各种用途的多维数据。它支持定义任意数据类型，从而能够与各种数据库无缝集成并促进高效的数据处理。其网址是 https://www.numpy.org/。我们利用这个库将滤波器应用于图像，将图像视为矩阵。如前所述，图像可以表示为一个多维矩阵。Python 将不同的函数列为能够存储各种类型元素的数组 [8]。在 Python 中，一个对象可以被视为对内存位置的引用，该位置包含对象的所有属性，包括其数据和值。虽然这些额外信息使得 Python 的动态类型成为可能，但它也带来了成本，尤其是在处理像数组这样的大型对象集合时。Python 列表的结构涉及一个指针数组，其中每个指针指向一个存储元素信息的特定位置 [9]。Python 列表在内存和计算开销方面存在一些限制。当列表中存储的元素共享相同类型时，存储的信息存在显著冗余。为了克服这一点，使用了 NumPy 数组。NumPy 数组专门存储同质元素，即相同数据类型的元素。这一特性使得对象在存储和操作方面比 Python 列表更高效，尤其是在处理大量元素时。

NumPy 数组在数组包含大量元素（例如数千或数百万个）的场景中表现出色 [10]。它们提供了高效的存储和计算能力。此外，NumPy 数组允许逐元素操作，这是 Python 列表无法实现的。这一优势使其成为对大型数据集执行数学运算时的首选。尽管 NumPy 数组能解决复杂问题，但生成它们的过程却很简单。要创建一个简单的 ndarray，你可以使用 `np.array()` 函数。只需在调用该方法时将数组值作为列表传递：

```python
import numpy as np

# It generates one dimension array.
array1 = np.array([1, 4, 6, 8])
print("output")
print(array1)
```

运行此代码后，输出为

```
[1 4 6 8]
```

```python
# 1-D array with specified data type
array2 = np.array([1, 4, 6, 8], dtype=np.float32)
print("output")
print(array2)
```

运行此代码后，输出为

```
[1. 4. 6. 8.]
```

```python
# It generates the multi-dimensional array.
array3 = np.array([[1, 4, 6, 8], [1, 2, 7, 9]])
print("output")
print(array3)
```

运行此代码后，输出为

```
[[1 4 6 8]
 [1 2 7 9]]
```

### 2.3 使用不同库进行图像处理的各种操作

图像处理需要各种类型的操作，例如加载、读取、写入、显示、保存图像等。这些操作可以对灰度图像和彩色图像执行。其他一些重要操作包括裁剪、调整大小、平移和旋转。下面将逐一讨论所有上述操作。

#### 使用 skimage 加载图像

scikit-image 包的数据模块包含示例图像。假设我们要加载一张图像进行一些实验。这张图像可以从包中加载。执行上述任务的 Python 代码如下：

```python
# Load Image from skimage
from skimage.io import imread, imshow
from skimage import data

image = data.flowers()
imshow(image)
```

输出（图 2.1）是如下所示的图像：

![示例图像。](img/46264a05a534b6eda30404030d74db15_66_0.png)

**图 2.1.** 示例图像。

`imshow` 函数用于查看图像。

#### 使用 skimage 读取图像

如果你宁愿从设备上传图像，而不是使用包中已有的图像，可以利用 skimage 提供的 `imread` 函数。该函数使我们能够以两种格式读取图像：彩色和灰度。通过检查这两种格式，我们可以增强对它们差异的理解。为此，`imread` 函数包含一个名为 `as_gray` 的参数，可用于指定是否应将图像转换为灰度。让我们首先通过将 `as_gray` 参数设置为 true 来读取灰度格式的图像：

```python
# Load Image from Desktop
import skimage.io as io
import matplotlib.pyplot as plt

image_path = 'flowers.jpg'
gray_image = io.imread(image_path, as_gray=True)

plt.imshow(gray_image, cmap='gray')
plt.axis('off')  # Optional: Turn off axis labels
plt.show()
```

输出（图 2.2）是如下所示的图像：

![灰度图像。](img/46264a05a534b6eda30404030d74db15_67_0.png)

**图 2.2.** 灰度图像。

我们的下一步涉及以原始颜色格式加载图像。为此，我们必须将 `as_gray` 参数设置为 False。

```python
# Load Image from Desktop
from skimage.io import imread, imshow
import matplotlib.pyplot as plt

image_path = 'flowers.jpg'
color_image = imread(image_path, as_gray=False)

print(color_image.shape)
```

![彩色图像。](img/46264a05a534b6eda30404030d74db15_68_0.png)

**图 2.3.** 彩色图像。

```python
imshow(color_image)
plt.show()
```

上述代码的输出（图 2.3）如下所示。

#### 使用 Numpy 读取、写入和显示图像

机器依赖数值表示来感知和处理各种形式的数据，包括图像和文本。你可能想知道图像是如何转换为数值的。答案在于像素值，其中每个数字对应于特定位置像素的强度。在提供的灰度图像中，像素值表示每个对应位置的黑色强度。彩色图像每个像素包含多个值，对于 RGB 图像，这些值分别代表红、绿、蓝通道的强度。读取和写入图像的能力对于任何计算机视觉项目都至关重要，而 OpenCV 极大地简化了这一任务。现在，让我们深入探讨使用 OpenCV 将图像导入我们机器的过程。

```python
# import the libraries
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Reading the image
image = cv2.imread('flowers.png')
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Writing the image
cv2.imwrite('flowers.jpg', cv2.cvtColor(image, cv2.COLOR_RGB2BGR))
```

#### 2.3.1 使用 OpenCV 进行读取、显示和保存操作

在上述代码中，BGR 代表蓝色、绿色和红色。在此格式中，蓝色通道排在第一位，绿色通道排在第二位，红色通道排在第三位；而 RGB 代表红色、绿色和蓝色。在此格式中，红色排在第一位，绿色通道排在第二位，蓝色通道排在第三位。函数 `BGR2RGB` 和 `RGB2BGR` 用于在两种格式之间进行转换。

##### 使用 Numpy 更改颜色空间

颜色空间是一个标准化的系统，它以一种便于准确再现的方式来表示颜色。在图像的上下文中，灰度图像由单个像素值组成，而彩色图像则由每个像素的三个值组成，分别代表红色、绿色和蓝色通道的强度（RGB）。虽然 RGB 是许多计算机视觉应用的主要颜色空间，但某些用例（如视频压缩和设备无关的存储）依赖于替代的颜色空间，例如色调-饱和度-值（HSV）。OpenCV 默认以 BGR 格式读取图像。因此，在使用 OpenCV 时，需要将图像的颜色空间从 BGR 转换为 RGB [4]。让我们探索如何执行此转换：

```python
#import the required libraries

import numpy as np
import matplotlib.pyplot as plt
import cv2

# Read the image
image = cv2.imread('flowers.jpg')

# Convert image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Plot the grayscale image
plt.subplot(121)
plt.imshow(gray_image, cmap='gray')
plt.title('Grayscale Image')

# Convert image to HSV format
hsv_image = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)
```

![](img/46264a05a534b6eda30404030d74db15_70_0.png)

**图 2.4.** 同一图像在不同空间中的显示 (a) 灰度图像，(b) HSV 图像。

```python
# Plot the HSV image
plt.subplot(122)
plt.imshow(hsv_image)
plt.title('HSV Image')
plt.show()
```

上述代码的输出（图 2.4）如下所示。

##### 读取图像

要使用 OpenCV 库，我们首先需要在我们的 ‘miasi’ 环境中安装它。为此，请执行以下命令：‘pip install opencv-python’。安装完成后，我们就可以继续我们的任务了。在 OpenCV 中，可以通过多种方法读取图像。然而，我们将主要关注三种主要方法：

```python
import cv2

image = cv2.imread("flowers.jpg", cv2.imread_color)
```

此方法用于加载彩色图像。它会忽略图像中存在的任何透明度。如果未指定其他标志，这是默认标志。

```python
import cv2

image = cv2.imread("flowers.jpg", cv2.imread_grayscale)
```

此方法用于以灰度模式加载图像，将其转换为黑白图像。

```python
import cv2

image = cv2.imread("flowers.jpg", cv2.imread_unchaged)
```

此方法按原样加载图像，包括 alpha 通道（如果存在）。这些方法提供了在 OpenCV 中读取和解释图像的不同方法，以适应不同的需求和用例。

```python
import cv2

#reading images from directory file
img1= cv2.imread('flowers.jpg', -1)
print('img1 Shape :{}'.format(flowers.shape))
print("Height: {} pixels" .format(flowers.shape[0]))
print("width:{} pixels".format(flowers.shape[1]))
print("channels: {}".format(stones.shape[2]))
print("size", flowers.size)
print("Type: ", type(flowers))
```

```
Image1 Shape (350, 512, 3)
Height: 350 pixels
Width: 512 pixels
channels: 3
size: 537600
```

##### 使用 OpenCV 读取图像

OpenCV 中的 `imread()` 函数能够将图像转换为 NumPy 数组。

##### 使用 OpenCV 显示图像

要使用 OpenCV 在窗口中显示图像，可以使用 `cv2.imshow()` 函数。此函数接受两个参数：窗口名称（字符串）和图像本身。它会自动调整窗口大小以适应图像。
要在 OpenCV 中启用键盘绑定，可以使用 `cv2.waitKey()` 函数。此函数允许你指定渲染图像的持续时间（以毫秒为单位）。它会等待指定的时间或直到发生键盘事件。程序在此处暂停，等待按键继续。如果向 `cv2.waitKey()` 传递无参数或 0，它将无限期等待，直到检测到键盘事件。
要关闭你创建的窗口，可以使用 `cv2.destroyAllWindows()` 函数，它会一次销毁所有窗口，但如果你想关闭特定窗口，可以使用 `cv2.destroyWindow()` 函数。必须将窗口名称作为参数提供。

```python
cv2.imshow('Original image', flowers)
cv2.imshow('Grayscale image', stones)
cv2.waitKey()
cv2.destroyAllWindows()
```

##### 使用 OpenCV 保存图像

要使用 OpenCV 保存图像，可以利用 `cv2.imwrite()` 函数。此函数接受两个参数：你希望保存图像的目标文件名和图像数据本身。例如，你可以使用以下代码保存名为 `output.png` 的图像：`cv2.imwrite('output.png', img1)`。请确保根据你的要求使用适当的文件名和扩展名。此代码将以 PNG 格式将图像保存在当前工作目录中。

##### 使用 OpenCV 的颜色图像空间

颜色空间是计算机视觉和图像处理中的一个基本概念，因为它定义了组织和表示颜色的特定方法。颜色空间包含一个颜色模型和一个映射函数，它们协同工作以确定如何使用元组表示像素值。不同的颜色空间服务于不同的目的并提供独特的特性。一些常用的颜色空间包括 RGB、HSV、YUV 和 Lab。

RGB（红色、绿色、蓝色）是一种被广泛认可和流行的颜色空间。它通过组合红色、绿色和蓝色通道来表示颜色。在 RGB 颜色模型中，每个像素值表示为一个由三个数字组成的元组，通常范围从 0 到 255，表示每个颜色通道的强度。

HSV（色调、饱和度、值）是一种圆柱形颜色空间，它分离了颜色的基本特征：色调、饱和度和值。这种颜色空间与人类视觉系统对颜色的感知紧密契合。HSV 在图像处理和分析中提供了灵活性，允许直观地调整色调、饱和度和亮度。

值得注意的是，OpenCV 和 Matplotlib 在像素顺序上存在差异。OpenCV 遵循 BGR（蓝色、绿色、红色）顺序进行颜色表示，而 Matplotlib 通常遵循 RGB（红色、绿色、蓝色）顺序。

```python
px = img1[40, 75]
print(px)
(B, G, R) = img1[40, 75]
print('R = {}, G = {}, B = {}'.format(R,G,B))
```

上述代码的输出将是：

```
[165 170 175]
R = 165, G = 170, B = 175
```

##### 使用 OpenCV 更改颜色空间

在 OpenCV 中，颜色转换过程涉及使用 `cv2.cvtColor()` 函数。此函数接受输入图像和一个标志作为参数，以指定所需的转换类型。要将图像从 BGR 转换为灰度，可以使用标志 `cv2.COLOR_BGR2GRAY`。另一方面，要将图像从 BGR 转换为 RGB，可以使用标志 `cv2.color_bgr2rgb`。类似地，如果你想将图像从 BGR 转换为 HSV，可以使用标志 `cv2.color_bgr2hsv`。

```python
img3 = cv2.cvtColor(flowers, cv2.color_bgr2rgb)
img4 = cv2.cvtColor(flowers, cv2.color_bgr2hsv)
cv2.imshow("Image hsv", img3)
cv2.imshow("Image rgb", img4)
cv2.waitKey(0)
```

上述程序的输出（图 2.5）如下所示。

##### 使用 OpenCV 裁剪图像

要使用 OpenCV 裁剪图像，可以利用数组切片。通过指定所需的 startY 和 endY 坐标，以及 startX 和 endX 坐标，你可以从图像中提取特定的感兴趣区域。此过程有效地裁剪了图像，使你能够专注于选定的部分。

```python
crop = flower[ 20 : 400, 25 : 100 ]
cv2.imshow("cropped image", crop)
cv2.waitKey(0)
```

![](img/46264a05a534b6eda30404030d74db15_73_0.png)

##### 使用 OpenCV 调整图像大小

调整图像大小是指改变其尺寸，无论是宽度、高度还是两者同时改变，同时可选择是否保持宽高比。OpenCV 提供了 `cv2.resize()` 函数用于图像缩放。当缩小图像时，建议使用插值方法 `cv2.INTER_AREA`。另一方面，对于放大图像，可以使用 `cv2.INTER_CUBIC`（较慢）或 `cv2.INTER_LINEAR`。OpenCV 中调整大小的默认插值方法是 `cv2.INTER_LINEAR`。

```python
height, width = img1.shape[:2]
res1 = cv2.resize(img1, (width + 100, height - 100),
                  interpolation=cv2.INTER_CUBIC)
res2 = cv2.resize(img1, (width // 2, height // 2),
                  interpolation=cv2.INTER_AREA)
res3 = cv2.resize(img1, (width * 2, height))
cv2.imshow("Scaling inter cubic", res1)
cv2.waitKey(0)
cv2.imshow("Scaling inter area", res2)
cv2.waitKey(0)
cv2.imshow("Scaling inter linear", res3)
cv2.waitKey(0)
```

##### 使用 OpenCV 进行平移

图像处理中的平移是指通过调整 x 和 y 坐标来移动图像。这可以通过使用变换矩阵（通常表示为 M）来实现：

```
M = [ [ 1, 0, tx ],
      [ 0, 1, ty ] ]
```

在变换矩阵中，`tx` 和 `ty` 分别表示 x 和 y 方向的平移值，决定了图像在水平（向右）和垂直（向下）方向上的移动量。一旦构建了变换矩阵，我们就可以使用 `cv2.warpAffine()` 函数将平移应用于图像。`cv2.warpAffine()` 的第三个参数定义了变换后输出图像的大小。

```python
import cv2
import numpy as np

M = np.float32([[1, 0, 100], [0, 1, 50]])
dst = cv2.warpAffine(img1, M, (width, height))
cv2.imshow("translate image", dst)
cv2.waitKey(0)
```

##### 使用 OpenCV 旋转图像

要在 OpenCV 中使用 Python 执行图像旋转，可以按照以下步骤操作。首先，计算表示所需变换（包括旋转）的仿射矩阵。然后，使用 `warpAffine()` 函数将仿射矩阵应用于输入图像。`cv2.getRotationMatrix2D()` 函数可用于创建仿射矩阵。它以图像将围绕其旋转的中心点作为第一个参数，后跟以度为单位的旋转角度，以及一个可选的缩放因子。旋转是一种可以通过使用以下变换矩阵实现的变换类型：

```
R = [ cos θ  -sin θ ]
    [ sin θ   cos θ ]
```

其中 θ 表示逆时针方向的旋转角度。

使用 Python 进行图像处理

图 2.7. 旋转。

```python
import cv2

height, width = img1.shape[:2]
R = cv2.getRotationMatrix2D((width/2, height/2), 30, 0.8)
dst = cv2.warpAffine(img1, R, (width, height))
cv2.imshow('rotation', dst)
cv2.waitKey(0)
```

输出图像（图 2.7）如下所示。

#### 2.3.2 OpenCV 中图像处理的应用

在本节中，我们将探讨视觉效果在图像上的应用。我们将介绍基本图像处理算子的使用，例如边缘检测、直方图计算、模板匹配以及图像滤波器的应用。这些技术使我们能够在照片中创建各种效果。

##### 二维卷积

卷积在信号处理和图像处理中起着至关重要的作用。它涉及将一个核或滤波器应用于信号或图像以实现不同的效果。在数字领域，卷积是通过乘加两个输入信号或矩阵的重叠样本来执行的。在图像处理的背景下，一个表示图像的二维矩阵与一个称为核或图像滤波器的较小矩阵进行卷积。将核应用于图像的过程称为图像滤波，其结果是得到一个滤波后的图像。可以使用不同类型的滤波器，例如用于降噪或模糊的低通滤波器（LPF），以及用于边缘检测的高通滤波器（HPF）。OpenCV 提供了 `cv2.filter2D()` 函数来执行核与图像之间的卷积。例如，我们可以使用一个 3×3 的核对图像应用平均滤波器。

图 2.8. 二维卷积的结果 (a) 原始图像 (b) 滤波后的图像。

$$K = \frac{1}{9} \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}$$ (2.1)

```python
import cv2
import numpy as np

img = cv2.imread("flowers.png")
kernel = np.ones((3, 3), np.float32)/9
dst = cv2.filter2D(img, -1, kernel)

cv2.imshow("Original image", img)
cv2.imshow("Filtered image", dst)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

输出图像（图 2.8）如下所示。

##### 图像平滑

图像模糊是一种通过将图像与低通滤波器核进行卷积来减少图像中噪声的技术。这个过程有效地消除了高频分量，包括噪声和边缘。因此，当应用滤波器时，边缘会呈现出模糊的外观。

###### 平均

OpenCV 提供了 `cv2.filter2D()` 函数用于在图像和核之间应用卷积。为了说明，我们将对图像应用平均滤波器。让我们定义一个如下的 5×5 平均滤波器核：

使用 Python 进行图像处理

**图 2.9.** 平均的结果 (a) 原始图像 (b) 模糊后的图像。

$$K = \frac{1}{25} \begin{bmatrix} 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \end{bmatrix}$$ (2.2)

```python
import cv2
import numpy as np

blur = cv2.blur(flowers, (5, 5))
cv2.imshow("Original image", img)
cv2.imshow("Blurred image", blur)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

输出图像（图 2.9）如下所示。

###### 高斯滤波

图像可能包含不同类型的噪声，通常源自相机传感器等源头。为了减少这种噪声，采用了图像平滑技术。OpenCV 提供了多种图像平滑（也称为模糊）方法。一种有效的方法是使用高斯滤波器，其优点在于能够消除对阶跃函数输入的响应过冲，同时最小化突兀的过渡。高斯平滑可以平滑图像中的尖锐边缘，而不会过度模糊它们。要对输入图像应用高斯平滑，OpenCV 提供了 `cv2.GaussianBlur()` 函数。

**图 2.10.** 高斯滤波的结果 (a) 原始图像 (b) 高斯模糊后的图像。

```python
blur = cv2.GaussianBlur(img1, (3, 3), 0)
cv2.imshow("Original image", img)
cv2.imshow("Gaussian blurred image", blur)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

输出图像（图 2.10）如下所示。

###### 中值滤波

`cv2.medianBlur()` 函数用于计算核窗口内所有像素的中值。然后，该中值用于替换中心像素。这种方法在去除椒盐噪声方面尤其有效。值得注意的是，与高斯滤波器和方框滤波器可能产生原始图像中不存在的滤波值不同，中值滤波总是用原始图像中的像素值替换中心元素。这一特性有助于其降噪能力。为确保正常工作，使用正奇数的核大小至关重要。

```python
import cv2

median = cv2.medianBlur(flowers, 4)
cv2.imshow("Original image", flowers)
cv2.imshow("Median filtering image", median)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

##### 锐化

所达到的锐化程度取决于核的选择。自定义核提供了极大的灵活性，并允许实现各种类型的锐化效果。对于一般锐化目的，可以使用如下所示的核：

# 使用Python进行图像处理

$$M = \begin{bmatrix} -1 & -1 & -1 \\ -1 & 5 & -1 \\ -1 & -1 & -1 \end{bmatrix}$$ (2.3)

为了获得更显著的锐化效果，可以使用以下替代卷积核：

$$M = \begin{bmatrix} 1 & 1 & 1 \\ 1 & -5 & 1 \\ 1 & 1 & 1 \end{bmatrix}$$ (2.4)

```python
import cv2
import numpy as np

cv2.imshow("Original image", img)

# generating the kernels
kernel_sharpen1 = np.array([[-1, -1, -1], [-1, 5, -1],
[-1, -1, -1]])
kernel_sharpen2 = np.array([[1, 1, 1], [1, -5, 1], [1, 1,
1]])

# applying different kernels to the input image
output1 = cv2.filter2D(img, -1, kernel_sharpen1)
output2 = cv2.filter2D(img, -1, kernel_sharpen2)

cv2.imshow("Sharpening", output1)
cv2.imshow("Excessive Sharpening", output2)
cv2.waitKey(0)
```

##### 边缘检测

边缘检测是图像处理中常用的一种方法，专注于识别图像中物体的边界或边缘。它通过检测亮度值的突变或不连续性来工作。边缘检测在计算机视觉、图像处理和机器视觉等领域至关重要，尤其是在图像分割和数据提取相关的任务中。有多种算法可用于边缘检测，例如Sobel、Canny、Prewitt、Roberts和模糊逻辑方法。拉普拉斯算子就是这样一种算法，它能突出显示强度快速变化的区域，因此适用于边缘检测。从数学上讲，表示图像强度的图像 I(x,y) 的拉普拉斯算子可以使用以下公式计算：

![](img/46264a05a534b6eda30404030d74db15_81_0.png)

**图 2.11.** 边缘检测结果 (a) 原始图像 (b) 拉普拉斯算子结果。

$$L(x, y) = \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2}$$ (2.5)

在拉普拉斯算子对特定像素的离散近似中，计算涉及确定其相邻像素强度的加权平均值。此操作旨在捕获强度变化并检测图像中的边缘。

$$K = \begin{bmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{bmatrix}$$ (2.6)

```python
import cv2

image = cv2.imread("flowers.jpg")
laplacian = cv2.Laplacian(image, cv2.CV_64F)
cv2.imshow('Original image', image)
cv2.imshow('Laplacian', laplacian)
cv2.waitKey(0)
```

输出图像（图 2.11）如下所示。

###### Canny边缘检测

Canny边缘检测算法由John F Canny于1986年首次提出，是一种流行的图像边缘检测技术。它遵循一个多阶段方法，包含几个关键步骤，包括：

- 噪声抑制
- 梯度计算
- 非极大值抑制
- 双阈值处理
- 边缘跟踪

![](img/46264a05a534b6eda30404030d74db15_82_0.png)

![](img/46264a05a534b6eda30404030d74db15_82_1.png)

**图 2.12.** Canny边缘检测结果 (a) 原始图像 (b) Canny边缘检测结果。

需要提及的是，Canny算法处理的是灰度图像，因此在应用上述步骤之前，有必要将图像转换为灰度图。

```python
import cv2

image = cv2.imread('flowers.jpg')
canny = cv2.Canny(image, 40, 250)

cv2.imshow('Original image', img)
cv2.imshow('Canny', canny)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

输出图像（图 2.12）如下所示。

### 2.4 结论

基于以上讨论，很明显Python是一种适合编写图像处理代码的编程语言。Python提供了简洁性和对初学者友好的语法，使得理解和编写图像处理任务的代码变得容易。

## 参考文献

[1] Gonzalez R C and Woods R E 2009 *Digital Image Processing* 3rd edn (Englewood Cliffs, NJ: Prentice-Hall)
[2] Bhonsle D, Chandra V K and Sinha G R 2018 *An optimized framework using adaptive wavelet thresholding and total variation technique for de-noising medical images* J. Adv. Res. Dyn. Control Syst. **10** 953–65
[3] Bhonsle D, Chandra V K and Sinha G R 2018 *Speckle noise removal from ultrasound images using combined bivariate shrinkage and enhanced total variation techniques* Int. J. Pure Appl. Math **118** 1109–31
[4] Bhonsle D, Chandra V K and Sinha G R 2017 *Noise removal from medical images using shrinkage based enhanced total variation technique* J. Adv. Res. Dyn. Control Syst. **13** 549–60
[5] Bhonsle D 2021 Quality improvement of Richardson lucy based de-blurred images using krill herd optimization *IEEE Int. Conf. on Advances in Electrical Computing Communication and Sustainable Technologies* pp 1–5
[6] Bhonsle D, Chandra V K and Sinha G R 2012 Medical image denoising using bilateral filter *Int. J. Image Graphic. Signal Process.* **4** 36–43
[7] Zamfir F S and Pricop E 2022 *On the design of an interactive automatic Python programming skills assessment system* 14th Int. Conf. on Electronics, Computers and Artificial Intelligence (ECAI) (Ploiesti, Romania, 2022) pp 1–5
[8] Python programming language 2020 https://python.org
[9] Jaworski M 2021 *Tarek Ziadé, Expert Python Programming: Master Python by Learning the Best Coding Practices and Advanced Programming Concepts* (Birmingham: Packt Publishing)
[10] Lorandi Medina A P, Ortigoza Capetillo G M, Saba G H, Perez M A H and Garcia Ramirez P J 2020 *A simple way to bring Python to the classrooms* IEEE Int. Conf. on Engineering Veracruz ICEV 2020

IOP Publishing

# 使用Python进行图像处理

一种实践方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第3章

## Python中图像分割技术的回顾与实现

Siddharth Bhalerao, Sourabh Sahu 和 Saurabh Tewari

图像分割是图像处理中的核心技术之一。它之所以重要，是因为它构成了各种其他计算机视觉和图像处理算法的基础。分割在自动化、医学图像处理、卫星图像处理等多个领域都有应用。分割指的是将图像分区以从中提取有用信息。有多种技术可用于图像分割。没有单一技术能够满足所有分割任务的需求。所有技术都有其优缺点。本章讨论三种不同的图像分割技术。首先介绍基于阈值的图像分割，然后讨论图像中的边缘检测算法。接着介绍基于机器学习的图像分割技术，并对基于K-Means聚类的图像分割进行详细讨论。本章提供了在Python中实践实现所有技术的分步过程。

### 3.1 引言

图像分割是计算机视觉中使用的一种技术，它将图像划分为若干个离散的段或区域，从而实现对图像的增强和深入分析[1]。此过程的主要目标是将图像表示转换为更有意义且更易于分析的形式。它使我们能够定位图像中的对象并建立它们之间的清晰边界[2]。

将整个图像作为一个单元进行处理并不总是高效或必要的，因为图像的某些区域可能不包含相关或有用的信息。因此，图像分割使我们能够有选择地专注于与我们的分析或任务相关的关键部分，从而提高效率和有效性。图像分割在各个行业有着多样化的应用。从本质上讲，图像是由单个像素组成的。在图像分割中，具有相似属性（如颜色或强度）的像素被分组。

图像分割在不同领域有大量应用。图像分割在医疗保健领域具有极高的价值[3]。它有助于分割癌细胞和肿瘤，从而实现准确的诊断、治疗计划制定和疾病严重程度的监测[4, 5]。图像分割也在机器人、视频监控、遥感[6, 7]、植被检测[8, 9]等领域找到应用。它通过从图像中提取有意义的信息提供关键见解。图像分割在实现自动驾驶方面发挥着关键作用。涉及分割的目标检测对于识别和理解道路上的周围物体和障碍物至关重要。语义图像分割是另一个非常热门的研究领域[10]。语义图像分割用于通过为图像中的不同对象提供标签来识别它们[11, 12]。同样，超像素分割是不断发展的研究领域之一[13]。在超像素分割中，识别图像中具有大量像素且这些像素之间存在有意义关系的区域。这种关系可以基于颜色、纹理等。像素分组被称为超像素[14–16]。

本章讨论了不同类别的图像分割技术及其实际实现。下一节将描述基于阈值的图像分割，并介绍一种流行的分割技术——Otsu分割算法[17]。线、点和边缘检测是图像分割的核心领域之一。在3.3节中，讨论了边缘检测技术。3.4节讨论了基于机器学习的分割技术。

### 3.2 基于阈值的图像分割

基于阈值的分割是最流行和最简单的图像分割方法之一[18]。考虑一幅灰度图像，阈值算法计算一个阈值，该阈值本质上是一个亮度级别，将图像分为两个强度级别。因此，这种阈值处理的结果是一个二值图像，所有小于或等于阈值的灰度级被设为0，所有大于阈值的灰度级被设为1。直观上可以理解，图像被分为两部分：前景和背景[2]。阈值处理背后的原理在公式(3.1)中解释。

$$I'(x, y) = \begin{cases} 1, & \text{if } I(x, y) > T \\ 0, & \text{if } I(x, y) \leqslant T \end{cases}$$

在上面的方程中，$I(x, y)$ 是灰度图像，$x, y$ 表示像素的坐标，$T$ 是阈值。结果图像 $I'(x, y)$ 是具有两个区域的二值图像。阈值方案可以扩展到多阈值

### 3.3 Python 实现

本小节将简要介绍 Otsu 阈值化方案。Otsu 技术利用图像直方图来计算灰度图像的最佳阈值。一个具有 $L$ 个亮度级别（范围在 $[0, 1, 2, \dots, L - 1]$）的数字图像的直方图是一个函数 $h(i) = n_i$，其中 $i$ 是亮度级别，$n_i$ 是具有亮度级别 $i$ 的像素数量。概率分布通过公式 (3.2) 从图像直方图计算得出。

$$p_i = \frac{h(i)}{N} \quad (3.2)$$

$p_i$ 是概率直方图，$N$ 是图像中的总像素数。如果图像分辨率为 $m \times n$，则 $N = m \times n$。阈值 $T(k)$ 是将整个图像划分为两类的亮度级别值。某一类的类概率由以下公式表示：

$$\omega(k) = \sum_{i=0}^{k} p_i \quad (3.3)$$

类似地，类均值由公式 (3.4) 计算。

$$\mu(k) = \sum_{i=0}^{k} i p_i \quad (3.4)$$

在上述方程中，$k$ 可以是 $[0, L - 1]$ 之间的任意值。最佳阈值是使由以下公式计算的类间方差最大化的值：

$$\sigma_B^2(k) = \frac{[\mu_T \omega(k) - \mu(k)]^2}{\omega(k)[1 - \omega(k)]} \quad (3.5)$$

在上述方程中，$\mu_T$ 是图像的总概率均值，计算如下：

$$\mu_T = \sum_{i=0}^{L-1} i p_i \quad (3.6)$$

最佳阈值 $k^*$ 是使公式 (3.5) 计算的类间方差最大化的 $k$ 值。因此，

$$\sigma_B^2(k^*) = \max_{0 \leqslant k < L-1} \sigma_B^2(k) \quad (3.7)$$

公式 (3.7) 中获得的值即为最佳阈值 $k^*=T$，并使用 (3.1) 将图像分割为两个区域。Otsu 方法的 Python 程序在以下代码片段中实现和解释。

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

Otsu 方案使用 Python 的 OpenCV 库实现。OpenCV 提供了各种图像处理功能。该实现使用 NumPy 库进行数组操作。著名的 Matplotlib 库用于图像可视化。

```python
# read image file 3.jpg
img = cv2.imread('images\3.jpg')

# convert color image to grayscale
img = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)

# resize image 256x256
img = cv2.resize(img,(256,256))

[m,n] = img.shape

#calculate histogram
h = cv2.calcHist([img],[0],None,[256],[0,256])

# output histogram is list of lists
# using hstack to convert to np array
h = np.hstack(h)

# plot image and its histogram
plt.figure(figsize=(10,5))
plt.subplot(1,2,1)
plt.imshow(img, cmap = 'gray')
plt.axis('off')
plt.subplot(1,2,2)
plt.plot(h)
plt.show()
```

![](img/46264a05a534b6eda30404030d74db15_88_0.png)

**图 3.1.** (a) 灰度图像，(b) 图像直方图。

在上面的代码片段中，使用了 OpenCV 库中的 imread() 函数来读取图像。前面讨论的 Otsu 方案适用于灰度图像，因此，使用函数 cv2.cvtColor() 将其转换为灰度，然后将图像调整为 256 × 256 分辨率。Otsu 技术最重要的部分是直方图。OpenCV 库中的 cv2.calcHist() 函数提供了图像的直方图。它需要五个参数来计算直方图。第一个参数是作为 Python 列表传递的图像本身，第二个参数是通道。由于灰度图像只包含一个通道，因此此参数为 0。第三个参数是掩码；由于所有像素都必须包含在直方图计算中，因此不需要掩码，该参数为 None。第四个参数是直方图中所需的分箱数；由于灰度图像中的亮度级别包括 [0, 255]，因此此参数为 256。最后一个参数表示直方图的范围，从 0 开始到 255 结束。

计算直方图后，使用 Matplotlib 库对图像及其直方图进行可视化。subplot 函数用于在单个绘图中绘制或绘制多个绘图/图像。上述 Python 代码片段的输出如图 3.1(a) 所示，其直方图如图 3.1(b) 所示。直方图有 256 个分箱，像素值从 0 到 255。

```python
p = h/np.sum(h)

L = 255

#intializing the variables
omega = np.zeros(L+1)
mu = np.zeros(L+1)
Sum = 0

# computing omega and mu for complete image
for i in range(L+1):
    omega[i] = np.sum(p[0:i+1])
    Sum = Sum + (i)*p[i]
    mu[i] = Sum

# total image mean
mu_t = mu[-1]

#computing between class variance
var_b = ((mu_t*omega - mu)**2)/(omega*(1-omega))

# identifying T where variance is maximum
T = np.nanargmax(var_b)

print('Thresh = ', T)
```

在上面的代码片段中，首先根据直方图计算图像概率分布。然后，使用 for 循环，根据公式 (3.3) 和 (3.4) 计算类概率和类均值。类似地，根据公式 (3.5) 和 (3.6) 计算总均值和类间方差。NumPy 库函数 nanargmax() 用于识别类间方差最大的亮度级别。argmax() 函数提供数组中最大值的位置。由于数组可能包含 NaN（非数字，用于表示未定义的结果）值，因此使用 nanargmax() 来识别最大方差的位置。此函数忽略数组中存在的 NaN 值。为当前图像计算的 T 值为 105。

```python
img_arr = np.asarray(img)
# apply threshold
thresh_img = np.where(img_arr<=T,0,255)
# image visualization
plt.imshow(thresh_img,cmap='gray')
```

图像使用上一个代码片段中计算的阈值进行分割。为了应用阈值，使用了 NumPy 库中的 where() 函数。它将识别所有小于或等于阈值的像素，并将它们替换为 0。类似地，其余像素将被替换为 255。使用 Matplotlib 库对结果图像进行可视化。分割后的图像如图 3.2 所示。该图像将前景元素（花朵）与多叶的背景分离开来。

![](img/46264a05a534b6eda30404030d74db15_90_0.png)

**图 3.2.** 阈值化后的图像。

上述代码片段逐步解释了阈值计算的实现。OpenCV 中有一个内置函数 threshold()，它使用 Otsu 技术实现图像阈值化。它可以通过使用 Otsu 方案计算阈值来对图像进行阈值化。实现在以下代码片段中，输出如图 3.3 所示。内置函数获得的阈值为 105，与上述逐步过程获得的结果相同。

```python
T, thresh_img1 = cv2.threshold(img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
print(T)
plt.imshow(thresh_img1, cmap='gray')
plt.axis('off')
```

在上述实现中，只获得了一个阈值，将图像分为两组。Otsu 技术和其他基于阈值的技术可用于识别图像中的多个阈值，并将其分为多个部分。这种技术被称为多级阈值化 [8, 9, 19]。类似地，在上面的代码中考虑了灰度图像，但此方案也可用于彩色图像 [20]。人类能感知的彩色图像由三个分量组成：红色、绿色和蓝色（RGB）。一个简单的彩色图像分割算法对 RGB 分量分别应用阈值机制。

### 3.4 边缘检测

边缘检测是图像处理中最常用的操作之一[2, 22]。在图像中，边缘就是图像中物体的边界。图像中的边缘像素是通过像素强度的突变来识别的。这种突变被识别为物体边界。存在不同类型的边缘检测模型，如Roberts、Prewitt、Sobel等[2]。这些是梯度算子或卷积核，它们与图像进行卷积以提供图像中物体的边缘。公式(3.8)和(3.9)展示了Prewitt和Sobel卷积核。

$$P_x = \begin{bmatrix} -1 & 0 & 1 \\ -1 & 0 & 1 \\ -1 & 0 & 1 \end{bmatrix}, P_y = \begin{bmatrix} -1 & -1 & -1 \\ 0 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix} \quad (3.8)$$

$$S_x = \begin{bmatrix} -1 & 0 & 1 \\ -2 & 0 & 2 \\ -1 & 0 & 1 \end{bmatrix}, S_y = \begin{bmatrix} -1 & -2 & -1 \\ 0 & 0 & 0 \\ 1 & 2 & 1 \end{bmatrix} \quad (3.9)$$

其中$P_x$和$P_y$是Prewitt算子，$S_x$和$S_y$是Sobel算子或卷积核。这两个矩阵用于识别图像中的垂直和水平边缘。使用这些卷积核对图像进行滤波，得到包含垂直和水平边缘的两幅图像$I_x$和$I_y$。完整的边缘图像通过公式(3.10)获得。

$I_{edge} = |I_x| + |I_y|$ (3.10)

这些算子非常简单，通过检测图像中的物体边缘能提供良好的结果。另一种非常著名的边缘检测技术是Canny边缘检测算法[2]。它是一个多步骤的过程，用于从图像中获得清晰的边缘。在接下来的部分，将讨论边缘检测的Python实现。首先，使用空间滤波方法演示Prewitt和Sobel算子。随后，将介绍OpenCV中用于Sobel和Canny边缘检测的内置函数。边缘检测任务所需的软件包与基于阈值的技术中使用的相同。

```python
# read image file 1.5.jpg
img = cv2.imread('images\1.5.jpg')

# convert color image to grayscale
img = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)

# resize image 256x256
img = cv2.resize(img,(256,256))

plt.imshow(img,cmap = 'gray')
```

使用一张不同的图像来展示基于边缘的分割技术的工作原理。该图像如图3.4所示。

```python
# generate Prewitt kernel
prewitt_y = np.array([[-1,-1,-1],[0,0,0],[1,1,1]])
prewitt_x = np.array([[-1,0,1],[-1,0,1],[-1,0,1]])
print(prewitt_y)
print(prewitt_x)

# generate Sobel kernel
sobel_y = np.array([[-1,-2,-1],[0,0,0],[1,2,1]])
sobel_x = np.array([[-1,0,1],[-2,0,2],[-1,0,1]])
print(sobel_y)
print(sobel_x)
```

在上面的代码片段中，为Prewitt和Sobel边缘检测模型生成了水平和垂直卷积核。为了获得边缘，使用二维图像卷积算子对图像进行滤波。为了将这些滤波器应用于图像，使用了OpenCV库中的filter2D()函数。滤波过程在以下代码片段中。

```python
# spatial filtering image using sobel_x operator
out_imgx = cv2.filter2D(src = img, ddepth = -1,kernel = sobel_x)

# image visualization using matplotlib
plt.subplots(figsize = (12,5))
plt.subplot(1,2,1)
plt.imshow(out_imgx,cmap='gray')

# spatial filtering image using sobel_y operator
out_imgy = cv2.filter2D(src = img,ddepth = -1,kernel = sobel_y)
# image visualization using matplotlib
plt.subplot(1,2,2)
plt.imshow(out_imgy,cmap='gray')
plt.axis('off')

out_imgx = np.asarray(out_imgx,dtype=np.float32)
out_imgy = np.asarray(out_imgy,dtype=np.float32)

out_img = np.abs(out_imgx) + np.abs(out_imgy)
plt.imshow(out_img,cmap='gray')
```

上面代码片段的第一行使用cv2.filter2D()函数将先前生成的sobel_x滤波卷积核应用于图像。cv2.filter2D()是OpenCV库中的一个内置函数，用于使用卷积操作进行图像滤波。它接受七个参数，其中src、ddepth和kernel是必需参数，其余是默认参数。函数的第一个参数是输入图像，第二个参数是输出图像的位分辨率或位深度，设置为-1以使输出位深度与输入图像相同。最后一个参数是用于滤波图像的卷积核。输出存储在out_imgx变量中，并通过imshow()进行可视化。应用水平滤波器后的输出图像如图3.5(a)所示。该图像清晰地显示了蛇的水平轮廓。垂直Sobel滤波器也应用于图像，应用垂直滤波器后的输出图像如图3.5(b)所示。该图像清晰地突出了垂直轮廓。

根据公式(3.10)将输出图像相加。同时突出显示垂直和水平边缘的结果图像如图3.6所示。

```python
# OpenCV inbuilt Sobel edge detection
ox = cv2.Sobel(img,-1,1,0)
oy = cv2.Sobel(img,-1,0,1)

out = np.abs(ox) + np.abs(oy)

plt.imshow(out,cmap='gray')
```

cv2.Sobel()函数是OpenCV的一个内置函数，接受九个参数，其中四个是必需参数。第一个参数是输入图像，第二个参数是深度，如上一个函数中所讨论。第三和第四个参数定义了滤波卷积核的阶数。输出图像如图3.7所示，与图3.6中呈现的图像相似。

使用Prewitt算子对图像进行处理，可以获得类似的结果。Prewitt和Sobel算子是简单的基于梯度的算子。为了获得更优的边缘检测性能，使用了Canny边缘检测算法。与上述方法相比，Canny算法是一个复杂的算法；它包含多个步骤以从图像中获得边缘。第一步是高斯滤波以对图像去噪。高斯滤波步骤的输出是输入图像的平滑版本。第二步是使用基于梯度的卷积核进行图像滤波。最后的步骤是非极大值抑制和阈值处理。非极大值抑制用于通过从像素邻域中选择具有最大值的单个像素来细化边缘。最后一步是双阈值处理，用于检测和连接断裂的边缘。Canny边缘检测算法的Python实现存在于以下代码片段中。函数中的三个参数分别表示输入图像、第一个阈值和第二个阈值。Canny算法的输出如图3.8所示。

```python
# inbuilt Canny edge detection function
o_img = cv2.Canny(img,0,255)
plt.imshow(o_img, cmap='gray')
```

从上面的图像可以清楚地看出，Canny算法的性能优于其他技术。它提供了具有细边缘的二值图像。边缘检测在计算机视觉、模式识别等领域有应用[23]。在下一节中，将讨论基于K-means聚类的图像分割。

### 3.5 基于机器学习的图像分割

本节重点介绍机器学习技术在图像分割中的应用[24]。对于图像分割，监督式机器学习方法被广泛使用。这些技术需要带标注的训练数据，包括输入图像及其对应的真实分割结果。通过从带标签的样本中学习，这些方法可以预测新图像的分割边界或标签。监督式图像分割的流行算法包括随机森林（RF）[25]、支持向量机（SVM）[26, 27]以及卷积神经网络（CNN）[24]等深度学习网络。本章讨论的机器学习分割技术基于K均值聚类，这是一种无监督学习方法。

### 3.6 无监督和半监督机器学习方法

无监督和半监督机器学习等方法旨在不依赖手动标注的训练数据的情况下对图像进行分割。这些方法分析图像固有的模式、结构或相似性。聚类算法，如模糊C均值聚类[28, 29]和K均值聚类，对于无监督图像分割特别有用。本节讨论了使用一种称为K均值聚类（KMC）的聚类技术进行图像分割。探讨了K均值聚类背后的概念，并讨论了其优势和局限性。KMC算法在标注训练数据有限或不可用的情况下非常有用。

### 3.7 使用KMC的聚类算法

KMC算法是一种著名的无监督学习方法，用于在数据中定位独特的类别或簇。与监督算法不同，它不依赖带标签的数据进行训练。相反，它根据数据点的相似性对其进行分组。该方法中要检测的簇的数量由*k*值表示。由于其普及性和高效性，KMC是许多应用中的常见解决方案。描述KMC技术的流程图见图3.9。

该算法通过迭代更新分配并重新计算簇质心，逐渐收敛到稳定解。最终结果是一组*k*个簇，其中每个簇内的数据点比不同簇中的数据点表现出更高的相似性。

必须理解，初始簇质心的选择会影响算法的结果，因为不同的初始化可能导致不同的解决方案。此外，算法可以根据收敛标准终止，例如当分配和质心更新不再发生显著变化时。

使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_98_0.png)

**图3.9.** K均值聚类过程。

KMC算法提供了一种基于相似性将数据划分为不同组的直接方法。其效率和多功能性使其在各种聚类任务中广受欢迎，包括图像分割。

### 3.8 使用Python实现

在继续实现之前，必须确保系统上安装了以下依赖项。

```
import cv2
import matplotlib.pyplot as plt
import numpy as np
from sklearn.cluster import KMeans
from skimage.metrics import peak_signal_noise_ratio as psnr
from skimage.metrics import structural_similarity as ssim
```

该实现使用了NumPy，它提供了基本的数值计算能力。Matplotlib是一个流行的可视化库，已用于数据可视化。OpenCV是一个强大的计算机视觉库，用于读取图像。安装所有必要的包后，读取并预处理图像。为了实现K均值聚类，使用了sklearn库。为了评估不同簇数下分割图像的质量，使用了两个指标——峰值信噪比（PSNR）和结构相似性（SSIM）[8]。输出图像中期望较高的PSNR值。同样，SSIM值介于0和1之间，越高越好。sklearn库以其各种数据分析工具而闻名。K均值聚类函数以及指标函数均来自sklearn库。sklearn KMeans函数的描述见以下部分。

```
##### 读取图像
img = cv2.imread('images\3.jpg')

# 将图像转换为RGB以便正确显示
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# 显示加载的图像
plt.imshow(img)
```

cv2.imread()函数读取图像，cv2.cvtColor()将图像颜色空间从默认的BGR（蓝-绿-红）转换为RGB（红-绿-蓝）颜色空间。最后，plt.imshow()使用Matplotlib绘图功能显示RGB图像。必须确保图像文件在指定路径下可用。执行代码后，输出的RGB图像见图3.10。

![](img/46264a05a534b6eda30404030d74db15_100_0.png)

**图3.10.** 显示图像。

要对图像应用K均值聚类，需要一些数据准备步骤。因为图像是三维形状（高度、宽度和颜色通道），所以需要将数据重塑为二维数组，以便K均值方法可以处理。该过程涉及将3D图像表示转换为扁平化的2D数组，其中每个像素被视为一个单独的数据点。这种转换允许应用K均值聚类。

通过将图像重塑为2D数组，可以有效地以适合聚类算法的格式表示图像的空间信息。这个数据准备步骤至关重要，因为它有助于利用K均值聚类的力量，根据像素属性的相似性对图像进行分割。

```
# 将图像转换为具有RGB颜色通道的2D像素数组
reshaped_img = np.array(img.reshape((-1,3)),np.float32)
```

image.reshape()用于将图像重塑为2D数组。在reshape函数中使用‘-1’作为一个方便的占位符，允许函数根据图像的其他维度自动确定扁平化维度的适当大小。下一步是实现K均值算法来分割图像。最初对$k = 3$进行分割，因此算法将在图像中找到三个簇。

```
# 使用sklearn中的KMeans获取标签和簇
kmeans = KMeans(n_clusters=3, random_state=10, n_init="auto", max_iter=100, tol = 0.0001).fit(reshaped_img)

# 最终质心存在于kmeans.cluster_centers_中
# 返回的质心是浮点值，将其转换为uint8
clusters = np.uint8(kmeans.cluster_centers_)

# 输出标签的大小与输入相同，将其转换为图像形状
labels = kmeans.labels_.reshape(img.shape[:2])

# 生成分割图像
segmented_image = clusters[labels]

# 图像可视化
plt.imshow(segmented_image)

# 计算指标
print('PSNR = '+f"{psnr(img,segmented_image):.2f}")
print('SSIM = '+f"{ssim(img,segmented_image,channel_axis = -1):.2f}")
```

从$k = 3$开始，数据将被分为三个簇。sklearn中的KMeans()函数接受八个参数。所有参数都是默认参数，即只需提供输入数据即可执行聚类。提供的第一个参数是簇的数量，这里其值为3，默认值为8。质心在开始时随机初始化。第二个参数$random\_state = 10$确保在程序多次运行中使用相同的随机数集和初始化。下一个参数$n\_init = \text{`auto'}$自动决定使用不同质心种子值的方法初始运行次数。$max\_iter$和$tol$定义了算法单次运行的迭代次数和容差。容差表示连续运行中簇中心的变化，当质心的变化小于容差时，即使迭代次数未用完，算法也会停止。

聚类算法输出的标签随后被修改以采用原始图像的形状。Matplotlib函数plt.imshow()用于显示分割图像。图3.11中的图像是K均值聚类后获得的分割图像。该图像被分为三个簇，从图像中可以明显看出它只有三种颜色：黄色、深色和灰色。图像中的黄色部分是图像中黄色花朵的部分。同样，图像中较暗的部分是叶子和背景。分割图像与原始图像的PSNR为19.73，SSIM为0.63。

在图3.12中，展示了$k = 6$时K均值聚类算法的输出。结果显示了具有6个识别簇的分割图像。分割图像与原始图像的PSNR为23.61，SSIM为0.69。

### 3.9 总结

图像分割是数字图像处理中一个非常重要的研究领域。它是核心的图像处理任务之一，也是高级图像处理算法的主要步骤之一。图像分割主要用于从图像中提取重要的区域或特征。本章全面概述了不同的图像分割技术及其实际实现。讨论了图像分割的重要性、应用及其不同类型。本章重点介绍了三种关键技术：基于阈值的图像分割、边缘检测算法和基于机器学习的图像分割。

首先讨论的技术是基于阈值的分割。本章探讨了Otsu方案，这是一种广泛使用的自动阈值选择方法。本章探讨了三种常用的边缘检测算法：Prewitt、Sobel和Canny边缘检测。本章探讨了用于图像分割的机器学习技术，特别关注K-Means聚类算法。本章提供了使用Python进行图像分割技术的全面且实用的概述。它为读者提供了必要的知识和代码实现，以应用阈值处理、边缘检测和机器学习算法来完成图像分割任务。

## 参考文献

- [1] Pal N R and Pal S K 1993 *A review on image segmentation techniques* Pattern Recognit. **26** 1277–94
- [2] Woods R E and Gonzalez R C 2008 *Digital Image Processing* (London: Pearson)
- [3] Hesamian M H, Jia W, He X and Kennedy P 2019 *Deep learning techniques for medical image segmentation: achievements and challenges* J. Digit. Imaging **32** 582–96
- [4] Sharma N, Ray A K, Shukla K K, Sharma S, Pradhan S, Srivastva A and Aggarwal L 2010 *Automated medical image segmentation techniques* J. Med. Phys./Assoc. Med. Phys. India **35** 3
- [5] Liu X, Song L, Liu S and Zhang Y 2021 *A review of deep-learning-based medical image segmentation methods* Sustainability **13** 1224–4
- [6] Yuan K, Zhuang X, Schaefer G, Feng J, Guan L and Fang H 2021 *Deep-learning-based multispectral satellite image segmentation for water body detection* IEEE J. Sel. Top. Appl. Earth Obs. Remote Sens. **14** 7422–34
- [7] Pare S, Bhandari A K, Kumar A, Singh G K and Khare S 2015 *Satellite image segmentation based on different objective functions using genetic algorithm: a comparative study* IEEE Int. Conf. on Digital Signal Processing (DSP) (IEEE: Singapore) 730–4
- [8] Kumar A, Kumar A, Vishwakarma A and Singh G K 2022 *Multilevel thresholding for crop image segmentation based on recursive minimum cross entropy using a swarm-based technique* Comput. Electron. Agric. **203** 107488
- [9] Kumar A, Kumar A, Vishwakarma A and Lee H-N 2022 *An improved segmentation technique for multilevel thresholding of crop image using cuckoo search algorithm based on recursive minimum cross entropy* IET Signal Proc. **16** 630–49
- [10] Hao S, Zhou Y and Guo Y 2020 *A brief survey on semantic segmentation with deep learning* Neurocomputing **406** 302–21
- [11] Liu X, Deng Z and Yang Y 2019 *Recent progress in semantic image segmentation* Artif. Intell. Rev. **52** 1089–106
- [12] Guo Y, Liu Y, Georgiou T and Lew M S 2018 *A review of semantic segmentation using deep neural networks* Int. J. Multimed. Inf. Retr. **7** 87–93
- [13] Li Z and Chen J 2015 *Superpixel segmentation using linear spectral clustering 2015 IEEE Conf. on Computer Vision and Pattern Recognition (CVPR)* (Boston, MA: IEEE) 1356–63
- [14] Achanta R, Shaji A, Smith K, Lucchi A, Fua P and Süsstrunk S 2012 *SLIC superpixels compared to state-of-the-art superpixel methods IEEE Trans. Pattern Anal. Mach. Intell.* **34** 2274–81
- [15] Van Den Bergh M, Boix X, Roig G, De Capitani B and Van Gool L 2012 *SEEDS: superpixels extracted via energy-driven sampling Lecture Notes in Computer Science* (Berlin: Springer) vol 7578 13–26
- [16] Ban Z, Liu J and Cao L 2018 Superpixel segmentation using gaussian mixture model *IEEE Trans. Image Process.* **27** 4105–17
- [17] Otsu N 1979 *Threshold selection method from gray-level histograms IEEE Trans. Syst. Man Cybern.* **SMC-9** 62–6
- [18] Kohler R 1981 *A segmentation system based on thresholding Comput. Graph. Image Process.* **15** 319–38
- [19] Pare S, Kumar A, Bajaj V and Singh G K 2019 *A context sensitive multilevel thresholding using swarm based algorithms IEEE/CAA J. Autom. Sin.* **6** 1471–86
- [20] Cheng H D, Jiang X H, Sun Y and Wang J 2001 *Color image segmentation: advances and prospects Pattern Recognit.* **34** 2259–81
- [21] Bai X D, Cao Z G, Wang Y, Yu Z H, Zhang X F and Li C N 2013 Crop segmentation from images by morphology modeling in the CIE L*a*b* color space *Comput. Electron. Agric.* **99** 21–34
- [22] Marr D and Hildreth E 1980 *Theory of edge detection Proc. R Soc. Lond. B* **207** 187–217
- [23] Zhai L, Dong S and Ma H 2008 Recent methods and applications on image edge detection 2008 Int. Workshop on Education Technology and Training and 2008 Int. Workshop on Geoscience and Remote Sensing, ETT and GRS 2008 **1** 332–5
- [24] Ghosh S, Das N, Das I and Maulik U 2019 Understanding deep learning techniques for image segmentation *ACM Comput. Surv. (CSUR)* **52** 1–35
- [25] Yang T, Song J and Li L 2019 *A deep learning model integrating SK-TPCNN and random forests for brain tumor segmentation in MRI Biocybern. Biomed. Eng.* **39** 613–23
- [26] Li S, Fevens T, Krzyzak A and Li S 2006 *Automatic clinical image segmentation using pathological modeling, PCA and SVM Eng. Appl. Artif. Intell.* **19** 403–10
- [27] Yang H Y, Wang X Y, Wang Q Y and Zhang X J 2012 LS-SVM based image segmentation using color and texture information *J. Vis. Commun. Image Represent.* **23** 1095–112
- [28] Aja-Fernández S, Curiale A H and Vegas-Sánchez-Ferrero G 2015 *A local fuzzy thresholding methodology for multiregion image segmentation Knowl. Based Syst.* **83** 1–12
- [29] Jiao J, Wang X, Wei T and Zhang J 2023 *An adaptive fuzzy c-mean noise image segmentation algorithm combining local and regional information IEEE Trans. Fuzzy Syst.* **31** 2645–57

# IOP Publishing

# 使用Python进行图像处理

一种实用方法

Irshad Ahmad Ansari 和 Varun Bajaj

# 第4章

# 使用区域生长算法进行数字图像分割

Amin Sakhaei 和 Zahra Ghanbari

图像分割在图像处理中起着关键作用。随着人工智能（AI）及其各种算法在数字图像处理中的出现和普及，评估这些算法的准确性变得越来越重要。然而，手动分割是一项劳动密集型且耗时的任务，需要大量的专业知识和知识。为了缓解这些问题，通常使用一种称为“区域生长”的传统技术进行图像分割。区域生长是一种将像素或子区域合并成更大区域的方法，遵循特定的生长标准。

本研究旨在改进图像不同区域的分割。因此，对额外的图像进行了预处理，例如自适应处理，然后使用八邻域执行区域生长算法以生成新像素。最后，将不同的区域彼此分离。

### 4.1 引言

分割一直是数字图像处理中的主要问题和议题之一。此外，将图像分割成不同的部分被认为是计算机视觉的主要主题之一。因此，需要使用简单且结果可靠的方法，以便能够将更复杂算法的效果效率与之进行比较，这一点显得非常必要。图像分割应用于医学、自动驾驶汽车、物体检测、行人检测、卫星图像识别部分、识别任务（人脸、指纹等）、视频监控等多个领域。

图像分割算法主要分为两类：

- (1) **基于相似性：** 这些算法基于一个前提，即特定对象的强度值在其背景中是相似的。此类别中的技术包括基于直方图的方法，如K-means

### 4.2 图像分割的预处理方法

要使用区域生长算法，必须先对图像进行预处理。在某些情况下，预处理是相同的，例如转换为灰度图。然而，其他预处理则取决于拍摄条件，例如图像质量、颜色强度、图像质量等。

#### 4.2.1 转换为灰度图

实验结果表明，在灰度图像中进行分割比在RGB图像中更准确。以下是将图像转换为灰度图进行分割的原因。

- **简化：** 灰度图像仅由灰色阴影组成，通常表示为8位像素值，范围从0（代表黑色）到255（代表白色）。与包含红、绿、蓝三个颜色通道的RGB图像相比，这种表示简化了图像数据。每个通道使用8位，因此每个像素构成24位。通过将图像转换为灰度图，我们可以减少图像数据相关的存储和处理需求。
- **降低算法复杂度：** 许多图像处理算法是为处理灰度图像而设计的。与彩色图像相比，这些算法在应用于灰度图像时可以更简单、更快。灰度图像为各种图像处理任务（包括图像增强、分割和目标检测）提供了一个有效的起点。
- **保留关键图像信息：** 灰度转换在丢弃颜色信息的同时，保留了图像的基本信息。对于某些应用，例如医学、科学或技术目的的图像分析，颜色信息可能不相关或不必要。灰度图像可以有效地表示图像的强度或亮度信息，这通常对图像分析任务至关重要。
- **人类感知：** 灰度图像常用于专注于人类感知的应用中，例如医学成像或艺术摄影。灰度图像可以在没有颜色干扰的情况下传达重要信息或唤起特定情感，使其在特定情境下非常有效。

由于其简单性、效率、兼容性以及对特定图像分析任务的适用性，灰度转换在图像处理中被广泛使用。它是一种简化和处理图像数据的有价值技术，在各个领域都有广泛的应用[2, 3]。

#### 4.2.2 调整大小

在某些情况下，记录的图像具有相当大的长度和宽度，增加了计算量。因此，应将图像尺寸减小到所需水平。

#### 4.2.3 直方图均衡化

许多研究人员肯定，直方图均衡化是调整图像对比度和亮度的直接方法。这种调整是通过在整个图像的动态范围内重新分配像素强度值来实现的。直方图均衡化的主要目标是扩展图像的强度级别，以利用所有可能的强度范围。这种扩展会产生一个视觉外观和细节特征得到增强的图像[4]。

直方图均衡化通过使用转换函数将图像的原始强度值映射到新值来操作。该函数由图像原始直方图的累积分布函数（CDF）决定。CDF表示像素强度小于或等于图像中某个级别的累积概率。

直方图均衡化的过程如下：

1. 计算直方图的累积分布函数（CDF）。
2. 将CDF归一化以覆盖完整的强度范围（在8位图像中为0–255）。
3. 使用CDF传递函数生成新的强度值。
4. 使用新的强度值生成图像（结果如图4.1所示）。

直方图均衡化是图像处理中一种简单且常用的方法。它增强了对比度不均匀或对比度低的图像的对比度，包括那些区域过暗或过亮的图像。然而，它并不总是能产生最佳结果，因为它有时也会增强噪声并导致过度增强。直方图均衡化的各种变体，如自适应直方图均衡化，可以帮助克服一些基本限制[2]。

![](img/46264a05a534b6eda30404030d74db15_108_0.png)

#### 4.2.4 边缘检测

边缘检测是图像处理中的一项基本技术，涉及定位和强调图像中物体或区域的边缘或边界。它是各种计算机视觉和图像分析任务（如目标识别、图像分割和特征提取）的初步步骤。

在图像中，边缘的特征是强度快速过渡或不连续的区域，其中强度值发生突变。边缘检测算法旨在识别这些强度的快速变化，这些变化通常代表图像中的物体边界、线条、角点或其他结构元素。

边缘检测算法通常在灰度图像上运行，但也可以在将彩色图像转换为灰度图后进行调整。图像处理使用多种著名的边缘检测技术，例如：

1. **Sobel算子：** Sobel算子是一种常用的基于梯度的边缘检测技术，它使用一组卷积核（通常是水平和垂直方向）计算每个像素的图像强度梯度。边缘的强度由梯度的大小表示，而其方向由梯度的方向指示。它可以表示为 $\begin{bmatrix} w_{11} & w_{12} & w_{13} \\ w_{21} & w_{22} & w_{23} \\ w_{31} & w_{32} & w_{33} \end{bmatrix}$，其中我们有：

$s_x = \frac{\partial f}{\partial x} = (w_{31} + 2w_{32} + w_{33}) - (w_{11} + 2w_{12} + w_{13})$ (4.1)

$s_y = \frac{\partial f}{\partial y} = (w_{13} + 2w_{23} + w_{33}) - (w_{11} + 2w_{21} + w_{31})$ (4.2)

$M(x, y) \approx |(w_{31} + 2w_{32} + w_{33}) - (w_{11} + 2w_{12} + w_{13})| + |(w_{13} + 2w_{23} + w_{33}) - (w_{11} + 2w_{21} + w_{31})|$ (4.3)

2. **Canny边缘检测器：** Canny边缘检测器以其准确可靠的结果而闻名，是一种流行的边缘检测算法。它利用一个多阶段过程，包括高斯平滑、梯度计算、非极大值抑制和滞后阈值处理。该过程有助于在最小化误报和漏报的同时检测边缘。该方法如图4.2所示。

![](img/46264a05a534b6eda30404030d74db15_109_0.png)

3. **Roberts算子：** Roberts算子是另一种基于梯度的边缘检测技术，它使用一对简单的2 × 2卷积核来计算对角线方向的梯度。它计算简单，但在某些情况下可能不如其他方法准确。

$$\begin{bmatrix} w_{11} & w_{12} \\ w_{21} & w_{22} \end{bmatrix}$$

$$s_x = w_{22} - w_{11}$$

这个计算出的平均值。应用的图像平滑程度由该邻域或窗口的大小控制，通常称为核大小。

各种图像处理任务，如图像去噪和图像增强，通常采用平滑滤波器。这些滤波器有助于减弱噪声或微小图像不一致性的影响，同时也能柔化尖锐的边缘和精细的细节。不同的数学运算，如卷积或平均，可用于应用平滑滤波器，而所使用的核类型——例如高斯核、中值核或均值核——则由具体应用和所需的平滑程度决定。选择合适的平滑滤波器取决于图像特性和手头的特定图像处理任务。

**平均（盒式滤波器）：** 盒式滤波器通常被称为“最近邻”滤波器，其功能是选择窗口内最接近像素的值并将其赋给输出像素。该滤波器用作低通滤波器，以降低图像分辨率同时保留其整体结构。盒式滤波器通常通过将图像划分为不重叠的矩形区域（称为块或瓦片）来应用，并根据具体应用，将每个块内的像素替换为平均值或最近像素的值。

盒式滤波器是一种简单快速的滤波器，因为它不需要任何复杂的数学运算或核权重。然而，它可能导致精细细节的丢失并引入混叠伪影，尤其是在对具有高频内容的图像进行下采样时。因此，当需要更好的图像质量时，通常使用其他更先进的技术，如双线性或双三次插值进行图像下采样。选择合适的滤波器和图像下采样方法取决于具体应用和所需的图像质量水平。

$$\frac{1}{n} \times \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}$$

选择合适的滤波器和核大小应基于具体的图像处理任务和所需的平滑程度 [2]。

示例：

$$\begin{bmatrix} 136 & 209 & 242 & 16 & 128 \\ 196 & 64 & 233 & 189 & 4 \\ 50 & 226 & 35 & 52 & 177 \\ 142 & 2 & 27 & 138 & 119 \\ 66 & 102 & 147 & 58 & 9 \end{bmatrix} \times \left( \frac{1}{9} \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix} \right) = \begin{bmatrix} x & x & x & x & x \\ x & 145 & x & x & x \\ x & x & x & x & x \\ x & x & x & x & x \\ x & x & x & x & x \end{bmatrix}$$

$$\frac{38}{9} + \frac{136}{9} + \frac{209}{9} + \frac{134}{9} + \frac{196}{9} + \frac{64}{9} + \frac{252}{9} + \frac{50}{9} + \frac{226}{9} = 145$$

#### 4.2.6 零填充

零填充是在图像处理和其他信号处理应用中采用的一种技术。它旨在通过在其边界添加零（值为零的像素或样本）来扩展图像或信号的维度。这样做是为了创建一个与原始图像具有相同空间维度但带有额外“填充”或“边框”零的更大图像或信号。

零填充通常用于涉及滤波或卷积的图像处理操作中，例如边缘检测、图像锐化或图像模糊。当对图像应用滤波器或卷积操作时，滤波器通常通过计算以每个像素为中心的邻域或窗口内像素值的加权和，在图像上“滑动”或“卷积”。零填充允许滤波器也应用于图像边缘的像素，通过用零扩展图像，使滤波器能够完全覆盖整个图像，包括其边缘。

零填充的主要目的是防止在滤波或卷积过程中图像边缘的信息丢失。当不使用填充时，滤波器仅覆盖位于图像中心的一部分像素。因此，生成的输出图像将比输入图像小。这种差异会在图像边缘引入伪影和失真，因为滤波器权重可能无法完全应用于边缘像素。结果可能导致输出不完整或不准确。零填充通过在图像边缘提供额外信息来帮助缓解这些问题，允许滤波器更准确地应用于整个图像。

![](img/46264a05a534b6eda30404030d74db15_112_0.png)

### 4.3 图像分割方法

图像分割涉及将图像划分为具有连贯性和相关性的不同且有意义的区域或片段的任务。有几种不同的图像分割方法，每种方法都有其优点、局限性和应用领域。一些常见的图像分割方法包括：

- **阈值法：** 阈值法是一种简单且广泛使用的图像分割方法。它涉及设置一个阈值，并根据像素或区域相对于该阈值的强度值对其进行分类。强度值超过指定阈值的像素或区域被归类为一个片段，而低于阈值的则被归类为另一个片段。当感兴趣的对象与背景具有明显不同的强度值时，阈值法是有效的。

- **基于边缘的方法：** 基于边缘的方法依赖于识别强度值的突然变化，这表明图像中不同区域之间存在边界或边缘。流行的边缘检测技术包括 Sobel、Canny 和 Roberts 算子。一旦检测到边缘，就可以进行额外的处理步骤来连接或细化边缘，最终形成连贯的区域。

- **基于区域的方法：** 基于区域的方法包括将具有相似特征（如强度值、颜色、纹理或其他图像属性）的像素或区域分组的任务。这些方法通常从一个种子区域开始，并通过合并满足特定标准或规则的相邻像素或区域来逐步扩展。基于区域方法的突出例子包括区域生长、区域合并和分水岭分割。

- **聚类方法：** 聚类方法用于根据像素或区域在特征空间中的相似性对其进行分组。常见的聚类技术包括 k-means 聚类、模糊 c-means 聚类和层次聚类。这些方法适用于无监督图像分割，其中片段或区域的数量不是预先确定的。

- **基于机器学习的方法：** 基于机器学习的方法利用算法和模型，通过从带标签的训练图像集中学习来完成分割任务。例子包括监督方法，如支持向量机（SVM）和卷积神经网络（CNN）。这些方法表现出高准确性，并能有效处理复杂的图像分割任务。

- **基于图的方法：** 基于图的方法将图像表示为一个图，其中像素或区域是节点，边表示相邻像素或区域之间的关系或连接。基于图的方法使用图论概念和算法，如最小生成树、归一化割和随机游走，将图像分割成区域。

- **主动轮廓模型：** 主动轮廓模型，也称为蛇模型，是基于能量的方法，使用可变形曲线或轮廓来表示对象边界。轮廓随时间演变，以最小化一个基于图像特征（如强度梯度或区域统计）定义的能量函数。主动轮廓模型通常用于对象提取或边界细化任务。

上述方法代表了图像处理和计算机视觉领域内图像分割技术的一部分选择。然而，这些仅是几个示例，因为还有许多其他方法可用。选择合适的方法取决于具体的

### 4.4 所提出的方法

**区域生长**是图像处理领域中一种广泛使用的图像分割算法。其目的是将具有相似特征（如强度值、颜色、纹理或其他图像属性）的像素或区域组合在一起。该算法属于基于区域的图像分割范畴，旨在将图像划分为具有共同属性的区域或感兴趣区域（ROIs）。

区域生长算法从选择一个初始的“种子”像素或区域开始。然后，通过迭代步骤，逐步将满足特定标准或预定义规则的相邻像素或区域纳入，从而扩展该区域。区域生长的标准可能因具体应用和分割区域的期望特性而异。例如，在一个基本的基于强度的区域生长算法中，强度值相对于种子像素或区域落在一定范围内的像素或区域会被包含在扩展区域内。区域生长过程持续进行，直到没有更多满足标准的像素或区域可以添加，或者达到预定义的停止条件。

区域生长算法在各种图像处理任务中都有应用，包括物体或特征检测、图像分割和图像分析。它们对于分割具有均匀属性的区域特别有用，例如具有相似强度值或相似纹理模式的区域。区域生长算法相对易于实现，并且可以应用于灰度图像和彩色图像。然而，它们可能对种子像素或区域的选择以及区域生长的标准比较敏感，这可能需要仔细调整才能达到预期的结果。此外，根据图像特性和所使用的具体算法，区域生长算法可能会出现过度分割或分割不足等问题。因此，在使用区域生长算法进行图像处理任务时，正确理解图像属性和仔细选择参数非常重要 [2, 3]。

$$在 8 - 位图像中：\begin{cases} 0 & \text{如果种子与像素之间的绝对差值} \leqslant 阈值 \ 255 & \text{否则} \end{cases} \quad (4.10)$$

这是我们所提出算法步骤的可视化表示，如图 4.3 所示。

使用 Python 进行图像处理

![](img/46264a05a534b6eda30404030d74db15_115_0.png)

**图 4.3.** 所提算法流程图。

#### 4.4.1 预处理 Python 代码（调整大小和直方图均衡化）

本节将详细解释区域生长算法的 Python 代码。四张图像通过点击该部分选择的种子进行分割，分割出所需区域，最后观察结果。在大多数情况下，所有图像的代码部分都是相同的。如有不同之处，将会注明。

##### 4.4.1.1 将图像转换为灰度图

```python
# Load the required libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the images into system memory
image_data_1 = cv2.imread("1.jpeg")
image_data_2 = cv2.imread("2.jpg")
image_data_3 = cv2.imread("3.jpg")
image_data_4 = cv2.imread("4.jpg")

# Converting to RGB
image_data_1 = cv2.cvtColor(image_data_1, cv2.COLOR_BGR2RGB)
image_data_2 = cv2.cvtColor(image_data_2, cv2.COLOR_BGR2RGB)
image_data_3 = cv2.cvtColor(image_data_3, cv2.COLOR_BGR2RGB)
image_data_4 = cv2.cvtColor(image_data_4, cv2.COLOR_BGR2RGB)

# Converting to grayscale
image_data_1_gray = cv2.cvtColor(image_data_1, cv2.COLOR_BGR2GRAY)
image_data_2_gray = cv2.cvtColor(image_data_2, cv2.COLOR_BGR2GRAY)
image_data_3_gray = cv2.cvtColor(image_data_3, cv2.COLOR_BGR2GRAY)
image_data_4_gray = cv2.cvtColor(image_data_4, cv2.COLOR_BGR2GRAY)

# Plot original and grayscale images
plt.figure()

ax_s = plt.subplot(2, 4, 1)
ax_s.set_title('House')
ax_s.imshow(image_data_1)
ax_s.axis('off')
ax_s = plt.subplot(2, 4, 2)
ax_s.set_title('Egg')
ax_s.imshow(image_data_2)
ax_s.axis('off')
ax_s = plt.subplot(2, 4, 3)
ax_s.set_title('Flower')
ax_s.imshow(image_data_3)
ax_s.axis('off')
ax_s = plt.subplot(2, 4, 4)
ax_s.set_title('Snake')
ax_s.imshow(image_data_4)
ax_s.axis('off')

ax_s = plt.subplot(2, 4, 5)
ax_s.imshow(image_data_1_gray, cmap='gray', vmin=0, vmax=255)
ax_s.axis('off')
ax_s = plt.subplot(2, 4, 6)
ax_s.imshow(image_data_2_gray, cmap='gray', vmin=0, vmax=255)
ax_s.axis('off')
ax_s = plt.subplot(2, 4, 7)
ax_s.imshow(image_data_3_gray, cmap='gray', vmin=0, vmax=255)
ax_s.axis('off')
```

使用 Python 进行图像处理

![](img/46264a05a534b6eda30404030d74db15_117_0.png)

![](img/46264a05a534b6eda30404030d74db15_117_1.png)

```python
ax_s = plt.subplot(2, 4, 8)
ax_s.imshow(image_data_4_gray, cmap='gray', vmin=0, vmax=255)
ax_s.axis('off')
# For display figures (It is usually placed at the end of the code, but it
# is placed in this section so that there is no problem in the implementation
# of each section)
plt.show()
```

上述代码的输出如图 4.4 所示。

##### 4.4.1.2 图像尺寸

```python
# Print dimensions
print(image_data_1_gray.shape)
print(image_data_2_gray.shape)
print(image_data_3_gray.shape)
print(image_data_4_gray.shape)
```

上述代码的输出如图 4.5(a) 所示。因此，蛇的图像（image_data_4_gray）需要调整大小。

##### 4.4.1.3 调整大小

```python
# Resizing snake image
# Dimension reduction
scale = 6  # Percent of original size
width = int(image_data_4_gray.shape[1] / scale)
height = int(image_data_4_gray.shape[0] / scale)
dim = (width, height)

# Resize Image
image_data_4_resized = cv2.resize(image_data_4_gray, dim,
                                  interpolation=cv2.INTER_AREA)
print(image_data_4_resized.shape)
```

上述代码的输出如图 4.5(b) 所示。

##### 4.4.1.4 直方图

```python
# Plot images histogram
plt.figure()

ax_s = plt.subplot(2, 2, 1)
ax_s.hist(image_data_1_gray.ravel(), bins=256, range=(0, 255))
ax_s.set_title('House')
ax_s.axes.get_yaxis().set_visible(False)
ax_s = plt.subplot(2, 2, 2)
ax_s.hist(image_data_2_gray.ravel(), bins=256, range=(0, 255))
ax_s.set_title('Egg')
ax_s.axes.get_yaxis().set_visible(False)
ax_s = plt.subplot(2, 2, 3)
ax_s.hist(image_data_3_gray.ravel(), bins=256, range=(0, 255))
ax_s.set_title('Flower')
ax_s.axes.get_yaxis().set_visible(False)
ax_s = plt.subplot(2, 2, 4)
ax_s.hist(image_data_4_resized.ravel(), bins=256, range=(0, 255))
ax_s.set_title('Snake')
ax_s.axes.get_yaxis().set_visible(False)

# Add space between subplots
plt.subplots_adjust(left=0.1, bottom=0.1, right=0.7, top=0.7, wspace=0.5,
                    hspace=0.5)
plt.show()
```

上述代码的输出如图 4.6 所示。如图 4.4 所示，蛇的图像（image_data_4_resized）与标准直方图毫无相似之处。因此，有必要执行直方图均衡化。

![](img/46264a05a534b6eda30404030d74db15_118_0.png)

##### 4.4.1.5 直方图均衡化

```python
# Vectorize Histogram
def vhistogram(x):
    dicts = {}
    v = np.zeros(256)
    for p in range(x.shape[0]):
        for q in range(x.shape[1]):
            v[x[p, q]] = v[x[p, q]]+1
            dicts[x[p, q]] = v[x[p, q]]
    return v, dicts

# Cumulative distribution function (CDF) calculator
def cdf_func(c, dicts):
    for p in range(255):
        c[p] = c[p] + c[p-1]
        dicts[p] = c[p]
    return c, dicts

# Function to normalize CDF
def normalize(image_data):
    l = 256
    m, n = image_data.shape
    vhisto, dicts = vhistogram(image_data)
    cdf, dicts = cdf_func(vhisto, dicts)
    h = np.zeros(l)
    for p in range(l-1):
        h[p] = ((cdf[i]-cdf.min())/((m*n)-cdf.min()))*(l-1)



        h[p] = h[p].astype('uint8')
        dicts[p] = h[p]
    for p in range(m):
        for q in range(n):
            image_data[p, q] = dicts.get((image_data[p, q]))
    return image_data

image_data_4_copy = image_data_4_resized.copy()
image_data_4_HE= normalize(image_data_4_copy)

# Plot results
plt.figure()

ax_s = plt.subplot(2, 2, 1)
ax_s.set_title('Snake')
ax_s.imshow(image_data_4_resized, cmap='gray', vmin=0, vmax=255)
ax_s.axis('off')
ax_s = plt.subplot(2, 2, 2)
ax_s.set_title('Snake Improved Contrast')
ax_s.imshow(image_data_4_HE, cmap='gray', vmin=0, vmax=255)
ax_s.axis('off')
ax_s = plt.subplot(2, 2, 3)
ax_s.hist(image_data_4_resized.ravel(), bins=256, range=(0, 255))
ax_s.set_title('Histogram')
ax_s.axes.get_yaxis().set_visible(False)
ax_s = plt.subplot(2, 2, 4)
ax_s.hist(image_data_4_HE.ravel(), bins=256)
ax_s.set_title('Equalized Histogram')
ax_s.axes.get_yaxis().set_visible(False)

cv2.imwrite('4_Equalized_Histogram.jpg', image_data_4_HE)

plt.show()
```

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_120_0.png)

![](img/46264a05a534b6eda30404030d74db15_120_1.png)

![](img/46264a05a534b6eda30404030d74db15_120_2.png)

![](img/46264a05a534b6eda30404030d74db15_120_3.png)

图4.7. 直方图均衡化（蛇）。

首先，我们计算图像的丰度向量。随后，利用累积分布函数（CDF），我们推导出体积分布函数。最后，我们通过遍历每个强度值，将最终解从0映射到255。归一化频率向量的转换过程如下：在第一个函数中，我们定义了一个包含图像像素强度及其频率的字典。在CDF函数中，我们将丰度转换为每个强度的体积分布，并用图像的新强度值替换它。最后，我们使用一个循环来生成具有更新强度值的图像。上述代码的输出如图4.7所示。

#### 4.4.2 预处理Python代码（边缘检测与模糊化）

##### 4.4.2.1 边缘检测

```python
# Load the image into system memory
image_data = plt.imread('1.jpg', 0)

# Edge detection
# Define filters for detecting vertical and horizontal edges
vert_filter = [[-1, -2, -1], [0, 0, 0], [1, 2, 1]]
horiz_filter = [[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]]

# Initialize the edges image
edges = image_data.copy()

# Loop over all pixels in the image
for p in range(3, image_data.shape[0] - 2):
    for q in range(3, image_data.shape[1] - 2):
        
        # Extract a 3x3 patch of pixels centered at the current pixel
        patch = image_data[p - 1:p + 2, q - 1:q + 2, 0]
        
        # Compute edge scores using the vertical and horizontal filters
        vert_score = np.sum(patch * vert_filter) / 4
        horiz_score = np.sum(patch * horiz_filter) / 4
        
        # Combine the vertical and horizontal scores into a total edge score
        score = np.sqrt(vert_score ** 2 + horiz_score ** 2)
        
        # Insert the edge score into the output image
        edges[p, q] = [score] * 3

plt.figure()
plt.imshow(edges, cmap='gray', vmin=0, vmax=255)
plt.axis('off')
```

![](img/46264a05a534b6eda30404030d74db15_121_0.png)

![](img/46264a05a534b6eda30404030d74db15_121_1.png)

![](img/46264a05a534b6eda30404030d74db15_121_2.png)

![](img/46264a05a534b6eda30404030d74db15_121_3.png)

图4.8. 直方图均衡化（房屋）。

![](img/46264a05a534b6eda30404030d74db15_121_4.png)

图4.9. (a) 边缘检测图像。(b) 模糊化图像。

此代码使用垂直和水平滤波器对灰度图像执行边缘检测。它遍历图像中的每个像素，提取以当前像素为中心的局部3×3像素块，并应用滤波器计算垂直和水平边缘得分。这些得分使用欧几里得距离公式组合，得到总边缘得分，然后将其作为表示原始图像中边缘强度的灰度值存储在新的“边缘图像”中。上述代码的输出如图4.8(a)所示。同样的过程也应应用于另外两张图像（鸡蛋和花朵）。为简便起见，结果分别显示在图4.9(a)和图4.10(a)中。

Sobel垂直滤波器：$\begin{bmatrix} -1 & -2 & -1 \\ 0 & 0 & 0 \\ 1 & 2 & 1 \end{bmatrix}$，Sobel水平滤波器：$\begin{bmatrix} -1 & 0 & 1 \\ -2 & 0 & 2 \\ -1 & 0 & 1 \end{bmatrix}$ [7]

4-16

![](img/46264a05a534b6eda30404030d74db15_122_0.png)

**图4.10.** (a) 边缘检测图像。(b) 模糊化图像。

##### 4.4.2.2 图像模糊化

```python
# Define a kernel for blurring
kernel = np.ones((4, 4), np.float32) / 50

# Apply the filter2D function to perform convolution and blur the edges image
dst = cv2.filter2D(edges_image_data, -1, kernel)

plt.figure()
plt.imshow(dst, cmap='gray', vmin=0, vmax=255)
plt.axis('off')

cv2.imwrite('PreProcessed.jpg', dst)

plt.show()
```

此代码使用4×4的核对边缘图像（'edges_image_data_1'）进行模糊化，并使用Matplotlib显示生成的模糊图像。'cv2.filter2D()'函数用于应用核进行模糊化，模糊后的图像被转换为无符号整数数据类型。

用于模糊鸡蛋和花朵图像的核如下：

$$Egg: \frac{1}{25} \times \begin{bmatrix} 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \end{bmatrix}$$

$$Flower: \frac{1}{25} \times \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix} [7]$$

这些值是通过经验获得的。上述代码的输出如图4.8(b)、4.9(b)和4.10(b)所示。

#### 4.4.3 区域生长Python代码

##### 4.4.3.1 区域生长算法

```python
# Load the image into the system memory
image = cv2.imread('PreProcessed.jpg', 0)

# Variable to count the number of clicks
click_count = 0

# Region Growing Function
def segment(event, x, y, flags, params):
    # Define global variables
    global new_pixels, new_image_data, image_data, seed_intensity, click_count

    image_data = image.copy()

    # Zero padding
    image_data = cv2.copyMakeBorder(image_data, 1, 1, 1, 1, cv2.BORDER_CONSTANT, None, value=0)

    # To prevent overflow
    image_data = np.int64(image_data)

    ix, iy = y, x

    # Define the array to use later
    new_pixels = np.zeros_like(image_data)
    ze = np.zeros_like(image_data)
    final_image_data = np.zeros_like(image)

    if event == cv2.EVENT_LBUTTONDOWN:
        click_count += 1

        seed_intensity = image_data[ix, iy]

        new_pixels[ix, iy] = 255

        new_image_data = new_pixels.copy()

        # resetting to save the 8-neighborhood new pixels
        new_pixels = np.zeros_like(image_data)
        new_pixels[ix, iy] = 255

        # Region-growing segmentation
        while not np.array_equal(ze, new_image_data):

            ze = new_image_data.copy()
            for p in range(1, image_data.shape[0] - 1):
                for q in range(1, image_data.shape[1] - 1):

                    if new_pixels[p, q] == 255:
                        if abs(image_data[p - 1, q] - seed_intensity) < 11 and new_image_data[p - 1, q] != 255:
                            new_pixels[p - 1, q] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p - 1, q] = 255

                        if abs(image_data[p + 1, q] - seed_intensity) < 11 and new_image_data[p + 1, q] != 255:
                            new_pixels[p + 1, q] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p + 1, q] = 255

                        if abs(image_data[p, q - 1] - seed_intensity) < 11 and new_image_data[p, q - 1] != 255:
                            new_pixels[p, q - 1] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p, q - 1] = 255

                        if abs(image_data[p, q + 1] - seed_intensity) < 11 and new_image_data[p, q + 1] != 255:
                            new_pixels[p, q + 1] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p, q + 1] = 255

                        if abs(image_data[p - 1, q - 1] - seed_intensity) < 11 and new_image_data[p - 1, q - 1] != 255:
                            new_pixels[p - 1, q - 1] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p - 1, q - 1] = 255

                        if abs(image_data[p + 1, q + 1] - seed_intensity) < 11 and new_image_data[p + 1, q + 1] != 255:
                            new_pixels[p + 1, q + 1] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p + 1, q + 1] = 255

                        if abs(image_data[p - 1, q + 1] - seed_intensity) < 11 and new_image_data[p - 1, q + 1] != 255:
                            new_pixels[p - 1, q + 1] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p - 1, q + 1] = 255

                        if abs(image_data[p + 1, q - 1] - seed_intensity) < 11 and new_image_data[p + 1, q - 1] != 255:
                            new_pixels[p + 1, q - 1] = 255
                            new_pixels[p, q] = 0
                            new_image_data[p + 1, q - 1] = 255

    # Returning the image to uint8
    new_image_data = new_image_data.astype(np.uint8)

    # Remove zero padding
    for p in range(0, image_data.shape[0] - 2):
        for q in range(1, image_data.shape[1] - 2):
            final_image_data[p, q] = new_image_data[p + 1, q + 1]

    if (click_count == 1):
        final_image_data_1 = np.zeros_like(final_image_data)
        final_image_data_1 = final_image_data
        cv2.imwrite('Segmented_1.jpg', final_image_data_1)
    if (click_count == 2):
        final_image_data_2 = np.zeros_like(final_image_data)
        final_image_data_2 = final_image_data
        cv2.imwrite('Segmented_2.jpg', final_image_data_2)

    cv2.imshow('Segmented Image', final_image_data)
    cv2.waitKey(0)

    cv2.namedWindow(winname='Image')
```

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_125_0.png)

**图 4.11.** 蛇形图像的处理结果。

![](img/46264a05a534b6eda30404030d74db15_125_1.png)

**图 4.12.** 房屋图像的处理结果。

```python
cv2.setMouseCallback('Image', segment)

while True:
    cv2.imshow('Image', image)
    if cv2.waitKey(10) & 0xFF == 27:
        break

cv2.destroyAllWindows()
```

该代码使用Python中的OpenCV2对图像执行区域生长分割。它为图像窗口的鼠标事件定义了一个名为‘segment’的回调函数。当点击鼠标左键时，该函数会捕获被点击像素的强度值，初始化用于区域生长的数组，并启动区域生长过程。它遍历图像像素，检查强度差异，并将相似的像素添加到分割区域中。分割后的区域在OpenCV2窗口中显示，结果被存储。该代码还包含一个循环，用于在按下ESC键之前持续显示原始图像。

本节结束了对蛇形和房屋两张图像的编码。上述代码的最终输出如图4.11和图4.12所示。

但剩余的两张图像需要合并，因为它们包含两个独立的部分。

#### 4.4.4 合并Python代码

##### 4.4.4.1 合并结果

```python
# Load the images into system memory
image_data_s1 = cv2.imread('Segmented_1.jpg', 0)
image_data_s2 = cv2.imread('Segmented_2.jpg', 0)

# Define the array to use later
image_data_final = np.zeros_like(image_data_s1)

# Loop for Combine 2 image
for p in range(image_data_s1.shape[0]):
    for q in range(image_data_s1.shape[1]):
        if (image_data_s1[p, q] > 100):
            image_data_final[p, q] = 255
        elif (image_data_s2[p, q] > 100):
            image_data_final[p, q] = 255

plt.imshow(image_data_final, cmap='gray', vmin=0, vmax=255)
plt.axis('off')
plt.show()
```

该代码使用OpenCV2加载两张灰度图像（‘Segmented_1.jpg’和‘Segmented_2.jpg’），初始化一个数组‘image_data_final’来存储合并结果，遍历图像的每个像素，检查强度值，并根据特定条件将它们合并到‘image_data_final’中。最后，它使用Matplotlib以灰度颜色图显示合并后的图像，并且不显示坐标轴刻度。上述代码的最终输出如图4.13和图4.14所示。

![](img/46264a05a534b6eda30404030d74db15_126_0.png)

**图 4.13.** 鸡蛋图像的处理结果。

![](img/46264a05a534b6eda30404030d74db15_127_0.png)

**图 4.14.** 花朵图像的处理结果。

### 4.5 结论

所提出的方法是一种快速且精度尚可的方法，但其精度在很大程度上依赖于选择正确的起始点（鼠标点击）和了解所需区域（用户控制），如图4.15所示。该图突出了选择不合适的种子点所带来的后果。

基于AI的算法（机器学习）也能以更高的精度完成相同的任务，但它们需要更复杂的计算。

在标注医学图像时，需要经验丰富的专业人士的专长。然而，由于时间限制和疲劳等限制，传统的标注方法可能会引入错误。作为一种解决方案，所提出的算法可用于初始标注和不需要高精度的任务。此外，该算法利用了边缘检测和直方图均衡化等先进技术进行输入预处理，通过应用局部滤波器和进行调整来增强其可靠性。这使得算法在预处理阶段能够提供更准确和可靠的结果，从而在各种医学成像应用中带来改进的结果和更大的可用性。

该算法可以分离MRI图像中大脑的不同区域，包括黑质和灰质，可用于诊断痴呆等疾病。

所提出的算法以实际方式应用，旨在改进经典的图像处理方法及其组合。

为了增强所提出算法在边缘检测部分的性能并获得更清晰的边缘，建议探索替代方法作为替代方案。这些替代方法可以用来替代当前的方法。

![](img/46264a05a534b6eda30404030d74db15_128_0.png)

**图 4.15.** 选择错误种子点的结果。

## 致谢

我要向Hamed Azarnoush博士表示诚挚的感谢，感谢他在2020年秋季学期对我理解数字图像处理方面的宝贵贡献。他的热情、专业知识和对学生的奉献极大地影响了我在这个领域的知识和技能。

## 参考文献

- [1] Kaur D and Kaur Y 2014 Various image segmentation techniques: a review *Int. J. Comput. Sci. Mob. Comput.* 3 809–14
- [2] Gonzalez R C and Woods R E 2018 *Digital Image Processing* 4th edn (London: Pearson)
- [3] Sonka M, Hlavac V and Boyle R 2015 *Image Processing, Analysis, and Machine Vision* 4th edn (Boston, MA: Cengage Learning)
- [4] Mustafa W A and Abdul Kader M M M 2018 A review of histogram equalization techniques in image enhancement application *J. Phys.: Conf. Ser.* **1019** 012026
- [5] Abdelgawad H M, Safar M and Wahba A M 2015 High Level Synthesis of Canny Edge Detection Algorithm on Zynq Platform *Int. J. Comput. Electr. Autom. Control Inf. Eng.* 9 148–52
- [6] Canny J 1986 A computational approach to edge detection *IEEE Trans. Pattern Anal. Mach. Intell.* 8 679–98
- [7] Arbelaez P, Maire M, Fowlkes C and Malik J 2011 Contour detection and hierarchical image segmentation *IEEE Trans. Pattern Anal. Mach. Intell.* **33** 898–916
- [8] Camilus K S and Govindan V K 2012 A review on graph based segmentation *Int. J. Image Graph. Signal Process.* 4 1–13
- [9] Pal N R and Pal S K 1993 A review on image segmentation techniques *Pattern Recognit.* 26 1277–94

IOP Publishing

# 使用Python进行图像处理

一种实用方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第5章

## OCT图像中的视网膜层分割

P V Sudeep, V R Deepthi 和 G Sreelekha

光学相干断层扫描（OCT）是一种重要的诊断工具，它能提供视网膜的高分辨率横截面视图。它能够识别和评估不同的视网膜异常，如年龄相关性黄斑变性、青光眼和糖尿病视网膜病变。通过评估不同视网膜层、视神经和液体积聚的厚度，在早期发现此类异常可以实现及时的治疗和管理。在进行定量形状分析之前，需要准确地分割视网膜层。在文献中，提出了不同的基于规则和基于学习的方法用于视网膜层分割。特别是深度学习方法，已被证明在从大型数据集中自动学习分割规则方面非常有效。在本章中，我们讨论了视网膜层分割的原理，并详细阐述了用于OCT图像中视网膜层分割的深度学习方法的设计周期。为了说明设计周期，我们选择了U-Net模型，并介绍了其用于OCT视网膜层分割的Python实现。在实验中，使用了Duke Cyst DME数据集来训练模型。我们还对测试数据集上的实验结果进行了定性和定量评估。

### 5.1 引言

眼睛是人体复杂性的一个非凡例子，每个部分协同工作，将光线转化为大脑可以解读的有意义信息[1]。人类眼睛具有非凡的能力，可以捕获、修改并将光线转化为只有大脑才能解码的化学信息。

为了到达虹膜和瞳孔，光线必须首先通过角膜，角膜会使其弯曲并导致其在眼睛内部会聚。虹膜通过根据光线的数量和质量调整瞳孔大小来控制进入眼睛的光线量。光线通过瞳孔后到达晶状体，晶状体可以在辅助肌肉的帮助下改变其形状，以便聚焦不同距离的物体。

调节过程。此外，晶状体在将图像投射到视网膜之前，会增强已经清晰的角膜图像。视网膜通过感光细胞和色素上皮细胞接收光线。这些感光细胞的感光色素分子吸收光线，从而引发电信号变化。当光能转化为电脉冲时，会触发一系列信号，这些信号通过视网膜中的神经元传递至视神经，最终到达大脑。

人眼的视网膜在让我们感知图像方面起着至关重要的作用，因为进入眼睛的光线正是在这里被处理并转化为大脑能够解读的神经信号。没有视网膜，观察者将无法感知任何图像。视网膜是负责感知和处理光信息、从而产生视觉的关键神经结构。它由具有特定功能的多个层次组成。视网膜的外层包含视杆细胞和视锥细胞，它们将光信号转化为动作电位。这些信号随后通过双极神经元传递到内层的神经节细胞。神经节细胞的轴突形成视神经，将神经信号传递到大脑进行解读。视网膜还包括视网膜色素上皮层、感光细胞层、外核层、外丛状层、内核层、神经节细胞层、神经纤维层和内界膜。每一层都在神经信号的局部处理中发挥作用，从而实现对视觉刺激的识别和解读。

为了改善视网膜疾病的评估、治疗和管理，需要高质量的视网膜成像[2]。光学相干断层扫描设备能够生成人体眼部组织的高分辨率横截面图像，对于评估与视网膜相关的各种疾病非常有价值。与超声成像相比，OCT利用的是光而非声音，因此其图像具有更高的轴向分辨率。OCT基于光纤技术，可以与多种医疗设备结合使用。

许多眼部相关异常，如青光眼[3]、年龄相关性黄斑变性[4]、糖尿病相关视网膜病变[5]等，都可以通过OCT分析进行诊断和管理[6]。OCT特征对于分析黄斑疾病非常有用，例如视网膜色素上皮脱离、脉络膜成像、中心性浆液性脉络膜视网膜病变以及脉络膜和视网膜肿瘤[7]。通过分析不同视网膜层、视神经和液体积聚的厚度，可以在早期阶段诊断各种疾病状况。自动化的视网膜层分割可以使这种早期诊断变得更加容易。诸如分割之类的自动图像分析方法为临床医生和研究人员提供了定量信息，辅助他们进行决策。尽管大多数商用OCT设备都提供自动层分析功能，但很多时候它们无法准确地自动分割所有必需的视网膜层[8]。然而，手动且耗时的修正过程依赖于专业知识，并且容易产生偏差[9]。

如上所述，分析每个视网膜层的独特特征对于做出临床诊断至关重要，因为视网膜层的结构变化与最突出的眼部疾病症状相关。虽然OCT提供了有用的信息，但需要额外的处理才能找出具有治疗意义的数据。因此，分割是基于图像的眼部检查的基础组成部分。全球每年进行数百万次OCT检查，用于眼部和神经退行性疾病[11]。因此，数据的数量和多样性使得手动分割不仅繁琐，而且不切实际，这要求对OCT图像进行高效的自动化视网膜层分割。

### 5.2 相关工作

本节回顾了大量使用OCT图像的视网膜层分割方法，并在图5.1中概述了这些方法。它们大致可分为基于规则的方法[12–14]、概率方法[15, 16]和机器学习方法[9, 17–22]。

基于强度和梯度的视网膜层分割方法利用图像中包含的强度值和梯度信息来提取有用的特征[12–14]。Shahidi等人[12]利用强度剖面来估计峰值的深度位置，即识别强度值最高的点。在[13]中，利用梯度的二维信息和动态规划来找出视网膜内层（如IPL、GCL和RNFL）的边界线和厚度，以分析患青光眼的风险。然而，分割结果受到视网膜层不规则性和强度不连续性的限制。在[14]中，根据图像的梯度和强度特性计算了一个三维加权函数。[23]中提出了一种自适应阈值技术，该技术利用A扫描反射率直方图来确定截止值，以定位每一层的边界。获得边界位置后，进行了完整性检查以发现其中的不一致和异常。

主动轮廓模型在视网膜层分割过程中有效捕捉层边界[24–26]。Fernandez *等人* [24]提出了一种分割方法，该方法利用局部一致性信息来识别不同视网膜层之间的明显边界。Chan-Vese主动轮廓技术通过能量最小化来分割小鼠的SD-OCT数据[25]。Ghorbel *等人* [26]提出了一种使用全局分割算法（如马尔可夫随机场和主动轮廓）来分割视网膜八层结构的技术。

此外，基于图的方法[27–32]也被提出用于相同的应用。[27]中的两步技术使用双尺度的梯度信息来捕捉边缘细节，从而分割视网膜层。该方法还使用最短路径查找方法来优化已检测到的边缘。[28]和[30]中提出了使用SD-OCT图像的自动分割方法。在[29]中，使用[28]中的方法分割七层视网膜，并结合核回归方法来识别液体。为了降低计算复杂度，[32]中基于图割的OCT分割方法使用了Dijkstra算法和最小堆来实现。

文献中提出了不同的概率方法用于视网膜层分割[15, 16]。例如，在用户引导的分割方法[15]中，由于视网膜层变形，大多数自动分割方法无法在某些位置产生正确结果，该方法将这些位置手动指定的边界线作为指导。该方法使用鲁棒似然估计来检测整个三维视网膜层和解剖细节。此外，Sun *等人* [16]提出了一种使用自适应引导耦合概率水平集在SD-OCT图像中分割视网膜层的方法。每个视网膜内层的强度信息由每个体素概率表示的高斯拟合分布描述，边界概率图通过结合自适应厚度信息和解剖先验知识生成，以确保表面在适当范围内演化。然后，为了检测层边界，引入了一种基于耦合概率水平集的概率表示。

另一种方法是基于机器学习的视网膜层分割方法，其性能优于各种现有方法。传统的机器学习算法，如支持向量机[17, 32, 33]、随机森林[18, 34, 35]和模糊C均值聚类[19]是其中一些流行的算法。在[17, 32]和[33]中，没有使用复杂的规则来描绘每一层，而是定义了基本特征，并使用手动标记的样本来训练支持向量机分类器。在[18]中，使用随机森林分类器从三维OCT图像中检测八种不同的视网膜层。Karri *等人* [34]提出了一种基于图的分割技术，应用结构化随机森林来检测特定边界并改进分割。Xiang *等人* [35]也提出了一种基于随机森林分类器的层分割方法，其中使用24个特征学习视网膜层的形状和强度。该模型利用了一种改进的活线方法即使在含有液体的OCT图像对比度低且各层严重变形的情况下，也能准确识别视网膜层之间的区域。

近年来，基于卷积神经网络（CNN）的技术[9, 20, 21, 36]被用于分割视网膜层。与机器学习方法相比，CNN使用通过卷积计算自动生成的特征，而非手动创建的特征。文献[9]提出了一种使用CNN（训练九个类别）和结构化随机森林分类器的分割方法。Fang等人[20]建议使用图搜索和CNN来分割九个层。文献[21]提出了一种名为CNN-S的网络架构，其设计深受AlexNet架构启发。在[36]中，该方法结合了通过深度残差网络学习到的特征和手动特征来训练随机森林分类器。Viedma等人[37]研究了各种基于CNN的架构，用于从OCT图像中提取特征，并通过应用提取的特征使用不同方法进行分类。这大大减少了传统方法中繁琐的特征选择过程。

文献表明，基于编码器-解码器的模型在分割方面取得了更好的性能[38–45]。在[38]中，作者提出了具有对称编码器-解码器层的U-Net架构，用于分割生物医学图像。关于U-Net架构的更多细节将在本章后续部分提供。Roy等人[39]引入了RelayNet，这是一种用于视网膜层和液体分割的编码器-解码器模型，可识别7个视网膜层、视网膜上区域（RaR）、RPE下区域（RbR）以及积聚的液体。在[40]中，使用级联全卷积网络（FCN）[46]来分割八个视网膜层。第一个FCN为各层生成概率图，随后进行拓扑检查。未通过拓扑条件的区域由第二个FCN进行拓扑校正。此外，BRU-Net[41]在U形配置中使用了扩张残差块，这种非对称结构可同时分割严重病变眼睛中的多个层。

在[42]中，介绍了一种深度学习（DL）模型，该模型利用3D卷积从空间和帧间维度提取特征，从而能够解释相邻帧中编码的数据，用于自动分割OCT扫描中的视网膜层。通过利用相邻帧之间的相关信息，它在单次处理中生成整个OCT体积的预测。

Hassan等人[43]提出了一种基于CNN和结构张量的分割框架（CNN-STSF）的组合，用于分割八个视网膜层。结构张量提供的视网膜层信息使CNN模型能够专注于被归类为视网膜层部分的像素，而不是考虑所有像素。该方法利用了迁移学习，其中使用了AlexNet模型[47]并使用图像块进行训练。在[44]中，作者引入了一种深度学习方法，该方法有效地捕获局部和上下文信息，以分割视神经头的组织。该方法结合了U-Net的跳跃连接、残差学习和扩张卷积。标准卷积块和残差块使用扩张卷积层构建。执行扩张卷积和上采样后，获得分割概率图。

在[45]中，提出了一种将全卷积网络（FCN）与高斯过程后处理相结合的方法。初始的逐像素估计使用具有103层的DenseNet-FCN获得。然后使用高斯过程回归对这些估计进行细化，其中包含径向基函数（RBF）核来建模视网膜表面的平滑性。此外，还提出了几种基于多尺度CNN的方法[48, 49]，这些方法通过在不同尺度和分辨率上使用不同的核大小来提取特征。

循环数据处理架构如RNN[50]和LSTM[51]在视网膜层分割中的性能也得到了研究。在[50]中，使用图像块训练RNN作为分类器，并结合图搜索算法来增强层边界。在[51]中，使用了CNN和LSTM的组合进行视网膜层分割。使用CNN提取图像特征，使用LSTM检测层的边界。

在视网膜层分割领域，基于GAN的架构[52–54]也得到了探索。SGNet[52]采用对抗学习架构，以半监督方式分割OCT B扫描中的九个视网膜层和液体区域。它利用未标记数据，并在分割和判别器网络中都采用了类似U-Net的全卷积架构。在[53]中，作者研究了噪声对语义分割的影响，并采用CycleGAN架构执行图像到图像的转换和去噪。此外，引入了一种基于GAN的分割模型，用于将低分辨率OCT图像放大到高分辨率，该模型在GAN架构中结合了ResNet和U-Net，并添加了子像素卷积和转置卷积层[54]。为了进一步提高GAN中联合优化任务的有效性，添加了一个称为Dice损失的额外重建损失项。

在[55]中，研究了U-Net及其高级模型，如U-Net++、VGG16-U-Net、VGG16-U-Net++、ResNet50-U-Net和ResNet50-U-Net++，用于分割视网膜层。结合了VGG16和U-Net的VGG16-U-Net网络，其性能优于原始的U-Net和U-Net++架构。这些模型在云平台上进行训练，并使用领域分解策略来降低在云中处理大量数据的复杂性。

本章深入讨论了用于视网膜层分割的深度学习设计周期。此外，我们采用U-Net[38]模型的Python实现作为示例说明。

### 5.3 使用U-Net模型进行视网膜层分割

U-Net[38]在图像分割领域获得了广泛普及。它包含一个对称的编码器和解码器。扩展的编码器从输入图像中提取特征，收缩的解码器重建分割图。编码器中应用两个3×3的无填充卷积，对于下采样，在每个卷积块之后应用一个修正线性单元（ReLU）和一个步长为2的2×2最大池化操作。每次下采样步骤后，特征通道数加倍。解码器对特征图执行2×2上采样，使特征通道数减半。执行两个3×3卷积和一个ReLU后，结果与来自编码器组件的匹配特征图进行拼接。在解码器路径的最后一层，64分量的特征向量通过1×1卷积转换为所需的类别。整个架构包含23个卷积层。U-Net中的跳跃连接连接了每一对编码器-解码器层，这增强了梯度流并改善了上采样和下采样路径之间的数据传输。

OCT图像用作U-Net模型的输入，该模型通过将每个像素分配给多个类别之一，将图像分割成多个区域。不同的类别是各种组织层以及感兴趣组织层附近的其他区域。有许多文学作品从U-Net架构中汲取灵感，包括[38–41, 47]。原始（普通）U-Net架构已经过多种方式修改以提高性能，包括Dense U-Net[56]、Inception U-Net[57]、Attention U-Net[58]、残差U-Net[59]、循环残差（R2）U-Net[60]、U-Net++[61]、挤压激励（SE）U-Net[62]，这些都在[63]中被研究用于视网膜层分割。

用于视网膜层分割的U-Net架构遵循与原始U-Net类似的结构，包含编码器路径和解码器路径。在编码器路径中，一系列卷积、修正线性单元（ReLU）和最大池化操作执行下采样并提取特征图。然后在解码器路径中使用上采样层和卷积对这些特征图进行上采样。为了便于利用来自编码器阶段的细粒度信息，在编码器和解码器部分的相应层之间建立了跳跃连接。这些连接允许在解码器部分融合详细信息。最终输出是一个概率图，其中每个像素代表属于特定类别的可能性。值得注意的是，U-Net与FCN的不同之处在于，它在每个编码器-解码器级别之间使用跳跃连接，并且特征图是拼接而非相加。

### 5.4 设计周期

深度学习设计周期是一个迭代过程，包括实验、学习和模型增强，直到达到预期的性能和结果。通常，一个深度学习设计周期包括问题定义、数据收集和预处理、模型定义、模型训练和测试以及性能评估。

以下提供了每个步骤的详细信息。

#### 5.4.1 问题定义

视网膜层分割是从不同视网膜成像模式中识别视网膜层的方法。许多视网膜异常可以通过分析这些层来诊断。因此，开发自动化的视网膜层分割将有助于疾病诊断。在这里，我们专注于使用U-Net架构，利用OCT图像执行视网膜层分割。

#### 5.4.2 数据收集和预处理

文献[37]提供了用于分割视网膜层的各种数据集的摘要。从文献中了解到，Duke DME[28]是一个公开可用的数据集，

##### 5.4.2.1 显示样本标注——Python代码

```
#import necessary library
from scipy.io import loadmat
#load matlab file
octimage = loadmat('/2015_BOE_Chiu/Subject_01.mat')
# Load annotations of retinal layers by Expert 1
annotation=octimage['manualLayers1']
print(annotation[:,118,10])
```

受试者1的第10次B扫描标注值从第118列开始，列值作为输出显示。上述代码的输出为

[185. 195. 204. 210. 217. 235. 243. 248]。

像素值范围可用于识别视网膜层内的特定区域。例如，像素值0到184对应RaR区域，185到194代表ILM。范围依次为：195到203对应NFL-IPL层，204到209对应INL，210到216对应OPL，217到234对应ONL-ISM，235到242对应ISE，243到247对应OS-RPE，248及以上对应RbR。每次B扫描都会生成一个对应的掩码，作为训练标签。每位患者的OCT扫描维度为(496, 768, 61)，其中只有11次B扫描被标注。提取这11次B扫描，并为每张图像创建掩码。函数**get_valid_img_mask**正在执行此操作。变量manual_l和manual_f存储标注，**get_valid_index**函数过滤并仅返回具有有效标注的B扫描。

##### 5.4.2.2 有效图像和掩码生成——Python代码

```
def get_valid_img_mask(scan):
    fluid_cls = 9
    manual_l = np.array(scan['manualLayers1'], dtype=np.uint16)
    manual_f = np.array(scan['manualFluid1'], dtype=np.uint16)
    image = np.array(scan['images'], dtype=np.uint8)
    annotated_idx = get_annotated_idx(manual_l)
    #get_annotated_idx function will extract the indices of 11 Bscans
    #which is having annotations
    manual_f = manual_f[:, :, annotated_idx]
    manual_l = manual_l[:, :, annotated_idx]
    mask = np.zeros_like(manual_f, dtype=np.uint8)
    # To avoid 0 added for empty class
    for bscan in range(mask.shape[2]):
        for ascan in range(mask.shape[1]):
            class_index = manual_l[:,ascan, bscan]
            for j,_ in enumerate(class_index):
                if j > 0 and class_index[j] < class_index[j-1]:
                    class_index[j] = class_index[j-1]
            # Mask generation-layers are given values from 1 to 7
            # 0 for Region Above Retina and 8 for Region Below RPE
            for label, (index_prev, index_cur) in enumerate(
                zip([0,*class_index], [*class_index, mask.shape[0]])):
                mask[index_prev:index_cur, ascan, bscan] = label
    # Fluid annotated pixels are assigned fluid class value 9
    mask[manual_f > 0] = fluid_cls
    # Getting the region where annetaion is provided
    a_scan_ann, = np.where(np.sum(manual_l, axis=(0,2)) != 0)
    mask = mask[:, a_scan_ann[0]:a_scan_ann[-1] + 1]
    image = image[:, a_scan_ann[0]:a_scan_ann[-1] + 1]
    # only return images with annotations
    image = image[:,:,annotated_idx]
    return image, mask
```

为处理标注中空类别错误添加的0，仅将标注的前一个值复制到该位置。根据标注，掩码中的像素值范围被分配类别标签——0代表视网膜上方区域，1-7代表7个视网膜层，8代表视网膜下方区域，9代表液体。标注范围因患者而异，这也在代码末尾进行了处理。

对于本研究，我们以两种方式使用了Duke DME数据集。第一种方法是使用B扫描图像进行训练、测试和验证。B扫描（每位患者11次B扫描）使用函数**bscan_slicing**生成。此处输入为带有标注的患者OCT扫描，输出为所有B扫描的列表。第二种方法是将OCT B扫描切片为宽度64像素（496 × 64）的图块，并用于训练、验证和测试。将图像垂直切片为64像素宽的图块有助于解决数据集大小有限的问题，并降低过拟合风险。因此，此过程获得了858张尺寸为[496 × 64]的图像。函数“slicing”正在执行此操作。slicing函数的输入是患者的OCT扫描，输出是生成的切片列表。

##### 5.4.2.3 图像切片——Python代码

```
def bscan_slicing(scan)->list:
    images = []
    # Append each Bscan to image list
    for i in range(scan.shape[2]):
        images.append(scan[:,:,i])
    return images

def slicing(scan)->list:
    images = []
    # Bscans are appended to the list image
    for k in range(scan.shape[2]):
        images.append(scan[:,:,k])
    # Bscans are sliced to 496 X 64
    slice_width=64
    slices = []
    for bscan in images:
        for j in range(bscan.shape[1] // slice_width):
            slices.append(bscan[:,j*slice_width:(j+1)*slice_width])
    return slices
```

#### 5.4.3 模型定义

本工作中实现的模型使用PyTorch，这是一个用于开发深度学习网络的开源框架。PyTorch将多维数据表示为张量，能够在GPU和CPU上工作。PyTorch提供了各种可用于开发和训练神经架构的类。基本的神经网络架构可以使用**torch.nn.Module**类和相应的**forward**函数构建。

我们工作中定义的U-Net模型同样具有四个编码器块和四个解码器块。在此实例中，输入图像的大小以及编码器和解码器块的卷积块所使用的通道数不同。B扫描被调整为224 × 224并作为输入，类似于[64]中使用的方法。第一、第二、第三和第四编码器中使用的通道数分别为32、64、128和256。瓶颈层有512个通道。在解码阶段，通道数依次减半为256、128、64和32。在最后一个解码器结束时，应用softmax函数，并创建包含9个类别的分割图——7个视网膜层、液体和背景。可以使用以下语句导入所需的模块：

```
import torch
import torch.nn as nn
```

编码器块由两个具有3 × 3卷积核和填充1的卷积层组成，后接批归一化和ReLU激活。编码器块中的卷积层可以表示如下：

##### 卷积块——Python代码

import torch
import torch.nn as nn

class conv_block(nn.Module):
    def __init__(self, input_channels, features):
        super().__init__()
        self.conv_1 = nn.Conv2d(input_channels, features,
                               kernel_size=3, padding=1, bias=False)
        self.bnorm_1 = nn.BatchNorm2d(features)
        self.relu_1 = nn.ReLU(inplace=True)
        self.conv_2 = nn.Conv2d(features, features,
                               kernel_size=3, padding=1, bias=False)
        self.bnorm_2 = nn.BatchNorm2d(features)
        self.relu_2 = nn.ReLU(inplace=True)

    def forward(self, input):
        output = self.conv_1(input)
        output = self.bnorm_1(output)
        output = self.relu_1(output)
        output = self.conv_2(output)
        output = self.bnorm_2(output)
        conv_blk = self.relu_2(output)
        return conv_blk

`__init__()` 是在任何类内部定义的构造函数，用于初始化类内部的所有参数。当创建该类的对象时，会调用此方法。**super()** 是在 `__init__()` 函数内部定义的一个函数，用于调用父类的 `__init__()` 函数，这里的父类是 **nn.Module**。卷积层、批归一化和 ReLU 可以使用 `torch.nn` 内的预定义函数来定义，例如 `nn.Conv2d`、`nn.BatchNorm2d` 和 `nn.ReLU`。**forward**() 函数表示网络的前向传播，并返回所创建模型的一个对象。

**编码器模块—Python 代码**

此处，编码器模块可以根据给定的代码创建。每个编码器模块之后，都有一个步长为 2、核大小为 2 的最大池化层。

```python
class encoder_block(nn.Module):
    def __init__(self, input_channels, features):
        super(encoder_block, self).__init__()
        self.conv_1 = conv_block(input_channels, features)
        self.pool_1 = nn.MaxPool2d(kernel_size=2, stride=2)

    def forward(self, inputs):
        conv_out = self.conv_1(inputs)
        mp_out = self.pool_1(conv_out)
        return conv_out, mp_out
```

解码器模块包含两个卷积层，使用 3 × 3 的卷积核和填充 1，与编码器模块类似。上采样通过一个核大小为 2、步长为 2 的转置卷积实现。解码器模块可以定义如下。

**解码器模块—Python 代码**

```python
class decoder_block(nn.Module):
    def __init__(self, input_channels, features):
        super(decoder_block, self).__init__()
        self.up_conv_1 = nn.ConvTranspose2d(input_channels,
                                           features, kernel_size=2, stride=2)
        self.conv_1 = conv_block((features * 2), features)

    def forward(self, inputs, skip_con):
        output = self.up_conv_1(inputs)
        output = torch.cat((output, skip_con), axis=1)
        output = self.conv_1(output)
        return output
```

在最后一个解码器之后，应用一个核大小为 1 的卷积层和一个 softmax 函数。编码器和解码器模块在底部通过一个瓶颈层连接在一起。整个网络可以编码如下。

##### U-Net 网络—Python 代码

```python
class Unet(nn.Module):
    def __init__(self, input_channels=1, output_channels=1,
                 features=32):
        super(Unet, self).__init__()
        # 编码器模块
        self.enc1 = encoder_block(input_channels, features)
        self.enc2 = encoder_block(features, features * 2)
        self.enc3 = encoder_block(features * 2, features * 4)
        self.enc4 = encoder_block(features * 4, features * 8)
        # 瓶颈层
        self.bottl = conv_block(features * 8, features * 16)
        # 解码器模块
        self.dec1 = decoder_block(features * 16, features * 8)
        self.dec2 = decoder_block(features * 8, features * 4)
        self.dec3 = decoder_block(features * 4, features * 2)
        self.dec4 = decoder_block(features * 2, features)
        # 输出层
        self.outputs = nn.Conv2d(features, output_channels,
                                kernel_size=1, padding=0)
        self.softmax = nn.Softmax2d()

    def forward(self, inputs):
        enc1_out, pool1 = self.enc1(inputs)
        enc2_out, pool2 = self.enc2(pool1)
        enc3_out, pool3 = self.enc3(pool2)
        enc4_out, pool4 = self.enc4(pool3)
        bottle_neck = self.bottl(pool4)
        dec1_out = self.dec1(bottle_neck, enc4_out)
        dec2_out = self.dec2(dec1_out, enc3_out)
        dec3_out = self.dec3(dec2_out, enc2_out)
        dec4_out = self.dec4(dec3_out, enc1_out)
        output = self.outputs(dec4_out)
        output = self.softmax(output)
        return output
```

#### 5.4.4 模型训练

U-Net 模型可以通过以下代码生成，其中参数 1 是输入通道的数量。

`model = Unet(1)`

模型创建后，训练需要一个尺寸统一的数据集，因为不同患者的标注尺寸各不相同。110（11×10）张图像中的每一张在执行归一化后都被缩放到 [224×224]。训练从语句 **model.train()** 开始。训练代码在函数 **train(args)** 中给出。该函数的参数可以使用 **argparse** 库来实现。我们实验中使用的参数值为：**device** = ‘cuda’ 或 ‘cpu’，**n_classes** = 9，**data_path** = 数据集路径，**iterations**=100（epoch），**image_size**=224 和 **batch_size** = 10。使用 Adam 优化器，学习率为 5e⁻⁴，权重衰减为 1e⁻⁴。函数 **get_data()** 将执行所需的转换，例如将图像和掩码调整为 224 × 224 并进行归一化。**DataLoader** 是一个内置类，提供了一种将数据高效加载到模型中的方式。预测通过语句 **pred = model(image)** 执行。整个训练过程可以编码如下。

**U-Net 网络训练—Python 代码**

```python
def train(args):
    device = args.device
    n_classes = args.n_classes
    learning_rate = args.learning_rate
    data_path = args.data_path
    iterations = args.num_iterations
    img_size = args.image_size
    batch_size = args.batch_size
    criterion_seg = CombinedLoss()
    trainingEpoch_loss = []
    validationEpoch_loss = []
    save_name = "Unet" + ".pt"
    max_dice_score = 0
    best_test_dice = 0
    best_iter = 0
    model = get_model("unet", num_classes=n_classes).to(device)
    model.train()
    optimizer = torch.optim.Adam(list(model.parameters()),
                                lr=learning_rate, weight_decay=args.weight_decay)
    train_data_loader, val_data_loader, test_data_loader, _, _, _ = \
                                get_data(data_path, img_size, batch_size)

    for t in range(iterations):
        step_loss = []
        for image, label in tqdm.tqdm(train_data_loader):
            image = image.to(device)
            label = label.to(device)
            pred = model(image)
            loss = criterion_seg(pred, label.squeeze(1), device=device)
            loss.backward()
            optimizer.step()
            step_loss.append(loss.item())

        print("Epoch No. ", t, "/", iterations)
        print("Validation Testing")
        dice_score, vloss = evaluation(val_data_loader, criterion_seg,
                                  model, n_classes=n_classes, device=device)
        print("Testing with Expert 1 annotation")
        dice_test_score = evaluation(test_data_loader, criterion_seg,
                                 model, n_classes=n_classes, device=device)
        if dice_score > max_dice_score:
            max_dice_score = dice_score
            best_iter = t
            best_test_dice = dice_test_score
            print("Updating model, epoch: ", t)
            torch.save(model.state_dict(), save_name)
        model.train()
        trainingEpoch_loss.append(np.array(step_loss).mean())
        validationEpoch_loss.append(vloss)
    print("Best iteration: ", best_iter, "Best val dice: ", max_dice_score,
          "Best test dice: ", best_test_dice)
    epochs = range(1, t + 2)
    # 绘制训练和验证损失曲线
    plt.plot(epochs, trainingEpoch_loss, label='Training Loss')
    plt.plot(epochs, validationEpoch_loss, label='Validation Loss')
    # 添加标题和坐标轴标签
    plt.title('Training and Validation Loss')
    plt.xlabel('Epochs')
    plt.ylabel('Loss')
    # 显示图表
    plt.legend(loc='best')
    plt.savefig('./loss_plot/lossvsepoch.png', bbox_inches="tight")
    return model
```

在训练过程中，每次迭代（epoch）后都会进行验证测试，并计算相应的验证损失和Dice分数。代码还会在每个epoch中使用专家1的标注进行测试，并保存具有最大Dice分数的模型。模型可以通过语句**torch.save(model.state_dict(), save_name)**保存以供将来使用，其中**save_name**是模型的保存名称。每个epoch的验证损失和训练损失都会被存储，并在最后绘制损失曲线。

损失函数是Dice损失和交叉熵损失的组合。交叉熵损失使用**torch.nn**模块中定义的**CrossEntropyLoss()**函数计算。参数是pred和target，其中pred是模型的预测结果，target是实际的标签图。

##### 损失计算——Python代码

```
class CrossEntropyLossCal(nn.Module):
    def __init__(self, weight=None, size_average=True):
        super(CrossEntropyLossCal, self).__init__()
        self.celoss = nn.CrossEntropyLoss(weight, size_average)
    def forward(self, pred, target):
        return self.celoss(pred, target)
class CombinedLoss(nn.Module):
    def __init__(self):
        super(CombinedLoss, self).__init__()
        self.cross_entropy_l= CrossEntropyLossCal()
        self.dice_loss = DiceLoss()
    def forward(self, pred, target,weight=1, device="cuda"):
        target = target.type(torch.LongTensor).to(device)
        pred_soft = fun.softmax(pred,dim=1)
        l2 = torch.mean(self.dice_loss(pred_soft, target))
        l1 = torch.mean(torch.mul(self.cross_entropy_l.forward(pred, target),weight))
        l = l1 + l2
        return l
```

Dice损失的计算如下：

```
class DiceLoss(_Loss):
    def forward(self, output, target):
        epsilon = 0.0001
        output = output.exp()
        encd_target = output.detach() * 0
        encd_target.scatter_(1, target.unsqueeze(1), 1)
        intersection= output * encd_target
        numer = 2 * intersection.sum(0).sum(1).sum(1)
        denom = output + encd_target
        denom = denom.sum(0).sum(1).sum(1) + epsilon
        loss_per_channel = (1 - (numer / denom))
        return loss_per_channel.sum() / output.size(1)
```

##### 模型评估——Python代码

```
def evaluation(eval_data_loader, criterion, model, n_classes, device):
    model.eval()
    loss = 0
    counter = 0
    dice = 0
    dice_all = np.zeros(n_classes)
    for image, label in tqdm.tqdm(eval_data_loader):
        image = image.to(device)
        label = label.to(device)
        label_oh = torch.nn.functional.one_hot(label,
                                              num_classes=n_classes)
        pred = model(image)
        max_val, idx = torch.max(pred, 1)
        pred_oh = torch.nn.functional.one_hot(idx, num_classes=n_classes)
        dice1, dice2 = dice_each_class(pred_oh, label_oh, n_classes)
        dice += dice1
        dice_all += dice2
        loss += criterion(pred, label.squeeze(1), device=device).item()
        counter += 1
    loss = loss / counter
    dice = dice / counter
    dice_all = dice_all / counter
    print("Validation loss: ", loss, " Mean Dice: ", dice.item(),
          "Dice All:", dice_all)
    return dice,loss
```

**evaluation(eval_data_loader, criterion, model, n_classes, device)**函数将通过计算Dice分数来评估模型。参数**eval_data_loader**是要评估的数据集。**criterion**是返回损失的函数，**n_classes**是类别数，为9，设备可以是‘cuda’或‘cpu’。对于每个批次，都会计算总体Dice分数、各类别的Dice分数和损失，在处理完所有批次后，计算平均损失和Dice值。

Dice分数的计算由函数**dice_each_class(pred, true, n_class)**完成。参数**pred**是模型预测的one-hot张量，**true**是对应真实标签的one-hot张量，**n_class**是类别数。返回值是平均Dice分数（**average_dice**）和作为列表的各类别Dice分数（**dice_all**）。

```
def dice_each_class(pred, true, n_class):
    average_dice = 0
    pred = pred.data.squeeze()
    true = true.data.squeeze()
    dice_all = np.zeros(n_class)
    for i in range(n_class):
        True = true[:,:,i].view(-1)
        Pred = pred[:,:,i].view(-1)
        inter = (True * Pred).sum() + 0.0001
        union = True.sum() + Pred.sum() + 0.0001
        T = 2 * inter / union
        average_dice = average_dice + (T / n_class)
        dice_all[i] = T
    return average_dice, dice_all
```

#### 5.4.5 实验结果

如前所述，我们工作中的U-Net模型使用Duke DME数据集以两种方式进行训练——使用B扫描和使用尺寸为496 ×64的B扫描切片——用于训练、验证和测试。两种方法得到的模型仅用于解释目的进行评估。

##### 5.4.5.1 实验设置

与[64]中使用的方法类似，训练使用前六名患者的扫描数据。患者7和8的扫描数据用于验证，患者9和10的剩余扫描数据用于测试。模型使用Duke数据集中专家1提供的标注进行评估。为了评估模型，绘制了损失曲线，并进行了定性和定量分析。

还对具有不同滤波器尺寸的UNet模型进行了比较研究。UNet模型第一个编码器块中的通道/滤波器数量*F*使用了不同的滤波器尺寸——16、32和64进行实验，随后相应地修改了UNet后续编码器和解码器块中的滤波器数量。例如，如果第一个编码器块中的滤波器数量*F*为16，那么在encoder2、encoder3、encoder4、bottleneck、decoder1、decoder2、decoder3和decoder4块中分别有32、64、128、256、128、64、32和16个滤波器。因此，输入的深度增加到瓶颈层，然后深度减小直到得到最终输出。对于*F* = 32和*F*= 64也遵循相同的方法。

##### 5.4.5.2 学习曲线

通常，学习曲线提供了学习随时间进展的度量。在任何监督学习方法中，为了改进模型，参数权重和偏置在尝试最小化损失函数的同时进行更新。因此，如果我们绘制训练过程中的损失曲线，它描述了我们的模型学习得有多好。损失曲线通常在$Y$轴上绘制损失函数，在$X$轴上绘制epoch数量。在绘图的初始阶段，急剧下降表明模型正在提高其性能。随着epoch数量的增加，改进速度逐渐减慢。因此，训练损失曲线展示了模型在训练数据上的工作效果。为了评估模型在未见数据上的性能，可以进行验证测试，其结果用于改进设计或进行超参数调整。绘制验证损失与训练损失有助于识别学习问题，如欠拟合或过拟合。我们模型的训练和验证损失曲线见图5.2。从曲线中我们可以看到，对B扫描进行切片提高了收敛速度。

不同滤波器尺寸的训练和验证损失曲线如图5.3所示。图5.3(a)显示了使用$F = 16$的模型的损失曲线图。图5.3(b)给出了32个滤波器的图，图5.3(c)显示了使用64个滤波器时的图。从图中我们可以看到，当$F = 16$时，模型需要更多时间收敛，而当$F = 32$和$F = 64$时，模型表现更好。但是当$F = 64$时，损失图有很多波动，这可能是由噪声数据或过拟合引起的。

##### 5.4.5.3 定量分析

定量分析将为模型的性能提供数值度量。在我们的实验中，Dice分数被用作模型的定量评估方法。Dice分数是涉及分割的应用中流行的性能度量。它衡量预期分割掩码和实际分割掩码之间的相似性。Dice分数从0到1，其中值为1表示预期结果和实际结果完全相似。Dice分数可以表述如下。

![](img/46264a05a534b6eda30404030d74db15_148_0.png)

**图5.2.** U-Net模型的损失曲线。(a) 使用B扫描训练 (b) 使用尺寸为(496 $\times$ 64)的切片训练。

# 使用Python进行图像处理

![img/46264a05a534b6eda30404030d74db15_149_0.png](img/46264a05a534b6eda30404030d74db15_149_0.png)

![img/46264a05a534b6eda30404030d74db15_149_1.png](img/46264a05a534b6eda30404030d74db15_149_1.png)

(a)

(b)

![img/46264a05a534b6eda30404030d74db15_149_2.png](img/46264a05a534b6eda30404030d74db15_149_2.png)

(c)

**图 5.3.** 使用不同滤波器尺寸的U-Net模型的训练和验证损失曲线。(a) $F = 16$ (b) $F = 32$ (c) $F = 64$。

**表 5.1.** 使用Dice分数的定量分析。

| | 不同模型的Dice分数 | | | |
| :--- | :---: | :---: | :---: | :---: |
| | $F = 16$ | $F = 32$ | $F = 64$ | $F = 32$ 且 Bscan切片尺寸为 $(496 \times 64)$ |
| 验证Dice分数 | 0.60 | 0.899 | 0.91 | 0.955 |
| 测试Dice分数 | 0.54 | 0.835 | 0.84 | 0.908 |

> $$\text{Dice score} = \frac{2 \times \text{intersection}}{\text{union} + \text{intersection}} \quad (5.2)$$

术语 *intersection* 代表结果和真实标签中都存在的像素。*Union* 表示在结果或真实标签中存在的像素。

模型使用Dice分数值进行评估。使用不同方法获得的模型Dice分数值在表 **5.1** 中给出。使用Bscans训练的不同滤波器尺寸的U-Net模型的最佳验证和测试Dice分数在前三列中给出。使用尺寸为 $496 \times 64$ 的切片训练且 $F = 32$ 的模型的Dice分数在表格的最后一列中给出。

从表中可以清楚地看出，使用64像素宽度切片训练且 $F = 32$ 的模型性能更好。

### 5.5 结论

OCT图像对于各种视网膜和神经退行性疾病的早期诊断至关重要。在此诊断中，OCT图像的分割，特别是视网膜层分割至关重要。与传统方法相比，深度学习方法或结合传统和深度学习方法的方法正在给出更好的结果。本文概述了该领域进行的研究工作，并展示了使用U-Net架构进行视网膜层分割的简单实现。使用深度学习方法进行OCT图像分割具有广阔的前景。

## 致谢

作者衷心感谢为本书章节的开发做出重大贡献的在线资源的作者和创建者。同时，作者也感谢提供了宝贵见解和信息的学术文章、研究论文和网站。

## 参考文献

- [1] Zhu J, Zhang E and Rio-Tsonis K D 2012 *Eye Anatomy* (New York: Wiley Online)
- [2] Li Y, Xia X and Paulus Y M 2018 Advances in retinal optical imaging *Photonics* **5** 9
- [3] Hertzmark E *et al* 2003 *Optical coherence tomography measurement of macular and nerve fiber layer thickness in normal and glaucomatous human eyes* *Ophthalmology* **110** 177–89
- [4] Jivrajka R V, Chang K T, Alasil T, Walsh A C, Sadda S R, Keane P A and Liakopoulos S 2009 *Evaluation of optical coherence tomography retinal thickness parameters for use in clinical trials for neovascular age-related macular degeneration* *Invest. Ophthalmol. Vis. Sci.* **50** 3378–85
- [5] Clay Bavinger J, Dunbar G E, Stem M S, Blachley T S, Kwark L, Farsiu S, Jackson G R and Gardner T W 2016 *The effects of diabetic retinopathy and pan-retinal photocoagulation on photoreceptor cell function as assessed by dark adaptometry* *Invest. Ophthalmol. Vis. Sci.* **57** 208–17
- [6] Abràmoff M D, Garvin M K and Sonka M 2010 *Retinal imaging and image analysis* *IEEE Rev. Biomed. Eng.* **3** 169–208
- [7] Bhende M, Shetty S, Kuppuswamy Parthasarathy M and Ramya S 2018 *Optical coherence tomography: a guide to interpretation of common macular diseases* *Indian J. Ophthalmol.* **66** 20
- [8] Patel P J, Chen F K, da Cruz L and Tufail A 2009 *Segmentation error in stratus optical coherence tomography for neovascular age-related macular degeneration* *Invest. Ophthalmol. Vis. Sci.* **50** 399–404
- [9] Fu T, Liu X, Liu D and Yang Z 2017 *A deep convolutional feature based learning layer-specific edges method for segmenting oct image* *9th Int. Conf. on Digital Image Processing (ICDIP 2017)* **vol 10420** (Bellingham, WA: SPIE) pp 480–4
- [10] Mohandass G, Natarajan R A and Sendilvelan S 2017 *Retinal layer segmentation in pathological sd-oct images using boisterous obscure ratio approach and its limitation* Biomed. Pharm. J. **10** 1585–91
- [11] Swanson E A and Fujimoto J G 2017 *The ecosystem that powered the translation of oct from fundamental research to clinical and commercial impact* Biomed. Opt. Express **8** 1638–64
- [12] Shahidi M, Wang Z and Zelkha R 2005 *Quantitative thickness measurement of retinal layers imaged by optical coherence tomography* Am. J. Ophthalmol. **139** 1056–61
- [13] Tan O, Li G, Lu A T-H, Varma RDavid Huang Advanced Imaging for Glaucoma Study Group *et al* 2008 *Mapping of macular substructures with optical coherence tomography for glaucoma diagnosis* Ophthalmology **115** 949–56
- [14] de Sisternes L, Jonna G, Moss J, Marmor M F, Leng T and Rubin D L 2017 *Automated intraretinal segmentation of sd-oct images in normal and age-related macular degeneration eyes* Biomed. Opt. Express **8** 1926–49
- [15] Yin X, Chao J R and Wang R K 2014 *User-guided segmentation for volumetric retinal optical coherence tomography images* J. Biomed. Opt. **19** 086020 086020
- [16] Sun Y, Niu S, Gao X, Su J, Dong J, Chen Y and Wang L 2020 *Adaptive-guided-coupling-probability level set for retinal layer segmentation* IEEE J. Biomed. Health Inform. **24** 3236–47
- [17] Kajic V, Povazay B, Hermann B, Hofer B, Marshall D, Rosin P L and Drexler W 2010 *Robust segmentation of intraretinal layers in the normal human fovea using a novel statistical model based on texture and shape analysis* Opt. Express **18** 14730–44
- [18] Lang A, Carass A, Hauser M, Sotirchos E S, Calabresi P A, Ying H S and Prince J L 2013 *Retinal layer segmentation of macular oct images using boundary classification* Biomed. Opt. Express **4** 1133–52
- [19] Mayer M A, Tornow R P, Hornegger J and Kruse F E 2008 *Fuzzy c-means clustering for retinal layer segmentation on high resolution oct images* BIOSIGNAL 2008 : 19th Biennial Int. EURASIP Conf. (Eur: EURASIP)
- [20] Fang L, Cunefare D, Wang C, Guymer R H, Li S and Farsiu S 2017 *Automatic segmentation of nine retinal layer boundaries in oct images of non-exudative and patients using deep learning and graph search* Biomed. Opt. Express **8** 2732–44
- [21] Shah A, Zhou L, Abrámoff M D and Wu X 2018 *Multiple surface segmentation using convolution neural nets: application to retinal layer segmentation in oct images* Biomed. Opt. Express **9** 4509–26
- [22] Ishikawa H, Stein D M, Wollstein G, Beaton S, Fujimoto J G and Schuman J S 2005 *Macular segmentation with optical coherence tomography* Invest. Ophthalmol. Vis. Sci. **46** 2012–7
- [23] Cabrera Fernández D, Salinas H M and Puliafito C A 2005 *Automated detection of retinal layer structures on optical coherence tomography images* Opt. Express **13** 10200–16
- [24] Yazdanpanah A, Hamarneh G, Smith B and Sarunic M 2009 *Intra-retinal layer segmentation in optical coherence tomography using an active contour approach* Medical Image Computing and Computer-Assisted Intervention–MICCAI 2009: 12th Int. Conf. (Berlin: Springer) 649–56
- [25] Ghorbel I, Rossant F, Bloch I, Tick S and Paques M 2011 *Automated segmentation of macular layers in oct images and quantitative evaluation of performances* Pattern Recognit. **44** 1590–603
- [26] Yang Q, Reisman C A, Wang Z, Fukuma Y, Hangai M, Yoshimura N, Tomidokoro A, Araie M, Raza A S, Hood D C *et al* 2010 *Automated layer segmentation of macular oct images using dual-scale gradient information* Opt. Express **18** 21293–307
- [27] Chiu S J, Li X T, Nicholas P, Toth C A, Izatt J A and Farsiu S 2010 *Automatic segmentation of seven retinal layers in sdoct images congruent with expert manual segmentation* Opt. Express **18** 19413–28
- [28] Chiu S J, Allingham M J, Mettu P S, Cousins S W, Izatt J A and Farsiu S 2015 *Kernel regression based segmentation of optical coherence tomography images with diabetic macular edema* Biomed. Opt. Express **6** 1172–94
- [29] Stephanie J, Chiu J A, Izatt R V, O’Connell K P, Winter C A, Toth and Farsiu S 2012 *Validated automatic segmentation of and pathology including drusen and geographic atrophy in sd-oct images* Invest. Ophthalmol. Vis. Sci. **53** 53–61
- [30] Dufour P A, Ceklic L, Abdillahi H, Schroder S, De Dzanet S, Wolf-Schnurrbusch U and Kowal J 2012 *Graph-based multi-surface segmentation of OCT data using trained hard and soft constraints* IEEE Trans. Med. Imaging **32** 531–43
- [31] Goutham A, Reddy B G, Kosuri R, Praneeth P and Lavanya R 2022 *A novel approach to segment oct layers using graph method for glaucoma diagnosis* 2022 6th Int. Conf. on Trends in Electronics and Informatics (ICOEI) (Piscataway, NJ: IEEE) pp 1588–90
- [32] Vermeer K A, Van der Schoot J, Lemij H G and de Boer J F 2011 *Automated segmentation by pixel classification of retinal layers in ophthalmic oct images* Biomed. Opt. Express **2** 1743–56
- [33] Srinivasan P P, Heflin S J, Izatt J A, Arshavsky V Y and Farsiu S 2014 *Automatic segmentation of up to ten layer boundaries in sd-oct images of the mouse retina with and without missing layers due to pathology* Biomed. Opt. Express **5** 348–65
- [34] Karri S P K, Chakraborthi D and Chatterjee J 2016 *Learning layer-specific edges for segmenting retinal layers with large deformations* Biomed. Opt. Express **7** 2888–901
- [35] Xiang D, Chen G, Shi F, Zhu W, Liu Q, Yuan S and Chen X 2018 *Automatic retinal layer segmentation of oct images with central serous retinopathy* IEEE J. Biomed. Health Inform. **23** 283–95
- [36] Liu X, Fu T, Pan Z, Liu D, Hu W, Liu J and Zhang K 2018 *Automated layer segmentation of retinal optical coherence tomography images using a deep feature enhanced structured random forests classifier* IEEE J. Biomed. Health Inform. **23** 1404–16
- [37] Viedma I A, Alonso-Caneiro D, Read S A and Collins M J 2022 *Deep learning in retinal optical coherence tomography (OCT): a comprehensive survey* Neurocomputing **507** 247–64
- [38] Ronneberger O, Fischer P and Brox T 2015 *U-Net: convolutional networks for biomedical image segmentation* Medical Image Computing and Computer-Assisted Intervention–MICCAI 2015: 18th Int. Conf., Munich (Berlin: Springer) 234–41
- [39] Roy A G, Conjeti S, Karri S P K, Sheet D, Katouzian A, Wachinger C and Navab N 2017 *Relaynet: retinal layer and fluid segmentation of macular optical coherence tomography using fully convolutional networks* Biomed. Opt. Express **8** 3627–42
- [40] He Y, Carass A, Yun Y, Zhao C, Jedynak B M, Solomon S D, Saidha S, Calabresi P A and Prince J L 2017 *Towards topological correct segmentation of macular oct from cascaded FCNS* Fetal, Infant and Ophthalmic Medical Image Analysis: Int. Workshop, FIFI 2017, and 4th Int. Workshop, OMIA 2017, Held in Conjunction with MICCAI 2017 (Berlin: Springer) 202–9
- [41] Apostolopoulos S, De Zanet S, Ciller C, Wolf S and Sznitman R 2017 *Pathological oct retinal layer segmentation using branch residual u-shape networks* Medical Image Computing and Computer Assisted Intervention–MICCAI 2017: 20th Int. Conf., Quebec City, QC, Canada (Berlin: Springer) 294–301

# 使用Python进行图像处理

[42] Kiaee F, Fahimi H and Rabbani H 2018 *使用3D全卷积网络进行光学相干断层扫描的视网膜内层分割* 2018年第25届IEEE图像处理国际会议（ICIP）（Piscataway, NJ: IEEE）2795–9

[43] Hassan T, Usman A, Usman Akram M, Furqan Masood M and Yasin U 2018 *基于深度学习的视网膜内层自动提取以分析视网膜异常* 2018年IEEE第20届电子健康网络、应用和服务国际会议（Healthcom）（Piscataway, NJ: IEEE）1–5

[44] Krishna Devalla S *et al* 2018 DrU-Net：一种用于在光学相干断层扫描图像中对视神经头组织进行数字染色的扩张残差U-Net深度学习网络 arXiv:1803.00232

[45] Pekala M, Joshi N, Alvin Liu T Y, Bressler N M, DeBuc D C and Burlina P 2019 *基于深度学习的视网膜OCT分割* Comput. Biol. Med. **114** 103445

[46] Long J, Shelhamer E and Darrell T 2015 *用于语义分割的全卷积网络* Proc. IEEE Conference on Computer Vision and Pattern Recognition (Piscataway, NJ: IEEE) 3431–40

[47] Krizhevsky A, Sutskever I and Hinton G E 2017 *使用深度卷积神经网络进行ImageNet分类* Commun. ACM **60** 84–90

[48] Hu K, Shen B, Zhang Y, Cao C, Xiao F and Gao X 2019 *使用多尺度卷积神经网络和图搜索自动分割OCT图像中的视网膜层边界* Neurocomputing **365** 302–13

[49] Chen M, Ma W, Shi L, Li M, Wang C and Zheng G 2021 *用于光学相干断层扫描图像液体分割的多尺度双注意力机制* Appl. Opt. **60** 6761–8

[50] Kugelman J, Alonso-Caneiro D, Read S A, Vincent S J and Collins M J 2018 *使用循环神经网络和图搜索自动分割OCT视网膜边界* Biomed. Opt. Express **9** 5759–77

[51] Gopinath K, Rangrej S B and Sivaswamy J 2017 *用于从OCT图像分割视网膜层的深度学习框架* 2017年第4届IAPR亚洲模式识别会议（ACPR）pp 888–93

[52] Liu X, Cao J, Fu T, Pan Z, Hu W, Zhang K and Liu J 2019 *使用对抗学习半监督自动分割视网膜光学相干断层扫描图像中的层和液体区域* IEEE Access **7** 3046–61

[53] Viedma I A, Alonso-Caneiro D, Read S A and Collins M J 2021 *OCT视网膜图像到图像翻译：分析使用CycleGAN改进视网膜边界语义分割* 2021年数字图像计算：技术与应用（DICTA）（Piscataway, NJ: IEEE）1–8

[54] Jeihouni P, Dehzangi O, Amireskandari A, Rezai A and Nasrabadi N M 2021 *基于GAN的光学相干断层扫描扫描中视网膜层的超分辨率和分割* 2021年IEEE图像处理国际会议（ICIP）（Piscataway, NJ: IEEE）46–50

[55] Man N, Guo S, Yiu K F C and Leung C K S 2023 *通过高级U-Net架构实现视网膜OCT图像的多层分割* Neurocomputing **515** 185–200

[56] Cai S, Tian Y, Lui H, Zeng H, Wu Y and Chen G 2020 *Dense-U-Net：一种基于卷积神经网络的新型多光子体内细胞图像分割模型* Quant. Imaging Med. Surg. **10** 1275

[57] Szegedy C, Liu W, Jia Y, Sermanet P, Reed S, Anguelov D, Erhan D, Vanhoucke V and Rabinovich A 2015 *用卷积深入探索* *Proc. of the IEEE Conference on Computer Vision and Pattern Recognition* (Piscataway, NJ: IEEE) 1–9

[58] Oktay O, Schlemper J, Le Folgoc L, Lee M, Heinrich M, Misawa K, Mori K, McDonagh S, Hammerla N Y, Kainz B *et al* 2018 Attention U-Net：学习在哪里寻找胰腺 *arXiv preprint* arXiv:1804.03999

[59] He K, Zhang X, Ren S and Sun J 2016 *用于图像识别的深度残差学习* *Proc. IEEE Conf. on Computer Vision and Pattern Recognition* (Piscataway, NJ: IEEE) 770–8

[60] Alom M Z, Yakopovic C, Hasan M, Taha T M and Asari V K 2019 *用于医学图像分割的循环残差U-Net* *J. Med. Imaging* **6** 014006–6

[61] Zhou Z, Rahman Siddiquee M M, Tajbakhsh N and Liang J 2018 *U-Net++：一种用于医学图像分割的嵌套U-Net架构* *Deep Learning in Medical Image Analysis and Multimodal Learning for Clinical Decision Support: 4th Int. Workshop, DLMIA 2018, and 8th Int. Workshop, ML-CDS 2018* (Berlin: Springer) 3–11

[62] Hu J, Shen L and Sun G 2018 *压缩激励网络* *Proc. IEEE Conf. on Computer Vision and Pattern Recognition* (Piscataway, NJ: IEEE) 7132–41

[63] Kugelman J, Allman J, Read S A, Vincent S J, Tong J, Kalloniatis M, Chen F K, Collins M J and Alonso-Caneiro D 2022 *用于后段OCT视网膜层分割的深度学习U-Net架构比较* *Sci. Rep.* **12** 14888

[64] Farshad A, Yeganeh Y, Gehlbach P and Navab N 2022 *Y-Net：一种用于医学图像分割的时空双编码器网络* *Medical Image Computing and Computer Assisted Intervention–MICCAI 2022: 25th Int. Conf.* (Berlin: Springer) 582–92

# 使用Python进行图像处理

一种实用方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第6章

## 在Python中使用小波阈值技术进行图像去噪

Devanand Bhonsle, Shruti Tiwari, Roshni Rahangdale, Manjushree Nayak, Ruhi Uzma Sheikh 和 Anu G Pillai

图像去噪是图像处理中的一个重要领域，涵盖广泛的应用。这是一项预处理任务，旨在使用不同的技术去除不需要的噪声信号。噪声是会降低图像中有用信息的无用信号。这些信息可能是边缘、脊线、轮廓或其他精细结构。对于不同的应用，这些细节非常重要。噪声信号可能部分或完全污染图像。这取决于噪声的类型及其水平。噪声可以根据其特性进行分类。图像处理中最常见的噪声信号类型包括加性高斯白噪声、散斑噪声、椒盐噪声、莱斯噪声、随机噪声等。噪声信号可能在数据采集、传输过程中引入，或由于故障位置引入。加性高斯白噪声是最常见的噪声信号之一，在一定程度上影响几乎所有图像。在本章中，我们应用一种基于小波阈值的去噪技术。小波变换被广泛认为是信号和图像处理中最流行的变换之一。它被用于各种图像处理应用中。阈值是小波变换的一个基本组成部分，通常分为两种类型：硬阈值和软阈值。在本章中，我们应用一种软阈值技术，其性能优于硬阈值技术。

### 6.1 引言

在我们的日常生活中，图像因各种原因而重要。几乎所有移动用户都在手机中内置了摄像头。图像在各个领域都有应用，包括执法、遥感、卫星成像、监控、医学成像等等[1]。在本节中，我们将讨论图像处理中所有重要的应用领域、噪声信号类型以及各种医学成像技术。图像处理是一个重要的研究领域，由于其重要性和广泛的应用范围，吸引了研究人员的关注，并且因为它增强了人类的解释能力，即可以从图像中提取和处理信息，以便将其用于各种应用，如交通传感技术、执法、遥感、天气预报、医学科学、生物识别、视频处理等[2]。然而，图像会被各种类型的噪声信号破坏。为了正确解释图像，必须抑制这些噪声信号[3, 4]。

### 6.2 文献综述

为了理解图像去噪的概念，我们研究了各种研究论文，其中一些基于小波的研究在此进行了讨论。该领域已经进行了大量研究。许多研究人员探索并讨论了各种有效减少或抑制图像中不同类型噪声的方法，例如加性高斯白噪声[5]、散斑噪声、莱斯噪声和脉冲噪声。高斯白噪声污染几乎所有频带，而散斑噪声[1, 6]是那些使用相干信号的成像技术的固有特性[7]。例如，超声成像是最常见的成像技术之一，它使用超声信号，这是一种相干源。椒盐噪声是脉冲噪声的一个常见例子，它可以在图像中表现为随机的黑白点[8, 9]。它可能是由于故障位置或传输过程中的错误引入的。莱斯噪声是磁共振成像（MRI）中常见的一种噪声类型。其特点是具有特定的统计分布。几篇研究论文重点探讨了在MRI中莱斯噪声背景下基于小波的去噪方法[10, 11]。

Pan *et al* (1999) 提出了两种基于小波的去噪方法[10]。第一种是Chang *et al* (2000) 提出的改进传统空间域噪声过滤技术，他们提出了一种数据驱动的软阈值方法，该方法在贝叶斯框架下推导得出，因此命名为“贝叶斯收缩”[11]。Sveinsson和Benediktsson (2002) 使用基于DWT的过采样滤波器组来减少SAR图像中的散斑噪声影响。这些滤波器组被称为双密度DWT[12]。Pizurica *et al* (2003) 提出了一种从超声和MRI图像中去除噪声的技术。这是一种小波域技术，可以适应各种噪声信号[13]。Chen *et al* (2004) 开发了一种小波阈值技术，该技术结合了相邻系数，因此这种方法被称为“邻域收缩”[14]。Dengwen和Xiaoliu (2008) 提出了一种称为“块收缩”的阈值技术用于图像去噪。这是一种完全数据驱动的技术，使用块阈值技术利用相邻小波系数的相关性[15]。Zhang和Gunturk (2008) 实现了一种非线性去噪技术，该技术结合了小波阈值和双边滤波器（BF）。它被称为多分辨率双边滤波器。它在空间域中进行平均，同时不平滑边缘[16]。Luisier和Blu (2008) 建议将其去噪算法扩展到彩色图像的向量或矩阵形式，该算法针对灰度图像[17]开发。它基于Stein的无偏风险估计（SURE）方法[18]。Zhang *et al* (2009) 提出了一种基于小波变换的图像去噪算法。该算法被称为M-Bayes阈值，它结合了多种小波表示与一种称为“贝叶斯阈值”的自适应阈值方法[19]。Hassan和Saparon (2011) 提出了一种使用离散小波变换（DWT）去除高斯噪声的图像去噪方法[20]。DWT能够用少量的能量变换值捕获任何信号的能量。硬阈值或软阈值可以与平移不变方法结合使用，以克服伪影问题。然而，通过使用自适应收缩函数，该方法的性能可以进一步提高[21]。Kongo *et al* (2012) 提出了一种使用双树复小波变换（DTCWT）方法去除超声图像中斑点噪声的去噪技术。斑点会降低低对比度病灶的质量，影响医学解释和诊断过程[22]。在本研究中，DTCWT的性能与双变量收缩和Visu-shrink阈值技术相结合。结果表明，基于DTCWT的自适应阈值技术比经典的基于DWT的方法更有效。Iqbal *et al* (2013) 提出了一种基于DTCWT的非局部均值（NLM）方法，用于卫星图像的分辨率增强。非小波的分辨率增强方案会丢失高频内容，导致模糊，而基于DWT的分辨率增强方案由于其移位变异性会产生伪影[23]。

从上述文献综述可以清楚地看出，基于小波的去噪技术能有效去除噪声信号。

### 6.3 方法论

经过广泛的文献综述，可以得出结论：基于小波的技术在去除加性高斯白噪声（AWGN）和斑点噪声方面表现出优越的性能。然而，它无法去除脉冲噪声。本节讨论了基于小波的技术。该技术仅包含三个简单的步骤；以下是使用基于小波技术的去噪过程的简要描述：

1.  对含噪图像执行小波变换。
2.  对小波变换得到的系数应用阈值方法。
3.  使用阈值处理后的系数执行逆小波变换，重建去噪后的图像。

遵循这些步骤，基于小波的方法能有效去除图像中的噪声，得到视觉质量增强的去噪版本。然而，其性能取决于阈值技术及其参数[6, 24]。

#### 6.3.1 小波变换

小波变换对于无法用快速傅里叶变换（FFT）或其他变换充分表示的信号特别有用[25]。与在时间上无限延伸的对称周期正弦函数不同，小波本质上是非对称且不规则的[26]。它们能够表示包含谐波、振荡和局部特征的信号。小波本质上是在时间和空间上集中的波，具有有限的能量。这一独特性质使其适合于捕获信号和图像中的局部信息，这是其他变换方法无法实现的。小波变换（WT）用于分析瞬态信号。小波的一个主要优点是它可以在不丢失任何信息的情况下表示信号。它不仅提供良好的时间分辨率，还提供频率分辨率。它大致分为两类：连续小波变换（CWT）和离散小波变换（DWT）[27]。

#### 6.3.2 离散小波变换

离散小波变换（DWT）是小波变换的一种离散和分解形式[27]。它是CWT的离散和分解形式，在每次分解时提供两种类型的系数，即近似系数和细节系数。DWT表示为：

$$\psi_{m, n}(t) = \frac{1}{\sqrt{|2^m|}} \psi\left(\frac{t - 2^m n}{2^m}\right)$$ (6.1)

其中 $m$ 和 $n$ 是每个分解级别的缩放和平移索引。
在DWT过程中，输入信号通过一个低通滤波器（LPF），然后通过一个下采样器，以获得近似系数。类似地，将输入信号通过一个高通滤波器（HPF），然后通过一个下采样器，得到细节系数。这种分解可以执行多级，其中每一级获得的系数作为下一级的输入。需要注意的是，随着级数的增加，信号的分辨率往往会降低。DWT是一种可逆变换，意味着可以使用获得的系数重建原始信号。这是通过离散小波逆变换（IDWT）实现的。通过应用IDWT过程，可以使用在每个分解级别获得的系数重建原始信号。小波分解和小波重构构成了DWT的基础，允许在不同尺度或分辨率上对信号进行高效分析和处理。

#### 6.3.3 小波分解

如前所述，在DWT过程中，输入信号经过两个步骤以获得近似系数和细节系数。首先，信号通过LPF，然后下采样，得到近似系数。其次，信号通过HPF并下采样，得到细节系数。此过程对数据的每个维度（行和列）分别执行。对于二维灰度图像[17]，一个分解步骤涉及将原始图像分割成四个子图像，每个子图像的大小为 $N/2 \cdot N/2$。这些子图像包含来自不同频率分量的信息。

![](img/46264a05a534b6eda30404030d74db15_159_0.png)

**图 6.1.** 二维图像的一个分解步骤。

![](img/46264a05a534b6eda30404030d74db15_159_1.png)

**图 6.2.** 一级DWT分解。

图6.1展示了二维灰度图像的一个分解步骤，显示了其被分割成四个子图像。图6.2描绘了一级分解产生的四个子带。这种分解过程使得能够在不同频率分量上分析图像数据，从而促进图像压缩、去噪和特征提取等应用。

在DWT分解过程中，产生的子带具有特定的特征：

-   LL子带：通过在行和列方向上应用LPF获得。该子带包含图像的粗略或粗糙描述，被称为近似子带。
-   HH子带：通过在行和列方向上应用HPF获得。该子带包含高频分量，代表图像中的精细细节。
-   LH和HL子带：这些子带通过在一个方向（水平）应用LPF，在另一个方向（垂直）应用HPF，或反之亦然获得。LH子带捕获对应于水平边缘的垂直细节，而HL子带捕获对应于垂直边缘的水平细节。这两个子带被称为细节子带。

图6.3展示了三级DWT分解，说明了每个级别产生的子带。分解过程可以在图像上迭代执行，从而允许对不同频率分量进行进一步分析。分解的次数可以根据应用的具体要求或所需的信号表示级别进行调整。

![](img/46264a05a534b6eda30404030d74db15_160_0.png)

#### 6.3.4 小波重构

离散小波逆变换（IDWT）是分解的逆过程，用于使用小波系数重建原始信号。在IDWT中，所有子带沿列方向进行上采样并使用相应的逆滤波器进行滤波。属于同一部分的结果然后被相加、上采样，并再次使用相应的逆滤波器进行滤波。星号（*）表示逆滤波器操作。最后一级的结果被相加以获得重建的原始图像 x。通过应用IDWT过程，可以使用分解过程中获得的小波系数重建原始信号。这允许从小波表示中检索原始图像，从而促进信号恢复和修复。

当二维图像使用DWT进行分解并随后重建时，不会丢失信息，并且可以获得完全相同的原始图像。图6.4说明了重建过程，展示了如何从小波系数重建原始图像。

DWT被广泛认为是各种应用领域的有效工具，图像处理是其最常见和突出的应用之一。在图像处理任务中，DWT在去噪、压缩[11]、特征提取和其他相关方面通常优于许多其他非小波技术。

#### 6.3.5 基于小波的去噪技术

离散小波变换是一种强大的工具，广泛应用于各种数字图像处理任务中。它能够同时在时域和频域分析信号。凭借其多功能性，DWT在图像处理任务中得到了广泛应用。图像去噪就是其中一个应用领域，它涉及对图像数据进行处理，以生成高质量、无噪声的图像。使用DWT进行图像去噪的过程通常包括三个步骤：

- 计算含噪图像信号的DWT。
- 根据特定规则或技术修改含噪信号的小波系数。
- 执行逆离散小波变换以获得去噪后的图像。

图6.5展示了基于DWT的图像去噪技术的框图，说明了使用小波变换进行去噪的流程。通过利用DWT进行图像去噪，可以有效地降低噪声并提高图像质量。

考虑一个被噪声n污染的图像$x$，导致得到含噪图像w。从数学上可以表示为：

$$w = x + n \quad (6.2)$$

对公式(3.15)进行DWT，我们得到：

$$W = X + N \quad (6.3)$$

第一步，计算含噪图像的DWT。第二步，对其应用某种收缩技术，该技术使用某些规则修改含噪系数。这个过程称为“阈值处理”，最后一步计算IDWT，从而得到去噪图像[2]。去噪技术的效率在很大程度上取决于应用于含噪系数的阈值处理类型。阈值处理大致可分为以下两类：

#### 6.3.6 硬阈值处理

在这种特定方案中，需要确定一个阈值（$\lambda$）。如果输入大于$\lambda$，则保持不变；否则，将其设置为零。此阈值处理规则应用于细节子带的小波系数，而低分辨率系数保持不变。硬阈值算子可以表示为：

$$W = T_{hard}(X, W) = \begin{cases} X, |X| \geqslant \lambda \\ 0, |X| < \lambda \end{cases} \quad (6.4)$$

使用此算子，细节子带中超过阈值$\lambda$的小波系数被保留，而低于阈值的系数被设置为零，从而有效抑制细节子带中的噪声。低分辨率系数不受此阈值操作的影响。

硬阈值处理是保留图像中存在的边缘和边界信息的有效工具。图6.6说明了硬阈值处理方案。

#### 6.3.7 软阈值处理

在这种方案中，如果系数的幅度大于所选阈值，则将其向零收缩；否则设置为零。软阈值算子可以表示为（图6.7）：

$$W = T_{soft}(X, W) = \begin{cases} \text{sgn}\{X\}(|X| - \lambda), & |X| \geqslant \lambda \\ 0, & |X| < \lambda \end{cases} \quad (6.5)$$

在图像去噪方面，软阈值处理优于硬阈值处理。图6.7说明了软阈值处理方案。双变量阈值处理是自适应软阈值处理的一个例子，它优于许多硬阈值处理和软阈值处理技术。

#### 6.3.8 小波族

存在许多小波，每种小波都以其对称性、消失矩、支撑宽度和正则性为特征。

##### 6.3.8.1 Haar小波

Haar小波是小波分析中最早和最简单的小波之一。它具有阶梯状形状，在区间[0, 1/2)上值为1，在区间[1/2, 1]上值为-1。Haar小波具有单个消失矩，这意味着它可以有效地表示和捕获信号中的常数或线性分量。其支撑宽度为1，表明它局限于单个区间。为了计算Haar变换，使用尺度信号和小波计算滑动平均值和差值。这个过程涉及执行一系列操作，以获得表示信号在不同尺度和位置上的系数。图6.8提供了Haar小波的可视化表示，说明了其阶梯状形状和特征[3]。

使用Python进行图像处理

##### 6.3.8.2 Daubechies小波

Daubechies小波以Ingrid Daubechies命名，是小波研究领域中著名的小波族。它们的定义方式与Haar变换类似，涉及计算滑动平均值和差值。然而，Daubechies变换在这些计算中使用了不同的尺度信号和小波，从而获得了比Haar变换更强的能力。Daubechies小波的支撑更大，允许使用更多的信号值来计算平均值和差值。这种支撑宽度的扩展显著提高了这些变换的性能和有效性。Daubechies小波提供了广泛的应用，包括音频信号和图像的压缩和去噪。Daubechies小波族的特点是紧支撑小波，相对于其支撑宽度具有最高数量的消失矩。这些小波以其名称（例如，db或Daub）后跟阶数来标识，该阶数表示支撑宽度。例如，db1类似于Haar小波，而dbN的支撑宽度为2N−1，具有N个消失矩。值得注意的是，一些作者可能使用2N而不是N来表示Daubechies小波的阶数。Daubechies小波不是对称的，并表现出独特的特征。图6.9提供了一系列Daubechies小波的可视化表示，突出了它们多样的形状和特性。

##### 6.3.8.3 Coiflets小波

Coiflets小波族也是由Ingrid Daubechies根据Coifman的建议设计的，其特点是紧支撑，并旨在保持趋势值与原始信号值之间的紧密对应关系。Coiflets小波是作为Daubechies小波的扩展而构建的。

Coiflets的支撑宽度为$6N-1$，与Daubechies小波相比，提供了更广泛的分析范围。它们在尺度信号（$2N-1$）和小波（$2N$）方面都具有最高数量的消失矩。一些作者可能使用$2N$而不是$N$来表示这些小波的阶数。与Daubechies小波相比，Coiflets小波表现出更大的对称性。它们在正负分量方面更加平衡，从而提高了性能和对称性。图6.10展示了一系列Coiflets小波，说明了它们多样的形状和特性。

##### 6.3.8.4 Symlets小波

顾名思义，Symlets是设计为近似对称的小波。它们由Ingrid Daubechies提出，作为Daubechies小波的改进。Symlets的特点是紧支撑，支撑宽度为$2N-1$，并且具有$N$个消失矩。与原始Daubechies小波相比，Symlets表现出更高的对称性，这在各种信号处理应用中可能是有利的。它们近似对称的特性允许对具有正负分量的信号进行更好的表示和分析。图6.11展示了一系列Symlets小波，突出了它们不同的形状和特性。

##### 6.3.8.5 墨西哥帽小波

这种小波没有尺度函数。它源自与高斯概率密度函数的二阶导数函数成比例的函数（图6.12）。

##### 6.3.8.6 Meyer

Meyer 小波和尺度函数在频域中定义（图 6.13）。

### 6.4 阈值选择

六种阈值技术列表如下：Sure Shrink、Bayes Shrink [28]、双变量收缩、邻域收缩、块收缩和非参数统计方法。

#### 6.4.1 Sure shrink

Donoho 和 Johnstone 提出了一种名为 Sure Shrink 的阈值选择方法，该方法利用了 Stein 无偏风险估计器（SURE）。Sure Shrink 结合了通用阈值和 SURE 阈值的概念。对于小波变换中的每个分辨率级别 $j$，Sure Shrink 确定一个依赖于级别的阈值 $t_j$。Sure Shrink 的主要目标是最小化均方误差（MSE），这是衡量去噪信号估计值与原始无噪声信号之间差异的指标。

$$\text{MSE} = \frac{1}{n^2} \sum_{X, Y=1}^{n} (Z(X, Y) - S(X, Y))^2 \quad (6.6)$$

Sure Shrink 通过对经验小波系数进行阈值处理来抑制噪声。在此方法中，$Z(X, Y)$ 表示信号的估计值，$S(X, Y)$ 对应于无噪声的原始信号，$n$ 表示信号的大小。Sure Shrink 的阈值 $t^*$ 定义如下：

$$t^* = \min(t, \sigma\sqrt{2\log n})$$

噪声水平 $\sigma$ 的估计值基于中值绝对偏差定义，由下式给出。其中，$t$ 表示使 Stein 无偏风险估计器最小化的值，$\sigma$ 表示噪声方差。

$$\hat{\sigma} = \frac{\text{median}(\{|g_{j-1, k}|: k = 0, 1, ..., 2^{j-1} - 1\})}{0.6745}$$

值得注意的是，$n$ 代表图像的大小。此外，Sure Shrink 是一种平滑自适应方法，这意味着如果未知函数在图像中包含突变或边界，这些特征也将在重建图像中被捕获 [24, 26]。

#### 6.4.2 Bayes shrink

Chang、Yu 和 Vetterli 引入了 Bayes Shrink，旨在最小化贝叶斯风险，因此得名 Bayes Shrink。贝叶斯阈值，记为 $t_B$，定义如下：

$$t_B = \frac{\sigma^2}{\sigma_s}$$

噪声方差表示为 $\sigma^2$，而无噪声的信号方差表示为 $\sigma_s$。考虑加性噪声的定义为 $W(x, y) = s(x, y) + n(x, y)$，其中 $W(x, y)$ 表示含噪信号，$s(x, y)$ 表示无噪声信号，$n(x, y)$ 表示独立的噪声分量。

$$\sigma_w^2 = \sigma_s^2 + \sigma^2$$

$\sigma_w^2$ 可以如下计算：

$$\sigma_w^2 = \frac{1}{n^2}\sum_{X, Y=1}^n w^2(X, Y)$$

信号方差 $\sigma_s^2$ 计算如下：

$$\sigma_s = \sqrt{\max(\sigma_w^2 - \sigma^2, 0)}$$

根据 $\sigma^2$ 和 $\sigma_s^2$，贝叶斯阈值由公式 (6.12) 计算得出。使用此阈值对每个频带的小波系数进行阈值处理。

### 6.5 图像去噪的 Python 代码

```
sigma_est=estimate_sigma()
# Denoising is to be done using wavelet transform
X=denoise_wavelet()
# Two soft thresholding technique is to be used namely
Bayes Shrink and Vishushrink
# Number of level used for decomposition is 3
Y= denoise_wavelet(x, wavelet= 'Wname', mode= 'SorH', wavelet_level =n, method= 'BayesShrink', rescle_sigma= 'TorF')
Y= denoise_wavelet(x, wavelet= 'Wname', mode= 'SorH', wavelet_level =n, method= 'visuShrink', rescle_sigma= 'TorF')
```

#### 灰度图像去噪的 Python 代码

```
# Denoising of gray scale image has been done using skimage
# Images are corrupted by Additive White Gaussian Noise (awgn)

import matplotlib.pyplot as plt
from skimage.restoration import (denoise_wavelet, estimate_sigma)
from skimage.util import awgn_noise
from skimage.metrics import peak_signal_noise_ratio
import skimage.io

# Read image
img=skimage.io.imread('stones.jpg')

# Convert image as float
img=skimage_as_float(img)

#Add awgn with standard deviation 0.01
sigma=0.01 # noise std
imgn=awgn_noise(img, var=sigma**2)

sigma_est=estimate_sigma(imgn, average_sigmas=True)
# noise estimation

# Denoise using Bayes Shrink
img_bayes= denoise_wavelet(imgn, method='BayesShrink', mode='soft', wavelet_levels=3, wavelet='bior6.8', rescale_sigma=True)

# Denoise using Visu Shrink
img_visushrink= denoise_wavelet(imgn, method='visuShrink', mode='soft', sigma=sigma_est/3, wavelet_levels=5, wavelet='bior6.8', rescale_sigma=True)

#find Power Signal to Noise Ratio(psnr)
psnr_noisy=peak_signal_noise_ratio(img, imgn)
psnr_bayes= peak_signal_noise_ratio(img, imgn_bayes)
psnr_visushrink = peak_signal_noise_ratio(img, imgn_visushrink)

#print PSNR
print('PSNR[Original vs noisy image]:', psnr_noisy)
print('PSNR[Original vs denoisy image]:', psnr_noisy)
print('PSNR[Original vs denoised(Bayes)]:', psnr_noisy)
```

### 6.6 结果与讨论

为了验证上述去噪技术的性能，需要在无噪声图像上添加噪声，然后对含噪图像应用去噪技术。去噪方法的结果通过图像和峰值信噪比（PSNR）值来呈现。具体来说，下面展示了灰度图像的去噪过程。图 6.14(a) 显示了原始图像，而图 6.14(b) 表示被噪声污染的图像。图 14(c) 和 (d) 分别展示了使用 Bayes Shrink 和 Visu Shrink 方法获得的去噪图像。

表 6.1 显示了使用 db3 小波对灰度图像进行去噪前后的 PSNR（单位：dB）值。

表 6.2 显示了使用 symlet 4 小波对灰度图像进行去噪前后的 PSNR（单位：dB）值。

表 6.1. 使用 Daubechies 3 小波时，不同 AWGN 值下灰度图像的 PSNR 值。

| 灰度图像 | PSNR | 0.01 | 0.02 | 0.05 | 0.1 | 0.2 | 0.5 |
|---|---|---|---|---|---|---|---|
| Stones | 含噪 PSNR | 23.1302 | 20.4359 | 18.8167 | 13.6146 | 13.1454 | 12.7007 |
| | PSNR_Visu | 34.6758 | 34.2079 | 33.9043 | 29.7762 | 28.8126 | 28.2873 |
| | PSNR_Bayes | 35.0584 | 34.4402 | 34.0015 | 30.2765 | 29.6754 | 28.6541 |
| Flowers | 含噪 PSNR | 22.8302 | 20.5259 | 18.6432 | 13.7175 | 13.1765 | 12.7245 |
| | PSNR_Visu | 35.476 | 34.248 | 34.0333 | 30.9831 | 29.0134 | 26.5642 |
| | PSNR_Bayes | 35.5691 | 35.1101 | 34.9871 | 31.8712 | 30.5432 | 27.9871 |
| lena | 含噪 PSNR | 23.6444 | 20.5432 | 18.9873 | 13.8687 | 13.1123 | 12.6218 |
| | PSNR_Visu | 35.2156 | 34.1403 | 34.4532 | 30.7685 | 28.6329 | 26.5104 |
| | PSNR_Bayes | 35.524 | 35.0296 | 34.8406 | 31.128 | 29.994 | 27.0986 |

表 6.2. 使用 Symlet 4 小波时，不同 AWGN 值下彩色图像的 PSNR 值。

| 彩色图像 | PSNR | 0.01 | 0.02 | 0.05 | 0.1 | 0.2 | 0.5 |
|---|---|---|---|---|---|---|---|
| Stones | 含噪 PSNR | 25.1232 | 22.7812 | 20.7878 | 15.5677 | 13.6667 | 13.0124 |
| | PSNR_Visu | 36.5444 | 35.9143 | 32.6571 | 30.3176 | 27.7634 | 27.5541 |
| | PSNR_Bayes | 37.2342 | 36.3241 | 33.7658 | 31.4545 | 28.0154 | 27.3247 |
| Flowers | 含噪 PSNR | 24.4545 | 21.6572 | 19.9983 | 14.0231 | 13.6667 | 13.5645 |
| | PSNR_Visu | 35.3333 | 34.2343 | 33.7682 | 31.0123 | 29.6571 | 25.9812 |
| | PSNR_Bayes | 36.3452 | 35.6543 | 34.2234 | 32.7854 | 30.8763 | 26.1023 |
| lena | 含噪 PSNR | 23.7845 | 20.7786 | 19.6574 | 14.0234 | 13.0231 | 12.8794 |
| | PSNR_Visu | 36.5463 | 35.9512 | 34.7868 | 31.5554 | 29.8763 | 27.1287 |
| | PSNR_Bayes | 37.0231 | 36.4532 | 35.5445 | 32.4382 | 30.4351 | 28.3333 |

## 参考文献

[1] Andria G, Attivissimo F, Lanzolla A and Savino M 2013 *A suitable threshold for speckle reduction in ultrasound images* IEEE Trans. Instrum. Meas. **62** 2270–9

[2] Bhonsle D, Chandra V K and Sinha G R 2015 Gaussian and speckle noise removal from ultrasound images using bivariate shrinkage by dual tree complex wavelet transform *i-manager’s J. Image Process.* **2** 1–5

[3] Bhonsle D 2021 Denoising of digital images using wavelet-based thresholding techniques: a comparison cognitive behavior and human computer interaction based on machine learning algorithm *Cognitive Behavior and Human Computer Interaction Based on Machine Learning Algorithm* (New York: Wiley) 85–115

[4] Bhonsle D 2021 Quality improvement of Richardson lucy based de-blurred images using krill herd optimization *IEEE Int. Conf. on Advances in Electrical Computing Communication and Sustainable Technologies* (Piscataway, NJ: IEEE) 1–5

[5] Gonzalez R C and Woods R E 2009 *Digital Image Processing* 3rd edn (Englewood Cliffs, NJ: Prentice-Hall)

[6] Dewangan N and Bhonsle D 2013 Comparison of wavelet thresholding for image denoising using different shrinkage *Int. J. Emer. Trends Technol. Comput. Sci.* **2** 57–61

[7] Bhonsle D, Sinha G R and Chandra V K 2020 Medical image de-noising using combined bayes shrink and total variation techniques *Artificial Intelligence and Machine Learning in 2D/3D Medical Image Processing* (Boca Raton, FL: CRC Press) pp 31–52

[8] Bhonsle D, Sinha G R and Shrivastava D P 2020 Suppression of Gaussian noise using spatio-spectral total variation technique *7th IEEE Int. Conf. on Information Technology Trends* (Piscataway, NJ: IEEE) 89–93

[9] Bhonsle D and Dewangan S 2012 Comparative study of dual-tree complex wavelet transform and double density complex wavelet transform for image denoising using wavelet-domain *Int. J. Sci. Res Pub.* **2** 1–5

[10] Chandrakar N and Bhonsle D 2013 A new hybrid image denoising method using bilateral filter and DWT *Int. J. IT Eng. Appl. Sci. Res.* **2**

[11] Bhonsle D, Chandra V K and Sinha G R 2018 De-noising of CT Images using combined bivariate shrinkage and enhanced total variation technique *i-Manager’s J. Electron. Eng.* **8** 12

[12] Tiwari A and Bhonsle D 2016 Salt and pepper noise estimation and removal techniques and its performance evaluation *i-Manager’s J. Pattern Recognit.* **3** 28

[13] Tomasi C and Manduchi R 1998 Bilateral filtering for gray and color images *IEEE Int. Conf. Computer Vis.* (Piscataway, NJ: IEEE) 839–46

[14] Bhonsle D, Chandra V K and Sinha G R 2018 An optimized framework using adaptive wavelet thresholding and total variation technique for de-noising medical images *J. Adv. Res. Dyn. Control Sys* **10** 953–65

[15] Bhonsle D, Bagga J, Mishra S, Sahu C, Sahu V and Mishra A 2022 Reduction of Gaussian noise from computed tomography images using optimized bilateral filter by enhanced grasshopper algorithm *2022 Int. Conf. on Advances in Electrical, Computing, Communication and Sustainable Technologies (ICAECT)* (Piscataway, NJ: IEEE) 1–9

[16] Bhonsle D, Rizvi T, Mishra S, Sinha G R, Kumar A and Jain V K 2022 Reduction of ultrasound images using combined bilateral filter & median modified wiener filter *2022 Int. Conf. on Advances in Electrical, Computing, Communication and Sustainable Technologies (ICAECT)* (Piscataway, NJ: IEEE) 1–6

[17] Pan Q, Zhang L, Dai G and Zhang H 1999 Two denoising methods by wavelet transform *IEEE Trans. Signal Process.* **47** 3401–6

[18] Chang S G, Yu B and Vetterli M 2000 用于图像去噪和压缩的自适应小波阈值 *IEEE Trans. Image Process.* **9** 1532–46

[19] Chen G Y, Bui T D and Krzyzak A 2004 使用邻域小波系数的图像去噪 *IEEE Int. Conf. on Acoustics, Speech, and Signal Processing* (Piscataway, NJ: IEEE) 917–20

[20] Pizurica A, Philips W, Lemahieu I and Acheroy M 2003 一种用于医学成像的多功能小波域噪声滤波技术 *IEEE Trans. Med. Imaging* **22** 323–31

[21] Sveinsson J R and Benediktsson J A 2002 用于SAR图像斑点抑制的双密度小波变换 *IEEE Int. Geoscience and Remote Sensing Symp. Toronto* (Piscataway, NJ: IEEE) 113–5

[22] Dengwen Z and Xiaoliu S 2008 使用分块阈值的图像去噪 *IEEE Congress on Image and Signal Processing* (Sanya, Hainan, China) pp 335–8

[23] Zhang M and Gunturk B K 2008 用于图像去噪的多分辨率双边滤波 *IEEE Trans. Image Process.* **17** 2324–33

[24] Luisier F and Blu T 2008 SURE-LET多通道图像去噪：跨尺度正交小波阈值 *IEEE Trans. Image Process.* **17** 482–92

[25] Zhang W, Yu F and Guo H M 2009 用于图像去噪的改进自适应小波阈值 *IEEE Chinese Control and Decision Conf.* (Piscataway, NJ: IEEE) 5958–63

[26] Kongo R M, El-Kadmiri M L O, Hassanain N and Cherkaoui Md 2012 双树复小波在医学超声图像恢复中的应用 *IEEE Int. Conf. on Multimedia Computing and Systems* (Piscataway, NJ: IEEE) 297–303

[27] Hassan H and Saparon A 2011 基于离散小波变换的静态图像去噪 *IEEE Int. Conf. on System Engineering and Technology* (Piscataway, NJ: IEEE) 188–91

[28] Iqbal Z, Ghafoor A and Siddiqui A M 2013 使用双树复小波变换和非局部均值的卫星图像分辨率增强 *IEEE Geosci. Remote Sens. Lett.* **10** 451–5

## 第7章

## mpMRI中前列腺外周带和中央腺体区域的癌症分割：与深度神经网络U-Net及其改进模型的比较分析

Anil B Gavade, Rajendra B Nerli, Pushkar Bansidhar Patil, Richa Ravi Siddannavar, Venkata Siva Prasad Bhagavatula and Priyanka A Gavade

前列腺癌是影响全球男性的一种高发且重大的健康问题，需要及时检测和有效治疗。遗传和环境因素导致了其发展，强调了定期筛查和基因检测对于早期诊断的重要性。多参数磁共振成像（mpMRI）作为前列腺癌的诊断工具显示出巨大潜力，能够识别和表征前列腺外周带（PZ）和中央腺体（CG）内的癌变病灶。本文提出了一种利用基于深度学习的分割和分类算法进行前列腺癌分析的新方法。分割任务准确勾勒出mpMRI体积中的PZ和CG区域，而分类任务则区分良性和恶性前列腺组织。对包括U-Net、3D U-Net、V-Net和nnU-Net在内的各种深度学习架构的比较评估表明，nnU-Net在准确分割PZ和CG区域内的前列腺癌方面表现出优越的性能。此外，对基于深度学习的分类框架的比较分析突出显示ResNet-50是具有最高准确率的领先模型。这些发现证明了深度学习技术（特别是用于分割的nnU-Net和用于分类的ResNet-50）的能力，能够提高使用mpMRI进行前列腺癌诊断和治疗规划的精确度和效率，最终改善患者的治疗结果。

### 7.1 引言

前列腺在男性生殖系统的功能中起着至关重要的作用，其特点是体积小、呈核桃状结构。前列腺位于膀胱下方，直肠前方。描述健康成年前列腺的大小涉及其尺寸和重量。平均而言，正常的成年前列腺通常长约3-4厘米，宽约3-4厘米，高约2-3厘米。健康前列腺的重量通常在20-30克之间。其主要功能围绕着产生和分泌液体，这是精液的重要组成部分。这种液体在射精过程中起到滋养、保护和促进精液运输的作用。此外，前列腺包含负责尿液通过的尿道，其肌肉收缩有助于尿液流动。鉴于其位置，前列腺在与男性生殖和泌尿系统相关的功能中起着关键作用。

尽管其直接关系尚未得到证实，但年龄、荷尔蒙失衡、肥胖、遗传因素、炎症、生活方式选择、种族、民族以及接触某些有毒环境等多种因素被认为是前列腺疾病的潜在原因。当地列腺增大时，它会对尿道施加压力，导致尿液流动受阻。这可能导致尿急、尿流弱、排尿困难，以及在某些情况下尿失禁等症状。值得注意的是，某些神经系统疾病也可能导致尿失禁，即无法有效控制尿液流动。重要的是，并非所有接触这些风险因素的男性都会患上前列腺疾病，而一些未接触这些风险因素的男性仍可能患上前列腺疾病。因此，定期筛查、早期发现和适当的医疗护理在管理男性健康和解决任何潜在疾病方面起着至关重要的作用。

各种前列腺疾病包括良性前列腺增生（BPH）、前列腺炎、前列腺癌、前列腺上皮内瘤变（PIN）、前列腺脓肿和前列腺结石。前列腺癌的特征是前列腺内细胞的恶性生长，是男性中最常见的癌症之一。尽管前列腺癌在早期阶段可能没有症状，但随着病情进展，它可能导致尿液症状、尿液或精液中带血、勃起功能障碍和骨痛。根据国际癌症研究机构（IARC）的数据，前列腺癌是全球男性中诊断数量第二高的癌症，也是男性癌症相关死亡的第五大主要原因。2020年的全球估计显示，约有140万例新的前列腺癌病例和约37.5万例死亡。在印度，前列腺癌约占男性所有癌症病例的7%-10%，由于生活方式的改变、诊断技术的改进和意识的提高，其发病率正在上升。

前列腺位于骨盆深处，就在膀胱下方，并环绕尿道。由于其体积小、与邻近组织相似、个体间大小的自然差异以及呼吸过程中膀胱和肠道运动引起的运动伪影，对前列腺进行成像存在挑战。

X射线成像不足以详细显示软组织，而超声成像在捕捉腺体后部方面存在局限性。MRI被广泛认为是一种有效的成像技术，尽管它在患者定位和图像解释方面存在限制。PET成像可以显示恶性组织的扩散，而活检是检测癌症的另一种诊断工具。考虑到其提供详细软组织信息的能力，MRI通常被用作初步的临床检查。专门的成像技术，如经直肠超声和多参数MRI（mpMRI），被用于前列腺成像。在本章的背景下，mpMRI图像被用于研究前列腺图像。所提出的用于图像分割和分类的架构如图7.1所示。

为了应对分析MRI图像和区分不同类型前列腺组织的困难，已经广泛研究了众多深度学习方法。这些技术主要集中在准确分割腺体和精确分类恶性组织。mpMRI包含一系列序列，例如T2加权图像，有助于可视化前列腺的解剖结构，包括中央带、外周带和移行带，从而检测异常或病灶。另一个序列是弥散加权成像（DWI），它提供了对前列腺组织内水分子运动的见解，有助于细胞层面的理解。源自DWI的表观弥散系数（ADC）图量化了水分子的运动，与较高细胞密度相关的较低ADC值可能表明存在恶性生长。此外，动态对比增强（DCE）成像用于可视化组织的血流，帮助检测血流增加并对病灶进行分类。多参数MRI图像中存在的丰富信息需要使用能够准确分割腺体的算法，尽管其位置和大小具有挑战性，以确保分类的高准确性。

![图7.1. mpMRI图像癌症分割与分类。](img/46264a05a534b6eda30404030d74db15_175_0.png)

图7.1. mpMRI图像癌症分割与分类。

### 7.2 文献综述

Hassan *et al* [1] 提出了一种新颖的自动化分类算法，利用深度学习方法从超声和MRI图像中检测前列腺癌。在超声图像上达到的最高准确率为97%，而在MRI图像上为80%，并且通过与浅层机器学习算法融合，性能得到了进一步提升。

Mirasol *et al* [2] 实现了一个可重复的框架，使用带有批归一化的U-Net从标注的表观扩散系数图中分离前列腺癌病变，达到了0.47（0.44–0.49）的Dice分数。

Fernandez-Quilez [3] 探索了针对前列腺癌MRI应用中有限数据场景量身定制的深度学习算法，包括用于分割和病变重要性分类的生成对抗网络（GAN），以及用于解决数据不平衡的自编码器（AE）。所提出的基于AE的框架达到了73.90 DSC和0.79 AUC的结果。

Zhao *et al* [4] 在多中心bpMRI上开发了深度学习模型，以准确检测前列腺癌，在AUC和特异性方面超越了专家放射科医生的PIRADS评估表现，仅在一个外部验证队列中除外。

Daneshvar *et al* [5] 利用深度学习检测和分级系统对主动监测（AS）患者的mpMRI进行评估，以评估病变动态并关联发现与疾病进展。进展者显示出高风险病变和疾病负担的增加，而持续存在高风险病变的患者具有更高的进展风险。

Zaridis *et al* [6] 提出了一种基于深度学习的裁剪流程，使用U-Net来改善前列腺外周带分割。裁剪显著提高了所有三个网络的分割性能，通过Dice分数、Hausdorff距离、敏感性和平均表面距离来衡量，改进范围从13%到34%。

Chun *et al* [7] 评估了CNN算法（ResNet50、InceptionV3、VGG16）的性能。在从TCIA数据源获得的620个图像样本上进行了前列腺癌检测。测试模型的准确率排名如下：VGG16以95.56%的准确率最高，ResNet50为86.67%，InceptionV3为85.56%。

Mehralivand *et al* [8] 旨在创建一个级联深度学习系统，利用双参数前列腺MRI和PI-RADS来检测和分类前列腺异常，以辅助放射科医生。该算法达到了56.1%的敏感性、62.7%的阳性预测值（PPV）和37.3%的假发现率。病变分割的DSC中位数为0.359，PI-RADS的分类准确率为30.8%。

Ye *et al* [9] 引入了一种名为PSP-Net+VGG16的深度学习网络用于诊断前列腺肿瘤，其分割Dice指数达到了91.3%。使用VGG16的分类准确率和识别率分别为87.95%和87.33%。

Hosseinzadeh *et al* [10] 设计了一个深度学习框架，用于从bpMRI中推测PI-RADS≥4病变和Gleason>6病变。深度学习在PI-RADS≥4病变检测中达到了87%的敏感性，平均每患者1个假阳性（FP），AUC为0.88。Gleason>6病变检测的敏感性为85% @ 1 FP，而专家放射科医生共识小组为91% @ 0.3 FP。

Hu *et al* [11] 涉及396名前列腺癌患者，并创建了四个深度学习模型：PM1、PM2、AM1和AM2。使用表观扩散系数和T2加权图像的模型在内部验证和测试数据集上均优于预训练模型（PM1和PM2），在前列腺癌分类和分级方面达到了更高的AUC和κ值。

Koonamparmpath *et al* [12] 总结了CNN在前列腺癌检测和诊断的各种自动处理任务中的应用。基于深度学习的研究在准确性方面优于传统的患者预后技术。

Roest *et al* [13] 使用了一个包含1513名接受bpMRI检查患者的多中心数据集。在先前和当前研究数据上训练机器学习分类器，显示出比仅使用当前研究（AUC 0.73）更高的诊断准确性（AUC 0.81）。添加临床变量进一步提高了性能（AUC 0.86）。

Bleker *et al* [14] 使用了一个包含524个前列腺癌病变的bpMRI多中心研究，DLM自动固定VOI方法与手动分割（0.62）相比，达到了显著更高的AUC（0.76）。

Pelliceravero *et al* [15] 使用了两个数据集，该研究在mpMRI测试中取得了出色的病变水平AUC、敏感性和特异性结果。该模型在病变水平和患者水平评估中均优于放射科医生。

Salvi *et al* [16] 开发了一种基于MR图像的自动混合方法用于前列腺分割，取得了优异的结果，平均Dice分数为0.851，Hausdorff距离为7.55 mm。

Künzel *et al* [17] 评估了五位专家对前列腺癌病例的自主放疗计划，不同步骤的接受率在66%到90%之间。

Fan *et al* [18] 包括252名接受MP-MRI检查的患者。在六种分类器中，RF在不同诊断组中表现最佳，SVM在特定组中表现最佳。DCE特征在每组模型中，无论在数量还是重要性方面均排名第一。

Quihui-Rubio *et al* [19] 观察到，在MRI图像上训练的六个深度学习模型中，R2U-Net模型在分割所有区域时获得了最高分数：Dice（0.869）、Jaccard（0.782）和均方误差（0.00013）。

Jing *et al* [20] 观察到，结合全前列腺和病变特征以及PI-RADS的影像组学特征，在预测临床显著前列腺癌方面优于单独的主观评估，这通过ROC分析、NRI和DCA得到了证实。

Banerjee *et al* [21] 创建了一个包含三个卷积层和两个全连接层的集成模型，在由40名患者组成的数据集上评估时，达到了72%的准确率和0.76的AUC。此外，他们的Q-learning代理达到了73%的准确率和0.73的AUC。

Adams *et al* [22] 使用了158张专家标注的前列腺MRI。分割模型达到了以下分数：中央腺体——DSC/HD/ASD为0.88/18.3/2.2，外周带——0.75/22.8/1.9，前列腺癌——0.45/36.7/17.4。

Li *et al* [23] 开发了一种名为RMANet的多模态CNN，用于区分前列腺癌临床严重程度等级。他们的模型达到了0.84的AUC，优于其他经典和近期方法。

Tyagi *et al* [24] 在他们的研究中利用深度学习和计算机视觉来改进病理计算机辅助诊断系统。他们在完全标注的数据集上证明了其方法的有效性。

Twilt *et al* [25] 提供了用于识别和分类前列腺癌病变的AI算法概述。他们发现队列大小存在异质性，并且有限的证据强烈支持AI应用在前列腺癌（PCa）中的临床有效性。

Cipollari *et al* [26] 回顾了170次mpMRI扫描。读者间一致性为中等，有经验和无经验的读者在PCa检出率方面相似。

Hu *et al* [27] 对217名患者进行了回顾性研究。通过利用来自疾病扫描的迁移学习，增强了深度卷积神经网络（DCNN）在前列腺癌检测中的有效性。

Collado [28] 使用ResNext101 3D作为编码器，Unet3D作为解码器来实现他们的方法。U-Net 3D模型提供了最佳结果。

Yin [29] 研究了针对每个前列腺区域的机器学习分类器。CNN在AS区域效果最佳，而集成算法在PZ和TZ区域效果最佳。

Van Sloun *et al* [30] 采用深度学习技术，使用来自三台不同机器的数据集，对前列腺带和移行带进行自动分割，自动分割的Jaccard指数达到了0.93。

这些研究强调了深度学习方法在前列腺癌分割和分类方面的进展，与传统方法相比，展示了更高的准确性和性能。

### 7.3 材料

#### 7.3.1 数据集详情

算法在**Dell Precision Tower 5810工作站**上实现，规格为Xeon CPU、512 GB SSD、32 GB RAM、2 TB HDD和8 GB Quadro P4000 Nvidia GPU。用于检查算法性能的数据集如下。

**Promise12数据集：**

- PROMISE12 [31] 数据集是一个免费访问的数据集，专门创建用于评估前列腺磁共振成像（MRI）分割算法的有效性。目标是评估算法在从多参数MRI扫描中准确勾勒前列腺及其外周带方面的有效性。
- 该数据集包含T2加权MRI扫描和相应的地面真值分割掩模，涵盖了从50名患者获得的信息被诊断为前列腺癌的患者。它为研究人员提供了一个全面的数据集合，用于分析和开发前列腺MRI分割算法。

-   PROMISE12数据集因其在众多研究中的应用而闻名，已成为评估前列腺MRI分割算法精度和可靠性的广泛认可基准。研究人员依赖该数据集来评估和比较其算法方法在该领域的准确性和鲁棒性。

## ProstateX数据集：

-   ProstateX [32]数据集包含与前列腺相关的多参数MRI扫描和临床数据汇编，专门针对前列腺癌的检测和诊断。
-   在该数据集中，可以找到扩散加权MRI、磁共振波谱数据、T2加权MRI和动态对比增强MRI。此外，它还包含相关信息，如前列腺体积、前列腺特异性抗原（PSA）水平以及前列腺癌存在与否的指征。
-   ProstateX数据集的创建是ProstateX挑战赛的一部分，该挑战赛旨在开发基于MRI数据的前列腺癌计算机辅助诊断系统。因此，它成为致力于前列腺癌检测和分类的研究人员的重要资源。ProstateX数据集分为两个不同的子集，每个子集服务于特定目的：
-   Prostate3T数据集：该子集侧重于使用3特斯拉（3T）MRI扫描仪获取的多参数磁共振成像（mp-MRI）扫描。它包括前列腺的扩散加权MRI、T2加权MRI和动态对比增强MRI扫描。Prostate 3T数据集的主要目标是促进用于前列腺癌检测的计算机辅助诊断（CAD）算法的开发和评估。虽然该子集的具体大小和内容可能有所不同，但它通常包含大量的患者病例。
-   ProstateDx数据集：该子集专门用于利用活检信息诊断前列腺癌。它包含在mp-MRI扫描后接受活检的患者数据。ProstateDx数据集提供了关于不同活检核心中癌症存在与否的关键细节。其主要作用在于评估和验证用于前列腺癌诊断的CAD算法的性能。

#### 7.3.2 参考仓库详情

### 分割模型：

1.  U-Net：GitHub仓库[33]包含一个专门为PROMISE12挑战赛设计的U-Net实现。该挑战赛专注于MRI图像中的前列腺分割。仓库中提供的代码允许在PROMISE12数据集上训练和评估U-Net模型。
2.  3D U-Net：GitHub仓库[34]实现了用于3D MRI体积前列腺分割的3D U-Net架构。该仓库包括用于数据预处理、模型训练和评估分割性能的代码。它还提供预训练模型和示例使用脚本。
3.  V-Net：用于医学图像分割的V-Net架构可以在名为VNet [35]的GitHub仓库中找到。该仓库提供了V-Net模型的实现，以及在不同数据集上进行训练和测试的代码。它还提供预训练模型、评估脚本和使用说明。
4.  nnU-Net：GitHub仓库[36]致力于nnU-Net，这是一个为医学图像分割开发的先进深度学习框架。该仓库提供了一套全面的代码、说明和示例笔记本，以促进将nnU-Net用于各种医学图像分割任务。它包含预处理技术、模型训练流程和推理管道等基本组件。

**分类模型：**
对于医学图像分类工作，GitHub仓库提供了一系列专门构建的分类模型[37]。这些模型专门设计以满足医学图像分类任务的独特要求。该仓库包含用于在医学图像数据集上训练和评估基于卷积神经网络（CNN）模型的文档齐全的代码。此外，它还提供预训练模型、数据预处理工具和示例脚本，以方便使用和定制。

### 7.4 方法论

#### 7.4.1 分割模型

-   **U-Net**
    U-Net [38]是一个用于图像分割目的的深度学习框架，特别是在生物医学领域。由Ronneberger等人于2015年发表的题为“U-Net: Convolutional Networks for Biomedical Image Segmentation”的原始研究论文介绍了这一架构（图7.2）。

    U-Net背后的主要概念涉及使用全卷积神经网络直接为输入图像生成分割掩码。与依赖预处理步骤、特征提取和分类的传统方法不同，U-Net能够通过从数据中学习无缝地执行所有这些任务。

    ![](img/46264a05a534b6eda30404030d74db15_181_0.png)

    图7.2. U-Net架构。

    U-Net架构包含以下组件：

    1.  **收缩路径（编码器）：** U-Net架构遵循编码器-解码器设计。编码器路径通过多层3×3卷积滤波器捕获图像的上下文信息，并结合2×2最大池化操作来提取特征并降低分辨率。为确保非线性，在每个卷积层之后以端到端的方式应用修正线性单元（ReLU）激活函数。
    2.  **扩展路径（解码器）：** 相反，解码器路径利用上采样层和3×3卷积滤波器，从编码器路径获得的特征中重建分割掩码。每个上采样层与一个2×2转置卷积层配对，将特征分辨率加倍。
    3.  **跳跃连接：** 在编码器和解码器路径的相应层之间创建跳跃连接，以恢复编码过程中丢失的空间信息。这些连接将来自两个路径的特征图连接起来，使解码器能够利用来自编码器的空间信息。
    4.  **输出层：** U-Net架构的最后一层是一个1×1卷积层，它为输入图像中的每个像素生成一个概率图。该图表示该像素属于特定类别的可能性，从而促进分割任务。

    总体而言，U-Net在处理大图像的同时能够准确执行分割，使其适用于细胞分割、道路分割和生物医学图像分割等多种应用。跳跃连接的引入使U-Net能够通过在整个网络中保留空间信息来处理具有不同大小和形状的对象。

-   **3D-Unet**
    3D U-Net [39]是U-Net架构的一个变体，由Çiçek *等人*于2016年提出，作为体积分割任务的解决方案。它专门针对3D医学图像，这些图像表示为2D切片的堆栈。通过直接为3D输入体积生成分割掩码，3D U-Net在医学图像分析中被证明具有优势。模型架构如图7.3所示。

    ![](img/46264a05a534b6eda30404030d74db15_182_0.png)

    图7.3. 3D U-Net架构。

    3D U-Net的结构与原始U-Net非常相似，但进行了调整以处理3D体积。值得注意的是，它采用3D卷积滤波器而不是2D滤波器，以实现对体数据的有效处理。3D U-Net架构包含以下组件：

    1.  **收缩路径（编码器）：** 此阶段涉及多层3×3×3卷积滤波器，后跟2×2×2最大池化操作，用于特征提取和分辨率降低。在每个卷积层中都可以观察到修正线性单元（ReLU）激活函数的存在。
    2.  **扩展路径（解码器）：** 从编码器路径获得的特征经过上采样层和3×3×3卷积滤波器以重建分割掩码。每个上采样层之后是一个2×2×2转置卷积层，将特征分辨率加倍。
    3.  **跳跃连接：** 3D U-Net中使用了跳跃连接，类似于U-Net，用于连接编码器和解码器路径的相应层。这些连接沿深度、高度和宽度维度连接特征图，有助于恢复在收缩路径中丢失的空间信息。
    4.  **输出层：** 最后一层包含一个1×1×1的3D卷积层，为输入体积中的每个体素生成概率图，表示体素分类的可能性。

    总体而言，3D U-Net为3D体积分割提供了一个强大的架构，特别是在医学图像分析中。它在各种分割任务中已被证明是有效的。通过利用3D卷积滤波器，3D U-Net在所有三个维度上捕获空间信息，这是体积分割图像中准确分割的关键方面。

# 使用Python进行图像处理

##### V-Net

V-Net [40] 是一个专门为3D图像分割任务开发的深度学习框架。该架构由Milletari等人于2016年在题为《V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation》的研究论文中提出，采用全卷积神经网络直接为3D输入体生成分割掩码。

与依赖预处理、特征提取和分类相结合的传统方法不同，V-Net能够以端到端的方式无缝地学习并执行所有这些任务。V-Net遵循编码器-解码器设计，类似于U-Net。然而，V-Net并未采用跳跃连接来合并编码器和解码器的特征，而是利用3D卷积残差网络（ResNet）来促进信息在整个网络中的传播。模型架构如图7.4所示。

具体来说，V-Net架构包含以下组件：

1.  **编码路径：** 输入体经过多层3D卷积滤波器和最大池化操作，以提取特征并降低分辨率。
2.  **残差块：** 一系列基于3D卷积层构建的残差块被用于学习输入体的深层表示。每个残差块包含两个卷积层和一个绕过这些卷积层的跳跃连接。

![](img/46264a05a534b6eda30404030d74db15_183_0.png)

图7.4. VNet架构。

3.  **解码路径：** 从编码路径获得的特征通过一系列上采样层和3D卷积滤波器，以重建分割掩码。每个上采样层之后都跟着一个3D反卷积层，用于增强特征分辨率。
4.  **输出层：** 该网络的最后一层由一个1×1×1的3D卷积层组成，为输入体中的每个体素生成一个概率图。该图表示该体素属于特定类别的可能性。

V-Net架构擅长高效、准确地处理大型3D医学图像，使其非常适合各种医学图像分割任务。

##### nnU-Net

nnU-Net（No New-Net）[41] 是一个明确为医学图像分割设计的深度学习框架。Isensee *等人*在他们2021年发表的论文《nnU-Net: Self-adapting Framework for U-Net-based Medical Image Segmentation》中介绍了这种方法（图7.5）。

nnU-Net旨在通过对著名的U-Net架构进行适应性调整，为医学图像分割提供一个通用且高效的解决方案。nnU-Net的核心概念围绕着对不同分割任务和数据集的适应性。它包含几个关键组件，包括预处理、U-Net架构、训练策略和后处理。

nnU-Net架构由以下组件构成：

1.  **预处理：** 在预处理阶段，输入的医学图像经过归一化和尺寸调整，以确保一致的尺寸和分辨率。这一步有助于提升分割过程中的性能。
2.  **U-Net架构：** nnU-Net架构建立在U-Net架构之上，并引入了修改以进一步优化性能。它将收缩路径和扩展路径分成独立的模块，每个模块包含卷积层、批归一化和ReLU激活函数。块和滤波器的数量可以根据分割任务的复杂性进行调整。

![](img/46264a05a534b6eda30404030d74db15_184_0.png)

3.  **训练：** 训练过程遵循多阶段方法，首先使用一小部分数据来初始化模型的权重。后续阶段在逐渐增大的数据子集上进行训练，允许进行微调并防止过拟合。这种策略增强了模型的泛化能力。
4.  **后处理：** 为了优化输出的分割图，nnU-Net应用了后处理技术。这一步包括移除小的孤立区域，并确保最终分割图平滑且连续。

总之，nnU-Net为医学图像分割提供了一个稳健且适应性强的解决方案。其在处理不同数据集和分割挑战方面的灵活性，使其非常适合医学成像领域的各种应用。多阶段训练策略和后处理的使用进一步提升了模型的性能，使nnU-Net成为医学图像分割的最先进架构。

#### 7.4.2 分类模型

##### ResNet-50

1.  ResNet50 [42] 通过引入残差连接来对抗退化问题，从而革新了深度神经网络。这些跳跃或快捷连接允许网络学习残差映射，而不是完全专注于学习预期的底层映射。ResNet-50模型架构如图7.6所示。
2.  ResNet50架构包含多个残差块，这些残差块充当构建模块。每个残差块由卷积层和一个将输入加到输出的快捷连接组成。这种创新设计有效地解决了梯度消失问题，并促进了深度网络的训练。
3.  ResNet50以其50层的深度脱颖而出，超越了VGG16或GoogLeNet等先前的架构。这种增加的深度能够实现更精确的特征提取和改进的表示学习，从而在困难的视觉识别任务上表现出色。
4.  从其在2015年ImageNet大规模视觉识别挑战赛（ILSVRC）中的卓越成就可以看出，ResNet50超越了人类水平的准确率。因此，其预训练权重已被广泛采用，用于各种计算机视觉应用中的迁移学习。

![](img/46264a05a534b6eda30404030d74db15_185_0.png)

##### MobileNet

1.  MobileNet [43] 专为部署在计算资源有限的设备上而设计。其主要目标是在模型大小、计算效率和准确率之间取得平衡。MobileNet模型架构如图7.7所示。
2.  MobileNet采用的关键技术之一是深度可分离卷积。这些卷积将标准卷积分解为两部分：在单个通道上操作的深度卷积，以及跨通道组合信息的逐点卷积。这种分解在不牺牲表达能力的情况下，显著减少了参数量和计算成本。
3.  通过利用深度可分离卷积，MobileNet能够在资源受限的设备上实现高效推理，使其非常适合实时应用。
4.  值得注意的是，MobileNet有多个版本，如MobileNetV1、MobileNetV2和MobileNetV3，每个版本都在准确率和效率方面进行了改进。

![](img/46264a05a534b6eda30404030d74db15_186_0.png)

**图7.7.** MobileNet架构。

##### DenseNet201

1.  DenseNet201 [44] 是原始DenseNet架构的扩展版本，旨在增强跨层的特征共享和流动（图7.8）。
2.  它采用前馈方式在每一层之间建立直接连接，形成密集连接，从而解决梯度消失问题并促进更强的特征传播。
3.  为了促进更快的收敛并提升性能，DenseNet201集成了修正线性单元（ReLU）激活和批归一化。值得注意的是，即使参数比其他架构更少，DenseNet201在图像分类任务中也表现出令人印象深刻的性能。
4.  其显著优势包括捕捉复杂特征和获取判别性表示的能力。

![](img/46264a05a534b6eda30404030d74db15_187_0.png)

图7.8. DenseNet201架构。

##### InceptionNetV3

1.  InceptionNetV3 [45]，也称为Inception V3，是原始Inception架构的增强版本，旨在提高计算效率同时保持高准确率水平。InceptionNetV3模型架构如图7.9所示。
2.  它引入了几个创新的架构元素，例如分解卷积，用多个较小的滤波器替代大的滤波器。这种替代在不损害性能的情况下降低了计算复杂性。
3.  为了解决梯度消失等问题并提供正则化益处，InceptionNetV3集成了辅助

#### 7.4.3 算法

**算法 1. 癌细胞检测与分类。** 输入：mpMRI 图像
输出：指示预测的癌症分类

- 步骤 1：数据集 (R) 包含 X 张图像和 Y 个标签，其中 X ∈ R 且 Y ∈ R
- 步骤 2：训练集 (Tr) 占 R 的 80%。即 Tr = 0.80 R
- 步骤 3：测试集 (Ts) 占 R 的 20%。即 Ts = 0.20 R
- 步骤 4：选择批大小 (B)，使得 B = {1, 2, 3, 4....}，并确定训练轮数 (E)
- 步骤 5：对于 i = 1 到 E：
    1. 随机选择 xy = {x1y1, x2y2, x3y3, ..., xnyn}，使得 |xy| = B 且 xy ⊆ Tr
    2. 将 xy 作为输入提供给模型
    3. 如果准确率和验证准确率有所提升，则保存模型
    4. 循环结束
- 步骤 6：使用 Ts 计算并显示 Dice 系数（用于分割）、混淆矩阵和其他指标（用于分类）

#### 7.4.4 评估指标

混淆矩阵是机器学习和统计学领域用于评估分类模型有效性的重要资源。它通过将模型的预测结果与真实标签进行比较，提供了模型预测的简洁表示。混淆矩阵通常表示为一个方阵，其维度由分类问题中的类别数量决定。例如，在一个二元分类场景中，类别标记为正类 (P) 和负类 (N)，混淆矩阵将如下所示（图 7.10）。

以下是混淆矩阵中关键组成部分的分解：
**真正例 (TP)：** 当模型准确识别出正类 (P)，且实际类别也为正类时，出现这些实例。
**假负例 (FN)：** 在这种情况下，模型错误地将负类 (N) 进行了分类，尽管实际类别是正类。
**假正例 (FP)：** 在这种情况下，模型错误地预测为正类 (P)，尽管实际类别是负类。
**真负例 (TN)：** 当模型正确预测出负类 (N)，且实际类别也为负类时，出现这些情况。

通过分析不同类别中正确和错误预测的分布，混淆矩阵能够计算和可视化各种评估指标。这些指标包括召回率（或灵敏度）、精确率、F1 分数和准确率。

**准确率：** 准确率指标评估模型的整体精确度，表明其产生正确结果的程度，由以下公式确定

$$Accuracy = \frac{TP + TN}{TP + FP + FN + TN}$$

**精确率：** 该指标表示在所有被预测为正类的实例中，准确识别出正类实例的度量，由以下公式确定

Precision = TP / (TP + FP)

**召回率：** 召回率指标衡量在所有实际为正类的实例中，正确预测出正类实例的准确率，以比例表示，由以下公式确定

Recall = TP / (TP + FN)

**F1 分数：** 它代表一个有效结合精确率和召回率的指标，利用它们的调和平均值进行计算。它被计算为精确率和召回率乘积的两倍，除以它们的和。

F1 - Score = (2 * Recall * Precision) / (Recall + Precision)

通过使用混淆矩阵，分析师和研究人员可以获得关于模型性能的宝贵见解，并识别需要改进的领域。它是评估分类模型有效性的有效手段。

### 7.5 结果

#### 7.5.1 分割结果

- **U-Net**
  使用 Promise12 数据集对前列腺癌 mpMRI 图像进行分割 [44]。采用 U-Net 模型，利用深度学习方法精确勾勒出图像中的感兴趣区域。选择的批大小为 2，训练轮数设置为 150。经过 150 轮训练后，达到了以下参数：损失为 0.0026，准确率为 0.9991，验证损失为 0.0329，验证准确率为 0.9927。这些超参数的选择对于获得 0.913 的 Dice 系数至关重要。该算法已在 PROMISE12 数据集 [44] 上进行了测试。

- **3D U-Net**
  使用 ProstateX 数据集作为基础，采用 3D U-Net 模型对前列腺癌 mpMRI 图像进行分割。为了优化模型的学习能力并实现高效的参数更新，在训练期间选择的批大小为 3。模型经历了广泛的训练过程，包含 15,000 轮训练，使其预测能够迭代改进。结果非常出色，达到了 0.926 的 Dice 系数。这些结果明确展示了 3D U-Net 模型在精确勾勒前列腺癌 mpMRI 图像中感兴趣区域方面的卓越准确性和性能。这一成就凸显了 3D U-Net 模型在临床应用中的潜力，为该领域提供了有前景的展望。该算法已在 PROMISE12 数据集 NCI-ISBI 2013 挑战赛数据集 [40] 上进行了测试。

- **V-Net**
  使用 Promise12 数据集，采用 V-Net 模型对前列腺癌 mpMRI 图像进行分割。在训练期间，使用了批大小为 4，允许模型同时处理和更新更大批次的数据参数。训练阶段包含 100 轮训练，确保对整个数据集进行多次迭代以增强模型的预测能力。值得注意的是，所取得的结果表现出色，Dice 系数为 0.926。该系数表明预测的分割结果与实际真实值之间存在高度一致性，证实了 V-Net 模型能够准确勾勒出前列腺癌 mpMRI 图像中的相关区域。该算法已在 PROMISE12 数据集 [44] 上进行了测试。

- **nnU-Net**
  该研究项目专注于应用 nnU-Net 模型对 mpMRI 前列腺扫描进行分割，旨在准确识别与前列腺癌相关的区域。nnU-Net 模型在研究前已经过预训练以增强其性能。主要目标是实现图像中癌变区域的精确勾勒。值得注意的是，nnU-Net 模型优于研究中使用的其他模型，展示了最高水平的准确性。凭借 0.951 的显著 Dice 系数，该模型表现出其预测分割与真实值之间的一致性。这些发现强调了利用预训练模型的有效性，并凸显了 nnU-Net 架构在推进前列腺癌分割任务方面的巨大潜力。本研究的结果对于通过利用 mpMRI 扫描的优势来改善前列腺癌的检测和管理具有重要意义。该算法已在 PROMISE12 数据集 ProstateX [45] 上进行了测试。

使用该数据集评估了四种不同的自动分割模型（即 U-Net、V-net、3D U-Net 和 nnU-Net）的性能。实现的性能通过参数 Dice 系数、训练轮数和处理时间进行评估。表 7.1 显示了使用 Dice 系数进行自动分割的比较分析，其中 nnU-Net 优于其他技术。

表 7.1. 使用 Dice 系数进行自动分割的比较分析。

| 模型 | U-Net | 3D U-Net | V-net | nnU-Net |
| :--- | :--- | :--- | :--- | :--- |
| **Dice 系数** | 0.913 | 0.926 | 0.949 | 0.951 |
| **训练轮数** | 150 | 15 000 | 100 | 1000 |
| **处理时间（小时）** | 2.58 | 9.25 | 20 | X¹ |

注¹ 使用了预训练模型。

#### 7.5.2 分类结果

- **ResNet50**
  ResNet50 被用作将前列腺多参数磁共振成像扫描分类为恶性（癌变）和良性（非癌变）类别的模型之一。在本研究中，使用了包含2160张图像的数据集，并将其划分为独立的训练集和测试集，批处理大小为16，对ResNet50进行了训练和评估。最终结果显示准确率为0.828。对良性样本进行分类的精确率和召回率分别为0.54和0.57，由此得出F1分数为0.70。对于恶性类别，ResNet50的召回率为0.61，精确率为0.41，F1分数为0.48。这些发现突显了该模型有效区分癌变和非癌变mpMRI扫描的能力，尽管其在两个类别上的表现有所不同（图7.11）。

- **MobileNet**
  本研究中使用的另一个模型MobileNet，被用于将mpMRI扫描分类为恶性和良性类别。与ResNet50类似，数据集被划分为训练集和测试集，模型使用批处理大小为16进行训练。最终评估显示准确率为0.818。MobileNet对良性样本分类的精确率为0.58，召回率为0.60，由此得出F1分数为0.66。对于恶性类别，该模型的精确率为0.52，召回率为0.62，F1分数为0.56。这些结果证明了MobileNet准确分类癌变和非癌变mpMRI扫描的能力，表明其在此分类任务上具有良好的性能（图7.12）。

- **DenseNet201**
  研究中使用的另一个模型DenseNet201，旨在将mpMRI扫描分类为恶性和良性类别。使用包含2160张图像的数据集，批处理大小为5进行训练，DenseNet201达到了0.809的准确率。对良性样本分类的精确率和召回率分别为0.58和0.62，由此得出F1分数为0.68。对于恶性类别，该模型的精确率为0.51，召回率为0.63，F1分数为0.56。这些发现突显了DenseNet201在准确区分癌变和非癌变mpMRI扫描方面的潜力，尽管其在两个类别上的表现略有差异（图7.13）。

- **InceptionV3**
  本研究中使用的最后一个模型InceptionV3，被用于将mpMRI扫描分类为恶性和良性类别。使用批处理大小为16和包含2160张图像的数据集进行训练，达到了0.819的准确率。对良性样本分类的召回率和精确率分别为0.59和0.57，由此得出F1分数为0.62。对于恶性类别，该模型的精确率、召回率和F1分数分别记录为0.54、0.59和0.56。这些结果证明了InceptionV3在准确分类癌变和非癌变mpMRI扫描方面的潜力，且两个类别的表现相对一致（图7.14）。

表7.2展示了用于将mpMRI分类为良性和恶性的四种分类模型的比较分析。通过准确率、精确率、召回率和F1分数等参数评估算法的分类性能，CNN ResNet-50分类模型优于其他模型。

表7.2. 分类模型比较分析。

| 模型名称 | 准确率 | 精确率（良性） | 精确率（恶性） | 召回率（良性） | 召回率（恶性） | F1分数（良性） | F1分数（恶性） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ResNet-50** | 0.828 | 0.54 | 0.57 | 0.70 | 0.41 | 0.61 | 0.48 |
| **MobileNet** | 0.818 | 0.58 | 0.60 | 0.66 | 0.52 | 0.62 | 0.56 |
| **DenseNet201** | 0.809 | 0.58 | 0.62 | 0.68 | 0.51 | 0.63 | 0.56 |
| **InceptionV3** | 0.819 | 0.57 | 0.59 | 0.62 | 0.54 | 0.59 | 0.56 |

### 7.6 结论

对用于多参数磁共振成像（mpMRI）中前列腺区域分割和分类的深度神经网络架构进行比较分析，为其在前列腺癌诊断和治疗中的性能和潜在应用提供了重要见解。所评估的分割模型，包括U-Net、V-Net、3D U-Net和nnUNet，在勾勒前列腺外周带和中央腺体区域方面展示了不同程度的准确性。同样，分类模型ResNet50、MobileNet、DenseNet201和InceptionNetV3在区分良性和恶性肿瘤方面表现出相当的能力。这些发现突显了深度学习技术在提高使用mpMRI进行前列腺癌分析的精确度和有效性方面的重要性。该领域的进一步发展有望提高诊断准确性，协助制定治疗方案，并最终改善患者预后。持续的研究和开发深度学习方法对于释放这些模型在前列腺癌管理中的全部潜力至关重要。

#### 7.6.1 未来工作展望

人工智能在通过分割和分类进行前列腺癌分析方面前景广阔。人工智能技术的进步，如深度学习和卷积神经网络，可以提高检测前列腺癌的准确性和效率，从而实现早期诊断和干预，以改善患者预后。将人工智能与多模态数据整合，并改进现有模型（如nnU-Net和ResNet-50），可以进一步提升性能。持续的研究旨在彻底改变前列腺癌的诊断和治疗，从而提高精确度和个性化护理水平。在深度学习方法上的持续研究和开发，对于释放这些模型在前列腺癌管理中的全部潜力至关重要。

## 参考文献

[1] Hassan M R, Islam M F, Uddin M Z, Ghoshal G, Hassan M M, Huda S and Fortino G 2022 Prostate cancer classification from ultrasound and MRI images using deep learning based explainable artificial intelligence *Future Gener. Comput. Sys.* **127** 462–72
[2] Mirasol I V O, Abu P A R and Reyes R S 2022 Construction of a repeatable framework for prostate cancer lesion binary semantic segmentation using convolutional neural networks *Int. J. Adv. Comput. Sci. Appl.* **13** 1
[3] Fernandez-Quilez A 2022 Deep learning for an improved diagnostic pathway of prostate cancer in a small multi-parametric magnetic resonance data regime *Doctoral Thesis* University of Stavanger
[4] Zhao L *et al* 2022 A deep learning approach for predicting clinically significant prostate cancer: a retrospective, multicentre study *Eur. J. Nucl. Med. Mol. Imaging* **50** 727–41
[5] Daneshvar M *et al* 2022 PD40-05 Deep learning based assessment of prostate lesion dynamics on multiparametric MRI during active surveillance *J. Urol.* **207** e685
[6] Zaridis D, Mylona E, Tachos N, Marias K, Tsiknakis M and Fotiadis D I 2022 A smart cropping pipeline to improve prostate's peripheral zone segmentation on MRI using deep learning *EAI Endorsed Trans. Bioeng. Bioinform.* **1** e3
[7] Chun C W, Yousir N T, Abdulameer S M, Mostafa S A and Hezam A A 2022 Deep learning approach for predicting prostate cancer from MRI images *J. Soft Comput. Data Min.* **3** 1–9
[8] Mehralivand S *et al* 2022 A cascaded deep learning-based artificial intelligence algorithm for automated lesion detection and classification on biparametric prostate magnetic resonance imaging *Acad. Radiol.* **29** 1159–68
[9] Ye L Y, Miao X Y, Cai W S and Xu W J 2022 Medical image diagnosis of prostate tumor based on PSP-Net+ VGG16 deep learning network *Comput. Methods Programs Biomed.* **221** 106770
[10] Hosseinzadeh M, Saha A, Brand P, Slootweg I, de Rooij M and Huisman H 2022 Deep learning-assisted prostate cancer detection on bi-parametric MRI: minimum training data size requirements and effect of prior knowledge *Eur. Radiol.* 1–11
[11] Hu L, Zhou D W, Guo X Y, Xu W H, Wei L M and Zhao J G 2022 Adversarial training for prostate cancer classification using magnetic resonance imaging *Quant. Imaging Med. Surg.* **12** 3276
[12] Koonamparampath M, Shah R, Sundvesha M and Ugale M 2022 A review on prostate cancer detection using CNN *Int. J. Res. Appl. Sci. Eng. Technol. (IJRASET)* **10** 948–53
[13] Roest C, Kwee T C, Saha A, Fütterer J J, Yakar D and Huisman H 2023 AI-assisted biparametric MRI surveillance of prostate cancer: feasibility study *Eur. Radiol.* **33** 89–96
[14] Bleker J, Kwee T C, Rouw D, Roest C, Borstlap J, de Jong I J, Dierckx R A, Huisman H and Yakar D 2022 A deep learning masked segmentation alternative to manual segmentation in biparametric MRI prostate cancer radiomics *Eur. Radiol.* **32** 6526–35
[15] Pellicer-Valero O J, Marenco Jimenez J L, Gonzalez-Perez V, Casanova Ramon-Borja J L, Martin Garcia I, Barrios Benito M, Pelechano Gomez P, Rubio-Briones J, Rupérez M J and Martin-Guerrero J D 2022 Deep learning for fully automatic detection, segmentation, and Gleason grade estimation of prostate cancer in multiparametric magnetic resonance images *Sci. Rep.* **12** 2975
[16] Salvi M, De Santi B, Pop B, Bosco M, Giannini V, Regge D, Molinari F and Meiburger K M 2022 Integration of deep learning and active shape models for more accurate prostate segmentation in 3D MR images *J. Imaging* **8** 133
[17] Künzel L A, Nachbar M, Hagmüller M, Gani C, Boeke S, Wegener D, Paulsen F, Zips D and Thorwarth D 2022 Clinical evaluation of autonomous, unsupervised planning integrated in MR-guided radiotherapy for prostate cancer *Radiother. Oncol.* **168** 229–33
[18] Fan X *et al* 2022 Multiparametric MRI and machine learning based radiomic models for preoperative prediction of multiple biological characteristics in prostate cancer *Front. Oncol.* **12** 839621
[19] Quihui-Rubio P C, Ochoa-Ruiz G, Gonzalez-Mendoza M, Rodriguez-Hernandez G and Mata C 2022 Comparison of automatic prostate zones segmentation models in MRI images using U-net-like architectures *Mexican Int. Conf. on Artificial Intelligence (Cham: Springer Nature)* pp 282–96
[20] Jing G, Xing P, Li Z, Ma X, Lu H, Shao C, Lu Y, Lu J and Shen F 2022 Prediction of clinically significant prostate cancer with a multimodal MRI-based radiomics nomogram *Front. Oncol.* **12** 918830
[21] Asavareongchai N, Banerjee I, Tea-Makorn P P and Phulsuksombati M 2017 *Multiparametric MR Image Analysis for Prostate Cancer Assessment with Convolutional Neural Networks*

# 使用Python进行图像处理
一种实用方法
Irshad Ahmad Ansari 和 Varun Bajaj

## 第8章

## 光学字符识别：将图像转化为文本

Nikhil Kushwaha, Om Asati 和 Mainak Sadhya

光学字符识别（OCR）是一种能够完全识别字母数字印刷字符的技术。它扫描文本图像，然后解释印刷字符并将其转换为相应的可编辑文本文档。本章描述了OCR的工作原理，以提取图像的文本内容，以及卷积神经网络的实现，以提取图像的特征。ResNet（残差网络）是一种深度学习架构，它解决了非常深的神经网络中梯度消失和退化的问题。光学字符识别也可以使用不同的编程语言来实现，如Java、C++、C#、JavaScript、Ruby、MATLAB等，但由于复杂度较低、语法较少以及大量多样化库的易用功能，Python是图像处理和视频处理等领域最常用的语言。

### 8.1 引言

在当今的数字时代，检测图像中的字母数字内容（文本）并将其转换为机器可读格式的需求变得日益关键[1]。光学字符识别（OCR）技术已成为满足这一需求的强大解决方案。OCR在自动化从各种来源（如扫描文档、图像和照片）提取文本信息方面发挥着非常关键的作用。它能够将视觉数据转换为可编辑和可搜索的文本。[2]涉及OCR系统使用机器学习算法训练模型。通过向模型输入包含文本的大量标记图像数据集，它学习识别不同的字符和模式。随着时间的推移，模型变得更加准确[3]。这项技术的目标是展示OCR可以检测任何车辆车牌上存在的字母数字字符。将OCR与闭路电视摄像头集成，为交通管理带来了多项好处。它通过自动化识别过程提高了效率，减少了人工干预的需求[3]。这使得能够快速识别车辆，使当局能够及时处理交通违规行为并维护道路安全。通过将这一过程数字化，它还减少了文书工作并简化了记录保存，从而简化了RTO内部的运营[2]。

### 8.2 实现

#### 8.2.1 OCR模型结构（流程图）

图8.1展示了开发的OCR模型。

#### 8.2.2 解释

##### 8.2.2.1 数据收集

如图所示，第一步是从各种来源收集数据集，例如Kaggle（[4] A–Z手写数据集，[5] 0–9数据集，[6] a–z数据集），[7] 萨里大学（0–9数据集，A–Z数据集，a–z数据集），MNIST数据集，然后将所有数据集合并成一个具有62个标签（0–9，a–z，A–Z）的Numpy数组[3]。

##### 8.2.2.2 数据预处理

在本节中，可以看到图像维度的变化可以减少噪声，因为需要使用cv2.resize函数将每个图像的形状更改为28×28[3]。减小图像尺寸增加了计算

![图8.1. OCR模型的示意图工作流程图。](img/46264a05a534b6eda30404030d74db15_200_0.png)

[22] Adams L C 等 2022 Prostate 158-一个专家标注的3T MRI数据集及前列腺癌检测算法 Comput. Biol. Med. 148 105817

[23] Li B, Oka R, Xuan P, Yoshimura Y 和 Nakaguchi T 2022 通过特征自编码器和双注意力实现鲁棒的多模态前列腺癌分类 Inform. Med. Unlocked 30 100923

[24] Tyagi S, Tyagi N, Choudhury A, Gupta G, Zahra M M A 和 Rahin S A 2022 基于改进卷积神经网络的前列腺癌识别与分类 Bio. Med. Res. Int. 2022

[25] Twilt J J, van Leeuwen K G, Huisman H J, Fütterer J J 和 de Rooij M 2021 基于人工智能的前列腺癌磁共振成像分类与检测算法：叙述性综述 Diagnostics 11 959

[26] Cipollari S, Pecoraro M, Forookhi A, Laschena L, Bicchetti M, Messina E, Lucciola S, Catalano C 和 Panebianco V 2022 双参数前列腺MRI：基于深度学习的软件和定量ADC值对经验丰富的和经验不足的读者间一致性的影响 Radiol. Med. 127 1245–53

[27] Hu B 等 2021 使用深度迁移学习从疾病相关图像中分类前列腺移行带癌和增生 Cureus 13

[28] Collado C N 2022 用于体积MRI中前列腺分割的良好模型训练的综合研究 arXiv preprint arXiv:2208.13671

[29] Yin H 和 Buduma N 2022 使用基于区域的分类器进行前列腺病变检测和显著特征评估 arXiv preprint arXiv:2208.11522

[30] van Sloun R J, Wildeboer R R, Mannaerts C K, Postema A W, Gayet M, Beerlage H P, Salomon G, Wijkstra H 和 Mischi M 2021 用于实时、自动和扫描仪自适应的经直肠超声前列腺（区域）分割的深度学习，例如，磁共振成像-经直肠超声融合前列腺活检 Eur. Urol. Focus. 7 78–85

[31] Litjens G, Toth R, Van De Ven W, Hoeks C, Kerkstra S, Van Ginneken B, Vincent G 等 2014 评估MRI前列腺分割算法：PROMISE12挑战 Med. Image Anal. 18 359–73 （“公开可用数据集”：PROMISE12：来自MICCAI大挑战的数据：前列腺MR图像分割2012 | Zenodo）

[32] Litjens G, Debats O, Barentsz J, Karssemeijer N 和 Huisman H 2017 ProstateX挑战数据 The Cancer Imaging Archive 2017.MURS5CL （“公开可用数据集”：SPIE-AAPM-NCI PROSTATEX挑战（PROSTATEX）—The Cancer Imaging Archive (TCIA) Public Access—Cancer Imaging Archive Wiki）

[33] IA92 n.d. PROMISE12_OptUNet GitHub https://github.com/IA92/PROMISE12_OptUNet/blob/master/PROMISE12_Notebook.ipynb （访问日期：2023年3月23日）

[34] jancio n.d. 3D-U-Net-Prostate-Segmentation [GitHub Repository] https://github.com/jancio/3D-U-Net-Prostate-Segmentation （访问日期：2023年3月23日）

[35] junqiangchen n.d. VNet [GitHub Repository] https://github.com/junqiangchen/VNet （访问日期：2023年3月23日）

[36] MIC-DKFZ n.d. nnUNet: nnunetv1 branch [GitHub Repository] https://github.com/MIC-DKFZ/nnUNet/tree/nnunetv1 （访问日期：2023年3月23日）

[37] AthiraNirmal n.d. Brain Cancer_Detection.ipynb [GitHub Repository] https://github.com/AthiraNirmal/Medical-Image-Classification-/blob/main/Brain%20Cancer_Detection.ipynb （访问日期：2023年3月23日）

[38] Ronneberger O, Fischer P 和 Brox T 2015 U-net：用于生物医学图像分割的卷积网络 *Medical Image Computing and Computer-Assisted Intervention–MICCAI 2015: 18th Int. Conf., Munich, Germany* (Cham: Springer International) pp 234–41

[39] Çiçek Ö, Abdulkadir A, Lienkamp S S, Brox T 和 Ronneberger O 2016 3D U-Net：从稀疏标注中学习密集体积分割 *Medical Image Computing and Computer-Assisted Intervention–MICCAI 2016: 19th Int. Conf., Athens, Greece* (Cham: Springer International) pp 424–32

[40] Milletari F, Navab N 和 Ahmadi S A 2016 V-Net：用于体积医学图像分割的全卷积神经网络 *2016 4th Int. Conf. on 3D Vision (3DV)* (Piscataway, NJ: IEEE) pp 565–71

[41] Isensee F, Jaeger P F, Kohl S A, Petersen J 和 Maier-Hein K H 2021 nnU-Net：一种用于基于深度学习的生物医学图像分割的自配置方法 *Nat. Methods* **18** 203–11

[42] He K, Zhang X, Ren S 和 Sun J 2016 用于图像识别的深度残差学习 *Proc. of the IEEE Conf. on Computer Vision and Pattern Recognition* pp 770–8

[43] Howard A G, Zhu M, Chen B, Kalenichenko D, Wang W, Weyand T, Andreetto M 和 Adam H 2017 Mobilenets：用于移动视觉应用的高效卷积神经网络 *arXiv preprint* arXiv:1704.04861

[44] Huang G, Liu Z, Van Der Maaten L 和 Weinberger K Q 2017 密集连接的卷积网络 *Proc. of the IEEE Conf. on Computer Vision and Pattern Recognition* pp 4700–8

[45] Szegedy C, Liu W, Jia Y, Sermanet P, Reed S, Anguelov D, Erhan D, Vanhoucke V 和 Rabinovich A 2015 用卷积深入 *Proc. IEEE Conf. on Computer Vision and Pattern Recognition* pp 1–9

处理效率更高，因为较小的图像占用更少的内存，并允许OCR模型处理大量数据[1]。

###### 8.2.2.2.1 可将图像调整为28x28的Python代码

```python
import cv2
# OpenCv(cv2) is a popular computer vision library. It is used in image and video processing.
import numpy as np
# Numpy is for handling of multi-dimensional arrays and matrices

def convert_to_28x28(i_p): # i_p stands for image path
    # Read and convert the image to grayscale using OpenCV's built-in function
    imge = cv2.cvtColor(cv2.imread(i_p), cv2.COLOR_BGR2GRAY)

    # Conversion of each image to the shape of (28, 28, 1)
    wdth, hieght = imge.shape

    if hieght > 28 or wdth > 28:
        # Resize the image using OpenCV's built-in functions
        (trgt_hieght, trgt_wdth) = imge.shape
        x = max(0, 28 - trgt_wdth)
        y = max(0, 28 - trgt_hieght)
        dlta_x = int(x / 2.0)
        dlta_y = int(y / 2.0)
        cmb = cv2.copyMakeBorder
        # Add zero-pixel borders to the image to match the target size
        imge = cmb(imge, top=dlta_y, bottom=dlta_y,
                   left=dlta_x, right=dlta_x,
                   borderType=cv2.BORDER_CONSTANT, value=(0, 0, 0))

    # Resize the image to the target size of (28, 28)
    imge = cv2.resize(imge, (28, 28))

    wdth, hieght = imge.shape

    if wdth < 28:
        # Concatenate the image with additional rows of zeros using numpy's built-in functions
        addng_zros = np.ones((28 - wdth, hieght)) * 255
        imge = np.concatenate((imge, addng_zros))

    if hieght < 28:
        # Concatenate the image with additional columns of zeros using numpy's built-in functions
        addng_zros = np.ones((28, 28 - hieght)) * 255
        imge = np.concatenate((imge, addng_zros), axis=1)

    # Normalize each image
    return imge
```

然后，将MNIST数据集、Kaggle数据集（手写A-Z、0-9、a-z）以及萨里大学的数据集（A-Z、0-9、a-z）进行合并。
首先需要加载Kaggle的数据集，该数据集为.csv格式，并将其重塑为28×28 [1]。

###### 8.2.2.2.2 加载和重塑数据集的Python代码

```python
import numpy as np
# Numpy is for handling of multi-dimensional arrays and matrices
import pandas as pd
# Pandas is library for data manipulation and data analysis

def load_custom_dataset(dtset_pth):
    dta = []
    lbls = []
    df = pd.read_csv(dtset_pth)

    # Iterate over each row in the dataset
    for _, row in df.iterrows():
        cstm_lbl = int(row[0])
        cstm_imge = np.array([int(x) for x in row[1:]], dtype="uint8")
        cstm_imge = cstm_imge.reshape((28, 28))
        dta.append(cstm_imge)
        lbls.append(cstm_lbl)

    cstm_dta = np.array(dta, dtype='float32')
    cstm_lbls = np.array(lbls, dtype="int")
    return (cstm_dta, cstm_lbls)
```

加载此数据集后，需要合并所有三个数据集并将其保存为.npy文件。现在，我们使用这个合并后的调整大小文件（28×28）来训练模型。需要创建62个标签，如下所示：labels=‘0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz’
这些标签需要通过将输入图像与之比较来预测特定字符。
要使用Numpy合并所有三个数据集，请使用**np.vstack([mnist_data, data, azData])**将最终数据集文件作为垂直堆栈进行合并。

注意：mnist_data来自MNIST，包含60,000个训练数据和10,000个测试数据，data是来自萨里大学的数据集，azData是来自Kaggle的数据集。

###### 8.2.2.2.3 合并所有数据集并将其保存为.npy文件的Python代码

```python
from keras.datasets import mnist
# Built-in dataset of handwritten digits for training and testing machine learning models
from keras.preprocessing.image import ImageDataGenerator
# Image preprocessing utilities module for deep learning models
import numpy as np
# Numpy is for numerical computing and supports for large multi-dimensional arrays and matrices
import datas as dt
import datasetpath as dsp
import cv2
# OpenCV library for computer vision tasks and image processing
from sklearn.preprocessing import LabelBinarizer
# It is the library for transforming categorical labels into binary vectors
from sklearn.model_selection import train_test_split
# Function for splitting datasets into training and testing subsets

((trnDta, trnLbls), (tstDta, tstLbls)) = mnist.load_data()
(azDta, azLbls) = dsp.load_custom_dataset('/Users/nikhilkushwaha/ocr/A_Z_Handwritten Data.csv')
# print(azData.shape)

cmbnd_dta = np.vstack([trnDta, tstDta])
cmbnd_lbls = np.hstack([trnLbls, tstLbls])

# print(trnDta.shape)
# print(cmbnd_dta[0].shape)
# print(dt.lbls.shape)

azLbls += 10
# combining all the dataset
lbls1 = np.hstack([cmbnd_lbls, dt.labels, azLbls])
dta1 = np.vstack([cmbnd_dta, dt.data, azDta])
# print(lbls1.shape)
# print(dta1.shape)

# print(labels1.shape)

# print(data1.shape)

# saving the combined data
np.save('/Users/nikhilkushwaha/ocr/combined_data.npy', dta1)
np.save('/Users/nikhilkushwaha/ocr/combine_labels.npy', lbls1)

# loading the combined data and labels

loded_dta = np.load('/Users/nikhilkushwaha/ocr/combined_data.npy')
loded_lbls = np.load('/Users/nikhilkushwaha/ocr/combine_labels.npy')

cv2.imshow("image", loded_dta[-50000])
# cv2.waitKey(0)
# cv2.destroyAllWindows()

tmp_image = cv2.resize(loded_dta[0], (32, 32))
# print(tmp_image.shape)

dta = [cv2.resize(image, (32, 32)) for image in loded_dta]
dta = np.array(dta, dtype="float32")

# print(data.shape)

dta2 = np.expand_dims(dta, axis=-1)

# print(data2.shape)
```

##### 8.2.2.3 标签编码

由于机器学习算法处理的是数值数据，它无法直接处理分类标签。因此，需要将分类标签编码为二进制向量，这使得训练OCR模型更加容易[1]。

###### 8.2.2.3.1 标签编码的Python代码

```python
lbl_bin = LabelBinarizer()
brnized_lbls = lbl_bin.fit_transform(loded_lbls)
class_totals = brnized_lbls.sum(axis=0)
# print(binarized_labels[0])
```

##### 8.2.2.4 加载类别权重

创建了62个标签，因此需要加载62个类别权重，这可以通过以下方式完成：

```python
classWeight = labels.sum(axis=0).max()/labels.sum(axis=0)
```

###### 8.2.2.4.1 加载类别权重的Python代码

```python
# classweight
class_totals = brnized_lbls.sum(axis=0)
class_weight = {}
# loop over all classes and calculate the class weight
for i in range(0, len(class_totals)):
    class_weight[i] = class_totals.max() / class_totals[i]

# print(class_weight)
```

##### 8.2.2.5 将数据划分为75%的训练集和25%的测试集

需要将数据按一定比例划分，例如75%作为训练数据集，称为train_data_X、train_data_Y，25%作为测试数据集，称为test_data_X和test_data_Y，这样在评估时，当给定任何未见过的数据时，模型就能预测出我们所需的结果。这是为了防止模型出现欠拟合或过拟合。

###### 8.2.2.5.1 训练-测试划分的Python代码

```python
from sklearn.model_selection import train_test_split # Function for splitting datasets into training and testing subsets
(trn_dta_X, tst_dta_X, trn_dta_Y, tst_dta_Y) = train_test_split(dta2,
    bnrized_lbls, test_size=0.25, stratify=bnrized_lbls, random_state=42)

# print(trn_dta_X.shape)
# print(trn_dta_X.shape)
```

##### 8.2.2.6 构建残差网络

该模型使用残差网络（ResNet）进行训练，因为它基于深度卷积神经网络架构。[2] ResNet的深层网络捕捉图像的低级特征，如边缘和纹理，而ResNet的更高层则捕捉更抽象的特征，如字符形状和排列。[3] ResNet可以直接通过从keras.applications导入ResNet50来使用，但也可以通过创建ResNet模块来实现，如下所示。

###### 8.2.2.6.1 构建残差网络（ResNet）的Python代码

首先，我们需要从keras.layers（它是Tensorflow的高级API）导入所有需要的库。

```python
from keras.models import Model
# Model class that represents a deep learning model
from keras.layers.convolutional import ZeroPadding2D
# Zero padding layer that pads the input with zeros
from keras.layers import BatchNormalization
# It is a technique used to normalize the activations of a previous layer
from keras.layers.core import Activation
from keras.layers.convolutional import Conv2D
# This module of keras.layers is performs convolutional operations on 2D inputs
from keras.regularizers import l2
# L2 regularization that applies a penalty on the layer's weights
from keras.layers import Flatten
# It Flattens the input to a 1D array
from keras.layers.convolutional import AveragePooling2D
# This layer performs downsampling using average values
from keras.layers import Input
# Input layer for defining the input shape
from keras.layers import add
# Element-wise addition layer
from keras.layers.convolutional import MaxPooling2D
# Max pooling layer that performs downsampling using maximum values
from keras import backend as K
# Backend module for Keras that provides low-level operations and functions
from keras.layers.core import Dense
# Fully connected dense layer that applies a specified number of output units
```

##### 8.2.2.7 模型的编译与训练

然后我们在 **ResNet 类** 下定义一个方法：**残差模块** 方法，其参数如下：

1.  **data** — 此变量用于方法的输入。
2.  **num_filters** — 此变量用于处理卷积层的滤波器数量（输出通道数）。
3.  **stride** — 此变量用于卷积层中的步幅。
4.  **channel_Dim**：输入数据中通道维度的索引。
5.  **reduce**：一个布尔标志，指示该模块是否用于减小空间尺寸。
6.  **regularization**：卷积层的正则化参数。
7.  **bn_epsilon 和 bn_momentum**：这些是批归一化参数。

> **批归一化是一种通过将神经网络层的输入转换为均值 = 0、方差 = 0 来进行归一化的技术。**

在此方法内部，残差模块由三个块构建而成。

8.  第一个块由三层组成：批归一化层、激活层（RELU）和一个 1×1 卷积层。
9.  第二个块由三层组成：批归一化、激活和一个 3×3 卷积层。
10. 第三个块是另一个批归一化、激活和 1×1 卷积层。
11. 如果 ‘reduce’ 标志为 1（已设置），则对快捷连接应用一个 1×1 卷积层以减小其空间尺寸。
12. 最后，通过将卷积输出和快捷连接相加，获得残差模块的输出。

需要定义 **build 方法**，该方法构建 **ResNet 架构**。它接受诸如 **输入尺寸（宽度、高度、深度）**、类别数、阶段数以及每个阶段的滤波器数量等参数。

```python
class ResNet:
    @staticmethod
    def residual_module(data, num_filters, stride, channel_dim, reduce=False,
                        regularization=0.0001, bn_epsilon=2e-5, bn_momentum=0.9):

        # The shortcut branch of the ResNet module is init as the input (identity) data
        shortcut = data

        # The 1st block of the ResNet module consisting of 1x1 convo's
        bn1 = BatchNormalization(axis=channel_dim, epsilon=bn_epsilon,
                                 momentum=bn_momentum)(data)
        activation1 = Activation("relu")(bn1)
        conv1 = Conv2D(int(num_filters * 0.25), (1, 1), use_bias=False,
                       kernel_regularizer=l2(regularization))(activation1)

        # The 2nd block of the ResNet module consisting of 3x3 convo's
        bn2 = BatchNormalization(axis=channel_dim, epsilon=bn_epsilon,
                                 momentum=bn_momentum)(conv1)
        activation2 = Activation("relu")(bn2)
        conv2 = Conv2D(int(num_filters * 0.25), (3, 3), strides=stride,
                       padding="same", use_bias=False,
                       kernel_regularizer=l2(regularization))(activation2)

        # The 3rd block of the ResNet module consisting of another set of 1x1 convo's
        bn3 = BatchNormalization(axis=channel_dim, epsilon=bn_epsilon,
                                 momentum=bn_momentum)(conv2)
        activation3 = Activation("relu")(bn3)
        conv3 = Conv2D(num_filters, (1, 1), use_bias=False,
                       kernel_regularizer=l2(regularization))(activation3)

        # If we need to reduce the spatial size, apply a convo layer to the shortcut
        if reduce:
            shortcut = Conv2D(num_filters, (1, 1), strides=stride,
                              use_bias=False, kernel_regularizer=l2(regularization))(activation1)

        # Add together the shortcut and the final conv output
        x = add([conv3, shortcut])

        # Return the add as the output of the ResNet module
        return x
```

13. 输入形状根据数据格式（通道在后或通道在前）定义。然后需要对输入应用批归一化 [8]。

```python
@staticmethod
def build(width, height, depth, num_classes, stages, filters,
          regularization=0.0001, bn_epsilon=2e-5, bn_momentum=0.9):
    # Initialize the input shape to be "channels last" and the channels dimension itself
    input_shape = (height, width, depth)
    channel_dim = -1

    # If we are using "channels first", update the input shape and channels dimension
    if K.image_data_format() == "channels_first":
        input_shape = (depth, height, width)
        channel_dim = 1

    # Set the input and apply batch normalization
    inputs = Input(shape=input_shape)
    x = BatchNormalization(axis=channel_dim, epsilon=bn_epsilon,
                           momentum=bn_momentum)(inputs)

    # Loop over the number of stages
    for i in range(0, len(stages)):
        # First we need to Init the stride, then applying a residual_module
        # it is used to reduce the spatial size of the input volume
        stride = (1, 1) if i == 0 else (2, 2)
        x = ResNet.residual_module(x, filters[i + 1], stride,
                                   channel_dim, reduce=True, bn_epsilon=bn_epsilon, bn_momentum=bn_momentum)

        # Loop over the number of layers in the stage
        for j in range(0, stages[i] - 1):
            # Apply a ResNet module
            x = ResNet.residual_module(x, filters[i + 1],
                                       (1, 1), channel_dim, bn_epsilon=bn_epsilon, bn_momentum=bn_momentum)

    # Apply batch normalization => activation => pooling
    x = BatchNormalization(axis=channel_dim, epsilon=bn_epsilon,
                           momentum=bn_momentum)(x)
    x = Activation("relu")(x)
    x = AveragePooling2D((8, 8))(x)

    # Softmax classifier
    x = Flatten()(x)
    x = Dense(num_classes, kernel_regularizer=l2(regularization))(x)
    x = Activation("softmax")(x)

    # Create the model
    model = Model(inputs, x, name="resnet")

    # Return the constructed network architecture
    return model
```

14. 然后根据数据集，添加具有指定滤波器大小的初始卷积层。
15. 然后对于每个阶段，添加一系列残差模块，并将每个阶段第一个模块的步幅设置为 (2, 2) 以减小空间尺寸。
16. 在每个阶段内，添加多个残差模块。
17. 在最后一个阶段之后，应用批归一化和激活。
18. 应用平均池化以减小空间维度。
19. 输出被展平，并通过具有指定类别数的全连接层。
20. 最后，应用 softmax 激活以将空间维度减小并产生类别概率。
21. 然后，创建并返回构建好的网络架构。

现在，ResNet 模块已定义，因此我们需要编译模型以便进行训练。模型构建通过使用 **ResNet.build** 完成，为 build 方法选择以下参数（**width = 32, height = 32, depth= 1, classes = len(lbl_bin.classes_), stages = (3, 3, 3), filters = (64, 64, 128, 256), reg = 0.0005**）

###### 8.2.2.7.1 模型编译与训练的 Python 代码

```python
# Import the 'resnet' module as 'rsnt' for ResNet architecture
import resnet as rsnt

# Import the 'Adam' optimizer from the 'keras.optimizers' library
from keras.optimizers import Adam

# Import the 'mnistdataset' module as 'mndt' for the MNIST dataset
import mnistdataset as mndt

# Import the 'numpy' library as 'np' for numerical computing
import numpy as np

# Import the 'os' library for operating system related functionalities
import os

# Import the 'tensorflow' library as 'tf' for machine learning and deep learning
import tensorflow as tf

# Import the 'load_model' function from the 'keras.models' library for loading pre-trained models
from keras.models import load_model

# Set the epochs counts
num_epochs = 1

# Set the init learning rate
learning_rate = 0.01

# Set the batch size
batch_size = 256
```

```python
print("[INFO] Compiling the ocr model...")
optimizer = Adam(learning_rate=learning_rate)

# Build the ResNet model
model = rsnt.ResNet.build(32, 32, 1, len(mndt.lbl_bin.classes_), (3, 3, 3),
                          (64, 64, 128, 256), reg=0.0005)

# Compile the model with specified loss, optimizer, and metrics
model.compile(loss="categorical_crossentropy",
              optimizer=optimizer,
              metrics=["accuracy"])

# Define the checkpoint path and directory
checkpoint_path = "/Users/nikhilkushwaha/ocr/CombineDatasetModels/training_1/cp.h5"
checkpoint_directory = os.path.dirname(checkpoint_path)

# Define the callback to save the model's weights
checkpoint_callback = tf.keras.callbacks.ModelCheckpoint(filepath=checkpoint_path, save_weights_only=False,
                                                        verbose=1)

# Check if the model weights have already been saved or not
if os.path.exists(checkpoint_path):
    # Load the saved model weights
    model = load_model(checkpoint_path)
    print("Loaded model weights")

# Train the model and save the weights
history = model.fit(
    mndt.augmented.flow(mndt.trn_dta_X, mndt.trn_dta_Y,
                        batch_size=batch_size), validation_data=(mndt.tst_dta_X, mndt.tst_dta_Y),
                        steps_per_epoch=len(mndt.trn_dta_X) // batch_size,
                        epochs=num_epochs,
                        class_weight=mndt.class_weight,
                        verbose=1,
                        callbacks=[checkpoint_callback])

# Save the final trained model
save_path = '/Users/nikhilkushwaha/ocr/CombineDatasetModels/final_model_resnet/Combined_Resnet_20_Epochs.h5'
model.save(save_path)
```

并选择模型的 **损失函数** 为 “categorical_crossentropy”，“Adam” 作为 **优化器**，**学习率** =0.01，“accuracy” 作为 **评估指标**。编译模型后，取 **批量大小** = 256。模型需要加载权重以进行训练。然后模型开始使用 **model.fit** 进行训练，并将训练好的模型保存为 **.h5** 格式文件 [7]。

##### 8.2.2.8 训练后模型的评估

然后，在使用 epoch = 20、epoch = 10、epoch = 10 训练模型三次后，模型的验证准确率等于 90.21，验证损失 = 2.45。因此，在使用指标评估模型时，我们得到模型的组合 f1 分数作为评估指标。

###### 8.2.2.8.1 模型评估的Python代码

```python
import save
import ocr # 导入已训练的'ocr'模型
import mnistdataset as mndt
import numpy as np #Numpy用于处理大型多维数组和矩阵

from sklearn.metrics import classification_report
# 从'sklearn.metrics'模块导入'classification_report'函数，用于生成分类报告

lblNms = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
lbl_Nms = [l for l in lblNms]
print("[INFO] 正在评估网络 ")
prdctions = save.model.predict(mndt.tst_dta_X, batch_size=ocr.btch_sze)

print(classification_report(mndt.tst_dta_Y.argmax(axis=1),
    prdctions.argmax(axis=1), target_names=lbl_Nms, zero_division=0))
```

###### 8.2.2.8.2 模型评估的输出

此处（图8.2）展示了模型每个标签的f1分数，以及准确率 = 0.89，宏平均 = 0.73，加权平均 = 0.89。

### 8.3 模型部署

现在，模型已经过充分训练，可以进行部署，以便用于将图像中的文本内容转换为文本格式。首先需要获取输入图像，该图像包含用英语书写的文字（也包括数字0-9）[8]。然后需要对图像进行一些处理，以便模型能够理解并读取图像，从而预测所需的输出。

#### 8.3.1 预测步骤

```python
from imutils.contours import sort_contours
# 从'imutils.contours'模块导入'sort_contours'函数，用于对轮廓进行排序
import numpy as np
# 'numpy'库用于数值运算
import argparse
# 'argparse'模块用于解析命令行参数
import imutils
# 'imutils'库提供图像处理的便捷函数
import cv2
# 'cv2'模块来自OpenCV，用于计算机视觉操作
from keras.models import load_model
# 从'keras.models'模块导入'load_model'函数，用于加载预训练模型
```

1.  首先，读取输入，然后使用`cv2.imread()`函数。
2.  使用`cv2.cvtColor()`函数将图像转换为灰度图，因为灰度图像可以简化后续处理步骤。
3.  然后，使用`cv2.GaussianBlur`函数对灰度图像应用高斯模糊。我们应用高斯模糊是为了减少噪声并平滑图像。这也有助于提高边缘检测的准确性。
4.  然后，对模糊后的图像（边缘图）应用Canny边缘检测，因为它有助于检测强度的急剧变化，从而通过使用`cv2.Canny()`来识别图像中字符的边缘。

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_212_0.png)

5.  然后需要在边缘图像中查找轮廓。轮廓是构成图像中物体边界的连续线条。我们可以使用`cv2.findContours()`函数来完成此操作。
6.  然后需要过滤和排序轮廓。
7.  然后需要创建一个空列表来存储字符，并遍历轮廓。
8.  然后我们需要计算轮廓的边界框，以提取字符所在的区域。我们可以使用`cv2.boundingRect()`来完成此操作。
9.  然后根据边界框坐标从灰度图像中提取字符区域。接着，应用二值化阈值技术（`cv2.threshold()`），使字符在黑色背景上呈现为白色。

#### 8.3.2 图像预测的Python代码

```python
from imutils.contours import sort_contours
# 从'imutils.contours'模块导入'sort_contours'函数，用于对轮廓进行排序
import numpy as np
# 'numpy'库用于数值运算
import argparse
# 'argparse'模块用于解析命令行参数
import imutils
# 'imutils'库提供图像处理的便捷函数
import cv2
# 'cv2'模块来自OpenCV，用于计算机视觉操作
from keras.models import load_model
# 'load_model'是来自'keras.models'模块的函数，用于加载预训练模型

# 加载预训练模型
trned_mdel = load_model('/Users/nikhilkushwaha/ocr/CombineDatasetModels/final_model_resnet/Combined_Resnet_20_Epochs.h5')
```

```python
def prdct_imge(imge_path):
    imge = cv2.imread(imge_path)
    # 将图像转换为灰度图
    gry_imge = cv2.cvtColor(imge, cv2.COLOR_BGR2GRAY)
    # 使用高斯模糊减少噪声
    blrrd_imge = cv2.GaussianBlur(gry_imge, (5, 5), 0)
    # 使用Canny边缘检测
    edgd_imge = cv2.Canny(blrrd_imge, 30, 150)
    # 在边缘变换后的图像中搜索轮廓
    cnts = cv2.findContours(edgd_imge.copy(), cv2.RETR_EXTERNAL,
        cv2.CHAIN_APPROX_SIMPLE)
    cnts = imutils.grab_contours(cnts)
    # 对边缘变换后的图像中的轮廓从左到右进行排序
    cnts = sort_contours(cnts, method="left-to-right")[0]
    chrctrs = []
```

```python
    # 处理每个轮廓
    for c in cnts:
        (x, y, w, h) = cv2.boundingRect(c)
        if (w >= 5 and w <= 150) and (h >= 15 and h <= 120):
            roi = gry_imge[y:y + h, x:x + w]

            # 使用阈值处理转换为二值图像
            thrsh = cv2.threshold(roi, 0, 255,
                cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]
            (thrsh_hieght, thrsh_wdth) = thrsh.shape
            # 将图像调整为固定大小
            if thrsh_wdth > thrsh_hieght:
                thrsh = imutils.resize(thrsh, width=32)
            else:
                thrsh = imutils.resize(thrsh, height=32)
            (thrsh_hieght, thrsh_wdth) = thrsh.shape

            # 进行填充以达到固定大小
            x = max(0, 32 - thrsh_wdth)
            y = max(0, 32 - thrsh_hieght)
            dlta_x = int(x / 2.0)
            dlta_y = int(y / 2.0)
            pded = cv2.copyMakeBorder(thrsh, top=dlta_y, bottom=dlta_y,
                left=dlta_x, right=dlta_x,
                borderType=cv2.BORDER_CONSTANT,
                value=(0, 0, 0))
            pdded = cv2.resize(pdded, (32, 32))
            pdded = pdded.astype("float32")
            pdded = np.expand_dims(pdded, axis=-1)
            chrctrs.append((pdded, (x, y, w, h)))

    # 提取字符的边界框
    bxs = [bx[1] for bx in chrctrs]

    # 将字符转换为Numpy数组
    chrctrs = np.array([c[0] for c in chrctrs], dtype="float32")

    # 使用模型进行预测
    prds = trned_mdel.predict(chrctrs)

    # 处理预测结果
    lblNms = "0123456789"
    lblNms += "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    lblNms = [l for l in lblNms]
    otpt = ""
    for (prd, (x, y, w, h)) in zip(prds, bxs):
        i = np.argmax(prd)
        prob = prd[i]
        lbl = lblNms[i]
        otpt += lbl

    return otpt

print(prdct_imge("/Users/nikhilkushwaha/ocr/contents/test4.jpeg"))
```

10. 然后使用`imutils.resize()`函数将阈值图像调整为32×32尺寸。
11. 然后需要对图像进行填充以保持宽高比，然后将填充后的字符及其边界框坐标附加到chars列表中。
12. 然后从chars列表创建边界框的chars列表。
13. 然后将chars列表转换为Numpy数组。
14. 然后使用模型预测字符。
15. 然后需要定义字符的标签列表。
16. 遍历预测结果和边界框，然后将预测的字符与标签进行比较。然后使用`np.argmax()`找到与预测字符概率匹配最高的标签。
17. 从`labelNames`列表中检索与最高概率对应的标签。
18. 然后将标签附加到输出字符串。
19. 输出字符串就是我们最终的预测输出。

### 8.4 模型测试

现在模型已经训练并部署完成，需要使用测试图像进行测试，因为我们开发这个模型是为了检测车辆的车牌。所以我们需要用这些图像进行测试。

#### 8.4.1 测试1

测试图像（图8.3）提供为test1。
可以清楚地看到图像中写着：**MP506PY2056**。
然后运行**prediction.py**文件，我们得到了图8.4。
可以清楚地看到文件**prediction.py**的输出是**VVP505V2055**，这表明模型基于每个字符的**f1分数**，预测准确率超过90%。

#### 8.4.2 测试2

可以清楚地看到图像（图8.5）中写着：**DH4859CY**。
然后运行**prediction.py**文件，我们得到了图8.6。
可以清楚地看到文件**prediction.py**的输出是**DHQ5995GYV**，这表明模型基于每个字符的**f1分数**，预测准确率超过90%。

![](img/46264a05a534b6eda30404030d74db15_215_0.png)

图8.3. 测试图像1。

![](img/46264a05a534b6eda30404030d74db15_215_1.png)

图8.4. 测试1的输出图像。

![](img/46264a05a534b6eda30404030d74db15_215_2.png)

图8.5. 测试图像2。

# 使用Python进行图像处理

#### 8.4.3 测试3

可以清楚地看到，图像（图8.7）中写有：**MP445NCL5698**。然后运行**prediction.py**文件，我们得到了图8.8。可以清楚地看到，文件**prediction.py**的输出是**NP445NCL55J98**，这表明模型基于每个字符的**f1分数**，预测准确率超过**90%**。

#### 8.4.4 测试4

可以清楚地看到，图像（图8.9）中写有：**MP809CT5987**。然后运行**prediction.py**文件，我们得到了图8.10。

```
(base) nikhilkushwaha@Macdino ocr % conda activate base
(base) nikhilkushwaha@Macdino ocr % /Users/nikhilkushwaha/micromamba/bin/python /Users/nikhilkushwaha/ocr/prediction.py
2023-10-04 08:03:34.422816 W tensorflow/tsl/platform/profile_utils/cpu_utils.cc:128] Failed to get CPU frequency: 0 Hz
1/1 [==============================] - 0s 272ms/step
NP445NCL55J98
(base) nikhilkushwaha@Macdino ocr %
```

**图8.6.** 测试2的输出图像。

![](img/46264a05a534b6eda30404030d74db15_216_0.png)

**图8.7.** 测试图像3。

```
(base) nikhilkushwaha@Macdino ocr % /Users/nikhilkushwaha/micromamba/bin/python /Users/nikhilkushwaha/ocr/prediction.py
2023-10-04 08:05:33.651971 W tensorflow/tsl/platform/profile_utils/cpu_utils.cc:128] Failed to get CPU frequency: 0 Hz
1/1 [==============================] - 0s 236ms/step
NP445NCL55J98
(base) nikhilkushwaha@Macdino ocr %
```

**图8.8.** 测试3的输出图像。

![](img/46264a05a534b6eda30404030d74db15_216_1.png)

**图8.9.** 测试图像4。

```
PROBLEMS  OUTPUT  DEBUG CONSOLE  TERMINAL
(base) nikhilkushwaha@Macdino ocr % /Users/nikhilkushwaha/micromamba/bin/python /Users/nikhilkushwaha/ocr/prediction.py
2023-10-04 08:06:07.617916 W tensorflow/tsl/platform/profile_utils/cpu_utils.cc:128] Failed to get CPU frequency: 0 Hz
1/1 [==============================] - 0s 266ms/step
NP809CT5987
(base) nikhilkushwaha@Macdino ocr %
```

**图10.** 测试4的输出图像。

8-18

可以清楚地看到，文件**prediction.py**的输出是**VVP809CI5981**，这表明模型基于每个字符的**f1分数**，预测准确率超过**90%** [3]。

### 8.5 结论

众所周知，OCR可以通过多种方法、技术和算法来实现。本章使用卷积神经网络构建了一个OCR模型，对包括0-9、a-z、A-Z在内的所有62个字符的验证准确率达到90%，这在上一节**8.4（模型测试）**中得到了证明[1]。在该节中，模型表现出训练良好，能够从车牌图像中读取文本。

### 参考文献

- [1] Ranjan Jana and Chowdhury R Optical character recognition from text image *Int. J. Comput. Appl. Technol. Res.* **3** 239–43
- [2] Sruthi P 2021 A Detailed study and recent research on OCR *Int. J. Comput. Sci. Inform. Sec.* **19** 52–62
- [3] Luna A C and Trajano C 2022 License Plate Recognition for Stolen Vehicles Using Optical Character Recognition *ICT Analysis and Applications* (Singapore: Springer Nature)
- [4] https://kaggle.com/datasets/sachinpatel21/az-handwritten-alphabets-in-csv-format
- [5] https://kaggle.com/datasets/olafkrastovski/handwritten-digits-0-9
- [6] https://kaggle.com/datasets/nachiketkanore/english-alphabets-computerized
- [7] http://ee.surrey.ac.uk/CVSSP/demos/chars74k-EnglishImg.tgz
- [8] Karez A 2016 A detailed analysis of optical character recognition technology *Int. J. Appl. Math. Elec. Comput.* **4** 244

IOP Publishing

# 使用Python进行图像处理

一种实践方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第9章

## 使用二进制神经网络和CT图像自动识别COVID-19

Rajveer S Lalawat 和 Varun Bajaj

本章基于人工智能（AI）和二进制神经网络（BNN），使用计算机断层扫描（CT）图像对冠状病毒疾病（COVID-19）进行分类。COVID-19大流行的全球传播促使医学影像领域开发基于机器的疾病检测设备。与传统的X光方法（缺乏足够细节）相比，胸部CT扫描机制能更详细地观察肺部、血管和软组织。BNN通过用位运算替代数学运算，在前向传播过程中显著减少了内存大小和使用量。BNN有潜力将能耗降低超过32倍，并且BNN内核比传统乘法内核快约23倍。相比之下，研究界一直在努力提高现有诊断模型的精度和性能参数，并高度依赖于以前用于识别疾病的模拟。我们的目标是开发具有二进制权重和激活的有效神经网络，以正确识别两组CT COVID-19图像。单指令多数据（SWAR）背后的基本思想是将32个二进制参数集与32位寄存器连接，从而在位运算上实现32倍的加速。现场可编程门阵列（FPGA）由于其减少的内存空间，对BNN非常有效。

### 9.1 引言

在COVID-19大流行的新阶段，出现了大量的研究和行动，为大流行引发的各种问题提供了多种解决方案。这些解决方案涵盖了多个领域，并解决了这一前所未有的情况所带来的各种挑战[1]。2019年冠状病毒疾病（COVID-19）的全球传播促使人们需要开发基于机器的技术，以在诊断成像中识别该疾病[2]。

当前的COVID-19疫情考验了全球医疗保健系统。此外，缺乏工具和严格的检测要求使得快速准确地筛查潜在感染者变得困难。因此，非实验室检测，如胸部X光片（X光）和计算机断层扫描（CT）的计算机辅助图像处理，已被用于评估肺部区域以检测COVID-19。科学家和研究人员专注于开发COVID-19的疫苗、抗病毒药物和诊断测试[3]。在COVID-19的背景下，CT扫描和X光都被用作成像方式，以协助疾病的检测和诊断。为了帮助分析和解释这些影像学研究，也开发了基于AI的系统[4]。X光比CT扫描更广泛可用、更易获得且成本更低，使其成为资源有限环境中的首选成像方式，但X光提供的是胸部的二维视图，限制了检测细微肺部异常的能力，尤其是在COVID-19感染的早期阶段。CT扫描在检测COVID-19肺部异常方面比X光表现出更高的灵敏度。这意味着即使X光看起来正常，CT扫描也能经常检测到由感染引起的肺组织的细微变化。CT扫描提供肺部的详细横断面图像，可以更全面地评估肺部受累的程度和位置。CT扫描可以随时间跟踪肺部异常的变化，为疾病进展和治疗反应提供重要信息。CT扫描使患者暴露于比X光更多的辐射。

卷积神经网络（CNN）经常被用于分析和分类COVID-19 CT图像。CNN是专门为分析视觉数据而设计的深度学习算法，使其非常适合图像识别应用，如医学影像分析。CNN可以通过分析模式和特征，在CT扫描中自动识别和诊断COVID-19。用于COVID-19 CT图像的CNN遵循以下步骤。训练和验证使用大量COVID-19 CT扫描数据集，包括阳性和阴性。该数据集应反映疾病的不同阶段和表现。

CT扫描可以进行预处理以消除噪声和伪影。调整大小、归一化和降噪是预处理方法。

CNN模型架构包括卷积层、池化层和全连接层。根据网络设计（VGG、ResNet或Inception）或任务要求，架构可能会有所不同。

使用标记的CT图像训练CNN模型。网络在训练过程中学习COVID-19的模式。通过反向传播和梯度下降优化模型参数。使用验证数据集来测试训练模型，并提高其准确性和泛化能力。正则化、丢弃法和早停法可以避免过拟合。为了评估真实世界的性能，训练好的模型在未见过的CT扫描上进行测试。它可以帮助放射科医生在临床环境或医疗系统中发现和分类COVID-19病例[5-7]。

虽然CNN在各种图像处理应用中已被证明非常有效，但与二进制神经网络（BNN）相比，它们确实存在一些缺点[8]。CNN模型具有更大的模型尺寸和内存需求

### 9.2 相关工作

在本节中，我们将讨论利用自动检测COVID-19作为人工智能诊断方法的最重要论文。Wang *等人* [11] 使用COVID-Net，一种专门设计用于从胸部X光片（CXR）图像中检测COVID-19的深度卷积网络（CN），在本研究中检测了COVID-19。所构建网络的原始代码已公开。Ozturk *等人* [12] 使用DarkNet模型作为YOLO实时目标检测算法的预测器，在CXR图像中检测COVID-19。获得的二分类准确率为98.08%，多分类准确率为87.02%。Wang *等人* [13] 认为，有可能从肺部CT扫描中获取COVID-19的图形特征，从而在通常在实验室进行的病毒检测之前提供临床识别。Xu *等人* [14] 为了实现开发早期筛查模型的目标，使用了深度学习策略，该模型能够从肺部CT扫描中识别COVID-19。使用的数据集包括从横断面获取的618个CT样本。Song *等人* [15] 使用来自88名COVID-19患者、100名细菌性肺炎患者和86名正常个体的CT扫描图像，测试和训练了一个基于深度学习的CT诊断系统。Ardakani *等人* [16] 使用10个卷积神经网络评估了CNN技术在常规临床实践中的应用。在他们的分析中，作者使用了来自194名受试者（108名COVID-19患者和86名正常人）的CT图像。Chen *等人* [17] 开发了一个CNN模型来检测高分辨率CT图像中的COVID-19。作者从中国武汉大学人民医院的106名受试者中收集了约46,000张图像。Huang *等人* [18] 使用深度学习对连续CT扫描图像进行分析，以评估COVID-19负荷的变化。该方法包括估计定量图像变量，这些变量通过使用胸部CT数据的深度学习应用工具进行自我调节。Wang *等人* [19] 展示了一种完全自动化的深度学习方法，用于COVID-19诊断和风险分层；研究中使用了5372次CT扫描。数据集由中国城市和省份提供。作者使用DenseNet121-FPN深度学习对CT图像进行肺部掩膜分割。Maghdid及其同事[20]利用多种来源汇编了一个包含两种类型图像的综合集合。该数据集包含170张CXR图像和361张CT扫描图像，然后使用基础CNN和改进的预训练AlexNet模型进行了实验。第一个模型的实验准确率高达94.1%，而第二个模型的准确率为98%。Amyar *等人* [21] 提出了一种用于COVID-19筛查的多任务深度学习（MTL）方法。MTL架构提案基于三项任务：COVID-19与正常与其他感染的分类、COVID-19病变分割和图像重建。Kassania及其合著者[22]。其中一项研究通过AI智能辅助分析系统分析了CT扫描，该系统是由该组织开发和拥有的程序。研究人员进行了一项包含20次试验的研究，以检查胸部CT扫描在识别COVID-19方面的精确性和实用性，以及其在手术环境中的潜在适用性。该研究评估了CT在识别有症状和无症状的COVID-19阳性个体方面的敏感性[23]。大多数COVID-19诊断技术寻找特定的CT扫描模式，并将其分类为COVID阳性、COVID阴性、COVID、非COVID、社区获得性肺炎（CAP）、细菌性肺炎、不同类型的肺炎正常、异常、感染、未感染[24]。

在他们的研究中，Xuehai *等人* [25] 的基于Self-Trans的模型结合自监督学习进行迁移学习，旨在减少过拟合。Aayush *等人* [26] 建立了一种将病例分为COVID阳性和COVID阴性组的方法。建议的模型使用了已经训练好的DenseNet-201，显示出97%的准确率。为了从CT切片中分离肺部区域，Wu *等人* [27] 使用了阈值分割技术。他们开发了一个DL模型来区分COVID阳性和COVID阴性，在此测试中准确率为76%。

Wang *等人* [28] 开发了一个inception网络，与迁移学习神经网络结合使用，以对COVID-19阳性/阴性病例进行分类。其准确率为76%。Mishra *等人* [29] 提出的策略整合了每个单独深度CNN的预测，以防止对COVID-19类别产生不准确的预测。Shah *等人* [30] 开发了CT-net10，一个深度LM，用于对COVID-19阳性和阴性病例进行分类。它在VGC-19中获得了最高的准确率，并且在训练时间方面表现良好。Liu *等人* [31] 提出了一种病变注意力深度神经网络；该技术使用了多标签预测。Ning *等人* [32] 开发了一个基于VGC-16的系统，通过使用来自激活图的肺部提取来区分阴性/阳性病例，包括轻度和重度病例。Alshazly *等人* [33] 提出了基于ResNet和DenseNet的COVID-Nets，用于对COVID-19、正常病毒感染和健康类别进行分类，性能测试准确率为83%。Zhu *等人* [34] 预训练了一个Resnet50模型，用于对COVID-19和正常类别进行分类，准确率为93%。

在这项工作中，使用计算机断层扫描（CT）图像创建一个具有高准确性和少量可配置参数的BNN模型是极其令人惊叹的。BNN是使用二进制权重和激活的神经网络，与常规神经网络相比，可以减少内存需求和计算复杂性。

### 9.3 方法论

本章剩余部分的组织如下。
在9.2节中，我们讨论了数据集，并对基于BNN模型使用CT扫描图像的COVID-19诊断进行了讨论。在9.3节中，我们介绍了基于Python的Jupyter notebook工具和开发的BNN模型的结果。9.4节包含结论。

#### 9.3.1 数据集

计算机断层扫描，通常称为CT扫描，是在疾病流行阶段检测COVID-19患者的有效方法。为了解决这个问题，我们开发了一个名为COVID-CT的开源数据集。该数据集包括来自215名个体的约350张COVID-19 CT图像，以及463张正常CT扫描。一位自疫情开始以来一直在发现和治疗COVID-19病例的资深医生确认该数据集是有用的。中国武汉同济医院的一位顶级医生，在1月至4月疫情期间识别和护理了大量COVID-19患者，确认这些信息是有用的，数据可从此链接下载：https://github.com/UCSD-AI4H/COVID-CT。

#### 9.3.2 二进制神经网络（BNN）

CNN在各种计算机视觉应用中表现出色，包括文本的分类和检测。CNN的信息可以使用密集网络架构进行压缩。这些技术通过使用精确的浮点值作为权重，在最小化参数和处理数量的同时最小化精度损失。相反，可以通过消除全精度浮点值的激活和权重来减少信息，这些值需要4字节的存储空间，并且通常被使用。相反，这些系统使用精度较低的量化浮点整数（一位容量）权重和激活。BNN通过将权重和偏差编码为二进制值，节省了高达32 MB的内存，从而加快了处理器速度。此外，二进制操作如X-NOR和位计数可用于卷积计算，而不是算术运算。这些研究将公认的实值网络拓扑结构应用于BNN，如Alex-Net、Google-Net或Res-Net，但没有提供详细解释或对设计选择进行测试[35]。

我们首先快速解释关键二进制层开发思想。然后，我们介绍了三种常用的BNN方法：缩放因子、全精度初始训练和近似符号函数[36]。我们没有看到预期的准确度结果。我们通过经验展示了为什么这些策略在从头开始训练时效果较差。这项工作鼓励我们寻找更好的BNN训练方法。

BNN是一种神经网络，其网络权重和激活都采用二进制值。在传统神经网络中，实值权重和激活通常使用浮点数表示。然而，在二值神经网络中，这些值被限制为二值，通常是−1和1或0和1。

二值神经网络中的二值表示具有以下几个优点：

- 1. 内存和计算效率：与实数值相比，二值所需的存储内存更少，算术运算的计算复杂度更低。这使得二值神经网络在资源有限的环境中特别有用，例如嵌入式系统或移动设备。
- 2. 能源效率：与传统神经网络相比，二值神经网络可以更节能，因为二值运算（如按位异或和位计数）可以用低功耗硬件电路实现。
- 3. 模型尺寸减小：通过使用权重和激活值，神经网络模型的尺寸显著减小，更易于存储和部署。
- 4. 鲁棒性增强：二值对噪声和扰动的敏感性较低，这使得二值神经网络在某些场景下（如高干扰环境或精度有限的硬件）更具鲁棒性。

然而，训练二值神经网络可能具有挑战性。传统的优化技术（如梯度下降）由于二值的不连续性而无法直接应用。已经开发了几种方法来解决这些问题，包括使用近似、正则化技术或特殊的训练算法，如二值连接或XNOR-Net [37]。

二值神经网络已在众多领域找到应用，例如语音识别、计算机视觉和语言处理。虽然它们可能无法达到其实值对应物相同的准确度水平，但二值神经网络在性能和效率之间提供了权衡，使其适用于特定用例 [38]。

卷积层在深度学习架构中被广泛使用，如图9.1所示，用于处理和分析具有空间关系的数据，例如图像。它们将滤波器（也称为核）应用于输入数据，执行一系列局部计算以提取特征（图9.1）。

### 9.4 二值层实现

用于二值激活的Sign函数将浮点数转换为二值。G（权重/激活）值分别使用确定性和随机性函数进行二值化。[39]。Sign函数定义如下：

$$G^b = \text{Sign}(G) = \begin{cases} +1 & \text{if } G \geqslant 0, \\ -1 & \text{otherwise} \end{cases}$$ (9.1)

该技术使用了直通估计器，但它还有一个额外的特点，即如果输入过大，它会取消梯度，正如Hubara及其同事[12]所建议的。假设c是目标函数，R_i是输入实整数，R_o是输出二值数，范围从−1到1。

使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_224_0.png)

全精度

二值

图9.1. CNN和BNN模型的卷积操作方法。

$$G^b = \begin{cases} +1 \text{ with probability } p = \sigma(G), \\ -1 \text{ with probability } 1 - p, \end{cases}$$

(9.2)

$$\sigma(G) = \max(0, \min(1, \frac{G+1}{2}))$$

(9.3)

在大多数情况下，使用确定性函数；然而，在少数试验中，随机性函数被用于激活。

除了对权重和激活进行二值化外，还有两个关键方面必须存在，二值神经网络才能正常工作：

为了使优化器正常工作，需要实值权重，并且这些权重必须使用实值变量获取。尽管我们使用二值权重和激活，但优化过程使用的是实值权重 [40]。

在尝试使用确定性或随机性函数对二值数据进行编码时，我们遇到了一个额外的挑战。在反向传播过程中，该函数的导数变为零，这意味着整个梯度也变为零。因此，我们可以使用饱和直通估计器，该估计器最初由Hinton提出，并由Bengio研究。在饱和信号变换编码中，符号函数的导数被修改并替换为不同的函数。这是一种简写方式，表示当$x=1$时，导数零被更改为恒等（1）。因此，当$x$过大时，它会消除梯度，因为此时导数为0（图9.2）。

9-7

![](img/46264a05a534b6eda30404030d74db15_225_0.png)

图9.2. 所提框架的框图表示。

![](img/46264a05a534b6eda30404030d74db15_225_1.png)

图9.3. 所提框架的层表示。

二值神经网络是一种使用二值作为网络权重和激活的神经网络。在传统神经网络中，权重和偏差通常表示为精度在8到32位之间的实数，通常以浮点表示法表示。然而，在二值神经网络中，这些值被限制为二值，通常是−1和1（图9.3）。

#### 9.4.1 QuantConv2D (QC)

QuantConv2D (QC)，顾名思义，将量化引入卷积层。量化是减少神经网络中值范围的方法，通常降低到较低位表示（如8位或二值）。它通常用于提高计算效率、减少内存需求，并实现资源受限设备上的部署。QuantConv2D的操作类似于标准卷积层，但使用量化后的权重和激活。激活和权重由离散值而不是连续值表示。这最小化了层的内存影响和操作复杂度。

QuantConv2D中使用的具体量化方案可能有所不同。它可能涉及定点量化等技术，其中实值权重和激活被量化为固定位数。或者，可以采用二值量化，其中权重和激活被限制为二值。

由于精度降低，量化过程会引入一些信息损失。然而，现代量化技术旨在通过使用训练感知量化或训练后量化等技术来最小化这种损失。这些方法优化量化过程，以尽可能保持模型准确性。总体而言，QuantConv2D是卷积层的一个变体，它结合了量化，以在卷积神经网络中实现高效和低精度的计算。

#### 9.4.2 批量归一化 (BN)

BN是一种在神经网络（包括二值神经网络）中常用的技术，用于归一化层的激活。

在传统神经网络中，BN通过在训练期间归一化小批量内激活的均值和方差来操作。这种归一化有助于解决内部协变量偏移，通常被称为训练期间层输入分布改变的现象。通过归一化激活，BN旨在稳定和改善训练过程。

然而，在二值神经网络中，由于激活的二值性质，BN的应用略有不同。由于激活被限制为二值（−1和1或0和1），以与传统BN相同的方式计算均值和方差是不可行的。

二值批量归一化是专门为二值神经网络设计的BN的修改版本。BN不是计算均值和方差，而是对输入执行二值化操作。这种二值化通常涉及将激活阈值化为二值−1和1或0和1。

二值神经网络中的BN操作可以如下：

- 1. 根据所使用的特定二值化方案，计算激活（即二值）的均值和方差。
- 2. 通过减去均值并除以方差的平方根来归一化二值激活。
- 3. 对归一化后的激活应用比例因子和偏移参数，为层提供额外的灵活性。

通过应用BN，二值神经网络即使使用二值激活，也能从BN的正则化和稳定效应中受益。BN有助于缓解与二值权重和激活相关的训练挑战，并提高二值神经网络的性能和收敛性。

#### 9.4.3 最大池化层 (MPLs)

最大池化层是卷积神经网络中广泛使用的组件。在卷积神经网络或二值神经网络中，最大池化是一种通过将输入划分为非重叠矩形区域并输出每个区域的最大值来对输入进行下采样的技术。这有助于减少输入的空间维度，同时保留最显著的特征。

最大池化层具有固定的池大小（例如，2×2或3×3）和步幅，步幅决定了池窗口在输入上移动的步长。最常见的choice 是一个大小为 2×2、步幅为 2 的池化层，它将输入的空间维度减半。

最大池化的主要目标是在保留最重要特征的同时，减小输入图像的维度。通过对输入进行下采样，最大池化有助于降低后续层的计算复杂度和参数数量。此外，最大池化可以增强网络对输入数据中微小变化或平移的鲁棒性。更重要的是，最大池化提供了一定程度的平移不变性。这意味着即使输入特征发生轻微偏移，池化操作仍然能够捕捉到局部区域内的最强特征。这一特性在特征精确空间位置不至关重要的任务中（例如图像分类）可能非常有利。

MPL 通常应用于 CNN 架构中的卷积层之间。它们通常在一个或多个 CL 之后应用，以逐步减少特征图的元素数量。MPL 的参数包括窗口大小和步幅。窗口大小决定了选择最大值的局部区域的大小。常见的选择是 2×2 或 3×3 的窗口。步幅决定了窗口在输入上移动的步长。步幅为 2 会使输出大小减半，而步幅为 1 则保留更多的空间信息。值得注意的是，最大池化是一种非参数操作，不涉及任何可学习的参数。网络在整体训练过程中根据训练数据学习池化行为和池化区域。

#### 9.4.4 全连接层 (FCLs)

FCLs 是神经网络中常用的一种层类型。在全连接层中，每个神经元都与前一层中的每个神经元相连，从而形成密集或完全连接的结构。这些层在学习复杂关系和基于学习预测特征方面起着至关重要的作用。

FCLs 将展平的特征向量作为输入，并学习特征的复杂组合以进行预测。全连接层从上一层的所有神经元获取信息，并应用激活函数（例如 ReLU 或 sigmoid）来引入非线性。每个 FCL 中的总神经元数和网络的深度取决于具体的问题和架构 [41]。最终的全连接层通常具有与所需输出相同数量的神经元，应用的激活函数取决于问题的性质（例如，分类任务使用 softmax）。

FCL 的权重在训练过程中使用优化算法（例如反向传播）进行调整，以最小化定义的损失函数。这使得网络能够学习有意义的表示，并基于学习到的特征做出准确的预测。

#### 9.4.5 量化全连接层 (QD)

在量化全连接层中，权重和激活值都被量化为更少的位数（例如 4 位或 8 位），而不是典型的 32 位浮点数表示。这减少了层的内存占用和计算成本，同时仍允许网络达到合理的精度。计算效率和空间不变性是卷积神经网络的关键方面。

量化全连接层将展平的特征向量作为输入，并使用减少的位表示来学习特征的复杂组合。量化全连接层中的每个神经元都从上一层的每个神经元接收输入，并应用非线性函数进行激活。

每个量化全连接层中的神经元数量、量化位大小和网络的深度取决于具体的问题和架构。最终的量化全连接层通常具有与所需输出相同数量的神经元，应用的激活函数取决于出现的问题。量化全连接层的权重在训练过程中使用优化算法（例如反向传播）进行调整，以最小化定义的损失函数。这使得网络能够学习有意义的表示，并基于减少位数的学习特征做出准确的预测。

#### 9.4.6 激活函数

应用于神经网络中神经元或一组神经元的数学形式的激活函数。它为网络引入非线性，允许学习复杂模式并对输入数据进行非线性变换。激活函数在决定神经元的输出以及最终神经网络的整体性能方面起着重要作用。以下是一些常用的激活函数。

##### Sigmoid

Sigmoid 函数，或称逻辑函数，将输入范围映射到 0 和 1 之间。它具有 S 形函数曲线，由以下公式给出：

$$f(R) = 1/(1 + \exp(-R))$$

Sigmoid 函数过去被广泛使用，但由于梯度消失问题，已不再适用于隐藏层。此外，它被用于神经网络的最后一层，用于涉及二元决策的任务，例如在两种可能性之间进行选择（例如，是或否），其中需要计算与每个选项相关的概率。

##### Softmax

Softmax 函数也应用于神经网络的最后一层，用于不同的分类问题。该过程将实数形式的向量作为输入，并将其归一化为概率分布。它确保输出值之和为 1，使其适合表示类别概率。Softmax 函数由以下公式给出：

$$f(R) = \exp(R)/\text{sum}(\exp(R))$$

它通常与交叉熵损失函数结合使用。

### 9.5 结果

由于二元操作的离散性和不可微性，BNNs 呈现出独特的训练挑战。需要采用专门的技术，例如近似、松弛方法或梯度估计，来有效训练 BNNs。这些挑战需要仔细考虑以实现最佳性能（图 9.4 和图 9.5 以及表 9.1–9.3）。

#### 9.5.1 Python 伪代码

- 二元神经网络中的核指的是网络卷积层中使用的卷积核或滤波器。在卷积神经网络 (CNNs) 中，卷积核是应用于输入数据的小矩阵，用于提取特征和执行空间滤波。
- 在二元神经网络中，卷积核也是二元的。卷积核由二元值（-1 或 +1）组成，而不是使用实数值权重。这些二元卷积核用于对二元输入数据执行二元卷积。二元卷积涉及简单的操作，例如按位同或 (XNOR) 和置位计数 (pop count)（计算置位比特的数量）。
- 具有二元核的二元神经网络因其高效计算和低内存需求的潜力而受到关注。它们在计算资源有限的场景中（例如移动和嵌入式设备）特别有用。通过对权重和激活值都使用二元值，二元神经网络可以实现更快的推理，并且比传统神经网络需要更少的内存存储。

![](img/46264a05a534b6eda30404030d74db15_229_0.png)

图 9.4. 20 个 epoch 的模型精度。

##### 模型损失

![](img/46264a05a534b6eda30404030d74db15_230_0.png)

图 9.5. 20 个 epoch 的模型损失。

表 9.1. 10 个 epoch 的前五名验证精度（折 1–5）。

| Epochs No. | Accuracy-1 | Accuracy-2 | Accuracy-3 | Accuracy-4 | Accuracy-5 |
|---|---|---|---|---|---|
| 1 | 0.9549 | 0.9790 | 0.9800 | 0.9935 | 0.9895 |
| 2 | 0.9680 | 0.9765 | 0.9880 | 0.9875 | 0.9965 |
| 3 | 0.9735 | 0.9810 | 0.9820 | 0.9895 | 0.9955 |
| 4 | 0.9725 | 0.9870 | 0.9865 | 0.9955 | 0.9915 |
| 5 | 0.9680 | 0.9880 | 0.9930 | 0.9945 | 0.9945 |
| 6 | 0.9680 | 0.9840 | 0.9915 | 0.9920 | 0.9980 |
| 7 | 0.9690 | 0.9800 | 0.9910 | 0.9925 | 0.9985 |
| 8 | 0.9730 | 0.9850 | 0.9905 | 0.9960 | 0.9945 |
| 9 | 0.9805 | 0.9880 | 0.9890 | 0.9955 | 0.9945 |
| 10 | 0.9700 | 0.9890 | 0.9945 | 0.9955 | 0.9935 |
| 11 | 0.9775 | 0.9815 | 0.9890 | 0.9950 | 0.9980 |

# 使用Python进行图像处理

表9.2. 所提模型使用的总参数量。

| 序号 | 总参数量 | 可训练参数量 | 不可训练参数量 |
|---|---|---|---|
| 1 | 14 475 398 | 14 471 298 | 4100 |

表9.3. 与不同模型的参数量比较（单位：百万）。

| 序号 | Alex-Net | VGG16 | Res-Net | MobileNet | 所提模型 |
|---|---|---|---|---|---|
| 1 | 62.3 | 138 | 11 | 13 | 1.14 |

十折交叉验证Python伪代码：

```python
# load the required libraries (some library mention below)
import numpy
import tensorflow
from sklearn.metrics import confusion_matrix, accuracy_score, f1_score, precision_score
from sklearn.model_selection import StratifiedKFold
from PIL import Image
import random
import sys
import cv2
import os
import larq as lq  # for BNN
from tensorflow.keras.models import Sequential
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.compat.v1 import ConfigProto
from tensorflow.keras.callbacks import TensorBoard, ModelCheckpoint
```

```python
# load the image into system memory
from zipfile import ZipFile
data = "Ct_covid.zip"
with ZipFile(data, 'r') as zip:
    zip.extractall()
print('Done')
```

```python
# Code logic will include the epochs and the validation accuracy
FOLD = StratifiedKFold(n_splits=10, shuffle=True)
FOLD.get_n_splits(P, Q)
fold_number = 0  # initially
for train_index, validation_index in FOLD.split(P, Q):
    transfer_folders('validation', 'Train', 1.0)
    fold_number += 1
    print("Results", fold_number)
    P_train, P_validation = P[train_index], P[validation_index]
    Q_train, Q_validation = Q[train_index], Q[validation_index]
    validation_data_generator = ImageDataGenerator(rescale=1/255)
    test_data_generator = ImageDataGenerator(rescale=1/255)
```

```python
# Build and train the model
batch_size = 32
epochs = 20
num_channels = 1
number_of_class_labels = len(class_labels)
input_image_row, input_image_column = 64, 64  # image size of Input
```

```python
train_path = os.path.join(dataset_folder, 'Training')
validation_path = os.path.join(dataset_folder, 'Validation')
test_path = os.path.join(dataset_folder, 'Testing')

def get_model():
    model = tf.keras.models.Sequential([
        lq.layers.QuantConv2D(128, 3,
            kernel_quantizer="ste_sign",
            kernel_constraint="weight_clip",
            use_bias=False,
            input_shape=(64, 64, 1)),
        tf.keras.layers.BatchNormalization(momentum=0.999,
            scale=False),
        lq.layers.QuantConv2D(128, 3, padding="same",
            **kwargs),
        tf.keras.layers.MaxPool2D(pool_size=(2, 2),
            strides=(2, 2)),
        tf.keras.layers.BatchNormalization(momentum=0.999,
            scale=False),
        lq.layers.QuantConv2D(256, 3, padding="same",
            **kwargs),
        tf.keras.layers.BatchNormalization(momentum=0.999,
            scale=False),
        lq.layers.QuantConv2D(256, 3, padding="same",
            **kwargs),
        tf.keras.layers.MaxPool2D(pool_size=(2, 2),
            strides=(2, 2)),
        tf.keras.layers.BatchNormalization(momentum=0.999,
            scale=False),
        lq.layers.QuantConv2D(512, 3, padding="same",
            **kwargs),
        tf.keras.layers.BatchNormalization(momentum=0.998,
            scale=False),
        tf.keras.layers.MaxPool2D(pool_size=(2, 2),
            strides=(2, 2)),
        tf.keras.layers.BatchNormalization(momentum=0.998,
            scale=False),
        tf.keras.layers.Flatten(),
        lq.layers.QuantDense(512, **kwargs),
        tf.keras.layers.BatchNormalization(momentum=0.998,
            scale=False),
        lq.layers.QuantDense(2, **kwargs),
        tf.keras.layers.BatchNormalization(momentum=0.998,
            scale=False),
        tf.keras.layers.Activation("softmax")
    ])
    return model

kwargs = dict(input_quantizer="ste_sign",
              kernel_quantizer="ste_sign",
              kernel_constraint="weight_clip",
              use_bias=False)
model = get_model()
model.compile(optimizer='Adam',
              metrics=['accuracy'],
              loss='categorical_crossentropy')
model.summary()
```

### 9.6 结论

二值神经网络在分析COVID-19 CT图像时，在降低内存需求和计算复杂度方面展现出了潜力。与标准神经网络相比，二值神经网络对权重和激活值都采用二值表示，这可能导致更快的推理速度和更少的内存占用。然而，必须强调的是，将二值神经网络应用于COVID-19 CT图像解读仍是一个不断发展的领域，存在诸多亟待解决的挑战。由于二值运算的不连续和不可微特性，使用二值核训练二值神经网络是最大的困难之一。为了有效训练二值神经网络，必须采用专门的方法，例如近似、松弛方法或梯度估计。

尽管存在这些障碍，初步研究和测试已显示出令人鼓舞的结果。二值神经网络已被证明能够识别和分类CT扫描中与COVID-19相关的异常。由于其计算效率高且内存需求低，它们是实时和资源受限应用（如即时诊断或部署在移动和嵌入式设备上）的可行选择。为了优化二值神经网络用于COVID-19 CT图像分析，需要进一步的研究和开发。这包括探索更好的训练程序、在更大的数据集上评估性能，以及将结果与经典神经网络和其他深度学习方法进行比较。二值神经网络在医学领域，特别是COVID-19诊断中的应用，仍然是一个活跃的研究领域，未来的进展可能会带来更稳健和准确的解决方案。

## 参考文献

- [1] Huang C, Wang Y, Li X and Ren L 2020 Clinical features of patients infected with 2019 novel coronavirus in Wuhan, China *Lancet* **395** 497–506
- [2] Guan W, Ni Z, Hu Y and Liang W 2019 Clinical characteristics of coronavirus disease in China *N. Engl. J. Med.* **382** 1708–20
- [3] Lu H, Stratton C W and Tang Y W 2020 Outbreak of pneumonia of unknown etiology in Wuhan, China: the mystery and the miracle *J. Med. Virol.* **92** 401
- [4] Kubina R and Dziedzic A 2020 Molecular and serological tests for COVID-19. A comparative review of sars-cov-2 coronavirus laboratory and point-of-care diagnostics *Diagnosis* **10** 434
- [5] Perumal V, Narayanan V and Rajasekar S J S 2021 Prediction of COVID-19 with computed tomography images using hybrid learning techniques *Dis. Markers* **2021** 5522729
- [6] Polsinelli M, Cinque L and Placidi G 2020 A light CNN for detecting COVID-19 from CT scans of the chest *Pattern Recogn. Lett.* **140** 95–100
- [7] Iandola F N, Han S, Moskewicz M W and Ashraf K 2016 SqueezeNet: AlexNet-level accuracy with 50x fewer parameters and <0.5 MB model size *arXiv preprint* arXiv:1602.07360
- [8] Bethge J, Yang H, Bornstein M and Meinel C 2019 Back to simplicity: How to train accurate BNNs from scratch? *arXiv preprint* arXiv:1906.08637
- [9] Rastegari M, Ordonez V, Redmon J and Farhadi A 2016 Xnor-net: imagenet classification using binary convolutional neural networks *European Conference on Computer Vision (Berlin: Springer)* 525–42
- [10] Wang J, Bao Y, Wen Y and Lu H 2020 Prior-attention residual learning for more discriminative COVID-19 screening in CT images *IEEE Trans. Med. Imag.* **39** 2572–83
- [11] Wang L, Lin Z Q and Wong A 2020 COVID-net: a tailored deep convolutional neural network design for detection of COVID-19 cases from chest x-ray images *Sci. Rep.* **10** 19549
- [12] Ozturk T, Talo M, Yildirim E A, Baloglu U B, Yildirim O and Acharya U R 2020 Automated detection of COVID-19 cases using deep neural networks with x-ray images *Comput. Biol. Med.* **121** 103792
- [13] Wang G, Liu X, Shen J, Wang C, Li Z, Ye L, Wu X, Chen T, Wang K, Zhang X *et al* 2021 A deep-learning pipeline for the diagnosis and discrimination of viral, non-viral and COVID-19 pneumonia from chest x-ray images *Nat. Biomed. Eng.* **5** 509–21
- [14] Xu X, Jiang X, Ma C, Du P, Li X, Lv S, Yu L, Ni Q, Chen Y, Su J *et al* 2020 A deep learning system to screen novel coronavirus disease 2019 pneumonia *Engineering* **6** 1122–9
- [15] Song Y, Zheng S, Li L, Zhang X, Zhang X, Huang Z, Chen J, Wang R, Zhao H, Chong Y *et al* 2021 Deep learning enables accurate diagnosis of novel coronavirus (COVID-19) with CT images *IEEE/ACM Trans. Comput. Biol. Bioinform.* **18** 2775–80
- [16] Ardakani A A, Kanafi A R, Acharya U R, Khadem N and Mohammadi A 2020 Application of deep learning technique to manage COVID-19 in routine clinical practice using CT images: results of 10 convolutional neural networks *Comput. Biol. Med.* **121** 103795
- [17] Chen J, Wu L, Zhang J, Zhang L, Gong D, Zhao Y, Chen Q, Huang S, Yang M, Yang X *et al* 2020 Deep learning-based model for detecting 2019 novel coronavirus pneumonia on high-resolution computed tomography *Sci. Rep.* **10** 19196
- [18] Huang L, Han R, Ai T, Yu P, Kang H, Tao Q and Xia L 2020 Serial quantitative chest CT assessment of COVID-19: a deep learning approach *Radiol. Cardiothorac. Imaging* **2** e200075
- [19] Wang S, Zha Y, Li W, Wu Q, Li X, Niu M, Wang M, Qiu X, Li H, Yu H *et al* 2020 A fully automatic deep learning system for COVID-19 diagnostic and prognostic analysis *Eur. Respir. J.* **56** 2000775
- [20] Maghdid H S, Asaad A T, Ghafoor K Z, Sadiq A S, Mirjalili S and Khan M K 2021 Diagnosing COVID-19 pneumonia from x-ray and CT images using deep learning and transfer learning algorithms *Proc. Multimodal Image Exploitation and Learning, Online, 12–16 April 2021 vol. 11734 (Bellingham, WA: SPIE)* pp 99–110

[21] Amyar A, Modzelewski R, Li H and Ruan S 2020 基于多任务深度学习的COVID-19肺炎CT成像分析：分类与分割 *Comput. Biol. Med.* **126** 104037

[22] Kassania S H, Kassanib P H, Wesolowskyc M J, Schneidera K A and Detersa R 2021 基于机器学习的X光和CT图像中冠状病毒疾病（COVID-19）自动检测 *Biocybern. Biomed. Eng.* **41** 867–79

[23] Zhang H T, Zhang J S, Zhang H H, Nan Y D, Zhao Y, Fu E Q, Xie Y H, Liu W, Li W P, Zhang H J *et al* 2020 基于深度学习软件的COVID-19肺炎自动检测与量化：CT成像分析 *Eur. J. Nucl. Med. Mol. Imaging* **47** 2525–32

[24] Shao J M, Ayuso S A, Deerenberg E B and Elhage S A 2020 COVID-19诊断中胸部CT的系统性综述及其在外科环境中的潜在应用 *Colorectal Dis* **22** 993–1001

[25] Yang X, He X, Zhao J and Zhang Y 2020 COVID-CT-dataset：一个关于COVID-19的CT扫描数据集 arXiv预印本 arXiv:2003.13865

[26] Jaiswal A, Gianchandani N, Singh D and Kumar V 2020 基于DenseNet201的深度迁移学习对COVID-19感染患者的分类 *J. Biomol. Struct. Dyn.* **39** 1–8

[27] Wu X, Hui H, Niu M and Li L 2020 基于深度学习的多视图融合模型用于筛查2019新型冠状病毒肺炎：一项多中心研究 *Eur. J. Radiol.* **128** 109041

[28] Wang S, Kang B, Ma J and Zeng X 2021 一种使用CT图像筛查冠状病毒疾病（COVID-19）的深度学习算法 *Eur. Radiol.* **31** 6096–104

[29] Mishra A K, Das S K, Roy P and Bandyopadhyay S 2020 基于深度卷积神经网络从胸部CT图像识别COVID-19 *J. Heal. Eng.* **2020** 8843664

[30] Shah V, Keniya R, Shridharani A and Punjabi M 2021 使用CT扫描图像和深度学习技术诊断COVID-19 *Emerg. Radiol.* **28** 497–505

[31] Liu B, Gao X, He M and Lv F 2020 基于胸部CT图像的在线COVID-19诊断：病灶注意力深度神经网络 *MedRxiv*

[32] Ning W, Lei S, Yang J and Cao Y 2020 用于通过深度学习预测COVID-19结果的肺炎患者临床数据开放资源 *Nat. Biomed. Eng.* **4** 1197–207

[33] Alshazly H, Linse C, Abdalla M and Barth E 2021 COVID-nets：用于使用胸部CT扫描检测COVID-19的深度CNN架构 *MedRxiv*

[34] Zhu Z, Zhang X, Tao G and Dan T 2021 通过在大型患者队列上进行深度学习，对压缩胸部CT图像进行COVID-19分类 *Comp. Life. Sci.* **13** 73–82

[35] Zhang J and Verma N 2019 一种在130纳米CMOS中实现700 TOPS/W和6 TOPS/mm²的内存计算DNN *IEEE J. Emerging and Selected Topics in Circuits and Systems* **9** 358–66

[36] Redmon J, Divvala S K, Girshick R B and Farhadi A 2016 你只需看一次：统一的实时目标检测 *IEEE Conf. on Computer Vision and Pattern Recognition* vol 8 (Piscataway, NJ: IEEE) 779–88

[37] Ren S, He K, Girshick R and Sun J 2015 Faster R-CNN：通过区域提议网络实现实时目标检测 *Adv. Neural Inf. Process.ing Syst.* **28** 91–9

[38] Szegedy C, Liu W, Jia Y, Sermanet P, Reed S, Anguelov D, Erhan D, Vanhoucke V, Rabinovich A *et al* 2015 用卷积深入探索 *IEEE Conference on Computer Vision and Pattern Recognition (CVPR)* (Piscataway, NJ: IEEE)

[39] Tang W, Hua G and Wang L 2017 如何训练一个高精度的紧凑型二值神经网络 *Thirty-First AAAI Conf. on Artificial Intelligence* (Washington, DC: AAAI)

[40] Wan D, Shen F, Liu L, Zhu F, Qin J, Shao L and Tao Shen H 2018 TBN：具有三元输入和二值权重的卷积神经网络 *Computer Vision — ECCV 2018* (Berlin: Springer) 322–39

[41] Yang H, Fritzsche M, Bartz C and Meinel C 2017 Bmxnet：一个基于mxnet的开源二值神经网络实现 *Proc. ACM on Multimedia Conf.* (New York: ACM) pp 1209–128

IOP Publishing

# 使用Python进行图像处理

一种实用方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第10章

## 图像去斑点方法综述与实现

Rishab Sarkar 和 P V Sudeep

斑点噪声是图像上存在的颗粒状图案，导致图像对比度低、分辨率低。在医学成像领域，关键的诊断程序，如医学超声（US）和光学相干断层扫描（OCT）图像，常常因斑点噪声的存在而出现显著的质量下降，这对诊断的准确性产生了负面影响。因此，文献中提出了许多减轻医学图像中斑点噪声的方法。在空间域和变换域中使用的传统去斑点滤波器需要手动参数设置。另一方面，数据驱动的去斑点方法通过自动的代表性特征学习来提高医学图像的整体质量，并提供改进的去斑点性能和对重要图像细节的保留。最近，深度学习方法在数据驱动的方法中流行起来，并已成为提供卓越去斑点结果的有前途的解决方案。在本章中，我们回顾了过去开发的重要图像去斑点方法。此外，我们深入探讨了用于图像去斑点的深度学习方法的设计周期，并提供了说明性示例。在本章中，我们使用Python脚本实现了去斑点滤波器。此外，需要指出的是，我们包含了一些示例实验，仅用于说明目的，以便对结果进行定性和定量比较。

### 10.1 引言

医学成像技术是非侵入性程序，使医生能够在无需手术干预的情况下观察身体内部。医学成像彻底改变了各种医疗状况的诊断和治疗。X射线摄影是一种流行的方法，利用电离辐射进行骨骼成像。CT扫描仪利用X射线和计算机处理来产生身体内部的详细横截面图像。它通常用于诊断和监测癌症、心脏病和创伤性损伤等状况[24]。MRI是一种使用磁场和无线电波创建身体内部详细图像的成像技术。它在神经学、骨科、心脏病学、肿瘤学和腹部成像等多个医学领域都很有用[26]。PET[10]和SPECT[40]是核医学成像技术，提供独特的功能信息，补充了从其他成像方式获得的解剖细节。PET和SPECT扫描分别使用发射正电子和伽马射线的放射性示踪剂。两种扫描都涉及将放射性示踪剂注射到患者的血液中，示踪剂根据代谢活动在感兴趣的区域积聚。发射的辐射由专用相机检测，计算机算法创建显示放射性示踪剂分布的详细图像。PET和SPECT扫描广泛用于诊断和监测各种医疗状况，包括癌症、心血管疾病、神经系统疾病和精神疾病。医学光学成像指的是一组使用光来可视化和捕获体内生物组织和结构图像的成像技术。

OCT使用低相干光有效地捕获组织的高分辨率横截面图像。它在眼科中用于成像视网膜并识别黄斑变性和青光眼等疾病。OCT也用于皮肤病学、心脏病学和胃肠病学，以可视化组织层和结构[11]。与OCT相比，US成像使用高频声波而不是光。超声是非侵入性的、便携的且安全的，使其成为一种多功能的成像方式。它通常用于产科进行产前成像，以及心脏病学、放射学和许多其他医学专科[22]。

然而，各种因素，如设备故障、电气干扰、患者移动和组织特性的变化，在图像采集过程中会导致噪声[27]。采集图像中噪声的存在可能使准确解释图像变得困难，并可能导致错误的诊断或治疗。医学图像中的噪声可以采取不同的形式，例如像素强度的随机变化、图像中的条纹或线条，或由于运动引起的失真和模糊。在X射线、CT扫描、US、MRI中发现的高斯噪声是由成像设备产生的电信号波动引起的[16]，而在PET和SPECT中发现的泊松噪声是由于低光照成像场景中光子检测的统计性质造成的[15]。在US和OCT中发现的斑点噪声表现为图像中的颗粒状图案，由成像系统的相干性质引起[3]。管理这些不同类型的噪声对于医学成像中的准确图像分析、诊断和治疗计划至关重要，这需要开发强大的降噪技术。

### 10.2 斑点噪声

斑点噪声是在通过相干成像系统（如合成孔径雷达（SAR）、US、OCT和激光成像[25]）获取的图像中遇到的常见现象。这种颗粒状干扰源于从成像物体反射回来的电磁波或声波。当波与粗糙表面相互作用时，会发生相长干涉和相消干涉，导致整个图像中出现随机散布的小亮点或暗点[6]。

散斑噪声的关键特征是其非高斯分布，这需要使用更复杂的统计模型来全面分析和描述它。散斑噪声的纹理状外观使其难以与其他类型的图像纹理或特征区分开来，这进一步增加了准确识别和表征组织结构的复杂性。此外，散斑噪声的外观和严重程度可能受到各种成像参数的影响，例如成像信号的波长、成像孔径的大小以及成像过程中采集的样本数量[25]。因此，开发能够有效处理不同成像模式下散斑噪声的通用去散斑算法仍然是一项具有挑战性的任务。

#### 10.2.1 医学图像中的散斑噪声特征

散斑噪声表现出几个具有挑战性的特征，包括随机性、相关性和纹理状外观。由于其随机且不可预测的性质，在不损害底层图像信息的情况下去除或过滤散斑噪声是困难的。然而，相邻像素之间存在一定的相关性，因为它们往往表现出相似的噪声水平。这种相关性可以在一定程度上用于图像降噪[31]。此外，对观测（含噪）图像进行更好的统计表征，可以极大地帮助开发有效的去散斑方法。

在超声成像中，散斑噪声的出现是由于高频声波被体内组织结构散射和反射后发生干涉所致。这些波产生的回波相互干扰，形成相长和相消干涉图样。根据每个单元的散射体数量密度（SND）[29]，散斑可分为四种类型：完全发育、完全分辨、部分发育和部分分辨。在这些类型中，实践中最常见的是完全发育和完全分辨散斑。在散射体数量较多的情况下，完全发育模型假设包络服从瑞利分布，该分布通常用于使用尺度参数表征散斑噪声的幅度[14]。虽然瑞利分布被广泛使用，但伽马分布通过调整形状和尺度参数提供了更大的灵活性，使其能够捕捉瑞利分布无法处理的散斑噪声统计特性[34]。

在文献中，Nakagami分布、对数正态分布、Rician逆高斯（RiIG）分布和威布尔分布是尝试对从超声图像中获得的经验分布进行建模的其他概率模型的几个例子。Nakagami分布为散斑噪声建模提供了一个通用框架，包含控制噪声形状和扩散的参数[19]。对数正态分布通常用于近似散斑噪声的分布。它假设噪声值的对数服从正态分布，并在建模偏斜或不对称噪声分布时提供了更大的灵活性[18]。此外，威布尔分布偶尔用于表示散斑噪声，因为它允许调整形状和尺度参数以捕捉不同的噪声特性[13]。因此，特定分布的选择取决于散斑噪声的独特特征以及特定应用或成像系统的要求。

此外，在OCT扫描中，散斑噪声的产生是由于被成像组织散射的光波发生干涉[35]。而且，与OCT相比，文献中存在更多尝试对超声图像中的散斑模式进行建模的研究。

#### 10.2.2 散斑噪声模型

乘性模型是描述散斑噪声的广泛使用的数学框架。根据该模型，在特定像素位置$(x, y)$处的观测图像$J(x, y)$被表示为真实底层场景$I(x, y)$与乘性噪声项$N(x, y)$的乘积。

$$J(x, y) = I(x, y) \cdot N(x, y) \quad (10.1)$$

这里，$I(x, y)$表示像素位置$(x, y)$处的实际图像，$N(x, y)$表示该位置的散斑噪声。

```python
def add_speckle_noise(image, gamma, sigma):
    # Ensure the input image is a numpy array
    image = np.array(image, dtype=float)
    # Generate zero-mean Gaussian noise
    noise = np.random.normal(0, sigma, size=image.shape)
    # Apply speckle noise according to the given mathematical model
    noisy_image = image + (image ** gamma) * noise
    # Ensure pixel values are in the valid range [0, 255]
    noisy_image = np.clip(noisy_image, 0, 255)
    return noisy_image.astype(np.uint8)

# Add speckle noise with sigma = 30
noisy_image1 = add_speckle_noise(img1, gamma=0.5, sigma=30)
noisy_image2 = add_speckle_noise(img2, gamma=0.5, sigma=30)
noisy_image3 = add_speckle_noise(img3, gamma=0.5, sigma=30)
noisy_image4 = add_speckle_noise(img4, gamma=0.5, sigma=30)
```

最近的研究表明，伽马分布[38]和Fisher–Tippett分布[33]适合拟合具有散斑噪声分布的观测数据。因此，在[9]中，作者提供了一个替代的散斑噪声模型，如下所示：

$J(x, y) = I(x, y) + I^\gamma(x, y) \cdot \eta(x, y)$

在这个方程中，$\eta(x, y) \sim N(0, \sigma^2)$表示零均值高斯噪声，$\gamma$的默认值为0.5。该模型通过考虑超声设备和相关的图像形成过程，提供了改进的图像统计捕捉能力[9]。这里，噪声分量依赖于图像的具体特征。代码片段中显示了向图像添加散斑噪声的Python代码。

这里，函数*add_speckle_noise*被定义为有三个输入。*image*、*gamma*和*sigma*分别代表输入图像、$\gamma$值和标准差。*gamma*和*sigma*参数直接控制噪声的幅度。*np.random.randn*方法生成一个与输入图像大小相同的随机噪声矩阵。乘性噪声变量包含$\Gamma(x, y) \eta(x, y)$矩阵，它通过逐元素加法添加到输入图像中，生成散斑图像。含噪图像的像素值被裁剪以确保它们落在有效的0-255范围内。此步骤防止了可能因噪声添加而产生的任何超出范围的值。最后，散斑图像使用*np.uint8*转换回无符号8位整数格式，以确保其具有适合图像表示的正确数据类型（图10.1）。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2

image1="C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/1.png"
image2="C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/2.png"
image3="C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/3.png"
image4="C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/4.png"

img1= cv2.imread(image1, 0)
img2= cv2.imread(image2, 0)
img3= cv2.imread(image3, 0)
img4= cv2.imread(image4, 0)
#image reshape
img1=cv2.resize(img1, (300,200))
img2=cv2.resize(img2, (300,200))
img3=cv2.resize(img3, (300,200))
img4=cv2.resize(img4, (300,200))
```

首先，我们导入了必要的库来读取和调整图像大小。

# 使用Python进行图像处理

![](img/46264a05a534b6eda30404030d74db15_243_0.png)

**图10.1.** 用于定性和定量研究的测试图像。(a) 原始干净图像（GT）。(b) 散斑图像（含噪）。

```python
#plotting clean image
plt.subplot(2,2,1)
plt.imshow(img1,cmap='gray')
plt.subplot(2,2,2)
plt.imshow(img2,cmap='gray')
plt.subplot(2,2,3)
plt.imshow(img3,cmap='gray')
plt.subplot(2,2,4)
plt.imshow(img4,cmap='gray')
```

之后，我们绘制了干净图像。接下来，我们向这些图像引入散斑噪声并绘制了散斑图像。

### 10.3 散斑噪声抑制方法

用于降低散斑噪声的方法，通常被称为去散斑方法，旨在减弱其影响并提升图像的视觉效果和诊断准确性。去散斑技术大致可分为传统去散斑方法和数据驱动方法。

#### 10.3.1 传统去散斑方法

传统去散斑方法包括在空间域或变换域中操作的滤波器。空间域去散斑方法计算效率高，直接对图像的原始像素值进行操作。这些技术假设图像中的噪声与底层信号相关。中值滤波 [23]、均值滤波 [7] 以及自适应滤波（如 Lee [42]、Frost [5] 和 Kuan 滤波器 [21]）都是空间域去散斑方法的例子。尽管上述滤波器能抑制散斑噪声，但在高散斑噪声情况下效果不佳，因为图像细节（如边缘）会被模糊 [36]。

另一方面，变换域方法对图像的变换系数进行操作。这些技术利用了图像噪声在变换域中可能具有与底层信号不同的统计分布这一事实。在小波域 [28]、离散余弦变换 (DCT) [1] 或主成分分析 (PCA) [4] 中开发的算法是变换域去散斑技术的例子。变换域去散斑方法在降低散斑噪声和保留图像细节方面相对更好。然而，变换域中的滤波器实现计算密集，并且可能在输出图像中引入块状伪影 [32]。在文献中，一些研究人员尝试结合空间域和变换域方法的优点，提出了混合方法，以进一步提高去散斑性能 [12]。

以下提供了实现不同流行传统去散斑方法的 Python 代码片段。

##### 10.3.1.1 Lee 滤波器

以下 Python 函数定义了 Lee 滤波器，通过将受散斑噪声污染的图像作为函数调用的输入之一来调用它，即可生成滤波后的输出。函数详情如下：

```python
from scipy.ndimage.filters import uniform_filter
from scipy.ndimage.measurements import variance

def lee_filter(image, window_size):
    image_mean = uniform_filter(image, (window_size, window_size))
    image_mean_square = uniform_filter(image**2, (window_size, window_size))
    image_variance = image_mean_square - image_mean**2

    overall_image_variance = variance(image)

    image_weights = image_variance / (image_variance + overall_image_variance)
    image_output = image_mean + image_weights * (image - image_mean)
    return image_output
```

```python
# Apply Lee filter with window size of 3x3
filtered_image1 = lee_filter(noisy_image1, window_size=3)
filtered_image2 = lee_filter(noisy_image2, window_size=3)
filtered_image3 = lee_filter(noisy_image3, window_size=3)
filtered_image4 = lee_filter(noisy_image4, window_size=3)
```

```python
#plotting filtered image
plt.subplot(2,2,1)
plt.imshow(filtered_image1,cmap='gray')
plt.title("img1")
plt.subplot(2,2,2)
plt.imshow(filtered_image2,cmap='gray')
plt.title("img2")
plt.subplot(2,2,3)
plt.imshow(filtered_image3,cmap='gray')
plt.title("img3")
plt.subplot(2,2,4)
plt.imshow(filtered_image4,cmap='gray')
plt.title("img4")
```

Lee 滤波器函数接受一个*输入图像*和一个*窗口大小*作为参数。*窗口大小*表示滤波窗口的维度。函数使用此*窗口大小*计算输入图像的均值（称为“图像均值”）和图像的平方均值（称为“image_mean_square”）。图像方差（衡量像素值变化程度的指标）通过从均方中减去平方均值来计算。为了确定滤波图像的权重，将图像方差除以图像方差与图像整体方差之和。图像的整体方差使用 `scipy.ndimage.measurements` 中的 `variance` 函数在原始噪声图像上计算。然后，通过将图像均值加上权重与原始图像及其均值之差的逐元素乘积来生成滤波图像。此过程应用于多个噪声图像，窗口大小为 3 × 3，滤波结果存储在单独的变量中。

##### 10.3.1.2 Kuan 滤波器

Kuan 滤波器的 Python 代码如下：

```python
def kuan_filter(image, window_size):
    # Convert image to float
    image = image.astype(np.float64)
    # Estimate local mean using uniform filter
    mean = uniform_filter(image, window_size)
    # Calculate the adaptive weight
    weight = np.where(image > mean, 1.0, image / mean)
    # Apply Kuan filter
    filtered_image = mean * weight
    return filtered_image.astype(np.uint8)

# Apply Kuan filter with window size of 3x3
filtered_image1 = kuan_filter(noisy_image1, window_size=3)
filtered_image2 = kuan_filter(noisy_image2, window_size=3)
filtered_image3 = kuan_filter(noisy_image3, window_size=3)
filtered_image4 = kuan_filter(noisy_image4, window_size=3)
```

Kuan 滤波器函数接受一个输入图像和一个窗口大小作为参数。图像首先被转换为浮点数据类型以进行精确计算。使用均匀滤波器估计图像的局部均值，该滤波器根据指定的窗口大小计算每个像素的均值。自适应权重的计算通过将图像的每个像素与其对应的均值进行比较来完成。如果像素值大于均值，则分配权重 1.0。否则，权重计算为像素值除以均值。此步骤确定每个像素对滤波结果的贡献。然后，通过将均值图像与权重图像逐元素相乘来应用 Kuan 滤波器。这会放大权重较高的像素，同时衰减权重较低的像素，从而得到滤波图像。最后，将滤波图像转换回无符号 8 位整数数据类型，这有助于节省内存并确保与专门需要 8 位图像的其他图像处理操作兼容。

##### 10.3.1.3 SBF 滤波器

挤压盒滤波器的 Python 代码如下：

```python
def sbf_filter(image, sigma_s, sigma_r):
    # Convert image to float
    image = image.astype(np.float64)
    # Normalizing the image to the range [0, 1]
    image = image / 255.0

    # Create a grid of coordinates
    rows, cols = image.shape
    X, Y = np.meshgrid(np.arange(cols), np.arange(rows))

    # Initialize the filtered image
    filtered_image = np.zeros_like(image)

    # Iterate over each pixel in the image
    for i in range(rows):
        for j in range(cols):
            # Get the center pixel intensity
            center = image[i, j]

            # Calculate the spatial distance weights
            spatial_weights = np.exp(-((X - j)**2 + (Y - i)**2) / (2 * sigma_s**2))

            # Calculate the range distance weights
            range_weights = np.exp(-(image - center)**2 / (2 * sigma_r**2))

            # Calculate the combined weights
            weights = spatial_weights * range_weights

            # Calculate the filtered pixel value
            filtered_pixel = np.sum(weights * image) / np.sum(weights)

            # Update the filtered image
            filtered_image[i, j] = filtered_pixel

    # Convert the filtered image to unsigned 8-bit integer format
    filtered_image = (filtered_image * 255).astype(np.uint8)

    return filtered_image

# Apply SBF filter with sigma_s = 3 and sigma_r = 0.1
filtered_image1 = sbf_filter(noisy_image1, sigma_s=3, sigma_r=0.1)
filtered_image2 = sbf_filter(noisy_image2, sigma_s=3, sigma_r=0.1)
filtered_image3 = sbf_filter(noisy_image3, sigma_s=3, sigma_r=0.1)
filtered_image4 = sbf_filter(noisy_image4, sigma_s=3, sigma_r=0.1)
```

##### 10.3.1.4 SRAD 滤波器

SBF 滤波函数需要三个参数：输入图像、空间标准差（sigma_s）和范围标准差（sigma_r）。该函数执行多个步骤来对图像进行滤波并生成输出。首先，将输入图像转换为浮点数据类型以进行精确计算，然后通过除以 255 将其归一化到 [0, 1] 范围内，假设输入图像的范围是 [0, 255]。接下来，使用 `np.meshgrid` 函数创建一个坐标网格，表示图像中每个像素的空间坐标。创建一个名为“滤波图像”的空数组来存储最终的滤波结果，其形状与输入图像相同。然后，代码使用嵌套循环遍历图像中的每个像素。对于每个像素，获取其中心强度值。使用每个像素与中心像素之间的欧几里得距离计算空间距离权重，称为空间权重。使用 `np.exp` 函数计算距离的指数衰减。类似地，基于每个像素与中心强度值之间的差异计算范围距离权重，称为范围权重，同样使用 `np.exp` 函数进行指数衰减。将空间和范围距离权重相乘以获得组合权重。滤波像素值计算为图像像素的加权和除以权重之和。将得到的滤波像素值赋给滤波图像数组中的相应位置。处理完所有像素后，通过乘以 255 并转换为无符号 8 位整数格式，将滤波图像重新缩放回 [0, 255] 范围。最后，将滤波图像作为函数的输出返回。

SRAD 滤波器的 Python 代码如下：

```python
def srad_filter(image, num_iterations, delta_t, lambda_value):
    # Convert image to float
    image = image.astype(np.float64)

    # Perform SRAD filtering
    for _ in range(num_iterations):
        # Compute gradient of the image
        gradient_x = cv2.Sobel(image, cv2.CV_64F, 1, 0, ksize=3)
        gradient_y = cv2.Sobel(image, cv2.CV_64F, 0, 1, ksize=3)

        # Compute diffusivity function
        diffusivity = 1 / (1 + (gradient_x**2 + gradient_y**2) / lambda_value**2)

        # Update image using anisotropic diffusion equation
        image += delta_t * (diffusivity * (gradient_x**2 + gradient_y**2) -
                           (1 - diffusivity) * image)

    # Normalize the filtered image
    min_val = np.min(image)
    max_val = np.max(image)
    filtered_image = ((image - min_val) / (max_val - min_val) * 255).astype(np.uint8)

    return filtered_image
```

```python
# Apply SRAD filter with 10 iterations, delta_t = 0.1, and lambda = 0.25
filtered_image1 = srad_filter(noisy_image1, num_iterations=10, delta_t=0.1, lambda_value=0.25)
filtered_image2 = srad_filter(noisy_image2, num_iterations=10, delta_t=0.1, lambda_value=0.25)
filtered_image3 = srad_filter(noisy_image3, num_iterations=10, delta_t=0.1, lambda_value=0.25)
filtered_image4 = srad_filter(noisy_image4, num_iterations=10, delta_t=0.1, lambda_value=0.25)
```

SRAD 滤波函数接受四个参数：输入图像、SRAD 滤波的迭代次数、时间步长（delta_t）以及控制扩散函数的参数（lambda 值）。该函数执行多个步骤，对图像应用各向异性扩散并获得滤波结果。首先，使用 NumPy 库的 `astype` 函数将输入图像转换为浮点数据类型以进行精确计算。在每次迭代中，使用 OpenCV 库的 `cv2.Sobel` 函数计算图像的梯度。这使用 Sobel 算子计算图像在 x 和 y 方向上的导数。然后，使用梯度信息计算扩散函数。其计算公式为 `1/(1 + (gradient_x**2 + gradient_y**2)/lambda_value**2)`，其中 `gradient_x` 和 `gradient_y` 分别表示 x 和 y 方向上的梯度。使用各向异性扩散方程更新图像，该方程根据每个像素位置的扩散值增强或平滑图像。更新后的图像计算为 `image += delta_t * (diffusivity * (gradient_x**2 + gradient_y**2) - (1 - diffusivity) * image)`。完成指定次数的迭代后，获得滤波图像。为确保图像在 [0, 255] 范围内，通过确定图像中存在最小值和最大值（`min_val` 和 `max_val`）对其进行归一化。然后使用公式 `((image - min_val)/(max_val - min_val) * 255)` 计算归一化图像。最后，使用 `astype` 函数将滤波图像转换为无符号 8 位整数格式，并作为函数的输出返回。

##### 10.3.1.5 Frost 滤波器

Frost 滤波器的 Python 代码如下：

```python
def frost_filter(image, window_size, alpha):
    # Convert image to float
    image = image.astype(np.float64)

    # Calculate the local mean
    local_mean = cv2.blur(image, (window_size, window_size))

    # Calculate the local variance
    local_variance = cv2.blur(image**2, (window_size, window_size)) - local_mean**2

    # Calculate the filtered image using Frost filter equation
    filtered_image = image - alpha * (image - local_mean) / np.maximum(local_variance, 1e-8)

    # Normalize the filtered image
    filtered_image = cv2.normalize(filtered_image, None, 0, 255, cv2.NORM_MINMAX, dtype=cv2.CV_8U)

    return filtered_image

# Apply Frost filter with window size = 3 and alpha = 1.5
filtered_image1 = frost_filter(noisy_image1, window_size=3, alpha=1.5)
filtered_image2 = frost_filter(noisy_image2, window_size=3, alpha=1.5)
filtered_image3 = frost_filter(noisy_image3, window_size=3, alpha=1.5)
filtered_image4 = frost_filter(noisy_image4, window_size=3, alpha=1.5)
```

Frost 滤波函数需要三个参数：输入图像、用于局部处理的窗口大小以及控制滤波强度的 alpha 参数。该函数执行多个步骤来应用 Frost 滤波器并获得滤波图像。首先，使用 NumPy 库的 `astype` 函数将输入图像转换为浮点数据类型（`np.float64`）以进行精确计算。接下来，使用 OpenCV 的 `cv2.blur` 函数计算局部均值，该函数应用框滤波器来确定大小为（`window_size`, `window_size`）的局部窗口内每个像素的平均值。通过使用 `**` 运算符对图像求平方，然后应用 `cv2.blur` 函数计算平方图像的平均值来计算局部方差。通过从计算出的平方图像平均值中减去局部均值的平方来获得局部方差。使用 Frost 滤波方程获得滤波图像：`filtered_image = image - alpha * (image - local_mean) / np.maximum(local_variance, 1e-8)`。该方程根据像素值与其局部均值之间的差异除以局部方差来调整像素强度。使用 `np.maximum` 函数避免除以零，确保分母至少为 `1e-8`。随后，使用 OpenCV 的 `cv2.normalize` 函数将滤波图像归一化到 [0, 255] 范围。此函数将滤波图像的像素值从其当前范围映射到 [0, 255] 范围，同时保留相对强度分布。最后，将归一化的滤波图像作为函数的输出返回。

为了评估这些方法在提高图像质量方面的有效性，采用了性能评估指标 [37]。这些指标作为客观度量来评估不同去斑算法的性能，并使研究人员能够比较它们在特定应用中的有效性。

下面讨论几种流行的去斑算法性能指标。信噪比（SNR）通过比较原始图像 $x$ 和去斑图像 $y$ 来衡量图像质量。较高的 SNR 值表示更好的图像质量。

$$SNR(x, y) = \frac{10\sum_{x=1}^{M} \sum_{y=1}^{N}(x)^2}{\sum_{x=1}^{M} \sum_{y=1}^{N} (x - y)^2}$$ (10.3)

其中 $M$ 和 $N$ 是图像的尺寸。

结构相似性指数度量（SSIM）是另一种用于评估原始图像和去斑图像之间视觉相似性的度量。亮度、对比度和结构是人类视觉感知的三个基本要素，SSIM 指数考虑了这些要素。SSIM 的数学表达式在公式 (10.4) 中给出。

$$SSIM (x, y) = \frac{(2\mu_x\mu_y + C_1)(2\sigma_{xy} + C_2)}{(\mu_x^2 + \mu_y^2 + C_1)(\sigma_x^2 + \sigma_y^2 + C_2)}$$ (10.4)

其中 $\mu_x$ 和 $\mu_y$ 是 $x$ 和 $y$ 的均值，$\sigma_x$ 和 $\sigma_y$ 是 $x$ 和 $y$ 的标准差，$\sigma_{xy}$ 是 $x$ 和 $y$ 之间的协方差，$c_1$ 和 $c_2$ 是常数，用于在分母较弱时稳定除法。

边缘保留指数（EPI）衡量的是去斑算法在多大程度上保留了图像中的边缘。

$$EPI = \frac{\sum_{x=1}^{N} w_x \cdot \left(1 - \frac{|\nabla I_x|}{|\nabla I|}\right)}{\sum_{x=1}^{N} w_x}$$

其中，$N$ 是图像中像素的总数，$I_x$ 是第 $x$ 个像素的强度值，$\nabla I_x$ 是第 $x$ 个像素的梯度幅值，$|\nabla I|$ 是图像的平均梯度幅值，$w_x$ 是一个权重函数，它给靠近边缘的像素赋予更大的权重。对比度噪声比（CNR）衡量的是图像质量，它反映了去斑算法在降低噪声的同时，保留图像不同区域之间对比度的能力。

$$CNR = \frac{|m_1 - m_2|}{\sqrt[3]{\sigma_1^2 + \sigma_2^2}}$$

其中，$m_1$ 和 $m_2$ 是图像中两个不同感兴趣区域（ROI）的平均像素值，$\sigma_1$ 和 $\sigma_2$ 是这些 ROI 内像素值的相应标准差。

等效视数（ENL）衡量的是去斑算法在保留空间分辨率的同时，降低图像噪声的程度。

$$ENL = \frac{\mu^2}{\sigma^2}$$

其中，$\mu$ 是图像的平均值，$\sigma$ 是图像的标准差。

现在，为了计算滤波后图像的参数化度量，我们使用 Python 定义了如下函数：

```python
def psnr(original, reconstructed):
    mse = np.mean((original - reconstructed) ** 2)
    max_pixel = np.max(original)
    return 20 * np.log10(max_pixel / np.sqrt(mse))
```

```python
from scipy.ndimage import sobel
def epi(original, reconstructed):
    gradient_magnitude = np.abs(sobel(original))
    average_gradient_magnitude = np.mean(gradient_magnitude)
    weights = gradient_magnitude / average_gradient_magnitude
    epi_value = np.sum(weights * (1 - np.abs(sobel(reconstructed)) / average_gradient_magnitude)) / np.sum(weights)
    return epi_value
```

```python
def cnr(original, reconstructed):
    mean_original = np.mean(original)
    std_original = np.std(original)
    mean_reconstructed = np.mean(reconstructed)
    std_reconstructed = np.std(reconstructed)
    return abs(mean_original - mean_reconstructed) / np.sqrt((std_original ** 2 + std_reconstructed ** 2) / 2)

def enl(image):
    mean = np.mean(image)
    variance = np.var(image)
    return (mean ** 2) / variance

# 加载样本图像
original_image = img1

# 加载重建图像并调整大小以匹配原始图像的形状
reconstructed_image = filtered_image1
reconstructed_image = cv2.resize(reconstructed_image, (original_image.shape[1], original_image.shape[0]))

# 调用 PSNR 函数
psnr_value = psnr(original_image, reconstructed_image)
print("PSNR value:", psnr_value)

# 调用 EPI 函数
epi_value = epi(original_image, reconstructed_image)
print("EPI value:", epi_value)

# 调用 CNR 函数
cnr_value = cnr(original_image, reconstructed_image)
print("CNR value:", cnr_value)

# 调用 ENL 函数
enl_value = enl(original_image)
print("ENL value:", enl_value)

mse = np.mean((original_image - reconstructed_image) ** 2)
print("MSE value:", mse)
```

请注意，使用上述不同滤波器获得的结果将在下一节的实验结果中提供。

#### 10.3.2 数据驱动的去斑方法

数据驱动的方法因其优于传统去斑方法的性能而日益流行。在数据驱动的方法中，深度学习（DL）模型被用于去斑，这些模型依赖大量数据来学习从图像中去除散斑噪声的模型。这些深度学习模型通常需要大量的训练数据来学习输入图像和输出去斑图像之间的复杂关系。一旦深度学习模型训练完成，就可以用于对新图像进行去斑。这些方法在去除噪声方面可能非常有效，特别是当噪声复杂且难以使用传统滤波技术建模时。这些数据驱动的方法之所以优于传统方法，是因为它们能够从数据中学习，包括学习数据中的模式和关系、对特定问题和数据集的灵活性、鲁棒性、可扩展性和自动化[2]。

接下来简要描述数据驱动方法设计周期中涉及的步骤。第一步是收集和准备训练数据。这可能涉及收集一个多样化且具有代表性的数据集、清理和预处理数据，以及将其划分为训练集、测试集和验证集。在模型架构设计阶段，我们必须定义深度学习模型的架构。这包括选择神经网络的类型并设计其结构。模型架构定义后，使用训练数据集对模型进行训练。在训练过程中，模型通过根据输入数据和期望输出调整其内部参数（如权重和偏差）来学习进行预测。这通常涉及使用反向传播和梯度下降等算法的迭代优化过程。

训练后，评估模型在未见数据上的性能和泛化能力至关重要。为此使用与训练集分开的验证数据集。模型在验证集上的性能有助于评估其泛化到新的、未见数据的能力，并识别潜在问题，如过拟合。模型经过训练和验证后，使用单独的测试数据集进行测试。这种最终评估提供了模型在未见数据上性能的无偏评估，并有助于估计其在现实世界中的性能。根据模型评估的结果，您可能需要进一步微调和优化模型。这可能涉及调整超参数、修改模型架构或应用正则化技术以提高性能并减少过拟合。然后，可以将其部署用于现实世界的应用。这涉及将模型集成到生产环境或应用程序中，在那里它可以对新的、未见的数据进行预测。

近年来，最有前景的医学图像去斑方法之一是深度学习，它利用人工神经网络从大型数据集中学习并对新数据进行预测。深度学习中的监督学习涉及在包含噪声图像和干净图像的数据集上训练神经网络，以学习它们之间的关系并对新图像进行去噪。卷积神经网络（CNNs）[30]和自编码器网络[37]是用于去斑的监督深度学习算法的例子。相比之下，深度学习中的无监督学习仅在噪声图像数据集上训练神经网络，以提取特征和模式，而不参考干净图像。生成对抗网络（GANs）[41]是用于去斑的无监督深度学习算法的例子。深度学习提供了几个优势，包括学习医学图像中的复杂模式和特征、在大型数据集上训练以提高鲁棒性和泛化性，以及实时处理图像以用于需要快速决策的应用。

尽管深度学习在医学图像去斑方面具有潜在优势，但仍有一些挑战需要解决。主要挑战之一是用于训练深度学习算法的标注数据集的可用性。标注数据集对于训练深度学习算法至关重要，因为它们为算法学习提供了真实信息。然而，由于隐私问题和获取大量标注数据的困难，标注的医学图像数据集通常有限。另一个挑战是深度学习算法的可解释性。深度学习算法可以学习医学图像中的复杂模式和特征，但可能难以理解算法是如何得出其预测的。这对于需要解释和理解算法决策的医疗应用来说可能是一个重大问题。

此类基于深度学习的模型的 Python 代码如下：

##### 10.3.2.1 卷积自编码器

这里我们使用来自 Kaggle 的 Dataset_BUSI_with_GT 来训练我们的卷积自编码器架构。

```python
import re
import numpy as np
import pandas as pd
import random
import math
import cv2
import seaborn as sns
from glob import glob
import os
import itertools
import tensorflow as tf
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.layers import Dense, Conv2D, MaxPooling2D, MaxPool2D
from tensorflow.keras.layers import UpSampling2D, Flatten, Input, LeakyReLU, BatchNormalization, Dropout
from tensorflow.nn import atrous_conv2d
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import EarlyStopping, ModelCheckpoint, ReduceLROnPlateau, CSVLogger
import matplotlib.pyplot as plt
from skimage.util import random_noise
from skimage.metrics import peak_signal_noise_ratio as psnr, mean_squared_error as mse
```

为了构建模型的架构，我们导入了一系列提供基本功能的 Python 包和库。这些包包括流行的深度学习框架（如 TensorFlow），以及用于图像处理和评估的相关库。

```python
img_path = 'C:/Users/Rishab Sarkar/Downloads/archive (1)/Dataset_BUSI_with_GT/*/*.png'
images = glob(img_path)
images.sort()
```

在这里，我们定义了包含超声数据集的目录路径。然后，使用 glob 包中的 glob 函数，利用 * 通配符匹配文件路径中的任何字符，提取目录及其子目录中所有 PNG 图像的文件路径。提取的文件路径随后使用结果列表的 sort 方法进行排序。

# 使用Python进行图像处理

```python
# 创建图像和掩码的字典
image = []
mask = []
count = 1
i = 0
num = len(images)
images_per_class = {}
while i < num - 1:
    print(str(count) + "/" + str(num), end="\r")
    img = images[i]

    label = img.split('/')[-2]
    # 从图像名称中获取标签
    image_name = img.split('/')[-1].split(')')[0]
    # 获取图像名称
    if label not in images_per_class.keys():
        images_per_class[label] = {'image': [], 'mask': []}

    # 为每个标签创建嵌套字典
    if img.split('/')[-1][-5] == ')':  # 获取图像
        image = cv2.resize(cv2.imread(img, cv2.IMREAD_GRAYSCALE), (128, 128))
        # 读取图像
        images_per_class[label]['image'].append(image)
        mylist = images[i:]
        r = re.compile(r".*" + re.escape(image_name) + r"\)_mask*.")
        # 查找掩码
        masklist = list(filter(r.match, mylist))
        if len(masklist) == 1:
            mask = cv2.resize(cv2.imread(masklist[0]), (128, 128))
            images_per_class[label]['mask'].append(mask)
        else:  # 有两个掩码
            mask_1 = cv2.imread(masklist[0])
            mask_2 = cv2.imread(masklist[1])
            mask = cv2.resize(cv2.bitwise_or(mask_1, mask_2), (128, 128))
            images_per_class[label]['mask'].append(mask)
    i += 1

    count += 1
```

在本节中，代码首先初始化一个空字典，用于存储图像和掩码。然后，它使用循环从指定的文件路径读取一组图像。对于每张图像，代码将其调整为128 × 128像素的大小，并存储在字典中。每张图像的标签从其文件路径中提取，并用作字典中的键。接下来，它在剩余的图像列表中搜索每张图像对应的掩码。如果只找到一个掩码，则将其调整为128 × 128像素的大小并存储在字典中。如果有两个掩码，则使用按位或操作将它们合并为一个掩码。这个合并后的掩码随后被调整为128 × 128像素的大小并存储在字典中。最后，代码返回包含调整大小后的图像和掩码的字典，以便进行进一步的处理和分析。

```python
# 每个类别的图像数量
labels = []
for key, value in images_per_class.items():
    for k, v in value.items():
        labels.extend([k] * len(v))
        print("{0} : {1} : {2} ".format(key, k, len(v)))

# 用于去斑的数据集仅包含图像
data = images_per_class['archive (1)']['image']

# 对数据集中的像素值进行归一化
data = [img / 255 for img in data]
random.shuffle(data)

# 绘制一组图像
def plot_images(data):
    fig, ax = plt.subplots(1, 5)
    fig.set_size_inches(40, 20)
    for i in range(5, 10):
        ax[i - 5].imshow(data[i], cmap='gray')
    plt.show()

def add_speckle_noise(image, gamma, sigma):
    # 确保输入图像是numpy数组
    image = np.array(image, dtype=float)
    # 生成零均值高斯噪声
    noise = np.random.normal(0, sigma, size=image.shape)
    # 根据给定的数学模型应用散斑噪声
    noisy_image = image + (image ** gamma) * noise
    # 确保像素值在有效范围[0, 255]内
    noisy_image = np.clip(noisy_image, 0, 255)
    return noisy_image.astype(np.uint8)
```

```python
speckled_data = []
for img in data:
    speckled = add_speckle_noise(img, gamma=0.5, sigma=30)
    # 引入散斑噪声
    speckled_data.append(speckled)

speckled_data = np.array(speckled_data)
```

然后，代码开始打印数据集中每个类别的图像数量，提供数据集分布的概览。接下来，它创建一个仅包含图像的去噪数据集，并将像素值归一化到0和1之间，确保数据表示的一致性，以便进一步处理。之后，数据集被打乱以引入随机性，并从打乱后的数据集中绘制一组图像用于可视化。随后，代码对数据集中的每张图像应用散斑噪声，模拟噪声环境。生成的噪声图像存储在一个名为“噪声数据集”的新数组中，该数组包含与原始数据集相同的图像，但添加了噪声。最后，“噪声数据集”数组被转换为Numpy数组，为后续对噪声图像的操作和分析提供了便捷的格式。

```python
# 划分训练集和测试集
x_train = speckled_data[:600]
x_train_clean = data[:600]
x_test = speckled_data[600:]
x_test_clean = data[600:]
```

代码继续将数据集划分为训练集和测试集。散斑图像存储在一个名为“speckled_dataset”的变量中，对应的干净图像存储在一个名为“dataset”的变量中。对于训练集，从散斑数据集和干净数据集中各选取前600张图像。散斑图像存储在变量“x_train”中，对应的干净图像存储在变量“x_train_clean”中。两个数据集中剩余的图像被指定为测试集。散斑图像存储在变量“x_test”中，对应的干净图像存储在变量“x_test_clean”中。这种划分允许使用不同的图像集进行训练和测试，便于评估模型在未见数据上的性能。

```python
# 构建模型架构
def speckle_autoencoder():
    i = Input(shape=(128, 128, 1))
    # 编码器
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(i)
    x = MaxPooling2D((2, 2), padding='same')(x)
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(x)
    x = MaxPooling2D((2, 2), padding='same')(x)
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(x)
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(x)

    # 解码器
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(x)
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(x)
    x = UpSampling2D((2, 2))(x)
    x = Conv2D(128, (3, 3), activation='relu', padding='same')(x)
    x = UpSampling2D((2, 2))(x)
    x = Conv2D(1, (3, 3), activation='sigmoid', padding='same')(x)

    # 模型
    autoencoder = Model(inputs=i, outputs=x)
    autoencoder.compile(optimizer='Adam', loss='mse')
    autoencoder.summary()

    return autoencoder

autoencoder = speckle_autoencoder()
```

该代码使用Keras库实现了一个名为`speckle_autoencoder`的函数。这个自编码器专门设计用于接收大小为128 × 128像素的灰度图像作为输入，并生成输入图像的去斑版本作为输出。自编码器的架构由两个主要部分组成：编码器和解码器。编码器利用三个卷积层，每个层有128个滤波器，后跟最大池化层，以及两个额外的卷积层。这一系列层负责从输入图像中提取相关特征。另一方面，网络的解码器部分与编码器对称。它包括另外两个卷积层，每个层有128个滤波器，后跟上采样层，以及一个最终的卷积层，该层生成输出，即去噪后的图像。`speckle_autoencoder`函数返回构建好的自编码器模型，并使用Adam优化器和均方误差（MSE）损失进行编译，这通常用于图像重建任务。最后，该函数将自编码器模型赋值给变量`autoencoder`。这个实现提供了一个即用型的自编码器模型，可以在散斑图像上进行训练，以学习重建输入图像的干净、去斑版本。

```python
epoch_num = 300
batch_num = 64

learning_rate = ReduceLROnPlateau(monitor='val_loss',
                                patience=8,
                                verbose=1,
                                factor=0.8,
                                min_lr=1e-10)
r = autoencoder.fit(x_train, x_train,
                    epochs=epoch_num,
                    batch_size=batch_num,
                    shuffle=True,
                    validation_data=(x_test, x_test),
                    callbacks=[learning_rate], verbose=0)
# 模型评估
print("Train score:", autoencoder.evaluate(x_train, x_train))
print("Test score:", autoencoder.evaluate(x_test, x_test))
```

自编码器模型的训练使用之前划分的训练集和测试集进行。代码指定了训练过程的周期数和批处理大小。此外，它应用了ReduceLROnPlateau回调，该回调在满足特定条件时降低学习率，有助于提高模型性能。然后，模型使用指定的周期数和批处理大小进行训练。在训练过程中，模型学习从散斑输入图像重建去斑图像。训练完成后，模型在训练集和测试集上进行评估，以评估其性能。评估分数（可以包括准确率或损失等指标）随后被显示出来。这个过程允许对自编码器模型进行训练和评估，从而评估其有效去斑图像的能力。

```python
epoch_num = 300
batch_num = 64

learning_rate = ReduceLROnPlateau(monitor='val_loss',
                                patience=8,
                                verbose=1,
                                factor=0.8,
                                min_lr=1e-10)
r = autoencoder.fit(x_train, x_train,
                    epochs=epoch_num,
                    batch_size=batch_num,
                    shuffle=True,
                    validation_data=(x_test, x_test),
                    callbacks=[learning_rate], verbose=0)
# 模型评估
print("Train score:", autoencoder.evaluate(x_train, x_train))
print("Test score:", autoencoder.evaluate(x_test, x_test))
```

这里，代码定义了一个名为`plotLearningCurve`的函数，它接受三个参数：`history`、`epoch num`和`batch num`。`history`参数代表模型训练过程中`fit()`方法返回的对象。它包含了训练过程的信息，例如每个epoch的损失和验证损失。`epoch_num`参数表示总的epoch数量，而`batch_num`代表训练时使用的批大小。在函数内部，使用Matplotlib创建一个图表，显示每个epoch的训练损失和验证损失。x轴对应epoch编号，y轴代表损失。图表的标题包含了`epoch_num`和`batch_num`的值以提供上下文。最后，使用`plt.show()`显示图表，从而可视化学习曲线，展示损失在训练过程中如何变化。此函数有助于分析模型的训练性能，并识别潜在问题，如过拟合或欠拟合。

```
# Load the images and preprocess them
image1 = "C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/1.png"
image2 = "C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/2.png"
image3 = "C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/3.png"
image4 = "C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/4.png"
```

由于图像像素值范围在[0,255]，因此在对图像进行预测之前，我们必须将图像归一化到[0,1]的范围，完成此步骤后：

```
img1 = img1/255
img2 = img2/255
img3 = img3/255
img4 = img4/255
```

```
# Preprocess the images and reshape to match the input shape of the model
img1 = cv2.resize(img1, (128, 128))
img1 = img1.reshape(1, 128, 128, 1)

img2 = cv2.resize(img2, (128, 128))
img2 = img2.reshape(1, 128, 128, 1)

img3 = cv2.resize(img3, (128, 128))
img3 = img3.reshape(1, 128, 128, 1)

img4 = cv2.resize(img4, (128, 128))
img4 = img4.reshape(1, 128, 128, 1)
```

```
# Use the preprocessed images for prediction
pred1 = autoencoder.predict(img1)
pred2 = autoencoder.predict(img2)
pred3 = autoencoder.predict(img3)
pred4 = autoencoder.predict(img4)
```

此部分代码涉及指定需要加载和预处理的四张图像（image1, image2, image3, image4）的文件路径。每张图像使用`cv2.imread()`函数加载，并带有灰度标志（0）以将其加载为灰度图像。生成的图像存储在变量（img1, img2, img3, img4）中。为确保与模型输入形状兼容，使用`cv2.resize()`函数将图像预处理为128×128像素的大小。此外，使用`reshape()`函数修改每张图像的形状，使其维度为(1, 128, 128, 1)。这个额外的维度表示一个包含单张图像的批次。随后，通过分别对每张图像调用`autoencoder.predict()`函数，使用预处理后的图像进行预测。生成的预测结果存储在变量（pred1, pred2, pred3, pred4）中。此过程涉及加载、调整大小、重塑以及对指定图像进行预测，最终使用训练好的自编码器模型生成相应的预测结果。

由于预测图像的范围在[0,1]，我们必须将其恢复到原始范围，即[0,255]，完成此步骤后：

```
# Reshape the predictions back to 2D images
pred1 = pred1*255
pred1 = pred1.astype(np.uint8)
pred2 = pred2*255
pred2 = pred2.astype(np.uint8)
pred3 = pred3*255
pred3 = pred3.astype(np.uint8)
pred4 = pred4*255
pred4 = pred4.astype(np.uint8)

# Plot the predictions
fig, axes = plt.subplots(2, 2, figsize=(10, 10))

axes[0, 0].imshow(pred1, cmap='gray')
axes[0, 0].set_title('Prediction 1')

axes[0, 1].imshow(pred2, cmap='gray')
axes[0, 1].set_title('Prediction 2')

axes[1, 0].imshow(pred3, cmap='gray')
axes[1, 0].set_title('Prediction 3')

axes[1, 1].imshow(pred4, cmap='gray')
axes[1, 1].set_title('Prediction 4')

plt.tight_layout()
plt.show()
```

使用`reshape`函数将预测结果pred1、pred2、pred3和pred4重塑为128×128的二维形状后，使用`plt.subplots(2, 2, figsize = (10, 10))`函数创建一个图形和一个2×2网格的子图。这种排列方式生成一个包含四个子图的图形，子图以2×2网格排列。`figsize`参数决定了图形的尺寸。对于每个子图，使用`imshow`函数显示相应的重塑预测数组。通过设置`cmap='gray'`参数，将颜色映射设置为灰度，确保图像以灰度显示。`set_title`函数用于为每个子图设置标题。最后，`plt.tight_layout()`确保子图间距合适，并调用`plt.show()`显示包含预测结果的图表。此过程以网格格式可视化重塑后的预测结果。

现在我们可以借助传统方法部分给出的Python代码来计算其参数化度量。

##### 10.3.2.2 Noise2void

此处算法从单张有斑点的图像中学习去斑点。该算法的Python代码如下：

```
import tensorflow as tf
import n2v
from n2v.models import N2VConfig, N2V
import numpy as np
from csbdeep.utils import plot_history
from n2v.utils.n2v_utils import manipulate_val_data
from n2v.internals.N2V_DataGenerator import N2V_DataGenerator
from matplotlib import pyplot as plt
import os
import cv2

# load data and extract patches for training and validation.
datagenerator = N2V_DataGenerator()
```

这里我们导入了使用noise2void模型所需的所有必要库。之后，我们创建了一个`datagenerator`变量来加载数据。

```
image1="C:/Users/Rishab Sarkar/Downloads/drive-download-20230510T180319Z-001/1.png"
img1= cv2.imread(image1, 0)

#image reshape
img1=cv2.resize(img1, (300,200))

def add_speckle_noise(image, gamma, sigma):
    # Generate random noise that matches the dimension of the image
    sigma_noise = np.random.randn(*image.shape) * sigma
    # Generate multiplicative noise with the same dimension of the image
    multiplicative_noise = np.random.randn(*image.shape) * gamma
    # Apply the generated multiplicative noise in the image
    speckle_image = image + image**multiplicative_noise + sigma_noise
    # Ensure the pixel values within the valid range of 0-255
    speckle_image = np.clip(speckle_image, 0, 255)
    # Convert the image back to unsigned 8-bit integer format
    speckle_image = speckle_image.astype(np.uint8)
    return speckle_image

# Add speckle noise with sigma = 30
noisy_image1 = add_speckle_noise(img1, gamma=0.5, sigma=30)

# Save the images
cv2.imwrite("resized_image1.png", noisy_image1)
```

仅使用了一张图像，即img1，来添加斑点噪声，该图像将用于训练目的。

```
# load the '.png' file from the directory and the function will return a list of images.
imgs = datagenerator.load_imgs_from_directory(directory = "C:/Users/Rishab Sarkar/Desktop/cnn/grayscale_img/", filter='resized_image1.png', dims='YX')

# shape of the image
print('shape of loaded images: ',imgs[0].shape)
```

为了训练目的，我们必须采用无损格式的图像。这里我们采用了一张“.png”格式的图像，并打印了加载图像的形状。

```
patch_size = 64
# Patches are extracted from images and combined into a single numpy array
patch_shapes = (patch_size,patch_size)
patches = datagenerator.generate_patches_from_list(imgs, shape=patch_shapes)

# Utilizing non-overlapping patches allows us to divide them into training and validation sets.
train_val_split = int(patches.shape[0] * 0.8)
X_train = patches[:train_val_split]
X_valid = patches[train_val_split:]
print(X_train.shape)
print(X_train.dtype)
print(X_valid.shape)
```

此部分代码将patch大小定义为64，表示所需方形patch的尺寸。创建了一个名为`patch_shapes`的元组，其维度设置为patch大小×patch大小。使用`datagenerator`对象的`generate_patches_from_list`方法，从图像列表`imgs`中生成patch，并组合成一个单一的Numpy数组。patch的形状将由`patch_shapes`定义。为了将patch划分为训练集和验证集，代码通过将patch总数（`patches.shape[0]`）乘以0.8并转换为整数来计算`train_val_split`索引，表示80%的patch将用于训练。前`train_val_split`个patch被分配给`X_train`变量，用于训练。从索引`train_val_split`开始的剩余patch被分配给`X_valid`变量，用于验证。这确保了patch被适当地划分为训练和验证用途。

# 使用Python进行图像处理

```python
# 每个epoch显示一次训练过程。
train_batch = 32
config = N2VConfig(X_train, unet_kern_size=3,
                   unet_n_first=64, unet_n_depth=3, train_steps_per_epoch=int(X_train.shape[0]/train_batch),
                   train_epochs=300, train_loss='mse',
                   batch_norm=True, train_batch_size=train_batch, n2v_perc_pix=0.198,
                   n2v_patch_shape=(patch_size, patch_size),
                   n2v_manipulator='uniform_withCP', n2v_neighborhood_radius=5,
                   single_net_per_channel=False)

# 参数存储在config对象中。
vars(config)
```

然后我们训练了模型30个epoch，并采用均方误差作为其损失函数。最后，使用`vars(config)`函数检索一个包含config对象属性及其值的字典。这允许以字典形式打印所有配置参数。

```python
# 用于标识模型的名称
name_model = 'n2v'
# 模型将存放的基础目录
base_dir = 'models'
# 我们目前正在创建网络模型。
model = N2V(config, name_model, basedir=base_dir)

# 开始训练
history = model.train(X_train, X_valid)
```

创建了一个基础目录来保存模型，并将模型名称指定为`n2v`。

```python
# 绘制训练损失和验证损失
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('Model Loss')
plt.ylabel('Loss')
plt.xlabel('Epoch')
plt.legend(['Training loss', 'Validation loss'], loc='upper right')
plt.show()
```

之后，我们绘制了每个epoch的训练损失和验证损失。

```python
# 我们导入所有依赖项。
from n2v.models import N2V
import numpy as np
from matplotlib import pyplot as plt
from matplotlib.image import imread, imsave

# 要加载先前训练好的模型，创建一个新的N2V对象，无需提供'config'参数。
name_model = 'n2v'
base_dir = 'models'
model = N2V(config=None, name=name_model, basedir=base_dir)
```

```python
# 我们加载要处理的数据。
img1 = imread("C:/Users/Rishab Sarkar/Desktop/cnn/grayscale_img/resized_image1.png")
img2 = imread("C:/Users/Rishab Sarkar/Desktop/cnn/grayscale_img/resized_image2.png")
img3 = imread("C:/Users/Rishab Sarkar/Desktop/cnn/grayscale_img/resized_image3.png")
img4 = imread("C:/Users/Rishab Sarkar/Desktop/cnn/grayscale_img/resized_image4.png")

n2v_pred1 = model.predict(img1, axes='YX')
n2v_pred2 = model.predict(img2, axes='YX')
n2v_pred3 = model.predict(img3, axes='YX')
n2v_pred4 = model.predict(img4, axes='YX')
```

现在，这段代码尝试从文件‘weights_best.h5’加载网络权重，假设权重文件存在于指定目录中。使用Matplotlib的`imread`函数加载了四张灰度图像：img1、img2、img3和img4。图像的文件路径作为参数提供给`imread`。为了生成每个输入图像的预测结果，调用了N2V模型的`predict`方法。通过将`axes`参数设置为‘YX’，预测结果沿y轴和x轴（二维预测）生成。生成的预测结果分别存储在变量`n2v_pred1`、`n2v_pred2`、`n2v_pred3`和`n2v_pred4`中。这些变量将包含N2V模型对相应输入图像的预测输出。

### 10.4 实验结果

在本节中，我们从定性和定量两个方面评估结果。一种流行的定性评估方法是目视检查不同方法获得的结果。为了评估不同技术的有效性，图10.2和图10.3展示了在两种不同噪声水平（由标准差σ = 30和σ = 40表示）下，不同去斑方法获得的结果。此外，表10.1和表10.2分别提供了在σ = 30和σ = 40下的定量评估结果。为此，我们展示了使用PSNR、EPI、CNR、ENL和MSE等质量度量获得的结果。

经过全面的定性和定量评估，可以确信地说，深度学习模型始终优于传统的去斑方法，提供了更优的结果。此外，深度学习模型表现出增强的泛化能力，使其能够在包括不同噪声水平和不同纹理在内的各种图像上表现良好。

### 10.5 结论

散斑噪声是指由于成像系统（如医学超声、OCT和SAR图像）的相干性而产生的颗粒状噪声模式。去斑方法处理了散斑噪声的不利影响，从而获得更优的图像质量、提高的信息提取精度、简化的定量分析以及图像内容的保留。文献中提出了不同的去斑方法，包括传统方法和数据驱动技术。需要进一步研究以提高这些技术的性能、鲁棒性和效率，这仍然是一个重要的研究课题。近年来，深度学习方法在散斑噪声抑制方面日益流行。在本章中，我们概述了过去开发的重要图像去斑方法。同时，我们讨论了为图像去斑设计深度学习方法的过程。此外，本章包含了在Python脚本上实现的去斑滤波器的示例。值得一提的是，我们包含了一些示例实验，其结果评估过程仅使用定性和定量方法进行描述，仅用于说明目的。

## 致谢

作者谨向为本书章节的开发做出重大贡献的在线资源的作者和创建者表示诚挚的感谢。同时，作者也感谢提供了宝贵见解和信息的学术文章、研究论文和网站。

## 参考文献

[1] Ahmed N, Natarajan T and Rao K R 1974 Discrete cosine transform *IEEE Trans. Comput.* **100** 90–3

[2] Ando K, Nagaoka R and Hasegawa H 2020 Speckle reduction of medical ultrasound images using deep learning with fully convolutional network *Jpn. J. Appl. Phys.* **59.SK** SKKE06

[3] Anoop B N *et al* 2019 Despeckling algorithms for optical coherence tomography images: a review *Advanced Classification Techniques for Healthcare Analysis* (Hershey, PA: IGI Global) 286–310

[4] Al-Asad J F, Reza A M and Techavipoo U 2014 An ultrasound image despeckling approach based on principle component analysis *Int. J. Image Process.* (**IJIP**) **8** 156–77

[5] Banerjee S *et al* 2020 A comprehensive survey on frost filter and its proposed variants *2020 5th Int. Conf. on Communication and Electronics Systems (ICCES)* (Piscataway, NJ: IEEE) 109–14

[6] Bioucas-Dias J M and Figueiredo M A T 2010 Multiplicative noise removal using variable splitting and constrained optimization *IEEE Trans. Image Process.* **19** 1720–30

[7] Chen Y *et al* 2003 Aggressive region growing for speckle reduction in ultrasound images *Pattern Recognit. Lett.* **24** 677–91

[8] Choi H and Jeong J 2018 Speckle noise reduction in ultrasound images using SRAD and guided filter *2018 Int. Workshop Adv. Image Technol. (IWAIT)* (Piscataway, NJ: IEEE) 1–4

[9] Coupé P *et al* 2009 Nonlocal means-based speckle filtering for ultrasound images *IEEE Trans. Image Process.* **18** 2221–9

[10] Cui J *et al* 2019 PET image denoising using unsupervised deep learning *Eur. J. Nucl. Med. Mol. Imaging* **46** 2780–9

[11] Dong Z *et al* 2020 Optical coherence tomography image denoising using a generative adversarial network with speckle modulation *J. Biophotonics* **13** e201960135

[12] Farhadiani R, Homayouni S and Safari A 2019 Hybrid SAR speckle reduction using complex wavelet shrinkage and non-local PCA-based filtering *IEEE J. Sel. Top. Appl. Earth Obs. Remote Sens.* **12** p 1489–96

[13] de Fatima Carvalho Ferreira A and Fernandes D 2000 Speckle filter for Weibull-distributed SAR images *IGARSS 2000. IEEE 2000 Int. Geoscience and Remote Sensing Symp.. Taking the Pulse of the Planet: The Role of Remote Sensing in Managing the Environment. Proc.* (Cat. No. 00CH37120) **vol 2** (Piscataway, NJ: IEEE) 642–4

[14] Gai S *et al* 2018 Speckle noise reduction in medical ultrasound image using monogenic wavelet and Laplace mixture distribution *Digital Signal Process.* **72** 192–207

[15] Göreke V 2023 A novel method based on wiener filter for denoising poisson noise from medical x-ray images *Biomed. Signal Process. Control* **79** 104031

[16] Gravel P, Beaudoin G and De Guise J A 2004 A method for modeling noise in medical images *IEEE Trans. Med. Imaging* **23** 1221–32

[17] Karaoğlu O, Şakir Bilge H and Ihsan Uler 2022 Removal of speckle noises from ultrasound images using five different deep learning networks *Eng. Sci. Technol. Int. J.* **29** 101030

[18] Kittisuwan P 2018 Speckle noise reduction of medical imaging via logistic density in redundant wavelet domain *Int. J. Artif. Intell. Tools* **27** 1850006

[19] Koundal D, Gupta S and Singh S 2016 Nakagami-based total variation method for speckle reduction in thyroid ultrasound images *Proc. Inst. Mech. Eng. H: J. Eng. Med.* **230** 97–110

[20] Krull A, Buchholz T-O and Jug F 2019 Noise2void-从单张噪声图像学习去噪 *IEEE/CVF计算机视觉与模式识别会议论文集* (Piscataway, NJ: IEEE) 2129–37

[21] Lee J-S *et al* 1994 合成孔径雷达图像的散斑滤波：综述 *遥感评论* **8** 313–40

[22] Liu S *et al* 2019 深度学习在医学超声分析中的应用：综述 *工程* **52** 261–75

[23] Loupas T, McDicken W N and Allan P L 1989 一种用于医学超声图像散斑抑制的自适应加权中值滤波器 *IEEE电路与系统汇刊* **36** 129–35

[24] Maier A and Fahrig R 2015 计算机断层扫描的GPU去噪 *基于图形处理单元的高性能计算在放射治疗中的应用* **1** 113–28

[25] Maity A *et al* 2015 图像散斑噪声抑制方法比较研究 *2015年计算智能与网络国际会议* (Piscataway, NJ: IEEE) 148–55

[26] Manjón J V and Coupe P 2018 使用深度学习进行MRI去噪 *医学成像中的基于块的技术：第四届国际研讨会，Patch-MI 2018，与MICCAI 2018联合举办，西班牙格拉纳达，2018年9月20日，论文集* **4** (Berlin: Springer) 12–9

[27] Ning C-Y, Liu S-f and Qu M 2009 基于中值滤波方法的医学图像去噪研究 *2009年IEEE信息技术医学教育国际研讨会* **vol 1** (Piscataway, NJ: IEEE) 384–8

[28] Ouahabi A 2013 医学成像中小波去噪综述 *2013年第八届系统、信号处理及其应用国际研讨会 (WoSSPA)* (Piscataway, NJ: IEEE) 19–26

[29] Seabra J C R 2011 医学超声B模式建模、去散斑和组织表征评估动脉粥样硬化疾病 *博士论文* (Instituto Superior Técnico)

[30] Shi F *et al* 2019 DeSpecNet：一种基于CNN的视网膜光学相干断层扫描图像散斑抑制方法 *物理医学与生物学* **64** 175010

[31] Simard M *et al* 1998 散斑噪声对SAR图像小波分解贡献的分析 *IEEE地球科学与遥感汇刊* **36** 1953–62

[32] Singh M, Singh S and Kansal S 2009 超声图像散斑抑制空间滤波器的比较分析 *2009年WRI世界计算机科学与信息工程大会* **vol 6** (Piscataway, NJ: IEEE) 228–32

[33] Slabaugh G *et al* 2006 通过去相关和基于统计区域的主动轮廓进行超声特定分割 *2006年IEEE计算机视觉与模式识别会议 (CVPR'06)* **vol 1** (Piscataway, NJ: IEEE) 45–53

[34] Smitha A and Jidesh P 2021 一种用于从伽马分布散斑噪声中恢复光学相干断层扫描图像的非局部深度图像先验模型 *现代光学杂志* **68** 1002–17

[35] Sudeep P V *et al* 2016 使用无偏非局部均值方法降低医学超声图像中的散斑 *生物医学信号处理与控制* **28** 1–8

[36] Swamy S and Kulkarni P K 2020 图像去噪技术基本概述 *国际工程与技术研究杂志* **7** 850–7

[37] Tajmirriahi M *et al* 2021 一种用于去噪视网膜光学相干断层扫描图像的轻量级模仿卷积自编码器 *IEEE仪器与测量汇刊* **70** 1–8

[38] Tao Z, Tagare H D and Beaty J D 2006 临床心脏超声图像中散斑的四种概率分布模型评估 *IEEE医学成像汇刊* **25** 1483–91

[39] Tay P C, Acton S T and Hossack J A 2006 使用自适应窗口随机方法进行超声去散斑 *2006年图像处理国际会议* (Piscataway, NJ: IEEE) 2549–52

[40] Yu Z, Rahman M A and Jha A K 2022 调查基于深度学习的SPECT去噪方法的有限性能：一项基于观察者研究的表征 *医学成像2022：图像感知、观察者性能与技术评估* (Bellingham, WA: SPIE) vol 12035

[41] Zhou Y *et al* 2021 基于图像风格迁移和条件GAN的OCT图像散斑噪声抑制 *IEEE生物医学与健康信息学杂志* **26** 139–50

[42] Zhu J, Wen J and Zhang Y 2013 一种使用增强型Lee滤波器和中值滤波器进行SAR图像去散斑的新算法 *2013年第六届图像信号处理国际大会 (CISP)* vol 1 (Piscataway, NJ: IEEE) 224–8

# 使用Python进行图像处理
一种实用方法
Irshad Ahmad Ansari 和 Varun Bajaj

## 第11章

## 图像处理和机器学习技术在精准农业植被覆盖分类中的应用

Atiya Khan, C H Patil, Amol D Vibhute 和 Shankar Mali

本章概述了在精准农业中使用图像处理和机器学习方法对植被覆盖进行分类的情况。精准农业通过使用数据驱动策略，旨在提高作物产量并降低投入成本。利用机器学习算法和图像处理方法进行植被覆盖分类，可以为作物的生长和健康状况提供重要信息。对植被覆盖进行分类对于评估作物健康、定位杂草侵扰以及监测整个植被的动态变化至关重要。

我们使用了那格浦尔地区感兴趣区域的多时相Sentinel-2影像。对提取的田块与地面参考数据进行了视觉和数值比较。该方法在生成与参考数据几乎匹配的多边形方面表现出可靠性。NDVI植被指数提供了关于植被覆盖重要性或优势度的数据，并能够对不同作物的物候阶段进行建模。对感兴趣区域进行NDVI计算，突出了研究区域内的植被类型。

本章探讨了利用图像处理和机器学习进行精准农业所涉及的各种数据收集、预处理、特征提取、模型训练和预测阶段。本研究涵盖了关于在精准农业中使用图像处理和机器学习方法进行植被分类的现有文献和研究。它讨论了该领域未来可能的发展方向、益处和挑战。结果表明了这些方法在推进可持续农业和改善农业实践方面的有效性。本章最后探讨了在精准农业中应用图像处理和机器学习算法所面临的挑战和潜在成果。

### 11.1 引言

植被覆盖分类是精准农业的一个重要组成部分。它涉及使用算法和遥感技术来识别和分类农业田地中的各种植被覆盖形式。其目标是精确地绘制和追踪植被数量的时空变化，这可以帮助农民优化作物管理技术、提高产量并降低投入成本。

为了对农业区域的植被覆盖进行分类，通常会获取高分辨率卫星图像或航空摄影。然后，使用多种基于机器学习的算法和方法来处理这些图像，以识别和分类不同类型的植被覆盖，包括作物、杂草和裸露土壤。随后，可以利用生成的植被覆盖图来制定作物管理实践的决策，例如灌溉、施肥和病虫害防治。

精准农业的植被覆盖分类具有多项优势，其中之一是能够为农民提供关于作物健康和生长的快速准确信息。借助这些信息，可以识别出需要改进的田块，例如存在杂草侵扰、水分胁迫或土壤肥力低的田块。农民可以在问题变得严重之前主动处理这些问题，从而改善作物健康和产量。

总的来说，植被覆盖分类是精准农业的一个有用工具。通过利用遥感和机器学习领域的最新进展，农民可以获得关于其作物健康和生长的深刻见解，并做出数据驱动的决策，从而最大限度地提高生产力和盈利能力。

为了满足未来的粮食需求并实现可持续发展目标，农业生产必须在提高产量的同时减少其环境影响。精准农业包含一系列技术特征，如机器学习、卫星数据、无人机应用、导航和通信，重点是帮助农民和健康环境实现可持续性、气候相关目标和盈利性[1]。机器学习使技术能够从经验中学习。我们可以利用统计技术和机器学习技术从大量的作物田地数据中提取最重要的发现。它使得影响园艺的因素（如温度、土壤盐度和湿度）之间的隐藏模式和关联变得明显。当研究天气数据时，支持向量机回归、逻辑回归和人工神经网络是预测农业病虫害最常用和相关的机器学习方法[2]。农业保险和农业产量建模是主要的消费领域，作物类型映射是主要关注点。随着印度对作物保险的关注，利益相关者需要获取有关田块级别作物类型、作物健康和作物胁迫的地理数据的需求有所增加。大区域（地区或邦）也必须能够访问此信息，并且它必须包含有关那里种植的所有作物的详细信息[3]。对于管理

### 11.2 通过人工智能革新农业中的作物分类

在农业中，及时、精确地对作物进行分类至关重要。当使用Sentinel-2数据时，用户可以通过理解光谱-时序数据如何影响作物分类，来选择最佳的光谱波段组合和时间框架以进行作物制图。在本研究[4]中，使用随机森林算法，利用2019年生长季期间收集的多时相Sentinel-2数据，创建了空间分辨率为10米的作物分类图[4]。目前使用的大多数农田制图系统都是基于像素的高精度遥感数据时间序列分析。本研究评估了时间加权动态时间规整（TWDTW）方法在三个独立研究区域中，对不同作物类型进行基于对象和基于像素分类的性能[5]。由于许多因素，如作物遗传、环境因素、管理实践及其相互关系，都会影响作物产量，因此预测产量极具挑战性。研究工作[6]中提供了一个使用循环神经网络和卷积神经网络的深度学习框架，旨在根据环境数据和管理实践来估算作物产量。对卷积神经网络（CNN）用于高光谱图像分类（HSIC）的深入研究[7]表明，它们在利用组合的空间和光谱信息方面是高效的，但由于硬标签和非均匀标签分布，其泛化性能和学习速度较慢。上述问题已通过各种正则化技术得到解决[7]。高光谱成像（HSI）通过测量近红外（NIR）、可见光（VIS）和短波红外（SWIR）[8]波长的反射率，简化了分类过程。高光谱成像在农业等领域即使在低水平上也有广泛应用。在每个区域，使用包括熵、改进的归一化差异水体指数（MNDWI）和归一化差异植被指数（NDVI）在内的度量对波段进行量化和选择。为了绘制所选作物的地图，使用更精细生成的子立方体创建了一个卷积神经网络[9]。在实验[10]中，创建了一个两阶段分类来展示图像分类的性能。为了研究图像分类，该研究特别使用了支持向量机和卷积神经网络进行多类分类。SVM是一种监督学习模型，它检查分类中使用的信息[10]。

由人工智能（AI）驱动的无线传感器和监测系统需求量大，并提供准确的信息提取和分析。本研究的主要目标是识别理想的植物生长模式。本文提倡智能农业和降低农业风险的理念。农业一直在进步，但无线AI传感器将为智能农业设定更高的标准[11]。

在精准农业中应用图像处理和机器学习方法进行植被覆盖分类的目标是准确识别和分类农业区域的各种形式的植被覆盖。这可以通过利用能够生成作物田地高分辨率图像的遥感技术来实现，例如卫星或无人机图像。

植被覆盖分类对农民和农学家大有裨益，可用于确定需要更多病虫害管理、施肥或灌溉的田地。然后，利用这些知识，可以最大化作物产量，降低投入成本，并整体提高可持续性。

通过自动化分析大量数据的过程，使用图像处理和机器学习技术可以提高植被覆盖分类的精度和效率。可以使用大型标记图像数据集来训练机器学习算法，以可靠地分类各种形式的植被覆盖。然后，可以使用这些算法处理额外的图像，以提供有关作物生长和健康的实时数据。

在精准农业中，整合图像处理和机器学习技术进行植被覆盖分类的最终目标是增强作物管理策略、提高农业产量并减少环境影响。

农业正在迅速发展，技术在提高效率和生产力方面发挥着越来越重要的作用。人工智能就是这样一种有潜力彻底改变农业的技术。人工智能算法已经应用于包括作物分类在内的各个领域。通过分析来自传感器、无人机和卫星图像的数据，人工智能可以准确识别和分类田地中的不同作物。这项技术有潜力提高作物分类的准确性和速度，使农民能够做出明智的决策并优化其产量。本节将深入探讨人工智能对农业中作物分类的影响及其可能为农民和整个行业带来的潜在益处。

人工智能技术赋予机器计算智能，使其能够学习、理解并做出适当的反应。这个主题在人类生活的不同领域有着无数的应用。在医疗保健、农业、机器人、电子商务、金融和自动化等领域，智能人工智能程序正在积极研究中。物联网（IoT）是另一项不断发展的技术，它通过互联网将智能传感器和设备相互连接。这些智能传感器可用于制造业、太阳能发电厂、农业区、易发生灾害的地点等多个领域，以收集数据用于高效资源利用[12]。为了提高作物田地的产量和质量以满足日益增长的粮食需求，将在农业行业中利用物联网数据分析应用机器学习。这样的革命性发展正在颠覆传统农业方法，在创造最佳机会的同时也存在许多缺点[2]。用于预测农业生产的深度学习技术通常表现良好，并且比传统机器学习方法更准确。根据模型中使用的变量/参数，所有深度学习算法在预测作物产量方面具有同等能力。然而，基于CNN和LSTM的深度学习方法在预测农业生产力方面最为有效。CNN有能力识别可能影响作物产量预测的重要因素[13]。

### 11.3 数据收集与预处理

#### 11.3.1 研究区域

那格浦尔区位于印度马哈拉施特拉邦，北纬21.146 633度，东经79.088 860度之间。该区面积约为9897平方公里。该镇海拔在274.5至652.70米之间，森林覆盖率为28%。在那格浦尔区，所有可耕地分为三种类型：稻田、旱地作物田和灌溉或园艺田。旱地农业田因其对季风的依赖，进一步分为拉比（季风后期）和卡里夫（季风早期）作物。

该区主要的卡里夫作物包括棉花、高粱、水稻、花生、鹰嘴豆、黑豆、绿豆、芝麻、蓖麻籽、胡卢巴、辣椒、玉米、葫芦科植物、茄子、秋葵和绿色蔬菜。卡里夫作物的播种季节是从六月中旬到七月中旬。这些作物通常在十月至十二月之间收获。拉比季节从十月中旬开始，到二月中旬结束。在该区中部，由于西南季风稀少且不可预测，拉比作物尤为重要。该区域包括拉姆泰克塔西尔的南半部以及那格浦尔和乌姆雷尔塔西尔的东部地区。

#### 11.3.2 数据集收集

高光谱成像传感器[14]可以在光谱的可见光、中红外、近红外和热红外区域收集图像数据，这些区域包含数十到数百个极小的、连续的光谱波段。对于一系列遥感应用，这些技术为更好地区分和估计生物物理特性提供了新的可能性。针对不同的遥感应用，已经开发了许多商业机载高光谱传感器，包括CASI、HYDICE、AVIRIS、HyMap、HySpex和ASIA[15]。全色遥感无法像高光谱遥感那样全面、细致地收集光谱特性及其差异。本工作使用高光谱技术精确分类作物，并推动农业遥感中针对性高光谱应用的发展，例如监测农业发展和改善农业管理[16]。

在单颗卫星上同时实现高分辨率和宽幅，导致在2米分辨率下成像宽度超过60公里。因此，GF-1卫星可以提供更详细的地面物体视觉覆盖。GF-1卫星图像可用于众多领域，包括生态环境监测、地理国情调查以及灾害监测和分析[17]。由于最近的技术改进，无人机现在可以使用多种图像采集方法在多个波段范围内捕获高质量照片，包括RGB、多光谱和高光谱相机传感器。因此，应根据价格和光谱/空间分辨率等多种相机传感器参数进行考虑

# 使用Python进行图像处理

在应用方面，这些传感器在智慧农业和精准农业的众多应用中展现出巨大潜力[18]。过去几年，哥白尼哨兵1号和2号以及美国宇航局的陆地卫星定期收集了在时间、光谱和空间维度上同步的图像。此类图像库的免费开放共享，使得对农业活动的定期和全面监测成为可能。此外，人工智能算法和模型的最新进展[19]也使得对复杂农业生态系统进行更精确建模，以及生成能够促进智慧农业、执行共同农业政策（CAP）和农业保险的知识成为可能。

高维和复杂的高光谱图像特性，为开发新的图像处理和机器学习技术带来了独特的挑战和机遇。

本研究中使用的所有数据集，都可以通过哥白尼卫星数据查看和比较其完整质量的照片。要在浏览器中查看生成的数据，请导航到感兴趣的区域，选择所需的时间范围，然后检查云量。下载高分辨率照片，尝试其他可视化方式，或开发您自己的可视化。请按照以下步骤通过在线平台下载哨兵-2A图像。

1.  打开浏览器，输入 https://scihub.copernicus.eu/ 链接，然后访问哥白尼开放访问中心网站，并选择开放中心[32]。
2.  您需要首先选择‘开放中心’。然后将出现上一页。要使用该网站，需要登录。点击页面右上角的符号开始。需要提前注册。点击‘注册’进行注册。点击‘注册’后出现的下一个注册表单将显示出来。提供您的登录信息（用户名）和密码（密码）后，点击‘登录’（图11.1和11.2）。

**图11.1.** 选择区域并登录。包含经Sentinel Hub/IOP Publishing处理的修改后的哥白尼哨兵数据[2024]。

**图11.2.** 搜索和下载感兴趣区域（ROI）图像的选项选择。包含经Sentinel Hub/IOP Publishing处理的修改后的哥白尼哨兵数据[2024]。

3.  要设置搜索条件，请点击图11.3中箭头所示的符号。然后它将显示如下截图所示的列表。
    -   选择以下选项对搜索结果中的图像进行排序：
    -   按摄入日期、感知窗口和图块ID对列表进行排序。
    -   按升序或降序排列。
    -   感知周期/摄入周期：用户为其搜索选择的日期。
4.  这些是用于选择每个数据卫星平台进行成像的卫星的通用搜索条件。这些卫星具有相同的特性。将字段留空可搜索来自两颗卫星的照片并扩大搜索区域：• S2A；• S2B。
5.  产品类型—产品类型，选择图像处理的级别：
    • S2MSI1C—源数据；未进行大气校正。
6.  如图11.4所示，您可以切换放大镜。在所选多边形内，它将搜索所有满足搜索条件的照片。发现的照片将被列出。选择列表中的第四张图片：点击‘下载产品’。现在将显示窗口。选择下载路径。由于文件大小，这可能需要一些时间。

**图11.3.** 哨兵2图像产品下载选项。包含经Sentinel Hub/IOP Publishing处理的修改后的哥白尼哨兵数据[2024]。

**图11.4.** 显示波段4作为输出。

#### 11.3.3 感兴趣区域（AOI）的定位与选择以及NDVI时间序列数据的提取

为了测试上述方法，我们将从具有多种土地覆盖类别（如水体、城市区域、耕地区域和各种植物类别）的哨兵-2图块创建NDVI图层的时间序列。低NDVI值表示绿色植被稀少（例如刚种植后的田地），而高值则表示茂密的绿色树冠。NDVI是植被生长的度量。我们将首先使用Scihub Copernicus网站选择云量不超过15%的多个场景。为了确保土地覆盖类别的代表性采样，我们将使用QGIS手动创建对应于这些通用土地覆盖类别的多边形，并将其栅格化，以便创建土地覆盖掩膜并提取任何给定区域的逐像素NDVI时间序列。

### 11.4 特征提取与选择

哨兵2是欧洲空间局（ESA）发射的多光谱卫星。它有13个波段，空间分辨率为10-60米。近红外光谱中的波段2、3、4和8的空间分辨率为10米，并且每五天覆盖整个地球。由于其高分辨率、空间分布广和可访问性，哨兵2图像是农业监测、土地覆盖分类和水质评估的宝贵且完全免费的来源。虽然还有其他下载哨兵2照片的方法，但本文探索了哥白尼开放访问中心，并从网站 https://scihub.copernicus.eu/dhus/#/home 预览和下载图像。

深度学习方法相对于传统特征提取技术（后者需要重要的工程技能和领域知识）的关键优势在于，深度学习特征是通过深度架构神经网络使用通用学习方法从数据中自动学习的。相反，具有多个处理层的深度学习模型能够学习比上述无监督特征学习技术（通常是结构不佳的模型）更有效的、具有多个抽象层次的数据特征表示[1]。

卷积神经网络（CNN）是直接从数据中获取信息的深度学习网络架构。CNN通过识别模式，对于图像中的物体识别特别有用。它们在非图像数据（如时间序列、信号和音频数据）的分类中也非常有用。除了减少参数数量外，局部连接和权重共享有助于简化模型，这使得CNN[20]更适合处理大量图像。通过使用不同维度的卷积核，CNN可以是一维、二维或三维的。一维CNN（1D-CNN）将序列数据输入以学习和表示序列关系。基于块的二维CNN（2D-CNN）可以学习和表示图像中的光谱和空间特征。基于立方体的三维CNN（3D-CNN）用于匹配多时相图像中的空间、光谱和时间特征[21]。

研究使用CNN在多时相分类中表示时间特征的可行性。循环神经网络（RNN）或其衍生模型（如LSTM）通常被认为是处理时间序列的合理起点，因为RNN最初是为分析序列数据而开发的。相比之下，尽管一维卷积在理论上对于识别不同尺度的时间模式是有效且计算高效的，但CNN[22]在遥感研究中通常用于空间和光谱领域，却很少用于时间维度[23]。

Python的Rasterio包能够读取、检查、可视化和写入地理栅格数据。该库支持GeoTIFF和其他空间栅格格式，可用于卫星图像、数字高程模型和无人机摄影数据产品。在交互式Python环境（如Jupyter笔记本）中，可以使用Rasterio导入一个或多个地理栅格。该库可以保持地理栅格的“二元性”，这意味着它不仅可以管理网格化组件的矩阵值，还可以管理它们的位置和分辨率特性[24]。Python函数为每个波段组合和可见波段生成真彩色和假彩色地理栅格TIFF格式图像（图11.5）。

```python
import rasterio
from rasterio import plot
import matplotlib.pyplot as plt
def plot_rgb_composite(red_band_path, green_band_path, blue_band_path):
```

# 使用 rasterio 打开波段
red_band = rasterio.open(red_band_path, driver='JP2OpenJPEG')
green_band = rasterio.open(green_band_path, driver='JP2OpenJPEG')
blue_band = rasterio.open(blue_band_path, driver='JP2OpenJPEG')

# 显示多波段表示（RGB 合成）
fig, (ax_red, ax_green, ax_blue) = plt.subplots(1, 3, figsize=(15, 5))
plot.show(red_band, ax=ax_red, cmap='Reds', title='红波段')
plot.show(green_band, ax=ax_green, cmap='Greens', title='绿波段')
plot.show(blue_band, ax=ax_blue, cmap='Blues', title='蓝波段')
fig.suptitle('Sentinel-2 RGB 合成', fontsize=16)
plt.show()

if __name__ == '__main__':
    # 定义 Sentinel-2 图像各波段的路径
    red_band_path = 'c://Dataset_CropClassification//T44QLJ_20220118T051141_B02.jp2'
    green_band_path = 'c://Dataset_CropClassification//T44QLJ_20220118T051141_B03.jp2'
    blue_band_path = 'c://Dataset_CropClassification//T44QLJ_20220118T051141_B04.jp2'
    # 调用函数绘制 RGB 合成图
    plot_rgb_composite(red_band_path, green_band_path, blue_band_path)

经 Saul Montoya (https://hatarilabs.com/ih-en/sentinel2-images-exploitarion-and-processing-with-python-and-rasterio) 许可转载。

真彩色 RGB (4, 3, 2)：真彩色合成通过将可见光波段蓝色 (B02)、红色 (B04) 和绿色 (B03) 分别对应到红、绿、蓝颜色通道，创建出自然着色的图像，准确地描绘了人们自然看到的地球样貌（图 11.6）。

假彩色 RGB (8,4,3)：利用红、绿和近红外波段共同展示了假彩色成像。近红外、红和绿波段常用于制作假彩色合成图。它最常用于评估植物密度和健康状况，因为植物吸收红光，同时反射绿光和近红外光。由于植物反射的近红外光比绿光更多，被植被覆盖的土地呈现深红色。红色越深，表示植物生长越茂密。城市和裸露的土地呈现灰色或棕褐色，而水体则呈现蓝色或黑色（图 11.7）。

**图 11.5.** 使用 Rasterio 和 Matplotlib 表示三个波段（红、绿、蓝）。

**图 11.6.** 图像的真彩色表示。

图像特征提取是使用计算机从图像中提取重要数据的过程。当确定图像像素中包含的特征适合分类时，此阶段会采用特征提取方法 [25]。与多光谱数据较粗的光谱波段（即 30–100–nm 光谱分辨率）相比，高光谱 (HS) 数据通过许多窄波段（即 1–10–nm 光谱分辨率）提供了更丰富的光谱信息。

**图 11.7.** 图像的假彩色表示。

众多窄光谱波段提供了丰富的光谱信息，有助于分类地球的各种地表覆盖和地物特征（例如植物和作物类型、土壤和矿物）。评估作物或植被状况、疾病检测、生物物理因子估算以及水质监测等进一步应用，都受益于高光谱数据的精细光谱信息 [26]。

公式 (11.1) 说明了归一化差异植被指数 (NDVI) 如何以绿色密度来衡量植物健康状况。在遥感领域，这个植被指数被广泛使用。NDVI 的范围是 +1 到 -1。死亡植物的 NDVI 值为 1，而健康植物的 NDVI 值范围在 0.65 到 1 之间 [9]。

S2 图像的处理产生了基于 NDVI 的产品，该植被指数现在是遥感中最常用的植被指数，表明了植被在捕获图像中的重要性和主导地位 [27]。

NIR 区域的每个波段都基于 NDVI 进行量化，并根据阈值限制值 δ2 从分区 #2 中选择前 m2( d2) 个波段。

$$NDVI = \frac{(NIR - RED)}{(NIR + RED)}$$

要从 Sentinel-2 图像计算 NDVI，请遵循以下步骤：

- (i) Numpy 库用于数值计算，Rasterio 库用于读取和操作栅格数据。
- (ii) 指定 TIFF 格式的 Sentinel-2 图像路径。
- (iii) 使用 `rasterio.open()` 函数，将 Sentinel-2 图像作为 Rasterio 数据集 (`src`) 打开。使用 `src.read(3)` 从图像中读取红波段，其中 3 代表波段索引。类似地，使用 `src.read(8)` 读取近红外波段。
- (iv) 通过将红波段值从近红外波段值中减去，并除以它们的和来确定 NDVI。此算法为波段中的每个对应像素计算 NDVI 值，结果创建一个名为 ndvi 的新数组。
- (v) 使用 `rasterio.open()` 以 'w' 模式（写模式）将 NDVI 数组保存为新的 GeoTIFF 图像。输出路径指定为 `path_to_save_ndvi_image.tif`。在 `open()` 函数中，从源图像 (`src`) 提供必要的元数据，如宽度、高度、坐标参考系统 (crs)、变换和数据类型。`count=1` 参数指定输出图像中只有一个波段。最后，`dst.write(ndvi, 1)` 将 NDVI 数组写入输出文件。

```python
import numpy as np
import rasterio
image_path1 = 'c://Dataset_CropClassification//Sentinal_raster_18_Jan2022.tif'
with rasterio.open(image_path1) as src:
    # 从图像中读取红波段和近红外波段
    red_band1 = src.read(3) # 红波段通常在索引 3
    nir_band1 = src.read(4) # 近红外波段通常在索引 8
    ndvi1 = (nir_band1 - red_band1) / (nir_band1 + red_band1)
    # 将 NDVI 数组转换为指定的数据类型
    ndvi1 = np.nan_to_num(ndvi1, nan=-9999, posinf=-9999, neginf=-9999).astype('int32')
    # 将 NDVI 保存为新的 GeoTIFF 文件
    output_path = 'c://Dataset_CropClassification//NDVI.tif'
    with rasterio.open(output_path, 'w', driver='GTiff',
                       width=src.width, height=src.height, count=1, crs=src.crs,
                       transform=src.transform, dtype='int32') as dst:
        dst.write(ndvi1, 1)
```

经 Bhavesh Patidar (https://github.com/bhavesh907/Crop-Classification) 许可转载。

图 11.8 显示了执行代码并显示研究区域 NDVI 指数后的结果。

**图 11.8.** 显示研究区域植被部分的 NDVI 指数。

### 11.5 方法论

### 11.5.1 数据加载与预处理：

源代码通过导入所需的库开始，包括 Pandas、GDAL 和 Numpy。此外，它还导入了用于垃圾回收的 gc 模块和用于排序的 operator 模块。

通过启用 Python 异常并注册所有 GDAL 驱动程序，脚本配置了 GDAL。定义了数据集和感兴趣区域 (ROI) 的路径。使用 GDAL 打开 ROI 栅格数据集，然后将 ROI 数据读取为 NumPy 数组。代码查找 ROI 数组中存在的不同类别，并使用字典推导式计算每个类别的像素数。根据计数，类别按其关联的像素数升序排列 [28]。

- (i) 导入所需的 Python 库，如 csv、Rasterio 和 Numpy 库。
- (ii) 使用 image_path 变量，定义 TIFF 格式的输入 Sentinel-2 图像的位置。
- (iii) 使用 Rasterio 打开 image_path 提供的图像文件，并将生成的 Rasterio 数据集分配给 src 变量。
- (iv) image_data 变量接收来自 src 数据集的图像数据（波段）。
- (v) 使用 numpy.reshape()，将 image_data 从三维数组（行、列和波段）转换为二维数组（行*列，波段）。此过程用于准备将数据导出为 CSV 文件。

(vi) 使用 `output_csv_file` 变量，它定义了输出 CSV 文件的位置和名称。
CSV 文件已保存：c://Dataset_CropClassification//path_to_save_output_csv_file.csv

(vii) 它使用 `open()` 以写入模式打开输出 CSV 文件，然后将文件对象设置为 `csv_file` 变量的值。为了在不同平台间保持统一的换行符，可以使用 `newline=''` 参数。
(viii) 为了将数据写入 CSV 文件，它构建了 `csv.writer` 类型的 writer 对象。
(ix) 它使用 `csv.writer` 对象的 `writerows()` 方法将重塑后的数据（`reshaped_data`）写入 CSV 文件。
(x) 最后，它输出一条确认 CSV 文件成功保存的消息，并附上文件名和路径。

```python
import numpy as np
import rasterio
import csv

def convert_tiff_to_csv(image_path, csv_output_file):
    # 使用 rasterio 打开图像
    with rasterio.open(image_path) as src:
        # 读取图像数据（波段）
        image_data = src.read()
        # 将图像数据重塑为二维数组（行，列）
        # 用于 CSV 转换
        rows, cols, bands = image_data.shape
        reshaped_data = np.reshape(image_data, (rows * cols, bands))
        # 使用重塑后的数据写入 CSV 文件
        with open(csv_output_file, 'w', newline='') as csv_file:
            writer = csv.writer(csv_file)
            for row in reshaped_data:
                writer.writerow(row)
        # 打印一条消息，指示 CSV 文件创建成功
        print(f'Saved the output CSV file: {csv_output_file}')

if __name__ == '__main__':
    # 指定 TIFF 格式的 Sentinel-2 图像路径
    image_path = 'c://Dataset_CropClassification//vegetated_classes_18_Jan.tif'
    # CSV 输出文件的名称和路径
    csv_output_file = 'c://Dataset_CropClassification//path_to_save_CSV_output_file.csv'
    # 调用函数将 TIFF 图像转换为 CSV
    convert_tiff_to_csv(image_path, csv_output_file)
```

#### 11.5.2 使用深度学习模型

代码随后导入必要的库，包括 Numpy、Pandas、来自 sklearn.model_selection 的 train_test_split、LabelEncoder、StandardScaler 和 sklearn.preprocessing，以及来自 Keras 的大量模块。

```python
import numpy as np
import rasterio
import tensorflow as tf

def main(preprocessed_csv_path, model_path, output_tiff_path, image_meta, original_image_shape):
    # 从 CSV 文件读取预处理数据
    preprocessed_data = np.loadtxt(preprocessed_csv_path, delimiter=',')
    # 将预处理数据重塑回原始图像形状（行，列，波段）
    rows, cols, bands = original_image_shape # 替换为原始图像的实际形状
    preprocessed_image = np.reshape(preprocessed_data, (rows, cols, bands))
    # 加载你训练好的深度学习模型
    model = tf.keras.models.load_model(model_path)
    # 对预处理后的图像执行预测
    predicted_image = model.predict(np.expand_dims(preprocessed_image, axis=0))
    # 调整预测图像的形状（如果需要）
    predicted_image = np.squeeze(predicted_image, axis=0)
    # 将预测图像写入 TIFF 文件
    with rasterio.open(output_tiff_path, 'w', **image_meta) as dst:
        dst.write(predicted_image, indexes=1) # 假设是单波段预测图像

if __name__ == '__main__':
    # 指定预处理图像（CSV 格式）的路径
    preprocessed_csv_path = 'c://Dataset_CropClassification//path_to_save_output_csv_file.csv'
    # 指定训练好的深度学习模型的路径
    model_path = 'path_to_trained_model.h5'
    # 指定预测图像（TIFF 格式）的输出路径和文件名
    output_tiff_path = 'output.tif'
    # 将 'image_meta' 和 'original_image_shape' 替换为实际的元数据和图像形状信息
    image_meta = {} # 添加必要的元数据
    original_image_shape = (100, 100, 4) # 替换为原始图像的实际形状
    # 使用指定的参数调用主函数
    main(preprocessed_csv_path, model_path, output_tiff_path, image_meta, original_image_shape)
```

##### 实现模型 2 进行作物分类

```python
import numpy as np
import pandas as pd
from keras.wrappers.scikit_learn import KerasClassifier
from keras.utils import np_utils
from sklearn.preprocessing import LabelEncoder
from sklearn.pipeline import Pipeline
from sklearn.model_selection import train_test_split
from keras.models import Sequential
from keras.layers import Dense
from sklearn.model_selection import cross_val_score
from sklearn.model_selection import KFold
from sklearn.preprocessing import StandardScaler

df1 = pd.read_csv('C:/Dataset_CropClassification/path_to_save_CSV_output_file.csv')
labels = df1.iloc[:, -1]
data1 = df1.drop(df1.columns[50], axis=1)
encoder1 = LabelEncoder()
encoder1.fit(labels)
encoded_Y1 = encoder1.transform(labels)
dummy_y1 = tf.keras.utils.to_categorical(encoded_Y1, num_classes=5)

# 从数据中创建测试集和训练集。
X1_train, X1_test, y1_train, y1_test = train_test_split(data1, dummy_y1, test_size=0.05, random_state=42, shuffle=True)

# 标准化输入特征
sc_X1 = StandardScaler()
X1_train = sc_X1.fit_transform(X1_train)
X1_test = sc_X1.transform(X1_test)

import numpy
import pandas
from keras import regularizers
from keras import initializers
from keras.layers import Dense, Dropout, Activation
from keras.optimizers import SGD

seed = 7
numpy.random.seed(seed)
model11 = Sequential()
model11.add(Dense(200, input_shape=(50,), activation='relu', kernel_regularizer=regularizers.l2(1e-5), kernel_initializer=initializers.glorot_normal(seed=-seed), bias_initializer='zeros'))
model11.add(Dropout(0))
model11.add(Dense(5, activation='softmax'))
model11.summary()
```

模型："sequential_16"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| dense_27 (Dense) | (None, 200) | 10200 |
| dropout_13 (Dropout) | (None, 200) | 0 |
| dense_28 (Dense) | (None, 5) | 1005 |
| 总参数：11,205 | | |
| 可训练参数：11,205 | | |
| 不可训练参数：0 | | |

```python
sgd = keras.optimizers.Adadelta()
model11.compile(loss='categorical_crossentropy', optimizer=sgd, metrics=['acc'])

# 预处理输入数据
#X1_train = pad_sequences(X1_train, maxlen=50)
#X1_test = pad_sequences(X1_test, maxlen=50)
#y1_test = pad_sequences(y1_test, maxlen=50)
#y1_test = pad_sequences(y1_test, maxlen=50)

# 构建初始模型。
model11.fit(X1_train, y1_train, epochs=10, batch_size=100, shuffle=True)
score11 = model11.evaluate(X1_test, y1_test, batch_size=100)
print('\n%s: %.2f%%' % (model11.metrics_names[1], score11[1]*100))
```

```
Epoch 1/10
110/110 [==============================] - 1s 3ms/step - loss: 1.6062 - acc: 1.0000
Epoch 2/10
110/110 [==============================] - 0s 4ms/step - loss: 1.6059 - acc: 1.0000
Epoch 3/10
110/110 [==============================] - 1s 5ms/step - loss: 1.6056 - acc: 1.0000
Epoch 4/10
110/110 [==============================] - 1s 6ms/step - loss: 1.6053 - acc: 1.0000
Epoch 5/10
110/110 [==============================] - 1s 5ms/step - loss: 1.6049 - acc: 1.0000
Epoch 6/10
110/110 [==============================] - 1s 6ms/step - loss: 1.6045 - acc: 1.0000
Epoch 7/10
110/110 [==============================] - 1s 6ms/step - loss: 1.6041 - acc: 1.0000
Epoch 8/10
110/110 [==============================] - 1s 6ms/step - loss: 1.6037 - acc: 1.0000
Epoch 9/10
110/110 [==============================] - 0s 4ms/step - loss: 1.6032 - acc: 1.0000
Epoch 10/10
110/110 [==============================] - 0s 3ms/step - loss: 1.6027 - acc: 1.0000
```

```python
n_classes1 = 5
model21 = Sequential()
model21.add(Conv1D(kernel_size=5, strides=1, filters=32, activation='relu', input_shape=(50, 1)))
model21.add(MaxPooling1D(pool_size=2, strides=2))
model21.add(Conv1D(kernel_size=5, strides=1, filters=64, activation='relu'))
```

# 使用Python进行图像处理

```python
model21.add(MaxPooling1D(pool_size=2, strides=2))
model21.add(Flatten())
model21.add(Dense(1000, activation='relu'))
model21.add(Dense(n_classes1, activation='softmax'))
model21.summary()
model21.compile(loss='categorical_crossentropy', optimizer=tf.keras.optimizers.Adam(lr=0.001), metrics=['accuracy'])
```

```
Model: "sequential_19"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
conv1d_2 (Conv1D)           (None, 46, 32)            192       
_________________________________________________________________
max_pooling1d_2 (MaxPooling (None, 23, 32)            0         
_________________________________________________________________
conv1d_3 (Conv1D)           (None, 19, 64)            10304     
_________________________________________________________________
max_pooling1d_3 (MaxPooling (None, 9, 64)             0         
_________________________________________________________________
flatten_1 (Flatten)         (None, 576)               0         
_________________________________________________________________
dense_32 (Dense)            (None, 1000)              577000    
_________________________________________________________________
dense_33 (Dense)            (None, 5)                 5005      
=================================================================
Total params: 592,501
Trainable params: 592,501
Non-trainable params: 0
_________________________________________________________________
```

```python
X1_train_reshaped = X1_train.reshape(X1_train.shape[0], X1_train.shape[1], 1)
X1_test_reshaped = X1_test.reshape(X1_test.shape[0], X1_test.shape[1], 1)
model21.fit(X1_train_reshaped, y1_train, epochs=10, batch_size=100)
scores21 = model21.evaluate(X1_test_reshaped, y1_test)
print('\n%s: %.2f%%' % (model21.metrics_names[1], scores21[1]*100))
```

```
Epoch 1/10
110/110 [==============================] - 9s 10ms/step - loss: 1.5243 - accuracy: 1.0000
Epoch 2/10
110/110 [==============================] - 1s 9ms/step - loss: 1.3598 - accuracy: 1.0000
Epoch 3/10
110/110 [==============================] - 1s 9ms/step - loss: 1.2083 - accuracy: 1.0000
Epoch 4/10
110/110 [==============================] - 1s 8ms/step - loss: 1.0703 - accuracy: 1.0000
Epoch 5/10
110/110 [==============================] - 1s 8ms/step - loss: 0.9459 - accuracy: 1.0000
Epoch 6/10
110/110 [==============================] - 1s 9ms/step - loss: 0.8349 - accuracy: 1.0000
Epoch 7/10
110/110 [==============================] - 1s 8ms/step - loss: 0.7367 - accuracy: 1.0000
Epoch 8/10
110/110 [==============================] - 1s 9ms/step - loss: 0.6504 - accuracy: 1.0000
Epoch 9/10
110/110 [==============================] - 1s 9ms/step - loss: 0.5750 - accuracy: 1.0000
Epoch 10/10
110/110 [==============================] - 1s 9ms/step - loss: 0.5093 - accuracy: 1.0000
19/19 [==============================] - 0s 5ms/step - loss: 0.4790 - accuracy: 1.0000

accuracy: 98.00%
```

**上述代码执行以下任务：**

- (i) 导入必要的库：Pandas、来自sklearn.preprocessing的LabelEncoder和StandardScaler、来自sklearn.model_selection的train_test_split，以及来自Keras和TensorFlow的各种组件。
- (ii) 使用pd.read_csv()从CSV文件加载数据集，并将其赋值给DataFrame df。
- (iii) 将DataFrame中的类别标签（labels）与输入特征（data）分离。
- (iv) 使用LabelEncoder()对类别标签进行编码，将分类标签转换为数值。
- (v) 使用keras.utils.to_categorical()对编码后的标签进行独热编码，将其转换为二进制矩阵表示。
- (vi) 使用train_test_split()将数据划分为训练集和测试集。
- (vii) 然后使用StandardScaler()对输入特征进行标准化，确保它们具有零均值和单位方差。
- (viii) 使用Keras的Sequential()构建并编译第一个模型（model1）。该模型架构包含一个具有200个单元、ReLU激活函数和L2正则化的密集层。它使用Adadelta优化器和分类交叉熵损失进行训练。
- (ix) 然后通过应用pad_sequences()对输入数据进行预处理，确保所有输入序列具有固定的长度50。
- (x) 使用训练数据（X_train和y_train）训练model1，训练10个周期，批大小为100。
- (xi) 在测试数据（X_test和y_test）上评估训练好的model1，并计算准确率分数。
- (xii) 然后使用Keras的Sequential()构建并编译第二个模型（model2）。该模型架构由一系列卷积层和池化层以及随后的密集层组成。它使用Adam优化器和分类交叉熵损失。
- (xiii) 重塑输入数据（X_train和X_test）以适应model2的预期输入形状。
- (xiv) 使用重塑后的训练数据（X_train_reshaped和y_train）训练model2，训练10个周期，批大小为100。
- (xv) 在重塑后的测试数据（X_test_reshaped和y_test）上评估训练好的model2，并计算准确率分数。
- (xvi) 总体而言，这段代码在给定的数据集上构建并训练了两个不同的模型（model1和model2），并使用准确率指标评估了它们的性能。第一个模型是全连接神经网络，而第二个模型是卷积神经网络。
- (xvii) 第二个模型是通过使用Sequential()创建的。基础层是Conv1D，一个一维卷积层，卷积核大小为5，步长为1，有32个滤波器。它使用ReLU激活函数，并接收形状为(50, 1)的输入（图11.9）。

### 11.6 利用先进的机器学习技术优化农业

随着对农产品需求的不断增长，使用尖端机器学习技术进行农业的重要性日益凸显。得益于机器学习算法在优化农业实践方面的成功，农民现在可以做出数据驱动的决策，以更少的资源增加作物产量。

![](img/46264a05a534b6eda30404030d74db15_293_0.png)

**图11.9.** 植被类别分类。

通过利用机器学习，农民可以收集和分析多种数据，例如土壤质量、气候趋势和植物健康状况。这些算法可以对作物产量、最佳播种和收获时间、灌溉、肥料使用、病虫害防治和疾病检测提供精确的预测和建议。

先进的机器学习算法还可以处理大型和复杂的数据集，提高预测和建议的准确性与精确度。先进的机器学习技术可用于优化农业实践，使其更高效、更有利可图、更可持续，同时确保不断增长的全球人口的粮食安全。

### 11.7 机器学习在精准农业中的应用

#### 11.7.1 作物产量预测

任何农民都希望最大化其作物的利润并利用所有可用的优势。规划作物和弄清楚每块地能产出多少是实现这一目标的两种方式。传感和测绘是该领域最引人入胜的发展。这种方法使用成像和数字图像处理等方法来绘制田地产量图。

机器学习在农业中对于作物产量预测至关重要。机器学习模型能够通过分析历史数据、天气趋势和其他相关变量来预测潜在的作物产量。农民现在可以更好地管理作物、分配资源和制定财务计划。该技术分为以下步骤：收集数据、选择特征、模型验证与训练、预测产量以及决策辅助。尽管这些模型存在固有的不确定性，但它们为决策提供了有用的工具，并可以帮助农民更有效地适应不断变化的环境。

#### 11.7.2 土壤湿度估算

管理和利用土壤与水是农业最基本的组成部分之一。数据收集有助于农民更好地了解其田地的水位和土壤质量。随后，这些数据可以上传到由计算机控制的系统，该系统根据天气预报推荐施肥量、潜在的病虫害管理方法和灌溉计划。

计算土壤湿度是机器学习在农业中的一个重要应用。在农业环境中，可以使用各种数据源和机器学习方法来预测和监测土壤湿度水平。规划有效的灌溉系统、确定作物水分胁迫以及管理所有可用的水资源都依赖于这些数据。该过程包括从传感器或卫星图像收集数据、选择特征、训练和验证模型以及估算土壤湿度含量。在农业中，机器学习模型为改进灌溉技术、节约用水和提高作物产量提供了有用的工具。

#### 11.7.3 作物病害检测

作物管理是收获前活动的广泛类别，影响着未来的产量。然而，这是农业生命周期中最具挑战性的阶段之一。干旱频率增加、气温升高、以及浸泡和干燥的不可预见循环等条件可能会影响作物的耐受性。机器学习技术通常被用来推进这一步骤。要使作物具有抗病和抗天气能力，需要正确的基因序列。基于机器学习的深度学习有助于简化作物育种。通过使用简单的算法收集田间植物活动数据，创建了一个概率模型。

利用机器学习检测作物病害是农业中的一个关键应用。机器学习模型可以使用图像分析和模式识别技术来识别和分类农业病害，从而实现早期检测和有效控制。农民可以迅速采取行动，控制疾病传播，减少作物损失，并最大限度地利用杀虫剂和杀菌剂。该方法包括收集植物图像数据、准备数据、使用各种技术（如卷积神经网络算法（CNN））创建模型、验证模型以及检测疾病。机器学习模型提供的有用工具使农民能够更好地控制疾病。

#### 11.7.4 杂草检测与管理

杂草控制是农业产出中最重要的工作之一。为了避免对农业产出造成损害，识别和根除各种杂草物种至关重要。人工除草既耗时又费力。农民过去常常将除草剂作为最后手段使用，但现已证实它们对环境有害。机器学习编程的机器人是一种目前正在开发中的新颖选择[33]。

机器学习在农业中的一个突出应用是杂草检测与管理。通过使用计算机视觉技术和机器学习算法，自动识别和分类农田中的杂草是可行的。借助这项技术，农民可以减少体力劳动，增加作物产量，并更有效地使用除草剂。该过程包括田间图像数据收集、数据预处理、使用CNN等算法进行模型训练、模型验证以及杂草检测。机器学习模型为帮助农民有效且可持续地控制杂草提供了有用的工具。这些技术帮助农民做出更好的决策。

#### 11.7.5 精准畜牧业

机器学习在农业中特别重要的方面是动物福利和牲畜生产力。这项技术可以在众多领域受益。其中一些包括动物福利评估、动物产出预测以及牲畜运营环境影响的计算。

因此，农民可以通过监测动物的生命体征、日常活动水平和饮食习惯来更好地了解其动物的健康状况。乌干达的农民在动物开始出现症状前两天就能识别出感染。这项技术需要用户的智能手机或电脑、RFID读卡器以及带有传感器的芯片。程序可以以这种方式检测和跟踪大多数与健康相关的因素，从饮食到生育能力。

机器学习模型可以通过分析来自多个来源（包括传感器、可穿戴技术和历史记录）的数据，为养牛农民提供见解并改进决策。这些模型有助于疾病爆发预测、饲料和营养优化、动物健康监测，以及整体牲畜生产力和福利的提升。数据从传感器和其他设备收集，进行预处理，然后使用支持向量机或决策树等技术训练成模型。然后对模型进行验证，并提出管理建议。对于希望改进管理技术、提高生产力并保护动物福利的牲畜农民来说，机器学习模型提供了有用的工具。

### 11.8 机器学习在农业中的挑战与机遇

鉴于数据的高复杂性和训练样本的稀缺性，高光谱成像为监督分类算法带来了重大挑战。高光谱成像数据中经常存在的显著的类内变异性（以及类间相似性），加上这些问题，可能会限制分类器的效率。最近设计了几种基于深度学习的架构，在高光谱数据解释方面显示出相当大的前景。为了解决这些不足，高光谱数据除了其高维度外，还提供了许多伪影[29]，这使得分类过程具有挑战性。与超高分辨率图像类似，高光谱数据中的高类内变异性是由光谱仪检测到的反射率的不受控变化引起的（通常是由于大气条件变化、云层遮挡以及清晰度变化等环境干扰因素）[30]。

高光谱仪器添加的重复波段也会影响模型的计算成本。高光谱空间分辨率的另一个困难是光谱混合。在地球表面，具有低到中等空间分辨率的高光谱像素覆盖了大面积区域，导致异质光谱特征和边界区域强烈的类间相似性[31]。

#### 11.8.1 局限性与挑战

尽管存在这些限制和局限性，高光谱成像仍然是遥感、农业、环境监测和医学诊断等多种应用的重要工具，在这些应用中，全面光谱信息的优势超过了所涉及的困难。持续的研究和技术改进正在提高高光谱成像的能力和可及性，以克服其中一些限制。

- (I) EO-1 Hyperion图像在某些生长季节很稀少。
- (II) EO-1 Hyperion数据具有高信噪比。
- (III) 数据量大：高光谱图像由许多小的光谱波段组成，这会产生大量数据。管理和处理如此庞大的数据集可能计算量很大，并且需要专门的硬件和软件。
- (IV) 空间分辨率低：与传统图像传感器相比，高光谱传感器通常具有较低的空间分辨率。这种限制源于分配光谱波段的必要性，这降低了像素分辨率。因此，场景中每个对象或元素的细节可能不太清晰。
- (V) 光谱分辨率有限：尽管高光谱成像提供全面的光谱数据，但传感器的光谱分辨率是有限的。光谱波段的数量只能取决于可用的技术、成本和传感器设计。这种低光谱分辨率可能会阻碍区分非常相似的光谱信号的能力。
- (VI) 大气干扰，例如被其吸收或散射的光，可能会影响高光谱数据。这些大气影响可能会扭曲场景中物体的光谱特征，使得正确的分析和解释变得困难。为了减轻这些影响，经常使用大气校正等预处理方法。
- (VII) 数据存储和传输：由于高光谱图像相关的数据量巨大，存储和发送此类数据可能很困难。特别是在遥感应用中，必须特别注意数据缩减、存储需求和带宽需求。
- (VIII) 时间覆盖范围有限：获取覆盖大片区域的高光谱数据可能需要相当长的时间，特别是如果使用飞机或卫星等移动平台。由于这种限制，一些需要频繁时间覆盖的应用无法获取最新的高光谱数据。
- (IX) 成本：与传统成像系统相比，高光谱成像系统（包括传感器和相关设备）可能更昂贵。技术和数据收集的较高成本可能会阻碍其广泛采用，尤其是在资源有限的地区。
- (X) 计算负担重：深度神经网络的主要问题之一是处理大量数据，这需要扩展内存带宽、高计算成本和存储利用率[31]。

### 11.9 结论

分类过程对于管理和监测土地利用和覆盖变化至关重要；遥感图像可以使用机器学习进行有效和高效的分类。遥感有几个重要的应用，包括作物分类和识别。近年来，机器学习分类方法已开始出现在作物分类中。使用遥感数据进行准确高效的作物分类可以为农业研究提供重要且关键的信息。

对于一年生作物，当植被生长期间NDVI值的增长率大于之前的连续观测值时，季节开始。

此外，我们可以得出结论，Sentinel2图像的VNIR和SWIR波段具有出色的光谱和空间分辨率，这为地质学家在受限区域推进研究提供了非常好的机会。图像处理中分割和特征提取技术的使用使得识别和描绘农田中不同种类的植被成为可能。机器学习算法使用这些数据作为输入，根据它们提取的属性自动分类植物覆盖。

使用深度学习算法可以为土地覆盖分类提供更好的结果，改善土地利用统计数据，并监管那些由于难以进入或无法使用以前的方法控制而至今难以监测的区域。可以进行更多的修改，以便可以跨年份比较产量，与环境因素进行对比，并在干旱或其他意外情况下避免生产。

总之，在精准农业中运用机器学习和图像处理技术来识别植被覆盖具有相当大的前景。它使农民能够最大化作物管理技术，提高产量，并减少环境影响。随着精准农业的进步和广泛应用，农业部门乃至整个社会都将从该领域的持续发展和研究中受益。

## 参考文献

- [1] Karfi K E, Fkihi S E, Mansouri L E and Naggar O 2021 用于作物类型识别的高光谱遥感图像分类：最新进展 *Proc. of the 2nd Int. Conf. on Advanced Technologies for Humanity ICATH* (Setúbal: SciTePress) 11–8
- [2] Akhter R and Sofi S A 2022 使用物联网数据分析和机器学习的精准农业 *J. King Saudi Univ.—Comput. Inf. Sci.* **34** 5602–18
- [3] Gumma M K, Tummala K, Dixit S, Collivignarelli F, Holecz F, Kolli R N and Whitbread A M 2022 使用哨兵-2号卫星数据进行作物类型识别和空间制图，重点关注田间级信息 *Geocarto. Int.* **37** 1833–49
- [4] Yi Z, Jia L and Chen Q 2020 使用多时相哨兵-2号数据在中国石羊河流域进行作物分类 *Remote. Sens.* **12** 4052
- [5] Belgiu M and Csillik O 2018 使用基于像素和基于对象的时间加权动态时间规整分析进行哨兵-2号农田制图 *Remote. Sens. Environ.* **204** 509–23
- [6] Khaki S, Wang L and Archontoulis S V 2020 用于作物产量预测的CNN-RNN框架 *Front. Plant. Sci.* **10** 1–14
- [7] Ahmad M, Mazzara M and Distefano S 2021 用于高光谱图像分类的正则化CNN特征层次结构 *Remote. Sens.* **13** 1–4
- [8] Fal S, Maanan M, Baidider L and Rhinane H 2019 哨兵-2号卫星图像对塔夫拉莱特盆地南部地质制图的贡献 *Int. Arch. Photogramm. Remote Sens. Spatial Inf. Sci.* **XLII-4/W12** 75–82
- [9] Agilandeeswari L, Prabukumar M, Radhesyam V, Phaneendra K L N B and Farhan A 2022 用于农业应用的高光谱遥感图像作物分类 *Appl. Sci.* **12** 1670
- [10] Wan S, Yeh M L and Ma H L 2021 一个集成CNN和SVM的创新智能系统：通过高光谱图像数据考虑各种作物 *ISPRS Int. J. Geo-Inform.* **10** 242
- [11] Murugamani C, Shitharth S, Hemalatha S, Kshirsagar P R, Riyazuddin K, Naveed Q N, Islam S, Mazher Ali S P and Batu A 2022 用于基于5G的物联网中精准农业应用的机器学习技术 *Wirel. Commun. Mob. Comput.* **2022** 6534238
- [12] Sharma A, Jain A, Gupta P and Chowdary V 2021 用于精准农业的机器学习应用：综述 *IEEE Access* **9** 4843–73
- [13] Muruganantham P, Wibowo S, Grandhi S, Samrat N H and Islam N 2022 关于使用深度学习和遥感进行作物产量预测的系统文献综述 *Remote Sens.* **14** 1990
- [14] Khan A, Vibhute A D, Mali S and Patil C H 2022 关于使用机器和深度学习方法进行农业应用的高光谱成像技术的系统综述 *Ecol. Inform.* **69** 101678
- [15] Yang C 2015 *食品与农业中的高光谱成像技术* ed B Park and R Lu (New York: Springer) 289–304
- [16] Wu H, Zhou H, Wang A and Iwahori Y 2022 使用多分支特征融合和基于膨胀的MLP进行高光谱图像的精确作物分类 *Remote Sens.* **14** 2713
- [17] Zhao J, Wang L, Yang H, Wu P, Wang B, Pan C and Wu Y 2022 基于NDVI深度学习融合网络的高分辨率遥感图像土地覆盖分类方法 *Remote Sens.* **14** 5455
- [18] Bouguettaya A, Zarzour H, Kechida A and Taberkit A M 2022 通过无人机图像对农作物进行分类的深度学习技术：综述 *Neural Comput. Appl.* **34** 9511–36
- [19] Sykas D, Sdraka M, Zografakis D and Papoutsis I 2022 一个用于深度学习作物分类和分割的哨兵-2号多年、多国基准数据集 *IEEE J. Sel. Top. Appl. Earth Obs. Remote Sens.* **15** 3323–39
- [20] Siesto G, Fernández-Sellers M and Lozano-Tello A 2021 使用合成多时相和多光谱图像在卷积神经网络中进行卫星图像作物分类 *Remote Sens.* **13** 3378
- [21] Li Q, Tian J and Tian Q 2023 通过多时相遥感图像进行作物分类的深度学习应用 *Agriculture* **13** 906
- [22] Rustowicz R 2017 使用多时相卫星图像进行作物分类 *Int. J. of Eng. Res. and V9*(06) **9** 221–5
- [23] Zhong L, Hu L and Zhou H 2019 基于深度学习的多时相作物分类 *Remote Sens. Environ.* **221** 430–43
- [24] https://hatarilabs.com/ih-en/sentinel2-images-exploitarion-and-processing-with-python-and-rasterio
- [25] Jiang G and Zheng Q 2022 基于图像特征深度学习的森林植被遥感识别与分类 *Mob. Inf. Syst.* **2022** 9548552
- [26] Paul S and Nagesh Kumar D 2021 使用卷积神经网络回归将多光谱数据转换为准高光谱数据 *IEEE Trans. Geosci. Remote Sens.* **59** 3352–68
- [27] Moumni A and Lahrouni A 2021 基于机器学习的分类用于半干旱地区使用高分辨率卫星图像融合的作物类型制图 *Scientifica (Cairo)* **2021** 8810279
- [28] https://github.com/bhavesh907/Crop-Classification
- [29] Khan A, Vibhute A D, Patil C H and Mali S 2023 用于端元提取和丰度估计的光谱解混 *2023 Int. Conf. on Intelligent and Innovative Technologies in Computing, Electrical and Electronics (IITCEE)* (Piscataway, NJ: IEEE) 653–8
- [30] Paoletti M E, Haut J M, Plaza J and Plaza A 2019 用于高光谱成像的深度学习分类器：综述 *ISPRS J. Photogramm. Remote Sens.* **158** 279–317
- [31] Ahmad M, Shabbir S, Roy S K, Hong D, Wu X, Yao J, Khan A M, Mazzara M, Distefano S and Chanussot J 2022 高光谱图像分类——从传统到深度模型：未来前景综述 *IEEE J. Sel. Top. Appl. Earth Obs. Remote Sens.* **15** 968–99
- [32] https://sentinel-hub.com/explore/eobrowser/
- [33] https://indatalabs.com/blog/ml-in-agriculture

# 使用Python进行图像处理