

# 遥感图像分析、分类与变化检测

基于Python算法

第五版

莫顿·约翰·坎蒂

CRC出版社
泰勒-弗朗西斯集团

# 遥感图像分析、分类与变化检测

这本高级遥感核心教材的第五版，继续强调基于统计驱动、数据驱动的遥感图像分析技术。理论基础基本保持不变，新增了关于卷积神经网络、迁移学习、图像分割、随机森林的内容，并扩展了利用雷达卫星进行序贯变化检测的实现。将算法应用于真实遥感数据的工具已全面更新。由于这些软件工具随时间发生了重大演变，第五版用Python 3取代了现已过时的Python 2，并利用了基于它的高级包，如Colab、TensorFlow/KERAS、Scikit-Learn和Google Earth Engine Python API。

**第五版新增内容：**

- 全面修订，因软件必要更改而更新了所有章节。
- 用Python 3工具取代Python 2，并更新了所有相关的子程序、Jupyter笔记本和Python脚本。
- 通过Docker容器提供简单、平台独立的软件安装方法。
- 每章末尾都设有练习题，以补充或扩展正文内容。
- 利用Google Earth Engine获取免费图像，并提供了许多云编程（Google Earth Engine API）示例。
- 探讨了包括TensorFlow在内的深度学习示例，并对神经网络进行了全面介绍。

这本新教材对于所有攻读地理学、地质学、地球物理学、环境科学与工程、城市规划以及许多包含高级遥感课程的子学科的高年级本科生和研究生来说都是必不可少的。它也是研究人员和科学家学习收集、分析、管理、处理和可视化地理空间数据集的技术和方法的重要资源。

# 泰勒-弗朗西斯

泰勒-弗朗西斯集团

http://taylorandfrancis.com

# 遥感图像分析、分类与变化检测

基于Python算法

第五版

莫顿·约翰·坎蒂

CRC出版社
泰勒-弗朗西斯集团
博卡拉顿 伦敦 纽约

CRC出版社是
泰勒-弗朗西斯集团旗下品牌，一家Informa公司

封面设计图片：莫特·坎蒂，[图7.18](http://Figure%207.18)：使用卷积神经网络对人造建筑进行分割。

第五版于2025年由CRC出版社出版
地址：佛罗里达州博卡拉顿西北行政中心大道2385号，套房320，邮编33431

以及CRC出版社
地址：英国牛津郡阿宾登米尔顿公园广场4号，邮编OX14 4RN

*CRC出版社是泰勒-弗朗西斯集团有限责任公司的品牌*

© 2025 莫顿·约翰·坎蒂

第一版由CRC出版社于2007年出版
第二版由CRC出版社于2010年出版
第三版由CRC出版社于2014年出版
第四版由CRC出版社于2019年出版

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以本形式出版的许可，我们向版权所有者致歉。如果任何版权材料未被确认，请写信告知我们，以便我们在任何未来的重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式（无论是电子、机械或其他方式，无论是现在已知或今后发明的，包括影印、缩微拍摄和录音）进行转载、复制、传输或利用，也不得用于任何信息存储或检索系统，除非获得出版商的书面许可。

要获得影印或以电子方式使用本作品材料的许可，请访问[www.copyright.com](http://www.copyright.com)或联系版权结算中心（CCC），地址：马萨诸塞州丹弗斯罗斯伍德大道222号，邮编01923，电话：978-750-8400。对于CCC上不可用的作品，请联系[mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN：978-1-032-82168-9（精装）
ISBN：978-1-032-82170-2（平装）
ISBN：978-1-003-50328-6（电子书）

DOI：[10.1201/9781003503286](http://10.1201/9781003503286)

由KnowledgeWorks Global Ltd.使用CMR10字体排版

获取支持材料：[www.routledge.com/9781032821689](http://www.routledge.com/9781032821689)

*出版商注*：本书由作者提供的可直接印刷的副本编制而成。

## 目录

第一版前言 xi

第二版前言 xiii

第三版前言 xv

第四版前言 xvii

第五版前言 xix

作者简介 xxi

1 图像、数组与矩阵 1

1.1 多光谱卫星图像 4

1.2 合成孔径雷达图像 8

1.3 向量与矩阵的线性代数 10

1.3.1 基本性质 11

1.3.2 方阵 13

1.3.3 奇异矩阵 15

1.3.4 对称、正定矩阵 15

1.3.5 线性相关与向量空间 17

1.3.6 特征值与特征向量 17

1.3.7 奇异值分解 19

1.3.8 张量 21

1.4 寻找最小值与最大值 22

1.5 练习题 29

2 图像统计 31

2.1 随机变量 31

2.1.1 离散随机变量 32

2.1.2 连续随机变量 33

2.3 多元分布 33

## 目录

### 5 图像增强与校正 159
- 5.1 查找表与直方图函数 159
- 5.2 高通空间滤波与特征提取 161
  - 5.2.1 Sobel滤波器 161
  - 5.2.2 高斯-拉普拉斯滤波器 164
  - 5.2.3 OpenCV与GEE算法 166
  - 5.2.4 不变矩 171
- 5.3 全色锐化 176
  - 5.3.1 HSV融合 177
  - 5.3.2 Brovey融合 178
  - 5.3.3 PCA融合 179
  - 5.3.4 DWT融合 179
  - 5.3.5 À trous融合 181
  - 5.3.6 质量指数 182
- 5.4 极化SAR影像的辐射校正 184
  - 5.4.1 斑点统计 184
  - 5.4.2 多视数据 187
  - 5.4.3 斑点滤波 192
- 5.5 地形校正 200
  - 5.5.1 旋转、缩放与平移 200
  - 5.5.2 成像变换 201
  - 5.5.3 相机模型与有理函数模型近似 201
  - 5.5.4 立体成像与数字高程模型 204
  - 5.5.5 坡度与坡向 210
  - 5.5.6 光照校正 211
- 5.6 图像-图像配准 216
  - 5.6.1 频域配准 217
  - 5.6.2 特征匹配 220
  - 5.6.3 使用地面控制点进行重采样 223
- 5.7 练习 226

### 6 监督分类 第一部分 231
- 6.1 最大化后验概率 233
- 6.2 训练数据与可分性 234
- 6.3 贝叶斯最大似然分类 239
  - 6.3.1 GEE上的朴素贝叶斯 240
  - 6.3.2 监督分类脚本 242
- 6.4 高斯核分类 245
- 6.5 神经网络 250
  - 6.5.1 神经网络分类器 254
  - 6.5.2 代价函数 257
  - 6.5.3 反向传播 259
  - 6.5.4 深度学习网络 265
  - 6.5.5 过拟合与泛化 268
- 6.6 支持向量机 270

## 目录

ix

## 8.4 包含空间信息

# B 神经网络训练算法

- B.1 海森矩阵

## 第一版序言

本教材最初是作为波恩大学地理研究所及其附属土地覆盖遥感中心研讨会和讲座的配套笔记。讲义通常经过多年不断精炼和完善，直到一个问题不可避免地浮现：“为什么不将其出版呢？”答案当然是：“当然可以，只要它们能贡献一些新的、有用的东西。”

那么，这里的“新和有用”指的是什么？这是一本关于遥感图像分析的书，具有鲜明的数学-算法-计算机导向特色，旨在用于研究生教学，并且，借用遥感术语来说，其*视野*相当有限。它并不试图与现有同类教科书（如Schowengerdt (1997)、Richards (2012)、Jensen (2005)等）更广阔的*视野*相匹敌。然而，所涵盖的主题都得到了相当深入的探讨，我相信这种覆盖填补了一个重要的空白。遥感数据分析的许多方面技术性很强，对于数学背景一般的学生来说往往令人生畏。与此同时，人们经常看到学生渴望应用高级方法并对其进行修改以适应他们特定的研究问题。特别是实现后一个愿望，需要对材料有超越表面的理解。

本书的重点是针对视觉/红外地球观测卫星图像的像素级分析。最受关注的主题包括离散小波变换、图像融合、基于神经网络的监督分类、聚类算法和统计变化检测方法。前两章介绍了后续内容所需的数学和统计工具。第3章和第4章处理空间/光谱变换、多光谱图像阵列的卷积和滤波。第5章讨论图像增强以及分类和变化检测之前的一些预处理步骤。第6章和第7章分别涉及监督和非监督土地覆盖分类。最后一章是关于变化检测，重点强调使用典型相关分析。8章中的每一章都以练习结束，其中一些是小型编程项目，旨在说明或证明前述内容。练习的解答包含在单独的小册子中。附录A提供了一些额外的数学/统计背景知识，附录B开发了两种高效的神经网络训练算法。最后，附录C描述了本书中介绍的众多计算机程序的安装和使用。

我付出了相当大的努力，在全书中保持一致、清晰的数学风格。尽管文本中的推导过程可以说是毫不妥协的，但只要稍加坚持，任何掌握了前两章所解释的基本矩阵代数和统计概念的读者都能理解。如果学生有志于编写自己的图像分析程序，那么他或她必须事先准备好“把数学搞对”。天知道，之后还有足够多的陷阱需要担心。

文本中的所有插图和应用都是用RSI的ENVI/IDL编写的。该软件可在出版商网站下载：
http://www.crcpress.com/e_products/downloads/default.asp

考虑到市场上或开源许可下有大量图像分析和地理信息系统（GIS）软件系统，人们可能会认为计算机环境的选择会很困难。但事实并非如此。IDL是一种极其强大的、面向数组和图形的通用编程语言，具有多功能的接口（ENVI），用于导入和分析遥感数据——对于我的目的来说，这是一个无与伦比的组合。在IDL中扩展ENVI接口以实现任意复杂的新方法和算法既容易又有趣。

因此，除了接触过一些基础微积分（以及上述的坚持）之外，本书唯一的其他先决条件是对ENVI环境的些许熟悉，以及通过Fanning (2000)或Gumley (2002)等优秀入门书籍传授的IDL基础知识。对于任何水平（从“新手”向上）的日常IDL问题，都可以在新闻组comp.lang.idl-pvwave上获得帮助和慰藉，那里聚集着一些网络上最友好、最有能力的专家。

我要感谢Rudolf Avenhaus和Allan Nielsen对书稿提出的许多改进意见和建议，并感谢CRC Press在准备过程中提供的专业协助。文本中记录的部分软件是在欧盟委员会资助的“安全与稳定全球监测”（GMOSS）卓越网络内开发的。

Morton Canty

## 第二版序言

本书第一版的手稿交给出版商后不久，ENVI 4.3就发布了，其中包含支持向量机分类器等新功能。尽管我在原书中决定不包含SVM是有意识的（我曾因考虑编写自己的IDL实现而犹豫），但这一事件确实指出了这本声称部分关于土地利用/土地覆盖分类的书中一个相当明显的遗漏。因此，我几乎立即开始梦想修订第二版，并向CRC Press索要合同。合同愉快地达成了，本版现在包含了一个相当长的关于使用支持向量机进行监督分类的章节。

SVM只是用于非线性数据分析的所谓核方法的一个例子，我决定将核化作为修订文本的主题之一。处理从第2章中岭回归的对偶公式开始，贯穿第3章和第4章的核主成分分析、第6章的支持向量机、第8章的核K均值聚类以及第9章的非线性变化检测。其他新主题包括熵和互信息（第1章）、自适应提升（第7章）和图像分割（第8章）。为了容纳扩展的监督分类内容，讨论现在分布在第6章和第7章。每章末尾的练习已经扩展和重新设计，并且与第一版一样，提供了习题解答手册。

我编写了几个额外的IDL扩展到ENVI以配合新主题，这些程序连同先前程序的更新版本，可在互联网上下载。为了加速一些计算密集型程序（针对可以使用CUDA的用户，即在NVIDIA图形处理器上进行并行处理），代码中包含了可以利用Tech-X公司在其GPULib产品中提供的IDL到CUDA绑定的部分：
http://gpulib.txcorp.com

尽管进行了修订，本版仍然是一部关于中等分辨率遥感图像像素级分析的专著，重点在于开发和编程统计驱动的、数据驱动的算法。诸如基于对象的特征分析（用于高分辨率图像）或辐射/表面相互作用的物理学（例如，与高光谱传感相关）等重要主题仅被简要提及，而庞大的雷达遥感领域则完全未涉及。尽管如此，我希望对所涵盖主题的深入关注将继续对从业者和教师都有用。

我要感谢Peter Reinartz和德国航空航天中心允许使用第9章中的交通场景图像，并感谢NASA陆地过程分布式活动档案中心免费且无复杂手续地提供存档的ASTER图像。同时感谢Tech-X公司的Peter Messmer和Michael Galloy，他们对我多次关于GPULib的求助请求反应迅速。我特别感谢我的同事Harry Vereecken和Allan Nielsen，前者慷慨地提供了完成本书所需的环境和资源，后者则通过我们长久的友谊和持续合作不断给予我灵感。

Morton Canty

## 第三版前言

我撰写本书第三版的主要动力源于我对Python编程语言日益增长的热情。我开始意识到，将前几版中涵盖的众多图像处理算法不仅在功能强大且便捷（但价格不菲）的ENVI/IDL环境中进行演示，也在一个广泛可用的开源平台上进行展示，具有显著优势。Python，连同NumPy和SciPy包，其性能足以与任何商业数组处理软件系统相媲美。此外，地理空间数据抽象库（GDAL）及其Python封装器，为读取、写入和操作不同图像格式提供了极大的灵活性和便利性。这足以促使我着手修订这本教材，我希望它能吸引ENVI/IDL社区之外的读者。

新版本的另一个动机在前一版的前言中已有所暗示，即缺乏对雷达遥感这一广阔且日益重要的领域的任何讨论。显然，这至少需要一整本新书来探讨，因此我仅纳入了我个人特别感兴趣的某个非常具体的方面，即应用于极化合成孔径雷达（polSAR）数据的多元统计分类和变化检测算法。直到最近，很少有研究人员或从业者能够获取此类数据。然而，随着日本ALOS、加拿大Radarsat-2、德国TerraSAR-X和意大利COSMO-SkyMed等星载极化SAR仪器的出现，情况已大为改观。第5、7和9章现在包含了针对多视polSAR数据的散斑滤波、图像配准、监督分类和多元变化检测的处理内容。

与本版相关的软件包括ENVI/IDL扩展以及用于所有主要处理、分类和变化检测算法的Python脚本。此外，文中讨论的许多示例都同时用Python脚本和IDL进行了演示。附录C和D分别记录了ENVI/IDL和Python代码的安装与使用。对于希望使用Eclipse/Pydev开发环境（我强烈推荐）的读者，Python脚本以Pydev项目的形式提供。

当然，Python世界所缺乏的是ENVI提供的流畅图形用户界面（GUI）。我并未尝试在Python中模仿ENVI的图形环境，所提供的脚本仅满足于从文件系统读取图像并将结果写入文件系统。文中包含了一个用于以不同直方图增强模式显示多光谱波段组合RGB图像的基本命令行脚本。

关于Python科学计算的优秀入门，请参阅Langtangen (2009)。Westra (2013)的著作提供了关于Python地理空间开发（包括GDAL编程）的宝贵技巧。关于IDL的权威参考书现在无疑是Galloy (2011)，对于任何专业使用该语言的人来说都是必备之书。

随着5.0版本的发布，一个新的ENVI图形环境及其相关API已经出现，其外观和感觉与官方所称的旧版“ENVI Classic”环境截然不同。幸运的是，经典环境仍然可用，并且出于与先前版本兼容性的考虑，本书中的IDL编程示例使用经典界面及其相关语法。附录C中记录的大多数ENVI/IDL扩展同时为新版和经典GUI/API提供。

我要感谢德国航空航天中心允许使用来自TerraSAR-X平台的图像，并感谢丹麦技术大学空间研究所的Henning Skriver允许我使用他的EMISAR极化数据。我特别感谢Allan Nielsen和Frank Thonfeld让我熟悉SAR图像分析，并感谢Rudolf Avenhaus在统计问题上提供的许多有益建议。

Morton Canty

## 第四版前言

第四次修订标志着从前一版开始的、从ENVI/IDL转向Python语言来实现本书讨论的算法这一过渡的完成。我曾有些犹豫地放弃了强大ENVI/IDL环境的舒适与便利，冒险进入了原始的开源世界。但显而易见，开源软件是科学计算（尤其是地理空间分析）的未来。R、JavaScript或Python在遥感界的流行，TensorFlow等机器学习软件在对象识别方面的潜力，用于出色的Google Earth Engine的Python和JavaScript API，众多开源制图平台和服务器（如Mapbox、OpenLayers、Leaflet或OpenStreetMap项目），Jupyter笔记本在交互式和协作开发方面的优雅，Docker等容器技术在科学软件无痛分发方面的强大功能——所有这些语言、工具和平台的优势都是免费可用的，并由庞大的软件工程师社区（包括商业和志愿开发者）持续开发。

因此，我已跳下围栏，加入了开源的潮流，以确保本书当前版本中使用的计算机代码不仅符合当前趋势，而且对任何拥有计算机和互联网连接的学生或科学家都可访问。本书的每一章现在都配有其自己的Jupyter笔记本，演示该章中呈现的所有或几乎所有概念和算法。Python脚本统一采用命令行导向，以便能够轻松地从笔记本输入单元格中启动。所有软件都打包到一个单独的Docker容器中，当在用户机器上运行时，该容器会将Jupyter笔记本服务到他或她喜欢的网页浏览器。必要的包和模块，包括Google Earth Engine和TensorFlow API，都已内置在容器中，因此除了Docker引擎外，无需安装任何东西。这对读者来说当然很棒，对我来说，这意味着不再担心32位与64位、Windows与Linux与MacOS，或者谁预装了哪个Python包的哪个版本。容器在首次运行时会自动从DockerHub拉取，源软件可以从GitHub克隆/分叉。所有细节都在一个附录中给出。

如果我在几年前进行这次修订，我可能会对保留第6章和附录B中关于神经网络训练算法的冗长而严谨的描述有所顾虑。神经网络土地覆盖分类器直到最近已有些过时，让位于随机森林、支持向量机等。然而，鉴于当前的人工智能热潮，文中的数学细节应有助于为任何有兴趣理解和利用深度学习技术的人提供坚实的基础。

与早期版本一样，这不是一本关于编程或文中提到的各种包、工具和API复杂性的教科书。作为Python科学计算的扎实入门，我仍然推荐Langtangen (2009)，对于TensorFlow，则推荐Géron (2017)的著作。我期望并非只有我一个人希望有一本关于Google Earth Engine API的好教材。幸运的是，在线文档非常出色。

除了利用开源计算的许多激动人心的进步外，修订后的文本继续专注于深入处理面向像素、数据驱动的统计方法，用于遥感图像处理和解释。主题和算法的选择绝非包罗万象，强烈反映了作者的个人兴趣和经验。然而，所选主题都从基本原理出发进行了深入阐述。关于线性代数和统计学的第1章和第2章对于理解其余材料仍然相当重要。本版特别新增的是对丹麦技术大学的Knut Conradsen及其同事开发的极化合成孔径雷达图像优雅的序贯变化检测方法的讨论。我很荣幸参与了其在“传统”Python以及Google Earth Engine Python和JavaScript API中的实现。

我要感谢CRC出版社的编辑Irma Shagla Britton让我意识到第四版的想法，并衷心感谢友好、能干且无限耐心的GEE开发团队。

Morton Canty

## 第五版前言

2019年，在本书第四版的前言中，我曾自豪地宣布，我已完全摒弃了商业化的ENVI/IDL软件环境，转而投身于开源世界和Python生态。作为我皈依这一“真正信仰”的“奖赏”，Python 2.7于2020年1月1日正式“日落”，让位于相当不兼容的Python 3。第四版中专门使用的Python 2软件被打包成了一个独立的Docker镜像，但那时地球引擎的认证流程已经改变，情况远非令人满意。因此，当我的出版商在2024年2月联系我进行第五次修订时，我欣然同意，我的第一个念头是：*现在你可以升级那该死的软件了*。我已经完成了升级，相信我，这不仅仅是给`print`语句加上括号那么简单。

促使我推出第五版的另一个动力，是近年来神经网络在数据分析诸多方面令人难以置信的演进。在早期版本关于监督图像分类的讨论中，经典的前馈网络一直占据重要地位，但为了与时俱进，我借此机会扩展了相关内容，纳入了用于监督迁移学习和遥感图像数据分割的卷积网络。示例代码采用最新的TensorFlow/Keras环境编写，兼容Google Colab上可用的GPU运行时。新的神经网络Transformer架构、大语言模型（LLMs）以及广义的生成式AI目前（尚未）与本书讨论的材料直接相关，但我也包含了一个实验性的LLM/RAG应用，用于非正式地查询本书内容。

本版的其他新内容包括：对二元分类树和随机森林的讲解；改进并扩展了顺序SAR变化检测算法的实现，包括变化方向的Loewner序定义；以及一个新的自适应时序斑点滤波应用。配套的JupyterLab笔记本现在提供了交互式小部件界面，用于访问GEE档案，实现基于可见光/红外影像的双时相变化检测、多时相顺序SAR变化检测，以及使用全卷积神经网络进行高分辨率建筑物分割。

尽管相当陈旧且质量并非上乘，但在本版中，我保留了所有前一版本中使用的相同地面真值数据

> *顺便提一下与时俱进的问题，我上学时，*data*是*datum*的复数形式。至少在这本教科书里，它仍然是。

来演示各种监督分类方法。这样做，至少是因为这些训练数据是我自己收集的——在2007年5月那个阳光明媚的日子里，我骑着自行车，就在ASTER卫星从头顶飞过并获取多光谱场景的同一天。可惜的是，在15米的地面分辨率下，既看不到我，也看不到我的自行车。

至于其他内容，我在早期版本前言中所说的一切仍然有效。因此，我不想重复自己，只想再次感谢我的编辑厄玛·布里顿和CRC出版社，在过去18年里如此忠实地为我提供了这个平台。

莫顿·坎蒂

## 作者简介

莫顿·约翰·坎蒂，现半退休，曾是德国于利希研究中心生物与地球科学研究所的高级研究员。他于1969年在加拿大曼尼托巴大学获得核物理学博士学位，之后在波恩、格罗宁根和马尔堡从事博士后研究工作，并于1979年开始在于利希工作。在那里，他的主要兴趣是开发用于国际条约核查的统计和博弈论模型，以及利用遥感数据监测全球条约遵守情况。他曾担任德国联邦政府和维也纳国际原子能机构的多个顾问机构成员，并曾是欧盟委员会资助的“全球安全与稳定监测卓越网络”项目的协调人。莫顿·坎蒂是三本德语专著的作者：关于非线性动力学（《混沌与系统》，Vieweg出版社，1995年）、用于遥感数据分类的神经网络（《用神经网络进行遥感》，Expert出版社，1999年）以及算法博弈论（《用Mathematica解决冲突》，Springer出版社，2000年）。后者的修订英文版已出版（《用Mathematica解决冲突》，Academic Press出版社，2003年）。他是关于条约核查数学方法的专著（《量化合规》，剑桥大学出版社，1996年）的合著者。他发表了大量关于实验核物理、核保障、应用博弈论和遥感主题的论文，并在波恩、柏林、弗莱贝格/萨克森和罗马的大学讲授非线性动力学增长模型和遥感数字图像分析。

![](img/906c77cfcabe075f5091d91461511e4a_21_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_22_0.png)

## 泰勒与弗朗西斯集团

泰勒与弗朗西斯集团

http://taylorandfrancis.com

# 1

## 图像、数组与矩阵

目前在轨或计划在不久的将来发射的地球观测卫星传感器众多，包括主动式和被动式。作为代表，我们简要介绍多光谱ASTER系统（Abrams等人，1999年）和TerraSAR-X合成孔径雷达卫星（Pitz和Miller，2010年）。关于主要遥感卫星平台的概述，请参见Jensen（2018年）、Richards（2012年）以及Mather和Koch（2010年）。

先进星载热发射和反射辐射计（ASTER）仪器于1999年12月搭载在Terra航天器上发射。它用于获取地表温度、反射率和高程的详细地图，由测量三个光谱区间内反射太阳辐射和热发射的传感器组成：

-   VNIR：可见光和近红外波段1、2、3N和3B，光谱范围在0.52至0.86微米之间（四个电荷耦合探测器（CCD）阵列，推扫式扫描模式）。
-   SWIR：短波红外波段4至9，光谱范围在1.60至2.43微米之间（六个冷却的PtSi-Si肖特基势垒阵列，推扫式扫描）。
-   TIR：热红外波段10至14，光谱范围覆盖8.13至11.65微米（冷却的HgCdTe探测器阵列，摆扫式扫描）。

航天器的轨道高度为705公里。跨轨和沿轨地面采样距离（GSD），即探测器通过系统光学投影到地球表面的宽度，分别为15米（VNIR）、30米（SWIR）和90米（TIR）。*与3B传感器相关的望远镜以27.6°角后视，与3N传感器一起提供沿轨立体图像对。此外，VNIR相机可以从正下方（天底点）旋转至跨轨±24°。SWIR和TIR仪器的反射镜可指向跨轨±8.5°。与该地面分辨率类别中的大多数平台一样，轨道是近极地、太阳同步的。量化级别为VNIR和SWIR的8位，TIR的12位。传感器系统具有

> *截至撰写本文时，VNIR和TIR系统仍在产生良好的数据。SWIR传感器于2008年被宣布无法使用。

![](img/906c77cfcabe075f5091d91461511e4a_24_0.png)

**图 1.1**
ASTER彩色合成图像（1000 × 1000像素），由VNIR波段1（蓝色）、2（绿色）和3N（红色）组成，覆盖德国于利希和迪伦镇，获取于2007年5月1日。明亮区域是露天褐煤矿。

每轨道平均8%的占空比（每天约650个场景，每个场景面积60×60平方公里），重访时间在4到16天之间。

图1.1显示了一个ASTER场景的空间/光谱子集。该图像是UTM（通用横轴墨卡托）投影，沿卫星路径定向（从正北方向旋转约16.4°），并使用从立体波段生成的数字地形模型进行了正射校正。

与测量反射太阳能量或地球热辐射的被动多光谱和高光谱成像传感器不同，合成孔径雷达（SAR）机载和卫星平台提供自己的微波辐射源，允许进行与一天中的时间无关的观测

![](img/906c77cfcabe075f5091d91461511e4a_25_0.png)

**图 1.2**
一幅 TerraSAR-X 全极化图像的 HH 极化波段的 5000×5000 像素空间子集，该图像以所谓的条带模式获取于德国莱茵河上空。数据为斜距、单视、复数数据。灰度值对应于复数像素值的幅度。

或云层覆盖。2007年6月发射的 TerraSAR-X 卫星上的雷达天线发射并接收水平和垂直极化的 X 波段雷达（9.65 GHz），以提供地表成像，其几何分辨率从约 18 米（扫描合成孔径雷达模式，10公里×150公里幅宽）到 1 米（高分辨率聚束模式，10公里×5公里幅宽）不等。它在 514 公里高度的太阳同步近极轨道上运行，对赤道上点的重访时间为 11 天。图 1.2 显示了 2010 年 4 月在德国莱茵河上空获取的 TerraSAR-X HH 极化波段（水平极化辐射的发射和探测）。数据处于单视、斜距复数（SLC）处理级别，且未进行地图投影。

在本章接下来的两节中，将更详细地描述多光谱和 SAR 图像的一般特性。在第三节中，我们将深入探讨代表这些图像的数值数组的一些数学特性，并在第 1.4 节以寻找图像属性极值的简单方法作为结束。

## 1.1 多光谱卫星图像

一幅多光谱、光学/红外图像，如图 1.1 所示，可以表示为一个三维的灰度值*或像素强度数组

$g_k(i, j), \quad 1 \le i \le c, \quad 1 \le j \le r, \quad 1 \le k \le N,$

其中 $c$ 是像素列数（也称为*样本*），$r$ 是像素行数（或*线*）。索引 $k$ 表示光谱波段，总共有 $N$ 个波段。对于早期处理阶段的数据，一个像素可能存储为一个*数字值*（DN），通常为单字节，因此 $0 \le g_k \le 255$。ASTER VNIR 和 SWIR 波段在 L1A 处理级别（未处理的重建仪器数据）就是这种情况，而 L1A TIR 数据被量化为 12 位（作为无符号整数），因此存储为从 0 到 $2^{12} - 1 = 4095$ 的数字值。当然，处理后的图像数据可以存储为字节、整数或浮点格式，并且可以具有负值甚至复数值。

各波段中的灰度值编码了在波长间隔 $\Delta\lambda$ 内，由于来自地球表面某点 $(x, y)$ 的阳光反射，或来自该表面的热辐射，并由仪器的光学系统聚焦到传感器阵列上所测得的辐射亮度 $L_{\Delta\lambda}(x, y)$ 的测量值。忽略中间大气的所有吸收和散射效应，对于来自水平、*朗伯*表面（即向所有方向均匀散射反射辐射的表面）的反射阳光，可供测量的传感器处辐射亮度由下式给出

$L_{\Delta\lambda}(x, y) = E_{\Delta\lambda} \cdot \cos \theta_z \cdot R_{\Delta\lambda}(x, y) / \pi.$

单位为 $[\mathrm{W}/(\mathrm{m}^2 \cdot \mathrm{sr} \cdot \mu\mathrm{m})]$，$E_{\Delta\lambda}$ 是光谱波段 $\Delta\lambda$ 内的平均太阳光谱辐照度，$\theta_z$ 是太阳天顶角，$R_{\Delta\lambda}(x, y)$ 是坐标 $(x, y)$ 处的地表反射率，一个介于 0 和 1 之间的数值，$\pi$ 表示上半球立体角。数字值（DN）与传感器处辐射亮度之间的转换由传感器校准确定，该校准由卫星图像提供商测量（并维护）。例如，对于 ASTER VNIR 和 SWIR L1A 数据，

$L_{\Delta\lambda}(x, y) = A \cdot DN/G + D.$

量 $A$（线性系数）、$G$（增益）和 $D$（偏移）为阵列中的每个探测器制表，并包含在每次获取的数据中。大气散射和吸收模型可用于从传感器观测到的辐射亮度推导出地表辐射亮度、地表温度和发射率或地表反射率。反射率和发射率与被成像地表的物理特性直接相关。关于大气效应及其校正的深入讨论，请参阅 Schowengerdt (2006)。

*在本文中，我们通常用字母 $g$ 表示。

各种约定用于将图像数组 $g_k(i, j)$ 存储在计算机内存或其他存储介质中。例如，在*按像素波段交叉*（BIP）格式中，一个双通道、$3 \times 3$ 像素的图像将存储为

$g_1(1, 1) \quad g_2(1, 1) \quad g_1(2, 1) \quad g_2(2, 1) \quad g_1(3, 1) \quad g_2(3, 1)$
$g_1(1, 2) \quad g_2(1, 2) \quad g_1(2, 2) \quad g_2(2, 2) \quad g_1(3, 2) \quad g_2(3, 2)$
$g_1(1, 3) \quad g_2(1, 3) \quad g_1(2, 3) \quad g_2(2, 3) \quad g_1(3, 3) \quad g_2(3, 3)$,

而在*按行波段交叉*（BIL）格式中，它将存储为

$g_1(1, 1) \quad g_1(2, 1) \quad g_1(3, 1) \quad g_2(1, 1) \quad g_2(2, 1) \quad g_2(3, 1)$
$g_1(1, 2) \quad g_1(2, 2) \quad g_1(3, 2) \quad g_2(1, 2) \quad g_2(2, 2) \quad g_2(3, 2)$
$g_1(1, 3) \quad g_1(2, 3) \quad g_1(3, 3) \quad g_2(1, 3) \quad g_2(2, 3) \quad g_2(3, 3)$,

而在*波段顺序*（BSQ）格式中则存储为

$g_1(1, 1) \quad g_1(2, 1) \quad g_1(3, 1)$
$g_1(1, 2) \quad g_1(2, 2) \quad g_1(3, 2)$
$g_1(1, 3) \quad g_1(2, 3) \quad g_1(3, 3)$
$g_2(1, 1) \quad g_2(2, 1) \quad g_2(3, 1)$
$g_2(1, 2) \quad g_2(2, 2) \quad g_2(3, 2)$
$g_2(1, 3) \quad g_2(2, 3) \quad g_2(3, 3)$.

在计算机语言 Python 中，通过数值包 numpy 增强，数组使用所谓的*行优先索引*，数组中的元素从零开始编号。这意味着，如果一个灰度图像 $g$ 被赋值给一个 Python 数组变量 $g$，那么强度值 $g(i, j)$ 的寻址方式为 $g[j-1, i-1]$。一个 $N$ 波段的多光谱图像在 numpy 中以 BIP 格式存储为 $r \times c \times N$ 数组，以 BIL 格式存储为 $r \times N \times c$ 数组，以 BSQ 格式存储为 $N \times r \times c$ 数组。因此，例如，在 BIP 格式中，值 $g_k(i, j)$ 存储在 $g[j-1, i-1, k-1]$ 处。

辅助信息，如图像获取参数和地理参考，有时与图像数据包含在同一文件中，该格式可能使用也可能不使用压缩算法。示例

### 清单 1.1：在 Python 中读取和显示一个图像波段。

```python
#!/usr/bin/env python3
# Name: ex1_1.py
import numpy as np
import sys
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly
import matplotlib.pyplot as plt

def disp(infile, n):
    '''read a multispectral image
       and display n'th band'''
    gdal.AllRegister()
    inDataset = gdal.Open(infile, GA_ReadOnly)
    cols = inDataset.RasterXSize
    rows = inDataset.RasterYSize
    bands = inDataset.RasterCount
    image = np.zeros((bands, rows, cols))
    for b in range(bands):
        band = inDataset.GetRasterBand(b+1)
        image[b,:,:] = band.ReadAsArray(0,0,cols,rows)
    inDataset = None
    band = image[n-1, :, :]
    mn = np.amin(band)
    mx = np.amax(band)
    plt.imshow((band-mn)/(mx-mn), cmap='gray')
    plt.show()

if __name__ == '__main__':
    infile = sys.argv[1]
    bandnumber = int(sys.argv[2])
    disp(infile, bandnumber)
```

例如，Space Imaging Inc. 用于分发 Carterra© 图像的 GeoTIFF* 文件格式（包含无损压缩）、ASTER 图像分发所用的 HDF-EOS（分层数据格式-地球观测系统）文件，以及 PCI Geomatics© 在其图像处理软件中采用的 PCIDSK 格式（其中辅助信息为纯 ASCII，图像数据未压缩）。ENVI（©Harris

> *GeoTIFF 是一个开源规范，指的是嵌入了地理（或制图）数据作为标签的 TIFF 文件。这些地理数据可用于在地理信息显示屏幕上将图像定位在正确的位置和几何形状。

地理空间解决方案）使用简单的“平面二进制”文件结构，并附带一个ASCII头文件。

![](img/906c77cfcabe075f5091d91461511e4a_29_0.png)

**图 1.3**
在Jupyter notebook中运行清单1.1中Python脚本的输出。

清单1.1是一个简单且相当自解释的Python脚本，它借助GDAL（地理空间数据抽象库）将多光谱图像读入BSQ交错格式的numpy数组，然后使用matplotlib.pyplot包显示一个光谱波段。该脚本接受两个参数：图像文件名和要显示的波段号，在Windows系统中从命令提示符运行，在类Unix系统中从控制台窗口运行，命令为`python ex1_1.py *args`。在Unix情况下，第一行的“shebang” `#!`允许通过简单输入文件名来运行它，假设`env`工具的路径是`/usr/bin/env`。在本书中，我们将几乎完全在Jupyter notebook中工作，脚本可以通过所谓的行魔法`%run`执行，无需`.py`扩展名，产生如图1.3所示的输出：

```
%run scripts/ex1_1 imagery/AST_20070501.tif 3
```

对于常用的行魔法如`%run`，`%`是可选的。我们将大量引用随各章节附带的Jupyter notebook。软件安装和Python脚本在附录C中有详细说明。

## 1.2 合成孔径雷达图像

合成孔径雷达（SAR）系统与基于光学/红外传感器的平台有显著不同。Richards (2009) 以及 Oliver 和 Quegan (2004) 对SAR遥感、SAR图像统计、图像分析和解释进行了全面的介绍。这里我们只简要介绍与分类和变化检测相关的方面。

雷达发射/接收天线接收到的、从距离天线$D$处的分布式（相对于点）目标反射回来的功率由下式给出（Richards, 2009）：

$$P_R = \frac{P_T G_T G_R \lambda^2 \sigma^o \Delta_a \Delta_r}{(4\pi)^3 D^4} [W],$$

其中$P_T$是发射功率$[W \cdot m^{-2}]$，$\lambda$是工作波长$[m]$，$G_T(G_R)$是发射（接收）天线增益，$\Delta_a(\Delta_r)$是方位向（地面距离向）分辨率$[m]$，$\sigma^o$是无量纲的散射系数（称为*雷达截面*）。散射系数与被照射表面的（生物）物理特性有关，特别是其含水量。

在后面的章节中，我们将主要关注全极化和部分极化SAR数据。全极化或*四极化*SAR在地面每个分辨率单元上测量一个$2 \times 2$的*散射矩阵*$\boldsymbol{S}$。散射矩阵根据下式关联入射电场$\boldsymbol{E}^i$和后向散射电场$\boldsymbol{E}^b$：

$$\boldsymbol{E}^b = \boldsymbol{S} \boldsymbol{E}^i \quad \text{或} \quad \begin{pmatrix} E_h^b \\ E_v^b \end{pmatrix} = \begin{pmatrix} s_{hh} & s_{hv} \\ s_{vh} & s_{vv} \end{pmatrix} \begin{pmatrix} E_h^i \\ E_v^i \end{pmatrix}.$$

这里$E_h^{i(b)}$和$E_v^{i(b)}$分别表示直接在目标处的入射（后向散射）振荡电场的水平和垂直分量。这些可以通过所谓的*远场*近似从发射和接收的雷达信号中推导出来；参见Richards (2009)。如果同时发射并区分水平和垂直极化的雷达脉冲，那么根据公式(1.3)，它们决定了四个复散射矩阵元素。

*复数*为电场振幅$E$提供了一种方便的表示：

$$E = |E|cos(\omega t + \phi) = \text{Re}\left(|E|e^{i(\omega t + \phi)}\right),$$

![](img/906c77cfcabe075f5091d91461511e4a_31_0.png)

**图 1.4**
从GEE数据库中提取并在Jupyter notebook `Chapter1.ipynb`中显示的Sentinel-1图像。

其中$\omega = 2\pi f$和$\phi$分别是辐射的角频率和相位，Re表示“实部”。通常方便的做法是仅使用复振幅$|E|e^{i(\omega t+\phi)}$进行工作，同时记住只有实部才具有物理意义。当振荡电场以这种方式用复数描述时，散射矩阵元素也是复数。全极化或*四极化*SAR图像由四个复波段$s_{hh}, s_{hv}, s_{vh}$和$s_{vv}$组成，每个波段对应散射矩阵元素的逐像素确定。所谓的*互易性*（Richards, 2009）通常适用于自然目标，意味着$s_{hv} = s_{vh}$。散射系数的幅度平方，即$|s_{hh}|^2, |s_{hv}|^2$等，构成了每种极化组合的雷达截面。这些又取代了公式(1.2)中的$\sigma^o$，并决定了每个极化通道的接收功率。

双极化Sentinel-1传感器$^\dagger$仅在一个极化方向发射，在两个极化方向接收，因此仅测量$s_{vv}$和$s_{vh}$或$s_{hh}$和$s_{hv}$波段。为了看一个例子，我们首次接触谷歌地球引擎（GEE）（Gorelick et al., 2017）。这里我们使用GEE的Python API（应用程序编程接口）从GEE公共数据目录中访问和显示一个Sentinel-1场景：

> *复数的简要介绍见附录A。*
$^\dagger$https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-1

```python
%matplotlib inline
import IPython.display as disp
import ee
ee.Initialize()

minlon = 6.31
minlat = 50.83
maxlon = 6.58
maxlat = 50.95
rect=ee.Geometry.Rectangle([minlon,minlat,maxlon,maxlat])

collection = ee.ImageCollection('COPERNICUS/S1_GRD') \
.filterBounds(rect) \
.filterDate(ee.Date('2017-05-01'),ee.Date('2017-06-01'))\
.filter(ee.Filter.eq('transmitterReceiverPolarisation', ['VV','VH'])) \
.filter(ee.Filter.eq('resolution_meters', 10)) \
.filter(ee.Filter.eq('instrumentMode', 'IW'))

image = ee.Image(collection.first()).clip(rect)
url = image.select('VV').getThumbURL({'min':-20,'max':0})
disp.Image(url=url)
```

上述代码在随文本附带的Jupyter notebook Chapter1.ipynb中运行。它访问并显示了2017年5月Sentinel-1双极化图像的VV极化波段的空间子集，覆盖区域大致与图1.1相同。存档的图像是在干涉宽幅（IW）模式下获取的，并处理为地面距离检测（GRD）产品，像素大小为10 × 10米。图1.4所示的notebook输出单元格中的灰度值对应于单视复后向散射信号经过平均（多视）处理后的后向散射强度的对数。使用的投影是“Maps Mercator”（EPSG:3857），这是GEE的默认投影。图像以分贝显示。

## 1.3 向量和矩阵的线性代数

使用向量表示多光谱或SAR图像像素是非常方便的，实际上是必不可少的。在本书中，像素将以以下形式表示：

$$g(i,j) = \begin{pmatrix} g_1(i,j) \\ \vdots \\ g_N(i,j) \end{pmatrix}, \quad (1.4)$$

这被理解为图像位置$(i, j)$处光谱强度或灰度值的*列向量*。它可以被视为$N$维欧几里得空间中的一个点，通常称为*输入空间*或*特征空间*。在SAR图像的情况下，如前一节所述，向量分量可能是复数。

由于我们将广泛使用公式(1.4)的向量表示法，这里将回顾向量及其推广形式矩阵的一些基本性质。可以用2分量向量和$2 \times 2$矩阵来说明这些性质，因此本节是对所谓*线性代数*的非常简单的介绍。常用数学符号列表在书末给出。

### 1.3.1 基本性质

图1.5所示的两分量列向量

$$\boldsymbol{x} = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}, \quad (1.5)$$

的*转置*是*行向量*

$$\boldsymbol{x}^\top = (x_1, x_2). \quad (1.6)$$

![](img/906c77cfcabe075f5091d91461511e4a_33_0.png)

**图 1.5** 一个具有两个分量的向量。

两个列向量的*和*由下式给出：

$$\boldsymbol{x}+\boldsymbol{y} = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} + \begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = \begin{pmatrix} x_1 + y_1 \\ x_2 + y_2 \end{pmatrix}, \quad (1.7)$$

它们的*内积*由下式给出：

$$\boldsymbol{x}^\top \boldsymbol{y} = (x_1, x_2) \begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = x_1 y_1 + x_2 y_2. \quad (1.8)$$

向量$\boldsymbol{x}$的*长度*或*欧几里得范数*是

$$\|\boldsymbol{x}\| = \sqrt{x_1^2 + x_2^2} = \sqrt{\boldsymbol{x}^\top \boldsymbol{x}} \ . \quad (1.9)$$

![](img/906c77cfcabe075f5091d91461511e4a_33_1.png)

**图 1.6** 内积的图示。

$\boldsymbol{x}$和$\boldsymbol{y}$的内积可以用向量长度和两个向量之间的夹角$\theta$来表示：

$$\boldsymbol{x}^\top \boldsymbol{y} = \|\boldsymbol{x}\| \|\boldsymbol{y}\| \cos \theta; \quad (1.10)$$

参见图1.6和练习1。若 $\theta = 90^o$，则称向量是*正交*的，此时 $\boldsymbol{x}^\top \boldsymbol{y} = 0$。

任何向量都可以用正交的*单位向量*来表示，例如，

$$\boldsymbol{x} = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = x_1 \begin{pmatrix} 1 \\ 0 \end{pmatrix} + x_2 \begin{pmatrix} 0 \\ 1 \end{pmatrix} = x_1 \boldsymbol{i} + x_2 \boldsymbol{j} \, , \qquad (1.11)$$

其中符号 $\boldsymbol{i}$ 和 $\boldsymbol{j}$ 分别表示沿 $x$ 和 $y$ 方向的单位长度向量。

一个 $2 \times 2$ 的*矩阵*写成如下形式

$$\boldsymbol{A} = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix} . \qquad (1.12)$$

矩阵元素的第一个索引表示其行，第二个表示其列。数值Python（Python加numpy）以这种方式索引二维数组和矩阵对象。当一个矩阵与一个向量相乘时，结果是另一个向量，例如，

$$\boldsymbol{Ax} = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} a_{11}x_1 + a_{12}x_2 \\ a_{21}x_1 + a_{22}x_2 \end{pmatrix} = x_1 \begin{pmatrix} a_{11} \\ a_{21} \end{pmatrix} + x_2 \begin{pmatrix} a_{12} \\ a_{22} \end{pmatrix} .$$

一般来说，对于 $\boldsymbol{A} = (\boldsymbol{a}_1, \boldsymbol{a}_2 \dots \boldsymbol{a}_N)$，其中向量 $\boldsymbol{a}_i$ 是 $\boldsymbol{A}$ 的列，

$$\boldsymbol{Ax} = x_1\boldsymbol{a}_1 + x_2\boldsymbol{a}_2 + \cdots + x_N\boldsymbol{a}_N . \qquad (1.13)$$

Python的numpy包在处理数组、向量和矩阵方面非常高效。标量乘法运算符 `*` 对于矩阵操作数被解释为矩阵乘法。例如，在命令窗口中运行Python解释器（而不是Jupyter笔记本）：

```
>>> import numpy
>>> X = numpy.mat([[1],[2]])
>>> A = numpy.mat([[1,2],[3,4]])
>>> print(A)
[[1 2]
 [3 4]]
>>> print(A*X)
[[ 5]
 [11]]
```

两个 $2 \times 2$ 矩阵的乘积由下式给出

$$\boldsymbol{AB} = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix} \begin{pmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{pmatrix} = \begin{pmatrix} a_{11}b_{11} + a_{12}b_{21} & a_{11}b_{12} + a_{12}b_{22} \\ a_{21}b_{11} + a_{22}b_{21} & a_{21}b_{12} + a_{22}b_{22} \end{pmatrix}$$

并且是另一个矩阵。更一般地，只要 $\boldsymbol{A}$ 的列数与 $\boldsymbol{B}$ 的行数相同，矩阵乘积 $\boldsymbol{AB}$ 就是允许的。因此，如果 $\boldsymbol{A}$ 的维度是 $\ell \times m$，$\boldsymbol{B}$ 的维度是 $m \times n$，那么 $\boldsymbol{AB}$ 是 $\ell \times n$，其元素为

$$(\boldsymbol{AB})_{ij} = \sum_{k=1}^m a_{ik}b_{kj} \quad i = 1 \dots \ell, \; j = 1 \dots n. \qquad (1.14)$$

## 向量和矩阵的线性代数

矩阵乘法不是*交换*的，即一般情况下 $AB \neq BA$。然而，它是*结合*的：

$$(AB)C = A(BC) \qquad (1.15)$$

因此，例如，我们可以毫无歧义地写成

$$(AB)C = A(BC) = ABC \qquad (1.16)$$

两个等长向量的*外积*，写作 $xy^\top$，是一个矩阵，例如，

$$xy^\top = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} (y_1, y_2) = \begin{pmatrix} x_1 & 0 \\ x_2 & 0 \end{pmatrix} \begin{pmatrix} y_1 & y_2 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} x_1y_1 & x_1y_2 \\ x_2y_1 & x_2y_2 \end{pmatrix} . \qquad (1.17)$$

矩阵和向量一样，有一个转置形式，通过交换其行和列得到：

$$A^\top = \begin{pmatrix} a_{11} & a_{21} \\ a_{12} & a_{22} \end{pmatrix} . \qquad (1.18)$$

转置具有以下性质

$$(A + B)^\top = A^\top + B^\top$$
$$(AB)^\top = B^\top A^\top . \qquad (1.19)$$

对于复数向量和矩阵，与转置类似的运算是*共轭转置*（见附录A），其中 $a_{ij}$ 被替换为 $a_{ji}^*$，星号表示复共轭。（$a + ib$ 的复共轭是 $a - ib$。）我们将 $A$ 的共轭转置记为 $A^\dagger$。共轭转置具有与上述普通转置相同的性质。

### 1.3.2 方阵

一个*方*矩阵 $A$ 具有相等的行数和列数。一个 $p \times p$ 方阵的*行列式*写作 $|A|$，定义为

$$|A| = \sum_{(j_1 \dots j_p)} (-1)^{f(j_1 \dots j_p)} a_{1j_1} a_{2j_2} \cdots a_{pj_p} . \qquad (1.20)$$

求和是对整数 $(1 \dots p)$ 的所有排列 $(j_1 \dots j_p)$ 进行的，$f(j_1 \dots j_p)$ 是将 $(1 \dots p)$ 变为 $(j_1 \dots j_p)$ 所需的对换（两个整数的交换）次数。例如，一个 $2 \times 2$ 矩阵的行列式由下式给出

$$|A| = a_{11}a_{22} - a_{12}a_{21} .$$

行列式具有以下性质

$$|AB| = |A||B|$$
$$|A^\top| = |A| .$$

*单位矩阵*是一个对角线上为1，其他位置为0的方阵。例如，

$$I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} ,$$

并且对于任何 $A$，
$$IA = AI = A .$$

方阵 $A$ 的*矩阵逆* $A^{-1}$ 根据单位矩阵定义，要求

$$A^{-1}A = AA^{-1} = I .$$

例如，很容易验证一个 $2 \times 2$ 矩阵的逆为

$$A^{-1} = \frac{1}{|A|} \begin{pmatrix} a_{22} & -a_{12} \\ -a_{21} & a_{11} \end{pmatrix} .$$

在Python中，继续之前的对话：

```
>>> print(numpy.linalg.det(A)) # determinant
-2.0
>>> print(A.I) # shorthand for inverse
[[-2.   1. ]
 [ 1.5 -0.5]]
>>> print(A.I*A) # yields identity matrix
[[ 1.00000000e+00  0.00000000e+00]
 [ 0.00000000e+00  1.00000000e+00]]
>>>
```

矩阵逆具有以下性质

$$(AB)^{-1} = B^{-1}A^{-1}$$
$$(A^{-1})^\top = (A^\top)^{-1} .$$

如果一个方阵的转置是其逆，即如果

$$A^\top A = I ,$$

则称其为*正交矩阵*。

一个形如

$$y_i = \sum_{j=1}^n a_j x_j(i), \quad i = 1 \dots n ,$$

的 $n$ 个线性方程组可以用矩阵符号写成

$$\boldsymbol{y} = \boldsymbol{A}\boldsymbol{a}, \tag{1.27}$$

其中 $\boldsymbol{y} = (y_1 \dots y_n)^\top$，$\boldsymbol{a} = (a_1 \dots a_n)^\top$，且 $A_{ij} = x_j(i)$。只要 $\boldsymbol{A}$ 是非奇异的（见下文），参数向量 $\boldsymbol{a}$ 的解由下式给出

$$\boldsymbol{a} = \boldsymbol{A}^{-1}\boldsymbol{y}. \tag{1.28}$$

方阵的*迹*是其对角线元素之和，例如，对于一个 $2 \times 2$ 矩阵，

$$\mathrm{tr}(\boldsymbol{A}) = a_{11} + a_{22}. \tag{1.29}$$

迹具有以下性质

$$\begin{aligned} \mathrm{tr}(\boldsymbol{A} + \boldsymbol{B}) &= \mathrm{tr}\boldsymbol{A} + \mathrm{tr}\boldsymbol{B} \\ \mathrm{tr}(\boldsymbol{AB}) &= \mathrm{tr}(\boldsymbol{BA}). \end{aligned} \tag{1.30}$$

### 1.3.3 奇异矩阵

如果 $|\boldsymbol{A}| = 0$，则 $\boldsymbol{A}$ 没有逆，被称为*奇异矩阵*。如果 $\boldsymbol{A}$ 是非奇异的，那么方程

$$\boldsymbol{Ax} = \mathbf{0} \tag{1.31}$$

只有所谓的*平凡解* $\boldsymbol{x} = \mathbf{0}$。要看到这一点，左乘 $\boldsymbol{A}^{-1}$。那么 $\boldsymbol{A}^{-1}\boldsymbol{Ax} = \boldsymbol{Ix} = \boldsymbol{x} = \mathbf{0}$。

如果 $\boldsymbol{A}$ 是奇异的，方程 (1.31) 至少有一个*非平凡解* $\boldsymbol{x} \neq \mathbf{0}$。对于 $2 \times 2$ 矩阵，这也很容易看出。假设 $|\boldsymbol{A}| = 0$。将方程 (1.31) 完全写出：

$$\begin{aligned} a_{11}x_1 + a_{12}x_2 &= 0 \\ a_{21}x_1 + a_{22}x_2 &= 0. \end{aligned}$$

为了得到一个非平凡解，不失一般性地假设 $a_{12} \neq 0$。只需选择 $x_1 = 1$。那么上述两个方程意味着

$$x_2 = -\frac{a_{11}}{a_{12}} \quad \text{and} \quad a_{21} - a_{22}\frac{a_{11}}{a_{12}} = 0.$$

后一个等式成立是因为 $|\boldsymbol{A}| = a_{11}a_{22} - a_{12}a_{21} = 0$。

### 1.3.4 对称正定矩阵

*协方差矩阵*，我们将在下一章遇到，并且在数字图像分析中起着核心作用，它既是*对称*的又是*正定*的。

## 1.3.4 正定矩阵

若 $A^\top = A$，则称方阵 $A$ 为对称矩阵。$p \times p$ 矩阵 $A$ 是正定的，如果对于所有 $p$ 维向量 $x \neq 0$，都有

$$x^\top Ax > 0 \quad (1.32)$$

上述定义中的表达式 $x^\top Ax$ 称为*二次型*。如果对于所有 $x$，都有 $x^\top Ax \geq 0$，则 $A$ 是*半正定*的。定义 1.1 可以推广到复矩阵；参见练习 9。

我们可以在配套的 Jupyter notebook 中从多光谱图像中提取协方差矩阵，方法如下：

```python
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly

gdal.AllRegister()
infile = 'imagery/AST_20070501.tif'
inDataset = gdal.Open(infile,GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize

# data matrix
G = np.zeros((rows*cols,3))
k = 0
for b in range(3):
    band = inDataset.GetRasterBand(b+1)
    tmp = band.ReadAsArray(0,0,cols,rows).ravel()
    G[:,b] = tmp - np.mean(tmp)

# covariance matrix
C = np.mat(G).T*np.mat(G)/(cols*rows-1)
C
```

图像波段在减去其均值后，被读入数组 G，其中每个像素向量构成数组的一行。我们将这样的数组称为*中心化数据设计矩阵*，或简称为*数据矩阵*；参见第 2.3.1 节。我们的许多 Python 程序都将涉及对数据矩阵的操作。这里，数据矩阵被转置，乘以自身，然后除以观测值数量减一，以得到（更准确地说：*估计*）协方差矩阵。这将在第 2 章中解释。图 1.1 中 ASTER 图像的三个 VNIR 波段 1、2 和 3N 的结果是一个对称的 $3 \times 3$ 矩阵：

```
matrix([[ 407.13229638,  442.18038527,  -78.32374081],
       [ 442.18038527,  493.57036427, -120.64197555],
       [ -78.32374081, -120.64197555,  438.95704379]])
```

我们将在第 1.4 节中看到如何证明这个矩阵是正定的。

### 1.3.5 线性相关与向量空间

如果一组向量中的任何一个都可以表示为其他向量的线性组合，则称这些向量是*线性相关*的。以下是正式定义：

> **定义 1.2** 一组向量 $\boldsymbol{x}_1 \dots \boldsymbol{x}_r$ 的集合 $S$ 被称为线性相关，如果存在不全为零的标量 $c_1 \dots c_r$，使得 $\sum_{i=1}^r c_i \boldsymbol{x}_i = \boldsymbol{0}$。否则，它们是线性无关的。

如果矩阵的最大线性无关列数为 $r$，则称该矩阵具有*秩* $r$。如果 $p \times p$ 矩阵 $\boldsymbol{A} = (\boldsymbol{a}_1 \dots \boldsymbol{a}_p)$（其中 $\boldsymbol{a}_i$ 是其第 $i$ 列）是非奇异的，则它具有满秩 $p$。如果不是这种情况，那么必然存在一组不全为零的标量 $c_1 \dots c_p$，使得

$$c_1 \boldsymbol{a}_1 + \dots + c_p \boldsymbol{a}_p = \boldsymbol{A} \boldsymbol{c} = \boldsymbol{0}.$$

换句话说，$\boldsymbol{A} \boldsymbol{c} = \boldsymbol{0}$ 将有一个非平凡解，这与 $\boldsymbol{A}$ 是非奇异的事实相矛盾。

定义 1.2 中的集合 $S$ 被称为构成一个*向量空间* $V$ 的*基*，该空间包含所有可以表示为 $S$ 中向量线性组合的向量。基中向量的数量 $r$ 称为 $V$ 的*维数*。向量空间 $V$ 也是一个*内积空间*，这得益于第 1.3.1 小节中的内积定义公式 (1.8)。内积空间在附录 A 中有详细阐述。

### 1.3.6 特征值与特征向量

在图像分析中，经常需要求解*特征值问题*。在最简单的情况下，也是我们将主要关注的情况，特征值问题包括寻找满足矩阵方程的*特征向量* $\boldsymbol{u}$ 和*特征值* $\lambda$

$$\boldsymbol{A} \boldsymbol{u} = \lambda \boldsymbol{u}, \tag{1.33}$$

其中 $\boldsymbol{A}$ 既对称又正定。从几何上看，我们寻找特殊的向量 $\boldsymbol{u}$，当它们与 $\boldsymbol{A}$ 进行矩阵乘法时，最多改变其符号和长度，但不改变方向：这些是 $\boldsymbol{A}$ 的“固有”或“特征”向量。方程 (1.33) 可以等价地写为

$$(\boldsymbol{A} - \lambda \boldsymbol{I}) \boldsymbol{u} = \boldsymbol{0}, \tag{1.34}$$

因此，为了使 $\boldsymbol{u}$ 有非平凡解，我们必须有

$$|\boldsymbol{A} - \lambda \boldsymbol{I}| = 0. \tag{1.35}$$

这被称为矩阵 $\boldsymbol{A}$ 的*特征方程*。例如，在 $2 \times 2$ 矩阵特征值问题的情况下，

$$\begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix} \begin{pmatrix} u_1 \\ u_2 \end{pmatrix} = \lambda \begin{pmatrix} u_1 \\ u_2 \end{pmatrix}, \tag{1.36}$$

对于对称矩阵，特征方程为

$$(a_{11} - \lambda)(a_{22} - \lambda) - a_{12}^2 = 0,$$

这是一个关于 $\lambda$ 的二次方程，其解为

$$\lambda^{(1)} = \frac{1}{2}\left(a_{11} + a_{22} + \sqrt{(a_{11} + a_{22})^2 - 4(a_{11}a_{22} - a_{12}^2)}\right)$$
$$\lambda^{(2)} = \frac{1}{2}\left(a_{11} + a_{22} - \sqrt{(a_{11} + a_{22})^2 - 4(a_{11}a_{22} - a_{12}^2)}\right).$$

因此有两个特征值，相应地，有两个特征向量 $\boldsymbol{u}^{(1)}$ 和 $\boldsymbol{u}^{(2)}$。可以通过首先将 $\lambda^{(1)}$ 然后将 $\lambda^{(2)}$ 代入方程 (1.36) 并每次求解 $u_1$ 和 $u_2$ 来获得特征向量。容易证明（练习 10）特征向量是正交的

$$(\boldsymbol{u}^{(1)})^\top \boldsymbol{u}^{(2)} = 0.$$

此外，由于方程 (1.33) 的左右两边可以乘以任何常数，因此特征向量总是可以选择为单位长度，即 $\|\boldsymbol{u}^{(1)}\| = \|\boldsymbol{u}^{(2)}\| = 1$。由两个这样的特征向量构成的矩阵，例如

$$\boldsymbol{U} = (\boldsymbol{u}^{(1)}, \boldsymbol{u}^{(2)}) = \begin{pmatrix} u_1^{(1)} & u_1^{(2)} \\ u_2^{(1)} & u_2^{(2)} \end{pmatrix},$$

被称为*对角化*矩阵 $\boldsymbol{A}$。也就是说，如果 $\boldsymbol{A}$ 左乘 $\boldsymbol{U}^\top$，右乘 $\boldsymbol{U}$，结果是一个对角矩阵，其对角线上是特征值：

$$\boldsymbol{U}^\top \boldsymbol{A} \boldsymbol{U} = \boldsymbol{\Lambda} = \begin{pmatrix} \lambda^{(1)} & 0 \\ 0 & \lambda^{(2)} \end{pmatrix},$$

这很容易验证。注意 $\boldsymbol{U}$ 是一个正交矩阵：$\boldsymbol{U}^\top \boldsymbol{U} = \boldsymbol{I}$，因此方程 (1.40) 可以写为

$$\boldsymbol{A}\boldsymbol{U} = \boldsymbol{U}\boldsymbol{\Lambda}.$$

以上所有陈述都可以直接推广到任意大小的方阵。

假设 $\boldsymbol{A}$ 是一个 $p \times p$ 对称矩阵。那么它的特征向量 $\boldsymbol{u}^{(j)}$，$j = 1 \dots p$，是正交的，并且任何 $p$ 分量向量 $\boldsymbol{x}$ 都可以表示为它们的线性组合，

$$\boldsymbol{x} = \sum_{j=1}^p \beta_j \boldsymbol{u}^{(j)}.$$

*退化的特殊情况，即两个特征值相等的情况，此处将忽略。

右乘 $\boldsymbol{u}^{(i)\top}$，

$$\boldsymbol{u}^{(i)\top}\boldsymbol{x} \left(=\boldsymbol{x}^{\top}\boldsymbol{u}^{(i)}\right)=\sum_{j=1}^{p}\beta_{j}\boldsymbol{u}^{(i)\top}\boldsymbol{u}^{(j)}=\beta_{i}, \tag{1.43}$$

因此我们有

$$\boldsymbol{x}^{\top}\boldsymbol{A}\boldsymbol{x}=\boldsymbol{x}^{\top}\sum_{i}\beta_{i}\lambda_{i}\boldsymbol{u}^{(i)}=\sum_{i}\beta_{i}^{2}\lambda_{i}, \tag{1.44}$$

其中 $\lambda_{i}, i=1 \ldots p$，是 $\boldsymbol{A}$ 的特征值。我们可以从第 1.3.4 节给出的正定矩阵的定义得出结论：$\boldsymbol{A}$ 是正定的，当且仅当其所有特征值 $\lambda_{i}, i=1 \ldots N$，都是正的。这对于厄米特矩阵也成立。（参见附录 A。请读者在练习 9 中证明厄米特矩阵 $\boldsymbol{A}^{\dagger}=\boldsymbol{A}$ 的特征值是实数。）

对称矩阵和厄米特矩阵的特征值问题可以在 Python 中使用内置函数 `numpy.linalg.eigh()` 求解。此函数返回特征值和特征向量的数组，后者作为矩阵 $\boldsymbol{U}$ 的列：

```python
eigenvalues, eigenvectors = np.linalg.eigh(C)
print(eigenvalues)
print(eigenvectors)
```

```
[ 4.77425683 399.58595201 935.2994956 ]
[[-0.73352328 0.22653637 -0.64080018]
 [ 0.67736254 0.16613156 -0.71664517]
 [ 0.05588906 0.95972995 0.27530862]]
```

```python
U = eigenvectors
print(U.T*U)
```

```
[[ 1.00000000e+00 -7.63278329e-17 1.75207071e-16]
 [-7.63278329e-17 1.00000000e+00 0.00000000e+00]
 [ 1.75207071e-16 0.00000000e+00 1.00000000e+00]]
```

请注意，由于舍入误差，$\boldsymbol{U}^{\top}\boldsymbol{U}$ 具有有限但非常小的非对角线元素。特征值都是正的，因此脚本中计算的协方差矩阵是正定的。

### 1.3.7 奇异值分解

重写方程 (1.41)，我们得到对称矩阵的奇异值分解（SVD）的一种特殊形式：

$$\boldsymbol{A}=\boldsymbol{U}\boldsymbol{\Lambda}\boldsymbol{U}^{\top}. \tag{1.45}$$

这表明任何对称矩阵 $\boldsymbol{A}$ 都可以分解为一个正交矩阵 $\boldsymbol{U}$ 乘以一个对角矩阵 $\boldsymbol{\Lambda}$（其对角元素是 $\boldsymbol{A}$ 的特征值）再乘以 $\boldsymbol{U}$ 的转置。这也被称为 $\boldsymbol{A}$ 的*特征分解*或*谱分解*，也可以写成特征向量外积之和的形式（练习 11），

$$\boldsymbol{A} = \sum_{i=1}^{p} \lambda_i \boldsymbol{u}^{(i)} \boldsymbol{u}^{(i)\top}. \tag{1.46}$$

关于非对称或非方阵的奇异值分解的一般形式，请参见 Press 等人 (2002)。

SVD 是求解线性方程组的强大工具，当其他数值算法无法确定解时经常使用。要对非奇异对称矩阵 $\boldsymbol{A}$ 求逆，我们只需写成

$$\boldsymbol{A}^{-1} = \boldsymbol{U} \boldsymbol{\Lambda}^{-1} \boldsymbol{U}^{\top}, \tag{1.47}$$

因为 $\boldsymbol{U}^{-1} = \boldsymbol{U}^{\top}$。矩阵 $\boldsymbol{\Lambda}^{-1}$ 是一个对角矩阵，其对角元素是 $\boldsymbol{A}$ 对角元素的倒数。如果 $\boldsymbol{A}$ 是奇异的（没有逆），显然其至少有一个特征值为零。

如果 $\boldsymbol{\Lambda}$ 的一个或多个对角元素接近零，则称矩阵 $\boldsymbol{A}$ 是*病态的*或*接近奇异的*。SVD 能有效地检测这种情况，因为即使 $\boldsymbol{A}$ 真的是奇异的，公式 (1.45) 中的分解也总是可行的。numpy 中用于奇异值分解的程序是 `numpy.linalg.svd`。例如，以下代码：

```python
import numpy as np
b = np.mat([1,2,3])
# an almost singular matrix
A = b.T*b + np.random.rand(3,3)*0.001
# a symmetric almost singular matrix
A = A + A.T
print('determinant: %f'%np.linalg.det(A))
# singular value decomposition
U,Lambda,V = np.linalg.svd(A)
print('Lambda=%s'%str(Lambda))
print('U=%s'%str(U))
print('V=%s'%str(V))
```

```
determinant: -0.000010
Lambda = [ 2.80019985e+01  6.92874899e-04  4.90453619e-04]
U = [[-0.26728335 -0.58367438 -0.76673582]
 [-0.5345376  -0.5722321   0.62194853]
 [-0.80176628  0.57608561 -0.15904779]]
V = [[-0.26728335 -0.5345376  -0.80176628]
 [ 0.58367438  0.5722321  -0.57608561]
 [-0.76673582  0.62194853 -0.15904779]]
```

表明 $\boldsymbol{A}$ 是病态的（$\boldsymbol{\Lambda}$ 的三个对角元素中有两个接近零）。

如果 $\boldsymbol{A}$ 是奇异的，并且我们按特征值递减的顺序排列特征值和特征向量，那么特征分解可以写成

$$\boldsymbol{A} = \sum_{i=1}^{r} \lambda_i \boldsymbol{u}^{(i)} \boldsymbol{u}^{(i)\top}, \quad (1.48)$$

其中 $r$ 是非零特征值的个数。相应地，公式 (1.45) 变为

$$\boldsymbol{A} = \boldsymbol{U}_r \boldsymbol{\Lambda}_r \boldsymbol{U}_r^{\top}, \quad (1.49)$$

其中

$$\boldsymbol{U}_r = (\boldsymbol{u}^{(1)}, \dots, \boldsymbol{u}^{(r)}), \quad \boldsymbol{\Lambda} = \begin{pmatrix} \lambda_1 & 0 & \cdots & 0 \\ 0 & \lambda_2 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \lambda_r \end{pmatrix}.$$

对称奇异矩阵 $\boldsymbol{A}$ 的*伪逆*定义为

$$\boldsymbol{A}^{+} = \boldsymbol{U}_r \boldsymbol{\Lambda}_r^{-1} \boldsymbol{U}_r^{\top}. \quad (1.50)$$

伪逆具有这样的性质：$\boldsymbol{A}^{+} \boldsymbol{A} - \boldsymbol{I}$（其中 $\boldsymbol{I}$ 是 $p \times p$ 单位矩阵）被最小化（Press 等人，2002），并且对于满秩（非奇异）矩阵，$\boldsymbol{A}^{+} \boldsymbol{A} - \boldsymbol{I} = \boldsymbol{0}$，或 $\boldsymbol{A}^{+} = \boldsymbol{A}^{-1}$。

### 1.3.8 张量

前面章节中的向量和矩阵是多维数组的特例，在机器学习的背景下，这些多维数组现在通常被称为*张量*。正如我们所见，**numpy** 包擅长处理此类数组，但它并未针对 GPU 硬件（如 Google Colab）上的并行计算进行优化。**tensorflow** 和 **pytorch** 包被设计为既能在 CPU 上运行也能在 GPU 上运行，并且已在*深度学习*应用（本质上等同于大型神经网络）中确立了地位。两者中更“Python 化”的是 **pytorch**；然而，在适当的情况下，我们将更倾向于使用 **tensorflow**，因为它与 GEE 集成得更紧密。**numpy** 和 **tensorflow** 数组几乎可以互换：

```python
import tensorflow as tf
import numpy as np
data = [[1., 2.],[3., 4.]]
tf_data = tf.constant(data)
np_array = np.array(tf_data)
tf_np = tf.constant(np_array)
print(tf_np)
```

```
tf.Tensor(
[[1. 2.]
 [3. 4.]], shape=(2, 2), dtype=float32)
```

但请注意，tensorflow（和 pytorch）计算中的默认精度是 float32，而 numpy 中是 float64。*

## 1.4 寻找最小值和最大值

为了增强遥感图像的某些理想特性，例如信噪比或强度分布，我们经常需要对向量求导。*向量偏导数*算子写成 $\frac{\partial}{\partial \boldsymbol{x}}$ 的形式。例如，在二维情况下，

$$\frac{\partial}{\partial \boldsymbol{x}} = \begin{pmatrix} 1 \\ 0 \end{pmatrix} \frac{\partial}{\partial x_1} + \begin{pmatrix} 0 \\ 1 \end{pmatrix} \frac{\partial}{\partial x_2} = \boldsymbol{i} \frac{\partial}{\partial x_1} + \boldsymbol{j} \frac{\partial}{\partial x_2}.$$

这样的算子（也称为*梯度*）将向量 $\boldsymbol{x}$ 的任何标量函数对 $\boldsymbol{x}$ 的每个分量的偏导数排列成一个列向量，例如，

$$\frac{\partial f(\boldsymbol{x})}{\partial \boldsymbol{x}} = \begin{pmatrix} \frac{\partial f(\boldsymbol{x})}{\partial x_1} \\ \frac{\partial f(\boldsymbol{x})}{\partial x_2} \end{pmatrix}.$$

许多向量导数的运算与普通标量导数的运算完全对应（并且都可以通过逐分量写出表达式来轻松验证）：

$$\frac{\partial}{\partial \boldsymbol{x}}(\boldsymbol{x}^\top \boldsymbol{y}) = \boldsymbol{y} \quad \text{类似于} \quad \frac{\partial}{\partial x} xy = y$$
$$\frac{\partial}{\partial \boldsymbol{x}}(\boldsymbol{x}^\top \boldsymbol{x}) = 2\boldsymbol{x} \quad \text{类似于} \quad \frac{\partial}{\partial x} x^2 = 2x.$$

对于二次型，我们有

$$\frac{\partial}{\partial \boldsymbol{x}}(\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{y}) = \boldsymbol{A} \boldsymbol{y}$$
$$\frac{\partial}{\partial \boldsymbol{y}}(\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{y}) = \boldsymbol{A}^\top \boldsymbol{x}$$

以及

$$\frac{\partial}{\partial \boldsymbol{x}}(\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{x}) = \boldsymbol{A} \boldsymbol{x} + \boldsymbol{A}^\top \boldsymbol{x}.$$

*另见 https://www.tensorflow.org/guide/basics。

注意，如果 $\boldsymbol{A}$ 是对称矩阵，最后一个方程可以写成

$$\frac{\partial}{\partial \boldsymbol{x}}(\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{x}) = 2\boldsymbol{A}\boldsymbol{x}. \tag{1.51}$$

假设 $x^*$ 是函数 $f(x)$ 的一个驻点，这意味着其一阶导数在该点处为零：

$$\frac{d}{dx} f(x^*) = \frac{d}{dx} f(x) \Big|_{x=x^*} = 0; \tag{1.52}$$

见图 1.7。那么，如果 $x^*$ 处的二阶导数为正，则 $f(x^*)$ 是一个局部最小值，

$$\frac{d^2}{dx^2} f(x^*) > 0.$$

![](img/906c77cfcabe075f5091d91461511e4a_45_0.png)

**图 1.7**
一个在 $x^*$ 处有最小值的单变量函数。

如果将 $f(x)$ 在 $x^*$ 处展开为泰勒级数，这一点就变得显而易见，

$$f(x) = f(x^*) + (x - x^*) \frac{d}{dx} f(x^*) + \frac{1}{2}(x - x^*)^2 \frac{d^2}{dx^2} f(x^*) + \ldots . \tag{1.53}$$

第二项为零，因此对于足够小的 $|x - x^*|$，$f(x)$ 近似为一个二次函数

$$f(x) \approx f(x^*) + \frac{1}{2}(x - x^*)^2 \frac{d^2}{dx^2} f(x^*), \tag{1.54}$$

当二阶导数为正时，在 $x^*$ 处有最小值；当二阶导数为负时，有最大值；当二阶导数为零时，是拐点。

对于向量的标量函数，情况类似。此时，泰勒展开式为

$$f(\boldsymbol{x}) = f(\boldsymbol{x}^*) + (\boldsymbol{x} - \boldsymbol{x}^*)^\top \frac{\partial f(\boldsymbol{x}^*)}{\partial \boldsymbol{x}} + \frac{1}{2}(\boldsymbol{x} - \boldsymbol{x}^*)^\top \boldsymbol{H} (\boldsymbol{x} - \boldsymbol{x}^*) + \ldots, \quad (1.55)$$

其中 $\boldsymbol{H}$ 被称为 *Hessian 矩阵*。其元素由下式给出

$$(\boldsymbol{H})_{ij} = \frac{\partial^2 f(\boldsymbol{x}^*)}{\partial x_i \partial x_j}, \quad (1.56)$$

并且它是一个对称矩阵。*在驻点处，关于 $\boldsymbol{x}$ 的向量导数为零，

$$\frac{\partial f(\boldsymbol{x}^*)}{\partial \boldsymbol{x}} = \boldsymbol{0},$$

因此我们得到二阶近似

$$f(\boldsymbol{x}) \approx f(\boldsymbol{x}^*) + \frac{1}{2}(\boldsymbol{x} - \boldsymbol{x}^*)^\top \boldsymbol{H} (\boldsymbol{x} - \boldsymbol{x}^*). \quad (1.57)$$

现在，局部最小值的条件显然是 Hessian 矩阵在点 $\boldsymbol{x}^*$ 处是正定的。注意，Hessian 矩阵可以用向量导数的外积表示为

$$\frac{\partial}{\partial \boldsymbol{x}} \frac{\partial f(\boldsymbol{x})}{\partial \boldsymbol{x}^\top} = \frac{\partial^2 f(\boldsymbol{x})}{\partial \boldsymbol{x} \partial \boldsymbol{x}^\top}. \quad (1.58)$$

假设我们希望找到标量函数 $f(\boldsymbol{x})$ 的最小值（或最大值）的位置 $\boldsymbol{x}^*$。如果没有约束，那么我们求解方程组

$$\frac{\partial f(\boldsymbol{x})}{\partial x_i} = 0, \quad i = 1, 2 \ldots$$

或者，用我们的向量导数符号表示为

$$\frac{\partial f(\boldsymbol{x})}{\partial \boldsymbol{x}} = \boldsymbol{0}, \quad (1.59)$$

并检查解点处的 Hessian 矩阵。然而，假设 $\boldsymbol{x}$ 受到条件

$$h(\boldsymbol{x}) = 0. \quad (1.60)$$

的*约束*。例如，在二维情况下，我们可能有约束

$$h(\boldsymbol{x}) = x_1^2 + x_2^2 - 1 = 0,$$

*因为偏微分的顺序无关紧要。

这要求 $\boldsymbol{x}$ 位于半径为 1 的圆上。一个显而易见的方法是求解上述方程得到 $x_1$，然后将结果代入方程 (1.59) 以确定 $x_2$。然而，这种方法并不总是可行的。例如，约束方程 (1.60) 可能无法解析求解。

一种更方便且普遍适用的方法是，在满足 $h(\boldsymbol{x}) = 0$ 的条件下，寻找 $f(\boldsymbol{x})$ 的极值，即确定表达式

$$L(\boldsymbol{x}) = f(\boldsymbol{x}) + \lambda h(\boldsymbol{x}). \tag{1.61}$$

的*无约束*最小值或最大值。这被称为 *Lagrange 函数*，$\lambda$ 是 *Lagrange 乘子*。Lagrange 乘子被视为一个额外的变量。为了找到极值，我们求解方程组

$$\frac{\partial}{\partial \boldsymbol{x}}(f(\boldsymbol{x}) + \lambda h(\boldsymbol{x})) = \mathbf{0}, \tag{1.62}$$
$$\frac{\partial}{\partial \lambda}(f(\boldsymbol{x}) + \lambda h(\boldsymbol{x})) = 0$$

以求解 $\boldsymbol{x}$ 和 $\lambda$。要理解这一点，请注意，由于约束的存在，最小值或最大值通常不会出现在满足

$$\frac{\partial}{\partial \boldsymbol{x}} f(\boldsymbol{x}^*) = \mathbf{0}, \tag{1.63}$$

的点 $\boldsymbol{x}^*$ 处。这种可能性在方程组 (1.62) 的第一个方程中得到了考虑，该方程在极值点处为

$$\frac{\partial}{\partial \boldsymbol{x}} f(\boldsymbol{x}^*) = -\lambda \frac{\partial}{\partial \boldsymbol{x}} h(\boldsymbol{x}^*). \tag{1.64}$$

这意味着，如果 $\lambda \neq 0$，那么任何使 $\boldsymbol{x}$ 偏离 $\boldsymbol{x}^*$ 并导致 $f(\boldsymbol{x}^*)$ 发生变化的微小改变，即任何不与 $f(\boldsymbol{x}^*)$ 的梯度正交的 $\boldsymbol{x}$ 的改变，都会伴随着 $h(\boldsymbol{x}^*)$ 的成比例变化。这必然会违反约束条件，因此 $\boldsymbol{x}^*$ 是一个极值点。第二个方程就是约束条件 $h(\boldsymbol{x}^*) = 0$ 本身。关于此方法更详细的论证，请参见 Bishop (1995), 附录 C; Milman (1999), 第 14 章; 或 Cristianini and Shawe-Taylor (2000), 第 5 章。

作为说明 Lagrange 方法的第一个例子，令 $f(\boldsymbol{x}) = ax_1^2 + bx_2^2$ 且 $h(\boldsymbol{x}) = x_1 + x_2 - 1$。那么我们得到三个方程

$$\frac{\partial}{\partial x_1}(f(\boldsymbol{x}) + \lambda h(\boldsymbol{x})) = 2ax_1 + \lambda = 0$$
$$\frac{\partial}{\partial x_2}(f(\boldsymbol{x}) + \lambda h(\boldsymbol{x})) = 2bx_2 + \lambda = 0$$
$$\frac{\partial}{\partial \lambda}(f(\boldsymbol{x}) + \lambda h(\boldsymbol{x})) = x_1 + x_2 - 1 = 0.$$

![](img/906c77cfcabe075f5091d91461511e4a_48_0.png)

**图 1.8**
图 1.1 中 ASTER 图像光谱波段的前三个主成分的 RGB 合成图，使用清单 1.2 中的脚本 ex1_2.py 计算，并使用 Python 脚本 dispms.py 显示。

$x$ 的解为
$$x_1 = \frac{b}{a+b}, \quad x_2 = \frac{a}{a+b}.$$
第二个——也是非常重要——的例子：让我们在约束条件
$$h(x) = x^\top x - 1 = 0.$$
下，找到
$$f(x) = x^\top Cx$$
的最大值，其中 $C$ 是对称正定矩阵。

### 清单 1.2：Python 中的主成分分析。

```python
#!/usr/bin/env python3
#Name:  ex1_2.py
import numpy as np
from osgeo import gdal
import sys
from osgeo.gdalconst import GA_ReadOnly, GDT_Float32

def pca(infile, outfile):
    gdal.AllRegister()
    inDataset = gdal.Open(infile, GA_ReadOnly)
    cols = inDataset.RasterXSize
    rows = inDataset.RasterYSize
    bands = inDataset.RasterCount
    # data matrix
    G = np.zeros((rows*cols,bands))
    k = 0
    for b in range(bands):
        band = inDataset.GetRasterBand(b+1)
        tmp = band.ReadAsArray(0,0,cols,rows).ravel()
        G[:, b] = tmp - np.mean(tmp)
    # covariance matrix
    C = np.mat(G).T*np.mat(G)/(cols*rows-1)
    # diagonalize
    lams,U = np.linalg.eigh(C)
    # sort
    idx = np.argsort(lams)[::-1]
    lams = lams[idx]
    U = U[:, idx]
    # project
    PCs = np.reshape(np.array(G*U),(rows,cols,bands))
    # write to disk
    if outfile:
        driver = gdal.GetDriverByName('Gtiff')
        outDataset = driver.Create(outfile,
                                   cols,rows,bands,GDT_Float32)
        projection = inDataset.GetProjection()
        if projection is not None:
            outDataset.SetProjection(projection)
        for k in range(bands):
            outBand = outDataset.GetRasterBand(k+1)
            outBand.WriteArray(PCs[:, :, k], 0, 0)
            outBand.FlushCache()
        outDataset = None
    inDataset = None
```

Lagrange 函数为

$L(\boldsymbol{x}) = \boldsymbol{x}^\top C \boldsymbol{x} - \lambda(\boldsymbol{x}^\top \boldsymbol{x} - 1)$.

$L$ 的任何极值必须出现在满足以下条件的 $\boldsymbol{x}$ 值处

$\frac{\partial L}{\partial \boldsymbol{x}} = 2C\boldsymbol{x} - 2\lambda\boldsymbol{x} = 0$.

这就是特征值问题

$C\boldsymbol{x} = \lambda\boldsymbol{x}$. (1.65)

令 $\boldsymbol{u}$ 为具有特征值 $\lambda$ 的特征向量。那么

$f(\boldsymbol{u}) = \boldsymbol{u}^\top C \boldsymbol{u} = \lambda \boldsymbol{u}^\top \boldsymbol{u} = \lambda$.

因此，为了最大化 $f(\boldsymbol{x})$，我们必须选择具有最大特征值的 $C$ 的特征向量。

如果 $C$ 是多光谱图像的协方差矩阵，那么，正如我们将在第 3 章中看到的，上述最大化对应于主成分分析 (PCA)。清单 1.2 给出了一个在 numpy 中对多光谱图像进行 PCA 的基本函数。在第 22 行估计协方差矩阵（见第 2 章）之后，第 24 行使用 numpy.linalg.eigh() 函数求解特征值问题，即方程 (1.65)。特征值 lams 和特征向量（U 的列）的顺序是未定义的，因此在第 26 和 27 行将特征值和特征向量按降序排序。然后，通过将原始图像波段沿特征向量投影来计算主成分，并将结果数据矩阵重新排列为 BIP 格式（第 30 行）。最后，将主成分存储在磁盘上，保留地图投影。

以下来自 Jupyter notebook 的命令运行该脚本并显示前三个主成分的 RGB 彩色合成图：

```
%run scripts/ex1_2 imagery/AST_20070501.tif
%run scripts/dispms -f 'imagery/ex1_2.tif' -p [1,2,3] -e 4
```

见图 1.8。有关上述调用的脚本 dispms.py 的文档，请参见附录 C。它可用于查看存储在磁盘上的任何多波段图像的 3 波段组合的直方图增强 RGB 合成图。

## 1.5 练习

1.  证明定义
    $$\boldsymbol{x}^\top \boldsymbol{y} = \|\boldsymbol{x}\| \|\boldsymbol{y}\| \cos \theta$$
    等价于
    $$\boldsymbol{x}^\top \boldsymbol{y} = x_1 y_1 + x_2 y_2.$$
    *提示：* 使用三角恒等式 $\cos(\alpha - \beta) = \cos \alpha \cos \beta + \sin \alpha \sin \beta$。

2.  证明两个二维向量的外积是一个奇异矩阵。它的秩是多少？

3.  在 Python 中验证矩阵恒等式
    $$(\boldsymbol{A}\boldsymbol{B})^\top = \boldsymbol{B}^\top \boldsymbol{A}^\top$$
    你必须导入 `numpy` 包。

4.  证明表示三个点的三个二维向量，如果它们都位于同一条直线上，则是线性相关的。

5.  证明对称 $2 \times 2$ 矩阵的行列式等于其特征值的乘积。

6.  证明对称非奇异矩阵的逆矩阵也是对称的。

7.  证明 $\boldsymbol{A}^{-1}$ 的特征向量与 $\boldsymbol{A}$ 的特征向量相同，但特征值互为倒数。

8.  利用方程 (1.30) 中的第二个恒等式，证明
    $$\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{x} = \operatorname{tr}(\boldsymbol{A} \boldsymbol{x} \boldsymbol{x}^\top)$$

9.  一个方复矩阵 $\boldsymbol{A}$ 如果满足 $\boldsymbol{A}^\dagger = \boldsymbol{A}$，则被称为 *Hermitian 矩阵*，这是对实对称矩阵定义 1.1 的推广。如果对于所有非零复向量 $\boldsymbol{x}$，都有 $\boldsymbol{x}^\dagger \boldsymbol{A} \boldsymbol{x} \geq 0$，则它是半正定的。矩阵 $\boldsymbol{B} = \boldsymbol{A}^\dagger \boldsymbol{A}$ 显然是 Hermitian 的（为什么？）。证明如果复矩阵 $\boldsymbol{A}$ 是 Hermitian 的，那么它的特征值是实数。

10. 证明 $2 \times 2$ 对称矩阵的特征向量是正交的。

11. 对于对称 $2 \times 2$ 矩阵，证明方程 (1.45) 和 (1.46) 的等价性。

12. 根据方程 (1.46)，证明对称矩阵的迹等于其特征值之和。

13. 对函数
    $$\frac{1}{\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{y}}$$
    关于 $\boldsymbol{y}$ 求导。

14. 使用 Python 计算（非对称！）矩阵
    $$\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{pmatrix}$$
    的特征向量。你需要 `numpy.linalg` 包。

15. 使用 `matplotlib` 包绘制函数 $f(\boldsymbol{x}) = x_1^2 - x_2^2$。在约束条件 $h(\boldsymbol{x}) = x_1^2 + x_2^2 - 1 = 0$ 下，求其极小值和极大值。

# 2 图像统计

在光学/红外或合成孔径雷达图像中，从卫星传感器测量的辐射场导出的给定像素值 $g(i, j)$ 永远无法精确重现。它是受仪器噪声、大气条件、光照变化等影响的复杂测量结果。然而，可以假设存在一个潜在的随机过程或机制，其相关的概率分布以某种方式限制了可能的结果。每次我们进行观测时，都是从该概率分布中进行采样，或者换句话说，我们观察的是该随机过程的一个不同的可能 *实现*。本章将介绍将多光谱和 SAR 图像视为随机过程的一些基本统计概念。

## 2.1 随机变量

*随机变量* 可以用来表示一个量，在当前上下文中是图像灰度值，它在每次观测时以不可预测的方式变化。为了给出精确定义，让我们考虑某个具有可能 *结果* 集 $\Omega$ 的随机实验。这个集合被称为实验的 *样本空间*。$\Omega$ 的子集称为 *事件*。只要实验的结果包含在其中，就说该事件 *发生*。

为了更清楚地说明这一点，考虑掷两个骰子的随机实验。样本空间是 36 个可能结果的集合
$$\Omega = \{(1, 1), (1, 2), (2, 1) \dots (6, 6)\}.$$
那么一个事件，例如，点数之和为 7。它是样本空间的子集
$$\{(1, 6), (2, 5), (3, 4), (4, 3), (5, 2), (6, 1)\}$$
例如，如果掷出 $(3, 4)$，则该事件发生。

**定义 2.1** 随机变量 $Z : \Omega \mapsto \mathbb{R}$ 是一个函数，它将所有结果映射到实数集 $\mathbb{R}$，使得集合
$$\{\omega \in \Omega \mid Z(\omega) \leq z\}$$
是一个事件，即 $\Omega$ 的一个子集。这个子集通常简写为 $\{Z \leq z\}$。

因此，对于掷两个骰子，点数之和 $S$ 是一个随机变量，因为它将所有结果映射到实数：
$$S(1, 1) = 2, \quad S(1, 2) = S(2, 1) = 3, \quad \dots \quad S(6, 6) = 12,$$
而像
$$\{S \leq 4\} = \{(1, 1), (1, 2), (2, 1), (1, 3), (3, 1), (2, 2)\}$$
这样的集合是样本空间的子集。集合 $\{S \leq 1\}$ 是空集，而 $\{S \leq 12\} = \Omega$，即整个样本空间。

基于各个结果的 *概率*，我们可以将一个函数 $P(z)$ 与随机变量 $Z$ 关联起来，如下所示：
$$P(z) = \Pr(Z \leq z).$$
这是观察到随机变量 $Z$ 取值小于或等于 $z$ 的事件的概率。事件的概率可以被认为是当随机实验重复 $n$ 次且 $n \to \infty$ 时，该事件发生的相对频率。（关于完整的、公理化的定义，请参见例如 Freund (1992)。）在骰子的例子中，掷出四点或更少的概率是
$$P(4) = \Pr(S \leq 4) = 6/36 = 1/6,$$
例如。

**定义 2.2** 给定随机变量 $Z$，则
$$P(z) = \Pr(Z \leq z), \quad -\infty < z < \infty, \tag{2.1}$$
被称为其 *分布函数*。

### 2.1.1 离散随机变量

当随机变量 $Z$ 是离散的并取值 $z_1 < z_2 < z_3 < \dots$ 时（如掷骰子的情况），各个结果的概率
$$p(z_i) = \Pr(Z = z_i) = P(z_i) - P(z_{i-1}), \quad i = 1, 2 \dots$$
被称为构成该随机变量的 *概率质量函数*。最好用一个实际例子来说明。正如我们将在第 7 章中看到的，评估一个土地覆盖分类模型涉及使用有限数量的独立测试观测进行重复试验，并跟踪模型未能正确预测土地覆盖类别的次数。这将引导我们考虑一个具有所谓 *二项分布* 的离散随机变量。我们可以如下推导其概率质量函数。

设 $\theta$ 为单次试验失败的概率。在 $n$ 次试验中 *按特定顺序* 得到 $y$ 次误分类（因此有 $n - y$ 次正确分类）的概率是
$$\theta^y(1 - \theta)^{n-y}.$$
在这个表达式中，对于 $y$ 次误分类中的每一次都有一个因子 $\theta$，对于 $n - y$ 次正确分类中的每一次都有一个因子 $(1 - \theta)$。取乘积是基于试验相互独立的假设。这种序列的数量正好是从 $n$ 个可能试验中选择 $y$ 个试验的方式数。这由 *二项式系数* 给出
$$\binom{n}{y} = \frac{n!}{(n - y)!\, y!}, \tag{2.2}$$
因此，在 $n$ 次试验中发生 $y$ 次误分类的概率是
$$\binom{n}{y} \theta^y(1 - \theta)^{n-y}.$$
如果离散随机变量 $Y$ 的概率质量函数由下式给出，则称其服从参数为 $n$ 和 $\theta$ 的 *二项分布*
$$p_{n,\theta}(y) = \begin{cases} \binom{n}{y} \theta^y(1 - \theta)^{n-y} & \text{for } y = 0, 1, 2 \dots n \\ 0 & \text{otherwise.} \end{cases} \tag{2.3}$$
注意，$p_{n,\theta}(y)$ 的值是
$$[\theta + (1 - \theta)]^n = 1^n = 1$$
的二项展开式中的项，因此概率之和等于 1，这是理所当然的。

### 2.1.2 连续随机变量

对于连续随机变量，当我们谈论像素强度时，我们实际上是在处理这种情况，分布函数不是用概率质量函数的离散概率来表示，而是用 *概率密度函数* $p(z)$ 来表示。

**定义 2.3** *一个在所有实数集上定义的、取值为 $p(z)$ 的函数，被称为连续随机变量的概率密度函数*变量 $Z$ 当且仅当

$$\Pr(a \le Z \le b) = \int_a^b p(z)dz \quad (2.4)$$

对于任意实数 $a \le b$ 成立。

量 $p(z)dz$ 是相关随机变量 $Z$ 落在无穷小区间 $[z, z + dz]$ 内的概率。对所有此类区间的积分（求和）为一：

$$\int_{-\infty}^{\infty} p(z)dz = 1. \quad (2.5)$$

分布函数 $P(z)$ 可以用密度函数表示，反之亦然：

$$P(z) = \int_{-\infty}^z p(t)dt, \quad p(z) = \frac{d}{dz}P(z). \quad (2.6)$$

分布函数具有极限值

$$P(-\infty) = 0, \quad P(\infty) = \int_{-\infty}^{\infty} p(t)dt = 1.$$

以下定理常用于确定已知密度的随机变量函数的概率密度。证明可参见 Freund (1992)。

## 定理 2.1

设 $p_z(z)$ 为随机变量 $Z$ 的密度函数，且

$$y = u(z) \quad (2.7)$$

是 $z$ 的单调函数，适用于所有 $p_z(z) \ne 0$ 的 $z$ 值。对于这些 $z$ 值，方程 (2.7) 可解出 $z$ 得到 $z = w(y)$。则随机变量 $Y = u(Z)$ 的密度函数由下式给出

$$p_y(y) = p_z(z) \left| \frac{dz}{dy} \right| = p_z(w(y)) \left| \frac{dz}{dy} \right|. \quad (2.8)$$

作为定理 2.1 应用的一个例子，假设随机变量 $Z$ 具有指数分布（第 2.1.5 节），其密度函数为

$$p_z(z) = \begin{cases} e^{-z} & \text{当 } z > 0 \\ 0 & \text{其他情况}, \end{cases}$$

我们希望确定随机变量 $Y = \sqrt{Z}$ 的概率密度。单调函数 $y = u(z) = \sqrt{z}$ 可以反解得到

$$z = w(y) = y^2.$$

因此

$$\left|\frac{dz}{dy}\right| = |2y|, \quad p_z(w(y)) = e^{-y^2},$$

我们得到

$$p_y(y) = 2ye^{-y^2}, \quad y > 0.$$

对于许多实际应用，用少量的*矩*来表征分布函数就足够了。连续随机变量 $Z$ 的*均值*或*期望值*通常写作 $\langle Z \rangle$ 或 $E(Z)$。它根据其密度函数 $p_z(z)$ 定义为

$$\langle Z \rangle = \int_{-\infty}^{\infty} z \cdot p_z(z) dz. \tag{2.9}$$

均值具有一个重要性质：对于两个随机变量 $Z_1$ 和 $Z_2$ 以及实数 $a_0$、$a_1$ 和 $a_2$，

$$\langle a_0 + a_1 Z_1 + a_2 Z_2 \rangle = a_0 + a_1 \langle Z_1 \rangle + a_2 \langle Z_2 \rangle, \tag{2.10}$$

这一事实直接由方程 (2.9) 得出。

$Z$ 的*方差*，记作 $\text{var}(Z)$，描述了实现值围绕均值的分散程度。它定义为

$$\text{var}(Z) = \langle (Z - \langle Z \rangle)^2 \rangle, \tag{2.11}$$

即随机变量 $Y = (Z - \langle Z \rangle)^2$ 的均值。用 $Y$ 的密度函数 $p_y(y)$ 表示，方差为

$$\text{var}(Z) = \int_{-\infty}^{\infty} y \cdot p_y(y) dy,$$

但实际上可以更方便地写成（(Freund, 1992)；定理 4.1）

$$\text{var}(Z) = \int_{-\infty}^{\infty} (z - \langle Z \rangle)^2 p_z(z) dz, \tag{2.12}$$

这也被称为*关于均值的二阶矩*。对于离散随机变量，方程 (2.9) 和 (2.12) 中的积分被替换为对 $Z$ 允许值的求和，概率密度被替换为概率质量函数。

*我们将更倾向于使用前者。

作为一个简单的例子，考虑一个*均匀分布*的随机变量 $Z$，其密度函数为

$$p(z) = \begin{cases} 1 & \text{如果 } 0 \le z \le 1 \\ 0 & \text{其他情况。} \end{cases}$$

我们计算矩为

$$\langle Z \rangle = \int_0^1 z \cdot 1 \, dz = 1/2$$

$$\text{var}(Z) = \int_0^1 (z - 1/2)^2 \cdot 1 \, dz = 1/12.$$

由于我们在实际测量中处理的总体是无限的，显然均值和方差实际上永远无法精确得知。正如我们将在[第 2.3 节](#section-2.3)中讨论的，它们必须从可用数据中进行估计。

从方差的定义可以得出两个非常有用的恒等式（练习 1）：

$$\text{var}(Z) = \langle Z^2 \rangle - \langle Z \rangle^2$$
$$\text{var}(a_0 + a_1 Z) = a_1^2 \text{var}(Z).$$

### 2.1.3 随机向量

分布函数的概念可以扩展到多个随机变量。为方便起见，我们在以下讨论中仅考虑两个连续随机变量，但推广到任意数量的连续或离散随机变量是直接的。

设 $\mathbf{Z} = (Z_1, Z_2)^\top$ 为一个*随机向量*，即其分量为随机变量的向量。$\mathbf{Z}$ 的*联合分布函数*定义为

$$P(\mathbf{z}) = P(z_1, z_2) = \text{Pr}(Z_1 \le z_1 \text{ 且 } Z_2 \le z_2)$$

或者，用*联合密度函数* $p(z_1, z_2)$ 表示，

$$P(z_1, z_2) = \int_{-\infty}^{z_1} \int_{-\infty}^{z_2} p(t_1, t_2) dt_1 dt_2$$

反之，

$$p(z_1, z_2) = \frac{\partial^2}{\partial z_1 \partial z_2} P(z_1, z_2).$$

$Z_1$ 的*边缘分布函数*由下式给出

$$P_1(z_1) = P(z_1, \infty) = \int_{-\infty}^{z_1} \left[ \int_{-\infty}^{\infty} p(t_1, t_2) dt_2 \right] dt_1$$

$Z_2$ 的情况类似。*边缘密度*定义为

$$p_1(z_1) = \int_{-\infty}^{\infty} p(z_1, z_2) dz_2,$$

$p_2(z_2)$ 有类似的表达式。因此，要得到 $z_1$ 处的边缘密度值，我们需要在固定 $z_1$ 的情况下对 $z_2$ 的所有概率进行积分（求和）。

随机向量 $\mathbf{Z}$ 的均值是 $Z_1$ 和 $Z_2$ 均值的向量，

$$\langle \mathbf{Z} \rangle = \begin{pmatrix} \langle Z_1 \rangle \\ \langle Z_2 \rangle \end{pmatrix},$$

其中向量分量使用相应的边缘密度通过方程 (2.9) 计算。

接下来我们形式化统计独立性的概念。

**定义 2.4** 两个随机变量 $Z_1$ 和 $Z_2$ 被称为独立的，当它们的联合分布是其边缘分布的乘积时：

$$P(z_1, z_2) = P_1(z_1)P_2(z_2)$$

或者等价地，当它们的联合密度是其边缘密度的乘积时：

$$p(z_1, z_2) = p_1(z_1)p_2(z_2).$$

因此，对于两个独立随机变量乘积的均值，我们有

$$\langle Z_1 Z_2 \rangle = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} z_1 z_2 p(z_1, z_2) dz_1 dz_2$$
$$= \int_{-\infty}^{\infty} z_1 p_1(z_1) dz_1 \int_{-\infty}^{\infty} z_2 p_2(z_2) dz_2 = \langle Z_1 \rangle \langle Z_2 \rangle.$$

特别地，如果 $Z_1$ 和 $Z_2$ 具有相同的分布函数且均值为 $\langle Z \rangle$，则

$$\langle Z_1 Z_2 \rangle = \langle Z \rangle^2. \tag{2.19}$$

以下定理将定理 2.1 推广到随机向量（Freund, 1992）：

**定理 2.2** 设 $p_z(z_1, z_2)$ 为随机变量 $Z_1$ 和 $Z_2$ 的联合概率密度，函数 $y_1 = u_1(z_1, z_2)$ 和 $y_2 = u_2(z_1, z_2)$ 是偏可微的，并且在 $Z_1$ 和 $Z_2$ 范围内所有 $p(z_1, z_2) \neq 0$ 的值上表示一个一对一的变换。对于这些 $z_1$ 和 $z_2$ 值，方程可以唯一地解出 $z_1$ 和 $z_2$，得到 $z_1 = w_1(y_1, y_2)$ 和 $z_2 = w_2(y_1, y_2)$。对于相应的 $y_1$ 和 $y_2$ 值，随机变量 $Y_1 = u_1(Z_1, Z_2)$ 和 $Y_2 = u_2(Z_1, Z_2)$ 的联合概率密度由下式给出

$$p_y(y_1, y_2) = p_z(w_1(y_1, y_2), w_2(y_1, y_2))|\mathbf{J}|,$$

其中雅可比行列式 $\boldsymbol{J}$ 是偏导数的行列式

$$\boldsymbol{J} = \begin{vmatrix} \frac{\partial z_1}{\partial y_1} & \frac{\partial z_1}{\partial y_2} \\ \frac{\partial z_2}{\partial y_1} & \frac{\partial z_2}{\partial y_2} \end{vmatrix}.$$

随机变量 $Z_1$ 和 $Z_2$ 的*协方差*是它们实现值相互依赖程度的度量，定义为随机变量 $(Z_1 - \langle Z_1 \rangle)(Z_2 - \langle Z_2 \rangle)$ 的均值，即

$$\operatorname{cov}(Z_1, Z_2) = \langle (Z_1 - \langle Z_1 \rangle)(Z_2 - \langle Z_2 \rangle) \rangle. \tag{2.20}$$

它们的*相关系数*定义为

$$\rho_{12} = \frac{\operatorname{cov}(Z_1, Z_2)}{\sqrt{\operatorname{var}(Z_1)\operatorname{var}(Z_2)}}. \tag{2.21}$$

相关系数是无量纲的，且限制在 $-1 \le \rho_{12} \le 1$ 的值范围内。如果 $|\rho_{12}| = 1$，则 $Z_1$ 和 $Z_2$ 是*线性相关的*。协方差定义的两个简单推论是

$$\begin{aligned} \operatorname{cov}(Z_1, Z_2) &= \langle Z_1 Z_2 \rangle - \langle Z_1 \rangle \langle Z_2 \rangle \\ \operatorname{cov}(Z_1, Z_1) &= \operatorname{var}(Z_1). \end{aligned} \tag{2.22}$$

表示随机向量分量的方差和协方差的一种便捷方式是使用*方差-协方差矩阵*。设 $\boldsymbol{a} = (a_1, a_2)^\top$ 为任意常数向量。则根据前面的定义，随机变量 $\boldsymbol{a}^\top \boldsymbol{Z} = a_1 Z_1 + a_2 Z_2$ 的方差为

$$\begin{aligned} \operatorname{var}(\boldsymbol{a}^\top \boldsymbol{Z}) &= \operatorname{cov}(a_1 Z_1 + a_2 Z_2, a_1 Z_1 + a_2 Z_2) \\ &= a_1^2 \operatorname{var}(Z_1) + a_1 a_2 \operatorname{cov}(Z_1, Z_2) + a_1 a_2 \operatorname{cov}(Z_2, Z_1) + a_2^2 \operatorname{var}(Z_2) \\ &= (a_1, a_2) \begin{pmatrix} \operatorname{var}(Z_1) & \operatorname{cov}(Z_1, Z_2) \\ \operatorname{cov}(Z_2, Z_1) & \operatorname{var}(Z_2) \end{pmatrix} \begin{pmatrix} a_1 \\ a_2 \end{pmatrix}. \end{aligned}$$

上述方程中的矩阵就是方差-协方差矩阵，*通常用符号 $\boldsymbol{\Sigma}$ 表示，

$$\boldsymbol{\Sigma} = \begin{pmatrix} \operatorname{var}(Z_1) & \operatorname{cov}(Z_1, Z_2) \\ \operatorname{cov}(Z_2, Z_1) & \operatorname{var}(Z_2) \end{pmatrix}. \tag{2.23}$$

因此，我们有

$$\operatorname{var}(\boldsymbol{a}^\top \boldsymbol{Z}) = \boldsymbol{a}^\top \boldsymbol{\Sigma} \boldsymbol{a}. \tag{2.24}$$

注意，由于 $\operatorname{cov}(Z_1, Z_2) = \operatorname{cov}(Z_2, Z_1)$，$\boldsymbol{\Sigma}$ 是一个对称矩阵。此外，由于 $\boldsymbol{a}$ 是任意的，并且任何随机变量的方差（通常）是正的，$\boldsymbol{\Sigma}$ 也是正定的，参见定义 1.1。

*为简洁起见，从现在起我们将简单地称其为*协方差矩阵*。

协方差矩阵可以写成外积的形式：

$$\boldsymbol{\Sigma} = \langle (\boldsymbol{Z} - \langle\boldsymbol{Z}\rangle)(\boldsymbol{Z} - \langle\boldsymbol{Z}\rangle)^\top \rangle = \langle\boldsymbol{Z}\boldsymbol{Z}^\top\rangle - \langle\boldsymbol{Z}\rangle\langle\boldsymbol{Z}\rangle^\top, \quad (2.25)$$

这一点很容易验证。实际上，如果 $\langle\boldsymbol{Z}\rangle = \mathbf{0}$，我们可以简单地写成

$$\boldsymbol{\Sigma} = \langle\boldsymbol{Z}\boldsymbol{Z}^\top\rangle. \quad (2.26)$$

*相关矩阵* $\boldsymbol{R}$ 与*协方差矩阵*类似，只是每个矩阵元素 $(\boldsymbol{\Sigma})_{ij}$ 都除以 $\sqrt{\text{var}(Z_i)\text{var}(Z_j)}$，如公式 (2.21) 所示：

$$\boldsymbol{R} = \begin{pmatrix} 1 & \rho_{12} \\ \rho_{21} & 1 \end{pmatrix} = \begin{pmatrix} 1 & \frac{\text{cov}(Z_1, Z_2)}{\sqrt{\text{var}(Z_1)\text{var}(Z_2)}} \\ \frac{\text{cov}(Z_2, Z_1)}{\sqrt{\text{var}(Z_1)\text{var}(Z_2)}} & 1 \end{pmatrix}, \quad (2.27)$$

其中 $\rho_{12} = \rho_{21}$ 是 $Z_1$ 和 $Z_2$ 的相关系数。

### 2.1.4 正态分布

随机变量通常可以很好地用*正态*或*高斯密度函数*来描述

$$p(z) = \frac{1}{\sqrt{2\pi}\sigma} \exp\left(-\frac{1}{2\sigma^2}(z - \mu)^2\right), \quad (2.28)$$

其中 $-\infty < \mu < \infty$ 且 $\sigma^2 > 0$。在这种情况下，由公式 (2.9) 和公式 (2.12) 可得

$$\langle Z\rangle = \mu, \quad \text{var}(Z) = \sigma^2.$$

这通常简写为

$$Z \sim \mathcal{N}(\mu, \sigma^2).$$

如果 $Z$ 服从正态分布，那么*标准化随机变量* $(Z - \mu)/\sigma$ 服从均值为零、方差为1的*标准正态分布* $\Phi(z)$

$$\Phi(z) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^z \exp(-t^2/2) dt = \int_{-\infty}^z \phi(t) dt, \quad (2.29)$$

其中*标准正态密度* $\phi(t)$ 由下式给出

$$\phi(t) = \frac{1}{\sqrt{2\pi}} \exp(-t^2/2). \quad (2.30)$$

由于正态分布函数 $\Phi(z)$ 无法用简单的解析函数表示，因此它被制成了表格（当然现在通常由软件程序或函数来近似计算）。由密度函数的对称性可知

$$\Phi(-z) = 1 - \Phi(z), \quad (2.31)$$

因此只需给出 $z \geq 0$ 的表格（函数）即可。注意

$$P(z) = \Pr(Z \leq z) = \Pr\left(\frac{Z - \mu}{\sigma} \leq \frac{z - \mu}{\sigma}\right) = \Phi\left(\frac{z - \mu}{\sigma}\right), \quad (2.32)$$

因此，任何正态分布随机变量的值都可以从表中读出。

以下两个重要定理的证明见 Freund (1992)。

### 定理 2.3

（可加性）*如果随机变量 $Z_1, Z_2 \dots Z_m$ 相互独立（见定义 2.4）且服从正态分布，那么线性组合*

$$a_1 Z_1 + a_2 Z_2 + \dots + a_m Z_m$$

*也服从正态分布，其矩为*

$$\mu = a_1 \mu_1 + a_2 \mu_2 + \dots + a_m \mu_m, \quad \sigma^2 = a_1^2 \sigma_1^2 + a_2^2 \sigma_2^2 + \dots a_m^2 \sigma_m^2.$$

### 定理 2.4

（中心极限定理）*如果随机变量 $Z_1, Z_2 \dots Z_m$ 相互独立且同分布，均值为 $\mu$，方差为 $\sigma^2$，那么随机变量*

$$\frac{1}{\sigma \sqrt{m}} \sum_{i=1}^m (Z_i - \mu) = \frac{\bar{Z} - \mu}{\sigma / \sqrt{m}}$$

其中 $\bar{Z} = (1/m) \sum_i Z_i$，在 $m \to \infty$ 的极限下服从标准正态分布。

定理 2.3 意味着，如果 $Z_i$，$i = 1 \dots m$，是从一个均值为 $\mu$、方差为 $\sigma^2$ 的总体中抽取的随机样本，那么样本均值（见第 2.2 节）

$$\bar{Z} = \frac{1}{m} \sum_{i=1}^m Z_i \, ,$$

服从均值为 $\mu$、方差为 $\sigma^2/m$ 的正态分布（练习 6）。另一方面，定理 2.4 证明了即使 $Z_i$ 不服从正态分布，对于大的 $m$，也可以用均值为 $\mu$、方差为 $\sigma^2/m$ 的正态分布来近似均值 $\bar{Z}$ 的分布。

作为中心极限定理的一个示例，以下代码：

```python
import numpy as np
import matplotlib.pyplot as plt
r = np.random.rand(10000, 12)
array = np.sum(r, 1)
p = plt.hist(array, bins=12)
```

![12个均匀分布随机数之和的直方图。](img/906c77cfcabe075f5091d91461511e4a_63_0.png)

**图 2.1**
12个均匀分布随机数之和的直方图。

计算了 10,000 个 $m = 12$ 个在区间 $[0, 1]$ 上均匀分布的随机数之和，并绘制了它们的直方图；见图 2.1。注意使用了 NumPy 函数 `np.sum(r, 1)`，它沿二维 NumPy 数组 `r` 的第二维（维度从 0 开始编号）求和，即沿其列索引求和。该直方图非常接近正态分布。

### 2.1.5 伽马分布及其衍生分布

如果一个随机变量 $Z$ 的概率密度函数由下式给出，则称其服从*伽马分布*

$$p_{G;\alpha,\beta}(z) = \begin{cases} \frac{1}{\beta^\alpha\Gamma(\alpha)}z^{\alpha-1}e^{-z/\beta} & \text{for } z > 0 \\ 0 & \text{elsewhere}, \end{cases} \quad (2.33)$$

其中 $\alpha > 0$ 且 $\beta > 0$，*伽马函数* $\Gamma(\alpha)$ 由下式给出

$$\Gamma(\alpha) = \int_0^\infty z^{\alpha-1}e^{-z}dz, \quad \alpha > 0. \quad (2.34)$$

伽马函数具有递归性质

$$\Gamma(\alpha) = (\alpha - 1)\Gamma(\alpha - 1), \quad \alpha > 1,$$

并推广了阶乘的概念；见练习 7。容易证明（练习 8(a)）伽马分布的均值和方差为

$$\mu = \alpha\beta, \quad \sigma^2 = \alpha\beta^2. \tag{2.35}$$

*正则不完全伽马函数*是

$$\gamma(\alpha, z) = \frac{1}{\Gamma(\alpha)} \int_0^z t^{\alpha-1} e^{-t} dt \tag{2.36}$$

必须通过数值方法近似计算。

伽马分布的一个特例出现在 $\alpha = 1$ 时。由于 $\Gamma(1) = \int_0^\infty e^{-z} dz = 1$，我们得到*指数分布*，其密度函数为

$$p_{E;\beta}(z) = \begin{cases} \frac{1}{\beta} e^{-z/\beta} & \text{for } z > 0 \\ 0 & \text{elsewhere} \end{cases} \tag{2.37}$$

其中 $\beta > 0$。根据公式 (2.35)，指数分布的均值为 $\beta$，方差为 $\beta^2$。此外，我们有（练习 8(b)）以下定理：

### 定理 2.5

*如果随机变量 $Z_1, Z_2 \dots Z_m$ 相互独立且服从公式 (2.37) 所示的指数分布，那么随机变量 $Z = \sum_{i=1}^m Z_i$ 服从参数为 $\alpha = m$ 的伽马分布。*

该定理的一个直接推论是，如果随机变量 $Z_1$ 和 $Z_2$ 分别服从参数为 $\alpha = m$ 和 $\alpha = n$、且 $\beta$ 值相同的伽马分布，那么 $Z_1 + Z_2$ 服从参数为 $\alpha = m + n, \beta$ 的伽马分布。也就是说，$Z_1 + Z_2$ 可以表示为 $m + n$ 个参数为 $\beta$ 的指数分布随机变量之和；另见下文定理 2.7。

具有 $m$ 个自由度的*卡方分布*是伽马分布的另一个特例。我们通过令 $\beta = 2$ 和 $\alpha = m/2$ 得到其密度函数，即

$$p_{\chi^2;m}(z) = \begin{cases} \frac{1}{2^{m/2}\Gamma(m/2)} z^{(m-2)/2} e^{-z/2} & \text{for } z > 0 \\ 0 & \text{otherwise.} \end{cases} \tag{2.38}$$

由此可知，卡方分布的均值为 $\mu = m$，方差为 $\sigma^2 = 2m$。可以很容易地证明（练习 3），相应的概率分布可以用不完全伽马函数公式 (2.36) 表示为

$$P_{\chi^2;m}(z) = \frac{1}{2^{m/2}\Gamma(m/2)} \int_0^z x^{(m-2)/2} e^{-x/2} dx = \gamma(m/2, z/2). \tag{2.39}$$

请读者在练习 4 中证明以下定理的一个特例。

### 定理 2.6

如果随机变量 $Z_i$，$i = 1 \dots m$，相互独立且服从标准正态分布（即均值为 0，方差为 1），那么随机变量 $Z = \sum_{i=1}^m Z_i^2$ 服从具有 $m$ 个自由度的卡方分布。

可以使用 Python 函数 `scipy.stats.chi2.cdf()` 计算卡方概率分布函数，或使用 `scipy.stats.chi2.ppf()` 计算其分位数（给定 $P_{\chi^2;m}(z)$ 时的 $z$ 值）。它们可以通过 `scipy.stats` 包导入。Scipy 统计包还提供了函数 `chi2.pdf()` 来计算卡方概率*密度*函数。这里我们在 Jupyter notebook 中应用它来生成图 2.2 所示的图表。

```python
import scipy.stats as st

z = np.linspace(1,20,200)
ax = plt.subplot(111)
for i in range(1,6):
    ax.plot(z,st.chi2.pdf(z,i),label = str(i))
ax.legend()
```

伽马分布和指数分布对于第 5 章中 SAR 斑点噪声的表征至关重要。卡方分布则在第 9 章的迭代变化检测算法 IR-MAD 中扮演核心角色。

最后，我们提及*贝塔分布*，其概率密度函数仅在零和一之间有定义：

$$p_{B:\alpha,\beta}(z) = \frac{1}{B(\alpha,\beta)} z^{\alpha-1}(1-z)^{\beta-1}, \quad 0 \le z \le 1, \alpha > 0, \beta > 0, \quad (2.40)$$

其中*贝塔函数* $B(\alpha,\beta)$ 由下式给出

$$B(\alpha,\beta) = \frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}. \quad (2.41)$$

以下结果（练习 9）将在第 9 章讨论顺序 SAR 变化检测算法时发挥作用：

### 定理 2.7

如果随机变量 $X$ 和 $Y$ 相互独立，且分别服从参数为 $(m,\beta)$ 和 $(n,\beta)$ 的伽马分布，那么随机变量 $S = X + Y$ 和 $U = X/(X + Y)$ 相互独立。此外，$S$ 服从参数为 $(m+n,\beta)$ 的伽马分布，而 $U$ 服从参数为 $(m,n)$ 的贝塔分布。

## 2.2 参数估计

在介绍了随机变量的分布函数之后，问题就变成了如何从观测数据中估计表征这些分布的参数，其中最重要的是它们的均值、方差和协方差。

### 2.2.1 随机样本

考虑一个多光谱图像及其内部的一个特定土地覆盖类别。我们可以选择属于该类别的 $n$ 个像素，并用它们来估计底层分布的矩。该分布不仅由测量噪声、大气扰动等决定，还由表征土地覆盖类别本身的反射率分布决定。例如，图 2.3 显示了一个感兴趣区域（ROI），标记了图 1.1 中 ASTER 图像内的一片混合林区。回想一下，ASTER 场景是在 2007 年 5 月 1 日获取的，我们可以使用以下脚本从 GEE 数据档案中提取相应的直方图：

```python
import ee
ee.Initialize()
im = ee.Image(ee.ImageCollection('ASTER/AST_L1T_003')
    .filterBounds(ee.Geometry.Point([6.5,50.9]))
    .filterDate('2007-04-30','2007-05-02')
    .first())
    .select('B3N')
roi = ee.Geometry.Polygon(
    [[6.382713317871094,50.90736285477543],
     [6.3961029052734375,50.90130070888041],
     [6.4015960693359375,50.90519789328594],
     [6.388206481933594,50.91169247570916],
     [6.382713317871094,50.90736285477543]])
sample = im.sample(roi,scale=15)
          .aggregate_array('B3N').getInfo()
p = plt.hist(sample,bins=20)
```

图 1.1 中 ASTER 图像 3N 波段在掩膜下的观测直方图如图 2.4 所示。宽泛地说，它是一个正态分布。因此，这些被掩膜的观测值可用于计算描述混合林土地覆盖的随机变量的近似均值和方差。

**图 2.3**
覆盖混合林区域的感兴趣区域。该多边形是在 GEE 代码编辑器中设置的。

**图 2.4**
图 2.3 中 ROI 内 ASTER 图像 3N 波段像素的直方图。

更正式地说，令 $Z_1, Z_2 \dots Z_m$ 为独立随机变量，它们都具有相同的分布函数 $P(z)$，均值为 $\langle Z \rangle$，方差为 $\text{var}(Z)$。这些随机变量被称为该分布的*样本*，并且是*独立同分布*（i.i.d.）的。它们的任何函数都称为*样本函数*，其本身也是一个随机变量。构成图 2.4 的像素强度是对应于混合林土地覆盖类别的某个分布样本的特定实现。就我们当前的目的而言，感兴趣的样本函数是那些可用于估计分布 $P(z)$ 的均值和方差的函数。这些是*样本均值*

$$\bar{Z} = \frac{1}{m} \sum_{i=1}^{m} Z_i \qquad (2.42)$$

和*样本方差*

$$S = \frac{1}{m-1} \sum_{i=1}^{m} (Z_i - \bar{Z})^2. \qquad (2.43)$$

这两个样本函数也称为*无偏估计量*，因为它们的期望值等于 $P(z)$ 的相应矩，即，

$$\langle \bar{Z} \rangle = \langle Z \rangle \qquad (2.44)$$

和

$$\langle S \rangle = \text{var}(Z). \qquad (2.45)$$

第一个结果，公式 (2.44)，是直接得出的：

$$\langle \bar{Z} \rangle = \frac{1}{m} \sum_i \langle Z_i \rangle = \frac{1}{m} m \langle Z \rangle = \langle Z \rangle.$$

为了证明公式 (2.45) 成立，考虑

$$(m-1)S = \sum_i (Z_i - \bar{Z})^2 = \sum_i \left( Z_i^2 - 2Z_i\bar{Z} - \bar{Z}^2 \right)$$
$$= \sum_i Z_i^2 - 2m\bar{Z}^2 + m\bar{Z}^2.$$

因此，

$$(m-1)S = \sum_i Z_i^2 - m\bar{Z}^2 = \sum_i Z_i^2 - m \frac{1}{m^2} \left( \sum_i Z_i \right) \left( \sum_i Z_i \right).$$

展开求和的乘积得到

$$(m-1)S = \sum_i Z_i^2 - \frac{1}{m} \sum_i Z_i^2 - \frac{1}{m} \sum_{i \neq i'} Z_i Z_{i'}.$$

但是 $Z_i$ 和 $Z_{i'}$ 是独立的随机变量；参见定义 2.4 和公式 (2.19)，因此

$$\langle Z_i Z_{i'} \rangle = \langle Z \rangle^2.$$

因此，由于上面的双重求和有 $m(m-1)$ 项，

$$(m-1)\langle S \rangle = m\langle Z^2 \rangle - \frac{1}{m} m\langle Z^2 \rangle - \frac{1}{m} m(m-1)\langle Z \rangle^2$$

或

$$\langle S \rangle = \langle Z^2 \rangle - \langle Z \rangle^2 = \text{var}(Z).$$

因此可以看出，样本方差定义中的分母 $(m-1)$ 是无偏估计协方差矩阵所必需的，并且是由于定义中使用了样本均值 $\bar{Z}$ 而非分布均值 $\langle Z \rangle$ 所致。我们将在 2.4 节中遇到的*最大似然法*将导致相同的样本均值，但会得到一个略有不同的样本方差估计量。

### 2.2.2 样本分布与区间估计

由定理 2.3 可知，对于 $Z_i \sim \mathcal{N}(\mu, \sigma^2)$，样本均值 $\bar{Z} = \sum_i Z_i/m$ 服从均值为 $\mu$、方差为 $\sigma^2/m$ 的正态分布。对于样本方差，我们有（Freund, 1992）以下定理：

## 定理 2.8

如果 $S$ 是从均值为 $\mu$、方差为 $\sigma^2$ 的正态分布总体中抽取的随机样本 $Z_i, i = 1 \dots m$ 的样本方差

$$S = \frac{1}{m-1} \sum_{i=1}^{m} (Z_i - \bar{Z})^2$$

那么随机变量

$$(m-1)S/\sigma^2$$

与 $\bar{Z}$ 独立，并且服从自由度为 $m-1$ 的卡方分布。

公式 (2.42) 和 (2.43) 中的估计量被称为*点估计量*，因为它们的实现涉及实数。任何分布参数的估计值当然会与真实值不同。通常，人们更倾向于引用一个区间，在该区间内，以某种指定的置信度，真实值将位于其中。

举一个重要的例子，再次考虑一个服从 $\mathcal{N}(\mu, \sigma^2)$ 分布的随机样本 $Z_1 \dots Z_m$。那么

$$\bar{Z} \sim \mathcal{N}(\mu, \sigma^2/m),$$

并且样本均值的方差与样本大小 $m$ 成反比减小。此外，$(\bar{Z} - \mu)/(\sigma/\sqrt{m})$ 服从标准正态分布。因此，对于任何 $t > 0$，并结合公式 (2.31)，

$$\Pr\left(-t < \frac{\bar{Z} - \mu}{\sigma/\sqrt{m}} \le t\right) = \Phi(t) - \Phi(-t) = 2\Phi(t) - 1.$$

这可以写成以下形式

$$\Pr\left(\bar{Z} - t \frac{\sigma}{\sqrt{m}} \le \mu < \bar{Z} + t \frac{\sigma}{\sqrt{m}}\right) = 2\Phi(t) - 1.$$

因此，我们可以说，*随机区间*

$$\left(\bar{Z} - t \frac{\sigma}{\sqrt{m}}, \bar{Z} + t \frac{\sigma}{\sqrt{m}}\right)$$

覆盖未知均值 $\mu$ 的概率是 $2\Phi(t)-1$。一旦获得了随机区间的实现并报告出来，即通过将 $\bar{Z}$ 的一个实现代入公式 (2.46)，那么 $\mu$ 要么在其中，要么不在其中。因此，人们不能再恰当地谈论概率。相反，通常会给出报告区间的*置信度*，并用一个（通常很小的）量 $\alpha$ 来表示，其定义为

$$1 - \alpha = 2\Phi(t) - 1.$$

这根据以下公式确定了公式 (2.46) 中要使用的 $t$ 值

$$\Phi(t) = 1 - \alpha/2. \qquad (2.47)$$

对于给定的 $\alpha$，可以从正态分布表中读取 $t$。然后可以说，该区间*以 $1 - \alpha$ 的置信度覆盖未知参数 $\mu$*。

我们可以类似地为估计方差 $S$ 推导一个置信区间。对于一个具有 $m$ 个自由度的卡方分布的随机变量 $Z$，定义 $\chi^2_{\alpha;m}$ 为

$$\Pr(Z \geq \chi^2_{\alpha;m}) = \alpha$$

那么由定理 2.8，

$$\Pr\left(\chi^2_{1-\alpha/2;m-1} < \frac{(m-1)S}{\sigma^2} < \chi^2_{\alpha/2;m-1}\right) = 1 - \alpha$$

或

$$\Pr\left(\frac{(m-1)S}{\chi^2_{\alpha/2;m-1}} < \sigma^2 < \frac{(m-1)S}{\chi^2_{1-\alpha/2;m-1}}\right) = 1 - \alpha.$$

因此我们可以说，如果 $s$ 是来自正态总体的大小为 $m$ 的随机样本的估计方差（$S$ 的实现），那么

$$\frac{(m-1)s}{\chi^2_{\alpha/2;m-1}} < \sigma^2 < \frac{(m-1)s}{\chi^2_{1-\alpha/2;m-1}}$$

是 $\sigma^2$ 的一个 $1 - \alpha$ 置信区间。

以下 Python 脚本计算了 $m = 1000$ 的均匀分布随机样本的 95% 均值和方差置信区间：

```python
from scipy.stats import norm, chi2

def x2(a,m):
    return chi2.ppf(1-a,m)

m = 1000
a = 0.05
g = np.random.random(m)
gbar = np.sum(g)/m
s = np.sum((g-gbar)**2)/(m-1)
print('sample variance: %f'%s)
lower = (m-1)*s/x2(a/2,m-1)
upper = (m-1)*s/x2(1-a/2,m-1)
print('%i percent confidence interval: (%f, %f)'
      %(int((1-a)*100), lower, upper))
print('sample mean: %f'%gbar)
t = norm.ppf(1-a/2)
```

sigma = np.sqrt(s)
lower = gbar-t*sigma/np.sqrt(m)
upper = gbar+t*sigma/np.sqrt(m)
print('%i percent confidence interval: (%f, %f)' \n      % (int((1-a)*100), lower, upper))

结果如下：

```
sample variance: 0.083693
95 percent confidence interval: (0.076813, 0.091546)
sample mean: 0.508182
95 percent confidence interval: (0.490251, 0.526112)
```

根据中心极限定理，当 $m \to \infty$ 时，均值趋近于0.5，方差趋近于1/12 = 0.08333；参见[第2.1.2节](#section-2.1.2)。

## 2.3 多元分布

与连续随机变量类似，连续随机向量 $\boldsymbol{Z} = (Z_1, Z_2)^\top$ 通常被假设由一个*二元正态密度函数* $p(\boldsymbol{z})$ 描述，其形式为

$$p(\boldsymbol{z}) = \frac{1}{(2\pi)^{N/2} \sqrt{|\boldsymbol{\Sigma}|}} \exp\left(-\frac{1}{2}(\boldsymbol{z} - \boldsymbol{\mu})^\top \boldsymbol{\Sigma}^{-1} (\boldsymbol{z} - \boldsymbol{\mu})\right), \quad (2.48)$$

其中 $N = 2$。对于 $N > 2$，同样的定义适用，我们称之为*多元正态密度函数*。均值向量 $\langle \boldsymbol{Z} \rangle$ 是 $\boldsymbol{\mu}$，协方差矩阵是 $\boldsymbol{\Sigma}$。这通过以下记法表示：

$$\boldsymbol{Z} \sim \mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\Sigma}).$$

我们有以下重要结果（再次参见 Freund (1992)）：

> **定理 2.9**
> *如果两个随机变量 $Z_1, Z_2$ 具有二元正态分布，那么它们独立当且仅当 $\rho_{12} = 0$，即当且仅当它们不相关。*

一般来说，零相关并不意味着两个随机变量独立。然而，这个定理指出，如果变量是正态分布的，那么零相关确实意味着独立。

*复高斯随机变量* $Z = X + iY$ 是一个复随机变量，其实部和虚部是二元正态分布的。在某些假设下（Goodman, 1963），多元分布的实值形式，即方程 (2.48)，可以直接推广到复随机向量的领域。特别地，假设复随机向量每个分量的实部和虚部不相关且具有相等的方差，尽管不同分量的实部和虚部可以相关。正如我们将在第5章看到的，这与SAR幅度数据的特性密切相关。零均值复随机向量 $\mathbf{Z}$ 的复协方差矩阵，类似于方程 (2.26)，由下式给出：

$$\mathbf{\Sigma} = \langle \mathbf{Z}\mathbf{Z}^{\dagger} \rangle, \tag{2.49}$$

其中 $\dagger$ 表示第1章和附录A中定义的共轭转置。注意 $\mathbf{\Sigma}$ 是埃尔米特矩阵且半正定（参见第1章练习9）。如果复随机向量 $\mathbf{Z}$ 的密度函数为

$$p(\mathbf{z}) = \frac{1}{\pi^N |\mathbf{\Sigma}|} \exp(-\mathbf{z}^{\dagger} \mathbf{\Sigma}^{-1} \mathbf{z}), \tag{2.50}$$

则称其为*复多元正态分布*，具有零均值和协方差矩阵 $\mathbf{\Sigma}$。

这通过记法 $\mathbf{Z} \sim \mathcal{N}_C(\mathbf{0}, \mathbf{\Sigma})$ 表示。

### 2.3.1 向量样本函数与数据矩阵

在我们的语境中，随机向量将始终表示遥感图像中的像素观测向量。感兴趣的样本函数，与标量情况一样，是那些可用于估计联合分布 $P(\mathbf{z})$ 的向量均值和协方差矩阵的函数，即*向量样本均值*

$$\bar{\mathbf{Z}} = \frac{1}{m} \sum_{\nu=1}^{m} \mathbf{Z}(\nu) \tag{2.51}$$

和*样本协方差矩阵*

$$\mathbf{S} = \frac{1}{m-1} \sum_{\nu=1}^{m} (\mathbf{Z}(\nu) - \bar{\mathbf{Z}})(\mathbf{Z}(\nu) - \bar{\mathbf{Z}})^{\top}. \tag{2.52}$$

这两个样本函数是无偏估计量，因为再次与标量情况一样，它们的期望值等于 $P(\mathbf{z})$ 的相应参数，即

$$\langle \bar{\mathbf{Z}} \rangle = \langle \mathbf{Z} \rangle \tag{2.53}$$

和

$$\langle \mathbf{S} \rangle = \mathbf{\Sigma}. \tag{2.54}$$

*从现在起，我们将倾向于使用希腊字母 $\nu$ 来索引随机向量及其观测值。*

假设我们进行了独立同分布观测 $\boldsymbol{z}(\nu)$，$\nu = 1 \dots m$。它们可以排列成一个 $m \times N$ 矩阵 $\mathcal{Z}$，其中每个 $N$ 分量的观测向量构成一行，即

$$\mathcal{Z} = \begin{pmatrix} \boldsymbol{z}(1)^\top \ \boldsymbol{z}(2)^\top \ \vdots \ \boldsymbol{z}(m)^\top \end{pmatrix}, \qquad (2.55)$$

正如第1.3.4节所提到的，这是一个非常有用的构造，称为*数据矩阵*。（Mardia等人 (1979) 完全用数据矩阵来解释多元统计理论！）选择花体字体是为了避免与随机向量 $\boldsymbol{Z}$ 混淆。样本均值向量 $\bar{\boldsymbol{Z}}$ 的无偏估计 $\bar{\boldsymbol{z}}$ 就是数据矩阵 $\mathcal{Z}$ 的列均值向量。它可以方便地写成

$$\bar{\boldsymbol{z}} = \frac{1}{m} \mathcal{Z}^\top \mathbf{1}_m, \qquad (2.56)$$

其中 $\mathbf{1}_m$ 表示一个由 $m$ 个1组成的列向量。如果减去了列均值，则称数据矩阵是*列中心化的*，在这种情况下，协方差矩阵 $\boldsymbol{\Sigma}$ 的一个无偏估计 $\boldsymbol{s}$ 由下式给出：

$$\boldsymbol{s} = \frac{1}{m-1} \mathcal{Z}^\top \mathcal{Z}. \qquad (2.57)$$

注意，转置的顺序相对于方程 (2.26) 是相反的，因为观测值存储为行。矩阵乘法规则，方程 (1.14)，处理了所有观测值的求和，因此只需除以 $m-1$ 即可得到所需的估计。如果 $\boldsymbol{d}$ 是以 $\boldsymbol{s}$ 的对角元素为对角元素的对角矩阵，

$$(d)_{ij} = \begin{cases} (s)_{ij} & \text{for } i = j \ 0 & \text{otherwise,} \end{cases}$$

那么相关矩阵 $\boldsymbol{R}$（参见方程2.27）的一个无偏估计 $\boldsymbol{r}$ 由下式给出（练习13）：

$$\boldsymbol{r} = \boldsymbol{d}^{-1/2} \boldsymbol{s} \boldsymbol{d}^{-1/2}. \qquad (2.58)$$

例如，对于存储在数值Python矩阵 `Z` 中的列中心化数据矩阵，协方差和相关矩阵可以编码为

```
s = Z.T*Z/(Z.shape[0]-1)
d = np.mat(np.diag(np.sqrt(np.diag(s))))
r = d.I*s*d.I
```

**清单 2.1：用于临时均值法的Python对象类。**

```python
class Cpm(object):
    '''Provisional means algorithm'''
    def __init__(self,N):
        self.mn = np.zeros(N)
        self.cov = np.zeros((N,N))
        self.sw = 0.0000001

    def update(self,Xs,Ws=None):
        lngth = len(np.shape(Xs))
        if lngth==2:
            n,N = np.shape(Xs)
        else:
            N = len(Xs)
            n = 1
        if Ws is None:
            Ws = np.ones(n)
        sw = ctypes.c_double(self.sw)
        mn = self.mn
        cov = self.cov
        provmeans(Xs,Ws,N,n,ctypes.byref(sw),mn,cov)
        self.sw = sw.value
        self.mn = mn
        self.cov = cov

    def covariance(self):
        c = np.mat(self.cov/(self.sw-1.0))
        d = np.diag(np.diag(c))
        return c + c.T - d

    def means(self):
        return self.mn
```

### 2.3.2 临时均值

在第1章中，给出了一个Python脚本，它通过采样图像的*所有*像素来估计图像的协方差矩阵。正如我们将在后续章节中看到的，这个操作对于多光谱图像的许多有用变换是必需的。然而，对于大型数据集，这可能变得不切实际，因为它要求图像数组完全存储在内存中。一个替代方案是使用迭代算法，一次读取和处理图像的一小部分。我们在这里描述的过程被称为*临时均值法*，我们以一种包含对每个样本进行加权可能性的形式给出它。

令 $g(\nu) = (g_1(\nu), g_2(\nu) \dots g_N(\nu))^\top$ 表示来自具有某个分布函数 $P(g)$ 的 $N$ 波段多光谱图像的第 $\nu$ 个样本。设 $\nu = 0$并定义以下量及其初始值：

$$\bar{g}_k(\nu = 0) = 0, \quad k = 1 \dots N$$
$$c_{k\ell}(\nu = 0) = 0, \quad k, \ell = 1 \dots N.$$

第 $\nu+1$ 次观测被赋予权重 $w_{\nu+1}$，我们定义更新常数

$$r_{\nu+1} = \frac{w_{\nu+1}}{\sum_{\nu'=1}^{\nu+1} w_{\nu'}}.$$

每个新的观测值 $\mathbf{g}(\nu + 1)$ 都会导致以下更新：

$$\bar{g}_k(\nu + 1) = \bar{g}_k(\nu) + (g_k(\nu + 1) - \bar{g}_k(\nu))r_{\nu+1}$$
$$c_{k\ell}(\nu + 1) = c_{k\ell}(\nu) + w_{\nu+1}(g_k(\nu + 1) - \bar{g}_k(\nu))(g_\ell(\nu + 1) - \bar{g}_\ell(\nu))(1 - r_{\nu+1}).$$

那么，在 $m$ 次观测之后，$\bar{\mathbf{g}}(m) = (\bar{g}_1(m) \dots \bar{g}_N(m))^\top$ 是（加权）样本均值（公式 (2.51)）的一个实现，而 $c_{k\ell}(m)$ 是（加权）样本协方差矩阵（公式 (2.52)）的第 $(k, \ell)$ 个元素的一个实现。

为了说明这个方法给出了期望的结果，考虑对所有 $\nu$ 都有 $w_\nu = 1$ 的情况。前两个均值是

$$\bar{g}_k(1) = 0 + (g_k(1) - 0) \cdot 1 = g_k(1)$$
$$\bar{g}_k(2) = g_k(1) + (g_k(2) - g_k(1)) \cdot \frac{1}{2} = \frac{g_k(1) + g_k(2)}{2}$$

正如预期的那样。前两个交叉乘积是

$$c_{k\ell}(1) = 0 + (g_k(1) - 0)(g_\ell(1) - 0)(1 - 1) = 0$$
$$c_{k\ell}(2) = 0 + (g_k(2) - g_k(1))(g_\ell(2) - g_\ell(1))(1 - 1/2)$$
$$= \frac{1}{2}(g_k(2) - g_k(1))(g_\ell(2) - g_\ell(1))$$
$$= \frac{1}{2-1} \sum_{\nu=1}^{2} \left( g_k(\nu) - \frac{g_k(1) + g_k(2)}{2} \right) \left( g_\ell(\nu) - \frac{g_\ell(1) + g_\ell(2)}{2} \right)$$

同样符合预期。

清单 2.1 展示了 Python 类 `Cpm`，它是 `auxil` 包的一部分。`update()` 方法接受多光谱图像的一行数据（以数据矩阵 `Xs` 的形式），以及可选的权重 `Ws`。第 20 行调用的 `provmeans` 函数是用 C 语言编写的，并通过 Python 的 `ctypes` 包访问。它遍历 `Xs` 数组中的像素，在过程中更新均值 `self.mn` 和协方差数组 `self.cov` 的上三角部分。因此，我们可以如下计算 ASTER 图像 VNIR 波段的协方差矩阵：

多元分布

55

```
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly
import auxil.auxil1 as auxil

gdal.AllRegister()
infile = 'imagery/AST_20070501.tif'
inDataset = gdal.Open(infile,GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize
Xs = np.zeros((cols,3))
cpm = auxil.Cpm(3)
rasterBands=[inDataset.GetRasterBand(k+1)
            for k in range(3)]
for row in range(rows):
    for k in range(3):
        Xs[:,k]=rasterBands[k].ReadAsArray(0,row,cols,1)
    cpm.update(Xs)
print cpm.covariance()
```

输出结果与第 1.3.4 节相同，除了微小的舍入误差：

```
[[  407.13229638  442.18038333  -78.32374081]
 [  442.18038333  493.57036037 -120.6419761 ]
 [  -78.32374081 -120.6419761   438.95704379]]
```

### 2.3.3 实数与复数多元样本分布

为了进行区间估计和假设检验，以及图像分类和变化检测，我们不仅需要样本向量估计量，还需要它们的分布。我们从第 2.1.4 节的定理 2.3 得出结论：$m$ 个服从正态分布的样本 $Z_i \sim \mathcal{N}(\mu, \sigma^2)$ 的均值

$$\bar{Z} = \frac{1}{m} \sum_{i=1}^{m} Z_i,$$

服从均值为 $\mu$、方差为 $\sigma^2/m$ 的正态分布。类似地，根据定理 2.8，$(m-1)S/\sigma^2$（其中 $S$ 是样本方差）服从自由度为 $m-1$ 的卡方分布。

在多元情况下，我们有类似的情况。对于样本 $\mathbf{Z}(\nu) \sim \mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\Sigma}), \nu = 1 \dots m$，样本均值向量

$$\bar{\mathbf{Z}} = \frac{1}{m} \sum_{\nu=1}^{m} \mathbf{Z}(\nu)$$

服从均值为 $\boldsymbol{\mu}$、协方差矩阵为 $\boldsymbol{\Sigma}/m$ 的多元正态分布。样本协方差矩阵 $\mathbf{S}$ 由 *Wishart 分布* 描述，其含义如下。假设 $\mathbf{Z}(\nu) \sim \mathcal{N}(\mathbf{0}, \mathbf{\Sigma}), \nu = 1 \dots m$。那么，根据公式 (2.52)，我们有

$$(m-1)\mathbf{S} = \sum_{\nu=1}^{m} \mathbf{Z}(\nu)\mathbf{Z}(\nu)^{\top} =: \mathbf{X}. \quad (2.59)$$

随机样本矩阵 $\mathbf{X}$ 的实现 $\mathbf{x}$，即

$$\mathbf{x} = \sum_{\nu=1}^{m} \mathbf{z}(\nu)\mathbf{z}(\nu)^{\top},$$

是对称的，并且对于足够大的 $m$，是正定的。

### 定理 2.10

(Anderson, 2003) *由公式 (2.59) 给出的 $\mathbf{X}$ 的概率密度函数是自由度为 $m$ 的 Wishart 密度*

$$p_{W}(\mathbf{x}) = \frac{|\mathbf{x}|^{(m-N-1)/2} \exp(-\mathrm{tr}(\mathbf{\Sigma}^{-1}\mathbf{x})/2)}{2^{Nm/2}\pi^{N(N-1)/4}|\mathbf{\Sigma}|^{m/2}\prod_{i=1}^{N}\Gamma[(m+1-i)/2]} \quad (2.60)$$

对于正定的 $\mathbf{x}$，否则为 0。

我们记作 $\mathbf{X} \sim \mathcal{W}(\mathbf{\Sigma}, N, m)$。由于伽马函数 $\Gamma(\alpha)$（公式 (2.34)）在 $\alpha \le 0$ 时未定义，因此 Wishart 分布在 $m < N$ 时未定义。公式 (2.60) 推广了卡方密度（公式 (2.38)），这可以通过令 $N \to 1$、$\mathbf{x} \to x$ 和 $\mathbf{\Sigma} \to 1$ 轻易看出。

现在，类比公式 (2.59)，定义随机复样本矩阵

$$\mathbf{X} = \sum_{\nu=1}^{m} \mathbf{Z}(\nu)\mathbf{Z}(\nu)^{\dagger}, \quad (2.61)$$

其中 $\mathbf{Z}(\nu) \sim \mathcal{N}_{C}(\mathbf{0}, \mathbf{\Sigma})$。它的实现是 Hermitian 的，并且同样对于足够大的 $m$，是正定的。

### 定理 2.11

(Goodman, 1963) *由公式 (2.61) 给出的 $\mathbf{X}$ 的概率密度函数是自由度为 $m$ 的复 Wishart 密度*

$$p_{W_{C}}(\mathbf{x}) = \frac{|\mathbf{x}|^{(m-N)} \exp(-\mathrm{tr}(\mathbf{\Sigma}^{-1}\mathbf{x}))}{\pi^{N(N-1)/2}|\mathbf{\Sigma}|^{m}\prod_{i=1}^{N}\Gamma(m+1-i)}. \quad (2.62)$$

这记作 $\mathbf{X} \sim \mathcal{W}_{C}(\mathbf{\Sigma}, N, m)$。复 Wishart 密度函数在第 5、7 和 9 章关于极化 SAR 图像的讨论中扮演着重要角色。特别是，我们将需要以下定理：

### 定理 2.12

如果 $\mathbf{X}_1$ 和 $\mathbf{X}_2$ 都服从协方差矩阵为 $\mathbf{\Sigma}$、自由度为 $m$ 的复 Wishart 分布，那么随机矩阵 $\mathbf{X}_1 + \mathbf{X}_2$ 服从自由度为 $2m$ 的复 Wishart 分布。

**证明。** 该定理是定理 2.11 的直接推论。令 $\mathbf{Z}_1(\nu), \mathbf{Z}_2(\nu) \sim \mathcal{N}_C(\mathbf{0}, \mathbf{\Sigma}), \nu = 1 \dots m$，且

$$\mathbf{X}_1 = \sum_{\nu=1}^m \mathbf{Z}_1(\nu)\mathbf{Z}_1(\nu)^\dagger, \quad \mathbf{X}_2 = \sum_{\nu=1}^m \mathbf{Z}_2(\nu)\mathbf{Z}_2(\nu)^\dagger.$$

但由于 $\mathbf{Z}_1$ 和 $\mathbf{Z}_2$ 具有相同的分布，和 $\mathbf{X}_1 + \mathbf{X}_2$ 具有与公式 (2.61) 相同的形式，只是 $m$ 被替换为 $2m$。$\square$

## 2.4 贝叶斯定理、似然与分类

如果 $A$ 和 $B$ 是两个事件，即样本空间 $\Omega$ 的两个子集，使得 $A$ 和 $B$ 同时发生的概率为 $\Pr(A, B)$，并且 $\Pr(B) \neq 0$，那么在给定 $B$ 发生的情况下 $A$ 发生的 *条件概率* 定义为

$$\Pr(A \mid B) = \frac{\Pr(A, B)}{\Pr(B)}. \tag{2.63}$$

我们有定理 2.13 (Freund, 1992)：

### 定理 2.13

（全概率定理）如果 $A_1, A_2 \dots A_m$ 是与某个随机实验相关的互斥事件，并且它们的并集是所有可能事件的集合，那么对于任何事件 $B$

$$\Pr(B) = \sum_{i=1}^m \Pr(B \mid A_i)\Pr(A_i) = \sum_{i=1}^m \Pr(B, A_i). \tag{2.64}$$

应该注意的是，公式 (2.63) 和 (2.64) 都有其对应的概率密度函数形式：

$$p(x, y) = p(x \mid y)p(y) \tag{2.65}$$

以及

$$p(x) = \int_{-\infty}^{\infty} p(x \mid y)p(y)dy = \int_{-\infty}^{\infty} p(x, y)dy. \tag{2.66}$$

## 贝叶斯定理

贝叶斯定理直接源于条件概率的定义，是使用概率论作为逻辑进行推理问题的基本出发点。

### 定理 2.14

（贝叶斯定理）如果 $A_1, A_2 \dots A_m$ 是与某个随机实验相关的互斥事件，它们的并集是所有可能事件的集合，并且对于 $i = 1 \dots m$ 有 $\Pr(A_i) \neq 0$，那么对于任何满足 $\Pr(B) \neq 0$ 的事件 $B$，有

$$\Pr(A_k \mid B) = \frac{\Pr(B \mid A_k)\Pr(A_k)}{\sum_{i=1}^m \Pr(B \mid A_i)\Pr(A_i)}. \tag{2.67}$$

**证明：** 根据条件概率的定义，公式 (2.63)，

$$\Pr(A_k \mid B)\Pr(B) = \Pr(A_k, B) = \Pr(B \mid A_k)\Pr(A_k),$$

因此

$$\Pr(A_k \mid B) = \frac{\Pr(B \mid A_k)\Pr(A_k)}{\Pr(B)} = \frac{\Pr(B \mid A_k)\Pr(A_k)}{\sum_{i=1}^m \Pr(B \mid A_i)\Pr(A_i)}$$

其中分母来自全概率公式。$\square$

我们将主要使用以下形式的贝叶斯定理：设 $\boldsymbol{g}$ 是与多光谱图像像素强度（灰度值）分布相关的随机向量的一个实现，设 $\{k \mid k = 1 \dots K\}$ 是所有像素可能的*类别标签*（例如，土地覆盖类型）的集合。那么，给定观测值 $\boldsymbol{g}$，类别 $k$ 的*后验*条件概率可以使用贝叶斯定理写为

$$\Pr(k \mid \boldsymbol{g}) = \frac{\Pr(\boldsymbol{g} \mid k)\Pr(k)}{\Pr(\boldsymbol{g})}, \tag{2.68}$$

其中 $\Pr(k)$ 是类别 $k$ 的*先验*概率，$\Pr(\boldsymbol{g} \mid k)$ 是如果 $\boldsymbol{g}$ 属于类别 $k$ 时观测到值 $\boldsymbol{g}$ 的条件概率，并且

$$\Pr(\boldsymbol{g}) = \sum_{k=1}^K \Pr(\boldsymbol{g} \mid k)\Pr(k) \tag{2.69}$$

是 $\boldsymbol{g}$ 的全概率。

可以将多光谱图像的*分类*问题表述为确定所有类别的后验条件概率的过程。这通过指定先验概率 $\Pr(k)$（如果存在先验信息）、建模类别特定概率 $\Pr(\boldsymbol{g} \mid k)$，然后应用贝叶斯定理来实现。因此，我们可以选择一个类别特定的密度函数作为我们的模型：

$$\Pr(\boldsymbol{g} \mid k) \sim p(\boldsymbol{g} \mid \boldsymbol{\theta}_k),$$

其中 $\boldsymbol{\theta}_k$ 是描述第 $k$ 个类别的密度函数的一组参数（例如，对于多元正态分布，就是均值向量 $\boldsymbol{\mu}_k$ 和协方差矩阵 $\boldsymbol{\Sigma}_k$）。在这种情况下，公式 (2.68) 变为

$$\Pr(k \mid \boldsymbol{g}) = \frac{p(\boldsymbol{g} \mid \boldsymbol{\theta}_k)\Pr(k)}{p(\boldsymbol{g})}, \tag{2.70}$$

其中 $p(\boldsymbol{g})$ 是 $\boldsymbol{g}$ 的无条件密度函数，

$$p(\boldsymbol{g}) = \sum_{k=1}^K p(\boldsymbol{g} \mid \boldsymbol{\theta}_k)\Pr(k), \tag{2.71}$$

它独立于 $k$。正如我们将在第 6 章看到的，在合理的假设下，观测值 $\boldsymbol{g}$ 应被分配给使 $\Pr(k \mid \boldsymbol{g})$ 最大化的类别 $k$。

为了找到该最大值，我们需要参数 $\boldsymbol{\theta}_k$（$k = 1 \dots K$）的估计值。如果我们能够获得已知属于类别 $k$ 的测量值（实现），例如 $\boldsymbol{g}(\nu)$，$\nu = 1 \dots m_k$，那么我们可以形成概率密度的乘积

$$\mathcal{L}(\boldsymbol{\theta}_k) = \prod_{\nu=1}^{m_k} p(\boldsymbol{g}(\nu) \mid \boldsymbol{\theta}_k), \tag{2.72}$$

这被称为似然函数，并取其对数

$$\mathcal{L}(\boldsymbol{\theta}_k) = \sum_{\nu=1}^{m_k} \log p(\boldsymbol{g}(\nu) \mid \boldsymbol{\theta}_k), \tag{2.73}$$

这就是对数似然。当 $\boldsymbol{g}(\nu)$ 是独立随机向量的实现时，取乘积是合理的。使似然函数或其对数最大化的参数集 $\boldsymbol{\theta}_k$，即为所有实现给出最大值的参数集，被称为 $\boldsymbol{\theta}_k$ 的最大似然估计。对于正态分布的随机向量，$\boldsymbol{\theta}_k = \{\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k\}$ 的最大似然参数估计量（几乎）对应于无偏估计量，即公式 (2.51) 和 (2.52)。

为了说明这一点，以类别均值为例，写出多元正态分布（公式 (2.48)）的公式 (2.73)：

$$\mathcal{L}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k) = m_k (N/2) \log 2\pi - m_k (1/2) \log |\boldsymbol{\Sigma}_k| - (1/2) \sum_{\nu=1}^{m_k} (\boldsymbol{g}(\nu) - \boldsymbol{\mu}_k)^\top \boldsymbol{\Sigma}_k^{-1} (\boldsymbol{g}(\nu) - \boldsymbol{\mu}_k).$$

为了对 $\boldsymbol{\mu}_k$ 求最大值，我们令

$$\frac{\partial \mathcal{L}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\partial \boldsymbol{\mu}_k} = \sum_{\nu=1}^{m_k} \boldsymbol{\Sigma}_k^{-1} (\boldsymbol{g}(\nu) - \boldsymbol{\mu}_k) = \mathbf{0},$$

得到

$$\hat{\boldsymbol{\mu}}_k = \frac{1}{m_k} \sum_{\nu=1}^{m_k} \boldsymbol{g}(\nu), \qquad (2.74)$$

这是样本均值无偏估计量（公式 (2.51)）的实现 $\bar{\boldsymbol{g}}_k$。类似地（例如，参见 Duda 等人 (2001)），可以证明

$$\hat{\boldsymbol{\Sigma}}_k = \frac{1}{m_k} \sum_{\nu=1}^{m_k} (\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k)(\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k)^\top, \qquad (2.75)$$

这（几乎）是无偏样本协方差矩阵估计量（公式 (2.52)）的实现 $\boldsymbol{s}$，只是分母 $m_k - 1$ 被替换为 $m_k$，对于大的 $m_k$，这个事实可以忽略。

当然，在每种情况下，观测值必须从相应的类别 $k$ 中选择。对于*监督分类*（第 6 章和第 7 章），存在一组具有已知类别标签的训练数据。因此，可以获得最大似然估计，并且可以从公式 (2.70) 计算类别的后验概率分布，然后用于推广到所有图像数据。在*无监督分类*的情况下，类别成员关系最初是未知的。这个难题如何解决将在第 8 章讨论。

## 2.5 假设检验

*统计假设*是关于一个或多个随机变量分布的推测。例如，它可能是关于分布均值的断言，或者关于两个不同分布方差相等的断言。人们区分*简单*假设（其分布被完全指定，例如：*方差为 $\sigma^2$ 的正态分布的均值为 $\mu = 0$*）和*复合*假设（情况并非如此，例如：*均值为 $\mu \ge 0$*）。

为了基于相关分布的样本来检验这些断言，还需要制定*备择*假设。为了将这些与原始断言区分开来，后者传统上被称为*原*假设。因此，我们可能感兴趣的是检验简单原假设 $\mu = 0$ 对复合备择假设 $\mu \neq 0$。一个用于决定是否拒绝原假设而支持其备择假设的适当样本函数被称为*检验统计量*，通常用符号 $Q$ 表示。一个适当的*检验程序*将检验统计量的可能实现划分为两个子集：原假设的接受域和拒绝域。后者通常被称为*临界域*。

### 定义 2.5

将原假设称为 $H_0$，任何检验程序都可能出现两种错误：

- 1. 当 $H_0$ 实际上为真时，可能被拒绝。这称为第一类错误，其发生的概率记为 $\alpha$。
- 2. 当 $H_0$ 实际上为假时，可能被接受，这称为第二类错误，其发生的概率为 $\beta$。

因此，当 $H_0$ 为真时，获得检验统计量值落在临界域内的概率是 $\alpha$。概率 $\alpha$ 也被称为检验的*显著性水平*，在某些情况下称为*虚警概率*。通常，$\alpha$ 的值越低，犯第二类错误的概率 $\beta$ 就越高。传统上，使用 0.01 或 0.05 的显著性水平。这些值显然是任意的，对于探索性数据分析，通常完全避免指定它们。相反，陈述检验的 P 值（我们将用花体 $\mathcal{P}$ 表示，以避免与概率分布函数 $P$ 混淆）：

### 定义 2.6

给定检验统计量 $Q$ 的观测值 $q$，P 值 $\mathcal{P}$ 是原假设可能被拒绝的最低显著性水平。

换一种说法，P 值是在原假设下，获得至少与观测值一样极端的检验统计量的概率，例如，

$$\mathcal{P} = 1 - \Pr(Q < q \mid H_0).$$

因此，如果这个概率小于规定的显著性水平 $\alpha$，则拒绝原假设。同样，如果原假设为真，并且检验统计量被多次确定，那么小于显著性水平 $\alpha$ 的 P 值的比例将恰好是 $\alpha$。这意味着在原假设下，P 值在区间 $[0, 1]$ 上均匀分布。请读者在练习 15 中给出更正式的证明。无论如何，高的 P 值提供了支持接受原假设的证据，而不会迫使人做出决定。

统计检验理论规定了为给定的原假设及其备择假设确定最合适的检验统计量的方法。该理论的基础是*内曼-皮尔逊引理*，它给出了对于简单

### 2.5 似然比检验

假设检验提供了一种寻找检验程序的方法，该程序在显著性水平 $\alpha$ 固定的情况下，最大化当原假设为假时拒绝原假设的概率 $1-\beta$，参见例如 Freund (1992)。以下定义处理涉及复合假设 $H_0$ 和 $H_1$ 的更一般情况。

### 定义 2.7

考虑来自多元总体的随机样本 $z(\nu)$，$\nu = 1 \dots m$，其密度函数为 $p(z \mid \theta)$。样本的似然函数为（参见公式 (2.72)）

$$L(\theta) = \prod_{\nu=1}^{m} p(z(\nu) \mid \theta). \tag{2.76}$$

令 $\omega$ 为参数集 $\theta$ 所有可能值的空间，$\omega_0$ 为该空间的一个子集。针对原假设 $\theta \in \omega_0$ 对备择假设 $\theta \in \omega - \omega_0$ 的似然比检验（LRT）的拒绝域为

$$Q = \frac{\max_{\theta \in \omega_0} L(\theta)}{\max_{\theta \in \omega} L(\theta)} \leq k. \tag{2.77}$$

该定义简单地反映了一个事实：如果 $H_0$ 为真，那么当 $\theta$ 限制在 $\omega_0$ 内时的最大似然值，应该接近于没有该限制时 $\theta$ 的最大似然值。因此，如果似然比很小（小于或等于某个小值 $k$），则应拒绝 $H_0$。

为了说明，考虑来自均值为 $\mu$、方差 $\sigma^2$ 已知的正态分布的标量随机样本 $z(1), z(2) \dots z(m)$。根据定义 2.7，针对简单假设 $H_0 : \mu = \mu_0$ 对备择复合假设 $H_1 : \mu \neq \mu_0$ 的显著性水平为 $\alpha$ 的似然比检验，其拒绝域为

$$Q = \frac{L(\mu_0)}{L(\hat{\mu})} \leq k_{\alpha},$$

其中 $\hat{\mu}$ 使似然函数最大化，$k_{\alpha}$ 取决于 $\alpha$。因此，我们有

$$\hat{\mu} = \bar{z} = \frac{1}{m} \sum_{\nu=1}^{m} z(\nu).$$

于是拒绝域为（练习 17）

$$Q = \frac{L(\mu_0)}{L(\hat{\mu})} = \exp\left(-\frac{1}{2\sigma^2/m}(\bar{z} - \mu_0)^2\right) \leq k_{\alpha}. \tag{2.78}$$

等价地，

$$e^{-x^2} \leq k_{\alpha}, \quad \text{其中} \quad x = \frac{\bar{z} - \mu_0}{\sqrt{2\sigma/\sqrt{m}}}.$$

由于上述指数函数在 $x = 0$ 处取得最大值，并且当 $|x|$ 很大时渐近趋于零，因此拒绝域也可以写成 $|x| \geq \tilde{k}_\alpha$ 的形式，其中 $\tilde{k}_\alpha$ 也取决于 $\alpha$。但我们知道 $\bar{z}$ 服从均值为 $\mu_0$、方差为 $\sigma^2/m$ 的正态分布。因此，$x$ 服从标准正态分布 $\Phi(x)$，其概率密度为 $\phi(x)$；参见公式 (2.29) 和 (2.30)。因此，$\tilde{k}_\alpha$ 由下式确定（参见图 2.5）

$$\Phi(-\tilde{k}_\alpha) + 1 - \Phi(\tilde{k}_\alpha) = \alpha,$$

或

$$1 - \Phi(\tilde{k}_\alpha) = \alpha/2.$$

这个例子很直接，因为我们假设方差 $\sigma^2$ 是已知的。假设（通常如此）方差未知，但我们仍然希望根据某个适当检验统计量的实现值对 $\mu$ 做出陈述。为了处理这个问题以及类似的问题，有必要定义一些额外的分布函数。

如果随机变量 $Z_i$，$i = 0 \dots m$，是独立且标准正态分布的，那么随机变量

$$T = \frac{Z_0}{\sqrt{\frac{1}{m}(Z_1^2 + \dots + Z_m^2)}}$$

被称为*自由度为 $m$ 的 Student-t 分布*。其对应的密度函数为

$$p_{t;m}(z) = d_m \left(1 + \frac{z^2}{m}\right)^{-(m+1)/2}, \quad -\infty < z < \infty, \qquad (2.79)$$

其中 $d_m$ 是归一化因子。Student-t 分布在 $m \to \infty$ 时收敛于标准正态分布。可以使用 Python/SciPy 函数 `scipy.stats.t.cdf()` 和 `scipy.stats.t.ppf()` 来计算该分布及其百分位数。

Student-t 分布用于在方差未知时对均值进行陈述。因此，如果 $Z_i, \nu = 1 \dots m$，是来自均值为 $\mu$、方差未知的正态分布的样本，且

$$\bar{Z} = \frac{1}{m} \sum_{i=1}^m Z_i, \quad S = \frac{1}{m} \sum_{i=1}^m (Z_i - \bar{Z})^2,$$

那么随机变量

$$T = \frac{\bar{Z} - \mu}{\sqrt{S/m}} \tag{2.80}$$

服从自由度为 $m-1$ 的 Student-t 分布 (Freund, 1992)。$|T| \leq k$ 是针对 $H_0 : \mu = \mu_0$ 对 $H_1 : \mu \neq \mu_0$ 的似然比检验的拒绝域。

如果 $X_i$ 和 $Y_i$，$i = 1 \dots m$，是来自方差相等的正态分布的样本，那么随机变量

$$T_d = \frac{\bar{X} - \bar{Y} - (\mu_X - \mu_Y)}{\sqrt{(S_X + S_Y)/m}} \tag{2.81}$$

服从自由度为 $2m - 2$ 的 Student-t 分布。例如，它可以用来检验假设 $\mu_X = \mu_Y$。

给定独立且标准正态分布的随机变量 $Y_i$，$i = 1 \dots n$ 和 $X_i$，$i = 1 \dots m$，随机变量

$$F = \frac{\frac{1}{m}(X_1^2 + \dots + X_m^2)}{\frac{1}{n}(Y_1^2 + \dots + Y_n^2)} \tag{2.82}$$

服从自由度为 $m$ 和 $n$ 的 $F$ 分布。其密度函数为

$$p_{f;m,n}(z) = \begin{cases} c_{mn} z^{(m-2)/2} \left(1 + \frac{m}{n} z\right)^{-(m+n)/2} & \text{当 } z > 0 \\ 0 & \text{其他情况,} \end{cases} \tag{2.83}$$

其中 $c_{mn}$ 是归一化因子。注意 $F$ 是两个卡方分布随机变量的比值。可以在 Python 中使用 `scipy.stats.f.cdf()` 和 `scipy.stats.f.ppf()` 分别计算 $F$ 分布函数及其百分位数。

$F$ 分布可用于关于两个方差的假设检验。如果 $S_X$ 和 $S_Y$ 分别是从方差为 $\sigma_X^2$ 和 $\sigma_Y^2$ 的正态分布总体中抽取的样本量为 $n$ 和 $m$ 的样本方差，那么

$$F = \frac{\sigma_Y^2 S_X}{\sigma_X^2 S_Y} \tag{2.84}$$

在许多情况下，似然比检验会导致一个分布未知的检验统计量。然而，LRT 具有一个重要的渐近性质；参见例如 Mardia et al. (1979)：

### 定理 2.15

在定义 2.7 的符号下，如果 $\omega$ 是 $\mathbb{R}^q$ 的一个区域，$\omega_0$ 是一个 $r$ 维子区域，那么对于每个 $\theta \in \omega_0$，当 $m \to \infty$ 时，$-2\log Q$ 具有渐近自由度为 $q - r$ 的卡方分布。

因此，如果我们取公式 (2.78) 中 LRT 统计量的负二倍对数，我们得到

$$-2\log Q = -2 \cdot \left( -\frac{1}{2\sigma^2/m} (\bar{z} - \mu_0)^2 \right) = \frac{(\bar{z} - \mu_0)^2}{\sigma^2/m},$$

它服从自由度为 1 的卡方分布（参见 [第 2.1.5 节](#)）。由于 $\omega_0$ 仅包含单点 $\mu_0$，其维度为 $r = 0$，而 $\omega$ 是 $\mu$ 的所有实数值，所以 $q = 1$。因此，$q - r = 1$。在这个简单情况下，定理 2.15 对所有 $m$ 值都成立。

## 2.6 普通线性回归

许多图像分析任务涉及用一条直线拟合一组数据点*

$$y(x) = a + bx. \tag{2.85}$$

我们在此回顾确定参数 $a$ 和 $b$ 及其不确定性的标准程序，即*普通线性回归*，其中假设因变量 $y$ 具有随机误差，但自变量 $x$ 是精确的。然后将该程序推广到多个自变量，并引入正则化和对偶性的概念。

线性回归也可以通过在每次新观测后更新最佳拟合来进行顺序计算。这个主题，以及假设两个变量都具有相关随机误差的*正交线性回归*，将在 [附录 A](#) 中讨论。

*相对辐射归一化（我们将在 [第 9 章](#) 中遇到）以及相似性变形（[第 5 章](#)）是很好的例子。

### 2.6.1 单个自变量

假设数据集由 $m$ 对数据 $\{x(\nu), y(\nu) \mid \nu = 1 \dots m\}$ 组成。线性回归的合适统计模型为

$$Y(\nu) = a + bx(\nu) + R(\nu), \quad \nu = 1 \dots m. \tag{2.86}$$

$Y(\nu)$ 是一个随机变量，表示因变量的第 $\nu$ 次测量值，而 $R(\nu)$（称为*残差误差*）是一个随机变量，表示测量不确定性。$x(\nu)$ 是精确值。我们将假设各个测量值互不相关，且具有相同的方差：

$$\text{cov}(R(\nu), R(\nu')) = \begin{cases} \sigma^2 & \text{当 } \nu = \nu' \\ 0 & \text{其他情况。} \end{cases} \tag{2.87}$$

$R(\nu)$ 的实现值为 $y(\nu) - a - bx(\nu)$，$\nu = 1 \dots m$，由此我们定义一个最小二乘*拟合优度*函数

$$z(a, b) = \sum_{\nu=1}^m \left( \frac{y(\nu) - a - bx(\nu)}{\sigma} \right)^2. \tag{2.88}$$

如果残差 $R(\nu)$ 服从正态分布，那么我们认识到方程 (2.88) 是一个卡方分布随机变量的实现值。对于 $a$ 和 $b$ 的“最佳”值，方程 (2.88) 实际上服从自由度为 $m - 2$ 的卡方分布（Press 等人，2002）。参数 $a$ 和 $b$ 的最佳值通过最小化 $z(a, b)$ 获得，即通过求解方程

$$\frac{\partial z}{\partial a} = \frac{\partial z}{\partial b} = 0$$

来求解 $a$ 和 $b$。解为（练习 18）

$$\hat{b} = \frac{s_{xy}}{s_{xx}}, \quad \hat{a} = \bar{y} - \hat{b}\bar{x}, \tag{2.89}$$

其中

$$s_{xy} = \frac{1}{m} \sum_{\nu=1}^m (x(\nu) - \bar{x})(y(\nu) - \bar{y})$$
$$s_{xx} = \frac{1}{m} \sum_{\nu=1}^m (x(\nu) - \bar{x})^2 \tag{2.90}$$
$$\bar{x} = \frac{1}{m} \sum_{\nu=1}^m x(\nu), \quad \bar{y} = \frac{1}{m} \sum_{\nu=1}^m y(\nu).$$

估计值 $\hat{a}$ 和 $\hat{b}$ 的不确定性由（练习 19）给出

$$\sigma_a^2 = \frac{\sigma^2 \sum x(\nu)^2}{m \sum x(\nu)^2 - (\sum x(\nu))^2}$$
$$\sigma_b^2 = \frac{m \sigma^2}{m \sum x(\nu)^2 - (\sum x(\nu))^2}. \tag{2.91}$$

拟合优度可以通过将估计值 $\hat{a}$ 和 $\hat{b}$ 代入方程 (2.88) 来确定，如前所述，该方程将服从自由度为 $m - 2$ 的卡方分布。偶然发现一个值 $z = z(\hat{a}, \hat{b})$ *或更高*的概率（$P$ 值）为

$$\mathcal{P} = 1 - P_{\chi^2; m-2}(z),$$

其中 $P_{\chi^2; m-2}(z)$ 由方程 (2.38) 给出。如果 $P < 0.01$，通常会认为拟合不令人满意而予以拒绝。

如果 $\sigma^2$ 不是*先验*已知的，那么可以通过以下公式估计

$$\hat{\sigma}^2 = \frac{1}{m-2} \sum_{\nu=1}^m (y(\nu) - \hat{a} - \hat{b}x(\nu))^2, \qquad (2.92)$$

在这种情况下，拟合优度检验无法应用，因为我们*假设*拟合良好才能用方程 (2.92) 估计 $\sigma^2$（Press 等人，2002）。

### 2.6.2 决定系数 ($R^2$)

拟合值或预测值为

$$\hat{y}(\nu) = \hat{a} + \hat{b}x(\nu) \quad \nu = 1 \dots m.$$

考虑观测变量 $y(\nu)$，$\nu = 1 \dots m$，围绕其均值 $\bar{y}$ 的总变异，

$$\sum_{\nu} (y(\nu) - \bar{y})^2 = \sum_{\nu} (y(\nu) - \hat{y}(\nu) + \hat{y}(\nu) - \bar{y})^2$$
$$= \sum_{\nu} (y(\nu) - \hat{y}(\nu))^2 + (\hat{y}(\nu) - \bar{y})^2 + 2(y(\nu) - \hat{y}(\nu))(\hat{y}(\nu) - \bar{y}).$$

求和中的最后一项，令 $r(\nu) = y(\nu) - \hat{y}(\nu)$，为

$$\sum_{\nu} 2r(\nu)(\hat{y}(\nu) - \bar{y}) = 2 \sum_{\nu} r(\nu)\hat{y}(\nu) - 2\bar{y} \sum_{\nu} r(\nu) = 0,$$

因为误差与预测值 $\hat{y}(\nu)$ 不相关且均值为零。因此，我们有

$$\sum_{\nu} (y(\nu) - \bar{y})^2 = \sum_{\nu} (y(\nu) - \hat{y}(\nu))^2 + \sum_{\nu} (\hat{y}(\nu) - \bar{y})^2$$

或

$$1 = \frac{\sum_{\nu} (y(\nu) - \hat{y}(\nu))^2}{\sum_{\nu} (y(\nu) - \bar{y})^2} + \frac{\sum_{\nu} (\hat{y}(\nu) - \bar{y})^2}{\sum_{\nu} (y(\nu) - \bar{y})^2}$$

或

$$1 = \frac{\sum_{\nu} (y(\nu) - \hat{y}(\nu))^2}{\sum_{\nu} (y(\nu) - \bar{y})^2} + R^2,$$

其中*决定系数* $R^2$，

$$R^2 = \frac{\sum_{\nu}(\hat{y}(\nu) - \bar{y})^2}{\sum_{\nu}(y(\nu) - \bar{y})^2}, \quad 0 \le R^2 \le 1, \qquad (2.93)$$

是回归模型所解释的 $Y$ 方差的比例。容易证明（练习 22）

$$R = \text{corr}(y, \hat{y}) = \frac{\sum_{\nu}(y(\nu) - \bar{y})(\hat{y}(\nu) - \bar{y})}{\sqrt{\sum_{\nu}(y(\nu) - \bar{y})^2 \sum_{\nu}(\hat{y}(\nu) - \bar{y})^2}}. \qquad (2.94)$$

换言之：决定系数是观测值 $y$ 和预测值 $\hat{y}$ 之间样本相关系数的平方。

### 2.6.3 多个自变量

上一节的统计模型可以更一般地写成以下形式

$$Y(\nu) = w_o + \sum_{i=1}^{N} w_i x_i(\nu) + R(\nu), \quad \nu = 1 \dots m, \qquad (2.95)$$

通过参数 $w_0, w_1 \dots w_N$ 将 $N$ 个自变量 $x_1 \dots x_N$ 的 $m$ 次测量值与一个测量的因变量 $Y$ 联系起来。等价地，用向量符号，我们可以写成

$$Y(\nu) = \boldsymbol{w}^\top \boldsymbol{x}(\nu) + R(\nu), \quad \nu = 1 \dots m, \qquad (2.96)$$

其中 $\boldsymbol{x} = (x_0 = 1, x_1 \dots x_N)^\top$ 且 $\boldsymbol{w} = (w_0, w_1 \dots w_N)^\top$。随机变量 $R(\nu)$ 再次表示 $Y(\nu)$ 的实现值 $y(\nu)$ 中的测量不确定性。我们假设它们是独立同分布的，均值为零，方差为 $\sigma^2$，而值 $\boldsymbol{x}(\nu)$ 如前所述，假定是精确的。现在我们希望确定参数向量 $\boldsymbol{w}$ 的最佳值。

引入 $m \times (N + 1)$ 数据矩阵

$$\mathcal{X} = \begin{pmatrix} \boldsymbol{x}(1)^\top \\ \vdots \\ \boldsymbol{x}(m)^\top \end{pmatrix},$$

我们可以将方程 (2.95) 或 (2.96) 表示为

$$\boldsymbol{Y} = \mathcal{X}\boldsymbol{w} + \boldsymbol{R}, \qquad (2.97)$$

其中 $\boldsymbol{Y} = (Y(1) \dots Y(m))^\top$，$\boldsymbol{R} = (R(1) \dots R(m))^\top$，并且根据假设，

$$\boldsymbol{\Sigma}_R = \langle \boldsymbol{R}\boldsymbol{R}^\top \rangle = \sigma^2 \boldsymbol{I}.$$

单位矩阵 $\boldsymbol{I}$ 是 $m \times m$ 的。类似于方程 (2.88) 的拟合优度函数为

$$z(\boldsymbol{w}) = \sum_{\nu=1}^{m} \left[ \frac{y(\nu) - \boldsymbol{w}^\top \boldsymbol{x}(\nu)}{\sigma} \right]^2 = \frac{1}{\sigma^2} (\boldsymbol{y} - \boldsymbol{\mathcal{X}}\boldsymbol{w})^\top (\boldsymbol{y} - \boldsymbol{\mathcal{X}}\boldsymbol{w}). \quad (2.98)$$

通过求解以下方程来最小化它

$$\frac{\partial z(\boldsymbol{w})}{\partial w_k} = 0, \quad k = 0 \dots N.$$

使用向量微分法则，我们得到（练习 20）

$$\boldsymbol{\mathcal{X}}^\top \boldsymbol{y} = (\boldsymbol{\mathcal{X}}^\top \boldsymbol{\mathcal{X}})\boldsymbol{w} . \quad (2.99)$$

方程 (2.99) 被称为*正规方程*。模型的估计参数通过求解 $\boldsymbol{w}$ 获得，

$$\hat{\boldsymbol{w}} = (\boldsymbol{\mathcal{X}}^\top \boldsymbol{\mathcal{X}})^{-1} \boldsymbol{\mathcal{X}}^\top \boldsymbol{y} =: \boldsymbol{\mathcal{X}}^+ \boldsymbol{y}. \quad (2.100)$$

矩阵

$$\boldsymbol{\mathcal{X}}^+ = (\boldsymbol{\mathcal{X}}^\top \boldsymbol{\mathcal{X}})^{-1} \boldsymbol{\mathcal{X}}^\top \quad (2.101)$$

是数据矩阵 $\boldsymbol{\mathcal{X}}$ 的伪逆。*

以下代码片段在 Python/NumPy 中模拟了正规方程对一些模拟数据的求解：

```
# 带偏置的数据矩阵 X（3 个自变量）
X = np.random.rand(100,3)
X = np.mat(np.append(np.ones((100,1)),X,axis=1))
# 一个参数向量
w = np.mat([[3.0],[4.0],[5.0],[6.0]])
# 带噪声的因变量 y，sigma = 0.1
y = X*w + np.random.normal(0,0.1,(100,1))
# 伪逆
Xp = (X.T*X).I*X.T
# 估计的参数向量
w = Xp*y
w
```

```
matrix([[3.01289152],
        [3.99940076],
        [4.99011592],
        [5.97549588]])
```

作为对 `tensorflow` 的一个非常简单的介绍，以下是相同的计算：

> *就 $\boldsymbol{\mathcal{X}}$ 的奇异值分解（SVD）而言，即 $\boldsymbol{\mathcal{X}} = \boldsymbol{U}\boldsymbol{\Lambda}\boldsymbol{V}^\top$，伪逆为 $\boldsymbol{\mathcal{X}}^+ = \boldsymbol{V}\boldsymbol{\Lambda}^{-1}\boldsymbol{U}^\top$，这推广了方程 (1.50) 中给出的对称方阵的定义。

import tensorflow as tf
X1 = tf.constant(X)
y1 = tf.constant(y)
X1T = tf.transpose(X1)
X1p = tf.linalg.matmul(tf.linalg.inv(
    tf.linalg.matmul(tf.transpose(X1), X1)),
    tf.transpose(X1))
w = tf.linalg.matmul(X1p,y1)
print(w)

tf.Tensor(
[[2.95078213]
 [4.04382244]
 [5.02639515]
 [6.03419036]], shape=(4, 1), dtype=float64)

现在，使用GEE Python API进行同样的计算：

ee.Initialize()
# 设置计算的JSON描述
X1 = ee.Array(X.tolist())
y1 = ee.Array(y.tolist())
X1T = X1.matrixTranspose()
X1p = X1T.matrixMultiply(X1)
    .matrixInverse()
    .matrixMultiply(X1T)
w = X1p.matrixMultiply(y1)
# 在GEE服务器上运行
np.round(w.getInfo(),4)

array([[3.0097],
       [4.0259],
       [5.0152],
       [5.9958]])

为了获得估计值 $\hat{w}$ 的不确定性，即公式 (2.100)，我们可以将 $w$ 视为一个均值为 $\langle w \rangle$ 的随机向量。其协方差矩阵由下式给出：

$$\Sigma_w = \langle (w - \langle w \rangle)(w - \langle w \rangle)^\top \rangle$$
$$\approx \langle (w - \hat{w})(w - \hat{w})^\top \rangle$$
$$= \langle (w - \mathcal{X}^+ y)(w - \mathcal{X}^+ y)^\top \rangle$$
$$= \langle (w - \mathcal{X}^+(\mathcal{X}w + r))(w - \mathcal{X}^+(\mathcal{X}w + r))^\top \rangle.$$

但从公式 (2.101) 可知，$\mathcal{X}^+ \mathcal{X} = I$，因此

$$\Sigma_w \approx \langle (-\mathcal{X}^+ r)(-\mathcal{X}^+ r)^\top \rangle = \mathcal{X}^+ \langle r r^\top \rangle \mathcal{X}^{+\top}$$
$$= \sigma^2 \mathcal{X}^+ \mathcal{X}^{+\top}.$$

普通线性回归

71

再次利用公式 (2.101)，我们最终得到误差协方差矩阵为

$$\Sigma_w \approx \sigma^2 (\mathcal{X}^\top \mathcal{X})^{-1}.$$

(2.102)

继续使用模拟数据的例子，$\Sigma_w$ 的计算结果为：

np.round(0.01*(X.T*X).I,6)

array([[ 1.194e-03, -6.110e-04, -6.510e-04, -8.350e-04],
       [-6.110e-04,  1.067e-03,  3.900e-05,  6.500e-05],
       [-6.510e-04,  3.900e-05,  1.315e-03, -2.200e-05],
       [-8.350e-04,  6.500e-05, -2.200e-05,  1.482e-03]])

为了验证公式 (2.102) 确实是单个自变量普通线性回归的推广，我们将参数向量 $w$ 与直线参数 $a$ 和 $b$ 对应起来，即

$$w = \begin{pmatrix} w_0 \\ w_1 \end{pmatrix} = \begin{pmatrix} a \\ b \end{pmatrix}.$$

矩阵 $\mathcal{X}$ 和向量 $y$ 相应地为

$$\mathcal{X} = \begin{pmatrix} 1 & x(1) \\ 1 & x(2) \\ \vdots & \vdots \\ 1 & x(m) \end{pmatrix}, \quad y = \begin{pmatrix} y(1) \\ y(2) \\ \vdots \\ y(m) \end{pmatrix}.$$

因此，参数的最佳估计为

$$\hat{w} = \begin{pmatrix} \hat{a} \\ \hat{b} \end{pmatrix} = (\mathcal{X}^\top \mathcal{X})^{-1} (\mathcal{X}^\top y).$$

计算：

$$(\mathcal{X}^\top \mathcal{X})^{-1} = \begin{pmatrix} m & \sum x(\nu) \\ \sum x(\nu) & \sum x(\nu)^2 \end{pmatrix}^{-1} = \begin{pmatrix} m & m\bar{x} \\ m\bar{x} & \sum x(\nu)^2 \end{pmatrix}^{-1}.$$

回顾第1章中 $2 \times 2$ 矩阵的逆矩阵表达式，我们有

$$(\mathcal{X}^\top \mathcal{X})^{-1} = \frac{1}{m \sum x(\nu)^2 + m^2 \bar{x}^2} \begin{pmatrix} \sum x(\nu)^2 & -m\bar{x} \\ -m\bar{x} & m \end{pmatrix}.$$

此外，

$$\mathcal{X}^\top y = \begin{pmatrix} m\bar{y} \\ \sum x(\nu)y(\nu) \end{pmatrix}.$$

因此，$b$ 的估计值为

$$\hat{b} = \frac{1}{m \sum x(\nu)^2 + m^2 \bar{x}^2} (-m^2 \bar{x}\bar{y} + m \sum x(\nu)y(\nu)) = \frac{-m\bar{x}\bar{y} + \sum x(\nu)y(\nu)}{m \sum x(\nu)^2 + m^2 \bar{x}^2}.$$

(2.103)

根据公式 (2.102)，$b$ 的不确定性由 $\sigma^2$ 乘以 $(\mathcal{X}^\top \mathcal{X})^{-1}$ 的 (2,2) 元素给出，

$$\sigma_b^2 = \sigma^2 \frac{m}{m \sum x(\nu)^2 + m^2 \bar{x}^2}. \tag{2.104}$$

公式 (2.103) 和 (2.104) 分别对应于公式 (2.89) 和 (2.91)。

### 2.6.4 正则化、对偶性与格拉姆矩阵

对于*病态*回归问题（例如，噪声大、数据不足或 $\mathcal{X}^\top \mathcal{X}$ 接近奇异），公式 (2.100) 中的解 $\hat{\boldsymbol{w}}$ 可能不可靠。一种补救方法是以某种方式限制 $\boldsymbol{w}$，最简单的是倾向于较小的长度，或者等价地，较小的平方范数 $\|\boldsymbol{w}\|^2$。在修正后的拟合优度函数中

$$z(\boldsymbol{w}) = (\boldsymbol{y} - \mathcal{X}\boldsymbol{w})^\top (\boldsymbol{y} - \mathcal{X}\boldsymbol{w}) + \lambda \|\boldsymbol{w}\|^2, \tag{2.105}$$

为简单起见，我们假设 $\sigma^2 = 1$，参数 $\lambda$ 定义了最小残差误差与最小范数之间的权衡。将关于 $\boldsymbol{w}$ 的向量导数与零相等，如前所述，得到法方程

$$\mathcal{X}^\top \boldsymbol{y} = (\mathcal{X}^\top \mathcal{X} + \lambda \boldsymbol{I}_{N+1})\boldsymbol{w}, \tag{2.106}$$

其中单位矩阵 $\boldsymbol{I}_{N+1}$ 的维度为 $(N + 1) \times (N + 1)$。参数向量 $\boldsymbol{w}$ 的最小二乘估计现在为

$$\hat{\boldsymbol{w}} = (\mathcal{X}^\top \mathcal{X} + \lambda \boldsymbol{I}_{N+1})^{-1} \mathcal{X}^\top \boldsymbol{y}. \tag{2.107}$$

对于 $\lambda > 0$，矩阵 $\mathcal{X}^\top \mathcal{X} + \lambda \boldsymbol{I}_{N+1}$ 总是可逆的。这个过程被称为*岭回归*，公式 (2.107) 可以称为其*原始解*。正则化将在[第9章](https://example.com)关于变化检测的上下文中遇到。

通过简单的变换，公式 (2.107) 可以写成

$$\hat{\boldsymbol{w}} = \mathcal{X}^\top \boldsymbol{\alpha} = \sum_{\nu=1}^m \alpha_\nu \boldsymbol{x}(\nu), \tag{2.108}$$

其中 $\boldsymbol{\alpha}$ 由下式给出

$$\boldsymbol{\alpha} = \frac{1}{\lambda}(\boldsymbol{y} - \mathcal{X}\hat{\boldsymbol{w}}); \tag{2.109}$$

参见练习23。公式 (2.108) 将未知参数向量 $\hat{\boldsymbol{w}}$ 表示为观测向量 $\boldsymbol{x}(\nu)$ 的线性组合。接下来需要为向量 $\boldsymbol{\alpha}$ 找到一个更合适的表达式。我们可以通过将公式 (2.108) 代入公式 (2.109) 并求解 $\boldsymbol{\alpha}$ 来消去 $\hat{\boldsymbol{w}}$，

$$\boldsymbol{\alpha} = (\mathcal{X}\mathcal{X}^\top + \lambda \boldsymbol{I}_m)^{-1} \boldsymbol{y}, \tag{2.110}$$

其中 $I_m$ 是 $m \times m$ 单位矩阵。公式 (2.108) 和 (2.110) 共同构成了岭回归问题的*对偶解*，$\boldsymbol{\alpha}$ 的分量称为*对偶参数*。一旦从公式 (2.110) 确定了它们，原始参数向量 $\hat{\boldsymbol{w}}$ 的解就可以从公式 (2.108) 恢复。注意，在原始解公式 (2.107) 中，我们求逆的是一个 $(N + 1) \times (N + 1)$ 矩阵，

$$\mathcal{X}^\top \mathcal{X} + \lambda I_{N+1}$$

而在对偶解中，我们必须求逆（通常大得多的）$m \times m$ 矩阵

$$\mathcal{X} \mathcal{X}^\top + \lambda I_m.$$

矩阵 $\mathcal{X} \mathcal{X}^\top$ 称为*格拉姆矩阵*。它的元素由观测向量的所有内积组成

$$\boldsymbol{x}(\nu)^\top \boldsymbol{x}(\nu'), \quad \nu, \nu' = 1 \dots m,$$$

它显然是一个对称矩阵。此外，它是半正定的，因为对于任何具有 $m$ 个分量的向量 $\boldsymbol{z}$，

$$\boldsymbol{z}^\top \mathcal{X} \mathcal{X}^\top \boldsymbol{z} = \|\mathcal{X}^\top \boldsymbol{z}\|^2 \geq 0.$$

对偶解很有趣，因为对偶参数完全用观测向量 $\boldsymbol{x}(\nu)$ 的内积表示。此外，从新观测 $\boldsymbol{x}$ 预测 $y$ 的值也可以纯粹用内积表示。因此

$$y = \hat{\boldsymbol{w}}^\top \boldsymbol{x} = \left( \sum_{\nu=1}^m \alpha_\nu \boldsymbol{x}(\nu)^\top \right) \boldsymbol{x} = \sum_{\nu=1}^m \alpha_\nu \boldsymbol{x}(\nu)^\top \boldsymbol{x}. \qquad (2.111)$$

稍后我们将看到，内积可以被所谓的*核函数*替代，这允许对线性方法（如岭回归）进行非常优雅和强大的非线性推广。

## 2.7 熵与信息

假设我们对一个离散随机变量 $X$ 进行观测，其概率质量函数为

$$p(X = x(i)) = p(i), \quad i = 1 \dots n.$$

定性地说，我们在观察到特定实现 $x(i)$ 时接收到的*信息量*可以被认为是与该结果相关的“惊讶程度”。观测的信息内容应该该函数应是观测概率 $p(i)$ 的单调递减函数：若概率为1，则没有意外；若 $p(i) \ll 1$，则意外很大。用于表示 $x(i)$ 信息量的函数选为

$$h(x(i)) = -\log p(i). \tag{2.112}$$

此函数单调递减，且在 $p(i) = 1$ 时为零。它还具有一个理想的性质：对于两个独立观测 $x(i), x(j)$，

$$\begin{aligned} h(x(i), x(j)) &= -\log p(X = x(i), X = x(j)) \\ &= -\log [p(X = x(i))p(X = x(j))] \\ &= -\log [p(i)p(j)] = h(x(i)) + h(x(j)), \end{aligned}$$

即，从两个独立观测中获得的信息是可加的。

我们期望在观测随机变量 $X$ 时获得的*平均信息量*称为 $X$ 的*熵*，由下式给出

$$H(X) = -\sum_{i=1}^{n} p(i) \log p(i). \tag{2.113}$$

熵也可以解释为*指定随机变量所需的平均信息量*。

具有最大熵的离散分布可以通过最大化拉格朗日函数来确定

$$L(p(1) \dots p(n)) = -\sum_{i} p(i) \log p(i) + \lambda \left( \sum_{i} p(i) - 1 \right).$$

令导数为零，

$$\frac{\partial L}{\partial p(i)} = -\log p(i) - 1 + \lambda = 0,$$

因此 $p(i)$ 与 $i$ 无关。条件 $\sum_{i} p(i) = 1$ 则要求

$$p(i) = 1/n.$$

容易看出，海森矩阵的对角元素为

$$(\boldsymbol{H})_{ii} = \frac{\partial^2 L}{\partial p(i)^2} = -\frac{1}{p(i)},$$

非对角元素为零。因此它是负定的，即对于任意 $\boldsymbol{x} > \boldsymbol{0}$，

$$\boldsymbol{x}^\top \boldsymbol{H} \boldsymbol{x} = -\frac{1}{p(1)} x_1^2 - \dots - \frac{1}{p(n)} x_n^2 < 0.$$

因此，均匀分布确实使熵最大化。

如果 $X$ 是一个具有概率密度函数 $p(x)$ 的连续随机变量，那么它的*熵*可以类比于公式 (2.113) 定义为

$$H(X) = -\int p(x) \log[p(x)] dx. \tag{2.114}$$

具有最大熵的连续分布函数是正态分布；关于此事实的推导，请参见 Bishop (2006) 第1章。

如果 $p(x, y)$ 是随机变量 $X$ 和 $Y$ 的联合密度函数，那么给定 $X$ 时 $Y$ 的条件熵为

$$H(Y \mid X) = -\int p(x) \left( \int p(y \mid x) \log[p(y \mid x)] dy \right) dx$$
$$= -\int \int p(x, y) \log[p(y \mid x)] dy dx. \tag{2.115}$$

对于第二个等式，我们使用了公式 (2.65)。这正是给定 $x$ 时观测 $y$ 所获得的信息 $-\log[p(y \mid x)]$，在 $x$ 和 $y$ 的联合概率上取平均。如果 $Y$ 独立于 $X$，则 $p(y \mid x) = p(y)$ 且 $H(Y \mid X) = H(Y)$。

我们可以用条件熵来表示与随机向量 $(X, Y)^\top$ 相关的熵 $H(X, Y)$，如下所示：

$$H(X, Y) = -\int \int p(x, y) \log[p(x, y)] dx dy$$
$$= -\int \int p(x, y) \log[p(y \mid x) p(x)] dx dy$$
$$= -\int \int p(x, y) \log[p(y \mid x)] dx dy - \int \int p(x, y) \log[p(x)] dx dy$$
$$= H(Y \mid X) - \int \left( \int p(x, y) dy \right) \log[p(x)] dx$$
$$= H(Y \mid X) - \int p(x) \log[p(x)] dx$$

或

$$H(X, Y) = H(Y \mid X) + H(X). \tag{2.116}$$

### 2.7.1 KL散度

令 $p(x)$ 为随机变量 $X$ 的某个未知密度函数，令 $q(x)$ 表示该密度函数的一个近似。那么，当使用 $q(x)$ 作为 $p(x)$ 的近似时，指定 $X$ 所需的信息由下式给出

$$-\int p(x) \log[q(x)] dx.$$

*更准确地说，是微分熵 (Bishop, 2006)。

相对于正确密度函数所需的*额外信息*称为密度函数 $p(x)$ 和 $q(x)$ 之间的*Kullback–Leibler (KL) 散度*，由下式给出

$$\text{KL}(p, q) = -\int p(x) \log[q(x)] dx - \left( -\int p(x) \log[p(x)] dx \right)$$
$$= -\int p(x) \log \left[ \frac{q(x)}{p(x)} \right] dx. \tag{2.117}$$

可以证明 KL 散度满足（练习 24）

$$\text{KL}(p, q) > 0, \quad p(x) \neq q(x), \quad \text{KL}(p, p) = 0,$$

因此它是 $p(x)$ 和 $q(x)$ 之间不相似性的度量。

### 2.7.2 互信息

考虑由随机变量 $X$ 和 $Y$ 表示的两个灰度图像。它们的联合概率分布是 $p(x, y)$。如果图像完全独立，则

$$p(x, y) = p(x)p(y).$$

因此，它们*不*独立的程度 $I(X, Y)$ 可以用 $p(x, y)$ 和 $p(x)p(y)$ 之间的 KL 散度来度量：

$$I(X, Y) = \text{KL}(p(x, y), p(x)p(y)) = -\int \int p(x, y) \log \left[ \frac{p(x)p(y)}{p(x, y)} \right] dxdy, \tag{2.118}$$

这称为 $X$ 和 $Y$ 之间的*互信息*。展开：

$$I(X, Y) = -\int \int p(x, y) [\log[p(x)] + \log[p(y)] - \log[p(x, y)]] dxdy$$
$$= H(X) + H(Y) + \int \int p(x, y) \log[p(x \mid y)p(y)] dxdy$$
$$= H(X) + H(Y) - H(X \mid Y) - H(Y),$$

因此

$$I(X, Y) = H(X) - H(X \mid Y). \tag{2.119}$$

互信息度量两个图像之间的依赖程度，值为零表示统计独立。这与相关性形成对比，相关性为零仅对正态分布的量意味着统计独立；参见定理 2.9。

在实践中，图像是量化的，因此如果 $p_1$ 和 $p_2$ 是它们的归一化直方图（即 $\sum_i p_1(i) = \sum_i p_2(i) = 1$），$p_{12}$ 是归一化的二维直方图，$\sum_{ij} p_{12}(i, j) = 1$，那么互信息近似为

$$I(1,2) = -\sum_{ij} p_{12}(i, j)\left(\log[p_1(i)] + \log[p_2(j)] - \log[p_{12}(i, j)]\right)$$
$$= \sum_{ij} p_{12}(i, j) \log \frac{p_{12}(i, j)}{p_1(i)p_2(j)}. \tag{2.120}$$

以下代码是（简单的；参见 Kraskov et al. (2004)）计算图 1.1 中 ASTER 图像的 VNIR 波段组合的互信息：

```python
def mi(arr1,arr2):
    '''mutual information of two uint8 arrays '''
    p12 = np.histogram2d(arr1,arr2,bins=256,
                         density=True)[0].ravel()
    p1  = np.histogram(arr1,bins=256,density=True)[0]
    p2  = np.histogram(arr2,bins=256,density=True)[0]
    p1p2 = np.outer(p1,p2).ravel()
    idx = p12>0
    return np.sum(p12[idx]*np.log(p12[idx]/p1p2[idx]))
```

```python
gdal.AllRegister()
infile = 'imagery/AST_20070501.tif'

inDataset = gdal.Open(infile,GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize
image = np.zeros((3,rows*cols))
# VNIR bands
for b in range(3):
    band = inDataset.GetRasterBand(b+1)
    image[b,:]=np.byte(band.ReadAsArray(0,0,cols,rows)).ravel()
```

```python
print(mi(image[0,:],image[1,:]))
print(mi(image[0,:],image[2,:]))
print(mi(image[1,:],image[2,:]))
```

```
1.81539975948
0.507049223344
0.636113398912
```

前两个波段（可见光谱）的互信息或依赖性高于任一可见光波段与第三波段（近红外或植被）的互信息。

## 2.8 练习

1. 推导公式 (2.13)。

2. 令随机变量 $X$ 服从标准正态分布，密度函数为

$$\phi(x) = \frac{1}{\sqrt{2\pi}} \exp(-x^2/2), \quad -\infty < x < \infty.$$

证明随机变量 $|X|$ 的密度函数为

$$p(x) = \begin{cases} 2\phi(x) & \text{for } x > 0 \\ 0 & \text{otherwise.} \end{cases}$$

3. (a) 证明卡方分布可以用下不完全伽马函数表示：

$$P_{\chi^2;m}(z) = \gamma(m/2, z/2).$$

(b) 在 GEE Python API 中使用不完全伽马函数编程实现 `scipy.stats.ch2.ppf()` 函数。

4. 使用公式 (2.8) 和练习 2 的结果，证明随机变量 $Y = X^2$（其中 $X$ 服从标准正态分布）具有自由度为 $m = 1$ 的卡方密度函数，即公式 (2.38)。

5. 如果 $X_1$ 和 $X_2$ 是独立的随机变量，且都服从标准正态分布，证明 $X_1 + X_2$ 服从均值为 0、方差为 2 的正态分布。（提示：写出 $X_1$ 和 $X_2$ 的联合密度函数 $f(x_1, x_2)$。然后将 $x_1$ 视为固定值，并应用定理 2.1。）

6. 根据定理 2.3 证明样本均值

$$\bar{Z} = \frac{1}{m} \sum_{i=1}^{m} Z_i,$$

服从均值为 $\mu$、方差为 $\sigma^2/m$ 的正态分布。

7. 证明对于 $\alpha > 1$，$\Gamma(\alpha) = (\alpha - 1)\Gamma(\alpha - 1)$，因此对于正整数 $n$，$\Gamma(n) = (n - 1)!$（提示：使用分部积分法。）

8. (a) 证明具有伽马概率密度（公式 (2.33)）的随机变量 $Z$ 的均值和方差分别为 $\mu = \alpha\beta$ 和 $\sigma^2 = \alpha\beta^2$。

(b)（定理2.5在 $m = 2$ 时的证明）假设 $Z_1$ 和 $Z_2$ 是独立且服从指数分布的随机变量，其密度函数如公式(2.37)所示。那么，我们可以将 $Z = Z_1 + Z_2$ 的概率分布写成如下形式

$$P(z) = \Pr(Z_1 + Z_2 < z) = \int_0^z \int_0^{z-z_2} \frac{1}{\beta} e^{-z_1/\beta} \frac{1}{\beta} e^{-z_2/\beta} dz_1 dz_2.$$

计算这个二重积分，然后对 $z$ 求导，以证明 $Z$ 的概率密度函数是参数 $\alpha = 2$ 的伽马密度函数，即

$$p(z) = \begin{cases} \frac{1}{\beta^2 \Gamma(2)} z e^{-z/\beta} & \text{当 } z > 0 \\ 0 & \text{其他情况。} \end{cases}$$

9.  通过注意到 $s = x + y$, $u = x/(x + y)$ 的逆变换由 $x = su$, $y = s(1 - u)$ 给出，并应用定理2.2，来证明定理2.7。

10. 对于常数向量 $\boldsymbol{a}$ 和 $\boldsymbol{b}$，以及协方差矩阵为 $\boldsymbol{\Sigma}$ 的随机向量 $\boldsymbol{G}$，证明 $\mathrm{cov}(\boldsymbol{a}^\top \boldsymbol{G}, \boldsymbol{b}^\top \boldsymbol{G}) = \boldsymbol{a}^\top \boldsymbol{\Sigma} \boldsymbol{b}$。

11. 写出当 $\boldsymbol{\Sigma} = \sigma^2 \boldsymbol{I}$ 时的多元正态概率密度函数 $p(\boldsymbol{z})$。证明一维随机变量 $Z$ 的概率密度函数 $p(z)$ 是其特例。利用 $\int_{-\infty}^\infty p(z) dz = 1$ 这一事实，证明 $\langle Z \rangle = \mu$。

12. 给定 $m \times N$（未中心化的）数据矩阵 $\boldsymbol{Z}$，证明协方差矩阵估计可以写成如下形式

$$(m - 1)\boldsymbol{s} = \boldsymbol{Z}^\top \boldsymbol{H} \boldsymbol{Z},$$

其中*中心化矩阵* $\boldsymbol{H}$ 由下式给出

$$\boldsymbol{H} = \boldsymbol{I}_{mm} - \frac{1}{m} \mathbf{1}_m \mathbf{1}_m^\top.$$

证明 $\boldsymbol{H}$ 不仅是对称的，而且是*幂等的*（$\boldsymbol{H}\boldsymbol{H} = \boldsymbol{H}$）。利用这一事实证明 $\boldsymbol{s}$ 是半正定的。

13. 证明公式(2.58)。

14. 在游戏*“让我们做交易！”*中，参赛者被要求在三扇门中选择一扇。其中一扇门后是汽车奖品。参赛者选择后，主持人打开另外两扇门中的一扇，显示后面没有汽车。然后他问参赛者是否愿意改变主意，从原来的选择切换到另一扇未打开的门。使用贝叶斯定理证明她的正确答案是“是”。

15. 从P值的定义出发，我们可以写出

$$\mathcal{P} = 1 - \Pr(Q < q \mid H_0) = 1 - F_0(q),$$

其中 $F_0$ 是在原假设下检验统计量 $Q$ 的概率分布函数。利用 $F_0$ 是单调递增函数这一事实，证明

$$\Pr(F_0(Q) < F_0(q)) = F_0(q)$$

从而得出 $F_0(Q)$（因此 $\mathcal{P}$）服从均匀分布。

16. 编写一个Python脚本，使用随机数生成器 `numpy.random.randn()` 生成两个正态分布，并使用Student-t检验（`scipy.stats.ttest_ind()`）检验它们的均值是否相等，使用 $F$-检验（`scipy.stats.bartlett()`）检验它们的方差是否相等。

17. 证明对于已知方差 $\sigma^2$ 和 $m$ 个样本，检验 $\mu = \mu_0$ 对 $\mu \neq \mu_0$ 的似然比检验的临界区域可以写成

$$\exp\left(-\frac{1}{2\sigma^2/m}(\bar{z} - \mu_0)^2\right) \leq k.$$

18. 证明回归参数估计 $\hat{a}$ 和 $\hat{b}$ 的公式(2.89)。证明这些值对应于拟合优度函数(2.88)的最小值，而不是最大值。

19. 根据不相关误差的误差传播公式，推导公式(2.91)中 $a$ 的不确定性

$$\sigma_a^2 = \sum_{i=1}^n \sigma^2 \left(\frac{\partial a}{\partial y(i)}\right)^2.$$

20. 通过应用向量微分法则最小化拟合优度函数(2.98)，推导公式(2.99)。

21. 编写一个Python程序，计算多光谱图像中光谱波段2对光谱波段1的回归系数。（用于普通线性回归的内置函数是 `numpy.linalg.lstsq()`。）

22. 通过将分子中的 $(y(\nu) - \bar{y})$ 替换为 $(y(\nu) + \hat{y}(\nu) - \hat{y}(\nu) + \bar{y})$ 并展开，来证明公式(2.94)。

23. 证明公式(2.107)和(2.108)等价于公式(2.109)。

24. 凸函数 $f(x)$ 满足 $f(\lambda a + (1-\lambda)b) \leq \lambda f(a) + (1-\lambda)f(b)$。詹森不等式指出，对于任何凸函数 $f(x)$、任何函数 $g(x)$ 和任何概率密度 $p(x)$，

$$\int f(g(x))p(x)dx \geq f\left(\int g(x)p(x)dx\right). \tag{2.121}$$

利用此式证明KL散度满足

$$\mathrm{KL}(p, q) > 0, \quad p(x) \neq q(x), \qquad \mathrm{KL}(p, p) = 0.$$

25. 解释为什么KL散度（公式(2.117)）虽然是两个概率分布之间差异的度量，但不是一个合适的距离度量。

# 3 变换

到目前为止，我们一直将可见光/红外和极化SAR图像视为像素强度的三维数组（列 × 行 × 波段），或多或少直接地表示测量的辐射亮度。在本章中，我们考虑其他更抽象的表示形式，这些表示在图像解释和分析中很有用，并且将在后面的章节中发挥重要作用。

我们在3.1和3.2节中讨论的离散傅里叶变换和小波变换，将给定光谱波段中的像素值转换为空间频率和距离的正交函数的线性组合。因此，它们可以被归类为*空间变换*。另一方面，主成分、最小噪声分数和最大自相关因子变换（3.3至3.5节）在每个像素位置创建所有光谱波段像素强度的新线性组合，可以恰当地称为*光谱变换*（Schowengerdt, 2006）。

## 3.1 离散傅里叶变换

令函数 $g(x)$ 表示沿推扫式传感器一行聚焦的某点 $x$ 处的辐射亮度，$g(j)$ 表示存储在数字图像一行中的相应像素强度。我们可以将 $g(j)$ 近似看作函数 $g(x)$ 的离散采样*，在某个采样间隔 $\Delta$ 下采样 $c$ 次，$c$ 是图像的列数，即

$$g(j) = g(x = j\Delta), \quad j = 0 \dots c - 1.$$

为方便起见，即为了与Python/NumPy数组索引对应，像素从零开始编号，这一约定将在本书其余部分中遵守。间隔 $\Delta$ 是传感器宽度，或者投影回地球表面，是沿轨地面采样距离（GSD）。

> *更准确地说，$g(j)$ 是探测器的空间和光谱响应函数与聚焦信号卷积的结果；参见第4章。

傅里叶分析理论指出，函数 $g(x)$ 可以表示为

$$g(x) = \int_{-\infty}^{\infty} \hat{g}(f)e^{i2\pi fx} df, \quad (3.1)$$

其中 $\hat{g}(f)$ 称为 $g(x)$ 的*傅里叶变换*。公式(3.1)描述了 $x$ 的周期复函数的连续叠加，

$$e^{i2\pi fx} = \cos(2\pi fx) + \mathbf{i}\sin(2\pi fx),$$

其频率为 $f$。通常，频率与时间的倒数（每秒周期数）相关联。当然，这里我们讨论的是*空间频率*，即每米周期数。

通常，我们需要连续的周期函数 $e^{i2\pi fx}$ 来以这种方式表示 $g(x)$。然而，如果 $g(x)$ 本身实际上是以周期 $T$ 周期的，即如果 $g(x+T) = g(x)$，那么公式(3.1)中的积分可以替换为频率为 $kf$（$-\infty < k < \infty$）的*离散*周期函数的无穷级数，其中 $f$ 是*基频* $f = 1/T$：

$$g(x) = \sum_{k=-\infty}^{\infty} \hat{g}(k)e^{i2\pi (kf)x}. \quad (3.2)$$

如果我们认为采样的像素序列 $g(j)$，$j = 0 \dots c - 1$，也是以周期 $T = c\Delta$ 周期的，即在正负两个方向上无限重复自身，那么我们可以将公式(3.2)中的 $x$ 替换为 $j\Delta$，并以类似方式表示 $g(j)$：

$$g(j) = g(j\Delta) = \sum_{k=-\infty}^{\infty} \hat{g}(k)e^{i2\pi (kf)j\Delta} = \sum_{k=-\infty}^{\infty} \hat{g}(k)e^{i2\pi kj/c}, \quad (3.3)$$

其中在最后一个等式中我们使用了 $f\Delta = \Delta/T = 1/c$。

然而，公式(3.3)中求和的极限必须被截断。这是由于在间隔 $\Delta$ 下采样所能测量的最高频率 $k_{max}f$ 存在限制。这个限制称为*奈奎斯特临界频率* $f_N$。它可以通过观察来简单确定：完全描述一个正弦波所需的最小采样数是每个周期两个（例如，在最大值和最小值处）。因此，可测量的最短周期是 $2\Delta$，奈奎斯特频率为

$$f_N = \frac{1}{2\Delta} = \frac{cf}{2}.$$

因此，$k_{max} = c/2$。在公式(3.3)中考虑到这一点，我们得到

$$g(j) = \sum_{k=-c/2}^{c/2} \hat{g}(k)e^{i2\pi kj/c}, \quad j = 0 \dots c - 1. \quad (3.4)$$

## 离散傅里叶变换

截断效应取决于被采样函数 $g(x)$ 的性质。根据*采样定理*（参见例如 Press 等人，2002），如果 $g(x)$ 是*带宽受限*的，即其频率小于 $f_N$，那么它完全由公式 (3.4) 中的样本 $g(j)$ 决定。也就是说，在公式 (3.1) 中，对于所有 $|f| \ge f_N$，有 $\hat{g}(f) = 0$。如果情况并非如此，那么任何超出区间 $(-f_N, f_N)$ 的频率分量都会被虚假地移入该范围，这种现象被称为*混叠*。

为了将公式 (3.4) 转化为更方便的形式，我们需要进行一些简单的变换。首先，注意求和中第一项和最后一项的指数是相等的，即

$$e^{\mathrm{i}2\pi(-c/2)j/c} = e^{-\mathrm{i}\pi j} = (-1)^j = e^{\mathrm{i}\pi j} = e^{\mathrm{i}2\pi(c/2)j/c},$$

因此我们可以将这两项合并，并将公式 (3.4) 等价地写为

$$g(j) = \sum_{k=-c/2}^{c/2-1} \hat{g}(k)e^{\mathrm{i}2\pi kj/c}, \quad j = 0 \dots c - 1.$$

进一步整理，

$$g(j) = \sum_{k=0}^{c/2-1} \hat{g}(k)e^{\mathrm{i}2\pi kj/c} + \sum_{k=-c/2}^{-1} \hat{g}(k)e^{\mathrm{i}2\pi kj/c}$$
$$= \sum_{k=0}^{c/2-1} \hat{g}(k)e^{\mathrm{i}2\pi kj/c} + \sum_{k'=c/2}^{c-1} \hat{g}(k'-c)e^{\mathrm{i}2\pi (k'-c)j/c}$$
$$= \sum_{k=0}^{c/2-1} \hat{g}(k)e^{\mathrm{i}2\pi kj/c} + \sum_{k'=c/2}^{c-1} \hat{g}(k'-c)e^{\mathrm{i}2\pi k'j/c}.$$

因此，我们最终得到

$$g(j) = \sum_{k=0}^{c-1} \hat{g}(k)e^{\mathrm{i}2\pi kj/c}, \quad j = 0 \dots c - 1, \qquad (3.5)$$

前提是当 $k \ge c/2$ 时，我们将 $\hat{g}(k)$ 解释为 $\hat{g}(k-c)$。

公式 (3.5) 是一组包含 $c$ 个未知频率分量 $\hat{g}(k)$ 的 $c$ 个方程。其解被称为*离散傅里叶变换*，由下式给出

$$\hat{g}(k) = \frac{1}{c} \sum_{j=0}^{c-1} g(j)e^{-\mathrm{i}2\pi kj/c}, \quad k = 0 \dots c - 1. \qquad (3.6)$$

这可以从指数函数的正交性（练习 2）得出：

$$\sum_{j=0}^{c-1} e^{\mathrm{i}2\pi(k-k')j/c} = c\delta_{k,k'}, \qquad (3.7)$$

其中 $\delta_{k,k'}$ 是*delta 函数*，

$$\delta_{k,k'} = \begin{cases} 1 & \text{if } k = k' \\ 0 & \text{otherwise.} \end{cases}$$

公式 (3.5) 本身是*离散傅里叶逆变换*。我们写作

$$g(j) \Leftrightarrow \hat{g}(k),$$

以表示 $g(j)$ 和 $\hat{g}(k)$ 构成一个*离散傅里叶变换对*。

从原始像素强度确定公式 (3.6) 中的频率分量，总共似乎需要 $c^2$ 次浮点乘法运算。*快速傅里叶变换* (FFT) 利用复数 $e$ 函数的结构，将此运算量减少到 $c \log c$ 量级，对于大型数组来说，这节省了大量的计算时间。关于 FFT 算法的良好解释，请参见例如 Press 等人 (2002) 或 Gonzalez 和 Woods (2017)。

离散傅里叶变换很容易推广到二维。令 $g(i, j)$，$i = 0 \dots c - 1$，$j = 0 \dots r - 1$，表示一个灰度图像。其离散傅里叶逆变换为

$$g(i, j) = \sum_{k=0}^{c-1} \sum_{\ell=0}^{r-1} \hat{g}(k, \ell) e^{\mathrm{i} 2\pi (ik/c + j\ell/r)} \qquad (3.8)$$

离散傅里叶变换为

$$\hat{g}(k, \ell) = \frac{1}{cr} \sum_{i=0}^{c-1} \sum_{j=0}^{r-1} g(i, j) e^{-\mathrm{i} 2\pi (ik/c + j\ell/r)}. \qquad (3.9)$$

公式 (3.8) 和 (3.9) 中的频率系数 $\hat{g}(k, \ell)$ 是复数。为了将频域中的图像表示为光栅，可以计算其*功率谱*，定义为*

$$P(k, \ell) = |\hat{g}(k, \ell)|^2 = \hat{g}(k, \ell)\hat{g}^*(k, \ell). \qquad (3.10)$$

与其直接显示 $P(k, \ell)$（根据通常的显示惯例，这会将零频率分量 $k = 0, \ell = 0$ 放在左上角），不如利用傅里叶变换的*平移性质*（练习 4）：

$$g(i, j)e^{\mathrm{i} 2\pi (k_0 i/c + \ell_0 j/r)} \Leftrightarrow \hat{g}(k - k_0, \ell - \ell_0). \qquad (3.11)$$

特别地，对于 $k_0 = c/2$ 和 $\ell_0 = r/2$，我们可以写作

$$e^{\mathrm{i} 2\pi (k_0 i/c + \ell_0 j/r)} = e^{\mathrm{i} \pi (i+j)} = (-1)^{i+j}.$$

*复数 $z = x + \mathrm{i}y$ 的模 $|z|$ 是 $\sqrt{x^2 + y^2} = \sqrt{zz^*}$，其中 $z^* = x - \mathrm{i}y$ 是 $z$ 的复共轭；参见附录 A。

因此

$$g(i,j)(-1)^{i+j} \Leftrightarrow \hat{g}(k-c/2, \ell-r/2)$$

所以，如果我们在变换前将图像乘以 $(-1)^{i+j}$，零频率将位于中心。这在以下代码中进行了说明：

```python
import numpy as np
from numpy import fft
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly
import matplotlib.pyplot as plt

gdal.AllRegister()
infile = 'imagery/AST_20070501.tif'

inDataset = gdal.Open(infile, GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize

band = inDataset.GetRasterBand(2)
image = band.ReadAsArray(0, 0, cols, rows)

# arrays of i and j values
a = np.reshape(range(rows*cols),(rows,cols))
i = a % cols
j = a / cols
# shift Fourier transform to center
image = (-1)**(i+j)*image
# compute power spectrum and display
image = np.log(abs(fft.fft2(image))**2)
mn = np.amin(image)
mx = np.amax(image)
plt.imshow((image-mn)/(mx-mn), cmap='gray')
```

上述脚本使用 Python 函数 numpy.fft() 对图像波段执行快速傅里叶变换，并显示功率谱的对数，其中零频率位于中心；参见图 3.1。我们将在下一章讨论卷积和滤波器时再次讨论离散傅里叶变换。

## 3.2 离散小波变换

与傅里叶变换用纯频率函数表示像素强度数组不同，小波变换用在频率和空间范围上都受限的函数来表示图像数组。在许多图像处理应用中，这被证明是特别高效和有用的。引入小波的传统（也是最直观的）方式是基于 Haar 尺度函数（Strang, 1989），Aboufadel 和 Schlicker (1999)，Gonzalez 和 Woods (2017)，我们在这里也将采用这种方法，特别是遵循 Aboufadel 和 Schlicker (1999) 中的推导。

小波变换定义的基础是实值函数的*内积*概念以及相关的*内积空间*（附录 A）。

离散小波变换

**定义 3.1** 如果 $f$ 和 $g$ 是实数集 $\mathbb{R}$ 上的两个实函数，那么它们的内积由下式给出

$$\langle f, g \rangle = \int_{-\infty}^{\infty} f(x)g(x)dx. \quad (3.12)$$

内积空间 $L_2(\mathbb{R})$ 是所有函数 $f : \mathbb{R} \mapsto \mathbb{R}$ 的集合，这些函数满足

$$\langle f, f \rangle = \int_{-\infty}^{\infty} f(x)^2 dx \quad \text{是有限的。} \quad (3.13)$$

### 3.2.1 Haar 小波

Haar 尺度函数是函数

$$\phi(x) = \begin{cases} 1 & \text{if } 0 \le x \le 1 \\ 0 & \text{otherwise} \end{cases} \quad (3.14)$$

如图 3.2 所示。我们将用它来表示像素强度。

表示一行像素强度的量 $g(j)$，$j = 0, c - 1$，可以看作是 $x$ 的分段常数函数。这在图 3.3 中有所指示。横坐标已归一化到区间 $[0, 1]$，因此 $j$

**图 3.3**

区间 $[0, 1]$ 上的一行 $c$ 个像素强度作为分段常数函数 $\bar{g}(x) \in L_2(\mathbb{R})$。在文中，假设 $c = 2^n$，其中 $n$ 为某个整数。

该函数沿像素行以 $1/c$ 为增量测量距离，最后一个像素占据区间 $[\frac{c-1}{c}, 1]$。我们将这个分段常数函数称为 $\bar{g}(x)$，以区别于 $g(j)$。根据定义 3.1，它属于 $L_2(\mathbb{R})$。

现在，令 $V_n$ 为区间 $[0, 1]$ 上*所有*分段常数函数的集合，这些函数可能在有理点 $j \cdot 2^{-n}$ 处不连续，其中 $j$ 和 $n$ 是非负整数。如果图 3.3 中的像素数 $c$ 是 2 的幂，比如 $c = 2^n$，那么 $\bar{g}(x)$ 显然是一个属于 $V_n$ 的函数，即 $\bar{g}(x) \in V_n$。（可能的）不连续点出现在 $x = 1 \cdot 2^{-n}, 2 \cdot 2^{-n} \dots (c-1) \cdot 2^{-n}$。

当然，$V_n$ 的所有成员也属于函数空间 $L_2(\mathbb{R})$，因此 $V_n \subset L_2(\mathbb{R})$。任何以这种方式限制在区间 $[0, 1]$ 上的 $V_n$ 中的函数，都可以表示为*标准 Haar 基函数*的线性组合。这些是图 3.2 中 Haar 尺度函数的缩放和平移版本，构成集合

$$C_n = \{\phi_{n,k}(x) = \phi(2^n x - k) \mid k = 0, 1 \dots 2^n - 1\}, \quad (3.15)$$

参见图 3.4。

注意 $\phi_{0,0}(x) = \phi(x)$。索引 $n$ 对应于 $2^{-n}$ 因子的压缩或尺度变化，而索引 $k$ 将基函数在区间 $[0, 1]$ 上平移。图 3.3 中的像素行可以简单地用标准 Haar 基展开为

$$\bar{g}(x) = g(0)\phi_{n,0}(x) + g(1)\phi_{n,1}(x) + \dots + g(c-1)\phi_{n,c-1}(x)$$
$$= \sum_{j=0}^{c-1} g(j)\phi_{n,j}(x). \quad (3.16)$$

Haar 基函数显然是正交的：

$$\langle \phi_{n,k}, \phi_{n,k'} \rangle = \int_0^1 \phi_{n,k}(x)\phi_{n,k'}(x)dx = \frac{1}{2^n}\delta_{k,k'}. \quad (3.17)$$

因此，展开系数 $g(j)$ 形式上由下式给出

$$g(j) = \frac{\langle \bar{g}, \phi_{n,j} \rangle}{\langle \phi_{n,j}, \phi_{n,j} \rangle} = 2^n \langle \bar{g}, \phi_{n,j} \rangle. \quad (3.18)$$

我们现在将为 $V_n$ 推导一个新的、更有趣的正交基。

首先考虑函数空间 $V_0$ 和 $V_1$，它们分别具有标准 Haar 基 $\{\phi_{0,0}(x)\}$ 和 $\{\phi_{1,0}(x), \phi_{1,1}(x)\}$。根据正交分解定理（附录 A，定理 A.4），$V_1$ 中的任何函数都可以表示为 $V_0$ 的基的线性组合加上某个与 $V_0$ 正交的*残差空间* $V_0^\perp$ 中的函数（即 $V_0^\perp$ 中的任何函数都与 $V_0$ 中的任何函数正交）。这形式上表示为

$$V_1 = V_0 \oplus V_0^\perp. \tag{3.19}$$

例如，$V_1$ 的基函数 $\phi_{1,0}(x)$ 也在 $V_1$ 中，因此可以写成

$$\phi_{1,0}(x) = \frac{\langle \phi_{1,0}, \phi_{0,0} \rangle}{\langle \phi_{0,0}, \phi_{0,0} \rangle} \phi_{0,0}(x) + r(x) = \frac{1}{2} \phi_{0,0}(x) + r(x).$$

函数 $r(x)$ 属于残差空间 $V_0^\perp$。我们看到，在这种情况下，

$$r(x) = \phi_{1,0}(x) - \frac{1}{2} \phi_{0,0}(x) = \phi(2x) - \frac{1}{2} \phi(x).$$

但我们可以将 $\phi(x)$ 表示为 $\phi(x) = \phi(2x) + \phi(2x - 1)$，因此

$$r(x) = \phi(2x) - \frac{1}{2}(\phi(2x) + \phi(2x - 1)) = \frac{1}{2}(\phi(2x) - \phi(2x - 1)) =: \frac{1}{2} \psi(x).$$

函数

$$\psi(x) = \phi(2x) - \phi(2x - 1) \tag{3.20}$$

如图 3.5 所示。它与 $\phi(x)$ 正交，被称为 *Haar 母小波*。因此，$V_1$ 的一个*替代*基是

$$B_1 = \{\phi_{0,0}, \psi_{0,0}\},$$

其中为了保持一致性，我们定义了 $\psi_{0,0}(x) = \psi(x)$。

这个论证可以对 $V_2 = V_1 \oplus V_1^\perp$ 重复（练习 6），以获得 $V_2$ 的基

$$B_2 = \{\phi_{0,0}, \psi_{0,0}, \psi_{1,0}, \psi_{1,1}\}$$

其中现在 $\{\psi_{1,0}, \psi_{1,1}\}$ 是 $V_1^\perp$ 的一个正交基，由下式给出

$$\psi_{1,0} = \psi(2x), \quad \psi_{1,1} = \psi(2x - 1).$$

实际上，这个论证可以无限期地继续下去，因此一般地，$V_n$ 的 *Haar 小波基* 是

$$B_n = \{\phi_{0,0}, \psi_{0,0}, \psi_{1,0}, \psi_{1,1} \dots \psi_{n-1,0}, \psi_{n-1,1} \dots \psi_{n-1,2^{n-1}-1}\},$$

其中 $\{\psi_{m,k} = \psi(2^m x - k) \mid k = 0 \dots 2^m - 1\}$ 是 $V_m^\perp$ 的一个正交基，并且

$$V_n = V_{n-1} \oplus V_{n-1}^\perp = V_0 \oplus V_0^\perp \oplus \dots \oplus V_{n-2} \oplus V_{n-1}^\perp.$$

用这个新基表示，图 3.3 中的函数 $\bar{g}(x)$ 现在可以表示为

$$\bar{g}(x) = \hat{g}(0)\phi_{0,0}(x) + \hat{g}(1)\psi_{0,0}(x) + \dots + \hat{g}(c-1)\psi_{n-1,c-1}(x), \quad (3.21)$$

其中 $c = 2^n$。展开系数 $\hat{g}(j)$ 被称为*小波系数*。它们仍有待确定。

对于 Haar 小波，它们的确定结果相当简单，因为基函数 $(\phi, \psi)$ 与 $2^n$ 分量向量空间之间存在简单的对应关系（Strang, 1989）。例如，考虑 $n = 2$。那么，对应关系是

$$\phi_{0,0} = \begin{pmatrix} 1 & 1 & 1 & 1 \end{pmatrix}, \quad \phi_{1,0} = \begin{pmatrix} 1 & 1 & 0 & 0 \end{pmatrix}, \quad \phi_{1,1} = \begin{pmatrix} 0 & 0 & 1 & 1 \end{pmatrix}, \quad \phi_{2,0} = \begin{pmatrix} 1 & 0 & 0 & 0 \end{pmatrix}, \dots$$

以及

$$\psi_{0,0} = \begin{pmatrix} 1 & 1 & -1 & -1 \end{pmatrix}, \quad \psi_{1,0} = \begin{pmatrix} 1 & -1 & 0 & 0 \end{pmatrix}, \quad \psi_{1,1} = \begin{pmatrix} 0 & 0 & 1 & -1 \end{pmatrix}.$$

因此，正交基 $B_2$ 可以等价地由相互正交的向量表示

$$B_2 = \left\{ \begin{pmatrix} 1 & 1 & 1 & 1 \end{pmatrix}, \begin{pmatrix} 1 & 1 & -1 & -1 \end{pmatrix}, \begin{pmatrix} 1 & -1 & 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 & 1 & -1 \end{pmatrix} \right\}.$$

这为我们提供了方程 (3.21) 中展开的更方便的表示，即

$$\bar{g} = B_n \hat{g}, \quad (3.22)$$

其中 $\bar{g} = (g(0) \dots g(c-1))^\top$ 是原始像素强度的列向量，$\hat{g} = (\hat{g}(0) \dots \hat{g}(c-1))^\top$ 是小波系数的列向量，$B_n$ 是一个变换矩阵，其列是 $B_n$ 的基向量。然后，像素向量的小波系数通过反转表示给出：

$$\hat{g} = B_n^{-1} \bar{g}$$

完整的灰度图像通过首先对其列应用方程 (3.23)，然后对其行应用来变换。这样获得的灰度图像的小波系数往往具有“简单统计特性”（Gonzalez and Woods, 2017），例如，它们可能是近似均值为零的高斯分布。

### 3.2.2 图像压缩

许多小波系数接近于零的事实使得小波变换可用于图像压缩。以下脚本说明了这一点。首先我们定义一个函数来返回 Haar 基函数：

```python
# The Haar mother wavelet
def psi_m(x):
    if x<0:return 0.0
    elif x<=0.5:return 1.0
    elif x<=1.0:return -1.0
    else:return 0.0
# The Haar basis functions
def psi(m,k,n):
    c = 2**n
    result = np.zeros(c)
    x = np.linspace(0,1,num=c)
    for i in range(c):
        result[i] = psi_m((2**m)*x[i]-k)
    return result
```

并用它来生成 $n = 8$ 的基：

```python
# Generate wavelet basis B_8
n = 8
B = np.ones((2**n,2**n))
i = 1
for m in range(n):
    for k in range(2**m):
        B[:,i] = psi(m,k,n)
        i += 1
B = np.mat(B)
```

接下来，我们对上一小节中使用的图像子集执行小波变换：

```python
# 256x256 subset
G = np.mat(image[200:456,200:456])

# Wavelet transformation
Gw = np.mat(np.zeros((256,256)))
# Filter the columns
for j in range(256):
    Gw[:,j] = B.I*G[:,j]
# Filter the rows
for i in range(256):
    Gw[i,:] = (B.I*Gw[i,:].T).T
# Histogram of wavelet coefficients
Gw = np.array(Gw).ravel()
p = plt.hist(Gw,bins=30,range=(-10,10))
```

结果直方图如图 3.6 所示，其中明显可见小波系数紧密分布在零附近，并且在这种情况下，大多数绝对值小于约 2.5。由于变换涉及大量浮点运算，该脚本运行较慢。这将在第 4 章讨论滤波器和快速小波变换时得到解决。

**图 3.6**
Haar 小波系数的直方图。

最后，我们将所有小于 2.0 的小波系数设为零，并反转变换：

```python
# Truncate and reshape
Gw = np.reshape(np.where(np.abs(Gw)<2,0,Gw),(256,256))
```

离散小波变换

```python
# 逆变换
Gw = np.mat(Gw)
Gc = np.mat(np.zeros((256,256)))
for i in range(256):
    Gc[i,:] = (B*Gw[i,:].T).T
for j in range(256):
    Gc[:,j] = B*Gc[:,j]
f, ax = plt.subplots(1,2,figsize=(16,8))
ax[0].imshow(np.array(G)/255,cmap='gray')
ax[1].imshow(np.array(Gc)/255,cmap='gray')
```

原始图像和恢复后的图像如图3.7所示。

![](img/906c77cfcabe075f5091d91461511e4a_117_0.png)

**图3.7**
左：图1.1中Jülich ASTER图像3N波段的256 × 256空间子集。右：转换为Haar小波基$B_8$、压缩并经逆变换恢复后的相同子集。

通过将原始图像及其小波表示转换为稀疏矩阵形式，我们可以看到可实现的压缩量：

```python
from scipy import sparse

sG = sparse.csr_matrix(G)
sGw = sparse.csr_matrix(Gw)
print(sG.data.nbytes)
print(sGw.data.nbytes)
```

```
262144
117088
```

因此，压缩比约为2.3倍，但代价是图3.7中可见的显著退化。

### 3.2.3 多分辨率分析

到目前为止，我们只用标准基$\phi_{n,k}(x) = \phi(2^n x - k)$，$k = 1 \dots 2^n - 1$表示了区间[0, 1]上的函数。我们可以直接将此扩展到定义在所有实数上的函数，但仍然限制在具有*紧支撑*的函数上。这些函数在闭有界区间之外处处为零。因此

$\{\phi(x - k) \mid k \in \mathbb{Z}\}$，

其中$\mathbb{Z}$是*所有*整数的集合，是空间$V_0$的基，该空间包含所有在整数值处可能有间断点的紧支撑分段常数函数。注意$\phi(x - k) = \phi_{0,k}$是$V_0$的*标准正交*基，即

$\langle \phi(x - k), \phi(x - k') \rangle = \delta_{k,k'}$，

而$\phi(2^n x - k) = \phi_{n,k}$（$n > 0$）只是$V_n$的正交基，因为对于相等的$k$，其内积不为1。那么，一般来说，在$j \cdot 2^{-n}$处可能有间断点且具有紧支撑的分段常数函数集合$V_n$的正交基是

$\{\phi(2^n x - k) \mid k \in \mathbb{Z}\}$。(3.24)

甚至可以允许$n < 0$。例如，$n = -1$意味着可能的间断点在偶整数值处。

我们可以将嵌套的分段常数函数子空间的集合视为由Haar尺度函数$\phi$*生成*。这样的集合是*多分辨率分析*（MRA）的一个例子。还有许多其他可能的尺度函数可以定义或生成MRA。尽管子空间将不再由简单的分段常数函数组成，但基于我们对Haar小波的经验，我们可以理解以下定义（Aboufadel and Schlicker, 1999）：

**定义3.2** *一个MRA是一个嵌套子空间的集合*

$\dots \subseteq V_{-1} \subseteq V_0 \subseteq V_1 \subseteq V_2 \subseteq \dots \subseteq L_2(\mathbb{R})$，

*具有以下性质：*

1.  对于任何函数$f \in L_2(\mathbb{R})$，存在一个函数序列，每个$V_n$中一个，该序列收敛到$f$。
2.  所有$V_n$共有的唯一函数是$f(x) = 0$。
3.  函数$f(x) \in V_n$当且仅当$f(2^{-n}x) \in V_0$。
4.  尺度函数$\phi$是函数空间$V_0$的标准正交基，即$\langle \phi(x - k), \phi(x - k') \rangle = \delta_{kk'}$。

显然，Haar MRA满足性质1，因为$L_2(\mathbb{R})$中的任何函数都可以用逐次更精细的分段常数函数以任意精度逼近。对所有$V_n$共有的函数意味着在所有区间上都是分段常数的。$L_2(\mathbb{R})$中具有此性质且紧支撑的唯一函数是$f(x) = 0$，因此Haar MRA也满足性质2。如果$f(x) \in V_1$，那么它在长度为1/2的区间上是分段常数的。因此，函数$f(2^{-1}x)$在长度为1的区间上是分段常数的，即$f(2^{-1}x) \in V_0$，等等，因此性质3也满足。最后，性质4对于Haar尺度函数也成立。

#### 3.2.3.1 膨胀方程与细化系数

在下文中，我们将$\phi(x)$视为任何在定义3.2意义上生成MRA的尺度函数。由于$\{\phi(x - k) \mid k \in \mathbb{Z}\}$是$V_0$的标准正交基，因此$\{\phi(2x - k) \mid k \in \mathbb{Z}\}$是$V_1$的正交基。也就是说，令$f(x) \in V_1$。那么根据性质3，$f(x/2) \in V_0$，因此

$$f(x/2) = \sum_k a_k \phi(x - k),$$

这意味着

$$f(x) = \sum_k a_k \phi(2x - k).$$

特别地，由于$\phi(x) \in V_0 \subset V_1$，我们有*膨胀方程*

$$\phi(x) = \sum_k c_k \phi(2x - k). \tag{3.25}$$

常数$c_k$称为*细化系数*。例如，Haar尺度函数的膨胀方程是

$$\phi(x) = \phi(2x) + \phi(2x - 1),$$

因此细化系数为$c_0 = c_1 = 1$，其他$c_k = 0$。注意$c_0^2 + c_1^2 = 2$。这是细化系数的一个普遍性质：

$$1 = \langle \phi(x), \phi(x) \rangle = \left\langle \sum_k c_k \phi(2x - k), \sum_{k'} c_{k'} \phi(2x - k') \right\rangle = \frac{1}{2} \sum_k c_k^2$$

因此，

$$\sum_{k=-\infty}^{\infty} c_k^2 = 2, \tag{3.26}$$

这也称为*帕塞瓦尔公式*。类似地，可以证明（练习7）

$$\sum_{k=-\infty}^{\infty} c_k c_{k-2j} = 0 \text{ 对于所有 } j \neq 0. \tag{3.27}$$

#### 3.2.3.2 级联算法

一些生成MRA的尺度函数不能表示为简单的解析函数。然而，即使没有生成MRA的尺度函数的简单表示，我们仍然可以使用MRA。例如，一旦我们有了某个尺度函数的细化系数，就可以使用膨胀方程将其近似到任何所需的精度。其思想是用所谓的*级联算法*迭代细化方程，直到它收敛到一个近似$\phi(x)$的点序列。

以下递归方案可用于估计具有最多五个非零细化系数$c_0, c_1 \dots c_4$的尺度函数：

$f_0(x) = \delta_{x,0}$
$f_i(x) = c_0 f_{i-1}(2x) + c_1 f_{i-1}(2x - 1) + c_2 f_{i-1}(2x - 2) + c_3 f_{i-1}(2x - 3) + c_4 f_{i-1}(2x - 4)$。

在此方案中，$x$取值$j/2^n$，其中$j, n$是任意整数。第一个定义是递归的终止条件，将尺度函数近似为零阶的delta函数

$\delta_{x,0} = \begin{cases} 1 & \text{如果 } x = 0 \\ 0 & \text{其他情况。} \end{cases}$

第二个关系使用膨胀方程，根据$(i - 1)$阶近似定义尺度函数的$i$阶近似。我们可以计算值集

$\phi \approx f_n \left( \frac{j}{2^n} \right)$，其中$j = 0 \dots 4 \cdot 2^n$

对于某个$n > 1$，作为$\phi$在区间$[0, 4]$上的逐点近似。此情况下的级联算法如下：

```python
def F(x, i, c):
    if i == 0:
        if x == 0:
            return 1.0
        else:
            return 0.0
    else:
        return c[0]*F(2*x, i-1, c) + c[1]*F(2*x-1, i-1, c) \
               + c[2]*F(2*x-2, i-1, c) + c[3]*F(2*x-3, i-1, c) \
               + c[4]*F(2*x-4, i-1, c)

# Haar细化系数
c = np.zeros(5)
c[0] = 1.0; c[1] = 1.0
```

```python
# 四阶近似
n = 4
x = range(4*2**n)
FF = np.zeros(4*2**n)
for i in range(4*2**n):
    FF[i] = F(x[i]/2**n,n,c)

plt.plot(x,FF)
plt.ylim(-1,2)
```

使用Haar细化系数的结果如图3.8所示，可以看到它是图3.2的近似。

![](img/906c77cfcabe075f5091d91461511e4a_121_0.png)

**图3.8**
使用级联算法和$n = 4$次迭代对Haar尺度函数的近似。

#### 3.2.3.3 母小波

对于一般的MRA，我们还需要推广方程(3.20)，该方程将Haar母小波与尺度函数联系起来。令某个MRA具有由膨胀方程(3.25)定义的尺度函数$\phi$。由于

$$\langle \phi(2x - k), \phi(2x - k) \rangle = \frac{1}{2} \cdot \langle \phi(x), \phi(x) \rangle = \frac{1}{2},$$

函数 $\sqrt{2}\phi(2x-k)$ 既是归一化的也是正交的。我们可以将方程 (3.25) 写成如下形式

$$\phi(x) = \sum_k h_k \sqrt{2}\phi(2x-k), \tag{3.28}$$

其中

$$h_k = \frac{c_k}{\sqrt{2}}.$$

由方程 (3.26) 可得

$$\sum_k h_k^2 = 1. \tag{3.29}$$

现在我们类比方程 (3.28)，假设母小波 $\psi$ 也可以用尺度函数表示为*

$$\psi(x) = \sum_k g_k \sqrt{2}\phi(2x-k). \tag{3.30}$$

由于 $\phi \in V_0$ 且 $\psi \in V_0^\perp$，我们有

$$\langle \phi, \psi \rangle = \sum_k h_k g_k = 0. \tag{3.31}$$

类似地，通过一些简单的指标运算，

$$\langle \psi(x-k), \psi(x-m) \rangle = \sum_i g_i g_{i-2(k-m)} = \delta_{k,m}. \tag{3.32}$$

满足方程 (3.31) 和 (3.32) 的一组系数由下式给出

$$g_k = (-1)^k h_{1-k}. \tag{3.33}$$

因此，我们最终得到了母小波与尺度函数之间的一般关系：

$$\psi(x) = \sum_k (-1)^k h_{1-k} \sqrt{2}\phi(2x-k) = \sum_k (-1)^k c_{1-k} \phi(2x-k). \tag{3.34}$$

#### 3.2.3.4 Daubechies D4 尺度函数

在数字图像分析中非常有用的一类多分辨率分析（MRA）是由 Daubechies 尺度函数及其相关小波生成的（Daubechies, 1988）。例如，Daubechies D4 尺度函数可以通过对 MRA 施加以下两个额外要求来推导（Aboufadel and Schlicker, 1999）：

*系数 $g_k$ 不应与像素强度混淆。

1.  *紧支撑*：要求尺度函数 $\phi(x)$ 在区间 $0 < x < 3$ 之外为零。这意味着细化系数 $c_k$ 在 $k < 0$ 和 $k > 3$ 时消失。要理解这一点，请注意

$$c_{-3} = 2\langle\phi(x), \phi(2x+3)\rangle = \int_0^3 \phi(x)\phi(2x+3)dx = 0$$

对于 $k \le -4$ 和 $k \ge 6$ 的情况类似。因此，从膨胀方程可得，

$$\phi(-1/2) = 0 = c_{-2}\phi(-1+2) + c_{-1}\phi(-1+1) + \dots \quad \text{意味着 } c_{-2} = 0$$

对于 $k = -1, 4, 5$ 的情况类似。因此，从方程 (3.26) 我们可以得出结论

$$c_0^2 + c_1^2 + c_2^2 + c_3^2 = 2 \qquad (3.35)$$

并且从方程 (3.27) 取 $j = 1$，可得

$$c_0c_2 + c_1c_3 = 0. \qquad (3.36)$$

2.  *正则性*：所有常数和线性多项式都可以写成 $V_0$ 的基 $\{\phi(x-k) \mid k \in \mathbb{Z}\}$ 的线性组合。这意味着在将 $f(x) = 1$ 和 $f(x) = x$ 正交分解到该基上时没有残差，即，

$$\int_{-\infty}^{\infty} 1 \cdot \psi(x)dx = \int_{-\infty}^{\infty} x \cdot \psi(x)dt = 0. \qquad (3.37)$$

利用方程 (3.34)，母小波为

$$\psi(x) = -c_0\phi(2x-1) + c_1\phi(2x) - c_2\phi(2x+1) + c_3\phi(2x+2)$$
$$= \sum_{k=0}^3 (-1)^{k+1}c_k\phi(2x-1+k). \qquad (3.38)$$

方程 (3.37) 中的第一个要求直接给出

$$-c_0 + c_1 - c_2 + c_3 = 0. \qquad (3.39)$$

根据第二个要求，我们有

$$0 = \int_{-\infty}^{\infty} x\psi(x)dx = \sum_{k=0}^3 (-1)^{k+1}c_k \int_{-\infty}^{\infty} x\phi(2x-1+k)dx$$
$$= \sum_{k=0}^3 (-1)^{k+1}c_k \int_{-\infty}^{\infty} \frac{u+1-k}{4} \phi(u)du$$
$$= \frac{0}{4} \cdot \int_{-\infty}^{\infty} u\phi(u)du + \frac{-c_0+c_2-2c_3}{4} \int_{-\infty}^{\infty} \phi(u)du,$$

其中使用了方程 (3.39)。因此

$$-c_0 + c_2 - 2c_3 = 0. \qquad (3.40)$$

![](img/906c77cfcabe075f5091d91461511e4a_124_0.png)

**图 3.9**
使用级联算法在 $n = 4$ 次迭代后对 Daubechies D4 尺度函数的近似。

方程 (3.35)、(3.36)、(3.39) 和 (3.40) 构成了一个包含四个未知数的四个（非线性）方程组。一个解由下式给出

$$c_0 = \frac{1+\sqrt{3}}{4}, \quad c_1 = \frac{3+\sqrt{3}}{4}, \quad c_2 = \frac{3-\sqrt{3}}{4}, \quad c_3 = \frac{1-\sqrt{3}}{4},$$

这些被称为 D4 细化系数。图 3.9 显示了使用级联算法确定的相应尺度函数：

```python
# Daubechies D4 refinement coefficients
c = np.zeros(5)
c[0] = (1+np.sqrt(3))/4; c[1] = (3+np.sqrt(3))/4
c[2] = (3-np.sqrt(3))/4; c[3] = (1-np.sqrt(3))/4
c[4] = 0.0

for i in range(4*2**n):
    FF[i] = F(x[i],n,c)

plt.plot(x,FF)
plt.ylim(-1,2)
```

因此，D4 尺度函数及其生成的子空间绝非简单。该尺度函数是连续的，但并非处处可微，并且是自相似的（尾部是整个函数的精确但重新缩放的副本）。尽管如此，D4 小波为数字图像提供了比 Haar 小波更有用的表示。我们将在第 4 章讨论快速小波变换并研究图像处理的金字塔算法时再次讨论它们。

## 3.3 主成分

主成分变换，也称为*主成分分析*（PCA），生成多光谱像素强度的线性组合，这些组合彼此不相关且具有最大方差。具体来说，考虑一个由随机向量 $\boldsymbol{G}$（表示灰度值向量）表示的多光谱图像，并假设 $\langle \boldsymbol{G} \rangle = \boldsymbol{0}$，因此协方差矩阵由 $\boldsymbol{\Sigma} = \langle \boldsymbol{G}\boldsymbol{G}^\top \rangle$ 给出。让我们寻找一个线性组合 $Y = \boldsymbol{w}^\top \boldsymbol{G}$，使其方差 $\boldsymbol{w}^\top \boldsymbol{\Sigma} \boldsymbol{w}$ 最大化。通过选择足够大的 $\boldsymbol{w}$，这个量可以轻易地变得任意大，因此最大化只有在我们以某种方式限制 $\boldsymbol{w}$ 时才有意义。一个方便的约束是 $\boldsymbol{w}^\top \boldsymbol{w} = 1$。根据第 1.6 节的讨论，我们可以通过最大化无约束拉格朗日函数来解决这个问题

$$L = \boldsymbol{w}^\top \boldsymbol{\Sigma} \boldsymbol{w} - \lambda(\boldsymbol{w}^\top \boldsymbol{w} - 1).$$

这直接导致（参见方程 (1.65)）特征值问题

$$\boldsymbol{\Sigma} \boldsymbol{w} = \lambda \boldsymbol{w}. \tag{3.41}$$

将通过求解上述问题获得的 $\boldsymbol{\Sigma}$ 的正交归一化特征向量记为 $\boldsymbol{w}_1 \dots \boldsymbol{w}_N$，并按递减的特征值 $\lambda_1 \ge \dots \ge \lambda_N$ 排序。这些特征向量是*主轴*，相应的线性组合 $\boldsymbol{w}_i^\top \boldsymbol{G}$ 是沿主轴的投影，称为 $\boldsymbol{G}$ 的*主成分*。各个主成分

$$Y_1 = \boldsymbol{w}_1^\top \boldsymbol{G}, \quad Y_2 = \boldsymbol{w}_2^\top \boldsymbol{G}, \quad \dots, \quad Y_N = \boldsymbol{w}_N^\top \boldsymbol{G}$$

可以更紧凑地表示为一个随机向量 $\boldsymbol{Y}$，写作

$$\boldsymbol{Y} = \boldsymbol{W}^\top \boldsymbol{G}, \tag{3.42}$$

其中 $\boldsymbol{W}$ 是列由特征向量组成的矩阵，即，

$$\boldsymbol{W} = (\boldsymbol{w}_1 \dots \boldsymbol{w}_N).$$

清单 3.1：使用 GEE Python API 进行主成分分析。

```python
#!/usr/bin/env python3
# Name: eepca.py
import ee

def pca(image,scale=30,nbands=6,maxPixels=1e9):
    # center the image
    bandNames=image.bandNames()
    meanDict=image.reduceRegion(ee.Reducer.mean(),
                                scale=scale,maxPixels=maxPixels)
    means=ee.Image.constant(meanDict.values(bandNames))
    centered=image.subtract(means)
    # principal components analysis
    pcNames = ['pc'+str(i+1) for i in range(nbands)]
    centered=centered.toArray()
    covar=centered.reduceRegion(
            ee.Reducer.centeredCovariance(),
            scale=scale,maxPixels=maxPixels)
    covarArray=ee.Array(covar.get('array'))
    eigens=covarArray.eigen()
    # get eigenvalues from 1st column
    lambdas=eigens.slice(1, 0, 1)
    # get eigenvectors from rest of array
    eivs=eigens.slice(1, 1)
    centered=centered.toArray(1)
    pcs=ee.Image(eivs).matrixMultiply(centered) \
                        .arrayProject([0]) \
                        .arrayFlatten([pcNames])
    return (pcs,lambdas)

if __name__ == '__main__':
    pass
```

如果主成分向量 $Y$ 的协方差矩阵称为 $\Sigma'$，那么我们有

$$\Sigma' = \langle YY^\top \rangle = \langle W^\top GG^\top W \rangle$$
$$= W^\top \Sigma W = \begin{pmatrix} \lambda_1 & 0 & \cdots & 0 \\ 0 & \lambda_2 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \lambda_N \end{pmatrix} =: \Lambda. \tag{3.43}$$

因此可以看出，特征值是主成分的方差，所有协方差均为零。第一个主成分 $Y_1$ 具有最大方差 $\text{var}(Y_1) = \lambda_1$，第二个主成分 $Y_2$ 在与 $Y_1$ 不相关的条件下具有最大方差 $\text{var}(Y_2) = \lambda_2$，依此类推。原始数据中总方差的比例由前$i$个主成分所解释的多光谱图像方差比例为

$$\frac{\lambda_1 + \dots + \lambda_i}{\lambda_1 + \dots + \lambda_i + \dots + \lambda_N}$$

### 3.3.1 在GEE上进行主成分分析

Google Earth Engine API可以被编程以在Earth Engine服务器上执行主成分分析。清单3.1是将GEE文档中给出的JavaScript PCA代码移植到Python API的版本。该脚本包含在配套软件的`auxil`包中，旨在作为Python模块导入。它展示了使用Python API进行脚本编写的几个方面，值得详细研究。

在第8行和第9行，`Image`对象的`reduceRegion()`方法与`Reducer.mean()`归约器一起使用，返回图像波段均值的字典。字典的键是图像的`bandNames`。在第10行，从字典值构建了一个波段均值的常量图像，然后在第11行从原始图像中减去该常量图像，以生成中心化图像。在第14行，中心化图像被转换为数组形式，这类似于我们所称的数据矩阵。然后再次调用`reduceRegion()`方法（第15-17行），这次使用`Reducer.centeredCovariance()`归约器，以字典形式返回协方差矩阵。实际的矩阵在第18行通过字典键`array`访问。协方差矩阵被对角化（第19行），特征值和特征向量在第20-23行提取（参见GEE文档中关于`ee.Array.slice()`的说明）。最后（第24-27行），主成分被确定为中心化图像数组沿特征向量的投影。

![](img/906c77cfcabe075f5091d91461511e4a_127_0.png)

图3.10 使用清单3.1中的脚本计算的LANDSAT 7 ETM+图像前三个主成分的RGB合成图。

重要的是要认识到，清单3.1中的函数`pca()`实际上并不执行任何计算。它在变量`pcs`和`lambdas`中返回*JavaScript对象表示法*（JSON）结构，这些结构仅描述了需要在GEE服务器上执行的必要计算。只有当用户希望查看结果时，例如显示主成分或打印特征值，这些JSON结构才会被发送到服务器执行。例如，以下Jupyter notebook代码确定了2001年6月26日获取的、位于德国科隆西南部地区的LANDSAT 7 ETM+全场景图像的非热波段的主成分。该脚本还展示了`ipyleaflet`包的使用，以便在Jupyter notebook输出单元格中显示交互式“滑动地图”：

```
import ee
from ipyleaflet import (Map, DrawControl, TileLayer)
from auxil import eepca
ee.Initialize()

def GetTileLayerUrl(image):
    map_id = ee.Image(image).getMapId()
    return map_id["tile_fetcher"].url_format

# get the image
im = ee.Image(
    'LANDSAT/LE07/C02/T1_RT_TOA/LE07_197025_20010626') \
    .select('B1', 'B2', 'B3', 'B4', 'B5','B7')

# perform principal components analysis
pcs, lambdas = eepca.pca(im)

# display default base map and overlay the PCA image
m = Map(center=[50.7, 6.4], zoom=7)
m.add_layer(TileLayer(url=GetTileLayerUrl(
            pcs.select('pc1', 'pc2', 'pc3') \
            .visualize(min=-0.1, max=0.1, opacity=1.0)
        )
    ))

m
```

正是最后一个命令`m`，请求在Jupyter notebook中显示地图和叠加层，才实际触发了服务器端的计算。输出单元格如图3.10所示。为了处理主成分图像，用户可以选择将其导出到自己的GEE资产文件夹、云存储桶或Google Drive，以便最终进行本地处理。例如，在最后一种情况下：

```
gdexporttask = ee.batch.Export.image.toDrive(pcs,
                                description='driveExportTask',
                                folder='EarthEngineImages',
                                fileNamePrefix='ASTER_PCS',
                                scale=30,
                                maxPixels=1e9)
gdexporttask.start()
```

### 3.3.2 图像压缩与重建

如果原始多光谱波段高度相关（通常如此），那么前几个主成分通常会解释图像中总方差的很大一部分。例如，LANDSAT 7 ETM+场景的前三个主成分的彩色合成图基本上显示了六个非热光谱分量中包含的所有信息。因此，主成分变换通常用于图像降维，例如在土地覆盖分类（第6、7和8章）之前。

或者，可以将前几个主成分视为观测图像的主要贡献因子，然后从这些因子重建图像。利用公式（3.42），我们可以通过求逆无损地恢复原始图像：

$$G = (W^\top)^{-1}Y = WY.$$

假设前$r$个主成分解释了数据中的大部分方差，并令$W = (W_r, W_{r-})$，其中

$$W_r = (w_1, \dots w_r), \quad W_{r-} = (w_{r+1}, \dots w_N),$$

类似地

$$Y = \begin{pmatrix} Y_r \\ Y_{r-} \end{pmatrix}.$$

现在从$Y_r = (Y_1 \dots Y_r)^\top$和$W_r$重建$G$：

$$G \approx G_r = W_r Y_r,$$

因此我们可以写成

$$G = W_r Y_r + \epsilon, \tag{3.44}$$

其中*重建误差*$\epsilon$为

$$\epsilon = G - G_r = G - W_r W_r^\top G = (I - W_r W_r^\top)G = W_{r-} W_{r-}^\top G.$$

误差项的协方差矩阵由下式给出

$$\langle \epsilon \epsilon^\top \rangle = \langle W_{r-} W_{r-}^\top G G^\top W_{r-} W_{r-}^\top \rangle$$
$$= \langle W_{r-} Y_{r-} Y_{r-}^\top W_{r-}^\top \rangle \tag{3.45}$$
$$= W_{r-} \Lambda_{r-} W_{r-}^\top,$$

其中

$$\mathbf{\Lambda}_{r-} = \begin{pmatrix} \lambda_{r+1} & 0 & \cdots & 0 \\ 0 & \lambda_{r+2} & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \lambda_N \end{pmatrix}.$$

因此，被忽略的主成分的特征值（方差）越小，重建误差就越小。显然，数据集$\{\mathbf{W}_r, \mathbf{Y}_r\}$可以比原始图像$\mathbf{G}$小得多。公式（3.44）具有*因子分析模型*的形式；参见Mardia等人（1979）。在这种情况下，*因子*是前$r$个主成分。$\mathbf{W}_r$的元素称为*因子载荷*。

清单3.2中的Python脚本说明了使用伊朗伊斯法罕地区的ASTER图像（文件名AST_20050911，仅非热波段，包含在*imagery*文件夹中的ENVI格式中）对$r=2$进行重建的过程，但没有实际保存重建图像；但参见练习11。为清晰起见，使用了转置的数据矩阵，因此代码与上述方程紧密对应。在第38行，打印了重建误差协方差矩阵的一部分。它与公式（3.45）相同，为了比较在第40行打印。从Jupyter notebook运行脚本：

```
run scripts/ex3_1

[[ 48.276122  25.10956254 -33.83129098]
 [ 25.10956254  42.98112067 -33.23172804]
 [-33.83129098 -33.23172804  37.61442228]]
[[ 48.276122  25.10956254 -33.83129098]
 [ 25.10956254  42.98112067 -33.23172804]
 [-33.83129098 -33.23172804  37.61442228]]
<Figure size 640x480 with 0 Axes>
```

我们可以进一步说明（使用scripts子目录中包含的Python脚本pca.py；参见附录C）执行变换：

```
%run scripts/pca -r 2 -n imagery/AST_20050911

---------------- PCA ----------------
Wed Aug 14 18:48:03 2024
Input imagery/AST_20050911
Eigenvalues: [6.11586715e+03 1.77518619e+02
1.32004293e+02 3.14826406e+01  2.11086622e+01
1.57776347e+01 1.32005399e+01 3.77242660e+00
2.65003835e+00]
PCs written to: imagery/AST_20050911_pca
Reconstruction written to: imagery/AST_20050911_recon
elapsed time: 0.36631035804748535
```

标志`-n`抑制图形输出，标志`-r 2`指示脚本从前两个主成分重建原始图像。

![](img/906c77cfcabe075f5091d91461511e4a_132_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_132_1.png)

**图 3.11**
2005年9月11日获取的伊朗伊斯法罕ASTER图像的三个短波红外波段的RGB合成图（2%线性饱和度）（左），以及从第一主成分重建后的图像（右）。

（总共有九个波段）。为了显示结果，我们使用`dispms.py`脚本，并展示三个短波红外波段的原始和重建后的RGB合成图：

```bash
%run scripts/dispms -f imagery/AST_20050911 -p [4,6,9] -e 3 -F imagery/AST_20050911_recon -P [4,6,9] -E 3
```

参见图3.11。

### 3.3.3 原始解

为了在实践中执行PCA，需要根据数据矩阵$\boldsymbol{\mathcal{G}}$计算协方差矩阵$\boldsymbol{\Sigma}$的估计值$\boldsymbol{s}$（参见公式(2.57)），然后求解特征值问题，即公式(3.41)的形式：

$$\boldsymbol{s}\boldsymbol{w} = \frac{1}{m-1}\boldsymbol{\mathcal{G}}^\top\boldsymbol{\mathcal{G}}\boldsymbol{w} = \lambda\boldsymbol{w}. \qquad (3.46)$$

这是PCA的*原始*问题（参见第2.6.4节中关于岭回归的原始和对偶形式的讨论）。第1章的清单1.2和第3章的清单3.2中的Python程序明确地展示了这一过程。

### 3.3.4 对偶解

估计的协方差矩阵$\boldsymbol{s}$的归一化特征向量为$\boldsymbol{w}_i$，$i = 1 \dots N$。如前所述，这些是主向量，我们现在展示如何用Gram矩阵$\mathcal{G}\mathcal{G}^\top$的特征向量来表示它们，该矩阵最初在[第2.6.4节](#section-2-6-4)中与岭回归一起引入。回顾一下，Gram矩阵是对称的、半正定的。

假设观测数$m > N$，并考虑Gram矩阵$\mathcal{G}\mathcal{G}^\top$的一个特征向量-特征值对$(v_i, \lambda_i)$。那么我们可以根据公式3.46写出：

$$s(\mathcal{G}^\top v_i) = \frac{1}{m-1}(\mathcal{G}^\top \mathcal{G})(\mathcal{G}^\top v_i) = \frac{1}{m-1}\mathcal{G}^\top (\mathcal{G}\mathcal{G}^\top)v_i = \frac{1}{m-1}\lambda_i(\mathcal{G}^\top v_i),$$

(3.47)

因此，$(\mathcal{G}^\top v_i, \lambda_i/(m-1))$是$s$的一个特征向量-特征值对。特征向量$\mathcal{G}^\top v_i$的范数为：

$$\|\mathcal{G}^\top v_i\| = \sqrt{v_i^\top \mathcal{G}\mathcal{G}^\top v_i} = \sqrt{\lambda_i}.$$

(3.48)

对于$\lambda_1 > \lambda_2 > \dots \lambda_N > 0$，归一化的主向量$w_i$可以等价地表示为：

$$w_i = \lambda_i^{-1/2}\mathcal{G}^\top v_i, \quad i = 1 \dots N.$$

事实上，Gram矩阵$\mathcal{G}\mathcal{G}^\top$恰好有$N$个正特征值，其余为零（$\mathcal{G}\mathcal{G}^\top$的秩为$N$）。非正式地说，$\mathcal{G}\mathcal{G}^\top$的每个正特征值通过公式(3.47)生成$s$的一个特征向量-特征值对，而$s$只有$N$个特征向量。例如，对于$m = 100$，$N = 2$：

```python
# column-centered data matrix for random 2D data
m, N = 100, 2
G = np.mat(2*np.random.rand(m, N))-1
# covariance matrix
S = G.T*G/(m-1)
# Gram matrix
K = G*G.T
lambda_s, _ = np.linalg.eigh(S)
lambda_k, _ = np.linalg.eigh(K)
# sort eigenvalues in decreasing oder
idx = np.argsort(lambda_s)[::-1]
lambda_s = lambda_s[idx]
idx = np.argsort(lambda_k)[::-1]
lambda_k = lambda_k[idx]
# compare
print(lambda_s)
print(lambda_k[0:3]/(m-1))
```

[0.33175673 0.27894934]
[3.31756725e-01 2.78949340e-01 6.71767647e-17]

$s = \mathcal{G}^\top \mathcal{G}$的特征值等于$k = \mathcal{G}\mathcal{G}^\top$的前两个特征值除以$m - 1$。其余的$m - N$个特征值，除了舍入误差外，为零。

用$m$维对偶向量$\boldsymbol{\alpha}_i = \lambda_i^{-1/2} \boldsymbol{v}_i$表示，我们有：

$$w_i = \mathcal{G}^\top \boldsymbol{\alpha}_i = \sum_{\nu=1}^m (\boldsymbol{\alpha}_i)_\nu g(\nu), \quad i = 1 \dots N. \qquad (3.49)$$

因此，就像岭回归一样，我们通过将参数向量表示为观测值的线性组合来得到对偶形式。任何观测$\boldsymbol{g}$沿主轴的投影为：

$$\boldsymbol{w}_i^\top \boldsymbol{g} = \sum_{\nu=1}^m (\boldsymbol{\alpha}_i)_\nu (g(\nu)^\top \boldsymbol{g}), \quad i = 1 \dots N. \qquad (3.50)$$

因此，我们也可以通过寻找Gram矩阵的特征值和特征向量来执行PCA。观测值$g(\nu)$仅以内积的形式出现，无论是在确定Gram矩阵时，还是在投影任何新观测值时（公式(3.50)）。这构成了非线性或*核*PCA的起点。非线性核将在第4章中引入，应用于非线性PCA，并在第6章的支持向量机分类、第7章的高光谱异常检测和第8章的无监督分类中再次出现。第9章给出了一个用于变化检测的核PCA示例。

## 3.4 最小噪声分量

主成分分析最大化方差。这并不总是能产生所需质量的图像（例如，具有最小噪声）。*最小噪声分量*（MNF）变换（Green等人，1988）可用于最大化*信噪比*（SNR），而不是最大化方差，因此，如果这是期望的标准，它优于PCA。在下文中，我们通过最大化信号方差与噪声方差的比率来直接推导MNF变换。这将涉及求解所谓的*广义特征值问题*。然后我们演示如何仅用主成分分析执行相同的变换。

### 3.4.1 加性噪声

有噪声的多光谱图像$\boldsymbol{G}$通常可以用*加性噪声模型*来表示，即信号和噪声贡献的总和：

$$\boldsymbol{G} = \boldsymbol{S} + \boldsymbol{N}. \qquad (3.51)$$

> *另一方面，SAR图像中的*斑点*现象可以被视为一种乘性噪声；参见第5章。

信号$\boldsymbol{S}$（此处不要与协方差矩阵估计量$\boldsymbol{s}$混淆）被理解为携带感兴趣信息的分量。噪声通常由传感器引入，会破坏信号并掩盖该信息。如果假设两个分量都服从正态分布，其协方差矩阵分别为$\boldsymbol{\Sigma}_S$和$\boldsymbol{\Sigma}_N$，均值为零，并且进一步假设它们不相关，那么图像$\boldsymbol{G}$的协方差矩阵$\boldsymbol{\Sigma}$由下式给出：

$$\boldsymbol{\Sigma} = \langle \boldsymbol{G}\boldsymbol{G}^\top \rangle = \langle (\boldsymbol{S} + \boldsymbol{N})(\boldsymbol{S} + \boldsymbol{N})^\top \rangle = \langle \boldsymbol{S}\boldsymbol{S}^\top \rangle + \langle \boldsymbol{N}\boldsymbol{N}^\top \rangle,$$

根据假设，协方差$\langle \boldsymbol{N}\boldsymbol{S}^\top \rangle$为零。因此，图像协方差矩阵就是信号和噪声贡献的总和：

$$\boldsymbol{\Sigma} = \boldsymbol{\Sigma}_S + \boldsymbol{\Sigma}_N. \tag{3.52}$$

多光谱图像第$i$个波段的信噪比通常表示为信号和噪声分量的方差之比：

$$\text{SNR}_i = \frac{\text{var}(S_i)}{\text{var}(N_i)}, \quad i = 1 \dots N.$$

现在让我们寻找图像波段的线性组合$Y = \boldsymbol{a}^\top \boldsymbol{G}$，使得该比率最大。也就是说，我们希望最大化：

$$\text{SNR} = \frac{\text{var}(\boldsymbol{a}^\top \boldsymbol{S})}{\text{var}(\boldsymbol{a}^\top \boldsymbol{N})} = \frac{\boldsymbol{a}^\top \boldsymbol{\Sigma}_S \boldsymbol{a}}{\boldsymbol{a}^\top \boldsymbol{\Sigma}_N \boldsymbol{a}}. \tag{3.53}$$

右边的二次型之比称为*瑞利商*。根据公式(3.52)，我们可以将公式(3.53)等价地写成：

$$\text{SNR} = \frac{\boldsymbol{a}^\top \boldsymbol{\Sigma} \boldsymbol{a}}{\boldsymbol{a}^\top \boldsymbol{\Sigma}_N \boldsymbol{a}} - 1. \tag{3.54}$$

将其对$\boldsymbol{a}$的向量导数设为零，我们得到：

$$\frac{\partial}{\partial \boldsymbol{a}} \text{SNR} = \frac{1}{\boldsymbol{a}^\top \boldsymbol{\Sigma}_N \boldsymbol{a}} 2\boldsymbol{\Sigma} \boldsymbol{a} - \frac{\boldsymbol{a}^\top \boldsymbol{\Sigma} \boldsymbol{a}}{(\boldsymbol{a}^\top \boldsymbol{\Sigma}_N \boldsymbol{a})^2} 2\boldsymbol{\Sigma}_N \boldsymbol{a} = 0$$

或者等价地：

$$(\boldsymbol{a}^\top \boldsymbol{\Sigma}_N \boldsymbol{a})\boldsymbol{\Sigma} \boldsymbol{a} = (\boldsymbol{a}^\top \boldsymbol{\Sigma} \boldsymbol{a})\boldsymbol{\Sigma}_N \boldsymbol{a}.$$

当$\boldsymbol{a}$求解*对称广义特征值问题*时，满足此条件：

$$\boldsymbol{\Sigma}_N \boldsymbol{a} = \lambda \boldsymbol{\Sigma} \boldsymbol{a}, \tag{3.55}$$

这很容易通过代入看出。在公式(3.55)中，$\boldsymbol{\Sigma}_N$和$\boldsymbol{\Sigma}$都是对称正定的。该方程可以简化为标准形式。

### 3.4.1 通过 Cholesky 分解实现最小噪声分离

我们熟悉的广义特征值问题可以通过对 $\Sigma$ 进行 *Cholesky 分解* 来求解。如附录 A 所述，Cholesky 分解会将 $\Sigma$ 分解为 $\Sigma = LL^\top$，其中 $L$ 是一个下三角矩阵。将其代入公式 (3.55) 可得

$$\Sigma_N a = \lambda LL^\top a$$

或者，将等式两边左乘 $L^{-1}$ 并插入恒等式 $(L^\top)^{-1}L^\top$，得到

$$L^{-1}\Sigma_N(L^\top)^{-1}L^\top a = \lambda L^\top a.$$

现在令 $b = L^\top a$。根据逆运算和转置运算的可交换性，可得

$$[L^{-1}\Sigma_N(L^{-1})^\top]b = \lambda b, \quad (3.56)$$

这是一个关于对称矩阵 $L^{-1}\Sigma_N(L^{-1})^\top$ 的标准特征值问题。设其（正交归一化的）特征向量为 $b_i, i = 1 \dots N$。则有

$$b_i^\top b_j = a_i^\top LL^\top a_j = a_i^\top \Sigma a_j = \delta_{ij}.$$

因此，我们看到变换后的分量 $Y_i = a_i^\top G$ 的方差均为 1：

$$\text{var}(Y_i) = a_i^\top \Sigma a_i = 1, \quad i = 1 \dots N,$$

并且它们互不相关：

$$\text{cov}(Y_i, Y_j) = a_i^\top \Sigma a_j = 0, \quad i, j = 1 \dots N, i \neq j.$$

清单 3.3 展示了一个使用 Cholesky 分解求解广义特征值问题的 Python 例程。Cholesky 算法是显式编程的，但我们同样可以使用 `numpy.linalg.cholesky()` 函数。

根据定义 $A = (a_1, a_2 \dots a_N)$，完整的最小噪声分离 (MNF) 变换可以表示为

$$Y = A^\top G, \quad (3.57)$$

其形式类似于主成分变换，即公式 (3.42)。$Y$ 的协方差矩阵为（与公式 (3.43) 比较）

$$\Sigma' = A^\top \Sigma A = I, \quad (3.58)$$

其中 $I$ 是 $N \times N$ 的单位矩阵。

*如 http://en.wikipedia.org/wiki/Cholesky_decomposition 中所述。

### 清单 3.3：在 Python 中通过 Cholesky 分解求解广义特征值问题（摘自 auxil.auxil1.py）。

```python
def choldc(A):
    '''Cholesky-Banachiewicz algorithm,
        A is a numpy matrix'''
    L = A - A
    for i in range(len(L)):
        for j in range(i):
            sm = 0.0
            for k in range(j):
                sm += L[i,k]*L[j,k]
            L[i,j] = (A[i,j]-sm)/L[j,j]
        sm = 0.0
        for k in range(i):
            sm += L[i,k]*L[i,k]
        L[i,i] = math.sqrt(A[i,i]-sm)
    return L

def geneiv(A,B):
    '''solves A*x = lambda*B*x for numpy matrices A, B
        returns eigenvectors in columns'''
    Li = np.linalg.inv(choldc(B))
    C = Li*A*(Li.transpose())
    C = np.asmatrix((C + C.transpose())*0.5,np.float32)
    lambdas,V = np.linalg.eig(C)
    return lambdas, Li.transpose()*V
```

根据公式 (3.54)，特征值 $\lambda_i$ 对应的信噪比 (SNR) 恰好为

$$\text{SNR}_i = \frac{\boldsymbol{a}_i^\top \boldsymbol{\Sigma} \boldsymbol{a}_i}{\boldsymbol{a}_i^\top (\lambda_i \boldsymbol{\Sigma} \boldsymbol{a}_i)} - 1 = \frac{1}{\lambda_i} - 1. \qquad (3.59)$$

因此，对应于 *最小* 特征值 $\lambda_i$ 的投影 $Y_i = \boldsymbol{a}_i^\top \boldsymbol{G}$ 将具有最大的信噪比。注意，根据公式 (3.55)，我们可以写成

$$\boldsymbol{\Sigma}_N \boldsymbol{A} = \boldsymbol{\Sigma} \boldsymbol{A} \boldsymbol{\Lambda}, \qquad (3.60)$$

其中 $\boldsymbol{\Lambda}$ 是对角矩阵，其对角元素为 $\lambda_1 \dots \lambda_N$。

### 3.4.2 通过 PCA 实现最小噪声分离

MNF 变换也可以通过求解两个连续的普通特征值问题来实现，正如我们现在将要展示的，这与上述推导是等价的。

第一步，将观测值 $\boldsymbol{G}$ 中的噪声贡献进行“白化”，即执行一个变换，使得噪声分量 $\boldsymbol{N}$ 的协方差矩阵变为单位矩阵 $\Sigma_N = I$。这可以通过首先执行一个使 $\Sigma_N$ 对角化的变换来实现。假设此操作的变换矩阵为 $C$，结果随机向量为 $Z$。则有

$$Z = C^\top G, \quad C^\top \Sigma_N C = \Lambda_N, \quad C^\top C = I, \tag{3.61}$$

其中 $\Lambda_N$ 是一个对角矩阵，其对角元素是变换后噪声分量 $C^\top N$ 的方差。接下来应用变换 $\Lambda_N^{-1/2}$（其对角元素是 $\Lambda_N$ 对角元素的平方根）得到一个新的随机向量 $X$，

$$X = \Lambda_N^{-1/2} Z = \Lambda_N^{-1/2} C^\top G.$$

那么噪声分量 $\Lambda_N^{-1/2} C^\top N$ 的协方差矩阵为

$$\Lambda_N^{-1/2} \Lambda_N \Lambda_N^{-1/2} = I,$$

如预期那样，噪声贡献已被“白化”。在此阶段，变换后的随机向量 $X$ 的协方差矩阵为

$$\Sigma_X = \Lambda_N^{-1/2} C^\top \Sigma C \Lambda_N^{-1/2}. \tag{3.62}$$

第二步，对 $X$ 执行普通的主成分变换，最终得到代表 MNF 分量的随机向量 $Y$：

$$Y = B^\top X, \quad B^\top \Sigma_X B = \Lambda_X, \quad B^\top B = I. \tag{3.63}$$

因此，整体变换为

$$Y = B^\top \Lambda_N^{-1/2} C^\top G = A^\top G, \tag{3.64}$$

其中 $A = C \Lambda_N^{-1/2} B$。为了证明此变换确实等价于求解广义特征值问题，即公式 (3.60)，考虑

$$\begin{aligned} \Sigma_N A &= \Sigma_N C \Lambda_N^{-1/2} B \\ &= C \Lambda_N \Lambda_N^{-1/2} B \quad \text{根据公式 (3.61)} \\ &= C \Lambda_N^{1/2} B \\ &= C \Lambda_N^{1/2} (\Sigma_X B \Lambda_X^{-1}) \quad \text{根据公式 (3.63)} \\ &= C \Lambda_N^{1/2} \Lambda_N^{-1/2} C^\top \Sigma C \Lambda_N^{-1/2} B \Lambda_X^{-1} \quad \text{根据公式 (3.62)} \\ &= \Sigma A \Lambda_X^{-1}. \end{aligned} \tag{3.65}$$

这与公式 (3.60) 相同，只是 $\Lambda$ 被替换为 $\Lambda_X^{-1}$，即

$$\lambda_{X_i} = \frac{1}{\lambda_i} = \text{SNR}_i + 1, \quad i = 1 \dots N,$$

其中使用了公式 (3.59)。注意，这里返回的 MNF 分量与第 3.4.1 节中的不同，它们不具有单位方差。它们的方差是特征值 $\lambda_{X_i}$。它们等于信噪比加一，因此值为一对应于“纯噪声”。

## 3.5 空间相关性

在执行 MNF 变换之前，当然需要估计图像协方差矩阵 $\Sigma$ 和噪声协方差矩阵 $\Sigma_N$。前者没有问题，但如何估计噪声协方差矩阵呢？可以利用图像的空间特性来估计 $\Sigma_N$，其依据是相邻像素的强度通常近似恒定。这一特性被量化为图像的 *自相关*。我们将首先找到一个最大化自相关的光谱变换，然后看看如何将其与图像噪声统计联系起来。

### 3.5.1 最大自相关因子

令 $\boldsymbol{x} = (x_1, x_2)^\top$ 表示图像 $\boldsymbol{G}$ 中一个像素的坐标，并假设 $\langle \boldsymbol{G} \rangle = 0$。*空间协方差* $C(\boldsymbol{x}, \boldsymbol{h})$ 定义为原始图像（由 $\boldsymbol{G}(\boldsymbol{x})$ 表示）与其自身平移 $\boldsymbol{h} = (h_1, h_2)^\top$ 后的协方差，

$$C(\boldsymbol{x}, \boldsymbol{h}) = \langle \boldsymbol{G}(\boldsymbol{x})\boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})^\top \rangle. \tag{3.66}$$

我们做所谓的 *二阶平稳性* 假设，即 $C(\boldsymbol{x}, \boldsymbol{h}) = C(\boldsymbol{h})$ 与 $\boldsymbol{x}$ 无关。那么 $C(\boldsymbol{0}) = \langle \boldsymbol{G}\boldsymbol{G}^\top \rangle = \Sigma$，并且

$$\begin{aligned} C(-\boldsymbol{h}) &= \langle \boldsymbol{G}(\boldsymbol{x})\boldsymbol{G}(\boldsymbol{x} - \boldsymbol{h})^\top \rangle \\ &= \langle \boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})\boldsymbol{G}(\boldsymbol{x})^\top \rangle \\ &= \langle (\boldsymbol{G}(\boldsymbol{x})\boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})^\top)^\top \rangle \\ &= C(\boldsymbol{h})^\top. \end{aligned} \tag{3.67}$$

*多元变异函数* $\Gamma(\boldsymbol{h})$ 定义为差值图像 $\boldsymbol{G}(\boldsymbol{x}) - \boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})$ 的协方差矩阵，

$$\begin{aligned} \Gamma(\boldsymbol{h}) &= \langle (\boldsymbol{G}(\boldsymbol{x}) - \boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h}))(\boldsymbol{G}(\boldsymbol{x}) - \boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h}))^\top \rangle \\ &= \langle \boldsymbol{G}(\boldsymbol{x})\boldsymbol{G}(\boldsymbol{x})^\top \rangle + \langle \boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})\boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})^\top \rangle \\ &\quad - \langle \boldsymbol{G}(\boldsymbol{x})\boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})^\top \rangle - \langle \boldsymbol{G}(\boldsymbol{x} + \boldsymbol{h})\boldsymbol{G}(\boldsymbol{x})^\top \rangle \\ &= 2\Sigma - C(\boldsymbol{h}) - C(-\boldsymbol{h}). \end{aligned} \tag{3.68}$$

现在让我们看看原始图像投影 $Y = \boldsymbol{a}^\top \boldsymbol{G}$ 的协方差。

以及平移后的图像。这由下式给出

$$\begin{aligned}
\operatorname{cov}(\boldsymbol{a}^{\top} G(\boldsymbol{x}), \boldsymbol{a}^{\top} G(\boldsymbol{x}+\boldsymbol{h})) &= \boldsymbol{a}^{\top}\langle G(\boldsymbol{x}) G(\boldsymbol{x}+\boldsymbol{h})^{\top}\rangle \boldsymbol{a} \\
&= \boldsymbol{a}^{\top} C(\boldsymbol{h}) \boldsymbol{a} \\
&= \boldsymbol{a}^{\top} C(-\boldsymbol{h}) \boldsymbol{a} \\
&= \frac{1}{2} \boldsymbol{a}^{\top}(C(\boldsymbol{h})+C(-\boldsymbol{h})) \boldsymbol{a},
\end{aligned}$$

其中我们使用了公式 (3.67)。由公式 (3.68) 可知，$C(\boldsymbol{h})+C(-\boldsymbol{h}) = 2\boldsymbol{\Sigma} - \boldsymbol{\Gamma}(\boldsymbol{h})$，因此我们可以将公式 (3.69) 写成如下形式

$$\operatorname{cov}(\boldsymbol{a}^{\top} G(\boldsymbol{x}), \boldsymbol{a}^{\top} G(\boldsymbol{x}+\boldsymbol{h})) = \boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a} - \frac{1}{2} \boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}. \tag{3.70}$$

因此，投影的*空间自相关*由下式给出

$$\begin{aligned}
\operatorname{corr}(\boldsymbol{a}^{\top} G(\boldsymbol{x}), \boldsymbol{a}^{\top} G(\boldsymbol{x}+\boldsymbol{h})) &= \frac{\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a} - \frac{1}{2} \boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}}{\sqrt{\operatorname{var}(\boldsymbol{a}^{\top} G(\boldsymbol{x})) \operatorname{var}(\boldsymbol{a}^{\top} G(\boldsymbol{x}+\boldsymbol{h}))}} \\
&= \frac{\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a} - \frac{1}{2} \boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}}{\sqrt{(\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a})(\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a})}} \\
&= 1 - \frac{1}{2} \frac{\boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}}{\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a}}.
\end{aligned}$$

*最大自相关因子 (MAF)* 变换确定了使公式 (3.71) 最大化的向量 $\boldsymbol{a}$。我们通过最小化瑞利商来获得它

$$R(\boldsymbol{a}) = \frac{\boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}}{\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a}}.$$

令向量导数等于零得到

$$\frac{\partial R}{\partial \boldsymbol{a}} = \frac{1}{\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a}} \frac{1}{2} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a} - \frac{\boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}}{(\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a})^{2}} \frac{1}{2} \boldsymbol{\Sigma} \boldsymbol{a} = 0$$

或

$$(\boldsymbol{a}^{\top} \boldsymbol{\Sigma} \boldsymbol{a}) \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a} = (\boldsymbol{a}^{\top} \boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a}) \boldsymbol{\Sigma} \boldsymbol{a}.$$

当 $\boldsymbol{a}$ 求解广义特征值问题时，满足此条件

$$\boldsymbol{\Gamma}(\boldsymbol{h}) \boldsymbol{a} = \lambda \boldsymbol{\Sigma} \boldsymbol{a}, \tag{3.72}$$

可以看出，其形式与公式 (3.55) 相同，只是用 $\boldsymbol{\Gamma}(\boldsymbol{h})$ 替换了噪声协方差矩阵 $\boldsymbol{\Sigma}_{N}$。同样，$\boldsymbol{\Gamma}(\boldsymbol{h})$ 和 $\boldsymbol{\Sigma}$ 都是对称的，且后者也是正定的。我们像之前一样，通过 Cholesky 分解得到标准特征值问题

$$[\boldsymbol{L}^{-1} \boldsymbol{\Gamma}(\boldsymbol{h})(\boldsymbol{L}^{-1})^{\top}] \boldsymbol{b} = \lambda \boldsymbol{b}, \tag{3.73}$$

其中对称矩阵为 $L^{-1}\Gamma(h)(L^{-1})^\top$，且 $b = L^\top a$。

令公式 (3.73) 的特征值按从小到大的顺序排列，$\lambda_1 \le \dots \le \lambda_N$，对应的（正交）特征向量为 $b_i$。我们有

$$b_i^\top b_j = a_i^\top L L^\top a_j = a_i^\top \Sigma a_j = \delta_{ij} \tag{3.74}$$

因此，与 MNF 变换的分量类似，MAF 分量 $Y_i = a_i^\top G$，$i = 1 \dots N$，是正交（不相关）的，且具有单位方差。此外，根据公式 (3.71)，

$$\text{corr}(a_i^\top G(x), a_i^\top G(x+h)) = 1 - \frac{1}{2}\lambda_i, \quad i = 1 \dots N, \tag{3.75}$$

并且第一个 MAF 分量具有最大的自相关性。

### 3.5.2 噪声估计

公式 (3.72) 和公式 (3.55) 的相似性源于这样一个事实：在相当普遍的情况下，$\Gamma(h)$ 与 $\Sigma_N$ 成正比。我们可以如下证明这一点（Green 等人，1988）。令

$$G(x) = S(x) + N(x)$$

并假设

$$\langle S(x)N(x)^\top \rangle = 0$$
$$\langle S(x)S(x \pm h)^\top \rangle = b_h \Sigma_S \tag{3.76}$$
$$\langle N(x)N(x \pm h)^\top \rangle = c_h \Sigma_N,$$

其中 $b_h$ 和 $c_h$ 是常数。在这些假设下，由公式 (3.67) 可知 $C(h) = C(-h)$，并且由公式 (3.68) 可以得出

$$\Gamma(h) = 2(\Sigma - C(h)). \tag{3.77}$$

但根据公式 (3.66)

$$C(h) = \langle (S(x) + N(x))(S(x + h) + N(x + h))^\top \rangle$$

或根据公式 (3.76)，

$$C(h) = b_h \Sigma_S + c_h \Sigma_N. \tag{3.78}$$

最后，结合公式 (3.77)、(3.78) 和 (3.52) 得到

$$\frac{1}{2}\Gamma(h) = (1 - b_h)\Sigma + (b_h - c_h)\Sigma_N. \tag{3.79}$$

对于具有高空间相干性的信号和随机（“椒盐”）噪声，我们预期在公式 (3.76) 中

$$b_h \approx 1 \gg c_h$$

因此，由公式 (3.79) 可知

$$\Sigma_N \approx \frac{1}{2}\Gamma(h). \tag{3.80}$$

因此，我们可以通过估计多元变异函数

$$\Gamma(h) = \langle (G(x) - G(x + h))(G(x) - G(x + h)^\top) \rangle$$

并将结果除以 2 来获得噪声协方差矩阵的估计值。这在代码清单 3.4 中进行了说明。在那里，矩阵 $\Gamma(h)$ 是通过计算图像与其自身（水平平移一个像素）的差值的协方差矩阵来确定的。* 这是图 1.1 中 ASTER 图像的九个光学和红外波段的结果。

> *这往往会高估信号本身变化相当大的图像中的噪声。噪声测定应限制在具有尽可能少细节结构的区域。

### 代码清单 3.4：在 Python 中通过单像素平移的差值估计噪声协方差矩阵。

```python
#!/usr/bin/env python3
#Name:  ex3_2.py
import numpy as np
from osgeo import gdal
import sys
from osgeo.gdalconst import GA_ReadOnly

def noisecovar(infile):
    gdal.AllRegister()
    inDataset = gdal.Open(infile,GA_ReadOnly)
    cols = inDataset.RasterXSize
    rows = inDataset.RasterYSize
    bands = inDataset.RasterCount
    #  data matrix for difference images
    D = np.zeros((cols*rows,bands))
    for b in range(bands):
        band = inDataset.GetRasterBand(b+1)
        tmp = band.ReadAsArray(0,0,cols,rows)
        D[:,b] = (tmp-np.roll(tmp,1,axis=0)).ravel()
    #  noise covariance matrix
    return np.mat(D).T*np.mat(D)/(2*(rows*cols-1))

if __name__ == '__main__':
    infile = sys.argv[1]
    S_N = noisecovar(infile)
    np.set_printoptions(precision=2, suppress=True)
    print('Noise covariance, file %s'%infile)
    print(S_N)
```

AST_20070501_mnf.tif: linear2pc: (1, 2, 3): [0, 0, 1000, 1000]

![](img/906c77cfcabe075f5091d91461511e4a_143_0.png)

**图 3.12**
图 1.1 中 ASTER 图像的 MNF 波段 1、2、3 的 RGB 彩色合成图。

```
run scripts/ex3_2 imagery/AST_20070501.tif
Noise covariance, file imagery/AST_20070501.tif
[[15.89 15.5  -0.21  1.45  0.45  0.51  0.44  0.36  0.24]
 [15.5  16.93 -2.69  1.58  0.5   0.57  0.49  0.4   0.26]
 [-0.21 -2.69 24.95 -0.17 -0.1  -0.11 -0.1  -0.08 -0.06]
 [ 1.45  1.58 -0.17  0.21  0.06  0.07  0.06  0.05  0.03]
 [ 0.45  0.5  -0.1   0.06  0.02  0.02  0.02  0.02  0.01]
 [ 0.51  0.57 -0.11  0.07  0.02  0.03  0.02  0.02  0.01]
 [ 0.44  0.49 -0.1   0.06  0.02  0.02  0.02  0.02  0.01]
 [ 0.36  0.4  -0.08  0.05  0.02  0.02  0.02  0.01  0.01]
 [ 0.24  0.26 -0.06  0.03  0.01  0.01  0.01  0.01  0.01]]
```

## 3.6 练习

1.  证明对于公式 (3.1) 中的 $g(x) = \sin(2\pi x)$，公式 (3.4) 中对应的频率系数为

    $$\hat{g}(-1) = -\frac{1}{2\mathrm{i}}, \quad \hat{g}(1) = \frac{1}{2\mathrm{i}},$$

    且对于其他 $k$，$\hat{g}(k) = 0$。

2.  利用公式 (3.7) 来验证公式 (3.6)。

3.  根据公式 (3.5) 计算序列 2, 4, 6, 8 的离散傅里叶变换。你需要解四个联立方程，其中第一个是

    $$2 = \hat{g}(0) + \hat{g}(1) + \hat{g}(2) + \hat{g}(3).$$

    使用以下 Python 代码验证你的结果：

    ```python
    >>> fft.fft([2,4,6,8])/4
    ```

4.  证明傅里叶平移性质，即公式 (3.11)。

5.  利用正交性性质，即公式 (3.7)，推导帕塞瓦尔定理的离散形式，

    $$\sum_{k=0}^{c-1} |\hat{g}(k)|^2 = \frac{1}{c} \sum_{j=0}^{c-1} |g(j)|^2.$$

6.  证明

    $$B_2 = \{\phi_{0,0}(x), \psi_{0,0}(x), \psi_{1,0}(x), \psi_{1,1}(x)\},$$

    其中

    $$\psi_{1,0}(x) = \psi(2x), \quad \psi_{1,1}(x) = \psi(2x-1)$$

    是子空间 $V_1^\perp$ 的一个正交基。

7.  证明公式 (3.27)。

8.  可以证明，对于任何多分辨率分析 (MRA)，$\int_{-\infty}^{\infty} \phi(x) dx \neq 0$。证明这蕴含着细化系数满足

    $$\sum_k c_k = 2.$$

9.  三次 B 样条小波的细化系数为 $c_0 = c_4 = 1/8$，$c_1 = c_3 = 1/2$，$c_2 = 3/4$。使用级联算法（在笔记本 `Chapter3.ipynb` 中）来显示尺度函数。

10. (a) (Strang and Nguyen, 1997) 给定具有 $n$ 个非零细化系数 $c_0 \dots c_{n-1}$ 的伸缩方程 (3.25)，基于级联算法论证尺度函数 $\phi(x)$ 在区间 $[0, n-1]$ 之外必须为零。

    (b) 证明 $\phi(x)$ 的支撑集（支撑范围）覆盖整个区间 $[0, n-1]$。

11. 完成代码清单 3.2 中的 Python 脚本，使其能将重建的图像存储到磁盘。

12. 如第 3.3.3 节所述，对于主成分分析 (PCA)，我们根据 $m \times N$ 的数据矩阵 $\mathcal{G}$ 来估计图像的协方差矩阵 $\Sigma$，并求解特征值问题

    $$\frac{1}{m-1} \mathcal{G}^\top \mathcal{G} w = \lambda w.$$

    或者，考虑 $\mathcal{G}$ 本身的奇异值分解：

    $$\mathcal{G} = U W V^\top,$$

    其中 $U$ 是 $m \times N$，$V$ 是 $N \times m$，$W$ 是一个 $N \times N$ 的对角矩阵，且

    $$U^\top U = V^\top V = I.$$

    解释为什么 $V$ 的列是该变换的主轴（特征向量），以及相应的方差（特征值）与 $W$ 对角元素的平方成正比。

13. 以下程序

    ```python
    # a 2D two-class image
    n1 = np.random.randn(1000)
    n2 = n1 + np.random.randn(1000)
    B1 = np.zeros((1000,2))
    B2 = np.zeros((1000,2))
    B1[:,0] = n1
    B1[:,1] = n2
    B2[:,0] = n1+4
    B2[:,1] = n2
    G = np.concatenate((B1,B2))
    # center the image
    G[:,0] = G[:,0] - np.mean(G[:,0])
    # estimate covariance and diagonalize
    C = np.mat(G).T*np.mat(G)/2000
    _,U = np.linalg.eigh(C)
    # slopes of the principal axes
    s1 = U[1,1]/U[0,1]
    s2 = U[1,0]/U[0,0]
    # plot
    plt.xlim((-5,5))
    plt.ylim((-5,5))
    plt.plot(G[:,0], G[:,1], 'b.',
             [-5,5], [-5*s1,5*s1], 'k',
             [-5,5], [-5*s2,5*s2], 'k')
    ```

    模拟了二维特征空间中的两类观测值 $B_1$ 和 $B_2$，并计算了合并数据的主轴；参见图 3.14。虽然这两类在二维空间中是可分的，但它们沿 $x$ 轴或 $y$ 轴或任一主轴的一维投影显然不可分。因此，使用 PCA 进行降维会导致关于类别结构的信息大量丢失。*费舍尔线性判别* 将观测值 $g$ 投影到一个方向 $w$ 上，使得投影 $v = w^\top g$ 的类均值平方差与其总体方差之比 $J(w)$ 最大化 (Duda and Hart, 1973)。具体地，定义

    $$m_i = \frac{1}{n_i} \sum_{g \in B_i} g, \quad C_i = \frac{1}{n_i} \sum_{g \in B_i} (g - m_i)(g - m_i)^\top, \quad i = 1, 2.$$

    (a) 证明目标函数可以写成以下形式

    $$J(\boldsymbol{w}) = \frac{\boldsymbol{w}^\top \boldsymbol{C}_B \boldsymbol{w}}{\boldsymbol{w}^\top (\boldsymbol{C}_1 + \boldsymbol{C}_2) \boldsymbol{w}},$$

    其中 $\boldsymbol{C}_B = (\boldsymbol{m}_1 - \boldsymbol{m}_2)(\boldsymbol{m}_1 - \boldsymbol{m}_2)^\top$。

    (b) 证明所需的投影方向由下式给出

    $$\boldsymbol{w} = (\boldsymbol{C}_1 + \boldsymbol{C}_2)^{-1} (\boldsymbol{m}_1 - \boldsymbol{m}_2).$$

    (c) 修改上述脚本以计算并绘制投影方向 $\boldsymbol{w}$。

14. 以代码清单 3.1 和 3.3 为起点，编写一个 Python 模块，以便在 GEE Python API 上执行最小噪声分离 (MNF) 变换。

15. 根据公式 (3.50) 证明，主成分的方差由格拉姆矩阵的特征值 $\lambda_i$ 给出：

    $$\operatorname{var}(\boldsymbol{w}_i^\top \boldsymbol{g}) = \frac{\lambda_i}{m - 1}.$$

16. 为 MNF 变换建立原始问题和对偶问题。（*提示：* 类似于 PCA 的情况，公式 (3.49)，可以通过令 $\boldsymbol{a} \propto \mathcal{G}^\top \boldsymbol{\alpha}$ 来获得对偶问题。）将对偶问题写成对称广义特征值问题的形式。它能用 Cholesky 分解求解吗？

# 4 滤波器、核与场

本章内容较为综合，主要目的是巩固和扩展前面章节介绍的材料，并为本书其余部分奠定基础。在第 4.1 和 4.2 节中，基于第 3 章介绍的离散傅里叶变换，引入了离散卷积的概念，并讨论了空间域和频率域中的滤波。在第 5 章讨论可见光/红外和 SAR 图像的增强、几何和辐射校正时，以及在第 7 章讨论卷积神经网络时，将频繁涉及滤波。在第 4.3 节中，将证明第 3 章的离散小波变换等价于低通和高通滤波器（滤波器组）的递归应用，并描述了一个用于多尺度图像表示的金字塔算法，并用 Python/Numpy 进行了编程。小波金字塔表示法在第 5 章用于全色锐化，在第 8 章用于上下文聚类。第 4.4 节介绍了所谓的核化方法，其中第 2 章和第 3 章描述的线性问题的对偶表示可以被修改以处理非线性数据。核方法通过主成分变换的非线性版本进行了说明，并且它们将在第 6 章讨论用于监督分类的支持向量机时、在第 7 章讨论异常检测时以及在第 8 章以核 K-均值聚类算法的形式再次出现。最后，第 4.5 节描述了吉布斯-马尔可夫随机场，该场在第 8 章中被引入，以便在无监督分类中包含空间上下文信息。

## 4.1 卷积定理

两个连续函数 $g(x)$ 和 $h(x)$ 的*卷积*，记为 $h * g$，由积分定义

$$(h * g)(x) = \int_{-\infty}^{\infty} h(t)g(x - t)dt. \quad (4.1)$$

这个定义是对称的，即 $h * g = g * h$，但通常其中一个函数，例如 $g(x)$，被视为*信号*，而另一个 $h(x)$ 被视为*仪器*响应或核函数，它比 $g(x)$ 更局部化，并根据上述规则“涂抹”信号。

在数字图像分析中，我们主要处理离散信号。为了定义方程 (4.1) 的离散类比，我们将再次参考由一行像素 $g(j)$，$j = 0 \dots c - 1$ 组成的信号。离散卷积核是任意一组值 $h(\ell)$，$\ell = 0 \dots m - 1$，其中 $m < c$。数组 $h$ 被称为持续时间为 $m$ 的有限脉冲响应（FIR）滤波器核。离散卷积 $f = h*g$ 定义为

$$f(j) = \begin{cases} \sum_{\ell=0}^{m-1} h(\ell)g(j - \ell) & \text{for } m - 1 \le j \le c - 1 \\ 0 & \text{otherwise.} \end{cases} \quad (4.2)$$

离散卷积可以使用函数 `numpy.convolve()` 执行。方程 (4.2) 中对 $j$ 的限制是必要的，因为存在边缘效应：对于 $j < 0$，$g(j)$ 未定义。这可以通过在 `convolve()` 中设置关键字 `mode = 'valid'` 来规避。

假设我们通过填充零将核 $h(\ell)$ 扩展到与信号 $g(j)$ 具有相同的长度 $m = c$，即 $h(\ell) = 0$，$\ell = m \dots c - 1$。那么我们可以将方程 (4.2) 简化为（假设已处理边缘效应）

$$f(j) = \sum_{\ell=0}^{c-1} h(\ell)g(j - \ell), \quad j = 0 \dots c - 1. \quad (4.3)$$

以下定理为我们提供了一种有用的替代方法，无需显式执行此计算。

## 定理 4.1

（卷积定理）*在频域中，卷积被乘法取代，即 $h * g \Leftrightarrow c \cdot \hat{h} \cdot \hat{g}$。*

**证明：** 对方程 (4.3) 取傅里叶变换，我们有

$$\hat{f}(k) = \frac{1}{c} \sum_{j=0}^{c-1} f(j)e^{-\mathrm{i}2\pi kj/c} = \frac{1}{c} \sum_{\ell=0}^{c-1} h(\ell) \sum_{j=0}^{c-1} g(j - \ell)e^{-\mathrm{i}2\pi kj/c}.$$

但根据平移性质，方程 (3.11)，

$$\frac{1}{c} \sum_{j=0}^{c-1} g(j - \ell)e^{-\mathrm{i}2\pi kj/c} = \hat{g}(k)e^{-\mathrm{i}2\pi k\ell/c},$$

因此

$$\hat{f}(k) = \sum_{\ell=0}^{c-1} h(\ell)e^{-\mathrm{i}2\pi k\ell/c} \cdot \hat{g}(k) = c \cdot \hat{h}(k) \cdot \hat{g}(k). \quad \square$$

![图示了空间域（上曲线）和频域（下曲线）中卷积的等价性。](img/906c77cfcabe075f5091d91461511e4a_151_0.png)

**图 4.1**
图示了空间域（上曲线）和频域（下曲线）中卷积的等价性。

该定理的完整陈述还包括 $h \cdot g \Leftrightarrow c \cdot \hat{h} * \hat{g}$ 这一事实，但这在此无需关注。定理 4.1 表明，我们可以通过执行以下步骤来执行卷积运算，即方程 (4.3)：

1.  对信号和（填充后的）滤波器进行傅里叶变换，
2.  将两个变换相乘（并乘以 $c$），以及
3.  对结果执行逆傅里叶变换。

FFT，顾名思义，速度非常快，而普通的数组乘法比卷积快得多。因此，根据所涉及数组的大小，在频域中进行卷积可能是更好的选择。以这种方式进行卷积的一个陷阱与所谓的*环绕误差*有关。离散傅里叶变换假设两个数组都是周期性的。这意味着信号在边缘处可能与核的前一个或后一个周期重叠，从而导致结果失真。可以通过将**两个**数组都填充到 $c + m - 1$ 来避免此问题，例如，参见 Gonzalez 和 Woods (2017)，**第 4 章**。以下代码演示了两种替代的卷积过程，其中一行图像像素与平滑滤波器核进行卷积。可以看到它们是完全等价的；参见图 4.1：

```python
%matplotlib inline
import numpy as np
from numpy import fft
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly
import matplotlib.pyplot as plt

# get an image band
gdal.AllRegister()
infile = 'imagery/AST_20070501.tif'
inDataset = gdal.Open(infile,GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize

# pick out the middle row of pixels
band = inDataset.GetRasterBand(3)
G = band.ReadAsArray(0, rows/2, cols,1).flatten()

# define a FIR kernel of length m = 5
h = np.array([1 ,2 ,3 ,2 ,1])

# convolve in the spatial domain
Gs = np.convolve(h,G)

# pad the arrays to c + m - 1
G = np.concatenate((G,[0, 0, 0, 0]))
hp = G*0
hp[0:5] = h

# convolve in the frequency domain
Gf = fft.ifft(fft.fft (G)* fft.fft(hp))-500

x = np.array(range(1004))
plt.plot(x,Gs,x,Gf)
```

作为第二个例子，我们说明了卷积在*雷达测距*中的应用，这也是 SAR 成像过程的一部分（Richards, 2009）。为了在距离方向（垂直于天线飞行方向）上分辨地面特征，频率调制脉冲（线性调频信号）由天线发射，然后在从地球表面反射后被接收，并与原始信号进行卷积。这允许在反射脉冲彼此无法分辨的情况下区分地面特征。以下脚本模拟了这一点；参见图 4.2：

```python
def chirp(t,t0):
    result = 0.0*t
    idx = np.array(range(2000))+t0
    tt = t[idx] - t0
    result[idx] = np.sin(2*np.pi*2e-3*(tt+1e-3*tt**2))
    return result

t = np.array(range(5000))
plt.plot(t,chirp(t,400)+9)
plt.plot(t,chirp(t,800)+6)
plt.plot(t,chirp(t,1400)+3)
signal = chirp(t,400)+chirp(t,800)+chirp(t,1400)
kernel = chirp(t,0)[:2000]
kernel = kernel[::-1]
plt.plot(t,signal)
plt.plot(0.003*np.convolve(signal,kernel,
                          mode='same')-5)
plt.xlabel('Time')
plt.ylim((-8,12))
```

二维数组的卷积是方程 (4.3) 的直接扩展。对于经过适当填充的二维核 $h(k, \ell)$，与 $c \times r$ 像素数组 $g(i, j)$ 的卷积由下式给出

$$f(i, j) = \sum_{k=0}^{c-1} \sum_{\ell=0}^{r-1} h(k, \ell) g(i-k, j-\ell). \quad (4.4)$$

卷积定理现在变为

$$h * g \Leftrightarrow c \cdot r \cdot \hat{h} \cdot \hat{g}, \quad (4.5)$$

因此，可以使用二维傅里叶和逆傅里叶变换，即方程 (3.9) 和 (3.8)，在频域中执行卷积。

二维卷积将是我们第 7 章讨论使用卷积神经网络进行监督语义分割的基础。

## 4.2 线性滤波器

空间域中的图像线性滤波通常涉及将一个模板在图像数组上移动，形成模板内像素强度的某种指定线性组合，并将结果与模板中心像素的坐标相关联。具体来说，对于尺寸为 $(2m + 1) \times (2n + 1)$ 的矩形模板 $h$，

$$f(i, j) = \sum_{k=-m}^{m} \sum_{\ell=-n}^{n} h(k, \ell) g(i+k, j+\ell), \quad (4.6)$$

其中 $g$ 代表原始图像数组，$f$ 代表滤波结果。方程 (4.6) 与卷积方程 (4.4) 的相似性显而易见，如果需要，可以在频域中进行空间滤波。是否应使用卷积定理来评估方程 (4.6) 再次取决于所涉及数组的大小。Richards (2012) 给出了详细讨论，并计算了 $m \times m$ 模板在 $c \times c$ 图像上的成本因子

$$F = \frac{m^2}{2 \log_2 c + 1} \cdot e$$

如果 $F > 1$，则在频域中进行卷积是经济的。

线性平滑模板通常经过归一化，使得 $\sum_{k, \ell} h(k, \ell) = 1$。例如，$3 \times 3$ “加权平均”滤波器

$$h = \frac{1}{16} \begin{pmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 1 \end{pmatrix} \quad (4.7)$$

可能用于在强度阈值处理之前抑制图像中不感兴趣的微小细节或随机噪声，以便识别更大的对象。然而，卷积定理提出了一种替代方法，即从一开始就直接在频域中设计滤波器。这通常更直观，因为抑制图像 $g(i, j)$ 中的精细细节等同于衰减其傅里叶表示 $\hat{g}(k, \ell)$ 中的高频空间频率（低通滤波）。相反，增强细节，例如进行边缘检测，可以通过衰减 $\hat{g}(k, \ell)$ 中的低频来实现（高通滤波）。这两种效果都是通过将 $g(i, j)$ 变换为 $\hat{g}(k, \ell)$，在方程 (4.5) 中选择一个不依赖于空间滤波器 $h$ 的 $\hat{h}(k, \ell)$ 的适当形式，将两者相乘，然后进行逆变换来实现的。以下代码以高斯滤波器为例说明了该过程：

```python
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
from matplotlib import cm
from auxil import auxil1

# load the 3rd band from ASTER image
infile = 'imagery/AST_20070501.tif'
inDataset = gdal.Open(infile, GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize
band = inDataset.GetRasterBand(3)
G = band.ReadAsArray(0, 0, cols, rows)

# Fourier transform
Gf = fft.fft2(G)

# create a Gaussian filter in frequency space
sigma = 50
Hf = auxil1.gaussfilter(sigma, 1000, 1000)

# low- and high-pass filtering in frequency domain
Gl = np.real(fft.ifft2(Gf * Hf))
Gh = np.real(fft.ifft2(Gf * (1. - Hf)))

# plot the filter
fig, ax = plt.subplots(subplot_kw={"projection": "3d"})
x, y = np.meshgrid(range(rows), range(cols))
ax.plot_surface(x, y, np.roll(Hf, (rows // 2, cols // 2),
                (0, 1)), cmap=cm.coolwarm)

# save and plot the filtered bands
from osgeo import gdal
from osgeo.gdalconst import GDT_Float32

driver = gdal.GetDriverByName('Gtiff')
outDataset = driver.Create('imagery/Gh.tif',
    cols, rows, 2, GDT_Float32)
outBand = outDataset.GetRasterBand(1)
outBand.WriteArray(Gl, 0, 0)
outBand = outDataset.GetRasterBand(2)
outBand.WriteArray(Gh, 0, 0)

%run scripts/dispms -f 'imagery/Gh.tif' -p [1,1,1] -e 3
%run scripts/dispms -f 'imagery/Gh.tif' -p [2,2,2] -e 3
```

图 4.3 显示了由脚本生成的高斯低通滤波器

$$\hat{h}(k, \ell) = \exp(d^2/\sigma^2), \quad d^2 = ((k - c/2)^2 + (\ell - r/2)^2)$$

；参见 `auxil.py` 模块中的 `gaussfilter()` 函数。高通滤波器是其补集 $1 - \hat{h}(k, \ell)$。图 4.4 和 4.5 显示了将它们应用于 LANDSAT 7 ETM+ 图像波段的结果。我们将在第 5 章讨论图像增强时，再次讨论低通和高通滤波器的主题。

![](img/906c77cfcabe075f5091d91461511e4a_156_0.png)

**图 4.3**
频域中的高斯滤波器，$\sigma = 50$。零频率位于中心。

![](img/906c77cfcabe075f5091d91461511e4a_157_0.png)

**图 4.4**
ASTER 图像的第三波段，经过 [图 4.3](Figure 4.3) 的低通高斯滤波器滤波后的结果。

## 4.3 小波与滤波器组

使用 [第 3.2.1 节](Section 3.2.1) 的 Haar 尺度函数，我们能够在等效的向量空间中进行小波变换。通常，正如那里指出的，人们无法以这种方式表示尺度函数和小波。事实上，通常我们只能使用方程 (3.25) 或 (3.28) 的细化系数。那么在这种情况下如何执行小波变换呢？

![](img/906c77cfcabe075f5091d91461511e4a_158_0.png)

**图 4.5**
ASTER 图像的第三波段，经过高通高斯滤波器（图 4.3 的补集）滤波后的结果。

### 4.3.1 一维数组

为了回答这个问题，让我们再次考虑卫星图像中的一行像素强度，我们现在将其写成行向量 $\boldsymbol{f} = (f_0, f_1, \dots f_{c-1})$ 的形式，其中我们假设 $c = 2^n$，其中 $n$ 是某个整数。
在由尺度函数 $\phi$（例如图 3.9 的 Daubechies $D_4$ 尺度函数）生成的多分辨率分析（MRA）（见定义 3.2）中，信号 $\boldsymbol{f}$ 在区间 $[0, 1]$ 上的子空间 $V_n$ 中定义了一个函数 $f_n(x)$

*为了避免与小波系数 $g_k$ 混淆，这里使用了 $\boldsymbol{g}$ 而不是我们通常的 $\boldsymbol{g}$。

根据

$$f_n(x) = \sum_{j=0}^{c-1} f_j \phi_{n,j}(x) = \sum_{j=0}^{c-1} f_j \phi(2^n x - j). \tag{4.8}$$

假设 $V_n$ 基函数 $\phi_{n,j}(x)$ 已适当归一化：

$$\langle \phi_{n,j}(x), \phi_{n,j'}(x) \rangle = \delta_{j,j'}.$$

现在让我们将 $f_n(x)$ 投影到分辨率粗两倍的子空间 $V_{n-1}$ 上。投影由下式给出

$$f_{n-1}(x) = \sum_{k=0}^{c/2-1} \langle f_n(x), \phi(2^{n-1}x - k) \rangle \phi(2^{n-1}x - k) = \sum_{k=0}^{c/2-1} (Hf)_k \phi(2^{n-1}x - k),$$

其中我们引入了量

$$(Hf)_k = \langle f_n(x), \phi(2^{n-1}x - k) \rangle, \quad k = 0 \dots c/2 - 1. \tag{4.9}$$

这是表示 $V_{n-1}$ 中像素行的向量 $Hf$ 的第 $k$ 个分量。该符号意味着 $H$ 是一个算子。它的作用是平均像素向量 $f$ 并将其长度减少一半。因此它是一种低通滤波器。更具体地说，由方程 (4.8) 可得，

$$(Hf)_k = \sum_{j=0}^{c-1} f_j \langle \phi(2^n x - j), \phi(2^{n-1}x - k) \rangle. \tag{4.10}$$

具有归一化基函数的伸缩方程 (3.28) 可以写成形式

$$\phi(2^{n-1}x - k) = \sum_{k'} h_{k'} \phi(2^n x - 2k - k'). \tag{4.11}$$

将其代入方程 (4.10)，我们得到

$$(Hf)_k = \sum_{j=0}^{c-1} f_j \sum_{k'} h_{k'} \langle \phi(2^n x - j), \phi(2^n x - 2k - k') \rangle$$
$$= \sum_{j=0}^{c-1} f_j \sum_{k'} h_{k'} \delta_{j, k' + 2k}.$$

因此，滤波后的像素向量具有分量

$$(Hf)_k = \sum_{j=0}^{c-1} h_{j-2k} f_j, \quad k = 0 \dots \frac{c}{2} - 1 \ (= 2^{n-1} - 1). \tag{4.12}$$

让我们在 Daubechies D4 小波的四个非零细化系数

$$h_0, h_1, h_2, h_3$$

的情况下检查这个向量。滤波信号的元素是

```
$(H\mathbf{f})_0 = h_0f_0 + h_1f_1 + h_2f_2 + h_3f_3$
$(H\mathbf{f})_1 = h_0f_2 + h_1f_3 + h_2f_4 + h_3f_5$
$(H\mathbf{f})_2 = h_0f_4 + h_1f_5 + h_2f_6 + h_3f_7$
$\vdots$
```

我们认识到上述是低通滤波器核 $H = (h_3, h_2, h_1, h_0)$（注意顺序！）与向量 $\mathbf{f}$ 的卷积 $H * \mathbf{f}$（见方程 (4.3)），只是*只保留了每隔一个的结果*。这被称为*下采样*或*抽取*，如图 4.6 所示。

![](img/906c77cfcabe075f5091d91461511e4a_160_0.png)

**图 4.6**
方程 (4.12) 的示意图。符号 $\downarrow$ 表示因子为二的下采样。

残差，即原始向量 $\mathbf{f}$ 及其在 $V_{n-1}$ 上的投影 $H\mathbf{f}$ 之间的差，位于正交子空间 $V_{n-1}^{\perp}$ 中。它是 $f_n(x)$ 在小波基上的投影

```
$\psi_{n-1,j}(x), \quad j = 0 \dots 2^{n-1} - 1.$
```

类似的论证（练习 4）引导我们得到高通滤波器 $G$，它根据下式将 $f_n(x)$ 投影到 $V_{n-1}^{\perp}$

```
$(G\mathbf{f})_k = \sum_{j=0}^{c-1} g_{j-2k}f_j, \quad k = 0 \dots \frac{c}{2} - 1 = 2^{n-1} - 1. \quad (4.13)$
```

$g_k$ 与 $h_k$ 的关系由方程 (3.33) 给出，即

```
$g_k = (-1)^k h_{1-k}$
```

因此非零高通滤波器系数实际上是

```
$g_{-2} = h_3, \quad g_{-1} = -h_2, \quad g_0 = h_1, \quad g_1 = -h_0. \quad (4.14)$
```

*连接向量*

```
$(H\mathbf{f}, G\mathbf{f}) = (\mathbf{f}^1, \mathbf{d}^1) \quad (4.15)$
```

因此是 $f_n(x)$ 在 $V_{n-1} \oplus V_{n-1}^{\perp}$ 上的投影。它与原始向量 $\boldsymbol{f}$ 长度相同，是该向量的另一种表示。其生成过程如图 4.7 所示，作为一个*滤波器组*。

![](img/906c77cfcabe075f5091d91461511e4a_161_0.png)

**图 4.7**
滤波器组 $H, G$ 的示意图。

投影可以在 $\boldsymbol{f}^1 = H\boldsymbol{f}$ 上重复进行，以获得在 $V_{n-2} \oplus V_{n-2}^{\perp} \oplus V_{n-1}^{\perp}$ 上的投影

$$(H\boldsymbol{f}^1, G\boldsymbol{f}^1, G\boldsymbol{f}) = (\boldsymbol{f}^2, \boldsymbol{d}^2, \boldsymbol{d}^1) \quad (4.16)$$

依此类推，直到获得完整的小波变换。由于滤波过程递归地应用于每次应用时长度减少一半的数组，因此该过程非常快。它构成了 *Mallat 算法* (Mallat, 1989)，也被称为*快速小波变换*、*离散小波变换*或*金字塔算法*。

原始向量可以在任何阶段通过应用逆算子 $H^*$ 和 $G^*$ 来重构。为了从 $(\boldsymbol{f}^1, \boldsymbol{d}^1)$ 恢复，它们定义为

$$(H^*\boldsymbol{f}^1)_k = \sum_{j=0}^{c/2-1} h_{k-2j}\boldsymbol{f}^1_j, \quad k = 0 \dots c-1 = 2^n - 1, \quad (4.17)$$

$$(G^*\boldsymbol{d}^1)_k = \sum_{j=0}^{c/2-1} g_{k-2j}\boldsymbol{d}^1_j, \quad k = 0 \dots c-1 = 2^n - 1, \quad (4.18)$$

其他阶段有类似的定义。为了理解发生了什么，请考虑方程 (4.17) 中滤波向量的元素。这些是

$(H^* \boldsymbol{f}^1)_0 = h_0 f_0^1$
$(H^* \boldsymbol{f}^1)_1 = h_1 f_0^1$
$(H^* \boldsymbol{f}^1)_2 = h_2 f_0^1 + h_0 f_1^1$
$(H^* \boldsymbol{f}^1)_3 = h_3 f_0^1 + h_1 f_1^1$
$(H^* \boldsymbol{f}^1)_4 = h_2 f_1^1 + h_0 f_2^1$
$(H^* \boldsymbol{f}^1)_5 = h_3 f_1^1 + h_1 f_2^1$
$\vdots$

这仅仅是滤波器 $H^* = (h_0, h_1, h_2, h_3)$ 与向量 $f_0^1, 0, f_1^1, 0, f_2^1, 0 \dots f_{c/2-1}^1, 0,$ 的卷积，该向量被称为*上采样*数组。公式 (4.17) 中的滤波器在图 4.8 中进行了示意性表示。

![](img/906c77cfcabe075f5091d91461511e4a_162_0.png)

**图 4.8**
滤波器 $H^*$ 的示意图。符号 $\uparrow$ 表示上采样因子为二。

公式 (4.18) 的解释方式类似。最后我们将两个结果相加以得到原始像素向量：

$H^* \boldsymbol{f}^1 + G^* \boldsymbol{d}^1 = \boldsymbol{f}.$ (4.19)

为了理解这一点，我们为特定的 $k$ 值写出该方程：

$(H^* \boldsymbol{f}^1)_k + (G^* \boldsymbol{d}^1)_k = \sum_{j=0}^{c/2-1} h_{k-2j} \left[ \sum_{j'=0}^{c-1} h_{j'-2j} f_{j'} + g_{k-2j} \sum_{j'=0}^{c-1} g_{j'-2j} f_{j'} \right].$

合并项并交换求和顺序，我们得到

$(H^* \boldsymbol{f}^1)_k + (G^* \boldsymbol{d}^1)_k = \sum_{j'=0}^{c-1} f_{j'} \sum_{j=0}^{c/2-1} [h_{k-2j} h_{j'-2j} + g_{k-2j} g_{j'-2j}].$

现在，利用 $g_k = (-1)^k h_{1-k}$，

$(H^* \boldsymbol{f}^1)_k + (G^* \boldsymbol{d}^1)_k = \sum_{j'=0}^{c-1} f_{j'} \sum_{j=0}^{c/2-1} [h_{k-2j} h_{j'-2j} + (-1)^{k+j'} h_{1-k+2j} h_{1-j'+2j}].$

借助公式 (3.26) 和 (3.27)，很容易证明上面的第二个求和项就是 $\delta_{j'k}$。例如，假设 $k$ 是偶数。那么

$$\sum_{j=0}^{c/2-1} [h_{k-2j}h_{j'-2j} + (-1)^{k+j'} h_{1-k+2j}h_{1-j'+2j}] =$$
$$h_0h_{j'-k} + h_2h_{j'-k+2} + (-1)^{j'} [h_1h_{1-j'+k} + h_3h_{3-j'+k}].$$

如果 $j' = k$，右边简化为

$$h_0^2 + h_1^2 + h_2^2 + h_3^2 = 1,$$

这来自公式 (3.26) 以及 $h_k = c_k/\sqrt{2}$ 这一事实。对于任何其他 $j'$ 值，该表达式为零。因此，我们可以写成

$$(H^* \boldsymbol{f}^1)_k + (G^* \boldsymbol{d}^1)_k = \sum_{j'=0}^{c-1} f_{j'} \delta_{j'k} = f_k, \quad k = 0 \dots c-1, \qquad (4.20)$$

正如所声称的那样。从 $\boldsymbol{f}^1$ 和 $\boldsymbol{d}^1$ 重建原始向量的过程在图 4.9 中以*合成滤波器组*的形式展示。

### 4.3.2 二维数组

将该过程扩展到二维数组是直接的。图 4.10 展示了在尺度 $n$ 下，将滤波器 $H$ 和 $G$ 应用于图像数组 $f_n(i, j)$ 的行和列。图像经过滤波和下采样后被分成四个象限：

- $f_{n-1}$，对行和列都应用低通滤波器 $H$ 并下采样的结果；
- $C_{n-1}^H$，对列应用低通滤波器 $H$，然后对行应用高通滤波器 $G$ 并下采样的结果；

![](img/906c77cfcabe075f5091d91461511e4a_163_0.png)

**图 4.9**
合成滤波器组 $H^*, G^*$ 的示意图。

![](img/906c77cfcabe075f5091d91461511e4a_164_0.png)

**图 4.10**
小波滤波器组。$H$ 是低通滤波器，$G$ 是高通滤波器，它们由小波变换的细化系数导出。符号 $\downarrow$ 表示下采样因子为二。

- $C_{n-1}^{V}$，对列应用高通滤波器 $G$，然后对行应用低通滤波器 $H$ 并下采样的结果；以及
- $C_{n-1}^{D}$，对列和行都应用高通滤波器 $G$ 并下采样的结果。

原始图像可以通过反转图 4.8 中的滤波器进行无损恢复。
图 4.10 的滤波器组（以及相应的合成滤波器组）在 Python 中实现为对象类 `DWTArray`，它使用 Daubechies D4 多分辨率分析，并包含在 `auxil.auxil1.py` 模块中；参见附录 C。代码清单 4.1 展示了其中的前向变换方法 `filter()` 的实现。
以下代码演示了使用第 4.2 节中的 ASTER 图像波段 3（在变量 G 中）的 DWT 滤波器：

```python
from auxil.auxil import DWTArray

# instantiate a DWTArray object
dwtarr = DWTArray(G,1000,1000)
data0 = np.copy(dwtarr.data)

# filter once
dwtarr.filter()
data1 = np.copy(dwtarr.data)
quad1 = np.abs(dwtarr.get_quadrant(1))
```

代码清单 4.1：Python 对象 DWTArray 的 filter 方法（摘自 auxil.auxil1.py）。

```python
def filter(self):
    # single application of filter bank
    if self.num_iter == self.max_iter:
        return 0
    # get upper left quadrant
    m = self.lines//2**self.num_iter
    n = self.samples//2**self.num_iter
    f0 = self.data[:m, :n]
    # temporary arrays
    f1 = np.zeros((m//2, n))
    g1 = np.zeros((m//2, n))
    ff1 = np.zeros((m//2, n//2))
    fg1 = np.zeros((m//2, n//2))
    gf1 = np.zeros((m//2, n//2))
    gg1 = np.zeros((m//2, n//2))
    # filter columns and downsample
    ds = np.asarray(range(m//2))*2+1
    for i in range(n):
        temp = np.convolve(f0[:, i].ravel(),
                           self.H, 'same')
        f1[:, i] = temp[ds]
        temp = np.convolve(f0[:, i].ravel(),
                           self.G, 'same')
        g1[:, i] = temp[ds]
    # filter rows and downsample
    ds = np.asarray(range(n//2))*2+1
    for i in range(m//2):
        temp=np.convolve(f1[i, :], self.H, 'same')
        ff1[i, :] = temp[ds]
        temp=np.convolve(f1[i, :], self.G, 'same')
        fg1[i, :] = temp[ds]
        temp=np.convolve(g1[i, :], self.H, 'same')
        gf1[i, :] = temp[ds]
        temp=np.convolve(g1[i, :], self.G, 'same')
        gg1[i, :]=temp[ds]
    f0[:m//2, :n//2] = ff1
    f0[:m//2, n//2:] = fg1
    f0[m//2:, :n//2] = gf1
    f0[m//2:, n//2:] = gg1
    self.data[:m, :n] = f0
    self.num_iter = self.num_iter+1
```

![](img/906c77cfcabe075f5091d91461511e4a_166_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_166_1.png)

![](img/906c77cfcabe075f5091d91461511e4a_166_2.png)

![](img/906c77cfcabe075f5091d91461511e4a_166_3.png)

**图 4.11** 将图 4.10 的滤波器组应用于一个图像波段。(a) 原始的 1000 × 1000 图像。当填充到 1024 × 1024 (1024 = 2^10) 时，它是 V_10 ⊗ V_10 中的二维函数 f(x, y)。(b) 滤波器组的单次应用。对行和列进行低通滤波的结果位于左上象限，即 f 在 V_9 ⊗ V_9 上的投影。其他三个象限代表在正交子空间 V_9^⊥ ⊗ V_9（右上）、V_9 ⊗ V_9^⊥（左下）和 V_9^⊥ ⊗ V_9^⊥（右下）上的高通投影。(c) 滤波器组第二次应用的结果。(d) V_9^⊥ ⊗ V_9 中小波系数的对数。

```python
# filter again
dwtarr.filter()
data2 = dwtarr.data

# plot
f, ax = plt.subplots(2,2,figsize=(8,8))
ax[0,0].imshow(data0,cmap=cm.gray)
ax[0,0].set_title('(a)')
ax[0,1].imshow(data1,cmap=cm.gray)
ax[0,1].set_title('(b)')
ax[1,0].imshow(data2,cmap=cm.gray)
ax[1,0].set_title('(c)')
ax[1,1].imshow(np.log(quad1-np.min(quad1)+1e-6),
               cmap=cm.gray)
ax[1,1].set_title('(d)')
```

生成的图像如图 4.11 所示。因此，DWTArray() 生成图像波段的*金字塔表示*，其占用的存储空间与原始图像数组相同。

离散小波变换将在第 5 章用于图像锐化，在第 8 章用于无监督分类。

## 4.4 核方法

在第 2.6.4 节中，我们展示了正则化线性回归（岭回归）具有对偶形式，其中观测向量 $x(\nu)$，$\nu = 1 \dots m$，仅以内积 $x(\nu)^\top x(\nu')$ 的形式出现。在第 3.3.4 节中，我们为成分变换找到了类似的对偶表示。在这两种情况下，对称、半正定的格拉姆矩阵

$$\mathcal{X}\mathcal{X}^\top, \quad \mathcal{X} = \text{data matrix} = \begin{pmatrix} x(1)^\top \ \vdots \ x(m)^\top \end{pmatrix}$$

都扮演了核心角色。事实证明，模式识别中的许多线性方法都具有对偶表示，这些表示可以被利用来扩展成熟的线性理论以处理非线性数据。在这种情况下，人们谈论*核方法*或*核化*。Shawe-Taylor 和 Cristianini (2004) 是核方法的优秀参考文献。在下文中，我们概述基本思想，然后用主成分分析的非线性或核化版本来说明它们。

### 4.4.1 有效核

假设 $\phi(\boldsymbol{g})$ 是一个非线性函数，它将观测向量 $\boldsymbol{g}$（图像像素）的原始 $N$ 维欧几里得输入空间映射到某个非线性的、通常是更高维的内积空间 $\mathcal{H}$（参见定义 3.1），

$$\phi : \mathbb{R}^N \mapsto \mathcal{H}. \tag{4.21}$$

该映射将数据矩阵 $\boldsymbol{\mathcal{G}}$ 转换为一个新的数据矩阵 $\boldsymbol{\Phi}$，其形式为

$$\boldsymbol{\Phi} = \begin{pmatrix} \phi(\boldsymbol{g}(1))^\top \\ \vdots \\ \phi(\boldsymbol{g}(m))^\top \end{pmatrix}. \tag{4.22}$$

该矩阵的维度为 $m \times p$，其中 $p \ge N$ 是非线性特征空间 $\mathcal{H}$ 的（可能是无限的）维度。

**定义 4.1** 一个有效核是一个函数 $\kappa$，对于所有 $\boldsymbol{g}, \boldsymbol{g}' \in \mathbb{R}^N$，满足

$$\kappa(\boldsymbol{g}, \boldsymbol{g}') = \phi(\boldsymbol{g})^\top \phi(\boldsymbol{g}'), \tag{4.23}$$

其中 $\phi$ 由公式 (4.21) 给出。对于一组观测值 $\boldsymbol{g}(\nu)$，$\nu = 1 \dots m$，元素为 $\kappa(\boldsymbol{g}(\nu), \boldsymbol{g}(\nu'))$ 的 $m \times m$ 矩阵 $\boldsymbol{\mathcal{K}}$ 被称为核矩阵。

注意，利用公式 (4.22)，我们可以将核矩阵等价地写成以下形式

$$\boldsymbol{\mathcal{K}} = \boldsymbol{\Phi}\boldsymbol{\Phi}^\top. \tag{4.24}$$

在第 2.6.4 节中，我们看到格拉姆矩阵是对称且半正定的。核矩阵也是如此，因为对于任何 $m$ 维向量 $\boldsymbol{x}$，

$$\boldsymbol{x}^\top \boldsymbol{\mathcal{K}} \boldsymbol{x} = \sum_{\nu, \nu'} x_\nu x_{\nu'} \mathcal{K}_{\nu \nu'} = \sum_{\nu, \nu'} x_\nu x_{\nu'} \phi_\nu^\top \phi_{\nu'} = \left( \sum_\nu x_\nu \phi_\nu \right)^\top \left( \sum_{\nu'} x_{\nu'} \phi_{\nu'} \right) = \left\| \sum_\nu x_\nu \phi_\nu \right\|^2 \ge 0.$$

核矩阵的半正定性实际上是任何对称函数 $\kappa(\boldsymbol{g}, \boldsymbol{g}')$ 成为定义 4.1 意义下的有效核的必要且充分条件。这在以下定理中有所陈述（Shawe-Taylor 和 Cristianini, 2004）：

**定理 4.2** 设 $k(\boldsymbol{g}, \boldsymbol{g}')$ 是观测空间上的一个对称函数，即 $k(\boldsymbol{g}, \boldsymbol{g}') = k(\boldsymbol{g}', \boldsymbol{g})$。设 $\{\boldsymbol{g}(\nu) \mid \nu = 1 \dots m\}$ 是输入空间 $\mathbb{R}^N$ 的任意有限子集，并定义矩阵 $\boldsymbol{\mathcal{K}}$，其元素为

$$(\boldsymbol{\mathcal{K}})_{\nu \nu'} = k(\boldsymbol{g}(\nu), \boldsymbol{g}(\nu')), \quad \nu, \nu' = 1 \dots m.$$

那么，$k(\boldsymbol{g}, \boldsymbol{g}')$ 是一个有效核当且仅当 $\mathcal{K}$ 是半正定的。

使用有效核的动机在于，它允许我们通过简单地将对偶公式中的内积替换为适当的非线性有效核，从而将已知的线性方法应用于非线性数据。定理 4.2 的一个推论是，人们甚至可以在完全不指定非线性映射 $\phi$ 的情况下获得有效核。事实上，可以构建整个有效核族，其中相关的映射是隐式定义的，否则是未知的。一个重要的例子，我们稍后将用它来说明核方法，是*高斯核*，由下式给出

$$\kappa_{\text{rbf}}(\boldsymbol{g}, \boldsymbol{g}') = \exp(-\gamma \|\boldsymbol{g} - \boldsymbol{g}'\|^2). \qquad (4.25)$$

这是一个*齐次核*的实例，也称为*径向基核*，它仅依赖于观测值之间的欧几里得距离。它等价于两个无限维特征向量映射 $\phi(\boldsymbol{g})$ 的内积（练习 7）。清单 4.2 显示了一个计算高斯或线性核矩阵的 Python 函数。参数 $\gamma$ 默认为 $1/2(n\sigma)^2$，其中 $\sigma$ 等于输入空间中观测值之间的平均距离，即所有测试观测值 $\|\boldsymbol{g}(\nu) - \boldsymbol{g}(\nu')\|$（$\nu \neq \nu'$）的平均值，$n$ 是一个可调节的缩放因子。

**清单 4.2：** 计算高斯（或线性）核矩阵（摘自包 `auxil.auxil1.py`）。

```python
def kernelMatrix(X, Y=None, gam=None, k=0):
    if Y is None:
        Y = X
    if k == 0:
        X = np.mat(X)
        Y = np.mat(Y)
        return (X*(Y.T), 0)
    else:
        m = X[:, 0].size
        n = Y[:, 0].size
        onesm = np.mat(np.ones(m))
        onesn = np.mat(np.ones(n))
        # d = X^2
        d = np.mat(np.sum(X*X, axis=1)).T*onesn
        # d = X^2 + Y^2
        d = d + onesm.T*np.mat(np.sum(Y*Y, axis=1))
        # d = X^2 + Y^2 - 2XY
        d = d - 2*np.mat(X)*np.mat(Y).T
        if gam is None:
            sigma = np.sum(np.sqrt(abs(d)))/(m**2-m)
            gam = 1/(2*(n*sigma)**2)
        return (np.exp(-gam*d), gam)
```

如果我们希望使用像高斯核这样隐含着我们无法直接访问的非线性映射 $\phi(g)$ 的核，那么显然我们必须完全使用内积

$$\kappa(g, g') = \phi(g)^\top \phi(g').$$

除了仅涉及这些内积的对偶公式外，事实证明，映射观测值 $\phi(g)$ 的许多其他性质也可以纯粹用核矩阵的元素 $\kappa(g, g')$ 来表示。因此，$g$ 在非线性特征空间 $\mathcal{H}$ 中的映射的范数或长度为

$$\|\phi(g)\| = \sqrt{\phi(g)^\top \phi(g)} = \sqrt{\kappa(g, g)}. \tag{4.26}$$

$\mathcal{H}$ 中任意两点之间的平方距离由下式给出

$$\begin{aligned} \|\phi(g) - \phi(g')\|^2 &= (\phi(g) - \phi(g'))^\top (\phi(g) - \phi(g')) \\ &= \phi(g)^\top \phi(g) + \phi(g')^\top \phi(g') - 2\phi(g)^\top \phi(g') \tag{4.27} \\ &= \kappa(g, g) + \kappa(g', g') - 2\kappa(g, g'). \end{aligned}$$

映射数据矩阵 $\Phi$（公式 (4.22)）的列均值的 $1 \times p$ 行向量 $\bar{\phi}^\top$ 可以写成矩阵形式，参见公式 (2.56)，

$$\bar{\phi}^\top = \mathbf{1}_m^\top \Phi / m, \tag{4.28}$$

其中 $\mathbf{1}_m$ 是一个由 $m$ 个 1 组成的列向量。因此，均值向量 $\bar{\phi}$ 的范数为

$$\|\bar{\phi}\| = \sqrt{\bar{\phi}^\top \bar{\phi}} = \frac{1}{m} \sqrt{\mathbf{1}_m^\top \Phi \Phi^\top \mathbf{1}_m} = \frac{1}{m} \sqrt{\mathbf{1}_m^\top \mathcal{K} \mathbf{1}_m}.$$

我们甚至能够确定对应于列中心化数据矩阵 $\tilde{\Phi}$（参见第 2.3.1 节）的核矩阵 $\tilde{\mathcal{K}}$ 的元素。$\tilde{\Phi}$ 的行是

$$\tilde{\phi}(g(\nu)) = (\phi(g(\nu)) - \bar{\phi})^\top = \phi(g(\nu))^\top - \bar{\phi}^\top, \quad \nu = 1 \dots m. \tag{4.29}$$

利用公式 (4.28)，$\Phi$ 的 $m$ 个重复列均值的 $m \times p$ 矩阵由下式给出

$$\begin{pmatrix} \bar{\phi}^\top \\ \bar{\phi}^\top \\ \vdots \\ \bar{\phi}^\top \end{pmatrix} = \mathbf{1}_{mm} \Phi / m,$$

其中 $\mathbf{1}_{mm}$ 是一个 $m \times m$ 的全 1 矩阵，因此公式 (4.29) 可以写成矩阵形式：

$$\tilde{\Phi} = \Phi - \mathbf{1}_{mm} \Phi / m. \tag{4.30}$$

因此，

$$\begin{aligned} \tilde{\mathcal{K}} &= \tilde{\Phi}\tilde{\Phi}^\top = (\Phi - \mathbf{1}_{mm}\Phi/m)(\Phi - \mathbf{1}_{mm}\Phi/m)^\top \\ &= \Phi\Phi^\top - \Phi\Phi^\top\mathbf{1}_{mm}/m - \mathbf{1}_{mm}\Phi\Phi^\top/m + \mathbf{1}_{mm}\Phi\Phi^\top\mathbf{1}_{mm}/m^2 \\ &= \mathcal{K} - \mathcal{K}\mathbf{1}_{mm}/m - \mathbf{1}_{mm}\mathcal{K}/m + \mathbf{1}_{mm}\mathcal{K}\mathbf{1}_{mm}/m^2. \tag{4.31} \end{aligned}$$

逐项检查这个方程，我们看到，为了中心化核矩阵，我们从每个元素 $(\mathcal{K})_{ij}$ 中减去第 $i$ 行的均值和第 $j$ 列的均值，然后加上整个矩阵的均值。以下 Python 函数取自模块 `auxil.auxil1.py`，它以核矩阵 $\mathcal{K}$ 作为输入，并返回列中心化的核矩阵 $\tilde{\mathcal{K}}$：

```python
def center(K):
    m = K[:,0].size
    Imm = np.mat(np.ones((m,m)))
    return K - (Imm*K + K*Imm - np.sum(K)/m)/m
```

### 4.4.2 核主成分分析

在第 3.3.4 节中，我们看到，在主成分变换的对偶公式中，观测值 $g$ 沿主轴 $w_i$ 的投影 $P_i[g]$ 可以表示为

$$P_i[g] = w_i^\top g = \sum_{\nu=1}^m (\alpha_i)_\nu g(\nu)^\top g, \quad i = 1 \dots N. \tag{4.32}$$

在这个方程中，对偶向量 $\alpha_i$ 由格拉姆矩阵 $\mathcal{G}\mathcal{G}^\top$ 的特征向量 $v_i$ 和特征值 $\lambda_i$ 根据下式确定

$$\alpha_i = \lambda_i^{-1/2} v_i, \quad i = 1 \dots m. \tag{4.33}$$

主成分分析的核化仅仅涉及将格拉姆矩阵 $\mathcal{G}\mathcal{G}^\top$ 替换为（中心化的）核矩阵 $\tilde{\mathcal{K}}$（公式 (4.31)），并将公式 (4.32) 中的内积 $g(\nu)^\top g$ 替换为相应的核函数。在非线性特征空间 $\mathcal{H}$ 中沿第 $i$ 个主轴的投影（第 $i$ 个非线性主成分）则为

$$P_i[\phi(g)] = \sum_{\nu=1}^m (\alpha_i)_\nu \kappa(g(\nu), g), \quad i = 1 \dots m, \tag{4.34}$$

其中对偶向量 $\alpha_i$ 仍由公式 (4.33) 给出，但 $v_i$ 和 $\lambda_i$（$i = 1 \dots m$）是核矩阵 $\tilde{\mathcal{K}}$ 的特征向量和特征值。投影的方差由下式给出（参见第 3 章，练习 15）

$$\text{var}(P_i[\phi(g)]) = \frac{\lambda_i}{m-1}, \quad i = 1 \dots m.$$

Schölkopf 等人（1998）首次引入了核主成分分析（kernel PCA），Shawe-Taylor 和 Cristianini（2004）对该方法进行了详细分析。Canty 和 Nielsen（2012）在**线性与核变化检测方法**的背景下对其进行了讨论。

在遥感影像分析中，观测数量通常非常庞大（数量级为 $10^6 - 10^8$），因此只有对图像进行采样，核矩阵的对角化才可行。采样的像素向量 $g(\nu)$，$\nu = 1 \dots m$，随后被称为*训练数据*，而采样核矩阵的计算及其中心化/对角化构成了*训练阶段*。$m$ 的一个现实上限似乎是 2000 左右。在例如配备 Python/NumPy 的 PC 工作站上对一个 $2000 \times 2000$ 的对称矩阵进行对角化，通常不需要页面交换，耗时约几分钟；使用 Python/TensorFlow 和 GPU 硬件则会快得多。然而，这是一个非常小的样本（$\approx 10^{-3}$）。Kwon 和 Nasrabadi（2005）建议使用聚类算法（如 K-means，见第 8 章）提取最具代表性的样本。聚类均值向量作为训练数据，其数量可能仅为几百个。

对角化之后，*泛化阶段*涉及根据公式 (4.34) 投影每个图像像素向量。这意味着，对于每个像素 $g$，需要重新计算 $\nu = 1 \dots m$ 的核 $\kappa(g(\nu), g)$。对于线性主成分分析（PCA）则不是这种情况，我们不需要训练数据来投影新的观测值。*因此，对于一个有 $n$ 个像素的图像，涉及 $m \times n$ 个核，这通常是一个大到无法存入内存的数组，因此建议逐行读取并投影图像像素。

> *因此，核主成分分析被称为*基于内存的*。

有关使用高斯核（公式 (4.25)）对多光谱影像执行核主成分分析的 Python 脚本 `kpca.py` 的文档，请参见附录 C。图 4.12 展示了使用 K-means 聚类进行采样后，在 ASTER 图像上执行核主成分分析的 Jupyter notebook 输出单元格：

```
run scripts/kpca -s 0 imagery/AST_20070501.tif
```

选项 `-s 0` 将所需的随机样本数定义为零，这会默认触发具有 100 个聚类的 K-means 算法。前三个核主成分的 RGB 合成图如图 4.13 所示。在第 8 章中，我们将探讨 K-means 算法本身的核化版本，第 9 章将说明如何使用核主成分分析对（模拟的）非线性数据进行变化检测。

## 4.5 吉布斯-马尔可夫随机场

*随机场*经常被用来描述图像分析贝叶斯方法中的先验期望（Winkler, 1995; Li, 2001）。以下简要介绍将有助于在我们第 8 章将遇到的无监督土地覆盖分类背景下，使其应用显得更为合理。其推导过程紧密遵循 Li (2001)，但采用了后续图像分类处理中将使用的特定符号。

图像分类是一个*标记*问题：给定一个观测值，即一个像素强度向量，我们问：“应该为其分配哪个类别标签？”如果假设观测值没有空间上下文，那么标记将根据某个决策准则将像素划分为 $K$ 个不相交的子集，其中 $K$ 是存在的土地覆盖类别的数量。如果还要考虑图像内的空间上下文，标记将在所谓的*规则格网*上进行。

表示具有 $c$ 列和 $r$ 行图像的规则格网是离散的站点集合

$$\mathcal{I} = \{(i, j) \mid 0 \le i \le c - 1, 0 \le j \le r - 1\}.$$

通过重新索引，我们可以将其写成更方便的线性形式

$$\mathcal{I} = \{i \mid 1 \le i \le n\},$$

其中 $n = rc$ 是像素的数量。站点之间的相互关系由一个*邻域系统*控制

$$\mathcal{N} = \{\mathcal{N}_i \mid i \in \mathcal{I}\},$$

其中 $\mathcal{N}_i$ 是站点 $i$ 的相邻像素集合。两种常用的邻域系统如**图 4.14** 所示。

$(\mathcal{I}, \mathcal{N})$ 这一对可以看作构成一个*无向图*，其中像素是节点，邻域系统决定了节点之间的边。因此，任何两个相邻像素都由一条边连接的两个节点表示。一个*团*（clique）是单个节点或节点子集，其中所有节点在图中通过边直接相互连接，即它们是互为邻居。**图 4.15** 显示了**图 4.14** 中邻域的可能团。（注意也区分它们的方向。）我们将用符号 $\mathcal{C}$ 表示 $\mathcal{I}$ 中所有团的集合。

接下来，让我们引入一组*类别标签*

$$\mathcal{K} = \{k \mid 1 \le k \le K\},$$

其中 $K$ 是图像中可能存在的类别数量。基于测量值为站点分配类别标签是一个随机实验，因此我们将第 $i$ 个站点与一个表示其标签的离散随机变量 $L_i$ 相关联。

所有此类随机变量的集合 $L$

$$L = \{L_1 \dots L_n\}$$

被称为 $\mathcal{I}$ 上的一个*随机场*。$L_i$ 的可能实现是标签 $\ell_i \in \mathcal{K}$。整个格网的一个特定实现，例如一张分类图像或专题图，是一个*构型* $\ell$，由下式给出

$$\ell = \{\ell_1 \dots \ell_n\}, \quad \ell_i \in \mathcal{K},$$

所有构型的空间是笛卡尔积集

$$\mathcal{L} = \overbrace{\mathcal{K} \otimes \mathcal{K} \dots \otimes \mathcal{K}}^{n \text{ 次}}.$$

因此有 $K^n$ 种可能的构型。对于每个站点 $i$，该站点具有标签 $\ell_i$ 的概率是

$$\Pr(L_i = \ell_i) = \Pr(\ell_i),$$

而构型 $\ell$ 的联合概率是

$$\Pr(L_1 = \ell_1, L_2 = \ell_2 \dots L_n = \ell_n) = \Pr(L = \ell) = \Pr(\ell).$$

**定义 4.2** 随机场 $L$ 被称为关于邻域系统 $\mathcal{N}$ 在 $\mathcal{I}$ 上的马尔可夫随机场（MRF），当且仅当

$$Pr(\ell) > 0 \quad \text{对于所有 } \ell \in \mathcal{L}, \tag{4.35}$$

这被称为*正性条件*，以及

$$Pr(\ell_i \mid \ell_1 \dots \ell_{i-1}, \ell_{i+1} \dots \ell_n) = Pr(\ell_i \mid \ell_j, j \in \mathcal{N}_i), \tag{4.36}$$

称为*马尔可夫性条件*。

上述定义中的马尔可夫性条件简单来说就是，标签分配只能受到相邻像素的影响。

**定义 4.3** 随机场 $L$ 构成关于邻域系统 $\mathcal{N}$ 在 $\mathcal{I}$ 上的吉布斯随机场（GRF），当且仅当它服从吉布斯分布。吉布斯分布具有密度函数

$$p(\ell) = \frac{1}{Z} \exp(-\beta U(\ell)), \tag{4.37}$$

其中 $\beta$ 是一个常数，$Z$ 是归一化因子

$$Z = \sum_{\ell \in \mathcal{L}} \exp(-\beta U(\ell)), \tag{4.38}$$

能量函数 $U(\ell)$ 表示为每个团（clique）的贡献项之和：

$$U(\ell) = \sum_{c \in C} V_c(\ell). \tag{4.39}$$

$V_c(\ell)$ 称为配置 $\ell$ 中团 $c$ 的团势（clique potential）。如果团势与团在格点中的位置无关，则称该高斯随机场（GRF）是齐次的。如果 $V_c$ 与 $c$ 的方向无关，则该 GRF 是各向同性的。

根据此定义，在 GRF 中，具有低团势的配置比具有高团势的配置更可能出现。参数 $\beta$ 是“逆温度”。对于较小的 $\beta$（高温），所有配置变得等概率，与其关联的能量无关。

马尔可夫随机场（MRF）的特征是其局部性质（马尔可夫性），而 GRF 的特征是其全局性质（吉布斯分布）。事实证明，两者是等价的：

## 定理 4.3

（哈默斯利-克利福德定理）*一个随机场 $L$ 是关于 $\mathcal{N}$ 在 $\mathcal{I}$ 上的 MRF，当且仅当 $L$ 是关于 $\mathcal{N}$ 在 $\mathcal{I}$ 上的 GRF。*

**证明：** 定理“如果”部分的证明，即如果一个随机场是 GRF 则它是 MRF，是直接的。* 将方程 (4.36) 左侧的条件概率写为

$$\Pr(\ell_i \mid \ell_1 \dots \ell_{i-1}, \ell_{i+1} \dots \ell_n) = \Pr(\ell_i \mid \ell_{\mathcal{I}-\{i\}}).$$

这里 $\mathcal{I}-\{i\}$ 是除第 $i$ 个位点外的所有位点的集合。根据条件概率的定义，方程 (2.59)，

$$\Pr(\ell_i \mid \ell_{\mathcal{I}-\{i\}}) = \frac{\Pr(\ell_i, \ell_{\mathcal{I}-\{i\}})}{\Pr(\ell_{\mathcal{I}-\{i\}})}.$$

等价地，

$$\Pr(\ell_i \mid \ell_{\mathcal{I}-\{i\}}) = \frac{\Pr(\ell)}{\sum_{\ell_i \in \mathcal{K}} \Pr(\ell')},$$

其中 $\ell' = \{\ell_1 \dots \ell_{i-1}, \ell'_i, \ell_{i+1} \dots \ell_n\}$ 是与 $\ell$ 在所有位点（可能除 $i$ 外）一致的任意配置。结合方程 (4.37) 和 (4.39)，

$$\Pr(\ell_i \mid \ell_{\mathcal{I}-\{i\}}) = \frac{\exp(-\sum_{c \in C} V_c(\ell))}{\sum_{\ell_i \in \mathcal{K}} \exp(-\sum_{c \in C} V_c(\ell'))}.$$

> *“仅当”部分更困难，参见 Li (2001)。

现在将团集合 $\mathcal{C}$ 分成两个集合：$\mathcal{A}$，由包含位点 $i$ 的团组成；$\mathcal{B}$，由其余团组成。那么

$$\Pr(\ell_i \mid \ell_{\mathcal{I}-\{i\}}) = \frac{[\exp(-\sum_{c \in \mathcal{A}} V_c(\ell))][\exp(-\sum_{c \in \mathcal{B}} V_c(\ell))]}{\sum_{\ell_i \in \mathcal{K}} [\exp(-\sum_{c \in \mathcal{A}} V_c(\ell'))][\exp(-\sum_{c \in \mathcal{B}} V_c(\ell'))]}.$$

但对于所有团 $c \in \mathcal{B}$，$V_c(\ell) = V_c(\ell')$，分子和分母中的第二个因子相消。因此

$$\Pr(\ell_i \mid \ell_{\mathcal{I}-\{i\}}) = \frac{\exp(-\sum_{c \in \mathcal{A}} V_c(\ell))}{\sum_{\ell_i \in \mathcal{K}} \exp(-\sum_{c \in \mathcal{A}} V_c(\ell'))}.$$

这表明 $\ell_i$ 的概率仅取决于包含位点 $i$ 的团的势；换句话说，该随机场是 MRF。$\square$

上述定理允许用局部团势 $V_c(\ell)$ 来表示图像标签配置 $\ell$ 的联合概率。我们将在第 8 章关于无监督图像分类的内容中遇到一个例子。

## 4.6 练习

1.  给出数组 $(g(0) \dots g(5))$ 与数组 $(h(0), h(1), h(2))$ 卷积的显式表达式，如同使用 Python 函数 `numpy.convolve()` 计算的那样。
2.  修改第 130 页的脚本，使用方程 (4.7) 的滤波器在空间域和频率域对二维数组进行卷积。
3.  修改 `auxil.auxil1.py` 模块中的 `gaussfilter()` 函数，以实现 *巴特沃斯滤波器*
    $$h(k, \ell) = \frac{1}{1 + (d/d_0)^{2n}}, \tag{4.40}$$
    其中 $d_0$ 是宽度参数，$n = 1, 2 \dots$。
4.  证明方程 (4.13)。
5.  (Press et al., 2002) 考虑一行 $c = 8$ 个像素，由行向量表示
    $$\boldsymbol{f} = (f_0, f_1 \dots f_7).$$
    假设 $\boldsymbol{f}$ 是周期性的（重复自身），应用低通和高通滤波器方程 (4.9) 和 (4.13) 可以通过将列向量 $\boldsymbol{f}^\top$ 与矩阵相乘来实现
    $$\boldsymbol{W} = \begin{pmatrix} h_0 & h_1 & h_2 & h_3 & 0 & 0 & 0 & 0 \\ h_3 & -h_2 & h_1 & -h_0 & 0 & 0 & 0 & 0 \\ 0 & 0 & h_0 & h_1 & h_2 & h_3 & 0 & 0 \\ 0 & 0 & h_3 & -h_2 & h_1 & -h_0 & 0 & 0 \\ 0 & 0 & 0 & 0 & h_0 & h_1 & h_2 & h_3 \\ 0 & 0 & 0 & 0 & h_3 & -h_2 & h_1 & -h_0 \\ h_2 & h_3 & 0 & 0 & 0 & 0 & h_0 & h_1 \\ h_1 & -h_0 & 0 & 0 & 0 & 0 & h_3 & -h_2 \end{pmatrix}.$$
    (a) 证明 $\boldsymbol{W}$ 是一个正交矩阵（其逆等于其转置）。
    (b) 在变换后的向量 $\boldsymbol{W} \boldsymbol{f}^\top$ 中，$\boldsymbol{f}^1 = H \boldsymbol{f}$ 和 $\boldsymbol{d}^1 = G \boldsymbol{f}$ 的分量是交错的。它们可以排序以给出向量 $(\boldsymbol{f}^1, \boldsymbol{d}^1)$。当矩阵
    $$\boldsymbol{W}^1 = \begin{pmatrix} h_0 & h_1 & h_2 & h_3 \\ h_3 & -h_2 & h_1 & -h_0 \\ h_2 & h_3 & h_0 & h_1 \\ h_1 & -h_0 & h_3 & -h_2 \end{pmatrix}$$
    然后应用于平滑向量 $(\boldsymbol{f}^1)^\top$ 并再次对结果排序，我们得到 $\boldsymbol{f}$ 的完整离散小波变换，即 $(\boldsymbol{f}^2, \boldsymbol{d}^2, \boldsymbol{d}^1)$。此外，通过对单位向量应用逆变换，可以生成 D4 小波本身。编写一个 Python 例程，通过对向量 $(0, 0, 0, 1, 0 \ldots 0)$ 执行逆变换来绘制 D4 小波。
    $$\underbrace{(0, 0, 0, 1, 0 \ldots 0)}_{1024}$$
6.  大多数使用傅里叶变换的滤波操作都有其小波对应物。编写一个 Python 脚本，使用离散小波变换执行高通滤波。参见附录 C 和 `auxil.auxil1` 模块中的 Python 类 `DWTArray` 以了解代码如何工作，然后按如下步骤操作：
    - 使用 `DWTArray` 对象方法 `filter` 执行单次小波变换。
    - 使用方法 `put_quadrant` 将变换后图像的左上象限用零数组清零。
    - 然后使用方法 `invert()` 逆变换。
    - 使用 `dispms.py` 显示结果。
7.  证明高斯核，方程 (4.25)，等价于无限维映射 $\boldsymbol{\phi}(\boldsymbol{g})$ 的内积。
8.  修改清单 4.2 中的程序，以额外计算 *多项式核函数* 的核矩阵
    $$\kappa_{\text{poly}}(\boldsymbol{g}_i, \boldsymbol{g}_j) = (\gamma \boldsymbol{g}_i^\top \boldsymbol{g}_j + r)^d. \qquad (4.41)$$
    参数 $r$ 称为 *偏置*，$d$ 称为核函数的 *次数*。
9.  Shawe-Taylor 和 Cristianini (2004) 证明（在其命题 5.2 中）中心化操作最小化了核矩阵的平均特征值。编写一个 Python 脚本执行以下操作：
    (a) 生成 $m$ 个随机 $N$ 维观测向量，并使用清单 4.2 中的例程计算 $m \times m$ 高斯核矩阵。
    (b) 确定其特征值以确认核矩阵是半正定的。
    (c) 对其进行中心化（参见方程 (4.31) 之后的代码）。
    (d) 重新确定特征值并验证其平均值已减小。
    (e) 使用上一个练习中的多项式核矩阵执行相同操作。
10. MNF 变换的对偶公式的核化版本（见第 3 章，练习 16）导致一个广义特征值问题，其形式为
    $$\boldsymbol{A}\boldsymbol{x} = \lambda \boldsymbol{B}\boldsymbol{x}, \qquad (4.42)$$
    其中 $\boldsymbol{A}$ 和 $\boldsymbol{B}$ 是对称的但不是满秩的。设对称 $m \times m$ 矩阵 $\boldsymbol{B}$ 的秩为 $r < m$，特征值为 $\lambda_1 \dots \lambda_m$，特征向量为 $\boldsymbol{u}_1 \dots \boldsymbol{u}_m$。证明方程 (4.42) 可以通过将 $\boldsymbol{B}$ 写成 *矩阵平方根* 的乘积 $\boldsymbol{B} = \boldsymbol{B}^{1/2} \boldsymbol{B}^{1/2}$ 来重新表述为一个普通的对称特征值问题。平方根定义为
    $$\boldsymbol{B}^{1/2} = \boldsymbol{P} \boldsymbol{\Lambda}^{1/2} \boldsymbol{P}^\top,$$
    其中 $\boldsymbol{P} = (\boldsymbol{u}_1 \dots \boldsymbol{u}_r)$，$\boldsymbol{\Lambda} = \text{Diag}(\lambda_1 \dots \lambda_r)$。
11. 24-邻域（以位置 $i$ 为中心的 $5 \times 5$ 数组）是否比图 4.15 中显示的团类型更多？

# 5 图像增强与校正

为后续章节（即本书最后四章）讨论监督/非监督分类与变化检测做准备，本章重点介绍预处理方法。这些方法主要分为两大类：*图像增强*（第5.1至5.4节）和*几何校正*（第5.5和5.6节）。讨论主要围绕光学/红外图像数据的处理展开。不过，第5.4节将介绍极化SAR图像并讨论斑点噪声去除问题。

## 5.1 查找表与直方图函数

图像的灰度增强可以通过*查找表*轻松实现。例如，对于字节编码的数据，像素强度 $g(i, j)$ 用于索引数组

$LUT[k], \quad k = 0 \dots 255,$

其中的条目值也介于0到255之间。可以选择这些条目来实现简单的直方图处理，例如线性拉伸、饱和度调整、均衡化等。对于 $r$ 行 $c$ 列的图像，像素值 $g(i, j)$ 被替换为

$f(i, j) = LUT[g(i, j)], \quad 0 \le i \le r - 1, \quad 0 \le j \le c - 1. \qquad (5.1)$

在推导合适的变换时，将像素强度 $g$ 的归一化直方图视为连续随机变量 $G$ 的概率密度 $p_g(g)$，并将查找表本身视为连续变换函数，即

$$f(g) = LUT(g),$$

其中 $g$ 和 $f$ 均限制在区间 $[0, 1]$ 内。我们将以*直方图均衡化*为例来说明该技术。首先，我们断言函数

$$f(g) = LUT(g) = \int_0^g p_g(t)dt \quad (5.2)$$

对应于直方图均衡化，其意义在于随机变量 $F = LUT(G)$ 具有均匀的概率密度。为理解这一点，请注意公式 (5.2) 中的函数 $LUT$ 满足定理 2.1 的单调性条件。因此，根据公式 (2.13)，$F$ 的概率密度函数为

$$p_f(f) = p_g(g) \left| \frac{dg}{df} \right|.$$

对公式 (5.2) 求导，

$$\frac{df}{dg} = p_g(g), \quad \frac{dg}{df} = \frac{1}{p_g(g)}$$

并且，由于在区间 $[0,1]$ 上所有概率均为正，

$$p_f(f) = p_g(g) \left| \frac{1}{p_g(g)} \right| = 1,$$

因此 $F$ 确实具有均匀密度。对于字节编码的数据，可以通过首先将 $p_g(g)$ 替换为归一化直方图来近似实现直方图均衡化

$$p_g(g_k) = \frac{n_k}{n}, \quad k = 0 \dots 255, \quad n = \sum_{j=0}^{255} n_j,$$

其中 $n_k$ 是灰度值为 $g_k$ 的像素数量。将公式 (5.2) 中的积分近似为求和，并归一化到区间 $[0,255]$，可得到查找表

$$LUT(g_k) = 255 \cdot \sum_{j=0}^k p_g(g_k) = 255 \cdot \sum_{j=0}^k \frac{n_j}{n}, \quad k = 0 \dots 255. \quad (5.3)$$

结果向下取整到最近的整数。由于量化，最终得到的直方图通常不会是完全均匀的，但可以实现将强度值扩展到覆盖整个灰度范围的预期效果。

密切相关的*直方图匹配*过程（即将图像直方图变换为匹配另一图像直方图或某个指定函数）可以使用概率密度近似类似地推导；详细讨论请参见 Gonzalez and Woods (2017)。清单 5.1 展示了直方图均衡化拉伸的直接 Python 实现。它高效利用了 `numpy.interp()` 函数，在输入数组 `x` 的每个强度值之间进行插值，插值范围介于直方图箱边缘 `bin_edges[:-1]`（即序列 `[0, 1 . . . 255]`）和归一化查找表值 `lut`（公式 (5.3)）之间。示例见第5章附带的 Jupyter notebook。

**清单 5.1：** 直方图均衡化（来自 auxil.auxil1.py 模块。）

```python
def histeqstr(x):
    x = bytestr(x)
    # histogram equalization stretch
    hist,bin_edges = np.histogram(x,256,(0,256))
    cdf = hist.cumsum()
    lut = 255*cdf/float(cdf[-1])
    return np.interp(x,bin_edges[:-1],lut)
```

## 5.2 高通空间滤波与特征提取

在第4章第4.2节中，我们介绍了空间域滤波，并给出了一个低通滤波器的简单示例；参见公式 (4.7)。现在我们将研究用于边缘和轮廓检测的高通滤波，这些技术用于实现低级特征匹配，例如图像配准。我们还将了解如何从 Python 解释器访问开源计算机视觉库 OpenCV 的高度优化算法，并查看 GEE Python API 上的类似功能。边缘检测也与特征提取结合用于场景分析和图像分割，这是第8章讨论的主题之一。局部图像特征和/或分割通常可以方便地用其*几何矩*来表征。本节还将简要介绍几何矩，并提供一个计算它们的 Python 脚本。

![公式 (5.5) 中 Sobel 滤波器 $h_1$ 的功率谱图像。低空间频率位于图像中心。](img/906c77cfcabe075f5091d91461511e4a_183_0.png)

**图 5.1** 公式 (5.5) 中 Sobel 滤波器 $h_1$ 的功率谱图像。低空间频率位于图像中心。

### 5.2.1 Sobel 滤波器

我们首先引入二维*梯度算子*

$$\nabla = \frac{\partial}{\partial \boldsymbol{x}} = \boldsymbol{i} \frac{\partial}{\partial x_1} + \boldsymbol{j} \frac{\partial}{\partial x_2}, \quad (5.4)$$

其中 $\boldsymbol{i}$ 和 $\boldsymbol{j}$ 分别是图像平面中水平和垂直方向的单位向量。在由连续标量函数 $g(x_1, x_2) = g(\boldsymbol{x})$ 表示的二维图像中，$\nabla g(\boldsymbol{x})$ 是一个指向灰度强度最大变化率方向的向量。

![对 Jülich ASTER 图像（图 1.1）3N 波段空间子集的 Sobel 边缘检测。](img/906c77cfcabe075f5091d91461511e4a_184_0.png)

**图 5.2** 对 Jülich ASTER 图像（图 1.1）3N 波段空间子集的 Sobel 边缘检测。

当然，强度值实际上是离散的，因此偏导数必须近似。例如，我们可以使用 *Sobel* 算子：

$$\frac{\partial g(\boldsymbol{x})}{\partial x_1}\bigg|_{\boldsymbol{x}=(i,j)} \approx [g(i-1, j-1) + 2g(i-1, j) + g(i-1, j+1)] - [g(i+1, j-1) + 2g(i+1, j) + g(i+1, j+1)] =: \nabla_1(\boldsymbol{x})$$

$$\frac{\partial g(\boldsymbol{x})}{\partial x_2}\bigg|_{\boldsymbol{x}=(i,j)} \approx [g(i-1, j-1) + 2g(i, j-1) + g(i+1, j-1)] - [g(i-1, j+1) + 2g(i, j+1) + g(i+1, j+1)] =: \nabla_2(\boldsymbol{x}),$$

它们分别等价于二维空间滤波器

$$h_1 = \begin{pmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \\ 1 & 0 & -1 \end{pmatrix} \quad \text{和} \quad h_2 = \begin{pmatrix} 1 & 2 & 1 \\ 0 & 0 & 0 \\ -1 & -2 & -1 \end{pmatrix}, \tag{5.5}$$

参见公式 (4.6)。像素 $x = (i, j)$ 处的梯度幅值为

$$\|\nabla g(i, j)\| = \sqrt{\nabla_1(\boldsymbol{x})^2 + \nabla_2(\boldsymbol{x})^2}.$$

边缘检测可以通过计算滤波后的图像

$$f(i, j) = \|\nabla(g(i, j))\|$$

并设置适当的阈值来实现。Sobel 滤波器（公式 (5.5)）涉及*差分*，这是高通滤波器的特征。它们具有这样的特性：在遍历恒定强度区域时返回接近零的值，而在强度变化区域返回正值或负值。以下代码计算 $h_1$ 的傅里叶功率谱；参见图 5.1。

```python
import numpy as np
from numpy import fft
import matplotlib.pyplot as plt
from matplotlib import cm
import auxil.auxil1 as auxil

# create filter
g = np.zeros((512, 512),dtype=float)
g[:3,:3] = np.array([[1,0,-1], [2,0,-2],[1,0,-1]])

# shift Fourier transform to center
a = np.reshape(range(512**2),(512,512))
i = a % 512
j = a // 512
g = (-1)**(i+j)*g

# compute power spectrum and display in a linear stretch
p = np.abs(fft.fft2(g))**2
plt.imshow(auxil.linstr(p), cmap=cm.jet)
```

$h_2$ 的傅里叶谱相同，但旋转了90度。Sobel 滤波器在 SciPy 包中可用。这里我们将其应用于 ASTER 图像的 3N 光谱波段的空间子集；参见图 5.2：

```python
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly
from scipy import ndimage

gdal.AllRegister()
infile = 'imagery/AST_20070501.tif'
inDataset = gdal.Open(infile,GA_ReadOnly)
cols = inDataset.RasterXSize
rows = inDataset.RasterYSize
band = inDataset.GetRasterBand(3)
image = band.ReadAsArray(0,0,cols,rows).astype(float)
edges0 = ndimage.sobel(image,axis=0)
edges1 = ndimage.sobel(image,axis=1)

# combine and perform 2% saturated linear stretch
edges = auxil.lin2pcstr(np.abs(edges0+edges1))
plt.imshow(edges[200:400,200:400], cmap=cm.gray)
```

请注意，边缘宽度变化很大，这取决于边缘的对比度和突变程度（强度）。

### 5.2.2 高斯-拉普拉斯滤波器

在灰度图像中，梯度的幅值在边缘处达到最大值。而二阶导数在该最大值处为零，并在其两侧立即呈现相反的符号。这提供了通过使用二阶导数滤波器，以单像素精度确定边缘位置的可能性。正如我们稍后将看到的，细边缘对于自动确定图像配准的不变特征非常有用。

图像强度的二阶导数可以用 *拉普拉斯* 算子计算，

$$\nabla^2 = \nabla^T \nabla = \frac{\partial^2}{\partial x_1^2} + \frac{\partial^2}{\partial x_2^2},$$

参见公式 5.4。拉普拉斯算子 $\nabla^2 g(\boldsymbol{x})$ 是一个各向同性的标量函数，当梯度幅值最大时其值为零。与梯度算子类似，拉普拉斯算子也可以用空间滤波器来近似，例如，

$$h = \begin{pmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{pmatrix}.$$

其功率谱如图 5.3 所示。该滤波器具有在恒定强度区域和强度恒定变化区域（例如，斜坡）返回零值的期望特性，但在这些区域的起始或终止处返回非零值。拉普拉斯滤波器往往对图像噪声非常敏感。通常在应用拉普拉斯滤波器之前，会先使用低通高斯滤波器来平滑图像。这等同于计算高斯函数本身的拉普拉斯，然后使用该结果推导出一个高通滤波器。回顾第 2 章，二维归一化高斯函数由下式给出

$$\frac{1}{2\pi\sigma^2} \exp\left(-\frac{1}{2\sigma^2}(x_1^2 + x_2^2)\right),$$

其中参数 $\sigma$ 决定了其范围。取二阶偏导数得到 *高斯-拉普拉斯* (LoG) 滤波器

$$\frac{1}{2\pi\sigma^6}(x_1^2 + x_2^2 - 2\sigma^2) \exp\left(-\frac{1}{2\sigma^2}(x_1^2 + x_2^2)\right).$$

下面的脚本演示了 LoG 滤波器（存储在变量 filt 中的 16 × 16 数组；参见 Jupyter notebook）的使用，通过确定符号变化从灰度图像生成细边缘或轮廓。

```python
# pad the ASTER image
impad = np.zeros((rows+16,cols+16))
impad[:rows,:cols] = image
# pad the filter as well
filtpad = impad*0.0
filtpad[:16,:16] = filt
# filter in frequency domain
im = np.real(fft.ifft2(fft.fft2(impad)*fft.fft2(filtpad)))
# get zero-crossings
idx = np.where( (im*np.roll(im,1,axis=0)<0) | \
                (im*np.roll(im,1,axis=1)<0) )
# get edge strengths
edges0 = ndimage.sobel(im,axis=0)
edges1 = ndimage.sobel(im,axis=1)
edges = auxil.lin2pcstr(np.abs(edges0+edges1))
# assign edge strengths at zero-crossings
im1 = 0.0*im
im1[idx] = edges[idx]
plt.imshow(im1[200:400,200:400],cmap='gray')
```

滤波在适当的填充后，在频域中进行。水平和垂直方向的零交叉点是通过图像与其自身分别向右和向上移动一个像素的副本的乘积来确定的。符号变化对应于乘积数组中的负值，这些负值定义了轮廓。轮廓像素强度被设置为由 Sobel 滤波器确定的局部梯度的幅值。这允许应用后续的阈值处理来识别更重要的轮廓。二维 LoG 滤波器的表面图如图 5.4 所示；滤波后的图像显示在图 5.5 中。与图 5.2 相比，可以看到轮廓更细。“意大利面”效应是其特征。

**图 5.4**
在 16 × 16 网格上的高斯-拉普拉斯滤波器，σ = 2。

### 5.2.3 OpenCV 和 GEE 算法

开源计算机视觉库 OpenCV，虽然主要面向实时视觉应用，但它是一个包含有用图像处理程序的宝库，所有这些程序都可以从 Python 轻松访问。以下是来自 opencv.org 网站的一段引文：

> OpenCV 在 BSD 许可证下发布，因此对学术和商业用途都是免费的。它具有 C++、C、Python 和 Java 接口，并支持 Windows、Linux、Mac OS、iOS 和 Android。OpenCV 的设计注重计算效率，并高度关注实时应用。

接下来，我们将通过两个著名的特征检测算法，演示 OpenCV 在遥感图像分析中的应用，并在本文的其余部分，我们将继续在我们的许多 Python 脚本中自由使用该库。Google Earth Engine 平台上也有用于服务器端特征提取的内置函数，我们也将简要研究其中一个。

#### 5.2.3.1 角点检测

在灰度图像中，像素位置 $\boldsymbol{x}$ 邻域内的局部（标量）变差函数可以估计为

$$\gamma(\boldsymbol{h}) = \langle (g(\boldsymbol{x}) - g(\boldsymbol{x} + \boldsymbol{h}))^2 \rangle$$

其中 $\langle \cdot \rangle$ 表示在像素邻域上的平均值；参见公式 (3.68)。一个角点，或者通常来说，一些有趣的特征，如局部亮斑或暗斑，其特征是在位移向量 **h** 的所有方向上 $\gamma(\boldsymbol{h})$ 都具有较大的值。另一方面，边缘仅在几乎与其正交的方向上表现出较大的变化，而无特征区域在所有方向上的变化都很小。遵循 Harris 和 Stephens (1988) 的方法，我们首先写出公式 (5.8) 中 $g(\boldsymbol{x} + \boldsymbol{h})$ 的一阶泰勒级数近似：

$$g(\boldsymbol{x} + \boldsymbol{h}) \approx g(\boldsymbol{x}) + \boldsymbol{h}^\top \frac{\partial g(\boldsymbol{x})}{\partial \boldsymbol{x}} = g(\boldsymbol{x}) + \boldsymbol{h}^\top \nabla g(\boldsymbol{x});$$

参见公式 (1.55)。由此，变差函数 $\gamma(\boldsymbol{h})$ 可以近似地写为

$$\gamma(\boldsymbol{h}) \approx \left\langle \left( \boldsymbol{h}^\top \nabla g(\boldsymbol{x}) \right)^2 \right\rangle,$$

或者，展开二次项，

$$\gamma(\boldsymbol{h}) \approx \boldsymbol{h}^\top \left\langle \nabla g(\boldsymbol{x}) \nabla g(\boldsymbol{x})^\top \right\rangle \boldsymbol{h}$$
$$= \boldsymbol{h}^\top \left\langle \begin{pmatrix} \left( \frac{\partial g(\boldsymbol{x})}{\partial x_1} \right)^2 & \frac{\partial g(\boldsymbol{x})}{\partial x_1} \frac{\partial g(\boldsymbol{x})}{\partial x_2} \\ \frac{\partial g(\boldsymbol{x})}{\partial x_1} \frac{\partial g(\boldsymbol{x})}{\partial x_2} & \left( \frac{\partial g(\boldsymbol{x})}{\partial x_2} \right)^2 \end{pmatrix} \right\rangle \boldsymbol{h} \quad (5.9)$$
$$\approx \boldsymbol{h}^\top \begin{pmatrix} \langle \nabla_1(\boldsymbol{x})^2 \rangle & \langle \nabla_1(\boldsymbol{x}) \nabla_2(\boldsymbol{x}) \rangle \\ \langle \nabla_1(\boldsymbol{x}) \nabla_2(\boldsymbol{x}) \rangle & \langle \nabla_2(\boldsymbol{x})^2 \rangle \end{pmatrix} \boldsymbol{h} = \boldsymbol{h}^\top \boldsymbol{A} \boldsymbol{h},$$

其中 $\nabla_i(\boldsymbol{x})$, $i = 1, 2$，是第 5.2.1 节中介绍的 Sobel 梯度算子。公式 (5.9) 中的矩阵 $\boldsymbol{A}$ 是对称的，并且对于足够大的邻域也是正定的。因此，在其主轴坐标系中，我们可以将公式 (5.9) 写为

$$\gamma(\boldsymbol{h}) \approx \boldsymbol{h}^\top \begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix} \boldsymbol{h} = \lambda_1 h_1^2 + \lambda_2 h_2^2,$$

其中 $\lambda_1$ 和 $\lambda_2$ 是 $\boldsymbol{A}$ 的实正特征值。如果变差函数 $\gamma(\boldsymbol{h})$ 在所有方向 $\boldsymbol{h}$ 上都很大，那么显然两个特征值都必须很大。OpenCV 滤波器函数 `cornerMinEigenVal()` 计算场景中每个像素的方形邻域内 $\boldsymbol{A}$ 的最小特征值，并将结果作为浮点图像返回。然后可以对该图像进行阈值处理，以区分重要的角点或其他特征。

#### 5.2.3.2 Canny 边缘检测器

Canny 边缘检测器 (Canny, 1986) 与角点检测算法类似，基于梯度滤波器，如 Sobel 滤波器。首先应用高斯平滑滤波器来抑制噪声，然后应用梯度滤波器，由此得到梯度的幅值

$$\|\nabla g(i, j))\| = \sqrt{\nabla_1(\boldsymbol{x})^2 + \nabla_2(\boldsymbol{x})^2}$$

清单 5.2：使用 OpenCV 进行角点和 Canny 边缘检测。

```python
#!/usr/bin/env python3
# Name: ex5_1.py
import numpy as np
import os, sys, getopt
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly,GDT_Float32
import cv2 as cv

def main():
    options,args = getopt.getopt(sys.argv[1:],'b:a:')
    b = 1
    algorithm = 1
    for option, value in options:
        if option == '-b':
            b = eval(value)
        elif option == '-a':
            algorithm = eval(value)
    gdal.AllRegister()
    infile = args[0]
    path = os.path.dirname(infile)
    basename = os.path.basename(infile)
    root, ext = os.path.splitext(basename)
    inDataset = gdal.Open(infile,GA_ReadOnly)
    cols = inDataset.RasterXSize
    rows = inDataset.RasterYSize
    rasterBand = inDataset.GetRasterBand(b)
    band = rasterBand.ReadAsArray(0,0,cols,rows).astype(np.uint8)
    if algorithm==1:
        # 角点检测，窗口大小 7x7
        result = cv.cornerMinEigenVal(band, 7)
        outfile = path+'/'+root+'_corner'+ext
    else:
        # 边缘检测，窗口大小 7x7
        result = cv.Canny(band,50,150)
        outfile = path+'/'+root+'_canny'+ext
    # 写入磁盘
    driver = inDataset.GetDriver()
    outDataset = driver.Create(outfile,
                    cols,rows,1,GDT_Float32)
    outBand = outDataset.GetRasterBand(1)
    outBand.WriteArray(result,0,0)
    outBand.FlushCache()
    outDataset = None; inDataset = None
    print('result written to %s'%outfile)
if __name__ == '__main__':
    main()
```

及其方向

$$\theta = \arctan\left(\frac{\nabla_2(\boldsymbol{x})}{\nabla_1(\boldsymbol{x})}\right)$$

都会被计算出来。接下来我们引用一篇优秀的维基百科文章：

> 给定图像梯度的估计值后，会进行搜索以确定梯度幅值在梯度方向上是否呈现局部最大值。... 从这个被称为非极大值抑制的阶段，会得到一组以二值图像形式表示的边缘点。这些有时被称为“细边缘”。

大的强度梯度比小的强度梯度更可能对应边缘。在大多数情况下，不可能指定一个阈值，使得给定的强度梯度在此阈值处从对应边缘切换为不对应边缘。因此，Canny 使用了带有滞后的阈值处理。

*带有滞后的阈值处理需要两个阈值：高阈值和低阈值。假设重要的边缘应沿着图像中的连续曲线分布，这使我们能够追踪给定线条的微弱部分，并丢弃一些不构成线条但产生了大梯度的噪声像素。因此，我们首先应用高阈值。这标记出了我们相当确定是真实的边缘。从这些边缘开始，利用先前推导的方向信息，可以在图像中追踪边缘。在追踪边缘时，我们应用较低的阈值，只要找到起点，就能追踪边缘的微弱部分。

一旦这个过程完成，我们就得到了一个二值图像，其中每个像素被标记为边缘像素或非边缘像素。从边缘追踪步骤的互补输出来看，以这种方式获得的二值边缘图也可以被视为一组边缘曲线。

清单 5.2 展示了一个简单的独立脚本，用于演示角点和 Canny 边缘检测。对于角点检测，使用 `cornerMinEigenVal()` 函数处理选定的图像波段，窗口大小为 $7 \times 7$（第 31 行）。Canny 边缘检测器的下限和上限滞后阈值分别为 50 和 150（第 35 行）。图 5.6 展示了一个示例，该图是在 Jupyter notebook 中使用以下命令创建的：

```python
%run scripts/ex5_1 -b 3 -a 1 imagery/AST_20070501.tif
%run scripts/ex5_1 -b 3 -a 2 imagery/AST_20070501.tif
%run scripts/dispms -f imagery/AST_20070501_corner.tif -e 3 -d [200,200,200,200]
```

*在第 5.6 节中，我们将提到一种用于轮廓检测的类似滞后方法。

![](img/906c77cfcabe075f5091d91461511e4a_192_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_192_1.png)

**图 5.6** 从与**图 5.5** 相同的 ASTER 图像 3N 波段空间子集中检测到的角点和边缘。左图：线性 2% 直方图拉伸下的最小特征值强度。右图：Canny 边缘。

```python
-F imagery/AST_20070501_canny.tif -E 2 -D [200,200,200,200]
```

在前两行中，使用 -b 选项选择光谱波段，使用 -a 选项选择算法（1=角点，2=Canny）。

#### 5.2.3.3 在 GEE 上进行 Canny 边缘检测

GEE 也有一个 Canny 边缘检测器，以下脚本这次将其应用于完整的 LANDSAT 7 ETM+ 场景数据：

```python
import ee
ee.Initialize()
im = ee.Image(
    'LANDSAT/LE07/C02/T1_RT_TOA/LE07_197025_20010626').select('B4')
edges = ee.Algorithms.CannyEdgeDetector(im,0.2)
gdexporttask = ee.batch.Export.image.toAsset(edges,
    description='assetExportTask',
    assetId='projects/ee-mortcanty/assets/CRC5/canny',
    scale=30,
    maxPixels=1e9)
```

在从可见光近红外波段 B4 确定边缘图像后，将其导出到 GEE 资产。GEE 版本只允许设置单个下限阈值。这里设置为 0.2，因为图像是 TOA 反射率，强度值在 [0, 1] 区间内。**图 5.7** 是 GEE 代码编辑器的屏幕截图，显示了部分边缘图像叠加在背景卫星地图上的效果。

![](img/906c77cfcabe075f5091d91461511e4a_193_0.png)

**图 5.7**
使用 GEE Canny 边缘检测器从 LANDSAT 7 ETM+ 图像的波段 4 提取的边缘。地图数据 (c)2023 Google。

### 5.2.4 不变矩

矩和矩的函数在图像分类、目标识别和图像场景分析中被广泛使用（Prokop and Reeves, 1992）。例如，从图 5.5 中提取的闭合轮廓这样的特征，可以用其*几何矩*来描述。设 $S$ 表示属于该特征的像素集合。该特征的 $p, q$ 阶（离散）几何矩定义为（参见，例如，Haberächer (1995); Gonzalez and Woods (2017)）

$$m_{pq} = \sum_{i,j \in S} g(i, j) i^p j^q, \quad p, q = 0, 1, 2 \ldots$$ (5.10)

因此，$m_{00}$ 是特征的总强度，或者在二值表示中（如果 $(i, j) \in S$ 则 $g(i, j) = 1$，否则 $g(i, j) = 0$），$m_{00}$ 是像素的数量。特征的重心 $(\bar{x}_1, \bar{x}_2)$ 为

$$\bar{x}_1 = \frac{m_{10}}{m_{00}}, \quad \bar{x}_2 = \frac{m_{01}}{m_{00}}.$$ (5.11)

平移不变的*中心矩* $\mu_{pq}$ 通过将原点移至重心获得，

$$\mu_{pq} = \sum_{i,j \in S} g(i - \bar{x}_1, j - \bar{x}_2)(i - \bar{x}_1)^p(j - \bar{x}_2)^q \quad (5.12)$$

而*归一化中心矩* $\eta_{pq}$ 通过以下归一化得到；参见练习 5，

$$\eta_{pq} = \frac{1}{\mu_{00}^{(p+q)/2+1}} \mu_{pq}. \quad (5.13)$$

归一化中心矩除了数字量化效应外，在平移和尺度变化下都是不变的。例如，在二值表示中，矩 $\eta_{20}$ 为

$$\eta_{20} = \frac{1}{\mu_{00}^2} \mu_{20} = \frac{1}{n^2} \sum_{i,j \in S} (i - \bar{x}_1)^2 = \frac{1}{n} \sum_{i \in S} (i - \bar{x}_1)^2,$$

其中 $n = |S|$，即 $S$ 的基数。这正是特征在 $x_1$ 方向上的方差。

最后，我们可以定义 *Hu 矩*，它们是阶数 $p + q \le 3$ 的归一化中心矩的函数，并且在旋转下是不变的；参见 Hu (1962) 或 Gonzalez and Woods (2017)。总共有七个这样的矩，前四个由下式给出

$$\begin{aligned} h_1 &= \eta_{20} + \eta_{02} \\ h_2 &= (\eta_{20} - \eta_{02})^2 + 4\eta_{11}^2 \\ h_3 &= (\eta_{30} - 3\eta_{12})^2 + (\eta_{03} - 3\eta_{21})^2 \\ h_4 &= (\eta_{30} + \eta_{12})^2 + (\eta_{03} + \eta_{21})^2. \end{aligned} \quad (5.14)$$

为了说明它们的旋转不变性，考虑将坐标轴绕特征的重心旋转角度 $\theta$。一个点 $(i, j)$ 根据下式变换

$$\begin{pmatrix} i' \\ j' \end{pmatrix} = \begin{pmatrix} \cos \theta & \sin \theta \\ -\sin \theta & \cos \theta \end{pmatrix} \begin{pmatrix} i \\ j \end{pmatrix} = \boldsymbol{A} \begin{pmatrix} i \\ j \end{pmatrix}.$$

那么，同样在二值图像中，旋转坐标系中的第一个不变矩为

$$\begin{aligned} h_1 &= \frac{1}{n^2} \sum_{i',j' \in S} (i'^2 + j'^2) = \frac{1}{n^2} \sum_{i',j' \in S} (i', j') \begin{pmatrix} i' \\ j' \end{pmatrix} \\ &= \frac{1}{n^2} \sum_{i,j \in S} (i, j) \boldsymbol{A}^\top \boldsymbol{A} \begin{pmatrix} i \\ j \end{pmatrix} = \frac{1}{n^2} \sum_{i,j \in S} (i^2 + j^2), \end{aligned}$$

因为 $\boldsymbol{A}^\top \boldsymbol{A} = \boldsymbol{I}$。

## 高通空间滤波与特征提取

胡矩仅在连续形状的极限情况下才严格不变。图像特征的离散性会引入误差，对于高阶矩，这种误差尤为显著。Liao 和 Pawlak (1996) 给出了几何矩的校正公式（公式 5.10），以减小误差。为了演示其不变性，以下代码生成了图 5.8 所示的特征，然后调用 OpenCV 包中的 `cv.moments()` 和 `cv.HuMoments()` 来计算不变矩的对数；关于这两个函数的解释见下文。

**图 5.8**
一个经过平移、缩放和旋转的“飞机”特征。

仅打印前四个矩。

```python
from scipy.ndimage import rotate
# Airplanes
A = np.array([[0,0,0,0,0,1,0,0,0,0,0],
              [0,0,0,0,1,1,1,0,0,0,0],
              [0,0,0,0,1,1,1,0,0,0,0],
              [0,0,0,1,1,1,1,1,0,0,0],
              [0,0,1,1,0,1,0,1,1,0,0],
              [0,1,1,0,0,1,0,0,1,1,0],
              [1,0,0,0,0,1,0,0,0,0,1],
              [0,0,0,0,0,1,0,0,0,0,0],
              [0,0,0,0,1,1,1,0,0,0,0],
              [0,0,0,0,0,1,0,0,0,0,0]])
im = np.zeros((200,200))
im[50:60,30:41] = A
im1 = im*0
im1[75:125,50:105] = auxil.rebin(A,(50,55))
im2 = rotate(im1,45)
plt.imshow(im + im1 + im2[:200,:200])

import cv2 as cv
hu = cv.HuMoments(cv.moments(im)).ravel()
hu1 = cv.HuMoments(cv.moments(im1)).ravel()
hu2 = cv.HuMoments(cv.moments(im2)).ravel()
print(hu[:4])
print(hu1[:4])
print(hu2[:4])
```

```
[3.3262e-01 2.9152e-04 2.1044e-03 1.5381e-03]
[3.3796e-01 2.9152e-04 2.1044e-03 1.5381e-03]
[3.3794e-01 2.8995e-04 2.1018e-03 1.5369e-03]
```

作为一个更复杂的例子，清单 5.3 所示的 Python 脚本 `ex5_2.py` 从一个图像波段（此处为 ASTER 图像的波段 1）中提取“显著轮廓”，

```
run scripts/ex5_2 -b 1 imagery/AST_20070501.tif,
```

计算其不变矩，并绘制矩对数的直方图，广泛使用了 OpenCV 函数。第 26 行的 `findContours()` 函数从第 25 行 Canny 边缘检测器返回的二值图像中提取轮廓。`cv.CHAIN_APPROX_NONE` 标志表示返回的轮廓不会被压缩，而 `cv.RETR_LIST` 标志表示忽略轮廓层次结构（即哪个轮廓被哪个轮廓包含）。计算各个轮廓的七个胡矩并存储在数组中（第 32-36 行）。这分两步完成：首先用 `moments()`（第 35 行）确定平移和缩放不变量，然后将这些不变量传递给 `HuMoments()`（第 36 行）。对于非常简单的轮廓形状，高阶矩将为零。在取对数并绘制前三个胡矩的直方图之前，第 39 行会检查此条件。

**图 5.9**
图像轮廓的前三个胡矩对数的直方图。

### 清单 5.3：图像轮廓的胡不变矩。

```python
#!/usr/bin/env python3
#Name:  ex5_2.py
import sys, getopt
import numpy as np
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly
import cv2 as cv
import matplotlib.pyplot as plt
def main():
    options,args = getopt.getopt(sys.argv[1:],'b:')
    b = 1
    for option, value in options:
        if option == '-b':
            b = eval(value)
    gdal.AllRegister()
    infile = args[0]
    #  read band of an MS image
    inDataset = gdal.Open(infile,GA_ReadOnly)
    cols = inDataset.RasterXSize
    rows = inDataset.RasterYSize
    rasterBand = inDataset.GetRasterBand(b)
    band = np.uint8(rasterBand
                     .ReadAsArray(0,0,cols,rows))
    #  find significant contours
    edges = cv.Canny(band, 20, 80)
    contours,hierarchy = cv.findContours(edges,
                    cv.RETR_LIST,cv.CHAIN_APPROX_NONE)
    #  determine Hu moments
    num_contours = len(hierarchy[0])
    hus = np.zeros((num_contours,7),dtype=np.float32)
    arr = np.zeros((rows, cols), dtype=np.uint8)
    for i in range(num_contours):
        arr = arr*0
        cv.drawContours(arr, contours, i, 1)
        m = cv.moments(arr)
        hus[i,:] = cv.HuMoments(m).ravel()
    #  plot histogram of logs of the first Hu moments
    for i in range(3):
        idx = np.where(hus[:,i]>0)
        hist,e=np.histogram(np.log(hus[idx,i]),50)
        plt.plot(e[1:],hist,label='Hu moment %i'%(i+1))
    plt.legend(); plt.xlabel('log($\mu$)'); plt.show()
if __name__ == '__main__':
    main()
```

有关所用函数及其参数的更详细解释，请参阅 OpenCV 文档。该脚本生成的直方图如图 5.9 所示。三个直方图中的尖峰对应于简单的线段，即具有较大第一矩和较小高阶矩的线段。如图 5.9 所示的胡矩谱可用于，例如，识别用于图像-图像配准的匹配轮廓，我们将在第 5.6.2 节简要回顾它们。

几何矩是像素强度在单项式 $f_{pq}(i, j) = i^p j^q$ 上的投影。连续等效形式 $f_{pq}(\boldsymbol{x}) = x_1^p x_2^q$ 不是正交的，即

> $$\int f_{pq}(\boldsymbol{x}) f_{p'q'}(\boldsymbol{x}) d\boldsymbol{x} \neq 0, \quad p, q \neq p'q',$$

因此几何矩及其不变导数携带冗余信息。替代的矩系统可以用正交的勒让德多项式或泽尼克多项式来定义，这对于图像重建特别相关；参见 Teague (1980)。

## 5.3 全色锐化

我们将在后续章节中遇到的变化检测和分类算法利用了遥感图像提供的空间和光谱信息。许多常见的卫星平台（例如，LANDSAT 8 OLI、SPOT、IKONOS、QuickBird、GeoEye）提供配准的全色图像，其地面分辨率远高于多光谱波段。然而，如果没有额外的处理，光谱变化检测或分类方法的应用首先受限于多光谱数据较差的空间分辨率。

传统的图像融合技术，例如下文讨论的著名的 HSV 变换，可用于锐化光谱分量。然而，混入全色图像的效果通常会显著“稀释”光谱信息，并且例如在分类的情况下，会降低多维特征空间中的类别可分性。HSV 变换的另一个缺点是只能使用三个可用的光谱通道。在下文中，在概述 HSV 方法之后，我们考虑一些替代的（且更好的）融合技术。有关图像融合所涉及问题的精彩讨论，请参见 Aanaes 等人 (2008)，有关综述和比较，请参见 Amro 等人 (2011)。

**图 5.11**
使用主成分变换进行全色融合。

### 5.3.1 HSV 融合

在具有 24 位图形（在 Windows 系统上称为“真彩色”）的计算机中，多光谱图像的三个波段可以显示，每个加法原色（红、绿、蓝）使用 8 位。可能的颜色有 $2^{24} \approx 16$ 百万种。显示器将波段显示为 RGB 彩色合成图像，根据光谱波段和直方图函数的选择，它可能看起来自然，也可能不自然；例如参见图 1.1。图像中给定像素的颜色可以在笛卡尔坐标系（RGB 颜色立方体）中表示为向量或点，如图 5.10 所示。

另一种颜色表示是基于*色调*、*饱和度*和*明度*（HSV）。明度（有时称为*强度*）可以看作是沿着与 RGB 表示中三个正交原色轴等距的轴（RGB 立方体的主对角线，如图所示）的距离。

## 5.3.1 HSV融合

HSV颜色空间由三个分量定义：色调（Hue）、饱和度（Saturation）和明度（Value）。明度轴（图5.10中的虚线）上的所有点具有相等的R、G、B值，因此呈现为灰度阴影。色调指的是实际的颜色，定义为在垂直于明度轴的平面上，从指向RGB立方体红色顶点的参考线开始测量的角度。饱和度是“颜色量”的度量，由色调平面上描述的圆的半径表示。

一种常用的融合三个低分辨率多光谱波段与一个高分辨率全色图像的方法是：将前者重采样到全色分辨率，将其从RGB转换到HSV坐标，用灰度全色图像替换V分量（在对两者进行某种直方图匹配或归一化之后），然后转换回RGB空间。

此过程被称为*HSV全色图像锐化*，在Earth Engine上非常容易演示。以下内容改编自GEE JavaScript文档：

```
import ee
ee.Initialize()
# Load a Landsat 8 top-of-atmosphere reflectance image.
image = ee.Image('LANDSAT/LC08/C02/T1_TOA/LC08_044034_20140318')
# Convert the RGB bands to the HSV color space.
hsv = image.select(['B4', 'B3', 'B2']).rgbToHsv()
# Swap in the panchromatic band and convert back to RGB.
sharpened = ee.Image.cat([
  hsv.select('hue'), hsv.select('saturated'),
  image.select('B8')]).hsvToRgb()
```

要进行前后对比，只需将锐化后的图像导出到Assets，然后将其与原始场景叠加；参见配套的notebook。

### 5.3.2 Brovey融合

在*Brovey*或*颜色归一化*融合（Vrabel, 1996）中，每个重采样的多光谱像素乘以对应全色像素强度与所有多光谱强度之和的比值。第k个融合多光谱通道中校正后的像素强度$\bar{g}_k(i, j)$由下式给出：

$$\bar{g}_k(i, j) = g_k(i, j) \cdot \frac{g_p(i, j)}{\sum_{k'} g_{k'}(i, j)}, \quad (5.15)$$

其中$g_k(i, j)$是第k个光谱波段的（重采样）像素强度，$g_p(i, j)$是全色图像中对应的像素强度。此技术假设全色图像所覆盖的光谱范围与多光谱波段所覆盖的范围基本相同。这种情况很少见。此外，为避免偏差，所使用的强度应为卫星传感器处的辐射亮度，这意味着需要使用传感器的定标数据。

![图5.12](img/906c77cfcabe075f5091d91461511e4a_201_0.png)

**图5.12** 使用DWT滤波器组对IKONOS（©DigitalGlobe）多光谱图像进行全色锐化。左：加拿大一处核反应堆综合体图像的全色锐化多光谱波段。右：原始波段上采样4倍后的图像。

### 5.3.3 PCA融合

使用主成分分析（Welch and Ahlers, 1987）的全色锐化与HSV方法类似。经过PCA变换后，第一主成分被全色图像替换（同样在某种归一化之后），然后反转变换；参见图5.11。使用HSV、Brovey、PCA以及密切相关的Gram-Schmidt变换进行图像锐化，在大多数商业图像处理环境中都可用，例如ENVI（Harris Geospatial Solutions）或Geomatica（PCI Geomatics）。

### 5.3.4 DWT融合

第4章已展示，二维图像的离散小波变换等效于图4.10所示高低通滤波器组的迭代应用；另见图4.11。当全色和多光谱空间分辨率恰好相差$2^n$倍（n为整数）时，DWT滤波器组可以以一种优雅的方式（Ranchin and Wald, 2000）实现全色锐化。这在SPOT、LANDSAT 7 ETM+、LANDSAT 8 OLI、IKONOS、QuickBird、GeoEye和ASTER等影像中很常见。

例如，对于IKONOS影像，全色和四个多光谱波段的分辨率恰好相差4倍，其DWT融合过程如下：

a) 全色图像$f_n(i, j)$被滤波两次，得到一个降质图像$f_{n-2}(i, j)$以及两个尺度的小波系数（参见图4.10和4.11）。
b) 全色图像的低通滤波部分以及四个多光谱波段都再次被滤波一次（在IKONOS数据的情况下，所有五个波段的低通部分现在具有8米的像素分辨率）。
c) 高频分量$C_{n-3}^z; z = H, V, D$被采样以估计每个多光谱波段的辐射归一化系数$a^z$和$b^z$：

$$a^z = \hat{\sigma}_{ms}^z / \hat{\sigma}_{pan}^z$$
$$b^z = \hat{m}_{ms}^z - a^z \hat{m}_{pan}^z,$$

其中$\hat{m}^z$和$\hat{\sigma}^z$分别表示估计的均值和标准差。

d) 然后，这些系数用于将全色图像的小波系数归一化到每个多光谱波段在$n-2$和$n-1$尺度的系数；参见练习7：

$$C_k^z(i, j) \rightarrow a^z C_k^z(i, j) + b^z, \quad z = H, V, D, \quad k = n-2, n-1.$$

(5.17)

e) 最后，全色图像的降质部分$f_{n-2}(i, j)$被依次替换为四个原始多光谱波段，然后反转滤波器组。

因此，我们得到了“如果多光谱传感器具有全色传感器的分辨率将会看到什么”（Ranchin and Wald, 2000）。使用DWT进行全色锐化的Python脚本记录在附录C中。图5.12展示了IKONOS影像的DWT全色锐化示例，该示例在第5章的Jupyter notebook中通过以下命令获得：

```
run scripts/dwt -r 4 -b 4 -d [50,100,200,200] imagery/IKON_ms imagery/IKON_pan
========================================
            DWT Pansharpening
========================================
Sun Feb 25 14:44:30 2018
MS  file: imagery/pickering_ms
PAN file: imagery/pickering_pan
Wavelet correlations:
Band 1:    0.820    0.639    0.402
Band 2:    0.819    0.659    0.429
Band 3:    0.790    0.615    0.400
Band 4:    0.720    0.570    0.394
Result written to imagery/IKON_ms_pan_dwt

run scripts/dispms -f imagery/IKON_ms_pan_dwt -p [4,3,2] -e 3 -F imagery/IKON_ms -D [50,100,200,200] -P [4,3,2] -E 3
```

改进效果在notebook中更为明显。

### 5.3.5 À trous融合

使用离散小波变换获得的全色锐化图像的光谱保真度非常好，如下文所示。然而，DWT不是*平移不变*的（Bradley, 2003），这意味着输入阵列中的小空间位移可能导致其不同尺度的小波系数发生重大变化。如果只是简单地反转变换，这对完美重建没有影响。然而，当多光谱波段如前一节所述被“注入”全色图像金字塔时，可能会发生小的错位。这有时会导致锐化产品中出现空间伪影（模糊、阴影、阶梯效应）（Yocky, 1996）。这些效应在图5.12中仔细观察时可见，尤其是在Jupyter notebook中。

作为DWT的替代方案，*à trous小波变换*（ATWT）已被提出用于图像锐化（Aiazzi et al., 2002）。ATWT是一种多分辨率分解，形式上由一个低通滤波器$H = \{h(0), h(1), \dots\}$和一个高通滤波器$G = \delta - H$定义，其中$\delta$表示全通滤波器。高频部分就是原始图像与低通滤波图像之间的差异。不足为奇的是，如果输出被下采样，此变换不允许完美重建。因此，根本不执行下采样。相反，在低通滤波器的第k次迭代中，在$H$的元素之间插入$2^{k-1}$个零。这意味着在第一次迭代时每隔一个像素被插值（平均）：

$$H = \{h(0), 0, h(1), 0, \dots\},$$

而在第二次迭代时

$$H = \{h(0), 0, 0, h(1), 0, 0, \dots\},$$

等等（因此得名*à trous* = 带孔）。低通滤波器通常选择为对称的（例如，不同于Daubechies小波滤波器）。一个好的选择是三次B样条滤波器（Núñez et al., 1999），$H = \{1/16, 1/4, 3/8, 1/4, 1/16\}$；参见第3章练习9。

图5.13概述了附录C中记录的Python脚本**atwt.py**实现的ATWT全色锐化方案，假设空间分辨率相差两倍：MS波段被重采样以匹配高分辨率波段的尺寸。*à trous*变换应用于两个波段（列和行使用上采样的三次样条滤波器进行滤波，与原始图像的差异决定了高通结果）。全色图像的高频分量以类似于DWT锐化的方式归一化到MS图像，即公式(5.16)和(5.17)。然后，平滑的全色分量被滤波后的MS图像替换，然后反转变换。

该变换高度冗余，需要相当多的计算机存储来实现。然而，当用于图像锐化时，它

### 5.3.6 一个质量指数

已有若干定量指标被提出，用于评估在全色锐化过程中多光谱波段光谱特性退化的程度（Tsai, 1982）。Wang 和 Bovik（2002）提出了一种特别简单直观的度量方法，用于衡量两个图像波段（其像素强度分别由 $f$ 和 $g$ 表示）之间的光谱保真度：

$$Q = \frac{\sigma_{fg}}{\sigma_f \sigma_g} \cdot \frac{2\bar{f}\bar{g}}{\bar{f}^2 + \bar{g}^2} \cdot \frac{2\sigma_f \sigma_g}{\sigma_f^2 + \sigma_g^2} = \frac{4\sigma_{fg}\bar{f}\bar{g}}{(\bar{f}^2 + \bar{g}^2)(\sigma_f^2 + \sigma_g^2)}, \quad (5.18)$$

其中 $\bar{f}$ ($\bar{g}$) 和 $\sigma_f^2$ ($\sigma_g^2$) 分别是波段 $f$ ($g$) 的均值和方差，$\sigma_{fg}$ 是两个波段的协方差。公式 (5.18) 中的第一个因子是两幅图像之间的相关系数，取值范围为 $[-1, 1]$；第二个因子比较它们的平均亮度，取值范围为 $[0, 1]$；第三个因子比较它们的对比度，取值范围同样为 $[0, 1]$。因此，完美的光谱对应将给出 $Q = 1$ 的值。*

**表 5.1**
五种全色锐化方法的质量指数。

| 多光谱波段 | HSV | PCA | G-S | DWT | ATWT |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0.376 | 0.986 | 0.949 | 0.977 | 0.921 |
| 2 | 0.228 | 0.977 | 0.929 | 0.977 | 0.923 |
| 3 | 0.325 | 0.964 | 0.897 | 0.980 | 0.931 |
| 4 | – | 0.899 | 0.905 | 0.971 | 0.911 |
| 平均值 | 0.309 | 0.957 | 0.920 | **0.976** | 0.921 |

由于图像质量通常不是空间不变的，通常的做法是在 $M$ 个滑动窗口中计算 $Q_j$，然后对所有窗口取平均值：

$$Q = \frac{1}{M} \sum_{j=1}^{M} Q_j.$$

表 5.1 给出了针对图 5.12 和 5.14 中图像，使用 HSV、PCA、Gram–Schmidt、DWT 和 ATWT 融合方法得到的结果。离散小波变换表现最佳。计算是使用 ENVI/IDL 脚本完成的；参见 Canty (2014)。

> *应当指出，该指数是“边缘性”的，因为它是在波段级别上比较原始图像和锐化图像。一种更严格的方法是同时检验均值向量和协方差矩阵是否相等；参见 Anderson (2003)。

## 5.4 极化 SAR 图像的辐射校正

与可见光/红外图像相比，SAR 图像最显著的特征是令人困扰的“散斑”效应，这使得视觉解译非常困难。例如，对于图 1.2 中的单视数据，这种效应极为明显。散斑呈现出随机噪声的外观，但它实际上是雷达信号相干性的确定性结果。尽管在某些情况下不利，但接收雷达信号幅度中的相干效应构成了 SAR 干涉测量及其众多应用的基础。

然而，在我们后续关于分类和变化检测的讨论中，我们将主要关注 SAR 强度（而非幅度）图像，其中散斑确实是一个麻烦。在数据可用于专题制图或变化检测等严格任务之前，需要进行进一步处理。在本节中，我们首先考察原始（单视）极化 SAR 图像中散斑的统计特性。然后，我们考虑平均或所谓*多视*处理的效果，并引入多视极化图像的协方差矩阵形式。最后，我们描述两种自适应滤波程序，以进一步减少数据中的散斑。

### 5.4.1 散斑统计

Goodman (1984) 对粗糙表面反射的相干和部分相干辐射中类似噪声的散斑模式的统计分布进行了权威性论述。我们在此背景下讨论散斑统计，即 SAR 图像中测量的辐射幅度和强度。

对于单极化发射和接收，例如水平-水平（hh），根据公式 (1.3)，后向散射幅度信号为：

$$E_h^b = s_{hh} E_h^i. \tag{5.19}$$

散射幅度 $s_{hh}$ 的作用是引入入射信号 $E_h^i$ 的幅度和相位变化，这反映了反射区域的（生物）物理特性。所涉及的区域由地面分辨率决定。例如，对于 TerraSAR-X 在所谓的*聚束*采集模式下，像素尺寸可能小至 1 m$^2$。另一方面，发射的 9.65-GHz X 波段信号的波长仅为 31 mm。因此，即使反射表面的特性是均匀的，成像像素内波长尺度上的随机不规则性也会像大量增量散射体一样作用，导致小散射幅度的随机叠加。这些散射体反过来相干地组合形成后向散射信号，并导致散斑。这种效应的一个简单模型是将公式 (5.19) 写成如下形式：

$$E_h^b = \frac{E}{\sqrt{n}} \sum_{k=1}^n e^{i\phi_k}. \tag{5.20}$$

这里我们假设增量散射体的唯一作用是在整体散射信号幅度 $E$ 中引入局部随机相移 $\phi_k$，$k = 1 \dots n$。

我们现在证明幅度 $E_h^b$ 具有公式 (2.50) 所示的复正态分布。首先，注意相移可以认为是均匀分布在区间 $[-\pi, \pi]$ 上，因此我们有：

$$|E_h^b|^2 = \frac{|E|^2}{n} \sum_k \sum_\ell e^{i(\phi_k - \phi_\ell)} = \frac{|E|^2}{n} \sum_k e^{i(\phi_k - \phi_k)} = |E|^2.$$

如果我们忽略 $E$ 的相位*（这是整个像素区域的特征），那么我们可以将公式 (5.20) 的实部和虚部表示为：

$$\text{Re}(E_h^b) = \frac{E}{\sqrt{n}} \sum_k \cos \phi_k = \frac{E}{\sqrt{n}} X$$
$$\text{Im}(E_h^b) = \frac{E}{\sqrt{n}} \sum_k \sin \phi_k = \frac{E}{\sqrt{n}} Y,$$

其中 $X = \sum_k \cos \phi_k$，$Y = \sum_k \sin \phi_k$。现在后向散射信号的强度可以写为：

$$|E_h^b|^2 = [\text{Re}(E_h^b)]^2 + [\text{Im}(E_h^b)]^2 = E^2 \frac{1}{n} (X^2 + Y^2). \tag{5.21}$$

我们可以将 $X$ 和 $Y$ 视为随机变量。由于贡献给 $X$ 和 $Y$ 的正弦和余弦函数关于零对称分布，因此均值为零：$\langle X \rangle = \langle Y \rangle = 0$。此外，

$$\text{var}(X) = \langle X^2 \rangle - \langle X \rangle^2$$
$$= \sum_k \sum_\ell \langle \cos \phi_k \cos \phi_\ell \rangle$$
$$= \sum_k \langle \cos^2 \phi_k \rangle = \sum_{k=1}^n \langle \frac{1}{2} (\cos 2\phi_k + 1) \rangle = \frac{n}{2},$$

$\text{var}(Y)$ 的结果相同。此外，$X$ 和 $Y$ 不相关：

$$\text{cov}(X, Y) = \langle XY \rangle - \langle X \rangle \langle Y \rangle$$
$$= \sum_k \sum_\ell \langle \cos \phi_k \sin \phi_\ell \rangle = 0.$$

*或者简单地将其设为零。

$X$ 和 $Y$ 都是大量同分布随机变量（$\cos \phi_k$ 和 $\sin \phi_k$）的叠加，因此上述结果，结合中心极限定理 2.3，意味着 $X$ 和 $Y$ 独立且服从均值为零、方差为 $\sigma^2 = n/2$ 的正态分布。因此，$X$ 和 $Y$ 的联合概率密度为：

$$p(x, y) = \frac{1}{2\pi(n/2)} \exp \left( -\frac{1}{2(n/2)}(x^2 + y^2) \right).$$

令 $z = x + \mathbf{i}y$，这可以写成如下形式：

$$p(z) = \frac{1}{\pi n} \exp \left( -z^* \left( \frac{1}{n} \right) z \right). \quad (5.22)$$

与公式 (2.50) 比较表明，复随机变量 $Z = X + \mathbf{i}Y$，因此后向散射幅度

$$E_h^b = \frac{E}{\sqrt{n}}(X + \mathbf{i}Y) = \frac{E}{\sqrt{n}}Z,$$

具有如前所述的复正态分布。

如前所述，幅度信号很有趣，例如用于干涉测量，但平方幅度 $|E_h^b|^2$ 呢？这是 SAR 强度图像中实际测量的量，也是我们在分类和变化检测应用中关注的量。根据定理 2.6，标准化随机变量 $X$ 和 $Y$ 的平方和 $U$，

$$U = \frac{X^2}{n/2} + \frac{Y^2}{n/2} = \frac{2}{n}(X^2 + Y^2),$$

服从自由度为 2 的卡方分布，即根据公式 (2.38)，

$$p(u) = p_{\chi^2;2}(u) = \frac{1}{2}e^{-u/2}.$$

但这恰好也是参数为 $\beta = 1/2$ 的指数概率密度，即公式 (2.37)。结合公式 (5.21)，后向散射信号强度为：

$$|E_h^b|^2 = E^2 U / 2. \quad (5.23)$$

从发射和接收的极化信号强度（见公式 (1.3)）导出的雷达散射截面 $|s_{hh}|^2$ 的测量值当然也具有相同的指数分布。换句话说，如果随机变量 $G$ 代表测量的强度，而 $x = |s_{hh}|^2$ 是底层信号，那么

$$G \sim xU/2.$$

现在，定理 2.1（练习 9(a)）的一个简单应用表明，$G$ 具有参数为 $\beta = x$ 的指数概率密度：

$$p(g) = \frac{1}{x}e^{-g/x}.$$

由于 var(G) = ⟨G⟩ = x，我们也可以将公式写为

$$p(g) = \frac{1}{\langle G \rangle} e^{-g/\langle G \rangle}. \tag{5.24}$$

因此，散斑表现为一种*指数分布*的“噪声”，其均值和方差等于底层信号强度。

### 5.4.2 多视数据

多视处理本质上对应于对邻近像素进行平均，目的是减少散斑并压缩数据。实际上，这种平均通常不在空间域进行，而是在接收信号的距离/方位压缩过程中在频域进行。*散斑抑制可以这样理解：我们上面已经证明，表示物理量（如 $|s_{hh}|^2$）测量的随机变量 $G$ 服从参数为 $\beta = \langle G \rangle$ 的指数分布。如果将这些测量值在 $m$ 个视数上求和，得到 $\sum_{i=1}^m G_i$，那么根据定理 2.5，只要 $G_i$ 相互独立，这些和将服从伽马分布，其参数为 $\beta = \langle G \rangle$ 和 $\alpha = m$。伽马分布的均值为 $\alpha\beta = m\langle G \rangle$，方差为 $\alpha\beta^2 = m\langle G \rangle^2$。让我们用随机变量 $\overline{G}$ 表示视平均后的图像，

$$\overline{G} = \frac{1}{m} \sum_{i=1}^m G_i. \tag{5.25}$$

那么

$$\langle \overline{G} \rangle = \frac{1}{m} \cdot m\langle G \rangle = \langle G \rangle$$

以及

$$\text{var}(\overline{G}) = \text{var}\left(\frac{1}{m} \sum_{i=1}^m G_i\right) = \frac{1}{m^2} \cdot m\langle G \rangle^2 = \frac{\langle G \rangle^2}{m} = \frac{\langle \overline{G} \rangle^2}{m}.$$

因此，我们看到*视平均图像的方差与视数成反比下降*。

在实际的 SAR 图像中，对视平均有贡献的邻近像素强度在某种程度上是相关的。为此，定义了一个*等效视数*（ENL），其定义受上述方程启发，即通过求解 $m$ 得到：

$$\text{ENL} = m = \frac{\langle \overline{G} \rangle^2}{\text{var}(\overline{G})}. \tag{5.26}$$

*视平均是以空间分辨率为代价的。关于 SAR 图像形成的精彩解释，请参见 Richards (2009)，附录 D。

等效视数可以通过公式 5.26 来确定，方法是在图像的均匀区域估计 $\langle \overline{G} \rangle^2$ 和 $\text{var}(\overline{G})$，在这些区域，散斑对图像统计的贡献预计占主导地位，并且它等效于每个像素平均的*独立*测量次数。对于极化数据，可以简单地对每个波段的值进行平均，但请参见练习 10 以及 Anfinsen 等人 (2009a) 的工作，他们描述了专门针对极化 SAR 图像调整的多变量等效视数估计器。他们其中一种方法的 Python 脚本 `enlml.py` 在附录 C 中有文档说明，其使用示例如下。现在让我们更详细地研究多变量极化测量的情况。

在全散射矩阵 $\boldsymbol{S}$（公式 (1.3)）中，假设互易性（$s_{hv} = s_{vh}$），每个像素的极化信息可以表示为一个三元复数向量

$$\boldsymbol{s} = \begin{pmatrix} s_{hh} \ \sqrt{2} s_{hv} \ s_{vv} \end{pmatrix}, \tag{5.27}$$

其中 $\sqrt{2}$ 确保总强度（接收信号功率）一致。总强度被称为*跨度*，

$$\text{span} = \boldsymbol{s}^\dagger \boldsymbol{s} = |s_{hh}|^2 + 2|s_{hv}|^2 + |s_{vv}|^2, \tag{5.28}$$

相应的灰度图像称为*跨度图像*。

极化信号的另一种表示是*复协方差矩阵* $\boldsymbol{c}$，通过取 $\boldsymbol{s}$（公式 5.27）与其自身的复外积得到：

$$\boldsymbol{c} = \boldsymbol{s} \boldsymbol{s}^\dagger = \begin{pmatrix} |s_{hh}|^2 & \sqrt{2} s_{hh} s_{hv}^* & s_{hh} s_{vv}^* \ \sqrt{2} s_{hv} s_{hh}^* & 2|s_{hv}|^2 & \sqrt{2} s_{hv} s_{vv}^* \ s_{vv} s_{hh}^* & \sqrt{2} s_{vv} s_{hv}^* & |s_{vv}|^2 \end{pmatrix}. \tag{5.29}$$

$\boldsymbol{c}$ 的对角线元素是实数，其中 $\text{span} = \text{tr}(\boldsymbol{c})$，而非对角线元素是复数。协方差矩阵表示包含了极化信号中的所有信息。它也可以在视数上进行平均，得到

$$\bar{\boldsymbol{c}} = \frac{1}{m} \sum_{\nu=1}^m \boldsymbol{s}(\nu) \boldsymbol{s}(\nu)^\dagger = \langle \boldsymbol{s} \boldsymbol{s}^\dagger \rangle$$
$$= \begin{pmatrix} \langle |s_{hh}|^2 \rangle & \sqrt{2} \langle s_{hh} s_{hv}^* \rangle & \langle s_{hh} s_{vv}^* \rangle \ \sqrt{2} \langle s_{hv} s_{hh}^* \rangle & \langle 2|s_{hv}|^2 \rangle & \sqrt{2} \langle s_{hv} s_{vv}^* \rangle \ \langle s_{vv} s_{hh}^* \rangle & \sqrt{2} \langle s_{vv} s_{hv}^* \rangle & \langle |s_{vv}|^2 \rangle \end{pmatrix}. \tag{5.30}$$

重写上面的第一个方程，

$$m \bar{\boldsymbol{c}} = \sum_{\nu=1}^m \boldsymbol{s}(\nu) \boldsymbol{s}(\nu)^\dagger. \tag{5.31}$$

可以看出，这是一个复样本矩阵的实现，类似于公式 (2.61)。根据定理 2.11，如果向量 $s(\nu)$ 相互独立且来自复多元正态分布，那么 $m\bar{c}$ 将服从自由度为 $m$、协方差矩阵为 $c$ 的 $3 \times 3$ 复 Wishart 分布。正如我们在一维情况（公式 (5.22)）中看到的那样，这在理想情况下是成立的；另见 Oliver 和 Quegan (2004) 第 11 章。然而，如前所述，$s(\nu)$ 通常是相关的。为了解决这个问题，复 Wishart 分布通常用等效视数（ENL）（而不是 $m$）作为自由度进行参数化。$m\bar{c}$ 的复 Wishart 分布将在第 7 章和第 9 章中用于极化 SAR 分类和变化检测。

一种等效且通常更优的表示是基于 Pauli 分解，

$$k = \frac{1}{\sqrt{2}} \begin{pmatrix} s_{hh} + s_{vv} \ s_{hh} - s_{vv} \ 2s_{hv} \end{pmatrix} = \begin{pmatrix} k_1 \ k_2 \ k_3 \end{pmatrix}$$

相应的视平均极化矩阵形式为

$$\bar{t} = \langle k k^\dagger \rangle = \begin{pmatrix} \langle |k_1|^2 \rangle & \langle k_1 k_2^* \rangle & \langle k_1 k_3^* \rangle \ \langle k_2 k_1^* \rangle & \langle |k_2|^2 \rangle & \langle k_2 k_3^* \rangle \ \langle k_3 k_1^* \rangle & \langle k_3 k_2^* \rangle & \langle |k_3|^2 \rangle \end{pmatrix} .$$

有时更倾向于这种表示，因为相应的反射强度可以（大致）解释为单次散射（$|s_{hh} + s_{vv}|^2$），例如来自农田或草地；二次散射（$|s_{hh} - s_{vv}|^2$）来自建筑物和人造结构；以及体散射（$|s_{hv}|^2$）来自森林冠层。

以下演示中使用的 RADARSAT-2 图像包含 9 个波段，即公式 (5.30) 中对角线上的三个元素以及对角线上方三个元素的实部和虚部。*它采用 Pauli 表示，因此矩阵元素据此解释。该图像如图 5.15 所示，是在 Jupyter notebook 中使用以下命令生成的：

```
run scripts/dispms -f imagery/RS2_20090829.tif \n                  -p [6,9,1]
```

该图像的等效视数可以用前述的多变量方法（Anfinsen 等人，2009a）来估计，该方法在 Python 脚本 enlml.py 中实现；参见附录 C。我们在此选择图 5.15 中部右侧的一个空间子集，覆盖一个森林区域，该区域的散斑统计特性发育良好：

```
run scripts/enlml -d [500,400,300,300] \n                  imagery/RS2_20090829.tif
```

> *由于 RADARSAT-2 图像相当大，本章配套 Jupyter notebook 中的相应示例使用了一个较小的、覆盖法兰克福机场的双极化 Sentinel-1 图像。

### 5.4.3 斑点滤波

让我们用随机变量 $G$（为方便起见，省略上划线）来表示一个 $m$ 视平均的 SAR 标量强度图像，其均值为 $\langle G \rangle = x$，其中 $x$ 仍然是底层信号。方差与 $m$ 成反比下降，因此 $\text{var}(G) = x^2/m$。由于 $G$ 服从伽马分布，其参数 $\alpha$ 和 $\beta$ 满足

$$\alpha\beta = x, \quad \alpha\beta^2 = x^2/m,$$

由此可得 $\alpha = m$ 和 $\beta = x/m$。因此，对于给定的 $x$ 值，$G$ 的密度函数为（参见公式 (2.33)）

$$p(g \mid x) = \frac{1}{(x/m)^m \Gamma(m)} g^{m-1} e^{-gm/x}. \tag{5.34}$$

令 $G = xV$。那么，再次应用定理 2.1（练习 9(b)），可得 $V$ 的密度为

$$p(v) = \frac{m^m}{\Gamma(m)} v^{m-1} e^{-vm}. \tag{5.35}$$

因此，根据观测到的像素强度 $g$（$G$ 的实现值），我们可以写成

$$g = xv, \tag{5.36}$$

其中 $v$ 是一个伽马分布随机变量 $V$ 的实现值，其密度由公式 (5.35) 给出，均值为 1，方差为 $1/m$。

由于斑点具有这种特殊的*乘性噪声*特性，我们在第 4 章中遇到的传统平滑滤波器并不特别适合用于辅助 SAR 图像解译。此外，由于我们将特别关注极化应用，因此更倾向于选择一种不仅能正确处理像素统计特性，还能保持极化特性的滤波算法。下文将详细解释两种试图满足这些要求的斑点滤波器，并提供实现它们的 Python 脚本。

#### 5.4.3.1 最小均方误差 (MMSE) 滤波器

Lee 等人 (1999) 提出了一种自适应 SAR 斑点滤波器，分两步执行：

1.  仅使用 span 图像，根据公式 (5.28)，在大小为 $n \times n$ 的局部窗口上计算整个图像的滤波权重，其中通常 $n = 7$。所使用的滤波器是一种自适应滤波器，它考虑了局部斑点统计特性。其推导如下。
2.  然后，将滤波权重统一且分别地应用于视平均协方差矩阵的元素，即公式 (5.30)。通过确保协方差矩阵的所有元素都经过相同程度的滤波，从而保持了极化特性。

步骤 1 中的斑点滤波器假设存在线性关系，计算窗口中心信号 $x$ 的滤波像素强度估计值 $\hat{x}$：

$$\hat{x} = a\bar{g} + bg, \tag{5.37}$$

其中 $\bar{g}$ 是窗口内（局部）观测到的像素强度的均值。局部均值 $\bar{g}$ 作为无斑点噪声情况下信号的初始估计。在公式 (5.37) 中，通过选择参数 $a$ 和 $b$ 以及观测到的像素强度 $g$，对该估计值进行自适应校正，以估计窗口中心的实际信号 $x$。选择滤波器参数以最小化均方误差

$$E = \langle(\hat{x} - x)^2\rangle = \langle(a\bar{g} + bg - x)^2\rangle,$$

其中 $\langle \cdot \rangle$ 指局部窗口内的平均值。因此

$$\bar{g} = \langle g \rangle \approx \langle x \rangle.$$

为了获得参数，我们将 E 的偏导数设为零：

$$\frac{\partial E}{\partial a} = \langle 2\bar{g}(a\bar{g} + bg - x)\rangle = 0$$
$$\frac{\partial E}{\partial b} = \langle 2g(a\bar{g} + bg - x)\rangle = 0. \tag{5.38}$$

公式 (5.38) 中的第一个方程等价于

$$a\bar{g} + b\bar{g} - \bar{g} = 0,$$

这意味着

$$a = 1 - b. \tag{5.39}$$

将其代入公式 (5.38) 的第二个方程以消去 $a$，我们得到

$$\langle g(x - \bar{g})\rangle + \langle b(\bar{g} - g)g\rangle = 0. \tag{5.40}$$

根据公式 (5.36)，左边第一项可以写成

$$\langle g(x - \bar{g}) \rangle = \langle xv(x - \bar{g}) \rangle = \langle v \rangle \langle x(x - \bar{g}) \rangle,$$

假设斑点噪声 $v$ 和信号强度 $x$ 在统计上是独立的。但 $\langle v \rangle = 1$，因此

$$\langle g(x - \bar{g}) \rangle = \langle x(x - \bar{g}) \rangle.$$

由于 $\langle \bar{g}(x - \bar{g}) \rangle = \bar{g} \langle (x - \bar{g}) \rangle = 0$，这可以改写为

$$\langle g(x - \bar{g}) \rangle = \langle x(x - \bar{g}) - \bar{g}(x - \bar{g}) \rangle = \langle (x - \bar{g})^2 \rangle$$
$$= \langle (x - \bar{x})^2 \rangle = \text{var}(x).$$

类似地，我们可以将公式 (5.40) 中的第二项写为

$$\langle b(\bar{g} - g)g \rangle = -b \langle (g - \bar{g})^2 \rangle = -b \text{var}(g)$$

并且我们得到

$$b = \frac{\text{var}(x)}{\text{var}(g)}. \tag{5.41}$$

结合公式 (5.37)、(5.39) 和 (5.41)，我们最终得到自适应滤波器

$$\hat{x} = \bar{g} + \frac{\text{var}(x)}{\text{var}(g)}(g - \bar{g}). \tag{5.42}$$

在图像中信号方差 $\text{var}(x)$ 相对于总方差较小的区域（均匀区域），即 $\hat{x} \approx \bar{g}$，像素强度被窗口平均值替代。另一方面，当真实信号强度变化剧烈时，$\text{var}(x) \approx \text{var}(g)$，则 $\hat{x} \approx g$，根本不进行滤波。

虽然公式 (5.42) 中窗口内的总方差 $\text{var}(g)$ 可以立即确定，但信号方差 $\text{var}(x)$ 并非直接可用。然而，我们可以再次利用 $x$ 和 $v$ 的统计独立性，并结合公式 (5.36) 写出

$$\langle g^2 \rangle = \langle x^2 \rangle \langle v^2 \rangle.$$

等价地，

$$\text{var}(g) + \langle g \rangle^2 = (\text{var}(x) + \langle x \rangle^2)(\text{var}(v) + \langle v \rangle^2).$$

求解 $\text{var}(x)$ 并使用 $\langle x \rangle = \langle g \rangle = \bar{g}$、$\text{var}(v) = 1/m$ 和 $\langle v \rangle = 1$，我们得到

$$\text{var}(x) = \frac{\text{var}(g) - (1/m)\bar{g}^2}{1 + 1/m}. \tag{5.43}$$

附录 C 记录了实现极化 SAR 图像 MMSE 自适应滤波器的 Python 脚本 `mmse_filter.py`，其中包含一个方向敏感的平均窗口；参见 Lee 等人 (1999)。图 5.18 展示了其应用于四极化、多视 RADARSAT-2 数据的一个示例：

```
run scripts/mmse_filter imagery/RS2_20090829.tif 12.5

========================
        MMSE_FILTER
========================
Mon Mar  5 09:54:26 2018
infile:  imagery/RS2_20090829.tif
number of looks: 12.5
Determining filter weights from span image
row:
  50  100  ...  950  done
Filtering covariance matrix elements
band: 1
band: 2
...
band: 9
result written to: imagery/RS2_20090829_mmse.tif
elapsed time: 464.533332109

run scripts/dispms -f imagery/RS2_20090829_mmse.tif -p [6,9,1] -d [200,200,400,400] -F imagery/RS2_20090829.tif -P [6,9,1] -D [200,200,400,400]
```

请注意，上述列表第一个命令中的最后一个输入参数是 ENL，我们之前已确定为 12.5。高度的

#### 5.4.3.2 Gamma MAP 滤波器

Oliver 和 Quegan (2004) 讨论了 MMSE 滤波器的迭代版本以及其他考虑了信号 $x$ 明确统计模型的去斑算法。其中最简单的一种，被称为 *gamma 最大后验概率* (gamma MAP) 去斑，可以从贝叶斯定理（定理 2.14）推导出来。给定强度测量值 $g$，$x$ 的*后验*条件概率为（见公式 (2.70)），

$$\Pr(x \mid g) = \frac{p(g \mid x)\Pr(x)}{p(g)}, \qquad (5.44)$$

其中 $p(g \mid x)$ 由公式 (5.34) 给出，$\Pr(x)$ 是 $x$ 的先验概率，$p(g)$ 是 $g$ 的总概率密度。这种表述允许我们在有可用信息时，纳入信号统计（或纹理）的先验知识。一个关于 $x$ 的经验统计模型由海浪后向散射的测量结果（Oliver and Quegan, 2004）提出，即

$$\Pr(x) \sim \left(\frac{\alpha}{\mu}\right)^{\alpha} \frac{x^{\alpha-1}}{\Gamma(\alpha)} e^{-\alpha x/\mu}. \qquad (5.45)$$

这正是 gamma 概率密度，其中 $\beta = \mu/\alpha$，因此均值为 $\alpha\beta = \mu$，方差为

$$\mathrm{var}(x) = \alpha\beta^2 = \mu^2/\alpha. \qquad (5.46)$$

参数 $\mu$ 和 $\alpha$ 可以按如下方式估计。通过在图像上滑动一个 $n \times n$ 的窗口，我们可以获得 $\bar{g} = \langle g \rangle$ 和 $\text{var}(g)$。那么估计值为

$$\hat{\mu} = \bar{g}, \tag{5.47}$$

并且，结合公式 (5.43) 和 (5.46)，

$$\hat{\alpha} = \frac{\hat{\mu}^2}{\text{var}(x)} = \frac{\bar{g}^2}{\text{var}(x)} = \frac{1 + 1/m}{\text{var}(g)/\bar{g}^2 - 1/m}. \tag{5.48}$$

现在，结合公式 (5.34)、(5.44) 和 (5.45)*，给定测量值 $g$ 的 $x$ 后验概率为

$$\text{Pr}(x \mid g) \sim \frac{1}{(x/m)^m \Gamma(m)} g^{m-1} e^{-gm/x} \left(\frac{\alpha}{\mu}\right)^{\alpha} \frac{x^{\alpha-1}}{\Gamma(\alpha)} e^{-\alpha x/\mu} =: L \tag{5.49}$$

取对数，

$$\log L = m \log m - m \log x + (m - 1) \log g - \log \Gamma(m) - mg/x + \alpha \log \alpha - \alpha \log \mu + (\alpha - 1) \log x - \log \Gamma(\alpha) - \alpha x/\mu.$$

我们通过最大化 $\log L$ 关于 $x$ 的值，得到给定观测像素强度 $g$ 的最大*后验概率* (MAP) 值：

$$\frac{d}{dx} \log L = -m/x + mg/x^2 + (\alpha - 1)/x - \alpha/\mu = 0.$$

这导致了一个关于最可能信号强度 $x$ 的二次方程，

$$\frac{\alpha}{\mu} x^2 + (m + 1 - \alpha)x - mg = 0, \tag{5.50}$$

其中参数 $\mu$ 和 $\alpha$ 通过公式 (5.47) 和 (5.48) 进行局部估计。注意，从公式 (5.48) 可知，在均匀区域，其中 $m \approx \bar{g}^2/\text{var}(g)$，$\hat{\alpha} \to \infty$。在这种情况下，从公式 (5.50) 可得 $x \approx \hat{\mu} = \bar{g}$，与 MMSE 算法相同。†

Gamma MAP 滤波器不适用于公式 (5.30) 中的复数非对角矩阵元素，因为它们的*先验*统计特性尚未被充分理解。附录 C 提供了用于对角项 gamma MAP 滤波的 Python 例程 `gamma_filter.py` 的文档。图 5.19 展示了一个示例：

> *并且忽略了不依赖于 $x$ 的总概率 $p(g)$。
†如果将信号强度 $x$ 从公式 (5.49) 中积分掉，可以得到在斑点和纹理同时存在时测量强度的概率密度函数 $p(g)$，即所谓的 $K$-分布；参见 Oliver and Quegan (2004)，第 5 章。

```
run scripts/gamma_filter imagery/RS2_20090829.tif 12.5

========================
    GAMMA MAP FILTER
========================
Mon Mar  5 10:19:01 2018
infile:  imagery/RS2_20090829.tif
equivalent number of looks: 12.500000
Attempting parallel computation ...
available engines: [0, 1]
filtering 3 diagonal matrix element bands ...
result written to: imagery/RS2_20090829_gamma.tif
elapsed time: 287.622186899

run scripts/dispsm -f imagery/RS2_20090829_mmse.tif \
                   -p [6,9,1] -d [200,200,400,400] \
                   -F imagery/RS2_20090829_gamma.tif \
                   -P [2,3,1] -D [200,200,400,400]
```

正如输出所示，`gamma_filter.py` 脚本可以利用 Jupyter notebook 的并行处理能力，并行运行多个所谓的 *IPython 引擎*。在这种情况下，由于所使用的计算机只有两个可用核心，因此只启动了两个引擎。详情请参见附录 C。图 5.19 中的图像比较表明，gamma MAP 滤波器在保留细节方面比 MMSE 滤波器更为成功。

#### 5.4.3.3 时间滤波

MMSE 和 gamma MAP 滤波器当然是*空间*滤波器。如果在一段时间内方便地获得了一系列 SAR 图像，并且在此期间相关变化被认为可以忽略不计，那么可以简单地对它们进行平均以减少斑点的影响。正如我们在多视平均的讨论中所看到的，我们期望时间平均图像的方差也与序列中图像数量的倒数成比例下降。

可以通过 GEE 轻松获取一系列 Sentinel-1 SAR 图像，并用于说明时间斑点滤波。下面我们选择德国于利希附近的一个区域，时间间隔为 2017 年 5 月：

```python
import ee, math
ee.Initialize()

# convert from decibels to linear scale
def linearize(current):
    return current.multiply(
        ee.Image.constant(math.log(10.0)/10.0)).exp()

# collect a time series
rect = ee.Geometry.Rectangle([6.31,50.83,6.58,50.95]);
collection = ee.ImageCollection('COPERNICUS/S1_GRD') \
            .filterBounds(rect) \
            .filterDate(ee.Date('2017-05-01'),ee.Date('2017-06-01')) \
            .filter(ee.Filter.eq('resolution_meters', 10)) \
            .filter(ee.Filter.eq('orbitProperties_pass', 'ASCENDING')) \
            .map(linearize)
# series length
count = collection.toList(100).length()
print('series length: %i'%count.getInfo())
# temporally filtered image band
filtered = collection.mean().select(0).clip(rect)
# unfiltered image band for comparison
unfiltered = ee.Image(collection.first()).select(0) \
            .clip(rect)

# export to Google Drive
outimage = ee.Image.cat(unfiltered,filtered)
gdexport = ee.batch.Export.image.toDrive(outimage,
    description='driveExportTask',
    folder = 'EarthEngineImages',
    fileNamePrefix='temporalfiltered',scale=10)
gdexport.start()
```

导出的结果可以从 Google Drive 下载，然后上传到 imagery 目录，以便在 Jupyter notebook 中使用 dispms.py 进行显示；参见图 5.20。当然，在所选滤波时间间隔内发生变化的特征在最终结果中会丢失或失真。这可以通过顺序变化检测程序来纠正，我们将在第 9 章中看到。

## 5.5 地形校正

卫星图像是三维地球表面的二维表示。包含第三维——高程——对于地形建模和精确的地理配准是必需的。

### 5.5.1 旋转、缩放和平移

三维空间坐标的变换，如果只涉及旋转、缩放和平移，可以方便地用一个 $4 \times 4$ 的变换矩阵 $\boldsymbol{A}$ 来表示，

$$\boldsymbol{v}^* = \boldsymbol{A}\boldsymbol{v},$$

其中 $\boldsymbol{v}$ 是包含原始坐标的列向量

$$\boldsymbol{v} = (X, Y, Z, 1)^\top$$

而 $\boldsymbol{v}^*$ 包含变换后的坐标

$$\boldsymbol{v}^* = (X^*, Y^*, Z^*, 1)^\top.$$

例如，平移

$$\begin{aligned} X^* &= X + X_0 \\ Y^* &= Y + Y_0 \\ Z^* &= Z + Z_0 \end{aligned}$$

对应于变换矩阵

$$\boldsymbol{T} = \begin{pmatrix} 1 & 0 & 0 & X_0 \\ 0 & 1 & 0 & Y_0 \\ 0 & 0 & 1 & Z_0 \\ 0 & 0 & 0 & 1 \end{pmatrix},$$

均匀缩放 50% 对应于

$$\boldsymbol{S} = \begin{pmatrix} 1/2 & 0 & 0 & 0 \\ 0 & 1/2 & 0 & 0 \\ 0 & 0 & 1/2 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix},$$

而绕 Z 轴的简单旋转 $\theta$ 对应于

$$\boldsymbol{R}_\theta = \begin{pmatrix} \cos\theta & -\sin\theta & 0 & 0 \\ \sin\theta & \cos\theta & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix},$$

### 5.5.2 成像变换

成像（或透视）变换将三维点投影到平面上。它用于描述相机图像的形成过程，并且与RST变换不同，它是非线性的，因为它涉及坐标值的除法运算。

在图5.21中，展示了一个相机坐标系 $(x, y, z)$，它与描述待成像地形的*世界坐标系* $(X, Y, Z)$ 对齐。相机的焦距为 $\lambda$。根据简单的几何原理（相似三角形），我们可以得到图像平面坐标关于世界坐标的表达式：

$$x = \frac{\lambda X}{\lambda - Z}$$
$$y = \frac{\lambda Y}{\lambda - Z}. \tag{5.53}$$

求解世界坐标 $X$ 和 $Y$：

$$X = \frac{x}{\lambda}(\lambda - Z)$$
$$Y = \frac{y}{\lambda}(\lambda - Z). \tag{5.54}$$

因此，为了从图像坐标 $(x, y)$ 中提取地球表面某点的地理坐标 $(X, Y)$，我们需要知道高程 $Z$。通过这种方式对高程进行校正，就构成了*正射校正*过程，其结果是一幅没有透视畸变的图像——每个点看起来都像是从正上方观察到的。

### 5.5.3 相机模型与有理函数模型近似

方程 (5.54) 非常简单，因为它们假设世界坐标和图像坐标重合。但要应用它们，首先必须将世界坐标系转换到卫星坐标系。这可以通过上面介绍的旋转和平移变换以直接的方式完成。然而，这需要精确了解图像获取时卫星成像系统的高度、姿态和详细特性（或者更准确地说，是在获取*期间*，因为获取过程从来不是瞬时的）。由此产生的、关联图像坐标和世界坐标的非线性方程，被称为*共线方程*，构成了该特定图像的*相机模型*。

直接使用相机模型进行图像处理很复杂，因为它需要关于传感器系统及其轨道的极其精确、有时是专有的信息。如果图像提供商在提供图像的同时还提供所谓的*有理函数模型*，则存在一种替代方案。有理函数模型用多项式的比值来近似每次获取的相机模型；例如，参见 Tao 和 Hu (2001)。有理函数模型的形式为

$$r' = f(X', Y', Z') = \frac{a(X', Y', Z')}{b(X', Y', Z')}$$
$$c' = g(X', Y', Z') = \frac{c(X', Y', Z')}{d(X', Y', Z')}, \tag{5.55}$$

其中 $c'$ 和 $r'$ 是图像平面中相对于原点 $(c_0, r_0)$ 并分别按因子 $c_s$ 和 $r_s$ 缩放后的列和行（x,y）坐标，即

$$c' = \frac{c - c_0}{c_s}, \quad r' = \frac{r - r_0}{r_s}.$$

类似地，$X'$, $Y'$, 和 $Z'$ 是相对的、缩放后的世界坐标：

$$X' = \frac{X - X_0}{X_s}, \quad Y' = \frac{Y - Y_0}{Y_s}, \quad Z' = \frac{Z - Z_0}{Z_s}.$$

方程 (5.55) 中的多项式 $a$, $b$, $c$, 和 $d$ 通常是关于世界坐标的三阶多项式，例如，

$$a(X, Y, Z) = a_0 + a_1X + a_2Y + a_3Z + a_4XY + a_5XZ + a_6YZ + a_7X^2 + a_8Y^2 + a_9Z^2 + a_{10}XYZ + a_{11}X^3 + a_{12}XY^2 + a_{13}XZ^2 + a_{14}X^2Y + a_{15}Y^3 + a_{16}YZ^2 + a_{17}X^2Z + a_{18}Y^2Z + a_{19}Z^3.$$

使用多项式*比值*的优势在于，它们比简单多项式更不易受插值误差的影响。

对于给定的获取，提供商将使用最小二乘拟合程序，利用覆盖图像空间和世界空间的二维和三维点网格，将其有理函数模型拟合到其相机模型。有理函数模型能够极好地表示相机模型，并可作为其替代品。例如，Space Imaging Corp. 和 DigitalGlobe Inc. 都在其所谓的“正射就绪”高分辨率图像（IKONOS、QuickBird、WorldView-1平台）中提供有理函数模型。

为了说明有理函数模型数据的一个简单应用，考虑高分辨率图像中的一个垂直结构，例如烟囱或建筑物立面。假设我们确定该结构底部和顶部的图像坐标分别为 $(r_b, c_b)$ 和 $(r_t, c_t)$。那么，根据方程 (5.55)，

$$r'_b = f(X', Y', Z'_b)$$
$$c'_b = g(X', Y', Z'_b)$$
$$r'_t = f(X', Y', Z'_t)$$
$$c'_t = g(X', Y', Z'_t), \tag{5.56}$$

因为 $(X', Y')$ 坐标必须相同。这似乎构成了一个包含四个未知数 $X'$, $Y'$, $Z'_b$, 和 $Z'_t$ 的四个方程组，然而由于 $Z'_t$ 与 $Z'_b$ 非常接近，解是不稳定的。尽管如此，物体高度 $Z'_t - Z'_b$ 可以通过以下步骤获得：

1.  从图像中获取 $(r_b, c_b)$ 和 $(r_t, c_t)$，并转换为缩放值 $(r'_b, c'_b)$ 和 $(r'_t, c'_t)$。
2.  求解方程 (5.56) 的前两个方程，例如使用牛顿法（Press 等人，2002），在 $Z'_b$ 设置为场景平均高程（即 $Z_0/Z_s$，如果没有数字高程模型可用）或真实、适当缩放的高程的情况下，求解 $X'$ 和 $Y'$。
3.  对于从 $Z'_b$ 增加到某个远超预期高度的最大值的一系列 $Z'_t$ 值，根据方程 (5.56) 的后两个方程计算 $(r'_t, c'_t)$。选择使计算值与读入的 $(r_t, c_t)$ 值最接近的 $Z'_t$ 值。

总的来说，有理函数模型可以作为一种替代方案，为最终用户提供执行其自身摄影测量处理所需的信息。

### 5.5.4 立体成像与数字高程模型

方程 (5.53) 或 (5.54) 中缺失的高程信息 $Z$ 可以通过立体成像技术获得。图5.22描绘了两个相机从两个位置观察同一个世界点 $w$。透镜中心之间的距离 $B$ 是*基线*。目标是找到点 $w$ 的坐标，如果其图像点的坐标为 $(x_1, y_1)$ 和 $(x_2, y_2)$。我们假设相机是相同的，并且它们的图像坐标系完美对齐，仅原点位置不同。点 $w$ 的 $Z$ 坐标对于两个坐标系是相同的。

在图5.22中，第一个相机的坐标系显示为与世界坐标系重合。因此，根据方程 (5.54)，

$$X_1 = \frac{x_1}{\lambda}(\lambda - Z).$$

或者，如果将第二个相机移动到世界坐标系的原点，

$$X_2 = \frac{x_2}{\lambda}(\lambda - Z).$$

但是，从图中可以看出，

$$X_2 = X_1 + B,$$

其中 $B$ 是基线。根据以上三个方程，我们得到：

$$Z = \lambda - \frac{\lambda B}{x_2 - x_1}. \tag{5.57}$$

因此，如果点 $w$ 的图像坐标的位移，即 $x_2 - x_1$，可以被确定，那么 $Z$ 坐标就可以计算出来。接下来的任务是在同一场景的不同图像中找到两个对应点。这通常通过空间互相关技术来完成，并且与本章后面讨论的图像-图像配准问题密切相关。

### 5.5.5 坡度与坡向

地形建模，或称地形分析，涉及对数字高程模型提供的高程数据进行处理。具体而言，我们在此考虑生成*坡度图像*和*坡向图像*。坡度图像显示每个像素处地形的陡峭程度，而坡向图像则显示每个像素处景观法向量相对于正北方向的方向。

可以使用一个3×3像素的窗口来确定坡度和坡向，如下所述；参见图5.28。定义

Δx₁ = c − a  Δy₁ = a − g
Δx₂ = f − d  Δy₂ = b − h
Δx₃ = i − g  Δy₃ = c − i

以及

Δx = (Δx₁ + Δx₂ + Δx₃)/3
Δy = (Δy₁ + Δy₂ + Δy₃)/3。

那么，中心像素位置的坡度角（以弧度为单位）由（练习11）给出：

θₚ = tan⁻¹(√((Δx)² + (Δy)²) / (2 · GSD)), (5.58)

而从正北方向顺时针测量的坡向（以弧度为单位）为：

φₒ = tan⁻¹(Δx / Δy). (5.59)

GDAL工具（附录C）包含从DEM确定坡度/坡向的程序：

```
!gdaldem slope imagery/AST_DEM imagery/ASTslope.tif
0...10...20...30...40... ...90...100 - done.

!gdaldem aspect imagery/AST_DEM imagery/ASTaspect.tif
0...10...20...30...40... ...90...100 - done.

run scripts/dispms -f imagery/ASTslope.tif \n-F imagery/ASTaspect.tif
```

坡度和坡向图像如图5.29所示。

### 5.5.6 光照校正

地形建模可用于校正图像中局部太阳光照的影响。局部光照不仅取决于太阳的位置（高度角和方位角），还取决于被照亮地形的坡度和坡向。图5.30显示了相关角度。需要确定的量是局部太阳入射角 $\gamma_i$，它决定了局部辐照度。根据三角学，我们可以计算出以下关系：

$$\cos \gamma_i = \cos \theta_p \cos \theta_z + \sin \theta_p \sin \theta_z \cos(\phi_a - \phi_o).$$ (5.60)

图像分类和变化检测算法（下一章的主题）如果首先去除与实际表面反射率无关的可变图像属性，将取得更好的效果。对于朗伯表面，水平表面朝向传感器的反射辐射亮度 $L_H$（忽略所有大气效应）由公式(1.1)给出，我们将其写为简化形式：

$$L_H = E \cdot \cos \theta_z \cdot R.$$ (5.61)

对于粗糙地形中的表面，反射辐射亮度 $L_T$ 类似地为：

$$L_T = E \cdot \cos \gamma_i \cdot R,$$ (5.62)

从而得到标准的*余弦校正*，将观测到的辐射亮度 $L_T$ 与地形平坦情况下本应观测到的辐射亮度联系起来，即：

$$L_H = L_T \frac{\cos \theta_z}{\cos \gamma_i}.$$ (5.63)

朗伯假设通常是一个较差的近似，实际的反射率由*双向反射分布函数*（BRDF）控制，该函数描述了反射率对入射角、观测角以及波长的依赖关系（Beisl, 2001）。特别是对于粗糙地形所涉及的大范围入射角，余弦校正会高估或低估极端情况，并在校正后的图像中产生不希望出现的伪影。

Teillet等人（1982）提出的半经验余弦校正（C校正）方法，是考虑BRDF效应的一个较好方法示例。我们将公式（5.61）和（5.62）替换为：

$L_H = m \cdot \cos \theta_z + b, \quad L_T = m \cdot \cos \gamma_i + b.$

参数 $m$ 和 $b$ 可以通过对特定图像波段的观测辐亮度 $L_T$ 与 $\cos \gamma_i$ 进行线性回归来估计。回归应针对不同的土地覆盖类别分别进行，以考虑BRDF效应随土地覆盖的变化。然后，使用以下公式代替公式（5.63）：

$L_H = L_T \left( \frac{\cos \theta_z + b/m}{\cos \gamma_i + b/m} \right) \quad (5.64)$

作为校正公式。

![](img/906c77cfcabe075f5091d91461511e4a_234_0.png)

**图 5.30**
计算局部太阳入射角涉及的角度（改编自Riano等人（2003））：$\theta_z$ = 太阳天顶角，$\phi_a$ = 太阳方位角，$\theta_p$ = 坡度，$\phi_o$ = 坡向，$\gamma_i$ = 局部太阳入射角。

![](img/906c77cfcabe075f5091d91461511e4a_235_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_235_1.png)

**图 5.31** 左图：1984年7月17日获取的温哥华岛LANDSAT 5 TM图像的4、5、7波段RGB合成图。右图：同一区域的STRM（航天飞机雷达地形任务）数字高程数据，30米分辨率，2000年2月获取。

附录C给出了一个用于C校正近似进行光照校正的Python脚本`c_corr.py`，包括土地覆盖掩膜。作为该过程的一个示例，考虑图5.31所示的LANDSAT 5 TM图像及其相关的DEM。数据通过以下命令从GEE数据库获取：

```python
rect = ee.Geometry.Rectangle([-124.705,48.414,-123.799,49.026])
image = ee.Image('LANDSAT/LT05/C01/T1/LT05_048026_19840717') \
    .select('B1','B2','B3','B4','B5','B7') \
    .clip(rect)

dem = ee.Image('USGS/SRTMGL1_003').clip(rect)
```

并下载到`imagery`目录，以便在Jupyter笔记本中进行进一步处理。

该LANDSAT图像经过主成分变换，然后使用脚本`em.py`中编码的*期望最大化*（EM）聚类算法进行分类：*

> *我们在此需要提前说明。关于无监督分类的一般讨论以及EM算法的具体内容，请参见第8章。

![](img/906c77cfcabe075f5091d91461511e4a_236_0.png)

**图 5.32**

图5.31图像的无监督分类。三个类别分别对应水体（蓝色）、森林树冠（绿色）和砍伐后的森林（棕色）。

```
# perform PCA
run scripts/pca -d [100,500,1600,1600] \
    imagery/LS19840717.tif
PCs written to: myimagery/LS19840717_pca.tif

# classify on first 3 PCs only, assume 3 clusters
run scripts/em -p [1,2,3] -K 3 \
    imagery/LS19840717_pca.tif
classified image: myimagery/LS19840717_pca_em.tif
```

具有三个地表类别的聚类图像如图5.32所示。最后，在原始LANDSAT场景和相关DEM上运行C校正代码，使用-c标志指向分类图像，并使用场景元数据中的太阳方位角和高度角，分别为132.9度和54.9度：

```
run scripts/c_corr -d [100,500,1600,1600] \
  -c imagery/LS19840717_pca_em.tif \
  132.9 54.9 imagery/LS19840717.tif imagery/SRTM.tif
```

地形校正

215

![](img/906c77cfcabe075f5091d91461511e4a_237_0.png)

**图 5.33**

图5.31图像的局部太阳入射角余弦值 cos $\gamma_i$。

![](img/906c77cfcabe075f5091d91461511e4a_237_1.png)

![](img/906c77cfcabe075f5091d91461511e4a_237_2.png)

**图 5.34**

左图：图5.31图像的4波段空间子集，采用对数拉伸。右图：C校正后的图像。

```
Band: 1 Class: 1 Pixels: 317119 Correlation: 0.035653
Band: 1 Class: 2 Pixels: 1637855 Correlation: 0.400593
---correcting band 1, class 2
Band: 1 Class: 3 Pixels: 605026 Correlation: 0.150770
Band: 2 Class: 1 Pixels: 317119 Correlation: 0.016266
Band: 2 Class: 2 Pixels: 1637855 Correlation: 0.490472
---correcting band 2, class 2
Band: 2 Class: 3 Pixels: 605026 Correlation: 0.259226
---correcting band 2, class 3
...
...
Band: 6 Class: 1 Pixels: 317119 Correlation: -0.013994
Band: 6 Class: 2 Pixels: 1637855 Correlation: 0.367915
---correcting band 6, class 2
Band: 6 Class: 3 Pixels: 605026 Correlation: 0.187557

c-corrected image written to:
    imagery/LS19840717_corr.tif
```

从上述输出可以推断，对于每个图像波段，只有那些在类别内强度与cos γ_i之间具有足够高相关性（> 0.2）的像素才会被校正。其他像素保持不变。cos γ_i图像如图5.33所示。原始图像和C校正后的图像在图5.34中进行比较。总的来说，背向太阳的山坡在校正后变得更亮。

## 5.6 图像-图像配准

图像配准，无论是配准到另一幅图像还是地图，都是遥感数据处理中的一项基本任务。它对于地理参考、立体成像、精确变化检测以及任何类型的多时相图像分析都是必需的。过去，与手动配准相关的一项繁琐任务是设置连接点，或通常称为地面控制点（GCPs），因为通常需要手动输入。幸运的是，现在存在许多可靠的自动或半自动程序来定位连接点，Tondewad和Dale（2020）给出了很好的概述。通常，配准程序大致可分为四类（Reddy和Chatterji，1996）：

- 1. 直接使用像素强度值的算法，例如相关方法或最大化互信息的方法
- 2. 频域或小波域方法，例如使用快速傅里叶变换
- 3. 基于特征的方法，使用低级特征（如形状、边缘或角点）来推导连接点
- 4. 使用高级特征及其之间关系的算法（基于对象的方法）

我们将在此考虑频域和基于特征的算法示例，以说明其中涉及的一些原理。

### 5.6.1 频域配准

考虑两个 $c \times c$ 灰度图像 $g_1(i, j)$ 和 $g_2(i, j)$，其中 $g_2$ 相对于 $g_1$ 偏移了整数个像素：

$g_2(i, j) = g_1(i', j') = g_1(i - i_0, j - j_0)$。

进行傅里叶变换，我们得到：

$\hat{g}_2(k, \ell) = \frac{1}{c^2} \sum_{ij} g_1(i - i_0, j - j_0) e^{-i2\pi(ik+j\ell)/c}$，

或者通过变量替换为 $i'j'$，

$\hat{g}_2(k, \ell) = \frac{1}{c^2} \sum_{i'j'} g_1(i', j') e^{-i2\pi(i'k+j'\ell)/c} e^{-i2\pi(i_0k+j_0\ell)/c}$
$= \hat{g}_1(k, \ell) e^{-i2\pi(i_0k+j_0\ell)/c}$。

这就是我们在第3章中遇到的傅里叶平移性质；参见公式（3.11）。因此，我们可以写成：

$\hat{g}_2(k, \ell)\hat{g}_1^*(k, \ell) = |\hat{g}_1(k, \ell)|^2 e^{-i2\pi(i_0k+j_0\ell)/c}$，

其中 $\hat{g}_1^*$ 是 $\hat{g}_1$ 的复共轭，因此

$\frac{\hat{g}_2(k, \ell)\hat{g}_1^*(k, \ell)}{|\hat{g}_1(k, \ell)|^2} = e^{-i2\pi(i_0k+j_0\ell)/c}$。 (5.65)

公式（5.65）右侧的逆变换在坐标 $(i_0, j_0)$ 处呈现一个δ函数（尖峰）。因此，如果两个原本相同（或非常相似）的图像偏移了整数个像素，可以通过取它们的傅里叶变换、计算公式（5.65）左侧的比率（即所谓的互功率谱），然后对结果进行逆变换来找到偏移量。逆变换中最大值的位置给出了 $i_0$ 和 $j_0$ 的偏移值。下面是一个示例：

### 5.6.2 特征匹配

文献中已提出多种基于低层特征自动确定连接点的技术。特别是对于不同视角图像的尺度和旋转不变匹配，尺度不变特征变换（SIFT）（Lowe, 2004）是最知名的方法之一。这里我们概述Li等人（1995）提出的一种轮廓匹配流程。该方法在植被变化不占主导地位的双时相遥感影像中效果尤佳，当然也可以通过其他自动特征匹配方法或手动选择来增强。所需步骤如图5.37所示，并在下文描述。

第一步涉及对两幅图像应用高斯-拉普拉斯滤波器，方法如第5.2.2节所述。通过检查LoG滤波后图像的零交叉点确定轮廓后，轮廓强度被编码为像素强度。强度取为由Sobel滤波器确定的零交叉点处梯度幅值的比例，如图5.2所示。

在下一步中，通过追踪轮廓确定所有强度高于给定阈值的闭合轮廓。追踪过程中访问过的像素被置零，以免重复访问。典型结果如图5.38所示。

为了后续匹配，前一步找到的所有显著闭合轮廓都进行*链码编码*。任何曲线或轮廓都可以用整数序列$\{a_1, a_2 \dots a_i \dots\}$表示，其中$a_i \in \{0, 1, 2, 3, 4, 5, 6, 7\}$，具体取决于当前像素相对于曲线中前一个像素的相对位置。向东移动编码为0，向东北移动编码为1，依此类推。这种简单编码的缺点是某些轮廓会产生环绕现象。例如，方向为$-22.5^o$的直线具有链码$\{707070 \dots\}$。Li等人（1995）建议进行平滑操作：

$\{a_1 a_2 \dots a_n\} \rightarrow \{b_1 b_2 \dots b_n\}$，

其中$b_1 = a_1$且$b_i = q_i$。整数$q_i$满足$(q_i - a_i) \bmod 8 = 0$且$|q_i - b_{i-1}| \to \min$，$i = 2, 3 \dots n.$* 他们还建议对结果应用平滑滤波器$\{0.1, 0.2, 0.4, 0.2, 0.1\}$。经过这两个处理步骤后，可以通过将一个链码在另一个链码上“滑动”并确定其最大相关性来轻松比较两个链码。闭合轮廓进一步通过确定其前四个Hu矩$h_1 \dots h_4$（公式5.14）来表征。

> *这相当晦涩，因此这里举一个例子：对于环绕序列$\{707070 \dots\}$，我们有$a_1 = b_1 = 7$且$a_2 = 0$。因此，我们必须选择$q_2 = 8$，因为这满足$(q_2 - a_2) \bmod 8 = 0$且$|q_2 - b_1| = 1$。（对于其他选择$q_2 = 0, 16, 24 \dots$，差值$|q_2 - b_1|$更大。）继续相同的论证，得到新序列$\{787878 \dots\}$，没有环绕现象。

首先根据不变矩将一幅图像中的每个显著轮廓与第二幅图像中的轮廓进行匹配。这是通过设置允许差异的阈值来完成的，例如一个标准差。如果找到一个或多个匹配，则选择第二幅图像中与第一幅图像轮廓链码相关性最大的匹配轮廓作为连接点的最佳候选。如果最大相关性低于某个阈值（例如0.9），则拒绝该匹配。连接点坐标取为匹配轮廓对的重心（$\bar{x}_1, \bar{x}_2$）；参见公式（5.11）。

轮廓匹配过程不可避免地会产生一些错误的连接点，因此需要进一步的处理步骤。Li等人（1995）利用了刚性变换下距离保持不变的事实。设$\overline{A_1A_2}$表示图像中两点$A_1$和$A_2$之间的距离。对于图像1和2中的两组$m$个匹配轮廓中心$\{A_i \mid i = 1 \dots m\}$和$\{B_i \mid i = 1 \dots m\}$，计算比值

$$\overline{A_iA_j}/\overline{B_iB_j}, \quad i = 1 \dots m, \; j = i + 1 \dots m,$$

这些比值应形成一个聚类，因此与远离聚类中心的比值相关的索引可以作为错误匹配被拒绝。

图5.39显示了一个示例，该示例由作者编写的ENVI/IDL扩展确定，可在GitHub上获取；参见Canty（2014）。

### 5.6.3 使用地面控制点进行重采样

确定了一组有效的连接点后，可以估计将目标图像映射到基准图像的变换参数。

如果目标图像的均匀缩放$s$、旋转$\theta$和位移$(x_0, y_0)$足以将其配准到基准图像，则可以应用第5.5.1节讨论的RST变换的二维等效形式：

$$\boldsymbol{A} = \begin{pmatrix} s \cos \theta & -s \sin \theta & x_0 \\ s \sin \theta & s \cos \theta & y_0 \\ 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} a & -b & x_0 \\ b & a & y_0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad (5.66)$$

其中$a^2 + b^2 = s^2(\cos^2 \theta + \sin^2 \theta) = s^2$。基准图像点$(u, v)$和目标图像点$(x, y)$的关系为

$$\begin{pmatrix} u \\ v \\ 1 \end{pmatrix} = \begin{pmatrix} a & -b & x_0 \\ b & a & y_0 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \\ 1 \end{pmatrix}.$$

等价地，

$$\begin{pmatrix} u \\ v \end{pmatrix} = \begin{pmatrix} a & -b \\ b & a \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} + \begin{pmatrix} x_0 \\ y_0 \end{pmatrix},$$

这可以轻松重写为

$$\begin{pmatrix} u \\ v \end{pmatrix} = \begin{pmatrix} x & -y & 1 & 0 \\ y & x & 0 & 1 \end{pmatrix} \begin{pmatrix} a \\ b \\ x_0 \\ y_0 \end{pmatrix}.$$

## 5.7 练习

1.  为字节编码数据设计一个查找表，以执行2%的线性饱和（即2%的暗像素和亮像素分别饱和到0和255）。

2.  *去相关拉伸*生成的RGB合成图像，其色彩强度高于对高度相关的波段进行简单线性拉伸所得到的结果（Richards, 2012）。编写一个程序来实现它：
    - (a) 对三个选定的图像波段进行主成分变换。
    - (b) 然后对主成分进行线性直方图拉伸。
    - (c) 最后，逆变换并将结果存储到磁盘。

3.  *Roberts算子*或*Roberts滤波器*近似于对角线方向的强度梯度：
    ```
    ∇₁(i, j) = [g(i, j) - g(i + 1, j + 1)]
    ∇₂(i, j) = [g(i + 1, j) - g(i, j + 1)]
    ```
    修改第5.2.1节中的Sobel滤波器脚本，以计算其功率谱。

4.  Smith和Brady（1997）提出的一种边缘检测器称为SUSAN（*最小单值段同化核*），它使用一个圆形掩模，通常近似为37个像素，即：
    ```
    000
    00000
    0000000
    0000000
    0000000
    00000
    000
    ```
    设$r$为掩模下的任意像素，$g(r)$为其强度，$r_0$为中心像素。定义函数
    ```
    c(r, r₀) = { 1  如果 |g(r) - g(r₀)| ≤ t
                 0  如果 |g(r) - g(r₀)| > t, }
    ```
    其中$t$是一个阈值。与$r_0$相关联的和为
    $$n(r_0) = \sum_{r} c(r, r_0).$$
    如果掩模覆盖的区域对比度足够低，则$n(r_0) = n_{max} = 37$。当掩模向图像中具有任意方向的强度“边缘”移动时，量$n(r_0)$会减小，当中心穿过边缘时达到最小值。因此，边缘强度可以定义为
    $$E(r_0) = \begin{cases} g(r_0) - n(r_0) & \text{如果 } n(r_0) < h \\ 0 & \text{否则。} \end{cases}$$
    参数$h$根据经验选择为$0.75 * n_{max}$。
    - (a) 计算$c(r, r_0)$的一种便捷方法是使用连续近似
        $$c(r, r_0) = e^{-(g(r) - g(r_0))/t)^6}. \quad (5.67)$$
        编写一个Python脚本，为$g(r_0) = 127$和$g(r) = 0 \dots 255$绘制此函数。
    - (b) 编写一个Python程序，为任意灰度图像实现SUSAN边缘检测器。提示：创建一个查找表来计算表达式(5.67)：
        ```
        LUT = np.array(256)
        for i in range(256):
            LUT[i] = np.exp(-(i/t)**6)
        ```

5.  可以通过积分来近似特征的中心矩，公式(5.12)：
    $$\mu_{pq} = \int \int (x - x_c)^p (y - y_c)^q f(x, y) dx dy,$$
    其中积分在整个图像上进行，如果点$(x, y)$位于特征上，则$f(x, y) = 1$，否则$f(x, y) = 0$。使用此近似证明公式(5.13)中给出的归一化中心矩$\eta_{pq}$在以下形式的缩放变换下是不变的：
    $$\begin{pmatrix} x' \\ y' \end{pmatrix} = \begin{pmatrix} \alpha & 0 \\ 0 & \alpha \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix}.$$

6.  小波降噪（Gonzalez and Woods, 2017）。
    - (a) 应用离散小波变换，利用`DWTArray()`对象类（参见清单4.1）来减少多光谱图像中的噪声，执行以下步骤：
        - 选择一个多光谱图像，并确定其列数、行数和波段数。
        - 创建一个相同尺寸的波段顺序（BSQ）数组用于输出。
        - 对每个波段执行以下操作：
            - 将该波段读入一个新的DWTarray对象实例。
            - 进行一次滤波。
            - 对于包含细节小波系数的三个象限中的每一个：
                - 使用get_quadrant()方法提取系数，
                - 确定它们的均值和标准差，
                - 将所有绝对值相对于均值小于三倍标准差的系数置零，
                - 使用put_quadrant()方法将它们注入回变换后的图像。
            - 进行逆变换。
            - 将修改后的波段存储到输出数组中。
            - 销毁该对象实例。
        - 将生成的数组保存到磁盘。
        注意：系数被提取为一维数组。在将它们注入回时，必须将其重新塑形为二维数组。使用<instance>.samples和<instance>.lines来访问这些值。
    - (b) 使用一个带噪声的3波段图像测试你的程序，例如，LANDSAT 7 TM+图像的MNF变换的最后三个分量。使用清单3.4中的示例程序，在执行上述过程之前和之后确定噪声协方差矩阵。

7.  证明公式(5.17)中重新归一化后的全色小波系数$C_k^\Sigma$的均值和标准差与多光谱波段的均值和标准差相等。

8.  编写一个Python脚本来执行加法à trous融合（参见Núñez等人（1999））。

9.  借助定理2.1证明，
    - (a) 如果随机变量$U$具有密度$(1/2)e^{-u/2}$，则$G = xU/2$具有密度$e^{-g/x}/x$，并且
    - (b) 如果随机变量$G$具有密度
        $$\frac{1}{(x/m)^m \Gamma(m)} g^{m-1} e^{-gm/x}$$

且若 $G = xV$，则 $V$ 的密度为

$$\frac{m^m}{\Gamma(m)} v^{m-1} e^{-vm}.$$

10. Anfinsen 等人 (2009b) 提出了以下估计量（以及其他估计量），用于计算考虑完整样本协方差矩阵的多视极化 SAR 图像的等效视数 (ENL)：

$$\text{ENL} = \frac{\text{tr}(\langle \bar{c} \rangle \langle \bar{c} \rangle)}{\langle \text{tr}(\bar{c}^2) \rangle - \text{tr}(\langle \bar{c} \rangle)^2},$$

其中 $\bar{c}$ 是由公式 (5.30) 给出的视平均复协方差矩阵，$\langle \cdot \rangle$ 表示在均匀区域上的局部平均。

(a) 证明对于单极化情况，该表达式简化为公式 (5.28)。

(b) 编写一个 Python 脚本来计算它。

(c) (K. Conradsen (2013) 私人通信) 考虑 $N$ 维复值观测 $z(\nu) = x(\nu) + iy(\nu)$，$\nu = 1 \dots m$，并将它们组织成 $m \times N$ 数据矩阵中的实部和虚部

$$\mathcal{X} = \begin{pmatrix} x(1)^\top \\ \vdots \\ x(m)^\top \end{pmatrix}, \quad \mathcal{Y} = \begin{pmatrix} y(1)^\top \\ \vdots \\ y(m)^\top \end{pmatrix}. \tag{5.68}$$

如果实部和虚部分量 $x(\nu)_1 \dots x(\nu)_N, y(\nu)_1 \dots y(\nu)_N$，$\nu = 1 \dots m$，都是标准正态分布且相互独立，那么

$$w = \frac{1}{2} (\mathcal{X}^\top \mathcal{X} + \mathcal{Y}^\top \mathcal{Y} - i(\mathcal{X}^\top \mathcal{Y} - \mathcal{Y}^\top \mathcal{X})) \tag{5.69}$$

是复 Wishart 分布随机矩阵 $W \sim \mathcal{W}_C(\boldsymbol{I}, N, m)$ 的实现。因此，我们可以通过生成 $2Nm$ 个标准高斯随机样本，将它们组织成两个数据矩阵（公式 (5.68)），然后按照公式 (5.69) 计算 $w$ 来生成一个复 Wishart 分布的样本。使用此方法模拟一个 $500 \times 500$ 像素、四极化 ($N = 3$) 的协方差矩阵格式 SAR 图像，并验证上述 (b) 部分脚本的正确性。或者，如果您希望跳过 (b) 部分，请使用模拟图像验证脚本 `enlm1.py`（附录 C）。

11. 从梯度的定义来看，公式 (5.4) 表明地形坡度角 $\theta_p$ 可以通过公式 (5.58) 从数字高程模型 (DEM) 中近似得到。

# 6 监督分类 第一部分

遥感影像的土地覆盖分类是一项属于*模式识别*大类的工作。而模式识别问题，通常通过开发适当的*机器学习*算法来解决。广义上讲，机器学习涉及那些没有已知直接解析方法从一组输入计算出期望输出的任务。所采用的策略是让计算机从一组代表性示例中“学习”。在监督分类的情况下，该过程通常可以看作是建模概率分布。基于场景中假定存在的 *K* 个土地覆盖类别的代表性数据，*后验*概率 Pr(*k* | *g*)，*k* = 1 . . . *K*，即在观测 *g* 条件下属于类别 *k* 的概率，被“学习”或近似。这通常被称为分类过程的*训练阶段*。然后，这些概率被用于对图像中的所有像素进行分类，这一步骤被称为*泛化*或*预测阶段*。

在本章中，我们将考虑三种涉及此类概率密度估计的监督分类代表性模型：*参数模型*（贝叶斯最大似然分类器）、*非参数模型*（高斯核分类）和*半参数*或*混合模型*（前馈神经网络或 FFN）。对于神经网络，*反向传播*训练算法是迄今为止最常用的。我们投入了相当大的精力来详细解释它，并在附录 B 中，基于*缩放共轭梯法*和*卡尔曼滤波器*开发了更复杂和高效的分析方法。然而，所有这些方法对于所谓的*深度学习*或*多隐藏层*神经网络架构来说，都会变得笨重。幸运的是，我们可以利用现代深度学习库（本例中为 TensorFlow）的自动微分能力，以便方便地使用多层 FFN 分类器。

本章最后详细解释了*支持向量机 (SVM)* 分类器。SVM 也是非参数的，因为它们直接使用标记训练数据的一个子集（支持向量）来实现特征空间的划分，然而，与上述分类器不同，它们不参考训练数据的统计分布：类别是基于其最极端的成员来区分的。精度评估和模型比较的主题将在第 7 章中讨论。在那里，我们还将研究极化 SAR 图像分类、分类器集成以及使用卷积神经网络进行对象分类。

为了说明本章及后续图像分类章节中开发的各种算法，我们将使用图 6.1 所示的 ASTER 场景（另见图 1.1）。在 ASTER 数据集中，六个短波红外 (SWIR) 波段已使用第 5.3.5 节的 à trous 小波融合方法锐化至三个可见光近红外 (VNIR) 波段的 15 米地面分辨率，并对堆叠的九波段图像进行了主成分分析。本章中的分类示例将使用 ASTER 图像主成分的子集进行。

**图 6.1** 2007 年 5 月 1 日获取的德国于利希（西北）和迪伦（东南）镇上空的 ASTER 场景的九个非热波段的前三个主成分 1(红)、2(绿) 和 3(蓝) 的 RGB 彩色合成图（1000 × 1000 像素，线性 2% 饱和度拉伸）。

## 6.1 最大化*后验*概率

本章我们考虑的大多数分类器的基础是基于*后验*概率 $Pr(k \mid \boldsymbol{g})$ 的决策规则，因此该规则将是我们的起点。

让我们首先定义一个*损失函数* $L(k, \boldsymbol{g})$，它衡量将观测 $\boldsymbol{g}$ 与类别 $k$ 关联起来的成本。设 $\lambda_{kj}$ 为当 $\boldsymbol{g}$ 实际上属于类别 $k$，却被分类为属于类别 $j$ 时所产生的损失。可以合理地假设

$$\lambda_{kj} \begin{cases} = 0 & \text{如果 } k = j \\ > 0 & \text{否则,} \end{cases} \quad k, j = 1 \dots K, \tag{6.1}$$

即，正确的分类不会产生损失，而错误的分类会产生损失。然后，损失函数可以表示为各个损失的总和，根据其发生概率 $\Pr(j \mid \boldsymbol{g})$ 加权，

$$L(k, \boldsymbol{g}) = \sum_{j=1}^{K} \lambda_{kj} \Pr(j \mid \boldsymbol{g}). \tag{6.2}$$

在不进一步指定 $\lambda_{kj}$ 的情况下，可以定义一个用于分类的最小化损失决策规则（忽略平局的可能性）为

$$\boldsymbol{g} \text{ 属于类别 } k \text{，如果 } L(k, \boldsymbol{g}) \leq L(j, \boldsymbol{g}) \text{ 对于所有 } j = 1 \dots K. \tag{6.3}$$

到目前为止，我们一直相当笼统。现在假设损失与发生的错误分类类型无关（例如，将“森林”像素分类为“草地”类别的成本与将其分类为“城市区域”等相同）。那么我们可以写成

$$\lambda_{kj} = 1 - \delta_{kj}, \tag{6.4}$$

其中 $\delta_{kj} = 1$ 当 $k = j$，否则为 0。因此，任何给定的错误分类 ($j \neq k$) 具有单位成本，而正确的分类 ($j = k$) 成本为零，与之前一样。然后我们从公式 (6.2) 得到

$$L(k, \boldsymbol{g}) = \sum_{j=1}^{K} \Pr(j \mid \boldsymbol{g}) - \Pr(k \mid \boldsymbol{g}) = 1 - \Pr(k \mid \boldsymbol{g}), \quad k = 1 \dots K, \tag{6.5}$$

结合 (6.3) 得到以下决策规则：

$$\boldsymbol{g} \text{ 属于类别 } k \text{，如果 } \Pr(k \mid \boldsymbol{g}) \geq \Pr(j \mid \boldsymbol{g}) \text{ 对于所有 } j = 1 \dots K; \tag{6.6}$$

换句话说，将每个新观测分配给具有最高*后验*概率的类别。如引言所述，我们的主要任务因此将是确定后验概率 $\Pr(k \mid \boldsymbol{g})$。

## 6.2 训练数据与可分性

训练数据的选择可以说是监督分类过程中最困难也是最关键的环节。标准流程是在场景中选择能够代表每个感兴趣类别的区域。这些区域被称为*训练区*或*感兴趣区域*（ROIs），训练观测数据即从中选取。部分代表性数据可能被保留用于后续的精度评估。这些数据构成了所谓的*测试数据*，在训练阶段将其排除，以避免对后续评估产生偏差。我们将带标签的训练数据集称为*训练对*或*训练样本*，其形式如下：

$$\mathcal{T} = \{\boldsymbol{g}(\nu), \ell(\nu)\}, \quad \nu = 1 \dots m, \qquad (6.7)$$

其中 $m$ 是观测数量，且

$$\ell(\nu) \in \mathcal{K} = \{1 \dots K\} \qquad (6.8)$$

是观测 $\boldsymbol{g}(\nu)$ 的类别标签。

后续讨论中使用的地面参考数据与图6.1所示ASTER影像的获取日期相同。图6.2展示了用于分类的十种土地覆盖类别中的四种照片。其余类别为水体、郊区聚落、城市区域/工业园区、草食性森林、针叶林和露天采矿场。总共在场景中识别出30个感兴趣区域，代表10个类别，涉及7173个像素。这些区域如图6.3所示。其中，均匀采样的2/3用于训练，其余保留用于测试，即估计在新观测上的泛化误差。

训练观测的*可分性程度*将为分类过程的成功前景提供一些指示，并有助于决定在分类前应如何处理数据。一个非常常用的可分性度量可以通过考虑*贝叶斯误差*来推导。假设只涉及两个类别，$\mathcal{K} = \{1, 2\}$。如果我们对某个像素强度向量 $\boldsymbol{g}$ 应用决策规则（公式6.6），我们必须将类别分配为具有最大*后验*概率的那一类。因此，像素被错误分类的概率 $r(\boldsymbol{g})$ 由下式给出：

$$r(\boldsymbol{g}) = \min[ \Pr(1 \mid \boldsymbol{g}), \Pr(2 \mid \boldsymbol{g}) ].$$

贝叶斯误差 $\epsilon$ 被定义为 $r(\boldsymbol{g})$ 的平均值，我们可以通过对所有观测 $\boldsymbol{g}$ 进行积分来计算，即 $r(\boldsymbol{g})$ 乘以概率密度 $p(\boldsymbol{g})$：

$$\epsilon = \int r(\boldsymbol{g})p(\boldsymbol{g})d\boldsymbol{g} = \int \min[ \Pr(1 \mid \boldsymbol{g}), \Pr(2 \mid \boldsymbol{g}) ]p(\boldsymbol{g})d\boldsymbol{g} \qquad (6.9)$$
$$= \int \min[ p(\boldsymbol{g} \mid 1)\Pr(1), p(\boldsymbol{g} \mid 2)\Pr(2) ]d\boldsymbol{g}.$$

最后一个等式使用了贝叶斯定理（公式2.70）。贝叶斯误差可用作衡量两个类别可分性的指标：误差越小，可分性越好。

计算贝叶斯误差通常是困难的，但我们可以至少得到一个近似的上界，如下所示（Fukunaga, 1990）。首先注意，对于任何 $a, b \geq 0$，
$$\min[a, b] \leq a^s b^{1-s}, \quad 0 \leq s \leq 1.$$
例如，如果 $a < b$，则不等式可以写成
$$a \leq a \left( \frac{b}{a} \right)^{1-s},$$
这显然是成立的。将此不等式应用于公式(6.9)，我们得到贝叶斯误差的*切尔诺夫界* $\epsilon_u$，
$$\epsilon \leq \epsilon_u = \text{Pr}(1)^s \text{Pr}(2)^{1-s} \int p(\mathbf{g} \mid 1)^s p(\mathbf{g} \mid 2)^{1-s} d\mathbf{g}. \quad (6.10)$$

最小上界则通过最小化 $\epsilon_u$ 关于 $s$ 来确定。如果 $p(\boldsymbol{g} \mid 1)$ 和 $p(\boldsymbol{g} \mid 2)$ 是具有相等协方差矩阵 $\boldsymbol{\Sigma}_1 = \boldsymbol{\Sigma}_2$ 的多元正态分布，则可以证明最小值实际上出现在 $s = 1/2$ 处。即使在 $\boldsymbol{\Sigma}_1 \neq \boldsymbol{\Sigma}_2$ 的情况下，将最小值近似为 $s = 1/2$ 也会导致（稍微不那么紧的）*巴塔查里亚界* $\epsilon_B$，

$$\epsilon \leq \epsilon_B = \sqrt{\text{Pr}(1)\text{Pr}(2)} \int \sqrt{p(\boldsymbol{g} \mid 1)p(\boldsymbol{g} \mid 2)} \, d\boldsymbol{g}. \qquad (6.11)$$

这个积分可以显式计算（练习1）。结果是

$$\epsilon_B = \sqrt{\text{Pr}(1)\text{Pr}(2)} \, e^{-B},$$

其中 $B$ 是*巴塔查里亚距离*，由下式给出

$$B = \frac{1}{8}(\boldsymbol{\mu}_2 - \boldsymbol{\mu}_1)^\top \left[ \frac{\boldsymbol{\Sigma}_1 + \boldsymbol{\Sigma}_2}{2} \right]^{-1} (\boldsymbol{\mu}_2 - \boldsymbol{\mu}_1) + \frac{1}{2} \log \left( \frac{|\boldsymbol{\Sigma}_1 + \boldsymbol{\Sigma}_2|/2}{\sqrt{|\boldsymbol{\Sigma}_1||\boldsymbol{\Sigma}_2|}} \right). \quad (6.12)$$

$B$ 值大意味着贝叶斯误差的上界小，因此可分性好。$B$ 中的第一项是平均*马氏距离*（见第6.3节）的平方，表示由于类别均值差异导致的类别可分性。*第二项衡量两个类别协方差矩阵之间的差异。当 $\boldsymbol{\Sigma}_1 = \boldsymbol{\Sigma}_2$ 时，该项为零。

巴塔查里亚距离作为可分性度量有一个缺点：即使类别已经分离得非常好，任何分类程序都能完美区分它们，该距离仍会继续增长。*杰弗里斯-马图西塔（J-M）距离*在更方便的尺度 $[0-2]$ 上衡量两个类别的可分性，其与 $B$ 的关系为：

$$J = 2(1 - e^{-B}). \quad (6.13)$$

随着 $B$ 的持续增长，该度量值饱和于2。因子2源于杰弗里斯-马图西塔距离可以独立地推导为两个密度函数之间的平均距离；参见 Richards (2012) 和练习1。

我们可以使用 GEE Python API 轻松计算 J-M 距离。将ASTER主成分影像和训练区形状文件以（共享的）FeatureCollection `train` 的形式上传到代码编辑器后，我们通过以下方式访问它们：

```python
import ee
ee.Initialize()
# first 4 principal components of ASTER image
image = ee.Image('projects/.../CRC5/AST_20070501_pca') \
    .select(0,1,2,3)
# training data
table = ee.FeatureCollection('projects/.../CRC5/train')
trainData = image.sampleRegions(table,['CLASS_ID'])
print(trainData.size().getInfo())
7173
```

以下函数计算两个类别的 J-M 可分性：

```python
def jmsep(class1, class2, image, table):
    # Jeffries-Matusita separability
    table1 = table.filter(
        ee.Filter.eq('CLASS_ID',str(class1-1)))
    m1 = image.reduceRegion(ee.Reducer.mean(),table1) \
        .toArray()
    s1 = image.toArray() \
        .reduceRegion(ee.Reducer.covariance(),table1) \
        .toArray()
    table2 = table.filter(
        ee.Filter.eq('CLASS_ID',str(class2-1)))
    m2 = image.reduceRegion(ee.Reducer.mean(),table2) \
        .toArray()
    s2 = image.toArray() \
        .reduceRegion(ee.Reducer.covariance(),table2,15) \
        .toArray()
    m12 = m1.subtract(m2)
    m12 = ee.Array([m12.toList()]) # makes 2D matrix
    s12i = s1.add(s2).divide(2).matrixInverse()
    # first term in Bhattacharyya distance
    B1 = m12.matrixMultiply(
        s12i.matrixMultiply(m12.matrixTranspose())) \
        .divide(8)
    ds1 = s1.matrixDeterminant()
    ds2 = s2.matrixDeterminant()
    ds12 = s1.add(s2).matrixDeterminant()
    # second term
    B2 = ds12.divide(2).divide(ds1.multiply(ds2).sqrt()) \
        .log().divide(2)
    B = ee.Number(B1.add(B2).project([0]).toList().get(0))
    # J-M separability
    return ee.Number(1).subtract(ee.Number(1) \
        .divide(B.exp())).multiply(2)
```

例如，对于类别“谷物”和“草地”（类别7和8）

```python
print jmsep(7,8,image,table).getInfo()
```

1.79160515129

更多示例如表6.1所示。

**表6.1**
ASTER场景前四个主成分中最低的10对类别可分性。

| 类别1 | 类别2 | J-M距离 |
| :--- | :--- | :--- |
| 谷物 | 草地 | 1.79 |
| 聚落 | 工业 | 1.82 |
| 草地 | 草食性 | 1.88 |
| 聚落 | 草食性 | 1.96 |
| 聚落 | 草地 | 1.98 |
| 工业 | 针叶林 | 1.99 |
| 针叶林 | 草食性 | 1.99 |
| 甜菜 | 采矿 | 1.99 |
| 谷物 | 草食性 | 2.00 |
| 工业 | 草食性 | 2.00 |

*此项与费舍尔线性判别式的最大值成正比，可通过将公式(3.82)代入公式(3.81)看出；参见第3章练习13。

## 6.3 贝叶斯最大似然分类

再次回顾贝叶斯定理，其形式如公式 (2.70) 所示：

$$\Pr(k \mid \boldsymbol{g}) = \frac{p(\boldsymbol{g} \mid k)\Pr(k)}{p(\boldsymbol{g})}, \quad (6.14)$$

其中 $\Pr(k)$，$k = 1 \dots K$，是先验概率，$p(\boldsymbol{g} \mid k)$ 是特定类别的概率密度函数，而 $p(\boldsymbol{g})$ 由下式给出：

$$p(\boldsymbol{g}) = \sum_{j=1}^{K} p(\boldsymbol{g} \mid j)\Pr(j).$$

由于 $p(\boldsymbol{g})$ 与 $k$ 无关，我们可以将决策规则，即公式 (6.6)，写为：

$\boldsymbol{g}$ 属于类别 $k$，条件是对于所有 $j = 1 \dots K$，$p(\boldsymbol{g} \mid k)\Pr(k) \geq p(\boldsymbol{g} \mid j)\Pr(j)$。 \quad (6.15)

现在假设来自类别 $k$ 的观测值是从多元正态分布中采样得到的。那么密度函数由下式给出：

$$p(\boldsymbol{g} \mid k) = \frac{1}{(2\pi)^{N/2}|\boldsymbol{\Sigma}_k|^{1/2}} \exp\left(-\frac{1}{2}(\boldsymbol{g} - \boldsymbol{\mu}_k)^\top \boldsymbol{\Sigma}_k^{-1}(\boldsymbol{g} - \boldsymbol{\mu}_k)\right). \quad (6.16)$$

对公式 (6.16) 取对数得到：

$$\log (p(\boldsymbol{g} \mid k)) = -\frac{N}{2} \log(2\pi) - \frac{1}{2} \log |\boldsymbol{\Sigma}_k| - \frac{1}{2}(\boldsymbol{g} - \boldsymbol{\mu}_k)^\top \boldsymbol{\Sigma}_k^{-1}(\boldsymbol{g} - \boldsymbol{\mu}_k).$$

第一项可以忽略，因为它也与 $k$ 无关。结合公式 (6.15) 和 *判别函数* 的定义：

$$d_k(\boldsymbol{g}) = \log(\Pr(k)) - \frac{1}{2} \log |\boldsymbol{\Sigma}_k| - \frac{1}{2}(\boldsymbol{g} - \boldsymbol{\mu}_k)^\top \boldsymbol{\Sigma}_k^{-1}(\boldsymbol{g} - \boldsymbol{\mu}_k), \quad (6.17)$$

我们得到 *高斯贝叶斯最大似然分类器*：

$\boldsymbol{g}$ 属于类别 $k$，条件是对于所有 $j = 1 \dots K$，$d_k(\boldsymbol{g}) \geq d_j(\boldsymbol{g})$。 \quad (6.18)

可能没有关于先验类别概率 $\Pr(k)$ 的信息，在这种情况下，可以将它们设为相等并在分类中忽略。那么公式 (6.17) 中的因子 $1/2$ 也可以去掉，判别函数变为：

$$d_k(\boldsymbol{g}) = -\log |\boldsymbol{\Sigma}_k| - (\boldsymbol{g} - \boldsymbol{\mu}_k)^\top \boldsymbol{\Sigma}_k^{-1}(\boldsymbol{g} - \boldsymbol{\mu}_k). \quad (6.19)$$

公式 (6.19) 中的第二项是马氏距离的平方：

$$\sqrt{(g - \mu_k)^\top \Sigma_k^{-1} (g - \mu_k)}.$$

公式 (6.16) 中多元概率密度的等高线是到均值 $\mu_k$ 具有恒定马氏距离的超椭球体。

出现在判别函数中的矩 $\mu_k$ 和 $\Sigma_k$，可以使用最大似然参数估计从训练数据中估计（参见第 2.4 节，公式 (2.74) 和 (2.75)）：

$$\hat{\mu}_k = \frac{1}{m_k} \sum_{\{\nu | \ell(\nu) = k\}} g(\nu)$$
$$\hat{\Sigma}_k = \frac{1}{m_k} \sum_{\{\nu | \ell(\nu) = k\}} (g(\nu) - \mu_k)(g(\nu) - \mu_k)^\top,$$

其中 $m_k$ 是具有类别标签 $k$ 的训练像素的数量。

从训练数据估计出参数后，泛化阶段只需将规则 (6.18) 应用于图像中的所有像素。由于需要估计的参数数量很少，最大似然分类速度极快。其弱点在于假设所有观测值都来自多元正态概率分布，这一假设具有限制性。*最终以通用性为代价获得的计算效率是*参数分类模型*的一个特征，最大似然分类器就属于这一类别 (Bishop, 1995)。

请注意，应用公式 (6.18) 的规则会将任何观测值放入 $K$ 个类别之一，无论其最大判别函数值有多小。如果认为某些类别可能被遗漏，或者对于一两个已知类别没有训练数据，那么假设具有较小最大判别函数值的观测值属于这些无法访问的类别之一可能是合理的。那么它们可能根本不应该被分类。如果希望实现这一点，只需对最大判别值 $d_k(g)$ 设置一个阈值，将低于阈值的观测值标记为“未分类”即可。

### 6.3.1 GEE 上的朴素贝叶斯

*朴素贝叶斯分类器* 是 GEE 上可用的几种监督分类算法之一，它本质上假设训练特征之间没有相关性，即特定类别的协方差矩阵 $\Sigma_k$ 是对角矩阵。由于我们在对 ASTER 图像进行预处理时执行了

> *这可以通过使用高斯混合模型在一定程度上得到缓解，我们将在第 8 章无监督分类的背景下遇到它。

![](img/906c77cfcabe075f5091d91461511e4a_263_0.png)

**图 6.4**
对图 6.1 中图像的前 4 个主成分进行的朴素贝叶斯分类。

主成分变换，这似乎并非不合理的假设。然而，该变换对角化的是图像的全局协方差矩阵，而不是特定类别观测值的协方差矩阵。尽管如此，让我们继续使用第 6.2 节的训练数据，并在 GEE 上使用朴素贝叶斯进行分类：

```python
import geemap
# rename the class ids from strings to integers
trainData = image.sampleRegions(table,['CLASS_ID']) \
    .remap(['0','1','2','3','4','5','6','7','8','9'],
           [0,1,2,3,4,5,6,7,8,9], 'CLASS_ID')
# train a naive Bayes classifier
classifier = ee.Classifier.smileNaiveBayes()
trained = classifier \
    .train(trainData,'CLASS_ID',image.bandNames())
# classify the image and display
classified = image.classify(trained)
map = geemap.Map()
map.centerObject(classified, 12)
map.addLayer(classified.byte(), {'min': 0.0, 'max': 10.0,
'palette': ['FF0000','#00FF00','#0000FF']},'Naive\_Bayes')
map
```

输出单元格在图 6.4 中显示为 RGB 彩色图像。实际的像素灰度值是数组中分配的类别位置：

```python
['WATER', 'RAPESEED', 'SUGARBEET', 'SUBURBAN',
'INDUSTRIAL', 'CONIFEROUS', 'GRAIN', 'GRASSLAND',
'HERBIVOROUS', 'OPENCAST']
```

参见下面的图 6.5。仔细检查随附的 Jupyter 笔记本中的输出，会发现许多明显的分类错误，尤其是在露天矿中。

### 6.3.2 监督分类脚本

`auxil` 包（附录 C）中的实用脚本 `readshp.py` 从覆盖为监督分类选择的训练区域的 shape 文件中提取像素数据。在那里，带标签的观测值以数据矩阵格式存储在 $m \times N$ 数组变量 Gs 中，相应的标签存储在 $m \times K$ 数组变量 Ls 中。这里，$m$ 是训练或测试观测值的数量，$N$ 是它们的维度，$K$ 是类别数量。各个标签实际上是 $K$ 元数组，除了类别所在位置外，其余位置均为零。这被称为 *独热编码*。例如，如果有 5 个类别，类别 2 对应于标签数组 $[0, 1, 0, 0, 0]$，采用类别从 1 而不是 0 开始编号的约定。当我们考虑神经网络分类器时，独热编码将证明是方便的。

所有用于本地（相对于 GEE）监督分类的 Python 代码为了方便起见，都捆绑在模块 `auxil.supervisedclass.py` 中。我们从最大似然方法的代码开始，如清单 6.1 所示。`train` 方法从第 11 行开始，估计每个训练类别的均值向量和协方差矩阵。在 `classify`（第 30 行）中，使用公式 (6.19) 的判别函数对新观测值进行分类，第 38 至 41 行，其中马氏距离 $(g - \mu_k)^\top \Sigma_k^{-1} (g - \mu_k)$ 通过 Numpy 的数组处理高效确定。

为了进一步处理分类结果，我们稍后将使用后验类别成员概率 $\Pr(k \mid g)$。然而在这种情况下，由于最大似然代码不计算类别概率，因此返回 `None` 作为占位符，第 43 行。

前端例程 `classify.py`（在附录 C 中有文档说明）读取图像和训练数据，创建分类器实例（在本例中为 `Maxlike`），然后生成专题地图和测试结果文件。

关于测试观测值，进行无偏评估监督分类方法准确性的一种方法是保留一些“地面真值”训练区域，其中包含训练阶段未使用的带标签数据。然后在评估阶段对它们进行分类。我们将采用一种略有不同的理念，认为如果确实有其他具有代表性的训练区域可用于评估，那么它们也应该用于训练分类器。出于评估目的，可以保留 *所有* 训练区域中的一部分像素，但此类测试数据应从可用的带标签观测值池中选择。这种观点假设所有训练/测试区域对其各自类别具有同等的代表性，但如果情况并非如此，那么使用它们就没有任何理由。因此，

## 6.3 贝叶斯最大似然分类

清单 6.1：最大似然分类器（摘自 Python 模块 `auxil.supervisedclass.py`）。

```python
class Maxlike(object):
    '''Maximum Likelihood Classifier'''
    def __init__(self, gs, ls):
        N = gs.shape[1]
        self._K = ls.shape[1]
        self._Gs = gs
        self._ls = np.argmax(ls, 1)
        self._sigma = np.zeros((self._K, N, N))
        self._sigma_i = np.zeros((self._K, N, N))
        self._mu = np.zeros((self._K, N))
    def train(self):
        try:
            for k in range(self._K):
                idx = np.where(self._ls == k)[0]
                # observations in class k
                gs_k = self._Gs[idx]
                # estimated mean for class k
                self._mu[k] = np.mean(gs_k, axis=0)
                # centered observations
                gs_k = (gs_k - self._mu[k])
                # estimated covariance matrix
                self._sigma[k] = np.cov(gs_k, rowvar=False)
                self._sigma_i[k] = np.linalg.inv(self._sigma[k])
            return True
        except Exception as e:
            print('Error: %s' % e)
            return None
    def classify(self, gs):
        try:
            d = np.zeros((self._K, gs.shape[0]))
            for k in range(self._K):
                # centered observations
                gs = (gs - self._mu[k])
                # discriminant array
                sig_i = self._sigma_i[k]
                d[k] = -(np.dot(gs, sig_i)*gs).sum(axis=1)
                d[k] -= np.log(np.linalg.det(self._sigma[k]))
            classes = np.argmax(d, axis=0)
            return (classes, None)
        except Exception as e:
            print('Error: %s' % e)
```

由 **readshp.py** 返回的训练观测数据被传递到前端 **classify.py**，并按 2:1 的比例随机划分为训练集和测试集。测试分类结果将保存到文件中，其格式与贝叶斯最大似然分类器以及本章后续将描述的所有其他分类例程所使用的格式一致。使用测试结果进行的精度评估将在[第 7 章](#)中讨论，同时还将讨论一种更高效的*交叉验证*训练/测试流程。

为了演示，我们调用脚本 **classify.py** 处理 ASTER 影像和相关的训练矢量文件，将波段位置 `-p` 标志设置为前五个主成分，并将算法 `-a` 标志设置为 1 以选择贝叶斯最大似然分类器：

```
run scripts/classify -p [1,2,3,4,5] -a 1 imagery/AST_20070501_pca.tif imagery/train.shp

reading training data...
training on 4774 pixel vectors...
```

![](img/906c77cfcabe075f5091d91461511e4a_266_0.png)

**图 6.5**
对[图 6.1](#)中影像的前四个主成分进行的贝叶斯最大似然监督分类。

classes: ['WASSER [BL', 'RAPS [YELL', ... 'TAGEBAU [W']
elapsed time 0.00220489501953
classifying...
elapsed time 3.31426310539

thematic map written to:.../AST_20070501_pca_class.tif
test results written to:.../AST_20070501_pca_MaxLike.tst

请注意，训练和预测时间都非常短，正如前面提到的，这是参数化模型的一个特点。分类后的影像如图 6.5 所示。与图 6.4 进行定性比较表明，其结果比朴素贝叶斯分类器差很多。朴素贝叶斯分类器通过假设影像波段强度的条件独立性，允许为每个特征单独估计参数。尽管这显然是一个近似，但它更具可扩展性，并且对小样本量更稳健。完整的贝叶斯分类器需要估计完整的 N 维分布，这在训练数据有限的情况下（如此处的情况）可能具有挑战性。

## 6.4 高斯核分类

非参数分类模型从一组训练数据中估计特定类别的概率密度 $p(g \mid k)$，如上一节所述。然而，与最大似然分类器不同，它不对密度的性质做出强烈的先验假设。在 Parzen 窗非参数分类方法（Duda 等人，2001）中，每个训练观测值 $g(\nu)$，$\nu = 1 \dots m$，被用作局部核函数的中心。类别 $k$ 在点 $g$ 处的概率密度被取为该类别训练数据的核函数在 $g$ 处的平均值。例如，使用高斯核，第 $k$ 类的概率密度估计为

$$p(g \mid k) \approx \frac{1}{m_k} \sum_{\{\nu | \ell(\nu) = k\}} \frac{1}{\sqrt{2\pi}\sigma} \exp \left( - \frac{\|g - g(\nu)\|^2}{2\sigma^2} \right). \tag{6.21}$$

量 $\sigma$ 是一个平滑参数，在此情况下被选择为与类别无关。由于高斯函数是归一化的，我们有

$$\int_{-\infty}^{\infty} p(g \mid k) dg = \frac{1}{m_k} \sum_{\{\nu | \ell(\nu) = k\}} 1 = 1,$$

这符合概率密度的要求。在相当一般的条件下，可以证明当训练观测数量趋于无穷大时，方程 (6.21) 的右侧收敛于 $p(g \mid k)$。如果像之前一样，我们将决策规则方程 (6.6) 中的先验概率设置为相等，那么当满足以下条件时，观测值 $\boldsymbol{g}$ 将被分配给类别 $k$：

$p(\boldsymbol{g} \mid k) \geq p(\boldsymbol{g} \mid j), \quad j=1 \ldots K$。

训练高斯核分类器涉及搜索平滑参数 $\sigma$ 的最优值。过大的值会模糊类别依赖性，而过小的值会导致在新数据上的泛化能力差。可以通过最小化关于 $\sigma$ 的误分类率来非常方便地进行训练。在训练阶段向分类器呈现观测向量 $\boldsymbol{g}(\nu)$ 时，根据方程 (6.21)，类别 $k$ 对点 $\boldsymbol{g}(\nu)$ 处概率密度的贡献（忽略常数因子）由下式给出：

$$p(\boldsymbol{g}(\nu) \mid k)=\frac{1}{m_{k}} \sum_{\left\{\nu^{\prime} \mid \ell\left(\nu^{\prime}\right)=k\right\}} \exp \left(-\frac{\left\|\boldsymbol{g}(\nu)-\boldsymbol{g}\left(\nu^{\prime}\right)\right\|^{2}}{2 \sigma^{2}}\right)$$
$$=\frac{1}{m_{k}} \sum_{\left\{\nu^{\prime} \mid \ell\left(\nu^{\prime}\right)=k\right\}}(\mathcal{K})_{\nu \nu^{\prime}}, \quad(6.22)$$

其中 $\mathcal{K}$ 是一个 $m \times m$ 的高斯核矩阵，参见方程 (4.25)。建议从上述方程的求和中删除 $\boldsymbol{g}(\nu)$ 本身的贡献，以避免分类偏向训练观测自身的标签，否则由于指数中出现零以及对 $p(\boldsymbol{g}(\nu) \mid k)$ 的主导贡献，会产生这种偏差；参见 Masters (1995)。这相当于在执行方程 (6.22) 中的求和之前，将 $\mathcal{K}$ 的对角线置零。

高斯核分类的 Python 对象类在清单 6.2 中。实例方法 `output(sigma,Hs,symm)` 使用当前平滑参数 `sigma` 的值，计算数据矩阵 `Hs` 中所有像素向量的类别概率密度数组。属性 `self._Gs` 包含训练像素，也采用数据矩阵格式。它们的标签存储在 $m$ 维数组 `self._ls` 中。在训练阶段，关键字 `symm` 被设置为 `True`，表示 `Hs` 和 `self._Gs` 实际上是相同的。对称核矩阵 `kappa` 的对角线被设置为零（第 15 行）。方程 (6.22) 中的求和在第 16 到 21 行的 `for` 循环中计算。概率向量 `pvs` 的看似多余的归一化（第 24 行）是必要的，因为由于方程 (6.22) 是后验概率的离散近似，向量分量之和并不精确等于一。

关于 $\sigma$ 的误分类率最小化使用 Scipy 函数 `minimize_scalar()` 中的 Brent 抛物线插值方法进行（第 35 行）。传递给此最小化例程的类函数 `theta(sigma)` 通过调用 `output(sigma,self._Gs,True)` 来计算误分类率。训练完成后，整个影像的分类通过重复调用 `output(sigma,Hs,False)` 进行，其中 `sigma` 是固定的。

清单 6.2：高斯核分类（摘自 Python 模块 `auxil.supervisedclass.py`）。

```python
class Gausskernel(object):
    '''Gauss Kernel Classifier'''
    def __init__(self, Gs, ls):
        self._K = ls.shape[1]
        self._Gs = Gs
        self._N = Gs.shape[1]
        self._ls = np.argmax(ls, 1)
        self._m = Gs.shape[0]
    def output(self, sigma, Hs, symm=True):
        pvs = np.zeros((Hs.shape[0], self._K))
        kappa = auxil1.kernelMatrix(
            Hs, self._Gs, gam=0.5/(sigma**2),
            k=1)[0]
        if symm:
            kappa[range(self._m), range(self._m)] = 0
        for j in range(self._K):
            kpa = np.copy(kappa)
            idx = np.where(self._ls != j)[0]
            nj = self._m - idx.size
            kpa[:, idx] = 0
            pvs[:, j] = np.sum(kpa, 1).ravel() / nj
        s = np.transpose(np.tile(np.sum(pvs, 1),
                                (self._K, 1)))
        return pvs / s
    def theta(self, sigma):
        pvs = self.output(sigma, self._Gs, True)
        labels = np.argmax(pvs, 1)
        idx = np.where(labels != self._ls)[0]
        n = idx.size
        error = float(n) / (self._m)
        print('sigma:%f error:%f' % (sigma, error))
        return error

    def train(self):
        result = minimize_scalar(
            self.theta, bracket=(0.001, 0.1, 1.0), tol=0.001)
        if result.success:
            self._sigma_min = result.x
            return True
        else:
            print(result.message)
            return None
```

AST_20070501_pca_class.tif: linear: [1, 1, 1]: [0, 0, 1000, 1000]

![](img/906c77cfcabe075f5091d91461511e4a_270_0.png)

## 图 6.6

对图 6.1 中图像的前五个主成分进行高斯核监督分类。

将其优化至最佳值 `self._sigma_min`，其中 Hs 是数据矩阵格式的一批图像像素向量。与最大似然分类器一样，标记的观测值被分为训练像素和测试像素，后者被保留用于后续的精度评估。要运行该算法，我们将标志 -a 设置为 2，并将 -P 标志设置为请求输出类别概率图像：

```
run scripts/classify -p [1,2,3,4,5] -a 2 -P \n    imageryAST_20070501_pca.tif imagery/train.shp

Training with Gausskernel
reading training data...
training on 4774 pixel vectors...
classes: ['WASSER [BL', ... 'LAUBWALD [', 'TAGEBAU [W']
sigma: 0.001000   error: 0.232928
sigma: 0.100000   error: 0.076246
...
sigma: 0.024095   error: 0.039589
```

AST_20070501_pca_classprobs.tif: linear255: (3, 2, 1): [0, 0, 1000, 1000]

![](img/906c77cfcabe075f5091d91461511e4a_271_0.png)

**图 6.7**
水体（蓝色，类别 1）、油菜（绿色，类别 2）和甜菜（红色，类别 3）的高斯核概率图像。

```
sigma: 0.024136  error: 0.039799
sigma: 0.024071  error: 0.039589
elapsed time 36.6559169292
classifying...
row: 0
row: 100
...
row: 900
elapsed time 361.4562931060791
class probabilities written to:
imagery/AST_20070501_pca_classprobs.tif
```

```
thematic map written to:
    imagery/AST_20070501_pca_class.tif
test results written to:
    imagery/AST_20070501_pca_Gausskernel.tst
```

结果如图 6.6 所示，我们看到与朴素贝叶斯和完整贝叶斯最大似然分类器相比，质量有了显著提高。算法输出的概率图像示例如图 6.7 所示。高斯核分类器与大多数其他非参数方法一样，存在一个缺点，即需要在泛化阶段使用所有训练数据点（一种所谓的*基于记忆的分类器*）。如果训练点数量很大，评估速度会非常慢，而另一方面，如果要实现对类别特定密度的合理近似，训练点数量就应该很大。对于超过几千个像素的训练数据集，对象类 `Gausskernel` 的速度实际上慢得令人无法接受。此外，为了良好地近似类别概率密度，所需的训练样本数量随着数据维度 $N$ 的增加呈指数增长——这就是所谓的*维度灾难*（Bellman, 1961）。总的来说，计算的复杂性由训练数据的数量决定，而不是由分类问题本身的难度决定——这是一种不理想的状态。

## 6.5 神经网络

神经网络属于用于概率密度估计的半参数模型类别，该类别介于参数和非参数极端之间（Bishop, 1995）。它们不对概率分布的形式做出强烈假设，并且可以灵活地调整以适应它们所建模系统的复杂性。因此，它们提供了一种有吸引力的折衷方案。

为了说明它们在分类中的用途，让我们考虑两个类别 $k = 1$ 和 $k = 2$，用于二维观测 $\boldsymbol{g} = (g_1, g_2)^\top$。我们可以用一个新的判别函数来表示最大似然决策规则，即方程 (6.18) 与方程 (6.17)：

$$I(\boldsymbol{g}) = d_1(\boldsymbol{g}) - d_2(\boldsymbol{g})$$

并说

$$\boldsymbol{g} \text{ 属于类别 } \begin{cases} 1 & \text{如果 } I(\boldsymbol{g}) \geq 0 \\ 2 & \text{如果 } I(\boldsymbol{g}) < 0. \end{cases}$$

判别式 $I(\boldsymbol{g})$ 是 $\boldsymbol{g}$ 的一个相当复杂的二次函数。可以想象用于区分两个类别的*最简单*判别式

![](img/906c77cfcabe075f5091d91461511e4a_273_0.png)

**图 6.8**
两个类别的线性判别式。向量 $\boldsymbol{w} = (w_1, w_2)^\top$ 垂直于分界线，方向指向类别 $k = 1$（显示为黑点）。

是如下形式的线性函数*

$$I(\boldsymbol{g}) = w_0 + w_1 g_1 + w_2 g_2, \tag{6.23}$$

其中 $w_0$、$w_1$ 和 $w_2$ 是参数。决策边界出现在 $I(\boldsymbol{g}) = 0$ 时，即

$$g_2 = -\frac{w_1}{w_2} g_1 - \frac{w_0}{w_2},$$

如图 6.8 所示。

现在将讨论扩展到 $N$ 维观测，我们可以使用判别式

$$I(\boldsymbol{g}) = w_0 + w_1 g_1 + \ldots + w_N g_N = \boldsymbol{w}^\top \boldsymbol{g} + w_0. \tag{6.24}$$

在这个更高维的特征空间中，决策边界 $I(\boldsymbol{g}) = 0$ 推广为一个*有向超平面*。方程 (6.24) 可以示意性地表示为一个*人工神经元*或*感知器*，如图 6.9 所示，并附带一些额外的术语。因此，“输入信号” $g_1 \ldots g_N$ 与“突触权重” $w_1 \ldots w_N$ 相乘，结果在“神经元”中求和以产生“输出信号” $I(\boldsymbol{g})$。$w_0$ 项通过引入一个值为 1 的“偏置”输入来处理，该输入乘以 $w_0$ 并包含在求和中。

> *如果两个类别的协方差矩阵相同，最大似然分类器中将出现线性决策边界，参见练习 2。

为了与生物学类比保持一致，输出 $I(g)$ 可以通过所谓的 *sigmoid*（= S 形）“激活函数”进行修改，例如通过 *logistic 函数*

$$f(g) = \frac{1}{1 + e^{-I(g)}},$$

该函数通常用于模拟有限资源下的种群增长。

![](img/906c77cfcabe075f5091d91461511e4a_274_0.png)

然后 $I(g)$ 被称为神经元的*激活*，它产生输出信号 $f(g)$。这种对判别式的修改的优点在于，对于大的负输入或正输入，输出信号分别饱和在值零或一。* 然而，Bishop (1995) 指出，使用它也有很好的统计学理由。假设两个类别服从正态分布，且 $\Sigma_1 = \Sigma_2 = I$。那么

**图 6.9**
表示方程 (6.24) 的人工神经元。第一个输入始终为 1，称为偏置。

$$p(g \mid k) = \frac{1}{2\pi} \exp\left(\frac{-\|g - \mu_k\|^2}{2}\right),$$
对于 $k = 1, 2$，根据贝叶斯定理，我们有

$$\begin{aligned}
\Pr(1 \mid g) &= \frac{p(g \mid 1)\Pr(1)}{p(g \mid 1)\Pr(1) + p(g \mid 2)\Pr(2)} \\
&= \frac{1}{1 + p(g \mid 2)\Pr(2)/(p(g \mid 1)\Pr(1))} \\
&= \frac{1}{1 + \exp\left(-\frac{1}{2}[\|g - \mu_2\|^2 - \|g - \mu_1\|^2]\right)(\Pr(2)/\Pr(1))}.
\end{aligned}$$

通过代换
$$e^{-a} = \Pr(2)/\Pr(1)$$

我们得到
$$\begin{aligned}
\Pr(1 \mid g) &= \frac{1}{1 + \exp\left(-\frac{1}{2}[\|g - \mu_2\|^2 - \|g - \mu_1\|^2] - a\right)} \\
&= \frac{1}{1 + \exp(-w^\top g - w_0)} \\
&= \frac{1}{1 + e^{-I(g)}} = f(g).
\end{aligned}$$

> *对于所谓的*深度学习*神经网络，这有时可能是一个缺点，因此更倾向于使用替代方案，如修正线性单元（ReLU）。此外，突触权重初始化变得至关重要；参见 Géron (2023) 和第 6.5.4 节。

在上面的第二个等式中，我们进行了额外的代换

$$w = \mu_1 - \mu_2$$
$$w_0 = -\frac{1}{2}\|\mu_1\|^2 + \frac{1}{2}\|\mu_2\|^2 + a.$$

因此，我们期望神经元的输出信号 $f(g)$ 不仅能区分两个类别，而且还能近似后验类别成员概率 $\Pr(1 \mid g)$。

![](img/906c77cfcabe075f5091d91461511e4a_275_0.png)

**图 6.10**
单层神经网络。

将线性判别式从两个类别扩展到 $K$ 个类别是直接的，并导致图 6.10 中的*单层神经网络*。有 $K$ 个神经元（右侧的圆圈），每个神经元计算自己的判别式

$$n_j(g) = f(I_j(g)), \quad j = 1 \dots K.$$

观测值 $g$ 被分配到其神经元产生最大输出信号的类别，即

$$k = \arg \max_j n_j(g).$$

每个神经元与一个突触权重向量 $w_j$ 相关联，从现在起我们将理解为包括偏置权重 $w_0$。因此，对于第 $j$ 个神经元，

$$w_j = (w_{0j}, w_{1j} \dots w_{Nj})^\top,$$

对于整个网络，

$$W = (w_1, w_2 \dots w_K) = \begin{pmatrix} w_{01} & w_{02} & \cdots & w_{0K} \\ w_{11} & w_{12} & \cdots & w_{1K} \\ \vdots & \vdots & \ddots & \vdots \\ w_{N1} & w_{N2} & \cdots & w_{NK} \end{pmatrix}, \quad (6.25)$$

我们称之为神经元层的*突触权重矩阵*。

### 6.5.1 神经网络分类器

单层网络在处理分类任务时能力相当有限。事实上，只有所谓的*线性可分*问题——即训练观测样本的类别可以被超平面完全分开——才能被完全解决；参见练习3。另一方面，仅增加一层处理神经元的网络，只要第一层（或*隐藏层*）的输出是非线性的，就可以任意精度逼近任何给定的决策边界（Bishop, 1995; Müller et al., 2001）。输入数据通过隐藏层被变换到一个更高维的函数空间，在这个空间中问题变得线性可分。这也是设计*支持向量机*（Belousov et al., 2002）所采用的策略，我们稍后会看到。

因此，我们将基于图6.11所示的两层前馈架构来构建一个分类器。对于第$\nu$个训练像素，网络的输入是$(N + 1)$维（带偏置的）观测向量

$$g(\nu) = (1, g_1(\nu) \dots g_N(\nu))^\top.$$

该输入同时被分发到隐藏层的$L$个神经元。这些神经元依次确定一个$(L + 1)$维的中间输出向量（为下一层添加了偏置输入）

$$n(\nu) = (1, n_1(\nu) \dots n_L(\nu))^\top$$

其中$n_j(\nu)$是

$$f(I_j^h(g(\nu))), \quad j = 1 \dots L.$$

的简写。在此表达式中，隐藏神经元的激活值$I_j^h$由下式给出

$$I_j^h(g(\nu)) = w_j^{h\top} g(\nu),$$

其中向量$w_j^h$是隐藏层第$j$个神经元的权重向量，

$$w_j^h = (w_{0j}^h, w_{1j}^h \dots w_{Nj}^h)^\top.$$

根据具有公式(6.25)形式的隐藏权重矩阵$W^h$，即

$$W^h = (w_1^h, w_2^h \dots w_L^h),$$

我们可以用向量符号更紧凑地写出所有这些：

$$n(\nu) = \left( f(W^{h\top} g(\nu)) \right). \quad (6.26)$$

这里我们只需将向量$v$的逻辑函数$f(v)$解释为$v$各分量逻辑函数的向量。

然后，向量$n(\nu)$以相同方式馈送到*输出层*及其相关的输出权重矩阵

$$W^o = (w_1^o, w_2^o \dots w_K^o),$$

输出信号$m(\nu)$的计算方式与公式(6.26)相同：

$$m(\nu) = f(W^{o\top} n(\nu)). \quad (6.27)$$

然而，这最后一个公式并不完全令人满意。根据我们之前的考虑，我们希望将网络输出解释为类别成员概率。这意味着我们必须确保

$$0 \le m_k(\nu) \le 1, \quad k = 1 \dots K,$$

并且，此外，

$$\sum_{k=1}^{K} m_k(\nu) = 1.$$

逻辑函数$f$满足第一个条件，但没有理由认为第二个条件会被满足。然而，可以通过对输出神经元使用一种称为*softmax*（Bridle, 1990）的改进逻辑激活函数来强制满足它。softmax函数定义为

$$m_k(\nu) = \frac{e^{I_k^o(\mathbf{n}(\nu))}}{e^{I_1^o(\mathbf{n}(\nu))} + e^{I_2^o(\mathbf{n}(\nu))} + \dots + e^{I_K^o(\mathbf{n}(\nu))}}, \quad (6.28)$$

其中

$$I_k^o(\mathbf{n}(\nu)) = \mathbf{w}_k^{o\top} \mathbf{n}(\nu), \quad k = 1 \dots K, \quad (6.29)$$

并且显然保证了输出信号之和为1。

公式(6.26)、(6.28)和(6.29)现在提供了图6.10所示神经网络分类器的完整数学表示。事实证明，它确实是一个非常有用的分类器。引用Bishop (1995)的话：

> ... [两层前馈]网络可以任意精度逼近从一个有限维空间到另一个有限维空间的任何连续函数映射，只要隐藏单元的数量[L]足够大。... 这个结果的一个重要推论是，在分类问题的背景下，具有S型非线性和两层权重的网络可以以任意精度逼近任何决策边界。... 更一般地说，此类网络逼近一般光滑函数的能力使它们能够建模类别成员的后验概率。

Python对象类Ffn（其摘录见清单6.3）反映了图6.10的网络架构。它将构成下面开发的反向传播训练算法实现的基础，也构成附录B中描述的更高效训练算法的基础。

**清单6.3：** 一个前馈神经网络类（摘自Python模块auxil.supervisedclass.py）。

```python
class Ffn(object):
    '''Base Class for Neural Net Classifiers'''
    def __init__(self,Gs,ls,Ls,epochs,validate):
        # setup the network architecture
        self._L = Ls[0]
        self._m,self._N = Gs.shape
        self._K = ls.shape[1]
        self._epochs = epochs
        # biased input as column vectors
        Gs = np.mat(Gs).T
        self._Gs = np.vstack((np.ones(self._m),Gs))
        # biased output vector from hidden layer
        self._n = np.mat(np.zeros(self._L+1))
        # labels as column vectors
        self._ls = np.mat(ls).T
        if validate:
            # split into train and validate sets
            self._m = self._m//2
            self._Gsv = self._Gs[:,self._m:]
            self._Gs = self._Gs[:,:self._m]
            self._lsv = self._ls[:,self._m:]
            self._ls = self._ls[:,:self._m]
        else:
            self._Gsv = self._Gs
            self._lsv = self._ls
        # weight matrices
        self._Wh=np.mat(np.random. \
                        random((self._N+1,self._L)))-0.5
        self._Wo=np.mat(np.random. \
                        random((self._L+1,self._K)))-0.5

    def forwardpass(self,G):
        # forward pass through the network
        expnt = self._Wh.T*G
        self._n = np.vstack((np.ones(1),1.0/ \
                            (1+np.exp(-expnt))))
        # softmax activation
        I = self._Wo.T*self._n
        A = np.exp(I-max(I))
        return A/np.sum(A)
```

### 6.5.2 代价函数

我们尚未考虑突触权重的正确选择，即如何训练神经网络分类器。如第6.3.2节所述，训练数据最方便地表示为标记对的集合

$$\mathcal{T} = \{(\mathbf{g}(\nu), \boldsymbol{\ell}(\nu)) \mid \nu = 1 \dots m\},$$

其中标签

$$\boldsymbol{\ell}(\nu) = (0 \dots 0, 1, 0 \dots 0)^\top$$

是一个$K$维列向量，除第$k$个位置为“1”以表示$\mathbf{g}(\nu)$属于类别$k$外，其余均为零。

在关于训练数据分布的某些假设下，二次代价函数

$$E(\boldsymbol{W}^h, \boldsymbol{W}^o) = \frac{1}{2} \sum_{\nu=1}^m \|\boldsymbol{\ell}(\nu) - \boldsymbol{m}(\nu)\|^2 \qquad (6.30)$$

可以作为前馈网络的训练准则（练习4）。网络权重$\boldsymbol{W}^h$和$\boldsymbol{W}^o$必须被调整以最小化$E$。这种最小化显然会倾向于使网络在接收到类别$k = 1$的训练观测$\boldsymbol{g}(\nu)$时产生输出信号

$$\boldsymbol{m} = (1, 0 \dots 0 \dots 0)^\top$$

对于其他类别也类似。

当然，这正是我们希望它做的。然而，对于分类问题，一个更合适的代价函数可以通过概率论证获得，即最大似然准则：选择突触权重以最大化观测到训练数据的概率。观测到训练样本$(\boldsymbol{g}(\nu), \boldsymbol{\ell}(\nu))$的联合概率为

$$\mathrm{Pr}(\boldsymbol{g}(\nu), \boldsymbol{\ell}(\nu)) = \mathrm{Pr}(\boldsymbol{\ell}(\nu) \mid \boldsymbol{g}(\nu))\mathrm{Pr}(\boldsymbol{g}(\nu)), \qquad (6.31)$$

其中我们使用了公式(2.63)。如前所述，神经网络近似后验类别成员概率$\mathrm{Pr}(\boldsymbol{\ell}(\nu) \mid \boldsymbol{g}(\nu))$。事实上，这个概率可以直接用网络输出信号表示为

$$\mathrm{Pr}(\boldsymbol{\ell}(\nu) \mid \boldsymbol{g}(\nu)) = \prod_{k=1}^K [m_k(\boldsymbol{g}(\nu))]^{\ell_k(\nu)}. \qquad (6.32)$$

为了理解这一点，考虑$\boldsymbol{\ell} = (1, 0 \dots 0)^\top$的情况。那么，根据公式(6.32)，

$$\mathrm{Pr}((1, 0 \dots 0)^\top \mid \boldsymbol{g}) = m_1(\boldsymbol{g})^1 \cdot m_2(\boldsymbol{g})^0 \cdots m_K(\boldsymbol{g})^0 = m_1(\boldsymbol{g}),$$

这正是$\boldsymbol{g}$属于类别1的概率，符合预期。现在，将公式(6.32)代入公式(6.31)，我们因此希望最大化

$$\mathrm{Pr}(\boldsymbol{g}(\nu), \boldsymbol{\ell}(\nu)) = \prod_{k=1}^K [m_k(\boldsymbol{g}(\nu))]^{\ell_k(\nu)}\mathrm{Pr}(\boldsymbol{g}(\nu)).$$

取对数，丢弃与突触权重无关的项，对所有训练数据求和并改变符号，我们看到这等价于最小化分类交叉熵代价函数

$$E(\boldsymbol{W}^h, \boldsymbol{W}^o) = -\sum_{\nu=1}^m \sum_{k=1}^K \ell_k(\nu) \log[m_k(\boldsymbol{g}(\nu))] \qquad (6.33)$$

关于突触权重参数；与公式(2.113)比较。

### 6.5.3 反向传播

代价函数（公式 6.33）的最小值可以通过多种搜索算法找到，其中*反向传播*无疑是最著名且应用最广泛的方法。现代神经网络库如 TensorFlow/Keras 或 PyTorch 通过所谓的*自动微分*，以及在可用时利用并行架构（例如 GPU）来非常高效地实现反向传播。当将这些库集成到应用程序中时，它们往往带有一种“黑箱”的感觉。因此，详细推导单隐藏层梯度下降反向传播的数学过程可能是值得的。在此过程中，我们还将提及*缩放共轭梯度*和*卡尔曼滤波器*训练作为梯度下降方法的高效替代方案，但将其推导过程保留在附录中。* 在下一节中，我们将把注意力转向使用 TensorFlow 和 Keras 的自动化方法。

我们的出发点是交叉熵的所谓*局部版本*，即公式 (6.33)：

$$E(\boldsymbol{W}^h, \boldsymbol{W}^o, \nu) = -\sum_{k=1}^K \ell_k(\nu) \log[m_k(\boldsymbol{g}(\nu))], \quad \nu = 1 \dots m.$$

这仅仅是单个训练样本的代价函数。如果我们在计算的每一步中都能使其变小，并按顺序或随机地遍历所有可用的训练对，那么我们显然也在最小化整体的代价函数。使用缩写 $m_k(\nu) = m_k(\boldsymbol{g}(\nu))$，局部代价函数可以写得更紧凑一些：

$$E(\nu) = -\sum_{k=1}^K \ell_k(\nu) \log[m_k(\nu)].$$

这里代价函数对突触权重的依赖也是隐含的。更紧凑地，它可以表示为向量形式的内积：

$$E(\nu) = -\boldsymbol{\ell}(\nu)^\top \log[\boldsymbol{m}(\nu)]. \qquad (6.34)$$

那么我们的问题就是最小化公式 (6.34) 关于突触权重的值，这些权重是矩阵 $\boldsymbol{W}^h$ 的 $(N + 1) \times L$ 个元素和 $\boldsymbol{W}^o$ 的 $(L + 1) \times K$ 个元素。让我们考虑以下算法：

*算法*（随机梯度下降 (SGD) 或反向传播）

1.  用例如正态分布的随机数初始化突触权重，并将 $\nu$ 设置为区间 $[1, m]$ 中的一个随机整数。

软件提供了使用任何这些分析算法训练的前馈神经网络进行监督分类的 *Python 脚本*。

2.  选择训练对 $(g(\nu), \ell(\nu))$ 并确定网络的输出响应 $m(\nu)$。

3.  对于 $k = 1 \dots K$ 和 $j = 0 \dots L$，将 $w_{jk}^o$ 替换为 $w_{jk}^o - \eta \frac{\partial E(\nu)}{\partial w_{jk}^o}$。

4.  对于 $j = 1 \dots L$ 和 $i = 0 \dots N$，将 $w_{ij}^h$ 替换为 $w_{ij}^h - \eta \frac{\partial E(\nu)}{\partial w_{ij}^h}$。

5.  如果 $\sum_{\nu} E(\nu)$ 不再显著变化，则停止；否则，将 $\nu$ 设置为 $[1, m]$ 中的一个新的随机整数，并转到步骤 2。

该算法在训练数据中随机跳跃，在每一步减少局部代价函数。这种减少是通过改变每个突触权重 $w$ 来实现的，改变量与局部代价函数相对于该权重参数的负斜率 $-\partial E(\nu)/\partial w$ 成正比，当整体代价函数（公式 6.33）无法再减小时停止。比例常数 $\eta$ 被称为网络的*学习率*。该算法仅利用代价函数相对于突触权重参数的一阶导数，属于*梯度下降*方法类。

为了实现该算法，需要 $E(\nu)$ 相对于突触权重的偏导数。让我们从输出神经元开始，它们生成 softmax 输出信号：

$$m_k(\nu) = \frac{e^{I_k^o(\nu)}}{e^{I_1^o(\nu)} + e^{I_2^o(\nu)} + \dots + e^{I_K^o(\nu)}}, \quad (6.35)$$

其中

$$I_k^o(\nu) = \boldsymbol{w}_k^{o\top} \boldsymbol{n}(\nu).$$

我们希望确定（反向传播算法的步骤 3）

$$\frac{\partial E(\nu)}{\partial w_{jk}^o}, \quad j = 0 \dots L, \ k = 1 \dots K.$$

回顾第 1 章中向量微分的规则并应用链式法则，我们得到：

$$\frac{\partial E(\nu)}{\partial \boldsymbol{w}_k^o} = \frac{\partial E(\nu)}{\partial I_k^o(\nu)} \frac{\partial I_k^o(\nu)}{\partial \boldsymbol{w}_k^o} = -\delta_k^o(\nu) \boldsymbol{n}(\nu), \quad k = 1 \dots K, \quad (6.36)$$

其中我们引入了量 $\delta_k^o(\nu)$，其定义为：

$$\delta_k^o(\nu) = -\frac{\partial E(\nu)}{\partial I_k^o(\nu)}. \quad (6.37)$$

这是局部代价函数相对于第 $k$ 个输出神经元激活值的负变化率。

再次应用链式法则并使用公式 (6.34) 和 (6.35)，

$$-\delta_k^o(\nu) = \frac{\partial E(\nu)}{\partial I_k^o(\nu)} = \sum_{k'=1}^K \frac{\partial E(\nu)}{\partial m_{k'}(\nu)} \frac{\partial m_{k'}(\nu)}{\partial I_k^o(\nu)}$$
$$= \sum_{k'=1}^K -\frac{\ell_{k'}(\nu)}{m_{k'}(\nu)} \left( \frac{e^{I_{k'}^o(\nu)} \delta_{kk'}}{\sum_{k''=1}^K e^{I_{k''}^o(\nu)}} - \frac{e^{I_{k'}^o(\nu)} e^{I_k^o(\nu)}}{(\sum_{k''=1}^K e^{I_{k''}^o(\nu)})^2} \right).$$

这里，$\delta_{kk'}$ 由下式给出：

$$\delta_{kk'} = \begin{cases} 0 & \text{if } k \neq k' \\ 1 & \text{if } k = k'. \end{cases}$$

继续，利用公式 (6.35)，

$$-\delta_k^o(\nu) = \sum_{k'=1}^K -\frac{\ell_{k'}(\nu)}{m_{k'}(\nu)} m_k(\nu) (\delta_{kk'} - m_{k'}(\nu))$$
$$= -\ell_k(\nu) + m_k(\nu) \sum_{k'=1}^K \ell_{k'}(\nu).$$

但最后这个对标签 $\ell(\nu)$ 的 $K$ 个分量的求和正好等于 1，因此我们有：

$$-\delta_k^o(\nu) = -\ell_k(\nu) + m_k(\nu), \quad k = 1 \dots K,$$

这可以写成 $K$ 分量向量的形式：

$$\delta^o(\nu) = \ell(\nu) - \boldsymbol{m}(\nu). \tag{6.38}$$

因此，从公式 (6.36) 出发，我们可以将反向传播算法的第三步表示为矩阵方程的形式（参见练习 6）：

$$\boldsymbol{W}^o(\nu + 1) = \boldsymbol{W}^o(\nu) + \eta \boldsymbol{n}(\nu) \delta^o(\nu)^\top. \tag{6.39}$$

这里 $\boldsymbol{W}^o(\nu + 1)$ 表示第 $\nu$ 个训练对*之后*更新的突触权重矩阵。注意公式 (6.39) 右边的第二项是一个外积，产生一个维度为 $(L + 1) \times K$ 的矩阵，因此与 $\boldsymbol{W}^o(\nu)$ 的维度匹配。

对于隐藏层权重，算法的步骤 4，我们类似地进行：

$$\frac{\partial E(\nu)}{\partial w_j^h} = \frac{\partial E(\nu)}{\partial I_j^h(\nu)} \frac{\partial I_j^h(\nu)}{\partial w_j^h} = -\delta_j^h(\nu) g(\nu), \quad j = 1 \dots L, \tag{6.40}$$

其中 $\delta_j^h(\nu)$ 是局部代价函数相对于第 $j$ 个隐藏神经元激活值的负变化率：

$$\delta_j^h(\nu) = -\frac{\partial E(\nu)}{\partial I_j^h(\nu)}.$$

再次应用链式法则：

$$-\delta_j^h(\nu) = \sum_{k=1}^K \frac{\partial E(\nu)}{\partial I_k^o(\nu)} \frac{\partial I_k^o(\nu)}{\partial I_j^h(\nu)} = -\sum_{k=1}^K \delta_k^o(\nu) \frac{\partial I_k^o(\nu)}{\partial I_j^h(\nu)}$$
$$= -\sum_{k=1}^K \delta_k^o(\nu) \frac{\partial \boldsymbol{w}_k^{o\top} \boldsymbol{n}(\nu)}{\partial I_j^h(\nu)} = -\sum_{k=1}^K \delta_k^o(\nu) \boldsymbol{w}_k^{o\top} \frac{\partial \boldsymbol{n}(\nu)}{\partial I_j^h(\nu)}.$$

在最后一个偏导数中，由于 $I_j^h(\nu) = \boldsymbol{w}_j^{h\top} \boldsymbol{g}(\nu)$，只有第 $j$ 个隐藏神经元的输出是 $I_j^h(\nu)$ 的函数。因此，

$$\delta_j^h(\nu) = \sum_{k=1}^K \delta_k^o(\nu) w_{jk}^o \frac{\partial n_j(\nu)}{\partial I_j^h(\nu)}. \qquad (6.41)$$

回想一下，我们简单网络中的隐藏单元使用逻辑激活函数：

$$n_j(I_j^h) = f(I_j^h) = \frac{1}{1 + e^{-I_j^h}}.$$

该函数的导数为：

$$\frac{\partial n_j(x)}{\partial x} = n_j(x)(1 - n_j(x)).$$

因此，我们可以将公式 (6.41) 写为：

$$\delta_j^h(\nu) = \sum_{k=1}^K \delta_k^o(\nu) w_{jk}^o n_j(\nu)(1 - n_j(\nu)), \quad j = 1 \dots L,$$

或更紧凑地写成矩阵方程：

$$\begin{pmatrix} 0 \\ \delta^h(\nu) \end{pmatrix} = \boldsymbol{n}(\nu) \cdot (\mathbf{1} - \boldsymbol{n}(\nu)) \cdot (\boldsymbol{W}^o \delta^o(\nu)). \qquad (6.42)$$

点号旨在表示简单的逐分量（所谓的 *Hadamard*）乘法。该方程必须以这种相当笨拙的方式书写，因为右边的表达式有 $L+1$ 个分量。这也明确表明了 $1 - n_0(\nu) = 0$。公式 (6.42) 是“反向传播”一词的由来，因为它将代价函数相对于输出激活值的负变化率 $\delta^o(\nu)$ 反向传播通过网络，以确定相对于隐藏激活值的负变化率 $\delta^h(\nu)$。

最后，利用公式 (6.40)，我们得到反向传播算法步骤 4 的更新规则：

$$\boldsymbol{W}^h(\nu + 1) = \boldsymbol{W}^h(\nu) + \eta \boldsymbol{g}(\nu) \delta^h(\nu)^\top. \qquad (6.43)$$

## 神经网络

清单 6.4：一个使用反向传播训练的前馈神经网络类（摘自 Python 模块 `auxil.supervisedclass.py`）。

```python
class Ffnbp(Ffn):
    '''Ordinary Backpropagation Neural Net Classifier'''
    def __init__(self,Gs,ls,Ls,epochs=100,valid=False):
        Ffn.__init__(self,Gs,ls,Ls,epochs,valid)

    def train(self):
        eta = 0.01
        alpha = 0.9
        maxitr = self._epochs*self._m
        inc_o1 = 0.0
        inc_h1 = 0.0
        epoch = 0
        cost = []
        costv = []
        itr = 0
        try:
            while itr<maxitr:
                # select train example pair at random
                nu = np.random.randint(0,self._m)
                x = self._Gs[:,nu]
                ell = self._ls[:,nu]
                # send it through the network
                m = self.forwardpass(x)
                # determine the deltas
                d_o = ell - m
                d_h = np.multiply(np.multiply(self._n,
                    (1-self._n)),(self._Wo*d_o))[1::]
                # update synaptic weights
                inc_o = eta*(self._n*d_o.T)
                inc_h = eta*(x*d_h.T)
                self._Wo += inc_o + alpha*inc_o1
                self._Wh += inc_h + alpha*inc_h1
                inc_o1 = inc_o
                inc_h1 = inc_h
                # record cost function
                if itr % self._m == 0:
                    cost.append(self.cost())
                    costv.append(self.costv())
                    epoch += 1
                itr += 1
        except Exception as e:
            print ('Error: %s'%e)
            return None
        return (np.array(cost),np.array(costv))
```

选择合适的学习率 $\eta$ 是个难题：较小的值意味着收敛缓慢，而较大的值会导致振荡。通过一个额外的、纯粹启发式的参数——*动量*，可以取得一些改进，该参数在当前迭代中保留了先前权重增量的一部分。方程 (6.39) 被替换为

$$\boldsymbol{W}^o(\nu + 1) = \boldsymbol{W}^o(\nu) + \Delta^o(\nu) + \alpha \Delta^o(\nu - 1), \quad (6.44)$$

其中 $\Delta^o(\nu) = \eta \, \boldsymbol{n}(\nu) \delta^{o\top}(\nu)$，$\alpha$ 是动量参数。一个类似的表达式替换了方程 (6.43)。在练习 8 中，要求读者证明，在代价函数 $\Delta^o(\nu + 1) = \Delta^o(\nu)$ 的恒定梯度扩展区域中，动量将以 $1/(1 - \alpha)$ 的因子提高收敛速度。反向传播参数的典型选择是 $\eta = 0.01$ 和 $\alpha = 0.9$。

清单 6.4 展示了对象类 `Ffnbp(Ffn)` 的部分代码，它扩展了清单 6.3 的 `Ffn(object)` 类以实现 SGD 反向传播算法。它列出了 `train()` 方法的代码，该代码与上面推导的方程紧密对应。图 6.12 显示了使用梯度下降训练 1000 个 *epoch*（即遍历完整训练集 1000 次，或 $1000 \times 4774 \approx 5 \times 10^6$ 个训练样本）的局部交叉熵代价函数。

与附录 B 中描述的效率高得多的缩放共轭梯度训练算法相比，我们的梯度下降反向传播实现（最小化局部代价函数方程 (6.34)）的缺点在直接比较中显而易见。首先，使用标志 `-a` 设置为 3 表示梯度下降反向传播，`-e 1000` 表示 1000 个 epoch，`-L [10]` 表示一个包含 10 个神经元的隐藏层：

```
Training with NNet(Backprop)
reading training data...
training on 4798 pixel vectors...
classes: ['WASSER_[BL', ... 'TAGEBAU_[W']
elapsed time 491.03439497947693
classifying...
row: 0
row: 100
row: 200
...
```

而使用缩放共轭梯度（`-a 4`）：

```
Training with NNet(Congrad)
reading training data...
training on 4798 pixel vectors...
classes: ['WASSER_[BL', ... 'TAGEBAU_[W']
elapsed time 5.62642502784729
classifying...
row: 0
row: 100
row: 200
...
```

我们实现了大约 90 倍的训练时间改进。这种差异部分源于缩放共轭梯度算法本身的效率，也因为该算法最小化的是全局代价函数方程 (6.33)，而不是我们迄今为止为演示目的而偏好的局部版本。卡尔曼滤波训练的加速比约为 15 倍，这是由于其极快的收敛速度（少于 10 个 epoch，参见附录 B 和配套的 Jupyter notebook）。

**图 6.12**
梯度下降反向传播的局部交叉熵随训练 epoch 变化的函数。

### 6.5.4 深度学习网络

我们目前（公元 2025 年）所经历的对人工智能兴趣的惊人复兴，归功于所谓的*深度学习神经网络*（DNNs）在应用于非常大的数据集时取得的——有时是惊人的——成功。本质上，人们使用具有不同架构的网络，其共同特点是拥有许多隐藏层和相应非常多的自由参数。训练时间，十年前还是令人望而却步的，现在由于现代并行计算技术（如 GPU 处理（CUDA））以及专门优化的软件（如 TensorFlow 或 PyTorch）而变得可以接受。遥感界也可以说“加入了潮流”，涌现出大量深度学习应用，无论是已实现的还是设想中的；早期概述参见 Zhu 等人 (2017)，以及第 7 章第 7.6 节。同样，GEE 开发团队正在逐步将 DNN 功能与 GEE API 接口对接。

在第 7 章中，我们将探讨使用*卷积神经网络*进行遥感图像的对象分类。但在本章中，在我们相对有限的基于像素的图像分类领域，深度学习范式相当于增加图 6.10 中前馈网络的神经元数量和/或隐藏层数量，希望它能更好地学习潜在的概率分布。从第 6.5.3 节的数学推导中可能显而易见，将输出神经元权重的变化率向后传播到两个或更多隐藏层的解析表达式会变得相当复杂，如果我们使用附录 B 中更复杂的训练方法之一，则更是如此。TensorFlow 平台通过提供一个非常简洁的数组传播框架¹ 来克服这种复杂性，该框架利用了*自动微分*的数值技术；参见 Rall (1981) 和 Géron (2023)，附录 D。这极大地简化并加速了网络训练所需的计算。此外，对行为良好的激活函数的要求可以放宽，转而使用更高效但并非处处可微的激活函数。*Keras* 是一个用 Python 编写的深度学习 API，可以在 TensorFlow 或 PyTorch 之上运行，我们将在这里使用它来非常优雅地表示具有任意数量隐藏层的 FFN。

一个具有 *L* 个密集隐藏层的前馈神经网络分类器在对象类 `Dnn_keras()` 中编写，见清单 6.5。我们利用了用于多层前馈网络的高级类 `tf.keras.Sequential()`。除了为隐藏层选择的激活函数（即 ReLU 或修正线性单元）外，代码是不言自明的。关于 ReLU，引用 Géron (2023)：

> *ReLU(z)* 函数是连续的，但不幸的是在 *z = 0* 处不可微（斜率突然变化，这可能导致梯度下降来回跳动），并且其导数在 *z < 0* 时为 0。然而，在实践中它效果非常好，并且具有计算速度快的优势，因此已成为默认选择。

*有关更最新的概述，包括将 GEE 与托管在 Vertex AI 上的大规模机器学习模型对接，请参见 https://developers.google.com/earth-engine/guides/machine-learning。

¹ TensorFlow 和 PyTorch 中的“张量”只是多维数组。术语张量更深层的数学/物理意义，例如作为与坐标系无关的量，在此并不起作用。

清单 6.5：一个用于深度学习神经网络的类（摘自 Python 模块 `supervisedclass.py`）。

```python
class Dnn_keras(object):
    '''TensorFlow (Keras) Dnn classifier,'''
    def __init__(self,Gs,ls,Ls,epochs=100):
        # setup the network architecture
        self._Gs = Gs
        n_classes = ls.shape[1]
        self._labels = ls
        self._epochs = epochs
        self._dnn = tf.keras.Sequential()
        # hidden layers
        for L in Ls:
            self._dnn \
                .add(layers.Dense(L, 'relu'))
        # output layer
        self._dnn \
            .add(layers.Dense(n_classes, 'softmax'))
        # initialize
        self._dnn.compile(
            optimizer=tf.keras.optimizers.SGD(0.01),
            loss='categorical_crossentropy')

    def train(self):
        try:
            self._dnn.fit(self._Gs,self._labels,
                    epochs=self._epochs,verbose=0)
            return True
        except Exception as e:
            print ('Error: %s'%e )
            return None

    def classify(self,Gs):
        # predict new data
        Ms = self._dnn.predict(Gs)
        cls = np.argmax(Ms,1)+1
        return (cls,Ms)
```

我们现在将 `Dnn_keras()` 类实例化为一个具有三个隐藏层的前馈神经网络，并在我们的 ASTER 图像上对其进行训练，这存在相当大的过拟合风险；参见下一节。下面的标志 `-a 6` 选择了 DNN 分类器：

```
run scripts/classify -p [1,2,3,4,5] -a 6 -e 1000 \
    -L [10,10,10] imagery/AST_20070501_pca.tif
    imagery/train.shp
```

使用 Dnn(tensorflow) 进行训练

```
reading training data...
training on 4798 pixel vectors...
classes: ['WASSER [BL', ... , 'TAGEBAU [W']
elapsed time 191.424
classifying...
...
elapsed time 19.486
thematic map written to:
    imagery/AST_20070501_pca_class.tif
```

由于现在有三个隐藏层，训练时间是缩放共轭梯度算法的 30 多倍。如果安装了并行计算硬件，例如 TensorFlow 可以利用的 GPU 处理器，效率将大大提高。分类精度是否因网络深度的增加而受益，将在下一章讨论。

### 6.5.5 过拟合与泛化

神经网络（以及其他学习算法）应用中一个根本且被广泛讨论的困境是*过拟合*问题。归结到本质，问题是：“多少个隐藏神经元才足够？”图 6.11 中网络输出层的神经元数量由训练类别数决定。隐藏层的数量则完全不确定。如果选择的隐藏神经元“太少”（因此突触权重也太少），分类可能不是最优的：可调参数数量不足，无法解析训练数据的类别结构。另一方面，如果选择的隐藏神经元“太多”，并且训练数据具有较大的噪声方差，网络可能会过度拟合数据，包括其详细的随机结构。这种详细结构是所选特定训练样本的特征，而不是网络应学习的底层类别分布的特征。这就是所谓的过拟合。无论哪种情况，网络泛化到未知输入的能力都会受损。可以在 Hertz 等人 (1991) 的第 6 章和 Bishop (1995) 的第 9 章中找到关于该主题的精彩讨论，其中介绍了正则化技术来惩罚过拟合。或者，可以应用*增长*和*剪枝*算法，在训练过程中优化网络架构。一个流行的增长算法是 Fahlman 和 LeBiere (1990) 的*级联相关神经网络*。

我们在此将讨论限制在一种解决方案，该方案预设了一个过维度的网络，即具有过多隐藏权重的网络，以及第二个数据集的可用性，该数据集通常被称为*验证*数据集。附录 C 中记录的 Python 脚本 `classify.py` 中的一个选项允许将训练数据分成两半，因此一半数据被保留用于验证目的。（如果测试数据被保留，那么训练数据集将是其原始大小的三分之一。）两半数据仍然代表类别分布，并且在统计上是独立的。在训练阶段（仅使用训练数据进行），会显示使用训练数据和验证数据计算的成本函数。过拟合的迹象是训练成本函数持续下降，同时验证成本函数逐渐增加或停滞。图 6.13 显示了一个相当典型的例子，针对 20 个隐藏神经元和 10,000 个周期（使用缩放共轭梯度算法的训练时间为 6 分钟）。验证成本函数从大约 3000 个周期开始逐渐饱和并增加，同时训练成本持续缓慢下降，这表明存在过拟合：网络正在学习训练数据的详细结构，而没有提高其泛化能力，或者以牺牲泛化能力为代价。因此，当上方曲线停止下降时（所谓的*早停*），算法应该停止。

在第 7 章中，我们将看到如何将神经网络的泛化能力与我们之前开发的最大似然和高斯核分类器，以及支持向量机（下一节的主题）和随机森林分类器（第 7 章）进行比较。

## 6.6 支持向量机

让我们回到由公式 (6.24) 给出的用于两类问题的简单线性判别函数 $I(g)$，约定权重向量不包括偏置项，即

$I(g) = w^\top g(\nu) + w_0,$

其中

$w = (w_1 \dots w_N)^\top$

训练观测值为

$g(\nu) = (g_1(\nu) \dots g_N(\nu))^\top,$

对应的（这次是标量）标签为

$\ell(\nu) \in \{0, 1\}, \quad \nu = 1 \dots m.$

用于在两类上训练此判别器的二次成本函数为

$E(w) = \frac{1}{2} \sum_{\nu=1}^{m} (w^\top g(\nu) + w_0 - \ell(\nu))^2.$

这个表达式本质上与公式 (6.30) 相同，当它针对单个神经元的情况写出时。训练图 6.9 中的神经元以区分两类，意味着找到使上述成本函数最小化的权重参数。这可以通过使用梯度下降方法来完成，或者更有效地使用练习 3(c) 中解释的*感知器算法*。我们将在下文中考虑这种成本函数方法的替代方案。我们描述的方法让人想起第 6.4 节的高斯核方法，因为训练观测值也在分类阶段使用，但正如我们将看到的，并非全部使用。

### 6.6.1 线性可分的类别

首先，将训练观测值重新标记为 $\ell(\nu) \in \{-1, 1\}$，而不是 $\ell(\nu) \in \{0, 1\}$，这样更方便。根据这个约定，乘积

$\ell(\nu)(w^\top g(\nu) + w_0), \quad \nu = 1 \dots m,$

被称为第 $\nu$ 个训练对 $(g(\nu), \ell(\nu))$ 相对于超平面

$I(g) = w^\top g + w_0 = 0$

的*间隔*。

点 $g(\nu)$ 到超平面的垂直距离 $d_{\nu}$，见图 6.14，由下式给出

$$d_{\nu} = \frac{1}{\|\boldsymbol{w}\|}(\boldsymbol{w}^{\top}g(\nu) + w_0). \tag{6.46}$$

也就是说，从图中可以看出，

$$d_{\nu} = \|g(\nu) - g\|,$$

并且，由于 $\boldsymbol{w}$ 垂直于超平面，

$$\boldsymbol{w}^{\top}(g(\nu) - g) = \|\boldsymbol{w}\|\|g(\nu) - g\| = \|\boldsymbol{w}\|d_{\nu}.$$

但上述等式的左边正是

$$\boldsymbol{w}^{\top}(g(\nu) - g) = \boldsymbol{w}^{\top}g(\nu) - \boldsymbol{w}^{\top}g = \boldsymbol{w}^{\top}g(\nu) + w_0,$$

由此得出公式 (6.46)。距离 $d_{\nu}$ 对于超平面上方的点被理解为正，对于超平面下方的点被理解为负。量

$$\gamma_{\nu} = \ell(\nu)d_{\nu} = \frac{1}{\|\boldsymbol{w}\|}\ell(\nu)(\boldsymbol{w}^{\top}g(\nu) + w_0) \tag{6.47}$$

被称为观测值的*几何间隔*。位于超平面上的观测值具有零几何间隔，错误分类的观测值具有负几何间隔，正确分类的观测值具有正几何间隔。

#### 6.6.1.1 原始问题表述

最大间隔问题 (6.48) 可以重新表述如下 (Cristianini and Shawe-Taylor, 2000; Bishop, 2006)。如果我们根据以下方式变换参数

$$\boldsymbol{w} \rightarrow \kappa \boldsymbol{w}, \quad w_0 \rightarrow \kappa w_0$$

其中 $\kappa$ 是某个常数，那么距离 $d_\nu$ 将保持不变，这一点从方程 (6.46) 可以清楚看出。现在让我们选择 $\kappa$，使得对于最接近超平面的训练观测 $\boldsymbol{g}(\nu')$，满足

$$\ell(\nu)(\boldsymbol{w}^\top \boldsymbol{g}(\nu') + w_0) = 1 \quad (6.49)$$

这意味着以下约束条件成立：

$$\ell(\nu)I(\boldsymbol{g}(\nu)) = \ell(\nu)(\boldsymbol{w}^\top \boldsymbol{g}(\nu) + w_0) \geq 1, \quad \nu = 1 \dots m, \quad (6.50)$$

并且根据方程 (6.47)，超平面的几何间隔（所有观测上的最小几何间隔）就是 $\|\boldsymbol{w}\|^{-1}$。对于方程 (6.50) 中等式成立的观测，约束被称为*活跃*的，否则是*不活跃*的。显然，对于 $\boldsymbol{w}, w_0$ 的任何选择，总会至少有一个活跃约束。因此，方程 (6.48) 所表达的问题等价于最大化 $\|\boldsymbol{w}\|^{-1}$，或者更方便地表示为求解

$$\arg \min_{\boldsymbol{w}} \frac{1}{2} \|\boldsymbol{w}\|^2 \qquad (6.51)$$

并满足方程 (6.50) 的约束。这些约束定义了最小化问题的*可行域*。方程 (6.50) 和 (6.51) 共同构成了原始最大间隔问题 (6.48) 的*原始问题表述*。偏置参数 $w_0$ 由约束隐式确定，我们稍后会看到。

#### 6.6.1.2 对偶问题表述

为了求解方程 (6.51)，我们将应用*不等式约束*的拉格朗日形式体系，这是迄今为止我们广泛使用的方法的推广，最早在第 1.6 节引入。Bishop (2006) 的附录 E 和 Cristianini and Shawe-Taylor (2000) 的第 5 章提供了很好的讨论。我们为每个不等式约束引入一个拉格朗日乘子 $\alpha_{\nu}$，得到拉格朗日函数

$$L(\boldsymbol{w}, w_0, \boldsymbol{\alpha}) = \frac{1}{2} \|\boldsymbol{w}\|^2 - \sum_{\nu=1}^m \alpha_{\nu} (\ell(\nu)(\boldsymbol{w}^\top \boldsymbol{g}(\nu) + w_0) - 1), \qquad (6.52)$$

其中 $\boldsymbol{\alpha} = (\alpha_1 \dots \alpha_m)^\top \geq \mathbf{0}$。对 $\boldsymbol{w}$ 和 $w_0$ 进行最小化要求各自的导数设为零：

$$\frac{\partial L}{\partial \boldsymbol{w}} = \boldsymbol{w} - \sum_{\nu} \ell(\nu) \alpha_{\nu} \boldsymbol{g}(\nu) = \mathbf{0}, \qquad (6.53)$$

$$\frac{\partial L}{\partial w_0} = \sum_{\nu} \ell(\nu) \alpha_{\nu} = 0. \qquad (6.54)$$

因此，从方程 (6.53) 得到，

$$\boldsymbol{w} = \sum_{\nu} \ell(\nu) \alpha_{\nu} \boldsymbol{g}(\nu).$$

将其代回方程 (6.52) 并利用方程 (6.54) 得到

$$L(\boldsymbol{w}, w_0, \boldsymbol{\alpha}) = \frac{1}{2} \sum_{\nu \nu'} \ell(\nu) \ell(\nu') \alpha_{\nu} \alpha_{\nu'} (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')) - \sum_{\nu \nu'} \ell(\nu) \ell(\nu') \alpha_{\nu} \alpha_{\nu'} (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')) + \sum_{\nu} \alpha_{\nu} \qquad (6.55)$$

$$= \sum_{\nu} \alpha_{\nu} - \frac{1}{2} \sum_{\nu \nu'} \ell(\nu) \ell(\nu') \alpha_{\nu} \alpha_{\nu'} (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')),$$

其中 $\boldsymbol{w}$ 和 $w_0$ 不再出现。因此我们得到了最小化问题 (6.50) 和 (6.51) 的*对偶问题表述*，即最大化

$$\tilde{L}(\boldsymbol{\alpha}) = \sum_{\nu} \alpha_{\nu} - \frac{1}{2} \sum_{\nu \nu'} \ell(\nu) \ell(\nu') \alpha_{\nu} \alpha_{\nu'} (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')) \qquad (6.56)$$

关于*对偶变量* $\boldsymbol{\alpha} = (\alpha_1 \dots \alpha_m)^\top$，并满足约束

$$\boldsymbol{\alpha} \geq 0,$$
$$\sum_{\nu} \ell(\nu) \alpha_{\nu} = 0. \qquad (6.57)$$

我们必须最大化，因为根据*对偶理论*，$\tilde{L}(\boldsymbol{\alpha})$ 是 $L(\boldsymbol{w}, w_0, \boldsymbol{\alpha})$ 的下界，并且对于我们的问题，

$$\max_{\boldsymbol{\alpha}} \tilde{L}(\boldsymbol{\alpha}) = \min_{\boldsymbol{w}, w_0} L(\boldsymbol{w}, w_0, \boldsymbol{\alpha}),$$

参见例如 Cristianini and Shawe-Taylor (2000) 的第 5 章。我们将在后续内容中看到如何做到这一点；然而，让我们现在假设我们已经找到了最大化 $\tilde{L}(\boldsymbol{\alpha})$ 的解 $\boldsymbol{\alpha}^*$。那么

$$\boldsymbol{w}^* = \sum_{\nu} \ell(\nu) \alpha_{\nu}^* \boldsymbol{g}(\nu)$$

确定了最大间隔超平面，其几何间隔为 $\|\boldsymbol{w}^*\|^{-1}$。为了对新的观测 $\boldsymbol{g}$ 进行分类，我们只需计算

$$I^*(\boldsymbol{g}) = \boldsymbol{w}^{*\top} \boldsymbol{g} + w_0^* = \sum_{\nu} \ell(\nu) \alpha_{\nu}^* (\boldsymbol{g}(\nu)^\top \boldsymbol{g}) + w_0^*, \qquad (6.58)$$

的符号，即确定观测位于超平面的哪一侧。（我们仍然需要 $w_0^*$ 的表达式。这将在下面描述。）请注意，训练阶段（即求解对偶问题 (6.56) 和 (6.57)）以及泛化阶段 (6.58) 都只涉及观测 $\boldsymbol{g}$ 的内积。

#### 6.6.1.3 二次规划与支持向量

方程 (6.56) 和 (6.57) 所表示的优化问题是一个*二次规划问题*，其目标函数 $\tilde{L}(\boldsymbol{\alpha})$ 在对偶变量 $\alpha_{\nu}$ 上是二次的。根据二次规划的 *Karush–Kuhn–Tucker* (KKT) 条件，除了方程 (6.57) 的约束外，还必须满足*互补条件*

$$\alpha_{\nu} (\ell(\nu) I(\boldsymbol{g}(\nu)) - 1) = 0, \quad \nu = 1 \dots m, \qquad (6.59)$$

方程 (6.50)、(6.57) 和 (6.59) 共同构成了解 $\boldsymbol{\alpha} = \boldsymbol{\alpha}^*$ 的*必要且充分条件*。互补条件表明，方程 (6.50) 中的每个约束要么是活跃的，即 $\ell(\nu)I(\boldsymbol{g}(\nu)) = 1$，要么是不活跃的，即 $\ell(\nu)I(\boldsymbol{g}(\nu)) > 1$，在后一种情况下，根据方程 (6.59)，$\alpha_{\nu} = 0$。

当使用方程 (6.58) 对新观测进行分类时，训练观测 $\boldsymbol{g}(\nu)$ 要么满足 $\ell(\nu)I^*(\boldsymbol{g}(\nu)) = 1$，即具有最小间隔（方程 (6.49)），要么根据互补条件 $\alpha_{\nu} = 0$，这意味着它*在分类中不起作用*。具有最小间隔的带标签训练观测被称为*支持向量*（见图 6.15）。在二次规划问题求解后，它们是唯一可能对新数据分类有贡献的观测。

让我们用 $SV$ 表示支持向量的集合。那么根据互补条件 (6.59)，对于 $\nu \in SV$，我们有

$$\ell(\nu) \left( \sum_{\nu' \in SV} \ell(\nu') \alpha_{\nu'}^* (\boldsymbol{g}(\nu')^\top \boldsymbol{g}(\nu)) + w_0^* \right) = 1. \tag{6.60}$$

因此我们可以写出

$$\|\boldsymbol{w}^*\|^2 = \boldsymbol{w}^{*\top} \boldsymbol{w}^* = \sum_{\nu, \nu'} \ell(\nu) \ell(\nu') \alpha_{\nu} \alpha_{\nu'} (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu'))$$

$$= \sum_{\nu \in SV} \alpha_{\nu}^* \left( \ell(\nu) \sum_{\nu' \in SV} \ell(\nu') \alpha_{\nu'}^* (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')) \right),$$

并且，根据方程 (6.60)，

$$\|\boldsymbol{w}^*\|^2 = \sum_{\nu \in SV} \alpha_{\nu}^* (1 - \ell(\nu) w_0^*) = \sum_{\nu \in SV} \alpha_{\nu}^*, \tag{6.61}$$

其中在第二个等式中我们利用了方程 (6.57) 中的第二个约束。因此，最大间隔超平面的几何间隔用对偶变量表示为

$$\|\boldsymbol{w}^*\|^{-1} = \left( \sum_{\nu \in SV} \alpha_{\nu}^* \right)^{-1/2}. \tag{6.62}$$

一旦二次规划问题求解完毕，方程 (6.60) 可用于确定 $w_0^*$，只需选择任意一个 $\nu \in SV$ 即可。Bishop (2006) 建议了一种数值上更稳定的程序：将方程 (6.60) 乘以 $\ell(\nu)$ 并利用 $\ell(\nu)^2 = 1$ 的事实。然后对所有支持向量的方程取平均值，并求解 $w_0^*$ 得到

$$w_0^* = \frac{1}{|SV|} \sum_{\nu \in SV} \left( \ell(\nu) - \sum_{\nu' \in SV} \alpha_{\nu'} \ell(\nu') (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')) \right). \tag{6.63}$$

### 6.6.2 重叠类别

利用目前介绍的SVM形式，可以解决线性可分的两类分类问题。通过即将讨论的核替换，也可以解决非线性可分问题。然而，通常情况下，我们面对的是标签训练数据存在大量重叠的情况，因此完全分离这些数据会导致严重的过拟合。

为了解决这个问题，我们引入与每个训练向量相关的*松弛变量* $\xi_\nu$，使得

$$\xi_\nu = \begin{cases} |\ell(\nu) - I(\mathbf{g}(\nu))| & \text{如果 } \mathbf{g}(\nu) \text{ 位于间隔边界的错误一侧} \\ 0 & \text{其他情况。} \end{cases}$$

这种情况如图6.16所示。方程(6.50)的约束现在变为

$$\ell(\nu)I(\mathbf{g}(\nu)) \geq 1 - \xi_\nu, \quad \nu = 1 \dots m, \tag{6.64}$$

通常被称为*软间隔*约束。

我们的目标仍然是最大化间隔，但要惩罚具有较大 $\xi$ 值的点。因此，我们通过引入正则化项来修改方程(6.51)的目标函数：

$$C \sum_{\nu=1}^m \xi_\nu + \frac{1}{2} \|\mathbf{w}\|^2. \tag{6.65}$$

参数 $C$ 决定了惩罚程度。在最小化这个目标函数时，除了上述不等式约束外，我们还要求

$$\xi_\nu \geq 0, \quad \nu = 1 \dots m.$$

拉格朗日函数现在由下式给出

$$L(\boldsymbol{w}, w_0, \boldsymbol{\alpha}) = \frac{1}{2}\|\boldsymbol{w}\|^2 + C \sum_{\nu=1}^m \xi_{\nu} - \sum_{\nu} \alpha_{\nu} (\ell(\nu)(\boldsymbol{w}^\top \boldsymbol{g}(\nu) + w_0) - 1 + \xi_{\nu}) - \sum_{\nu=1}^m \mu_{\nu} \xi_{\nu}, \tag{6.66}$$

其中 $\mu_{\nu} \geq 0, \nu = 1 \dots m$ 是额外的拉格朗日乘子。将拉格朗日函数对 $\boldsymbol{w}$、$w_0$ 和 $\xi_{\nu}$ 的导数设为零，我们得到

$$\boldsymbol{w} = \sum_{\nu=1}^m \alpha_{\nu} \ell(\nu) \boldsymbol{g}(\nu) \tag{6.67}$$

$$\sum_{\nu=1}^m \alpha_{\nu} \ell(\nu) = 0 \tag{6.68}$$

$$\alpha_{\nu} = C - \mu_{\nu}, \tag{6.69}$$

这导致了对偶形式

$$\tilde{L}(\boldsymbol{\alpha}) = \sum_{\nu} \alpha_{\nu} - \frac{1}{2} \sum_{\nu \nu'} \ell(\nu) \ell(\nu') \alpha_{\nu} \alpha_{\nu'} (\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')). \tag{6.70}$$

这与可分情况下的方程(6.56)相同，只是约束略有不同。由方程(6.69)可知，$\alpha_{\nu} \leq C$，因此

$$0 \leq \alpha_{\nu} \leq C, \quad \nu = 1 \dots m. \tag{6.71}$$

此外，互补条件现在为

$$\alpha_{\nu} (\ell(\nu) I(\boldsymbol{g}(\nu)) - 1 + \xi_{\nu}) = 0 \tag{6.72}$$
$$\mu_{\nu} \xi_{\nu} = 0, \quad \nu = 1 \dots m.$$

方程(6.64)、(6.68)、(6.71)和(6.72)再次成为解 $\boldsymbol{\alpha} = \boldsymbol{\alpha}^*$ 的必要且充分条件。

与之前一样，当使用方程(6.58)对新数据进行分类时，只有支持向量，即 $\alpha_{\nu} > 0$ 的训练观测值，才会起作用。如果 $\alpha_{\nu} > 0$，现在有两种情况需要区分：

- $0 \leq \alpha_{\nu} < C$。那么我们必须有 $\mu_{\nu} > 0$（方程(6.69)），由方程(6.72)中的第二个条件可得 $\xi_{\nu} = 0$。因此，训练向量恰好位于间隔上，对应于可分情况下的支持向量。
- $\alpha_{\nu} = C$。训练向量位于间隔内部，被正确分类（$\xi \leq 1$）或错误分类（$\xi > 1$）。

在求解出 $\boldsymbol{w}^*$ 的二次规划后，我们仍然可以使用方程(6.63)来确定 $w_0^*$，只是集合 $SV$ 必须限制在那些 $0 < \alpha_{\nu} < C$ 的观测值上，即位于间隔上的支持向量。

### 6.6.3 序列最小优化求解

为了训练分类器，我们必须在方程(6.68)和(6.71)给出的边界条件约束下最大化方程(6.70)，这些边界条件定义了问题的可行区域。我们在此概述一种流行的方法，称为*序列最小优化*（SMO）；参见Cristianini和Shawe-Taylor (2000)。在该算法中，选择并调整拉格朗日乘子对（$\alpha_{\nu}, \alpha_{\nu'}$），以在满足约束的同时增加目标函数。（至少需要考虑2个乘子以保证满足等式约束，即方程(6.68)）。SMO方法的优点在于每一步都可以解析地找到最大值，从而实现快速计算。

*算法*（序列最小优化）

1.  设置 $\alpha_{\nu}^{old} = 0, \nu = 1 \dots m$（显然 $\alpha^{old}$ 在可行区域内）。
2.  选择一对拉格朗日乘子，不失一般性地称之为 $\alpha_1$ 和 $\alpha_2$。让所有其他乘子保持固定。
3.  关于 $\alpha_1$ 和 $\alpha_2$ 最大化 $\tilde{L}(\alpha)$。
4.  如果互补条件满足（在某个容差范围内），则停止，否则转到步骤2。

在步骤2中，必须使用启发式规则来选择合适的乘子对。步骤3可以通过最大化二次函数来解析地进行

$$\tilde{L}(\alpha_1, \alpha_2) = \alpha_1 + \alpha_2 - \frac{1}{2}(g(1)^\top g(1))\alpha_1^2 - \frac{1}{2}(g(2)^\top g(2))\alpha_2^2 - \ell_1 \ell_2 \alpha_1 \alpha_2 - \ell_1 \alpha_1 v_1 - \ell_2 \alpha_2 v_2 + \text{常数},$$

其中

$$v_i = \sum_{\nu=3}^{n} \ell(\nu) \alpha_{\nu}^{old} (g(\nu)^\top g(i)), \quad i = 1, 2.$$

最大化是在 $\alpha_1, \alpha_2$ 的可行区域内进行的。等式约束，方程(6.68)，要求

$$\ell_1 \alpha_1 + \ell_2 \alpha_2 = \ell_1 \alpha_1^{old} + \ell_2 \alpha_2^{old},$$

或等价地

$$\alpha_2 = -\ell_1 \ell_2 \alpha_1 + \gamma,$$

其中 $\gamma = \ell_1 \ell_2 \alpha_1^{old} + \alpha_2^{old}$，因此 $(\alpha_1, \alpha_2)$ 位于斜率为 $\pm 1$ 的直线上，具体取决于 $\ell_1 \ell_2$ 的值。不等式约束，方程(6.71)，定义了需要考虑的线段端点，即 $(\alpha_1 = 0, \alpha_2 = \max(0, \gamma))$ 和 $(\alpha_1 = C, \alpha_2 = \min(C, -\ell_1 \ell_2 C + \gamma))$。关于步骤4，互补条件如下；参见方程(6.72)：

对于所有 $\nu$，
$$\begin{aligned}
&\text{如果 } \alpha_{\nu} = 0, \text{ 则 } \ell(\nu)I(\boldsymbol{g}(\nu)) - 1 \geq 0 \\
&\text{如果 } \alpha_{\nu} > 0, \text{ 则 } \ell(\nu)I(\boldsymbol{g}(\nu)) - 1 = 0 \\
&\text{如果 } \alpha_{\nu} = C, \text{ 则 } \ell(\nu)I(\boldsymbol{g}(\nu)) - 1 \leq 0.
\end{aligned}$$

### 6.6.4 多类SVM

SVM在遥感图像分类中相对于神经网络的一个显著优势是解的明确性。由于我们最大化的是一个二次函数，其最大值是全局的，并且总能找到。不存在陷入局部最优的可能性。然而，SVM分类器有两个缺点。它们是为两类问题设计的，并且它们的输出，与前馈神经网络不同，不能以自然的方式模拟后验类别成员概率。

克服两类限制的一种常见方法是确定所有可能的两类结果，然后使用投票方案来决定类别标签（Wu等人，2004）。也就是说，对于 $K$ 个类别，我们在每一对可能的 $(i, j) \in \mathcal{K} \otimes \mathcal{K}$ 上训练 $K(K-1)/2$ 个SVM。对于一个新的观测值 $\boldsymbol{g}$ 和针对 $(i, j)$ 的SVM，令

$$\mu_{ij}(\boldsymbol{g}) = \Pr(\ell = i \mid \ell = i \text{ 或 } j, \boldsymbol{g}) = \frac{\Pr(\ell = i \mid \boldsymbol{g})}{\Pr(\ell = i \text{ 或 } j \mid \boldsymbol{g})}. \tag{6.73}$$

最后一个等式来自条件概率的定义，方程(2.63)，因为在给定 $\boldsymbol{g}$ 的情况下，$i$ 或 $j$ 与 $i$ 的联合概率就是 $i$ 的概率。现在假设 $r_{ij}$ 是 $\mu_{ij}$ 的某个粗略估计，也许简单地取 $r_{ij} = 1$ 如果 $\mu_{ij} > 0.5$，否则为0。那么投票规则为

$$k = \arg \max_i \left( \sum_{j \neq i}^K [[r_{ij} > r_{ji}]] \right), \tag{6.74}$$

其中 $[[\cdot]]$ 是*指示函数*

$$[[x]] = \begin{cases} 1 & \text{如果 } x \text{ 为真} \\ 0 & \text{如果 } x \text{ 为假。} \end{cases}$$

关于第二个限制，后验类别成员概率的一个非常简单的估计是投票数与总分类数的比率，

$$\Pr(k \mid \boldsymbol{g}) \approx \frac{2}{K(K-1)} \sum_{j \neq i}^K [[r_{kj} > r_{jk}]]. \tag{6.75}$$

如果 $r_{ij}$ 是一个更现实的估计，我们可以按如下步骤进行（Price 等人，1995）：

$$\sum_{j \neq i} \Pr(\ell = i \text{ 或 } j \mid \boldsymbol{g}) = \sum_{j \neq i} (\Pr(\ell = i \mid \boldsymbol{g}) + \Pr(\ell = j \mid \boldsymbol{g}))$$
$$= (K - 1)\Pr(\ell = i \mid \boldsymbol{g}) + \sum_{j \neq i} \Pr(\ell = j \mid \boldsymbol{g}) \quad (6.76)$$
$$= (K - 2)\Pr(\ell = i \mid \boldsymbol{g}) + \sum_{j} \Pr(\ell = j \mid \boldsymbol{g})$$
$$= (K - 2)\Pr(\ell = i \mid \boldsymbol{g}) + 1.$$

将其与公式 (6.73) 结合，可得（参见练习 9）：

$$\Pr(\ell = i \mid \boldsymbol{g}) = \frac{1}{\sum_{j \neq i} \mu_{ij}^{-1} - (K - 2)} \quad (6.77)$$

或者，代入估计值 $r_{ij}$，我们估计后验类别成员概率为：

$$\Pr(k \mid \boldsymbol{g}) \approx \frac{1}{\sum_{j \neq k} r_{kj}^{-1} - (K - 2)}. \quad (6.78)$$

由于进行了代换，这些概率的总和不会精确等于一，因此必须进行归一化。

### 6.6.5 核替换

当然，我们之所以将相对简单的优化问题（公式 (6.51)）替换为更复杂的对偶形式，是因为带标签的训练观测值仅以标量积 $\boldsymbol{g}(\nu)^\top \boldsymbol{g}(\nu')$ 的形式进入对偶形式。这使我们能够再次使用第 4 章引入的优雅的核化方法。然后，我们可以将支持向量机应用于类别线性不可分的情况。

举一个简单的例子（Müller 等人，2001），考虑图 6.17 所示的分类问题。虽然这些类别明显可分，但无法用超平面将它们分开。现在引入变换

$$\phi : \mathbb{R}^2 \mapsto \mathbb{R}^3,$$

使得

$$\phi(\boldsymbol{g}) = \begin{pmatrix} g_1^2 \\ \sqrt{2}g_1g_2 \\ g_2^2 \end{pmatrix}.$$

在这个新的特征空间中，观测值被变换为图 6.18 所示的形式，并且可以被一个二维超平面分开。因此我们可以

![](img/906c77cfcabe075f5091d91461511e4a_303_0.png)

**图 6.17**
在二维观测空间中线性不可分的两个类别。

![](img/906c77cfcabe075f5091d91461511e4a_303_1.png)

**图 6.18**
图 6.17 中的类别在三维非线性特征空间中变得线性可分。

清单 6.6：一个支持向量机类（摘自 Python 模块 supervisedclass.py）。

```python
class Svm(object):
    '''Support Vector Machine Classifier'''
    def __init__(self, Gs, ls, gamma=0.1, C=10):
        self._Gs = Gs
        self._ls = np.argmax(ls, axis=1)
        self._clf = SVC(gamma=gamma, C=C,
                kernel='rbf',  probability=True)

    def train(self):
        try:
            self._clf.fit(self._Gs, self._ls)
            return True
        except Exception as e:
            print('Error: %s' % e)
            return None

    def classify(self, Gs):
        classes = self._clf.predict(Gs) + 1
        probs = self._clf.predict_proba(Gs)
        return (classes, probs)
```

直接应用支持向量形式，只需将 $g_v^\top g_{v'}$ 替换为 $\phi(g(v))^\top \phi(g(v'))$。在这种情况下，核函数由下式给出：

$$k(g(v), g(v')) = (g_1^2, \sqrt{2}g_1g_2, g_2^2)_v \begin{pmatrix} g_1^2 \\ \sqrt{2}g_1g_2 \\ g_2^2 \end{pmatrix}_{v'} = (g(v)^\top g(v'))^2,$$

称为二次核。

清单 6.6 展示了 sklearn.svm.SVC 类的一个封装器。它实现了一个核支持向量机，其中 gamma 等于 0.1，正则化参数 C 等于 10。SLC 库中可用的核函数有：

$$k_{\text{lin}}(g_i, g_j) = g_i^\top g_j$$
$$k_{\text{poly}}(g_i, g_j) = (\gamma g_i^\top g_j + r)^d$$
$$k_{\text{rbf}}(g_i, g_j) = \exp(-\gamma \|g_i - g_j\|^2)$$
$$k_{\text{sig}}(g_i, g_j) = \tanh(\gamma g_i^\top g_j + r).$$

最常选择的核是高斯核（$k_{\text{rbf}}$），这也是 supervisedclass.py 第 7 行使用的核。参数 $\gamma$ 本质上决定了训练/泛化之间的权衡，较大的值会导致过拟合（Shawe-Taylor 和 Cristianini，2004）。虽然最大似然和高斯核训练过程基本上没有

支持向量机

283

AST_20070501_pca_class.tif: linear: [1, 1, 1]: [0, 0, 1000, 1000]

![](img/906c77cfcabe075f5091d91461511e4a_305_0.png)

**图 6.19**
使用核支持向量机分类器进行分类。

![](img/906c77cfcabe075f5091d91461511e4a_305_1.png)

**图 6.20**
在 GEE API 上进行 SVM 分类。

可外部调整的参数，*但对于支持向量机则不然。首先，必须选择一个核，然后选择相关的核参数以及软间隔惩罚常数 C。（gamma 参数的通常初始选择是特征数量的倒数。）分类后的 ASTER 图像如图 6.19 所示。同样，测试结果以与前面描述的其他分类程序一致的格式保存到文件中；参见附录 C。

最后，我们还将使用 GEE API 训练一个 SVM：

```python
# 训练一个 SVM 分类器
import geemap
classifier = ee.Classifier.libsvm(kernelType='RBF'
                                   ,gamma=0.1,cost=10)
trainData = image.sampleRegions(table,['CLASS_ID']) \
    .remap(['0','1','2','3','4','5','6','7','8','9'],
           [0,1,2,3,4,5,6,7,8,9],'CLASS_ID')
trained = classifier.\
    train(trainData,'CLASS_ID',image.bandNames())
# 对图像进行分类并显示
classified = image.classify(trained)
map = geemap.Map()
map.centerObject(classified, 12)
map.addLayer(classified.byte(), {'min': 0.0, 'max': 10.0,
            'palette': ['#FF0000','#00FF00','#0000FF']}, 'SVM')
map
```

参见图 6.20。关键字 cost 对应于清单 6.6 中的软间隔参数 C。参数 C 和 gamma 与 sklearn 程序相同。†

## 6.7 练习

1. (a) 对一维情况执行公式 (6.11) 的积分：

$$p(g \mid k) = \frac{1}{\sqrt{2\pi}\sigma_k} \exp\left(-\frac{1}{2\sigma_k^2}(g - \mu_k)^2\right), \quad k = 1, 2. \tag{6.79}$$

（提示：使用定积分 $\int_{-\infty}^{\infty} \exp(ag - bg^2)dg = \sqrt{\frac{\pi}{b}} \exp(a^2/4b)$。）

(b) 两个概率密度

*基本的神经网络反向传播训练有三个参数（学习率、动量和隐藏神经元数量）。
†这仅用于说明：类别颜色是任意的。

$p(\boldsymbol{g} \mid 1)$ 和 $p(\boldsymbol{g} \mid 2)$ 之间的 Jeffries-Matusita 距离定义为

$$J = \int_{-\infty}^{\infty} \left( p(\boldsymbol{g} \mid 1)^{1/2} - p(\boldsymbol{g} \mid 2)^{1/2} \right)^2 d\boldsymbol{g}.$$

证明这与公式 (6.13) 中的定义等价。

(c) $p(\boldsymbol{g} \mid 1)$ 和 $p(\boldsymbol{g} \mid 2)$ 的可分性度量可以用 Kullback-Leibler 散度（参见公式 (2.117)）表示如下（Richards，2012）：

$$d_{12} = \mathrm{KL}(p(\boldsymbol{g} \mid 1), p(\boldsymbol{g} \mid 2)) + \mathrm{KL}(p(\boldsymbol{g} \mid 2), p(\boldsymbol{g} \mid 1)).$$

解释为什么这是一个令人满意的可分性度量。

(d) 证明对于公式 (6.79) 的一维分布，

$$d_{12} = \frac{1}{2} \left( \frac{1}{\sigma_1^2} - \frac{1}{\sigma_2^2} \right) (\sigma_1^2 - \sigma_2^2) + \frac{1}{2} \left( \frac{1}{\sigma_1^2} + \frac{1}{\sigma_2^2} \right) (\mu_1 - \mu_2)^2.$$

2. (Ripley, 1996) 假设所有 $K$ 个土地覆盖类别具有相同的协方差矩阵 $\boldsymbol{\Sigma}_k = \boldsymbol{\Sigma}$：

(a) 证明公式 (6.17) 中的判别式可以替换为线性判别式

$$d_k(\boldsymbol{g}) = \log(\mathrm{Pr}(k)) - \boldsymbol{\mu}_k^\top \boldsymbol{\Sigma}^{-1} \boldsymbol{g} + \frac{1}{2} \boldsymbol{\mu}_k^\top \boldsymbol{\Sigma}^{-1} \boldsymbol{\mu}_k.$$

(b) 假设只有两个类别 $k = 1$ 和 $k = 2$。证明如果

$$h = (\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)^\top \boldsymbol{\Sigma}^{-1} \left( \boldsymbol{g} - \frac{\boldsymbol{\mu}_1 + \boldsymbol{\mu}_2}{2} \right) > \log \left( \frac{\mathrm{Pr}(2)}{\mathrm{Pr}(1)} \right),$$

则最大似然分类器将选择 $k = 1$。

(c) 量 $d = \sqrt{(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)^\top \boldsymbol{\Sigma}^{-1} (\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)}$ 是类别均值之间的马氏距离。证明如果 $\boldsymbol{g}$ 属于类别 1，则 $h$ 是一个正态分布随机变量 $H_1$ 的实现，其均值为 $d^2/2$，方差为 $d^2$。如果 $\boldsymbol{g}$ 属于类别 2，相应的分布是什么？

(d) 根据上述考虑，证明误分类概率由下式给出：

$$\mathrm{Pr}(1) \cdot \Phi \left( -\frac{1}{2}d + \frac{1}{d} \log \left( \frac{\mathrm{Pr}(2)}{\mathrm{Pr}(1)} \right) \right) + \mathrm{Pr}(2) \cdot \Phi \left( -\frac{1}{2}d - \frac{1}{d} \log \left( \frac{\mathrm{Pr}(2)}{\mathrm{Pr}(1)} \right) \right),$$

其中 $\Phi$ 是标准正态分布函数。

(e) 最小的可能误分类概率是多少？

## 3. （线性可分性）参考图6.8和图6.9：

(a) 证明向量 $\boldsymbol{w}$ 垂直于超平面
$$I(\boldsymbol{g}) = \boldsymbol{w}^\top \boldsymbol{g} + w_0 = 0.$$

(b) 假设在二维特征空间中只有三个训练观测点或点 $\boldsymbol{g}_i$，$i = 1,2,3$，且它们不在一条直线上。由于只有两个可能的类别，这三个点可以有 $2^3 = 8$ 种可能的标记方式。每种可能性显然都是*线性可分的*。也就是说，可以找到一个有向超平面，它能正确地对这三个点进行分类，即所有类别1的点（如果有的话）位于一侧，所有类别2的点（如果有的话）位于另一侧，且向量 $\boldsymbol{w}$ 指向类别1的一侧。这三个点被称为被超平面集*打散*。能被打散的最大点数称为超平面分类器的*Vapnik-Chervonenkis*（VC）维。这种情况下的VC维是多少？

(c) 如果能找到一个超平面，使得最小间隔为正，则训练集是线性可分的。以下*感知器算法*保证能找到这样的超平面，即训练图6.9中的神经元来分类任何线性可分的 $n$ 个观测的训练集（Cristianini and Shawe-Taylor, 2000）：

- i. 设置 $\boldsymbol{w} = \boldsymbol{0}$，$b = 0$，且 $R = \max_{\nu} \|\boldsymbol{g}(\nu)\|$。
- ii. 设置 $m = 0$。
- iii. 对于 $i = 1$ 到 $n$ 执行：如果 $\gamma_{\nu} \leq 0$，则设置 $\boldsymbol{w} = \boldsymbol{w} + \ell(\nu)\boldsymbol{g}(\nu)$，$b = b + \ell(\nu)R^2$ 且 $m = 1$。
- iv. 如果 $m = 1$ 则转到 ii，否则停止。

该算法停止时得到一个分离超平面 $\boldsymbol{w}^\top \boldsymbol{g} + b = 0$。用Python实现此算法，并用线性可分的训练数据进行测试，例如参见第3章的练习13和图3.13。

## 4. （Bishop, 1995）神经网络也可用于近似其输入 $\boldsymbol{g}$ 的连续向量函数 $\boldsymbol{h}(\boldsymbol{g})$。假设对于给定的观测 $\boldsymbol{g}(\nu)$，相应的训练值 $\boldsymbol{\ell}(\nu)$ 不是精确已知的，但其分量 $\ell_k(\nu)$ 在（未知的）函数 $h_k(\boldsymbol{g}(\nu))$ 附近呈正态且独立分布，即

$$p(\ell_k(\nu) \mid \boldsymbol{g}(\nu)) = \frac{1}{\sqrt{2\pi}\sigma} \exp \left( -\frac{(h_k(\boldsymbol{g}(\nu)) - \ell_k(\nu))^2}{2\sigma^2} \right), \quad k = 1 \dots K. \tag{6.80}$$

证明训练突触权重以使网络输出 $\boldsymbol{m}$ 最佳近似 $\boldsymbol{h}$ 的合适代价函数是二次代价函数，即方程 (6.30)。*提示：* 特定训练对 $(\boldsymbol{g}(\nu), \ell(\nu))$ 的概率密度可以写为（参见方程 (2.65)）

$$p(\boldsymbol{g}(\nu), \ell(\nu)) = p(\ell(\nu) \mid \boldsymbol{g}(\nu))p(\boldsymbol{g}(\nu)).$$

因此，从同一分布中独立选择的 $n$ 个训练样本的似然函数为

$$\prod_{\nu=1}^n p(\ell(\nu) \mid \boldsymbol{g}(\nu))p(\boldsymbol{g}(\nu)).$$

论证关于突触权重最大化此似然函数等价于最小化代价函数

$$E = -\sum_{\nu=1}^n \log p(\ell(\nu) \mid \boldsymbol{g}(\nu))$$

然后证明，结合方程 (6.80)，这简化为方程 (6.30)。

## 5. 作为连续函数近似的例子，图6.11的神经网络可用于对序列数据执行主成分分析。所应用的方法涉及所谓的*自监督*分类或*自编码*。图6.21说明了二维观测的这一思想。训练数据被呈现给一个具有单个隐藏神经元的网络。输出被约束为与输入相同（自监督）。由于隐藏层的输出是一维的，该约束要求隐藏神经元编码尽可能多的关于输入信号的信息。如果数据沿第一主轴投影，就会出现这种情况。随着越来越多的数据被呈现，突触权重向量 $(w_1^h, w_2^h)$ 将因此越来越指向该轴的方向。使用**supervisedclass.py**模块中定义的Python类 `Ffnbp()` 来实现图6.21中的网络，并用模拟数据进行测试。（根据之前的练习，`Ffnbp()` 中使用的交叉熵代价函数并不完全合适，但仍然足够。）

## 6. 证明方程 (6.39)。

## 7. （网络对称性）双曲正切定义为

$$\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}.$$

(a) 证明逻辑函数 $f(x) = 1/(1 + e^{-x})$ 可以表示为

$$f(x) = \frac{1}{2} \tanh\left(\frac{x}{2}\right) + \frac{1}{2}.$$

(b) 注意到 $\tanh(x)$ 是一个奇函数，即 $\tanh(x) = -\tanh(-x)$，论证对于图6.11的前馈网络，方程 (6.33) 的代价函数中（至少）有 $2^L$ 个相同的局部最小值。

## 8. 当使用动量参数 $\alpha$ 训练前馈网络时，突触权重根据以下公式更新

$$w(\nu + 1) = w(\nu) + \Delta(\nu) + \alpha \Delta(\nu - 1).$$

证明，如果 $\Delta(\nu) = \Delta$，与 $\nu$ 无关，那么当 $\nu \to \infty$ 时，更新规则趋向于

$$w(\nu + 1) = w(\nu) + \frac{1}{\alpha - 1} \Delta.$$

## 9. 证明方程 (6.77) 由方程 (6.73) 和 (6.76) 得出。

# 7 监督分类 第2部分

在本章中继续讨论监督分类的主题，我们将首先讨论基于上下文信息改进结果的后分类处理方法，然后转向评估分类精度和在不同分类器之间进行定量比较的统计程序。作为*集成*分类器的例子，我们接着研究*自适应提升*技术，特别是将其应用于提高神经网络的泛化精度，并讨论*随机森林*分类器，这是一种*二元决策树*的集成。本章的其余部分探讨更专业的监督图像分类形式，即应用于极化SAR图像、具有高光谱分辨率的数据以及使用*卷积神经网络*的中高分辨率多光谱图像，引入*迁移学习*和*语义分割*的概念。

## 7.1 后处理

用于土地覆盖/土地利用分类的中等分辨率遥感卫星平台，例如LANDSAT、SPOT、RapidEye、Sentinel-2或ASTER，其地面采样距离（GSD）在几米到几十米之间。这些通常小于被分类的景观对象（农田、森林、城市区域等）。因此，它们生成的图像具有高度的空间相关性。在**第8章**中，我们将看到如何将空间或上下文信息纳入无监督分类的例子。监督分类的情况有所不同，因为总是参考一个——通常相当小的——标记训练数据子集。可以区分两种将上下文信息纳入监督分类的方法：移动窗口（或滤波）方法和分割（或区域生长）方法。这两种方法都可以在分类期间或作为后处理步骤应用。我们在此将仅限于分类后滤波，特别是简要提及标准图像处理环境中提供的多数滤波功能，然后详细讨论Richards中描述的一种概率技术的修改。

### 7.1.1 多数滤波

多数后分类滤波采用一个移动窗口，将每个中心像素分配给窗口内像素的多数类别。这显然会减少由面向像素的分类器生成的主题图中典型的“椒盐”外观，并且，引用 Stuckens 等人（2000）的话，“它还会产生更大的分类单元，可能更符合人类对土地覆盖的感知。”多数滤波仅检查邻域像素的标签。我们在上一章讨论的分类器，除了生成类别标签外，还为每个观测生成类别隶属概率向量。因此，邻近像素提供的信息远多于多数滤波所利用的信息，这些信息也可以包含在重新标记过程中。

### 7.1.2 概率标签松弛

回顾图 4.14，具有强度向量 $\mathbf{g}_i$ 的图像像素的 4-邻域 $\mathcal{N}_i$ 包括该像素上方、下方、左侧和右侧的像素。中心像素的*后验*类别隶属概率，由第 6 章的某个分类器近似给出，为

$$\Pr(k \mid \mathbf{g}_i), \quad k = 1 \dots K, \quad \text{其中} \sum_{k=1}^K \Pr(k \mid \mathbf{g}_i) = 1,$$

为方便起见，我们将其表示为具有分量的 $K$ 维列向量 $\mathbf{P}_i$

$$P_i(k) = \Pr(k \mid \mathbf{g}_i), \quad k = 1 \dots K. \tag{7.1}$$

根据标准决策规则，公式 (6.6)，$\mathbf{P}_i$ 的最大分量决定了第 $i$ 个像素的类别隶属。

类似于多数滤波，我们可能期望通过检查其邻域中的隶属概率来纠正像素可能的误分类。如果是这样，邻近像素将以某种方式修改 $\mathbf{P}_i$，使其最大分量更可能对应于真实类别。我们现在描述一个纯粹启发式但直观上令人满意的程序来做到这一点，即所谓的*概率标签松弛*（PLR）方法（Richards, 2012）。

让我们假设第 $i$ 个像素有一个乘性*邻域函数* $Q_i(k)$，它在上述意义上修正 $P_i(k)$，即

$$P'_i(k) = P_i(k) \frac{Q_i(k)}{\sum_j P_i(j)Q_i(j)}, \quad k = 1 \dots K. \tag{7.2}$$

分母确保修正后的值总和为 1，因此仍然构成一个概率向量。用明显的向量符号，我们可以写成

$$P'_i = P_i \cdot \frac{Q_i}{P_i^\top Q_i}, \quad (7.3)$$

其中点表示普通的逐分量乘法。向量 $Q_i$ 必须以某种方式反映邻域的上下文信息。为了定义它，引入了一个*兼容性度量*

$$P_{ij}(k \mid m), \quad j \in \mathcal{N}_i$$

即，给定邻近像素 $j \in \mathcal{N}_i$ 属于类别 $m$ 时，像素 $i$ 具有类别标签 $k$ 的条件概率。那么，$i$ 应被分类到 $k$ 的“一小部分证据”（Richards, 2012）将是

$$P_{ij}(k \mid m)P_j(m), \quad j \in \mathcal{N}_i.$$

这是如果邻近像素 $j$ 属于类别 $m$，则像素 $i$ 属于类别 $k$ 的条件概率乘以像素 $j$ 实际属于类别 $m$ 的概率。我们通过对所有证据求和，然后对邻域取平均来获得邻域函数的分量 $Q_i(k)$：

$$Q_i(k) = \frac{1}{4} \sum_{j \in \mathcal{N}_i} \sum_{m=1}^K P_{ij}(k \mid m)P_j(m) = \sum_{m=1}^K P_{i\mathcal{N}_i}(k \mid m)P_{\mathcal{N}_i}(m). \quad (7.4)$$

这里 $P_{\mathcal{N}_i}(m)$ 是对所有四个邻域像素的平均：

$$P_{\mathcal{N}_i}(m) = \frac{1}{4} \sum_{j \in \mathcal{N}_i} P_j(m),$$

而 $P_{i\mathcal{N}_i}(k \mid m)$ 也对应于像素 $i$ 与其整个邻域的*平均兼容性*。我们可以用矩阵符号将公式 (7.4) 写成

$$Q_i = P_{i\mathcal{N}_i} P_{\mathcal{N}_i}$$

而公式 (7.3) 最终写成

$$P'_i = P_i \cdot \frac{P_{i\mathcal{N}_i} P_{\mathcal{N}_i}}{P_i^\top P_{i\mathcal{N}_i} P_{\mathcal{N}_i}}. \quad (7.5)$$

对于监督分类，平均兼容性矩阵 $P_{i\mathcal{N}_i}$ 并非*先验*已知。然而，可以通过假设它与像素位置无关，直接从初始分类图像中轻松估计。

首先，随机选择一个中心像素 $i$ 并确定其类别标签 $\ell_i = k$。然后，再次随机选择一个像素 $j \in \mathcal{N}_i$ 并确定其类别标签 $\ell_j = m$。随后，矩阵元素 $P_{i\mathcal{N}_i}(k \mid m)$（初始化为 0）增加 1。重复多次，最后对矩阵的行进行归一化。所有这些构成了以下算法的第一步：

*算法*（概率标签松弛）

1.  进行监督分类并确定 $K \times K$ 兼容性矩阵 $\boldsymbol{P}_{i\mathcal{N}_i}$。
2.  对于每个像素 $i$，确定平均邻域向量 $\boldsymbol{P}_{\mathcal{N}_i}$，并根据公式 (7.5) 将 $\boldsymbol{P}_i$ 替换为 $\boldsymbol{P}'_i$。根据 $\ell_i = \arg\max_k P'_i(k)$ 重新分类像素 $i$。
3.  如果只有少数重新分类发生，则停止；否则转到步骤 2。

算法中的停止条件显然相当模糊。经验表明，3 到 4 次迭代后可获得最佳结果；参见 Richards (2012)。过多的迭代会导致像素的有效邻域扩大到如此程度，以至于完全无关的空间信息会歪曲最终产品。

概率标签松弛的 Python 脚本记录在附录 C 中。图 7.1 显示了 PLR 前后的神经网络分类结果：

**图 7.1**
后分类处理的一个示例。左：图 6.1 中部分 ASTER 图像的神经网络原始分类。右：经过三次 PLR 迭代后。

```
run scripts/plr imagery/AST_20070501_pca_classprobs.tif

====================
          PLR
====================
infile:  imagery/AST_20070501_pca_classprobs.tif
iterations:  3
estimating compatibility matrix...
label relaxation...
iteration 1
iteration 2
iteration 3
result written to:
imagery/ AST_20070501_pca_classprobs_plr.tif
elapsed time: 99.3968970776
--done-------------------------
```

类别的空间一致性得到改善。PLR 方法也可以应用于任何生成后验类别隶属概率的无监督分类算法。一个例子是将在[第 8 章](Chapter 8)中遇到的高斯混合聚类算法。

## 7.2 分类精度的评估与比较

假设有足够的标记数据可供留出一些用于测试目的，测试数据可用于对训练好的分类器的*误分类率*进行无偏估计，即新数据中将被错误分类的比例。这个量不仅为评估监督分类器的整体准确性提供了合理的标准，也为比较替代方案提供了标准，例如，比较神经网络与最大似分类器在相同数据集上的性能。

### 7.2.1 精度评估

对单个测试数据的分类是一个随机实验，其可能结果构成样本空间 $\{\bar{A}, A\}$，其中 $\bar{A} = \text{误分类}$，$A = \text{正确分类}$。让我们在这个集合上定义一个实值函数 $X$，即一个随机变量

$X(\bar{A}) = 1, \quad X(A) = 0, \qquad (7.6)$

其质量函数为

$\Pr(X = 1) = \theta, \quad \Pr(X = 0) = 1 - \theta.$

### 7.2.1 桌面端的精度评估

当 $n = 2000$ 且 $\theta = 0.4$ 时，二项分布非常接近正态分布。

$X$ 的均值为

$$\langle X \rangle = 1\theta + 0(1 - \theta) = \theta \quad (7.7)$$

其方差为（参见公式 (2.13)）

$$\text{var}(X) = \langle X^2 \rangle - \langle X \rangle^2 = 1^2\theta + 0^2(1 - \theta) - \theta^2 = \theta(1 - \theta). \quad (7.8)$$

对于由独立同分布样本 $X_1 \dots X_n$ 表示的 $n$ 个测试数据的分类，随机变量

$$Y = X_1 + X_2 + \dots X_n$$

对应于误分类的总数。因此，描述误分类率的随机变量是 $Y/n$，其均值为

$$\langle \frac{1}{n} Y \rangle = \frac{1}{n} (\langle X_1 \rangle + \dots + \langle X_n \rangle) = \frac{1}{n} \cdot n\theta = \theta. \quad (7.9)$$

由于 $X_i$ ($i = 1 \dots n$) 相互独立，$Y$ 的方差为

$$\text{var}(Y) = \text{var}(X_1) + \dots + \text{var}(X_n) = n\theta(1 - \theta), \quad (7.10)$$

因此，误分类率的方差为

$$\sigma^2 = \text{var}\left(\frac{Y}{n}\right) = \frac{1}{n^2} \text{var}(Y) = \frac{\theta(1 - \theta)}{n}. \quad (7.11)$$

### 分类精度的评估与比较

对于 $y$ 个观测到的误分类，我们将 $\theta$ 估计为 $\hat{\theta} = y/n$。则估计的方差为

$$\hat{\sigma}^2 = \frac{\hat{\theta}(1 - \hat{\theta})}{n} = \frac{\frac{y}{n}\left(1 - \frac{y}{n}\right)}{n} = \frac{y(n - y)}{n^3},$$

估计的标准差为

$$\hat{\sigma} = \sqrt{\frac{y(n - y)}{n^3}}. \tag{7.12}$$

如第 2.1.1 节所述，$Y$ 服从 $(n, \theta)$ 二项分布。然而，当测试数据数量 $n$ 足够大时，二项分布可以很好地用正态分布来近似。下面的 Python 代码片段说明了这一点，它生成了 $n = 2000$ 时二项分布的概率质量函数，即公式 (2.3)。结果如图 7.2 所示。

```python
import numpy as np
from scipy.stats import binom
import matplotlib.pyplot as plt

theta = 0.4
n = 2000
x = np.arange(600, 1000)
# pmf = probability mass function
plt.plot(x, binom.pmf(x, n, theta))
```

因此，均值和标准差通常足以完整地描述误分类率的分布。为了获得 $\theta$ 的区间估计，回顾第 2.2.2 节的讨论，我们利用随机变量 $(Y/n - \theta)/\sigma$ 近似服从标准正态分布这一事实。那么

$$\mathrm{Pr}\left(-s < \frac{Y/n - \theta}{\sigma} \leq s\right) = 2\Phi(s) - 1, \tag{7.13}$$

因此，随机区间 $(Y/n - s\sigma, Y/n + s\sigma)$ 以概率 $2\Phi(s) - 1$ 覆盖未知的误分类率 $\theta$。然而，请注意，根据公式 (7.11)，$\sigma$ 本身是 $\theta$ 的函数。容易证明（练习 1），对于 $1 - \alpha = 0.95 = 2\Phi(s) - 1$（由正态分布表可得 $s = 1.96$），$\theta$ 的 95% 置信区间为

$$\left(\frac{y + 1.92 - 1.96 \cdot \sqrt{0.96 + \frac{y(n - y)}{n}}}{3.84 + n}, \frac{y + 1.92 + 1.96 \cdot \sqrt{0.96 + \frac{y(n - y)}{n}}}{3.84 + n}\right). \tag{7.14}$$

对于任何土地利用/土地覆盖的监督分类，都应常规性地给出此区间。

监督分类的详细测试结果通常以*列联表*或*混淆矩阵*的形式呈现，对于 $K$ 个类别，其定义为

$$C = \begin{pmatrix} c_{11} & c_{12} & \cdots & c_{1K} \\ c_{21} & c_{22} & \cdots & c_{2K} \\ \vdots & \vdots & \ddots & \vdots \\ c_{K1} & c_{K2} & \cdots & c_{KK} \end{pmatrix}. \tag{7.15}$$

矩阵元素 $c_{ij}$ 是类别标签为 $j$ 但被分类为 $i$ 的测试像素数量。请注意，估计的误分类率为

$$\hat{\theta} = \frac{y}{n} = \frac{n - \sum_{i=1}^K c_{ii}}{n} = \frac{n - \text{tr}(C)}{n}$$

并且仅考虑了混淆矩阵的对角线元素。另一方面，所谓的 *Kappa 系数* 利用了所有矩阵元素。它对分类率进行了校正，以考虑随机正确分类的可能性，其定义如下（Cohen, 1960）：

$$\kappa = \frac{\text{Pr(correct classification)} - \text{Pr(chance classification)}}{1 - \text{Pr(chance classification)}}.$$

$\kappa$ 的表达式可以用矩阵 $C$ 的行和与列和来表示，我们分别记为

$$c_{i\cdot} = \sum_{j=1}^K c_{ij} \quad \text{和} \quad c_{\cdot i} = \sum_{j=1}^K c_{ji},$$

对于 $n$ 个随机标记的测试像素，第 $i$ 行条目的比例为 $c_{i\cdot}/n$，第 $i$ 列的比例为 $c_{\cdot i}/n$。因此，随机正确分类（行和列索引的随机重合）的概率近似由这两个比例乘积对 $i$ 求和给出：

$$\sum_{i=1}^K \frac{c_{i\cdot} c_{\cdot i}}{n^2}.$$

因此，Kappa 系数的估计值为

$$\hat{\kappa} = \frac{\sum_i c_{ii}/n - \sum_i c_{i\cdot} c_{\cdot i}/n^2}{1 - \sum_i c_{i\cdot} c_{\cdot i}/n^2}. \tag{7.16}$$

同样，仅凭 Kappa 系数本身并不能告诉我们分类器的质量。我们需要知道它的不确定性。这可以在大样本极限 $n \to \infty$ 下计算得出（Bishop et al., 1975）

$$\hat{\sigma}_\kappa^2 = \frac{1}{n} \left( \frac{\theta_1(1-\theta_1)}{(1-\theta_2)^2} + \frac{2(1-\theta_1)(2\theta_1\theta_2 - \theta_3)}{(1-\theta_2)^3} + \frac{(1-\theta_1)^2(\theta_4 - 4\theta_2^2)}{(1-\theta_2)^4} \right), \tag{7.17}$$

其中

$$\theta_1 = \frac{1}{n} \sum_{i=1}^K c_{ii}, \quad \theta_2 = \frac{1}{n^2} \sum_{i=1}^K c_{i.} c_{.i}, \quad \theta_3 = \frac{1}{n^2} \sum_{i=1}^K c_{ii} (c_{i.} + c_{.i}),$$

$$\theta_4 = \frac{1}{n^3} \sum_{i,j=1}^K c_{ij} (c_{j.} + c_{.i})^2.$$

Python 脚本 ct.py（附录 C）会从第 6 章描述的任何分类器生成的测试结果文件中，输出误分类率 $\hat{\theta}$、标准差 $\hat{\sigma}$、公式 (7.14) 的置信区间、Kappa 系数 $\hat{\kappa}$、标准差 $\hat{\sigma}_{\kappa}$ 和一个列联表 $C$。以下是其中一个 FFN 分类器的示例输出：

```
1 run scripts/ct imagery/AST_20070501_pca_NNet(Congrad).tst
2 
3 ==========================
4 classification statistics
5 ==========================
6 NNet(Congrad)test results for imagery/AST_20070501_pca.tif
7 Tue Apr 16 17:57:57 2024
8 Classification image: imagery/AST_20070501_pca_class.tif
9 Class probabilities image:
10                     imagery/AST_20070501_pca_classprobs.tif
11 
12 Misclassification rate: 0.088832
13 Standard deviation: 0.005851
14 Conf. interval (95 percent): [0.078021 , 0.100978]
15 Kappa coefficient: 0.899539
16 Standard deviation: 0.006611
17 Contingency Table
18 [[ 155.    0.    0.  ...  155.    1.  ]
19 [   0.  167.    0.  ...  167.    1.  ]
20 [   0.    0.  244.  ...  244.    1.  ]
21 [   0.    0.    0.  ...  313.    0.92]
22 [   0.    1.    0.  ...  224.    0.96]
23 [   0.    0.    0.  ...  125.    1.  ]
24 [   0.    0.    0.  ...  431.    0.935]
25 [   0.    0.    0.  ...  174.    0.833]
26 [   0.    0.    0.  ...  360.    0.972]
27 [   0.    0.    0.  ...  171.    0.994]
28 [ 155.  168.  244.  ... 2364.    0.  ]
29 [   1.  0.994    1.  ...    0.    0.  ]]
```

矩阵 $C$，即公式 (7.15)，位于表格的左上角 $10 \times 10$ 块中。第 11 行（上述列表中的第 28 行）给出了列和 $c_{.i}$，第 11 列（倒数第二列）给出了行和 $c_{i.}$。第 12 行（第 29 行）包含比率 $c_{ii}/c_{i.}, i = 1 \dots 10$，这些被称为*生产者精度*。第 12 列包含*用户精度* $c_{ii}/c_{i\cdot}$，$i=1\dots10$。生产者精度是标签为 $i$ 的观测值被正确分类为该类别的概率。用户精度是在分类器将其标记为 $i$ 的条件下，观测值的真实类别为 $i$ 的概率。文献中更常引用的*正确分类率*当然是一减去误分类率。Congalton 和 Green (1999) 对用于评估分类精度的混淆矩阵进行了详细讨论。

### 7.2.2 GEE 上的精度评估

毫不奇怪，Google Earth Engine API 包含类似的函数来评估训练分类器的泛化能力。为了说明，我们回到第 6 章的支持向量机。我们将再次选择图 6.1 的 ASTER PCA 图像和相关的训练区域，这两者之前都已上传到 GEE 代码编辑器：

```python
import ee
ee.Initialize()
# first 4 principal components of ASTER image
image = ee.Image('projects/.../CRC5/T_20070501_pca') \
                .select(0,1,2,3)
```

以下代码对图像进行采样以获取训练观测值，并按二比一的比例将其拆分为训练和测试子集：

```python
# sample the image with the polygons to a feature
# collection, rename the class id columns from strings
# to integers, add a column of random numbers in [0,1]
trainTestData = image.sampleRegions(collection=table,
                                    properties=['CLASS_ID'],
                                    scale=15) \
.remap(list(map(str,range(10))),list(range(10)),
                                    'CLASS_ID') \
.randomColumn('rand',seed=12345)
# filter on the random column to split into training and
# test feature collections in the ration of 2:1
trainData=trainTestData.filter(ee.Filter.lt('rand',0.67))
testData=trainTestData.filter(ee.Filter.gte('rand',0.67))
print('train pixels: %i'%trainData.size().getInfo())
print('test pixels: %i'%testData.size().getInfo())
```

train pixels: 4801
test pixels: 2372

然后使用 SVM 分类器执行训练和测试步骤：

```python
# train a (default) SVM classifier on training data
classifier = ee.Classifier.libsvm()
trained = classifier.train(trainData,'CLASS_ID',
                           image.bandNames())
```

分类精度的评估与比较 299

```python
# 使用测试数据测试训练好的分类器
tested = testData.classify(trained, 'classification')
```

最后，我们生成一个混淆矩阵（Confusion Matrix）实例，并用它来评估分类精度和Kappa值：

```python
# 使用分类后的测试数据生成混淆矩阵
cm = tested.errorMatrix('CLASS_ID','classification')
# 并从中确定精度和Kappa值
print('accuracy: %f'%cm.accuracy().getInfo())
print('kappa:    %f'%cm.kappa().getInfo())
```

accuracy: 0.946880
kappa:    0.939896

### 7.2.3 并行架构上的交叉验证

通常，在图像获取时或足够接近该时间的代表性地面参考数据难以获取和/或成本高昂；参见第6.2节。在这方面，上面使用的简单2:1训练集:测试集划分方式相当浪费可用的已标记训练像素。此外，由于训练数据仅从其底层分布中采样一次，因此未能妥善考虑由此带来的变异性。对于神经网络，我们迄今也忽略了训练过程本身相对于突触权重随机初始化的变异性。不同的初始化可能导致代价函数中不同的局部最小值，从而对应不同的误分类率。只有在认为这些方面可以忽略不计时，才应应用上述简单方法。妥善地考虑它们可能构成一项计算密集型任务（Ripley, 1996）。

一种替代方法，至少能更有效地利用训练数据，是应用*n折交叉验证*：保留一小部分（已标记像素的*n*分之一）用于测试，其余数据用于训练分类器。此过程对*n*个互补的测试数据子集重复*n*次，然后对结果（例如误分类率）取平均值。这样，更大比例的已标记数据，即(*n* − 1)/*n*，被用于训练。此外，所有数据都用于训练/测试，并且每个观测值恰好被用于测试一次。对于神经网络分类器，突触权重初始化的影响也反映在测试结果的方差中。当然，这里的缺点是需要将训练/测试过程重复*n*次，而不是仅执行一次。对于像神经网络或支持向量机这样具有计算成本高昂的训练算法的分类器来说，这尤其成问题。然而，给定适当的计算机资源，交叉验证步骤可以并行执行。幸运的是，这些资源现在通常可用，不仅以多核处理器、GPU硬件等形式存在，还包括云计算服务。

我们将使用IPython的ipyparallel包来说明n折交叉验证，该包在主机CPU的可用核心上运行并行IPython引擎（http://ipyparallel.readthedocs），实现了并行处理，如清单7.1所示。在Jupyter notebook中运行此脚本之前，可以通过输入以下命令启动IPython并行引擎：

```
ipcluster start -n <i> --daemonize
```

其中<i>是所需的引擎数量，通常是可用的CPU核心/线程数，通常为2、4或8，选项daemonize将其推送到后台，以便您可以继续到下一个单元格。脚本中的第4到8行构建了一个名为traintest的列表，其中包含十个输入元组，这些元组将传递给函数crossvalidate()（在第22-42行定义）。每个元组对应于可用训练对(Gs, 1s)的不同训练/测试划分，比例为九比一。在第11行，创建了一个客户端，作为IPython引擎的代理。然后定义了一个所谓的视图v = c[:]，指向可用引擎数组，在本例中包含所有引擎。接下来，在第14行，调用视图的map_sync()方法，将训练/测试元组分发到在可用引擎上运行的crossvalidate()的并行版本。每个版本返回使用所选分类器的test()方法（第40行）确定的误分类率。当所有进程完成后，这些结果被收集到一个列表中并返回给变量result。最后，在第19和20行，从10个训练/测试组合中计算均值和标准差并打印出来。例如，使用一个四核八线程CPU（无GPU）和八个IPython引擎，训练一个具有两个隐藏层的深度神经网络，训练1000个周期：

```
run scripts/crossvalidate -p [1,2,3,4,5] -a 6 -L [10,10]
-e 1000 imagery/AST_20070501_pca.tif imagery/train.shp
10-fold cross validation, algorithm: Dnn(Tensorflow)
reading training data...
7162 training pixel vectors were read in
attempting parallel calculation ...
available engines [0, 1, 2, 3, 4, 5, 6, 7]
execution time: 877.8633694648743
misclassification rate: 0.044403
standard deviation: 0.005660
```

而在同一硬件上不使用集群运行相同的测试，计算时间大约增加了三倍：

```
10-fold cross validation, algorithm: Dnn(Tensorflow)
reading training data...
7162 training pixel vectors were read in
attempting parallel calculation ...
failed, running sequentially ...
```

清单7.1：使用IPython引擎进行交叉验证（摘自脚本crossvalidate.py）。

```python
1     #  交叉验证
2     start = time.time()
3     traintest = []
4     for i in range(10):
5         s1 = slice(i*m//10,(i+1)*m//10)
6         traintest.append(
7             (np.delete(Gs,s1,0),np.delete(ls,s1,0),
8              Gs[s1,:],ls[s1,:],L,epochs,trainalg) )
9     try:
10        print('attempting parallel calculation ...')
11        c = Client()
12        print('available engines %s'%str(c.ids))
13        v = c[:]
14        result = v.map_sync(crossvalidate,traintest)
15    except Exception as e:
16        print('%s,\nfailed, running sequentially ...'%e)
17        result = list(map(crossvalidate,traintest))
18    print('execution time: %s' %str(time.time()-start))
19    print('misclassification rate: %f' %np.mean(result))
20    print('standard deviation: %f' %np.std(result))
21
22 def crossvalidate(slice):
23     Gstrn,lstrn,Gstst,lstst,L,epochs,trainalg = slice
24     import auxil.supervisedclass as sc
25     if   trainalg == 1:
26         classifier = sc.Maxlike(Gstrn,lstrn)
27     elif trainalg == 2:
28         classifier = sc.Gausskernel(Gstrn,lstrn)
29     elif trainalg == 3:
30         classifier = sc.Ffnbp(Gstrn,lstrn,L,epochs)
31     elif trainalg == 4:
32         classifier = sc.Ffncg(Gstrn,lstrn,L,epochs)
33     elif trainalg == 5:
34         classifier = sc.Ffnekf(Gstrn,lstrn,L,epochs)
35     elif trainalg == 6:
36         classifier = sc.Dnn_keras(Gstrn,lstrn,L,epochs)
37     elif trainalg == 7:
38         classifier = sc.Svm(Gstrn,lstrn)
39     if classifier.train() is not None:
40         return classifier.test(Gstst,lstst)
41     else:
42         return None
```

```
execution time: 2511.2689793109894
misclassification rate: 0.045377
standard deviation: 0.007194
```

### 7.2.4 模型比较

误分类率的良好值约为$\theta \approx 0.05$。为了声称两个不同分类器产生的两个速率存在显著差异，一个经验法则是它们应至少相差两个标准差。一个常用的启发式方法（van Niel et al., 2005）是选择总共$n \approx 30 \cdot N \cdot K$个训练样本，其中，一如既往，$N$是数据维度，$K$是类别数。对于使用$N = 4$个主成分和$K = 10$个类别的ASTER PCA图像分类示例，这给出$n \approx 30 \cdot 4 \cdot 10 = 1200$。如果要保留三分之一用于测试，则数量应增加到$1200 \cdot 3/2 = 1800$。但假设我们希望声称，例如，误分类率0.05和0.06存在显著差异。那么，根据我们的经验法则，它们的标准差应不大于0.005。根据公式(7.11)，这意味着$0.05(1-0.05)/n \approx 0.005^2$，或者$n \approx 2000$个观测值仅用于测试。由于我们处理的是像素数据，这个测试观测值数量（假设有足够的训练区域可用）仍然是现实的。

为了以更精确的方式决定分类器$A$是否优于分类器$B$，必须制定一个假设检验。我们已经看到，单个误分类$Y_A$和$Y_B$近似服从正态分布。如果它们也是独立的，那么检验统计量

$$S = \frac{Y_A - Y_B}{\sqrt{\text{var}(Y_A) + \text{var}(Y_B)}}$$

在零假设$\theta_A = \theta_B$下将服从标准正态分布。事实上，误分类率的独立性并不成立，因为它们是使用同一组测试数据确定的。

存在计算成本高昂的替代方法。这里的关键词是交叉验证，如前一节所讨论的，以及*自助法（bootstrapping）*；参见Weiss和Kulikowski（1991）第2章，其中有出色的介绍。例如，假设进行了一系列$p$次试验。在第$i$次试验中，训练数据像以前一样随机按2:1的比例划分为训练集和测试集。然后在这两组数据上训练并测试两个分类器，得到由随机变量$Y_A^i$和$Y_B^i$表示的误分类数。如果差值$Y_i = Y_A^i - Y_B^i, i = 1 \dots p$是独立且正态分布的，那么可以构造一个Student-t统计量来检验平均误分类数相等的零假设：

$$T = \frac{\bar{Y}}{\sqrt{S/p}},$$其中

$$\bar{Y} = \frac{1}{p} \sum_{i=1}^{p} Y_i, \quad S = \frac{1}{p-1} \sum_{i=1}^{p} (Y_i - \bar{Y})^2.$$

统计量 $T$ 服从自由度为 $p-1$ 的学生t分布；参见公式 (2.80)。

这种方法存在一些反对意见，最明显的仍然是需要重复进行训练/测试循环多次（通常 $p \approx 30$）。此外，正如 Dietterich (1998) 在对几种此类测试程序的比较研究中指出的，$Y_i$ 并非正态分布，因为 $Y_A^i$ 和 $Y_B^i$ 并不独立。他考虑了一种*非参数*假设检验，可以避免这些问题，我们将在此采用这种方法；另见 Ripley (1996)。

在训练完两个待比较的分类器后，对于测试数据的分类，可以区分以下事件：

$\bar{A}B$, $A\bar{B}$, $\bar{A}\bar{B}$, 和 $AB$。

事件 $\bar{A}B$ 表示*测试样本被A错误分类但被B正确分类*，而 $A\bar{B}$ 表示*测试样本被A正确分类但被B错误分类*，依此类推。与之前一样，我们定义随机变量：

$X_{\bar{A}B}$, $X_{A\bar{B}}$, $X_{\bar{A}\bar{B}}$ 和 $X_{AB}$

其中

$X_{\bar{A}B}(\bar{A}B) = 1, \quad X_{\bar{A}B}(A\bar{B}) = X_{\bar{A}B}(\bar{A}\bar{B}) = X_{\bar{A}B}(AB) = 0,$

其概率质量函数为

$\Pr(X_{\bar{A}B} = 1) = \theta_{\bar{A}B}, \quad \Pr(X_{\bar{A}B} = 0) = 1 - \theta_{\bar{A}B}.$

对 $X_{A\bar{B}}$, $X_{\bar{A}\bar{B}}$ 和 $X_{AB}$ 也做出相应的定义。

现在，在比较两个分类器时，我们关注事件 $\bar{A}B$ 和 $A\bar{B}$。如果前者的数量显著小于后者的数量，那么A优于B，反之亦然。事件 $\bar{A}\bar{B}$（即*两种*方法都表现不佳）被排除在外。

对于 $n$ 个测试样本，随机变量

$Y_{\bar{A}B} = X_{\bar{A}B_1} + \dots X_{\bar{A}B_n} \quad \text{和}$
$Y_{A\bar{B}} = X_{A\bar{B}_1} + \dots X_{A\bar{B}_n}$

是相应事件的频数。于是我们有

$\langle Y_{\bar{A}B} \rangle = n\theta_{\bar{A}B}, \quad \text{var}(Y_{\bar{A}B}) = n\theta_{\bar{A}B}(1 - \theta_{\bar{A}B})$
$\langle Y_{A\bar{B}} \rangle = n\theta_{A\bar{B}}, \quad \text{var}(Y_{A\bar{B}}) = n\theta_{A\bar{B}}(1 - \theta_{A\bar{B}}).$

我们预期 $\theta_{\bar{A}B} \ll 1$，即 $\text{var}(Y_{\bar{A}B}) \approx n\theta_{\bar{A}B} = \langle Y_{\bar{A}B} \rangle$。$Y_{A\bar{B}}$ 的情况也类似。因此，随机变量

$\frac{Y_{\bar{A}B} - \langle Y_{\bar{A}B} \rangle}{\sqrt{\langle Y_{\bar{A}B} \rangle}} \quad \text{和} \quad \frac{Y_{A\bar{B}} - \langle Y_{A\bar{B}} \rangle}{\sqrt{\langle Y_{A\bar{B}} \rangle}}$

近似服从标准正态分布。

在原假设（两个分类器等效）下，$Y_{\bar{A}B}$ 和 $Y_{A\bar{B}}$ 的期望值满足

$\langle Y_{\bar{A}B} \rangle = \langle Y_{A\bar{B}} \rangle =: \langle Y \rangle$。

我们构建McNemar检验统计量

$S = \frac{(Y_{\bar{A}B} - \langle Y \rangle)^2}{\langle Y \rangle} + \frac{(Y_{A\bar{B}} - \langle Y \rangle)^2}{\langle Y \rangle}$, (7.18)

它服从自由度为1的卡方分布；参见第2.1.5节以及例如 Siegel (1965)。令 $y_{\bar{A}B}$ 和 $y_{A\bar{B}}$ 为实际测量到的事件数。则均值 $\langle Y \rangle$ 估计为

$\langle \hat{Y} \rangle = \frac{y_{\bar{A}B} + y_{A\bar{B}}}{2}$

因此，检验统计量 $S$ 的一个实现值为

$s = \frac{(y_{\bar{A}B} - \frac{y_{\bar{A}B}+y_{A\bar{B}}}{2})^2}{\frac{y_{\bar{A}B}+y_{A\bar{B}}}{2}} + \frac{(y_{A\bar{B}} - \frac{y_{\bar{A}B}+y_{A\bar{B}}}{2})^2}{\frac{y_{\bar{A}B}+y_{A\bar{B}}}{2}}$。

经过一些代数运算，该表达式可简化为

$s = \frac{(y_{\bar{A}B} - y_{A\bar{B}})^2}{y_{\bar{A}B} + y_{A\bar{B}}}$. (7.19)

通常对公式 (7.19) 进行修正，写成如下形式

$s = \frac{(|y_{\bar{A}B} - y_{A\bar{B}}| - 1)^2}{y_{\bar{A}B} + y_{A\bar{B}}}$, (7.20)

这近似考虑了统计量是离散的而卡方分布是连续的这一事实。根据卡方分布的分位数，在5%显著性水平下，拒绝错误分类率相等的原假设的临界区域是 $s \geq 3.841$。Python脚本 mcNemar.py（附录C）基于测试结果文件比较两个分类器，输出 $y_{\bar{A}B}$, $y_{A\bar{B}}$, $s$ 和 $P$ 值 $1 - P_{\chi^2;1}(s)$。以下是比较ASTER场景的SVM和神经网络分类器的示例：具有两个隐藏层的神经网络训练了500个周期：

```
%run scripts/mcnemar \nimagery/AST_20070501_pca_SVM.tst \nimagery/AST_20070501_pca_Dnn(tensorflow).tst

========================
      McNemar test
========================
```

第一个分类器：
SVM测试结果，针对 imagery/AST_20070501_pca.tif
2024年4月21日 星期日 17:54:10
分类图像：imagery/AST_20070501_pca_class.tif
类别概率图像：无

第二个分类器：
Dnn(tensorflow)测试结果，针对 imagery/AST_20070501_pca.tif
2024年4月21日 星期日 17:52:31
分类图像：imagery/AST_20070501_pca_class.tif
类别概率图像：无

测试样本数：2364
类别数：10
第一个分类器：98
第二个分类器：86
McNemar统计量：0.782609
P值：0.376344

在这种情况下，尽管神经网络似乎“更好”，但在5%显著性水平下无法拒绝原假设，而将高斯核分类器与神经网络进行比较时，我们得出结论：在5%显著性水平下，高斯核确实更好：

```
run scripts/mcnemar \nimagery/AST_20070501_pca_Gausskernel.tst \nimagery/AST_20070501_pca_Dnn(tensorflow).tst
...
测试样本数：2364
类别数：10
第一个分类器：54
第二个分类器：91
McNemar统计量：9.441379
P值：0.002121
```

## 7.3 集成方法

通过将多个分类器组合成一个*集成*或*委员会*，然后应用某种投票方案来泛化到新数据，有时可以进一步提高分类器的准确性。Polikar (2006) 对基于集成的系统提供了极好的介绍。其基本思想是生成多个分类器，并以一种能够改进任何单个分类器性能的方式将它们组合起来。这意味着组合后的分类器在*不同*的样本上犯错，进而意味着每个分类器应尽可能独特，特别是在错误分类的实例方面 (Polikar, 2006)。实现这种独特性的一种方法是为每个分类器使用不同的训练集，例如，通过有放回地重新采样训练数据，这个过程被称为“自助聚合”或简称 *bagging* (Breiman, 1996)；参见下面的第7.3.2节和练习2。

作为集成方法的代表，我们首先考虑一种强大的技术，称为*自适应提升*或简称 *AdaBoost* (Freund and Shapire, 1996)，然后是一个*随机森林*分类器的例子。

### 7.3.1 自适应提升

AdaBoost涉及训练一系列分类器，对难以分类的数据给予越来越大的重视，然后将这一系列组合起来以减少总体训练误差。AdaBoost最初是为组合二元分类器（即两类问题）而提出的。然而，Freund 和 Shapire (1997) 提出了两种多类扩展，其中更常用的是 *AdaBoost.M1*。在下文中，我们将把AdaBoost.M1应用于神经网络分类器的集成。关于神经网络自适应提升的其他例子，参见 Schwenk 和 Bengio (2000) 以及 Murphey 等人 (2001)。

为了说明自适应提升的思想，考虑第6章中前馈神经网络分类器的训练，当只有两个类别可供选择时。利用随机训练，我们通过最小化局部代价函数（公式 (6.34)）来训练网络，该函数基于随机选择的带标签样本。开始时，训练数据是均匀采样的，例如在清单6.4的反向传播训练算法中就是这样做的。我们可以用均匀离散概率分布来表示这种采样方案

$p_1(\nu) = 1/m, \quad \nu = 1 \dots m,$

覆盖 $m$ 个训练样本。令 $U_1$ 为训练程序完成后被错误分类的样本集。则分类误差由下式给出

$\epsilon_1 = \sum_{\nu \in U_1} p_1(\nu).$

现在让我们找到一个新的采样分布 $p_2(\nu)$，使得训练好的分类器如果按照该分布进行训练，将达到50%的错误率。换句话说，它的表现将与无信息的随机猜测一样好。其意图是通过新的分布，实现一个新的分类器-训练集组合，使其与刚刚使用的组合尽可能不同。我们通过将正确分类样本的概率降低一个因子 $\beta_1 < 1$ 来获得新的分布 $p_2(\nu)$，使得获得的准确率为1/2，即，

$$\frac{1}{2} = \sum_{\nu \in U_1} p_2(\nu) = \sum_{\nu \notin U_1} p_2(\nu) = \frac{1}{Z} \sum_{\nu \notin U_1} \beta_1 p_1(\nu) = \frac{1}{Z} \beta_1 (1 - \epsilon_1). \quad (7.21)$$

分母 $Z$ 是一个归一化因子，确保 $\sum_{\nu} p_2(\nu) = 1$，从而 $p_2(\nu)$ 确实是一个概率分布，

$$Z = \sum_{\nu \in U_1} p_1(\nu) + \beta_1 \sum_{\nu \notin U_1} p_1(\nu) = \epsilon_1 + \beta_1 (1 - \epsilon_1). \quad (7.22)$$

结合公式 (7.21) 和 (7.22) 可得

$$\beta_1 = \frac{\epsilon_1}{1 - \epsilon_1}. \quad (7.23)$$

如果我们现在针对 $p_2(\nu)$ 训练网络，我们将（希望）得到一个不同的错误分类训练样本集 $U_2$，并相应地得到一个不同的分类误差

$$\epsilon_2 = \sum_{\nu \in U_2} p_2(\nu).$$

这导致一个新的缩减因子 $\beta_2$，然后重复该过程。当然，该序列必须在 $i$ 个分类器处终止，当 $\epsilon_{i+1} > 1/2$ 时，因为此时错误分类的样本无法再被强调，因为 $\beta_{i+1} > 1$。

在泛化阶段，每个分类器的“重要性”被设定为 $\beta_i$ 的某个函数，$\beta_i$ 越小，分类器越重要。正如我们将在下文看到的，一个合适的权重是 $\log(1/\beta_i)$。因此，如果 $C_k$ 是将特征向量 $\mathbf{g}$ 分类为 $k$ 的网络集合，那么该类别获得“投票”

$$V_k = \sum_{i \in C_k} \log(1/\beta_i), \quad k = 1, 2,$$

之后 $\mathbf{g}$ 被分配给获得最高票数的类别。

为了更精确地阐述，我们将神经网络分类器为输入观测 $\mathbf{g}(\nu)$ 生成的*假设*定义为

$$h(\mathbf{g}(\nu)) = h(\nu) = \arg \max_k (m_k(\mathbf{g}(\nu))), \quad \nu = 1 \dots m. \quad (7.24)$$

这仅仅是输出神经元信号最大的索引。对于两类问题，$h(\nu) \in \{1, 2\}$。假设 $k(\nu)$ 是观测 $\mathbf{g}(\nu)$ 的标签。遵循 Freund 和 Shapire (1997) 的方法，定义指示符

$$[[h(\nu) \neq k(\nu)]] = \begin{cases} 1 & \text{如果假设 } h(\nu) \text{ 不正确} \\ 0 & \text{如果正确。} \end{cases} \quad (7.25)$$

使用这种符号，我们可以为应用于两类问题的神经网络序列给出自适应提升算法的精确表述。

然后我们可以证明关于该序列总体训练误差上界的定理。首先，是该算法：

## 算法 (AdaBoost)

1.  定义初始均匀概率分布 $p_1(\nu) = 1/m, \nu = 1\dots m$，以及序列中分类器的数量 $N_c$。定义初始权重 $w_1(\nu) = p_1(\nu), \nu = 1\dots m$。
2.  对于 $i = 1\dots N_c$ 执行以下操作：
    (a) 设置 $p_i(\nu) = w_i(\nu) / \sum_{\nu'=1}^m w_i(\nu'), \nu = 1\dots m$。
    (b) 使用采样分布 $p_i(\nu)$ 训练一个网络，得到假设 $h_i(\nu), \nu = 1\dots m$。
    (c) 计算误差 $\epsilon_i = \sum_{\nu=1}^m p_i(\nu)[[h_i(\nu) \neq k(\nu)]]$。
    (d) 设置 $\beta_i = \epsilon_i / (1 - \epsilon_i)$。
    (e) 根据以下公式确定新权重 $w_{i+1}$：
        $w_{i+1}(\nu) = w_i(\nu)\beta_i^{1-[[h_i(\nu)\neq k(\nu)]]}, \nu = 1\dots m$。
3.  给定一个未标记的观测 $\mathbf{g}$，获得每个类别获得的总票数，
    $V_k = \sum_{\{i|h_i(\mathbf{g})=k\}} \log(1/\beta_i), \quad k = 1,2,$
    并将 $\mathbf{g}$ 分配给票数最高的类别。

AdaBoost 算法中的训练误差是当放入上述步骤 3 的投票程序时将被错误分类的训练样本的比例。我们有以下定理（证明见附录 A）：

## 定理 7.1

算法 AdaBoost 的训练误差 $\epsilon$ 的上界为
$$\epsilon \leq 2^{N_c} \prod_{i=1}^{N_c} \sqrt{\epsilon_i(1 - \epsilon_i)}. \tag{7.26}$$

该定理告诉我们，只要序列中的每个分类器都能返回一个误差 $\epsilon_i < 1/2$，训练误差将呈指数级趋近于零。可以证明（Freund 和 Shapire, 1997），该结果对于多类情况 $K > 2$ 也成立。此时提升算法被称为 AdaBoost.M1。

一个用于提升使用附录 B 的快速卡尔曼滤波算法训练的神经网络的 Python 脚本 `adaboost.py` 在附录 C 中有文档说明。Canty (2014) 中给出了一个 ENVI/IDL 版本。在 Python 脚本中（其摘录如清单 7.2 所示），一系列神经网络 $i = 1, 2, \dots$ 在根据分布 $p_1(\nu), p_2(\nu) \dots$ 选择的样本上进行训练，当 $\epsilon_{i'+1} \ge 1/2$ 或达到最大序列长度时，序列在 $i'$ 处终止。为了考虑到网络可能陷入代价函数局部最小值的情况，如果当前训练误差 $\epsilon_i$ 超过 1/2，则使用新的随机突触权重配置重新开始训练。给定网络的最大重启次数为五次，之后提升终止。序列中的分类器在第 6 章引入的面向对象框架中作为神经网络对象类的实例实现。总之，该算法如下：

### 算法（神经网络分类器序列的自适应提升）

1.  设置 $p_1(\nu) = 1/m, \nu = 1 \dots m$，其中 $m$ 是标记训练数据集中的观测数量。选择最大序列长度 $N_{max}$。设置 $i = 1$。
2.  设置 $r = 0$。
3.  创建一个新的神经网络实例 FFN($i$)，具有随机突触权重。使用采样分布 $p_i(\nu)$ 训练 FFN($i$)。令 $U_i$ 为训练程序完成后错误分类的训练观测集。
4.  计算 $\epsilon_i = \sum_{\nu \in U_i} p_i(\nu)$。如果 $\epsilon_i < 1/2$，则继续；否则，如果 $r < 5$，则设置 $r = r + 1$，销毁实例 FFN($i$)，并转到步骤 3；否则停止。
5.  设置 $\beta_i = \epsilon_i / (1 - \epsilon_i)$ 并更新分布：
$$p_{i+1}(\nu) = \frac{p_i(\nu)}{Z_i} \times \begin{cases} \beta_i & \text{如果 } \nu \notin U_i \\ 1 & \text{否则} \end{cases}, \quad \nu = 1 \dots m,$$
其中 $Z_i = \sum_{\nu \in U_i} p_i(\nu) + \beta_i \sum_{\nu \notin U_i} p_i(\nu)$。
6.  设置 $i = i + 1$。如果 $i > N_{max}$，则停止；否则转到步骤 2。

在训练阶段，程序会打印提升序列的训练误差和泛化误差：

```
run scripts/adaboost -p [1,2,3,4,5] -L [10] -n 75 imagery/AST_20070501_pca.tif imagery/train.shp

Training with ADABOOST.M1 and 5 epochs per ffn
reading training data...
running instance: 1 trial: 1
train error: 0.034181 test error: 0.033841
running instance: 2 trial: 1
```

### 清单 7.2：神经网络的自适应提升（摘自脚本 adaboost.py）。

```python
1     errtrn = []
2     errtst = []
3     # 初始概率分布
4     p = np.ones(mtrn)/mtrn
5     # 循环遍历网络实例
6     start = time.time()
7     instance = 1
8     while instance<instances:
9         trial = 1
10        while trial < 6:
11            print('running instance:%i trial:%i' %(instance,trial))
12            # 实例化一个 ffn 并训练它
13            ffn = Ffnekfab(Xstrn,Lstrn,p,L,epochs)
14            ffn.train()
15            # 确定 beta
16            labels,_ = ffn.classify(Xstrn)
17            labels -= 1
18            idxi = np.where(labels != labels_train)[0]
19            idxc = np.where(labels == labels_train)[0]
20            epsilon = np.sum(p[idxi])
21            beta = epsilon/(1-epsilon)
22            if beta < 1.0:
23                # 继续
24                ffns.append(ffn)
25                alphas.append(np.log(1.0/beta))
26                # 更新分布
27                p[idxc] = p[idxc]*beta
28                p = p/np.sum(p)
29                # 训练误差
30                labels,_=seq_class(ffns,Xstrn,alphas,K)
31                tmp=np.where(labels!=labels_train,1,0)
32                errtrn.append(np.sum(tmp)/float(mtrn))
33                # 测试误差
34                labels,_=seq_class(ffns,Xstst,alphas,K)
35                tmp = np.where(labels!=labels_test,1,0)
36                errtst.append(np.sum(tmp)/float(mtst))
37                print('train error:%f test error:%f'%(errtrn[-1],errtst[-1]))
38                # 此实例完成
39                trial = 6
40                instance += 1
41            else:
42                trial += 1
```

![](img/906c77cfcabe075f5091d91461511e4a_333_0.png)

**图 7.3**
神经网络集成的自适应提升训练。

```
train error: 0.031263 test error: 0.031303
running instance: 3  trial: 1
train error: 0.031055 test error: 0.029611
running instance: 4  trial: 1
train error: 0.030221 test error: 0.030034
running instance: 5  trial: 1
train error: 0.030221 test error: 0.030880
...
...
running instance: 43  trial: 1
running instance: 43  trial: 2
train error: 0.027303 test error: 0.029611
running instance: 44  trial: 1
train error: 0.027303 test error: 0.029611
running instance: 45  trial: 1
running instance: 45  trial: 2
train error: 0.027303 test error: 0.029188
running instance: 46  trial: 1
train error: 0.027095 test error: 0.029611
running instance: 47  trial: 1
train error: 0.027095 test error: 0.029611
running instance: 48  trial: 1
running instance: 48   trial: 2
running instance: 48   trial: 3
train error: 0.026886 test error: 0.029188
running instance: 49   trial: 1
train error: 0.026469 test error: 0.030034
elapsed time 1235.8035917282104
```

图 7.3 展示了ASTER场景训练/测试数据集的一个示例。同样使用了五个主成分进行训练，在测试数据上实现了约0.029的分类误差。关于与其他分类器的详细比较，请参见Canty (2009)。

### 7.3.2 二元决策树与随机森林

使用*决策树*（无论是二元还是其他类型）进行分类和回归是一个广泛的领域；入门介绍可参见Géron (2023)。在本文中，我们专门处理多光谱卫星图像，因此将继续沿用迄今为止为分类算法选择的符号。训练是针对一组代表性的多光谱像素强度向量$\boldsymbol{g}$及其各自的类别标签$\ell$进行的。参考图7.4的简单决策树，根节点$\mathcal{T}_n$，$n=1$，由训练数据集组成

$$\mathcal{T}_1 = \{\boldsymbol{g}(\nu), \ell(\nu)\}, \quad \nu = 1 \dots m_1, \tag{7.27}$$

其中$m_1$是训练观测数，$\boldsymbol{g}(\nu)$是第$\nu$个观测向量，且

$$\ell(\nu) \in \mathcal{K} = \{1 \dots K\} \tag{7.28}$$

是其类别标签，这里简单地是一个整数。训练包括从根节点开始生长二叉树。初始目标是根据一个规则将$\mathcal{T}_1$分成两个子集$\mathcal{T}_2^L$和$\mathcal{T}_2^R$，该规则将$\boldsymbol{g}$的一个（且仅一个）分量与一个阈值进行比较：

$$\begin{aligned}
\mathcal{T}_2^L(\phi) &= \{(\boldsymbol{g}, \ell) \mid g_i \le t_1\} \\
\mathcal{T}_2^R(\phi) &= \mathcal{T}_1 \setminus \mathcal{T}_2^L(\phi).
\end{aligned} \tag{7.29}$$

这里$\phi$表示候选分裂$\phi = (i, t_1)$，即选择观测向量$\boldsymbol{g}(\nu)$的第$i$个分量和一个相应的阈值$t_1$。数据集$\mathcal{T}_1$中类别$\ell$的观测比例由下式给出

$$p_{1\ell} = \frac{1}{m_1} \sum_{\ell' \in \mathcal{T}_1} \delta_{\ell' \ell}. \tag{7.30}$$

![](img/906c77cfcabe075f5091d91461511e4a_335_0.png)

**图 7.4**
一个包含一个根节点、一个内部节点和三个叶节点的二元决策树。

其中$\delta_{\ell\ell}$是克罗内克δ函数。选择$\phi$的一个常用准则是所谓的*基尼不纯度*，对于根节点$\mathcal{T}_1$，由下式给出

$$G(\mathcal{T}_1) = \sum_{\ell=1}^{K} p_{1\ell}(1 - p_{1\ell}). \tag{7.31}$$

如果$\mathcal{T}_1$只包含一个类别，那么不纯度显然为$G(\mathcal{T}_1) = 0$。当然情况并非如此。为了找到从根节点出发的最佳分支，我们根据每个子集中的观测数$m_1^L$和$m_1^R$加权，确定左右子集的平均不纯度

$$\hat{G}(\mathcal{T}_1, \phi) = \frac{m_1^L}{m_1} G(\mathcal{T}_2^L(\phi)) + \frac{m_1^R}{m_1} G(\mathcal{T}_2^R(\phi)), \tag{7.32}$$

*以意大利统计学家Corrado Gini (1884–1965)命名。

并寻找使该值最小化的分裂$\phi$。*这确定了观测向量的最优分量$g_i$以及在公式7.29中与之比较的阈值$t_1$。如图7.4所示，该过程是递归的（图中仅在子集$\mathcal{T}_2^R$上进行），持续进行直到达到停止准则，例如最大树深度或最小子集规模。然后，树的每个叶节点或终端节点由该节点中观测数最多的类别标记。该算法被称为CART（分类与回归树）。

在预测阶段，未标记的观测$\boldsymbol{g}$通过树进行传递，并根据它们到达的叶节点进行分类。在或多或少平衡的树中，即使对于大型训练集，预测时间也非常快。关于用于控制树生长和避免过拟合的超参数（正则化）的更详细讨论，请参见Géron (2023)。

*随机森林*被正式引入监督分类器的武器库是在Leo Breiman 2001年的一篇论文中，他在文中描述了一种构建不相关决策树分类器集成或“森林”的方法，这些分类器使用上述CART程序进行训练。在其最一般的形式中，随机森林是

> **定义 7.1** (Breiman, 2001) ... 一个由树结构分类器$h(\boldsymbol{g}, \Phi_j)$，$j = 1, \dots$组成的分类器，其中$\Phi_j$是独立同分布的随机向量，每棵树对输入$\boldsymbol{g}$的最流行类别投一票。

对于第$j$棵树，生成一个随机向量$\Phi_j$，它独立于过去的随机向量$\Phi_1 \dots \Phi_{j-1}$，但具有相同的分布。使用训练集和$\Phi_j$生长一棵树，得到一个用于输入向量$\boldsymbol{g}$的分类器$h(\boldsymbol{g}, \Phi_j)$。虽然单棵树的预测对其训练集中的噪声高度敏感，但许多不相关树的平均值则不然，从而降低了方差。

具体来说，我们可以选择刚刚描述的二元决策树作为分类器，并对集成应用装袋法。也就是说，使用随机选择的有放回重采样向量$\Phi_j$训练森林中的每个分类器，然后选择集成中最频繁的预测作为输入观测$\boldsymbol{g}$的类别（多数投票）。该算法非常适合并行计算，因为每棵树都可以独立于集成中的其他树进行训练。预测阶段也是如此。

与第6章的支持向量机分类器一样，sklearn中提供了用于决策树和装袋的便捷Python类，即sklearn.tree.DecisionTreeClassifier()和sklearn.ensemble.BaggingClassifier()。清单7.3是一个用于随机森林的包装类RF()

*对于每个特征，数据点根据特征值排序，并评估每对连续值之间的分裂。

清单7.3：用于随机森林分类的类（摘自Python模块supervisedclass.py）。

```python
class RF(object):
    '''Random Forest Classifier'''
    def __init__(self, Gs, ls, mnl=50, nest=500):
        self._Gs = Gs
        self._ls = np.argmax(ls, axis=1)
        self._clf = BaggingClassifier(
            DecisionTreeClassifier(max_leaf_nodes=mnl),
            n_estimators=nest, n_jobs=-1)

    def train(self):
        try:
            self._clf.fit(self._Gs, self._ls)
            return True
        except Exception as e:
            print('Error: %s' % e)
            return None

    def classify(self, Gs):
        classes = self._clf.predict(Gs) + 1
        probs = self._clf.predict_proba(Gs)
        return (classes, probs)
```

监督分类，通常从脚本classify.py调用以将其应用于多光谱图像。

决策树和装袋分类器中都有大量的正则化参数*；然而，为了说明，接受大多数默认值就足够了（但请参见练习3）。随机森林算法通过命令行参数-a 8选择：

```
run scripts/classify -p [1,2,3,4,5] -a 8 imagery/AST_20070501_pca.tif imagery/train.shp
```

```
Training with RF
reading training data...
...
thematic map written to: imagery/AST_20070501_pca_class.tif
test results written to: imagery/AST_20070501_pca_RF.tst
done
```

之后我们可以比较测试结果，例如与第6章的高斯核方法进行比较：

*https://scikit-learn.org/stable/modules/classes.html#module-sklearn.ensemble

%run scripts/mcnemar \n    imagery/AST_20070501_pca_Gausskernel.tst \n    imagery/AST_20070501_pca_RF.tst

==============================
        McNemar 检验
==============================
第一个分类器：
Gausskernel 测试结果，针对 imagery/AST_20070501_pca.tif
2024年4月21日 星期日 18:02:04
分类图像：imagery/AST_20070501_pca_class.tif
类别概率图像：无

第二个分类器：
RF 测试结果，针对 imagery/AST_20070501_pca.tif
2024年4月22日 星期一 17:15:55
分类图像：imagery/AST_20070501_pca_class.tif
类别概率图像：无

测试观测数：2364
类别数：10
第一个分类器：65
第二个分类器：84
McNemar 统计量：2.422819
P 值：0.119580

因此，在 5% 的显著性水平下，不能断定高斯核分类器在所选超参数下的性能优于随机森林。

## 7.4 极化 SAR 图像的分类

我们在第 6 章第 6.3 节中看到了如何为正态分布的光学/红外像素推导贝叶斯最大似然分类器。对于第 5 章讨论的全极化 m-视 SAR 数据，图像观测值以复协方差矩阵形式表示

$$\bar{c} = \frac{1}{m}x,$$

其中

$$x = \sum_{\nu=1}^{m} s(\nu)s(\nu)^{\dagger}, \quad s = (s_{hh}, \sqrt{2}s_{hv}, s_{vv})^{T}.$$

相应的随机矩阵 $\boldsymbol{X}$，如前所述，将服从复 Wishart 分布，公式 (2.62)，

$$p_{W_c}(\boldsymbol{x}) = \frac{|\boldsymbol{x}|^{(m-N)} \exp(-\mathrm{tr}(\boldsymbol{\Sigma}^{-1}\boldsymbol{x}))}{\pi^{N(N-1)/2} |\boldsymbol{\Sigma}|^m \prod_{i=1}^N \Gamma(m+1-i)}, \quad (7.33)$$

其中 $N$ 是协方差矩阵的维度：对于四极化 SAR 图像 $N=3$，对于双极化 $N=2$，对于单极化 $N=1$。* 完全遵循第 6 章相同的论证（另见练习 4 和 Lee 等人 (1994)），我们可以为观测值 $\bar{\boldsymbol{c}}$ 推导出最大似然判别函数，即，

$$d_k(\bar{\boldsymbol{c}}) = \log(\mathrm{Pr}(k)) - m \left( \log|\boldsymbol{\Sigma}_k| + \mathrm{tr}(\boldsymbol{\Sigma}_k^{-1}\bar{\boldsymbol{c}}) \right). \quad (7.34)$$

在训练阶段，特定类别的复协方差矩阵 $\boldsymbol{\Sigma}_k$，$k=1\dots K$，使用 SAR 图像选定训练区域内的像素进行估计。

**表 7.1**
SAR 分类的 Kappa 值。

| 极化方式 | 滤波器 | Kappa | Sigma |
| :--- | :--- | :--- | :--- |
| 双极化 | 无 | 0.468 | 0.006 |
| 双极化 | MMSE | 0.558 | 0.006 |
| 四极化 | 无 | 0.619 | 0.005 |
| 四极化 | MMSE | 0.666 | 0.005 |

从公式 (7.34) 可以明显看出，当视数较大时，先验类别成员概率 $\mathrm{Pr}(k)$ 在分类中的作用会变小。事实上，如果我们设定所有先验概率相等，那么判别函数就简化为

$$d_k(\bar{\boldsymbol{c}}) = -\log|\boldsymbol{\Sigma}_k| - \mathrm{tr}(\boldsymbol{\Sigma}_k^{-1}\bar{\boldsymbol{c}}), \quad (7.35)$$

与视数 $m$ 无关。只要 $m$ 是整个图像的全局参数（对于视平均图像而言确实如此），这种独立性就成立。然而，如果在分类前应用了自适应滤波器，例如第 5 章的 MMSE 滤波器，那么 $m$ 可能会因不同的土地覆盖类别而略有变化。

一个示例（使用 ENVI/IDL 脚本计算；参见 Canty (2014)）如图 7.5 所示，其中使用 EMISAR 机载传感器（Conradsen 等人，2003）获取的四极化 SAR 图像，在应用和不应用第 5 章 MMSE 滤波器进行先验自适应滤波的情况下进行了分类。

*对于 $N=1$，公式 (7.33) 简化为伽马分布。

![](img/906c77cfcabe075f5091d91461511e4a_340_0.png)

**图 7.5**
在丹麦一个测试农业区获取的 EMISAR L 波段四极化 SAR 图像的最大似然分类，左图：未进行先验自适应滤波，右图：进行了先验自适应滤波。土地利用类别为：冬小麦（红色）、黑麦（绿色）、水体（蓝色）、春大麦（黄色）、燕麦（青色）、甜菜（品红色）、豌豆（紫色）、针叶林（珊瑚色）。

从定性上看，分类结果通过先验滤波得到了改善。这在表 7.1 中得到了定量证实，该表列出了使用第 7.2.1 节描述的 ct.py 脚本计算的 Kappa 系数。该表还显示了双极化*的 Kappa 值较低，证实了分类精度随着极化通道数的增加而显著提高。

## 7.5 高光谱图像分析

高光谱——与多光谱相对——图像结合了高或中等空间分辨率与高光谱分辨率。典型的遥感成像光谱仪生成超过两百个光谱通道。图 7.6 显示了机载可见光/红外成像光谱仪（AVIRIS）传感器在加利福尼亚海岸某区域获取的所谓*图像立方体*的一部分。图 7.7 显示了图像中单个像素的光谱。这类传感器产生的数据要复杂得多，并且与多光谱对应物相比，提供了

*在这种情况下，观测值是 2 × 2 矩阵；参见公式 (5.32)。

关于所考察反射表面的相应多得多的信息。

第 6 章和本章讨论的分类方法通常必须进行重大修改，以处理高光谱图像提供的大量数据。例如，AVIRIS 场景的协方差矩阵维度为 224 × 224，因此对图像或类别概率分布的建模要困难得多。这里我们谈论的是“不适定”分类问题，意味着可用的训练数据可能不足以充分估计模型参数，需要某种形式的降维（Richards, 2012）。我们将在下文中将讨论限制在光谱解混的概念上，这是一种常用于替代“传统”分类的方法，也是高光谱图像分析中最常见的技术之一。

### 7.5.1 光谱混合建模

在多光谱图像分类中，在观测尺度上，一个像素通常包含多种土地覆盖类别的混合，这一事实通常被视为二阶效应，并或多或少被忽略。在使用高光谱成像光谱仪时，可以定量地处理“混合像素”问题。虽然仍然可以谈论地表的分类，但训练数据现在由外部光谱库组成，或者在某些情况下，由图像本身导出的参考光谱组成。与外部光谱库的比较需要仔细关注大气校正。最终产品不是我们熟悉的像素离散标记，而是由图像平面或地图组成，显示每个像素位置处对观测反射率有贡献的地表物质的比例。

混合建模的基本前提是，在给定场景中，地表主要由少数几种具有特征光谱特性的常见物质主导。这些被称为*端元*，并且假设遥感系统捕获的光谱变异性可以通过端元的混合来建模。

假设有 $K$ 个端元和 $N$ 个光谱波段。将第 $i$ 个端元的光谱表示为列向量

$$\boldsymbol{m}^{i} = (m_{1}^{i}, m_{2}^{i} \dots m_{N}^{i})^{\top}$$

端元光谱矩阵 $\boldsymbol{M}$ 表示为

$$\boldsymbol{M} = (\boldsymbol{m}^{1} \dots \boldsymbol{m}^{K}) = \begin{pmatrix} m_{1}^{1} & \dots & m_{1}^{K} \\ \vdots & \ddots & \vdots \\ m_{N}^{1} & \dots & m_{N}^{K} \end{pmatrix},$$

每列对应一个端元。对于高光谱图像，我们总有 $K \ll N$，这与多光谱数据中 $K \approx N$ 的情况不同。

![](img/906c77cfcabe075f5091d91461511e4a_342_0.png)

**图 7.6**
1997年4月7日获取的圣莫尼卡山脉AVIRIS高光谱图像立方体，地面采样距离为20米。

![](img/906c77cfcabe075f5091d91461511e4a_342_1.png)

**图 7.7**
图7.6中一个像素位置的AVIRIS光谱。共有224个光谱波段，覆盖0.4–1.5微米波长区间。

测得的光谱，用随机向量$\boldsymbol{G}$表示，可以建模为端元的线性组合加上一个残差项$\boldsymbol{R}$，该残差项被理解为$\boldsymbol{G}$中未被混合模型解释的变化：

$$\boldsymbol{G} = \alpha_1 \boldsymbol{m}^1 + \dots + \alpha_K \boldsymbol{m}^K + \boldsymbol{R} = \boldsymbol{M}\boldsymbol{\alpha} + \boldsymbol{R}. \tag{7.36}$$

向量$\boldsymbol{\alpha} = (\alpha_1 \dots \alpha_K)^\top$包含待确定的非负混合系数。我们假设残差$\boldsymbol{R}$是一个均值为零、服从正态分布的随机向量，其协方差矩阵为

$$\boldsymbol{\Sigma}_R = \begin{pmatrix} \sigma_1^2 & 0 & \dots & 0 \\ 0 & \sigma_2^2 & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & \sigma_N^2 \end{pmatrix}.$$

标准化残差为$\boldsymbol{\Sigma}_R^{-1/2}\boldsymbol{R}$（为什么？），标准化残差的平方为

$$(\boldsymbol{\Sigma}_R^{-1/2}\boldsymbol{R})^\top (\boldsymbol{\Sigma}_R^{-1/2}\boldsymbol{R}) = \boldsymbol{R}^\top \boldsymbol{\Sigma}_R^{-1} \boldsymbol{R}. \tag{7.37}$$

然后，混合系数$\boldsymbol{\alpha}$可以通过在满足它们之和为1的条件下，最小化该量关于$\alpha_i$的值来确定，

$$\sum_{i=1}^K \alpha_i = 1, \tag{7.38}$$

并且所有系数均为非负，

$$\alpha_i \ge 0, \quad i = 1 \dots K. \tag{7.39}$$

暂时忽略方程(7.39)的要求，在方程(7.38)的约束下最小化方程(7.37)的拉格朗日函数为

$$L = \boldsymbol{R}^\top \boldsymbol{\Sigma}_R^{-1} \boldsymbol{R} + 2\lambda \left( \sum_{i=1}^K \alpha_i - 1 \right)$$
$$= (\boldsymbol{G} - \boldsymbol{M}\boldsymbol{\alpha})^\top \boldsymbol{\Sigma}_R^{-1} (\boldsymbol{G} - \boldsymbol{M}\boldsymbol{\alpha}) + 2\lambda \left( \sum_{i=1}^K \alpha_i - 1 \right),$$

最后一个等式由方程(7.36)得出。求解方程组

$$\frac{\partial L}{\partial \boldsymbol{\alpha}} = 0, \quad \frac{\partial L}{\partial \lambda} = 0,$$

并将$\boldsymbol{G}$替换为其观测值$\boldsymbol{g}$，我们得到混合系数的估计值（练习5）

$$\hat{\boldsymbol{\alpha}} = (\boldsymbol{M}^\top \boldsymbol{\Sigma}_R^{-1} \boldsymbol{M})^{-1} (\boldsymbol{M}^\top \boldsymbol{\Sigma}_R^{-1} \boldsymbol{g} - \lambda \mathbf{1}_K) \tag{7.40}$$
$$\hat{\boldsymbol{\alpha}}^\top \mathbf{1}_K = 1,$$

其中$\mathbf{1}_K$是$K$个1组成的列向量。第一个方程用已知量和$\lambda$确定混合系数。第二个方程可用于消去$\lambda$。忽略方程(7.39)中的约束是常见做法。然而，可以使用适当的数值方法来处理它（Nielsen, 2001）。

### 7.5.2 无约束线性解混

例如，如果我们使用MNF变换后的数据（见第3.4节），那么我们可以假设$\Sigma_R = I$。如果进一步忽略$\alpha$的两个约束，即方程(7.38)和(7.39)，这相当于假设端元光谱$M$能够完全解释观测值（除了随机噪声），那么方程(7.40)简化为$\alpha$的普通最小二乘估计，

$\hat{\alpha} = [(M^\top M)^{-1}M^\top]g.$

方括号中的表达式是矩阵$M$的伪逆，$\alpha$的协方差矩阵为$\sigma^2(M^\top M)^{-1}$，如第2.6.3节所述。更复杂的方法，适用于并非所有端元都已知的情况，将在练习中讨论。

### 7.5.3 内在端元与像素纯度

当$M$中所有$K$个端元的光谱库可用时，可以使用上述方法直接计算混合系数。光谱混合分析的主要产物是丰度图，显示了场景中端元组分的空间分布和丰度。如果此类外部数据不可用，则有各种策略可以从高光谱图像本身确定端元。

例如，第一步可以降低数据的维度。这可以通过第3.4.2节描述的最小噪声分量变换来实现：

```
run scripts/mnf.py imagery/97_radianz_registriert_voll

--------------MNF -----------------
Mon Apr 29 11:57:23 2024
Input imagery/97_radianz_registriert_voll
Signal to noise ratios:
[8.176397  5.2275453  4.3195086  2.9181838  2.5331788
2.2690113
```

*这至少适用于第3.4.1节的MNF变换。如果使用PCA/MNF算法（第3.4.2节），则$R$的分量必须首先除以变换的相应特征值。

![](img/906c77cfcabe075f5091d91461511e4a_345_0.png)

**图 7.8**
图7.6中图像MNF变换的信噪比。

```
2.195611    2.0360427    1.7489603    1.7093334    1.6091063
1.5357301
1.3793161    1.2976725    1.2197104    1.1656473    1.109391
1.0812812
...
...
MNFs written to: imagery/97_radianz_registriert_voll_mnf
elapsed time: 7.130625486373901
```

通过检查变换的信噪比，并仅保留值超过某个阈值的分量，可以显著减少维度；见图7.8。

然后可以使用所谓的*像素纯度指数*在降维后的特征空间中找到光谱最纯净或最极端的像素。光谱最纯净的像素通常对应于端元。这些像素必须位于数据云的角点、边缘或面上。PPI通过将*n*维散点图反复投影到随机单位向量上来计算。记录每次投影中的极端像素，并记录每个像素被标记为极端的次数。使用阈值来定义在投影向量末端有多少像素被标记为极端。该值应为数据方差的2到3倍，当使用MNF变换波段时，方差为1。通常需要至少约5000次迭代才能产生有用的结果。

当迭代完成后，会创建一个PPI图像，其中每个像素的强度对应于该像素被记录为极端的次数。明亮的像素通常是端元。端元投影回图像坐标后，也暗示了如果可行，可以进行地面真值测量的地点和位置。这种“数据驱动”的分析既有优点也有缺点。引用Mustard和Sunshine（1999）的话：

> 这种方法是可重复的，并且在客观分析数据集以评估总体维度和定义端元方面具有明显的优势。这种方法的主要缺点是它本质上是一种统计方法，依赖于场景及其组分的特定光谱方差。因此，得到的端元是数学构造，可能并不符合物理实际。

### 7.5.4 异常检测：RX算法

高光谱图像提供的高分辨率光谱信息使其经常用于所谓的*目标检测*，即发现通常具有军事或执法相关性的小尺度感兴趣特征。目标检测通常涉及两个步骤（Kwon和Nasrabadi，2005）：首先，通过无监督滤波程序定位局部光谱异常。其次，确定每个已识别异常的重要性，即它是否是目标。后一步通常涉及与已知光谱特征的比较。下面我们概述一个用于执行第一步的著名程序，即由Reed和Yu（1990）提出的*RX异常检测器*。它已在目标检测背景下被广泛使用，同样适用于多光谱图像。Theiler和Matsekh（2009）在异常变化检测的背景下讨论了该算法。

参考第2.5节引入的似然比检验，RX算法的推导是直接的。考虑一个局部邻域，例如多光谱或高光谱图像中的一个矩形窗口，并将中心像素区分为可能的异常。令$g(\nu)$，$\nu = 1 \dots m$，表示背景邻域中观测到的像素向量，$g(m+1)$为中心像素。我们构建以下原假设和备择假设：

$$H_0 : g(\nu) \sim \mathcal{N}(\mu_b, \Sigma_b), \quad \nu = 1 \dots m+1,$$
$$H_1 : g(\nu) \sim \mathcal{N}(\mu_b, \Sigma_b), \quad \nu = 1 \dots m, \quad g(m+1) \sim \mathcal{N}(\mu, \Sigma_b).$$

因此，原假设或无异常假设是窗口中的所有观测值都均匀采样自均值为$\mu_b$、协方差矩阵为$\Sigma_b$的多元正态分布。备择假设表明中心像素具有*相同*的协方差矩阵，但具有不同的

清单 7.4：异常检测（摘自脚本 `rx.py`）。

```
1    gdal.AllRegister()
2    infile = args[0]
3    path = os.path.dirname(infile)
4    basename = os.path.basename(infile)
5    root, ext = os.path.splitext(basename)
6    outfile = path+'/'+root+'_rx'+ext
7    print('------------------RX------------------')
8    print(time.asctime())
9    print('Input %s'%infile)
10   start = time.time()
11   # input image, convert to ENVI format
12   inDataset = gdal.Open(infile,GA_ReadOnly)
13   cols = inDataset.RasterXSize
14   rows = inDataset.RasterYSize
15   projection = inDataset.GetProjection()
16   geotransform = inDataset.GetGeoTransform()
17   driver = gdal.GetDriverByName('ENVI')
18   enviDataset = driver.CreateCopy('imagery/entmp',
19                                   inDataset)
20   inDataset = None
21   enviDataset = None
22   # RX-algorithm
23   img = envi.open('imagery/entmp.hdr')
24   arr = img.load()
25   rx = RX(background=calc_stats(arr))
26   res = rx(arr)
27   # output
28   driver = gdal.GetDriverByName('GTiff')
29   outDataset = driver.Create(outfile,cols,rows,1,
30                             GDT_Float32)
31   if geotransform is not None:
32       outDataset.SetGeoTransform(geotransform)
33   if projection is not None:
34       outDataset.SetProjection(projection)
35   outBand = outDataset.GetRasterBand(1)
36   outBand.WriteArray(np.asarray(res,np.float32),0,0)
37   outBand.FlushCache()
```

均值向量 $\mu$。在定义 2.7 的符号体系中，最大似然值由下式给出

$$\max_{\theta \in \omega_0} L(\theta) = \prod_{\nu=1}^{m+1} \exp \left( -\frac{1}{2} (g(\nu) - \hat{\mu}_b)^\top \hat{\Sigma}_b^{-1} (g(\nu) - \hat{\mu}_b) \right)$$

以及

$$\max_{\theta \in \omega} L(\theta) = \prod_{\nu=1}^{m} \exp\left(-\frac{1}{2}(g(\nu) - \hat{\mu}_b)^\top \hat{\Sigma}_b^{-1} (g(\nu) - \hat{\mu}_b)\right) \cdot \exp\left(-\frac{1}{2}(g(m+1) - \hat{\mu})^\top \hat{\Sigma}_b^{-1} (g(m+1) - \hat{\mu})\right),$$

其中 $\hat{\mu}_b$ 和 $\hat{\Sigma}_b$ 是背景均值和协方差矩阵的最大似然估计。但 $\hat{\mu} = g(m+1)$（只有一个观测值），因此上述方程中的最后一个指数因子为 1。因此，似然比检验的临界区域为

$$Q = \frac{\max_{\theta \in \omega_0} L(\theta)}{\max_{\theta \in \omega} L(\theta)} = \exp\left(-\frac{1}{2}(g(m+1) - \hat{\mu}_b)^\top \hat{\Sigma}_b^{-1} (g(m+1) - \hat{\mu}_b)\right) \leq k.$$

因此，当中心观测值 $g = g(m+1)$ 的马氏距离平方

$$d = (g - \hat{\mu}_b)^\top \hat{\Sigma}_b^{-1} (g - \hat{\mu}_b) \qquad (7.43)$$

超过某个阈值时，我们拒绝原假设（即不存在异常）。该距离用作 RX 异常检测器。在实践中，使用全局（而非局部）估计的背景统计参数 $\hat{\mu}_b$ 和 $\hat{\Sigma}_b$ 可以获得相当好的结果。

清单 7.4 展示了一个使用 Spy 包* 且仅允许全局背景统计的简单 Python 实现；另见附录 C。在第 12–19 行，输入图像文件名并将图像复制为 ENVI 标准格式，以便读入 Spy ImageFile 对象。这发生在第 23 和 24 行。在第 25 行，调用 RX 异常检测器来设置全局背景统计信息，结果（马氏距离平方图像）在第 26 行返回。本节末尾的图 7.9 展示了一个示例。

### 7.5.5 异常检测：核 RX 算法

如果模型中包含数据中可能存在的非线性关系，可以预期异常检测性能会有所提升。Kwon 和 Nasrabadi (2005) 提出了一种 RX 算法的核化变体。引用其引言：

> 传统的 RX 距离度量没有考虑不同波长光谱波段之间的高阶关系。需要利用目标或杂波光谱特征内不同光谱波段之间的非线性关系，以便更好地区分两种假设。此外，RX 算法中对两种假设 $H_0$ 和 $H_1$ 下分布的高斯假设通常不成立。

以下重现了他们推导的核 RX 算法，仅将其调整为我们的符号体系。

首先，我们将方程 (7.43) 中各项从线性输入空间到非线性特征空间的映射写为

$$g \rightarrow \phi(g) \equiv \phi$$
$$\hat{\mu}_b \rightarrow (\hat{\mu}_{\phi})_b \equiv \mu_{\phi}$$
$$\hat{\Sigma}_b \rightarrow (\hat{\Sigma}_{\phi})_b \equiv \Sigma_{\phi}.$$

右侧的定义用于简化符号。特征空间中 $m$ 个观测值的中心化数据矩阵为（参见方程 (4.30)）

$$\tilde{\Phi} = \begin{pmatrix} \tilde{\phi}(1)^\top \\ \vdots \\ \tilde{\phi}(m)^\top \end{pmatrix},$$

其中

$$\tilde{\phi}(\nu) = \phi(\nu) - \mu_{\phi}, \quad \nu = 1 \dots m, \quad \mu_{\phi} = \frac{1}{m} \sum_{\nu=1}^{m} \phi(\nu), \qquad (7.44)$$

$m$ 个观测值的 $m \times m$ 中心化核矩阵为

$$\tilde{\mathcal{K}} = \tilde{\Phi} \tilde{\Phi}^\top,$$

可使用方程 (4.31) 计算。在非线性特征空间中表达的马氏距离度量，方程 (7.43)，由下式给出

$$d_{\phi}(g) = (\phi - \mu_{\phi})^\top \Sigma_{\phi}^{-1} (\phi - \mu_{\phi}), \qquad (7.45)$$

我们希望将其纯粹用核函数表示。首先从协方差矩阵 $\Sigma_{\phi}$ 开始。它由外积给出

$$\Sigma_{\phi} = \frac{1}{m} \sum_{\nu=1}^{m} (\phi(\nu) - \mu_{\phi})(\phi(\nu) - \mu_{\phi})^\top = \frac{1}{m} \tilde{\Phi}^\top \tilde{\Phi}. \qquad (7.46)$$

令 $\boldsymbol{w}_{\phi}^{i}$，$i = 1 \dots r$，为其按特征值递减顺序排列的前 $r$ 个特征向量，并定义

$$\boldsymbol{W}_{\phi} = (\boldsymbol{w}_{\phi}^{1}, \dots \boldsymbol{w}_{\phi}^{r}).$$

通常，我们必须假设 $\Sigma_{\phi}$ 超过第 $r$ 个的特征值实际上为零。那么 $\Sigma_{\phi}$ 的特征分解由下式给出（参见方程 (1.49)）

$$\Sigma_{\phi} = \boldsymbol{W}_{\phi} \boldsymbol{\Lambda} \boldsymbol{W}_{\phi}^\top,$$

其中 $\mathbf{\Lambda}$ 是 $\mathbf{\Sigma}_{\phi}$ 前 $r$ 个特征值的对角矩阵。我们将方程 (7.45) 中的 $\mathbf{\Sigma}_{\phi}^{-1}$ 替换为伪逆，方程 (1.50)，

$$\mathbf{\Sigma}_{\phi}^{+} = \mathbf{W}_{\phi} \mathbf{\Lambda}^{-1} \mathbf{W}_{\phi}^{\top} \qquad (7.47)$$

回顾第 3 章的方程 (3.49) 将协方差矩阵的特征向量 $\mathbf{w}_i$ 用对偶向量 $\mathbf{\alpha}_i$（即中心化格拉姆矩阵的特征向量）表示。在非线性空间中，我们做同样的事情，将方程 (3.49) 写成（另见方程 (1.13)）

$$\mathbf{w}_{\phi}^i = \sum_{\nu=1}^{m} (\mathbf{\alpha}_i)_{\nu} \tilde{\phi}(\nu) = (\tilde{\phi}(1), \dots \tilde{\phi}(m)) \mathbf{\alpha}_i = \tilde{\mathbf{\Phi}}^{\top} \mathbf{\alpha}_i, \quad i = 1 \dots r, \qquad (7.48)$$

其中 $\mathbf{\alpha}_i$ 现在是中心化核矩阵的特征向量，即

$$\tilde{\mathcal{K}} \mathbf{\alpha}_i = \lambda_i \mathbf{\alpha}_i.$$

现在让我们将方程 (7.48) 写成矩阵形式，

$$\mathbf{W}_{\phi} = \tilde{\mathbf{\Phi}}^{\top} \mathbf{\alpha}, \qquad (7.49)$$

其中

$$\mathbf{\alpha} = (\mathbf{\alpha}_1, \dots \mathbf{\alpha}_r).$$

将方程 (7.49) 代入方程 (7.47)，我们得到

$$\mathbf{\Sigma}_{\phi}^{+} = \tilde{\mathbf{\Phi}}^{\top} \mathbf{\alpha} \mathbf{\Lambda}^{-1} \mathbf{\alpha}^{\top} \tilde{\mathbf{\Phi}}$$

因此，根据方程 (7.45)，距离度量为

$$d_{\phi}(\mathbf{g}) = (\phi - \mathbf{\mu}_{\phi})^{\top} \tilde{\mathbf{\Phi}}^{\top} \mathbf{\alpha} \mathbf{\Lambda}^{-1} \mathbf{\alpha}^{\top} \tilde{\mathbf{\Phi}} (\phi - \mathbf{\mu}_{\phi}). \qquad (7.50)$$

$\mathbf{\Sigma}_{\phi}$ 的特征值（出现在 $\mathbf{\Lambda}$ 的对角线上）实际上与中心化核矩阵 $\tilde{\mathcal{K}}$ 的特征值相同，只是相差一个因子 $1/m$。即，

$$\mathbf{\Sigma}_{\phi} \mathbf{w}_i = \mathbf{\Sigma}_{\phi} \tilde{\mathbf{\Phi}}^{\top} \mathbf{\alpha}_i = \frac{1}{m} \tilde{\mathbf{\Phi}}^{\top} \tilde{\mathbf{\Phi}} \tilde{\mathbf{\Phi}}^{\top} \mathbf{\alpha}_i = \frac{1}{m} \tilde{\mathbf{\Phi}}^{\top} \tilde{\mathcal{K}} \mathbf{\alpha}_i = \frac{1}{m} \tilde{\mathbf{\Phi}}^{\top} \lambda_i \mathbf{\alpha}_i = \frac{\lambda_i}{m} \mathbf{w}_i.$$

因此，$\tilde{\mathcal{K}}$ 的特征分解为

$$\tilde{\mathcal{K}} = m \mathbf{\alpha} \mathbf{\Lambda} \mathbf{\alpha}^{\top}$$

其伪逆为

$$\tilde{\mathcal{K}}^{+} = \frac{1}{m} \mathbf{\alpha} \mathbf{\Lambda}^{-1} \mathbf{\alpha}^{\top}. \qquad (7.51)$$

因此，我们可以将非线性异常检测器，方程 (7.50)，写成

$$d_{\phi}(\mathbf{g}) = m (\phi - \mathbf{\mu}_{\phi})^{\top} \tilde{\mathbf{\Phi}}^{\top} \tilde{\mathcal{K}}^{+} \tilde{\mathbf{\Phi}} (\phi - \mathbf{\mu}_{\phi}).$$

*http://www.spectralpython.net/index.html.

因子 $m$ 是无关的，可以忽略。为了完成该表达式的核化，考虑内积

$$\phi^\top \tilde{\Phi}^\top = \phi^\top (\tilde{\phi}(1) \dots \tilde{\phi}(m))$$
$$= \phi^\top ((\phi(1) \dots \phi(m)) - \boldsymbol{\mu}_\phi)$$
$$= ((\phi^\top \phi(1)) \dots (\phi^\top \phi(m))) - \frac{1}{m} \sum_{\nu=1}^m (\phi^\top \phi(\nu)),$$

或者，用对称核函数 $k(\boldsymbol{g}, \boldsymbol{g}') = \phi(\boldsymbol{g})^\top \phi(\boldsymbol{g}')$ 表示，

$$\phi^\top \tilde{\Phi}^\top = (k(\boldsymbol{g}(1), \boldsymbol{g}) \dots k(\boldsymbol{g}(m), \boldsymbol{g})) - \frac{1}{m} \sum_{\nu=1}^m k(\boldsymbol{g}(\nu), \boldsymbol{g}) =: \boldsymbol{\mathcal{K}}_{\boldsymbol{g}}.$$

类似地（练习7），可以证明

$$\boldsymbol{\mu}_\phi^\top \tilde{\Phi}^\top = \frac{1}{m} \sum_{\nu=1}^m (k(\boldsymbol{g}(\nu), \boldsymbol{g}(1)) \dots k(\boldsymbol{g}(\nu), \boldsymbol{g}(m))) - \frac{1}{m^2} \sum_{\nu, \nu'=1}^m k(\boldsymbol{g}(\nu), \boldsymbol{g}(\nu'))$$
$$= : \boldsymbol{\mathcal{K}}_{\boldsymbol{\mu}}.$$

$\boldsymbol{\mathcal{K}}_{\boldsymbol{\mu}}$ 中的第一项是未中心化核矩阵列平均值的行向量，第二项是未中心化核矩阵元素的总平均值。综合起来，我们最终得到

$$d_{\phi}(\boldsymbol{g}) = (\boldsymbol{\mathcal{K}}_{\boldsymbol{g}} - \boldsymbol{\mathcal{K}}_{\boldsymbol{\mu}}) \tilde{\boldsymbol{\mathcal{K}}}^+ (\boldsymbol{\mathcal{K}}_{\boldsymbol{g}} - \boldsymbol{\mathcal{K}}_{\boldsymbol{\mu}})^\top$$

作为我们的核化RX异常检测器。

清单7.5展示了用于核RX的Python脚本`krx.py`（附录C）的摘录。在常规的准备工作之后，样本观测向量被放入数组 $\mathbf{G}$（第10行），核矩阵及其居中版本在第16和17行确定。为了确定非零特征值的数量 $r$，居中核矩阵被对角化，其特征向量和特征值按降序排序（第20-23行）。然后，$r$ 被确定为超过机器容差的特征值数量（第24和25行）。居中核矩阵的伪逆，即公式(7.51)，在第28行计算。仅依赖于核矩阵的行向量 $\boldsymbol{\mathcal{K}}_{\boldsymbol{\mu}}$（Python/Numpy数组Ku）首先被确定（第31和32行）。然后，在`for`循环中，异常图像（马氏距离的平方，公式(7.53)）逐行计算。图7.9展示了一个比较RX和核RX检测器的例子。从定性上看，核化方法表现更好。

清单7.5：核化异常检测（摘自脚本krx.py）。

```python
1    #  image data matrix
2    GG = np.zeros((rows*cols,bands))
3    for b in range(bands):
4        band = inDataset.GetRasterBand(b+1)
5        GG[:,b] = band.ReadAsArray(0,0,cols,rows)
6                    .astype(float).ravel()
7    inDataset = None
8    #  random training data matrix
9    idx = np.random.randint(0,rows*cols,size=m)
10   G = GG[idx,:]
11   #  KRX-algorithm
12   print('------------------KRX------------------')
13   print(time.asctime())
14   print('Input %s'%infile)
15   start = time.time()
16   K,gma=auxil.kernelMatrix(G, k=1)
17   Kc = auxil.center(K)
18   print('GMA: %f'%gma)
19   #  pseudoinvert centered kernel matrix
20   lam, alpha = np.linalg.eigh(Kc)
21   idx = range(m)[::-1]
22   lam = lam[idx]
23   alpha = alpha[:,idx]
24   tol = max(lam)*m*np.finfo(float).eps
25   r = np.where(lam>tol)[0].shape[0]
26   alpha = alpha[:,:r]
27   lam = lam[:r]
28   Kci = alpha*np.diag(1./lam)*alpha.T
29   #  row-by-row anomaly image
30   res = np.zeros((rows,cols))
31   Ku = np.sum(K,0)/m - np.sum(K)/m**2
32   Ku = np.mat(np.ones(cols)).T*Ku
33   for i in range(rows):
34       if i % 100 == 0:
35           print('row: %i'%i )
36       GGi = GG[i*cols:(i+1)*cols,:]
37       Kg,_=auxil.kernelMatrix(GGi,G,gam=gma,k=1)
38       a = np.sum(Kg,1)
39       a = a*np.mat(np.ones(m))
40       Kg = Kg - a/m
41       Kgu = Kg - Ku
42       d = np.sum(np.multiply(Kgu,Kgu*Kci),1)
43       res[i,:] = d.ravel()
```

![](img/906c77cfcabe075f5091d91461511e4a_353_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_353_1.png)

图7.9
异常检测：左图，使用清单7.4中的脚本，从图6.1的ASTER图像所有9个波段计算出的RX异常图像的空间子集。右图，使用脚本`krx.py`（清单7.5）计算出的核RX异常图像。

## 7.6 卷积神经网络

在本章开头的第7.1节中，我们指出中高分辨率遥感图像具有相当程度的空间相关性，然后我们研究了将这种信息纳入逐像素监督分类方法后处理中的方法。一个相当明显的替代方法是尝试直接从观测到的多光谱数据中识别特征性的景观特征，而在图像分析的背景下，这正是卷积神经网络（CNN）的设计目的。CNN由多层组成，这些层能够自动且自适应地从输入图像中学习特征的空间层次结构。这些层执行卷积、ReLU激活、池化，并且通常后面跟着我们已经熟悉的全连接层。卷积层将滤波器应用于输入图像以创建突出特定特征的特征图。激活层引入非线性，使网络能够学习复杂的模式。池化层降低数据的维度，在不丢失重要特征的情况下简化信息。最后，全连接层聚合学习到的特征以进行预测或分类。

![](img/906c77cfcabe075f5091d91461511e4a_354_0.png)

图7.10
用于手写数字识别的卷积神经网络。输入是28 × 28像素的单色图像。（经许可转载：https://krutpatel.medium.com/）。

图7.10展示了这种方法的一个示例，显示了一个非常典型的CNN架构，用于对MNIST（LeCun, 2010）手写数字数据库进行分类。如上所述，并且从图中可以明显看出，CNN的两个基本构建块是卷积层和池化层，它们的行为方式与我们迄今为止看到的全连接神经元层有根本的不同。文献和网络上有很多关于CNN的优秀解释，Géron (2023) 第14章提供了一个优秀而详尽的解释。就我们的目的而言，借助Keras顺序模型来梳理图7.10的结构将足以涵盖基础知识。

```python
import tensorflow.keras as keras
```

图7.10中的第一个卷积层由32个图像映射组成，每个映射是28 × 28的神经元数组。每个神经元在输入图像（此处只有一个颜色通道）中有一个3 × 3像素的核或感受野。在Keras中：

```python
model = keras.Sequential()
model.add(keras.layers.Conv2D(filters=32,
                             kernel_size=3,
                             padding='same',
                             activation='relu',
                             input_shape=(28,28,1)))
```

给定特征图中的所有神经元共享相同的(!)权重参数集或滤波器，在本例中，对于感受野加偏置，其大小为3 × 3 × 1 + 1。与全连接网络相比，这极大地减少了模型参数的数量。此外，在本例中，它们都共享相同的非线性ReLU输出激活。图7.10中显示的*步幅*表示相邻神经元所见感受野的偏移，此处隐含为1，因为特征图与输入数组具有相同的维度。所选择的*填充*策略意味着我们不必担心边缘效应。

接下来是一个*池化层*，其特征图数量与前面的卷积层相同。这里感受野神经元场为2 × 2，步幅为2，产生32个维度为14 × 14的池化图像映射。池化层神经元的输入没有权重，神经元仅用于对卷积输出进行子采样。此处使用的最大池化，简单地将感受野中的最大输入作为传递到下一层的神经元输出。在Keras顺序模型的语法中：

```python
model.add(keras.layers.MaxPooling2D(pool_size=2))
```

下一个卷积层被编程为具有64个大小为14 × 14（步幅=1）的特征图，并且再次具有大小为3 × 3的感受野：

```python
model.add(keras.layers.Conv2D(filters=64,
                               kernel_size=3,
                               padding='same',
                               activation='relu'))
```

这意味着第二个卷积层中的每个特征图都有一个包含3 × 3 × 32 + 1个可调权重的滤波器，总共64 × (3 × 3 × 32 + 1) = 18, 496个。在训练期间，当网络中的所有中间值都需要用于反向传播时，CNN的内存需求可能仍然相当大。

下一个池化层将大小减小到7 × 7 × 64，之后输出被展平为一个线性的3136数组：

```python
model.add(keras.layers.MaxPooling2D(pool_size=2))
model.add(keras.layers.Flatten())
```

这反过来又作为输入，送入一个标准的两层全连接网络，该网络为每个训练字符（数字0到9）提供一个输出：

```python
model.add(keras.layers.Dense(128, activation='relu'))
model.add(keras.layers.Dense(10, activation='softmax'))
```

这样我们就完成了。

将像刚才描述的CNN应用于遥感图像的一个缺点是，需要大量的标记训练数据，以及非常高维的网络和相应大量的可调参数。因此，并行处理通常是实现合理训练时间的前提条件。*在下文中，我们将研究两种

*能够访问Google Drive和Colab的读者可以在GPU运行时中尝试上述开发，并且也可以从附带的Jupyter Notebook中给出的链接继续本节的其余部分。

使用卷积网络进行遥感图像分割的方法：即所谓的*迁移学习*，也就是将在另一个领域预训练的网络进行专业化，以及*全卷积网络*，它直接学习并再生二维景观特征。

### 7.6.1 迁移学习

假设我们已经训练了图7.10中的网络来识别手写数字，但希望将其应用领域改为时尚物品（鞋子、毛衣、手提包等）的图像。我们不必从头开始训练，而是可以冻结两个卷积层的权重，仅在网络的最终、展平的前馈部分上使用新领域数据进行重新训练。这里的想法是尝试利用CNN学习到的识别低级图像结构的能力，然后用FFN将这些结构重新分类到感兴趣的类别。如果成功，这将减少计算时间和内存成本。

我们的领域当然不是时尚，而是卫星图像。我们现在将使用一个EuroSAT图像数据集*来演示迁移学习，该数据集包含27,000个带有标签和地理参考的Sentinel-2图像块。

```python
import tensorflow_datasets as tfds
(test_set, valid_set, train_set), info =
    tfds.load('eurosat/rgb',
    split = ['train[:10%]', 'train[10%:25]', 'train[25%:]'],
    as_supervised=True,
    with_info=True)
```

上面的代码下载了数据的RGB版本（仅包含Sentinel-2的b2、b3、b4波段），并按10%:15%:75%的比例将其划分为测试集、验证集和训练集。检查数据集的info属性，我们看到图像块的大小为64 × 64 × 3，并且总共有10个类别标签，

```python
info.features
FeaturesDict({
    'filename': Text(shape=(), dtype=string),
    'image': Image(shape=(64, 64, 3), dtype=uint8),
    'label': ClassLabel(shape=(), dtype=int64,
        num_classes=10),
})
```

```python
info.features['label'].names
['AnnualCrop',
 'Forest',
 'HerbaceousVegetation',
 'Highway',
 'Industrial',
 'Pasture',
 'PermanentCrop',
 'Residential',
 'River',
 'SeaLake']
```

*https://www.tensorflow.org/datasets/catalog/eurosat

![](img/906c77cfcabe075f5091d91461511e4a_357_0.png)

**图 7.11** 来自EuroSAT图像数据集的训练图像块。

可以使用以下代码查看一些随机的训练图像块：

```python
fig=tfds.show_examples(train_set, info, rows=3, cols=4)
```

结果如图7.11所示。

现在来看基础模型。我们选择TensorFlow网站上可用的Xception应用（Chollet, 2017）。*这是一种所谓的*深度可分离*卷积架构，在参考文献中有详细解释。与我们的简单示例一样，最终或顶层由一个全连接的FFN组成，并提供了冻结先前CNN参数的选项。

*https://www.tensorflow.org/api_docs/python/tf/keras/applications/Xception

```python
# download Xception (base) model without top layer
base_model = keras.applications.xception.
    Xception(weights='imagenet',include_top=False,
    input_shape=(224,224,3))

# add a pooling layer with input from the base model
# (averages over all output feature maps of the base
# model)
avg=keras.layers.GlobalAveragePooling2D()
    (base_model.output)

# add an output softmax layer with 10 neurons
# and softmax activation
output = keras.layers.Dense(10, activation='softmax')
    (avg)

# define the model
model=keras.Model(inputs=base_model.input,
    outputs=output)
```

关于前面的代码清单，应注意以下几点：

- 我们使用Keras顺序API构建了我们的简单网络，但这里使用了更灵活的*函数式API*。
- 下载的基础模型的权重是使用IMAGENET数据集（https://image-net.org/）确定的。
- 原始的顶层未包含在下载中，而是被一个对CNN输出进行平均的池化层所取代。
- 添加了一个新的顶层，这是一个由10个神经元组成的单数组，与前面的池化层全连接，并使用softmax激活函数，与EuroSAT训练数据集的10个土地利用类别相匹配。

Xception模型需要224 × 224的图像块作为输入，因此需要对EuroSAT Sentinel-2图像进行一些预处理：

```python
def preprocess(image,label):
    resized_image = tf.image.resize(image, [224,224])
    final_image = keras.applications.xception. \
        preprocess_input(resized_image)
    return final_image, label

batch_size = 32

# Randomly shuffle the elements of the training dataset.
train_set = train_set.shuffle(1000)

# map the preprocessing function over the three datasets
train_set = train_set.map(preprocess).batch(batch_size).\
    prefetch(1)
valid_set = valid_set.map(preprocess).batch(batch_size).\
    prefetch(1)
test_set = test_set.map(preprocess).batch(batch_size).\
    prefetch(1)
```

对于GPU运行时，上面的prefetch方法使CPU在GPU处理当前批次时准备下一个批次。下一步是定义优化方法、损失函数并编译模型：

```python
# scaled gradient descent optimizer
optimizer = keras.optimizers.SGD(learning_rate=0.2,
                                momentum=0.9)

# cross entropy loss (for no one-hot labels encoding)
loss = "sparse_categorical_crossentropy"

# only display accuracy=overall correct/total examples
metrics = ['accuracy']
model.compile(loss=loss, optimizer=optimizer,
              metrics=metrics)
```

现在训练模型，仅训练顶层权重（并且使用GPU运行时！）：

```python
history = model.fit(train_set, epochs=10,
                    validation_data=valid_set)
```

```
Epoch 1/10 ... accuracy: 0.8631 val_accuracy: 0.9064

Epoch 2/10 ... accuracy: 0.9133 val_accuracy: 0.9212

Epoch 3/10 ... accuracy: 0.9252 val_accuracy: 0.9244
...
Epoch 10/10 ... accuracy: 0.9513 val_accuracy: 0.9348
```

![](img/906c77cfcabe075f5091d91461511e4a_359_0.png)

**图 7.12**
对2018年5月8日德国亚琛北部一次Sentinel-2获取的图像进行土地覆盖类别预测，使用64×64的窗口以8像素为增量在水平和垂直方向上移动。深灰色：住宅区，蓝白色：工业区。

最后，使用所有权重对整个模型进行微调，但仅训练5个epoch：

```python
for layer in base_model.layers:
    layer.trainable = True

# not sufficient to make the layers trainable,
# we must also recompile
optimizer = keras.optimizers.SGD(learning_rate=0.01,
                                momentum=0.9)

model.compile(loss="sparse_categorical_crossentropy",
              optimizer=optimizer, metrics=['accuracy'])

history = model.fit(train_set, epochs=5,
                    validation_data=valid_set)
```

```
Epoch 1/5 ... accuracy: 0.9430 val_accuracy: 0.9748

Epoch 2/5 ... accuracy: 0.9817 val_accuracy: 0.9822

Epoch 3/5 ... accuracy: 0.9902 val_accuracy: 0.9746

Epoch 4/5 ... accuracy: 0.9931 val_accuracy: 0.9758

Epoch 5/5 ... accuracy: 0.9946 val_accuracy: 0.9785
```

测试最终结果，我们似乎达到了97.6%的准确率！

```python
model.evaluate(test_set)

85/85 - 12s 142ms/step loss: 0.0852 accuracy: 0.9759
```

最后需要保存模型，使用keras扩展名：

```python
model.save('/content/drive/.../eurosat_model.keras')
```

Python脚本S2cnnclassify.py（包含在软件中）在接收到Sentinel-2图像的RGB波段时，会使用训练好的模型预测地面覆盖类别。为了缓解由64 × 64图像块引起的粗分辨率问题，该脚本以较小的增量在输入图像上移动一个64 × 64的窗口。图7.12和图7.13展示了对德国亚琛北部一个人口稠密地区获取的图像进行处理的示例。较大城镇和村庄周边的工业园区被清晰地定义出来（图7.12）。

高速公路分类（图7.13）由于64 × 64的移动窗口而显得有些不太令人信服。高速公路或其他主要道路通常会与相邻的农业或其他目标土地覆盖类别有相当大的重叠。

![](img/906c77cfcabe075f5091d91461511e4a_360_0.png)

**图 7.13**
对2018年5月8日德国亚琛北部一次Sentinel-2获取的图像进行土地覆盖类别预测，使用64×64的窗口以8像素为增量在水平和垂直方向上移动。蓝白色：高速公路。

### 7.6.2 语义分割

所谓的*全卷积*神经网络（FCNs）常用于图像语义分割，即为图像中的每个像素分配一个或多个类别。本文将探讨一种流行的全卷积网络架构——UNet，用于执行特定的语义分割任务，即城市建筑识别。UNet卷积神经网络架构是一种高效模型，主要用于医学影像领域的语义分割任务。其名称源于其常被表示为字母“U”的形状。在我们的案例中，我们关注的是在任意复杂的遥感图像中识别房屋、学校、商业建筑等。Sirko等人（2021）近期展示了UNet架构在非洲大陆范围内大规模建筑轮廓语义分类中的应用。我们将基于de Jong等人（2019）描述的架构，编写一个“原生”UNet全卷积网络。该网络由编码器和解码器两部分组成，两者之间存在横向连接，参见图7.14。（旋转90度并稍加想象，可以看到其U形结构。）编码器部分由5对Keras Conv2D卷积层组成，滤波器数量依次加倍（64，128，...），并通过MaxPooling2D层连接，这些层依次将图像尺寸减半（512，256，...）。解码器部分借助上采样Conv2DTranspose层逆转这一过程，最终在网络输出端重建输入图像信号。每个上采样层的输入由前一层的输出与编码器部分对应Conv2D层的输出合并（拼接）而成（图7.14中的四条横向连接）。其思想是在解码过程中恢复图像压缩（编码）阶段丢失的高分辨率细节。模型接受np.uint8格式的四通道RGB+NIR图像作为输入，并输出np.float32格式的单通道图像。最后一个Conv2D层的输出通过sigmoid激活函数处理。这意味着像素强度可被解释为类别成员概率，即属于建筑轮廓的概率。

由于所有卷积层除滤波器数量外完全相同，且每个卷积层后都接一个批归一化层，因此使用一些快捷函数可以提高代码可读性。这些函数可以方便地使用`tensorflow.keras`的顺序API编写：

```python
# shortcuts
def conv2d(filters):
    return keras.models.Sequential([
        keras.layers.Conv2D(filters,3,padding = "same"),
        keras.layers.BatchNormalization(),
        keras.layers.Activation('relu')])
def conv2dtranspose(filters):
    return keras.models.Sequential([
        keras.layers.Conv2DTranspose(filters, 3,
                                     strides = 2,padding = "same"),
        keras.layers.BatchNormalization(),
        keras.layers.Activation('relu')])
# all MaxPooling layers have identical parameters
def maxpooling2d():
    return keras.layers.MaxPooling2D(pool_size = 2,
                                     strides = 2,padding = "same")
```

以下是完整的模型，现在使用Keras函数式API编写：

```python
def unet_model(num_channels=4, image_size=512):
    inputs=keras.layers.Input(shape=(image_size,
                                     image_size, num_channels))
    rescaled= keras.layers.Rescaling(1./255)(inputs)
        # encoder
    conv11=conv2d(64)(rescaled)
    conv12=conv2d(64)(conv11)
    max_pool1=maxpooling2d()(conv12)
    conv21=conv2d(128)(max_pool1)
    conv22=conv2d(128)(conv21)
    max_pool2=maxpooling2d()(conv22)
    conv31=conv2d(256)(max_pool2)
    conv32=conv2d(256)(conv31)
    max_pool3=maxpooling2d()(conv32)
    conv41=conv2d(512)(max_pool3)
    conv42=conv2d(512)(conv41)
    max_pool4=maxpooling2d()(conv42)
    conv51=conv2d(1024)(max_pool4)
    conv52=conv2d(1024)(conv51)
        # decoder
    uconv51=conv2dtranspose(512)(conv52)
    merge_dec5=keras.layers.concatenate([conv42,uconv51],
                                        axis=3)
    conv_dec_41=conv2d(512)(merge_dec5)
    conv_dec_42=conv2d(512)(conv_dec_41)
    uconv41=conv2dtranspose(256)(conv_dec_42)
    merge_dec4=keras.layers.concatenate([conv32,uconv41],
                                    axis=3)
    conv_dec_31=conv2d(256)(merge_dec4)
    conv_dec_32=conv2d(256)(conv_dec_31)
    uconv31=conv2dtranspose(128)(conv_dec_32)
    merge_dec3=keras.layers.concatenate([conv22,uconv31],
                                    axis=3)
    conv_dec_21=conv2d(128)(merge_dec3)
    conv_dec_22=conv2d(128)(conv_dec_21)
    uconv21=conv2dtranspose(64)(conv_dec_22)
    merge_dec2=keras.layers.concatenate([conv12,uconv21],
                                    axis=3)
    conv_dec_11=conv2d(64)(merge_dec2)
    conv_dec_12=conv2d(64)(conv_dec_11)
    # output
    conv_dec_12=conv2d(8)(conv_dec_12)
    output=keras.layers.Conv2D(1, 1,
        activation='sigmoid')(conv_dec_12)
    return keras.Model(inputs=inputs,outputs = output)
```

为了训练我们的模型，我们将使用Inria航空影像标注基准数据集，该数据集发布于2016年。该数据集包含30厘米空间分辨率的RGB图像及其对应的语义标签，覆盖欧洲和美国的建成区。引用Inria下载站点的描述：

> [这些图像]覆盖了不同的城市聚落，从人口稠密的地区（例如，旧金山金融区）到阿尔卑斯山小镇（例如，奥地利蒂罗尔州的利恩茨）。

Huang等人（2018）介绍了在基准竞赛早期阶段确定的最成功的语义分类器。然而，我们并未直接使用Inria的RGB图像，而是选择仅将语义标签上传到Google Earth Engine，然后利用它们从GEE高分辨率图像存档`earthengine/datasets/catalog/USDA_NAIP_DOQQ`中的NAIP影像生成1米分辨率的四波段（RGB+NIR）训练图像块。

GEE存档中的高分辨率USDA NAIP图像仅限于美国本土。Inria竞赛数据集中共有180个图像/标签对，其中72个位于两个美国城市上空，其余为欧洲场景，因此在本案例中不相关。在保留的评估数据集中还有三个美国城市（108张图像），这些也被包含在训练数据集中。

利用生成的NAIP图像块以及Inria标签，我们可以训练UNet语义分类器，然后将其应用于NAIP计划覆盖的任何区域，即美国本土的任何地方。由于GEE环境不提供TensorFlow/GPU运行时，相应的标签图像被上传到GEE资产，然后将匹配的NAIP图像（和标签）以GeoTIFF格式、1米比例尺导出到Google Drive。标签上传是通过GEE资产菜单逐图像完成的。利用NAIP影像在多年间重复获取的事实，训练样本是从不同时间获取的图像中生成的。图7.15展示了两个图像-语义标签对的示例。

图7.16是在Colab上使用GPU运行时进行36个训练周期的训练和验证准确率曲线图，图7.17比较了测试图像与其Inria标签和模型预测结果。本章附带的Colab笔记本引导读者完成整个训练过程，并包含一个交互式小部件界面，可用于在美国任何地方使用训练好的模型执行分割。图7.18是一个示例。

**图7.16**
使用UNet模型达到的训练和验证准确率。

**图7.17**
测试数据集中一对图像-标签的真实值与预测结果对比。

![](img/906c77cfcabe075f5091d91461511e4a_367_0.png)

**图 7.18**
加利福尼亚州劳伦斯利弗莫尔国家实验室及其邻近的利弗莫尔郊区的分类建筑。

从图 7.16 可以看出，我们已经达到了约 94% 的准确率。通过评估测试数据集可以证实这一点：

```
model.evaluate(test_dataset)

135/135 [==] - 83s 386ms/step - loss: 0.1769
                                        - binary_accuracy: 0.9420
```

Inria 基准竞赛中使用的主要比较指标是交并比（IoU），它指的是标记像素集和分类像素集。值为一意味着标签图像的完美再现，值为零则表示完全没有对应关系。下面的单元格计算了所有测试图像/标签对的平均 IoU（它们以 4 个为一批进行流水线处理）。

```
# IoU
t = 0.4
i = 0
sumIoU = 0
for test_example, test_label in test_dataset:
    for j in range(4):
        label = np.reshape(test_label[j], (512, 512))
        example = np.reshape(test_example[j],
            (1, 512, 512, 4))
        pred = model.predict(example)
        pred = np.reshape(np.where(pred > t, 1 ,0),
            (512, 512))
        I = label*pred
        U = label + pred - I
        sU = np.sum(U)
        if sU > 0: # buildings in subscene?
            sumIoU += np.sum(I)/sU
            i += 1
sumIoU/i
```

0.6701648623879097

该结果超过了使用多层感知器（MLP）架构对 Inria 数据集进行初始基准测试时获得的最佳结果（IoU ≈ 0.60）*。竞赛的最初获胜者使用我们此处使用的 UNet 模型的变体达到了约 0.7 的 IoU，尽管后来的提交报告高达 0.8。所有竞赛练习都是在 30cm 空间分辨率下进行的，而我们是在 1m 分辨率下进行训练，因此直接比较可能会产生误导。此外，与原始的 Inria 竞赛图像/标签数据集不同，NAIP 的训练和测试图像在时间上定义不明确，仅与 Inria 标签大致同时。

## 7.7 练习

1. 推导由公式 (7.14) 给出的误分类率 θ 的置信限。

2. 在自助聚合或装袋（Breiman, 1996; Polikar, 2006）中，通过在训练数据集的自助副本（即从训练集中有放回地随机抽取的样本）上重复训练单个分类器，从而得到一个分类器集成。在每个副本中，一些训练样本可能出现多次，而一些可能完全缺失。然后使用简单的多数投票方案对集成进行新数据的分类。Breiman (1996) 表明，与原始分类器/训练数据集获得的结果相比，分类准确性有望提高，特别是对于相对不稳定的分类器。不稳定的分类器是指其决策边界对训练数据的微小扰动敏感的分类器，神经网络属于这一类。

    编写一个 Python 脚本，使用附录 B.3 中描述的用于卡尔曼滤波训练的 Python 对象类 Fnekf 作为神经网络分类器来实现装袋。以程序 adaboost.py（附录 C）作为参考。你的实现应执行以下操作：

    - 获取待分类图像、训练数据、集成中分类器的数量 $P$ 以及自助副本的大小 $n < m$，其中 $m$ 是训练集的大小。
    - 创建 $P$ 个神经网络对象类的实例，并在不同的自助样本上训练每个实例。
    - 通过使用 $P$ 个训练好的分类器为图像的每一行构建一个 $c \times P$ 的类别标签数组来对整个图像进行分类，其中 $c$ 是每行的像素数。然后将该数组传递给一个实现投票方案的函数 majorityVote()，并遍历图像的所有行。
    - 将分类后的图像写入磁盘。

3. 随机森林分类器的初始化如清单 7.3 所示。其中，DecisionTreeClassifier() 对象（一个二叉树分类器）被包装在 BaggingClassifier() 对象中以形成随机森林。在此实现中，只能指定每棵二叉树的最大叶节点数（默认 50）和估计器数量或森林中的树数量（默认 500）*。尝试调整这两个参数，以改进第 7.3.2 节中获得的随机森林分类结果的分类准确性。这涉及修改脚本 classify.py 中的默认参数：

    ```
    elif trainalg == 8:
        classifier = sc.RF(Xstrn, Lstrn, 50, 500)
    ```

4. 从复 Wishart 分布公式 (7.33) 推导判别式公式 (7.34)。

5. 证明公式 (7.40) 的混合系数在约束条件 (7.38) 下最小化标准化残差 (7.37)。

6. 在搜索单个感兴趣的光谱特征 $d$ 时，我们可以将公式 (7.36) 写成以下形式

    $$G = d\alpha_d + U\beta + R, \quad (7.54)$$

    其中 $\boldsymbol{U}$ 是不需要的（或可能未知的）光谱的 $N \times (K-1)$ 矩阵，$\boldsymbol{\beta}$ 是它们的混合系数向量。术语*部分解混*或*匹配滤波*通常用于描述消除或减少 $\boldsymbol{U}$ 影响的方法。

    (a) *正交子空间投影*（OSP）（Harsanyi and Chang, 1994）。证明矩阵

    $$\boldsymbol{P} = \boldsymbol{I} - \boldsymbol{U}(\boldsymbol{U}^\top \boldsymbol{U})^{-1}\boldsymbol{U}^\top, \quad (7.55)$$

    其中 $\boldsymbol{I}$ 是 $N \times N$ 单位矩阵，“投影掉”不需要的分量。（Hilger 和 Nielsen (2000) 给出了使用此变换抑制多光谱图像中云层覆盖的示例。）

    (b) 编写一个 Python 函数 `osp(G,U)`，该函数接受数据矩阵 $\boldsymbol{G}$ 和不需要的光谱矩阵 $\boldsymbol{U}$ 作为输入，并返回 OSP 投影 $\boldsymbol{P}\boldsymbol{G}^\top$。

    (c) *约束能量最小化*（CEM）（Harsanyi, 1993; Nielsen, 2001）。OSP 仍然需要所有端元光谱的知识。事实上，Settle (1966) 表明它与线性解混完全等价。如果光谱 $\boldsymbol{U}$ 未知，CEM 通过找到一个投影方向 $\boldsymbol{w}$ 来减少不需要的光谱的影响，使得

    $$\boldsymbol{w}^\top \boldsymbol{d} = 1$$

    同时最小化“输出能量的均值” $\langle(\boldsymbol{w}^\top \boldsymbol{G})^2\rangle$。假设投影 $\boldsymbol{w}^\top \boldsymbol{G}$ 的均值近似为零，证明所需的投影方向为

    $$\boldsymbol{w} = \frac{\boldsymbol{\Sigma}_R^{-1} \boldsymbol{d}}{\boldsymbol{d}^\top \boldsymbol{\Sigma}_R^{-1} \boldsymbol{d}}. \quad (7.56)$$

    (d) *光谱角制图*（SAM）（Kruse et al., 1993）。为了建立与所需光谱的接近度度量，可以比较所需光谱 $\boldsymbol{d}$ 与每个像素向量 $\boldsymbol{g}$ 之间的角度 $\theta$。证明这等价于使用对角协方差矩阵 $\boldsymbol{\Sigma}_R = \sigma^2 \boldsymbol{I}$ 的 CEM，即不考虑光谱波段之间协方差的 CEM。

7. 推导公式 (7.52)。

8. 引用地球引擎数据目录：

    > 国家农业影像计划（NAIP）在美国大陆的农业生长季节获取航空影像。NAIP 项目每年根据可用资金和影像获取周期进行招标。从 2003 年开始，NAIP 以 5 年为一个周期进行获取。2008 年是过渡年，从 2009 年开始实行三年周期。

    截至撰写本文时，整体数据集可用时间范围为 2002 年 6 月至 2022 年 12 月。借助附带[第 7.6.2 节](Section 7.6.2)的语义分割 Colab 笔记本，研究跟踪郊区住房随时间变化的可能性。

*https://inria.hal.science/hal-01468452/document

*实际上，sklearn.tree.DecisionTreeClassifier() 中有 13 个不同的参数可供用户选择！

# 8 无监督分类

前两章的主题——遥感影像的监督分类，涉及使用一个由标记像素组成的训练数据集，这些像素代表了影像中每个感兴趣的地物覆盖类别的特征。我们已经了解了如何利用这些数据来概括整个场景的完整标注或专题图。对于监督分类而言，选择能够充分代表每个类别光谱特征的训练区域非常重要，因为训练集的质量对结果的有效性有深远影响。寻找和验证训练区域可能非常耗时，因为分析人员必须通过目视检查影像以及从地面参考数据（地面真值）、航空照片或现有地图等额外来源提取信息，为每个类别选择具有代表性的像素。

与监督分类不同，无监督分类（或通常称为*聚类*）完全不需要参考信息。相反，它试图通过将数据组织成具有相似（例如，光谱同质）特征的组来自动发现潜在的类别结构。通常，只需要预先指定存在的类别数量 $K$。当关于数据的*先验*信息非常少时，无监督分类扮演着特别重要的角色。使用聚类算法处理多光谱遥感数据的一个主要目标是为后续监督分类中训练区域的选择获取有用信息。

我们可以将无监督分类在单个像素层面的基本问题视为将一组样本（影像像素强度向量 $g(\nu), \nu = 1 \dots m$）划分为 $K$ 个不相交的子集，称为类别或簇。每个类别的成员在某种意义上彼此之间比与其他类别的成员更为相似。如果希望考虑影像的空间上下文，那么问题也变成了对规则格网进行标注的问题。这里可以利用第4章引入的随机场概念。

显然，需要一个标准来确定任何给定划分的质量，以及一种确定使该标准最优化的划分的方法。*平方和*代价函数将为我们提供充分的基础，以证明一些最流行的多光谱影像聚类算法的合理性，因此我们从其推导开始。关于多光谱影像聚类技术的广泛概述，请参见 Tran 等人 (2005)。SAR 影像的分割和聚类方法在 Oliver 和 Quegan (2004) 中进行了综述。

## 8.1 简单的代价函数

设待由聚类算法划分的（$N$维）观测值构成集合

$\{\boldsymbol{g}(\nu) \mid \nu = 1 \dots m\}$，

我们可以方便地将其表示为 $m \times N$ 的数据矩阵

$$\mathcal{G} = \begin{pmatrix} \boldsymbol{g}(1)^\top \ \vdots \ \boldsymbol{g}(m)^\top \end{pmatrix}.$$

一个给定的划分可以写成形式

$$C = [C_1, \dots C_k, \dots C_K],$$

其中 $C_k$ 是索引集

$$C_k = \{ \nu \mid \boldsymbol{g}(\nu) \text{ 属于类别 } k\}.$$

我们的策略是最大化在给定数据 $\mathcal{G}$ 的条件下观察到划分 $C$ 的后验概率 $\Pr(C \mid \mathcal{G})$。根据贝叶斯定理，我们可以写成

$$\Pr(C \mid \mathcal{G}) = \frac{p(\mathcal{G} \mid C)\Pr(C)}{p(\mathcal{G})}. \tag{8.1}$$

$\Pr(C)$ 是 $C$ 的先验概率。量 $p(\mathcal{G} \mid C)$ 是当划分为 $C$ 时观测值的概率密度函数，也称为给定数据 $\mathcal{G}$ 时划分 $C$ 的似然，而 $p(\mathcal{G})$ 是一个与 $C$ 无关的归一化常数。

遵循 Fraley (1996) 的方法，我们首先做出一个强假设，即观测值是从 $K$ 个多元正态分布总体中独立选择的，例如，对应于卫星影像中存在的 $K$ 个地物覆盖类别。在此假设下，$\boldsymbol{g}(\nu)$ 是随机向量

$$\boldsymbol{G}_k \sim N(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k), \quad k = 1 \dots K,$$

的实现，具有多元正态概率密度，我们记为 $p(\boldsymbol{g} \mid k)$。似然是给定划分下各个概率密度的乘积，即

$$L(C) = p(\mathcal{G} \mid C) = \prod_{k=1}^{K} \prod_{\nu \in C_k} p(\mathbf{g}(\nu) \mid k)$$
$$= \prod_{k=1}^{K} \prod_{\nu \in C_k} (2\pi)^{-N/2} |\mathbf{\Sigma}_k|^{-1/2} \exp \left( -\frac{1}{2} (\mathbf{g}(\nu) - \boldsymbol{\mu}_k)^\top \mathbf{\Sigma}_k^{-1} (\mathbf{g}(\nu) - \boldsymbol{\mu}_k) \right).$$

以这种方式形成乘积是基于观测值的独立性。取对数得到对数似然

$$\mathcal{L}(C) = \sum_{k=1}^{K} \sum_{\nu \in C_k} \left( -\frac{N}{2} \log(2\pi) - \frac{1}{2} \log |\mathbf{\Sigma}_k| - \frac{1}{2} (\mathbf{g}(\nu) - \boldsymbol{\mu}_k)^\top \mathbf{\Sigma}_k^{-1} (\mathbf{g}(\nu) - \boldsymbol{\mu}_k) \right). \tag{8.2}$$

最大化对数似然显然等价于最大化似然。根据公式 (8.1)，我们可以写成

$$\log \Pr(C \mid \mathcal{G}) = \mathcal{L}(C) + \log \Pr(C) - \log p(\mathcal{G}). \tag{8.3}$$

由于最后一项与 $C$ 无关，最大化 $\Pr(C \mid \mathcal{G})$ 关于 $C$ 等价于最大化 $\mathcal{L}(C) + \log \Pr(C)$。如果现在做出更强的假设，即所有 $K$ 个类别具有相同的协方差矩阵

$$\mathbf{\Sigma}_k = \sigma^2 \mathbf{I}, \quad k = 1 \dots K, \tag{8.4}$$

其中 $\mathbf{I}$ 是单位矩阵，那么当公式 (8.2) 中的最后一个求和项（即表达式

$$\sum_{k=1}^{K} \sum_{\nu \in C_k} (\mathbf{g}(\nu) - \boldsymbol{\mu}_k)^\top \left( \frac{1}{2\sigma^2} \mathbf{I} \right) (\mathbf{g}(\nu) - \boldsymbol{\mu}_k) = \sum_{k=1}^{K} \sum_{\nu \in C_k} \frac{\|\mathbf{g}(\nu) - \boldsymbol{\mu}_k\|^2}{2\sigma^2},$$

被最小化时，$\mathcal{L}(C)$ 达到最大。最后，根据公式 (8.3)，$\Pr(C \mid \mathcal{G})$ 本身通过最小化*代价函数*

$$E(C) = \sum_{k=1}^{K} \sum_{\nu \in C_k} \frac{\|\mathbf{g}(\nu) - \boldsymbol{\mu}_k\|^2}{2\sigma^2} - \log \Pr(C). \tag{8.5}$$

来最大化。

现在让我们引入一个“硬”类别依赖关系，形式为一个矩阵 $U$，其元素为

$$u_{k\nu} = \begin{cases} 1 & \text{如果 } \nu \in C_k \\ 0 & \text{否则。} \end{cases} \tag{8.6}$$

这意味着每个像素 $g(\nu)$，$\nu = 1 \dots m$，恰好属于一个类别，并且

$$\sum_{\nu=1}^{m} u_{k\nu} = m_k > 0, \quad k = 1 \dots K, \tag{8.8}$$

意味着没有类别 $C_k$ 是空的。公式 (8.8) 中的和是第 $k$ 个类别中的像素数 $m_k$。那么第 $k$ 个簇均值的最大似然估计可以写成形式

$$\hat{\boldsymbol{\mu}}_k = \frac{1}{m_k} \sum_{\nu \in C_k} \boldsymbol{g}(\nu) = \frac{\sum_{\nu=1}^{m} u_{k\nu} \boldsymbol{g}(\nu)}{\sum_{\nu=1}^{m} u_{k\nu}}, \quad k = 1 \dots K, \tag{8.9}$$

协方差矩阵的估计为

$$\hat{\boldsymbol{\Sigma}}_k = \frac{\sum_{\nu=1}^{m} u_{k\nu} (\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k)(\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k)^\top}{\sum_{\nu=1}^{m} u_{k\nu}}, \quad k = 1 \dots K; \tag{8.10}$$

参见第2.4节，公式 (2.74) 和 (2.75)。代价函数，公式 (8.5)，也可以用类别依赖关系 $u_{k\nu}$ 表示为

$$E(C) = \sum_{k=1}^{K} \sum_{\nu=1}^{m} u_{k\nu} \frac{\|\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k\|^2}{2\sigma^2} - \log \Pr(C). \tag{8.11}$$

参数 $\sigma^2$ 可以看作是簇内平均方差或影像噪声方差。如果我们没有关于类别结构的先验信息，我们可以简单地说所有划分 $C$ *先验*概率相等。那么公式 (8.11) 中的最后一项与 $C$ 无关，去掉它以及乘法常数 $1/2\sigma^2$，我们得到*平方和*代价函数

$$E(C) = \sum_{k=1}^{K} \sum_{\nu=1}^{m} u_{k\nu} \|\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k\|^2. \tag{8.12}$$

## 8.2 最小化简单代价函数的算法

不幸的是，找到使代价函数（公式 (8.11) 或公式 (8.12)）最小化的划分的问题是无法解决的。可想象的划分数量虽然显然是有限的，但在任何实际情况下都是天文数字。例如，对于 $m = 1000$ 个像素和仅 $K = 2$ 个可能的类别，有 $2^{1000-1} - 1 \approx 10^{300}$ 种可能性 (Duda and Hart, 1973)。因此，直接枚举是不可行的。最常采用的攻击路线是从某个初始聚类及其相关的代价函数开始，然后尝试迭代地最小化后者。这总是会找到一个

### 8.2.1 K-means 聚类

K-means 聚类算法（有时也称为基本 ISODATA (Duda and Hart, 1973) 或迁移均值 (Richards, 2012)）基于平方和代价函数，即公式 (8.12)。在对聚类中心 $\hat{\mu}_k$ 进行一些随机初始化并设置类别依赖矩阵 $U = \mathbf{0}$ 之后，使用对应于最小化公式 (8.12) 的距离度量，即

$$d(g(\nu), k) = \|g(\nu) - \hat{\mu}_k\|^2, \quad (8.13)$$

来对像素向量进行聚类。具体来说，对于 $\nu = 1 \dots m$，设置 $u_{k\nu} = 1$，其中

$$k = \arg \min_k d(g(\nu), k) \quad (8.14)$$

然后调用公式 (8.9) 重新计算聚类中心。此过程会迭代进行，直到类别标签不再变化。一种流行的扩展方法称为 ISODATA（迭代自组织数据分析），它在多次迭代中涉及聚类的分裂和合并，尽管代价是需要设置额外的参数。

#### 8.2.1.1 使用 Scipy 进行 K-means 聚类

Scipy Python 包包含一个现成的 K-means 函数，可直接用于多光谱图像的聚类，如清单 8.1 所示。在读取选定的空间/光谱图像子集后，第 30 行调用了 K-means 算法，返回聚类中心和失真度（观测值与相应质心之间差值的平方和），在这种情况下，由于未使用，它们被赋给了一个匿名变量。然后使用 vq() 函数（第 31 行，此函数也返回失真度）对图像观测值进行标记，并写入磁盘。这里我们对图 6.1 的 ASTER 图像的前四个主成分运行该算法，使用 8 个聚类（默认值），并显示结果：

```
run scripts/kmeans -p [1,2,3,4] \
    imagery/AST_20070501_pca.tif
```

清单 8.1：K-means 聚类（摘自脚本 kmeans.py）。

```
1    inDataset = gdal.Open(infile,GA_ReadOnly)
2    cols = inDataset.RasterXSize
3    rows = inDataset.RasterYSize
4    bands = inDataset.RasterCount
5    if dims:
6        x0,y0,cols,rows = dims
7    else:
8        x0 = 0
9        y0 = 0
10    if pos is not None:
11        bands = len(pos)
12    else:
13        pos = range(1,bands+1)
14    path = os.path.dirname(infile)
15    basename = os.path.basename(infile)
16    root, ext = os.path.splitext(basename)
17    outfile = path+'/'+root+'_kmeans'+ext
18    print('-------------k-means--------------')
19    print(time.asctime())
20    print('Input %s'%infile)
21    print('Number of clusters %i'%K)
22    start = time.time()
23    G = np.zeros((rows*cols,bands))
24    k = 0
25    for b in pos:
26        band = inDataset.GetRasterBand(b)
27        G[:,k] = band.ReadAsArray(x0,y0,cols,rows)
28                                .astype(float).ravel()
29        k += 1
30    centers, _ = kmeans(G,K)
31    labels, _ = vq(G,centers)
32    driver = gdal.GetDriverByName('GTiff')
33    outDataset = driver.Create(outfile,
34                    cols,rows,1,GDT_Byte)
35    outBand = outDataset.GetRasterBand(1)
36    outBand.WriteArray(np.reshape(labels+1,
37                    (rows,cols)),0,0)
38    outBand.FlushCache()
39    outDataset = None
40    inDataset = None
```

```
-------------k-means--------------
Wed Jun 12 11:30:43 2024
Input imagery/AST_20070501_pca.tif
Number of clusters 8
```

最小化简单代价函数的算法

357

AST_20070501_pca_kmeans.tif: linear: [1, 1, 1]: [0, 0, 1000, 1000]

![](img/906c77cfcabe075f5091d91461511e4a_379_0.png)

图 8.1

对图 6.1 图像的光谱子集进行无监督 K-means 分类，使用 8 个聚类。

```
Kmeans result written to: imagery/AST_20070501_pca_
kmeans.tif
elapsed time: 25.16997218132019

%run scripts/dispms -f imagery/AST_20070501_pca_
%kmeans.tif -c
```

分类后的图像如图 8.1 所示。

#### 8.2.1.2 使用 GEE 进行 K-means 聚类

Google Earth Engine API 提供了几种聚类算法，包括 K-means：

```
import ee
ee.Initialize()
```

```
image = ee.Image('projects/.../AST_20070501_pca')
    .select(0,1,2,3)
region = image.geometry()
training = image.sample(region=region, scale=15,
                        numPixels=100000)
clusterer = ee.Clusterer.wekaKMeans(8)
trained = clusterer.train(training)
clustered = image.cluster(trained)
```

结果可以在本章附带的 Jupyter notebook 中显示。

### 8.2.2 核 K-means 聚类

要将 K-means 算法核化 (Shawe-Taylor and Cristianini, 2004)，需要公式 (8.13) 的对偶形式。结合公式 (8.8)，矩阵

$$M = [\text{Diag}(U\mathbf{1}_m)]^{-1},$$

其中 $\mathbf{1}_m$ 是一个 $m$ 维的全 1 向量，可以看作是一个 $K \times K$ 的对角矩阵，其对角线元素为各类别数量的倒数，

$$M = \begin{pmatrix} 1/m_1 & 0 & \dots & 0 \\ 0 & 1/m_2 & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & 1/m_K \end{pmatrix}.$$

因此，根据矩阵乘法规则（公式 (1.14)），我们可以将公式 (8.9) 给出的类别均值表示为 $N \times K$ 矩阵的列：

$$(\hat{\mu}_1, \hat{\mu}_2 \dots \hat{\mu}_K) = \mathcal{G}^\top U^\top M.$$

然后我们得到公式 (8.13) 的对偶形式为

$$\begin{aligned} d(g(\nu), k) &= \|g(\nu)\|^2 - 2g(\nu)^\top \hat{\mu}_k + \|\hat{\mu}_k\|^2 \\ &= \|g(\nu)\|^2 - 2g(\nu)^\top [\mathcal{G}^\top U^\top M]_{\cdot k} + [MU\mathcal{G}\mathcal{G}^\top U^\top M]_{kk} \\ &= \|g(\nu)\|^2 - 2[(g(\nu)^\top \mathcal{G}^\top)U^\top M]_k + [MU\mathcal{G}\mathcal{G}^\top U^\top M]_{kk}. \end{aligned}$$

在上面的第二行中，$[\cdot]_{\cdot k}$ 表示第 $k$ 列。在最后一行中，观测值仅以内积形式出现：$g(\nu)^\top g(\nu)$（第一项），在格拉姆矩阵 $\mathcal{G}\mathcal{G}^\top$ 中（最后一项），以及在 $g(\nu)^\top \mathcal{G}^\top$ 中（第二项）。这最后一个表达式正是格拉姆矩阵的第 $\nu$ 行，即

$$g(\nu)^\top \mathcal{G}^\top = [\mathcal{G}\mathcal{G}^\top]_{\nu \cdot}.$$

对于核 K-means，我们在一个（隐式的）非线性特征空间 $\phi(g)$ 中工作，我们将 $\mathcal{G}\mathcal{G}^\top \rightarrow \mathcal{K}$ 代入，得到

$$d(\phi(g(\nu)), k) = [\mathcal{K}]_{\nu\nu} - 2[\mathcal{K}_{\nu,} U^\top M]_k + [MU\mathcal{K}U^\top M]_{kk},$$

清单 8.2：核 K-means 聚类（摘自脚本 kkmeans.py）。

```
1 # iteration
2     change = True
3     itr = 0
4     onesm = np.mat(np.ones(m,dtype=float))
5     while change and (itr < 100):
6         change = False
7         U = np.zeros((K,m))
8         for i in range(m):
9             U[labels[i],i] = 1
10        M = np.diag(1.0/(np.sum(U,axis=1)+1.0))
11        MU = np.mat(np.dot(M,U))
12        Z = (onesm.T)*np.diag(MU*KK*(MU.T))-2*KK*(MU.T)
13        Z = np.array(Z)
14        labels1 = (np.argmin(Z,axis=1) % K).ravel()
15        if np.sum(labels1 != labels):
16            change = True
17        labels = labels1
18        itr += 1
19    print('iterations: %i'%itr)
```

其中 $\mathcal{K}$ 是核矩阵，$\mathcal{K}_{\nu}$ 是其第 $\nu$ 行。由于公式 (8.16) 中的第一项不依赖于类别索引 $k$，核 K-means 的聚类规则是将观测值 $g(\nu)$ 分配给类别 $k$，其中

$$k = \arg \min_{k} \left( [\mathbf{MUKU}^{\top}\mathbf{M}]_{kk} - 2[\mathcal{K}_{\nu}\mathbf{U}^{\top}\mathbf{M}]_{k} \right). \quad (8.17)$$

核 K-means 聚类的 Python 脚本在附录 C 中有文档说明。与核 PCA（第 4 章）的情况类似，内存限制要求我们只能使用相对较小的 $m$ 个像素向量的训练样本。清单 8.2 显示了部分 Python 代码。

第 12 行的变量 z 是一个 $K \times m$ 的数组，包含公式 (8.17) 右侧表达式的当前值，每一行对应一个训练观测值，每一列对应一个类别标签。在第 14 行，将对应于到均值最小距离的类别标签提取到变量 labels1 中。这避免了对训练数据进行昂贵的 FOR 循环。当类别标签不再变化时，迭代终止。

收敛后，剩余像素的无监督分类可以再次通过公式 (8.17) 实现，只需将行向量 $\mathcal{K}_{\nu}$ 替换为

$$(\kappa(g,g(1)), \kappa(g,g(2)) \dots \kappa(g,g(m))),$$

其中 $g$ 是待分类的像素。因此，处理整个图像需要计算每个图像像素与每个训练像素的核函数。因此，最好逐行对图像进行分类，就像之前的情况一样

### 8.2.3 扩展K均值聚类

从本次开始，我们从代价函数公式 (8.11) 出发，记 $p_k = \text{Pr}(C_k)$ 为簇 $C_k$ 的先验概率。与此先验分布相关的熵 $H$ 由下式给出：

$$H = -\sum_{k=1}^K p_k \log p_k, \tag{8.18}$$

参见公式 (2.113)。第 2.7 节已表明，高熵分布对应于 $p_k$ 值都相似的情况。因此，在这种情况下，高熵对应于像素在所有可用簇上均匀分布，而低熵则意味着大多数数据集中在极少数簇中。遵循 Palubinskas (1998) 的方法，我们在公式 (8.11) 的代价函数中选择一个先验分布 $\text{Pr}(C)$，使得少数簇（低熵）比多数簇（高熵）更可能出现，即

$$\text{Pr}(C) = A \exp(-\alpha_E H) = A \exp\left(\alpha_E \sum_{k=1}^K p_k \log p_k\right),$$

其中 $A$ 和 $\alpha_E$ 是参数。于是，代价函数可以写成如下形式：

$$E(C) = \sum_{k=1}^K \sum_{\nu=1}^m u_{k\nu} \frac{\|g(\nu) - \hat{\mu}_k\|^2}{2\sigma^2} - \alpha_E \sum_{k=1}^K p_k \log p_k, \tag{8.19}$$

这里省略了与聚类无关的 $\log A$ 项。利用

$$p_k = \frac{m_k}{m} = \frac{1}{m} \sum_{\nu=1}^m u_{k\nu}, \tag{8.20}$$

公式 (8.19) 等价于代价函数

$$E(C) = \sum_{k=1}^K \sum_{\nu=1}^m u_{k\nu} \left[ \frac{\|g(\nu) - \hat{\mu}_k\|^2}{2\sigma^2} - \frac{\alpha_E}{m} \log p_k \right]. \tag{8.21}$$

公式 (8.21) 中参数 $\alpha_E$ 的估计可按如下方式获得 (Palubinskas, 1998)。利用近似

$$\sum_{\nu=1}^m u_{k\nu} \|g(\nu) - \hat{\mu}_k\|^2 \approx m_k \sigma^2 = m p_k \sigma^2,$$

我们可以将公式 (8.21) 写为

$$E(C) \approx \sum_{k=1}^{K} \left[ \frac{m p_k}{2} - \alpha_E p_k \log p_k \right].$$

令此表达式中的似然项和先验项相等，使得 $E(C) = 0$，并取 $p_k \approx 1/\tilde{K}$，其中 $\tilde{K}$ 是某个*先验*预期的簇数，则得到

$$\alpha_E \approx -\frac{m}{2 \log(1/\tilde{K})}. \tag{8.22}$$

公式 (8.21) 中的参数 $\sigma^2$（簇内方差）可以从数据中估计，见下文。

*扩展K均值* (EKM) 算法如下。首先选择一个具有非常大簇数 $K$ 的初始配置 $U$（对于单波段数据，这可以方便地取为8位量化图像可能具有的 $K \le 256$ 个灰度值），并确定初始值

$$\hat{\mu}_k = \frac{1}{m_k} \sum_{\nu=1}^{m} u_{k\nu} g(\nu), \quad p_k = \frac{m_k}{m}, \quad k = 1 \dots K, \tag{8.23}$$

然后，根据最小化公式 (8.21) 的距离度量对数据进行重新聚类：

$$k = \arg \min_k \left( \frac{\|g(\nu) - \hat{\mu}_k\|^2}{2\sigma^2} - \frac{\alpha_E}{m} \log p_k \right), \quad \nu = 1 \dots m. \tag{8.24}$$

先验项倾向于将更多观测值放入更少的簇中。在迭代过程中，任何 $m_k$ 等于零（或小于某个阈值）的簇都会直接从计算中移除，因此最终的簇数由数据决定。这样，没有空类的条件（公式 (8.8)）就被放宽了。对簇数 $K$ 的显式选择被选择“元参数” $\alpha_E$ 的值（如果使用公式 (8.22)，则是 $\tilde{K}$）所取代。其优点在于，可以对各种图像使用单一参数，并让算法本身在任何给定实例中决定 $K$ 的实际值。公式 (8.23) 和 (8.24) 的迭代持续进行，直到簇标签不再变化。

扩展K均值算法在灰度或单波段图像上的Python实现如代码清单 8.3 所示。方差 $\sigma^2$ 通过计算图像与其自身平移一个像素后的副本之差的方差来估计（简单估计，见练习5），对应程序第5行。*先验*类别数 $\tilde{K}$ 决定了元参数 $\alpha_E$，第6行。初始簇数 $K$ 选择为线性拉伸图像的256-bin直方图中非空bin的数量，而初始簇均值 $m_k$ 和先验概率 $p_k$ 分别是对应的bin编号和bin内容除以像素数，第7至11行。公式 (8.23) 和 (8.24) 的迭代在while循环中进行，第15至38行。先验概率小于0.01的簇在第17行被丢弃。第31行的变量 `indices` 定位了属于簇 j（j = 1...K）的像素（如果有的话）。为方便起见，终止条件是簇均值没有显著变化，第37行。

代码清单 8.3：扩展K均值聚类（摘自脚本 `ekmeans.py`）。

```python
1    m = rows*cols
2    band = inDataset.GetRasterBand(b)
3    G =band.ReadAsArray(x0,y0,cols,rows)
4    labels = np.zeros(m)
5    sigma2 = np.std(G - np.roll(G,(0,1)))**2
6    alphaE = -1/(2*np.log(1.0/K))
7    hist, _ = np.histogram(G,bins = 256)
8    indices = np.where(hist>0)[0]
9    K = indices.size
10    means = np.array(range(256))[indices]
11    priors = hist[indices]/float(m)
12    delta = 100.0
13    itr = 0
14    G = G.ravel()
15    while (delta>1.0) and (itr<100):
16        print('Clusters:%i delta:%f'%(K,delta))
17        indices = np.where(priors>0.01)[0]
18        K = indices.size
19        ds = np.zeros((K,m))
20        means = means[indices]
21        priors = priors[indices]
22        means1 = means
23        priors1 = priors
24        means = means*0.0
25        priors = priors*0.0
26        for j in range(K):
27            ds[j,:] = (G-means1[j])**2/(2*sigma2) \
28                        - alphaE*np.log(priors1[j])
29        min_ds = np.min(ds,axis=0)
30        for j in range(K):
31            indices = np.where(ds[j,:] == min_ds)[0]
32            if indices.size>0:
33                mj = indices.size
34                priors[j] = mj/float(m)
35                means[j] = np.sum(G[indices])/mj
36                labels[indices] = j
37        delta = np.max(np.abs(means-means1))
38        itr += 1
```

我们在此对ASTER场景的第一主成分运行该算法：

```
run scripts/ekmeans -b 1 imagery/AST_20070501_pca.tif

--------- extended k-means ---------
Sun Aug 26 16:42:58 2018
Input: imagery/AST_20070501_pca.tif
Band: 1
Meta-clusters: 8
Clusters: 256 delta: 100.000000
Clusters: 20 delta: 27.591092
Clusters: 7 delta: 7.004228
Clusters: 7 delta: 6.956754
Clusters: 7 delta: 4.108909
Clusters: 7 delta: 2.233817
Clusters: 6 delta: 1.584403
Clusters: 6 delta: 1.412826
Clusters: 6 delta: 1.281860
Clusters: 6 delta: 1.132235
Extended K-means result written to:
    imagery/AST_20070501_pca_ekmeans.tif
elapsed time: 0.746820926666
```

在此案例中，算法倾向于选择六个簇；参见图 8.3。

### 8.2.4 凝聚层次聚类

我们接下来考虑的无监督分类算法，与普通K均值聚类一样，基于公式 (8.12) 的代价函数。让我们首先将其写成更方便的形式：

$$E(C) = \sum_{k=1}^{K} E_k, \quad (8.25)$$

其中 $E_k$ 由下式给出

$$E_k = \sum_{\nu \in C_k} \|g(\nu) - \hat{\mu}_k\|^2. \quad (8.26)$$

算法初始化时，将每个观测值分配到其自身的类别。在此阶段，代价函数为零，因为 $C_\nu = \{\nu\}$ 且 $g(\nu) = \hat{\mu}_\nu$。每次将簇合并以形成更少数目的簇都会增加 $E(C)$。因此，我们寻求一种选择两个簇进行合并的规则，使得 $E(C)$ 的增加量尽可能小 (Duda and Hart, 1973)。

假设在算法的某个阶段，具有 $m_k$ 个成员的簇 $k$ 和具有 $m_j$ 个成员的簇 $j$ 被合并，其中 $k < j$，新簇标记为 $k$。那么合并后簇的均值是原始簇均值的加权平均：

$$\hat{\mu}_k \to \frac{m_k \hat{\mu}_k + m_j \hat{\mu}_j}{m_k + m_j} = \bar{\mu}.$$

因此，合并后，$E_k$ 增加到

$$E_k = \sum_{\nu \in C_k \cup C_j} \|g(\nu) - \bar{\mu}\|^2$$

而 $E_j$ 消失。经过一些代数运算（练习7），$E(C)$ 的净变化为

$$\Delta(k, j) = \sum_{\nu \in C_k \cup C_j} \|g(\nu) - \bar{\mu}\|^2 - \sum_{\nu \in C_k} \|g(\nu) - \hat{\mu}_k\|^2 - \sum_{\nu \in C_j} \|g(\nu) - \hat{\mu}_j\|^2$$
$$= \frac{m_k m_j}{m_k + m_j} \cdot \|\hat{\mu}_k - \hat{\mu}_j\|^2. \quad (8.27)$$

### 8.2.4 凝聚层次聚类

$E(C)$ 的最小增量是通过合并使上述表达式最小化的两个簇 $k$ 和 $j$ 来实现的。给定两个具有相似合并成员数 $m_k + m_j$ 且其均值具有相似分离度 $\|\hat{\mu}_k - \hat{\mu}_j\|$ 的备选簇对，该规则显然倾向于合并 $m_k$ 和 $m_j$ 之间差异较大的那一对。因此，相似大小的簇得以保留，而较小的簇被较大的簇吸收。

令 $\langle k, j \rangle$ 表示由簇 $k$ 和 $j$ 合并形成的簇。那么，将此簇与某个其他簇 $r$ 合并所产生的成本增加量，可以根据公式 (8.27) 确定为 (Fraley, 1996)

$$\Delta(\langle k, j \rangle, r) = \frac{(m_k + m_r)\Delta(k, r) + (m_j + m_r)\Delta(j, r) - m_r\Delta(k, j)}{m_k + m_j + m_r}. \quad (8.28)$$

要理解这一点，请注意，根据公式 (8.27)，公式 (8.28) 的右边，除了因子 $1/(m_k + m_j + m_r)$ 外，等价于

$$m_k m_r \|\hat{\mu}_k - \hat{\mu}_r\|^2 + m_j m_r \|\hat{\mu}_j - \hat{\mu}_r\|^2 - \frac{m_r m_k m_j}{m_k + m_j} \|\hat{\mu}_k - \hat{\mu}_j\|^2$$

而左边同样等价于

$$m_r(m_k + m_j) \left\| \frac{m_k \hat{\mu}_k + m_j \hat{\mu}_j}{m_k + m_j} - \hat{\mu}_r \right\|^2.$$

通过比较向量积的系数可以建立这个恒等式。例如，$\|\hat{\mu}_k\|^2$ 的系数在两边都是 $m_r m_k^2 / (m_k + m_j)$。

一旦从公式 (8.27) 初始化了所有可能的观测组合（$k = 2 \dots m$, $j = 1 \dots k - 1$）的 $\Delta(k, j)$ 值，即

$$\Delta(k, j) = \frac{1}{2} \|g(k) - g(j)\|^2$$

就可以使用递归公式 (8.28) 高效地计算任何进一步合并的成本函数，而无需参考原始数据。当达到所需簇数时算法终止，或者持续进行直到形成单个簇。假设数据由 $\tilde{K}$ 个紧凑且分离良好的簇组成，那么对于 $K \le \tilde{K}$，$E(C)$ 相对于簇数 $K$ 的斜率应该减小（变得更负）。这至少在原则上提供了一种确定最优簇数的方法。* 用于凝聚层次聚类的 Python 脚本 `hcl.py` 在附录 C 中有文档说明。它在开始合并过程之前对图像进行子采样。图 8.4 显示了输出单元格，其中包含一个样本大小为 2000 像素时，合并成本相对于簇数的双对数图：

```
run scripts/hcl -p [1,2,3,4] -k 8 -s 2000 \n    imagery/AST_20070501_pca.tif

Wed Oct 10 11:59:07 2018
Input: imagery/AST_20070501_pca.tif
Clusters: 8
Samples: 2000
classifying...

result written to: imagery/AST_20070501_pca_hcl.tif
elapsed time: 29.1420390606
```

注意在簇数低于约 10 时斜率的增加。

*然而，对于多光谱图像，分离良好的簇很少出现。

### 8.2.5 模糊 K 均值聚类

引入参数 $q > 1$，我们可以将簇均值和平方和代价函数等价地写为 (Dunn, 1973)

$$\hat{\mu}_k = \frac{\sum_{i=\nu}^m u_{k\nu}^q g(\nu)}{\sum_{\nu=1}^m u_{k\nu}^q}, \quad k = 1 \dots K, \tag{8.29}$$

$$E(C) = \sum_{\nu=1}^m \sum_{k=1}^K u_{k\nu}^q \|g(\nu) - \hat{\mu}_k\|^2. \tag{8.30}$$

由于 $u_{k\nu} \in \{0, 1\}$，这些方程与公式 (8.9) 和 (8.12) 相同。从“硬”聚类到“模糊”聚类的转变是通过标签松弛实现的，即用连续变量替换类别成员资格

$$0 \le u_{k\nu} \le 1, \quad k = 1 \dots K, \quad \nu = 1 \dots m, \qquad (8.31)$$

但保留公式 (8.7) 和 (8.8) 中的要求。参数 $q$ 现在产生影响并决定“模糊程度”。通常选择 $q = 2$。矩阵 $\boldsymbol{U}$ 被称为*模糊类别成员矩阵*。分类问题是找到使公式 (8.30) 最小化的 $\boldsymbol{U}$ 值。最小化可以通过找到 $u_{k\nu}$ 的值来实现，这些值在公式 (8.7) 施加的约束下求解最小化问题

$$E_{\nu} = \sum_{k=1}^{K} u_{k\nu}^{q} \|\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_{k}\|^{2} \rightarrow \min, \quad \nu = 1 \dots m,$$

因此，我们定义一个考虑约束的拉格朗日函数，即

$$L_{\nu} = E_{\nu} - \lambda \left( \sum_{k=1}^{K} u_{k\nu} - 1 \right),$$

并通过将关于 $u_{k\nu}$ 的导数设为零来求解无约束问题 $L_{\nu} \rightarrow \min$，

$$\frac{\partial L_{\nu}}{\partial u_{k\nu}} = q(u_{k\nu})^{q-1} \|\boldsymbol{g}_{\nu} - \hat{\boldsymbol{\mu}}_{k}\|^{2} - \lambda = 0, \quad k = 1 \dots K.$$

这给出了模糊成员资格关于 $\lambda$ 的表达式，

$$u_{k\nu} = \left( \frac{\lambda}{q} \right)^{1/(q-1)} \left( \frac{1}{\|\boldsymbol{g}_{\nu} - \hat{\boldsymbol{\mu}}_{k}\|^{2}} \right)^{1/(q-1)}. \qquad (8.32)$$

拉格朗日乘子 $\lambda$ 又由约束条件决定

$$1 = \sum_{k=1}^{K} u_{k\nu} = \left( \frac{\lambda}{q} \right)^{1/(q-1)} \sum_{k=1}^{K} \left( \frac{1}{\|\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_{k}\|^{2}} \right)^{1/(q-1)}.$$

如果我们解出 $\lambda$ 并将其代入公式 (8.32)，我们得到

$$u_{k\nu} = \frac{\left( \frac{1}{\|\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_{k}\|^{2}} \right)^{1/(q-1)}}{\sum_{k'=1}^{K} \left( \frac{1}{\|\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_{k'}\|^{2}} \right)^{1/(q-1)}}, \quad k = 1 \dots K, \quad \nu = 1 \dots m. \qquad (8.33)$$

或者，当矩阵元素 $u_{k\nu}$ 不再发生显著变化时。收敛后，每个像素向量被标记为具有最高成员概率的类别的索引，

$$\ell_{\nu} = \arg\max_k u_{k\nu}, \quad \nu = 1 \dots m.$$

该算法应给出与 K 均值算法（第 8.2.1 节）相似的结果。然而，由于每个像素在某种程度上“属于”所有类别，人们期望该算法不太可能陷入代价函数的局部最小值。

我们可以将模糊成员资格解释为“反映了像素在空间和光谱上整合的多光谱向量中每个类别的相对比例”（Schowengerdt, 2006）。当我们在下一节用后验类别成员概率替换模糊成员资格 $u_{k\nu}$ 时，这种解释将更加合理。本着这种精神，我们将省略 FKM 的 Python 实现，直接进入高斯混合模型。

## 8.3 高斯混合聚类

上一节的无监督分类算法基于公式 (8.11) 或公式 (8.12) 的代价函数。由于公式 (8.4) 中所做的假设，这些算法倾向于形成具有相似范围的簇，即所谓的 *Voronoi 划分*。使用多元高斯概率密度来建模类别允许任意范围的椭球形簇，并且要灵活得多。我们不必从第一原理推导算法（参见练习 9），而是可以直接从 FKM 算法获得一个。我们只需将类别成员资格 $u_{k\nu}$ 的公式 (8.33) 替换为给定观测 $\boldsymbol{g}(\nu)$ 的类别 $k$ 的后验概率 $\Pr(k \mid \boldsymbol{g}(\nu))$ (Gath and Geva, 1989)：

$$u_{k\nu} \rightarrow \Pr(k \mid \boldsymbol{g}(\nu)).$$

然后，使用贝叶斯定理，我们可以写成

$$u_{k\nu} \propto p(\boldsymbol{g}(\nu) \mid k)\Pr(k),$$

其中 $p(\boldsymbol{g}(\nu) \mid k)$ 将被选择为多元正态密度函数。其估计均值 $\hat{\boldsymbol{\mu}}_k$ 和协方差矩阵 $\hat{\boldsymbol{\Sigma}}_k$ 分别由公式 (8.9) 和 (8.10) 给出。因此，除了一个归一化因子外，我们有

$$u_{k\nu} = p(\boldsymbol{g}(\nu) \mid k)\Pr(k)$$
$$= \frac{1}{\sqrt{|\hat{\boldsymbol{\Sigma}}_k|}} \exp \left[ -\frac{1}{2}(\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k)^\top \hat{\boldsymbol{\Sigma}}_k^{-1} (\boldsymbol{g}(\nu) - \hat{\boldsymbol{\mu}}_k) \right] p_k. \quad (8.34)$$

在上述表达式中，先验概率 Pr(k) 被替换为

$$p_k = \frac{m_k}{m} = \frac{1}{m} \sum_{\nu=1}^{m} u_{k\nu}. \quad (8.35)$$

该算法通过迭代公式 (8.9)、(8.10)、(8.34) 和 (8.35) 来实现，其终止条件与模糊 K-均值算法相同。每次迭代后，$\boldsymbol{U}$ 的列根据公式 (8.7) 进行归一化。

与 FKM 分类器不同，此时的隶属度 $u_{k\nu}$ 是方向敏感马氏距离的函数

$$d = \sqrt{(g(\nu) - \hat{\boldsymbol{\mu}}_k)^\top \hat{\boldsymbol{\Sigma}}_k^{-1} (g(\nu) - \hat{\boldsymbol{\mu}}_k)}.$$

由于公式 (8.34) 中隶属度对 $d^2$ 的指数依赖性，计算对初始化条件非常敏感，甚至可能变得不稳定。为避免此问题，可以先通过模糊 K-均值算法进行预计算，从而获得 $\boldsymbol{U}$ 的初始值（参见 Gath 和 Geva (1989)，他们将其算法称为 *模糊最大似然期望* (FMLE) 聚类）。因此，该算法明确如下：

*算法* (FMLE 聚类)

1.  确定初始隶属度 $u_{k\nu}$ 的起始值，例如通过随机化或 FKM。
2.  使用公式 (8.9) 确定聚类中心 $\hat{\boldsymbol{\mu}}_k$，使用公式 (8.10) 确定协方差矩阵 $\hat{\boldsymbol{\Sigma}}_k$，并使用公式 (8.35) 确定先验概率 $p_k$。
3.  使用公式 (8.34) 计算新的类别隶属概率 $u_{k\nu}$。归一化 $\boldsymbol{U}$ 的列。
4.  如果 $\boldsymbol{U}$ 没有显著变化，则停止；否则转到步骤 2。

### 8.3.1 期望最大化

由于上述算法与第 8.1 节的简单代价函数无关，我们可能会问它为何会收敛。事实上，FMLE 算法完全等同于将 *期望最大化* (EM) 算法 (Redner and Walker, 1984) 应用于聚类问题的高斯混合模型。在该表述中，给定聚类配置下观测到值 $\boldsymbol{g}$ 的概率密度 $p(\boldsymbol{g})$ 被建模为类别特定的多元正态概率密度函数 $p(\boldsymbol{g} \mid k)$ 与混合系数 $p_k$ 的叠加：

$$p(\boldsymbol{g}) = \sum_{k=1}^{K} p(\boldsymbol{g} \mid k) p_k. \quad (8.36)$$

该表达式与公式 (2.69) 形式相同，其中混合系数 $p_k$ 扮演先验概率的角色。为了获得模型的参数，需要最大化似然函数

$$\prod_{\nu=1}^{m} p(\boldsymbol{g}(\nu)) = \prod_{\nu=1}^{m} \left[ \sum_{k=1}^{K} p(\boldsymbol{g}(\nu) \mid k) p_k \right]$$

(8.37)

最大化过程在交替的 *期望* 步和 *最大化* 步中进行。在 FMLE 算法的步骤 3 中，计算类别隶属概率 $u_{k\nu} = p(k \mid \boldsymbol{g}(\nu))$。这对应于 EM 算法的期望步，其中混合模型的项 $p(\boldsymbol{g} \mid k) p_k$ 被重新计算。在 FMLE 算法的步骤 2 中，为 $k = 1 \dots K$ 估计 $p(\boldsymbol{g} \mid k)$ 的参数，即 $\hat{\boldsymbol{\mu}}_k$、$\hat{\boldsymbol{\Sigma}}_k$ 和混合系数 $p_k$。这对应于 EM 的最大化步；另见练习 9。

事实上，似然函数在每次迭代中必然增加，因此算法确实会收敛到似然函数的（局部）最大值。为了证明这一点，我们遵循 Bishop (2006) 的方法，将公式 (8.37) 写成更一般的形式

$$p(\mathcal{G} \mid \theta) = \prod_{\nu=1}^{m} \left[ \sum_{k=1}^{K} p(\boldsymbol{g}(\nu) \mid \theta_k) p_k \right],$$

(8.38)

其中 $\mathcal{G}$ 是观测数据集，$\theta_k$ 代表第 $k$ 个高斯分布的参数 $\boldsymbol{\mu}_k$、$\boldsymbol{\Sigma}_k$，而 $\theta$ 是模型所有参数的集合，$\theta = \{\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k, p_k \mid k = 1 \dots K\}$。

现在假设类别标签是已知的。也就是说，在第 6 章的符号中，假设我们已知

$$\boldsymbol{\ell} = \{\boldsymbol{\ell}_1 \dots \boldsymbol{\ell}_m\}, \quad \boldsymbol{\ell}_{\nu} = (0, \dots 1, \dots 0)^\top,$$

其中，如果观测 $\nu$ 属于类别 $k$，则 $(\boldsymbol{\ell}_{\nu})_k = \ell_{\nu k} = 1$，其他分量为 0。那么只需最大化似然函数

$$p(\mathcal{G}, \boldsymbol{\ell} \mid \theta) = \prod_{\nu=1}^{m} \left[ \sum_{k=1}^{K} \ell_{\nu k} p(\boldsymbol{g}(\nu) \mid \theta_k) p_k \right] = \prod_{\nu=1}^{m} \prod_{k=1}^{K} p(\boldsymbol{g}(\nu) \mid \theta_k)^{\ell_{\nu k}} p_k^{\ell_{\nu k}},$$

(8.39)

这是直接的，因为它可以对每个类别分别进行。因此，对公式 (8.39) 取对数，我们得到对数似然

$$\log p(\mathcal{G}, \boldsymbol{\ell} \mid \theta) = \sum_{\nu} \sum_{k} \log [p(\boldsymbol{g}(\nu) \mid \theta_k) p_k] \ell_{\nu k} = \sum_{k} \sum_{\nu \in C_k} \log [p(\boldsymbol{g}(\nu) \mid \theta_k) p_k].$$

然而，变量 $\boldsymbol{\ell}$ 是未知的；它们被称为 *潜在* 变量 (Bishop, 2006)。让我们假设潜在变量有一个未知的质量函数 $q(\boldsymbol{\ell})$。那么似然函数 $p(\mathcal{G} \mid \theta)$，公式 (8.38)，可以表示为 $p(\mathcal{G}, \ell \mid \theta)$ 在 $q(\ell)$ 上的平均值，

$$p(\mathcal{G} \mid \theta) = \sum_{\ell} p(\mathcal{G} \mid \ell, \theta)q(\ell) = \sum_{\ell} p(\mathcal{G}, \ell \mid \theta). \tag{8.40}$$

上式中的第二个等式源于条件概率的定义，公式 (2.65)。对数似然现在可以分离为两项，

$$\log p(\mathcal{G} \mid \theta) = \mathcal{L}(q, \theta) + \mathrm{KL}(q, p), \tag{8.41}$$

其中

$$\mathcal{L}(q, \theta) = \sum_{\ell} q(\ell) \log \left( \frac{p(\mathcal{G}, \ell \mid \theta)}{q(\ell)} \right) \tag{8.42}$$

和

$$\mathrm{KL}(q, p) = -\sum_{\ell} q(\ell) \log \left( \frac{p(\ell \mid \mathcal{G}, \theta)}{q(\ell)} \right). \tag{8.43}$$

这种分解可以通过写出

$$p(\mathcal{G}, \ell \mid \theta) = p(\ell \mid \mathcal{G}, \theta)p(\mathcal{G} \mid \theta),$$

（这同样源于条件概率的定义）并展开公式 (8.42) 立即看出：

$$\mathcal{L}(q, \theta) = \sum_{\ell} q(\ell)[\log p(\ell \mid \mathcal{G}, \theta) + \log p(\mathcal{G} \mid \theta) - \log q(\ell)]$$
$$= -\mathrm{KL}(q, p) + \sum_{\ell} q(\ell) \log p(\mathcal{G} \mid \theta) = -\mathrm{KL}(q, p) + \log p(\mathcal{G} \mid \theta).$$

这正是公式 (8.41)。

从第 2.7.1 节我们认识到 $\mathrm{KL}(q, p)$ 是 $q(\ell)$ 与后验密度 $p(\ell \mid \mathcal{G}, \theta)$ 之间的 Kullback–Leibler 散度。由于 $\mathrm{KL}(q, p) \geq 0$，且仅当两个密度相等时等号成立，因此有

$$\log p(\mathcal{G} \mid \theta) \geq \mathcal{L}(q, \theta),$$

即 $\mathcal{L}(q, \theta)$ 是 $\log p(\mathcal{G} \mid \theta)$ 的一个下界。EM 过程如下：

- **E步：** 设当前最佳参数集为 $\theta'$。通过将 $q(\ell)$ 估计为 $p(\ell \mid \mathcal{G}, \theta')$ 来最大化对数似然的下界，这使得 $\mathrm{KL}(q, p)$ 项消失，并且不影响对数似然，因为似然函数不依赖于 $q(\ell)$；参见公式 (8.40)。在此阶段，$\log p(\mathcal{G} \mid \theta') = \mathcal{L}(q, \theta')$。

- **M步：** 现在固定 $q(\ell)$，并对 $\theta$ 最大化 $p(\mathcal{G}, \ell \mid \theta)$（如上所述，这是直接的），得到一组新参数 $\theta''$，并导致下界 $\mathcal{L}(q, \theta'')$ 再次增加（除非它已经达到最大值）。这必然导致对数似然增加，因为 $q(\ell)$ 与 $p(\ell \mid \mathcal{G}, \theta'')$ 不同，因此 Kullback–Leibler 散度将为正。现在可以重复 E 步。因此，迭代这两个步骤将始终导致对数似然增加，直到达到最大值。

在 FMLE 算法迭代的任何阶段，数据集的当前对数似然估计值可由下式给出 (Bishop, 1995)

$$\sum_{\nu=1}^{m} \log p(\boldsymbol{g}(\nu)) = \sum_{k=1}^{K} \sum_{\nu=1}^{m} [u_{k\nu}]^{o} \log u_{k\nu}. \quad (8.44)$$

这里 $[u_{k\nu}]^{o}$ 是后验类别隶属概率的“旧”值，即在上一步确定的值。

### 8.3.2 模拟退火

尽管有初始化过程，FMLE（或 EM）算法与所有迭代方法一样，可能会陷入局部最优。一种补救方案是应用一种称为 *模拟退火* 的技术。在早期迭代中，隶属概率被赋予一个强的随机分量，并且只有逐渐地，计算出的类别值才被允许影响类别均值和协方差矩阵的估计。随机性的降低速率可以由温度参数 $T$ 确定，例如，

$$u_{k\nu} \rightarrow u_{k\nu}(1 - r^{1/T}) \quad (8.45)$$

在每次迭代中，其中 $r \in [0, 1]$ 是均匀分布的随机数，$T$ 初始化为某个最大值 $T_0$ (Hilger, 2001)。温度 $T$ 在每次迭代中按因子 $c < 1$ 减少，即 $T \rightarrow cT$。随着 $T$ 趋近于零，$u_{k\nu}$ 将越来越仅由公式 (8.34) 中的概率分布参数决定。

### 8.3.3 划分密度

由于公式 (8.12) 中的平方和代价函数 $E(C)$ 不再适用，我们与 Gath 和 Geva (1989) 一样，选择 *划分密度* 作为选择最佳聚类数的可能标准。为了得到它，首先定义 *模糊超体积* 为

$$FHV = \sum_{k=1}^{K} \sqrt{|\hat{\Sigma}_k|}. \quad (8.46)$$

### 8.3.4 实现说明

用于FMLE（或EM）聚类的Python脚本`em.py`在附录C中有详细说明。由于需要持续重新估计$\Sigma_k$，计算成本高昂，因此该算法不适合对大型和/或高维数据集进行聚类。协方差矩阵求逆的必要性有时也会导致不稳定。清单8.4展示了该脚本的摘录。在清单中，N是观测值的维度，K是类别数，U是类别隶属矩阵。通过索引数组变量`unfrozen`，可以额外指定参与聚类过程的观测值。在程序第32行，仅重新计算“未冻结”观测值的隶属概率$u_{j\nu}$，而其余观测值则“冻结”在其当前值；参见例如Bruzzone和Prieto（2000）。这将在下面的第8.4.1节中加以利用。由于聚类隶属度是多元概率密度，该脚本可选择生成概率图像；参见第6章和第7章。该图像可以进行后处理，例如使用第7.1.2节讨论的概率标签松弛滤波器。在讨论将空间信息纳入算法之前，我们将推迟给出EM聚类的示例。

清单8.4：高斯混合聚类（摘自脚本em.py）。

```
1    dU = 1.0
2    itr = 0
3    T = T0
4    print ('running EM on %i pixel vectors'%m)
5    while ((dU > 0.001) or (itr < 10)) and (itr < 500):
6        Uold = U+0.0
7        ms = np.sum(U,axis=1)
8        # prior probabilities
9        Ps = np.asarray(ms/m).ravel()
10       # cluster means
11       Ms = np.asarray((np.mat(U)*np.mat(G)).T)
12       # loop over the cluster index
13       for k in range(K):
14           Ms[:,k] = Ms[:,k]/ms[k]
15           W = np.tile(Ms[:,k].ravel(),(m,1))
16           Ds = G - W
17           # covariance matrix
18           for i in range(N):
19               W[:,i] = np.sqrt(U[k,:]) \
20                   .ravel()*Ds[:,i].ravel()
21           C = np.mat(W).T*np.mat(W)/ms[k]
22           Cs[k,:,:] = C
23           sqrtdetC = np.sqrt(np.linalg.det(C))
24           Cinv = np.linalg.inv(C)
25           qf = np.asarray(np.sum(np.multiply(Ds \
26                   ,np.mat(Ds)*Cinv),1)).ravel()
27           # class hypervolume and partition density
28           fhv[k] = sqrtdetC
29           idx = np.where(qf < 1.0)
30           pdens[k] = np.sum(U[k,idx])/fhv[k]
31           # new memberships
32           U[k,unfrozen] = np.exp(-qf[unfrozen]/2.0) \
33               *(Ps[k]/sqrtdetC)
34           # random membership for annealing
35           if T > 0.0:
36               Ur = 1.0 - np.random \
37                   .random(len(unfrozen))**(1.0/T)
38               U[k,unfrozen] = U[k,unfrozen]*Ur
```

该表达式与算法生成的椭球形聚类在特征空间中所占的体积成正比。例如，对于具有正态（椭圆）概率密度的二维聚类，在其主轴坐标系中，我们有：

$$\sqrt{|\Sigma|} = \sqrt{\left|\begin{array}{cc} \sigma_1^2 & 0 \\ 0 & \sigma_2^2 \end{array}\right|} = \sigma_1 \sigma_2 \approx \text{椭圆的面积（体积）。}$$

接下来，令$s$为所有位于聚类中心马氏距离单位内的观测值的隶属概率之和：

$$s = \sum_{\nu \in \mathcal{N}} \sum_{k=1}^{K} u_{\nu k}, \quad \mathcal{N} = \{\nu \mid (g(\nu) - \hat{\mu}_k)^\top \hat{\Sigma}_k^{-1} (g(\nu) - \hat{\mu}_k) < 1\}.$$

那么划分密度定义为

$$P_D = s / FHV. \tag{8.47}$$

假设数据由$\tilde{K}$个近似多元正态分布的像素组成的、分离良好的聚类构成，则划分密度应在$K = \tilde{K}$时达到最大值。

## 8.4 纳入空间信息

迄今为止描述的所有聚类算法都仅利用了各个观测值（像素向量）的光谱特性。图像内的空间关系，如尺度、连贯区域或纹理，并未被考虑在内。接下来，我们将探讨两种处理空间上下文的改进方法。它们将结合高斯混合分类进行说明，但同样可以应用于其他聚类方法。

### 8.4.1 多分辨率聚类

在使用EM算法执行高斯混合聚类之前，可以为所选场景创建一个图像金字塔，例如使用第4章描述的离散小波变换（DWT）滤波器组。然后，聚类将从最粗的分辨率开始，逐步向更细的分辨率进行，隶属概率将传递到每个连续的尺度（Hilger, 2001）。在我们的实现中，来自先前尺度的隶属概率在向上采样到下一个尺度后，如果超过某个阈值（例如0.9），则按照第8.3.4节讨论的方式进行冻结。金字塔的深度可由用户选择。

相关程序代码如清单8.5所示。变量DWTbands是一个DWTArray对象列表，每个图像波段对应一个对象，参见第4.3.2节。在最低分辨率下进行的初始聚类（第3行调用em()过程）在从第12行开始的for循环中逐渐细化，其中在较低分辨率下确定具有足够高隶属概率（≥ 0.9，第32行）的像素向量不会被重新分类。在第8行，聚类按划分密度降序排序。*除了提高计算收敛速度外，缩放还旨在将粗分辨率下提取的“空间感知”传递到更细的尺度。

清单8.5：多分辨率聚类（摘自脚本em.py）。

```
1     # cluster at minimum scale
2     try:
3         U,Ms,Cs,Ps,pdens = em(G,U,T0,beta,rows,cols)
4     except:
5         print('em failed')
6         return
7     # sort clusters wrt partition density
8     idx = np.argsort(pdens)
9     idx = idx[::-1]
10    U = U[idx,:]
11    # clustering at increasing scales
12    for i in range(max_scale-min_scale):
13        # expand U and renormalize
14        U = np.reshape(U,(K,rows,cols))
15        rows = rows*2
16        cols = cols*2
17        U = nd.zoom(U,(1,2,2))
18        U = np.reshape(U,(K,rows*cols))
19        idx = np.where(U<0.0)
20        U[idx] = 0.0
21        den = np.sum(U,axis=0)
22        for j in range(K):
23            U[j,:] = U[j,:]/den
24        # expand the image
25        for i in range(bands):
26            DWTbands[i].invert()
27        G = [DWTbands[i].get_quadrant(
28                0,float=True).ravel()
29                for i in range(bands)]
30        G = np.transpose(np.array(G))
31        # cluster
32        unfrozen = np.where(np.max(U,axis=0) < 0.90)
33        try:
34            U,Ms,Cs,Ps,pdens=em(G,U,0.0,beta,rows,cols,
35                                unfrozen=unfrozen)
36        except:
37            print('em failed')
38            return
```

### 8.4.2 空间聚类

如第4章所述，多光谱图像的类别标签可以由马尔可夫随机场的实现来表示，其中给定像素的标签可能仅受其直接邻域中其他像素类别标签的影响。根据Gibbs-Markov等价性（定理4.3），

清单8.6：空间聚类（摘自脚本em.py）。

```
1   # spatial membership
2   if beta > 0:
3       # normalize class probabilities
4       a = np.sum(U,axis=0)
5       idx = np.where(a == 0)[0]
6       a[idx] = 1.0
7       for k in range(K):
8           U[k,:] = U[k,:]/a
9       for k in range(K):
10          U_N = 1.0 - nd.convolve(
11              np.reshape(U[k,:],(rows,cols)),Nb)
12          V[k,:] = np.exp(-beta*U_N).ravel()
13      # combine spectral/spatial
14      U[:,unfrozen] = U[:,unfrozen]*V[:,unfrozen]
```

*这在第9章中将特别有用，当该算法用于聚类多光谱变化图像时，因为无变化像素通常形成最密集的聚类。

对于图像的任何完整标记 $\ell$，其概率密度由下式给出

$$p(\ell) = \frac{1}{Z} \exp(-\beta U(\ell)), \tag{8.48}$$

其中 $Z$ 是归一化常数，能量函数 $U(\ell)$ 由团势之和给出，

$$U(\ell) = \sum_{c \in \mathcal{C}} V_c(\ell), \tag{8.49}$$

相对于邻域系统 $\mathcal{N}$。如果我们仅讨论4-邻域，那么可能的团只有单点以及垂直或水平相邻的像素对，参见图4.15(a)。如果进一步将单点团的势设为零，并且随机场是各向同性的（与团的方向无关），那么我们可以将方程(8.49)写成如下形式

$$U(\ell) = \sum_{\nu \in \mathcal{I}} \sum_{\nu' \in \mathcal{N}_\nu} V_2(\ell_\nu, \ell_{\nu'}), \tag{8.50}$$

其中 $\mathcal{I}$ 是完整的图像格点，$\mathcal{N}_\nu$ 是像素 $\nu$ 的邻域，$V_2(\ell_\nu, \ell_{\nu'})$ 是两个相邻位置的团势。现在让我们选择

$$V_2(\ell_\nu, \ell_{\nu'}) = \frac{1}{4}(1 - u_{\ell_\nu \nu'}), \tag{8.51}$$

其中 $u_{\ell_\nu \nu'}$ 是聚类成员概率矩阵 $\boldsymbol{U}$ 的一个元素。这意味着，当邻域位置 $\nu'$ 与位置 $\nu$ 具有相同标签 $\ell_\nu$ 的概率 $u_{\ell_\nu \nu'}$ 很大时，团势就很小，该构型就更受青睐。结合方程(8.50)和(8.51)，

$$U(\ell) = \sum_{\nu \in \mathcal{I}} \frac{1}{4} \left( 4 - \sum_{\nu' \in \mathcal{N}_\nu} u_{\ell_\nu \nu'} \right) = \sum_{\nu \in \mathcal{I}} (1 - u_{\ell_\nu \mathcal{N}_\nu}). \tag{8.52}$$

这里 $u_{\ell_\nu \mathcal{N}_\nu}$ 是 $\ell_\nu$ 在邻域内的平均成员概率，

$$u_{\ell_\nu \mathcal{N}_\nu} = \frac{1}{4} \sum_{\nu' \in \mathcal{N}_\nu} u_{\ell_\nu \nu'}. \tag{8.53}$$

将方程(8.52)代入方程(8.48)，我们得到

$$p(\ell) = \frac{1}{Z} \prod_{\nu \in \mathcal{I}} \exp(-\beta(1 - u_{\ell_\nu \mathcal{N}_\nu})). \tag{8.54}$$

方程(8.54)让我们联想到之前用于基于像素聚类的似然函数，并提示了以下启发式假设（Hilger, 2001）：除了表征FMLE算法的*光谱*类成员概率 $u_{k\nu}$（由方程(8.34)给出）之外，引入一个*空间*类成员概率 $v_{k\nu}$，

$$v_{k\nu} \propto \exp(-\beta(1 - u_{k\mathcal{N}_\nu})). \tag{8.55}$$

## 图 8.5

对图6.1中ASTER场景的前四个主成分进行高斯混合聚类，八个聚类。

然后，通过将 $u_{k\nu}$ 替换为

$$\frac{u_{k\nu}v_{k\nu}}{\sum_{k'=1}^K u_{k'\nu}v_{k'\nu}}, \tag{8.56}$$

来确定第 $\nu$ 个观测值的组合*光谱-空间*类成员概率，除此之外，算法按之前的方式进行。注意，根据方程(8.34)和(8.55)，上述组合成员概率现在正比于

$$\frac{1}{\sqrt{|\hat{\Sigma}_k|}} \cdot \frac{m_k}{m} \cdot \exp\left(-\frac{1}{2}(g(\nu) - \hat{\mu}_k)^\top \hat{C}_k^{-1}(g(\nu) - \hat{\mu}_k) - \beta(1 - u_{k\mathcal{N}_\nu})\right).$$

这种将空间信息与光谱相似性度量（此处为马氏距离）相结合的方式，在Tran等人(2005)中被称为*加法形式*。

方程(8.55)中出现的量 $u_{k\mathcal{N}_\nu}$ 可以通过将二维核

$$
\begin{matrix}
0 & \frac{1}{4} & 0 \\
\frac{1}{4} & 0 & \frac{1}{4} \\
0 & \frac{1}{4} & 0
\end{matrix}
$$

与数组 $U$ 进行卷积来确定整个图像的值，前提是将后者重塑为正确的图像尺寸；参见代码清单8.6。（该核存储在变量Nb中。）

图8.5展示了一个示例，同样使用ASTER图像。分类是使用深度为2（即三个级别）的图像金字塔、退火温度 $T_0 = 0.5$ 和 $\beta = 0.5$ 确定的；参见附带的Jupyter笔记本。

## 8.5 基准测试

如果我们包括模糊K均值，那么我们已经引入了不下六种基于像素的聚类方法。那么我们应该使用哪一种呢？无监督图像分类的成功程度是出了名的难以量化；例如，参见Duda和Canty (2002)。这是因为根据定义，对于什么是“合理”的结果，没有先验信息。最终，判断是定性的，几乎是一个美学问题。

然而，为了更客观地比较我们目前所研究的算法，我们将使用以下代码生成一个“玩具”基准图像：

```python
from osgeo.gdalconst import GDT_Float32

image = np.zeros((800,800,3))
b = 2.0
image[99:699 ,299:499 ,:] = b
image[299:499 ,99:699 ,:] = b
image[299:499 ,299:499 ,:] = 2*b
n1 = np.random.randn(800,800)
n2 = np.random.randn(800,800)
n3 = np.random.randn(800,800)
image[:,:,0] += n1
image[:,:,1] += n2+n1
image[:,:,2] += n3+n1/2+n2/2
driver = gdal.GetDriverByName('GTiff')
outDataset = driver.Create('imagery/toy.tif',
                           800,800,3,GDT_Float32)

for k in range(3):
    outBand = outDataset.GetRasterBand(k+1)
    outBand.WriteArray(image[:,:,k],0,0)
    outBand.FlushCache()
outDataset = None
```

**图 8.6**
一个玩具图像的无监督分类。按行排列，从左到右，从上到下：玩具图像，K均值，核K均值，扩展K均值（在第一主成分上），模糊K均值，凝聚层次聚类，深度为0且 $\beta = 1.0$ 的高斯混合，深度为2且 $\beta = 0.0$ 的高斯混合，深度为2且 $\beta = 1.0$ 的高斯混合。

该图像显示在图8.6的左上角。它由三个“光谱波段”和三个类别组成，即深色背景、十字的四个点和十字中心。聚类大小差异很大（大约比例为12:4:1），且重叠很大，波段之间高度相关。代码清单3.4中的程序估计了图像噪声协方差矩阵：

```
run scripts/ex3_2 imagery/toy.tif

Noise covariance, file imagery/toy.tif
[[1.00600974 1.00667639 0.50545603]
 [1.00667639 2.00463715 1.00493322]
 [0.50545603 1.00493322 1.50670931]]
```

一些结果显示在图8.6中。无论是K均值变体还是没有缩放的高斯混合算法，都没有识别出所有三个类别。凝聚层次聚类取得了相当好的效果。当同时采用多分辨率和空间聚类时，高斯混合模型获得了“最佳”分类。高斯混合分类的成功并不特别令人惊讶，因为玩具图像的类别服从多元正态分布。然而，如果其他方法在正态分布上表现不佳，那么当面对真实的、非高斯数据时，它们可能也会同样表现不佳。

## 8.6 Kohonen自组织映射

Kohonen自组织映射（SOM），其一个简单示例如图8.7所示，属于一类通过竞争学习训练的神经网络（Hertz等人，1991；Kohonen，1989）。它作为探索多光谱图像类别结构的可视化工具非常有用。图中所示的神经元层可以具有任何几何形状，但通常选择一维、二维或三维阵列。输入信号是观测向量 $\boldsymbol{g} = (g_1, g_2 \dots g_N)^\top$，在图中，$N = 2$。每个神经元的输入都与一个突触权重相关联，因此对于 $K$ 个神经元，突触权重可以表示为一个 $(N \times K)$ 矩阵

$$\boldsymbol{w} = \begin{pmatrix} w_{11} & w_{12} & \cdots & w_{1K} \\ w_{21} & w_{22} & \cdots & w_{2K} \\ \vdots & \vdots & \vdots & \vdots \\ w_{N1} & w_{N2} & \cdots & w_{NK} \end{pmatrix}. \tag{8.57}$$

**图 8.7**
具有二维输入的二维Kohonen自组织映射。输入连接到所有16个神经元（仅显示了前四个连接）。

向量 $\boldsymbol{w}_k = (w_{1k}, w_{2k} \dots w_{Nk})^\top$ 的分量是第 $k$ 个神经元的突触权重。观测集 $\{\boldsymbol{g}(\nu) \mid \nu = 1 \dots m\}$（其中 $m > K$）构成了网络的训练数据。突触权重向量需要进行调整，以便以某种方式反映 $N$ 维特征空间中训练数据的类别结构。

训练过程如下。首先，从 $K$ 个训练观测值的随机子集中初始化神经元的权重，设置

$$\boldsymbol{w}_k = \boldsymbol{g}(k), \quad k = 1 \dots K. \tag{8.58}$$

然后，当一个新的训练向量 $\boldsymbol{g}(\nu)$ 呈现给网络输入时，其权重向量 $\boldsymbol{w}_k$ 距离 $\boldsymbol{g}(\nu)$ 最近的神经元被指定为“获胜者”。距离由 $\|\boldsymbol{g}(\nu) - \boldsymbol{w}_k\|$ 给出。假设获胜者的索引是 $k^*$。然后，其权重向量在训练向量的方向上移动一小段距离：

$$\boldsymbol{w}_{k^*}(\nu + 1) = \boldsymbol{w}_{k^*}(\nu) + \eta(\boldsymbol{g}(\nu) - \boldsymbol{w}_{k^*}(\nu)), \tag{8.59}$$

其中 $\boldsymbol{w}_{k^*}(\nu + 1)$ 是呈现第 $\nu$ 个训练向量后的权重向量；参见图8.8。参数 $\eta$ 称为网络的学习率。其目的是重复此学习过程，直到突触权重向量反映训练数据的类别结构，从而实现通常所说的特征空间的向量量化（Hertz等人，1991）。为了使该方法收敛，有必要允许学习率在训练过程中逐渐减小。一个方便的函数是

$$\eta(\nu) = \eta_{max} \left( \frac{\eta_{min}}{\eta_{max}} \right)^{\nu/m}$$

然而，SOM算法更进一步，试图将特征空间的*拓扑结构*也映射到网络上。这是通过为神经元网络中的获胜神经元定义一个邻域函数来实现的。通常选择如下形式的高斯函数

$$\mathcal{N}(k^*, k) = \exp(-d^2(k^*, k)/2\sigma^2)$$

其中 $d^2(k^*, k)$ 是网络阵列中神经元 $k^*$ 和 $k$ 之间距离的平方。例如，对于一个 $n \times n$ 的二维神经元阵列，$d^2(k^*, k)$ 可以用整数算术计算为

$$d^2(k^*, k) = [(k^* - 1) \bmod n - (k - 1) \bmod n]^2 + [(k^* - 1)/n - (k - 1)/n]^2. \quad (8.59)$$

在学习阶段，不仅获胜神经元的权重向量，其邻域内神经元的权重向量也会向训练向量的方向移动，移动量与邻域函数的值成正比：

$$\boldsymbol{w}_k(\nu + 1) = \boldsymbol{w}_k(\nu) + \eta(\nu)\mathcal{N}(k^*, k)(\boldsymbol{g}(\nu) - \boldsymbol{w}_k(\nu)), \quad k = 1 \dots K. \quad (8.60)$$

最后，邻域的范围也允许稳定地收缩：

$$\sigma(\nu) = \sigma_{max} \left( \frac{\sigma_{min}}{\sigma_{max}} \right)^{\nu/m}$$

通常，$\sigma_{max} \approx n/2$ 且 $\sigma_{min} \approx 1/2$。邻域最初是整个网络，但在训练结束时变得非常局部化。

对于多光谱卫星图像的聚类，使用立方体网络几何结构是有用的（Groß and Seibert, 1993）。在对一些有代表性的像素向量样本进行训练后，通过将每个像素向量与具有最接近突触权重向量的神经元相关联，对整个图像进行分类。然后，通过将该神经元在立方体中的位置映射到RGB颜色空间中的坐标，为像素着色。因此，$N$维特征空间被“投影”到三维RGB颜色立方体上，在特征空间中彼此接近的像素被赋予相似的颜色。Kohonen自组织映射的Python脚本记录在[附录C](https://example.com)中。在Jülich ASTER图像的所有九个波段上运行它：

```
run scripts/som -c 6 imagery/AST_20070501.tif

----------SOM -----------
AST_20070501_som.tif: equalization: (1, 2, 3): [0, 0, 1000, 1000]
```

![](img/906c77cfcabe075f5091d91461511e4a_407_0.png)

**图 8.9**
图1.1所示ASTER场景的九个VNIR和锐化SWIR光谱波段的Kohonen自组织映射。网络是一个尺寸为 $6 \times 6 \times 6$ 的立方体。

```
Sun Jun 16 15:16:59 2024
Input imagery/AST_20070501.tif
Color cube dimension 6
training...
elapsed time: 8.092823266983032
clustering...
elapsed time: 15.008501052856445
SOM written to: imagery/AST_20070501_som.tif
```

得到图8.9所示的Kohonen SOM。

## 8.7 图像分割与均值漂移

术语“图像分割”在其最广泛的意义上，指的是将数字图像划分为多个区域的过程。当然，我们在本章中考虑的所有无监督分类算法都属于这一类别。然而，这里我们将以更严格的方式使用该术语，即指不仅根据光谱相似性（本质上是迄今为止讨论的内容），而且还根据空间邻近性来划分像素。这种分割方法在低级计算机视觉和一般的自主图像处理中起着重要作用。流行的方法包括使用边缘检测器、分水岭分割、区域生长算法和形态学；有关于这些方法的很好概述，请参见Gonzalez and Woods (2017) 第10章。

分割还提供了基于单个区域的特征（不一定与像素强度相关，如形状、紧凑性、与其他区域的邻近性等）来细化聚类的可能性。这通常称为*基于对象*的分类。我们以描述一个特别流行的、称为*均值漂移*（mean shift）的非参数算法来结束本章（Fukunaga and Hostetler, 1975; Comaniciu and Meer, 2002）。

均值漂移算法是非参数的，因为它不对被聚类观测值的概率密度做任何假设。均值漂移通过将每个像素与估计概率密度中的一个局部最大值（称为*众数*）相关联，来划分 $N$ 维多光谱特征空间中的像素。对于每个像素，通过定义一个以该像素为中心、半径为 $r_{spectral}$ 的（超）球体，并计算球体内像素的均值来确定相关的众数。然后将球体的中心移动到该均值。这个过程持续进行直到收敛，即直到均值漂移小于某个阈值。在每次迭代中，球体移动到概率密度更高的区域，直到达到一个稳定的众数。该像素被分配到该众数。

从上面可以看出，均值漂移聚类*本身*不会导致我们在此讨论的严格意义上的图像分割。然而，只需将特征空间扩展到包括像素的空间位置，就会出现一种优雅的分割算法。除了 $r_{spectral}$ 之外，我们只需要区分一个空间半径 $r_{spatial}$ 来确定均值漂移。在对光谱和空间距离进行适当的归一化之后，例如，通过根据以下公式重新缩放像素强度

$$g(\nu) \rightarrow g(\nu)\frac{r_{spatial}}{r_{spectral}}, \quad \nu = 1 \dots m,$$

在连接的、$N+2$维的光谱-空间特征空间中，使用半径为 $r = r_{spatial}$ 的超球体执行均值漂移过程。

![](img/906c77cfcabe075f5091d91461511e4a_409_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_409_1.png)

**图 8.10**
左图：**图6.1**所示ASTER场景的前四个主成分（字节拉伸）的均值漂移分割（分割图像前三个波段RGB合成的空间子集）。右图：前三个主成分的RGB合成。

具体来说，令 $\boldsymbol{y}_{\nu} = \begin{pmatrix} \boldsymbol{g}(\nu) \ \boldsymbol{x}_{\nu} \end{pmatrix}, \nu = 1 \dots m$，表示组合特征空间中的图像像素，令 $\boldsymbol{z}_{\nu}, \nu = 1 \dots m$，表示分割结束后经过均值漂移滤波的像素，并定义 $S(\boldsymbol{w})$ 为半径 $r$ 内点 $\boldsymbol{w}$ 的像素集合（基数 $|S(\boldsymbol{w})|$）。那么算法如下：

*算法*（均值漂移分割）

对于每个 $\nu = 1 \dots m$，执行以下操作：

1.  设置 $k = 1$ 且 $\boldsymbol{w}_k = \boldsymbol{y}_{\nu}$。
2.  重复：
    $\boldsymbol{w}_{k+1} = \frac{1}{|S(\boldsymbol{w}_k)|} \sum_{\boldsymbol{y}_{\nu} \in S(\boldsymbol{w}_k)} \boldsymbol{y}_{\nu}$
    $k = k + 1$
    直到收敛到 $\boldsymbol{w} = \begin{pmatrix} \boldsymbol{f} \ \boldsymbol{x} \end{pmatrix}$。
3.  赋值 $\boldsymbol{z}_{\nu} = \begin{pmatrix} \boldsymbol{f} \ \boldsymbol{x}_{\nu} \end{pmatrix}$。

最后一步将滤波后的光谱分量 $\boldsymbol{f}$（光谱众数）分配给原始像素位置 $\boldsymbol{x}_{\nu}$。分割只是将所有具有相同众数的像素识别为一个区域。

直接实现这种多光谱图像分割算法会非常慢，因为需要为所有像素计算均值漂移。在Python脚本 **meanshift.py**（附录C）中，采用了两种近似方法来加速。首先，假设收敛点 $\boldsymbol{w}$ 半径 $r$ 内的所有像素也收敛到该众数，并将其排除在进一步处理之外。其次，所有足够接近（在距离 $r/3$ 内）从初始向量 $\boldsymbol{y}_{\nu}$ 到众数 $\boldsymbol{w}$ 所经过路径的像素，同样被分配到该众数并从计算中排除。此外，可以指定用户定义的最小区域大小。小于该最小值的区域被分配到组合空间/光谱特征空间中最近的区域。图8.10显示了一个均值漂移的示例。它是使用 $r_{spatial} = 30$、$r_{spectral} = 15$ 和最小区域大小为10个像素计算的：

```
run scripts/meanshift -p [1,2,3,4] -d [300,450,400,400] \
    -s 30 -r 15 -m 10 imagery/AST_20070501_pca.tif

=========================
    mean shift
=========================
infile: imagery/AST_20070501_pca.tif
filtering pixels...
result written to: imagery/AST_20070501_pca_meanshift.tif
elapsed time: 149.2563214302063
```

## 8.8 练习

1.  (a) 证明平方和代价函数，公式 (8.12)，可以等价地表示为

    $$E(C) = \frac{1}{2} \sum_{k=1}^{K} \bar{s}_k, \tag{8.61}$$

    其中 $\bar{s}_k$ 是第 $k$ 个聚类中点之间的平均平方距离，

    $$\bar{s}_k = \frac{1}{m_k} \sum_{i=1}^{m} \sum_{i'=1}^{m} u_{ki} u_{ki'} \|\boldsymbol{g}_i - \boldsymbol{g}_{i'}\|^2. \tag{8.62}$$

    (b) 回想一下，在8.2.2节的符号中，

    $$\mathcal{G}^{\top} U^{\top} M = (\hat{\boldsymbol{\mu}}_1 \dots \hat{\boldsymbol{\mu}}_k).$$

    因此，$(\mathcal{G}^{\top} U^{\top} M)U$ 是一个 $N \times m$ 矩阵，其第 $\nu$ 列是与第 $\nu$ 个观测值相关的均值向量。利用这一点

证明平方和损失函数也可以写成如下形式

$$E(C) = \text{tr}(\mathcal{G}\mathcal{G}^\top) - \text{tr}(\boldsymbol{U}^\top \boldsymbol{M}\boldsymbol{U}\mathcal{G}\mathcal{G}^\top).$$

2.  (a) Python脚本`kkmeans.py`仅使用了高斯核。请修改它以包含使用多项式核的选项；参见第4章，练习8。

(b) 代码

```python
from osgeo.gdalconst import GDT_Float32
import numpy as np
import gdal

image = np.zeros((400,400,2))
n = np.random.randn(400,400)
n1 = 8*np.random.rand(400,400)-4
image[:,:,0] = n1+8
image[:,:,1] = n1**2+0.3*np.random.randn(400,400)+8
image[:200,:,0] = np.random.randn(200,400)/2+8
image[:200,:,1] = np.random.randn(200,400)+14
driver = gdal.GetDriverByName('GTIFF')
outDataset = driver.Create('imagery/toy.tif',
                           400,400,3,GDT_Float32)
for k in range(2):
    outBand= outDataset.GetRasterBand(k+1)
    outBand.WriteArray(image[:,:,k],0,0)
    outBand.FlushCache()
outDataset = None
```

（参见随附的Jupyter笔记本）生成了一个双波段玩具图像，其中包含如图8.11所示的两个非线性可分的簇。尝试使用核K均值脚本以实现对该图像的良好聚类。将你的结果与清单8.1中的Python K均值实现进行比较。

3.  核K均值聚类与*谱聚类*密切相关（例如，参见Dhillon等人（2005））。设$\mathcal{K}$为一个$m \times m$的高斯核矩阵。定义对角*度*矩阵

$$\boldsymbol{D} = \text{Diag}(d_1 \dots d_m),$$

其中$d_i = \sum_{j=1}^m (\mathcal{K})_{ij}$，以及对称的*Laplacian*矩阵

$$\boldsymbol{L} = \boldsymbol{D} - \mathcal{K}.$$

最小化平方和损失函数的核化版本，即

$$E(C) = \text{tr}(\mathcal{K}) - \text{tr}(\boldsymbol{U}^\top \boldsymbol{M}\boldsymbol{U}\mathcal{K}),$$

![](img/906c77cfcabe075f5091d91461511e4a_412_0.png)

**图 8.11**
两个非线性可分的簇。

参见公式(8.63)，可以证明这等价于在$\boldsymbol{L}$的前$K$个特征向量（对应于$K$个最小特征值）所张成的空间中，对$m$个训练观测值进行普通（线性）聚类（von Luxburg, 2006; Shawe-Taylor and Cristianini, 2004）。

(a) 证明$\boldsymbol{L}$是半正定的，并且其最小特征值为零，对应的特征向量为$\mathbf{1}_m$。

(b) 编写一个Python函数`spectral_cluster(G, K)`来实现以下算法：（输入观测值$\boldsymbol{g}(\nu)$，$\nu = 1 \dots m$，以数据矩阵$\boldsymbol{G}$的形式与聚类数$K$一起传递给函数。）

*算法*（非归一化谱聚类）

1.  根据公式(8.64)确定Laplacian矩阵$\boldsymbol{L}$。
2.  计算$m \times K$矩阵$\boldsymbol{V} = (\boldsymbol{v}_1 \dots \boldsymbol{v}_K)$，其列是$\boldsymbol{L}$对应于$K$个最小特征值的特征向量。令$\boldsymbol{y}(\nu)$为由$\boldsymbol{V}$的第$\nu$行组成的$K$维向量，$\nu = 1 \dots m$。
3.  使用K均值算法将向量$\boldsymbol{y}(\nu)$划分为簇$C_1 \dots C_K$。
4.  将$\boldsymbol{g}(\nu)$的簇标签输出为$\boldsymbol{y}(\nu)$的簇标签。

(c) 将算法中的$\mathcal{G}$视为从多光谱图像中采样的训练数据集，建议如何将聚类结果推广到整个图像。

4.  编写一个Python例程，对图像光谱波段的熵进行一阶估计。*使用公式(8.18)中的定义，并将$p_i$解释为图像中像素强度为$i$的概率，$i = 0 \dots 255$。（*提示：*某些强度可能具有零概率。零的对数未定义，但当$p \to 0$时，乘积$p \cdot \log p \to 0$。）

5.  修改清单8.3（EKM算法）中的程序，通过使用阈值化的Sobel滤波器屏蔽边缘像素，以获得对方差$\sigma^2$更稳健的估计；参见第5.2.1节。

6.  以练习5中修改后的程序为起点，编写一个脚本，对具有多个光谱波段的图像数据执行扩展K均值聚类。*提示：*你可以考虑运行具有$K \approx 200$的凝聚层次聚类算法以降低维度，然后对结果应用EKM算法。

7.  推导公式(8.27)中关于当簇$k$和$j$合并时平方和损失函数的净变化表达式。

8.  回顾第8.3.3节中模糊超体积的定义，即

$$FHV = \sum_{k=1}^{K} \sqrt{|\hat{\Sigma}_k|},$$

其中$\hat{\Sigma}_k$是第$k$个簇的估计协方差矩阵，公式(8.10)。这个量本身可以用作损失函数，因为它衡量了对应于某个划分$C$的簇的紧凑性。假设观测值$g(\nu)$通过某个任意的非奇异变换矩阵$T$重新缩放，即$g'(\nu) = Tg(\nu)$。证明任何基于原始观测值$g(\nu)$通过最小化$FHV$来实现划分$C$的算法，对于变换后的观测值$g'(\nu)$也将产生相同的划分。

9.  （EM算法）考虑一组一维观测值$\{g(\nu) \mid \nu = 1 \dots m\}$，它们需要根据如下形式的高斯混合模型聚类为$K$类

$$p(g) = \sum_{k=1}^{K} p(g \mid k)\Pr(k),$$

*一阶*意味着假设所有像素强度在统计上是独立的。

其中$\Pr(k)$是权重因子，$\sum_{k=1}^K \Pr(k) = 1$，并且

$$p(g \mid k) = \frac{1}{\sqrt{2\pi}\sigma_k} \exp\left(-\frac{(g - \mu_k)^2}{2\sigma_k^2}\right).$$

观测值的对数似然为

$$\mathcal{L} = \log \prod_{\nu=1}^m p(g(\nu)) = \sum_{\nu=1}^m \log \left( \sum_{k=1}^K p(g(\nu) \mid k) \Pr(k) \right).$$

(a) 在贝叶斯定理的帮助下，证明该表达式在模型参数$\mu_k$、$\sigma_k$和$\Pr(k)$取以下值时达到最大：

$$\mu_k = \frac{\sum_\nu \Pr(k \mid g(\nu)) g(\nu)}{\sum_\nu \Pr(k \mid g(\nu))}$$
$$\sigma_k^2 = \frac{\sum_\nu \Pr(k \mid g(\nu)) (g(\nu) - \mu_k)^2}{\sum_\nu \Pr(k \mid g(\nu))}$$
$$\Pr(k) = \frac{1}{m} \sum_\nu \Pr(k \mid g(\nu)).$$

(b) EM算法包括迭代这三个方程（按给定顺序），以及

$$\Pr(k \mid g(\nu)) \propto p(g(\nu) \mid k) \Pr(k), \quad \sum_k \Pr(k \mid g(\nu)) = 1,$$

直到收敛。解释为什么这对于一维数据与FMLE算法相同。

10. 给出立方体几何自组织映射中$d^2(k^*, k)$的整数算术表达式。

11. 旅行商问题（TSP）是找到地图上$n$个点（城市）之间访问每个点恰好一次的最短闭合路线。使用一维自组织映射以闭合环路的形式编程实现TSP的近似解。

12. (a) 第8.7节的均值漂移分割算法被称为“边缘保持”。解释为什么如此。

(b) 为简单起见，使用均匀核来确定均值漂移，即算法中的超球面$S$，我们可以将其表示为

$$S(\boldsymbol{w} - \boldsymbol{y}_\nu) = \begin{cases} 1 & \text{for } \|\boldsymbol{w} - \boldsymbol{y}_\nu\| \leq r \\ 0 & \text{otherwise} \end{cases}.$$

我们也可以使用径向基（高斯）核

$$k(\boldsymbol{w} - \boldsymbol{y}_\nu) = \exp\left(-\frac{\|\boldsymbol{w} - \boldsymbol{y}_\nu\|^2}{2r^2}\right).$$

点$\boldsymbol{w}$处的密度估计为（参见第6.4节）

$$p(\boldsymbol{w}) = \frac{1}{m(2\pi r^2)^{(N+2)/2}} \sum_{\nu=1}^{m} \exp\left(-\frac{\|\boldsymbol{w} - \boldsymbol{y}_{\nu}\|^2}{2r^2}\right)$$

而$\boldsymbol{w}$处的估计梯度，即$p(\boldsymbol{w})$变化最快的方向，是

$$\frac{\partial p(\boldsymbol{w})}{\partial \boldsymbol{w}}.$$

证明均值漂移始终在梯度方向上。（这表明均值漂移算法无需实际估计密度即可找到分布的众数，并且可以证明这是一个普遍结果（Comaniciu and Meer, 2002）。）

(c) OpenCV Python包导出了函数`PyrMeanShiftFiltering()`，用于对RGB彩色图像执行均值漂移滤波。首先创建一个图像金字塔，并在最小（顶层）层上运行滤波过程。之后，将结果传播到更大的层，并且仅在那些层颜色与金字塔较低分辨率层相差超过`sr`的像素上再次运行迭代。在代码片段中：

```python
import cv2 as cv
src = cv.fromarray(src)
dst = cv.CreateMat(rows, cols, cv.CV_8UC3)
cv.PyrMeanShiftFiltering(src, sp, sr, dst, maxLevel)
```

变量为：

- `src`：源8位3通道图像，numpy数组格式
- `sp`：空间窗口半径
- `sr`：颜色窗口半径。
- `dst`：目标图像，与源图像格式和大小相同。
- `maxLevel`：最大金字塔层级，从0开始。

编写一个Python脚本，使用两级金字塔（`maxLevel=1`）对三波段多光谱图像执行均值漂移分割。

# 9 变化检测

引用一篇关于变化检测的著名（尽管现在看来有些过时）综述文章（Singh, 1989）的话：

> 使用遥感数据进行变化检测的基本前提是，地表覆盖的变化必须导致辐射值的变化……[这些变化]相对于其他因素引起的辐射变化必须足够大。

因此，在比较不同时间获取的给定场景的多光谱图像时，需要尽可能校正像素强度，以消除由太阳光照、大气条件、观测角度、地形效应或传感器定标等无关因素引起的差异。对于SAR图像，太阳光照或云层覆盖不起作用，但其他考虑因素同样重要。如果进行逐像素比较，则图像还必须精确配准，以避免因像素错位而产生的虚假信号。第5章讨论了部分所需的预处理步骤。图9.1展示了两幅配准后的卫星图像。

**图 9.1**
印度斯坦一个水库的LANDSAT 5 TM TOA图像（波段4、5、7的RGB合成，直方图均衡化）；左图获取于1998年3月29日，右图获取于1998年5月16日。

完成必要的预处理后，通常会检查所涉及光谱波段的各种函数（差值、比值或线性组合），以某种方式突出其中包含的变化信息。图9.1中水库西缘的浅层淹没一目了然。然而，在两个获取时间之间还发生了其他变化，需要更多的图像处理才能清晰区分。在本章中，我们将提及一些常用于增强双时相卫星图像中“变化信号”的技术。然后，我们将特别关注用于可见光/红外图像的*多元变化检测*（MAD）算法（Nielsen et al., 1998; Nielsen, 2007），以及基于复Wishart分布的极化SAR数据变化统计量（Conradsen et al., 2003, 2016）。本章最后介绍变化检测的一个“逆”应用，其中*未变化*像素用于多时相图像的自动相对辐射归一化（Canty and Nielsen, 2008）。关于一般背景下变化检测的综述，请参阅Radke et al. (2005), Coppin et al. (2004)，以及最近专注于深度学习方法的Parelius (2023)。

## 9.1 简单方法

检测两幅经过适当校正和配准的多光谱图像（由$N$维随机向量$\boldsymbol{F}$和$\boldsymbol{G}$表示）中变化的一种简单方法是，将它们逐分量相减，然后检查$N$幅差值图像

$$D_i = F_i - G_i, \quad i = 1 \dots N. \tag{9.1}$$

小的强度差异表示无变化，大的正值或负值表示变化，可以设置决策阈值来定义显著性。阈值通常以相对于平均差值（视为对应于无变化）的标准差倍数来表示。如果检测到的信号不相关，差值图像的方差就是

$$\text{var}(D_i) = \text{var}(G_i) + \text{var}(F_i), \quad i = 1 \dots N,$$

大约是单个图像波段噪声的两倍。当光谱通道中的显著差异特征被组合起来，试图表征所发生的变化类型时，就称为*光谱变化向量分析*（Jensen, 2005）。

**图 9.2**
图9.1双时相场景的NDVI差值图像。

或者，有时会在连续图像之间计算强度比值

$$\frac{F_k}{G_k}, \quad k = 1 \dots N \qquad (9.2)$$

接近1的比值对应于无变化，而小值和大值表示变化。这种方法应用于可见光/红外数据的一个缺点是，即使随机变量本身是正态分布的，随机变量的比值也不是正态分布的，因此用标准差定义的对称阈值无效。更正式地说，对于具有加性误差的数据（如可见光/红外图像像素），判断无变化假设的最佳统计量涉及观测值的线性组合，而不是比值。

对于SAR图像，情况根本不同。根据公式（5.26），两个不相关的$m$视强度图像差值的方差为

$$\mathrm{var}(G - F) = \frac{\langle G \rangle^2 + \langle F \rangle^2}{m}.$$

对于给定的变化，简单地对差值图像进行阈值处理，在明亮区域（平均强度大）产生的误差会比在较暗区域（平均强度小）更大。事实上，结果表明，图像比值是检测多视SAR强度图像中变化的更好选择。这将在本章第9.6.1节中说明。Oliver and Quegan (2004) 在其著作第12章中进行了详细讨论。

更复杂的代数组合，如植被指数（NDVI）差值或缨帽变换，也在使用中。这类操作可以方便地在GEE服务器上使用API中提供的众多数学图像操作来完成。例如，使用图9.1的图像：

```python
import ee
import IPython.display as disp

ee.Initialize()

im1 = ee.Image('projects/.../assets/CRC5/LT5_19980329_sub')
im2 = ee.Image('projects/.../assets/CRC5/LT5_19980516_sub')
ndvi1 = im1.normalizedDifference(['b4', 'b3'])
ndvi2 = im2.normalizedDifference(['b4', 'b3'])
url = ndvi1.subtract(ndvi2) \
    .getThumbURL({'min':-0.3, 'max':0.3})
disp.Image(url=url)
```

笔记本输出单元格见图9.2。

如果两幅配准后的卫星图像已经使用例如第6章介绍的某种算法进行了分类以生成专题图，那么可以比较类别标签来确定地表覆盖变化。然而，这种方法是有问题的，因为如果分类是在像素级别进行的（而不是使用分割或对象），那么分类误差（通常>5%）可能会破坏甚至主导真实的变化信号，具体取决于后者的强度。

## 9.2 主成分分析（PCA）

在两幅不同时间获取的配准多光谱图像$F$和$G$的波段$i$像素强度散点图中，每个点都是随机向量$(F_i, G_i)^T$的一个实现。由于未变化像素在时间上高度相关，它们将沿着主轴形成一个狭窄、细长的簇，而变化像素则会散布在离主轴一定距离的地方；见图9.3。第二主成分测量与第一主轴垂直方向的强度，因此将量化给定像素的相关变化程度，甚至可以作为变化图像。

**图 9.3**
图9.1双时相图像光谱波段4的散点图。

**图 9.4**
迭代PCA。实线是初始主轴，虚线对应五次后续迭代。

**图 9.5**
图9.1双时相图像经过五次主成分分析迭代后的变化概率。

### 9.2.1 迭代PCA

由于主轴是由所有像素的协方差矩阵对角化确定的，因此无变化轴可能定义不清。为了克服这个问题，可以使用从前一次迭代获得的变化程度确定的每个像素权重，迭代计算主成分。

**主成分分析（PCA）**

清单9.1展示了使用迭代PCA进行变化检测的Python程序的一部分。在初始主成分变换后，使用第8.3节的EM例程将第二主成分聚类为两类。像素属于中心簇的概率数组U[0,:]大致代表其未变化的概率。补数组U[1, :]则包含变化概率。对于第二主成分位于第一主轴一个标准差范围内的观测值，其未变化概率被“冻结”为1，以加速收敛。利用未变化概率作为权重，重新计算协方差矩阵并重复PCA。在示例脚本中，此过程迭代了五次。结果如图9.4和9.5所示。在图9.5中，显示的是U[1, :]而非第二主成分，因为它能更好地突出变化。该方法可以推广到同时处理所有多光谱波段（Wiemker, 1997）。

清单9.1：用于变化检测的迭代主成分分析（摘自脚本ex9_1.py）。

```python
1    # centered data matrix
2    G = np.zeros((rows*cols,2))
3    G[:,0] = G1-np.mean(G1)
4    G[:,1] = G2-np.mean(G2)
5    # initial PCA
6    cpm = auxil.Cpm(2)
7    cpm.update(G)
8    eivs,w = np.linalg.eigh(cpm.covariance())
9    eivs = eivs[::-1]
10   w = w[:,::-1]
11   pcs = G*w
12   plt.plot([-1,1],[-np.abs(w[0,1]/w[0,0]),
13                    np.abs(w[0,1]/w[0,0])])
14   # iterated PCA
15   itr = 0
16   while itr<5:
17       sigma = np.sqrt(eivs[1])
18       U = np.random.rand(2,rows*cols)
19       # cluster the second PC
20       unfrozen=np.where(np.abs(pcs[:,1]) >= sigma)[0]
21       frozen=np.where( np.abs(pcs[:,1]) < sigma)[0]
22       U[0,frozen] = 1.0
23       U[1,frozen] = 0.0
24       for j in range(2):
25           U[j,:]=U[j,:]/np.sum(U,0)
26       U=em.em(G,U,0,0,rows,cols,unfrozen=unfrozen)[0]
27       # re-sample the weighted covariance matrix
28       cpm.update(G,U[0,:])
29       cov = cpm.covariance()
30       eivs,w = np.linalg.eigh(cov)
31       eivs = eivs[::-1]
32       w = w[:,::-1]
33       # weighted PCs
34       pcs = G*w
35       # plot the first principal axis
36       plt.plot([-1,1],[-np.abs(w[0,1]/w[0,0]),
37                    np.abs(w[0,1]/w[0,0])],dashes=[4,4])
38       itr += 1
```

**图9.6**
两个相隔0.7秒拍摄的交通场景。

### 9.2.2 核主成分分析

对于高度非线性的数据，基于线性变换（如PCA）的变化检测预计效果较差。作为一个例证（Nielsen and Canty, 2008），考虑图9.6中的双时相场景。这些图像是使用德国航空航天中心（DLR）的机载DLR 3K相机系统（Kurz et al., 2007）记录的，该系统由三台现成相机组成，安装在一个支架上，一台相机朝向天底方向，另外两台相机沿航迹方向倾斜约35°。图中显示的1000 × 1000像素子图像是在德国慕尼黑附近一条繁忙的高速公路上相隔0.7秒获取的。图像之间已配准到亚像素精度。地面上唯一的物理变化是由车辆运动引起的。

图9.7显示了由两个交通场景的第一波段组成的双波段双时相图像的普通PCA（左）和核PCA（右）的第二主成分。核PCA在第4章中讨论过。可以看到变化敏感度大致相同，变化表现为亮和暗的像素，未变化则表示为中灰色。在图9.8中，数据被人为地“非线性化”，即对第二波段的强度进行平方，而保持第一波段不变。对于普通PCA的情况，现在出现了错误指示变化的亮和暗像素，而使用核PCA时，第五核主成分更正确地指示了真实的变化。

**图9.7**
线性数据的主成分分析变化检测。左：普通PCA的第二主成分，右：核PCA的第二主成分。

**图9.8**
非线性数据的主成分分析变化检测。左：普通PCA的第二主成分，右：核PCA的第五主成分。

## 9.3 多变量变化检测

让我们继续考虑同一场景的两个$N$波段光学/红外图像，它们在不同时间获取，其间地面反射率在某些位置发生了变化，但并非所有地方都变化。我们现在对第一幅图像中所有$N$个波段的强度进行线性组合，由随机向量$G_1$表示，从而创建一个由随机变量表征的标量图像

$U = a^\top G_1$。

系数向量$a$尚未指定。我们对第二幅图像（由$G_2$表示）做同样的操作，形成线性组合

$V = b^\top G_2$。

然后观察标量差值图像$U - V$。变化信息现在包含在单个图像中。当然，必须以某种合适的方式选择系数$a$和$b$。在Nielsen等人（1998）中，建议通过对向量$G_1$和$G_2$表示的两组随机变量应用标准典型相关分析（CCA）（由Hotelling于1936年首次描述）来确定它们。正如我们将看到的，由此产生的线性组合是按相似性（相关性）排序的，而不是像原始图像中那样按波长排序。这提供了一个更自然的框架来寻找变化。形成线性组合还有一个额外的好处，即由于中心极限定理（定理2.4），所涉及的量越来越能被正态分布很好地描述。

稍微提前一点，在对双时相图像执行CCA时，我们最大化随机变量$U$和$V$之间的相关性$\rho$，由（见公式(2.21)）给出

$\rho = \frac{\text{cov}(U, V)}{\sqrt{\text{var}(U)} \sqrt{\text{var}(V)}}$。 (9.3)

显然，$U$和$V$的任意倍数具有相同的相关性，因此必须选择一个约束条件。一个方便的约束是

$\text{var}(U) = \text{var}(V) = 1$。 (9.4)

注意，在此约束下，差值图像的方差为

$$\text{var}(U - V) = \text{var}(U) + \text{var}(V) - 2\text{cov}(U, V) = 2(1 - \rho). \quad (9.5)$$

因此，在公式(9.4)的约束下最大化相关性（公式(9.3)）的向量$\boldsymbol{a}$和$\boldsymbol{b}$实际上将最小化差值图像的方差。

在取差值之前使图像尽可能相似的理念被许多所谓的*异常变化检测*方法所遵循，包括Schaum和Stocker（1997）的*时间色彩*方法。统一概述请参见Theiler和Matsekh（2009）。

### 9.3.1 典型相关分析（CCA）

因此，典型相关分析涉及对每组图像波段$(G_{1_1} \dots G_{1_N})$和$(G_{2_1} \dots G_{2_N})$进行线性变换，使得变换后的分量不是根据波长排序，而是根据它们的相互相关性排序；特别参见Anderson（2003）。

双时相多光谱图像可以由组合随机向量$\begin{pmatrix} \boldsymbol{G}_1 \\ \boldsymbol{G}_2 \end{pmatrix}$表示。该随机向量具有一个$2N \times 2N$的协方差矩阵，可以写成分块形式：

$$\boldsymbol{\Sigma} = \begin{pmatrix} \boldsymbol{\Sigma}_{11} & \boldsymbol{\Sigma}_{12} \\ \boldsymbol{\Sigma}_{12}^\top & \boldsymbol{\Sigma}_{22} \end{pmatrix}.$$

假设图像数据已减去均值，$\boldsymbol{\Sigma}_{11} = \langle \boldsymbol{G}_1 \boldsymbol{G}_1^\top \rangle$是第一幅图像的协方差矩阵，$\boldsymbol{\Sigma}_{22} = \langle \boldsymbol{G}_2 \boldsymbol{G}_2^\top \rangle$是第二幅图像的协方差矩阵，$\boldsymbol{\Sigma}_{12} = \langle \boldsymbol{G}_1 \boldsymbol{G}_2^\top \rangle$是两者之间的协方差矩阵。那么，对于变换后的变量$U$和$V$，我们有

$$\text{var}(U) = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{11} \boldsymbol{a}, \quad \text{var}(V) = \boldsymbol{b}^\top \boldsymbol{\Sigma}_{22} \boldsymbol{b}, \quad \text{cov}(U, V) = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b}.$$

CCA现在包括在约束$\boldsymbol{a}^\top \boldsymbol{\Sigma}_{11} \boldsymbol{a} = 1$和$\boldsymbol{b}^\top \boldsymbol{\Sigma}_{22} \boldsymbol{b} = 1$下最大化协方差$\boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b}$。如果按照通常的程序，我们为每个约束引入拉格朗日乘子$\nu/2$和$\mu/2$，那么问题就变成了最大化无约束拉格朗日函数

$$L = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b} - \frac{\nu}{2}(\boldsymbol{a}^\top \boldsymbol{\Sigma}_{11} \boldsymbol{a} - 1) - \frac{\mu}{2}(\boldsymbol{b}^\top \boldsymbol{\Sigma}_{22} \boldsymbol{b} - 1).$$

将关于$\boldsymbol{a}$和$\boldsymbol{b}$的导数设为零，得到

$$\begin{aligned} \frac{\partial L}{\partial \boldsymbol{a}} &= \boldsymbol{\Sigma}_{12} \boldsymbol{b} - \nu \boldsymbol{\Sigma}_{11} \boldsymbol{a} = \mathbf{0} \\ \frac{\partial L}{\partial \boldsymbol{b}} &= \boldsymbol{\Sigma}_{12}^\top \boldsymbol{a} - \mu \boldsymbol{\Sigma}_{22} \boldsymbol{b} = \mathbf{0}. \end{aligned} \quad (9.6)$$

将上述第一个方程左乘向量 $\boldsymbol{a}^{\top}$，第二个方程左乘 $\boldsymbol{b}^{\top}$，并利用约束条件，可立即得到

$$\nu = \mu = \boldsymbol{a}^{\top} \boldsymbol{\Sigma}_{12} \boldsymbol{b} = \rho.$$

因此，我们可以将方程 (9.6) 写成如下形式

$$\begin{aligned} \boldsymbol{\Sigma}_{12} \boldsymbol{b} - \rho \boldsymbol{\Sigma}_{11} \boldsymbol{a} &= \mathbf{0} \\ \boldsymbol{\Sigma}_{12}^{\top} \boldsymbol{a} - \rho \boldsymbol{\Sigma}_{22} \boldsymbol{b} &= \mathbf{0}. \end{aligned}$$

接下来，将方程 (9.7) 的第一个方程乘以 $\rho$，第二个方程左乘 $\boldsymbol{\Sigma}_{22}^{-1}$。这给出

$$\rho \boldsymbol{\Sigma}_{12} \boldsymbol{b} = \rho^2 \boldsymbol{\Sigma}_{11} \boldsymbol{a}$$

以及

$$\boldsymbol{\Sigma}_{22}^{-1} \boldsymbol{\Sigma}_{12}^{\top} \boldsymbol{a} = \rho \boldsymbol{b}.$$

最后，结合方程 (9.8) 和 (9.9)，我们得到关于变换系数 $\boldsymbol{a}$ 的以下方程

$$\boldsymbol{\Sigma}_{12} \boldsymbol{\Sigma}_{22}^{-1} \boldsymbol{\Sigma}_{12}^{\top} \boldsymbol{a} = \rho^2 \boldsymbol{\Sigma}_{11} \boldsymbol{a}.$$

类似的论证（练习 1）可得到关于 $\boldsymbol{b}$ 的相应方程，即

$$\boldsymbol{\Sigma}_{12}^{\top} \boldsymbol{\Sigma}_{11}^{-1} \boldsymbol{\Sigma}_{12} \boldsymbol{b} = \rho^2 \boldsymbol{\Sigma}_{22} \boldsymbol{b}.$$

方程 (9.10) 和 (9.11) 是广义特征值问题，类似于我们在第 3 章中遇到的最小噪声分量 (MNF) 和最大自相关因子 (MAF) 变换；参见方程 (3.55) 和 (3.72)。但请注意，它们通过特征值 $\rho^2$ 耦合在一起。所需的投影 $U = \boldsymbol{a}^{\top} \boldsymbol{G}_1$ 由方程 (9.10) 的特征向量 $\boldsymbol{a}_1 \dots \boldsymbol{a}_N$ 给出，对应特征值 $\rho_1^2 \ge \rho_2^2 \ge \dots \ge \rho_N^2$。类似地，所需的投影 $V = \boldsymbol{b}^{\top} \boldsymbol{G}_2$ 由方程 (9.11) 的特征向量 $\boldsymbol{b}_1 \dots \boldsymbol{b}_N$ 给出，对应*相同*的特征值。

求解特征值问题会生成新的多光谱图像 $\boldsymbol{U} = (U_1 \dots U_N)^{\top}$ 和 $\boldsymbol{V} = (V_1 \dots V_N)^{\top}$，其分量称为*典型变量* (CVs)。典型变量按相似性（相关性）排序，而不是像原始图像那样按波长排序。典型相关系数 $\rho_i = \text{corr}(U_i, V_i)$，$i = 1 \dots N$，是耦合特征值问题的特征值的平方根。数对 $(U_1, V_1)$ 具有最大相关性，数对 $(U_2, V_2)$ 在与 $U_1$ 和 $V_1$ 都正交（不相关）的条件下具有最大相关性（见下文），依此类推。取配对差值则生成一系列变换后的差值图像

$$M_i = U_i - V_i, \quad i = 1 \dots N,$$

称为*多元变化检测* (MAD) *变量* (Nielsen et al., 1998)。由于我们处理的是变化检测，我们希望典型变量对 $U_i$ 和 $V_i$ 像原始图像波段一样呈正相关。这可以通过适当选择特征向量对 $\boldsymbol{a}_i, \boldsymbol{b}_i$ 的相对符号来轻松实现，以确保 $\boldsymbol{a}_i^\top \Sigma_{12} \boldsymbol{b}_i > 0, i = 1 \dots N$。

> *Nielsen et al. (1998) 最初将 MAD 变量按相反顺序编号，相关性最低的典型变量排在最前。

用于多元变化检测的 Python 脚本 iMad.py 在附录 C 中有文档说明。一个示例如图 9.9 所示，通过以下命令获得：

```
# 运行 iMAD 变换
%run scripts/iMad -i 50 -n imagery/LT5_19980329_sub.tif \
                  imagery/LT5_19980516_sub.tif
# 设置显著性水平并计算变化图
%run scripts/iMadmap -m \
imagery/MAD(LT5_19980329_sub-LT5_19980516_sub).tif 0.0001
```

此代码实际上运行的是*迭代加权 MAD* 方法，稍后将进行解释。

### 9.3.2 正交性性质

方程 (9.10) 和 (9.11) 具有如下形式

$$\Sigma_1 a = \rho^2 \Sigma a, \quad (9.13)$$

其中 $\Sigma_1$ 和 $\Sigma$ 都是对称矩阵，且 $\Sigma$ 是正定矩阵。方程 (9.13) 可以用与第 3 章中 MNF 变换相同的方式求解。为方便起见，我们在此重复该过程。首先，将方程 (9.13) 写成如下形式

$$\Sigma_1 a = \rho^2 LL^\top a,$$

其中 $\Sigma$ 已被其 Cholesky 分解 $LL^\top$ 替代。矩阵 $L$ 是正定下三角矩阵。等价地，

$$L^{-1} \Sigma_1 (L^\top)^{-1} L^\top a = \rho^2 L^\top a$$

或者，令 $d = L^\top a$，并利用逆和转置的可交换性，

$$[L^{-1} \Sigma_1 (L^{-1})^\top] d = \rho^2 d,$$

这是关于对称矩阵 $L^{-1} \Sigma_1 (L^{-1})^\top$ 的标准特征值问题。设其特征向量为 $d_i$。由于它们是正交且归一化的，我们有

$$\delta_{ij} = d_i^\top d_j = a_i^\top LL^\top a_j = a_i^\top \Sigma a_j. \quad (9.14)$$

由方程 (9.14)，分别取 $\Sigma = \Sigma_{11}$ 和 $\Sigma = \Sigma_{22}$，可得

$$\text{cov}(U_i, U_j) = a_i^\top \Sigma_{11} a_j = \delta_{ij}$$
$$\text{cov}(V_i, V_j) = b_i^\top \Sigma_{22} b_j = \delta_{ij}. \quad (9.15)$$

此外，根据方程 (9.9)，

$$b_i = \frac{1}{\rho_i} \Sigma_{22}^{-1} \Sigma_{21} a_i.$$

因此，结合方程 (9.10)，我们有

$$\operatorname{cov}(U_i, V_j) = \mathbf{a}_i^\top \mathbf{\Sigma}_{12} \mathbf{b}_j = \mathbf{a}_i^\top \frac{1}{\rho_j} \mathbf{\Sigma}_{12} \mathbf{\Sigma}_{22}^{-1} \mathbf{\Sigma}_{21} \mathbf{a}_j = \rho_j \mathbf{a}_i^\top \mathbf{\Sigma}_{11} \mathbf{a}_j = \rho_j \delta_{ij}.$$

因此我们看到，典型变量*除了数对 $(U_i, V_i)$ 外，所有变量都是互不相关的*，并且这些数对按相关性递减排序。MAD 变量本身因此也是互不相关的，它们的协方差由下式给出

$$\operatorname{cov}(M_i, M_j) = \operatorname{cov}(U_i - V_i, U_j - V_j) = 0, \quad i \neq j = 1 \dots N,$$

它们的方差由下式给出

$$\sigma_{M_i}^2 = \operatorname{var}(U_i - V_i) = 2(1 - \rho_i), \quad i = 1 \dots N.$$

第一个 MAD 变量在其像素强度上具有最小方差。第二个 MAD 变量在像素强度与第一个变量的像素强度统计不相关的条件下具有最小离散度；第三个在与前两个不相关的条件下具有最小离散度，依此类推。根据变化的类型，任何分量都可能显示出显著的变化信息。例如，有趣的小尺度人为变化通常与占主导地位的季节性植被变化或随机图像噪声无关，因此此类变化集中在低阶 MAD 变量中是很常见的。事实上，该方法最精妙的方面之一是它将不同类别的变化分类到不同的、不相关的图像分量中。

### 9.3.3 迭代加权 MAD

现在让我们想象同一场景的两幅图像，在相似条件下于不同时间获取，但地面反射率完全没有发生变化。那么它们之间唯一的差异将是由仪器噪声和大气波动等随机效应引起的。在这种情况下，我们期望生成的任何差值分量的直方图都非常接近高斯分布。特别是，MAD 变量由于不相关，应遵循多元、零均值、协方差矩阵为对角的正态分布。变化观测值会或多或少地强烈偏离这种分布。正如第 9.2.1 节中的迭代主成分方法一样，因此我们可能期望，如果能建立一个越来越好的无变化背景来检测变化，MAD 变换的灵敏度会得到提高 (Nielsen, 2007)。这同样可以通过迭代方案来实现，在计算下一次迭代的均值和协方差矩阵时

### 9.3.4 尺度不变性

MAD 方法的另一个优势在于，其涉及的计算对于原始图像强度的线性与仿射变换具有不变性。这意味着该方法对两次获取时大气条件或传感器校准的线性差异不敏感。尺度不变性还提供了利用 MAD 变换以全自动方式对多时相影像进行相对辐射归一化的可能性，这将在下文第 9.7 节中解释。

我们可以如下说明这种不变性。假设第二幅图像 $G_2$ 经过某种线性变换

$$H = TG_2,$$

其中 $T$ 是一个常数非奇异矩阵。* 那么，耦合广义特征值问题（公式 (9.10) 和 (9.11)）的相关协方差矩阵变为

$$\Sigma_{1h} = \langle G_1 H^\top \rangle = \Sigma_{12} T^\top$$
$$\Sigma_{11} \text{ 保持不变}$$
$$\Sigma_{hh} = \langle H H^\top \rangle = T \Sigma_{22} T^\top.$$

耦合特征值问题现在变为

$$\Sigma_{12} T^\top (T \Sigma_{22} T^\top)^{-1} T \Sigma_{12}^\top a = \rho^2 \Sigma_{11} a$$
$$T \Sigma_{12}^\top \Sigma_{11}^{-1} \Sigma_{12} T^\top c = \rho^2 T \Sigma_{22} T^\top c,$$

其中 $c$ 是变换后图像 $H$ 所需的投影向量。容易看出，这些方程等价于

$$\Sigma_{12} \Sigma_{22}^{-1} \Sigma_{12}^\top a = \rho^2 \Sigma_{11} a$$
$$\Sigma_{12}^\top \Sigma_{11}^{-1} \Sigma_{12} (T^\top c) = \rho^2 \Sigma_{22} (T^\top c),$$

这与公式 (9.10) 和 (9.11) 完全相同，只是 $b$ 被 $T^\top c$ 所替代。因此，变换情况下的 MAD 分量与之前一样，

$$a_i^\top G_1 - c_i^\top H = a_i^\top G_1 - c_i^\top T G_2 = a_i^\top G_1 - (T^\top c_i)^\top G_2 = a_i^\top G_1 - b_i^\top G_2.$$

### 9.3.5 正则化

为避免在求解公式 (9.10) 和 (9.11) 时可能出现的近似奇异问题，有时在 MAD 算法中引入某种形式的正则化是有用的 (Nielsen, 2007)。当光谱波段数 $N$ 很大时，例如涉及高光谱影像的变化检测，这尤其必要。通过长度惩罚进行正则化的概念已在第 2.6.4 节中介绍。这里，我们允许对 CCA 中的特征向量 $\boldsymbol{a}$ 和 $\boldsymbol{b}$ 进行长度惩罚，将约束条件 (9.4) 替换为

$$(1-\lambda)\text{var}(U) + \lambda\|\boldsymbol{a}\|^2 = (1-\lambda)\text{var}(V) + \lambda\|\boldsymbol{b}\|^2 = 1, \quad (9.21)$$

*平移变换 $H = G_2 + C$（其中 $C$ 是常数向量）显然不会产生任何影响，因为数据矩阵在变换前总是经过中心化处理。

---

**图 9.10**
对**图 9.1** 的双时相图像进行 12 次迭代 MAD 变换后的典型相关系数 $\rho_i$，$i = 1 \dots 6$。

![](img/906c77cfcabe075f5091d91461511e4a_432_0.png)

---

```
----------------IRMAD ----------------
Sun Jun 30 12:26:15 2024
first scene: imagery/LT5_19980329_sub.tif
second scene: imagery/LT5_19980516_sub.tif
rho: [0.99183095 0.96437037 0.9305281 0.87602746 0.85445809 0.4660925 ]
result written to: imagery/MAD(LT5_19980329_sub-LT5_19980516_sub).tif
elapsed time: 11.810488939285278
```

在迭代 MAD 变换时，观测值会以某种适当的方式进行加权。*

确定权重的一种方法是对 MAD 变量进行无监督分类，例如使用**第 8 章**的高斯混合算法，设置 $K$ 个*先验*簇，其中一个代表无变化，$K - 1$ 个簇代表不同类别的变化。然后，无变化的像素类别成员概率可以为迭代提供权重。这种方法是无监督的，不会区分哪些簇对应变化，哪些对应无变化，但无变化簇可以通过其紧凑性来识别，例如通过其划分密度；参见**第 8.3.3 节**。然而，这种方法的缺点是必须为每次迭代重复执行计算成本高昂的聚类过程。此外，必须做出或多或少任意的决定来确定存在多少个无变化簇，并且通常需要容忍聚类结果的不可预测性。

> *这实际上是允许在**第 2 章**描述的临时均值算法中使用权重的主要动机。

另一种方案是继续直接检查 MAD 变量。令随机变量 $Z$ 表示标准化 MAD 变量的平方和，

$$Z = \sum_{i=1}^{N} \left( \frac{M_i}{\sigma_{M_i}} \right)^2,$$

其中 $\sigma_{M_i}$ 由公式 (9.18) 给出。那么，由于无变化观测值预期服从正态分布且不相关，对应于无变化观测值的 $Z$ 的实现值应服从自由度为 $N$ 的卡方分布（定理 2.6）。事实上，$Z$ 可以被解释为变化的似然比检验统计量。假设

$$\boldsymbol{M} = (M_1, \dots M_N)^\top \sim \mathcal{N}(\boldsymbol{\mu}, \boldsymbol{\Sigma}),$$

其中 $\boldsymbol{\Sigma}$ 已知且为对角矩阵，考虑假设检验
$H_0 : \boldsymbol{\mu} = \mathbf{0}$ 无变化
$H_1 : \boldsymbol{\mu} \neq \mathbf{0}$ 有变化。
由于我们对每个像素恰好进行一次观测 $\boldsymbol{M}$，均值的最大似然估计就是 $\hat{\boldsymbol{\mu}} = \boldsymbol{M}$。根据定义 2.7，似然比检验统计量为

$$Q = \frac{L(\boldsymbol{\mu} = \mathbf{0})}{L(\hat{\boldsymbol{\mu}} = \boldsymbol{M})} = \frac{\exp(-\frac{1}{2} \boldsymbol{M}^\top \boldsymbol{\Sigma}^{-1} \boldsymbol{M})}{\exp(-\frac{1}{2} (\boldsymbol{M} - \boldsymbol{M})^\top \boldsymbol{\Sigma}^{-1} (\boldsymbol{M} - \boldsymbol{M}))} = \exp(-\frac{1}{2} \boldsymbol{M}^\top \boldsymbol{\Sigma}^{-1} \boldsymbol{M}),$$

由此我们推导出服从卡方分布的检验统计量

$$Z = -2 \ln Q = \boldsymbol{M}^\top \boldsymbol{\Sigma}^{-1} \boldsymbol{M} = \sum_{i=1}^{N} \frac{M_i^2}{\sigma_{M_i}^2}. \tag{9.19}$$

对于统计量的一个观测值 $z$，其 $P$ 值（即从卡方分布中抽取的样本 $z$ 达到或超过该值的概率）因此为

$$\mathcal{P} = 1 - P_{\chi^2, N}(z). \tag{9.20}$$

小的 $P$ 值表示变化，因此在每次迭代后，$P$ 值本身可用于在重新采样以确定下一次迭代的均值和协方差矩阵之前对每个像素进行加权，从而逐渐减少变化观测值对 MAD 变换的影响。迭代持续进行，直到满足某个停止准则，例如典型相关系数 $\rho_i$，$i = 1 \dots N$ 没有显著变化。Nielsen (2007) 将此过程称为*迭代加权* MAD（IR-MAD 或 iMAD）算法。

附录 C 中记录的 Python 脚本 `iMad.py` 以这种方式迭代 MAD 变换。水库场景（图 9.1）的迭代典型相关系数如图 9.10 所示，相应的变化图如图 9.9 所示。

---

**清单 9.2：典型相关与正则化（摘自 Python 脚本 iMad.py）。**

```python
#       weighted covariance matrices and means
S = cpm.covariance()
means = cpm.means()
#       reset prov means object
cpm.__init__(2*bands)
s11 = S[0:bands,0:bands]
s11 = (1-lam)*s11 + lam*np.identity(bands)
s22 = S[bands:,bands:]
s22 = (1-lam)*s22 + lam*np.identity(bands)
s12 = S[0:bands,bands:]
s21 = S[bands:,0:bands]
c1 = s12*linalg.inv(s22)*s21
b1 = s11
c2 = s21*linalg.inv(s11)*s12
b2 = s22
#       solution of generalized eigenproblems
if bands>1:
    mu2a,A = auxil.geneiv(c1,b1)
    mu2b,B = auxil.geneiv(c2,b2)
#       sort a
    idx = np.argsort(mu2a)
    A = (A[:,idx])[:,::-1]
#       sort b
    idx = np.argsort(mu2b)
    B = (B[:,idx])[:,::-1]
    mu2 = (mu2b[idx])[::-1]
else:
    mu2 = c1/b1
    A = 1/np.sqrt(b1)
    B = 1/np.sqrt(b2)
#       canonical correlations
mu = np.sqrt(mu2)
a2 = np.diag(A.T*A)
b2 = np.diag(B.T*B)
sigma = np.sqrt( (2-lam*(a2+b2))/(1-lam)-2*mu )
rho=mu*(1-lam)/np.sqrt( (1-lam*a2)*(1-lam*b2) )
```

其中 $\text{var}(U) = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{11} \boldsymbol{a}$，$\text{var}(V) = \boldsymbol{b}^\top \boldsymbol{\Sigma}_{22} \boldsymbol{b}$，$\lambda$ 是一个正则化参数。为了在约束条件下最大化协方差 $\text{cov}(U, V) = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b}$，我们现在最大化无约束的拉格朗日函数

$$L = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b} - \frac{\nu}{2}((1-\lambda)\boldsymbol{a}^\top \boldsymbol{\Sigma}_{11} \boldsymbol{a} + \lambda \|\boldsymbol{a}\|^2 - 1) - \frac{\mu}{2}((1-\lambda)\boldsymbol{b}^\top \boldsymbol{\Sigma}_{22} \boldsymbol{b} + \lambda \|\boldsymbol{b}\|^2 - 1).$$

令导数为零，我们得到

$$\begin{aligned} \frac{\partial L}{\partial \boldsymbol{a}} &= \boldsymbol{\Sigma}_{12} \boldsymbol{b} - \nu(1-\lambda)\boldsymbol{\Sigma}_{11} \boldsymbol{a} - \nu \lambda \boldsymbol{a} = 0 \\ \frac{\partial L}{\partial \boldsymbol{b}} &= \boldsymbol{\Sigma}_{12}^\top \boldsymbol{a} - \mu(1-\lambda)\boldsymbol{\Sigma}_{22} \boldsymbol{b} - \mu \lambda \boldsymbol{b} = 0. \end{aligned} \tag{9.22}$$

将上述第一个方程左乘 $\boldsymbol{a}^\top$，得到

$$\boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b} - \nu((1-\lambda)\boldsymbol{a}^\top \boldsymbol{\Sigma}_{11} \boldsymbol{a} + \lambda \|\boldsymbol{a}\|^2) = 0$$

并且，根据 (9.21)，$\nu = \boldsymbol{a}^\top \boldsymbol{\Sigma}_{12} \boldsymbol{b}$。类似地，将第二个方程左乘 $\boldsymbol{b}^\top$，我们有 $\mu = \boldsymbol{b}^\top \boldsymbol{\Sigma}_{12}^\top \boldsymbol{a} = \nu$。方程 (9.22) 现在可以写成单个广义特征值问题（$\boldsymbol{I}$ 是 $N \times N$ 单位矩阵）

$$\begin{pmatrix} \boldsymbol{0} & \boldsymbol{\Sigma}_{12} \\ \boldsymbol{\Sigma}_{21} & \boldsymbol{0} \end{pmatrix} \begin{pmatrix} \boldsymbol{a} \\ \boldsymbol{b} \end{pmatrix} = \mu \begin{pmatrix} (1-\lambda)\boldsymbol{\Sigma}_{11} + \lambda \boldsymbol{I} & \boldsymbol{0} \\ \boldsymbol{0} & (1-\lambda)\boldsymbol{\Sigma}_{22} + \lambda \boldsymbol{I} \end{pmatrix} \begin{pmatrix} \boldsymbol{a} \\ \boldsymbol{b} \end{pmatrix}. \tag{9.23}$$

注意，当 $\lambda = 0$ 时，此方程等价于方程 (9.7)。还要注意，特征值 $\mu$ 是 $U$ 和 $V$ 的协方差，而不是相关系数。因此，根据方程 (9.21)，

$$\sigma_{MAD}^2 = \text{var}(U) + \text{var}(V) - 2\text{cov}(U, V) = \frac{2 - \lambda(\|\boldsymbol{a}\|^2 + \|\boldsymbol{b}\|^2)}{1 - \lambda} - 2\mu \tag{9.24}$$

相关系数为

$$\rho = \frac{\mu}{\sqrt{\text{var}(U)\text{var}(V)}} = \frac{\mu(1-\lambda)}{\sqrt{(1-\lambda\|\boldsymbol{a}\|^2)(1-\lambda\|\boldsymbol{b}\|^2)}} \tag{9.25}$$

仅当 $\lambda = 0$ 时，上式才简化为 $\rho = \mu$。正则化作为 Python iMAD 脚本中的一个选项被包含。

带正则化的典型相关分析在代码清单 9.2 的 Python 脚本摘录中进行了说明。在使用加权临时均值法（第 2.3.2 节）收集图像统计信息后，第 2 行和第 3 行从 cpm 类实例中提取双时相图像的协方差矩阵和均值向量。然后构建 CCA 所需的（正则化）协方差矩阵（第 6 至 11 行），并在第 18 和 19 行求解广义特征值问题，即方程 (9.10) 和 (9.11)，或者对于单波段图像，在第 28 至 30 行求解。接着，在第 35 和 36 行，根据方程 (9.24) 和 (9.25) 分别确定 MAD 标准差和典型相关系数。

### 9.3.6 后处理

MAD 变换可以通过后续应用 MAF 变换来增强，以改善 MAD 变量的空间相干性（Nielsen 等人，1998）。（当图像噪声估计为相邻像素强度之差时，MAF 变换等同于第 3 章讨论的 MNF 变换。）以这种方式后处理的 MAD 分量被称为 MAD/MAF。

### 9.3.7 无监督变化分类

下图 9.11 显示了与图 6.1 相同区域的 LANDSAT 场景，分别在夏季早期和晚期获取。图 9.12 提供了两次获取之间发生的显著变化的相当好的可视化。灰色/绿色（无特征）区域对应于建成区和森林树冠，这两者在两次获取之间均未发生显著变化。由各种亮色区域指示的显著变化相当异质，不易解释，但从其形式来看，许多明显与耕地有关，其他则与两个露天煤矿的活动有关。我们现在可以更进一步（Canty 和 Nielsen，2006），尝试在多维 MAD 或 MAD/MAF 特征空间中对变化和未变化像素进行聚类，例如使用第 8 章讨论的高斯混合算法。由于未变化聚类往往占主导地位，因此可以预期，这仅在发生大量变化且存在一些*先验*信息的情况下才有意义。

![](img/906c77cfcabe075f5091d91461511e4a_437_0.png)

**图 9.11** 2001 年 6 月 26 日和 2001 年 8 月 29 日在德国于利希上空获取的 LANDSAT 7 ETM 图像。波段 4、5 和 6 的 RGB 彩色合成，采用线性 2% 拉伸。

MAD(LE7_20010626-LE7_20010829)_cmap.tif: equalization: (1, 2, 3): [0, 0, 1000, 1000]

![](img/906c77cfcabe075f5091d91461511e4a_438_0.png)

**图 9.12** 图 9.11 双时相场景的 iMAD 分量 1、2 和 3 的 RGB 合成。MAD 变量在显著性水平 0.0001 处进行阈值处理。

关于变化类别数量的信息。在当前情况下，场景中的主要作物是甜菜、玉米和谷物。前两者在第二次获取时的八月份仍在成熟，而谷物田地已经收割。因此，我们可以假设两个主要的变化类别：成熟的作物和已收割的作物。考虑到一个未变化类别和一个用于其他类型变化的“其他”类别，我们因此可以尝试通过假设总共四个类别来对 iMAD 图像进行分类：

```
run scripts/em -K 4 \
    imagery/MAD(LE7_20010626-LE7_20010829)
```

```
-------------------------
      EM clustering
-------------------------
infile:   imagery/MAD(LE7_20010626-LE7_20010829)
clusters: 4
T0:       0.500000
beta:     0.500000
scale:    2
running EM on 62500 pixel vectors
em iteration 0: dU: 0.836431 loglike: -97996.679848
em iteration 10: dU: 0.959525 loglike: -13378.398171
em iteration 20: dU: 1.000000 loglike: -11130.729298
em iteration 30: dU: 0.999997 loglike: -11338.581835
em iteration 40: dU: 0.411141 loglike: -9477.856172
em iteration 50: dU: 0.021389 loglike: -9393.008548
em iteration 60: dU: 0.003319 loglike: -9395.696867
running EM on 250000 pixel vectors
em iteration 0: dU: 1.000000 loglike: -316164.037620
em iteration 10: dU: 0.000946 loglike: -45944.946901
running EM on 1000000 pixel vectors
em iteration 0: dU: 1.000000 loglike: -935050.848265
em iteration 10: dU: 0.000749 loglike: -191617.238590
...
classified image written to: imagery/MAD(LE7_20010626
                           -LE7_20010829)_em
elapsed time: 29.9761760235
```

![](img/906c77cfcabe075f5091d91461511e4a_439_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_439_1.png)

**图 9.13**
左：假设总共 4 个聚类，对图 9.9 的 iMAD 图像的空间子集进行高斯混合聚类。右：2001 年 8 月 29 日获取的图像的第 4 波段。

聚类后的 iMAD 图像的空间子集显示在图 9.13 的左侧，并与右侧第二次（八月）获取的第 4 波段进行比较。黑色像素是未变化观测值。黄色像素对应于第 4 波段（近红外）的低反射率，因此可以相当有把握地将其与已收割的谷物联系起来。

### 9.3.8 Google Earth Engine 上的 iMAD

迭代加权 MAD 算法针对 GEE Python API 编程，函数为

```
imad(current, prev)
```

可以从 Python 模块 auxil.eeMad.py 导入：

```
from auxil.eeMad import imad
```

参见附录 C。为了实现该算法，函数 imad() 在一个长度等于最大 iMAD 迭代次数的整数列表上进行迭代：

```
inputlist = ee.List.sequence(1, maxitr)
...
result = ee.Dictionary(inputlist.iterate(imad, first))
```

在迭代过程中，inputlist 的元素构成 imad(current, prev) 中的 current 参数，而 prev 参数（在上述语句中初始化为 first）是一个 ee.Dictionary，包含要处理的双时相图像波段、每次迭代累积的典型相关系数、当前的 iMAD 图像、当前的卡方图像，以及一个用于指示何时应停止迭代的标志。例如，这里是一个包装函数，用于从 GEE 数据存档访问两个多光谱图像并运行 iMAD 算法，返回最终的 MAD 变量：

```
def iMad(cid, poly, sd1, ed1, sd2, ed2, bns, maxitr):
    collection = ee.ImageCollection(cid) \
        .filterBounds(poly) \
        .filterDate(ee.Date(sd1), ee.Date(ed1)) \
        .sort('system:time_start', False)
    image1 = ee.Image(collection.first()).select(bns)
    collection = ee.ImageCollection(cid) \
        .filterBounds(poly) \
        .filterDate(ee.Date(sd2), ee.Date(ed2)) \
        .sort('system:time_start', False)
    image2 = ee.Image(collection.first()).select(bns)
    image2 = image2.register(image1, 60)
    inputlist = ee.List.sequence(1, maxitr)
    first = ee.Dictionary({'done': ee.Number(0),
        'image': image1.addBands(image2).clip(poly),
        'allrhos': [ee.List.sequence(1, len(bns))],
```

![](img/906c77cfcabe075f5091d91461511e4a_441_0.png)

**图 9.14**
使用 GEE Python API 计算的图 9.11 双时相影像子集的第一个 iMAD 变量。地图数据 (c) OpenStreetMap。

```python
'chi2':ee.Image.constant(0),
'MAD':ee.Image.constant(0)}
madnames = ['MAD'+str(i+1) for i in range(len(bns))]
# run the algorithm
result = ee.Dictionary(inputlist.iterate(imad,first))
MAD = ee.Image(result.get('MAD')).rename(madnames)
return MAD
```

此处，`poly` 是一个包含感兴趣区域的 `ee.Geometry.Polygon`。因此，要处理图 9.11 的六月和八月 LANDSAT 7 ETM 影像，我们执行以下 notebook 单元格：

```python
collectionid = 'LANDSAT/LE07/C01/T1_RT_TOA'
bandNames = ['B1','B2','B3','B4','B5','B7']
startDate1 = '2001-06-25'
endDate1 = '2001-06-27'
startDate2 = '2001-08-28'
endDate2 = '2001-08-30'
maxitr = 50
MAD = iMad(collectionid,poly,startDate1,
           endDate1,startDate2,endDate2,
           bandNames,maxitr)
```

在配套的 notebook 中，多边形是从交互式地图中选择的。代码实际上并未在 GEE 服务器上执行，直到我们尝试在地图上显示结果或请求导出到资产，例如：

```python
m.add_layer(
    TileLayer(url=GetTileLayerUrl(
        MAD.select('MAD1').visualize(min=-3, max=3) )))
```

配套 Jupyter notebook 中第一个 iMAD 变量的“滑动地图”显示如图 9.14 所示。有关在 Google Earth Engine 上使用 iMAD 变换的详细三部分教程，请参阅：

https://developers.google.com/earth-engine/tutorials/community/imad-tutorial-pt1

## 9.4 使用极化 SAR 影像进行变化检测

第 5 章中，极化 SAR 影像像素以视数平均复协方差矩阵的形式表示（公式 (5.30) 或 (5.32)）。假设测量的散射幅度（对于全四极化，由下式给出）

$$s = \begin{pmatrix} s_{hh} \ \sqrt{2}s_{hv} \ s_{vv} \end{pmatrix}, \quad (9.26)$$

确实是零均值复多元正态分布，那么我们期望多视协方差矩阵观测值

$$\bar{c} = \frac{1}{m} \sum_{\nu=1}^{m} s(\nu)s(\nu)^{\dagger} = \langle ss^{\dagger} \rangle,$$

至少近似服从复 Wishart 分布，将为影像统计特性提供良好的表征。Conradsen 等人 (2003) 开发了一种基于复 Wishart 分布的逐像素似然比检验，用于检测两次影像获取之间的变化，后来将该方法推广到多时相影像序列 (Conradsen et al., 2016)。下文将解释他们的变化检测算法，并像往常一样用 Python 编程实现。

### 9.4.1 标量影像：伽马分布

我们将采用 Conradsen 等人 (2003, 2016) 附录中的方法，从较简单的标量强度影像或单极化情况开始，然后在第 9.4.2 节中处理适用于双极化和四极化数据的多元情况。

#### 9.4.1.1 双时相数据

遵循第 5.4.3 节介绍斑点滤波时使用的符号，我们将某个初始时间获取的 $m$ 视平均单极化 SAR 强度影像中的像素表示为随机变量 $G_1$，其均值为 $\langle G_1 \rangle = x_1$。此处，$x_1$ 理解为视数平均的底层信号，例如 $\langle |s_{hh}|^2 \rangle$。给定 $x_1$ 的值，$G_1$ 的密度函数，根据公式 (5.34)，是伽马密度

$$p(g_1 \mid x_1) = \frac{1}{(x_1/m)^m \Gamma(m)} g_1^{m-1} e^{-g_1 m / x_1}. \tag{9.27}$$

对于稍后时间获取的第二幅影像 $G_2$，具有 $m$ 视且 $\langle G_2 \rangle = x_2$，我们有

$$p(g_2 \mid x_2) = \frac{1}{(x_2/m)^m \Gamma(m)} g_2^{m-1} e^{-g_2 m / x_2}. \tag{9.28}$$

我们现在按照定义 2.7 中描述的方式建立似然比检验。在像素未变化的原假设 $H_0$ 下，$x_1 = x_2 = x$，$x$ 的似然函数为

$$L_0(x) = p(g_1 \mid x)p(g_2 \mid x) = \frac{1}{(x/m)^{2m}\Gamma(m)^2} g_1^{m-1} g_2^{m-1} e^{-(g_1+g_2)m/x}, \tag{9.29}$$

在备择假设 $H_1$ 下，$x_1 \neq x_2$，$x_1$ 和 $x_2$ 的似然函数为

$$L_1(x_1, x_2) = p(g_1 \mid x_1)p(g_2 \mid x_2)$$
$$= \frac{1}{(x_1/m)^m(x_2/m)^m\Gamma(m)^2} g_1^{m-1} g_2^{m-1} e^{-(g_1 m/x_1 + g_2 m/x_2)}. \tag{9.30}$$

通过对数似然函数求导，很容易证明（练习 5(a)）似然函数 $L_0(x)$ 在以下值处取得最大值

$$\hat{x} = \frac{g_1 + g_2}{2}$$

而 $L_1(x_1, x_2)$ 在以下值处取得最大值

$$\hat{x}_1 = g_1, \quad \hat{x}_2 = g_2.$$

然后，根据公式 (2.77) 和一些简单的代数运算，似然比检验的临界域为

$$\frac{L_0(\hat{x})}{L_1(\hat{x}_1, \hat{x}_2)} = \frac{(g_1/m)^m(g_2/m)^n}{\left(\frac{g_1+g_2}{2m}\right)^{2m}} = 2^{2m} \frac{g_1^m g_2^n}{(g_1+g_2)^{2m}} \leq t. \tag{9.31}$$

等价地，

$$\left( \frac{g_1 g_2}{(g_1 + g_2)^2} \right)^m \leq \frac{t}{2^{2m}}$$

![](img/906c77cfcabe075f5091d91461511e4a_444_0.png)

**图 9.15**
在（近似）无变化区域获取的两幅 Sentinel S1 影像的 VV 波段比值，与自由度为 2m 和 2m（其中 m=5）的 F 分布图的比较。

或

$$\frac{g_1 g_2}{(g_1 + g_2)^2} \leq \tilde{t},$$

其中 $\tilde{t}$ 取决于 $t$。对上述不等式两边取倒数并化简，我们得到

$$\frac{g_1}{g_2} + \frac{g_2}{g_1} \geq \frac{1}{t} - 2.$$

因此，临界域的形式为

$$\frac{g_1}{g_2} \leq c_1 \text{ 或 } \frac{g_1}{g_2} \geq c_2,$$

其中决策阈值 $c_1$ 和 $c_2$ 取决于 $\tilde{t}$。

因此，检验统计量是对应于 SAR 像素强度比值的随机变量 $G_1/G_2$。它检验在时间 $t_1$ 和 $t_2$ 之间强度是否显著增加或显著减少。我们仍然需要它的分布。$G_1$ 和 $G_2$ 都具有形式为（公式 (9.27) 或 (9.28)）的伽马分布

$$p(g \mid x) = \frac{1}{(x/m)^m \Gamma(m)} g^{m-1} e^{-gm/x}.$$

进行变量替换 $z = 2gm/x$，或反解得 $g(z) = xz/2m$，根据定理 2.1，对于随机变量 $Z$，我们有

$$p(z \mid x) = p(g(z) \mid x) \left| \frac{dg}{dz} \right| = \frac{1}{(x/m)^m \Gamma(m)} \left( \frac{xz}{2m} \right)^{m-1} e^{-z/2} \left| \frac{dg}{dz} \right|.$$

由于 $|dg/dz| = x/2m$，我们得到

$$p(z \mid x) = \frac{1}{2^m \Gamma(m)} z^{m-1} e^{-z/2}.$$

与公式 (2.38) 比较表明，$Z$，从而随机变量 $2G_1m/x_1$ 和 $2G_2m/x_2$，服从自由度为 $2m$ 的卡方分布。在原假设下，我们有 $x_1 = x_2$，因此检验统计量 $G_1/G_2$ 是两个卡方分布随机变量的比值。因此，我们的检验统计量服从自由度为 $2m$ 和 $2m$ 的 $F$ 分布；参见公式 (2.83)。因此，$F$ 分布的百分位数可用于设置任何所需显著性水平的变化/无变化决策阈值。图 9.15 显示了一个具体示例，涉及从 Google Earth Engine 下载的连续两次 5 视 Sentinel S1 影像获取。

#### 9.4.1.2 多时相数据

假设我们有一系列 $k$ 幅 SAR 标量强度影像，并且想知道变化发生的位置和时间。第一反应可能是简单地将我们上面开发的双时相方法应用于 $k-1$ 个时间间隔中的每一个。这种方法的问题在于假阳性的速率。如果双时相检验在统计上是独立的，那么在长度为 $k$ 的序列中不出现假阳性的概率是每个 $k-1$ 个间隔中都不出现的概率的乘积，即 $(1-\alpha)^{k-1}$，而总体第一类错误概率 $\alpha_T$ 是其补数：

$$\alpha_T = 1 - (1-\alpha)^{k-1}.$$

例如，对于 $k = 26$，即使 $\alpha = 0.01$ 的值很小，这也会导致非常高的假阳性率 $22.2\%$。实际上情况更糟一些。双时相检验显然不是独立的，因为连续的检验共享一幅影像。在这种情况下，我们最多只能说

$$\alpha_T \leq (k-1)\alpha,$$

或者对于 $k = 26$ 和 $\alpha = 0.01$，$\alpha_T \leq 25\%$。如果我们希望整个序列的假阳性率最多为，比如 $1\%$，那么每个双时相检验必须具有显著性水平 $\alpha = 0.0004$，并且相应地具有较大的假阴性率 $\beta$。换句话说，许多显著的变化可能会被遗漏。

为了避免这种情况，我们将按如下方式处理：考虑有 $k$ 个观测值 $g_i$，$i = 1 \dots k$ 的情况，每个观测值由其均值参数化$x_i$，我们希望检验序列前 $j$ 个观测值无变化的原假设：

$H_{0j}: x_1 = x_2 = \dots = x_j = x$

备择假设为

$H_{1j}: x_1 = x_2 = \dots = x_{j-1} = x, \quad x_j \neq x,$

即第一次变化发生在第 $(j-1)$ 次观测之后。那么，在 $H_{0j}$ 下的似然函数为

$L_0 = \frac{1}{(x/m)^{mj}\Gamma(m)^j} \left( \prod_{i=1}^j g_i^{m-1} \right) \exp\left( -(m/x) \sum_{i=1}^j g_i \right), \quad (9.32)$

其中 $x$ 的最大似然估计为（参见练习 5(b)）

$\hat{x} = \frac{1}{j} \sum_{i=1}^j g_i.$

对于备择假设 $H_{1j}$，

$L_1 = \frac{1}{\prod_{i=1}^{j-1} (x_i/m)^m (x_j/m)^m \Gamma(m)^j} \left( \prod_{i=1}^j g_i^{m-1} \right) \exp\left( -m \sum_{i=1}^j (g_i/x_i) \right), \quad (9.33)$

其最大似然估计量为

$\hat{x}_i = \frac{1}{j-1} \sum_{i=1}^{j-1} g_i, \quad i=1\dots j-1, \quad \hat{x}_j = g_j.$

因此，似然比检验为（指数项完全抵消；参见练习 6）

$\frac{\hat{L}_0}{\hat{L}_1} = \frac{(g_1 + \dots + g_{j-1})^{m(j-1)} (g_j/m)^m (m(j-1))^{-m(j-1)}}{(g_1 + \dots + g_j)(jm)^{-mj}} = \frac{j^m}{(j-1)^{(j-1)m}} \frac{(g_1 + \dots + g_{j-1})^{m(j-1)} g_j^m}{(g_1 + \dots + g_j)^{mj}}.$

据此，我们定义以下检验统计量：

$R_j = \frac{j^{jm}}{(j-1)^{m(j-1)}} \frac{(G_1 + \dots + G_{j-1})^{m(j-1)} G_j^m}{(G_1 + \dots + G_j)^{mj}}, \quad j=2\dots k. \quad (9.34)$

如果我们希望检验原假设或无变化假设

$H_0: x_1 = x_2 = \dots = x_k$

对抗*所有*备择假设，即发生了一次或多次变化，那么似然比检验统计量为

$$Q_k = k^{mk} \frac{\prod_{i=1}^k G_i^m}{(\sum_{j=1}^k G_j)^{km}},$$

这被称为*综合检验*。请读者在练习 7 中证明这一点，并进一步证明

$$Q_k = \prod_{j=2}^k R_j.$$

我们对 $k$ 个观测值的时间序列的序贯变化分析策略将是：首先检验 $Q_k$，如果原假设未被拒绝，则停止。在备择假设下，即至少发生了一次变化，我们接着检验 $R_2$，即检验 $x_1 = x_2$ 对抗 $x_1 \neq x_2$。如果原假设 $H_{02}$ 未被拒绝，则我们继续使用统计量 $R_3$ 检验 $x_1 = x_2 = x_3$ 对抗 $x_1 = x_2 \neq x_3$，依此类推。如果某个原假设被拒绝，我们记录下变化发生的区间，并从那里重新开始该过程。这被称为*序贯综合检验程序*。

注意，检验统计量 $R_j$ 在连续的原假设下是相互独立的。这可以通过将公式 (9.34) 写成以下形式看出：

$$R_j = \frac{j^m}{(j-1)^{m(j-1)}} U_j^{m(j-1)} (1 - U_j)^m, \quad j = 2 \dots k,$$

其中

$$U_j = S_{j-1}/S_j, \quad \text{其中 } S_j = G_1 + \dots + G_j.$$

根据定理 2.7，随机变量 $S_j$ 和 $U_j$ 是独立的。因此，$U_j$ 与 $S_j + G_{j+1}$ 独立，从而 $U_j$ 与 $U_{j+1} = S_j/S_{j+1}$ 也独立。由此可知，$R_j$ 和 $R_{j+1}$ 确实是独立的，并且公式 (9.36) 中的 $Q_k$ 可以分解为独立检验统计量的乘积。

每个时间点的决策可以像第 9.4.1.1 节中的双时相情况一样，表述为对一个服从 $F$ 分布的随机变量进行双侧检验；参见 Conradsen 等人 (2016)。然而，我们将直接进入更一般的多变量情况。

### 9.4.2 极化图像：复 Wishart 分布

在多变量情况下，我们处理的是像公式 (9.26) 那样的复向量观测值，我们用一个服从复 Wishart 分布的随机矩阵 $\mathbf{X}$ 来表示 $m$ 视平均极化图像中的一个观测值，其实现值为

$$\boldsymbol{x} = \sum_{\nu=1}^m \boldsymbol{s}(\nu)\boldsymbol{s}(\nu)^\dagger = m\bar{\boldsymbol{c}},$$

其中 $\bar{c}$ 由公式 (5.30) 的最后一个等式给出。在极化矩阵图像中，矩阵 $\bar{c}$ 的分量构成了图像像素波段。*

#### 9.4.2.1 双时相数据

我们需要以下结果 (Goodman, 1963)：如果

$$X = \sum_{\nu=1}^{m} Z(\nu)Z(\nu)^{\dagger}, \quad Z(\nu) \sim \mathcal{N}_{\mathbb{C}}(\mathbf{0}, \Sigma), \quad \nu = 1 \dots m,$$

服从协方差矩阵为 $\Sigma$、自由度为 $m$ 的复 Wishart 分布，那么 $\Sigma$ 的最大似然估计为

$$\hat{\Sigma} = \frac{1}{m} \sum_{\nu=1}^{m} z(\nu)z(\nu)^{\dagger} = \frac{1}{m} \boldsymbol{x}. \qquad (9.37)$$

这与实随机向量的情况非常相似；例如，参见公式 (2.75)。我们得出结论 $\bar{c} = \hat{\Sigma}$，即 $\bar{c}$ 是参数 $\Sigma$ 的最大似然估计。

$N \times N$ 随机矩阵 $X$ 的密度函数是定理 2.11、公式 (2.62) 给出的复 Wishart 分布。为了简化符号，让我们定义

$$\Gamma_N(m) = \pi^{N(N-1)/2} \prod_{i=1}^{N} \Gamma(m + 1 - i).$$

那么，对于两个 $m$ 视全极化协方差图像 $X_1$ 和 $X_2$，其多变量密度为

$$p(\boldsymbol{x}_1 \mid m, \Sigma_1) = \frac{|\boldsymbol{x}_1|^{m-N} \exp(-\text{tr}(\Sigma_1^{-1}\boldsymbol{x}_1))}{|\Sigma_1|^m \Gamma_N(m)}$$
$$p(\boldsymbol{x}_2 \mid m, \Sigma_2) = \frac{|\boldsymbol{x}_2|^{m-N} \exp(-\text{tr}(\Sigma_2^{-1}\boldsymbol{x}_2))}{|\Sigma_2|^m \Gamma_N(m)}.$$

我们现在定义原假设（或无变化）简单假设

$$H_0: \quad \Sigma_1 = \Sigma_2 = \Sigma,$$

对抗备择复合假设

$$H_1: \quad \Sigma_1 \neq \Sigma_2.$$

*注意，$\boldsymbol{x}$ 现在是一个观测值，而不是一个参数。

在 $H_0$ 下，$\Sigma$ 的似然函数为

$$L_0(\Sigma) = p(\boldsymbol{x}_1 \mid m, \Sigma)p(\boldsymbol{x}_2 \mid m, \Sigma) = \frac{|\boldsymbol{x}_1|^{m-N}|\boldsymbol{x}_2|^{m-N} \exp(-\operatorname{tr}(\Sigma^{-1}(\boldsymbol{x}_1 + \boldsymbol{x}_2)))}{|\Sigma|^{2m}\Gamma_N(m)^2}.$$

根据定理 2.12，$\boldsymbol{X}_1 + \boldsymbol{X}_2$ 服从自由度为 $2m$ 的复 Wishart 分布，因此，根据公式 (9.37)，$\Sigma$ 的最大似然估计为

$$\hat{\Sigma} = \frac{1}{2m}(\boldsymbol{x}_1 + \boldsymbol{x}_2).$$

因此，原假设下的最大似然为

$$L_0(\hat{\Sigma}) = \frac{|\boldsymbol{x}_1|^{m-N}|\boldsymbol{x}_2|^{m-N} \exp(-2m \cdot \operatorname{tr}(\boldsymbol{I}))}{\left(\frac{1}{2m}\right)^{N \cdot 2m} |\boldsymbol{x}_1 + \boldsymbol{x}_2|^{2m}\Gamma_N(m)^2},$$

其中 $\boldsymbol{I}$ 是 $N \times N$ 单位矩阵，且 $\operatorname{tr}(\boldsymbol{I}) = N$。（注意，对于常数 $a$ 和 $N \times N$ 矩阵 $\boldsymbol{x}$，有 $|a\boldsymbol{x}| = a^N|\boldsymbol{x}|$。）在 $H_1$ 下，我们类似地得到 $\Sigma_1$ 和 $\Sigma_2$ 的最大似然为

$$L_1(\hat{\Sigma}_1, \hat{\Sigma}_2) = \frac{|\boldsymbol{x}_1|^{m-N}|\boldsymbol{x}_2|^{m-N} \exp(-2m \cdot \operatorname{tr}(\boldsymbol{I}))}{\left(\frac{1}{m}\right)^{Nm} \left(\frac{1}{m}\right)^{Nm} |\boldsymbol{x}_1|^m|\boldsymbol{x}_2|^m\Gamma_N(m)^2}. \quad (9.38)$$

那么，再次根据公式 (2.77)，似然比检验的临界域为

$$Q = \frac{L_0(\Sigma)}{L_1(\hat{\Sigma}_1, \hat{\Sigma}_2)} = 2^{2Nm} \frac{|\boldsymbol{x}_1|^m|\boldsymbol{x}_2|^m}{|\boldsymbol{x}_1 + \boldsymbol{x}_2|^{2m}} \leq t. \quad (9.39)$$

对于大量的视数 $m$，我们可以应用定理 2.15 得到检验统计量的以下渐近分布：当 $m \to \infty$ 时，量

$$-2 \log Q = -2m(2N \log 2 + \log |\boldsymbol{x}_1| + \log |\boldsymbol{x}_2| - 2 \log |\boldsymbol{x}_1 + \boldsymbol{x}_2|)$$

是一个自由度为 $N^2$ 的卡方随机变量的实现值：

$$\operatorname{Pr}(-2 \log Q \leq z) \simeq P_{\chi^2; N^2}(z). \quad (9.40)$$

这源于以下事实：指定一个 $N \times N$ 复协方差矩阵所需的参数数量是 $N^2$：$N$ 个实对角元素和 $N(N - 1)$ 个对角线上方的复元素。* 因此，在定理 2.15 的符号中，$(\Sigma_1, \Sigma_2)$ 的参数空间 $\omega$ 的维数为 $q = 2N^2$，而简单原假设的子空间 $\omega_0$ 的维数为 $r = N^2$，所以 $q - r = N^2$。

*对角线下方的元素是它们的复共轭。

#### 9.4.2.2 多时相数据

极化SAR图像时间序列的情况与标量观测完全类似。假设如前所述，序列中所有 $k$ 幅图像的视数 $m$ 相同，则 $(N \times N)$ 维观测 $\boldsymbol{x} = m\bar{\boldsymbol{c}}$ 的复Wishart分布完全由参数 $\boldsymbol{\Sigma}_i, i = 1 \dots k$ 决定，而检验统计量

$$H_{0j}: \boldsymbol{\Sigma}_1 = \boldsymbol{\Sigma}_2 = \dots = \boldsymbol{\Sigma}_j = \boldsymbol{\Sigma}$$

相对于

$$H_{1j}: \boldsymbol{\Sigma}_1 = \boldsymbol{\Sigma}_2 = \dots = \boldsymbol{\Sigma}_{j-1} \neq \boldsymbol{\Sigma}_j$$

由下式给出

$$R_j = \frac{j^{jmN}}{(j-1)^{(j-1)mN}} \frac{|\boldsymbol{X}_1 + \dots + \boldsymbol{X}_{j-1}|^{m(j-1)}|\boldsymbol{X}_j|^m}{|\boldsymbol{X}_1 + \dots + \boldsymbol{X}_j|^{jm}}. \tag{9.41}$$

取公式 (9.41) 中 $R_j$ 的负二倍对数，我们得到

$$Z_j = -2 \log R_j = m\left(N(j \log j - (j-1) \log(j-1)) + (j-1) \log \left|\sum_{i=1}^{j-1} \boldsymbol{X}_i\right| + \log |\boldsymbol{X}_j| - j \log \left|\sum_{i=1}^{j} \boldsymbol{X}_i\right|\right). \tag{9.42}$$

对于全极化（$N = 3$）和双极化（$N = 2$）矩阵，$(\boldsymbol{\Sigma}, \boldsymbol{\Sigma}_j)$ 的参数空间 $\omega$ 的维数为 $q = 2 \times N^2$，而零假设下 $\boldsymbol{\Sigma}$ 的子空间 $\omega_0$ 的维数为 $r = N^2$，因此与双时相情况一样，$q - r = N^2$。于是，根据定理 2.15，$Z_j$ 的近似分布函数是自由度为 $N^2$ 的卡方分布

$$\Pr(-2 \log R_j \leq z) \simeq P_{\chi^2; N^2}(z) \tag{9.43}$$

对于 $Z_j$ 的一个观测值 $z_j$，其 $P$ 值近似为

$$1 - P_{\chi^2; N^2}(z_j).$$

在实践中，对于典型的视平均极化SAR图像，$m$ 可能相当小。Conradsen 等人 (2016) 基于大样本分布理论 (Box, 1949) 给出了检验统计量分布的一个更好（也更复杂）的近似。对于有限的 $m$ 和 $N \times N$ 协方差矩阵：

$$\Pr(-2\rho_j \log R_j \leq z) \simeq P_{\chi^2; N^2}(z) + \omega_{2j} \left[P_{\chi^2; N^2+4}(z) - P_{\chi^2; N^2}(z)\right], \tag{9.44}$$

其中

$$\rho_j = 1 - \frac{2N^2 - 1}{6Nm} \cdot \left(1 + \frac{1}{j(j-1)}\right)$$

$$\omega_{2j} = -\frac{N^2}{4} \cdot \left(1 - \frac{1}{\rho_j}\right)^2 + \frac{N^2(N^2 - 1)}{24m^2\rho_j^2} \cdot \left(1 + \frac{2j - 1}{j^2(j - 1)^2}\right).$$

相应的 $P$ 值为

$$\mathcal{P}_j = 1 - \Pr(-2\rho_j \log R_j \leq z). \tag{9.45}$$

当 $m \to \infty$ 时，量 $\rho_j \to 1$ 且 $\omega_{2j} \to 0$，因此对于大的 $m$，公式 (9.44) 收敛于公式 (9.43)。

如前所述，在零假设下 $R_j$ 是独立的，并且

$$\prod_{j=2}^k R_j = Q_k = k^{kmN} \frac{\prod_{i=1}^k |\mathbf{X}_i|^m}{|\sum_{i=1}^k \mathbf{X}_i|^{km}}, \tag{9.46}$$

其中 $Q_k$ 是检验 $\mathbf{\Sigma}_1 = \mathbf{\Sigma}_2 = \dots = \mathbf{\Sigma}_k$ 相对于所有备择假设的总体检验统计量。对于双极化或全极化图像的 $k$ 个观测值的时间序列，其顺序变化分析策略与标量情况相同：首先使用类似于公式 (9.44) 的近似分布检验公式 (9.46) 给出的统计量 $Q_k$，即

$$\Pr(-2\rho \log Q_k \leq z) \simeq P_{\chi^2; (k-1)N^2}(z) + \omega_2 \left[P_{\chi^2; (k-1)N^2+4}(z) - P_{\chi^2; (k-1)N^2}(z)\right] \tag{9.47}$$

其中

$$\rho = 1 - \frac{2N^2 - 1}{6N(k - 1)} \cdot \left(\frac{k}{m} - \frac{1}{mk}\right)$$

$$\omega_2 = -\frac{N^2(k - 1)}{4} \cdot \left(1 - \frac{1}{\rho}\right)^2 + \frac{N^2(N^2 - 1)}{24m^2\rho^2} \cdot \left(k - \frac{1}{k^2}\right)$$

其 $P$ 值为

$$\mathcal{P}_k = 1 - \Pr(-2\rho \log Q_k \leq z). \tag{9.48}$$

如果未拒绝零假设，则停止。在备择假设下，检验 $R_2$（公式 (9.41) 中 $j = 2$），即 $\mathbf{\Sigma}_1 = \mathbf{\Sigma}_2$ 相对于 $\mathbf{\Sigma}_1 \neq \mathbf{\Sigma}_2$。如果未拒绝零假设 $H_{02}$，则继续使用统计量 $R_3$ 检验 $\mathbf{\Sigma}_1 = \mathbf{\Sigma}_2 = \mathbf{\Sigma}_3$ 相对于 $\mathbf{\Sigma}_1 = \mathbf{\Sigma}_2 \neq \mathbf{\Sigma}_3$，依此类推。当拒绝某个零假设时，记录变化发生的时间区间，并从该点重新开始该过程。

最后，请注意，第 9.4.1 小节的所有结果都是此处描述的多变量情况的特例，可以通过设置 $N \to 1$、$\mathbf{\Sigma}_i \to x_i$、$|\mathbf{X}_i| \to G_i$ 和 $\mathbf{x}_i \to g_i$ 来恢复。

#### 9.4.2.3 洛厄尔序

现在我们有了一种方法来确定极化雷达时间序列中显著变化发生的位置和时间，但变化的方向呢？例如，反射率突然、显著且空间一致的降低可能预示着大范围的洪水，或者可能是森林砍伐。事实证明，对于极化矩阵的观测，方向的概念是模糊的。考虑最简单的情况，即仅测量 $m$-视双极化矩阵的对角元素，例如

$$\boldsymbol{x} = m\bar{\boldsymbol{c}} = m \begin{pmatrix} \langle |s_{vv}|^2 \rangle & 0 \\ 0 & \langle |s_{vh}|^2 \rangle \end{pmatrix}.$$

一个分量可能减少，而另一个分量可能增加。由于任何连续观测的差值 $\boldsymbol{x}_i - \boldsymbol{x}_{i-1}$ 同样是对角矩阵，其对角元素也是其特征值。如果差值是正定的（两个特征值均为正），则两个分量都增加了；如果是负定的，则两个分量都减少了。因此，我们可以将正定性或负定性与变化方向联系起来，但不得不将不定差矩阵留为未定义。这种变化的*偏序*特征被称为*洛厄尔序*，Nielsen 等人 (2020) 建议将其应用于一般的双极化和全极化矩阵时间序列：对于复对称（厄米）观测矩阵 $\boldsymbol{x}_i$，差值 $\boldsymbol{x}_i - \boldsymbol{x}_{i-1}$ 的特征值部分表征了变化的方向，因此，在时间 $i$ 发生显著变化的情况下，我们确定连续协方差矩阵像素之间差值的正定性或负定性（或不定性）。此外，我们可以不减去前一幅图像的值 $\boldsymbol{x}_{i-1}$，而是减去所有尚未发出新变化信号的先前值的平均值。这可以方便地使用[第 2 章](#)中的临时均值算法递归地完成。

#### 9.4.2.4 改进的时域斑点滤波器

上述洛厄尔序确定所需的运行平均图像实际上是对序列中最后一幅图像的*自适应时域斑点滤波器* (ATSF) (Canty et al., 2020)。在所有双时相变化被表征之后，整个序列中未表现出显著变化的像素已被最大程度地平均，而变化的像素则在最近一次变化之后的时期内进行了平均。为了减少最近变化区域的斑点，所有贡献像素数低于某个阈值的平均值都可以替换为空间滤波器的输出，例如[第 5 章](#)中描述的那些滤波器，应用于原始图像。一个取自 Canty 等人 (2020) 的例子如[图 9.16](#)所示。注意，滤波图像中移动的挖掘机/回填机与原始未滤波图像中的位置相同。

### 9.4.3 Python 软件

[附录 C](#) 中记录的 Python 脚本 `sar_seq0.py` 实现了上述针对标量强度和极化矩阵图像的顺序总体变化检测过程。在实践中，方便的做法是

## 利用极化SAR影像进行变化检测

![](img/906c77cfcabe075f5091d91461511e4a_453_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_453_1.png)

**图 9.16**
左图：2018年9月27日获取的德国于利希附近汉巴赫露天煤矿的极化Sentinel-1 SAR影像的RGB合成图（$R = |S_{vv}|^2, G = |S_{vv}|^2, B = |S_{vh}|^2$）。矿坑中的明亮特征是大型移动挖掘机和回填机。右图：由截至9月27日影像的29幅影像时间序列确定的自适应时域散斑滤波器（ATSF）。

预先计算所有可能的检验，对于$k$次观测，即

$R_j^\ell, \quad \ell = 1 \dots k - 1, \quad j = \ell + 1 \dots k,$

其中$\ell$索引每个子序列的第一幅影像，然后根据它们的乘积确定$Q_k$。$P$值存储在一个$(k, k, n)$数组中，其中$n$是像素数。该数组保存在内存映射文件中以节省内存。然后，在第二次遍历数组时，记录给定显著性水平下的变化：检验$Q_k$，如果原假设被拒绝，则检验$R_2$，即检验$\Sigma_1 = \Sigma_2$ 对立假设 $\Sigma_1 \neq \Sigma_2$。如果原假设$H_{02}$未被拒绝，则计算继续使用统计量$R_3$检验$\Sigma_1 = \Sigma_2 = \Sigma_3$ 对立假设 $\Sigma_1 = \Sigma_2 \neq \Sigma_3$，依此类推。每当原假设被拒绝时，就记录下变化发生的时间间隔，并从那里重新开始程序。通过这种方式，脚本跟踪每个图像像素何时以及发生了多少次变化。结果以字节格式保存在五个图像文件中：

- cmap.tif：最近一次变化的时间段（1个波段）
- smap.tif：第一次变化的时间段（1个波段）
- fmap.tif：变化的总次数（或频率）（1个波段）
- bmap.tif：每个间隔中变化的Loewner序（$k - 1$个波段）
- atsf.tif：ATSF图像（1、2、3、4或9个波段）

第一次遍历，即$P$值的计算，可以选择在多个CPU内核可用时在两个或多个IPython引擎上并行运行；参见附录C。第二次遍历$P$值数组的代码如清单9.3所示。注意，在第17-18行，对公式(9.47)的$P$值进行的Omnibus检验总是确定是否索引了顺序变化。

Loewner序是在对$P$值的最后一次遍历中确定的：对于给定像素，使用临时均值法（第2.3.2节）累积直到显著变化时间点之前（不包括该点）的无变化观测的平均协方差矩阵。从紧随信号变化之后的协方差矩阵中减去这个平均值，并确定差值的正/负定性（或不定性）。应用了一种涉及矩阵主元（Nielsen, 2020）的特别高效的方法，避免了在满秩（$2 \times 2$）和（$3 \times 3$）协方差矩阵的情况下确定复矩阵差的特征值。

bash脚本`run_sar_seq.sh`可用于创建输入文件名列表并将其提交给`sar_seq.py`。这里，例如，我们在包含8幅Sentinel-1双极化影像的目录上运行程序，这些影像获取自法国南部的卡马格（Muro et al., 2016）；参见图9.17。该

**清单 9.3：** 从$P$值数组确定变化图（摘自Python脚本`sar_seqQ.py`）。

```python
def change_maps(pvarray, significance):
    import numpy as np
    k = pvarray.shape[0]
    n = pvarray.shape[2]
    # map of most recent change occurrences
    cmap = np.zeros(n, dtype=np.byte)
    # map of first change occurrence
    smap = np.zeros(n, dtype=np.byte)
    # change frequency map
    fmap = np.zeros(n, dtype=np.byte)
    # bitemporal change maps
    bmap = np.zeros((n, k-1), dtype=np.byte)
    for ell in range(k-1):
        pvQ = pvarray[ell, k-1, :]
        for j in range(ell, k-1):
            pv = pvarray[ell, j, :]
            idx = np.where((pv<=significance) &
                           (pvQ<=significance) & (cmap==ell))
            fmap[idx] += 1
            cmap[idx] = j+1
            bmap[idx, j] = 1
            if ell==0:
                smap[idx] = j+1
    return (cmap, smap, fmap, bmap)
```

S1A_IW_SLC__1SDV_20141108T054351_2014 ... : logarithmic: (4, 1, 1): [600, 200, 400, 400]

![](img/906c77cfcabe075f5091d91461511e4a_455_0.png)

**图 9.17**
2014年11月8日获取的卡马格地区Sentinel-1影像的波段（$|s_{vh}|^2$, $|s_{vv}|^2$, $|s_{vv}|^2$）RGB合成图。

ENL为12，显著性水平设置为0.01%：

```
# start parallel engines in background
!ipcluster start -n 4 --daemonize

!scripts/run_sar_seqQ.sh S1A imagery/ 12 0.0001

========================================
        Multi-temporal SAR Change Detection
========================================
Sat Sep 14 15:07:12 2024
First (reference) filename:  imagery/S1A ... .tif
```

sarseqQ_cmap.tif: linear: [1, 1, 1]: [600, 200, 400, 400]

![](img/906c77cfcabe075f5091d91461511e4a_456_0.png)

**图 9.18**
针对图9.17影像，由2014年11月至2015年10月间获取的8幅Sentinel-1双极化影像序列得到的变化图。最近一次变化的时间用颜色编码，黑色：无变化，棕色：间隔7中的最后一次变化。

```
number of images: 8
equivalent number of looks: 12.000000
significance level: 0.000100
Dual polarizaton
pre-calculating Rj and p-values ...
attempting parallel calculation ...
available engines [0, 1, 2, 3]
ell =  1 2 3 4 5 6 7
elapsed time for p-value calculation: 7.820582389831543
last change map written to: .../imagery/sarseqQ_cmap.tif
frequency map written to: .../imagery/sarseqQ_fmap.tif
bi-temporal map written to: .../imagery/sarseqQ_bmap.tif
```

![](img/906c77cfcabe075f5091d91461511e4a_457_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_457_1.png)

**图 9.19**
左图：2009年5月至2010年10月间在德国波恩西南地区获取的12幅RADARSAT-2全极化影像时间序列中的变化次数（或频率）。右图：序列中第一幅影像的Pauli分解显示：$R = |s_{hh} - s_{vv}|^2$, $G = |s_{hv}|^2$, $B = |s_{hh} + s_{vv}|^2$。针叶林区域呈绿色且无变化。变化次数用颜色编码，黑色：无变化，棕色：11次变化。

```
first change map written to: .../imagery/sarseqQ_smap.tif
atsf written to: .../imagery/sarseqQ_atsf.tif
```

最近一次变化时间的彩色编码图如图9.18所示。另一个例子见**图9.19**，针对全极化RADARSAT-2影像的时间序列；另见配套的Jupyter笔记本。这次左侧的变化图显示了整个时间段内变化的频率（总次数）。中心附近的“热点”（颜色编码与**图9.18**相同）对应于一个被淹没的砂石采掘场中疏浚臂的持续移动。其他变化是由于农业活动；森林区域未显示显著变化。

### 9.4.4 基于Google Earth Engine的SAR变化检测

GEE平台为时间序列分析提供了一个便捷、免费且近乎实时的顺序SAR数据源。它在欧洲航天局发布Sentinel-1a和Sentinel-1b SAR影像后立即进行归档。*如**第1章**所述，双极化Sentinel-1传感器仅以一种极化方式发射，以两种极化方式接收，因此仅测量$s_{vv}$和$s_{vh}$波段，或$s_{hh}$和$s_{hv}$波段。特别是，我们在此使用的GEE归档数据是以干涉宽幅（IW）模式获取并处理为地面距离检测（GRD）产品的。空间分辨率（距离向×方位向）为20米×22米，像素间距为10米。IW数据是多视处理的，视数$m$为5×1，等效视数为4.4。归档中仅提供强度数据，因此极化协方差矩阵表示为对角矩阵。此外，对于陆地表面获取，通常使用垂直发射模式。因此，视平均极化矩阵的形式为

$$\bar{\mathbf{c}} = \begin{pmatrix} \langle |s_{vv}|^2 \rangle & 0 \\ 0 & \langle |s_{vh}|^2 \rangle \end{pmatrix}.$$

矩阵$m\bar{\mathbf{c}}$不服从复Wishart分布，但可以证明，上面讨论的检验统计量$Q_k$和$R_j$仍然近似有效。例如，在双时相情况下，我们有观测值

$$\mathbf{g} = \begin{pmatrix} g_1 & 0 \\ 0 & g_2 \end{pmatrix}, \quad \mathbf{h} = \begin{pmatrix} h_1 & 0 \\ 0 & h_2 \end{pmatrix}$$

其中$g_1, g_2, h_1, h_2$服从伽马分布，具有相同的$m$和均值$x_1, x_2, y_1$和$y_2$。假设$g_1$和$g_2$独立，$h_1$和$h_2$独立，*在原假设$x_1 = y_1 = x$和$x_2 = y_2 = y$下，似然函数为

$$L_0(x, y) = p(g_1 \mid x)p(g_2 \mid y)p(h_1 \mid x)p(h_2 \mid y)$$
$$= \frac{m^{4m}}{(x)^{2m}(y)^{2m}\Gamma(m)^4} g_1^{m-1}h_1^{m-1} g_2^{m-1}h_2^{m-1} e^{-(g_1+h_1)m/x-(g_2+h_2)m/y}.$$

最大似然估计为

$$\hat{x} = (g_1 + h_1)/2, \quad \hat{y} = (g_2 + h_2)/2$$

因此

$$\hat{L}_0(\hat{x}, \hat{y}) = \frac{2^{4m}m^{4m}}{(g_1 + h_1)^{2m}(g_2 + h_2)^{2m}\Gamma(m)^4} (g_1h_1g_2h_2)^{m-1}e^{-4m}.$$

备择假设的似然函数为

$$L_1(x_1, x_2, y_1, y_2) =$$
$$\frac{m^{4m}}{(x_1x_2y_1y_2)^m\Gamma(m)^4} \cdot (g_1g_2h_1h_2)^{m-1}e^{-m(g_1/x_1+g_2/x_2+h_1/y_1+h_2/y_2)}$$

> *有一些经验证据表明，这个假设不会严重影响GEE Sentinel-1数据假设检验的有效性。(Nielsen et al., 2017)研究了无变化区域中$-2\log R_j$值的直方图，发现与预期的卡方分布吻合良好。

*Sentinel-1b已不再运行，现正由Sentinel-1c取代，后者于2024年12月5日成功发射。

因此，令 $\hat{x}_1 = g_1$，$\hat{x}_2 = g_2$，$\hat{y}_1 = h_1$，$\hat{y}_2 = h_2$，则有

$$\hat{L}_1(\hat{x}_1, \hat{x}_2, \hat{y}_1, \hat{y}_2) = \frac{m^{4m}}{g_1 g_2 h_1 h_2} e^{-4m}.$$

似然比检验为

$$\frac{\hat{L}_0(\hat{x}, \hat{y})}{\hat{L}_1(\hat{x}_1, \hat{x}_2, \hat{y}_1, \hat{y}_2)} = 2^{4m} \frac{(g_1 g_2 h_1 h_2)^m}{(g_1 + h_1)^{2m} (g_2 + h_2)^{2m}} = 2^{4m} \frac{|\boldsymbol{g}|^m |\boldsymbol{h}|^m}{|\boldsymbol{g} + \boldsymbol{h}|^{2m}} < k.$$

这与公式 (9.39) 在 $N = 2$ 时的形式相同。由于（对角）协方差矩阵 $\boldsymbol{h}$ 和 $\boldsymbol{g}$ 仅有两个自由度，统计量 $-2 \log Q$ 近似服从分布

$$\Pr(-2 \log Q \leq z) \simeq P_{\chi^2; 2}(z). \qquad (9.49)$$

同样的论证也适用于多时相情况下的 $-2 \log R_j$，详见 Canty 等人 (2020)。

同样，对于相对较少的视数，该近似可能不够好。公式 (9.44) 至 (9.48) 的改进近似仅适用于完整的协方差矩阵。然而，Conradsen 等人 (2024) 将其推广到包含所有分块对角的情况，包括我们这里处理的简单 $2 \times 2$ 对角极化矩阵。他们得到了序贯检验的参数

$$\rho_j = 1 - \frac{1}{6m} \cdot \left(1 + \frac{1}{j(j-1)}\right)$$

$$\omega_{2j} = -\frac{1}{2} \cdot \left(1 - \frac{1}{\rho_j}\right)^2$$

以及总检验的参数

$$\rho = 1 - \frac{1}{6(k-1)} \cdot \left(\frac{k}{m} - \frac{1}{mk}\right)$$

$$\omega_2 = -\frac{(k-1)}{2} \cdot \left(1 - \frac{1}{\rho}\right)^2.$$

在本教材附带的软件中，序贯总变化检测算法是基于 GEE Python API 在模块 `auxil.eeseq.py` 中编程的，详见附录 C。此外，模块 `auxil.application` 提供了一个便捷的 Jupyter Notebook 小部件界面，大大简化了选择感兴趣地理区域和时间间隔的过程：

```python
import ee
ee.Initialize()
from auxil.application import run
run()
```

![](img/906c77cfcabe075f5091d91461511e4a_460_0.png)

## 图 9.20

用于在 GEE 上处理 Sentinel-1 时间序列的序贯总 SAR 变化检测算法的 Jupyter 小部件界面。

这将生成一个如图 9.20 所示的小部件单元格。

图 9.21 展示了利用图 9.20 的小部件界面计算得到的一系列 Sentinel-1 图像中变化检测的示例。变化图可以直接导出到用户的资产目录，然后在 GEE 代码编辑器中进一步处理（详见附录 C）。

作为另一个例子，图 9.22 上方显示了乌克兰马里乌波尔亚速钢铁厂在俄罗斯围困的 3 个月内累积的变化。红色像素表示反射的 VV 和 VH 极化通道均出现统计显著性增加（此处称为正定变化），青色像素（负定变化）对应 VV 和 VH 反射率的显著降低，黄色像素（不定）则表示一个通道增加而另一个通道减少。下方图像绘制了 2021 年 1 月至 2023 年 8 月期间，每个约两周时间间隔内发生变化的像素比例。围困的持续时间清晰可见。

极化 SAR 图像的变化检测

439

![](img/906c77cfcabe075f5091d91461511e4a_461_0.png)

## 图 9.21

法兰克福机场在 2023 年 1 月至 12 月间获取的 31 幅 Sentinel-1 图像序列的变化频率图（蓝色：变化少，黄色/红色：变化多）。“热点”出现在飞机停机位和登机口。变化频率低于 5 的区域被遮蔽。背景：Esri 全球影像。

同样由于俄罗斯入侵乌克兰，位于第聂伯河畔的扎波罗热核电站成为一场持续核安全危机的中心，乌克兰称其为俄罗斯的核恐怖主义行为。该电站是欧洲同类设施中最大的，其基础设施因炮击而遭到破坏，输电线路受损，乌克兰当局称这是历史上规模最大的此类事件。2023 年 6 月 6 日，卡霍夫卡水坝被破坏，导致该电站的主要水源——卡霍夫卡水库——在几天内水位过低而无法使用，见图 9.23。图 9.23 中的红色像素标志着与水库水消失相关的特征性正定变化。

更多示例以及关于在 GEE 平台上运行该算法的优缺点讨论，请参见 Canty 等人 (2019)。

![](img/906c77cfcabe075f5091d91461511e4a_462_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_462_1.png)

## 图 9.22

上方图像：乌克兰马里乌波尔亚速钢铁厂在俄罗斯围困的 3 个月内累积的变化。下方图像：2021 年 1 月至 2023 年 8 月期间，每个（约两周）时间间隔内发生变化的像素比例。

![](img/906c77cfcabe075f5091d91461511e4a_463_0.png)

## 图 9.23

在卡霍夫卡水坝上游约 150 公里处，卡霍夫卡水库的枯竭首先在 6 月 8 日至 6 月 20 日期间清晰地表现为正定（红色）变化，即水坝破坏两天后开始。注意，在此图像中，扎波罗热反应堆冷却池（靠近图像中心）未发生变化，第聂伯河仍有一条支流与之相连。

## 9.5 可见光/红外图像的辐射定标

从卫星图像确定地面反射率，除了其他因素外，还需要大气校正算法以及图像获取时的相关大气特性。对于许多历史卫星场景，此类数据不可用，即使是计划获取的图像也可能难以获得。当不需要绝对地表反射率时，基于图像本身固有辐射信息的相对定标是一种替代方案。

在进行相对辐射定标时，通常假设在两个不同时间从反射率恒定的区域记录的传感器处辐亮度之间的关系可以用线性函数近似。关键方面是确定合适的时不变特征作为定标的基础 (Schott et al., 1988; Yang and Lo, 2000; Du et al., 2002)。我们首先用红/近红外波段的散点图匹配简单技术来说明这一点。然后，我们将演示如何利用 MAD 变换的线性不变性，在整个可见光/红外光谱范围内执行全自动辐射定标。

### 9.5.1 散点图匹配

Maas 和 Rajan (2010) 描述了一种对多时相 LANDSAT TM 和 ETM+ 图像的红光 (RED) 和近红外 (NIR) 波段进行辐射定标的方法，该方法利用了 NIR 与 RED 散点图（分别为波段 4 和波段 3）的特征形状。从目标图像和参考图像的散点图中导出的所谓*裸土线* (BSL) 和*全冠层点* (FCP) 被用作不变特征，以重新缩放目标图像的 RED 和 NIR 波段，使其与参考图像匹配。该方法也适用于其他平台，例如，如图 9.24 所示，使用 ASTER VNIR 传感器的波段 2 和波段 3。图中的参考场景和目标场景是在不同年份（2001 年 7 月和 2005 年 9 月）获取的，并且传感器增益设置不同。

参考图 9.25，可以推导出以下线性变换，它将目标散点图中的点 $(x, y)$ 与其在参考散点图中的变换点 $(\tilde{x}, \tilde{y})$ 联系起来（练习 10）：

$$\tilde{x} = X_R + (x - X_T)\frac{L_R}{L_T}\frac{a_T}{a_R}$$
$$\tilde{y} = Y_R - (Y_T - y)\frac{L_R}{L_T}.$$
(9.50)

参考特征和目标特征可以通过构建 NIR/RED 强度比的直方图从散点图中提取，并使用第 1 百分位数作为裸土线，第 99.9 百分位数作为全冠层点；IDL 实现参见 Canty (2014)。

### 9.5.2 自动辐射定标

正如我们在第 9.3.4 节所看到的，MAD 变换对于所涉及图像的像素强度的任意线性变换是不变的。因此，如果将 MAD 用于变化检测应用，线性辐射定标的预处理是多余的。然而，图像的辐射定标对于许多其他应用非常重要，例如镶嵌、跟踪植被指数随时间的变化、比较监督和非监督土地覆盖分类等。此外，如果首选其他非不变的变化检测程序，通常必须先进行辐射定标。利用不变性，可以将 MAD 变换应用于未归一化的双时相图像以选择无变化像素，然后使用它们进行相对辐射定标。该过程简单、快速且完全自动化，与使用手动选择的时不变特征进行定标相比具有显著优势 (Canty et al., 2004; Schroeder et al., 2006; Canty and Nielsen, 2008)。另见 Philpot 和 Ansty (2013) 关于 MAD 算法检测到的不变特征的物理解释。

## 可见光/红外图像的辐射归一化

![](img/906c77cfcabe075f5091d91461511e4a_465_0.png)

![](img/906c77cfcabe075f5091d91461511e4a_465_1.png)

![](img/906c77cfcabe075f5091d91461511e4a_465_2.png)

![](img/906c77cfcabe075f5091d91461511e4a_465_3.png)

![](img/906c77cfcabe075f5091d91461511e4a_465_4.png)

![](img/906c77cfcabe075f5091d91461511e4a_465_5.png)

**图 9.24** 伊朗伊斯法罕附近区域两幅ASTER图像的散点图匹配。顶行：2001年7月参考图像的RGB合成图（波段2,3,2，采用0-255字节线性拉伸），以及显示完整植被点（十字）和裸土线的近红外与红光散点图。中行：2005年9月的目标图像。底行：归一化后的目标图像。

![](img/906c77cfcabe075f5091d91461511e4a_466_0.png)

**图 9.25** 散点图匹配原理。参考图像和目标图像的完整植被点坐标分别为$(X_R, Y_R)$和$(X_T, Y_T)$，裸土线的斜率和截距分别为$a_R, b_R$和$a_T, b_T$。

![](img/906c77cfcabe075f5091d91461511e4a_466_1.png)

**图 9.26** 伊朗伊斯法罕附近农业区的ASTER RGB合成图像（VNIR波段1,2和3）。左图获取于2001年4月9日，右图获取于2005年9月11日。数字值未进行任何图像增强处理。

用于自动辐射归一化的Python脚本`radcal.py`在附录C中有详细说明。该程序读取先前对需要归一化的图像重叠部分执行的iMAD变换的输出结果。然后，使用公式(9.19)和(9.20)选择具有高*P*值的像素，以确保尽可能少地混入变化观测值，通常≥0.95。通过在未变化位置将参考图像回归到目标图像，获得用于执行线性归一化的斜率和截距参数。在这种情况下，首选的回归方法是*正交线性回归*；参见附录A，因为所涉及的两个变量具有相似的不确定性。图9.26显示了在伊朗伊斯法罕附近同一区域获取的ASTER VNIR图像。2005年9月的图像（目标）需要归一化到2001年4月的场景（参考）。参考图像有大量云覆盖；然而，这在确定不变像素时不会起作用，因为iMAD迭代过程将完全消除云像素：

![](img/906c77cfcabe075f5091d91461511e4a_467_0.png)

**图 9.27** 脚本`radcal.py`的Jupyter notebook输出单元格。

![](img/906c77cfcabe075f5091d91461511e4a_467_1.png)

**图 9.28** 辐射归一化后的图9.26。

```
run scripts/iMad -p [1,2,3] imagery/AST_20010409 \
                            imagery/AST_20050911

----------------IRMAD ----------------
Mon Oct 15 14:05:08 2018
first scene:  imagery/AST_20010409
second scene: imagery/AST_20050911
rho: [0.99867231 0.98997623 0.90816593]
result written to: imagery/MAD(AST_20010409-AST_20050911)
elapsed time: 29.2923579216

run scripts/radcal -p [1,2,3] \
                    imagery/MAD(AST_20010409-AST_20050911)
Mon Oct 15 14:10:08 2018
reference: imagery/AST_20010409
target    : imagery/AST_20050911
P-value threshold: 0.95
no-change pixels for training: 301, for testing: 151
band    slope    intercept correlation P(t-test) P(F-test)
 1   1.362209  25.738943  0.996609   0.793053   0.454460
 2   1.361127  22.251960  0.996928   0.845095   0.476366
 3   1.240756   9.984808  0.996258   0.862584   0.443266
result written to: imagery/AST_20050911_norm
elapsed time: 0.485175132751
```

`radcal.py`脚本输出单元格中的回归线如图9.27所示，归一化后的图像如图9.28所示。为了评估归一化过程，程序保留了三分之一的未变化像素用于测试，本例中为151个。这些像素用于计算归一化前后的均值和方差，并执行统计假设检验，以检验参考图像和归一化目标图像中不变像素的均值和方差是否相等。这些检验在第2.5节中已讨论。从上述输出可以看出，用于检验均值相等的$t$检验和用于检验方差相等的$F$检验的$P$值表明，对于任何光谱波段，都不能拒绝相等性的假设。

更多示例以及关于使用MAD变换进行辐射归一化的交互式教程，请参见

https://developers.google.com/earth-engine/tutorials/community/imad-tutorial-pt3

## 9.6 练习

1.  证明MAD变换向量$\boldsymbol{b}$的公式(9.11)的有效性。

2.  要求典型变量的协方差为正，即
$$\boldsymbol{a}_i^\top \Sigma_{12} \boldsymbol{b}_i > 0, \quad i = 1 \dots N,$$
这并不能完全消除变换向量$\boldsymbol{a}_i$和$\boldsymbol{b}_i$符号的模糊性，因为如果我们同时反转它们的符号，该条件仍然满足。可以通过要求第一幅图像（此处用$\boldsymbol{G}$表示）与每个典型变量$U_j = \boldsymbol{a}_j^\top \boldsymbol{G}, j = 1 \dots N$的协方差之和为正来解决这种模糊性：
$$\sum_{\nu=1}^N \operatorname{corr}(G_i, U_j) > 0, \quad j = 1 \dots N. \tag{9.51}$$
此条件在Python脚本`imad.py`中实现。

(a) 证明协方差矩阵
$$C = \begin{pmatrix} \operatorname{corr}(G_1, U_1) & \operatorname{corr}(G_1, U_2) & \cdots & \operatorname{corr}(G_1, U_N) \\ \operatorname{corr}(G_2, U_1) & \operatorname{corr}(G_2, U_2) & \cdots & \operatorname{corr}(G_2, U_N) \\ \vdots & \vdots & \ddots & \vdots \\ \operatorname{corr}(G_N, U_1) & \operatorname{corr}(G_N, U_2) & \cdots & \operatorname{corr}(G_N, U_N) \end{pmatrix}$$
由下式给出
$$C = D \Sigma_{11} A,$$
其中$A = (\boldsymbol{a}_1, \boldsymbol{a}_2 \dots \boldsymbol{a}_N)$，$\Sigma_{11}$是$\boldsymbol{G}$的协方差矩阵，且
$$D = \begin{pmatrix} \frac{1}{\sqrt{\operatorname{var}(G_1)}} & 0 & \cdots & 0 \\ 0 & \frac{1}{\sqrt{\operatorname{var}(G_2)}} & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \frac{1}{\sqrt{\operatorname{var}(G_N)}} \end{pmatrix}.$$

(b) 令$s_j = \sum_i C_{ij}, j = 1 \dots N$为协方差矩阵的列和。证明通过将$A$替换为$AS$可以满足公式(9.51)，其中
$$S = \begin{pmatrix} \frac{s_1}{|s_1|} & 0 & \cdots & 0 \\ 0 & \frac{s_2}{|s_2|} & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \frac{s_N}{|s_N|} \end{pmatrix}.$$

3.  考虑以下实验：使用Python脚本iMad.py从两幅配准的多光谱图像生成MAD变量。然后对其中一幅图像执行主成分变换，并重复MAD变换。MAD变量会改变吗？为什么？

4.  以下代码通过将一幅图像的空间子集复制到另一幅图像并添加一些高斯噪声来模拟未变化像素。

```python
import numpy as np
from osgeo import gdal
from osgeo.gdalconst import GA_ReadOnly, GDT_Float32

im1 = 'imagery/AST_20010409'
im2 = 'imagery/AST_20050911'
im2_toy = 'imagery/AST_20050911_toy'
dim = 400
gdal.AllRegister()
inDataset1 = gdal.Open(im1,GA_ReadOnly)
inDataset2 = gdal.Open(im2,GA_ReadOnly)
cols = inDataset1.RasterXSize
rows = inDataset1.RasterYSize
bands = inDataset1.RasterCount
G1 = np.zeros((rows,cols,bands))
G2 = np.zeros((rows,cols,bands))
for k in range(bands):
    band = inDataset1.GetRasterBand(k+1)
    G1[:,:,k] = band.ReadAsArray(0,0,cols,rows)
    band = inDataset2.GetRasterBand(k+1)
    G2[:,:,k] = band.ReadAsArray(0,0,cols,rows)
G2[:dim,:dim,:] = G1[:dim,:dim,:] + \
                 0.1*np.random.randn(dim,dim,bands)
driver = inDataset1.GetDriver()
outDataset = driver \
    .Create(im2_toy,cols,rows,bands,GDT_Float32)
for k in range(bands):
    outBand = outDataset.GetRasterBand(k+1)
    outBand.WriteArray(G2[:,:,k],0,0)
    outBand.FlushCache()
```

理想情况下，迭代加权MAD方案应能明确无误地识别这些像素。使用iMad.py和radcal.py脚本，尝试不同的子集大小，看看在多大程度上是这种情况。

5.  (a) 证明似然函数，公式(9.29)和(9.30)，分别由$\hat{x} = (g_1 + g_2)/2$和$x_1 = g_1$, $x_2 = g_2$最大化。

(b) 证明$\hat{x} = (1/j)\sum_j g_j$最大化了由公式(9.32)给出的似然函数$L_0$。*提示：* 对$x$最大化$\ln(L_0)$。

6.  证明在 $x$ 和 $x_i$（$i = 1 \dots j$）的最大似然估计下，方程 (9.32) 和 (9.33) 中的指数项是相同的。

7.  (a) 推导针对无变化假设的所有备择假设的综合检验统计量，即方程 (9.35)。*提示：* 在备择假设下，$k$ 个独立伽马分布观测值的似然函数为

$$L_1(x_1 \dots x_k) = \prod_{i=1}^k p(g_i \mid x_i) = \frac{(\prod g_i)^{m-1} e^{-\sum g_i m/x_i}}{(\prod x_i/m)^m \Gamma(m)^k}.$$

利用最大似然估计 $\hat{x}_i = g_i$（$i = 1 \dots k$），写出最大似然 $L_1(\hat{x}_1 \dots \hat{x}_k)$ 的表达式。在原假设 $H_0$ 下，当 $x_1 = \dots = x_k = x$ 时，似然函数为

$$L_0(x) = \frac{(\prod g_i)^{m-1} e^{-(m/x) \sum g_i}}{(x/m)^{km} \Gamma(m)^k}.$$

现在，通过设定 $\hat{x} = (1/k) \sum g_i$ 来确定原假设下的最大似然。最后，通过 $L_1(\hat{x}_1 \dots \hat{x}_k)/L_0(\hat{x})$ 确认似然比统计量方程 (9.35)。

(b) 证明该检验统计量可以表示为方程 (9.35) 给出的 $R_j$ 统计量的乘积。*提示：* 你可以通过归纳法证明这一点，注意到 $R_2 = Q_2$，并且通过直接计算可得 $R_2 R_3 = Q_2 R_3 = Q_3$。然后证明 $Q_{j-1} R_j = Q_j$。

8.  写出双极化情况下的临界区域方程 (9.39)。该检验统计量的渐近分布是什么？

9.  综合变化检测算法可以通过将图像与其自身向右和向下平移一行一列的副本进行比较，然后计算变化图，从而用作简单的 SAR 图像边缘检测器。修改 Python 脚本 `sar_seq.py` 以实现边缘检测。

10. 根据图 9.25 的几何关系推导方程 (9.50)。

![](img/906c77cfcabe075f5091d91461511e4a_472_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## A

## 数学工具

## A.1 Cholesky 分解

Cholesky 分解在本书的一些程序中用于解决与最大自相关因子 (MAF) 和最大噪声分数 (MNF) 变换以及典型相关分析相关的广义特征值问题。我们在下文中简要说明其合理性。

**定理 A.1**
如果 $p \times p$ 矩阵 $\boldsymbol{A}$ 是对称正定的，并且 $p \times q$ 矩阵 $\boldsymbol{B}$（其中 $q \le p$）的秩为 $q$，那么 $\boldsymbol{B}^\top \boldsymbol{A} \boldsymbol{B}$ 是正定且对称的。

**证明。** 选择任意非零 $q$ 维向量 $\boldsymbol{y} \neq \boldsymbol{0}$，并令 $\boldsymbol{x} = \boldsymbol{B} \boldsymbol{y}$。我们可以将其写为
$$\boldsymbol{x} = y_1 \boldsymbol{b}_1 + \dots + y_q \boldsymbol{b}_q,$$
其中 $\boldsymbol{b}_i$ 是 $\boldsymbol{B}$ 的第 $i$ 列。由于 $\boldsymbol{B}$ 的秩为 $q$，我们得出结论 $\boldsymbol{x} \neq \boldsymbol{0}$，否则列向量将是线性相关的。但是
$$\boldsymbol{y}^\top (\boldsymbol{B}^\top \boldsymbol{A} \boldsymbol{B}) \boldsymbol{y} = (\boldsymbol{B} \boldsymbol{y})^\top \boldsymbol{A} (\boldsymbol{B} \boldsymbol{y}) = \boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{x} > 0,$$
因为 $\boldsymbol{A}$ 是正定的。所以 $\boldsymbol{B}^\top \boldsymbol{A} \boldsymbol{B}$ 是正定的（并且显然对称）。$\square$

如果对于 $i \neq j$ 有 $a_{ij} = 0$，则方阵 $\boldsymbol{A}$ 是*对角*的。如果对于 $i < j$ 有 $a_{ij} = 0$，则它是*下三角*的；如果对于 $i > j$ 有 $a_{ij} = 0$，则它是*上三角*的。两个下（上）三角矩阵的乘积是下（上）三角的。下（上）三角矩阵的逆矩阵也是下（上）三角的。如果 $\boldsymbol{A}$ 是对角且正定的，那么它的所有对角元素都是正的。否则，如果，比如说 $a_{ii} \le 0$，那么对于 $\boldsymbol{x} = (0 \dots, 1, \dots 0)^\top$（其中 1 在第 $i$ 个位置），
$$\boldsymbol{x}^\top \boldsymbol{A} \boldsymbol{x} \le 0$$
这与 $\boldsymbol{A}$ 是正定的事实相矛盾。现在我们不加证明地陈述定理 A.2。

### 定理 A.2

如果 $\boldsymbol{A}$ 是非奇异的，那么存在一个非奇异的下三角矩阵 $\boldsymbol{F}$，使得 $\boldsymbol{FA}$ 是非奇异的上三角矩阵。

证明是直接的，但有些冗长；参见例如 Anderson (2003)，附录 A。

由此直接得出，如果 $\boldsymbol{A}$ 是对称且正定的，那么存在一个下三角矩阵 $\boldsymbol{F}$，使得 $\boldsymbol{FAF}^\top$ 是对角且正定的。也就是说，根据定理 A.2，$\boldsymbol{FA}$ 是上三角且非奇异的。但是，由于 $\boldsymbol{F}^\top$ 是上三角的，$\boldsymbol{FAF}^\top$ 也是上三角的。但它显然也是对称的，所以它必须是对角的。最后，由于 $\boldsymbol{F}$ 是非奇异的，它具有满秩，因此根据定理 A.1，$\boldsymbol{FAF}^\top$ 也是正定的。

现在可以更进一步地声称，如果 $\boldsymbol{A}$ 是正定的，那么存在一个下三角矩阵 $\boldsymbol{G}$，使得 $\boldsymbol{GAG}^\top = \boldsymbol{I}$。为了证明这一点，选择一个 $\boldsymbol{F}$ 使得 $\boldsymbol{FAF}^\top = \boldsymbol{D}$ 是对角且正定的。令 $\boldsymbol{D}'$ 是对角矩阵，其对角元素是 $\boldsymbol{D}$ 对角元素的正平方根。选择 $\boldsymbol{G} = \boldsymbol{D}'^{-1}\boldsymbol{F}$。那么 $\boldsymbol{GAG}^\top = \boldsymbol{I}$。

### 定理 A.3

（Cholesky 分解）如果 $\boldsymbol{A}$ 是对称且正定的，那么存在一个下三角矩阵 $\boldsymbol{L}$，使得 $\boldsymbol{A} = \boldsymbol{LL}^\top$。

**证明。** 由于存在一个下三角矩阵 $\boldsymbol{G}$ 使得 $\boldsymbol{GAG}^\top = \boldsymbol{I}$，我们必须有

$$\boldsymbol{A} = \boldsymbol{G}^{-1}(\boldsymbol{G}^\top)^{-1} = \boldsymbol{G}^{-1}(\boldsymbol{G}^{-1})^\top = \boldsymbol{LL}^\top,$$

其中 $\boldsymbol{L} = \boldsymbol{G}^{-1}$ 是下三角的。$\square$

对正定对称矩阵进行 Cholesky 分解类似于求正实数的平方根。Python-Scipy 函数 `scipy.linalg.cholesky(A,lower=True)` 执行矩阵 $\boldsymbol{A}$ 的 Cholesky 分解并返回 $\boldsymbol{L}$。例如：

```
import numpy as np
import scipy.linalg as linalg
A = np.array([[2,1],[1,3]])
L = np.mat(linalg.cholesky(A,lower=True))
print L*L.T
```

[[ 2.  1.]
 [ 1.  3.]]

## A.2 向量与内积空间

在第 1 章中引入的用于表示多光谱像素强度的 $N$ 维实列向量，提供了更一般概念*向量空间*的标准示例。

**定义 A.1** *如果集合 $S$ 上定义了加法和标量乘法运算，使得对于 $\boldsymbol{x}, \boldsymbol{y} \in S$ 和 $\alpha, \beta \in \mathbb{R}$，满足以下条件，则称 $S$ 是一个（实）向量空间：*

$$\boldsymbol{x} + \boldsymbol{y} \in S$$
$$\alpha \boldsymbol{x} \in S$$
$$1\boldsymbol{x} = \boldsymbol{x}$$
$$0\boldsymbol{x} = \boldsymbol{0}$$
$$\boldsymbol{x} + \boldsymbol{0} = \boldsymbol{x}$$
$$\alpha(\boldsymbol{x} + \boldsymbol{y}) = \alpha\boldsymbol{x} + \alpha\boldsymbol{y}$$
$$(\alpha + \beta)\boldsymbol{x} = \alpha\boldsymbol{x} + \beta\boldsymbol{y}.$$

*$S$ 的元素称为向量。*

另一个满足上述定义的向量空间示例是实区间 $[a, b]$ 上的连续函数 $f(x)$ 的集合，这在第 3 章中与离散小波变换相关时遇到。与第 1 章的列向量不同，这个向量空间的元素具有无限维。根据定义 A.2，这两个向量空间都是*内积空间*。

**定义 A.2** *如果存在一个函数将两个元素 $\boldsymbol{x}, \boldsymbol{y} \in S$ 映射到一个实数 $\langle \boldsymbol{x}, \boldsymbol{y} \rangle$，使得*

$$\langle \boldsymbol{x}, \boldsymbol{y} \rangle = \langle \boldsymbol{y}, \boldsymbol{x} \rangle$$
$$\langle \boldsymbol{x}, \boldsymbol{x} \rangle \geq 0$$
$$\langle \boldsymbol{x}, \boldsymbol{x} \rangle = 0 \quad \text{当且仅当 } \boldsymbol{x} = \boldsymbol{0}.$$

*则称向量空间 $S$ 是一个内积空间。*

对于实列向量的情况，内积由方程 (1.8) 定义，即 $\langle \boldsymbol{x}, \boldsymbol{y} \rangle = \boldsymbol{x}^\top \boldsymbol{y}$。对于连续函数的向量空间，我们定义

$$\langle f, g \rangle = \int_a^b f(x)g(x)dx.$$

## A.3 复数、向量与矩阵

复数是形如 $z = a + \mathbf{i}b$ 的表达式，其中 $\mathbf{i}^2 = -1$。$z$ 的*实部*是 $a$，*虚部*是 $b$。数 $z$ 可以在*复平面*中表示为一个点或向量，实部沿 $x$ 轴，虚部沿 $y$ 轴。复数加法对应于二维向量的加法：

$(a_1 + \mathbf{i}b_1) + (a_2 + \mathbf{i}b_2) = (a_1 + a_2) + \mathbf{i}(b_1 + b_2)$。

乘法也很直接，例如，

$(a_1 + \mathbf{i}b_1)(a_2 + \mathbf{i}b_2) = a_1a_2 - b_1b_2 + \mathbf{i}(a_1b_2 - a_2b_1)$。

$z$ 的*复共轭*是 $z^* = a - \mathbf{i}b$。因此

$z^*z = (a - \mathbf{i}b)(a + \mathbf{i}b) = a^2 + b^2 = |z|^2$，

其中 $|z| = \sqrt{a^2 + b^2}$ 是复数 $z$ 的*模*。如果 $\theta$ 是 $z$ 与实轴所成的角，那么

$z = a + \mathbf{i}b = |z|\cos(\theta) + \mathbf{i}|z|\sin(\theta)$。

根据著名的*欧拉定理*，我们可以将其写为

$z = |z|e^{\mathbf{i}\theta}$。

*复向量*是复数构成的向量，

$$z = \begin{pmatrix} a_1 + \mathbf{i}b_1 \\ \vdots \\ a_N + \mathbf{i}b_N \end{pmatrix}.$$

复矩阵类似地是具有复数元素的矩阵。向量和矩阵的加法、乘法以及标量乘法运算可以直接从实向量空间推广过来。转置运算被*共轭转置*取代

$\boldsymbol{A}^\dagger = (\boldsymbol{A}^*)^\top$。

例如，两个复向量 $\boldsymbol{x}$ 和 $\boldsymbol{y}$ 的内积是

$$\boldsymbol{x}^\dagger \boldsymbol{y} = (x_1^* \dots x_N^*) \begin{pmatrix} y_1 \\ \vdots \\ y_N \end{pmatrix} = x_1^*y_1 + \dots x_N^*y_N$$

而 $\boldsymbol{x}$ 的长度或欧几里得范数是

$\|\boldsymbol{x}\| = \sqrt{\boldsymbol{x}^\dagger \boldsymbol{x}} = \sqrt{|x_1|^2 + \dots + |x_N|^2}$。

对称实矩阵的复数类比是*埃尔米特矩阵*，其性质为

$\boldsymbol{A}^\dagger = \boldsymbol{A}$。

如果对于所有非零复向量 $\boldsymbol{x}$，都有 $\boldsymbol{x}^\dagger \boldsymbol{A} \boldsymbol{x} > 0$，则埃尔米特矩阵 $\boldsymbol{A}$ 是正定的。与正定对称矩阵类似，正定埃尔米特矩阵具有实的正特征值。如果 $\boldsymbol{A}^\dagger = \boldsymbol{A}^{-1}$，则矩阵 $\boldsymbol{A}$ 被称为*酉矩阵*。

## A.4 最小二乘过程

在本节中，普通线性回归被扩展为用于顺序数据的递归过程。这构成了附录 B 中推导的一种神经网络训练算法的基础。此外，还解释了第 9 章中用于辐射定标的正交线性回归过程。

### A.4.1 递归线性回归

考虑由方程 (2.95) 给出的统计模型，现在使用稍有不同的符号：

$$Y(j) = \sum_{i=0}^{N} w_j x_i(j) + R(j), \quad j = 1 \dots \nu. \tag{A.1}$$

该模型通过参数 $\boldsymbol{w} = (w_0, w_1 \dots w_N)^\top$ 将自变量 $\boldsymbol{x}(j) = (1, x_1(j) \dots x_N(j))^\top$ 与测量量 $Y(j)$ 联系起来。索引 $\nu$ 现在表示到目前为止已进行的测量次数。随机变量 $R(j)$ 表示 $Y(j)$ 的实现值 $y(j)$ 中的测量不确定性。我们假设它们不相关且服从均值为零、方差为单位方差（$\sigma^2 = 1$）的正态分布，而值 $\boldsymbol{x}(j)$ 是精确的。我们希望确定参数 $\boldsymbol{w}$ 的最佳值。方程 (A.1) 可以用数据矩阵 $\boldsymbol{\mathcal{X}}_\nu$ 表示为

$$\boldsymbol{Y}_\nu = \boldsymbol{\mathcal{X}}_\nu \boldsymbol{w} + \boldsymbol{R}_\nu, \tag{A.2}$$

其中

$$\boldsymbol{\mathcal{X}}_\nu = \begin{pmatrix} \boldsymbol{x}(1)^\top \\ \vdots \\ \boldsymbol{x}(\nu)^\top \end{pmatrix},$$

$\boldsymbol{Y}_\nu = (Y(1) \dots Y(\nu))^\top$ 且 $\boldsymbol{R}_\nu = (R(1) \dots R(\nu))^\top$。如第 2 章所示，参数向量 $\boldsymbol{w}$ 在最小二乘意义下的最佳解由下式给出

$$\boldsymbol{w}(\nu) = [(\boldsymbol{\mathcal{X}}_\nu^\top \boldsymbol{\mathcal{X}}_\nu)^{-1} \boldsymbol{\mathcal{X}}_\nu^\top] \boldsymbol{y}_\nu = \boldsymbol{\Sigma}(\nu) \boldsymbol{\mathcal{X}}_\nu^\top \boldsymbol{y}_\nu, \tag{A.3}$$

其中方括号中的表达式是 $\boldsymbol{\mathcal{X}}_\nu$ 的伪逆，而 $\boldsymbol{\Sigma}(\nu)$ 是 $\boldsymbol{w}$ 的协方差矩阵的估计，

$$\boldsymbol{\Sigma}(\nu) = (\boldsymbol{\mathcal{X}}_\nu^\top \boldsymbol{\mathcal{X}}_\nu)^{-1}. \tag{A.4}$$

假设一个新的观测值 $(x(\nu + 1), y(\nu + 1))$ 可用。现在我们必须求解最小二乘问题

$$\begin{pmatrix} \boldsymbol{Y}_{\nu} \\ Y(\nu + 1) \end{pmatrix} = \begin{pmatrix} \boldsymbol{\mathcal{X}}_{\nu} \\ \boldsymbol{x}(\nu + 1)^{\top} \end{pmatrix} \boldsymbol{w} + \boldsymbol{R}_{\nu+1}. \tag{A.5}$$

根据方程 (A.3)，解为

$$\boldsymbol{w}(\nu + 1) = \boldsymbol{\Sigma}(\nu + 1) \begin{pmatrix} \boldsymbol{\mathcal{X}}_{\nu} \\ \boldsymbol{x}(\nu + 1)^{\top} \end{pmatrix}^{\top} \begin{pmatrix} \boldsymbol{y}_{\nu} \\ y(\nu + 1) \end{pmatrix}. \tag{A.6}$$

将方程 (A.4) 中的 $\nu \rightarrow \nu + 1$ 求逆，我们得到新协方差矩阵 $\boldsymbol{\Sigma}(\nu + 1)$ 的递归公式：

$$\boldsymbol{\Sigma}(\nu + 1)^{-1} = \begin{pmatrix} \boldsymbol{\mathcal{X}}_{\nu} \\ \boldsymbol{x}(\nu + 1)^{\top} \end{pmatrix}^{\top} \begin{pmatrix} \boldsymbol{\mathcal{X}}_{\nu} \\ \boldsymbol{x}(\nu + 1)^{\top} \end{pmatrix} = \boldsymbol{\mathcal{X}}_{\nu}^{\top} \boldsymbol{\mathcal{X}}_{\nu} + \boldsymbol{x}(\nu + 1)\boldsymbol{x}(\nu + 1)^{\top}$$

或

$$\boldsymbol{\Sigma}(\nu + 1)^{-1} = \boldsymbol{\Sigma}(\nu)^{-1} + \boldsymbol{x}(\nu + 1)\boldsymbol{x}(\nu + 1)^{\top}. \tag{A.7}$$

为了获得 $\boldsymbol{w}(\nu + 1)$ 的类似递归公式，我们展开方程 (A.6)，得到

$$\boldsymbol{w}(\nu + 1) = \boldsymbol{\Sigma}(\nu + 1)(\boldsymbol{\mathcal{X}}_{\nu}^{\top} \boldsymbol{y}_{\nu} + \boldsymbol{x}(\nu + 1)y(\nu + 1)),$$

并将 $\boldsymbol{y}_{\nu}$ 替换为 $\boldsymbol{\mathcal{X}}_{\nu}\boldsymbol{w}(\nu)$，得到

$$\boldsymbol{w}(\nu + 1) = \boldsymbol{\Sigma}(\nu + 1)\left(\boldsymbol{\mathcal{X}}_{\nu}^{\top} \boldsymbol{\mathcal{X}}_{\nu}\boldsymbol{w}(\nu) + \boldsymbol{x}(\nu + 1)y(\nu + 1)\right).$$

利用方程 (A.4) 和 (A.7)，

$$\boldsymbol{w}(\nu + 1) = \boldsymbol{\Sigma}(\nu + 1)\left(\boldsymbol{\Sigma}(\nu)^{-1}\boldsymbol{w}(\nu) + \boldsymbol{x}(\nu + 1)y(\nu + 1)\right)$$

$$= \boldsymbol{\Sigma}(\nu + 1)\left[\boldsymbol{\Sigma}(\nu + 1)^{-1}\boldsymbol{w}(\nu) - \boldsymbol{x}(\nu + 1)\boldsymbol{x}(\nu + 1)^{\top}\boldsymbol{w}(\nu) + \boldsymbol{x}(\nu + 1)y(\nu + 1)\right].$$

这简化为

$$\boldsymbol{w}(\nu + 1) = \boldsymbol{w}(\nu) + \boldsymbol{K}(\nu + 1)\left[y(\nu + 1) - \boldsymbol{x}(\nu + 1)^{\top}\boldsymbol{w}(\nu)\right], \tag{A.8}$$

其中*卡尔曼增益* $\boldsymbol{K}(\nu + 1)$ 由下式给出

$$\boldsymbol{K}(\nu + 1) = \boldsymbol{\Sigma}(\nu + 1)\boldsymbol{x}(\nu + 1). \tag{A.9}$$

方程 (A.7–A.9) 定义了针对方程 (A.1) 最小二乘问题的所谓*卡尔曼滤波器*。对于观测值

$$\boldsymbol{x}(\nu + 1) \quad \text{和} \quad y(\nu + 1)$$

*系统响应* $\boldsymbol{x}(\nu+1)^\top \boldsymbol{w}(\nu)$ 在公式 (A.8) 中计算并与测量值 $y(\nu+1)$ 进行比较。然后，*新息*，即测量值与系统响应之间的差值，乘以由公式 (A.9) 和 (A.7) 确定的卡尔曼增益 $\boldsymbol{K}(\nu+1)$，并将参数向量 $\boldsymbol{w}$ 的旧估计值 $\boldsymbol{w}(\nu)$ 修正为新值 $\boldsymbol{w}(\nu+1)$。

关系式 (A.7) 不太方便，因为它计算的是协方差矩阵 $\boldsymbol{\Sigma}(\nu+1)$ 的逆，而我们需要其非逆形式来确定公式 (A.9) 中的卡尔曼增益。然而，公式 (A.7) 和 (A.9) 可以改写如下：

$$\boldsymbol{\Sigma}(\nu+1) = \left[\boldsymbol{I} - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top\right]\boldsymbol{\Sigma}(\nu)$$
$$\boldsymbol{K}(\nu+1) = \boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1)\left[\boldsymbol{x}(\nu+1)^\top\boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1) + 1\right]^{-1}.$$
(A.10)

要理解这一点，首先注意上面的第二个方程是第一个方程和公式 (A.9) 的推论。因此，只需证明第一个方程确实是公式 (A.7) 的逆：

$$\boldsymbol{\Sigma}(\nu+1)\boldsymbol{\Sigma}(\nu+1)^{-1} = \left[\boldsymbol{I} - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top\right]\boldsymbol{\Sigma}(\nu)\boldsymbol{\Sigma}(\nu+1)^{-1}$$
$$= \boldsymbol{I} - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top + \left[\boldsymbol{I} - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top\right]\boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1)\boldsymbol{x}(\nu+1)^\top$$
$$= \boldsymbol{I} - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top + \boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1)\boldsymbol{x}(\nu+1)^\top$$
$$\quad - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top\boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1)\boldsymbol{x}(\nu+1)^\top.$$
(A.11)

上面的第二个等式由公式 (A.7) 得出。但从公式 (A.10) 的第二个方程，我们有

$$\boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top\boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1) = \boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1) - \boldsymbol{K}(\nu+1)$$

因此

$$\boldsymbol{\Sigma}(\nu+1)\boldsymbol{\Sigma}(\nu+1)^{-1} = \boldsymbol{I} - \boldsymbol{K}(\nu+1)\boldsymbol{x}(\nu+1)^\top + \boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1)\boldsymbol{x}(\nu+1)^\top$$
$$\quad - (\boldsymbol{\Sigma}(\nu)\boldsymbol{x}(\nu+1) - \boldsymbol{K}(\nu+1))\boldsymbol{x}(\nu+1)^\top = \boldsymbol{I}$$

如所要求。

### A.4.2 正交线性回归

在第2章描述的普通线性回归模型中，假设自变量 $x$ 是无误差的。例如，如果我们对一个光谱波段对另一个进行回归，那么显然情况并非如此。如果我们施加模型

$$Y(\nu) - R(\nu) = a + b(X(\nu) - S(\nu)), \quad i = 1 \dots m,$$
(A.11)

其中 $R(\nu)$ 和 $S(\nu)$ 是不相关的、均值为零且方差相等 $\sigma^2$ 的正态分布随机变量，那么我们可能会考虑将公式 (2.45) 的类似形式作为起点：

$$z(a, b) = \sum_{\nu=1}^{m} \frac{(y(\nu) - a - bx(\nu))^2}{\sigma^2 + b^2\sigma^2}. \quad (A.12)$$

现在，由于对 $b$ 的非线性依赖，求公式 (A.12) 关于 $a$ 和 $b$ 的最小值变得更加困难。让我们从关于 $a$ 的导数开始：

$$\frac{\partial z(a, b)}{\partial a} = 0 = -\frac{2}{\sigma^2(1 + b^2)} \sum_{\nu} (y(\nu) - a - bx(\nu))$$

这导致估计值

$$\hat{a} = \bar{y} - b\bar{x}. \quad (A.13)$$

对 $b$ 求导，我们得到

$$0 = \frac{2b}{1 + b^2} \sum_{\nu} (y(\nu) - a - bx(\nu))^2 + 2 \sum_{\nu} (y(\nu) - a - bx(\nu))x(\nu),$$

简化为

$$\sum_{\nu} (y(\nu) - a - bx(\nu))[b(y(\nu) - a) + x(\nu)] = 0.$$

现在使用公式 (A.13) 将 $\hat{a}$ 代入 $a$。这给出

$$\sum_{\nu} [y(\nu) - \bar{y} - b(x(\nu) - \bar{x})][b(y(\nu) - \bar{y} + b\bar{x}) + x(\nu)] = 0.$$

这个方程实际上只是关于 $b$ 的二次方程，因为三次项是

$$-b^3\bar{x} \sum_{\nu} (x(\nu) - \bar{x}) = 0.$$

二次项是，使用公式 (2.90) 中给出的 $s_{xy}$ 的定义，

$$b^2 \sum_{\nu} ((y(\nu) - \bar{y})\bar{x} - (x(\nu) - \bar{x})(y(\nu) - \bar{y}) - (x(\nu) - \bar{x})\bar{x}) = -mb^2s_{xy}.$$

线性项是，定义

$$s_{yy} = \frac{1}{m} \sum_{\nu=1}^{m} (y(\nu) - \bar{y})^2,$$

由

$$b \sum_{\nu} (y(\nu) - \bar{y})^2 - (x(\nu) - \bar{x})x(\nu) = mb(s_{yy} - s_{xx}),$$

因为等式 $\sum_{\nu}(x(\nu)-\bar{x})x(\nu) = \sum_{\nu}(x(\nu)-\bar{x})(x(\nu)-\bar{x})$。类似地，常数项是

$$\sum_{\nu}(y(\nu)-\bar{y})x(\nu) = \sum_{\nu}(y(\nu)-\bar{y})(x(\nu)-\bar{x}) = ms_{xy}.$$

因此 $b$ 是二次方程的解

$$b^2s_{xy} + b(s_{xx} - s_{yy}) - s_{xy} = 0.$$

解（对于正斜率）是

$$\hat{b} = \frac{(s_{yy} - s_{xx}) + \sqrt{(s_{yy} - s_{xx})^2 + 4s_{xy}^2}}{2s_{xy}}. \tag{A.14}$$

根据 Patefield (1977) 和 Bilbo (1989)，回归参数的方差由下式给出

$$\sigma_a^2 = \frac{\sigma^2\hat{b}(1+\hat{b}^2)}{ms_{xy}}\left(\bar{x}^2(1+\hat{\tau}) + \frac{s_{xy}}{\hat{b}}\right) \tag{A.15}$$
$$\sigma_b^2 = \frac{\sigma^2\hat{b}(1+\hat{b}^2)}{ms_{xy}}(1+\hat{\tau})$$

其中

$$\hat{\tau} = \frac{\sigma^2\hat{b}}{(1+\hat{b}^2)s_{xy}}. \tag{A.16}$$

如果 $\sigma^2$ 不是*先验*已知的，可以通过 (Kendall and Stuart, 1979) 进行估计

$$\hat{\sigma}^2 = \frac{m}{(m-2)(1+\hat{b}^2)}(s_{yy} - 2\hat{b}s_{xy} + \hat{b}^2s_{xx}). \tag{A.17}$$

很容易看出，估计值 $\hat{b}$，公式 (A.14)，可以计算为协方差矩阵

$$\boldsymbol{s} = \begin{pmatrix} s_{xx} & s_{xy} \\ s_{yx} & s_{yy} \end{pmatrix},$$

的第一主成分向量 $\boldsymbol{u} = (u_1, u_2)^\top$ 的斜率，即，

$$\hat{b} = u_2/u_1.$$

因此，对一个自变量的正交线性回归等同于主成分分析。这是模块 `auxil.auxil1.py` 中 Python 过程 `orthoregress()` 的基础，如清单 A.1 所示，该过程对输入数组 `x` 和 `y` 执行正交回归。该例程在附录 C 中记录的一些代码中使用。

**清单 A.1：** 模块 auxil.auxil1.py 的摘录。

```python
def orthoregress(x,y):
    Xm = np.mean(x)
    Ym = np.mean(y)
    s = np.cov(x,y)
    R = s[0,1]/math.sqrt(s[1,1]*s[0,0])
    lam,vs = np.linalg.eig(s)
    idx = np.argsort(lam)
    vs = vs[:,idx]       # increasing order, so
    b = vs[1,1]/vs[0,1]  # first pc is second column
    return [b,Ym-b*Xm,R]
```

## A.5 定理 7.1 的证明

我们需要以下不等式：

$$\alpha^r \leq 1 - (1 - \alpha)r, \tag{A.18}$$

对于任何 $\alpha \geq 0$ 和 $r \in [0, 1]$ 成立。要理解这一点，请注意 $\alpha^r$ 是凸的，即其二阶导数为

$$\frac{d^2}{dr^2}(\alpha^r) = \alpha^r \log(\alpha)^2 \geq 0,$$

因此我们有图 A.1 所示的情况。

**证明：** (Freund and Shapire, 1997) 将不等式 (A.18) 应用于 AdaBoost 算法（第 7.3 节）中的步骤 (e)，我们得到

$$\sum_{\nu=1}^m w_{i+1}(\nu) = \sum_{\nu=1}^m w_i(\nu)\beta_i^{1-[[h_i(\nu) \neq k(\nu)]]}$$
$$\leq \sum_{\nu=1}^m w_i(\nu)[1 - (1 - \beta_i)(1 - [[h_i(\nu) \neq k(\nu)]])]$$
$$= \sum_{\nu=1}^m w_i(\nu) - (1 - \beta_i) \left[ \sum_{\nu=1}^m w_i(\nu)(1 - [[h_i(\nu) \neq k(\nu)]]) \right].$$

从算法中的步骤 (a) 和 (c)，我们可以写出

$$\sum_{\nu=1}^m w_i(\nu)[[h_i(\nu) \neq k(\nu)]] = \sum_{\nu=1}^m \sum_{\nu'=1}^m w_i(\nu')p_i(\nu)[[h_i(\nu) \neq k(\nu)]] = \sum_{\nu'=1}^m w_i(\nu')\epsilon_i.$$

结合最后两个方程，得到

$$\sum_{\nu=1}^{m} w_{i+1}(\nu) \leq \sum_{\nu=1}^{m} w_i(\nu) [1 - (1 - \beta_i)(1 - \epsilon_i)]. \quad (A.19)$$

如果我们对 $i = 1 \dots N_c$ 连续应用此不等式，则可得

$$\sum_{\nu=1}^{m} w_{N_c+1}(\nu) \leq \sum_{\nu=1}^{m} w_1(\nu) \prod_{i=1}^{m} [1 - (1 - \beta_i)(1 - \epsilon_i)]$$
$$= \prod_{i=1}^{m} [1 - (1 - \beta_i)(1 - \epsilon_i)], \quad (A.20)$$

因为在算法中，初始权重之和为 1。

步骤 (3) 中的最终投票程序将在训练样本 $\nu$ 上出错，如果

$$\sum_{\{i|h_i(\nu) \neq k(\nu)\}} \log(1/\beta_i) \geq \sum_{\{i|h_i(\nu) = k(\nu)\}} \log(1/\beta_i).$$

在两边加上 $\sum_{\{i|h_i(\nu) \neq k(\nu)\}} \log(1/\beta_i)$，

$$2 \left( \sum_{\{i|h_i(\nu) \neq k(\nu)\}} \log(1/\beta_i) \right) \geq \sum_{i=1}^{m} \log(1/\beta_i),$$

**图 A.1**
说明不等式 (A.18)。

## B

## 神经网络训练算法

第6章介绍的梯度下降反向传播算法以收敛速度慢而著称。在本附录中，我们将为图6.11所示的两层前馈神经网络开发两种额外的训练算法。第一种是*缩放共轭梯度*法，它利用了代价函数关于突触权重的二阶导数，即海森矩阵。第二种是*扩展卡尔曼滤波器*方法，它利用了权重参数本身的统计特性。这两种技术都比反向传播高效得多。

## B.1 海森矩阵

我们首先详细讨论海森矩阵及其高效计算方法。神经网络训练代价函数 $E(\boldsymbol{w})$ 的海森矩阵 $\boldsymbol{H}$ 由下式给出

$$(\boldsymbol{H})_{ij} = \frac{\partial^2 E(\boldsymbol{w})}{\partial w_i \partial w_j}; \quad \text{(B.1)}$$

参见公式 (1.56)。它是代价函数关于突触权重的二阶偏导数（对称）矩阵，后者被视为一个列向量

$$\boldsymbol{w} = \begin{pmatrix} w_1^h \ \vdots \ w_L^h \ w_1^o \ \vdots \ w_K^o \end{pmatrix}$$

对于图6.11的网络架构，其长度为 $n_w = L(N+1) + K(L+1)$。由于 $\boldsymbol{H}$ 是对称的，当且仅当其特征值为正时，它才是正定的；参见第1.4节。因此，检查是否处于或接近代价函数局部最小值的一个好方法是检查海森矩阵的特征值。

缩放共轭梯度算法明确利用海森矩阵，以更高效地收敛到代价函数的最小值。使用 $\boldsymbol{H}$ 的缺点是其计算困难。例如，对于一个典型的分类问题，输入数据维度为 $(N = 3)$，隐藏神经元数量 $L = 8$，土地利用类别数 $K = 12$，则每次迭代需要确定的矩阵元素数量为

$(L(N + 1) + K(L + 1))(L(N + 1) + K(L + 1) + 1)/2 = 9870$

（考虑了对称性）。接下来，我们将开发一种高效的方法（Bishop, 1995），不是直接计算 $\boldsymbol{H}$，而是计算对于任何具有 $n_w$ 个分量的向量 $\boldsymbol{v}$ 的乘积 $\boldsymbol{v}^\top \boldsymbol{H}$。

### B.1.1 $R$-算子

让我们首先总结第6章中关于两层前馈网络的一些结果，并略微改变符号以简化后续内容：

- $\boldsymbol{g}' = (g'_1 \dots g'_N)^\top$ 输入观测向量
- $\boldsymbol{g} = \begin{pmatrix} 1 \ \boldsymbol{g}' \end{pmatrix}$ 带偏置的输入观测
- $\boldsymbol{\ell} = (0 \dots 1 \dots 0)^\top$ 类别标签
- $\boldsymbol{I}^h = \boldsymbol{W}^{h\top} \boldsymbol{g}$ 隐藏层激活向量
- $n'_j = f(I^h_j), \quad j = 1 \dots L$ 隐藏层输出信号向量
- $\boldsymbol{n} = \begin{pmatrix} 1 \ \boldsymbol{n}' \end{pmatrix}$ 带偏置的输出信号向量
- $\boldsymbol{I}^o = \boldsymbol{W}^{o\top} \boldsymbol{n}$ 输出层激活向量
- $m_k(\boldsymbol{I}^o), \quad k = 1 \dots K$ 第 $k$ 个输出神经元的softmax输出信号。

相应的激活函数，对于隐藏神经元是
$$f(I^h_j) = \frac{1}{1 + e^{-I^h_j}}, \quad j = 1 \dots L, \tag{B.3}$$
对于输出神经元是
$$m_k(\boldsymbol{I}^o) = \frac{e^{I^o_k}}{\sum_{k'=1}^K e^{I^o_{k'}}}, \quad k = 1 \dots K. \tag{B.4}$$

局部交叉熵代价函数（公式 (6.34)）关于输出权重和隐藏权重（公式 (6.36) 和 (6.40)）的一阶导数可以简洁地写为

$$\frac{\partial E}{\partial \boldsymbol{W}^o} = -\boldsymbol{n} \boldsymbol{\delta}^{o\top}$$
$$\frac{\partial E}{\partial \boldsymbol{W}^h} = -\boldsymbol{g} \boldsymbol{\delta}^{h\top}, \tag{B.5}$$

其中，参见公式 (6.38) 和 (6.42)，

$$\delta^o = \ell - m$$

以及

$$\begin{pmatrix} 0 \ \delta^h \end{pmatrix} = \boldsymbol{n} \cdot (1 - \boldsymbol{n}) \cdot \boldsymbol{W}^o \delta^o.$$

（点表示逐分量相乘。）遵循 Bishop (1995)，我们根据以下定义引入 *R-算子*

$$R_{\boldsymbol{v}}\{\boldsymbol{x}\} := \boldsymbol{v}^\top \frac{\partial}{\partial \boldsymbol{w}} \boldsymbol{x}, \quad \boldsymbol{v}^\top = (v_1 \dots v_{n_w}).$$

我们有

$$R_{\boldsymbol{v}}\{\boldsymbol{w}\} = \boldsymbol{v}^\top \frac{\partial}{\partial \boldsymbol{w}} \boldsymbol{w} = \sum_j v_j \frac{\partial \boldsymbol{w}}{\partial w_j} = \boldsymbol{v}.$$

注意我们现在是对向量求导。这不应该让我们困惑。例如，上述结果在二维情况下是

$$R_{\boldsymbol{v}}\{\boldsymbol{w}\} = v_1 \frac{\partial}{\partial w_1} (w_1 \boldsymbol{i} + w_2 \boldsymbol{j}) + v_2 \frac{\partial}{\partial w_2} (w_1 \boldsymbol{i} + w_2 \boldsymbol{j}) = v_1 \boldsymbol{i} + v_2 \boldsymbol{j} = \boldsymbol{v}.$$

我们采用一个约定，即应用 *R-算子* 的结果与它所作用的参数具有相同的结构。因此，例如，

$$R_{\boldsymbol{v}}\{\boldsymbol{W}^h\} = \boldsymbol{V}^h,$$

其中 $\boldsymbol{V}^h$ 与 $\boldsymbol{W}^h$ 一样，是一个 $(N + 1) \times L$ 矩阵，由 $n_w$ 维向量 $\boldsymbol{v}$ 的前 $(N + 1)L$ 个分量组成。我们隐式地将 $\boldsymbol{v}$ 的最后 $n_w - (N + 1)L$ 个分量设为零。

接下来，我们用 *R-算子* 推导 $\boldsymbol{v}^\top \boldsymbol{H}$ 的表达式。

$$(\boldsymbol{v}^\top \boldsymbol{H})_j = \sum_{i=1}^{n_w} v_i H_{ij} = \sum_{i=1}^{n_w} v_i \frac{\partial^2 E}{\partial w_i \partial w_j} = \sum_{i=1}^{n_w} v_i \frac{\partial}{\partial w_i} \left( \frac{\partial E}{\partial w_j} \right)$$

或

$$(\boldsymbol{v}^\top \boldsymbol{H})_j = \boldsymbol{v}^\top \frac{\partial}{\partial \boldsymbol{w}} \left( \frac{\partial E}{\partial w_j} \right) = R_{\boldsymbol{v}} \left\{ \frac{\partial E}{\partial w_j} \right\}, \quad j = 1 \dots n_w.$$

由于 $\boldsymbol{v}^\top \boldsymbol{H}$ 是一个行向量，这可以写为

$$\boldsymbol{v}^\top \boldsymbol{H} = R_{\boldsymbol{v}} \left\{ \frac{\partial E}{\partial \boldsymbol{w}^\top} \right\} \cong \left( R_{\boldsymbol{v}} \left\{ \frac{\partial E}{\partial \boldsymbol{W}^h} \right\}, R_{\boldsymbol{v}} \left\{ \frac{\partial E}{\partial \boldsymbol{W}^o} \right\} \right).$$

注意 $R_{\boldsymbol{v}}$ 参数中结构的重组，即 $\boldsymbol{w}^\top \rightarrow (\boldsymbol{W}^h, \boldsymbol{W}^o)$。这仅仅是为了计算方便。一旦计算出右侧的表达式，结果必须“展平”回一个行向量。还要注意，公式 (B.8) 理解为涉及局部代价。

定理 7.1 的证明

或等价地

$$-2\left(\sum_{\{i|h_i(\nu)\neq k(\nu)\}} \log(\beta_i)\right) \geq -\sum_{i=1}^m \log(\beta_i),$$

我们可以将其写成形式

$$-\log\left(\prod_{\{i|h_i(\nu)\neq k(\nu)\}} \beta_i\right) \geq -\frac{1}{2}\log\left(\prod_{i=1}^{N_c} \beta_i\right)$$

或者，由于对数是其参数的单调递增函数，等价地表示为

$$\prod_{i=1}^{N_c} \beta_i^{[[h_i(\nu)\neq k(\nu)]]} \geq \left(\prod_{i=1}^{N_c} \beta_i\right)^{-1/2} \qquad (A.21)$$

从步骤 (e)，我们进一步有

$$w_{N_c+1} = w_1(\nu) \prod_{i=1}^{N_c} \beta_i^{1-[[h_i(\nu)\neq k(\nu)]]} \qquad (A.22)$$

现在令 $U$ 为 $N_c$ 个分类器序列中被错误分类的训练样本集合。那么

$$\sum_{\nu=1}^m w_{N_c+1}(\nu) \geq \sum_{\nu \in U} w_{N_c+1}(\nu)$$
$$= \sum_{\nu \in U} w_1(\nu) \prod_{i=1}^{N_c} \beta_i^{1-[[h_i(\nu)\neq k(\nu)]]} \quad \text{由 (A.22)}$$
$$= \sum_{\nu \in U} w_1(\nu) \prod_{i=1}^{N_c} \beta_i \prod_{i=1}^{N_c} \beta_i^{-[[h_i(\nu)\neq k(\nu)]]}$$
$$\geq \sum_{\nu \in U} w_1(\nu) \left(\prod_{i=1}^{N_c} \beta_i\right)^{1/2} \quad \text{由 (A.21)}.$$

但是 $\sum_{\nu \in U} w_1(\nu) = \epsilon$，并且将这个最后的不等式与不等式 (A.20) 结合，我们有

$$\epsilon \left(\prod_{i=1}^{N_c} \beta_i\right)^{1/2} \leq \sum_{\nu=1}^m w_{N_c+1}(\nu) \leq \prod_{i=1}^m [1-(1-\beta_i)(1-\epsilon_i)]$$

或者，求解 $\epsilon$，
$$\epsilon \leq \prod_{i=1}^{N_c} \left(\frac{1-(1-\beta_i)(1-\epsilon_i)}{\sqrt{\beta_i}}\right). \qquad (A.23)$$

由于 $N_c$ 个因子中的每一个都是正的，当

$$\frac{d}{d\beta_i} \left( \frac{1 - (1 - \beta_i)(1 - \epsilon_i)}{\sqrt{\beta_i}} \right) = 0, \quad i = 1 \dots N_c,$$

时，上界将被最小化，其解为

$$\beta_i = \frac{\epsilon_i}{1 - \epsilon_i}.$$

将其代回公式 (A.23) 得到上界公式 (7.26)，证明完成。$\square$

函数。为了完成计算，我们必须对所有训练对求和；参见公式 (6.33)。

将 $R_v$ 应用于公式 (B.5)，

$$R_v \left\{ \frac{\partial E}{\partial \boldsymbol{W}^o} \right\} = -\boldsymbol{n} R_v \{\boldsymbol{\delta}^{o\top}\} - R_v \{\boldsymbol{n}\} \boldsymbol{\delta}^{o\top}$$
$$R_v \left\{ \frac{\partial E}{\partial \boldsymbol{W}^h} \right\} = -\boldsymbol{g} R_v \{\boldsymbol{\delta}^{h\top}\},$$
(B.9)

因此，为了计算公式 (B.8)，我们需要以下表达式：

$R_v\{\boldsymbol{n}\}$、$R_v\{\boldsymbol{\delta}^{o\top}\}$ 和 $R_v\{\boldsymbol{\delta}^{h\top}\}$。

这有些繁琐，但非常值得。

#### B.1.1.1 确定 $R_v\{oldsymbol{n}\}$

根据公式 (B.2)，我们可以写出

$$R_v\{\boldsymbol{n}\} = \begin{pmatrix} 0 \\ R_v\{\boldsymbol{n}'\} \end{pmatrix},$$
(B.10)

根据链式法则，

$$R_v\{\boldsymbol{n}'\} = \boldsymbol{n}' \cdot (1 - \boldsymbol{n}') \cdot R_v\{\boldsymbol{I}^h\},$$
(B.11)

其中，通过对 $\boldsymbol{I}^h$ 求导，我们计算出

$$R_v\{\boldsymbol{I}^h\} = \boldsymbol{V}^{h\top} \boldsymbol{g}.$$ (B.12)

注意，根据我们的约定，$\boldsymbol{V}^{h\top}$ 必须被解释为一个 $L \times (N + 1)$ 维的矩阵，因为参数 $\boldsymbol{I}^h$ 是一个长度为 $L$ 的向量，而结果必须具有相同的结构。

## B.1.1.2 确定 $R_v\{\boldsymbol{\delta}^o\}$

根据公式 (B.2) 和公式 (B.6)，我们得到

$$R_v\{\boldsymbol{\delta}^o\} = -R_v\{\boldsymbol{m}\} = -\boldsymbol{v}^\top \frac{\partial \boldsymbol{m}}{\partial \boldsymbol{w}} = -\boldsymbol{v}^\top \frac{\partial \boldsymbol{m}}{\partial \boldsymbol{I}^o} \cdot \frac{\partial \boldsymbol{I}^o}{\partial \boldsymbol{w}} = -\frac{\partial \boldsymbol{m}}{\partial \boldsymbol{I}^o} \cdot R_v\{\boldsymbol{I}^o\},$$

但从公式 (B.4) 很容易看出

$$\frac{\partial \boldsymbol{m}}{\partial \boldsymbol{I}^o} = \boldsymbol{m} \cdot (1 - \boldsymbol{m})$$

因此

## B.1.1.3 确定 $R_v\{\delta^h\}$

我们首先将公式 (B.7) 写成如下形式

$$\begin{pmatrix} 0 \\ \delta^h \end{pmatrix} = \begin{pmatrix} 0 \\ f'(I^h) \end{pmatrix} \cdot W^o \delta^o,$$

其中

$$f'(I^h) = (f'(I_1^h) \dots f'(I_L^h))^\top$$

并且 $f$ 上的撇号表示对其参数求导，即 $f'(x) = df(x)/dx$。应用 $R_v\{\cdot\}$ 并应用链式法则，我们得到

$$\begin{pmatrix} 0 \\ R_v\{\delta^h\} \end{pmatrix} = \begin{pmatrix} 0 \\ f''(I^h) \end{pmatrix} \cdot \begin{pmatrix} 0 \\ R_v\{I^h\} \end{pmatrix} \cdot W^o \delta^o + \begin{pmatrix} 0 \\ f'(I^h) \end{pmatrix} \cdot V^o \delta^o + \begin{pmatrix} 0 \\ f'(I^h) \end{pmatrix} \cdot W^o R_v\{\delta^o\}.$$

最后，将 logistic 函数的导数

$$f'(I^h) = n'(1 - n')$$
$$f''(I^h) = n'(1 - n')(1 - 2n')$$

代入公式 (B.15)，得到

$$\begin{pmatrix} 0 \\ R_v\{\delta^h\} \end{pmatrix} = n \cdot (1 - n) \cdot \left[ (1 - 2n) \cdot \begin{pmatrix} 0 \\ R_v\{I^h\} \end{pmatrix} \cdot W^o \delta^o + V^o \delta^o + W^o R_v\{\delta^o\} \right],$$

其中右边的所有项现在都已确定。如前所述，到目前为止我们都是基于局部代价函数进行计算的。计算的最后一步涉及对所有训练样本求和。至此，公式 (B.8) 的计算完成。

### B.1.2 计算海森矩阵

为了计算神经网络的海森矩阵，我们依次对以下向量计算公式 (B.8)

$$v_1^\top = (1, 0, 0 \dots 0) \quad \dots \quad v_{n_w}^\top = (0, 0, 0 \dots 1)$$

并逐行构建 $H$：

$$H = \begin{pmatrix} v_1^\top H \\ \vdots \\ v_{n_w}^\top H \end{pmatrix}.$$

清单 B.1 中所示的 Python 模块 `auxil.supervisedclass.py` 的摘录实现了上述 $v^\top H$（方法 `rop()`）和 $H$（方法 `hessian()`）确定的向量化版本。

清单 B.1：R-算子的计算（摘自模块 auxil.supervisedclass.py）。

```python
def hessian(self):
    # Hessian of cross entropy wrt synaptic weights
    nw = self._L*(self._N+1)+self._K*(self._L+1)
    v = np.eye(nw,dtype=np.float)
    H = np.zeros((nw,nw))
    for i in range(nw):
        H[i,:] = self.rop(v[i,:])
    return H

def rop(self,V):
    # reshape V to dimensions of Wh and Wo, transpose
    VhT = np.reshape(V[:(self._N+1)*self._L],
                    (self._N+1,self._L)).T
    Vo = np.mat(np.reshape(V[self._L*(self._N+1)::],
                    (self._L+1,self._K)))
    VoT = Vo.T
    # transpose the output weights
    Wo = self._Wo
    WoT = Wo.T
    # forward pass
    M,n = self.vforwardpass(self._Gs)
    # evaluation of v^T.H
    Z = np.zeros(self._m)
    D_o = self._ls - M                    #d^o
    RIh = VhT*self._Gs                    #Rv{I^h}
    tmp = np.vstack((Z,RIh))
    RN = n.A*(1-n.A)*tmp.A                #Rv{n}
    RIo = WoT*RN + VoT*n                  #Rv{I^o}
    Rd_o = -np.mat(M*(1-M)*RIo.A)         #Rv{d^o}
    Rd_h = n.A*(1-n.A)*( (1-2*n.A)*tmp.A
            *(Wo*D_o).A + (Vo*D_o).A + (Wo*Rd_o).A)
    Rd_h = np.mat(Rd_h[1::,:])            #Rv{d^h}
    REo = -(n*Rd_o.T-RN*D_o.T).ravel()    #Rv{dE/dWo}
    REh = -(self._Gs*Rd_h.T).ravel()      #Rv{dE/dWh}
    return np.hstack((REo,REh))           #v^T.H
```

## B.2 缩放共轭梯度训练

第 6 章的反向传播算法试图局部最小化代价函数，也就是说，在向网络呈现单个训练对后立即进行权重更新。我们现在将考虑一种全局方法，旨在最小化完整的代价函数，公式 (6.33)，

我们将其记为 $E(\boldsymbol{w})$。符号 $\boldsymbol{w}$ 与之前一样，是 $n_w$ 维的突触权重向量。

设代价函数在点 $\boldsymbol{w}$ 处的梯度为 $\mathbf{g}(\boldsymbol{w})$（不要与观测向量 $\boldsymbol{g}$ 混淆），即

$$\mathbf{g}(\boldsymbol{w}) = \frac{\partial}{\partial \boldsymbol{w}} E(\boldsymbol{w}).$$

海森矩阵

$$(\boldsymbol{H})_{ij} = \frac{\partial^2 E(\boldsymbol{w})}{\partial w_i \partial w_j} \quad i, j = 1 \dots n_w$$

然后可以方便地表示为外积

$$\boldsymbol{H} = \frac{\partial}{\partial \boldsymbol{w}} \mathbf{g}(\boldsymbol{w})^\top. \tag{B.17}$$

### B.2.1 共轭方向

在代价函数中寻找最小值可以可视化为在突触权重参数空间中追踪一系列点，

$$\boldsymbol{w}^1, \boldsymbol{w}^2 \dots \boldsymbol{w}^{k-1}, \boldsymbol{w}^k, \boldsymbol{w}^{k+1} \dots,$$

其中点 $\boldsymbol{w}^k$ 是通过沿某个*搜索方向* $\boldsymbol{d}^{k-1}$ 最小化 $E(\boldsymbol{w})$ 来确定的，该方向源自前一个点 $\boldsymbol{w}^{k-1}$。这在图 B.1 中进行了说明，并对应于向量方程

$$\boldsymbol{w}^k = \boldsymbol{w}^{k-1} + \alpha_{k-1} \boldsymbol{d}^{k-1}. \tag{B.18}$$

这里 $\boldsymbol{d}^{k-1}$ 是沿所选搜索方向的单位向量，标量 $\alpha_{k-1}$ 沿该方向最小化代价函数：

$$\alpha_{k-1} = \arg \min_{\alpha} E\left(\boldsymbol{w}^{k-1} + \alpha \boldsymbol{d}^{k-1}\right).$$

如果从 $\boldsymbol{w}^k$ 出发，我们现在希望在权重空间中采取下一个最小化步骤，那么简单地像反向传播那样选择新起点 $\boldsymbol{w}^k$ 处的局部梯度 $\mathbf{g}(\boldsymbol{w}_k)$ 的方向是低效的。由于代价函数已经在点 $\boldsymbol{w}^{k-1} + \alpha_{k-1} \boldsymbol{d}^{k-1}$ 处沿方向 $\boldsymbol{d}^{k-1}$ 被最小化，因此其沿该方向的梯度为零，

$$\mathbf{g}(\boldsymbol{w}^k)^\top \boldsymbol{d}^{k-1} = 0, \tag{B.19}$$

如图 B.1 所示。由于算法刚刚成功地将代价函数沿 $\boldsymbol{d}^{k-1}$ 的梯度降低到零，我们更倾向于选择新的搜索方向 $\boldsymbol{d}^k$，使得梯度沿旧方向的分量

### B.2.2 二次函数的最小化

尽管神经网络的代价函数关于突触权重不是二次函数，但在权重空间的一个足够小的区域内，它可以被近似为一个二次函数。我们将在下文中描述一个高效的程序，用于寻找具有以下一般形式（参见公式 (1.55)）的关于 $\boldsymbol{w}$ 的二次函数的全局最小值：

$$E(\boldsymbol{w}) = E_0 + \boldsymbol{b}^\top \boldsymbol{w} + \frac{1}{2} \boldsymbol{w}^\top \boldsymbol{H} \boldsymbol{w}, \tag{B.22}$$

其中 $\boldsymbol{b}$ 和 $\boldsymbol{H}$ 是常数，且矩阵 $\boldsymbol{H}$ 是正定的。这将构成下一小节中介绍的神经网络训练算法的基础。

$E(\boldsymbol{w})$ 在点 $\boldsymbol{w}$ 处的局部梯度由下式给出：

$$\mathbf{g}(\boldsymbol{w}) = \frac{\partial}{\partial \boldsymbol{w}} E(\boldsymbol{w}) = \boldsymbol{b} + \boldsymbol{H}\boldsymbol{w},$$

并且在全局最小值 $\boldsymbol{w}^*$ 处它为零：

$$\boldsymbol{b} + \boldsymbol{H}\boldsymbol{w}^* = 0. \tag{B.23}$$

现在，令 $\{\boldsymbol{d}^k \mid k = 1 \dots n_w\}$ 是一组满足公式 (B.21) 的 $n_w$ 个共轭方向，*

$$\boldsymbol{d}^{k\top} \boldsymbol{H} \boldsymbol{d}^{\ell} = 0 \quad \text{for } k \neq \ell, \quad k, \ell = 1 \dots n_w. \tag{B.24}$$

搜索方向 $\boldsymbol{d}^k$ 实际上是线性无关的。为了证明这一点，让我们假设相反的情况，即存在一个索引 $k$ 和常数 $\alpha_{k'}$（$k' \neq k$，且不全为零），使得

$$\boldsymbol{d}^k = \sum_{\substack{k'=1 \\ k' \neq k}}^{n_w} \alpha_{k'} \boldsymbol{d}^{k'}.$$

将其代入公式 (B.24)，我们立即得到

$$\alpha_{k'} \boldsymbol{d}^{k'\top} \boldsymbol{H} \boldsymbol{d}^{k'} = 0 \quad \text{for } k' \neq k$$

并且，由于 $\boldsymbol{H}$ 是正定的，

$$\alpha_{k'} = 0 \quad \text{for } k' \neq k.$$

这个假设导致了矛盾，因此 $\boldsymbol{d}^k$ 确实是线性无关的。因此，共轭方向构成了整个权重空间的一个（非正交的）向量基。

在寻找全局最小值的过程中，假设我们从任意点 $\boldsymbol{w}^1$ 开始，并将指向全局最小值的向量 $\boldsymbol{w}^* - \boldsymbol{w}^1$ 表示为基向量 $\boldsymbol{d}^k$ 的线性组合：

$$\boldsymbol{w}^* - \boldsymbol{w}^1 = \sum_{k=1}^{n_w} \alpha_k \boldsymbol{d}^k. \tag{B.25}$$

进一步，定义

$$\boldsymbol{w}^k = \boldsymbol{w}^1 + \sum_{\ell=1}^{k-1} \alpha_{\ell} \boldsymbol{d}^{\ell} \tag{B.26}$$

*可以证明这样的集合总是存在的；例如，参见 Bishop (1995)。

并将公式 (B.25) 分解为 $n_w$ 步：

$$\boldsymbol{w}^{k+1} = \boldsymbol{w}^k + \alpha_k \boldsymbol{d}^k, \quad k = 1 \dots n_w. \tag{B.27}$$

在第 $k$ 步，搜索从点 $\boldsymbol{w}^k$ 开始，并沿着共轭方向 $\boldsymbol{d}^k$ 前进距离 $\alpha_k$。经过 $n_w$ 个这样的步骤后，就到达了全局最小值 $\boldsymbol{w}^*$，因为从公式 (B.25) 到 (B.27) 可以得出：

$$\boldsymbol{w}^* = \boldsymbol{w}^1 + \sum_{k=1}^{n_w} \alpha_k \boldsymbol{d}^k = \boldsymbol{w}^2 + \sum_{k=2}^{n_w} \alpha_k \boldsymbol{d}^k = \dots = \boldsymbol{w}^{n_w} + \alpha_{n_w} \boldsymbol{d}^{n_w} = \boldsymbol{w}^{n_w+1}.$$

我们通过左乘 $\boldsymbol{d}^{\ell \top} \boldsymbol{H}$ 从公式 (B.25) 得到必要的步长 $\alpha_k$：

$$\boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{w}^* - \boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{w}^1 = \sum_{k=1}^{n_w} \alpha_k \boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{d}^k.$$

根据公式 (B.23) 和 (B.24)，我们可以将其写为：

$$-\boldsymbol{d}^{\ell \top} (\boldsymbol{b} + \boldsymbol{H} \boldsymbol{w}^1) = \alpha_\ell \boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{d}^\ell,$$

因此，步长的显式公式为：

$$\alpha_\ell = -\frac{\boldsymbol{d}^{\ell \top} (\boldsymbol{b} + \boldsymbol{H} \boldsymbol{w}^1)}{\boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{d}^\ell}, \quad \ell = 1 \dots n_w.$$

但是，根据公式 (B.24) 和 (B.26)，

$$\boldsymbol{d}^{k \top} \boldsymbol{H} \boldsymbol{w}^k = \boldsymbol{d}^{k \top} \boldsymbol{H} \boldsymbol{w}^1 + 0,$$

因此，将索引 $k$ 替换为 $\ell$，

$$\boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{w}^\ell = \boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{w}^1.$$

因此步长为：

$$\alpha_\ell = -\frac{\boldsymbol{d}^{\ell \top} (\boldsymbol{b} + \boldsymbol{H} \boldsymbol{w}^\ell)}{\boldsymbol{d}^{\ell \top} \boldsymbol{H} \boldsymbol{d}^\ell}, \quad \ell = 1 \dots n_w.$$

最后，使用符号 $\mathbf{g}^\ell = \mathbf{g}(\boldsymbol{w}^\ell) = \boldsymbol{b} + \boldsymbol{H} \boldsymbol{w}^\ell$ 并将 $\ell \rightarrow k$ 代入，

$$\alpha_k = -\frac{\boldsymbol{d}^{k \top} \mathbf{g}^k}{\boldsymbol{d}^{k \top} \boldsymbol{H} \boldsymbol{d}^k}, \quad k = 1 \dots n_w. \tag{B.28}$$

在没有更好选择的情况下，我们可以选择第一个搜索方向沿着负局部梯度方向：

$$\boldsymbol{d}^1 = -\mathbf{g}^1 = -\frac{\partial}{\partial \boldsymbol{w}} E(\boldsymbol{w}^1).$$

（注意 $\boldsymbol{d}^1$ 不是单位向量。）我们根据公式 (B.28) 沿着这个方向移动距离

$$\alpha_1 = \frac{\boldsymbol{d}^{1\top} \boldsymbol{d}^1}{\boldsymbol{d}^{1\top} \boldsymbol{H} \boldsymbol{d}^1}$$

到达点 $\boldsymbol{w}^2$，在该点局部梯度 $\boldsymbol{g}^2$ 与 $\boldsymbol{d}^1$ 正交。然后我们将新的共轭搜索方向 $\boldsymbol{d}^2$ 选择为两者的线性组合：

$$\boldsymbol{d}^2 = -\boldsymbol{g}^2 + \beta_1 \boldsymbol{d}^1$$

或者，在第 $k$ 步，

$$\boldsymbol{d}^{k+1} = -\boldsymbol{g}^{k+1} + \beta_k \boldsymbol{d}^k. \tag{B.29}$$

我们通过左乘 $\boldsymbol{d}^{k\top} \boldsymbol{H}$ 从公式 (B.29) 和 (B.21) 得到系数 $\beta_k$：

$$0 = -\boldsymbol{d}^{k\top} \boldsymbol{H} \boldsymbol{g}^{k+1} + \beta_k \boldsymbol{d}^{k\top} \boldsymbol{H} \boldsymbol{d}^k,$$

由此得出：

$$\beta_k = \frac{\boldsymbol{g}^{k+1\top} \boldsymbol{H} \boldsymbol{d}^k}{\boldsymbol{d}^{k\top} \boldsymbol{H} \boldsymbol{d}^k}. \tag{B.30}$$

公式 (B.27 到 B.30) 构成了一个方法，从权重空间中的任意点 $\boldsymbol{w}^1$ 开始，恰好在 $n_w$ 步内找到二次函数 (公式 (B.22)) 的全局最小值。

### B.2.3 算法

现在回到非二次的神经网络代价函数 $E(\boldsymbol{w})$，我们将应用上述方法来最小化它。我们必须考虑两点。

首先，海森矩阵 $\boldsymbol{H}$ 既不是常数，也不是处处正定的。当 $\boldsymbol{H}$ 不是正定时，公式 (B.28) 可能导致沿着错误方向移动——分母可能为负。因此，我们用*以下公式替换公式 (B.28)：

$$\alpha_k = -\frac{\boldsymbol{d}^{k\top} \boldsymbol{g}^k}{\boldsymbol{d}^{k\top} \boldsymbol{H} \boldsymbol{d}^k + \lambda_k \|\boldsymbol{d}^k\|^2}, \quad k = 1 \dots n_w. \tag{B.31}$$

常数 $\lambda_k$ 应确保公式 (B.31) 中的分母始终为正。它在 $k = 1$ 时初始化为一个较小的数值。如果在第 $k$ 次迭代时确定

$$\delta_k := \boldsymbol{d}^{k\top} \boldsymbol{H} \boldsymbol{d}^k + \lambda_k \|\boldsymbol{d}^k\|^2 < 0,$$

*这对应于替换 $\boldsymbol{H} \rightarrow \boldsymbol{H} + \lambda_k \boldsymbol{I}$，其中 $\boldsymbol{I}$ 是单位矩阵。那么 $\lambda_k$ 将被更大的值 $\overline{\lambda}_k$ 替代，其计算公式为

$$\overline{\lambda}_k = 2\left(\lambda_k - \frac{\delta_k}{\|\boldsymbol{d}^k\|^2}\right). \tag{B.32}$$

这确保了方程 (B.31) 中的分母再次变为正数。请注意，$\lambda_k$ 的这种增加具有*减小*步长 $\alpha_k$ 的效果，这一点从方程 (B.31) 中可以明显看出。

其次，我们必须考虑代价函数偏离其局部二次近似的任何偏差。对于较大的步长 $\alpha_k$，这种偏差是预料之中的。作为衡量 $E(\boldsymbol{w})$ 沿所选步长方向*二次性*的指标，我们可以使用比率

$$\Delta_k = -\frac{2(E(\boldsymbol{w}^k) - E(\boldsymbol{w}^k + \alpha_k \boldsymbol{d}^k))}{\alpha_k \boldsymbol{d}^{k\top} \boldsymbol{g}^k}. \tag{B.33}$$

对于像方程 (B.22) 这样的严格二次函数，该量恰好为 1。因此，我们可以使用以下启发式方法：对于第 $k+1$ 次迭代

$$\begin{aligned} \text{如果 } \Delta_k > 3/4, \quad & \lambda_{k+1} := \lambda_k / 2 \\ \text{如果 } \Delta_k < 1/4, \quad & \lambda_{k+1} := 4\lambda_k \\ \text{否则}, \quad & \lambda_{k+1} := \lambda_k. \end{aligned}$$

换句话说，如果根据方程 (B.33) 的准则，局部二次近似看起来良好，那么步长可以增加（$\lambda_{k+1}$ 相对于 $\lambda_k$ 减小）。如果情况并非如此，则步长减小（$\lambda_{k+1}$ 增大）。

所有这些最终引导我们得到以下算法（Moeller, 1993）：

## 算法（缩放共轭梯度）

1.  用随机数初始化突触权重 $\boldsymbol{w}$，设置 $k = 0$，$\lambda = 0.001$ 和 $\boldsymbol{d} = -\boldsymbol{g} = -\partial E(\boldsymbol{w})/\partial \boldsymbol{w}$。
2.  设置 $\delta = \boldsymbol{d}^\top \boldsymbol{H} \boldsymbol{d} + \lambda \|\boldsymbol{d}\|^2$。如果 $\delta < 0$，则设置 $\lambda = 2(\lambda - \delta/\|\boldsymbol{d}\|^2)$ 和 $\delta = -\boldsymbol{d}^\top \boldsymbol{H} \boldsymbol{d}$。保存当前代价函数 $E1 = E(\boldsymbol{w})$。
3.  确定步长 $\alpha = -\boldsymbol{d}^\top \boldsymbol{g}/\delta$ 和新的突触权重 $\boldsymbol{w} = \boldsymbol{w} + \alpha \boldsymbol{d}$。
4.  计算二次性 $\Delta = -(E1 - E(\boldsymbol{w}))/(\alpha \boldsymbol{d}^\top \boldsymbol{g})$。如果 $\Delta < 1/4$，恢复旧权重：$\boldsymbol{w} = \boldsymbol{w} - \alpha \boldsymbol{d}$，设置 $\lambda = 4\lambda$，$\boldsymbol{d} = -\boldsymbol{g}$ 并转到步骤 2。
5.  设置 $k = k + 1$。如果 $\Delta > 3/4$，设置 $\lambda = \lambda/2$。
6.  确定新的局部梯度 $\boldsymbol{g} = \partial E(\boldsymbol{w})/\partial \boldsymbol{w}$ 和新的搜索方向 $\boldsymbol{d} = -\boldsymbol{g} + \beta \boldsymbol{d}$，其中，如果 $k \bmod n_w \neq 0$ 则 $\beta = \boldsymbol{g}^\top \boldsymbol{H} \boldsymbol{d}/(\boldsymbol{d}^\top \boldsymbol{H} \boldsymbol{d})$ 否则 $\beta = 0$。

清单 B.2：缩放共轭梯度训练（摘自模块 auxil.supervisedclass.py）。

```python
def train(self):
    try:
        cost = []
        costv = []
        w = np.concatenate((self._Wh.A.ravel(),
                            self._Wo.A.ravel()))
        nw = len(w)
        g = self.gradient()
        d = -g
        k = 0
        lam = 0.001
        while k < self._epochs:
            d2=np.sum(d*d)                    # d^2
            dTHd=np.sum(self.rop(d).A*d)# d^T.H.d
            delta = dTHd + lam*d2
            if delta < 0:
                lam = 2*(lam-delta/d2)
                delta = -dTHd
            E1 = self.cost()                  # E(w)
            dTg = np.sum(d*g)                 # d^T.g
            alpha = -dTg/delta
            dw = alpha*d
            w += dw
            self._Wh = np.mat(np.reshape(
                w[0:self._L*(self._N+1)],
                (self._N+1,self._L)))
            self._Wo = np.mat(np.reshape(
                w[self._L*(self._N+1)::],
                (self._L+1,self._K)))
            E2 = self.cost()                  # E(w+dw)
            Ddelta = -2*(E1-E2)/(alpha*dTg)
```

7.  如果 $E(w)$ 足够小，则停止，否则转到步骤 2。

关于此算法的一些说明：

1.  整数 $k$ 计算总迭代次数。每当 $k$ mod $n_w = 0$ 时，恰好执行了 $n_w$ 次权重更新，并且真正二次函数的最小值应该已经达到。这被视为一个良好的阶段，此时应重新开始沿负局部梯度 $-g$ 搜索，而不是继续沿当前共轭方向 $d$ 搜索。人们预计近似误差会逐渐破坏共轭方向的确定，而“重新开始”旨在抵消这一点。

清单 B.3：缩放共轭梯度训练（续）。

```python
        if Ddelta < 0.25:
            w -= dw                # undo
            self._Wh = np.mat(np.reshape(
                w[0:self._L*(self._N+1)],
                (self._N+1,self._L)))
            self._Wo = np.mat(np.reshape(
                w[self._L*(self._N+1):],
                (self._L+1,self._K)))
            lam *= 4.0        # decrease step
            if lam > 1e20:  # step too small
                k = self._epochs   # give up
            else:            # else
                d = -g       # restart
        else:
            k += 1
            cost.append(E1)
            costv.append(self.costv())
            if Ddelta > 0.75:
                lam /= 2.0
            g = self.gradient()
            if k % nw == 0:
                beta = 0.0
            else:
                beta = np.sum(
                    self.rop(g).A*d)/dTHd
            d = beta*d - g
    return (cost,costv)
except Exception as e:
    print ('Error: %s'%e)
    return None
```

2.  每当二次性条件不满足时，即每当 $\Delta < 1/4$ 时，最后一次权重更新被取消，搜索再次沿 $-\mathbf{g}$ 重新开始。
3.  由于 Hessian 矩阵仅以 $\mathbf{d}^\top \mathbf{H}$ 和 $\mathbf{g}^\top \mathbf{H}$ 的形式出现，因此可以使用 $R$-算子方法高效地确定这些量。

清单 B.2 和 B.3 展示了 Python 模块 auxil.supervisedclass.py 中实现缩放共轭梯度算法的训练方法。

## B.3 扩展卡尔曼滤波器训练

在本节中，附录 A 中描述的递归线性回归方法将应用于训练图 6.10 的前馈神经网络。在这种情况下，合适的代价函数是二次函数，方程 (6.30)，或者更具体地说，其局部版本

$$E(\nu) = \frac{1}{2}\|\ell(\nu) - \boldsymbol{m}(\nu)\|^2; \quad (\text{B.34})$$

然而，我们的算法也将最小化交叉熵代价函数，这一点将在后面提到。

我们首先考虑一个孤立神经元的训练过程。图 B.2 描绘了在呈现第 $\nu$ 个训练对 $(\boldsymbol{g}(\nu), \ell(\nu))$ 期间网络中的一个输出神经元。该神经元从隐藏层接收其输入（输入向量 $\boldsymbol{n}(\nu)$）并生成 soft-max 输出信号

$$m_k(\nu) = \frac{e^{\boldsymbol{w}_k^{o\top}(\nu)\boldsymbol{n}(\nu)}}{\sum_{k'=1}^K e^{\boldsymbol{w}_{k'}^{o\top}(\nu)\boldsymbol{n}(\nu)}},$$

对于 $k = 1 \dots K$，将其与期望输出 $\ell_k(\nu)$ 进行比较。很容易证明，$m_k$ 对 $\boldsymbol{w}_k^o$ 的微分得到

$$\frac{\partial}{\partial \boldsymbol{w}_k^o} m_k(\nu) = m_k(\nu)(1 - m_k(\nu))\boldsymbol{n}(\nu) \quad (\text{B.35})$$

对 $\boldsymbol{n}$ 的微分得到

$$\frac{\partial}{\partial \boldsymbol{n}} m_k(\nu) = m_k(\nu)(1 - m_k(\nu))\boldsymbol{w}_k^o(\nu). \quad (\text{B.36})$$

### B.3.1 线性化

我们将暂时去掉 $\boldsymbol{w}_k^o$、$m_k$ 和 $\ell_k$ 上的索引，将它们简单地写为 $\boldsymbol{w}$、$m$ 和 $\ell$。其他 $K-1$ 个输出神经元的权重向量被认为是固定的，因此 $m$ 可以被认为是仅关于 $\boldsymbol{w}$ 的函数：

$$m(\nu) = m(\boldsymbol{w}(\nu)^\top \boldsymbol{n}(\nu)).$$

权重向量 $\boldsymbol{w}(\nu)$ 是对孤立输出神经元所需突触权重向量的近似，该近似是在训练过程中，在呈现了前 $\nu$ 个带标签的训练观测值后得到的。通过对 $\boldsymbol{w}(\nu)$ 点进行一阶泰勒展开，可以得到 $m(\nu + 1)$ 的线性近似：

$$m(\nu + 1) \approx m(\boldsymbol{w}(\nu)^\top \boldsymbol{n}(\nu + 1)) + \left( \frac{\partial}{\partial \boldsymbol{w}} m(\boldsymbol{w}(\nu)^\top \boldsymbol{n}(\nu + 1)) \right)^\top (\boldsymbol{w} - \boldsymbol{w}(\nu)).$$

根据公式 (B.35)，我们有

$$m(\nu + 1) \approx \hat{m}(\nu + 1) + \hat{m}(\nu + 1)(1 - \hat{m}(\nu + 1))\boldsymbol{n}(\nu + 1)^\top (\boldsymbol{w} - \boldsymbol{w}(\nu)), \quad (\text{B.37})$$

其中 $\hat{m}(\nu + 1)$ 由下式给出

$$\hat{m}(\nu + 1) = m(\boldsymbol{w}(\nu)^\top \boldsymbol{n}(\nu + 1)).$$

符号“^”表示该信号是根据下一个（即第 $\nu+1$ 个）训练输入计算的，但使用的是当前（即第 $\nu$ 个）权重。根据*线性化输入*的定义

$$\boldsymbol{a}(\nu) = \hat{m}(\nu)(1 - \hat{m}(\nu))\boldsymbol{n}(\nu)^\top, \quad (\text{B.38})$$

我们可以将公式 (B.37) 写成如下形式

$$m(\nu + 1) \approx \boldsymbol{a}(\nu + 1)\boldsymbol{w} + [\hat{m}(\nu + 1) - \boldsymbol{a}(\nu + 1)\boldsymbol{w}(\nu)].$$

方括号中的项——在一阶近似下——是由于神经元输出信号*不是*简单地与 $\boldsymbol{w}$ 呈线性关系而产生的误差。如果我们完全忽略它，那么就得到*线性化*的神经元输出信号

$$m(\nu + 1) = \boldsymbol{a}(\nu + 1)\boldsymbol{w}.$$

注意，$\boldsymbol{a}$ 在公式 (B.38) 中被定义为行向量。为了计算突触权重向量 $\boldsymbol{w}$，我们现在可以应用附录 A 中推导的递归线性回归理论。我们只需将参数向量 $\boldsymbol{w}$ 与突触权重向量对应，将 $y$ 与期望输出 $\ell$ 对应，将观测值 $\boldsymbol{x}(\nu + 1)^T$ 与 $\boldsymbol{a}(\nu + 1)$ 对应。于是我们得到最小二乘问题

$$\begin{pmatrix} \boldsymbol{\ell}_\nu \\ \ell(\nu + 1) \end{pmatrix} = \begin{pmatrix} \mathcal{A}_\nu \\ \boldsymbol{a}(\nu + 1) \end{pmatrix} \boldsymbol{w} + \boldsymbol{R}_{\nu+1};$$

参见公式 (A.5)。用于递归求解此问题的卡尔曼滤波器方程保持不变：

$$\begin{aligned} \boldsymbol{\Sigma}(\nu + 1) &= [\boldsymbol{I} - \boldsymbol{K}(\nu + 1)\boldsymbol{a}(\nu + 1)]\boldsymbol{\Sigma}(\nu) \\ \boldsymbol{K}(\nu + 1) &= \boldsymbol{\Sigma}(\nu)\boldsymbol{a}(\nu + 1)^\top [\boldsymbol{a}(\nu + 1)\boldsymbol{\Sigma}(\nu)\boldsymbol{a}(\nu + 1)^\top + 1]^{-1}, \end{aligned} \quad (\text{B.39})$$

**图 B.3**
使用卡尔曼滤波器确定孤立神经元的突触权重。

而参数向量的递归表达式，即公式 (A.8)，可以通过将神经元输出的线性近似 $\boldsymbol{a}(\nu+1)\boldsymbol{w}(\nu)$ 替换为第 $\nu+1$ 个训练观测值的实际输出 $\hat{m}(\nu+1)$ 来进行改进，因此我们有

$$\boldsymbol{w}(\nu+1) = \boldsymbol{w}(\nu) + \boldsymbol{K}(\nu+1)[\ell(\nu+1) - \hat{m}(\nu+1)]. \tag{B.40}$$

### B.3.2 算法

$\boldsymbol{w}$ 的递归计算如图 B.3 所示。输入是当前权重向量 $\boldsymbol{w}(\nu)$、其协方差矩阵 $\boldsymbol{\Sigma}_{\nu}$，以及通过网络传播下一个输入观测值 $\boldsymbol{g}(\nu+1)$ 得到的隐藏层输出向量 $\boldsymbol{n}(\nu+1)$。根据公式 (B.38) 确定线性化输入 $\boldsymbol{a}(\nu+1)$ 后，使用公式 (B.39) 计算卡尔曼增益 $\boldsymbol{K}_{\nu+1}$ 和新的协方差矩阵 $\boldsymbol{\Sigma}_{\nu+1}$。最后，根据公式 (B.40) 更新权重以得到 $\boldsymbol{w}(\nu+1)$，并重复此过程。

为了使我们的符号对输出神经元更明确，我们进行如下替换

$$\begin{aligned}
\ell(\nu) &\rightarrow \ell_k(\nu) \\
\boldsymbol{w}(\nu) &\rightarrow \boldsymbol{w}_k^o(\nu) \\
\hat{m}(\nu+1) &\rightarrow m_k\left(\boldsymbol{w}_k^{o\top}(\nu)\boldsymbol{n}(\nu+1)\right) \\
\boldsymbol{a}(\nu+1) &\rightarrow \boldsymbol{a}_k^o(\nu+1) = \hat{m}_k(\nu+1)(1 - \hat{m}_k(\nu+1))\boldsymbol{n}(\nu+1)^\top \\
\boldsymbol{K}(\nu) &\rightarrow \boldsymbol{K}_k^o(\nu) \\
\boldsymbol{\Sigma}(\nu) &\rightarrow \boldsymbol{\Sigma}_k^o(\nu),
\end{aligned}$$

其中 $k=1\dots K$。那么公式 (B.40) 变为

$$\boldsymbol{w}_k^o(\nu+1) = \boldsymbol{w}_k^o(\nu) + \boldsymbol{K}_k^o(\nu+1)[\ell_k(\nu+1) - \hat{m}_k(\nu+1)], \quad k=1\dots K. \tag{B.41}$$

回顾我们希望最小化局部二次代价函数，即公式 (B.34)，注意公式 (B.41) 中方括号内的表达式实际上是 $E(\nu)$ 对神经元输出信号的负导数，即

$$\ell_k(\nu+1) - m_k(\nu+1) = -\frac{\partial E(\nu+1)}{\partial m_k(\nu+1)},$$

因此公式 (B.41) 可以表示为

$$\boldsymbol{w}_k^o(\nu+1) = \boldsymbol{w}_k^o(\nu) - \boldsymbol{K}_k^o(\nu+1) \left[ \frac{\partial E(\nu+1)}{\partial m_k(\nu+1)} \right]_{\hat{m}_k(\nu+1)} . \qquad (\text{B.42})$$

有了这个观察，我们可以转向考虑隐藏神经元，进行如下替换

$$\begin{aligned} \boldsymbol{w}(\nu) &\to \boldsymbol{w}_j^h(\nu) \\ \hat{m}(\nu+1) &\to \hat{n}_j(\nu+1) = f\left(\boldsymbol{w}_j^{h\top}(\nu)\boldsymbol{g}(\nu+1)\right) \\ \boldsymbol{a}(\nu+1) &\to \boldsymbol{a}_j^h(\nu+1) = \hat{n}_j(\nu+1)(1 - \hat{n}_j(\nu+1))\boldsymbol{g}(\nu+1)^\top \\ \boldsymbol{K}(\nu) &\to \boldsymbol{K}_j^h(\nu) \\ \boldsymbol{\Sigma}(\nu) &\to \boldsymbol{\Sigma}_j^h(\nu), \end{aligned}$$

其中 $j = 1 \dots L$。那么，类似于公式 (B.42)，第 $j$ 个隐藏神经元权重向量的更新方程为

$$\boldsymbol{w}_j^h(\nu+1) = \boldsymbol{w}_j^h(\nu) - \boldsymbol{K}_j^h(\nu+1) \left[ \frac{\partial E(\nu+1)}{\partial n_j(\nu+1)} \right]_{\hat{n}_j(\nu+1)} . \qquad (\text{B.43})$$

为了得到公式 (B.43) 中的偏导数，我们对代价函数公式 (B.34) 求导，应用链式法则：

$$\frac{\partial E(\nu+1)}{\partial n_j(\nu+1)} = -\sum_{k=1}^K (\ell_k(\nu+1) - m_k(\nu+1)) \frac{\partial m_k(\nu+1)}{\partial n_j(\nu+1)}.$$

根据公式 (B.36)，注意到 $(\boldsymbol{w}_k^o)_j = W_{jk}^o$，我们有

$$\frac{\partial m_k(\nu+1)}{\partial n_j(\nu+1)} = m_k(\nu+1)(1 - m_k(\nu+1))W_{jk}^o(\nu+1).$$

结合最后两个方程，

$$\frac{\partial E(\nu+1)}{\partial n_j(\nu+1)} = -\sum_{k=1}^K (\ell_k(\nu+1) - m_k(\nu+1)) m_k(\nu+1)(1 - m_k(\nu+1))W_{jk}^o(\nu+1),$$

我们可以更简洁地写成

$$\frac{\partial E(\nu+1)}{\partial n_j(\nu+1)} = -\boldsymbol{W}_{j,\cdot}^o(\nu+1)\boldsymbol{\beta}^o(\nu+1), \qquad (\text{B.44})$$

扩展卡尔曼滤波器训练

483

**图 B.4**
代价函数最小化比较。左：使用反向传播训练，右：使用扩展卡尔曼滤波器训练。

其中 $\boldsymbol{W}_{j\cdot}^o$ 是输出层权重矩阵的第 $j$ 行（注意！），并且

$\beta^o(\nu + 1) = (\ell(\nu + 1) - \boldsymbol{m}(\nu + 1)) \cdot \boldsymbol{m}(\nu + 1) \cdot (\mathbf{1} - \boldsymbol{m}(\nu + 1))$。

因此，第 $j$ 个隐藏神经元权重的正确更新关系为

$\boldsymbol{w}_j^h(\nu + 1) = \boldsymbol{w}_j^h(\nu) + \boldsymbol{K}_j^h(\nu + 1)[\boldsymbol{W}_{j\cdot}^o(\nu + 1)\beta^o(\nu + 1)]$. (B.45)

除了协方差矩阵 $\boldsymbol{\Sigma}_j^h(0)$、$\boldsymbol{\Sigma}_k^o(0)$ 的初始化外，卡尔曼训练过程没有任何可调参数。初始协方差矩阵简单地取为与相应单位矩阵成比例：

$\boldsymbol{\Sigma}_j^h(0) = Z\boldsymbol{I}^h$, $\boldsymbol{\Sigma}_k^o(0) = Z\boldsymbol{I}^o$, $Z \gg 1$, $j = 1 \dots L$, $k = 1 \dots K$。

其中 $I^h$ 是 $(N + 1) \times (N + 1)$ 单位矩阵，$I^o$ 是 $(L + 1) \times (L + 1)$ 单位矩阵。我们选择 $Z = 100$，并得到以下算法：

### 算法（卡尔曼滤波器训练）

1.  设置 $\nu = 0$, $\boldsymbol{\Sigma}_j^h(0) = 100\boldsymbol{I}^h$, $j = 1 \dots L$, $\boldsymbol{\Sigma}_k^o(0) = 100\boldsymbol{I}^o$, $k = 1 \dots K$，并用随机数初始化突触权重矩阵 $\boldsymbol{W}^h(0)$ 和 $\boldsymbol{W}^o(0)$。
2.  选择一个训练对 $(\boldsymbol{g}(\nu + 1), \ell(\nu + 1))$ 并确定隐藏层输出向量

$\hat{\boldsymbol{n}}(\nu + 1) = \left( f\left( \boldsymbol{W}^h(\nu)^{\top} \boldsymbol{g}(\nu + 1) \right) \right)$,以及相应的量

$$\boldsymbol{a}_j^h(\nu+1) = \hat{n}_j(\nu+1)(1 - \hat{n}_j(\nu+1))\boldsymbol{g}(\nu+1)^\top, \quad j=1\dots L,$$
$$\hat{m}_k(\nu+1) = m_k\left(\boldsymbol{w}_k^{o\top}(\nu)\hat{\boldsymbol{n}}(\nu+1)\right)$$
$$\boldsymbol{a}_k^o(\nu+1) = \hat{m}_k(\nu+1)(1 - \hat{m}_k(\nu+1))\hat{\boldsymbol{n}}(\nu+1)^\top, \quad k=1\dots K$$

以及

$$\beta^o(\nu+1) = (\boldsymbol{\ell}(\nu+1) - \hat{\boldsymbol{m}}(\nu+1)) \cdot \hat{\boldsymbol{m}}(\nu+1) \cdot (\mathbf{1} - \hat{\boldsymbol{m}}(\nu+1)).$$

3. 根据以下公式确定所有神经元的卡尔曼增益：

$$\boldsymbol{K}_k^o(\nu+1) = \boldsymbol{\Sigma}_k^o(\nu)\boldsymbol{a}_k^o(\nu+1)^\top\left[\boldsymbol{a}_k^o(\nu+1)\boldsymbol{\Sigma}_k^o(\nu)\boldsymbol{a}_k^o(\nu+1)^\top + 1\right]^{-1},$$
$$\quad k=1\dots K$$
$$\boldsymbol{K}_j^h(\nu+1) = \boldsymbol{\Sigma}_j^h(\nu)\boldsymbol{a}_j^h(\nu+1)^\top\left[\boldsymbol{a}_j^h(\nu+1)\boldsymbol{\Sigma}_j^h(\nu)\boldsymbol{a}_j^h(\nu+1)^\top + 1\right]^{-1},$$
$$\quad j=1\dots L$$

4. 更新突触权重矩阵：

$$\boldsymbol{w}_k^o(\nu+1) = \boldsymbol{w}_k^o(\nu) + \boldsymbol{K}_k^o(\nu+1)[\boldsymbol{\ell}_k(\nu+1) - \hat{m}_k(\nu+1)], \quad k=1\dots K$$
$$\boldsymbol{w}_j^h(\nu+1) = \boldsymbol{w}_j^h(\nu) + \boldsymbol{K}_j^h(\nu+1)\left[\boldsymbol{W}_{j,\cdot}^o(\nu+1)\beta^o(\nu+1)\right], \quad j=1\dots L.$$

5. 确定新的协方差矩阵：

$$\boldsymbol{\Sigma}_k^o(\nu+1) = \left[\boldsymbol{I}^o - \boldsymbol{K}_k^o(\nu+1)\boldsymbol{a}_k^o(\nu+1)\right]\boldsymbol{\Sigma}_k^o(\nu), \quad k=1\dots K$$
$$\boldsymbol{\Sigma}_j^h(\nu+1) = \left[\boldsymbol{I}^h - \boldsymbol{K}_j^h(\nu+1)\boldsymbol{a}_j^h(\nu+1)\right]\boldsymbol{\Sigma}_j^h(\nu), \quad j=1\dots L.$$

6. 如果总体代价函数（公式 (6.30)）足够小，则停止；否则，令 $\nu = \nu + 1$ 并返回步骤 2。

该方法最初由 Shah 和 Palmieri (1990) 提出，他们称之为*多重扩展卡尔曼算法* (MEKA)，并由 Haykin (1994) 进行了详细阐述。其 Python 实现在 `Ffnekf` 类中，可以从 Python 模块 `auxil.supervisedclass.py` 导入；参见附录 C。反向传播和扩展卡尔曼滤波训练的代价函数在图 B.4 中进行了比较。尽管两种方法都使用随机训练，但卡尔曼滤波的效率要高得多。

> *多重*，因为该算法应用于多个神经元；形容词*扩展*则表征了通过使用一阶泰勒展开来线性化非线性模型的卡尔曼滤波方法。

## C

## 软件

本附录提供了本书配套软件的安装说明。它还提供了用于说明文中讨论的各种算法和方法的所有脚本的文档链接，以及练习题的解答。

## C.1 安装

目前使用该软件最简单的方法是在你的主机操作系统上通过 Docker 容器运行它。为此，你只需要免费提供的 Docker 运行时。它可以轻松安装在 Linux、Mac 和 Windows 上，参见

https://docs.docker.com

安装 Docker 后，使用以下命令拉取并运行容器：

```
docker run -d -p 8888:8888 \
    -v <path-to-crc5imagery>:/home/imagery/ --name=crc5 \
    mort/crc5docker
```

这会将主机目录 `crc5imagery` 映射到容器目录

```
/home/imagery/
```

并在分离模式下以名称 `crc5` 运行容器。运行脚本处理文中讨论的图像文件需要 imagery 目录。有关如何访问压缩的 `crc5imagery` 目录的说明，请参阅 GitHub 仓库上的 README

https://github.com/mortcanty/CRC5Docker

将你的浏览器指向 http://localhost:8888 以查看 JupyterLab 主页。打开一个 notebook 即可开始工作。使用以下命令停止：

```
docker stop crc5
```

使用以下命令重新启动：

```
docker start crc5
```

对于 LLM 爱好者，可以拉取并运行一个实验性的 RAG（检索增强生成）版本的 Docker 容器：

```
docker run -d -p 8888:8888 -p 7860:7860 \
    -v <path-to-crc5imagery>:/home/imagery/ --name=crc5_rag \
    mort/crc5docker_rag
```

该版本包含一个额外的 JupyterLab notebook，用于非正式地查询教科书内容。由于 LLM 是在本地运行的，响应时间非常慢（几分钟）。

## C.2 命令行实用程序

这里我们介绍 Docker 容器中一些有用的命令行实用程序。它们可以通过在 Jupyter notebook 界面中打开本地终端来运行；对于不需要从 stdin 获取额外输入的 gdal 实用程序，也可以直接在输入单元格中通过在命令前添加 "!" 来运行。

### C.2.1 gdal

一组实用程序随 GDAL（地理空间数据抽象库）一起自动安装。完整列表和文档请参见

https://gdal.org/programs/index.html

在输入单元格中输入：

```
!<utility name> [OPTIONS] <inputs>
```

示例：读取并显示 LANDSAT 7 ETM+ 图像的统计信息。如果图像中未存储统计信息，则强制计算。

```
!gdalinfo -stats imagery/LE7_20010626
```

### C.2.2 earthengine

Google Earth Engine 命令行界面允许对 Earth Engine 资产和任务进行各种操作并提供相关信息。示例：向你的 Docker 容器添加身份验证信息。从 notebook 主页打开本地终端并输入：

```
!earthengine authenticate
```

然后按照说明操作。更常见的是，你会在 Jupyter notebook Python 环境中进行身份验证和初始化：

```
import ee
ee.Authenticate()
ee.Initialize()
```

### C.2.3 ipcluster

启动/停止并行处理集群，参见

https://github.com/ipython/ipyparallel

示例：在 Jupyter notebook 单元格中启动四个 IPython 引擎，并将它们与 Jupyter 内核分离，以便运行其他单元格。打开一个 notebook 单元格并输入：

```
!ipcluster start -n 4 --daemonize
```

## C.3 源代码和文档

对于希望编程实现练习中给出的示例，或修改/改进随书附带的更广泛脚本的读者，源代码可在以下地址获取：

https://github.com/mortcanty/CRC5Docker

其中包含用于构建本地版本 Docker 镜像的 Dockerfile。该仓库还提供了 /home/scripts 目录中各个脚本以及 /home/auxil 目录中部分实用程序的详细文档：

https://github.com/mortcanty/CRC5Docker/python_scripts.pdf

所有脚本都是面向命令行的，并在 Jupyter notebook 界面的上下文中进行了文档说明。

如果你想完全避免使用 Docker 容器，可以克隆整个 GitHub 仓库并创建一个 Python 虚拟环境，将其命名为 venvcrc5。使用 Dockerfile 作为安装必要实用程序的指南。

## C.4 习题解答

每章后的部分习题解答也可在仓库中以 pdf 格式获取：

https://github.com/mortcanty/CRC5Docker/solutions.pdf

## 数学符号

| 符号 | 描述 |
| :--- | :--- |
| $X$ | 随机变量 |
| $x$ | $X$ 的实现值，观测值 |
| $\boldsymbol{X}$ | 随机（列）向量 |
| $\boldsymbol{x}$ | $\boldsymbol{X}$ 的实现值（向量观测值） |
| $\mathcal{X}$ | $\boldsymbol{X}$ 的数据设计矩阵 |
| $G, g, \boldsymbol{G}, \boldsymbol{g}, \mathcal{G}$ | 同上，表示像素灰度值 |
| $\kappa$ | 有效核函数 |
| $\boldsymbol{\mathcal{K}}$ | 核矩阵，元素为 $\kappa(\boldsymbol{x}, \boldsymbol{x}')$ |
| $\boldsymbol{x}^\top$ | 向量 $\boldsymbol{x}$ 的转置形式（行向量） |
| $\|\boldsymbol{x}\|$ | $\boldsymbol{x}$ 的长度或（2-）范数 |
| $\boldsymbol{x}^\top \boldsymbol{y}$ | 两个向量的内积（标量） |
| $\boldsymbol{x} \cdot \boldsymbol{y}$ | Hadamard（逐分量）乘积 |
| $\boldsymbol{x}\boldsymbol{y}^\top$ | 两个向量的外积（矩阵） |
| $\boldsymbol{C}$ | 随机矩阵 |
| $\boldsymbol{c}$ | $\boldsymbol{C}$ 的实现值 |
| $\boldsymbol{x}^\top \boldsymbol{C} \boldsymbol{y}$ | 二次型（标量） |
| $|\boldsymbol{C}|$ | $\boldsymbol{C}$ 的行列式 |
| $\mathrm{tr}(\boldsymbol{C})$ | $\boldsymbol{C}$ 的迹 |
| $\boldsymbol{I}$ | 单位矩阵 |
| $\boldsymbol{0}$ | 零列向量 |
| $\boldsymbol{1}$ | 全1列向量 |
| $\boldsymbol{\Lambda}$ | $\mathrm{Diag}(\lambda_1 \dots \lambda_N)$（特征值对角矩阵） |
| $\frac{\partial f(\boldsymbol{x})}{\partial \boldsymbol{x}}$ | $f(\boldsymbol{x})$ 对向量 $\boldsymbol{x}$ 的偏导数 |
| $f(\boldsymbol{x})|_{\boldsymbol{x}=\boldsymbol{x}^*}$ | $f(\boldsymbol{x})$ 在 $\boldsymbol{x} = \boldsymbol{x}^*$ 处的值 |
| $\mathrm{i}$ | $\sqrt{-1}$ |
| $|z|$ | 实数或复数 $z$ 的绝对值 |
| $z^*$ | 复数 $z$ 的复共轭 |
| $\boldsymbol{Z}^\dagger$ | 复向量或矩阵 $\boldsymbol{Z}$ 的厄米共轭 |
| $\Omega$ | 概率论中的样本空间 |
| $\mathrm{Pr}(A \mid B)$ | 事件 $A$ 在事件 $B$ 条件下的概率 |
| $P(x)$ | 随机变量 $X$ 的分布函数 |
| $P(\boldsymbol{x})$ | 随机向量 $\boldsymbol{X}$ 的联合分布函数 |
| $p(x)$ | $X$ 的概率密度函数 |
| $p(\boldsymbol{x})$ | $\boldsymbol{X}$ 的联合概率密度函数 |
| $\mathcal{P}$ | $P$ 值 |
| $\langle X \rangle, \mu$ | 均值（或期望值） |

## 数学符号

| 符号 | 描述 |
| :--- | :--- |
| $\text{var}(X)$, $\sigma^2$ | 方差 |
| $\langle \boldsymbol{X} \rangle$, $\boldsymbol{\mu}$ | 均值向量 |
| $\boldsymbol{\Sigma}$ | 方差-协方差矩阵 |
| $\hat{\boldsymbol{\mu}}$, $\hat{\boldsymbol{\Sigma}}$ | $\boldsymbol{\mu}$, $\boldsymbol{\Sigma}$ 的最大似然估计 |
| $\Phi(x)$ | 标准正态概率分布函数 |
| $\phi(x)$ | 标准正态概率密度函数 |
| $p_{\chi^2; n}(x)$ | 自由度为 $n$ 的卡方密度函数 |
| $p_{t; n}(x)$ | 自由度为 $n$ 的学生t密度函数 |
| $p_{f; m, n}(x)$ | 自由度为 $m$ 和 $n$ 的 $F$ 密度函数 |
| $p_{\mathcal{W}}(\boldsymbol{x}, m)$ | 自由度为 $m$ 的威沙特分布 |
| $p_{\mathcal{W}_{\mathbb{C}}}(\boldsymbol{x}, m)$ | 自由度为 $m$ 的复威沙特分布 |
| $(\hat{x}(0), \hat{x}(1) \dots)$ | 数组 $(x(0), x(1) \dots)$ 的离散傅里叶变换 |
| $\boldsymbol{x} * \boldsymbol{y}$ | 向量 $\boldsymbol{x}$ 和 $\boldsymbol{y}$ 的离散卷积 |
| $\langle \phi, \psi \rangle$ | 函数 $\phi$ 和 $\psi$ 的内积 $\int \phi(x) \psi(x) dx$ |
| $\mathcal{N}_i$ | 第 $i$ 个像素的邻域 |
| $\{x \mid f(x)\}$ | 满足条件 $f(x)$ 的元素 $x$ 的集合 |
| $\mathcal{K}$ | 类别标签集合 $\{1 \dots K\}$ |
| $\boldsymbol{\ell}$ | 类别标签的向量表示 |
| $u \in U$ | $u$ 是集合 $U$ 的一个元素 |
| $U \otimes V$ | 笛卡尔积集合 |
| $V \subset U$ | $V$ 是集合 $U$ 的（真）子集 |
| $\arg \max_x f(x)$ | 使 $f(x)$ 最大化的 $x$ 的集合 |
| $f : A \mapsto B$ | 将集合 $A$ 映射到集合 $B$ 的函数 $f$ |
| $\mathbb{R}$ | 实数集 |
| $\mathbb{Z}$ | 整数集 |
| $=:$ | 按定义相等 |
| $\square$ | 证明结束 |

## 参考文献

Aanaes, H., Sveinsson, J. R., Nielsen, A. A., Bovith, T., and Benediktsson, A. (2008). 基于模型的卫星图像融合。*IEEE Transactions on Geoscience and Remote Sensing*, 46(5):1336–1346.

Aboufadel, E. and Schlicker, S. (1999). *Discovering Wavelets*. J. Wiley and Sons.

Abrams, M., Hook, S., and Ramachandran, B. (1999). ASTER用户手册。技术报告，喷气推进实验室和加州理工学院。

Aiazzi, B., Alparone, L., Baronti, S., and Garzelli, A. (2002). 基于过采样多分辨率分析的上下文驱动高空间和光谱分辨率图像融合。*IEEE Transactions on Geoscience and Remote Sensing*, 40(10):2300–2312.

Amro, I., Mateos, J., Vega, M., et al. (2011). 多光谱图像全色锐化的经典方法与新趋势综述。*EURASIP Journal on Advances in Signal Processing*, 79. https://doi.org/10.1186/1687-6180-2011-79.

Anderson, T. W. (2003). *An Introduction to Multivariate Statistical Analysis*. Wiley Series in Probability and Statistics, third edition.

Anfinsen, S., Doulgeris, A., and Eltoft, T. (2009a). 极化合成孔径雷达图像中等效视数的估计。*IEEE Transactions on Geoscience and Remote Sensing*, 47(11):3795–3809.

Anfinsen, S., Eltoft, T., and Doulgeris, A. (2009b). 极化SAR数据的松弛威沙特模型。见 *Proc. PolinSAR, 4th International Workshop on Science and Applications of SAR Polarimetry and Polarimetric Interferometry*, 意大利弗拉斯卡蒂。

Beisl, U. (2001). *Correction of Bidirectional Effects in Imaging Spectrometer Data*. Remote Sensing Laboratories, Remote Sensing Series 37, Department of Geography, University of Zurich.

Bellman, R. (1961). *Adaptive Control Processes, A Guided Tour*. Princeton University Press.

Belousov, A. I., Verzakov, S. A., and von Frese, J. (2002). 一种具有最优泛化性能的灵活分类方法：支持向量机。*Chemometrics and Intelligent Laboratory Systems*, 64:15–25.

Bilbo, C. M. (1989). Statistisk analyse af relationer mellem alternative antistoftracere. 硕士论文，信息学与数学建模，丹麦技术大学，灵比。丹麦语。

Bishop, C. M. (1995). *Neural Networks for Pattern Recognition*. Oxford University Press.

Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.

Bishop, Y. M. M., Feinberg, E. E., and Holland, P. W. (1975). *Discrete Multivariate Analysis, Theory and Practice*. Cambridge Press.

Box, G. E. P. (1949). 一类似然准则的通用分布理论。*Biometrika*, 36:317–346.

Bradley, A. P. (2003). 离散小波变换中的平移不变性。见 Sun, C., Talbot, H., Ourselin, S., and Adriaansen, T., 编辑, *Proc. VIIth Digital Image Computing: Techniques and Applications*, 页码 29–38.

Breiman, L. (1996). Bagging predictors. *Machine Learning*, 24(2):123–140.

Breiman, L. (2001). Xception: Deep learning with depthwise separable convolutions. *Computer Vision and Pattern Recognition*. https://doi.org/10.48550/arXiv.1610.02357.

Bridle, J. S. (1990). 前馈分类输出的概率解释及其与统计模式识别的关系。见 Soulié, F. F. and Hérault, J., 编辑, *Neurocomputing: Algorithms, Architectures and Applications*, 页码 227–236. Springer.

Bruzzone, L. and Prieto, D. F. (2000). 差异图像的自动分析用于无监督变化检测。*IEEE Transactions on Pattern Analysis and Machine Intelligence*, 11(4):1171–1182.

Canny, J. (1986). 边缘检测的计算方法。*IEEE Transactions on Pattern Analysis and Machine Intelligence*, 8(6):679–699.

Canty, M. J. (2009). 提升快速神经网络用于监督土地覆盖分类。*Computers and Geosciences*, 35:1280–1295.

Canty, M. J. (2014). CRCENVI: ENVI/IDL scripts for Image Analysis, Classification and Change Detection in Remote Sensing. https://mortcanty.github.io/CRCENVI/.

Canty, M. J. and Nielsen, A. A. (2006). 多光谱卫星图像变化的可视化与无监督分类。*International Journal of Remote Sensing*, 27(18):3961–3975. Internet http://www.imm.dtu.dk/pubdb/p.php?3389.

Canty, M. J. and Nielsen, A. A. (2008). 使用迭代加权MAD变换对多时相卫星图像进行自动辐射归一化。*Remote Sensing of Environment*, 112(3):1025–1036. Internet http://www.imm.dtu.dk/pubdb/p.php?5362.

Canty, M. J., Nielsen, A. A., Conradsen, K., and Skriver, H. (2019). 在Google Earth Engine上对Sentinel-1时间序列进行变化统计分析。*Remote Sensing*, 12(1):46.

Canty, M. J., Nielsen, A. A., and Schmidt, M. (2004). 多时相卫星图像的自动辐射归一化。*Remote Sensing of Environment*, 91(3-4):441–451. Internet http://www.imm.dtu.dk/pubdb/p.php?2815.

Canty, M. J., Nielsen, A. A., Skriver, H., and Conradsen, K. (2020). 基于威沙特的极化SAR图像自适应时间滤波。*Remote Sensing*, 12(15):2454.

Canty, M. J. and Niesllen, A. A. (2012). 多变量变化检测的线性与核方法。*Computers and Geosciences*, 38:107–114.

Chollet, F. (2017). Random forests. *Machine Learning*, 45:5–321.

Cohen, J. (1960). 名义量表的一致性系数。*Educational and Psychological Measurement*, 20:37–46.

Comaniciu, D. and Meer, P. (2002). 均值漂移：一种鲁棒的特征空间分析方法。*IEEE Transactions on Pattern Analysis and Machine Intelligence*, 24(5):603–619.

Congalton, R. G. and Green, K. (1999). *Assessing the Accuracy of Remotely Sensed Data: Principles and Practices*. Lewis Publishers.

Conradsen, K., Nielsen, A. A., Schou, J., and Skriver, H. (2003). 复威沙特分布中的一个检验统计量及其在极化SAR数据变化检测中的应用。*IEEE Transactions on Geoscience and Remote Sensing*, 41(1):3–19. Internet http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=1219.

Conradsen, K., Nielsen, A. A., and Skriver, H. (2016). 确定极化SAR数据时间序列中的变化点。*IEEE Transactions on Geoscience and Remote Sensing*, 54(5):3007–3024.

Conradsen, K., Nielsen, A. A., and Skriver, H. (2024). 块对角协方差矩阵PolSAR数据中的综合变化检测，以模拟和Sentinel-1数据为例。*IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing*, 17:16359–16376.

Coppin, P., Jonckheere, I., Nackaerts, K., and Muys, B. (2004). 生态系统监测中的数字变化检测方法：综述。*International Journal of Remote Sensing*, 25(9):1565–1596.

## 参考文献

Cristianini, N. and Shawe-Taylor, J. (2000). *支持向量机及其他基于核的学习方法*. 剑桥大学出版社.

Daubechies, I. (1988). 紧支撑小波的正交基. *纯粹与应用数学通讯*, 41:909–996.

Dhillon, I., Guan, Y., and Kulis, B. (2005). 核K均值、谱聚类和图划分的统一视图. 技术报告 UTCS TR-04-25, 德克萨斯大学奥斯汀分校.

Dietterich, T. G. (1998). 比较监督分类学习算法的近似统计检验. *神经计算*, 10(7):1895–1923.

Du, Y., Teillet, P. M., and Cihlar, J. (2002). 用于土地覆盖变化检测的多时相高分辨率图像辐射归一化与质量控制. *环境遥感*, 82:123–134.

Duda, R. O. and Hart, P. E. (1973). *模式分类与场景分析*. J. Wiley and Sons.

Duda, R. O., Hart, P. E., and Stork, D. G. (2001). *模式分类*. Wiley Interscience, 第二版.

Duda, T. and Canty, M. J. (2002). 卫星图像的无监督分类：选择一个好的算法. *国际遥感杂志*, 23(11):2193–2212.

Dunn, J. C. (1973). ISODATA过程的模糊近亲及其在检测紧凑、良好分离聚类中的应用. *控制论杂志*, PAM1-1:32–57.

Fahlman, S. E. and LeBiere, C. (1990). 级联相关学习架构. 载于 Touertzky, D. S., 编辑, *神经信息处理系统进展 2*, 第524–532页. Morgan Kaufmann.

Fanning, D. W. (2000). *IDL编程技术*. Fanning Software Consulting.

Fraley, C. (1996). 基于模型的高斯层次聚类算法. 技术报告 311, 华盛顿大学统计系, 西雅图.

Freund, J. E. (1992). *数理统计*. Prentice-Hall, 第五版.

Freund, Y. and Shapire, R. E. (1996). 使用一种新提升算法的实验. 载于 *第十三届国际机器学习会议论文集*, 第148–156页. Morgan Kaufmann.

Freund, Y. and Shapire, R. E. (1997). 在线学习的决策理论推广及其在提升中的应用. *计算机与系统科学杂志*, 55:119–139.

Fukunaga, K. (1990). *统计模式识别导论*. Academic Press, 第二版.

Fukunaga, K. and Hostetler, L. D. (1975). 密度函数梯度的估计及其在模式识别中的应用. *IEEE信息论汇刊*, IT-21:32–40.

Galloy, M. (2011). *现代IDL，IDL编程指南*. M. Galloy. 互联网 http://michaelgalloy.com/.

Gath, I. and Geva, A. B. (1989). 无监督最优模糊聚类. *IEEE模式分析与机器智能汇刊*, 3(3): 773–781.

Géron, A. (2017). *使用Scikit-Learn和TensorFlow进行机器学习实战，第二版*. O'Reilly.

Géron, A. (2023). *使用Scikit-Learn和TensorFlow进行机器学习实战，第三版*. O'Reilly.

Gonzalez, R. C. and Woods, R. E. (2017). *数字图像处理*. Pearson India.

Goodman, J. W. (1984). 激光散斑图样的统计特性. 载于 Dainty, J. C., 编辑, *激光散斑及相关现象*, 第9–75页. Springer.

Goodman, N. R. (1963). 基于某种多元复高斯分布的统计分析（导论）. *数理统计年鉴*, 34:152–177.

Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Tau, D., and Moore, R. (2017). Google Earth Engine：面向所有人的行星尺度地理空间分析. *环境遥感*. https://doi.org/10.1016/j.rse.2017.06.031.

Green, A. A., Berman, M., Switzer, P., and Craig, M. D. (1988). 一种按图像质量排序多光谱数据的变换及其对噪声去除的意义. *IEEE地球科学与遥感汇刊*, 26(1):65–74.

Groß, M. H. and Seibert, F. (1993). 使用神经网络可视化多维图像数据集. *视觉计算机*, 10:145–159.

Gumley, L. E. (2002). *实用IDL编程*. Morgan Kaufmann.

Haberächer, P. (1995). *数字图像处理与模式识别实践*. Carl Hanser Verlag.

Harris, C. and Stephens, M. (1988). 一种结合角点和边缘的检测器. 载于 *第四届Alvey视觉会议论文集*, 第147–151页.

Harsanyi, J. C. (1993). *高光谱图像序列中亚像元光谱特征的检测与分类*. 博士论文, 马里兰大学, 116页.

Harsanyi, J. C. and Chang, C.-I. (1994). 高光谱图像分类与降维：一种正交子空间投影方法. *IEEE地球科学与遥感汇刊*, 32(4):779–785.

Hayken, S. (1994). *神经网络：综合基础*. Macmillan.

Hertz, J., Krogh, A., and Palmer, R. G. (1991). *神经计算理论导论*. Addison-Wesley.

Hilger, K. B. (2001). *多元数据的探索性分析*. 博士论文, IMM-PHD-2001-89, 丹麦技术大学.

Hilger, K. B. and Nielsen, A. A. (2000). 通过抑制不需要的光谱来定位变化检测研究的输入数据. 载于 *遥感与图像分析技术用于修订地形数据库研讨会论文集*, KMS, 国家测量与地籍局, 哥本哈根, 丹麦, 2000年2月.

Hotelling, H. (1936). 两组变量之间的关系. *生物统计学*, 28:321–377.

Hu, M. K. (1962). 基于矩不变量的视觉模式识别. *IEEE信息论汇刊*, IT-8:179–187.

Huang, B., Lu, K., N. A., Khalel, A., Tarabalka, Y., Malof, J., Boulch, A., LeSaux, B., and Collins, L. (2018). 大规模语义分类：Inria航空图像标注基准第一年成果. 载于 *IGARSS 2018 - IEEE国际地球科学与遥感研讨会*, 2018年7月, 西班牙瓦伦西亚. 第1-4页.

Jensen, J. R. (2005). *数字图像分析导论：遥感视角*. Prentice Hall.

Jensen, J. R. (2018). *数字图像分析导论：遥感视角，第四版*. Pearson India.

Kendall, M. and Stuart, A. (1979). *高级统计理论*, 第2卷. Charles Griffen & Company Limited, 第四版.

Kohonen, T. (1989). *自组织与联想记忆*. Springer.

Kraskov, A., Stoegbauer, H., and Grassberger, P. (2004). 估计互信息. *物理评论E*, 69(066138):1–16.

Kruse, F. A., Lefkoff, A. B., Boardman, J. B., Heidebrecht, K. B., Shapiro, A. T., Barloon, P. J., and Goetz, A. F. H. (1993). 光谱图像处理系统（SIPS），成像光谱仪数据的交互式可视化与分析. *环境遥感*, 44:145–163.

Kurz, F., Charmette, B., Suri, S., Rosenbaum, D., Spangler, M., Leonhardt, A., Bachleitner, M., Stätter, R., and Reinartz, P. (2007). 使用机载广角数码相机系统进行自动交通监测以估算行程时间. 载于 Stilla, U., Mayer, H., Rottensteiner, F., Heipke, C., and Hinz, S., 编辑, *摄影测量图像分析*. 国际摄影测量、遥感与空间信息科学档案 PIA07, 德国慕尼黑.

Kwon, H. and Nasrabadi, N. M. (2005). 核RX算法：一种用于高光谱图像的线性异常检测器. *IEEE地球科学与遥感汇刊*, 43(2):388–397.

Lang, H. R. and Welch, R. (1999). ASTER数字高程模型的算法理论基础文档. 技术报告, 喷气推进实验室和佐治亚大学.

Langtangen, H. P. (2009). *计算科学Python脚本*. Springer.

LeCun, Yann and Cortes, Corinna and Burges, C. J. (2010). MNIST手写数字数据库. ATT Labs [在线], 2.

Lee, J.-S., Grunes, M. R., and de Grandi, G. (1999). 极化SAR散斑滤波及其对分类的影响. *IEEE地球科学与遥感汇刊*, 37(5):2363–2373.

Lee, J.-S., Grunes, M. R., and Kwok, R. (1994). 基于复Wishart分布的多视极化SAR图像分类. *国际遥感杂志*, 15(11):2299–2311.

Li, H., Manjunath, B. S., and Mitra, S. K. (1995). 一种基于轮廓的多传感器图像配准方法. *IEEE图像处理汇刊*, 4(3):320–334.

Li, S. Z. (2001). *图像分析中的马尔可夫随机场建模*. 计算机科学工作台. Springer, 第二版.

Liao, X. and Pawlak, M. (1996). 关于基于矩的图像分析. *IEEE模式分析与机器智能汇刊*, 18(3):254–266.

Lowe, D. G. (2004). 基于尺度不变关键点的独特图像特征. *国际计算机视觉杂志*, 60:91–110. https://doi.org/10.1023/B:VISI.0000029664.99615.94.

## 参考文献

Maas, S. J. and Rajan, N. (2010). 使用散点图匹配进行图像数字数据的归一化与转换。*Remote Sensing*, 2(7):1644–1661.

Mallat, S. G. (1989). 多分辨率信号分解理论：小波表示。*IEEE Transactions on Pattern Analysis and Machine Intelligence*, 11(7):674–693.

Mardia, K. V., Kent, J. T., and Bibby, J. M. (1979). *多元分析*. Academic Press.

Masters, T. (1995). *神经网络高级算法，C++源码手册*. J. Wiley and Sons.

Mather, P. and Koch, M. (2010). *遥感图像计算机处理：导论*. Wiley, 第四版.

Milman, A. S. (1999). *遥感数学原理*. Sleeping Bear Press.

Moeller, M. F. (1993). 用于快速监督学习的缩放共轭梯度算法。*Neural Networks*, 6:525–533.

Müller, K.-R., Mika, S., Rätsch, G., Tsuda, K., and Schölkopf, B. (2001). 基于核的学习算法导论。*IEEE Transactions on Neural Networks*, 12(2):181–202.

Muro, J., Canty, M. J., K.Conradsen, Huettich, C., Nielsen, A. A., Skriver, H., Strauch, A., Thonfeld, F., and Menz, G. (2016). 使用Sentinel-1时间序列进行湿地短期变化检测。*Remote Sensing*, 8(10):795 开放获取 DOI:[10.3390/rs8100795](https://doi.org/10.3390/rs8100795).

Murphey, Y. L., Chen, Z., and Guo, H. (2001). 使用AdaBoost的神经学习。载于*Proceedings. IJCNN'01. International Joint Conference on Neural Networks*, 第2卷, 页1037–1042.

Mustard, J. F. and Sunshine, J. M. (1999). 地球科学光谱分析：使用遥感数据的研究。载于Rencz, A., 编辑, *遥感手册*, 页251–307. J. Wiley and Sons, 第二版.

Nielsen, A. A. (2001). 光谱混合分析：多光谱和高光谱数据中的线性与半参数完全及迭代部分解混。*Journal of Mathematical Imaging and Vision*, 15:17–37.

Nielsen, A. A. (2007). 用于多光谱和高光谱数据变化检测的正则化迭代加权MAD方法。*IEEE Transactions on Image Processing*, 16(2):463–478. 网络 [http://www.imm.dtu.dk/pubdb/p.php?4695](http://www.imm.dtu.dk/pubdb/p.php?4695).

Nielsen, A. A. (2020). 基于矩阵的快速计算极化SAR数据特征值和Loewner序。*IEEE Geoscience and Remote Sensing Letters*, 17(10):1727–1731.

Nielsen, A. A. and Canty, M. J. (2008). 用于变化检测的核主成分分析。载于*SPIE Europe Remote Sensing Conference, Cardiff, Great Britain, 15-18 September*, 第7109卷.

Nielsen, A. A., Canty, M. J., Skriver, H., and Conradsen, K. (2017). 多时相双极化Sentinel-1数据中的变化检测。载于*Proceedings of the IEEE International Geoscience and Remote Sensing Symposium, IGARSS, Fort Worth Texas*, 页3901–3904.

Nielsen, A. A., Conradsen, K., and Simpson, J. J. (1998). 多光谱双时相图像数据中的多元变化检测（MAD）和MAF后处理：变化检测研究的新方法。*Remote Sensing of Environment*, 64:1–19. 网络 http://www.imm.dtu.dk/pubdb/p.php?1220.

Nielsen, A. A., Skriver, H., and Conradsen, K. (2020). Sentinel-1和Radarsat-2数据中检测到的变化的Loewner序和方向。*IEEE Geoscience and Remote Sensing Letters (Early Access June 2019)*, 17(2):242–246. http://doi.org/10.1109/LGRS.2019.2918636.

Núnez, J., Otazu, X., Fors, O., Prades, A., Palà, V., and Arbiol, R. (1999). 基于多分辨率的加性小波分解图像融合。*IEEE Transactions on Geoscience and Remote Sensing*, 37(3):1204–1211.

Oliver, C. and Quegan, S. (2004). *理解合成孔径雷达图像*. SciTech.

Palubinskas, G. (1998). 使用熵的K-means聚类算法。载于*SPIE European Symposium on Remote Sensing, Conference on Image and Signal Processing for Remote Sensing, September, Barcelona*, 第3500卷, 页63–71.

Parelius, E. J. (2023). 多光谱遥感图像变化检测深度学习方法综述。*Remote Sensing*, 15(8).

Patefield, W. M. (1977). 线性函数问题中的信息矩阵。*Journal of the Royal Statistical Society, Series C*, 26:69–70.

Philpot, W. and Ansty, T. (2013). 伪不变特征的解析描述。*IEEE Transactions on Geoscience and Remote Sensing*, 51(4):2016–2021.

Pitz, W. and Miller, D. (2010). TerraSAR-X卫星。*IEEE Transactions on Geoscience and Remote Sensing*, 48(2):615–622.

Polikar, R. (2006). 决策中的基于集成的系统。*IEEE Circuits and Systems Magazine*, 2006年第三季度.

Press, W. H., Teukolsky, S. A., Vetterling, W. T., and Flannery, B. P. (2002). *C++数值算法*. Cambridge University Press, 第二版.

Price, D., Knerr, S., Personnaz, L., and Dreyfus, G. (1995). 具有概率输出的成对神经网络分类器。载于Fischler, M. A. and Firschein, O., 编辑, *Neural Information Processing Systems*, 页1109–1116. MIT Press.

Prokop, R. J. and Reeves, A. P. (1992). 基于矩的无遮挡物体表示与识别技术综述。*Graphical Models and Image Processing*, 54(5):438–460.

Quam, L. H. (1987). 层次化扭曲立体。载于Fischler, M. A. and Firschein, O., 编辑, *Readings in Computer Vision*, 页80–86. Morgan Kaufmann.

Radke, R. J., Andra, S., Al-Kofahi, O., and Roysam, B. (2005). 图像变化检测算法：系统性综述。*IEEE Transactions on Image Processing*, 14(4):294–307.

Rall, L. B. (1981). 自动微分：技术与应用。*Lecture Notes in Computer Science*, Springer, 120.

Ranchin, T. and Wald, L. (2000). 高空间与光谱分辨率图像融合：ARSIS概念及其实施。*Photogrammetric Engineering and Remote Sensing*, 66(1):49–61.

Reddy, B. S. and Chatterji, B. N. (1996). 基于FFT的平移、旋转和尺度不变图像配准技术。*IEEE Transactions on Image Processing*, 5(8):1266–1271.

Redner, R. A. and Walker, H. F. (1984). 混合密度、最大似然和EM算法。*SIAM Review*, 26(2):195–239.

Reed, I. S. and Yu, X. (1990). 具有未知光谱分布的光学模式的自适应多波段CFAR检测。*IEEE Transactions on Acoustics, Speech, and Signal Processing*, 38(10):1760–1770.

Riano, D., Chuvieco, E., Salas, J., and Aguado, I. (2003). LANDSAT-TM数据中用于植被类型制图的不同地形校正评估。*IEEE Transactions on Geoscience and Remote Sensing*, 41(5):1056–1061.

Richards, J. A. (2009). *成像雷达遥感*. Springer.

Richards, J. A. (2012). *遥感数字图像分析：导论*. Springer.

Ripley, B. D. (1996). *模式识别与神经网络*. Cambridge University Press.

Schaum, A. and Stocker, A. (1997). 光谱选择性目标检测。载于*Proceedings of the International Symposium on Spectral Sensing Research*.

Schölkopf, B., Smola, A., and Müller, K.-R. (1998). 作为核特征值问题的非线性成分分析。*Neural Computation*, 10(5):1299–1319.

Schott, J. R., Salvaggio, C., and Volchok, W. J. (1988). 使用伪不变特征的辐射场景归一化。*Remote Sensing of Environment*, 26:1–16.

Schowengerdt, R. A. (1997). *遥感，图像处理模型与方法*. Academic Press.

Schowengerdt, R. A. (2006). *遥感，图像处理模型与方法*. Academic Press, 第二版.

Schroeder, T. A., Cohen, W. B., Song, C., Canty, M. J., and Zhiqiang, Y. (2006). Landsat数据辐射定标用于俄勒冈州西部早期演替森林模式表征。*Remote Sensing of Environment*, 103(1):16–26.

Schwenk, H. and Bengio, Y. (2000). 提升神经网络。*Neural Computation*, 12(8):1869–1887.

Settle, J. J. (1996). 光谱解混与子空间投影的关系。*IEEE Transactions on Geoscience and Remote Sensing*, 34(4):1045–1046.

Shah, S. and Palmieri, F. (1990). MEKA：一种用于训练前馈神经网络的快速局部算法。*Proceedings of the International Joint Conference on Neural Networks, San Diego*, I(3):41–46.

Shawe-Taylor, J. and Cristianini, N. (2004). *模式分析的核方法*. Cambridge University Press.

Shekarforoush, H., Berthod, M., and Zerubia, J. (1995). 通过估计互功率谱的多相分解进行亚像素图像配准。技术报告2707, Institut National de Recherche en Informatique et en Automatique (INRIA).

Siegel, S. S. (1965). *行为科学非参数统计*. McGraw-Hill.

Singh, A. (1989). 使用遥感数据的数字变化检测技术。*International Journal of Remote Sensing*, 10(6):989–1002.

## 参考文献

Solem, J. E. (2012). *Programming Computer Vision with Python*. O'Reilly.

Strang, G. (1989). Wavelets and dilation equations: A brief introduction. *SIAM Review*, 31(4):614–627.

Strang, G. and Nguyen, T. (1997). *Wavelets and Filter Banks*. Wellesley-Cambridge Press, second edition.

Stuckens, J., Coppin, P. R., and Bauer, M. E. (2000). Integrating contextual information with per-pixel classification for improved land cover classification. *Remote Sensing of Environment*, 71(2):82–96.

Sulsoft (2003). AsterDTM 2.0 installation and user's guide. Technical report, SulSoft Ltd, Porto Alegre, Brazil.

Tao, C. V. and Hu, Y. (2001). A comprehensive study of the rational function model for photogrammetric processing. *Photogrammetric Engineering and Remote Sensing*, 67(12):1347–1357.

Teague, M. (1980). Image analysis by the general theory of moments. *Journal of the Optical Society of America*, 70(8):920–930.

Teillet, P. M., Guindon, B., and Goodenough, D. G. (1982). On the slope-aspect correction of multispectral scanner data. *Canadian Journal of Remote Sensing*, 8(2):84–106.

Theiler, U. and Matsekh, A. M. (2009). Total least squares for anomalous change detection. Technical report LA-UR-10-01285, Los Alamos National Laboratory.

Tondewad, P. S. and Dale, M. P. (2020). Remote sensing image registration methodology: Review and discussion. *Procedia Computer Science*, 171:2390–2399. https://doi.org/10.1016/j.procs.2020.04.259.

Tran, T. N., Wehrens, R., and Buydens, L. M. C. (2005). Clustering multispectral images: A tutorial. *Chemometrics and Intelligent Laboratory Systems*, 77:3–17.

Tsai, V. J. D. (1982). Evaluation of multiresolution image fusion algorithms. In *Proceedings of the International Symposium on Remote Sensing of Arid and Semi-Arid Lands*, Cairo, Egypt, pages 599–616.

van Niel, T. G., McVicar, T. R., and Datt, B. (2005). On the relationship between training sample size and data dimensionality: Monte Carlo analysis of broadband multi-temporal classification. *Remote Sensing of Environment*, 98(4):468–480.

von Luxburg, U. (2006). A tutorial on spectral clustering. Technical report TR-149, Max-Planck-Institut für biologische Kybernetik.

Vrabel, J. (1996). Multispectral imagery band sharpening study. *Photogrammetric Engineering and Remote Sensing*, 62(9):1075–1083.

Wang, Z. and Bovik, A. C. (2002). A universal image quality index. *IEEE Signal Processing Letters*, 9(3):81–84.

Weiss, S. M. and Kulikowski, C. A. (1991). *Computer Systems That Learn*. Morgan Kaufmann.

Welch, R. and Ahlers, W. (1987). Merging multiresolution SPOT HRV and LANDSAT TM data. *Photogrammetric Engineering and Remote Sensing*, 53(3):301–303.

Westra, E. (2013). *Python Geospatial Development (2nd edition)*. Packt Publishing.

Wiemker, R. (1997). An iterative spectral-spatial Bayesian labeling approach for unsupervised robust change detection on remotely sensed multispectral imagery. In *Proceedings of the 7th International Conference on Computer Analysis of Images and Patterns*, volume LCNS 1296, pages 263–370.

Winkler, G. (1995). *Image Analysis, Random Fields and Dynamic Monte Carlo Methods*. Applications of Mathematics. Springer.

Wu, T.-F., Lin, C.-J., and Weng, R. C. (2004). Probability estimates for multi-class classification by pairwise coupling. *Journal of Machine Learning Research*, 5:975–1005.

Xie, H., Hicks, N., Keller, G. R., Huang, H., and Kreinovich, V. (2003). An ENVI/IDL implementation of the FFT-based algorithm for automatic image registration. *Computers and Geosciences*, 29:1045–1055.

Yang, X. and Lo, C. P. (2000). Relative radiometric normalization performance for change detection from multi-date satellite images. *Photogrammetric Engineering and Remote Sensing*, 66(8):967–980.

Yocky, D. A. (1996). Artifacts in wavelet image merging. *Optical Engineering*, 35(7):2094–2101.

Zhu, X. X., Tuia, D., Mou, L., Xia, G.-S., Zhang, L., Xu, F., and Fraundorfer, F. (2017). Deep learning in remote sensing. *IEEE Geoscience and Remote Sensing Magazine*, December:8–36.

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 索引

后验概率, 58, 231
先验概率, 58
à trous 小波变换, 181
精度评估, 293, 298, 317
自适应提升 (AdaBoost), 306
自适应时域斑点滤波器 (ATSF), 430
加性噪声, 112
仿射变换, 201
凝聚层次聚类, 365
算法
- AdaBoost, 308, 461
- AdaBoost.M1, 310
- 凝聚层次聚类 (HCL), 366
- 反向传播, 259
- 期望最大化, 370
- 扩展 K-means (EKM), 362
- 扩展卡尔曼滤波器, 481, 483
- 模糊 K-means (FKM), 368
- 模糊最大似然估计 (FMLE), 370
- ISODATA, 355
- 迭代重加权 MAD, 409
- K-means, 355
- 核 RX, 327
- 均值漂移分割, 387
- 基于记忆的, 151
- 感知器, 270, 286
- 概率标签松弛 (PLR), 292
- 金字塔, 139
- RX, 324
- 缩放共轭梯度, 476
- 自组织映射 (SOM), 383
- 序列最小优化 (SMO), 278
- 随机梯度下降 (SGD), 259
- 非归一化谱聚类, 390
混叠, 85
沿轨立体图像, 205
备择假设, 60
异常变化检测, 405
异常检测, 324
人工神经元, 251
坡向 (地形), 210
ASTER, 1
AsterDTM, 209
传感器处辐射亮度, 4
自动微分, 266
AVIRIS 平台, 318
反向传播, 231
装袋法, 306, 346
贝叶斯误差, 234
贝叶斯定理, 58, 196, 352, 369
贝塔函数, 43
Bhattacharyya 界, 236
Bhattacharyya 距离, 237
偏置输入, 251
双向反射分布函数 (BRDF), 212
BIL 交错格式, 5
双线性插值, 225
二元决策树, 312
二项式系数, 33
BIP 交错格式, 5
自助法, 302
Brent 方法, 247
BSQ 交错格式, 5
巴特沃斯滤波器, 156
C-校正, 212
相机模型, 202
Canny 边缘检测器, 167
典型相关分析 (CCA), 405
典型相关, 406
典型变量, 406
CART, 314
CART 算法, 314
级联算法, 98
级联相关, 268
中心化
- 核矩阵的中心化, 148
中心极限定理, 40
链码, 220
变化检测
- 异常, 324
- 决策阈值, 396
- 迭代 PCA, 400
- 核 PCA, 402
- 多变量变化检测 (MAD), 404
- NDVI 差值, 398
- 后处理, 415
- 分类后比较, 398
- 预处理, 396
- 比值法, 397
- 顺序综合检验, 425, 428, 430
- 非监督分类, 415
特征方程, 17
Chernoff 界, 235
卡方分布, 42, 304
Cholesky 分解, 114, 408, 451
类别标签, 242
分类, 58
- 监督, 60, 231
- 非监督, 60, 351
团势, 155, 378
团, 153, 378
聚类, 351
决定系数, 68
紧支撑, 96
兼容性度量, 291
竞争学习, 382
复矩阵, 455
复数, 8, 454
复向量, 455
条件概率, 57
置信区间, 48
混淆矩阵, 296
共轭方向, 471
约束能量最小化, 348
约束最大(最小)化, 24
列联表, 296
轮廓匹配, 221
凸函数, 81
卷积, 127
- 二维卷积, 131
- 卷积核, 128
- 填充, 128
- 环绕误差, 129
卷积定理, 128
卷积神经网络 (CNN), 331
- 池化层, 333
- 感受野, 332
角点检测, 166
相关性, 38
相关矩阵, 39
- 无偏估计, 52
余弦校正, 211
协方差, 38
协方差矩阵, 15, 28, 38
- 加权, 54
交叉熵损失函数, 258
- 局部, 259
互功率谱, 217
交叉验证, 244, 299, 302
三次卷积, 225
维度灾难, 250
数据矩阵, 16, 52
- 列中心化, 52
Daubechies D4 小波
- 细化系数, 102
- 尺度函数, 100
- 自相似性, 103
去相关拉伸, 226
抽取, 138
深度学习神经网络 (DNN), 265
δ 函数, 86
数字高程模型 (DEM), 204
数字值, 4
膨胀方程, 97
离散小波变换, 88, 227
- 作为一维滤波器组, 136
- 作为二维滤波器组, 141
- 用于图像融合, 179
- 用于多分辨率聚类, 376
判别函数, 239, 250
视差, 206
下采样, 138
对偶参数, 73
双极化 SAR, 9
对偶向量, 112
对偶性, 72, 110
早停法, 269
特征分解, 20
特征值问题, 17
特征值, 17
特征向量, 17
端元, 319
- 本征, 322
分类器集成, 305
熵, 73, 361
- 条件熵, 75
- 微分熵, 75
ENVI 标准图像格式, 7
核线段, 206
训练周期, 264
等效视数 (ENL), 187
- 估计, 188, 189
欧拉定理, 455
EuroSAT 图像数据集, 334
期望最大化 (EM) 算法, 213, 370, 401, 418
期望值, 35
指数分布, 42
扩展 K-means, 361
扩展卡尔曼滤波器训练, 479
F 分布, 64, 422
因子分析, 109
远场近似, 8
快速小波变换, 139
可行域, 273
特征空间, 11, 323, 383
前馈神经网络 (FFN), 231
- 单层, 253
- 双层, 254
滤波器
- 三次 B 样条, 181
- 高通, 134, 161
- 频域滤波器, 134
- 高斯拉普拉斯 (LoG), 164, 220
- 低通, 132
- Roberts, 226
- Sobel, 162, 220
有限脉冲响应 (FIR) 滤波器, 128
第一类错误概率, 61

# 索引

费舍尔线性判别，125

傅里叶变换
- 连续，84
- 离散，84
- 离散逆，86
- 快速（FFT），86
- 平移性质，86
- 二维，86

全卷积神经网络（FCN），340

模糊超体积，373

模糊K均值（FKM），367

模糊最大似然估计（FMLE），370

伽马分布，41

伽马函数，41
- 不完全，42

高斯核分类，245

高斯混合模型，370

泛化，231，268

广义特征值问题，113

几何间隔
- 超平面的，272
- 观测值的，271

几何矩，171
- 不变，172

地理空间数据抽象库（GDAL），7
- 二进制文件，486
- 实用程序，210

GeoTIFF图像格式，6

吉布斯分布，154

吉布斯-马尔可夫随机场，152，154，377
- 齐次，155
- 各向同性，155

基尼不纯度，313

拟合优度，67

谷歌地球引擎（GEE），70，213，237，398
- 精度评估，298
- HSV全色锐化，178
- 迭代重加权MAD，418
- K均值聚类，357
- 朴素贝叶斯分类器，241
- 主成分分析，105
- Python API，9
- SAR变化检测，435
- SVM分类器，284
- 时间滤波，198

梯度下降，260

格拉姆矩阵，73，328

格拉姆-施密特正交化，454

地面控制点，216

地面采样距离（GSD），1，83

地面真值，242，351

哈尔小波
- 母小波，91
- 细化系数，97
- 尺度函数，89
- 标准基，90
- 小波基，92

哈达玛积，262

哈默斯利-克利福德定理，155

HDF-EOS图像格式，6

海森矩阵，24，74，465
- 计算，469

隐藏层，255

隐藏神经元，268

直方图均衡化，160

直方图匹配，159

Hu矩，172，221

高光谱图像，318

假设
- 复合，60
- 简单，60

假设检验，60，302
- 临界域，61
- 变化检验，410
- 非参数，303

滞后，169

光照校正，211

图像压缩，93

图像立方体，318

图像融合
- à trous，181，228，232
- Brovey，178
- DWT，179
- 格拉姆-施密特，179
- HSV，177
- PCA，179

图像金字塔，376

IMAGENET，336

指示函数，279，307

信息，73
- 互信息，76，216

内积空间，88，453
- 标准正交，453

输入空间，11

Inria航空成像标签，342

交并比（IoU），345

区间估计
- 误分类率，295

区间估计量，49

IPython
- 并行计算，198

雅可比矩阵，38

JavaScript对象表示法（JSON），106

杰弗里斯-马图西塔（J-M）距离，237，284

詹森不等式，81

联合密度函数，36

联合分布函数，36

Jupyter笔记本，8
- 小部件，438

K均值，151，355

卡尔曼滤波器，457

卡尔曼增益，457

卡帕系数，296，317
- 不确定性，296

卡鲁什-库恩-塔克（KKT）条件，274

Keras，266
- 函数式模型，336
- 序贯模型，332

核函数，73
- 高斯，147
- 齐次，147
- 多项式，158
- 二次，282
- RBF，147
- 有效，146

核K均值，358

核方法，145

核PCA，149

核替换，280

科霍宁自组织映射（SOM），382

库尔巴克-莱布勒散度，76，285，372

拉格朗日函数，25，74，103，273，368，412

拉格朗日乘子，25

朗伯表面，4，211

潜变量，371

学习率，260，383

让我们做个交易，79

似然函数，59

似然比检验，62，326，421，423，427

线性代数，11

线性回归，65
- 正交，65，442，458
- 递归，456，480
- 序贯，65

线性可分性，270，285

洛伊纳序，429

对数似然，59，353

逻辑激活函数，252
- 作为向量，255

查找表，159

损失函数，233

机器学习，231

MAD变量，406

马氏距离，237，285，326，370
- 核化，327

多数滤波，290

墨卡托投影地图，10

间隔，270

边缘密度，36

边缘密度函数，36

马尔可夫随机场（MRF），154

马尔可夫性条件，154

质量函数，33，293

匹配滤波器，347

矩阵，12
- 结合律，13
- 行列式，13
- 对角化，18
- 埃尔米特，29，455
- 单位，14
- 病态，20
- 逆，14
- 下（上）三角，451
- 乘法，12
- 标准正交，14
- 正定，15
- 奇异，15
- 方阵，13
- 对称，15
- 迹，15
- 转置，13

最大间隔超平面，272

最大*后验*分类器，233

最大自相关因子（MAF），118，415

最大似然，47

最大似然分类，239

最大似然估计，59

麦克尼马尔统计量，304

均值，35

均值漂移，386

基于记忆的分类器，250

最小噪声分离（MNF），112，322
- 使用PCA计算，115
- 特征值，116

误分类率，293

混合像元，319

MNIST，332

分布矩，35

动量，264

母小波，99

多分辨率分析，96，136

多视，184，187

多分辨率聚类，376

多扩展卡尔曼算法（MEKA），484

多元线性回归，68
- 不确定性，70

多元正态密度，50

多元变异函数，117

朴素贝叶斯分类器，240

最近邻重采样，225

邻域函数，290，384

邻域，152，290

神经网络，250，382

内曼-皮尔逊引理，61

噪声估计，120

噪声抑制，227

非参数分类模型，245

正规方程，69

原假设，60

奈奎斯特临界频率，84

综合检验，425

独热编码，242

OpenCV，166

定向超平面，251

正交分解定理，91，454

正交矩，176

正交子空间投影，347

正射校正，2，201

外积，13

过拟合，268

P值，61，411

全色锐化，176

视差，206

并行计算，265，300
- IPython引擎，300

参数分类模型，240

帕塞瓦尔公式，97

部分解混，347

分区密度，375

帕森窗口，245

面向路径，2

模式识别，231

保罗分解，189

PCIDSK图像格式，6

感知器，251

透视变换，201

像元纯度指数，323

点估计量，48

极化SAR，184
- 变化检测，420
- 分类，316
- 协方差表示，188

极化，3

后处理，289

功率谱，86

主轴，103

主成分分析（PCA），28，103，398，460
- 对偶解，110
- 图像压缩，107
- 图像重建，107
- 原始解，110
- 自监督，287

概率标签松弛（PLR），290

概率密度
- 指数，186

概率密度函数，33

概率分布，32
- 贝塔，43
- 二项，33，295
- 卡方，411，427
- 复威沙特，317，425
- 指数，34
- 伽马，422
- 高斯，39
- 正态，39
- 标准正态，39

生产者精度，297

临时均值，53

伪逆
- 数据矩阵，69，456
- 端元矩阵，322
- 对称奇异矩阵，21

金字塔表示，145

PyTorch，21，266

四极化SAR，8

二次代价函数，258，287

二次型，16

二次规划，274

四元性，476

R-算子，466

雷达散射截面，8

雷达测距，130

RADARSAT-2，189，435

辐射归一化，441
- 散点图匹配，442
- 使用MAD变换，442

随机森林，312，314，347

随机变量，31
- 复高斯，50
- 连续，33
- 离散，32，35
- 独立同分布，47

随机向量，36
- 复高斯，51

有理函数模型（RFM），202

瑞利商，118

互易性，9，188

修正线性单元（ReLU），266，331

细化系数，97

反射率，4，441

感兴趣区域（ROI），234

规则格网，152，351

正则化，72，412

重采样，223

残差，66，319

RGB立方体，177，384

岭回归，72
- 对偶解，73
- 原始解，72

行主序索引，5

RST变换，200

样本函数，46
- 向量，51

样本均值，40，46

样本空间，31

样本方差，46

采样定理，85

尺度不变性，412

缩放共轭梯度，265，470

第二类错误概率，61

二阶平稳性，117

语义分割，340

半参数模型，250

哨兵-1，9，432，435

可分性，234

形状文件，244

破碎，286

平移不变性，181

S形激活函数，252

相似变换，201

模拟退火，373
- 温度，373

奇异值分解（SVD），19

松弛变量，276

滑动地图显示，106，420

坡度（地形），210

软间隔约束，276

Softmax激活函数，257，260

软件安装，485

太阳方位角，211

太阳高度角，211

太阳入射角，211

Span图像，188

稀疏矩阵，95

空间自相关，118

空间聚类，377

空间变换，83

斑点滤波，192
- 伽马MAP滤波器，196
- MMSE滤波器，193，317
- 时间滤波器，198

斑点统计，184

光谱角制图，348

光谱变化向量分析，396

光谱分解，20

光谱库，319

光谱变换，83

光谱解混，319
- 无约束，322

驻点，23

统计独立性，37，50

统计显著性，61

立体成像，1，204

学生t分布，63

学生t统计量，303

平方和代价函数，351，354

支持向量机（SVM），231，270
- 两类，270
- 多类，279

支持向量，275

SUSAN边缘检测器，226

SWIR光谱波段，1

突触权重矩阵，253，383

综合滤波器组，141

合成孔径雷达（SAR），2，8
- 双极化，190
- 四极化，190
- 斑点，184

泰勒级数，23，480

TensorFlow，21，69，231，265，266

张量，21

TerraSAR-X，1

测试数据，234，242

测试程序，61

# 索引

检验统计量，61
渐近分布，65
全概率定理，57
热红外光谱波段，1
训练数据，234，302，351
迁移学习，334

向量，10
微分，22
内积，11
长度，11
线性相关性，17
范数，11

无偏估计量，46，51
无向图，153
UNet架构，340
通用横轴墨卡托投影（UTM），2

向量量化，383
向量空间，17，453
基，454

上采样，140
美国农业部NAIP影像，342
用户精度，298

可见光-近红外光谱波段，1
Voronoi划分，369

验证数据，268
VC维，286
方差，35

王-博维克质量指数，182
配准，223
小波系数，92
白化，115
Wishart分布，55
复数，56，189，229

Xception，335