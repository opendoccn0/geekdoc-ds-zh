

# Python 数字图像处理示例


### 前言

本书代表了在数字图像处理领域超过十年教学经验的结晶。它源于三位作者的综合专业知识。图像处理是一个快速发展的领域，在科学和工程领域有着广泛的应用。数字图像在包括医学成像、多媒体通信和自动驾驶车辆导航在内的各个领域都扮演着至关重要的角色。本书的主要目标是使用Python实现广泛的图像处理算法，为数字图像处理理论带来一种实践方法。每章都以明确定义的学习目标开始，并包含丰富的Python程序集合来阐释关键概念。此外，练习和客观题增强了学习体验，随后是用于进一步阅读的参考文献。本书的一个显著特点是收集了能够有效演示数字图像处理概念的Python程序。在全文中，提供了数学概念的物理解释以帮助理解。虽然有许多用于数学分析的软件选择，但本书选择使用Python来实现数字图像处理算法。Python是一种开源编程语言，拥有强大的科学计算库，使其成为教学和研究中不可或缺的工具。本文使用的库包括OpenCV、NumPy、SciPy、scikit-learn、Pillow、Matplotlib和TensorFlow。目标不是教授Python编程本身，而是将其用作阐释图像处理概念的工具。每章都包含精心挑选的示例和样本问题，以强化所呈现的基本概念。

### 目标读者

本书适合图像处理和计算机视觉领域的本科生、研究生、研究人员、执业工程师和教职人员。假定读者熟悉基本的Python编程。

### 本书亮点

本书的主要特点总结如下：

-   涵盖广泛的主题，从像素概念到使用深度学习进行图像分析。
-   在Python中逐步实现数字图像处理算法，并对结果进行详细推断。
-   每章末尾的练习有助于加深对概念的理解。这将帮助读者使用Python实现数字图像处理算法。
-   每章末尾的客观题。这将帮助读者为竞争性考试做准备。

### 章节组织

本书包含11章。第1章介绍了数字图像的基础知识，包括图像采样、量化、抖动、图像分辨率和图像文件格式。本章深入讨论了不同类型测试图像模式的生成。第2章重点介绍二维卷积和相关。卷积是一种强大的数学运算，用于从图像中提取信息。本章讨论了执行卷积和相关的空间域和频率域方法。本章还讨论了模板匹配作为相关的重要应用之一。第3章专门讨论图像变换。本章讨论的不同变换包括傅里叶变换、离散余弦变换、哈达玛变换、小波变换、霍夫变换和拉东变换。本章详细讨论了上述变换的性质和应用。

第4章详细讨论了空间域和变换域图像增强。本章讨论的概念包括灰度级变换、使用直方图处理的对比度增强以及图像的空间域和频率域滤波。第5章涉及图像去噪和图像恢复。本章研究了可能进入数字图像的不同类型的噪声以及减轻噪声的方法。本章还讨论了不同类型的退化以及恢复退化图像的方法。第6章讨论了二值和灰度形态学操作。通过Python示例说明了膨胀、腐蚀、开运算和闭运算等形态学操作。除了形态学操作外，还讨论了击中或击不中变换、顶帽变换、黑帽变换和细化等形态学算法，并提供了合适的Python示例。

第7章专门讨论图像分割。本章深入讨论了基于边缘的分割、基于阈值的分割、基于区域的分割和基于图的分割。第8章重点介绍特征提取。本章涵盖了传统和现代的特征提取技术。传统技术包括灰度共生矩阵（GLCM）、局部二值模式（LBP）、尺度不变特征变换（SIFT）和方向梯度直方图（HOG）。本章讨论的现代特征提取技术是基于卷积神经网络的深度特征提取和基于自编码器的特征提取。第9章详细讨论了无损和有损压缩算法。本章讨论的无损压缩算法包括游程编码、霍夫曼编码、算术编码和基于字典的编码。本章讨论的有损压缩算法是基于变换的编码。第10章专门讨论彩色图像处理。本章讨论的概念包括色彩模型、伪彩色、彩色图像增强、分割和压缩。第11章使用机器学习和深度学习方法进行图像分析。本章涵盖了监督和无监督的机器学习和深度学习算法。

哥印拜陀，泰米尔纳德邦，印度
昆科林，果阿，印度
查谟，查谟和克什米尔，印度

S Esakkirajan
T Veerakumar
Badri Narayan Subudhi

### 致谢

作者衷心感谢全能的神赐予了无数的祝福、知识、保护、勇气和机会，使本书得以完成。作者感谢 PSG 机构管理受托人 Shri L. Gopalakrishnan 先生、PSG 工学院院长 Dr. K. Prakasan 博士、国家技术学院果阿分校校长 Prof. O. R. Jaiswal 教授以及印度理工学院查谟分校校长 Prof. Manoj Singh Gaur 教授在本书成功编撰过程中给予的持续鼓励。

S Esakkirajan 博士感谢他的父母 G. Sankaralingam 先生和 S. Saraswathi 女士、他的妻子 K. Sornalatha 女士以及他的儿子 Azhakuvignesh 和 Krishnan。他感谢他的学生 Senthil Murugan 先生、Vijay Bhaskar 先生、B. Keerthiveena 女士和 Upendra Vishwanath 先生给予的持续支持和鼓励。

T Veerakumar 博士感谢他的父母 N. Thangaraj 先生和 T. Muniammal 女士、兄弟 Tamilselvan 先生和 Karlmarks 先生以及姐妹 Muniponnu 女士的全心支持。他感谢他的妻子 Banupriya 和女儿 Harini 与 Ishani 容忍他晚归并支持他按时完成这项工作。他还要感谢他的人生导师 S Esakkirajan 教授在他人生道路上给予的鼓励和支持。

Badri Narayan Subudhi 博士向他的父母 Ananda Chandra Subudhi 先生和 Subasini Subudhi 女士、妻子 Bandanarani Subudhi 女士以及孩子 Aaradhya 和 Anwit 表达感激之情，感谢他们一生中坚定不移的爱与支持。他还要感谢他的兄弟 Rashimi Ranjan Subudhi 和 Sarat Kumar Patra 教授在他人生道路上给予的鼓励和支持。


### 关于作者

**S Esakkirajan** 是印度哥印拜陀 PSG 技术学院仪表与控制系统工程系的教授。他于帕拉扬科泰的 Sadakathullah Appa 学院获得物理学学士学位，在科钦科学与技术大学获得仪表工程学士学位，在 PSG 技术学院获得应用电子学硕士学位，并在安娜大学获得图像处理博士学位。他与他人合著了由 McGraw Hill 出版的教材《数字图像处理》和《数字信号处理》，以及由 Springer 出版的另一本教材《数字信号处理：Python 实例详解》。他在知名期刊和会议上发表了约 65 篇研究论文。他的研究兴趣包括数字信号处理和数字图像处理。

**T Veerakumar** 是印度果阿国立技术学院电子与通信工程系的副教授。他于 2004 年在丁迪古尔的 RVS 工程与技术学院获得电子与通信工程学士学位。他于 2006 年在哥印拜陀 PSG 技术学院获得应用电子学硕士学位，并于 2013 年在金奈安娜大学获得图像去噪博士学位。他与他人合著了由 McGraw Hill 出版的教材《数字图像处理》和《数字信号处理》，以及由 Springer 出版的另一本教材《数字信号处理：Python 实例详解》。他在知名期刊和会议上发表了约 70 篇研究论文。他的研究兴趣包括信号与图像处理、生物医学图像处理、目标检测与跟踪。

**Badri Narayan Subudhi** 于 2009 年在印度鲁尔克拉国立技术学院获得电子与系统通信硕士学位。他于 2014 年在印度加尔各答印度统计研究所机器智能单元完成博士学位。他目前是印度理工学院查谟分校的副教授。在此之前，他于 2014 年 7 月至 2017 年 11 月在果阿国立技术学院担任助理教授。他获得了 2011-2015 年度的 CSIR 高级研究奖学金。他被印度科学协会提名为 2011-2012 年度青年科学家奖获得者。他于 2011 年获得了印度政府科学与技术部以及印度科学与工业研究委员会颁发的青年科学家旅行资助金。他于 2010 年获得了印度政府科学与技术部在印度-特伦托高级研究计划下颁发的 Bose-Ramagnosi 奖。他于 2010 年 8 月至 2011 年 2 月在意大利特伦托大学担任访问科学家。他的研究兴趣包括视频处理、图像处理、模式识别、机器学习、深度学习和医学图像处理。他与他人合著了由 McGraw Hill 出版的教材《数字信号处理》以及由 Springer 出版的《数字信号处理：Python 实例详解》。他在知名期刊和会议上发表了约 80 篇研究论文。他是 IEEE 高级会员。

### 缩写

- ANN：人工神经网络
- ASM：属性选择度量
- BMP：位图文件格式
- BRIEF：二进制鲁棒独立基本特征
- CCV：颜色相干向量
- CLAHE：对比度受限自适应直方图均衡化
- CMY：青色、品红色、黄色
- CNN：卷积神经网络
- CR：压缩比
- CV：计算机视觉
- DBN：深度信念网络
- DCT：离散余弦变换
- DL：深度学习
- DPCM：差分脉冲编码调制
- FAST：加速段测试特征
- FNN：前馈神经网络
- GAN：生成对抗网络
- GLCM：灰度共生矩阵
- GMM：高斯混合模型
- GRU：门控循环单元
- HOG：方向梯度直方图
- HSV：色调、饱和度、明度
- ICA：独立成分分析
- ISOMAP：等距映射
- JPEG：联合图像专家小组
- KNN：K-近邻
- LBP：局部二值模式
- LDA：线性判别分析
- LoG：高斯拉普拉斯算子
- LSTM：长短期记忆网络
- LZW：Lempel-Ziv-Welch 压缩算法
- ML：机器学习
- MSE：均方误差
- MSR：多尺度 Retinex
- NLM：非局部均值滤波器
- NN：神经网络
- PCA：主成分分析
- PIXEL：像素
- PNG：便携式网络图形
- PSF：点扩散函数
- PSNR：峰值信噪比
- RAG：区域邻接图
- RBFN：径向基函数网络
- RBM：受限玻尔兹曼机
- ReLU：修正线性单元
- ResNet：残差网络
- RGB：红色、绿色、蓝色
- RLE：游程编码
- RMSE：均方根误差
- RNN：循环神经网络
- SIFT：尺度不变特征变换
- SLIC：简单线性迭代聚类
- SOM：自组织映射
- SSR：单尺度 Retinex
- SVD：奇异值分解
- SVM：支持向量机
- TIFF：标签图像文件格式
- t-SNE：t-分布随机邻域嵌入
- TVF：全变差滤波器
- UMAP：均匀流形近似与投影
- VAE：变分自编码器
- VGG：视觉几何组
- VQ：矢量量化
- XOR：异或
- YOLO：你只看一次

## 第 1 章
数字图像处理基础

![](img/f88e6a966edb922bd0b2ae87662c6c4b_22_0.png)

### 学习目标

完成本章后，读者应能够

- 读取并显示不同文件格式的图像
- 对输入图像执行基本数学运算
- 对图像进行采样和量化
- 在输入图像上实现不同的抖动算法
- 生成不同类型的测试图案图像

### 本章路线图

本章讨论的概念以路线图的形式呈现，如图 1.1 所示。

本章将讨论的概念包括数字图像的分辨率、图像的采样和量化、可对图像执行的不同数学运算，以及各种类型测试图像图案的生成。

### 实验前问题

1. 什么是像素？
2. 就数字图像而言，什么是灰度级？
3. 提及决定数字图像空间分辨率的因素。
4. 定义数字图像的灰度级分辨率。
5. 提及图像数字化涉及的步骤。
6. 数字图像处理中的混叠是什么？
7. 为什么量化被认为是不可逆现象？
8. 解释数字图像的“亮度”和“对比度”这两个术语。
9. 什么是图像抖动？提及不同类型的图像抖动技术。
10. 提及用于存储数字图像的流行图像文件格式类型。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_1。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2025
S Esakkirajan 等，《数字图像处理》。
https://doi.org/10.1007/978-981-96-6382-8_1

![](img/f88e6a966edb922bd0b2ae87662c6c4b_23_0.png)

图 1.1 本章路线图

#### 1.1 图像和像素的定义

本节首先给出数字图像的定义。图像由称为像素的小元素组成。本节还将讨论像素的定义。

##### 1.1.1 图像

图像是一个多维函数。它表示为 $f(x, y, z, \lambda)$。$f(x, y, z, \lambda)$ 表示三维彩色图像，而 $f(x, y, \lambda)$ 表示二维“彩色图像”，$f(x, y)$ 表示“灰度图像”。如果图像 $f(x, y)$ 仅取两个值，即“0”或“1”，则称为“二值图像”。图像是视觉信息的数值表示。

##### 1.1.2 像素

像素是数字图像中的最小单位。像素代表“图像元素”。每个像素由一个位置和一个值指定。像素的值被称为“灰度级”。

#### 1.2 使用不同库读取和显示图像

本节介绍如何使用不同的库（如 CV2、Matplotlib 和 Scikitlearn）来读取和显示图像。

##### 1.2.1 使用 OpenCV 读取和显示图像

本节讨论使用“cv2”库读取和显示图像的方法。这里的“cv”代表“计算机视觉”。

**实验 1.1：读取并显示 RGB 图像**

读取和显示 RGB 图像的 Python 代码如图 1.2a 所示，相应的输出如图 1.2b 所示。

**推论**

- 内置函数“cv2.imread”用于读取图像，“cv2.imshow”用于显示图像。cv2.waitKey() 方法会等待，直到用户退出或点击关闭按钮。

**实验 1.2：将 RGB 图像显示为灰度图像**

本实验讨论如何使用 Python 将彩色图像读取并显示为灰度图像。图 1.3 中的 Python 代码读取一张彩色图像并将其显示为灰度图像。

**推论**

- 从图 1.3b 可以观察到，彩色图像被显示为灰度图像。

图 1.2 使用计算机视觉库读取和显示图像：(a) Python 代码，(b) 输出图像

```
import cv2
img=cv2.imread('krish.jpg')
cv2.imshow('testimage',img)
cv2.waitKey(0)
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_24_0.png)

(a) Python 代码

(b) 输出图像

```
import cv2
img=cv2.imread('krish.jpg',0)
cv2.imshow('testimage',img)
cv2.waitKey(0)
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_25_0.png)

(a) Python 代码

(b) 输出图像

图 1.3 将彩色图像显示为灰度图像：(a) Python 代码，(b) 输出图像

##### 1.2.2 使用 OpenCV 读取图像并使用 Matplotlib 显示

本节旨在说明如何使用“opencv”库读取图像，并使用“matplotlib”库显示图像。

**实验 1.3：使用 cv2 库读取图像并使用 Matplotlib 库显示图像**

在本实验中，使用内置函数“cv2.imread”读取彩色图像。然后将其从 BGR 格式转换为 RGB 格式。转换为 RGB 格式后，使用“matplotlib”库中的内置函数（plt.imshow）来显示图像。完成此任务的 Python 代码如图 1.4a 所示，相应的输出如图 1.4b 所示。

**推论**

- 在本实验中，cv2 库用于读取图像并将其转换为 RGB 格式，内置函数“plt.imshow”用于显示图像。

**实验 1.4：使用 cv2 库读取彩色图像并使用 Matplotlib 库将其显示为灰度图像**

本实验涉及使用“cv2”库读取彩色图像，并使用“matplotlib”库将其显示为灰度图像。使用“cv2”库读取彩色图像并使用“matplotlib”库将其显示为灰度图像的 Python 代码如图 1.5a 所示，相应的结果如图 1.5b 所示。

**推论**

- 使用“cv2”库读取彩色图像，并将其转换为灰度图像。使用“matplotlib”库显示灰度图像。这里的“cmap”代表“颜色映射”。

```
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the image
img=cv2.imread('testimg.jpg')
#Step 2: Converting the image to RGB format
image = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
#Step 3: Displaying the image using matplotlib
plt.subplot(1,2,1),plt.imshow(img),
plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(image),
plt.title('RGB format'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_26_0.png)

**(a) Python 代码**

**(b) 输出图像**

图 1.4 使用 CV 库读取图像并使用“matplotlib”库显示图像：(a) Python 代码，(b) 输出图像

```
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the image
img=cv2.imread('testimg.jpg',0)
#Step 2: Displaying the image using matplotlib
plt.subplot(1,2,1),plt.imshow(img),
plt.title('without cmap'),plt.axis('off')
plt.subplot(1,2,2),
plt.imshow(img,cmap='gray')
plt.title('with cmap'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_26_1.png)

**(a) Python 代码**

**(b) 输出图像**

图 1.5 读取彩色图像并将其显示为灰度图像：(a) Python 代码，(b) 输出图像

##### 1.2.3 使用 Matplotlib 读取和显示图像

本节讨论使用“matplotlib”库读取和显示图像。

**实验 1.5：使用“Matplotlib”读取和显示图像**

本实验旨在使用 Python 中的“matplotlib”库读取和显示彩色图像。使用“matplotlib”库读取和显示图像的 Python 代码如图 1.6a 所示，相应的输出如图 1.6b 所示。

**推论**

- 从图 1.6a 可以观察到，从“matplotlib”库导入了“image”命令来读取图像，并使用“imshow”命令来显示图像。

```
import matplotlib.pyplot as plt
from matplotlib import image as mpimg
img=mpimg.imread('testimg2.jpg')
plt.imshow(img),plt.axis('off')
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_27_0.png)

(a) Python 代码

(b) 输出图像

图 1.6 使用 matplotlib 显示彩色图像：(a) Python 代码，(b) 输出图像

```
from PIL import Image
img=Image.open('A-Z.png')
img.show()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_27_1.png)

(a) Python 代码

(b) 输出图像

图 1.7 使用 PILLOW 库读取图像的 Python 代码：(a) Python 代码，(b) 输出图像

##### 1.2.4 使用 PILLOW 库读取和显示图像

本节讨论使用“PILLOW”库读取和显示图像。

**实验 1.6：使用“PILLOW”库读取和显示数字图像**

使用 PILLOW 库执行数字图像读取和显示的 Python 代码如图 1.7a 所示，相应的输出如图 1.7b 所示。

**推论**

- 在本实验中，从 PIL 包导入了“Image”模块。
- 使用变量“img”读取图像。调用内置函数“show()”来显示存储在变量“img”中的图像。

##### 1.2.5 通过“Scikit” Learn 读取和显示图像

Scikit-image 是 scikit-learn 的一个子模块，可用于读取和显示图像。

```
from skimage import io
img=io.imread('testimg.jpg')
io.imshow(img)
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_28_0.png)

(a) Python 代码

(b) 输出图像

图 1.8 Scikit 库函数用于读取和显示图像：(a) Python 代码，(b) 输出图像

**实验 1.7：使用“Scikit” Learn 库读取和显示数字图像**

本实验讨论使用“scikit” learn 库读取和显示数字图像。使用 scikit learn 库执行数字图像读取和显示的 Python 代码如图 1.8a 所示，相应的输出如图 1.8b 所示。

**推论**

- 从图 1.8a 可以推断出，从“skimage”库导入了“io”命令，“imread”命令用于读取，“imshow”命令用于显示图像。
- 图 1.8b 显示了测试图像，这是一条“弯曲的道路”。

#### 1.3 图像的高度和宽度

图像处理和应用需要知道图像的高度和宽度。这里的“高度”代表图像中的行数，“宽度”代表图像中的列数。

**实验 1.8：获取图像的高度和宽度**

本实验的目标是使用“cv2”库获取图像的高度和宽度。执行此任务的 Python 代码如图 1.9a 所示，相应的输出如图 1.9b 所示。

**推论**

- 从图 1.9b 可以解释出，输入图像有 256 行和 256 列。

```
#Obtaining the height and width of the image
import cv2
img=cv2.imread('cameraman.tif',0)
height,width=img.shape[:2]
print("Height of the image is:",height)
print("Width of the image is:",width)
```

```
Height of the image is: 256
Width of the image is: 256
```

(a) Python 代码

(b) 输出图像

图 1.9 显示数字图像的高度和宽度：(a) Python 代码，(b) 输出图像

```
import cv2
import numpy as np
cv2.namedWindow("output", cv2.WINDOW_NORMAL)
img_color=cv2.imread('tstimage3.jpg')
img_gray = cv2.cvtColor(img_color, cv2.COLOR_BGR2GRAY)
cv2.imshow('output',img_color)
cv2.waitKey(0)
cv2.imshow('output',img_gray)
cv2.waitKey(0)
```

图 1.10 将彩色图像转换为灰度图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_29_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_29_1.png)

图 1.11 图 1.10 所示 Python 代码的结果：(a) 彩色图像，(b) 灰度图像

**实验 1.9：将彩色图像转换为灰度图像**

cv2 库中的内置函数“cvtColor”可用于将彩色图像转换为灰度图像。执行此任务的 Python 代码如图 1.10 所示，相应的输出如图 1.11 所示。

#### 1.4 数字图像的分辨率

分辨率指的是数字图像中能够清晰分辨的微小细节。与数字图像相关的两种分辨率是：(1) 空间分辨率 和 (2) 灰度分辨率。

##### 1.4.1 空间分辨率

空间分辨率由构建数字图像所使用的像素密度决定。空间分辨率越高，用于显示图像的像素就越多。

**实验 1.10：图像空间分辨率变化的示例**
在本实验中，采用一张尺寸为 256 × 256 的“摄影师”图像。该图像从 256 × 256 下采样至 16 × 16。执行此降维操作的 Python 代码如图 1.12 所示，相应的输出结果如图 1.13 所示。

推论

- 随着图像的空间分辨率从 128 × 128 降低到 16 × 16，可以观察到图像中出现了类似“棋盘格”的失真图案。

```python
import cv2
import matplotlib.pyplot as plt
im=cv2.imread('cameraman.tif',0)
im1=cv2.resize(im,(128,128))
im2=cv2.resize(im,(64,64))
im3=cv2.resize(im,(32,32))
im4=cv2.resize(im,(16,16))
plt.figure(figsize=(8,6))
plt.subplot(1,4,1),plt.imshow(im1,cmap='gray'),plt.title('128 x 128'),plt.axis('off')
plt.subplot(1,4,2),plt.imshow(im2,cmap='gray'),plt.title('64 x 64'),plt.axis('off')
plt.subplot(1,4,3),plt.imshow(im3,cmap='gray'),plt.title('32 x 32'),plt.axis('off')
plt.subplot(1,4,4),plt.imshow(im4,cmap='gray'),plt.title('16 x 16'),plt.axis('off')
```

图 1.12 空间分辨率的 Python 示例

![](img/f88e6a966edb922bd0b2ae87662c6c4b_31_0.png)

图 1.13 图 1.12 所示 Python 代码的运行结果

```python
#Gray level resolution of digital image
import cv2
import matplotlib.pyplot as plt
import numpy as np
im=cv2.imread('cameraman.tif',0)
b=[1,2,3,4,5,6,7,8]
for i in range(len(b)):
    L=2**b[i]
    im1=np.uint8(np.floor(np.double(im/L)))
    im2=cv2.normalize(im1,None,0,255,norm_type=cv2.NORM_MINMAX)
    plt.subplot(2,4,i+1)
    plt.imshow(im2,cmap='gray'),plt.xticks([]),plt.yticks([])
    plt.title('b={}'.format(8-b[i]))
plt.tight_layout()
```

图 1.14 图像灰度级分辨率的示例

- 这意味着，如果降低图像的空间分辨率，图像中最微小的细节将无法被清晰分辨。

##### 1.4.2 灰度分辨率

灰度分辨率是数字图像中强度级别可分辨的最小变化。具有更高灰度分辨率的数字图像由更多的灰度阴影组成，并以更高的位深度显示。

**实验 1.11：灰度分辨率的示例**
本实验旨在使用 Python 来说明灰度分辨率。用于说明数字图像灰度分辨率的 Python 代码如图 1.14 所示，相应的输出结果如图 1.15 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_32_0.png)

**图 1.15** 图 1.14 所示 Python 代码的运行结果

## 推论

- 随着用于表示数字图像的比特数（$b$）减少，图像质量会下降。
- 当 $b = 1$ 时，可以观察到灰度图像呈现为黑白图像。

#### 1.5 图像文件格式

图像文件格式提供了一种组织和存储图像数据的标准化方法。标准化有助于在不同系统之间共享图像。不同类型的文件格式包括：(1) 标记图像文件格式（TIFF），(2) 可移植网络图形（PNG），(3) 联合图像专家小组（JPEG），以及 (4) 位图文件格式（BMP）。每种文件格式提供不同级别的质量、性能和可扩展性。图像文件格式的选择将取决于图像的预期用途、文件大小与图像质量之间的平衡，以及所存储图像的类型。

##### 1.5.1 标记图像文件格式

标记图像文件格式的扩展名为“.tif”或“.tiff”。Tiff 文件格式最初是为存储扫描照片而创建的。TIFF 用作无损图像存储格式，完全不使用压缩。

###### 标记图像文件格式的优点

TIFF 文件与 Adobe Illustrator 和 Photoshop 等软件兼容。专业摄影师和编辑使用此文件格式来制作和存储高质量的照片。

###### TIFF 文件格式的缺点

TIFF 文件由于其惊人的细节和分辨率而体积庞大。因此，它不是适合在网页上使用的文件格式。

##### 1.5.2 位图图像文件格式

位图图像文件格式的扩展名为“.bmp”。它是 Microsoft Windows 操作系统中的原生图像格式。位图图像文件格式不进行压缩或信息丢失，这允许图像以较大的文件大小为代价获得高质量。

###### 位图文件格式的优点

BMP 文件与设备无关，可以跨多个设备存储而不会损失质量。它们可以处理多种颜色深度。

###### 位图文件格式的缺点

BMP 文件由于存储像素数据时未进行任何压缩，因此文件较大。当在线共享图像或在存储容量有限的设备上存储大量图像时，BMP 文件格式不是首选。

##### 1.5.3 联合图像专家小组

联合图像专家小组（JPEG）文件格式的扩展名为“.jpg”或“.jpeg”。它采用有损压缩算法来减小文件大小。压缩会造成质量损失，但这种损失在视觉上难以察觉。JPEG 文件格式广泛应用于数码相机。JPEG2000 提供了无损和有损压缩方案。

###### JPEG 文件格式的优点

JPEG 文件格式被所有浏览器和图像查看器支持。由于有损压缩，JPEG 文件的文件大小较小；因此，图像文件可以被有效地存储和高效地传输。

###### JPEG 文件格式的缺点

JPEG 文件的有损压缩可能导致出现伪影，如块状伪影和振铃伪影，从而影响图像质量。

##### 1.5.4 可移植网络图形

可移植网络图形（PNG）采用无损压缩算法。PNG 文件能够处理多达 1600 万种颜色。PNG 格式广泛用于网站上显示高质量的数字图像。

###### PNG 文件格式的优点

PNG 采用无损压缩算法；因此，PNG 文件格式能很好地保留图像质量。PNG 文件格式支持透明背景。此功能对于创建需要放置在不同背景上的图像非常有用。

###### PNG 文件格式的缺点

PNG 文件格式由于其无损压缩方法，往往会产生较大的文件。PNG 文件格式不支持动画。

**实验 1.12：文件大小与文件格式的比较**

本实验试图比较文件大小与文件格式。为此，读取一张 256 × 256 的灰度“摄影师图像”（PNG 格式）。该图像被存储为不同的文件格式，例如 .tif、.png、.jpg 和 .bmp。用于提取不同图像文件格式中图像文件大小的 Python 代码如图 1.16 所示，其对应的图像文件格式与文件大小的柱状图结果如图 1.17 所示。

```python
#Image file format
import cv2
import os
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)
#Step 2: Writing the image in different file formats
cv2.imwrite('cameraman.jpg', img)
cv2.imwrite('cameraman.png', img)
cv2.imwrite('cameraman.bmp', img)
#Step 3: Extracting the file size
image_format = ['tif', 'jpg', 'png', 'bmp']
sizes = []
for imgFormat in image_format:
    sizes.append(os.path.getsize('cameraman.'+imgFormat))
plt.bar(image_format, sizes),plt.xlabel('Image File Format')
plt.ylabel('File Size'),plt.title('Image File Format Vs Size')
```

**图 1.16** 用于提取不同图像文件格式文件大小的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_35_0.png)

**图 1.17** 图 1.16 所示 Python 代码的运行结果

## 推论

- 从图 1.17 可以推断出，在“.bmp”和“.tif”两种文件格式中，文件大小都很大，因为这两种文件格式都采用无损压缩或不压缩。

在本示例考虑的文件格式中，“.jpg”文件格式占用的空间最小。

## 实验 1.13：文件大小与质量因子的比较

本实验旨在比较文件大小与质量因子之间的关系。为此，读取一张 256 × 256 的灰度“cameraman”图像，格式为“.png”。然后，将该图像以不同的质量因子（即 10、20、70 和 100）存储为“.jpg”格式。目标是：(1) 绘制文件大小与质量因子的关系图，以及 (2) 显示以不同质量因子存储的图像。执行上述任务的 Python 代码如图 1.18 所示，相应的输出如图 1.19 所示。

```python
# Image file size Vs Quality factor
import cv2
import os
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)
#Step 2: Writing the image in jpg format with different quality factors
cv2.imwrite('img_trial10.jpg', img, [int(cv2.IMWRITE_JPEG_QUALITY), 10])
cv2.imwrite('img_trial20.jpg', img, [int(cv2.IMWRITE_JPEG_QUALITY), 20])
cv2.imwrite('img_trial50.jpg', img, [int(cv2.IMWRITE_JPEG_QUALITY), 50])
cv2.imwrite('img_trial75.jpg', img, [int(cv2.IMWRITE_JPEG_QUALITY), 75])
cv2.imwrite('img_trial100.jpg', img, [int(cv2.IMWRITE_JPEG_QUALITY), 100])
#Step 3: Extract the file size in different quality factor
s1=os.path.getsize('img_trial10.jpg')
s2=os.path.getsize('img_trial20.jpg')
s3=os.path.getsize('img_trial50.jpg')
s4=os.path.getsize('img_trial75.jpg')
s5=os.path.getsize('img_trial100.jpg')
QF = ['10', '20', '50', '75', '100']
sizes=[s1,s2,s3,s4,s5]
fig = plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.bar(QF,sizes),plt.xlabel('Quality Factor'),
plt.ylabel('File Size'),plt.title('Quality Factor Vs File Size')
#Step 4: Read the images which is stored in different quality factor
img1=cv2.imread('img_trial10.jpg',0)
img2=cv2.imread('img_trial20.jpg',0)
img3=cv2.imread('img_trial50.jpg',0)
img4=cv2.imread('img_trial75.jpg',0)
img5=cv2.imread('img_trial100.jpg',0)
#Step 5: Displaying the results
plt.subplot(2,3,2),plt.imshow(img1,cmap='gray'),plt.title('Quality factor=10'),plt.axis('off'),
plt.subplot(2,3,3),plt.imshow(img2,cmap='gray'),plt.title('Quality factor=20'),plt.axis('off'),
plt.subplot(2,3,4),plt.imshow(img3,cmap='gray'),plt.title('Quality factor=70'),plt.axis('off'),
plt.subplot(2,3,5),plt.imshow(img4,cmap='gray'),plt.title('Quality factor=100'),plt.axis('off'),
plt.subplot(2,3,6),plt.imshow(img5,cmap='gray'),plt.title('Quality factor=100'),plt.axis('off')
plt.tight_layout()
```

图 1.18 以不同质量因子将图像存储为 .jpg 格式的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_37_0.png)

**图 1.19** 仿真结果

## 推论

-   从图 1.19 可以观察到，文件大小取决于质量因子。随着质量因子的增加，文件大小也随之增加。
-   同样可以观察到，在低质量因子下，图像的视觉质量较差。随着质量因子的增加，图像的视觉质量变好。
-   从图 1.19 可以得出结论：要获得更高质量的图像，质量因子应该较高。随着质量因子的增加，文件大小也会增加。

#### 1.6 数字图像中的运算

数字图像中执行的数学运算可分为 (1) 算术运算、(2) 逻辑运算和 (3) 几何变换。算术运算包括加法、减法、乘法和除法。逻辑运算包括与、或、异或和非运算。几何变换包括旋转、缩放和平移。

##### 1.6.1 图像的算术运算

本节考虑的算术运算包括 (1) 加法、(2) 减法、(3) 乘法和 (4) 除法。

###### 两幅图像的加法

设 $f_1[m,n]$ 和 $f_2[m,n]$ 表示两幅图像，则这两幅图像的加法表示为

$g[m,n] = f_1[m,n] + f_2[m,n]$ (1.1)

###### 实验 1.14：编写 Python 代码执行两幅图像的加法

“cv2”库中的内置函数“add”可以执行两幅图像的算术加法运算。在执行两幅图像的算术加法运算时，必须确保两幅图像的尺寸相同。执行图像加法任务的 Python 代码如图 1.20 所示，相应的输出如图 1.21 所示。

### 推论

-   在图 1.21 中，第一幅图像有一条水平线；第二幅图像有一条垂直线；这两幅图像的加法结果显示了水平线和垂直线。

```python
#Addition of images
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Generation of first image
img1=np.zeros([256,256])
img1[128,:]=255
#Step 2: Generation of second image
img2=np.zeros([256,256])
img2[:,128]=255
#Step 3: Performing image addition
img3=cv2.add(img1,img2)
#Step 4: Displaying the images
plt.subplot(1,3,1),plt.imshow(img1,cmap='gray'),plt.axis('off')
plt.title('Image1'),plt.subplot(1,3,2),plt.imshow(img2,cmap='gray'),
plt.axis('off'),plt.title('Image2'),plt.subplot(1,3,3),
plt.imshow(img3,cmap='gray'),plt.axis('off'),plt.title('Image1+Image2')
plt.tight_layout()
```

图 1.20 执行两幅图像加法的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_39_0.png)

图 1.21 图像加法的结果

###### 两幅图像的加权求和

两幅图像 $f_1[m, n]$ 和 $f_2[m, n]$ 的加权求和表达式为

$$g[m, n] = \alpha f_1[m, n] + \beta f_2[m, n] \quad (1.2)$$

在上述表达式中，“$\alpha$”和“$\beta$”分别是与图像 $f_1[m, n]$ 和 $f_2[m, n]$ 相关联的权重。

###### 实验 1.15：两幅图像的加权求和

执行两幅图像加权求和的 Python 代码如图 1.22 所示，相应的输出如图 1.23 所示。

### 推论

从图 1.23 可以得出以下推论：

-   输入图像-1 是一条水平线的图像，而输入图像-2 是一条垂直线的图像。
-   当分别给图像-1 和图像-2 分配 0.15 和 0.85 的权重时，加权求和的结果是一幅类似于图像-2（即带有垂直线的图像）的图像，因为赋予了图像-2 更大的权重。因此，输出图像类似于图像-2。
-   当分别给图像-1 和图像-2 分配 0.85 和 0.15 的权重时，加权求和的结果是一幅类似于图像-1（即带有水平线的图像）的图像，因为赋予了图像-1 更大的权重。因此，输出图像类似于图像-1。

###### 图像减法

两幅图像 $f_1[m, n]$ 和 $f_2[m, n]$ 的减法表达式为

$$g[m, n] = f_1[m, n] - f_2[m, n] \quad (1.3)$$

```python
#Weighted addition of images
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Generation of first image
img1=np.zeros([256,256])
img1[128,:]=255
#Step 2: Generation of second image
img2=np.zeros([256,256])
img2[:,128]=255
#Step 3: Performing weighted image addition
img3=cv2.addWeighted(img1,0.15,img2,0.85,0)
img4=cv2.addWeighted(img1,0.85,img2,0.15,0)
#Step 4: Displaying the images
plt.subplot(2,2,1),plt.imshow(img1,cmap='gray'),plt.axis('off')
plt.title('Im1'),plt.subplot(2,2,2),plt.imshow(img2,cmap='gray'),
plt.axis('off'),plt.title('Im2'),plt.subplot(2,2,3),
plt.imshow(img3,cmap='gray'),plt.axis('off'),plt.title('0.15*Im1+0.85*Im2')
plt.subplot(2,2,4),plt.imshow(img4,cmap='gray'),plt.axis('off')
plt.title('0.85*Im1+0.15*Im2')
plt.tight_layout()
```

图 1.22 执行两幅图像加权求和的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_40_0.png)

图 1.23 两幅图像加权求和的结果

```python
#Image subtraction
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Generation of first image
img1=np.zeros([256,256])
r=40 #Radius of the circle
for i in range(0,256):
    for j in range(0,256):
        if (i-128)**2 + (j-128)**2 < r**2:
            img1[i,j]=255
#Step 2: Generation of second image
img2=np.zeros([256,256])
img2[118:138,118:138]=255
#Step 3: Subtraction of two images
img3=cv2.subtract(img1,img2)
#Step 4: Displaying the results
plt.subplot(1,3,1),plt.imshow(img1,cmap='gray'),plt.axis('off')
plt.title('Image1'),plt.subplot(1,3,2),plt.imshow(img2,cmap='gray'),
plt.axis('off'),plt.title('Image2'),plt.subplot(1,3,3),
plt.imshow(img3,cmap='gray'),plt.axis('off'),plt.title('Image1-Image2')
plt.tight_layout()
```

图 1.24 执行图像减法的 Python 代码

图像减法涉及的步骤如下：

-   步骤 1：生成第一幅图像。第一幅图像是一个圆形的图像。
-   步骤 2：生成第二幅图像。第二幅图像是一个正方形的图像。
-   步骤 3：分别对步骤 1 和步骤 2 中生成的图像进行减法运算。
-   步骤 4：显示输入图像和减法后的图像。

###### 实验 1.16：图像减法

执行上述步骤中提到的图像减法的 Python 代码如图 1.24 所示，相应的输出如图 1.25 所示。

### 推论

-   第一幅图像是一个圆形的图像。第二幅图像是一个正方形。
-   将第二幅图像（正方形）从第一幅图像（圆形）中减去后，可以观察到正方形部分在圆形内部呈现暗色。

###### 图像乘法

图像乘法用于获取两幅图像的乘积。两幅图像 $f_1[m,n]$ 和 $f_2[m,n]$ 的乘积由下式给出：

$g[m,n] = f_1[m,n] \times f_2[m,n]$ (1.4)

###### 实验 1.17：图像乘法

执行两幅图像乘积的 Python 代码如图 1.26 所示，相应的输出显示在图 1.27 中。

## 推论

- 图像-1 是黑色背景上的白色圆圈，而图像-2 是白色背景上的黑色圆圈。
- 黑色对应灰度值“0”，而白色对应灰度值“1”或“255”。任何数与零相乘，结果都是零。这是因为图像-1 和图像-2 的乘积导致白色圆圈内出现一个黑色圆圈。

###### 图像除法

两幅图像 $f_1[m,n]$ 和 $f_2[m,n]$ 的除法表示为：

$g[m,n] = \frac{f_1[m,n]}{f_2[m,n]}$ (1.5)

###### 实验 1.18：图像除法

执行图像除法的 Python 代码如图 1.28 所示，相应的输出如图 1.29 所示。

```python
#Image multiplication
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Generation of first image
img1=np.zeros([256,256])
r=40  #Radius of the circle
for i in range(0,256):
    for j in range(0,256):
        if (i-128)**2 + (j-128)**2 < r**2:
            img1[i,j]=255
#Step 2: Generation of second image
img2=np.ones([256,256])
r=20  #Radius of the circle
for i in range(0,256):
    for j in range(0,256):
        if (i-128)**2 + (j-128)**2 < r**2:
            img2[i,j]=0
#Step 3: Multiplication of two images
img3=cv2.multiply(img1,img2)
#Step 4: Displaying the results
plt.subplot(1,3,1),plt.imshow(img1,cmap='gray'),plt.axis('off')
plt.title('Image-1'),plt.subplot(1,3,2),plt.imshow(img2,cmap='gray'),
plt.xticks([]),plt.yticks([])
plt.title('Image-2'),plt.subplot(1,3,3),plt.imshow(img3,cmap='gray'),plt.axis('off')
plt.title('Image-1 x Image-2')
plt.tight_layout()
```

图 1.26 获取两幅图像乘积的 Python 代码

图 1.27 两幅图像乘积的结果

```python
#Division of image
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the image
img=cv2.imread('C.png')
#Step 2: Obtaining the inverse of the image
img1=255-img
#Step 3: Perform the division operation
img2=cv2.divide(img,img1)
#Step 4: Displaying the result
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('$f_1[m,n]$'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,2),plt.imshow(img1,cmap='gray'),plt.axis('off'),plt.title('$f_2[m,n]$'),
plt.subplot(1,3,3),plt.imshow(img2,cmap='gray'),plt.axis('off'),plt.title('g[m,n]')
plt.tight_layout()
```

图 1.28 执行除法运算的 Python 代码

图 1.29 图像除法运算的结果

## 推论

- 输入图像 $f_1[m,n]$ 是一个黑白相间的字母“C”。
- 图像 $f_2[m,n]$ 是通过对图像 $f_1[m,n]$ 取反得到的。
- 图像 $g[m,n]$ 是图像 $f_1[m,n]$ 除以图像 $f_2[m,n]$ 的结果。

##### 1.6.2 逻辑运算

布尔逻辑逐像素比较两幅图像并生成输出图像。逻辑运算产生二值图像。逻辑运算的结果是“是”或“否”。逻辑运算可以是 (1) 二元运算或 (2) 一元运算。二元运算的例子包括 AND、OR、XOR 等。一元运算的例子是 NOT 运算。本节探讨 AND、OR、XOR 和 NOT 等逻辑运算。

###### 实验 1.19：执行逻辑运算

执行逻辑运算的 Python 代码如图 1.30 所示，相应的输出如图 1.31 所示。AND、OR 和 XOR 运算的表格形式表示见表 1.1。

## 推论

- 生成了两个输入图像，“A”和“B”。图像“A”是圆形图像，图像“B”是方形图像。
- 对输入图像执行的不同逻辑运算包括“AND”、“OR”、“XOR”和“NOT”运算。
- 当图像“A”和“B”都为高电平时，AND 运算给出高输出。当图像“A”或图像“B”为高电平时，OR 运算给出高输出。当输入“A”和“B”不同时，XOR 运算给出高输出。通过对图像“B”执行 NOT 运算，可以观察到白色方块变成了黑色。

```python
#Logical operations
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Generation of image 'A'
img1=np.zeros([256,256])
img2=np.zeros([256,256])
r1=40 #Radius of the circle
for i in range(0,256):
    for j in range(0,256):
        if (i-170)**2 + (j-170)**2 < r1**2:
            img1[i,j]=255
#Step 2: Generation of image 'B'
img2[80:180,80:180]=255
#Step 3: Performing logical operations
img3=cv2.bitwise_and(img1,img2)
img4=cv2.bitwise_or(img1,img2)
img5=cv2.bitwise_xor(img1,img2)
img6=cv2.bitwise_not(img2)
#Step 4: Displaying the results
plt.subplot(2,3,1),plt.imshow(img1,cmap='gray'),plt.axis('off'),plt.title('A')
plt.subplot(2,3,2),plt.imshow(img2,cmap='gray'),plt.axis('off'),plt.title('B')
plt.subplot(2,3,3),plt.imshow(img3,cmap='gray'),plt.axis('off'),plt.title('A AND B')
plt.subplot(2,3,4),plt.imshow(img4,cmap='gray'),plt.axis('off'),plt.title('A OR B')
plt.subplot(2,3,5),plt.imshow(img5,cmap='gray'),plt.axis('off'),plt.title('A XOR B')
plt.subplot(2,3,6),plt.imshow(img6,cmap='gray'),plt.title('NOT (B)')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 1.30 执行逻辑运算的程序

图 1.31 逻辑运算的结果

表 1.1 布尔逻辑总结

| 图像 A | 图像 B | AND 逻辑 | OR 逻辑 | XOR 逻辑 |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

##### 1.6.3 图像的几何变换

本节讨论的不同几何运算包括：(1) 图像的缩放，缩放可以是缩小或放大；(2) 图像在不同方向上的旋转；(3) 图像的翻转，包括沿 x 轴翻转、沿 y 轴翻转以及沿两个轴翻转；(4) 图像的平移，指图像的空间位移。

###### 实验 1.20：调整图像大小

“cv2”库中可用的内置函数“resize”可用于放大（增加）或缩小（减少）输入图像的尺寸。执行此任务的 Python 代码如图 1.32 所示，相应的输出如图 1.33 和图 1.34 所示。

### 推论

- 输入图像尺寸为 144 × 256；该图像缩小 2 倍以获得调整大小后的图像-1，其尺寸为 72 × 128。
- 输入图像放大 2 倍以获得调整大小后的图像-2。

```python
import cv2
img=cv2.imread('tstimage2.jpg',1)
h,w,c=img.shape
print(f"Height and width of original image: {h}, {w}" )
newsize=(128,128)
resize_img1 = cv2.resize(img,(0,0),fx=0.5,fy=0.5)
resize_img2 = cv2.resize(img,(0,0),fx=2,fy=2)
h_new1,w_new1,c_new1=resize_img1.shape
h_new2,w_new2,c_new2=resize_img2.shape
print(f"Height and width of Resized image1: {h_new1}, {w_new1}" )
print(f"Height and width of Resized image2: {h_new2}, {w_new2}" )
cv2.imwrite('original_image.tif',img)
cv2.imwrite('resized_image1.tif',resize_img1)
cv2.imwrite('resized_image2.tif',resize_img2)
```

图 1.32 图像调整大小程序

图 1.33 原始图像和调整大小后的图像：(a) 原始图像，(b) 缩小后的图像，(c) 放大后的图像

图 1.34 输入图像和调整大小后图像的尺寸

原始图像的高度和宽度：144, 256
调整大小后的图像1的高度和宽度：72, 128
调整大小后的图像2的高度和宽度：288, 512

图 1.35 执行裁剪操作的 Python 代码

```python
#Cropping the image
import cv2
img=cv2.imread('test1.jpg', cv2.IMREAD_GRAYSCALE)
img1=img[40:245,200:390]
cv2.imwrite('original.jpg',img)
cv2.imwrite('cropped.jpg',img1)
```

图 1.36 原始图像和裁剪后的图像：(a) 原始图像，(b) 裁剪后的图像

- 当图像缩小时，信息会丢失；在插值时，可以观察到像素化效应。可以使用不同类型的插值技术，如双线性、双三次和样条插值技术，来最小化像素化的影响。

###### 实验 1.21：裁剪图像

裁剪图像指的是选择图像中与整个图像相比有意义的部分。它用于减小输入图像的尺寸。执行图像裁剪操作的 Python 代码如图 1.35 所示，相应的输出如图 1.36 所示。

## 推论

- 原始图像包含一个带背景的苹果，而在裁剪后的图像中，苹果与背景分离。
- 裁剪操作从整个图像中提取感兴趣区域。

###### 图像旋转

```python
# Image rotation
import numpy as np
import matplotlib.pyplot as plt
import imutils

img = np.zeros([256, 256])
img[128, :] = 255
angle = [45, 90, 135, 180, 270]
plt.figure(1), plt.subplot(2, 3, 1), plt.imshow(img, cmap='gray'), plt.axis('off')
plt.title('Input image')
for i in range(len(angle)):
    img1 = imutils.rotate(img, angle[i])
    plt.figure(1), plt.subplot(2, 3, i + 2), plt.imshow(img1, cmap='gray')
    plt.title(r'$\theta={}^\circ$'.format(angle[i])), plt.axis('off')
plt.tight_layout()
```

**图 1.37** 执行输入图像旋转的Python代码

####### 实验 1.22：旋转图像

本节讨论两种旋转给定图像的不同方法。一种旋转输入图像的方法是使用 "*imutils*" 库，另一种是使用 "*opencv*" 库。

######## 方法 1：使用 "Imutils" 库

"*imutils*" 库可用于将图像旋转不同角度。图 1.37 展示了使用 "*imutils*" 库中内置的 "*rotate*" 函数旋转输入图像的Python代码，相应的输出显示在图 1.38 中。

## 推论

以下是图 1.38 的推论：

- 输入图像是一张完全黑色的图像，带有一条水平白线。
- 输入图像被旋转了不同的角度，即 45°、90°、135°、180° 和 270°。从结果图像中可以观察到，输入图像已按照指定要求进行了旋转。

######## 方法 2：使用 "cv2" 库进行图像旋转

cv2 库可以通过构建旋转矩阵来旋转输入图像。旋转矩阵由 $R = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$ 给出。图像的高度和宽度使用 "*img.shape*" 命令获取，然后除以 2 以获得图像的中心点。"cv2" 库中的内置函数 "*getRotationMatrix2D()*" 接受图像旋转中心点、旋转角度和图像缩放因子作为参数。如果因子为 "1"，则输出图像的尺寸与输入图像的尺寸相同。旋转矩阵使用 cv2 库中可用的内置函数 "warpAffine" 应用于输入图像。执行此任务的Python代码如图 1.39 所示，相应的输出如图 1.40 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_50_0.png)

图 1.38 输入图像和不同角度的旋转图像

```python
# Image rotation using cv2 library
import numpy as np
import matplotlib.pyplot as plt
import cv2

img = np.zeros([256, 256])
img[100:180, 100:200] = 255
plt.figure(1), plt.subplot(2, 3, 1), plt.imshow(img, cmap='gray'), plt.axis('off')
plt.title('Input image')
(h, w) = img.shape[:2]
(cX, cY) = (w // 2, h // 2)
angle = [45, 90, 135, 180, 225]
for i in range(len(angle)):
    rot_mat = cv2.getRotationMatrix2D((cX, cY), angle[i], 1.0)
    im_rot = cv2.warpAffine(img, rot_mat, (w, h))
    plt.figure(1), plt.subplot(2, 3, i + 2), plt.imshow(im_rot, cmap='gray')
    plt.title(r'$\theta={}^\circ$'.format(angle[i])), plt.axis('off')
plt.tight_layout()
```

图 1.39 旋转输入图像的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_51_0.png)

图 1.40 输入图像和旋转后的图像

## 推论

以下是图 1.40 的推论：

- 输入图像是黑色背景上的一个矩形。
- 输入图像被旋转了不同的角度，即 45°、90°、135°、180° 和 225°。从结果图像中可以观察到，输入图像已按照指定要求进行了旋转。

###### 实验 1.23：翻转图像

图像翻转是指输入图像沿 x 轴、沿 y 轴以及沿两个轴进行反转。内置函数 "cv2.flip" 的语法是 cv2.flip(inputimage, code)，如果 code 为 "0"，则输入图像将沿 x 轴翻转；如果为 "1"，则输入图像将沿 y 轴翻转；如果 code 为 "-1"，则图像将沿 x 轴和 y 轴同时翻转。执行此任务的Python代码如图 1.41 所示，相应的输出如图 1.42 所示。

## 推论

- 从图 1.42 可以观察到，字母 "C" 的图像分别沿 x 轴、y 轴以及两个轴进行了翻转。

```python
# Flipping of the image
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the image
img = cv2.imread('C.png', 0)
# Step 2: Flipping the image
img1 = cv2.flip(img, 0)
img2 = cv2.flip(img, 1)
img3 = cv2.flip(img, -1)
# Step 3: Displaying the results
plt.figure(figsize=(10, 8))
plt.subplot(1, 4, 1), plt.imshow(img, cmap='gray'), plt.title('Input image')
plt.xticks([]), plt.yticks([])
plt.subplot(1, 4, 2), plt.imshow(img1, cmap='gray'), plt.title('Flipped image(x-axis)')
plt.xticks([]), plt.yticks([])
plt.subplot(1, 4, 3), plt.imshow(img2, cmap='gray'), plt.title('Flipped image(y-axis)')
plt.xticks([]), plt.yticks([])
plt.subplot(1, 4, 4), plt.imshow(img3, cmap='gray'), plt.title('Flipped image(both axis)')
plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 1.41 翻转图像的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_52_0.png)

图 1.42 图像沿 x 轴、y 轴以及 x 和 y 轴同时翻转

###### 实验 1.24：图像平移

平移是指图像的移动。图像可以沿 x 轴以及 y 轴进行移动/平移。平移通过使用变换矩阵实现，该矩阵由下式给出

$$M = \begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \end{bmatrix}$$

在上面的表达式中，$t_x$ 指沿 x 轴的平移，$t_y$ 指沿 y 轴的平移。执行图像平移的Python代码如图 1.43 所示，相应的输出如图 1.44 所示。

```python
# Translation of the image
import cv2
import matplotlib.pyplot as plt
import numpy as np

# Step 1: Generation of image 'A'
img = np.zeros([256, 256])
r = 50  # Radius of the circle
for i in range(0, 256):
    for j in range(0, 256):
        if (i - 128)**2 + (j - 120)**2 < r**2:
            img[i, j] = 255
plt.figure(figsize=(8, 6)), plt.subplot(2, 3, 1), plt.imshow(img, cmap='gray'), plt.axis('off')
plt.title('Input image')
rows, cols = img.shape
M1 = np.float32([[1, 0, 50], [0, 1, 0]])
M2 = np.float32([[1, 0, -50], [0, 1, 0]])
M3 = np.float32([[1, 0, 0], [0, 1, 50]])
M4 = np.float32([[1, 0, 0], [0, 1, -50]])
im1 = cv2.warpAffine(img, M1, (cols, rows))
im2 = cv2.warpAffine(img, M2, (cols, rows))
im3 = cv2.warpAffine(img, M3, (cols, rows))
im4 = cv2.warpAffine(img, M4, (cols, rows))
plt.subplot(2, 3, 2), plt.imshow(im1, cmap='gray'), plt.axis('off')
plt.title('Translation along x-axis')
plt.subplot(2, 3, 3), plt.imshow(im2, cmap='gray'), plt.axis('off')
plt.title('Translation along x-axis')
plt.subplot(2, 3, 5), plt.imshow(im3, cmap='gray'), plt.axis('off')
plt.title('Translation along y-axis')
plt.subplot(2, 3, 6), plt.imshow(im4, cmap='gray'), plt.axis('off')
plt.title('Translation along y-axis')
plt.tight_layout()
```

图 1.43 执行图像平移的Python代码

## 推论

从图 1.44 可以得出以下推论：

- 输入图像的尺寸为 256 × 256，中心位于 (128, 128) 的圆。
- 输出图像-1 是通过将变换矩阵 "$M_1$" 应用于输入图像得到的，该矩阵使图像沿 $x$ 轴向右移动。
- 输出图像-2 是通过将变换矩阵 "$M_2$" 应用于输入图像得到的，该矩阵使图像沿 $x$ 轴向左移动。
- 输出图像-3 是通过将变换矩阵 "$M_3$" 应用于输入图像得到的，该矩阵使图像沿 $y$ 轴向下移动。
- 输出图像-4 是通过将变换矩阵 "$M_4$" 应用于输入图像得到的，该矩阵使图像沿 $y$ 轴向上移动。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_54_0.png)

图 1.44 图像平移的结果

#### 1.7 图像采样

模拟图像必须经过采样和量化才能使用计算机进行存储和处理。在采样之前，有必要确保信号是带限的。模拟图像在离散网格上进行采样，每个样本被量化为一个表示灰度级的整数值。数字化的图像可以通过计算机进行处理。此过程如图 1.45 所示。

在图 1.45 中，$f(x, y)$ 表示输入模拟图像，$fs[m, n]$ 表示采样后的图像，经过量化后，数字图像表示为 $f[m, n]$。

##### 1.7.1 带限图像

如果一个图像的傅里叶变换在频率平面的有界区域之外为零，则该图像是带限的。设 $f(x, y)$ 表示空间域中的输入图像；进行傅里叶变换后，设其频谱由 $F(\omega_1, \omega_2)$ 表示。如果假设频谱是圆对称的，则输入图像的频谱如图 1.46 所示。从图 1.46 可以观察到

$$F(\omega_1, \omega_2) = 0, |\omega_1| > \omega_{10}, |\omega_2| > \omega_{20}$$

##### 1.7.2 采样图像的频谱

采样图像的傅里叶变换是输入图像频谱的缩放、周期性复制。这在图 1.47 中得到了说明。从图中可以观察到频谱在 $\omega_1$ 和 $\omega_2$ 轴上的复制现象。采样频谱的表达式为

$$F_s(\omega_1, \omega_2) = \frac{1}{\Delta x \Delta y} \sum_{k=-\infty}^{\infty} \sum_{l=-\infty}^{\infty} F\left(\omega_1 - \frac{2\pi k}{\Delta x}, \omega_2 - \frac{2\pi l}{\Delta y}\right) \quad (1.7)$$

其中 $\Delta x = \frac{1}{\omega_{xs}}$ 且 $\Delta y = \frac{1}{\omega_{ys}}$。公式 (1.7) 可以表示为

$$F_s(\omega_1, \omega_2) = \frac{1}{4\pi^2} \omega_{xs} \omega_{ys} \sum_{k=-\infty}^{\infty} \sum_{l=-\infty}^{\infty} F(\omega_1 - k\omega_{xs}, \omega_2 - l\omega_{ys}) \quad (1.8)$$

公式 (1.8) 证明了采样信号的频谱会沿着 $\omega_1$ 和 $\omega_2$ 轴复制。频率 $2\omega_{10}$ 和 $2\omega_{20}$ 被称为奈奎斯特频率。为了从采样中精确重建图像，采样频率应大于或等于图像中最精细细节所对应频率的两倍。违反采样定理会导致频域中的频谱重叠，这被称为“混叠”。

##### 1.7.3 图像的重建

如果沿“x”和“y”方向的采样频率选择满足 $\omega_{xs} > 2\omega_{10}$ 且 $\omega_{ys} > 2\omega_{20}$，那么就可以使用频率响应如下的二维理想低通滤波器从 $F_s(\omega_1, \omega_2)$ 中恢复 $F(\omega_1, \omega_2)$：

$$H(\omega_1, \omega_2) = \begin{cases} \Delta x \Delta y, & \omega_1, \omega_2 \in R, \\ 0, & \text{otherwise}. \end{cases} \quad (1.9)$$

重建图像的频谱由下式给出：

$$\hat{F}(\omega_1, \omega_2) = H(\omega_1, \omega_2) F_s(\omega_1, \omega_2) \quad (1.10)$$

“R”的一个典型选择是一个矩形区域，其脉冲响应是一个“sinc”函数，由下式给出：

$$h(x, y) = \text{sinc}(x \omega_{xs}) \text{sinc}(y \omega_{ys}) \quad (1.11)$$

我们知道，空域中的卷积等价于频域中的乘积，反之亦然。利用这个思想，公式 (1.10) 可以表示为

$$\hat{f}(x,y) = h(x,y) * f_s(x,y) \quad (1.12)$$

在上面的方程中，“*”表示二维卷积。公式 (1.12) 可以表示为

$$\hat{f}(x,y) = \sum_{m=-\infty}^{\infty} \sum_{n=-\infty}^{\infty} f(m\Delta x, n\Delta y) \text{ sinc}(\omega_{xs}(x-m\Delta x)) \text{ sinc}(\omega_{ys}(y-n\Delta y)) \quad (1.13)$$

##### 1.7.4 混叠问题

**情况 (i)：采样频率 ($\omega_{xs} < 2\omega_{10}$)**
如果采样频率 $\omega_{xs} < 2\omega_{10}$，则频谱会沿着 $\omega_1$ 轴重叠，从而导致混叠。这在图 1.48 中得到了说明。

**情况 (ii)：采样频率 ($\omega_{ys} < 2\omega_{20}$)**
如果采样频率 $\omega_{ys} < 2\omega_{20}$，则频谱会沿着 $\omega_2$ 轴重叠，从而导致混叠。这在图 1.49 中得到了说明。

**情况 (iii)：采样频率 ($\omega_{xs} < 2\omega_{10}$ 且 $\omega_{ys} < 2\omega_{20}$)**
如果采样频率 $\omega_{xs} < 2\omega_{10}$ 且 $\omega_{ys} < 2\omega_{20}$，则频谱会沿着 $\omega_1$ 和 $\omega_2$ 轴重叠，从而导致混叠。这在图 1.50 中得到了说明。

**实验 1.25：图像采样**
在本实验中，生成了一个水平频率为 $f_x = 4$ Hz、垂直频率为 $f_y = 5$ Hz 的正弦光栅图案。该图像以四种不同的采样频率进行采样，即 10 Hz、20 Hz、50 Hz 和 100 Hz。执行此任务的 Python 代码如图 1.51 所示。原始图像和重建图像如图 1.52 所示。

**推论**
从图 1.52 中，可以观察到以下几点：

- 输入信号是一个正弦光栅图案。沿 $x$ 和 $y$ 方向的频率不同。
- 输入图像以四种不同的采样频率进行采样。
- 当采样频率较低时，重建图像与原始图像不同。这被称为“混叠”。
- 随着采样频率的增加，重建图像与原始图像相似。这意味着没有混叠。

**图 1.48** 沿 ω₁ 轴频谱重叠导致的混叠

**图 1.49** 沿 ω₂ 轴频谱重叠导致的混叠

**图 1.50** 沿 ω₁ 和 ω₂ 轴频谱重叠导致的混叠

```python
#图像的采样
import numpy as np
import matplotlib.pyplot as plt
#步骤 1：生成输入图像
x=np.arange(-.5,.5,1/100)
y=np.arange(-.5,.5,1/100)
X,Y=np.meshgrid(x,y)
fx,fy=4,5
img=np.sin(2*np.pi*(fx*X+fy*Y))
plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),
plt.axis('off'),plt.title('输入图像')
#生成采样图像
fxs = [10,20,50,75,100]; #沿 x 方向的采样频率
fys = [10,20,50,75,100]; #沿 y 方向的采样频率
for i in range(len(fxs)):
    deltax = 1/fxs[i];
    deltay = 1/fys[i];
    xs=np.arange(-.5,.5,deltax)
    ys=np.arange(-.5,.5,deltay)
    Xs,Ys= np.meshgrid(xs,ys)
    imgs=np.sin(2*np.pi*(fx*Xs+fy*Ys))
    lr=np.zeros(np.shape(img))
    Nx=np.shape(imgs)[1]
    Ny=np.shape(imgs)[0]
    #获得重建图像
    for n in range(1,Nx):
        for m in range(1,Ny):
            sincx=np.sinc(np.pi*(x - (n-0.5*Nx)*deltax)/deltax)
            sincx = np.tile(sinx, ([np.shape(img)[0], 1]))
            sincy=np.sinc(np.pi*(y - (m-0.5*Ny)*deltay)/deltay)
            sincy = np.tile(sincy.reshape(np.shape(sincy)[0],1), ([1,np.shape(img)[1]]))
            lr = lr + imgs[m][n]*sincx*sincy
    plt.subplot(2,3,i+2),plt.imshow(lr,cmap='gray'),plt.axis('off')
    plt.title('$f_{{{xs}}}={}$, $f_{{{ys}}}={}$'.format(fxs[i],fys[i]))
plt.tight_layout()
```

图 1.51 说明采样和混叠的 Python 代码

图 1.52 原始图像和重建图像

#### 1.8 图像的量化

用离散值表示连续函数的过程称为“量化”。它是将一个大值集合映射到一个小值集合的过程。它是一种多对一的映射，因此是一种不可逆的操作。量化会导致信息损失。量化是为了用最少的比特数表示图像，以便图像可以有效地存储和轻松传输。量化将图像连续变化的亮度转换为离散的电平集合。这在图 1.53 中得到了表示。在图中，x 轴代表输入值，y 轴代表输出值。这里 $T_1$ 到 $T_4$ 代表阈值。如果阈值和量化电平之间的间距是恒定的，则量化被称为均匀量化。

##### 1.8.1 与图像量化相关的术语

图像量化中常见的一些术语有：(1) 动态范围，(2) 重建电平，(3) 量化器的步长。动态范围是图像最大和最小灰度级之间的差值。如果“$b$”是用于表示图像灰度级的比特数，则重建电平由 $L = 2^b$ 给出。比特深度（即用于表示图像的比特数）决定了量化值的精度和质量。

使用较少的比特数对图像进行量化会引入“伪轮廓”。量化器的步长由 $\Delta = \frac{DR}{L}$ 给出，其中“DR”代表动态范围，“L”代表重建电平。重建电平由 $L = 2^b$ 提供，其中“b”是用于表示像素值的比特数。相邻决策电平和相邻重建电平之间的等距离导致均匀量化。

###### 实验 1.26：均匀量化的传输特性

绘制不同重建电平下均匀量化传输特性的 Python 代码如图 1.54 所示，相应的输出如图 1.55 所示。

## 推断

从图 1.55 所示的传输特性中，可以推断出以下几点：

- 均匀量化器的传输特性遵循阶梯波形。
- 随着重建电平数量的增加，可以观察到传输特性是一条直线。这意味着当重建电平数量较高时，输出信号会跟随输入信号。

###### 实验 1.27：均匀量化的 Python 说明

本实验使用 Python 说明均匀量化。对输入图像执行不同重建电平均匀量化的 Python 代码如图 1.56 所示，相应的输出如图 1.57 所示。

```python
#均匀量化器的传输特性
import numpy as np
import matplotlib.pyplot as plt
#步骤 1：生成输入图像
x = np.linspace(-20,20)
# 均匀量化
b=[1,2,4,8] #用于表示像素的比特数
plt.figure(figsize=(8,6))
for i in range(len(b)):
    dr = np.max(x) - np.min(x) #动态范围
    l = 2 ** b[i]   #重建电平
    q = dr / l    #量化步长
    y= np.floor(x/ q) * q + (q / 2)
    plt.subplot(2,2,i+1),plt.plot(x,y),plt.xlabel('输入值'),
    plt.ylabel('输出值'),plt.title('L={}'.format(2**b[i]))
plt.tight_layout()
```
图 1.54 获取均匀量化器传输特性的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_63_0.png)

图 1.55 均匀量化器的传输特性

#### 1.8 图像的量化

```python
#图像的均匀量化
import numpy as np
import matplotlib.pyplot as plt
#步骤 1：生成输入图像
im = np.arange(256).reshape(16, 16)
# 均匀量化
b=[1,2,4,6,8] #用于表示像素的比特数
plt.figure(figsize=(8,6))
plt.subplot(2,3,1),plt.imshow(im,cmap='gray'),plt.title('输入图像')
ax=plt.gca()
ax.get_xaxis().set_visible(False),ax.get_yaxis().set_visible(False)
for i in range(len(b)):
    dr = np.max(im) - np.min(im) #动态范围
    l = 2 ** b[i]  #重建电平
    q = dr / l     #量化步长
    q_im = np.floor(im/q)*q + (q/2)
    q_im[q_im.shape[0]-1,q_im.shape[1]-1]=q_im[q_im.shape[0]-1,q_im.shape[1]-2]
    q_im.astype(np.uint8)
    plt.subplot(2,3,i+2),plt.imshow(q_im,cmap='gray'),
    plt.xticks([]),plt.yticks([])
    plt.title('L={}'.format(2**b[i]))
plt.tight_layout()
```
图 1.56 执行图像均匀量化的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_64_0.png)

图 1.57 原始图像和不同重建电平下的重建图像

## 推断

从图 1.57 中，可以观察到以下事实：

- 输入图像的灰度级（垂直方向）从黑到白逐渐变化。
- 当重建电平数 $L = 2$ 时，重建图像具有两个不同的灰度级。
- 当重建电平数 $L = 4$ 时，可以观察到重建图像具有四个不同的灰度级。
- 随着重建电平数的增加，重建图像与输入图像越来越相似。

#### 1.9 图像抖动

抖动是一种使具有有限灰度级的图像呈现为连续色调图像的过程。也就是说，试图创造一种错觉。广义上，图像抖动可分为 (1) 平均抖动或阈值化，(2) 随机抖动，(3) 有序抖动，和 (4) 误差扩散抖动。

##### 1.9.1 平均抖动或阈值化

在平均抖动或阈值化中，每个输入图像像素都与一个固定的阈值进行比较。阈值化会产生二值图像。三种不同类型的阈值化包括 (1) 全局阈值，(2) 局部阈值，和 (3) 自适应阈值。在全局阈值中，整个图像使用单个阈值。

如果 $f(x, y)$ 表示输入图像，“$T$”表示阈值，则阈值化图像（$g(x, y)$）的表达式由下式给出

$$g(x, y) = \begin{cases} 1, & \text{如果 } f(x, y) > T, \\ 0, & \text{如果 } f(x, y) \le T. \end{cases}$$

如果“$T$”的值对于整个图像是固定的，则称为“全局阈值”。因此，阈值化可以被视为两级或一位量化。

在局部阈值化技术中，为通过划分整个图像获得的子图像选择唯一的阈值。在自适应阈值化中，必须为图像中的每个像素计算一个阈值。它是最简单的抖动算法，但会导致细节丢失和轮廓化。

###### 实验 1.28：使用阈值化的图像抖动

本实验的目的是使用阈值化技术执行图像抖动。使用 (1) OTSU 阈值算法和 (2) 任意阈值对输入灰度图像执行阈值化的 Python 代码如图 1.58 所示，相应的输出如图 1.59 所示。

```python
import cv2
import matplotlib.pyplot as plt
#步骤 1：读取图像
img=cv2.imread('cameraman.tif',0)
#步骤 2：使用 OTSU 算法进行阈值化
(thresh, im_bw) = cv2.threshold(img, 128, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
#步骤 3：任意阈值
arb_thresh=128
im1=img>arb_thresh
#步骤 3：显示结果
plt.figure(figsize=(8,6)),plt.subplot(1,3,1),plt.imshow(img,cmap='gray')
plt.title('原始图像'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),
plt.imshow(im_bw,cmap='gray'),plt.title('阈值化图像(OTSU)'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(im1,cmap='gray')
plt.title('任意阈值'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```
图 1.58 使用阈值化执行抖动的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_66_0.png)

图 1.59 阈值化图像的结果

## 推断

从图 1.58 中，可以观察到以下事实：

- 输入图像是灰度图像。灰度图像使用 (1) cv2 库中内置的“threshold”函数进行 OTSU 算法阈值化。
- 使用阈值“128”进行任意阈值化。8 位图像的灰度级范围为 0 到 255，选择中间值“128”作为任意阈值。

从图 1.59 中，可以得出以下推断：

- 输入图像被称为原始图像，它是一张灰度图像。
- 对输入图像应用了两种不同类型的阈值化。输入图像的 OTSU 阈值为 88，而任意阈值选择为 128。
- 两个阈值图像都是二值图像，取值为“0”或“1”。阈值化可以被视为一位量化器。

##### 1.9.2 随机抖动

在随机抖动中，每个像素值都与一个随机阈值进行比较，从而产生有噪声的图像。随机抖动不会产生图案化伪影。随机抖动可以被视为随机噪声二值化。随机抖动的缺点是噪声往往会淹没图像的细节。随机抖动基于这样一个事实：人眼对高频噪声的容忍度高于对轮廓或混叠的容忍度。

**实验 1.29：随机抖动**
本实验的目的是使用 Python 执行随机抖动。对输入“cameraman”图像执行随机抖动的 Python 代码如图 1.60a 所示，相应的输出如图 1.60b 所示。

```python
#随机抖动
import cv2
import numpy as np
import matplotlib.pyplot as plt
import random
#步骤 1：读取输入图像
img=cv2.imread('cameraman.tif',0)
[m,n]=img.shape
#步骤 2：执行随机抖动
bw=np.zeros((m,n))
for x in range(m):
    for y in range(n):
        if random.randrange(255)<img[x,y]:
            bw[x,y]=255
        else:
            bw[x,y]=0
#步骤 3：显示结果
plt.subplot(1,2,1),
plt.imshow(img,cmap='gray'),
plt.title('原始图像'),
plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),
plt.imshow(bw,cmap='gray'),
plt.title('随机抖动图像'),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_67_0.png)

(a) Python 代码

(b) 抖动输出

图 1.60 随机抖动：(a) Python 代码，(b) 抖动输出

###### 阈值化与随机抖动的比较

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import random

# Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)
[m, n] = img.shape

# Step 2: Thresholding of the image
(thresh, im_bw) = cv2.threshold(img, 128, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)

# Step 3: Performing random dithering
bw = np.zeros((m, n))
for x in range(m):
    for y in range(n):
        if random.randrange(255) < img[x, y]:
            bw[x, y] = 255
        else:
            bw[x, y] = 0

# Step 4: Displaying the result
plt.figure(figsize=(8, 6))
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 2)
plt.imshow(im_bw, cmap='gray')
plt.title('Thresholded image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 3)
plt.imshow(bw, cmap='gray')
plt.title('Random dithered image')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

图 1.61 阈值化与随机抖动的比较

## 推论

从本实验可以得出以下推论：

-   从图 1.60a 可以观察到，使用了“random”库中内置的“randrange()”函数来生成随机数。
-   从图 1.60b 可以观察到，随机抖动图像没有伪轮廓。

###### 实验 1.30：阈值化与随机抖动的比较

本实验的目标是比较阈值化与随机抖动。说明此任务的 Python 代码如图 1.61 所示，相应的输出如图 1.62 所示。

## 推论

从本实验可以得出以下推论：

-   图 1.62 显示了对灰度图像应用阈值化和随机抖动的结果。
-   阈值化图像是灰度级为“0”或“1”的二值图像。
-   随机抖动图像试图创造连续色调图像的错觉。

图 1.62 图 1.61 所示 Python 代码的结果

图 1.63 2 x 2 抖动模式

##### 1.9.3 有序抖动

在有序抖动中，将原始图像的块与称为抖动模式的二维阈值网格进行比较。原始块的每个元素根据抖动模式中相应的阈值进行量化。有序抖动使用固定模式。这意味着抖动矩阵中的值是固定的。对于图像中的每个像素，使用对应位置的模式值作为阈值。不同的模式可以产生不同的抖动效果。2 x 2 抖动矩阵产生 5 个灰度级，如图 1.63 所示。3 x 3 抖动矩阵呈现 10 个灰度级，如图 1.64 所示。一个“n x n”抖动矩阵呈现 n² + 1 个灰度级。

通过“Bayer”矩阵获得抖动模式，其递推关系为 $B_k = \begin{pmatrix} B_{k-1} & B_{k-1} + 2 \cdot 2^{-2k} \\ B_{k-1} + 3 \cdot 2^{-2k} & B_{k-1} + 1 \cdot 2^{-2k} \end{pmatrix}$，其中 $B_0 = (0)$。根据此关系，大小为 2 x 2 的 Bayer 矩阵为

$B_1 = \frac{1}{4} \begin{pmatrix} 0 & 2 \\ 3 & 1 \end{pmatrix}$

类似地，大小为 4 × 4 的 Bayer 矩阵为

###### 实验 1.31：绘制大小为 2 × 2、4 × 4、8 × 8 和 16 × 16 的 Bayer 矩阵

本实验的目的是使用 Python 绘制不同大小的 Bayer 矩阵。绘制不同维度 Bayer 矩阵的 Python 代码如图 1.65 所示，相应的输出如图 1.66 所示。

## 推论

-   Bayer 模式试图获得从黑到白的不同灰度阴影。

###### 灰度图像有序抖动的伪代码

有序抖动的伪代码如图 1.67 所示。令 f(x, y) 表示输入图像，g(x, y) 表示输出图像，D(x, y) 表示抖动矩阵。

###### 实验 1.32：灰度图像的有序抖动

本实验讨论了在 Python 环境中实现灰度图像的有序抖动。对输入灰度图像执行大小为 2 × 2 和 4 × 4 的 Bayer 模式有序抖动的 Python 代码如图 1.68 所示，相应的输出如图 1.69 所示。

## 推论

从本实验可以得出以下推论：

```python
# Plotting Bayer pattern
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Generation of Bayer matrix
def Bayer_matrix(n):
    if n == 1:
        return np.array([[0]])
    else:
        first = (n ** 2) * Bayer_matrix(int(n/2))
        second = (n ** 2) * Bayer_matrix(int(n/2)) + 2
        third = (n ** 2) * Bayer_matrix(int(n/2)) + 3
        fourth = (n ** 2) * Bayer_matrix(int(n/2)) + 1
        first_col = np.concatenate((first, third), axis=0)
        second_col = np.concatenate((second, fourth), axis=0)
        return (1/n**2) * np.concatenate((first_col, second_col), axis=1)

n = [2, 4, 8, 16]

# Step 2: Plotting the Bayer pattern
plt.figure(figsize=(8, 6))
for i in range(len(n)):
    dithermat = Bayer_matrix(n[i])
    plt.subplot(1, 4, i+1)
    plt.imshow(dithermat, cmap='gray')
    plt.xticks([])
    plt.yticks([])
    plt.title('Bayer matrix ({} x {})'.format(n[i], n[i]))
plt.tight_layout()
```

图 1.65 绘制 Bayer 模式的 Python 代码

图 1.66 不同维度 Bayer 矩阵的绘图

图 1.67 图像有序抖动的伪代码

```
for x=0 to x_max
    for y=0 to y_max
        i = x mod n
        j = y mod n
        if f(x,y) > D(i,j)
            g(x,y) = 1
        else
            g(x,y) = 0
        end
    end
end
```

-   有序抖动的输入图像是灰度图像。定义了两个大小为 2 × 2 和 4 × 4 的 Bayer 模式，以对输入灰度图像执行有序抖动。
-   有序抖动的结果如图 1.69 所示。随着 Bayer 模式尺寸的增加，输出图像看起来更像连续色调图像。

##### 1.9.4 误差扩散抖动

在误差扩散抖动中，量化误差被分散到相邻像素。误差被分散到右侧和下方的像素。这在图 1.70 中进行了说明。

在图 1.70 中，$C_j$ 表示“$j^{th}$”列，$R_j$ 和 $R_{j+1}$ 表示“$j^{th}$”和“$(j+1)^{th}$”行。在图 1.70 中，$\alpha$、$\beta$、$\gamma$ 和 $\delta$ 是误差扩散到相邻像素的权重。从图 1.70 可以观察到 $\alpha + \beta + \gamma + \delta = 1$。误差扩散的流行算法之一是“Floyd–Steinberg”算法。Floyd–Steinberg 算法的步骤如下：

1.  用零初始化输出图像矩阵。
2.  使用阈值“$T$”量化当前像素，并将结果放入输出矩阵。
3.  通过从灰度像素中减去二值像素来计算量化误差。

```python
# Ordered dithering of grayscale image
import numpy as np
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)

# Step 2: Defining the dither matrix
BP_2 = (1/4) * np.array([[0, 2], [3, 1]])
BP_4 = (1 / 16) * np.array([[0, 8, 2, 10], [12, 4, 14, 6], [3, 11, 1, 9], [15, 7, 13, 5]])

# Step 3: Obtaining the dither matrix
outputimg1 = np.array(img, dtype=float) / np.max(img)
outputimg2 = np.array(img, dtype=float) / np.max(img)

h1, w1 = outputimg1.shape
output1 = np.zeros([h1, w1], dtype=bool)
for j in range(h1):
    for i in range(w1):
        if outputimg1[j][i] < BP_2[j % 2][i % 2]:
            output1[j][i] = 0
        else:
            output1[j][i] = 1

h2, w2 = outputimg2.shape
output2 = np.zeros([h2, w2], dtype=bool)
for j in range(h2):
    for i in range(w2):
        if outputimg2[j][i] < BP_4[j % 4][i % 4]:
            output2[j][i] = 0
        else:
            output2[j][i] = 1

# Step 4: Plotting the result
plt.figure(figsize=(8, 6))
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 2)
plt.imshow(output1, cmap='gray')
plt.title('2 x 2 ordered dither')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 3)
plt.imshow(output2, cmap='gray')
plt.title('4 x 4 ordered dither')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

图 1.68 灰度图像的有序抖动

4.  将此误差的缩放版本添加到原始图像的“未来”像素。这表示为：

$$f(x+1,y)+=\frac{7}{16}\times\alpha$$

$$f(x-1,y-1)+=\frac{3}{16}\times\beta$$

##### 1.9.5 图像插值

插值是基于利用已知数据来估计未知点值的原理。广泛使用的插值技术有：(1) 最近邻插值，(2) 双线性插值，(3) 双三次插值，和 (4) 三次样条插值。每种插值方法都有其自身的优点和缺点。

##### 1.9.6 最近邻插值

在最近邻插值中，每个插值输出像素被赋予输入图像中最近采样点的值。最近邻插值技术的示意图如图 1.73 所示。

在图 1.73 中，输入图像是一个 2 × 2 的图像，通过将最近像素的值赋给新像素，被插值为 4 × 4 的输出图像。

最近邻插值非常简单，它使用最近邻的像素来填充插值点。最近邻插值方法易于实现。缺点是这种插值方法会导致块状或像素化的结果。图像的细节和平滑度在最近邻插值方法中会丢失。

##### 1.9.7 双线性插值

在双线性插值中，插值点由四个最近像素的加权平均值填充。该方法在水平和垂直方向上使用两次线性插值；因此，它被称为双线性插值技术。与使用最近邻插值获得的结果相比，双线性插值技术获得的结果更平滑。

##### 1.9.8 双三次插值

双三次插值使用三次多项式来插像素值。双三次插值是一种图像缩放方法，它使用最近的 16 个像素来计算新的像素值。该算法根据相邻像素与目标像素的距离分配不同的权重，使得较近的像素对插值的影响更大。与最近邻和双线性插值相比，该技术能产生更平滑、质量更高的结果。这是以执行数学计算的复杂性为代价实现的。

**实验 1.34：不同插值技术的实现**

本实验的目标是实现图像的最近邻、双线性和双三次插值。输入图像是一个 256 × 256 的摄影师图像。将其缩小到 20 × 20 以理解插值的影响。然后使用最近邻、双线性和双三次插值将缩小后的图像插值为 512 × 512 的图像。执行此任务的 Python 代码如图 1.74 所示，相应的输出如图 1.75 所示。

**推论**

从图 1.75 可以观察到以下几点：

- 输入图像是一个具有良好空间分辨率的 256 × 256 摄影师图像。将 256 × 256 的摄影师图像调整为 50 × 50 的调整后图像时，空间分辨率丢失，得到质量较差的图像。
- 将三种不同类型的插值（即最近邻、双线性和双三次插值技术）应用于该低质量图像，以获得 512 × 512 的图像。
- 可以观察到最近邻插值中存在像素化的结果。
- 与最近邻插值相比，双线性和双三次插值技术能产生更平滑的图像。

```python
#Image interpolation
import matplotlib.pyplot as plt
import cv2
#Step1: Reading the input image
img=cv2.imread('cameraman.tif',0)
#Step 2: Resizing the image
img1=cv2.resize(img,(50,50))
#Step 3: Interpolation techniques
#nearest neighbor interpolation
nn_image = cv2.resize(img1, (512, 512),interpolation=cv2.INTER_NEAREST)
#Bilinear interpolation
bilinear_image = cv2.resize(img1, (512, 512),interpolation=cv2.INTER_LINEAR)
#Bicubic interpolation
bicubic_image = cv2.resize(img1, (512, 512),interpolation=cv2.INTER_CUBIC)
#Step 4: Displaying the result
fig=plt.figure(figsize=(10,8)),plt.subplot(1, 4, 1),plt.imshow(img1,cmap='gray')
plt.title('Input Image {}'.format(img1.shape)),plt.axis('off'),plt.subplot(1, 4, 2),
plt.imshow(nn_image,cmap='gray'),plt.title('Nearest Neighbor {}'.format(nn_image.shape)),
plt.axis('off'),plt.subplot(1, 4, 3),plt.imshow(bilinear_image,cmap='gray')
plt.title('Bilinear {}'.format(bilinear_image.shape)),plt.axis('off')
plt.subplot(1, 4, 4),plt.imshow(bicubic_image,cmap='gray')
plt.title('Bicubic {}'.format(bicubic_image.shape)),plt.axis('off')
plt.tight_layout()
```

图 1.74 执行图像插值的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_78_0.png)

图 1.75 图像插值的结果

#### 1.10 测试图像模式的生成

本节涉及不同类型测试图像模式的生成。该模式包括不同的二维函数，如正弦光栅图案、梯度图像、区域板图像生成，以及几何形状，如线条、圆和同心圆。

**实验 1.35：生成一个 256 × 256 的黑色图像，中心（位于 128 × 128 位置）有一个白点。显示生成的图像及其第 128 行，并对观察到的结果进行评论**

执行此任务的 Python 代码如图 1.76a 所示，相应的输出如图 1.76b 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_74_0.png)

图 1.69 有序抖动的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_74_1.png)

图 1.70 误差扩散现象示意图

$$f(x, y-1) += \frac{5}{16} \times \gamma$$

$$f(x+1, y-1) += \frac{1}{16} \times \delta$$

设 $f(x, y)$ 表示当前像素，则 $f(x + 1, y)$ 表示 $f(x, y)$ 右侧的像素，而 $f(x - 1, y - 1)$ 表示 $f(x, y)$ 左下方的像素，$f(x, y - 1)$ 表示 $f(x, y)$ 下方的像素，$f(x + 1, y + 1)$ 表示 $f(x, y)$ 右下方的像素。

5.  继续处理下一个像素。

##### 实验 1.33：灰度图像的误差扩散抖动

本实验涉及灰度图像误差扩散抖动的实现。使用 Floyd–Steinberg 算法执行误差扩散抖动的 Python 代码如图 1.71 所示，相应的输出如图 1.72 所示。

## 推论

- 误差扩散抖动试图通过扩散误差来生成连续色调图像。

```python
#Error diffusion dithering
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('cameraman.tif',0)
img1= np.array(img, dtype=float) /np.max(img)
h, w = img1.shape
output = np.copy(img1) + np.random.random_sample([h, w])
#Step 2: Defining the weights
alpha,beta,theta,delta=7/16,3/16,5/16,1/16
#Step 3: Floyd-Steinberg algorithm
for j in range(h):
    for i in range(w):
        x = i if j % 2 == 0 else w - 1 - i
        original_pixel = output[j][x]
        new_pixel = round(original_pixel)
        output[j][x] = new_pixel
        error = original_pixel - new_pixel
        if j < h - 1 and 0 < x < w - 1 and j % 2 == 0:
            output[j][x + 1] += error * alpha
            output[j + 1][x - 1] += error * beta
            output[j + 1][x] += error * theta
            output[j + 1][x + 1] += error * delta
        if j < h - 1 and 0 < x < w - 1 and j % 2 == 1:
            output[j][x - 1] += error * alpha
            output[j + 1][x - 1] += error * beta
            output[j + 1][x] += error * theta
            output[j + 1][x - 1] += error * delta
output=(np.clip(output, 0, 1) * 255).astype(np.uint8)
#Step 3: Displaying the result
plt.figure(figsize=(8,6)),plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),
plt.title('Input image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),
plt.imshow(output,cmap='gray'),plt.title('Error diffusion dither'),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 1.71 执行误差扩散抖动的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_76_0.png)

图 1.72 图 1.71 所示 Python 代码的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_76_1.png)

图 1.73 最近邻插值

## 推断

-   从图 1.76a 可以观察到，在生成测试图像 1 时使用了内置库 “numpy” 和 “matplotlib”。
-   从图 1.76b 可以观察到黑色背景中心有一个白点。
-   通过可视化测试图像的第 128 行，可以推断该信号可以被视为二维单位样本序列 δ[n1, n2]。

##### 实验 1.36：在黑色背景上生成点序列

本实验旨在生成 256 × 256 图像中特定行的一系列点。生成黑色背景上点序列的 Python 代码如图 1.77a 所示，相应结果如图 1.77b 所示。

```python
#Test image1 - White dot in black background
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[128,128]=1
#Step 2: Visualizing the result
plt.subplot(2,1,1),plt.imshow(img,cmap='gray'),plt.axis('off'),
plt.title('2D impulse function'),plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of 2D impulse function')
plt.tight_layout()
```

(a) Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_79_0.png)

(b) 结果

图 1.76 生成测试图像 1 的 Python 代码：(a) Python 代码，(b) 结果

```python
#Test image2 - Sequence of white dots on black background
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[128,0:256:10]=255
#Step 2: Visualizing the result
fig = plt.figure(figsize=(6,6))
plt.subplot(2,1,1),plt.imshow(img,cmap='gray',vmin=0,vmax=1)
plt.title('2D impulse function'),plt.axis('off')
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of 2D impulse function')
plt.tight_layout()
```

(a) 生成黑色背景上一系列点的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_80_0.png)

(b) 图 1.77(a) 所示 Python 代码的结果

图 1.77 生成测试图像 2 的 Python 代码和结果：(a) 生成黑色背景上一系列点的 Python 代码，(b) 图 1.77(a) 所示 Python 代码的结果

## 推断

-   绘制一系列点图像的第 128 行时，可以观察到一系列脉冲，这被称为脉冲串或脉冲序列。

##### 实验 1.37：生成条纹图案

本实验的目的是在黑色背景上生成垂直条纹图案。执行此任务的 Python 代码如图 1.78a 所示，相应输出如图 1.78b 所示。

```python
#Generation of vertical stripe pattern
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([64,64])
m,n=img.shape
stripe_size=4;
for i in range(0,m):
    for j in range(0,n,2*stripe_size):
        img[i,j:j+stripe_size]=1
#Step 2: Visualizing the result
plt.subplot(2,1,1),plt.imshow(img,cmap='gray')
plt.title('Vertical Stripe Pattern'),plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img[4,:]),plt.title('4th row of test image')
plt.tight_layout()
```

(a) 生成垂直条纹图案的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_81_0.png)

(b) 垂直条纹图案及其第四行的轮廓

图 1.78 垂直条纹图案及其相应轮廓：(a) 生成垂直条纹图案的 Python 代码，(b) 垂直条纹图案及其第四行的轮廓

## 推断

-   生成的图像是 64 × 64 图像。垂直条纹图案图像第四行的图呈现出类似方波的图案。

## 1.10 测试图像图案的生成

```python
#Generation of 2D Gaussian function
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
x=np.linspace(-128,128,256)
y=x
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
sigma=10
img=np.exp(-D**2/(2*sigma**2))
#Step 2: Visualizing the result
fig = plt.figure(figsize=(5,5))
plt.subplot(2,1,1),plt.imshow(img,cmap='gray')
plt.title('2D Gaussian function'),plt.axis('off')
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of 2D Gaussian function')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_82_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_82_1.png)

(a) Python 代码 (b) 二维高斯函数及其第 128 行的图

图 1.79 二维高斯函数的生成：(a) Python 代码，(b) 二维高斯函数及其第 128 行的图

##### 实验 1.38：生成二维高斯平滑函数

本实验的目标是生成二维高斯函数。二维高斯函数的表达式为

$$f(x,y) = \frac{1}{2\pi\sigma^2} e^{-\frac{(x^2+y^2)}{2\sigma^2}}$$ (1.15)

生成二维高斯函数的 Python 代码如图 1.79a 所示，相应输出如图 1.79b 所示。

## 推断

-   二维高斯函数第 128 行的图呈现为高斯函数或正态曲线。该函数用于平滑输入图像，这被称为“高斯平滑”或“加权平均”。

##### 实验 1.39：生成二维高斯锐化函数

本实验的目标是生成二维高斯锐化函数。生成该函数的 Python 代码如图 1.80a 所示，相应输出如图 1.80b 所示。

## 推断

-   二维高斯锐化函数第 128 行的图被发现是高斯平滑函数的倒数。高斯锐化用于增强输入图像的精细细节。

```python
#Generation of 2D Gaussian sharpening function
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of the test image
x=np.linspace(-128,128,256)
y=x
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
sigma=10
img=np.exp(-sigma**2/(2*D**2))
#Step 2: Visualization of the result
fig = plt.figure(figsize=(5,5))
plt.subplot(2,1,1),plt.imshow(img,cmap='gray')
plt.title('2D Gaussian sharpening function')
plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of 2D Gaussian sharpening')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_83_0.png)

(a) Python 代码 (b) 高斯锐化函数及其第 128 行的图

图 1.80 二维高斯锐化函数的生成：(a) Python 代码，(b) 高斯锐化函数及其第 128 行的图

##### 实验 1.40：生成正弦光栅图案

本实验的目标是生成正弦光栅图案。正弦光栅图案的表达式为

$$f(m,n) = \sin\left(2\pi(f_x m + f_y n)\right)$$

在上述方程中，$f_x$ 和 $f_y$ 分别表示水平和垂直方向的频率。生成正弦光栅图案的 Python 代码如图 1.81a 所示，相应输出如图 1.81b 所示。

## 推断

-   图 1.81b 显示了水平和垂直频率固定为 5 个单位的正弦光栅图案。
-   生成图像第 128 行的图清楚地表明生成的图像是正弦信号。
-   波形从原点开始（因为 sin(0) = 0），并且可以在波形中观察到五个峰值，这表示生成图像的频率分量。

##### 实验 1.41：生成余弦光栅图案

本实验讨论通过将三角函数 “sin” 替换为 “cos” 来生成余弦光栅图案。将正弦函数修改为余弦函数的 Python 代码如图 1.82a 所示，相应输出如图 1.82b 所示。

## 1.10 测试图像图案的生成

```python
#Generation of the sinusoidal grating pattern
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of grating pattern
x=np.linspace(-128,128,256)
y=x
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
fx,fy=5,5
#Frequency along horizontal and vertical directions
img=np.sin(2*np.pi*(fx*X+fy*Y))
#Step 2: Visualizing the result
fig = plt.figure(figsize=(5,5))
plt.subplot(2,1,1),plt.imshow(img,cmap='gray')
plt.xticks([]),plt.yticks([])
plt.title('Sinusoidal Grating Pattern')
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of Grating Pattern')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_84_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_84_1.png)

(a) Python 代码 (b) 正弦光栅图案及其第 128 行的图

图 1.81 正弦光栅图案生成：(a) Python 代码，(b) 正弦光栅图案及其第 128 行的图

```python
#Generation of Cosine grating pattern
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of grating pattern
x=np.linspace(-128,128,256)
y=x
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
fx,fy=5,5
#Frequency along horizontal and vertical directions
img=np.cos(2*np.pi*(fx*X+fy*Y))
#Step 2: Visualizing the result
fig = plt.figure(figsize=(5,5))
plt.subplot(2,1,1),plt.imshow(img,cmap='gray')
plt.xticks([]),plt.yticks([])
plt.title('2D Cosine grating pattern')
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of Cosine grating pattern')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_84_2.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_84_3.png)

(a) Python 代码 (b) 使用余弦函数的光栅图案结果

图 1.82 余弦光栅图案生成：(a) Python 代码，(b) 使用余弦函数的光栅图案结果

###### 光栅图案的生成

```python
import numpy as np
import matplotlib.pyplot as plt
# 步骤 1：生成光栅图案
x = np.linspace(-128, 128, 256)
y = x
X, Y = np.meshgrid(x, y)
D = np.sqrt(X**2 + Y**2)
fx, fy = 1, 1
# 水平和垂直方向的频率
img = np.sin(2 * np.pi * (fx * X + fy * Y)**2)
# 步骤 2：可视化结果
fig = plt.figure(figsize=(5, 5))
plt.subplot(2, 1, 1), plt.imshow(img, cmap='gray')
plt.xticks([]), plt.yticks([])
plt.title('二维光栅图案')
plt.subplot(2, 1, 2), plt.plot(img[128, :])
plt.title('光栅图案的第128行')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_85_0.png)

(a) Python 代码 (b) 图 1.83(a) 所示的 Python 代码运行结果

图 1.83 二维光栅图案生成：(a) Python 代码，(b) 图 1.83(a) 所示的 Python 代码运行结果

## 推论

- 使用“余弦函数”生成的光栅图案从 −1 开始，而不是“0”。这意味着正弦和余弦函数随相位角变化。相位角代表波形的起始点。

####### 实验 1.42：形式为 sin(m, n)² 的二维光栅图案

本实验的目标是生成形式为 f(m, n) = sin (2π(f_x m + f_y n)²) 的信号。执行此任务的 Python 代码如图 1.83a 所示，相应的输出如图 1.83b 所示。

## 推论

- 信号 f(m, n) = sin (2π(f_x m + f_y n)²) 是一个非平稳信号，这意味着信号的频率随时间或空间变化。
- 观察光栅图案的第128行，可以观察到频率随时间变化。因此，该图像的特征是非平稳的。

##### 实验 1.43：二维“sinc”函数的生成

本实验的目标是生成形式为 f(m, n) = sinc(√(m² + n²)) 的信号。执行此任务的 Python 代码如图 1.84a 所示，相应的输出如图 1.84b 所示。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.cm as cm
x = np.linspace(-8, 8, 256)
y = x
X, Y = np.meshgrid(x, y)
D = np.sqrt(X**2 + Y**2)
f = np.sinc(D)
fig = plt.figure(figsize=(10, 8))
ax = plt.axes(projection='3d')
ax.plot_surface(X, Y, f, rstride=2, cstride=2, cmap=cm.seismic)
plt.title('二维 Sinc 函数')
plt.figure(), plt.plot(f[128, :])
plt.title('二维 Sinc 函数的第128行')
plt.tight_layout()
```

(a) 生成二维 Sinc 函数的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_86_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_86_1.png)

(b) 图 1.84(a) 所示的 Python 代码运行结果

图 1.84 二维“sinc”函数生成：(a) 生成二维“sinc”函数的 Python 代码，(b) 图 1.84(a) 所示的 Python 代码运行结果

## 推论

- 本实验使用 Python 和绘图器生成了二维 sinc 函数 $f(x,y) = sinc(\sqrt{x^2 + y^2})$。
- 观察二维 sinc 函数的第128行，可以观察到它是一个一维 sinc 函数。

##### 实验 1.44：波带板图像的生成

本实验的目标是生成波带板图像。波带板是一种径向对称的图案，中间频率低，边缘频率高。生成波带板图像的 Python 代码如图 1.85a 所示，相应的输出如图 1.85b 所示。

```python
# 生成波带板测试图像
import numpy as np
import matplotlib.pyplot as plt
# 步骤 1：生成图像
x = np.linspace(-128, 128, 256)
y = x
X, Y = np.meshgrid(x, y)
D = np.sqrt(X**2 + Y**2)
img = np.cos(256 * np.pi * (X**2 + Y**2))
# 步骤 2：可视化结果
fig = plt.figure(figsize=(5, 5))
plt.subplot(2, 1, 1), plt.imshow(img, cmap='gray')
plt.title('波带板测试图像'),
plt.xticks([]), plt.yticks([])
plt.subplot(2, 1, 2), plt.plot(img[4, :])
plt.title('波带板的第128行')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_87_0.png)

(a) Python 代码

(b) 波带板输出图像

图 1.85 波带板测试图像及其轮廓的生成：(a) Python 代码，(b) 波带板输出图像

## 推论

- 从图 1.85b 可以观察到，波带板是一个圆对称的衍射结构，包含广泛的空域频率。
- 波带板第128行的绘图揭示了它是一个非平稳信号，这意味着频率随时间或空间变化。

##### 实验 1.45：梯度图像的生成

本实验旨在生成一个 256 × 256 的梯度图像，其强度从黑色渐变到白色。执行此任务的 Python 代码如图 1.86a 所示，相应的输出如图 1.86b 所示。

## 推论

- 从图 1.86b 可以观察到，梯度图像的灰度级从黑色逐渐变化到白色。
- 梯度图像第128行的绘图揭示了图像的灰度值从 0 到 255 逐渐或线性变化。

##### 实验 1.46：生成呈现屋顶边缘的梯度图像

目标是生成一个梯度图像，其强度级别应从黑色渐变到白色，然后再从白色渐变到黑色。用于生成上述测试图案的 Python 代码如图 1.87a 所示，相应的结果如图 1.87b 所示。

1.10 测试图像图案的生成

67

```python
# 生成梯度图像
import numpy as np
import matplotlib.pyplot as plt
# 步骤 1：生成梯度图像
img = np.zeros([256, 256])
img[:, 0:256] = np.arange(0, 256)
# 步骤 2：可视化结果
fig = plt.figure(figsize=(5, 5))
plt.subplot(2, 1, 1),
plt.imshow(img, cmap='gray')
plt.title('梯度图像')
plt.xticks([]), plt.yticks([])
plt.subplot(2, 1, 2), plt.plot(img[128, :])
plt.title('梯度图像的第128行')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_88_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_88_1.png)

(a) Python 代码

(b) 梯度图像结果

图 1.86 梯度图像及其轮廓：(a) Python 代码，(b) 梯度图像结果

```python
# 生成具有屋顶边缘的梯度图像
import numpy as np
import matplotlib.pyplot as plt
# 步骤 1：生成测试图像
img = np.zeros([256, 256])
img[:, 0:128] = np.arange(0, 128)
img[:, 128:256] = np.arange(128, 0, -1)
# 步骤 2：显示输出
fig = plt.figure(figsize=(5, 5))
plt.subplot(2, 1, 1),
plt.imshow(img, cmap='gray')
plt.title('屋顶边缘梯度')
plt.xticks([]), plt.yticks([])
plt.subplot(2, 1, 2), plt.plot(img[128, :])
plt.title('屋顶边缘梯度的第128行')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_88_2.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_88_3.png)

(a) Python 代码

(b) 仿真结果

图 1.87 呈现屋顶边缘的梯度图像：(a) Python 代码，(b) 仿真结果

## 推论

- 从图 1.87b 可以观察到，生成的测试图像的强度从黑色渐变到白色，然后再从白色渐变到黑色。
- 生成的测试图像第128行的绘图显示，该测试图像呈现屋顶边缘。

```python
# 测试图像生成
import numpy as np
import matplotlib.pyplot as plt
# 步骤 1：生成测试图像
img = np.zeros([256, 256])
img[:, 0:128] = np.arange(128, 0, -1)
img[:, 128:256] = np.arange(0, 128)
# 步骤 2：显示输出
fig = plt.figure(figsize=(5, 5))
plt.subplot(2, 1, 1),
plt.imshow(img, cmap='gray')
plt.title('修改后的梯度')
plt.xticks([]), plt.yticks([])
plt.subplot(2, 1, 2), plt.plot(img[128, :])
plt.title('梯度的第128行')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_89_0.png)

**(a) Python 代码**

**(b) 结果**

图 1.88 修改后的梯度图像生成：(a) Python 代码，(b) 结果

##### 实验 1.47：倒置屋顶梯度图像

本实验的目标是生成一个梯度图像，其强度从白色渐变到黑色，然后再从黑色渐变到白色。生成该测试图像的 Python 代码如图 1.88a 所示，相应的输出如图 1.88b 所示。

## 推论

- 从图 1.88b 可以观察到，生成的测试图像的强度从白色渐变到黑色，然后再从黑色渐变到白色。
- 测试图像第128行的绘图揭示了边缘轮廓是一个倒置的屋顶。

##### 实验 1.48：生成边缘轮廓类似于“ReLU”激活函数的梯度图像。此处 ReLU 代表“修正线性单元”

本实验旨在生成一个测试图像，其边缘轮廓应类似于“ReLU”激活函数。这是通过生成一个 256 × 256 的图像来实现的，该图像在第128列之前灰度级为零。在第128列之后，灰度级应从黑色均匀变化到白色。执行此任务的 Python 代码如图 1.89a 所示，相应的结果如图 1.89b 所示。

## 推论

- 从图 1.89b 可以观察到，测试图像的灰度级在 0 到第128列之间为零。
- 在第128列之后，灰度级线性变化到值 255。测试图像第128行的绘图类似于“ReLU”激活函数。

#### 1.10 测试图像模式的生成

### 实验 1.49：生成轮廓类似于斜坡和阶跃函数的测试图像

本实验的目标是生成一个 256 × 256 的测试图像，其灰度值应沿列方向从 0 线性变化到 128。在第 128 列之后，灰度值应取最大值 255。执行此任务的 Python 代码如图 1.90a 所示，相应的输出如图 1.90b 所示。

```python
#Test image generation
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[:,0:128]=np.arange(0,128)
img[:,128:256]=255
#Step 2: Displaying the output
fig = plt.figure(figsize=(6,6))
plt.subplot(2,1,1),
plt.imshow(img,cmap='gray')
plt.title('Test image')
plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of test image')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_90_2.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_90_3.png)

(a) Python 代码

(b) 结果

图 1.90 斜坡加阶跃图像的生成：(a) Python 代码，(b) 结果

### 推论

- 从图 1.90b 可以观察到，测试图像的强度沿列方向从 0 线性变化到 128。
- 在第 128 列之后，灰度值取值为 255，这在 8 位图像的情况下可以视为饱和。

**任务：** 修改图 1.90a 所示的 Python 代码，使输出成为图 1.90b 所示输出的翻转版本。

### 实验 1.50：黑色背景上的白色方块

在本实验中，在黑色背景上生成一个白色方块。测试图像的大小为 256 × 256。执行此任务的 Python 代码如图 1.91a 所示，相应的输出如图 1.91b 所示。

```python
#White square on a black background
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[118:138,118:138]=255
#Step 2: Displaying the output
fig = plt.figure(figsize=(6,6))
plt.subplot(2,1,1),
plt.imshow(img,cmap='gray')
plt.title('White square')
plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of test image')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_91_0.png)

(a) Python 代码

(b) 仿真输出

**图 1.91** 黑色背景上白色方块的生成：(a) Python 代码，(b) 仿真输出

### 推论

- 从图 1.91b 可以观察到，测试图像是一个黑色背景上的方形图像。
- 生成的测试图像第 128 行的曲线类似于脉冲函数。由于长度和宽度相等，因此获得了方形图像。
- 如果高度和宽度不同，则会生成矩形图像。

### 实验 1.51：棋盘格模式的生成

本实验的目标是生成 16 × 16 的棋盘格模式图像。完成此任务的 Python 代码如图 1.92a 所示，相应的输出如图 1.92b 所示。

```python
#Generation of checkerboard pattern
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of checkerboard pattern
img=np.zeros([16,16])
m,n=img.shape
img1=np.zeros([m**2,n**2])
p,q=0,0
for i in range(0,m):
    for j in range(0,n):
        img1[p:p+m,q:q+n]=((-1)**(i+j))*np.ones([m,n])
        q=q+n;
        if q>=n**2:
            q=0
    p=p+m
#Step 2: Displaying the output
fig = plt.figure(figsize=(6,6))
plt.subplot(2,1,1),plt.imshow(img1,cmap='gray')
plt.title('Checkerboard Pattern')
plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img1[4,:])
plt.title('4th row of test image')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_92_0.png)

(a) Python 代码

(b) 输出

图 1.92 棋盘格模式的生成：(a) Python 代码，(b) 输出

### 推论

- 棋盘格模式测试图像的灰度块在黑色和白色之间交替变化。
- 棋盘格模式第四行的曲线揭示了生成图像的轮廓类似于方波函数。

### 另一种方法：使用两个向量外积的思想生成棋盘格图像

这里使用外积的概念来解释生成棋盘格模式的另一种方法。两个向量的外积产生一个矩阵，该矩阵可以可视化为图像。例如，考虑一个向量 "v"，其定义为 $v = [1, -1]$。该向量的外积由下式给出

$v \otimes v = \begin{bmatrix} 1 & -1 \end{bmatrix} [1 \quad -1]$ (1.17)

$v \otimes v = \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix}$ (1.18)

因此，两个向量的外积产生一个矩阵。这个思想被用来生成棋盘格模式。执行此任务的 Python 代码如图 1.93a 所示，相应的输出如图 1.93b 所示。

```python
#Generation of checkerboard image
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of checkerboard image
N=8
x=np.ones(N)
for i in range(N):
    x[i]=(-1)**i*x[i]
img=np.outer(x,x)
#Step 2: Displaying the result
plt.imshow(img,cmap='gray')
plt.title('Checkerboard image')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_93_0.png)

(a) Python 代码

(b) 仿真结果

图 1.93 棋盘格图像的生成：(a) Python 代码，(b) 仿真结果

### 实验 1.52：生成服从正态分布的随机噪声

本实验讨论使用 Python 生成服从正态分布的随机噪声。为了生成服从正态分布的随机噪声，均值和标准差分别选择为 0 和 25。执行此任务的 Python 代码如图 1.94a 所示，相应的输出如图 1.94b 所示。

```python
#Generation of random noise image
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of random noise
img=np.random.normal(0,25,(256,256))
#Step 2: Displaying the output
fig = plt.figure(figsize=(6,6))
plt.subplot(2,1,1),
plt.imshow(img,cmap='gray')
plt.title('Random noise Image')
plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of test image')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_93_1.png)

(a) Python 代码

(b) 仿真输出

图 1.94 随机噪声图像的生成：(a) Python 代码，(b) 仿真输出

### 推论

- 从图 1.94b 可以观察到，随机噪声表现出像素值的随机波动。
- 测试图像第 128 行的曲线揭示了该图像的轮廓类似于一维噪声信号。

### 实验 1.53：生成在灰度级上表现出阶跃状变化的测试图像

本实验的目标是生成一个 256 × 256 的图像，该图像沿列方向表现出灰度级的阶跃状变化。从第 0 列到第 128 列，像素值为 255，从第 128 列到第 256 列，灰度值为 0。执行此任务的 Python 代码如图 1.95a 所示，相应的结果如图 1.95b 所示。

```python
#Generation of test image
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[0:256,0:128]=255
#Step 2: Displaying the output
fig = plt.figure(figsize=(6,6))
plt.subplot(2,1,1),
plt.imshow(img,cmap='gray')
plt.title('Step like image')
plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.plot(img[128,:])
plt.title('128th row of test image')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_94_0.png)

(a) Python 代码

(b) 输出

图 1.95 阶跃状图像的生成：(a) Python 代码，(b) 输出

### 推论

- 从图 1.95b 可以观察到，测试图像沿列方向表现出灰度级的阶跃状变化。
- 测试图像第 128 行的曲线类似于阶跃函数。

### 实验 1.54：编写 Python 代码生成一个 256 × 256 的测试图像，使得位于主对角线上方的像素取值为“0”，位于主对角线下方的像素取值为“255”

执行上述任务的 Python 代码如图 1.96a 所示，相应的输出如图 1.96b 所示。

#### 1.10 测试图像模式的生成

##### 1.10.1 几何形状的生成

本节讨论生成具有不同几何形状的测试图像，例如直线、正方形、矩形、圆形、椭圆等。

**实验 1.55：生成具有不同线条的测试图像**

本实验的目标是在黑色背景上生成包含水平线、垂直线、对角线和组合线的测试图像。执行此任务的 Python 代码如图 1.97 所示，相应的输出如图 1.98 所示。

```python
#Generation of test image with lines
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of the different lines
img1=np.zeros([256,256])
img2=np.zeros([256,256])
img3=np.zeros([256,256])
img4=np.zeros([256,256])
img1[128,:]=1;#Horizontal line
img2[:,128]=1;#Vertical line
m,n=img3.shape;# Diagonal lines
for i in range(0,m):
    for j in range(0,n):
        if (i==j) | (i==256-j):
            img3[i,j]=1
img4=img1+img2+img3;# Combined
#Step 2: Displaying the result
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img1,cmap='gray',vmin=0,vmax=1)
plt.title('Horizontal line'),plt.axis('off'),plt.subplot(1,4,2)
plt.imshow(img2,cmap='gray',vmin=0,vmax=1),plt.title('Vertical line'),plt.axis('off')
plt.subplot(1,4,3),plt.imshow(img3,cmap='gray',vmin=0,vmax=1)
plt.title('Diagonal lines'),plt.axis('off'),plt.subplot(1,4,4)
plt.imshow(img4,cmap='gray',vmin=0,vmax=1)
plt.title('Combined lines'),plt.axis('off')
plt.tight_layout()
```

图 1.97 生成具有线条的测试图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_96_0.png)

图 1.98 具有线条的测试图像

**推论**

- 从图 1.98 可以观察到，图像在黑色背景上具有水平线、垂直线、对角线和组合线。

**实验 1.56：生成一组垂直线，使得线条之间的间距为 25 个单位**

生成一组垂直线且线条间距为 25 个单位的 Python 代码如图 1.99a 所示，相应的输出如图 1.99b 所示。

```python
#Generation of a set of vertical lines
import numpy as np
import matplotlib.pyplot as plt
img=np.zeros([255,255])
img[:,0:255:25]=255
plt.imshow(img,cmap='gray'),
plt.axis('off')
plt.title('Test image4'),
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_97_0.png)

**(a) Python 代码**

**(b) 结果**

**图 1.99** 生成一组垂直线的 Python 代码：(a) Python 代码，(b) 结果

**推论**

- 从图 1.99b 可以观察到，生成了一个大小为 255 × 255、黑色背景的图像，其中生成了线条间距为 25 个单位的垂直线。
- 线条总数为 10，可以通过观察结果进行验证。

**实验 1.57：生成一组垂直线和水平线，使得线条之间的间距为 25 个单位**

本实验使用 Python 讨论生成一组间距为 25 的垂直线和水平线。水平线和垂直线的交点将生成一个类似盒子的图案。生成类似盒子图案的 Python 代码如图 1.100a 所示，相应的输出如图 1.100b 所示。

```python
#Generation of the box-like pattern
import numpy as np
import matplotlib.pyplot as plt
img=np.zeros([256,256])
img[:,0:255:25]=255 #Set of vertical lines
img[0:255:25,:]=255 #Set of horizontal lines
plt.imshow(img,cmap='gray'),
plt.axis('off')
plt.title('Test image5'),
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_97_1.png)

**(a) Python 代码**

**(b) 结果**

**图 1.100** 生成盒子图案的 Python 代码：(a) Python 代码，(b) 结果

**推论**

- 从图 1.100b 可以观察到，有 100 个方形盒子。

**实验 1.58：在黑色背景上生成一个圆形图像。圆心位于 (128, 128)，半径为 40 个单位**

生成圆形图像的 Python 代码如图 1.101a 所示，相应的输出如图 1.101b 所示。

```python
#Test image - Circle image
import numpy as np
import matplotlib.pyplot as plt
img=np.zeros([256,256])
r=40 #Radius of the circle
for i in range(0,256):
    for j in range(0,256):
        if (i-128)**2 + (j-128)**2 < r**2:
            img[i,j]=255
plt.imshow(img,cmap='gray'),plt.axis('off')
plt.title('Test image 7')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_98_0.png)

(a) Python 代码

(b) 结果

图 1.101 生成圆形图像的 Python 代码：(a) Python 代码，(b) 结果

**推论**

- 从图 1.101a 可以观察到，使用了方程 $(x-a)^2 + (y-b)^2 = r^2$ 来生成圆形，其中 “a” 和 “b” 代表圆心。
- 在本实验中，圆心选择为 (128, 128)，半径选择为 40。

**实验 1.59：生成同心圆图像**

生成同心圆图像的 Python 代码如图 1.102a 所示，相应的输出如图 1.102b 所示。

```python
import numpy as np
import matplotlib.pyplot as plt
a = np.zeros([256,256]);
a[128,128]=255;
radii = [20,50,80,110]
for current_radius in radii:
    for i in range(256):
        for j in range(256):
            temp = np.sqrt(((i-128)**2 + (j-128)**2))
            if temp <current_radius and temp > (current_radius -1):
                a[i,j] = 255
plt.title("Concentric Circle"),plt.axis('off')
plt.imshow(a,cmap='gray'),plt.show()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_99_0.png)

(a) Python 代码

(b) 结果

图 1.102 生成同心圆图像的 Python 代码：(a) Python 代码，(b) 结果

**推论**

- 从图 1.102b 可以观察到，同心圆具有相同的圆心和不同的半径。

**实验 1.60：在黑色背景上生成椭圆图像。椭圆中心位于 (128, 128)，长轴长度为 200，短轴长度为 100**

中心位于 $(h,k)$ 的椭圆方程为

$\frac{(x-h)^2}{a^2} + \frac{(y-k)^2}{b^2} = 1$

(1.19)

在本实验中，“h” 和 “k” 的值指定为 (128, 128)。长轴长度为 2a，指定为 200，因此 a = 100。类似地，短轴长度为 2b，指定为 100，因此 b = 50。生成椭圆的 Python 代码如图 1.103a 所示，相应的输出如图 1.103b 所示。

```python
#Python code to generate an ellipse
import numpy as np
import matplotlib.pyplot as plt
img=np.zeros([256,256])
a=100    #Major axis
b=50     #Minor axis
for i in range(0,256):
    for j in range(0,256):
        d=(i-128)**2/(a**2)+(j-128)**2/(b**2)
        if d<1:
            img[i,j]=255
plt.imshow(img,cmap='gray'),plt.axis('off')
plt.title('Test image 8')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_99_1.png)

(a) Python 代码

(b) 结果

图 1.103 生成椭圆图像的 Python 代码：(a) Python 代码，(b) 结果

**推论**

- 从图 1.103b 可以推断出，生成的图像包含白色前景的椭圆形状。

#### 1.10 测试图像模式的生成

```python
#生成等边三角形
import numpy as np
import matplotlib.pyplot as plt
#步骤1：生成图像
center_x = 128
center_y = 128
side = 100
size = 256
img = np.zeros([size,size])
for i in range(side+2):
    img[center_x + i - side//2,center_y - int(i/1.7):
    center_y + int(i/1.7) ] = 255
#步骤2：显示结果
plt.imshow(img,cmap='gray',vmin = 0,vmax = 255)
plt.title('Equilateral triangle'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_100_0.png)

(a) Python代码

(b) 等边三角形输出

图 1.104 等边三角形的生成：(a) Python代码，(b) 等边三角形输出

任务：在图1.103a所示的Python程序中，交换“a”和“b”的值，即将长轴改为短轴，反之亦然，并获得结果。对观察到的结果进行评论。

###### 实验 1.61：等边三角形图像的生成

本实验的目标是生成等边三角形的图像。执行此任务的Python代码如图1.104a所示，相应的输出如图1.104b所示。

### 推论

- 从图1.104b可以观察到，生成的图像是等边三角形图像，因为所有边的长度都相等。

###### 实验 1.62：六边形图像的生成

本实验讨论使用Python生成六边形形状图像。用于生成六边形图像的Python代码如图1.105a所示，相应的输出如图1.105b所示。

### 推论

- 关于图1.105a，术语“apothem”指的是从正多边形中心到其任意一边的垂线。首先，使用公式计算六边形的边心距：边心距 = $\frac{\sqrt{3}}{2} \times \text{边长}$。
- 从图1.105b可以观察到，生成的形状是一个有六条边的六边形。

```python
#生成六边形图像
import numpy as np
import matplotlib.pyplot as plt
center_x = 128
center_y = 128
side = 50
apothem = int(np.sqrt(3)/2*side)
c = int((side**2 - apothem**2)**(1/2))
size = 256
img = np.zeros([size,size])
for i in range(apothem+1):
    img[center_x - i,center_y - side//2 - c + int(i/1.7):
    center_y + side//2 + c - int(i/1.7)] = 255
    img[center_x + i,center_y - side//2 - c + int(i/1.7):
    center_y + side//2 + c - int(i/1.7)] = 255
plt.imshow(img,cmap = 'gray',vmin = 0,vmax = 255)
plt.title('Hexagon'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_101_0.png)

**(a) Python代码**

**(b) 六边形形状输出**

**图 1.105** 六边形形状图像的生成：**(a)** Python代码，**(b)** 六边形形状输出

```python
import numpy as np
import matplotlib.pyplot as plt
center_x = 128
center_y = 128
size = 256
img = np.zeros([size,size])
#五边形的坐标
x = [center_x, center_x + 50, center_x + 31,
center_x - 31, center_x - 50, center_x]
y = [center_y - 60, center_y - 20, center_y + 50,
center_y + 50, center_y - 20, center_y - 60]
#填充五边形
plt.fill(x,y, 'w')
plt.imshow(img,cmap = 'gray',vmin = 0,vmax =
255)
plt.title('Pentagon'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_101_1.png)

**(a) Python代码**

**(b) 五边形形状输出**

**图 1.106** 五边形形状图像的生成：**(a)** Python代码，**(b)** 五边形形状输出

###### 实验 1.63：五边形图像的生成

本实验讨论使用Python生成五边形形状图像。生成五边形形状图像的Python代码如图1.106a所示，相应的输出如图1.106b所示。

### 推论

- 从图1.106b可以推断出，生成的图像是五边形形状，这通过边数为五且长度均匀得到证实。因此，输出图像是正五边形。

### 练习

1.  生成一个32 × 32大小的棋盘格图案图像，并编写Python代码计算该图像中黑色和白色像素的数量。
2.  编写Python代码读取输入图像并绘制图像的特定行。
3.  将输入图像读入变量`im`，沿y方向将图像尺寸减半并存储在变量`im1`中，沿x方向将图像尺寸减半并存储在变量`im2`中。绘制图像并打印输入和输出图像的尺寸。
4.  读取输入图像并尝试为输入图像添加边框。
5.  编写Python程序打乱输入图像中的所有像素。
6.  对输入图像执行均匀量化。现在向输入图像添加均匀随机噪声以获得噪声图像。对噪声图像执行均匀量化。比较无噪声图像和噪声图像的量化结果，并对观察到的输出进行评论。
7.  读取一张256 × 256、8位的“cameraman”图像。将图像分成四个象限。现在，通过交换象限获得结果图像，如下图所示：

![](img/f88e6a966edb922bd0b2ae87662c6c4b_102_0.png)

8.  生成一个32 × 32的图像，所有元素取值为255（即白色图像）。我们将此图像命名为f(m, n)。现在将f(m, n)的每个像素乘以(-1)^(m + n)以获得图像g[m, n]。这由g[m, n] = (-1)^(m + n)f[m, n]给出。g[m, n]的性质会是什么？对观察到的结果进行评论。
9.  图像以矩阵形式存储。如果“A”表示一个矩阵，那么(A^T)^T = A。对矩阵进行两次转置运算，结果仍是原矩阵。编写Python代码来说明这一性质。
10. 证明矩阵减法不满足交换律。如果“A”和“B”是两个矩阵，那么A - B ≠ B - A。

### 客观题

1.  假设灰度图像被读入变量“img”。那么，下图所示的内置函数将给出

```python
import cv2
img=cv2.imread('cameraman.tif',0)
print(img.shape[0])
```

- A. 图像的宽度
- B. 图像的高度
- C. 图像中的通道数
- D. 图像的灰度级分辨率

2.  一张256 × 256的灰度图像被读入变量“img”。执行以下Python代码后，“img1”的维度将是多少？

```python
import cv2
img=cv2.imread('cameraman.tif',0)
img1=img[::2,::2]
```

- A. 256 × 256
- B. 128 × 128
- C. 64 × 64
- D. 32 × 32

3.  如果变量“img”保存着256 × 256的灰度图像，那么用于提取图像第128行的命令是。

- A. img[128,:]
- B. img[:,128]
- C. img[128,128]
- D. img[127,:]

4.  如果变量“img”保存着256 × 256的灰度图像，执行以下Python代码段后，图像“img1”的维度是多少？

```python
import cv2
import numpy as np
img=cv2.imread('cameraman.tif',0)
h,w=img.shape[:2]
img1=np.zeros([2*h,2*w])
```

- A. 256 × 256
- B. 128 × 128
- C. 512 × 512
- D. 1024 × 1024

5.  如果变量“img”保存着一张灰度图像，那么访问图像“img”中最后一个元素的Python命令是。

- A. img[0,0]
- B. img[1]
- C. img[-1,-1]
- D. img[end,end]

6.  如果变量“img”保存着一张灰度图像，那么访问图像“img”中第一个元素的Python命令是

- A. img[0,0]
- B. img[1]
- C. img[-1,-1]
- D. img[end,end]

7.  如果变量“img”保存着一张8位灰度图像，执行下面所示的Python代码后，变量“img1”保存的是

```python
img1=img>128
```

- A. 8位灰度图像
- B. 16位灰度图像
- C. 4位灰度图像
- D. 2位二值图像。

8.  如果数据类型变量“img”保存着一张8位灰度图像，其类型为“uint8”，执行下面所示的Python代码后，变量“img1”的数据类型是

```python
img1=img>128
```

- A. uint8
- B. uint16
- C. float32
- D. Boolean

9.  执行下采样操作时产生混叠的原因是

- A. 采样在图像中引入了新的频率分量
- B. 采样导致低频噪声的增加
- C. 采样的高频分量表现为明显的低频分量。
- D. 采样导致剧烈的高频噪声。

## 10. “numpy”库中内置函数“transpose”的输入图像如下所示的摄像师图像。经过转置操作后，修改后的图像是

![](img/f88e6a966edb922bd0b2ae87662c6c4b_105_0.png)

A.

![](img/f88e6a966edb922bd0b2ae87662c6c4b_105_1.png)

B.

![](img/f88e6a966edb922bd0b2ae87662c6c4b_105_2.png)

C.

![](img/f88e6a966edb922bd0b2ae87662c6c4b_105_3.png)

D.

![](img/f88e6a966edb922bd0b2ae87662c6c4b_105_4.png)

## 11. 如果执行以下Python代码，输出图像将是什么？

```
import numpy as np
import matplotlib.pyplot as plt
img=np.zeros([256,256])
img[118:138,118:138]=255
plt.imshow(img,cmap='gray')
```

- A. 黑色背景上的白色水平线
- B. 黑色背景上的白色正方形
- C. 黑色背景上的白色三角形
- D. 黑色背景上的白色垂直线

## 12. 一个 $2 \times 2$ 的抖动矩阵表现出

- A. 4个灰度级
- B. 5个灰度级
- C. 6个灰度级
- D. 7个灰度级

## 13. 一个 $n \times n$ 的抖动矩阵表现出

- A. $n^2$ 个灰度级
- B. $n^2 + 1$ 个灰度级
- C. $n^2 - 1$ 个灰度级
- D. $\log(n^2)$ 个灰度级

## 14. 将灰度图像转换为二值图像的操作是

- A. 图像锐化
- B. 图像平滑
- C. 阈值处理
- D. 图像拼接

## 15. Floyd–Steinberg算法是以下哪一项的例子

- A. 平均抖动
- B. 随机抖动
- C. 有序抖动
- D. 误差扩散抖动

## 16. 一个8位图像将表现出

- A. 2个灰度级
- B. 8个灰度级
- C. 64个灰度级
- D. 256个灰度级

## 17. 在数字图像的平滑区域使用不足数量的灰度级将导致

- A. 图像锐化
- B. 图像平滑
- C. 图像中出现伪轮廓
- D. 图像的负片

## 18. 识别一元逻辑运算

- A. 与运算
- B. 或运算
- C. 异或运算
- D. 非运算

## 19. 假设变量“img”包含一个32 × 32的棋盘格图案。将图像“img”与其自身进行按位异或操作将导致

- A. 32 × 32的棋盘格图案
- B. 32 × 32的图像，所有像素值为“0”
- C. 32 × 32的图像，所有像素值为“255”
- D. 32 × 32的图像，所有像素值为‘128”。

## 20. 假设变量“img”包含一个彩色图像，那么Python命令 img[:,:,2] 提取的是

- A. 图像的蓝色分量
- B. 图像的绿色分量
- C. 图像的红色分量
- D. 图像的所有三个分量

## 21. 哪种操作常用于缓解混叠问题？

- A. 低通滤波
- B. 高通滤波
- C. 更好的聚焦
- D. 减去图像均值

## 22. 图像像素强度的离散化被称为

- A. 采样
- B. 量化
- C. 编码
- D. 插值

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | B | B | D | C | C | A | D | D | C | D |

| 题号 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | B | B | B | C | D | D | C | D | B | C | A | B |

### 实验前问题答案

1. 像素代表“图像元素”。它是数字图像的最小单位。每个像素由一个位置和一个值来表征。
2. 像素所取的值被称为灰度级。二值图像的值只能是“0”或“1”。一个8位灰度图像的值可以从0到255，其中“0”对应黑色，“255”对应白色。
3. 空间分辨率取决于构成数字图像的像素密度。空间分辨率指的是构建图像所使用的像素数量。
4. 灰度分辨率指的是灰度级中可分辨的最小变化。具有更高灰度分辨率的数字图像由更多数量的灰度阴影组成，并以更高的位深度显示，而灰度分辨率较低的图像则不然。
5. 将模拟图像转换为数字图像所涉及的步骤是（1）采样，（2）量化，和（3）编码。
6. 混叠是一种在图像欠采样时发生的不良效应。这里的欠采样指的是选择的采样率低于信号中最高频率的两倍。
7. 量化是将大量值映射到较小数量的值。由于此过程会丢失唯一性，因此量化被认为是不可逆的现象。
8. 亮度指的是图像的整体明暗程度。对比度定义为图像中暗区和亮区之间的强度级别分离。
9. 抖动是一种使具有有限数量灰度级的图像看起来像连续色调图像的过程。广义上，图像抖动可分为（1）平均抖动或阈值处理，（2）随机抖动，（3）有序抖动，和（4）误差扩散抖动。
10. 用于存储图像的流行图像文件格式包括（1）标签图像文件格式（TIFF），（2）联合图像专家小组（JPEG），（3）位图文件格式（BMP），（4）便携式网络图形（PNG），和（5）封装的PostScript（EPS）。

### 参考文献

1. Rafael C. Gonzalez and Richard E. Woods, “Digital Image Processing”, Pearson Education, 2018.
2. Alasdair McAndrew, “A Computational Introduction to Digital Image Processing”, Chapman and Hall, 2021.
3. S. Jayaraman, S. Esakkirajan and T. Veerakumar, “Digital Image Processing”, McGraw Hill, 2020.
4. Anil K. Jain, “Fundamentals of Digital Image Processing”, Pearson Education, 2015.
5. Manas Kamal Bhuyan, “Computer Vision and Image Processing”, CRC Press, 2019.

## 第2章
二维卷积与相关

### 学习目标

完成本章后，读者应能够

- 在空间域中执行两个矩阵之间的线性卷积
- 在变换域中执行线性卷积
- 理解卷积的性质和应用
- 在空间域和变换域中执行相关
- 理解卷积与相关之间的关系

### 本章路线图

本章讨论的概念以图2.1所示的路线图形式进行说明。

### 实验前问题

1. 计算两个矩阵之间的卷积涉及哪些数学运算？
2. 提及卷积运算满足的性质。
3. 在频域或变换域中，与卷积等效的操作是什么？
4. 白噪声的自相关函数是什么？
5. 提及卷积运算的一个应用。
6. 提及相关运算的一个应用。
7. 提及自相关函数的两个特征？
8. 卷积与相关运算之间的关系是什么？
9. 模板匹配的目标是什么？
10. 在变换域中执行卷积运算是可能的吗？

**补充信息** 在线版本包含补充材料，可在 https://doi.org/10.1007/978-981-96-6382-8_2 获取。

© 作者，根据与Springer Nature Singapore Pte Ltd.的独家许可，2025
S Esakkirajan 等，《Digital Image Processing》，https://doi.org/10.1007/978-981-96-6382-8_2

![](img/f88e6a966edb922bd0b2ae87662c6c4b_110_0.png)

图2.1 本章路线图

![](img/f88e6a966edb922bd0b2ae87662c6c4b_110_1.png)

图2.2 线性移不变系统

#### 2.1 二维卷积

如果一个系统满足线性和移不变性，那么该系统被称为线性移不变（LSI）系统。让我们考虑一个如图2.2所示的二维线性移不变系统（$h[m, n]$）。线性移不变系统的输入由 $x[m, n]$ 表示，系统的输出表示为 $y[m, n]$。该系统由脉冲响应 $h[m, n]$ 表征。

线性移不变系统的输入与输出之间的关系表示为

$$y[m,n] = x[m,n] * h[m,n] \quad (2.1)$$

其中“*”表示卷积运算。线性移不变系统完全由其脉冲响应表征。二维卷积运算的数学表达式由下式给出

$$y[m,n] = \sum_{k=0}^{M-1} \sum_{l=0}^{N-1} x[k,l] h[m-k, n-l] \quad (2.2)$$

其中 $M$ 和 $N$ 表示输入图像 $x[m, n]$ 的行数和列数。

#### 2.2 空间域中的二维卷积

本节讨论空间域中二维卷积的计算。为此，我们考虑一个输入信号 $x[m,n] = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ 和一个线性移不变系统 $h[m,n] = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$。两个输入 $x[m,n]$ 和 $h[m,n]$ 之间的二维卷积表达式为

$y[m,n] = x[m,n] * h[m,n]$

上述方程可以表示为

$y[m,n] = \sum_{k=0}^{M-1} \sum_{l=0}^{N-1} x[k,l] h[m-k, n-l]$ (2.3)

为了计算输出 $y[0, 0]$，在公式 (2.3) 中代入 $m = n = 0$，我们得到

$y[0,0] = \sum_{k=0}^{1} \sum_{l=0}^{1} x[k,l] h[-k, -l]$ (2.4)

为了计算输出 $y[0, 1]$，在公式 (2.3) 中代入 $m = 0$ 和 $n = 1$，我们得到

$y[0,1] = \sum_{k=0}^{1} \sum_{l=0}^{1} x[k,l] h[-k,1-l]$ (2.5)

为了计算输出 $y[0, 2]$，在公式 (2.3) 中代入 $m = 0$ 和 $n = 2$，我们得到

$y[0,2] = \sum_{k=0}^{1} \sum_{l=0}^{1} x[k,l] h[-k,2-l]$ (2.6)

观察公式 (2.4)、(2.5) 和 (2.6)，可以解释为：在执行两个输入 $x[m, n]$ 和 $h[m, n]$ 之间的二维卷积时，一个矩阵保持不变，而另一个矩阵被翻转并移位。这个思想被用于执行二维卷积运算。

**步骤 1：翻转第二个输入 $h[m, n]$ 以获得 $h[-m, -n]$。**

输入 $h[m, n]$ 由 $h[m,n] = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$ 给出。沿“m”轴翻转后，翻转后的矩阵为 $h[-m,n] = \begin{bmatrix} 6 & 5 \\ 8 & 7 \end{bmatrix}$。现在沿“n”轴翻转所得矩阵，得到 $h[-m,-n] = \begin{bmatrix} 8 & 7 \\ 6 & 5 \end{bmatrix}$。

**步骤 2：对输入 $x[m, n]$ 进行零填充**

对输入 $x[m, n]$ 进行零填充后，我们得到

$x[m,n] = \begin{bmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 2 & 0 \\ 0 & 3 & 4 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}$

可以观察到，一个 2 × 2 矩阵沿行和列进行零填充后，会得到一个 4 × 4 矩阵。

**步骤 3：计算输出 $y[0, 0]$ 的值**

计算输出 $y[0, 0]$ 的图解方式如下所示：

![](img/f88e6a966edb922bd0b2ae87662c6c4b_112_0.png)

通过将 $x[k, l]$ 与 $h[-k, -l]$ 进行逐元素相乘，得到输出 $y[0, 0]$ 的值为 $y[0, 0] = 5$。

**步骤 4：计算输出 $y[0, 1]$**

计算输出 $y[0, 1]$ 的图解方式如下所示：

![](img/f88e6a966edb922bd0b2ae87662c6c4b_113_0.png)

通过将 $x[k, l]$ 与 $h[-k, 1 - l]$ 进行逐元素相乘，得到输出 $y[0, 1]$ 的值为 $y[0, 1] = 16$。

**步骤 5：计算 $y[0, 2]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_113_1.png)

通过将 $x[k, l]$ 与 $h[-k, 2 - l]$ 进行逐元素相乘，得到输出 $y[0, 2]$ 的值为 $y[0, 2] = 12$。

**步骤 6：计算 $y[1, 0]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_113_2.png)

通过将 $x[k, l]$ 与 $h[1 - k, -l]$ 进行逐元素相乘，得到输出 $y[1, 0]$ 的值为 $y[1, 0] = 22$。

**步骤 7：计算 $y[1, 1]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_114_0.png)

通过将 $x[k, l]$ 与 $h[1 - k, 1 - l]$ 进行逐元素相乘，得到输出 $y[1, 1]$ 的值为 $y[1, 1] = 60$。

**步骤 8：计算 $y[1, 2]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_114_1.png)

通过将 $x[k, l]$ 与 $h[1 - k, 2 - l]$ 进行逐元素相乘，得到输出 $y[1, 2]$ 的值为 $y[1, 2] = 40$。

**步骤 9：计算 $y[2, 0]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_114_2.png)

通过将 $x[k, l]$ 与 $h[2 - k, -l]$ 进行逐元素相乘，得到输出 $y[2, 0]$ 的值为 $y[2, 0] = 21$。

**步骤 10：计算 $y[2, 1]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_115_0.png)

通过将 $x[k, l]$ 与 $h[2 - k, 1 - l]$ 进行逐元素相乘，得到输出 $y[2, 1]$ 的值为 $y[2, 1] = 52$。

**步骤 11：计算 $y[2, 2]$**

![](img/f88e6a966edb922bd0b2ae87662c6c4b_115_1.png)

通过将 $x[k, l]$ 与 $h[2 - k, 2 - l]$ 进行逐元素相乘，得到输出 $y[2, 2]$ 的值为 $y[2, 2] = 32$。

综合以上结果，可以写成

![](img/f88e6a966edb922bd0b2ae87662c6c4b_115_2.png)

**实验 2.1：二维卷积的计算**

本实验讨论使用 Python 实现二维卷积。执行矩阵 $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ 和 $\begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$ 之间二维卷积的 Python 代码如图 2.3a 所示，相应结果如图 2.3b 所示。

**推论**

使用“scipy”库中内置函数“convolve2d”获得的实验结果与理论结果一致。

```python
#二维卷积
import numpy as np
from scipy import signal
x=np.array([[1,2],[3,4]])
h=np.array([[5,6],[7,8]])
y=signal.convolve2d(x,h)
print('x:',x),print('h:',h)
print('y:',y)
```

```
x: [[1 2]
 [3 4]]
h: [[5 6]
 [7 8]]
y: [[ 5 16 12]
 [22 60 40]
 [21 52 32]]
```

(a) Python 代码

(b) 线性卷积结果

图 2.3 二维卷积的计算：(a) Python 代码，(b) 线性卷积结果

#### 2.3 卷积的重要性

卷积是一种可以应用于线性时不变/移不变系统的数学运算。卷积能够从输入信号中提取特征或信息。许多对输入信号的二维系统运算都可以通过二维卷积运算来计算。

##### 2.3.1 恒等系统

线性移不变系统的输入 ($x[m, n]$) 表示为 ($x[m, n]$)。系统的冲激响应为 $h[m,n] = \delta[m,n]$。系统的输出为

$y[m,n] = x[m,n] * h[m,n]$

二维线性移不变系统的冲激响应是一个二维冲激函数，表示为

$h[m,n] = \delta[m,n]$

将二维冲激函数代入系统输出方程，我们得到

$y[m,n] = x[m,n] * \delta[m,n]$

任何信号与冲激信号的卷积结果都是该信号本身，因此输出为

$y[m,n] = x[m,n]$

输出图像与输入图像相同。

###### 实验 2.2：恒等系统的实现

本实验涉及使用 Python 实现恒等系统。如果线性移不变系统的冲激响应为 $h[m, n] = \delta[m, n]$，则该系统充当恒等系统。恒等系统实现的 Python 代码如图 2.4 所示，相应输出如图 2.5 所示。

**推论**

在本实验中，输入信号 $x[m, n]$ 是一张摄影师图像，冲激响应是一个二维冲激函数。输出信号 $y[m, n]$ 是一张摄影师图像，与输入信号相同，如图 2.5 所示。因此，该操作被称为恒等操作，因为输出信号与输入信号相同。

图 2.4 恒等操作的 Python 代码

```python
#恒等操作
import cv2
import numpy as np
from scipy import signal
import matplotlib.pyplot as plt
x=cv2.imread('cameraman.tif',0)
kernel=np.zeros([3,3])
kernel[1,1]=1
y=signal.convolve2d(x,kernel,'same')
fig = plt.figure(figsize=(8,8))
plt.subplot(1,3,1),plt.imshow(x,cmap='gray')
plt.title('x[m,n]'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(kernel,cmap='gray')
plt.title('h[m,n]=$\delta[m,n]$'),plt.axis('off')
plt.subplot(1,3,3),plt.imshow(y,cmap='gray')
plt.title('y[m,n]'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_117_0.png)

##### 2.3.2 空间平移操作

输入图像的空间平移可以通过将输入图像与一个平移的二维脉冲函数进行卷积来实现。空间平移操作的数学表达式为

$$y[m,n] = x[m,n] * \delta[m - m_0, n]$$ (2.7)

上述表达式可简化为

$$y[m,n] = x[m - m_0, n]$$ (2.8)

类似地，

$$y[m,n] = x[m,n] * \delta[m, n - n_0] = x[m, n - n_0]$$ (2.9)

沿“m”和“n”两个方向的平移使用以下关系实现

$$y[m,n] = x[m,n] * \delta[m - m_0, n - n_0] = x[m - m_0, n - n_0]$$ (2.10)

###### 实验 2.3：空间平移操作的实现

本实验讨论如何使用 Python 在给定的输入图像上实现空间平移操作。输入图像的空间平移操作是通过与平移的二维脉冲函数进行卷积来执行的。图 2.6 展示了说明空间平移操作的 Python 代码，相应的输出结果如图 2.7 所示。

## 推论

从图 2.7 可以得出以下推论：

- $x[m, n]$ 表示输入信号，即“摄影师图像”。
- $y_1[m, n]$ 表示沿列方向的空间平移，通过将输入图像与 $\delta[m, n - n_0]$ 进行卷积得到。
- $y_2[m, n]$ 表示沿行方向的空间平移，通过将输入图像与 $\delta[m - m_0, n]$ 进行卷积得到。
- $y_3[m, n]$ 表示沿行和列两个方向的空间平移，通过将输入图像与 $\delta[m - m_0, n - n_0]$ 进行卷积得到。

##### 2.3.3 高斯平滑

高斯平滑是图像增强中的一项重要操作，其作用类似于低通滤波器。二维高斯函数的表达式为

```python
#空间平移操作
import cv2
import numpy as np
from scipy import signal
import matplotlib.pyplot as plt
#步骤 1：定义输入信号 x[m,n]
x=cv2.imread('cameraman.tif',0)
#步骤 2：定义空间平移核
kernel_1=np.zeros([20,20])
kernel_1[10,19]=1
kernel_2=np.zeros([20,20])
kernel_2[19,10]=1
kernel_3=np.zeros([20,20])
kernel_3[19,19]=1
#步骤 3：获取输出
y1=signal.convolve2d(x,kernel_1,'same')
y2=signal.convolve2d(x,kernel_2,'same')
y3=signal.convolve2d(x,kernel_3,'same')
# 步骤 4：显示结果
fig = plt.figure(figsize=(12,12))
plt.subplot(3,3,1),plt.imshow(x,cmap='gray')
plt.title('x[m,n]'),plt.axis('off')
plt.subplot(3,3,2),plt.imshow(kernel_1,cmap='gray')
plt.title('h[m,n]=$\delta[m,n-9]$'),plt.axis('off')
plt.subplot(3,3,3),plt.imshow(y1,cmap='gray')
plt.title('$y_1[m,n]$'),plt.axis('off')
plt.subplot(3,3,4),plt.imshow(x,cmap='gray')
plt.title('x[m,n]'),plt.axis('off')
plt.subplot(3,3,5),plt.imshow(kernel_2,cmap='gray')
plt.title('h[m,n]=$\delta[m-9,n]$'),plt.axis('off')
plt.subplot(3,3,6),plt.imshow(y2,cmap='gray')
plt.title('$y_2[m,n]$'),plt.axis('off')
plt.subplot(3,3,7),plt.imshow(x,cmap='gray')
plt.title('x[m,n]'),plt.axis('off')
plt.subplot(3,3,8),plt.imshow(kernel_3,cmap='gray')
plt.title('h[m,n]=$\delta[m-9,n-9]$'),plt.axis('off')
plt.subplot(3,3,9),plt.imshow(y3,cmap='gray')
plt.title('$y_3[m,n]$'),plt.axis('off')
plt.tight_layout()
```

图 2.6 通过卷积执行输入图像空间平移的 Python 代码

$$f[m,n] = \frac{1}{2\pi\sigma^2} e^{\frac{-(m^2+n^2)}{2\sigma^2}}$$

(2.11)

在上述表达式中，“$\sigma$”表示标准差。高斯核用于平滑输入信号。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_120_0.png)

图 2.7 空间平移操作的结果

###### 实验 2.4：使用二维卷积进行高斯平滑

本实验旨在使用二维卷积对输入图像执行高斯平滑操作。图 2.8 给出了执行输入信号高斯平滑的 Python 代码，相应的输出结果如图 2.9 所示。

## 推论

从图 2.9 可以得出以下推论：

- 高斯核根据公式 (2.11) 生成，方差选择为 5。
- 将二维高斯函数与输入图像进行卷积以获得输出图像。通过观察输入和输出图像，可以解释为输出图像是输入图像的模糊或平滑版本。
- 这种模糊效应用于最小化数字图像中加性噪声的影响。

```python
#高斯平滑
import numpy as np
import matplotlib.pyplot as plt
import cv2
from scipy import signal
#步骤 1：定义输入信号 x[m,n]
img_in=cv2.imread('cameraman.tif',0)
#步骤 2：生成二维高斯核
x=np.linspace(-10,10,20)
y=np.linspace(-10,10,20)
X,Y=np.meshgrid(x,y)
D0=3
kernel=(1/(2*np.pi*D0))*np.exp(-(X**2+Y**2)/(2*D0**2))
#步骤 3：获取输出图像
img_out=signal.convolve2d(img_in,kernel,'same')
#步骤 4：显示结果
plt.subplot(1,3,1),plt.imshow(img_in,cmap='gray')
plt.title('Input image'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(kernel,cmap='gray'),plt.axis('off')
plt.title('Gaussian kernel')
plt.subplot(1,3,3),plt.imshow(img_out,cmap='gray')
plt.title('Output image'),plt.axis('off')
plt.tight_layout()
```

图 2.8 执行高斯平滑的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_121_0.png)

图 2.9 高斯平滑的结果

##### 2.3.4 图像锐化

图像锐化可以通过对输入图像应用高通滤波器核来实现。图像锐化核用于提取输入图像中的边缘细节。用于从输入图像中提取边缘信息的核由下式给出

$$\begin{bmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{bmatrix}$$

```python
#图像锐化
import numpy as np
import matplotlib.pyplot as plt
import cv2
from scipy import signal
#步骤 1：定义输入信号 x[m,n]
img_in=cv2.imread('testimage_edge.jpg',0)
#步骤 2：定义核
kernel=np.array([[0,1,0],[1,-4,1],[0,1,0]])
#步骤 3：获取输出图像
img_out=signal.convolve2d(img_in,kernel,'same')
img_out = np.clip(img_out, 0, 255).astype(np.uint8)
#步骤 4：显示结果
fig = plt.figure(figsize=(8,8)),plt.subplot(1,3,1),plt.imshow(img_in,cmap='gray')
plt.title('Input image'),plt.axis('off'),plt.subplot(1,3,2),
plt.imshow(kernel,cmap='gray'),plt.title('Kernel'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,3),plt.imshow(img_out,cmap='gray'),
plt.title('Output image'),plt.axis('off')
plt.tight_layout()
```

**图 2.10** 增强输入图像边缘细节的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_122_0.png)

**图 2.11** 图像锐化的结果

###### 实验 2.5：图像锐化操作的实现

本实验涉及对输入图像执行图像锐化操作。图 2.10 给出了用于从输入图像中提取边缘信息的 Python 代码，相应的输出结果如图 2.11 所示。

## 推论

从图 2.11 可以观察到，输出图像中的边缘细节清晰可见。滤波器核提取了输入图像中的边缘细节。

```python
#方向滤波
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
import cv2
#步骤 1：读取输入图像
img=cv2.imread('X.png',0)
#步骤 2：生成方向核
k1=np.array([[0,0,0],[-0.5,1,-0.5],[0,0,0]]) #水平方向
k2=np.array([[0,-0.5,0],[0,1,0],[0,-0.5,0]]) #垂直方向
k3=np.array([[-0.5,0,0],[0,1,0],[0,0,-0.5]]) #对角线方向
k4=np.array([[0,0,-0.5],[0,1,0],[-0.5,0,0]]) #对角线方向
#步骤 3：执行卷积
img1=signal.convolve2d(img,k1,'same')
img1 = np.clip(img1, 0, 255).astype(np.uint8)
img2=signal.convolve2d(img,k2,'same')
img2 = np.clip(img2, 0, 255).astype(np.uint8)
img3=signal.convolve2d(img,k3,'same')
img3 = np.clip(img3, 0, 255).astype(np.uint8)
img4=signal.convolve2d(img,k4,'same')
img4 = np.clip(img4, 0, 255).astype(np.uint8)
#步骤 4：显示结果
fig = plt.figure(figsize=(10,6)),plt.subplot(3,4,2),plt.imshow(img,cmap='gray'),
plt.title('Input image'),plt.xticks([]),plt.yticks([])
plt.subplot(3,4,5),plt.imshow(k1,cmap='gray'),plt.title('Horizontal Kernel'),
plt.xticks([]),plt.yticks([]),plt.subplot(3,4,9),plt.imshow(img1,cmap='gray')
plt.title('Horizontal edge detection'),plt.xticks([]),plt.yticks([])
plt.subplot(3,4,6),plt.imshow(k2,cmap='gray'),plt.title('Vertical Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(3,4,10),plt.imshow(img2,cmap='gray')
plt.title('Vertical edge detection'),plt.xticks([]),plt.yticks([])
plt.subplot(3,4,7),plt.imshow(k3,cmap='gray'),plt.title('Diagonal Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(3,4,11),plt.imshow(img3,cmap='gray')
plt.xticks([]),plt.yticks([]),plt.title('Diagonal edge detection')
plt.subplot(3,4,8),plt.imshow(k4,cmap='gray'),plt.title('Diagonal Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(3,4,12),plt.imshow(img4,cmap='gray')
plt.xticks([]),plt.yticks([]),plt.title('Diagonal edge detection')
plt.tight_layout()
```

图 2.12 对输入图像执行方向滤波的 Python 代码

###### 实验 2.6：方向边缘检测

本实验涉及使用 Python 从输入图像中进行方向边缘检测。用于检测水平边缘的核为 $\begin{bmatrix} 0 & 0 & 0 \\ -0.5 & 1 & -0.5 \\ 0 & 0 & 0 \end{bmatrix}$，而用于检测垂直边缘的卷积核为 $\begin{bmatrix} 0 & -0.5 & 0 \\ 0 & 1 & 0 \\ 0 & -0.5 & 0 \end{bmatrix}$，而用于检测对角线边缘的卷积核分别为 $\begin{bmatrix} -0.5 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -0.5 \end{bmatrix}$ 和 $\begin{bmatrix} 0 & 0 & -0.5 \\ 0 & 1 & 0 \\ -0.5 & 0 & 0 \end{bmatrix}$。

图 2.12 展示了方向性卷积核对输入图像影响的 Python 代码，其对应的输出结果如图 2.13 所示。

## 推断

方向性滤波能够从输入图像中提取水平、垂直和对角线边缘信息。

###### 实验 2.7：两个阶跃信号的线性卷积

阶跃信号表现为从一个值突然变化到另一个值。就图像而言，阶跃图像是半黑半白的。黑色对应灰度级“0”，白色对应灰度级“1”，灰度级从 0 到 1 的突变被视为阶跃图像。本实验的目标是对两个灰度级呈现从“0 到 1”阶跃变化的图像进行线性卷积。执行此任务的 Python 代码如图 2.14 所示，其对应的输出结果如图 2.15 所示。

## 推断

从图 2.15 可以得出以下推断：

- 图像-1 和图像-2 的灰度级均呈现从黑到白的阶跃式变化。

```python
#两个阶跃信号的线性卷积
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
#步骤 1：生成输入图像
img1=np.ones([16,16])
img1[0:16,0:8]=0
img2=img1
#步骤 2：执行线性卷积
img_out=signal.convolve2d(img1,img2,'same')
#步骤 3：显示结果
plt.subplot(1,3,1),plt.imshow(img1,cmap='gray')
plt.title('Image-1'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,2),plt.imshow(img2,cmap='gray')
plt.title('Image-2'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,3),plt.imshow(img_out,cmap='gray')
plt.title('Linear convolution result'),plt.xticks([]),
plt.yticks([])
plt.tight_layout()
```

图 2.14 执行两个阶跃图像卷积的 Python 代码

图 2.15 线性卷积的结果

- 线性卷积的结果表现出灰度级从黑到白的缓慢变化。
- 输出图像的灰度级呈现斜坡式变化。
- 众所周知，两个阶跃信号的卷积会产生一个斜坡信号。在此情况下，图像-1 和图像-2 类似于两个阶跃信号；它们的线性卷积结果是一幅显示灰度级从黑到白呈斜坡式变化的图像。

###### 实验 2.8：两个高斯函数的卷积

本 Python 实验旨在证明两个高斯函数的卷积将产生另一个高斯函数。为此，生成了两个分别服从均值为零、方差为 10 和 20 的高斯分布的图像，作为图像-1 和图像-2。对这两个图像进行线性卷积，以验证输出图像是否为高斯分布。执行此任务的 Python 代码如图 2.16 所示，其对应的输出结果如图 2.17 所示。

## 推断

从本实验可以得出以下推断：

- 图像-1 是一个均值为零、方差 = 10 的高斯函数。
- 图像-2 是一个均值为零、方差 = 20 的高斯函数。
- 图像-1 与图像-2 的线性卷积产生了另一个高斯函数，这从结果图像的轮廓中可以明显看出。
- 此结果意味着两个高斯函数的卷积将产生另一个高斯函数。

```python
#两个高斯函数的线性卷积
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
#步骤 1：生成输入图像
x=np.linspace(-128,128,256)
y=x
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
sigma1,sigma2=10,20
img1=(1/(2*np.pi*sigma1))*np.exp((-D**2)/(2*sigma1**2))
img2=(1/(2*np.pi*sigma2))*np.exp((-D**2)/(2*sigma2**2))
#步骤 2：执行线性卷积
img_out=signal.convolve2d(img1,img2)
#步骤 3：显示结果
plt.subplot(2,3,1),plt.imshow(img1,cmap='gray'),plt.title('Image-1'),plt.axis('off')
plt.subplot(2,3,2),plt.imshow(img2,cmap='gray'),plt.title('Image-2'),plt.axis('off')
plt.subplot(2,3,3),plt.imshow(img_out,cmap='gray')
plt.title('Linear convolution result'),plt.axis('off'),plt.subplot(2,3,4),
plt.plot(img1[128,:]),plt.title('Profile of Image-1'),plt.subplot(2,3,5),
plt.plot(img2[128,:]),plt.title('Profile of Image-2'),plt.subplot(2,3,6),
plt.plot(img_out[256,:]),plt.title('Profile of output image')
plt.tight_layout()
```

图 2.16 执行两个高斯函数线性卷积的 Python 代码

图 2.17 两个高斯函数线性卷积的结果

#### 2.4 频域中的卷积

空域中的卷积等价于频域中的乘法。使用变换域（傅里叶域）计算线性卷积的流程图如图 2.18 所示。图中，$x[m, n]$ 和 $h[m, n]$ 代表两个输入矩阵。目标是计算这两个矩阵之间的线性卷积。为了执行给定两个矩阵之间的线性卷积，首先进行零填充以获得矩阵 $x_1[m, n]$ 和 $h_1[m, n]$。零填充后，对这两个矩阵进行傅里叶变换以获得 $X_1[k, l]$ 和 $H_1[k, l]$。然后，将两个矩阵相乘以获得 $Y_1[k, l]$。对 $Y_1[k, l]$ 进行逆傅里叶变换后，即得到线性卷积的结果 $y_1[m, n]$。

##### 实验 2.9：使用变换计算线性卷积

本实验的目标是在空域和频域中获得线性卷积的结果，并证明“空域中的卷积等价于变换域中的乘法”这一事实。为了说明这一点，定义了两个输入矩阵 $x[m, n]$ 和 $h[m, n]$，并使用“scipy”库中可用的“convolve2d”内置函数获得这两个矩阵之间的线性卷积。然后，通过首先对两个矩阵 $x[m, n]$ 和 $h[m, n]$ 进行零填充以分别获得 $x_1[m, n]$ 和 $h_1[m, n]$，在变换域中执行线性卷积。接着，获得零填充矩阵的傅里叶变换 $X_1[k, l]$ 和 $H_1[k, l]$。将矩阵 $X_1[k, l]$ 和 $H_1[k, l]$ 相乘以获得 $Y_1[k, l]$。对 $Y_1[k, l]$ 进行逆傅里叶变换后，即得到矩阵 $y_1[m, n]$。此过程的 Python 代码如图 2.19 所示，其对应的结果如图 2.20 所示。

## 推断

从图 2.20 可以观察到，空域和变换域中的线性卷积结果是相同的。这意味着“空域中的卷积等价于变换域中的乘法，反之亦然”。

```python
# 在变换域中计算线性卷积
import numpy as np
from scipy import signal
#步骤 1：定义输入矩阵
x=np.array([[1,2],[3,4]])
h=np.array([[5,6],[7,8]])
print('x:',x),print('h:',h)
#步骤 2：空域中的线性卷积
y=signal.convolve2d(x,h)
#步骤 3：输入矩阵的零填充
x1=np.pad(x, [(0, 1), (0, 1)], mode='constant')
h1=np.pad(h, [(0, 1), (0, 1)], mode='constant')
print('x after padding:',x1),print('h after padding:',h1)
#步骤 4：进行正向变换
X1=np.fft.fft2(x1)
H1=np.fft.fft2(h1)
#步骤 5：频谱相乘
Y1=np.multiply(X1,H1)
#步骤 6：进行逆傅里叶变换
y1=np.fft.ifft2(Y1)
#步骤 7：比较结果
print('Result of linear convolution in spatial domain:',y)
print("Result of linear convolution in transform domain:",np.abs(y1))
```

图 2.19 在变换域中执行线性卷积的 Python 代码

#### 2.5 相关

相关是一种数学运算，用于获得两个信号之间的相对相似性。相关包括两种类型：(1) 自相关和 (2) 互相关。如果寻找源自同一来源的两个信号之间的相对相似性，则称为自相关。另一方面，如果感兴趣的是寻找来自不同来源的两个信号之间的相对相似性，则称为互相关。两个信号 $f[m, n]$ 和 $g[m, n]$ 之间相关的数学表达式表示为

$$f[m,n] \star g[m,n] = \sum_{a}\sum_{b} f[a,b]g[m+a,n+b] \quad (2.12)$$

其中“$\star$”表示相关运算。从数学上讲，卷积和相关是相似的运算。卷积用于从输入图像中提取特征，而相关用于获得两个图像之间的相对相似性。相关用于模板匹配。

##### 2.5.1 空间域中的相关性

本节解释在空间域中计算输入信号 $f[m,n] = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ 的自相关。计算自相关的步骤如下：

**步骤 1：输入信号的零填充**
沿图像的行和列对输入图像进行零填充，如下所示：

$$\begin{bmatrix} 0 & 0 & 0 & 0 \\ 0 & 1 & 2 & 0 \\ 0 & 3 & 4 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

**步骤 2：确定输出 $r_{xx}[0, 0]$**

自相关函数的第一个值为 4。

**步骤 3：计算 $r_{xx}[0, 1]$**

自相关的第二个值为 11。

**步骤 4：计算 $r_{xx}[0, 2]$**

自相关的第二个值为 6。

**步骤 5：计算 $r_{xx}[1, 0]$**

自相关函数 $r_{xx}[1, 0]$ 的值为 14。

**步骤 6：计算 $r_{xx}[1, 1]$**

自相关函数 $r_{xx}[1, 1]$ 的值为 30。

**步骤 7：计算 $r_{xx}[1, 2]$**

自相关函数 $r_{xx}[1, 2]$ 的值为 14。

**步骤 8：计算 $r_{xx}[2, 0]$**

自相关函数 $r_{xx}[2, 0]$ 的值为 6。

**步骤 9：计算 $r_{xx}[2, 1]$**

自相关函数 $r_{xx}[2, 1]$ 的值为 11。

**步骤 10：计算 $r_{xx}[2, 2]$**

自相关函数 $r_{xx}[2, 2]$ 的值为 4。

结合步骤 2 到步骤 10 的结果，两个矩阵之间的自相关结果由下式给出

在上述表达式中，“$\cdot$”表示两个信号之间的相关性。在自相关输出中，原点位于矩阵的中心，对应于值 30。

###### 实验 2.10：二维自相关的计算

本实验讨论使用 Python 计算二维信号的二维自相关。可以使用“`scipy`”库中内置的“`correlated2d`”函数来执行两个矩阵之间的相关性。执行两个矩阵之间自相关的 Python 代码如图 2.21a 所示，相应结果如图 2.21b 所示。

### 推论

从自相关的结果中，可以观察到以下事实：

- 自相关函数表现出偶对称性。
- 自相关在零延迟处达到最大值，在本例中为“30”。
- 当两个信号完全匹配时，自相关获得最大值。因此，相关性可用于执行“模板匹配”。

##### 2.5.2 频率域中的相关性

在变换域（傅里叶域）中计算相关性的流程图如图 2.22 所示。图中，$x[m, n]$ 和 $h[m, n]$ 表示两个输入矩阵。目标是计算这两个矩阵之间的相关性。为了执行给定两个矩阵之间的相关性，将矩阵 $h[m, n]$ 折叠以获得 $h[-m, -n]$。然后首先进行零填充以获得矩阵 $x_1[m, n]$ 和 $h_1[m, n]$。零填充后，对这些矩阵进行傅里叶变换以获得 $X_1[k, l]$ 和 $H_1[k, l]$。然后，将两个矩阵相乘以获得 $Y_1[k, l]$。对 $Y_1[k, l]$ 进行逆傅里叶变换后，得到相关性结果 $y_1[m, n]$。

```python
# Computation of 2D Correlation
import numpy as np
from scipy import signal
x=np.array([[1,2],[3,4]])
y=signal.correlate2d(x,x)
print('Autocorrelation result:',y)
```

图 2.21 Python 代码及其自相关结果：(a) Python 代码，(b) 自相关结果

```python
#Correlation through transform domain
import numpy as np
from scipy import signal
#Step 1: Defining the input matrices
x=np.array([[1,2],[3,4]])
h=x
#Step 2: Flipping the matrix 'h'
h1=h[:,::-1] #Equivalent to fliplr
h2=h1[::-1,:]#Equivalent to flip ud
#Step 2: Linear correlation in spatial domain
y=signal.correlate2d(x,h)
#Step 3: Zero padding of the input matrices
x1=np.pad(x, [(0, 1), (0, 1)], mode='constant')
h1=np.pad(h2, [(0, 1), (0, 1)], mode='constant')
#Step 4: Taking Forward transform
X1=np.fft.fft2(x1)
H1=np.fft.fft2(h1)
#Step 5: Multiplication of the spectrum
Y1=np.multiply(X1,H1)
#Step 6: Taking Inverse Fourier transform
y1=np.fft.ifft2(Y1)
#Step 7: Comparing the result
print('Result of correlation in Spatial domain:',y)
print('Result of correlation in Transform domain:',np.abs(y1))
```

```
Result of correlation in spatial
domain: [[ 4 11  6]
 [14 30 14]
 [ 6 11  4]]
Result of correlation in transform
domain: [[ 4. 11.  6.]
 [14. 30. 14.]
 [ 6. 11.  4.]]
```

图 2.23 Python 代码及其二维相关性结果：(a) Python 代码，(b) 结果

###### 实验 2.11：变换域中二维自相关的计算

本实验旨在使用傅里叶变换计算二维自相关。

为此，选择二维输入矩阵为 $x[m,n] = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$。使用傅里叶变换计算二维自相关的 Python 代码如图 2.23a 所示，其相应输出如图 2.23b 所示。

### 推论

从本实验可以得出以下推论：

- 从图 2.23a 可以观察到两个输入是相同的（$h = x$）。这里使用 fft.fft2 Python 命令计算输入矩阵（X1, H1）的傅里叶变换，并使用 (Y1 = np.multiply(X1,H1)) 将输出相乘。相乘的输出作为逆傅里叶变换 "np.fft.ifft2(Y1)" 的输入。
- 图 2.23b 显示变换域的输出与空间域方法的输出相似。由此可知，二维相关操作也可以通过变换域执行。

#### 2.6 卷积与相关性的关系

如果其中一个信号被折叠，则相关性可以用卷积来表示。两个一维信号 $x[n]$ 和 $y[n]$ 之间的相关性由下式给出

$r_{xy}(l) = x[n] * y[-n]$ (2.13)

同样的思想可以扩展到两个二维信号 $x[m, n]$ 和 $y[m, n]$ 的二维自相关，表示为

$r_{xy}(l,k) = x[m,n] * y[-m, -n]$ (2.14)

从上述关系可以推断，如果第二个序列或信号被折叠，则相关性可以用卷积来表示。

##### 实验 2.12：卷积与相关性的关系

本实验的目标是使用“scipy”库中可用的内置函数“convolve2d”执行矩阵之间的二维相关性。为了用卷积表示相关性，必须折叠第二个序列。使用“convolve2d”内置函数执行相关性的 Python 代码如图 2.24a 所示，相应输出如图 2.24b 所示。

```python
# Relation between correlation and
Convolution
import numpy as np
from scipy import signal
#Step 1: Defining the input matrices
x=np.array([[1,2],[3,4]])
h=x
#Step 2: Fold the second signal
h1=h[:,::-1] #Equivalent to fliplr
h2=h1[::-1,:]#Equivalent to flip ud
#Step 2: Linear convolution
y=signal.convolve2d(x,h2)
#Step 3: Printing the result
print('Input x:',x),print('Input h:', h),
print('Flipped h:', h2)
print('Correlation using Convolution:', y)
```

```
Input x: [[1 2]
 [3 4]]
Input h: [[1 2]
 [3 4]]
Flipped h: [[4 3]
 [2 1]]
Correlation using Convolution: [[ 4 11  6]
 [14 30 14]
 [ 6 11  4]]
```

图 2.24 用卷积表示相关性的 Python 代码：(a) Python 代码，(b) 相关性结果

#### 2.7 自相关与互相关

自相关是寻找信号与其自身的相对相似性，而互相关是寻找两个不同信号之间的相对相似性。自相关是一个偶函数，而互相关则不是偶函数。

**实验 2.13：自相关与互相关的比较**
本实验揭示了自相关与互相关之间的区别。描述自相关和互相关输出的 Python 代码如图 2.25 所示，相应的输出如图 2.26 所示。在本实验中，生成了两个测试图像。“测试图像-1”在主对角线上方为白色，下方为黑色。“测试图像-2”在主对角线上方为黑色，下方为白色。首先，对“测试图像-1”与其自身进行自相关，然后对“测试图像-1”和“测试图像-2”进行互相关。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_137_0.png)

```python
#Autocorrelation and Cross-correlation
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal
#Step 1: Generation of test image
#Test image 1
x=np.zeros([32,32])
for i in range(0,32):
    for j in range(0,32):
        if(i<j):
            x[i,j]=255
#Test image 2
y=np.zeros([32,32])
for i in range(0,32):
    for j in range(0,32):
        if(i>j):
            y[i,j]=255
rxx=signal.correlate2d(x,x);#Step 2: Performing the autocorrelation
rxy=signal.correlate2d(x,y);#Step 3: Performing the cross correlation
fig = plt.figure(figsize=(6,6));#Step 4: Displaying the result
plt.subplot(2,2,1),plt.imshow(x,cmap='gray')
plt.title('Test Image-1'),plt.xticks([]),plt.yticks([])
plt.subplot(2,2,2),plt.imshow(y,cmap='gray')
plt.title('Test Image-2'),plt.xticks([]),plt.yticks([])
plt.subplot(2,2,3),plt.imshow(rxx,cmap='gray')
plt.title('Result of Autocorrelation'),plt.axis('off')
plt.subplot(2,2,4),plt.imshow(rxy,cmap='gray')
plt.title('Result of Cross correlation (Rxy)'),plt.axis('off')
plt.tight_layout()
```

图 2.25 执行自相关和互相关的 Python 代码

## 推论

从图 2.26 可以得出以下推论：

- 生成了两个测试图像“测试图像-1”和“测试图像-2”。
- 对“测试图像-1”与其自身进行了自相关。
- 对“测试图像-1”和“测试图像-2”进行了互相关。
- 自相关的结果表明自相关函数是一个偶函数。
- 互相关函数的结果表明互相关函数不是偶对称的。

#### 2.8 相关的应用

模板匹配是自相关函数的应用之一。模板本质上是一个子图像，包含希望在图像中找到的形状或对象。在输入图像中搜索模板的过程称为“模板匹配”。

图 2.27 有一个包含不同形状（如三角形、五边形、正方形和六边形）的源图像。模板本质上是一个子图像；在本例中，它是一个正方形。目标是找到模板在源图像中匹配的确切位置，这被称为模板匹配。该过程涉及将模板在源图像上移动，并记录发生匹配的位置。

设源图像表示为 $s[m, n]$，模板表示为 $t[m, n]$。目标是最小化能量，这将导致模板在源图像上匹配。要最小化的能量表示为

$$E[i,j] = \sum_{m}\sum_{n} (s[m,n] - t[m-i, n-j])^2 \quad (2.15)$$

上述方程可以展开为

$$E[i,j] = \sum_{m}\sum_{n} (s^2[m,n] + t^2[m-i, n-j] - 2s[m,n]t[m-i, n-j]) \quad (2.16)$$

最小化能量现在等价于最大化上述表达式中的项 $2s[m,n]t[m-i, n-j]$。表达式

$$R_{st}[i,j] = \sum_{m}\sum_{n} s[m,n]t[m-i, n-j] \quad (2.17)$$

上述表达式是源图像和模板之间的互相关。模板将在互相关值最大的位置与源图像匹配。如果模板匹配需要对亮度变化不敏感，则考虑归一化互相关。归一化互相关的表达式由下式给出

![](img/f88e6a966edb922bd0b2ae87662c6c4b_139_0.png)

$$N_{st}[i, j] = \frac{\sum_{m} \sum_{n} s[m, n] t[m-i, n-j]}{\sqrt{\sum_{m} \sum_{n} s^2[m, n]} \sqrt{\sum_{m} \sum_{n} t^2[m-i, n-j]}} \quad (2.18)$$

归一化互相关的值介于 $-1$ 和 $+1$ 之间。$+1$ 的互相关值表示模板和源图像完美匹配。

**实验 2.14：模板匹配**
本实验讨论使用 Python 进行模板匹配的过程。为此，输入图像包含从“A”到“Z”的字母。模板选择为其中一个字母。在我们的例子中，模板是字符“W”。模板匹配使用“cv2”库中内置的“matchTemplate”函数执行。执行此任务的 Python 代码如图 2.28 所示，相应的输出如图 2.29 所示。

```python
#Template matching
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Reading the input image and template
img = cv2.imread('A-Z.png',0)
template = cv2.imread('template.png',0)
#Displaying the input and template
plt.figure(1),plt.subplot(2,1,1),plt.imshow(img,cmap='gray')
plt.title('Test image'),plt.xticks([]),plt.yticks([])
plt.subplot(2,1,2),plt.imshow(template,cmap='gray')
plt.title('Template image'),plt.xticks([]),plt.yticks([])
#Step 2: Perform template matching
img_copy = img.copy()
res = cv2.matchTemplate(img, template,cv2.TM_CCORR_NORMED)
#Step 3: Bounding box for matched character
min_val, max_val, min_loc, max_loc = cv2.minMaxLoc(res)
top_left = max_loc
h,w=template.shape
bottom_right = (top_left[0] + w, top_left[1] + h)
cv2.rectangle(img, top_left, bottom_right, 0, 2)
plt.figure(2),plt.imshow(img, cmap="gray"),plt.xticks([]),plt.yticks([])
plt.title('Image after template matching'),
plt.tight_layout()
```

图 2.28 执行模板匹配的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_141_0.png)

## 推论

- 输入图像包含字母“A 到 Z”。模板图像是字母“W”。
- 目标是找到模板相对于输入测试图像匹配的位置。
- 边界框清楚地表明模板匹配已正确执行。

### 练习

1. 编写一个 Python 代码来绘制高斯核的 3D 图，并评论观察到的结果。
2. 编写一个 Python 代码来说明卷积运算满足交换律这一事实。
3. 编写一个 Python 代码来说明卷积运算满足结合律这一事实。
4. 编写一个 Python 代码来执行矩阵 $x = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$ 与其自身的自相关。显示自相关的结果并评论观察到的结果。
5. 编写一个 Python 代码来获得白噪声图像的自相关。

### 客观题

1. 陈述 1：卷积适用于线性时变系统
陈述 2：卷积适用于线性时不变系统
A. 陈述 1 和 2 都为真
B. 陈述 1 为真，陈述 2 为假
C. 陈述 1 为假，陈述 2 为真
D. 陈述 1 和 2 都为假

2. 卷积运算 $y[m,n] = x[m,n] * \delta[m,n]$ 的结果是
A. $y[m,n] = 0$
B. $y[m,n] = x[m,n]$
C. $y[m,n] = x[-m,n]$
D. $y[m,n] = x[m,-n]$

3. 空间域中的卷积等效于
A. 频域中的加法
B. 频域中的减法
C. 频域中的乘法
D. 频域中的除法

4. 自相关函数是
A. 偶函数
B. 奇函数
C. 要么是偶函数，要么是奇函数
D. 既不是偶函数也不是奇函数

5. 可用于模板匹配的操作是
A. 卷积
B. 相关
C. 谱估计
D. 反卷积

6. 陈述 1：自相关是偶函数
陈述 2：互相关是偶函数
A. 陈述 1 和 2 都为真
B. 陈述 1 为真，陈述 2 为假
C. 陈述 1 为假，陈述 2 为真
D. 陈述 1 和 2 都为假

7. 白噪声的自相关结果是
A. 冲激函数
B. 阶跃函数
C. Sinc 函数
D. 正弦函数

8. 断言：白噪声的自相关是冲激函数
原因：白噪声的连续样本是不相关的
A. 断言和原因都为真
B. 断言为真；原因为假
C. 断言为假；原因可能为真
D. 断言和原因都为假

9. 两个阶跃信号的线性卷积结果是
A. 阶跃信号
B. 斜坡信号
C. 冲激信号
D. Sinc信号

10. 两个高斯函数的线性卷积结果是
A. 阶跃函数
B. Sinc函数
C. 高斯函数
D. 冲激函数

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | C | B | C | A | B | B | A | A | B | C |

### 实验前问题答案

1.  计算两个矩阵之间的卷积涉及加法、乘法和移位等数学运算。
2.  卷积遵循 (1) 交换律 (2) 结合律，以及 (3) 分配律。
3.  空间域中的卷积等效于变换域中的乘法。
4.  白噪声的自相关结果是冲激函数，这意味着白噪声的连续样本是不相关的。
5.  卷积用于从信号或图像中提取信息。
6.  相关用于寻找两个信号之间的相对相似性。相关被用于模板匹配。
7.  自相关是寻找信号与其自身的相对相似性。自相关是偶函数。自相关函数在零延迟处取得最大值。
8.  相关本质上是两个信号之间的卷积，其中一个信号被折叠。
9.  模板匹配是一种在较大图像中搜索和定位模板图像的方法。互相关度量用于模板匹配过程。
10. 是的，时间域或空间域中的卷积等效于变换域中的乘法。

### 参考文献

1.  Jae S. Lim, “Two dimensional signal and image processing”, Prentice Hall, 1989.
2.  Don Dudgeon, and Russel M. Mersereau, “Multidimensional Digital Signal Processing”, Prentice Hall, 1984.
3.  S. Jayaraman, S. Esakkirajan, and T. Veerakumar, “Digital Image Processing”, McGraw Hill, 2020.
4.  John W. Woods, “Multidimensional Signal, Image and Video Processing and Coding”, Academic Press, 2006.
5.  Tamal Bose, “Digital Signal and Image Processing”, Wiley, 2010.

## 第3章
图像变换

![](img/f88e6a966edb922bd0b2ae87662c6c4b_145_0.png)

### 学习目标

阅读本章后，读者应熟悉以下概念：

- 傅里叶变换幅度和相位的重要性
- 变换的能量集中特性
- 二维离散傅里叶变换的性质
- 使用小波和小波包变换进行多方向图像分析
- 理解Radon变换和Hough变换的原理及应用

### 本章路线图

本章讨论的变换以图3.1所示的路线图形式给出。

根据基函数的性质，变换可大致分为具有正弦基函数的变换和具有非正弦基函数的变换。具有正弦基函数的变换示例有 (1) 傅里叶变换，其基函数是复指数函数；(2) 离散余弦变换，其基函数是余弦函数。Haar变换和Hadamard变换属于具有非正弦基函数的变换类别。能够对信号进行多分辨率分析的变换是“小波和小波包变换”。用信号的投影来表示信号的变换是Radon变换和Hough变换。Radon变换广泛应用于计算机断层扫描；Hough变换广泛用于检测图像中的直线和形状。

### 实验前问题

1.  提及图像变换的两个需求。
2.  傅里叶变换的基函数是什么？

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_3。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_146_0.png)

3.  你如何理解图像变换的能量集中特性？
4.  提及傅里叶变换在图像处理中的两个应用。
5.  提及图像变换的两个基本特性。
6.  哪种变换具有对图像进行多分辨率分析的能力？
7.  什么是图像的正弦图？
8.  提及Hough变换在图像处理中的一个应用。
9.  提及JPEG和JPEG 2000标准中采用的变换。
10. 提及函数被称为小波的条件。

#### 3.1 傅里叶变换

二维傅里叶变换有三种形式：(1) 连续空间连续频率傅里叶变换，(2) 离散空间连续频率傅里叶变换，以及 (3) 离散空间离散频率傅里叶变换。

##### 3.1.1 连续空间连续频率傅里叶变换

设 $f(x, y)$ 表示连续空间二维信号（图像），则连续空间信号的傅里叶变换是连续频率信号，表示为

$$F(k,l) = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y) e^{-j2\pi(xk+yl)} dxdy$$

逆傅里叶变换的表达式为

$$f(x,y) = \frac{1}{(2\pi)^2} \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(k,l) e^{j2\pi(xk+yl)} dkdl \quad (3.2)$$

傅里叶变换是一个复值函数，因此可以表示为

$$F(k,l) = R(k,l) + jI(k,l) \quad (3.3)$$

变换的幅度由下式给出

$$|F(k,l)| = \sqrt{R^2(k,l) + I^2(k,l)} \quad (3.4)$$

变换的相位由下式给出

$$\varphi(k,l) = \tan^{-1} \left[ \frac{I(k,l)}{R(k,l)} \right] \quad (3.5)$$

##### 3.1.2 离散空间连续频率傅里叶变换

离散空间连续频率二维傅里叶变换等效于一维信号的离散时间傅里叶变换（DTFT）。正变换的表达式为

$$F(k,l) = \sum_{m=0}^{N-1} \sum_{n=0}^{N-1} f(m,n) e^{-j\frac{2\pi}{N}(mk+nl)} \quad (3.6)$$

逆傅里叶变换的表达式为

$$f(m,n) = \frac{1}{(2\pi)^2} \int_{k=-\pi}^{\pi} \int_{l=-\pi}^{\pi} F(k,l) e^{j(mk+nl)} dkdl \quad (3.7)$$

##### 3.1.3 离散空间离散频率傅里叶变换

正向离散空间离散频率傅里叶变换的表达式为

$$F(k,l) = \sum_{m=0}^{N-1} \sum_{n=0}^{N-1} f(m,n) e^{-j\frac{2\pi}{N}(mk+nl)} \quad (3.8)$$

在上述表达式中，$f(m, n)$ 是一个 $N \times N$ 的图像，而 $F(k, l)$ 表示 $f(m, n)$ 的傅里叶变换。逆傅里叶变换的表达式为

$$f(m,n) = \frac{1}{N \times N} \sum_{k=0}^{N-1} \sum_{l=0}^{N-1} F(k,l) e^{j \frac{2\pi}{N} (mk+nl)} \quad (3.9)$$

从公式 (3.8) 和 (3.9) 可以观察到，傅里叶变换的基函数是复指数信号。根据傅里叶变换，信号可以表示为正弦波的加权和。

## **实验 3.1：$N = 4$ 时的DFT基**

傅里叶变换的基函数是复指数函数。绘制 $N = 4$ 时离散傅里叶变换（DFT）基的Python代码如图3.2所示，相应的输出如图3.3所示。

## **推论**

- 图3.2显示了用于绘制 $N = 4$ 时DFT基的Python代码。
- 从图3.3可以观察到，对于 $N = 4$，显示了16个块，作为16幅图像。

**任务：** 改变 $N$ 的值，并对观察到的DFT基进行评论。

```python
#DFT basis function
import numpy as np
from scipy.fft import fft
import matplotlib.pyplot as plt
N = int(input(Enter the N point DFT:))
dft_basis = np.zeros((N*N,N*N))
k = 0
for i in range(N):
    for j in range(N):
        g = np.zeros((N,N))
        g[i,j]=1
        dft_basis[k,:] = fft(fft(g.T,norm='ortho').T,norm='ortho').flatten()
        k+=1
dft_basis = dft_basis/np.max(np.absolute(dft_basis))
fig, axes = plt.subplots(N, N, figsize=(8, 8))
for idx, ax in enumerate(axes.flat):
    img = np.real(dft_basis[idx].reshape(N, N))
    ax.imshow(img, cmap='gray', interpolation='nearest', vmin=-1, vmax=1)
    ax.set_xticks([]),ax.set_yticks([])
    # Thin black border
    for spine in ax.spines.values():
        spine.set_edgecolor('black')
        spine.set_linewidth(0.5)
plt.subplots_adjust(wspace=0.05, hspace=0.05) # control spacing between images
plt.suptitle(f'2D {N}-point DFT Basis (Real Part))
plt.show()
```

**图 3.2** $N = 4$ 时的DFT基图像

###### 实验 3.2：基于傅里叶变换的幅度与相位进行图像重建

傅里叶变换本质上是复数运算。对图像进行傅里叶变换后，会得到两个信息：幅度和相位。本实验的目标是读取输入图像，并通过傅里叶变换获取其幅度和相位信息。然后利用这些信息重建图像。该过程如图 3.4 所示。

执行上述任务的 Python 代码如图 3.5 所示，相应的输出结果如图 3.6 所示。

## 推论

-   图 3.5 显示，使用了“numpy”库来计算傅里叶变换和逆傅里叶变换。
-   从图 3.6 可以观察到，重建的图像与输入图像相似。
-   因此，傅里叶变换是一种可逆变换。

```python
#Reading and displaying image
import cv2
import numpy as np
import matplotlib.pyplot as plt
img=cv2.imread('cameraman.tif',0);#Step 1:Read the input image
IMG=np.fft.fft2(img);#Step 2: Obtain the FT of the image
#Step 3: Extract the magnitude and phase information
magnitude=np.abs(IMG)
phase=np.angle(IMG)
#Step 4: Combine the magnitude and phase information
imgcom=np.multiply(magnitude,np.exp(1j*phase))
rimg=np.real(np.fft.ifft2(imgcom));#Step 5: Inverse FT
#Step 6: Display the result
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(rimg,cmap='gray'),plt.title('Reconstructed image'),plt.axis('off')
plt.tight_layout()
```

图 3.5 执行傅里叶分解与重建的 Python 代码

图 3.6 图 3.5 所示 Python 代码的运行结果

###### 实验 3.3：仅使用幅度、仅使用相位、同时使用幅度和相位进行图像重建

读取输入图像。对输入图像进行傅里叶变换。分别使用 (1) 仅幅度信息、(2) 仅相位信息、(3) 同时使用幅度和相位信息来重建图像。执行上述任务的 Python 代码如图 3.7 所示，相应的输出结果如图 3.8 所示。

## 推论

-   从图 3.8 可以理解幅度和相位信息的影响。
-   要实现完美重建，幅度和相位信息两者都必不可少。

```python
#Displaying original, Magnitude alone, Phase alone and combined image
import numpy as np
import cv2
import matplotlib.pyplot as plt
img=cv2.imread('cameraman.tif',0);#Step 1: Read the input image
#Step 2: Take the Fourier transform of the input image
IMG=np.fft.fft2(img)
#Step 3: Extract the magnitude and phase information
Mag=np.abs(IMG)
Ph=np.angle(IMG)
magimg=np.real(np.fft.ifft2(Mag));#Step 4: Magnitude alone reconstruction
#Step 5: Phase alone reconstruction
phimg = np.real(np.fft.ifft2(np.exp(1j*Ph)))
#Step 6: Combined magnitude and phase reconstruction
comimg=np.multiply(Mag,np.exp(1j*Ph))
comimg=np.real(np.fft.ifft2(comimg))
#Step 7: Displayin the results
fig=plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),
plt.title('Input image'),plt.axis('off'),plt.subplot(1,4,2),
plt.imshow(np.uint8(magimg),cmap='gray'),plt.title('Magnitude alone'),
plt.axis('off'),plt.subplot(1,4,3),plt.imshow(phimg,cmap='gray'),
plt.title('Phase alone'),plt.axis('off'),plt.subplot(1,4,4),
plt.imshow(comimg,cmap='gray'),plt.title('Mag. and Phase'),plt.axis('off')
plt.tight_layout()
```

图 3.7 执行仅幅度、仅相位以及组合图像重建的 Python 代码

###### 实验 3.4：相位互换

读取两张图像，分别为“摄影师”图像（图像-1）和“时钟”图像（图像-2）。提取两张图像的幅度和相位信息。将“摄影师”图像的相位信息与“时钟”图像的幅度信息组合。类似地，将“时钟”图像的相位信息与“摄影师”图像的幅度信息组合。这通常称为相位互换。相位互换后，对互换后的图像进行逆傅里叶变换，并对观察到的输出进行评论。
描述相位互换思想的框图如图 3.9 所示。

图 3.9 相位互换的框图表示

```python
#Phase interchange
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step1: Reading the two images
im1=cv2.imread('cameraman.tif')
im2=cv2.imread('rice.tif')
#Step 2: Extracting the magnitude and phase of image 1
IM1=np.fft.fft2(im1)
Mag_1=np.abs(IM1)
Ph_1=np.angle(IM1)
#Step 3: Extracting the magnitude and phase of image 2
IM2=np.fft.fft2(im2)
Mag_2=np.abs(IM2)
Ph_2=np.angle(IM2)
#Step 4: Phase interchange
rimg1=np.multiply(Mag_1,np.exp(1j*Ph_2))
rimg2=np.multiply(Mag_2,np.exp(1j*Ph_1))
#Step 5: Obtaining the Inverse Fourier transform
imgCombined1= np.real(np.fft.ifft2(rimg1))
imgCombined2= np.real(np.fft.ifft2(rimg2))
#Step 6: Plotting the result
fig=plt.figure(figsize=(9,6)),plt.subplot(1,4,1),plt.imshow(im1),plt.title('IM-1'),plt.axis('off')
plt.subplot(1,4,2),plt.imshow(im2),plt.title('IM-2'),plt.axis('off'),plt.subplot(1,4,3),
plt.imshow(imgCombined1/255),plt.title('IM1-phase interchange'),plt.axis('off'),plt.subplot(1,4,4),
plt.imshow(imgCombined2/255),plt.title('IM2-phase interchange'),plt.axis('off')
plt.tight_layout()
```

图 3.10 执行相位互换的 Python 代码

执行相位互换操作的 Python 代码如图 3.10 所示，相应的输出结果如图 3.11 所示。

## 推论

-   相位互换后，“摄影师”图像或多或少地类似于“时钟”图像，而“时钟”图像则类似于“摄影师”图像。
-   本实验说明了傅里叶变换相位的重要性。

图 3.11 相位互换操作的结果

```python
#Plotting the power spectra of the images
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step1: Reading the two images
im1=cv2.imread('cameraman.tif',0)
im2=cv2.imread('Clock.tiff',0)
#Step 2: Obtain the Fourier transform of the two images
IM1=np.fft.fft2(im1)
IM2=np.fft.fft2(im2)
#Step 3: Shift the DC frequency to the centre
IM1=np.fft.fftshift(IM1)
IM2=np.fft.fftshift(IM2)
#Step 4:Obtain the Power spectrum of the two images
PS1=20*np.log(np.abs(IM1))
PS2=20*np.log(np.abs(IM2))
#Step 5: Plotting the images and their power spectra
fig=plt.figure(figsize=(8,4)),plt.subplot(1,4,1),plt.imshow(im1,cmap='gray'),
plt.title('Cameraman image'),plt.axis('off'),plt.subplot(1,4,2),plt.imshow(PS1,cmap='gray'),
plt.title('Power spectrum'),plt.axis('off'),plt.subplot(1,4,3),plt.imshow(im2,cmap='gray'),
plt.title('Clock image'),plt.axis('off'),plt.subplot(1,4,4),plt.imshow(PS2,cmap='gray'),
plt.title('Power spectrum'),plt.axis('off'),plt.tight_layout()
```

图 3.12 获取图像功率谱的 Python 代码

###### 实验 3.5：输入图像的功率谱

设 $f[m, n]$ 表示摄影师图像。设 $F[k, l]$ 表示摄影师图像的傅里叶变换。则功率谱的表达式为 $20 \log_{10}|F[k, l]|$。获取摄影师和时钟图像功率谱的 Python 代码如图 3.12 所示，相应的输出结果如图 3.13 所示。

## 推论

摄影师图像和时钟图像的功率谱存在显著差异。因此，功率谱可以作为区分图像的特征之一。

图 3.13 摄影师和时钟图像的功率谱

```python
#Impact of zeroing specific rows in the centre-shifted spectrum
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step1: Reading the two images
im1=cv2.imread('cameraman.tif',0)
#Step 2: Obtain the spectrum of the image
IM1=np.fft.fft2(im1)
IM1=np.fft.fftshift(IM1)
#Step 3: Remove specific rows in the spectrum
rows_remove=[1,50,100,128]
fig = plt.figure(figsize=(12,8))
for i in range(len(rows_remove)):
    IM1[rows_remove[i]]=0
    #Step 4: Reconstruct the image
    RIMG1=np.fft.ifftshift(IM1)
    RIMG2=np.fft.ifft2(RIMG1)
    fig.add_subplot(1, 4,i+1),plt.imshow(np.real(RIMG2),cmap='gray'),
    plt.axis('off'),plt.title(f'Removed row in spectrum: {rows_remove[i]}')
plt.tight_layout()
```

图 3.14 修改傅里叶变换幅度的 Python 代码

###### 实验 3.6：修改傅里叶变换的幅度

读取摄影师图像。进行二维傅里叶变换。使用“fft-shift”将直流频率移至中心。在移位后的频谱中，将第“1、50、100 和 128”行的值设为零。然后进行逆傅里叶变换以获得重建图像。对获得的重建图像进行评论。

执行上述任务的 Python 代码如图 3.14 所示，相应的输出结果如图 3.15 所示。

## 推断

- 将第1、50和100行置零对重建图像的影响很小。
- 另一方面，移除第128行会导致图像质量显著下降。
- 直流分量值将位于像素位置 (128, 128) 附近。移除直流分量值将对重建图像质量产生显著影响。

###### 实验 3.7：多次进行傅里叶变换

读取时钟图像。进行四次傅里叶变换。显示进行两次和四次傅里叶变换的结果，并对观察到的结果进行评论。问题描述如图 3.16 所示。

执行上述任务的 Python 代码如图 3.17 所示，相应的输出如图 3.18 所示。

## 推断

- 傅里叶变换仅仅是一种旋转操作。
- 进行一次傅里叶变换相当于旋转 90°。
- 进行两次傅里叶变换相当于旋转 180°。
- 进行四次傅里叶变换相当于旋转 360°。

因此，进行四次傅里叶变换的结果与输入图像相似。如图 3.19 所示。

```python
#Taking FFT 4 times is equal to bringing the image back
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Read the input image
img=cv2.imread('cameraman.tif',0)
IMG1=np.fft.fft2(img);#FT once
IMG2=np.fft.fft2(IMG1);#FT twice
IMG3=np.fft.fft2(IMG2);#FT thrice
IMG4=np.fft.fft2(IMG3);#FT four times
#Displaying the results
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(np.real(IMG2),cmap='gray'),plt.title('FT twice'),plt.axis('off')
plt.subplot(1,3,3),plt.imshow(np.real(IMG4),cmap='gray'),plt.title('FT four times'),plt.axis('off')
plt.tight_layout()
```

图 3.17 获取傅里叶变换结果的 Python 代码

图 3.18 图 3.17 所示 Python 代码的结果

图 3.19 说明傅里叶变换是旋转操作的图示

#### 3.2 傅里叶变换的性质

本节讨论的傅里叶变换性质包括：(1) 线性性质，(2) 空间平移性质，(3) 尺度变换性质，(4) 旋转性质，(5) 频移性质，以及 (6) 卷积性质。

##### 3.2.1 线性性质

如果变换遵循叠加原理，则该变换是线性的。叠加原理涉及满足齐次性和可加性性质。设 $f_1[m, n]$ 和 $f_2[m, n]$ 表示两个矩阵或图像，它们对应的傅里叶变换分别表示为 $F_1[k, l]$ 和 $F_2[k, l]$。如果满足以下准则，则傅里叶变换是线性的：

$$FT\{af_1[m,n]+bf_2[m,n]\} = aF_1[k,l]+bF_2[k,l] \quad (3.10)$$

**实验 3.8：傅里叶变换的线性性质**
为验证线性性质，缩放因子分别选择为 $a = 1$ 和 $b = 2$。矩阵 $f_1[m, n]$ 和 $f_2[m, n]$ 分别选择为 $f_1[m,n] = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$ 和 $f_2[m,n] = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$。目标是验证公式 (3.10) 成立。执行此操作的 Python 代码如图 3.20a 所示，相应的输出如图 3.20b 所示。

**推断**
- 从图 3.20b 可以解释，傅里叶变换同时满足齐次性和可加性性质；因此，傅里叶变换是线性变换。

##### 3.2.2 空间平移性质

图像的空间平移会导致傅里叶域中的相位偏移。这表示为

$$2D\_DFT\{f[m-m_0,n]\} = e^{-j\frac{2\pi}{N}m_0k}F[k,l] \quad (3.11)$$

如果平移是沿着“$n$”方向，则空间平移性质表示为

```python
#Linearity property of Fourier Transform
import numpy as np
a,b=1,2
#Step 1: Defining the two matrices f1 and f2
f1=np.array([[1, 0],[0,1]])
f2=np.array([[1, 1],[1,1]])
#Step 2: Taking the Fourier transform
F1=np.fft.fft2(f1)
F2=np.fft.fft2(f2)
f3=a*f1+b*f2
F3=np.fft.fft2(f3)
F4=a*F1+b*F2
#Step 3: Verifying property
if np.array_equal(F3,F4):
    print('FT is linear')
else:
    print('FT is non-linear')
```

(a) Python 代码

(b) 结果

图 3.20 叠加原理的验证：(a) Python 代码，(b) 结果

$$2D\_DFT\{f[m, n-n_0]\} = e^{-j\frac{2\pi}{N}n_0l} F[k,l] \quad (3.12)$$

如果在空间域中同时沿着“m”和“n”轴进行平移，则表示为

$$2D\_DFT\{f[m-m_0, n-n_0]\} = e^{-j\frac{2\pi}{N}(m_0k+n_0l)} F[k,l] \quad (3.13)$$

从公式 (3.11)、(3.12) 和 (3.13) 可以观察到，空间平移的影响体现在频谱的相位偏移中。

###### 实验 3.9：空间平移导致相位偏移

本实验的目标是证明空间平移会导致相位偏移。生成两个图像“图像-1”和“图像-2”。两个图像都是黑色背景上的正方形图像。图像-1中正方形的位置与图像-2不同。换句话说，图像-2可以看作是图像-1的空间平移版本。然后获取两个图像的幅度谱和相位谱。执行此任务的 Python 代码如图 3.21 所示，相应的输出如图 3.22 所示。

## 推断

从实验 3.9 可以得出以下推断：

- 图像-2可以看作是图像-1的空间平移版本。
- 两个图像的幅度谱（在图 3.22 中标记为“M1”和“M2”）是相似的。

```python
#Spatial shift results in phase shift
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generating the images
img1=np.zeros([256,256])
img1[60:76,60:78]=255
img2=np.zeros([256,256])
img2[188:204,188:204]=255
IMG1=np.fft.fft2(img1)
M1=np.fft.fftshift(IMG1)
IMG2=np.fft.fft2(img2)
M2=np.fft.fftshift(IMG2)
A1=(np.angle(IMG1))
A2=(np.angle(IMG2))
fig=plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(img1,cmap='gray')
plt.title('Image-1'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,2),
plt.imshow(np.abs(M1),cmap='gray'),plt.title('M1'),plt.xticks([]),plt.yticks([])
plt.subplot(2,3,3),plt.imshow(np.unwrap(A1),cmap='gray'),plt.title('A1'),plt.xticks([]),
plt.yticks([]),plt.subplot(2,3,4),plt.imshow(img2,cmap='gray'),plt.title('Image-2'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,5),plt.imshow(np.abs(M2),cmap='gray')
plt.title('M2'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),
plt.imshow(np.unwrap(A2),cmap='gray'),plt.title('A2'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.21 说明空间平移导致相位偏移的 Python 代码

图 3.22 两个图像的幅度谱和相位谱

- 两个图像的相位谱是不同的。
- 本实验说明了空间平移导致相位偏移这一事实。

##### 3.2.3 傅里叶变换的尺度变换性质

如果 $F[k, l]$ 表示图像 $f[m, n]$ 的频谱，则缩放后的信号 $f[am, bn]$ 具有以下傅里叶变换：

$$2D\_DFT\{f[am,bn]\} = \frac{1}{|ab|} F\left[\frac{k}{a}, \frac{l}{b}\right] \quad (3.14)$$

公式 (3.14) 可以解释为“空间域的压缩等价于频率域的扩展，反之亦然”。

###### 实验 3.10：高斯函数的傅里叶变换

尺度变换性质可以通过对二维高斯函数进行傅里叶变换来说明。获取二维高斯函数频谱的 Python 代码讨论如下。

高斯函数的一般表达式为

$$f[m,n] = \frac{1}{2\pi\sigma_m\sigma_n} e^{-\frac{(m-\mu_m)^2}{2\sigma_m^2}} e^{-\frac{(n-\mu_n)^2}{2\sigma_n^2}} \quad (3.15)$$

上述表达式可以写为

$$f[m,n] = \frac{1}{2\pi\sigma_m\sigma_n} e^{-\left(\frac{(m-\mu_m)^2}{2\sigma_m^2} + \frac{(n-\mu_n)^2}{2\sigma_n^2}\right)} \quad (3.16)$$

如果 $\mu_m = \mu_n = 0$ 且 $\sigma_m = \sigma_n = \sigma$，上述表达式可以写为

$$f[m,n] = \frac{1}{2\pi\sigma^2} e^{-\left(\frac{(m)^2}{2\sigma^2} + \frac{(n)^2}{2\sigma^2}\right)} \quad (3.17)$$

上述方程可以简化为

$$f[m,n] = \frac{1}{2\pi\sigma^2} e^{-\left(\frac{m^2+n^2}{2\sigma^2}\right)} \quad (3.18)$$

本实验的目标是获取两个不同标准差值下的二维高斯函数的频谱。选择的值分别为 $\sigma = 2$ 和 $\sigma = 20$。即，两个具有不同值的高斯函数

##### 3.2.4 傅里叶变换的旋转性质

根据二维离散傅里叶变换的旋转性质，如果一幅图像旋转角度“θ”，那么其频谱也将旋转角度“θ”。

**实验 3.12：水平线和垂直线的傅里叶变换**

生成两幅包含水平线和垂直线的黑色背景图像。获取它们的幅度谱，并对观察到的结果进行评论。

将水平线和垂直线图像分别称为图像-1和图像-2，其对应的幅度谱分别为频谱-1和频谱-2。生成测试图像及其对应幅度谱的Python代码如图3.28所示，相应的输出如图3.29所示。

```
#水平线和垂直线的幅度谱
import numpy as np
import matplotlib.pyplot as plt
#步骤1：生成图像
img=np.zeros([256,256])
img_hline=np.copy(img)
img_hline[128,:]=255
img_vline=np.copy(img)
img_vline[:,128]=255
#步骤2：获取傅里叶变换
IMG_hline=np.fft.fftshift(np.fft.fft2(img_hline))
IMG_vline=np.fft.fftshift(np.fft.fft2(img_vline))
#步骤3：显示结果
plt.subplot(1,4,1),plt.imshow(img_hline,cmap='gray'),plt.title('图像-1'),plt.axis('off')
plt.subplot(1,4,2),plt.imshow(np.abs(IMG_hline),cmap='gray'),plt.title('频谱-1'),plt.axis('off')
plt.subplot(1,4,3),plt.imshow(img_vline,cmap='gray'),plt.title('图像-2'),plt.axis('off')
plt.subplot(1,4,4),plt.imshow(np.abs(IMG_vline),cmap='gray'),plt.title('频谱-2'),plt.axis('off')
plt.tight_layout()
```

图 3.28 获取水平线和垂直线幅度谱的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_164_0.png)

图 3.29 图3.28所示Python代码的输出结果

### 推论

从图3.29可以观察到以下几点：

- 水平线的幅度谱是一条垂直线。
- 垂直线的幅度谱是一条水平线。
- 在这里，垂直线可以看作是水平线旋转90°得到的。在本实验3.12中，图像-2是通过将图像-1旋转90°得到的。频谱-2是频谱-1旋转90°的版本。
- 图像旋转角度“θ”会导致频谱旋转角度“θ”。

**实验 3.13：傅里叶变换的旋转性质**

在本实验中，选择高斯函数来说明傅里叶变换的旋转性质，而不是水平线和垂直线。

高斯函数的一般表达式为

$$f[m,n] = \frac{1}{2\pi\sigma_m\sigma_n} e^{-\frac{(m-\mu_m)^2}{2\sigma_m^2}} e^{-\frac{(n-\mu_n)^2}{2\sigma_n^2}}$$ (3.19)

上述表达式可以写为

$$f[m,n] = \frac{1}{2\pi\sigma_m\sigma_n} e^{-\left(\frac{(m-\mu_m)^2}{2\sigma_m^2} + \frac{(n-\mu_n)^2}{2\sigma_n^2}\right)}$$ (3.20)

在本实验中，通过选择图像-1的$\sigma_m = 10$，$\sigma_n = 30$和图像-2的$\sigma_m = 30$，$\sigma_n = 10$，使得沿$x$和$y$方向的标准差值不同。两个测试图像的傅里叶变换分别获得为IMG1和IMG2。问题陈述以框图形式表示，如图3.30所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_165_0.png)

图 3.30 描述问题陈述的框图

实现上述任务的Python代码如图3.31所示，相应的输出如图3.32所示。

### 推论

- 本实验说明了一个事实：空间域中的每一个操作，在频谱域中都有一个对应的反应。图像-1沿$y$方向拉长，而其频谱（频谱-1）沿$x$方向拉长。另一方面，图像-2沿$x$方向拉长，而其频谱沿$y$方向拉长。
- 本实验也说明了一个事实：图像旋转角度“$\theta$”会导致频谱旋转角度“$\theta$”。

##### 3.2.5 傅里叶变换的频移性质

根据频移或调制性质，将图像$f[m, n]$乘以一个余弦信号会导致图像频谱的移位。

**实验 3.11：傅里叶变换的缩放性质**

生成以下测试图像。测试图像是一幅黑色图像，在位置(110, 110)和(120, 120)处有两个白点。获取该图像的傅里叶变换。

生成在空间位置(110, 110)和(120, 120)处有两个白点的暗图像频谱的Python代码如图3.26a所示，相应的输出如图3.26b所示。

```
#傅里叶变换的性质
import numpy as np
import matplotlib.pyplot as plt
#步骤1：生成测试图像
img=np.zeros([256,256])
img[110,110]=255
img[120,120]=255
#步骤2：测试图像的傅里叶变换
IMG=np.fft.fft2(img);
#步骤3：显示图像及其频谱
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),
plt.title('测试图像'),plt.axis('off'),
plt.subplot(1,2,2),
plt.imshow(np.abs(IMG),cmap='gray'),
plt.title('频谱'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_163_0.png)

(a) Python代码

(b) 结果

**图 3.26** 两个点的傅里叶变换及相应频谱：(a) Python代码，(b) 结果

现在增加两个点之间的间距。即，点应位于空间位置(110, 110)和(140, 140)。执行此任务的Python代码如图3.27a所示。这意味着在空间域发生了扩展。频域中扩展的影响可以通过观察输出来可视化，如图3.27b所示。

```
#傅里叶变换的性质
import numpy as np
import matplotlib.pyplot as plt
#步骤1：生成测试图像
img=np.zeros([256,256])
img[110,110]=255
img[140,140]=255
#步骤2：测试图像的傅里叶变换
IMG=np.fft.fft2(img);
#步骤3：显示图像及其频谱
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),
plt.title('测试图像'),plt.axis('off'),
plt.subplot(1,2,2),
plt.imshow(np.abs(IMG),cmap='gray'),
plt.title('频谱'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_163_1.png)

(a) Python代码

(b) 结果

**图 3.27** 增加图像中点之间的间距：(a) Python代码，(b) 结果

### 推论

从实验3.11可以得出以下推论：

- 如果点在空间域中紧密排列，则频谱线间距较宽。
- 如果点在空间域中分离良好（空间域中点之间的距离增加），则频谱线间距较近。
- 本实验说明了一个事实：“一个域中的压缩等价于另一个域中的扩展，反之亦然”。

**图 3.23** 问题陈述的框图

生成了标准差。然后获取生成的高斯函数的傅里叶变换。问题陈述如图3.23所示。实现此任务的Python代码如图3.24所示，相应的输出如图3.25所示。

```
#高斯函数的傅里叶变换
import numpy as np
import matplotlib.pyplot as plt
M=256
x=np.linspace(-M/2,M/2,M+1)
y=np.linspace(-M/2,M/2,M+1)
X,Y=np.meshgrid(x,y)
#步骤1：生成高斯函数
sigma1,sigma2=2,20
img1=1./(2.* np.pi *sigma1*sigma1)*np.exp(-((X)**2. / (2. * sigma1**2.) + (Y)**2. / (2.* sigma1**2.)))
img2=1./(2.* np.pi *sigma2*sigma2)*np.exp(-((X)**2. / (2. * sigma2**2.) + (Y)**2. / (2.* sigma2**2.)))
#步骤2：获取高斯函数的频谱
IMG1=np.fft.fft2(img1)
IMG1=np.fft.fftshift(IMG1)
IMG2=np.fft.fft2(img2)
IMG2=np.fft.fftshift(IMG2)
#步骤3：绘制结果
fig=plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img1,cmap='gray'),
plt.title('图像-1'),plt.axis('off'),plt.subplot(1,4,2),plt.imshow(np.abs(IMG1),cmap='gray'),
plt.title('频谱-1'),plt.axis('off'),plt.subplot(1,4,3),plt.imshow(img2,cmap='gray'),
plt.title('图像-2'),plt.axis('off'),plt.subplot(1,4,4),plt.imshow(np.abs(IMG2),cmap='gray'),
plt.title('频谱-2'),plt.axis('off'),plt.tight_layout()
```

图 3.24 高斯函数的傅里叶变换

![](img/f88e6a966edb922bd0b2ae87662c6c4b_162_0.png)

图 3.25 高斯函数及其频谱

### 推论

从图3.25可以得出以下推论：

- 高斯函数的傅里叶变换结果是另一个高斯函数。
- 空间域中的压缩导致频域中的扩展，反之亦然。

## 高斯函数的傅里叶变换

```python
import numpy as np
import matplotlib.pyplot as plt
M=256
x=np.linspace(-M/2,M/2,M+1)
y=np.linspace(-M/2,M/2,M+1)
X,Y=np.meshgrid(x,y)
#Step 1: Generation of the images
sigma_m1,sigma_n1,sigma_m2,sigma_n2=10,30,30,10
mean_m,mean_n=0,0
img1=1./(2.* np.pi *sigma_m1 * sigma_n1) * np.exp(-((X - mean_m)**2. / (2. * sigma_m1**2.) + (Y - mean_n)**2. / (2. * sigma_n1**2.)))
img2=1./(2.* np.pi *sigma_m2 * sigma_n2) * np.exp(-((X - mean_m)**2. / (2. * sigma_m2**2.) + (Y - mean_n)**2. / (2. * sigma_n2**2.)))
#Step 2: Obtaining the spectrum of the images
IMG1=np.fft.fft2(img1)
IMG1=np.fft.fftshift(IMG1)
IMG2=np.fft.fft2(img2)
IMG2=np.fft.fftshift(IMG2)
#Step 3: Plotting the results
plt.subplot(1,4,1),plt.imshow(img1,cmap='gray'),plt.title('Image-1'),plt.axis('off')
plt.subplot(1,4,2),plt.imshow(np.abs(IMG1),cmap='gray'),plt.title('Spectrum-1'),plt.axis('off')
plt.subplot(1,4,3),plt.imshow(img2,cmap='gray'),plt.title('Image-2'),plt.axis('off')
plt.subplot(1,4,4),plt.imshow(np.abs(IMG2),cmap='gray'),plt.title('Spectrum-2'),plt.axis('off')
plt.tight_layout()
```

图 3.31 获取两个高斯函数傅里叶变换的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_166_0.png)

图 3.32 高斯函数的傅里叶变换

###### 实验 3.14：离散傅里叶变换的频移特性

图 3.33 展示了说明傅里叶变换频移特性或调制特性的Python代码，相应的输出结果如图 3.34 所示。

Python实现的步骤如下：

步骤 1：生成测试图像。本例中，测试图像是黑色背景上的一个白色圆圈。圆的半径固定为50。

步骤 2：生成正弦信号。此处，信号沿x和y方向的频率均保持为15。

```python
#Frequency shift property of FT
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of image 1
img1=np.zeros([256,256])
R=50 #Radius
for i in range(0,256):
    for j in range(0,256):
        D=((i-128)**2 + (j-128)**2)**0.5
        if(D<=R):
            img1[i,j]=1/(np.pi*R**2)
#Step 2: Generation of sinusoidal grating pattern
x=np.arange(-.5,.5,1/256)
y=np.arange(-.5,.5,1/256)
X,Y=np.meshgrid(x,y)
fx,fy=15,15
img2=np.cos(2*np.pi*(fx*X+fy*Y))
#Step 3: Multiplying the image with sinusoidal signal
img3=np.multiply(img1,img2)
#Step 4: Obtaining the spectrum of the images
IM1=np.fft.fft2(img1)
IM2=np.fft.fft2(img2)
IM3=np.fft.fft2(img3)
#Step 5: Displaying the results
fig=plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(img1,cmap='gray'),
plt.title('Input image'),plt.axis('off'),plt.subplot(2,3,4),
plt.imshow(np.fft.fftshift(np.abs(IM1)),cmap='gray'),plt.title('Input image spectrum'),
plt.axis('off'),plt.subplot(2,3,2),plt.imshow(img2,cmap='gray')
plt.title('Sinusoidal image'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,5),
plt.imshow(np.fft.fftshift(np.abs(IM2)),cmap='gray'),plt.title('Spectrum of sinusoidal signal'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,3),plt.imshow(img3,cmap='gray')
plt.title('Modulated image'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),
plt.imshow(np.fft.fftshift(np.abs(IM3)),cmap='gray'),plt.title('Spectrum of modulated image'),
plt.axis('off'),plt.tight_layout()
```

图 3.33 说明傅里叶变换频移特性的Python代码

步骤 3：用正弦信号调制输入测试图像，得到调制后的图像。

步骤 4：获取输入图像、正弦图像和调制后图像的频谱。

步骤 5：使用子图处理结果显示。

## 推论

- 从图 3.34 可以观察到，调制图像的傅里叶变换幅度谱发生了频移。
- 因此，将一个信号与正弦信号相乘会导致调制信号频谱的频移。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_168_0.png)

图 3.34 图 3.33 所示Python代码的运行结果

##### 3.2.6 卷积特性

根据卷积特性，空间域中的卷积等效于频率域中的乘法。这可以表示为

$$f_1[m,n] * f_2[m,n] = F^{-1} \{F_1[k,l] \times F_2[k,l]\}$$ (3.21)

公式 (3.21) 以框图形式说明，如图 3.35 所示。在图 3.35 中，$f_1[m, n]$ 和 $f_2[m, n]$ 代表空间域中的两幅图像。

###### 实验 3.15：离散傅里叶变换的卷积特性

在本实验中，$f_1[m, n]$ 是黑色背景上的一个白色正方形，而 $f_2[m, n]$ 代表二维delta函数。众所周知，任何函数与delta函数的卷积都会得到该函数本身。因此，$f_1[m, n]$ 与 $f_2[m, n]$ 的卷积结果为 $f_3[m, n]$。根据卷积特性，$f_3[m, n] = f_4[m, n]$。说明卷积特性的Python代码如图 3.36 所示，相应的输出结果如图 3.37 所示。

### 推论

- 从图 3.37 可以看出，图像-1是黑色背景上的白色正方形，而图像-2是一个二维delta函数。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_169_0.png)

- 任何函数与二维delta函数的卷积都会得到该函数本身。这反映在卷积结果中。
- 二维delta函数的傅里叶变换结果是二维直流函数，这反映在结果中。
- 使用卷积得到的结果与两个图像频谱相乘后的逆傅里叶变换（IFT）结果相同。因此，空间域中的卷积等于频率域中的乘法。

#### 3.3 离散余弦变换

离散余弦变换（DCT）将有限数据点序列表示为不同频率余弦函数之和。DCT是一种实数变换。对图像进行DCT后，DCT系数始终是实数。存在快速算法来计算DCT，并且DCT具有良好的能量集中特性。由于这一特性，DCT被用于JPEG图像压缩标准。图像 $f[m, n]$ 的二维前向DCT表达式为

```python
# Convolution property of Fourier transform
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import convolve2d
#Step 1: Generation of images
img1=np.zeros([32,32])
img1[12:20,12:20]=255
img2=np.zeros([32,32])
img2[16,16]=255
#Step 2: Perform the Convolution
img3=convolve2d(img1,img2,mode='same')
#Step 3: Obtain the spectrum of the two images
IMG1=np.fft.fftshift(np.fft.fft2(img1))
IMG2=np.fft.fftshift(np.fft.fft2(img2))
IMG3=np.multiply(IMG1,IMG2); #Step 4: Multiply the spectrum
#Step 5: Take Inverse Transform
rimg=np.fft.fftshift(np.fft.ifft2(IMG3))
fig=plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(img1,cmap='gray')
plt.title('Image-1'),plt.axis('off'),plt.subplot(2,3,2),plt.imshow(img2,cmap='gray')
plt.title('Image-2'),plt.axis('off'),plt.subplot(2,3,3),plt.imshow(img3,cmap='gray')
plt.title('Result of Convolution'),plt.axis('off'),plt.subplot(2,3,4),
plt.imshow(np.abs(IMG1),cmap='gray'),plt.title('Spectrum on Image-1'),plt.axis('off')
plt.subplot(2,3,5),plt.imshow(np.abs(IMG2),cmap='binary'),plt.title('Spectrum on Image-2'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),plt.imshow(np.abs(rimg),cmap='gray')
plt.title('IFT of Spectrum Multiplication'),plt.axis('off')
plt.tight_layout()
```

图 3.36 说明卷积特性的Python代码

$$F[k,l] = \alpha[k]\alpha[l]\sum_{m=0}^{N-1}\sum_{n=0}^{N-1}f[m,n]\cos\left(\frac{[2m+1]\pi k}{2N}\right)\cos\left(\frac{[2n+1]\pi l}{2N}\right)$$ (3.22)

其中

$$\alpha[p] = \begin{cases} \sqrt{\frac{1}{N}}, & p=0, \\ \sqrt{\frac{2}{N}}, & 1 \le p \le N-1. \end{cases}$$ (3.23)

二维DCT的逆变换表达式为

$$f[m,n] = \sum_{k=0}^{N-1}\sum_{l=0}^{N-1}\alpha[k]\alpha[l]F[k,l]\cos\left(\frac{[2m+1]\pi k}{2N}\right)\cos\left(\frac{[2n+1]\pi l}{2N}\right)$$ (3.24)

##### 实验 3.16：绘制 N = 4 时的 DCT 基函数

绘制 N 点 DCT 基函数的 Python 代码如图 3.38 所示，相应的输出如图 3.39 所示。执行图 3.38 中给出的 Python 代码，并将 N 的值输入为 4。

## 推论

从本实验中可以观察到以下推论：

- N = 4 时的 DCT 基图像如图 3.39 所示。
- 左上角的基函数取一个常数值，这被称为直流系数。
- DCT 矩阵每一行中灰度级的变化被称为序列。
- 基函数在垂直和水平方向上都表现出频率的渐进增加。

##### 实验 3.17：DCT 的能量集中

生成一个 4 × 4 的棋盘格图案。这个棋盘格图案是输入图像。对该输入图像进行前向离散余弦变换，以获得 16 个 DCT 系数。将最大值的 DCT 系数置为零。之后，进行逆离散余弦变换，并对观察到的结果进行评论。
该任务涉及的步骤如图 3.40 所示。

```python
#Plotting the DCT basis function for N=4
import numpy as np
from scipy.fft import dct
import graphlearning as gl
N = int(input("Enter the N point DFT:"))
dct_basis = np.zeros((N*N,N*N))
k = 0
for i in range(N):
    for j in range(N):
        g = np.zeros((N,N))
        g[i,j]=1
        dct_basis[k,:] = dct(dct(g.T,norm='ortho').T,norm='ortho').flatten()
        k+=1
dct_basis = dct_basis/np.max(np.absolute(dct_basis))
gl.utils.image_grid(dct_basis,n_rows=N,n_cols=N,title='2D {} point DCT'.format(N))
```

图 3.38 绘制 $N = 4$ 时 DCT 基函数的 Python 代码

图 3.39 $N = 4$ 时的 DCT 基

3.3 离散余弦变换

153

```python
# Importance of DC coefficient in DCT
from scipy.fftpack import dct, idct
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of 4 x 4 checkerboard pattern
im=np.ones([4,4])
m,n=im.shape[:2]
for i in range(0,m):
    for j in range(0,n):
        im[i,j]=(-1)**(i+j)*im[i,j]
#Step 2: Taking the DCT of the image
IM=dct(dct(im.T,norm='ortho').T,norm='ortho')
#Step 3: Find the index corresponding to the maximum value
max_xy = np.where(IM == IM.max() )
#Step 4: Make the largest value coefficient to zero
IM[max_xy[0],max_xy[1]]=0
#Step 5: Taking IDCT of the image
im_r=idct(idct(IM.T,norm='ortho').T,norm='ortho')
#Step 6: Displaying the result
plt.subplot(1,2,1),plt.imshow(im,cmap='gray'),plt.title('Input image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(im_r,cmap='gray')
plt.title('Reconstructed image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.41 执行将最大 DCT 系数置零的 Python 代码

执行此任务的 Python 代码如图 3.41 所示，相应的输出如图 3.42 所示。

## 推论

- 输入图像是棋盘格图案。当将 DCT 系数的最大值置为零时，重建的图像与输入图像不同。

图 3.42 图 3.41 所示 Python 代码的结果

- 本实验说明 DCT 系数的值与信号中的能量有关。如果将最大值的 DCT 系数设置为零，则会丢失大部分信息。因此，重建的图像与输入图像不同。

##### 实验 3.18：从最少数量的 DCT 系数重建原始图像

生成一个 4 × 4 的棋盘格图案。这个棋盘格图案是输入图像。对该输入图像进行前向离散余弦变换，以获得 16 个 DCT 系数。将最小值的 DCT 系数置为零。之后，进行逆 DCT，并对观察到的结果进行评论。

对输入图像进行 DCT 并将输入图像的最小值 DCT 系数置为零，然后通过逆 DCT 获得重建图像的 Python 代码如图 3.43 所示，相应的输出如图 3.44 所示。

## 推论

- Python 代码生成棋盘格图案。然后对棋盘格图案进行 DCT 以获得 DCT 系数。
- 将最小值的 DCT 系数置为零。然后进行逆 DCT 以获得重建图像。
- 从图 3.44 可以解释，重建的图像与输入图像相似。最小值的 DCT 系数包含关于输入图像的较少信息；因此，将其置零不会影响图像的质量。

##### 实验 3.19：DCT 分块处理

生成一个 16 × 16 的棋盘格图案图像。将图像分成 8 × 8 的子块。对每个子块应用 DCT 以获得变换系数。使用相同的分块处理方法对每个块进行逆 DCT 以获得重建图像。对观察到的结果进行评论。

本实验涉及以下步骤：

步骤 1：生成测试图像。
步骤 2：将图像分成 8 × 8 的块，并对每个块应用 DCT。
步骤 3：对每个块应用逆 DCT 以获得重建图像。

执行此任务的 Python 代码如图 3.45 所示，相应的输出如图 3.46 所示。

## 推论

从图 3.46 可以得出以下推论：

- 输入图像是 16 × 16 的棋盘格图案图像。
- 图像被分成 8 × 8 的子块。通过将 16 × 16 的图像分成 8 × 8 的子块，可以得到 4 个子块。
- 对每个子块应用逆离散余弦变换（IDCT）以获得重建图像。

```python
# DCT block processing
import numpy as np
import matplotlib.pyplot as plt
from scipy.fftpack import dct,idct
from numpy import r_
#Step 1: Generation of test image
img=np.zeros([16,16])
img[1::2, ::2] = 1
img[::2, 1::2] = 1
imsize = img.shape
#Step 2: DCT for 8 x 8 subblock
IM = np.zeros(imsize)
for i in r_[:imsize[0]:8]:
    for j in r_[:imsize[1]:8]:
        IM[i:(i+8),j:(j+8)] = dct(dct(img[i:(i+8),j:(j+8)].T,norm='ortho').T,norm='ortho')
#Step 3: Reconstruction of the image from subblock
rimg=np.zeros(imsize)
for i in r_[:imsize[0]:8]:
    for j in r_[:imsize[1]:8]:
        rimg[i:(i+8),j:(j+8)] =idct(idct(IM[i:(i+8),j:(j+8)].T,norm='ortho').T,norm='ortho')
#Step 4: Displaying the result
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input Image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,2),plt.imshow(IM,cmap='gray'),plt.title('DCT coefficients'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(rimg,cmap='gray')
plt.title('Reconstructed image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.45 对输入图像执行分块处理的 Python 代码

#### 3.4 哈达玛变换

哈达玛变换将图像投影到一组方形函数上，以获得哈达玛系数。输入信号 $f[m, n]$ 的二维哈达玛变换表达式为

$$F[k,l] = \sum_{m=0}^{N-1} \sum_{n=0}^{N-1} f[m,n] (-1)^{\sum_{i=0}^{n-1} (b_i(m)b_i(k) + b_i(n)b_i(l))}$$

在上述表达式中，$b_i(m)$ 指的是“$m$”的二进制值中的“第 $i$ 位”。逆哈达玛变换的表达式为

$$f[m,n] = \frac{1}{N^2} \sum_{k=0}^{N-1} \sum_{l=0}^{N-1} F[k,l] (-1)^{\sum_{i=0}^{n-1} (b_i(m)b_i(k) + b_i(n)b_i(l))}$$

哈达玛变换矩阵可以使用以下关系构建

$$H_{2N} = \begin{bmatrix} H_N & H_N \\ H_N & -H_N \end{bmatrix}$$

如果 $H_2 = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$，那么矩阵 $H_4$ 可以使用上述关系构建为

$$H_4 = \begin{bmatrix} H_2 & H_2 \\ H_2 & -H_2 \end{bmatrix}$$

上述方程可以表示为

$$H_4 = \begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & -1 & 1 & -1 \\ 1 & 1 & -1 & -1 \\ 1 & -1 & -1 & 1 \end{bmatrix}$$

哈达玛矩阵满足以下关系：

$$H \times H^T = N \times I$$

在上述表达式中，“$I$”代表单位矩阵。

##### 实验 3.21：绘制哈达玛基函数

本实验的目标是绘制 $N = 2, 4, 8$ 和 16 的哈达玛矩阵。执行此操作的 Python 代码如图 3.49 所示，相应的输出如图 3.50 所示。

### 推论

- 哈达玛基图像的值为“+1”或“-1”，这在图 3.50 中有所体现。

```python
#绘制哈达玛基图像
from scipy.linalg import hadamard
import matplotlib.pyplot as plt
N=[2,4,8,16]
fig = plt.figure(1)
for i in range(len(N)):
    H=hadamard(N[i])
    plt.subplot(1,4,i+1), plt.imshow(H,cmap='gray'),plt.title('N = {}'.format(N[i]))
    plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.49 绘制哈达玛基图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_180_0.png)

图 3.50 哈达玛基图像

- 对于值“+1”，图像为白色；对于值“−1”，图像为黑色。

##### 实验 3.22：检验哈达玛矩阵是否对称

如果矩阵“A”满足以下条件，则它是对称的：

$A = A^T$ (3.31)

交换行和列会得到相同的矩阵。检验哈达玛矩阵是否对称的 Python 代码如图 3.51a 所示，相应的输出如图 3.51b 所示。

### 推论

- 从图 3.51b 可以得出结论，哈达玛矩阵是对称的。

##### 实验 3.23：检验哈达玛基矩阵是否正交？

如果方阵“A”满足以下条件，则它是正交的：

$H \times H^T = N \times I$ (3.32)

检验哈达玛基矩阵是否正交的 Python 代码如图 3.52 所示，相应的输出如图 3.53(a, b) 所示。

```python
import numpy as np
from scipy.linalg import hadamard
N=4 #矩阵的维度
#步骤 1：获取哈达玛矩阵
D = hadamard(N)
#步骤 2：执行转置操作
D1=np.transpose(D)
#步骤 3：检查条件
if np.array_equal(D,D1):
    print('Hadamard matrix is symmetric')
else:
    print('Hadamard matrix is not symmetric')
```

(a) Python 代码

Hadamard matrix is symmetric

(b) 结果

图 3.51 哈达玛矩阵对称性的验证：(a) Python 代码，(b) 结果

```python
#哈达玛矩阵的正交性
from scipy.linalg import hadamard
import numpy as np
import matplotlib.pyplot as plt
N=32
H=hadamard(N)
y=np.matmul(H,H)
y1=N*np.eye(N)
if np.array_equal(y,y1):
    print('Orthogonal basis')
else:
    print('Non-orthogonal basis')
plt.imshow(y,cmap='gray'),plt.xticks([]),plt.yticks([])
```

图 3.52 哈达玛矩阵的正交性

![](img/f88e6a966edb922bd0b2ae87662c6c4b_181_0.png)

Hadamard matrix is symmetric

(a) 结果

(b) $HH^T$ 矩阵的绘图

图 3.53 图 3.52 所示 Python 代码的结果：(a) 结果，(b) $HH^T$ 矩阵的绘图

### 推论

- 从图 3.53b 可以观察到，$HH^T$ 矩阵仅在对角线上有“1”元素；所有其他元素均为零。
- 这说明了 $HH^T = N \times I$ 的事实，其中“$I$”是单位矩阵。
- 单位矩阵是一个方阵，除了对角线元素外，所有元素都等于零。

##### 实验 3.24：获取哈达玛矩阵的秩

矩阵的秩是指矩阵中存在的线性无关列或行的最大数量。检查哈达玛矩阵是否为满秩矩阵的 Python 代码如图 3.54a 所示，相应的输出如图 3.54b 所示。

### 推论

- 从图 3.54b 可以观察到，哈达玛矩阵是一个满秩矩阵。这意味着哈达玛矩阵的行和列是线性无关的。

##### 实验 3.25：图像的哈达玛变换

这个 Python 实验说明了将哈达玛变换矩阵的特定行置零的影响。问题陈述以框图形式说明，如图 3.55 所示。

输入图像是 256 × 256 的摄影师图像。进行正向哈达玛变换后，得到 256 × 256 的哈达玛系数。将哈达玛系数的前 50 行强制置为零值。进行逆哈达玛变换，以获得将变换图像的前 50 行置零后的重建图像。

执行问题陈述中提到的任务的 Python 代码如图 3.56 所示，相应的输出如图 3.57 所示。

```python
#哈达玛矩阵的秩
from scipy.linalg import hadamard
from numpy.linalg import matrix_rank
N=8 #矩阵的维度
H=hadamard(N)
R=matrix_rank(H)
if N==R:
    print('Full rank matrix: R = {}'.format(R))
else:
    print('Not a full rank matrix R = {}'.format(R))
```

(a) Python 代码

Full rank matrix: R = 8

(b) 结果

图 3.54 哈达玛矩阵的秩：(a) Python 代码，(b) 结果

---

图 3.46 输入和重建图像

- 重建图像与输入图像相似，这意味着 DCT 是一种可逆变换。

##### 实验 3.20：DCT 的分块处理

生成 16 × 16 的棋盘格图案图像。将图像分成 8 × 8 的子块。这样将得到 4 个子块。这使得第一个和最后一个子块中的最大系数值为零。将第一个和最后一个块中的最大 DCT 系数置零后，对每个块执行逆 DCT 以获得重建图像。绘制输入图像、修改后的 DCT 系数和重建图像，并对观察到的结果进行评论。

本实验涉及以下步骤：

- 步骤 1：生成测试图像。
- 步骤 2：将图像分成 8 × 8 的块，并对每个块应用 DCT。
- 步骤 3：将第一个和最后一个块中的最大系数（DC 系数）置为零。
- 步骤 4：对每个块应用逆 DCT 以获得重建图像。

执行此任务的 Python 代码如图 3.47 所示，相应的输出如图 3.48 所示。

### 推论

从图 3.48 可以得出以下推论：

- 输入图像是 16 × 16 的棋盘格图案图像。
- 图像被分成 8 × 8 的子块。通过将 16 × 16 的图像分成 8 × 8 的子块，可以得到 4 个子块。
- 第一个和最后一个块中的 DC 系数被强制置为零值。
- 对每个子块应用离散余弦逆变换（IDCT）以获得重建图像。
- 第一个和最后一个块中的重建图像与输入图像不同。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.fftpack import dct,idct
from numpy import r_
#步骤 1：生成测试图像
img=np.zeros([16,16])
img[1::2, ::2],img[::2, 1::2] = 1, 1
imsize = img.shape
#步骤 2：对 8 x 8 子块进行 DCT
IM = np.zeros(imsize)
for i in r_[:imsize[0]:8]:
    for j in r_[:imsize[1]:8]:
        IM[i:(i+8),j:(j+8)] = dct(dct(img[i:(i+8),j:(j+8)].T,norm='ortho').T,norm='ortho')
IM[0,0], IM[8,8]=0, 0; #步骤 3：将 DC 系数置零
#步骤 4：从子块重建图像
rimg=np.zeros(imsize)
for i in r_[:imsize[0]:8]:
    for j in r_[:imsize[1]:8]:
        rimg[i:(i+8),j:(j+8)] =idct(idct(IM[i:(i+8),j:(j+8)].T,norm='ortho').T,norm='ortho')
#步骤 5：显示结果
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input Image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,2),plt.imshow(IM,cmap='gray'),plt.title('DCT coefficients'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(rimg,cmap='gray')
plt.title('Reconstructed image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.47 执行图像分块处理的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_178_0.png)

图 3.48 图 3.47 所示 Python 代码的结果

- 本实验说明了大部分信息包含在低频系数（DC 系数）中。将 DC 系数强制置为零值会使重建图像与输入图像不同。

#### 3.5 拉东变换

拉东变换是一种从笛卡尔坐标 (x, y) 到距离和角度坐标 (ρ, θ)（即极坐标）的映射。图像 f(x, y) 的拉东变换表示为

$$R(\rho,\theta) = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y)\delta(\rho - x\cos\theta - y\sin\theta) dxdy \quad (3.33)$$

在上述表达式中，

$$\rho = x\cos\theta + y\sin\theta \quad (3.34)$$

图像 f[m, n] 的离散拉东变换由下式给出

$$R(\rho,\theta) = \sum_{m=0}^{N-1} \sum_{n=0}^{N-1} f[m,n]\delta(\rho - x\cos\theta - y\sin\theta) \quad (3.35)$$

拉东变换将二维函数 f(x, y) 映射为“正弦图”。正弦图是一个二维函数，它将原始函数 f(x, y) 表示到投影数据空间中。

##### 3.5.1 逆拉东变换

从正弦图中获取图像 f(x, y) 的一种方法是通过滤波反向传播。反向传播操作将测量到的正弦图沿投影路径传播回图像空间。重建基于傅里叶切片定理。根据傅里叶切片定理，投影函数的一维傅里叶变换等于在投影所取直线上评估的图像的二维傅里叶变换。

##### 3.5.2 中心切片定理

中心切片定理，也称为投影-切片定理或傅里叶切片定理，将投影的傅里叶变换与原始物体的傅里叶变换联系起来。

投影的傅里叶变换 (R(ρ, θ)) 表示为 G(ω, θ)，其表达式为

$$G(\omega,\theta) = \int_{-\infty}^{\infty} R(\rho,\theta)e^{-j2\pi\rho\omega} d\rho$$

将公式 (3.33) 中 R(ρ, θ) 的表达式代入，我们得到

$$G(\omega,\theta) = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y)\delta(\rho - x\cos\theta - y\sin\theta)dx dy \left(e^{-j2\pi\rho\omega}\right) d\rho$$

重新整理上述方程，我们得到

$$G(\omega,\theta) = \int_{-\infty}^{\infty} \left\{ \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y)\delta(\rho - x\cos\theta - y\sin\theta)dxdy \right\} e^{-j2\pi\rho\omega} d\rho$$

上述方程可以写为

$$G(\omega,\theta) = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y) \left\{ \int_{-\infty}^{\infty} \delta(\rho - x\cos\theta - y\sin\theta)e^{-j2\pi\rho\omega} \right\} dxdy$$

脉冲函数表示为

$$\delta(\rho - x\cos\theta - y\sin\theta) = \begin{cases} 1, & \rho = x\cos\theta + y\sin\theta \\ 0, & \text{otherwise} \end{cases}$$

评估公式 (3.39) 中的 delta 函数，我们得到

$$G(\omega,\theta) = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y)e^{-j2\pi\omega(x\cos\theta + y\sin\theta)} dxdy$$

在上述表达式中代入 u = ωcosθ 和 v = ωsinθ，我们得到

$$G(\omega,\theta) = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x,y)e^{-j2\pi(ux+vy)} dxdy$$

上述表达式是 f(x, y) 沿直线 u = ωcosθ 和 v = ωsinθ 的二维傅里叶变换。

计算逆拉东变换涉及以下步骤：

1.  获取输入图像 f(x, y) 的拉东变换 R(ρ, θ)。
2.  对拉东变换数据进行反向投影。
3.  对反向投影数据进行傅里叶变换。
4.  将反向投影数据与滤波器相乘。不同的滤波器包括 Ram-Lak 滤波器、Shepp-Logan 滤波器、Hamming 滤波器、余弦滤波器等。
5.  执行逆傅里叶变换以获得重建图像 $\hat{f}(x,y)$。

###### 实验 3.26：正弦图的计算

获取一个图像的正弦图，该图像中心值为 255，所有其他值为零。这是一个二维脉冲函数，中心值为 255，在所有其他位置取值为零。

获取问题陈述中指定的输入信号的正弦图的 Python 代码如图 3.58 所示，相应的输出如图 3.59 所示。

```python
# Radon Transform
import numpy as np
import matplotlib.pyplot as plt
from skimage.transform import radon
#Step 1: Generation of image
img=np.zeros([256,256])
img[128,128]=255
#Step 2: Obtaining the sinogram
theta = np.linspace(0., 180., max(img.shape), endpoint=False)
sinogram=radon(img,theta=theta)
#Step 3: Displaying the result
plt.subplot(1,2,1),plt.imshow(img,cmap='gray',interpolation='nearest', vmin=0, vmax=255)
plt.title('Image'),plt.axis('off'),plt.subplot(1,2,2),plt.imshow(sinogram,cmap='gray')
plt.title('Sinogram'),plt.axis('off'),plt.tight_layout()
```

图 3.58 正弦图计算的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_186_0.png)

图 3.59 图 3.58 所示 Python 代码的结果

```python
import numpy as np
import matplotlib.pyplot as plt
from skimage.transform import radon
#Step 1: Generation of images
img1=np.zeros([256,256])
img1[128,:]=255
img2=np.zeros([256,256])
img2[:,128]=255
#Step 2: Obtaining the sinogram
theta = np.linspace(0., 180., max(img1.shape), endpoint=False)
sinogram1=radon(img1,theta=theta)
sinogram2=radon(img2,theta=theta)
#Step 3: Displaying the result
plt.subplot(1,4,1),plt.imshow(img1,cmap='gray'),plt.title('Image-1'),plt.axis('off')
plt.subplot(1,4,2),plt.imshow(sinogram1,cmap='gray',interpolation='nearest', vmin=0, vmax=255)
plt.title('Sinogram-1'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),plt.imshow(img2,cmap='gray')
plt.title('Image-2'),plt.axis('off'),plt.subplot(1,4,4),
plt.imshow(sinogram2,cmap='gray',interpolation='nearest', vmin=0, vmax=255)
plt.title('Sinogram-2'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 3.60** 获取水平线正弦图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_187_0.png)

**图 3.61** 图 3.60 所示 Python 代码的结果

###### 实验 3.27：两个不同线图像的正弦图计算

生成两个图像，第一个图像是黑色背景上的水平线图像，第二个是黑色背景上的垂直线图像。对于生成的图像，获取正弦图并评论观察到的结果。

生成黑色背景上的白色水平线并获取生成图像的正弦图的 Python 代码如图 3.60 所示，相应的输出如图 3.61 所示。

## 推断

- 从图 3.61 可以观察到，水平线和垂直线的正弦图中存在正弦振荡模式。

###### 实验 3.28：正弦光栅图案的正弦图

本实验的目标是获取正弦光栅图案的正弦图。执行此任务的 Python 代码如图 3.62 所示，相应的输出如图 3.63 所示。

```python
import numpy as np
import matplotlib.pyplot as plt
from skimage.transform import radon
#Step 1: Generation of sinusoidal grating
sz=[256,256]   #Size of the image
phi=np.pi/4    #Phase angle
radius = (int(sz[0]/2.0), int(sz[1]/2.0))
theta = np.pi/4
omega = [np.cos(theta), np.sin(theta)]
[x, y] = np.meshgrid(range(-radius[0], radius[0]+1), range(-radius[1], radius[1]+1))
sine_grating = np.cos(omega[0] * x + omega[1] * y + phi)
#Step 2: Sinogram of sinusoidal grating
theta = np.linspace(0., 180., max(sine_grating.shape), endpoint=False)
sinogram=radon(sine_grating,theta)
#Step 3: Displaying the results
plt.subplot(1,2,1),plt.imshow(sine_grating,cmap='gray'),plt.title('Image-1'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,2,2),
plt.imshow(sinogram,cmap='gray',interpolation='nearest', vmin=0, vmax=255)
plt.title('Sinogram-1'),plt.axis('off'),plt.tight_layout()
```

图 3.62 正弦光栅图案正弦图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_188_0.png)

图 3.63 正弦光栅的正弦图

### 推论

- 正弦光栅图案的正弦图结果是一条直线。

###### 实验 3.29：通过滤波反投影算法进行逆拉东变换

在黑色背景上生成一个圆形图像。这是输入图像。对于此图像，使用正向拉东变换获取图像的正弦图。获得正弦图后，使用滤波反投影算法对不同投影角度进行逆拉东变换。

使用“skimage”库中内置的“radon”和“iradon”函数来获取正弦图和重建图像。执行所需任务涉及以下步骤：

- 步骤 1：生成测试图像。
- 步骤 2：使用“skimage”库中内置的“radon”函数获取测试图像的正弦图。此处，投影角度从 45°、90° 和 180° 变化。
- 步骤 3：使用内置函数“iradon”获取不同投影角度的逆拉东变换。
- 步骤 4：使用子图显示输入图像和重建图像。

执行上述任务的 Python 代码如图 3.64 所示，相应的输出如图 3.65 所示。

```python
#Image reconstruction from projection
import numpy as np
import matplotlib.pyplot as plt
from skimage.transform import radon,iradon
#Step 1: Generation of test image
img=np.zeros([256,256])
m,n=np.shape(img)
r=40
for i in range(0,m):
    for j in range(0,n):
        if (i-128)**2+(j-128)**2<=r**2:
            img[i,j]=255
#Step 2: Obtaining the Radon transform
theta1 = np.linspace(0.,45., max(img.shape), endpoint=False)
theta2 = np.linspace(0.,90., max(img.shape), endpoint=False)
theta3 = np.linspace(0.,180., max(img.shape), endpoint=False)
sinogram1=radon(img,theta1)
sinogram2=radon(img,theta2)
sinogram3=radon(img,theta3)
#Step 3: Image reconstruction
r_img1 = iradon(sinogram1, theta=theta1, filter_name='ramp')
r_img2 = iradon(sinogram2, theta=theta2, filter_name='ramp')
r_img3 = iradon(sinogram3, theta=theta3, filter_name='ramp')
#Step 4: Displaying the results
plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.axis('off'),plt.subplot(1,4,2),plt.imshow(r_img1,cmap='gray')
plt.title('RI:'r'$\theta=45^0$'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(r_img2,cmap='gray'),plt.title('RI:' r'$\theta=90^0$'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(r_img3,cmap='gray')
plt.title('RI:'r'$\theta=180^0$'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.64 从不同投影获取重建图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_190_0.png)

图 3.65 从不同投影角度重建的图像

### 推论

从图 3.65 可以得出以下推论：

- 输入图像是黑色背景上的白色圆形。
- 图中，“RI”代表不同投影的“重建图像”。本实验中选择的不同投影角度为 45°、90° 和 180°。
- 随着投影数量（theta 的长度）增加，重建图像更准确地近似原始图像。
- 向量 theta 必须包含具有恒定增量角的单调递增角度值。用于重建的滤波器选择的是斜坡滤波器。其他滤波器选项包括“余弦”、“汉明”和“汉宁”滤波器。

#### 3.6 霍夫变换

霍夫变换广泛用于检测图像中的形状，如直线、圆和椭圆。霍夫变换由 Paul Hough 于 1962 年提出。霍夫变换是从笛卡尔坐标到极坐标的映射。极坐标被称为“参数平面”或“参数空间”。笛卡尔平面中的一条线是参数平面中的一个点。同样，笛卡尔平面中的一个点是参数平面中的一条线。

##### 3.6.1 直线检测

图像空间中斜率为“m”、y 截距为“b”的直线方程为

$$y = mx + b$$

直线在极坐标中的表达式为

$$\rho = x\cos(\theta) + y\sin(\theta)$$

在上述方程中，“$\rho$”是直线到原点的法线距离，“$\theta$”是法线与水平 x 轴之间的夹角。这在图 3.66 中进行了说明。极坐标中的角度“$\theta$”取值范围为 $-90^\circ$ 到 $+90^\circ$。最大法线距离表示为

$$\rho_{\max} = \sqrt{x^2 + y^2}$$

霍夫变换在直线检测中遵循的步骤总结如下：
使用合适的边缘检测算法提取图像的边缘。

- 步骤 1：初始化参数空间“r”和“$\theta$”。
- 步骤 2：创建累加器数组并将其初始化为零。
- 步骤 3：对于每个边缘像素。
- 步骤 4：对于每个 theta ($\theta$)。
- 步骤 5：计算 $r = x*\cos(\theta) + y*\sin(\theta)$。
- 步骤 6：在“r”和“$\theta$”处递增累加器。
- 步骤 7：在累加器中找到对应于直线的最大值。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_191_0.png)

###### 实验 3.30：不使用内置函数的霍夫变换

本实验涉及不使用内置函数实现霍夫变换。为此，使用一个大小为 50 × 50 的测试图像，其中所有像素均为黑色，除了中心像素 (25, 25) 为白色。该图像可以视为二维脉冲信号。将生成的二维脉冲信号应用于霍夫变换以获得霍夫变换结果。

实现本实验所述任务的步骤如下：

- 步骤 1：生成测试图像。
- 步骤 2：获取测试图像的霍夫变换。
- 步骤 3：显示结果。

执行这些步骤的 Python 代码如图 3.67 所示，相应的输出如图 3.68 所示。

```python
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img = np.zeros((50,50))
img[25,25] = 255
#Step 2: Obtaining the Hough transform
Ny = img.shape[0]
Nx = img.shape[1]
Maxdist = int(np.round(np.sqrt(Nx**2 + Ny ** 2)))
thetas = np.deg2rad(np.arange(-180, 180))
rs = np.linspace(-Maxdist, Maxdist, 2*Maxdist)
acc = np.zeros((2 * Maxdist, len(thetas)))
for y in range(Ny):
    for x in range(Nx):
        if img[y,x] > 0:
            for k in range(len(thetas)):
                r = x*np.cos(thetas[k]) + y * np.sin(thetas[k])
                acc[int(r) + Maxdist,k] += 1
#Step 3: Displaying the results
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Test image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(acc,cmap='gray'),plt.title('Hough transform'),
plt.axis('off'),plt.tight_layout()
```

图 3.67 获取测试图像霍夫变换的 Python 代码

### 推论

- 图像平面（笛卡尔坐标）中的一个点被映射到参数空间（霍夫空间）中的一条曲线。

#### 3.6 霍夫变换

###### 实验 3.31：不使用内置函数的霍夫变换

生成一个 50 × 50 的黑色图像，其中包含一条白色垂直线。获取生成图像的霍夫变换，并对观察到的结果进行评论。执行上述任务的 Python 代码如图 3.69 所示，相应的输出如图 3.70 所示。

#### 推论

- 从图 3.69 可以观察到，对累加器值执行了对数运算以压缩动态范围。
- 从图 3.70 可以推断，生成的图像对应于一条垂直线，该线在霍夫空间中产生一个亮点。

###### 实验 3.32：使用 Skimage 库内置函数的霍夫变换

生成两个测试图像。测试图像 1 和 2 是黑色背景上的对角线。获取生成图像的霍夫变换。绘制图像及相应的霍夫变换，并对观察到的结果进行评论。生成测试图像及相应霍夫变换的 Python 代码如图 3.71 所示，相应的输出如图 3.72 所示。

#### 推论

- 从图 3.72 可以观察到，测试图像在黑色背景上有两条对角线，相应的霍夫变换在对应于这两条线的两个不同位置显示出峰值。

###### 实验 3.33：使用霍夫变换计算图像中的线条数量

编写一个 Python 代码，在黑色背景上生成 10 条垂直线。使用霍夫变换计算图像中的线条数量。对观察到的结果进行评论。

```python
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img = np.zeros((50,50))
img[:,25] = 255
#Step 2: Obtaining the Hough transform
Ny = img.shape[0]
Nx = img.shape[1]
Maxdist = int(np.round(np.sqrt(Nx**2 + Ny ** 2)))
thetas = np.deg2rad(np.arange(-90, 90))
rs = np.linspace(-Maxdist, Maxdist, 2*Maxdist)
acc = np.zeros((2 * Maxdist, len(thetas)))
for y in range(Ny):
    for x in range(Nx):
        if img[y,x] > 0:
            for k in range(len(thetas)):
                r = x*np.cos(thetas[k]) + y * np.sin(thetas[k])
                acc[int(r) + Maxdist,k] += 1
#Step 3: Displaying the results
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Test image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,2,2),plt.imshow(np.log10(1+acc),cmap='gray')
plt.title('Hough transform'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```
图 3.69 垂直线的霍夫变换

```python
from skimage.transform import hough_line
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test images
img1=np.zeros([256,256])
img2=np.zeros([256,256])
m,n=img1.shape
for i in range(0,m):
    for j in range(0,n):
        if (i==j):
            img1[i,j]=1
for i in range(0,m):
    for j in range(0,n):
        if (i==256-j):
            img2[i,j]=1
#Step 2: Obtaining the Hough transform
angle=np.linspace(-np.pi/2,np.pi/2,360,endpoint=False)
h1, theta1, d1 = hough_line(img1, angle)
h2, theta2, d2 = hough_line(img2, angle)
#Step 3: Displaying the results
fig=plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img1,cmap='gray'),
plt.title('Test Image -1'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),
plt.imshow(np.log(1+h1),cmap='gray'),plt.title('Hough transform of Image-1'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,3),plt.imshow(img2,cmap='gray'),plt.title('Test Image -2'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(np.log(1+h2),cmap='gray'),
plt.title('Hough transform of Image-2'),plt.xticks([]),plt.yticks([]),plt.tight_layout()
```
图 3.71 生成测试图像并获取其霍夫变换

```python
from skimage.transform import hough_line
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[:,10:255:26]=1
plt.imshow(img,cmap='gray'),plt.title('Input Image'),
plt.xticks([]),plt.yticks([])
#Step 2:Hough transform
angle=np.linspace(-np.pi/2,np.pi/2,360,endpoint=False)
h, theta, d = hough_line(img, angle)
#Step 3: To compute the number of lines
count = (h == 256).sum();
```
图 3.73 计算图像中线条数量的 Python 代码

给定的任务包含以下三个步骤：
步骤 1：生成测试图像。
步骤 2：计算测试图像的霍夫变换。
步骤 3：计算图像中的线条数量。

执行此任务的 Python 代码如图 3.73 所示，相应的输出如图 3.74 所示。
执行图 3.73 所示的代码后，图 3.74a 中给出的线条数量计数为 10，结果如图 3.74b 所示。

#### 推论

- 图 3.73 中使用的内置函数如表 3.1 所示。
- 从图 3.74a 可以观察到，生成的测试图像有 10 条垂直线。

表 3.1 程序中使用的内置函数

| 序号 | 内置函数 | 库 | 用途 |
|---|---|---|---|
| 1 | Hough_line | Skimage.Transform | 检测给定图像中的直线 |
| 2 | Zeros | Numpy | 创建零矩阵 |
| 3 | Sum | Numpy | 获取给定数字的计数 |

```python
from skimage.transform import hough_line
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([256,256])
img[:,10:255:26]=1
img[10:255:26,:]=1
plt.imshow(img,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([])
#Step 2:Hough transform
angle=np.linspace(-np.pi/2,np.pi/2,360,endpoint=False)
h, theta, d = hough_line(img, angle)
#Step 3: To compute the number of lines
count = (h == 256).sum()
print('No.of Lines: ',count);
```
图 3.75 执行所需任务的 Python 代码

- 执行代码后，代码生成的线条数量为 10，这与图 3.74b 所示的视觉结果一致。

###### 实验 3.34：修改实验 3.33 中给出的代码，以在黑色背景上同时生成水平线和垂直线。现在，生成的线条总数为 20。对观察到的输出进行评论。

执行上述任务的 Python 代码如图 3.75 所示，相应的输出如图 3.76 所示。

#### 推论

- 从图 3.75 可以看出，该代码旨在同时生成水平线和垂直线。
- 从图 3.76a 可以验证，该代码同时生成了水平线和垂直线。
- 现在，测试图像有 10 条水平线和 10 条垂直线。因此，线条总数应为 20，这已从图 3.76b 中得到验证。

##### 3.6.2 使用霍夫变换检测图像中的圆

圆是计算机视觉应用中常见的感兴趣几何结构。笛卡尔平面中圆的方程表示为

$(x-a)^2 + (y-b)^2 = r^2$ (3.46)

在公式 (3.46) 中，“a”和“b”表示圆心，“r”表示圆的半径。参数平面中圆的方程由下式给出

$x = a + r \cos(\theta)$ (3.47)

$y = b + r \sin(\theta)$ (3.48)

圆检测问题简化为一个三元组 (a, b, 和 r) 搜索问题。角度 ($\theta$) 扫过点 (x, y) 的完整 360° 范围。

使用霍夫变换进行圆检测的伪代码如下：

- 将累加器 ($H[a, b, r]$) 初始化为全零。
- 使用任何边缘检测器找到边缘图像。
- 对于 $r = 0$ 到图像对角线长度。
- 对于图像中的每个边缘像素 (x, y)。
- 对于 $\theta = 0$ 到 360°。
- $a = x - r * \cos \theta$,
- $b = y - r * \sin \theta$,
- $H[a, b, r] = H[a, b, r] + 1$。
- 找到 $H[a, b, r]$ 高于合适阈值的 $[a, b, r]$ 值。

###### 实验 3.35：使用霍夫变换检测圆

本实验的目标是检测测试图像中存在的圆。利用“cv2”库中的内置函数“HoughCircles”来检测图像中的圆。执行此任务的 Python 代码如图 3.77 所示，相应的输出如图 3.78 所示。

程序中使用的内置函数总结在表 3.2 中。

import numpy as np
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('Coin.png');# 读取图像
img = cv2.medianBlur(img,3);# 平滑处理
img_copy = img.copy()
img_gray = cv2.cvtColor(img_copy,cv2.COLOR_BGR2GRAY);# 转换为灰度图
# 对灰度图像应用霍夫变换
circles = cv2.HoughCircles(img_gray,cv2.HOUGH_GRADIENT,1,40,
              param1=160,param2=55,minRadius=0,maxRadius=0)
circles = np.uint16(np.around(circles))
# 绘制圆
for i in circles[0,:]:
    cv2.circle(img_copy,(i[0],i[1]),i[2],(255,0,0),5); # 绘制外圆
    cv2.circle(img_copy,(i[0],i[1]),2,(0,0,255),10);# 绘制圆心
plt.subplot(1,2,1),plt.imshow(img),plt.title('输入图像'),plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),plt.imshow(img_copy),plt.title('检测到的圆'), plt.xticks([]),
plt.yticks([]),plt.tight_layout()

图 3.77 用于检测测试图像中圆形的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_199_0.png)

图 3.78 圆形检测程序的结果

变量“param1”是第一个参数，它是传递给Canny边缘检测器的高阈值。在实验3.35中，“param1”被选择为160，而“param2”是圆心的累加器阈值。在本实验中，它被选择为55。

从图3.78中，可以观察到输入测试图像有四枚硬币，并且所有四枚硬币都被霍夫变换检测到。检测到的圆显示为红色，圆心标记为蓝色。

表 3.2 程序中使用的内置函数

| 序号 | 内置函数 | 库 | 用途 |
| :--- | :--- | :--- | :--- |
| 1 | Imread | cv2 | 读取输入测试图像 |
| 2 | Median blur | cv2 | 最小化数字图像中椒盐噪声的影响 |
| 3 | HoughCircles | cv2 | 霍夫变换以检测图像中的圆 |
| 4 | HoughGradient | cv2 | 使用Canny边缘检测器计算边缘图像。梯度信息使用Sobel算子计算。 |
| 5 | Circle | cv2 | 在任意图像上绘制圆 |

#### 3.7 小波变换

小波是有限持续时间的振荡函数。小波变换在空间域和频率域都提供局部化。它可以对信号进行多分辨率分析。小波变换的主要优点是能够同时获得信号的时间、位置和频率信息。信号 $x(t)$ 的小波变换由下式给出

$$W_x(a,b) = \langle x(t), \psi_{a,b}(t) \rangle \quad (3.49)$$

上述方程意味着，获得信号 $x(t)$ 的小波变换等价于将信号 $x(t)$ 与小波函数 $\psi_{a,b}(t)$ 进行内积运算。$\psi_{a,b}(t)$ 的表达式由下式给出

$$\psi_{a,b}(t) = \frac{1}{\sqrt{a}} \psi \left( \frac{t-b}{a} \right) \quad (3.50)$$

在方程 (3.50) 中，$\psi(t)$ 表示母小波，子小波是通过对母小波进行缩放和平移得到的。在方程 (3.50) 中，“b”表示平移参数，“a”表示缩放参数。较小的尺度产生压缩的小波，适合分析信号的高频内容，而较大的尺度对应于拉伸的小波，适合分析信号中的低频信息内容。

小波变换的两大类别是 (1) 连续小波变换和 (2) 离散小波变换。连续小波变换 (CWT) 采用所有可能的尺度和平移参数值。因此，它是一种冗余变换。在离散小波变换 (DWT) 中，缩放和平移被选择为2的幂，这被称为“二进缩放和平移”。DWT可以通过滤波器组或提升方案实现。信号的多级小波分析如图3.79所示。

在图3.79中，$A_1$ 和 $D_1$ 表示第一级分解中的近似和细节。$A_2$ 和 $D_2$ 表示第二级分解中的近似和细节，依此类推。这里，近似和细节是信号的子带。在小波变换中，连续分解在近似上进行，假设信号的大部分能量在近似中。对于二维信号，使用滤波器组获得的子带如图3.80所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_201_0.png)

图 3.79 信号的多级分解

![](img/f88e6a966edb922bd0b2ae87662c6c4b_201_1.png)

图 3.80 二维信号的一级小波分解

在图3.80中，$x[m, n]$ 表示输入的二维信号，$h_0$ 和 $h_1$ 分别表示低通和高通滤波器。经过一级分解后，输入信号 $x[m, n]$ 被分解为四个子带：$LL$、$LH$、$HL$ 和 $HH$。这里，$LL$ 子带表示近似，*LH* 表示垂直细节，*HL* 表示水平细节，*HH* 表示对角细节。信号通过小波滤波器分解为子带。

重要的小波族包括Haar、Daubechies、Symlet、Coiflet和双正交小波。特定应用的小波选择取决于小波的性质，如正交性、对称性、消失矩、正则性等。正交基允许通过将基函数与变换系数加权求和，从其变换系数重建信号。小波的正则性与缩放函数的衰减率相关，最终与缩放函数和小波函数的消失矩数量相关。

在表3.3中，术语“*d*”和“*r*”分别表示分解和重建。*Nr*、*N*、*Nd* 指的是阶数。

小波变换具有良好的能量压缩性，这意味着信号能量集中在一小部分小波系数中。小波变换的这种稀疏表示特性使其成为数据压缩和去噪的良好工具。小波变换用于JPEG 2000压缩标准。

##### 3.7.1 *PyWavelets*

PyWavelets是一个用于Python中小波变换的免费开源库。PyWavelet是一个用于实现连续和离散小波变换的Python包。它提供了多种预定义的小波，并且用户可以指定自定义小波滤波器组。

**实验 3.36：图像的一级小波分解**
读取输入图像，并使用“Haar”小波对图像执行一级小波分解。执行逆小波变换以获得重建图像。显示输入图像、一级小波系数（近似、水平细节、垂直细节和对角细节）以及重建图像。对观察到的结果进行评论。

Python库“pywavelet”用于使用“Haar”小波执行图像分解。代码中的步骤如下：

**表 3.3** 小波族及其性质

| 序号 | 小波族 | 小波成员 | 正交 | 紧支撑 | 滤波器长度 | 消失矩 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Daubechies | “db1”到“db45” | 是 | 是 | 2N | N |
| 2 | Coiflet | Coif1, Coif5 | 是 | 是 | 6N | 2N-1 |
| 3 | Symlet | “sym1”, “sym45” | 是 | 是 | 2N | N |
| 4 | Biorthogonal | “bior3.5”, “bior3.3”, “bior3.7” | 否 | 是 | Max(2Nr, 2Nd) + 2 | Nr |

表 3.4 执行小波分解和重建的内置函数

| 序号 | 内置函数 | 库 | 用途 |
| :--- | :--- | :--- | :--- |
| 1 | dwt2 | Pywt | 对输入图像执行小波分解 |
| 2 | idwt2 | Pywt | 对小波系数执行逆小波变换 |

```python
#图像的小波分解
import matplotlib.pyplot as plt
import pywt
import cv2
#步骤1：读取输入图像
img = cv2.imread('apple.jpg',0)
fig=plt.figure(figsize=(8,4)),plt.figure,plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),
plt.title('输入图像'),plt.xticks([]),plt.yticks([])
#步骤2：执行小波分解
coeffs = pywt.dwt2(img, 'haar')
cA, (cH, cV, cD) = coeffs
plt.subplot(2,3,2),plt.imshow(cA,cmap='gray'),plt.title('近似 (LL)'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,3),plt.imshow(cH,cmap='gray'),
plt.title('水平细节 (LH)'),plt.xticks([]),plt.yticks([])
plt.subplot(2,3,4),plt.imshow(cV,cmap='gray'),plt.title('垂直细节 (HL)'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,5),plt.imshow(cD,cmap='gray'),
plt.title('对角细节 (HH)'),plt.xticks([]),plt.yticks([])
#步骤3：逆小波变换
img_r=pywt.idwt2(coeffs,'haar')
plt.subplot(2,3,6),plt.imshow(img_r,cmap='gray'),plt.title('重建图像'),
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

图 3.81 执行小波分解和重建的Python代码

步骤1：读取输入图像。
步骤2：执行一级小波分解。
步骤3：执行逆小波变换以获得重建图像。

程序中使用的内置函数在表3.4中给出。
执行所需任务的Python代码如图3.81所示，相应的输出如图3.82所示。

### 推论

- 输入图像是一个“苹果”图像。输入图像的大小为277 × 432。它是一个像素的矩形数组。
- 执行一级小波分解后，可以得到近似以及水平、垂直和对角细节。
- 近似是低通滤波后的图像；因此，它类似于输入图像是。细节是高通/带通滤波后的图像。
- 由于所有系数都用于获得重建图像，因此重建图像类似于输入图像。

###### 实验 3.37：分析将小波系数置零的影响

读取输入图像，并使用“Daubechies”小波进行一级小波分解。执行一级小波分解后，会得到四个子带，分别是近似分量、水平细节、垂直细节和对角线细节。本实验研究将近似分量、水平、垂直和对角线细节置零的影响。

执行一级小波分解并分析将近似分量、水平、垂直和对角线细节置零影响的 Python 代码如图 3.83 所示，相应的输出如图 3.84 所示。

## 推论

- 使用 Daubechies 小波 (db4) 对输入的“乌鸦”图像进行了一级小波分解。
- 图 3.84 显示了通过将近似分量、水平细节和垂直细节置零后重建的图像。在该图中，“RI”代表重建图像。
- 从图 3.84 可以推断，将近似系数置零会导致图像信息的全部丢失，因为图像中的大部分信息都包含在低频系数中。将水平、垂直和对角线细节置零对重建图像的影响较小。
- 从图 3.84 可以观察到，通过保留所有小波系数，输出图像与输入图像相似，这意味着小波变换是可逆的。小波系数可以精确地重建图像。

###### 实验 3.38：多级小波分解

可以使用“pywt”库中内置的“wavedec2”函数执行多级小波分解。对“zone plate”图像执行二级小波分解以获得子带。将子带传递给“waverec2”函数以获得重建图像。对观察到的结果进行评论。

上述任务涉及的三个步骤如下：

- 步骤 1：生成“zone plate”测试图像。
- 步骤 2：对测试图像执行二级小波分解。
- 步骤 3：从子带重建图像。

本任务中使用的内置函数总结在表 3.5 中。

使用表 3.5 中列出的内置函数执行所需任务的 Python 代码如图 3.85 所示，相应的输出如图 3.86 所示。

## 表 3.5 程序中使用的内置函数及其用途

| 序号 | 内置函数 | 库 | 用途 |
|---|---|---|---|
| 1 | wavedec2 | Pywt | 对输入图像执行二维多级小波分解 |
| 2 | waverec2 | Pywt | 执行二维多级逆小波变换 |
| 3 | coeffs_to_array | Pywt | 将小波系数连接成一个数组 |

```python
#Multi-level wavelet decomposition
import numpy as np
import matplotlib.pyplot as plt
import pywt
#Step 1: Test image generation
x = np.arange(0,2,(1/128))
y = np.arange(0,2,(1/128))
xv,yv = np.meshgrid(x,y)
img = 0.5 + 0.5*np.cos(64*np.pi*((xv)**2 + (yv-1)**2))
#Step 2: Performing second level wavelet decomposition
coeffs=pywt.wavedec2(img, wavelet='haar', mode='periodization',level=2)
#Step 3: Displaying the wavelet decomposed image
arr,coeff_slices=pywt.coeffs_to_array(coeffs)
#Step 4: Reconstruction of the image
img_r=pywt.waverec2(coeffs,'haar',mode='periodization')
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(arr,cmap='gray')
plt.title('Subbands'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(img_r,cmap='gray'),plt.title('Reconstructed image'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

图 3.85 测试图像的多级小波分解与重建

## 推论

从图 3.85 和图 3.86 可以得出以下推论：

- 输入的测试图像是“zone plate”图像。
- 使用“Haar”小波对测试图像执行了二级小波分解。
- 执行二级小波分解后，获得了七个子带，如图 3.86 所示。
- 使用这些子带获得了重建图像。重建图像与输入图像相似。

#### 3.8 小波包变换

在小波包变换中，分解同时在近似分量和细节分量上进行，而在小波变换中，分解仅在近似子带上进行。第三级小波分解和小波包分解分别如图 3.87 和图 3.88 所示。

从图 3.87 和图 3.88 可以推断，小波包分解有更多的子带。计算复杂度随着子带数量的增加而增加。为了克服这个问题，小波包分解中引入了最佳子带选择。

##### 实验 3.39：图像的二级小波包分解

读取输入图像。使用“Haar”小波对输入图像执行二级小波包分解。显示二级小波包分解获得的子带，并对观察到的结果进行评论。

执行输入图像二级小波包分解的 Python 代码如图 3.89 所示，相应的结果如图 3.90 所示。

## 推论

- 输入图像是 256 × 256 的“Cameraman”图像。
- 使用“pywt”库中可用的内置函数“WaveletPacket2D”执行二级小波包分解。用于分解输入图像的小波是“Haar”小波。
- 二级小波包分解产生 16 个子带，每个子带大小为 64 × 64。近似分量类似于输入图像，细节分量对应于输入图像中的精细细节和边缘。

```python
import matplotlib.pyplot as plt
import pywt
import cv2
#Step 1: Reading the input image
img=cv2.imread('cameraman.tif',0)
#Step 2: Performing Wavelet Packet Decomposition
coeffs=pywt.WaveletPacket2D(img,'haar')
#Step 3: Displaying the second level subbands
paths = [node.path for node in coeffs.get_level(2)]
fig=plt.figure(figsize=(8,8))
for i in range(len(paths)):
    plt.subplot(4,4,i+1),plt.imshow(coeffs[paths[i]].data,cmap='gray'),
    plt.title((paths[i].upper())),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 3.89** 与二级小波包分解对应的 Python 代码

##### 3.8.1 小波与小波包分解

在小波变换中，假设大部分信号信息包含在近似分量中，因此连续分解在近似分量上进行。在小波包分解中，连续分解在近似分量和细节分量上都进行。本节通过考虑图像的二级分解，对小波和小波包分解进行了比较。这在图 3.91 中进行了说明。

从图 3.91 可以看出，二级小波分解产生七个子带，而小波包分解产生 16 个子带。小波包分解中的子带数量多于小波分解。随着子带数量的增加，计算复杂度也随之增加；因此，在小波包分解中需要选择最佳子带。Coifman 和 Wickerhauser 提出了基于熵的最佳子带选择方法。

###### 实验 3.40：小波变换与小波包变换的比较

使用“Haar”小波对输入图像执行二级小波和小波包分解的 Python 代码如图 3.92 所示，相应的输出如图 3.93 所示。

## 推论

- 输入图像是字母“A”的字母表图像。
- 使用“pywt”库中可用的函数“wavedec2”执行二级小波分解。
- 使用“pywt”库中可用的内置函数“WaveletPacket2D”和“Haar”小波执行二级小波包分解。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_210_0.png)

图 3.90 二级小波包分解对应的子带

![](img/f88e6a966edb922bd0b2ae87662c6c4b_210_1.png)

图 3.91 小波与小波包分解：(a) 小波分解，(b) 小波包分解

```python
import matplotlib.pyplot as plt
import pywt
import cv2
#Step 1: Reading the input image
img=cv2.imread('A.png',0)
fig=plt.figure(figsize=(8,4))
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.xticks([]),plt.yticks([])
#Step 2: Performing Wavelet Decomposition
coeffs1=pywt.wavedec2(img, wavelet='haar', mode='periodization',level=2)
arr,coeff_slices=pywt.coeffs_to_array(coeffs1)
plt.subplot(1,2,2),plt.imshow(arr,cmap='gray'),plt.xticks([]),plt.yticks([])
plt.title('2nd level Wavelet Decomposition')
#Step 3: Performing Wavelet Packet Decomposition
coeffs=pywt.WaveletPacket2D(img,'haar',maxlevel=2)
#Step 3: Displaying the second level subbands
paths = [node.path for node in coeffs.get_level(2)]
fig=plt.figure(figsize=(8,8))
for i in range(len(paths)):
    plt.subplot(4,4,i+1),plt.imshow(coeffs[paths[i]].data,cmap='gray'),plt.title((paths[i].upper()))
    plt.suptitle('2nd level Wavelet Packet Decomposition'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 3.92 执行小波与小波包分解的 Python 代码

- 使用二级小波分解可获得七个子带，而在二级小波包分解中，可获得 16 个子带。

#### 3.9 奇异值分解 (SVD)

奇异值分解用于将矩阵“A”表示为三个矩阵的乘积形式，其表达式为

$A = USV^T$ (3.51)

其中 $U$ 和 $V$ 是正交矩阵，$S$ 是具有正实数值的对角矩阵。这里，输入图像矩阵被分解为三个矩阵，这些矩阵基于输入矩阵的特征值和特征向量。特征值按降序排列，形成对角条目，从而构成奇异矩阵或对角矩阵。

##### 实验 3.41：SVD 的计算

编写一个 Python 代码来计算 SVD，并使用低秩奇异分量重建原始图像。

192

3 图像变换

![](img/f88e6a966edb922bd0b2ae87662c6c4b_212_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_212_1.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_212_2.png)

图 3.93 小波与小波包分解的结果

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
A = cv2.imread('crow.jpg',0);
fig=plt.figure(figsize=(8,4)),plt.subplot(1,2,1),plt.imshow(A,cmap='gray'),
plt.title('Input Image'),plt.xticks([]),plt.yticks([])
U, S, V = np.linalg.svd(A, full_matrices=False)# Singular Value Decomposition
#Average Energy distribution of singular value
S_En_d = np.round(S**2/np.sum(S**2),decimals=5)
plt.subplot(1,2,2),sns.barplot(x=list(range(1, 16)),y=S_En_d[0:15], color="gray")
plt.title('Energy Distribution'),plt.xlabel('Singular Vector')
plt.ylabel('Average Energy'),plt.tight_layout()
# Reconstruction of Original Image with number of singular values
no_sing=[5, 10, 15, 20, 25, S.shape[0]]
plt.figure(figsize=(10, 7))
for i in range(len(no_sing)):
    Rec_I = U[:, :no_sing[i]] @ np.diag(S[:no_sing[i]]) @ V[:no_sing[i], :]
    plt.subplot(2, 3, i+1),plt.imshow(Rec_I, cmap='gray'),plt.xticks([]),plt.yticks([])
    plt.title(f'Rec_I-no.of singular values = {no_sing[i]}')
plt.tight_layout()
```

图 3.94 执行 SVD 的 Python 代码

本实验涉及使用 Python 实现 SVD。执行此任务的 Python 代码如图 3.94 所示，其仿真结果如图 3.95 所示。

## 推论

从图 3.94 和图 3.95 可以得出以下推论：

- 从图 3.94 可以推断，“np.linalg.svd”命令用于 SVD 计算，该命令从“numpy”线性代数库导入。
- 图 3.95 显示了前 15 个奇异值的平均能量分布，同时也可以看出奇异值是按降序排列的。
- 图 3.95 展示了使用有限数量的奇异值（分别为 5、10、15、20、25 以及全部奇异值）重建原始图像的结果。由此图可以得出结论：SVD 可用于图像或数据压缩。

### 练习

1. 编写一个 Python 代码来证明 DFT 矩阵是对称的。
2. 编写一个 Python 代码来说明 DCT 矩阵不是对称的。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_214_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_214_1.png)

图 3.95 SVD 的仿真结果

3. 生成一个 16 × 16 的棋盘格图案图像。第一个任务是将图像划分为 8 × 8 的子块，并对每个子块应用离散余弦变换 (DCT)。第二个任务是获取整个图像的 DCT。显示两种结果并评论观察到的结果。（分块处理 vs 整幅图像处理）。
4. 证明图像傅里叶变换的帕塞瓦尔关系。
5. 本练习的目的是验证“正弦函数”和“余弦函数”具有相同的幅度谱但不同的相位谱这一事实。
6. 对一个大小为 256 × 256 的黑色测试图像进行拉东变换。在黑色背景上，生成 10 条水平线。获取生成图像的正弦图并评论观察到的结果。
7. 在黑色背景 (256 × 256) 上生成一个半径为“20”的白色圆圈。使用“Haar”小波执行一级小波分解，以获得近似分量、水平细节、垂直细节和对角线细节。获取每个子带的能量并评论观察到的结果。
8. 交换两幅图像之间的小波近似系数。读取两幅图像，其中图像-1 是摄影师图像，图像-2 是时钟图像。使用“Haar”小波执行一级小波分解，为摄影师图像获得 LL1、LH1、HL1 和 HH1，为时钟图像获得 LL2、LH2、HL2 和 HH2。交换 LL1 和 LL2，执行逆小波变换并评论观察到的结果。
9. 交换两幅图像之间小波系数的水平、垂直和对角线细节。
10. 编写一个 Python 代码，对灰度图像应用 SVD，并将对角矩阵中的前五个奇异值置零，然后重建原始图像并评论观察到的结果。

### 客观题

1. 执行以下 Python 代码后，输出将是什么？

```python
import numpy as np
x=np.array([[1,1],[1,1]])
X=np.fft.fft2(x)
print(np.abs(X))
```

A. $\begin{bmatrix} 4 & 4 \\ -4 & -4 \end{bmatrix}$

B. $\begin{bmatrix} 4 & 4 \\ 4 & 4 \end{bmatrix}$

C. $\begin{bmatrix} 4 & 0 \\ 0 & 0 \end{bmatrix}$

D. $\begin{bmatrix} 4 & -4 \\ 4 & -4 \end{bmatrix}$

2. 如果执行以下 Python 代码，输出将是什么？

```python
import numpy as np
A=np.fft.fft(np.eye(4))
print(A)
```

A. $\begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & -j & -1 & j \\ 1 & -1 & 1 & -1 \\ 1 & j & -1 & -j \end{bmatrix}$

B. $\begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & 0 & -1 & 0 \\ 1 & -1 & 1 & -1 \\ 1 & 0 & -1 & 0 \end{bmatrix}$

C. $\begin{bmatrix} 1 & 1 & 1 & 1 \\ j & -j & j & -j \\ 1 & -1 & 1 & -1 \\ -j & j & -j & j \end{bmatrix}$

D. $\begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$

3. 执行以下 Python 代码后，矩阵“A”的秩将是多少？

```python
import numpy as np
from numpy.linalg import matrix_rank
N=8
A=np.fft.fft(np.eye(N))
print(matrix_rank(A))
```

A. 2

B. 4

C. 6

D. 8

4. 如果执行以下 Python 代码，变量“X”中将存储什么值？

```python
from scipy.fftpack import dct
import numpy as np
x=np.ones([2,2])
X=dct(dct(x.T,norm='ortho').T, norm='ortho')
```

A. $X = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$

B. $X = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$

C. $X = \begin{bmatrix} 3 & 0 \\ 0 & 0 \end{bmatrix}$

## 第4章
图像增强

### 学习目标

完成本章后，读者应能够

- 执行空间域图像增强
- 执行频率域图像增强
- 实现直方图均衡化、自适应直方图均衡化
- 实现同态滤波器
- 实现单尺度和多尺度Retinex算法

### 本章路线图

本章的路线图以流程图形式给出，如图4.1所示。

### 实验前问题

1.  图像增强的目标是什么？
2.  区分数字图像的亮度和对比度。
3.  什么是同时对比？
4.  如果一个8位图像（x[m, n]）经过图像反转变换得到输出图像（y[m, n]），输出图像（y[m, n]）与输入图像（x[m, n]）之间的数学关系是什么？
5.  什么是图像的直方图？它传达了什么信息？
6.  多个图像是否可能具有相同的直方图？请证明你的答案。
7.  从直方图出发，是否可能以唯一的方式重建图像？请证明你的答案。
8.  区分数字图像处理中的高通滤波器和高提升滤波器。
9.  什么是幂等操作？为什么直方图均衡化被认为是幂等操作？
10. 一个灰度图像被送入阈值化操作。输出图像的性质会是什么？
11. 均值滤波器会导致输入图像模糊。即使知道它会使图像模糊，为什么还要应用均值滤波器？其目的是什么？
12. 在同态滤波中，进行对数运算的目的是什么？
13. 列出基于频率域的图像滤波所涉及的步骤。
14. 一个图像在频率域中使用传递函数为 $H[k, l] = -4\pi^2(k^2 + l^2)$ 的滤波器进行滤波。解释滤波对输出图像的影响。
15. Retinex算法的原理是什么？Retinex算法有哪些类型？

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_4。

© 作者，根据与Springer Nature Singapore Pte Ltd.的独家许可，2025
S Esakkirajan 等，《*数字图像处理*》。
https://doi.org/10.1007/978-981-96-6382-8_4

#### 4.1 图像增强的目标

图像增强的目标是根据人类视觉感知改善图像的视觉质量，使增强后的图像能够为自动化系统进行高级处理和分析做好准备。图像的视觉质量可以通过去除不需要的噪声、边缘锐化、伪彩色处理、插值、几何操作等方法来改善。图像增强的结果由人类观察者主观评估。

图像增强可以通过两种主要方式实现：（1）空间域方法和（2）频率域方法。空间域技术基于对图像中像素的直接操作。频率域技术基于修改图像的系数。这在图4.1中进行了描述。空间域方法可以分类为点运算、掩模运算和基于直方图的运算。在频率域方法中，修改输入图像的频谱以实现低通、高通和带通滤波器。实现低通和高通滤波器的三种不同方法是理想滤波器、巴特沃斯滤波器和高斯滤波器。

#### 4.2 图像亮度

亮度是图像中一个像素相对于另一个像素的强度。可以通过为图像的每个像素增加一个常数值来提高图像的亮度。可以通过从图像的每个像素减去一个常数值来降低图像的暗度。

**实验4.1：改变图像的亮度**
在本实验中，读取输入图像，然后通过增加图像每个像素的强度来获得明亮的图像。通过降低图像每个像素的像素值来获得暗图像。执行此任务的Python代码如图4.2所示，相应的输出如图4.3所示。

```python
#Changing the brightness of the image
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('tstimage_brightness.jpg',0)
#Step 2: Increasing the brightness of the image
img1=img+115
#Step 3: Decreasing the brightness of the image
img2=img-15
#Step 4: Displaying the results
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,2),plt.imshow(img1,cmap='gray'),plt.title('Output image-1'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,3),plt.imshow(img2,cmap='gray'),plt.title('Output image-2'),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图4.2 改变图像亮度的Python代码

D. $X = \begin{bmatrix} 4 & 0 \\ 0 & 0 \end{bmatrix}$

5. 断言：图像的DCT系数是实数
原因：离散余弦变换的基函数是余弦函数

- A. 断言和原因都为真
- B. 断言为真，原因为假
- C. 断言为假，原因可能为真
- D. 断言和原因都为假

6. 陈述1：离散傅里叶变换（DFT）矩阵是对称的
陈述2：离散余弦变换（DCT）矩阵是对称的

- A. 陈述1和2都为真
- B. 陈述1为真，陈述2为假
- C. 陈述1为假，陈述2为真
- D. 陈述1和2都为假

7. JPEG压缩标准中使用的变换是

- A. 傅里叶变换
- B. 离散余弦变换
- C. 哈达玛变换
- D. 斜变换

8. 术语“sinogram”与以下哪项相关

- A. 傅里叶变换
- B. 哈达玛变换
- C. 拉东变换
- D. 离散余弦变换

9. 图像经过一级小波分解后的子带数量是

- A. 1
- B. 2
- C. 3
- D. 4

10. 二级小波分解和小波包分解后的子带数量分别是

- A. 8, 16
- B. 7, 16
- C. 7, 7
- D. 16, 16

11. 将第I组与第II组匹配

| 第I组 | 第II组 |
|---|---|
| P. 傅里叶变换 | I. 多分辨率分析 |
| Q. 离散余弦变换 | II. 用于检测图像中的形状 |
| R. 小波变换 | III. JPEG标准 |
| S. 霍夫变换 | IV. 系数为复数的变换 |

- A. P-I, Q-II, R-III, S-IV
- B. P-IV, Q-III, R-II, S-I
- C. P-IV, Q-III, R-I, S-II
- D. P-II, Q-I, R-III, S-IV

12. 具有执行图像多分辨率分析能力的变换是

- A. 离散傅里叶变换
- B. 离散余弦变换
- C. 哈达玛变换
- D. 小波变换

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | C | A | D | B | A | B | B | C | D | B | C | D |

### 实验前问题答案

1.  变换的两个需求是（1）变换是分析图像的工具，（2）变换允许从图像中提取信息。
2.  傅里叶变换的基函数是“复指数”函数。
3.  能量集中是指大部分图像能量必须集中在少数几个变换系数中。能量集中是图像压缩的一个重要特性。
4.  傅里叶变换可用于（1）执行图像滤波和（2）图像去噪。傅里叶变换也可用于检测数字图像中的周期性噪声。
5.  图像变换的两个基本特征是（1）变换应能表示广泛的图像类别，（2）变换应具有良好的能量集中特性，以及（3）应存在快速算法以使变换在计算上高效。
6.  小波变换具有执行图像多分辨率分析的能力。可以在不同尺度上分析图像。
7.  声纳图是不同角度投影的集合。拉东变换数据通常被称为声纳图。
8.  霍夫变换用于检测图像中的形状，如直线和圆。
9.  离散余弦变换（DCT）用于JPEG标准，小波变换用于JPEG2000标准。
10. 函数应该是振荡的。这意味着信号的平均值应等于零。函数的能量应该是有限的。

### 参考文献

1.  Alexander D. Poularikas, "Transforms and Applications Handbook", CRC Press, 2010.
2.  K.R. Rao and P.C. Yip, "The Transform and Data Compression Handbook", CRC Press, 2018.
3.  Anil K. Jain, "Fundamentals of Digital Image Processing", Pearson Education, 2015.
4.  Jae S. Lim, "Two Dimensional Signal and Image Processing", Prentice Hall, 1989.
5.  Richard Szeliski, "Computer Vision: Algorithms and Applications", Springer, 2011.

## 推断

从图4.2和图4.3中，可以得出以下结论：

-   从图4.2中可以观察到，对输入图像的每个像素值加上一个常数“115”，以增加图像的亮度。结果显示在图4.3的“输出图像-1”中。从结果可以观察到，图像的亮度增加了。
-   从图4.2中可以观察到，对输入图像的每个像素值减去一个常数“15”，以降低图像的亮度。结果显示在图4.3的“输出图像-2”中。从结果可以观察到，图像的亮度降低了。图像变得更暗。

#### 4.3 图像对比度

对比度是衡量图像中亮区和暗区之间亮度差异的指标。在低对比度图像中，图像值集中在一个狭窄的范围内。对比度增强技术试图改变像素值，使像素值分布在一个较宽的范围内。低对比度图像是由于光照不足、光学传感器的动态范围小以及雾、霾等自然现象造成的。从低对比度图像中提取信息很困难，因此有必要进行对比度增强。对比度增强为实时图像处理应用提供了有意义的信息。

##### 4.3.1 同时对比

人类视觉系统不具备对图像中灰度级的绝对感知。图像中某个区域的亮暗取决于其相邻区域的灰度级。这被称为同时对比。

###### 实验4.2：同时对比

本实验的目的是说明数字图像中的同时对比现象。说明该现象的Python代码如图4.4所示，相应的输出如图4.5所示。

### 推断

-   在所有三幅图像（即图像-1、图像-2和图像-3）中，内部方块的亮度是相同的。
-   在所有三幅图像中，内部方块的灰度级值均为100。
-   从图像-1到图像-3，内部方块看起来越来越暗，因为从图像-1到图像-3，背景越来越亮。

```python
#Simultaneous contrast
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of image 1
img1=np.zeros([256,256])
img1[108:148,108:148]=100
#Step 2: Generation of image 2
img2=np.zeros([256,256])
img2=img2+80
img2[108:148,108:148]=100
#Step 3: Generation of image 3
img3=np.zeros([256,256])
img3=img3+200
img3[108:148,108:148]=100
#Step 4: Displaying the results
plt.subplot(1,3,1),plt.imshow(img1,cmap='gray',vmin=0,vmax=256),plt.title('Image-1'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(img2,cmap='gray',vmin=0,vmax=256)
plt.title('Image-2'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(img3,cmap='gray',vmin=0,vmax=256),plt.title('Image-3'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图4.4 说明同时对比的Python代码

图4.5 同时对比的图示

因此，图像中某个区域的亮暗取决于其相邻区域的灰度级，这被称为同时对比。

###### 实验4.3：使用科夫卡-贝努西环说明同时对比

为了创建科夫卡-贝努西环，需要创建一个二分图像，其中图像的一部分是黑色，另一部分是白色。在二分图像中生成一个环，该环被称为科夫卡-贝努西环。生成科夫卡-贝努西环的Python代码如图4.6所示，相应的输出如图4.7所示。

```python
#Generation of the Koffka-Benussi ring
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of bipartite image
img=np.zeros([256,256])
img[:,0:127]=255;
m,n=img.shape
#Step 2: Ring in bipartite image
a=50    #Major axis
b=100   #Minor axis
for i in range(0,m):
    for j in range(0,n):
        d=(i-128)**2/(a**2)+(j-128)**2/(b**2)
        if (d>0.5) & (d<1):
            img[i,j]=128
#Step 3: Displaying the result
plt.imshow(img,cmap='gray',vmin=0,vmax=255),plt.title('The Koffka-Benussi ring'),
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

图4.6 生成科夫卡-贝努西环的Python代码

图4.7 科夫卡-贝努西环

```python
#Contrast enhancement
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img_in=cv2.imread('tstimage_contrast.jpg',0)
#Step 2: Changing the contrast of the image
contrast=2
brightness=0
img_out = cv2.addWeighted(img_in, contrast, img_in, 0, brightness)
#Step 3: Displaying the results
plt.figure(figsize=(8, 6)),plt.subplot(1,2,1),plt.imshow(img_in,cmap='gray')
plt.title('Input image'),plt.axis('off'),plt.subplot(1,2,2),
plt.imshow(img_out,cmap='gray'),plt.title('Output image'),plt.axis('off')
plt.tight_layout()
```

图4.8 执行对比度增强的Python代码

### 推断

-   同一个环设置在二分背景上，在图像的两个部分看起来不同。
-   这说明灰度被视为一种主观现象。

##### 4.3.2 对比度增强

对比度增强通过增强物体与其背景之间的亮度差异来改善图像的视觉质量。

**实验4.4：对比度增强**

执行对比度增强的Python代码如图4.8所示，相应的输出如图4.9所示。图像增强有不同的方法，例如对比度拉伸、直方图均衡化、自适应直方图均衡化等。本实验说明了使用“cv2”库中内置的“addWeighted”函数来执行对比度增强。

### 推断

-   输入图像是低对比度图像。
-   使用“cv2”库中内置的“addWeighted”函数来增加输入图像的对比度。
-   输出图像比输入图像具有更好的对比度。

图4.9 对比度增强的结果

#### 4.4 灰度级变换

如果 $x[m, n]$ 和 $y[m, n]$ 分别表示输入图像和输出图像，则灰度级变换表示为

$y[m,n] = T\{x[m,n]\}$ (4.1)

在上述表达式中，“T”表示输入图像和输出图像之间的映射。映射可以是线性的、非线性的或分段线性的。线性映射的例子包括恒等运算和图像取反。非线性映射的例子包括对数变换和幂律变换。分段线性映射的例子包括对比度拉伸和灰度级切割。

##### 4.4.1 恒等运算

如果 $x[m, n]$ 表示输入图像，$y[m, n]$ 表示输出图像，则恒等运算表示为

$y[m,n] = x[m,n]$ (4.2)

表达式(4.2)表明输出图像与输入图像完全相同。此运算类似于电子学中的“电压跟随器或缓冲器”，其中输出信号与输入信号完全相同。

```python
#Identity transformation
import numpy as np
import matplotlib.pyplot as plt
# plot the identity transformation
x = np.arange(256)
y = x
plt.figure()
plt.plot(x,y),plt.xlabel('Input gray level'),
plt.ylabel('Output gray level')
plt.title('Transformation: y[m,n] = x[m,n]')
```

(a) Python代码

(b) 图形表示

图4.10 执行恒等运算的Python代码：(a) Python代码，(b) 图形表示

###### 实验4.5：恒等运算

执行此恒等变换的Python代码如图4.10a所示，相应的输出如图4.10b所示。现在将此恒等变换应用于输入图像以获得输出图像。此任务的Python代码如图4.11a所示，其仿真结果显示在图4.11b中。

### 推断

-   通过观察图4.11b，可以解释输出图像与输入图像相似。

##### 4.4.2 反转变换

对于8位图像（x[m, n]），反转变换表示为

$y[m,n] = 255 - x[m,n]$ (4.3)

图像取反增强了嵌入在暗区中的白色或灰色细节。

###### 实验4.6：反转变换

绘制反转变换的Python代码如图4.12a所示，相应的输出如图4.12b所示。使用图4.13a中给出的Python代码将此反转变换应用于摄影师图像，其仿真结果如图4.13b所示。

### 推断

-   从图4.13b中可以观察到，灰度级“黑色”变为“白色”，反之亦然。
-   这相当于“非门”运算，其中输入“0”导致输出“1”，反之亦然。

#### 4.4 灰度级变换

##### 4.4.3 对数变换

对数变换将一小段低输入灰度级值映射到更宽的输出值范围。对数变换的表达式为

$$y[m,n] = C \log(1 + x[m,n])$$ (4.4)

其中

$$C = \frac{255}{\log(1 + 255)}$$ (4.5)

对数变换压缩了像素值变化范围大的图像的动态范围。

###### 实验 4.7：对数变换

执行对数变换的 Python 代码如图 4.14 所示，相应的输出如图 4.15 所示。

```python
#Logarithmic transformation
import numpy as np
import matplotlib.pyplot as plt
# plot the negative transformation
x = np.arange(256)
c=255/np.log(1+255)
y = c*np.log(1+x)
plt.figure()
plt.plot(x,y),plt.xlabel('Input gray level'),
plt.ylabel('Output gray level')
plt.title('Logarithmic transformation: y[m,n]=clog(1+x[m,n])')
```

图 4.14 执行对数变换的 Python 代码

图 4.15 图 4.14 所示 Python 代码的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_231_0.png)

将此对数变换应用于输入摄像机图像的 Python 代码如图 4.16 所示，相应的输出如图 4.17 所示。

```python
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step 1: Read the input image
input_img=cv2.imread('cameraman.tif',0)
M,N = input_img.shape
#Step 2: Template for the output image
out_img=np.zeros((M,N))
c=255/np.log(1+255)
#Step 3: Applying the gray level transformation
for m in range(M):
    for n in range(N):
        out_img[m,n] = c*np.log(1+input_img[m,n])
plt.subplot(1,2,1),plt.imshow(input_img,cmap='gray'),plt.title('Input image'),
plt.axis('off'),plt.subplot(1,2,2),plt.imshow(out_img,cmap='gray'),
plt.title('Output image'),plt.axis('off')
plt.tight_layout()
```

**图 4.16** 执行对数变换的 Python 代码

**图 4.17** 图 4.16 所示 Python 代码的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_232_0.png)

推断

- 从图 4.17 可以推断，与较高的像素值相比，图像中的暗像素被扩展了。

##### 4.4.4 幂律变换

幂律变换也称为“伽马变换”。它使用幂律函数来增强图像的像素强度。这种技术用途广泛，允许增强图像中的特定细节。

幂律变换的数学模型为

$$y[m,n] = c \times x[m,n]^\gamma$$ (4.6)

其中“c”代表缩放因子或常数，可通过公式 (4.5) 计算，$\gamma$ 表示幂律因子，$x$ 和 $y$ 分别表示输入和输出图像。

如果 $\gamma$ 的值大于 1，它会拉伸较亮区域的对比度，并压缩较暗区域的像素强度。类似地，如果 $\gamma$ 的值小于 1，它会增强对比度并压缩较亮区域的强度。

###### 实验 4.8：幂律变换

本实验讨论了使用 Python 生成幂律变换的图形曲线，并展示了幂律变换对摄像机图像的影响。执行幂律变换的 Python 代码如图 4.18a 所示，相应的输出如图 4.18b 所示。

```python
#Power law transformation
import numpy as np
import matplotlib.pyplot as plt
x = np.arange(256)
c=255/np.log(1+255)
gamma=0.5
y=c*x**gamma
plt.figure()
plt.plot(x,y),plt.xlabel('Input gray level'),
plt.ylabel('Output gray level')
plt.title('Power law transformation:
y[m,n]=cx[m,n]$\gamma$')
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_233_0.png)

(a) Python 代码

(b) 图形形式

图 4.18 幂律变换：(a) Python 代码，(b) 图形形式

将幂律变换应用于 gamma = 0.5 和 1.5 的输入摄像机图像，其实验结果在本实验中进行了讨论。执行幂律变换的 Python 代码如图 4.19 所示，相应的输出如图 4.20 所示。

```python
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step 1: Read the input image
input_img=cv2.imread('cameraman.tif',0)
M,N = input_img.shape
#Step 2: Template for the output image
out_img=np.zeros((M,N))
c=255/np.log(1+255)
gamma=[.5,2.5]
plt.figure(1)
plt.subplot(1,3,1),plt.imshow(input_img,cmap='gray'),plt.title('Input image'),plt.axis('off')
#Step 3: Applying the gray level transformation
for i in range(len(gamma)):
    for m in range(M):
        for n in range(N):
            out_img[m,n] = c*input_img[m,n]**gamma[i]
    plt.figure(1),plt.subplot(1,3,i+2),plt.imshow(out_img,cmap='gray'),
    plt.title(f'Output: Gamma = {gamma[i]}'),plt.axis('off')
plt.tight_layout()
```

图 4.19 执行幂律变换的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_234_0.png)

图 4.20 幂律变换结果

### 推断

从本实验可以得出以下推断：

- 伽马值为 0.5（即小于“1”）：使输入图像变亮。
- 伽马值为 2.5（即大于“1”）：使输入图像变暗。

##### 4.4.5 灰度级切割

灰度级切割可分为 (1) 不带背景的灰度级切割 和 (2) 带背景的灰度级切割。

###### 实验 4.9：不带背景的灰度级切割

此方法将灰度图像转换为二值图像。也就是说，输出图像仅取两个值（0 和 255）。执行不带背景的灰度级切割的 Python 代码及其仿真结果如图 4.21 所示。

将此不带背景的灰度级切割应用于输入摄像机图像的 Python 代码如图 4.22 所示，相应的输出如图 4.23 所示。

### 推断

- 从图 4.23 可以观察到，输出图像的变化仅为黑白。图像的背景被完全移除。

###### 实验 4.10：带背景的灰度级切割

此方法仅将设定的灰度级范围切割为白色（即 255），其余灰度级保持不变。因此，它被称为带背景的灰度级切割。执行带背景的灰度级切割的 Python 代码如图 4.24a 所示，相应的输出如图 4.24b 所示。从图 4.24b 可以观察到，除了从 100 (T1) 到 150 (T2) 的区间外，输入和输出灰度级是相同的。

#### 4.4 灰度级变换

###### 不含背景的灰度级切片

```python
import numpy as np
import matplotlib.pyplot as plt
x = np.arange(256)
y=np.zeros(len(x))
T1, T2=100,150
for i in range(0,256):
    if T1 < x[i] < T2:
        y[i]=255
plt.figure(),plt.plot(x,y),
plt.xlabel('Input gray level'),
plt.ylabel('Output gray level')
plt.title('Gray level slicing without background')
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_235_0.png)

(a) Python 代码

(b) 图形表示

图 4.21 不含背景的灰度级切片：(a) Python 代码，(b) 图形表示

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img_in = cv2.imread('cameraman.tif',0)
m,n=img_in.shape
img_out=np.copy(img_in)
T1=100
T2=150
for i in range(0,m):
    for j in range(0,n):
        if T1 < img_in[i,j] < T2:
            img_out[i,j]=255
        else:
            img_out[i,j]=0
plt.subplot(1,2,1),plt.imshow(img_in,cmap='gray'),plt.title('Input Image')
plt.axis('off'),plt.subplot(1,2,2),plt.imshow(img_out,cmap='gray'),
plt.axis('off'),plt.title('Gray level slicing without background')
plt.tight_layout()
```

图 4.22 应用于输入图像的不含背景的灰度级切片

![](img/f88e6a966edb922bd0b2ae87662c6c4b_236_0.png)

图 4.23 图 4.22 所示 Python 代码的结果

###### 含背景的灰度级切片

```python
import numpy as np
import matplotlib.pyplot as plt
x = np.arange(256)
y=np.copy(x)
T1, T2=100, 150
for i in range(0,256):
    if T1 < x[i] < T2:
        y[i]=255
    else:
        y[i]=x[i]
plt.plot(x,y),plt.xlabel('Input gray level'),
plt.ylabel('Output gray level')
plt.title('Gray level slicing with background')
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_236_1.png)

(a) Python 代码

(b) 图形表示

图 4.24 含背景的灰度级切片：(a) Python 代码，(b) 图形表示

将这种含背景的灰度级切片应用于以 Cameraman 图像作为输入的 Python 代码如图 4.25 所示，相应的输出如图 4.26 所示。

#### 推论

从本实验中可以得出以下推论：

- 从图 4.24b 可以推断，背景区域呈线性变换形式，而需要高亮显示的区域则呈非线性形式。
- 从图 4.26 可以确认，含背景的灰度级切片的输出保留了背景区域原样，而前景区域则以白色表示。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img_in = cv2.imread('cameraman.tif',0)
m,n=img_in.shape
img_out=np.copy(img_in)
T1,T2=100,150
for i in range(0,m):
    for j in range(0,n):
        if T1 < img_in[i,j] < T2:
            img_out[i,j]=255
        else:
            img_out[i,j]=img_in[i,j]
plt.subplot(1,2,1),plt.imshow(img_in,cmap='gray'),plt.title('Input image')
plt.axis('off'),plt.subplot(1,2,2),plt.imshow(img_out,cmap='gray'),
plt.title('Output image'),plt.axis('off')
```

**图 4.25** 应用于输入图像的含背景的灰度级切片

![](img/f88e6a966edb922bd0b2ae87662c6c4b_237_0.png)

**图 4.26** 图 4.25 所示 Python 代码的结果

##### 4.4.6 分段线性对比度拉伸

在分段线性对比度拉伸中，通过拉伸强度值以填充整个动态范围来提高输入图像的对比度。对于 8 位图像，$L = 256$。$x$ 轴表示输入图像的灰度级，$y$ 轴表示输出图像的灰度级。分段线性对比度拉伸图如图 4.27 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_238_0.png)

图中有三条线：一条从 0 到 “a”，下一条从 “a” 到 “b”，第三条从 “b” 到 “L – 1”。这三条线的斜率分别表示为 “α”、“β” 和 “δ”。从图中可以观察到，输入图像灰度级从 “a” 到 “b” 的微小变化会导致输出图像灰度级从 “v” 到 “w” 的较大变化。输入图像 (x) 与输出图像 (y) 之间的关系由下式给出

$$y = \begin{cases} \alpha x, & \text{for } 0 \le x < a \\ \beta (x - a) + v, & \text{for } a \le x < b \\ \delta (x - b) + w, & \text{for } b \le x < L - 1 \end{cases}$$ (4.7)

直线斜率的表达式由下式给出

$$\alpha = \frac{v}{a}$$ (4.8)

$$\beta = \frac{w - v}{b - a}$$ (4.9)

以及

$$\delta = \frac{L - 1 - w}{L - 1 - b}$$ (4.10)

###### 实验 4.11：分段线性对比度增强的实现

本实验旨在 Python 环境中实现分段线性对比度增强。执行分段线性对比度增强的 Python 代码如图 4.28 所示，相应的输出如图 4.29 所示。

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
img=cv2.imread('testimg5.jpg',0)
enhanced_img = np.zeros_like(img)
a, b = 50, 200
v, w = 70, 120
alpha = v/a
beta= (w-v)/(b-a)
delta= (255-w)/(255-b)
for i in range(img.shape[0]):
    for j in range(img.shape[1]):
        if img[i, j] < a:
            enhanced_img[i, j] = alpha*img[i, j]
        elif img[i, j] < b:
            enhanced_img[i, j] = beta*(img[i, j] - a) + v
        else:
            enhanced_img[i, j] = delta*(img[i, j] - b) + w
plt.subplot(1, 2, 1),plt.imshow(img, cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1, 2, 2),plt.imshow(enhanced_img, cmap='gray'),plt.title('Output image'),plt.axis('off')
plt.tight_layout()
```

**图 4.28** 执行分段线性对比度拉伸的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_240_0.png)

**图 4.29** 图 4.28 所示 Python 代码的结果

#### 推论

- 由于对比度拉伸，输出图像比输入图像更亮。
- 这是因为对比度拉伸增加了输入图像中灰度级的动态范围，以获得视觉质量更好的输出图像。

#### 4.5 位平面切片

数字图像中的像素以位的形式表示。对于数字图像的 *n* 位表示，与特定位位置对应的空间图称为图像的位平面。位平面 “*n* − 1” 对应最高有效位 (MSB)，位平面 “0” 对应最低有效位 (LSB)。自然图像中的信息量从 MSB 到 LSB 递减。

##### 实验 4.12：图像位平面的提取

本实验的目标是提取输入灰度图像的 8 个位平面。

执行此任务的 Python 代码如图 4.30 所示，相应的输出如图 4.31 所示。

#### 推论

- 从图 4.31 可以推断，图像的大部分信息位于高位平面。

##### 实验 4.13：从位平面重建图像

读取输入图像并提取其 8 个位平面。提取位平面后，仅使用 MSB 平面和 LSB 平面重建图像，并同时使用 LSB 和 MSB 平面。执行位平面提取以及使用 MSB、LSB 和两者位平面进行图像重建的 Python 代码如图 4.32 所示，相应的输出如图 4.33 所示。

#### 推论

从图 4.33 可以得出以下推论：

- 使用 MSB 位平面重建的图像与输入图像相似。
- 使用 LSB 位平面重建的图像类似于噪声图像。
- MSB 位平面携带有关图像的重要信息。

##### 实验 4.14：组合两幅图像的位平面

本实验的目标是组合两幅输入图像的位平面以创建新图像。图像-1 和图像-2 的位平面交替组合，以获得新图像的位平面，如图 4.34 所示。

## 位平面的提取

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)

# Step 2: Extracting the 8 bit planes
bp_0 = np.mod(img, 2)
bp_1 = np.mod(np.floor(img / 2), 2)
bp_2 = np.mod(np.floor(img / 4), 4)
bp_3 = np.mod(np.floor(img / 8), 8)
bp_4 = np.mod(np.floor(img / 16), 16)
bp_5 = np.mod(np.floor(img / 32), 32)
bp_6 = np.mod(np.floor(img / 64), 64)
bp_7 = np.mod(np.floor(img / 128), 128)

# Step 3: Displaying the result
plt.figure(figsize=(8, 4))
plt.subplot(2, 4, 1)
plt.imshow(bp_0, cmap='gray')
plt.title('Bit plane-0')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 2)
plt.imshow(bp_1, cmap='gray')
plt.title('Bit plane-1')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 3)
plt.imshow(bp_2, cmap='gray')
plt.title('Bit plane-2')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 4)
plt.imshow(bp_3, cmap='gray')
plt.title('Bit plane-3')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 5)
plt.imshow(bp_4, cmap='gray')
plt.title('Bit plane-4')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 6)
plt.imshow(bp_5, cmap='gray')
plt.title('Bit plane-5')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 7)
plt.imshow(bp_6, cmap='gray')
plt.title('Bit plane-6')
plt.xticks([])
plt.yticks([])

plt.subplot(2, 4, 8)
plt.imshow(bp_7, cmap='gray')
plt.title('Bit plane-7')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

图 4.30 提取图像位平面的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_241_0.png)

图 4.31 图像的位平面

## 从位平面重建图像

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('Clock.tiff', 0)

# Step 2: Extracting the 8 bit planes
bp_0 = np.mod(img, 2)
bp_1 = np.mod(np.floor(img / 2), 2)
bp_2 = np.mod(np.floor(img / 4), 4)
bp_3 = np.mod(np.floor(img / 8), 8)
bp_4 = np.mod(np.floor(img / 16), 16)
bp_5 = np.mod(np.floor(img / 32), 32)
bp_6 = np.mod(np.floor(img / 64), 64)
bp_7 = np.mod(np.floor(img / 128), 128)

# Step 3: Reconstructed image
r1 = bp_7 * (2**7)  # Reconstructed image using MSB plane
r2 = bp_0 * (2**0)  # Reconstructed image using LSB plane
r3 = r1 + r2  # Reconstructed image using MSB+ LSB plane

# Step 4: Displaying the result
plt.figure(figsize=(8, 6))
plt.subplot(1, 4, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 4, 2)
plt.imshow(r1, cmap='gray')
plt.title('RI: MSB plane')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 4, 3)
plt.imshow(r2, cmap='gray')
plt.title('RI: LSB plane')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 4, 4)
plt.imshow(r3, cmap='gray')
plt.title('RI: MSB+LSB plane')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

图 4.32 从位平面重建图像的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_242_0.png)

图 4.33 从位平面重建图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_243_0.png)

**图 4.34** 交替组合两幅图像的位平面

从图 4.34 可以观察到，图像-1和图像-2都有8个位平面。图中，“BP”代表“位平面”。首先，提取图像-1和图像-2的8个位平面（BP-0到BP-7）。通过将图像-1的奇数位平面与图像-2的偶数位平面组合，得到一幅新图像。执行上述任务的Python代码如图 4.35 所示，相应的输出如图 4.36 所示。

### 推断

- 图像-1是“摄影师图像”，图像-2是“稻米图像”。
- 通过组合图像-1和图像-2的位平面得到一幅新图像。新图像的奇数位平面（BP-1、BP-3、BP-5和BP-7）来自图像-1，而偶数位平面（BP-0、BP-2、BP-4和BP-6）来自图像-2。
- 新图像的视觉外观类似于图像-1和图像-2的混合版本。

##### 实验 4.15：修改上述程序，使新图像的低位位平面来自图像-1，高位位平面来自图像-2，并对观察到的结果进行评论

本实验修改了图 4.35 中给出的Python代码，以组合来自图像-1的低位位平面和来自图像-2的高位位平面来形成新图像，修改后的Python代码如图 4.37 所示，其相应的输出如图 4.38 所示。

```python
# Combining bitplane of two images
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the first image
img1 = cv2.imread('cameraman.tif', 0)

# Step 2: Extract the eight bitplanes of image-1
bpc_0 = np.mod(img1, 2)
bpc_1 = np.mod(np.floor(img1 / 2), 2)
bpc_2 = np.mod(np.floor(img1 / 4), 4)
bpc_3 = np.mod(np.floor(img1 / 8), 8)
bpc_4 = np.mod(np.floor(img1 / 16), 16)
bpc_5 = np.mod(np.floor(img1 / 32), 32)
bpc_6 = np.mod(np.floor(img1 / 64), 64)
bpc_7 = np.mod(np.floor(img1 / 128), 128)

# Step 3: Read the second image
img2 = cv2.imread('rice.tif', 0)

# Step 4: Extract the eight bitplanes of image-2
bpl_0 = np.mod(img2, 2)
bpl_1 = np.mod(np.floor(img2 / 2), 2)
bpl_2 = np.mod(np.floor(img2 / 4), 4)
bpl_3 = np.mod(np.floor(img2 / 8), 8)
bpl_4 = np.mod(np.floor(img2 / 16), 16)
bpl_5 = np.mod(np.floor(img2 / 32), 32)
bpl_6 = np.mod(np.floor(img2 / 64), 64)
bpl_7 = np.mod(np.floor(img2 / 128), 128)

# Step 5: New image using bitplanes of image-1 and image-2
img_new = bpc_7 * 128 + bpl_6 * 64 + bpl_5 * 32 + bpl_4 * 16 + bpc_3 * 8 + bpl_2 * 4 + bpc_1 * 2 + bpl_0

# Step 6: Displaying the result
plt.subplot(1, 3, 1)
plt.imshow(img1, cmap='gray')
plt.title('Image-1')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(img2, cmap='gray')
plt.title('Image-2')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(img_new, cmap='gray')
plt.title('New image')
plt.axis('off')

plt.tight_layout()
```

图 4.35 组合两幅图像位平面的Python代码

### 推断

- 新图像类似于图像-2，因为新图像的高位位平面来自“稻米图像”。

##### 实验 4.16：修改程序，使新图像的高位位平面来自图像-1（即“摄影师图像”），低位位平面来自图像-2（即“稻米图像”）

本实验修改了图 4.35 中给出的Python代码，以组合来自图像-1的高位位平面和来自图像-2的低位位平面来形成新图像，修改后的Python代码如图 4.39 所示，其相应的输出如图 4.40 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_245_0.png)

图 4.36 图 4.35 所示Python代码的结果

```python
# Combining bitplane of two images
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the first image
img1 = cv2.imread('cameraman.tif', 0)

# Step 2: Extract the eight bitplanes of image-1
bpc_0 = np.mod(img1, 2)
bpc_1 = np.mod(np.floor(img1 / 2), 2)
bpc_2 = np.mod(np.floor(img1 / 4), 4)
bpc_3 = np.mod(np.floor(img1 / 8), 8)
bpc_4 = np.mod(np.floor(img1 / 16), 16)
bpc_5 = np.mod(np.floor(img1 / 32), 32)
bpc_6 = np.mod(np.floor(img1 / 64), 64)
bpc_7 = np.mod(np.floor(img1 / 128), 128)

# Step 3: Read the second image
img2 = cv2.imread('rice.tif', 0)

# Step 4: Extract the eight bitplanes of image-2
bpl_0 = np.mod(img2, 2)
bpl_1 = np.mod(np.floor(img2 / 2), 2)
bpl_2 = np.mod(np.floor(img2 / 4), 4)
bpl_3 = np.mod(np.floor(img2 / 8), 8)
bpl_4 = np.mod(np.floor(img2 / 16), 16)
bpl_5 = np.mod(np.floor(img2 / 32), 32)
bpl_6 = np.mod(np.floor(img2 / 64), 64)
bpl_7 = np.mod(np.floor(img2 / 128), 128)

# Step 5: New image using bitplanes of image-1 and image-2
img_new = bpl_7 * 128 + bpl_6 * 64 + bpl_5 * 32 + bpl_4 * 16 + bpc_3 * 8 + bpc_2 * 4 + bpc_1 * 2 + bpc_0

# Step 6: Displaying the result
plt.subplot(1, 3, 1)
plt.imshow(img1, cmap='gray')
plt.title('Image-1')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(img2, cmap='gray')
plt.title('Image-2')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(img_new, cmap='gray')
plt.title('New image')
plt.axis('off')

plt.tight_layout()
```

图 4.37 通过组合两幅图像的位平面获得新图像的Python代码

#### 4.5 位平面切片

227

![](img/f88e6a966edb922bd0b2ae87662c6c4b_246_0.png)

图 4.38 图 4.37 所示Python代码的结果

```python
# Combining bitplane of two images
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Read the first image
img1 = cv2.imread('cameraman.tif', 0)

# Step 2: Extract the eight bitplanes of image-1
bpc_0 = np.mod(img1, 2)
bpc_1 = np.mod(np.floor(img1 / 2), 2)
bpc_2 = np.mod(np.floor(img1 / 4), 4)
bpc_3 = np.mod(np.floor(img1 / 8), 8)
bpc_4 = np.mod(np.floor(img1 / 16), 16)
bpc_5 = np.mod(np.floor(img1 / 32), 32)
bpc_6 = np.mod(np.floor(img1 / 64), 64)
bpc_7 = np.mod(np.floor(img1 / 128), 128)

# Step 3: Read the second image
img2 = cv2.imread('rice.tif', 0)

# Step 4: Extract the eight bitplanes of image-2
bpl_0 = np.mod(img2, 2)
bpl_1 = np.mod(np.floor(img2 / 2), 2)
bpl_2 = np.mod(np.floor(img2 / 4), 4)
bpl_3 = np.mod(np.floor(img2 / 8), 8)
bpl_4 = np.mod(np.floor(img2 / 16), 16)
bpl_5 = np.mod(np.floor(img2 / 32), 32)
bpl_6 = np.mod(np.floor(img2 / 64), 64)
bpl_7 = np.mod(np.floor(img2 / 128), 128)

# Step 5: New image using bitplanes of image-1 and image-2
img_new = bpc_7 * 128 + bpc_6 * 64 + bpc_5 * 32 + bpc_4 * 16 + bpl_3 * 8 + bpl_2 * 4 + bpl_1 * 2 + bpl_0

# Step 6: Displaying the result
plt.subplot(1, 3, 1)
plt.imshow(img1, cmap='gray')
plt.title('Image-1')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(img2, cmap='gray')
plt.title('Image-2')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(img_new, cmap='gray')
plt.title('New image')
plt.axis('off')

plt.tight_layout()
```

图 4.39 组合两幅图像位平面的Python代码

#### 4.6 图像的直方图

直方图是灰度级与该灰度级出现频率的关系图。直方图不提供任何关于像素位置的信息；因此，两幅不同的图像可能具有相同的直方图。

**实验 4.17：使用“Matplotlib”库绘制图像直方图**
以下 Python 代码使用“matplotlib”库中的内置函数来绘制灰度图像的直方图。Python 代码如图 4.41 所示，相应的输出如图 4.42 所示。

```python
# 灰度图像的直方图
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('cameraman.tif',0)
plt.subplot(1,2,1),plt.imshow(img,cmap='gray')
plt.title('Image'),plt.axis('off')
plt.subplot(1,2,2),plt.hist(img.ravel(),bins = 256, range = [0,256])
plt.xlabel('Gray level'),plt.ylabel('Freq of Occurrence')
plt.title('Histogram of the image')
plt.tight_layout()
```
图 4.41 绘制灰度图像直方图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_248_0.png)

图 4.42 图 4.41 所示 Python 代码的输出结果

### 推论

- 在图 4.41 中，命令“img.ravel()”用于将二维数组展平为一维数组。
- 图 4.42 显示了摄像师图像的直方图。

**实验 4.18：使用“cv2”库绘制图像直方图**
“cv2”库中的内置函数“calcHist”可用于绘制给定图像的直方图。使用内置函数“calcHist”绘制“摄像师图像”直方图的 Python 代码如图 4.43 所示，相应的输出如图 4.44 所示。

```python
# 使用CV2库绘制直方图
import cv2
import matplotlib.pyplot as plt
#步骤 1：读取图像
img=cv2.imread('cameraman.tif',0)
#步骤 2：获取直方图
histogram = cv2.calcHist([img], [0], None, [256], [0, 256])
#步骤 3：显示结果
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Image'),plt.axis('off')
plt.subplot(1,2,2),plt.plot(histogram),plt.title('Histogram of the image'),
plt.xlabel('Gray level'),plt.ylabel('Freq of Occurrence')
plt.tight_layout()
```
**图 4.43** 获取灰度图像直方图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_249_0.png)

**图 4.44** 灰度图像的直方图

### 推论

- 内置函数“calcHist”用于绘制灰度图像的直方图。
- 此内置函数接受输入图像并返回输入图像的直方图。

**实验 4.19：两幅不同的图像可能具有相同的直方图**
本实验的目的是证明两幅不同的图像可能具有相同的直方图。为了说明这一事实，取输入图像并将其上下翻转以获得新图像。绘制原始图像和翻转后的图像后，观察到两者的直方图相同。执行此任务的 Python 代码如图 4.45 所示，相应的输出如图 4.46 所示。

```python
# 两幅不同图像具有相同的直方图
import cv2
import matplotlib.pyplot as plt
#步骤 1：读取图像
img1=cv2.imread('cameraman.tif',0)
img2=img1[::-1]
#步骤 2：获取直方图
histogram1 = cv2.calcHist([img1], [0], None, [256], [0, 256])
histogram2 = cv2.calcHist([img2], [0], None, [256], [0, 256])
#步骤 3：显示结果
plt.figure(figsize=(8,6)),plt.subplot(2,2,1),plt.imshow(img1,cmap='gray')
plt.title('Image-1'),plt.axis('off'),plt.subplot(2,2,2),plt.plot(histogram1)
plt.title('Histogram of the image'),plt.xlabel('Gray level'),plt.ylabel('Freq of occurrence')
plt.subplot(2,2,3),plt.imshow(img2,cmap='gray'),plt.title('Image-2'),plt.axis('off')
plt.subplot(2,2,4),plt.plot(histogram2),plt.title('Histogram of the image')
plt.xlabel('Gray level'),plt.ylabel('Freq of occurrence')
plt.tight_layout()
```
图 4.45 说明两幅不同图像可能具有相同直方图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_250_0.png)

图 4.46 图 4.45 所示 Python 代码的输出结果

### 推论

- 从图 4.46 可以观察到，图像 1 和图像 2 是不同的，但它们的直方图是相同的。
- 原因是直方图仅提供图像灰度级的出现频率，不提供任何关于像素位置的信息。

**实验 4.20：多幅图像可能具有相同的直方图**
本实验的目的是说明多幅图像可能具有相同的直方图。为了证明这一事实，生成了三幅不同的测试图像，并发现它们的直方图相同。说明上述问题陈述的 Python 代码如图 4.47 所示，相应的输出如图 4.48 所示。

```python
# 不同图像具有相同的直方图
import numpy as np
import matplotlib.pyplot as plt
import cv2
#步骤 1：生成测试图像 1
img=20+np.zeros([256,256])
img[:,0:127]=150
#步骤 2：生成测试图像 2
img1=20+np.zeros([32,32])
img2=150+np.zeros([32,32])
img3=cv2.hconcat([img1,img2,img1,img2,img1,img2,img1,img2])
img4=cv2.hconcat([img2,img1,img2,img1,img2,img1,img2,img1])
img5=cv2.vconcat([img3,img4])
img6=cv2.vconcat([img3,img4])
img7=cv2.vconcat([img5,img6])
img8=cv2.vconcat([img7,img7])
#步骤 3：生成测试图像 3
img_1=20+np.zeros([64,64])
img_2=150+np.zeros([64,64])
img_3=cv2.hconcat([img_1,img_2,img_1,img_2])
img_4=cv2.hconcat([img_2,img_1,img_2,img_1])
img_5=cv2.vconcat([img_3,img_4])
img_6=cv2.vconcat([img_5,img_5])
#步骤 3：显示图像和直方图
plt.figure(figsize=(8, 8)),plt.subplot(3,2,1),plt.imshow(img,cmap='gray',vmin=0,vmax=255)
plt.title('Test image 1'),plt.xticks([]),plt.yticks([]),plt.subplot(3,2,2),
plt.hist(img.ravel(),bins=256,range=[0,256]),plt.title('Histogram 1'),plt.xlabel('Gray level'),
plt.ylabel('Freq of Occurrence'),plt.subplot(3,2,3),
plt.imshow(img8,cmap='gray',vmin=0,vmax=255),plt.title('Test image 2'),plt.xticks([]),
plt.yticks([]),plt.subplot(3,2,4),plt.hist(img8.ravel(),bins=256,range=[0,256])
plt.title('Histogram 2'),plt.xlabel('Gray level'),plt.ylabel('Freq of Occurrence'),plt.subplot(3,2,5),
plt.imshow(img_6,cmap='gray',vmin=0,vmax=255),plt.title('Test image 3'),plt.xticks([]),
plt.yticks([]),plt.subplot(3,2,6),plt.hist(img_6.ravel(),bins=256,range=[0,256])
plt.title('Histogram 3'),plt.xlabel('Gray level'),plt.ylabel('Freq of Occurrence')
plt.tight_layout()
```
图 4.47 说明多幅图像可能具有相同直方图的 Python 代码

### 推论

从图 4.48 可以得出以下推论：

- 测试图像 1、2 和 3 是不同的。尽管测试图像 1、2 和 3 大致属于棋盘格图案，但它们的外观是不同的。
- 这三幅图像的直方图是相同的。这说明了多幅图像可能具有相同直方图的事实。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_252_0.png)

图 4.48 图 4.47 所示 Python 代码的输出结果

**实验 4.21：明亮和黑暗图像的直方图**
本实验的目的是观察原始图像及其更亮和更暗版本的直方图。通过向输入图像添加一个常数值来创建更亮的图像。通过从输入图像的每个像素中减去一个常数值来创建更暗的图像。然后绘制原始图像、更亮图像和更暗图像的直方图。执行问题陈述中提到的任务的 Python 代码如图 4.49 所示，相应的输出如图 4.50 所示。

### 推论

从本实验可以得出以下观察结果：

- 读取输入图像，并通过向图像中的每个像素添加“50”来获得增亮后的图像。
- 通过从输入图像的每个像素中减去“30”来获得变暗后的图像。

## 明暗图像的直方图

```python
import cv2
import matplotlib.pyplot as plt
import numpy as np

# Step 1: Reading the input image
img1 = cv2.imread('tstimg.jpg', 0)

# Step 2: Increasing the brightness of the image
img2 = img1 + 50
img2 = np.clip(img2.astype(np.uint8) + 50, 50, 255).astype(np.uint8)

# Step 3: Decreasing the brightness of the image
img3 = img1 - 30
img3 = np.clip(img3.astype(np.uint8) - 30, 0, 255 - 30).astype(np.uint8)

# Step 4: Displaying the result
plt.figure(figsize=(10, 8))
plt.subplot(3, 2, 1)
plt.imshow(img1, cmap='gray')
plt.title('Image-1')
plt.axis('off')

plt.subplot(3, 2, 2)
plt.hist(img1.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of the input image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(3, 2, 3)
plt.imshow(img2, cmap='gray')
plt.title('Image-2')
plt.axis('off')

plt.subplot(3, 2, 4)
plt.hist(img2.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of the bright image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(3, 2, 5)
plt.imshow(img3, cmap='gray')
plt.title('Image-3')
plt.axis('off')

plt.subplot(3, 2, 6)
plt.hist(img3.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of the dark image')
plt.xlabel('Gray level')
plt.ylabel('Freq of occurrence')

plt.tight_layout()
```

图 4.49 变亮和变暗图像的直方图

-   获得变亮和变暗的图像后，绘制了图像及其对应的直方图，如图 4.50 所示。
-   第二张图像更亮；与输入图像相比，较亮图像的直方图向右移动。
-   第三张图像更暗；与输入图像相比，较暗图像的直方图向左移动。

##### 实验 4.22：低对比度和高对比度图像的直方图

本实验旨在获取低对比度和高对比度图像的直方图。执行上述任务的 Python 代码如图 4.51 所示，相应的输出如图 4.52 所示。

## 推论

从图 4.52 可以得出以下推论：

-   低对比度图像的直方图是输入图像直方图的收缩版本。
-   高对比度图像的直方图是输入图像直方图的拉伸版本。

##### 实验 4.23：输入图像和置乱图像的直方图

在本实验中，读取输入图像，然后通过随机重新分配输入图像的像素值对其进行置乱。绘制了输入图像和置乱图像的直方图。执行此任务的 Python 代码如图 4.53 所示，相应的输出如图 4.54 所示。

图 4.50 原始、变亮和变暗图像的直方图

## 推论

-   输入图像和置乱图像的直方图相似。直方图给出了灰度级的出现频率。
-   它不提供任何关于像素空间位置信息。

#### 4.7 直方图均衡化

直方图均衡化是一种用于提高图像对比度的统计工具。直方图均衡化将输入图像直方图映射为一个“均衡化”的直方图，其中所有灰度级具有相等的像素数量。

```python
import matplotlib.pyplot as plt
import cv2

# Step 1: Read the three images
img1 = cv2.imread('cameraman.tif', 0)
c1, c2 = 0.1, 1.7  # contrast
b1, b2 = 0, 0  # brightness
img2 = cv2.addWeighted(img1, c1, img1, 0, b1)
img3 = cv2.addWeighted(img1, c2, img1, 0, b2)

# Step 2: Displaying the images and their histogram
plt.figure(figsize=(10, 8))
plt.subplot(3, 2, 1)
plt.imshow(img1, cmap='gray')
plt.title('Original image')
plt.axis('off')

plt.subplot(3, 2, 2)
plt.hist(img1.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of the Original image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(3, 2, 3)
plt.imshow(img2, cmap='gray')
plt.title('LC image')
plt.axis('off')

plt.subplot(3, 2, 4)
plt.hist(img2.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of LC image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(3, 2, 5)
plt.imshow(img3, cmap='gray')
plt.title('HC image')
plt.axis('off')

plt.subplot(3, 2, 6)
plt.hist(img3.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of HC image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.tight_layout()
```

图 4.51 绘制低对比度和高对比度图像直方图的 Python 代码

##### 实验 4.24：直方图均衡化

本实验重点在于使用“cv2”库中内置的“equalizeHist”函数，从输入图像获得直方图均衡化图像。执行输入图像直方图均衡化的 Python 代码如图 4.55 所示，相应的输出如图 4.56 所示。

## 推论

从图 4.55 和图 4.56 可以得出以下推论：

-   输入图像显示“太阳从云中升起”。经过直方图均衡化后，太阳的亮度被分散了。
-   通过观察输入图像的直方图和直方图均衡化图像的直方图，可以推断出直方图均衡化是试图扩展灰度级，使得均衡化后的直方图具有相等的像素数量。

##### 实验 4.25：直方图均衡化是幂等操作

如果一个操作即使执行多次也能产生相同的结果，则该操作是幂等的。直方图均衡化是一种幂等操作。如果重复多次，它会给出相同的结果。用于说明直方图均衡化操作幂等性的 Python 代码如图 4.57 所示，相应的输出如图 4.58 所示。

4.7 直方图均衡化

237

图 4.52 输入、低对比度和高对比度图像的直方图

## 推论

从图 4.58 可以得出以下推论：

-   对输入图像执行了两次直方图均衡化。
-   图中，“HE”代表直方图均衡化。执行两次直方图均衡化后的图像与执行一次直方图均衡化的图像相似。
-   绘制了输入图像和直方图均衡化图像的直方图。
-   图中，“HE1”表示执行一次直方图均衡化，而“HE2”表示执行两次直方图均衡化。如果重复直方图均衡化操作，直方图没有变化。因此，可以推断直方图均衡化是一种幂等操作。

```python
import cv2
import matplotlib.pyplot as plt
import random

# Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)

# Step 2: Scrambling the input image
scrambled_img = img.copy()
for i in range(img.shape[0]):
    for j in range(img.shape[1]):
        scrambled_img[i, j] = img[random.randint(0, img.shape[0] - 1),
                                  random.randint(0, img.shape[1] - 1)]

# Step 3: Displaying the result
fig = plt.figure(figsize=(8, 6))
plt.subplot(2, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')

plt.subplot(2, 2, 2)
plt.imshow(scrambled_img, cmap='gray')
plt.title('Scrambled image')
plt.axis('off')

plt.subplot(2, 2, 3)
plt.hist(img.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of input image')
plt.xlabel('Gray level')
plt.ylabel('No.of Occurrence')

plt.subplot(2, 2, 4)
plt.hist(scrambled_img.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of scrambled image')
plt.xlabel('Gray level')
plt.ylabel('No.of Occurrence')

plt.tight_layout()
```

**图 4.53** 获取输入和置乱图像直方图的 Python 代码

**图 4.54** 图 4.53 所示 Python 代码的结果

## 直方图均衡化

```python
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('testimage.jpg', 0)

# Step 2: Perform histogram equalization
img_heq = cv2.equalizeHist(img)

# Step 3: Histogram of input and equalized image
hist1 = cv2.calcHist([img], [0], None, [256], [0, 256])
hist2 = cv2.calcHist([img_heq], [0], None, [256], [0, 256])

# Step 4: Displaying the results
plt.figure(figsize=(8, 6))
plt.subplot(2, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')

plt.subplot(2, 2, 2)
plt.stem(hist1, markerfmt=" ")
plt.title('Histogram of the input image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(2, 2, 3)
plt.imshow(img_heq, cmap='gray')
plt.title('Histogram equalized image')
plt.axis('off')

plt.subplot(2, 2, 4)
plt.stem(hist2, markerfmt=" ")
plt.title('Histogram of the equalized image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.tight_layout()
```

图 4.55 执行直方图均衡化的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_258_0.png)

图 4.56 输入图像的直方图与直方图均衡化后的图像直方图

```python
# Histogram equalization is an idempotent operation
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('squares.tif', 0)

# Step 2: Performing histogram equalization once
img_heq1 = cv2.equalizeHist(img)

# Step 3: Repeating histogram equalization operation
img_heq2 = cv2.equalizeHist(img_heq1)

# Step 4: Obtaining the histogram
histogram1 = cv2.calcHist([img], [0], None, [256], [0, 256])
histogram2 = cv2.calcHist([img_heq1], [0], None, [256], [0, 256])
histogram3 = cv2.calcHist([img_heq2], [0], None, [256], [0, 256])

# Displaying the results
plt.figure(figsize=(10, 8))
plt.subplot(2, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(img_heq1, cmap='gray')
plt.title('HE: First time')
plt.axis('off')

plt.subplot(2, 3, 3)
plt.imshow(img_heq2, cmap='gray')
plt.title('HE: Second time')
plt.axis('off')

plt.subplot(2, 3, 4)
plt.plot(histogram1)
plt.title('Histogram:Input image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(2, 3, 5)
plt.plot(histogram2)
plt.title('Histogram:HE1 image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.subplot(2, 3, 6)
plt.plot(histogram3)
plt.title('Histogram:HE2 image')
plt.xlabel('Gray level')
plt.ylabel('Freq of Occurrence')

plt.tight_layout()
```

图 4.57 重复直方图均衡化操作的 Python 代码

#### 4.8 对比度受限自适应直方图均衡化 (CLAHE)

CLAHE 代表“对比度受限自适应直方图均衡化”。在 CLAHE 中，图像被划分为若干区域，并为每个分割区域计算直方图。多个直方图被用于重新分配图像的灰度值。插值技术用于校正边界之间的不一致性。CLAHE 是一种有效提升图像各区域局部对比度的工具。CLAHE 有一些重要的超参数，它们是 (1) 裁剪限制和 (b) 瓦片数量。裁剪限制或对比度因子被定义为平均直方图内容的倍数。裁剪限制控制噪声放大。瓦片数量控制非重叠子区域的数量。不恰当的超参数选择会导致图像质量下降。

**实验 4.26：对比度受限自适应直方图均衡化**

对输入图像执行不同裁剪级别对比度受限直方图均衡化的 Python 代码如图 4.59 所示，相应的输出如图 4.60 所示。

**推论**

从图 4.59 和图 4.60 可以得出以下推论：

![](img/f88e6a966edb922bd0b2ae87662c6c4b_260_0.png)

```python
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('testimg5.jpg', 0)

# Step 2: Performing histogram equalization for different CL
img_heq1 = cv2.equalizeHist(img)
clahe1 = cv2.createCLAHE(2.0, tileGridSize=(8, 8))
clahe2 = cv2.createCLAHE(3.0, tileGridSize=(8, 8))
clahe3 = cv2.createCLAHE(4.0, tileGridSize=(8, 8))
im_clahe1 = clahe1.apply(img)
im_clahe2 = clahe2.apply(img)
im_clahe3 = clahe3.apply(img)

# Step 3: Displaying the results
plt.figure(figsize=(8, 8))
plt.subplot(1, 4, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')

plt.subplot(1, 4, 2)
plt.imshow(im_clahe1, cmap='gray')
plt.title('CLAHE:CL=2')
plt.axis('off')

plt.subplot(1, 4, 3)
plt.imshow(im_clahe2, cmap='gray')
plt.title('CLAHE:CL=3')
plt.axis('off')

plt.subplot(1, 4, 4)
plt.imshow(im_clahe3, cmap='gray')
plt.title('CLAHE:CL=4')
plt.axis('off')

plt.tight_layout()
```

图 4.59 执行 CLAHE 的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_261_0.png)

图 4.60 不同裁剪限制下的 CLAHE 结果

- 输入图像是印度寺庙中常见的雕塑图像。
- 对输入图像应用 CLAHE 算法后，输入图像的对比度得到增强。
- 在 CLAHE 中，裁剪限制 (CL) 分别设置为 2、3 和 4。图像的对比度随裁剪限制的变化而变化。块大小固定为 8 × 8。

##### 实验 4.27：直方图均衡化与 CLAHE 的比较

本实验比较直方图均衡化和基于 CLAHE 的图像增强方法的输出。为此，读取一个梯度图像。该梯度图像中心为黑色，灰度值沿对角线方向逐渐趋近白色。本实验遵循的步骤如下：

- 步骤 1：读取梯度图像。
- 步骤 2：执行直方图均衡化和对比度受限自适应直方图均衡化。
- 步骤 3：显示结果。

本实验的 Python 代码如图 4.61 所示，其相应输出如图 4.62 所示。

## 推论

从图 4.62 可以得出以下推论：

- 输入图像是一个梯度图像。图像中心的灰度值为黑色，并逐渐向对角线方向变为白色。
- 执行直方图均衡化后，图像中心的黑色区域向对角线方向分布。
- 执行 CLAHE 后，黑-灰度值并未向对角线方向分布；与直方图均衡化相比，CLAHE 的对比度增强效果更好。

```python
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('testimg1.png', 0)

# Step 2: Histogram equalization
img_heq = cv2.equalizeHist(img)

# Step 3: CLAHE
clahe1 = cv2.createCLAHE(3.0, tileGridSize=(8, 8))
img_clahe = clahe1.apply(img)

# Step 4: Displaying the result
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 2)
plt.imshow(img_heq, cmap='gray')
plt.title('HE Output')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 3)
plt.imshow(img_clahe, cmap='gray')
plt.title('CLAHE Output')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

图 4.61 执行直方图均衡化和 CLAHE 的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_262_0.png)

图 4.62 直方图均衡化和 CLAHE 输出

#### 4.9 直方图匹配

直方图匹配操作输入图像的像素，使其直方图与参考图像的直方图相匹配。这是一种尝试根据参考图像的对比度水平来修改测试图像对比度水平的方法。可以使用“scikit”图像库中内置的“match_histograms”函数来执行直方图匹配。

**实验 4.28：直方图匹配**

本实验涉及直方图匹配。读取两张图像，“测试图像”和“参考图像”。使用“scikit”图像库中内置的“match_histogram”函数，根据参考图像的直方图修改测试图像的直方图。执行此任务的 Python 代码如图 4.63 所示，相应输出如图 4.64 所示。

## 直方图匹配

```python
import cv2
from skimage.exposure import match_histograms
import matplotlib.pyplot as plt

img = cv2.imread('testimg1.png', 0)
ref = img_heq = cv2.equalizeHist(img)  # cv2.imread('reference.png', 0)
matched = match_histograms(img, ref)

fig = plt.figure(figsize=(8, 6))
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 2)
plt.imshow(ref, cmap='gray')
plt.title('Reference image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 3, 3)
plt.imshow(matched, cmap='gray')
plt.title('Histogram Matched Output')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

**图 4.63** 执行直方图匹配的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_263_0.png)

**图 4.64** 直方图匹配的结果

## 推断

从图 4.64 可以得出以下推断：

- 输入图像是一幅梯度图像，其灰度值沿对角线从黑到白逐渐变化。
- 与测试图像相比，参考图像的灰度值更黑。
- 执行直方图匹配后，匹配后的图像与参考图像相似。

#### 4.10 空间域滤波

在线性空间域滤波中，每个输出像素是其邻域像素的加权和。这等价于图像与掩模的卷积。这在图 4.65 中表示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_264_0.png)

在图 4.65 中，$f[m, n]$ 表示输入图像，$w[m, n]$ 表示窗口的掩模，$g[m, n]$ 表示输出图像。$F[k, l]$、$W[k, l]$ 和 $G[k, l]$ 分别表示输入图像、窗口函数和输出图像的傅里叶变换。在空间域中，输入图像 $f[m, n]$ 与输出图像 $g[m, n]$ 之间的关系由下式给出

$g[m,n] = f[m,n] * w[m,n]$ (4.11)

在公式 (4.11) 中，“*”表示卷积运算。在频域中，输入与输出图像之间的关系由下式给出

$G[k,l] = F[k,l] \times W[k,l]$ (4.12)

上述等式成立的原因是，空间域中的卷积等价于频域中的乘法。

线性空间不变滤波器可以用一个与图像像素进行卷积的掩模来表示。如果掩模下的图像像素的灰度值表示为 $i_1, i_2, \dots, i_9$，则 $3 \times 3$ 掩模的权重表示为 $\begin{bmatrix} w_1 & w_2 & w_3 \\ w_4 & w_5 & w_6 \\ w_7 & w_8 & w_9 \end{bmatrix}$。线性掩模的响应由 $R = i_1w_1 + i_2w_2 + i_3w_3 + \dots + i_9w_9$ 给出。掩模通常选择奇数尺寸，以提供一个中心像素位置。

##### 4.10.1 使用盒式滤波器进行低通滤波

低通滤波会导致图像平滑。平滑是线性的且空间不变。低通滤波可以使用 (1) 盒式滤波器和 (2) 高斯滤波器来完成。盒式滤波器对图像内一个方形区域中的所有样本赋予相等的权重。

盒式滤波器的 $3 \times 3$ 掩模为 $\frac{1}{9} \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}$，$5 \times 5$ 掩模为 $\frac{1}{25} \begin{bmatrix} 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 & 1 \end{bmatrix}$。平滑或低通滤波器的权重为正。通常选择权重之和为1，以保持平均亮度值。

```python
# 空间域低通滤波
import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：读取输入图像
img = cv2.imread('A.png', 0)

# 步骤 2：定义不同的掩模尺寸
size = [5, 11, 21, 25, 41]
plt.figure(figsize=(8, 6))
plt.figure(1)
plt.subplot(2, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

# 步骤 3：执行空间滤波并显示结果
for i in range(len(size)):
    kernel = np.ones((size[i], size[i])) / (size[i] ** 2)
    im_filt = cv2.filter2D(img, -1, kernel)
    plt.figure(1)
    plt.subplot(2, 3, i + 2)
    plt.imshow(im_filt, cmap='gray')
    plt.xticks([])
    plt.yticks([])
    plt.title(f'kernel = {size[i]} x {size[i]}')

plt.tight_layout()
```

图 4.66 执行图像空间域低通滤波的Python代码

###### 实验 4.29：空间域低通滤波

本实验的目的是对图像执行空间域低通滤波。为此，读取一个输入字母图像“A”。对输入图像执行不同掩模尺寸（即 5 × 5、11 × 11、21 × 21、25 × 25 和 41 × 41）的空间域低通滤波。执行输入图像空间域低通滤波的Python代码如图 4.66 所示，相应结果如图 4.67 所示。程序中使用的内置函数及其用途见表 4.1。

## 推断

从图 4.67 可以得出以下结论：

- 输入图像是字母“A”的图像。
- 输入图像与四种不同的平滑滤波器（也称为“盒式滤波器”）进行了卷积。盒式滤波器通过使每个输出像素成为其周围像素的平均值来平滑图像。
- 还可以观察到，掩模的尺寸决定了平滑（模糊）的程度。随着掩模尺寸的增加，模糊效果更大。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_266_0.png)

图 4.67 空间域低通滤波的结果

表 4.1 程序中使用的内置函数列表

| 序号 | 内置函数 | 库 | 用途 |
|---|---|---|---|
| 1 | Imread | cv2 | 读取输入图像 |
| 2 | Imshow | Matplotlib | 显示图像 |
| 3 | Ones | Numpy | 获取核或掩模 |
| 4 | filter2D | cv2 | 执行二维卷积 |

###### 实验 4.30：平滑滤波器的影响

本实验讨论各种平滑滤波器的影响。读取一个输入图像，并向输入图像添加加性高斯白噪声。将含噪图像通过 5 × 5 和 11 × 11 的平滑滤波器。本实验的目的是说明平滑滤波器的低通滤波特性可以降低高频噪声。

本实验涉及的步骤如下：

步骤 1：读取输入图像。

步骤 2：向输入图像添加加性高斯白噪声。加性高斯白噪声中需要考虑的两个参数是均值和方差。在本例中，均值选择为 0，方差固定为 1000。

步骤 3：将含噪图像通过平滑滤波器。平滑中使用的核的性质是盒式核。本实验中选择的核尺寸为 5 × 5 和 11 × 11。

```python
# 对图像进行滤波
import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：读取输入图像
img = cv2.imread('A.png', 0)

# 步骤 2：向输入图像添加噪声
mean, variance = 0, 1000
sigma = np.sqrt(variance)
gauss = np.random.normal(mean, sigma, img.shape)
img_noise = img + gauss

# 步骤 3：定义不同的掩模尺寸
size1, size2 = 5, 11
kernel1 = np.ones((size1, size1)) / (size1 ** 2)
kernel2 = np.ones((size2, size2)) / (size2 ** 2)

# 步骤 4：对含噪图像进行滤波
img_filt1 = cv2.filter2D(img_noise, -1, kernel1)
img_filt2 = cv2.filter2D(img_noise, -1, kernel2)

# 步骤 5：显示结果
plt.figure(figsize=(10, 8))
plt.subplot(1, 4, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 4, 2)
plt.imshow(img_noise, cmap='gray')
plt.title('Noisy image')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 4, 3)
plt.imshow(img_filt1, cmap='gray')
plt.title('5 x 5 Smoothing filter')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 4, 4)
plt.imshow(img_filt2, cmap='gray')
plt.title('11 x 11 Smoothing filter')
plt.xticks([])
plt.yticks([])

plt.tight_layout()
```

图 4.68 使用平滑滤波器对图像进行去噪的Python代码

步骤 4：显示结果。

执行上述任务的Python代码如图 4.68 所示，相应输出如图 4.69 所示。

## 推断

从图 4.69 可以得出以下推断：

- 输入图像是字母“A”的图像。它被标记为“Input image”。
- 图像被加性高斯白噪声破坏，标记为“Noisy image”。
- 含噪图像通过了核尺寸为 5 × 5 和 11 × 11 的平滑滤波器。
- 将图像通过平滑滤波器后，噪声的影响被最小化。随着核尺寸的增加，滤波的程度更大，噪声的影响被最小化，但图像变得更加模糊。

#### 4.10 空间域滤波

![](img/f88e6a966edb922bd0b2ae87662c6c4b_268_0.png)

图 4.69 平滑滤波器的结果

- 较大的平滑滤波器会去除更多的高频能量。这会去除更多的噪声，但也会去除边缘和其他图像特征的细节信息。

##### 4.10.2 使用高斯滤波器进行低通滤波

高斯滤波器被视为加权平均滤波器。高斯滤波器通过将每个图像像素替换为其邻域像素的加权平均值来进行平滑，其中分配给邻域的权重随着与中心像素距离的增加而单调递减。二维零均值离散高斯函数表示为

$g[m,n] = e^{-\frac{(m^2+n^2)}{2\sigma^2}}$ (4.13)

在上述表达式中，$\sigma^2$ 代表高斯函数的方差。较大的方差意味着更宽的高斯滤波器和更强的平滑效果。

**实验 4.31：使用高斯滤波器进行低通滤波**

本实验展示了高斯滤波器如何充当低通滤波器。为此，读取一张输入图像并向输入图像添加高斯白噪声。将含噪图像通过 5 × 5 和 11 × 11 的高斯滤波器。执行上述任务的 Python 代码如图 4.70 所示，相应的输出如图 4.71 所示。

**推论**

从图 4.71 可以得出以下推论：

- 输入图像是一个字母“A”的图像。它被标记为“输入图像”。
- 图像被加性高斯白噪声污染，被标记为“含噪图像”。
- 含噪图像通过了核大小为 5 × 5 和 11 × 11 的高斯平滑滤波器。

```python
#Gaussian smoothing of the image
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Reading the input image
img=cv2.imread('A.png',0)
#Step 2: Adding noise to the input image
mean, variance=0, 1000
sigma=np.sqrt(variance)
gauss = np.random.normal(mean, sigma, img.shape)
img_noise=img+gauss
#Step 3: Performing spatial filtering
m1, m2=5, 11
img_filt1=cv2.GaussianBlur(img_noise,(m1,m1),cv2.BORDER_DEFAULT)
img_filt2=cv2.GaussianBlur(img_noise,(m2,m2),cv2.BORDER_DEFAULT)
#Step 4: Displaying the results
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2), plt.imshow(img_noise,cmap='gray'),
plt.title('Noisy image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),
plt.imshow(img_filt1,cmap='gray'),plt.title('5 x 5 Gaussian filter'),plt.xticks([]),plt.yticks([]),
plt.subplot(1,4,4), plt.imshow(img_filt2,cmap='gray'),plt.title('11 x 11 Gaussian filter'),
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

图 4.70 执行高斯平滑的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_269_0.png)

图 4.71 高斯平滑的结果

- 将图像通过高斯平滑滤波器后，噪声的影响被最小化。随着核尺寸的增加，滤波的程度更大，噪声的影响被最小化。然而，这也导致图像细节的模糊程度增加。

###### 实验 4.32：平均滤波器与加权平均滤波器的比较

本实验的目的是比较在存在噪声的情况下，平均滤波器与加权平均滤波器的性能。首先生成测试图像。测试图像是 256 × 256 的图像，其中一半像素为白色，另一半为黑色。测试图像被均值为零、方差等于 500 的加性高斯白噪声污染。现在，将含噪图像通过平均滤波器和加权平均滤波器，并就滤波后图像的视觉质量进行比较。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_270_0.png)

图 4.72 问题陈述的框图

```python
#Comparison of Average with Weighted average filter
import matplotlib.pyplot as plt
import numpy as np
import cv2
#Step 1: Generation of test image
img=np.zeros([256,256])
m,n=img.shape
for i in range(0,255):
    for j in range(0,128):
        img[i,j]=255;
#Step 2: Adding noise to the input image
mean, variance=0, 500
sigma=np.sqrt(variance)
gauss = np.random.normal(mean, sigma, img.shape)
img_noise=img+gauss
mask=51
kernel_ave=np.ones((mask, mask)) / (mask ** 2)
#Step 3: Averaging filter
img_filt1=cv2.filter2D(img_noise,-1,kernel_ave)
#Step 4: Weighted averaging filter
img_filt2=cv2.GaussianBlur(img_noise,(mask,mask),cv2.BORDER_DEFAULT)
#Step5: Displaying the results
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray')
plt.title('Input image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),
plt.imshow(img_noise,cmap='gray'),plt.title('Noisy image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,3),plt.imshow(img_filt1,cmap='gray')
plt.title(f'{mask} x {mask} Averaging filter'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(img_filt2,cmap='gray')
plt.title(f'{mask} x {mask} Weighted Avg. filter'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 4.73 比较平均滤波器与加权平均滤波器的 Python 代码

问题陈述以框图形式表示，如图 4.72 所示。

执行框图中任务的 Python 代码如图 4.73 所示，相应的输出如图 4.74 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_271_0.png)

图 4.74 平均滤波器与加权平均滤波器的比较

### 推论

从图 4.74 可以得出以下推论：

- 测试图像仅取两个灰度级，要么是 0，要么是 255。从白色到黑色有一个突兀的过渡。它等效于单位阶跃输入信号。
- 添加白噪声后，白色的灰度级变成了灰色。含噪图像的灰度级介于 0 和 255 之间。
- 将含噪图像通过平均滤波器后，噪声的影响减小了，但存在可见的模糊效应。掩模的尺寸为 51 × 51；因此，模糊效应是可见的。
- 将含噪图像通过 51 × 51 的高斯滤波器后，噪声的影响减小了，并且模糊效应不可见。
- 如果目标是在模糊效应较小的情况下最小化噪声的影响，那么加权平均滤波器是比平均滤波器更好的选择。

##### 4.10.3 高通滤波

高通滤波器增强数字图像中的边缘信息。高通滤波器也称为锐化滤波器。二阶拉普拉斯算子由下式给出

$$\nabla^2 f = [f(x+1,y) + f(x-1,y) + f(x,y+1) + f(x,y-1)] - 4f(x,y) \quad (4.14)$$

用于实现拉普拉斯算子的滤波器掩模如下所示：

$$\nabla^2 f = \begin{bmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{bmatrix} \quad (4.15)$$

从公式 (4.15) 可以解释出掩模元素的总和等于零。

```python
#Sharpening filter
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Read the input image
img=cv2.imread('X.png',0)
#Step 2: Define the high pass filter mask
mask=np.array([[0,1,0],[1,-4,1],[0,1,0]])
#Step 3: Perform the high-pass filtering
img1=cv2.filter2D(img,-1,mask)
#Step 4: Displaying the results
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(img1,cmap='gray'),
plt.title('High pass filtered image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 4.75 执行高通滤波的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_272_0.png)

图 4.76 高通滤波的结果

###### 实验 4.33：锐化或高通滤波

本实验涉及在 Python 环境中实现锐化或高通滤波。为此，读取字母“X”的图像。将此图像通过掩模为 $h[m,n] = \begin{bmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{bmatrix}$ 的高通滤波器以获得输出图像。执行输入图像高通滤波的 Python 代码如图 4.75 所示，相应的输出如图 4.76 所示。

### 推论

从图 4.76 可以得出以下推论：

- 输入图像是字母“X”的图像。图像取两个灰度级，要么是 0，要么是 255。

##### 4.10.4 反锐化掩模

反锐化掩模用于锐化数字图像的边缘。其操作过程是：从输入图像中减去其模糊版本，然后将结果加回到输入图像中。该过程以框图形式表示在图 4.84 中。

由图 4.84 可知，图像 $g(x, y)$ 的表达式为

$g(x,y) = f(x,y) - f_{\text{smooth}}(x,y)$ (4.16)

输出图像 $z(x, y)$ 的表达式为

$z(x,y) = f(x,y) + kg(x,y)$ (4.17)

在上述表达式中，“k” 代表缩放常数。

###### 实验 4.34：存在噪声时的高通滤波

高通滤波器主要强调图像的边缘等高频分量。噪声被视为高频分量；因此，高通滤波器具有放大噪声的倾向。这一概念在图 4.77 中进行了说明。为阐述此概念，首先读取输入图像，然后向输入图像添加均值为零、方差为 100 的加性高斯白噪声，使其被噪声污染。接着，将含噪图像通过高通滤波器。

执行上述任务的 Python 代码如图 4.78 所示，相应的输出结果如图 4.79 所示。

### 推论

从图 4.79 可以得出以下推论：

- 输入图像是字母“X”的图像。它具有两个灰度级，即 0 或 255。
- 通过向输入图像添加加性高斯白噪声，使其被噪声污染，从而得到含噪图像。
- 含噪图像通过高通滤波器，得到滤波输出。
- 高通滤波器倾向于强调图像中的高频分量。噪声属于高频分量；因此，高通滤波器会放大输入图像中的噪声分量。
- 如果图像被噪声污染，则不建议应用高通滤波器。首先需要降低噪声的影响，然后才能应用高通滤波器。

###### 实验 4.35：输入图像的低通滤波及输入与滤波图像的轮廓绘制

首先，生成测试图像，这是一个 256 × 256 的图像，其中一半为白色，另一半为黑色。将测试图像通过低通滤波器。然后，绘制输入图像和滤波图像单行的轮廓。

```python
#Spatial domain low pass filtering
import cv2
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of the test image
img=np.zeros([256,256])
img[:,0:127]=255
#Step 2: Define the mask
mask=np.ones([21,21])/(21*21)
#Step 3: To perform convolution
img_mod=cv2.filter2D(img,-1,mask)
#Step 4: Displaying the result
plt.figure(figsize=(8, 6)),plt.subplot(2,2,1),plt.imshow(img,cmap='gray'),
plt.title('Input image'),plt.xticks([]),plt.yticks([]),plt.subplot(2,2,2),
plt.imshow(img_mod,cmap='gray'),plt.title('Filtered image'),plt.xticks([]),
plt.yticks([]),plt.subplot(2,2,3),plt.plot(img[128,:]),plt.xlabel('128th Row'),
plt.ylabel('Pixel Intensity'),plt.title('Profile of input image'),
plt.subplot(2,2,4),plt.plot(img_mod[128,:]),plt.title('Profile of filtered image'),
plt.xlabel('128th Row'),plt.ylabel('Pixel Intensity')
plt.tight_layout()
```

图 4.80 测试图像的空间域低通滤波

![](img/f88e6a966edb922bd0b2ae87662c6c4b_275_0.png)

图 4.81 测试图像空间域低通滤波的结果

### 推论

从图 4.81 可以得出以下推论：

- 测试图像的灰度级从白色到黑色发生突变。
- 轮廓（指绘制输入测试图像的第 128 行）显示灰度级从 255 急剧下降到 0。因此，该轮廓类似于阶跃信号。
- 对输入测试图像进行低通滤波后，输入测试图像中的突变被转换为灰度级的渐变。
- 滤波图像第 128 行的图显示为一个斜坡状信号。因此，输入图像灰度级变化中的阶跃状突变，通过空间域低通滤波器被转换为斜坡状的缓慢灰度级变化。
- 因此，低通滤波器将输入图像灰度级的急剧变化转换为滤波图像中的渐变。

###### 实验 4.36：输入图像的高通滤波及输入与滤波图像的轮廓绘制

首先，生成测试图像，这是一个 256 × 256 的图像，其中一半为白色，另一半为黑色。将测试图像通过高通滤波器。然后，绘制输入图像和滤波图像单行的轮廓。执行此任务的 Python 代码如图 4.82 所示，相应的输出结果如图 4.83 所示。

```python
#Spatial domain high pass filtering
import cv2
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of the test image
img=np.zeros([256,256])
img[:,0:127]=255
#Step 2: Define the mask
mask=np.array([[-1,-1,-1],[-1,8,-1],[-1,-1,-1]])
#Step 3: To perform convolution
img_mod=cv2.filter2D(img,-1,mask)
#Step 4: Displaying the result
plt.figure(figsize=(6, 6)),plt.subplot(2,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.xticks([]),plt.yticks([]),plt.subplot(2,2,2),plt.imshow(img_mod,cmap='gray'),
plt.title('Filtered image'),plt.xticks([]),plt.yticks([])
plt.subplot(2,2,3),plt.plot(img[128,:]),plt.title('Profile of input image'),
plt.xlabel('128th Row'),plt.ylabel('Pixel Intensity')
plt.subplot(2,2,4),plt.plot(img_mod[128,:]),plt.title('Profile of filtered image')
plt.xlabel('128th Row'),plt.ylabel('Pixel Intensity')
plt.tight_layout()
```

图 4.82 测试图像的空间域高通滤波

![](img/f88e6a966edb922bd0b2ae87662c6c4b_277_0.png)

图 4.83 测试图像空间域高通滤波的结果

### 推论

从图 4.83 可以得出以下推论：

- 测试图像的灰度级从白色到黑色发生突变。
- 轮廓（指绘制输入测试图像的第 128 行）显示灰度级从 255 急剧下降到 0。因此，该轮廓类似于阶跃信号。
- 高通滤波器本质上是一个变化检测器。每当灰度级发生变化时，高通滤波器就会产生输出。
- 高通滤波图像第 128 行的图显示为一个尖峰状信号。常数的导数为零，这就是为什么滤波图像的灰度级在第 128 列之前为零。在第 128 列，滤波图像的灰度级从白色急剧变为黑色，这在滤波图像中表现为一个尖峰状信号。
- 因此，高通滤波器的作用类似于变化检测器。

###### 实验 4.37：含噪图像的高通滤波

输入图像通过高通滤波器。从高通滤波图像可以推断，高通滤波器增强了输入图像的边缘信息；背景信息在高通滤波操作中丢失了。为了保留背景信息，更倾向于使用高提升滤波。

```python
#Sharpening filter
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Read the input image
img=cv2.imread('X.png',0)
#Step 2: Define the high pass filter mask
mask=np.array([[-1,-1,-1],[-1,8,-1],[-1,-1,-1]])
#Step 3: Adding noise to the image
mean, variance=0, 100
sigma=np.sqrt(variance)
gauss = np.random.normal(mean, sigma, img.shape)
img_noise=img+gauss
#Step 3: Perform the high-pass filtering
img1=cv2.filter2D(img_noise,-1,mask)
#Step 4: Displaying the results
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(img_noise,cmap='gray')
plt.title('Noisy image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(img1,cmap='gray'),plt.title('High pass filtered image')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 4.78 对含噪图像执行高通滤波的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_274_0.png)

图 4.79 含噪图像高通滤波的结果

#### 4.10 空间域滤波

![](img/f88e6a966edb922bd0b2ae87662c6c4b_278_0.png)

```python
#Unsharp masking
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('Moth.jpg',0)
#Step 2: Obtain the blurred version of the input
im_blur=cv2.GaussianBlur(img,(11,11),10)
#Step 3: Unsharp masking
img_usm=cv2.addWeighted(img,1.0+5.0,im_blur,-4,0)
#Step 4: Displaying the result
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(img_usm,cmap='gray')
plt.title('Output of unsharp masking'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 4.85 执行反锐化掩模的Python代码

###### 实验 4.37：输入图像的反锐化掩模

在本实验中，首先读取输入图像，然后通过高斯低通滤波器获得其模糊版本。将平滑后的图像与原始图像以一定的权重因子相加。为此，使用了“cv2”库中可用的内置函数“AddWeighted()”。执行此操作的Python代码如图4.85所示，相应的输出如图4.86所示。

### 推论

从本实验可以得出以下推论：

- 输入图像是一张“飞蛾”的图像。
- 首先，将输入图像通过高斯低通滤波器。掩模大小为11 × 11。
- 平滑后的图像以一定的权重因子与原始图像相加。在本实验中，选择的权重因子为5。这导致了输入图像的反锐化掩模。
- 反锐化掩模图像的视觉质量优于输入图像。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_279_0.png)

图 4.86 反锐化掩模的结果

##### 4.10.5 高通增强滤波器

高通滤波器强调图像的高频分量，但背景信息在高通滤波器中会丢失。高通增强滤波器用于增强输入图像的高频分量，同时保留背景信息。用于执行高通滤波的$3 \times 3$掩模为$\begin{bmatrix} -1 & -1 & -1 \\ -1 & 8 & -1 \\ -1 & -1 & -1 \end{bmatrix}$，而用于执行高通增强滤波操作的掩模由$\begin{bmatrix} -1 & -1 & -1 \\ -1 & 9A - 1 & -1 \\ -1 & -1 & -1 \end{bmatrix}$给出，其中$A = 1$产生高通滤波器输出，$A > 1$产生输入图像的高通增强滤波。

**实验 4.38：高通滤波器与高通增强滤波器的比较**

在本实验中，首先读取输入图像。对输入图像同时应用高通滤波器和高通增强滤波器。执行此任务的Python代码如图4.87所示，相应的输出如图4.88所示。

**推论**

从图4.88可以得出以下推论：

- 输入图像是一座寺庙的图像。它是一张灰度图像。
- 执行高通滤波后，边缘信息得到增强，而背景信息丢失。
- 执行高通增强滤波操作后，边缘信息得到增强，同时背景信息得以保留。

```python
#High pass versus High boost filter
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Read the input image
img=cv2.imread('testimage_temple.jpg',0)
#Step 2: HPF and Unsharp masking filter mask
mask_hpf=np.array([[-1,-1,-1],[-1,8,-1],[-1,-1,-1]])
mask_usm=np.array([[-1,-1,-1],[-1,10,-1],[-1,-1,-1]])
#Step 3: Performing filtering operation
img_hpf=cv2.filter2D(img,-1,mask_hpf)
img_usm=cv2.filter2D(img,-1,mask_usm)
#Step 4: Displaying the results
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(img_hpf,cmap='gray'),
plt.title('HPF output'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(img_usm,cmap='gray'),plt.title('High Boost filter output')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 4.87 执行高通和高通增强滤波器的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_280_0.png)

图 4.88 高通滤波器与高通增强滤波器的比较

#### 4.11 基于变换域的图像增强

基于变换域的图像增强的基本步骤如图4.89所示。

输入图像表示为$f[m, n]$。令$F[k, l]$表示输入图像的频谱。频谱通过对输入图像进行傅里叶变换获得。滤波器函数表示为$H[k, l]$。频域滤波的基本模型表示为

![](img/f88e6a966edb922bd0b2ae87662c6c4b_281_0.png)

图 4.89 基于变换域的图像增强步骤

$$G[k,l] = F[k,l] \times H[k,l]$$ (4.18)

进行逆傅里叶变换后，增强图像由下式给出

$$g[m,n] = F^{-1} \{G[k,l]\}$$ (4.19)

在上述表达式中，$F^{-1}$表示逆傅里叶变换。滤波的性质由滤波器函数$H[k, l]$决定。滤波的两大分类是低通滤波和高通滤波。低通滤波也称为平滑操作，高通滤波操作称为锐化操作。

##### 4.11.1 低通滤波器掩模的生成

本节考虑三种类型的低通滤波器：(1) 理想滤波器，(2) 巴特沃斯滤波器，(3) 高斯滤波器。

###### 理想低通滤波器

理想低通滤波器掩模的表达式由下式给出

$$H[k,l] = \begin{cases} 1, & \text{if } D[k,l] \leq D_0, \\ 0, & \text{if } D[k,l] > D_0 \end{cases}$$ (4.20)

其中$D[k,l] = \left[ \left( k - \frac{M}{2} \right)^2 + \left( l - \frac{N}{2} \right)^2 \right]^{\frac{1}{2}}$。在此表达式中，“$D_0$”表示截止频率。理想低通滤波器关于原点径向对称。

####### 巴特沃斯滤波器

巴特沃斯低通滤波器掩模的表达式由下式给出

$$H[k,l] = \frac{1}{1 + \left[ \frac{D[k,l]}{D_0} \right]^{2n}}$$ (4.21)

在上述表达式中，“n”指巴特沃斯滤波器的阶数。

$$D[k,l] = \left[ \left( k - \frac{M}{2} \right)^2 + \left( l - \frac{N}{2} \right)^2 \right]^{\frac{1}{2}}$$

在此表达式中，“$D_0$”表示截止频率。

####### 高斯滤波器

高斯低通滤波器掩模的表达式由下式给出

$$H[k,l] = e^{-D^2[k,l]/2D_0^2}$$ (4.22)

其中$D[k,l] = \left[ \left( k - \frac{M}{2} \right)^2 + \left( l - \frac{N}{2} \right)^2 \right]^{\frac{1}{2}}$。在此表达式中，“$D_0$”表示截止频率。

###### 实验 4.39：低通滤波器掩模的生成

生成$D_0 = 25$单位的理想低通、巴特沃斯低通和高斯低通滤波器掩模的Python代码如图4.90所示，相应的输出如图4.91所示。

### 推论

从图4.91可以得出以下推论：

- 在理想低通滤波器掩模中，圆形的边界是明确定义的。掩模取值要么低要么高。
- 在巴特沃斯和高斯低通滤波器掩模中，圆形的边界是清晰的。可以观察到强度的逐渐变化。

###### 实验 4.40：图像的变换域理想低通滤波

本实验旨在对输入图像执行变换域理想低通滤波。此任务涉及的步骤如下：

步骤1：在此步骤中，读取输入图像。此处使用“cv2”库中可用的内置函数“imread”来执行读取输入图像的任务。本实验中考虑的输入图像是一幅8位灰度的摄影师图像。

步骤2：在此步骤中获得输入图像的频谱。使用“numpy”库中可用的内置函数“fft2”来获得输入图像的傅里叶变换，这被称为输入图像的频谱。

```python
#Generation of LPF masks
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Ideal LPF
N=256
x=np.arange(-N/2,N/2,1)
y=np.arange(-N/2,N/2,1)
k,l=np.meshgrid(x,y)
D=np.sqrt(k**2+l**2) #D(k,l)
D0=25
H_Ideal=D<D0    #H(k,l)
#Step 2: Butterworth LPF
n=5  #Order of Butterworth filter
H_Butter=1/(1+(D/D0)**2)**n
#Step 3: Gaussian LPF
H_Gaussian=np.exp(-(D**2)/(2*D0**2))
#Step 4: Plotting the LPF kernel
plt.subplot(1,3,1),plt.imshow(H_Ideal,cmap='gray'),plt.title('Ideal LPF mask'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(H_Butter,cmap='gray'),plt.title('Butterworth LPF mask'),
plt.axis('off'),plt.subplot(1,3,3),plt.imshow(H_Gaussian,cmap='gray')
plt.title('Gaussian LPF mask'),plt.axis('off')
plt.tight_layout()
```

图 4.90 生成低通滤波器掩模的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_283_0.png)

图 4.91 图4.90所示Python代码的结果

步骤3：在此步骤中生成理想低通滤波器掩模。理想低通滤波器掩模的表达式由$H[k,l] = \begin{cases} 1, & \text{if } D[k,l] \leq D_0, \\ 0, & \text{if } D[k,l] > D_0 \end{cases}$给出。$D_0$的值控制平滑的程度。

步骤4：在此步骤中，将输入图像的频谱与低通滤波器掩模相乘。这是因为空间域中的卷积等效于频域中的乘法。“numpy”库中可用的内置函数“multiply”执行此任务。

## 变换域理想低通滤波器

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# 步骤 1：读取输入图像
img = cv2.imread('cameraman.tif', 0)

# 步骤 2：输入图像的频谱
IMG = np.fft.fft2(img)
IMG = np.fft.fftshift(IMG)

# 步骤 3：定义理想低通滤波器
N, D0 = 256, 20
x = np.arange(-N/2, N/2, 1)
y = np.arange(-N/2, N/2, 1)
k, l = np.meshgrid(x, y)
D = np.sqrt(k**2 + l**2)  # D(k,l)
H_Ideal = D < D0  # H(k,l)

# 步骤 4：将输入图像的频谱与 H(k,l) 相乘
IMG_out = np.multiply(IMG, H_Ideal)

# 步骤 5：逆傅里叶变换
img_out = np.fft.fftshift(IMG_out)
img_out = np.fft.ifft2(IMG_out)

# 步骤 6：显示结果
plt.figure(figsize=(9, 6))
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('输入图像')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(H_Ideal, cmap='gray')
plt.title('理想低通滤波器掩模')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(np.abs(img_out), cmap='gray')
plt.title('滤波后的图像')
plt.axis('off')

plt.tight_layout()
```

图 4.92 执行频域理想低通滤波器的 Python 代码

步骤 5：为了可视化结果，结果应处于空间域。应用逆傅里叶变换以获得空间域中的结果。`numpy` 库中内置的函数 `ifft2` 执行此任务。

步骤 6：此步骤处理显示结果。使用 `matplotlib` 库中可用的 `subplot` 显示输入图像、滤波器掩模和滤波后的图像。

执行上述任务的 Python 代码如图 4.92 所示，相应结果如图 4.93 所示。

## 推论

从图 4.93 可以得出以下推论：

- 输入图像是摄像师图像。该图像同时包含低频和高频信息。背景包含低频信息；边缘对应高频信息。
- 低通滤波器的半径固定为 20。理想低通滤波器掩模是半径为 20 的圆。圆内的白色区域对应通带，黑色区域对应阻带。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_285_0.png)

图 4.93 变换域中理想低通滤波器的结果

- 滤波后的图像是在对输入图像进行低通滤波后获得的。在滤波后的图像中可以看到模糊效果。可以观察到滤波后图像中边缘的涂抹现象。

###### 实验 4.41：改变理想低通滤波器掩模大小的影响

本实验的目的是可视化改变理想低通滤波器掩模半径的影响。使用半径为 10 和 20 的两个低通滤波器掩模对输入图像进行低通滤波。本例分析了这两个滤波器对输入图像的平滑程度。执行此任务的 Python 代码如图 4.94 所示，相应输出如图 4.95 所示。

## 推论

从本实验可以得出以下观察结果：

- 输入图像通过两个低通滤波器掩模，即理想低通滤波器掩模-1 和理想低通滤波器掩模-2。
- 理想低通滤波器掩模-1 的半径为 10，而理想低通滤波器掩模-2 的半径为 20。
- “滤波图像-1”是通过将输入图像通过低通滤波器掩模-1 获得的。由于半径为 10，仅保留了输入图像的少量系数。因此，“滤波图像-1”更加模糊。
- 随着掩模半径的增加，图像中保留了更多的低频分量；因此，“滤波图像-2”的模糊效果较弱。
- 滤波器的半径控制平滑的程度。

###### 实验 4.42：理想、巴特沃斯和高斯低通滤波器的比较

本实验的目的是比较理想、巴特沃斯和高斯低通滤波器在输入图像上的性能。问题陈述以框图形式表示，如图 4.96 所示。

```python
# 低通滤波器掩模半径对滤波程度的影响
import cv2
import numpy as np
import matplotlib.pyplot as plt

# 步骤 1：读取输入图像
img = cv2.imread('cameraman.tif', 0)

# 步骤 2：输入图像的频谱
IMG = np.fft.fft2(img)
IMG = np.fft.fftshift(IMG)

# 步骤 3：定义理想低通滤波器掩模
N = 256
x = np.arange(-N/2, N/2, 1)
y = np.arange(-N/2, N/2, 1)
k, l = np.meshgrid(x, y)
D = np.sqrt(k**2 + l**2)  # D(k,l)
D0 = [10, 20]  # 掩模的半径
H_Ideal1 = D < D0[0]
H_Ideal2 = D < D0[1]

# 步骤 4：F(k,l) 与 H(k,l) 相乘
IMG_out1 = np.multiply(IMG, H_Ideal1)
IMG_out2 = np.multiply(IMG, H_Ideal2)

# 步骤 5：进行逆傅里叶变换
img_out1 = np.fft.ifft2(IMG_out1)
img_out2 = np.fft.ifft2(IMG_out2)

# 步骤 6：显示结果
plt.figure(figsize=(10, 6))

plt.subplot(2, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('输入图像')
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(H_Ideal1, cmap='gray')
plt.title('理想低通滤波器掩模-1')
plt.axis('off')

plt.subplot(2, 3, 3)
plt.imshow(np.abs(img_out1), cmap='gray')
plt.title('滤波图像-1')
plt.axis('off')

plt.subplot(2, 3, 4)
plt.imshow(img, cmap='gray')
plt.title('输入图像')
plt.axis('off')

plt.subplot(2, 3, 5)
plt.imshow(H_Ideal2, cmap='gray')
plt.title('理想低通滤波器掩模-2')
plt.axis('off')

plt.subplot(2, 3, 6)
plt.imshow(np.abs(img_out2), cmap='gray')
plt.title('滤波图像-2')
plt.axis('off')

plt.tight_layout()
```

图 4.94 分析低通滤波器半径对平滑程度影响的 Python 代码

比较不同类型低通滤波器掩模的 Python 代码如图 4.97 所示，相应输出如图 4.98 所示。

## 推论

从图 4.98 可以得出以下观察结果：

- 输入的“摄像师”图像通过 (1) 理想低通滤波器、(2) 巴特沃斯低通滤波器和 (3) 高斯低通滤波器。
- 与巴特沃斯和高斯低通滤波器相比，理想低通滤波器的模糊效果更明显。
- 本例中巴特沃斯滤波器的阶数选择为 2。在巴特沃斯和高斯低通滤波器之间，高斯低通滤波器的模糊效果比巴特沃斯低通滤波器更明显。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_287_0.png)

图 4.95 滤波器掩模大小对平滑程度的影响

![](img/f88e6a966edb922bd0b2ae87662c6c4b_287_1.png)

图 4.96 问题陈述的框图

##### 4.11.2 高通滤波器掩模的生成

高通滤波器提取输入图像中的边缘和精细细节。高通滤波器用于锐化输入图像。最简单的高通滤波器是低通滤波器的补集。如果 $H[k, l]$ 表示低通滤波器的传递函数，则高通滤波器的传递函数 ($G[k, l]$) 表示为

$G[k,l] = 1 - H[k,l]$ (4.23)

```python
# 理想、巴特沃斯和高斯低通滤波器的比较
import cv2
import numpy as np
import matplotlib.pyplot as plt

# 步骤 1：读取输入图像
img = cv2.imread('cameraman.tif', 0)

# 步骤 2：输入图像的频谱
IMG = np.fft.fft2(img)
IMG = np.fft.fftshift(IMG)

# 步骤 3：定义理想低通滤波器
N = 256
x = np.arange(-N/2, N/2, 1)
y = np.arange(-N/2, N/2, 1)
k, l = np.meshgrid(x, y)
D = np.sqrt(k**2 + l**2)  # D(k,l)
D0 = 10
H_Ideal = D < D0  # H(k,l)

# 步骤 4：巴特沃斯低通滤波器掩模
n = 2  # 巴特沃斯滤波器的阶数
H_Butter = 1 / (1 + D/D0)**(2*n)

# 步骤 5：高斯低通滤波器掩模
H_Gaussian = np.exp(-(D**2) / (2*D0**2))

# 步骤 4：将输入图像的频谱与 H(k,l) 相乘
IMG_out1 = np.multiply(IMG, H_Ideal)
IMG_out2 = np.multiply(IMG, H_Butter)
IMG_out3 = np.multiply(IMG, H_Gaussian)

# 步骤 5：逆傅里叶变换
img_out1 = np.fft.ifft2(IMG_out1)
img_out2 = np.fft.ifft2(IMG_out2)
img_out3 = np.fft.ifft2(IMG_out3)

# 步骤 6：显示结果
plt.figure(figsize=(9, 9))

plt.subplot(3, 3, 1)
plt.axis('off')

plt.subplot(3, 3, 2)
plt.imshow(H_Ideal, cmap='gray')
plt.title('理想低通滤波器掩模')
plt.axis('off')

plt.subplot(3, 3, 3)
plt.imshow(np.abs(img_out1), cmap='gray')
plt.title('理想低通滤波器图像')
plt.axis('off')

plt.subplot(3, 3, 4)
plt.imshow(img, cmap='gray')
plt.title('输入图像')
plt.axis('off')

plt.subplot(3, 3, 5)
plt.imshow(H_Butter, cmap='gray')
plt.title('巴特沃斯低通滤波器掩模')
plt.axis('off')

plt.subplot(3, 3, 6)
plt.imshow(np.abs(img_out2), cmap='gray')
plt.title('巴特沃斯低通滤波器图像')
plt.axis('off')

plt.subplot(3, 3, 7)
plt.axis('off')

plt.subplot(3, 3, 8)
plt.imshow(H_Gaussian, cmap='gray')
plt.title('高斯低通滤波器掩模')
plt.axis('off')

plt.subplot(3, 3, 9)
plt.imshow(np.abs(img_out3), cmap='gray')
plt.title('高斯低通滤波器图像')
plt.axis('off')

plt.tight_layout()
```

图 4.97 比较不同低通滤波器性能的 Python 代码

###### 实验 4.43：高通滤波器掩模的生成

本实验的目的是生成高通滤波器掩模。本实验中考虑的三种高通滤波器是 (1) 理想滤波器、(2) 巴特沃斯滤波器和 (3) 高斯滤波器。滤波器掩模的表达式如下所示：

####### 理想高通滤波器

理想高通滤波器掩模的表达式由

####### 巴特沃斯滤波器

巴特沃斯高通滤波器掩模的表达式为

$$H[k,l] = \frac{1}{1 + \left[ \frac{D_0}{D[k,l]} \right]^{2n}}$$ (4.25)

其中 $D[k,l] = \left[ \left( k - \frac{M}{2} \right)^2 + \left( l - \frac{N}{2} \right)^2 \right]^{\frac{1}{2}}$。滤波器的截止频率表示为“$D_0$”。

```python
#Generation of HPF mask
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Ideal HPF
N, D0 = 256, 25
x=np.arange(-N/2,N/2,1)
y=np.arange(-N/2,N/2,1)
k,l=np.meshgrid(x,y)
D=np.sqrt(k**2+l**2) #D(k,l)
H_Ideal=D>D0 #H(k,l)
#Step 2: Butterworth HPF
n=5 #Order of Butterworth filter
H_Butter=1/(1+D0/D)**(2*n)
#Step 3: Gaussian HPF
H_Gaussian=1-np.exp(-(D**2)/(2*D0**2))
#Step 4: Plotting the LPF kernel
plt.subplot(1,3,1),plt.imshow(H_Ideal,cmap='gray'),plt.title('Ideal HPF mask')
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(H_Butter,cmap='gray'),
plt.title('Butterworth HPF mask'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,3),plt.imshow(H_Gaussian,cmap='gray'),plt.title('Gaussian HPF mask')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 4.99** 生成低通滤波器掩模的 Python 代码

其中 $D(k,l) = \left[\left(k - \frac{M}{2}\right)^2 + \left(l - \frac{N}{2}\right)^2\right]^{-\frac{1}{2}}$。滤波器的截止频率表示为“$D_0$”，而“$n$”指的是巴特沃斯滤波器的阶数。

####### 高斯滤波器

高斯高通滤波器掩模的表达式为

$H(k,l) = 1 - e^{-D^2(k,l)/2D_0^2}$ (4.26)

对于 $D_0 = 25$ 单位，生成理想高通、巴特沃斯高通和高斯高通滤波器掩模的 Python 代码如图 4.99 所示，相应的输出如图 4.100 所示。

## 推论

从图 4.100 可以得出以下推论：

- 高通滤波器掩模是低通滤波器掩模的补集。
- 高通滤波允许提取图像的边缘和精细细节。

###### 实验 4.44：输入图像的变换域高通滤波

本实验的目标是可视化改变理想高通滤波器掩模半径的影响。使用半径为 10 和 80 的两个高通滤波器掩模对输入图像执行高通滤波。执行此任务的 Python 代码如图 4.101 所示，相应的输出如图 4.102 所示。

## 推论

从图 4.102 可以得出以下推论：

- 输入图像是标记图像文件（tif）格式的 8 位“时钟图像”。输入图像通过两个理想高通滤波器。高通滤波器掩模的半径分别为 10 和 80。
- 通过两个高通滤波器后，输入图像产生了“滤波图像-1”和“滤波图像-2”。
- 随着掩模尺寸的增加，“滤波图像-2”中清晰地获得了边缘信息，但背景信息有所损失。

###### 实验 4.45：比较频域高通滤波器

本实验旨在比较理想、巴特沃斯和高斯高通滤波器在输入图像上的性能。问题陈述以框图形式表示，如图 4.103 所示。
执行比较不同类型高通滤波器掩模任务的 Python 代码如图 4.104 所示，相应的输出如图 4.105 所示。

## 推论

从图 4.105 可以得出以下推论：

- 输入“时钟图像”通过了 (1) 理想、(2) 巴特沃斯和 (3) 高斯高通滤波器。

```python
#Transform domain high-pass filtering
import cv2
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('Clock.tiff',0)
#Step 2: Obtaining the spectrum
IMG=np.fft.fft2(img)
IMG=np.fft.fftshift(IMG)
#Step 3: Generating high pass filter masks
N, D0 = 256, [10,80] #Radius of the mask
x=np.arange(-N/2,N/2,1)
y=np.arange(-N/2,N/2,1)
k,l=np.meshgrid(x,y)
D=np.sqrt(k**2+l**2) #D(k,l)
H_Ideal1=D>D0[0]
H_Ideal2=D>D0[1]
#Step 4: Multiplication of F(k,l) with H(k,l)
IMG_out1=np.multiply(IMG, H_Ideal1)
IMG_out2=np.multiply(IMG, H_Ideal2)
#Step 5: Taking Inverse Fourier Transform
img_out1=np.fft.ifft2(IMG_out1)
img_out2=np.fft.ifft2(IMG_out2)
#Step 6: Displaying the results
plt.figure(figsize=(10, 6)),plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),
plt.title('Input image'),plt.axis('off'),plt.subplot(2,3,2),plt.imshow(H_Ideal1,cmap='gray'),
plt.title('Ideal HPF mask-1'),plt.xticks([]),plt.yticks([])
plt.subplot(2,3,3),plt.imshow(np.abs(img_out1),cmap='gray'),plt.title('Filtered image-1')
plt.axis('off'),plt.subplot(2,3,4),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.axis('off'),plt.subplot(2,3,5),plt.imshow(H_Ideal2,cmap='gray'),
plt.title('Ideal HPF mask-2'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),
plt.imshow(np.abs(img_out2),cmap='gray'),plt.title('Filtered image-2'),plt.axis('off')
plt.tight_layout()
```

**图 4.101** 执行变换域高通滤波的 Python 代码

- 边缘和背景信息是通过高斯高通滤波获得的。
- 巴特沃斯高通滤波器获得的边缘信息比理想高通滤波器更精确。

##### 4.11.3 频域中的高频强调滤波器

空间域中高频强调滤波器的框图如图 4.106 所示。图 4.106 中的平滑滤波器本质上是一个低通滤波器。信号 g(x, y) 是通过从输入图像中减去图像的模糊版本获得的。

图像 $g(x, y)$ 的表达式为

$$g(x,y) = f(x,y) - f_{lp}(x,y)$$

在公式 (4.27) 中，$f_{lp}(x, y)$ 表示输入图像 $f(x, y)$ 的低通滤波版本。图像 $z(x, y)$ 的表达式为

$$z(x,y) = f(x,y) + Kg(x,y)$$

将公式 (4.27) 代入公式 (4.28)，我们得到

$$z(x,y) = f(x,y) + K[f(x,y) - f_{lp}(x,y)]$$

```python
#Comparing frequency domain high pass filters
import cv2
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('Clock.tiff',0)
#Step 2: Spectrum of the input image
IMG=np.fft.fft2(img)
IMG=np.fft.fftshift(IMG)
#Step 3: Defining the HPF masks
#Step 3a: Ideal HPF
N, D0 = 256, 30
x=np.arange(-N/2,N/2,1)
y=np.arange(-N/2,N/2,1)
k,l=np.meshgrid(x,y)
D=np.sqrt(k**2+l**2) #D(k,l)
H_Ideal=D>D0       #H(k,l)
#Step 3b: Butterworth HPF
n=5  #Order of Butterworth filter
H_Butter=1/(1+D0/D)**2*n
#Step 3c: Gaussian HPF
H_Gaussian=1-np.exp(-(D**2)/(2*D0**2))
#Step4: Multiplying spectrum of input image with H(k,l)
IMG_out1=np.multiply(IMG, H_Ideal)
IMG_out2=np.multiply(IMG, H_Butter)
IMG_out3=np.multiply(IMG, H_Gaussian)
#Step 5:Inverse Fourier transform
img_out1=np.fft.ifft2(IMG_out1)
img_out2=np.fft.ifft2(IMG_out2)
img_out3=np.fft.ifft2(IMG_out3)
#Step 6: Displaying the results
plt.figure(figsize=(9, 9))
plt.subplot(3,3,1),plt.axis('off'),plt.subplot(3,3,2),plt.imshow(H_Ideal,cmap='gray'),
plt.title('Ideal HPF mask'),plt.xticks([]),plt.yticks([]),plt.subplot(3,3,3),
plt.imshow(np.abs(img_out1),cmap='gray'),plt.title('Ideal HPF image'),plt.axis('off')
plt.subplot(3,3,4),plt.imshow(img,cmap='gray',vmin=0,vmax=256),plt.title('Input image'),
plt.axis('off'),plt.subplot(3,3,5),plt.imshow(H_Butter,cmap='gray'),plt.title('Butterworth HPF mask')
plt.xticks([]),plt.yticks([]),plt.subplot(3,3,6),plt.imshow(np.abs(img_out2),cmap='gray'),
plt.title('Butterworth HPF image'),plt.axis('off'),plt.subplot(3,3,7),plt.axis('off'),
plt.subplot(3,3,8),plt.imshow(H_Gaussian,cmap='gray'),plt.title('Gaussian HPF mask')
plt.xticks([]),plt.yticks([]),plt.subplot(3,3,9),plt.imshow(np.abs(img_out3),cmap='gray'),
plt.title('Gaussian HPF image'),plt.axis('off')
plt.tight_layout()
```

**图 4.104** 比较不同类型高通滤波器性能的 Python 代码

对上述表达式两边进行傅里叶变换，我们得到

$Z(k,l) = F(k,l) + K\left[F(k,l) - H_{lp}(k,l)F(k,l)\right]$ (4.30)

在上述表达式中，$H_{lp}(k, l)$ 表示与低通滤波器对应的滤波器核。公式 (4.30) 可以表示为

$Z(k,l) = F(k,l) + KF(k,l)\left[1 - H_{lp}(k,l)\right]$ (4.31)

#### 4.11 基于变换域的图像增强

图 4.105 不同类型变换域高通滤波的结果

图 4.106 高频强调滤波器的框图

低通滤波器和高通滤波器是互补的，因此

$$1 - H_{lp}(k,l) = H_{hp}(k,l) \quad (4.32)$$

将式 (4.32) 代入式 (4.31)，我们得到

$$Z(k,l) = F(k,l) + KF(k,l)H_{hp}(k,l) \quad (4.33)$$

上述方程可以表示为

$$Z(k,l) = F(k,l)\left[1 + KH_{hp}(k,l)\right] \quad (4.34)$$

常数“K”可以拆分为

$$Z(k,l) = F(k,l)\left[K_1 + K_2H_{hp}(k,l)\right] \quad (4.35)$$

上述表达式在空间域中表示为

$$z(x,y) = F^{-1}\left\{\left[K_1 + K_2H_{hp}(k,l)\right]F(k,l)\right\} \quad (4.36)$$

###### 实验 4.46：高频强调滤波器（高提升滤波器）

本实验旨在比较高通滤波器与高频强调滤波器（高提升滤波器）。执行此任务的 Python 代码如图 4.107 所示，相应的输出如图 4.108 所示。

### 推论

从图 4.108 可以得出以下推论：

- 高通滤波器输出仅显示输入图像的边缘信息。
- 高提升滤波器输出也显示了边缘信息和一些低频分量。

##### 4.11.4 频域理想带通滤波器

理想带通滤波器的传递函数由下式给出

$$H[k,l] = \begin{cases} 0, & D[k,l] < D_0 - \frac{W}{2}, \\ 1, & D_0 - \frac{W}{2} \leq D[k,l] \leq D_0 + \frac{W}{2}, \\ 0, & D[k,l] > D_0 + \frac{W}{2}. \end{cases} \quad (4.37)$$

```python
#高频强调滤波器
import cv2
import numpy as np
import matplotlib.pyplot as plt
#步骤1：读取输入图像
img=cv2.imread('cameraman.tif',0)
M,N=img.shape
#步骤2：获取频谱
IMG=np.fft.fft2(img)
IMG=np.fft.fftshift(IMG)
#步骤3：生成高通滤波器掩模
x=np.arange(-N/2,N/2,1)
y=np.arange(-M/2,M/2,1)
k,l=np.meshgrid(x,y)
D=np.sqrt(k**2+l**2)
D0,c1,c2 = 50, 1, 10
H=1-np.exp(-(D**2)/(2*D0**2))
#步骤4：高通滤波器输出
IMG_out1=H*IMG
img_out1=np.fft.ifft2(IMG_out1)
#步骤5：高提升滤波器输出
IMG_out2=(c1+c2*H)*IMG
img_out2=np.fft.ifft2(IMG_out2)
#步骤6：显示结果
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('输入图像'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(np.abs(img_out1),cmap='gray'),plt.title('HPF输出')
plt.axis('off'),plt.subplot(1,3,3),plt.imshow(np.abs(img_out2),cmap='gray')
plt.title('HBF输出'),plt.axis('off')
plt.tight_layout()
```

图 4.107 比较高通和高提升滤波器的 Python 代码

图 4.108 高通和高频强调滤波器的输出

```python
#生成带通滤波器掩模
import numpy as np
import matplotlib.pyplot as plt
#步骤1：定义掩模的维度
N, M =256, 256
#步骤2：定义内半径和外半径
r_out, r_in = 80, 20
center = [int(N / 2), int(M / 2)]
#步骤3：生成掩模
x, y = np.ogrid[:N, :M]
mask = np.logical_and(((x - center[0]) ** 2 + (y - center[1]) ** 2 >= r_in ** 2),
                      ((x - center[0]) ** 2 + (y - center[1]) ** 2 <= r_out ** 2))
#步骤4：显示掩模
plt.imshow(mask,cmap='gray'),plt.title('带通滤波器掩模'),plt.axis('off')
```

**图 4.109** 生成频域带通滤波器的 Python 代码

**图 4.110** 频域带通滤波器掩模

在上述表达式中，$D[k,l]$ 是到原点的距离，“$W$” 是带宽，$D_0$ 是径向中心。

###### 实验 4.47：带通滤波器掩模

本示例的目标是生成一个频域带通滤波器掩模。生成带通滤波器掩模的 Python 代码如图 4.109 所示，相应的输出如图 4.110 所示。

用于生成带通滤波器掩模的内置函数总结如下：

- (a) “np.ogrid()”：返回一个开放的多维“网格”的实例。
- (b) “np.logical_and”：逻辑与运算。

```python
#频域带通滤波器
import numpy as np
import matplotlib.pyplot as plt
import cv2
#步骤1：读取输入图像
img=cv2.imread('squares.tif',0)
M,N=img.shape
#步骤2：输入图像的频谱
IMG=np.fft.fft2(img)
IMG=np.fft.fftshift(IMG)
#步骤3：带通滤波器掩模
r_out, r_in = 80, 20
center = [int(N / 2), int(M / 2)]
x, y = np.ogrid[:M, :N]
mask = np.logical_and(((x - center[0]) ** 2 + (y - center[1]) ** 2 >= r_in ** 2),
                     ((x - center[0]) ** 2 + (y - center[1]) ** 2 <= r_out ** 2))
#步骤4：将 F(k,l) 与 H(k,l) 相乘
IMG_out=np.multiply(IMG, mask)
#步骤5：逆傅里叶变换
img_out=np.fft.ifft2(IMG_out)
#步骤6：显示结果
plt.figure(figsize=(9, 6))
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('输入图像'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(mask,cmap='gray'),plt.title('理想BPF掩模'),plt.axis('off')
plt.subplot(1,3,3),plt.imshow(np.abs(img_out),cmap='gray')
plt.title('带通滤波后的图像'),plt.axis('off')
plt.tight_layout()
```

图 4.111 执行频域带通滤波的 Python 代码

### 推论

- 带通滤波器掩模在深色区域之间有一个白色圆形区域。
- 白色部分的宽度决定了掩模允许通过的输入信号部分。

###### 实验 4.48：输入图像的带通滤波

执行输入图像频域带通滤波的 Python 代码如图 4.111 所示，结果如图 4.112 所示。

### 推论

从本实验可以得出以下推论：

- 输入图像由具有不同灰度值的方块组成。中心方块为白色。
- 当将分级方块图像通过带通滤波器时，低频信息（即背景信息）和高频信息（即边缘信息）未被保留，而中频信息被保留。

图 4.112 频域带通滤波的结果

##### 4.11.5 频域理想带阻滤波器

理想带阻滤波器的传递函数由下式给出

$$H[k,l] = \begin{cases} 1, & D[k,l] < D_0 - \frac{W}{2}, \\ 0, & D_0 - \frac{W}{2} \leq D[k,l] \leq D_0 + \frac{W}{2}, \\ 1, & D[k,l] > D_0 + \frac{W}{2}. \end{cases} \quad (4.38)$$

在上述表达式中，$D[k,l]$ 是到原点的距离，“$W$” 是带宽，$D_0$ 是径向中心。

###### 实验 4.49：带阻滤波器的频域掩模

本实验讨论了频域中带阻滤波器掩模的实现。用于生成频域带阻滤波器掩模的 Python 代码如图 4.113 所示，相应的结果如图 4.114 所示。

### 推论

- 频域带阻滤波器掩模基本上是一个黑色背景上的白色圆圈，其周围环绕着一个白色区域。

###### 实验 4.50：输入图像的频域带阻滤波

本实验的目标是计算频域中的带阻滤波器输出。执行输入图像频域带阻滤波的 Python 代码如图 4.115 所示，相应的输出如图 4.116 所示。

```python
#生成带阻滤波器掩模
import numpy as np
import matplotlib.pyplot as plt
#步骤1：定义掩模的维度
N, M = 256, 256
#步骤2：定义内半径和外半径
r_out, r_in = 80, 20
center = [int(N / 2), int(M / 2)]
#步骤3：生成掩模
x, y = np.ogrid[:N, :M]
mask = np.logical_xor(((x - center[0]) ** 2 + (y - center[1]) ** 2 >= r_in ** 2),
                      ((x - center[0]) ** 2 + (y - center[1]) ** 2 <= r_out ** 2))
#步骤4：显示掩模
plt.imshow(mask,cmap='gray'),plt.title('带阻滤波器掩模'),
plt.xticks([]),plt.yticks([])
```

图 4.113 生成频域带阻滤波器掩模的 Python 代码

图 4.114 频域带阻滤波器掩模

### 推论

- 带阻滤波器拒绝特定频率范围，同时保留输入信号的低频分量和高频分量。
- 在输出图像中，对应于低频分量的背景信息和属于高频分量的边缘信息被保留。

## 频域带阻滤波器

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Reading the input image
img = cv2.imread('squares.tif', 0)
M, N = img.shape

# Step 2: Spectrum of the input image
IMG = np.fft.fft2(img)
IMG = np.fft.fftshift(IMG)

# Step 3: Bandpass filter mask
r_out, r_in = 80, 20
center = [int(N / 2), int(M / 2)]
x, y = np.ogrid[:M, :N]
mask = np.logical_xor(((x - center[0]) ** 2 + (y - center[1]) ** 2 >= r_in ** 2),
                     ((x - center[0]) ** 2 + (y - center[1]) ** 2 <= r_out ** 2))

# Step 4: Multiplying F(k,l) with H(k,l)
IMG_out = np.multiply(IMG, mask)

# Step 5: Inverse Fourier transform
img_out = np.fft.ifft2(IMG_out)

# Step 6: Displaying the results
plt.figure(figsize=(9, 6))
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')
plt.subplot(1, 3, 2)
plt.imshow(mask, cmap='gray')
plt.title('Ideal BRF mask')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 3, 3)
plt.imshow(np.abs(img_out), cmap='gray')
plt.title('Band reject filtered image')
plt.axis('off')
plt.tight_layout()
```

图 4.115 对输入图像执行频域带阻滤波的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_302_0.png)

图 4.116 输入图像频域带阻滤波的结果

##### 4.11.6 频域中的拉普拉斯算子

拉普拉斯算子是一种微分算子，它近似于二阶导数，表示为

$$\nabla^2 f = \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2}$$ (4.39)

在上述表达式中，“f”表示输入图像。拉普拉斯滤波器会突出显示强度变化剧烈的区域。频域中的拉普拉斯算子由下式给出

$$H[k,l] = -4\pi^2 D^2[k,l]$$ (4.40)

###### 实验 4.51：频域中的拉普拉斯算子

本实验旨在实现频域中的拉普拉斯算子。然后，将拉普拉斯算子应用于输入测试图像。测试图像的大小为250 × 250，具有交替的黑白条纹，条纹宽度为25。

本实验涉及以下步骤：

- 步骤1：生成测试图像。
- 步骤2：获取输入图像的频谱。
- 步骤3：在频域中生成拉普拉斯掩模。
- 步骤4：将输入图像的频谱与拉普拉斯掩模相乘。
- 步骤5：对步骤4的结果进行逆傅里叶变换，以获得滤波后的图像。

执行上述任务的Python代码如图4.117所示，相应的输出如图4.118所示。

## 推论

从图4.118可以得出以下观察结果：

- 输入图像具有交替的黑白像素条纹。条纹的宽度为25。
- 将输入图像通过拉普拉斯算子后，得到滤波后的图像，该图像是黑色背景上的一条垂直线。在灰度从白色变为黑色或从黑色变为白色的地方，输出值会很高。因此，拉普拉斯算子充当变化检测器。

#### 4.12 同态滤波器

灰度图像 $f[m, n]$ 可以表示为

$$f[m,n] = i[m,n] \times r[m,n]$$ (4.41)

```python
# Laplacian in the frequency domain
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Generating the input image
img = np.ones([250, 250])
for i in range(len(img)):
    if (int(i / 25) % 2 == 1):
        img[1:250, i] = 0

# Step 2: Obtaining the spectrum
IMG = np.fft.fft2(img)
IMG = np.fft.fftshift(IMG)

# Step 3: Generating Laplacian masks
M, N = img.shape
x = np.arange(-N / 2, N / 2, 1)
y = np.arange(-M / 2, M / 2, 1)
k, l = np.meshgrid(x, y)
D = np.sqrt(k ** 2 + l ** 2)
H = -4 * np.pi * np.pi * D * D

# Step 4: Multiplying F(k,l) with H(k,l)
IMG_out = np.multiply(IMG, H)

# Step 5: Taking the Inverse Fourier transform
img_out = np.fft.ifft2(IMG_out)

# Step 6: Displaying the results
plt.figure(figsize=(8, 8))
plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 2, 2)
plt.imshow(np.abs(img_out), cmap='gray')
plt.title('Output image')
plt.xticks([])
plt.yticks([])
```

图 4.117 在频域中实现拉普拉斯滤波器的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_304_0.png)

图 4.118 应用拉普拉斯算子的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_305_0.png)

图 4.119 同态滤波的步骤

在上述表达式中，$i[m, n]$ 和 $r[m, n]$ 分别表示照明分量和反射分量。通常，照明分量表现出缓慢的空间变化，而反射分量表现出剧烈的空间变化。对数变换用于分离照明分量和反射分量。分离照明分量和反射分量后，对两个分量进行傅里叶变换。该频谱与滤波器传递函数 $H[k, l]$ 相乘，以获得滤波后的图像。然而，滤波后的图像处于频域。为了将结果带回空间域，需要应用逆傅里叶变换。最终结果通过应用指数变换获得。同态滤波中遵循的步骤如图4.119所示。

##### 实验 4.52：同态滤波器的实现

对输入图像执行同态滤波操作的Python代码如图4.120所示，相应的结果如图4.121所示。

## 推论

- 同态滤波器衰减了照明的贡献，并放大了反射的贡献，这导致滤波后图像中高频分量的增强。

#### 4.13 Retinex 算法

Retinex理论将图像视为反射和照明的乘积。Retinex理论用于增强不同照明条件下的图像。Retinex算法有两种类型：(1) 单尺度Retinex (SSR) 算法和 (2) 多尺度Retinex (MSR) 算法。

```python
# Homomorphic filter
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Reading the input image
img = cv2.imread('Clock.tiff', 0)

# Step 2: Logarithm of input image
img_log = np.log(np.float64(img), dtype=np.float64)

# Step 3: Spectrum of log transformed image
IMG = np.fft.fft2(img_log, axes=(0, 1))
IMG = np.fft.fftshift(IMG)

# Step 5: Generating the mask
gH, gL, N = 1.5, 0.5, 256
x = np.arange(-N / 2, N / 2, 1)
y = np.arange(-N / 2, N / 2, 1)
k, l = np.meshgrid(x, y)
D = np.sqrt(k ** 2 + l ** 2)
D0 = 30
H = (gH - gL) * (1 - np.exp(-(D ** 2) / (2 * D0 ** 2))) + gL

# Step 6: Multiplication
IMG_out = np.multiply(IMG, H)

# Step 7: Taking Inverse Fourier transform
img_res = np.fft.ifft2(IMG_out, axes=(0, 1))
img_res = np.abs(img_res)

# Step 8: Apply exp to reverse the earlier log
img_homomorphic = np.exp(img_res, dtype=np.float64)
img_homomorphic = cv2.normalize(img_homomorphic, None, alpha=0, beta=255,
    norm_type=cv2.NORM_MINMAX, dtype=cv2.CV_8U)

# Step 9: Displaying the result
plt.figure(figsize=(10, 8))
plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')
plt.subplot(1, 2, 2)
plt.imshow(img_homomorphic, cmap='gray')
plt.title('Filtered image')
plt.axis('off')
```

**图 4.120** 实现同态滤波器的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_306_0.png)

**图 4.121** 同态滤波操作的结果

```python
# Single Scale Retinex (SSR)
import cv2
import matplotlib.pyplot as plt
import numpy as np

# Step 1: Reading the input image
img = cv2.imread('Clock.tiff', 0)

# Step 2: Performing SSR
sigma = 100
img_ssr = np.log10(img) - np.log10(cv2.GaussianBlur(img, (15, 15), sigma))
res_ssr = np.asarray(img_ssr, dtype=np.float64)

# Step 3: Displaying the result
plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')
plt.subplot(1, 2, 2)
plt.imshow(res_ssr, cmap='gray')
plt.title('SSR output image')
plt.axis('off')
plt.tight_layout()
```

图 4.122 执行单尺度Retinex算法的Python代码

##### 4.13.1 单尺度Retinex算法

单尺度Retinex将高斯滤波后的图像视为照明。单尺度Retinex算法通过评估环境亮度来生成反射图像，其表示为

$$\log\left[R_i(x,y)\right] = \log\left[I_i(x,y)\right] - \log\left[G(x,y) * I_i(x,y)\right]$$ (4.42)

在上述表达式中，$I(x, y)$ 表示输入图像，$R(x, y)$ 表示反射图像，“$i$” 表示各个颜色通道。$G(x, y)$ 表示高斯函数，“$*$” 表示卷积操作。高斯函数由下式给出

$$G(x,y) = k e^{-\frac{x^2+y^2}{\sigma^2}}$$ (4.43)

在上述表达式中，“$\sigma$” 表示缩放因子。缩放因子越小，图像的动态范围压缩越大，局部值越清晰。

###### 实验 4.53：单尺度Retinex算法

本实验涉及使用Python实现单尺度Retinex算法。执行单尺度Retinex算法的Python代码如图4.122所示，相应的输出如图4.123所示。

## 推论

从图4.123可以得出以下推论：

##### 4.13.2 多尺度Retinex算法

多尺度Retinex通过对不同尺度因子值的单尺度Retinex进行平均来实现。多尺度Retinex的表达式为

$$MSR = \sum_{n=1}^{N} w_n [\log(I_i(x,y)) - \log(F_n(x,y) * I_i(x,y))]$$ (4.44)

在上述表达式中，“$N$”是尺度数量，“$w_n$”是每个尺度的权重，且 $F_n(x,y) = C_n e^{\left[\frac{x^2+y^2}{2\sigma_n^2}\right]}$。真正的挑战在于选择尺度值、尺度值的数量以及每个尺度的权重因子。

**实验 4.54：单尺度Retinex与多尺度Retinex对比**
本实验比较单尺度Retinex与多尺度Retinex算法。执行单尺度Retinex和多尺度Retinex算法的Python代码如图4.124所示，相应结果如图4.125所示。

**图 4.123** 单尺度Retinex算法的结果

- 输入图像是标签图像文件格式（TIFF）格式的“时钟”图像。
- 与输入图像相比，使用SSR算法获得的图像在边缘增强和视觉质量方面表现更好。

## 推论

- 单尺度Retinex算法针对 $\sigma = 1, 5, 10$ 和 15 的值实现。多尺度Retinex通过将单尺度Retinex的结果相加，然后将结果除以因子4来获得。

```python
#Multi Scale Retinex (MSR)
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Reading the input image
img=cv2.imread('Clock.tiff',0)
#Step 2: Performing SSR
sigma1,sigma2,sigma3,sigma4=1,5,10,15
img_ssr1 =np.log10(img)-np.log10(cv2.GaussianBlur(img, (15,15), sigma1))
img_ssr2 =np.log10(img)-np.log10(cv2.GaussianBlur(img, (15,15), sigma2))
img_ssr3 =np.log10(img)-np.log10(cv2.GaussianBlur(img, (15,15), sigma3))
img_ssr4 =np.log10(img)-np.log10(cv2.GaussianBlur(img, (15,15), sigma4))
#Obtaining MSR
img_msr=(img_ssr1 +img_ssr2 +img_ssr3 +img_ssr4)/4
res_msr=np.asanyarray(img_msr,dtype=np.float64)
res_ssr=np.asanyarray(img_ssr1,dtype=np.float64)
#Step 3: Displaying the result
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(res_ssr,cmap='gray'),plt.title('SSR output image'),
plt.axis('off'),plt.subplot(1,3,3),plt.imshow(res_msr,cmap='gray')
plt.title('MSR output image'),plt.axis('off')
plt.tight_layout()
```

图 4.124 比较SSR和MSR的Python代码

图 4.125 仿真结果

- 在本实验中，多尺度Retinex算法的结果优于单尺度Retinex算法。
- 造成此结果的原因是缩放因子的选择。
- 当缩放因子非常小时，会发生边缘增强，但背景信息会丢失。

## 4.13 Retinex算法

### 练习

1.  生成一个16 × 16的图像，除中心像素值为255外，其余所有像素值均为零。将此图像通过尺寸为3 × 3、5 × 5和7 × 7的盒式滤波器。显示输入图像和滤波后的图像，并对观察到的结果进行评论。
2.  生成一个16 × 16的图像，除中心像素值为255外，其余所有像素值均为零。将其通过3 × 3、5 × 5和7 × 7的高斯核，并对观察到的结果进行评论。
3.  生成一个256 × 256的测试图像，该图像在黑色背景上有一个白色方块。将此测试图像通过低通滤波器和高通滤波器。绘制输入图像、低通滤波图像和高通滤波图像的第128行的轮廓图，并对观察到的结果进行评论。
4.  生成一个7 × 7的图像，中心为白色像素，其余所有像素均为黑色。该图像的矩阵形式表示为
$$
\begin{bmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0
\end{bmatrix}
$$
应用5 × 5中值滤波器和均值滤波器处理该图像，并对观察到的结果进行评论。
5.  读取一个输入图像。向输入图像添加零均值单位方差的白噪声。对含噪图像执行直方图均衡化，并对观察到的结果进行评论。
6.  生成一个灰度级从黑色逐渐变化到白色的梯度图像。生成梯度图像后，将此图像通过一阶和二阶导数滤波器。绘制原始图像、滤波后的图像及其相应的轮廓图，并对观察到的结果进行评论。

### 客观题

1.  如果下面Python代码中的变量“img_in”表示一个8位灰度图像，那么“img_out”是
```python
img_out=img_in +100
```
A. 更亮的图像
B. 更暗的图像
C. 对比度增强的图像
D. 动态范围压缩的图像

2.  以下Python代码生成的掩模是
```python
import numpy as np
mask=np.array([[-1,-1,-1],[-1,8,-1],[-1,-1,-1]])
```
A. 低通滤波器
B. 高通滤波器
C. 带通滤波器
D. 带阻滤波器

3.  以下Python代码生成的掩模是
```python
import numpy as np
mask=np.array([[-1,-1,-1],[-1,10,-1],[-1,-1,-1]])
```
A. 低通滤波器
B. 高通滤波器
C. 高频强调滤波器
D. 带通滤波器

4.  如果下面Python代码中的变量“img_in”表示一个8位灰度图像，那么“img_out”表示
```python
Img_out=img_in>128
```
A. 对比度增强的灰度图像
B. 二值图像
C. 动态范围增强的灰度图像
D. 动态范围压缩的灰度图像

5.  以下Python代码中的掩模属于
```python
import numpy as np
mask=1/16*np.array([[1,2,1], [2,4,2],[1,2,1]])
```
A. 理想低通滤波器
B. 高斯低通滤波器
C. 理想高通滤波器
D. 高斯高通滤波器

6.  如果“img_in”是一个8位输入灰度图像，执行以下Python代码后，输出图像“img_out”的性质是什么？
```python
Img_out=255-img_in
```
A. 输入图像的负片
B. 输入图像的二值形式
C. 与输入图像完全相同的输出图像
D. 输入图像的对比度增强版本

7.  在以下Python代码中，如果“h1”表示低通滤波器掩模，“h2”表示高通滤波器掩模，那么变量“h”表示的掩模是
```python
import numpy as np
from scipy import signal
h1=1/9*np.ones((3,3))
h2=np.array([[0,-1,0],[-1,4,-1],[0,-1,0]])
h=signal.convolve2d(h1,h2,mode='same')
```
A. 低通滤波器
B. 高通滤波器
C. 带通滤波器
D. 带阻滤波器

8.  如果“img_in”是输入图像，以下Python代码表示
```python
import numpy as np
import cv2
sigma=100
img_out =np.log10(img_in)-np.log10(cv2.GaussianBlur(img_in, (15,15), sigma))
```
A. 直方图均衡化
B. 反锐化掩模
C. 单尺度Retinex算法
D. 多尺度Retinex算法

9.  图像亮区和暗区之间亮度差异的度量被称为
A. 图像的亮度
B. 图像的暗度
C. 图像的对比度
D. 图像的熵

10. 用于强调图像中高频分量，同时保留低频内容的滤波器是
A. 低通滤波器
B. 高通滤波器
C. 高通增强滤波器
D. 同态滤波器

11. 如果图像的直方图集中在强度尺度的较高一侧，该图像可能是
A. 亮图像
B. 暗图像
C. 彩色图像
D. 高对比度图像

12. 陈述1：低通滤波器对输入图像执行平滑处理。
陈述2：高通滤波对输入图像执行锐化处理。
A. 陈述1和2都为真
B. 陈述1为真，陈述2为假
C. 陈述1为假，陈述2为假
D. 陈述1和2都为假

13. 陈述1：均值滤波器是非线性滤波器。
陈述2：中值滤波器是线性滤波器。
A. 陈述1和2都为真
B. 陈述1为真，陈述2为假
C. 陈述1为假，陈述2为假
D. 陈述1和2都为假

14. 在掩模 $\begin{bmatrix} -1 & -1 & -1 \\ -1 & x & -1 \\ -1 & -1 & -1 \end{bmatrix}$ 中，“x”的值应为多少，才能使该掩模用于执行图像的高通滤波？
A. $-1$
B. 0
C. 8
D. $-8$

15. 根据下面的框图执行的操作执行的是
A. 图像负片
B. 反锐化掩模
C. 位平面切片
D. 对比度拉伸

16. “x”的值应为多少，才能使滤波器充当平均滤波器 $\frac{1}{x} \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}$？
A. 1
B. 3
C. 6
D. 9

## 第5章
图像去噪与图像复原

**学习目标**
阅读本章后，读者应熟悉以下概念：

-   数字图像中的噪声类型
-   用于抑制噪声的空间域和频率域滤波器
-   数字图像中不同类型的退化
-   用于图像复原的逆滤波器和维纳滤波器

**本章路线图**
本章的路线图以流程图形式给出，如图5.1所示。

**实验前问题**

1.  列举一些用于最小化数字图像中噪声的非线性滤波器。
2.  为什么中值滤波器被认为是非线性滤波器？
3.  列出双边滤波器的两个优点。
4.  提及双边滤波器的两个缺点。
5.  一幅图像受到周期性噪声污染。请说明最小化该噪声影响的步骤。
6.  在什么情况下应优先选择（1）高斯平滑和（2）中值滤波？
7.  图像复原中的退化函数在什么情况下被称为线性且移位不变的？
8.  假设退化函数是线性且移位不变的，退化过程是如何建模的？

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_5。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2025
S Esakkirajan 等，《*数字图像处理*》。
https://doi.org/10.1007/978-981-96-6382-8_5

17. 灰度值与该灰度值出现频率的关系图被称为

-   A. 图像的频谱
-   B. 图像的直方图
-   C. 图像的频谱图
-   D. 图像的尺度图

18. 识别幂等运算

-   A. 图像取反
-   B. 直方图均衡化
-   C. 对数变换
-   D. 幂律变换

19. 一个8位灰度图像的图像块由 $\begin{bmatrix} 100 & 110 & 90 \\ 80 & [55] & 65 \\ 75 & 67 & 72 \end{bmatrix}$ 给出。应用“取反变换”操作后，方括号内像素的值将是多少？

-   A. 100
-   B. 200
-   C. 150
-   D. 70

20. 能够压缩像素值变化范围大的图像动态范围的灰度变换是

-   A. 阈值处理
-   B. 灰度级切片
-   C. 对数变换
-   D. 对比度拉伸

21. 与拉普拉斯算子对应的掩模是

-   A. $\begin{bmatrix} 0 & -1 & 0 \\ -1 & -1 & -1 \\ 0 & -1 & 0 \end{bmatrix}$
-   B. $\begin{bmatrix} 0 & 1 & 0 \\ 1 & 1 & 1 \\ 0 & 1 & 0 \end{bmatrix}$
-   C. $\begin{bmatrix} 0 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 0 \end{bmatrix}$
-   D. $\begin{bmatrix} 0 & -1 & 0 \\ -1 & -4 & -1 \\ 0 & -1 & 0 \end{bmatrix}$

22. 下面显示的频率域掩模表示

![](img/f88e6a966edb922bd0b2ae87662c6c4b_315_0.png)

-   A. 低通滤波器
-   B. 高通滤波器
-   C. 带通滤波器
-   D. 带阻滤波器

23. 传递函数 $H[k,l] = \begin{cases} 1, & \sqrt{k^2 + l^2} \leq D_0, \\ 0, & \sqrt{k^2 + l^2} > D_0 \end{cases}$，其中“$D_0$”代表截止频率，表示

-   A. 低通滤波器
-   B. 高通滤波器
-   C. 带通滤波器
-   D. 带阻滤波器

24. 如果 $H[k, l]$ 表示低通滤波器的传递函数。那么表达式 $1 - H[k, l]$ 表示以下哪种滤波器的传递函数

-   A. 低通滤波器
-   B. 高通滤波器
-   C. 带通滤波器
-   D. 带阻滤波器

25. 断言：中值滤波器是非线性滤波器。
理由：中值滤波器违反了叠加原理

-   A. 断言和理由都正确
-   B. 断言正确，理由错误
-   C. 断言错误，理由可能正确
-   D. 断言和理由都错误

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | A | B | C | C | B | A | C | C | C | C |
| 题号 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 答案 | A | A | D | C | B | D | B | B | B | C |
| 题号 | 21 | 22 | 23 | 24 | 25 | | | | | |
| 答案 | C | C | A | B | A | | | | | |

### 实验前问题答案

1.  图像增强的目标是改善图像的视觉质量，以便为自动图像处理技术提供更好的图像。
2.  亮度是指图像整体的明暗程度。对比度是图像不同区域之间的亮度差异。
3.  同时对比是一种现象，即一个灰色块在与一个更暗的块相邻时看起来更亮。这是一种当两种相似颜色相互影响时显现的现象，改变了人们感知它们的方式。
4.  对于8位图像，图像取反的表达式为 $y[m, n] = 255 - x[m, n]$。图像取反也称为数字图像中灰度值的反转，其操作类似于数字电子学中的非门。
5.  图像的直方图是灰度值与该值像素数量的关系图。直方图的形状提供了关于图像性质的信息。
    (i) 非常窄的直方图意味着图像可能是低对比度图像。
    (ii) 分布广泛的直方图对应于高对比度图像。
    (iii) 向灰度级高端偏斜的直方图表明图像是亮图像。
    (iv) 向灰度级低端偏斜的直方图表明图像是暗图像。
6.  是的，多幅图像可以具有相同的直方图。直方图给出了灰度级出现的频率。它不传达与像素位置相关的信息。因此，多幅图像可以具有相同的直方图。
7.  从直方图中，无法以唯一的方式推导出图像，因为多幅图像可以具有相同的直方图。
8.  高通滤波器本质上是一种变化检测器，它不会保留背景信息，而背景信息通常是平滑的或具有许多低频分量。高通增强滤波器是一种高频强调滤波器，它将保留数字图像中的背景信息。
9.  幂等运算是指可以多次执行而不会改变初始应用之后结果的操作。即使重复多次，直方图均衡化的结果也不会在初始应用之后发生改变，因此它被认为是一种幂等运算。
10. 当灰度图像被输入到阈值处理操作时，将获得二值图像作为输出。阈值处理本质上是一种给出二值结果的逻辑运算。
11. 均值滤波器或平均滤波器具有平滑图像边缘的倾向，这将导致图像模糊。平均滤波器是用于最小化数字图像中加性噪声影响的工具。尽管它具有模糊图像的倾向，但它具有最小化加性噪声影响的能力，因此被优先使用。
12. 对数运算将乘法运算转换为加法运算。图像表示为

$$f(x,y) = i(x,y) \times r(x,y)$$

其中 $i(x, y)$ 表示照度，$r(x, y)$ 表示反射率。为了将乘法转换为加法，优先使用对数运算。此外，对数运算压缩了输入值的动态范围。对数运算也适用于动态范围压缩。
13. 基于频率域的图像滤波涉及的步骤如下。
    (i) 计算输入图像（$f[m, n]$）的傅里叶变换以获得系数 $F[k, l]$。
    (ii) 将图像的傅里叶系数（$F[k, l]$）与滤波器传递函数（$H[k, l]$）相乘。
    (iii) 对步骤 (ii) 中获得的结果执行逆傅里叶变换以获得滤波后的图像。
14. $H[k, l]$ 表示拉普拉斯掩模。因此，输出图像将是输入图像的高通滤波版本。该滤波器充当边缘检测器。
15. “Retinex”一词是“retina”（视网膜）和“cortex”（皮层）两个词的组合。Retinex理论的基本思想是，人类视觉系统确保一个物体的感知颜色在不同照明条件下保持相对恒定，这被称为颜色恒常性。两种主要的Retinex算法类型是（1）单尺度Retinex和（2）多尺度Retinex。

### 参考文献

1.  Alan C. Bovik，《*图像处理基础指南*》，Academic Press，2009。
2.  Kenneth R. Castleman，《*数字图像处理*》，Pearson Education，2007。
3.  Wilhelm Burger 和 Mark Burge，《*数字图像处理：使用Java的算法导论*》，Springer，2007。
4.  Scott E. Umbaugh，《*数字图像处理与分析*》，CRC Press，2011。
5.  William K. Pratt，《*数字图像处理*》，John Wiley and Sons，2007。

#### 5.1 引言

本章旨在讨论图像处理的两个重要方面，即图像去噪和图像复原。本章将讨论不同类型的噪声以及减轻噪声影响的方法。本章将给出用于最小化噪声影响的线性和非线性滤波技术。本章的第二部分将讨论不同类型的图像退化以及复原数字图像的方法。本章讨论的两种主要图像复原技术是：(1) 逆滤波器 和 (2) 维纳滤波器。

#### 5.2 数字图像中的噪声

图像噪声是像素强度值的随机变化。噪声在数字图像的采集、传输和处理过程中产生。数字图像中不同类型的噪声包括：(1) 高斯噪声，(2) 脉冲噪声，(3) 斑点噪声，和 (4) 周期性噪声。数字图像中噪声的分类如图 5.2 所示。

##### 5.2.1 高斯噪声

高斯噪声的常见来源包括放大器噪声、散粒噪声和胶片颗粒噪声。高斯分布的概率密度函数由下式给出

$$f(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^2}{2\sigma^2}}, x \geq 0$$ (5.1)

高斯噪声的特征由均值“$\mu$”和标准差“$\sigma$”描述。

**实验 5.1：向输入图像添加高斯噪声**
读取一幅输入图像。向输入图像添加均值为零、标准差分别为 50、75 和 150 的高斯白噪声。绘制输入图像和含噪图像。

向输入图像添加高斯白噪声的 Python 代码如图 5.3 所示，相应的输出显示在图 5.4 中。

图 5.3 所示程序中使用的内置函数总结在表 5.1 中。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Reading the input image
img=cv2.imread('cameraman.tif',0)
m,n=img.shape
#Step 2: Adding white Gaussian noise to the image
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean,std1,std2,std3=0,50,75,150
gauss_noise1=(cv2.randn(gauss_noise,mean,std1)).astype(np.uint8)
gauss_noise2=(cv2.randn(gauss_noise,mean,std2)).astype(np.uint8)
gauss_noise3=(cv2.randn(gauss_noise,mean,std3)).astype(np.uint8)
noisy_img1=cv2.add(img,gauss_noise1)
noisy_img2=cv2.add(img,gauss_noise2)
noisy_img3=cv2.add(img,gauss_noise3)
#Step 3: Displaying the results
fig = plt.figure(figsize=(8,6))
plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.axis('off'),plt.subplot(1,4,2),plt.imshow(noisy_img1,cmap='gray'),
plt.title('NI:'+'$\sigma={}$'.format(std1)),plt.axis('off')
plt.subplot(1,4,3),plt.imshow(noisy_img2,cmap='gray'),
plt.title('NI:'+'$\sigma={}$'.format(std2)),plt.axis('off')
plt.subplot(1,4,4),plt.imshow(noisy_img3,cmap='gray'),
plt.title('NI:'+'$\sigma={}$'.format(std3)),plt.axis('off')
plt.tight_layout()
```

图 5.3 向输入图像添加高斯白噪声的 Python 代码

图 5.4 向输入图像添加高斯白噪声的结果

#### 推论

关于添加高斯噪声，可以得出以下推论：

- 输入图像是“摄影师图像”。
- 添加到输入图像的噪声是加性高斯白噪声。
- 白噪声的参数是均值和标准差。均值固定为零，标准差分别增加到 50、75 和 150。
- 随着噪声标准差的增加，噪声的影响更大。

表 5.1 用于向输入图像添加白噪声的内置函数

| 序号 | 内置函数 | 库 | 用途 |
| :--- | :--- | :--- | :--- |
| 1 | Randn | cv2 | 生成服从正态或高斯分布的随机数 |
| 2 | Add | cv2 | 将两幅图像相加 |

##### 5.2.2 均匀噪声

均匀分布的概率密度函数由下式给出

$$f(x) = \begin{cases} \frac{1}{b-a}, & a \leq x < b, \\ 0, & \text{otherwise}. \end{cases}$$ (5.2)

其中“a”是最小值，“b”是最大值。

**实验 5.2：向输入图像添加均匀噪声**
本实验讨论向输入图像添加均匀噪声。添加服从均匀分布的随机噪声的 Python 代码如图 5.5 所示，相应的输出如图 5.6 所示。

**推论**

- 均匀噪声的下界保持为“0”。上界分别为 50、100 和 250。随着上界值的增加，噪声的影响更大。

```python
#Adding uniform noise to the input image
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Reading the input image
img=cv2.imread('cameraman.tif',0)
m,n=img.shape
#Step 2: Adding white Gaussian noise to the image
uni_noise=np.zeros((m,n),dtype=np.uint8)
ub1,ub2,ub3=50,100,250
uniform_noise1=(cv2.randu(uni_noise,0,ub1)).astype(np.uint8)
uniform_noise2=(cv2.randu(uni_noise,0,ub2)).astype(np.uint8)
uniform_noise3=(cv2.randu(uni_noise,0,ub3)).astype(np.uint8)
noisy_img1=cv2.add(img,uniform_noise1)
noisy_img2=cv2.add(img,uniform_noise2)
noisy_img3=cv2.add(img,uniform_noise3)
fig = plt.figure(figsize=(8,6))
plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.axis('off'),plt.subplot(1,4,2),plt.imshow(noisy_img1,cmap='gray'),
plt.title('NI:UB1={}'.format(ub1)),plt.axis('off')
plt.subplot(1,4,3),plt.imshow(noisy_img2,cmap='gray'),
plt.title('NI:UB2={}'.format(ub2)),plt.axis('off')
plt.subplot(1,4,4),plt.imshow(noisy_img3,cmap='gray'),
plt.title('NI:UB3={}'.format(ub3)),plt.axis('off')
plt.tight_layout()
```

图 5.5 向输入图像添加均匀白噪声的 Python 代码

图 5.6 向输入图像添加均匀白噪声的结果

##### 5.2.3 脉冲噪声

脉冲噪声源于模数转换器饱和、传输错误、存储器错误以及相机传感器中的故障像素。脉冲噪声有两种类型：椒盐噪声和随机值噪声。
椒盐噪声会随机地将一定数量的像素值改变为两个极端值，对于 8 位图像，即 0 或 255。在椒盐噪声中，黑色像素对应于椒噪声，通常出现在图像的较亮区域；而白色像素对应于盐噪声，出现在图像的较暗区域。其表达式为

$$y[m,n] = \begin{cases} x_{\min}, & \text{with probability } P_{\min}, \\ x_{\max}, & \text{with probability } P_{\max}, \\ x[m,n], & \text{with probability } 1 - P_{\max} - P_{\min}. \end{cases}$$ (5.3)

其中 $y[m, n]$ 表示被椒盐噪声污染的图像，$x[m, n]$ 是无噪声图像，$x_{\min}$ 和 $x_{\max}$ 分别表示像素的最小和最大强度值。

###### 实验 5.3：仅被盐噪声污染的图像

本实验的目标是读取输入图像并仅用盐噪声污染它。可以通过随机选择像素并将其值强制设为 255 来添加盐噪声。使用 random 库中可用的内置函数“randint”来随机选择像素的坐标。完成此任务的 Python 代码如图 5.7 所示，相应的输出如图 5.8 所示。

```python
#Salt noise only
import matplotlib.pyplot as plt
import cv2
import random
img=cv2.imread('cameraman.tif',0)
img_clone=img.copy()
m,n=img.shape[:2]
number_of_pixels = random.randint(100, 9000)
for i in range(number_of_pixels):
    y=random.randint(0, m - 1)
    x=random.randint(0, n - 1)
    img[x,y]=255
plt.subplot(1,2,1),plt.imshow(img_clone,cmap='gray')
plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(img,cmap='gray')
plt.title('Image with only salt noise'),plt.axis('off')
```

图 5.7 仅用盐噪声污染输入图像的 Python 代码

图 5.8 仅被盐噪声污染的输入图像

## 推断

从图5.8可以得出以下推断：

-   输入图像是“摄影师”图像。该图像仅被椒盐噪声中的盐噪声污染。在8位图像中，盐噪声的最大灰度级为255，呈现为白色。
-   可以观察到，噪声图像中随机出现白点，这对应于盐噪声。

###### 实验5.4：仅添加椒噪声的图像

本实验的目标是仅用椒噪声污染输入图像。椒噪声对应“黑色”。黑色的灰度级为0。创建椒噪声的逻辑是随机选择输入图像的像素，并强制其值为0。执行此任务的Python代码如图5.9所示，相应的输出如图5.10所示。

## 推断

-   从图5.10可以观察到，输入图像被随机出现的黑点污染，这对应于椒噪声。

###### 实验5.5：使用“Scikit”库的内置函数添加椒盐噪声

在本示例中，使用“scikit”库中可用的内置函数（`random_noise()`）向输入图像添加椒盐噪声。向输入图像添加椒盐噪声的Python代码如图5.11所示，相应的输出如图5.12所示。

```python
#仅椒噪声
import matplotlib.pyplot as plt
import cv2
import random
img=cv2.imread('cameraman.tif',0)
img_clone=img.copy()
m,n=img.shape[:2]
number_of_pixels = random.randint(100, 9000)
for i in range(number_of_pixels):
    y=random.randint(0, m - 1)
    x=random.randint(0, n - 1)
    img[x,y]=0
plt.subplot(1,2,1),plt.imshow(img_clone,cmap='gray')
plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(img,cmap='gray')
plt.title('Image with only pepper noise'),plt.axis('off')
```

图5.9 仅添加椒噪声的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_326_0.png)

图5.10 仅被椒噪声污染的输入图像

```python
import cv2
from skimage.util import random_noise
import matplotlib.pyplot as plt
#步骤1：读取输入图像
img=cv2.imread('cameraman.tif',0)
fig = plt.figure(figsize=(8,6))
plt.figure(1),plt.subplot(2,3,1),plt.axis('off')
plt.imshow(img,cmap='gray'),plt.title('Input image')
#步骤2：添加椒盐噪声
noise_amount=[0.01,0.1,0.2,0.5,0.8]
for i in range(len(noise_amount)):
    noise_img = random_noise(img, mode='s&p',amount=noise_amount[i])
    #步骤3：显示结果
    plt.subplot(2,3,i+2),plt.imshow(noise_img,cmap='gray')
    plt.title('Noise amount={}'.format(noise_amount[i])), plt.axis('off')
plt.tight_layout()
```

图5.11 向输入图像添加椒盐噪声

## 推断

从图5.12可以得出以下推断：

-   椒盐噪声是输入图像中黑色（灰度级0）和白色（灰度级255）像素的随机出现。
-   随着噪声密度的增加，噪声在输入图像中的影响变得可见。

###### 实验5.6：使用“Numpy”库添加椒盐噪声

本实验说明了使用“numpy”库向输入图像添加椒盐噪声的想法。Python代码如图5.13所示，相应的输出如图5.14所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_327_0.png)

图5.12 向输入图像添加椒盐噪声

## 推断

-   本实验说明了向输入图像添加椒盐噪声的想法。通过改变噪声的概率，可以改变噪声在输入图像中的影响。

##### 5.2.4 斑点噪声

斑点噪声是一种乘性噪声。斑点噪声的数学表达式为

$$g[m,n] = f[m,n] \times \eta[m,n]$$ (5.4)

其中 $f[m, n]$ 表示无噪声图像，$g[m, n]$ 表示噪声图像，$\eta[m, n]$ 表示斑点噪声。斑点噪声的方差越大，其对图像灰度值的影响就越大。

```python
import cv2
import numpy as np
import random
import matplotlib.pyplot as plt
#步骤1：读取输入图像
img=cv2.imread('cameraman.tif',0)
#步骤2：向输入图像添加噪声
prob=0.1
output = np.zeros(img.shape,np.uint8)
thres = 1 - prob
for i in range(img.shape[0]):
    for j in range(img.shape[1]):
        rdn = random.random()
        if rdn < prob:
            output[i][j] = 0
        elif rdn > thres:
            output[i][j] = 255
        else:
            output[i][j] = img[i][j]
#步骤3：显示结果
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.axis('off'),plt.subplot(1,2,2),plt.imshow(output,cmap='gray')
plt.title('Noisy image'),plt.axis('off')
plt.tight_layout()
```

图5.13 使用“numpy”库添加椒盐噪声的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_328_0.png)

图5.14 添加椒盐噪声的结果

###### 实验5.7：向图像添加斑点噪声

本实验讨论了斑点噪声的生成及其向输入图像的添加。说明斑点噪声生成的Python代码如图5.15所示，相应的输出如图5.16所示。

```python
import numpy as np
import matplotlib.pyplot as plt
img=np.ones([256,256])
img[68:188,58:188]=255
m,n=img.shape
mean, sigma = 5, 0.05
theta=sigma**2/mean
k=mean/theta
spec_noise=np.random.randn(m,n)
noisy_img=img*spec_noise
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.axis('off')
plt.title('Input image'),plt.subplot(1,2,2),plt.imshow(noisy_img,cmap='gray')
plt.title('Speckle noise'),plt.axis('off')
```

图5.15 向输入图像添加斑点噪声的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_329_0.png)

图5.16 向输入图像添加斑点噪声

## 推断

从本实验可以得出以下推断：

-   输入图像是一个合成图像，即黑色背景上的白色方块。
-   斑点噪声是一种乘性噪声。随着斑点噪声方差的增加，噪声对输入图像的影响将更加明显。
-   斑点噪声在输入图像上产生类似颗粒的图案。

##### 5.2.5 泊松噪声

泊松噪声可以用泊松过程来建模。泊松分布表示为

$P(f(x=k)) = \frac{\lambda^k e^{-\lambda}}{k!}$ (5.5)

上述模型假设图像 $f(x)$ 的每个像素都来自泊松分布。在公式(5.5)中，“$\lambda$”与曝光时间内撞击受体的光子数成正比。泊松噪声也称为“散粒噪声”。

**实验5.8：泊松噪声的生成及其向输入图像的添加**

本实验涉及泊松噪声的生成以及如何使用Python将其添加到输入图像。向输入图像添加泊松噪声的Python代码如图5.17所示，相应的输出如图5.18所示。

**推断**

从本实验可以得出以下推断：

-   输入图像是一个合成图像，黑色背景上有一个白色方块。
-   添加泊松噪声后，输入图像的灰度级发生变化，这在噪声图像中可见。
-   图中显示了输入图像和噪声图像第128行的轮廓，由此可以推断输入图像的轮廓是一个脉冲模式，其灰度值在0和255之间急剧变化，反之亦然。
-   噪声图像第128行的轮廓表明噪声图像中的灰度级存在波动。

```python
#泊松噪声
import numpy as np
import matplotlib.pyplot as plt
#步骤1：生成输入图像
img=np.ones([256,256])
img[68:188,58:188]=255
#步骤2：向输入图像添加泊松噪声
poisson_noise = np.sqrt(img) * np.random.normal(0, 1, img.shape)
noisy_img = img + poisson_noise
#步骤3：显示结果
fig = plt.figure(figsize=(8,6))
plt.subplot(2,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(2,2,2),plt.imshow(noisy_img,cmap='gray')
plt.title('Poisson noise'),plt.axis('off'),plt.subplot(2,2,3),plt.plot(img[128,:])
plt.title('Profile of 128th row of input image'),plt.xlabel('128th Row'),
plt.ylabel('Pixel Intensity'),plt.subplot(2,2,4),plt.plot(noisy_img[128,:])
plt.title('Profile of 128th row of Noisy image'),plt.xlabel('128th Row'),plt.ylabel('Pixel Intensity')
plt.tight_layout()
```

**图5.17** 向输入图像添加泊松噪声的Python代码

##### 5.2.6 瑞利噪声

瑞利噪声遵循瑞利分布。瑞利分布的概率密度函数由下式给出

$$f(x) = \frac{x}{\sigma^2} e^{-\frac{x^2}{2\sigma^2}}, x \geq 0$$ (5.6)

其中“$\sigma$”代表尺度参数。瑞利分布的均值和方差由下式给出

$$\text{Mean} = \sigma \sqrt{\frac{\pi}{2}}$$ (5.7)

$$\text{Var} = \sigma^2 \frac{4 - \pi}{2}$$ (5.8)

###### 实验 5.9：瑞利噪声

本实验讨论瑞利噪声的生成并将其添加到输入图像中。将瑞利噪声添加到输入图像的Python代码如图5.19所示，相应的输出如图5.20所示。

### 推论

- 将瑞利噪声添加到输入图像后，可以观察到输入图像灰度级的波动，这从图5.20中可以明显看出。

```python
#Rayleigh noise
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Generation of input image
img=np.ones([256,256])
img[68:188,58:188]=255
#Step 2: Generation of noise
noise_std = 0.05
noise = np.random.rayleigh(noise_std, img.shape)
#Step 3: Adding noise to the input image
noisy_img = cv2.addWeighted(img, 1, noise, 10, 0.0).astype(np.uint8)
#Step 4: Displaying the result
fig = plt.figure(figsize=(7,6))
plt.subplot(2,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(2,2,2),plt.imshow(noisy_img,cmap='gray'),plt.title('Rayleigh noise'),plt.axis('off')
plt.subplot(2,2,3),plt.plot(img[150,:]),plt.xlabel('150th Row'),plt.ylabel('Pixel Intensity')
plt.title('Profile of 150th row of input image'),plt.subplot(2,2,4),plt.plot(noisy_img[150,:]),
plt.xlabel('150th Row'),plt.ylabel('Pixel Intensity'),plt.title('Profile of 150th row of Noisy image')
plt.tight_layout()
```

图 5.19 将瑞利噪声添加到输入图像的Python代码

图 5.20 将瑞利噪声添加到输入图像的结果

##### 5.2.7 周期性噪声

周期性噪声通过添加重复模式来破坏数字图像。在图像采集过程中，由电气干扰产生的正弦噪声函数被添加到纯净图像内容中，导致自然图像受到周期性噪声的破坏。周期性噪声将其分量与未损坏的像素值混合，这在空间域中难以最小化。

###### 实验 5.10：周期性噪声

本示例处理将周期性模式添加到输入测试图像，从而产生周期性噪声。执行此任务的Python代码如图5.21所示，相应的输出如图5.22所示。

```python
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Generating the grating patterns
x=np.arange(-.5,.5,1/100)
y=np.arange(-.5,.5,1/100)
X,Y=np.meshgrid(x,y)
fx1,fy1,fx2,fy2,fx3,fy3=0,10,10,0,10,10
grating1=np.sin(2*np.pi*(fx1*X+fy1*Y))
grating2=np.sin(2*np.pi*(fx2*X+fy2*Y))
grating3=np.sin(2*np.pi*(fx3*X+fy3*Y))
#Step 2: Test image generation
img=np.zeros([100,100])
r=40
m,n=img.shape[:2]
for i in range(0,m):
    for j in range(0,n):
        if (i-50)**2 +(j-50)**2<r**2:
            img[i,j]=1
#Step 3: Adding noise to the input image
img1=img+grating1
img2=np.add(img,grating2)
img3=np.add(img,grating3)
#Step 4: Displaying the results
fig = plt.figure(figsize=(8,6))
plt.subplot(3,3,1),plt.imshow(img,cmap='gray'),plt.title('Test image'),plt.axis('off'),
plt.subplot(3,3,2),plt.imshow(img,cmap='gray'),plt.title('Test image'),plt.axis('off'),
plt.subplot(3,3,3),plt.imshow(img,cmap='gray'),plt.title('Test image'),plt.axis('off'),
plt.subplot(3,3,4),plt.imshow(grating1,cmap='gray'),plt.title('$f_x=05$'),plt.xticks([]),
plt.yticks([]),plt.subplot(3,3,5),plt.imshow(grating2,cmap='gray'),plt.title('$f_y=05$'),
plt.xticks([]),plt.yticks([]),plt.subplot(3,3,6),plt.imshow(grating3,cmap='gray'),
plt.title('$f_x=10,f_y=10$'),plt.xticks([]),plt.yticks([]),plt.subplot(3,3,7),
plt.imshow(img1,cmap='gray'),plt.title('Noisy image-1'),plt.xticks([]),plt.yticks([]),
plt.subplot(3,3,8),plt.imshow(img2,cmap='gray'),plt.title('Noisy image-2'),plt.xticks([]),
plt.yticks([]),plt.subplot(3,3,9),plt.imshow(img3,cmap='gray'),plt.title('Noisy image-3'),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 5.21 将周期性噪声添加到测试图像的Python代码

**图 5.22** 将周期性噪声添加到输入图像

### 推论

从图5.22可以得出以下推论：

- 输入测试图像是黑色背景上的白色圆圈。
- 生成了三种不同类型的周期性噪声模式。第一种噪声模式是通过将x轴方向的频率分量设置为零获得的；第二种噪声模式是通过将y轴方向的频率分量设置为零获得的，而第三种噪声模式是通过保留x和y方向的频率分量获得的。
- 将这三种不同的噪声模式添加到输入测试图像中，分别得到三幅噪声图像，即噪声图像-1、噪声图像-2和噪声图像-3。

#### 5.3 用于噪声最小化的滤波器

去噪的目标是最小化噪声的影响，以恢复真实图像。图像去噪的主要挑战如下：(1) 应保留图像的边缘；(2) 数字图像中的平坦区域应保持平滑；(3) 应保留图像中的纹理；(4) 不应产生新的伪影。滤波器的两大分类是(1) 空间域滤波器和(2) 变换域滤波器。空间域滤波器可进一步分为(1) 线性滤波器和(2) 非线性滤波器。均值滤波器是线性滤波器的一个例子，而中值滤波器是非线性滤波器的一个例子。均值滤波器在最小化高斯噪声的影响方面是有效的，而中值滤波器是有效最小化椒盐噪声影响的工具。

##### 5.3.1 均值滤波器或平均滤波器

在均值滤波器中，输出图像是通过将输入图像中的每个像素替换为其局部邻域中每个像素的平均值来获得的。常用的邻域或核为3 × 3、5 × 5、7 × 7等。

###### 实验 5.11：噪声图像的平均滤波

在本示例中，输入图像被均值为0、标准差为100的高斯噪声破坏。噪声图像通过两个平均滤波器。滤波器1使用3 × 3的掩模或核，而滤波器2使用9 × 9的掩模。执行此任务的Python代码如图5.23所示，相应的输出如图5.24所示。

### 推论

从图5.24可以得出以下推论：

- 输入的“时钟图像”被高斯噪声破坏。
- 噪声图像通过核大小为3 × 3和9 × 9的两个平均滤波器。
- 3 × 3均值滤波器试图最小化高斯噪声的影响，但噪声并未完全最小化。
- 9 × 9均值滤波器完全最小化了噪声的影响，但滤波后的图像变得模糊。尽管9 × 9均值滤波器最小化了噪声的影响，但图像中的精细细节丢失，导致图像模糊。

##### 5.3.2 平均和加权平均滤波器

在平均滤波器中，待处理的像素被赋予相等的权重，而在加权平均滤波器中，中心像素和紧邻的邻居被赋予更大的权重。3 × 3平均滤波器的核为$\frac{1}{9} \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}$，3 × 3加权平均滤波器的核为$\frac{1}{16} \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 1 \end{bmatrix}$。

```python
#Average filtering
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
#Step 2: Adding white Gaussian noise to the image
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean,std=0,100
gauss_noise=(cv2.randn(gauss_noise,mean,std)).astype(np.uint8)
noisy_img1=cv2.add(img,gauss_noise)
#Step 3: Defining two averaging filter
kernel1=np.ones((3,3),np.float32)/9
kernel2 = np.ones((9,9),np.float32)/81
#Step 4: Passing the noisy image through averaging filter
filtered_img1 = cv2.filter2D(noisy_img1,-1,kernel1)
filtered_img2 = cv2.filter2D(noisy_img1,-1,kernel2)
#Step 5: Displaying the results
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),
plt.title('Clean image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),
plt.imshow(noisy_img1,cmap='gray'),plt.title('Noisy image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(filtered_img1,cmap='gray'),plt.title('3 x 3 Mean filter')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(filtered_img2,cmap='gray')
plt.title('9 x 9 Mean filter'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 5.23 对噪声图像执行平均滤波的Python代码

图 5.24 噪声图像平均滤波的结果

###### 实验 5.12：噪声图像的平均和加权平均滤波

在本实验中，输入的“时钟图像”被均值为10、标准差为75的高斯噪声破坏。然后，将损坏的图像通过平均和加权平均滤波器，以获得滤波后的图像。执行此任务的Python代码如图5.25所示，相应的输出如图5.26所示。

import numpy as np
import cv2
import matplotlib.pyplot as plt
#步骤 1：读取输入图像
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
#步骤 2：向图像添加白色高斯噪声
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean,std=10,75
gauss_noise=(cv2.randn(gauss_noise,mean,std)).astype(np.uint8)
noisy_img=cv2.add(img,gauss_noise)
#步骤 3：定义平均滤波器
ave_kernel=np.ones((3,3),np.float32)/9
wave_kernel=1/16*np.array([[1,2,1],[2,4,2],[1,2,1]])
#步骤 4：对噪声图像进行滤波
filtered_img1 = cv2.filter2D(noisy_img,-1,ave_kernel)
filtered_img2 = cv2.filter2D(noisy_img,-1,wave_kernel)
#步骤 5：显示结果
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray')
plt.title('Clean image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),
plt.imshow(noisy_img,cmap='gray'),plt.title('Noisy image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,3),plt.imshow(filtered_img1,cmap='gray')
plt.title('Average filter'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(filtered_img2,cmap='gray')
plt.title('Weighted Average filter'),plt.xticks([]),plt.yticks([])
plt.tight_layout()

图 5.25 对噪声图像执行平均和加权平均的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_337_0.png)

图 5.26 平均和加权平均滤波器输出结果

## 推断

从图 5.26 可以得出以下推断：

- 输入的“时钟图像”是一幅干净的图像。输入图像被高斯噪声污染，从而得到“噪声图像”。
- 噪声图像通过 3 × 3 平均和 3 × 3 加权平均滤波器。加权平均滤波器的视觉质量似乎优于平均滤波器的视觉质量。

#### 5.4 非线性空间域滤波器

如果一个滤波器不遵循叠加原理，则它是非线性的。该滤波器将违反可加性或齐次性。本章讨论的非线性滤波器是统计排序滤波器，包括最小值滤波器、最大值滤波器和中值滤波器。

##### 5.4.1 Alpha 裁剪均值滤波器

Alpha 裁剪均值滤波器移除 d/2 个最低和 d/2 个最高灰度级，以处理剩余的“mn − d 个像素”，其中“m”和“n”表示掩模的行数和列数。Alpha 裁剪均值滤波器的表达式为

$$g(x,y) = \frac{1}{mn-d} \sum_{(s,t) \in S_{xy}} f_r(s,t)$$

Alpha 裁剪均值滤波器是中值滤波器和均值滤波器之间的平衡。

**实验 5.13：Alpha 裁剪均值滤波器与均值滤波器对比**
在本实验中，输入的“摄影师”图像被椒盐噪声污染。然后，噪声图像通过均值和 Alpha 裁剪均值滤波器。均值和 Alpha 裁剪均值滤波器的掩模为 5 × 5 掩模。执行此任务的 Python 代码如图 5.27 所示，相应结果如图 5.28 所示。

**推断**
- 从图 5.28 可以看出，在最小化椒盐噪声对数字图像的影响方面，Alpha 裁剪均值滤波器的视觉质量略优于均值滤波器。

##### 5.4.2 最小值滤波器

最小值滤波器将给定像素替换为图像局部区域内所有像素的最小值。最小值滤波器有效地最小化了“盐噪声”的影响。但是，如果图像被“椒噪声”污染，则它不是一个好的选择。

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
import random
#步骤 1：读取输入图像
img=cv2.imread('cameraman.tif',0)
m,n=img.shape
#步骤 2：向图像添加椒盐噪声
prob=0.09
noisy_img = np.zeros(img.shape,np.uint8)
thres = 1 - prob
for i in range(img.shape[0]):
    for j in range(img.shape[1]):
        rdn = random.random()
        if rdn < prob:
            noisy_img[i][j] = 0
        elif rdn > thres:
            noisy_img[i][j] = 255
        else:
            noisy_img[i][j] = img[i][j]
#步骤 3：均值滤波器
kernel=np.ones((5,5),np.float32)/25
filtered_img1 = cv2.filter2D(noisy_img,-1,kernel)
#步骤 4：Alpha 裁剪均值滤波器
kernel_size, d=5,10
r = kernel_size // 2
padded_image = np.pad(noisy_img, r, mode='reflect')
filtered_img2 = np.zeros(noisy_img.shape)
    # 遍历所有像素
for i in range(n):
    for j in range(m):
        neighbors = list(padded_image[i-r:i+r+1, j-r:j+r+1].reshape(-1))
        neighbors.sort()
        neighbors_pruned = neighbors[r:-r]
        filtered_img2[i, j] = (1/(m*n - d)) * sum(neighbors_pruned)
#步骤 5：显示结果
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),
plt.title('Clean image'),plt.axis('off'),plt.subplot(1,4,2),plt.imshow(noisy_img,cmap='gray'),
plt.title('Noisy image'),plt.axis('off'),plt.subplot(1,4,3),plt.imshow(filtered_img1,cmap='gray')
plt.title('3 x 3 Mean filter'),plt.axis('off'),plt.subplot(1,4,4),
plt.imshow(filtered_img2,cmap='gray'),plt.title('Alpha trimmed mean filter'),plt.axis('off')
plt.tight_layout()
```

图 5.27 比较均值滤波器与 Alpha 裁剪均值滤波器的 Python 代码

###### 实验 5.14：仅针对盐噪声污染图像的最小值滤波器

在本实验中，输入图像仅被盐噪声污染。噪声图像通过最小值滤波器。形态学运算符“腐蚀”用于实现最小值滤波器。使用形态学运算符时，必须定义结构元素的形状和大小。在这种情况下，使用大小为 (3×3) 的矩形结构元素。实现最小值滤波器的 Python 代码如图 5.29 所示，相应输出如图 5.30 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_340_0.png)

图 5.28 均值滤波器和 Alpha 裁剪均值滤波器的结果

```
#最小值滤波器
import matplotlib.pyplot as plt
import cv2
import random
img=cv2.imread('cameraman.tif',0)
img_clone=img.copy()
m,n=img.shape[:2]
number_of_pixels = random.randint(5, 10000)
for i in range(number_of_pixels):
    y=random.randint(0, m - 1)
    x=random.randint(0, n - 1)
    img[x,y]=255
#最小值滤波器
size = (3, 3)
shape = cv2.MORPH_RECT
kernel = cv2.getStructuringElement(shape, size)
min_img = cv2.erode(img, kernel)
plt.subplot(1,3,1),plt.imshow(img_clone,cmap='gray'),plt.title('Input image'),
plt.axis('off'),plt.subplot(1,3,2),plt.imshow(img,cmap='gray'),plt.title('Noisy image'),
plt.axis('off'),plt.subplot(1,3,3),plt.imshow(min_img,cmap='gray')
plt.title('Minimum filter output'),plt.axis('off')
plt.tight_layout()
```

图 5.29 对仅被盐噪声污染的图像应用最小值滤波器的 Python 代码

## 推断

从图 5.30 可以得出以下推断：

- 输入图像仅被盐噪声污染。从噪声图像中，可以观察到白点的随机出现。
- 噪声图像通过最小值滤波器。噪声的影响被最小化。因此，最小值滤波器是仅最小化数字图像中盐噪声的有效工具。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_341_0.png)

图 5.30 仅针对盐噪声的最小值滤波器

```
#最小值滤波器：仅椒噪声
import matplotlib.pyplot as plt
import cv2
import random
img=cv2.imread('cameraman.tif',0)
img_clone=img.copy()
m,n=img.shape[:2]
number_of_pixels = random.randint(5, 10000)
for i in range(number_of_pixels):
    y=random.randint(0, m - 1)
    x=random.randint(0, n - 1)
    img[x,y]=0
#最小值滤波器
size = (3, 3)
shape = cv2.MORPH_RECT
kernel = cv2.getStructuringElement(shape, size)
min_img = cv2.erode(img, kernel)
plt.subplot(1,3,1),plt.imshow(img_clone,cmap='gray'),plt.title('Input image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(img,cmap='gray')
plt.title('Noisy image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(min_img,cmap='gray'),plt.title('Minimum filter output'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

图 5.31 对仅椒噪声应用最小值滤波器的 Python 代码

###### 实验 5.15：针对椒噪声的最小值滤波器

在本实验中，输入图像仅被椒噪声污染。噪声图像通过最小值滤波器。完成此任务的 Python 代码如图 5.31 所示，相应输出如图 5.32 所示。

##### 5.4.3 最大值滤波器

最大值滤波器将给定像素替换为图像局部区域内所有像素的最大值。最大值滤波器能有效最小化“椒盐噪声”中“椒噪声”的影响。然而，如果图像受到“盐噪声”的污染，它则不是一个好的选择。

###### 实验 5.16：针对仅受椒噪声污染图像的最大值滤波器

本实验旨在说明最大值滤波器是有效最小化仅椒噪声影响的工具。输入图像仅被椒噪声污染。含噪图像通过最大值滤波器处理。最大值滤波器通过形态学操作“膨胀”实现。选择的结构元素是矩形，其大小为 3 × 3。执行此任务的 Python 代码如图 5.33 所示，相应的输出如图 5.34 所示。

```python
#Maximum filter: only pepper noise
import matplotlib.pyplot as plt
import cv2
import random
img=cv2.imread('cameraman.tif',0)
img_clone=img.copy()
m,n=img.shape[:2]
number_of_pixels = random.randint(100, 10000)
for i in range(number_of_pixels):
    y=random.randint(0, m - 1)
    x=random.randint(0, n - 1)
    img[x,y]=0
#Maximum filter
size = (3, 3)
shape = cv2.MORPH_RECT
kernel = cv2.getStructuringElement(shape, size)
min_img = cv2.dilate(img, kernel)
plt.subplot(1,3,1),plt.imshow(img_clone,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(img,cmap='gray'),plt.title('Noisy image'),plt.axis('off')
plt.subplot(1,3,3),plt.imshow(min_img,cmap='gray'),plt.title('Maximum filter output'),plt.axis('off')
plt.tight_layout()
```

图 5.33 对含噪图像应用最大值滤波器的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_343_0.png)

图 5.34 对仅受椒噪声污染图像的最大值滤波器处理结果

### 推论

从本实验可以得出以下推论：

- 输入图像仅被椒噪声污染。
- 通过观察含噪图像中随机出现的黑点可以证实这一点。
- 含噪图像通过最大值滤波器处理。
- 最大值滤波器能有效最小化椒噪声的影响。

###### 实验 5.17：针对仅受盐噪声污染图像的最大值滤波器

本实验尝试将最大值滤波器应用于仅受盐噪声污染的图像。执行此尝试的 Python 代码如图 5.35 所示，相应的输出如图 5.36 所示。

```python
#Maximum filter: only salt noise
import matplotlib.pyplot as plt
import cv2
import random
img=cv2.imread('cameraman.tif',0)
img_clone=img.copy()
m,n=img.shape[:2]
number_of_pixels = random.randint(100, 10000)
for i in range(number_of_pixels):
    y=random.randint(0, m - 1)
    x=random.randint(0, n - 1)
    img[x,y]=255
#Maximum filter
size = (3, 3)
shape = cv2.MORPH_RECT
kernel = cv2.getStructuringElement(shape, size)
min_img = cv2.dilate(img, kernel)
plt.subplot(1,3,1),plt.imshow(img_clone,cmap='gray'),plt.title('Input image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(img,cmap='gray')
plt.title('Noisy image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(min_img,cmap='gray'),plt.title('Maximum filter output'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

图 5.35 对仅受盐噪声污染图像应用最大值滤波器的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_344_0.png)

图 5.36 对仅受盐噪声污染图像的最大值滤波器输出

### 推论

从本实验可以得出以下推论：

- 输入图像仅被盐噪声污染。
- 含噪图像通过最大值滤波器处理。
- 最大值滤波器倾向于放大噪声的影响。
- 因此，最大值滤波器在最小化图像中的纯盐噪声方面效果不佳。

##### 5.4.4 中值滤波器

中值滤波器是有效最小化椒盐噪声影响的滤波器。中值滤波器是一种非线性滤波器，因为它违反了叠加原理。

###### 实验 5.18：中值滤波器

本实验演示了中值滤波器在最小化椒盐噪声影响方面的效果。程序读取输入图像，并通过椒盐噪声污染图像。含噪图像分别通过大小为 3 × 3 和 5 × 5 的两个中值滤波器处理。执行此任务的 Python 代码如图 5.37 所示，相应的输出如图 5.38 所示。

```python
#Median filter
import cv2
import numpy as np
import matplotlib.pyplot as plt
import random
#Step 1: Reading the input image
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
#Step 2: Adding salt and pepper noise to the image
prob=0.2
noisy_img = np.zeros(img.shape,np.uint8)
thres = 1 - prob
for i in range(img.shape[0]):
    for j in range(img.shape[1]):
        rdn = random.random()
        if rdn < prob:
            noisy_img[i][j] = 0
        elif rdn > thres:
            noisy_img[i][j] = 255
        else:
            noisy_img[i][j] = img[i][j]
#Step 3: Median filter
kernel_1,kernel_2=3,5
filtered_img1=cv2.medianBlur(noisy_img,kernel_1)
filtered_img2=cv2.medianBlur(noisy_img,kernel_2)
#Step 4: Displaying the results
fig = plt.figure(figsize=(8,6))
plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('Clean image'),plt.axis('off')
plt.subplot(1,4,2),plt.imshow(noisy_img,cmap='gray'),plt.title('Noisy image')
plt.axis('off'),plt.subplot(1,4,3),plt.imshow(filtered_img1,cmap='gray')
plt.title('3 x 3 median filter'),plt.axis('off'),plt.subplot(1,4,4),plt.imshow(filtered_img2,cmap='gray')
plt.title('5x5 median filter'),plt.axis('off')
plt.tight_layout()
```

图 5.37 对含噪图像执行中值滤波的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_345_0.png)

图 5.38 用于最小化椒盐噪声的中值滤波器

### 推论

从本实验可以观察到以下推论：

- 输入的“时钟图像”被椒盐噪声污染。
- 含噪图像通过 3 × 3 和 5 × 5 中值滤波器处理。
- 随着窗口尺寸的增大，噪声的影响得以最小化，但代价是边缘信息变得模糊。

#### 5.5 双边滤波器

Tomasi 和 Manduchi (1998) 首次提出双边滤波器作为一种非线性边缘保持滤波器，它结合了值域滤波和空域滤波。该方法是非迭代的、局部的且简单的。双边滤波器取局部邻域内像素的加权和；权重取决于空间距离和强度距离。从数学上讲，像素位置“x”处的双边滤波器输出计算如下

$$\tilde{I}(x) = \frac{1}{C} \sum_{y \in N(x)} e^{-\frac{\|y-x\|^2}{2\sigma_d^2}} e^{-\frac{|I(y)-I(x)|^2}{2\sigma_r^2}} I(y) \quad (5.10)$$

其中“$\sigma_d$”和“$\sigma_r$”是分别控制空域和值域权重衰减的参数，$N(x)$ 是像素 $I(x)$ 的空间邻域，$C$ 是归一化常数，由下式给出

$$C = \sum_{y \in N(x)} e^{-\frac{\|y-x\|^2}{2\sigma_d^2}} e^{-\frac{|I(y)-I(x)|^2}{2\sigma_r^2}} \quad (5.11)$$

公式 (5.10) 中的第一个指数项是空域滤波项，第二个指数项是值域滤波项。因此，双边滤波是空域滤波和值域滤波的结合。在像高斯滤波器这样的空域滤波器中，滤波器权重是根据空间邻近性分配的，这往往会模糊边缘。在值域滤波器中，滤波器权重是根据强度差分配的。这里，考虑与中心像素强度相似的像素进行模糊处理。双边滤波器结合了空域和值域滤波。因此，双边滤波器在有效平滑输入图像的同时，保留了其边缘信息。

双边滤波将“x”处的像素值替换为相似且邻近像素值的平均值。在平滑区域，双边滤波器充当标准的空域滤波器，但在存在尖锐边界的情况下，值域滤波器开始发挥作用。例如，当双边滤波器以边界亮侧的一个像素为中心时，值域项对于同一侧的像素取值接近“1”，对于暗侧的像素取值接近“0”。因此，滤波器将中心亮像素替换为其邻域内亮像素的平均值，并忽略暗像素。反之，当滤波器以暗像素为中心时，亮像素被忽略。因此，双边滤波器有效地保留了边缘。两个参数“$\sigma_d$”和“$\sigma_r$”控制着双边滤波器的行为。

#### 5.6 非局部均值滤波

非局部均值滤波倾向于通过利用自然图像中的冗余性来最小化噪声的影响。冗余性源于重复的模式。非局部均值滤波通过比较像素块的相似性来估计用于平均的系数。它试图在通过平均消除噪声的同时，识别出需要保留的特征。要实现非局部均值滤波，必须在每个像素处计算所有其他像素的权重。非局部均值滤波的计算复杂度为 $O(DN^2)$，其中“$N$”是图像中的像素数，“$D$”是块的大小。通过将搜索限制在局部邻域内的块中，可以最小化计算复杂度。

设像素周围的搜索窗口由 $\Omega$ 表示，对于给定的图像 $f(m, n)$，滤波后的图像 $\hat{f}[m, n]$ 表示为

$$\hat{f}(m,n) = \sum_{\forall k,l \in \Omega_s} w((m,n),(k,l)) \cdot f(k,l) \quad (5.12)$$

权重 $w(m,n)(k,l)$ 基于像素 $(m, n)$ 和 $(k, l)$ 的邻域（$N_{m, n}$）和（$N_{k, l}$）之间的相似性，其中 $N_p$ 是以像素 $p$ 为中心、半径为 $R_p$ 的方形子图像窗口。权重使用以下公式计算

$$w(m,n)(k,l) = \frac{K\left(N_{m,n} - N_{k,l} / h\right)}{\sum_{\forall k,l \in \Omega_s} K\left(N_{m,n} - N_{k,l} / h\right)} \quad (5.13)$$

其中 $K(\chi)$ 是核函数，“$h$”是指数衰减控制参数。

##### 实验 5.22：非局部均值滤波

计算机视觉库中内置的函数“fastNlMeansDenoising()”可用于实现非局部均值滤波。该内置函数的语法为 cv2.fastNlMeansDenoising('输入图像', '输出图像', 'h', 模板窗口大小, 搜索窗口大小)

- 输入图像：灰度图像
- 输出图像：灰度图像
- h：调节滤波强度的参数。
- 模板窗口大小：用于计算权重的模板块的像素大小。
- 搜索窗口大小：用于计算给定像素加权平均值的窗口的像素大小。

在本实验中，读取输入图像，然后用均值为零、标准差为 100 的加性高斯噪声对其进行破坏。将含噪图像输入非局部均值（NLM）滤波器。NLM 滤波器的模板窗口大小和搜索窗口大小分别固定为 7 和 21，而滤波强度分别设置为 10、20、40 和 80。执行此任务的 Python 代码如图 5.45 所示，相应的输出如图 5.46 所示。

##### 实验 5.19：双边滤波

读取输入“时钟图像”。向输入图像添加均值为零、标准差 = 20 的高斯噪声。现在将含噪图像通过 sigma_colour 值为 90、sigma_space 值为 10 的双边滤波器。将像素邻域大小分别设置为 5、7、9 和 11，并对观察到的结果进行评论。
执行上述任务的 Python 代码如图 5.39 所示，相应的输出如图 5.40 所示。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean, std=0, 20
gauss_noise=(cv2.randn(gauss_noise,mean,std)).astype(np.uint8)
noisy_img=cv2.add(img,gauss_noise)
neighborhood=[5,7,9,11]
plt.figure(figsize=(8, 6)),plt.figure(1),plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),
plt.title('Clean image'),plt.axis('off'),plt.subplot(2,3,2),
plt.imshow(noisy_img,cmap='gray'),plt.title('Noisy image'),plt.axis('off')
for i in range(len(neighborhood)):
    img_filtered=cv2.bilateralFilter(noisy_img,neighborhood[i],90,10)
    plt.figure(1),plt.subplot(2,3,i+3)
    plt.imshow(img_filtered,cmap='gray'),plt.axis('off')
    plt.title('Filtered image with d={}'.format(neighborhood[i]))
plt.tight_layout()
```

图 5.39 对含噪图像进行不同邻域双边滤波的 Python 代码

### 推论

从本实验中，可以得出以下推论：

- 输入图像是 256 × 256、8 位的时钟图像。
- 向输入图像添加高斯噪声以获得含噪图像，如图 5.40 所示。
- 不同像素邻域选择下的滤波图像如图 5.40 所示。从该图中可以观察到，随着邻域大小的增加，噪声的影响以图像模糊为代价被最小化。
- 当像素邻域从 5、7、9 变化到 11 时，可以观察到对于“d = 11”的选择，噪声的影响被最小化，但模糊效应更明显。

##### 实验 5.20：不同域值对双边滤波器的影响

读取输入“时钟图像”。向输入图像添加均值为零、标准差 = 100 的高斯噪声。现在将含噪图像通过像素邻域大小为 5、sigma_colour 值为 90、sigma_space 值分别为 50、100、150 和 200 的双边滤波器，并对观察到的结果进行评论。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_348_0.png)

图 5.40 无噪、含噪和滤波图像的显示

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean, std=0,100
gauss_noise=(cv2.randn(gauss_noise,mean,std)).astype(np.uint8)
noisy_img=cv2.add(img,gauss_noise)
sigma_domain=[50,100,150,200]
plt.figure(figsize=(8,6)),plt.figure(1),plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),
plt.title('Clean image'),plt.axis('off'),plt.subplot(2,3,2),plt.imshow(noisy_img,cmap='gray'),
plt.title('Noisy image'),plt.axis('off')
for i in range(len(sigma_domain)):
    img_filtered=cv2.bilateralFilter(noisy_img,5,90,sigma_domain[i])
    plt.figure(1),plt.subplot(2,3,i+3),plt.axis('off'),    plt.imshow(img_filtered,cmap='gray')
    plt.title('Filtered image with $\sigma_d={}$'.format(sigma_domain[i]))
plt.tight_layout()
```

图 5.41 对含噪图像进行不同域滤波器选择的双边滤波的 Python 代码

执行上述任务的 Python 代码如图 5.41 所示，相应的输出如图 5.42 所示。

### 推论

从图 5.42 可以得出以下推论：

![](img/f88e6a966edb922bd0b2ae87662c6c4b_349_0.png)

图 5.42 无噪、含噪和滤波图像的显示

- 输入图像是 256 × 256、8 位的时钟图像。
- 向输入图像添加高斯噪声以获得含噪图像。
- 不同域滤波器选择下的滤波图像如图 5.42 所示。从该图中可以观察到，随着域滤波器标准差值的增加，噪声的影响被最小化。

##### 实验 5.21：不同范围滤波器选择下的双边滤波

读取输入“时钟图像”。向输入图像添加均值为零、标准差 = 100 的高斯噪声。现在将含噪图像通过像素邻域大小为 5、sigma_colour 值分别为 50、100、150 和 200、sigma_space 值为 50 的双边滤波器，并对观察到的结果进行评论。

执行上述任务的 Python 代码如图 5.43 所示，相应的输出如图 5.44 所示。

### 推论

从图 5.44 可以得出以下推论：

- 输入图像是 256 × 256、8 位的时钟图像。
- 向输入图像添加高斯噪声以获得含噪图像，如图 5.44 所示。
- 不同范围滤波器选择下的滤波图像如图 5.44 所示。从该图中可以观察到，随着范围滤波器标准差值的增加，噪声的影响被最小化，同时边缘也得以保留。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean, std=0, 100
gauss_noise=(cv2.randn(gauss_noise,mean,std)).astype(np.uint8)
noisy_img=cv2.add(img,gauss_noise)
sigma_range=[50,100,150,200]
plt.figure(figsize=(8,6))
plt.figure(1),plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),plt.title('Clean image')
plt.axis('off'),plt.subplot(2,3,2),plt.imshow(noisy_img,cmap='gray'),
plt.title('Noisy image'),plt.axis('off')
for i in range(len(sigma_range)):
    img_filtered=cv2.bilateralFilter(noisy_img,5,sigma_range[i],50)
    plt.figure(1),plt.subplot(2,3,i+3),plt.imshow(img_filtered,cmap='gray')
    plt.title('Filtered image with $\sigma_r={}$'.format(sigma_range[i])),  plt.axis('off')
plt.tight_layout()
```

图 5.43 对不同 sigma_colour 选择进行双边滤波的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_350_0.png)

图 5.44 无噪、含噪和滤波图像的显示

import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
gauss_noise=np.zeros((m,n),dtype=np.uint8)
mean,std=0,100
gauss_noise=(cv2.randn(gauss_noise,mean,std)).astype(np.uint8)
noisy_img=cv2.add(img,gauss_noise)
h=[10,20,40,80]
plt.figure(figsize=(8, 6)),plt.figure(1),plt.subplot(2,3,1),plt.imshow(img,cmap='gray')
plt.title('无噪声图像'),plt.axis('off'),plt.subplot(2,3,2),
plt.imshow(noisy_img,cmap='gray'),plt.title('含噪图像'),plt.axis('off')
for i in range(len(h)):
    filtered_img=cv2.fastNlMeansDenoising(noisy_img,None,h[i],7,21)
    plt.figure(1),plt.subplot(2,3,i+3),plt.imshow(filtered_img,cmap='gray')
    plt.title('使用 h={} 的滤波图像'.format(h[i])),plt.axis('off')
plt.tight_layout()

**图 5.45** 使用非局部均值滤波器对含噪图像进行滤波

![](img/f88e6a966edb922bd0b2ae87662c6c4b_352_0.png)

**图 5.46** 不同滤波强度值下非局部均值滤波器的输出

## 推断

- 将含噪图像作为输入，使用不同的滤波强度值输入非局部均值滤波器。
- 随着滤波强度的增加，噪声的影响被最小化，但代价是边缘细节变得模糊。
- 选择最佳的滤波强度参数值，可以在保留边缘信息的同时抑制噪声的影响。

#### 5.7 各向异性扩散滤波器

噪声滤波是一种平滑过程，往往会模糊重要的图像结构，如边缘和线条。Perona 和 Malik 提出了一种各向异性扩散方程，旨在保留图像中的边缘。各向异性扩散是一种基于非线性偏微分方程的扩散过程。如果关键参数估计正确，各向异性扩散滤波可以在保留图像内区域边界和小结构的同时成功平滑噪声。各向异性方程如下所示：

$$\frac{\partial I(x,y,t)}{\partial t} = div[g(\nabla I(x,y,t))\nabla I(x,y,t)]$$ (5.14)

其中，“t”是时间参数，$I(x,y,0)$ 是原始图像，$\nabla I(x,y,t)$ 是时间“t”时的图像梯度，$g(.)$ 是传导函数。该函数的选择方式使得 $\lim_{x \to 0} g(x) = 1$，这意味着在均匀区域内扩散达到最大，且 $\lim_{x \to \infty} g(x) = 0$，这意味着在边缘处扩散停止。Perona 和 Malik 提出的扩散函数如下所示：

$$g(x) = \frac{1}{1 + \left(\frac{x}{K}\right)^2}$$ (5.15)

其中，“K”是梯度幅值阈值参数，用于控制扩散速率。Perona 和 Malik 提出的各向异性扩散方程的离散版本如下所示：

$$I_{t+1}(S) = I_t(S) + \frac{\lambda}{|\eta_S|} \sum_{p \in \eta_S} g_K(\|\nabla I_{s,p}\|) \nabla I_{s,p}$$

其中，“$I$”表示数字图像，“$t$”表示迭代步数，“$S$”表示像素位置，“$g$”是传导函数，“$K$”是梯度阈值参数，扩散速率由“$\lambda$”决定，其值介于 0 和 1 之间，$\eta_S$ 表示像素的空间邻域，其中 $\eta_S = [N, S, E, W]$，$N$、$S$、$E$ 和 $W$ 分别是像素“$S$”的北、南、东、西邻居。离散形式的梯度算子表示为：

$$\nabla I_{s,p} = I_{t(p)} - I_{t(s)}, p \in \eta_S = [N, S, E, W]$$

从上述表达式可以解释，梯度算子是一个标量，它是每个方向上相邻像素之间的差值。

## **实验 5.23：各向异性扩散滤波器**

生成一个 256 × 256 的测试图像，一半为白色，一半为黑色。从白色到黑色的过渡表示图像中存在边缘。然后，使用均值为零、标准差为 50 的高斯噪声对测试图像进行污染。将含噪图像通过 (1) 掩模大小为 21 × 21 的平均滤波器，以及 (2) 使用以下参数选择的各向异性扩散滤波器：迭代次数 = 100，传导系数表示为 Kappa，其值固定为 10，gamma 值选择为 0.9。使用平均滤波器和各向异性扩散滤波器执行去噪操作的 Python 代码如图 5.47 所示，相应结果如图 5.48 所示。

## **推断**

从图 5.48 可以得出以下观察结果：

- 测试图像是一个 256 × 256 的灰度图像。
- 测试图像被高斯噪声污染。
- 含噪图像通过平均滤波器和各向异性扩散滤波器。
- 即使平均滤波器最小化了噪声的影响，图像中的边缘也被模糊了。
- 各向异性扩散滤波器试图最小化噪声的影响。它还保留了图像中的边缘信息。
- 各向异性扩散滤波器在保留边缘信息方面比平均滤波器表现更好。

```python
import numpy as np
import cv2
import matplotlib.pyplot as plt
#步骤 1：生成输入图像
img=np.zeros([256,256])
m,n=img.shape
img[:,0:127]=255
mean, sigma=0, 50
img_noise=img+np.random.normal(mean,sigma,size=img.shape)
#平均滤波器
N=21
mask=np.ones([N,N])/(N*N)
img_filt=cv2.filter2D(img_noise,-1,mask)
#各向异性扩散滤波器
niter, kappa, gamma =100, 10, 0.9
step=(1.,1.)
imgout = img_noise.copy()
deltaS = np.zeros_like(imgout)
deltaE = deltaS.copy()
NS = deltaS.copy()
EW = deltaS.copy()
gS = np.ones_like(imgout)
gE = gS.copy()
for ii in range(niter):
    deltaS[:-1,: ] = np.diff(imgout,axis=0)
    deltaE[: ,:-1] = np.diff(imgout,axis=1)
    gS = 1./(1.+(deltaS/kappa)**2.)/step[0]
    gE = 1./(1.+(deltaE/kappa)**2.)/step[1]
    E = gE*deltaE
    S = gS*deltaS
    NS[:] = S
    EW[:] = E
    NS[1:,:] -= S[:-1,:]
    EW[:,1:] -= E[:,:-1]
    imgout += gamma*(NS+EW)
plt.figure(figsize=(8,6))
plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('输入图像')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),plt.imshow(img_noise,cmap='gray'),
plt.title('含噪图像'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(img_filt,cmap='gray'),plt.title('平均滤波器输出')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4), plt.imshow(imgout,cmap='gray'),
plt.title('AD 滤波器输出'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 5.47 平均滤波器与各向异性滤波器的比较

![](img/f88e6a966edb922bd0b2ae87662c6c4b_356_0.png)

图 5.48 平均滤波器与各向异性扩散滤波器的比较

![](img/f88e6a966edb922bd0b2ae87662c6c4b_356_1.png)

图 5.49 基于变换域的图像去噪框图

#### 5.8 基于变换域的图像去噪

基于变换的图像去噪的基本思想是，图像信息和噪声的特性在变换域中是不同的。在变换域滤波方法中，含噪图像被转换到另一个域，然后对变换后的图像应用去噪过程，最后将系数通过逆变换以获得去噪后的图像。基于变换域的图像去噪的框图表示如图 5.49 所示。

##### 5.8.1 基于傅里叶变换的图像去噪

傅里叶变换是识别周期性噪声存在的一个非常好的工具。识别出周期性噪声的位置后，可以使用陷波滤波器来最小化周期性部分的影响。

**实验 5.24：最小化周期性噪声**
在本实验中，生成一个测试图像。测试图像是黑色背景上的白色方块。然后生成正弦光栅图案。该图案被视为噪声。通过将测试图像与正弦光栅图案相加获得含噪图像。然后，观察含噪图像的频谱，以找到与正弦光栅图案对应的峰值。应用逆傅里叶变换，在消除与光栅图案对应的峰值（陷波滤波）后，获得滤波后的图像。

## 周期性噪声最小化

```python
import matplotlib.pyplot as plt
import numpy as np

# Step 1: Image generation
img = np.zeros([256, 256])
img[98:158, 98:158] = 1

# Step 2: Grating pattern generation
x = np.arange(-.5, .5, 1/256)
y = np.arange(-.5, .5, 1/256)
X, Y = np.meshgrid(x, y)
fx, fy = 10, 10
grating = np.sin(2 * np.pi * (fx * X + fy * Y))

# Step 3: Grating pattern + image
img_grating = img + grating

# Step 4: Spectrum of noisy image
img_Spec = np.fft.fftshift(np.fft.fft2(img))  # Spectrum of Original image
grating1 = np.fft.fft2(img_grating)
grating2 = np.fft.fftshift(grating1)

# Step 5: Manipulation of spectrum
grating2[118, 118] = 0
grating2[138, 138] = 0

# Step 6: Inverse Fourier Transform
rimg1 = np.fft.ifftshift(grating2)
rimg = np.fft.ifft2(rimg1)

plt.figure(figsize=(10, 6))
plt.subplot(2, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(img_grating, cmap='gray')
plt.title('Noisy image')
plt.axis('off')

plt.subplot(2, 3, 3)
plt.imshow(np.real(rimg), cmap='gray')
plt.title('Filtered image')
plt.axis('off')

plt.subplot(2, 3, 4)
plt.imshow(np.abs(img_Spec), cmap='gray')
plt.title('Spectrum: Input image')
plt.axis('off')

plt.subplot(2, 3, 5)
plt.imshow(np.abs(np.fft.fftshift(np.fft.fft2(img_grating))), cmap='gray')
plt.title('Spectrum: Noisy image')
plt.axis('off')

plt.subplot(2, 3, 6)
plt.imshow(np.abs(np.fft.fftshift(np.fft.fft2(rimg))), cmap='gray')
plt.title('Spectrum: Filtered image')
plt.axis('off')

plt.tight_layout()
```

**图 5.50** 用于说明周期性噪声最小化的 Python 代码

陷波滤波器在最小化输入图像中周期性噪声的影响方面非常有效。陷波滤波器能够移除输入信号中的特定频率分量。执行此任务的 Python 代码如图 5.50 所示，相应的输出如图 5.51 所示。

## 推论

从图 5.51 可以得出以下推论：

- 输入图像是黑色背景上的白色方块。
- 方块信号的傅里叶变换会产生一个“sinc”函数。可以观察到输入图像的频谱是二维“sinc”函数。
- 噪声图像是带有正弦光栅图案的方块图像。噪声图像的傅里叶变换在 (118,118) 和 (138,138) 处显示出显著的峰值，这对应于光栅图案。
- 将频谱在 (118,118) 和 (138,138) 处的值置零，并进行逆傅里叶变换后，即可得到滤波后的图像。滤波后的图像与输入图像相似，其频谱也与输入图像的频谱相似。
- 在本实验中，频谱中位于 (118,118) 和 (138,138) 处的周期性噪声分量被置零，以最小化光栅图案的影响。因此，本实验说明了对输入图像进行二维陷波滤波。
- 挑战在于定位频谱中对应于周期性图案（正弦光栅图案）的峰值位置。

**任务：** 编写一个 Python 代码，计算输入图像与滤波后图像之间的均方值。

##### 5.8.2 基于小波变换的图像去噪

小波变换由于其局部化特性，是图像去噪和压缩领域广泛使用的有效工具。小波用于将图像分解为称为子带的不同频率区域。分解后，使用阈值操作来最小化噪声的影响。修改小波系数以最小化噪声影响的不同方法被称为“收缩”技术。通常称为“VisuShrink”的通用阈值由下式给出

$$\lambda = \sigma \sqrt{2 \log(N)}$$

其中“$\sigma$”表示噪声的标准差，“$N$”表示样本大小。

阈值处理后，进行逆小波变换以获得去噪图像。基于小波的图像去噪的框图表示如图 5.52 所示。

**图 5.52** 基于小波的图像去噪技术

**表 5.2** 程序中使用的内置函数

| 序号 | 内置函数 | 库 | 用途 |
|---|---|---|---|
| 1 | random.normal() | Numpy | 向输入图像添加白噪声 |
| 2 | wavedec2() | Pywt | 对图像执行多级小波分解 |
| 3 | threshold() | Pywt | 对小波系数执行阈值处理 |
| 4 | waverec2() | Pywt | 对图像执行多级小波重构 |

###### 实验 5.25：不使用“Scikit”库的小波域图像去噪

在本实验中，读取输入图像，然后向输入图像添加均值为零、标准差为 50 的加性高斯白噪声。接着，使用“Haar”小波对噪声图像进行子带分解。分解级别固定为 3。然后，对小波系数执行通用阈值处理，以最小化噪声的影响。之后，执行逆小波分解以获得去噪图像。程序中使用的内置函数总结在表 5.2 中。

执行基于小波的图像去噪的 Python 代码如图 5.53 所示，相应的输出如图 5.54 所示。

## 推论

- 噪声的影响在去噪图像中被最小化，但边缘信息和背景信息未被保留。
- 峰值信噪比（PSNR）值为 20.6753 分贝。为了提高 PSNR 值，必须采用不同的小波函数选择和不同类型的收缩技术。

## 任务

1. 通过更换小波执行相同的实验。选择除“Haar”小波以外的小波，并观察输出结果。
2. 改变小波分解的级别，并观察结果。
3. 使用“贝叶斯收缩”和其他收缩技术代替“通用阈值”，并观察结果。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
import pywt

# Step 1: Reading the input image
img = cv2.imread('Clock.tiff', 0)

# Step 2: Adding noise to the image
mean, sigma = 0, 50
img_noise = img + np.random.normal(mean, sigma, size=img.shape)

# Step 3: To perform wavelet decomposition of noisy image
wave_name = 'haar'  # Define the type of wavelet base
l = 3  # Level of decomposition
coeffs = pywt.wavedec2(img_noise, wavelet=wave_name, level=l)

# Step 4: Fix the universal threshold
threshold = sigma * np.sqrt(2 * np.log2(img_noise.size))

# Step 5: Perform thresholding of wavelet coefficients
list_coeffs = []
for i in range(1, len(coeffs)):
    list_coeffs_ = list(coeffs[i])
    list_coeffs.append(list_coeffs_)

for r1 in range(len(list_coeffs)):
    for r2 in range(len(list_coeffs[r1])):
        # (soft threshold)
        list_coeffs[r1][r2] = pywt.threshold(list_coeffs[r1][r2], threshold * np.max(list_coeffs[r1][r2]))

rec_coeffs = []
rec_coeffs.append(coeffs[0])
for j in range(len(list_coeffs)):
    rec_coeffs_ = tuple(list_coeffs[j])
    rec_coeffs.append(rec_coeffs_)

# Step 6: Perform inverse wavelet transform
denoised_img = pywt.waverec2(rec_coeffs, wavelet=wave_name)

# Step 7: To obtain the PSNR
def PSNR(original, reconstructed):
    mse = np.mean((original - reconstructed) ** 2)
    max_pixel = 255.0
    psnr1 = 20 * np.log10(max_pixel / np.sqrt(mse))
    psnr = round(psnr1, 4)
    return psnr

psnr1 = PSNR(img, denoised_img)
psnr2 = PSNR(img, img_noise)

# Step 8: Displaying the result
plt.figure(figsize=(8, 8))
plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(img_noise, cmap='gray')
plt.title(r'Noisy PSNR = {} dB'.format(psnr2))
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(denoised_img, cmap='gray')
plt.title(r'Denoised PSNR = {} dB'.format(psnr1))
plt.axis('off')

plt.tight_layout()
```

**图 5.53** 执行基于小波的图像去噪的 Python 代码

###### 实验 5.26：使用“Scikit”库内置函数的小波域图像去噪

“scikit”库中可用的内置函数“denoise_wavelet”可用于对被均值为零、标准差 = 50 的加性高斯噪声污染的输入图像进行去噪。噪声图像使用不同的

#### 5.9 图像复原

数字图像复原是一个工程领域，研究用于从退化观测中恢复原始场景的方法。由于图像采集过程中的不完美，记录的图像是原始场景的退化版本。在此过程中，首先获得退化的数学模型，然后应用退化的逆过程来恢复原始图像。图像退化模型如图5.57所示。图中，$f[m, n]$表示无噪声图像，$h[m, n]$表示退化函数，$\eta[m, n]$表示加性噪声，$g[m, n]$表示退化图像。

如果假设退化函数是线性且移不变的，则退化图像的表达式为

$g[m,n] = f[m,n] * h[m,n] + \eta[m,n]$ (5.19)

在公式(5.19)中，“*”表示卷积运算。对两边进行傅里叶变换后，频域中退化图像的表达式为

$$G[k,l] = F[k,l]H[k,l] + N[k,l] \quad (5.20)$$

图像复原的目标是设计一个系统（$w[m, n]$），该系统对观测图像$g[m, n]$进行操作，以获得输入图像$f[m, n]$的估计值，该估计值表示为$f'[m, n]$。这在图5.58中进行了描述。

图中，$f'[m, n]$是复原图像，它应尽可能接近无噪声图像$f[m, n]$。

#### 5.10 图像复原方法的分类

图像复原方法可以根据问题中涉及图像的相关信息类型和数量以及失真程度进行分类。一种分类图像复原方法的方式是（1）确定性方法或（2）随机性方法。它也可以分为（1）非盲方法、（2）半盲方法和（3）盲方法。

确定性方法直接在空间域或频域中对图像值进行操作。随机性方法则基于感兴趣图像的统计特性进行操作。在非盲方法中，假设退化原因是已知的。在半盲方法中，退化过程是部分已知的。在盲方法中，退化过程是未知的。

#### 5.11 点扩散函数（PSF）

点扩散函数（PSF）标识了成像系统对作为输入的点源的响应，即输出。PSF的模式受到用于记录模糊图像的光学设备或其他物理或环境事件的影响。PSF的一些假设总结如下：

1.  在许多应用中，PSF是空间不变的，但并非所有情况都是如此。PSF在模糊图像中沿空间坐标均匀分布。空间变化的PSF在计算上难以构建，因为每个像素都有不同的PSF。
2.  模糊是一种局部现象。这意味着PSF的光强度被限制在其周围的一个小区域内，并且在距离其中心一定距离之外为零。
3.  PSF可以表示为一个矩阵，该矩阵包含关于模糊函数的所有信息，其大小通常小于图像的大小。
4.  PSF数组的像素值之和等于1。这表示为$\sum_{m=0}^{N-1}\sum_{n=0}^{N-1}h[m,n]=1$。
5.  PSF矩阵的系数只有正值，因为图像形成的本质不可能是负的。

模糊是由于不完美的图像形成过程导致的理想图像带宽降低的一种形式。它可能由失焦的光学系统引起，也可能由相机和场景之间的相对运动引起，或者可能是由于大气湍流造成的。本节讨论不同类型模糊的数学模型。

##### 5.11.1 无模糊

如果图像被完美记录，数字图像中将不会出现模糊。在这种情况下，点扩散函数（PSF）可以建模为一个delta函数，表示为

$h[m,n] = \begin{cases} 1, & \text{if } m=n=0 \\ 0, & \text{Otherwise} \end{cases}$

**实验5.27：生成二维Delta函数的Python代码**

生成二维delta函数的Python代码如图5.59a所示，相应的输出如图5.59b所示。

```python
#PSF of NO blur
import numpy as np
import matplotlib.pyplot as plt
H=np.zeros([256,256])
H[128,128]=1
plt.imshow(H,cmap='gray'),
plt.title('$\delta[m,n]$')
plt.axis('off')
```

图5.59 二维delta函数的生成：(a) Python代码，(b) 二维delta函数

### 推论

- 从图5.59b可以观察到，二维delta函数仅在$m = n = 128$处值为1，对于所有其他值均为0。

##### 5.11.2 离焦模糊

图像本质上是3D场景在2D平面上的投影。在投影过程中，场景的某些部分可能无法正确对焦。对于圆形孔径相机，点源的投影图像是一个小圆盘，称为弥散圆。离焦模糊的点扩散函数由下式给出

$$h[m,n] = \begin{cases} \frac{1}{\pi R^2}, & \text{if } \sqrt{m^2 + n^2} \leq R, \\ 0, & \text{otherwise.} \end{cases} \quad (5.22)$$

其中“$R$”表示圆或圆盘的半径。

###### 实验5.28：离焦模糊PSF的生成

本实验讨论离焦模糊PSF的生成。图5.60a给出了为两个不同半径值（$R = 20$和$R = 40$单位）生成离焦模糊点扩散函数的Python代码，相应的输出如图5.60b所示。

### 推论

- 图5.60b显示了离焦模糊的PSF，它是一个圆盘。圆盘的半径决定了模糊的程度。

```python
#Out-of-focus blur
import numpy as np
import matplotlib.pyplot as plt
img=np.zeros([256,256])
R=[20,40] #Radius
fig = plt.figure(figsize=(6,6))
for k in range(len(R)):
    for i in range(0,256):
        for j in range(0,256):
            D=((i-128)**2 + (j-128)**2)**0.5
            if(D<=R[k]):
                img[i,j]=1/(np.pi*R[k]**2)
    fig.add_subplot(1,2,k+1),
    plt.imshow(img,cmap='gray')
    plt.title(f'R = {R[k]}'),plt.axis('off')
plt.tight_layout()
```

图5.60 离焦模糊PSF的生成：(a) Python代码，(b) 仿真结果

##### 5.11.3 大气湍流模糊

大气湍流模糊是由地球大气层的湍流引起的。大气是一种不稳定的随机介质，其温度、压力、密度和水蒸气含量不断变化。当光在大气中传播时，会受到分子吸收、气溶胶散射和湍流扰动的影响。这导致大气层折射率发生变化，从而使待观察的图像产生畸变，影响了捕获图像的质量。大气湍流模糊的数学模型由高斯函数给出。均值为零、方差为 $\sigma^2$ 的高斯模糊点扩散函数表达式为

$$h[m,n] = \frac{1}{2\pi\sigma^2} e^{\frac{-(m^2+n^2)}{2\sigma^2}}$$

###### 实验 5.30：高斯模糊的点扩散函数

生成不同标准差值高斯模糊的 Python 代码如图 5.63 所示，相应的输出如图 5.64 所示。

```
#Point spread function of Gaussian blur
import numpy as np
import matplotlib.pyplot as plt
M=256
x=np.linspace(-M/2,M/2,M+1)
y=np.linspace(-M/2,M/2,M+1)
X,Y=np.meshgrid(x,y)
c,r = 4,1
# Generation of Gaussian functions
sigma1=[5,10,20,50]
fig = plt.figure(figsize=(6,6))
for k in range(len(sigma1)):
    H=1./(2.* np.pi *sigma1[k]*sigma1[k])*np.exp(-((X)**2. / (2. * sigma1[k]**2.) +
        (Y)**2. / (2. * sigma1[k]**2.)))
    fig.add_subplot(r, c,k+1),plt.imshow(H,cmap='gray'),plt.axis('off')
    plt.title(f'$\sigma$ = {sigma1[k]}')
plt.tight_layout()
```

图 5.63 生成高斯模糊点扩散函数的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_368_0.png)

图 5.64 不同标准差值下的高斯模糊点扩散函数

## 推断

- 从图 5.64 可以观察到，模糊程度随着标准差值的增大而增加。

###### 实验 5.31：可视化高斯模糊对图像的影响

本实验讨论高斯模糊对输入图像的影响。让我们考虑输入图像为“时钟”，标准差分别为 5、10 和 20。将此高斯模糊应用于输入图像。执行上述任务的 Python 代码如图 5.65 所示，其相应的仿真结果如图 5.66 所示。

```
# Gauss blur on input image
import cv2
import numpy as np
import matplotlib.pyplot as plt
def gauss_blur(M,sigma):
    x=np.linspace(-M/2,M/2,M+1)
    y=np.linspace(-M/2,M/2,M+1)
    X,Y=np.meshgrid(x,y)
    H=1./(2.* np.pi *sigma**2)*np.exp(-((X)**2./(2.* sigma**2.)+
        (Y)**2./(2.* sigma**2.)))
    return H
img=cv2.imread('Clock.tiff',0);
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray')
plt.xticks([]),plt.yticks([]),plt.title('Input image')
sigma=[1,5,10];
for i in range(0,len(sigma)):
    mask=gauss_blur(256,sigma[i]);
    img_b1=cv2.filter2D(img,-1,mask);
    plt.subplot(1,4,i+2),plt.imshow(img_b1,cmap='gray'),plt.xticks([]),
    plt.yticks([]),plt.title(r'Gauss blur Sigma = {}'.format(sigma[i]))
plt.tight_layout()
```

图 5.65 高斯模糊的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_369_0.png)

图 5.66 高斯模糊的视觉影响

## 推断

- 从图 5.66 可以推断，标准差在模糊中起着主要作用。如果值较高，则模糊程度更大。

##### 5.11.4 运动模糊

运动模糊的点扩散函数表达式为

$$h[m,n] = \begin{cases} \frac{1}{L}, & 0 \leq |m| \leq L \cos(\theta), \quad |n| = L \sin(\theta), \\ 0, & \text{otherwise}. \end{cases}$$

其中“L”表示模糊的长度，$\theta$ 表示模糊的角度。

###### 实验 5.32：运动模糊点扩散函数的生成

生成角度 $\theta = 45^\circ$、运动长度 = 180 单位的运动模糊点扩散函数的 Python 代码如图 5.67 所示，相应的输出如图 5.68 所示。

```
#PSF of motion blur
import numpy as np
import matplotlib.pyplot as plt
import math
H1=np.zeros([256,256])
H2=np.zeros([256,256])
m1,n1=H1.shape
x_center = (m1-1)/2
y_center = (n1-1)/2
motion_dis=180
motion_angle1=45
motion_angle2=-45
sin_val1 = math.sin(motion_angle1 * math.pi / 180)
cos_val1 = math.cos(motion_angle1 * math.pi / 180)
sin_val2 = math.sin(motion_angle2 * math.pi / 180)
cos_val2 = math.cos(motion_angle2 * math.pi / 180)
for i in range(motion_dis):
    x_offset1 = round(sin_val1 * i)
    y_offset1 = round(cos_val1 * i)
    x_offset2 = round(sin_val2 * i)
    y_offset2 = round(cos_val2 * i)
    H1[int(x_center - x_offset1),int(y_center + y_offset1)]= 1
    H2[int(x_center - x_offset2),int(y_center + y_offset2)]= 1
plt.subplot(1,2,1),plt.imshow(H1,cmap='gray'),plt.axis('off'),plt.title('45$^{o}$')
plt.subplot(1,2,2),plt.imshow(H2,cmap='gray'),plt.axis('off'),plt.title('-45$^{o}$')
```

图 5.67 生成运动模糊点扩散函数的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_370_0.png)

图 5.68 角度为 45° 和 -45° 的运动模糊点扩散函数

### 推断

- 从图 5.68 可以确认，运动模糊的点扩散函数是一条倾斜角度为 $45^\circ$ 和 $-45^\circ$ 的直线。

###### 实验 5.33：运动模糊对图像的影响

本实验探讨运动模糊对输入图像的影响。让我们考虑运动距离为 20，运动角度分别为 $45^\circ$、$-45^\circ$ 和 $90^\circ$。执行此任务的 Python 代码如图 5.69 所示，其仿真结果如图 5.70 所示。

```
# Motion blur on input image
import cv2
import numpy as np
import matplotlib.pyplot as plt
import math
def motion_blur(motion_dis,motion_angle):
    H=np.zeros([256,256])
    m,n=H.shape;
    x_center = (m-1)/2
    y_center = (n-1)/2
    sin_val = math.sin(motion_angle * math.pi / motion_dis)
    cos_val = math.cos(motion_angle * math.pi / motion_dis)
    for i in range(motion_dis):
        x_offset = round(sin_val * i)
        y_offset = round(cos_val * i)
        H[int(x_center - x_offset),int(y_center + y_offset)]= 1/motion_dis
    return H
img=cv2.imread('Clock.tiff',0);
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray')
plt.xticks([]),plt.yticks([]),plt.title('Input image')
angle=[0,-45,90];
for i in range(0,len(angle)):
    mask=motion_blur(20,angle[i]);
    img_b1=cv2.filter2D(img,-1,mask);
    plt.subplot(1,4,i+2),plt.imshow(img_b1,cmap='gray'),plt.xticks([]),
    plt.yticks([]),plt.title(r'Motion blur angle = {}$^o$'.format(angle[i]))
plt.tight_layout()
```

图 5.69 对输入图像进行运动模糊的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_371_0.png)

图 5.70 图 5.69 中 Python 代码的仿真结果

### 推断

从图 5.70 可以得出以下推断：

- 输出图像中存在基于运动距离和角度的运动模糊。
- 对于运动角度 $45^\circ$，输出清晰地显示运动发生在 $45^\circ$ 方向。
- 对于运动角度 $-45^\circ$，输出图像包含朝向 $-45^\circ$ 角的运动模糊。
- 类似地，对于运动角度 90°，输出图像清楚地表明运动沿 y 方向发生。

**任务：** 增加图 5.69 中给定 Python 代码的运动距离值，并评论观察到的结果。

#### 5.12 图像复原滤波器

图像复原滤波器试图找到退化的原因（点扩散函数），然后应用退化函数的逆来获得复原图像。本节讨论的三种图像复原滤波器是：(1) 逆滤波器，(2) 伪逆滤波器，和 (3) 维纳滤波器。

##### 5.12.1 逆滤波

图像复原的一般框架如图5.71所示。图中，$f[m, n]$表示输入图像，$h[m, n]$表示退化的数学模型，$\eta[m, n]$表示加性噪声，$g[m, n]$表示观测图像，$w[m, n]$表示复原滤波器，$f'[m, n]$表示复原后的图像。

假设退化的点扩散函数（PSF）是线性且空间不变的，则观测图像在空域中的表达式为

$$g[m,n] = f[m,n] * h[m,n] + \eta[m,n] \quad (5.25)$$

对等式两边进行傅里叶变换，我们得到

$$G[k,l] = F[k,l] \times H[k,l] + N[k,l] \quad (5.26)$$

如果退化模型已知，则逆滤波器的表达式为

$$w[m,n] = \frac{1}{h[m,n]} \quad (5.27)$$

在频域中，上述表达式为

$$W[k,l] = \frac{1}{H[k,l]} \quad (5.28)$$

由图5.71可知，复原图像的表达式为

$$f'[m,n] = g[m,n] * w[m,n] \quad (5.29)$$

对等式两边进行傅里叶变换，我们得到

$$F'[k,l] = G[k,l] \times W[k,l] \quad (5.30)$$

将式(5.26)代入式(5.30)，我们得到

$$F'[k,l] = (F[k,l]H[k,l] + N[k,l])W[k,l] \quad (5.31)$$

将式(5.28)代入式(5.31)，我们得到

$$F'[k,l] = \frac{F[k,l]H[k,l] + N[k,l]}{H[k,l]} \quad (5.32)$$

上述方程可简化为

$$F'[k,l] = F[k,l] + \frac{N[k,l]}{H[k,l]} \quad (5.33)$$

在无噪声的情况下，式(5.33)中的第二项消失，复原后的图像与无噪声图像完全相同。

## 逆滤波的缺点

- 1. 噪声分量是一个随机函数，其傅里叶变换（$N[k, l]$）是未知的。
- 2. 如果退化滤波器$H[k, l]$在某些选定的频率（$k, l$）处为零，则逆滤波器可能不存在。在线性运动模糊和离焦模糊的情况下，这是可能的。
- 3. 逆滤波器在无噪声时表现良好。在有噪声的情况下，噪声值可能会影响$H[k, l]$中幅度较小的分量。这通常对应于高频部分，会导致图像精细细节的模糊。

###### 实验5.34：逆滤波

对输入图像应用高斯模糊以获得退化图像。对该退化图像应用逆滤波器，并对观察到的输出进行评论。描述该问题陈述的框图如图5.72所示。

执行上述任务的Python代码如图5.73所示，相应的输出如图5.74所示。

## 推断

- 从图5.73可以观察到，计算了输入图像的傅里叶变换，并将其与高斯模糊的PSF相乘。然后，对乘积输出进行逆傅里叶变换以获得模糊图像。
- 对于复原过程，将乘积输出除以高斯函数的PSF，然后进行逆傅里叶变换以获得复原图像。

```python
#逆滤波 - 图像复原
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('cameraman.tif',0);#步骤1：读取输入图像
IMG=np.fft.fft2(img);#步骤2：获取输入图像的频谱
IMG=np.fft.fftshift(IMG)
M,D0=255,10
x=np.linspace(-M/2,M/2,M+1)
y=np.linspace(-M/2,M/2,M+1)
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
H=np.exp(-D**2/(2*D0**2));#步骤3：高斯模糊
G=np.multiply(IMG,H)#步骤4：获取退化图像
g=np.fft.ifft2(np.fft.ifftshift(G))#空域中的模糊图像
F_hat = G / H;#步骤5：应用逆滤波器
a = np.nan_to_num(F_hat)
f_hat = np.fft.ifft2( np.fft.ifftshift(a) )
#步骤5：显示结果
plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),plt.title('输入图像'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,2),plt.imshow(H,cmap='gray'),plt.title('PSF'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,3),plt.imshow(np.abs(g),cmap='gray'),plt.title('模糊图像'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(np.abs(f_hat),cmap='gray'),
plt.title('复原图像'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```
图5.73 执行逆滤波的Python代码

图5.74 逆滤波操作的结果

- 从图5.74可以推断，高斯函数的PSF使输入图像模糊，而逆滤波从模糊图像中恢复出复原图像。模糊效果完全基于PSF的半径值。
- 本实验得出结论：如果已知确切的PSF且模糊图像无噪声，逆滤波器可以从模糊图像中恢复原始图像。

图5.75 描述问题陈述的框图

###### 实验5.35：逆滤波中参数选择不当的影响

本实验展示了在复原滤波器中选择错误参数的影响。输入图像被高斯模糊破坏。在高斯模糊的情况下，其方差决定了模糊的严重程度。输入图像被方差为10的高斯模糊退化。尝试通过选择逆滤波器来恢复图像。在执行复原时，假设高斯模糊的方差为5而不是10。描述该研究的框图如图5.75所示。执行此任务的Python代码如图5.76所示，相应的输出如图5.77所示。

## 推断

- 从图5.77可以观察到，复原后的图像与输入图像不同。
- 如果逆滤波器的参数与退化滤波器的参数相比选择错误，则无法恢复原始图像。

###### 实验5.36：离焦模糊的逆滤波

在本实验中，输入图像的频谱与离焦模糊相乘。然后，应用逆滤波器以获得复原图像。描述该问题陈述的框图如图5.78所示。执行此任务的Python代码如图5.79所示，相应的输出如图5.80所示。

## 推断

- 从图5.80可以观察到，逆滤波器在恢复被离焦模糊退化的图像方面效果不佳。

###### 实验5.37：在退化和噪声存在下研究逆滤波器

在本实验中，图像被高斯模糊。然后受到加性高斯噪声的影响。对模糊且带噪声的图像版本应用逆滤波器。描述该问题陈述的框图如图5.81所示。
实现上述任务的Python代码如图5.82所示，相应的输出如图5.83所示。

## 推断

- 从图5.83可以观察到，逆滤波器在恢复既被退化又受加性噪声影响的图像方面效果不佳。

```python
#案例研究1：逆滤波
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('cameraman.tif',0)#步骤1：读取输入图像
IMG=np.fft.fft2(img);#步骤2：获取输入图像的频谱
IMG=np.fft.fftshift(IMG)
#步骤3：方差为10的高斯模糊的PSF
M,D0,D1=255,10,5
x=np.linspace(-M/2,M/2,M+1)
y=np.linspace(-M/2,M/2,M+1)
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
H=np.exp(-D**2/(2*D0**2))
#步骤4：用于复原的PSF，方差为5
H1=np.exp(-D**2/(2*D1**2))
G=np.multiply(IMG,H);#步骤4：获取退化图像
F_hat = G / H1;#步骤5：应用逆滤波器
a = np.nan_to_num(F_hat)
f_hat = np.fft.ifft2( np.fft.ifftshift(a) )
#步骤5：显示结果
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),
plt.title('输入图像'),plt.axis('off'),plt.subplot(1,4,2),plt.imshow(H,cmap='gray'),
plt.title('退化PSF'),plt.axis('off'),plt.subplot(1,4,3),
plt.imshow(H1,cmap='gray'),plt.title('复原PSF')
plt.axis('off'),plt.subplot(1,4,4),plt.imshow(np.abs(f_hat),cmap='gray'),
plt.title('复原图像'),plt.axis('off')
plt.tight_layout()
```
图5.76 逆滤波的Python代码

图5.77 图5.76所示Python代码的结果

图5.78 描述将逆滤波器应用于离焦模糊的框图

##### 5.12.2 伪逆滤波器

克服逆滤波器缺点的两种实用方法是：(1) 使用低通滤波器消除高频中常出现的极低值；(2) 约束除法法。这两种方法被称为伪逆滤波。伪逆滤波器是逆滤波器的稳定版本。为了减轻退化函数中零点的影响，复原滤波器的表达式为

$$W[k,l] = \begin{cases} \frac{1}{H[k,l]}, & |H[k,l]| \geq \varepsilon, \\ 0, & |H[k,l]| < \varepsilon. \end{cases}$$ (5.34)

###### 实验 5.38：研究退化和噪声存在下的伪逆滤波器

在本实验中，图像通过高斯模糊进行模糊处理，然后受到加性高斯噪声的影响。对模糊且带噪声的图像版本应用伪逆滤波器。描述问题陈述的框图如图 5.84 所示。

实现上述任务的 Python 代码如图 5.85 所示，相应的输出如图 5.86 所示。

### 推断

- 从图 5.86 可以观察到，伪逆滤波器能够有效地复原既退化又受加性噪声影响的图像。

##### 5.12.3 维纳滤波器

维纳滤波器是在最小均方误差意义下的最优滤波器。图像复原的框架如图 5.87 所示。

在图 5.87 中，$f[m, n]$ 表示无退化和噪声的输入图像，$h[m, n]$ 表示退化的数学模型，$\eta[m, n]$ 表示加性噪声，$g[m, n]$ 表示观测图像，$w[m, n]$ 表示复原滤波器，$f'[m, n]$ 表示复原后的图像。

从图 5.87 可知，如果假设 $h[m, n]$ 是线性且空间不变的，则观测图像的表达式为

$$g[m,n] = f[m,n] * h[m,n] + \eta[m,n]$$ (5.35)

复原图像关于观测图像和复原滤波器的表达式为

$$f'[m,n] = g[m,n] * w[m,n]$$ (5.36)

对公式 (5.35) 进行傅里叶变换，我们得到

$$G[k,l] = F[k,l] \times H[k,l] + N[k,l]$$ (5.37)

公式 (5.37) 是基于空间域中的卷积等效于频域中的乘积这一事实得到的。

维纳滤波器的表达式可以写为

$$W[k,l] = \frac{H^*[k,l]}{H[k,l]H^*[k,l] + \frac{S_N[k,l]}{S_f[k,l]}}$$ (5.38)

其中 $H[k,l]$ 表示模糊滤波器的傅里叶变换，$S_N[k, l]$ 表示噪声分量的功率谱密度，$S_f[k,l]$ 表示原始输入图像的功率谱密度。

令 $K = \frac{S_N[k,l]}{S_f[k,l]}$，则公式 (5.38) 可以写为

$$W[k,l] = \frac{H^*[k,l]}{H[k,l]H^*[k,l] + K}$$ (5.39)

如果 $K = 0$，上述公式可以写为

$$W[k,l] = \frac{1}{H[k,l]}$$ (5.40)

从公式 (5.40) 可以得出，在没有噪声的情况下，维纳滤波器的行为类似于逆滤波器。

### 维纳滤波器的缺点

要构建维纳滤波器，必须知道未退化图像的功率谱密度和噪声的功率谱密度，而这通常是未知的。

###### 实验 5.39：将维纳滤波器应用于受高斯噪声污染且因离焦模糊而退化的图像

在本实验中，执行以下步骤：

- 步骤 1：读取无噪声和退化的输入图像。
- 步骤 2：生成半径 $R = 7$ 的离焦模糊。
- 步骤 3：对无噪声图像和离焦模糊函数进行傅里叶变换。

步骤 4：为创建模糊图像，将步骤 3 的结果相乘，并计算逆傅里叶变换。
步骤 5：为创建含噪图像，步骤 4 的结果被均值为零、方差 = 10 的加性高斯白噪声所污染。
步骤 6：对含噪图像进行傅里叶变换。
步骤 7：使用 K = 0.03 获得维纳滤波器，其中“K”代表噪声与信号的比值。
步骤 8：将步骤 6 和 7 的结果相乘，并使用逆傅里叶变换获得复原图像。
执行上述任务的 Python 代码如图 5.88 所示，相应的输出如图 5.89 所示。

```python
#Wiener filter for out-of-focus blur
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('cameraman.tif',0);#Step 1: Read the input image
#Step2: Adding Gaussian noise to the image
row,col= img.shape
mean, var, R = 0, 10, 7
IMG= np.fft.fftshift(np.fft.fft2(img));#Step 3: Taking the FT of the input image
#Step 4: Creating out-of-focus blur kernel
blur=np.zeros([row,col])
for i in range(row):
    for j in range(col):
        D=((i-np.floor(row/2))**2 + (j-np.floor(col/2))**2)**0.5
        if (D<=R):
            blur[i, j] = 1 / (np.pi * (R ** 2))
BLUR=np.fft.fftshift(np.fft.fft2(blur));#Step 5: Taking the FT of the blur kernel
BLURRED_IMG=np.multiply(IMG,BLUR);#Step 6: Creating blurred image in Frequency domain
K=0.02
filter1=np.conj(BLUR)/(BLUR**2 + K);#Step7: Wiener filter step
sigma = var**0.5
gauss = np.random.normal(mean,sigma,(row,col))
gauss = gauss.reshape(row,col)
#Step 8:Obtaining the blurred image in the spatial domain
blurred_img=np.fft.ifft2(BLURRED_IMG)
blurred_img = np.abs(np.fft.ifftshift(blurred_img))
noisy_img=blurred_img+gauss
Noisy_img=np.fft.fftshift(np.fft.fft2(noisy_img));#Step 5: Taking the FT of the blur kernel
out_fre = np.nan_to_num((Noisy_img*filter1))
out = np.fft.ifft2(out_fre)
out = np.fft.ifftshift(out)
#Step 9: Plotting the results
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'), plt.axis('off'),
plt.title('Noise free image'), plt.subplot(1,4,2),plt.imshow(blurred_img,cmap='gray'),
plt.title('Blurred image'), plt.axis('off'),plt.subplot(1,4,3),plt.imshow(noisy_img,cmap='gray'),
plt.title('Blur+Noise'),plt.axis('off'),plt.subplot(1,4,4),plt.imshow(np.abs(out),cmap='gray'),
plt.title('Restored image'),plt.axis('off'),plt.tight_layout()
```

图 5.88 用于处理因离焦模糊而退化并被高斯噪声污染的图像的维纳滤波器

![](img/f88e6a966edb922bd0b2ae87662c6c4b_383_0.png)

图 5.89 图 5.88 所示 Python 代码的输出结果

## 推断

-   从图 5.88 可以观察到，图像使用半径 $R = 7$ 的离焦模糊点扩散函数进行了模糊处理。
-   需要注意的是，增加半径会增加模糊的程度。在本例中，选择为 7。
-   图像被方差为 10 的高斯噪声所污染。用于复原的“K”值选择为 0.02。
-   从图 5.89 可以观察到，在复原图像中，模糊的影响已显著降低。

###### 实验 5.40：改变离焦模糊点扩散函数的半径并观察其影响

在之前的实验中，离焦模糊点扩散函数的半径保持为 7。现在将其增加到 30 并分析其影响。执行此任务的 Python 代码如图 5.90 所示，相应的输出如图 5.91 所示。

## 推断

-   增加离焦模糊点扩散函数的半径会导致模糊程度增加。维纳滤波器试图复原图像，因此必须正确选择“K”值。

###### 实验 5.41：用于高斯模糊的维纳滤波器

在本实验中，引入高斯模糊代替离焦模糊，并分析维纳滤波器在高斯模糊存在下的性能。执行对因高斯模糊而退化并被高斯噪声污染的图像进行维纳滤波的 Python 代码如图 5.92 所示，相应的输出如图 5.93 所示。

## 推断

-   从图 5.93 可以观察到，应用维纳滤波器后，模糊的影响得到了降低。

###### 实验 5.42：维纳滤波器对不同“K”值的性能

在本实验中，分析了维纳滤波器对不同“K”值（即 $K = 0.0001, 0.00001, 0.000001$ 和 $0.0000001$）的性能。执行此任务的 Python 代码如图 5.94 所示，相应的输出如图 5.95 所示。

```python
#Wiener filter for out-of-focus blur
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('cameraman.tif',0);#Step 1: Read the input image
#Step2: Adding Gaussian noise to the image
row,col= img.shape
mean, var, R = 0, 2, 30
IMG= np.fft.fftshift(np.fft.fft2(img));#Step 3: Taking the FT of the input image
#Step 4: Creating out-of-focus blur kernel
blur=np.zeros((row,col))
for i in range(row):
    for j in range(col):
        D=((i-np.floor(row/2))**2 + (j-np.floor(col/2))**2)**0.5
        if (D<=R):
            blur[i, j] = 1 / (np.pi * (R ** 2))
BLUR=np.fft.fftshift(np.fft.fft2(blur));#Step 5: Taking the FT of the blur kernel
BLURRED_IMG=np.multiply(IMG,BLUR);#Step 6: Creating blurred image in Frequency domain
K=0.0009
filter1=np.conj(BLUR)/(BLUR**2 + K);#Step7: Wiener filter step
sigma = var**0.5
gauss = np.random.normal(mean,sigma,(row,col))
gauss = gauss.reshape(row,col)
#Step 8:Obtaining the blurred image in the spatial domain
blurred_img=np.fft.ifft2(BLURRED_IMG)
blurred_img = np.abs(np.fft.ifftshift(blurred_img))
noisy_img=blurred_img+gauss
Noisy_img=np.fft.fftshift(np.fft.fft2(noisy_img));#Step 5: Taking the FT of the blur kernel
out_fre = np.nan_to_num((Noisy_img*filter1))
out = np.fft.ifft2(out_fre)
out = np.fft.ifftshift(out)
#Step 9: Plotting the results
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'),
plt.title('Noise free image'),plt.axis('off'),plt.subplot(1,4,2),
plt.imshow(blurred_img,cmap='gray'),plt.title('Blurred image'), plt.axis('off')
plt.subplot(1,4,3),plt.imshow(noisy_img,cmap='gray'),plt.title('Blur+Noise')
plt.axis('off'),plt.subplot(1,4,4),plt.imshow(np.abs(out),cmap='gray'),
plt.title('Restored image'),plt.axis('off')
plt.tight_layout()
```

图 5.90 用于模糊半径 $R = 30$ 的离焦模糊的维纳滤波器

![](img/f88e6a966edb922bd0b2ae87662c6c4b_384_0.png)

图 5.91 图 5.90 所示 Python 代码的输出结果

```python
#Wiener filter for Gaussian blur
import numpy as np
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('cameraman.tif',0);#Step 1: Read the input image
row,col= img.shape
mean, var, M, D0 =0,100,255,10
sigma = var**0.5
gauss = np.random.normal(mean,sigma,(row,col))
gauss = gauss.reshape(row,col)
img1=img+gauss;#Step2: Adding Gaussian noise to the image
#Step 3: Taking the FT of the input image
IMG= np.fft.fftshift(np.fft.fft2(img1))
#Step 4: Creating Gaussian blur kernel
x=np.linspace(-M/2,M/2,M+1)
y=np.linspace(-M/2,M/2,M+1)
X,Y=np.meshgrid(x,y)
D=np.sqrt(X**2+Y**2)
blur=np.exp(-D**2/(2*D0**2))
#Step 5: Taking the FT of the blur kernel
BLUR=np.fft.fftshift(np.fft.fft2(blur))
BLURRED_IMG=np.multiply(IMG,BLUR);#Step 6: Creating blurred image in Frequency domain
K=0.01
filter1=np.conj(BLUR)/(BLUR**2 + K);#Step7: Wiener filter step
sigma = var**0.5
gauss = np.random.normal(mean,sigma,(row,col))
gauss = gauss.reshape(row,col)
#Step 8: Obtaining the blurred image in the spatial domain
blurred_img=np.fft.ifft2(BLURRED_IMG)
blurred_img = np.abs(np.fft.ifftshift(blurred_img))
noisy_img=blurred_img+gauss
Noisy_img=np.fft.fftshift(np.fft.fft2(noisy_img));#Step 5: Taking the FT of the blur kernel
out_fre = np.nan_to_num((Noisy_img*filter1))
out = np.fft.ifft2(out_fre)
out = np.fft.ifftshift(out)
#Step 9: Plotting the results
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray'), plt.axis('off'),
plt.title('Noise free image'), plt.subplot(1,4,2),plt.imshow(blurred_img,cmap='gray'),
plt.title('Blurred image'),plt.axis('off'),plt.subplot(1,4,3),plt.imshow(noisy_img,cmap='gray'),
plt.title('Blur+Noise'),plt.axis('off'),plt.subplot(1,4,4),plt.imshow(np.abs(out),cmap='gray'),
plt.title('Restored image'),plt.axis('off'),plt.tight_layout()
```

图 5.92 用于高斯模糊的维纳滤波器

![](img/f88e6a966edb922bd0b2ae87662c6c4b_385_0.png)

图 5.93 图 5.92 所示 Python 代码的输出结果

## 高斯模糊的维纳滤波

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Read the input image
img = cv2.imread('cameraman.tif', 0)

# Step 2: Adding Gaussian noise to the image
row, col = img.shape
mean, var, M, D0 = 0, 100, 255, 50
sigma = var**0.5
gauss = np.random.normal(mean, sigma, (row, col))
gauss = gauss.reshape(row, col)
img1 = img + gauss

# Step 3: Taking the FT of the input image
IMG = np.fft.fftshift(np.fft.fft2(img1))

# Step 4: Creating Gaussian blur kernel
x = np.linspace(-M/2, M/2, M+1)
y = np.linspace(-M/2, M/2, M+1)
X, Y = np.meshgrid(x, y)
D = np.sqrt(X**2 + Y**2)
blur = np.exp(-D**2 / (2 * D0**2))

# Step 5: Taking the FT of the blur kernel
BLUR = np.fft.fftshift(np.fft.fft2(blur))

# Step 6: Creating blurred image in Frequency domain
BLURRED_IMG = np.multiply(IMG, BLUR)

# Step 7: Wiener filter step
K = [0.0001, 0.00001, 0.000001, 0.0000001]
fig = plt.figure(figsize=(8, 6))
for i in range(len(K)):
    filter1 = np.conj(BLUR) / (BLUR**2 + K[i])
    out_fre = np.nan_to_num(BLURRED_IMG * filter1)
    out = np.fft.ifftshift(out_fre)
    out = np.abs(np.fft.ifft2(out))
    plt.subplot(1, 4, i+1), plt.imshow(out, cmap='gray'), plt.title(f'K = {K[i]}'), plt.axis('off')
plt.tight_layout()
```

图 5.94 不同“K”值的维纳滤波 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_386_0.png)

图 5.95 图 5.94 所示 Python 代码的运行结果

## 推断

- 从图 5.95 可以观察到，维纳滤波器在“K”值较低时性能更好。随着“K”值减小，恢复图像的质量更好。

##### 5.12.4 全变差滤波器

全变差滤波器由 Rudin、Osher 和 Fatemi 于 1992 年提出。全变差去噪算法是一种有效的滤波方法，用于恢复分段常数信号。全变差滤波器常用于图像去噪和图像恢复。

## 全变差

信号的全变差（TV）衡量信号值之间的变化程度。对于长度为 N 的一维信号（x[n]），其全变差表示为

$$TV(x) = \sum_{n=2}^{N} |x[n] - x[n-1]|$$  (5.41)

“x”的全变差也可以使用 $l_1$ 范数表示，即

$$TV(x) = Dx_1$$  (5.42)

其中矩阵 D 表示为

$$D = \begin{bmatrix} -1 & 1 & 0 & \cdots & 0 \\ 0 & -1 & 1 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 1 & 0 \\ 0 & 0 & \cdots & -1 & 1 \end{bmatrix}$$  (5.43)

其尺寸为 (N—1) × N。

## 全变差去噪

假设信号“x”被加性高斯白噪声（η）污染。被污染的信号记为“y”。被污染图像的数学表达式为

$$y = x + \eta, \quad y, x, \eta \in \mathbb{R}^N$$  (5.44)

全变差去噪算法的目标是通过最小化目标函数从“y”中估计“x”，目标函数如下：

$$J(x) = y - x_2^2 + \lambda Dx_1$$

其中 $\lambda$ 是正则化参数，控制输出信号的平滑度。如果噪声含量大，则 $\lambda$ 值会选择较大。

## 全变差去噪算法

全变差去噪算法的主要目标函数为

$$J(x) = y - x_2^2 + \lambda Dx_1$$

其中 $D$ 是 $M \times N$ 矩阵，目标函数的最优值定义为

$$J^*(x) = \min_x y - x_2^2 + \lambda Dx_1$$

公式 (5.46) 中的目标函数是一个最小化函数，且比较复杂，因为 $l_1$ 范数不可微分。因此，可以使用对偶公式方法来最小化目标函数 $J(x)$。

为了推导对偶公式，我们考虑信号“$x$”的绝对值是一个标量，表示为

$$|x| = \max_{|z| \le 1} zx$$

公式 (5.47) 是一种迂回形式，其优点是将函数的不可微性转化为可行集。因此，公式 (5.47) 可以写为

$$x_1 = \max_{|z| \le 1} z^T x$$

其中条件 $|z| \le 1$ 是逐元素考虑的。类似地，

$$Dx_1 = \max_{|z| \le 1} z^T Dx$$

将公式 (5.49) 代入公式 (5.45)，得到

$$J(x) = y - x_2^2 + \lambda \max_{|z| \le 1} z^T Dx$$

上述方程可以重写为

$$J(x) = \max_{|z| \le 1} y - x_2^2 + \lambda z^T Dx$$

目标函数的最优值可以写为

$$J^*(x) = \min_x \max_{|z| \le 1} y - x_2^2 + \lambda z^T Dx$$

为了获得最小化向量“x”，需要同时获得“x”和辅助向量“z”。公式 (5.52) 中向量 (x, z) 的函数定义为

$$F(x,z) = y - x_2^2 + \lambda z^T Dx$$

将公式 (5.53) 代入公式 (5.52)，得到

$$J^*(x) = \min_x \max_{|z| \le 1} F(x,z)$$

函数 (F(x, z)) 在“x”上是凸函数，在“z”上是凹函数，最优值 J*(x) 是 F(x, z) 的鞍点。利用极小极大性质，公式 (5.54) 可以重写为

$$J^*(x) = \max_{|z| \le 1} \min_x F(x,z)$$

现在，将公式 (5.53) 代入公式 (5.55)，得到

$$J^*(x) = \max_{|z| \le 1} \min_x y - x_2^2 + \lambda z^T Dx$$

公式 (5.56) 表示全变差去噪问题的对偶公式。为了获得最优值 J*(x)，对公式 (5.56) 关于“x”求偏导并令结果为零，得到

$$\frac{\partial J(x)}{\partial x} = -2(y - x) + \lambda D^T z = 0$$

简化上述方程，得到

$$(y - x) = \frac{\lambda D^T z}{2}$$

以及

$$x = y - \frac{\lambda D^T z}{2}$$

将公式 (5.57) 和 (5.58) 代入公式 (5.56)，得到

$$J^*(x) = \max_{|z| \le 1} \frac{\lambda D^T z^2}{2} + \lambda z^T D \left( y - \frac{\lambda D^T z}{2} \right)$$

简化上述方程，得到

$$J^*(x) = \max_{|z| \le 1} -\frac{\lambda^2}{4} z^T DD^T z + \lambda z^T Dy$$

公式 (5.59) 是一个最大化问题，将其转换为最小化问题，上述方程可以重写为

$$z^* = \underset{|z| \leq 1}{\text{argmin}} \ z^T DD^T z - \frac{4}{\lambda} z^T Dy \qquad (5.60)$$

为了获得 $z^*$ 的最优值，对上述方程关于“$z$”求导并令结果为零，得到

$$\frac{\partial z^*}{\partial z} = 2DD^T z - \frac{4}{\lambda} Dy = 0 \qquad (5.61)$$

以及

$$DD^T z = \frac{2}{\lambda} Dy \qquad (5.62)$$

求解公式 (5.62) 需要一个潜在的大型线性方程组，并且无法得到满足约束 $|z| \leq 1$ 的解“$z$”。因此，为了找到“$z$”，必须将此问题视为约束最小化问题，这可以通过使用主化-最小化方法来实现。因此，让我们考虑公式 (5.60) 中的函数为

$$A(z) = z^T DD^T z - \frac{4}{\lambda} z^T Dy \qquad (5.63)$$

并设置“$z^{(i)}$”为重合点，通过向 $A(z)$ 添加非负函数 $(z - z^{(i)})^T (\alpha I - DD^T)(z - z^{(i)})$ 来获得 $A(z)$ 的可分离主化函数，得到

$$A(z) + (z - z^{(i)})^T (\alpha I - DD^T)(z - z^{(i)}) \qquad (5.64)$$

其中 $\alpha$ 大于或等于 $DD^T$ 的最大特征值。使用主化-最小化方法，“$z$”的更新方程为

$$z^{(i+1)} = \underset{|z| \leq 1}{\text{argmin}} \ A(z) + (z - z^{(i)})^T (\alpha I - DD^T)(z - z^{(i)}) \qquad (5.65)$$

简化上述方程，得到

$$z^{(i+1)} = \underset{|z| \leq 1}{\text{argmin}} \ zz^T - 2 \left( \frac{1}{\alpha} D \left( \frac{2}{\lambda} y - D^T z^{(i)} \right) + z^{(i)} \right)^T z \qquad (5.66)$$

为了在约束 $|z| \leq 1$ 下找到“$z$”的最优值，首先考虑上述方程的标量形式，得到

$$J_1(z) = \underset{|z| \leq 1}{\text{argmin}} \ z^2 - 2bz \qquad (5.67)$$

现在，对上述方程关于“z”求导并令其为零，得到

$$\frac{\partial J_1(z)}{\partial z} = 2z - 2b = 0;$$
$$z = b \quad (5.68)$$

因此，函数 $z^2 - 2bz$ 的最小值在 $z = b$ 处。如果 $|b| \leq 1$，则解为 $z = b$，此解也可以视为 $z = \text{sign}(b)$。因此，此函数的最终解是“裁剪函数”的形式，定义为

$$\text{Clip}(b, T) = \begin{cases} b, & \text{for } |b| \leq T \\ T\text{sign}(b), & \text{for } |b| > T \end{cases} \quad (5.69)$$

基于公式 (5.69)，“z”更新方程可以写为

$$z^{(i+1)} = \text{Clip}\left(z^{(i)} + \frac{1}{\alpha} D\left(\frac{2}{\lambda} y - D^T z^{(i)}\right), 1\right) \quad (5.70)$$

其中“i”是迭代索引，一旦 $z^{(i)}$ 收敛，则信号 $x = y - \lambda \frac{D^T z}{2}$。优化问题是凸的，迭代将从任何初始化收敛。此算法也称为“迭代裁剪算法”。

## Chambolle 投影算法

Chambolle 投影算法可用于最小化灰度图像的全变差。该算法基于对偶公式方法工作。图 5.96 给出了用于灰度图像去噪的 Chambolle 投影方法的算法。从该图中可以观察到，$y$ 是带噪输入图像，$z$ 是去噪后的图像。

**算法：** 用于灰度图像 TV 去噪的 Chambolle 投影方法

**输入：** 一个尺寸为 $N \times N$ 的带噪图像 $y[i, j]$，一个折衷参数 $\lambda > 0$，一个时间步长参数（$\delta_t > 0$）和一个算法容差（$\tau > 0$）。

$p = 0$

**while** $\max_{1 \leq i, j \leq N} \{|p^{n+1}[i, j] - p^n[i, j]|\} > \tau$ **do**

&emsp;**for** 图像中的所有像素 $[i, j]$ **do**

&emsp;&emsp;$p(i, j) \leftarrow \frac{p[i, j] + \delta_t D(\text{div } p - \lambda \eta)[i, j]}{1 + \delta_t |D(\text{div } p - \lambda \eta)[i, j]|}$

&emsp;**end for**

**end while**

返回 $z = \eta - \frac{1}{\lambda} \text{div } p$。

**输出：** 去噪后的图像 $z[i, j]$，为一个 $N \times N$ 矩阵。

图 5.96 用于 TV 去噪的 Chambolle 投影算法

## 全变差去噪

```python
import matplotlib.pyplot as plt
from skimage.restoration import denoise_tv_chambolle
from skimage import data, img_as_float
from skimage.util import random_noise
import cv2

Ori_img = cv2.imread('cameraman.tif', 0)
sigma, weight = 0.05, [0.1, 0.3, 0.5, 0.8]
noisy = random_noise(Ori_img, var=sigma**2)

fig = plt.figure(figsize=(8, 6))
plt.subplot(2, 3, 1)
plt.imshow(Ori_img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(2, 3, 2)
plt.imshow(noisy, cmap='gray')
plt.title('Noisy Image')
plt.axis('off')

for i in range(len(weight)):
    Denoise = denoise_tv_chambolle(noisy, weight=weight[i], channel_axis=-1)
    plt.subplot(2, 3, 3 + i)
    plt.imshow(Denoise, cmap='gray')
    plt.title('Denoised with Weight.{}'.format(weight[i]))
    plt.axis('off')

plt.tight_layout()
```

图 5.97 Chambolle TV去噪算法的Python代码

###### 实验 5.43：全变差去噪算法的实现

本实验涉及全变差去噪算法的实现，用于去除输入图像中的加性高斯白噪声。读取“摄影师”图像，并用加性高斯白噪声对其进行污染。将污染后的图像通过全变差去噪算法处理，以获得去噪后的图像。执行上述任务的Python代码如图5.97所示，其对应的输出结果如图5.98所示。

## 推论

从本实验中可以得出以下推论：

-   图5.97显示，“denoise_tv_chambolle”Python命令是从“skimage”库中导入的。通过“random_noise”命令向原始输入图像添加了加性高斯白噪声。权重因子（$\lambda$）从0.1变化到0.8。
-   从图5.98可以推断，权重因子（$\lambda$）的增加会导致去噪图像中的模糊效应增强。因此，在全变差去噪算法中，权重因子的选择非常重要。

### 练习

1.  编写Python代码证明中值滤波器是非线性滤波器。
2.  编写Python代码证明均值滤波器是线性滤波器。
3.  验证最大值滤波器是非线性滤波器。
4.  证明最小值算子是非线性算子。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_393_0.png)

图 5.98 Chambolle TV去噪算法的结果

5.  读取输入图像，并使用运动模糊对输入图像进行降质处理。模糊角度保持为0°，距离分别变化为10、25、50和100个单位。绘制降质后的图像，并对所得图像进行评论。
6.  在本实验中，将运动模糊点扩散函数（PSF）的距离固定为50个单位，并将角度变化为0°、45°、90°和135°。将此PSF应用于输入图像，并对观察到的输出进行评论。

### 客观题

1.  断言：最大值滤波器是非线性滤波器
    理由：最大值滤波器违反了叠加原理
    (A) 断言和理由都为真
    (B) 断言为真，理由为假
    (C) 断言为假，理由可能为真
    (D) 断言和理由都为假

2.  8位图像中灰度级“0”和“255”的随机出现被称为
    (A) 周期性噪声
    (B) 椒盐噪声
    (C) 斑点噪声
    (D) 高斯噪声

3.  线性滤波器的一个例子是
    (A) 最小值滤波器
    (B) 最大值滤波器
    (C) 中值滤波器
    (D) 均值滤波器

4.  在数字图像中，能有效最小化椒盐噪声影响的滤波器是
    (A) 最小值滤波器
    (B) 最大值滤波器
    (C) 中值滤波器
    (D) 均值滤波器

5.  识别线性滤波器
    (A) 最小值滤波器
    (B) 最大值滤波器
    (C) 中值滤波器
    (D) 均值滤波器

6.  断言：中值滤波可以使用卷积高效实现
    理由：中值滤波器是非线性滤波器，无法通过卷积实现
    (A) 断言和理由都为真
    (B) 断言为真，理由为假
    (C) 断言为假，理由可能为真
    (D) 断言和理由都为假

7.  陈述1：均值滤波器是非线性滤波器
    陈述2：中值滤波器是线性滤波器
    (A) 陈述1和2都为真
    (B) 陈述1为真，陈述2为假
    (C) 陈述1为假，陈述2为真
    (D) 陈述1和2都为假

8.  中值滤波器是
    (A) 线性滤波器
    (B) 统计排序滤波器
    (C) 锐化滤波器
    (D) 频域滤波器

9.  以下Python代码生成
    ```python
    import numpy as np
    import matplotlib.pyplot as plt
    img = np.zeros([256, 256])
    R = 50
    rows = 1
    columns = 2
    for i in range(0, 256):
        for j in range(0, 256):
            D = ((i - 128)**2 + (j - 128)**2)**0.5
            if (D <= R):
                img[i, j] = 1 / (np.pi * R**2)
    ```
    (A) 离焦模糊
    (B) 运动模糊
    (C) 大气湍流模糊
    (D) 高斯模糊

10. 维纳滤波器是相对于最小
    (A) 绝对误差
    (B) 均方误差
    (C) 平均绝对误差
    (D) 均方根误差
    的最优滤波器。

11. 将滤波器掩模在图像上移动并在每个位置计算乘积之和的过程被称为
    (A) 拼接
    (B) 卷积
    (C) 谱估计
    (D) 变换

12. 小波分解将图像分解为
    (A) 空间-空间表示
    (B) 空间-频率表示
    (C) 尺度-空间表示
    (D) 空间-方向表示

13. 8位图像表示的峰值信噪比（PSNR）表达式为
    (A) $10 \log_{10} \left( \frac{255^2}{MSE} \right)$
    (B) $10 \log_{10} \left( \frac{127^2}{MSE} \right)$
    (C) $10 \log_{10} \left( \frac{63^2}{MSE} \right)$
    (D) $10 \log_{10} \left( \frac{31^2}{MSE} \right)$

14. 乘性噪声的一个例子是
    (A) 高斯噪声
    (B) 椒盐噪声
    (C) 斑点噪声
    (D) 周期性噪声

15. 点扩散函数 $h[m,n] = \begin{cases} \frac{1}{\pi R^2}, & \text{if } \sqrt{m^2+n^2} \le R, \\ 0, & \text{otherwise.} \end{cases}$ 表示
    (A) 无模糊
    (B) 离焦模糊
    (C) 大气湍流模糊
    (D) 运动模糊

### 客观题答案

| 题号 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | A | B | D | C | D | C | D | B | A | B |
| 题号 | 11 | 12 | 13 | 14 | 15 | | | | | |
| 答案 | B | C | A | C | B | | | | | |

### 实验前问题答案

1.  非线性滤波器的例子包括中值滤波器、双边滤波器、非局部均值滤波器和形态学滤波器。非线性滤波器能有效抑制非高斯噪声（如脉冲噪声），同时保留边缘信息。
2.  如果一个滤波器不遵守叠加原理，则被视为非线性滤波器。叠加原理涉及（1）齐次性（均匀性）和（2）可加性。中值滤波器违反了可加性；因此它是非线性的。
3.  双边滤波器同时考虑空间和深度统计信息。它可以平滑图像，同时保留图像中的边缘信息。平滑效果使其能够最小化高斯噪声和椒盐噪声的影响。
4.  双边滤波器的优点：
    (a) 双边滤波器的性能取决于域和值域参数的选择。域参数选择不当会导致过度平滑，而值域参数选择不当会导致降噪不足。
    (b) 由于需要计算空间域和值域，双边滤波器计算密集。
5.  首先，使用傅里叶变换检测周期性噪声。在了解噪声的出现频率后，可以使用陷波滤波器来最小化周期性噪声的影响。
6.  如果图像被高斯白噪声污染，高斯平滑是一个不错的选择。如果图像被椒盐噪声污染，中值滤波器是有效的工具。
7.  如果退化函数遵守叠加原理，则它是线性的。根据叠加原理，如果操作同时遵守齐次性和可加性，则该操作是线性的。如果满足以下标准，则退化函数是移不变的：
    如果 $H[f(x,y)] = g(x,y)$，则 $H[f(x-a, y-b)] = g(x-a, y-b)$。
8.  图像退化过程如图所示。在图中，如果假设退化函数 $h[m, n]$ 是线性且移不变的，则观测图像的表达式为
    ![](img/f88e6a966edb922bd0b2ae87662c6c4b_397_0.png)
    需要知道的是，如果假设退化是线性且移不变的，则卷积成立。
9.  估计退化函数的一些方法有（1）通过数学建模，（2）通过观察，以及（3）通过实验。
10. 维纳滤波器是相对于最小均方误差的最优滤波器。维纳滤波器试图最小化观测信号与期望信号之间的均方误差。

### 参考文献

1.  Bahadir K. Gunturk, Xin Li, “Image Restoration: Fundamentals and Advances”, CRC Press, 2012.
2.  Rafael C. Gonzalez and Richard E. Woods, “Digital Image Processing”, Pearson Education, 2018.
3.  John C. Russ, “The Image Processing Handbook”, CRC Press, 2015.
4.  Alan C. Bovik, “The Essential Guide to Image Processing”, Academic Press, 2009.
5.  John W. Woods, “Multidimensional Signal, Image, and Video Processing and Coding”, Academic Press, 2011.
6.  L. Rudin, S. Osher, and E. Fatemi, “Nonlinear total variation based noise removal algorithms”, Physica D, Vol. 60, pp.259-268, 1992.

## 第6章
形态学图像处理

### 学习目标

阅读本章后，读者应能够

- 理解形态学图像处理中的算子。
- 了解膨胀和腐蚀操作的影响。
- 理解开运算和闭运算的意义。
- 将形态学操作用于图像处理应用，例如去噪、检测等。
- 对灰度图像执行基本的形态学操作。

### 本章路线图

本章的路线图以流程图形式给出，如图6.1所示。

### 实验前问题

1.  什么是形态学图像处理？
2.  什么是结构元素？简要解释其意义。
3.  列出基本的形态学操作。
4.  比较开运算和闭运算这两种形态学操作。
5.  你是如何使用腐蚀和膨胀操作提取物体边界的？
6.  什么是幂等操作？开运算和闭运算是幂等操作吗？
7.  什么是击中-击不中变换？说明其意义。
8.  什么是顶帽变换（THT）？给出一些其应用。
9.  你是如何使用腐蚀或击中-击不中变换执行细化操作的？列出其意义。
10. 什么是加粗？如何使用基本形态学操作执行它？
11. 形态学操作能否用于灰度图像？如果能，简要解释如何实现。
12. 灰度图像中的形态学平滑是什么？
13. 什么是形态学梯度？如何实现它？
14. 内部梯度、外部梯度和厚梯度之间有什么区别？
15. 定义：形态学操作中的方向梯度。

补充信息：在线版本包含补充材料，可在 https://doi.org/10.1007/978-981-96-6382-8_6 获取。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2025
S Esakkirajan 等，《*数字图像处理*》，https://doi.org/10.1007/978-981-96-6382-8_6

图6.1 本章路线图

#### 6.1 引言

形态学图像处理是一组与图像中形状或形态特征相关的非线性操作。形态学方法使用一个称为结构元素的小形状或模板来探测图像。结构元素被放置在图像中所有可能的位置，并与相应的像素邻域进行比较。对二值图像进行形态学操作会生成一个新的二值图像，其中只有当测试在输入图像的该位置成功时，像素才具有非零值。图6.2展示了一些使用结构元素对图像进行形态学操作的形式。从该图中可以观察到，当结构元素中的所有像素都与图像匹配时，它将创建一个新的二值图像作为输出；而当结构元素中只有部分像素与图像像素匹配时，它也会创建一个新的二值图像。

图6.2 使用结构元素的形态学操作

如果结构元素中的像素与输入图像中的像素不匹配，则不会创建新图像（即形态学操作对图像没有影响）。因此，对二值图像进行形态学操作会创建一个新的二值图像，其中只有当操作在输入图像的该位置成功时，像素才具有非零值。

#### 6.2 结构元素

结构元素是一个小的二值图像，其值为0或1。矩阵维度指定了结构元素的大小。1和0的模式代表了结构元素的形状。结构元素的原点通常是其像素之一，尽管通常原点可以在结构元素之外。一般来说，对于奇数维度的结构元素，其中心像素充当原点。结构元素在形态学图像处理中扮演着重要角色，其作用与线性图像滤波中的卷积核相同。当结构元素放置在二值图像上时，其每个像素都与结构元素下邻域的相应像素相关联。如果结构元素的值为1的像素恰好与图像中值为1的像素匹配，则称该结构元素拟合图像。类似地，如果结构元素中至少有一个设置为1的像素，其对应的图像像素也是1，则称该结构元素击中或相交图像。结构元素中值为零的像素被忽略，因为对应的图像值无关紧要。

##### 实验6.1：生成并显示不同样本的结构元素

本实验讨论使用Python生成和显示不同的结构元素。生成和显示结构元素的Python代码如图6.3所示，其相应输出如图6.4所示。

## 推论

从图6.3和图6.4可以得出以下推论：

- h1, h2, ..., h9 存储了九个不同的3 × 3大小的结构元素。
- 图6.2显示了九个不同的3 × 3大小的结构元素。

**任务：** 生成并显示大小为5 × 5、7 × 7、9 × 9和11 × 11的不同结构元素。

##### 实验6.2：使用内置Python命令生成不同的结构元素

本实验帮助我们使用内置的Python命令生成不同的结构元素。生成不同结构元素的Python代码如图6.5所示，其相应输出如图6.6所示。

```python
# This program displays different kernels
import cv2
import numpy as np
import matplotlib.pyplot as plt
h1=np.array([[0., 1., 0.],[1., 1., 1.],[0., 1., 0.]],'uint8');# Structuring Element
h2=np.array([[1., 0., 0.],[0., 1., 0.],[0., 0., 1.]],'uint8');# Structuring Element
h3=np.array([[0., 0., 1.],[0., 1., 0.],[1., 0., 0.]],'uint8');# Structuring Element
h4=np.array([[0., 0., 0.],[1., 1., 1.],[0., 0., 0.]],'uint8');# Structuring Element
h5=np.array([[0., 0., 0.],[0., 1., 1.],[0., 1., 1.]],'uint8');# Structuring Element
h6=np.array([[1., 1., 1.],[1., 1., 0.],[0., 0., 0.]],'uint8');# Structuring Element
h7=np.array([[0., 0., 0.],[1., 1., 0.],[1., 1., 0.]],'uint8');# Structuring Element
h8=np.array([[1., 0., 1.],[0., 1., 0.],[1., 0., 1.]],'uint8');# Structuring Element
h9=np.array([[0., 1., 0.],[0., 1., 0.],[0., 1., 0.]],'uint8');# Structuring Element
plt.subplot(3,3,1),plt.imshow(h1,cmap='gray'),plt.title('Struct. Element 1')
plt.xticks([]),plt.yticks([]),plt.subplot(3,3,2),plt.imshow(h2,cmap='gray'),
plt.title('Struct. Element 2'),plt.xticks([]),plt.yticks([]),plt.subplot(3,3,3),
plt.imshow(h3,cmap='gray'),plt.title('Struct. Element 3'),plt.xticks([]),plt.yticks([])
plt.subplot(3,3,4),plt.imshow(h4,cmap='gray'),plt.title('Struct. Element 4')
plt.xticks([]),plt.yticks([]),plt.subplot(3,3,5),plt.imshow(h5,cmap='gray'),
plt.title('Struct. Element 5'),plt.xticks([]),plt.yticks([]),plt.subplot(3,3,6),
plt.imshow(h6,cmap='gray'),plt.title('Struct. Element 6'),plt.xticks([]),plt.yticks([])
plt.subplot(3,3,7),plt.imshow(h7,cmap='gray'),plt.title('Struct. Element 7')
plt.xticks([]),plt.yticks([]),plt.subplot(3,3,8),plt.imshow(h8,cmap='gray'),
plt.title('Struct. Element 8'),plt.xticks([]),plt.yticks([]),plt.subplot(3,3,9),
plt.imshow(h9,cmap='gray'),plt.title('Struct. Element 9'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图6.3 实验6.1的Python代码

图6.4 结构元素的显示

```python
#This program is to generate Kernels using built-in command
import cv2
import matplotlib.pyplot as plt
h1=cv2.getStructuringElement(cv2.MORPH_RECT,(111,111))
h2=cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(111,111))
h3=cv2.getStructuringElement(cv2.MORPH_CROSS,(111,111))
plt.subplot(1,3,1),plt.imshow(h1,cmap='binary'),plt.title('Rectangle Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(h2,cmap='gray'),
plt.title('Ellipse Kernel'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(h3,cmap='gray'),plt.title('Cross Shaped Kernel')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图6.5 实验6.2的Python代码

图6.6 结构元素的显示

## 推论

从本实验中可以观察到以下推论：

-   从图6.5中可以观察到，使用了“cv2.getStructuringElement”命令来获取方形、圆形和十字形的核。
-   生成的核显示在图6.6中；从该结果可以推断，核的尺寸是方形的。

**任务：** 修改图6.5中给出的Python代码，生成矩形和椭圆形的核。

#### 6.3 集合论

集合论对于二值图像形态学操作非常重要。形态学操作使用集合论概念进行二值图像处理。主要的集合论概念是“或”、“与”、“非”和“异或”，其定义如下：

“或”操作类似于集合中的“并集”操作；因此，设A和B为两个集合，则A和B的或操作由下式给出

$OR(A,B) = A \cup B = \text{bitwise\_Or}(A,B)$

“与”操作执行两个集合A和B的“交集”，写作

$AND(A,B) = A \cap B = \text{bitwise\_And}(A,B)$

“非”操作执行集合A的“补集”，其数学定义为

$NOT(A) = \overline{A} = \text{bitwise\_Not}(A)$

“异或”操作可以定义为

$XOR(A,B) = A\overline{B} \cup \overline{A}B = \text{bitwise\_Xor}(A,B)$

##### 实验6.3：验证集合论概念

使用两个不同的二值图像执行了不同的集合论概念，如或、与、非和异或操作，其Python代码和仿真结果分别显示在图6.7和图6.8中。

## 推论

从本实验中可以观察到以下推论：

```python
# This program performs the set theory concept
import cv2
import matplotlib.pyplot as plt
I1= cv2.imread('Imag11.jpg');
I2= cv2.imread('Imag22.jpg');
OrI=cv2.bitwise_or(I1,I2)
AndI=cv2.bitwise_and(I1,I2)
NotI=cv2.bitwise_not(I1)
XorI=cv2.bitwise_xor(I1,I2)
plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(I1),plt.title('Image 1'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,2),plt.imshow(I2),plt.title('Image 2'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,3),plt.imshow(OrI),plt.title('Union (OR) '),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,4),plt.imshow(AndI),plt.title('Intersection (AND)'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,5),plt.imshow(NotI),
plt.title('Complement (NOT) of Image 1'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),
plt.imshow(XorI),plt.title('XOR Operation'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图6.7 集合论的Python代码

图6.8 图6.7中给出的Python代码的仿真结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_404_0.png)

-   从图6.7可以推断，本实验使用了“cv2”库，并且分别使用了“bitwise_or”、“bitwise_and”、“bitwise_not”和“bitwise_xor”命令来计算“或”、“与”、“非”和“异或”操作。
-   图6.8显示了图6.7中给出的Python代码的仿真输出。在并集或或操作的输出中，图像2中的“三角形”与图像1中的“方形”重叠。类似地，在与操作的输出中，保留了图像1和图像2之间的公共区域（即三角形形状）。
-   图像1的补集显示了非操作，而异或操作输出将图像1和图像2之间的公共区域显示为零（黑色），输出为一（白色）。

#### 6.4 形态学操作

本节讨论基本的形态学操作，包括（1）腐蚀，（2）膨胀，（3）开运算，和（4）闭运算。

##### 6.4.1 腐蚀

腐蚀操作是形态学图像处理的基本操作，它减少输入二值图像中“1”像素的数量。腐蚀操作定义为

$X \Theta B = \{x : B_x \subseteq X\}$

其中$X$表示输入图像，$B$表示结构元素，“$x$”是“$X$”所选窗口的像素。所选窗口的大小将是结构元素“$B$”的大小。符号“$\Theta$”表示腐蚀操作。

#### 操作深度

形态学操作的深度定义为特定形态学操作的迭代次数。也就是说，可以对输出重复执行相同的操作。

###### 实验6.3：编写Python代码执行“腐蚀”操作

本实验讨论了二值图像上的腐蚀操作及其意义。执行腐蚀操作的Python代码如图6.9所示。图6.9中给出的Python代码的仿真结果显示在图6.10中。从图6.9可以推断，导入了cv2库，并且此处使用了“cv2.erode”Python命令来计算“Image11.jpg”上的腐蚀操作。“iterations = 10”表示相同的操作使用前一次的结果重复10次。结构元素存储在变量“h”中。

从图6.10可以观察到，腐蚀输出的白色区域面积小于输入图像的白色区域面积，这通过输入图像和腐蚀输出之间的差异输出得到了证实。

```python
# This program performs the erosion operation
import cv2
import numpy as np
import matplotlib.pyplot as plt
l1= cv2.imread('Imag11.jpg');
h=np.zeros((3,3),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
Er=cv2.erode(l1,h,iterations = 10)
plt.subplot(1,4,1),plt.imshow(l1),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,2),plt.imshow(h,cmap='gray'),plt.title('Kernel'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(Er),plt.title('Erosion Output'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(l1-Er),plt.title('Difference'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图6.9 腐蚀Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_406_0.png)

图6.10 仿真结果

-   腐蚀操作减少了输入图像中的白色像素。
-   二值图像上的腐蚀操作是腐蚀前景像素区域的边界。

###### 实验6.4：使用“腐蚀”去除椒盐噪声

本实验处理去除输入图像中存在的椒盐噪声。提供从输入图像中去除椒盐噪声的Python代码如图6.11所示，其相应的输出显示在图6.12中。

## 推论

-   从图6.12可以观察到，腐蚀操作去除了椒盐噪声。因此，可以优先选择腐蚀操作来去除图像中的椒盐噪声。

```python
# This program performs salt noise removal using erosion
import cv2
import numpy as np
import matplotlib.pyplot as plt
l1= cv2.imread('salt_noise.jpg');
h=np.array([[0., 1., 0.],[1., 1., 1.],[0., 1., 0.]],'uint8');# Structuring Element
Op=cv2.erode(l1,h)
plt.subplot(1,3,1),plt.imshow(l1),plt.title('Input Noisy Image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,2),plt.imshow(h,cmap='gray'),plt.title('Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(Op,cmap='binary'),
plt.title('Denoised Image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图6.11 去除椒盐噪声的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_407_0.png)

图6.12 图6.11中给出的Python代码的输出

##### 6.4.2 膨胀

膨胀是另一种基本的形态学操作，它执行与腐蚀相反的操作。它增加前景对象的白色像素。膨胀操作的数学定义为

$$X \oplus B = \left\{ x : \widehat{B}_x \cap X \neq \emptyset \right\}$$

其中符号“$\oplus$”表示膨胀操作，$\widehat{B}_x$是结构元素“$B$”的反射，其数学表达式为

$$\widehat{B} = \left\{ x : x = -b, \text{ for } b \in B \right\}$$

```python
# This program performs the dilation operation
import cv2
import numpy as np
import matplotlib.pyplot as plt
I1= cv2.imread('Imag11.jpg');
h=np.zeros((3,3),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
DI=cv2.dilate(I1,h,iterations = 5)
plt.subplot(1,4,1),plt.imshow(I1),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,2),plt.imshow(h,cmap='gray'),plt.title('Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),plt.imshow(DI),plt.title('Dilation Output')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(DI-I1),plt.title('Difference')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图6.13 “膨胀”操作的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_408_0.png)

图6.14 “膨胀”操作的仿真结果

###### 实验6.5：膨胀操作

本实验使用结构元素“h”对二值图像“I1”执行膨胀操作。执行膨胀操作的Python代码如图6.13所示，其仿真结果显示在图6.14中。图6.13显示导入了“cv2”库，并使用了内置的Python命令“cv2.dilate”来计算膨胀输出。

从图6.14可以观察到，膨胀操作增加了前景中白色像素的面积，这通过膨胀图像和输入图像之间的差异得到了证实。

## 推论

从本实验中可以得出以下推论：

-   膨胀操作增加了前景的白色像素。
-   膨胀操作减少了背景像素。

##### 6.4.3 使用腐蚀和膨胀进行边界提取

物体的边界可以通过腐蚀和膨胀操作获得。用于提取物体边界的腐蚀操作表示为

$Boundary(X) = X - (X \Theta B)$ (6.10)

其中 $X$ 是输入图像，$B$ 是结构元素，$Boundary(X)$ 表示输入图像 ($X$) 的边界。结果将是所有被背景包围的前景像素。这将被称为物体的“内部边界”。

膨胀操作可用于获取物体的边界，其数学表达式为

$Boundary(X) = (X \oplus B) - X$ (6.11)

得到的边界是所有被前景像素包围的背景像素。这将被称为物体的“外部边界”。

**实验 6.8：使用“腐蚀”和“膨胀”进行边界提取** 本实验涉及使用腐蚀和膨胀操作从给定输入图像中提取边界。使用腐蚀和膨胀提取物体边界的 Python 代码如图 6.19 所示，其仿真结果如图 6.20 所示。

# 推论

- 从图 6.20 可以观察到，腐蚀和膨胀操作提取了图像中物体的边界。

**任务：** 证明腐蚀不是膨胀的逆运算，反之亦然。

```
# This program does the Boundary extraction using erosion and dilation
import cv2
import matplotlib.pyplot as plt
l1= cv2.imread('Imag2.jpg');
h=cv2.getStructuringElement(cv2.MORPH_CROSS,(11,11))# Structuring Element
Er=cv2.erode(l1,h);
Dl=cv2.dilate(l1,h);
plt.figure(figsize=(8,6)),plt.subplot(1,4,1),plt.imshow(l1),plt.title('Input Image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,2),plt.imshow(h,cmap='gray'),plt.title('Kernel'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(l1-Er,cmap='binary'),plt.title('Boundary-Erosion')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow((Dl-l1),cmap='binary'),
plt.title('Boundary-Dilation'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.19 边界提取的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_412_0.png)

图 6.20 边界提取结果

##### 6.4.4 开运算

开运算是另一种重要的形态学操作，它可以通过先腐蚀后使用相同结构元素进行膨胀来执行。开运算的数学表达式定义为

$X \circ B = (X \ominus B) \oplus B$ (6.12)

符号“∘”代表开运算。腐蚀操作会命中结构元素在图像内部的所有位置，并在结构元素的原点处标记这些位置。随后的膨胀操作会在结构元素适合物体内部的位置重新填充完整的结构元素。因此，开运算是所有可以拟合在物体内部的结构元素平移副本的并集。

```
# This program performs opening using erosion and dilation
import cv2
import matplotlib.pyplot as plt
I1= cv2.imread('Openclose.jpg');
h=cv2.getStructuringElement(cv2.MORPH_RECT,(55,55));# Structuring Element
E=cv2.erode(I1,h);# Erosion
Op=cv2.dilate(E,h);# Dilation
plt.subplot(1,4,1),plt.imshow(I1),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,2),plt.imshow(h,cmap='binary'),plt.title('Kernel'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(Op),plt.title('Opening Output'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow((I1-Op),cmap='gray'),plt.title('Difference')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.21 “开运算”的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_413_0.png)

图 6.22 仿真结果

**实验 6.9：使用先腐蚀后膨胀执行“开运算”**

本实验讨论了使用 Python 示例对二值图像进行开运算。计算二值图像开运算的 Python 代码如图 6.21 所示，其仿真结果如图 6.22 所示。

# 推论

从本实验可以得出以下推论：

- 从图 6.21 可以观察到，执行了腐蚀操作，并对腐蚀的结果图像进行了膨胀操作。
- 从图 6.22 可以确认，开运算可用于打开图像中存在的两个物体之间的连接。

**实验 6.10：使用内置 Python 命令执行开运算**

在本实验中，使用内置的 Python 命令来执行开运算。这里，“cv2”库使用命令“cv2.morphologyEx(I1, cv2.MORPH_OPEN, h, iterations=1)”来获取开运算输出。执行开运算的 Python 代码如图 6.23 所示，其仿真结果如图 6.24 所示。

# This program performs pepper noise removal using dilation
import cv2
import numpy as np
import matplotlib.pyplot as plt
l1= cv2.imread('pepper_noise.jpg');
h=np.array([[0., 1., 0.],[1., 1., 1.],[0., 1., 0.]],'uint8');# Structuring Element
Op=cv2.dilate(l1,h)
plt.subplot(1,3,1),plt.imshow(l1),plt.title('Input Noisy Image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,2),plt.imshow(h,cmap='gray'),plt.title('Kernel')
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(Op,cmap='binary'),
plt.title('Denoised Image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 6.15** 用于去除椒盐噪声的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_409_0.png)

**图 6.16** 图 6.15 中 Python 代码的输出

- 膨胀操作可用于去除前景中存在的黑点。

## **实验 6.6：使用“膨胀”去除椒盐噪声**

本实验涉及去除输入图像中存在的椒盐噪声。提供从输入图像中去除椒盐噪声的 Python 代码如图 6.15 所示，其相应输出如图 6.16 所示。

## **推论**

- 从图 6.16 可以观察到，膨胀操作去除了椒盐噪声。因此，可以优先选择膨胀操作来去除椒盐噪声。

## **实验 6.7：证明腐蚀和膨胀操作互为对偶**

本实验使用 Python 解释了腐蚀和膨胀操作互为对偶。“膨胀是腐蚀的对偶”，这意味着膨胀前景像素等同于腐蚀背景像素。类似地，“腐蚀是膨胀的对偶”，这意味着腐蚀前景像素等同于膨胀背景像素。

膨胀和腐蚀操作在集合补集和反射方面互为对偶，表示为

$(X \Theta B)^c = X^c \oplus \hat{B}$

或

$(X \oplus B)^c = X^c \Theta \hat{B}$

公式 (6.8) 和 (6.9) 表明腐蚀和膨胀是对偶的。然而，腐蚀不是膨胀的逆运算，反之亦然。

验证上述陈述的 Python 代码如图 6.17 所示，其仿真结果如图 6.18 所示。

```
# This Python code proofs dual of dilation and erosion
import cv2
import numpy as np
import matplotlib.pyplot as plt
l1= cv2.imread('Imag11.jpg');
h=np.zeros((3,3),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
Er=cv2.erode(l1,h,iterations = 1)# Erosion
Y1=cv2.bitwise_not(Er);# Complement of Erosion output
l1c=cv2.bitwise_not(l1);# Complement of input
h1=cv2.flip(h,-1);#reflection
Dl=cv2.dilate(l1c,h1,iterations = 1)# Dilation
plt.subplot(1,4,1),plt.imshow(l1),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,2),plt.imshow(h,cmap='gray'),plt.title('Kernel'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(Y1),plt.title('Erosion Output'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(Dl),plt.title('Dilation output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.17 腐蚀和膨胀对偶性的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_410_0.png)

图 6.18 腐蚀和膨胀的对偶性

# 推论

从本实验可以得出以下推论：

- 从图 6.17 可以观察到，“Er”是腐蚀输出，“Y1”表示腐蚀输出的补集，这类似于公式 (6.8) 的左边。
- 变量 “I1c” 是输入图像的补集，“h1” 表示结构元素的反射，“DI” 是膨胀的输出，这类似于公式 (6.8) 的右边。
- 从图 6.18 可以推断，腐蚀和膨胀操作的结果是相同的（即，它证实了腐蚀和膨胀操作的对偶性）。

**任务：** 验证腐蚀和膨胀的对偶性方程为 $(X \oplus B)^c = X^c \Theta \hat{B}$。

##### 6.4.5 闭运算

闭运算是形态学图像处理的另一个重要操作。闭运算（*）是先膨胀后腐蚀，其数学表达式为

$$X \bullet B = (X \oplus B) \ominus B$$

从公式 (6.13) 可以看出，首先执行膨胀操作，然后使用相同的结构元素执行腐蚀操作。闭运算是开运算的逆操作。闭运算填充了结构元素在图像背景中无法匹配的所有位置。

###### 实验 6.11：使用先膨胀后腐蚀执行“闭运算”

本实验讨论如何使用膨胀和腐蚀操作来执行闭运算。使用先膨胀后腐蚀执行闭运算的 Python 代码如图 6.25 所示，其对应的输出如图 6.26 所示。

```python
# This program performs the closing using dilation and erosion
import cv2
import numpy as np
import matplotlib.pyplot as plt
l1= cv2.imread('toolsbw.bmp');
h=np.zeros((11,11),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
E=cv2.dilate(l1,h);# Erosion
Op=cv2.erode(E,h);# Dilation
plt.subplot(1,3,1),plt.imshow(l1,cmap='gray'),plt.title('Input Image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,2),plt.imshow(h,cmap='gray'),plt.title('Kernel'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(Op,cmap='gray'),
plt.title('Closing Output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.25 “闭运算”的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_415_0.png)

图 6.26 仿真结果

### 推论

从本实验可以得出以下推论：

- 从图 6.25 可以看出，首先执行膨胀操作，然后对膨胀的结果图像执行腐蚀操作。
- 从图 6.26 可以确认，闭运算可用于填充物体内部的小间隙。

###### 实验 6.12：使用内置 Python 命令执行闭运算

在本实验中，使用内置的 Python 命令来执行闭运算。这里使用“cv2”库的内置命令“cv2.morphologyEx(I1, cv2.MORPH_CLOSE, h, iterations = 1)”来获取闭运算结果。执行闭运算的 Python 代码如图 6.27 所示，其仿真结果显示在图 6.28 中。

```python
# This program performs closing operation using built-in command
import cv2
import numpy as np
import matplotlib.pyplot as plt
I1= cv2.imread('toolsbw.bmp');
h=np.zeros((11,11),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
Op=cv2.morphologyEx(I1, cv2.MORPH_CLOSE,h, iterations=1)
plt.subplot(1,3,1),plt.imshow(I1,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),plt.imshow(h,cmap='gray'),
plt.title('Kernel'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),
plt.imshow(Op,cmap='gray'),plt.title('Closing Output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.27 “闭运算”的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_416_0.png)

图 6.28 仿真结果

### 推论

从本实验可以得出以下观察结果：

- 从图 6.27 可以看出，这里使用了“cv2”库的内置 Python 命令“cv2.morphologyEx”来计算闭运算。
- 从图 6.28 可以观察到，闭运算用白色填充了黑线和小部分区域。因此，闭运算可用于用白色填充小黑点或间隙。

##### 6.4.6 开运算与闭运算的对偶性

开运算和闭运算互为对偶。开运算和闭运算的对偶条件定义为

$(X \circ B)^c = X^c \bullet \hat{B}$ (6.14)

和

$(X \bullet B)^c = X^c \circ \hat{B}$ (6.15)

上述公式 (6.14) 和 (6.15) 表明，开运算可以通过闭运算来执行，反之亦然。

###### 实验 6.13：验证开运算与闭运算的对偶性

本实验使用 Python 验证开运算和闭运算的对偶性。验证开运算和闭运算对偶性的 Python 代码如图 6.29 所示，其仿真结果显示在图 6.30 中。

### 推论

从本实验可以得出以下推论：

- 从图 6.29 可以看出，“Op1”是开运算的输出，“Y1”表示开运算输出的补集，这类似于公式 (6.14) 的左边。
- 变量“I1c”是输入图像的补集，“h1”表示结构元素的反射，“Cl”是闭运算的输出，这类似于公式 (6.14) 的右边。
- 从图 6.30 可以推断，开运算和闭运算的结果是相同的，这证实了开运算和闭运算的对偶性。

**任务：** 验证开运算与闭运算的对偶方程为 $(X \bullet B)^c = X^c \circ \hat{B}$。

```python
# This python code proofs the dual of opening and closing
import cv2
import numpy as np
import matplotlib.pyplot as plt
l1= cv2.imread('toolsbw.bmp');
h=np.zeros((3,3),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
Op1=cv2.morphologyEx(l1, cv2.MORPH_OPEN,h, iterations=1)# Opening
Y1=cv2.bitwise_not(Op1);# Complement of Opening output
l1c=cv2.bitwise_not(l1);# Complement of input
h1=cv2.flip(h,-1);#reflection
Cl=cv2.morphologyEx(l1c, cv2.MORPH_CLOSE,h1, iterations=1)# Closing
plt.subplot(1,4,1),plt.imshow(l1),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,2),plt.imshow(h,cmap='gray'),plt.title('Kernel'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(Y1),plt.title('Opening Output'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(Cl),plt.title('Closing Output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.29 开运算与闭运算对偶性的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_418_0.png)

图 6.30 仿真结果

##### 6.4.7 开运算与闭运算的幂等性

根据*《剑桥词典》*，“幂等”一词的含义是“一个集合中的幂等元素在被自身相乘或操作时，其值不会改变”。开运算和闭运算的幂等性表示为

$((((X \circ B) \circ B) \circ B) \cdots \circ B) = X \circ B$ (6.16)

和

$((((X \bullet B) \bullet B) \bullet B) \cdots \bullet B) = X \bullet B$ (6.17)

上述公式 (6.16) 和 (6.17) 表明，在应用多次开运算或闭运算后，结果不会改变。

###### 实验 6.14：验证开运算的幂等性

本实验使用 Python 验证开运算的幂等性。验证上述任务的 Python 代码如图 6.31 所示，其仿真结果显示在图 6.32 中。

### 推论

从本实验可以得出以下推论：

- 从图 6.31 可以看出，使用相同的结构元素重复执行了四次开运算。
- 图 6.32 显示第一次、第二次、第三次和第四次开运算的结果是相同的。这表明开运算是幂等的。

任务：验证闭运算是幂等的。

```python
# This program performs idempotence of opening
import cv2
import numpy as np
import matplotlib.pyplot as plt
I1= cv2.imread('Openclose.jpg');
h=np.zeros((51,51),np.uint8)
for i in range(h.shape[0]):
    h[i,i]=1;
    h[i,h.shape[0]-(i+1)]=1
Op=cv2.morphologyEx(I1, cv2.MORPH_OPEN,h, iterations=1)
Op1=cv2.morphologyEx(Op, cv2.MORPH_OPEN,h, iterations=1)
Op2=cv2.morphologyEx(Op1, cv2.MORPH_OPEN,h, iterations=1)
Op3=cv2.morphologyEx(Op2, cv2.MORPH_OPEN,h, iterations=1)
plt.subplot(2,3,1),plt.imshow(I1,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,2),plt.imshow(h,cmap='gray'),
plt.title('Kernel'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,3),
plt.imshow(Op,cmap='gray'),plt.title('1st time Opening')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,4),plt.imshow(Op1,cmap='gray'),
plt.title('2nd time Opening'),plt.xticks([]),plt.yticks([])
plt.subplot(2,3,5),plt.imshow(Op2,cmap='gray'),plt.title('3rd time Opening')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),plt.imshow(Op,cmap='gray'),
plt.title('4th time Opening'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.31 验证开运算幂等性的 Python 代码

#### 6.5 击中-击不中变换

击中-击不中变换是一种形态学算法，可用于在图像中寻找特定的前景和背景像素模式，也可用于模板匹配。此处，使用两个结构元素来实现输入图像中的模板匹配。结构元素“B”充当模板，而“W – B”是模板“B”的背景。换句话说，“B”是模板的前景。“W”的尺寸始终大于“B”的尺寸。该变换本质上是输入图像与结构元素“B”的腐蚀结果，与输入图像的补集与结构元素“W – B”的腐蚀结果的交集。

击中-击不中变换的数学方程表示为

$X \circledast B = (X \ominus B) \cap (X^c \ominus (W - B))$ (6.18)

其中符号“$\circledast$”表示击中-击不中变换。

##### 实验 6.15：编写 Python 代码执行击中-击不中变换

本实验涉及使用 Python 计算击中-击不中变换。让我们考虑图 6.33 所示的二值图像和结构元素。

击中-击不中变换可用于获取模式（核）是否存在于输入图像中，并且它还通过计算击中-击不中变换输出中的白色像素数来给出图像中存在的模式数量。执行击中-击不中变换的 Python 代码如图 6.34 所示。从该图中，可以观察到“cv2.morphologyEx(a,cv2.MORPH_HITMISS,B1,B2,iterations=1)”命令提供了最终输出。“B1”是结构元素，“B2”是“B1”的补集。如果我们说 B1 是前景，那么 B2 将是背景，并且它由“B1”取补得到。执行图 6.34 中给出的 Python 代码后，获得的仿真结果如图 6.35 所示。从该图中，可以知道只有三个白色像素，这意味着在给定的输入图像中存在三个相似的模式（“B1”）。

### 推论

从本实验中可以观察到以下推论：

- 从图 6.35 中，可以观察到击中-击不中变换可用于模板匹配。
- 例如，在印刷电路板（PCB）中，任何缺失的电子元件都可以使用此变换来识别。

##### 实验 6.16：使用“腐蚀”操作实现方程 (6.18)

本实验使用腐蚀操作实现击中-击不中变换。执行此任务的 Python 代码如图 6.36 所示，其仿真结果如图 6.37 所示。

### 推论

- 从图 6.36 中，可以确认使用了腐蚀操作来计算击中-击不中变换。
- 从图 6.37 中，可以看出仿真结果与图 6.35 所示的仿真结果相当。

#### 6.6 顶帽变换

顶帽变换是数字图像处理中的一种形态学操作，用于提取给定输入图像中的小元素和细节。顶帽变换由某个核定义为输入图像与其开运算结果之差。顶帽变换的数学表示为

Top\_hat(X) = X - (X \circ B) \quad (6.19)

其中“X”是输入图像，“B”表示结构元素或核，“∘”表示开运算。

##### 实验 6.17：顶帽变换

计算顶帽变换的 Python 代码如图 6.38 所示，其仿真结果如图 6.39 所示。

### 推论

- 从图 6.39 中，可以观察到顶帽变换的输出包含图像的微小细节。也就是说，非常小的细节通过顶帽操作被增强并提取出来。
- 因此，当微小细节以亮像素形式存在于暗背景上时，它有助于观察输入的这些细节。

#### 6.7 黑帽变换

黑帽变换是数字图像处理中的一种形态学操作，用于提取给定输入图像中的小元素和细节。黑帽变换定义为某个核的闭运算结果与输入图像之差。它增强了亮背景中的暗目标对象。黑帽变换的数学表示为

> Black hat $(X) = (X \bullet B) - X$ (6.20)

其中“$X$”是输入图像，“$B$”表示结构元素或核，“$\bullet$”表示闭运算。

##### 实验 6.18：黑帽变换

计算黑帽变换的 Python 代码如图 6.40 所示，其仿真结果如图 6.41 所示。

### 推论

- 从图 6.41 中，可以观察到黑帽变换的输出包含图像的微小细节。也就是说，非常小的细节通过黑帽操作被增强并提取出来。
- 同样，很明显黑帽变换突出了白色背景上所有暗的对象。

#### 6.8 区域填充

区域填充是图像处理和计算机图形学中的一个重要操作。它是为图像中的感兴趣区域着色的过程。区域填充操作可分为基于多边形和基于像素的方法。基于多边形的方法也称为“有序边列表”、“扫描转换”或“光栅化”方法，适用于感兴趣区域的轮廓或边界以多边形形式给出的情况。在基于像素的技术中，对象的区域或边界通过勾勒其轮廓的边界像素或构成它的所有像素来描述。在这两种方法中，都必须计算对象的边界区域以进行区域填充。形态学操作可用于区域填充过程。使用膨胀操作的区域填充过程在数学上表示为

$Y_k = (Y_{k-1} \oplus B) \cap A^c \text{ for } k = 1, 2, 3, \dots$

其中 $Y_0$ 是初始图像，除种子点外所有元素均为零。种子点必须在感兴趣区域内设置为“1”。“$B$”是结构元素，$A^c$ 是要进行区域填充的输入图像的补集。区域填充算法从边界内的一个种子点开始，目标是通过迭代用 1 填充整个区域。从方程 (6.21) 中，可以观察到区域填充过程包含膨胀、补集和交集运算。有两种方式可以终止算法：第一种

#### 6.9 细化

细化是一种形态学操作，用于减少物体的前景区域。这种减少可以通过获取区域的骨架来实现。骨架化是从图像中提取物体骨架的过程。在此操作中，它会逐层迭代地移除前景像素，直到骨架的厚度为一个像素宽度。同时，它在移除大部分前景像素的同时，保留了实际形状的拓扑结构。目前有许多方法可以实现细化操作，例如：(1) 张-苏快速并行细化算法，(2) Canny边缘检测器中的非极大值抑制，(3) 郭和霍尔的两子迭代并行细化方法，以及 (4) 使用形态学操作的迭代方法。

细化操作类似于腐蚀或开运算操作，也可以通过击中-击不中变换来执行。细化操作可以通过使用腐蚀和开运算来实现，其公式如下：

$S_i(X) = (X_{i-1} \Theta B) - ((X_{i-1} \Theta B) \circ B)$ (6.22)

$X \otimes B = \bigcup_{i=0}^{N} S_i(X)$ (6.23)

其中 $X_0$ 是输入的二值图像，$B$ 是结构元素，$X_i = X_{i-1} \Theta B$，$\otimes$ 表示细化操作。$S_i$ 是腐蚀和开运算操作的子集结果。这里的“$i$”表示腐蚀的迭代次数。$N$ 是在 $X_i$ 腐蚀为空集之前的最后一个迭代步骤，这是一个停止准则。

细化操作也可以通过使用击中-击不中变换来实现，其数学表达式为：

$X \otimes B = X - (X \circledast B)$ (6.24)

其中 $\otimes$ 表示输入二值图像 X 的击中-击不中变换输出，B 是结构元素的集合，表示为 B = {B₁, B₂, ..., Bₙ}。通常，Bᵢ 是 Bᵢ₋₁ 的旋转版本。这里，使用一系列结构元素是为了产生对称的结果，并且此操作通常以迭代方式进行，直到不再发生变化为止。

##### 实验 6.20：使用腐蚀和开运算实现细化操作

本实验讨论了使用迭代腐蚀和开运算来实现细化操作。执行此任务的 Python 代码如图 6.44 所示，其仿真结果显示在图 6.45 中。

### 推论

从本实验可以得出以下推论：

- 从图 6.44 可以看出，腐蚀和开运算被重复使用，停止条件是腐蚀输出中非零像素的计数等于零。
- 从图 6.45 可以推断，细化输出图像显示线段的宽度几乎为 1。

```python
# This program performs Thinning
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread('Skeletonization.bmp') # Input image
I = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY) #RGB to Gray
I=cv2.bitwise_not(I)
I1 = I.copy()
B = cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(3,3))
# Create an empty output image to hold values
thin_out = np.zeros(I.shape,dtype='uint8')
# Loop until erosion leads to an empty set
while (cv2.countNonZero(I1)!=0):
    E = cv2.erode(I1,B); # Erosion
    Op = cv2.morphologyEx(E,cv2.MORPH_OPEN,B) # # Opening on eroded image
    S = E - Op; # Subtract Erode and Opening out
    thin_out = cv2.bitwise_or(S,thin_out); # Union of all previous sets
    I1 = E.copy(); # Set the eroded image for next iteration
plt.subplot(1,2,1),plt.imshow(I,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(thin_out,cmap='gray'),
plt.title('Thinning output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.44 执行“细化”的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_429_0.png)

图 6.45 细化输出

```python
# This program performs Thickening
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("Skeleton.jpg") # Input image
B = cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(3,3))
thick_out = cv2.dilate(I,B,iterations = 3); # Dilation
plt.subplot(1,2,1),plt.imshow(I,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(thick_out,cmap='gray'),
plt.title('Thickening output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.46 执行“加粗”的 Python 代码

#### 6.10 加粗

加粗是细化操作的对偶操作，用于增加骨架或细化图像的宽度。加粗操作“⊙”的数学表达式如下：

$$A \odot B = \bigcup_{i=0}^{N} (A_i \oplus B)$$

其中“⊕”表示膨胀操作，“⊙”表示加粗操作，$N$ 是膨胀操作的迭代次数。$A$ 是要加粗的骨架输入图像。

##### 实验 6.21：编写 Python 代码执行加粗操作

本实验涉及使用 Python 对骨架图像执行加粗操作。执行此任务的 Python 代码如图 6.46 所示，其仿真结果显示在图 6.47 中。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_430_0.png)

**图 6.47** 加粗输出

### 推论

从本实验可以得出以下推论：

- 从图 6.46 可以观察到，骨架图像 (I) 使用结构元素 (B) 重复进行膨胀操作。也就是说，迭代次数被选择为 3。迭代次数的增加会增加输出图像的厚度。
- 从图 6.47 可以确认，输出图像是加粗的，而输入图像是骨架。

#### 6.11 灰度图像上的形态学操作

形态学操作，如膨胀、腐蚀、开运算和闭运算，可以应用于灰度图像。二值形态学操作可以使用最小值和最大值操作扩展到灰度图像。本节讨论如何在灰度图像上应用形态学操作。

##### 6.11.1 膨胀

灰度图像上的灰度膨胀操作涉及为图像中的每个像素分配对应于结构元素的邻域像素的最大值。灰度图像上的膨胀操作在数学上表示为：

$(X \oplus B)(m,n) = \max \left\{ X(m-s, n-y) + B(x,y) \mid (m-s), (n-y) \in W_X; (x,y) \in W_B \right\}$

其中 $X$ 是输入的灰度图像，$B$ 是结构元素，$W_X$ 和 $W_B$ 分别是邻域大小和结构元素的大小。

膨胀输出取决于结构元素的值。如果结构元素的所有值均为正，则膨胀输出会更亮。结构元素的大小在减少或消除输入图像中存在的暗细节方面起着主要作用。

###### 实验 6.22：对灰度图像执行膨胀操作

本实验探讨膨胀操作对灰度图像的影响。对灰度图像执行膨胀操作的 Python 代码如图 6.48 所示，其仿真结果显示在图 6.49 中。

```python
# Grayscale dilation
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("Fence2.jpg") # Input image
I = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY) #RGB to Gray
I1=255-I
B=cv2.getStructuringElement(cv2.MORPH_CROSS,(55,55))
y=cv2.dilate(I, B, iterations = 1);
y1=cv2.dilate(I1, B, iterations = 1);
plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),plt.title('Input Image-1'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,2),plt.imshow(y,cmap='gray'),plt.title('Dilation Output-1'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,3),plt.imshow(I1,cmap='gray'),plt.title('Input Image-2')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(y1,cmap='gray'),
plt.title('Dilation Output-2'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.48 执行“膨胀”操作的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_431_0.png)

图 6.49 膨胀输出

### 推断

- 从图 6.49 可以推断，膨胀操作减少了暗像素的宽度，增加了亮像素的宽度。

**任务：** 将图 6.48 所示 Python 代码中的 `iterations` 值更改为 2。对观察到的结果进行评论。

##### 6.11.2 腐蚀

对灰度图像的灰度腐蚀操作可以通过为图像中的每个像素分配结构元素邻域上获得的最小值来执行。灰度图像上的灰度腐蚀操作在数学上表示为

$$(X \ominus B)(m, n) = \min \left\{ X(m-s, n-y) + B(x, y) \mid (m-s), (n-y) \in W_X ; (x, y) \in W_B \right\} \quad (6.27)$$

其中 $X$ 是输入的灰度图像，$B$ 是结构元素，$W_X$ 和 $W_B$ 分别是邻域大小和结构元素的大小。灰度腐蚀也可以通过最大值操作来执行。然而，上述方程可以修改为

$$(X \ominus B)(m, n) = \max \left\{ X(m-s, n-y) - B(x, y) \mid (m-s), (n-y) \in W_X ; (x, y) \in W_B \right\} \quad (6.28)$$

腐蚀输出取决于结构元素的值。如果结构元素的所有值均为正，则腐蚀输出会更暗。结构元素的大小在减少或消除输入图像中存在的较亮细节方面起着主要作用。

###### 实验 6.23：对灰度图像执行腐蚀操作

本实验探讨腐蚀操作对灰度图像的影响。对灰度图像执行腐蚀操作的 Python 代码如图 6.50 所示，其仿真结果显示在图 6.51 中。

### 推断

- 从图 6.51 可以推断，腐蚀操作减少了亮像素的宽度，增加了暗像素的宽度。

**任务：** 将图 6.50 所示 Python 代码中的 `iterations` 值更改为 2。对观察到的结果进行评论。

```python
# Grayscale erosion
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("Fence2.jpg") # Input image
I = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY) #RGB to Gray
I1=255-I
B=cv2.getStructuringElement(cv2.MORPH_CROSS,(55,55))
y=cv2.erode(I, B, iterations = 2);
y1=cv2.erode(I1, B, iterations = 2);
plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),plt.title('Input Image-1'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,2),plt.imshow(y,cmap='gray'),plt.title('Erosion Output-1')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),plt.imshow(I1,cmap='gray'),plt.title('Input Image-2')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(y1,cmap='gray'),
plt.title('Erosion Output-1'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.50 执行“腐蚀”操作的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_433_0.png)

图 6.51 腐蚀输出

##### 6.11.3 开运算

图像的灰度开运算可以通过先进行灰度腐蚀操作，然后进行灰度膨胀操作来执行。开运算的输出值是结构元素定义的周围邻域像素中图像最小值的最大值。
开运算在数学上可以表示为

$(X \Theta B)(m, n) = \min \left\{ \begin{array}{l} X(m-s, n-y) + B(x, y) | \ (m-s), (n-y) \in W_X ; (x, y) \in W_B \end{array} \right\}$ (6.29)

$(X \circ B)(m, n) = \max \left\{ \begin{array}{l} (X \Theta B) \left[ (m-s, n-y) \right] + B(x, y) | \ (m-s), (n-y) \in W_X ; (x, y) \in W_B \end{array} \right\}$ (6.30)

从上述方程可以推断，首先执行腐蚀操作，然后执行膨胀操作。

###### 实验 6.24：灰度开运算的实现

本实验的目的是使用 Python 实现灰度开运算。对灰度图像执行开运算的 Python 代码如图 6.52 所示，其相应的仿真输出如图 6.53 所示。

### 推断

从本实验可以得出以下推断：

- 从图 6.52 可以推断，使用命令“`cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)`”来获得开运算输出，该命令从“`cv2`”库导入。结构元素被选为直径为 155 的圆形。
- 图 6.52 中给出的 Python 代码的输出如图 6.53 所示。从该图可以观察到，形态学操作已经打开了图像的背景。

**任务：** 在图 6.52 给出的 Python 代码中，将结构元素替换为矩形和十字形，而不是椭圆。对观察到的输出进行评论。

```python
# Grayscale Opening
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("tools.jpg") # Input image
I = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY) #RGB to Gray
B=cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(155,155))
y=cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)
plt.subplot(1,2,1),plt.imshow(I,cmap='gray'),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),plt.imshow(y,cmap='gray'),plt.title('Opening Output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.52 执行“开运算”操作的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_434_0.png)

图 6.53 开运算输出

##### 6.11.4 闭运算

图像的灰度闭运算可以通过先进行灰度膨胀操作，然后进行灰度腐蚀操作来执行。闭运算的输出值是结构元素定义的周围邻域像素中图像最大值的最小值。

闭运算在数学上可以表示为

$(X \oplus B)(m, n) = \max \left\{ \begin{array}{l} X(m-s, n-y) + B(x, y) | \ (m-s), (n-y) \in W_X; (x, y) \in W_B \end{array} \right\}$ (6.31)

$(X \bullet B)(m, n) = \min \left\{ \begin{array}{l} (X \oplus B)\left[(m-s, n-y)\right] + B(x, y) | \ (m-s), (n-y) \in W_X; (x, y) \in W_B \end{array} \right\}$ (6.32)

从上述方程可以推断，首先执行膨胀操作，然后执行腐蚀操作。

###### 实验 6.25：灰度“闭运算”操作的实现

本实验的目的是使用 Python 实现灰度闭运算。对灰度图像执行闭运算的 Python 代码如图 6.54 所示，其相应的仿真输出如图 6.55 所示。

### 推断

从本实验可以得出以下推断：

- 从图 6.54 可以推断，使用命令“`cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)`”来获得闭运算输出，该命令从“`cv2`”库导入。结构元素被选为直径为 155 的圆形。
- 图 6.54 中给出的 Python 代码的输出如图 6.55 所示。从该图可以观察到，前景物体趋向于与图像的背景合并。

```python
# Grayscale closing
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("tools.jpg") # Input image
I = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY) #RGB to Gray
B=cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(155,155))
y=cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)
plt.subplot(1,2,1),plt.imshow(I,cmap='gray'),plt.title('Input Image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),plt.imshow(y,cmap='gray'),plt.title('Closing Output'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.54 执行“闭运算”操作的 Python 代码

##### 6.11.5 形态学平滑

开运算后接闭运算可实现形态学平滑。此操作能同时去除图像中的亮粒子和暗粒子。形态学平滑的数学表达式为：

形态学平滑 = ((X ∘ B) • B) (6.33)

其中 X 是输入图像，B 代表结构元素。

图像的腐蚀与膨胀的平均值等效于形态学平滑，这也被称为“动态平滑”。动态平滑的数学表达式为：

动态平滑 = 1/2 {(X ⊕ B) + (X ⊖ B)} (6.34)

纹理平滑可通过开运算和闭运算的平均值获得，其数学表达式为：

纹理平滑 = 1/2 {(X ∘ B) + (X • B)} (6.35)

**实验 6.26：形态学平滑操作**

本实验讨论使用形态学操作对灰度图像进行平滑处理。执行上述任务的 Python 代码如图 6.56 所示，其对应的输出结果如图 6.57 所示。

```python
# Gray scale Smoothing
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread("cropped.jpg",0) # Input image
B=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
# Opening followed by closing
y11=cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)
y1=cv2.morphologyEx(y11, cv2.MORPH_CLOSE,B, iterations=1)
# Averaging erosion and dilation
y21=cv2.dilate(I, B, iterations = 1);
y22=cv2.erode(I, B, iterations = 1);
y2=np.add(y21,y22)/2
# Averaging Opening and Closing (texture smoothing)
y31=cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)
y32=cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)
y3=np.add(y31,y32)/2
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),plt.imshow(y1,cmap='gray'),
plt.title('Opening followed by Closing'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(y2,cmap='gray'),plt.title('Avg. of Dilation & Erosion')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(y3,cmap='gray'),
plt.title('Avg. of Opening & Closing'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 6.56** 执行平滑操作的 Python 代码

**图 6.57** 各种平滑结果

### 推断

从本实验可以得出以下推断：

-   从图 6.56 可以推断，读取了一张灰度图像，并使用 3 × 3 的方形核作为结构元素，执行了开运算后接闭运算。输出图像显示在图 6.57（第二列）。从该图可以明显看出，此过程模糊了边缘细节，看起来像是原始输入图像的平滑版本。
-   从图 6.56 可以观察到，计算了输入图像的膨胀和腐蚀，并将这两个结果的平均值显示在图 6.57（第三列）。该图显示，感兴趣区域的内部变得平滑，而感兴趣区域的边界线则以黑白线条突出显示。
-   纹理平滑操作的 Python 代码如图 6.56 所示，其中对输入图像执行了开运算和闭运算，然后将这些结果的平均值显示在图 6.57。该图显示了感兴趣区域非常细的边缘线。

**任务：** 读取一张灰度图像并为其添加椒盐噪声。重复图 6.56 中 Python 代码所遵循的步骤。对观察到的结果进行评论。

##### 6.11.6 形态学边缘检测

基本形态学操作可用于区分平滑的“斜坡”边缘和波纹状的“纹理”边缘。Lee 边缘检测器有三种变体：(1) 动态 Lee 边缘检测器，(2) 纹理 Lee 边缘检测器，和 (3) 斜坡 Lee 边缘检测器。

###### 动态 Lee 边缘检测器

它是一种边缘检测器，其输出类似于线性拉普拉斯滤波器的结果。该检测器的数学表达式为：

动态 Lee $(X) = \min\left(\rho_B^+, \rho_B^-\right)$ (6.36)

其中 $\rho_B^+ = X \oplus B - X$ 且 $\rho_B^- = X - (X \ominus B)$。动态 Lee 边缘检测器使用膨胀和腐蚀操作来计算其结果。

###### 纹理 Lee 边缘检测器

纹理 Lee 边缘检测器用于检测图像中的纹理边缘，其数学定义为：

纹理 Lee $(X) = \min\left\{(X \circ B), (X \bullet B)\right\}$ (6.37)

上述方程表明，纹理 Lee 边缘检测器使用开运算和闭运算来计算纹理边缘。

###### 斜坡 Lee 边缘检测器

斜坡 Lee 边缘检测器使用膨胀、腐蚀、开运算和闭运算来计算其边缘分量，其定义为：

斜坡 Lee $(X) = \min(\{(X \oplus B) - (X \circ B)\}, \{(X \bullet B) - (X \Theta B)\})$ (6.38)

**实验 6.27：形态学边缘检测的实现**

本实验涉及使用 Python 实现形态学边缘检测。执行形态学边缘检测计算的 Python 代码如图 6.58 所示，其对应的仿真输出如图 6.59 所示。

```python
# Grayscale Edge detection
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread("cropped.jpg",0) # Input image
B=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
# Dynamic Lee edge detector
y11=cv2.dilate(I, B, iterations = 1);
y12=cv2.erode(I, B, iterations = 1);
y1=np.minimum((y11-I),(I-y12))
# Texture Lee Edge detector
y21=cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)
y22=cv2.morphologyEx(y11, cv2.MORPH_OPEN,B, iterations=1)
y2=np.minimum((y21-I),(y22-I))
# Ramp Lee edge detector
y3=np.minimum((y11-y21),(y22-y12))
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),plt.title('Input Image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),plt.imshow(y1,cmap='gray'),
plt.title('Dynamic Lee'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),
plt.imshow(y2,cmap='gray'),plt.title('Texture Lee'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(y3,cmap='gray'),plt.title('Ramp Lee'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 6.58** 执行不同 Lee 边缘检测器的 Python 代码

**图 6.59** 各种边缘检测输出

### 推断

从本实验可以得出以下推断：

-   从图 6.58 可以确认，实现了公式 (6.36)–(6.38) 以获得灰度图像的形态学边缘检测。
-   图 6.59 显示了输入图像和三种不同的 Lee 边缘检测器输出。该图清晰地区分了这三种边缘检测器的差异：即，动态 Lee 边缘检测器输出包含边缘和纹理细节；纹理 Lee 边缘检测器输出仅包含纹理细节，而斜坡 Lee 边缘检测器包含线边缘和 Lee 纹理边缘。

**任务：** 将图 6.58 中 Python 代码的输入图像更改为“squares.tif”，并对观察到的结果进行评论。

##### 6.11.7 形态学操作的二阶导数

本节讨论形态学二阶导数。它可以通过从原始图像中减去平滑后的图像来实现。对于形态学处理中的各种平滑操作，有三种类型的二阶导数形态学操作。

###### 动态边缘梯度 (DYG)

动态边缘梯度 (DYG) 的数学表达式定义为：

$$DYG(X) = X - DYT(X)$$

其中 DYT(X) 表示图像 X 的动态平滑。此函数将隔离输入图像中的所有边缘。

###### 纹理边缘梯度 (TEG)

纹理边缘梯度将仅隔离非斜坡边缘，而不是所有边缘。纹理边缘梯度的数学表达式为：

$$TEG(X) = X - TET(X)$$

其中 TET(X) 表示图像 X 的纹理平滑。

###### 斜坡边缘梯度（RAG）

图像的斜坡边缘梯度是通过动态边缘梯度与纹理边缘梯度之差计算得出的，这将仅保留斜坡边缘，并排除纹理边缘和噪声。斜坡边缘梯度的数学表达式为

$$RAG(X) = DYG(X) - TEG(X) \quad (6.41)$$

其中 DYG(X) 和 TEG(X) 分别表示图像 X 的动态边缘梯度和纹理边缘梯度。

###### 实验 6.28：二阶导数边缘检测器的实现

本实验涉及使用 Python 实现形态学边缘检测器的二阶导数。执行此任务的 Python 代码如图 6.60 所示，其仿真结果如图 6.61 所示。

## 推论

从本实验中，可以得出以下推论：

```python
# 二阶导数边缘检测器
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread("squares.tif",0) # 输入图像
B=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
# 平均腐蚀和膨胀（动态平滑）
y21=cv2.dilate(I, B, iterations = 1);
y22=cv2.erode(I, B, iterations = 1);
DYT=np.add(y21,y22)/2
DYG = I - DYT; # 动态梯度
# 平均开运算和闭运算（纹理平滑）
y31=cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)
y32=cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)
TET=np.add(y31,y32)/2
TEG = I - TET;# 纹理梯度
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),plt.title('输入图像')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),plt.imshow(DYG,cmap='gray'),
plt.title('动态梯度'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),
plt.imshow(TEG,cmap='gray'),plt.title('纹理梯度'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow((DYG-TEG),cmap='gray'),plt.title('斜坡梯度')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```
图 6.60 执行二阶导数边缘检测器的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_442_0.png)

**图 6.61** 各种二阶导数边缘检测器的输出

- 图 6.60 展示了在 Python 平台上实现公式 (6.39)–(6.41) 的代码。
- 图 6.61 描绘了二阶导数边缘检测的输出。斜坡梯度输出仅包含斜坡边缘，噪声和纹理边缘被舍弃。

##### 6.11.8 形态学梯度

图像中高灰度值差异定义了感兴趣区域或物体的边界或边缘。可以通过梯度运算来增强边缘。使用形态学运算进行的边缘增强称为形态学梯度。基本的形态学梯度计算可以通过取膨胀和腐蚀输出之差来实现。这种方法突出了图像中灰度级的急剧过渡。输出取决于结构元素的选择。使用 Sobel、Prewitt 和形态学梯度获得的梯度之间的基本区别在于，由于对称结构元素，结果往往较少依赖于边缘方向性。

基本形态学梯度也称为“Beucher 梯度”，它被定义为同一结构元素的膨胀和腐蚀输出的算术差。形态学梯度（$\rho$）的数学表达式为

$$\rho_B(X) = (X \oplus B) - (X \ominus B)$$

其中 $B$ 表示结构元素，$X$ 表示输入图像。

###### 实验 6.29：基本形态学梯度计算

本实验的目的是使用 Python 获得形态学梯度。计算形态学梯度的 Python 代码如图 6.62 所示，其相应的仿真结果如图 6.63 所示。

### 推论

从本实验中可以观察到以下推论：

```python
# 形态学梯度
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("squares.tif",0) # 输入图像
B=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
D=cv2.dilate(I, B, iterations = 1); # 膨胀操作
E=cv2.erode(I, B, iterations = 1); # 腐蚀操作
G=D-E;# 差值
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),
plt.title('输入图像'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),
plt.imshow(D,cmap='gray'),plt.title('膨胀'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(E,cmap='gray'),plt.title('腐蚀')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(G,cmap='gray'),
plt.title('形态学梯度'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```
图 6.62 执行形态学梯度的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_443_0.png)

图 6.63 形态学梯度的结果

- 图 6.62 显示了对输入图像执行膨胀和腐蚀操作，这些结果的差值给出了图像梯度输出。
- 图 6.63 显示形态学梯度给出了由结构元素定义的邻域内灰度强度的最大变化，而不是局部斜率。

###### 实验 6.30：形态学梯度变体

本实验讨论了使用形态学梯度的纹理梯度和平滑边缘梯度。图像中纹理或噪声分量的形态学梯度由下式给出

纹理梯度(TEG)(X) = (X • B) - (X ◦ B) (6.43)

图像中平滑边缘的形态学梯度定义为

斜坡边缘$(X) = \rho_B(X) - \text{TEG}(X)$
$= \{(X \oplus B) - (X \ominus B)\} - \{(X \bullet B) - (X \circ B)\}$ (6.44)

实现公式 (6.43) 和 (6.44) 的 Python 代码如图 6.64 所示，其相应的输出如图 6.65 所示。

```python
# 形态学梯度（纹理和斜坡边缘）
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("cropped.jpg",0) # 输入图像
B=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
D=cv2.dilate(I, B, iterations = 1);
E=cv2.erode(I, B, iterations = 1);
G=D-E; # 形态学梯度
O=cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)
C=cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)
TEG=C-O;# 纹理梯度
RAG=(D-E)-TEG;# 斜坡或平滑边缘梯度
plt.figure(figsize=(10,8)),plt.subplot(1,3,1),plt.imshow(I,cmap='gray'),
plt.title('输入图像'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),
plt.imshow(TEG,cmap='gray'),plt.title('纹理梯度'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,3),plt.imshow(RAG,cmap='gray'),plt.title('斜坡边缘梯度')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```
图 6.64 执行纹理和斜坡边缘梯度的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_444_0.png)

图 6.65 纹理和斜坡边缘梯度的仿真结果

## 推论

从本实验中可以得出以下推论：

- 从图 6.64 可以观察到，膨胀、腐蚀、开运算和闭运算被用于获得纹理和斜坡边缘梯度。
- 图 6.65 显示纹理边缘梯度仅保留纹理边缘，而斜坡边缘梯度仅保留强、平滑的边缘区域。

##### 6.11.9 边界提取

本节讨论使用基本形态学运算提取感兴趣区域的边界。这里，膨胀和腐蚀运算用于提取物体或感兴趣区域的边界。

###### 内部边界提取

物体的内部边界是通过腐蚀运算获得的，也称为内部梯度或腐蚀半梯度。物体内部梯度的数学表达式为

内部梯度 $(\rho_B^-)(X) = X - \{X \Theta B\}$ (6.45)

其中 $B$ 是结构元素，$X$ 是输入图像。内部梯度是通过取输入图像与其腐蚀版本之差获得的。内部梯度使物体的内部边界比其背景更亮，而物体的外部边界比物体本身更暗。

###### 外部边界提取

物体的外部边界可以通过使用膨胀运算获得，称为外部梯度或膨胀半梯度。它可以通过取输入图像的膨胀版本与原始输入图像之差来获得。物体外部梯度的数学表达式为

外部梯度 $(\rho_B^+)(X) = \{X \oplus B\} - X$ (6.46)

外部梯度使物体的内部边界比其背景更暗，而物体的外部边界比其背景更亮。

###### 实验 6.31：物体的边界提取

本实验的目的是使用腐蚀和膨胀运算获得物体的内部和外部边界。提取物体内部和外部边界的 Python 代码如图 6.66 所示，其仿真结果如图 6.67 所示。

### 推论

## 边界提取

```python
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("squares.tif",0) # Input image
B=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
D=cv2.dilate(I, B, iterations = 1);
E=cv2.erode(I, B, iterations = 1);
IG=I-E; # Internal gradients
EG=D-I; # External gradients
plt.figure(figsize=(10,8)),plt.subplot(1,3,1),plt.imshow(I,cmap='gray'),
plt.title('Input Image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,3,2),
plt.imshow(IG,cmap='gray'),plt.title('Internal Gradient'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,3),plt.imshow(EG,cmap='gray'),plt.title('External Gradient')
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.66 执行边界提取的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_446_0.png)

图 6.67 边界提取的仿真结果

- 从图 6.66 可以推断出，获得了输入图像的膨胀和腐蚀结果，以及输入图像与其膨胀/腐蚀版本之间的差异。
- 图 6.67 描绘了内部梯度正方形的尺寸略小于外部梯度正方形的输出尺寸。

##### 6.11.10 厚梯度

当结构元素的尺寸大于 1 时，形态学梯度被称为厚梯度。图像的厚梯度通过膨胀和腐蚀运算计算，其表达式为

厚梯度 ($X_{nB}$) = $\{X \oplus nB\} - \{X \ominus nB\}$ (6.47)

其中 "n" 表示结构元素的尺寸。厚梯度给出了函数在尺寸为 "n" 的邻域内的最大变化量。如果物体之间的过渡是平滑的，则优先使用厚梯度。

###### 实验 6.32：厚梯度的计算

本实验涉及使用 Python 计算厚梯度。执行物体厚梯度计算的 Python 代码如图 6.68 所示，其相应的仿真输出如图 6.69 所示。

### 推断

从本实验中可以观察到以下推断：

- 图 6.68 显示，结构元素的尺寸选择为 3 × 3、5 × 5 和 7 × 7，使用矩形核。执行了膨胀和腐蚀运算。通过取膨胀和腐蚀结果之间的差异获得厚梯度。
- 从图 6.69 可以观察到，随着结构元素尺寸的增加，梯度的厚度也随之增加。

```python
# Thick Gradients
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("squares.tif",0) # Input image
B1=cv2.getStructuringElement(cv2.MORPH_RECT,(3,3))
B2=cv2.getStructuringElement(cv2.MORPH_RECT,(5,5))
B3=cv2.getStructuringElement(cv2.MORPH_RECT,(7,7))
D1=cv2.dilate(I, B1, iterations = 1);
E1=cv2.erode(I, B1, iterations = 1);
TG1=D1-E1; # Thick gradients
D2=cv2.dilate(I, B2, iterations = 1);
E2=cv2.erode(I, B2, iterations = 1);
TG2=D2-E2; # Thick gradients
D3=cv2.dilate(I, B3, iterations = 1);
E3=cv2.erode(I, B3, iterations = 1);
TG3=D3-E3; # Thick gradients
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),plt.title('Input Image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),plt.imshow(TG1,cmap='gray'),
plt.title('Thick Gradient (3 x 3)'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),
plt.imshow(TG2,cmap='gray'),plt.title('Thick Gradient (5 x 5)'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,4),plt.imshow(TG3,cmap='gray'),plt.title('Thick Gradient (7 x 7)'),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.68 执行边界提取的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_448_0.png)

图 6.69 边界提取的仿真结果

##### 6.11.11 方向梯度

方向梯度的定义是将各向同性结构元素替换为特定方向 (α) 上的线段 (L)（水平、垂直和对角线）。方向梯度的数学表达式写为

方向梯度($\rho_{L\alpha}$)(X) = {X ⊕ Lα} - {X ⊖ Lα} (6.48)

其中 "Lα" 是方向线段结构元素。

###### 实验 6.33：方向梯度提取

本实验讨论使用 Python 计算方向梯度。使用不同方向的线段作为结构元素。执行方向梯度计算任务的 Python 代码如图 6.70 所示，其仿真结果如图 6.71 所示。

### 推断

从本实验中可以观察到以下推断：

- 从图 6.70 可以观察到，生成了不同的方向结构元素，如水平、垂直和对角线，然后这些结构元素用于膨胀和腐蚀运算，以计算给定输入图像的方向梯度。
- 图 6.71 显示了给定输入图像的方向梯度输出。

##### 6.11.12 顶帽变换

顶帽是一种形态学运算；它增强图像细节，如图像中细小、尖锐和正向的变化。形态学顶帽可以定义为原始图像与其开运算之间的算术差，或者闭运算与原始图像之间的算术差。因此，它分为白顶帽和黑顶帽。

```python
# Directional Gradients
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread("Resolution_Chart.tiff",0) # Input image
B1=np.array([[0, 0, 0],[1, 1, 1],[0, 0, 0]],'uint8');
B2=np.array([[0, 1, 0],[0, 1, 0],[0, 1, 0]],'uint8');
B3=np.array([[1, 0, 0],[0, 1, 0],[0, 0, 1]],'uint8');
B4=np.array([[0, 0, 1],[0, 1, 0],[1, 0, 0]],'uint8');
D1=cv2.dilate(I, B1, iterations = 1);
E1=cv2.erode(I, B1, iterations = 1);
DG1=D1-E1; # Horizontal gradients
D2=cv2.dilate(I, B2, iterations = 1);
E2=cv2.erode(I, B2, iterations = 1);
DG2=D2-E2; # Vertical gradients
D3=cv2.dilate(I, B3, iterations = 1);
E3=cv2.erode(I, B3, iterations = 1);
DG3=D3-E3; # Diagonal-1 gradients
D4=cv2.dilate(I, B4, iterations = 1);
E4=cv2.erode(I, B4, iterations = 1);
DG4=D4-E4; # Diagonal-2 gradients
plt.figure(figsize=(12,6)),plt.subplot(2,5,6),plt.imshow(I,cmap='gray'),plt.title('Input Image'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,5,2),plt.imshow(B1,cmap='gray'),
plt.title('Horizontal (SE)'),plt.xticks([]),plt.yticks([]),plt.subplot(2,5,3),
plt.imshow(B2,cmap='gray'),plt.title('Vertical (SE)'),plt.xticks([]),plt.yticks([])
plt.subplot(2,5,4),plt.imshow(B3,cmap='gray'),plt.title('Diagonal-1 (SE)'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,5,5),plt.imshow(B4,cmap='gray'),
plt.title('Diagonal-2 (SE)'),plt.xticks([]),plt.yticks([]),plt.subplot(2,5,7),
plt.imshow(DG1,cmap='gray'),plt.title('DG (Horizontal)'),plt.xticks([]),plt.yticks([]),
plt.subplot(2,5,8),plt.imshow(DG2,cmap='gray'),plt.title('DG (Vertical)'),
plt.xticks([]),plt.yticks([]),plt.subplot(2,5,9),plt.imshow(DG3,cmap='gray'),
plt.title('DG (Diagonal-1)'),plt.xticks([]),plt.yticks([]),plt.subplot(2,5,10),
plt.imshow(DG4,cmap='gray'),plt.title('DG (Diagonal-2)'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.70 执行方向梯度的 Python 代码

白顶帽 (WTH) 也称为开运算顶帽，其数学表达式为

$$WTH(X) = X - (X \circ B)$$

白顶帽变换用于提取图像中的峰值。

黑顶帽 (BTH) 可以定义为闭运算与原始图像之间的算术差，其数学表达式为

$$BTH(X) = (X \bullet B) - X$$

6.11 灰度图像上的形态学运算

431

![](img/f88e6a966edb922bd0b2ae87662c6c4b_450_0.png)

```python
# Top Hat Transform
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("Resolution_Chart.tiff",0) # Input image
B=cv2.getStructuringElement(cv2.MORPH_RECT,(5,5))
O=cv2.morphologyEx(I, cv2.MORPH_OPEN,B, iterations=1)
C=cv2.morphologyEx(I, cv2.MORPH_CLOSE,B, iterations=1)
WTH=I-O;# White Top Hat transform
BTH=C-I;# Black Top Hat Transform
diff=BTH-WTH
plt.figure(figsize=(10,8)),plt.subplot(1,4,1),plt.imshow(I,cmap='gray'),
plt.title('Input Image'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),
plt.imshow(WTH,cmap='gray'),plt.title('White Top Hat'),plt.xticks([]),plt.yticks([])
plt.subplot(1,4,3),plt.imshow(BTH,cmap='gray'),plt.title('Black Top Hat')
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,4),plt.imshow(diff,cmap='gray'),
plt.title('Difference'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 6.72 执行顶帽变换的 Python 代码

黑顶帽变换用于提取图像中的谷值。

###### 实验 6.34：顶帽变换的实现

本实验的目的是使用 Python 执行顶帽变换。本实验研究白顶帽和黑顶帽变换之间的差异。执行灰度图像顶帽变换计算的 Python 代码如图 6.72 所示，其相应的输出如图 6.73 所示。

## 推论

从本实验中可以得出以下推论：

-   从图6.72中，可以观察到实现了白色顶帽和黑色顶帽变换。
-   图6.73展示了白色顶帽、黑色顶帽以及两者差值的结果。

### 练习

1.  读取任意二值图像，并使用两种不同的结构元素：(1) 正方形，和 (2) 圆形，应用膨胀操作。根据你的选择确定结构元素的大小。评论观察到的结果。
2.  读取任意二值图像，并使用两种不同的结构元素：(1) 正方形，和 (2) 椭圆形，应用腐蚀操作。根据你的选择确定结构元素的大小。评论观察到的结果。
3.  对任意二值图像应用开运算，使用两种不同的结构元素：(1) 椭圆形，和 (2) 大小为5 × 5的十字形。评论观察到的结果。
4.  读取下面给出的二值图像，并使用击中-击不中变换从中提取出仅有的正方形形状。使用合适的结构元素和腐蚀操作来完成此任务。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_451_1.png)

5.  读取“cameraman.tif”灰度图像，并仅在其中添加椒盐噪声。使用合适的结构元素膨胀此图像。评论观察到的结果。
6.  读取“cameraman.tif”灰度图像，并仅在其中添加盐噪声。使用合适的结构元素腐蚀此图像。评论观察到的结果。
7.  使用膨胀结合其他合适的形态学操作，对“cameraman.tif”灰度图像执行边缘检测。描述如何使用膨胀进行边缘检测。
8.  使用腐蚀结合其他合适的形态学操作，对“Clock.tiff”灰度图像执行边缘检测。描述如何使用腐蚀进行边缘检测。

### 客观题

1.  执行以下Python代码后，输出将是什么？

```python
import cv2
import numpy as np
l1= np.array([[0.,1.,0.],[1.,1.,1.],[0.,1.,0.]],'uint8');
l2= np.array([[1.,0.,1.],[0.,0.,0.],[1.,0.,1.]],'uint8');
out=cv2.bitwise_or(l1,l2)
print(out)
```

(A) [[1 1 1] [1 1 1] [1 1 1]]

(B) [[1 0 1] [0 0 0] [1 0 1]]

(C) [[0 1 0] [1 1 1] [0 1 0]]

(D) [[0 0 0] [0 0 0] [0 0 0]]

2.  执行以下Python代码后，输出将是什么？

```python
import cv2
import numpy as np
l1= np.array([[0.,1.,0.],[1.,1.,1.],[0.,1.,0.]],'uint8');
l2= np.array([[1.,0.,1.],[0.,0.,0.],[1.,0.,1.]],'uint8');
out=cv2.bitwise_and(l1,l2)
print(out)
```

(A)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_0.png)

(B)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_1.png)

(C)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_2.png)

(D)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_3.png)

3.  执行以下Python代码后，输出将是

```python
import cv2
import numpy as np
l1= np.array([[0.,1.,0.],[1.,1.,1.],[0.,1.,0.]],'uint8');
l2= np.array([[1.,0.,1.],[0.,0.,0.],[1.,0.,1.]],'uint8');
out=cv2.bitwise_xor(l1,l2)
print(out)
```

(A)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_4.png)

(B)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_5.png)

(C)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_6.png)

(D)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_453_7.png)

4.  执行以下Python代码后，输出将是什么？

```python
import cv2
import numpy as np
l1= np.array([[0.,1.,0.],[1.,1.,1.],[0.,1.,0.]],'uint8');
l2=np.pad(l1,[1,1]);
h= np.array([[1.,0.,1.],[0.,0.,0.],[1.,0.,1.]],'uint8');
out=cv2.dilate(l2,h)
print(out)
```

(A)

```
[[0 1 0 1 0]
 [1 1 1 1 1]
 [0 1 0 1 0]
 [1 1 1 1 1]
 [0 1 0 1 0]]
```

(B)

```
[[0 1 0 1 0]
 [1 1 1 1 1]
 [0 1 1 1 0]
 [1 1 1 1 1]
 [0 1 0 1 0]]
```

(C)

```
[[0 1 1 1 0]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [0 1 1 1 0]]
```

(D)

```
[[1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]]
```

5.  执行以下Python代码后，输出将是什么？

```python
import cv2
import numpy as np
l1= np.array([[0.,1.,0.],[1.,1.,1.],[0.,1.,0.]],'uint8');
l2=np.pad(l1,[1,1]);
h= np.array([[1.,0.,1.],[0.,0.,0.],[1.,0.,1.]],'uint8');
out=cv2.dilate(l2,h)
print(out)
```

(A)

```
[[0 1 0 1 0]
 [1 1 1 1 1]
 [0 1 0 1 0]
 [1 1 1 1 1]
 [0 1 0 1 0]]
```

(B)

```
[[0 0 0 0 0]
 [0 0 0 0 0]
 [0 0 0 0 0]
 [0 0 0 0 0]
 [0 0 0 0 0]]
```

(C)

```
[[0 1 1 1 0]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [0 1 1 1 0]]
```

(D)

```
[[1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]
 [1 1 1 1 1]]
```

6.  形态学开运算可以定义为

(A) 膨胀后接腐蚀操作
(B) 腐蚀后接膨胀操作
(C) 膨胀后接膨胀操作
(D) 腐蚀后接腐蚀操作

7.  形态学闭运算可以定义为

(A) 膨胀后接腐蚀操作
(B) 腐蚀后接膨胀操作
(C) 膨胀后接膨胀操作
(D) 腐蚀后接腐蚀操作

8.  形态学梯度在数学上可以定义为

(A) $(X \oplus B) - (X \ominus B)$
(B) $(X \ominus B) - (X \oplus B)$
(C) $(X \oplus B) + (X \ominus B)$
(D) $(X \oplus B) \text{ XOR } (X \ominus B)$

9.  纹理梯度的数学表达式为

(A) $(X \circ B) - (X \bullet B)$
(B) $(X \bullet B) - (X \circ B)$
(C) $(X \bullet B) + (X \circ B)$
(D) $(X \bullet B) \text{ XOR } (X \circ B)$

10. 厚梯度的表达式为

(A) $\{X \oplus nB\} + \{X \ominus nB\}$
(B) $\{X \ominus nB\} - \{X \oplus nB\}$
(C) $\{X \oplus nB\} - \{X \ominus nB\}$
(D) $(X \bullet B) - (X \circ B)$

11. 黑色顶帽变换可以定义为

(A) $X - (X \circ B)$
(B) $X + (X \circ B)$
(C) $(X \bullet B) - X$
(D) $(X \bullet B) + X$

12. 陈述1：膨胀操作是可交换的
陈述2：腐蚀操作是可交换的

(A) 陈述1和2都为真
(B) 陈述1为真，陈述2为假
(C) 陈述1为假，陈述2为真
(D) 陈述1和2都为假

### 客观题答案

| 题号 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | A | D | A | A | B | B | A | A | B | C |
| 题号 | 11 | 12 | | | | | | | | |
| 答案 | C | B | | | | | | | | |

### 预实验问题答案

1.  形态学图像处理是一组与图像中特征的形状或形态相关的非线性运算。最初在二值图像上执行的形态学运算被进一步扩展到灰度图像。

2.  结构元素是一个小的二值矩阵；它取值为1和0。矩阵的维度定义了结构元素的大小。1和0的模式指定了结构元素的形状。结构元素的原点可以是二值矩阵中的任意一个元素。

3.  基本的形态学运算是 (1) 膨胀和 (2) 腐蚀。膨胀是一个将二值图像从其形状扩展的过程。输出图像的扩展由结构元素的大小决定。腐蚀是膨胀的逆过程；它收缩输入图像（即输出二值图像中1的数量总是少于输入二值图像中1的数量）。这两个运算用于其他形态学运算，如开运算、闭运算、边界提取等。

| 序号 | 闭运算 | 开运算 |
|---|---|---|
| 1. | 膨胀后接腐蚀操作 | 腐蚀后接膨胀操作 |
| 2. | 它填充单像素对象中的小孔和间隙 | 它平滑对象轮廓的内部，断开狭窄的条带，并消除图像中的细小部分 |
| 3. | 它保护粗糙结构，闭合小间隙，并使凹角变圆 | 它用于去除图像中的噪声 |

4.  膨胀和腐蚀运算可用于提取对象的边界。以下方程可用于边界提取：

```
Boundary(X) = (X ⊕ B) - X
Boundary(X) = X - (X ⊖ B)
```

膨胀后的输出减去原始输入图像，提供边界输出。类似地，原始输入图像减去腐蚀后的输出，得到边界输出。

5.  该运算应用多次，不会影响或改变输出。该运算就是幂等运算。开运算和闭运算是幂等运算，多次应用不会改变输出。

6.  击中-击不中变换（HMT）是一种形态学算法，可用于在图像中寻找前景和背景像素的特定模式。HMT用于模板匹配应用。例如，PCB中任何缺失的部分都可以通过HMT使用合适的结构元素来识别。

7.  顶帽变换定义为输入图像与其开运算输出之间的差值，或者闭运算输出与输入图像之间的差值。前者称为白色顶帽变换，后者称为黑色顶帽变换。这可用于增强输入图像中非常微小的细节。

8.  细化运算是一种形态学运算，它减少对象的前景像素。它类似于腐蚀或开运算，可以通过使用给定的腐蚀和开运算来执行

$S_i(X) = (X_{i-1} \Theta B) - ((X_{i-1} \Theta B) \circ B)$

$X \otimes B = \bigcup_{i=0}^{N} S_i(X)$

其中，$X_0$ 是输入的二值图像，$B$ 是结构元素，$X_i = X_{i-1} \Theta B$，而“$\otimes$”表示细化操作。$S_i$ 是腐蚀和开运算的子集结果。这里，“$i$”表示腐蚀的迭代次数。$N$ 是 $X_i$ 腐蚀为空集之前的最后一个迭代步骤，也是一个停止准则。

细化操作可以通过使用击中-击不中变换来实现，其数学表达式为

$X \otimes B = X - (X \circledast B)$

其中，“$\circledast$”表示输入二值图像 $X$ 的击中-击不中变换输出，$B$ 是结构元素集合，表示为 $B = \{B_1, B_2, \dots, B_N\}$。通常，$B_i$ 是 $B_{i-1}$ 的旋转版本。这里，使用结构元素序列是为了产生对称的结果，并且该操作通常以迭代方式进行，直到不再发生变化为止。

9.  加厚是细化操作的对偶操作，可用于增加细化图像的宽度。加厚操作“$\odot$”的数学表达式为

$A \odot B = \bigcup_{i=0}^{N} (A_i \oplus B)$

其中，“$\oplus$”表示膨胀操作，“$\odot$”表示加厚操作，$N$ 是膨胀操作的迭代次数。$A$ 是待加厚的骨架输入图像。

10. 是的。形态学操作，如膨胀、腐蚀、开运算、闭运算等，可以应用于灰度图像。最小和最大非线性操作可用于执行灰度形态学操作。

11. 灰度图像上的形态学平滑是通过先进行开运算再进行闭运算来执行的。形态学平滑可以通过取腐蚀和膨胀输出的平均值来获得，这被称为动态平滑。开运算和闭运算的算术平均将给出纹理平滑结果。

12. 使用形态学操作进行的边缘增强被称为形态学梯度。形态学梯度可以通过取相同结构元素下膨胀和腐蚀输出的差值来实现。基本的形态学梯度被称为Beucher梯度。

| 序号 | 内部梯度 | 外部梯度 | 厚梯度 |
| :--- | :--- | :--- | :--- |
| 1. | 它提取对象或感兴趣区域的内部边界 | 它提取对象或感兴趣区域的外部边界 | 它通过增加结构元素的大小来加厚对象的边界 |
| 2. | 输入图像减去腐蚀输出（$X - \{X \Theta B\}$），这被称为腐蚀半梯度 | 膨胀输出减去输入图像（$\{X \oplus B\} - X$），这被称为膨胀半梯度 | 它通过膨胀和腐蚀操作计算（即膨胀和腐蚀输出的差值）$=\{X \oplus nB\} - \{X \Theta nB\}$，其中“$n$”表示结构元素的大小 |

13. 方向梯度是一种边界提取方法，它使用具有特定方向的线段作为结构元素，而不是各向同性的结构元素。方向梯度的数学表达式为

$$\text{Directional Gradient}(\rho_{L\alpha})(X) = \{X \oplus L\alpha\} - \{X \Theta L\alpha\}$$

其中，“$L\alpha$”是方向线段结构元素。

### 参考文献

1. Kenneth R Castleman, 数字图像处理, Pearson Education India; 第1版, 2007.
2. Michael A. Wirth, 灰度形态学分析, 计算与信息科学, 圭尔夫大学, 2004.
3. S. Jayaraman, S. Esakkirajan, 和 T. Veerakumar, 数字图像处理, 第2版, Tata McGraw Hill, 新德里, 2021.
4. Rafael C. Gonzalez, Richard E. Woods, 数字图像处理, 第4版, Pearson Education Limited, 2018.
5. Pierre Soille, “形态学图像分析：原理与应用”, Springer, 2002.
6. Edward Dougherty 和 Robert Lotufo, “形态学图像处理实践”, SPIE Press, 2003

## 第7章
图像分割

### 学习目标

完成本章后，读者应能够

-   执行基于不连续性的图像分割。
-   执行并分析不同的基于区域的图像分割。
-   执行并分析不同的基于聚类的图像分割。
-   执行并分析基于图的图像分割。

### 本章路线图

本章讨论的概念以路线图的形式说明，如图7.1所示。

### 实验前问题

1.  图像分割的目标是什么？
2.  列举用于执行图像分割的不同技术。
3.  为什么拉普拉斯算子被认为是各向同性算子？
4.  比较Canny边缘检测器与高斯拉普拉斯（LoG）边缘检测器。
5.  在Canny边缘检测器中执行（1）非极大值抑制和（2）滞后阈值操作的目标是什么？
6.  图像分割的主动轮廓方法背后的基本原理是什么？
7.  为什么主动轮廓模型也被称为“蛇”算法？
8.  列举图像分割的主动轮廓方法的优缺点。
9.  列举k-means聚类算法和均值漂移算法之间的有效区别。

**补充信息** 在线版本包含补充材料，可在 https://doi.org/10.1007/978-981-96-6382-8_7 获取。

© 作者，根据与Springer Nature Singapore Pte Ltd.的独家许可，2025
S Esakkirajan 等，《数字图像处理》。
https://doi.org/10.1007/978-981-96-6382-8_7

![](img/f88e6a966edb922bd0b2ae87662c6c4b_461_0.png)

图7.1 本章路线图

10. 什么是聚类？列举k-means聚类算法和模糊C-means聚类算法之间的有效区别。

#### 7.1 引言

图像分割将图像划分为其组成区域。对图像分割的一种看法是将图像划分为多个不重叠的区域。另一种看法则将其视为将具有相似属性的像素分组在一起的过程。分割算法可以分为两类：（1）基于不连续性的分割和（2）基于相似性的分割。基于不连续性的分割检测强度的局部不连续性。基于相似性的分割根据一组预定义的标准将图像划分为相似的区域。不同类型图像分割方法的总体视图如图7.2所示。

图像分割是大多数图像处理和计算机视觉任务的基本构建模块。图像分割广泛应用于医学成像、人脸识别、行人检测等领域。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_462_0.png)

图7.2 图像分割的不同方法

![](img/f88e6a966edb922bd0b2ae87662c6c4b_462_1.png)

图7.3 掩模和图像的相应部分。(a) 3 × 3 掩模。(b) 3 × 3 图像

#### 7.2 基于边缘的图像分割

边缘对应于图像灰度级的剧烈变化。一阶和二阶微分算子用于检测图像灰度级的不连续性。本节讨论不同的边缘检测算法。

##### 7.2.1 孤立点检测

孤立点检测中采用的基本思想是，二阶导数在孤立点和细线处比一阶导数响应更强。因此，基于二阶导数的拉普拉斯掩模被用于检测孤立点。孤立点检测涉及的步骤如下

步骤1：在输入图像上应用拉普拉斯掩模以检测孤立点。如图7.3所示。

通过在图像上应用3 × 3掩模，可以得到

$$\nabla^2 f(x,y) = \sum_{i=1}^{9} w_i I_i$$

3 × 3 拉普拉斯掩模的表达式为

$$w(x,y) = \begin{bmatrix} -1 & -1 & -1 \\ -1 & 8 & -1 \\ -1 & -1 & -1 \end{bmatrix}$$ (7.2)

拉普拉斯算子是一个各向同性算子，这意味着它在所有方向上的应用效果相同。它不偏向于任何特定的方向集合。

步骤 2：应用拉普拉斯掩模后，使用阈值化操作（T 表示阈值）来识别图像中的孤立点。这表示为

$$g(x,y) = \begin{cases} 1, & |\nabla^2 f(x,y)| > T \\ 0, & \text{otherwise} \end{cases}$$ (7.3)

###### 实验 7.1：孤立点检测

本实验讨论了使用拉普拉斯掩模实现孤立点检测。执行上述任务的 Python 代码如图 7.4 所示，其对应的输出如图 7.5 所示。

## 推论

从本实验中可以得出以下推论：

- 从图 7.4 可以推断，此处使用了“cv2.Laplacian”命令来计算输入图像中的孤立点。使用“cv2.threshold”命令是为了在最终结果中保留较高的值，并在孤立点输出中移除较低的值。
- 从图 7.5 可以观察到，经过阈值化处理后，一些孤立点被移除了。

```python
#Isolated point detection
import matplotlib.pyplot as plt
import cv2 as cv2
img=cv2.imread('cameraman.tif',0)
Edge_out = cv2.Laplacian(img, -1, ksize=3, scale=1,delta=0,borderType=cv2.BORDER_DEFAULT)
thresh,out = cv2.threshold(Edge_out,225,255,cv2.THRESH_BINARY)
fig = plt.figure(figsize=(9,3))
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'), plt.title('Input Image'),plt.axis('off')
plt.subplot(1,3,2),plt.imshow(Edge_out,cmap='gray'),plt.title('Without Thresholding')
plt.axis('off'),plt.subplot(1,3,3),plt.imshow(out,cmap='gray'),plt.axis('off')
plt.title(r'With Thresholding = {}'.format(thresh))
plt.tight_layout()
```

图 7.4 用于孤立点检测的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_464_0.png)

图 7.5 图 7.4 中给出的 Python 代码的结果

##### 7.2.2 线检测

有三种不同类型的线边缘：(1) 阶跃边缘，(2) 斜坡边缘，和 (3) 屋顶边缘。阶跃边缘指的是灰度值的突然变化。斜坡边缘指的是灰度值的逐渐变化。对于屋顶边缘轮廓，强度值应首先增加，然后按比例减少。呈现阶跃边缘的图像可以由黑白图像生成，其中图像的 50% 呈现低灰度值 (0)，其余 50% 应呈现高灰度值 (255)。呈现斜坡边缘的图像是通过对呈现阶跃边缘轮廓的图像执行平滑操作获得的。平滑操作将灰度值的突然变化转换为灰度值的逐渐变化。

###### 实验 7.2：数字图像中的边缘类型

本实验旨在生成三种类型的线边缘图像并显示其边缘轮廓。生成边缘图像及其边缘轮廓的 Python 代码分别如图 7.6 和 7.7 所示。

### 推论

从本实验中可以得出以下推论：

- 图像-1 呈现阶跃边缘轮廓。突然的变化导致阶跃边缘轮廓。观察图像-1，可以推断图像-1 的灰度值为“1”，然后立即变为“0”。这导致图像中的不连续性。
- 图像-2 呈现斜坡边缘轮廓。图像-2 是通过将图像-1 通过低通滤波器获得的。本实验中使用的低通滤波器掩模大小为 19 × 19。执行低通滤波后，突然的变化被转换为逐渐的变化。
- 图像-3 呈现屋顶边缘轮廓。在中心，灰度值较高，并且从中心向两端逐渐减小，这导致了屋顶边缘。

```python
#Types of edges
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step1: Generation of image which exhibits step edge
img1=np.zeros([256,256])
img1[0:256,0:128]=255
#Step 2: Generation of image that exhibit ramp edge
kernel = np.ones((19,19), np.float32)/361
img2=cv2.filter2D(img1,-1,kernel)
img3=np.zeros([256,256])
#Step 3: Generation of image that exhibit roof edge
img3[:,100:120]=np.array(np.arange(0,240,12))
img3[:,120:140]=np.array(np.arange(240,0,-12))
#Step 4: Plotting the image and their edge profiles
plt.subplot(2,3,1),plt.imshow(img1,cmap='gray'),plt.title('Image-1')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,2),plt.imshow(img2,cmap='gray'),
plt.title('Image-2'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,3),
plt.imshow(img3,cmap='gray'),plt.title('Image-3'),plt.xticks([]),plt.yticks([])
plt.subplot(2,3,4),plt.plot(img1[128,:]),plt.title('Step edge'),plt.xticks([]),
plt.yticks([]),plt.subplot(2,3,5),plt.plot(img2[128,:]),plt.title('Ramp edge')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),plt.plot(img3[128,:]),
plt.title('Roof edge'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.6 生成呈现不同边缘轮廓图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_465_0.png)

###### 实验 7.3：生成呈现尖峰边缘的图像

本实验涉及使用 Python 生成尖峰图像。生成呈现尖峰状边缘轮廓图像的 Python 代码如图 7.8 所示，对应的输出如图 7.9 所示。

###### 实验 7.4：图像中的各种线检测

在本实验中，生成的测试图像包含水平线、垂直线和对角线。生成的图像通过水平线检测掩模、垂直线检测掩模和对角线检测掩模以获得输出图像。用于检测水平线、垂直线和对角线的掩模如表 7.1 所示。执行此任务的 Python 代码如图 7.10 所示，对应的输出如图 7.11 所示。

```python
#Image exhibiting spike edge profile
import numpy as np
import matplotlib.pyplot as plt
#Step1: Generation of image which exhibit step change
img=np.zeros([256,256])
img[:,128]=255
#Step 2: Plotting the image and the edge profile
plt.subplot(2,1,1),plt.imshow(img,cmap='gray'),plt.title('Spike edge like Image')
plt.axis('off'),plt.subplot(2,1,2),plt.plot(img[128,:]),plt.title('Edge profile'),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.8 用于生成具有尖峰边缘轮廓图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_466_0.png)

表 7.1 用于检测不同类型线的掩模

| 序号 | 掩模性质 | 掩模 |
| :--- | :--- | :--- |
| 1 | 水平线检测 | $\begin{bmatrix} -1 & -1 & -1 \\ 2 & 2 & 2 \\ -1 & -1 & -1 \end{bmatrix}$ |
| 2 | 垂直线检测 | $\begin{bmatrix} -1 & 2 & -1 \\ -1 & 2 & -1 \\ -1 & 2 & -1 \end{bmatrix}$ |
| 3 | 对角线检测 | $\begin{bmatrix} -1 & -1 & 2 \\ -1 & 2 & -1 \\ 2 & -1 & -1 \end{bmatrix}$ |
| 4 | 对角线检测 | $\begin{bmatrix} 2 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 2 \end{bmatrix}$ |

## 推论

从本实验中可以观察到以下推论：

- 输入图像具有水平线、垂直线和对角线。
- 水平线检测器仅突出显示水平线。垂直线检测器突出显示垂直线。
- 对角边缘检测器检测或突出显示输入图像中的对角线。
- 点检测器突出显示输入图像中的所有点。

##### 7.2.3 边缘检测

边缘是图像强度中显著的局部变化。边缘检测是将图像分割成不连续区域的方法。边缘检测可以使用一阶或二阶导数算子执行。基于一阶或二阶导数的边缘检测算法分类如图 7.12 所示。

梯度是测量图像强度变化的数学函数。一阶和二阶导数滤波器用于计算图像梯度。基于梯度的边缘检测过程如图 7.13 所示。从该图中可以观察到，沿 $x$ 和 $y$ 方向计算梯度是第一步，然后从输入图像的梯度计算幅度和相位角。

梯度幅度表示为

$$M = \sqrt{G_x^2 + G_y^2}$$

## 多种线条检测

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Generation of test image
img = np.zeros([256, 256])
img[128, :] = 255  # Horizontal line
img[:, 128] = 255  # Vertical line

# Diagonal lines
for i in range(0, 256):
    for j in range(0, 256):
        if (i == j) | (i == 256 - j):
            img[i, j] = 255

# Step 2: Defining the line detection mask
h1 = np.array([[-1, -1, -1], [2, 2, 2], [-1, -1, -1]])  # Horizontal
h2 = np.array([[-1, 2, -1], [-1, 2, -1], [-1, 2, -1]])  # Vertical
h3 = np.array([[-1, -1, 2], [-1, 2, -1], [2, -1, -1]])  # Diagonal
h4 = np.array([[2, -1, -1], [-1, 2, -1], [-1, -1, 2]])  # Diagonal
h5 = np.array([[0, -1, 0], [-1, 4, -1], [0, -1, 0]])  # Point

# Step 3: Filtered image
img1 = cv2.filter2D(img, -1, h1)
img2 = cv2.filter2D(img, -1, h2)
img3 = cv2.filter2D(img, -1, h3)
img4 = cv2.filter2D(img, -1, h4)
img5 = cv2.filter2D(img, -1, h5)

# Step 4: Plotting the result
fig = plt.figure(figsize=(8, 6))
plt.subplot(2, 3, 1), plt.imshow(img, cmap='gray'), plt.title('Input image'), plt.axis('off')
plt.subplot(2, 3, 2), plt.imshow(img1, cmap='gray', vmin=150, vmax=255), plt.axis('off')
plt.title('Horizontal line detection'), plt.subplot(2, 3, 3),
plt.imshow(img2, cmap='gray', vmin=150, vmax=255), plt.title('Vertical line detection')
plt.axis('off'), plt.subplot(2, 3, 4), plt.imshow(img3, cmap='gray', vmin=160, vmax=255)
plt.title('Diagonal line detection'), plt.axis('off'), plt.subplot(2, 3, 5),
plt.imshow(img4, cmap='gray', vmin=200, vmax=255), plt.title('Diagonal line detection')
plt.axis('off'), plt.subplot(2, 3, 6), plt.imshow(img5, cmap='gray', vmin=0, vmax=255),
plt.title('All lines detection'), plt.axis('off')
plt.tight_layout()
```

图 7.10 用于演示水平、垂直和对角线检测的 Python 代码

梯度方向表示为

$$\varphi = \tan^{-1} \left( \frac{G_y}{G_x} \right)$$

梯度幅值表示边缘的强度。梯度角度描述了边缘的方向。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_469_0.png)

图 7.11 图 7.10 所示 Python 代码的输出结果

图 7.12 使用导数方法的边缘检测分类

![](img/f88e6a966edb922bd0b2ae87662c6c4b_469_1.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_469_2.png)

图 7.13 使用梯度方法的边缘检测

###### 实验 7.5：Robert 边缘检测

本实验旨在 Python 环境中实现 Robert 边缘检测方法。使用 Robert 算子进行边缘检测的 Python 代码如图 7.14 所示，相应的输出结果如图 7.15 所示。Robert 边缘检测的步骤如下：

步骤 1：生成测试图像。测试图像是黑白的，具有从黑到白的急剧过渡。这意味着测试图像在 x 和 y 方向上表现出边缘。

步骤 2：使用 Robert 算子计算输入图像沿 x 和 y 方向的梯度。

步骤 3：计算边缘的幅值。

步骤 4：计算边缘的方向。

步骤 5：显示结果。

### 推论

- 沿 x 方向的梯度检测图像沿 x 方向的强度变化。

```python
# Robert Edge Detection
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Generation of test image
img = np.zeros([256, 256])
img[78:178, 78:178] = 255
rows, cols = img.shape
M = cv2.getRotationMatrix2D((cols / 2, rows / 2), -45, 1)
img_input = cv2.warpAffine(img, M, (cols, rows))

# Step 2: Defining the Robert mask
gx = np.array([[1, 0], [0, -1]])
gy = np.array([[0, 1], [-1, 0]])

# Step 3: Determining the gradient along x and y direction
Gx = cv2.filter2D(img_input, -1, gx)
Gy = cv2.filter2D(img_input, -1, gy)

# Step 4: Determining the magnitude and direction
magnitude = np.sqrt(np.square(Gx) + np.square(Gy))
direction = np.arctan2(Gy, Gx) / (180 * np.pi)

# Step 5: Displaying the results
plt.figure(figsize=(8, 6)), plt.subplot(2, 3, 1), plt.imshow(img_input, cmap='gray')
plt.title('Input image'), plt.xticks([]), plt.yticks([]), plt.subplot(2, 3, 2),
plt.imshow(Gx, cmap='gray'), plt.title('Gradient along x-direction'), plt.xticks([]),
plt.yticks([]), plt.subplot(2, 3, 3), plt.imshow(Gy, cmap='gray'), plt.xticks([]),
plt.yticks([]), plt.title('Gradient along y-direction'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 5), plt.imshow(magnitude, cmap='gray'), plt.title('Magnitude of the edge')
plt.xticks([]), plt.yticks([]), plt.subplot(2, 3, 6), plt.imshow(direction, cmap='gray')
plt.title('Direction of the edge'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 7.14 使用 Robert 算子检测边缘的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_471_0.png)

图 7.15 使用 Robert 算子进行边缘检测的结果

- 沿 y 方向的梯度检测图像沿 y 方向的强度变化。
- 边缘的幅值表示边缘的强度，而角度表示边缘的方向。

###### 实验 7.6：Prewitt 边缘检测

本实验讨论基于 Prewitt 算子的边缘检测实现。使用 Prewitt 算子检测边缘的 Python 代码如图 7.16 所示，相应的输出结果如图 7.17 所示。

### 推论

- Prewitt 算子能够检测沿“x”和“y”方向的边缘。
- 边缘的幅值显示边缘的强度。
- 边缘的角度指示边缘的方向。

###### 实验 7.7：Sobel 边缘检测

本实验涉及使用 Python 实现 Sobel 边缘检测器。用于检测沿 x 和 y 方向的梯度、相应的幅值和角度的 Python 代码如图 7.18 所示，相应的输出结果如图 7.19 所示。

```python
# Prewitt Edge Detection
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Generation of test image
img_input = cv2.imread('test1.jpg', 0)

# Step 2: Defining the Prewitt mask
gx = np.array([[-1, 0, 1], [-1, 0, 1], [-1, 0, 1]])
gy = np.array([[-1, -1, -1], [0, 0, 0], [1, 1, 1]])

# Step 3: Determining the gradient along x and y direction
Gx = cv2.filter2D(img_input, -1, gx)
Gy = cv2.filter2D(img_input, -1, gy)

# Step 4: Determining the magnitude and direction
magnitude = np.sqrt(np.square(Gx) + np.square(Gy))
direction = np.arctan2(Gy, Gx) / (180 * np.pi)

# Step 5: Displaying the results
plt.figure(figsize=(8, 4)), plt.subplot(2, 3, 1), plt.imshow(img_input, cmap='gray')
plt.title('Input image'), plt.xticks([]), plt.yticks([]), plt.subplot(2, 3, 2),
plt.imshow(Gx, cmap='gray'), plt.title('Gradient along x-direction'), plt.xticks([]),
plt.yticks([]), plt.subplot(2, 3, 3), plt.imshow(Gy, cmap='gray'), plt.xticks([]),
plt.yticks([]), plt.title('Gradient along y-direction'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 5), plt.imshow(magnitude, cmap='gray'), plt.title('Magnitude of the edge')
plt.xticks([]), plt.yticks([]), plt.subplot(2, 3, 6), plt.imshow(direction, cmap='gray')
plt.title('Direction of the edge'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 7.16 获取 Prewitt 边缘检测的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_472_0.png)

图 7.17 Prewitt 边缘检测的结果

```python
# Sobel Edge Detection
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Generation of test image
img_input = cv2.imread('W.png', 0)

# Step 2: Defining the Sobel mask
gx = np.array([[-1, -2, -1], [0, 0, 0], [1, 2, 1]])
gy = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]])

# Step 3: Determining the gradient along x and y direction
Gx = cv2.filter2D(img_input, -1, gx)
Gy = cv2.filter2D(img_input, -1, gy)

# Step 4: Determining the magnitude and direction
magnitude = np.sqrt(np.square(Gx) + np.square(Gy))
direction = np.arctan2(Gy, Gx) / (180 * np.pi)

# Step 5: Displaying the results
plt.figure(figsize=(8, 4)), plt.subplot(2, 3, 1), plt.imshow(img_input, cmap='gray')
plt.title('Input image'), plt.xticks([]), plt.yticks([]), plt.subplot(2, 3, 2),
plt.imshow(Gx, cmap='gray'), plt.title('Gradient along x-direction'), plt.xticks([]),
plt.yticks([]), plt.subplot(2, 3, 3), plt.imshow(Gy, cmap='gray'), plt.xticks([]),
plt.yticks([]), plt.title('Gradient along y-direction'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 5), plt.imshow(magnitude, cmap='gray'), plt.title('Magnitude of the edge')
plt.xticks([]), plt.yticks([]), plt.subplot(2, 3, 6), plt.imshow(direction, cmap='gray')
plt.title('Direction of the edge'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 7.18 使用 Sobel 算子确定边缘的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_473_0.png)

图 7.19 Sobel 边缘检测的结果

## 推论

- 在本实验中，Sobel掩模用于计算水平和垂直方向的梯度。
- 同时也计算了Sobel边缘检测器的幅值和角度。
- 通过本实验可以得出结论：Sobel算子能够有效捕捉水平和垂直方向上的强度变化。

###### Canny边缘检测

John F. Canny于1986年提出了Canny边缘检测算法。Canny边缘检测是灰度图像中检测边缘最广泛使用的算法之一。它是一种多阶段边缘检测算法。Canny边缘检测涉及的步骤总结如下：

1.  对输入图像进行高斯平滑。
2.  使用Sobel算子计算水平和垂直方向的梯度。
3.  执行非极大值抑制。在非极大值抑制中，沿图像梯度方向扫描图像。如果像素不是局部极大值的一部分，则将其设置为零。非极大值抑制用于细化边缘。
4.  使用滞后阈值法对边缘进行分类。滞后阈值法采用两个阈值，即上限阈值和下限阈值。较高的阈值用于识别强像素。较低的阈值用于识别不相关像素。强度介于上限和下限阈值之间的像素被标记为弱像素。

####### 实验 7.8：Canny边缘检测

本实验的目标是使用Python计算Canny边缘检测。执行使用Canny边缘检测算法进行逐步边缘检测的Python代码如图7.20所示，相应的输出如图7.21所示。

## 推论

从图7.21可以得出以下推论：

- 高斯平滑导致边缘信息被平滑。
- Sobel算子用于检测水平和垂直方向上的强度变化。
- 非极大值抑制用于移除输入图像中的弱边缘。
- 最终结果是通过对非极大值抑制的结果执行滞后阈值法获得的。

```python
#Canny edge detection
import cv2
import numpy as np
import matplotlib.pyplot as plt
img=cv2.imread('cameraman.tif',0)
# Step 1: Gaussian Smoothing
blurred_img = cv2.GaussianBlur(img, (5, 5), 1.1)
# Step 2: Gradient Calculation
sobel_x = cv2.Sobel(blurred_img, cv2.CV_64F, 1, 0, ksize=5)
sobel_y = cv2.Sobel(blurred_img, cv2.CV_64F, 0, 1, ksize=5)
gradient_magnitude = np.sqrt(sobel_x**2 + sobel_y**2)
gradient_direction = np.arctan2(sobel_y, sobel_x)
# Step 3: Non-Maximum Suppression
suppressed_edges = np.zeros_like(gradient_magnitude)
for i in range(1, gradient_magnitude.shape[0] - 1):
    for j in range(1, gradient_magnitude.shape[1] - 1):
        angle = gradient_direction[i, j]
        if (0 <= angle < 22.5) or (157.5 <= angle <= 180):
            neighbors = [gradient_magnitude[i, j - 1], gradient_magnitude[i, j + 1]]
        elif (22.5 <= angle < 67.5):
            neighbors = [gradient_magnitude[i - 1, j - 1], gradient_magnitude[i + 1, j + 1]]
        elif (67.5 <= angle < 112.5):
            neighbors = [gradient_magnitude[i - 1, j], gradient_magnitude[i + 1, j]]
        else:
            neighbors = [gradient_magnitude[i + 1, j - 1], gradient_magnitude[i - 1, j + 1]]
        if gradient_magnitude[i, j] >= max(neighbors):
            suppressed_edges[i, j] = gradient_magnitude[i, j]
# Step 4: Hysteresis Thresholding
low_threshold, high_threshold = 120, 190 # Adjust as needed
strong_edges = suppressed_edges > high_threshold
weak_edges = (suppressed_edges >= low_threshold) & (suppressed_edges <= high_threshold)
final_edges = np.zeros_like(suppressed_edges)
final_edges[strong_edges] = 255
for i in range(1, final_edges.shape[0] - 1):
    for j in range(1, final_edges.shape[1] - 1):
        if weak_edges[i, j]:
            if np.any(strong_edges[i - 1:i + 2, j - 1:j + 2]):
                final_edges[i, j] = 255
#Step 5: Displaying the results
plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,2),plt.imshow(blurred_img,cmap='gray')
plt.title('Gaussian smoothed image'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,3),
plt.imshow(gradient_magnitude,cmap='gray'),plt.title('Magnitude of the edge'),plt.xticks([]),
plt.yticks([]),plt.subplot(2,3,5),plt.imshow(suppressed_edges,cmap='gray'),
plt.title('Edge suppression'),plt.xticks([]),plt.yticks([]),plt.subplot(2,3,6),
plt.imshow(final_edges,cmap='gray'),plt.title('Final result'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.20 执行逐步Canny边缘检测算法的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_476_0.png)

图 7.21 Canny边缘检测算法的逐步结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_476_1.png)

图 7.22 八个方向的Kirsch罗盘核。(a) 北。(b) 东北。(c) 东。(d) 东南。(e) 南。(f) 西南。(g) 西。(h) 西北

###### Kirsch罗盘边缘检测器

Kirsch边缘检测器以计算机科学家Russell A. Kirsch的名字命名。Kirsch边缘检测用于在其八个预定的罗盘方向中找到最大的边缘强度。Kirsch边缘检测器使用八个3×3方向卷积核。这八个方向是北、东北、东、东南、南、西南、西和西北。八个方向的3×3 Kirsch核如图7.22所示。在Kirsch边缘检测器中，除了中心像素外，所有像素位置都被分配了权重。

```python
#Kirsch compass operator
import numpy as np
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('cameraman.tif',0)
#Step 2: Defining the Kirsch compass kernel
kirsch_masks=[np.array([[5,5,5],[-3,0,-3],[-3,-3,-3]]),#North
    np.array([[5,5,-3],[5,0,-3],[-3,-3,-3]]),#North-East
    np.array([[5,-3,-3],[5,0,-3],[5,-3,-3]]),#East
    np.array([[-3,-3,-3],[5,0,-3],[5,5,-3]]),#South-East
    np.array([[-3,-3,-3],[-3,0,-3],[5,5,5]]),#South
    np.array([[-3,-3,-3],[-3,0,5],[-3,5,5]]),#South-West
    np.array([[-3,-3,5],[-3,0,5],[-3,-3,5]]),#West
    np.array([[-3,5,5],[-3,0,5],[-3,-3,-3]])]#North-West
#Step 3: Applying the mask
filtered_img=[cv2.filter2D(img,-1,mask) for mask in kirsch_masks]
#Step 4: Displaying the results
titles=['North','North-East','East','South-East','South','South-West','West','North-West']
plt.figure(figsize=(10,10))
for i in range(8):
    plt.subplot(3,3,i+2),plt.imshow(filtered_img[i],cmap='gray')
    plt.title(titles[i]),plt.axis('off')
plt.subplot(3,3,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.tight_layout()
```

**图 7.23** 使用Kirsch罗盘算子检测边缘的Python代码

####### 实验 7.9：Kirsch罗盘边缘检测器

本实验的目标是使用Kirsch罗盘算子在输入图像中寻找8个可能方向的边缘。执行此任务的Python代码如图7.23所示，相应的输出如图7.24所示。

## 推论

- 从图7.24可以观察到，Kirsch罗盘算子在八个方向上检测边缘。

###### Robinson边缘检测

Robinson罗盘掩模是一种用于边缘检测的方向掩模。它有八个方向，即东、西、北、南、东北、西北、西南和东南。Robinson掩模关于其方向轴对称。Robinson掩模只有三个系数，即0、1和2。Robinson掩模如图7.25所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_478_0.png)

图 7.24 图7.23所示Python代码的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_478_1.png)

图 7.25 Robinson罗盘掩模。(a) 东。(b) 东北。(c) 北。(d) 西北。(e) 西。(f) 西南。(g) 南。(h) 东南

####### 实验 7.10：Robinson边缘检测

使用Robinson边缘检测器获得边缘检测的Python代码如图7.26所示，相应的输出如图7.27所示。

## Robinson 边缘检测

```python
import numpy as np
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)

# Step 2: Defining the Kirsch compass kernel
robinson_masks = [
    np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]]),  # East
    np.array([[-2, -1, 0], [-1, 0, 1], [0, 1, 2]]),  # South-East
    np.array([[-1, -2, -1], [0, 0, 0], [1, 2, 1]]),  # South
    np.array([[0, -1, -2], [1, 0, -1], [2, 1, 0]]),  # South-West
    np.array([[1, 0, -1], [2, 0, -2], [1, 0, -1]]),  # West
    np.array([[2, 1, 0], [1, 0, -1], [0, -1, -2]]),  # North-West
    np.array([[1, 2, 1], [0, 0, 0], [-1, -2, -1]]),  # North
    np.array([[0, -1, 2], [-1, 0, 1], [-2, -1, 0]])  # North-West
]

# Step 3: Applying the mask
filtered_img = [cv2.filter2D(img, -1, mask) for mask in robinson_masks]

# Step 4: Displaying the results
titles = ['East', 'South-East', 'South', 'South-West', 'West', 'North-West', 'North', 'North-West']
plt.figure(figsize=(10, 10))
for i in range(8):
    plt.subplot(3, 3, i + 2), plt.imshow(filtered_img[i], cmap='gray')
    plt.title(titles[i]), plt.axis('off')
plt.subplot(3, 3, 1), plt.imshow(img, cmap='gray'), plt.title('Input image'), plt.axis('off')
plt.tight_layout()
```

图 7.26 使用 Robinson 核进行边缘检测的 Python 代码

## 推断

- Robinson 罗盘掩模能够检测 8 个可能方向上的边缘。

###### Marr–Hildreth 边缘检测

在 Marr–Hildreth 边缘检测方法中，输入图像首先通过高斯滤波器进行平滑处理。然后，使用拉普拉斯算子获取二阶导数。当二阶导数过零点时，该特定位置对应于边缘位置。Marr–Hildreth 算子也称为高斯拉普拉斯（LoG）滤波器。应用于输入图像以平滑图像的二维高斯函数的表达式为

$$f(x,y) = e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)}$$ (7.6)

对上述高斯函数关于“x”求偏导数

$$\frac{\partial f(x,y)}{\partial x} = e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)} \times \left(-\frac{2x}{2\sigma^2}\right)$$ (7.7)

简化上述表达式，我们得到

$$\frac{\partial f(x,y)}{\partial x} = \left(-\frac{x}{\sigma^2}\right)e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)}$$ (7.8)

对上述表达式关于“x”求偏导数，我们得到

$$\frac{\partial^2 f(x,y)}{\partial x^2} = \frac{e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)}}{\sigma^2}\left(\frac{x^2}{\sigma^2}-1\right)$$ (7.9)

类似地，对高斯函数关于变量“y”求二阶偏导数，我们得到

$$\frac{\partial^2 f(x,y)}{\partial y^2} = \frac{e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)}}{\sigma^2}\left(\frac{y^2}{\sigma^2}-1\right)$$ (7.10)

拉普拉斯算子的表达式由下式给出

$$\nabla^2 f(x,y) = \frac{\partial^2 f(x,y)}{\partial x^2} + \frac{\partial^2 f(x,y)}{\partial y^2} \quad (7.11)$$

将公式 (7.9) 和 (7.10) 相加，我们得到

$$\nabla^2 f(x,y) = \frac{e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)}}{\sigma^2} \left(\frac{x^2}{\sigma^2} - 1\right) + \frac{e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)}}{\sigma^2} \left(\frac{y^2}{\sigma^2} - 1\right) \quad (7.12)$$

上述方程可以简化为

$$\nabla^2 f(x,y) = e^{-\left(\frac{x^2+y^2}{2\sigma^2}\right)} \left(\frac{x^2 + y^2 - 2\sigma^2}{\sigma^4}\right) \quad (7.13)$$

在 Marr–Hildreth 边缘检测中，输入图像首先与高斯滤波器进行卷积以执行平滑操作；然后对平滑后的图像应用拉普拉斯算子。这表示为

$$\nabla^2 (f(x,y) * g(x,y)) \quad (7.14)$$

在上述表达式中，$f(x,y)$ 代表输入图像，$g(x,y)$ 代表高斯核。由于卷积具有结合律，上述表达式可以写为

$$f(x,y) * \nabla^2 (g(x,y)) \quad (7.15)$$

在上述表达式中，$\nabla^2(g(x,y))$ 代表高斯函数的拉普拉斯，称为 LoG 算子。

####### 实验 7.11：高斯拉普拉斯（LoG）滤波或 Marr–Hildreth 边缘检测

本实验的目标是使用高斯拉普拉斯获取输入图像的边缘。高斯拉普拉斯（LoG）滤波中遵循的步骤如下：

1.  输入图像通过高斯低通滤波器以平滑图像。
2.  通过应用拉普拉斯滤波器获得平滑图像的二阶导数。

完成上述任务的 Python 代码如图 7.28 所示，相应的输出如图 7.29 所示。

```python
# Laplacian of Gaussian
import matplotlib.pyplot as plt
import cv2

# Step 1: Reading the input image
img = cv2.imread('squares.tif', 0)

# Step 2: Performing Gaussian smoothing
img1 = cv2.GaussianBlur(img, (3, 3), 0)

# Step 3: Taking Laplacian of the result
filtered_image = cv2.Laplacian(img1, cv2.CV_16S, ksize=3)

# Step 4: Displaying the result
plt.subplot(1, 2, 1), plt.imshow(img, cmap='gray'), plt.title('Input image')
plt.xticks([]), plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(filtered_image, cmap='gray')
plt.title('LoG filtered image'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

**图 7.28** 对输入图像执行 LoG 滤波的 Python 代码

**图 7.29** 输入图像的 LoG 滤波结果

## 推断

- 输入图像显示了从黑到白的强度级别变化。LoG 滤波器提取了输入图像的边缘。

####### 实验 7.12：拉普拉斯算子：各向同性算子

本实验的目标是证明拉普拉斯算子是一个各向同性算子。一个算子如果在图像的所有方向上都同样良好地应用，则它是各向同性算子。该算子对特定方向没有偏向。用于证明拉普拉斯是各向同性算子的 Python 代码如图 7.30 所示，相应的输出如图 7.31 所示。

## 推断

- 拉普拉斯算子应用于输入图像并显示输入图像的边缘信息。输入图像旋转了 45°。

```python
# Laplacian is an isotropic operator
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Generation of test image
img = np.zeros([256, 256])
img[98:158, 98:158] = 255
rows, cols = img.shape
M = cv2.getRotationMatrix2D((cols / 2, rows / 2), -45, 1)
img_45 = cv2.warpAffine(img, M, (cols, rows))
Laplacian_img = cv2.Laplacian(img, cv2.CV_64F)
Laplacian_img_45 = cv2.Laplacian(img_45, cv2.CV_64F)

plt.subplot(2, 2, 1), plt.imshow(img, cmap='gray'), plt.title('Input image'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 2), plt.imshow(img_45, cmap='gray'), plt.title('Rotated image'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 3), plt.imshow(Laplacian_img, cmap='gray', vmin=-255, vmax=255)
plt.title('Laplacian of input image'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 4), plt.imshow(Laplacian_img_45, cmap='gray', vmin=-255, vmax=255)
plt.title('Laplacian of rotated image'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 7.30 说明拉普拉斯算子是各向同性算子的 Python 代码

图 7.31 图 7.30 所示 Python 代码的结果

- 使用拉普拉斯算子获得了旋转图像的边缘。
- 结果表明拉普拉斯算子对特定方向没有偏向。因此，它是一个各向同性算子。

#### 7.3 通过阈值处理进行图像分割

图像阈值处理的目标是通过选择一些强度值将图像的像素划分为几个子集。阈值处理将灰度图像分割为二值图像。在阈值处理操作中，图像的每个像素都与阈值进行比较。如果像素值大于阈值，则输出像素值为高，否则像素值为低。选择阈值是一个具有挑战性的问题。本节讨论的不同类型的阈值处理包括 (1) 手动阈值处理，(2) 全局阈值处理，(3) 使用 OTSU 方法的阈值处理，(4) 自适应阈值处理，以及 (5) 迟滞阈值处理。

##### 7.3.1 手动阈值处理

在这种方法中，首先绘制输入图像的直方图。如果图像呈现双峰直方图，则可以执行合适的阈值操作以获得二值图像。

**实验 7.13：不使用内置函数的手动阈值处理**

在本实验中，输入图像是“cameraman”图像。对输入图像取直方图后，可以观察到图像呈现双峰直方图。可以选择接近“100”的阈值来分割图像或将灰度图像转换为二值图像。选择阈值“95”将输入灰度图像转换为二值图像。执行此任务的 Python 代码如图 7.32 所示，相应的输出如图 7.33 所示。

```python
# Segmentation using thresholding operation
import cv2
import matplotlib.pyplot as plt

# Step 1: Reading the input image
img = cv2.imread('cameraman.tif', 0)

# Step 2: Fixing the threshold value
threshold_value = 95

# Step 3: Obtaining the binary image
img_thresh = img > threshold_value

# Step 4: Displaying the results
fig = plt.figure(figsize=(8, 8))
plt.subplot(2, 2, 1), plt.imshow(img, cmap='gray')
plt.title('Gray scale image'), plt.axis('off')
plt.subplot(2, 2, 2), plt.imshow(img_thresh, cmap='gray')
plt.title('Thresholded image'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 3), plt.hist(img.ravel(), bins=256, range=[0, 256])
plt.title('Histogram of input image')
plt.subplot(2, 2, 4), plt.hist(img_thresh.ravel(), bins=100, range=[0, 1])
plt.title('Histogram of thresholded image'), plt.xticks([0, 1])
plt.tight_layout()
```

图 7.32 执行手动阈值处理操作的 Python 代码

## 7.3 通过阈值进行图像分割

![](img/f88e6a966edb922bd0b2ae87662c6c4b_485_0.png)

**图 7.33** 手动阈值操作的结果

### 推论

从图 7.33 可以得出以下推论。

- 输入的“Cameraman”图像是一幅八位灰度图像。
- 输入图像的直方图呈现双峰分布。
- 手动选择阈值为“95”后，可以观察到结果图是一幅二值图像。
- 二值图像的直方图只有两个灰度级，即“0”或“1”。

###### 实验 7.14：使用计算机视觉库内置函数进行手动阈值处理

内置函数“cv2.threshold”可用于执行手动阈值操作。表 7.2 总结了“cv2.threshold”中可用的不同选项。在表 7.2 中，f(m, n) 代表输入图像，g(m, n) 代表输出图像。

在本实验中，读取输入的“cameraman”图像，并使用表 7.2 中给出的内置函数执行三种形式的阈值处理，即二值阈值处理、截断阈值处理和阈值化为零操作。

表 7.2 图像的不同阈值处理类型

| 序号 | 内置函数 | 表达式 | 含义 |
| :--- | :--- | :--- | :--- |
| 1 | cv2.THRESH_BINARY | $g(m,n) = \begin{cases} \text{max\_value}, & f(m,n) > th \\ 0, & \text{otherwise} \end{cases}$ | 如果像素值大于阈值，则将其设置为 255，否则为“0” |
| 2 | cv2.THRESH_BINARY_INV | $g(m,n) = \begin{cases} 0, & f(m,n) > th \\ \text{max\_value}, & \text{otherwise} \end{cases}$ | cv2.THRESH_BINARY 的反转情况 |
| 3 | cv.THRESH_TRUNC | $g(m,n) = \begin{cases} \text{threshold}, & f(m,n) > th \\ f(m,n), & \text{otherwise} \end{cases}$ | 如果像素值大于阈值，则将其截断为阈值 |
| 4 | cv.THRESH_TOZERO | $g(m,n) = \begin{cases} f(m,n), & f(m,n) > th \\ 0, & \text{otherwise} \end{cases}$ | 如果输入图像像素值小于阈值，则将其设置为零 |
| 5 | cv.THRESH_TOZERO_INV | $g(m,n) = \begin{cases} 0, & f(m,n) > th \\ f(m,n), & \text{otherwise} \end{cases}$ | cv.THRESH_TOZERO 的反转情况 |

执行此任务的 Python 代码如图 7.34 所示，相应的输出如图 7.35 所示。

### 推论

从本实验可以得出以下推论：

- 输入图像是八位灰度图像。选择的阈值为 95。
- 二值阈值处理和截断阈值处理产生二值图像。
- “阈值化为零”的结果是灰度图像。

```python
#Segmentation using different thresholding operation
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('cameraman.tif',0)
#Step 2: Fixing the threshold value
threshold_value=95
#Step 3: Performing different forms of thresholding
ret, thresh1 = cv2.threshold(img, threshold_value, 255, cv2.THRESH_BINARY)
ret, thresh2 = cv2.threshold(img, threshold_value, 255, cv2.THRESH_TRUNC)
ret, thresh3 = cv2.threshold(img, threshold_value, 255, cv2.THRESH_TOZERO)
#Step 4: Displaying the results
fig=plt.figure(figsize=(8,4)),plt.subplot(1,4,1),plt.imshow(img,cmap='gray')
plt.title('Input image'),plt.axis('off'),plt.subplot(1,4,2),plt.imshow(thresh1,cmap='gray')
plt.title('Binary thresholding'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),
plt.imshow(thresh2,cmap='gray'),plt.title('Truncated thresholding'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,4),plt.imshow(thresh3,cmap='gray')
plt.title('Thresholding to zero'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.34 执行不同类型阈值操作的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_487_0.png)

图 7.35 图 7.34 所示 Python 代码的结果

##### 7.3.2 Otsu 阈值法

Otsu 算法背后的主要思想是最小化类内方差或最大化类间方差，以确定最佳阈值。Otsu 方法假设灰度值呈双峰分布。

在特定阈值“T”下的类内方差表达式为

$$\sigma_w^2 = c_1\sigma_1^2 + (1-c_1)\sigma_2^2$$

在上述表达式中，$\sigma_1^2$ 和 $\sigma_2^2$ 分别是第一类和第二类的方差，$c_1$ 是阈值“T”处的累积和。因此，$\sigma_w^2$ 是两类方差的加权和。

在特定阈值“T”下的类间方差表达式为

$$\sigma_b^2 = c_1(1-c_1)(\mu_1 - \mu_2)^2$$

在上述表达式中，$\sigma_b^2$ 代表类间方差，$\mu_1$ 和 $\mu_2$ 分别是类 1 和类 2 的均值。

假设图像的灰度范围为 $i = 0, 1, 2, ..., L - 1$，灰度为“k”的像素数为 $n_k$，则图像中的总像素数为

$$N = \sum_{k=0}^{L-1} n_k$$

灰度级“k”出现的概率为

$$p_k = \frac{n_k}{N}$$

灰度阈值“T”可用于将图像的灰度级分为两部分：$C_1 = (0, 1, 2, ..., T)$，$C_2 = (T + 1, T + 2, ..., L - 1)$，则类 $C_1$ 和 $C_2$ 的概率和均值由下式给出

$$P_r(C_1) = \sum_{i=0}^{T} p_i = C_1$$

$$P_r(C_2) = \sum_{i=T+1}^{L-1} p_i = 1 - C_1$$

$$\mu_1 = \sum_{i=0}^{T} \frac{ip_i}{C_1}$$

$$\mu_2 = \sum_{i=T+1}^{L-1} \frac{ip_i}{1 - C_1}$$

类 $C_1$ 和 $C_2$ 的方差表达式为

$$\sigma_1^2 = \sum_{i=1}^{T} \frac{(i - \mu_1)^2 p_i}{C_1} \quad (7.24)$$

$$\sigma_2^2 = \sum_{i=T+1}^{L-1} \frac{(i - \mu_1)^2 p_i}{1 - C_1} \quad (7.25)$$

在特定阈值“$T$”下的类内方差表达式为

$$\sigma_w^2 = c_1 \sigma_1^2 + (1 - c_1) \sigma_2^2 \quad (7.26)$$

在特定阈值“$T$”下的类间方差表达式为

$$\sigma_b^2 = c_1 (1 - c_1) (\mu_1 - \mu_2)^2 \quad (7.27)$$

Otsu 算法的目标是最小化类内方差或最大化类间方差。最佳阈值是使 $\sigma_b^2(k^*)$ 最大化的值 $k^*$，其中

$$\sigma_b^2(k^*) = \max_{0 \le k \le L-1} \sigma_b^2(k) \quad (7.28)$$

因此，基于阈值的分割图像由下式给出

$$g(m,n) = \begin{cases} 1, & \text{if } f(m,n) \ge k^* \\ 0, & \text{if } f(m,n) < k^* \end{cases} \quad (7.29)$$

可分性度量表示为

$$\eta(k^*) = \frac{\sigma_b^2(k^*)}{\sigma^2(G)} \quad (7.30)$$

在上述表达式中，$\sigma^2(G)$ 代表全局方差。$\eta(k^*)$ 的值介于 0 和 1 之间。

总之，Otsu 方法考察背景和前景之间所有可能的阈值，计算两个聚类中每个聚类的方差，并选择使这些方差的加权和最小的值。

###### 实验 7.15：使用 Otsu 方法进行图像分割

本实验涉及用于图像分割的 Otsu 方法概念。使用 Otsu 算法执行图像分割的 Python 代码如图 7.36 所示，相应的输出如图 7.37 所示。

```python
# Image segmentation using Otsu method
import cv2
import matplotlib.pyplot as plt
img=cv2.imread('cameraman.tif',0)
ret2,th2 = cv2.threshold(img,0,255,cv2.THRESH_OTSU)
plt.subplot(1,2,1),plt.imshow(img,cmap='gray')
plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(th2,cmap='gray')
plt.title('Otsu Threshold = ${}$ output'.format(ret2)),
plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.36 使用 Otsu 阈值法进行图像分割

![](img/f88e6a966edb922bd0b2ae87662c6c4b_490_0.png)

图 7.37 Otsu 阈值法的结果

### 推论

从本实验可以得出以下推论：

- 输入图像是 8 位 Cameraman 图像。
- 基于 Otsu 算法执行阈值处理后，灰度图像被转换为二值图像。使用 Otsu 算法的阈值为 88。

##### 7.3.3 迟滞阈值

迟滞阈值由两个阈值定义，即 (1) 下阈值和 (2) 上阈值。高于上阈值的像素被分类为对象，低于下阈值的像素被视为背景。介于下阈值和上阈值之间的像素仅在与其他对象像素相邻时才被分类为对象。

## 使用滞后阈值进行图像分割

```python
import matplotlib.pyplot as plt
from skimage import filters
import cv2
#步骤 1：读取输入图像
img=cv2.imread('coin_single1.jpg',0)
#步骤 2：使用 Sobel 算子进行边缘检测
edges = filters.sobel(img)
#步骤 3：定义低阈值和高阈值
low, high = 0.02, 0.18
lowt = (edges > low).astype(int)
hight = (edges > high).astype(int)
#步骤 4：执行滞后阈值处理
img_out= filters.apply_hysteresis_threshold(edges, low, high)
plt.subplot(1,2,1),plt.imshow(img,cmap='gray')
plt.title('输入图像'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(img_out,cmap='gray')
plt.title('输出图像'),plt.axis('off')
plt.tight_layout()
```

图 7.38 执行滞后阈值操作的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_491_0.png)

图 7.39 图像滞后阈值处理的结果

###### 实验 7.16：使用滞后阈值进行图像分割

本实验涉及使用滞后阈值进行图像分割。图 7.38 展示了使用“scikit”库中内置函数执行滞后阈值处理的 Python 代码，相应的输出结果如图 7.39 所示。

## 推论

从本实验中可以观察到以下推论：

- 输入图像是“单枚硬币”图像。对于此图像，低阈值固定为 0.02，高阈值固定为 0.18。
- 基于上述阈值执行滞后阈值处理后，可以观察到前景与背景被分离。

##### 7.3.4 自适应阈值

全局阈值对图像中的所有像素使用固定的阈值值。如果图像不同区域具有不同的光照条件，全局阈值将无法正常工作。在自适应阈值中，输入图像被划分为区域或局部邻域。每个像素的阈值值根据其局部邻域内的强度值范围计算得出。因此，在自适应阈值处理中，阈值值是针对图像的较小区域动态计算的。自适应阈值处理大致可分为 (1) 自适应均值阈值处理和 (2) 自适应高斯阈值处理。在自适应均值阈值处理中，阈值值通过取窗口内像素值的均值来计算。在自适应高斯阈值处理中，阈值值通过取邻域区域内像素值的加权和来计算，其中权重使用高斯窗口技术分配。

###### 实验 7.17：图像的自适应阈值处理

本实验的目标是对输入图像执行自适应阈值处理。本实验讨论的两种自适应阈值处理方法是自适应均值阈值处理和自适应高斯阈值处理。使用计算机视觉库中可用的内置函数“adaptiveThreshold”来执行自适应阈值处理。执行上述任务的 Python 代码如图 7.40 所示，相应的输出结果如图 7.41 所示。

```python
# 使用自适应阈值进行图像分割
import matplotlib.pyplot as plt
import cv2
img=cv2.imread('coin_single1.jpg',0); #读取输入图像
#自适应均值阈值
img_out1= cv2.adaptiveThreshold(img,255,cv2.ADAPTIVE_THRESH_MEAN_C,
cv2.THRESH_BINARY,21,10)
#自适应高斯阈值
img_out2 = cv2.adaptiveThreshold(img,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
cv2.THRESH_BINARY,21,10)
#显示结果
plt.subplot(1,3,1),plt.imshow(img,cmap='gray'),plt.title('输入图像'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,3,2),plt.imshow(img_out1,cmap='gray'),plt.title('AMT 输出'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,3,3),plt.imshow(img_out2,cmap='gray')
plt.title('AGT 输出'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.40 执行自适应阈值处理的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_493_0.png)

图 7.41 自适应阈值处理的结果

## 推论

从本实验中，可以得出以下推论：

- 输入图像是“硬币图像”。对输入图像执行了两种类型的自适应阈值处理。
- 本示例中使用的自适应阈值算法是自适应均值阈值和自适应高斯阈值。
- 选择的块大小为 9，用于从均值或加权均值中减去的常数值选择为 3。

#### 7.4 基于区域的图像分割

基于区域的方法试图将图像分割成连通的、不相交的区域，使得它们的并集构成整个图像。将图像划分为区域是基于某个逻辑谓词，该谓词对每个区域为真，但对它们的任何并集为假。

##### 7.4.1 区域生长算法

区域生长算法从一个或一组像素开始，这些像素被称为种子像素。将种子像素与相邻像素进行比较。如果相邻像素满足某些条件，则将其添加到组中，否则不添加。此过程持续进行，直到没有更多相邻像素可以添加到组中。

###### 实验 7.18：用于图像分割的区域生长方法

本实验的目标是在 Python 环境中实现用于图像分割的区域生长方法。为此，将“cameraman”图像视为灰度输入图像。种子点位置固定为 (150, 90)。执行使用区域生长方法进行图像分割的 Python 代码如图 7.42 所示，相应的输出结果如图 7.43 所示。

```python
# 使用区域生长方法进行图像分割
import matplotlib.pyplot as plt
import cv2
import numpy as np
img = cv2.imread('cameraman.tif', 0);# 读取输入图像
seed_point = (150, 90);# 设置种子点
# 定义 4-连通性
neighbors = [(0, 1), (1, 0), (-1, 0), (0, -1)]
region_threshold = 95
region_size = 1
region_mean = float(img[seed_point])
growth_points = [seed_point];# 初始化生长点列表
# 标记数组，指示像素是否已被分割
segmented_img = np.zeros_like(img)
#区域生长算法
while len(growth_points) > 0:
    new_points = []
    for point in growth_points:
        for neighbor in neighbors:
            # 计算相邻像素的位置
            x_new = point[0] + neighbor[0]
            y_new = point[1] + neighbor[1]
            # 检查相邻像素是否超出图像边界
            if x_new < 0 or y_new < 0 or x_new >= img.shape[0] or y_new >= img.shape[1]:
                continue
            # 检查相邻像素是否已被分割
            if segmented_img[x_new, y_new]:
                continue
            pixel_value = img[x_new, y_new]
            if abs(pixel_value - region_mean) < region_threshold:
                segmented_img[x_new, y_new] = True
                region_size += 1
                region_mean = (region_mean * (region_size - 1) + pixel_value) / region_size
                new_points.append((x_new, y_new))
    growth_points = new_points
#显示结果
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('输入图像'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(segmented_img,cmap='gray')
plt.title('分割后的图像'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.42 执行使用区域生长方法进行图像分割的 Python 代码

## 推论

从本实验中可以得出以下推论：

- 输入图像是八位 256 × 256 灰度图像。
- 使用区域生长方法对输入图像进行分割，以获得分割后的图像。
- 分割后的图像是二值图像，其灰度级为“0”或“1”。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_495_0.png)

**图 7.43** 图 7.42 所示 Python 代码的结果

- 为此测试图像选择的种子点是 (150,90)，选择的“region_threshold”值是 95。这两个因素都会影响算法的性能。

**任务：** 通过将区域阈值选择为 110 来重复上述实验，并评论观察到的结果。

##### 7.4.2 基于分水岭的图像分割

分水岭分割是一种基于区域的图像分割技术。分水岭算法将图像视为地形图。它将像素的亮度视为其高度。深色像素代表山谷。放置在由共同分水岭线包围的任何像素上的水会向下流向共同的局部强度最小值。流向共同最小值的像素形成一个集水盆地，它代表一个分割区域。分水岭变换计算集水盆地和分水岭线（山脊线），其中集水盆地对应于图像区域，山脊线与区域边界相关。

###### 实验 7.19：基于分水岭算法的图像分割

本实验讨论了在 Python 环境中实现分水岭算法。为此，读取输入测试图像，然后使用分水岭算法进行分割。内置函数在“scikit-learn”库中可用。Python 代码中使用的内置函数如表 7.3 所示。执行分割任务的 Python 代码如图 7.44 所示，相应的输出结果如图 7.45 所示。

### 推论

从本实验中，可以观察到以下推论：

- 测试图像包含不同的硬币。首先，使用“拉普拉斯算子”获取边缘信息。

#### 7.4 基于区域的图像分割

表 7.3 基于分水岭分割中使用的内置函数

| 序号 | 内置函数 | 库 | 用途 |
| :--- | :--- | :--- | :--- |
| 1 | Laplace | Skimage.Filters | 从输入图像中提取边缘信息 |
| 2 | Watershed | Skimage.Segmentation | 使用分水岭算法对图像进行分割 |

```python
#Watershed algorithm based image segmentation
import cv2
import matplotlib.pyplot as plt
import numpy as np
from skimage.filters import laplace
from skimage import segmentation
img=cv2.imread('coins.jpg',0);#Step 1: Read the input image
elevation_map=laplace(img);#Step 2: Extract the edge information
markers=np.zeros_like(img);#Step3: Define the markers
markers[img<100]=1
markers[img>125]=2
#Step 4: Perform watershed based segmentation
segmented_img=segmentation.watershed(elevation_map,markers)
#Step 5: Displaying the results
plt.subplot(1,3,1),plt.imshow(img,cmap='gray')
plt.title('Input image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,2),plt.imshow(elevation_map,cmap='gray')
plt.title('Edge map'),plt.xticks([]),plt.yticks([])
plt.subplot(1,3,3),plt.imshow(segmented_img,cmap='gray')
plt.title('Segmented image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.44 使用分水岭算法进行分割的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_496_0.png)

图 7.45 图 7.44 所示 Python 代码的运行结果

- 定义了分水岭算法的标记。定义标记后，使用分水岭算法对输入图像进行分割。
- 结果表明前景和背景被分离，分割任务成功完成。

#### 7.5 基于聚类的分割

聚类算法将数据划分为具有相似值的像素簇。本节讨论的两种聚类算法包括：(1) K-均值聚类算法和 (2) 模糊 C-均值聚类算法。

##### 7.5.1 K-均值聚类算法

在“K-均值”聚类算法中，像素值被绘制为数据点，并随机选择“k”个点作为簇的中心。每个像素根据最近的质心被分配到一个簇。然后，质心被重新定位到每个簇的均值，并重复该过程，每次迭代都重新定位质心，直到簇稳定下来。K-均值算法的目标函数由下式给出

$$J = \sum_{i=1}^{n} \sum_{k=1}^{K} w_{ik} x^i - \mu_k^2$$

在上述表达式中，第一个求和是针对数据点的数量，第二个求和是针对簇的数量；$\mu_k$ 代表簇中心。从表达式 (7.31) 可以解释为，通过计算数据点 $x_i$ 到簇质心的平方距离之和，将其分配给最近的簇。

在公式 (7.31) 中

$$w_{ik} = \begin{cases} 1, & \text{数据点属于簇 } k \\ 0, & \text{其他情况} \end{cases}$$

上述表达式也可以写成

$$w_{ik} = \begin{cases} 1, & \text{如果 } k = \text{argmin}_j x^i - \mu_j^2 \\ 0, & \text{其他情况} \end{cases}$$

###### 实验 7.20：用于图像分割的 K-均值聚类算法

本实验旨在 Python 环境中实现用于图像分割的 K-均值聚类算法。为此，读取一张灰度图像，该图像包含四枚硬币。将此输入图像通过 K-均值聚类算法处理。“k”的值分别设置为 2、3、4、5 和 6。迭代次数固定为 10。图 7.46 显示了针对不同“k”值执行 K-均值算法图像分割任务的 Python 代码，相应的输出如图 7.47 所示。

#### 推论

从本实验中可以观察到以下推论：

- 输入到 K-均值聚类算法的图像是灰度图。
- 输入图像包含面值为 1、5 和 10 的四枚硬币。
- 输入图像通过 K-均值聚类算法处理，k 值分别为 2、3、4、5 和 6。
- 当 k = 2 时，分割后的图像中看不到硬币的面值。随着“k”值的增加，硬币的面值出现在输出图像中。

```python
# k means clustering algorithm
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Reading the input image
image=cv2.imread('coin_testimg3.jpg',0)
fig=plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(image,cmap='gray')
plt.title('Input image'),plt.xticks([]),plt.yticks([])
# Reshape the image to a 2D array of pixels
pixels = image.reshape((-1, 3))
# Convert the data type to float32
pixels = np.float32(pixels)
# Define the criteria (stopping criteria for the k-means algorithm)
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 50, 0.82)
k = [2,3,4,5,6]
for i in range(len(k)):
    # Perform K-Means clustering
    _, labels, centers = cv2.kmeans(pixels, k[i], None, criteria, 10,
    cv2.KMEANS_RANDOM_CENTERS)
    # Convert back to 8-bit values
    centers = np.uint8(centers)
    # Map the pixel values to their respective centers
    segmented_image = centers[labels.flatten()]
    segmented_image = segmented_image.reshape(image.shape)
    plt.subplot(2,3,i+2),plt.imshow(segmented_image,cmap='binary')
    plt.title('Segmented with k = {}'.format(k[i]))
    plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.46 使用 K-均值聚类算法进行分割的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_499_0.png)

图 7.47 使用 K-均值聚类算法分割后的图像

##### 7.5.2 模糊 C-均值聚类算法

在 K-均值聚类算法中，数据点完全属于一个簇，而在模糊 C-均值聚类算法中，数据点可以以一定的可能性属于多个簇。模糊 C-均值聚类涉及两个过程：(1) 计算簇中心；(2) 使用某种形式的欧几里得距离将数据点分配给簇中心。重复上述两个步骤，直到簇中心稳定。该算法类似于 K-均值聚类，但它通过允许数据点属于多个簇，融入了模糊集的部分隶属概念。模糊 C-均值算法的目标函数由下式给出

$$J = \sum_{i=1}^{n} \sum_{j=1}^{K} \mu_{ij} \| x^i - c_j \|^2$$

在上述表达式中，$\mu_{ij}$ 表示像素或数据点对簇中心的模糊隶属度。当靠近相应簇质心的像素被赋予较高的隶属度值，而远离质心的像素被赋予较低的隶属度值时，目标函数可以达到全局最小值。

###### 实验 7.21：使用模糊 C-均值聚类算法进行图像分割

本实验使用模糊 C-均值聚类方法来实现图像分割。图 7.48 显示了对输入测试图像“rice.tif”（一张 256 × 256 的灰度图像）执行模糊 C-均值聚类算法的 Python 代码，相应的输出如图 7.49 所示。

```python
#Fuzzy C-means clustering
import numpy as np
import matplotlib.pyplot as plt
import cv2
import skfuzzy as fuzz
img=cv2.imread('rice.tif',0);#Reading the input image
pixels = img.reshape(-1, 1);# Reshape the image into a 1D array
n_clusters = 2
# Apply fuzzy C-means clustering
cntr, u, u0, d, jm, p, fpc = fuzz.cluster.cmeans(
    pixels.T, n_clusters, 2, error=0.001, maxiter=1000, init=None)
# Get the cluster membership for each pixel
cluster_membership = np.argmax(u, axis=0)
# Reshape the clustered data back to the original image shape
segmented_image = cluster_membership.reshape(img.shape)
plt.subplot(1,2,1),plt.imshow(img,cmap='gray')
plt.title('Input image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),plt.imshow(segmented_image,cmap='gray')
plt.title('Segmented image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 7.48 执行模糊 C-均值聚类的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_500_0.png)

图 7.49 模糊 C-均值聚类的结果

## 推论

从本实验中可以观察到以下推论：

-   输入图像是一张256 × 256的灰度“大米”图像。选择的聚类数为2。
-   使用“Scikit-Fuzzy”库来实现模糊C均值聚类算法。
-   使用内置函数“fuzz.cluster.cmeans”来实现模糊C均值聚类算法。该函数的输入是数据点、聚类数、应用于隶属度函数的数组指数、用于停止准则的误差以及最大迭代次数。
-   如果初始条件为“None”，则算法会随机初始化。
-   从输入和分割后的图像可以观察到，输入图像使用模糊C均值聚类算法得到了正确的分割。

##### 7.5.3 基于均值漂移算法的图像分割

均值漂移算法属于基于密度的聚类。这里的密度指的是概率密度函数。给定一组来自未知概率分布的数据点，密度估计是指估计给定数据密度函数的问题。密度估计大致可分为参数化和非参数化两类。参数化密度估计是一种基于模型的方法。参数化方法的优点在于，可以使用少量数据进行值的估计。在非参数化方法中，不对数据的分布做任何假设。密度仅基于可用数据进行估计。均值漂移（MS）算法是一种非参数化迭代方法，由Fukunaga和Hostetler提出，用于通过给定数据集的核密度估计来定位概率密度函数的众数。Cheng对该算法进行了推广，以说明均值漂移算法是在用阴影核构建的曲面上进行的众数寻找过程。均值漂移算法通过迭代地将每个数据点移动到其邻近点的加权平均值，以找到估计概率密度函数的稳定点。均值漂移算法可用作聚类工具，其中每个众数代表一个簇。与k均值聚类方法相比，均值漂移算法不需要事先知道簇的数量，并且对簇的形状没有假设。均值漂移算法可应用于图像分割、目标跟踪、边缘检测和信息融合应用。均值漂移算法涉及的步骤总结如下：

1.  给定特征空间中“N”个数据的分布，将 $m_i = f_i$ 设置为每个数据“$i$”的初始均值。
2.  对每个均值 $m_i$ 重复以下步骤：
    (a) 在 $m_i$ 周围放置大小为 $W$ 的窗口。
    (b) 计算窗口内的质心（$m$）。设置 $m_i = m$。
    (c) 如果 $m_i$ 的偏移量小于阈值，则停止。
3.  将所有具有相同众数的像素标记为属于同一个簇。

均值漂移算法中的基本参数是带宽，它决定了簇的数量。带宽指的是计算均值所跨越的窗口大小。选择带宽的一些常见方法有：(1) Scott法则，(2) Silverman法则，以及 (3) 专家知识。Scott法则选择与数据标准差成比例的带宽。Silverman法则选择与数据中位数四分位距成比例的带宽。专家知识法则则是利用丰富的领域特定信息手动选择带宽。Python的“sklearn”模块提供了基于最近邻分析的“estimate_bandwidth”函数。

###### 实验 7.22：均值漂移算法的实现

本实验探讨了在Python环境中实现均值漂移算法进行图像分割。首先，读取输入测试图像；然后将其通过均值漂移算法以获得分割后的图像。执行此任务的Python代码如图7.50所示，相应的输出如图7.51所示。

## 推论

从本实验中可以观察到以下推论：

-   使用“sklearn.cluster”中的“estimate_bandwidth”函数，基于数据子集找到合适的带宽。较小的带宽会导致许多小簇，而较大的带宽可能会合并不同的簇。

```python
# Mean Shift algorithm for image segmentation
import cv2
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import MeanShift, estimate_bandwidth
img=cv2.imread('coin_testimg3.jpg');#Read the input image
imgShape = img.shape
flat_image = img.reshape((-1,3));# flatten the image
flat_image = np.float32(flat_image)
#Mean shift algorithm
bandwidth = estimate_bandwidth(flat_image, quantile=.5, n_samples=10)
ms = MeanShift(bandwidth = bandwidth, bin_seeding=True)
ms.fit(flat_image)
labels=ms.labels_
segments = np.unique(labels)
seg_img = np.reshape(labels, imgShape[:2])
#Displaying the result
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.xticks([]),plt.yticks([])
plt.title('Input Image'),plt.subplot(1,2,2),plt.imshow(seg_img,cmap='gray'),plt.xticks([]),
plt.yticks([]),plt.title('Segmented Image with Segments (N) = ${}$'.format(segments.shape[0]))
plt.tight_layout()
```

图 7.50 执行均值漂移算法的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_503_0.png)

图 7.51 基于均值漂移算法的分割结果

-   Bin-seeding是计算均值漂移的一种更快方法。如果设置为true，则在网格中放置初始种子点，从而减少收敛所需的迭代次数。
-   输入图像有四个不同大小的硬币。将其应用于均值漂移算法。均值漂移算法将图像分为两个部分，一个对应于前景（硬币），另一个对应于背景。

##### 7.5.4 基于SLIC算法的图像分割

SLIC代表简单线性迭代聚类。其目标是根据图像平面上的颜色相似性和邻近性，将图像像素聚类为段（簇）。该算法受到k均值算法的启发，与k均值类似，SLIC以期望的段数 $K$ 作为输入。对于具有 $N$ 个像素的图像，每个段的近似大小因此为 $N/K$ 个像素。在每个网格间隔 $S = \sqrt{\frac{N}{k}}$ 处，会有一个大致等大小的段中心“C”。

段中心“$C_k$”表示为一个5维向量 $[R_k, G_k, B_k, x_k, y_k]$，其中 $k = 1, 2, ..., K$。

在SLIC算法中，第一步是在图像平面上规则采样“$K$”个段中心，并将其移动到 $3 \times 3$ 邻域中梯度最低位置对应的位置。之后，根据距离将每个图像像素分配给其中一个段，即计算像素“$i$”到所有段中心的距离，并将该像素分配给其中心到“$i$”距离最低的段。该算法假设与某个段相关联的像素位于该段中心在xy平面上 $2S \times 2S$ 的区域内。在所有像素都与最近的簇中心关联后，计算新的中心作为属于该簇的所有像素的平均 $[R, G, B, x, y]$ 向量。这种将像素与最近簇中心关联并重新计算中心的过程会迭代重复，直到收敛。

```python
#SLIC Image segmentation
import cv2
import matplotlib.pyplot as plt
from skimage import segmentation
img=cv2.imread('coin_testimg3.jpg')
labels = segmentation.slic(img,n_segments=10,compactness=15.0,enforce_connectivity=True)
seg_img = segmentation.mark_boundaries(img, labels,(1,0,1),(1,0,1),mode='thick')
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.xticks([]),plt.yticks([])
plt.title('Input Image'),plt.subplot(1,2,2),plt.imshow(seg_img,cmap='gray'),plt.xticks([]),
plt.yticks([]),plt.title('Segmented Image')
plt.tight_layout()
```

**图 7.52** 使用SLIC算法执行图像分割的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_504_0.png)

**图 7.53** 图7.52所示Python代码的结果

###### 实验 7.23：用于图像分割的SLIC算法

本实验的目的是在Python环境中使用SLIC算法执行图像分割。“sci-kit”库有内置函数“slic”来实现SLIC算法。使用“SLIC”算法执行图像分割的Python代码如图7.52所示，相应的输出如图7.53所示。

## 推论

从本实验中可以得出以下推论：

-   SLIC算法通过根据像素在图像平面上的颜色相似性和邻近性进行聚类来生成超像素。
-   紧凑度参数控制超像素的形状。
-   较高的值使超像素形状更规则，较低的值使超像素更好地贴合边界，使其形状不规则。
-   紧凑度参数固定为15。
-   从结果中，可以观察到“过分割”的结果。

#### 7.6 基于主动轮廓的图像分割

主动轮廓模型是感兴趣区域分割中最成功的方法之一。它也被称为蛇模型。Kass 等人将主动轮廓模型定义为一条弹性曲线，它在内力和外力的影响下，在图像的空间域中移动。内力根据轮廓的几何特性计算，外力根据图像数据计算，从而使蛇模型能够贴合物体边界。内力负责收缩和平滑蛇模型，外力负责将蛇模型拉向轮廓点。主动轮廓模型基于能量最小化技术。主动轮廓模型大致可分为（1）基于边缘的主动轮廓模型和（2）基于区域的主动轮廓模型。基于边缘的模型使用图像梯度迫使主动轮廓向期望的物体边界移动。基于区域的主动轮廓模型使用图像统计信息吸引主动轮廓向物体边界移动。当存在弱边缘时，基于区域的模型更鲁棒，对初始化不太敏感，但计算成本比基于边缘的模型更高。

传统的蛇模型是一条曲线 $v(s) = [x(s), y(s)]$，其定义旨在最小化由以下方程给出的能量：

$$E = \int_{0}^{1} \left[ E_{int}(v(s)) + E_{ext}(v(s)) \right] ds \quad (7.35)$$

其中

$$E_{int}(v(s)) = \frac{1}{2} \alpha |v'(s)| + \beta |v''(s)| \quad (7.36)$$

在上述方程 (7.36) 中，$\alpha$ 和 $\beta$ 是分别控制蛇模型张力和刚度的权重，应用于 $v(s)$ 的一阶和二阶导数。外部能量从图像中获得。外部能量的表达式为：

$$E_{ext}(x,y) = -|\nabla(G_{\sigma}(x,y) * I(x,y))|^2 \quad (7.37)$$

在上述表达式 (7.37) 中，$G_{\sigma}(x,y)$ 代表高斯函数，用于平滑图像，$\nabla$ 是梯度算子。

最小化外部和内部能量的蛇模型应满足以下欧拉方程：

$$\alpha v''(s) - \beta v''''(s) - \nabla E_{ext} = 0 \quad (7.38)$$

上述方程可视为一种力平衡，其中内力负责收缩和平滑蛇模型，外力负责将蛇模型拉向轮廓点。主要挑战在于决定初始轮廓。为了获得更好的分割结果，初始轮廓必须设计在期望轮廓附近。

##### 实验 7.24：基于主动轮廓的图像分割

在本实验中，读取输入的“硬币”图像。然后将其通过高斯滤波器以平滑输入图像。接着，为主动轮廓模型定义一个初始轮廓以执行图像分割。程序中使用的内置函数列于表 7.4。

使用主动轮廓方法执行图像分割的 Python 代码如图 7.53 所示，相应的输出如图 7.54 所示。

表 7.4 主动轮廓图像分割方法中使用的内置函数列表

| 序号 | 内置函数 | 库 | 用途 |
|---|---|---|---|
| 1 | Gaussian | skimage.filters | 对输入图像执行高斯平滑。平滑程度由标准差 (σ) 控制 |
| 2 | active_contour | skimage.segmentation | 使用主动轮廓方法执行图像分割 |
| 3 | Imread | Computer vision (cv2) | 读取输入图像 |
| 4 | Imshow | Matplotlib | 显示图像 |

```
# Active Contour model for image segmentation
import cv2
import numpy as np
import matplotlib.pyplot as plt
import skimage.segmentation as seg
from skimage.filters import gaussian
img=cv2.imread('coin_single1.jpg');#Read the input image
img1 = gaussian(img, sigma=2, preserve_range=False);#Perform Gaussian smoothing
#define the initial contour
def circle_points(resolution, center, radius):
    radians = np.linspace(0, 2*np.pi, resolution)
    c = center[1] + radius*np.cos(radians)#polar co-ordinates
    r = center[0] + radius*np.sin(radians)
    return (np.array([c, r]).T)
points = circle_points(200, [480, 540], 470)[:-1]
snake = seg.active_contour(img1, points);#Applying the active contour
#Displaying the results
fig,(ax1,ax2,ax3) = plt.subplots(nrows=1, ncols=3)
ax1.imshow(img, cmap='gray'),ax1.set_title('Input Image'),ax1.axis('off')
ax2.imshow(img1,cmap='gray'),ax2.set_title('Smoothened Image'),ax2.axis('off')
ax3.imshow(img,cmap='gray'),ax3.set_title('Active Contour output')
ax3.plot(points[:, 0], points[:, 1], '--r', lw=3)
ax3.plot(snake[:, 0], snake[:, 1], '-b', lw=3),ax3.axis('off')
plt.tight_layout()
```

图 7.53 使用主动轮廓模型执行图像分割的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_507_0.png)

图 7.54 图像分割结果

## 推断

从图 7.54 可以得出以下推断：

- 输入图像是“硬币”图像。红色圆圈代表用户指定的初始轮廓。
- 蓝色轮廓代表主动轮廓模型的结果。
- 红色轮廓被主动轮廓模型吸引向硬币边界。最终结果显示为蓝色。

##### 实验 7.25：验证主动轮廓模型中的高斯平滑

本实验试图验证高斯平滑操作在主动轮廓模型中的重要性。为此，输入图像未经高斯平滑处理直接传递给主动轮廓模型。将输入图像传递给主动轮廓模型的 Python 代码如图 7.56 所示，相应的结果如图 7.57 所示。

## 推断

从本实验可以观察到以下推断：

- 从图 7.56 可以观察到，执行输入图像高斯平滑的代码已被移除。
- 在图 7.57 中，红色代表初始轮廓，蓝色代表图像分割结果。
- 从图 7.57 可以观察到，轮廓需要被有效地拉向图像边界。
- 高斯平滑是基于主动轮廓的图像分割中获得有效分割结果的基本组成部分。

##### 实验 7.26：验证不良初始边界选择的影响

本任务的目标是分析初始边界选择不当对主动轮廓模型性能的影响。为此，初始轮廓被定义在硬币图像内部。执行此任务的 Python 代码如图 7.58 所示，相应的输出如图 7.59 所示。

```
# Active Contour model without Gaussian filtering for image segmentation
import cv2
import numpy as np
import matplotlib.pyplot as plt
import skimage.segmentation as seg
img=cv2.imread('coin_single1.jpg');#Read the input image
#Define the initial contour
def circle_points(resolution, center, radius):
    radians = np.linspace(0, 2*np.pi, resolution)
    c = center[1] + radius*np.cos(radians)#polar co-ordinates
    r = center[0] + radius*np.sin(radians)
    return (np.array([c, r])).T
points = circle_points(200, [480, 540], 470)[:-1]
snake = seg.active_contour(img, points);#Applying the active contour
#Displaying the results
fig,(ax1,ax2) = plt.subplots(nrows=1, ncols=2)
ax1.imshow(img, cmap='gray'),ax1.set_title('Input Image'),ax1.axis('off')
ax2.imshow(img,cmap='gray'),ax2.set_title('Active Contour output')
ax2.plot(points[:, 0], points[:, 1], '--r', lw=3)
ax2.plot(snake[:, 0], snake[:, 1], '-b', lw=3),ax2.axis('off')
plt.tight_layout()
```

图 7.56 使用主动轮廓模型执行图像分割的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_508_0.png)

图 7.57 图 7.56 所示 Python 代码的结果

## 推断

从图 7.58 和 7.59 可以得出以下推断：

- 从图 7.58 可以观察到，初始边界半径减小了。半径现在是 230。
- 由于初始轮廓在图像内部，主动轮廓模型无法正确分割图像。

## 初始轮廓选择的重要性

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import skimage.segmentation as seg
from skimage.filters import gaussian

img = cv2.imread('coin_single1.jpg')  # 读取输入图像
img1 = gaussian(img, sigma=2, preserve_range=False)  # 执行高斯平滑

# 定义初始轮廓
def circle_points(resolution, center, radius):
    radians = np.linspace(0, 2*np.pi, resolution)
    c = center[1] + radius*np.cos(radians)  # 极坐标
    r = center[0] + radius*np.sin(radians)
    return np.array([c, r]).T

points = circle_points(200, [480, 540], 230)[:-1]
snake = seg.active_contour(img1, points)  # 应用主动轮廓

# 显示结果
fig, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)
ax1.imshow(img, cmap='gray')
ax1.set_title('Input Image')
ax1.axis('off')
ax2.imshow(img, cmap='gray')
ax2.set_title('Active Contour output')
ax2.plot(points[:, 0], points[:, 1], '--r', lw=3)
ax2.plot(snake[:, 0], snake[:, 1], '-b', lw=3)
ax2.axis('off')
plt.tight_layout()
```

**图 7.58** 初始轮廓选择不当的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_509_0.png)

**图 7.59** 图7.58所示Python代码的运行结果

- 应用主动轮廓模型程序后，最终轮廓以红色显示。由此可以推断，硬币图像未被正确分割。
- 从此实验可以推断，要获得有效的分割结果，合适的初始轮廓是必要的。
- 对于硬币图像的有效分割，初始轮廓的“膨胀效应”并未发生。

#### 7.7 Chan–Vese图像分割方法

Chan–Vese模型是基于Mumford–Shah模型的全局区域信息的分段常数近似。Chan–Vese模型假设每个区域在灰度强度上是均匀的，并使用区域内灰度强度的平均值作为区域描述符，生成一个将形状模型拉向感兴趣区域的力。Chan–Vese模型基于边缘函数，在期望的边缘处停止演化曲线。Chan–Vese模型将输入图像划分为低区域内方差的前景（$\Omega_1$）和背景（$\Omega_2$），并由平滑的闭合轮廓分隔。Chan–Vese算法的数学模型由下式给出

$$E = \mu |C| + \lambda_1 \int_{\Omega_1} (u_0(X) - c_1)^2 dx + \lambda_2 \int_{\Omega_2} (u_0(X) - c_2)^2 dx \quad (7.39)$$

在上述方程中，$c_1$和$c_2$分别代表$\Omega_1$和$\Omega_2$内的平均强度水平。方程中，$\mu$、$\lambda_1$和$\lambda_2$是用户定义的参数。$u_0$代表输入图像，“$C$”代表两个区域之间的边界。最优分割对应于式(7.39)中表达式的全局最小值。

##### 实验7.27：Chan–Vese图像分割方法

本实验重点使用Chan–Vese算法对“硬币”图像进行分割。执行分割任务的Python代码如图7.60所示，相应的输出如图7.61所示。Chan–Vese分割算法是一种迭代分割算法。在本实验中，迭代次数固定为200。$\lambda_1$和$\lambda_2$的典型值为1。“$\mu$”的值在0到1之间。在处理定义不清的轮廓时，较高的“$\mu$”值更可取。“init-level_set”定义了算法使用的起始水平集。内置函数中可用的自定义水平集有“checkerboard”、“disk”和“small disk”。“checkerboard”初始水平集收敛速度快，但可能无法检测到隐式边缘。“disk”初始水平集稍慢，但更可能检测到隐式边缘。乘法因子（dt）用于加速算法。较高的“dt”值可能会以收敛为代价加快算法速度。“tol”项表示迭代之间的水平集变化容差。如果“extended_output”设置为true，则返回值将是一个包含三个返回值的元组。如果设置为false，则只返回“分割数组”。

```python
import cv2
import matplotlib.pyplot as plt
from skimage.segmentation import chan_vese

# 读取输入图像
img = cv2.imread('coin_testimg10.jpg', 0)

# 应用Chan-Vese算法
cv = chan_vese(img, mu=0.09, lambda1=1, lambda2=1, tol=1e-3, max_num_iter=100,
              dt=0.2, init_level_set="checkerboard", extended_output=True)

# 显示结果
plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title('Input image')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 2, 2)
plt.imshow(cv[1], cmap='gray')
plt.title('Output image')
plt.xticks([])
plt.yticks([])
plt.tight_layout()
```

**图 7.60** 使用Chan–Vese算法执行分割的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_511_0.png)

### 推论

从此实验可以得出以下推论：

- 输入图像是包含白色背景中硬币的图像。图像中的对象是硬币。
- 应用Chan–Vese算法后，可以观察到该算法将前景和背景分离。前景是对象，背景在此情况下是黑色的。

#### 7.8 形态学测地线主动轮廓

形态学蛇是一类图像分割算法，其行为类似于主动轮廓，例如测地线主动轮廓或无边缘主动轮廓。形态学蛇使用膨胀和腐蚀等算子，而传统的主动轮廓则使用图像数组上的偏微分方程。几何曲线被隐式表示为水平集，并基于几何计算进行演化。水平集指的是其函数值等于某个常数值的点变量集合。在几何模型中，曲线用零水平集ψ(x, y, t)表示。几何曲线在时间“t”上以速度函数在图像上演化，该速度函数由下式给出

$$\frac{\partial \psi}{\partial t} = c(k + V_0)|\nabla \psi|$$

在上述表达式中，“k”代表曲线的曲率，使其更平滑，参数$V_0$控制曲线的收缩或膨胀，$\nabla\psi$是水平集“$\psi$”的梯度。项$c(k + V_0)$决定了曲线沿其法线方向演化的速度。式(7.40)中因子“c”的表达式由下式给出

$$c = \frac{1}{1 + |\nabla(G_{\sigma} * I)|} \quad (7.41)$$

在上述表达式中，$\nabla(G_{\sigma} * I)$是高斯模糊图像的梯度。在式(7.40)中包含一个附加项，以便在曲线越过弱物体边界时将其拉回。包含附加项后，式(7.40)由下式给出

$$\frac{\partial\psi}{\partial t} = c(k + V_0)|\nabla\psi| + \nabla c \nabla\psi \quad (7.42)$$

形态学测地线主动轮廓算法有四个参数，即：(1) 预处理图像，(2) 气球力，(3) 平滑参数，以及 (4) 迭代次数。使用逆高斯梯度算子对图像进行预处理。气球力用于将初始轮廓向图像边缘膨胀或收缩。平滑参数用于将锯齿线转换为曲线。该算法迭代地改变初始轮廓，使其向图像的实际轮廓移动。

测地线主动轮廓模型的优点在于其能够在曲线演化过程中根据物体的形状改变曲线的拓扑结构。测地线主动轮廓模型在目标跟踪和运动检测等应用中很有用。

##### 实验7.28：形态学测地线主动轮廓

本实验探索使用形态学测地线主动轮廓方法进行图像分割。使用测地线主动轮廓方法在主动轮廓中执行膨胀效应的Python代码如图7.62所示，相应的结果如图7.63所示。

### 推论

从此实验可以得出以下推论：

- 输入图像是硬币图像。此输入图像首先进行高斯平滑，然后使用逆高斯梯度方法获得梯度图像。
- 初始轮廓以红色显示。初始轮廓小于要分割的硬币尺寸。
- 此处需要膨胀效应来移动初始轮廓以包裹硬币。
- 应用形态学测地线主动轮廓方法后的最终轮廓以蓝色显示。
- 从结果可以观察到，初始轮廓被扩展（膨胀效应）以包裹硬币。
- 获得上述结果所需的迭代次数为400。

## 形态学测地线活动轮廓算法
import cv2
import numpy as np
import matplotlib.pyplot as plt
from skimage.filters import gaussian
from skimage.segmentation import morphological_geodesic_active_contour, inverse_gaussian_gradient
img=cv2.imread('coin_single1.jpg',0);#读取输入图像
img1 = gaussian(img, sigma=3, preserve_range=False);#对输入图像进行平滑处理
gimg = inverse_gaussian_gradient(img1);#执行逆高斯梯度
init_ls = np.zeros(img.shape, dtype=np.int8);#定义初始轮廓
m,n=init_ls.shape
r=40
for i in range(0,m):
    for j in range(0,n):
        if(i-m/2)**2+(j-n/2)**2<r**2:
            init_ls[i,j]=1
#执行形态学测地线活动轮廓
ls = morphological_geodesic_active_contour(gimg, 400, init_ls,smoothing=3, balloon=1.2, threshold=0.9)

#显示结果
fig,(ax1,ax2,ax3,ax4) = plt.subplots(figsize=(12, 5),nrows=1, ncols=4)
ax1.imshow(img, cmap='gray'),ax1.set_title('输入图像'),ax1.set_xticks([]),ax1.set_yticks([])
ax2.imshow(img1,cmap='gray'),ax2.set_title('高斯平滑图像'),ax2.set_xticks([]),
ax2.set_yticks([]),ax3.imshow(gimg,cmap='gray'),ax3.set_title('逆高斯梯度')
ax3.set_xticks([]),ax3.set_yticks([]),ax4.imshow(img, cmap='gray'),
ax4.set_title('测地线活动轮廓输出'),ax4.contour(init_ls,colors='r'),
ax4.contour(ls, colors='b'),ax4.set_xticks([]),ax4.set_yticks([])
plt.tight_layout()

图 7.62 执行形态学测地线活动轮廓的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_513_0.png)

图 7.63 形态学测地线活动轮廓方法的结果

##### 实验 7.29：形态学测地线活动轮廓方法中迭代次数和阈值的影响

本实验讨论了形态学测地线活动轮廓方法中迭代次数和阈值的影响。为此，将迭代次数从400次减少到200次。在图 7.62 给出的Python代码中更改迭代次数为200次后，仿真结果显示在图 7.64 中。类似地，在图 7.62 给出的Python代码中将阈值从0.9更改为0.5，并保持迭代次数为400次，仿真结果显示在图 7.65 中。

7.8 形态学测地线活动轮廓

495

![](img/f88e6a966edb922bd0b2ae87662c6c4b_514_0.png)

图 7.64 形态学测地线活动轮廓方法中迭代次数的影响

![](img/f88e6a966edb922bd0b2ae87662c6c4b_514_1.png)

图 7.65 形态学测地线活动轮廓方法中阈值的影响

## 推断

从本实验中可以得出以下观察结果：

- 从图 7.64 可以推断出将迭代次数减半的影响。当迭代次数减半时，算法的膨胀效应最小。该算法无法将轮廓扩展到硬币图像的精确边界。
- 从图 7.65 可以推断出，当阈值从0.9降低到0.5时，活动轮廓无法有效捕捉硬币的边界。

##### 实验 7.30：活动轮廓与形态学测地线活动轮廓的比较

本实验的目的是比较活动轮廓算法与形态学测地线活动轮廓算法。将相同的测试图像应用于两种算法。测试图像包含一枚硬币。目标是使用活动轮廓和形态学活动轮廓算法来追踪硬币的边界。执行此任务的Python代码如图 7.66 所示，相应的输出如图 7.67 所示。

## 推断

从图 7.66 可以得出以下推断：

- 对于图像分割的活动轮廓方法，使用高斯平滑滤波器对输入图像进行预处理。

```
# 活动轮廓与形态学测地线活动轮廓算法的比较
import cv2
import numpy as np
import matplotlib.pyplot as plt
from skimage.filters import gaussian
from skimage.segmentation import active_contour,morphological_geodesic_active_contour,
    inverse_gaussian_gradient
img=cv2.imread('coin_testimg10.jpg',0);#读取输入图像
img1 = gaussian(img, sigma=2, preserve_range=False);#对输入图像进行平滑处理
m,n=img.shape
# I) 活动轮廓方法
def circle_points(resolution, center, radius):#定义初始轮廓
    radians = np.linspace(0, 2*np.pi, resolution)
    c = center[1] + radius*np.cos(radians)#极坐标
    r = center[0] + radius*np.sin(radians)
    return (np.array([c, r]).T)
points = circle_points(250, [m/2, n/2], 800)[:-1]
#执行图像分割的活动轮廓方法
snake =active_contour(img1, points,alpha=0.01)
#形态学测地线轮廓
gimg = inverse_gaussian_gradient(img1);#执行逆高斯梯度
init_ls = np.zeros(img.shape, dtype=np.int8);#定义初始轮廓
m,n=init_ls.shape
r=800
for i in range(0,m):
    for j in range(0,n):
        if(i-m/2)**2+(j-n/2)**2<r**2:
            init_ls[i,j]=1
#II) 执行形态学测地线活动轮廓
ls = morphological_geodesic_active_contour(gimg, 190, init_ls,smoothing=3, balloon=-2,
    threshold=0.9)
#显示结果
fig, ax = plt.subplots(figsize=(6, 4),nrows=1,ncols=2),ax[0].imshow(img, cmap='gray'),
    ax[0].set_title('活动轮廓'),ax[0].set_xticks([]),ax[0].set_yticks([])
    ax[0].plot(points[:, 0], points[:, 1], '--b', lw=3),ax[0].plot(snake[:, 0], snake[:, 1], '-r', lw=3)
    ax[1].imshow(img, cmap='gray'),ax[1].set_title('测地线活动轮廓'),ax[1].set_xticks([]),
    ax[1].set_yticks([]),ax[1].contour(init_ls,colors='b'),ax[1].contour(ls, colors='r')
    plt.tight_layout()
```

图 7.66 活动轮廓与形态学测地线活动轮廓的比较

- 使用“scikit”图像库中内置的“*active_contour*”函数执行分割。活动轮廓方法中的“α”值选择为0.01。
- 对于形态学测地线活动轮廓，使用“逆高斯梯度”函数对输入图像进行预处理，该函数用于获取输入图像的边缘。初始轮廓定义为一个圆。
- 迭代次数固定为190次，膨胀因子选择为“−2”。负号表示初始边界需要收缩。平滑因子固定为3。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_516_0.png)

**图 7.67** 活动轮廓与形态学测地线活动轮廓比较的结果

从图 7.67 可以得出以下推断：

- 活动轮廓和形态学测地线活动轮廓的测试图像相同。测试图像是一个10派士硬币图像。
- 活动轮廓中的蓝色虚线曲线代表初始边界，红色代表应用活动轮廓算法后获得的最终边界。
- 形态学测地线活动轮廓结果中的蓝色圆圈代表初始边界，红色圆圈表示应用算法后的最终边界。
- 通过观察活动轮廓与形态学测地线活动轮廓的结果，可以推断出形态学测地线活动轮廓算法比活动轮廓算法更好地包围了硬币。因此，形态学测地线活动轮廓算法比活动轮廓算法性能更好。

#### 7.9 基于图的图像分割

图是一种用于描述一组对象及其之间成对关系的结构。图由节点和边组成。节点被称为顶点，边是连接任意两个图节点的线或弧。

##### 7.9.1 图的表示

图表示为 $G = (V, E)$，其中“$V$”表示“$N$”个节点的集合，$|V| = N$。“$E$”表示连接节点的边的集合。

##### 7.9.2 图论术语

与图论相关的一些常见术语总结如下：

**顶点：** 在几何上，小实心圆代表顶点。不同顶点的数量表示为 |V|。

**边：** 边连接一个顶点到另一个顶点，或连接一个顶点到自身。曲线或直线段代表几何边。图中不同边的数量表示为 |E|。

**邻接：** 在图中，如果两个顶点是一条边的端点，则它们是相邻的。

**图的阶：** 图的顶点数称为图的阶。

**图的大小：** 图的边数称为图的大小。

**有向图：** 有向图有一组由边连接的节点，每个节点都有一个与之关联的方向。有向图的一个例子如图 7.68a 所示。

在图 7.68a 中，“P”和“Q”表示两个节点。图可以从节点“P”遍历到节点“Q”，反之则不行。

**环：** 在有向图中，环是起点和终点在同一顶点的路径。

**顶点的度（价）：** 顶点的度是与该顶点关联的边的数量。它表示为 deg(v)。

对于图 7.68b 所示的图：

- deg(P) = 3，因为节点“P”有三条边。因此，deg(P) 等于三。
- deg(R) = 2，因为节点“R”有两条边。
- deg(Q) = 2，因为两条边在节点“Q”相交。
- deg(S) = 1，因为只有一条边与节点“S”相交。

**无向图：** 在无向图中，边是双向的，没有与之关联的方向。无向图的一个例子如图 7.68c 所示。从该图中可以观察到，节点“P”和“Q”由一条没有箭头的边连接。这意味着图可以从节点“P”遍历到节点“Q”，反之亦然。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_517_0.png)

**无向图：** 在无向图中，边没有与之关联的权重。图 7.69a 展示了一个无向图的例子。从图 7.69a 可以观察到，节点“P”、“Q”和“R”之间存在连接，但连接的强度并未说明；因此，它是一个无向图的例子。

**加权图：** 在加权图中，每条边都关联一个权重。根据所选问题的类型，权重可以表示距离、成本、时间等属性。图 7.79b 表示一个加权图，其中节点“P”和“Q”之间的连接权重为 1，节点“Q”和“R”之间的连接权重为 2，节点“P”和“R”之间的连接权重为 3。

**二部图：** 二部图是一种顶点可以被划分为两个不相交集合的图，使得所有边都连接一个集合中的顶点与另一个集合中的顶点。图 7.70 展示了一个二部图的例子。图 7.70 表示一个二部图，因为图的顶点可以分解为两个集合“X”和“Y”。集合 X = {P, R}，集合 Y = {Q, S}。集合 X 的顶点只与集合 Y 的顶点连接，反之亦然。同一集合内的顶点不相互连接。因此，该图是一个二部图。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_518_0.png)

**图 7.69** 无向图和加权图。(a) 无向图。(b) 加权图

![](img/f88e6a966edb922bd0b2ae87662c6c4b_518_1.png)

**图 7.70** 二部图

![](img/f88e6a966edb922bd0b2ae87662c6c4b_519_0.png)

**图 7.71** 有向无环图和多重图。(a) 有向无环图。(b) 多重图

![](img/f88e6a966edb922bd0b2ae87662c6c4b_519_1.png)

**图 7.72** 无向图及其邻接矩阵。(a) 无向图。(b) 邻接矩阵

**有向无环图 (DAG)：** 没有环的有向图称为有向无环图。图 7.71a 展示了一个有向无环图的例子。从图 7.71a 可以观察到，该图是一个有向图，但该有向图没有环。因此，它是一个有向无环图的例子。

**多重图：** 在相同两个顶点之间有多条边的图称为多重图。图 7.71b 展示了一个多重图的例子。它是一个多重图，因为节点“P”和“Q”之间由多条边连接。

**邻接矩阵：** 设“G”是一个具有“n”个顶点的图。“G”的邻接矩阵是一个 n × n 的矩阵。邻接矩阵描述了“V”中任意两个节点之间的连接，表示为 $w_{ij}$。$w_{ij}$ 的表达式由下式给出

$$w_{ij} = \begin{cases} 1, & \text{如果 } \{v_i, v_j\} \text{ 是 } G \text{ 的一条边}, \\ 0, & \text{否则}, \end{cases}$$

无向图及其邻接矩阵如图 7.72 所示。关于邻接矩阵的一些观察如下：

- 邻接矩阵的对角线元素为零；这意味着图没有自环。
- 对于无向图，邻接矩阵是一个对称矩阵。
- 图中节点（顶点）的数量决定了邻接矩阵的大小。对于一个具有“$n$”个节点的图，邻接矩阵的大小为 $n \times n$。

##### 7.9.3 拉普拉斯矩阵

$G(V, E)$ 的拉普拉斯矩阵定义为

$$L = D - A \quad (7.44)$$

在上述方程中，“$D$”表示节点度的对角矩阵（度矩阵），“$A$”表示邻接矩阵。矩阵“$D$”定义为

$$D_{i,j} = \begin{cases} \text{degree}(v_i), & \text{如果 } i = j, \\ 0, & \text{否则}. \end{cases} \quad (7.45)$$

让我们考虑图 7.72a 所示的无向图，拉普拉斯矩阵计算如下：

步骤 1：计算度矩阵“$D$”。
度矩阵是一个对角矩阵，其对角线元素等于连接到该节点的边数。使用公式 (7.45)，图 7.72a 所示无向图的度矩阵为

$$D = \begin{bmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 2 \end{bmatrix} \quad (7.46)$$

图 7.72a 中的所有四个节点都有两条边；因此，“$D$”中的所有对角线元素都是 2。

步骤 2：计算邻接矩阵 ($A$)。
邻接矩阵描述了任意两个节点之间的连接。图 7.72a 所示图的邻接矩阵为

$$A = \begin{bmatrix} 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 1 & 0 \end{bmatrix} \quad (7.47)$$

步骤 3：计算拉普拉斯矩阵 ($L$)。
使用拉普拉斯矩阵的定义 $L = D - A$，拉普拉斯矩阵为

$$L = \begin{bmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 2 \end{bmatrix} - \begin{bmatrix} 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 1 & 0 \end{bmatrix} \quad (7.48)$$

简化上述表达式，我们得到

$$L = \begin{bmatrix} 2 & -1 & -1 & 0 \\ -1 & 2 & 0 & -1 \\ -1 & 0 & 2 & -1 \\ 0 & -1 & -1 & 2 \end{bmatrix} \quad (7.49)$$

## 拉普拉斯矩阵的性质

以下是拉普拉斯矩阵的性质。

- 拉普拉斯矩阵是一个实对称矩阵。
- 由于拉普拉斯矩阵是实对称的，其特征值是实数，其特征向量是正交的。
- 拉普拉斯矩阵的行和为零。
- 拉普拉斯矩阵的列和为零。
- 拉普拉斯矩阵是一个半正定矩阵。
- 拉普拉斯矩阵的零特征值的数量等于图中连通分量的数量。

##### 7.9.4 图划分

图划分的核心思想是将顶点划分为不相交的集合。图被划分的方式是，组内的边具有较高的权重，而组间的边具有较小的权重。在图论术语中，这被称为“割”。在图论中，割是将图划分为两个不相交子集的节点划分。它表示为

$$\text{cut}(A,B) = \sum_{u \in A, v \in B} w(u,v) \quad (7.50)$$

图“G”被划分为两个不相交的集合“A”和“B”，使得 $A \cup B = V$ 且 $A \cap B = \varphi$。这两个集合之间的不相似度可以计算为被移除边的总权重。图的最优二划分使割值最小化。割算法可以分为 (1) 最小割 (Min-Cut)，(2) 最大割，和 (3) 归一化割。加权图的最小割定义为：当从图中移除这些边时，将图划分为两组的最小边权重和。给定一个无向图 $G = (V, E)$，如果目标是将“$V$”划分为两个子集 $V_1$ 和 $V_2$，使得 $V_1$ 和 $V_2$ 之间的边数最大化，则称为最大割。归一化割表示为

$$N_{\text{cut}}(A, B) = \frac{\text{cut}(A, B)}{\text{asso}(A, V)} + \frac{\text{cut}(A, B)}{\text{asso}(B, V)} \quad (7.51)$$

在上述表达式中，$\text{cut}(A, B)$ 是与割相关的所有边权重的总和，$\text{asso}(A, V)$ 是与割相关的所有边权重以及图中所有点的总和。$\text{asso}(B, V)$ 是从“$B$”中的节点到图中所有节点的总连接。

用于图像分割的归一化割算法步骤总结如下：

- 步骤 1：为给定图像生成一个图 $G = (V, E)$。这里“$V$”表示顶点，“$E$”表示边。计算每条边上的权重。
- 步骤 2：求解 $(D - W)x = \lambda Dx$ 以获得具有最小特征值的特征向量。这里，“$W$”是图的仿射矩阵，“$D$”是一个对角矩阵，其中对角线上的每个元素表示对应顶点的度。
- 步骤 3：使用具有第二小特征值的特征向量对图进行二划分。
- 步骤 4：决定当前划分是否应细分，并在必要时递归地重新划分分割的部分。

###### 实验 7.31：构建区域邻接图 (RAG)

本实验讨论使用 Python 构建区域邻接图。获取输入图像的区域邻接图的 Python 代码如图 7.73 所示，相应的输出如图 7.74 所示。使用“sci-kit”库中可用的内置函数“graph.rag_mean_color”来获取 RAG。目标是使用平均颜色构建区域邻接图。RAG 中的每个节点代表图像中具有“labels”中相同标签的一组像素。两个相邻区域之间的权重表示两个区域的相似或相异程度，具体取决于“mode”参数。

## 推断

输入图像是一个硬币图像。该图像通过“SLIC”算法以获得分割后的图像。区域邻接矩阵是在使用 SLIC 算法获得的过分割图像上构建的。

###### 实验 7.32：在区域邻接图 (RAG) 中执行归一化割算法

本实验的目标是使用 Python 在区域邻接图中执行归一化割算法。执行使用归一化割算法进行图像分割的 Python 代码如图 7.75 所示，相应的输出如图 7.76 所示。

## 区域邻接图

```python
import cv2
import matplotlib.pyplot as plt
from skimage import segmentation
from skimage import graph

# Reading the input image
img = cv2.imread('coin_single1.jpg')

# Image segmentation using SLIC algorithm
labels = segmentation.slic(img, compactness=30, n_segments=400)
seg_img = segmentation.mark_boundaries(img, labels, (0, 0, 0))
plt.subplot(1, 3, 2), plt.imshow(seg_img), plt.title('Segmented image'),
plt.xticks([]), plt.yticks([])

# Obtain the Region Adjacency Graph (RAG)
rag = graph.rag_mean_color(img, labels)
fig, ax = plt.subplots(nrows=1, ncols=3, sharex=True, sharey=True, figsize=(8, 4))
ax[0].imshow(img, cmap='gray'), ax[0].set_title('Input Image'), ax[0].set_xticks([]),
ax[0].set_yticks([]), ax[1].imshow(seg_img, cmap='gray'),
ax[1].set_title('Segmented Image'), ax[1].set_xticks([]), ax[1].set_yticks([])
lc = graph.show_rag(labels, rag, img, ax=ax[2])
# specify the fraction of the plot area that will be used to draw the colorbar
fig.colorbar(lc, fraction=0.03, ax=ax[2])
ax[2].set_title('RAG drawn with Input image'), ax[2].set_xticks([]), ax[2].set_yticks([])
plt.tight_layout()
```

图 7.73 获取区域邻接图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_523_0.png)

图 7.74 图 7.73 所示 Python 代码的运行结果

## 推断

- 在 Python 代码中，使用了 scikit 库中内置的函数 “slic” 来获取标签。
- 该算法构建区域邻接图，并递归地对其进行归一化割。
- 归一化割是一种自顶向下的方法，它从图开始，将其分解为更小的部分。

```python
# Normalised cut algorithm for image segmentation
import cv2
import matplotlib.pyplot as plt
from skimage import graph
from skimage import segmentation, color

img = cv2.imread('coin_testimg3.jpg')
labels1 = segmentation.slic(img, compactness=35, n_segments=20, start_label=1)
g = graph.rag_mean_color(img, labels1, mode='similarity')
labels2 = graph.cut_normalized(labels1, g)
seg_img = color.label2rgb(labels2, img, kind='avg', bg_label=0)
plt.subplot(1, 2, 1), plt.imshow(img, cmap='gray')
plt.title('Input image'), plt.xticks([]), plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(seg_img, cmap='gray')
plt.title('Segmented image'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 7.75 执行归一化割算法进行图像分割的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_524_0.png)

图 7.76 图 7.75 所给 Python 代码的运行结果

- SLIC 算法产生过分割，区域邻接图就是在此基础上构建的。
- 对区域邻接图执行归一化割以获得分割后的图像。

##### 7.9.5 谱聚类

“谱”一词指的是拉普拉斯矩阵的特征值。正如“谱聚类”这个名字所暗示的，谱聚类算法根据谱（特征值）进行聚类。拉普拉斯矩阵是一个半正定矩阵。谱聚类是一种无监督机器学习算法，用于识别数据集中的簇。它使用拉普拉斯矩阵的特征向量在应用 k-means 算法之前进行降维。

谱聚类遵循的步骤总结如下：

- 步骤 1：计算拉普拉斯矩阵（$L$）。
- 步骤 2：对拉普拉斯矩阵进行特征分解。计算对应于“$L$”的“$k$”个最小特征值的前“$k$”个特征向量。
- 步骤 3：考虑由前“$k$”个特征向量构成的矩阵。
- 步骤 4：使用 k-means 聚类对图节点进行聚类。

###### 实验 7.33：使用谱聚类进行图像分割

本实验讨论了用于图像分割的谱聚类算法的实现。图 7.77 给出了使用 “scikit.cluster” 库中内置的函数 “spectral_clustering” 对输入图像执行谱聚类的 Python 代码，相应的输出如图 7.78 所示。

```python
# Spectral Clustering based image segmentation
import numpy as np
import matplotlib.pyplot as plt
from sklearn.feature_extraction import image
from sklearn.cluster import spectral_clustering

# Step 1: Generation of test image
img = np.zeros([100, 100])
m, n = img.shape
r1, r2 = 12, 30
for i in range(0, m):
    for j in range(0, n):
        if (i - 20)**2 + (j - 20)**2 < r1**2:
            img[i, j] = 1
        if (i - 50)**2 + (j - 50)**2 < r2**2:
            img[i, j] = 1
        elif (i - 20)**2 + (j - 80)**2 < r1**2:
            img[i, j] = 1

mask = img.astype(bool)  # Step 2: Define the mask
img1 = img + 0.1 * np.random.randn(*img.shape)  # Step 3: Adding noise to the input image
graph = image.img_to_graph(img1, mask=mask)  # Step 4: Obtaining the graph
graph.data = np.exp(-graph.data / graph.data.std())

# Step 5: Perform the spectral clustering
labels = spectral_clustering(graph, n_clusters=1, eigen_solver="arpack")
label_im = np.full(mask.shape, -1.0)
label_im[mask] = labels

fig, ax = plt.subplots(nrows=1, ncols=3, figsize=(10, 5))
ax[0].matshow(img),
ax[0].set_title('Original image'), ax[0].set_xticks([]), ax[0].set_yticks([])
ax[1].matshow(img1),
ax[1].set_title('Noisy Image'), ax[1].set_xticks([]), ax[1].set_yticks([])
ax[2].matshow(label_im),
ax[2].set_title('Segmented Image'), ax[2].set_xticks([]), ax[2].set_yticks([])
plt.show()
```

图 7.77 对输入图像执行谱聚类的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_526_0.png)

图 7.78 图 7.77 所示 Python 代码的运行结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_526_1.png)

图 7.79 聚类数为二的谱聚类算法结果

## 推断

- 生成输入测试图像，然后用正态分布的随机噪声破坏。
- 通过选择聚类数为“1”，将噪声图像输入谱聚类算法。
- ARPACK 是一个 Fortran 包，提供用于快速查找大型稀疏矩阵的少数特征值/特征向量的例程。
- 由于聚类数选择为一，输出图像中所有圆圈的颜色都是“黄色”。

**任务 1：** 通过将聚类数更改为二来重复实验。显示结果并评论观察到的结果。

在图 7.77 所给的 Python 代码中将聚类数更改为二后，谱聚类算法的结果如图 7.79 所示。

## 推断

- 当聚类数更改为二时，输出图像有两种颜色“黄色”和“绿色”，这意味着给定图像被划分为两个簇。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_527_0.png)

图 7.80 聚类数为三的谱聚类算法结果

**任务 2：** 通过将聚类数更改为三来重复实验。显示结果并评论观察到的结果。

在图 7.77 所给的 Python 代码中将聚类数更改为三后，谱聚类算法的结果如图 7.80 所示。

## 推断

- 当聚类数更改为三时，输出图像中的三个圆圈有三种颜色，即“黄色”、“绿色”和“蓝色”，这意味着给定图像被划分为三个簇。

#### 7.10 用于图像分割的 GrabCut 算法

GrabCut 算法用于将输入图像分割为前景和背景。它是一种半自动图像分割方法，需要用户干预来执行分割任务。用户输入是图像上的一个矩形。该矩形应包含图像的主体。矩形外部的区域被定义为背景。该算法使用高斯混合模型（GMM）将矩形内的区域定义为颜色分布模型，其中每个像素将被标记为前景或背景。GrabCut 分割技术使用图割来执行分割。GrabCut 同时利用边缘和区域信息。为了执行分割，构建一个图，其中图中的节点或顶点代表图像中的像素。创建两个特殊节点，称为源节点和汇节点。源节点代表图像的前景，汇节点代表背景。现在，分割任务是将源节点和汇节点分开。能量函数作为像素节点之间的权重以及像素与源节点或汇节点之间的权重被整合到图中。像素节点之间的权重由图像中的边缘信息决定。两个像素之间存在强边缘指示会导致两个像素节点之间的权重最小。区域信息决定了像素节点与源节点和汇节点之间的权重。这些权重是通过确定像素节点属于背景的概率来计算的。

import numpy as np
import matplotlib.pyplot as plt
import cv2
# 读取输入图像
img = cv2.imread('cameraman.tif')
# 定义GrabCut算法的参数
mask = np.zeros(img.shape[:2], np.uint8)
bgdModel = np.zeros((1, 65), np.float64)
fgdModel = np.zeros((1, 65), np.float64)
rect = (25, 25, 159, 250)  # 包围前景区域的矩形区域
# Grab cut算法
new_mask, fg, bg = cv2.grabCut(img, mask, rect, bgdModel, fgdModel, 10, cv2.GC_INIT_WITH_RECT)
mask2 = np.where((new_mask == 2) | (new_mask == 0), 0, 1).astype('uint8')
# 分割后的图像
seg_img = img * mask2[:, :, np.newaxis]
# 显示结果
plt.subplot(1, 2, 1), plt.imshow(img, cmap='gray')
plt.title('输入图像'), plt.xticks([]), plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(seg_img, cmap='gray')
plt.title('分割后的图像'), plt.xticks([]), plt.yticks([])
plt.tight_layout()

图 7.81 使用GrabCut算法进行图像分割的Python代码

或前景区域。使用最小割算法对图进行分割。一旦源节点和汇节点被分离，所有与源节点相连的像素成为前景的一部分，其余像素成为背景的一部分。

##### 实验 7.34：使用GrabCut算法进行图像分割

本实验涉及使用GrabCut算法进行图像分割。使用“CV2”库中内置的“grabCut”函数将图像分割为前景和背景。执行此任务的Python代码如图7.81所示，相应的输出如图7.82所示。

## 推论

- GrabCut算法以“cameraman”图像作为输入。该算法将输入图像分割为前景和背景。
- 用户定义的矩形区域用于识别前景。
- 矩形区域的正确初始化对于分离输入图像中的物体是必要的。
- 在本实验中，定义的矩形区域使得摄影师被视为前景，图像的其余部分被视为背景。

### 练习

1. 读取一个输入图像并执行以下阈值操作：(1) 全局阈值法 (2) OTSU阈值法 (3) 自适应均值阈值法 (4) 自适应高斯均值阈值法。显示每个结果并评论观察到的结果。

510

7 图像分割

图 7.82 GrabCut算法的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_529_0.png)

2. 读取一个输入图像并添加随机噪声。对含噪图像应用不同类型的阈值操作。评论观察到的结果。
3. 生成一个大小为400 × 400的测试图像，其中交替出现大小为“50”单位的白色和黑色像素。然后向生成的测试图像添加服从正态分布的白色高斯噪声。对输入图像和含噪图像应用Robert和Prewitt算子，并评论它们的边缘检测性能。
4. 读取“rice.jpg”图像，并使用k-means和模糊C-means算法对输入图像进行分割。评论观察到的结果。
5. 读取“coin_testimg3.jpg”图像，并应用均值漂移聚类算法和K-means聚类算法以获得分割输出。评论观察到的结果。

### 客观题

1. Canny边缘检测器通过以下方式去除虚假边缘
    (A) 迟滞阈值法
    (B) 低通滤波
    (C) 非极大值抑制
    (D) 寻找零交叉点

2. 将图像视为拓扑表面的图像分割技术是
    (A) 基于OTSU阈值的分割
    (B) 基于分水岭算法的分割
    (C) 区域分裂与合并型分割
    (D) 基于聚类的分割

3. 识别关于均值漂移算法的错误陈述
    (A) 均值漂移算法是一种“模式寻求”算法
    (B) 均值漂移算法是一种非参数核密度估计算法
    (C) 在均值漂移算法中，有必要预先定义聚类数量
    (D) 均值漂移算法不需要假设聚类大小相等

4. 将8位灰度图像输入全局阈值操作，则输出图像是
    (A) 8位灰度图像
    (B) 16位灰度图像
    (C) 4位灰度图像
    (D) 二值图像

5. 识别关于拉普拉斯矩阵的错误陈述
    (A) 拉普拉斯矩阵是对称矩阵
    (B) 拉普拉斯矩阵是半正定矩阵
    (C) 拉普拉斯矩阵的特征值可以是正数或负数
    (D) 拉普拉斯矩阵的零特征值数量等于图中连通分量的数量

6. 陈述1：K-means假设聚类是球形的且大小相等
    陈述2：均值漂移算法可以处理任意形状的聚类
    (A) 陈述1和2都为真
    (B) 陈述1为真，陈述2为假
    (C) 陈述1为假，陈述2为真
    (D) 陈述1和2都为假

7. 对于正确的分割，对于所有$i \neq j$的$i, j$，$R_i \cap R_j$的值是
    (A) 整个区域“$R$”
    (B) $R_i$
    (C) $R_j$
    (D) 空集

8. 使得掩模$M = \begin{bmatrix} 0 & -1 & 0 \\ -1 & x & -1 \\ 0 & -1 & 0 \end{bmatrix}$充当拉普拉斯算子的“$x$”值是
    (A) 0
    (B) $-1$
    (C) 4
    (D) $-4$

9. Canny边缘检测算法中采用的阈值法是
    (A) OTSU阈值
    (B) 迟滞阈值
    (C) 最优阈值
    (D) 自适应阈值

10. 基于最小化类内方差的阈值算法是
    (A) OTSU阈值
    (B) 迟滞阈值
    (C) 最优阈值
    (D) 自适应阈值

11. 以下Python代码生成的测试图像表现为

    ```
    img=np.zeros([256,256])
    img[0:256,0:128]=255
    ```

    (A) 阶跃边缘
    (B) 斜坡边缘
    (C) 屋顶边缘
    (D) 尖峰边缘

12. 在以下Python代码中，如果变量“img”包含8位灰度图像，则变量“img1”将包含

    ```
    img1=img>128
    ```

    (A) 八位灰度图像
    (B) 六位灰度图像
    (C) 四位灰度图像
    (D) 二值图像

13. 在以下Python代码中，如果绘制cv2.threshold返回的图像（在这种情况下是变量“th2”）的直方图，则该直方图将具有

    ```
    img=cv2.imread('cameraman.tif',0)
    ret2,th2 = cv2.threshold(img,0,255,cv2.THRESH_OTSU)
    ```

    (A) 灰度级0–255中的256个峰值
    (B) 灰度级0–255中的8个峰值
    (C) 灰度级0–255中的两个峰值
    (D) 灰度级0–255中的10个峰值

14. 以下Python代码中的掩模表示

    ```
    gx=np.array([[-1,-2,-1],[0,0,0],[1,2,1]])
    gy=np.array([[-1,0,1],[-2,0,2],[-1,0,1]])
    ```

    (A) Robert掩模
    (B) Prewitt掩模
    (C) Sobel掩模
    (D) Robinson掩模

15. 以下Python代码执行

    ```
    img=cv2.imread('testimage.tif',0)
    img1 = cv2.GaussianBlur(img, (3, 3), 0)
    filtered_image = cv2.Laplacian(img1, cv2.CV_16S, ksize=3)
    ```

    (A) 高斯函数的拉普拉斯
    (B) 高斯差分函数
    (C) Canny边缘检测
    (D) Robinson边缘检测

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | C | B | C | D | C | A | D | C | B | A | A | D | C | C | A |

### 实验前问题答案

1. 图像分割的目标是根据所需特征将图像划分为子区域。

2. 图像分割算法大致可分为两类：(1) 基于不连续性，(2) 基于相似性。分割方法中使用的不同技术如下表所示。

| 序号 | 分割方法 | 技术 |
|---|---|---|
| 1 | 基于边缘的分割 | (1) Robert算子<br>(2) Prewitt算子<br>(3) Sobel算子<br>(4) 拉普拉斯算子<br>(5) Canny边缘检测器<br>(6) 高斯拉普拉斯 |
| 2 | 基于阈值的分割 | (1) 全局阈值法<br>(2) Otsu方法<br>(3) 自适应阈值法<br>(4) 迟滞阈值法 |
| 3 | 基于区域的分割 | (1) 区域生长<br>(2) 区域分裂<br>(3) 分裂与合并技术<br>(4) 分水岭算法 |
| 4 | 基于聚类的分割 | (1) K-means聚类<br>(2) 均值漂移算法 |
| 5 | 基于活动轮廓的分割 | (1) Snake算法<br>(2) 梯度矢量流<br>(3) 测地线活动轮廓 |
| 6 | 基于图的图像分割算法 | (1) 谱聚类<br>(2) 归一化割<br>(3) 最小割 |
| 7 | 基于人工智能的分割 | (1) 神经网络<br>(2) 模糊逻辑<br>(3) 进化计算 |

3. 各向同性算子是对图像中任何特定方向都没有偏见的算子。拉普拉斯是用于在图像中寻找边缘的二阶导数滤波器。拉普拉斯算子是各向同性的，因为该算子的响应与图像中不连续性的方向无关。

| 序号 | Canny边缘检测器 | 高斯拉普拉斯边缘检测器 |
|---|---|---|
| 1 | Canny边缘检测器是各向异性的 | LoG边缘检测器是各向同性的 |
| 2 | Canny是一阶导数算子 | LoG是二阶导数算子 |

## 4. (a) 非极大值抑制：非极大值抑制用于细化边缘。图像沿梯度方向扫描，如果像素不属于局部极大值，则将其设置为零。(b) 滞后阈值处理：滞后阈值处理通过设置上下阈值来实现。任何强度梯度高于上阈值的边缘都肯定是边缘，而低于下阈值的边缘肯定不是边缘，因此被丢弃。介于这两个阈值之间的像素根据其连通性被分类为边缘或非边缘。如果它们连接到“确定边缘”像素，则被视为边缘的一部分。

## 5. 主动轮廓基于将初始轮廓向待检测物体的边界变形。变形通过尝试最小化一个泛函来实现，使得在物体边界处获得最小值。能量泛函主要由两个分量组成：一个控制曲线的平滑度，另一个将曲线吸引向边界。

## 6. 主动轮廓的基本思想是为轮廓初始化一个位置，然后定义作用于轮廓的图像力，使其改变位置并适应图像特征。主动轮廓是一种能量最小化的图像分割方法。能量的最小化导致分割中的动态行为，并且由于轮廓在最小化能量时滑动的方式，主动轮廓方法也被称为“蛇”算法。

## 7. 主动轮廓相对于传统图像分割的优势在于。

- (a) 经过适当初始化后，主动轮廓或蛇会迭代收敛到能量最小状态。
- (b) 在尺度空间中从粗到细的能量最小化可以扩大感兴趣特征周围的捕获区域并降低计算复杂度。

主动轮廓方法的缺点是

- (a) 需要仔细初始化轮廓才能获得所需结果。通常，初始轮廓必须足够接近真实轮廓。蛇不能根据图像拓扑的变化自动分裂或合并。
- (b) 主动轮廓模型无法处理拓扑变化，使得难以提取图像中的多个物体。
- (c) 主动轮廓算法对噪声敏感。噪声会吸引主动轮廓，使其偏离实际轮廓。

| 序号 | 均值漂移算法 | K均值聚类算法 |
| :--- | :--- | :--- |
| 1 | 它根据数据自动确定聚类数量 | 需要预先指定聚类数量 |
| 2 | 均值漂移算法不对聚类的形状或大小做任何假设，因为它依赖于数据的密度信息 | K均值假设聚类是球形且大小相等 |
| 3 | 均值漂移算法是一种基于密度的聚类算法，旨在寻找数据中的密集区域 | K均值是一种基于质心的聚类算法，旨在将数据划分为k个不同的聚类 |
| 4 | 由于其迭代性质，均值漂移算法具有较高的时间复杂度 | 与均值漂移相比，K均值是一种更快的算法，尤其适用于大型数据集。这是因为K均值具有线性时间复杂度 |

## 8. 聚类是将数据划分为子集（聚类），使得每个聚类中的数据共享某些共同特征。K均值聚类算法将每个数据点唯一地分配给一个聚类。模糊C均值聚类算法以不同的程度将数据点分配给多个聚类。

### 参考文献

1.  Tao Lei, Asoke K. Nandi, “图像分割：原理、技术与应用”，John Wiley and Sons Ltd，2022年。
2.  Rafael C. Gonzalez and Richard E. Woods, “数字图像处理”，Pearson Education，2018年。
3.  Richard Szeliski, “计算机视觉：算法与应用”，Springer，2011年。
4.  Kenneth R. Castleman, “数字图像处理”，Pearson Education，2007年。
5.  Alan C. Bovik, “图像与视频处理手册”，Academic Press，2000年。

## 第8章
特征提取

### 学习目标

阅读本章后，读者将能够

- 理解不同类型的特征
- 提取图像特征
- 了解图像特征的重要性
- 区分不同类型的图像特征
- 领会特征提取在图像处理应用中的重要性

### 本章路线图

本章讨论了如图8.1所示的不同特征提取流程。

### 实验前问题

1. 什么是图像特征？
2. 列出不同类型的图像特征。
3. 颜色特征的重要性是什么？
4. 什么是纹理特征？提及纹理特征的重要性。
5. 列出计算HOG特征所涉及的步骤。
6. 提及一些重要的GLCM特征。
7. 什么是SIFT？它是否对尺度、方向和变换具有不变性？
8. 列出局部或通用特征的优势。
9. 区分手工特征和深度特征。
10. 什么是自编码器？
11. 自编码器的主要组成部分是什么？
12. 区分特征提取和特征选择。

**补充信息** 在线版本包含补充材料，可在 https://doi.org/10.1007/978-981-96-6382-8_8 获取。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2025年
S Esakkirajan 等，《数字图像处理》，https://doi.org/10.1007/978-981-96-6382-8_8

![](img/f88e6a966edb922bd0b2ae87662c6c4b_536_0.png)

图 8.1 本章路线图

#### 8.1 引言

图像的特征描述了一组描述图像中“物理”对象的测量值。图像中的特征是代表图像视觉信息的显著属性。图像特征用于多种图像处理和分析任务。图像特征用于不同的图像分析/处理任务，包括分割、目标检测与跟踪、目标识别、分类等。
完整的特征可以分为以下几类：视觉外观特征、纹理特征、形状特征、领域特定特征、频域特征和深度特征。

##### 8.1.1 视觉外观特征

通常，任何视觉外观特征最重要的属性是其独特性，能够在特征空间中区分任何图像中的对象。许多图像处理/分析任务包括使用单个或多个视觉外观特征的组合。其中一些特征描述如下：

##### 8.1.2 通道平均像素值

通道平均像素值是用户在图像处理工业应用中使用的简单特征之一：缩略图创建、图像压缩和调整大小。通道平均像素值计算图像中每个颜色通道（红色、绿色和蓝色）的平均强度。

图像的通道平均值计算为

$$\text{Channel\_Mean}(X[:,:,i]) = \frac{\text{图像 } X[:,:,i] \text{ 中所有像素的总和}}{\text{图像 } X[:,:,i] \text{ 中的像素总数}}$$

图像的平均值使用以下公式计算

$$\text{Mean}(X) = \frac{\text{图像 } X \text{ 中所有像素的总和}}{\text{图像 } X \text{ 中的像素总数}} = \frac{1}{3} \sum_{i=0}^{3} \text{Channel\_Mean}(X[:,:,i])$$

彩色图像可以使用“rgb2gray”转换转换为灰度图像。此方法使用的方程为

$$\text{Gray}(X) = 0.299 \times R + 0.587 \times G + 0.114 \times B$$

其中 $R$、$G$ 和 $B$ 代表彩色图像（$X$）的 $R$、$G$ 和 $B$ 通道。灰度图像（$GX$）的平均值计算为

$$\text{Mean}(GX) = \frac{\text{图像 } GX \text{ 中所有像素的总和}}{\text{图像 } GX \text{ 中的像素总数}}$$

其中“$GX$”表示使用公式 (8.3) 从彩色图像转换而来的灰度图像。

## **实验 8.1：通道平均像素计算**

本实验讨论了使用Python计算通道平均像素值。在此实验中，计算每个通道的平均值，并使用“rgb2gray”Python命令给出彩色图像的加权平均值作为灰度图像。它还计算通道平均值和像素值加权平均值之间的差异。计算通道和加权平均像素值的Python代码如图8.2所示，其仿真结果如图8.3所示。

## **推论**

从本实验可以得出以下推论：

- 从图8.2可以推断，读取彩色图像，然后使用所有三个通道的平均值将彩色图像转换为灰度。同时，使用“rgb2gray”转换方法将彩色图像转换为灰度。
- 从图8.3a可以观察到，彩色图像的平均值和使用平均或均值方法转换的灰度图像的平均值是

##### 8.1.3 直方图特征

图像的直方图是图像中像素频率随其强度变化的图形表示。直方图由多个区间（bin）组成，每个区间代表一个特定的强度值或值范围。此直方图结果可用作图像处理应用的特征。

img 的均值为：106.92093
img_mean 的均值为：106.92093
img_weighted_mean 的均值为：116.65623

### (a) 均值

![](img/f88e6a966edb922bd0b2ae87662c6c4b_539_0.png)

### (b) 通道及其均值和加权均值图像的结果

图 8.3 通道均值像素的仿真结果。(a) 均值。(b) 通道及其均值和加权均值图像的结果

```python
import matplotlib.pyplot as plt
from skimage import io
from skimage.color import rgb2gray
I=io.imread("greenredapples.jpg")
Gray_I = 255*rgb2gray(I)
flatten_I = Gray_I.flatten()
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(8, 4))
ax1.imshow(Gray_I, cmap='gray'),ax1.set_title('Original Image')
ax1.axis('off'),ax2.hist(flatten_I, bins=256)
ax2.set_xlabel('Pixel Intensity'),ax2.set_ylabel('No.of Occurrence')
ax2.set_title('Histogram')
plt.tight_layout()
```

图 8.4 直方图特征提取

###### 实验 8.2：直方图特征提取

本实验涉及从灰度图像中提取直方图特征。计算输入图像直方图特征的 Python 代码见图 8.4，其仿真结果如图 8.5 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_540_0.png)

图 8.5 原始图像和直方图

## 推论

- 从图 8.4 可以观察到，彩色图像首先被转换为灰度图像。
- 这里使用“flatten”命令将二维图像转换为一维数组。“hist”用于绘制展平后图像的直方图。
- 在“hist”命令中，“bins”值决定了像素强度范围。这里，256 表示像素强度从 0 到 255 变化。例如，bins = 100 会在 0 到 255 之间给出 100 个像素强度值。
- 从图 8.5 可以推断，“x 轴”表示“像素强度”，“y 轴”表示图像灰度级的出现次数。

**任务：** 将图 8.4 中 Python 代码的“bins”值分别更改为 50、100 和 150。对观察到的结果进行评论。

##### 8.1.4 颜色直方图

颜色直方图是图像中颜色分布的表示。它提供了颜色分布的紧凑表示。颜色直方图的主要优点之一是它对图像的平移和绕观察轴的旋转具有不变性。

对于 RGB 图像，颜色直方图可以是像素值的三维图。在颜色直方图图中，RGB 图像的每个通道被量化为多个区间。量化将 RGB 空间划分为适当数量的范围。图像的颜色直方图可以绘制为定义在颜色空间上的函数，以近似像素计数。

```python
import matplotlib.pyplot as plt
from skimage import io
I=io.imread("greenredapples.jpg")
flatten_IR = I[:,:,0].flatten()
flatten_IG = I[:,:,1].flatten()
flatten_IB = I[:,:,2].flatten()
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(8, 4))
ax1.imshow(I, cmap='gray'),ax1.set_title('Original Image')
ax1.axis('off'),ax2.hist(flatten_IR, bins=256,color = 'red')
ax2.hist(flatten_IG, bins=256,color = 'green')
ax2.hist(flatten_IB, bins=256,color = 'blue')
ax2.set_xlabel('Pixel Intensity'),ax2.set_ylabel('No.of Occurrence')
ax2.set_title('Histogram')
plt.tight_layout()
```

图 8.6 颜色直方图特征提取

![](img/f88e6a966edb922bd0b2ae87662c6c4b_541_0.png)

图 8.7 原始图像及其颜色直方图

###### 实验 8.3：图像的颜色直方图

本实验讨论彩色图像直方图特征的计算。计算彩色图像直方图特征的 Python 代码见图 8.6，其相应输出如图 8.7 所示。

## 推论

从本实验可以得出以下推论：

- 从图 8.6 可以看出，彩色图像被读取并分别在 R、G 和 B 通道之间分离。每个通道图像被展平以计算直方图。所有三个通道的直方图绘制在同一图中。
- 从图 8.7 可以观察到，输入图像是彩色图像，其直方图图包含三种颜色信息。

##### 8.1.5 颜色特征

与灰度相比，颜色信息提供了图像中物体的更多细节。例如，篮子里有一个绿苹果和一个红苹果。灰度图像只显示篮子里的苹果，而彩色图像则显示苹果的类型，如绿色或红色。因此，颜色信息是图像处理中使用最广泛的特征，因为它与底层图像对象或场景密切相关。颜色对于图像的缩放、方向、透视和遮挡更具鲁棒性。

**实验 8.4：颜色特征的重要性**
本实验展示了颜色特征的重要性。读取篮子里的绿苹果和红苹果图像，并将其转换为灰度图像。现在显示灰度图像和彩色图像。执行此任务的 Python 代码见图 8.8，其仿真结果如图 8.9 所示。

## 推论

- 从图 8.9 可以观察到，灰度图像只显示苹果；它遗漏了苹果是红色还是绿色，而彩色图像则清楚地区分了苹果的类型。

```python
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the colour image in BGR format
img_bgr=cv2.imread('greenredapples.jpg')
grayImage = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)
#Step 2: Converting BGR to RGB format
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
plt.figure(),plt.subplot(1,2,1),plt.imshow(grayImage,cmap='gray'),
plt.title('Gray scale image'),plt.xticks([]),plt.yticks([]),
plt.subplot(1,2,2),plt.imshow(img_rgb),
plt.title('Colour image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 8.8 颜色特征重要性

![](img/f88e6a966edb922bd0b2ae87662c6c4b_543_0.png)

图 8.9 颜色特征的重要性

**任务：** 读取包含余甘子和柠檬的图像，并将其转换为灰度图像。将结果与彩色图像进行比较。对观察到的结果进行评论。

###### 颜色矩

颜色矩是可用于根据颜色特征区分图像的度量。这些颜色矩提供了图像之间颜色相似性的度量。这些颜色矩可用于图像检索应用。颜色矩包括均值、标准差和偏度。一个颜色像素可以由 3 个或更多值定义。让我们考虑 RGB 彩色图像，它包含三个颜色通道。对于每个颜色通道，有三个颜色矩，因此彩色图像总共有九个颜色矩。

## 矩 1（均值）

第 $p^{\text{th}}$ 通道颜色矩均值计算为

$$CM_p = \frac{1}{MN} \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} X_p(i,j) \quad (8.5)$$

其中 $CM_p$ 表示第 $p^{\text{th}}$ 通道的平均值。MN 表示图像的大小，$X_p$ 表示彩色图像 $X$ 的第 $p^{\text{th}}$ 通道。

## 矩 2（标准差 (Std)）

第 $p^{\text{th}}$ 通道颜色矩（标准差 (std)）计算为

$$C\sigma_p = \sqrt{\frac{1}{MN} \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} (X_p(i,j) - CM_p)^2} \quad (8.6)$$

## 色彩矩的Python代码

```python
import cv2
import numpy as np
from scipy.stats import skew

# 以BGR格式读取彩色图像
img_bgr = cv2.imread('greenredapples.jpg');
CM = np.zeros([3,3]);
for i in range(img_bgr.shape[2]):
    X = img_bgr[:,:,i];
    CM[i,0] = np.mean(X.flatten()); # 均值色彩矩
    CM[i,1] = np.std(X.flatten()); # 标准差色彩矩
    CM[i,2] = skew(X.flatten()); # 偏度色彩矩
print('Colour Moments: ', CM)
```

图 8.10 色彩矩的计算

```
Colour Moments:  [[ 55.99007926  45.51546841   0.41827645]
 [112.06051952  60.98028999  -0.24303716]
 [152.71783315  70.03237591  -0.45355645]]
```

图 8.11 “greenredapples.jpg”的色彩矩

其中 $C\sigma_p$ 表示第 $p^{th}$ 个通道的标准差。MN 表示图像的大小，$X_p$ 表示彩色图像 $X$ 的第 $p^{th}$ 个通道。

## 矩 3（偏度）

第 $p^{th}$ 个通道的色彩矩（偏度）计算如下：

$$CS_p = \sqrt[3]{\frac{1}{MN} \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} (X_p(i,j) - CM_p)^3}$$ (8.7)

其中 $CS_p$ 表示第 $p^{th}$ 个通道的标准差。MN 表示图像的大小，$X_p$ 表示彩色图像 $X$ 的第 $p^{th}$ 个通道。

####### 实验 8.5：色彩矩的计算

本实验讨论了RGB彩色图像的九个色彩矩的计算。执行此任务的Python代码如图8.10所示，其相应结果显示在图8.11中。

## 推断

- 从图8.10可以观察到，导入了“scipy statistics”库来计算“偏度”。
- 图8.11显示了“greenredapples.jpg”的色彩矩，有三个通道，每个通道计算了三个矩。因此，矩的总数为9。

###### 色彩连贯向量（CCV）

色彩连贯向量是一种图像描述符，用于从图像中提取与颜色相关的特征，它可以用作该图像的低维表示。连贯向量将图像中的每个像素分类为连贯或不连贯。连贯像素是属于大型连通分量的一部分的像素。不连贯像素是属于小型连通分量的一部分的像素。因此，色彩连贯向量的输出是图像中连贯像素的数量和不连贯像素的数量。

计算色彩连贯向量特征的步骤如下：

- 步骤1：模糊输入图像。
- 步骤2：量化模糊图像，将颜色空间减少为“n”种不同的颜色。
- 步骤3：将每个像素分类为连贯或不连贯。
  - 步骤3a：为每个量化颜色像素找到连通分量。
  - 步骤3b：确定称为“τ”的阈值；它通常是图像大小的1%。
  - 步骤3c：任何像素数大于或等于“τ”的连通分量都被视为连贯像素；否则，它被视为不连贯像素。
- 步骤4：对于每种量化颜色，计算两个值（C和N），其中C表示连贯像素的数量，N表示不连贯像素的数量。

## CCV计算示例

让我们考虑一个模糊图像如下：

| 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 5 | 6 | 7 | 8 | 9 |
| 10 | 11 | 12 | 7 | 14 |
| 15 | 2 | 17 | 8 | 19 |
| 1 | 21 | 22 | 23 | 24 |

现在，使用像素值{0:8 – 0, 9:15 – 1, 16:24 – 2}对模糊图像进行量化。将此量化应用于模糊图像，我们得到量化图像如下：

| 0 | 0 | 0 | 0 | 0 |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 2 | 0 | 2 |
| 0 | 2 | 2 | 2 | 2 |

使用八邻接连通性，每种颜色的连通分量如下：

![](img/f88e6a966edb922bd0b2ae87662c6c4b_546_0.png)

假设阈值τ = 4，对于颜色“0”，有两个连通分量（见红线），其中一个连通分量有超过4个分量，这大于τ = 4。因此，对应于这些连通分量的所有像素都被视为连贯像素。另一个连通分量有两个分量，小于τ = 4。因此，图像中对应于这两个分量的两个像素被分类为颜色“0”的不连贯像素。类似地，对于颜色“1”，有两个连通分量；一个有四个分量，另一个有两个分量。第一个满足连贯分量，另一个不满足连贯分量的条件；因此，其对应的像素是不连贯像素。对于颜色“2”，有一个连通分量；分量的数量是6，满足连贯像素条件。因此，对应于这些分量的像素被视为连贯像素。

最终的色彩连贯特征向量如下：

| 颜色 | 0 | 1 | 2 |
| :--- | :--- | :--- | :--- |
| 连贯 (C) | 11 | 4 | 6 |
| 不连贯 (N) | 2 | 2 | 0 |

连贯和不连贯像素的数量分别为21和4。所考虑图像中的像素总数为25，连贯和不连贯像素的总数也是25。因此，在此计算中没有遗漏任何像素。

####### 实验 8.6：色彩连贯向量的计算

本实验涉及图像色彩连贯向量特征的计算，本节对此进行了说明。执行此任务的Python代码如图8.12所示，其相应输出如图8.13所示。

## 推断

- 执行图8.12中给出的Python代码后，获得的输出与理论计算完全相同。输入图像的大小为5 × 5，而CCV的大小为2 × 3，这在图8.13中观察到。因此，CCV将作为给定输入图像的特征向量。

```python
# CCV计算的Python代码
import cv2
import numpy as np

th = 4;
Q_I = np.array([[0,0,0,0,0],[0,0,0,0,1],[1,1,1,0,1],[1,0,2,0,2],[0,2,2,2,2]]);
# 初始化连贯向量
c_v = [0] * (Q_I.max() + 1); # 连贯向量
ic_v = [0] * (Q_I.max() + 1); # 不连贯向量
color = np.arange(0, Q_I.max()+1)
for value in range(Q_I.max()+1):
    mask = Q_I == value
    connected_components = cv2.connectedComponentsWithStats(mask.astype(np.uint8), 4, cv2.CV_32S)
    num_labels = connected_components[0]
    stats = connected_components[2]
    for label in range(1, num_labels):
        count = stats[label, cv2.CC_STAT_AREA]
        if count >= th:
            c_v[value] += count
        else:
            ic_v[value] += count
print("Color:      ", color)
print("Coherent Vector:", c_v)
print("Incoherent Vector:", ic_v)
```

图 8.12 连贯和不连贯向量的计算

图 8.13 仿真结果

| Color: | [0 1 2] |
| Coherent Vector: | [11, 4, 6] |
| Incoherent Vector: | [2, 2, 0] |

####### 实验 8.7：灰度图像的CCV计算

本实验使用Python讨论灰度图像的色彩连贯向量计算。执行上述任务的Python代码如图8.14所示，其仿真结果如图8.15所示。

## 推断

- 从图8.14可以推断，输入图像是灰度图像，$Q = 16$，阈值选择为8。
- 图8.15显示了输入和量化图像以及连贯和不连贯向量值。

```python
# 灰度图像的CCV计算
import cv2
import numpy as np
import matplotlib.pyplot as plt

def grayscale_ccv(I, Q, th):
    Q_I = (I // Q) * Q
    # 初始化连贯向量
    c_v = [0] * (Q_I.max() + 1); # 连贯向量
    ic_v = [0] * (Q_I.max() + 1); # 不连贯向量
    for value in range(Q_I.max()+1):
        mask = Q_I == value
        connected_components = cv2.connectedComponentsWithStats(mask.astype(np.uint8),
                                                                4, cv2.CV_32S)
        num_labels = connected_components[0]
        stats = connected_components[2]
        for label in range(1, num_labels):
            count = stats[label, cv2.CC_STAT_AREA]
            if count >= th:
                c_v[value] += count
            else:
                ic_v[value] += count
    return Q_I, c_v, ic_v

I = cv2.imread('Clock.tiff', 0); # 加载灰度图像
Q, th = 16, 8;
Q_I, c_v, ic_v = grayscale_ccv(I, Q, th)
plt.subplot(1,2,1), plt.imshow(I, cmap='gray'), plt.title('Input Image'), plt.axis('off')
plt.subplot(1,2,2), plt.imshow(Q_I, cmap='gray'),
plt.title('Quantized with Q = {}'.format(Q)), plt.axis('off')
print("Coherent Vector:", c_v)
print("Incoherent Vector:", ic_v)
```

**图 8.14** 连贯和不连贯向量的计算。(a) 输入和量化图像。(b) 连贯和不连贯向量

**任务：** 在图8.14中给出的Python代码中改变$Q$和阈值值，并对观察到的结果进行评论。

###### Zernike矩

Zernike矩是一种基于几何的矩，它是单位圆上的二维正交多项式函数。Zernike矩的正交矩具有缩放和旋转不变性。Zernike矩包含多个复数值多项式的正交集，其定义为：

$V_{nm}(x,y) = R_{nm}(x,y)\exp\left(jm\times\tan^{-1}\left(\frac{y}{x}\right)\right)$

(a) 输入与量化图像

相干向量：[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,

## 泽尼克矩

```python
import mahotas
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('Clock.tiff',0);# Load the gray scale image
radius = 5
moment = mahotas.features.zernike_moments(img, radius)
plt.imshow(img,cmap='gray'),plt.title('Input Image'),plt.axis('off')
print(r'Zernike Moment with Radius = {}:'.format (radius),
```

图 8.16 泽尼克矩的计算

![](img/f88e6a966edb922bd0b2ae87662c6c4b_550_0.png)

半径 = 5 时的泽尼克矩：
[0.31830989 0.00913481 0.00487709
0.00659642 0.02002878 0.0434792
0.00807039 0.01769842 0.01458258
0.03473163 0.06787538 0.04867104
0.00738682 0.04070637 0.02361825
0.02569884 0.0464545 0.08585966
0.06779415 0.09901887 0.0045254
0.07726935 0.03867746 0.01377074

图 8.17 仿真结果

输入图像 $f(x, y)$ 对于 $n$ 和 $m$ 值的泽尼克矩计算如下：

$ZM_{nm} = \frac{n+1}{\pi} \sum_{x} \sum_{y} f(x,y) V_{nm}^{*}(x,y)$ (8.11)

正的泽尼克矩是针对“$m$”的正值计算的，因为 $V_{nm}(x,y) = V_{nm}^{*}(x,y)$。单位圆的中心位于坐标原点；因此，泽尼克矩独立于缩放和旋转操作。

####### 实验 8.8：泽尼克矩的计算

本实验讨论使用 Python 计算灰度图像的泽尼克矩。计算泽尼克矩的 Python 代码如图 8.16 所示，其仿真结果如图 8.17 所示。

## 推论

- 从图 8.16 可以观察到，导入了“mahotas”库以获取输入图像的泽尼克特征或矩。径向参数选择为 5。
- 图 8.17 表明，从给定的输入图像中提取了 25 个泽尼克矩。

###### 勒让德矩

勒让德矩是一种正交矩，可用于以最少的信息冗余来表示图像。二维勒让德矩可以使用一维勒让德多项式的递归公式计算。对于大小为 $N \times N$ 的二维数字图像，勒让德矩可以计算为

$$L_{pq} = \frac{(2p+1)(2q+1)}{(N-1)^2} \sum_{i=1}^{N} \sum_{j=1}^{N} P_p(x_i) P_q(y_j) f(x_i, y_j) \quad (8.12)$$

其中 $x_i = \frac{2i - N - 1}{N - 1}, y_j = \frac{2j - N - 1}{N - 1}$。

勒让德多项式的递归关系由下式给出

$$P_{p+1}(x) = \frac{2p+1}{p+1} x P_p(x) - \frac{p}{p+1} P_{p-1}(x), p \ge 1 \quad (8.13)$$

其中 $P_0(x) = 1, P_1(x) = x$。

####### 实验 8.9：勒让德矩的计算

本实验讨论使用 Python 计算灰度图像的勒让德矩。计算勒让德矩的 Python 代码如图 8.18 所示，其仿真结果如图 8.19 所示。

## 推论

- 从图 8.18 可以观察到，一维勒让德多项式函数被定义为一个函数，并用于计算二维灰度图像的二维勒让德矩。
- 图 8.19 表明，从给定的输入图像中提取了 18 个勒让德矩。

#### 8.2 纹理特征

纹理是几乎所有视觉物体表面的基本属性，例如纸张、云朵、木材和织物。图像可以被视为不同纹理区域的马赛克，每个区域的纹理可以代表该区域。图像的纹理提供了关于颜色或强度如何在图像或其特定区域内空间排列的见解。纹理在人类视觉和图像分类中扮演着重要角色。花朵、墙壁、水或织物上的图案或单个物体的图片是根据其纹理来区分的。纹理观察取决于某些条件，如光线、角度、距离或其他环境影响。纹理是表面的触觉或视觉特征。纹理分析旨在找到一种独特的方式来表示纹理的基本特征，并以某种更简单但独特的方式表示它们，以便用于稳健、准确的物体分类和分割。

纹理分为两种类型：(1) 触觉纹理和 (2) 视觉纹理。触觉纹理与表面的可触摸感觉有关，范围从最柔软到最粗糙。视觉纹理与人类图像观察有关。

```python
import numpy as np
from math import factorial, pow
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('Clock.tiff',0)
img = np.float32(img)
def LegendrePoly(d,v):
    P=[]
    for k in range(0,d+1):
        if (d-k)%2==0:
            a=pow(-1,(d-k)//2)*(1/pow(2,d))*factorial(d+k)/(factorial((d-k)//2)*factorial((d+k)//2)*factorial(k))
            p = a * pow(v, k)
            P.append(p)
        else:
            a=0
    P=sum(P)
    return P
L_moment=[]
M,N=np.shape(img)
d=M*N
m,n=5,5
for s in range(0,m+1):
    for t in range(0,n+1):
        norm = ((2 * s + 1) * (2 * t + 1)) /d
        L=0
        for i in range(0,M):
            for j in range(0,N):
                xi = (2 * i - M - 1) / (M - 1)
                yi = (2 * j - N - 1) / (N - 1)
                T= img[i][j]*LegendrePoly(s,xi)*LegendrePoly(t,yi)
                L=L+T
        L=norm*L
        L_moment.append(L)
plt.imshow(img,cmap='gray'),plt.title('Input Image'),plt.axis('off')
print('Legendre Moments',L_moment)
```

图 8.18 勒让德矩的计算

![](img/f88e6a966edb922bd0b2ae87662c6c4b_553_0.png)

勒让德矩 [185.9802703857422, -27.139500337488176, -1.1907000127000276, -46.82117148006857, -22.925856264107864, -13.770619366619409, -2.1537561154828584, 25.643070603260878, -38.765662615706994, 23.378280306726076, 17.981972149732457, 6.259999912704703, 27.662217343433323, -0.6171429563900772, 29.723039619555035, -1.8250622205327083, 19.377910989476383, 3.3500939896440136]

图 8.19 仿真结果

图 8.20 参考像素与邻域像素之间的关系

![](img/f88e6a966edb922bd0b2ae87662c6c4b_553_1.png)

一些著名的纹理特征包括：(1) 共生矩阵，(2) 局部二值模式，(3) Gabor 特征，(4) 田村特征，(5) 同时自回归模型，(6) 方向纹理特征，(7) 小波变换特征等。

##### 8.2.1 GLCM

GLCM 代表灰度共生矩阵；它也被称为灰度级空间依赖矩阵。GLCM 是图像中不同像素组合出现频率的列表。GLCM 纹理取决于一次两个像素之间的关系。这两个像素被命名为“参考像素 (R)”和“邻域像素”。参考像素与邻域像素之间的关系，窗口大小为 3 × 3，如图 8.20 所示。从图 8.20 可以推断，参考像素与其邻域像素之间的关系是水平方向（西 (W) 或东 (E)）、垂直方向（北 (N) 或南 (S)）、对角线方向（东北 (NE)、西北 (NW)、东南 (SE) 和西南 (SW)）的形式。因此，有八个方向；在这八个方向中，只有四个方向用于 GLCM 计算。W 与 E 相对，N 与 S 相对，依此类推。

因此，将通过在四个方向（N、NE、E、SE）上计数来选择空间不变关系。基于这四个方向，可以为图像获得四个 GLCM 表或矩阵。图像 (X) 的四个 GLCM 矩阵的计算说明如下：

GLCM 矩阵中的每个单元格给出了给定图像中组合的计数。参考像素和邻域像素的组合由下表给出

| 邻域 \ 参考 | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | (0, 0) | (0, 1) | (0, 2) | (0, 3) |
| 1 | (1, 0) | (1, 1) | (1, 2) | (1, 3) |
| 2 | (2, 0) | (2, 1) | (2, 2) | (2, 3) |
| 3 | (3, 0) | (3, 1) | (3, 2) | (3, 3) |

给定图像 (X) 的四个方向 GLCM 矩阵如图 8.21 所示。图 8.22a 表示参考像素和邻域像素之间的水平组合计数。第一个元素“1”表示图 8.21 所示图像 (X) 中存在一个 (0, 0) 组合。类似地，最后一个元素“1”表示图 8.21 所示图像 (X) 中存在一个 (3, 3) 组合。

图 8.22b 表示参考像素和邻域像素的垂直组合。该矩阵的第一个元素“1”表示图 8.21 所示图像 (X) 中存在一个 $\begin{bmatrix} 0 \ 0 \end{bmatrix}$ 组合。该矩阵中的最大值 4 表示图 8.21 所示图像 (X) 中存在四个 $\begin{bmatrix} 1 \ 1 \end{bmatrix}$ 组合。

**图 8.21** 图像 (X)

| 0 | 0 | 1 | 1 | 2 |
|---|---|---|---|---|
| 2 | 0 | 1 | 2 | 2 |
| 3 | 3 | 1 | 1 | 2 |
| 2 | 2 | 1 | 1 | 1 |

| 1 | 2 | 0 | 0 |
|---|---|---|---|
| 0 | 4 | 3 | 0 |
| 1 | 1 | 2 | 0 |
| 0 | 1 | 0 | 1 |

| 1 | 0 | 1 | 1 |
|---|---|---|---|
| 0 | 4 | 1 | 0 |
| 0 | 2 | 2 | 1 |
| 0 | 0 | 2 | 0 |

| 0 | 1 | 0 | 0 |
|---|---|---|---|
| 0 | 2 | 3 | 0 |
| 1 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 |

| 1 | 2 | 0 | 0 |
|---|---|---|---|
| 0 | 3 | 2 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 |

(a) 水平 (东) (b) 垂直 (北) (c) 对角线 (东北) (d) 对角线 (东南)

**图 8.22** 图 8.21 所示图像的 GLCM 矩阵。(a) 水平 (东)。(b) 垂直 (北)。(c) 对角线 (东北)。(d) 对角线 (东南)

图8.22c给出了输入图像（X）中对角线（东北）组合的GLCM值。该矩阵中的最高值“3”表示在图8.21所示的图像（X）中，$\begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}$组合出现了三次。

图8.22d给出了图8.21所示输入图像（X）中对角线（东南）组合的GLCM值。该矩阵中的最高值“3”表示在图8.21所示的图像（X）中，$\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$组合出现了三次。

###### 实验8.10：GLCM矩阵的计算

本实验讨论了如何使用Python为图8.21所示的输入图像（X）生成GLCM矩阵。Python代码用于计算图8.21所示输入图像（X）的GLCM矩阵，该代码如图8.23所示，其仿真结果如图8.24所示。

## 推论

- 从图8.23中可以观察到，从“scikit”库导入的“graycomatrix”函数用于从给定图像计算GLCM矩阵。“distances”参数决定了相邻像素是直接相邻还是次相邻等。
- “distances = 1”表示参考像素的直接相邻像素。“distances = 2”表示参考像素的次相邻像素。
- “Angle”表示组合的方向，“0”代表水平或东方方向。“90”表示垂直或北方方向。“45”和“−45”分别代表（东南）和（东北）方向的对角线。
- 从图8.24中可以观察到，结果与理论结果一致。

```python
# Computation of GLCM matrix
import numpy as np
from skimage.feature import graycomatrix
X=np.array([[0,0,1,1,2],[2,0,1,2,2],[3,3,1,1,2],[2,2,1,1,1]],'uint8')
# Generate GLCM
distances = [1] # Offset
angles = [0] # [0, 90, -45,45],[E, N, NE, SE]
glcm = graycomatrix(X, distances=distances, angles=angles,levels=4)
print('Input (X) = \n', X)
out=np.zeros([glcm.shape[0],glcm.shape[1]])
for i in range(glcm.shape[0]):
    for j in range(glcm.shape[1]):
        out[i][j]=glcm[i][j][0][0]
print('GLCM of X with Angle ({})\u00b0 = \n'.format(angles[0]),out)
```

图8.23 GLCM矩阵计算的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_555_0.png)

## 表8.1 一些重要的GLCM特征

| 序号 | 特征名称 | 数学表达式 | 意义 |
|---|---|---|---|
| 1. | 对比度 | $\sum_{i,j=0}^{N-1} G_{i,j} (i-j)^2$ | • 它衡量图像中的局部变化<br>• 较高的值表示相邻像素之间差异较大 |
| 2. | 相异性 | $\sum_{i,j=0}^{N-1} G_{i,j} |i-j|$ | • 它衡量相邻像素的平均差异<br>• 较高的值表示纹理异质性更强 |
| 3. | 同质性 | $\sum_{i,j=0}^{N-1} \frac{G_{i,j}}{1+(i-j)^2}$ | • 它反映了GLCM中元素分布接近GLCM对角线的程度<br>• 较高的值反映元素集中在对角线附近，纹理均匀 |
| 4. | 角二阶矩（ASM）或能量（E） | $\text{ASM} = \sum_{i,j=0}^{N-1} G_{i,j}^2$<br>$E = \sqrt{\text{ASM}}$ | • 它表示图像的有序性或均匀性<br>• 较高的值表示纹理更均匀 |
| 5. | 相关性 | $\frac{\sum_{i,j=0}^{N-1} G_{i,j} (i-\mu_i)(j-\mu_j)}{\sqrt{\sigma_i^2 \sigma_j^2}}$<br>其中<br>$\mu_i = \sum_{i,j=0}^{N-1} i G_{i,j}$<br>$\mu_j = \sum_{i,j=0}^{N-1} j G_{i,j}$<br>$\sigma_i^2 = \sum_{i,j=0}^{N-1} G_{i,j} (i-\mu_i)^2$<br>$\sigma_j^2 = \sum_{i,j=0}^{N-1} G_{i,j} (j-\mu_j)^2$ | • 它衡量像素对其相邻像素的线性依赖程度<br>• 较高的值表示纹理更具可预测性 |

## GLCM特征

GLCM特征列于表8.1中。一些重要的GLCM特征列于表8.1中。

```python
# Computation of GLCM matrix
import numpy as np
from skimage.feature import graycomatrix, graycoprops
X=np.array([[0.,0.,1.,1.,2.],[2.,0.,1.,2.,2.],[3.,3.,1.,1.,2.],[2.,2.,1.,1.,1]],'uint8')
# Generate GLCM
distances = [1] # Offset
angles = [0] # Vertical Direction
glcm = graycomatrix(X, distances=distances, angles=angles,levels=4)
print('Input (X) = \n', X)
out=np.zeros([glcm.shape[0],glcm.shape[1]])
for i in range(glcm.shape[0]):
    for j in range(glcm.shape[1]):
        out[i][j]=glcm[i][j][0][0]
print('GLCM of X with Angle ({}\u00b0) = \n'.format(angles[0]),out)
# Calculate Features from GLCM
contrast = graycoprops(glcm, 'contrast')
dissimilarity = graycoprops(glcm, 'dissimilarity')
homogeneity = graycoprops(glcm, 'homogeneity')
energy = graycoprops(glcm, 'energy')
correlation = graycoprops(glcm, 'correlation')
print('              GLCM Features')
print('------------------------------------------------------- ')
print('Contrast  | Dissimilarity | Homogeneity | Energy  | Correlation ')
print('-------------------------------------------------------')
print('%-9s | %-13s | %-11s | %-8s |%-11s' % (np.round(contrast[0],4),
        np.round(dissimilarity[0],4),np.round(homogeneity[0],4),
        np.round(energy[0],4),np.round(correlation[0],4)))
```

图8.25 GLCM特征的计算

###### 实验8.11：GLCM特征提取

本实验讨论了从GLCM矩阵中提取GLCM特征。执行此任务的Python代码如图8.25所示，其仿真结果如图8.26所示。

## 推论

- 图8.25显示，GLCM特征是从Python命令“graycoprops”中提取的，该命令在“scikit”库中可用。
- 图8.26显示提取了五个GLCM特征，并且对于GLCM矩阵的不同方向，特征值是不同的。

###### 实验8.12：灰度图像的GLCM特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_558_0.png)

本实验讨论了使用Python计算灰度图像的GLCM特征。执行此任务的Python代码如图8.27所示，其仿真结果如图8.28所示。

## 推论

从本实验中可以观察到以下推论：

- 从图8.27中可以观察到，“distances = 1”表示参考像素与直接相邻像素之间的组合作为邻域像素。方向（角度）从“0°”、“90°”、“45°”、“–45°”变化。
- 图8.28显示了Cameraman图像的GLCM特征；从Cameraman图像的GLCM矩阵中总共提取了25个特征。这些特征可以输入到不同的图像处理应用中，例如人脸识别、物体识别、图像分类等。
- 图8.29显示了Cameraman图像在四个不同方向上的GLCM矩阵。少数白色代表Cameraman图像的非零GLCM矩阵。

**任务：** 将“distances”的值更改为2、3、4和5，并评论观察到的GLCM特征。

```python
# Computation of GLCM matrix for a grayscale image using 'scikit'
import numpy as np
from skimage.io import imread
from skimage.feature import graycomatrix, graycoprops
import matplotlib.pyplot as plt
X=imread('cameraman.tif',0);
# Generate GLCM
distances = [1] # Offset
ang = [0,90,45,-45] # Directions
plt.imshow(X,cmap='gray'),plt.title('Input Image'),
plt.xticks([]),plt.yticks([])
plt.figure(figsize=(8,8))
print('            GLCM Features')
print('-----------------------------------------------------------------------')
print('Orientation | Contrast  | Dissimilarity | Homogeneity | Energy  | Correlation ')
print('-----------------------------------------------------------------------')
for k in range(len(ang)):
    glcm = graycomatrix(X, distances=distances, angles = [ang[k]],levels=256)
    out=np.zeros([glcm.shape[0],glcm.shape[1]])
    for i in range(glcm.shape[0]):
        for j in range(glcm.shape[1]):
            out[i][j]=glcm[i][j][0][0]
    plt.subplot(2,2,k+1),plt.imshow(out,cmap='gray')
    plt.title('GLCM of X with Angle ({})\u00b0'.format(ang[k]))
    plt.xticks([]),plt.yticks([])
# Calculate Features from GLCM
contrast = graycoprops(glcm, 'contrast')
dissimilarity = graycoprops(glcm, 'dissimilarity')
homogeneity = graycoprops(glcm, 'homogeneity')
energy = graycoprops(glcm, 'energy')
correlation = graycoprops(glcm, 'correlation')
print('%-11s | %-9s | %-13s | %-11s | %-8s |%-11s' % (ang[k],np.round(contrast[0],4),
    np.round(dissimilarity[0],4),np.round(homogeneity[0],4),
    np.round(energy[0],4),np.round(correlation[0],4)))
plt.tight_layout()
```

图8.27 GLCM特征的计算

GLCM特征

| 方向 | 对比度 | 相异性 | 同质性 | 能量 | 相关性 |
|---|---|---|---|---|---|
| 0 | [518.6036] | [9.1659] | [0.3131] | [0.0383] | [0.9335] |
| 90 | [317.5313] | [8.0933] | [0.2987] | [0.037] | [0.9592] |
| 45 | [713.2679] | [11.5019] | [0.2669] | [0.0343] | [0.9087] |
| -45 | [645.7185] | [11.2735] | [0.2668] | [0.0343] | [0.9173] |

图8.28 Cameraman图像四个方向的GLCM特征

##### 8.2.2 局部二值模式（LBP）

LBP是一种基于纹理的特征，它基于邻域像素与中心像素之间差值的符号。特定像素的LBP计算过程如图8.30所示。从该图中可以观察到，中心像素与其周围的8个邻域像素进行比较。如果中心像素值大于或等于邻域像素值，则输出被赋值为1；否则，输出被赋值为0。对于每个3×3的邻域像素，输出是一个八位二进制码。这个二进制码可以被视为一种二值模式。该二进制码乘以相应的权重，如图8.30所示。最后，在乘以相应权重后，对窗口内的所有值求和。所得结果即为中心像素的LBP值。可以选择任意奇数作为邻域窗口的大小，以避免计算时的中心像素问题。将构建直方图来确定二值模式的频率值。每个模式代表在图像中找到某种二值模式的可能性。直方图的箱数取决于LBP计算中涉及的像素数量。如果LBP使用8个像素，直方图的箱数将是$2^8$或等于256。可以选择任何其他值作为阈值，而不是中心像素。

LBP算子的基本版本使用中心像素值作为$3 \times 3$邻域像素的阈值。阈值操作将创建一个代表纹理特征的二值模式。$3 \times 3$邻域像素的LBP数学计算可以写为

$$\text{LBP}(i,j) = \sum_{n=0}^{7} 2^n f\{X_n - X(i,j)\} \quad (8.14)$$

其中$\text{LBP}(i, j)$是图像$X(i, j)$中心像素处的LBP值。$X_n$是邻域像素。"$n$"表示邻域像素的索引。函数$f\{x\}$可以用数学方式写为

$$f(x) = \begin{cases} 0, & \text{if } x < 0 \\ 1, & \text{if } x \ge 0 \end{cases} \quad (8.15)$$

例如（见图8.30），中心像素78将被选为阈值。如果邻域像素的值小于阈值，则被赋值为0。如果邻域像素的值大于或等于阈值，则被赋值为1。LBP值通过二值矩阵和权重矩阵之间的标量乘法计算得出。最后，所有乘积结果的总和用于表示LBP值。

###### 实验8.13：局部二值模式纹理特征的计算

本实验涉及使用Python计算LBP纹理特征。计算给定图像LBP值的Python代码如图8.31a所示，其仿真结果如图8.31b所示。

## 推论

从本实验可以得出以下推论：

- 从图8.31a可以观察到，LBP的Python命令“local_binary_pattern”是从“scikit”库中导入的。$P$是邻域中的点数，选择为8，中心像素与邻域像素之间的距离（R-半径）固定为1。
- 图8.31b显示，图像X中中心像素（78）的LBP值计算为31，这反映了图8.31b中给出的示例所获得的理论计算结果。
- 对于图像中边界像素的LBP计算，使用了零填充。

## 任务

1. 将图8.31a中Python代码的P值更改为4，并评论观察到的结果。
2. 将图8.31a中Python代码的R值更改为2，并评论观察到的结果。

###### 实验8.14：灰度图像的LBP计算

本实验讨论使用Python计算灰度图像的LBP特征。读取灰度图像，选择邻域中的点数为[2, 4, 8]，并将邻域的半径固定为[1, 2, 4]。计算上述任务的Python代码如图8.32所示，其仿真结果如图8.33所示。

## 推论

从本实验可以得出以下推论：

- 图8.32显示，邻域中的点数（P）在[2, 4, 8]之间变化。中心像素与其邻域之间的距离（即半径）（R）在[1, 2, 4]之间变化。
- 从图8.33可以观察到，灰度图像的LBP随着P和R值的改变而变化。因此，可以为同一图像计算不同的LBP特征，这对于从输入图像中提取更多LBP特征以用于进一步的图像处理应用非常有用。

```python
import numpy as np
from skimage.feature import local_binary_pattern
X=np.array([[110.,102.,110.],[98.,78.,109.],[75.,64.,58.]],'uint8')
P, R = 8, 1
out=local_binary_pattern(X, P, R, method='default')
print('Input matrix, X =\n',X)
print('LBP values of X =\n',out)
```

```
Input matrix, X =
[[110 102 110]
 [ 98  78 109]
 [ 75  64  58]]
LBP values of X =
[[  0. 145.   0.]
 [  6.  31.   4.]
 [  6.  30.  28.]]
```

(a) Python代码

(b) LBP特征

图8.31 GLCM特征的计算。(a) Python代码。(b) LBP特征

```python
from skimage.io import imread
from skimage.feature import local_binary_pattern
import matplotlib.pyplot as plt
X = imread('Clock.tiff',0)
P = [2, 4, 8]
R = [1, 2, 4]
plt.figure(figsize=(12,5)),plt.subplot(2,5,1),plt.imshow(X,cmap='gray');
plt.title('Input Image')
plt.xticks([]),plt.yticks([])
out=[]
k=2
for i in range(len(P)):
    for j in range(len(R)):
        out=local_binary_pattern(X, P[i], R[j], method='default')
        plt.subplot(2,5,k),plt.imshow(out,cmap='gray')
        plt.title('P = {}, R = {}'.format(P[i],R[j]))
        plt.xticks([]),plt.yticks([])
        k=k+1;
```

图8.32 计算LBP特征的Python代码

图8.33 “Clock”图像的LBP特征

##### 8.2.3 方向梯度直方图（HOG）

HOG是另一种纹理特征描述符。它专注于图像中物体的结构或形状。它类似于Canny边缘检测器、尺度不变特征变换（SIFT）特征。HOG特征包含梯度的幅值和角度或方向，因此该特征优于其他特征描述符，如Canny边缘检测器、SIFT等。

HOG作为一种特征描述符，通过计算局部区域内的方向梯度直方图来从图像中提取梯度细节。广泛应用于计算机视觉任务，如物体、人脸和行人检测、文本分类以及光学字符识别（OCR）。在某些情况下，HOG为卷积神经网络（CNN）提供了一个有价值的替代方案。具体来说，当处理有限的数据集或受限的计算资源时，选择HOG可能被证明是有利的。其简单性和在特征提取方面的有效性使其能够与传统机器学习技术（如支持向量机（SVM））无缝兼容。此外，HOG在图像呈现低分辨率或显著像素化的情况下表现出色。在这些情况下，梯度通常比原始像素值提供更可靠的特征，使得HOG成为稳健特征提取的首选。

**方法：** 计算图像中HOG特征所涉及的步骤如下：

步骤1：读取图像并将其调整为64×128，将图像分成8×8或16×16的图像块以提取特征。

步骤2：计算“x”和“y”方向的梯度。
使用3×3的窗口大小，对图像中的每个像素计算输入图像在“x”和“y”方向的梯度，使用公式(8.16)和(8.17)计算：

$$G_x(m,n) = I(m,n+1) - I(m,n-1)$$
$$G_y(m,n) = I(m-1,n) - I(m+1,n)$$

其中$G_x(m,n)$和$G_y(m,n)$表示位于$(m, n)$的像素在“x”和“y”方向的梯度。

步骤3：计算每个梯度像素的幅值和方向或角度。
根据步骤2中计算的图像梯度，计算每个像素的幅值（H）和方向或角度（θ）。每个像素的幅值和角度的计算如下：

$$\text{幅值}(H(m,n)) = \sqrt{G_x^2(m,n) + G_y^2(m,n)}$$
$$\text{方向或角度}(\theta(m,n)) = \left| \tan^{-1} \left( \frac{G_y(m,n)}{G_x(m,n)} \right) \right|$$

步骤4：计算梯度的直方图。
获得图像中每个像素的梯度后，将幅值梯度矩阵和角度梯度矩阵分成8×8块或16×16块。例如，一个8×8块包含9个元素，可以从中计算9点直方图。9点直方图生成一个具有9个箱的直方图，每个箱包含20°角度范围的信息。因此，直方图中的箱数可以使用公式(8.20)计算：

$$\text{箱数} = 9 \text{（范围从 } 0^\circ \text{ 到 } 180^\circ)$$
$$\text{步长}(\Delta\theta) = \frac{180^\circ}{\text{箱数}} = \frac{180^\circ}{9} = 20^\circ$$

上述公式表明，对于9点直方图，箱数为‘9’，角度距离为20°。

第 $j^{\text{th}}$ 个区间的边界计算为 $[\Delta\theta \times j, \Delta\theta \times (j + 1)]$。类似地，第 $j^{\text{th}}$ 个区间的中心值计算如下：

$$C_j = \Delta\theta \times \left(j + \frac{1}{2}\right) \quad (8.21)$$

对于块中的每个单元格，第 $j^{\text{th}}$ 和 $(j + 1)^{\text{th}}$ 个区间的值计算如下：

$$j = \frac{\theta}{\Delta\theta} - \frac{1}{2} \quad (8.22)$$

$$V_j = H \times \left[\frac{\theta}{\Delta\theta} - \frac{1}{2}\right] \quad (8.23)$$

$$V_{j+1} = H \times \left[\frac{\theta - C_j}{\Delta\theta}\right] \quad (8.24)$$

$V_j$ 和 $V_{j+1}$ 的值被追加到直方图中第 $j^{\text{th}}$ 和 $(j + 1)^{\text{th}}$ 个区间的索引处。

一旦计算出每个块的直方图，然后将9点直方图矩阵中的4个块组合在一起形成一个新块（$2 \times 2$）。这种组合可以以8像素的步长重叠进行。一个向量（$4 \times 9$）中的特征总数为36，其排列形式为：

$$f_{b_i} = [b_1, b_2, \cdots, b_{36}] \quad (8.25)$$

步骤5：在 $16 \times 16$ 单元格中归一化梯度。

每个块的 $f_b$ 值通过 $L_2$ 范数进行归一化，其数学表达式为：

$$f_{b_i} = \frac{f_{b_i}}{\sqrt{\|f_{b_i}\|_2^2 + \varepsilon^2}} \quad (8.26)$$

其中 $\varepsilon$ 是一个小值，用于避免归一化过程中的零除错误。

归一化常数“$k$”计算如下：

$$k = \sqrt{b_1^2 + b_2^2 + \dots + b_{36}^2} \quad (8.27)$$

归一化后的 $f_{b_i}$ 用于减少同一物体图像间对比度变化的影响，其计算如下：

$$f_{b_i} = \left[\frac{b_1}{k}, \frac{b_2}{k}, \cdots, \frac{b_{36}}{k}\right] \quad (8.28)$$

```python
from skimage.io import imread
from skimage.transform import resize
from skimage.feature import hog
import matplotlib.pyplot as plt
img = imread('Clock.tiff',0)
plt.figure(figsize=(8,6)),
plt.subplot(1,3,1),plt.imshow(img,cmap='gray')
plt.title('Input Image: size {}'.format(img.shape)),plt.xticks([]),plt.yticks([])
resized_img = resize(img, (64, 128))
plt.subplot(1,3,2),plt.imshow(resized_img,cmap='gray')
plt.title('Resized Image: size {}'.format(resized_img.shape)),plt.xticks([]),plt.yticks([])
fd, hog_image = hog(resized_img, orientations=9, pixels_per_cell=(8, 8),
                    cells_per_block=(2, 2), visualize=True, channel_axis=None)
plt.subplot(1,3,3),plt.imshow(hog_image,cmap='gray')
plt.title('HOG Descriptor: size {}'.format(hog_image.shape)),plt.xticks([]),plt.yticks([])
print('Length of HOG Feature : ', len(fd));
plt.tight_layout()
```

**图 8.34** HOG特征计算

![](img/f88e6a966edb922bd0b2ae87662c6c4b_566_0.png)

**图 8.35** “Clock”图像的HOG特征

步骤6：计算整个图像的HOG特征。
整个图像的HOG特征通过组合每个块中的所有值来计算。对于一个36点的特征向量，水平方向有7个块，垂直方向有15个块。因此，HOG特征的总长度将是（7 × 15 × 36）3780个特征点。

###### 实验 8.15：使用“scikit”库计算灰度图像的HOG特征

本实验讨论了使用Python从给定灰度图像中提取HOG特征。计算灰度图像HOG特征的Python代码如图8.34所示。从该图中可以观察到，输入图像尺寸在第一步被调整为64 × 128。Python命令‘hog’用于计算HOG特征，该命令从“scikit”库导入。执行图8.34中给出的Python代码后，仿真结果如图8.35所示。

#### 8.2 纹理特征

549

## 推断

- 从图8.35可以推断，HOG特征提取的输入图像尺寸为64 × 128。
- 当方向数为9且图像块大小为8 × 8时，HOG特征的长度为3780。

**任务：** 使用方向数为16的值执行图8.34中给出的Python代码，并评论观察到的HOG图像和HOG特征向量的长度。

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
img = cv2.imread('Clock.tiff',0);# Load the grayscale image
# Specify the parameters of HOG descriptor
win_size = img.shape
cell_size,block_size = (8, 8),(16, 16)
block_stride,num_bins = (8, 8), 9
hog = cv2.HOGDescriptor(win_size, block_size, block_stride, cell_size, num_bins)
# Compute the HOG Descriptor for the grayscale image
hog_descriptor = hog.compute(img)
hog_descriptor_reshaped = hog_descriptor.reshape(31,31,2,2,num_bins).transpose((1, 0, 2, 3, 4))
ave_grad = np.zeros((32, 32, num_bins))# initiaize the average gradients
hist_counter = np.zeros((32, 32, 1))# Initialize the Histogram counter
# Add up all the histograms for each cell and count the number of histograms per cell
for i in range(2):
    for j in range(2):
        ave_grad[i:31 + i, j:31 + j] += hog_descriptor_reshaped[:, :, i, j, :]
        hist_counter[i:31 + i,j:31 + j] += 1
ave_grad /= hist_counter;# Calculate the average gradient for each cell
len_vecs = ave_grad.shape[0] * ave_grad.shape[1] * ave_grad.shape[2]
deg = np.linspace(0, np.pi, num_bins, endpoint=False);# no.of bins from 0 to 180 degree
U = np.zeros((len_vecs))
V = np.zeros((len_vecs))
X = np.zeros((len_vecs))
Y = np.zeros((len_vecs))
counter = 0
for i in range(ave_grad.shape[0]):
    for j in range(ave_grad.shape[1]):
        for k in range(ave_grad.shape[2]):
            U[counter] = ave_grad[i, j, k] * np.cos(deg[k])
            V[counter] = ave_grad[i, j, k] * np.sin(deg[k])
            X[counter] = (cell_size[0] / 2) + (cell_size[0] * i)
            Y[counter] = (cell_size[1] / 2) + (cell_size[1] * j)
            counter = counter + 1
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(8, 6))
ax1.set(title='Grayscale Image'),ax1.imshow(img, cmap='gray'),ax1.axis('off')
# Plot the feature vector (HOG Descriptor)
ax2.set(title='HOG Descriptor count = {}'.format(len(hog_descriptor)))
ax2.quiver(Y, X, U, V, color='red', headwidth=0, headlength=0, scale_units='inches', scale=3)
ax2.invert_yaxis(),ax2.set_aspect(aspect=1),ax2.set_facecolor('black'),plt.xticks([]),plt.yticks([])
```

图 8.36 使用CV2库计算HOG特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_568_0.png)

图 8.37 “Clock”图像的HOG特征

###### 实验 8.16：使用“OpenCV”从灰度图像中提取HOG特征

本实验使用OpenCV库计算灰度图像的HOG特征。此计算的Python代码如图8.36所示，其对应的仿真结果如图8.37所示。

## 推断

从本实验可以得出以下推断：

- 从图8.36可以观察到，Python命令“cv2.HOGDescriptor”用于提取HOG参数，“hog.compute”用于计算输入图像的HOG特征。还可以推断出，无需将输入图像调整为（64 × 128 或 128 × 64）。整个图像作为输入提供给“hog.compute”Python命令。所有这些命令都从“cv2”库导入。
- 从图8.37可以看到，HOG特征以特征向量的方向显示。HOG特征向量的长度为34,596。

**任务：** 使用num_bins值为4和16执行图8.36中给出的Python代码。评论观察到的HOG描述符和HOG特征向量的计数。

#### 8.3 形状特征

感兴趣物体的形状可作为特征。对于形状特征提取，必须使用良好的分割算法来检测感兴趣区域或物体的边界。形状特征可以分为（1）基于边界的特征和（2）基于区域的特征。基于边界的特征可以进一步分为直线型、多边形近似、有限元模型和基于傅里叶的形状描述符。

##### 8.3.1 边缘

边缘检测在各种图像处理任务中扮演着至关重要的角色，例如识别和分析图像的边缘或边界。它广泛应用于目标检测、运动检测、图像分割、医学成像和光学字符识别（OCR）等应用中。通过利用边缘特征，可以检测像素强度的变化以及图像内不同区域之间的急剧过渡。这种技术对于执行简单的图像处理操作（如边缘检测或边界提取）尤其有效。在图像数据简单且边缘清晰定义的情况下，它特别有益。

##### 8.3.2 梯度边缘

图像梯度被定义为图像像素的定向变化。在输入灰度图像的每个像素处，梯度获取给定方向上的像素值变化。计算图像的幅值和方向可以检测图像的区域，这被称为边缘。图像梯度可以通过使用核或滤波器来计算。梯度边缘检测器的不同核在表 8.2 中给出。

**实验 8.17：从图像计算梯度边缘特征**
本实验讨论了使用 Python 从灰度图像计算梯度边缘特征。在本实验中，计算了 Roberts、Sobel、Scharr 和 Prewitt 的边缘特征。从灰度图像计算梯度边缘特征的 Python 代码在图 8.38 中给出，其仿真结果如图 8.39 所示。

表 8.2 梯度边缘检测器的不同核

| 序号 | 边缘检测器名称 | 核或滤波器掩码 |
| :--- | :--- | :--- |
| 1. | Roberts | $G_x = \begin{bmatrix} +1 & 0 \\ 0 & -1 \end{bmatrix}, G_y = \begin{bmatrix} 0 & +1 \\ -1 & 0 \end{bmatrix}$ |
| 2. | Sobel | $G_x = \begin{bmatrix} -1 & 0 & +1 \\ -2 & 0 & +2 \\ -1 & 0 & +1 \end{bmatrix}, G_y = \begin{bmatrix} -1 & -2 & -1 \\ 0 & 0 & 0 \\ +1 & +2 & +1 \end{bmatrix}$ |
| 3. | Scharr | $G_x = \begin{bmatrix} +3 & 0 & -3 \\ +10 & 0 & -10 \\ +3 & 0 & -3 \end{bmatrix}, G_y = \begin{bmatrix} +3 & +10 & +3 \\ 0 & 0 & 0 \\ -3 & -10 & -3 \end{bmatrix}$ |
| 4. | Prewitt | $G_x = \begin{bmatrix} +1 & 0 & -1 \\ +1 & 0 & -1 \\ +1 & 0 & -1 \end{bmatrix}, G_y = \begin{bmatrix} -1 & -1 & -1 \\ 0 & 0 & 0 \\ +1 & +1 & +1 \end{bmatrix}$ |

```python
# Gradient edge features
from skimage import io
from skimage.filters import roberts,sobel,scharr,prewitt
import matplotlib.pyplot as plt
I = io.imread("Clock.tiff",as_gray=True)
E_roberts = roberts(I)
E_sobel=sobel(I)
E_scharr=scharr(I)
E_prewitt = prewitt(I)
fig,axes = plt.subplots(nrows=1,ncols=5,sharex=True,sharey=True,figsize=(8,4))
ax = axes.ravel()
ax[0].imshow(I,cmap="gray"),ax[0].set_title("Original_image")
ax[1].imshow(E_roberts,cmap="gray"),ax[1].set_title('Roberts')
ax[2].imshow(E_sobel,cmap="gray"),ax[2].set_title("Sobel")
ax[3].imshow(E_scharr,cmap="gray"),ax[3].set_title("Scharr")
ax[4].imshow(E_prewitt,cmap="gray"),ax[4].set_title("Prewitt")
for a in ax:
    a.axis('off')
plt.tight_layout()
```

图 8.38 使用“scikit”库计算梯度边缘特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_570_0.png)

图 8.39 “Clock”图像的梯度边缘特征

### 推断

- 使用“scikit”库从“Clock”图像中提取了 Roberts、Sobel、Scharr 和 Prewitt 等梯度边缘特征。“Clock”图像的梯度边缘或边缘图如图 8.39 所示。

##### 8.3.3 Kirsch 梯度算子

Kirsch 梯度算子是一种非线性边缘检测器，它在几个预定方向上检测最大边缘强度。该算子采用单个核，并以 45° 增量在所有 8 个方向上旋转，例如 {北 (N)、南 (S)、东 (E)、西 (W)、西北 (NW)、西南 (SW)、东北 (NE) 和东南 (SE)}。边缘幅值计算为所有 8 个方向上的最大幅值。图像的每个像素使用这 8 个核进行卷积。

让我们考虑一个 3 × 3 的图像，其中心像素表示为 A*，由下式给出

$$
\begin{bmatrix}
A_3 & A_2 & A_1 \\
A_4 & A^* & A_0 \\
A_5 & A_6 & A_7
\end{bmatrix} \quad (8.29)
$$

中心像素的梯度幅值计算为

$$
M(i,j) = \max\left(1, \max_{k=0}^{7} \left\{ |5S_k - 3T_k| \right\}\right) \quad (8.30)
$$

其中 $S_k = A_k + A_{k+1} + A_{k+2}$ 且 $T_k = A_{k+3} + A_{k+4} + \cdots + A_{k+7}$。在计算 S 和 T 时，必须执行模 8 运算。

###### 实验 8.18：计算 Kirsch 梯度算子

本实验讨论了使用 Python 计算图像的 Kirsch 梯度算子。使用 Kirsch 算子计算图像梯度的 Python 代码在图 8.40 中给出，其仿真结果如图 8.41 所示。

### 推断

- 图 8.41 显示，给定图像中物体的边界是通过 Kirsch 梯度算子获得的。

```python
# Kirsch Operator
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread("testimage2.JPG")
I_G = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY)
I = cv2.cvtColor(I, cv2.COLOR_BGR2RGB)
plt.figure(figsize=(6,6)),plt.subplot(121),plt.imshow(I),
plt.title("Original image"),plt.axis('off')
M,N = I_G.shape
K_Out = np.zeros([M, N], dtype=int)
K_Out[0, :] = I_G[0, :]
K_Out[:, 0] = I_G[:, 0]
K_Out[M-1, :] = I_G[M-1, :]
K_Out[:, N-1] = I_G[:, N-1]
for i in np.arange(1, M-1):
    for j in np.arange(1, N-1):
        Bloc = I_G[i-1:i+2, j-1:j+2]
        n = 8
        BlocFl = np.zeros(n, dtype=int)
        BlocFl[:3] = Bloc[0,:]
        BlocFl[3] = Bloc[1, -1]
        BlocFl[4:7] = Bloc[-1,:][::-1]
        BlocFl[7] = Bloc[1,0]
        mx = 1
        for k in np.arange(n):
            S = BlocFl[k%n]+BlocFl[(k+1)%n]+BlocFl[(k+2)%n]
            T = (BlocFl[(k+3)%n]+BlocFl[(k+4)%n]+BlocFl[(k+5)%n]+
                 BlocFl[(k+6)%n]+BlocFl[(k+7)%n]);# Modulo-8 operation
            diff = abs((5*S)-(3*T))
            if diff > mx:
                mx = diff
        K_Out[i, j] = mx
I[K_Out > 150]=[255,0,0]
plt.subplot(122),plt.imshow(I,cmap="gray"),plt.title("Kirsch Gradient Detection"),plt.axis('off')
plt.show()
```

图 8.40 计算 Kirsch 梯度算子

##### 8.3.4 Harris 角点检测器

Harris 角点检测器由 Chris Harris 和 Mike Stephens 于 1988 年开发。该 Harris 角点检测器在所有方向上查找中心像素与其相邻像素之间的差异。Harris 角点检测器的数学表达式由下式给出

$$E(x,y) = \sum_{m,n} w(m,n) \left[ I(m+x, n+y) - I(m,n) \right]^2$$

![](img/f88e6a966edb922bd0b2ae87662c6c4b_573_0.png)

图 8.41 Kirsch 梯度算子

其中“I”表示输入图像，“w”是窗口函数，可以是矩形或高斯窗口，“E”是角点。使用二维函数的泰勒级数展开，上式中的项 $I(m + x, n + y)$ 可以写为

$$I(m+x,n+y) = I(m,n) + xI_m(m,n) + yI_n(m,n) + \frac{1}{2!}\left\{x^2I_{mm}(m,n) + xyI_{mn}(m,n) + y^2I_{nn}(m,n)\right\} + \frac{1}{3!}\left\{x^3I_{mmm}(m,n) + x^2yI_{mmn}(m,n) + xy^2I_{mnn}(m,n) + y^3I_{nnn}(m,n)\right\} + \cdots$$

使用一阶近似，上述方程 (8.32) 可以写为

$$I(m+x,n+y) \approx I(m,n) + xI_m(m,n) + yI_n(m,n)$$

现在将方程 (8.33) 代入 (8.31)，我们得到

$$E(x,y) = \sum_{m,n} w(m,n) \left[ I(m,n) + xI_m(m,n) + yI_n(m,n) - I(m,n) \right]^2$$

上述方程可以进一步简化为

$$E(x,y) = \sum_{m,n} w(m,n) \left[ xI_m(m,n) + yI_n(m,n) \right]^2$$

上述方程可以重写为

$$E(x,y) = \sum_{m,n} w(m,n) \left[ x^2I_m^2(m,n) + y^2I_n^2(m,n) + 2xyI_m(m,n)I_n(m,n) \right]$$

上述方程可以写成矩阵形式，我们得到

$$E(x,y) = \sum_{m,n} w(m,n) [x \quad y] \begin{bmatrix} I_m^2 & I_m I_n \\ I_m I_n & I_n^2 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} \quad (8.37)$$

上述方程可以重写为

$$E(x,y) = [x \quad y] \sum_{m,n} w(m,n) \begin{bmatrix} I_m^2 & I_m I_n \\ I_m I_n & I_n^2 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} \quad (8.38)$$

对于小位移 $[x, y]$，使用双线性近似，

$$E(x,y) \cong [x \quad y] M \begin{bmatrix} x \\ y \end{bmatrix} \quad (8.39)$$

其中 M 是一个 $2 \times 2$ 矩阵，由图像导数计算得出，表示为

$$M = \sum_{m,n} w(m,n) \begin{bmatrix} I_m^2 & I_m I_n \\ I_m I_n & I_n^2 \end{bmatrix} \quad (8.40)$$

请注意，强度变化度量 $E$ 与局部自相关函数密切相关，其中 $M$ 表示原点处的形状。设 $\lambda_1$ 和 $\lambda_2$ 为 $M$ 的特征值。$\lambda_1$ 和 $\lambda_2$ 将与局部自相关函数的主曲率成正比，并形成 $M$ 的旋转不变描述。需要考虑以下三种情况：

1. 如果两个曲率都很小，则局部相关函数是平坦的，那么加权图像部分具有近似恒定的强度值。这里，图像块的任意位移对强度度量 $E$ 造成的变化很小。
2. 如果一个曲率高而另一个曲率低，则局部自相关是脊状的，那么只有沿边缘的位移；它表示一个边缘。
3. 如果两个曲率都很高，则局部自相关函数急剧达到峰值，那么任何方向的位移都会增加度量 $E$。这突出了一个角点。

上述讨论在图 8.42 中进行了说明。

###### 实验 8.19：计算 Harris 角点检测器

本实验讨论了使用 Python 计算图像中的 Harris 角点。从灰度图像计算 Harris 角点检测器的 Python 代码在图 8.43 中给出，其仿真结果如图 8.44 所示。

### 推断

- 从图 8.43 可以观察到，“cv2.cornerHarris”用于获取物体的角点。

Sobel和Harris算子的块大小和孔径大小自由参数分别选择为5、5和0.01。物体的边界或角点如图8.44所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_575_0.png)

```python
# Harris Corner detector
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("testimage2.JPG")
I_G = cv2.cvtColor(I, cv2.COLOR_BGR2GRAY)
I= cv2.cvtColor(I, cv2.COLOR_BGR2RGB)
plt.figure(figsize=(6,6))
plt.subplot(121),plt.imshow((I)),plt.title("Original image")
plt.xticks([]),plt.yticks([])
B=5;# Neighbourhood size
K=5;# Aperture parameter for Sobel
H_free=0.01;# Harris free parameter
O_I = cv2.cornerHarris(I_G, B, K, H_free)
D_I = cv2.dilate(O_I, None)
I[D_I > 0.001 * D_I.max()]=[255,0,0]
plt.subplot(122),plt.imshow(I,cmap="gray")
plt.title("Harris corner detector"),plt.xticks([]),plt.yticks([])
plt.show()
```

图8.43 使用CV2计算Harris角点

![](img/f88e6a966edb922bd0b2ae87662c6c4b_576_0.png)

图8.44 Harris角点

##### 8.3.5 拉普拉斯边缘检测

本实验涉及使用Python提取拉普拉斯边缘特征。拉普拉斯算子是一种二阶导数滤波器。如果相邻像素值发生变化，它会检测到边缘点。拉普拉斯滤波器的3×3核由下式给出

$$
\begin{bmatrix}
0 & -1 & 0 \\
-1 & 4 & -1 \\
0 & -1 & 0
\end{bmatrix}
$$

拉普拉斯滤波器核通常包含以数组为中心的十字形负值。角点处为零或正值。中心值可以是正值或负值，这取决于相邻值，且核的总和始终为零。

###### 实验8.20：拉普拉斯边缘检测器

本实验讨论使用Python进行拉普拉斯边缘检测。计算图像拉普拉斯边缘图的Python代码如图8.45所示，其仿真结果如图8.46所示。

### 推论

- 从图8.45可以推断，使用“cv2”库来计算拉普拉斯边缘图。这里使用了“cv2.Laplacian”Python命令。
- 原始图像和拉普拉斯边缘图如图8.46所示。

### 任务

更改图8.45中Python代码的“ddepth”和“ksize”值，并对观察到的结果进行评论。

```python
# Laplacian Edge detector
import cv2
import matplotlib.pyplot as plt
I = cv2.imread("Clock.tiff",0)
O_I = cv2.Laplacian(I,ddepth = 3,ksize = 3)
plt.figure(figsize=(6,6))
plt.subplot(121),plt.imshow(I,cmap="gray"),plt.title("Original image")
plt.axis('off'),plt.subplot(122),plt.imshow(O_I,cmap="gray")
plt.title("Laplacian Edge detector"),plt.axis('off')
plt.show()
```

**图8.45** 使用cv2库计算拉普拉斯边缘特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_577_0.png)

**图8.46** “Clock”图像的拉普拉斯边缘特征

##### 8.3.6 Canny边缘检测器

本实验涉及使用Python进行Canny边缘检测。提取Canny边缘特征的Python代码如图8.47所示，其对应的输出如图8.48所示。

### 推论

从本实验可以得出以下推论：

- 图8.47显示，使用‘Sobel’算子计算“x”和“y”方向的梯度。
- 为Canny边缘检测计算了幅值和方向或朝向。
- 使用不同的方向阈值进行最终的梯度方向计算。
- 最后，通过对幅值和梯度方向进行阈值处理来计算边缘图。
- 从图8.48可以观察到，为Clock图像计算了加粗的边缘图。

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
I = cv2.imread('Clock.tiff', 0)
Blur = cv2.GaussianBlur(I, (5, 5), 0)
G_x = cv2.Sobel(Blur, cv2.CV_64F, 1, 0, ksize=3)
G_y = cv2.Sobel(Blur, cv2.CV_64F, 0, 1, ksize=3)
M = np.sqrt(G_x**2 + G_y**2)
D = np.arctan2(G_y, G_x) * (180 / np.pi);# direction
G_D = np.zeros_like(D); # Gradient direction
G_D[((D >= 0) & (D < 22.5)) | ((D >= 157.5) & (D < 180))] = 0
G_D[(D >= 22.5) & (D < 67.5)] = 45
G_D[(D >= 67.5) & (D < 112.5)] = 90
G_D[(D >= 112.5) & (D < 157.5)] = 135
Lth = 0; # Lower threshold (Direction)
Hth = 100;# Higher threshold
E = np.zeros_like(I);# Edges
E[(M >= Hth) & (G_D == Lth)] = 255
plt.figure(figsize=(6,6))
plt.subplot(121),plt.imshow(I,cmap="gray"),plt.title("Original image")
plt.axis('off'),plt.subplot(122),plt.imshow(E,cmap="gray")
plt.title("Canny Edge Detection"),plt.axis('off')
plt.show()
```

图8.47 使用cv2库计算Canny边缘特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_578_0.png)

图8.48 “Clock”图像的Canny边缘特征

#### 8.4 领域特定特征

领域特定特征提取过程涉及创建特定于某个领域或应用的特征。在图像处理中，领域特定特征可能包括边缘检测、颜色直方图和纹理。

##### 8.4.1 尺度不变特征变换（SIFT）

SIFT提取基于检测关键点和提取局部特征描述符的特征。SIFT特征对尺度、方向和仿射变换具有不变性，广泛应用于计算机视觉任务，如目标识别、图像拼接和3D重建。

计算SIFT的步骤如下：

**步骤1：尺度空间极值检测。**
图像的尺度空间是一个函数$I(m, n, \sigma)$，它是通过对输入图像在不同尺度上进行高斯滤波产生的。尺度空间被划分为八度组，八度组的数量和尺度取决于原始图像的大小。八度组图像的大小是前一个图像大小的一半。
模糊的八度组图像用于查找另一组称为“高斯差分”（DoG）的图像。这些DoG图像对于查找图像中有趣的非常有用。高斯差分模糊图像是由两个不同的“$\sigma$”模糊图像（$\sigma$和$k\sigma$）获得的。此过程在高斯金字塔的不同八度组图像上完成。
有趣的基于像素计算，该像素与其8个相邻像素、下一个尺度的9个像素和前一个尺度的9个像素进行比较。这里，进行26次检查以确定特定像素是否为关键点。如果像素是局部极值，则它是一个潜在的关键点。

**步骤2：关键点定位。**
在上一步中，在图像中识别了许多关键点。一些关键点位于边缘上，或者它们没有足够的对比度。在这两种情况下，这些关键点作为特征没有用处。低对比度点基于尺度空间的泰勒级数展开被移除，以获得更准确的极值位置，如果该极值处的像素值小于阈值。使用海森矩阵（$2 \times 2$）来移除位于边缘上的关键点。

**步骤3：方向赋值。**
根据尺度、梯度幅值和方向，在关键点位置周围考虑一个邻域。创建一个包含36个柱、覆盖$360^\circ$的方向直方图。取直方图中的最高峰值，任何高于80%的峰值也被考虑用于计算方向。它创建具有相同位置和尺度但方向不同的关键点。

**步骤4：关键点描述符。**
在计算关键点描述符时，考虑关键点周围的$16 \times 16$窗口。此外，它被分成16个大小为$4 \times 4$的子块。对于每个子块，计算8柱直方图方向。因此，总共128个柱值（$4 \times 4 \times 8$）被表示为特征向量以形成关键点描述符。最后，为了计算旋转和光照不变的关键点，从每个方向中减去关键点的旋转。归一化后大于0.2的关键点给出光照不变的关键点。

**步骤5：关键点匹配。**

## SIFT 特征提取

```python
import cv2
from matplotlib import pyplot as plt
I = cv2.imread('Clock.tiff',0)
sift = cv2.SIFT_create();# SIFT
key, des = sift.detectAndCompute(I, None);#keypoints and descriptors
I_key = cv2.drawKeypoints(I, key, 0, (255, 0, 0),
                          flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)
I_k_rgb = cv2.cvtColor(I_key, cv2.COLOR_BGR2RGB)
plt.figure(figsize=(8,6))
plt.subplot(121),plt.imshow(I,cmap="gray"),plt.title("Original image")
plt.axis('off'),plt.subplot(122),plt.imshow(I_key)
plt.title("SIFT Key points color"),plt.axis('off')
```

图 8.49 使用 cv2 库计算 SIFT 特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_580_0.png)

图 8.50 “Clock”图像的 SIFT 特征

两个图像之间的关键点通过识别其最近邻来匹配。为此，考虑最近距离与次近距离的比率；如果该比率大于 0.8，则拒绝它们。这消除了两个图像之间 90% 的错误匹配。

###### 实验 8.21：SIFT 特征的计算

本实验讨论使用 Python 提取图像中的 SIFT 特征。提取 SIFT 特征的 Python 代码如图 8.49 所示，其相应结果显示在图 8.50 中。

## 推断

从本实验中可以观察到以下推断：

- 从图 8.49 可以推断，“sift.detectAndCompute”用于计算 SIFT 特征，“cv2.drawKeypoints”用于在图像上绘制关键点。
- 图 8.50 显示了原始图像和 SIFT 关键点，圆的半径决定了输入图像的丰富特征。

##### 8.4.2 FAST（来自加速段测试的特征）

FAST 代表来自加速段测试的特征。它是 Edward Rosten 和 Tom Drummond 于 2006 年引入的一种角点检测方法。FAST 角点检测器计算效率高；因此，它非常适合实时视频处理应用。

FAST 特征提取算法涉及的步骤如下：

步骤 1：在图像中选择一个像素（$I_p$）以被识别为角点像素，并选择合适的阈值（$t$）。

步骤 2：根据图 8.51 所示的图表，选择像素（$I_p$）的 16 个相邻像素。

步骤 3：使用公式 (8.41) 将 16 个相邻像素与像素（$I_p$）和阈值（$t$）进行比较，并识别 16 个像素中较暗、较亮和相似像素的数量。

$$S_p = \begin{cases} \text{darker}, & I_p \le I_p - t \\ \text{similar}, & I_p - t < I_p < I_p + t \\ \text{brighter}, & I_p \ge I_p + t \end{cases}$$

步骤 4：加快算法的处理速度。最初，将位于位置（1、5、9 和 13）的四个像素与像素（$I_p$）进行比较。如果四个像素中至少有三个不低于 $I_p - t$ 或不高于 $I_p + t$，则像素（$I_p$）不能被视为角点像素。因此，拒绝像素（$I_p$）作为可能的兴趣点。

步骤 5：如果四个像素中至少有三个低于 $I_p - t$ 或高于 $I_p + t$，则使用公式 (8.41) 检查所有剩余的 12 个相邻像素。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_581_0.png)

```python
#FAST feature key points
import cv2
from matplotlib import pyplot as plt
I = cv2.imread('Clock.tiff',0)
fast = cv2.FastFeatureDetector_create();# Initiate FAST object
kp = fast.detect(I,None);# find the key points
I1 = cv2.drawKeypoints(I, kp, None, color=(0,255,0))
fast.setNonmaxSuppression(0);# Disable nonmaxSuppression
kp1 = fast.detect(I, None)
I2 = cv2.drawKeypoints(I, kp1, None, color=(0,255,0))
plt.figure(figsize=(12,6))
plt.subplot(131),plt.imshow(I,cmap="gray"),plt.title("Original image")
plt.axis('off'),plt.subplot(132),plt.imshow(I1),plt.title(f"FAST Key points with NMS ({len(kp)})")
plt.axis('off'),plt.subplot(133),plt.imshow(I2)
plt.title(f"FAST Key points without NMS ({len(kp1)})"),plt.axis('off')
plt.show()
```

**图 8.52** 使用 cv2 库计算 FAST 特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_582_0.png)

**图 8.53** “Clock”图像的 FAST 特征

步骤 6：对整个图像像素重复此过程。

步骤 7：使用非极大值抑制（NMS）方法以避免兴趣点选择中的重复性。

###### 实验 8.22：从图像中提取 FAST 特征

本实验涉及使用 Python 从给定图像中提取 FAST 特征。提取图像中 FAST 特征的 Python 代码如图 8.52 所示，其仿真结果显示在图 8.53 中。

## 推断

从本实验中可以得出以下推断：

- 从图 8.52 可以观察到，“CV2”库用于导入 Python 命令“cv2.FastFeatureDetector_create”以计算 FAST 特征，还可以观察到“fast.setNonmaxSuppression”命令用于禁用具有非最大值的特征点。
- 图 8.53 显示了输入图像以及有和没有 NMS 结果的 FAST 关键点。从该图可以得出结论，NMS 中的关键点数量少于图像中的实际关键点数量。

##### 8.4.3 BRIEF（二进制鲁棒独立基本特征）

二进制字符串（位串）充当特征向量，其值为 1 和 0。图像的关键点被描述为特征向量，其长度为 128、256 和 512 位串。计算 BRIEF 涉及的步骤如下：

步骤 1：读取输入图像。

步骤 2：使用高斯滤波平滑输入图像，以降低噪声敏感性并提高描述符的稳定性和可重复性。

步骤 3：将平滑后的图像分割成图像块（P）。使用二进制测试（τ）计算图像块的二进制值，该测试定义为

$$\tau(P: x, y) = \begin{cases} 1, & \text{if } P(x) < P(y) \\ 0, & \text{if } P(x) \geq P(y) \end{cases}$$ (8.42)

其中 $P(x)$ 是位置 $x$ 处的像素值。位置对的集合由二进制测试集 $(n, x, y)$ 唯一定义。“$n$”是二进制特征向量的大小或长度，其值将选择为 128、256 和 512。

步骤 4：最终的 BRIEF 特征向量或描述符使用以下公式计算

$$f_{n_d}(P) = \sum_{1 \leq i \leq n_d} 2^{i-1} \tau(P: X_i, Y_i)$$ (8.43)

其中 $X_i$ 和 $Y_i$ 表示位置向量。

###### 实验 8.23：BRIEF 描述符的计算

本实验涉及使用 Python 从图像计算 BRIEF 描述符。计算 BRIEF 特征向量的 Python 代码如图 8.54 所示，其仿真结果如图 8.55 所示。

## 推断

从本实验中可以得出以下推断：

- 图 8.54 显示导入了“CV2”库，并使用“cv2.xfeatures2d.StarDetector_create()”Python 命令初始化关键点。“cv2.xfeatures2d.BriefDescriptorExtractor_create()”Python 命令用于初始化 BRIEF 描述符。BRIEF 描述符不提供任何查找特征的方法。因此，此处使用 STAR 方法来初始化特征向量。

```python
# BRIEF Feature
import cv2
from matplotlib import pyplot as plt
I = cv2.imread('Clock.tiff',0)
star = cv2.xfeatures2d.StarDetector_create();# Initialize FAST detector
brief = cv2.xfeatures2d.BriefDescriptorExtractor_create();# Initialize BRIEF extractor
kp = star.detect(I,None);# find the keypoints with STAR
kp, des = brief.compute(I, kp);# compute the descriptors with BRIEF
I2 = cv2.drawKeypoints(I, kp, None, color=(255,0,0),
                        flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)
plt.figure(figsize=(12,6)),plt.subplot(131),
plt.imshow(I,cmap='gray'),plt.title('Original image'),plt.axis('off'),
plt.subplot(132),plt.imshow(I2),plt.title(f'BRIEF Key points ({len(kp)})'),
plt.axis('off'),plt.subplot(133),plt.imshow(des),
plt.title(f'Descriptor ({des.shape})'),plt.axis('off')
plt.show()
```

图 8.54 使用 cv2 库计算 BRIEF 特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_584_0.png)

- 图 8.55 显示了输入图像及其 BRIEF 关键点。还显示了大小为 (35 × 32) 的 BRIEF 描述符。

##### 8.4.4 定向 FAST 和旋转 BRIEF (ORB)

ORB 特征描述符使用了 FAST 关键点检测器和 BRIEF 描述符的思想。它是一种非常快速的二进制描述符，具有旋转不变性和抗噪性。

###### 实验 8.24：计算 ORB 描述符

本实验涉及使用 Python 从图像中计算 ORB 描述符。计算 ORB 特征向量的 Python 代码如图 8.56 所示，其仿真结果如图 8.57 所示。

## 推论

从本实验可以得出以下推论：

-   图 8.56 显示导入了 “CV2” 库，并使用 “cv2.ORB_create()” Python 命令初始化该过程。使用 “orb.detectAndCompute” Python 命令来计算 ORB 关键点和描述符。
-   图 8.57 展示了输入图像、ORB 关键点和描述符。圆圈的半径表示特征点的大小。

```python
# ORB Feature extraction
import cv2
from matplotlib import pyplot as plt
I = cv2.imread('Clock.tiff',0)
orb = cv2.ORB_create(34)
kp, des = orb.detectAndCompute(I, None)
# Draw rich key points on input image
I1 = cv2.drawKeypoints(I,
kp,I,color=(255,0,0),flags=cv2.DRAW_MATCHES_FLAGS_DRAW_RICH_KEYPOINTS)
plt.figure(figsize=(12,6)),plt.subplot(131),
plt.imshow(I,cmap="gray"),plt.title("Original image"),plt.axis('off'),
plt.subplot(132),plt.imshow(I1),plt.title(f"ORB Key points ({len(kp)})"),
plt.axis('off'),plt.subplot(133),plt.imshow(des),
plt.title(f"Descriptor ({des.shape})"),plt.axis('off')
plt.show()
```

图 8.56 使用 cv2 库计算 ORB 特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_585_0.png)

#### 8.5 基于频率的特征

基于频率的特征，例如傅里叶描述符，是一种捕获图像频率内容的特征提取方法。这些特征常用于计算机视觉应用，如目标识别、纹理分析、数据压缩和图像检索。基于频率的特征用于数据有限且需要旋转和平移不变性的场合。

##### 8.5.1 基于傅里叶变换的特征

傅里叶变换是一种将时域信号转换为频域信号，反之亦然的数学工具。它使用傅里叶基函数进行转换。傅里叶变换的输出包含输入图像的幅度和相位信息。它将输入信号分解为多个正弦波、余弦波和一个常数信号。输出提供了信号在特定频率上的信息。因此，它能够将高度相关的信号转换为不相关的频谱。这个不相关的频谱可以用作表示输入信号的特征。

**实验 8.25：基于傅里叶变换的特征提取**
本实验使用 Python 从图像中提取傅里叶变换特征。提取傅里叶变换特征的 Python 代码如图 8.58 所示，其仿真结果如图 8.59 所示。

**推论**
从本实验可以得出以下推论：

-   从图 8.58 可以观察到，使用 “cv2.dft” Python 命令来查找傅里叶特征。
-   *fftshift()* 命令将所有频率分量重新排列为从负到正的升序，零频率项位于中心。*fftshift()* 总是将奈奎斯特项放在索引 0 处。
-   为了减少傅里叶特征，将特定半径内的掩码赋值为 1，半径外的假设为 0，并将其与 fftshift 输出相乘。
-   根据掩码的半径，重建的输出会有所不同；如果掩码的半径较小，由于高频分量的丢失，图像会变得模糊，如图 8.59 所示。

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt
I = cv2.imread('Clock.tiff', 0)
DFT = cv2.dft(np.float32(I), flags=cv2.DFT_COMPLEX_OUTPUT)
shift = np.fft.fftshift(DFT)
rad=10
row, col = I.shape
center_row, center_col = row // 2, col // 2
mask = np.zeros((row, col, 2), np.uint8)
mask[center_row - rad:center_row + rad, center_col - rad:center_col + rad] = 1
fft_shift = shift * mask
fft_ifft_shift = np.fft.ifftshift(fft_shift)
I_Rec = cv2.idft(fft_ifft_shift)
M_IRec = cv2.magnitude(I_Rec[:,:,0], I_Rec[:,:,1])
P_IRec = cv2.phase(I_Rec[:,:,0], I_Rec[:,:,1])
plt.figure(figsize=(10,10))
plt.subplot(131), plt.imshow(I, cmap='gray')
plt.title('Input Image'), plt.xticks([]), plt.yticks([])
plt.subplot(132),plt.imshow(M_IRec, cmap='gray')
plt.title('Magnitude Output'), plt.xticks([]), plt.yticks([])
plt.subplot(133), plt.imshow(P_IRec, cmap='gray')
plt.title('Phase Output'), plt.xticks([]), plt.yticks([])
plt.show()
```

图 8.58 使用 cv2 库计算 FFT 特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_587_0.png)

图 8.59 “clock” 图像的 FFT 特征

##### 8.5.2 小波特征

小波是一种数学函数，它将信号分解为不同的频率分量，然后以与其多分辨率尺度相匹配的分辨率研究每个分量。小波变换将图像分解为四个不同的频率分量，如第一级分解中的 “LL”、“LH”、“HL” 和 “HH”，然后仅将 “LL” 子带进一步分解为第二级分解中的四个子带，依此类推。在每一级分解中，每个子带的大小是输入原始大小的一半（即，如果 (M, N) 是输入图像的大小，则输出子带的大小将为 (M/2, N/2)，其中 M 和 N 应为整数，且 (M/2, N/2) 也应为整数）。每个子带的频率分量或系数充当输入图像的小波特征。

###### 实验 8.26：小波特征提取

本实验讨论使用 Python 从输入图像中提取小波特征。从图像中获取小波特征的 Python 代码如图 8.60 所示，其仿真结果如图 8.61 所示。

## 推论

从本实验可以得出以下推论：

-   从图 8.60 可以推断出，导入了 “pywt” 库来查找小波特征。这里使用 “pywt.dwt2()” 命令来获取小波系数。
-   在本实验中，进行了第一级分解。
-   使用 “pywt.threshold()” 命令来保留重要的小波特征，不重要的小波特征被置为零。
-   图 8.61 显示了原始小波子带及其对应的阈值化（50）小波系数。与图 8.61 第一行显示的原始小波系数相比，阈值化的小波系数较少。

```python
import numpy as np
import matplotlib.pyplot as plt
import pywt
import cv2
I = cv2.imread('Clock.tiff', 0)
O_I=np.array(I)
coeffs = pywt.dwt2(O_I,"bior1.3")
th = 50
coeffs_th=[pywt.threshold(c,th,mode="soft") for c in coeffs]
#C_I = pywt.idwt2(coeffs_th,"bior1.3")
plt.figure(figsize=(8,5)),plt.subplot(241),plt.imshow(coeffs[0],cmap="gray")
plt.title("LL"),plt.axis("off"),plt.subplot(242),plt.imshow(coeffs[1][0],cmap="gray")
plt.title("LH"),plt.axis("off"),plt.subplot(243),plt.imshow(coeffs[1][1],cmap="gray")
plt.title("HL"),plt.axis("off"),plt.subplot(244),plt.imshow(coeffs[1][2],cmap="gray")
plt.title("HH"),plt.axis("off"),plt.subplot(245),plt.imshow(coeffs_th[0],cmap="gray")
plt.title(f"LL (Threshold = {th})"),plt.axis("off"),plt.subplot(246),
plt.imshow(coeffs_th[1][0],cmap="gray"),plt.title(f"LH (Threshold = {th})"),plt.axis("off"),
plt.subplot(247), plt.imshow(coeffs_th[1][1],cmap="gray"),plt.title(f"HL (Threshold = {th})"),
plt.axis("off"),plt.subplot(248),plt.imshow(coeffs_th[1][2].astype(np.uint8),cmap="gray")
plt.title(f"HH (Threshold = {th})"),plt.axis("off")
plt.tight_layout()
```

图 8.60 使用 pywt 库计算双正交小波特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_589_0.png)

图 8.61 “Clock” 图像的双正交小波特征

##### 8.5.3 Gabor 特征

Gabor 特征提取过程从将二维 Gabor 滤波器应用于输入图像开始。Gabor 滤波器是 “高斯滤波器” 和 “正弦项” 的组合。Gabor 滤波器的过程由 Gabor 不确定性原理指导，该原理指出频率和时间分辨率的乘积必须大于一个常数。该原理有助于更好地选择方向和频率。Gabor 滤波器的数学定义为

$G(x, y; \lambda, \theta, \psi, \sigma, \gamma) = e^{-\left(\frac{x'^2 + \gamma^2 y'^2}{2\sigma^2}\right)} e^{\left(j\left(2\pi \frac{x'}{\lambda} + \psi\right)\right)}$ (8.44)

其中 $x' = x \cos \theta + y \sin \theta$, $y' = -x \sin \theta + y \cos \theta$。$\lambda$ 表示正弦因子的波长，$\theta$ 表示方向，$\psi$ 表示相位偏移，$\sigma$ 表示高斯函数的标准差，$\gamma$ 表示空间坐标的纵横比，$(x, y)$ 是 Gabor 滤波器的空间坐标。

###### 实验 8.27：Gabor 特征提取

本实验涉及使用 Python 进行 Gabor 特征提取。计算 Gabor 特征提取的 Python 代码如图 8.62 所示，其相应输出如图 8.63 所示。

## 推论

从本实验可以观察到以下推论：

-   图 8.62 显示了 Gabor 特征提取的 Python 代码，“gabor_filter” 被编写为一个函数，其中使用 “cv2.filter2D” 函数来计算滤波器输出。

import cv2
import matplotlib.pyplot as plt

def gabor_filter(I, theta, sigma, lamda, gamma, psi):
    kernel = cv2.getGaborKernel((sigma, sigma), sigma, theta, lamda, gamma, psi)
    gabor_out = cv2.filter2D(I, cv2.CV_8UC3, kernel)
    return gabor_out

I = cv2.imread('Clock.tiff', 0)
theta, sigma, lamda, gamma, psi = 0, 5, 5, 1.5, 0.5
out = gabor_filter(I, theta, sigma, lamda, gamma, psi)
plt.figure(figsize=(10, 5))
plt.subplot(1, 2, 1), plt.imshow(I, cmap='gray'), plt.title('原始图像')
plt.xticks([]), plt.yticks([]), plt.subplot(1, 2, 2), plt.imshow(out, cmap='gray'),
plt.title('Gabor特征'), plt.xticks([]), plt.yticks([])
plt.show()

**图 8.62** 使用cv2库计算Gabor特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_590_0.png)

**图 8.63** “Clock”图像的Gabor特征

- “Clock”图像的Gabor特征如图8.63所示。改变Gabor滤波器参数会产生不同的Gabor特征。这是Gabor滤波器的优势所在。

#### 8.6 深度特征

深度特征也称为深度学习特征或学习特征，它们是在神经网络训练过程中从原始数据中提取的抽象且复杂的表示。深度特征是从输入数据中学习得到的，无需显式编程，这使得深度学习模型能够发现人类难以检测或计算的复杂模式。深度学习模型由具有多层的神经网络组成，用于对数据中的高级抽象进行建模。该模型可以是监督学习或无监督学习，用于计算机视觉应用。

##### 8.6.1 卷积神经网络（CNN）

CNN通常是图像特征提取的首选，因为CNN专门设计用于处理彩色图像，并能执行更复杂的任务，如图像分类、目标检测或分割。在这些任务中，CNN能够提取复杂且具有描述性的特征，并能适应图像中的任何变化，如光照条件、尺度和其他因素。在需要高精度处理图像的情况下，它非常有用，因此是最有效的方法。

**实验 8.28：MNIST数据集的CNN特征提取**

本实验讨论了使用Python从MNIST数据集计算CNN特征。提取CNN特征的Python代码如图8.64所示，其对应的输出如图8.65所示。

**推论**

从本实验可以得出以下推论：

- 从图8.64可以看出，使用了“tensorflow”库进行CNN特征计算。“keras.Sequential”命令用于CNN建模，其中“Dense”命令接收层数和输入大小作为输入，“sigmoid”函数作为激活函数。
- 对应于输入测试图像的CNN特征被绘制出来，如图8.65所示。

##### 8.6.2 自编码器

在CNN架构计算成本过高或标记数据量有限的情况下，可以使用自编码器进行特征提取。在此应用中，自编码器在图像数据集上进行训练，并用于提取特征，这些特征可用于下游的机器学习模型。自编码器通常用于无监督学习任务，如异常检测、降维、图像去噪、压缩和生成新数据点，其目标是学习输入数据的紧凑表示。当输入数据是高维且有噪声时，它们特别有用，因为它们可以帮助去除噪声并提取相关特征。如果任务需要监督学习，如图像分类或目标检测，CNN是更好的选择。在某些情况下，自编码器和CNN可以一起用于特征提取。例如，在迁移学习中，可以使用自编码器从图像数据集中提取特征，然后使用较小的标记数据集通过CNN进行微调。自编码器学习到的特征可以作为CNN的起点，以提高其性能。

```python
from tensorflow import keras
#import tensorflow as tf
import matplotlib.pyplot as plt
import numpy as np

(x_train, y_train), (x_test, y_test) = keras.datasets.mnist.load_data()
plt.figure(figsize=(20, 8)), plt.subplot(241), plt.imshow(x_test[2], cmap='gray'),
plt.title('测试图像-1'), plt.xticks([]), plt.yticks([]),
plt.subplot(242), plt.imshow(x_test[25], cmap='gray'), plt.title('测试图像-2')
plt.xticks([]), plt.yticks([]), plt.subplot(243), plt.imshow(x_test[100], cmap='gray'),
plt.title('测试图像-3'), plt.xticks([]), plt.yticks([]), plt.subplot(244),
plt.imshow(x_test[5000], cmap='gray'), plt.title('测试图像-4'),
plt.xticks([]), plt.yticks([])

x_train = x_train / 255
x_test = x_test / 255
x_train_flatten = x_train.reshape(len(x_train), 28 * 28)
x_train_flatten.shape
x_test_flattened = x_test.reshape(len(x_test), 28 * 28)
x_test_flattened.shape

model = keras.Sequential([keras.layers.Dense(10, input_shape=(784,), activation='sigmoid')])
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
model.fit(x_train_flatten, y_train, epochs=5)
model.evaluate(x_test_flattened, y_test)

y_predicted = model.predict(x_test_flattened)
x = np.arange(0, y_predicted.shape[1])
plt.subplot(245), plt.stem(x, y_predicted[2, :]), plt.xticks(x), plt.xlabel('特征编号'),
plt.ylabel('特征值'), plt.title('测试图像-1 CNN特征')
plt.subplot(246), plt.stem(x, y_predicted[25, :]), plt.xticks(x), plt.xlabel('特征编号'),
plt.ylabel('特征值'), plt.title('测试图像-2 CNN特征')
plt.subplot(247), plt.stem(x, y_predicted[100, :]), plt.xticks(x), plt.xlabel('特征编号'),
plt.ylabel('特征值'), plt.title('测试图像-3 CNN特征')
plt.subplot(248), plt.stem(x, y_predicted[5000, :]), plt.xticks(x), plt.xlabel('特征编号'),
plt.ylabel('特征值'), plt.title('测试图像-4 CNN特征')
plt.show()
```

**图 8.64** 使用“TensorFlow”库计算CNN特征

![](img/f88e6a966edb922bd0b2ae87662c6c4b_592_0.png)

**图 8.65** MNIST样本数据的CNN特征

## ResNet18

ResNet18是残差网络家族的一员，具有72层架构，其中包含18个深度层。该架构的目标是使大量卷积层能够高效运行。在网络中添加多个深度层会导致输出退化。这就是所谓的梯度消失问题，神经网络在通过反向传播机制进行训练时，依赖于梯度下降，沿着损失函数下降以找到最小化权重。ResNet的主要思想是使用跳跃连接，通常称为快捷连接或恒等连接。这些快捷连接通过再次使用前一层的激活来消除梯度消失问题。ResNet18在此过程中使用了批归一化和ReLU激活函数。

###### 实验 8.29：编码器特征（ResNet18）提取

本实验讨论了使用Python进行ResNet18特征提取。计算ResNet18特征的Python代码如图8.66所示，其对应的输出如图8.67所示。

## 推论

从本实验可以得出以下推论：

- 从图8.66可以看出，输入图像被调整为224 × 224，并使用预训练的‘resnet18’进行特征提取。
- 不同层提取的特征如图8.67所示。特征向量的大小减小了。

### 练习

1. 读取RGB彩色图像并使用Python将其转换为YCbCr格式。同时，计算每个通道的颜色矩。
2. 编写一个Python代码，计算灰度图像的剩余GLCM特征（除本章讨论的五个特征之外）。
3. 编写一个Python代码，计算邻域中点数为24（即5 × 5窗口）的局部二值模式（LBP）特征。
4. 使用图像块大小或pixels_per_cell为（16, 16）执行图8.34中给出的Python代码，并评论观察到的HOG图像和HOG特征向量的长度。
5. 获取“Clock”图像的拉普拉斯边缘特征，拉普拉斯核大小为5 × 5。
6. 编写一个Python代码，提取“Cameraman”图像的二级分解小波特征。评论观察到的结果。
7. 提取“Clock”图像的Gabor特征，标准差为20，方向为45°，空间纵横比为2.5。评论观察到的结果。

import torch
import torch.nn as nn
from torchvision import models, transforms
import matplotlib.pyplot as plt
from PIL import Image
import numpy as np

transform = transforms.Compose([transforms.Resize((224, 224)), transforms.ToTensor(),
    transforms.Normalize(mean=0., std=1.)])
i = Image.open(str('tools.jpg'))
i1 = i
model = models.resnet18(pretrained=True)
#print('Model', model)
model_weights, conv_layers = [], []
model_children = list(model.children())
counter = 0
for i in range(len(model_children)):
    if type(model_children[i]) == nn.Conv2d:
        counter += 1
        model_weights.append(model_children[i].weight)
        conv_layers.append(model_children[i])
    elif type(model_children[i]) == nn.Sequential:
        for j in range(len(model_children[i])):
            for child in model_children[i][j].children():
                if type(child) == nn.Conv2d:
                    counter += 1
                    model_weights.append(child.weight)
                    conv_layers.append(child)
print(f"Total convolution layers: {counter}")
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = model.to(device)
i = transform(i)
print(f"I shape before: {i.shape}")
i = i.unsqueeze(0)
print(f"I shape after: {i.shape}")
i = i.to(device)
outputs, names = [], []
for layer in conv_layers[0:]:
    i = layer(i)
    outputs.append(i)
    names.append(str(layer))
print(len(outputs))

图 8.66 使用 torch 库计算自编码器特征

#print feature_maps
for feature_map in outputs:
    print(feature_map.shape)
processed = []
for feature_map in outputs:
    feature_map = feature_map.squeeze(0)
    gray_scale = torch.sum(feature_map, 0)
    gray_scale = gray_scale / feature_map.shape[0]
    processed.append(gray_scale.data.cpu().numpy())
# for fm in processed:
#     print(fm.shape)
fig = plt.figure(figsize=(2*len(processed), len(processed)))
a = fig.add_subplot(int(np.ceil(len(processed)/6)), 6, 1)
imgplot = plt.imshow(l1), a.axis("off")
a.set_title('Input image', fontsize=30)
for i in range(len(processed)):
    a = fig.add_subplot(int(np.ceil(len(processed)/6)), 6, i+2)
    imgplot = plt.imshow(processed[i])
    a.axis("off"), a.set_title(names[i].split('(')[0]+' '+f'{processed[i].shape}', fontsize=30)
plt.savefig(str('feature_maps.jpg'), bbox_inches='tight')

图 8.66（续）

![](img/f88e6a966edb922bd0b2ae87662c6c4b_595_0.png)

图 8.67 工具图像的自编码器特征

8.  编写一个 Python 代码来提取 ResNet50 的深度编码器特征，并对观察到的结果进行评论。
9.  编写一个 Python 代码来提取 LSTM（长短期记忆网络）的深度编码器特征，并对观察到的结果进行评论。
10. 编写一个 Python 代码来提取 GRU（门控循环单元）的深度编码器特征，并对观察到的结果进行评论。

### 客观题

1.  以下哪项是图像中的视觉外观特征？
    (A) GLCM
    (B) SIFT
    (C) CNN
    (D) 直方图

2.  形状特征的一个例子是 ________________。
    (A) 颜色
    (B) LBP
    (C) 小波
    (D) Canny

3.  图像的直方图定义为
    (A) 图像中像素频率的图形表示，是其强度的函数。
    (B) 图像的边缘图
    (C) 将图像的空间信息转换为频率信息。
    (D) 图像强度的图形表示，是频率的函数。

4.  执行以下 Python 代码后，输出将是什么？

    ```
    import cv2
    import matplotlib.pyplot as plt
    l1=cv2.imread('greenredapples.jpg')
    l2 = cv2.cvtColor(l1, cv2.COLOR_BGR2GRAY)
    plt.imshow(l2),plt.axis('off')
    ```

    (A)

    ![](img/f88e6a966edb922bd0b2ae87662c6c4b_596_0.png)

    (B)

    ![](img/f88e6a966edb922bd0b2ae87662c6c4b_596_1.png)

    (C)

    ![](img/f88e6a966edb922bd0b2ae87662c6c4b_597_0.png)

    (D)

    ![](img/f88e6a966edb922bd0b2ae87662c6c4b_597_1.png)

5.  输入图像块为 $\begin{bmatrix} 128 & 90 & 101 \\ 88 & [100] & 87 \\ 101 & 99 & 100 \end{bmatrix}$。中心像素“100”的 LBP 值将是多少？
    (A) 170
    (B) 100
    (C) 99.33
    (D) 255

6.  使用“scikit”库计算 HOG 特征的 Python 命令是
    (A) hog.descriptor
    (B) HoG.descriptor
    (C) hog
    (D) hog.compute

7.  以下哪种滤波器可用于强调图像中的边缘。
    (A) 拉普拉斯
    (B) Canny
    (C) Roberts
    (D) Sobel

8.  领域特定特征的一个例子是
    (A) 直方图
    (B) LBP
    (C) SIFT
    (D) DFT

9.  哪种滤波器用于计算 Gabor 特征？
    (A) 拉普拉斯
    (B) 高通
    (C) Hessian
    (D) 高斯

10. ResNet18 包含 ________ 层架构，其中有 ________ 个深度卷积层。
    (A) 64, 18
    (B) 72, 50
    (C) 72, 18
    (D) 18, 72

11. 陈述 1：自编码器是一种监督学习技术
    陈述 2：自编码器的输出与输入完全相同。
    (A) 陈述 1 和 2 都为真
    (B) 陈述 1 为真，陈述 2 为假
    (C) 陈述 1 为假，陈述 2 为真
    (D) 陈述 1 和 2 都为假

12. 过零点的概念被以下哪种算子采用？
    (A) Robert 算子
    (B) Prewitt 算子
    (C) 拉普拉斯算子
    (D) Sobel 算子

### 客观题答案

| 题号 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | D | D | A | A | A | C | A | C | D | C | D | C |

### 预习题答案

1.  图像特征是图像中物体的部分或模式，有助于识别它们。它们包含图像中物体的边缘和兴趣点，提供了关于图像中物体的丰富信息。

2.  图像特征大致分为（1）通用特征和（2）领域特定特征。通用特征包括颜色、纹理和形状特征。领域特定特征进一步分为（1）指纹、（2）人脸和（3）概念特征。

3.  颜色是一个重要特征，可以帮助人类轻松识别图像。它也是最广泛使用的低级视觉特征之一，并且对图像大小和方向具有不变性。

4.  纹理是一种低级视觉特征，可以区分图像中的感兴趣区域。它指的是物体固有的表面属性，包含有关表面结构排列及其与周围环境关系的信息。例如，纹理特征可以识别物体是柔软还是粗糙。

5.  HOG 指的是梯度方向直方图特征或描述符，可以在指定位置获得。HOG 计算涉及以下步骤：
    (a) 计算整个图像上的图像梯度幅值和方向。使用阈值处理，将小的梯度幅值设为零。
    (b) 将单元格网格居中于图像位置。
    (c) 对于每个单元格，通过量化梯度方向形成方向直方图；为每个这样的方向区间添加阈值化的梯度幅值。
    (d) 将直方图堆叠成长度为 [方向区间数 × 单元格数] 的一维数组。
    (e) 归一化一维数组值，这将是 HOG 特征。

6.  重要的 GLCM 特征包括（1）对比度、（2）相异性、（3）同质性、（4）角二阶矩和（5）相关性。

7.  SIFT 代表尺度不变特征变换，基于检测关键点和提取局部特征描述符。SIFT 特征对尺度、方向和仿射变换具有不变性。因此，它可用于计算机视觉应用，如物体识别、图像拼接和 3D 重建。

8.  局部特征的优点如下：
    (a) 局部性：特征是局部的，对遮挡和杂乱具有鲁棒性。
    (b) 区分性：它可以轻松区分大型物体数据库。
    (c) 数量：单个图像具有数百或数千个特征。
    (d) 效率：它用于实时环境。
    (e) 通用性：它可以在不同情况下利用不同的特征。

9.  手工特征是指为特定任务从图像中提取的、人工设计的、领域特定的特征，包括尺度不变特征变换（SIFT）、方向梯度直方图（HOG）、加速鲁棒特征（SURF）、局部二值模式（LBP）等技术。深度特征是从深度学习算法中自动获得的学习特征。

10. 自编码器是一种旨在学习数据表示的神经网络，通常用于无监督学习任务。自编码器可以通过将数据压缩到低维空间然后重建它来捕获数据中的有意义模式。

11. 自编码器的主要组件是（1）编码器、（2）解码器和（3）潜在空间表示。编码器将数据压缩到低维空间。潜在空间或瓶颈层是数据被压缩的层，解码器从该层生成重建。解码器将压缩数据重建回原始输入空间。

12. 特征提取将任意数据转换为数值特征。特征选择是一种降维技术。降维是在保留显著特征的同时减少数据集中特征数量的过程。特征选择对于降低计算复杂度和避免过拟合问题是必要的。

### 参考文献

1.  Richard Duda, Peter Hart 和 David Stork，《模式分类》，Wiley出版社，2007年。
2.  Christopher M. Bishop，《模式识别与机器学习》，Springer出版社，2006年。
3.  Sergios Theodoridis, Konstantinos Koutroumbas，《模式识别》，Academic Press出版社，2008年。
4.  Edward Rosten 和 Tom Drummond，“用于高速角点检测的机器学习”，发表于第九届欧洲计算机视觉会议，第1卷，2006年，第430–443页。
5.  Edward Rosten, Reid Porter, 和 Tom Drummond，“更快更好：一种基于机器学习的角点检测方法”，发表于IEEE模式分析与机器智能汇刊，2010年，第32卷，第105-119页。
6.  Michael Calonder, Vincent Lepetit, Christoph Strecha, 和 Pascal Fua，“BRIEF：二进制鲁棒独立基本特征”，第十一届欧洲计算机视觉会议（ECCV），希腊克里特岛伊拉克利翁。Springer LNCS，2010年9月。
7.  Deng, L. (2012)。用于机器学习研究的手写数字图像MNIST数据库。IEEE信号处理杂志，29(6)，141–142。
8.  Robert M. Haralick, K. Shanmugam 和 I. Dinstein，“用于图像分类的纹理特征”，发表于IEEE系统、人与控制论汇刊，第SMC-3卷，第6期，第610-621页，1973年11月。

## 第9章
图像压缩

学习目标
阅读本章后，读者将能够

-   理解与图像压缩相关的术语和含义。
-   理解不同类型的图像压缩。
-   执行数字图像的无损压缩。
-   执行数字图像的有损压缩。
-   理解基于字典的图像压缩方案。
-   实现基于变换的图像压缩方案。

### 本章路线图

本章的路线图以流程图形式给出如下（图9.1）：

### 实验前问题

1.  图像压缩的目标是什么？
2.  图像压缩方案有哪些类型？
3.  列举几种无损压缩方案。
4.  列出有损压缩算法。
5.  空间冗余是什么意思？
6.  频谱冗余是什么意思？
7.  什么是心理视觉冗余，如何最小化它？
8.  什么是编码冗余？如何消除它？
9.  熵的重要性是什么？
10. 如何评估无损压缩算法的性能？
11. 用于评估有损压缩方案的性能指标有哪些？

补充信息 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_9。

© 作者，根据与Springer Nature Singapore Pte Ltd.的独家许可，2025年
S Esakkirajan 等，《数字图像处理》，
https://doi.org/10.1007/978-981-96-6382-8_9

![](img/f88e6a966edb922bd0b2ae87662c6c4b_602_0.png)

图 9.1 本章路线图

12. 著名的JPEG图像压缩标准中使用了哪种变换技术？
13. 什么是分形图像压缩？

#### 9.1 引言

图像压缩是一种在不降低图像质量或信息的前提下，用更少的比特表示图像数据的算法。图像压缩可以通过减少图像中存在的冗余来实现。图像的冗余分为四种类型：（1）空间冗余，（2）频谱冗余，（3）编码冗余，和（4）心理视觉冗余。

#### 9.2 空间冗余或像素间冗余

空间冗余利用图像中不同像素之间的相似性或相关性。它也被称为像素间冗余。这允许从一个像素的邻近像素来估计该像素值。如果邻近像素值相同，则它包含高空间冗余，这可以通过任何变换技术或游程编码来减少。

图9.2显示了一个图像块，突出了高和低空间冗余信息。从该图中，可以观察到被圈出的像素值及其最近邻具有相似的值，这具有高空间冗余，而被标记为方形的像素及其邻近像素则不同。这表明该像素与其邻域的空间冗余较少。通常，图像中的平滑区域包含高空间冗余，而边缘部分的空间冗余非常少。

#### 9.3 频谱冗余

频谱冗余存在于彩色图像中。通常，彩色图像由三种原色（如红、绿、蓝）组合而成。每个颜色分量都可以表示图像内容的信息。颜色通道之间的相关性称为频谱冗余。频谱冗余可以通过使用子采样过程以及将RGB转换为YUV、RGB转换为YCbCr和RGB转换为HSI来最小化。

**实验9.1：编写Python代码以证明彩色图像具有冗余信息，并且RGB到YUV的转换可以去除冗余信息**

本实验涉及使用Python将RGB转换为YUV。执行此任务的Python代码如图9.3所示，其仿真结果如图9.4所示。从图9.3中，可以观察到使用了内置命令“cv2.cvtColor(C_img, cv2.COLOR_RGB2YUV)”。

**推论**

从图9.4中，可以得出以下推论

-   红色、绿色和蓝色分量中包含的信息彼此相似。从这些图中，我们可以获得关于输入图像的信息。因此，红色、绿色和蓝色信息是冗余的。
-   图9.4的第二行是Y、U和V分量的输出，提供了关于输入图像的不同信息。Y分量给出输入图像的亮度分量（即它携带更多关于输入图像的信息）。而U和V是色度分量，它们携带颜色信息，并且这两个是非冗余的。
-   因此，通过这个实验，可以使用RGB到YUV的转换来去除RGB图像中的冗余信息。

```python
import cv2
import matplotlib.pyplot as plt
C_img = cv2.imread('Seg1.jpeg')
YUV = cv2.cvtColor(C_img, cv2.COLOR_RGB2YUV)
plt.figure(),plt.subplot(2,3,1),
plt.imshow(C_img[:,:,0],cmap='gray'),plt.title('Red'),plt.axis('off')
plt.subplot(2,3,2),plt.imshow(C_img[:,:,1],cmap='gray'),plt.title('Green'),plt.axis('off')
plt.subplot(2,3,3),plt.imshow(C_img[:,:,2],cmap='gray'),plt.title('Blue'),plt.axis('off')
plt.subplot(2,3,4),plt.imshow(YUV[:,:,0],cmap='gray'),plt.title('Y'),plt.axis('off')
plt.subplot(2,3,5),plt.imshow(YUV[:,:,1],cmap='gray'),plt.title('U'),plt.axis('off')
plt.subplot(2,3,6),plt.imshow(YUV[:,:,2],cmap='gray'),plt.title('V'),plt.axis('off')
```

图 9.3 用于RGB到YUV转换的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_604_0.png)

图 9.4 图9.3中给出的Python代码的结果

## 任务

1.  执行RGB到L*a*b*的转换，并验证两种颜色空间中的信息表示。[提示：使用cv.COLOR_RGB2Lab]。
2.  执行RGB到L*a*b*的转换，并验证两种颜色空间中的信息表示。[提示：使用cv2.COLOR_RGB2HSV]。
3.  执行RGB到Lab的转换，并验证两种颜色空间中的信息表示。[提示：使用cv.COLOR_RGB2YCrCb]。
4.  编写Python代码以从YCrCb格式获取回RGB彩色图像。[提示：使用cv2.COLOR_YCrCb2RGB]。

#### 9.4 编码冗余

通常，数据可以以符号的形式存在，这些符号将是图像数据的像素值。这些符号由代码编码，代码的长度在图像压缩中起着主要作用。较短长度的代码用于编码更频繁出现的符号，而较长长度的代码用于很少出现的符号。这将实现图像压缩。例如，符号的概率表示为

$$P(X_k) = \frac{m_k}{M}, \quad \text{for } k = 0, 1, 2, \dots, L-1 \qquad (9.1)$$

其中 $X_k$ 是符号，$m_k$ 表示出现次数，$M$ 是数据的长度。唯一符号的总数为 $L$。每个符号的代码长度表示为 $l(X_k)$。表示整个数据所需的平均比特数由下式衡量

$$L_{\text{avg}} = \sum_{k=0}^{L-1} l(X_k) P(X_k) \qquad (9.2)$$

使用可变长度代码（如霍夫曼编码）来表示每个符号。代码的平均长度将小于代码的实际长度。因此，霍夫曼编码可用于通过为高概率符号分配较少的比特数，为低概率符号分配较多的比特数来减少编码冗余。例如，要编码的单词是“SUCCESS”。每个符号的概率由 $\{C = 2/7, E = 1/7, S = 3/7, U = 1/7\}$ 给出。根据较高的概率，为每个符号分配以下二进制代码 $\{S = “1”, C = “00”, E = “010”, U = “011”\}$。根据上述二进制代码，单词“SUCCESS”的编码比特流为 $\{“1011000001011”\}$。编码比特流中的总比特数为13。假设符号使用8位ASCII码，传输单词“SUCCESS”需要 $(7 \times 8)$ 56比特，而使用根据其概率为每个符号分配的二进制代码，仅需要13比特。现在，压缩比将是 $(56/13 = 4.3077)$，这是通过输入数据中的编码冗余实现的。使用适当的编码技术，如香农-范诺编码、霍夫曼编码和游程编码，将减少编码冗余。

#### 9.5 心理视觉冗余

心理视觉冗余的存在是由于人类感知无法察觉原始数据中的细微变化。人类视觉系统对缓慢变化和光照的渐变比对感知更精细的细节和强度的快速变化更敏感。例如，人眼对

## 9 图像压缩

图 9.5 心理视觉冗余。(a) 原始图像。(b) 压缩图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_606_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_606_1.png)

(a) 原始图像

(b) 压缩图像

人眼对暗部强度差异的感知比对亮部差异更敏感，对不同绿色色调的差异感知也比对红色或蓝色的差异更敏感。这些关于人眼对颜色及其强度敏感度差异的考量，构成了心理视觉冗余。对于人类视觉感知而言，某些信息的相对重要性较低。例如，如果灰度图像用较少的比特数进行量化，人眼可能察觉不到差异，这种信息的损失被称为“心理视觉冗余”。这种冗余可以在图 9.5 中观察到。从该图可以看出，第一张图是原始的 8 位灰度图像，第二张是经过矢量（LBG）量化的图像。人眼很难察觉这两张图像之间的误差。

#### 9.6 性能指标

目前有许多性能指标可用于验证图像压缩算法的性能。本节将讨论几种性能指标，如压缩比、压缩因子、均方误差、峰值信噪比和平均结构相似性指数。这些指标被广泛用于分析压缩算法的性能。

##### 9.6.1 压缩比

压缩比（CR）是用于量化被压缩数据或输入数据量的度量。它是原始图像大小与压缩（编码）后图像大小的比值。压缩比的数学表达式为

压缩比(CR) = 原始图像大小 / 压缩图像大小 (9.3)

##### 9.6.2 相对数据冗余 (R)

相对数据冗余是压缩的一个可量化度量，其值范围从 0 到 1。相对数据冗余的计算公式为

相对数据冗余 $(R) = \left(1 - \frac{1}{\text{CR}}\right)$ (9.4)

##### 9.6.3 PSNR

解压缩图像的性能可以通过峰值信噪比（PSNR）以分贝（dB）为单位进行量化。PSNR（dB）的数学表达式为

PSNR (dB) $= 20 \log_{10} \left( \frac{\max(X)}{\sqrt{\text{MSE}}} \right)$ (9.5)

其中“X”代表输入的原始图像，max(X) 表示原始图像的最大像素值。MSE 表示原始图像（X）与重建或解压缩图像（Y）之间的均方误差。MSE 可以通过以下公式获得

MSE $= \frac{1}{MN} \sum_{m=0}^{M-1} \sum_{n=0}^{N-1} (X(m,n) - Y(m,n))^2$ (9.6)

其中“M”和“N”分别表示图像的行数和列数。

##### 9.6.4 MSSIM

结构相似性指数是一种基于感知的模型。在该度量中，图像退化被视为结构信息感知的变化。它衡量两幅图像之间的相似性，比较两幅图像局部区域之间的相似性。用于计算 SSIM 的数学表达式为

SSIM$_i(X,Y) = \frac{(2\mu_X\mu_Y + C_1)(2\sigma_X\sigma_Y + C_2)}{(\mu_X^2 + \mu_Y^2 + C_1)(\sigma_X^2 + \sigma_Y^2 + C_2)}$ (9.7)

其中 $\mu_X$ 和 $\mu_Y$ 分别是图像 $X$ 和 $Y$ 的局部均值。$\sigma_X$ 和 $\sigma_Y$ 分别是图像 $X$ 和 $Y$ 的局部标准差。$C_1$ 和 $C_2$ 是常数。“$i$”代表图像的第 $i$ 个局部区域或块。从公式 (9.7) 可以看出，输入图像被细分为多个块，对每个块计算 SSIM，然后通过所有块 SSIM 的平均值来计算图像的整体 SSIM。这被称为平均 SSIM，计算公式为

$$\text{MSSIM}(X,Y) = \frac{1}{K} \sum_{i=1}^{K} \text{SSIM}_i(X,Y) \qquad (9.8)$$

其中“$K$”是块或局部区域的数量。

#### 9.7 无损压缩方案

无损压缩方案用于压缩输入数据，并能从压缩数据中恢复原始数据。在此方案中，输入数据与重建数据之间没有损失。因此，它被称为“无损压缩方案”。一些无损方案包括游程编码、霍夫曼编码、算术编码、Lempel-Ziv 编码、不带量化器的差分脉冲编码调制等。

##### 9.7.1 熵

熵是一个度量，它给出了编码源中符号所需的平均比特数。熵可以通过以下公式计算

$$H = -\sum_{i=1}^{N} p_i \log_2(p_i) \text{ 比特/符号} \qquad (9.9)$$

其中 $p_i$ 表示第 $i$ 个符号的概率，$N$ 表示源数据中唯一符号的数量。源中所有符号的概率之和必须等于一。

**实验 9.2：获取摄像师图像的熵**

本实验讨论灰度图像的熵度量计算。执行此任务的 Python 代码如图 9.6a 所示，其仿真结果如图 9.6b 所示。

#### 推论

- 从图 9.6 可以看出，输入图像是“摄像师”图像，它是一幅灰度图像。其像素值在 0 到 255 之间。
- 摄像师图像的熵为 7.0097 比特/符号。这表明需要 7.0097 比特来表示每个像素或符号。

```python
import cv2
import numpy as np
#Step 1: Reading the image
I1=cv2.imread('cameraman.tif',0)
(m,n)=I1.shape
#Step 2: Obtaining the histograms
hist1 = cv2.calcHist ([I1], [0], None, [256], [0, 256]);
P=hist1/(m*n);
H=[0]
for i in range(len(P)):
    if P[i]>0:
        H1=(-P[i])*np.log2(P[i])
        H=H+H1
print('Entropy =',H,'bits/symbol')
```

(a) Python 代码

Entropy = [7.00971628] bits/symbol

(b) 熵输出

图 9.6 摄像师图像的熵度量。(a) Python 代码。(b) 熵输出

```python
import cv2
import numpy as np
I1=np.zeros([8,8],'uint8')
I1[2:6,2:6]=255
I1[(1,6),1:7]=128
(m,n)=I1.shape
hist1 = cv2.calcHist ([I1], [0], None, [256], [0, 256]);
P=hist1/(m*n);# Probability of each pixel
H=[0]
for i in range(len(P)):
    if P[i]>0:
        H1=(-P[i])*np.log2(P[i])
        H=H+H1
print('Input image:', I1)
print('Entropy =',H,'bits/symbol')
```

(a) Python 代码

Input image: [[ 0  0  0  0  0  0  0  0]
 [  0 128 128 128 128 128 128  0]
 [  0  0 255 255 255 255  0  0]
 [  0  0 255 255 255 255  0  0]
 [  0  0 255 255 255 255  0  0]
 [  0  0 255 255 255 255  0  0]
 [  0 128 128 128 128 128 128  0]
 [  0  0  0  0  0  0  0  0]]
Entropy = [1.41973677] bits/symbol

(b) 熵输出

图 9.7 三种灰度级图像的熵度量。(a) Python 代码。(b) 熵输出

**实验 9.3：生成一个大小为 8 × 8、像素值为 0、128 和 255 的图像。获取该图像的熵并评论观察到的结果**

本实验涉及生成一个具有三个灰度级（0、128、255）的 8 × 8 图像，并计算输入图像的熵。执行此任务的 Python 代码如图 9.7a 所示，其熵结果如图 9.7b 所示。

#### 推论

从图 9.7b 可以看出，图像中有三个灰度级（0、128、255），图像大小为 8 × 8。熵为 1.4197 比特/像素，很明显，图像中的灰度级或符号数量越少，冗余就越多。如果熵较低，则表示一个像素或符号所需的比特数较少。

**实验 9.4：计算图像的熵（方法二）**

本实验涉及生成一个具有三个灰度级（0、128、255）的 8 × 8 图像，并仅使用“numpy”库计算输入图像的熵。执行此任务的 Python 代码如图 9.8a 所示，其熵结果如图 9.8b 所示。

#### 推论

- 从图 9.8b 可以看出，图像中有三个灰度级（0、128、255），图像大小为 8 × 8。
- 熵为 1.4197 比特/像素，很明显，图像中的灰度级或符号数量越少，图像中的冗余就越多。
- 熵是输入图像信息内容的度量。

任务：生成一个 8 × 8 的二值图像，计算其熵值，并评论观察到的结果。

##### 9.7.2 游程编码

游程编码是一种无损压缩方案，它以字符字符串作为输入，并计算字符串中重复字符的数量。RLE 的输出是计数和字符。这种编码可用于数据压缩。例如，让我们考虑输入到 RLE 的字符串为“AAAAAAACCCCCCCC”，RLE 的输出将是“6A7C”。即，编码字符串的格式为（游程，重复字符）。

###### 实验 9.5：编写 Python 代码，使用游程编码获取输入字符串的编码字符串

本实验讨论了使用游程编码对输入字符串进行编码。执行此任务的 Python 代码如图 9.9a 所示，其编码输出的仿真结果如图 9.9b 所示。

```python
l1="AMMAAPPA"
enc_out,count,prev, bits = [], 0, None, 16;
for c in l1:
    if prev==None:
        prev = c
        count+=1
    else:
        if prev!=c:
            enc_out.append((count, prev))
            prev=c
            count=1
        else:
            if count<(2**bits)-1:
                count+=1
            else:
                enc_out.append((count, prev))
                prev=c
                count=1
enc_out.append((count, prev))
print('Input string:',l1)
print('Encoded output:',enc_out)
```

```
Input string: AMMAAPPA
Encoded output: [(1, 'A'), (2, 'M'), (2, 'A'), (2, 'P'), (1, 'A')]
```

(a) Python 代码

(b) 结果

图 9.9 RLE 的 Python 代码及其结果。(a) Python 代码。(b) 结果

### 推论

从本实验中，可以得出以下推论：

- 输入数据是字符串，RLE 的输出也是字符串。
- 从输出看，第一个字符表示字符的游程长度，第二个字符是字符串中的字符。
- 输入数据包含更多相同字符的重复，这意味着输入数据中存在更多冗余，因此可以实现良好的压缩。

### 任务

1.  使用输入字符串 “AAAAAAAAAAAABBBBBBBBBBBBB” 执行图 9.9a 中给出的 Python 代码，并对观察到的输出进行评论。
2.  使用输入字符串 “ABABABABABABABABABABABABA” 执行图 9.9a 中给出的 Python 代码，并对观察到的输出进行评论。

###### 实验 9.6：编写 Python 代码解码 RLE 输出

本实验帮助我们从压缩的 RLE 输出中恢复输入字符串。执行此任务的 Python 代码如图 9.10a 所示，其仿真结果如图 9.10b 所示。

```python
# RLE decoding for grayscale image
enc_out=[(12, 'A'), (12, 'B')]
De_out=""
for rl in enc_out:
    r,p = rl[0], rl[1]
    for i in range(r):
        De_out=De_out + p
print('Encoded Input:',enc_out)
print('Decoded Output:',De_out)
```

```
Encoded Input: [(12, 'A'), (12, 'B')]
Decoded Output:
AAAAAAAAAAAAABBBBBBBBBBBB
```

(a) Python 代码

(b) 结果

图 9.10 游程解码的 Python 代码及其结果。(a) Python 代码。(b) 结果

### 推论

- 本实验的结果表明，输出字符串的长度大于编码输入字符串的长度。

###### 实验 9.7：使用游程编码对灰度图像进行编码

本实验讨论了使用游程编码器对图像进行编码。为此，生成了一个大小为 8 × 8 的图像，包含三个灰度级 {0, 128, 255}。该图像使用游程编码器进行编码。执行上述任务的 Python 代码如图 9.11 所示，其仿真结果如图 9.12 所示。

```python
# Gray scale image RLE
import numpy as np
l1=np.zeros([8,8])
l1[2:6,2:6]=255
l1[(1,6),1:7]=128
fl1 = l1.flatten()
enc_out,count,prev, bits = [], 0, None, 8;
for c in fl1:
    if prev==None:
        prev = c
        count+=1
    else:
        if prev!=c:
            enc_out.append((count, prev))
            prev=c
            count=1
        else:
            if count<(2**bits)-1:
                count+=1
            else:
                enc_out.append((count, prev))
                prev=c
                count=1
enc_out.append((count, prev))
print('Input Image:',l1)
print('Encoded output:',enc_out)
```

图 9.11 灰度图像 RLE 的 Python 代码

```
Input Image: [[ 0.  0.  0.  0.  0.  0.  0.  0.]
 [ 0. 128. 128. 128. 128. 128. 128.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0. 128. 128. 128. 128. 128. 128.  0.]
 [ 0.  0.  0.  0.  0.  0.  0.  0.]]
Encoded output: [(9, 0.0), (6, 128.0), (3, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (3, 0.0), (6, 128.0), (9, 0.0)]
```

图 9.12 灰度图像的 RLE 输出

### 推论

从本实验中，可以得出以下推论：

- 输入图像的大小为 8 × 8，灰度级为 0、128 和 255。即该图像中有三个唯一符号。
- 从 Python 代码中，“bits” 表示窗口的长度。
- 编码输出显示了游程及其符号或字符。如果将所有游程值相加，结果为 64，这是给定图像中的总符号或像素数。

###### 实验 9.8：从 RLE 输出解码灰度图像

本实验解释了使用 Python 对游程编码器进行解码。编码输出和输入大小作为输入馈送到解码器。输出将是与输入图像大小相同的灰度图像。用于解码 RLE 的 Python 代码如图 9.13 所示，其仿真结果如图 9.14 所示。

```python
# RLE decoding for grayscale image
import numpy as np
enc_out=[(9, 0.0), (6, 128.0), (3, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (3, 0.0), (6, 128.0), (9, 0.0)]
De_out=[]
shape=[8,8]
for rl in enc_out:
    r,p = rl[0], rl[1]
    De_out.extend([p]*r)
dimg = np.array(De_out).reshape(shape)
print('Encoded Input:',enc_out)
print('Decoded Output:',dimg)
```

```
Encoded Input: [(9, 0.0), (6, 128.0), (3, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (4, 0.0), (4, 255.0), (3, 0.0), (6, 128.0), (9, 0.0)]
Decoded Output: [[ 0.  0.  0.  0.  0.  0.  0.  0.]
 [ 0. 128. 128. 128. 128. 128. 128.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0.  0. 255. 255. 255. 255.  0.  0.]
 [ 0. 128. 128. 128. 128. 128. 128.  0.]
 [ 0.  0.  0.  0.  0.  0.  0.  0.]]
```

图 9.14 RLE 的解码结果

### 推论

- 从图 9.14 可以确认，RLE 解码器的结果与图 9.12 中显示的输入完全匹配。
- 因此，游程编码方案是一种无损压缩方案。

###### 实验 9.9：使用 RLE 对摄影师图像进行编码和解码

本实验涉及使用游程编码器对摄影师图像进行编码和解码。执行此任务的 Python 代码如图 9.15 所示，其相应输出如图 9.16 所示。

```python
# Encode and decode the cameraman image using RLE
import numpy as np
import matplotlib.pyplot as plt
import cv2
l1=cv2.imread('cameraman.tif',0);
fl1 = l1.flatten()
enc_out,count,prev, bits = [], 0, None, 16;
for c in fl1:
    if prev==None:
        prev = c
        count+=1
    else:
        if prev!=c:
            enc_out.append((count, prev))
            prev=c
            count=1
        else:
            if count<(2**bits)-1:
                count+=1
            else:
                enc_out.append((count, prev))
                prev=c
                count=1
enc_out.append((count, prev))
De_out=[]
shape=l1.shape
for rl in enc_out:
    r,p = rl[0], rl[1]
    De_out.extend([p]*r)
dimg = np.array(De_out).reshape(shape)
plt.figure(),plt.subplot(1,2,1),plt.imshow(l1,cmap='gray'),plt.title('Input Image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(dimg,cmap='gray'),plt.title('Decoded Image'),plt.axis('off')
```

图 9.15 执行灰度图像 RLE 的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_615_0.png)

图 9.16 使用 RLE 的输入和解码输出

### 推论

- 从图 9.16 可以观察到，输入图像和解码图像相同，这表明 RLE 是一种无损编码算法。

##### 9.7.3 霍夫曼编码

霍夫曼编码是一种变长编码方法，由 David Albert Huffman 于 1952 年开发。霍夫曼码是最优码，为每个符号分配一个码字。这种编码基于数据或输入字符串中使用的字母出现的概率。在此编码中，较短的码字或符号用于分配在数据或输入中出现更频繁的符号。霍夫曼编码的结果将实现平均码字长度尽可能接近信源熵。给定数据的概率是先验估计的，然后可以确定霍夫曼码表，并且它必须与编码器和解码器共享。霍夫曼编码遵循前缀码原则。前缀码是指一个码字不会作为另一个码字的前缀出现。因此，它是可唯一解码的。

## 霍夫曼编码图解

让我们以单词“COLLEGE”为例，使用霍夫曼编码对其进行编码。从给定的单词中，可以观察到使用了字母“C”、“E”、“G”、“L”和“O”。每个字母的概率计算如下：

$$P(X) = \frac{\text{字母 } X \text{ 的数量}}{\text{输入字符串的长度}}$$

对于字符“C”，$P(C)$ 计算为

$$P(C) = \frac{1}{7}$$

类似地，对于其他字符，如下所示：$P(E) = \frac{2}{7}, P(G) = \frac{1}{7}, P(L) = \frac{2}{7}, P(O) = \frac{1}{7}$。将这些概率按降序排列，结果如表 9.1 第一列所示。从底部取出最小的两个概率相加，然后进行降序排列，如表 9.1 第二列所示。重复此过程，直到剩下两个概率。

###### 实验 9.10：编写 Python 代码计算单词“COLLEGE”的二进制霍夫曼码

本实验讨论使用 Python 实现二进制霍夫曼编码。二进制霍夫曼编码的 Python 代码如图 9.17 所示。从该图中可以观察到，二叉树概念的构建被用于实现二进制霍夫曼码树。执行图 9.17 中给出的 Python 代码后，仿真结果如图 9.18 所示。这里显示了给定输入单词“COLLEGE”中使用的字母及其对应的二进制码，这与上一节讨论的示例一致。

表 9.1 霍夫曼编码计算

| 概率 | 阶段-I | 阶段-II | 阶段-III |
| :--- | :--- | :--- | :--- |
| $P(L) = 2/7$ (00) | 2/7 (00) | 3/7 (1) | 4/7 (0) |
| $P(E) = 2/7$ (01) | 2/7 (01) | 2/7 (00) | 3/7 (1) |
| $P(C) = 1/7$ (11) | 2/7 (10) | 2/7 (01) | |
| $P(O) = 1/7$ (100) | 1/7 (11) | | |
| $P(G) = 1/7$ (101) | | | |

```python
input_data = 'COLLEGE'
# Node tree creation
class NodeTree(object):
    def __init__(self, L = None, R = None):
        self.L, self.R = L, R
    def children(self):
        return (self.L, self.R)
# Huffman coding
def Huffman_tree(node, L=True, String=''):
    if type(node) is str:
        return {node: String}
    (l, r) = node.children()
    D = dict()
    D.update(Huffman_tree(l, True, String + '1'))
    D.update(Huffman_tree(r, False, String + '0'))
    return D
# Calculation of no.of occurrences
occur = {}
for c in input_data:
    if c in occur:
        occur[c] += 1
    else:
        occur[c] = 1
occur = sorted(occur.items(), key=lambda x: x[1], reverse=True)
nodes = occur
while len(nodes) > 1:
    (key1, c1) = nodes[-1]
    (key2, c2) = nodes[-2]
    nodes = nodes[:-2]
    node = NodeTree(key1, key2)
    nodes.append((node, c1 + c2))
    nodes = sorted(nodes, key=lambda x: x[1], reverse=True)
huffman_Code = Huffman_tree(nodes[0][0])
print(' Alphabet | Huffman code ')
print('-------------------------')
for (char, frequency) in occur:
    print(' %-8r |%%8s' % (char, huffman_Code[char]))
```

图 9.17 二进制霍夫曼编码的 Python 代码及其结果

## 推断

- 从图 9.18 可以观察到，仿真结果与理论结果一致。

600

9 图像压缩

图 9.18 仿真结果

| 字母 | 霍夫曼码 |
| :--- | :--- |
| 'L' | 00 |
| 'E' | 01 |
| 'C' | 11 |
| 'O' | 100 |
| 'G' | 101 |

###### 实验 9.11：灰度图像的霍夫曼编码

本实验讨论使用二进制霍夫曼码进行图像编码。为此，生成了一个具有三个灰度级 {0, 128, 255} 的 8 × 8 测试图像。该图像使用二进制霍夫曼编码器进行编码。执行上述任务的 Python 代码如图 9.19 所示，其仿真结果显示在图 9.20 中。对于霍夫曼编码算法的 Python 实现，从“Collections”库中导入了“Python Counter”。Python Counter 是一个容器，用于保存容器中每个元素的计数。Counter 是字典类内部可用的一个子类。

## 推断

从本实验中，可以得出以下推断：

- 输入图像的大小为 8 × 8，灰度级为 0、128 和 255。也就是说，该图像中有三个唯一符号。
- 从图 9.20 所示的输出可以推断，概率较高的符号被分配了较少的比特数。也就是说，码字“0”被分配给了符号“0”，其概率高于其他符号“255”和“128”。这说明了霍夫曼码是一种变长码。
- 从霍夫曼码可以推断，没有一个码字是下一个码字的前缀。因此，霍夫曼码是一种“前缀码”。

###### 实验 9.12：使用霍夫曼编码对八位灰度图像进行编码

本实验讨论对给定的八位灰度（摄影师图像）图像进行霍夫曼编码的计算。执行此任务的 Python 代码如图 9.21 所示，其仿真结果如图 9.22 所示。

## 推断

- 从图 9.22b 可以观察到，概率较高的像素占用较短的二进制码长度，而概率较低的像素占用较长的二进制码长度。

任务：编写一个 Python 代码，从编码的比特流中解码出原始消息。

```python
# Huffman Encode for image patch
import numpy as np
from collections import Counter
l1=np.zeros([8,8],'uint8');#input patch
l1[2:6,2:6]=255;
l1[(1,6),1:7]=128
print('Input :', l1)
fimg = l1.flatten().tolist()
pxs = len(fimg)
tbl = Counter(fimg)
occur = {k:v/pxs for k,v in tbl.items()}
occur =(sorted(occur.items(), key=lambda x: x[1], reverse=True))
nodes = occur
# Node tree creation
class NodeTree(object):
    def __init__(self, L = None, R = None):
        self.L, self.R = L, R
    def children(self):
        return (self.L, self.R)
# Huffman coding
def Huffman_tree(node, L=True, String=''):
    if type(node) is int:
        return {node: String}
    (l, r) = node.children()
    D = dict()
    D.update(Huffman_tree(l, True, String + '1'))
    D.update(Huffman_tree(r, False, String + '0'))
    return D
while len(nodes) > 1:
    (key1, c1) = nodes[-1]
    (key2, c2) = nodes[-2]
    nodes = nodes[:-2]
    node = NodeTree(key1, key2)
    nodes.append((node, c1 + c2))
    nodes = sorted(nodes, key=lambda x: x[1], reverse=True)
huffman_Code = Huffman_tree(nodes[0][0])
print('Huffman Encoder Output:')
print(' Pixel | Probability | Huffman code ')
print('---------------------------------------')
i=0;
for (c, frequency) in occur:
    print(' %-8r | %-11s | %-12s' % (c, occur[i][1], huffman_Code[c]))
    i=i+1;
```

图 9.19 灰度图像霍夫曼编码的 Python 代码

602

9 图像压缩

图 9.20 灰度图像的霍夫曼编码输出

![](img/f88e6a966edb922bd0b2ae87662c6c4b_620_0.png)

##### 9.7.4 算术编码

算术编码是一种无损压缩方案，它根据数据中每个唯一符号的出现概率来压缩数据。

### 算术编码

算术编码算法涉及以下步骤：

**步骤 1：** 计算数据中每个唯一符号的出现频率。然后，使用出现频率计算每个唯一符号的出现概率。

**步骤 2：** 初始时，整个范围是 [0, 1)。使用步骤 1 计算出的出现概率计算累积和，并将每个唯一符号分配到一个概率区间。

**步骤 3：** 对于数据中的每个符号，根据该符号概率区间的上界和下界缩小整个区间。符号 (X) 的新下界和上界可以通过以下公式获得

$$\text{low}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{low}_{\text{range}}(X))$$ (9.11)

$$\text{high}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{high}_{\text{range}}(X))$$ (9.12)

其中 $\text{low}_{\text{range}}$ 指符号 (X) 的低范围，$\text{high}_{\text{range}}$ 表示符号 (X) 的高范围。区间可以通过符号 (X) 的高范围和低范围之差获得。然后，计算新的累积和，并将每个唯一符号分配到新区间内的范围。

## 哈夫曼编码

```python
import cv2
import matplotlib.pyplot as plt
from collections import Counter

l1 = cv2.imread('cameraman.tif', 0)
plt.imshow(l1, cmap='gray'), plt.title('Input Image'), plt.axis('off')
fimg = l1.flatten().tolist()
pxs = len(fimg)
tbl = Counter(fimg)
occur = {k: v / pxs for k, v in tbl.items()}
occur = sorted(occur.items(), key=lambda x: x[1], reverse=True)
nodes = occur

# 节点树创建
class NodeTree(object):
    def __init__(self, L=None, R=None):
        self.L, self.R = L, R

    def children(self):
        return (self.L, self.R)

# 哈夫曼编码
def Huffman_tree(node, L=True, String=''):
    if type(node) is int:
        return {node: String}
    (l, r) = node.children()
    D = dict()
    D.update(Huffman_tree(l, True, String + '1'))
    D.update(Huffman_tree(r, False, String + '0'))
    return D

while len(nodes) > 1:
    (key1, c1) = nodes[-1]
    (key2, c2) = nodes[-2]
    nodes = nodes[:-2]
    node = NodeTree(key1, key2)
    nodes.append((node, c1 + c2))
    nodes = sorted(nodes, key=lambda x: x[1], reverse=True)

huffman_Code = Huffman_tree(nodes[0][0])
print('Huffman Encoder Output:')
print(' Pixel | Probability | Huffman code ')
print('---------------------------------------')
i = 0
for (c, frequency) in occur:
    print(' %-8r | %-20s | %-12s' % (c, occur[i][1], huffman_Code[c]))
    i = i + 1
```

图 9.21 灰度图像哈夫曼编码的Python代码

![img](img/f88e6a966edb922bd0b2ae87662c6c4b_622_0.png)

| 像素 | 概率 | 哈夫曼码 |
|---|---|---|
| 14 | 0.0257110595703125 | 10101 |
| 13 | 0.0233306884765625 | 11011 |
| 9 | 0.0225372314453125 | 11110 |
| 12 | 0.022216796875 | 11111 |
| ... | ... | ... |
| 246 | 6.103515625e-05 | 01110111111011 |
| 252 | 4.57763671875e-05 | 000100100001100 |
| 245 | 3.0517578125e-05 | 0001001000011010 |
| 253 | 1.52587890625e-05 | 0001001000011011 |

**(a) 输入图像**

**(b) 哈夫曼码输出示例**

**图 9.22** 灰度图像的哈夫曼编码输出。(a) 输入图像。(b) 哈夫曼码输出示例

**步骤 4：** 计算待编码的标签值，即最后一个符号的上界和最后一个符号的下界的平均值。这可以写成

$$\text{标签} = \frac{\text{最后一个符号的上界} + \text{最后一个符号的下界}}{2} \quad (9.13)$$

编码器的源由 $S = \{w, 0.5, i, 0.25, n, 0.25\}$ 给出。获取待编码单词“win”的标签值。

算术编码算法中的编码首先将所有符号的累积概率表示在一条从0到1的线上。

现在，要编码单词“win”，第一个要编码的字母是“w”。符号“w”的新低范围可以通过以下公式获得

$$\text{low}_{\text{new}}(w) = \text{low} + \text{interval} \times (\text{low}_{\text{range}}(w)) \quad (9.14)$$

将相应的值（即 low($w$) = 0, interval = 0.5–0 = 0.5, low$_{\text{range}}(w)$ = 0）代入公式 (9.14)，我们得到

$$\text{low}_{\text{new}}(w) = 0 + 0.5 \times (0) = 0$$

类似地，符号“w”的新高范围可以通过以下公式获得

$$\text{high}_{\text{new}}(w) = \text{low} + \text{interval} \times (\text{high}_{\text{range}}(w)) \quad (9.15)$$

现在，将值（即 low($w$) = 0, interval = 0.5–0 = 0.5, high$_{\text{range}}(w)$ = 1）代入公式 (9.15)，我们得到

$$\text{high}_{\text{new}}(w) = 0 + 0.5 \times (0.5) = 0.25$$

类似地，符号“i”和“n”的新低范围和新高范围由以下公式给出

$$\text{low}_{\text{new}}(i) = 0 + 0.5 \times (0.5) = 0.25$$
$$\text{high}_{\text{new}}(i) = 0 + 0.5 \times (0.75) = 0.375$$
$$\text{low}_{\text{new}}(n) = 0 + 0.5 \times (0.75) = 0.375$$
$$\text{high}_{\text{new}}(n) = 0 + 0.5 \times (1) = 0.5$$

在编码单词“win”的第一个字母（“w”）之后，low$_{\text{new}}$ 和 high$_{\text{new}}$ 分别为 0 和 0.5。更新后的累积和如图 9.23（第二个）所示。

现在单词“win”的第二个字母是“i”，单词“win”的每个符号的新低范围和新高范围更新如下：
字母“i”的区间为 (interval = 0.375–0.25 = 0.125)，低范围为 0.25。

$$\text{low}_{\text{new}}(w) = 0.25 + 0.125 \times (0) = 0.25$$
$$\text{high}_{\text{new}}(w) = 0.25 + 0.125 \times (0.5) = 0.3125$$
$$\text{low}_{\text{new}}(i) = 0.25 + 0.125 \times (0.5) = 0.3125$$
$$\text{high}_{\text{new}}(i) = 0.25 + 0.125 \times (0.75) = 0.34375$$
$$\text{low}_{\text{new}}(n) = 0.25 + 0.125 \times (0.75) = 0.34375$$
$$\text{high}_{\text{new}}(n) = 0.25 + 0.125 \times (1) = 0.375$$

![img](img/f88e6a966edb922bd0b2ae87662c6c4b_623_0.png)

编码字母“i”后更新的累积和如图 9.23（见第三列）所示。

单词“win”的最后一个字母是“n”。因此，标签值是根据“n”更新后的低范围和高范围计算的。由以下公式给出

$$\text{标签} = \frac{0.34375 + 0.375}{2} = 0.359375$$

###### 实验 9.13：使用算术编码对单词“Win”进行编码，源编码器由 {w = 0.5, i = 0.25, n = 0.25} 给出

用于获取单词“win”标签值的Python代码如图 9.24 所示。执行图 9.24 中给出的Python代码后，输出的标签值为“0.359375”，这与理论结果一致。

## 算术解码

算术编码器包含编码和解码算法；编码器将根据给定的输入单词生成标签值作为输出。解码器将从标签值、符号、概率和单词长度中恢复原始单词。算术解码算法的步骤如下：

**步骤 1：** 获取标签值、符号及其概率的字典，以及单词的长度。

**步骤 2：** 将下界和上界分别初始化为 0 和 1。根据给定的符号及其概率提及累积和。

**步骤 3：** 在累积和之间找到与标签值对应的符号。

**步骤 4：** 使用以下公式更新解码符号 (X) 的新低范围和新高范围：

$$\text{low}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{low}_{\text{range}}(X)) \quad (9.16)$$

$$\text{high}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{high}_{\text{range}}(X)) \quad (9.17)$$

**步骤 5：** 重复步骤 3 到步骤 4，直到达到单词的长度。

标签值为 0.359375，每个符号的概率为 {w = 0.5, i = 0.25, n = 0.25}，单词长度为 3。

首先，将下界和上界分别初始化为 0 和 1，并提及每个符号的累积和。

现在，将标签值拟合到累积和图上。与标签值对应的符号是第一个解码符号。在这种情况下，标签值为 0.359375，它拟合在符号“w”上，如图 9.25（第一个图）所示。

根据符号“w”的低范围和高范围，新的累积和图更新如下：

```python
def get_cumulative_sum(low, up, prob_ls):
    cum_sum = [round(low, 8)]
    interval = round((up - low), 8)
    sym_low = round(low, 8)
    for prob in prob_ls:
        sym_up = sym_low + (interval * prob)
        cum_sum.append(round(sym_up, 8))
        sym_low = round(sym_up, 8)
    return cum_sum

#print('Cumulative sum for interval [0, 1): ', cum_sum)

def sym_new_interval(cum_sum, unique_symbol):
    interval_dict = {}
    i = 0
    j = 0
    while i < len(cum_sum) - 1:
        key = unique_symbol[j]
        low = cum_sum[i]
        up = cum_sum[i + 1]
        interval_dict[key] = [low, up]
        i += 1
        j += 1
    return interval_dict

def get_tag(prob, unique_symbol, Inp_data):
    prob_ls = []
    for key, value in prob.items():
        prob_ls.append(value)
    cum_sum = get_cumulative_sum(0.0, 1.0, prob_ls)
    #print('Cumulative sum for interval [0, 1): ', cum_sum)
    interval_dict = sym_new_interval(cum_sum, unique_symbol)
    tag = 0.0
    for c in Inp_data:
        sym_interval = interval_dict.get(c)
        sym_low = sym_interval[0]
        sym_up = sym_interval[1]
        tag = round(((sym_low + sym_up) / 2.0), 6)
        cum_sum = get_cumulative_sum(sym_low, sym_up, prob_ls)
        interval_dict = sym_new_interval(cum_sum, unique_symbol)
    return tag

prob = {'w': 0.5, 'i': 0.25, 'n': 0.25}
unique_symbol = ['w', 'i', 'n']
Inp_data = 'win'
tag = get_tag(prob, unique_symbol, Inp_data)
print('The tag value for ', '"', Inp_data, '"', ' is ', tag)
```

图 9.24 使用算术编码对单词“win”进行编码的Python代码

## 图像压缩

图 9.25 解码单词“win”

![](img/f88e6a966edb922bd0b2ae87662c6c4b_626_0.png)

区间为 (0.5–0 = 0.5)，将此值代入以下公式，我们得到

$$\text{low}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{low}_{\text{range}}(X))$$
$$\text{high}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{high}_{\text{range}}(X))$$
$$\text{low}_{\text{new}}(w) = 0 + 0.5 \times (0) = 0$$
$$\text{high}_{\text{new}}(w) = 0 + 0.5 \times (0.5) = 0.25$$
$$\text{low}_{\text{new}}(i) = 0 + 0.5 \times (0.5) = 0.25$$
$$\text{high}_{\text{new}}(i) = 0 + 0.5 \times (0.75) = 0.375$$
$$\text{low}_{\text{new}}(n) = 0 + 0.5 \times (0.75) = 0.375$$
$$\text{high}_{\text{new}}(n) = 0 + 0.5 \times (1) = 0.5$$

更新后的累积和图如图 9.25 所示（参考第二个图）。现在将标签值 0.359375 拟合到更新后的累积和图上，得到的符号是“i”，这是第二个解码符号。这在图 9.25（第二个图）中进行了说明。

新区间为 (0.375–0.25 = 0.125)，low 为 0.25，并更新每个符号的新下限范围和上限范围，我们得到

$$\text{low}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{low}_{\text{range}}(X))$$
$$\text{high}_{\text{new}}(X) = \text{low} + \text{interval} \times (\text{high}_{\text{range}}(X))$$
$$\text{low}_{\text{new}}(w) = 0.25 + 0.125 \times (0) = 0.25$$
$$\text{high}_{\text{new}}(w) = 0.25 + 0.125 \times (0.5) = 0.3125$$
$$\text{low}_{\text{new}}(i) = 0.25 + 0.125 \times (0.5) = 0.3125$$
$$\text{high}_{\text{new}}(i) = 0.25 + 0.125 \times (0.75) = 0.34375$$
$$\text{low}_{\text{new}}(n) = 0.25 + 0.125 \times (0.75) = 0.34375$$
$$\text{high}_{\text{new}}(n) = 0.25 + 0.125 \times (1) = 0.375$$

更新后的累积图如图 9.25（第三个图）所示。现在，将标签值拟合到第三个累积图上，与标签值对应的符号是“n”。因此，第三个解码符号是“n”。这在图 9.25（第三个图）中进行了说明。编码单词的长度为 3，因此停止解码过程。最终，解码后的单词是“win”。

###### 实验 9.14：从标签值及其源编码器细节解码单词“Win”

本实验使用 Python 从标签和源编码器细节解码单词“win”。用于执行此任务的 Python 代码如图 9.26 所示。执行图 9.26 中给出的 Python 代码后，解码输出为“win”，与编码单词一致。

###### 实验 9.15：算术编码实现

使用算术编码方案对消息“INDIA”进行编码。
本实验涉及使用 Python 实现算术编码。算术编码器的 Python 代码如图 9.27 所示，其对应的仿真结果如图 9.28 所示。

### 推断

- 待编码的单词是“INDIA”，长度为 5 个字符或符号。单词“INDIA”的编码标签值为 0.21385，可在图 9.28 中观察到。

###### 实验 9.16：编写 Python 代码，根据给定的每个符号概率、数据长度和标签值解码数据

本实验讨论使用 Python 从编码标签值、每个符号的概率和数据长度解码原始内容。算术解码算法的 Python 代码如图 9.29 所示，其仿真结果如图 9.30 所示。

### 推断

- 从图 9.30 可以观察到，执行图 9.29 中给出的 Python 代码后，仿真输出为“INDIA”，这是图 9.27 中给出的算术编码算法 Python 代码的输入。
- 解码算法的输出与输入相同。因此，算术编码是一种无损编码方案。

任务：在图 9.29 给出的 Python 代码中，将标签值从 LSD 到 MSD 设为零，并评论观察到的结果。

```python
## Arithmetic Decoding
prob={'w': 0.5, 'i': 0.25, 'n': 0.25};
data_len,tag,prob_ls,unique_symbol=3,0.359375,[],[]
print('Probability of each symbol: ',prob)
print('length of the word: ', data_len)
print('Encoded tag value: ',tag)
def get_cum_sum(low, up, prob_ls):
    cum_sum = [round(low,4)]
    interval = round((up - low),4)
    sym_low = round(low,4)
    for prob in prob_ls:
        sym_up = sym_low + (interval * prob)
        cum_sum.append(round(sym_up,4))
        sym_low = round(sym_up,4)
    return cum_sum
def sym_new_interval(cum_sum, unique_symbol):
    interval_dict = {}
    i,j = 0,0
    while i < len(cum_sum) - 1:
        key = unique_symbol[j]
        low = cum_sum[i]
        up = cum_sum[i + 1]
        interval_dict[key] = [low, up]
        i += 1
        j += 1
    return interval_dict
for key, value in prob.items():
    prob_ls.append(value)
    unique_symbol.append(key)
cum_sum = get_cum_sum(0.0, 1.0, prob_ls)
interval_dict = sym_new_interval(cum_sum, unique_symbol)
i,data_char_ls,c_low,c_up = 0,[],0.0,1.0
while i < data_len:
    for key, value in interval_dict.items():
        low,up = value[0],value[1]
        if (tag > low) and (tag < up):
            c_low = low
            c_up = up
            data_char_ls.append(key)
            break
    cum_sum = get_cum_sum(c_low, c_up, prob_ls)
    interval_dict = sym_new_interval(cum_sum, unique_symbol)
    i += 1
decode=''
for e in data_char_ls:
    decode += e;
print('Decoded word: ',decode)
```

图 9.26 使用算术编码解码单词“win”的 Python 代码

```python
# Arithmetic Encoder
Inp_data = 'INDIA';# input('Enter the message:');
data_len = len(Inp_data)
print('The word to be encoded: ', Inp_data)
print('The length of the word: ', data_len)
#Identify the unique symbol in the input data
unique_symbol = []
for c in Inp_data:
    unique = True
    for e in unique_symbol:
        if e == c:
            unique = False
            break
    if unique:
        unique_symbol.append(c)
print('Unique symbol in the input: ', unique_symbol)
# Calculate the frequency of occurrence of each symbol
freq = {}
for c in unique_symbol:
    symbol_freq = 0
    for e in Inp_data:
        if c == e:
            symbol_freq += 1
    freq[c] = symbol_freq
print('Frequency of each unique symbol: ', freq)
#Obtain the probability of each symbol
prob = {}
for key, value in freq.items():
    prob[key] = round((value/data_len),4);
    # probability of occurrence of a unique symbol = frequency/data length
#print('Occurring probability of each unique symbol: ', prob)
prob_ls = []
def get_cumulative_sum(low, up, prob_ls):
    cum_sum = [round(low,4)]
    interval = round((up - low),4)
    sym_low = round(low,4)
    for prob in prob_ls:
        sym_up = sym_low + (interval * prob)
        cum_sum.append(round(sym_up,4))
        sym_low = round(sym_up,4)
    return cum_sum
#print('Cumulative sum for interval [0, 1]: ', cum_sum)
```

图 9.27 算术编码器的 Python 代码

```python
def sym_new_interval(cum_sum, unique_symbol):
    interval_dict = {}
    i = 0
    j = 0
    while i < len(cum_sum) - 1:
        key = unique_symbol[j]
        low = cum_sum[i]
        up = cum_sum[i + 1]
        interval_dict[key] = [low, up]
        i += 1
        j += 1
    return interval_dict
def get_tag(prob, unique_symbol, lnp_data):
    prob_ls = []
    for key, value in prob.items():
        prob_ls.append(value)
    cum_sum = get_cumulative_sum(0.0, 1.0, prob_ls)
    #print('Cumulative sum for interval [0, 1): ', cum_sum)
    interval_dict = sym_new_interval(cum_sum, unique_symbol)
    tag = 0.0
    for c in lnp_data:
        sym_interval = interval_dict.get(c)
        sym_low = sym_interval[0]
        sym_up = sym_interval[1]
        tag = round(((sym_low + sym_up) / 2.0),6)
        cum_sum = get_cumulative_sum(sym_low, sym_up, prob_ls)
        interval_dict = sym_new_interval(cum_sum, unique_symbol)
    return tag
tag = get_tag(prob, unique_symbol, lnp_data);
print('The tag value for ', "''",lnp_data,"''",' is ', tag)
print('Probability of the symbol:',prob)
```

图 9.27（续）

待编码的单词：INDIA
单词的长度：5
输入中的唯一符号：['I', 'N', 'D', 'A']
每个唯一符号的频率：{'I': 2, 'N': 1, 'D': 1, 'A': 1}
“ INDIA ”的标签值为 0.21385
符号的概率：{'I': 0.4, 'N': 0.2, 'D': 0.2, 'A': 0.2}

图 9.28 仿真结果

## 算术解码

```python
prob = {'I': 0.4, 'N': 0.2, 'D': 0.2, 'A': 0.2}
data_len, tag, prob_ls, unique_symbol = 5, 0.21385, [], []
print('Probability of each symbol: ', prob)
print('length of the word: ', data_len)
print('Encoded tag value: ', tag)

def get_cum_sum(low, up, prob_ls):
    cum_sum = [round(low, 4)]
    interval = round((up - low), 4)
    sym_low = round(low, 4)
    for prob in prob_ls:
        sym_up = sym_low + (interval * prob)
        cum_sum.append(round(sym_up, 4))
        sym_low = round(sym_up, 4)
    return cum_sum

def sym_new_interval(cum_sum, unique_symbol):
    interval_dict = {}
    i, j = 0, 0
    while i < len(cum_sum) - 1:
        key = unique_symbol[j]
        low = cum_sum[i]
        up = cum_sum[i + 1]
        interval_dict[key] = [low, up]
        i += 1
        j += 1
    return interval_dict

for key, value in prob.items():
    prob_ls.append(value)
    unique_symbol.append(key)

cum_sum = get_cum_sum(0.0, 1.0, prob_ls)
interval_dict = sym_new_interval(cum_sum, unique_symbol)

i, data_char_ls, c_low, c_up = 0, [], 0.0, 1.0
while i < data_len:
    for key, value in interval_dict.items():
        low, up = value[0], value[1]
        if (tag > low) and (tag < up):
            c_low = low
            c_up = up
            data_char_ls.append(key)
            break
    cum_sum = get_cum_sum(c_low, c_up, prob_ls)
    interval_dict = sym_new_interval(cum_sum, unique_symbol)
    i += 1

decode = ''
for e in data_char_ls:
    decode += e
print('Decoded word: ', decode)
```

图 9.29 算术解码器的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_632_0.png)

图 9.30 仿真结果

##### 9.7.5 LZW 编码

LZW 编码是一种无损数据压缩方案，由 Abraham Lempel、Jakob Ziv 和 Terry Welch 开发。因此，它被命名为 LZW。它是一种基于字典的无损压缩算法，会扫描输入模式中重复出现的部分。重复的模式随后被保存在字典中，并在压缩文件中出现重复输入的位置放置引用。LZW 算法用于 GIF 图像格式，也是广泛使用的 Unix 文件压缩工具 `compress` 的一部分。

LZW 算法包括编码和解码过程。在编码过程中，输入数据字符串被转换为整数代码；而解码过程则从编码的整数代码中恢复输入数据字符串。编码和解码算法都有一个默认表，作为初始字典。在执行算法时，这个初始字典会随着新的整数及其对应的字符串模式而更新。

###### 实验 9.17：使用 LZW 算法对单词 “AMMAAPPA” 进行编码

本实验解释了使用 LZW 算法对单词 “AMMAAPPA” 进行编码和解码的过程。给定单词中的唯一字符是 {“A”, “M”, “P”}。默认的初始字典为 {A—0, M—1, P—2}。

| 字符串 | 整数代码 |
|---|---|
| A | 0 |
| M | 1 |
| P | 2 |

### 编码过程

第一个要编码的字符是 “A”，其对应的整数代码是 “0”。因此，编码器输出为 “0”。

| 编码输入 | A | 编码器输出 | 0 |
|---|---|---|---|

给定单词中的下一个字符是 “M”，它在字典中可用，其对应的整数代码是 “1”。因此，该字符的编码器输出为 “1”。

| 编码输入 | AM | 编码器输出 | 0,1 |
|---|---|---|---|

现在，将字符 “A” 和 “M” 组合，得到 “AM”，它不在字典中；因此，“AM” 是字典的新条目，其对应的整数代码被分配为 “3”。

| 字符串 | 整数代码 |
|---|---|
| A | 0 |
| M | 1 |
| P | 2 |
| AM | 3 |

下一个要编码的字符是 “M”，它在字典中可用。因此，将给定单词中的下一个字符（M）包含进来。现在，让我们检查 “MM” 是否存在于字典中。“MM” 不在字典中，因此字符 “M” 的输出整数代码是 “1”。更新后的编码器输出如下

| 编码输入 | AMM | 编码器输出 | 0,1,1 |
|---|---|---|---|

从上面的整数代码可以看出，只编码了 “M”，而不是 “MM”。
现在用新条目 “MM” 更新字典，并将整数代码分配为 “4”。

| 字符串 | 整数代码 |
|---|---|
| A | 0 |
| M | 1 |
| P | 2 |
| AM | 3 |
| MM | 4 |

到目前为止，AMM 已被编码，下一个要编码的字符是 “A”，它在字典中可用，其对应的整数代码是 “0”。现在，将当前字符与先前编码的字符 “M” 组合，得到 “MA”，这是字典的新条目。分配给 “MA” 的整数代码是 5。现在考虑下一个字符并组合；我们得到 “AA”，它在现有字典中不可用。因此，只需编码字符 “A”，其对应的整数代码是 “0”。更新后的编码器输出如下

| 编码输入 | AMMA | 编码器输出 | 0,1,1,0 |
|---|---|---|---|

现在用新条目 “AA” 更新字典，并将整数代码分配为 “6”。

| 字符串 | 整数代码 |
|---|---|
| A | 0 |
| M | 1 |
| P | 2 |
| AM | 3 |
| MM | 4 |
| MA | 5 |
| AA | 6 |

从上面的字典表可以看出，字典中存在两个新条目。

给定单词中已编码的字符是 “AMMA”。下一个要编码的字符是 “A”，它在字典中。现在考虑给定单词中的下一个字符 “P” 并将其与 “A” 组合；我们得到 “AP”，它不在字典中。因此，只需编码 “A”，输出整数代码是 “0”。将 “AP” 包含在字典列表中，并将整数代码分配为 “7”。

| 字符串 | 整数代码 |
|---|---|
| A | 0 |
| M | 1 |
| P | 2 |
| AM | 3 |
| MM | 4 |
| MA | 5 |
| AA | 6 |
| AP | 7 |

更新后的编码器输出是

| 编码输入 | AMMAA | 编码器输出 | 0,1,1,0,0 |
|---|---|---|---|

重复此过程，直到给定单词中的字符结束。最终的字典和编码器输出如下：

| 字符串 | 整数代码 |
|---|---|
| A | 0 |
| M | 1 |
| P | 2 |
| AM | 3 |
| MM | 4 |
| MA | 5 |
| AA | 6 |
| AP | 7 |
| PP | 8 |
| PA | 9 |

| 编码输入 | AMMAAPPA | 编码器输出 | 0,1,1,0,0,2,2,0 |
|---|---|---|---|

单词 “AMMAAPPA” 的 LZW 编码过程的 Python 代码如图 9.31 所示，其仿真结果如图 9.32 所示。

### 推论

从本实验可以得出以下推论：

- 从图 9.31 可以看出，使用了来自 numpy 库的 “np.fromiter” 命令。它用于从可迭代对象创建一个新的 1D 数组。
- 同样，可以看到使用了 “tuple” 在单个变量中存储多个项目。
- 从图 9.32 可以明显看出，LZW 的输入是一个字符串，而 LZW 的输出是一个整数代码。

任务：修改图 9.31 中 Python 代码中的 Unique_symbols，并将输入视为 “catcatcatcatcatcatcat”。评论观察到的结果。

```python
# LZW Encoding
import numpy as np
Unique_symbols = ['A', 'M', 'P']
txt = 'AMMAAPPA'
input_txt = np.fromiter(txt, (np.str_, 1))
dict = {tuple([value]): idx for idx, value in enumerate(Unique_symbols)}
En_out = []
entry = tuple([input_txt[0]])
l = 1
while l < len(input_txt):
    entry_dict = entry + tuple([input_txt[l]])
    if entry_dict in dict:
        entry = entry_dict
    else:
        # add new entry to dictionary
        En_out.append(dict[entry])
        dict[entry_dict] = max(dict.values()) + 1
        entry = tuple([input_txt[l]])
    l = l + 1
En_out.append(dict[entry])
print('Text to be Encoded: ', txt)
print('--- Dictionary----')
print(' String   | Integer code ')
print('-------------------------')
for key, value in dict.items():
    print(' %-10r | %-5r' % (key, value))
print('Encoder Output: ', np.array(En_out))
```

图 9.31 LZW 编码器的 Python 代码

图 9.32 仿真结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_636_0.png)

###### 实验 9.18：使用初始字典 {a→0, m→1, p→2} 解码 LZW 编码输出 [0, 1, 1, 0, 0, 2, 2, 0]

本实验涉及使用 Python 对 LZW 编码输出整数 [0, 1, 1, 0, 0, 2, 2, 0] 和初始字典 {a→0, m→1, p→2} 进行解码的过程。

### LZW 解码过程

解码过程从可逆形式的初始字典开始，如下所示

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |

从编码器整数代码中，第一个代码是 “0”，其在字典中对应的字符串是 “A”。因此，第一个整数代码的解码输出是 “A”。

| 整数代码 | 0 | 解码器输出 | A |
|---|---|---|---|

给定编码器输出中的下一个整数代码是 “1”，它在字典中可用，其对应的字符串是 “M”。因此，该整数代码的解码器输出是 “M”。

| 整数代码 | 0,1 | 解码器输出 | AM |
|---|---|---|---|

字典列表必须根据解码器输出字符串进行更新。因此，将字符串 “A” 和 “M” 组合，得到 “AM”，它应被包含在字典中，对应的整数代码被分配为 “3”，如下所示

#### 9.7 无损压缩方案

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |

给定编码器输出中的下一个整数代码是“1”，它在字典中可用，其对应的字符串是“M”。因此，该整数代码的解码器输出是“M”。

| 整数代码 | 0,1,1 | 解码器输出 | AMM |

必须根据解码器输出字符串更新字典列表。因此，将先前解码的字符串与当前解码的字符串输出（分别为“M”和“M”）组合，我们得到“MM”，它将被包含在字典中，其对应的整数代码被分配为“4”，如下所示

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |
| 4 | MM |

给定编码器输出中的下一个整数代码是“0”，它在字典中可用，其对应的字符串是“A”。因此，该整数代码的解码器输出是“A”。

| 整数代码 | 0,1,1,0 | 解码器输出 | AMMA |

根据解码器输出字符串，必须更新字典列表。因此，将先前解码的字符串与当前解码的字符串输出（分别为“M”和“A”）组合，我们得到“MA”，它将被包含在字典中，其对应的整数代码被分配为“5”，如下所示。

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |
| 4 | MM |
| 5 | MA |

给定编码器输出中的下一个整数代码是“0”，它在字典中可用，其对应的字符串是“A”。因此，该整数代码的解码器输出是“A”。

| 整数代码 | 0,1,1,0,0 | 解码器输出 | AMMAA |

必须根据解码器输出字符串更新字典列表。因此，将先前解码的字符串与当前解码的字符串输出（分别为“A”和“A”）组合，我们得到“AA”，它将被包含在字典中，其对应的整数代码被分配为“6”，如下所示。

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |
| 4 | MM |
| 5 | MA |
| 6 | AA |

给定编码器输出中的下一个整数代码是“2”，它在字典中可用，其对应的字符串是“P”。因此，该整数代码的解码器输出是“P”。

| 整数代码 | 0,1,1,0,0,2 | 解码器输出 | AMMAAP |

根据解码器输出字符串，必须更新字典列表。因此，将先前解码的字符串与当前解码的字符串输出（分别为“A”和“P”）组合，我们得到“AP”，它将被包含在字典中，其对应的整数代码被分配为“7”，如下所示。

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |
| 4 | MM |
| 5 | MA |
| 6 | AA |
| 7 | AP |

给定编码器输出中的下一个整数代码是“2”，它在字典中可用，其对应的字符串是“P”。因此，该整数代码的解码器输出是“P”。

| 整数代码 | 0,1,1,0,0,2,2 | 解码器输出 | AMMAAPP |

根据解码器输出字符串，必须更新字典列表。因此，将先前解码的字符串与当前解码的字符串输出（分别为“P”和“P”）组合，我们得到“PP”，它将被包含在字典中，其对应的整数代码被分配为“8”，如下所示

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |
| 4 | MM |
| 5 | MA |
| 6 | AA |
| 7 | AP |
| 8 | PP |

给定编码器输出中的下一个整数代码是“0”，它在字典中可用，其对应的字符串是“P”。因此，该整数代码的解码器输出是“P”。

| 整数代码 | 0,1,1,0,0,2,2,0 | 解码器输出 | AMMAAPPA |

根据解码器输出字符串，必须更新字典列表。因此，将先前解码的字符串与当前解码的字符串输出（分别为“P”和“A”）组合，我们得到“PA”，它将被包含在字典中，其对应的整数代码被分配为“9”，如下所示

| 整数代码 | 字符串 |
|---|---|
| 0 | A |
| 1 | M |
| 2 | P |
| 3 | AM |
| 4 | MM |
| 5 | MA |
| 6 | AA |
| 7 | AP |
| 8 | PP |
| 9 | PA |

编码器输出中没有更多的整数代码。因此，停止解码过程，解码器的最终结果是“AMMAAPPA”，这与输入完全相同。因此，LZW编码是一种无损编码方案。

从LZW的编码和解码过程来看，必须更新字典以避免将字典传输给接收方。只需将整数代码连同初始字典一起发送给接收方。编码器输出，即整数代码，是输入数据的压缩文件。因此，压缩比计算如下

$$\text{压缩比(CR)} = \frac{\text{未压缩的原始数据}}{\text{压缩文件}}$$

执行LZW解码过程的Python代码如图9.33所示，其对应的输出显示在图9.34中。

## 推论

从本实验可以得出以下推论：

- 解码器的输入是整数代码（即代码被分配给字典中的字符串）。

```python
#LZW Decoding
import numpy as np
Unique_symbols= ['A','M','P']
y=np.array([0, 1, 1, 0, 0, 2, 2, 0]);
dict = {idx: [ value ] for idx,value in enumerate(Unique_symbols)}
Dec_out = dict[ y[0] ].copy()#First symbol
entry = dict[ y[0] ].copy()
l = 1
while l < len(y):
    if y[l] in dict:
        # append first character of output and add to dictionary
        entry.append( dict[ y[l] ][0] )
    else:
        entry.append( entry[0] )
    dict[max(dict.keys())+1] = entry.copy()
    Dec_out += dict[ y[l] ].copy()
    entry = dict[ y[l] ].copy()
    l += 1
print('Input to Decoder: ', y)
print('--- Dictionary----')
print(' Integer code | String ')
print('-----------------------')
for key, value in dict.items():
    print(' %-12s | %-10r' % (key, value))
print('Decoder Output: ',np.array(Dec_out))
```

图9.33 LZW解码器的Python代码

图9.34 仿真结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_641_0.png)

- 解码器输出是字符串，并且解码器过程也会更新字典。
- 由此可知，字典必须在编码器和解码器过程中都进行更新。

##### 9.7.6 基于DPCM的压缩

差分脉冲编码调制（DPCM）是一种预测技术，它消除给定输入的像素间冗余。它根据先前相邻输入数据元素的值预测下一个值。它计算实际值与预测值之间的残差值，由下式给出

残差 = 实际值 – 预测值 (9.18)

残差数据使用RLE、霍夫曼编码等进行无损压缩。这种DPCM对数据进行去相关，导致残差具有较低的熵，从而使用最少的比特数来传输或存储压缩文件。这种DPCM技术用于JPEG无损压缩标准。

## 预测方法

让我们考虑一个一维信号，由 $X = \{x_1, x_2, x_3, \dots, x_N\}$ 给出。$x_k$ 的预测值通过下式获得

$p_k = \alpha x_{k-1}$ (9.19)

其中 $\alpha$ 是预测参数，它根据输入的先前值决定对输入当前值的预测。通常，预测参数 $\alpha$ 可以选择为1.0或0.99。$p_k$ 表示预测值。

残差值（$e_k$）通过下式计算

$$e_k = x_k - p_k \quad (9.20)$$

其中 $y_k$ 由公式 (9.19) 获得，初始 $x_0$ 假设为0。残差通过熵编码器。对于解码，使用熵解码器从编码器输出获得原始输入，解码后的残差与预测值相加，由下式给出

$$z_k = e_k + p_k \quad (9.21)$$

解码器DPCM的预测值计算如下

$$p_k = \alpha z_{k-1} \quad (9.22)$$

DPCM的框图如图9.35所示。

###### 实验9.19：一维数据的DPCM实现

本实验讨论了使用Python实现一维数据的DPCM。本实验的Python代码如图9.36a所示，其仿真结果如图9.36b所示。这里，游程编码用于熵编码器和熵解码器。

## 推论

- 从图9.36b可以看出，输入数据和重构数据是相同的，这表明DPCM是一种无损压缩算法。

**任务：** 更改图9.36a中Python代码的“alpha”值。观察压缩数据的变化并对其进行评论。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_642_0.png)

## DPCM 一维数组

```python
import numpy as np
x=np.array([100,100,100,100,101,101,101,101,101,101])
alpha=1# it may be 0.99, 0.98 or 1
pe=np.zeros(len(x))
e=np.zeros(len(x))
pe[0]=0
e[0]=x[0]-pe[0];
for i in range(1,len(x)):
    pe[i]=alpha*x[i-1]
    e[i]=x[i]-pe[i]
fl1 = e# RLE Encoding
enc_out,count,prev, bits = [], 0, None, 16;
for c in fl1:
    if prev==None:
        prev = c
        count+=1
    else:
        if prev!=c:
            enc_out.append((count, prev))
            prev=c
            count=1
        else:
            if count<(2**bits)-1:
                count+=1
            else:
                enc_out.append((count, prev))
                prev=c
                count=1
enc_out.append((count, prev))
# RLE decoding
De_out=[]
for rl in enc_out:
    r,p = rl[0], rl[1]
    De_out.extend([p]*r)
z=np.zeros(len(x))
pd=np.zeros(len(x))
z[0]=e[0]+0
for j in range(1,len(De_out)):
    pd[j]=alpha*z[j-1]
    z[j]=e[j]+pd[j]
print('Input Data :',x)
print('Compressed Data',enc_out)
print('Reconstructed Data:',z)
```

```
Input Data : [100 100 100 100 101 101 101 101 101 101]
Compressed Data [(1, 100.0), (3, 0.0), (1, 1.0), (5, 0.0)]
Reconstructed Data: [100. 100. 100. 100. 101. 101. 101. 101. 101. 101.]
```

(a) Python 代码

(b) 结果

图 9.36 带有 RLE 的 DPCM。(a) Python 代码。(b) 结果

###### 实验 9.20：二维数据 DPCM 的实现

本实验涉及使用 Python 实现二维 DPCM。让我们考虑输入是二维数据 (X)，预测值 (P) 计算如下

$P(i,j) = aX(i,j-1) + bX(i-1,j-1) + cX(i-1,j)$

其中 $a, b, c$ 是预测常数或参数。为了获得更好的性能，$(a, b, c)$ 的值可以选择为 $(1, 0, 0), (0, 0, 1), (0.5, 0, 0.5), (1, -1, 1)$ 和 $(0.75, -0.5, 0.75)$。

## 推论

从本实验中，可以得出以下推论：

- 从图 9.37 可以观察到输入数据是二维格式的。预测常数或参数选择为 $a = 1, b = 0$ 和 $c = 0$。
- 图 9.38 显示输入和重构输出是相同的，这表明 DPCM 可用于无损压缩。

**任务：** 改变预测参数值，并对观察到的重构输出和压缩文件输出进行评论。

###### 实验 9.21：灰度图像的 DPCM

本实验讨论灰度图像的 DPCM 无损压缩。DPCM 的输入被视为一个“时钟”灰度图像。DPCM 的预测参数选择为“$a = 0.75, b = -0.5$ 和 $c = 0.75$”。此任务的 Python 代码在图 9.39 中给出，其相应的仿真结果如图 9.40 所示。

## 推论

- 从图 9.40 可以确认输入和重构图像是相同的，这表明 DPCM 可用作无损压缩方案。

##### 9.7.7 位平面编码

具有两个以上强度级别的图像可以使用位平面编码进行编码。具有 $N$ 位强度值的图像包含 $N$ 个二值图像。因此，使用灰度值到二进制转换器将灰度强度值转换为其等效的二进制“$N$”位。每个二值图像称为一个位平面。现在，展平每个二值图像，并使用游程编码或任何无损压缩方案对其进行压缩。位平面编码的流程图如图 9.41 所示。

#### 9.7 无损压缩方案

627

图 9.37 二维数据的 DPCM

```python
# 2D DPCM
import numpy as np
import matplotlib.pyplot as plt
I1=np.zeros([8,8],'uint8');#input patch
I1[2:6,2:6]=255;
I1[(1,6),1:7]=128;
print('Input data:', I1)
I2=np.pad(I1,[1,1],mode='constant')
(m,n)=I2.shape
Pe=np.zeros([m,n]);
e=np.zeros([m,n]);
a,b,c=0.75,-0.5,0.75
for i in range(0,m):
    for j in range(0,n):
        Pe[i,j]=a*I2[i,j-1]+b*I2[i-1,j-1]+c*I2[i-1,j];
        e[i,j]=I2[i,j]-Pe[i,j];
fl1 = e.flatten()# RLE Encoding
enc_out,count,prev, bits = [], 0, None, 16;
for ch in fl1:
    if prev==None:
        prev = ch
        count+=1
    else:
        if prev!=ch:
            enc_out.append((count, prev))
            prev=ch
            count=1
        else:
            if count<(2**bits)-1:
                count+=1
            else:
                enc_out.append((count, prev))
                prev=ch
                count=1
enc_out.append((count, prev))
print('Compressed file:',enc_out)
# RLE decoding
De_out=[]
for rl in enc_out:
    r,p = rl[0], rl[1]
    De_out.extend([p]*r)
dimg = np.array(De_out).reshape(m,n)
Z1=np.zeros([m,n],'uint8');
Pd=np.zeros([m,n]);
for i in range(0,m):
    for j in range(0,n):
        Pd[i,j]=a*Z1[i,j-1] + b*Z1[i-1,j-1] + c*Z1[i-1,j];
        Z1[i,j]=dimg[i,j]+Pd[i,j];
Recons=Z1[1:m-1,1:n-1]
print('Reconstructed output:',Recons)
```

图 9.38 仿真结果

###### 实验 9.22：使用位平面编码压缩灰度图像

本实验讨论使用位平面编码压缩灰度图像。执行此任务的 Python 代码在图 9.42 中给出，其仿真结果如图 9.43 所示。

## 推论

从图 9.42 可以得出以下推论：

- 游程编码器 (RLE) 和游程解码器 (RLD) 以函数形式定义。
- 提取给定灰度图像的八个位平面，并将提取的位平面作为输入馈送到 RLE。这里，“游程”使用的最大位数固定为 (bits = 16)。这决定了游程的最大值将在 2^16 以内。
- 游程编码器输出是游程解码器 (RLD) 的输入，此外还有输入图像的大小 (m, n)。
- RLD 从 RLE 输出的游程和符号解码原始位平面。
- 最后，将所有位平面相加以获得最终的重构图像。

#### 9.7 无损压缩方案

```python
# 2D DPCM
import numpy as np
import cv2
import matplotlib.pyplot as plt
l1=cv2.imread('Clock.tiff',0);
l2=np.pad(l1,(1,1),mode='constant')
(m,n)=l2.shape
Pe=np.zeros([m,n]);
e=np.zeros([m,n]);
a,b,c=0.75,-0.5,0.75
for i in range(0,m):
    for j in range(0,n):
        Pe[i,j]=a*l2[i,j-1]+b*l2[i-1,j-1]+c*l2[i-1,j];
        e[i,j]=l2[i,j]-Pe[i,j];
fl1 = e.flatten()# RLE Encoding
enc_out,count,prev, bits = [], 0, None, 16;
for ch in fl1:
    if prev==None:
        prev = ch
        count+=1
    else:
        if prev!=ch:
            enc_out.append((count, prev))
            prev=ch
            count=1
        else:
            if count<(2**bits)-1:
                count+=1
            else:
                enc_out.append((count, prev))
                prev=ch
                count=1
enc_out.append((count, prev))
#print('Compressed file:',enc_out)
# RLE decoding
De_out=[]
for rl in enc_out:
    r,p = rl[0], rl[1]
    De_out.extend([p]*r)
dimg = np.array(De_out).reshape(m,n)
Z1=np.zeros([m,n],'uint8');
Pd=np.zeros([m,n]);
for i in range(0,m):
    for j in range(0,n):
        Pd[i,j]=a*Z1[i,j-1] + b*Z1[i-1,j-1] + c*Z1[i-1,j];
        Z1[i,j]=dimg[i,j]+Pd[i,j];
Recons=Z1[1:m-1,1:n-1]
plt.subplot(1,2,1),plt.imshow(l1,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(Recons,cmap='gray'),plt.title('Reconstructed image'),plt.axis('off')
```

图 9.39 灰度图像的 DPCM

图 9.40 仿真结果

图 9.41 位平面编码流程图

此外，该图像的压缩比计算为“4.3477”。为了计算压缩比，测量了所有位平面的 RLE 输出大小，并且表示“游程”所需的最大位数为 16，位平面符号为 0 或 1。因此，压缩位数计算为 {length(RLE output)*(16 + 1)}。

从图 9.43 可以观察到输入和重构图像之间没有差异。

无损压缩方案的用途如表 9.2 所示。

```python
# Bitplane coding compression scheme
import cv2
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Reading the input image
img=cv2.imread('Clock.tiff',0)
m,n=img.shape
out, compress, decompress = [],[],[]
Res=np.zeros([m,n],'uint8')
def RLE(x,bits):  # Run length Encoding
    fl1 = x.flatten()# RLE Encoding
    enc_out,count,prev = [], 0, None;
    for ch in fl1:
        if prev==None:
            prev = ch
            count+=1
        else:
            if prev!=ch:
                enc_out.append((count, prev))
                prev=ch
                count=1
            else:
                if count<(2**bits)-1:
                    count+=1
                else:
                    enc_out.append((count, prev))
                    prev=ch
                    count=1
    enc_out.append((count, prev))
    return enc_out
def RLD(enc_out,m,n): # Run length decoding
    De_out=[]
    for rl in enc_out:
        r,p = rl[0], rl[1]
        De_out.extend([p]*r)
    dimg = np.array(De_out).reshape(m,n)
    return dimg
```

图 9.42 位平面编码 Python 程序

#### 9.8 有损压缩方案

在有损压缩方案中，无法从压缩文件或数据中恢复输入数据的精确信息。输入数据中存在一些不重要的细节，压缩算法会将其移除以实现高压缩比。在有损压缩中，重建的图像会有一定的损失，但这种损失对于人类观察者来说是完全无法察觉的。因此，图像的有损压缩算法通常能比无损压缩方案获得高出2倍的压缩比，而质量损失却难以察觉。

#### 9.9 变换编码

变换编码是一种有损压缩技术；它使用变换技术将空间域图像转换为频域。可以选择合适的图像变换来去除图像内像素间的冗余。对变换后的系数进行编码以实现高压缩。为了对图像进行去相关，优选正交变换，以便能够从压缩文件重建原始图像。此外，正交变换在从空间域转换到频域时具有能量保持的特性。变换操作本身并不提供任何压缩；它会对原始数据进行去相关，并将大部分信号能量集中到相对较小的一组变换系数中。由于变换系数的能量集中特性，许多系数包含的信息较少，这些信息需要通过量化过程去除。然后，可以使用霍夫曼编码、游程编码和算术编码等无损编码技术作为熵编码器来获得压缩文件。变换编码编码器的框图如图9.44所示。从该图可以看出，变换编码方案在编码器中包含三个主要模块：（1）正向变换，（2）量化，和（3）熵编码。从压缩文件重建图像所遵循的逆过程如图9.45所示。解码器中的主要模块是（1）熵解码，（2）反量化，和（3）逆变换。

##### 实验9.23：使用傅里叶变换压缩图像

本实验讨论使用傅里叶变换进行变换编码。输入图像使用二维傅里叶变换进行去相关，为了实现压缩，将部分傅里叶系数置零，而不是进行量化。非零系数通过熵编码器以获得压缩文件。上述任务的框图如图9.46所示。执行此任务的Python代码如图9.47所示，其仿真结果如图9.48所示。熵编码器是一种无损方案。因此，它未包含在Python代码中，仅将部分傅里叶系数置零。

### 推论

从本实验可以得出以下推论：

- 从图9.47可以看出，输入图像通过FFT以获得其频谱。部分系数被置零，使用不同的半径。
- 图9.48显示，非零傅里叶系数的半径决定了重建图像的视觉质量。

##### 实验9.24：基于离散余弦变换（DCT）的变换编码

本实验讨论使用DCT进行变换编码。输入图像使用二维DCT进行去相关，为了实现压缩，通过阈值技术保留少量重要的非零系数。在解码过程中，仅使用非零系数来重建原始图像。上述任务的框图如图9.49所示。执行此任务的Python代码如图9.50所示，其仿真结果如图9.51所示。

### 推论

从本实验可以得出以下推论：

- 从图9.50可以看出，输入图像被分割成8×8的子块，每个子块通过DCT以获得其系数。通过使用阈值方法，选择非零系数用于逆DCT计算。
- 保留的系数百分比及其对应的重建图像如图9.51所示。从该图可以看出，保留的系数数量越多，视觉质量越好，但其压缩比越低。

表9.2 无损压缩方案的使用

| 标准和图像文件格式 | 压缩算法 |
| :--- | :--- |
| 联合二值图像专家组（JBIG）和JBIG2 | 算术编码 |
| 灰度和彩色JBIG | 位平面 + 算术编码 |
| 无损（JPEG）联合照片专家组 | DPCM |
| 传真：– 第3组 – 扩展二维第3组 – 第4组 | RLE和霍夫曼编码 |
| BMP（微软） | RLE |
| GIF（CompuServe） | LZW |
| TIFF | 第3组、第4组、LZW或RLE可选 |
| PNG | LZ77的变体 |
| MIFF（X Window） | RLE或DPCM |
| PIX（SGI IRIS） | RLE |
| BW（SGI IRIS） | RLE |
| Compress（Unix） | LZW |
| gzip（Unix） | LZ77的变体 |

```python
Compressed_bits=0;
bits=16;# maximum run length size
for k in range(8):
    # create an image for each k bit plane
    plane = np.full((img.shape[0], img.shape[1]), 2 ** k, np.uint8)
    res1 = cv2.bitwise_and(plane, img);# bitwise and operation
    x = res1/(2**k);# make only 0s and 1s
    out.append(x)
    y=RLE(out[k],bits);
    Compressed_bits=Compressed_bits+(len(y)*(bits+1))
    compress.append(y)
    z=RLD(compress[k],m,n)
    decompress.append(z)
for t in range(8):
    Res=Res+decompress[t]*(2**t)
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(Res,cmap='gray'),plt.title('Reconstructed'),plt.axis('off')
print('Compression Ratio CR: ', Compressed_bits/(m*n*8))
```

图9.42（续）

图9.43 仿真结果

```python
# Fourier transform based Transform Coding
import cv2
import numpy as np
from matplotlib import pyplot as plt
#Read in the image
I1 = cv2.imread('cameraman.tif', 0)
#Apply the fourier transform
FFT_I1 = np.fft.fft2(I1)# 2d DFT
FFT_I1_shifted = np.fft.fftshift(FFT_I1)
FFT_I1_shifted1=FFT_I1_shifted
Mag_F = np.log(np.abs(FFT_I1_shifted) + 1)
out, compress, decompress = [],[],[]
#Plot the images for comparison
plt.figure(figsize=(12,6))
plt.subplot(2,4,1), plt.imshow(I1, cmap='gray'),plt.title('Original Image'), plt.xticks([]), plt.yticks([])
plt.subplot(2,4,5), plt.imshow(Mag_F, cmap='gray'),plt.title('Magnitude Spectrum'), plt.xticks([]),
plt.yticks([])
r,c = I1.shape
radius=[50,25,5] #Radius of the circle
for k in range(len(radius)):
    for i in range(0,r):
        for j in range(0,c):
            if (i-128)**2 + (j-128)**2 > radius[k]**2:
                FFT_I1_shifted[i,j]=0
    Mag_F1 = np.log(np.abs(FFT_I1_shifted) + 1)
    plt.subplot(2,4,k+2), plt.imshow(Mag_F1, cmap='gray'),
    plt.title(r'Spectrum truncated = {}'.format(radius[k])), plt.xticks([]), plt.yticks([])
    IFFT_I1 = np.fft.ifftshift(FFT_I1_shifted)
    Rec_I1 = np.fft.ifft2(IFFT_I1)
    Rec_I1 = np.abs(Rec_I1)
    plt.subplot(2,4,k+6),plt.imshow(Rec_I1 , cmap='gray'),
    plt.title(r'Reconstructed Image = {}'.format(radius[k])), plt.xticks([]), plt.yticks([])
```

图9.47 基于傅里叶的变换编码

图9.44 变换编码编码器

图9.45 变换编码解码器

图9.46 基于傅里叶变换的变换编码框图

图9.48 仿真结果

图9.49 基于DCT的变换编码框图

## 基于DCT的变换编码

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.fftpack import dct, idct
from numpy import r_
import cv2

img = cv2.imread('Clock.tiff', 0)  # 步骤1：读取图像
imsize = img.shape
IM = np.zeros(imsize)
block_size = 8

for i in r_[:imsize[0]:block_size]:  # 步骤2：对8x8子块进行DCT
    for j in r_[:imsize[1]:block_size]:
        IM[i:(i+block_size), j:(j+block_size)] = dct(dct(img[i:(i+block_size), j:(j+block_size)].T, norm='ortho').T, norm='ortho')

thresh = [0.001, 0.25, 0.5]  # 步骤3：阈值处理或去除不显著的阈值

plt.figure(figsize=(10, 6))
plt.subplot(2, 4, 1)
plt.imshow(img, cmap='gray')
plt.title('输入图像')
plt.axis('off')

plt.subplot(2, 4, 5)
plt.imshow(IM, cmap='gray', vmin=0, vmax=np.max(IM)*0.01)
plt.title('原始频谱')
plt.xticks([])
plt.yticks([])

for k in range(len(thresh)):
    l_thresh = IM * (np.abs(IM) > thresh[k]*np.max(np.abs(IM)))
    rimg = np.zeros(imsize)
    for i in r_[:imsize[0]:block_size]:  # 步骤4：从子块重建图像
        for j in r_[:imsize[1]:block_size]:
            rimg[i:(i+block_size), j:(j+block_size)] = idct(idct(l_thresh[i:(i+block_size), j:(j+block_size)].T, norm='ortho').T, norm='ortho')
    
    frac_nonzero = np.sum(l_thresh != 0.0) / img.size  # 压缩比
    dct_coeff = round((100*frac_nonzero), 2)  # 保留的非零系数百分比
    MSE = np.sum((img - rimg)**2) / img.size  # 均方误差计算
    PSNR = 10*np.log10(np.max(img)**2 / MSE)  # 计算峰值信噪比
    
    # 步骤4：显示结果
    plt.subplot(2, 4, k+2)
    plt.imshow(l_thresh, cmap='gray', vmin=0, vmax=np.max(IM)*0.01)
    plt.title(r'保留 {} % 的DCT系数'.format(round((100*frac_nonzero), 2)))
    plt.axis('off')
    
    plt.subplot(2, 4, k+6)
    plt.imshow(rimg, cmap='gray')
    plt.title('PSNR={}dB; CR={}'.format(round(PSNR, 2), round((1/frac_nonzero), 2)))
    plt.axis('off')

plt.tight_layout()
```

图 9.50 基于DCT的变换编码

- 因此，从这个实验可以得出结论，用于重建的系数数量在质量和压缩比方面都起着主要作用。如果保留的系数百分比减少，压缩比会增加，而PSNR会降低。

**任务：** 在图9.50所示的Python代码中，改变阈值并将块大小设为16。对观察到的结果进行评论。

图 9.51 仿真结果

#### 9.10 有损DPCM

通常，图像是一个由像素组成的二维矩阵，相邻像素可能高度相关。高相关性意味着一个像素可以根据其邻域像素进行预测。因此，可以传输或存储像素差值而不是实际像素。这个差值比实际像素值小。因此，它有助于实现压缩。编码器只传输差值而不是实际像素值，因此分配更少的比特用于传输或存储。这个概念称为预测编码。有损预测编码的框图如图9.52所示。

从图9.52可知，输入信号是 $x[n]$，$\hat{x}[n]$ 是预测值，差值称为误差信号，计算如下：

$$e[n] = x[n] - \hat{x}[n] \quad (9.24)$$

误差信号 $e[n]$ 通过量化器，量化后的误差信号是编码器输出，通过信道发送到解码器部分。

$x[n]$ 的预测或估计值计算如下：

$$\hat{x}[n] = f\{x[n-1], x[n-2], \dots, x[n-N]\} \quad (9.25)$$

**图 9.52** 有损DPCM框图

其中 $f[.]$ 表示预测函数，$N$ 表示预测函数的阶数或用于预测值计算的前 $N$ 个输入值。

重建值由预测值和量化误差值计算得出，可以表示为：

$$\tilde{x}[n] = \hat{x}[n] + \hat{e}[n] \quad (9.26)$$

因此，当前 $x[n]$ 的估计或预测值也可以从重建信号计算得出，写作：

$$\hat{x}[n] = f\{\tilde{x}[n-1], \tilde{x}[n-2], \cdots, \tilde{x}[n-N]\} \quad (9.27)$$

类似地，在解码器部分，重建信号获得如下：

$$\tilde{x}[n] = \hat{x}[n] + \hat{e}[n] \quad (9.28)$$

##### 实验 9.25：有损DPCM编码

本实验讨论使用二维有损DPCM方法压缩灰度图像。这里，预测值由三个过去输入像素的函数计算得出，并使用均匀量化来量化有损DPCM编码器的误差值。执行此任务的Python代码如图9.53所示，其相应的仿真结果如图9.54所示。

## 推论

从本实验可以得出以下推论：

- 从图9.53可以观察到，当前像素的预测值由前三个像素和常数（$a = 1, b = -1, c = 1$）计算得出。均匀量化的比特数在[1, 2, 4, 6, 8]之间变化。

```python
# 二维有损DPCM
import numpy as np
import cv2
import matplotlib.pyplot as plt

l1 = cv2.imread('Clock.tiff', 0)
l2 = np.pad(l1, [1, 1], mode='constant')

plt.figure(figsize=(10, 6))
plt.subplot(2, 3, 1)
plt.imshow(l1, cmap='gray')
plt.title('输入图像')
plt.axis('off')

(m, n) = l2.shape
bits = [1, 2, 4, 6, 8]

for k in range(len(bits)):
    Pe = np.zeros([m, n])
    e = np.zeros([m, n])
    qe = np.zeros([m, n])
    Re = np.zeros([m, n], 'uint8')
    a, b, c = 1, -1, 1
    q = 255 / (2**bits[k])
    
    for i in range(0, m):
        for j in range(0, n):
            Pe[i, j] = a*Re[i, j-1] + b*Re[i-1, j-1] + c*Re[i-1, j]
            e[i, j] = l2[i, j] - Pe[i, j]
            qe[i, j] = np.round((np.floor(e[i, j] / q) * q + (q / 2)), 0)
            Re[i, j] = Pe[i, j] + qe[i, j]

Z1 = np.zeros([m, n], 'uint8')
Pd = np.zeros([m, n])

for i in range(0, m):
    for j in range(0, n):
        Pd[i, j] = a*Z1[i, j-1] + b*Z1[i-1, j-1] + c*Z1[i-1, j]
        Z1[i, j] = qe[i, j] + Pd[i, j]

Recons = Z1[1:m-1, 1:n-1]
MSE = np.sum((l1 - Recons)**2) / l2.size  # 均方误差计算
PSNR = 10*np.log10(np.max(l1)**2 / (MSE))  # 计算峰值信噪比

plt.subplot(2, 3, k+2)
plt.imshow(Recons, cmap='gray')
plt.title(f'重建图像: B = {bits[k]}, PSNR = {round(PSNR, 2)} dB')
plt.axis('off')

plt.tight_layout()
```

图 9.53 基于有损DPCM的图像压缩

- 从图9.54可以明显看出，当均匀量化中的比特数增加时，重建图像的质量得到改善。当每像素比特数为8时，PSNR值为无穷大，这证实了输入图像和重建图像完全相同。
- 观察比特数为6的重建图像，它与输入图像相似。因此，去除图像中的冗余信息不会影响图像的视觉质量。这有助于实现压缩。

图 9.54 有损DPCM的仿真结果

#### 9.11 矢量量化

量化是数据或图像压缩的关键要素，它是一种有损压缩方法。通常，它可以被视为多对一映射。即一组值由有限符号集表示。量化技术有助于最小化图像中的心理视觉冗余。例如，如果数据值在0到0.5之间，可以用符号“0”表示。从这个符号无法重建原始值，结果将是一个近似值。因此，这种方法是一种有损压缩方法。量化可以分为标量量化和矢量量化。在标量量化中，每个输入数据样本单独量化，而在矢量量化中，输入数据样本集被分组形成一个聚类，并用一个唯一的符号编码这个聚类。从这个唯一符号可以解码出数据样本集。

矢量量化是一种基于块的空间域方法，用于图像编码。在矢量量化中，输入图像被分割成L维输入向量。在矢量量化中，码本在压缩中起着主要作用。码本包含码向量。码本中码向量的数量表示码本的大小。编码器的功能是根据某种失真度量搜索与输入向量最匹配的码向量。然后将该码向量的索引传输到

#### 9.12 基于小波的压缩

小波压缩方法通过去除高频分量来压缩图像，并能更好地保留图像质量。小波变换能够对图像进行多分辨率分析。小波族包含丰富的小波滤波器集合，与基于DCT等其他变换的编码相比，能提供更好的图像压缩效果。JPEG标准的缺点是由于DCT的分块处理而产生的块效应。小波变换可以消除块效应；因此，它被用于JPEG2000图像压缩标准。

**实验 9.28：基于小波变换的图像压缩**

本实验讨论基于小波变换的压缩。输入图像使用二维小波变换被分解为小波子带。这些小波子带包含各种系数，如近似系数、垂直细节、水平细节和对角线细节。为了在该算法中实现压缩，使用阈值技术将一些不重要的小波系数置零。重要的系数用于重建原始图像。上述任务的框图如图9.60所示。执行此任务的Python代码如图9.61所示，其仿真结果如图9.62所示。

接收器。接收到的索引用于从码本中查找码向量。识别出的码向量是输入向量的替代。矢量量化编码器和解码器的框图如图9.55所示。码本设计和搜索策略是矢量量化方法的重要过程。常用的码本生成方法是Linde Buzo Gray (LBG)算法，它为给定的训练集和给定的码本大小计算一个具有局部最小平均失真的码本。熵约束矢量量化 (ECVQ) 扩展了LBG算法，用于在熵约束下创建码本。

##### 实验 9.26：使用LBG矢量量化的图像压缩

本实验讨论使用LBG矢量量化的图像压缩。LBG代表Linde-Buzo-Gray算法。LBG算法用于根据码向量的数量和码向量的长度来创建码本。假设输入向量的维度为8，码本的大小为8。执行此任务的Python代码如图9.56所示，其相应输出如图9.57所示。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img = cv2.imread('cameraman.tif',0)
m,n=img.shape
l1=img.flatten()
vec=8
N=len(l1)/vec;
IM=np.zeros([int(N),vec]);
Rec1=np.zeros([int(N),vec]);
for i in range(int(N)): # Input vector formation
    IM[i,:] = l1[i*vec:(i+1)*vec]

epsilon,max_iter = 0.01,100
no_of_clusters = 8
# LBG algorithm
codebook = np.mean(IM, axis=0)[np.newaxis, :] # Step 1: Initialization
while codebook.shape[0] < no_of_clusters:# Step 2: Splitting
    codebook = np.vstack([codebook * (1 + epsilon), codebook * (1 - epsilon)])
    iter_count = 0
    prev_codebook = np.zeros_like(codebook)
    while np.linalg.norm(codebook - prev_codebook) > 1e-6 and iter_count < max_iter:
        iter_count += 1
        # Step 3: Classification
        distances = np.linalg.norm(IM[:, np.newaxis] - codebook, axis=2)
        labels = np.argmin(distances, axis=1)
        # Step 4: Centroid Update
        prev_codebook = np.copy(codebook)
        for i in range(codebook.shape[0]):
            codebook[i] = np.round(np.mean(IM[labels == i], axis=0),0)
# Step 5: Convergence Check is implicitly done at the start of the while loop
#Encoding
indices = np.argmin(np.linalg.norm(IM[:, np.newaxis] - codebook, axis=2), axis=1)
# Decoding
for i in range(len(indices)):
    Rec1[i,:]=codebook[indices[i]]
dimg = Rec1.reshape(m,n)
MSE = np.sum((img-dimg)**2)/img.size;# MSE computation
PSNR = 10*np.log10(np.max(img)**2/MSE);#Compute Peak Signal to Noise Ratio (PSNR)
CR = (img.size * 8) / (len(indices)*np.log2(no_of_clusters) )
fig=plt.figure(figsize=(8,6)),plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.xticks([]), plt.yticks([]),plt.subplot(1,2,2),plt.imshow(dimg,cmap='gray'),
plt.title(r'Recons.image PSNR = {}, CR = {}'.format(np.round(PSNR,2), np.round(CR,2)))
plt.xticks([]), plt.yticks([]),plt.tight_layout()
```

图 9.56 基于矢量量化的图像压缩

图 9.57 仿真结果

### 推论

- 从图9.57可以推断出，PSNR为21.76 dB，压缩比为21.33。
- 高压缩比是由于码本大小有限，在本例中仅为8。然而，重建图像的视觉质量较差。

##### 实验 9.27：改变基于LBG的矢量量化中的码本大小并评论观察到的结果

本实验讨论码本大小对基于矢量量化的图像压缩方法的影响。为此，码本大小分别设置为4、8、16、64、128和256。每个输入向量的大小选择为4。计算视觉质量以及PSNR和CR等定量指标。执行此任务的Python代码如图9.58所示，其仿真结果如图9.59所示。

### 推论

- 从图9.59可以清楚地观察到，随着码本大小的增加，重建图像的质量提高，同时压缩比降低。
- 因此，有损压缩在重建图像质量和压缩比之间提供了权衡，我们必须根据需求选择矢量量化的参数。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
img = cv2.imread('Clock.tiff',0)
m,n=img.shape
l1=img.flatten()
vec=4
N=len(l1)/vec;
IM=np.zeros([int(N),vec]);
Rec1=np.zeros([int(N),vec]);
plt.figure(figsize=(12,6)), plt.subplot(2,4,1),plt.imshow(img,cmap='gray'),plt.title('Input image'),
plt.xticks([]), plt.yticks([])
for i in range(int(N)): # Input vector formation
    IM[i,:] = l1[i*vec:(i+1)*vec]
epsilon,max_iter = 0.01,100
no_of_clusters = [4, 8, 16, 32, 64, 128, 256];
for k in range(len(no_of_clusters )):
    # LBG algorithm
    codebook = np.mean(IM, axis=0)[np.newaxis, :] # Step 1: Initialization
    while codebook.shape[0] < no_of_clusters[k]:# Step 2: Splitting
        codebook = np.vstack([codebook * (1 + epsilon), codebook * (1 - epsilon)])
        iter_count = 0
        prev_codebook = np.zeros_like(codebook)
        while np.linalg.norm(codebook - prev_codebook) > 1e-6 and iter_count < max_iter:
            iter_count += 1
            # Step 3: Classification
            distances = np.linalg.norm(IM[:, np.newaxis] - codebook, axis=2)
            labels = np.argmin(distances, axis=1)
            # Step 4: Centroid Update
            prev_codebook = np.copy(codebook)
            for i in range(codebook.shape[0]):
                codebook[i] = np.round(np.mean(IM[labels == i], axis=0),0)
            # Step 5: Convergence Check is implicitly done at the start of the while loop
            #Encoding
    indices = np.argmin(np.linalg.norm(IM[:, np.newaxis] - codebook, axis=2), axis=1)
# Decoding
for i in range(len(indices)):
    Rec1[i,:]=codebook[indices[i]]
dimg = Rec1.reshape(m,n)
MSE = np.sum((img-dimg)**2)/img.size;# MSE computation
PSNR = 10*np.log10(np.max(img)**2/MSE);#Compute Peak Signal to Noise Ratio (PSNR)
CR = (img.size * 8) / (len(indices)*np.log2(no_of_clusters[k]) )
plt.subplot(2,4,k+2),plt.imshow(dimg,cmap='gray'),
plt.title(r'N = {}, PSNR = {}, CR = {}'.format(no_of_clusters[k],np.round(PSNR,2), np.round(CR,2)))
plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 9.58 基于矢量量化的图像压缩

图 9.59 仿真结果

图 9.60 基于小波压缩的框图

## 基于小波的压缩

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
import pywt

l1 = cv2.imread('Clock.tiff', 0)
# B = np.mean(A, -1)
n = 3
w = 'db2'
wav_coeff = pywt.wavedec2(l1, wavelet=w, level=n)
Coeff, Coeff_slices = pywt.coeffs_to_array(wav_coeff)

plt.figure(figsize=(12, 6))
plt.subplot(2, 4, 1), plt.imshow(l1, cmap='gray'), plt.title('Input Image'), plt.axis('off')
plt.subplot(2, 4, 5), plt.imshow(Coeff, cmap='gray', vmin=0, vmax=np.max(Coeff) * 0.01)
plt.title('Subbands'), plt.xticks([]), plt.yticks([])

Csort = np.sort(np.abs(Coeff.reshape(-1)))
thresh = [0.001, 0.1, 0.25]
for k in range(len(thresh)):
    l_thresh = Coeff * (np.abs(Coeff) > thresh[k] * np.max(np.abs(Coeff)))
    frac_nonzero = np.sum(l_thresh != 0.0) / l1.size  # Compression ratio
    Coeff_filt = pywt.array_to_coeffs(l_thresh, Coeff_slices, output_format='wavedec2')
    Rec = pywt.waverec2(Coeff_filt, wavelet=w)
    wav_coeff = round((100 * frac_nonzero), 2)  # % of retained non zero coefficients
    MSE = np.sum((l1 - Rec) ** 2) / l1.size  # MSE computation
    PSNR = 10 * np.log10(np.max(l1) ** 2 / MSE)  # Compute Peak Signal to Noise Ratio (PSNR)
    # Step 4: Displaying the result
    plt.subplot(2, 4, k + 2), plt.imshow(l_thresh, cmap='gray', vmin=0, vmax=np.max(l_thresh) * 0.01)
    plt.title(r'Wavelet coef. Retained {}%'.format(round((100 * frac_nonzero), 2)))
    plt.xticks([]), plt.yticks([])
    plt.subplot(2, 4, k + 6), plt.imshow(Rec, cmap='gray')
    plt.title('PSNR={}dB; CR={}'.format(round(PSNR, 2), round((1 / frac_nonzero), 2))), plt.axis('off')

plt.tight_layout()
```

图 9.61 基于小波的压缩

![](img/f88e6a966edb922bd0b2ae87662c6c4b_665_0.png)

图 9.62 仿真结果

## 推论

从本实验中可以得出以下推论：

-   从图 9.61 可以观察到，输入图像使用“db2”小波进行小波变换分解，分解层数为 3。通过使用阈值方法，选择非零系数进行逆离散小波变换计算。
-   图 9.62 展示了保留的系数百分比及其对应的重构图像。从该图可以观察到，保留的系数数量越多，视觉质量越好，但其压缩比越低。
-   从本实验可以得出结论，用于重构的系数数量在质量和压缩比方面都起着主要作用。如果保留的系数百分比减少，压缩比会增加，而 PSNR 值会降低。

#### 9.13 基于 SVD 的压缩

奇异值分解（SVD）是一种变换，它将大小为 (m × n) 的输入矩阵“A”分解为三个矩阵：U、S 和 V。输入矩阵与分解矩阵之间的关系由下式给出

$$A = USV^T$$

其中 U 和 V 分别是大小为 (m × m) 和 (n × n) 的正交矩阵。S 表示大小为 (m × n) 的对角奇异值矩阵。矩阵 A 的 SVD 表示如图 9.63 所示。

奇异值矩阵的形式为

$$S = \begin{bmatrix} \sigma_1 & 0 & \cdots & 0 & 0 & \cdots & 0 \\ 0 & \sigma_2 & \cdots & 0 & 0 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots & \cdots & \vdots \\ 0 & 0 & \cdots & \sigma_r & 0 & \cdots & 0 \\ 0 & 0 & \cdots & 0 & \sigma_{r+1} & \cdots & 0 \\ \vdots & \vdots & \cdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & 0 & 0 & \cdots & \sigma_n \\ 0 & 0 & \cdots & 0 & 0 & \cdots & 0 \end{bmatrix}$$

对于 i = 1, 2, 3, ..., n，σ_i 被称为矩阵 A 的奇异值。例如，如果矩阵 A 的秩为“r”，则奇异值的形式为 {σ_1 ≥ σ_2 ≥ σ_3 ⋯ ≥ σ_r > 0 且 σ_{r+1} = σ_{r+2} = ⋯ = σ_n = 0}。也就是说，在“n”个奇异值中，有“r”个非零奇异值。

##### 实验 9.29：基于 SVD 的图像压缩

本实验涉及基于奇异值分解（SVD）的图像压缩。输入图像使用 SVD 分解为 $U$、$S$ 和 $V$。$U$ 和 $V$ 是正交矩阵，$S$ 是奇异值对角矩阵。仅使用少数奇异值进行重构过程以实现压缩。为此，保留少数奇异值不变，而将其余奇异值置零。上述任务的框图如图 9.64 所示。用于执行此任务的 Python 代码如图 9.65 所示，其仿真结果如图 9.66 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_667_0.png)

图 9.63 SVD 分解

![](img/f88e6a966edb922bd0b2ae87662c6c4b_667_1.png)

图 9.64 基于 SVD 压缩的框图

```python
# SVD based image compression
import cv2
import numpy as np
import matplotlib.pyplot as plt

I1 = cv2.imread('Clock.tiff', 0)
plt.figure(figsize=(10, 8))
plt.subplot(2, 3, 1), plt.imshow(I1, cmap='gray'), plt.title('Input Image'), plt.axis('off')

U, S, V = np.linalg.svd(I1, full_matrices=False)  # Singular Value Decomposition
# Reconstruction of Original Image with number of singular values
no_sing = [5, 10, 15, 20, S.shape[0]]
for i in range(len(no_sing)):
    Rec_I = U[:, :no_sing[i]] @ np.diag(S[:no_sing[i]]) @ V[:no_sing[i], :]
    MSE = np.sum((I1 - Rec_I) ** 2) / I1.size  # MSE computation
    PSNR = 10 * np.log10(np.max(I1) ** 2 / MSE)  # Compute Peak Signal to Noise Ratio (PSNR)
    plt.subplot(2, 3, i + 2), plt.imshow(Rec_I, cmap='gray'), plt.axis('off')
    plt.title('PSNR={}dB; S Retained ={}'.format(round(PSNR, 2), no_sing[i])), plt.axis('off')

plt.tight_layout()
```

图 9.65 基于 SVD 压缩的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_668_0.png)

图 9.66 仿真结果

## 推论

从本实验中可以得出以下推论：

-   从图 9.65 可以观察到，输入图像使用“np.linalg.svd” numpy 库通过 SVD 进行分解。结果包含三个矩阵：$U$ 和 $V$ 是正交矩阵，$S$ 是奇异值向量。仅使用少数奇异值来重构原始图像，它们是 [5, 10, 15, 20 和全部]。
-   图 9.66 显示了使用不同奇异值重构的图像。由此可以观察到，用于重构的奇异值越多，重构图像的质量越高。

#### 9.14 分形图像压缩

“分形”一词源于拉丁语单词“fract”或“fractus”，意为“破碎的”或“不均匀的”，由 Benoit B. Mandelbrot 创造。分形集（$F$）的一些性质如下：

1.  分形集（$F$）具有一定的自相似性。
2.  分形集在每个尺度上都是详细的。
3.  分形维数不一定是整数。
4.  大多数情况下，分形具有某种简单的数学或算法描述。

分形是一种自我重复的几何图形。分形的例子包括谢尔宾斯基三角形、科赫曲线、螺旋、巴恩斯利蕨类、分形树、五边形图案等。所有这些分形都可以通过迭代函数系统（IFS）生成。迭代函数系统是完备度量空间 $(X, d)$ 上的一组有限收缩映射，其数学表示为

$\{\omega_i : X \rightarrow X | i = 1, 2, \dots, N\}$ (9.30)

每个收缩映射 $\omega_i$ 都有一个对应的收缩因子 $c_i$。同一 IFS 的另一种表示法为

$\{X; \omega_1; \omega_2; \dots; \omega_N\}$。 (9.31)

分形图像生成可以通过仿射变换实现，其数学表示为

$w_i \begin{bmatrix} m \\ n \end{bmatrix} = \begin{bmatrix} a_i & b_i \\ c_i & d_i \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} e_i \\ f_i \end{bmatrix}$ (9.32)

其中 $(m, n)$ 表示像素的位置，$a_i, b_i, c_i, d_i, e_i$ 和 $f_i$ 是用于平移、错位、拉伸、旋转和缩放输入图像像素的参数。

##### 实验 9.30：使用 IFS 生成谢尔宾斯基三角形

本实验讨论了在 Python 环境中使用 IFS 生成谢尔宾斯基三角形。用于生成谢尔宾斯基三角形的仿射变换矩阵由下式给出

$1 = \begin{bmatrix} 0.5 & 0 \\ 0 & 0.5 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 0 \\ 0 \end{bmatrix}$

$2 = \begin{bmatrix} 0.5 & 0 \\ 0 & 0.5 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 0.5 \\ 0 \end{bmatrix}$

$3 = \begin{bmatrix} 0.5 & 0 \\ 0 & 0.5 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 0.25 \\ 0.8660 \end{bmatrix}$

生成谢尔宾斯基三角形的 Python 代码如图 9.67 所示，其仿真结果如图 9.68 所示。

## 推论

-   从图 9.68 可以看出，输出是谢尔宾斯基三角形，它是一种分形图案。

## 用于生成谢尔宾斯基三角形的Python代码

```python
import matplotlib.pyplot as plt
from random import randint
x, y = [],[]; # 初始化列表
x.append(0) ; # 将第一个元素设置为0
y.append(0)
current = 0
for i in range(1, 50000):
    z = randint(1, 3); # 生成一个随机数
        # 方程的x和y坐标分别被追加到列表中。
    if z == 1:
        x.append(0.5*(x[current]))
        y.append(0.5*(y[current]))
    if z == 2:
        x.append(0.5*(x[current]) + 0.5)
        y.append(0.5*(y[current]))
    if z == 3:
        x.append(0.5*(x[current]) + 0.25)
        y.append(0.5*(y[current]) + 0.8660)
    current = current + 1
plt.scatter(x, y, s = 0.005, edgecolor ='blue'),plt.xticks([]),
plt.yticks([]),plt.title('Sierpinski triangle')
plt.show()
```

**图 9.67** 用于生成谢尔宾斯基三角形的Python代码

**图 9.68** 仿真结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_670_0.png)

##### 实验 9.31：使用IFS生成分形树

本实验讨论在Python环境中使用迭代函数系统生成分形树。用于生成分形树的仿射变换矩阵由下式给出

$$1 = \begin{bmatrix} 0.195 & -0.488 \\ 0.344 & 0.443 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 0.722 \\ 0.536 \end{bmatrix}$$ (9.33)

```python
# 用于生成分形树的Python代码
import matplotlib.pyplot as plt
from random import randint
x, y = [],[]; # 初始化列表
# 将第一个元素设置为0
x.append(0)
y.append(0)
current = 0
for i in range(1, 50000):
    z = randint(1, 4); # 生成一个随机数
    if z == 1:
        x.append(0.195*(x[current]) - 0.488*(y[current]) + 0.722)
        y.append(0.344*(x[current]) + 0.443*(y[current]) + 0.536)
    if z==2:
        x.append(0.462*(x[current]) + 0.414*(y[current]) + 0.538)
        y.append(-0.252*(x[current]) + 0.361*(y[current]) + 1.167)
    if z==3:
        x.append(-0.058*(x[current]) - 0.070*(y[current]) + 1.125)
        y.append(0.453*(x[current]) - 0.111*(y[current]) + 0.185)
    if z== 4:
        x.append(-0.045*(x[current]) + 0.091*(y[current]) + 0.863)
        y.append(-0.469*(x[current]) - 0.022*(y[current]) + 0.871)
    current = current + 1
plt.scatter(x, y, s = 0.1, edgecolor ='green'),
plt.title('Fractal Tree'),plt.xticks([]),plt.yticks([])
plt.show()
```

图 9.69 用于生成分形树的Python代码

$$2 = \begin{bmatrix} 0.462 & 0.414 \\ -0.252 & 0.361 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 0.538 \\ 1.167 \end{bmatrix} \quad (9.34)$$

$$3 = \begin{bmatrix} -0.058 & -0.070 \\ 0.453 & -0.111 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 1.125 \\ 0.185 \end{bmatrix} \quad (9.35)$$

$$4 = \begin{bmatrix} -0.045 & 0.091 \\ -0.469 & -0.022 \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} 0.863 \\ 0.871 \end{bmatrix} \quad (9.36)$$

在Python中实现公式 (9.33–9.36) 可以生成“分形树”。用于生成分形树的Python代码如图 9.69 所示，其仿真结果如图 9.70 所示。

## 推论

- 从图 9.70 可以看出，输出结果是分形树，它是一种分形图案。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_672_0.png)

图 9.70 仿真结果

##### 9.14.1 分形图像压缩算法

分形图像压缩是一种有损图像压缩方法。它由Hutchinson、Barnsley和Demko开发。这种方法在不同的图像块之间搜索自相似性，并只存储收缩变换的参数来代替图像像素。分形图像压缩可以通过使用仿射变换来实现，其数学表达式为

$$w_i \begin{bmatrix} m \\ n \end{bmatrix} = \begin{bmatrix} a_i & b_i \\ c_i & d_i \end{bmatrix} \begin{bmatrix} m \\ n \end{bmatrix} + \begin{bmatrix} e_i \\ f_i \end{bmatrix} \quad (9.37)$$

其中 $(m, n)$ 表示像素的位置，$a_i, b_i, c_i, d_i, e_i$ 和 $f_i$ 是参数，它们对输入图像像素进行平移、错切、拉伸、旋转和缩放。让我们考虑图 9.71a 所示的图像。从该图中，我们可以制作图像的副本，如图 9.71b 所示。比较这两幅图像，源图像如图 9.71a 所示，图像的多个副本如图 9.71b 所示。现在，如果我们想存储或表示图 9.71b 所示的图像，只需要原始输入图像以及仿射变换常数就足够了。这就是分形图像压缩的优势。

分形图像压缩算法首先将图像划分为“$M$”个不重叠的值域块“$R_i$”。然后将图像划分为“$N$”个不重叠的定义域块“$D_j$”。每个定义域块的大小是值域块大小的两倍。图像的定义域块和值域块如图 9.72 所示。利用这两个图像划分，分形块编码算法在每个值域块“$R_i$”中搜索定义域块“$D_j$”中的最佳匹配。为了比较定义域块和值域块，两个块的大小必须相同。为此，它可能对定义域块中的像素取平均值，并将其大小减小到值域块的大小。可以执行一些变换方法，如翻转、旋转、改变对比度和亮度操作，以找到定义域块和值域块之间的最佳匹配。翻转是缩小后的定义域块的反射，旋转包含将定义域块旋转0°、90°、180°或270°。对于这些变换，每个定义域块有八种变体可以与每个值域块进行比较。即定义域块可能翻转或不翻转，并配合四种旋转变换，总共有八种变换变体。

使用值域块与缩小后的定义域块的翻转和旋转之间的均方根误差，并带有对比度缩放常数和亮度控制常数。定义域块的函数获得为

$$\omega_i\left(D_{j(i)}\right)=\alpha \times \operatorname{rotate}\left(\operatorname{flip}\left(\hat{D}_{j(i)}\right)\right)+\beta$$

使用以下方程最小化

$$e_{\mathrm{rms}}(I, G)=\sqrt{\sum_{m=1}^{P} \sum_{n=1}^{Q}\left|I(m, n)-G(m, n)\right|^{2}}$$

![](img/f88e6a966edb922bd0b2ae87662c6c4b_673_0.png)

图 9.71 分形概念示例。(a) 源图像。(b) 副本图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_673_1.png)

图 9.72 定义域块和值域块示例

其中 $I = R_i$ 且 $G = \omega_i(D_{j(i)})$。分形块编码算法的流程图如图 9.73 所示，使用分形块编码进行图像压缩的Python代码如图 9.74 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_674_0.png)

**图 9.73** 分形块编码流程图

## 推论

从图 9.75 可以观察到，随着迭代次数的增加，均方根误差度量减小，同时输出图像质量提高。

### 练习

1. 编写一个Python代码来读取彩色图像。将其转换为YUV空间，然后再转换回原始RGB。评论观察到的结果。
2. 生成一个 $8 \times 8$ 的图像，灰度值为0、50、128、200和255。获取图像的熵并评论观察到的结果。
3. 使用游程编码对文本“AAAABBBBCCCCXXXX”进行编码。假设该文本使用ASCII（7位）二进制码传输。获取RLE的压缩比。

#### 9.14 分形图像压缩

```python
# 分形图像压缩
import matplotlib.pyplot as plt
from scipy import ndimage
import numpy as np
import math
import cv2
def get_greyscale_image(img):
    return np.mean(img[:,:,2], 2)
# 变换
def reduce(img, factor):# 缩小
    result = np.zeros((img.shape[0] // factor, img.shape[1] // factor))
    for i in range(result.shape[0]):
        for j in range(result.shape[1]):
            result[i,j] = np.mean(img[i*factor:(i+1)*factor,j*factor:(j+1)*factor])
    return result

def rotate(img, angle):# 旋转
    return ndimage.rotate(img, angle, reshape=False)

def flip(img, direction): # 翻转
    return img[::direction,:]

def apply_transformation(img, direction, angle, contrast=1.0, brightness=0.0):
    return contrast*rotate(flip(img, direction), angle) + brightness

#对比度和亮度
def find_contrast_and_brightness1(D, S):
    contrast = 0.75;# 固定对比度，只拟合亮度
    brightness = (np.sum(D - contrast*S)) / D.size
    return contrast, brightness

def find_contrast_and_brightness2(D, S):
    # 拟合对比度和亮度
    A = np.concatenate((np.ones((S.size, 1)), np.reshape(S, (S.size, 1))), axis=1)
    b = np.reshape(D, (D.size,))
    x, _, _, _ = np.linalg.lstsq(A, b)
    return x[1], x[0]
# 灰度图像的压缩
def generate_all_transformed_blocks(img, source_size, destination_size, step):
    factor = source_size // destination_size
    transformed_blocks = []
    for k in range((img.shape[0] - source_size) // step + 1):
        for l in range((img.shape[1] - source_size) // step + 1):
            # 提取输入块并将其缩小到输出块的形状
            S = reduce(img[k*step:k*step+source_size,l*step:l*step+source_size], factor)
            for direction, angle in candidates: # 生成所有可能的变换块
                transformed_blocks.append((k, l, direction, angle, apply_transformation(S, direction, angle)))
    return transformed_blocks
```

图 9.74 分形块编码算法的Python代码

## 9 图像压缩

```python
def compress(img, inp_size, out_size, step):
    transformations = []
    transformed_blocks = generate_all_transformed_blocks(img, inp_size, out_size, step)
    i_count = img.shape[0] // out_size
    j_count = img.shape[1] // out_size
    for i in range(i_count):
        transformations.append([])
        for j in range(j_count):
            transformations[i].append(None)
            min_d = float('inf')
            # Extract the output block
            D = img[i*out_size:(i+1)*out_size,j*out_size:(j+1)*out_size]
            # Test all possible transformations and take the best one
            for k, l, direction, angle, S in transformed_blocks:
                contrast, brightness = find_contrast_and_brightness2(D, S)
                S = contrast*S + brightness
                d = np.sum(np.square(D - S))
                if d < min_d:
                    min_d = d
                    transformations[i][j] = (k, l, direction, angle, contrast, brightness)
    return transformations

def decompress(transformations, inp_size, out_size, step, nb_iter=8):
    factor = inp_size // out_size
    h = len(transformations) * out_size
    w = len(transformations[0]) * out_size
    iterations = [np.random.randint(0, 256, (h, w))]
    cur_img = np.zeros((h, w))
    for i_iter in range(nb_iter):
        print(i_iter)
        for i in range(len(transformations)):
            for j in range(len(transformations[i])):
                k, l, flip, angle, contrast, brightness = transformations[i][j]
                # Apply transform
                S = reduce(iterations[-1][k*step:k*step+inp_size,l*step:l*step+inp_size], factor)
                D = apply_transformation(S, flip, angle, contrast, brightness)
                cur_img[i*out_size:(i+1)*out_size,j*out_size:(j+1)*out_size] = D
        iterations.append(cur_img)
        cur_img = np.zeros((h, w))
    return iterations

def plot_iterations(iterations, target=None):
    plt.figure(figsize=(10,8))
    r = math.ceil(np.sqrt(len(iterations)))
    c = r
    for i, img in enumerate(iterations):
        plt.subplot(r, c, i+1), plt.imshow(img, cmap='gray', vmin=0, vmax=255, interpolation='none')
        plt.xticks([]),plt.yticks([])
        if target is None:
            plt.title(str(i))
        else:
            plt.title('iter ' + str(i) + '; (RMSE:' + '{0:.2f}'.format(np.sqrt(np.mean(np.square(target - img)))) + ')')
    plt.tight_layout()
```

图 9.74（续）

```python
# Parameters
directions = [1, -1]
angles = [0, 90, 180, 270]
candidates = [(direction, angle) for direction in directions for angle in angles]

img = cv2.imread('Clock.tiff', 0)
img = reduce(img, 4)
plt.figure(), plt.imshow(img, cmap='gray', interpolation='none'), plt.xticks([]), plt.yticks([])
plt.title('Input Image')
transformations = compress(img, 8, 4, 8)
iterations = decompress(transformations, 8, 4, 8)
plot_iterations(iterations, img),
plt.show()
```

图 9.74（续）

4.  给定一个灰度图像，其像素值矩阵为

$$
\begin{bmatrix}
0 & 0 & 0 & 0 & 10 & 10 & 10 & 10 \\
10 & 10 & 10 & 10 & 10 & 10 & 10 & 10 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
25 & 25 & 25 & 25 & 25 & 25 & 25 & 25 \\
25 & 25 & 25 & 25 & 25 & 25 & 25 & 25 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
10 & 10 & 10 & 10 & 0 & 0 & 0 & 0
\end{bmatrix}
$$

使用游程编码器，采用光栅扫描（逐行）方法对该图像进行编码。然后使用逐列扫描方法重复编码过程。计算压缩比并对其进行评论。

5.  给定一个灰度图像，其像素值矩阵为

$$
\begin{bmatrix}
0 & 0 & 0 & 0 & 10 & 10 & 10 & 10 \\
10 & 10 & 10 & 10 & 10 & 10 & 10 & 10 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
25 & 25 & 25 & 25 & 25 & 25 & 25 & 25 \\
25 & 25 & 25 & 25 & 25 & 25 & 25 & 25 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
10 & 10 & 10 & 10 & 0 & 0 & 0 & 0
\end{bmatrix}
$$

使用霍夫曼编码对该图像进行编码。计算压缩比并对其结果进行评论。

6.  使用算术编码获取单词“GOOD”的标签值，并将标签值修改±0.5，然后解码该单词。同时，计算为能完全恢复原始消息所允许的标签值最大偏差。

输入图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_1.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_2.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_3.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_4.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_5.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_6.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_7.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_8.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_678_9.png)

图 9.75 仿真结果

7.  初始字典如下：

| 字符串 | 整数编码 |
|---|---|
| C | 0 |
| E | 1 |
| S | 2 |
| U | 3 |

LZW编码器的输出为 [2 3 0 0 1 2 2]，请解码出原始字符串。同时，显示更新后的字典。

8.  编写一个Python代码，使用无损DPCM方法压缩以下灰度图像，预测器参数选择为 $\{a = 1, b = -1, c = 1\}$。计算压缩比并对其进行评论。

$$
\begin{bmatrix}
0 & 0 & 0 & 0 & 10 & 10 & 10 & 10 \\
10 & 10 & 10 & 10 & 10 & 10 & 10 & 10 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
25 & 25 & 25 & 25 & 25 & 25 & 25 & 25 \\
25 & 25 & 25 & 25 & 25 & 25 & 25 & 25 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
20 & 20 & 20 & 20 & 20 & 20 & 20 & 20 \\
10 & 10 & 10 & 10 & 0 & 0 & 0 & 0
\end{bmatrix}
$$

9.  读取一个灰度图像，并使用位平面编码结合RLE进行压缩。获取压缩比并对其结果进行评论。

10. 读取一个灰度图像，并使用变换编码进行压缩。可选的变换有 (1) 傅里叶变换 和 (2) 离散余弦变换。在重建时，仅保留两种变换中能量最大的25%的系数。获取PSNR值并对其重建图像进行评论。

11. 在有损DPCM编码中，改变预测器常数 $\{a, b, c\}$ 的值，并观察对重建图像的影响。对观察到的结果进行评论。

12. 在基于LBG的矢量量化中，改变输入向量的大小（如4, 8, 16），并固定码本大小为128。对观察到的结果进行评论。

13. 读取一个灰度图像，使用“coiflet1”小波滤波器进行基于小波的压缩，分解层数为3。使用能量最高的25%的小波滤波器系数重建图像。计算PSNR并对其结果进行评论。

14. 下面是Barnsley蕨类植物图案的迭代函数系统（IFS）代码。编写一个Python代码来创建Barnsley蕨类植物图案，并对其结果进行评论。

| $\Omega$ | $a$ | $B$ | $c$ | $d$ | $E$ | $f$ | |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0.16 | 0 | 0 | 茎 |
| 2 | 0.85 | 0.04 | -0.04 | 0.85 | 0 | 1.6 | 小叶 |
| 3 | 0.2 | -0.26 | 0.23 | 0.22 | 0 | 1.6 | 大叶—左 |
| 4 | -0.15 | 0.28 | 0.26 | 0.24 | 0 | 0.44 | 大叶—右 |

15. 下面是五边形图案的迭代函数系统（IFS）代码。编写一个Python代码来创建五边形图案，并对其结果进行评论。

| $\omega$ | $a$ | $b$ | $c$ | $D$ | $e$ | $f$ |
|---|---|---|---|---|---|---|
| 1 | 0.382 | 0 | 0 | 0.382 | 0.3072 | 0.6190 |
| 2 | 0.382 | 0 | 0 | 0.382 | 0.6033 | 0.4044 |
| 3 | 0.382 | 0 | 0 | 0.382 | 0.0139 | 0.4044 |
| 4 | 0.382 | 0 | 0 | 0.382 | 0.1253 | 0.0595 |
| 5 | 0.382 | 0 | 0 | 0.382 | 0.4920 | 0.0595 |

### 客观题

1.  执行以下Python代码后，输出是什么？

```python
import numpy as np
I=np.eye(4);
print(I.size)
```

(A) (4, 4)
(B) 16
(C) $\begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$
(D) $\begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 \\ 1 & 1 & 1 & 1 \end{bmatrix}$

2.  执行以下Python代码后，输出是什么？

```python
import numpy as np
l1=np.eye(4)
_, occur = np.unique(l1, return_counts=True)
print(occur)
```

(A) [12, 4]
(B) [4, 12]
(C) [16]
(D) [0]

3. 执行以下Python代码后，输出结果是什么？

```
import numpy as np
I=np.eye(2);
I1 = I.flatten()
print(I1)
```

- (A) [1. 1. 0. 0.]
- (B) [1. 1. 1. 1.]
- (C) [1. 0. 0. 1.]
- (D) \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}

4. 执行以下Python代码后，输出结果是什么？

```
import numpy as np
I=np.eye(2);
I1 = I.flatten()
I2 = np.array(I1).reshape(I.shape)
print(I2)
```

- (A) \begin{bmatrix} 1. & 0. \\ 0. & 1. \end{bmatrix}
- (B) [1. 0. 1. 0.]
- (C) (2, 2)
- (D) \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}

5. 执行以下Python代码后，输出结果是什么？

```
import numpy as np
from collections import Counter
I1=np.eye(2);
I2 = I1.flatten().tolist()
pxs = len(I2)
tbl = Counter(I2)
occur = {k:v/pxs for k,v in tbl.items()}
print(occur)
```

- (A) {1.0: 4.0, 0.0: 0.0}
- (B) {1.0: 0.0, 0.0: 1.0}
- (C) {1.0: 2.0, 0.0: 2.0}
- (D) {1.0: 0.5, 0.0: 0.5}

6. 执行以下Python代码后，输出结果是什么？

```
a=0.123456
b=round(a,4)
print(b)
```

- (A) 0.1235
- (B) 0.1234
- (C) 0.1000
- (D) 0.0

7. 执行以下Python代码后，输出结果是什么？

```
import numpy as np
X='IND'
Y=np.fromiter(X, (np.str_,1))
print(Y)
```

- (A) ["I" "N" "D"]
- (B) ['IND']
- (C) ["I" "N" "D"]
- (D) ["IND"]

8. 执行以下Python代码后，输出结果是什么？

```
import numpy as np
import cv2
X=np.array([[128., 255.], [0., 64.]],'uint8')
Y = np.full((X.shape[0], X.shape[1]), 2 ** 0, np.uint8)
Z = cv2.bitwise_and(Y, X);
print(Z)
```

- (A) [[1 0]
    [0 1]]
- (B) [[1 1]
    [0 1]]
- (C) [[0 1]
    [0 0]]
- (D) [[128 255]
    [0   64]]

9. 算术无损编码用于以下哪种图像标准。

- (A) JPEG
- (B) JBIG
- (C) Group 3 Fax
- (D) JPEG2000

10. LZ77的变体用于以下哪种文件格式。

- (A) BMP
- (B) MIFF
- (C) PNG
- (D) PIX

11. 陈述1：霍夫曼编码是一种前缀码。
陈述2：霍夫曼编码是一种定长码。

- (A) 陈述1和陈述2都正确
- (B) 陈述1正确，陈述2错误。
- (C) 陈述2正确，陈述1错误
- (D) 陈述1和陈述2都错误

12. 将用于最小化冗余的技术进行匹配。

| 技术 | 冗余 |
|---|---|
| 1. 变换 | P. 心理视觉冗余 |
| 2. 量化 | Q. 编码冗余 |
| 3. 编码 | R. 空间冗余 |

- (A) 1-P, 2-Q, 3-R
- (B) 1-R, 2-P, 3-Q
- (C) 1-R, 2-Q, 3-P
- (D) 1-Q, 2-P, 3-R

13. 陈述1：用于图像压缩的变换应具有高的能量集中性。
陈述2：用于图像压缩的变换应具有低的能量集中性。

- (A) 陈述1和陈述2都是错误的
- (B) 陈述1正确，陈述2错误
- (C) 陈述1错误，陈述2正确
- (D) 陈述1和陈述2都是正确的

14. JPEG和JPEG 2000标准中分别采用的变换是

- (A) 傅里叶变换，小波变换
- (B) 离散余弦变换，小波变换
- (C) 傅里叶变换，离散余弦变换
- (D) 离散余弦变换，傅里叶变换

15. 断言：量化导致信息损失。
原因：量化是多对一的映射。

- (A) 断言和原因都正确
- (B) 断言正确，原因错误
- (C) 断言错误，原因可能正确
- (D) 断言和原因都错误

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | B | A | C | A | D | A | C | C | B | C |
| 题号 | 11 | 12 | 13 | 14 | 15 | | | | | |
| 答案 | B | B | B | B | A | | | | | |

### 预习题答案

1. 图像压缩的目标是减少图像数据中的不相关和冗余信息，以便有效地存储和传输。图像压缩算法最小化表示图像数据所需的比特数。

2. 图像压缩方案分为无损压缩和有损压缩方案。在无损压缩方案中，可以从压缩文件重建原始图像而不会丢失任何信息，而有损压缩方案无法在不丢失信息的情况下从压缩文件重建原始图像。在此方案中，原始图像和重建图像之间会存在偏差。然而，这些偏差可能不会被人眼察觉。

3. 无损编码的例子包括游程编码、霍夫曼编码、算术编码、基于字典的编码、不带量化器的DPCM等。

4. 有损图像压缩算法的例子包括变换编码、有损DPCM、基于小波的压缩、标量量化、向量量化、基于SVD的图像压缩、基于分形的图像压缩等。

5. 空间冗余利用了图像中不同像素之间的相似性。它也被称为像素间冗余。空间冗余可以通过图像变换来消除。

6. 光谱冗余利用了不同颜色平面（如R、G、B）或颜色频带之间的相关性。颜色转换方法，如RGB到YUV、RGB到YCbCr、RGB到HSI、RGB到HSV等，可以最小化彩色图像中的光谱冗余。

7. 在正常的人类视觉系统中，图像或数据中的某些信息相对于其他信息具有较低的重要性。这些信息被称为心理视觉冗余。图像中相对次要的信息不会影响人类对图像的感知。因此，可以通过使用向量量化方案来消除这些相对次要的信息。

8. 编码冗余通常存在于图像灰度级的任何自然二进制编码中。可以通过将具有较高概率的灰度级编码为最短码字，将具有最低概率的灰度级编码为较长码字来消除编码冗余。

9. 熵是一种度量，它给出了编码源中符号所需的平均比特数。熵可以通过以下公式计算：

$$H = -\sum_{i=1}^{N} p_i \log_2(p_i) \text{ bits/symbol}$$

它给出了输入图像数据可实现的数据压缩量的基本极限。

10. 无损压缩算法的重建图像总是具有良好的质量。因此，无损压缩算法的性能通过压缩比和压缩因子来衡量。

11. 有损图像压缩算法总是通过牺牲图像质量来实现高压缩。因此，PSNR、MSE、MSSIM、压缩比和压缩因子可用于评估有损压缩算法的性能。

12. JPEG标准广泛用于图像压缩；该标准使用DCT作为变换，输入图像被分割成$8 \times 8$或$16 \times 16$的子块，编码器模块中的DCT、量化、之字形扫描和熵编码处理每个子块。解码器模块中使用反向过程，如熵解码器、反量化和IDCT，从压缩文件解压缩原始图像。

13. 分形图像压缩是一种基于分形的有损压缩方案。分形是具有自相似性特性的复杂对象。也就是说，分形对象的一小部分与整个对象相似，因此分形是相同结构形式的重复。分形图像压缩可以基于仿射收缩变换实现，该变换利用了图像中存在的自对称性。

### 参考文献

1. Rafael C. Gonzalez, Richard E. Woods, Steven L. Eddins, “Digital Image Processing Using MATLAB”, Prentice Hall, 2006.
2. K. R. Rao, and P. C. Yip (Eds.), “The Transform and Data Compression Handbook” First Edition, CRC Press, 2001.
3. David Salomon, “Data compression- The Complete Reference”, 4th Edition, Springer, 2007.
4. Khalid Sayood, “Introduction to Data Compression”, Morgan Kaufmann Publishers, 2012.
5. S. Jayaraman, S. Esakkirajan, T. Veerakumar, “Digital Image Processing”, 2nd Edition, Tata McGraw Hill, New Delhi, 2021.
6. Steve J. Leon; “Linear Algebra with Applications”, Macmillan Publishing Company, New York, 1996.
7. Michael F. Barnsley, “Fractals Everywhere”, 2nd edition, Academic press, 1993.
8. Yuval Fisher, “Fractal Image Compression, Theory and applications”, Springer-Verlag, 1995.

## 第10章
彩色图像处理

### 学习目标

阅读本章后，读者应能够

- 理解色彩模型的类型及其重要性。
- 对彩色图像进行去噪处理。
- 对彩色图像进行增强处理。
- 为灰度图像实现伪彩色算法。
- 使用k-means聚类算法对彩色图像进行分割。
- 使用主成分分析对彩色图像进行压缩。

### 本章路线图

本章讨论的不同主题以路线图的形式给出，如图10.1所示。
从图10.1可以推断，本章涵盖的主题包括：讨论不同的色彩模型、使用直方图均衡化和对比度受限自适应直方图均衡化增强彩色图像、灰度图像的伪彩色处理、使用k-means聚类算法分割彩色图像，以及使用主成分分析压缩彩色图像。

### 实验前问题

1. 为什么RGB色彩模型被认为是加色模型？请提及一个使用RGB色彩模型的设备。
2. 为什么CMYK被认为是减色模型？请提及CMYK色彩模型的一个实际应用。
3. 请提及人眼中负责色觉的传感器。
4. 请提及RGB色彩模型与CMYK色彩模型之间的四个有效区别。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_10。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_687_0.png)

图10.1 彩色图像处理章节路线图

5. HSV色彩模型中的“H”、“S”和“V”分别表示什么？
6. 在L*a*b*色彩空间中，改变“a*”平面的符号（即平面“a*”变为“−a*”）会产生什么影响？
7. 在L*a*b*色彩空间中，改变“b*”平面的符号（即平面“b*”变为“−b*”）会产生什么影响？
8. 请提及计算信号或特征主成分所涉及的步骤。
9. 使用PCA压缩图像时，需要多少个主成分才能高效地压缩图像？
10. 请提及k-means聚类算法的两个优点和缺点。

#### 10.1 色彩

我们生活在一个由印刷品、显示器、照片、互联网和电影等形式构成的彩色图像世界中。色彩是一种主观感受，当电磁辐射的可见区域到达眼睛时，人们可以观察到它。色彩感知在数字成像、计算机视觉、娱乐、消费电子等应用中非常重要。人类可以感知数千种颜色，但只能感知大约二十几种灰度色调。人眼中的传感器，即视杆细胞和视锥细胞，以不同的方式在不同的光水平下工作。视杆细胞用于低光水平下的单色视觉，称为“暗视觉”。视锥细胞是明亮光线下色觉的主要来源，称为“明视觉”。三种类型的视锥细胞，即短波（S）、中波（M）和长波（L），分别对蓝色、绿色和绿色光敏感。

#### 10.2 色彩模型

色彩模型是色彩光谱的多维表示。色彩模型使用三种原色来产生广泛的色彩。色彩空间是色彩模型可以产生的颜色范围。色彩空间用于定义在数字图像中表示颜色的标准化方法。不同的色彩空间适用于不同的目的。

##### 10.2.1 RGB色彩模型

RGB色彩立方体如图10.2所示。从该图可以看出，每种颜色都表示为一个点。如果每种颜色使用8位表示，那么表示一个RGB图像将需要24位。混合等比例的红色、绿色和蓝色分量将产生白色。RGB色彩模型是一种设备相关的色彩模型。每个设备都可以有自己的原色集，这些原色可能看起来是红色、绿色和蓝色，但可能与其他地方使用的原色略有不同。

从图10.2所示的色彩立方体，可以解释以下内容：

绿色 + 红色 = 黄色 (10.1)
绿色 + 蓝色 = 青色 (10.2)
红色 + 蓝色 = 品红色 (10.3)
红色 + 绿色 + 蓝色 = 白色 (10.4)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_688_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_689_0.png)

###### 实验10.1：生成颜色的红、绿、蓝分量并将其相加

本实验的目标是分别生成256 × 256的红色、蓝色和绿色。生成这三种颜色后，将它们相加以获得白色。分别生成红色、绿色和蓝色，然后相加以获得白色的Python代码如图10.3所示。

执行框图中所示任务的Python代码如图10.4所示，相应的输出如图10.5所示。

## 推论

从图10.5可以得出以下推论：

- 生成了三幅彩色图像，即大小为256 × 256的红色、绿色和蓝色。
- 将这三种颜色相加以获得白色。

###### 实验10.2：从红、绿、蓝颜色中获得黄色、青色和品红色

本实验的目标是从红色、绿色和蓝色中获得黄色、青色和品红色。描述问题陈述的框图如图10.6所示。

执行此任务的Python代码如图10.7所示，相应的输出如图10.8所示。

## 推论

- 生成了三种颜色，即红色、绿色和蓝色。
- 通过将红色与绿色相加，生成了黄色。
- 通过将绿色和蓝色相加，获得了青色。
- 通过将红色和蓝色相加，获得了品红色。

```python
import numpy as np
import matplotlib.pyplot as plt
import cv2
#Step 1: Define the dimensions of the image
height, width, channel = 64, 64, 3

# Step2: Generation Red, Green, Blue colour components
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255

# Step3 Generate RGB images
im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))

#Step 4: Generation of white image
im_white1=cv2.add(im_red,im_green)
im_white=cv2.add(im_white1,im_blue)

# Step 5: Displaying the result
plt.figure(figsize=(8,4)),plt.subplot(1,4,1),plt.imshow(im_red),plt.title('Red colour'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,2),plt.imshow(im_green),plt.title('Green colour'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,3),plt.imshow(im_blue),plt.title('Blue colour'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,4,4),plt.imshow(im_white),plt.title('Red+Green+Blue'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

**图10.4** 从红、绿、蓝分量生成白色图像的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_690_0.png)

**图10.5** 红色、绿色和蓝色相加得到白色

- 结论是，将两种原色等比例混合会产生二次色。

###### 实验10.3：读取彩色图像并显示图像的红、绿、蓝平面

执行显示红、绿、蓝平面任务的Python代码如图10.9所示，相应的输出如图10.10所示。

## 推论

从本实验可以得出以下推论：

- cv2库以BGR格式读取和显示RGB图像。
- 输入图像是RGB图像，输出是输入RGB图像的红色、绿色和蓝色平面。

## 10 彩色图像处理

图 10.6 从红、绿、蓝三原色获得黄色、青色和品红色

![](img/f88e6a966edb922bd0b2ae87662c6c4b_691_0.png)

```python
# Python code to obtain yellow, cyan and magenta from red, green and blue colours
import numpy as np
import matplotlib.pyplot as plt
import cv2

# Step 1: Define the dimensions of the image
height, width, channel = 256, 256, 3

# Step 2: Generation Red, Green, Blue colour components
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255

# Step 3: Generate RGB images
im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))

# Step 4: Generation of white image
im_yellow = cv2.add(im_red, im_green)
im_cyan = cv2.add(im_blue, im_green)
im_magenta = cv2.add(im_red, im_blue)

# Step 5: Displaying the result
plt.subplot(2, 3, 1), plt.imshow(im_red), plt.title('Red colour'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 2), plt.imshow(im_green), plt.title('Green colour'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 3), plt.imshow(im_blue), plt.title('Blue colour'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 4), plt.imshow(im_yellow), plt.title('Red+Green'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 5), plt.imshow(im_cyan), plt.title('Green+Blue'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 6), plt.imshow(im_magenta), plt.title('Red+Blue'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 10.7 从红、绿、蓝三原色获得黄色、青色和品红色的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_692_0.png)

**图 10.8** 图 10.7 所示 Python 代码的运行结果

```python
# Extracting the three bitplanes of the colour image
import cv2
import matplotlib.pyplot as plt
import numpy as np

im = cv2.imread('esakkirajan.jpg')  # Reading the input RGB image
row, col, plane = im.shape

# Extracting the three planes of the digital image
blue_plane = np.zeros((row, col, plane), np.uint8)
blue_plane[:, :, 0] = im[:, :, 0]

green_plane = np.zeros((row, col, plane), np.uint8)
green_plane[:, :, 1] = im[:, :, 1]

red_plane = np.zeros((row, col, plane), np.uint8)
red_plane[:, :, 2] = im[:, :, 2]

plt.figure(figsize=(6, 4))
plt.subplot(1, 4, 1), plt.imshow(cv2.cvtColor(im, cv2.COLOR_BGR2RGB)),
plt.xticks([]), plt.yticks([]), plt.title('Original')
plt.subplot(1, 4, 2),
plt.imshow(cv2.cvtColor(blue_plane, cv2.COLOR_BGR2RGB)), plt.title('Blue Plane')
, plt.xticks([]), plt.yticks([])
plt.subplot(1, 4, 3),
plt.imshow(cv2.cvtColor(green_plane, cv2.COLOR_BGR2RGB)), plt.xticks([]), plt.yticks([]),
plt.title('Green Plane')
plt.subplot(1, 4, 4),
plt.imshow(cv2.cvtColor(red_plane, cv2.COLOR_BGR2RGB)), plt.xticks([]), plt.yticks([]),
plt.title('Red Plane')
plt.tight_layout()
```

**图 10.9** 显示彩色图像三个平面的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_693_0.png)

图 10.10 图 10.9 所示 Python 代码的运行结果

图 10.11 彩色图像处理

![](img/f88e6a966edb922bd0b2ae87662c6c4b_693_1.png)

###### 实验 10.4：读取 RGB 格式的彩色图像。分离红、绿、蓝三个平面。然后将三个平面相加并除以因子 3 以获得新图像。评论新图像的性质

问题描述以框图形式展示在图 10.11 中。执行图 10.11 所示任务的 Python 代码在图 10.12 中给出，相应的输出显示在图 10.13 中。

## 推论

- 从图 10.13 可以观察到，输入图像是彩色图像，而输出图像是输入彩色图像的灰度版本。

```python
import cv2
import matplotlib.pyplot as plt
import numpy as np

# Step 1: Reading the colour image in BGR format
img_bgr = cv2.imread('colourimg1.jpg')
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
row, col = img_bgr.shape[0:2]
img = np.zeros([row, col])

for i in range(row):
    for j in range(col):
        img[i, j] = np.sum(img_bgr[i, j, :]) * 0.33

plt.subplot(1, 2, 1), plt.imshow(img_rgb), plt.title('Input image'), plt.xticks([]),
plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(img, cmap='gray'),
plt.title('Output image'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

**图 10.12** 处理彩色图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_694_0.png)

**图 10.13** 图 10.12 所示 Python 代码的运行结果

##### 10.2.2 CMY 颜色模型

CMY 代表青色、品红色和黄色。它是一种减色模型。CMY 颜色模型在印刷中被广泛采用。CMY 与 RGB 颜色模型之间的关系由下式给出

$$C = 1 - R$$
$$M = 1 - G$$
$$Y = 1 - B$$

(10.7)

在 $C$、$M$ 和 $Y$ 的基础上引入黑色以获得 CMYK 模型，其中“K”代表黑色。CMYK 颜色也被称为“四色印刷”。类似地，RGB 与 CMY 模型之间的关系由下式给出

$$\begin{bmatrix} R & G & B \end{bmatrix} = \begin{bmatrix} 1 & 1 & 1 \end{bmatrix} - \begin{bmatrix} C & M & Y \end{bmatrix}$$

(10.8)

###### 实验 10.5：RGB 与 CMY 模型之间的关系

本实验的目的是说明 RGB 与 CMY 模型之间的关系。建立 RGB 与 CMY 模型之间关系的 Python 代码在图 10.14 中给出，相应的输出显示在图 10.15 中。

```python
# Relationship between RGB and CMY colour model
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Define the dimensions of the image
height, width, channel = 256, 256, 3

# Step 2: Generation Red, Green, Blue colour components
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255

# Step 3: Generate RGB images
im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))

# Step 4: Generation of white image
im_cyan = 1 - im_red / 255
im_magenta = 1 - im_green / 255
im_yellow = 1 - im_blue / 255

# Step 5: Displaying the result
plt.figure(figsize=(8, 6))
plt.subplot(2, 3, 1), plt.imshow(im_red), plt.title('Red colour'),
plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 2), plt.imshow(im_green), plt.title('Green colour'),
plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 3), plt.imshow(im_blue), plt.title('Blue colour'),
plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 4), plt.imshow(im_cyan), plt.title('Cyan = 1 - Red'),
plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 5), plt.imshow(im_magenta),
plt.title('Magenta = 1 - Green'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 6),
plt.imshow(im_yellow), plt.title('Yellow = 1 - Blue'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 10.14 说明 RGB 与 CMY 颜色模型之间关系的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_696_0.png)

**图 10.15** RGB 与 CMY 颜色模型之间的关系

## 推论

从图 10.15 可以得出以下推论

- 青色是通过关系式 $C = 1 - R$ 从红色获得的。
- 品红色是通过关系式 $M = 1 - G$ 从绿色获得的。
- 黄色是通过关系式 $Y = 1 - B$ 从蓝色获得的。

###### 实验 10.6：从青色、品红色和黄色获得黑色

本实验旨在说明将等量的青色、品红色和黄色分量相加会产生黑色。执行等比例混合青色、品红色和黄色任务的 Python 代码在图 10.16 中给出，相应的输出显示在图 10.17 中。

## 推论

- 从图 10.17 可以观察到，将等比例的青色、品红色和黄色相加会产生黑色。

##### 10.2.3 HSV 颜色模型

HSV 颜色模型基于极坐标。在 HSV 颜色模型中，“H”代表“色调”，“S”代表“饱和度”，“V”代表“明度”。色调是区分一种颜色与另一种颜色的量。独特色调的强度或颜色感觉的程度由饱和度定义。“明度”决定了颜色是亮还是暗。

import numpy as np
import matplotlib.pyplot as plt
import cv2

# 步骤 1：定义图像的尺寸
height, width, channel = 256, 256, 3

# 步骤 2：生成红、绿、蓝颜色分量
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255

# 步骤 3：生成 RGB 图像
im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))

# 步骤 4：生成白色图像
im_cyan = 1 - im_red / 255
im_magenta = 1 - im_green / 255
im_yellow = 1 - im_blue / 255

# 步骤 5：从青色、品红色和黄色生成黑色
im_black1 = cv2.add(im_cyan, im_magenta)
im_black = cv2.add(im_black1, im_yellow)
im_black = im_black / 255

# 步骤 6：显示结果
plt.figure(figsize=(8, 6))
plt.subplot(1, 4, 1)
plt.imshow(im_cyan)
plt.title('青色')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 4, 2)
plt.imshow(im_magenta)
plt.title('品红色')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 4, 3)
plt.imshow(im_yellow)
plt.title('黄色')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 4, 4)
plt.imshow(im_black.astype('uint8'))
plt.title('青色+品红色+黄色')
plt.xticks([])
plt.yticks([])
plt.tight_layout()

图 10.16 从青色、品红色和黄色获取黑色的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_697_0.png)

图 10.17 通过添加青色、品红色和黄色得到的黑色

在 HSV 颜色模型中，红色表示为 0°，黄色为 60°，绿色为 120°，青色为 180°，蓝色为 240°，品红色为 300°。从图 10.18 可以观察到，像黄色和青色这样的互补色位于六边形的相对两侧。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_698_0.png)

###### 实验 10.7：RGB 到 HSV 的转换

在此示例中，首先生成一个 RGB 测试图像。该测试图像是一个 256 × 256 的图像，被分为四个象限。第一个象限为红色；第二、第三和第四象限分别为绿色、蓝色和青色。然后将此测试图像转换为 HSV 模型，接着将色调、饱和度和明度作为单独的图像显示。执行此任务的 Python 代码如图 10.19 所示，相应的输出如图 10.20 所示。

## 推论

- 输入测试图像（RGB 图像）是一个 256 × 256 的图像，包含红色、绿色、蓝色和青色。
- 与 RGB 图像对应的色调平面图像对红色显示深色（黑色），对蓝色显示白色。
- “饱和度”指的是颜色的纯度。饱和度最高的颜色表示为白色，饱和度最低的颜色表示为黑色。
- “明度”代表亮度。明度平面中最亮的区域对应于原始图像中最亮的颜色。

###### 实验 10.8：对输入测试图像的色调分量增加 120° 的影响

在此实验中，生成一个测试图像。该测试图像具有红色、绿色和蓝色颜色分量。每个大小为 100 × 100 的分量水平拼接。将测试图像转换为 HSV 格式。转换后，仅对色调分量增加 120°。之后，将新的色调、饱和度和明度分量合并。然后将其转换回 RGB 格式。描述此问题陈述的框图如图 10.21 所示。

执行图 10.21 所示任务的 Python 代码如图 10.22 所示，相应的输出如图 10.23 所示。

import numpy as np
import matplotlib.pyplot as plt
import cv2

# 步骤 1：生成测试图像
height, width, channel = 128, 128, 3

# 步骤 2：生成红、绿、蓝颜色分量
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255

im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))

im_cyan = cv2.add(im_blue, im_green)
im_white = cv2.add(im_cyan, im_red)

img_color = np.zeros([256, 256, 3], dtype='uint8')
img_color[0:128, 0:128] = im_red
img_color[128:256, 0:128] = im_blue
img_color[0:128, 128:256] = im_green
img_color[128:256, 128:256] = im_cyan

# 步骤 2：将测试图像转换为 HSV 格式
img_hsv = cv2.cvtColor(img_color, cv2.COLOR_RGB2HSV)

# 步骤 3：显示结果
plt.figure(figsize=(8, 4))
plt.subplot(1, 4, 1)
plt.imshow(img_color)
plt.title('RGB 图像')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 4, 2)
plt.imshow(img_hsv[:, :, 0], cmap='gray')
plt.title('色调分量')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 4, 3)
plt.imshow(img_hsv[:, :, 1], cmap='gray')
plt.title('饱和度分量')
plt.xticks([])
plt.yticks([])
plt.subplot(1, 4, 4)
plt.imshow(img_hsv[:, :, 2], cmap='gray')
plt.title('明度分量')
plt.xticks([])
plt.yticks([])
plt.tight_layout()

**图 10.19** 将 RGB 转换为 HSV 图像的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_699_0.png)

**图 10.20** RGB 图像的色调、饱和度和明度分量

## 推论

从图 10.23 可以观察到，当对图像的色调分量增加 120° 时，有以下事实：

- 输入图像中的红色在输出图像中变为蓝色。
- 输入图像中的绿色在输出图像中显示为红色。
- 输入图像中的蓝色在输出图像中显示为绿色。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_700_0.png)

**图 10.21** 表示问题陈述的框图

**任务：** 将图 10.22 中给出的 Python 代码中的值 120° 改为 90°。评论观察到的结果。

###### HSV 空间中的颜色分割

HSV 颜色空间可用于过滤特定颜色。为了过滤颜色，有必要为需要检测的颜色设置边界。目标是检测特定颜色的特定区域。要识别特定颜色的区域，第一步是固定阈值并创建掩码以分离不同的颜色。HSV 颜色空间对此目的非常有用，因为 HSV 空间中的颜色更加局部化，因此可以轻松分离。

####### 实验 10.9：输入图像中红色的分割

在此实验中，选择一个测试图像，使其包含四个柠檬（黄色）和一个番茄（红色）。选择阈值，使得对应于番茄的区域必须与图像的其余部分分离。执行此任务的 Python 代码如图 10.24 所示，相应的输出如图 10.25 所示。

# 对图像的色调分量增加 120°
import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：生成测试图像
height, width, channel = 100, 100, 3
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255

im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))

img_test = cv2.hstack((im_red, im_green, im_blue))

# 步骤 2：将图像转换为 HSV 格式
img_hsv = cv2.cvtColor(img_test, cv2.COLOR_RGB2HSV)

# 步骤 3：提取 HSV 分量
img_h = img_hsv[:, :, 0]
img_s = img_hsv[:, :, 1]
img_v = img_hsv[:, :, 2]

img_h = np.add(img_h, 120)  # 步骤 4：对 'H' 分量增加 120 度
img_nhsv = cv2.merge([img_h, img_s, img_v])  # 步骤 5：合并 HSV 分量

# 步骤 6：将 HSV 格式转换为 RGB 格式
img_nrgb = cv2.cvtColor(img_nhsv, cv2.COLOR_HSV2RGB)

# 步骤 7：显示结果
plt.subplot(2, 1, 1)
plt.imshow(img_test)
plt.title('输入图像')
plt.xticks([])
plt.yticks([])
plt.subplot(2, 1, 2)
plt.imshow(img_nrgb)
plt.title('输出图像')
plt.xticks([])
plt.yticks([])
plt.tight_layout()

图 10.22 对图像色调分量增加 120° 的 Python 代码

图 10.23 图 10.22 所示 Python 代码的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_701_0.png)

## 红色区域的分割

```python
import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：以 BGR 格式读取彩色图像
img_bgr = cv2.imread('colour_testimage3.jpg')

# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)

# 步骤 3：转换为 HSV 格式
img_hsv = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2HSV)

# 步骤 4：定义边界值以突出红色
lower = np.array([0, 100, 100])
upper = np.array([20, 255, 255])

# 步骤 5：创建掩码
mask1 = cv2.inRange(img_hsv, lower, upper)

# 步骤 6：将掩码应用于图像
img_out = cv2.bitwise_and(img_bgr, img_bgr, mask=mask1)

# 步骤 7：显示结果
plt.subplot(1, 2, 1), plt.imshow(img_rgb), plt.title('输入图像'), plt.xticks([]), plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(cv2.cvtColor(img_out, cv2.COLOR_BGR2RGB)), plt.title('输出图像'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

**图 10.24** 用于分割测试图像中红色区域的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_702_0.png)

**图 10.25** 测试图像中红色区域的分割

## 推断

从图 10.25 可以得出以下推断：

- 输入图像中有四个柠檬（黄色）和一个位于中心的番茄（红色）。
- 通过正确设置阈值，生成了一个掩码。将生成的掩码应用于 HSV 格式的图像，以分割红色，即对应番茄的区域。

## 黄色区域的分割

```python
import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：以 BGR 格式读取彩色图像
img_bgr = cv2.imread('colour_testimage3.jpg')

# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)

# 步骤 3：转换为 HSV 格式
img_hsv = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2HSV)

# 步骤 4：定义边界值以突出黄色
lower = np.array([20, 100, 30])
upper = np.array([50, 255, 255])

# 步骤 5：创建掩码
mask1 = cv2.inRange(img_hsv, lower, upper)

# 步骤 6：将掩码应用于图像
img_out = cv2.bitwise_and(img_bgr, img_bgr, mask=mask1)

# 步骤 7：显示结果
plt.subplot(1, 2, 1), plt.imshow(img_rgb), plt.title('输入图像'), plt.xticks([]), plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(cv2.cvtColor(img_out, cv2.COLOR_BGR2RGB)), plt.title('输出图像'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

**图 10.26** 用于分割测试图像中黄色的 Python 代码

- 从结果（输出图像）中，可以观察到对应番茄（红色）的区域已从图像的其他区域中分离（分割）出来。
- 此示例可视为图像滤波（图像中特定颜色的滤波）。它也可以解释为基于图像颜色对图像中特定区域的分割。

####### 实验 10.10：在输入测试图像中分割黄色区域

本实验中考虑的测试图像与前一个实验中选择的测试图像相同。这里的目的是分割对应黄色（柠檬）的区域。执行此任务的 Python 代码如图 10.26 所示，相应的输出如图 10.27 所示。

## 推断

从本实验可以得出以下推断：

- 目标是分割输入测试图像中的黄色。
- 设置阈值，使得输出图像中仅分割出黄色区域。
- 从输出图像中，可以观察到输入图像中的黄色已从测试图像的其他区域中分割出来。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_704_0.png)

图 10.27 测试图像中黄色的分割

##### 10.2.4 L*a*b* 颜色空间

字母 L*、a* 和 b* 代表 CIELAB 颜色空间用于测量客观颜色和计算色差的三个值。在 L*a*b* 颜色空间中，“L*”代表从黑到白的明度，范围为 0–100，而“a*”和“b*”代表色度。“a*”值代表从红到绿的颜色。负轴为绿色，正轴为红色。“b*”值从黄到蓝。蓝色位于负侧，黄色位于正侧。L*a*b* 颜色空间是设备无关的。

###### 实验 10.11：RGB 到 L*a*b* 颜色空间的转换

本实验讨论将 RGB 彩色图像转换为 L*a*b* 颜色空间。将“L*”、“a*”和“b*”分量设置为零。将分量归零后，将图像转换回 RGB 空间并显示结果。执行问题陈述中所述任务的 Python 代码如图 10.28 所示，相应的输出如图 10.29 所示。

### 推断

从本实验可以得出以下推断：

- 输入图像是 RGB 图像。当“L*”分量设置为零时，输入图像中的白色斑块显示为黑色。
- 分量“a*”代表从绿到红，值范围为 –128 到 +127。将“a*”通道归零后，图像呈现绿色。
- 分量“b*”代表从蓝到黄，值范围为 –128 到 +127。将“b*”通道归零后，图像呈现蓝色。

###### 实验 10.12：在 L*a*b* 颜色空间中更改“b*”的符号

在本实验中，读取包含四个柠檬在白色背景上的测试图像。将图像转换为 L*a*b* 空间。在 L*a*b* 空间中，更改“b*”空间的符号，然后将图像转换回 RGB 图像。对观察到的图像进行评论。

```python
# RGB 到 L*a*b* 颜色空间操作
import cv2
import matplotlib.pyplot as plt

# 步骤 1：以 BGR 格式读取彩色图像
img_bgr = cv2.imread('colour_testimg4.jpg')

# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)

# 步骤 3：将 RGB 转换为 Lab 颜色空间
img_lab1 = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)
img_lab2 = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)
img_lab3 = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)

# 步骤 4：将 'L' 'a' 和 'b' 分量设置为零
img_lab1[:, :, 0] = 0
img_lab2[:, :, 1] = 0
img_lab3[:, :, 2] = 0

# 步骤 5：将图像转换回 RGB 空间
img_rgb1 = cv2.cvtColor(img_lab1, cv2.COLOR_LAB2RGB)
img_rgb2 = cv2.cvtColor(img_lab2, cv2.COLOR_LAB2RGB)
img_rgb3 = cv2.cvtColor(img_lab3, cv2.COLOR_LAB2RGB)

# 步骤 6：显示结果
plt.subplot(2, 2, 1), plt.imshow(img_rgb), plt.title('原始 RGB 图像')
plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 2), plt.imshow(img_rgb1)
plt.title('"L*" 分量设置为零'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 3), plt.imshow(img_rgb2), plt.xticks([]), plt.yticks([])
plt.title('"a*" 分量设置为零'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 2, 4), plt.imshow(img_rgb3), plt.title('"b*" 分量设置为零')
plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 10.28 将 RGB 转换为 L*a*b* 空间的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_705_0.png)

图 10.29 图 10.28 所示 Python 代码的结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_706_0.png)

**图 10.30** 问题陈述的框图

问题陈述以框图形式表示，如图 10.30 所示。从图 10.30 可以观察到，问题陈述的解决方案涉及以下步骤。

- **步骤 1：** 读取输入 RGB 图像。
- **步骤 2：** 将 RGB 图像转换为 $L^*a^*b^*$ 颜色空间。
- **步骤 3：** 反转颜色平面“$b^*$”的符号。
- **步骤 4：** 合并修改后的 $L^*a^*b^*$ 空间。
- **步骤 5：** 将修改后的 $L^*a^*b^*$ 空间转换为 RGB 以获得输出图像。

执行框图中所示任务的 Python 代码如图 10.31 所示，相应的输出如图 10.32 所示。

## 推断

从图 10.32 可以得出以下推断：

```python
import cv2
import matplotlib.pyplot as plt

# 步骤 1：以 BGR 格式读取彩色图像
img_bgr = cv2.imread('testimage_lemon.jpg')

# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)

# 步骤 3：在 LAB 颜色空间中处理
lab = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)
l, a, b = cv2.split(lab)

# 步骤 4：更改 'b' 平面的符号
b1 = -b
b1 = b1.astype('uint8')

# 步骤 5：合并 Lab 平面
modified_lab = cv2.merge([l, a, b1])

# 步骤 6：从 Lab 转换到 RGB 空间
modified_img = cv2.cvtColor(modified_lab, cv2.COLOR_LAB2RGB)

# 步骤 7：显示结果
plt.subplot(1, 2, 1), plt.imshow(img_rgb), plt.title('输入图像'), plt.xticks([]), plt.yticks([])
plt.subplot(1, 2, 2), plt.imshow(modified_img), plt.title('输出图像')
plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 10.31 在 L*a*b* 颜色空间中更改“b*”平面符号的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_707_0.png)

图 10.32 图 10.31 所示 Python 代码的结果

- 输入测试图像有四个柠檬，呈现黄色。
- 在 L*a*b* 空间中更改“b*”平面的符号后，黄色被修改为蓝色。

###### 实验 10.13：在 L*a*b* 颜色空间中更改颜色平面“a*”符号的影响

本实验的目的是说明在 L*a*b* 颜色空间中更改颜色平面“a*”符号的影响。为此，首先读取包含四个番茄的输入测试图像。将图像转换为 L*a*b* 颜色空间。然后反转颜色平面“a*”的符号。之后，修改后的 $L^*a^*b^*$ 色彩平面被合并，然后转换回 RGB 色彩平面。问题陈述的框图如图 10.33 所示。执行框图中所述任务的 Python 代码如图 10.34 所示，相应的输出如图 10.35 所示。

## 推论

从这个实验中，可以得出以下推论：

- 输入测试图像在白色背景上有四个西红柿。西红柿的颜色是“红色”的。
- 在 $L^*a^*b^*$ 色彩空间中改变“$a^*$”平面的符号后，“红色”变成了“绿色”。在输出图像中，可以观察到红色向绿色的过渡。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_708_0.png)

图 10.33 分析在 $L^*a^*b^*$ 空间中改变平面“$a^*$”符号影响的框图

```python
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the colour image in BGR format
img_bgr=cv2.imread('testimage_tomato.jpg')
#Step 2: Converting BGR to RGB format
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
#Step 3: Processing in LAB colour space
lab = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)
l, a, b = cv2.split(lab)
#Step 4: Changing the sign of 'b' plane
a1=-a
a1=a1.astype('uint8')
#Step 5: Merging of Lab plane
modified_lab = cv2.merge([l, a1, b])
#Step 6: Conversion from Lab to RGB space
modified_img = cv2.cvtColor(modified_lab, cv2.COLOR_LAB2RGB)
#Step 7: Displaying the result
plt.subplot(1,2,1),plt.imshow(img_rgb),plt.title('Input image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),plt.imshow(modified_img),plt.title('Output image')
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

图 10.34 分析在 L*a*b* 色彩空间中改变平面“a*”符号影响的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_709_0.png)

图 10.35 图 10.34 所示 Python 代码的结果

###### 实验 10.14：在 L*a*b* 色彩空间中反转色彩平面“L*”的影响

本实验的目标是观察在 L*a*b* 色彩空间中反转平面“L*”的影响。为此，首先读取输入测试图像，然后将其转换为 L*a*b* 色彩空间。转换后，从平面“L*”的每个值中减去 255。执行此操作后，将修改后的“L*”与原始的“a*”和“b*”平面合并。最后，执行从 L*a*b* 到 RGB 的色彩空间转换以获得输出图像。描述问题陈述的框图如图 10.36 所示。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_710_0.png)

图 10.36 描述问题陈述的框图

执行框图中所示任务的 Python 代码如图 10.37 所示，相应的输出如图 10.38 所示。

## 推论

从这个实验中可以得出以下推论：

- 输入测试图像显示一个盘子，上面有面包、三明治和小吃。
- 输入图像中的白色在输出图像中显示为黑色。如果从“L*”平面的每个值中减去 255，则会发生灰度级反转。

##### 10.2.5 YCbCr 色彩空间

在 YCbCr 色彩空间中，“Y”代表亮度通道，而“Cb”和“Cr”代表色度通道。人眼对色度变化不太敏感。从人类感知的角度来看，亮度通道（Y）携带了大部分信息。YCbCr 色彩空间在 JPEG 标准的开发中被广泛使用。“RGB”和“YCbCr”色彩空间之间的关系由以下公式给出

$$Y = 16 + \frac{65.738R}{256} + \frac{129.057G}{256} + \frac{25.064B}{256}$$ (10.9)

$$Cb = 128 - \frac{37.945R}{256} - \frac{74.494G}{256} + \frac{112.439B}{256}$$ (10.10)

$$Cr = 128 + \frac{112.439R}{256} - \frac{94.1544G}{256} - \frac{18.285B}{256}$$

```python
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the colour image in BGR format
img_bgr=cv2.imread('testimage2.jpg')
#Step 2: Converting BGR to RGB format
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
#Step 3: Processing in LAB colour space
lab = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)
l, a, b = cv2.split(lab)
#Step 4: Inversion of 'L' plane
l1=255-l
l1=l1.astype('uint8')
#Step 5: Merging of Lab plane
modified_lab = cv2.merge([l1, a, b])
#Step 6: Conversion from Lab to RGB space
modified_img = cv2.cvtColor(modified_lab, cv2.COLOR_LAB2RGB)
#Step 7: Displaying the result
plt.subplot(1,2,1),plt.imshow(img_rgb),plt.title('Input image'),plt.xticks([]),plt.yticks([])
plt.subplot(1,2,2),plt.imshow(modified_img),plt.title('Output image')
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

**图 10.37** 分析在 L*a*b* 色彩空间中反转“L*”平面影响的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_711_0.png)

**图 10.38** 图 10.37 所示 Python 代码的结果

###### 实验 10.15：YCbCr 色彩空间的转换

本实验的目标是转换 YCbCr 格式的彩色图像，然后显示彩色图像的“Y”、“Cr”和“Cb”分量。读取彩色图像并将其转换为 YCbCr 格式，然后显示图像的亮度和色度分量的 Python 代码如图 10.39 所示，相应的输出如图 10.40 所示。

## 推论

从图 10.40 可以得出以下推论：

- 输入图像是“蝴蝶图像”。黑色蝴蝶的翅膀上有红色和白色的斑点。

```python
import cv2
import matplotlib.pyplot as plt
#Step 1: Reading the colour image in BGR format
img_bgr=cv2.imread('colourimg1.jpg')
#Step 2: Converting BGR to RGB format
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
#Step 3: Converting the image to YCbCr format
img_ycbcr=cv2.cvtColor(img_bgr, cv2.COLOR_BGR2YCR_CB)
#Step 4: Displaying the results
fig = plt.figure(figsize=(8,4)),plt.subplot(1,4,1),plt.imshow(img_rgb),plt.title('RGB image'),
plt.xticks([]),plt.yticks([]),plt.subplot(1,4,2),plt.imshow(img_ycbcr[:,:,0]),
plt.title('Luminance (Y) component'),plt.xticks([]),plt.yticks([]),plt.subplot(1,4,3),
plt.imshow(img_ycbcr[:,:,1]),plt.title('Cr component'),plt.xticks([]),plt.yticks([]),
plt.subplot(1,4,4),plt.imshow(img_ycbcr[:,:,2]),plt.title('Cb component'),plt.xticks([]),
plt.yticks([]),plt.tight_layout()
```

图 10.39 显示图像亮度和色度分量的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_712_0.png)

图 10.40 输入图像的亮度和色度分量

![](img/f88e6a966edb922bd0b2ae87662c6c4b_713_0.png)

图 10.41 问题陈述的框图表示

- 亮度分量类似于输入图像。它携带了输入图像的大部分信息。
- “Cr”分量在输入图像具有红色分量的地方显示亮斑。
- “Cb”分量代表输入图像的另一种色度信息。

###### 实验 10.16：亮度和色度分量的影响

本实验的目标是理解亮度和色度分量的影响。首先读取输入图像。然后将其转换为 YCbCr 格式。现在进行四种不同的组合：(1) 仅组合“Cb 和 Cr”，(2) 仅组合“Y 和 Cr”，(3) 仅组合“Y 和 Cb”，以及 (4) 组合“Y、Cb 和 Cr”以获得四种不同的组合。这些组合之后，将图像转换为 RGB 格式并显示结果。问题陈述的框图表示如图 10.41 所示。执行框图中所述任务的 Python 代码如图 10.42 所示，相应的输出如图 10.43 所示。

## 推论

从图 10.43 可以得出以下推论：

- 输入图像是一个黑色蝴蝶图像，翅膀上有红色和白色的斑点。
- “OI”代表输出图像。仅使用色度分量“Cb 和 Cr”获得的输出图像不再类似于输入图像。这

import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：读取 BGR 格式的彩色图像
img_bgr = cv2.imread('colourimg1.jpg')

# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)

# 步骤 3：将图像转换为 YCbCr 格式
img_ycbcr = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2YCR_CB)
img_y = img_ycbcr[:, :, 0]
img_cb = img_ycbcr[:, :, 1]
img_cr = img_ycbcr[:, :, 2]

zeros = np.zeros_like(img_cb)
img_only_crcb = cv2.merge((zeros, img_cb, img_cr))
img_only_ycr = cv2.merge((img_y, zeros, img_cr))
img_only_ycb = cv2.merge((img_y, img_cb, zeros))
img_all = cv2.merge((img_y, img_cb, img_cr))

img_out1 = cv2.cvtColor(img_only_crcb, cv2.COLOR_YCR_CB2RGB)
img_out2 = cv2.cvtColor(img_only_ycr, cv2.COLOR_YCR_CB2RGB)
img_out3 = cv2.cvtColor(img_only_ycb, cv2.COLOR_YCR_CB2RGB)
img_out4 = cv2.cvtColor(img_all, cv2.COLOR_YCR_CB2RGB)

plt.figure(figsize=(10, 8))
plt.subplot(1, 5, 1)
plt.imshow(img_rgb)
plt.title('输入图像')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 5, 2)
plt.imshow(img_out1)
plt.title('输出图像：组合 Cr 和 Cb')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 5, 3)
plt.imshow(img_out2)
plt.title('输出图像：组合 Y 和 Cr')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 5, 4)
plt.imshow(img_out3)
plt.title('输出图像：组合 Y 和 Cb')
plt.xticks([])
plt.yticks([])

plt.subplot(1, 5, 5)
plt.imshow(img_out4)
plt.title('输出图像：组合 Y、Cr 和 Cb')
plt.xticks([])
plt.yticks([])

plt.tight_layout()

**图 10.42** 分析亮度和色度分量影响的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_714_0.png)

**图 10.43** 图 10.42 所示 Python 代码的运行结果

说明了人眼对亮度信息比对色度信息更敏感这一事实。

- 使用“Y 和 Cr”获得的输出图像类似于具有青色背景的输入图像。
- 使用“Y 和 Cb”获得的输出图像类似于具有黄色背景的输入图像。
- 使用“Y、Cr 和 Cb”获得的输出图像与输入图像完全相同。

#### 10.3 彩色图像的直方图

直方图是灰度级与该灰度级出现频率的关系图。彩色图像有三个平面，即红色、绿色和蓝色。彩色图像的直方图分别计算红色平面、绿色平面和蓝色平面的直方图。

##### 实验 10.17：彩色图像的直方图

在本实验中，首先使用库“cv2”读取彩色图像，然后通过分别获取红色、绿色和蓝色平面的直方图来计算彩色图像的直方图。执行此任务的 Python 代码如图 10.44 所示，相应的输出如图 10.45 所示。

```python
# 彩色图像的直方图
import cv2
from matplotlib import pyplot as plt

# 步骤 1：读取彩色图像
img = cv2.imread('testcolourimg1.jpg')

# 步骤 2：计算图像的直方图
color = ('b', 'g', 'r')
plt.figure(figsize=(5, 4))
plt.subplot(2, 1, 1)
plt.imshow(img)
plt.xticks([])
plt.yticks([])
plt.title('输入图像')

for i, col in enumerate(color):
    histr = cv2.calcHist([img], [i], None, [256], [0, 256])
    plt.subplot(2, 1, 2)
    plt.plot(histr, color=col)
    plt.xlim([0, 256])
    plt.xlabel('灰度级')
    plt.ylabel('出现频率')
    plt.title('直方图')

plt.tight_layout()
```
图 10.44 计算彩色图像直方图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_715_0.png)

图 10.45 彩色图像的直方图

### 推论

- 彩色图像有三个平面，即红色、绿色和蓝色；计算这三个平面的直方图并一起显示，即可得到彩色图像的直方图。

##### 实验 10.18：红色图像的直方图

读取一张完全红色的彩色图像。提取输入图像的红色、绿色和蓝色平面。绘制这三个平面的直方图，并对观察到的输出进行评论。执行上述任务的 Python 代码如图 10.46 所示，相应的输出如图 10.47 所示。

### 推论

- 从图 10.47 可以观察到，蓝色和绿色平面出现灰度级 0，而红色平面出现灰度级 255，这意味着输入测试图像是纯红色图像。

##### 实验 10.19：白色图像的直方图

在本实验中，不读取纯红色图像，而是读取一张纯白色图像，提取白色图像的三个颜色平面，并绘制三个颜色平面的直方图。Python 代码及其相应结果分别如图 10.48 和图 10.49 所示。

从图 10.49 可以观察到，蓝色、绿色和红色三种颜色在白色图像中出现的比例相等。这是因为灰度级 255 是红色、绿色和蓝色三个平面的最大值，这在图 10.49 中可以观察到。这意味着白色由等比例的红色、绿色和蓝色组成。

```python
import matplotlib.pyplot as plt
import numpy as np

# 读取输入的 RGB 图像
im = np.zeros([128, 128, 3], 'uint8')
im[:, :, 0] = 255 * np.ones([128, 128])
im[:, :, 1] = np.zeros([128, 128])
im[:, :, 2] = np.zeros([128, 128])

# 提取三个颜色平面
red_plane = im[:, :, 0]
green_plane = im[:, :, 1]
blue_plane = im[:, :, 2]

plt.figure(figsize=(10, 8))
plt.subplot(2, 2, 1)
plt.imshow(im)
plt.title('红色图像')
plt.xticks([])
plt.yticks([])

# 绘制三个颜色平面的直方图
plt.subplot(2, 2, 2)
plt.hist(red_plane.ravel(), bins=256, range=[0, 255], color='red')
plt.title('红色平面的直方图')
plt.xlabel('灰度级')
plt.ylabel('出现频率')

plt.subplot(2, 2, 3)
plt.hist(green_plane.ravel(), bins=256, range=[0, 255], color='green')
plt.title('绿色平面的直方图')
plt.xlabel('灰度级')
plt.ylabel('出现频率')

plt.subplot(2, 2, 4)
plt.hist(blue_plane.ravel(), bins=256, range=[0, 255], color='blue')
plt.title('蓝色平面的直方图')
plt.xlabel('灰度级')
plt.ylabel('出现频率')

plt.tight_layout()
```
图 10.46 获取红色、绿色和蓝色平面直方图的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_717_0.png)

图 10.47 仿真结果

```python
import matplotlib.pyplot as plt
import numpy as np

# 读取输入的 RGB 图像
im = np.zeros([128, 128, 3], 'uint8')
im[:, :, 0] = 255 * np.ones([128, 128])
im[:, :, 1] = 255 * np.ones([128, 128])
im[:, :, 2] = 255 * np.ones([128, 128])

# 提取三个颜色平面
red_plane = im[:, :, 0]
green_plane = im[:, :, 1]
blue_plane = im[:, :, 2]

plt.figure(figsize=(10, 8))
plt.subplot(2, 2, 1)
plt.imshow(im)
plt.title('白色图像')
plt.xticks([])
plt.yticks([])

# 绘制三个颜色平面的直方图
plt.subplot(2, 2, 2)
plt.hist(red_plane.ravel(), bins=256, range=[0, 255], color='red')
plt.title('红色平面的直方图')
plt.xlabel('灰度级')
plt.ylabel('出现频率')

plt.subplot(2, 2, 3)
plt.hist(green_plane.ravel(), bins=256, range=[0, 255], color='green')
plt.title('绿色平面的直方图')
plt.xlabel('灰度级')
plt.ylabel('出现频率')

plt.subplot(2, 2, 4)
plt.hist(blue_plane.ravel(), bins=256, range=[0, 255], color='blue')
plt.title('蓝色平面的直方图')
plt.xlabel('灰度级')
plt.ylabel('出现频率')

plt.tight_layout()
```
图 10.48 纯白色图像三个颜色平面的直方图

![](img/f88e6a966edb922bd0b2ae87662c6c4b_718_0.png)

#### 10.4 彩色图像的直方图均衡化

直方图均衡化采用一种单调、非线性的映射，重新分配输入图像中像素的强度值，使得输出图像包含均匀分布的强度。直方图均衡化用于提高图像的对比度。本节讨论两种不同方法的彩色图像直方图均衡化。第一种方法是在 RGB 图像中分别对红色、绿色和蓝色通道应用直方图均衡化。第二种方法是将 RGB 图像转换到 HSV 颜色空间，在“V”平面上执行直方图均衡化，然后再将图像转换回 RGB 空间。

##### 实验 10.20：RGB 平面的直方图均衡化

在此方法中，读取输入彩色图像，并通过对蓝色、绿色和红色通道应用直方图均衡化来执行直方图均衡化分别进行。图10.50展示了通过分别对蓝色、绿色和红色通道应用直方图均衡化函数，对给定彩色图像执行直方图均衡化的Python代码，相应的输出结果如图10.51所示。

## 推论

- 从图10.50可以观察到，彩色图像的直方图均衡化遵循四个步骤。这些步骤是：
- 步骤1：读取输入彩色图像。
- 步骤2：分别对蓝色、绿色和红色通道应用直方图均衡化。`CV`库中内置的`equalizeHist`函数执行此任务。
- 步骤3：使用`numpy`库中内置的`stack`函数将直方图均衡化后的通道拼接在一起，以组合通道。
- 步骤4：处理显示输入图像和直方图均衡化后的图像。
- 从图10.51可以推断，在直方图均衡化后的图像中，男孩的手和耳朵清晰可见。

##### 实验10.21：通过将BGR转换为HSV平面进行直方图均衡化

通过将BGR图像转换为HSV图像，然后在HSV平面执行直方图均衡化，实现彩色图像的直方图均衡化。执行直方图均衡化后，将图像转换回RGB。图10.52展示了通过将BGR转换为HSV并在HSV格式下执行均衡化的Python代码，相应的输出结果如图10.53所示。

```python
import cv2
from matplotlib import pyplot as plt
import numpy as np
#Step 1: Reading the colour image
img = cv2.imread('testimage_colour.jpg')
#Step 2: Apply histogram equalisation to the three channels
colorimage_b = cv2.equalizeHist(img[:,:,0])
colorimage_g = cv2.equalizeHist(img[:,:,1])
colorimage_r = cv2.equalizeHist(img[:,:,2])
#Step 3: Combine the histogram equalised channels
colorimage_enh = np.stack((colorimage_b,colorimage_g,colorimage_r), axis=2)
#Step 4: Displaying the results
plt.subplot(1,2,1),plt.imshow(img),plt.title('Input image'),plt.xticks([]),
plt.yticks([]),plt.subplot(1,2,2),plt.imshow(colorimage_enh),
plt.title('Histogram equalized image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图10.50 执行彩色图像直方图均衡化的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_720_0.png)

图10.51 彩色图像直方图均衡化的结果

```python
import cv2
from matplotlib import pyplot as plt
#Step 1: Reading the colour image
img = cv2.imread('testimage_colour.jpg')
#Step 2: Convertig BGR to HSV format
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
#Step 3: Performing histogram equalisation in HSV
img_hsv[:, :, 2] = cv2.equalizeHist(img_hsv[:, :, 2])
#Step 4: Converting the image back to RGB format
img_eql= cv2.cvtColor(img_hsv, cv2.COLOR_HSV2RGB)
#Step 5: Displaying the results
plt.subplot(1,2,1),plt.imshow(img),plt.title('Input image'),plt.xticks([]),plt.yticks([]),
plt.subplot(1,2,2),plt.imshow(img_eql),plt.title('Histogram equalized image'),
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

图10.52 在HSV格式下执行直方图均衡化的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_720_1.png)

图10.53 图10.52所示Python代码的结果

## 推论

- 从图10.53可以观察到，直方图均衡化后的图像比输入图像具有更好的视觉质量。

#### 10.5 CLAHE应用于彩色图像

对比度增强技术旨在提高图像的视觉质量，以便为不同的图像处理任务提供更好的细节。直方图均衡化是一种广泛采用的增强图像对比度的技术。直方图均衡化的目标是分布图像中的强度值，使得低对比度区域能够获得更高的对比度。对比度受限自适应直方图均衡化（CLAHE）是一种局部直方图均衡化方法。CLAHE的性能取决于两个参数，即分块数量和裁剪限制。正确选择这两个参数可确保应用CLAHE后获得更好的视觉质量。本节讨论将CLAHE算法应用于彩色图像，其中输入彩色图像被转换为HSV格式，并将CLAHE应用于“V”平面。增强“V”平面的对比度后，图像再次转换回RGB平面以进行可视化。

##### 实验10.22：使用CLAHE增强彩色图像

在本实验中，读取输入彩色图像，然后将其转换为HSV色彩空间。转换后，对“V”通道应用对比度受限自适应直方图均衡化（CLAHE）。然后，将图像转换回RGB以进行显示。执行上述任务的Python代码如图10.54所示，相应的输出结果如图10.55所示。

### 推论

- 从图10.55可以看出，使用CLAHE算法处理后的图像视觉质量优于输入图像。
- 输入图像中桌子上的“笔记本电脑”是模糊的，但在处理后的图像中清晰可见。

```python
import cv2
from matplotlib import pyplot as plt
#Step 1: Reading the colour image
img = cv2.imread('testimg3.jpg')
#Step 2: Converting the image to HSV format
HSV = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
#Step 3: Applying CLAHE to 'V' plane
clahe = cv2.createCLAHE(clipLimit=10,tileGridSize=(4,4))
HSV[:,:,2] = clahe.apply(HSV[:,:,2])
#Step 4: Converting the image back to RGB
im_out = cv2.cvtColor(HSV, cv2.COLOR_HSV2RGB)
#Step 5: Displaying the results
plt.subplot(1,2,1),plt.imshow(img),plt.title('Input image'),plt.xticks([]),plt.yticks([]),
plt.subplot(1,2,2),plt.imshow(im_out),plt.title('CLAHE output image'),
plt.xticks([]),plt.yticks([]),plt.tight_layout()
```

**图10.54** 将CLAHE算法应用于彩色图像的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_722_0.png)

图10.55 将CLAHE算法应用于彩色图像的结果

#### 10.6 彩色图像的量化

量化是将一个大值集合映射到一个小值集合的过程。量化是一个非线性且不可逆的过程。量化大致可分为（1）标量量化和（2）向量量化。标量量化处理标量值的近似，而向量量化处理一组值的近似。

##### 实验10.23：彩色图像的量化

在本实验中，读取RGB图像，然后将其分为红色、绿色和蓝色平面。对单独的红色、绿色和蓝色平面应用标量量化。将量化后的彩色平面合并以获得量化后的彩色图像。描述问题陈述的框图如图10.56所示。执行彩色图像标量量化的Python代码如图10.57所示，相应的输出结果如图10.60所示。

### 推论

从图10.58可以得出以下推论：

- 通过改变比特率为1、2、4、6和8对输入图像进行量化。
- 当比特率为1时，重建图像的质量较差。
- 随着比特率的增加，重建或量化图像的质量提高。当比特率为8时，量化图像与输入图像相似。
- 为了获得更高质量的图像，比特率必须更高；随着比特率的增加，存储复杂度增加。应在存储空间和图像质量之间进行权衡。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_723_0.png)

**图10.56** 描述问题陈述的框图

```python
# Quantisation of colour image
import cv2
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Reading the colour image in BGR format
img_bgr=cv2.imread('colourtestingimg2.jpg')
#Step 2: Converting BGR to RGB format
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
plt.figure(figsize=(8,4)),plt.subplot(2,3,1),plt.imshow(img_rgb),plt.title('Input image'),
plt.xticks([]),plt.yticks([])
#Step 3: Separating the colour image into R, G and B planes
img1=img_rgb[:,:,0]
img2=img_rgb[:,:,1]
img3=img_rgb[:,:,2]
#Step 4: Function to perform quantisation
def imquant(img,b):
    dr = np.max(img) - np.min(img) #Dynamic range
    l = 2 ** b  #Reconstruction level
    q = dr / l  #Quantization step size
    q_im = np.floor(img/q)*q + (q/2)
    return(q_im.astype(np.uint8))
#Step 5: Applying quantisation to R, G, B plane
b=[1,2,4,6,8] #Number of bits used to represent pixel
for i in range(len(b)):
    imgq1=imquant(img1,b[i])
    imgq2=imquant(img2,b[i])
    imgq3=imquant(img3,b[i])
    #Step 6: Combining the quantised colour planes
    img_rec=cv2.merge([imgq1,imgq2,imgq3])
    plt.subplot(2,3,i+2),plt.imshow(img_rec),plt.title('Quantized image with b={}'.format(b[i]))
    plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图10.57 执行彩色图像量化的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_724_0.png)

图10.58 不同比特率下的输入和量化图像

#### 10.7 彩色图像滤波：中值滤波

数字图像在采集、存储、处理和传输过程中会受到噪声的污染。数字图像中的不同噪声类型包括加性高斯白噪声、乘性散斑噪声、脉冲噪声和周期性噪声。本节讨论如何最小化脉冲噪声对彩色图像的影响。脉冲噪声在图像中表现为孤立的亮像素或暗像素，这是由于传输过程中的随机比特错误造成的。中值滤波器能有效减轻椒盐噪声的影响。中值滤波器的原理是用像素邻域内灰度值的中值来替换该像素的灰度值。

##### 实验 10.24：彩色图像的中值滤波

本实验讨论彩色图像的中值滤波。读取一幅彩色图像，并向其添加椒盐噪声。将含噪图像通过一个中值滤波器，其核大小分别设置为 3、7、9 和 11。执行向彩色图像添加椒盐噪声并使用不同核大小的中值滤波器进行滤波任务的 Python 代码如图 10.59 所示，相应的输出结果如图 10.60 所示。

## 推论

- 从图 10.60 可以观察到，通过增大中值滤波器的核尺寸，可以最小化椒盐噪声的影响。
- 11 × 11 的核比 3 × 3 的核能更好地最小化椒盐噪声的影响。

```python
import cv2
from matplotlib import pyplot as plt
import random
import numpy as np
#Step 1: Reading the colour image
img = cv2.imread('testimage_cake.jpg')
#Step 2: Adding salt and pepper noise
prob=0.4
noisy_img = np.zeros(img.shape,np.uint8)
thres = 1 - prob
for i in range(img.shape[0]):
    for j in range(img.shape[1]):
        rdn = random.random()
        if rdn < prob:
            noisy_img[i][j] = 0
        elif rdn > thres:
            noisy_img[i][j] = 255
        else:
            noisy_img[i][j] = img[i][j]
plt.figure(figsize=(8,6)),plt.subplot(2,3,1),plt.imshow(img),plt.title('Input image')
plt.xticks([]),plt.yticks([]),plt.subplot(2,3,2),plt.imshow(noisy_img),
plt.xticks([]),plt.yticks([]),plt.title('Noisy image')
#Step 3: Applying median filter
kernel_size=[3,7,9,11]
for i in range(len(kernel_size)):
    medfilt_img=cv2.medianBlur(noisy_img,kernel_size[i])
    plt.subplot(2,3,i+3),plt.imshow(medfilt_img),plt.xticks([]),plt.yticks([])
    plt.title('MF with kernel size ={}'.format(kernel_size[i]))
plt.tight_layout()
```

图 10.59 用于去除彩色图像中椒盐噪声的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_727_0.png)

图 10.60 中值滤波器最小化彩色图像中椒盐噪声的效果

#### 10.8 伪彩色

通常，人眼无法区分图像中超过 50 个灰度级。在观察灰度图像时，细微的细节很容易丢失。为了增强灰度级的变化并使其更直观，灰度图像被伪彩色化，其中每个灰度级通过查找表映射到一个颜色级别。

##### 实验 10.25：二值图像到双色图像的转换

本实验讨论将输入的灰度图像转换为双色输出图像。为灰度图像中的强度级别选择的两种颜色 $C_1$ 和 $C_2$ 如图 10.61 所示。

在图 10.61 中，$x$ 轴代表输入图像的灰度级，$y$ 轴代表颜色。如果输入图像的灰度级在 0 到 $L_1$ 之间，则输出颜色为 $C_1$。如果输入灰度级超过 $L_1$，则输出颜色为 $C_2$。

为了验证这个概念，生成了棋盘格图案作为输入二值图像。棋盘格图案只使用两个灰度级，即 0 或 255。如果灰度级大于零，则输出颜色为红色；否则，输出颜色为绿色。执行此操作的 Python 代码如图 10.62 所示，相应的输出如图 10.63 所示。

### 推论

从图 10.63 可以得出以下推论：

- 输入图像是一个 256 × 256 的棋盘格图案，这是一个二值图像。
- 输入图像只使用两个灰度级，即 0 或 255。

10.8 伪彩色

711

图 10.61 使用强度切片进行伪彩色处理

![](img/f88e6a966edb922bd0b2ae87662c6c4b_728_0.png)

```python
import matplotlib.pyplot as plt
import numpy as np
#Step 1: Generate 256 x 256 checkerboard pattern
x, y = np.meshgrid(np.arange(256), np.arange(256))
img_chess = np.zeros((256, 256), dtype=np.uint8)
img_chess[(x // 32 + y // 32) % 2 == 0] = 1
m,n=img_chess.shape
#Step 2: Create a red, green and blue pattern
height, width, channel = 256, 256, 3
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255
im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))
#Step 3: Generate colour image template
img_color=np.zeros([256,256,3],dtype='uint8')
# Step 4: Obtaining the colour image based on intensity of input image
for i in range (m):
    for j in range(n):
        if img_chess[i,j]>0:
            img_color[i,j]=im_red[i,j]
        else:
            img_color[i,j]=im_green[i,j]
#Step 5: Displaying the results
plt.subplot(1,2,1),plt.imshow(img_chess,cmap='gray'),plt.title('Binary image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(img_color)
plt.title('Pseudo colour image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

图 10.62 基于强度切片执行伪彩色处理的 Python 代码

- 如果输入灰度级大于 0，则输出图像变为红色。如果输入灰度级为 0，则输出图像为绿色。
- 输出图像是输入二值图像的伪彩色版本。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_729_0.png)

图 10.63 灰度图像的伪彩色处理

任务：修改图 10.62 所示的代码，使得如果输入灰度级大于 0，则输出为绿色。另一方面，如果输入灰度级为零，则输出应为蓝色。

##### 实验 10.26：灰度图像的伪彩色处理

在本实验中，生成一个渐变测试图像。灰度级从黑色变化到白色。输入图像中存在三个灰度级：−1、0 和 1。如果灰度级为 −1，则替换为红色；如果灰度级为 0，则替换为绿色；如果灰度级为 1，则替换为蓝色。执行此操作的 Python 代码如图 10.64 所示，相应的输出如图 10.65 所示。

## 推论

从本实验可以得出以下推论：

- 输入图像有三个灰度级，分别呈现为黑色、灰色和白色。
- 对应于灰度图像，生成了一个彩色图像。
- 对于黑色，生成红色；对于灰色，生成绿色；对于白色，生成蓝色，从而得到伪彩色图像。

##### 实验 10.27：使用不同颜色映射对输入灰度图像进行伪彩色处理

Matplotlib 有许多内置的颜色映射，可用于获取伪彩色。OpenCV 定义了 12 种颜色映射，可应用于灰度图像。内置函数 `applyColorMap()` 可用于生成伪彩色图像。在本实验中，读取一幅灰度图像，然后尝试获取该灰度图像的不同颜色映射表示。执行此任务的 Python 代码如图 10.66 所示，相应的输出如图 10.67 所示。

```python
#Pseudo colouring of grayscale image
import numpy as np
import matplotlib.pyplot as plt
#Step 1: Generation of test image
img=np.zeros([3,3])
for i in range(0,3):
    for j in range(0,3):
        img[i,j]=j-1
m,n=img.shape
#Colour patern
height, width, channel = 3, 3, 3
red1, green1, blue1 = 255, 0, 0
red2, green2, blue2 = 0, 255, 0
red3, green3, blue3 = 0, 0, 255
im_red = np.full((height, width, channel), [red1, green1, blue1], dtype=('uint8'))
im_green = np.full((height, width, channel), [red2, green2, blue2], dtype=('uint8'))
im_blue = np.full((height, width, channel), [red3, green3, blue3], dtype=('uint8'))
#Step 3: Generate colour image template
img_color=np.zeros([3,3,3],dtype='uint8')
for i in range (m):
    for j in range(n):
        if img[i,j]<0:
            img_color[i,j]=im_red[i,j]
        elif img[i,j]==0:
            img_color[i,j]=im_green[i,j]
        else:
            img_color[i,j]=im_blue[i,j]
#Step 5: Displaying the results
plt.subplot(1,2,1),plt.imshow(img,cmap='gray'),plt.title('Grayscale image')
plt.xticks([]),plt.yticks([]),plt.subplot(1,2,2),plt.imshow(img_color)
plt.title('Pseudo colour image'),plt.xticks([]),plt.yticks([])
plt.tight_layout()
```

**图 10.64** 执行灰度图像伪彩色处理的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_730_0.png)

**图 10.65** 图 10.64 所示 Python 代码的运行结果

## 伪彩色处理

```python
import matplotlib.pyplot as plt
import cv2
# 步骤 1：读取图像
img_gray = cv2.imread('Clock.tiff', 0)
# 步骤 2：定义不同的颜色映射
colormap1 = cv2.COLORMAP_HOT
colormap2 = cv2.COLORMAP_HSV
colormap3 = cv2.COLORMAP_JET
# 步骤 3：不同的伪彩色表示
img_color1 = cv2.applyColorMap(img_gray, colormap1)
img_color2 = cv2.applyColorMap(img_gray, colormap2)
img_color3 = cv2.applyColorMap(img_gray, colormap3)
# 步骤 4：显示结果
plt.figure(figsize=(8, 6)), plt.subplot(1, 4, 1), plt.imshow(img_gray, cmap='gray'),
plt.title('灰度图像'), plt.xticks([]), plt.yticks([]), plt.subplot(1, 4, 2),
plt.imshow(img_color1), plt.title('颜色映射 = HOT'), plt.xticks([]), plt.yticks([])
plt.subplot(1, 4, 3), plt.imshow(img_color2), plt.title('颜色映射 = HSV')
plt.xticks([]), plt.yticks([]), plt.subplot(1, 4, 4), plt.imshow(img_color3)
plt.title('颜色映射 = JET'), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 10.66 获取灰度图像伪彩色表示的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_731_0.png)

图 10.67 灰度图像的伪彩色处理

## 推断

- 不同的颜色映射为输入的灰度图像提供不同的颜色表示。

#### 10.9 彩色图像分割

图像分割的目标是将图像划分为若干同质区域，使得这些区域在颜色、强度、纹理等特征上具有语义意义。不同的图像分割技术包括阈值法、基于边缘的分割、基于区域的方法和基于聚类的方法。阈值分割适用于目标和背景占据不同灰度级范围的图像。本节讨论使用 k-means 聚类算法进行图像分割。聚类是一种无监督学习方法。聚类的目的是将数据点划分为若干类别。

##### 10.9.1 k-Means 聚类算法

k-means 聚类算法的步骤总结如下：

**步骤 1：** 初始化聚类数量“k”和中心点。
**步骤 2：** 对于图像的每个像素，使用公式计算中心点与图像每个像素之间的欧几里得距离“d”
$$d = p(x,y) - c_k$$
在上述表达式中，$p(x, y)$ 代表像素，$c_k$ 代表聚类中心。
**步骤 3：** 根据距离“d”将所有像素分配到最近的中心点。
**步骤 4：** 在所有像素分配完毕后，使用以下关系重新计算中心点的新位置
$$c_k = \frac{1}{k} \sum_{y \in c_k} \sum_{x \in c_k} p(x,y)$$
**步骤 5：** 重复该过程，直到满足容差或误差值。
**步骤 6：** 将聚类像素重塑为图像。

###### 实验 10.28：用于彩色图像分割的 k-Means 聚类算法

在本实验中，读取视网膜图像，然后将其通过 k-means 聚类算法。k-means 聚类算法是一种迭代算法。算法的终止条件可以固定为迭代次数，或者达到指定的精度。在本实验中，迭代次数指定为 100，精度指定为 0.85。聚类数量“k”分别取 2、3、4 和 5。执行使用 k-means 聚类进行图像分割任务的 Python 代码如图 10.68 所示，输出结果如图 10.69 所示。程序中使用的内置函数列于表 10.1。

## 推断

从图 10.69 可以观察到以下推断：

- 输入图像包含四个具有多种颜色的对象。
- 当 k = 1 时，k-means 聚类的输出使整个图像变为单一颜色。

```python
import cv2
import matplotlib.pyplot as plt
import numpy as np
# 步骤 1：读取 BGR 格式的彩色图像
img_bgr = cv2.imread('tools.jpg')
# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
plt.figure(figsize=(8, 4)), plt.subplot(2, 3, 1), plt.imshow(img_rgb),
plt.title('输入图像'), plt.xticks([]), plt.yticks([])
pixel_vals = img_rgb.reshape((-1, 3))
pixel_vals = np.float32(pixel_vals)
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 100, 0.85)
k = [1, 2, 4, 6, 8]
for i in range(len(k)):
    retval, labels, centers = cv2.kmeans(pixel_vals, k[i], None, criteria, 10,
    cv2.KMEANS_RANDOM_CENTERS)
    centers = np.uint8(centers)
    segmented_data = centers[labels.flatten()]
    segmented_image = segmented_data.reshape((img_rgb.shape))
    plt.subplot(2, 3, i + 2), plt.imshow(segmented_image)
    plt.title('k = {} 的分割结果'.format(k[i])), plt.xticks([]), plt.yticks([])
plt.tight_layout()
```

图 10.68 使用 k-means 聚类算法执行图像分割的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_733_0.png)

图 10.69 k-means 聚类算法的输入和结果

表 10.1 图像分割程序中使用的内置函数

| 序号 | 内置函数 | 库 | 用途 |
| :--- | :--- | :--- | :--- |
| 1 | K-means | CV2 | 对输入数据执行 k-means 聚类 |
| 2 | float32 | Numpy | 将数据类型转换为浮点数 |
| 3 | uint8 | Numpy | 将数据类型转换为无符号整数“8”位 |
| 4 | Reshape | Numpy | 更改数组的形状 |

- 当 k = 2 时，输入图像被分割为两类（即前景对象和背景空白）。
- 当 k = 4 时，输出图像包含四种颜色，它开始区分单个对象。
- 当 k = 6 和 8 时，k-means 聚类算法保留了对象中存在的所有颜色。

**任务：** 通过修改以下参数重复上述实验。迭代次数固定为 100，精度固定为 0.95。聚类数量“k”固定为“8”。

#### 10.10 使用 PCA 进行彩色图像压缩

PCA 代表主成分分析。PCA 广泛用于降维。PCA 在一个新的坐标系中表示数据，其中基向量遵循数据中方差最大的模式。使用 PCA 进行图像压缩的步骤以框图形式表示，如图 10.70 所示。

图 10.70 所示的基于 PCA 的彩色图像压缩步骤总结如下：

**步骤 1：** 首先提取 RGB 图像的三个分量。
**步骤 2：** 对于每个通道，首先保留“n”个主成分。
**步骤 3：** 正向变换将图像矩阵投影到主成分上。
**步骤 4：** 逆变换用于仅使用“n”个主成分重建图像。

##### 实验 10.29：基于 PCA 的彩色图像压缩

本实验的目标是使用 PCA 压缩输入的彩色图像。首先，将 BGR 格式的彩色图像转换为 RGB 格式。然后对红色、绿色和蓝色分量应用 PCA 以压缩图像。之后，使用修改后的红色、绿色和蓝色分量重建图像。执行此任务的 Python 代码如图 10.71 所示，相应的输出如图 10.72 所示。

程序中使用的内置函数及其用途总结在表 10.2 中。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_735_0.png)

**图 10.70** 基于 PCA 的彩色图像压缩框图

## 推断

从图 10.72 可以得出以下推断：

- 术语“RI”代表重建图像。
- 当主成分数量为 10 时，重建图像是输入图像的失真版本。
- 随着主成分数量的增加，重建图像与输入图像越来越相似。

### 练习

1. 读取一张彩色图像，并将彩色图像转换为灰度图像。从灰度图像获取二值图像。显示输入的彩色图像、转换后的灰度图像和二值图像。
2. 生成一个测试图像，该图像是黑色背景上的白色圆圈。图像大小为 256 × 256，圆圈半径为 40 个单位。现在，创建一个伪彩色图像，使得圆圈为红色，背景为蓝色。

import cv2
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA
import numpy as np

# 步骤 1：读取 BGR 格式的彩色图像
img_bgr = cv2.imread('Rose.jpg')
# 步骤 2：将 BGR 转换为 RGB 格式
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
plt.figure(figsize=(10, 8)), plt.subplot(2, 3, 1), plt.imshow(img_rgb), plt.title('输入图像')
plt.xticks([]), plt.yticks([])
r, g, b = cv2.split(img_rgb)
r, g, b = r / 255, g / 255, b / 255
pca_components = [10, 50, 100, 200, 300]
for i in range(len(pca_components)):
    pca_r = PCA(pca_components[i])
    reduced_r = pca_r.fit_transform(r)
    pca_g = PCA(pca_components[i])
    reduced_g = pca_g.fit_transform(g)
    pca_b = PCA(pca_components[i])
    reduced_b = pca_b.fit_transform(b)
    recons_r = pca_r.inverse_transform(reduced_r)
    recons_g = pca_g.inverse_transform(reduced_g)
    recons_b = pca_b.inverse_transform(reduced_b)
    img_recons = cv2.merge((recons_r, recons_g, recons_b))
    plt.subplot(2, 3, i + 2), plt.imshow((img_recons * 255).astype(np.uint8))
    plt.title('R|PCA 成分数量 = {}'.format(pca_components[i]))
    plt.xticks([]), plt.yticks([])
plt.tight_layout()

图 10.71 使用 PCA 进行图像压缩的 Python 代码

3.  生成一个 256 × 256 的 RGB 测试图像，其中第一、第二、第三和第四象限分别为红色、绿色、蓝色和青色。现在将此测试 RGB 图像转换为 HSV 格式。转换后，将“H”分量、“S”分量和“V”分量设置为零。然后将 HSV 图像转换回 RGB 图像，并评论观察到的结果。

4.  测试图像中绿色区域的分割。测试图像有两个苹果（红色）、两个橙子（黄色）和一根黄瓜（绿色）。通过将图像转换到 HSV 空间并应用合适的阈值来分离绿色，从而分割测试图像中的绿色。

5.  观察将测试图像的色调分量增加 90° 的影响。测试图像包含红色、绿色和蓝色。每个大小为 100 × 100，水平拼接。测试图像被转换为 HSV 格式。转换后，仅将色调分量增加 90°。之后，新的色调、饱和度和明度分量将被合并。然后将其转换回 RGB 格式。显示输入（测试图像）和输出图像，并评论观察到的结果。

**图 10.72** 使用不同主成分的原始图像和重建图像

**表 10.2** 图 10.71 所示 Python 代码中使用的内置函数

| 序号 | 内置函数 | 库 | 用途 |
| :--- | :--- | :--- | :--- |
| 1 | PCA | Sklearn | 执行主成分分析。PCA 构建在 sklearn.decomposition 下 |
| 2 | Split | CV2 | 分割彩色图像的 RGB 平面 |
| 3 | Transform | Sklearn | 将图像投影到计算出的主成分基上 |

6.  观察将测试图像的色调分量增加 90° 的影响。测试图像包含红色、绿色和蓝色。每个大小为 100 × 100，水平拼接。测试图像被转换为 HSV 格式。转换后，仅将色调分量增加 60°。之后，新的色调、饱和度和明度分量被合并。然后将其转换回 RGB 格式。显示输入（测试图像）和输出图像，并评论观察到的结果。

7.  读取彩色图像，将其转换为 $L^*a^*b^*$ 格式。分离“$L^*$”、“$a^*$”、“$b^*$”分量。在不改变“$a^*$”和“$b^*$”分量值的情况下，将“$L^*$”分量的值强制设为零。然后将图像转换回 RGB 平面以获得输出图像。评论观察到的结果。

8.  对下面给出的八位灰度图像应用伪着色：

$$\begin{bmatrix} 252 & 185 & 101 & 35 \\ 212 & 132 & 112 & 114 \\ 54 & 60 & 142 & 151 \\ 32 & 52 & 134 & 201 \end{bmatrix}$$

使用四种颜色（即红色、绿色、蓝色和白色）的颜色图，按从最暗到最亮的强度顺序排列。假设灰度强度值线性映射到新颜色。

### 客观题

1.  如果执行以下 Python 代码，变量“im1”中将提取哪个平面？

```
import cv2
im = cv2.imread('testimg.jpg')
im1 = im[:, :, 2]
```

- (A) 红色平面
- (B) 绿色平面
- (C) 蓝色平面
- (D) 红色或绿色平面

2.  如果执行以下 Python 代码，哪个颜色平面将被设置为零？

```
import cv2
img = cv2.imread('testimg.jpg')
img[:, :, 0] = 0
```

- (A) 红色平面
- (B) 蓝色平面
- (C) 绿色平面
- (D) 没有平面被设置为零

3.  如果执行以下 Python 代码，哪个颜色平面将被设置为零？

```
import cv2
img = cv2.imread('testimg.jpg')
img1 = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
img1[:, :, 0] = 0
```

- (A) 红色平面
- (B) 蓝色平面
- (C) 绿色平面
- (D) 没有平面被设置为零

4.  如果执行以下 Python 代码，图像（test_image）的颜色将是什么？

```
import numpy as np
height, width, channel = 256, 256, 3
test_image = np.full((height, width, channel), [0, 0, 255], dtype=('uint8'))
```

- (A) 红色
- (B) 绿色
- (C) 蓝色
- (D) 紫色

5.  如果执行以下 Python 代码，图像（test_image）的颜色将是什么？

```
import numpy as np
height, width, channel = 256, 256, 3
test_image = np.full((height, width, channel), [0, 255, 255], dtype=('uint8'))
```

- (A) 红色
- (B) 绿色
- (C) 蓝色
- (D) 青色

6.  如果执行以下 Python 代码，图像（test_image）的颜色将是什么？

```
import numpy as np
height, width, channel = 256, 256, 3
test_image = np.full((height, width, channel), [255, 255, 255], dtype=('uint8'))
```

- (A) 白色
- (B) 红色
- (C) 绿色
- (D) 蓝色

7.  如果执行以下 Python 代码，变量“img”中的图像性质将是什么？

```
import cv2
import matplotlib.pyplot as plt
import numpy as np

# 步骤 1：读取 BGR 格式的彩色图像
img_bgr = cv2.imread('testimg.jpg')
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)
row, col = img_bgr.shape[0:2]
img = np.zeros([row, col])
for i in range(row):
    for j in range(col):
        img[i, j] = sum(img_bgr[i, j]) * 0.33
```

- (A) 对比度增强的 RGB 图像
- (B) 红色通道过滤的 RGB 图像
- (C) 灰度图像
- (D) 蓝色通道过滤的 RGB 图像

8.  如果添加等比例的红色、绿色和蓝色，结果图像的颜色将是什么？

- (A) 黄色
- (B) 青色
- (C) 品红色
- (D) 白色

9.  考虑一个显示设备，其红色、绿色和蓝色通道的最大强度分别为 100、200 和 200。该设备的白色强度为

- (A) 100
- (B) 200
- (C) 400
- (D) 500

10.  减色模型的一个例子是

- (A) RGB 颜色模型
- (B) CMY 颜色模型
- (C) HSV 颜色模型
- (D) YCbCr 颜色模型

11.  计算机显示器使用的颜色模型是

- (A) RGB 颜色模型
- (B) CMY 颜色模型
- (C) HSV 颜色模型
- (D) YCbCr 颜色模型

12.  匹配以下内容

| 颜色模型 | 适用场景 |
| :--- | :--- |
| (i) RGB | (P) 人类视觉系统 |
| (ii) CMYK | (Q) 计算机显示 |
| (iii) HSV | (R) 打印机 |

- (A) (i)-(P), (ii)-Q, (iii)-(R)
- (B) (i)-(Q), (ii)-(R), (iii)-(P)
- (C) (i)-(R), (ii)-Q, (iii)-(P)
- (D) (i)-(R), (ii)-(P), (iii)-(Q)

13.  通过将 HSV 颜色模型的色调分量增加 30°，红色变为

- (A) 蓝色
- (B) 绿色
- (C) 青色
- (D) 品红色

14.  陈述 1：视杆细胞负责色觉。
陈述 2：视锥细胞负责色觉。

- (A) 陈述 1 和 2 都是错误的
- (B) 陈述 1 是正确的，陈述 2 是错误的
- (C) 陈述 1 是错误的，陈述 2 是正确的
- (D) 陈述 1 和 2 都是正确的

15.  在 HSV 颜色空间中，原色被分隔开

- (A) 45°
- (B) 60°
- (C) 90°
- (D) 120°

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 答案 | A | B | A | C | D | A | C | D | D | B |
| 题号 | 11 | 12 | 13 | 14 | 15 | | | | | |
| 答案 | A | B | B | C | D | | | | | |

### 实验前问题答案

1.  在 RGB 颜色模型中，颜色是通过将不同量的红光、绿光和蓝光相加而产生的。因此，RGB 颜色模型被认为是一种加色模型。RGB 颜色模型用于计算机显示器。

2. 在CMYK色彩模型中，用于形成图像的颜料会吸收或减去白光中的部分颜色；剩余的颜色进入人眼形成图像，因此CMYK色彩模型被视为一种减色模型。CMYK色彩模型应用于打印机。

3. 人眼中有两种感光细胞，即视杆细胞和视锥细胞。视锥细胞负责色彩视觉，这被称为明视觉。

4. RGB色彩模型与CMYK色彩模型之间的有效差异如下表所示：

| 序号 | RGB色彩模型 | CMYK色彩模型 |
| :--- | :--- | :--- |
| 1 | 加色模型 | 减色模型 |
| 2 | 该模型使用光来显示颜色 | 该模型使用墨水来显示颜色 |
| 3 | RGB色彩模型用于计算机显示器 | CMYK色彩模型用于打印机 |
| 4 | 颜色由透射光产生 | 颜色由反射光产生 |
| 5 | 红 + 绿 + 蓝 = 白 | 青 + 品红 + 黄 = 黑 |

5. 在HSV色彩模型中，“H”代表“色相”，“S”代表“饱和度”，“V”代表“明度”。色相是色轮上从0°到360°的一个度数。饱和度是一个百分比值。0%代表灰色阴影，100%代表纯色。明度以百分比表示。0%表示黑色，100%表示白色。

6. 当将色彩平面“a*”更改为“−a*”时，红色会转换为绿色，反之亦然。

7. 当将色彩平面“b*”更改为“−b*”时，蓝色会转换为黄色，反之亦然。

8. 计算主成分涉及以下步骤：步骤1：计算协方差矩阵；步骤2：计算协方差矩阵的特征值和特征向量。协方差矩阵的特征向量即为主成分。

9. 所需主成分的数量取决于输入图像的性质。不同的图像可以使用相同的主成分以不同的伪影水平进行压缩。主成分的数量取决于图像中被考虑在内的总方差。

10. k-means算法的优点是

- (a) 简单性：该算法从一组随机选择的初始中心开始；反复将每个输入点分配给其最近的中心，然后根据点分配重新计算中心。
- (b) 可扩展性：由于其迭代特性，将k-means扩展到海量数据很简单。

k-means聚类算法的缺点是

- (a) 聚类数量的选择：在k-means聚类中，选择最优的聚类数量（k）具有挑战性。
- (b) k-means聚类对数值数据效果良好，但无法处理分类数据。分类数据没有距离或相似性的自然概念。

### 参考文献

1. Stephen J. Sangwine, Robin E.N. Horne, “The Colour Image Processing Handbook”, Springer, 2012.
2. Rastislav Luckac and Konstantinos N. Plataniotis, “Color Image Processing: Methods and Applications”, CRC Press, 2006.
3. Konstantinos N. Plataniotis, Anastasios N. Venetsanopoulos, “Color Image Processing and Applications”, Springer, 2000.
4. Rangaraj M. Rangayyan, “Color Image Processing with Biomedical Applications”, SPIE Press, 2011.
5. Alan C. Bovik, “Handbook of Image and Video Processing”, Academic Press, 2000.

## 第11章
使用机器学习和深度学习进行图像分析

### 学习目标

学习本章后，读者应能够

- 了解不同类型的学习，如监督学习、无监督学习和强化学习。
- 理解机器学习算法（如线性回归、逻辑回归、支持向量机、决策树、k近邻分类器和朴素贝叶斯分类器）的原理和应用。
- 理解卷积神经网络和循环神经网络不同层的功能。
- 使用性能度量比较不同的机器学习和深度学习技术。

### 本章路线图

本章讨论的概念以路线图形式说明，如图11.1所示。

### 实验前问题

1. 什么是前馈神经网络？
2. 什么是激活函数？它在神经网络中有什么帮助？
3. 什么是损失函数？它在创建神经网络模型中的作用是什么？
4. 什么是反向传播？
5. 什么是VGG16？
6. 在训练模型时，发现数据不足。请列举三种数据增强技术以克服数据短缺问题。假设数据为图像。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-96-6382-8_11。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_745_0.png)

图11.1 本章路线图

7. 什么是偏差-方差权衡？
8. 就神经网络而言，什么是“丢弃”？提及在神经网络中使用“丢弃”现象的优点。
9. 提及卷积神经网络（CNN）中的三个主要层。同时提及每层的应用。
10. 深度神经网络中的梯度消失问题是什么？梯度消失问题的主要原因是什么？同时，提及梯度消失问题的影响。
11. 解释深度神经网络中的“批归一化”现象。提及采用批归一化的优点。
12. 阐述自编码器与主成分分析（PCA）之间的关系。
13. 解释深度学习方法中使用的“迁移学习”术语。
14. 提及自编码器的基本模块。
15. 自编码器有哪些类型？提及自编码器的两个应用。

#### 11.1 引言

人工智能（AI）是研究试图模拟和应用人类思维智能的计算机或机器的学科。AI可以独立执行任务，也可以与传感器、机器人等其他技术结合。AI可以通过包含机器学习和深度学习来提高其解决问题的能力。AI可以分为弱AI和强AI。弱AI经过训练并专注于执行特定任务。因此，它也被称为人工窄智能或窄AI。窄AI在实时应用中的一些例子包括苹果的Siri、亚马逊的Alexa、IBM Watsonx、Gemini、ChatGPT和自动驾驶汽车。强AI由人工通用智能和人工超级智能组成。这是一种理论形式的AI，其中机器可以表现得像人类一样智能。这种AI将具有自我意识和意识，能够解决问题、学习和规划未来。

#### 11.2 经典编程

在经典编程中，输入和预定义的规则或算法被提供给计算机或机器，计算机或机器根据输入和算法产生输出。经典编程的流程图如图11.2a所示。从该图可以推断，计算机或机器接收输入数据和预定义的规则算法，并产生输出。因此，在经典编程中，计算机或机器仅用于计算；它不从输入数据中学习，而是基于预定义规则给出输出。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_746_0.png)

##### 实验11.1：经典编程

本实验使用输入数据和预定义规则执行经典编程概念。让我们考虑一个基本的图像处理操作，如图像反色，计算图像反色的预定义规则是“255 – x”，其中“x”是输入图像。用于执行经典编程概念的Python代码如图11.3a所示，其相应结果如图11.3b所示。

## 推论

从本实验可以得出以下推论：(1) 从图11.3a可以观察到，输出方程（即255 – I1）是一个预定义的规则，该规则被实现，机器在此用于计算输出。(2) 图11.3b显示了输入和输出图像。

#### 11.3 机器学习

在机器学习中，机器从输入数据和输出中学习，生成算法。机器学习的流程图如图11.2b所示。从该图可以观察到，输入数据和输出被馈送到计算机或机器。机器使用输入进行训练，以算法或数学模型的形式产生输出。机器学习的类型分为(1)监督学习，(2)无监督学习，(3)半监督学习，和(4)强化学习。

##### 11.3.1 监督学习

监督学习是机器学习的一个类别，它使用标记的数据集来训练算法以预测输出。标记的数据集意味着它包含输入细节以及输出标签或

```python
import cv2
import matplotlib.pyplot as plt
I = cv2.imread('testcolourimg1.jpg')
I1 = cv2.cvtColor(I, cv2.COLOR_BGR2RGB)
O = 255 - I1
plt.subplot(1,2,1),plt.imshow(I1),
plt.title('Input Image'),plt.axis('off')
plt.subplot(1,2,2),plt.imshow(O),
plt.title('Image Negative'),plt.axis('off')
plt.tight_layout()
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_747_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_747_1.png)

图11.3 经典编程。(a) 经典编程。(b) 仿真结果

###### 实验 11.2：监督式机器学习

本实验旨在使用 Python 解释监督式机器学习方法的概念。实验讨论了线性回归机器学习方法，这是一种监督学习类型，用于从输入和响应中获取数学模型。为理解机器学习概念，选择了 1D 输入和输出向量。线性回归的详细解释将在下一节中讨论。用于执行机器学习过程的 Python 代码见图 11.4，其仿真结果如图 11.5 所示。

## 推论

从本实验中可以得出以下推论：

- 图 11.4 显示，输入和输出向量作为输入给出，线性回归模型将输出作为系数 [b_0, b_1] 给出。预测输出使用线性方程计算，该方程表示为 {y_pred = b_0 + b_1*x}。

```python
# Machine learning approach Linear regression
import numpy as np
import matplotlib.pyplot as plt
x = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);# Independent value
y = np.array([10, 15, 30, 45, 60, 85, 75, 95, 110, 125]);# Dependent value
n = np.size(x);#number of observations/points
m_x = np.mean(x);# mean of x vector
m_y = np.mean(y);# mean of y vector
SS_xy = np.sum(y*x) - n*m_y*m_x; # Cross deviation
SS_xx = np.sum(x*x) - n*m_x*m_x;# deviation
b_1 = SS_xy / SS_xx; # regression coefficients
b_0 = m_y - b_1*m_x; # regression coefficients
b=[b_0,b_1]
plt.scatter(x, y, color = "m", marker = "o", s = 100)
y_pred = b_0 + b_1*x;# predicted response vector
plt.scatter(x, y_pred, color = "g", marker = "d", s = 100)
plt.legend(['Actual output','Predicted output'])
plt.xlabel('Input Value (Independent)'),plt.ylabel('Output/Predicted Value')
plt.title('Modeling Coefficients : {}'.format(b))
plt.tight_layout()
```

图 11.4 监督式机器学习建模的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_749_0.png)

图 11.5 监督式机器学习模型的仿真结果

- 图 11.5 显示了使用线性回归模型得到的实际输出和预测输出值。模型系数也显示在图 11.5 中。从该图中可以观察到，机器学习方法生成了预测输出值。在此，机器根据输入和输出向量学习输出响应。如果机器基于带有输出标签或输出数据的输入数据生成数学模型，那么这种学习就称为监督学习。

##### 11.3.2 无监督机器学习

无监督机器学习算法是另一种适用于无标签数据的机器学习算法。无标签数据意味着输入数据集不包含输出标签或详细信息。无标签数据集用于机器学习过程中的训练过程。仅将没有输出标签的输入数据作为输入提供给机器学习算法以获得输出。

###### 实验 11.3：无监督机器学习算法

本实验讨论了使用 Python 实现无监督机器学习方法。对于此实现，使用 k-means 聚类算法对没有输出标签的输入数据进行聚类。用于在数据分类问题中对输入数据进行聚类的无监督机器学习算法的 Python 代码见图 11.6，其仿真结果如图 11.7 所示。本实验使用 IRIS 数据，其中 IRIS 数据集包含三种不同类型的鸢尾花：Setosa、Versicolor 和 Virginica；特征是花萼长度和花萼宽度、花瓣长度和花瓣宽度。在四个特征中，仅考虑“花瓣长度”和“花瓣宽度”两个特征，以便在二维图中轻松显示。

```python
# Unsupervised Learning-Kmeans clustering
from sklearn import datasets
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
iris_data = datasets.load_iris();# Loading IRIS dataset
print('Features name :',iris_data.feature_names); # # Features
# Dataset Slicing
x_axis = iris_data.data[:, 2]  # Petal Length
y_axis = iris_data.data[:, 3]  # Petal Width
plt.figure(figsize=(8,4)),plt.subplot(1,2,1)
plt.scatter(x_axis, y_axis,color = "r", marker = "o")
plt.title('Input Data'),plt.xlabel('Petal Length Feature'),plt.ylabel('Petal Width Feature')
model = KMeans(n_clusters=3, n_init=10);#Unsupervised Learning
model.fit(iris_data.data[:,(2,3)]);# Fitting Model
# Prediction on the entire data
Predicted_output = model.predict(iris_data.data[:,(2,3)])
plt.subplot(1,2,2),plt.scatter(x_axis, y_axis, c=Predicted_output)
plt.title('Clustered Data using Unsupervised Learning')
plt.xlabel('Petal Length Feature'),plt.ylabel('Petal Width Feature')
plt.tight_layout()
```

图 11.6 无监督机器学习建模的 Python 代码

## 推论

从本实验中可以观察到以下推论：

- 从图 11.6 可以推断，“KMeans”模型的输入仅为输入数据向量，其中没有输出标签。聚类数选择为 3，因为 IRIS 数据集包含三种不同类型的鸢尾花。
- 图 11.6 中给出的 Python 代码的仿真输出如图 11.7 所示。从该图中可以观察到，在机器学习算法之前绘制的输入数据都是同一种颜色（即红色）。这些输入数据被输入到无监督机器学习模型中；输出包含三种不同的颜色，这表明 K-means 聚类算法根据给定的输入向量形成了三个聚类。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_751_0.png)

图 11.7 无监督机器学习模型的仿真结果

##### 11.3.3 半监督机器学习

半监督机器学习是另一种机器学习算法，其中输入数据部分有标签，部分无标签。这类数据集使用半监督机器学习方法进行训练。

###### 实验 11.4：半监督机器学习算法

本实验讨论了使用 Python 实现半监督机器学习方法。对于此实现，使用 eXtreme Gradient Boosting (XGBoost) 算法进行输入数据分类。XGBoost 是一种集成学习下的机器学习算法。它通过迭代地组合多个单独模型的预测来构建预测模型。用于执行数据分类问题的半监督机器学习方法的 Python 代码见图 11.8，其仿真结果如图 11.9 所示。本实验使用 IRIS 数据，其中 IRIS 数据集包含三种不同类型的鸢尾花：Setosa、Versicolor 和 Virginica；特征是花萼长度和宽度、花瓣长度和宽度。IRIS 数据集是一个完全有标签的数据集。然而，输入数据被分割为有标签和无标签数据，以验证半监督学习。有标签数据按原样由 XGBoost 算法训练，而无标签数据则通过使用 XGBoost 算法的预测值大于 0.9 来进行标记，然后将这些数据包含到有标签数据集中，并从无标签数据集中移除，通过自学习方法持续此过程，直到无标签数据集长度为零。

## 推论

从本实验中可以观察到以下推论：

- 从图 11.8 可以观察到，输入数据被分割为训练集（80%）和测试集（20%）。训练集进一步被分割为有标签（40%）和无标签（40%）数据集。此外，该数据集从“numpy”数组转换为“pandas”格式。
- 同样，可以推断，“XGBoost”模型的输入在此首先用于训练有标签数据，然后，根据预测概率，对无标签数据进行标记并附加到有标签数据集中。之后，使用 XGBoost 建模算法训练最终的有标签数据集。

## 半监督学习

```python
from sklearn import datasets
from sklearn.model_selection import train_test_split
import pandas as pd
import numpy as np
from xgboost import XGBClassifier
import matplotlib.pyplot as plt

iris_data = datasets.load_iris()  # Loading IRIS dataset
D_train, D_test, O_label_train_true, O_label_test_true = train_test_split(iris_data.data[:,(2,3)],
                                                iris_data.target, test_size=0.2, random_state=10)
D_label, O_label = D_train[:60], O_label_train_true[:60]
D_unlabelled = D_train[60:]

# sklearn.datasets Converting to pandas
D_label = pd.DataFrame(D_label)
O_label = pd.Series(O_label)
D_unlabelled = pd.DataFrame(D_unlabelled)

while True:  # Self Learning Algorithm
    model = XGBClassifier(objective='multi:softmax', num_class=3, random_state=10)
    model.fit(D_label, O_label)  # Train the model with labelled data
    D_unlabelled.reset_index(drop=True, inplace=True)  # Get probability of unlabelled data
    if D_unlabelled.empty:  # Check if D_unlabelled is empty before prediction
        break
    Predicted_output = model.predict_proba(D_unlabelled)
    index = [index for index, x in enumerate(np.max(Predicted_output, axis=1)) if x > 0.90]
    if len(index) == 0:
        break
    temp = D_unlabelled.iloc[index]
    D_unlabelled.drop(index, inplace=True)
    pred = pd.Series(model.predict(temp))
    D_label = pd.concat([D_label, temp], ignore_index=True)
    O_label = pd.concat([O_label, pred], ignore_index=True)

model = XGBClassifier(objective='multi:softmax', num_class=3, random_state=10)
model.fit(D_label, O_label)  # Train the model

# Make predictions on the test set
y_pred = model.predict(D_test)

plt.figure(figsize=(8,4)), plt.subplot(1,2,1)
plt.scatter(D_test[:,0], D_test[:,1], color="r", marker="o")
plt.title('Input Test Data'), plt.xlabel('Petal Length Feature'), plt.ylabel('Petal Width Feature')
plt.subplot(1,2,2), plt.scatter(D_test[:,0], D_test[:,1], c=y_pred)
plt.title('Classification: Semisupervised Learning')
plt.xlabel('Petal Length Feature'), plt.ylabel('Petal Width Feature')
plt.tight_layout()
```

图 11.8 用于无监督机器学习建模的 Python 代码

图 11.9 展示了测试分类（20%）数据。从该图中可以观察到，在机器学习过程之前绘制的输入数据全部为一种颜色（即红色）。这些输入数据使用半监督 XGBoost 算法被分为三类。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_753_0.png)

图 11.9 半监督机器学习模型的仿真结果

##### 11.3.4 强化学习

强化学习是一种基于反馈的机器学习技术。智能体通过执行动作并观察动作的结果来学习在环境中如何表现。对于每个好的动作，智能体会获得正面反馈或奖励；对于每个坏的动作，智能体会获得负面反馈或惩罚。在强化学习中，智能体在没有标签数据的情况下，使用反馈自动学习。由于没有标签数据，智能体只能通过经验来学习。强化学习解决的是一类特定的问题，其中决策是序列化的，目标是长期的，例如自动驾驶、机器人技术以及下棋、走迷宫等游戏。在这种学习中，智能体与环境进行交互并自主探索环境。强化学习中智能体的主要目标是通过获得最大的正向奖励来提高性能。智能体通过反复试验的过程进行学习，并基于经验学习以更好的方式执行任务。强化学习过程如图 11.10 所示。

智能体是一个能够感知或探索环境并对其采取行动的实体。环境是智能体所处或被包围的情境。可以假设环境是随机的或随机的。动作是智能体在环境中采取的行动。状态是智能体每次采取动作后环境返回的情境。奖励是环境返回给智能体的反馈，用于评估智能体的动作。策略是智能体根据当前状态为下一步动作应用的策略。价值是带有折扣因子的预期长期回报，与短期奖励相对。Q 值与价值类似，但它额外接受一个当前动作作为参数。

强化学习在机器学习中的实现分为基于价值、基于策略和基于模型的方法。在基于价值的方法中，最终任务是找到最优价值函数，即在任何策略下某个状态的最大价值。因此，智能体期望在策略下的任何状态获得长期回报。在基于策略的方法中，最终任务是在不使用价值函数的情况下，获得最大未来奖励的最优策略。在这种方法中，智能体尝试应用一种策略，使得每一步执行的动作有助于最大化未来奖励。基于策略的方法有两种类型；第一种是确定性的，策略在任何状态下都产生相同的动作。第二种是随机性的；这里，概率决定了产生的动作。在基于模型的方法中，为环境创建一个虚拟模型，智能体探索该环境以学习它。因此，这种方法没有特定的解决方案或算法，因为每个环境的模型表示都不同。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_754_0.png)

图 11.10 强化机器学习

#### 11.4 机器学习算法

机器学习算法可以检测模式并从中学习。本节讨论不同的机器学习算法，如线性回归、逻辑回归、决策树、支持向量机（SVM）、朴素贝叶斯、k-近邻（KNN）、K-均值、随机森林、降维和 AdaBoosting 算法等。

##### 11.4.1 线性回归

线性回归是一种用于预测分析的机器学习技术和统计方法。线性回归给出了输出/因变量与一个或多个自变量之间的线性关系。因此，它被称为线性回归。线性回归模型提供了一条倾斜的直线，表示因变量和自变量之间的关系，如图 11.11 所示。线性回归的数学表示如下

$$y = \alpha_0 + \alpha_1 x + \varepsilon$$ (11.1)

其中 $y$ 代表因变量或输出或目标，$x$ 是自变量或预测变量，$\alpha_0$ 是一个权重或系数，提供额外的自由度，$\alpha_1$ 是线性回归系数，$\varepsilon$ 是随机误差。$x$ 和 $y$ 的值充当训练数据集。

线性回归分为简单线性回归和多元线性回归。在简单线性回归中，使用单个自变量来预测数值目标变量的值。在多元线性回归中，使用多个自变量来预测数值目标的值。显示因变量和自变量之间关系的直线称为回归线。如果回归线的斜率为正，则称为正线性关系；如果回归线的斜率为负，则称为负线性关系。

线性回归算法旨在为给定的数据点找到最佳拟合回归线。权重或系数（$\alpha_0$ 和 $\alpha_1$）的不同值给出不同的回归线。因此，线性回归用于计算 $\alpha_0$ 和 $\alpha_1$ 的最佳值，以便为数据集提供最佳拟合回归线。代价函数用于找到 $\alpha_0$ 和 $\alpha_1$ 的最佳值。代价函数优化线性回归系数或权重。因此，代价函数可用于找到映射函数的准确性，该映射函数将输入变量映射到输出变量。这个映射函数称为假设函数。线性回归方法的代价函数是均方误差（MSE），它是预测输出与实际输出之间的平均平方误差。MSE 代价函数的数学表达式如下

$$\text{MSE} = \frac{1}{N} \sum_{i=1}^{N} (y_i - (\alpha_0 + \alpha_1 x_i))^2$$ (11.2)

其中 $y_i$ 是实际值，$\alpha_0 + \alpha_1 x_i$ 是预测值，$N$ 表示观测数量。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_755_0.png)

图 11.11 线性回归模型

实际值与预测值之间的距离称为*残差*。如果观测点或数据点远离回归线，则残差会很高，代价函数也会很高。如果数据点接近回归线，则残差会很小，代价函数也会较低。因此，回归线必须尽可能接近观测点，这样回归线才是最佳拟合回归线。

回归线取决于系数或权重的值。权重的值是通过将梯度下降方法应用于代价函数（MSE）来计算的。回归模型使用梯度下降来更新回归线的权重，以减少代价函数。这可以通过随机选择权重的值，然后迭代更新它们以达到最小代价函数来实现。

###### 实验 11.5：简单线性回归

本实验涉及简单线性回归的 Python 实现。简单线性回归包含一个自变量和一个因变量。用于实现“薪资数据”简单线性回归算法的 Python 代码如图 11.12 所示。执行图 11.12 中给出的 Python 代码后，仿真结果如图 11.13 所示。

```python
# Simple Linear regression
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
data_set= pd.read_csv('House_Rent_Dataset.csv')
id_x1= data_set.iloc[0:1500, 3].values;# Independent Variable
id_x=np.reshape(id_x1,[-1,1])
d_y= data_set.iloc[0:1500,2].values; # Dependent Variable
# Splitting the dataset into training and test set.
id_x_train, id_x_test, d_y_train, d_y_test= train_test_split(id_x, d_y,
                                test_size= 0.2, random_state=0)
#Fitting the Simple Linear Regression model to the training dataset
simple_regression= LinearRegression()
simple_regression.fit(id_x_train, d_y_train)
#Prediction of Test and Training set result
y_pred= simple_regression.predict(id_x_test)
x_pred= simple_regression.predict(id_x_train)
plt.scatter(id_x_train, d_y_train, color="black", marker='*',s=100)
plt.plot(id_x_train, x_pred, color="magenta")
plt.title("Rent vs Area (Training Dataset)") ,plt.xlabel("Area in Square feet")
plt.ylabel("Rent (In Rupees)")
plt.show()
```

图 11.12 简单线性回归模型的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_757_0.png)

图 11.13 简单线性回归模型的仿真输出

## 推断

从图 11.12 可以得出以下推断：

- 数据集以“.csv”文件形式存在；因此，使用“panda”库中的“read_csv”命令来读取 CSV 文件。在机器学习算法中，数据集必须分为训练数据和测试数据。这里，训练数据不应用于测试过程，测试数据也不应用于训练过程。为此，使用“sklearn”库中的“train_test_split”命令将数据集分为训练数据和测试数据。
- 线性回归算法在“sklearn”库中以“LinearRegression”的名称提供，并被导入。“simple_regression.fit”命令用于从训练数据集中获得最佳拟合回归线。
- “simple_regression.predict”命令用于查找测试数据的预测值。为了绘制回归线，将训练数据输入线性回归模型，并使用预测输出。
- 这里使用“plt.scatter”命令在图中显示数据点。
- “plt.plot”命令用于绘制回归线。
- 从图 11.13 可以观察到，输入数据点用“★”表示，拟合的回归线呈线性形式。回归线的斜率为正；因此，自变量和因变量具有正线性关系。

**任务：** 应用具有自变量和因变量之间负线性关系性质的数据集，并获得回归线。

###### 实验 11.6：多元线性回归

本实验讨论使用 Python 进行多元线性回归。多元线性回归是重要的回归算法之一，它对单个因变量和多个自变量之间的线性关系进行建模。在多元线性回归中，目标变量（y）是多个预测变量 {x1, x2, ..., xn} 的线性组合。它是简单线性回归的扩展，可写为

$$y = \alpha_0 + \alpha_1 x_1 + \alpha_2 x_2 + \cdots + \alpha_n x_n$$

其中 {α0, α1, ..., αn} 是多元线性回归模型的权重或系数。在本实验中，输入数据考虑为“50_Startups.csv”，其中包含 50 家初创公司的详细信息 {R&D Spend, Administration, Marketing Spend, State and Profit}。前四个详细信息被视为自变量，“Profit”被假定为因变量或目标变量。本实验旨在创建一个模型，该模型可以预测哪家公司利润最高，以及影响公司利润的最主要因素。输入数据集包含多个自变量。因此，本实验使用的线性回归模型是多元线性回归模型。用于实现输入数据集多元线性回归（MLR）模型的 Python 代码如图 11.14 所示。执行图 11.14 中给出的 Python 代码后，仿真结果如图 11.15 所示。初始输入数据集包含分类特征或详细信息（“California”, “Florida”, “New York”），如图 11.15a 所示。机器学习算法可以处理数字形式的数据。因此，数据集中的“states”名称被替换为数字（0, 1, 2），

```python
# Multiple Linear Regression approach
import numpy as np
import pandas as pd
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
data_set= pd.read_csv('50_Startups.csv')
ld_x= data_set.iloc[:, :-1].values;# Independent variables
D_y= data_set.iloc[:, 4].values; # Dependent variable
print('Independent Variables (Actual):',ld_x)
labelencoder_ldx= LabelEncoder()
ld_x[:, 3]= labelencoder_ldx.fit_transform(ld_x[:,3])
print('Independent Variables :',ld_x)
ct = ColumnTransformer([('encoder', OneHotEncoder(), [3])], remainder='passthrough')
ld_x = np.array(ct.fit_transform(ld_x))
print('Independent Variables (final):',ld_x)
ld_x = ld_x[:, 1:]
# Splitting the dataset into training and test set.
x_train, x_test, y_train, y_test= train_test_split(ld_x, D_y, test_size= 0.2, random_state=0)
MLR= LinearRegression()
MLR.fit(x_train, y_train);#Fitting the MLR model to the training set:
y_pred= MLR.predict(x_test); #Predicting the Test set result;
print('Train Score: ', MLR.score(x_train, y_train)),print('Test Score: ', MLR.score(x_test, y_test))
print('Y_Predict:',y_pred), print('Y_Actual : ', y_test)
```

**图 11.14** 多元线性回归的 Python 代码

742

11 使用机器学习和深度学习进行图像分析

![](img/f88e6a966edb922bd0b2ae87662c6c4b_759_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_759_1.png)

(a) 实际输入数据集

(b) 替换为数字后

![](img/f88e6a966edb922bd0b2ae87662c6c4b_759_2.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_759_3.png)

(c) 独热编码器输出

(d) 预测分数

图 11.15 仿真输出。(a) 实际输入数据集。(b) 替换为数字后。(c) 独热编码器输出。(d) 预测分数

分别。这可以通过使用“标签编码”技术来完成，该技术用于将分类列转换为数值，以便机器学习模型可以拟合数据集。标签编码过程后的数据集如图 11.15b 所示。“ColumnTransformer”对于包含异构数据类型的数据集非常方便。独热编码是用于将分类变量转换为数值变量的标准技术。这里，每个类别表示为一个二进制向量；即只有一个元素是“1”，所有其他元素都是“0”。在本实验中，独热编码将分类变量转换为二进制矩阵，其中每个类别由一个单独的二进制特征表示，对应的类别标记为“1”，所有其他类别标记为“0”。例如，如果分类变量是“California”，则数值变量将是 (1, 0, 0)。输入数据集经过独热编码后的输出如图 11.15c 所示。

将分类数据集转换为数值数据集后，使用“train_test_split”命令将数据集分为训练数据和测试数据，并将训练数据输入线性回归建模。测试数据和训练数据的预测分数、测试数据的预测输出以及测试数据的实际输出如图 11.15d 所示。

## 推断

- 本实验处理的输入数据包含多个自变量和异构数据类型（数值型和分类型变量）。
- 独热编码方法将分类变量转换为数值。
- 多元线性回归使用与简单线性回归相同的模型。
- 预测值与实际值之间的误差较小，由此得出结论：该模型可用于预测初创企业的利润。

##### 11.4.2 多项式回归

多项式回归是一种回归算法，它将因变量与自变量之间的关系建模为n次多项式。多项式回归的数学表达式为

$$y = \alpha_0 + \alpha_1x + \alpha_2x^2 + \alpha_3x^3 + \cdots + \alpha_nx^n$$

从公式 (11.4) 可以推断，自变量只有一个（即 x）。多项式回归是多元线性回归的一个特例。它是一个经过修改以提高回归模型准确性的线性模型。它利用线性回归模型来拟合复杂的非线性函数和数据集。因此，在多项式回归中，原始输入特征或数据被转换为所需次数的多项式特征或数据，然后使用线性模型进行建模。因此，多项式回归可用于非线性数据。

###### 实验 11.7：多项式回归

本实验涉及使用 Python 的基于多项式回归的机器学习技术。在本实验中，输入数据为 "Position_Salaries.csv"，其中包含 "Position"、"Levels" 和 "Salary" 的信息。然而，多项式回归建模仅考虑两个参数（"Levels" 和 "Salaries"）。用于执行多项式回归建模的 Python 代码如图 11.16 所示，其仿真结果如图 11.17 所示。

## 推断

从本实验可以得出以下推断：

- 从图 11.16 可以观察到，"PolynomialFeatures" 命令用于预处理数据，预处理后的数据用于线性回归以获得多项式回归模型。
- 从图 11.17 可以观察到，当多项式函数的次数选择为 5 和 6 时，多项式拟合线与输入数据完全拟合。因此，多项式函数的次数在正确预测中起着主要作用。

```python
# Polynomial Regression
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
data_set= pd.read_csv('Position_Salaries.csv')
ld_x=data_set.iloc[:, 1:2].values; # Independent Variable
D_y=data_set.iloc[:, 2].values;# Dependent Variable
plt.figure(figsize=(12,10))
for i in range(6):
    poly= PolynomialFeatures(degree= i+1)
    x_poly= poly.fit_transform(ld_x)
    Poly_Reg =LinearRegression()
    Poly_Reg.fit(x_poly, D_y)
    plt.subplot(2,3,(i+1)),plt.scatter(ld_x,D_y,color="black",marker='*', s=100)
    plt.plot(ld_x, Poly_Reg.predict(poly.fit_transform(ld_x)), color="blue")
    plt.title("Polynomial Regression with degree = {}".format(i+1))
    plt.xlabel("Position Levels"),plt.ylabel("Salary")
    plt.tight_layout()
```

图 11.16 多项式回归的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_761_0.png)

图 11.17 多项式回归的仿真结果

##### 11.4.3 逻辑回归

逻辑回归是一种监督机器学习算法，它使用逻辑函数来预测二元结果的概率。逻辑回归模型提供二元输出，如是或否、1 或 0、真或假。逻辑回归分析一个或多个自变量之间的关系，并将数据分类为离散类别。因此，它主要用于预测建模，其中模型估计一个实例是否属于特定类别的数学概率。逻辑函数使用 "S" 形拟合线来预测两个最大值，即 0 或 1。逻辑函数的曲线表示某事的可能性，例如细胞是否癌变、水果是否腐烂等。

逻辑回归使用 Sigmoid 数学函数将预测值映射到概率。它将任何实数值映射到 0 到 1 之间的另一个值。逻辑回归的值必须在 0 到 1 之间，不能超出限制。因此，它形成类似 "S" 形的曲线。S 形曲线称为 Sigmoid 或逻辑函数，如图 11.18 所示。从该图可以观察到，阈值固定为 0.5。如果函数 f(x) 大于 0.5，则输出为 1，否则输出为 0。

逻辑回归方程可以从线性回归方程推导出来。直线线性方程为

$$y = \alpha_0 + \alpha_1 x_1 + \alpha_2 x_2 + \cdots + \alpha_n x_n$$ (11.5)

逻辑回归的输出取值在 0 到 1 之间，因此上述方程可以写为

$$f(y) = \begin{cases} \frac{y}{1-y}; & y \neq 1 \\ \infty, & y = 1 \end{cases}$$ (11.6)

对数函数用于将逻辑回归的值范围从 0 到 1 转换为 $-\infty$ 到 $+\infty$。可以使用以下方程：

$$\log(f(y)) = \alpha_0 + \alpha_1 x_1 + \alpha_2 x_2 + \cdots + \alpha_n x_n$$ (11.7)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_762_0.png)

公式 (11.7) 是最终的逻辑回归建模方程。

逻辑回归建模分为三种类型：(1) 二项逻辑回归，(2) 多项逻辑回归，和 (3) 有序逻辑回归。二项逻辑回归仅包含两种类型的因变量或输出变量（即真或假、1 或 0、通过或失败等）。在多项逻辑回归中，输出因变量将超过两个，且为无序类型（即家畜的类别类型，如猫、狗、牛等）。对于有序逻辑回归，输出因变量超过两个，类似于多项逻辑回归。但这些因变量是有序的（即低、中或高）。

###### 实验 11.8：二项逻辑回归

本实验尝试使用 Python 解释二项逻辑回归的实现。本实验使用 "Machine" 数据集，其中包含机器是否故障的详细信息作为输出或因变量，自变量为 football——经过机器的人或物体数量、tempMode——机器的温度模式或设置、AQ——机器附近的空气质量指数、USS——超声波传感器数据（接近测量值）、CS——机器的电流使用量、VOC——挥发性有机化合物水平、RP——RPM（每分钟转数）、IP——机器的输入压力、temperature——机器的工作温度。在九个因变量中，本实验仅选择两个自变量以更好地可视化数据集。用于执行二项逻辑回归的 Python 代码如图 11.19 所示，其仿真结果如图 11.20 所示。

## 推断

从本实验可以得出以下推断：

- 从图 11.19 可以观察到，"StandardScaler()" 命令是从 "sklearn" 库导入的。该命令预处理输入数据集，通过移除均值并缩放到单位方差来标准化输入特征。样本 $x$ 的标准分数计算为 $= \frac{x - \mu}{\sigma}$，其中 $\mu$ 和 $\sigma$ 分别是均值和标准差。
- "LogisticRegression" 是一个对逻辑回归建模的 Python 命令，它从 "sklearn" 库导入。
- 混淆矩阵是分类问题的性能度量。混淆矩阵如图 11.20a 所示。对角线（$-45^\circ$）值代表正确预测，对角线（$+45^\circ$）值给出错误的预测结果。
- 训练数据集的可视化如图 11.20b 所示，它表示 $x$ 和 $y$ 轴上的两个输入自变量。故障和未故障的输出分别标记为 "1" 和 "0"。这里，"1" 表示机器故障，"0" 表示机器未故障。

## 二项逻辑回归

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn import metrics
from matplotlib.colors import ListedColormap

data_set = pd.read_csv('Machine_data.csv')
id_x = data_set.iloc[:, [2, 3]].values  # Independent Variable
d_y = data_set.iloc[:, 9].values  # Dependent Variable

x_train, x_test, y_train, y_test = train_test_split(id_x, d_y, test_size=0.25, random_state=0)

st_x = StandardScaler()
x_train = st_x.fit_transform(x_train)
x_test = st_x.transform(x_test)

classifier = LogisticRegression(random_state=0)
classifier.fit(x_train, y_train)
y_pred = classifier.predict(x_test)

cm = metrics.confusion_matrix(y_test, y_pred)
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=[0, 1])
cm_display.plot()
plt.show()

x_set, y_set = x_train, y_train
x1, x2 = np.meshgrid(np.arange(start=x_set[:, 0].min() - 1, stop=x_set[:, 0].max() + 1, step=0.01),
                      np.arange(start=x_set[:, 1].min() - 1, stop=x_set[:, 1].max() + 1, step=0.01))
plt.contourf(x1, x2, classifier.predict(np.array([x1.ravel(), x2.ravel()]).T).reshape(x1.shape),
             alpha=0.75,
             cmap=ListedColormap(('magenta', 'green')))
plt.xlim(x1.min(), x1.max())
plt.ylim(x2.min(), x2.max())
for i, j in enumerate(np.unique(y_set)):
    plt.scatter(x_set[y_set == j, 0], x_set[y_set == j, 1],
                c=ListedColormap(('black', 'red'))(i), label=j)
plt.title('Logistic Regression (Training set)')
plt.xlabel('Air Quality Index')
plt.ylabel('Proximity Measurement')
plt.legend()
plt.show()
```

图 11.19 二项逻辑回归的Python代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_764_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_764_1.png)

图 11.20 仿真结果。(a) 混淆矩阵。(b) 训练集数据可视化

## 多项逻辑回归

```python
from sklearn import datasets
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn import metrics
import matplotlib.pyplot as plt

data_set = datasets.load_iris()  # Loading IRIS dataset
X = data_set.data
y = data_set.target

x_train, x_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=0)

# Define the multinomial logistic regression model
MLR = LogisticRegression(multi_class='multinomial', solver='lbfgs', max_iter=1000)
MLR.fit(x_train, y_train)
y_pred = MLR.predict(x_test)

cm = metrics.confusion_matrix(y_test, y_pred)
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=[0, 1, 2])
cm_display.plot()
plt.title('Confusion Matrix')
plt.xlabel('Predicted Output')
plt.ylabel('True Output')
plt.show()
```

图 11.21 多项逻辑回归的Python代码

###### 实验 11.9：多项逻辑回归

本实验涉及使用Python进行数据分类的多项逻辑回归。“IRIS”数据集被用作该模型的输入。三个输出变量：“setosa”、“versicolor”和“virginica”，分别表示为输出变量0、1和2。四个输入变量是“花萼长度（cm）”、“花萼宽度（cm）”、“花瓣长度（cm）”、“花瓣宽度（cm）”。由于有三个输出变量，因此可以使用多项逻辑回归进行数据分类。用于执行多项逻辑回归建模的Python代码见图11.21，其混淆矩阵如图11.22所示。

## 推断

从本实验中可以得出以下推断：

- 从图11.21中可以观察到，“LogisticRegression”命令是从“sklearn”库中导入的。`multi_class`被选择为“multinomial”，`solver`被选择为“lbfgs”。求解器是用于更新机器学习模型权重和偏置的算法，也称为优化器。在本实验中，求解器使用“lbfgs”优化算法。LBFGS代表“有限内存Broyden-Fletcher-Goldfarb-Shanno”，是拟牛顿方法族中的一种优化算法，它使用有限的计算机内存来优化机器学习参数。
- IRIS数据集的多项逻辑回归建模的混淆矩阵如图11.22所示。从该图中可以观察到，输入数据集包含标记为0、1和2的三种类型的花。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_766_0.png)

图 11.22 混淆矩阵

##### 11.4.4 决策树

决策树是一种监督式机器学习方法，可用于分类和回归问题。然而，它在解决分类问题时被广泛采用。这种方法是一种树形结构的分类器，包含内部节点、分支和叶节点。内部节点代表数据集的特征或输入。分支表示决策规则，叶节点给出分类器的最终结果。决策树方法中有两种节点，分别称为决策节点和叶节点。决策节点用于做出具有多个分支的任何决策，而叶节点是这些决策的输出，不包含任何进一步的分支。决策树的结构看起来像一棵树，它从根节点开始，在进一步的分支上扩展并构建出类似树的结构；因此被称为决策树。决策树的结构如图11.23所示。从该图中可以观察到，决策树包含决策节点、分支和叶节点。

决策树包含以下术语。它们是：

1.  **根节点**：决策树的决策节点的起始点称为根节点。它代表整个数据集，该数据集进一步被划分为两个或更多个同质集合。
2.  **叶节点**：这是决策树的终点，不能进一步划分。
3.  **分裂**：分裂是根据决策规则将决策节点或根节点划分为子节点的过程。
4.  **分支/子树**：通过分裂树而形成的树。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_767_0.png)

**图 11.23** 决策树的一般结构

5.  **剪枝**：它是从树中移除不需要的分支的过程。
6.  **父/子节点**：树的根节点称为父节点，其他节点称为子节点。

决策树算法用于预测给定输入数据集的类别。该算法从树的根节点开始，算法将根属性的值与真实数据集属性进行比较。根据比较结果，分支跳转到下一个节点。对于下一个节点，决策树算法再次将属性值与其他子节点进行比较，并进一步重复此过程。因此，决策树算法是一个持续的过程；它持续进行直到达到树的叶节点。

## 决策树算法

决策树算法涉及的步骤如下：

-   **步骤 1：** 从包含完整数据集的根节点（R）开始构建树。
-   **步骤 2：** 使用属性选择度量（ASM）获取数据集中的最佳属性。
-   **步骤 3：** 将集合（R）划分为包含最佳属性可能值的子集。
-   **步骤 4：** 生成包含最佳属性的决策树节点。
-   **步骤 5：** 使用步骤3中创建的数据集子集重复构建新的决策树。重复此过程，直到达到无法进一步分类节点的阶段，并将最终节点称为叶节点。

**属性选择度量（ASM）**是决策树算法中的一个重要因素。信息增益和基尼指数是两种流行的ASM度量。

## 信息增益

信息增益是基于某个属性对数据集进行分割后，熵变化的度量，它计算一个特征为类别提供的信息量。信息增益的计算公式为

信息增益 = 父节点熵 - [平均权重 * 子节点熵] (11.8)

其中，“熵”是衡量给定属性中不纯度的指标。它指定了数据集中的随机性。在决策树中，目标是通过创建更纯净的数据子集来降低数据集的熵。由于熵是不纯度的度量，降低熵会提高数据的纯度。W_avg 是数据集中每个子节点（类别或特征）的平均权重。

熵可以计算为

熵(E) = -∑_{i=1}^{N} p_i log_2(p_i) (11.9)

其中，“p_i”是随机选择的类别‘i’的概率。

###### 实验 11.10：基于决策树的分类

本实验讨论使用决策树算法进行数据分类。为了解释决策树算法的概念，考虑使用“IRIS 数据集”，决策树算法的 Python 代码如图 11.24 所示，其仿真结果如图 11.25 所示。

## 推论

从实验 11.10 可以得出以下推论：

- 图 11.24 显示，使用来自“sklearn”库的“tree.DecisionTreeClassifier”命令对 IRIS 数据集进行分类。
- 此处使用“tree.plot_tree”命令来显示“熵”、“样本数”和“值”，如图 11.25a 所示。
- 测试 IRIS 数据的混淆矩阵如图 11.25b 所示。从该图中可以观察到，IRIS 数据集中的类别数量为三个，并且也显示了其预测结果。

##### 11.4.5 支持向量机

支持向量机（SVM）是一种更强大的机器学习算法，用于线性或非线性分类、回归和异常值检测。它可用于文本分类、图像分类、垃圾邮件检测、手写识别、基因表达分析、人脸检测和异常检测。SVM 算法用于在目标特征集中存在的不同类别之间找到最大间隔超平面。因此，SVM 算法旨在创建最佳的线或决策边界，将 n 维空间划分为不同的类别

```python
# Decision tree algorithm for classification
from sklearn.datasets import load_iris
from sklearn import tree
from matplotlib import pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn import metrics
iris = load_iris()
X = iris.data
y = iris.target
x_train, x_test, y_train, y_test= train_test_split(X, y, test_size= 0.25, random_state=0)
#build decision tree
clf = tree.DecisionTreeClassifier(criterion='entropy', max_depth=4,min_samples_leaf=4)
#fit the tree to iris dataset
clf.fit(x_train, y_train)
#plot decision tree
fig, ax = plt.subplots(figsize=(6, 6)) #figsize value changes the size of plot
tree.plot_tree(clf,ax=ax,feature_names=['sepal length','sepal width','petal length','petal width'])
plt.show()
y_pred= clf.predict(x_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa', 'Versicolor', 'Virginica'])
cm_display.plot(),plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图 11.24 决策树算法的 Python 代码

![](img/f88e6a966edb922bd0b2ae87662c6c4b_769_0.png)

图 11.25 IRIS 数据集的决策树结果。(a) 决策树。(b) 混淆矩阵。

以便在测试期间能够正确分类新的数据点。最佳的边界线或决策边界被称为*超平面*。
支持向量机选择用于创建超平面的极值点/向量。这些极值点或向量被称为“*支持向量*”；因此，

![](img/f88e6a966edb922bd0b2ae87662c6c4b_770_0.png)

**图 11.26** 线性支持向量机示意图

该算法被命名为“支持向量机”。SVM 的超平面如图 11.26 所示。

图 11.26 显示了 SVM 算法中的不同术语，如数据点、正超平面、负超平面、最大间隔、支持向量和最佳超平面。橙色和蓝色的数据点是输入数据集的特征 1（$X_1$）和特征 2（$X_2$）。支持向量与超平面之间的距离称为*间隔*。SVM 的目标是最大化这个间隔。具有最大间隔的超平面被称为*最优或最佳超平面*。

SVM 可以分为 (1) 线性 SVM 和 (2) 非线性 SVM。线性 SVM 使用一条直线将输入数据集分为两类，这称为线性可分数据集。非线性 SVM 用于分类非线性可分数据集。这里，该数据集无法使用直线进行分类。可以使用非线性曲线来分离数据集。非线性 SVM 分类器如图 11.27a 所示。从图 11.27a 可以观察到，一条直线无法按其当前形式分离数据点。因此，使用以下方程将这些数据点从二维映射到三维

$$z = X_1^2 + X_2^2$$ (11.10)

通过添加 $z$ 维度，数据可以绘制为图 11.27b 所示。从该图可以明显看出，数据点是通过使用线性单一直线进行分离的。最后，将三维空间转换为二维空间，如图 11.27c 所示。

###### 实验 11.11：线性 SVM 分类器的实现

本实验讨论使用 Python 实现线性 SVM 分类器。在本实验中，考虑使用 IRIS 数据集，其中选择“花瓣宽度”和

![](img/f88e6a966edb922bd0b2ae87662c6c4b_771_0.png)

图 11.27 非线性 SVM 示意图。(a) 非线性数据排列。(b) 将二维映射到三维空间。(c) 从三维空间转换回二维空间

“花瓣长度”特征用于线性 SVM 的训练和测试。执行线性 SVM 分类的 Python 代码如图 11.28 所示，其仿真结果如图 11.29 所示。

## 推论

从本实验可以得出以下推论：

- 从图 11.28 可以观察到，本实验使用了“IRIS 数据集”，并且考虑了“花瓣宽度”和“花瓣长度”特征来实现线性 SVM 分类器。
- 使用网格图来可视化带有训练数据的线性 SVM 模型。
- 使用混淆矩阵度量来验证线性 SVM 的性能。
- 图 11.29a、b 可视化了用于训练和测试数据的线性 SVM 模型，该模型使用两个超平面将输入特征分为三类。
- 图 11.29c 显示了测试 IRIS 数据集的混淆矩阵。

```python
# Linear SVM Classifier
import numpy as np
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn import metrics
iris = datasets.load_iris()
X = iris.data[:, 2:4]  # Input features only last two features for visualization
y = iris.target;# Output Label
x_train, x_test, y_train, y_test = train_test_split(X, y, test_size= 0.2, random_state=0)
SVM_linear = SVC(kernel='linear');#Train SVM with linear kernel
SVM_linear.fit(x_train, y_train)
# Create a mesh to plot decision boundaries
h = 0.01  # step size in the mesh
x_min, x_max = x_train[:, 0].min() - 1, x_train[:, 0].max() + 1
y_min, y_max = x_train[:, 1].min() - 1, x_train[:, 1].max() + 1
xx, yy = np.meshgrid(np.arange(x_min, x_max, h),np.arange(y_min, y_max, h))
# Plot decision boundary of Linear SVM
Z_linear = SVM_linear.predict(np.c_[xx.ravel(), yy.ravel()])
Z_linear = Z_linear.reshape(xx.shape)
y_pred= SVM_linear.predict(x_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure(),plt.contourf(xx, yy, Z_linear, cmap='winter', alpha=0.8)
plt.scatter(x_train[:, 0], x_train[:, 1], c=y_train, cmap='plasma')
plt.title('Linear SVM_Training'),plt.xlabel('Petal Length')
plt.ylabel('Petal Width'),plt.xlim(xx.min(), xx.max()),plt.ylim(yy.min(), yy.max()),plt.show()
plt.figure(),plt.contourf(xx, yy, Z_linear, cmap='winter', alpha=0.8)
plt.scatter(x_test[:, 0], x_test[:, 1], c=y_pred, cmap='Spectral')
plt.title('Linear SVM_Testing'),plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),
plt.xlim(xx.min(), xx.max()),plt.ylim(yy.min(), yy.max()),plt.show()
plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa',
'Versicolor', 'Virginica'])
cm_display.plot(),plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图 11.28 线性 SVM 分类器的 Python 代码

###### 实验 11.12：非线性 SVM 分类器的实现

本实验讨论使用 Python 实现非线性 SVM 分类器。使用“IRIS 数据集”进行非线性 SVM 分类器；特别考虑了“花瓣宽度”和“花瓣长度”特征。此外，使用径向基函数“RBF”核来生成 SVM 分类器模型。径向基函数是一种非线性函数。因此，该 SVM 分类器被称为非线性 SVM 分类器。非线性 SVM 分类器的 Python 代码如图 11.30 所示，其相应的仿真结果如图 11.31 所示。

## 推论

从本实验可以得出以下推论：

##### 11.4.6 朴素贝叶斯算法

朴素贝叶斯是一种监督机器学习算法，其工作原理基于贝叶斯定理。朴素贝叶斯算法可用于解决分类任务，如文本分类、垃圾邮件过滤、情感分析和文章分类。该算法由两个词组成：“朴素”和“贝叶斯”。该算法简单地假设某个特征的出现与其他特征的出现是独立的，并使用贝叶斯定理的原理进行预测；因此，它被称为朴素贝叶斯算法。

## 贝叶斯定理

贝叶斯定理用于根据先验知识确定假设的概率，它依赖于条件概率。贝叶斯定理指出，给定类变量（y）和包含特征 {x1, x2, x3, ..., xn} 的依赖特征向量（X）：

$$P(X) = \frac{P(y)P(y)}{P(x_1, x_2, \cdots, x_n)}$$

使用朴素条件独立性假设，即

$P(y,x_1,x_2,\cdots,x_n) = P(y)$ 对于所有 $i$ (11.12)

上述方程可以简化为

$P(x_1,x_2,\cdots,x_n) = \frac{P(y)\prod_{i=1}^n P(y)}{P(x_1,x_2,\cdots,x_n)}$ (11.13)

由于 $P(x_1,x_2,\cdots,x_n)$ 在给定输入向量时是常数，分类规则可以写为

$P(x_1,x_2,\cdots,x_n) \propto P(y)\prod_{i=1}^n P(y)$ (11.14)

最终的预测类别输出可以通过以下方式获得

$\hat{y} = \arg P(y)\prod_{i=1}^n P(y)$ (11.15)

这里，使用最大后验概率（MAP）估计来估计 $P(y)$。$P(y)$ 表示训练集中类别“y”的相对频率。不同的朴素贝叶斯分类器主要区别在于对 $P(y)$ 分布的假设。$P(y)$ 分布的不同假设包括高斯朴素贝叶斯、多项式朴素贝叶斯、补朴素贝叶斯、伯努利朴素贝叶斯、分类朴素贝叶斯和离线朴素贝叶斯等。

###### 实验 11.13：朴素贝叶斯分类器的实现

本实验讨论了使用 Python 实现朴素贝叶斯分类器。使用“IRIS 数据集”进行朴素贝叶斯分类器，特别考虑了“花瓣宽度”和“花瓣长度”特征。使用高斯函数作为最大后验概率（MAP）来估计 $P(y)$。高斯朴素贝叶斯分类器的 Python 代码如图 11.32 所示，其相应的仿真结果如图 11.33 所示。

```python
# Naïve Bayes Classifier
import numpy as np
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn import metrics
iris = datasets.load_iris()
X = iris.data[:, 2:4] # Input features only last two features for visualization
y = iris.target;# Output Label
X_train, X_test, y_train, y_test= train_test_split(X, y, test_size= 0.2, random_state=0)
Gauss_NaiveBayes = GaussianNB()
Gauss_NaiveBayes.fit(X_train, y_train)
# Create a mesh to plot decision boundaries
h = 0.01 # step size in the mesh
x_min, x_max = X_train[:, 0].min() - 1, X_train[:, 0].max() + 1
y_min, y_max = X_train[:, 1].min() - 1, X_train[:, 1].max() + 1
xx, yy = np.meshgrid(np.arange(x_min, x_max, h),np.arange(y_min, y_max, h))
# Plot decision boundary of Gaussian Naïve Bayes
Z_nonlinear = Gauss_NaiveBayes.predict(np.c_[xx.ravel(), yy.ravel()])
Z_nonlinear = Z_nonlinear.reshape(xx.shape)
y_pred= Gauss_NaiveBayes.predict(X_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure(figsize=(10,6)),plt.subplot(1,2,1),plt.contourf(xx, yy, Z_nonlinear, cmap='winter', alpha=0.8)
plt.scatter(X_train[:, 0], X_train[:, 1], c=y_train, cmap='plasma')
plt.title('Gaussian Naïve Bayes-Training'),plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),
plt.xlim(xx.min(), xx.max()),plt.ylim(yy.min(), yy.max()),plt.subplot(1,2,2)
plt.contourf(xx, yy, Z_nonlinear, cmap='winter', alpha=0.8)
plt.scatter(X_test[:, 0], X_test[:, 1], c=y_pred, cmap='Spectral'),
plt.title('Gaussian Naïve Bayes-Testing'),plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),
plt.xlim(xx.min(), xx.max()),plt.ylim(yy.min(), yy.max()),plt.tight_layout()
plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa',
 'Versicolor', 'Virginica'])
cm_display.plot(),plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图 11.32 高斯朴素贝叶斯分类器的 Python 代码

## 推断

从本实验中可以得出以下推断：

- 从图 11.32 可以推断，“GaussianNB()”函数是从“sklearn.naive_bayes”库导入的，用于使用 IRIS 数据集构建分类器模型。网格函数用于显示分类器的决策边界。
- 图 11.33a 显示了高斯朴素贝叶斯分类器在训练和测试 IRIS 数据集上的决策边界。

图 11.33 高斯朴素贝叶斯在 IRIS 数据集上的结果。(a) 训练和测试数据的可视化。(b) 混淆矩阵

---

**图 11.29** IRIS 数据集的线性 SVM 结果。(a) 训练数据的可视化。(b) 测试数据的可视化。(c) 混淆矩阵

- 从图 11.30 可以推断，“rbf”非线性核用于 SVM 分类器建模，“gamma”值选择为 10。网格函数用于显示 SVM 分类器的决策边界。
- 图 11.31a 显示了 SVM 分类器在训练 IRIS 数据集上的决策边界。
- 图 11.31b 显示了测试 IRIS 数据集的预测输出，该输出位于每个类别的边界内。
- 图 11.31c 通过混淆矩阵确认预测结果与真实结果完全匹配。

```python
# Non-linear SVM Classifier using RBF kernel
import numpy as np
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn import metrics
iris = datasets.load_iris()
X = iris.data[:, 2:4]  # Input features only last two features for visualization
y = iris.target;# Output Label
x_train, x_test, y_train, y_test= train_test_split(X, y, test_size= 0.2, random_state=0)
SVM_nonlinear = SVC(kernel='rbf', gamma=10);#Train SVM with RBF kernel
SVM_nonlinear.fit(x_train, y_train)
# Create a mesh to plot decision boundaries
h = 0.01  # step size in the mesh
x_min, x_max = x_train[:, 0].min() - 1, x_train[:, 0].max() + 1
y_min, y_max = x_train[:, 1].min() - 1, x_train[:, 1].max() + 1
xx, yy = np.meshgrid(np.arange(x_min, x_max, h),np.arange(y_min, y_max, h))
# Plot decision boundary of non-linear SVM
Z_nonlinear = SVM_nonlinear.predict(np.c_[xx.ravel(), yy.ravel()])
Z_nonlinear = Z_nonlinear.reshape(xx.shape)
y_pred= SVM_nonlinear.predict(x_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure(),plt.contourf(xx, yy, Z_nonlinear, cmap='winter', alpha=0.8)
plt.scatter(x_train[:, 0], x_train[:, 1], c=y_train, cmap='plasma')
plt.title('Nonlinear SVM using RBF_Training'),plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),
plt.xlim(xx.min(), xx.max()),plt.ylim(yy.min(), yy.max()),plt.show()
plt.figure(),plt.contourf(xx, yy, Z_nonlinear, cmap='winter', alpha=0.8)
plt.scatter(x_test[:, 0], x_test[:, 1], c=y_pred, cmap='Spectral')
plt.title('Nonlinear SVM using RBF_Testing'),plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),
plt.xlim(xx.min(), xx.max()),plt.ylim(yy.min(), yy.max()),plt.show()
plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa',
 'Versicolor', 'Virginica'])
cm_display.plot(),plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图 11.30 非线性 SVM 分类器的 Python 代码

图 11.31 IRIS 数据集的非线性 SVM 结果。(a) 训练数据的可视化。(b) 测试数据的可视化。(c) 混淆矩阵

##### 11.4.7 K-近邻算法 (KNN)

K-近邻算法是一种机器学习算法，既可用于监督学习，也可用于无监督学习。KNN算法假设新数据与现有训练数据之间存在相似性，并将新数据归入与现有训练类别最相似的类别中。最初，KNN算法会存储所有训练数据，并根据新数据与训练数据之间的相似性对新数据进行分类。KNN是一种非参数方法；它不对底层数据做任何假设，也被称为“懒惰学习算法”，因为它不从训练数据中学习。该算法直接作用于输入数据集。在KNN算法的训练阶段，它会存储数据集；当获得新数据时，它会根据新数据与训练数据之间的相似性，将该数据分类到特定类别中。KNN算法的示意图如图11.34所示。从图11.34a可以看出，在训练阶段，输入数据或训练数据被存储起来。对于需要被分类到特定类别或类的新数据，会计算新数据与现有训练数据之间的相似性，如图11.34b所示，并基于相似性值进行操作。为此，会选择K个邻居，并计算新数据与这K个邻居之间的距离。如果来自特定类别的邻居（圈出的训练数据是最近的邻居）数量最多且最接近新数据，则将新数据分配给该特定类别，如图11.34c所示。由于使用K个邻居来将新数据分类到特定类别，因此该算法被命名为“K-近邻”（KNN）算法。

### KNN算法

KNN算法的步骤如下：

- 步骤1：选择邻居数K，以计算新数据与K个邻居之间的相似性。
- 步骤2：计算新数据与K个邻居之间的欧几里得距离或其他距离度量。
- 步骤3：将计算出的距离度量作为K个最近邻。
- 步骤4：统计这K个邻居中每个类别或类别的数据点数量。
- 步骤5：将新数据分配给邻居数量最多的那个类别或类别。
- 步骤6：对新数据重复步骤（2）至（5）。

KNN分类器建模可以使用不同的距离度量。它们包括：(1) 欧几里得距离，(2) 闵可夫斯基距离，(3) 曼哈顿距离，(4) 余弦距离，(5) 杰卡德距离，(6) 汉明距离等。不同距离度量的表达式见表11.1。

表11.1 KNN分类器的距离度量

| 序号 | 距离度量名称 | 数学表达式 | 意义 |
| :--- | :--- | :--- | :--- |
| 1. | 欧几里得 | $d(x,y) = \sqrt{\sum_{i=1}^{n}(x_i - y_i)^2}$ | 衡量欧几里得空间中两点之间的真实直线距离 |
| 2. | 闵可夫斯基 | $d(x,y) = (\sum_{i=1}^{n}|x_i - y_i|^p)^{1/p}$ | 一种用于实值向量空间的度量 |
| 3. | 曼哈顿 | $d(x,y) = \sum_{i=1}^{n}|x_i - y_i|$ | 对于高维数据集，此距离优于欧几里得距离 |
| 4. | 余弦 | $\cos(x,y) = \frac{\vec{x}.\vec{y}}{\|\vec{x}\| \|\vec{y}\|}$ | 通过两个向量之间夹角的余弦值来衡量，用于确定两个向量是否指向同一方向 |
| 5. | 杰卡德 | $d(x,y) = 1 - J(x,y) = 1 - \frac{|x \cap y|}{|x \cup y|}$ | 杰卡德方法考察两个数据集，并找出两个值都等于1的情况 |

###### 实验11.14：KNN分类器的实现

本实验讨论使用Python实现KNN分类器。使用“IRIS数据集”进行KNN分类器实验，特别考虑了“花瓣宽度”和“花瓣长度”特征。KNN分类器的Python代码见图11.35，其对应的仿真结果如图11.36所示。

### 推论

从本实验可以得出以下推论：

- 从图11.35可以推断，“KNeighborsClassifier”函数是从“sklearn.neighbors”库中导入的，用于使用IRIS数据集构建分类器模型。网格函数用于显示分类器的决策边界。

```python
# KNN Classifier
import numpy as np
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn import metrics
iris = datasets.load_iris()
X = iris.data[:, 2:4] # Input features only last two features for visualization
y = iris.target# Output Label
X_train, X_test, y_train, y_test= train_test_split(X, y, test_size= 0.2, random_state=0)
KNN= KNeighborsClassifier(n_neighbors=5, metric='euclidean', p=2 )
KNN.fit(X_train, y_train)
# Create a mesh to plot decision boundaries
h = 0.01 # step size in the mesh
x_min, x_max = X_train[:, 0].min() - 1, X_train[:, 0].max() + 1
y_min, y_max = X_train[:, 1].min() - 1, X_train[:, 1].max() + 1
xx, yy = np.meshgrid(np.arange(x_min, x_max, h),np.arange(y_min, y_max, h))
# Plot decision boundary of Gaussian Naive Bayes
Z_nonlinear = KNN.predict(np.c_[xx.ravel(), yy.ravel()])
Z_nonlinear = Z_nonlinear.reshape(xx.shape)
y_pred= KNN.predict(X_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure(figsize=(10,6)),plt.subplot(1,2,1),plt.contourf(xx, yy, Z_nonlinear, cmap='winter', alpha=0.8)
plt.scatter(X_train[:, 0], X_train[:, 1], c=y_train, cmap='plasma'),plt.title('KNN Classifier-Training'),
plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),plt.xlim(xx.min(), xx.max()),
plt.ylim(yy.min(), yy.max()),plt.subplot(1,2,2),
plt.contourf(xx, yy, Z_nonlinear, cmap='winter', alpha=0.8)
plt.scatter(X_test[:, 0], X_test[:, 1], c=y_pred, cmap='Spectral'),plt.title('KNN Classifier-Testing'),
plt.xlabel('Petal Length'),plt.ylabel('Petal Width'),plt.xlim(xx.min(), xx.max())
plt.ylim(yy.min(), yy.max()),plt.tight_layout(),plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa', 'Versicolor', 'Virginica'])
cm_display.plot(),plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图11.35 KNN分类器的Python代码

(a) 训练和测试数据的可视化

(b) 混淆矩阵

图11.36 IRIS数据集的KNN分类器结果。(a) 训练和测试数据的可视化。(b) 混淆矩阵

- 图11.36a显示了KNN分类器对训练和测试IRIS数据集的决策边界。这里使用“欧几里得”度量作为距离度量。
- 图11.36b通过混淆矩阵证实了预测结果与真实结果完全匹配。

##### 11.4.8 K-均值算法

K-均值聚类算法是一种无监督机器学习技术，用于数据分类和分割。无标签数据集根据“K”值被分组到不同的簇中。这里，K表示在聚类数据集过程中需要创建的预定义簇的数量。这是一种迭代方法，将无标签数据集分成K个不同的簇，使得每个数据集只属于一个具有相似属性的组。每个簇都有自己的中心，称为“质心”。K-均值聚类算法的目标是最小化数据点与其对应簇质心之间的距离。

### K-均值聚类算法

K-均值聚类算法的逐步方法如下：

- 步骤1：选择簇的数量（即K）。
- 步骤2：在给定的训练数据集中随机选择K个点，作为簇的初始质心。
- 步骤3：将每个数据点分配给其最近的质心，形成预定义的K个簇。
- 步骤4：计算方差并更新每个簇的新质心位置。
- 步骤5：重复步骤3，直到每个数据点都被分配到每个簇的新最近质心。
- 步骤6：如果发生任何重新分配，则转到步骤4。否则，停止分配过程，获得的质心即为每个簇的最终质心。

### K-均值聚类算法的图解

本节讨论K-均值聚类算法的图解。初始数据集称为“训练数据集”，如图11.37所示。然后，选择簇的数量为3，并在给定数据集中随机固定3个簇质心，如图11.37b所示。图11.37c显示了每个簇中随机质心向实际簇中心的移动。图11.37d显示了每个簇的最终质心。最终的聚类输出如图11.37e所示。可以使用肘部法则来确定给定数据集中的最佳簇数。该方法使用“簇内平方和”概念来获得最佳的“K”值。可以使用欧几里得、曼哈顿、闵可夫斯基等距离度量来寻找数据点与簇质心之间的间隔。

###### 实验11.15：K-均值聚类算法的实现

本实验讨论使用Python实现K-均值聚类算法。这里使用“IRIS数据集”，特别考虑了“花瓣宽度”和“花瓣长度”特征。K-均值聚类的Python代码见图11.38，其对应的仿真结果如图11.39所示。

## 推断

从本实验中可以得出以下推断：

-   从图11.38可以推断，“KMeans”函数是从“sklearn.cluster”库导入的，用于为IRIS数据集聚类模型。“scatter”函数用于显示IRIS特征向量。

```python
# K-means clustering algorithm
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.cluster import KMeans
iris = datasets.load_iris()
X = iris.data[:, 2:4] # Input features only last two features for visualization
y = iris.target;# Output Label
KmC= KMeans(n_clusters=3, init='k-means++', random_state=0 )
y_pred=KmC.fit_predict(X)
plt.scatter(X[y_pred == 0, 0], X[y_pred == 0, 1], s = 100, c = 'blue', label = 'Setosa')
plt.scatter(X[y_pred == 1, 0], X[y_pred == 1, 1], s = 100, c = 'green', label = 'Versicolor')
plt.scatter(X[y_pred == 2, 0], X[y_pred == 2, 1], s = 100, c = 'red', label = 'Virginica')
plt.scatter(KmC.cluster_centers_[:, 0], KmC.cluster_centers_[:, 1], s = 300, c = ['black'], label = 'Centroid'),plt.title('Kmeans Clustering Output'),plt.xlabel('Petal Length'),plt.ylabel('Petal Width')
plt.legend(),plt.show()
```

图11.38 K-means聚类的Python代码

图11.39 IRIS数据集的K-means聚类结果

-   聚类数（K），“n_clusters”被选择为3。“K-means++”是一种质心初始化方法，通过智能选择初始聚类质心来改进K-means算法。
-   图11.39展示了IRIS数据集K-means聚类的最终输出。从该图可以推断，聚类数被选择为3，K-means聚类算法的输出将输入数据集划分为三组聚类。

##### 11.4.9 随机森林算法

随机森林是一种监督机器学习算法，可用于分类和回归。随机森林算法的基本概念基于集成学习。它是将多个分类器组合起来以解决复杂问题并提高模型性能的过程。随机森林的名称表明它是一个包含多个决策树的分类器，这些决策树作用于给定数据集的不同子集，并通过取平均值来提高该数据集的预测准确性。也就是说，决策树算法包含单棵树，而随机森林则从每棵决策树获取预测结果，并基于预测的多数投票给出最终输出。因此，森林中树的数量越多，准确性越高，并能防止过拟合问题。随机森林算法的框图如图11.40所示。

从图11.40可以观察到，输入数据集被划分为M个训练集，每个训练集都应用于决策树算法。每棵决策树的输出用于多数投票以识别类别。多数类别将成为随机森林算法的最终输出。

图11.40 随机森林算法流程图

## 优点

1.  随机森林算法可用于解决分类和回归问题。
2.  它被认为是非常准确和稳健的模型，因为它使用大量的决策树进行预测。
3.  它取所有决策树预测的平均值，消除了偏差。因此，它不影响过拟合问题。
4.  它可以处理缺失值。处理缺失值有两种方法：(a) 使用中位数替换连续变量，(b) 计算缺失值的邻近加权平均值。
5.  随机森林算法可用于特征选择。

## 缺点

1.  随机森林的计算复杂度更高。也就是说，它在进行预测时非常慢，因为使用了大量的决策树进行预测。森林中的所有树都必须对相同的输入进行预测，然后执行多数投票。因此，这是一个耗时的过程。
2.  与决策树相比，该模型难以解释。与决策树相比，预测可以轻松做出。

###### 实验11.16：用于分类的随机森林算法

本实验讨论了使用随机森林算法进行图像分类。对于图像分类，输入数据集采用IRIS数据。实现上述任务的Python代码如图11.41所示，其相应输出如图11.42所示。

## 推断

从本实验中可以观察到以下推断：

-   从图11.41可以明显看出，这里使用“RandomForestClassifier”命令来构建模型。“n_estimators = 10”表示用于此模型构建的决策树数量为10，并且在决策树算法中考虑了“entropy”作为信息增益。
-   随机森林算法的混淆矩阵如图11.42所示，表明输入数据集包含三个不同类别的输入。

###### 实验11.17：用于回归的随机森林算法

机器学习中的随机森林回归是一种集成方法；它使用多个决策树和一种称为Bootstrap和Aggregation的技术，通常称为“bagging”。集成学习方法有多种类型：(1) Bagging或Bootstrap Aggregating，(2) Boosting，和(3) Stacking。Bagging方法涉及在训练数据的随机子集上训练多个模型。各个模型的预测通过平均来组合，以获得最终预测。Boosting方法涉及训练一系列模型，其中每个后续模型处理前一个模型产生的错误。最终预测使用加权投票机制组合预测结果。Stacking涉及将一组模型的预测作为另一个模型的输入特征。第二层模型做出最终预测。

本实验涉及使用Python的基于随机森林回归的机器学习技术。在本实验中，输入数据采用“Position_Salaries.csv”，其中包含职位、级别和薪资信息。然而，仅考虑两个参数（级别和薪资）进行随机森林回归建模。用于执行随机森林回归建模的Python代码如图11.43所示，其仿真结果如图11.44所示。

```python
# Random forest algorithm for classification
from sklearn.datasets import load_iris
from sklearn.ensemble import RandomForestClassifier
from matplotlib import pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn import metrics
iris = load_iris()
X = iris.data
y = iris.target
x_train, x_test, y_train, y_test= train_test_split(X, y, test_size= 0.25, random_state=0)
#Random forest
clf= RandomForestClassifier(n_estimators= 10, criterion="entropy")
clf.fit(x_train, y_train)
y_pred= clf.predict(x_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa', 'Versicolor', 'Virginica'])
cm_display.plot().plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图11.41 随机森林分类器的Python代码

图11.42 IRIS数据集随机森林算法的混淆矩阵

```python
# Random Forest Regression
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
data_set= pd.read_csv('Position_Salaries.csv')
Id_x=data_set.iloc[:, 1:2].values; # Independent Variable
D_y=data_set.iloc[:, 2].values;# Dependent Variable
RF_regressor = RandomForestRegressor(n_estimators=10, random_state=0, oob_score=True)
RF_regressor.fit(Id_x, D_y)
plt.plot(Id_x, D_y, marker='o', color="red")
plt.plot(Id_x, RF_regressor.predict((Id_x)), marker='d', color="blue")
plt.legend(['Original','Predicted']),plt.title("Random Forest Regression")
plt.xlabel("Position Levels"),plt.ylabel("Salary")
plt.tight_layout()
```

图11.43 随机森林回归的Python代码

图11.44 仿真结果

## 推断

从本实验中可以得出以下推断：

-   从图11.43可以观察到，“*RandomForestRegressor*”命令用于建模随机森林回归器。“*n_estimators = 10*”表示用于此模型构建的决策树数量为10，“*oob_score*”是袋外分数或OOB分数，用于估计模型的泛化性能。OOB分数主要用于袋外算法以验证袋外算法。
-   从图11.44可以观察到，随机森林回归器的预测输出与实际输入数据一致。

##### 11.4.10 AdaBoost 算法

AdaBoost 是 Adaptive Boosting 的缩写，是一种用于分类和回归任务的机器学习算法。它采用集成学习过程，在训练数据集上迭代训练弱分类器，每个后续分类器都会赋予被错误分类的数据点更高的权重。AdaBoost 模型的最终输出是通过组合所有用于训练的弱分类器，并根据其性能指标（如准确率）赋予模型相应的权重来决定的。准确率最高的模型被赋予最高权重，准确率最低的模型则被赋予最低权重。AdaBoost 分类器的示意图如图 11.45 所示。从图 11.45 可以观察到，初始训练数据的大小是相同的，它作为“分类器-1”的输入。从分类器-1 的输出中，被错误分类的训练数据被加权后作为“分类器-2”的输入。被错误分类的加权数据的大小大于正确分类的输入数据。分类器-2 的被错误分类的加权训练数据在输入下一个分类器（即分类器-3）之前会进一步加权。从图 11.45 可以看出，分类器-2 的被错误分类的加权训练数据的大小大于之前正确分类的数据。在分类器-N 的最后阶段，只有一个输入训练数据大于其他训练数据，因为在前一个分类器的输出中，只有一个输入数据被错误分类，而该训练数据本身被进一步加权，这可以在图 11.45 中看到。

AdaBoost 算法结合了许多弱机器学习分类器模型，以创建一个强大的分类模型。AdaBoost 分类器的分步方法如下：

**步骤 1：** 初始化权重。

让我们考虑包含“$n$”个数据点的训练数据集的输入和输出对，它们由 $D = \{(X_i, y_i)\}_{i=1}^n$ 给出，这些数据点被均匀加权为 $\omega_i = \frac{1}{n}$。

**步骤 2：** 训练弱分类器。

假设有“$N$”个弱分类器 $\{C_k\}$，所有这些弱分类器都使用均匀加权的训练数据集进行训练。

**步骤 3：** 在步骤 2 的训练过程之后，使用以下公式计算每个弱分类器的错误率（$\varepsilon_k$）：

$$\varepsilon_k = \sum_{C_k(X_i) \neq y_i} \frac{\omega_i}{\sum_{X_i} \omega_i}, \quad 1 \leq i \leq n \quad (11.16)$$

**步骤 4：** 根据步骤 (3) 获得的错误率，计算弱分类器对集成输出的权重（$\alpha_k$）为：

$$\alpha_k = \log \left( \frac{1 - \varepsilon_k}{\varepsilon_k} \right) \quad (11.17)$$

**步骤 5：** 最后，对应于每个 $X_i$ 的权重 $\omega_i$ 的分布（将用作下一个弱分类器的训练数据）会按比例调整，调整比例与样本被正确估计的概率成正比，与弱分类器的错误率（$\varepsilon_k$）成反比。

**步骤 6：** AdaBoost 分类器的最终输出定义为

$$\hat{y}(X) = \sum_{k=1}^N \left[ \alpha_k \left( C_k(X) = l \right) \right] \quad (11.18)$$

实验 11.18：用于 IRIS 数据分类的 AdaBoost 分类器算法

本实验讨论了使用 AdaBoost 算法进行图像分类。对于图像分类，输入数据集被视为 IRIS 数据。实现上述任务的 Python 代码如图 11.46 所示，其相应输出如图 11.47 所示。

**推论**

从本实验中可以观察到以下推论：

- 图 11.46 显示，此处使用“AdaBoostClassifier”命令来构建模型。
- 随机森林算法的混淆矩阵如图 11.47 所示，这表明输入数据集包含三个不同类别的输入。

```python
# AdaBoostClassifier
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.model_selection import train_test_split
from sklearn.ensemble import AdaBoostClassifier
from sklearn import metrics
iris = datasets.load_iris()
X = iris.data
y = iris.target;# Output Label
X_train, X_test, y_train, y_test= train_test_split(X, y, test_size= 0.2, random_state=0)
ADB=AdaBoostClassifier()
ADB.fit(X_train, y_train)
y_pred= ADB.predict(X_test)
cm = metrics.confusion_matrix(y_test, y_pred)
plt.figure()
cm_display = metrics.ConfusionMatrixDisplay(confusion_matrix = cm, display_labels = ['Setosa',
'Versicolor', 'Virginica'])
cm_display.plot(),plt.title('Confusion Matrix'),plt.xlabel('Predicted Output')
plt.ylabel('True Output'),plt.show()
```

图 11.46 AdaBoost 分类器的 Python 代码

图 11.47 IRIS 数据集 AdaBoost 的混淆矩阵

#### 11.5 降维

降维是一种用于减少数据集中特征数量的方法。减少后的特征数量足以表示实际数据集的信息。它也可以定义为“将高维数据集转换为低维数据集的过程，同时确保其提供相似的信息”。在机器学习中，高维数据指的是具有大量特征的数据。因此，维度灾难是机器学习中的一个常见问题，随着特征数量的增加，模型的性能会减弱。同时，模型的复杂性也会随着特征数量的增加而增加。这还可能导致过拟合，即模型过于紧密地拟合训练数据，无法很好地泛化到新数据。

降维方法在机器学习中被广泛用于在解决分类和回归问题时获得更合适的预测模型。降维技术主要分为特征选择和降维。有几种选择特征的方法：缺失值比率、低方差过滤器、高相关性过滤器、随机森林、后向特征提取和前向特征选择。降维可以通过基于成分或因子的方法以及基于投影的方法来实现。基于成分或因子的降维方法包括因子分析、主成分分析（PCA）和独立成分分析（ICA）。一些基于投影的降维方法包括 ISOMAP（等距映射）、t-SNE（t-分布随机邻域嵌入）和 UMAP（均匀流形近似与投影）。

##### 11.5.1 特征选择

从数据集中选择相关特征的子集并排除不相关特征的过程称为特征选择。在数据集中选择相关特征在构建高精度模型方面起着重要作用。从输入数据集中选择最优特征的过程称为特征选择。有三种可能的方法可用于特征选择：（1）过滤法，（2）包装法，和（3）嵌入法。在过滤法中，数据集中的不相关特征被过滤掉，只保留相关特征。最常用的过滤方法包括相关性、卡方检验、方差分析（ANOVA）、信息增益等。在包装法中，将一些特征作为机器学习算法的输入并评估其性能。如果性能提高，则添加这些特征；否则，将它们从列表中移除。这种方法比过滤法更准确，但更复杂。包装法的一些例子包括前向选择、后向选择和双向消除。嵌入法在不同的训练迭代中使用特征，并评估每个特征的重要性。如果使用的特征具有一定的重要性，则将该特征添加到特征选择列表中，否则不包含在特征选择列表中。嵌入法的例子包括 LASSO、弹性网络、岭回归等。

##### 11.5.2 特征提取

特征提取是一种将高维空间输入数据转换为低维空间的算法。换句话说，特征提取算法涉及通过组合或转换原始特征来创建新特征。

输入数据的特征。特征提取算法的最终目标是在一个更低维的空间中创建一组能够捕捉原始数据本质的特征。一些广泛使用的特征提取方法包括主成分分析（PCA）、线性判别分析（LDA）、核主成分分析（Kernel PCA）、二次判别分析、自编码器以及t-分布随机邻域嵌入（t-SNE）等。

##### 11.5.3 主成分分析（PCA）

主成分分析是一种用于降维的无监督机器学习算法。它是一个统计过程，通过正交变换将数据的相关特征转换为一组线性不相关的特征。正交变换后的特征输出被称为“主成分”。PCA是探索性数据分析和预测建模中最常用的工具之一。PCA试图找到一个低维曲面来投影高维数据。它通过考虑每个属性的方差来工作，因为高方差属性通常能很好地显示类别之间的区分，并且它降低了维度。同时，它保留了重要的属性，去除了最不重要的属性。PCA算法的流程图如图11.48所示。

###### 实验11.19：使用PCA进行降维

本实验讨论了使用Python对IRIS数据集实现主成分分析。IRIS数据集包含四个特征：花萼长度、花萼宽度、花瓣长度和花瓣宽度。使用PCA进行降维的Python代码如图11.49所示，其仿真结果如图11.50所示。

```python
# Dimensionality Reduction using PCA
from sklearn import datasets
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
import seaborn as sns # to plot the heat maps
import matplotlib.pyplot as plt
iris = datasets.load_iris();#Load the Dataset
#Convert the dataset into a pandas data frame
df = pd.DataFrame(iris['data'], columns = iris['feature_names'])
print('Input Features:'),print(df.head())#display the head of the dataset
scalar = StandardScaler() #Standardize the features
scaled_data = pd.DataFrame(scalar.fit_transform(df)) #scaling the data
print('Scaled Features:'),print(scaled_data)
#Check the Correlation between input features (before PCA)
plt.figure(figsize=(8,3)),plt.subplot(1,2,1),sns.heatmap(scaled_data.corr())
plt.title('Correlated features before PCA ')
pca = PCA(n_components = 4);#Applying PCA
pca.fit(scaled_data);# PCA Model
```

图11.49 PCA的Python代码

### 推断

从本实验可以得出以下推断：

- 从图11.49可以推断，本实验使用了“sklearn”库，并导入了“StandardScaler”和“PCA”Python命令，分别用于标准化数据集和获取数据集的主成分。可以通过更改Python命令“PCA(n_components = 4)”中的“n_components”值来实现降维。
- 图11.50展示了使用PCA进行降维过程中不同阶段的输入特征。图11.50a显示了包含四个特征的输入特征。图11.50b、c显示了缩放后和PCA处理后的特征值。图11.50d证实了与缩放特征的相关性相比，PCA特征之间的相关性为零。这些高度相关的特征可用于进一步的图像处理应用，如图像分类、目标检测等。

图11.50 IRIS数据集的PCA仿真结果。(a) 输入特征。(b) 缩放后的特征。(c) PCA特征。(d) PCA前后的特征相关性

##### 11.5.4 线性判别分析（LDA）

LDA与PCA类似，但它具有找到能够最大化输入特征方差的分量轴的能力。同时，它最大化了多个类别之间的分离间隔。LDA是一种使用输出标签的转换技术；因此，它通常是一种监督学习方法。

###### 实验11.20：使用LDA进行降维

本实验讨论了使用Python对IRIS数据集实现线性判别分析。IRIS数据集包含四个特征：花萼长度、花萼宽度、花瓣长度和花瓣宽度。使用LDA进行降维的Python代码如图11.51所示，其仿真结果如图11.52所示。

```python
# Dimensionality Reduction using LDA
from sklearn import datasets
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis as LDA
import seaborn as sns # to plot the heat maps
import matplotlib.pyplot as plt
iris = datasets.load_iris();#Load the Dataset
y = iris.target
#Convert the dataset into a pandas data frame
df = pd.DataFrame(iris['data'], columns = iris['feature_names'])
print('Input Features:'),print(df)#display the head of the dataset
scalar = StandardScaler() #Standardize the features
scaled_data = pd.DataFrame(scalar.fit_transform(df)) #scaling the data
print('Scaled Features:'),print(scaled_data)
#Check the Correlation between input features (before LDA)
plt.figure(figsize=[8,3]),plt.subplot(1,2,1),sns.heatmap(scaled_data.corr())
plt.title('Correlated features before LDA')
lda = LDA(n_components = 2);#Applying LDA
data_lda = lda.fit_transform(scaled_data,y)
data_lda = pd.DataFrame(data_lda,columns=['LDA1','LDA2'])
print('LDA Features:'),print(data_lda)
#Check Correlation between features after LDA
plt.subplot(1,2,2),sns.heatmap(data_lda.corr())
plt.title('Correlated features after LDA')
```

图11.51 LDA的Python代码

图11.52 IRIS数据集的LDA仿真结果。(a) 输入特征。(b) 缩放后的特征。(c) LDA特征。(d) LDA前后的特征相关性

### 推断

从本实验可以得出以下推断：

- 从图11.51可以推断，本实验使用了“sklearn”库，并导入了“StandardScaler”和“LDA”Python命令，分别用于标准化数据集和获取数据集的LDA分量。
- 可以通过更改Python命令“LDA(n_components = 2)”中的“n_components”值来实现降维。然而，“n_components”的值必须小于数据集中的类别数。IRIS数据集包含三个类别，因此选择LDA分量数为2。
- 图11.52展示了使用LDA进行降维过程中不同阶段的输入特征。图11.52a显示了包含四个特征的输入特征。
- 图11.52b、c显示了缩放后和LDA处理后的特征值。图11.52d证实了与缩放特征的相关性相比，LDA特征之间的相关性为零。
- 这些高度相关的特征可用于进一步的图像处理应用，如图像分类、目标检测等。

##### 11.5.5 核主成分分析

核主成分分析（KPCA）是传统PCA的一种扩展算法。它用于在核函数的帮助下降低非线性数据集的维度，这些核函数隐式地将输入映射到高维特征空间。核函数是在高维特征空间中计算图像数据点之间点积的函数，而无需知道数据在该空间中的坐标。核主成分分析的计算步骤如下：

**步骤1：** 选择核函数：根据数据集的属性选择合适的核函数。

**步骤2：** 计算核矩阵：使用选定的核函数，计算数据集中数据点之间的成对相似度。结果矩阵将是一个对称的半正定矩阵。

**步骤3：** 选择特征值和特征向量：最大的特征值和前“k”个特征向量是给定输入数据集的主要分量，也是给定数据集的降维表示。

###### 实验11.21：使用核主成分分析进行降维

本实验讨论了使用Python对IRIS数据集实现核主成分分析。IRIS数据集包含四个特征：花萼长度、花萼宽度、花瓣长度和花瓣宽度。使用核主成分分析进行降维的Python代码如图11.53所示，其仿真结果如图11.54所示。

### 推断

从本实验可以得出以下推断：

- 从图11.53可以推断，本实验使用了“sklearn”库，并导入了“StandardScaler”和“KernelPCA”Python命令，分别用于标准化数据集和获取数据集的KPCA分量。可以通过更改Python命令“KernelPCA(n_components = 2, kernel = ‘rbf’)”中的“n_components”值来实现降维。
- 图11.54展示了使用KPCA进行降维过程中不同阶段的输入特征。图11.54a显示了包含四个特征的输入特征。图11.54b、c显示了缩放后和KPCA处理后的特征值。图11.54d证实了与缩放特征的相关性相比，KPCA特征之间的相关性为零。这些高度相关的特征可用于进一步的图像处理应用，如图像分类、目标检测等。

#### 11.6 深度学习算法

深度学习是机器学习的一个子集，它基于人工神经网络架构。人工神经网络（ANN）使用称为神经元的互连节点层，这些节点协同工作以处理输入数据并从中学习。ANN由一个输入层、一个隐藏层和一个输出层组成，而深度神经网络由一个输入层、多个隐藏层和一个输出层组成。每个神经元从前一层的神经元或输入层接收输入。

## 使用核主成分分析进行降维

```python
from sklearn import datasets
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import KernelPCA
import seaborn as sns # to plot the heat maps
import matplotlib.pyplot as plt

iris = datasets.load_iris();#Load the Dataset
y = iris.target

#Convert the dataset into a pandas data frame
df = pd.DataFrame(iris['data'], columns = iris['feature_names'])
print('Input Features:'),print(df)#display the head of the dataset

scalar = StandardScaler() #Standardize the features
scaled_data = pd.DataFrame(scalar.fit_transform(df)) #scaling the data
print('Scaled Features:'),print(scaled_data)

#Check the Correlation between input features (before KPCA)
plt.figure(figsize=[8,3]),plt.subplot(1,2,1),sns.heatmap(scaled_data.corr())
plt.title('Correlated features before Kernel PCA')

kpca = KernelPCA(n_components = 2,kernel = 'rbf');#Applying Kernel PCA
data_kpca = kpca.fit_transform(scaled_data,y)
data_kpca = pd.DataFrame(data_kpca,columns=['KPCA1','KPCA2'])
print('Kernel PCA Features:'),print(data_kpca)

#Check Correlation between features after KPCA
plt.subplot(1,2,2),sns.heatmap(data_kpca.corr())
plt.title('Correlated features after Kernel PCA')
```

**图 11.53** 核主成分分析的Python代码

层。一个神经元的输出成为网络下一层其他神经元的输入，这个过程持续进行，直到最后一层产生网络输出。神经网络层通过一系列非线性变换来转换输入数据，使网络能够学习输入数据的复杂表示。深度学习网络的基础是人工神经网络。人工神经网络的架构如图11.55所示。从该图中可以观察到，神经网络架构由输入层、隐藏层和输出层组成。输入层是神经网络架构的第一层；它从外部源接收输入并将其传输到隐藏层。隐藏层是人工神经网络的第二层；它从输入层或前一层获取信息，计算加权总和，并将结果传输到下一层。来自前一层的每个输入的权重通过为每个输入分配不同的权重来进行或多或少的优化。这些权重随后在训练过程中进行调整，以增强模型的性能。图11.55中的每个圆圈代表一个人工神经元，也称为单元。完整的人工神经网络由排列在一系列层中的人工神经元组成。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_800_0.png)

图 11.54 IRIS数据集的核主成分分析仿真结果。(a) 输入特征。(b) 标准化后的特征。(c) 核主成分分析特征。(d) 核主成分分析前后的特征相关性

![](img/f88e6a966edb922bd0b2ae87662c6c4b_800_1.png)

图 11.55 人工神经网络架构

深度学习模型能够自动从数据中学习特征，这些学习到的特征非常适合图像处理应用，如图像识别、语音识别、目标检测等。深度学习模型中最广泛使用的架构是前馈神经网络、卷积神经网络和循环神经网络。

##### 11.6.1 前馈神经网络

前馈神经网络是许多其他神经网络的核心，如卷积神经网络、循环神经网络等。从输入产生某种输出以进行某种预测的过程被称为“前馈”。前馈神经网络在网络架构中没有反馈回路或连接。它有一个输入层、隐藏层和一个输出层。神经网络的重要术语如下：

**激活函数：** 激活函数用于向网络引入非线性，使其能够学习和建模复杂的数据模式。常用的激活函数有sigmoid、tanh、ReLU和Leaky ReLU。

**训练过程：** 训练前馈神经网络涉及调整神经元的权重，以最小化预测输出与真实输出之间的误差。这个过程通常使用反向传播和梯度下降方法来执行。前馈神经网络的训练阶段包括前向传播、损失计算、反向传播和权重优化。

**前向传播：** 在前向传播过程中，输入数据通过网络传递，并计算输出。

**损失计算：** 在损失计算过程中，使用损失函数（如回归问题的均方误差和分类问题的交叉熵）来计算损失或误差。

**反向传播过程：** 在反向传播过程中，损失通过网络反向传播以更新神经网络的权重。

**神经网络权重的优化** 由基于损失函数的梯度下降方法完成。梯度下降方法是一种优化算法，用于以迭代方式最小化误差函数，以在负梯度方向上更新权重。梯度下降方法的变体包括批量梯度下降、随机梯度下降、小批量梯度下降等。

**批量梯度下降：** 批量梯度下降方法在计算整个数据集的梯度后更新权重。

**随机梯度下降** 为每个训练样本单独更新权重。

**小批量梯度下降** 在计算一小批训练样本的梯度后更新权重。

训练过程之后，前馈神经网络的评估基于准确率、精确率、召回率、F1分数和混淆矩阵等指标。

## 前馈神经网络的实现

本实验讨论了用于图像分类任务的前馈神经网络的Python实现。在此实现中，使用TensorFlow和Keras来构建、训练和评估一个神经网络模型，以对MNIST数据集中的手写数字进行分类。

**TensorFlow：** TensorFlow是Google开发的一个开源机器学习库。TensorFlow用于构建和训练深度学习模型，因为它简化了计算图的创建以及在各种硬件平台上的高效执行。TensorFlow本质上是一个使用数据流图进行数值计算的软件库，数据流图包含节点和边。图中的节点表示数学运算，而图中的边表示在它们之间传递的多维数据数组，称为“张量”。让我们考虑一个TensorFlow图，如图11.56所示。在该图中，“multiply”是一个节点，表示乘法运算，x和y是输入边或张量，z是结果边或张量。这种灵活的架构允许我们通过单一的应用程序编程接口将计算部署到PC、服务器或移动设备上的一个或多个CPU或GPU。

TensorFlow中的重要术语如下：

1.  **计算图：** 它是一系列排列成节点图的TensorFlow操作。运行计算图就是评估节点，它应该在会话中运行计算图。计算图使用“node = tensorflow.constant(10, dtype=tf.int32)” Python命令创建。
2.  **会话：** 它总结了TensorFlow运行时的控制和状态。要运行计算图，必须使用“ss = tensorflow.Session()”创建“会话”，在计算图执行后，必须使用“ss.close()”关闭会话。
3.  **变量：** TensorFlow有变量节点，用于保存可变数据。这些变量用于保存和更新训练模型的参数。变量是包含张量的内存缓冲区。它必须在训练期间和之后显式初始化并保存到磁盘。常量和变量的区别在于，常量值存储在图中，其值在图加载的任何地方都会被复制，而变量是单独存储的，可能存在于参数服务器上。可以使用“tensorflow.Variable()”命令创建变量。
4.  **占位符：** 图可以被参数化以接受外部输入，称为“占位符”。占位符是稍后提供值的承诺。在评估涉及占位符节点的图时，会向会话的run方法传递一个feed_dict参数，以指定为占位符提供具体值的张量。“tensorflow.placeholder()”命令创建一个占位符。

## Keras

它是一个用于构建和训练神经网络的高级且用户友好的API。它是一个基于Python构建的开源库，运行在TensorFlow之上。它的开发旨在实现快速实验和迭代，并降低了深度学习的入门门槛。

## 序列模型

序列模型是用于构建简单前馈神经网络架构的层的线性堆栈。序列模型代表了一种创建神经网络的直接方式，其中每一层按顺序堆叠，数据按顺序流经每一层。由于数据流的顺序性，它更适合设计前馈神经网络。在前馈神经网络中，数据或信息以固定顺序通过各层，从输入层经过隐藏层到输出层。以下Python命令可用于构建前馈神经网络，它们是：

**Sequential():** 此函数初始化一个空的序列模型，它从TensorFlow和Keras导入。

**Flatten():** 此函数表示展平层，它将2D图像转换为1D数组。

**Dense():** 此函数表示全连接层，它根据输入和激活函数指定第一层中的单元或神经元数量。通常第一层的激活函数将是“ReLU”。假设全连接层用于输出层，具有多个输出神经元。对于多分类任务，通常首选“softmax”激活函数。

###### 实验11.22：使用序列模型的前馈神经网络

本实验涉及使用序列模型实现用于MNIST数据分类的前馈神经网络。它演示了使用TensorFlow和Keras构建、训练和测试MNIST数据分类网络的过程。第一步，加载MNIST数据集，并通过将像素值缩放到0和1的范围内进行归一化。模型架构使用序列表示，由展平层和全连接层组成。使用序列模型构建前馈神经网络的Python代码如图11.57所示，其仿真结果如图11.58所示。

## 推断

从图11.57可以得出以下推断：

- 导入了“*TensorFlow*”和“*Keras*”库。同时，在序列模型中，导入了Input、Flatten和Dense等层来创建前馈神经网络。
- 导入了“*Adam*”优化器和“*SparseCategoricalCrossentropy*”损失函数，用于训练模型以更新权重。
- 加载了MNIST数据集，用于前馈神经网络模型的训练和评估。
- 使用“*Sequential*”命令创建一个空的前馈神经网络模型。Flatten层用于展平输入图像，使用Dense层创建了两个隐藏层，神经元数量分别为512和128，并且在两个隐藏层的构建中都使用了“*ReLU*”激活函数。输出层使用Dense创建，输出神经元数量为10，因为MNIST数据集包含10个数字（0-9）手写字符，并且使用了“Sigmoid”激活函数。
- 使用“compile”Python命令对构建的模型进行编译，指定了“Adam”优化器、“*SparseCategoricalCrossentropy*”损失函数和“*SparseCategoricalAccuracy*”性能度量函数。
- 使用“fit”和“evaluate”命令分别对模型进行训练和测试。

从图11.58可以得出以下推断：

- 该模型是一个序列模型，包含一个Flatten层和三个Dense层，其中两个是隐藏层，最后一个是输出层。
- 测试准确率为98%，测试损失为8%。
- 从模型摘要中，可以观察到每一层的输出大小以及每一层的参数数量。

```python
# 使用序列模型的前馈神经网络
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Input, Dense, Flatten
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.losses import SparseCategoricalCrossentropy
from tensorflow.keras.metrics import SparseCategoricalAccuracy
mnist = tf.keras.datasets.mnist;# 加载MNIST数据集
(x_train, y_train), (x_test, y_test) = mnist.load_data()
x_train, x_test = x_train / 255.0, x_test / 255.0; # 归一化数据集
# 定义序列模型
FNN = Sequential([
    Input(shape=(28, 28)),  # 将输入形状定义为第一层
    Flatten(),  # 展平输入
    Dense(units=512, activation='relu'), # 隐藏层1
    Dense(units=128, activation='relu'), # 隐藏层2
    Dense(units=10, activation='softmax') # 输出层
])
FNN.compile(optimizer=Adam(),loss=SparseCategoricalCrossentropy(),
            metrics=[SparseCategoricalAccuracy()]);# 编译模型
FNN.fit(x_train, y_train, epochs=10);# 训练阶段
test_loss, test_acc = FNN.evaluate(x_test, y_test); # 测试或评估阶段
print(f'\n测试准确率: {test_acc}');print(f'\n测试损失: {test_loss}')
print('模型摘要:'),FNN.summary()
```

**图11.57** 使用序列模型创建前馈神经网络

![](img/f88e6a966edb922bd0b2ae87662c6c4b_805_0.png)

**图11.58** 仿真结果

###### 实验11.23：使用函数式模型的前馈神经网络

本实验涉及使用函数式模型实现用于MNIST数据分类的前馈神经网络。它演示了使用TensorFlow和Keras构建、训练和测试MNIST数据分类网络的过程。第一步，加载MNIST数据集，并通过将像素值缩放到0和1的范围内进行归一化。模型架构使用函数式模型表示，由展平层和全连接层组成。使用函数式模型构建前馈神经网络的Python代码如图11.59所示，其仿真结果如图11.60所示。

## 推断

从图11.59可以得出以下推断：

- 导入了“TensorFlow”和“Keras”库。同时，导入了input、flatten和dense等层来创建前馈神经网络。
- 加载并归一化了MNIST数据集，用于前馈神经网络模型的训练和评估。
- 导入并使用了“to_categorical”命令，用于创建一个二进制值矩阵，其列数等于数据中的类别数。例如，在MNIST数据集中，输出标签从0到9变化。此命令将单个输出标签转换为1x10的数组，其中对应于实际输出标签的位置为1，其他元素为零。
- 最初，使用“Input”、“Flatten”、“Dense”和“Dense”命令创建了输入层、展平层、隐藏层和输出层。最后，使用“Model”命令构建前馈神经网络模型。
- 创建了两个隐藏层，神经元大小分别为128和64。
- 创建了一个输出层，神经元大小为10，用于10类分类任务。
- 使用“compile”Python命令对构建的模型进行编译，指定了“Adam”优化器、“SparseCategoricalCrossentropy”损失函数和“SparseCategoricalAccuracy”性能度量函数。
- 使用“fit”和“evaluate”命令分别对模型进行训练和测试。

从图11.60可以得出以下推断：

- 函数式模型包含一个展平层和三个全连接层，其中两个是隐藏层，最后一个是输出层。
- 测试准确率为97.6%，测试损失为9%。

```python
import tensorflow as tf
from tensorflow.keras.layers import Input, Dense, Flatten
from tensorflow.keras.models import Model
from tensorflow.keras.utils import to_categorical
mnist = tf.keras.datasets.mnist;# 加载MNIST数据集
(x_train, y_train), (x_test, y_test) = mnist.load_data()
x_train, x_test = x_train / 255.0, x_test / 255.0; # 归一化数据集
y_train = to_categorical(y_train, num_classes=10)
y_test = to_categorical(y_test, num_classes=10)
# 定义输入层
input_layer = Input(shape=(28, 28))
flatten_layer=Flatten()(input_layer)
# 创建隐藏层1
hidden_layer = Dense(units=128, activation='relu')(flatten_layer)
# 创建隐藏层2
hidden_layer1 = Dense(units=64, activation='relu')(hidden_layer)
# 创建输出层
output_layer = Dense(units=10, activation='softmax')(hidden_layer1)
# 定义模型
FNN = Model(inputs=input_layer, outputs=output_layer)
# 编译模型并指定损失函数、优化器等
FNN.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
FNN.fit(x_train, y_train, epochs=10);# 训练阶段
test_loss, test_acc = FNN.evaluate(x_test, y_test); # 测试或评估阶段
print(f'\n测试准确率: {test_acc}'),print(f'\n测试损失: {test_loss}')
print('模型摘要:')
FNN.summary()
```

**图11.59** 使用函数式模型创建前馈神经网络

测试准确率：0.9764000177383423
测试损失：0.0987013652920723
模型摘要：
模型："functional_1"

| 层（类型） | 输出形状 | 参数数量 |
|---|---|---|
| input_layer (InputLayer) | (None, 28, 28) | 0 |
| flatten (Flatten) | (None, 784) | 0 |
| dense (Dense) | (None, 128) | 100,480 |
| dense_1 (Dense) | (None, 64) | 8,256 |
| dense_2 (Dense) | (None, 10) | 650 |

总参数：328,160 (1.25 MB)
可训练参数：109,386 (427.29 KB)
不可训练参数：0 (0.00 B)
优化器参数：218,774 (854.59 KB)

图 11.60 仿真结果

- 从模型摘要中，可以观察到各层的输出尺寸以及各层的参数数量。

##### 11.6.2 卷积神经网络

卷积神经网络（CNN）是一种特别适合分析图像和视频的深度学习模型。CNN之所以广受欢迎，是因为它们能够自动识别视觉数据中的特征，这使得它们非常适合于识别图片中的物体、图像分类甚至人脸检测等任务。与需要大量手动特征提取的传统机器学习技术不同，CNN直接从数据中学习。卷积神经网络由六个不同的层组成，包括：（1）输入层，（2）卷积层（卷积 + ReLU），（3）池化层，（4）全连接层，（5）Softmax/逻辑层，以及（6）输出层。

CNN核心的卷积层使用小的滤波器扫描图像，并捕捉边缘、纹理和简单形状等基本模式。随着网络处理数据，这些基本特征在更深的层中组合形成更复杂的结构，帮助模型理解图像中存在哪些物体或特征。

CNN的另一个重要部分是池化层，它通过下采样帮助减小数据的尺寸，使模型更快、更高效。这也有助于通过保留最重要的信息并丢弃噪声来防止过拟合。

总的来说，CNN彻底改变了计算机解读视觉信息的方式，为从自动驾驶汽车到医学图像分析等各种应用提供动力。通过直接从原始数据中学习，它们能够在许多实际应用中超越传统方法。

###### 实验 11.24：用于CIFAR10数据分类的CNN模型设计

本实验讨论了用于CIFAR10数据分类的CNN模型的开发。CIFAR-10数据集包含60,000张（32 × 32 × 3（彩色））图像，分为10个不同的类别，如“飞机”、“汽车”、“鸟”、“猫”、“鹿”、“狗”、“青蛙”、“马”、“船”和“卡车”。每个类别包含6000张图像，总共50,000张用于训练，10,000张用于测试。该数据集被划分为五个训练批次和一个测试批次，每个批次包含10,000张图像。测试批次恰好包含从每个类别中随机选择的1000张图像。训练批次包含剩余的图像，顺序随机。该数据集由Alex Krizhevsky、Vinod Nair和Geoffrey Hinton创建。CNN模型架构如图11.61所示。本实验探讨了使用Python创建上述CNN架构的过程。该CNN架构包含几个带有ReLU激活函数的卷积层，后接一个最大池化层，然后是一个Dropout层。相同的结构可以跟随不同尺寸的卷积核，用于从输入数据中提取更多特征，而展平层用于将多维特征转换为一维数组，然后是一个密集层，这是一个带有ReLU激活函数的全连接层。最后，带有softmax激活函数的密集层是用于分类任务的输出层。

用于CIFAR10数据分类的CNN模型的Python代码如图11.62所示。该分类任务的仿真结果如图11.63所示。

```python
# CNN model creation for classification
import numpy as np
import matplotlib.pyplot as plt
from keras.models import Sequential
from keras.utils import to_categorical
from keras.layers import Dense, Conv2D, MaxPooling2D, Dropout, Flatten
from keras.datasets import cifar10
(train_images, train_labels), (test_images, test_labels) = cifar10.load_data()
# Find the unique numbers from the train labels
classes = np.unique(train_labels)
nClasses = len(classes)
plt.figure(figsize=(8,6)),plt.subplot(121);# Display the first image in testing data
plt.imshow(train_images[10,:,:], cmap='gray')
plt.title("{}th Ground Truth (Train)".format(train_labels[10])),plt.axis('off')
plt.subplot(122),plt.imshow(test_images[10,:,:], cmap='gray')
plt.title("{}th Ground Truth (Test)".format(test_labels[15])),plt.axis('off')
nRows,nCols,nDims = train_images.shape[1:]
train_data = train_images.reshape(train_images.shape[0], nRows, nCols, nDims)
test_data = test_images.reshape(test_images.shape[0], nRows, nCols, nDims)
input_shape = (nRows, nCols, nDims)
train_data = train_data.astype('float32')
test_data = test_data.astype('float32')
train_data /= 255
test_data /= 255
train_labels_one_hot = to_categorical(train_labels)
test_labels_one_hot = to_categorical(test_labels)
def CNN_Model():
    CNN = Sequential()
    # The first two layers with 32 filters of window size 3x3
    CNN.add(Conv2D(32, (3, 3), padding='same', activation='relu', input_shape=input_shape))
    CNN.add(Conv2D(32, (3, 3), activation='relu'))
    CNN.add(MaxPooling2D(pool_size=(2, 2)))
    CNN.add(Dropout(0.25))
    # The second two layers with 64 filters of window size 3x3
    CNN.add(Conv2D(64, (3, 3), padding='same', activation='relu'))
    CNN.add(Conv2D(64, (3, 3), activation='relu'))
    CNN.add(MaxPooling2D(pool_size=(2, 2)))
    CNN.add(Dropout(0.25))
    # The third two layers with 64 filters of window size 3x3
    CNN.add(Conv2D(64, (3, 3), padding='same', activation='relu'))
    CNN.add(Conv2D(64, (3, 3), activation='relu'))
    CNN.add(MaxPooling2D(pool_size=(2, 2)))
    CNN.add(Dropout(0.25))
    # Flatten, Fully connected and output layer
    CNN.add(Flatten())
    CNN.add(Dense(512, activation='relu'))
    CNN.add(Dropout(0.5))
    CNN.add(Dense(nClasses, activation='softmax'))
    return CNN
```

图 11.62 CNN建模的Python代码

```python
CNN = CNN_Model()
batch_size, epochs = 256, 50
CNN.compile(optimizer='rmsprop', loss='categorical_crossentropy', metrics=['accuracy'])
history = CNN.fit(train_data, train_labels_one_hot, batch_size=batch_size, epochs=epochs,
verbose=1, validation_data=(test_data, test_labels_one_hot))
test_loss, test_acc=CNN.evaluate(test_data, test_labels_one_hot)
print('Test accuracy: {test_acc}'),print('Test Loss: {test_loss}')
print('Model Summary:'),CNN.summary()
```

图 11.62（续）

## 推断

从本实验中可以得出以下推断：

- 从图11.62可以推断出，“Sequential”模型是从“Keras.models”库导入的，CNN模型的不同层，如Dense、Conv2D、MaxPooling2D、Dropout和Flatten，是从“Keras.layers”库导入的。导入了CIFAR10数据集用于训练和测试。
- “to_categorical”是一个numpy数组或向量，其中包含表示不同类别的整数，可以转换为一个numpy数组或矩阵，该矩阵具有二进制值，且列数等于数据中的类别数。
- CNN模型是使用从“Keras.layers”导入的不同层创建的。
- 初始的Conv2D包含32个大小为3 × 3的卷积滤波器，使用“ReLU”激活函数，第二个卷积层也包含32个大小为3 × 3的卷积滤波器，使用的激活函数是“ReLU”。下一层是最大池化层，缩减尺寸为2 × 2，最后一层是Dropout层，它在训练期间随机将25%的神经元单元设置为零，有效地在该次迭代中将它们从网络中丢弃。
- 在最后阶段，展平层用于将2D数组转换为1D数组，通过一个带有“ReLU”激活函数的全连接层，最后是另一个带有“softmax”激活函数的全连接层，给出最终的分类输出。
- “CNN.compile”命令用于使用合适的参数（如“损失函数”、“优化器”和“指标”）配置创建的模型。
- “CNN.fit”命令用于训练模型，“CNN.evaluate”命令用于测试模型并获取创建模型的性能指标。
- 从图11.63可以观察到，显示了创建模型的摘要，并且从中也可以看到测试准确率和测试损失。

任务：更改图11.62中Python代码的`batch_size`和`epochs`值，并对测试准确率和测试损失结果进行评论。

测试准确率：0.7777000069618225
测试损失：0.6984601616859436
模型摘要：
模型："sequential"

| 层（类型）                  | 输出形状             | 参数数量 |
|-----------------------------|----------------------|---------|
| conv2d (Conv2D)             | (None, 32, 32, 32)   | 896     |
| conv2d_1 (Conv2D)           | (None, 30, 30, 32)   | 9,248   |
| max_pooling2d (MaxPooling2D)| (None, 15, 15, 32)   | 0       |
| dropout (Dropout)           | (None, 15, 15, 32)   | 0       |
| conv2d_2 (Conv2D)           | (None, 15, 15, 64)   | 18,496  |
| conv2d_3 (Conv2D)           | (None, 13, 13, 64)   | 36,928  |
| max_pooling2d_1 (MaxPooling2D)| (None, 6, 6, 64)   | 0       |
| dropout_1 (Dropout)         | (None, 6, 6, 64)     | 0       |
| conv2d_4 (Conv2D)           | (None, 6, 6, 64)     | 36,928  |
| conv2d_5 (Conv2D)           | (None, 4, 4, 64)     | 36,928  |
| max_pooling2d_2 (MaxPooling2D)| (None, 2, 2, 64)   | 0       |
| dropout_2 (Dropout)         | (None, 2, 2, 64)     | 0       |
| flatten (Flatten)           | (None, 256)          | 0       |
| dense (Dense)               | (None, 512)          | 131,584 |
| dropout_3 (Dropout)         | (None, 512)          | 0       |
| dense_1 (Dense)             | (None, 10)           | 5,130   |

总参数：552,278 (2.11 MB)
可训练参数：276,138 (1.05 MB)
不可训练参数：0 (0.00 B)
优化器参数：276,140 (1.05 MB)

图 11.63 CNN模型的仿真结果

##### 11.6.3 AlexNet

AlexNet由Alex Krizhevsky、Ilya Sutskever和Geoffrey Hinton在2012年“ImageNet大规模视觉识别挑战赛”（ILSVRC-2012）中首次提出。它是一个基础、简单且有效的CNN架构，包含卷积层、池化层、修正线性单元（ReLU）层和全连接层。具体来说，AlexNet由五个卷积层组成：第一层、第二层、第三层和第四层，后接池化层，然后是第五层，再后接三个全连接层，如图11.64所示。对于AlexNet架构，卷积核是在反向传播优化过程中，通过使用随机梯度下降（SGD）算法优化整个代价函数来提取的。通常，卷积层通过滑动卷积核作用于输入特征图以生成卷积特征图，而池化层则通过最大池化操作或平均池化操作对卷积特征图进行操作，以聚合给定邻域窗口内的信息。AlexNet成功的原因可以归因于一些实用的策略，例如ReLU非线性层和dropout正则化技术。ReLU是一个半波整流函数，可以显著加速训练阶段并防止过拟合。dropout技术可以被视为一种正则化，通过随机地将一定数量的输入神经元或隐藏神经元设置为零来减少神经元的协同适应，这通常在AlexNet架构的全连接层中使用。AlexNet的重要特征如下：
- (1) 输入图像尺寸可以是227 × 227 × 3；如果输入图像不是此尺寸，可以使用一些填充方法进行调整。
- (2) 批量大小固定为128。
- (3) 使用随机梯度下降优化算法作为学习算法。

###### 实验11.25：用于图像分类的AlexNet模型实现

本实验讨论了使用“PyTorch”实现和训练AlexNet架构以进行图像分类任务。它概述了模型架构、数据预处理和训练方法。使用AlexNet进行图像分类的Python代码如图11.65所示，其仿真结果如图11.66所示。AlexNet模型由五个卷积层、三个最大池化层和三个全连接层组成。在每一层之后应用ReLU激活函数以引入非线性。数据预处理用于确保与AlexNet的兼容性并改进模型生成，包括调整大小、归一化和数据增强。数据集使用PyTorch的“ImageFolder”类加载，数据使用“DataLoader”以批量大小为32进行批处理。训练过程包括：
- (1) 初始化-输出类别数量和权重。
- (2) 损失函数-使用交叉熵损失来计算分类误差。
- (3) 优化器-选择RMSProp，学习率为0.001，用于权重更新。
- (4) 训练循环-对于每个周期：输入通过模型以计算预测，使用反向传播计算梯度，优化器更新模型权重，并获得训练和验证准确率。

```python
# AlexNet
import torch
import torch.nn as nn
import torch.optim as optim
import torch.nn.functional as F
from torch.utils.data import DataLoader
from torchvision import transforms, datasets
import matplotlib.pyplot as plt
# Define the AlexNet Model in PyTorch
class AlexNet(nn.Module):
    def __init__(self, num_classes=20):
        super(AlexNet, self).__init__()
        self.conv1 = nn.Conv2d(3, 64, kernel_size=3, stride=1, padding=1)
        self.pool = nn.MaxPool2d(kernel_size=2, stride=2)
        self.conv2 = nn.Conv2d(64, 192, kernel_size=3, stride=1, padding=1)
        self.conv3 = nn.Conv2d(192, 384, kernel_size=3, stride=1, padding=1)
        self.conv4 = nn.Conv2d(384, 384, kernel_size=3, stride=1, padding=1)
        self.conv5 = nn.Conv2d(384, 256, kernel_size=3, stride=1, padding=1)
        # Placeholder size for the fully connected layer
        self.fc1 = nn.Linear(256 * 28 * 28, 4096)
        self.fc2 = nn.Linear(4096, 4096)
        self.fc3 = nn.Linear(4096, num_classes)
    def forward(self, x):
        x = F.relu(self.conv1(x))
        x = self.pool(x)
        x = F.relu(self.conv2(x))
        x = self.pool(x)
        x = F.relu(self.conv3(x))
        x = F.relu(self.conv4(x))
        x = F.relu(self.conv5(x))
        x = self.pool(x)
        # Flatten the tensor for fully connected layers
        x = x.view(x.size(0), -1) # Flatten dynamically based on input size
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.fc3(x)
        return x
# Data augmentation and normalization for training
train_transforms = transforms.Compose([transforms.Resize((224, 224)),
    transforms.ToTensor(),transforms.Normalize(mean=[0.485, 0.456, 0.406],
    std=[0.229, 0.224, 0.225]),])
val_test_transforms = transforms.Compose([
    transforms.Resize((224, 224)),transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),])
train_dir = 'D:\Veeraa 2021\PSG\DIP using Python\data_h\train'
val_dir = 'D:\Veeraa 2021\PSG\DIP using Python\data_h\valid'
test_dir = 'D:\Veeraa 2021\PSG\DIP using Python\data_h\test'
train_data = datasets.ImageFolder(root=train_dir, transform=train_transforms)
val_data = datasets.ImageFolder(root=val_dir, transform=val_test_transforms)
test_data = datasets.ImageFolder(root=test_dir, transform=val_test_transforms)
train_loader = DataLoader(train_data, batch_size=32, shuffle=True)
val_loader = DataLoader(val_data, batch_size=32, shuffle=False)
test_loader = DataLoader(test_data, batch_size=32, shuffle=False)
model = AlexNet(num_classes=20);# Initialize model, criterion, and optimizer
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model.to(device)  # Move model to GPU if available
print(device)
criterion = nn.CrossEntropyLoss()
optimizer = optim.RMSprop(model.parameters(), lr=0.001)
# Train the model
epochs,train_acc_history,test_acc_history = 5,[],[]
for epoch in range(epochs):
    model.train()
    correct_train = 0
    total_train = 0
    for inputs, labels in train_loader:
        inputs, labels = inputs.to(device), labels.to(device)  # Move data to GPU
        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, labels)
        loss.backward()
        optimizer.step()
        _, predicted = torch.max(outputs, 1)
        total_train += labels.size(0)
        correct_train += (predicted == labels).sum().item()
    train_accuracy = 100 * correct_train / total_train
    train_acc_history.append(train_accuracy)
    model.eval();# Evaluate on validation set
    correct_val,total_val = 0, 0
    with torch.no_grad():
        for inputs, labels in val_loader:
            inputs, labels = inputs.to(device), labels.to(device)  # Move data to GPU
            outputs = model(inputs)
            _, predicted = torch.max(outputs, 1)
            total_val += labels.size(0)
            correct_val += (predicted == labels).sum().item()
    test_accuracy = 100 * correct_val / total_val
    test_acc_history.append(test_accuracy)
    print(f"Epoch {epoch+1}/{epochs} - Train Accuracy: {train_accuracy:.2f}% - Test Accuracy: {test_accuracy:.2f}%")
plt.figure(figsize=(10, 5));# Plot accuracy vs epoch
plt.plot(range(epochs), train_acc_history, label="Train Accuracy")
plt.plot(range(epochs), test_acc_history, label="Test Accuracy"),plt.xlabel('Epochs'),
plt.ylabel('Accuracy (%)'),plt.title('Training and Test Accuracy vs Epoch')
plt.legend(),plt.show()
```

图 11.65 AlexNet的Python代码

## 推论

从本实验中可以得出以下推论：

-   从图11.65可以推断，`torch.nn`是从`PyTorch`库导入的，CNN模型的不同层（如Conv2d、MaxPooling2d和Linear）来自`torch.nn`库。使用“Headgear”数据集进行模型的训练、验证和测试。Headgear数据集包含20个类别的头饰——帽子、便帽、头盔等，有3620张训练图像、100张测试图像和100张验证图像。所有图像均为224 × 224 × 3的jpg格式。
-   初始Conv2D层包含64个大小为3 × 3的卷积滤波器，使用“ReLU”激活函数，后接一个池化大小为2 × 2、步幅为2 × 2的最大池化层。
-   第二个卷积层包含192个大小为3 × 3的卷积滤波器，使用的激活函数是“ReLU”，后接一个池化大小为2 × 2、步幅为2 × 2的最大池化层。
-   第三和第四个卷积层各包含384个大小为3 × 3的卷积滤波器，使用的激活函数是“ReLU”。
-   第五个卷积层包含256个大小为3 × 3的卷积滤波器，使用的激活函数是“ReLU”，后接一个池化大小为2 × 2、步幅为2 × 2的最大池化层。
-   接下来的三层是全连接层；前两层使用ReLU激活函数，大小为1 × 4096，最后一层使用softmax激活函数，大小为1 × 20。这里的“20”表示输入数据集中的类别数量。
-   AlexNet使用“rmsprop”优化器、“categorical_crossentropy”损失函数和“accuracy”性能指标进行编译。
-   AlexNet的训练批大小为32，训练轮数固定为5。
-   AlexNet的总体摘要如图11.66所示。该模型获得的测试准确率为31.00%。

```
Epoch 1/5 - Train Accuracy: 11.69% - Test Accuracy: 9.00%
Epoch 2/5 - Train Accuracy: 21.05% - Test Accuracy: 23.00%
Epoch 3/5 - Train Accuracy: 29.78% - Test Accuracy: 30.00%
Epoch 4/5 - Train Accuracy: 37.54% - Test Accuracy: 22.00%
Epoch 5/5 - Train Accuracy: 43.09% - Test Accuracy: 31.00%
AlexNet(
  (conv1): Conv2d(3, 64, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
  (pool): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
  (conv2): Conv2d(64, 192, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
  (conv3): Conv2d(192, 384, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
  (conv4): Conv2d(384, 384, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
  (conv5): Conv2d(384, 256, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
  (fc1): Linear(in_features=200704, out_features=4096, bias=True)
  (fc2): Linear(in_features=4096, out_features=4096, bias=True)
  (fc3): Linear(in_features=4096, out_features=20, bias=True)
)
```

图11.66 仿真结果

**任务：** 修改图11.65中Python代码的`batch_size`和`epochs`值，并对测试准确率和损失输出进行评论。

##### 11.6.4 GoogleNet

GoogleNet，也称为Inception-v1，是由Google专门为图像分类任务创建的卷积神经网络架构。它于2014年发布，并通过赢得ImageNet大规模视觉识别挑战赛（ILSVRC）2014取得了显著成功，获得了6.67%的top-5错误率，这标志着相较于前一年的获胜者有了显著改进。GoogleNet的整体架构如图11.67所示。GoogleNet架构由22层组成，包括卷积层、池化层、Inception模块、全连接层和softmax层。它以224 × 224 × 3的RGB图像作为输入，并输出1000个类别的概率分布。GoogleNet的主要贡献是开发了Inception模块，该模块允许高效利用网络的深度和宽度，从而以更少的参数和更低的计算成本提高准确率。GoogleNet的Inception模块如图11.68所示。

GoogleNet架构的摘要如下：

**输入层：** 输入网络接收224 × 224 × 3的RGB图像。

**卷积层：** 第一层应用64个大小为7 × 7、步幅为2的滤波器进行卷积，专注于从输入图像中提取局部特征。

**最大池化层：** 初始卷积层的输出通过一个滤波器大小为3 × 3、步幅为2的最大池化层进行处理，以减少空间维度并提供平移不变性。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_816_0.png)

![](img/f88e6a966edb922bd0b2ae87662c6c4b_817_0.png)

**图11.68** Inception尺寸缩减模块

**局部响应归一化层：** 该层对相邻神经元的响应进行归一化，以帮助防止过拟合。

**卷积层：** 然后，输出通过另一个使用64个大小为1 × 1的滤波器的卷积层，有效降低维度。

**卷积层：** 下一步涉及另一个使用192个大小为3 × 3的滤波器的卷积层。

**最大池化层：** 之后，输出经过另一个滤波器大小为3 × 3、步幅为2的最大池化操作。

**Inception模块：** 然后，结果通过一系列九个Inception模块进行处理，其中具有不同滤波器大小的多个卷积和池化层分支在进入下一层之前被拼接。这种设置高效地利用了网络的深度和宽度。

**辅助分类器：** 三个中间层包含辅助分类器，以促进学习判别性特征并减少过拟合。每个辅助分类器由一个全局平均池化层、一个全连接层、一个softmax层和一个交叉熵损失层组成。

**平均池化层：** 最后一个Inception模块的输出进入一个滤波器大小为7 × 7、步幅为1的平均池化层，该层计算每个特征图的平均值，为每个图生成一个标量。

**Dropout层：** 然后，输出通过一个dropout层，该层随机丢弃一些神经元以帮助防止过拟合。

**全连接层：** dropout层的输出被展平，并通过一个具有1000个神经元的全连接层传输，对应于数据集中的每个类别。

**Softmax层：** 这里的输出进入一个softmax层，该层计算1000个类别上的概率分布。

**输出层：** 最后一层根据softmax结果中的最高概率生成预测的类别标签。

总的来说，GoogleNet包含22个参数化层，其中包括卷积层和全连接层。考虑到非参数化层（如最大池化），该架构总共有27层。

###### 实验11.26：用于图像分类的GoogleNet或Inception-v1模型实现

本实验讨论了使用PyTorch实现和训练GoogleNet架构以进行图像分类任务。它概述了模型架构、数据预处理和训练方法。使用GoogleNet进行图像分类的Python代码如图11.69所示，其仿真结果如图11.70所示。

## 推论

从本实验中可以得出以下推论：

-   从图11.69可以推断，`torch.nn`是从`PyTorch`库导入的，CNN模型的不同层（如Conv2d、MaxPooling2d和Linear）来自`torch.nn`库。使用“Headgear”数据集来训练、验证和测试模型。Headgear数据集包含20个类别的头饰——帽子、便帽、头盔等，有3620张训练图像、100张测试图像和100张验证图像。所有图像均为224 × 224 × 3的jpg格式。
-   GoogleNet使用Conv_Block、Inception_Block和Auxiliary等子模块实现。
-   GoogleNet使用“Adam”优化器、“cross entropy”损失函数和“accuracy”性能指标进行编译。
-   AlexNet的训练轮数固定为3。
-   训练和验证的准确率及损失如图11.70所示。获得的最佳验证准确率为48%。

##### 11.6.5 VGG-16

VGG16代表“Visual Geometry Group”（视觉几何组）的16层网络。该深度神经网络由牛津大学的视觉几何组开发。VGG16具有架构简洁的显著特点。该网络由若干卷积层组成，后接最大池化层，最后以三个全连接层结束。VGG16主要在其卷积层中使用3 × 3的滤波器，这是一个关键的设计选择。通过使用较小的滤波器，模型可以学习图像中更精细的细节，同时随着网络加深仍能捕获复杂的模式。这种方法的一个显著好处是，堆叠多个小的3 × 3滤波器所产生的感受野等同于较大的滤波器（例如5 × 5或7 × 7），但参数更少。例如，三个连续的3 × 3卷积层具有与单个7 × 7层相同的感受野，但需要的参数和计算资源更少。VGG16的架构如图11.71所示。

## GoogleNet

```python
import time
import copy
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
from torchvision import transforms, datasets

# Define the GoogleNet Model in PyTorch
class GoogleNet(nn.Module):
    def __init__(self, in_channels=3, use_auxiliary=True, num_classes=20):
        super(GoogleNet, self).__init__()
        self.conv1 = Conv_Block(in_channels, 64, kernel_size=7, stride=2, padding=3)
        self.conv2 = Conv_Block(64, 192, kernel_size=3, stride=1, padding=1)
        self.maxpool = nn.MaxPool2d(kernel_size=3, stride=2, padding=1)
        self.avgpool = nn.AvgPool2d(kernel_size=7, stride=1)
        self.dropout = nn.Dropout(0.4)
        self.linear = nn.Linear(1024, num_classes)
        self.use_auxiliary = use_auxiliary
        if use_auxiliary:
            self.auxiliary4a = Auxiliary(512, num_classes)
            self.auxiliary4d = Auxiliary(528, num_classes)
        self.inception3a = Inception_Block(192, 64, 96, 128, 16, 32, 32)
        self.inception3b = Inception_Block(256, 128, 128, 192, 32, 96, 64)
        self.inception4a = Inception_Block(480, 192, 96, 208, 16, 48, 64)
        self.inception4b = Inception_Block(512, 160, 112, 224, 24, 64, 64)
        self.inception4c = Inception_Block(512, 128, 128, 256, 24, 64, 64)
        self.inception4d = Inception_Block(512, 112, 144, 288, 32, 64, 64)
        self.inception4e = Inception_Block(528, 256, 160, 320, 32, 128, 128)
        self.inception5a = Inception_Block(832, 256, 160, 320, 32, 128, 128)
        self.inception5b = Inception_Block(832, 384, 192, 384, 48, 128, 128)

    def forward(self, x):
        y = None
        z = None
        x = self.conv1(x)
        x = self.maxpool(x)
        x = self.conv2(x)
        x = self.maxpool(x)
        x = self.inception3a(x)
        x = self.inception3b(x)
        x = self.maxpool(x)
        x = self.inception4a(x)
        if self.training and self.use_auxiliary:
            y = self.auxiliary4a(x)
        x = self.inception4b(x)
        x = self.inception4c(x)
        x = self.inception4d(x)
        if self.training and self.use_auxiliary:
            z = self.auxiliary4d(x)
        x = self.inception4e(x)
        x = self.maxpool(x)
        x = self.inception5a(x)
        x = self.inception5b(x)
        x = self.avgpool(x)
        x = x.reshape(x.shape[0], -1)
        x = self.dropout(x)
        x = self.linear(x)
        return x, y, z

class Conv_Block(nn.Module):
    def __init__(self, in_channels, out_channels, kernel_size, **kwargs):
        super(Conv_Block, self).__init__()
        self.conv = nn.Conv2d(in_channels, out_channels, kernel_size, **kwargs)
        self.bn = nn.BatchNorm2d(out_channels)
        self.relu = nn.ReLU()

    def forward(self, x):
        return self.relu(self.bn(self.conv(x)))

class Inception_Block(nn.Module):
    def __init__(self, im_channels, num_1x1, num_3x3_red, num_3x3, num_5x5_red, num_5x5, num_pool_proj):
        super(Inception_Block, self).__init__()
        self.one_by_one = Conv_Block(im_channels, num_1x1, kernel_size=1)
        self.tree_by_three_red = Conv_Block(im_channels, num_3x3_red, kernel_size=1)
        self.tree_by_three = Conv_Block(num_3x3_red, num_3x3, kernel_size=3, padding=1)
        self.five_by_five_red = Conv_Block(im_channels, num_5x5_red, kernel_size=1)
        self.five_by_five = Conv_Block(num_5x5_red, num_5x5, kernel_size=5, padding=2)
        self.maxpool = nn.MaxPool2d(kernel_size=3, stride=1, padding=1)
        self.pool_proj = Conv_Block(im_channels, num_pool_proj, kernel_size=1)

    def forward(self, x):
        x1 = self.one_by_one(x)
        x2 = self.tree_by_three_red(x)
        x2 = self.tree_by_three(x2)
        x3 = self.five_by_five_red(x)
        x3 = self.five_by_five(x3)
        x4 = self.maxpool(x)
        x4 = self.pool_proj(x4)
        x = torch.cat([x1, x2, x3, x4], 1)
        return x

class Auxiliary(nn.Module):
    def __init__(self, in_channels, num_classes):
        super(Auxiliary, self).__init__()
        self.avgpool = nn.AvgPool2d(kernel_size=5, stride=3)
        self.conv1x1 = Conv_Block(in_channels, 128, kernel_size=1)
        self.fc1 = nn.Linear(2048, 1024)
        self.fc2 = nn.Linear(1024, num_classes)
        self.dropout = nn.Dropout(0.7)
        self.relu = nn.ReLU()

    def forward(self, x):
        x = self.avgpool(x)
        x = self.conv1x1(x)
        x = x.reshape(x.shape[0], -1)
        x = self.relu(self.fc1(x))
        x = self.dropout(x)
        x = self.fc2(x)
        return x

# Data augmentation and normalization for training
train_transforms = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
])

val_test_transforms = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
])

train_dir = 'D:\Veeraa 2021\PSG\DIP using Python\data_h\train'
val_dir = 'D:\Veeraa 2021\PSG\DIP using Python\data_h\valid'
test_dir = 'D:\Veeraa 2021\PSG\DIP using Python\data_h\test'

train_data = datasets.ImageFolder(root=train_dir, transform=train_transforms)
val_data = datasets.ImageFolder(root=val_dir, transform=val_test_transforms)
test_data = datasets.ImageFolder(root=test_dir, transform=val_test_transforms)

train_loader = DataLoader(train_data, batch_size=32, shuffle=True)
val_loader = DataLoader(val_data, batch_size=32, shuffle=False)
test_loader = DataLoader(test_data, batch_size=32, shuffle=False)

model = GoogleNet()  # Initialize model, criterion, and optimizer
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model.to(device)  # Move model to GPU if available
print(device)

epochs = 3
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.0001, weight_decay=1e-4)
lr_scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, patience=5, verbose=True)

# Train the model
def train_model(model, dataloaders, criterion, optimizer, num_epochs=50, use_auxiliary=True):
    since = time.time()
    val_acc_history = []
    best_model_wts = copy.deepcopy(model.state_dict())
    best_acc = 0.0

    for epoch in range(num_epochs):
        print('Epoch {}/{}'.format(epoch, num_epochs - 1))
        print('-' * 10)

        for phase in ['train', 'val']:  # Each epoch has a training and validation phase
            if phase == 'train':
                model.train()  # Set model to training mode
            else:
                model.eval()  # Set model to evaluate mode

            running_loss = 0.0
            running_corrects = 0

            for inputs, labels in dataloaders[phase]:  # Iterate over data
                inputs = inputs.to(device)
                labels = labels.to(device)

                optimizer.zero_grad()  # Zero the parameter gradients

                with torch.set_grad_enabled(phase == 'train'):  # Forward. Track history if only in train
                    if phase == 'train':  # Backward + optimize only if in training phase
                        if use_auxiliary:
                            outputs, aux1, aux2 = model(inputs)
                            loss = criterion(outputs, labels) + 0.3 * criterion(aux1, labels) + 0.3 * criterion(aux2, labels)
                        else:
                            outputs, _, _ = model(inputs)
                            loss = criterion(outputs, labels)
                        _, preds = torch.max(outputs, 1)
                        loss.backward()
                        optimizer.step()

                    if phase == 'val':
                        outputs, _, _ = model(inputs)
                        loss = criterion(outputs, labels)
                        _, preds = torch.max(outputs, 1)

                running_loss += loss.item() * inputs.size(0)
                running_corrects += torch.sum(preds == labels.data)

            epoch_loss = running_loss / len(dataloaders[phase].dataset)
            if phase == 'val':  # Adjust learning rate based on val loss
                lr_scheduler.step(epoch_loss)
            epoch_acc = running_corrects.double() / len(dataloaders[phase].dataset)

            print('{} Loss: {:.4f} Acc: {:.4f}'.format(phase, epoch_loss, epoch_acc))

            if phase == 'val' and epoch_acc > best_acc:
                best_acc = epoch_acc
                best_model_wts = copy.deepcopy(model.state_dict())
            if phase == 'val':
                val_acc_history.append(epoch_acc)
        print()

    time_elapsed = time.time() - since
    print('Training complete in {:.0f}m {:.0f}s'.format(time_elapsed // 60, time_elapsed % 60))
    print('Best val Acc: {:4f}'.format(best_acc))
    model.load_state_dict(best_model_wts)  # load best model weights
    return model, val_acc_history

model, _ = train_model(model, {"train": train_loader, "val": val_loader}, criterion, optimizer, epochs)
```

VGG16的架构被划分为卷积层块，后接最大池化层。网络的前几个块包含较少的滤波器（例如，第一个块有64个滤波器，第二个块有128个），而更深的层则逐渐拥有更多的滤波器，这反映了所学习特征的复杂性在不断增加。最大池化层通常使用2 × 2的窗口和步长为2，

#### 11.6 深度学习算法

图 11.70 GoogleNet 在 Headgear 数据集上的仿真结果

```
Epoch 0/2
----------
train Loss: 3.8221 Acc: 0.3177
val Loss: 2.0579 Acc: 0.4300
Epoch 1/2
----------
train Loss: 2.8452 Acc: 0.4790
val Loss: 1.7815 Acc: 0.4800
Epoch 2/2
----------
train Loss: 2.3081 Acc: 0.5854
val Loss: 1.9130 Acc: 0.4700
Training complete in 39m 33s
Best val Acc: 0.480000
```

![](img/f88e6a966edb922bd0b2ae87662c6c4b_823_0.png)

图 11.71 VGG16 架构

池化层用于降低特征图的空间维度，并有助于提高模型的计算效率。这些池化层也有助于使网络对输入图像中的小范围平移和失真具有更强的不变性。

VGG16 架构的最后一部分由三个全连接层组成，其中最后一层作为输出层。全连接层是密集层，将前一层的每个神经元连接到当前层的每个神经元。在图像分类任务中，最后一个全连接层使用 softmax 激活函数来输出不同类别的概率分布。

###### 实验 11.27：使用 Keras 实现 VGG16

本实验讨论了在 Python 环境中使用“Keras”实现 VGG16 深度神经网络模型。VGG16 模型的实现以流程图形式给出，如图 11.72 所示。VGG16 模型的 Python 代码如图 11.73 所示，其仿真结果如图 11.74 所示。

图 11.72 VGG16 模型创建流程图

![](img/f88e6a966edb922bd0b2ae87662c6c4b_824_0.png)

```
# VGG16 Model
import keras
from keras.models import Sequential
from keras.layers import Dense, Conv2D, MaxPool2D , Flatten
from keras.preprocessing import image
from keras.models import load_model
from tensorflow.keras.preprocessing.image import ImageDataGenerator
import numpy as np
from keras.optimizers import Adam
from keras.callbacks import ModelCheckpoint, EarlyStopping
import matplotlib.pyplot as plt
train_data_dir=r"D:\Veeraa 2021\PSG\DIP using Python\Dataset_for_testing2"
trdata = ImageDataGenerator()
traindata = trdata.flow_from_directory(directory="Dataset_for_testing2",target_size=(256,256))
tsdata = ImageDataGenerator()
testdata = tsdata.flow_from_directory(directory="Dataset_for_testing2", target_size=(256,256))
VGG16 = Sequential()
VGG16.add(Conv2D(input_shape=(256,256,3),filters=64,kernel_size=(3,3),padding="same", activation="relu"))
VGG16.add(Conv2D(filters=64,kernel_size=(3,3),padding="same", activation="relu"))
VGG16.add(MaxPool2D(pool_size=(2,2),strides=(2,2)))
VGG16.add(Conv2D(filters=128, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=128, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(MaxPool2D(pool_size=(2,2),strides=(2,2)))
```

图 11.73 VGG16 建模的 Python 代码

```
VGG16.add(Conv2D(filters=256, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=256, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=256, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(MaxPool2D(pool_size=(2,2),strides=(2,2)))
VGG16.add(Conv2D(filters=512, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=512, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=512, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(MaxPool2D(pool_size=(2,2),strides=(2,2)))
VGG16.add(Conv2D(filters=512, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=512, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(Conv2D(filters=512, kernel_size=(3,3), padding="same", activation="relu"))
VGG16.add(MaxPool2D(pool_size=(2,2),strides=(2,2)))
VGG16.add(Flatten())
VGG16.add(Dense(units=4096,activation="relu"))
VGG16.add(Dense(units=4096,activation="relu"))
VGG16.add(Dense(units=9, activation="softmax"))
VGG16.compile(optimizer=Adam(), loss=keras.losses.categorical_crossentropy,
metrics=['accuracy'])
checkpoint = ModelCheckpoint("VGG16_1.keras", monitor='val_accuracy', verbose=1,
save_best_only=True, save_weights_only=False, mode='auto', save_freq='epoch')
early = EarlyStopping(monitor='val_accuracy', min_delta=0, patience=20, verbose=1, mode='max')
hist = VGG16.fit(traindata, epochs=10, steps_per_epoch=10, validation_data=testdata,
validation_steps=10, callbacks=[checkpoint,early])
plt.plot(hist.history["accuracy"]),plt.plot(hist.history['val_accuracy']),plt.plot(hist.history['loss']),
plt.plot(hist.history['val_loss']),plt.title("model accuracy"),plt.ylabel("Accuracy"),plt.xlabel("Epoch")
plt.legend(["Accuracy","Validation Accuracy","loss","Validation Loss"]),plt.show()
img = image.load_img("TUNGRO_0002.jpg",target_size=(256,256))
img = np.asarray(img)
plt.imshow(img),plt.title('Input Test Image')
img = np.expand_dims(img, axis=0)
saved_model = load_model("VGG16_1.keras")
output = VGG16.predict(img)
output1=output[0];
out=np.argmax(output1)
out_label=['Bacterial_Blight','Blast','Brownspot','Healthy','Hispa','Leaf_scalc','Leaf_smut','Narrow_Brown','Tungro']
print('Output Class',out_label[out])
```

图 11.73（续）

## 推断

从图 11.73 可以得出以下推断：

- “Sequential”模型是从“Keras”库中导入的。
- 以下层，如“Dense”、“Conv2D”、“MaxPool2D”和“Flatten”，是从“Keras.layers”库中导入的。
- 导入“ImageDataGenerator”用于预处理图像数据或数据集。
- 通过使用“.add” Python 命令，可以将卷积层、密集层、最大池化层和展平层等各种层添加到顺序模型中，以形成 VGG16 网络。
- 使用“Adam”优化器、“categorical_crossentropy”损失和“accuracy”性能指标来编译 VGG16 模型。
- “EarlyStopping”命令用于在监控指标停止改善时停止训练过程。
- 此外，“ModelCheckpoint”回调与 model.fit() 训练结合使用，用于在某个间隔保存模型或权重，以便稍后加载模型或权重，从保存的状态继续训练。

模型："sequential"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| conv2d (Conv2D) | (None, 256, 256, 64) | 1,792 |
| conv2d_1 (Conv2D) | (None, 256, 256, 64) | 36,928 |
| max_pooling2d (MaxPooling2D) | (None, 128, 128, 64) | 0 |
| conv2d_2 (Conv2D) | (None, 128, 128, 128) | 73,856 |
| conv2d_3 (Conv2D) | (None, 128, 128, 128) | 147,584 |
| max_pooling2d_1 (MaxPooling2D) | (None, 64, 64, 128) | 0 |
| conv2d_4 (Conv2D) | (None, 64, 64, 256) | 295,168 |
| conv2d_5 (Conv2D) | (None, 64, 64, 256) | 590,080 |
| conv2d_6 (Conv2D) | (None, 64, 64, 256) | 590,080 |
| max_pooling2d_2 (MaxPooling2D) | (None, 32, 32, 256) | 0 |
| conv2d_7 (Conv2D) | (None, 32, 32, 512) | 1,180,160 |
| conv2d_8 (Conv2D) | (None, 32, 32, 512) | 2,359,808 |
| conv2d_9 (Conv2D) | (None, 32, 32, 512) | 2,359,808 |
| max_pooling2d_3 (MaxPooling2D) | (None, 16, 16, 512) | 0 |
| conv2d_10 (Conv2D) | (None, 16, 16, 512) | 2,359,808 |
| conv2d_11 (Conv2D) | (None, 16, 16, 512) | 2,359,808 |
| conv2d_12 (Conv2D) | (None, 16, 16, 512) | 2,359,808 |
| max_pooling2d_4 (MaxPooling2D) | (None, 8, 8, 512) | 0 |
| flatten (Flatten) | (None, 32768) | 0 |
| dense (Dense) | (None, 4096) | 134,221,824 |
| dense_1 (Dense) | (None, 4096) | 16,781,312 |
| dense_2 (Dense) | (None, 9) | 36,873 |

总参数：497,264,093 (1.85 GB)
可训练参数：165,754,697 (632.30 MB)
不可训练参数：0 (0.00 B)
优化器参数：331,509,396 (1.23 GB)

图 11.74 VGG16 模型的仿真结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_827_0.png)

从图 11.74 可以得出以下观察结果：

- VGG16 模型是一个顺序模型。
- 网络中总共有 16 个具有可训练参数的层，包括 13 个卷积层和 3 个全连接/密集层。这 16 层的权重可以在训练过程中进行调整。

##### 11.6.6 ResNet-50

ResNet-50 是一种深度卷积神经网络架构，属于残差网络（ResNet）系列，由微软研究院于 2015 年提出。ResNet-50 中的“50”指的是层数，包括卷积层和残差块。ResNet-50 通过使用残差连接（或跳跃连接）与其他深度网络区分开来，这有助于解决在非常深的网络中可能出现的梯度消失问题。在典型的神经网络中，随着网络深度的增加，梯度可能变得太小，无法在训练过程中有效地更新权重。ResNet 通过添加快捷连接来克服这个问题，这些连接允许一层的输入绕过一个或多个中间层并直接添加到输出。这种“残差学习”使模型能够专注于仅学习输入和输出之间的差异（残差），从而更容易训练非常深的模型。“残差学习块”如图 11.75 所示。ResNet50 的整体架构如图 11.76 所示。

## ResNet-50 架构

ResNet-50 包含 50 层，其中 49 个卷积层被组织成残差块，每个残差块通常包含两个或三个卷积层。这些残差块是 ResNet 架构的基础，有助于确保信息能够更轻松地在网络中流动。该模型还使用了批归一化和 ReLU 激活函数，以提高训练稳定性和性能。ResNet-50 在图像分类任务中非常有效，这从其在 ImageNet 等基准测试中的强劲表现中可见一斑。其创新设计使其成为深度学习的基石，并被广泛应用于各种计算机视觉任务的迁移学习。通过实现非常深的网络训练，ResNet-50 显著提升了神经网络的能力，使其成为许多研究和工业项目的首选模型。

###### 实验 11.28：用于图像分类的 ResNet50 模型实现

本实验讨论了使用 Keras 实现和训练 ResNet50 架构以进行图像分类任务。以“.h5”格式的“手势”数据集作为 ResNet50 的输入。使用“h5py”包加载数据。然后，将“.h5”格式的数据转换为 numpy 数组中的数据。每张图像都是一个三通道图像，尺寸为 64 × 64。训练数据中有 1080 张图像，测试数据中有 120 张。使用 ResNet50 进行图像分类的 Python 代码如图 11.77 所示，其仿真结果如图 11.78 所示。

## 推论

从本实验中可以得出以下推论：

- 从图 11.77 可以推断，导入了“h5py” Python 包，它为 Python 提供了对 HDF5 库的高级和低级接口。低级接口旨在完全封装 HDF5 API，而高级组件则支持使用既定的 Python 和 NumPy 概念访问 HDF5 文件、数据集和组。
- 从 Keras 库中导入了 CNN 模型的不同层，如 Input、Add、Dense、Activation、ZeroPadding2D、BatchNormalization、Flatten、Conv2D、AveragePooling2D 和 MaxPooling2D。
- “glorot_uniform”是一个初始化器，也称为 Yoshua Bengio 和 Xavier Glorot 初始化器，它从 Keras 初始化器库中导入。此初始化器用于初始化网络中的权重，以维持前向传播和反向传播中激活方差的目标。

```python
import h5py
import numpy as np
from tensorflow.keras.models import Model
from tensorflow.keras.layers import Input, Add, Dense, Activation, ZeroPadding2D,
    BatchNormalization, Flatten, Conv2D, AveragePooling2D, MaxPooling2D
from tensorflow.keras.initializers import glorot_uniform
import matplotlib.pyplot as plt
import tensorflow.keras.backend as K
K.set_image_data_format('channels_last')
def load_dataset():
    train_dataset = h5py.File("D:\Veeraa 2021\PSG\DIP using Python\train_signs.h5", "r")
    train_set_x_orig = np.array(train_dataset["train_set_x"][:]) # train set features
    train_set_y_orig = np.array(train_dataset["train_set_y"][:]) # train set labels
    test_dataset = h5py.File("D:\Veeraa 2021\PSG\DIP using Python\test_signs.h5", "r")
    test_set_x_orig = np.array(test_dataset["test_set_x"][:]) # test set features
    test_set_y_orig = np.array(test_dataset["test_set_y"][:]) # test set labels
    classes = np.array(test_dataset["list_classes"][:]) # list of classes
    train_set_y_orig = train_set_y_orig.reshape((1, train_set_y_orig.shape[0])) # reshape
    test_set_y_orig = test_set_y_orig.reshape((1, test_set_y_orig.shape[0]))
    return train_set_x_orig, train_set_y_orig, test_set_x_orig, test_set_y_orig, classes

def convert_to_one_hot(Y, C):
    Y = np.eye(C)[Y.reshape(-1)].T
    return Y

def plotImages(images_arr, labels):
    fig, axes = plt.subplots(1,10, figsize=(20,20))
    axes = axes.flatten()
    for ax, img in zip(axes, images_arr):
        ax.imshow(img)
        ax.axis('off')
    plt.tight_layout()
    plt.show()
    print(labels[0][0:10])
train_set_x_orig, Y_train_orig, test_set_x_orig, Y_test_orig, classes = load_dataset()
# normalize image vectors
X_train = train_set_x_orig/255
X_test  = test_set_x_orig/255
# Convert training and test labels to one hot matrices
Y_train = convert_to_one_hot(Y_train_orig, classes.shape[0]).T
Y_test = convert_to_one_hot(Y_test_orig, classes.shape[0]).T
print ("number of training examples = " + str(X_train.shape[0]))
print ("number of test examples = " + str(X_test.shape[0]))
# Note channels are last dimensions for images
print ("X_train shape: " + str(X_train.shape))
print ("Y_train shape: " + str(Y_train.shape))
print ("X_test shape: " + str(X_test.shape))
print ("Y_test shape: " + str(Y_test.shape))
plotImages(X_train, Y_train_orig)
```

```python
def identity_block(X, f, filters, stage, block):
    # defining base name for block
    conv_base_name = 'res' + str(stage) + block + '_'
    bn_base_name = 'bn' + str(stage) + block + '_'
    f1, f2, f3 = filters
    bn_axis = 3
    X_skip_connection = X
    # First component/layer of main path
    X = Conv2D(filters= f1, kernel_size = (1,1), strides = (1,1), padding='valid',
               name=conv_base_name+'first_component', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis=bn_axis, name=bn_base_name+'first_component')(X)
    X = Activation('relu')(X)
    # Second component/layer of main path
    X = Conv2D(filters= f2, kernel_size = (f,f), strides = (1,1), padding='same',
               name=conv_base_name+'second_component', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis=bn_axis, name=bn_base_name+'second_component')(X)
    X = Activation('relu')(X)
    # Third component/layer of main path
    X = Conv2D(filters= f3, kernel_size = (1,1), strides = (1,1), padding='valid',
               name=conv_base_name+'third_component', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis=bn_axis, name=bn_base_name+'third_component')(X)
    X = Add()([X, X_skip_connection])
    X = Activation('relu')(X)
    return X

def convolutional_block(X, f, filters, stage, block, s = 2):
    conv_base_name = 'res' + str(stage) + block + '_'
    bn_base_name = 'bn' + str(stage) + block + '_'
    f1, f2, f3 = filters
    bn_axis = 3
    X_skip_connection = X
    # First component of main path
    X = Conv2D(f1, (1, 1), strides = (s,s), padding = 'valid', name = conv_base_name +
               'first_component', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis = bn_axis, name = bn_base_name + 'first_component')(X)
    X = Activation('relu')(X)
    # Second component of main path
    X = Conv2D(f2, kernel_size = (f, f), strides = (1,1), padding = 'same', name = conv_base_name +
               'second_component', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis = bn_axis, name = bn_base_name + 'second_component')(X)
    X = Activation('relu')(X)
    X = Conv2D(f3, kernel_size = (1, 1), strides = (1,1), padding = 'valid', name = conv_base_name +
               'third_component', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis = bn_axis, name = bn_base_name + 'third_component')(X)
    X_skip_connection = Conv2D(f3, (1, 1), strides = (s,s), padding = 'valid', name = conv_base_name +
               'merge', kernel_initializer = glorot_uniform(seed=0))(X_skip_connection)
    X_skip_connection = BatchNormalization(axis = 3, name = bn_base_name +
               'merge')(X_skip_connection)
    X = Add()([X, X_skip_connection])
    X = Activation('relu')(X)
    return X
```

```python
def ResNet50(input_shape = (64, 64, 3), classes = 6):
    X_input = Input(input_shape);# plug in input_shape to define the input tensor
    X = ZeroPadding2D((3, 3))(X_input);# Zero-Padding : pads the input with a pad of (3,3)
    # Stage 1
    X = Conv2D(64, (7, 7), strides = (2, 2), name = 'conv_1', kernel_initializer = glorot_uniform(seed=0))(X)
    X = BatchNormalization(axis = 3, name = 'bn_1')(X)
    X = Activation('relu')(X)
    X = MaxPooling2D((3, 3), strides=(2, 2))(X)
    # Stage 2
    X = convolutional_block(X, f = 3, filters = [64, 64, 256], stage = 2, block='a', s = 1)
    X = identity_block(X, 3, [64, 64, 256], stage=2, block='b')
    X = identity_block(X, 3, [64, 64, 256], stage=2, block='c')
    # Stage 3
    X = convolutional_block(X, f=3, filters=[128, 128, 512], stage=3, block='a', s=2)
    X = identity_block(X, 3, [128, 128, 512], stage=3, block='b')
    X = identity_block(X, 3, [128, 128, 512], stage=3, block='c')
    X = identity_block(X, 3, [128, 128, 512], stage=3, block='d')
    # Stage 4
    X = convolutional_block(X, f=3, filters=[256, 256, 1024], stage=4, block='a', s=2)
    X = identity_block(X, 3, [256, 256, 1024], stage=4, block='b')
    X = identity_block(X, 3, [256, 256, 1024], stage=4, block='c')
    X = identity_block(X, 3, [256, 256, 1024], stage=4, block='d')
    X = identity_block(X, 3, [256, 256, 1024], stage=4, block='e')
    X = identity_block(X, 3, [256, 256, 1024], stage=4, block='f')
    # Stage 5
    X = convolutional_block(X, f=3, filters=[512, 512, 2048], stage=5, block='a', s=2)
    X = identity_block(X, 3, [512, 512, 2048], stage=5, block='b')
    X = identity_block(X, 3, [512, 512, 2048], stage=5, block='c')
    # Average Pooling
    X = AveragePooling2D((2, 2), name='avg_pool')(X)
    # output layer
    X = Flatten()(X)
    X = Dense(classes, activation='softmax', name='fc' + str(classes), kernel_initializer = glorot_uniform(seed=0))(X)
    # Create model
    model = Model(inputs = X_input, outputs = X, name='ResNet50')
    return model
model = ResNet50(input_shape = (64, 64, 3), classes = 6)
model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
model.fit(X_train, Y_train, epochs = 20, batch_size = 32)
predictions = model.evaluate(X_test, Y_test)
print("Loss = " + str(predictions[0]))
print("Test Accuracy = " + str(predictions[1]))
```

- 从 Keras 中导入了“backend”库，后端指的是在深度学习模型中执行操作和计算的计算引擎。后端配置决定了在 Keras 中运行数值表达式的计算引擎，提供了灵活性和与不同框架的兼容性。

##### 11.6.7 UNET

UNET是一种为图像分割任务开发的卷积神经网络架构。它由收缩路径（编码器）和扩张路径（解码器）组成。收缩路径包含编码器层，用于提取输入图像中的高级特征并降低其空间维度。该编码器层由重复的卷积层块和最大池化层构成。最大池化层能有效降低输入图像的空间维度。扩张路径包含解码器，负责将低分辨率特征图上采样或放大，以恢复到输入图像的原始尺寸。解码器层由重复的转置卷积层块构成，随后与来自收缩路径的相应特征图进行拼接。UNET在编码器和解码器路径之间设有一个瓶颈层。该瓶颈层在捕获最关键特征的同时，保留了输入图像的空间信息。UNET的架构如图11.79所示。

###### 实验11.29：UNET的实现

本实验讨论使用UNET架构进行图像分割。为此，选择了“森林分割数据集”来验证UNET的性能。“森林分割数据集”包含5108张卫星图像及其对应的地面真值掩码图像。该数据集的语义分割是通过UNET完成的。执行森林分割数据集语义分割的Python代码如图11.80所示，其仿真结果如图11.81所示。

## 推断

从本实验可以得出以下推断：

-   从图11.80可以推断，使用“Keras”库构建了UNET模型，并导入了“森林分割数据集”来训练和测试UNET架构。
-   UNET模型使用卷积、编码器和解码器模块构建。
-   使用交并比（IoU）度量来验证UNET模型的性能。
-   输出或预测掩码是经过20个训练周期（epoch）后UNET模型的输出，获得的准确率为83%，如图11.81a所示。当增加训练周期数时，准确率可能会提高，预测掩码也可能与实际掩码更加相似。
-   从图11.81b可以观察到，训练图像数据集包含输入图像及其对应的地面真值（即分割掩码）。该UNET模型的工作方式类似于监督学习算法。
-   从图11.81c可以推断，UNET模型试图从测试图像中预测分割掩码图像。

```python
# 使用UNET进行语义图像分割
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import os
import tensorflow as tf
from tensorflow.keras.preprocessing.image import ImageDataGenerator
#from tensorflow.python.keras.callbacks import ModelCheckpoint, EarlyStopping
from tensorflow.keras.layers import Conv2D, BatchNormalization, Activation, MaxPool2D,
Conv2DTranspose, Concatenate, Input
from tensorflow.keras.models import Model
from skimage.morphology import label
import tensorflow.keras.backend as K
base_directory = 'D:/Veeraa 2021/PSG/DIP using Python/UNET/Forest Segmented/Forest Segmented'
images_folder = os.path.join(base_directory, 'images')
masks_folder = os.path.join(base_directory, 'masks')
data = pd.read_csv(os.path.join(base_directory, 'meta_data.csv'))
data.head()
img_dim = 256
image_datagen = ImageDataGenerator(rescale=1./255,validation_split=0.15)
mask_datagen = ImageDataGenerator(rescale=1./255,validation_split=0.15)

train_image_generator = image_datagen.flow_from_directory(
    'D:/Veeraa 2021/PSG/DIP using Python/UNET/Forest Segmented/Forest Segmented',
    target_size=(img_dim, img_dim),class_mode = None,classes = ['images'],
    batch_size = 32,seed=42,subset='training')
train_mask_generator = mask_datagen.flow_from_directory(
    'D:/Veeraa 2021/PSG/DIP using Python/UNET/Forest Segmented/Forest Segmented',
    target_size=(img_dim, img_dim),class_mode = None,classes = ['masks'],
    color_mode = 'grayscale',batch_size = 32,seed=42,subset='training')

val_image_generator = image_datagen.flow_from_directory(
    'D:/Veeraa 2021/PSG/DIP using Python/UNET/Forest Segmented/Forest Segmented',
    target_size=(img_dim, img_dim),class_mode = None,classes = ['images'],
    batch_size = 32,seed=42,subset='validation')

val_mask_generator = mask_datagen.flow_from_directory(
    'D:/Veeraa 2021/PSG/DIP using Python/UNET/Forest Segmented/Forest Segmented',
    target_size=(img_dim, img_dim),class_mode = None,classes = ['masks'],
    color_mode = 'grayscale',batch_size = 32,seed=42,subset='validation')

def custom_generator(image_generator, mask_generator):
    while True:
        images = image_generator.__next__() # 此处使用 __next__()
        masks = mask_generator.__next__() # 此处使用 __next__()
        yield images, masks
train_generator = custom_generator(train_image_generator, train_mask_generator)
val_generator = custom_generator(val_image_generator, val_mask_generator)
```

**图11.80** UNET的Python代码

```python
training_samples_size = train_image_generator.samples
val_samples_size = val_image_generator.samples
n = 0
fig, axs = plt.subplots(5, 2, figsize=(6,12))
for i,m in train_generator:
    img,mask = i,m
    if n < 5:
        axs[n,0].imshow(img[0]),axs[n,0].set_title('输入图像'),axs[n,0].set_xticks([]),
        axs[n,0].set_yticks([]),axs[n,1].imshow(mask[0],cmap='gray'),axs[n,1].set_title('掩码图像'),
        axs[n,1].set_xticks([]),axs[n,1].set_yticks([])
        fig.tight_layout()
        n+=1
    else:
        break

def conv_block(input, num_filters):
    x = Conv2D(num_filters, 3, padding="same")(input)
    x = BatchNormalization()(x)
    x = Activation("relu")(x)
    x = Conv2D(num_filters, 3, padding="same")(x)
    x = BatchNormalization()(x)
    x = Activation("relu")(x)
    return x

def encoder_block(input, num_filters):
    x = conv_block(input, num_filters)
    p = MaxPool2D((2, 2))(x)
    return x, p

def decoder_block(input, skip_features, num_filters):
    x = Conv2DTranspose(num_filters, (2, 2), strides=2, padding="same")(input)
    x = Concatenate()([x, skip_features])
    x = conv_block(x, num_filters)
    return x

def build_unet(input_shape):
    inputs = Input(input_shape)
    s1, p1 = encoder_block(inputs, 32)
    s2, p2 = encoder_block(p1, 64)
    s3, p3 = encoder_block(p2, 128)
    s4, p4 = encoder_block(p3, 256)
    b1 = conv_block(p4, 512)
    d1 = decoder_block(b1, s4, 256)
    d2 = decoder_block(d1, s3, 128)
    d3 = decoder_block(d2, s2, 64)
    d4 = decoder_block(d3, s1, 32)
    outputs = Conv2D(1, 1, padding="same", activation="sigmoid")(d4)
    model = Model(inputs, outputs, name="U-Net")
    return model
```

图11.80（续）

```python
def iou_coef(y_true, y_pred, smooth=1):
    intersection = K.sum(K.abs(y_true * y_pred), axis=[1,2,3])
    union = K.sum(y_true,[1,2,3])+K.sum(y_pred,[1,2,3])-intersection
    iou = K.mean((intersection + smooth) / (union + smooth), axis=0)
    return iou

def iou_coef_loss(y_true, y_pred):
    return -iou_coef(y_true, y_pred)

def iou_metric(y_true_in, y_pred_in, print_table=False):
    labels = label(y_true_in > 0.5)
    y_pred = label(y_pred_in > 0.5)
    true_objects = len(np.unique(labels))
    pred_objects = len(np.unique(y_pred))
    intersection = np.histogram2d(labels.flatten(), y_pred.flatten(), bins=(true_objects,
    pred_objects))[0]
    # 计算面积（用于查找所有对象之间的并集）
    area_true = np.histogram(labels, bins = true_objects)[0]
    area_pred = np.histogram(y_pred, bins = pred_objects)[0]
    area_true = np.expand_dims(area_true, -1)
    area_pred = np.expand_dims(area_pred, 0)
    union = area_true + area_pred - intersection;# 计算并集
    intersection = intersection[1:,1:]
    union = union[1:,1:]
    union[union == 0] = 1e-9
    iou = intersection / union; # 计算交并比
    # 精度辅助函数
    def precision_at(threshold, iou):
        matches = iou > threshold
        true_positives = np.sum(matches, axis=1) == 1  # 正确的对象
        false_positives = np.sum(matches, axis=0) == 0 # 遗漏的对象
        false_negatives = np.sum(matches, axis=1) == 0 # 多余的对象
        tp, fp, fn = np.sum(true_positives), np.sum(false_positives), np.sum(false_negatives)
        return tp, fp, fn
    prec = []
    if print_table:
        print("阈值\tTP\tFP\tFN\t精度")
    for t in np.arange(0.5, 1.0, 0.05):
        tp, fp, fn = precision_at(t, iou)
        if (tp + fp + fn) > 0:
            p = tp / (tp + fp + fn)
        else:
            p = 0
        if print_table:
            print("{:1.3f}\t{}\t{}\t{}\t{:1.3f}".format(t, tp, fp, fn, p))
        prec.append(p)
        if print_table:
            print("AP\t-\t-\t\t{:1.3f}".format(np.mean(prec)))
    return np.mean(prec)
```

图11.80（续）

def iou_metric_batch(y_true_in, y_pred_in):
    batch_size = y_true_in.shape[0]
    metric = []
    for batch in range(batch_size):
        value = iou_metric(y_true_in[batch], y_pred_in[batch])
        metric.append(value)
    return np.array(np.mean(metric), dtype=np.float32)

def my_iou_metric(label, pred):
    metric_value = tf.compat.v1.py_func(iou_metric_batch, [label, pred], tf.float32)
    return metric_value

input_shape = (img_dim, img_dim, 3)
model = build_unet(input_shape)
model.compile(optimizer='rmsprop', loss='binary_crossentropy', metrics=['accuracy', iou_coef])
model.summary()
model.fit(train_generator, steps_per_epoch=training_samples_size // 32,
          validation_data=val_generator, validation_steps=val_samples_size // 32, epochs=20)

random_val_samples = val_generator.__next__()
val_image_samples = random_val_samples[0]
val_mask_samples = random_val_samples[1]
predicted_masks = model.predict(val_image_samples)
predicted_masks[predicted_masks >= 0.5] = 1
predicted_masks[predicted_masks < 0.5] = 0

f, axarr = plt.subplots(5, 3, figsize=(6, 12))
for i in range(0, 5):
    axarr[i, 0].imshow(val_image_samples[i], cmap='gray'), axarr[i, 0].title.set_text('原始图像')
    axarr[i, 0].set_xticks([]), axarr[i, 0].set_yticks([])
    axarr[i, 1].imshow(val_mask_samples[i], cmap='gray'), axarr[i, 1].title.set_text('真实掩码')
    axarr[i, 1].set_xticks([]), axarr[i, 1].set_yticks([])
    axarr[i, 2].imshow(predicted_masks[i], cmap='gray'), axarr[i, 2].title.set_text('预测掩码')
    axarr[i, 2].set_xticks([]), axarr[i, 2].set_yticks([])
plt.tight_layout()

图 11.80（续）

```
Epoch 1/20
135/135 — 1370s 10s/step - accuracy: 0.7180 - iou_coef: 0.4654 - loss: 0.5620 - val_accuracy: 0.3742 - val_iou_coef: 0.0050 - val_loss: 4.5304
Epoch 10/20
135/135 — 1341s 10s/step - accuracy: 0.8142 - iou_coef: 0.5739 - loss: 0.3995 - val_accuracy: 0.7660 - val_iou_coef: 0.4971 - val_loss: 0.5482
Epoch 20/20
135/135 — 1408s 10s/step - accuracy: 0.8338 - iou_coef: 0.6000 - loss: 0.3589 - val_accuracy: 0.8276 - val_iou_coef: 0.5804 - val_loss: 0.3919
```

(a) 使用UNET进行图像分割时不同轮次的性能度量

图 11.81 UNET在森林分割数据集上的仿真结果。(a) 使用UNET进行图像分割时不同轮次的性能度量。(b) 样本训练图像。(c) 样本测试图像和UNET结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_838_0.png)

(b) 样本训练图像

(c) 样本测试图像和UNET结果

图 11.81（续）

##### 11.6.8 YOLO

YOLO（You Only Look Once，你只需看一次）是一种类似于GoogleNet的卷积神经网络（CNN）。它旨在通过单步过程检测图像中的物体。YOLO以图像作为输入，并通过深度卷积神经网络进行处理，以一次性找到并分类物体。YOLO架构包含24个卷积层、4个最大池化层和2个全连接层，如图11.82所示。首先，将输入图像调整为448 × 448像素。然后，应用1 × 1卷积来减少图像中的通道数，接着是3 × 3卷积以创建三维输出。大多数层使用ReLU激活函数，但最后一层使用线性激活函数。包含批量归一化和丢弃等方法以防止过拟合。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_839_0.png)

YOLO算法使用多种技术，如残差块、边界框回归、交并比（IoU）和非极大值抑制来检测物体。YOLO将输入图像划分为S × S个网格区域。如果一个物体的中心落在某个网格区域内，则该区域负责检测该物体。每个网格区域可以预测多个边界框及其相关的置信度分数，表示物体存在的可能性。在训练期间，每个物体只分配一个边界框预测器。IoU度量有助于模型确定预测框与实际物体的匹配程度。YOLO为每个物体选择与真实值具有最高IoU的预测器，使其能够随着时间的推移提高对不同大小和形状物体的检测精度。这种方法有助于增强图像中物体检测的整体效果。

###### 实验 11.30：使用YOLOv3模型进行物体检测

YOLO已经开发了多个版本，例如YOLOv1、YOLOv2、YOLOv3、YOLOv4、YOLOv5、YOLOv6和YOLOv7。每个版本都是在前一个版本的基础上构建的，并增强了诸如提高精度、加快处理速度以及更好地处理小物体等功能。本实验使用YOLOv3模型来检测输入图像中的物体。使用YOLOv3进行物体检测的Python代码如图11.83所示，其仿真结果如图11.84所示。

## 推断

从本实验中可以得出以下推断：

- 从图11.83中可以观察到，以下Conv2D、Input、BatchNormalization、LeakyReLU、ZeroPadding2D、UpSampling2D、add和concatenate层是从“Keras”库导入的。这证实了所有这些层都参与了YOLOv3模型的构建。
- 此Python代码包含卷积块、边界框和权重读取器函数。
- 图11.84展示了不同测试图像的物体检测结果及其各类别的准确率。

```python
# YOLOv3 模型
import struct
import numpy as np
from numpy import expand_dims
from tensorflow.keras.layers import Conv2D, Input, BatchNormalization, LeakyReLU,
    ZeroPadding2D, UpSampling2D, add, concatenate
from keras.models import Model
from keras.preprocessing.image import load_img
from keras.preprocessing.image import img_to_array
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

def conv_block(inp, convs, skip=True):
    x = inp
    count = 0
    for conv in convs:
        if count == (len(convs) - 2) and skip:
            skip_connection = x
        count += 1
        if conv['stride'] > 1: x = ZeroPadding2D(((1,0),(1,0)))(x)
        # 特殊的填充方式，因为darknet偏好左侧和顶部
        x = Conv2D(conv['filter'],
                   conv['kernel'],
                   strides=conv['stride'],
                   padding='valid' if conv['stride'] > 1 else 'same',
                   # 特殊的填充方式，因为darknet偏好左侧和顶部
                   name='conv_' + str(conv['layer_idx']),
                   use_bias=False if conv['bnorm'] else True)(x)
        if conv['bnorm']: x = BatchNormalization(epsilon=0.001, name='bnorm_' +
            str(conv['layer_idx']))(x)
        if conv['leaky']: x = LeakyReLU(alpha=0.1, name='leaky_' + str(conv['layer_idx']))(x)
```

图 11.83 使用YOLOv3模型进行物体检测的Python代码

824

11 使用机器学习和深度学习进行图像分析

```python
def make_yolov3_model():
    input_image = Input(shape=(None, None, 3))
    # 第0层 => 第4层
    x = conv_block(input_image, [{'filter': 32, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 0},
                                  {'filter': 64, 'kernel': 3, 'stride': 2, 'bnorm': True, 'leaky': True, 'layer_idx': 1},
                                  {'filter': 32, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 2},
                                  {'filter': 64, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 3}])
    # 第5层 => 第8层
    x = conv_block(x, [{'filter': 128, 'kernel': 3, 'stride': 2, 'bnorm': True, 'leaky': True, 'layer_idx': 5},
                       {'filter': 64, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 6},
                       {'filter': 128, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 7}])
    # 第9层 => 第11层
    x = conv_block(x, [{'filter': 64, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 9},
                       {'filter': 128, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 10}])
    # 第12层 => 第15层
    x = conv_block(x, [{'filter': 256, 'kernel': 3, 'stride': 2, 'bnorm': True, 'leaky': True, 'layer_idx': 12},
                       {'filter': 128, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 13},
                       {'filter': 256, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 14}])
    # 第16层 => 第36层
    for i in range(7):
        x = conv_block(x, [{'filter': 128, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 16+i*3},
                           {'filter': 256, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 17+i*3}])
    skip_36 = x
    # 第37层 => 第40层
    x = conv_block(x, [{'filter': 512, 'kernel': 3, 'stride': 2, 'bnorm': True, 'leaky': True, 'layer_idx': 37},
                       {'filter': 256, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 38},
                       {'filter': 512, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 39}])
    # 第41层 => 第61层
    for i in range(7):
        x = conv_block(x, [{'filter': 256, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 41+i*3},
                           {'filter': 512, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 42+i*3}])
    skip_61 = x
    # 第62层 => 第65层
    x = conv_block(x, [{'filter': 1024, 'kernel': 3, 'stride': 2, 'bnorm': True, 'leaky': True, 'layer_idx': 62},
                       {'filter': 512, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 63},
                       {'filter': 1024, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 64}])
    # 第66层 => 第74层
    for i in range(3):
        x = conv_block(x, [{'filter': 512, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 66+i*3},
                           {'filter': 1024, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 67+i*3}], skip=True)
    # 第75层 => 第79层
    x = conv_block(x, [{'filter': 512, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 75},
                       {'filter': 1024, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 76},
                       {'filter': 512, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 77},
                       {'filter': 1024, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 78},
                       {'filter': 512, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 79}], skip=False)
```

图 11.83（续）

#### 11.6 深度学习算法

```python
# 第 80 层 => 第 82 层
yolo_82 = conv_block(x, [{'filter': 1024, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 80},
                        {'filter': 255, 'kernel': 1, 'stride': 1, 'bnorm': False, 'leaky': False, 'layer_idx': 81}],
                    skip=False)
# 第 83 层 => 第 86 层
x = conv_block(x, [{'filter': 256, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 84}],
                skip=False)
x = UpSampling2D(2)(x)
x = concatenate([x, skip_61], axis=-1)
# 第 87 层 => 第 91 层
x = conv_block(x, [{'filter': 256, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 87},
                    {'filter': 512, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 88},
                    {'filter': 256, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 89},
                    {'filter': 512, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 90},
                    {'filter': 256, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 91}],
                skip=False)
# 第 92 层 => 第 94 层
yolo_94 = conv_block(x, [{'filter': 512, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 92},
                        {'filter': 255, 'kernel': 1, 'stride': 1, 'bnorm': False, 'leaky': False, 'layer_idx': 93}],
                    skip=False)
# 第 95 层 => 第 98 层
x = conv_block(x, [{'filter': 128, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 96}],
                skip=False)
x = UpSampling2D(size=(2, 2))(x)
# x = UpSampling2D(2)(x)
x = concatenate([x, skip_36], axis=-1)
# 第 99 层 => 第 106 层
yolo_106 = conv_block(x, [{'filter': 128, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 99},
                        {'filter': 256, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 100},
                        {'filter': 128, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 101},
                        {'filter': 256, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 102},
                        {'filter': 128, 'kernel': 1, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 103},
                        {'filter': 256, 'kernel': 3, 'stride': 1, 'bnorm': True, 'leaky': True, 'layer_idx': 104},
                        {'filter': 255, 'kernel': 1, 'stride': 1, 'bnorm': False, 'leaky': False, 'layer_idx': 105}],
                    skip=False)
model = Model(input_image, [yolo_82, yolo_94, yolo_106])
return model

class WeightReader:
    def __init__(self, weight_file):
        with open(weight_file, 'rb') as w_f:
            major,    = struct.unpack('I', w_f.read(4))
            minor,    = struct.unpack('I', w_f.read(4))
            revision, = struct.unpack('I', w_f.read(4))
            if (major*10 + minor) >= 2 and major < 1000 and minor < 1000:
                w_f.read(8)
            else:
                w_f.read(4)
            transpose = (major > 1000) or (minor > 1000)
            binary = w_f.read()
        self.offset = 0
        self.all_weights = np.frombuffer(binary, dtype='float32')

    def read_bytes(self, size):
        self.offset = self.offset + size
        return self.all_weights[self.offset-size:self.offset]

    def load_weights(self, model):
        for i in range(106):
            try:
                conv_layer = model.get_layer('conv_' + str(i))
                print("正在加载第 " + str(i) + " 个卷积层的权重")
                if i not in [81, 93, 105]:
                    norm_layer = model.get_layer('bnorm_' + str(i))
                    size = np.prod(norm_layer.get_weights()[0].shape)
                    beta  = self.read_bytes(size) # 偏置
                    gamma = self.read_bytes(size) # 缩放
                    mean  = self.read_bytes(size) # 均值
                    var   = self.read_bytes(size) # 方差
                    weights = norm_layer.set_weights([gamma, beta, mean, var])
                if len(conv_layer.get_weights()) > 1:
                    bias  = self.read_bytes(np.prod(conv_layer.get_weights()[1].shape))
                    kernel = self.read_bytes(np.prod(conv_layer.get_weights()[0].shape))
                    kernel = kernel.reshape(list(reversed(conv_layer.get_weights()[0].shape)))
                    kernel = kernel.transpose([2,3,1,0])
                    conv_layer.set_weights([kernel, bias])
                else:
                    kernel = self.read_bytes(np.prod(conv_layer.get_weights()[0].shape))
                    kernel = kernel.reshape(list(reversed(conv_layer.get_weights()[0].shape)))
                    kernel = kernel.transpose([2,3,1,0])
                    conv_layer.set_weights([kernel])
            except ValueError:
                print("未找到第 " + str(i) + " 个卷积层")

    def reset(self):
        self.offset = 0

class BoundBox:
    def __init__(self, xmin, ymin, xmax, ymax, objness=None, classes=None):
        self.xmin = xmin
        self.ymin = ymin
        self.xmax = xmax
        self.ymax = ymax
        self.objness = objness
        self.classes = classes
        self.label = -1
        self.score = -1

    def get_label(self):
        if self.label == -1:
            self.label = np.argmax(self.classes)
        return self.label

    def get_score(self):
        if self.score == -1:
            self.score = self.classes[self.get_label()]
        return self.score

def sigmoid(x):
    return 1. / (1. + np.exp(-x))

def decode_netout(netout, anchors, obj_thresh, net_h, net_w):
    grid_h, grid_w = netout.shape[:2]
    nb_box = 3
    netout = netout.reshape((grid_h, grid_w, nb_box, -1))
    nb_class = netout.shape[-1] - 5
    boxes = []
    netout[..., :2]  = sigmoid(netout[..., :2])
    netout[..., 4:]  = sigmoid(netout[..., 4:])
    netout[..., 5:]  = netout[..., 4][..., np.newaxis] * netout[..., 5:]
    netout[..., 5:] *= netout[..., 5:] > obj_thresh
    for i in range(grid_h*grid_w):
        row = i / grid_w
        col = i % grid_w
        for b in range(nb_box):
            # 第4个元素是目标性得分
            objectness = netout[int(row)][int(col)][b][4]
            if(objectness.all() <= obj_thresh): continue
            # 前4个元素是 x, y, w, 和 h
            x, y, w, h = netout[int(row)][int(col)][b][:4]
            x = (col + x) / grid_w # 中心位置，单位：图像宽度
            y = (row + y) / grid_h # 中心位置，单位：图像高度
            w = anchors[2 * b + 0] * np.exp(w) / net_w # 单位：图像宽度
            h = anchors[2 * b + 1] * np.exp(h) / net_h # 单位：图像高度
            # 最后几个元素是类别概率
            classes = netout[int(row)][col][b][5:]
            box = BoundBox(x-w/2, y-h/2, x+w/2, y+h/2, objectness, classes)
            boxes.append(box)
    return boxes

def correct_yolo_boxes(boxes, image_h, image_w, net_h, net_w):
    new_w, new_h = net_w, net_h
    for i in range(len(boxes)):
        x_offset, x_scale = (net_w - new_w)/2./net_w, float(new_w)/net_w
        y_offset, y_scale = (net_h - new_h)/2./net_h, float(new_h)/net_h
        boxes[i].xmin = int((boxes[i].xmin - x_offset) / x_scale * image_w)
        boxes[i].xmax = int((boxes[i].xmax - x_offset) / x_scale * image_w)
        boxes[i].ymin = int((boxes[i].ymin - y_offset) / y_scale * image_h)
        boxes[i].ymax = int((boxes[i].ymax - y_offset) / y_scale * image_h)

def interval_overlap(interval_a, interval_b):
    x1, x2 = interval_a
    x3, x4 = interval_b
    if x3 < x1:
        if x4 < x1:
            return 0
        else:
            return min(x2,x4) - x1
    else:
        if x2 < x3:
            return 0
        else:
            return min(x2,x4) - x3

def bbox_iou(box1, box2):
    intersect_w = interval_overlap([box1.xmin, box1.xmax], [box2.xmin, box2.xmax])
    intersect_h = interval_overlap([box1.ymin, box1.ymax], [box2.ymin, box2.ymax])
    intersect = intersect_w * intersect_h
    w1, h1 = box1.xmax-box1.xmin, box1.ymax-box1.ymin
    w2, h2 = box2.xmax-box2.xmin, box2.ymax-box2.ymin
    union = w1*h1 + w2*h2 - intersect
    return float(intersect) / union

def do_nms(boxes, nms_thresh):
    if len(boxes) > 0:
        nb_class = len(boxes[0].classes)
    else:
        return
    for c in range(nb_class):
        sorted_indices = np.argsort([-box.classes[c] for box in boxes])
        for i in range(len(sorted_indices)):
            index_i = sorted_indices[i]
            if boxes[index_i].classes[c] == 0: continue
            for j in range(i+1, len(sorted_indices)):
                index_j = sorted_indices[j]
                if bbox_iou(boxes[index_i], boxes[index_j]) >= nms_thresh:
                    boxes[index_j].classes[c] = 0

def get_boxes(boxes, labels, thresh):
    v_boxes, v_labels, v_scores = list(), list(), list()
    # 遍历所有边界框
    for box in boxes:
        for i in range(len(labels)):
            if box.classes[i] > thresh:
                v_boxes.append(box)
                v_labels.append(labels[i])
                v_scores.append(box.classes[i]*100)
    return v_boxes, v_labels, v_scores

def draw_boxes(filename, v_boxes, v_labels, v_scores):
    plt.figure(figsize=(20,10))
    data = plt.imread(filename)
    plt.imshow(data)# 绘制图像
    ax = plt.gca()
    for i in range(len(v_boxes)):
        box = v_boxes[i]
        y1, x1, y2, x2 = box.ymin, box.xmin, box.ymax, box.xmax
        width, height = x2 - x1, y2 - y1
        rect = Rectangle((x1, y1), width, height, fill=False, color='red',lw=3)
        ax.add_patch(rect)
        label = "%s (%.3f)" % (v_labels[i], v_scores[i])
        plt.text(x1-20, y1-20, label, color='blue',fontsize=18)
        plt.axis('off')
    plt.show()
```

def load_image(filename, shape):
    img = load_img(filename)
    width, height = img.size
    img = load_img(filename, target_size=shape)
    img = img_to_array(img)  # 转换为numpy数组
    img = img.astype('float32')  # 将像素值缩放到[0, 1]
    img /= 255.0
    img = expand_dims(img, 0)
    return img, width, height

model = make_yolov3_model()
weight_reader = WeightReader("D:\Veeraa 2021\PSG\DIP using Python\YOLO\yolov3.weights")
weight_reader.load_weights(model)
input_w, input_h = 416, 416
input_filename = "D:\Veeraa 2021\PSG\DIP using Python\YOLO\office.jpg"
l1, image_w, image_h = load_image(input_filename, (input_w, input_h))
out = model.predict(l1)  # 进行预测
print([a.shape for a in out])
anchors = [[116,90, 156,198, 373,326], [30,61, 62,45, 59,119], [10,13, 16,30, 33,23]]
class_threshold = 0.7
boxes = list()
for i in range(len(out)):
    boxes += decode_netout(out[i][0], anchors[i], class_threshold, input_h, input_w)
correct_yolo_boxes(boxes, image_h, image_w, input_h, input_w)
do_nms(boxes, 0.4)
labels = []
with open("D:\Veeraa 2021\PSG\DIP using Python\YOLO\coco.names", "r") as f:
    labels = [line.strip() for line in f.readlines()]
v_boxes, v_labels, v_scores = get_boxes(boxes, labels, class_threshold)
for i in range(len(v_boxes)):
    print(v_labels[i], v_scores[i])
draw_boxes(input_filename, v_boxes, v_labels, v_scores)

图 11.83（续）

![](img/f88e6a966edb922bd0b2ae87662c6c4b_846_0.png)

图 11.84 YOLOv3模型的目标检测结果。(a) “办公室”图像。(b) “狗”图像。(c) “餐桌”图像。(d) “足球”图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_847_0.png)

卡车 94.48875784873962
自行车 98.66693615913391
狗 99.73618984222412

(b) “狗”图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_847_1.png)

瓶子 99.31203722953796
酒杯 98.65633845329285
酒杯 85.87427735328674
花瓶 99.93102550506592

(c) “餐桌”图像

![](img/f88e6a966edb922bd0b2ae87662c6c4b_847_2.png)

人 99.99862909317017
人 99.89579916000366
人 99.97996687889099
人 99.92873668670654
人 89.49975371360779
运动球 99.93001818656921

(d) “足球”图像

图 11.84（续）

##### 11.6.9 循环神经网络（RNN）

循环神经网络（RNN）是一种为处理和分析序列数据而设计的人工神经网络，其中输入的顺序很重要。与传统的前馈神经网络不同，RNN具有循环连接，使其能够维持内部状态或对过去输入的记忆。这种“记住”先前信息的能力使RNN能够对序列数据中的时间依赖性进行建模，使其在时间序列预测、自然语言处理、语音识别和视频分析等任务中特别有效。在RNN中，每个时间步的输出不仅受当前输入的影响，还受隐藏状态的影响，该隐藏状态编码了来自先前时间步的信息。

循环神经网络（RNN）由多个具有固定激活函数的单元组成，每个单元对应序列中的一个特定时间步。RNN的架构如图11.85所示。从该图中可以观察到，该架构包含一个输入层（X）、一个带有循环的隐藏层（h）、一个输出层（Y）以及权重（U、V和W）。在每个时间步，这些单元维持一个称为隐藏状态（h）的内部状态，该状态存储了网络从先前时间步累积的知识。隐藏状态本质上代表了网络的“记忆”，编码了影响当前输出（Y）的过去信息。随着网络处理序列，隐藏状态在每个时间步都会更新，反映了网络对输入数据的理解随时间的变化。输入层（X）接收并处理外部输入，然后将其传递到下一层。在中间层，隐藏层（h）包含多个单元，每个单元都有自己的激活函数、权重和偏置。这些隐藏层协同工作，将输入数据转换为一种形式，使网络能够根据序列中的时间模式进行预测或生成输出。当信息流经RNN时，每个隐藏层根据当前输入和先前的隐藏状态更新其激活值，使网络能够捕获随时间变化的依赖关系和关系。这种独特的结构使RNN能够处理序列数据，使其在语音识别、语言建模和时间序列预测任务中非常有效。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_848_0.png)

图 11.85 循环神经网络的架构。(a) 循环神经元。(b) RNN展开

### RNN网络的步骤：

-   **步骤1：** 对于每个时间步$t$，将当前输入$X_t$提供给网络。
-   **步骤2：** 隐藏状态$h_t$通过结合当前时间步的输入和先前的隐藏状态$h_{t-1}$，使用激活函数（如tanh或ReLU）计算得出。
-   **步骤3：** 当前隐藏状态$h_t$成为下一个时间步的先前隐藏状态$h_{t-1}$。
-   **步骤4：** 处理完所有时间步后，使用输出激活函数计算最终隐藏状态$h_t$以计算输出$Y_t$。
-   **步骤5：** 将输出$Y_t$与实际目标输出$Y_{true}$进行比较，并计算误差。然后使用梯度下降或其他优化方法将误差通过网络反向传播以调整权重。

然而，标准RNN在学习长期依赖关系时面临挑战，这是由于梯度消失问题。当网络通过反向传播学习时，梯度可能变得非常小，使得模型在处理长序列时难以更新早期层的权重。这种限制可能导致网络忘记序列早期的关键信息。为了克服这一点，引入了RNN的变体，如长短期记忆（LSTM）网络和门控循环单元（GRU）。这些模型使用特殊的门控机制来控制信息流，并允许网络在较长的序列中保留重要信息，从而缓解梯度消失问题。

RNN，包括LSTM和GRU，一直是开发涉及序列数据任务模型的基础。它们已广泛应用于机器翻译、语音合成、情感分析，甚至文本生成等应用。虽然像Transformer这样的新架构在某些领域（特别是在自然语言处理领域）已经超越了RNN，但RNN仍然是深度学习工具箱中用于某些序列建模任务的关键部分。

###### 实验11.31：用于回归任务的简单循环神经网络

本实验讨论了使用RNN预测谷歌股票价格。谷歌股票价格数据集包含两个CSV（逗号分隔值）文件，其中包含用于训练和评估的历史股票价格数据。数据集中的每一行代表一个交易日，各列提供了与当天谷歌股票相关的各种信息。使用RNN预测谷歌股票价格的Python代码如图11.86所示，其仿真结果如图11.87所示。

## 推断

从图11.86可以得出以下推断：

-   顺序CNN模型从Keras导入，SimpleRNN、Dense和Dropout层从Keras层导入。输入数据集的预处理由MinMaxScaler完成，该工具从sklearn库导入。

```python
## RNN
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler
from keras.models import Sequential
from keras.layers import Dense, SimpleRNN, Dropout

train_DS = pd.read_csv('Google_Stock_Price_Train.csv')
train = train_DS.loc[:, ['Open']].values
scaler = MinMaxScaler(feature_range = (0, 1))
train_scaled = scaler.fit_transform(train)
X_train, y_train = [], []
timesteps = 75
for i in range(timesteps, 1250):
    X_train.append(train_scaled[i - timesteps:i, 0])
    y_train.append(train_scaled[i, 0])
X_train, y_train = np.array(X_train), np.array(y_train)
X_train = np.reshape(X_train, (X_train.shape[0], X_train.shape[1], 1))
RNN = Sequential()  # 初始化RNN
RNN.add(SimpleRNN(units = 75, activation='relu', return_sequences=True, input_shape=
(X_train.shape[1],1)))
RNN.add(Dropout(0.2))  # 第一层RNN层
RNN.add(SimpleRNN(units = 75, activation='relu', return_sequences=True))
RNN.add(Dropout(0.2))  # 第二层RNN层
RNN.add(SimpleRNN(units = 75, activation='relu', return_sequences=True))
RNN.add(Dropout(0.2))  # 第三层RNN层
RNN.add(SimpleRNN(units = 75))
RNN.add(Dropout(0.2))
RNN.add(Dense(units = 1))  # 输出层
RNN.compile(optimizer='adam', loss= 'mean_squared_error')  # 编译
RNN.fit(X_train, y_train, epochs=100, batch_size=32)  # 训练
print('RNN Model:', RNN.summary())
test_DS = pd.read_csv('Google_Stock_Price_Test.csv')
True_stock_price = test_DS.loc[:, ['Open']].values
total_DS = pd.concat((train_DS['Open'], test_DS['Open']), axis=0)
inputs = total_DS[len(total_DS)-len(test_DS) - timesteps:].values.reshape(-1,1)
inputs = scaler.transform(inputs)  # 最小-最大缩放器
X_test = []
for i in range(timesteps, 95):
    X_test.append(inputs[i-timesteps:i,0])
X_test = np.array(X_test)
X_test = np.reshape(X_test, (X_test.shape[0], X_test.shape[1], 1))
predicted_stock_price = RNN.predict(X_test)
predicted_stock_price = scaler.inverse_transform(predicted_stock_price)
plt.plot(True_stock_price, color='green', label='True Google Stock Price')
plt.plot(predicted_stock_price, color='black', label='Predicted Google Stock Price')
plt.title('Google Stock Price Prediction'),plt.xlabel('Time')
plt.ylabel('Google Stock Price'),plt.legend(),plt.show()
```

图 11.86 RNN模型的Python代码

模型："sequential"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| simple_rnn (SimpleRNN) | (None, 75, 75) | 5,775 |
| dropout (Dropout) | (None, 75, 75) | 0 |
| simple_rnn_1 (SimpleRNN) | (None, 75, 75) | 11,325 |
| dropout_1 (Dropout) | (None, 75, 75) | 0 |
| simple_rnn_2 (SimpleRNN) | (None, 75, 75) | 11,325 |
| dropout_2 (Dropout) | (None, 75, 75) | 0 |
| simple_rnn_3 (SimpleRNN) | (None, 75) | 11,325 |
| dropout_3 (Dropout) | (None, 75) | 0 |
| dense (Dense) | (None, 1) | 76 |

总参数：119,480 (466.72 KB)
可训练参数：39,826 (155.57 KB)
不可训练参数：0 (0.00 B)
优化器参数：79,654 (311.15 KB)

## (a) RNN 模型摘要

![](img/f88e6a966edb922bd0b2ae87662c6c4b_851_0.png)

## (b) RNN 模型的真实值与预测值

图 11.87 RNN 模型的仿真结果。(a) RNN 模型摘要。(b) RNN 模型的真实值与预测值

该 RNN 模型由 SimpleRNN、Dropout 和 Dense 层构建而成。此处，使用 ReLU 激活函数和 Adam 优化器，以均方误差损失函数编译 RNN 模型。

从图 11.87 可观察到以下推断：

- 该 RNN 由四个带有 ReLU 激活函数的 SimpleRNN 层组成，最后一层是 Dense 层，用作输出层。
- 绘制了谷歌股票价格的真实值与预测值。

##### 11.6.10 生成对抗网络 (GANs)

生成对抗网络 (GANs) 是深度学习中的一个革命性概念，由 Ian Goodfellow 及其合作者于 2014 年提出。生成建模的主要目标是自主地从输入数据中学习模式，使模型能够生成与原始数据集高度相似的新样本。GANs 旨在通过利用两个神经网络——生成器和判别器——来生成与给定数据集相似的新数据样本，这两个网络在一个动态的、类似游戏的框架中相互竞争。对抗训练使这些模型能够参与一个竞争过程，其中生成器逐渐提高其生成逼真样本的能力，最终达到能够成功欺骗判别器约一半时间的水平。这种竞争促进了高度逼真的合成数据的创建，在图像合成、视频生成和数据增强等领域具有广泛的应用。GAN 的框图如图 11.88 所示。

生成对抗网络 (GANs) 由两个关键组件组成：

**生成器：** 专注于学习一个捕捉数据如何创建的生成模型，使用概率框架来模拟数据生成过程。

**判别器：** 指的是生成的样本与数据集中的真实图像进行评估的竞争动态。使用判别器来区分真实图像和生成的图像，从而促进对抗设置。

**GAN 中的生成器** 生成器是生成对抗网络 (GAN) 的关键组件，负责创建新的、逼真的数据样本。它以随机噪声作为输入，并将其转换为复杂的数据表示，例如图像或文本，通常使用深度神经网络。生成器是一种神经网络，其任务是从随机噪声向量（通常从高斯分布或均匀分布中抽取）创建合成数据。其目标是生成与真实数据无法区分的样本。生成器通过上采样或反卷积（对于图像数据）层将低维噪声输入转换为高维数据。随着时间的推移，随着生成器的改进，它变得越来越擅长生成逼真的输出。

![](img/f88e6a966edb922bd0b2ae87662c6c4b_853_0.png)

**图 11.88** GAN 模型框图

通过训练，生成器通过调整其参数来学习训练数据的底层分布。这是通过反向传播实现的，生成器微调其层以产生与真实数据高度相似的输出。生成器的成功在于其能够创建高质量、多样化的样本，从而有效地欺骗判别器。

**生成器损失** 生成器在 GAN 中的目标是生成足够逼真的合成样本以欺骗判别器。这是通过最小化其损失函数 (JG) 来实现的，该函数鼓励判别器将生成的样本分类为真实样本。损失函数定义为：

$$JG = -\frac{1}{m} \sum_{i=1}^{m} \log D(G(Z_i))$$

其中 “JG” 衡量生成器欺骗判别器的有效程度。“logD(G(Zi))” 表示判别器将生成的样本分类为真实样本的对数概率。生成器旨在通过最大化判别器将生成数据误分类为真实数据的似然度（即最大化 logD(G(Zi))）来最小化此损失，从而生成高度逼真的合成样本。

**GAN 中的判别器** 在生成对抗网络 (GANs) 中，判别器是一种人工神经网络，旨在将输入分类为真实（来自训练数据集）或虚假（由生成器生成）。它充当二元分类器，评估输入样本并分配一个表示其真实性的概率分数。它通过学习识别真实样本的特征模式和特征来评估数据的真实性。判别器的架构通常涉及用于特征提取的卷积层和用于二元分类的全连接层。随着训练的进行，判别器学会更准确地识别虚假数据。

在训练过程中，判别器学会区分来自数据集的真实数据和由生成器创建的人工样本。随着时间的推移，它会优化其参数以提高准确性和熟练度。对于图像数据，其架构通常包含卷积层或其他特定领域的结构。对抗训练的目标是最大化判别器正确识别真实样本为真实、生成样本为虚假的能力。通过生成器和判别器之间的迭代交互，GAN 不断演进以生成高度逼真的合成数据。

**判别器损失** 判别器的目标是最小化准确分类真实样本和生成样本的负对数似然。这是通过以下损失函数实现的：

$$JD = -\frac{1}{m}\sum_{i=1}^{m}\log D(X_i) - \frac{1}{m}\sum_{i=1}^{m}(1 - \log D(G(Z_i)))$$

其中 “$JD$” 衡量判别器区分真实样本和生成样本的能力。“$\log D(X_i)$” 表示判别器正确分类真实样本的对数概率。“$\log D(G(Z_i))$” 是判别器正确识别生成样本为虚假的对数概率。判别器通过最小化此损失来准确分类真实和人工样本，从而提高其在对抗过程中的性能。

**极小极大损失** GAN 中的整体对抗训练目标基于一个极小极大优化问题，表示为：

$$\min_G \max_D E_{X \sim p_{data}(X)} [\log D(X)] + E_{Z \sim p_Z(Z)} [\log(1 - D(G(Z)))]$$

其中 “$G$” 是生成器网络，“$D$” 是判别器网络，“$X$” 是从真实数据分布 “$p_{data}(X)$” 中抽取的真实数据样本。“$Z$” 是从先验分布 $p_Z(Z)$ 中采样的随机噪声。“$D(X)$” 是判别器正确识别真实数据为真实的概率。$D(G(Z))$ 是判别器将生成数据分类为真实的概率。生成器旨在最小化此目标，而判别器则试图最大化它，从而导致一种动态平衡，推动两个网络迭代改进。目标是达到纳什均衡，此时生成器产生的样本与真实数据如此难以区分，以至于判别器以相等的概率（0.5）对真实数据和虚假数据进行分类。

然而，训练 GANs 并非没有挑战。一个主要问题是模式崩溃，即生成器学会产生有限种类的输出，忽略了完整的数据分布。另一个困难是训练不稳定，当判别器变得过于强大时，可能导致生成器停滞不前。此外，GANs 对超参数（如学习率、批大小和架构设计）敏感，需要精心调整才能进行有效的训练。

生成对抗网络（GAN）的应用广泛且具有变革性。在图像合成领域，GAN能够创建物体、场景或人物的逼真图像。它们被用于风格迁移，即将一幅图像的艺术风格应用于另一幅图像。GAN实现了超分辨率技术，能够将低分辨率图像增强为高分辨率图像，从而提升图像质量。在数据增强方面，GAN生成合成训练样本，以在数据有限的情况下提升模型性能。此外，GAN还应用于视频合成（创建动画或序列）以及异常检测（通过比较生成数据与观测输入来识别异常模式）。总体而言，GAN已成为生成式建模的基石，推动了人工智能在创建逼真且高质量合成数据方面的边界。它们持续演进，解决其固有挑战，并为各行业的创新开辟新的可能性。

## GAN的实现

实现GAN需要遵循以下步骤：

- **步骤1：** 初始化：生成器（$G$）创建合成数据，判别器（$D$）评估数据是真实的还是伪造的。
- **步骤2：** 生成：“$G$”以随机噪声向量作为输入，并将其转换为数据样本（例如图像）。
- **步骤3：** 判别：“$D$”分析真实数据（来自训练集）和生成的数据，输出真实性概率。
- **步骤4：** 对抗训练：“$G$”通过试图“欺骗”$D$将伪造数据分类为真实数据来改进。“$D$”则完善其区分真实数据与伪造数据的能力。
- **步骤5：** 进展：随着训练的继续，“$G$”生成的数据越来越逼真，使得“$D$”更难区分真实与伪造。当“$G$”持续生成与真实样本无法区分的数据时，即认为其训练良好。

###### 实验11.32：用于图像生成的DCGAN实现

本实验讨论了在Python环境中实现DCGAN。DCGAN是一种生成对抗网络，用于使用深度学习机制生成二维图像。在实现中，使用MNIST数据集训练DCGAN模型，并将输入的噪声数据作为已训练模型的输入，该模型生成MNIST数据。GAN的Python代码如图11.89所示，其仿真结果如图11.90所示。

## 推断

从本实验中可以得出以下推断：

- 从图11.89中，可以观察到MNIST数据已加载，并且使用深度学习概念实现了两个主要函数：“生成器”和“判别器”。“make_generator_model()”函数用作生成器模型，当噪声数据作为输入时，它生成二维图像。
- “make_discriminator_model()”函数用作判别器模型，它判别生成器模型生成的输出。

```python
#DCGAN
import tensorflow as tf
import matplotlib.pyplot as plt
import os
import PIL
from tensorflow.keras import layers
import time
from IPython import display
(train_images, train_labels), (_, _) = tf.keras.datasets.mnist.load_data()
train_images = train_images.reshape(train_images.shape[0], 28, 28, 1).astype('float32')
train_images = (train_images - 127.5) / 127.5 # Normalize the images to [-1, 1]
BUFFER_SIZE, BATCH_SIZE = 10000,128
train_dataset = tf.data.Dataset.from_tensor_slices(train_images).shuffle(BUFFER_SIZE).batch(BATCH_SIZE)
def make_generator_model():
    Generator = tf.keras.Sequential()
    Generator.add(layers.Dense(7*7*256, use_bias=False, input_shape=(100,)))
    Generator.add(layers.BatchNormalization())
    Generator.add(layers.LeakyReLU())
    Generator.add(layers.Reshape((7, 7, 256)))
    assert Generator.output_shape == (None, 7, 7, 256) # Note: None is the batch size
    Generator.add(layers.Conv2DTranspose(128, (5, 5), strides=(1, 1), padding='same',
    use_bias=False))
    assert Generator.output_shape == (None, 7, 7, 128)
    Generator.add(layers.BatchNormalization())
    Generator.add(layers.LeakyReLU())
    Generator.add(layers.Conv2DTranspose(64, (5, 5), strides=(2, 2), padding='same',
    use_bias=False))
    assert Generator.output_shape == (None, 14, 14, 64)
    Generator.add(layers.BatchNormalization())
    Generator.add(layers.LeakyReLU())
    Generator.add(layers.Conv2DTranspose(1, (5, 5), strides=(2, 2), padding='same',
    use_bias=False, activation='tanh'))
    assert Generator.output_shape == (None, 28, 28, 1)
    return Generator
Generator = make_generator_model()
noise = tf.random.normal([1, 100])
generated_image = Generator(noise, training=False)
plt.imshow(generated_image[0, :, :, 0], cmap='gray'),
plt.title('Noisy Image'),plt.xticks([]),plt.yticks([])
```

图11.89 DCGAN模型的Python代码

```python
def make_discriminator_model():
    Discriminator = tf.keras.Sequential()
    Discriminator.add(layers.Conv2D(64, (5, 5), strides=(2, 2), padding='same',input_shape=[28,
    28, 1]))
    Discriminator.add(layers.LeakyReLU())
    Discriminator.add(layers.Dropout(0.3))
    Discriminator.add(layers.Conv2D(128, (5, 5), strides=(2, 2), padding='same'))
    Discriminator.add(layers.LeakyReLU())
    Discriminator.add(layers.Dropout(0.3))
    Discriminator.add(layers.Flatten())
    Discriminator.add(layers.Dense(1))
    return Discriminator
Discriminator = make_discriminator_model()
decision = Discriminator(generated_image)
print (decision)
cross_entropy = tf.keras.losses.BinaryCrossentropy(from_logits=True)
def Discriminator_loss(real_output, fake_output):
    real_loss = cross_entropy(tf.ones_like(real_output), real_output)
    fake_loss = cross_entropy(tf.zeros_like(fake_output), fake_output)
    total_loss = real_loss + fake_loss
    return total_loss
def Generator_loss(fake_output):
    return cross_entropy(tf.ones_like(fake_output), fake_output)
Generator_optimizer = tf.keras.optimizers.Adam(1e-4)
Discriminator_optimizer = tf.keras.optimizers.Adam(1e-4)
checkpoint_dir = './training_checkpoints'
checkpoint_prefix = os.path.join(checkpoint_dir, "ckpt")
checkpoint = tf.train.Checkpoint(generator_optimizer=Generator_optimizer,
                                discriminator_optimizer=Discriminator_optimizer,
                                generator=Generator,discriminator=Discriminator)
EPOCHS, noise_dim, num_examples_to_generate  = 50, 100, 9
seed = tf.random.normal([num_examples_to_generate, noise_dim])
@tf.function
def train_step(images):
    noise = tf.random.normal([BATCH_SIZE, noise_dim])
    with tf.GradientTape() as gen_tape, tf.GradientTape() as disc_tape:
        generated_images = Generator(noise, training=True)
        real_output = Discriminator(images, training=True)
        fake_output = Discriminator(generated_images, training=True)
        gen_loss = Generator_loss(fake_output)
        disc_loss = Discriminator_loss(real_output, fake_output)
        gradients_of_generator = gen_tape.gradient(gen_loss, Generator.trainable_variables)
        gradients_of_discriminator = disc_tape.gradient(disc_loss, Discriminator.trainable_variables)
        Generator_optimizer.apply_gradients(zip(gradients_of_generator,
        Generator.trainable_variables))
        Discriminator_optimizer.apply_gradients(zip(gradients_of_discriminator,
        Discriminator.trainable_variables))
```

图11.89（续）

```python
def train(dataset, epochs):
    for epoch in range(epochs):
        start = time.time()
        for image_batch in dataset:
            train_step(image_batch)
        display.clear_output(wait=True)
        generate_and_save_images(Generator, epoch + 1, seed)
        if (epoch + 1) % 15 == 0:
            checkpoint.save(file_prefix = checkpoint_prefix)
        print ('Time for epoch {} is {} sec'.format(epoch + 1, time.time()-start))
    display.clear_output(wait=True)
    generate_and_save_images(Generator, epochs, seed)

def generate_and_save_images(model, epoch, test_input):
    predictions = model(test_input, training=False)
    fig = plt.figure(figsize=(4, 4))
    for i in range(predictions.shape[0]):
        plt.subplot(3, 3, i+1)
        plt.imshow(predictions[i, :, :, 0] * 127.5 + 127.5, cmap='gray')
        plt.axis('off')
train(train_dataset, EPOCHS)
checkpoint.restore(tf.train.latest_checkpoint(checkpoint_dir))

def display_image(epoch_no):
    return PIL.Image.open('image_at_epoch_{:04d}.png'.format(epoch_no))
display_image(EPOCHS)
```

图11.89（续）

- “Discriminator_loss”函数用于借助“BinaryCrossentropy”损失度量来识别生成器生成的图像是真实图像还是伪造图像。
- 在训练过程“train_step(images)”中，生成器的输入是“噪声”，判别器获得两个输入：真实输入图像和生成器生成的图像，其对应的输出是“真实输出”和“伪造输出”。
- 生成器损失通过判别器的伪造输出获得，判别器损失通过判别器的真实输出获得。
- 图11.90显示了输入的噪声图像以及DCGAN在第50个训练周期生成的9张图像。

##### 11.6.11 CycleGAN

CycleGAN（循环一致性生成对抗网络）是一种用于无监督图像到图像转换的GAN架构。它能够将图像从一个域转换到另一个域（例如，马到斑马，夏季到冬季景观），而无需配对的训练样本。这在配对数据不可用或收集不切实际的情况下尤其有用。

CycleGAN旨在将一组图像的特征转移到另一组，或将图像分布从一个域映射到另一个域。它将任务构建为一个图像重建问题。首先，输入图像（X）通过生成器“G”处理，创建一个转换后的版本。然后，这个转换后的图像通过另一个生成器“F”传递，以重建原始图像。计算原始图像与其重建图像之间的均方误差（MSE）损失，以评估该过程的质量。CycleGAN的一个关键特性是它能够使用未配对的数据集执行图像转换，其中输入和输出图像之间不存在直接对应关系。

与普通GAN相比，CycleGAN有两个关键特征。如下所述。与传统GAN需要配对图像（例如，一张马的图像及其对应的斑马图像）不同，CycleGAN使用未配对的数据集学习两个图像域（例如，马和斑马）之间的映射。CycleGAN的核心创新在于其循环一致性损失。它确保当域“A”的图像被转换到域“B”，然后再转换回域“A”时，生成的图像应与原始图像高度相似。这种约束稳定了训练过程并保留了必要的细节。CycleGAN是一个强大的无监督图像到图像转换框架，利用对抗训练和循环一致性在未配对数据集上取得了显著成果。其灵活性和多功能性使其成为艺术、医学成像和数据增强等任务的热门选择。CycleGAN的训练过程如图11.91所示。

CycleGAN由两个主要组件组成：生成器和判别器。生成器的作用是生成模仿目标分布的样本，而判别器的任务是区分给定样本是来自实际分布（真实）还是由生成器生成（伪造）。CycleGAN与普通GAN架构的基本区别在于它使用了两个映射函数（$G$ 和 $F$）作为生成器，以及它们对应的判别器（$D_B$ 和 $D_A$）。这些映射函数定义为：

$$G: X \rightarrow Y \quad \text{and} \quad F: Y \rightarrow X, G: X \rightarrow Y \qquad (11.22)$$

这里，$X$ 代表输入图像分布，$Y$ 表示目标输出分布。与这些映射对应的判别器旨在评估其各自域中样本的真实性。

## CycleGAN 架构

CycleGAN架构由两个生成器和两个判别器组成。第一个生成器（$G$）将图像从域A转换到域B，第二个生成器（$F$）将图像从域B转换到域A。类似地，第一个判别器（$D_B$）区分来自域B的真实图像和由 $G(G(A))$ 生成的伪造图像。第二个判别器（$D_A$）区分来自域A的真实图像和由 $F(F(B))$ 生成的伪造图像。

CycleGAN框架结合了几个损失函数来实现其目标：它们是（1）对抗损失，（2）循环一致性损失，和（3）总损失。

1.  **对抗损失：** 每个生成器旨在生成能够欺骗相应判别器的图像，而每个判别器则学习区分真实和伪造图像。对抗损失函数由下式给出

$$L_{\text{GAN}}(G, D_B, A, B) = E_{b \sim p_{\text{data}}(b)}[\log D_B(b)] + E_{a \sim p_{\text{data}}(a)}[1 - \log D_B(G(a))] \qquad (11.23)$$

类似地，$F$ 和 $D_A$ 也有其对抗损失。

2.  **循环一致性损失：** 确保转换过程保留原始内容。这是通过最小化原始图像与经过往返转换后重建的图像之间的差异来实现的。

$$L_{cyc}(G, F) = E_{a \sim p_{data}(a)}[F(G(a)) - a_1] + E_{b \sim p_{data}(b)}[G(F(b)) - b_1] \qquad (11.24)$$

3.  **总损失：** 总目标结合了对抗损失和循环一致性损失，其数学表达式为

$$L(G, F, D_A, D_B) = L_{GAN}(G, D_B, A, B) + L_{GAN}(F, D_A, B, A) + \lambda L_{cyc}(G, F) \qquad (11.25)$$

其中 $\lambda$ 是平衡两种损失的权重因子。

## CycleGAN 的训练过程

CycleGAN的训练过程如下：

**步骤 1：** 初始化：初始化两个生成器 $G$ 和 $F$，以及两个判别器 $D_A$ 和 $D_B$。使用随机噪声或真实图像作为生成器的输入。

**步骤 2：** 对抗训练：训练生成器 $G$ 和 $F$ 以生成能够分别欺骗判别器 $D_B$ 和 $D_A$ 的图像。训练判别器以提高其分类真实和伪造图像的能力。

**步骤 3：** 循环一致性：对于每个输入图像，通过最小化循环一致性损失来强制执行往返一致性。

**步骤 4：** 迭代更新：生成器和判别器网络在竞争过程中交替更新，直到收敛。

## CycleGAN 的优势

-   **无需配对数据：** CycleGAN在收集配对数据集不可行的情况下非常有效。
-   **循环一致性：** 确保转换保留原始图像的语义内容。
-   **多功能性：** 可应用于各个领域，包括医学成像、艺术和数据增强。

##### 11.6.12 StyleGAN

StyleGAN（风格生成对抗网络）是GAN的一种高级变体，专注于生成具有可控视觉特征的高质量图像。它由NVIDIA于2018年推出，此后已成为生成逼真图像（如人脸、艺术作品等）的流行工具。StyleGAN的关键特性在于它能够通过分离不同级别的控制来生成图像，从而在控制细粒度视觉方面（如面部特征、背景和整体风格）提供更大的灵活性。

StyleGAN算法遵循四个主要步骤：

**步骤 1：** 潜在空间分离：StyleGAN引入了一种操纵潜在空间的新方法，其中模型不是直接将随机噪声向量映射到输出，而是通过在多个层控制图像生成的不同方面，以分层方式运行。

**步骤 2：** 风格调制：在StyleGAN中，输入潜在向量“z”首先被映射到一个中间潜在空间“w”，然后用于在生成器的不同尺度上调制特征图。这种调制被称为“风格”，允许模型控制不同级别的图像属性。

**步骤 3：** 渐进式增长：StyleGAN使用一种称为渐进式增长的技术，网络从生成低分辨率图像开始，在训练过程中逐渐增加分辨率。这个过程通过让模型首先学习粗略特征，然后在更高分辨率上进行细化，有助于提高生成图像的质量。

**步骤 4：** 自适应实例归一化（AdaIN）：为了在每一层应用风格，StyleGAN使用AdaIN，这是一种通过使用从潜在向量“w”导出的参数来缩放和偏移，对生成器每一层的特征图进行归一化的方法。这允许模型在不同细节级别上控制生成图像的风格，从而对最终输出进行更精细的控制。

StyleGAN由两个主要组件组成：生成器和判别器。然而，由于基于风格的方法，StyleGAN中的生成器与其他版本的GAN运行方式不同。StyleGAN的架构如图11.92所示。

**生成器：** 生成器接收一个潜在向量“z”，并通过一个映射网络进行处理，该网络输出一个中间潜在向量“w”。然后，该向量用于调制生成器中的特征图。生成器的架构逐步添加层以生成更高分辨率的图像。关键特性包括：

-   **映射网络：** 将随机噪声向量z转换为中间潜在空间w。
-   **风格调制：** 中间潜在向量w用于调制每一层的特征，从而控制生成图像的风格。
-   **渐进式上采样：** 图像在一系列阶段中生成，从低分辨率开始，逐渐增加尺寸，每个阶段逐步细化图像。

**判别器：** 判别器评估生成器生成的图像的真实性。它区分真实图像（来自训练集）和伪造图像（由生成器生成）。判别器通常是一个卷积神经网络（CNN），它输出一个概率，指示图像是真实的还是伪造的。

##### 11.6.12 StyleGAN

**StyleGAN中的损失函数：** StyleGAN使用一系列损失函数的组合来有效训练生成器和判别器：

**对抗损失：** 这是训练GAN的核心损失，它鼓励生成器生成能够欺骗判别器的图像，并鼓励判别器正确区分真实图像和伪造图像。

$L_{\text{GAN}} = E_{x \sim p_{\text{data}}(x)} \left[ \log D(x) \right] + E_{z \sim p_z(z)} \left[ 1 - D(G(z)) \right]$ (11.26)

**感知路径长度正则化：** 为了稳定训练并提高生成图像的质量，StyleGAN引入了感知路径长度正则化，这有助于生成器在潜在空间中产生平滑的过渡，防止模式崩溃等问题。

**风格损失：** StyleGAN引入了一个额外的损失函数，确保生成的图像在生成器的不同层保持预期的风格。这种损失鼓励生成器以匹配所需风格的方式调制特征。

### StyleGAN的优势

-   对图像特征的控制：基于风格的方法允许用户对生成图像的各个方面进行细粒度控制，例如姿势、颜色和纹理，使其比传统GAN更具多功能性。
-   高质量图像：StyleGAN能够生成高度详细和逼真的图像，特别是通过其渐进式增长和风格调制技术。
-   应用的灵活性：StyleGAN广泛应用于各个领域，从娱乐（为电影创建合成面孔）到医学（生成用于训练目的的医学图像）。

##### 11.6.13 条件GAN

条件生成对抗网络（CGAN）是标准生成对抗网络（GAN）的一种高级变体，其输出的生成以特定输入数据为条件。通过向生成器和判别器引入额外信息（表示为y），可以将GAN调整为条件模型。这些额外信息可以是任何东西，从类别标签到来自其他来源的数据，它与通常的输入一起提供，以指导生成过程。

**生成器架构：** 在CGAN中，生成器接收两个输入：先验输入噪声（z）和条件信息（y）。这些被组合成一个联合隐藏表示，生成器从中生成合成数据。对抗训练框架允许灵活构建这种隐藏表示。

**判别器架构：** 类似地，判别器接收真实数据（x）和条件信息（y）作为输入。它的任务是根据给定的条件（y），区分真实数据和生成器生成的合成数据。

**损失函数：** 条件GAN的目标函数被构建为一个两人极小极大博弈：

$$\min_G \max_D V(D,G) = E_{x \sim p_{data}(x)} [\log D(x|y)] + E_{z \sim p_z(z)} [\log(1 - D(G(z|y)))]$$

这里，$E$表示期望算子，表示随机变量的期望值。$E_{X \sim p_{data}(X)}$表示关于真实数据分布$p_{data}(x)$的期望值，而$E_{Z \sim p_{Z}(Z)}$表示关于先验噪声分布$p_{Z}(Z)$的期望值。

目标是平衡生成器和判别器的能力。第一项$\log D(x|y)$鼓励判别器正确分类真实数据。第二项$\log(1 - D(G(\cdot|y)))$鼓励生成器创建判别器会分类为真实的数据。这种平衡有助于生成器提高其生成逼真数据的能力，而判别器则变得更擅长根据给定条件区分真实数据和生成数据。

##### 11.6.14 变分自编码器（VAE）

变分自编码器（VAE）是机器学习中用于生成新数据的生成模型，其形式是模型训练中输入数据的变体。自编码器是一种由两部分组成的神经架构：编码器和解码器。解码器跟随编码器，中间是所谓的隐藏层，它有各种名称，有时可以称为瓶颈层、潜在空间、隐藏层、编码层或代码层。与自编码器（AE）一样，VAE是由编码器和解码器组成的深度学习模型。编码器学习从训练数据集中分离出重要的潜在变量，解码器使用这些潜在变量来重构原始输入数据。VAE架构最初由Diederik O. Kingma和Max Welling于2013年开发。大多数自编码器架构使用潜在变量的固定表示来编码离散数据集，而VAE架构使用该潜在空间的概率表示来编码连续数据集。VAE相对于AE的优势在于，VAE不仅重构精确的原始输入，还使用变分推断生成类似于原始输入数据的新数据输出。VAE是概率模型。VAE将训练数据的潜在变量编码为连续的可能性范围，表示为概率分布$p(z)$，而不是固定的离散值$z$。VAE编码两个潜在向量：均值向量（$\mu$）和标准差向量（$\sigma$）。这两个向量代表每个潜在变量的可能性范围以及每个可能性范围内的预期方差。使用重构损失、Kullback-Leibler（KL）散度、证据下界和重参数化技巧等方法，VAE可以合成独特且原始的新数据样本，这些样本类似于原始训练数据。

**重构损失：** VAE使用重构损失（也称为重构误差）作为训练中的主要损失函数。重构损失衡量原始输入数据与解码器重构输出之间的差异。交叉熵损失或均方误差（MSE）可用作VAE训练中的重构损失函数。通常，自编码器模型创建一个瓶颈，只允许原始输入数据的一个子集通过到解码器。训练过程从模型参数的随机初始化开始；编码器尚未学习到数据的哪些部分需要更重地加权。因此，它最初将输出次优的潜在表示，解码器将输出对原始输入的某种程度上不准确或不完整的重构。通过在编码器和解码器块的参数上使用梯度下降最小化重构损失，自编码器模型的权重将被调整，以产生更有用的潜在空间编码。仅重构损失就足以优化编码器。然而，变分自编码器旨在重构原始输入并生成类似于原始输入的新样本。为此，可以使用额外的优化算法，如Kullback-Leibler（KL）散度。

**Kullback-Leibler（KL）散度：** KL散度是用于比较两个概率分布的度量。最小化学习到的潜在变量分布与一个值范围从0到1的简单高斯分布之间的KL散度，迫使学习到的潜在变量编码遵循正态分布。这种分布有助于平滑潜在空间中任何点的插值，从而生成新图像。使用KL散度进行变分推断的问题在于，该方程的分母是难以处理的，这意味着直接计算在理论上需要无限的时间。VAE通过最大化证据下界（ELBO）来近似最小化KL散度。

**证据下界（ELBO）：** 证据下界（ELBO）指的是可观察输入数据的概率，它负责重构。输入数据中的这些可观察变量是自编码器发现的潜在变量的“证据”。“下界”指的是给定分布的对数似然的最坏情况估计。实际的对数似然可能高于ELBO。自编码器的特定输出受KL散度损失项和重构损失项的共同制约，这两项拟合了训练数据的“证据”。因此，训练一个用于变分推断的模型可以称为最大化ELBO。变分自编码器旨在生成训练数据集随机变体的新输出数据。VAE使用一个函数为潜在变量选择一个随机值，解码器随后可以使用该值生成输入数据的近似重构。然而，固有的随机性属性无法被优化，因为没有最佳的随机值或随机值向量。因此，使用任何梯度下降方法，这样的随机向量都无法通过反向传播进行优化。为了解决这个问题，VAE使用了重参数化技巧。

**重参数化技巧：** 重参数化技巧引入了一个新参数（$\epsilon$），这是一个从0到1之间的正态分布中选择的随机值。这个新参数将潜在变量（$z$）修改为$z = \mu_x + \epsilon\sigma_x$。因为随机值$\epsilon$不是从自编码器模型的参数派生出来的，也与之无关，所以在反向传播过程中可以忽略它。该模型通过通过某种形式的梯度下降，这是一种由Kingma开发的基于梯度的优化算法，用于最大化ELBO。

###### 实验 11.33：变分自编码器（VAE）的实现

本实验讨论了在Python环境中实现变分自编码器（VAE）。VAE是一种自编码器，但它可以生成新的图像。实验使用“时尚MNIST”数据集来训练VAE模型。该数据集包含60,000张28×28的灰度图像，涵盖10个时尚类别，以及一个包含10,000张图像的测试集。这10个时尚类别是{“T恤/上衣”、“裤子”、“套头衫”、“连衣裙”、“外套”、“凉鞋”、“衬衫”、“运动鞋”、“包”、“短靴”}。VAE模型首先使用时尚MNIST数据集进行训练，然后基于潜在变量，解码器可以生成新的输出。VAE的Python代码见图11.93，其仿真结果如图11.94和图11.95所示。

## 推论

从本实验中可以得出以下推论：
从图11.93可以推断出：

- 导入时尚MNIST数据集来训练和测试VAE模型。
- VAE的编码器通过输入图像、均值、方差和采样值进行建模。
- VAE模型的解码器基于潜在向量预测输出或生成输出。
- 使用“Adam”优化器来训练模型。

从图11.94和图11.95可以得出以下推论：

- 图11.94以摘要形式展示了VAE编码器和解码器的各个层。
- VAE的编码器模块包括输入层、两个卷积层、一个展平层和三个全连接层。最后，它包含一个采样层。
- VAE的解码器模块包括一个接收潜在维度作为输入的输入层、一个全连接层、一个重塑层和三个转置卷积层。解码器层的最终输出来自最后一个转置卷积层。
- 图11.95展示了VAE为特定潜在点（范围从-1到1）生成的图像。训练轮数（epochs）选择为10。
- 潜在点的数量固定为25。因此，生成的图像包含25张生成的图像，如图11.95所示。

### 练习

1.  编写一个Python代码，使用经典编程方法对二维图像执行灰度级切片操作。
2.  读取“企鹅数据集”。应用多项式逻辑回归算法对数据进行分类，并获得其准确率。

```python
# 变分自编码器 (VAE)
import numpy as np
import tensorflow as tf
import keras
from keras import layers
import matplotlib.pyplot as plt
(x_train, _), (x_test, _) = keras.datasets.fashion_mnist.load_data()
fashion_mnist = np.concatenate([x_train, x_test], axis=0)
fashion_mnist = np.expand_dims(fashion_mnist, -1).astype("float32") / 255

class Sampling(layers.Layer):
    def call(self, inputs):
        mean, log_var = inputs
        batch = tf.shape(mean)[0]
        dim = tf.shape(mean)[1]
        epsilon = tf.random.normal(shape=(batch, dim))
        return mean + tf.exp(0.5 * log_var) * epsilon

latent_dim = 2

# 编码器模块
encoder_inputs = keras.Input(shape=(28, 28, 1))
x = layers.Conv2D(64, 3, activation="relu", strides=2, padding="same")(encoder_inputs)
x = layers.Conv2D(128, 3, activation="relu", strides=2, padding="same")(x)
x = layers.Flatten()(x)
x = layers.Dense(16, activation="relu")(x)
mean = layers.Dense(latent_dim, name="mean")(x)
log_var = layers.Dense(latent_dim, name="log_var")(x)
z = Sampling()([mean, log_var])
encoder = keras.Model(encoder_inputs, [mean, log_var, z], name="encoder")
encoder.summary()

# 解码器模块
latent_inputs = keras.Input(shape=(latent_dim,))
x = layers.Dense(7 * 7 * 64, activation="relu")(latent_inputs)
x = layers.Reshape((7, 7, 64))(x)
x = layers.Conv2DTranspose(128, 3, activation="relu", strides=2, padding="same")(x)
x = layers.Conv2DTranspose(64, 3, activation="relu", strides=2, padding="same")(x)
decoder_outputs = layers.Conv2DTranspose(1, 3, activation="sigmoid", padding="same")(x)
decoder = keras.Model(latent_inputs, decoder_outputs, name="decoder")
decoder.summary()

class VAE(keras.Model):
    def __init__(self, encoder, decoder, **kwargs):
        super().__init__(**kwargs)
        self.encoder = encoder
        self.decoder = decoder
        self.total_loss_tracker = keras.metrics.Mean(name="total_loss")
        self.reconstruction_loss_tracker = keras.metrics.Mean(name="reconstruction_loss")
        self.kl_loss_tracker = keras.metrics.Mean(name="kl_loss")

    @property
    def metrics(self):
        return [self.total_loss_tracker, self.reconstruction_loss_tracker, self.kl_loss_tracker]

    def train_step(self, data):
        with tf.GradientTape() as tape:
            mean, log_var, z = self.encoder(data)
            reconstruction = self.decoder(z)
            reconstruction_loss = tf.reduce_mean(
                tf.reduce_sum(keras.losses.binary_crossentropy(data, reconstruction), axis=(1, 2)))
            kl_loss = -0.5 * (1 + log_var - tf.square(mean) - tf.exp(log_var))
            kl_loss = tf.reduce_mean(tf.reduce_sum(kl_loss, axis=1))
            total_loss = reconstruction_loss + kl_loss
        grads = tape.gradient(total_loss, self.trainable_weights)
        self.optimizer.apply_gradients(zip(grads, self.trainable_weights))
        self.total_loss_tracker.update_state(total_loss)
        self.reconstruction_loss_tracker.update_state(reconstruction_loss)
        self.kl_loss_tracker.update_state(kl_loss)
        return {"loss": self.total_loss_tracker.result(),
                "reconstruction_loss": self.reconstruction_loss_tracker.result(),
                "kl_loss": self.kl_loss_tracker.result()}

vae = VAE(encoder, decoder)
vae.compile(optimizer=keras.optimizers.Adam())
vae.fit(fashion_mnist, epochs=10, batch_size=128)

def plot_latent_space(vae, n=5, figsize=5):
    img_size, scale = 28, 1
    figure = np.zeros((img_size * n, img_size * n))
    grid_x = np.linspace(-scale, scale, n)
    grid_y = np.linspace(-scale, scale, n)[::-1]
    for i, yi in enumerate(grid_y):
        for j, xi in enumerate(grid_x):
            sample = np.array([[xi, yi]])
            x_decoded = vae.decoder.predict(sample, verbose=0)
            images = x_decoded[0].reshape(img_size, img_size)
            figure[i * img_size : (i + 1) * img_size,
                   j * img_size : (j + 1) * img_size] = images
    plt.figure(figsize=(figsize, figsize))
    start_range = img_size // 2
    end_range = n * img_size + start_range
    pixel_range = np.arange(start_range, end_range, img_size)
    sample_range_x = np.round(grid_x, 1)
    sample_range_y = np.round(grid_y, 1)
    plt.xticks(pixel_range, sample_range_x)
    plt.yticks(pixel_range, sample_range_y)
    plt.xlabel("z[0]")
    plt.ylabel("z[1]")
    plt.imshow(figure, cmap="gray")
    plt.axis('off')
    plt.show()

plot_latent_space(vae)
```

图 11.93 VAE模型的Python代码

3.  读取“鹰数据集”。使用决策树分类器方法对数据集进行分类，并显示混淆矩阵。
4.  使用支持向量机学习算法对“蘑菇数据集”进行分类。绘制结果的混淆矩阵，并获得分类器的准确率。

模型："encoder"

| 层（类型） | 输出形状 | 参数数量 | 连接到 |
| :--- | :--- | :--- | :--- |
| input_layer (InputLayer) | (None, 28, 28, 1) | 0 | - |
| conv2d (Conv2D) | (None, 14, 14, 64) | 640 | input_layer_33[0…] |
| conv2d_1 (Conv2D) | (None, 7, 7, 128) | 73,856 | conv2d_33[0][0] |
| flatten (Flatten) | (None, 6272) | 0 | conv2d_34[0][0] |
| dense (Dense) | (None, 16) | 100,368 | flatten_16[0][0] |
| mean (Dense) | (None, 2) | 34 | dense_32[0][0] |
| log_var (Dense) | (None, 2) | 34 | dense_32[0][0] |
| sampling (Sampling) | (None, 2) | 0 | mean[0][0], log_var[0][0] |

总参数：174,932 (683.33 KB)
可训练参数：174,932 (683.33 KB)
不可训练参数：0 (0.00 B)

模型："decoder"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| input_layer_1 (InputLayer) | (None, 2) | 0 |
| dense_1 (Dense) | (None, 3136) | 9,408 |
| reshape (Reshape) | (None, 7, 7, 64) | 0 |
| conv2d_transpose (Conv2DTranspose) | (None, 14, 14, 128) | 73,856 |
| conv2d_transpose_1 (Conv2DTranspose) | (None, 28, 28, 64) | 73,792 |
| conv2d_transpose_2 (Conv2DTranspose) | (None, 28, 28, 1) | 577 |

总参数：157,633 (615.75 KB)
可训练参数：157,633 (615.75 KB)
不可训练参数：0 (0.00 B)

图 11.94 VAE编码器和解码器的摘要

5.  使用“汽车数据集”评估朴素贝叶斯分类器算法的性能。同时可视化“汽车数据集”的训练数据和测试数据。
6.  从互联网源下载“glass.csv”文件，并将此数据应用于使用Jaccard距离度量的KNN分类器算法。绘制KNN分类器的混淆矩阵，并对观察到的结果进行评论。
7.  将以下八个点（用(x, y)表示位置）聚类为三个簇：I1(2, 10), I2(2, 5), I3(8, 4), I4(5, 8), I5(7, 5), I6(6, 4), I7(1, 2), I8(4, 9)。初始聚类中心为：I1(2, 10), I4(5, 8) 和 I7(1, 2)。两点 $a = (x_1, y_1)$ 和 $b = (x_2, y_2)$ 之间的距离度量定义为 $D(a, b) = |x_2 - x_1| + |y_2 - y_1|$。使用K-means聚类算法找出第三次迭代后的三个聚类中心。

## 11 使用机器学习和深度学习进行图像分析

图 11.95 仿真结果

![](img/f88e6a966edb922bd0b2ae87662c6c4b_871_0.png)

8.  从互联网来源下载“glass.csv”文件，并将此数据应用于随机森林算法对数据集进行分类。绘制混淆矩阵并评论观察到的结果。
9.  使用PCA降维方法减少“汽车数据集”的特征。评论观察到的结果。
10. 将LDA和核PCA等降维算法应用于“glass.csv”数据集。从降维的角度评论哪种算法性能更好以及原因。
11. 构建一个包含五个卷积层的CNN模型。每个卷积层后跟一个ReLU激活函数和一个最大池化层。之后是一个全连接层，然后是包含十个神经元的输出层。输入层必须与数据集中大小为227 × 227 × 3的图像兼容。此CNN模型涉及的总计算量是多少？同时提及CNN模型中的总参数数量。
12. 构建一个CNN模型来对MNIST数据集进行分类。CNN可以使用Keras Sequential API构建，该API允许逐层构建顺序模型。架构通常应包括卷积层、池化层和全连接层。考虑使用准确率作为评估模型的性能度量。
13. 给定来自数据集的字符序列，使用循环神经网络训练模型以预测序列中的下一个字符。
14. 使用UNET架构从视网膜图像数据集中分割视杯和视盘。视网膜图像可以从公开可用的数据集下载。
15. 实现GAN以从CIFAR-10数据集生成逼真的图像。选择噪声向量的维度为100，优化器的学习率为0.0001，Adam优化器系数beta1 = 0.45和beta2 = 0.998，训练轮数为20。

### 客观题

1.  关于回归，以下哪项陈述是错误的？
    (A) 它将输入与输出联系起来
    (B) 它用于预测
    (C) 它可用于解释
    (D) 它发现因果关系

2.  监督学习中的“过拟合”一词指的是
    (A) 模型过于简单，无法捕捉模式
    (B) 模型对训练数据学习得太好，但无法泛化
    (C) 模型没有从数据中学习
    (D) 模型在训练和测试数据上都表现良好

3.  增加模型的正则化通常会
    (A) 减少偏差和方差
    (B) 增加其偏差并减少其方差
    (C) 减少其偏差并增加其方差
    (D) 增加其偏差和方差

4.  机器学习中的不可约误差是由以下原因引起的
    (A) 数据中的噪声
    (B) 模型中的偏差
    (C) 模型中的方差
    (D) 模型的过拟合

5.  一个维度为256 × 256 × 3的输入图像被应用到具有五十个3 × 3卷积核的卷积层。在步幅=1且无零填充的情况下，结果张量的维度是
    (A) 256 × 256 × 50
    (B) 254 × 254 × 50
    (C) 128 × 128 × 3
    (D) 256 × 256 × 3

6.  在没有松弛变量的SVM中，什么是支持向量？
    (A) 数据集中最重要的特征。
    (B) 未落入特定分类的数据点。
    (C) 数据集中的所有点都被视为支持向量。
    (D) 位于SVM边界上的数据点。

7.  识别关于神经网络激活函数的正确陈述
    (A) 激活函数总是输出0到1之间的值。
    (B) 激活函数仅应用于输出单元。
    (C) 激活函数对于学习非线性决策边界至关重要。
    (D) 激活函数需要在反向传播期间加速梯度计算。

8.  在多类分类问题上训练神经网络时，以下哪项是最合适的损失函数？
    (A) 平均绝对误差
    (B) 均方误差
    (C) 交叉熵
    (D) Hinge损失

9.  当模型遭受高方差时，以下哪种方法不会有帮助？
    (A) 减少训练数据
    (B) 减小模型规模
    (C) 增加正则化量
    (D) 执行特征提取

10. Sigmoid函数在分类算法中的目的是
    (A) 它将连续输入转换为分类数据
    (B) 它将输入标准化为零均值和单位方差
    (C) 它优化权重以减少损失
    (D) 它将输出转换为概率

11. 以下哪项不是减少过拟合问题的有效方法？
    (A) 增加训练数据量。
    (B) 改进用于误差最小化的优化算法。
    (C) 降低模型复杂度。
    (D) 减少训练数据中的噪声

12. 在回归模型中使用梯度下降的主要缺点是什么？
    (A) 对于大型数据集，计算密集。
    (B) 不能用于非线性关系。
    (C) 可能陷入局部最小值。
    (D) 对数据缩放高度敏感。

13. 对于矩阵 $\begin{bmatrix} 1 & 1 & 2 & 4 \\ 4 & 6 & 6 & 8 \\ 3 & 2 & 1 & 0 \\ 1 & 2 & 3 & 4 \end{bmatrix}$，应用步幅为2的 $2 \times 2$ 最大池化滤波器后的输出是
    (A) $\begin{bmatrix} 6 & 8 \\ 3 & 4 \end{bmatrix}$
    (B) $\begin{bmatrix} 6 & 2 \\ 4 & 3 \end{bmatrix}$
    (C) $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$
    (D) $\begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix}$

14. 竞争学习范式中使用哪种类型的神经网络？
    (A) 自组织映射
    (B) 径向基函数网络
    (C) 多层感知器
    (D) 循环神经网络

15. 哪种激活函数用于减少深度学习中的梯度消失问题？
    (A) Tanh
    (B) Softmax
    (C) Sigmoid
    (D) ReLU

16. 验证集在机器学习中的目的是
    (A) 训练模型
    (B) 微调超参数
    (C) 测试模型的泛化能力
    (D) 提供额外的训练数据

17. 决策树叶节点的主要目的是什么？
    (A) 分割数据
    (B) 表示特征
    (C) 存储特征值
    (D) 做出预测

18. 哪种机器学习算法对特征尺度敏感，需要特征缩放？
    (A) 决策树
    (B) K-means聚类
    (C) 朴素贝叶斯算法
    (D) 支持向量机

19. 线性回归模型中偏差项的目的是
    (A) 处理异常值
    (B) 避免过拟合
    (C) 对数据中的噪声建模
    (D) 将回归线上下移动

20. 在处理不平衡数据集时，评估分类模型性能时通常使用哪种评估指标？
    (A) 准确率
    (B) F1分数
    (C) 平均绝对误差
    (D) 均方误差

21. 以下哪项指南适用于全连接神经网络中权重向量的初始化？
    (A) 权重向量不应设置为零，因为这会导致过拟合
    (B) 权重向量不应设置为零，因为梯度下降将探索非常小的空间
    (C) 权重向量应设置为零，否则会导致偏差
    (D) 权重向量应设置为零，以保持所有神经元之间的对称性

22. 平均多个决策树的输出有助于
    (A) 增加偏差
    (B) 减少偏差
    (C) 增加方差
    (D) 减少方差

23. 陈述1：自编码器是一种旨在以无监督方式学习特征表示的神经网络。
    陈述2：自编码器是一种旨在以监督方式学习特征表示的神经网络。
    (A) 陈述1和2都为真
    (B) 陈述1为真，陈述2为假
    (C) 陈述1为假，陈述2为真
    (D) 陈述1和2都为假

24. 关于神经网络中的激活函数，以下哪项陈述是正确的？
    (A) 激活函数加速反向传播中的梯度计算
    (B) 激活函数仅应用于输出单元
    (C) 激活函数有助于学习非线性决策边界
    (D) 激活函数总是输出0或1的值

25. 在构建决策树时，以下哪个条件可以作为合理的停止条件？
    (A) 如果验证误差随着树的增长而减少则停止
    (B) 不要分割具有来自每个类别的相等数量样本点的树节点
    (C) 如果分割会导致加权平均熵的大幅减少，则不要分割树节点
    (D) 不要分割深度超过指定阈值的树节点

26. 陈述1：决策树中的剪枝提高了训练准确率。
    陈述2：决策树中的剪枝提高了验证准确率。
    (A) 陈述1和2都为真
    (B) 陈述1为真，陈述2为假
    (C) 陈述1为假，陈述2为真
    (D) 陈述1和2都为假

27. 考虑表示为 $f(x) = \frac{1}{1+e^{-x}}$ 的sigmoid函数。该函数的导数表达式为
    (A) $f'(x) = f(x)(1 + f(x))$
    (B) $f'(x) = f(x)(1 - f(x))$
    (C) $f'(x) = f(x) \ln(1 - f(x))$
    (D) $f'(x) = f(x)/(1 - f(x))$

28. 在线性回归中，$L_2$ 正则化等同于施加一个
    (A) 逻辑先验
    (B) 拉普拉斯先验
    (C) 高斯类条件
    (D) 高斯先验

29. 核技巧
    (A) 可以应用于任何学习算法
    (B) 可以提高高次多项式回归的速度
    (C) 如果想向学习算法添加多项式特征，则是必要的
    (D) 当样本数量非常大时，可以提高学习算法的速度

30. 以下哪种回归方法无论数据如何，总是只有一个唯一的最优解？
(A) 最小二乘回归
(B) Lasso回归
(C) Ridge回归
(D) 逻辑回归

31. 一个尺寸为256 × 256 × 3的输入图像被应用于一个包含五十个3 × 3卷积核的卷积层。这个卷积层有多少个参数？
(A) 1200
(B) 1400
(C) 1600
(D) 1800

32. TensorFlow中用于使用给定输入训练模型的内置函数是
(A) model.predict
(B) model.fit
(C) model.compile
(D) model.evaluate

33. TensorFlow中可用于评估模型在损失和准确率方面性能的内置函数是
(A) model.predict
(B) model.fit
(C) model.compile
(D) model.evaluate

34. TensorFlow中用于对新的或未见过的数据进行预测的内置函数是
(A) model.predict
(B) model.fit
(C) model.compile
(D) model.evaluate

35. 当存在类别不平衡时，分类任务通常使用哪种评估指标？
(A) 准确率
(B) F1分数
(C) 均方误差
(D) R平方

36. 一种机器学习方法，它重用为特定任务训练的模型来完成一个不同但相关的任务，这种方法是
(A) 混合学习
(B) 集成学习
(C) 迁移学习
(D) 协作学习

### 客观题答案

| 题号 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 答案 | D | B | B | A | B | D | C | C | A | D |
| 题号 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 答案 | B | D | A | A | D | B | D | D | D | B |
| 题号 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
| 答案 | B | D | B | C | D | C | B | D | D | C |
| 题号 | 31 | 32 | 33 | 34 | 35 | 36 | | | | |
| 答案 | B | B | D | A | B | C | | | | |

### 预习题答案

1.  前馈神经网络是一种数据或信息从输入层单向流向输出层的神经网络。它内部不包含任何循环或回路。

2.  激活函数是一个数学方程，用于计算神经网络每个节点的输出。激活函数通常将线性数据映射为非线性形式，正是由于其非线性特性，才使得神经网络能够学习复杂的模式。一些常见的激活函数包括ReLU、Sigmoid和Tanh。

3.  损失函数量化了神经网络预测值与实际目标值之间的差异。这个损失函数可以在训练神经网络模型时使用。这个可量化的结果会微调优化过程，以获得神经网络的最优权重。损失函数的一些例子包括均方误差、交叉熵损失等。

4.  反向传播是一种用于训练前馈神经网络的算法。它包括通过链式法则计算损失函数相对于每个权重的梯度，并使用梯度下降或Adam优化器等优化算法更新权重以最小化损失。

5.  VGG16是一种用于图像识别的卷积神经网络模型。它的独特之处在于它只有16个具有权重的层，而不是依赖大量的超参数。它被认为是最好的视觉模型架构之一。

6.  数据增强可以通过以下方式实现：(1) 翻转图像 (2) 裁剪图像 (3) 旋转图像 (4) 通过向图像添加噪声来生成更多图像。

7.  偏差是模型预测值与正确值之间的差异。模型对给定数据点预测的变异性是数据的离散程度，称为模型的方差。如果算法过于简单，则可能处于高偏差和低方差的状态。如果算法拟合过于复杂，则可能处于高方差和低偏差的状态。机器学习中的偏差-方差权衡至关重要，因为它直接影响模型的预测性能。偏差-方差权衡的目标是在欠拟合和过拟合之间取得微妙的平衡。目标是找到最佳的复杂度水平，使模型能够有效地泛化到未见过的数据。

8.  Dropout指的是在神经网络的输入层或隐藏层中随机丢弃一些节点，使得与被丢弃节点相关的所有前向和后向连接被暂时移除。Dropout用于减少过拟合问题。通过随机丢弃一些单元，它迫使各层通过概率方法或多或少地承担输入的责任。这确保了模型得到泛化，从而减少过拟合问题。

9.  CNN的三个主要层是：(1) 卷积层 (2) 池化层 和 (3) 全连接层。卷积层执行特征提取，池化层执行降维并提取主要特征，而全连接层负责将提取的特征映射到最终输出，例如分类。

10. 梯度消失问题发生在用于更新网络权重的梯度在通过网络反向传播时变得非常小或消失。梯度消失问题是由某些激活函数的性质和微积分的链式法则造成的。梯度消失问题可能导致：(1) 收敛缓慢 (2) 网络陷入局部最小值 (3) 学习性能差。

11. 在深度神经网络中，训练之所以复杂，是因为随着前一层参数的变化，每一层输入的分布在训练过程中会发生变化。这种现象被称为内部协变量偏移。批量归一化是一种用于规范化深度神经网络中间层激活值的技术。批量归一化通过反复将所有激活值校正为零均值和单位标准差来避免激活值爆炸。执行批量归一化的优点是：(1) 网络训练更快 (2) 批量归一化允许使用较高的学习率，从而提高网络训练速度。

12. PCA是对子空间的线性变换，而自编码器是对隐藏单元的非线性变换。如果自编码器的激活函数是线性的，那么它的功能将与PCA非常相似。

13. 迁移学习是一种机器学习方法，它重用为特定任务训练的模型来完成一个不同但相关的任务。

14. 一个自编码器本质上包含：(1) 编码器层 (2) 瓶颈层 和 (3) 解码器层。编码器层将输入数据压缩成压缩表示。瓶颈层用于表示压缩后的输入。解码器层将编码信息（图像）重构回原始维度。

15. 不同类型的自编码器包括：(1) 普通自编码器，这是基本的自编码器，可以有效地编码和解码数据 (2) 稀疏自编码器，可以学习更紧凑和高效的数据表示 (3) 变分自编码器，可以生成与训练数据在某种程度上相似的新数据点 (4) 去噪自编码器，对噪声和无关信息具有更强的鲁棒性。自编码器可用于：(1) 降维 (2) 特征提取 (3) 图像去噪 (4) 图像压缩 (5) 异常检测。

### 参考文献

1.  P. A. Flach, “Machine Learning. The Art and Science of Algorithms That Make Sense of Data”, Cambridge University Press, 2012.
2.  S. Marsland, “Machine Learning: An Algorithmic Perspective” 2nd ed. Chapman and Hall/ CRC Press, 2014.
3.  T. M. Mitchell, “Machine Learning”, McGraw-Hill, 1997.
4.  S. Russell and P. Norvig, “Artificial Intelligence: A Modern Approach”, 4th ed. Prentice-Hall, 2021.
5.  Ian Goodfellow, Yoshua Bengio and Aaron Courville, “Deep Learning”, An MIT Press book, 2016.
6.  Charu C. Aggarwal, “Neural Networks and Deep Learning: A Textbook”, Springer, 2019.

# 索引

## A

激活函数, 68, 573, 575, 784, 786, 787, 792, 793, 795, 798, 806, 821, 831, 832, 835
主动轮廓, 486–490, 492–497
AdaBoost算法, 772–773
自适应阈值, 44, 473–474
加性噪声, 100, 343, 353, 356, 360
仿射变换, 561, 651, 652, 654
AlexNet, 794–799, 801
混叠, 34, 36–39, 46
Alpha裁剪均值滤波器, 319–321
各向异性扩散滤波器, 334–335, 337
算术编码, 590, 598, 601–613, 634
算术运算
- 加法, 17
- 除法, 17, 21
- 乘法, 17, 21
- 减法, 17, 18, 20
- 加权加法, 18
大气湍流模糊, 348–349
自相关, 109–113, 115–119, 556
自编码器, 573–577, 776, 848–850

## B

带限图像, 33–34
带通滤波器, 203, 277–280
带阻滤波器, 281–282
基函数, 125, 128, 151, 152, 159, 182, 568, 755
贝叶斯定理, 756, 757
双边滤波器, 327–331
二值图像, 2, 23, 44, 46, 47, 380, 381, 384, 386, 387, 389, 394, 401, 408, 409, 464–466, 468, 471, 475, 592, 598, 628, 629, 710, 711
位平面编码, 628
位平面切片, 220–228
黑帽变换, 405–406
分块处理, 154, 156–158, 646
模糊, 91, 180, 202, 327, 334, 345–350, 354–358, 360, 362–366, 418, 527, 568, 670
边界提取, 392, 393, 426–429, 551
盒式滤波器, 245–249
巴特沃斯滤波器, 203, 262–263, 267, 269–271

## C

Canny边缘检测器, 179, 180, 408, 545, 559
中心切片定理, 165–169
Chambolle投影算法, 372
Chan–Vese算法, 491, 492
棋盘格图案, 70–72, 151, 153, 154, 156, 157, 232, 710
CIFAR-10数据集, 791
闭运算, 386, 395–400, 405, 411, 416–420, 426, 429, 430
聚类算法
- 模糊C均值聚类, 478, 480–482
- K均值聚类, 478–480, 715, 732, 733, 765–767
- 简单线性迭代聚类 (SLIC), 484, 485, 503, 505
编码冗余, 587
颜色相干向量 (CCV), 527–530
彩色图像, 2–6, 8, 9, 519, 520, 522–526, 573, 585, 586, 669–724
颜色模型
- CMY颜色模型, 677–679
- HSV颜色模型, 679–686
- L*a*b*颜色模型, 687–693
- RGB颜色模型, 671–677
颜色矩, 525–526
压缩, 11, 140, 288, 339, 568, 588, 669
压缩比, 587–589, 622, 630, 633, 636, 637, 642, 644, 648
计算机视觉, 3, 177, 332, 442, 466, 473, 487, 545, 561, 568, 573, 670, 811
条件GAN, 847
对比度受限自适应直方图均衡化 (CLAHE), 240–243, 669, 704, 705
卷积神经网络 (CNNs), 545, 573–575, 783, 790–794, 796, 798, 799, 801, 810, 811, 815, 821, 832, 845
卷积, 36, 90–121, 137, 148–150, 244, 245, 247, 264, 288, 344, 362, 381, 462, 553, 784, 790, 791, 793–795, 798, 799, 808, 815, 816, 821, 822
相关, 90–123, 538, 556, 584, 585, 638, 675, 777, 778, 780, 781, 783
余弦距离, 762
CycleGAN, 842–844

## D

决策树, 737, 749–752, 768, 769, 771
深度特征, 518, 572–580
全连接层, 786–789, 791, 792, 806, 810, 835, 850
差分脉冲编码调制 (DPCM), 590, 623
数字图像, 1, 2, 6–11, 13, 16–34, 100, 180, 201, 205, 220, 252, 258, 300–315, 319, 321, 335, 343, 345, 404, 405, 445, 533, 671, 708
膨胀, 323, 386, 388–398, 406, 410–417, 419, 420, 423, 424, 426–429, 492

## E

边缘, 68, 101, 171, 203, 315, 418, 443, 551, 585, 785
边缘检测, 102, 171, 419–421, 423, 443, 448–464, 482, 551, 558–560
能量压缩, 125, 126, 149, 151, 182, 634
熵, 590–592, 596, 624, 625, 634, 642, 751, 769, 784, 795, 801, 815
腐蚀, 386–388, 390–398, 401–404, 408, 409, 411, 413–417, 419, 420, 423, 424, 426–429, 492
欧几里得, 480, 715, 762, 764, 765
证据下界 (ELBO), 848–850

## F

Fashion MNIST数据集, 850
特征, 13, 109, 133, 249, 332, 380, 482, 551, 790
特征提取, 518–575, 775–776, 790, 799, 836
加速段测试特征 (FAST), 563–566
特征选择, 769, 775
前馈神经网络 (FNNs), 783–790, 831
文件格式
- 位图文件格式 (BMP), 11, 12, 598
- 联合图像专家小组 (JPEG), 11–13, 149, 598, 624, 646, 694
- 可移植网络图形 (PNG), 11, 13, 289, 598
- 标记图像文件格式 (TIFF), 11, 12, 598
一阶导数, 443
展平层, 786, 787, 789, 791, 793, 850
森林分割数据集, 816, 820
傅里叶变换, 33, 114, 125, 245, 337, 568, 634
分形, 650–666

## G

Gabor特征, 535, 571–572
高斯函数, 61, 98, 100, 105–107, 140–142, 144, 146, 249, 288, 348, 354, 355, 460–462, 486, 571, 759
高斯噪声, 247–250, 254, 301–303, 316–318, 328, 330, 332, 335, 340, 341, 356, 360, 362–364, 368, 373, 708
方向梯度直方图 (HOG), 545–550
击中或击不中变换, 401–404, 408, 409, 432, 438, 439
测试图像生成, 57–87, 156, 157, 172, 175, 176, 284, 451
同态滤波器, 201, 284–287
生成对抗网络 (GANs), 835–847
霍夫变换, 125, 126, 169–180
生成器, 835–838, 841–848
霍夫曼编码, 587, 590, 596–605, 624
生成器损失, 836, 841
超平面, 751–754
几何运算
- 裁剪, 27
- 翻转, 25, 30
- 旋转, 25, 28
- 缩放, 25
- 平移, 25, 31
全局阈值, 44, 473
幂等运算, 202, 236, 237
GoogleNet (InceptionNet), 799–802, 806, 821
恒等系统, 91, 96–97
GrabCut算法, 508–510
图像, 2, 117, 125, 202, 300, 421, 442, 520, 591, 676, 730
梯度, 57, 180, 242, 334, 421, 484, 575, 712, 739
图像亮度, 203–204
图, 15, 218, 497–508, 785
图像压缩, 149, 518, 584–666, 717–724
图划分, 502–505
图像对比度, 204–207
灰度共生矩阵 (GLCM), 535–542, 544
图像去噪, 300, 315, 337–342, 368, 372, 573
灰度变换
- 位平面切片, 220–228
- 灰度切片, 208, 214–217
- 恒等运算, 208, 209
- 图像反转, 208, 209
- 对数变换, 208, 210, 212, 213
- 分段线性对比度拉伸, 208, 218–220
- 幂律变换, 212–215
图像插值
- 双三次插值, 56
- 双线性插值, 56
- 最近邻插值, 55, 56
图像反转, 201, 208, 209, 730
图像复原, 300, 343–344, 352–377
图像分割, 442–513, 551, 714–717, 815, 816, 820
灰度图像, 332, 455, 464–466, 468, 471, 475, 478, 481, 519–522, 524, 525, 529, 532, 533, 539, 540, 544, 548, 550, 551, 556, 575, 588, 590, 594–597, 599, 601–605, 628–630, 639, 659, 710, 712–714, 718, 721, 850
图像锐化, 101–106
图像阈值, 464
脉冲噪声, 301, 303–308, 708
逆滤波器, 300, 352–360, 362
逆傅里叶变换, 107, 108, 114, 115, 127–129, 131, 134, 149, 166, 262, 265, 284, 286, 337, 338, 354, 363

## H

哈尔变换, 125, 182, 187–189, 195, 340, 342

## J

Jaccard距离, 762

## K

Kirsch罗盘算子, 458
K均值聚类, 478–480, 506, 669, 715–717, 732, 733, 765–767
K近邻 (KNN), 737, 761–764
Koffka-Benussi环, 206
Kullback-Leibler (KL) 散度, 848, 849

## L

L*a*b*颜色空间, 687–693
拉普拉斯, 252, 284, 285, 295, 419, 443, 444, 460, 462–464, 476, 501–502, 505, 506, 558–560
拉普拉斯矩阵, 501–502, 505, 506
高斯拉普拉斯 (LoG), 460, 462
层
- 平均池化层, 800
- 卷积层, 791, 793–795, 798
- 全连接层, 786–790, 792, 794, 795, 799–801, 806, 810, 821, 835, 836, 850
- 展平层, 786, 787, 789, 791, 850
- 最大池化层, 791, 793, 795, 798–801, 805, 815, 821
勒让德矩, 533, 534
线性判别分析 (LDA), 776, 779–780
线性性质, 137
线检测, 171–177, 445–449
局部二值模式 (LBP), 542–545
对数变换, 208, 210–213, 286
逻辑运算
- 与运算, 16, 23–25, 279, 384, 385
- 异或运算, 16, 23–25, 384–386
- 或运算, 16, 23–25, 384, 385
低通滤波器, 35, 91, 98, 245–247, 249, 254, 257, 259, 262–271, 273, 275, 277, 359, 445, 462
LZW编码, 613–623

## M

Marr–Hildreth边缘检测, 460
机器学习, 505, 546, 573, 729–854
幅值, 125, 127–131, 134, 138, 139, 142–144, 147, 334, 354, 448, 449, 451, 452, 455, 545, 546, 551, 553, 559, 561, 567, 568
曼哈顿, 762, 765
手动阈值, 465–468
Matplotlib库, 4
最大值滤波器, 319, 323–325
均值滤波器, 316, 319–321
均值漂移算法, 482–484
中值滤波器, 316, 319, 325–327, 708, 710
极小极大损失, 837
最小值滤波器, 319–323
闵可夫斯基, 762, 765
MNIST数据集, 573, 784, 786–788, 838
形态学测地线主动轮廓, 492–497
形态学梯度, 423–427
形态学图像处理, 380–440
运动模糊, 350–352, 354
乘性噪声, 308, 310

## N

朴素贝叶斯, 737, 756–761
非线性滤波器, 316, 319, 325
非局部均值滤波器, 332–334
非极大值抑制, 455, 822
Numpy库, 617, 650

## O

OpenCV, 3, 4, 28, 550, 712
最优阈值, 469
OTSU算法, 45, 470
外积, 71, 72

## P

峰值信噪比 (PSNR), 340, 589, 637, 639, 642, 644, 648
周期性噪声, 301, 314–315, 337–339, 708
相位, 64, 125, 127–132, 137, 138, 140, 194, 448, 568, 571, 761, 784, 795
相位交换, 130–133
PILLOW库, 6
像素, 2, 9, 12, 41, 44, 46, 48, 51–53, 55, 56, 73, 135, 171, 172, 178, 183, 203, 204, 211–213, 220, 228, 230, 233–235, 243–246, 249, 250, 284, 301, 303, 305–307, 311, 314, 316, 319, 323, 327, 328, 330, 332, 335, 344, 345, 380, 381, 386–390, 392, 401, 402, 404, 406, 408, 409, 411, 413, 414, 416, 442, 455, 457, 464, 465, 467, 469, 471, 473, 474, 476, 478, 480, 483–485, 503, 508, 509, 518–522, 525, 527, 528, 535, 536, 538, 540, 542–544, 546, 547, 551, 553, 554, 558, 561, 563–565, 584, 585, 587, 589–592, 594, 601, 638

# 索引

639, 651, 654, 655, 701, 708, 715, 786, 788, 821

占位符, 785

点检测, 443–444, 563

点扩散函数 (PSF), 344–355, 364

泊松噪声, 311, 312

Prewitt 算子, 452

主成分分析 (PCA), 717–724, 775–780

傅里叶变换的性质

- 卷积性质, 137, 148–149
- 频移性质, 137, 145–147
- 线性性质, 137
- 旋转性质, 137, 142–145
- 尺度性质, 137, 140–141
- 空间平移性质, 137–140

伪彩色, 710–714

伪逆滤波器, 352, 359–360

心理视觉冗余, 587, 588, 641

Python, 3–11, 13–15, 17–25, 27–32, 36, 39, 41–50, 53–80, 95–99, 101–106, 108, 109, 113, 115–118, 120, 128–148, 150–163, 166–170, 172–174, 176–179, 182–187, 189, 191, 193, 203, 205–207, 209–236, 238–244, 246, 248–251, 253–255, 257, 259–261, 263–267, 269, 271–273, 275, 277–290, 301–307, 309–314, 316–326, 328–332, 335, 338–343, 345–352, 354–361, 363–367, 373, 382–405, 407–410, 412–431, 444–447, 449–456, 458–460, 462–465, 468, 470, 472–479, 481, 483, 485, 487–495, 503–509, 519, 521–524, 526, 528–530, 532, 533, 537, 539, 540, 543, 544, 548–551, 553, 556, 558, 559, 562, 564, 565, 567, 568, 570, 571, 573, 575, 585, 586, 590–597, 599–602, 604, 606, 607, 609–614, 617–619, 623, 625, 628, 630, 632, 634, 636, 637, 639, 642, 644, 646, 649, 651–653, 657, 672–699, 702–705, 707–717, 719, 720, 730–735, 739–741, 743, 744, 746–748, 751–755, 757, 759, 763, 765, 767, 769–771, 773, 774, 776, 777, 779–782, 784–789, 791–793, 795, 796, 799, 801, 802, 806–808, 811, 812, 816, 817, 822, 823, 832, 833, 838, 839, 850, 851

PyWavelets, 182–187

## Q

量化, 1, 33, 40–44, 51, 634, 639, 641, 645

## R

Radon 变换, 125, 164–169

随机森林, 731, 737, 768–771, 773, 775

瑞利噪声, 312, 313

重建损失, 848, 849

循环神经网络 (RNNs), 783, 784, 831–835

冗余

- 编码冗余, 587
- 心理视觉冗余, 587, 641
- 空间冗余, 584

区域填充, 406–408

回归

- 线性回归, 731, 732, 737–743, 745
- 逻辑回归, 737, 745–748
- 多元线性回归, 738, 740–743
- 多项式回归, 743, 744

强化学习, 736–737

重参数化技巧, 848, 849

ResNet, 575, 810, 811, 815

数字图像的分辨率

- 灰度分辨率, 9, 10
- 空间分辨率, 9, 56

Retinex 算法

- 多尺度 Retinex 算法, 289, 290
- 单尺度 Retinex 算法, 288–289

Robert 算子, 451, 452

Robinson 边缘检测, 458–461

游程编码, 584, 593, 625

## S

椒盐噪声, 180, 303, 305–309, 316, 319, 325–327, 419, 708–710

尺度不变特征变换 (SIFT), 545, 561–562

Scikit-learn 库, 7

二阶导数, 284, 421–423, 443, 448, 460, 462, 558

序列模型, 786, 787, 808, 810

收缩技术, 340

SIGNS 数据集, 815

同时对比, 201, 204–207

奇异值分解 (SVD), 191–198, 648–650

正弦图, 126, 164, 166–169

正弦光栅, 36, 57, 62, 63, 168, 337–339

Sobel 算子, 180, 454, 455

空间域, 33, 36, 91–95, 107, 108, 110–113, 115, 138, 140, 141, 145, 148, 149, 180, 201, 203, 244–260, 264, 265, 273, 277, 286, 314, 316, 319–327, 344, 353, 362, 486, 634, 641

空间冗余, 584–585

散斑噪声, 301, 308–310, 708

谱聚类, 505–508

谱冗余, 584–586

结构元素, 320, 323, 380–384, 386, 388, 389, 392, 393, 396, 398, 400, 401, 404–406, 408, 409, 411–418, 423, 424, 426–429

StyleGAN, 844–847

支持向量机 (SVM), 546, 731, 737, 751–756, 758

SVM 分类器, 753–757

## T

模板匹配, 109, 113, 119–121, 401, 402

TensorFlow, 573, 574, 784–786, 788

加厚, 410–411

细化, 408–410

顶帽变换, 404, 430–432

全变差滤波器 (TVF), 368–377

变换, 34, 107, 125, 261, 337, 401, 476, 568, 634, 717, 775

变换编码, 634–637

## U

UNET, 815–817, 820

均匀噪声, 303

反锐化掩模, 258–260

## V

变分自编码器 (VAE), 848–861

矢量量化 (VQ), 641–644, 705

视觉几何组 (VGG), 801

## W

分水岭算法, 476–478

小波, 125, 126, 180–192, 195, 339–342, 569–570, 646–648

小波包变换 (WPT), 125, 187–191

小波变换, 180–187, 189, 339, 340, 342, 535, 569, 646, 648

加权平均滤波器, 249–252, 316, 319

维纳滤波器, 300, 352, 360–368

## Y

你只需看一次 (YOLO), 821, 822

## Z

Zernike 矩, 530–532

波带板图像, 57, 65