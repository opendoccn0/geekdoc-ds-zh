# Python 信号处理：实用指南






![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_0_0.png)






献给我可爱的女儿 Eimaan

—Irshad Ahmad Ansari

献给我的父亲，已故的 Mahendra Bajaj，以及家人

—Varun Bajaj


## 前言

Python作为一种开源且流行的语言，吸引了大量的应用开发。信号处理在近期也取得了巨大的发展。大多数信号处理工作都围绕着最终硬件实现之前的模拟和测试展开。很多时候，基于代码的实现本身就足够了。这些实现利用云处理单元来提供更快、更高效的用户体验。Python已被开发为用于信号模拟、可视化、理解和处理的工具。这吸引了信号处理领域的大量新开发。Python和信号处理在许多应用开发中相辅相成。本书旨在借助Python语言的实际示例，探索信号处理领域。

有许多信号处理应用，如采集、传感、表示、理解、特征提取、分类、压缩等。实现不同的信号处理方法有标准的方式。信号处理已成为现代技术系统的支柱。几乎不可能在不使用信号处理概念的情况下开发任何系统。Python帮助开发者将不同的信号概念结合起来，用于实际系统。本书旨在通过信号处理和实践示例，向读者介绍Python的概念。本书计划包含代码引导的示例，以帮助读者深入理解该主题。

此外，本书首先关注Python和信号处理的基础知识，然后转向更高级的应用，如机器学习（ML）和该领域的研究途径。这个学术和新系统开发的领域正在迅速变化。Python是一个多方面的开发领域，包括信号处理、ML等概念。因此，本书的目标是汇集学术界和工业界的专业人士，展示他们使用Python支持的最新工作。本书的章节描述如下：

**第1章** 提出了一个从接收信号的原始I/Q样本中自动提取特征的通用模型，该模型进一步用于构建使用自动调制分类的智能无线系统，并在现代软件定义无线电中非常高效地出现。**第2章** 提供了一个两步假设检验过程，用于使用脑电图（EEG）信号比较患有智力和发展障碍的个体与典型发育对照组。**第3章** 演示了滤波器设计，并探索了使用时域滤波器和频率选择性滤波器对心电图（ECG）信号进行去噪的技术。**第4章** 介绍了Python库mne、numpy、scipy和pandas，用于预处理数据并使其可用于后续的ML算法和模型。**第5章** 演示了应用于表格数据和适当特征的合成数据增强的数据增强技术；这是分类中的一个关键预处理步骤，涉及移除不必要、重复和侵入性的属性。**第6章** 讨论了眼电图（EOG）信号的归一化和标准化技术、EOG信号的小波分解以及不同级别信号功率的估计。**第7章** 使用基于Python的深度学习框架TensorFlow和Keras库开发了人工神经网络模型，允许进行超参数调整、高效训练、实施以及轻松集成到现有工作流程中。**第8章** 讨论了使用组织病理学图像数据进行早期乳腺癌检测的各种基于CNN的方法的独特分析。**第9章** 概述了各种MPPT技术及其应用、用法和基于代码的实现。提供了最大功率跟踪的详细分析。**第10章** 提出了一种在Anaconda环境中利用Python脚本分析蒙特卡洛模拟数据的方法。

## 致谢

Ansari博士对他的妻子、家人和老师们的持续支持和鼓励表示衷心的感谢和诚挚的谢意。

Bajaj博士衷心感谢他的母亲Prabha、妻子Anuja以及女儿Avadhi和Avyana，感谢她们在完成这本关于使用Python进行信号处理的重要书籍过程中给予的出色支持和鼓励。他最深切的感谢献给他的岳母和岳父，感谢他们不断的激励。这本书是真诚努力的成果，只有在家人大力支持下才能完成。

我们衷心感谢ABV-印度信息技术与管理学院（ABV-IIITM）的S N Singh教授院长，以及博帕尔Maulana Azad国家技术学院（MANIT）的Karunesh Kumar Shukla教授院长，感谢他们的支持和鼓励。我们要感谢我们所有的朋友、祝福者以及所有激励我们做得更多、更好的人。我们真诚地感谢所有撰写了本书相关理论背景和应用的贡献者。

我们谦逊地感谢John博士和IOP出版社的所有编辑人员，感谢他们出色的支持、必要的帮助、赞赏和快速响应。我们也希望感谢IOP出版社给予我们这个机会，与一家信誉良好的出版社合作，贡献一个相关主题。最后，我们要感谢每一位以某种方式帮助我们编辑这本书的人。

Bajaj博士特别感谢他的家人，在他编辑这本书的整个过程中给予的鼓励。本书衷心献给他的父亲，他在本书完成之前已先行一步，去了天堂。

最后但同样重要的是，我们也要感谢上帝赐予我们祝福和力量，以完成这种新颖而高质量的工作。

Irshad Ahmad Ansari
Varun Bajaj

## 编者简介

### Irshad Ahmad Ansari

**Irshad Ahmad Ansari (PhD, SMIEEE20)** 自2023年6月起在印度瓜廖尔的ABVIIITM电气与电子工程系担任一级助理教授。他于2010年从印度勒克瑙的Gautam Buddh技术大学（前身为北方邦技术大学）获得电子与通信工程学士学位，并于2012年从印度旁遮普邦贾朗达尔的Dr B R Ambedkar国家技术学院（NIT）获得控制与仪器仪表硕士学位。他于2017年在印度鲁尔基理工学院完成博士学位，获得人力资源发展部（MHRD）教学助理奖学金，随后加入韩国光州科学技术院担任博士后研究员。之后，他加入PDPM IIITDMJ担任二级助理教授。他的主要研究兴趣包括信号与图像处理、电子设计、机器学习、生物医学信号处理、计算机视觉等。他作为IEEE、IOP出版社、Elsevier和Springer等主要国际出版社的活跃技术审稿人做出贡献。他拥有超过70篇出版物，其中包括29篇SCI/SCIE期刊论文、28篇国际会议论文、4本编辑书籍和6个书籍章节。他的出版物引用影响约为1200次引用，h指数为19，i10指数为27（Google Scholar 2023年12月）。他指导了三名（已授予学位）博士生和14名硕士生。他被美国斯坦福大学列为全球前2%的研究人员/科学家（2023年10月）。

### Varun Bajaj

**Varun Bajaj (PhD, SMIEEE20)** 自2024年1月起在印度博帕尔Maulana Azad国家技术学院电子与通信工程系担任副教授。他于2021年7月至2024年1月在印度贾巴尔普尔的印度信息技术、设计与制造学院（IIITDM）电子与通信工程系担任副教授。他于2014年3月至2021年7月在IIITDMJ担任助理教授。他还在2013年9月至2014年3月期间在IIITDMJ担任访问教师。他于2009年至2010年在印度印多尔的Shri Vaishnav技术与科学学院电子与仪表系担任助理教授。他于2014年在印度印多尔理工学院电气工程系获得博士学位。他获得

## 贡献者列表

**Mosabber Uddin Ahmed**
孟加拉国达卡大学电气与电子工程系，达卡，孟加拉国

**Meena Anandan**
印度信息技术、设计与制造学院，坎契普拉姆，印度

**Varun Bajaj**
莫拉纳·阿扎德国家技术学院，博帕尔，印度

**Zahra Ghanbari**
生物医学工程系，阿米尔卡比尔理工大学，德黑兰，伊朗

**Aakash Kumar Jain**
印度信息技术、设计与制造学院，坎契普拉姆，印度

**K P Madhavan**
PDPM印度信息技术、设计与制造学院，贾巴尔普尔，印度

**Manas Kumar Mishra**
印度信息技术、设计与制造学院，坎契普拉姆，印度

**Ishrat Jahan Mohima**
信息与通信技术系，孟加拉国专业大学，达卡，孟加拉国

**Mohammad Hassan Moradi**
生物医学工程系，阿米尔卡比尔理工大学，德黑兰，伊朗

**Poorya Moradi**
工业工程系，工程学院，哈塔姆大学，伊朗

**Rohini Palanisamy**
印度信息技术、设计与制造学院，坎契普拉姆，印度

**Nakul Pathak**
PDPM印度信息技术、设计与制造学院，贾巴尔普尔，印度

**K K Mujeeb Rahman**
阿治曼大学，阿拉伯联合酋长国

**Mozhdeh Saghalaini**
生物医学工程系，阿米尔卡比尔理工大学，德黑兰，伊朗

**Deepika Sainani**
巴纳斯塔利维迪亚皮斯，拉贾斯坦邦，印度

**Urvashi Prakash Shukla**
巴纳斯塔利维迪亚皮斯，拉贾斯坦邦，印度

**Abhishek Kumar Singh**
印度信息技术、设计与制造学院，坎契普拉姆，印度

**Mahdi Taghaddossi**
生物医学工程系，阿米尔卡比尔理工大学，德黑兰，伊朗

**Pandiyarasan Veluswamy**
印度信息技术、设计与制造学院，坎契普拉姆，印度

## 贡献者简介

**Mosabber Uddin Ahmed**

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_21_0.png)

**Mosabber Uddin Ahmed** 目前是达卡大学电气与电子工程系的教授。他于1998年和1999年分别从达卡大学应用物理与电子系获得理学学士（荣誉）学位和理学硕士学位。他于2006年和2012年分别从英国伦敦帝国理工学院获得通信与信号处理理学硕士学位和信号处理博士学位。2015年至2016年，他在伦敦帝国理工学院电气与电子工程系担任博士后研究员。迄今为止，他已在同行评审期刊、书籍和会议论文集中发表了60多篇研究论文。Ahmed博士是IEEE高级会员，还与他人合编了由Springer Nature出版的题为*《计算健康信息学的信号处理技术》*的书籍。他获得了多项奖学金和研究资助，包括英联邦学术奖学金、英联邦奖学金、查尔斯·华莱士孟加拉信托基金资助、Mirza Samsul Huda和Mahmuda Begum纪念信托金牌、Roushan Innas Ali福利信托金牌以及泰勒与 Francis英联邦学者高度推荐期刊文章奖。他的研究兴趣包括信号处理、时频分析、多元时间序列分析、复杂性分析、多尺度熵分析、嵌入式系统设计、物联网、信息安全和机器学习。

**Meena Anandan**

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_21_1.png)

**Meena Anandan** 从Vel Tech Rangarajan Dr Sagunthala研发科技学院获得嵌入式系统与技术硕士学位，目前正在印度坎契普拉姆的IIITDM攻读博士学位。她的研究兴趣包括生物医学信号与系统、可穿戴设备和人工智能。她获得了大学拨款委员会颁发的Savithri Jyotirao Phule独生女奖学金以支持其博士研究。

**Zahra Ghanbari**

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_21_2.png)

**Zahra Ghanbari** 于2005年从伊朗马什哈德的费尔多西大学获得电子工程学士学位。她于2011年从伊朗德黑兰的谢里夫理工大学获得生物医学工程硕士学位。Zahra于2020年从伊朗德黑兰的阿米尔卡比尔理工大学获得生物医学工程博士学位。她曾在萨贾德理工大学、伊玛目礼萨国际大学和卡亚姆高等教育学院担任兼职教授。此外，她还在伊朗德黑兰的阿尔扎赫拉大学电气工程和计算机工程系任教（2016-2021年）。现在，她是伊朗马什哈德的费尔多西大学、伊朗德黑兰的沙希德·贝赫什提大学和伊朗德黑兰的阿米尔卡比尔理工大学的兼职教授。她发表了14篇期刊和会议论文以及8个书籍章节。她的研究和教学兴趣包括生物医学信号与图像处理、神经科学、认知科学以及模拟和数字电子学。

**Aakash Kumar Jain**

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_22_0.png)

**Aakash Kumar Jain** 是印度坎契普拉姆IIITDM的助理教授，也是IEEE的受人尊敬的会员。他于2014年从印度孟买的印度理工学院孟买分校获得微电子与VLSI方向的硕士学位，后来于2020年从印度新德里的印度理工学院德里分校获得电气工程博士学位。此前，他在新加坡国立大学电子与计算机工程学院担任博士后研究员。Jain博士在纳米器件、无结场效应晶体管和各种纳米电子现象领域做出了重大贡献，这体现在他在知名期刊和会议上发表的多篇论文中。他的主要研究兴趣围绕新型纳米尺度器件设计、新兴非易失性存储器器件技术建模、可重构和神经形态计算以及低功耗器件设计。

**K P Madhavan**

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_22_1.png)

**K P Madhavan** 目前在ESAB印度有限公司担任电力电子工程师。他在IIITDMJ完成了电子与通信（电力与控制）硕士学位。他的研究兴趣包括电力电子的数字控制以及可再生能源的电力电子应用。

**Manas Kumar Mishra**

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_22_2.png)

**Manas Kumar Mishra** 于2023年从印度坎契普拉姆的IIIDTM获得通信系统设计方向的荣誉工学学士和硕士学位。他目前在诺基亚解决方案与网络私人有限公司担任副工程师。他的研究兴趣包括生物医学信号与系统、数字滤波器设计、5G/6G通信系统和统计信号处理。他在学习期间连续三年获得学术优秀奖。

他曾参与多篇提交给IEEE的论文以及一项关于无线纺织品健康监测的专利。他已成功在IEEE国际新兴电子学会议上发表了一篇论文。

### Ishrat Jahan Mohima

**Ishrat Jahan Mohima** 目前是孟加拉国专业大学信息与通信技术系的学生。她已从同一大学获得信息与通信工程学士（荣誉）学位，目前正在攻读同一学科的硕士学位。为表彰她的学术成就，她获得了院长嘉奖信和系级优秀奖学金。她曾在IEEE BUP学生分会（机器人与自动化协会）担任副主席领导职务。她的研究兴趣包括图像处理、信号处理、物联网、人工智能和机器学习。

### Mohammad Hassan Moradi

**Mohammad Hassan Moradi 教授**，博士，分别于1988年和1990年获得伊朗德黑兰大学电子工程学士和硕士学位。他于1995年获得伊朗德黑兰塔比阿特莫达勒斯大学博士学位。自1995年以来，他一直在伊朗德黑兰阿米尔卡比尔技术大学生物医学工程学院任职。他的主要研究和教学兴趣包括医疗仪器的设计、制造和应用、生物医学信号处理、认知神经科学、神经营销学、小波系统设计、时频变换和深度模糊神经网络系统。他在各种高影响因子同行评审期刊上发表了超过160篇技术论文。此外，他在国际会议上发表了300多篇论文。Moradi教授将一本关于小波信号处理的书翻译成了波斯语。他还撰写了12个书籍章节。

### Poorya Moradi

**Poorya Moradi**，硕士，于2020年获得伊朗伊斯兰阿扎德大学北德黑兰分校工业工程学士学位，并于2023年获得伊朗德黑兰哈塔姆大学工程管理和工业工程硕士学位。他目前是一家国际贸易公司的外贸专家。他的研究兴趣包括工程管理、神经营销学和数据分析。

### Rohini Palanisamy

**Rohini Palanisamy** 在安娜大学工程学院电子与通信工程系获得生物医学工程本科学位。此外，她在印度理工学院马德拉斯分校应用力学系攻读了生物医学工程研究生课程。2016年，她加入非侵入性成像与诊断实验室，攻读印度理工学院马德拉斯分校生物医学工程博士学位。Palanisamy博士目前在印度国家级重要机构——坎吉普拉姆印度信息技术与设计制造学院电子与通信工程系担任助理教授。她的研究兴趣包括生物医学信号处理、医学图像分析、模式识别、早期诊断和非侵入性疾病预后。

### Nakul Kishor Pathak

**Nakul Kishor Pathak** 于2010年获得印度桑特·加吉·巴巴阿姆拉瓦蒂大学电子与通信工程学士学位，于2013年获得印度皮拉尼比尔拉技术与科学学院通信工程工程硕士学位。他于2013年至2017年在印度班加罗尔的S M Visvesvaraya技术学院担任助理教授，并于2017年至2019年在印度那格浦尔的Shri Ramdeobaba工程与管理学院担任助理教授。目前，他在印度空间研究组织空间应用中心（位于印度艾哈迈达巴德）担任科学家/工程师‘SC’，同时也在印度PDPM IIITDMJ攻读（外部）博士学位。他已发表论文并拥有一项专利（专利号201821006225）。他的研究兴趣领域包括无线通信、卫星通信、深度学习及其在通信系统中的应用。

### K K Mujeeb Rahman

**K K Mujeeb Rahman**，博士，于1999年获得印度加尔各答工程师学会电子工程学士学位，于2002年获得印度卡纳塔克邦维斯韦斯瓦拉亚技术大学生物医学仪器工程硕士学位（并获得金牌），并于2023年获得印度韦洛尔理工学院生物医学工程博士学位。自2004年8月起，他一直在阿联酋阿治曼大学工程与信息技术学院工作，目前担任生物医学工程系高级讲师。他的研究重点是机器学习在生物医学工程领域的应用，特别是开发用于筛查儿童自闭症的机器学习解决方案，使用客观生物标志物，如眼动异常、面部畸形和脑电图能量。Mujeeb博士在知名期刊上发表/合著了19篇论文，并在国际会议上发表了10篇论文。他是IEEE高级会员和IE（印度）准会员。

### Mozhdeh Saghalaini

**Mozhdeh Saghalaini** 自2021年起在伊朗德黑兰阿米尔卡比尔技术大学攻读生物医学工程（生物电）硕士学位，目前在Mohammad Hassan Moradi教授的指导下，正在进行题为“使用脑电图信号估计强迫性污染严重程度”的硕士论文研究。她还于2020年获得伊朗伊斯法罕技术大学电气工程学士学位（主修电子），在那里她担任电力电子实验室的研究项目助理，并在Hosein Farzanehfard博士的指导下完成了题为“多输入开关变换器的分析与综述”的本科论文。Mozhdeh还参加了由Upkey举办的领导力、财务、营销和创业管理职能虚拟实习。同时，她成功通过了Arduino、机器人力学、Python编程等多门课程。

### Deepika Sainani

**Deepika Sainani** 正在印度拉贾斯坦邦巴纳斯塔利维迪亚皮特攻读博士学位。她于2014年从科塔拉贾斯坦技术大学获得计算机科学硕士学位，并于2009年从斋浦尔拉贾斯坦大学获得信息技术工程学士学位。她曾因研究贡献参与过多次国内和国际会议。她的研究兴趣领域包括机器学习、数据分析和数据挖掘。

### Urvashi Prakash Shukla

**Urvashi Prakash Shukla** 目前在印度拉贾斯坦邦巴纳斯塔利维迪亚皮特计算机科学系担任助理教授。她于2009年获得电子与通信工程学士学位。她于2013年在压缩感知领域获得工程硕士学位。她在印度斋浦尔国家技术学院完成了题为“基于社会蜘蛛优化的高光谱图像分析聚类算法”的博士论文。她在知名期刊和会议上发表了许多文章，并且是*IEEE Access*和Elsevier期刊的活跃审稿人。她的研究兴趣涉及解决与医学信号处理、高光谱图像、数据挖掘和人工智能相关的问题。

### Abhishek Kumar Singh

**Abhishek Kumar Singh** 在印度坎吉普拉姆印度信息技术与设计制造学院获得电子与通信工程综合硕士学位，专业方向为VLSI设计。他曾是意法半导体（位于大诺伊达）模拟计算机辅助设计团队的一员。目前，他在印度海得拉巴MathWorks公司担任硬件描述语言代码生成工程师。他的主要兴趣在于寄存器传输级设计、计算机体系结构和硬件加速器。

### Mahdi Taghaddossi

**Mahdi Taghaddossi**，硕士，于2017年获得伊朗伊斯兰阿扎德大学亚德加雷-伊玛目分校电气工程学士学位，并于2021年获得伊朗德黑兰阿米尔卡比尔技术大学（德黑兰理工大学）生物医学工程硕士学位。他目前在伊朗德黑兰大学国家脑图谱实验室担任脑电图信号处理与配准专家。他的研究兴趣包括生物医学信号处理、生物医学数据挖掘、模糊系统、小波和时频分析以及神经科学。

### Pandiyarasan Veluswamy

**Pandiyarasan Veluswamy** 在印度金奈安娜大学获得工程学士和工程硕士学位。他在日本静冈国立大学法人静冈大学获得工程博士学位。他还在韩国高级科学技术研究院纳米电子与能源器件实验室获得了博士后研究奖学金。Pandiyarasan博士目前在印度坎吉普拉姆印度信息技术与设计制造学院担任助理教授。他曾于2018年10月至2021年1月担任DST INSPIRE教职研究员。他贡献了三个国际书籍章节和60多篇出版物。他是全球多所大学的访问教员。


## 第1章

### 使用Python实现基于深度学习的自动特征提取以进行自动调制分类

Nakul Kishor Pathak 和 Varun Bajaj

随着无线技术的飞速发展，用户终端数量激增，导致无线频谱变得极其拥挤。因此，由于系统各层级的复杂性，提供可靠且高质量的服务面临巨大挑战。当前的智能无线通信系统需要提供尖端技术，以提升服务质量并合理利用频谱，从而实现高效的资源管理。利用自动调制分类构建的智能无线系统在现代软件定义无线电中正展现出极高的效率。近期，基于深度学习的AMC为解决自动特征提取问题开辟了新途径，而传统机器学习和似然方法在此方面已显不足。本章涵盖了从接收通信系统的原始I/Q（同相/正交）样本中，基于DL的各种自动特征提取方法。DL框架包括自动特征提取层和随后的分类层，原始I/Q样本直接输入模型。为学习模型权重，模型需经历训练、验证和测试阶段。DL模型构建、数据准备、模型训练和预测均在Python中基于Keras和TensorFlow库实现。

#### 1.1 引言

AMC的应用范围横跨军事和民用领域，已成为焦点，吸引了全球研究人员的兴趣。AMC的目标是减少前导数据的开销，并提高系统的整体吞吐量。当实施自适应调制和编码方案时，由于接收端不了解发射端使用的调制和编码方案，发射端需要将这些数据与前导数据一起发送。

但随着通信系统向5G及更高标准演进，由于频率更高，为应对衰落效应并提高系统可靠性，前导数据需要更频繁地发送，这实际上降低了系统的吞吐量[1–4]。为缓解此问题，研究人员提出在接收端检测调制方案，而非通过网络传输，从而提高系统吞吐量。

根据现有文献[1]，*研究人员*提出了多种AMC方法。其中，两种广泛使用的方法是基于似然和基于特征的方法。作为一种基于概率的解决方案，LB方法在其操作中使用各种技术来提取未知参数，例如似然比检验及其变体[5–9]。但由于LB方法在实时应用中的计算复杂性，研究提出了FB方法，采用各种特征，如瞬时值、基于变换的特征、高阶矩和累积量、熵特征等[8–15]。在此过程中，从无线通信数据中提取的特征被输入到各种分类器中，如多层感知机和支持向量机，如先前工作[15–18]所述。在无线通信领域，研究人员越来越多地将注意力转向基于DL的方法，这些技术在计算机视觉领域取得了显著成功。O'Shea *等人* [19]是使用DL方法进行AMC的先驱，他们已经证明了卷积神经网络的有效性，其性能优于其他基于统计的方法。甚至其他研究也利用各种基于DL的框架，从接收信号的原始I/Q样本中提取各种高级和低级特征[20–25]。这些特征通常是从CNN的卷积层提取的空间特征，或者是长短期记忆网络中连续样本之间的时间特征，或者两者兼有，通过将CNN和LSTM集成到单个DL框架中实现[26–34]。通用基于DL方法的主要组成部分是特征提取块和分类器块，它们协同工作。FEB由特征提取层组成，可自动从输入信号中提取各种特征，如空间特征、时间特征等。输入信号可以直接送入FEB，或者信号可能经过预处理单元，该单元可以提取不同的特征，如双谱[22]、平滑伪Wigner-Ville分布[24]，然后将其送入FEB以进一步提取特征。提取的特征随后传递到CB，映射到超平面以实现各种调制方案的有效分类。

FEB和CB都封装在单个DL框架中，并使用开源库（如Keras和TensorFlow）实现。这些库提供了各种功能块，可以直接作为FEB和CB的各个层集成。它们还提供了用于训练、测试、预测等的各种函数。在以下各节中，本章讨论了用于AMC的各种DL框架，这些框架可自动提取特征，以及它们在Python中的实现、获得的各种结果和结论。

#### 1.2 基于DL框架的AMC方案

有多种工具可用于实现DL框架以对不同调制方案进行分类。本章基于[35]，主要包括两部分。

- (a) 第一部分，文献包含一个在MATLAB中实现的通信系统模型，用于生成数据集。这也可以使用Python中的GNU radio实现来完成。
- (b) 第二部分侧重于DL框架（最新技术和所提模型）的实现。DL模型也可以通过多种方式实现。据作者所知，两种方法被广泛使用：基于MATLAB的方法和基于Python（使用Keras/TensorFlow库）的方法。文献[35]遵循基于Python的方法。

完整的DL训练和预测在Google Colab Pro平台上进行，该平台支持通过基础设施即服务平台访问GPU。使用了不同的运行时进行仿真。训练期间访问数据时，批处理大小总共设置为256。使用了各种回调方法，例如：如果验证损失性能连续5个epoch没有改善，则降低学习率；保存具有最佳结果的最佳模型权重；如果验证损失连续50个epoch没有改善，则提前停止训练。开始训练时使用的学习率为0.001。数据集被分为三部分：60%用于训练，20%用于验证，20%用于测试。

后续小节将通过Python代码片段讨论DL框架实现的各个部分。

#### 1.3 用于数据集生成的系统模型

参考文献[35]中讨论的文章探讨了包含系统模型以生成数据集的方法，如图1.1所示。文章中研究的调制方案包括二进制相移键控、正交相移键控、8相移键控和16正交幅度调制。文章中考虑的调制符号长度为128，但根据需求和提高分类精度的要求，此长度可以是可变的。然后信号通过多输入多输出系统传输。接收信号通过迫零均衡器以减少信道效应，这需要信道状态信息，该信息可以是完美的或具有影响性质的。ZF均衡器的输出随后被重塑，以将数据存储在M x (2xL)矩阵形式中，其中每个信号长度为L，而M是数据集中用于所有信噪比和调制方案训练的信号总数。L的每个元素由两个实部组成：I是均衡数据的实部，Q是均衡数据的虚部。每个信号的数据存储为2 X L矩阵形式。一旦DL模型离线训练完成，它就被部署到在线系统中，用于调制方案分类任务。

#### 1.4 使用DL的通用特征提取系统

图1.2描述了从接收信号的原始I/Q样本中自动提取特征的通用模型。此特征提取块可以是任何最先进的DL框架层，例如CL、LSTM层、自编码器、它们的组合（串联、并联、多通道）等。最终的分类块通常使用神经网络构建，该网络将提取的特征映射到超平面，以实现调制方案的有效分类。多个CL与NN一起构成CNN，本章将其用作基线模型。通过这种方式，开发了各种DL框架，如LSTM、卷积LSTM深度网络[36, 37]、多通道CLDNN [34]、生成对抗网络、自编码器、双模多通道可配置CLDNN [35]等。

图1.2. DL模型中通用特征提取系统的框图。

##### 1.4.1 使用CNN进行空间特征提取

CNN已被证明在从输入图像中提取边缘、形状等空间特征方面非常有效。CNN由多个卷积层组成，这些层对输入执行卷积操作。在AMC领域中使用的CNN可以接受原始I/Q样本或预处理数据（如平滑伪Wigner-Ville分布图像、频谱图、小波变换、星座图等）作为输入。空间特征通过卷积层从这些输入中的一个或多个（作为多模态）中提取出来。提取的特征随后通过展平层（如果尚未是1 × N数组格式），然后馈入神经网络，进行非线性映射到超平面以进行分类。CNN可以有多种构建方式，但图1.3展示了文献[35]中实现的方式。

###### 1.4.1.1 方法

###### 1.4.1.2 CNN模型的Python代码

```python
#卷积神经网络函数
def CNN(weights=None, input_shape1=[2,128], input_shape2=[128,1], classes = 4, **kwargs):
    
    dr=0.5
    input1=Input(input_shape1+[1],name='I/Q__channel')
    
    #特征提取块 – （两个卷积层）
    x1=Conv2D(128, kernel_size=(1,16), padding='valid', activation="relu",
    name="Convol1", kernel_initializer="glorot_uniform", data_format = "channels_last")(input1)
    x1 = (Dropout(dr))(x1)
    x1=BatchNormalization()(x1)
    
    x2=Conv2D(64, kernel_size=(1,8), padding='valid', activation="relu",
    name="Convol2", kernel_initializer="glorot_uniform", data_format = "channels_last"
    )(x1)
    x2 = (Dropout(dr))(x2)
    x2=BatchNormalization()(x2)
    
    #展平层
    x2 = (Flatten())(x2)

    #分类块
    x3=Dense(256,activation="selu",name="FC1")(x2) #也可尝试1020
    x3=Dropout(dr)(x3)
    x3=BatchNormalization()(x3)
    x3=Dense(128,activation="selu",name="FC1")(x2) #也可尝试1020
    x3=Dropout(dr)(x3)
    x3=BatchNormalization()(x3)
    x4=Dense(classes,activation="softmax",name="Softmax")(x3)
    my_model=Model(inputs=[input1],outputs=x4)

    return my_model

#from tf.keras.optimizers import adam
if __name__ == '__main__':

    my_model = CNN(classes=4)
    my_model.compile( metrics=['accuracy'], loss='categorical_crossentropy',
    optimizer='adam')
    my_model.summary()
```

##### 1.4.2 基于CLDNN的方法

在特征提取方面，CNN在空间域表现出色，而LSTM则擅长处理时间域，深度神经网络则能高效地将提取的特征映射到非线性超平面[36-38]。前述研究证明了CLDNN模型在性能上优于CNN、LSTM和残差网络。

###### 1.4.2.1 方法

###### 1.4.2.2 CLDNN模型的Python代码

```python
#CLDNN模型函数
def ConvUnit(input_fun,size_kernel = 8,indx = 0):
    x = Conv1D(80, kernel_size= size_kernel, kernel_initializer='glorot_uniform',
    activation='relu', padding='same' ,name='CL{}'.format(indx + 1))(input_fun)
    x = MaxPool1D(2, 2, name='MXpl{}'.format(indx + 1))(x)
    return x

rt_dr = 0.5
tap_val =8

def my_CLDNN_model(input_sh=[1024,2], classes=4, **kwargs):

    input_val = Input(input_sh, name='IN')

    #特征提取块
    #卷积块
    C1 = 4
    for CLindx in range(C1):
        in_cnn = ConvUnit(input_val, tap_val, CLindx)
    #LSTM单元
    x_lstm = LSTM(80, return_sequences = True)(in_cnn)
    x_lstm = LSTM(80)(x_lstm)
    #分类块（DNN）
    in_dnn = Dense(256,activation='selu',name='fullconnect1')(x_lstm)
    in_dnn = Dropout(rt_dr)( in_dnn)
    in_dnn = BatchNormalization()(in_dnn)
    in_dnn = Dense(128, activation='selu', name='fullconnect2')( in_dnn)
    in_dnn = Dropout(rt_dr)( in_dnn)
    in_dnn = BatchNormalization()(in_dnn)
    in_dnn = Dense(classes,activation='softmax',name='softmax')( in_dnn)

    archi = Model(inputs=[input_val], outputs=[in_dnn])
    return archi

my_archi = my_CLDNN_model((1024,2),classes=4)
my_archi.compile(metrics=['accuracy'], loss='categorical_crossentropy',
optimizer='adam')
```

##### 1.4.3 基于MCLDNN的方法

在文献[34]中，作者提出了一种CLDNN的多通道结构，通过从接受三个通道（I/Q、I和Q）同时输入的多通道结构中提取特征，以进一步提高准确性。

###### 1.4.3.1 方法

有关完整的模型详情，请参阅文献[34]。

###### 1.4.3.2 MCCLDNN模型的Python代码

有关完整的模型详情，请参阅文献[39]。

##### 1.4.4 使用BMCCLDNN模型从双模态信息补充多通道结构

受文献[34]框架的启发，文献[35]的作者从两种不同的模态（I/Q和幅度/相位）中提取特征。这种模态信息被馈入两个并行的多通道结构（包含卷积层），并合并它们的输出特征。随后，这些特征被馈入LSTM层进行时间特征提取，最后使用深度神经网络完成分类任务，如图1.4所示。第1部分和第2部分构成了特征提取块。有关该结构的详细信息（图1.5），请参阅文献[35]中的模型。

# 使用Python进行信号处理

###### 1.4.4.1 方法

###### 1.4.4.2 BMCCLDNN模型的Python代码

```python
#BMCCLDNN模型

def my_BMCCLDNN_archi( input_shape1=[2,128], input_shape2=[128,1], classes=4, **kwargs):
    rt_dr =0.5

    input1=Input(input_shape1+[1],name='I/Qchannel')
    input2=Input(input_shape2,name='Ichannel')
    input3=Input(input_shape2,name='Qchannel')

    input4=Input(input_shape1+[1],name='A/Pchannel')
    input5=Input(input_shape2,name='Achannel')
    input6=Input(input_shape2,name='Pchannel')

    # 特征提取块
    # 第1.A部分：多通道输入与空间特征映射部分
    x1=Conv2D(30,(2,8), activation= "relu",kernel_initializer= "glorot_uniform", name= "Convol1", padding='same',)(input1)
    x2=Conv1D(30,8,padding='causal',activation="relu",name="Convol2",kernel_initializer="glorot_uniform")(input2)
    x2_reshape=Reshape([-1,128,30])(x2)
    x3=Conv1D(30,8,padding='causal',activation="relu",name="Convol3",kernel_initializer="glorot_uniform")(input3)
    x3_reshape=Reshape([-1,128,30],name="reshap2")(x3)
    x=concatenate([x2_reshape,x3_reshape],axis=1,name='Concatenate1')
    x=Conv2D(30,(1,8), activation="relu",name="Convol4", padding='same', kernel_initializer="glorot_uniform")(x)
    x=concatenate([x1,x],name="Concatenate2")
    x=Conv2D(50,(2,5),padding="valid",activation="relu",name="Convol5",kernel_initializer="glorot_uniform")(x)

    # 第1.B部分：多通道输入与空间特征映射部分
    xx1=Conv2D(30,(2,8),activation="relu",name="Convol6",kernel_initializer="glorot_uniform",padding='same')(input4)
    xx2=Conv1D(30,8,padding='causal',activation="relu",name="Convol7",kernel_initializer="glorot_uniform")(input5)
    xx2_reshape=Reshape([-1,128,30])(xx2)

    xx3=Conv1D(30,8,padding='causal',activation="relu",name="Convol8",kernel_initializer="glorot_uniform")(input6)
    xx3_reshape=Reshape([-1,128,30],name="reshape22")(xx3)
    xx=concatenate([xx2_reshape,xx3_reshape],axis=1,name='Concatenate3')

    xx=Conv2D(30,(1,8),activation="relu",name="Convol9",kernel_initializer="glorot_uniform", padding='same')(xx)
    xx=concatenate([xx1,xx],name="Concatenate4")

    xx=Conv2D(50,(2,5),padding="valid",activation="relu",name="Convol10",kernel_initializer="glorot_uniform")(xx)
    # 输出形状
    ## 连接两个不同的多通道输出并通过卷积层
    x_A=concatenate([x,xx],name="Concatenate5")

    # 第2部分 LSTM
    x=Reshape(target_shape=((124,200)))(x_A)
    x=LSTM(units=128,return_sequences=True,name="LSTM1")(x)
    x_lstm=LSTM(units=128,name="LSTM2")(x)
    n_FC = 128
    # 第3部分：分类块
    in_dnn=Dense(n_FC, name="FullyConnect1", activation="selu")(x_lstm)
    in_dnn =Dropout(rt_dr)( in_dnn)
    in_dnn = BatchNormalization()(in_dnn)
    in_dnn =Dense(n_FC, name="FullyConnect2", activation="selu")( in_dnn)
    in_dnn =Dropout(rt_dr)( in_dnn)
    in_dnn = BatchNormalization()(in_dnn)
    in_dnn=Dense(classes,activation="softmax",name="Softmax")( in_dnn)
    model=Model(inputs=[input1,input2,input3,input4,input5,input6],outputs=in_dnn)
    return model

my_archi = my_BMCCLDNN_archi(classes=4)
my_archi.compile(metrics=['accuracy'], loss='categorical_crossentropy',
optimizer='adam')
my_archi.summary()
```

#### 1.5 数据准备

部分代码改编自leena201818贡献的代码（https://github.com/leena201818/radioml）。

##### 1.5.1 Python代码（库、文件路径）

通常，下面提到的代码会使用各种库，用于从Google Drive中提取数据集路径、准备训练、测试和验证输入集及标签。

## 使用Python进行信号处理

```python
# 库
import pickle
import keras
import matplotlib
import matplotlib.pyplot as plt
import os
import tensorflow as tf
from tensorflow import keras
from keras.models import Model
from keras.layers import Input, Dense, Conv1D, Dropout, concatenate, Reshape,
LSTM, Flatten, ZeroPadding2D, BatchNormalization
from keras.layers.convolutional import Conv2D
import pickle
import pandas as pd
import numpy as obj_numpy
import random
os.environ["KERAS_BACKEND"] = "tensorflow"
import keras.backend as K
from keras.callbacks import LearningRateScheduler
from keras.regularizers import *
# from keras.optimizers import adam
from keras.models import model_from_json, Model
import argparse
```

```python
# 从Google Colab连接到个人Google Drive的代码
from google.colab import drive
drive.mount('/content/drive')
```

```python
# 定义从Google Drive中以.csv文件形式接收的数据集的变量
filepath = '/content/drive/MyDrive/Database/.../weights_ver1_exp0.h5'
lblpath = '/content/drive/MyDrive/Database/.../Label.csv'
modtypespath = '/content/drive/MyDrive/Database/MIMO.../MOD.csv'
snrlevelpath = '/content/drive/MyDrive/Database/.../SNR.csv'
signalpath_real = '/content/drive/MyDrive/Database/.../Signal_real.csv'
signalpath_imag = '/content/drive/MyDrive/Database/.../Signal_imag.csv'
signalpath_amp = '/content/drive/MyDrive/Database/.../Signal_amp.csv'
signalpath_phase = '/content/drive/MyDrive/Database/.../Signal_phase.csv'
```

##### 1.5.2 Python代码（数据的随机打乱）

下面的函数 `data_load()` 接受以下参数：
`my_x`: (I/Q) 值
`my_xx`: (A/P) 值
`my_mods`: 考虑的调制方案
`my_snrs`: SNR值
`my_lbl`: 格式为 (Mod, SNR) 的标签。例如 (QPSK, 10)
`data`: 0 (常量)

最终返回：
(调制方案-mods, SNR--snrs, 标签- lbl),
(I/Q输入, 标签): (X_train,Y_train), (X_val,Y_val), (X_test,Y_test)
索引:(train_idx,val_idx,test_idx),
A/P输入 : (XX_train,XX_test,XX_val)

```python
##################### 数据打乱的代码 #####################
def load_data(my_x, my_mods, my_snrs, my_lbl, data, my_xx):

    mods = my_mods
    snrs = my_snrs
    X = my_x
    lbl = my_lbl
    train_idx = []
    val_idx = []
    obj_numpy.random.seed(2016)
    a = 0

    for n_moduations in mods:
        for n_signal_to_noise_ratio in snrs:
            if data == 0:
                train_idx += list(obj_numpy.random.choice(range(a * 7000, (a + 1) * 7000),
size=4200, replace=False))
                val_idx += list(obj_numpy.random.choice(list(set(range(a * 7000, (a + 1) * 7000)) -
set(train_idx)), size=1400, replace=False))
            elif data == 1:
                train_idx += list(obj_numpy.random.choice(range(a * 6000, (a + 1) * 6000),
size=3600, replace=False))
                val_idx += list(obj_numpy.random.choice(list(set(range(a * 6000, (a + 1) * 6000)) -
set(train_idx)), size=1200, replace=False))
            a += 1

# 生成各种数据集："X_train"--训练集，"X_val"---验证集
# 和 "X_test"--测试集
    n_examples = X.shape[0]
# 以下是测试数据的索引
    test_idx = list(set(range(0, n_examples)) - set(train_idx) - set(val_idx))
    obj_numpy.random.shuffle(test_idx)
    X_test = X[test_idx]
    obj_numpy.random.shuffle(val_idx)
    X_val = X[val_idx]
    obj_numpy.random.shuffle(train_idx)
    X_train = X[train_idx]

# 将标签形式转换为独热编码
def onehot_to(yy_org):
    yy_val = obj_numpy.zeros([len(yy_org), len(mods)])
    yy_val[obj_numpy.arange(len(yy_org)), yy_org] = 1
    return yy_val

Y_test = onehot_to(list(map(lambda x: mods.index(lbl[x][0]), test_idx)))
Y_val = onehot_to(list(map(lambda x: mods.index(lbl[x][0]), val_idx)))
Y_train = onehot_to(list(map(lambda x: mods.index(lbl[x][0]), train_idx)))

############### 修改后 ###############
XX = my_xx
XX_test = XX[test_idx]
XX_val = XX[val_idx]
XX_train = XX[train_idx]
#######################################

return (mods, snrs, lbl), (X_train, Y_train), (X_val, Y_val), (X_test, Y_test),
(train_idx, val_idx, test_idx), (XX_train, XX_test, XX_val)
```

##### 1.5.3 Python代码（训练数据准备）

获取I/Q和A/P输入的训练样本
x_train, x_test, x_val: 来自I/Q输入的训练、测试、验证数据
xx_train, xx_test, xx_val: 来自A/P输入的训练、测试、验证数据
Y_train, Y_test, y_val: 训练、测试、验证的标签

```python
####################### 代码 #######################
#######   I/Q通道处理 ###################
dbsignal_real = pd.read_csv(signalpath_real, header=None)
dbsignal_imag = pd.read_csv(signalpath_imag, header=None)
L = len(dbsignal_real);  # 所有snr和所有mod的总信号向量长度

lbl_ms = pd.read_csv(lblpath, header=None)
modtypes = pd.read_csv(modtypespath, header=None)
snrlevels = pd.read_csv(snrlevelspath, header=None)

my_lbl = [[[0 for k in range(1)] for j in range(2)] for i in range(L)]
my_x_real = dbsignal_real.values
my_x_imag = dbsignal_imag.values

my_mods = ['bpsk', 'qpsk', '8psk', '16qam']

indx = 0
my_snrs = [0 for i in range(11)]
for snr in range(-10, 12, 2):  ### 从-10到10 dB==总共11个
    my_snrs[indx] = snr
    indx = indx + 1

type(my_mods)
index = 0

for i in range(0, len(my_mods)):
    for snr in range(-10, 12, 2):  ### 从-10到10 dB
        for j in range(0, 7000):  #  每个snr每个mod有7000个信号
            my_lbl[index][0] = my_mods[i]
            my_lbl[index][1] = snr
            index = index + 1

## 创建输入信号矩阵 (my_x)  维度: [308000,2,128]
x = [[[0 for k in range(128)] for j in range(2)] for i in range(L)]
for i in range(0, L):
    x[:][i][0] = my_x_real[i]
    x[:][i][1] = my_x_imag[i]

my_x = obj_numpy.array(x)

del my_x_real, my_x_imag, dbsignal_real, dbsignal_imag, x
##################################################
########   A/P通道处理 ################
dbsignal_amp = pd.read_csv(signalpath_amp, header=None)
dbsignal_phase = pd.read_csv(signalpath_phase, header=None)
my_x_amp = dbsignal_amp.values
my_x_phase = dbsignal_phase.values

## 创建输入信号矩阵 (my_xx)  维度: [308000,2,128]
xx = [[[0 for kk in range(128)] for jj in range(2)] for ii in range(L)]
for ii in range(0, L):
    xx[:][ii][0] = my_x_amp[ii]
    xx[:][ii][1] = my_x_phase[ii]
my_xx = obj_numpy.array(xx)

del xx, dbsignal_amp, dbsignal_phase, my_x_amp, my_x_phase
##################################################
(mods, snrs, lbl), (X_train, Y_train), (X_val, Y_val), (X_test, Y_test), (train_idx, val_idx, test_idx), (XX_train, XX_test, XX_val) = \
    load_data(my_x, my_mods, my_snrs, my_lbl, 0, my_xx)
##################################################
```

## 使用Python进行信号处理

```python
in_shp = list(X_train.shape[1:])
in_shp1 = list(XX_train.shape[1:])
classes = mods
###########################

####### 数据维度扩展函数 #######

def change_extent(input_val, index, in_axis):

    output_val = obj_numpy.expand_dims(input_val[:, index, :], axis=in_axis)

    return output_val


def change_extent_all(input_val, in_axis):

    output_val = obj_numpy.expand_dims(input_val, axis=in_axis)

    return output_val

###############################################
```

##### 1.5.4 Python代码（数据重塑）

```python
# 分别选择同相(I)、正交(Q)和同相/正交(I/Q)
# 并扩展数据集维度

X1_train_data = change_extent(X_train, 0, 2)
X1_test_data = change_extent(X_test, 0, 2)
X1_val_data = change_extent(X_val, 0, 2)

X2_train_data = change_extent(X_train, 1, 2)
X2_test_data = change_extent(X_test, 1, 2)
X2_val_data = change_extent(X_val, 1, 2)
X_train_data = change_extent_all(X_train, 3)
X_test_data = change_extent_all(X_test, 3)
X_val_data = change_extent_all(X_val, 3)

########################### 修改后 ###########################
# 分别选择幅度(A)、相位(P)和幅度/相位(A/P)并
# 扩展数据集维度

XX1_train_data = change_extent(XX_train, 0, 2)
XX1_test_data = change_extent(XX_test, 0, 2)
XX1_val_data = change_extent(XX_val, 0, 2)

XX2_train_data = change_extent(XX_train, 1, 2)
XX2_test_data = change_extent(XX_test, 1, 2)
XX2_val_data = change_extent(XX_val, 1, 2)

XX_train_data = change_extent_all(XX_train, 3)
XX_test_data = change_extent_all(XX_test, 3)
XX_val_data = change_extent_all(XX_val, 3)
```

#### 1.5.5 Python 代码（模型训练）

```python
my_archi = my_BMCCLDNN_archi(classes=4)
my_archi.compile(metrics=['accuracy'], loss='categorical_crossentropy',
                 optimizer='adam')

history = my_archi.fit([X_train_data, X1_train_data, X2_train_data, XX_train_data, XX1_train_data, XX2_train_data],
                       Y_train_data,
                       batch_size=batch_size,
                       epochs=epoch,
                       verbose=1,
                       validation_data=([X_val_data, X1_val_data, X2_val_data, XX_val_data, XX1_val_data, XX2_val_data], Y_val_data),
                       callbacks=[
                           keras.callbacks.ModelCheckpoint(filepath, monitor='val_loss', verbose=1,
                                                          save_best_only=True, mode='auto'),
                           keras.callbacks.ReduceLROnPlateau(monitor='val_loss', factor=0.8, verbose=1, patience=5,
                                                             min_lr=0.0000001),
                           keras.callbacks.EarlyStopping(monitor='val_loss', patience=50, verbose=1,
                                                         mode='auto')
                       ])
```

#### 1.5.6 Python 代码（模型评估）

```python
# 训练完成后，我们重新加载最佳权重
my_archi.load_weights(filepath)

# 显示性能的简要版本
score = my_archi.evaluate([X_test_data, X1_test_data, X2_test_data, XX_test_data,
                           XX1_test_data, XX2_test_data], Y_test_data, verbose=1, batch_size=batch_size)
print(score)
```

#### 1.5.7 Python 代码（模型预测）

```python
def predict_bmcldnn(model):
    (mods, snrs, lbl), (X_train, Y_train), (X_val, Y_val), (X_test, Y_test), (train_idx, val_idx, test_idx), (XX_train, XX_test, XX_val) = \
        load_data(my_x, my_mods, my_snrs, my_lbl, 0, my_xx)
    in_shp = list(X_train.shape[1:])
    classes = mods
    # 绘制混淆矩阵
    ############### 已修改 #####################
    test_Y_hat = model.predict([X_test, X1_test, X2_test, XX_test, XX1_test, XX2_test],
                               batch_size=batch_size)
```

## 使用 Python 进行信号处理

```python
    confnorm, _, _ = calculate_confusion_matrix(Y_test, test_Y_hat, classes)

    plot_confusion_matrix(confnorm, labels=classes)

    # calculate_accuracy_each_snr(Y_test, test_Y_hat, classes)
    #####################################

    ######## 数据扩展维度函数 #######

    def get_test_data(input_val, test_SNRs, snr):
        output_val = input_val[obj_numpy.where(obj_numpy.array(test_SNRs) == snr)]
        return output_val

    # 绘制混淆矩阵
    acc = {}
    acc_mod_snr = obj_numpy.zeros((len(classes), len(snrs)))
    i = 0
    for snr in snrs:
        test_SNRs = [lbl[x][1] for x in test_idx]
        test_X_i = get_test_data(X_test, test_SNRs, snr)
        test_X1_i = get_test_data(X_test1, test_SNRs, snr)
        test_X2_i = get_test_data(X_test2, test_SNRs, snr)
        test_Y_i = get_data(Y_test, test_SNRs, snr)
        ##################### 已修改 ########################
        test_XX_i = get_test_data(XX_test, test_SNRs, snr)
        test_XX1_i = get_test_data(XX_test1, test_SNRs, snr)
        test_XX2_i = get_test_data(XX_test2, test_SNRs, snr)

        ############### 已修改 ########################

        test_Y_i_hat = model.predict([test_X_i, test_X1_i, test_X2_i, test_XX_i, test_XX1_i, test_XX2_i])
        #####################################
        confnorm_i, cor, ncor = calculate_confusion_matrix(test_Y_i, test_Y_i_hat, classes)
        acc[snr] = 1.0 * cor / (cor + ncor)

        plot_confusion_matrix(confnorm_i, labels=classes, title="卷积网络混淆矩阵 (SNR=%d)(ACC=%2f)" % (snr, 100.0 * acc[snr]), save_filename='image[%d]' % snr)

        acc_mod_snr[:, i] = obj_numpy.round(obj_numpy.diag(confnorm_i) / obj_numpy.sum(confnorm_i, axis=1), 3)
        i = i + 1
    print(acc)

    # 在一张图中绘制每种调制方式的准确率
    dis_num = 4
    for g in range(int(obj_numpy.ceil(acc_mod_snr.shape[0] / dis_num))):
        assert (0 <= dis_num <= acc_mod_snr.shape[0])
        beg_index = g * dis_num
        end_index = obj_numpy.min([(g + 1) * dis_num, acc_mod_snr.shape[0]])

        plt.figure(figsize=(12, 10))
        plt.xlabel("信噪比")
        plt.ylabel("分类准确率")
        plt.title("每种调制方式的分类准确率")

        for i in range(beg_index, end_index):
            plt.plot(snrs, acc_mod_snr[i], label=classes[i])
            print(snrs, acc_mod_snr[i])
            for x, y in zip(snrs, acc_mod_snr[i]):
                plt.text(x, y, y, ha='center', va='bottom', fontsize=8)

        plt.legend()
        plt.grid()
```

#### 1.6 结论

对于自动调制分类，文献中已提出了多种基于似然比、特征提取和深度学习方法的方法。然而，根据文献，深度学习优于特征提取技术。本章重点介绍了使用深度学习框架进行自动特征提取。考虑了四种最先进的模型（CNN、CLDNN、MCCLDNN 和 BMCCLDNN）。结果表明，BMCCLDNN 优于其他模型，并实现了显著的分类准确率。本章还讨论了所有四种模型的实现、训练数据准备以及最终的预测。

## 致谢

我们感谢那些在网上公开其代码实现以供扩展的研究人员。

## 参考文献

[1] Zhu Z and Nandi A 2015 *Automatic Modulation Classification: Principles, Algorithms and Applications* (Hoboken, NJ: Wiley)
[2] Teng C-F, Chou C-Y, Chen C-H and Wu A-Y 2020 Accumulated polar feature-based deep learning for efficient and lightweight automatic modulation classification with channel compensation mechanism arXiv:2001.01395
[3] Meng F, Chen P, Wu L and Wang X 2018 Automatic modulation classification: a deep learning enabled approach *IEEE Trans. Veh. Technol.* **67** 10760–72
[4] Chen S, Zhang Y, He Z, Nie J and Zhang W 2020 A novel attention cooperative framework for automatic modulation recognition *IEEE Access* **8** 15673–86
[5] Xu J L, Su W and Zhou M 2010 Likelihood-ratio approaches to automatic modulation classification *IEEE Trans. Syst., Man, and Cybernet., Part C: Appl. Rev.* **41** 455–69
[6] Chavali V G and Da Silva C R 2011 Maximum-likelihood classification of digital amplitude-phase modulated signals in flat fading non-gaussian channels *IEEE Trans. Commun.* **59** 2051–6
[7] Headley W C and da Silva C R 2010 Asynchronous classification of digital amplitude-phase modulated signals in flat-fading channels *IEEE Trans. Commun.* **59** 7–12
[8] Dobre O A, Abdi A, Bar-Ness Y and Su W 2006 Cyclostationarity-based blind classification of analog and digital modulations *MILCOM 2006 IEEE Military Communications Conf.* (Piscataway, NJ: IEEE) pp 1–7
[9] Camara T V, Lima A D, Lima B M, Fontes A I, Martins A D M and Silveira L F 2019 Automatic modulation classification architectures based on cyclostationary features in impulsive environments *IEEE Access* **7** 138512–27
[10] Swami A and Sadler B M 2000 Hierarchical digital modulation classification using cumulants *IEEE Trans. Commun.* **48** 416–29
[11] Wu H-C, Saquib M and Yun Z 2008 Novel automatic modulation classification using cumulant features for communications via multipath channels *IEEE Trans. Wireless Commun.* **7** 3098–105
[12] Li W, Dou Z, Qi L and Shi C 2019 Wavelet transform based modulation classification for 5g and UAV communication in multipath fading channel *Phys. Commun.* **34** 272–82
[13] Azzouz E E and Nandi A K 1995 Automatic identification of digital modulation types *Signal Process.* **47** 55–69
[14] Popoola J J and Van Olst R 2011 A novel modulation-sensing method *IEEE Veh. Technol. Mag.* **6** 60–9
[15] Zhang Z, Li Y, Zhu X and Lin Y 2017 A method for modulation recognition based on entropy features and random forest *2017 IEEE Int. Conf. on Software Quality, Reliability and Security Companion (QRS-C)* (Piscataway, NJ) (IEEE) pp 243–6
[16] Zhang X, Chen J and Sun Z 2017 Modulation recognition of communication signals based on SCHKS-SSVM *J. Syst. Eng. Electron.* **28** 627–33
[17] Wang D, Zhang M, Cai Z, Cui Y, Li Z, Han H, Fu M and Luo B 2016 Combating nonlinear phase noise in coherent optical systems with an optimized decision processor based on machine learning *Opt. Commun.* **369** 199–208
[18] Wong M D and Nandi A K 2004 Automatic digital modulation recognition using artificial neural network and genetic algorithm *Signal Process.* **84** 351–65
[19] O’Shea T J, Corgan J and Clancy T C 2016 Convolutional radio modulation recognition networks *Int. Conf. on Engineering Applications of Neural Networks (Berlin)* (Springer) pp 213–26
[20] Zhang Z, Wang C, Gan C, Sun S and Wang M 2019 Automatic modulation classification using convolutional neural network with features fusion of spwvd and bjd *IEEE Trans. Signal Inform. Process. Networks* **5** 469–78
[21] Zhang Z, Luo H, Wang C, Gan C and Xiang Y 2020 Automatic modulation classification using cnn-lstm based dual-stream structure *IEEE Trans. Veh. Technol.* **69** 13521–31
[22] Li Y, Shao G and Wang B 2019 Automatic modulation classification based on bispectrum and cnn *2019 IEEE 8th Joint Int. Information Technology and Artificial Intelligence Conf. (ITAIC)* (Piscataway, NJ: IEEE) pp 311–6
[23] Wang J, Gui G and Sari H 2021 Generalized automatic modulation recognition method based on distributed learning in the presence of data mismatch problem *Phys. Commun.* **48** 101428
[24] Hou C, Li Y, Chen X and Zhang J 2021 Automatic modulation classification using kelm with joint features of cnn and lbp *Phys. Commun.* **45** 101259
[25] Lyu Z, Wang Y, Li W, Guo L, Yang J, Sun J, Liu M and Gui G 2020 Robust automatic modulation classification based on convolutional and recurrent fusion network *Phys. Commun.* **43** 101213
[26] Wang Y, Wang J, Zhang W, Yang J and Gui G 2020 Deep learning-based cooperative automatic modulation classification method for mimo systems *IEEE Trans. Veh. Technol.* **69** 4575–9
[27] Moulay H, Djebar A, Dehri B and Dayoub I 2022 Dendrogram-based artificial neural network modulation classification for dual-hop cooperative relaying communications *Phys. Commun.* **55** 101929
[28] Bouchenak S, Merzougui R, Harrou F, Dairi A and Sun Y 2022 A semi-supervised modulation identification in mimo systems: a deep learning strategy *IEEE Access* **10** 76622–35
[29] Wang Y, Gui J, Yin Y, Wang J, Sun J, Gui G, Gacanin H, Sari H and Adachi F 2020 Automatic modulation classification for mimo systems via deep learning and zero-forcing equalization *IEEE Trans. Veh. Technol.* **69** 5688–92
[30] Gao Z, Zhu Z and Nandi A K 2020 Modulation classification in mimo systems with distribution test ensemble *IEEE Access* **8** 128819–29
[31] Chang S, Huang S, Zhang R, Feng Z and Liu L 2021 Multitask-learning-based deep neural network for automatic modulation classification *IEEE Internet Things J.* **9** 2192–206
[32] Qi P, Zhou X, Zheng S and Li Z 2020 Automatic modulation classification based on deep residual networks with multimodal information *IEEE Trans. Cogn. Commun. Netw.* **7** 21–33
[33] Che J, Wang L, Bai X, Liu C and Zhou F 2022 Spatial-temporal hybrid feature extraction network for few-shot automatic modulation classification *IEEE Trans. Veh. Technol.* **71** 13387–92
[34] Xu J, Luo C, Parr G and Luo Y 2020 A spatiotemporal multi-channel learning framework for automatic modulation recognition *IEEE Wireless Commun. Letters* **9** 1629–32
[35] Pathak N K and Bajaj V 2023 Automatic modulation classification using bimodal parallel multichannel deep learning framework for spatial multiplexing MIMO system *Phys. Commun.* **59** 102071
[36] West N E and O’Shea T 2017 Deep architectures for modulation recognition *2017 IEEE Int. Symp. on Dynamic Spectrum Access Networks (DySPAN)* (Piscataway, NJ: IEEE) pp 1–6

## 使用Python进行信号处理

[37] Emam A, Shalaby M, Aboelazm M A, Bakr H E A and Mansour H A 2020 CNN、LSTM和CLDNN模型在无线电调制分类中的比较研究 *2020年第12届电气工程国际会议 (ICEENG) (Piscataway, NJ)* (IEEE) pp 190–5

[38] Sainath T N, Vinyals O, Senior A and Sak H 2015 卷积、长短期记忆、全连接深度神经网络 *2015年IEEE声学、语音和信号处理国际会议 (ICASSP) (Piscataway, NJ: IEEE)* pp 4580–4

[39] https://github.com/wzjialang/MCLDNN 2020 *用于自动调制识别的时空多通道学习框架*


## 第2章

### 将B值和经验等效性假设检验应用于智力和发展障碍脑电图数据

Mozhdeh Saghalaini, Zahra Ghanbari 和 Mohammad Hassan Moradi

在本章中，我们采用一个两步假设检验流程，利用脑电图信号来比较智力和发展障碍个体与典型发育对照组。脑电图数据在参与者静息态和音乐刺激期间记录，并使用一个全自动且稳健的流程进行预处理。从预处理后的数据中提取特征，并将其输入到两步假设检验框架中。该两步流程结合了传统的假设检验和等效性检验方法，并采用从输入数据估计的经验等效性边界。根据我们的结果，该方法能够精确比较与IDD和TDC相关的特征，从而有助于识别与该障碍相关的独特特征。

#### 2.1 引言

IDD是一组以认知、社会和适应功能受损为特征的神经发育障碍。这些障碍影响着全球数百万人，IDD个体通常需要针对其特定需求的大量支持和干预。IDD患者面临着显著的健康差异，这可归因于多种因素，如医疗保健获取有限、不利的健康决定因素以及被排除在公共卫生和预防保健计划之外[1-3]。全球报告一致强调了IDD个体医疗服务方面存在的差距。尽管全球IDD个体数量不断增加，但这一人群仍然脆弱[4]。因此，需要有解决方案来准确评估这些障碍及其程度。理解这些障碍的一种方法是通过分析大脑功能，研究表明IDD个体与TDC个体的大脑功能存在差异[5, 6]。近年来，神经影像学研究为IDD的神经机制以及IDD与TDC组之间的差异提供了见解[7, 8]。

在本章中，我们使用了一个包含IDD个体和无IDD对照组的脑电图数据集。该数据集是目前唯一可用的、研究音乐刺激对IDD参与者影响的脑电图数据集[9]。

我们的目标是使用Zhao *等人* [10]提出的两步假设检验程序，比较IDD组和TDC组之间的大脑功能，以便根据脑电图相关特征区分IDD和TDC受试者。上述两步程序包括一个传统的假设检验阶段和一个等效性检验阶段，其中等效性边界从输入数据中估计。在适当的预处理和去噪（数据集中已提供）之后，提取特征。小波分解和统计分析的独特结合，使得能够全面探索大脑动态，从而有助于识别指示IDD的脑电图特征[11, 12]。

功率谱密度是脑电图信号常用的特征提取方法，它表示信号功率或能量随频率的分布。在脑电图分析中，PSD用于识别与特定大脑活动相关的频带，如alpha波（8-12 Hz）、beta波（12-30 Hz）、theta波（4-8 Hz）和gamma波（30-45 Hz）。PSD可以使用多种方法估计，例如傅里叶变换、Welch方法和自回归建模。多项研究已将PSD用作脑电图分析中的特征提取方法。例如，在Behampour *等人* 的一项研究中，PSD被用于提取重度抑郁症患者的脑电图信号特征[13]。该研究发现，患者与无重度抑郁症对照组在theta和alpha频带的PSD上存在显著差异。在Andrzejak *等人* 的另一项研究中，通过观察包括健康、发作间期和发作期信号在内的各种脑电图信号的PSD显著差异，证明了PSD作为频域特征提取方法的有效性[14]。研究发现，theta和alpha频带的PSD在发作间期和发作期状态之间存在显著差异。基于先前的相关工作，本研究使用小波变换和PSD特征，并将其作为输入提供给我们的两步假设检验框架。

我们的研究建立在先前使用各种神经影像技术研究IDD个体大脑功能的基础上[15, 16]。此外，它与神经影像数据分析统计方法的最新进展一致，这些进展强调了稳健和自动化的预处理流程以及两阶段假设检验方法的重要性[17, 18]。本研究的目的是增进对这种疾病的理解，并为受IDD影响的个体提供适当的干预或支持。

本章组织如下：首先，将讨论数据和预处理。在特征提取部分，将阐述提取的特征及其在特征矩阵中的排列。第四部分专门描述统计方法及其在Python环境中的实现。在下一节中，将展示不同状态下算法的结果和输出，最后一节包含本章的结论。

#### 2.2 材料

在本节中，将说明数据集和预处理方法。此外，还将解释特征和特征提取方法。然后，我们将探讨假设检验的两阶段程序。

##### 2.2.1 数据集

本研究使用的脑电图数据集是一个独特的资源，因为它是目前唯一可用的、专注于接触音乐刺激的IDD个体的数据集。值得注意的是，IDD人群在使用传统的密集电极和有线脑电图采集系统时通常会感到不适，这可能会影响数据质量。为了克服这个问题，本研究使用了无线、便携且电极较少的脑电图采集系统，例如EMOTIV的EPOC [19]。本研究中使用的设备设计具有玩具般的外观，并包含了上述特点。这种设计选择旨在提高IDD参与者对设备的接受度，最终获得高质量的数据。

本研究使用的数据集提供了来自IDD和TDC组受试者的高质量脑电图数据的宝贵集合。因此，它成为研究和区分这两组在音乐刺激下表现出的皮层大脑动态的宝贵资源。

脑电图信号采集自总共十四名参与者，包括七名TDC和七名IDD个体。使用了EMOTIV EPOC+数据采集系统。本研究使用的数据包括以128 Hz采样率记录的14通道脑电图数据。电极放置遵循国际10-20系统，包括AF3、P7、O1、O2、P8、T7、T8、F7、F3、FC5、FC6、F4、F8和AF4通道。

参与者被要求休息两分钟，然后听音乐两分钟。原始和预处理后的数据整理在表2.1中，该表包含了IDD和TDC组的参与者ID、年龄、性别和文件名。关于IDD参与者的更多信息在表2.2中提供。

IDD参与者的年龄在26至31岁之间，平均年龄为28.28 ± 2.05。他们的智商范围为52至68，平均智商为59.143 ± 5.33，社会商数范围为57至62，平均社会商数为60 ± 2.08。与此同时，TDC参与者的年龄在20至24岁之间，平均年龄为21.28 ± 1.60。

实验包含两个不同的阶段。在初始阶段，参与者被指示保持静息状态两分钟。随后，参与者接受两分钟的音乐刺激，包括一段宁静的

表 2.1. 参与者数据 [9]。

| 参与者 ID | 组别 | 年龄 | 性别 | 条件 |
|---|---|---|---|---|
| NDS001 | IDD | 28 | 男 | 静息/音乐 |
| NDS002 | IDD | 26 | 男 | 静息/音乐 |
| NDS003 | IDD | 26 | 男 | 静息/音乐 |
| NDS004 | IDD | 28 | 男 | 静息/音乐 |
| NDS005 | IDD | 31 | 男 | 静息/音乐 |
| NDS006 | IDD | 31 | 男 | 静息/音乐 |
| NDS007 | IDD | 28 | 男 | 静息/音乐 |
| CGS01 | TDC | 20 | 男 | 静息/音乐 |
| CGS02 | TDC | 21 | 男 | 静息/音乐 |
| CGS03 | TDC | 20 | 男 | 静息/音乐 |
| CGS04 | TDC | 23 | 男 | 静息/音乐 |
| CGS05 | TDC | 24 | 男 | 静息/音乐 |
| CGS06 | TDC | 20 | 男 | 静息/音乐 |
| CGS07 | TDC | 21 | 男 | 静息/音乐 |

表 2.2. IDD 参与者的附加行为信息，例如面部表情（情绪）、音乐理解力、智商和社交商 [9]。

| 参与者 ID | 智商 | 社交商 | 音乐感知 | 面部表情 |
|---|---|---|---|---|
| NDS001 | 68 | 60 | 享受 | 平静 |
| NDS002 | 59 | 62 | 享受 | 攻击性 |
| NDS003 | 59 | 62 | 享受 | 攻击性 |
| NDS004 | 54 | 57 | 享受 | 平静 |
| NDS005 | 52 | 59 | 享受 | 放松 |
| NDS006 | 59 | 58 | 享受 | 专注 |
| NDS007 | 63 | 62 | 享受 | 放松 |

通过耳机播放钢琴旋律。为了尽量减少潜在的视觉干扰，参与者被特别要求在整个实验过程中保持闭眼。在整个实验期间持续采集 EEG 数据，随后将其分割为对应于静息状态和音乐刺激期的独立数据集 [9]。

##### 2.2.2 预处理

原始 EEG 数据经过了一个全自动的内部预处理流程 [20]。执行了以下步骤（图 2.1）[9]：

# 使用 Python 进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_52_0.png)

图 2.1. 预处理流程 [20]。

1.  将数据集加载到 EEGLAB 中。
2.  对 14 通道 EEG 数据进行带通滤波，下限截止频率设置为 1 Hz，上限截止频率设置为 30 Hz。为了消除 50/60 Hz 的工频噪声并减少 epoch 边界的伪迹，应用了 CleanLine 插件。
3.  生成了一个自定义的通道位置文件，其中包含了专门为 EMOTIV EPOC 设备映射到 10-20 系统的电极球面坐标。
4.  采用独立成分分析（ICA）将数据分解为其组成的独立成分，以便识别并随后移除伪迹。ICA 分解使用了带有自然梯度特征的 logistic infomax 算法进行。
5.  使用 ADJUST 插件进行自动伪迹检测，该插件根据每个独立成分的空间和时间特征来检测眨眼、垂直和水平眼动以及一般的不连续性。为了确保在保留有价值数据的同时有效移除伪迹，选择了被 ADJUST 认为最有问题的两个成分进行剔除。
6.  通过选择在五个不同特征上累积阈值超限最高的两个独立成分，执行了自动伪迹剔除。
7.  在移除已识别的成分后，重建了经过滤波且无伪迹的 EEG 数据 [20]。

#### 2.3 特征提取

在本节中，我们描述了为比较 IDD 和 TDC 组的 EEG 信号而选择的特征提取方法。这些方法是离散小波变换（DWT）和功率谱密度（PSD）。DWT 为我们提供了细粒度和粗粒度的信息。从计算小波系数中得出统计特征，如能量、均值和标准差。根据 Guler 等人 [21] 的研究，这些特征提供了区分 IDD 和 TDC 组的定量度量 [21]。此外，PSD 分析提供了对不同频段功率分布的见解，这可以揭示 IDD 组与 TDC 组相比的独特模式。这些特征提取方法共同促进了对 EEG 数据的全面分析，有助于识别与 IDD 相关的有意义的标志物。

##### 2.3.1 DWT

本研究中使用的特征提取方法涉及将 DWT 应用于预处理后的 EEG 数据。该方法的主要目标是捕获 EEG 信号中与 IDD 特别相关的基本信息 [11]。该技术允许识别重要的信号特征，例如突变、复杂性和相似性 [12]。

DWT 是一种成熟的信号处理技术，广泛应用于包括 EEG 分析在内的各个领域 [22]。它将 EEG 信号分解为不同的频率子带，提供了对潜在神经活动的全面表示。在本研究中，选择了四阶 Daubechies 小波（db4）作为分解过程的小波母函数。db4 小波因其在捕获信号的高频和低频分量方面的有效性而被广泛用于 EEG 信号分析 [23]。

信号分解通过在多个级别上应用 DWT 来执行，从而生成细节系数和近似系数。在我们的研究中，信号被分解为六个级别 [24]。细节系数捕获信号的高频分量，而近似系数代表低频分量。这种多级分解允许对不同频段的 EEG 信号进行详细检查 [11, 23]。

为了量化和分析提取的小波系数，计算了统计特征，包括能量、均值和标准差 [12]。能量通过小波系数的平方值求和来计算。它代表了信号整体强度的度量。均值代表系数的平均值，表示信号的中心趋势。标准差量化了系数围绕均值的离散度或变异性。IDD 和 TDC 组在静息和音乐刺激两种状态下的 DWT 特征矩阵排列如图 2.2 和 2.3 所示。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_54_0.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_54_1.png)

##### 2.3.2 PSD

在研究 IDD 和 TDC 个体的背景下，PSD 分析可以提供关于两组之间神经活动差异的见解。研究表明，与 TDC 个体相比，IDD 个体的 PSD 表现出改变。例如，Hatzigeorgiadis *等人* [25] 发现，与 TDC 个体相比，唐氏综合症个体在 alpha 频段的功率较低。同样，Zambrano *等人* [26] 发现，自闭症谱系障碍个体在多个频段（包括 alpha、beta 和 gamma）的 PSD 模式与 TDC 个体存在显著差异。

除了研究 IDD 和 TDC 个体之间的 PSD 差异外，PSD 分析还可用于识别与认知和行为过程相关的特定频段。例如，alpha 频段与注意力和放松有关，而 beta 频段与运动活动和认知处理有关 [27]。研究还表明，gamma 频段活动与视觉处理和记忆有关 [28]，而 theta 频段活动与工作记忆和注意力有关 [27]。

总的来说，PSD 分析是研究 IDD 和 TDC 个体神经活动的一项有价值的技术。通过检查两组之间的 PSD 差异并识别与认知和行为过程相关的特定频段，研究人员可以更好地理解 IDD 的潜在神经机制，并制定更有针对性的干预措施。

根据前面提到的要点，为了分析 IDD 和 TDC 组之间的共性和差异，从每个预处理信号中提取了 alpha、beta、theta 和 gamma 频段的功率谱特征。

在两种状态下，为 IDD 和 TDC 组生成了 PSD 特征矩阵，如图 2.4 和 2.5 所示。

在音乐刺激模式下，IDD 和 TDC 组提取的特征值（DWT 和 PSD）如图 2.6 所示。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_55_0.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_56_0.png)

(a) 静息状态
(b) 音乐刺激

图 2.5. TDC 组在 (a) 静息状态和 (b) 音乐刺激下的 PSD 特征矩阵结构。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_56_1.png)

(a) alpha 频带的 PSD
(b) beta 频带的 PSD
(c) DWT 系数的能量
(d) DWT 系数的均值

图 2.6. 音乐刺激下提取的部分特征值，(a) alpha 频带的 PSD，(b) beta 频带的 PSD，(c) DWT 系数的能量，以及 (d) DWT 系数的均值。

#### 2.4 统计方法

本节提出了一种新颖的两阶段假设检验程序，该程序将传统的假设检验与使用 EEB 的等效性检验程序相结合。其目的是通过将实际或科学意义纳入 P 值或置信区间的解释中，来解决统计假设检验的可重复性和透明度问题。在本节中，介绍了从数据中估计的 B 值和 EEB 的概念，它们提供了一种数据驱动的方法来提高研究结果的可重复性。此外，本节还解释了该程序的制定、等效性界限的选择，以及对 B 值和 EEB 统计特性的探索。随后，提供了 Python 代码的详细描述。

##### 2.4.1 基于 EEB 的两阶段假设检验

美国统计协会于 2016 年发布了一份关于 P 值的重要政策声明，强调了由于对科学发现的可重复性和可复制性的日益担忧，应正确使用和解释 P 值。为了提高统计假设检验的可靠性和透明度，专家们提出将 P 值或置信区间与实际或科学意义相结合。等效性检验是这一思想的延伸，旨在在假设参数明显不相等的情况下，建立参数之间的非劣效性或相似性 [29]。

等效性检验带来了一系列挑战，尤其是在定义科学意义或等效性方面，这可能是主观的且缺乏道德考量。确定适当的等效性界限至关重要，因为它们指定了两个组或参数被视为等效的范围。然而，选择这些界限可能是主观的，并且预定义的界限可能并不总是可用的 [30]。

为了克服这些挑战，引入了两个基本概念：B 值和 EEB。在等效性检验中，选择相似范围至关重要，这取决于效应大小等因素。B 值代表置信区间界限的最大幅度。它是导致在等效性检验中拒绝原假设的最小对称等效性界限。重要的是，报告 B 值允许读者应用他们偏好的界限，类似于在解释 P 值时选择错误率。

另一方面，EEB 提供了一种数据驱动的方法来确定等效性界限。它代表了当真实等效性成立时，会导致等效性结论的最小等效性界限。EEB 提高了研究结果的可重复性，特别是在没有预定义等效性界限的情况下，或者当读者有兴趣应用不同的界限时 [10]。

提出的两阶段检验程序将传统的假设检验与等效性检验相结合，利用 EEB。该过程首先进行标准的双样本 *t* 检验以评估组间差异。如果无法拒绝原假设，表明没有足够的差异证据，则进入第二阶段。在这一阶段，我们使用 EEB 进行等效性检验（图 2.7）。这一顺序过程确保了对所研究组之间的差异和等效性进行全面评估 [10]。

为了更详细地研究此方法，考虑一个具有以下假设的双样本 *t* 检验：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_58_0.png)

**图 2.7.** 两阶段假设检验方法的算法流程 [10]。改编自 [10] John Wiley & Sons. [© 2022 John Wiley & Sons, Ltd.]。

$$H_0: \delta = 0 \quad \text{vs} \quad H1: \delta = 1. \tag{2.1}$$

要进行传统的假设检验，需要建立一个置信区间。置信水平为 $100 \times (1 - \alpha)\%$ 的区间表示为 $[\text{LB}_0, \text{UB}_0]$。这里，delta 表示两组之间的平均差。因此，我们可以写成：

$$\text{LB}_0 = \hat{\delta} - t_{\nu, 1-\frac{\alpha}{2}} S, \tag{2.2}$$
$$\text{UB}_0 = \hat{\delta} + t_{\nu, 1-\frac{\alpha}{2}} S, \tag{2.3}$$

其中 $t_{\nu, 1-\frac{\alpha}{2}}$ 是自由度为 $\nu$ 的 $t$ 分布的 $100 \times (1 - \alpha)\%$ 分位数，且 $\hat{\delta} = \overline{x}_1 - \overline{x}_2$，其中 $\overline{x}_i$ 是第 $i$ 组的样本均值。$S$ 的值使用以下公式计算，其中 $S$ 表示 $S_{\text{pooled}}$：

$$S = \sqrt{\frac{1}{n_1} + \frac{1}{n_2}} \times \sqrt{\frac{(n_1 - 1)S_1^2 + (n_2 - 1)S_2^2}{n_1 + n_2 - 2}}. \tag{2.4}$$

在此方程中，$S_1$ 和 $S_2$ 代表两个样本集的标准差，而 $n_1$ 和 $n_2$ 代表每个样本集中的模式数量。检验原假设的第一步涉及检查零是否落在置信区间 $[\text{LB}_0, \text{UB}_0]$ 内。如果零落在此区间内，则无法直接得出所研究的两组是否对应的结论。Zhao *et al* [10] 提出的方法涉及从数据中提取等效区间 (EEB)。EEB 被定义为等效性检验的界限，当两组均值之间的真实差异位于等效区间内时，该检验以概率 $\beta$ 拒绝原假设。

假设 $\delta = \mu_1 - \mu_2$ 是被比较的两组之间的平均差，以及两个平均值相等的原假设（$H_0$: $\delta = 0$），显著性水平为 $\alpha$，概率为 $\beta \in (0,1)$，由此产生的 $C$ 值确定了等效区间 (EEB)。$\beta$ 水平下的 EEB 值可按如下方式计算：

$$\text{EEB}_{\alpha}(\beta, |, C) = \inf \{b: F_B(b) C, H_0 \geqslant \beta\}; b \in [0, \infty). \tag{2.5}$$

上述方程表示 EEB 值，它基于显著性水平、概率 $\beta \in (0,1)$ 以及在原假设 $\delta = 0$ 下的假设检验结果 $C$ 来确定。$C$ 的值可以指示区间中是否存在零。不存在零，或者如果结果事先未知，则导致 B 的极限分布。$F_B$ 函数表示 $B$ 的条件累积分布函数，其中 $B$ 的累积分布函数为：

$$F_B(x, |, H_0) = \begin{cases} 0 & \text{if } x < St_{v, 1-\alpha} \ 2F_t\left(\frac{x}{S} - t_{v, 1-\alpha}; v\right) - 1 & \text{if } x \geqslant St_{v, 1-\alpha} \end{cases} \tag{2.6}$$

为了获得区间 $[\text{LB}_0, \text{UB}_0]$ 中存在或不存在零这两种状态的 EEB 值，可以使用以下公式：

$$\text{EEB}_{\alpha}(\beta, |, 0 \in [\text{LB}_0, \text{UB}_0]) = SF_t^{-1}\left(\frac{\beta(1 - \alpha) + 1}{2}; v\right) + t_{v, 1-\alpha}, \tag{2.7}$$

$$\text{EEB}_{\alpha}(\beta, |, 0 \notin [\text{LB}_0, \text{UB}_0]) = SF_t^{-1}\left(1 - \frac{\alpha(1 - \beta) + 1}{2}; v\right) + t_{v, 1-\alpha}. \tag{2.8}$$

自由度为 $\nu$ 的 $t$-Student 分布的累积分布函数的逆函数表示为 $F_t^{-1}$。

所提出的比较两组均值的方法是使用 EEB 的两阶段检验。该方法的一般算法如图 2.7 所示。

$$\Delta_{\alpha}^0(\beta) = \text{EEB}_{\alpha}(\beta, |, 0 \in [\text{LB}_0, \text{UB}_0]), \tag{2.9}$$

$$\Delta_{\alpha}^1(\beta) = \text{EEB}_{\alpha}(\beta, |, 0 \notin [\text{LB}_0, \text{UB}_0]). \tag{2.10}$$

所提出的比较两组均值的两阶段方法涉及双样本 $t$ 检验作为第一步。随后，根据在显著性水平 alpha 下零是否落在区间 $[\text{LB}_0, \text{UB}_0]$ 内，将变量 $r$ 赋值为零或一：

$$r = \begin{cases} 0; \text{if } 0 \in 100 \times (1 - \alpha)\% \text{ CI} \ 1; \text{if } 0 \notin 100 \times (1 - \alpha)\% \text{ CI} \end{cases} \tag{2.11}$$

算法的第二步取决于 $r$ 的值（图 2.7）。在第二阶段，计算 EEB 值，并检查置信区间的重叠情况

区间以及所获得的EEB区间表明所研究的两个集合之间存在等效性。需要强调的是，如果错误地拒绝了零假设，单独使用EEB可能并不总能产生准确的结果。因此，采用条件EEB（以β为条件）是一种更审慎的方法。

##### 2.4.2 实现（Python代码）

在文献[10]中，两阶段假设检验方法被应用于两个数据集：包含三种鸢尾花植物特征的Iris数据集，以及与自闭症谱系障碍儿童相关的数据集。作者利用R软件环境实现了所提出的方法，并在此环境中开发了一个名为‘B-value’的包[10]。我们在Python环境中为IDD和TDC受试者的EEG数据实现了该算法。

以下部分包含Python代码的描述，以及对其各自功能的简要说明。首先，导入必要的库，如pandas、math、seaborn、numpy、scipy.stats和matplotlib。然后，定义alpha、delta和beta的常数值。以下函数按顺序调用：

- **features ()**：

在此函数中，第一步是上传数据。随后，提示用户选择他们希望在IDD和TDC组之间进行比较的特征（图2.8），包括DWT特征（DWT系数的能量、均值和标准差）以及在两种模式之一（静息或听音乐）下计算的对应于频带（theta、alpha、beta或gamma）的PSD。

一旦在可用模式之一中提取了所需的特征，就计算相应IDD和TDC类别的均值和方差。随后，使用以下关系确定自由度：

$$\nu = n_1 + n_2 - 2. \tag{2.12}$$

函数的输出是所选特征的值，包括均值、方差、自由度以及两个类别之间的差异。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_60_0.png)

- **plot_in** (idd, tdc)：通过接受两组选定的特征值，此函数生成一个散点图，说明数据的离散程度。
- **stage_1_1** (t, nu, s1_idd, s2_tdc, idd_mean, tdc_mean, idd, tdc)：此函数的输入参数包括特征值、它们的均值和方差、*t*值，以及使用5%显著性水平和70自由度（根据数据点数量确定）从*t*分布计算出的自由度[31]。此函数是前面提到的两步法中的第一步。它使用*t*检验计算检验的置信区间，并验证零是否位于该区间内。根据此调查的结果，如果零存在于区间内，则变量*r*被赋值为零；如果不存在，则赋值为一。
- **stage_1_2a** (idd_level, s, nu, betha, alpha, t, lower_band, upper_band)：当零包含在获得的置信区间内时，执行此函数。在这种情况下，函数使用提供的beta、alpha、自由度、$S_{pooled}$和置信区间范围输入来计算EEB的值。然后检查获得的等效区间是否覆盖置信范围。根据此检查的结果，函数生成所需的输出*C*。
- **stage_1_2b** (idd_level, s, nu, betha, alpha, t, lower_band, upper_band)：当*r*的值为1（表示零未包含在置信区间内）时，此函数的功能与前一个函数类似。需要注意的是，在计算EEB值时，使用的是生存概率函数的逆，而不是累积分布函数的逆。这两个函数之间的关系如下：

$R(t) = 1 - F(t).$ (2.13)

- **plot_out** (lower_band, upper_band, EEB)：此函数的目标是通过绘制置信区间和等效性来可视化输出，这些基于从前一个函数获得的值。其主要目的是提供统计结果的可视化表示。

下表总结了定义函数的输入、输出和性能（表2.3）。

#### 2.5 结果

在本节中，我们分析算法在两种不同状态（静息和听音乐）下，对四个频带（theta、alpha、beta和gamma）的PSD以及三个DWT系数特征（能量、均值和标准差）的输出。以下是$\beta = 0.8$和$\alpha = 25\%$的结果。为此，我们以两种方式进行比较。

# 使用Python进行信号处理

表2.3. Python代码及其函数总结。

| 名称 | 输入 | 输出 | 功能 |
| :--- | :--- | :--- | :--- |
| features | — | 算法数据（两组的选择性特征）、均值、方差、自由度 | 数据准备 |
| Plot_in | 属性值 | — | 绘制输入数据 |
| stage_1_1 | 算法数据（两组的选择性特征）、均值、方差、自由度、$t$ | 置信区间范围、$S_{pooled}$、$r$ | 两步法的第一步 |
| stage_1_2a | Beta、alpha、自由度、$S_{pooled}$和置信区间范围 | EEB、状态$C$ | 两步法的第二步（$r = 0$） |
| stage_1_2b | Beta、alpha、自由度、$S_{pooled}$和置信区间范围 | EEB、状态$C$ | 两步法的第二步（$r = 1$） |
| plot_out | 置信区间和等效性 | — | 输出图 |

##### 2.5.1 相同条件下IDD和TDC两组的比较

在本节中，检查了IDD和TDC两组在静息或音乐刺激两种状态之一下的每类特征。

- IDD和TDC组，theta频带，音乐刺激（图2.9）：

EEB = 11.478148532200255。

$C$ = 等效。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_62_0.png)

- IDD和TDC组，alpha频带，两种状态，音乐刺激（图2.10）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_63_0.png)

**图2.10.** 检查两组的输入值以及置信区间和等效性，输入特征：alpha频带的PSD（音乐刺激）。

EEB = 9.744486770349992。

C = 不确定。

- IDD和TDC组，beta频带，音乐刺激（图2.11）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_63_1.png)

**图2.11.** 检查两组的输入值以及置信区间和等效性，输入特征：beta频带的PSD（音乐刺激）。

EEB = 1.0422407231880821。

C = 不确定。

- IDD和TDC组，gamma频带，音乐刺激（图2.12）：

EEB = 0.006130132556022247。

C = 显著。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_64_0.png)

**图2.12.** 检查两组的输入值以及置信区间和等效性，输入特征：gamma频带的PSD（音乐刺激）。

- IDD和TDC组，theta频带，静息状态（图2.13）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_64_1.png)

**图2.13.** 检查两组的输入值以及置信区间和等效性，输入特征：theta频带的PSD（静息状态）。

EEB = 135.01031573434196。

C = 等效。

- IDD和TDC组，alpha频带，静息状态（图2.14）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_64_2.png)

**图2.14.** 检查两组的输入值以及置信区间和等效性，输入特征：alpha频带的PSD（静息状态）。

EEB = 46.321735893490086。

$C$ = 不确定。

- IDD和TDC组，beta频带，静息状态（图2.15）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_65_0.png)

**图2.15.** 检查两组的输入值以及置信区间和等效性，输入特征：beta频带的PSD（静息状态）。

EEB = 11.343300543316213。

$C$ = 等效。

- IDD和TDC组，gamma频带，静息状态（图2.16）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_65_1.png)

**图2.16.** 检查两组的输入值以及置信区间和等效性，输入特征：gamma频带的PSD（静息状态）。

EEB = 0.00736750241870978。

$C$ = 不确定。

- IDD和TDC组，DWT系数的能量，音乐刺激（图2.17）：

## 使用Python进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_66_0.png)

**图 2.17.** 检验两组输入值、置信区间与等效性，输入特征：DWT系数的能量（音乐刺激）。

EEB = 5.477219777310112e-19。

C = 等效。

- IDD和TDC组，DWT系数的均值，音乐刺激（图2.18）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_66_1.png)

**图 2.18.** 检验两组输入值、置信区间与等效性，输入特征：DWT系数的均值（音乐刺激）。

EEB = 3.957314643261377e-10。

C = 等效。

- IDD和TDC组，DWT系数的标准差，音乐刺激（图2.19）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_66_2.png)

**图 2.19.** 检验两组输入值、置信区间与等效性，输入特征：DWT系数的标准差（音乐刺激）。

$EEB = 5.707419626051214e^{-11}$。

$C = \text{等效}$。

- IDD和TDC组，DWT系数的能量，静息态（图2.20）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_67_0.png)

$EEB = 3.057687790518184e^{-18}$。

$C = \text{等效}$。

- IDD和TDC组，DWT系数的均值，静息态（图2.21）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_67_1.png)

$EEB = 6.175685916585068e^{-10}$。

$C = \text{等效}$。

- IDD和TDC组，DWT系数的标准差，静息态（图2.22）：

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_68_0.png)

**图 2.22.** 检验两组输入值、置信区间与等效性，输入特征：DWT系数的标准差（静息态）。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_68_1.png)

**图 2.23.** 用于比较静息态和音乐刺激的情景。

$EEB = 1.6164491712825884e^{-10}$。

$C = \text{不确定}$。

##### 2.5.2 IDD和TDC各组静息态与音乐刺激的比较

本节对IDD和TDC两个组，分别比较了在静息和音乐刺激两种状态下提取的特征。结果表明，在图2.23的第3、4、5、6、9、10、11、13和14种状态下，平均值是相等的。

#### 2.6 结论

在本章中，我们使用了IDD和TDC受试者在静息和音乐刺激下的EEG数据。这些数据已经过Sareen *et al* [9] 开发的全自动内部预处理流程处理。在随后的一项针对该数据的研究中，使用机器学习算法来区分IDD和TDC两组，但仅检查了静息态数据[32]。因此，由于这是唯一可用的IDD受试者在音乐刺激下的EEG数据，我们决定探究IDD和TDC受试者在静息态和音乐刺激下EEG信号的成因和差异。为此，我们使用PSD和DWT系数提取了特征。然后，在Python环境中实现了两步假设检验方法。

需要提及的是，之前已有研究使用R编程语言比较了Iris数据的平均特征[10]。

通过对四个频段在静息态和音乐刺激两种状态下的PSD分析，观察到在theta频段存在音乐刺激时，IDD和TDC两组之间没有差异。同时，在音乐刺激下，gamma频段揭示了这两组之间的差异。此外，在比较IDD和TDC两组的DWT特征时，除了静息态的标准差外，未观察到显著差异。比较IDD和TDC各组从静息态和音乐刺激中提取的特征，虽然图2.23中的模式1、2、7、8和12未显示相等性，但这并不意味着它们不相等。需要注意的是，所有这些结果都是在$\beta = 0.8$和$\alpha = 25\%$的条件下获得的。通过设定第一类和第二类错误，可以在不同情况下重复检验。根据我们的结果，本章使用的方法适用于区分音乐刺激和静息态下的IDD和TDC两组，并可用于指导研究以调查IDD状况。

## 参考文献

- [1] Lin E, Balogh R, Durbin A, Holder L, Gupta N and Volpe T et al 2019 *Addressing gaps in the health care services used by adults with developmental disabilities in Ontario* ICES
- [2] Australian Government Department of Health and Aged Care 2021 *National roadmap for improving the health of people with intellectual disability* Commonwealth of Australia
- [3] South Australia Health 2020 *SA intellectual disability health service: model of care* Government of South Australia
- [4] Vi L, Jiwa M I and Lunsky Y et al 2023 A systematic review of intellectual and developmental disability curriculum in international pre-graduate health professional education *BMC Med. Educ.* **23** 329
- [5] Carper R A, Moses P, Tigue Z D and Courchesne E 2002 Cerebral lobes in autism: early hyperplasia and abnormal age effects *NeuroImage* **16** 1038–51
- [6] Just M A, Cherkassky V L, Keller T A, Kana R K and Minshew N J 2007 Functional and anatomical cortical underconnectivity in autism: evidence from an FMRI study of an executive function task and corpus callosum morphometry *Cerebral Cortex* **17** 951–61
- [7] Kana R K, Libero L E and Moore M S 2011 Disrupted cortical connectivity theory as an explanatory model for autism spectrum disorders *Phys. Life Rev.* **8** 410–37
- [8] Schipul S E, Keller T A and Just M A 2011 Inter-regional brain communication and its disturbance in autism *Front. Syst. Neurosci.* **5** 10
- [9] Sareen E, Singh L, Varkey B, Achary K and Gupta A 2020 EEG dataset of individuals with intellectual and developmental disorder and healthy controls under rest and music stimuli *Data Brief* **30** 105488
- [10] Zhao Y, Caffo B S and Ewen J B 2022 B-value and empirical equivalence bound: a new procedure of hypothesis testing *Stat. Med.* **41** 964–80
- [11] Mallat S 1999 *A Wavelet Tour of Signal Processing: The Sparse Way* (New York: Academic)
- [12] Daubechies I 1992 *Ten Lectures on Wavelets* (Philadelphia, PA: SIAM)
- [13] Behnampour S, Aarabi A and Pouretemad H R 2021 Extracting features from EEG signals of patients with major depressive disorder using nonlinear dynamics and spectral analysis *Brain Sci.* **11** 222
- [14] Andrzejak R G, Lehnertz K, Mormann F, Rieke C, David P and Elger C E 2001 Indications of nonlinear deterministic and finite-dimensional structures in time series of brain electrical activity: dependence on recording region and brain state *Phys. Rev. E* **64** 061907
- [15] Kana R K, Libero L E and Moore M S 2011 Disrupted cortical connectivity theory as an explanatory model for autism spectrum disorders *Phys. Life Rev.* **8** 410–37
- [16] Schipul S E, Keller T A and Just M A 2011 Inter-regional brain communication and its disturbance in autism *Front. Syst. Neurosci.* **5** 10
- [17] Eklund A, Nichols T E and Knutsson H 2016 Cluster failure: Why fMRI inferences for spatial extent have inflated false-positive rates *Proc. Natl. Acad. Sci.* **113** 7900–5
- [18] Lindquist M A, Wager T D, Kober H, Bliss-Moreau E and Barrett L F 2019 The brain basis of emotion: a meta-analytic review *Behav. Brain Sci.* **42** e95
- [19] EMOTIV EPOC headset (http://emotiv.com/) (accessed 20 January 2020)
- [20] Sareen E, Gupta A, Verma R, Achary G K and Varkey B 2019 Studying functional brain networks from dry electrode EEG set during music and resting states in neurodevelopmental disorder *bioRxiv* 759738 https://doi.org/10.1101/759738
- [21] Guler I and Ubeyli E D 2005 Feature extraction techniques for a brain-computer interface *Biomed. Signal Process. Control* **1** 76–86
- [22] Percival D B and Walden A T 2000 *Wavelet Methods for Time Series Analysis* (Cambridge: Cambridge University Press)
- [23] Vaseghi S 2008 *Advanced Digital Signal Processing and Noise Reduction* (New York: Wiley)
- [24] Anwar T 2020 A machine learning approach for recognizing intellectual development disorder using EEG *Int. Conf. on Biomedical Innovations and Applications (BIA)* (Varna, Bulgaria) pp 9–12
- [25] Hatzigeorgiadis A, Vlachos F, Paraskevopoulou P and Zacharogiannis E 2018 Power spectral analysis of resting electroencephalogram in Down syndrome *J. Intellect. Disabil.* **22** 1–10
- [26] Zambrano D, Hernandez N, Shapson-Coe A, Halder S and Rathore S S 2020 Power spectral density of electroencephalogram signals in autism spectrum disorder: a systematic review and meta-analysis *J. Autism Dev. Disord.* **50** 2858–72
- [27] Klimesch W 1999 EEG alpha and theta oscillations reflect cognitive and memory performance: a review and analysis *Brain Res. Rev.* **29** 169–95
- [28] Tallon-Baudry C, Bertrand O, Delpuech C and Pernier J 1999 Oscillatory gamma-band (30–70 Hz) activity induced by a visual search task in humans *J. Neurosci.* **19** 424–31
- [29] American Statistical Association 2016 Statement on statistical significance and P-values (https://amstat.org/asa/files/pdfs/P-ValueStatement.pdf)
- [30] Johnson A and Brown C 2018 Challenges in equivalence testing: defining scientific significance and equivalence bounds *J. Exp. Res.* **52** 321–35
- [31] Berman H B *T Distribution Calculator* (https://stattrek.com/online-calculator/t-distribution) (accessed 16 February 2023)
- [32] Breitenbach J, Raab D, Fezer E, Sauter D, Baumgartl H and Buettner R 2021 Automatic diagnosis of intellectual and developmental disorder using machine learning based on resting-state EEG recordings *17th Int. Conf. on Wireless and Mobile Computing, Networking and Communications (WiMob)* (Bologna, Italy) pp 7–12


## 第三章

### ECG信号的滤波器设计与去噪技术

Meena Anandan, Manas Kumar Mishra, Akash Kumar Jain, Pandiyarasan Veluswamy 和 Rohini Palanisamy

心电图（ECG）是一种记录心脏电活动的宝贵诊断和监测工具。在采集ECG信号时，基线漂移、运动伪影和电磁干扰等噪声和伪影会影响信号中诊断信息的准确性和可靠性。本章探讨了使用时域滤波器和频率选择性滤波器对ECG信号进行滤波器设计和去噪的技术。解释了时域滤波器，即移动平均滤波器和微分滤波器。此外，还讨论了频率选择性滤波器，如使用不同加窗技术的有限脉冲响应（FIR）滤波器、无限脉冲响应（IIR）滤波器（巴特沃斯和切比雪夫）以及自适应滤波器。这些滤波技术连同其Python实现和滤波器特性一起进行了描述。

#### 3.1 引言

心电图是一种记录电位随时间变化的诊断测试。这些变化是通过心脏心房和心室的收缩和舒张来测量的。为了收缩和舒张，位于右心房的窦房结会产生电脉冲以启动均匀收缩。来自心房的电脉冲在右心室被房室结延迟，以避免心室收缩不均匀。心肌的收缩和舒张产生电位，可以使用ECG记录。这种电位产生P、Q、R、S和T波，其中P波表示心房去极化，QRS波显示心室去极化，T波由心室复极化产生[1]。这些波形的异常定义了人类心脏相关疾病的类型。

如果在采集ECG信号时系统中加入了噪声和伪影，则可能导致心脏异常的误诊。这些噪声和伪影是由于电极与皮肤接触不当、基线漂移、电磁干扰、运动伪影、肌肉收缩和仪器噪声引起的。

基线漂移是一种低频伪影，由身体部位移动、呼吸、电极接触不良和皮肤-电极阻抗引起。运动伪影是由于电极在皮肤上位移导致皮肤-电极阻抗变化而产生的。阻抗在ECG信号中引入了基线变化[2]。电磁或电源线干扰是在ECG信号采集过程中，由于50/60 Hz电源线的电感和电容耦合而产生的。此外，ECG采集设备或人体以及周围电气设备的接地不当也可能引起电磁噪声[3][4]。肌肉伪影是由肌肉收缩的电活动、心脏跳动或身体突然移动产生的高频噪声[5]。仪器噪声是由于ECG设备中电子元件使用不当而产生的。

本章讨论和实现的不同类型的滤波器用于减少这些噪声和伪影。低频噪声，如基线漂移和运动伪影，可以使用带通或高通滤波器来抑制[6]。高频噪声，如电磁干扰或电源线干扰，则使用带阻滤波器和低通滤波器进行滤波。

#### 3.2 滤波器类型

通常，滤波器根据硬件和软件实现分为模拟滤波器和数字滤波器。模拟滤波器可用于去除噪声，但它们会在信号中引入非线性相移，并增加仪器的尺寸。与模拟滤波器相比，数字滤波器是一种经济的技术，通过从信号中去除噪声提供更准确和精确的结果。根据滤波器的频率响应，它们被分为带通、带阻或带阻、高通和低通。

低通滤波器在阻带抑制高频信号，在通带通过低频信号。同样，高通滤波器在通带允许高频信号通过，同时在阻带抑制低频信号。带通滤波器消除阻带中的信号，同时允许特定频率范围通过通带。带阻或带阻滤波器有助于从信号中移除特定频率或频带。

本章讨论了使用Python实现数字时域滤波器和频率选择性滤波器，以减少ECG信号中的噪声和伪影。

##### 3.2.1 时域滤波器

时域滤波器是一类在时间上处理信号的滤波器。这些滤波器可以使用时域中的算法或技术来实现，以获得所需的滤波器特性。通过使用数字滤波器和信号处理方法，可以有效地从时域信号中滤除噪声。这些滤波器的优点是不需要分析信号和噪声的频率特性。本节讨论了用于从ECG信号中去除噪声和伪影的基本时域滤波器。

- (a) 移动平均滤波器
- (b) 基于微分的滤波器

##### 3.2.2 频率选择性滤波器

频率选择性滤波器用于通过去除或抑制高频或低频分量来平滑和滤波信号。这些滤波器在频域中设计，以提供特定的、所需的滤波器特性。与时间域滤波器相比，频率选择性滤波器的优点是它们提供了更多基于所需频率响应的滤波器设计控制[7]。本节讨论了各种频率选择性滤波器以消除信号中的噪声。

- (a) 有限脉冲响应滤波器
- (b) 无限脉冲响应滤波器
    1. 巴特沃斯滤波器
    2. 切比雪夫滤波器
- (c) 自适应滤波器

#### 3.3 用于滤波器设计的Python库

时域和频率选择性滤波器可以使用预先可用的库函数在Python中实现[8]。在滤波器设计过程中需要调用一些基本的库函数，描述如下：

- (a) SciPy：SciPy是信号处理库，包含预定义函数，如 *signal.butter*、*signal.iir*、*signal.fir*、*signal.firwin*、*signal.lfilter* 等。这些函数可以在编程时使用 *import* 函数从库中调用。
- (b) NumPy：NumPy用于定义数组。该库可用于对数组执行数学运算，例如在多维中定义数组和生成随机数。它可以高效地计算大型数组，适用于高性能计算。
- (c) Matplotlib：matplotlib库可用于绘图中的数据可视化，也可用于以不同形式可视化数据，如折线图、散点图、条形图或统计图。

这些是在编写Python代码以设计和实现用于信号分析的滤波算法时需要调用的基本库。

#### 3.4 滤波器规格

为了设计滤波器，必须根据信号中存在的噪声特征定义滤波器规格。以下是在Python中设计滤波器所需的必要滤波器规格。

- (a) 滤波器阶数：在数字滤波器中，滤波器阶数表示滤波器设计中的系数数量，也指滤波器的复杂度或阶数。在ECG信号处理中，它被认为是滤波器设计中的一个重要参数。阶数还根据截止频率决定了通带和阻带频率之间的滚降。增加滤波器阶数会使斜率更陡峭，就像理想的滤波器频率响应一样。然而，这种动态特性会在输出信号中引入额外的相位延迟。
- (b) 截止频率：截止频率决定了信号中要衰减或可以通过的频率。根据截止频率，可以根据噪声特征和应用实现不同类型的滤波器。
- (c) 采样频率：采样频率以每秒采集的样本数来衡量。为避免带限信号中的混叠效应，采样频率应大于相应生物信号采集最大频率的两倍。根据奈奎斯特定理，采样频率计算为：

$$f_s \geq 2 f_m$$

#### 3.5 数字频率的映射

连续时间频率 $\Omega$ 可以定义为从0到 $\infty$，而离散时间频率 $\omega$ 位于 $-\pi$ 到 $\pi$ 之间。两种类型的频率通过线性关系相关联，

$$\omega = \Omega T_s \quad \text{其中} |\omega| < \pi$$

其中 $T_s$ 是用于将连续时间转换为离散时间的采样周期，$\Omega$ 的单位是 rad/sec，$\omega$ 的单位是 rad/samples。

$$\begin{aligned} f_s &\mapsto 2\pi \ \frac{f_s}{2} &\mapsto \pi \ \left[-\frac{f_s}{2}, \frac{f_s}{2}\right] &\mapsto [-\pi, \pi] \end{aligned}$$

这种线性映射将连续频率连接到离散时间频率。

#### 3.6 时域滤波器

##### 3.6.1 移动平均窗口

移动平均窗口滤波器是一种时域滤波器，它使用窗口方法在信号中执行时间平均。该滤波器充当低通滤波器，可用于抑制信号中较高的频谱噪声。它通过使用定义的窗口对相邻值进行平均来执行。该滤波器产生稳定的输出，并且仅依赖于当前输入和先前的输入样本。窗口大小的增加会增加信号的平滑度，但会在ECG样本中引入额外的相位延迟[9, 10]。移动平均滤波器的一般形式如公式(3.4)所示，

$$y(n) = \sum_{k=0}^{M} \frac{b_k x(n-k)}{M+1}$$

其中$M$是窗口大小，$x$和$y$分别表示滤波器的输入和输出，$b_k$表示滤波器系数。

### Python代码实现

```python
# Import necessary library functions from python as mentioned in section 1.3.
df = pd.read_csv('filename.csv')
ECG_signal= df.column2
# Specify the window size based on your application
WS = 4 # Window size
# Initialize the array for moving average
i = 0
MA = [ ]
for i in range(len(ECG_signal) - WS + 1):
    Window = ECG_signal[i:i+WS]
    WA = round(sum(Window)/ WS, 2) # Window Average
    MA.append(WA)
# Then filtered ECG can be visualized using plt function
plt.plot(MA)
```

图3.1展示了移动平均滤波器的滤波器特性、代表性ECG信号和频率响应。图3.1(a)和(b)分别显示了移动平均滤波器的幅度响应和相位响应。从幅度响应可以看出，设计的滤波器充当低通滤波器，通过消除高频来允许低频分量通过。通带和阻带之间的过渡带显示出较平缓的滚降。根据这一观察，可以注意到随着窗口大小的增加，阻带中的纹波增加，截止频率降低。滤波器的相位响应是线性的，这表明所有频率分量具有恒定的时间延迟。

图3.1(c)是使用AD8232和Arduino以100 Hz采样频率记录的代表性原始ECG样本的绘图。该图显示了记录的ECG信号，其中包含基线漂移噪声以及高频噪声。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_76_0.png)

ECG信号的幅度范围为0.2–0.8 V。在T波和P波之间可以清楚地看到高频噪声。

图3.1(d)显示了使用移动平均滤波器（低通滤波器）处理后的代表性滤波ECG信号。高频噪声被抑制，幅度为0.2–0.8 V。根据滤波器特性可以注意到，随着窗口大小的增加，ECG信号会衰减，从而导致截止频率降低。

代表性ECG和预处理ECG的傅里叶变换分别见图3.1(e)和(f)。图3.1(e)显示了50 Hz处的高频谱分量，图3.1(f)展示了滤波后的ECG，其中高频分量被抑制，并且没有高于20 Hz的频率分量。移动平均滤波器是优秀的平滑滤波器；然而，从观察中可以清楚地看出，它们并不充当理想的低通滤波器。

##### 3.6.2 微分滤波器

微分滤波器通过抑制或拒绝信号中的零频率分量和低频分量（如基线漂移）来充当高通滤波器。频率响应的增益随频率线性增加。微分滤波器是根据信号相对于时间的变化率进行分析的[11]。它通过计算信号相邻样本之间的差值来近似微分运算。微分滤波器的一般形式如公式(3.5)所示，

$$y(n) = \frac{1}{NT}[x(n) - x(n - N)]$$

其中$y(n)$是滤波后的信号，$x(n)$是输入信号，$T$是时间周期，$N$是滤波器的阶数，取值范围为0, 1, 2, ..., $M$，$x(n - 1)$表示先前的输入数据点。

**Python代码实现：**

```python
# filter coefficients are calculated based on third order central difference formula.
b1 = np.array([1,-1]) # first order
b2 = np.array([1/2,0,-1/2]) # second order
b3 = np.array([1/4,0,0,0,-1/4]) # fourth order
# Read ECG signal
df = pd.read_csv('Filename.csv')
# Convolution of ECG signal with filter coeffients.
filtered_signal = np.convolve(ECG_signal,b,mode='same')
# Visualization of filtered ECG signal
plt.plot(filtered_signal)
```

图3.2展示了微分滤波器的滤波器特性、代表性ECG和频率响应。图3.2(a)和(b)分别表示了一阶、二阶和四阶微分滤波器的设计滤波器的幅度响应和相位响应。幅度响应表明了高通滤波器特性，可消除低频分量。阻带和通带之间的过渡带具有较平缓的滚降。微分滤波器的相位响应是线性的，并且在所有频谱分量上具有恒定的时间延迟。随着滤波器阶数的增加，微分滤波器充当带通滤波器。

图3.2(c)和(d)分别表示了代表性原始ECG信号和滤波后的ECG信号。从图3.2(c)可以看出，信号中同时存在低频和高频分量，幅度范围在0.2–0.9 V之间。从图3.2(d)可以观察到，低频分量已被抑制，保留了信号中的高频分量。

在图3.2(e)中，代表性原始ECG信号的滤波器特性显示整个信号中都存在高频和低频谱分量。图3.2(f)表示滤波后ECG信号的功率谱密度。可以看出，5 Hz以下的低频分量被有效移除，而5 Hz之后的高频分量仍然存在。基线漂移已完全对齐，但由于非线性相位响应，随着阶数的增加，信号会发生失真。此外，无法控制截止频率以获得所需的频率响应。因此，不建议使用微分滤波器进行ECG信号滤波。

#### 3.7 频率选择性滤波器

##### 3.7.1 FIR滤波器

FIR滤波器是一种频率选择性滤波器，旨在抑制所需信号中的不需要的频率。FIR滤波器提供线性相位响应，并具有良好的稳定性和频率响应设计的灵活性。然而，这些滤波器需要更多的系数，导致计算复杂度增加[12]。通常，任何离散时间系统在z变换中的脉冲响应可以写为，

$$H(z) = \frac{b_0 + b_1z^{-1} + b_2z^{-2} + \cdots + b_{M-1}z^{-(M-1)}}{a_0 + a_1z^{-1} + a_2z^{-2} + \cdots + a_{N-1}z^{-(N-1)}} \quad (3.6)$$

$H(z)$的分母被替换为1，以避免系统响应中出现非零极点。因此，$H(z)$可以表示为，

$$H(z) = b_0 + b_1z^{-1} + b_2z^{-2} + \cdots + b_{M-1}z^{-(M-1)} \quad (3.7)$$

$H(z)$具有$(M - 1)$个延迟和$M$个系数，并且是具有有限元素的幂级数展开形式。因此，脉冲响应中的有限元素被命名为FIR。

FIR系统的稳定性可以使用z变换来控制，$H(z)$表示为

$$H(z) = h[0] + h[1]z^{-1} + h[2]z^{-2} + \cdots + h[M - 1]z^{-(M-1)}$$
$$H(z) = \sum_{n=0}^{M-1} h[n]z^{-n}$$

为了在复平面中获得系统，将$z$替换为$e^{j\omega}$

$$H(e^{j\omega}) = \sum_{n=0}^{M-1} h[n]e^{-j\omega n}$$

通常，脉冲响应的傅里叶变换以方程形式描述为

$$H_d(e^{j\omega}) = \sum_{n=-\infty}^{\infty} h_d[n]e^{-j\omega n} \quad (3.8)$$

根据离散傅里叶逆变换，$h_d[n]$ 可以用 $H_d(e^{j\omega})$ 表示，其中 $H_d(e^{j\omega})$ 是滤波器的期望频率响应，$h_d[n]$ 是无限长序列。

$$h_d[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} H_d(e^{j\omega})e^{j\omega n}d\omega \quad (3.9)$$

为了将 $h_d[n]$ 转换为 $h[n]$，使用了一个截断函数，即窗函数 $w[n]$。

$$h[n] = h_d[n]w[n] \quad \forall n \quad (3.10)$$

FIR 滤波器使用 sinc 函数和理想脉冲响应进行设计。sinc 函数代表理想低通滤波器，在理想状态下具有无限多个系数。为了截断这一过程，实现了一种加窗技术，作为滤波器理想脉冲响应与 sinc 函数之间的折衷 [10]。

可以实现不同类型的加窗技术，例如汉明窗、矩形窗、布莱克曼窗和汉宁窗，以抑制滤波器的通带和阻带纹波 [13, 14]。根据滤波器的频率响应，滤波器可分为带阻滤波器或陷波滤波器、带通滤波器、低通滤波器和高通滤波器。

矩形窗可以用方程定义为：

$$w(n) = \begin{cases} 1 & \text{if } 0 \leqslant n \leqslant m \\ 0 & \text{otherwise} \end{cases} \quad (3.11)$$

汉宁窗可以用方程定义为：

$$w(n) = \begin{cases} 0.5(1 - \cos(2\pi n/m)) & \text{if } 0 \leqslant n \leqslant m \\ 0 & \text{otherwise} \end{cases} \quad (3.12)$$

汉明窗可以用方程实现为：

$$w(n) = \begin{cases} 0.54 - 0.46 \cos(2\pi n/m) & \text{if } 0 \leqslant n \leqslant m \\ 0 & \text{otherwise} \end{cases} \quad (3.13)$$

布莱克曼窗可以用方程定义为：

$$w(n) = \begin{cases} 0.42 - 0.5 \cos(2\pi n/m) + 0.08 \cos(4\pi n/m) & \text{if } 0 \leqslant n \leqslant m \\ 0 & \text{otherwise} \end{cases} \quad (3.14)$$

###### FIR 低通滤波器的设计

截止频率是根据采样频率计算的。100 Hz 的采样频率映射到 $2\pi$。此处采用的截止频率为 40 Hz。

$$H_d(e^{j\omega}) = \begin{cases} 1 & \text{if } |\omega| \leqslant \frac{4\pi}{5} \\ 0 & \text{otherwise} \end{cases} \quad (3.15)$$

$$h_d[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} H_d(e^{j\omega})e^{j\omega n}d\omega$$
$$h_d[n] = \frac{1}{2\pi} \int_{-4\pi/5}^{4\pi/5} 1. e^{j\omega n}d\omega$$
$$h_d[n] = \frac{\sin(\frac{4\pi}{5}n)}{\pi n}$$
$$h_d[n] = \begin{cases} \frac{\sin(\frac{4\pi}{5}n)}{\pi n} & \text{if } |n| > 0 \\ \frac{4}{5} & \text{otherwise} \end{cases}$$

###### 使用矩形窗的 Python 代码实现

矩形窗技术是一种简单的实现方法，用于从信号中滤除噪声。该窗在指定的窗长内幅度为 1，在窗外为 0。脉冲响应被矩形窗截断以获得所需的频率响应。这种方法的主要优点在于实现简单。缺点是旁瓣的频率衰减较差，因此信号会从阻带泄漏到通带。

```python
# import necessary libraries and read ECG data
df = pd.read_csv('Filename.csv')
ECG_signal = df.column2
Fs = 100
# Specify the tap length to truncate the impulse response
tap_length = np.arange(0, 49)
tap_length1 = np.arange(-24,25)
# Calculate rectangular window using tap length
rectangularwindow = 1
# Calculation of truncated impulse response
filter = np.zeros(len(tap_length1))
for i in range(1,len(tap_length1)):
    if tap_length1[i]==0:
        filter[i] = 4/5
    else:
        filter[i]=np.sin(((4*np.pi)/5)*tap_length1[i])/(np.pi*tap_length1[i]);
# To find filter coefficients based on windowed impulse response
filter_coef = np.multiply(filter, rectangularwindow)
filtered_ecg = np.convolve(filter_coef, x)
```

###### 使用内置函数的 Python 代码实现

```python
Filtered_coefficient = signal.firwin(Fo, Fc, Window = 'rectangular', Fs)
# Coefficients and ECG signal are convolved using either filtfilt function
# or lfilter function
Filtered_ECG = filtfilt(Filtered_coefficient, 1, ECG_signal)
```

## 使用 Python 进行信号处理

FIR 滤波器的内置 Python 函数位于 *SciPy* 库包中，可以直接使用不同的 FIR 滤波器函数，例如 *firwin*、*firwin2* 和 *firls* 以及相应的窗函数。

图 3.3 展示了使用矩形窗的 FIR 滤波器的特性、代表性 ECG 信号和频率响应。图 3.3(a) 和 (b) 分别显示了 FIR 低通滤波器矩形窗的幅度响应和相位响应。幅度响应的 y 轴采用对数刻度，x 轴为频率。期望的频率通过通带，不需要的频率在旁瓣阻带中被衰减。相位响应表明是线性相位，这减少了信号时间结构中的最小失真。

原始 ECG 信号和滤波后的 ECG 信号分别如图 3.3(c) 和 (d) 所示。该 ECG 信号的 x 轴为时间刻度，y 轴为幅度。滤波后的 ECG 信号显示了滤波器旁瓣中的高频抑制，并允许所需通带内的低频分量通过。这种方法存在一些从阻带到通带的信号泄漏，可以在 T 波和 P 波之间观察到，其中仍然存在一些失真。

在图 3.3(e) 中，绘制了带噪 ECG 的频率响应，x 轴为频率，y 轴为功率。频率响应显示 ECG 信号中存在 50 Hz 的频率分量。在图 3.3(f) 中，滤波后 ECG 信号的功率谱密度显示高频噪声被有效抑制。

###### 使用汉宁窗的 Python 代码实现

汉宁窗因其能有效去除信号中的噪声而被使用。汉宁窗旨在将旁瓣抑制到 0。它在主瓣宽度和旁瓣抑制之间提供了平衡。

```python
Hanningwindow = 0.5* (1-np.cos(2*np.pi*tap_length/len(tap_length)))
filtercoefhanning = np.multiply(filter, Hanningwindow)
filtered_ecg = np.convolve(filtercoefhanning, x)
```

图 3.4 展示了使用汉宁窗的 FIR 低通滤波器的特性、代表性 ECG 信号和频率响应。

图 3.4(a) 和 (b) 分别显示了汉宁窗的幅度响应和相位响应。幅度响应显示了旁瓣中的纹波，其中不需要的频率被抑制。相位响应显示通带内为线性响应，阻带内为非线性响应。FIR 滤波器在通带内具有线性响应，在阻带内具有纹波。

如图 3.4(c) 所示，原始 ECG 既有基线漂移也有工频干扰。如图 3.4(d) 所示，滤波后的 ECG 中高频噪声被抑制。信号的幅度被衰减，电压范围为 0.62–0.95 V。可以观察到，由于滤波器特性，滤波后的 ECG 信号中产生了直流偏移。

图 3.4(e) 中原始 ECG 的频率响应显示了功率在频率间的分布，以及信号中多个频率分量的信息。图 3.4(f) 所示的滤波后 ECG 的频率响应显示了滤波过程后的频率和功率分布。可以观察到高频噪声被有效衰减。

## 使用 Python 进行信号处理

###### 使用汉明窗的 Python 代码实现

汉明窗是一个对称的、钟形的窗，其值范围从 0 到 1。与其他窗函数相比，该窗的主瓣宽度较宽，但旁瓣较低。

```python
Hamming_Window = 0.54-0.46*np.cos((2*np.pi*tap_length)/len(tap_length))
filtercoef = np.multiply(filter, Hamming_Window)
filtered_ecg = np.convolve(filtercoef, x)
```

使用汉明窗的FIR低通滤波器的滤波特性、代表性ECG信号和频率响应如图3.5所示。图3.5(a)和(b)分别展示了采用汉明窗的FIR低通滤波器的幅度响应和相位响应。ECG的幅度响应具有40 Hz的截止频率，并且观察到在阻带和通带频率之间的过渡带具有更平滑的滚降。相位响应显示在低频范围内为线性相位，但在高频范围内为非线性相位。

原始ECG信号和预处理后的ECG信号分别如图3.5(c)和(d)所示。原始ECG信号具有低频噪声和高频频谱噪声，幅度范围为0.2–0.9 V。图3.5(d)所示的滤波后ECG信号幅度范围为0.6–0.9 V。信号中的高频噪声被完全消除。观察到，增加滤波器阶数会使信号更平滑并衰减。

图3.5(e)和(f)分别表示原始和滤波后ECG的频率响应。原始ECG信号在整个信号持续时间内都存在频率。如图所示，整个信号范围内存在不同的频率。滤波后的ECG信号的频率响应最高可达40 Hz，之后，信号已被设计的滤波器消除。

###### 使用Blackmann窗的Python代码实现

Blackmann窗减少了频率响应中的旁瓣，并从信号中消除了不需要的频率。这种加窗技术具有更窄的主瓣以提高频率分辨率，并在过渡带提供更陡峭的滚降。

```
BlackmannWindow = (0.42 - 0.5*np.cos(2*np.pi*tap_length/len(tap_length))) + (0.08*np.cos(4*np.pi*tap_length/len(tap_length)))
filtercoefBlackmann = np.multiply(filter, BlackmannWindow)
filtered_ecg = np.convolve(filtercoefBlackmann, x)
```

使用Blackmann窗的FIR滤波器的滤波特性、代表性ECG信号和频率响应如图3.6所示。图3.6(a)和(b)分别表示使用Blackmann窗的FIR低通滤波器的滤波特性，如幅度响应和相位响应。幅度响应在阻带具有波纹，并且主瓣更窄，以减少信号中不期望的频率。相位响应在通带频率范围内是线性的，阻带中显示的波纹表明期望信号响应的失真最小。

图3.6(c)所示的代表性原始ECG信号表示带有高频和低频噪声的原始ECG。观察到，与其他窗相比，Blackmann窗中的噪声被有效衰减，如图3.6(d)所示。由于滤波器特性，信号中产生了直流偏移。需要注意的是，增加滤波器长度会增加ECG信号的衰减。

图3.6(e)中原始ECG的功率谱密度和图3.6(f)中滤波后ECG的功率谱密度显示了整个信号的功率和频率分布，以及滤波器在ECG信号中实现的效果。如图3.6(f)所示，40 Hz以上的频率已被窗函数有效抑制。

## 使用Python进行信号处理

##### 3.7.2 IIR滤波器

IIR滤波器是一种抑制或消除信号中噪声的数字滤波器。它基于反馈机制工作，利用过去和现在的输出以及过去的输入来提高效率。IIR滤波器计算效率高且实现成本较低。为了设计稳定的IIR滤波器，极点应位于z平面内，零点应小于或等于极点。IIR滤波器的主要优点是它们能够高效地满足滤波器响应要求，例如滚降，并且可以用更少的滤波器阶数实现[15]。

通常，任何离散时间系统在z变换中的脉冲响应可以写为，

$$H(z) = \frac{b_0 + b_1z^{-1} + b_2z^{-2} + \cdots + b_{M-1}z^{-(M-1)}}{a_0 + a_1z^{-1} + a_2z^{-2} + \cdots + a_{N-1}z^{-(N-1)}} \quad (3.17)$$

当系统的脉冲响应在z域中具有无限系数时，则称为IIR滤波器。z变换中的IIR滤波器形式可以写为，

$$H(z) = \frac{\sum_{i=0}^{M} b_i z^{-i}}{1 + \sum_{i=1}^{N} a_i z^{-i}} \quad (3.18)$$

由于IIR滤波器具有无限响应，因此需要对$h(n)$施加一些约束以使其可实现。约束条件如下，

$$h[n] = 0 \quad \forall n < 0 \quad (3.19)$$

$$\sum_{n=0}^{\infty} |h[n]| < \infty \quad (3.20)$$

IIR滤波器仅在$h[n]$是因果且收敛时才可实现。它是非线性相位滤波器，这意味着会存在群失真。

基于滤波器响应，数字IIR滤波器有多种类型。它们是巴特沃斯滤波器、切比雪夫滤波器和椭圆滤波器。

###### 3.7.2.1 巴特沃斯滤波器

巴特沃斯滤波器在通带具有最平坦的响应，也称为最大平坦幅度滤波器。它表现出从通带到阻带的更平滑滚降，这是通过在复平面中围绕圆分布极点来实现的。与其他IIR滤波器相比，巴特沃斯滤波器具有更线性的响应[16]。巴特沃斯滤波器的幅度响应表示为，

$$|H(e^{j\omega})|^2 = \frac{1}{1 + \left(\frac{\omega}{\omega_c}\right)^{2N}} \quad (3.21)$$

其中$N$是滤波器阶数，$\omega_c$是截止频率。

本节讨论使用Python实现巴特沃斯低通滤波器以去除噪声。由于方程的复杂性，为了便于理解，直接计算了极点。

## Python代码实现：

```
Fs = 100 # 采样频率
Fc = 40 # 截止频率
N = 5 # 滤波器阶数
Nyqrate = Fs/2 # 奈奎斯特频率
Fc_norm = Fc/Nyqrate # 归一化截止频率
Wc = 2*np.pi*Fc_norm # 模拟截止频率
P = np.zeros(N, dtype=complex)
for k in range(1, N):
    P[k] = np.exp(1j * np.pi * ((2 * k) - 1 + N) / (2 * N)) # 巴特沃斯滤波器的极点
b = np.poly(Pk) # 多项式系数
b = np.real(b) # 实多项式系数
b /=np.abs(np.polyval(b,1)) # 系数缩放
df = pd.read_csv('Filename.csv') # 加载ECG数据
ECG_signal = df.column2
Filtered = signal.lfilter(b, Fs, ECG_signal) # 使用lfilter函数进行滤波
plt.plot(Filtered)
plt.show()
```

## 使用内置函数的Python代码实现：

```
Filtered_coefficient = signal.butter(Fo, Fc, 'lowpass') # 计算滤波器系数
Filtered_ECG = filtfilt(b, a, ECG_signal) # 使用filtfilt函数滤除噪声
```

IIR巴特沃斯低通滤波器的滤波特性、代表性ECG信号和频率响应如图3.7所示。巴特沃斯低通滤波器的幅度响应和相位响应分别如图3.7(a)和(b)所示。幅度响应表现出低通滤波器特性，其中低于截止频率的频率被抑制。它具有相对平滑的通带和过渡带中更平滑的滚降。滤波器的相位响应是线性的，表明在整个频率范围内存在恒定的延迟。

在图3.7(c)和(d)中，可以看到原始ECG和巴特沃斯低通滤波器滤波后的ECG。如前所述，原始ECG同时具有高频噪声和低频噪声，幅度范围为0.2–0.9 V。高频噪声被消除，幅度范围为0.5–0.9 V。观察到，由于滤波器特性，信号中产生了直流偏移。

原始和滤波后ECG的频率响应分别如图3.7(e)和(f)所示。原始ECG在整个信号分量中都存在频率。从滤波后ECG的快速傅里叶变换可以看出，低于截止频率的信号被抑制，而由于滤波器特性，高于截止频率的频率仍然存在于滤波后的ECG中。

## 使用Python进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_90_0.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_90_1.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_90_2.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_90_3.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_90_4.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_90_5.png)

图 3.7. IIR巴特沃斯低通滤波器 (a) 幅度响应，(b) 相位响应，(c) 代表性原始ECG信号，(d) 代表性滤波后ECG信号，(e) 原始ECG的功率谱密度，(f) 滤波后ECG的功率谱密度。

###### 3.7.2.2 切比雪夫滤波器

切比雪夫滤波器具有更陡峭的滚降特性，并根据通带和阻带中的波纹分别分为I型或II型。由于其在阻带中的不规则响应，切比雪夫滤波器只能用于某些特定应用。设计和实现该滤波器时，关键是指定滤波器阶数、通带频率、阻带频率和波纹因子。通过允许通带频率中的波纹，使用该滤波器可以实现更快的滚降[17]。切比雪夫滤波器的幅度表示为，

$$|H(e^{j\omega})|^2 = \frac{1}{1 + \varepsilon^2 C_n^2(\omega)}$$ (3.22)

$$C_n(\omega) = \begin{cases} \cos(n \cos^{-1} \omega) & |\omega| \leq 1 \\ \cosh(n \cosh^{-1} \omega) & |\omega| > 1 \end{cases}$$ (3.23)

其中 $C_n(\omega)$ 是 $n$ 阶切比雪夫多项式，$\varepsilon$ 表示波纹因子。

## Python代码实现

```python
# 滤波器规格
Passband_edge = 30
Stopband_edge = 45
ripple = 0.1
Fs = 100
T = 1 / Fs
# 滤波器阶数（可以根据滤波器规格计算，也可以直接指定）
N = int(math.acosh(np.sqrt((10 ** (0.1 * Stopband_edge) - 1) / 10 ** (0.1 * Passband_edge))) / (math.acosh(omega_s / omega_p)))
# 或者
N = 3
# 模拟频率预畸变
omega_p = 2 * Fs * np.tan(Passband_edge / 2)
omega_s = 2 * Fs * np.tan(Stopband_edge / 2)
# 计算波纹因子
epsilon = np.sqrt(10**(0.1 * ripple) - 1)
# 计算长半轴和短半轴
a = np.cosh((1 / N) * np.arccosh(1 / epsilon))
b = np.sinh((1 / N) * np.arcsinh(1 / epsilon))
# 计算极点
poles = np.zeros(N, dtype=np.complex128)  # 初始化极点数组
for k in range(N):
    pi_k = (np.pi / 2) + (((2 * k + 1) / (2 * N)) * np.pi) # 极点角度
    poles[k] = a * np.cos(pi_k) + 1j * b * np.sin(pi_k)
b = np.poly(poles) # 多项式系数
a = np.zeros_like(b)  # 将 `a` 初始化为零
a[0] = 1
df = pd.read_csv('filename.csv') # 加载ECG数据
ECG_signal = df.column2
Filtered_ECG = signal.lfilter(b, a, ECG_signal)  # 滤除噪声
```

## 使用内置函数的Python代码实现：

```python
Filtered_coefficient = signal.cheby1(Fo, Fc, 'lowpass') # 计算滤波器系数
Filtered_ECG = filtfilt(b, a, ECG_signal) # 使用filtfilt函数滤除噪声
```

内置的 *cheby1* 函数用于查找切比雪夫I型滤波器的滤波器系数。同样，还有其他可用函数，如 *cheby1ord*、*cheby2* 和 *cheby2ord*。*cheby2* 和 *cheby2ord* 用于切比雪夫II型滤波器。IIR切比雪夫低通滤波器的滤波器特性、代表性ECG信号和频率响应如图3.8所示。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_92_0.png)

切比雪夫低通滤波器的幅度和相位响应分别如图3.8(a)和(b)所示。幅度响应具有平坦的通带和阻带频率中的波纹。所设计滤波器的相位响应是线性的，因为存在恒定的时间延迟，这也表明了滤波器的稳定性[18]。增加滤波器的阶数会增加过渡带中更陡峭的滚降。这种更陡峭的滚降也增加了时间复杂度。

滤波后和原始的ECG信号如图3.8(c)和(d)所示。获得的原始ECG信号包含基线漂移和高频噪声。在滤波后的ECG信号中，注意到高频噪声已被低通滤波器有效消除。增加滤波器阶数会降低截止频率，这会导致信号信息的损失。

原始和预处理后的ECG信号的功率谱密度如图3.8(e)和(f)所示。预处理后的ECG信号在整个带宽内都有频率。可以看到，高于30 Hz的频率被抑制以消除高频噪声。

##### 3.7.3 自适应滤波器

自适应滤波器也是一种数字滤波器，其参数根据输入信号或所需输出的变化进行相应调整。该滤波器减少期望输出与实际输出之间的差异。根据特性和应用，自适应滤波器分为卡尔曼滤波器、递归最小二乘滤波器和最小均方滤波器（LMS）[19]。

LMS自适应滤波器可以用向量形式描述为方程（3.24），

$$y(k) = x^T(k)w(k)$$

其中 $k$ 是离散时间索引，$(.)^T$ 表示转置，$x$ 是输入向量，$y(k)$ 是滤波后的信号。

这些自适应滤波器也称为时变滤波器，可用于实时应用中，以根据不同条件提高性能。通常ECG信号是非线性和非平稳信号。因此，与其他算法相比，时变算法提供了更好的结果。与其他滤波器相比，自适应滤波器的主要缺点是它们需要更多的计算资源。

要设计自适应LMS滤波器[20]，需要知道期望输出，以便计算含噪ECG信号的误差。

## Python代码实现：

```python
# 加载ECG数据
df = pd.read_csv('Filename.csv')
ecg = df.column2
# 加载噪声参考数据
reference = pd.read_csv('Filename.csv')
# 滤波器规格
Fl = 4 # 滤波器长度
Step_size = 0.001
iterations = 13
def lms(ecg, reference, Fl, Step_size, iterations):
    ecg = np.asarray(ecg, dtype=float) # ECG信号
    reference = np.asarray(reference, dtype=float) # 参考信号
    ecg = ecg / np.max(np.abs(ecg)) # ECG_signal归一化
    reference = reference / np.max(np.abs(reference)) # 参考信号归一化
    num_frames = len(ecg) // Fl # 将ECG信号分成若干帧
    weights = np.zeros(Fl) # 初始化权重

    for _ in range(iterations):
        for i in range(num_frames):
            ecg_frame = ecg[i * Fl: (i + 1) * Fl] # 从ECG信号中提取当前帧
            noise_frame = reference[i * Fl: (i + 1) * Fl] # 从参考信号中提取当前帧
            output = np.dot(weights, noise_frame) # 通过将权重与噪声帧组合计算滤波器输出
            error = ecg_frame - output # 通过从ECG帧中减去滤波器输出计算误差信号
            error_outer = np.outer(error, noise_frame)
            weights += step_size * np.mean(error_outer, axis=0) # 更新滤波器输出
            filtered_ecg = np.convolve(ecg, weights[::-1], mode='same') # 将滤波器权重应用于ECG信号
    return weights, filtered_ecg
filter_coefficients, filtered_ecg = lms(ecg, reference, Fl, Step_size, iterations)
```

使用LMS算法的自适应滤波器的滤波器特性、代表性ECG信号和频率响应如图3.9所示。自适应LMS滤波器的幅度和相位响应分别如图3.9(a)和(b)所示。自适应LMS滤波器的幅度响应表明低通滤波器特性抑制了高频噪声。很明显，由于ECG信号中的低频噪声，基线漂移仍然存在。相位响应在通带区域显示线性相位变化，而在阻带区域显示非线性相位变化。可以根据滤波器长度实现所需的频率响应。

原始ECG信号和预处理后的ECG信号分别如图3.9(c)和(d)所示。滤波后ECG的幅度范围为0.4–0.8 V。观察到高频噪声被消除，并且引入了直流偏移

## 使用Python进行信号处理

![滤波器的幅度响应](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_95_0.png)

![滤波器的相位响应](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_95_1.png)

(a) 滤波器的幅度响应

(b) 滤波器的相位响应

![代表性原始ECG](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_95_2.png)

![代表性滤波后ECG](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_95_3.png)

(c) 代表性原始ECG

(d) 代表性滤波后ECG

![原始ECG的功率谱密度](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_95_4.png)

![预处理后ECG的功率谱密度](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_95_5.png)

(e) 原始ECG的功率谱密度

(f) 预处理后ECG的功率谱密度

**图 3.9.** 使用LMS算法的自适应滤波器 (a) 幅度响应 (b) 相位响应 (c) 原始ECG信号，(d) 预处理后ECG信号，(e) 原始ECG的功率谱密度 (f) 滤波后ECG的功率谱密度。

滤波过程后的信号。输出信号基于期望数据和误差数据点产生。滤波后的ECG信号幅度范围为0.4–0.8 V。

图3.9(e)中原始ECG信号的功率谱密度和图3.9(f)中滤波后ECG信号的功率谱密度代表了整个频谱中功率在频率上的分布。图3.9(e)中存在50 Hz的高频噪声以及低频噪声。从图3.9(f)可以看出，20 Hz以上的高频噪声被完全抑制。由于其自适应特性，这些滤波器可以应用于实时应用。

#### 3.8 结论

本章讨论了ECG信号中存在的不同噪声和伪影。根据信号和噪声特性，设计并实现了一个滤波器，利用Python的多功能性来去除或抑制ECG信号中的噪声。讨论了不同类型的时域和频域滤波器，以及它们如何有效地用于减少信号中的低频和高频噪声。在时域滤波器中，移动平均滤波器与导数滤波器相比表现更好，因为前者能有效抑制噪声。在频率选择性滤波器中，使用汉明窗的FIR滤波器与其他加窗技术相比显示出更好的频率响应。在IIR滤波器中，巴特沃斯滤波器与切比雪夫滤波器和自适应滤波器相比具有平坦的通带，后者也提供了良好的频率响应，滤波器可以根据实时环境进行调整。这些设计的滤波器可以应用于实时应用。

## 参考文献

- [1] Berkaya S K, Usyal A K, Gunal E S, Ergin S, Gunal S and Gulmezoglu M B 2018 A survey on ECG analysis *Biomed. Signal Process. Control* **43** 216–35
- [2] Awal M A, Mostafa S S, Ahmad A and Rashid M A 2014 An adaptive level dependent wavelet thresholding for ECG denoising *Biocybern. Biomed. Eng.* **34** 238–49
- [3] Singh B and Kaur M 2009 Powerline interference reduction in ECG using combination of MA method and IIR notch *Int. J. Recent Trends Eng* **2** 125–9
- [4] Srinivasa M G and Pandian P S 2019 Elimination of power line interference in ECG signal using adaptive filter, notch filter and discrete wavelet transform techniques *Int. J. Biomed. Clin. Eng.* **8** 32–56
- [5] Chatterjee S, Thakur R S, Yadav R N, Gupta L and Raghuvanshi D K 2020 Review of noise removal techniques in ECG signals *Inst. Eng. Tech.* **14** 569–90
- [6] Luo S and Johnston P 2010 A review of electrocardiogram filtering *J. Electrocardio* **43** 486–96
- [7] Litwin L 2000 FIR and IIR digital filters *IEEE Potentials* **19** 28–31
- [8] SciPy 2023 Signal processing (scipy.signal). https://docs.scipy.org/doc/scipy/reference/signal.html
- [9] Pandey V and Giri V K 2016 *High frequency noise removal from ECG using moving average filters* Int. Conf. on Emerging Trends in Electrical Electronics & Sustainable Energy Systems (ICETESES): *Proc.* (Sultanpur) 191–5
- [10] Oppenheim A V and Schafer R W 2009 *Discrete Time Signal Processing* (Upper Saddle River, NJ: Pearson) 195–268
- [11] Rangayyan R M 2002 *Biomedical Signal Analysis—A Case Study Approach* (Piscataway, NJ: Wiley-IEEE Press) 1 99–114
- [12] Parks T W and Burrus C S 1987 *Digital Filter Design* (New York, NY: Wiley-Interscience) 1 17–149
- [13] Sulaiman I A, Hassan H M, Danish M, Singh M, Singh P K and Rajoriya M 2022 Design, comparison and analysis of low pass FIR filter using window techniques method *Mater. Today* **49** 3117–21
- [14] Kumar V, Bangar S, Kumar S N and Jit S 2014 *Design of effective window function for FIR filters* Int. Conf. on Advances in Engineering & Technology Research (ICAETR – 2014): *Proc (Unnao)* 1–5
- [15] Zhang X and Jiang S 2021 *Application of Fourier transform and Butterworth filter in signal denoising* 6th Int. Conf. on Intelligent Computing and Signal Processing (ICSP): *Proc (Xi’an)* 1277–81
- [16] Rabiner L R and Gold B 1975 *Theory and Application of Digital Signal Processing* (Englewood Cliffs, NY: Prentice Hall) 1 205–92
- [17] Podder P, Hasan M M, Islam M R and Sayeed M 2014 Design and implementation of Butterworth, Chebyshev-I and elliptic filter for speech signal analysis *Int. J. Comput. Appl.* **98** 12–8
- [18] Nayak C, Saha S K, Kar R and Mandal D 2019 An efficient and robust digital fractional order differentiator based ECG pre-processor design for QRS detection *IEEE Trans. Biomed. Circuits Syst.* **13** 682–96
- [19] Aiboud Y, Mhamdi J E, Jilbab A and Sbaa H 2015 *Review of ECG signal de-noising techniques* 2015 Third World Conf. on Complex Systems (WCCS) (Marrakech, Morocco) 1–6
- [20] Sharma I, Mehra R and Singh M 2015 *Adaptive filter design for ECG noise reduction using LMS algorithm* 2015 4th Int. Conf. on Reliability, Infocom Technologies and Optimization (ICRITO) (Trends and Future Directions) (Noida) 1–6


## 第4章

### 使用Python进行脑电信号处理

M Taghaddossi, P Moradi 和 M H Moradi

分析脑电图信号对于辅助许多研究的目标至关重要。由于记录的脑电信号被各种噪声污染，因此采用数据预处理方法来清理信号。

在本章中，将讨论Python中用于清理和处理脑电数据的一些方法和工具。我们将使用Python库MNE、NumPy、Matplotlib和Pandas来预处理数据，使其可用于后续的机器学习算法和模型。具体来说，我们在第一阶段展示了原始脑电信号的时域和频域。在预处理阶段，我们对数据进行了滤波和重采样，通过独立成分分析修复了信号的伪影，处理了不良通道，通过视觉方式拒绝了噪声数据段，并重置了脑电参考。我们还将连续数据分割为epoch，并估计了诱发电位响应，这在事件相关电位研究中非常重要。在处理阶段还进行了时频分析和源定位建模。

结果表明，我们展示了Python语言和MNE包在脑电信号分析中的强大功能，并通过信息丰富且引人入胜的图像说明了它们在脑电信号预处理和处理阶段的熟练程度。

#### 4.1 引言

数百万个神经元协同工作以控制人类的行为和情绪。信息在神经元的帮助下在整个大脑以及大脑和身体之间传递。了解人类大脑及其认知行为可以帮助我们增进对各种大脑相关主题的认识。为此，我们需要分析从大脑记录的图像或信号。脑电图是一种有效的模态，它以非破坏性、无痛且无副作用的方式获取大脑信号[1]。

这些信号对外部环境和受试者身体非常敏感。过多的强噪声会污染脑电信号。因此，在进行任何工作之前清理它们至关重要且非常重要。为此，我们需要一个交互式和实用的软件环境来处理和操作它们，因为脑电信号采集后的第一步是将信号导入到一个环境中，在那里我们最终可以开始处理它们以提取有意义的信息。在此我们演示了Python环境及其包如何交互式地帮助我们处理脑电信号。

#### 4.2 脑电信号处理中的主要和基本操作

在下一节中，我们确保所需的包已正确安装在我们的系统中。我们指出了如何将任何格式的脑电信号导入Python集成开发环境。我们还演示了如何将脑电数据保存到其他众所周知的变量类型中，以扩展我们在此环境中处理脑电信号的能力。我们修改导入的脑电信号并从中提取数据以进行进一步分析。

##### 4.2.1 将脑电信号导入Python环境

各种设备可以记录脑电信号，每种设备都有其版本的记录数据，例如.eeg、.edf、.cnt、.bdf、.set、.data等。MNE包有不同的函数来导入这些数据。此外，MNE包在Python中保存的脑电数据版本是‘.fif’。

MNE包有一些示例数据。要将‘.fif’数据导入Python，我们使用下面的命令。要开始使用MNE包编码，我们必须在以下代码的第一行导入此包。在第二行，我们在单引号中输入示例数据的地址。这些数据包含受试者在执行视听任务时同时记录的脑电和脑磁图信号。如果您是第一次使用MNE包，您可能需要通过运行代码‘mne.datasets.sample.data_path’来下载这些示例数据。文件路径用‘\’分隔，但此行中脑电文件的名称除外。函数read_raw_fif在第三行读取fif脑电文件。脑电数据的信息将进入data_raw对象。数据的一些操作，如滤波，需要将数据复制到RAM上。我们应在read_raw_fif函数中将preload参数设置为True。要打印data_raw对象中数据的大小、时间和数量信息，我们可以在下面的第三行打印它[2]。

```python
import mne
sample_MNE_file = 'D:\sampledata\MNEsampledata/sample_audvis_filt040_raw.fif'
data_raw = mne.io.read_raw_fif(sample_MNE_file, preload=True)
print(data_raw)
```

希望MNE包有特定的函数来导入其他格式的EEG数据。例如，`read_raw_brainvision()`函数旨在导入由BrainVision设备记录的数据。`mne.io.read_raw_cnt()`函数旨在导入由Neuroscan设备记录的数据，以此类推。此外，`read_raw_eeglab()`函数用于导入由EEGLAB保存的EEG数据。此函数使得将数据从EEGLAB MATLAB工具箱迁移到Python IDE成为可能[3]。

##### 4.2.2 将EEG数据的详细信息保存到其他变量中

要了解有关导入数据的更多信息，例如EEG通道名称、参考通道、采样率以及导入信号中存在的最小和最大频率[4]。

```
print(data_raw.info)
```

为导入的原始数据定义了许多其他实用属性。`ch_names`属性可以获取通道名称列表。`times`属性可以获取采样时间数组。要将总采样数或数据长度保存到int32 Python变量中，可以使用`n_times`或`__len__()`属性[4]。

```
data_ChNames = data_raw.ch_names
data_sample_times = data_raw.times
data_length = data_raw.n_times
data_length = data_raw.__len__()
```

为了在新的Pandas DataFrame变量中打印和存储通道信息，我们可以在`data_frame`参数中使用`describe`功能并输入`True`。此信息的结果如图4.1所示[4]。

```
data_raw_ch_info = data_raw.describe(data_frame = True)
```

`time_as_index`属性及其参数有助于在EEG时间序列中找到特定时间（以秒为单位）的采样编号。我们可以使用这些属性获取信号中时间的采样编号[2, 4]。

例如，导入数据的采样频率为150.2 Hz。我们可以通过传递以下代码获取信号中第10秒的采样编号[3]：

```
data_sample_number = data_raw.time_as_index(10)
```

# 使用Python进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_101_0.png)

**图4.1.** 存储在DataFrame变量中的记录通道信息的详细信息。

或者获取第10秒和第20秒的采样编号：

```
data_sample_number_1 = data_raw.time_as_index([10,20])
```

可以通过代码获取第10秒到第20秒，步长为1秒的采样编号：

```
data_sample_number_2 = data_raw.time_as_index(list(range(1,10)))
```

可以通过代码获取第10秒到第20秒，步长为0.2秒的采样编号[2]：

```
import numpy as np
data_sample_number_3 = data_raw.time_as_index(list(np.arange(1,10,0.5)))
```

`close`属性可用于从变量资源管理器中清理原始对象。要将原始对象属性复制到新变量，可以使用`copy`属性[2]。

##### 4.2.3 修改导入的EEG数据

在修改数据以访问之前的步骤时，我们经常在任何修改之前使用`copy`属性[2]。

在某些数据记录会话中，心电图（ECG）和眼电图（EOG）信号由其他传感器记录。这些数据记录在EEG数据旁边，并存储在数据集的其他行中。如果我们想处理EEG数据，可以使用`pick_types`属性来排除和包含某些通道类型[2]。

例如，我们可以通过输入以下代码来省略导入数据中的MEG数据，仅保留EEG和EOG数据[2]。

```
data_raw_EEG_EOG = data_raw.copy()
data_raw_EEG_EOG.pick_types(meg=False, eeg=True, eog=True)
```

除了通过通道类型限制数据外，我们还可以保存具有特定通道的新数据。为此，`pick_channels`用于按名称保留某些通道，`drop_channels`用于按名称移除某些通道[2]。

例如，在下面输入的代码中，我们首先保存了两个数据集。第二行代码的结果是移除了两个通道的数据集，第四行代码的结果是仅包含一个EEG通道和一个EOG通道的数据集[2]。

```
data_raw_EEG_EOG_2chremoved = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_2chremoved.drop_channels(["EEG 037", "EEG 059"])
data_raw_EEG_EOG_2channel = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_2channel.pick_channels(["EEG 060", "EOG 061"])
```

我们还可以使用`pick_channels`和`reorder_channels`属性按我们期望的顺序对通道进行排序。为此，我们在输入参数中按期望的顺序写出通道名称[2]。

要重命名数据的通道，我们可以使用`rename_channels`属性。例如，在下面的代码中，我们将‘EOG’通道的名称更改为‘left eye movement’通道[2]。

```
data_raw_EEG_EOG.rename_channels({"EOG 061": "left eye movement"})
```

如果数据集中某些通道类型不准确，可以使用`set_channel_types`属性进行更正。例如，我们注意到数据集中的最后一个EEG通道是EOG，其类型标记错误。我们可以输入以下代码来更正它[2]。

```
data_raw_EEG_EOG.set_channel_types({"EOG 060": "right eye movement"})
```

有时我们需要裁剪部分数据（以秒为单位）并将其保存到另一个变量中。我们可以使用`crop(tmin, tmax)`属性，该属性将EEG数据从时间`tmin`（秒）裁剪到时间`tmax`[2]。

例如，我们想保留数据第二分钟内的EEG数据。下面的代码可以帮助我们实现此目的[2]。

```
data_raw_EEG_EOG_time_limited = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_time_limited.crop(tmin=60, tmax=120)
```

有时我们需要将数据的某些部分裁剪到不同的时间窗口。为了将这些数据全部附加在一起，我们可以使用`append`属性[2]。

下面的代码向我们展示了如何实现此目的。我们复制了第一个时间窗口的数据，然后将其他时间窗口的数据附加到它。最终附加的数据与原始数据一样，也是对象类型[2]。

```
data_raw_EEG_EOG_time_limited_1 = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_time_limited_1.crop(tmin=10, tmax=15)
data_raw_EEG_EOG_time_limited_2 = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_time_limited_2.crop(tmin=25, tmax=30)
data_raw_EEG_EOG_time_limited_3 = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_time_limited_3.crop(tmin=65, tmax=74)
data_raw_EEG_EOG_time_limited_1.append([data_raw_EEG_EOG_time_limited_2,
data_raw_EEG_EOG_time_limited_3])
```

##### 4.2.4 从原始对象中提取数据

我们应该从原始对象中提取数据，以便使用MNE包之外的Python函数进行分析或绘制EEG数据。有几种方法可以将EEG数据提取到NumPy数组中。其中一种方法是用方括号对原始对象进行索引[2]。

例如，我们想提取数据的第10到15秒，并将结果保存到MNE之外的新变量中。下面的代码选取数据的第10秒和第15秒作为起始和结束时间，并将它们转换为起始和结束采样编号。它还获取了我们希望保存其数据的通道315-374的索引。最后，结果数据保存到元组的两个NumPy数组元素中。`raw_EEG_selection`元组的第一个数组是提取的EEG数据，第二个数组是与第一个数据对应的时间数组[2]。

```
data_raw_info = data_raw.info
sfreq = data_raw_info["sfreq"]
start_stop_seconds = np.array([10, 15])
start_sample, stop_sample = (start_stop_seconds * sfreq).astype(int)
channel_index = list(range(315,375))
raw_EEG_selection = data_raw[channel_index, start_sample:stop_sample]
```

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_104_0.png)

**图4.2.** 第一个通道从第10秒到第15秒的EEG数据在绘图窗口中的结果。

使用matplotlib包，我们可以在绘图窗口中显示提取的数据。例如，以下代码和图4.2显示了数据集中第一个EEG通道的数据[2]。

```
import matplotlib.pyplot as plt
x = raw_EEG_selection[1]
y = raw_EEG_selection[0][0,:].T
plt.plot(x, y)
plt.title("First Channel EEG data")
plt.xlabel("time")
plt.ylabel("voltage")
plt.show()
```

在上面的代码中，我们通过通道编号提取通道，但我们也可以通过通道名称提取通道。只需将通道名称放在列表中即可。例如，在下面的代码中，我们提取了最后两个通道的EEG数据，并在单个绘图窗口中绘制了两者，时间跨度与上一个代码相同（图4.3）[2]。

##### 4.2.5 保存对象

在EEG数据分析的每个预处理或处理步骤中，我们可能需要保存获得的数据。`save()`属性可以帮助我们实现这一目标。我们需要使用此属性来保存原始对象，并指定以`.fif`后缀结尾的、用引号括起来的文件名。我们可以在文件名之前指定保存原始对象的路径。如果未指定文件路径，Python会将其保存在当前目录中。下面的代码帮助我们将MNE对象`data_raw_EEG_EOG`变量保存到'D'驱动器中同名的文件中[2]。

```python
data_raw_EEG_EOG.save('D:\data_raw_EEG_EOG.fif')
```

如果我们将数据提取到NumPy数组变量中，可以使用`save()`方法；如果提取到Pandas DataFrame变量中，则使用`to_csv()`方法。例如，要保存NumPy数组`two_EEG_channel_data`变量，我们使用如下方法。在此代码中，变量名必须在预定义参数`arr`中指定，而我们希望保存变量的文件名必须在预定义参数`file`中指定[2]。

```python
np.save(file = 'two_EEG_channel_data' , arr=two_EEG_channel_data)
```

在下面的代码中，我们将EEG数据提取到Pandas DataFrame变量中，然后将其保存为`.csv`文件。文件的路径和名称必须在参数`r`后用引号指定[2]。

```python
start_end_secs = np.array([10, 15])
start_sample, stop_sample = (start_end_secs * sfreq).astype(int)
data_raw_EEG = data_raw.to_data_frame(picks=["eeg"], start=start_sample,
    stop=stop_sample)
data_raw_EEG.to_csv(r'D:\data_raw_EEG.csv')
```

##### 4.2.6 处理事件

事件在EEG信号处理中非常重要。它们帮助我们了解数据的哪些部分对应于哪些EEG信号记录状态。我们需要事件信息来子选择EEG数据。因此，作为处理事件的第一步，我们在`find_events`函数和`stim_channel`参数的帮助下，从导入的原始对象数据中提取并保存了事件数组。此函数获取指定通道的名称作为事件数据，并将其存储在一个新的NumPy数组变量中。例如，我们导入了一个名为`sample_audvis_raw`的原始数据样本，这是我们在任何滤波之前导入的相同视听数据。其名为`STI 014`的通道之一携带事件信息。通过运行以下代码，事件的类型和时间被存储在NumPy数组`events`中[5]。

```python
import numpy as np
import mne
sample_MNE_data = 'D:\sampledata\MNE sample data/sample_audvis_raw.fif'
data_raw = mne.io.read_raw_fif(sample_MNE_data, verbose=False)
events = mne.find_events(data_raw, stim_channel="STI 014")
```

函数`write_events`可以将事件信息存储在`events`变量中。此函数的第一个输入是您希望保存事件信息的文件名，以`.fif`结尾。第二个输入获取`events`变量中的事件信息。在下面的代码中，我们将事件信息保存到一个新的fif文件和同一目录中[5]。

```python
Events_file_name ='D:\sampledata\MNE sample data/sample_audvis_raw_eve.fif'
mne.write_events(Events_file_name, events)
```

通过另一个名为`read_events`的函数，我们可以将之前保存的事件信息导入到NumPy数组变量中。在下面的代码中，`events_from_file`变量与`events`变量具有相同的内容[5]。

```python
events_from_file = mne.read_events(Events_file_name)
```

如果某些事件标签不是我们想要的，并且我们希望将它们从数据中排除，我们可以轻松使用带有`exclude`参数的`pick_events`函数。在下面的代码中，我们从数据中排除了标签'32'[5]。

```python
events_without32 = mne.pick_events(events, exclude=32)
```

要合并一些标签，`merge_events`函数可以帮助我们。例如，在下面的代码中，我们将标签1到3合并并标记为3[5]。

```python
merged_events = mne.merge_events(events, [1, 2, 3], 1)
```

每个标签或事件ID（它们是某个范围的数字）在实验中都有其含义，并显示了EEG记录会话中任务的一部分。为了定义这些事件ID的真实含义，我们可以在Python中设计一个字典。例如，在导入的样本数据中，每个标签的含义如下[5]：

```python
event_dictionary = {
    "left auditory stimuli": 1, " right auditory stimuli ": 2,
    "left visual stimuli": 3, "right visual stimuli": 4,
    "smiley": 5, "button pressing": 32}
```

为了直观地检查我们记录的数据，我们可以绘制事件图。这项工作确保我们的标签已正确添加到数据中。如果我们添加采样频率，函数`plot_events`及其预定义参数可以绘制每个标签与样本编号或时间的关系图。下面代码中的`sfreq`参数是采样频率。`first_samp`是Neuromag系统中样本编号和样本索引之间的偏移量。`event_id`也是包含标签信息的字典[5]。

```python
fig = mne.viz.plot_events(events, sfreq = data_raw.info["sfreq"],
    first_samp = data_raw.first_samp, event_id = event_dictionaty)
```

在超过200秒的记录数据中，每个标签或事件ID及其描述如图4.4所示[5]。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_109_0.png)

**图4.4.** 事件ID发生时间的绘图，其描述在右侧的字典中。

#### 4.3 时域和频域中的暴露信号

在分析EEG信号时，我们将需要可视化信号以更深入地观察并关注EEG信号的行为。例如，将数据加载到Python环境中后，我们希望在时域和频域中显示它们。我们在图4.2和4.3中借助matplotlib包展示了数据的一小部分。通过在Python环境中使用MNE包添加数据，原始对象具有多个用于绘图的内置函数[6]。

##### 4.3.1 在时域和频域中显示数据信息

`plot`属性是显示连续数据的通用方法。我们可以调用此属性在交互式窗口中检查数据质量，无需任何额外的输入参数[6]。

```python
sample_MNE_data = 'D:\sampledata\MNE sample data/sample_audvis_raw.fif'
data_raw = mne.io.read_raw_fif(sample_MNE_data, verbose=False)
data_raw.plot()
```

此属性打开一个绘图窗口，其中包含有价值的生物信号显示工具（图4.5）。图中的每一行显示来自每个通道的信号。您可以使用绘图窗口顶部的“+ channels”和“– channels”工具键来增加或减少通道数量。通过按“+ channels”和“– channels”工具键，可以缩短或延长显示时间流逝的时间窗口。我们还可以通过按绘图窗口顶部的放大镜图标来操作信号的振幅，以获得更好的可视化效果。窗口底部带有小绿色轮廓框的蓝色框架向我们显示窗口中显示的是数据的哪一部分。我们也可以通过方向键轻松地沿时间和通道移动它[6]。

如果你点击绘图窗口中的任意位置，窗口底部将显示我们点击点的精确时间。例如，该时间显示在图4.5的绿色框中。要将通道标记为坏通道，我们可以点击它们的信号。点击后，它们的颜色会变成灰色，如图4.5所示，这将这些通道标记为坏通道。MNE会将这些通道放入‘bads’字段，并在关闭绘图窗口后更新原始对象信息。例如，通道‘EEG 015’因为我们点击了它而变成了灰色。如果我们关闭绘图窗口后输入以下代码，该通道名称将被添加到‘bads’字段列表中[6]。

```python
data_raw.info['bads']
```

我们也可以在蝴蝶模式下查看相同类型通道的信号。这项工作可以通过按键盘上的‘b’键来完成，该键在全通道查看模式和蝴蝶模式之间切换显示模式。在蝴蝶模式下，所有相同类型通道的信号会叠加绘制在一起。图4.6显示了原始对象在蝴蝶模式下的数据。第一个信号（浅蓝色）是MEG系统梯度计传感器记录信号的蝴蝶图。第二个信号（深蓝色）是MEG系统磁力计传感器记录信号的蝴蝶图。第三、第四和第五个信号分别是EEG传感器、EOG传感器和触发通道在蝴蝶模式下的绘图[6]。

为了揭示数据的频率内容，我们应该使用‘compute_psd’属性计算频谱密度并绘制其结果。以下代码将原始数据的频率内容保存在spectrum_raw对象中，并在第二行绘制该频率内容。参数pick获取我们希望显示其频谱的通道，以Python列表变量形式给出。这里我们将`data`赋值给该参数，以绘制所有通道的频谱[6]。

我们也可以通过`exclude`参数排除显示被标记为坏通道的通道的频谱。要绘制通道的平均频谱，我们可以将average参数设置为`True`布尔值（`average = True`）[6]。

```python
spectrum_raw = data_raw.compute_psd()
spectrum_raw.plot(picks="data", exclude="bads")
```

由于用于绘图的导入数据包含不同类型，每种通道类型的频谱显示在三个不同的窗口中（图4.7）。该图中每个频谱的颜色显示了其通道在右侧头部模型中的位置。虚线表示所应用滤波器的上下边界[6]。

##### 4.3.2 Topomap显示

我们可以在头皮地形图上绘制跨传感器的频谱功率，这被称为拓扑图。`plot_topomap`属性帮助我们实现这一目标。在不为`bands`参数应用任何值的情况下使用此属性，会在五个最常见的频段中绘制拓扑图（图4.8）。该图中功率的单位是分贝，与图4.7相同[6]。

```python
spectrum_raw.plot_topomap(ch_type="eeg")
```

使用`plot_topo`属性可以绘制所有传感器在其头部位置的功率谱，但默认情况下，此属性仅显示MEG通道。要为EEG通道显示此功能，我们应该通过以下代码限制它。在此代码中，我们选择头部模型和频谱背景的颜色为白色，频谱颜色为黑色。EEG通道在其位置的功率谱可以在图4.9中看到[6]。

```python
spectrum_raw.pick("eeg").plot_topo(color="k", fig_facecolor="w",
axis_facecolor="w")
```

##### 4.3.3 保存MNE生成的绘图和图像

有时我们需要保存MNE处理生成的绘图图像。保存图像至关重要，尤其是在为论文准备图像时。我们可以使用matplotlib的savefig函数，以我们期望的名称和分辨率保存MNE生成的图像。为此，我们需要将任何`plot`属性的代码行赋值给一个变量。该变量具有图形类型。因此，我们可以将此变量作为图像保存在我们的操作系统中。例如，在以下代码中，我们将`plot_topomap`属性的输出保存到名为`plot_topomap`的变量中。在第二行，我们通过savefig函数第一个输入中指定的名称和目录保存该图形，即`plot_topomap`属性的结果。保存图像的分辨率在dpi参数中指定，其格式在format参数中指定。

```python
plot_topomap = spectrum_raw.plot_topomap(ch_type="eeg")
plot_topomap.savefig('plot_topomap', dpi=200, format='tif')
```

#### 4.4 EEG信号预处理

许多伪迹以其不良影响污染了EEG信号。在从EEG信号中提取任何信息之前，我们需要清除这些信号中的任何噪声。一些伪迹具有环境背景，例如交流电源线频率、建筑物内不受欢迎的听觉噪声，以及附近电梯和手机的电磁噪声。其中一些伪迹是仪器伪迹，如EEG传感器故障和导线移动。其中一些信号属于生物类别，例如眼动和眨眼、ECG节律信号、由身体运动引起的肌电图（EMG）伪迹等。有多种方法可以清除这些伪迹的数据。在下一节中，我们描述了一些处理EEG噪声最重要的方法，即预处理方法。

##### 4.4.1 设置EEG参考

EEG信号是EEG电极与参考电极之间的电压。参考电极记录的信号从所有其他EEG传感器记录的信号中减去。参考电极的位置通常在受试者头部附近的某个位置。因此，参考电极信号具有环境影响，这些影响包含在其他EEG传感器信号中，但不是由大脑引起的电位。参考电极位置可以在耳垂、鼻子、乳突和锁骨上[7]。

有时在预处理步骤中，我们可能需要将EEG参考更改为另一个通道信号或所有通道信号的平均值。这项工作称为重新参考[7]。

这里我们处理的是仅包含EEG和EOG通道的受限原始数据。我们可以使用`set_eeg_reference`属性通过现有通道更改参考，并使用其信号作为新参考重新计算数据。此属性中新参考的通道名称是`ref_channels`属性。在以下代码中，我们以现有通道‘EEG 060’为例重新参考数据[7]。

```python
data_raw_EEG_EOG = data_raw.copy()
data_raw_EEG_EOG.pick_types(meg=False, eeg=True, eog=True)
data_raw_EEG_EOG_reref = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_reref.set_eeg_reference(ref_channels=['EEG 060'])
```

我们可以将数据重新参考到两个通道的平均值，例如，将数据参考到两个耳垂的平均值。为此，我们可以使用相同的函数，如下所示[7]。

```python
data_raw_EEG_EOG_rerefby2 = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_rerefby2.set_eeg_reference(ref_channels=['EEG 059','EEG 060'])
```

预处理的重要步骤之一是将数据重新参考到一个名为平均参考的虚拟参考。在平均重新参考中，所有EEG信号减去所有通道的平均信号。此操作主要在EEG预处理的最后阶段进行[7]。

```python
data_raw_EEG_EOG_averef = data_raw_EEG_EOG.copy()
data_raw_EEG_EOG_averef.set_eeg_reference(ref_channels=['average'])
```

我们可以使用`set_bipolar_reference`函数进行双极重新参考，该函数在对侧方法中运行。想象名为‘EEG 002’的通道并且‘EEG 004’对称地放置在头部两侧，我们希望以双极参考的方式引用它们。以下代码展示了如何完成此任务[7]。

```python
data_raw_2ch_bipolarref = data_raw_EEG_EOG.copy()
data_raw_2ch_bipolarref.pick_channels(["EEG 002", "EEG 004"])
mne.set_bipolar_reference(data_raw_2ch_bipolarref, anode=['EEG 002'],
                          cathode=['EEG 004'])
```

有时，头皮上参考通道的信号并未与EEG原始数据一起保存。我们可能需要将所有数据加上之前的参考数据重新参考到一个新的头皮电极上。为此，我们使用`add_reference_channels`信号。我们在`ref_channels`参数中指定之前参考通道的名称。`add_reference_channels`函数会将我们指定的参考通道（目前由全零组成）添加到原始数据中。我们再次使用`set_eeg_reference`属性，将所有通道数据加上之前的参考重新参考[7]。

例如，假设在记录信号期间，示例EEG原始数据是参考到‘EEG 061’通道的。该通道的信号在数据集中不存在。在以下代码中，我们通过`add_reference_channels`函数将‘EEG 061’通道作为之前的参考通道添加到数据集中。之后，我们使用`set_eeg_reference`属性将所有通道重新参考到通道名‘EEG 060’[7]。

```python
data_raw_EEG_EOG_addRefChannel = \
    mne.add_reference_channels(data_raw_EEG_EOG, ref_channels=["EEG 061"])
data_raw_EEG_EOG_addRefChannel_reref = \
    data_raw_EEG_EOG_addRefChannel.set_eeg_reference(ref_channels=['EEG 060'])
```

##### 4.4.2 去除坏通道和数据段

下一节重点介绍数据的视觉清洗。首先我们展示如何检测和清洗坏通道，然后展示如何检测和拒绝坏的时间段[8]。

###### 4.4.2.1 坏通道检测

EEG数据中的坏通道是指那些功能失常并提供噪声数据的通道。我们应该检查EEG通道，看看是否有通道没有有效信号。如果我们在绘图窗口中通过绘图将某个通道识别为噪声，可以将其放入`bads`字段的列表中，如4.3.1节所示。例如，我们想检查从通道名‘EEG 050’到通道名‘EEG 059’的EEG通道中哪个是噪声（图4.10）。我们可以使用`pick_channels_regexp`函数来减少绘图窗口中EEG通道的数量。在以下命令中，我们处理的是仅包含EEG信号的`data_raw_EOG`数据。`regexp`参数中的‘.’是一个通配符，用于提取我们所需边界内的数据[8]。

![img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_116_0.png](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_116_0.png)

**图4.10.** 显示名为‘EEG 050’到‘EEG 059’的EEG通道的信号。

```python
data_raw_EEG = data_raw.pick_types(meg=False, eeg=True, exclude=[])
data_raw_EEG_picks = mne.pick_channels_regexp(data_raw_EEG.ch_names,
                                              regexp="EEG 05.")
data_raw_EEG.plot(order=data_raw_EEG_picks, n_channels=len(data_raw_EEG_picks))
```

我们可以看到通道‘EEG 051’和‘EEG 053’的行为不符合脑源信号的模式。在绘图窗口中点击这些通道的信号进行标记后，这些通道被添加到‘bads’列表中。以下命令用于查看、添加和从‘bads’列表中移除通道。可以通过append和extend属性分别添加单个通道和通道列表。可以通过pop(-n)移除最后*n*个通道[8]。

```python
print(data_raw_EEG.info["bads"])
data_raw_EEG.info["bads"].append("EEG 050")
data_raw_EEG.info["bads"].extend(["EEG 051", "EEG 052"])
data_raw_EEG.info["bads"].pop(-n)
```

也可以通过以下命令用其他通道名替换整个‘bads’列表[8]。

```python
data_raw_EEG.info["bads"] = new_bads_list
```

###### 4.4.2.2 处理坏通道

检测到噪声通道后，我们可以很容易地通过drop_channels属性将其移除，如4.2.3节所述。但在大多数研究中，移除通道会破坏不同会话和受试者数据之间传感器数量和位置的相似性。因此，坏通道的信号可以通过其他非噪声通道的信号来恢复，而无需移除噪声通道。在插值方法中，我们可以根据其他有效传感器的信号来插值噪声通道的信号。对于插值，MNE包使用球面样条方法。`interpolate_bads`属性帮助我们插值噪声通道。插值这些通道后，该属性可以通过将`reset_bads`参数设置为‘True’来格式化‘bads’列表，或者通过设置为‘False’来不格式化它[8]。

![img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_117_0.png](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_117_0.png)

**图4.11.** 显示通道插值的效果（上图：插值前，下图：插值后）。

在以下命令中，我们没有格式化‘bads’列表，以便更好地显示插值前后噪声通道的变化[8]。

```python
data_raw_EEG_interp = data_raw_EEG.copy().interpolate_bads(reset_bads=False)

data_raw_EEG.plot(n_channels=10, duration=30, start=41.0, title="Before interpolation", bad_color='r')

data_raw_EEG_interp.plot(n_channels=10, duration=30, start=41.0, title="After interpolation", bad_color='r')
```

图4.11包含从10个EEG通道记录的10个原始信号；其中两个信号被标记为‘坏’通道。顶部窗口显示了这两个信号在插值前的行为，底部窗口显示了它们在插值后的行为[8]。

###### 4.4.2.3 标注数据段

数据标注有几种模型。第一种模型是在绘图窗口中手动标注数据。我们可以在绘图窗口中可视化数据并沿着时间轴移动后，检测到噪声数据段。通过在键盘上按‘a’键，标注框会在绘图窗口中打开。如图4.12所示，标注框有一些选项，可以添加我们想要的名称以及标注时间段的开始和结束时间。例如，在此图中，我们定义了一个名为‘低频噪声’的新标注，因为在高亮区域中很明显，一些通道信号受到了低频噪声的污染[9]。

关闭绘图窗口后，我们定义的标注会保存在数据对象中。我们可以通过使用`annotations`属性并输入以下命令来检查数据的标注信息[9]。

```python
print(data_raw_EEG.annotations)
```

另一种手动标注数据的方法是使用代码。当我们有关于信号中事件发生时间的信息时，此方法特别适用。`annotations`函数可以帮助我们实现此目的[9]。

例如，假设在数据记录的第10到20秒和第50到60秒之间存在两个休息部分。我们有以下命令将此数据部分标注为‘休息’。我们在第一行从仅包含EEG信号的对象中获取EEG信号的开始时间。我们在下面命令的第一到第三行分别定义了数据两个休息部分的开始时间、持续时间和描述。在第四行将标注信息保存到标注对象后，我们通过`set_annotations`属性将此标注添加到EEG数据中[9]。

![img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_118_0.png](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_118_0.png)

**图4.12.** 在绘图窗口中手动标注EEG信号。在此图中，我们将一个时间段标注为‘低频噪声’。

![img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_119_0.png](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_119_0.png)

**图4.13.** 通过代码中的手动标注标注数据的两个休息部分。

![img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_119_1.png](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_119_1.png)

**图4.14.** 自动标注受EOG伪影污染的EEG数据部分。

```python
onsets = [data_raw_EEG.first_time + 10, data_raw_EEG.first_time + 50]
durations = [10, 10]
descriptions = ["rest1", "rest 2"]
block_annots = mne.Annotations(
    onset=onsets,
    duration=durations,
    description=descriptions,
    orig_time=data_raw_EEG.info["meas_date"])
data_raw_EEG.set_annotations(data_raw_EEG.annotations + block_annots)
data_raw_EEG.plot()
```

运行上述命令后手动标注的结果如图4.13所示。

也有一些自动标注噪声数据的方法。`find_eog_events`和`find_ecg_events`两个函数是自动检测受EOG和ECG伪影污染的数据部分的函数。以下命令和图4.14展示了使用这些自动方法检测EOG伪影的模式。我们使用了全部原始数据进行眼动的自动检测，但我们标注的是仅包含EEG数据的原始数据。我们还将眼动持续时间设置为0.5秒，这在不同受试者之间有所不同。我们在下面命令的第四行将标注时间段的名称设置为‘眼动’[9]。

```python
eog_events = mne.preprocessing.find_eog_events(data_raw)
onsets = eog_events[:, 0] / data_raw_EEG.info["sfreq"] - 0.25
durations = [0.5] * len(eog_events)
descriptions = ["eye blink"] * len(eog_events)
blink_annot = mne.Annotations(
    onsets, durations, descriptions,
    orig_time=data_raw_EEG.info["meas_date"])
data_raw_EEG.set_annotations(blink_annot)
data_raw_EEG.plot()
```

###### 4.4.2.4 拒绝不良数据段

有一个名为 `reject_by_annotation` 的参数，它可用于许多预处理函数，例如 `epochs`、`ICA`、`find_eog_events`、`find_ecg_events`、`compute_raw_covariance` 和 `compute_psd`。如果我们使用 `epochs` 函数并设置 `reject_by_annotation = True`，该函数将对数据集进行分段，并移除任何与注释重叠的段；这些注释的描述以‘bad’开头 [9]。

第二种移除已标注时间段的方法使用以下设计的函数。该函数裁剪未被标注为‘eye blink’的数据段，并将这些数据段拼接在一起 [10]。

```python
def reject_bad_segs(raw):
    """ This function rejects all time spans annotated as 'eye blink' and
    concatenates the rest"""
    raw_new = []
    for n in range(len(data_raw.annotations)):
        if raw.annotations.description[n] != 'eye blink':
            raw_new.append(raw.copy().crop(tmin=raw.annotations.onset[n],
            tmax=raw.annotations.onset[n+1],include_tmax=False))
    return mne.concatenate_raws(raw_new)
```

##### 4.4.3 数据滤波与重采样

滤波通常是预处理脑电信号的第一步。这些信号通常存在于有限的频带内。因此，我们需要抑制截止值以上和以下的频率分量。`filter` 属性有助于对数据进行滤波。该属性在参数 `l_freq` 处获取下通带边缘，在参数 `h_freq` 处获取上通带边缘，在 `picks` 参数处获取要应用此滤波器的通道，以及在 `method` 参数处获取滤波方法，可以是‘fir’或‘iir’ [10]。

脑电数据在记录后，脑电信号会有一些基线漂移（图 4.15）。我们可以使用信号的高通滤波来校正漂移并清除这种伪迹。在下面的代码中，我们使用了一个上通带边缘为‘1 Hz’的 fir 滤波器，并将此滤波器应用于整个原始数据。默认情况下，如果我们不指定 `method` 参数，滤波方法设置为 fir [11]。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_121_0.png)

**图 4.15.** 一段偏离基线的脑电信号时间窗口。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_121_1.png)

**图 4.16.** 使用 1 Hz 高通滤波去除同一时间窗口脑电信号中的漂移。

```python
data_raw_filtered = data_raw.copy()
data_raw_filtered.filter(l_freq=1, h_freq=None)
data_raw_filtered.plot()
```

如你所见，在图 4.15 中，脑电通道 008 到 027 存在基线漂移，但在应用高通 fir 滤波器后，这种漂移从信号中被清除了，如图 4.16 所示 [11]。

如果需要可视化滤波器并检查其信息，我们可以在代码中使用 `plot_filter` 和 `create_filter` 函数。由于 `create_filter` 函数的第一个输入需要 NumPy 数组格式的数据，我们使用 `get_data` 属性从原始对象中提取数据，如 4.2.4 节所述。通过以下命令，我们在第一行将滤波器信息保存在 `filter_params` 变量中，并在第二行将其在 flim 频率范围内可视化（图 4.17）[11]。

```python
filter_params = mne.filter.create_filter(data_raw.get_data(),
data_raw.info["sfreq"], l_freq=1, h_freq=None)

mne.viz.plot_filter(filter_params, raw.info["sfreq"], flim=(0.01, 5))
```

# Signal Processing with Python

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_122_0.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_122_1.png)

如果我们需要移除低于特定值的频率分量，必须将该数值赋给 h_freq 参数。这样，我们的滤波器就充当高通或带通滤波器 [11]。

脑电信号中的一个主要噪声是‘工频噪声’，它在交流电源线频率及其谐波处表现出很强的功率。例如，我们导入的原始数据受到 60 Hz 工频噪声的污染。因此，我们可以在信号的功率谱密度（PSD）中看到 60 Hz 及其谐波处的峰值（图 4.18）[11]。

# Signal Processing with Python

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_123_0.png)

陷波滤波用于清除信号中的工频噪声。在 Python 中，我们可以使用 `notch_filter` 属性，但如图 4.18 所示，这种噪声对脑电类型信号的影响小于对脑磁类型信号的影响。因此，使用 `picks` 参数，我们只对脑磁通道应用陷波滤波器。在下面的命令中，我们增加了陷波滤波的宽度以移除工频噪声频率处的峰值。应用陷波滤波后，PSD 中的峰值被清除了（图 4.19）[12]。

```python
freqs = (60, 120, 180, 240)
data_raw_notch_filtered = data_raw.copy()
data_raw_notch_filtered.notch_filter(freqs=freqs, notch_widths=4,
    picks=data_raw.ch_names[0:314])
fig = data_raw_notch_filtered.compute_psd(fmax=250).plot(average=True,
    picks="data", exclude="bads")
```

我们可以通过重采样来增加或减少数据量。为此，我们可以使用 `resample` 属性。该属性在 `sfreq` 参数处获取新的采样率。需要注意的是，要降低采样率（降采样），我们需要将 `sfreq` 率设置为低于信号当前的采样率。信号中存在的最高频率分量是采样率值除以二，即奈奎斯特频率。在下面的命令中，我们将采样率降低到 200 Hz。

```python
data_raw_downsampled = data_raw.copy()
data_raw_downsampled.resample(sfreq=200)
```

##### 4.4.4 通过 ICA 去除伪迹

ICA 被认为是脑电信号预处理的合适方法，因为它允许从大脑记录的信号中提取伪迹。应用 ICA 后，混合的脑电信号被映射到独立分量。其中一些分量反映大脑源数据，另一些反映非大脑源数据，后者应从数据中移除 [13]。

已经发明了许多用于 ICA 计算的算法。MNE Python 包可以通过三种不同的算法实现 ICA：‘fastica’ 和 ‘infomax’，两者都是综合性算法，以及更快、更稳健的 ‘picard’ 算法。MNE 默认使用 ‘fastica’ 算法。在 MNE 中实现 ICA 的第一步是必须创建一个 ICA 对象。在此步骤中指定一些通用参数。然后，通过 fit 属性将 ICA 对象拟合到数据以提取独立分量。然后，我们应该检查 ICA 分量并拒绝噪声分量，以清除脑电信号中的噪声，如眼动、肌电、心跳、通道噪声等。剩余的分量可以使用 apply 属性重建无噪声的脑电信号 [14]。

有人认为，在 ICA 之前应用主成分分析（PCA）可以通过丢弃较小的尾随特征值并最小化输入数据的成对依赖性来改善 ICA 结果 [15]。MNE 包将输入数据缩放到单位方差并进行白化，以处理具有不同单位的不同通道类型（脑磁和脑电）。然后，MNE 在 ICA 实现之前使用 PCA 方法对预白化数据进行分解。noise_cov 参数是 ICA 函数中的默认值。如果 noise_cov = None，则所有通道数据按标准差缩放。如果此参数等于 Covariance（即从输入数据的协方差计算出的噪声协方差），则所有通道使用协方差值进行预白化。PCA 实现后，前 n 个分量可以通过 ICA 算法，使用我们在 ICA 函数中分配给 n_components 参数的值。n_components 的值可以是 0 到 1 之间的浮点数，表示我们在 ICA 算法中使用的分量数量的比例 [14]。

慢速漂移会对 ICA 方法的结果产生负面影响。因此，最好使用 1 Hz 截止频率的高通滤波对输入数据进行滤波。

```python
data_raw_filt = data_raw.copy().filter(l_freq=1.0, h_freq=None)
```

ICA 对象使用 PCA 方法的前 n_components 个分量构建到滤波后的输入数据中。如下所示的代码所示，一个随机种子值

## 使用Python进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_125_0.png)

**图 4.20.** MNE图中的ICA分解与传感器信号重建。

分配给`random_state`参数，以确保每次使用相似输入进行ICA实现时都能得到相同的结果。将`auto`值赋予`max_iter`参数，用于设置将ICA对象拟合到输入数据的最大迭代次数（见以下代码第二行）。若使用'fastica'算法实现ICA，此数值为1000；若使用'infomax'或'picard'算法，则为500。可通过ICA函数中的`method`参数更改ICA计算的算法。此处我们仅保留EEG信号并将其导入ICA方法，以计算EEG信号的ICA [14]。

```python
data_raw_filt_EEG = data_raw_filt.copy()
data_raw_filt_EEG.pick_types(meg=False, eeg=True, eog=False)
ica=mne.preprocessing.ICA(n_components=59, max_iter="auto",random_state=97)
ica.fit(data_raw_filt_EEG)
```

可视化独立成分（ICs）后，我们排除被识别为噪声的ICs。被排除的ICs名称列于`ICA.exclude`中。传感器信号的重建可使用所有ICs（除`ICA.exclude`中存在的ICs外）以及所有未参与ICA分解的主成分（PCs）（即PCA残差成分）来执行。图4.20展示了MNE包的ICA分解与传感器信号重建的框图 [14]。

`plot_sources`属性显示ICs的时间序列。点击ICs信号可排除这些ICs并将其添加到`ICA.exclude`列表中。图4.21为IC时间序列。通过右键点击左侧栏中这些ICs的名称，其详细信息会在ICA属性窗口中弹出。如上述代码所示，我们对所有59个PCs计算了ICA，但在图4.21中仅显示了十个成分。显然，ICA003和ICA000分别是EOG和ECG伪迹，因为其时间序列中存在眼动和ECG节律。我们点击其信号将其放入`ICA.exclude`列表 [14]。

为显示这两个ICs的更多信息，我们打开其属性窗口。这些窗口包含拓扑图、栅格图、功率谱，

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_126_0.png)

**图 4.21.** 时间窗口中的ICs。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_126_1.png)

**图 4.22.** 属性窗口中前两个ICs的更多信息。

以及每个EEG段的方差。我们可以通过检查每个ICs在时间上的行为以及属性窗口中的每个选项，将其标注为大脑或伪迹组 [16]。如图4.22所示，ICA000的拓扑图中前额区域存在模式，证实该IC为EOG伪迹。从ICA003成分的拓扑图中也可看出，该成分在颈部附近通道更强，这符合ECG伪迹的预期 [14]。

由于我们将前两个ICs标记为伪迹，它们已加入不良ICs组。我们可以通过输入`print(ICA.exclude)`查看其ID。我们可以传递以下代码，在一个图中显示所有计算出的ICs拓扑图。图4.23显示了全部59个ICs中前20个ICs的拓扑图。由于我们将这两个ICs标记为不良ICs，其标签显示为灰色 [14]。

```python
ica.plot_components()
```

要检查我们想要的每个ICs的属性窗口，可以通过将ICs的ID放入`picks`属性来传递以下代码 [14]。

```python
ica.plot_properties(data_raw_filt_EEG, picks=[0,1,2,3])
```

## ICA成分

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_127_0.png)

**图 4.23.** 一个窗口中20个计算出的ICs的拓扑图。由于我们将噪声ICs放入不良ICs组，其标签显示为灰色。

我们可以绘制ICA去除前后的信号，以确保我们想要去除的ICs确实对信号清理有影响。`plot_overlay`属性显示这些信号并在此方面提供帮助。`exclude`参数接收我们希望查看其去除效果的ICs。我们还通过`picks`参数限制了绘图中的信号类型。此属性默认仅绘制信号的前3秒，但要显示任意时长的信号，可在此属性的`start`和`stop`参数中指定起始和结束时间 [14]。

图4.24显示了通过传递以下代码实现的EOG去除对EEG信号的影响。此图表明了EOG去除对蝴蝶图的影响 [14]。

```python
ica.plot_overlay(data_raw_filt_EEG, exclude=[0], picks="eeg")
```

图4.25显示了EOG去除对EEG信号平均值的影响 [14]。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_128_0.png)

**图 4.24.** EOG伪迹去除对EEG信号蝴蝶图的影响。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_128_1.png)

**图 4.25.** EOG伪迹去除对EEG信号平均值的影响。

设置排除后，我们需要重建传感器信号。`apply`属性在此方面提供帮助 [14]。

```python
reconst_raw = data_raw_filt.copy()
ica.apply(reconst_raw)
```

#### 4.5 EEG信号处理

我们在4.4节讨论了脑信号清理的基本方法。现在是时候更进一步，从信号中提取信息了。在本节中，我们将从无噪信号中提取特征。特征提取方法不胜枚举，EEG特征也数不胜数。此处我们将解释一些显著的特征提取方法。

##### 4.5.1 诱发响应分析

数据包含许多标签。首先，我们需要对数据进行分段，以保留对我们重要的部分。

###### 4.5.1.1 从原始对象创建分段数据并可视化

对数据分段后，我们得到epoch数据结构。Epoch对象是具有相同持续时间的EEG/MEG信号块。它们代表与重复实验事件时间锁定的数据。在epochs内部，数据按以下顺序排列 [17]。

```
(n_epochs, n_channels, n_times)
```

4-31

例如，导入原始数据并将其保存在`raw_data`对象后，我们可以将‘STI 014’通道中记录的事件信息存储到名为events的新变量中。此变量携带事件信息，如事件名称和发生时间，这些对于epoch提取至关重要 [17]。

```python
data_events = mne.find_events(data_raw, stim_channel="STI 014")
```

现在我们可以通过epochs函数将原始数据制作成data_raw_epoched对象。此函数还接收tmin（每个epoch的开始时间）和tmax（每个epoch的结束时间）[17]。

```python
data_epochs = mne.Epochs(data_raw, data_events, tmin=-0.2, tmax=0.8)
```

通过打印`epochs`变量，控制台将显示每个epoch对应每个事件的编号 [17]。

```python
print(data_epochs.event_id)
```

我们可以通过plot属性`epochs.plot()`可视化分段信号。此命令仅在普通窗口中显示epochs（图4.26）[17, 18]。
我们还可以在plot属性中添加其他参数，以获得信息更丰富的图表，其中包含每个epoch的事件信息（图4.27）[18]。

```python
data_epochs.plot(events=data_events)
```

如4.2.6节所述，我们为每个事件定义了描述，并将其放入名为`event_dict`的字典中。我们也可以使用这些事件描述对数据进行分段并

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_129_0.png)

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_130_0.png)

**图 4.27.** 按事件ID可视化分段数据。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_130_1.png)

**图 4.28.** 对应‘face’和‘buttonpress’的分段数据可视化。

可视化它们。对应‘face’和‘buttonpress’的分段数据以我们期望的颜色（红色和蓝色）显示在图4.28中，借助以下代码实现 [18]。

```python
data_epochs = mne.Epochs(data_raw, data_events, tmin=-0.2, tmax=0.8,
                        event_id=event_dict, preload=True)

face_and_buttonpresses = mne.pick_events(data_events, include=[5, 32])
data_epochs["face","buttonpress"].plot(
    events=face_and_buttonpresses,
    event_id=event_dict,
    event_color=dict(buttonpress="red", face="blue"))
```

我们还可以使用compute_psd绘制epochs的功率谱。图4.29显示了EEG信号中‘auditory’ epochs的功率谱 [18]。

## 使用Python进行信号处理

![图 4.29. EEG信号中听觉时段的功率谱。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_131_0.png)

![图 4.30. '听觉'时段的图像图（每行是该时段EEG信号的平均值）。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_131_1.png)

```python
data_epochs["auditory"].compute_psd().plot(picks="eeg", exclude="bads")
```

图像图是一种同时绘制多个时段的便捷方式。图像图中的每一行代表一个单独的时段，列代表时间。时段信号的每个值在图像图中由一种颜色表示。我们在单独的颜色图上可视化每个通道的信号。此外，我们可以跨通道组合时段信号，并在图像图中进行可视化。在图4.30中，我们使用以下代码[18]，通过EEG信号的平均值绘制了'听觉'时段的此图像。

```python
data_epochs["auditory"].plot_image(picks="eeg", combine="mean")
```

###### 4.5.1.2 移除噪声时段

通过检查和滚动时域信号，我们可能会检测到一些试验是带噪声的，需要从数据集中移除。我们应该在绘图窗口中点击这些试验来执行此操作。点击后，这些试验信号的颜色会变为红色，并且关闭绘图窗口后这些试验将被移除。例如，在图4.31中，我们选择了试验179和180作为噪声试验，关闭此绘图窗口后它们将从数据集中省略[18]。

![图 4.31. 通过在绘图窗口中目视检查移除噪声试验。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_132_0.png)

有时，我们看到某个试验中某些通道的信号存在异常值。将这些试验保留在我们的数据集中可能会导致错误的结果。因此，我们需要省略这些时段。有一种自动方法可以在这些情况下帮助我们。我们首先需要在字典中设计拒绝标准。这个字典基于峰峰值信号幅度值来拒绝时段。换句话说，我们在拒绝字典中为每种通道类型设置一个值。因此，我们可以排除任何信号峰值高于或低于该值的时段。在以下代码中，我们省略了EEG信号的PTP值超出150 μV范围且EOG信号的PTP值超出250 μV范围的时段[19, 20]。

```python
reject_criteria = dict(eeg=150e-6, eog=250e-6)
data_epochs.drop_bad(reject=reject_criteria)
```

###### 4.5.1.3 ERP分析

在丢弃所有不良时段后，是时候通过创建诱发对象来计算诱发相关响应了。我们需要指定事件的名称，并使用average属性来生成诱发对象。例如，在以下代码中，我们在evoke_visual_right对象中生成了听觉/左事件的ERP。我们使用plot属性在时域中绘制生成的对象。我们使用了1-40 Hz滤波后的数据，并仅保留EEG数据以在EEG通道上更好地显示听觉ERP图（图4.32）[20]。

```python
evoke_visual_right = data_epochs["auditory/left"].average()
evoke_visual_right.plot(spatial_colors=True)
```

![图 4.32. 对应于左听觉事件的EEG滤波通道的ERP时间序列。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_133_0.png)

![图 4.33. 'EEG 047'滤波通道的左耳听觉ERP。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_133_1.png)

为了检查单个通道的ERP信号，我们可以在`picks`参数中指定该通道的名称，如图4.33和以下代码所示[20]。

```python
evoke_visual_right.plot(picks='EEG 047', spatial_colors=True)
```

我们可以通过`plot_topomap`属性获得我们期望的特定时间或时间跨度的ERP拓扑图。此函数获取拓扑图在事件发生时刻之前和之后的时间。此外，我们可以为在average参数中指定的时间持续长度的平均值绘制拓扑图，该时间持续的中心在`times`参数中设定。在以下代码中，我们绘制了事件发生前0.1秒、发生后0.1秒和发生后0.3秒的三个0.05秒时间跨度的拓扑图（图4.34）[20]。

![图 4.34. 事件发生前0.1秒、发生后0.1秒和发生后0.3秒的三个0.05秒时间跨度的左耳听觉ERP。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_134_0.png)

![图 4.35. 蝴蝶图和拓扑图中三个特定秒数的左耳听觉ERP。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_134_1.png)

```python
evoke_visual_right.plot_topomap(times=[-0.1, 0.1, 0.3], average=0.05)
```

我们可以通过`plot_joint`属性在一个图形窗口中同时获得拓扑图和蝴蝶图（图4.35）[20]。

```python
evoke_visual_right.plot_joint(times=[-0.1, 0.1, 0.3])
```

##### 4.5.2 时频分析

时频分析有许多方法，如短时傅里叶变换、Wigner–Ville分布、小波变换等。例如，我们借助`tfr_morlet`函数中的Morlet小波计算时段的时频表示。此函数在其第一个输入中获取分段数据，频率范围在`freqs`中，小波周期数在`n_cycles`中。此函数也可以返回试验间一致性，但我们在此将其关闭。在以下代码中，我们使用Morlet小波在1-40 Hz频率范围内计算了具有左耳听觉事件的信号时段的TFR。第一个EEG通道的TFR结果如图4.36所示[21]。

![图 4.36. 与左耳听觉事件相关的第一个EEG通道信号时段的TFR。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_135_0.png)

```python
import numpy as np
freqs = np.logspace(*np.log10([1, 40]), num=40)
n_cycles = freqs / 8
power = mne.time_frequency.tfr_morlet(
    data_epochs["auditory/left"],
    freqs=freqs,
    n_cycles=n_cycles,
    return_itc=False)
power.plot([0], baseline=(-0.2, 0), mode="logratio", title=power.ch_names[0])
```

##### 4.5.3 源定位

在源定位中，我们将EEG或MEG传感器数据投影到头部模型内的3D位置。换句话说，数据从传感器位置图上记录的时间序列转换为头部内部空间位置的时间序列。

所需的数据和函数如下[22]：

```python
import numpy as np
import matplotlib.pyplot as plt
import mne
from mne.datasets import sample
from mne.minimum_norm import make_inverse_operator, apply_inverse
```

在本节中，我们使用仅包含EEG通道的1-40 Hz滤波样本数据。然后我们计算仅携带MEG通道和事件'1'的诱发数据[22]。

## 使用Python进行信号处理

```python
data_fname = 'D:\MNE sample data/sample_audvis_filt-0-40_raw.fif'
#导入原始数据
data_raw = mne.io.read_raw_fif(data_fname)
data_raw = data_raw.pick_types(
    meg=False, eeg=True, eog=False, stim = True)
data_events = mne.find_events(data_raw, stim_channel="STI 014")
event_id = dict(aud_l=1)  # 事件触发器和条件
tmin = -0.2  # 每个时段的开始（触发器前200ms）
tmax = 0.8  # 每个时段的结束（触发器后800ms）
baseline = (None, 0)  # 表示从第一时刻到t = 0
data_epochs = mne.Epochs(
    data_raw,
    data_events,
    event_id,
    tmin,
    tmax,
    proj=True,
    picks=("eeg"),
    baseline=baseline)
```

我们计算正则化噪声协方差，因为这是inverse_operator函数所需的。

```python
data_noise_cov = mne.compute_covariance(
    data_epochs, tmax=0.0, method=["shrunk", "empirical"], rank=None,
    verbose=True)
fig_cov, fig_spectra = mne.viz.plot_cov(data_noise_cov, data_raw.info)

data_evoked = data_epochs.average().pick("eeg")
data_evoked.plot(time_unit="s")
data_evoked.plot_topomap(times=np.linspace(0, 0.8, 5), ch_type="mag")

data_evoked.plot_white(data_noise_cov, time_unit="s") #清理诱发数据
```

在源定位之前，我们应该导入坐标系。一些MNE-Python对象（称为forward）携带有关坐标的信息，我们在编码开始时导入它们[23]。以下代码帮助我们导入前向模型。

```python
data_path = sample.data_path()
fmName = data_path / "MEG" / "sample" / "sample_audvis-eeg-oct-6-fwd.fif"
forward_model = mne.read_forward_solution(fmName)
```

之后，我们需要通过以下代码创建逆算子。

```python
inverse_operator = make_inverse_operator(
    data_evoked.info, forward_model, data_noise_cov, loose=0.2, depth=0.8)
```

源时间序列及其位置将由以下代码确定。MNE包使得可以使用MNE、dSPM、sLORETA和eLORETA等方法计算源定位。所有这些方法都可以分配给method参数[22]。源时间进程输出携带有关偶极子在时间和位置上的激活信息，残差输出携带源时间序列[22]。详细来说，stc是源随时间变化的振幅，并仅携带激活振幅。我们需要访问 `source space`（`src`）以获取源位置。每个时间序列都可以分配给 FreeSurfer 表面上的一个顶点（空间位置），这些表面是通过对膨胀的大脑表示进行三维三角剖分生成的。激活振幅存储在 `stc.data` 矩阵中。该矩阵中的值代表了信号在位置（行）和时间点（列）上的强度。左右半球的表面表示存储在 FreeSurfer 中。我们可以通过传递 `stc.lh_data` 来访问左半球的激活振幅数据。我们可以通过传递 `stc.rh_data` 来访问右半球的激活振幅数据。两者都是 $m \times n$ 矩阵。$m$ 是空间位置的数量，$n$ 是时间点的数量。`stc.vertices` 包含表面位置的索引。`stc.lh_vertno` 和 `stc.rh_vertno` 是大脑左右半球模型上的位置索引 [22]。

```
method = "dSPM"
snr = 3.0
lambda2 = 1.0 / snr**2
stc, residual = apply_inverse(
    data_evoked,
    inverse_operator,
    lambda2,
    method=method,
    pick_ori=None,
    return_residual=True,
    verbose=True)
```

图 4.37 展示了传感器和源水平的诱发信号。上图是来自传感器的诱发信号，下图是来自源的相同信号 [22]。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_137_0.png)

**图 4.37.** 传感器水平（上图）和源水平（下图）的诱发信号。

## 使用 Python 进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_138_0.png)

图 4.38. 诱发数据的源定位窗口。

```
upperplot = data_evoked.plot()
lowerplot = residual.plot()
```

通过传递以下代码，将弹出一个新窗口（图 4.38）。该窗口包含大脑的源定位图像。在此窗口的左列中，有用于时间、颜色和移动调整的工具。在右侧，我们可以通过更改底部的时间，查看两个半球的哪些大脑部分在诱发数据中随时间变化而更活跃 [22]。

```
subjects_dir = data_path / "subjects"
surfer_kwargs = dict(
    hemi="both",
    subjects_dir=subjects_dir,
    clim=dict(kind="value", lims=[8, 12, 15]),
    views="lateral",
    initial_time=time_max,
    time_unit="s",
    size=(800, 800),
    smoothing_steps=10)
brain = stc.plot(**surfer_kwargs)
```

由于我们需要访问源位置，因此我们转向计算 `src`，它代表候选源位置的位置和方向。我们可以通过 MNE 中预存的信息创建 `src` 对象，如以下代码所示 [22]。

```
data_path = sample.data_path()
subjects_dir = data_path / "subjects"
subject = "sample"
src = mne.setup_source_space(
    subject, spacing="oct4", add_dist="patch", subjects_dir=subjects_dir)
```

`src[0]['rr']` 包含左半球的所有顶点坐标，`src[1]['rr']` 包含右半球的所有顶点坐标。我们可以通过传递 `src[0]['rr'][stc.lh_vertno]` 来访问导入数据集左半球的源位置，通过传递 `src[1]['rr'][stc.rh_vertno]` 来访问右半球的源位置。如果我们想访问每个源信号的位置，可以将导入的信号限制在 `apply_inverse` 函数中，并分别导入每个传感器时间序列的数据 [24]。

## 参考文献

- [1] Kumar J S and Bhuvaneswari P 2012 Analysis of electroencephalography (EEG) signals and its categorization—a study *Proc. Eng.* **38** 2525–36
- [2] MNE Developers 2021 *The Raw Data Structure: Continuous Data* (https://mne.tools/0.23/auto_tutorials/raw/10_raw_overview.html#sphx-glr-auto-tutorials-raw-10-raw-overview-py) (accessed 22 June 2023)
- [3] MNE Developers 2021 *Importing Data from EEG Devices* (https://mne.tools/0.23/auto_tutorials/io/20_reading_eeg_data.html#sphx-glr-auto-tutorials-io-20-reading-eeg-data-py) (accessed 22 June 2023)
- [4] MNE Developers 2023 *mne.io.Raw* (https://mne.tools/0.23/generated/mne.io.Raw.html#mne.io.Raw) (accessed 22 June 2023)
- [5] MNE Developers 2023 *Working with Events* (https://mne.tools/stable/auto_tutorials/raw/20_event_arrays.html) (accessed 22 June 2023)
- [6] MNE Developers 2023 *Built-in Plotting Methods for Raw Objects* (https://mne.tools/stable/auto_tutorials/raw/40_visualize_raw.html#sphx-glr-auto-tutorials-raw-40-visualize-raw-py) (accessed 22 June 2023)
- [7] MNE Developers 2023 *Setting the EEG Reference* (https://mne.tools/stable/auto_tutorials/preprocessing/55_setting_eeg_reference.html) (accessed 22 June 2023)
- [8] MNE Developers 2023 *Handling Bad Channels* (https://mne.tools/stable/auto_tutorials/preprocessing/15_handling_bad_channels.html) (accessed 22 June 2023)
- [9] MNE Developers 2023 *Rejecting Bad Data Spans and Breaks* (https://mne.tools/stable/auto_tutorials/preprocessing/20_rejecting_bad_data.html) (accessed 22 June 2023)
- [10] MNE Developers 2023 *filter* (https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.filter) (accessed 22 June 2023)
- [11] MNE Developers 2023 *Filtering and Resampling Data* (https://mne.tools/stable/auto_tutorials/preprocessing/30_filtering_resampling.html#sphx-glr-auto-tutorials-preprocessing-30-filtering-resampling-py) (accessed 22 June 2023)
- [12] MNE Developers 2023 *mne.filter.notch_filter* (https://mne.tools/stable/generated/mne.filter.notch_filter.html) (accessed 22 June 2023)
- [13] Rejer I and Gorski P 2013 *Inria HAL* 10.1007/978-3-642-40925-7_11 (posted online 27 March 2017) Independent Component Analysis for EEG Data Preprocessing—Algorithms Comparison (https://inria.hal.science/hal-01496056)
- [14] MNE Developers 2023 *Repairing Artifacts with ICA* (https://mne.tools/stable/auto_tutorials/preprocessing/40_artifact_correction_ica.html#sphx-glr-auto-tutorials-preprocessing-40-artifact-correction-ica-py) (accessed Jul. 08, 2023)
- [15] Draper B A *et al* 2003 Recognizing faces with PCA and ICA *Comput. Vis. Image Underst.* **91** 115–37
- [16] Chaumon M *et al* 2015 A practical guide to the selection of independent components of the electroencephalogram for artifact correction *J. Neurosci. Methods* **250** 47–63
- [17] MNE Developers 2023 *The Epochs Data Structure: Discontinuous Data* (https://mne.tools/stable/auto_tutorials/epochs/10_epochs_overview.html#sphx-glr-auto-tutorials-epochs-10-epochs-overview-py) (accessed 09 July 2023)
- [18] MNE Developers 2023 *Visualizing Epoched Data* https://mne.tools/stable/auto_tutorials/epochs/20_visualize_epochs.html#sphx-glr-auto-tutorials-epochs-20-visualize-epochs-py (accessed 10 July 2023)
- [19] MNE Developers 2023 mne.Epochs (https://mne.tools/stable/generated/mne.Epochs.html#mne.Epochs.drop_bad) (accessed 10 July 2023)
- [20] MNE Developers 2023 *EEG Analysis—Event-Related Potentials (ERPs)* (https://mne.tools/stable/auto_tutorials/evoked/30_eeg_erp.html) (accessed 10 July 2023)
- [21] MNE Developers 2023 *Time Frequency Sensor Analysis* (https://mne.tools/stable/auto_tutorials/time-freq/20_sensors_time_frequency.html#sphx-glr-auto-tutorials-time-freq-20-sensors-time-frequency-py) (accessed 10 July 2023)
- [22] MNE Developers 2023 *Source Localization with MNE, dSPM, sLORETA, and eLORETA* (https://mne.tools/stable/auto_tutorials/inverse/30_mne_dspm_loreta.html) (accessed 11 July 2023)
- [23] MNE Developers 2023 *Working with CTF data: the Brainstorm auditory dataset* (https://mne.tools/stable/auto_tutorials/io/60_ctf_bst_auditory.html#sphx-glr-auto-tutorials-io-60-ctf-bst-auditory-py) (accessed 22 December 2023)
- [24] MNE Developers 2023 *The SourceEstimate Data Structure* (https://mne.tools/stable/auto_tutorials/inverse/10_stc_class.html#relationship-to-sourcespaces-src) (accessed 17 July 2023)

## 使用 Python 进行信号处理
一种实用方法
Irshad Ahmad Ansari 和 Varun Bajaj

## 第 5 章

### AG-PSO：使用特征提取对不平衡数据集进行心脏病预测

Deepika Sainani 和 Urvashi P Shukla

医疗保健是人类生活中的一项基本责任。心脏病通常与心脏和血管功能受损有关。心血管疾病的早期检测技术有助于确定对高风险个体的适当干预措施，最终降低其风险。本文研究了不同的机器学习模型，以在面对不平衡数据集和大样本量的情况下预测心脏病并提高分类准确性。所应用的数据增强技术是针对表格数据的合成数据增强（SMOTE）。选择合适的特征是分类中至关重要的预处理步骤，涉及移除不必要、重复和干扰的属性。通过这样做，可以提高模型性能，降低计算成本，并解决维度灾难问题。为了实现特征选择，使用了二进制粒子群优化（BPSO），因为它是一种强大且高效的全局搜索技术。它特别适合特征选择问题，因为它能够有效地探索大型搜索空间、计算效率高、易于实现且参数要求最少。因此，BPSO 是解决特征选择任务的高效算法。所使用的数据集是 Kaggle 档案中的心脏病患者数据。这些模型表现良好，具有更好的准确性和更少的假阳性。

#### 5.1 引言

根据约瑟夫·皮拉提斯的说法，身体健康是幸福的首要要求，他强调了身体健康对整体健康的重要性。温斯顿·S·丘吉尔也认同健康的公民是一个国家最大的财富，并强调了维护他们的重要性。心力衰竭，一个严重的健康问题，已经由于现代不健康的生活方式以及其他疾病[1]，其发病率有所上升。

心血管疾病（CVD）是全球主要的死亡原因之一，影响着国家的发展和经济。当心脏无法泵出足够的血液以满足身体需求时，就会导致心力衰竭。尽管心血管疾病的确切病因尚不清楚，但年龄、遗传、体重指数、高血压、吸烟、糖尿病和胆固醇水平等几个重要因素被认为起着重要作用。胸痛、身体其他部位不适和呼吸急促是心血管疾病的典型症状。因此，及时检测对于确保充分治疗至关重要[2, 3]。然而，这些检测方法产生的大量序列数据，使得在疾病早期阶段进行准确分析成为一个重大挑战。心脏病学在一个不断变化的动态环境中运作，新的发展不断涌现。因此，准确且最新的心血管疾病统计数据对于有效追踪和预测该疾病的进程至关重要。

关于心脏病的风险因素已经进行了大量研究。寻找一种可靠且实用的方法来确定这些风险因素仍然是一个研究难题。为了研究不同疾病相关变量与数据隐藏信息之间的关联，通常会使用疾病预测技术[4]。这些方法旨在挖掘有价值的信息，以帮助预测心脏病的发生和发展。

为了提高心脏病预测领域的性能，各种机器学习（ML）和深度学习技术已被广泛应用。通过将大型数据集分解为较小的组，ML可以发现数据中的模式，这些模式可用于决策[5]。现代ML技术已被用于预测心力衰竭相关的不良事件并评估病情的严重程度[6–8]。研究人员使用了多种现有的分类器来预测心脏病，例如回归树、支持向量机（SVM）、逻辑回归（logistic）、K近邻（KNN）、门控循环单元、卷积神经网络、集成方法、深度信念网络和深度神经网络。这些分类器在分析数据的不同方面和生成准确的心脏病预测方面表现出有效性。研究人员希望通过利用这些算法的力量来增强诊断能力，实现心脏病的早期诊断。通常用于心脏病预测的特征选择方法如图5.1所示。

为了通过ML进行准确预测，一个稳健的数据集对于为模型提供关于手头问题的各种特征和特性的见解至关重要。然而，在相对较小的数据集上训练ML模型时，它们通常会遭受过拟合，导致在给定的输入训练数据上预测准确性高，但在新的、未见过的数据上表现不佳。为了克服这个问题，使用了技术来平衡数据集中的类别，并使用模式分析重新生成人工数据。通过使用模式分析，科学家可以创建与实际数据集中发现的模式非常相似的人工数据。可以使用这种合成数据来扩展训练集，这为模型提供了更广泛的示例库。此外，还使用了类别平衡策略来纠正数据集中不同类别分布中的任何显著不平衡。这不仅减少了对多数类别的偏差，并增强了模型对新数据的泛化能力，还确保模型接触到每个类别的充分代表性。通过平衡类别并使用虚假数据增强数据集，ML算法可以克服小型数据集带来的限制，产生更可靠和准确的预测。这些方法提高了现有数据的利用率，并改善了模型在实际场景中的性能。本文在多个方面做出了重要贡献，包括：

- 1. 解决类别不平衡和小数据集规模问题：用于心脏病预测的小规模数据的可用性带来了挑战。本文通过应用创建合成数据的策略来解决这一问题，并使用SMOTE算法来解决类别不平衡问题。这改进了数据集，并确保了不同分类的平衡表示。
- 2. 特征选择的重要性：这是一个关键的预处理步骤。它有助于理解每个特征对预测总体准确性的贡献。特征选择通过减少过拟合和消除冗余及噪声数据来提高模型的准确性。本研究成功地使用元启发式方法，特别是BPSO，解决了特征子集选择的NP难问题。
- 3. 基本ML算法的实施：在特征选择和预处理过程完成后，本研究使用多种常见的ML算法来预测心脏病。这些算法利用所获得的知识，从数据中准确地预测未来。

本研究通过解决类别不平衡、最小数据集规模和特征选择等问题，为心脏病预测领域做出了贡献。它强调了使用预处理方法和选择正确特征以提高用于预测心脏病的ML模型的准确性和可靠性的重要性。

文章结构如下：第5.1节：作者概述和贡献。本节简要概述了情况，并详细说明了作者的具体贡献。作者强调了研究问题的重要性，并介绍了他们自己的方法或观点。下一节，第5.2节：文献综述，提供了全面的文献综述，作者评估了近期关于感兴趣主题的研究和调查。它确立了当前的研究水平，指出了研究空白，并强调了所提贡献的必要性。然后，第5.3节：具有详细步骤的重要贡献模型，重点介绍了论文的重要贡献，并详细介绍了推荐的模型或方法。作者描述了逐步过程，包括数据预处理、特征选择和完整的模型。最后，第5.4节：结果、讨论、结论性评述和未来贡献。这里展示了进行的实验或分析的结果。作者讨论了研究结果、其含义以及从研究中获得的任何见解。提供了结论性评述以总结研究的关键成果和贡献。此外，作者还讨论了潜在的未来研究方向或可以从进一步研究中受益的领域。

#### 5.2 文献综述

在本节中，作者对过去几年设计的各种现有ML模型进行了大量研究。完整的调查结果列于表5.1中。

#### 5.3 提出的方法

在本文中，完整的方法分为三个部分，如图5.2所示。

##### 5.3.1 数据增强与不平衡（SMOTE）

SMOTE方法是一种流行的过采样技术，用于解决数据类别不平衡以及合成点的生成问题。当数据集中一个类别的样本数量显著多于另一个类别时，就会出现类别不平衡。数据集由多数类（也称为负类）主导，而少数类（也称为正类）在数据集中只占较小比例。随着商业、教育和政府等各个行业大规模数据的增长，数据不平衡问题已成为一个严重的问题。

正确分类少数类对于解决现实世界的问题至关重要。因此，需要找到能够解决数据不平衡并消除对多数类偏差的有效解决方案。SMOTE [19] 提供了一种创建

**Python信号处理**

表5.1. 关于现有心脏病预测方法的广泛文献综述。

| 作者 | 年份 | 数据集 | 方法 | 结果 | 观察 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sibo Prasad Patro *等* [9] | 2023 | UC Irvine 仓库的克利夫兰数据库 | 基于融合的集成模型与机器学习的混合 | 由于基于直方图的梯度提升模型，增强了预测能力 | 提升技术主要用于提高小数据集的准确性。 |
| Chintan M. Bhatt *等* [10] | 2023 | Kaggle CVD | 多种模型，如随机K-模式、决策树（DT）、随机森林（RF）、XGBoost（XGB）、多层感知机（MP） | 所有算法报告的准确率为86%，最高的MP为87.23% | (1) 单一数据集 (2) 生活方式因素 (3) 未评估留出测试性能 (4) 未评估可解释性 |
| Mohamed G. El-Shafey *等* [11] | 2022 | 克利夫兰和Statlog数据库 | 混合遗传算法和粒子群优化与随机森林，GAPSO-RF | 95.6%（克利夫兰）和91.4%（Statlog） | (1) 应评估更多分类器 (2) 高计算成本和时间复杂度 |
| Vikas Chaurasia *等* [12] | 2022 | Kaggle数据集 | DT、SVM、梯度提升（GBC）、基于梯度提升的序列特征选择（GBSFS）、RF、多层感知机（MLP）、额外树（ET）、线性回归（LR）、KNN | 报告11个特征的准确率为98.78% | |
| Abid Ishaq *等* [13] | 2021 | UC Irvine机器学习仓库有299条记录，13个特征 | SVM、梯度提升分类器、额外树分类器、高斯朴素贝叶斯（GNB）、LR、随机梯度分类器、DT和AdaBoost | 使用SMOTE达到92.62% | |
| Aqsa Rahim 等 [14] | 2021 | Framingham和克利夫兰 | GBFS特征、数据不平衡SMOTE、DT、RF、MLP、SVM、ET、GBC、LR和基于堆叠的心血管疾病诊断缺失值被使用 | Framingham、心脏病和克利夫兰），相应的准确率分别为99.1、98.0和95.5%。 | (1) 集成技术中可以使用更多分类器。 (2) 此外，需要实时评估，而不是在最先进的数据集上进行。 |
| Devansh Shal 等 [15] | 2020 | 克利夫兰数据库 | NB、DT、KNN和RF | 90.78%（KNN） | 为了获得更高的准确性，必须使用更复杂的模型组合。 |
| Mustafa Jan 等 [16] | 2018 | 克利夫兰和匈牙利 | SVM、人工神经网络、GNB、回归分析和RF是集成学习中结合的五种分类器模型技术。还采用了十折交叉验证。 | | 可以在不同的数据集上进行分析。 |
| Nida Khateeb 等 [17] | 2017 | 克利夫兰和Statlog | IBk（KNN）、J48和bagging分类器/机器学习技术，以及朴素贝叶斯、SMOTE | 使用重采样达到79.20% | |
| Ismail Babaoglu 等 [18] | 2010 | 运动压力测试 | 基于特征选择技术的SVM分类模型，使用BPSO（BPSO-FST）或使用GA的特征选择技术（GA-FST）架构 | 使用BPSO-FST和11个特征达到81.46% | 调优参数过多，难以在如此小的数据上找到准确性 |

**图5.2.** 执行主要步骤的基本轮廓。

为少数类别生成合成样本，平衡类别分布并改善其代表性。研究人员和实践者可以通过使用SMOTE来克服类别不平衡造成的困难，并在现实世界中保证更精确的分类。

有几种方法，可以大致分为三类[20]，可用于对不平衡数据进行分类。

- 1. 数据级方法：数据级方法涉及调整或改变原始数据集，以创建一个平衡的数据集，从而能够使用常见的机器学习算法。这包括欠采样、过采样或结合两者的混合策略等方法。目标是通过减少多数类别的实例（欠采样）或增加少数类别的实例（过采样）来实现更平等的类别表示。
- 2. 算法级方法：这种方法修改或创建新的方法或算法，专门用于处理不平衡数据。这些改进提高了算法有效处理类别不平衡的能力，而无需进行大量的数据操作。目标是开发能够自动管理不平衡数据集并做出准确预测的算法。
- 3. 代价敏感方法：为了在考虑误分类相关代价的同时提高分类准确性，代价敏感方法结合了数据级和算法级策略。该策略旨在减少误分类少数类别的负面影响，这些影响在后果或代价方面通常更为严重。代价敏感技术旨在通过在学习过程中考虑数据的不平衡性质，来优化准确性与误分类相关代价之间的权衡。

这些策略可用于应用各种解决方案来解决不平衡数据集带来的问题，最终提高分类性能并减少类别不平衡的影响。在数据级方法中还有三种子方法：欠采样、过采样和混合方法。

- 1. 欠采样：为了减少多数类别在样本中的主导地位，随机删除该类别的实例。通过删除主导类别的样本来使数据集更加平衡。
- 2. 过采样：为了增加少数类别在数据集中的代表性，此方法包括随机复制少数类别的样本。通过增加少数类别的样本数量使数据集更加平衡。
- 3. 混合方法：混合方法结合了欠采样和过采样方法，以生成平衡的数据集。通常首先使用过采样技术来增加少数类别的样本数量。然后使用欠采样技术从主导类别中移除样本，以确保两个类别的平等表示。

然而，欠采样和过采样方法都有一些缺点。可以使用SMOTE来克服这些限制。SMOTE是一种过采样技术，仅为少数类别生成人工样本。它避免了任意过采样可能导致的过拟合问题。SMOTE使用在彼此接近的正样本之间进行插值，并专注于特征空间，而不仅仅是复制实例。为了创建平衡的数据集[21]，该算法创建了更能代表少数类别的新实例。

在本研究中，我们在两种情况下都应用了SMOTE，即数据增强以及解决数据或类别不平衡问题。详细步骤如下：

```
**算法1. SMOTE（数据增强和类别不平衡）**

输入：预处理的数据立方体：$D\{M \times N\}$，其中$M$是观测值，$N$是特征
输出：增强和平衡的数据集：$\widetilde{D} \{\widetilde{M} \times \widetilde{N}\}$
**步骤1：** 选择随机数据子集 $\widetilde{D} \in S$
**步骤2：** 从KNN $X$找到欧几里得距离
**步骤3：** 选择一个随机数 $\delta \in (0, 1)$
**步骤4：** 将差值乘以 $\delta$ 并相加以生成新样本
$\widetilde{D}_i = Z_i + \delta(Z_i - X_i)$
```

##### 5.3.2 特征子集选择（BPSO）

数据的维度在分类算法的性能中起着至关重要的作用[22]。当数据集包含大量特征时，它会增加学习算法（如分类器）混淆的可能性，从而导致性能下降。为了解决这一挑战，特征选择（FS）是一项基本

###### 特征选择

特征选择（FS）是一种预处理步骤，用于提升分类方法的性能[23]。FS是从数据集中剔除重复、无用和噪声特征的过程。

FS的好处不仅在于提高算法效率；它还能减少计算所需的时间。然而，在开发FS算法时，需要考虑两个关键因素[24]。首先，找到能产生最佳结果的最合适特征子集至关重要。这涉及识别最相关、信息量最大的特征，同时丢弃冗余或不太重要的特征。其次，需要评估特征子集的质量，确保所选特征能有效捕捉数据中的判别模式。

通过解决这些问题并实施有效的FS技术，可以降低数据维度，从而提升分类算法的性能并缩短计算时间。

在FS研究中，过滤模型和包装模型最常用于评估一组特征的质量。过滤模型主要基于特征与类别之间的关系和依赖性来评估特征组。主成分分析、信息增益和F分数都是过滤方法的例子[25]。这些方法在不考虑特定学习算法工作原理的情况下，评估特征的有用性和区分能力。另一方面，包装模型在评估过程中评估所选学习算法（例如分类算法）的有效性。评估通过将学习算法作为特征子集评估的一部分来进行。与过滤方法相比，包装技术通常需要更多时间进行优化，因为每个特征子集都使用所选学习算法进行评估。然而，当主要目标是提高特定学习技术的性能时，包装方法更优。

寻找最佳特征集是FS方法的另一个重要部分。通常使用三种基本方法：完全（穷举）搜索、随机搜索和启发式搜索。穷举搜索涉及评估每个可能的特征子集并选择最佳的一个。然而，对于大型数据集，这种方法变得不切实际且耗时，因为它需要为具有$N$个特征的数据集评估$2^N$个子集。

随机搜索是一种替代方法，它随机探索特征子集。虽然随机搜索不能保证找到绝对最佳的子集，但在实践中它仍然有效，并且避免了与穷举搜索相关的计算负担。启发式搜索方法使用特定的规则或策略来帮助找到最佳特征子集。这些方法试图在所选子集的质量和计算效率之间取得平衡。

为了处理复杂且计算挑战大的条件，开发了一类称为元启发式算法的优化方法。当传统的精确方法无法在合理时间内提供可行的解决方案时，这些算法尤其有用。元启发式算法受自然现象、社会行为或进化过程的启发，可以更有效地搜索解空间。与保证最优解的精确方法不同，元启发式算法提供通常质量良好的近似解。它们适应性强，可用于解决工程、物流和金融等多个领域的广泛问题。元启发式算法通过利用其智能探索和利用搜索空间的能力，为优化提供了一种强大且适应性强的方法，能够为复杂的现实世界问题找到接近最优的解。

有几种分类法用于对元启发式算法进行分类，其中一种基于灵感来源[26]。在基于种群的元启发式算法中，群体智能和进化算法是两种最广泛使用的。进化算法在优化过程开始时随机选择初始种群。一旦达到停止点，种群就会以进化的方式反复修改。遗传算法[27]和差分进化[28]是进化算法的两个著名例子。

一种著名的元启发式技术是粒子群优化（PSO）[29]，它基于鱼群和鸟群的互动方式。在PSO中，通过引导一组粒子来识别最优解，每个粒子代表一个潜在的解。每个粒子根据其已识别的最佳位置以及群体中其他粒子发现的最佳位置来调整其位置。通过信息交换，粒子可以相互通信并逐渐接近宇宙的理想状态。PSO以其简单性、收敛速度和易用性而闻名。它已被用于解决函数优化、聚类和神经网络训练等优化问题。由于该方法能够快速适应变化的条件并轻松搜索搜索空间，PSO是解决各个领域复杂优化问题的强大工具。

BPSO[30]是标准PSO方法的一种扩展，专门用于解决二进制或离散优化问题。在现实世界中，决策变量通常表示为二进制值，其中每个变量只能取两种可能状态之一，例如开/关或存在/不存在。BPSO通过修改PSO在二进制搜索空间中的指导原则来解决这类问题。BPSO利用多个粒子的集体智能，在二进制解空间中搜索最佳的二进制变量集，以最大化或最小化目标函数。

在本文中，作者实现了BPSO；详细算法如算法2所示。不同的BPSO参数如下表5.2所述进行初始化。

该算法设计为迭代直到达到最大重复次数，设置为1,000。数据集的维度设置为16，对应于特征的数量，种群大小设置为30。算法中的每个粒子表示为一个由0和1组成的字符串，其中0表示特征不存在，1表示特征被选中。初始种群和速度是随机选择的相同大小的矩阵。

均方根误差（RMSE）是算法中使用的代价函数。它衡量SVM预测的标签与实际标签之间的差异。在代价函数评估后修改粒子位置。算法跟踪两个最优位置：个人最佳（**pbest**），代表粒子迄今为止达到的最佳位置；全局最佳（**gBest**），是邻域中任何粒子达到的最佳位置。此外，每个粒子还考虑其邻近粒子达到的最佳位置，称为局部最佳（**nbest**）。

当一个粒子将整个种群视为其邻域时，邻域的最佳性能成为全局最佳（**gBest**）。这个全局最佳位置作为算法实现的所选特征子集。

###### 算法2. BPSO。

```
输入：预处理后的数据立方体：$\tilde{D}_{\tilde{M} \times \tilde{N}}$
输出：特征子集：$\tilde{S} = \{\tilde{M} \times \tilde{n} \ll \tilde{N}\}$
初始参数：$c_1 = 0.5$, $c_2 = 0.7$, $w = 0.3$, $\alpha \in [0, 1]$, $V \in [0, 1]$
步骤1：编码：$P_{\tilde{M} \times \tilde{N}} = (1 \dots 0 0 \dots, 1 0 \dots 0)$
$V_{\tilde{M} \times \tilde{N}} = (0, \dots 11 \dots, 01 \dots 1)$
步骤2：代价函数：
$gbest = RMSE$
$RMSE = \sqrt{(y_i - y_{svm})^2}$
步骤3：位置更新：
$\tilde{V}_{i+1} = w \times V + c_1 \times \alpha \times (pbest - P_i) + c_2 \times \alpha \times (nbest - P_i)$
$\tilde{P}_{i+1} = \tilde{V}_{i+1} + \tilde{P}_i$
步骤4：变异：
如果 $\tilde{P}_{i+1}(k) = \begin{cases} 0 & 1 \text{ 如果 } \alpha > 0.5 \end{cases}$
步骤5：停止条件：如果 $T = 5000$
步骤6：子集 $\tilde{S} = gBest$
```

###### 表5.2. 不同的BPSO参数。

| 参数 | 值 |
| :--- | :--- |
| 种群大小 ($P$) | 30 |
| 最大迭代次数 ($T$) | 500 |
| 加速常数 ($c_1$) | 0.5 |
| 加速常数 ($c_2$) | 0.7 |
| 初始权重 ($w$) | 0.3 |
| 维度 ($d$) | $\tilde{N} = 16$ |

##### 5.3.3 预测（多种机器学习算法）

在本分析中，我们比较了五种机器学习算法。以下部分将详细介绍每种算法及其所需的参数设置。

1.  逻辑回归 [31]：逻辑回归是一种统计技术，用于将一个分类因变量与一个或多个自变量相关联。当因变量仅有两个可能的值（例如，真或假、是或否、0或1等）时，它可应用于广泛的二元分类问题。在逻辑回归中，使用一个称为S形函数或逻辑函数的函数来描述因变量作为自变量的函数。S形逻辑函数有效地将输入值转换到0到1之间的范围。根据患者是否存在心脏疾病，该范围表示因变量为1的可能性。

2.  决策树 [32]：决策树通常被用作机器学习、数据挖掘和其他相关领域中决策过程的可视化表示。其结构设计类似于一棵树，其中叶节点代表类名，内部节点用于属性测试，分支代表测试结果。决策树既可用于分类也可用于回归应用。与旨在预测连续值的回归不同，分类的目标是根据新实例的特征确定其类别。决策树算法通过根据特征值周期性地将数据分割成子组来构建树。此过程持续进行，直到达到预定的停止阈值或每个子集变得同质。决策树的关键在于类别的分布是否均匀。

3.  随机森林分类器 [33]：随机森林分类器是一种强大的集成学习技术，它使用决策树。它常用于涉及二元和多类分类的机器学习应用中。该算法在训练数据的多个随机选择子集上构建决策树，并整合它们的预测以获得最终预测。随机森林分类器使用一组随机选择的特征来训练每棵树，这显著减少了过拟合并提高了模型泛化到新数据的能力。该算法将每个决策树应用于输入数据，并为每棵树确定预期的类标签，以使用随机森林分类器生成预测。

4.  朴素贝叶斯 [34]：朴素贝叶斯分类器是一种用于分类的机器学习概率方法。这种推理的理论基础是贝叶斯定理，该定理指出，在给定证据的情况下，假设的概率等于在给定假设的情况下证据的概率乘以假设的先验概率。在计算给定输入特征的每个类标签的可能性后，朴素贝叶斯分类器选择概率最高的类标签。贝叶斯定理用于计算此概率，其前提是特征条件独立。通过假设一个特定属性的存在与否不影响任何其他属性的存在与否，计算得以简化并变得更容易。

5.  KNN [35]：KNN是一种灵活的非参数方法，常用于机器学习中的分类和回归应用。它通过考虑数据点的近邻，提供了一种简单但有效的方法来分类或预测特定数据点的标签。KNN算法使用距离度量（如欧几里得距离或余弦相似度）从训练数据中确定与新数据点最近的K个数据点。这些邻居是根据它们与添加到特征空间中的最新数据点的接近程度来选择的。在使用该方法的分类任务中，然后将K个邻居中出现最频繁的标签应用于最新的数据点。在执行回归任务时，计算机能够预测下一个数据点的值。

#### 5.4 模拟研究的参数设置

本节包含有关所用数据集、所用平台以及所用各种分析指标的详细信息。使用各种分析指标来评估算法的有用性和性能。这些指标是根据它们对问题领域的适用性以及它们描述算法性能的准确性，经过仔细考虑后选择的。总的来说，本节全面讨论了所用的数据集、所用的分析平台以及用于评估算法成功的几个指标。考虑这些方面是为了全面理解实验设计，从而得出有见地的观察和可靠的结果。

##### 5.4.1 实验数据集

用于预测心脏疾病所需的数据集是从Kaggle档案库中挖掘的 [36]。数据由四个不同的数据集汇编而成：克利夫兰、匈牙利、瑞士和长滩V数据库。提供了数据集特征的摘要，包括患者记录数量和存在的特征。该数据集包含总共1025条患者记录，是用于心脏疾病预后的重要且全面的数据库。它包括13个独立的组成部分，每个部分捕捉了患者健康和医疗背景的不同方面。一个因特征也是目标变量的一部分，用于确定是否存在心脏疾病。该数据集通过合并来自不同来源的数据，为训练和评估心脏疾病预测模型提供了全面且具有代表性的样本。包含来自不同地区的多个数据集提高了数据集的稳健性和泛化性。

##### 5.4.2 实验平台

为了评估我们的机器学习模型，我们使用了Google Colab。只需一个网络浏览器即可访问和使用Colab环境。这些硬件规格确保了我们的实验高效进行，使得所使用的机器学习算法能够更快地处理并达到最佳性能。为了进行实验，我们在具有以下规格的计算机系统上执行：系统配备8GB RAM，Intel(R) Core(TM) i7–3630QM处理器，运行频率为2.40 GHz。

##### 5.4.3 评估指标

主要问题是确定模型是否能够区分原始标签和派生标签。我们使用了多个指标来评估模型在此项困难任务中的性能。至关重要的是要记住，不应将其他项目元素置于模型的选择和实现之上。为了评估模型识别虚假新闻的能力，数据经过了一套全面的评估标准。机器学习模型使用多种指标进行评估，例如分类报告、混淆矩阵等。真正例表示当实际和预测的类值均为正时，对正结果的准确预测。相反，真负例在表5.3中指定。

表5.3. 心脏病数据库的不同参数。

| 指标 | 公式 |
| :--- | :--- |
| 准确率 | $\frac{(TP + TN)}{(TP + FN + TN + FP)}$ |
| 精确率 | $\frac{TP}{(TP + FP)}$ |
| 召回率 | $\frac{TP}{(TP + FN)}$ |
| F1分数 | $\frac{2 \times (Precision \times Recall)}{(Precision + Recall)}$ |

#### 5.5 结果与分析

本研究中采用的方法包含几个关键阶段。首先是数据增强和类别平衡。使用合成少数类过采样技术来增加数据集大小并处理类别不平衡问题。该方法有效地将数据集中的观察数量增加了一倍，确保每个类别具有相同数量的样本。在数据增强和类别平衡之后，进行了特征预处理。它需要几个重要的操作。首先，应用归一化来缩放特征并将其置于一致的范围内。其次，使用适当的技术填充缺失值，以确保数据集的完整性。最后，将分类特征编码为数值表示，使其能够包含在后续的分析步骤中。方法论的下一步是从原始特征集中选择一个较小的特征子集。使用BPSO方法进行此决策。BPSO方法使用的定义成本函数是RMSE与SVM的结合，因为它迭代地寻找最佳特征子集。BPSO算法的优化曲线如图5.3所示，

#### 5.6 结论

本文探讨了用于心脏病预测和分类精度提升的不同类型机器学习方法，尤其是在处理样本量大和数据集不平衡等问题时。将采用SMOTE技术进行数据增强以克服这些问题。SMOTE有助于数据集的平衡和扩充，从而提升模型性能。此外，特征选择将作为分类过程中的关键预处理步骤。通过去除不必要、冗余和噪声特征来清理数据集。执行特征选择可以提升模型性能、降低计算成本，并缓解维度灾难问题。将采用的高效特征选择方法是BPSO。由于其能够高效探索巨大搜索空间、计算效率高、使用简单且参数要求低，BPSO是实现此目的的理想选择。本项目将使用Kaggle上的心脏病数据集。目标是通过运用上述方法和模型，提高心脏病预测的准确率并降低假阳性率。根据目前的数据，模型表现良好，显示出准确率提升和假阳性率降低。这些令人鼓舞的结果证明了所采用方法的有效性，并为预测心脏病的进一步研究和模型开发提供了灵感。

**图5.3.** BPSO的优化曲线。

展示了其在75次迭代内收敛，表明其在寻找合适特征子集方面的高效性。

学习曲线描述了机器学习模型效能与所用训练数据量之间的关系。它解释了随着更多训练数据可用，模型功能如何变化。学习曲线主要由训练集和测试集两部分组成。x轴代表训练集大小或训练样本数量，y轴则显示作为性能指标的准确率。学习曲线展示了随着训练集和测试集规模增加，模型的表现情况。它有助于认识潜在的欠拟合或过拟合问题，并提供关于系统行为和效能的有用信息。

在图5.4中，我们可以观察到，在朴素贝叶斯方法中，学习曲线和测试曲线高度收敛，且两者之间存在许多间隙。因此，这几乎是理想的拟合，模型能够有效地泛化到新数据。对于KNN，曲线处于上升阶段。因此，最初模型无法进行泛化。

ROC曲线（受试者工作特征曲线）是一种展示分类模型整体分类标准的图示。在ROC曲线上，x轴为假阳性率，y轴为真阳性率，显示了在不同分类阈值下真阳性率与假阳性率的关系。ROC曲线下面积（AUC）值展示了模型的性能。我们分析的ROC曲线如图5.5所示。记录了不同AUC的观察结果。当AUC为0.904时，表明逻辑回归模型在区分正负组方面具有很强的判别能力。该AUC值的ROC曲线将明显偏离对角线，表明模型具有高真阳性率和低假阳性率。模型的性能与先前情况相当，AUC为0.905。它仍然具有很强的选择能力，略优于AUC为0.904的情况。ROC曲线将遵循类似的模式，表明模型将达到高真阳性率和低假阳性率。模型的性能仍然可观，但略逊于AUC为0.884的先前示例。与此AUC值相关的ROC曲线可能显示出曲线与对角线之间的分离不那么明显，表明假阳性率相对于真阳性率明显更高。

模型表现出很高的判别能力，AUC为0.970。ROC曲线与对角线之间的显著差异表明假阳性率非常低，真阳性率非常高。这表明该模型在区分正负分类方面非常准确。一个理想的模型，其AUC为1，能在正负类别之间实现最佳区分。当AUC为1时，ROC曲线将是一个阶跃函数，显示没有假阳性，且真阳性率达到理想状态。

我们试图通过图5.5来研究邻居数量及其对训练和测试准确率的影响。该图说明了随着邻居数量增加，模型准确率如何变化。通过观察图表，可以明显看出随着邻居数量增加，准确率明显下降。对于分类或回归任务，当模型考虑更多邻居时，其在训练和测试阶段的准确率往往较低。图5.6的结果表明，增加邻居数量可能导致模型的决策过程变得更多变或噪声更大。由于模型受到潜在敌对或不具代表性邻居的影响更大，准确率可能会因此受损。理解邻居数量与模型正确性之间的关系，有助于在选择此参数的合适值时做出明智的决策。通过平衡包含足够邻近案例以进行精确预测，同时防止过拟合或来自无关邻居的过度影响，可以优化模型的性能。

图5.7可用于分析各种机器学习技术所达到的准确率程度。很明显，在所采用的技术中，随机森林技术和决策树技术表现出最高的准确率。相比之下，与其他模型相比，逻辑回归显示出最低的准确率。随机森林和决策树模型更高的准确率表明，这些算法非常适合当前任务，并能有效识别数据中的潜在模式。然而，逻辑回归较低的准确率表明，它在特定情况下并不总是能够正确预测目标变量。

**图5.4.** 两种机器学习算法的曲线。

**图5.5.** 所应用的各种机器学习方法的ROC曲线。

**图5.6.** KNN邻居分析与测试和训练准确率的关系。

**图5.7.** 所设计的各种模型的准确率分析。

**表5.4.** 关于心脏病预测的现有工作的对比分析。

| 论文 | 年份 | 机器学习算法 | 准确率 (%) |
| :--- | :--- | :--- | :--- |
| Rasmy [41] | 2018 | • 循环神经网络 | 82.2 |
| Nirschi [43] | 2018 | • 随机森林 (RF)<br>• 深度学习 | • 95.2<br>• 97.4 |
| Zhang [42] | 2018 | • RF<br>• n-Gram特征 SVM | RF → 98.2<br>SVM → 95.2 |
| Amin *et al* [40] | 2019 | • 特征选择<br>• 投票法 | 87.4 |
| Ali *et al* [39] | 2019 | • 堆叠SVM | 92.22 |
| Fitriyani *et al* [38] | 2020 | 心脏病预测模型<br>• SVM<br>• 决策树<br>• RF<br>• 朴素贝叶斯 (NB)<br>• LR<br>• MLP | 心脏病预测模型-><br>• 95.90 (staglog)<br>• 98.40 (Cleveland) |
| Rani *et al* [37] | 2021 | 遗传算法和递归特征消除<br>• RF<br>• Adaboost<br>• SVM<br>• NB<br>• LR | • RF-86.6 |
| Vikas Chaurasia *et al* [12] | 2022 | GBSFS特征和<br>• GBC<br>• LR<br>• SVM<br>• DT<br>• KNN<br>• RF<br>• MLP<br>• ET<br>• stacking | Stacking-98.78 |
| 提出的方法 | 2023 | BPSO特征选择和<br>• DT<br>• RF<br>• KNN<br>• NB | RF-98 |

表5.4将当前研究与使用相同数据集的早期研究进行了对比。文献[12]中的工作使用堆叠方法，在采用GBSFS进行特征选择的同时，达到了98.78%的显著准确率。另一项被引用为[37]的工作，将多种机器学习技术与遗传算法和递归特征消除相结合。文献[39]中可以找到使用堆叠SVM、准确率为92.22%的类似研究。文献[40]的作者通过将特征选择与投票系统相结合，报告了87.4%的准确率。被引用为[41]的研究使用了循环神经网络；其报告的准确率为82.22%。最后两篇文献[42]和[43]中的分析基于随机森林方法。这些对比研究被包含在表5.4中，以便对当前工作与先前发表的研究进行全面评估。它展示了所提策略的准确性和竞争力，以及特征选择和分类策略的有效性。这些比较有助于研究人员理解不同程序的表现，并帮助他们确定特定策略的优缺点。

为了提高心脏病的预测精度，本文探讨了多种机器学习模型。在处理样本量大和数据集不均衡等问题时，这一点尤为重要。未来，我们计划寻找更优的数据集和特征选择方法。

## 参考文献

- [1] 世界卫生组织 2017 *《2017年世界卫生统计：监测可持续发展目标的健康状况》*
- [2] Ordonez C 2006 使用训练和测试方法进行心脏病预测的关联规则发现 *IEEE Trans. Inf. Technol. Biomed.* **10** 334–43
- [3] Kusiak A *等* 2006 左心发育不全综合征：使用数据挖掘方法进行知识发现 *Comput. Biol. Med.* **36** 21–40
- [4] Poirier P 2008 健康生活方式：即使你做对了一切，超重也会带来急性冠状动脉事件的额外风险 *Circulation* **117** 3057–9
- [5] Murphy K P 2012 *《机器学习：概率视角》* (Cambridge: MIT Press) Kanimoizhi V A and Thirunavu K 2016 数据挖掘中用于心脏病预测的机器学习算法综述 *Int. J. Adv. Res. Comput. Commun. Eng.* **5** 552–7
- [6] Tripoliti E E, Papadopoulos T G, Karanasiou G S, Naka K K and Fotiadis D I 2017 心力衰竭：通过机器学习技术进行诊断、严重程度评估和不良事件预测 *Comput. Struct. Biotechnol. J.* **15** 26–47
- [7] Anbarasi M, Anupriya E and Iyengar N C H S N 2010 使用遗传算法进行特征子集选择以增强心脏病预测 *Int. J. Eng. Sci. Technol.* **2** 5370–6
- [8] Florence S, BhuvaneswariAmma N G, Annapoornani G and Malathi K 2014 使用神经网络和决策树预测心脏病风险 *Int. J. Innov. Res. Comput. Commun. Eng.* **2** 2320–9798
- [9] Patro S P, Padhy N and Sah R D 2022 使用元分类器提升算法进行心血管疾病预测的集成方法 *Int. J. Data Warehous. Min. (IJDWM)* **18** 1–29
- [10] Bhatt C M, Patel P, Ghetia T and Mazzeo P L 2023 使用机器学习技术进行有效的心脏病预测 *Algorithms* **16** 88
- [11] El-Shafiey M G, Hagag A, El-Dahshan E S A and Ismail M A 2022 基于随机森林的心脏病预测混合遗传算法和粒子群优化方法 *Multimedia Tools Appl.* **81** 18155–79
- [12] Chaurasia V and Chaurasia A 2023 使用基于序列特征选择的集成技术进行心脏病预测表征的新方法 *Biomed. Mater. Devices*
- [13] Ishaq A, Sadiq S, Umer M, Ullah S, Mirjalili S, Rupapara V and Nappi M 2021 使用SMOTE和有效的数据挖掘技术改善心力衰竭患者生存预测 *IEEE Access* **9** 39707–16
- [14] Rahim A, Rasheed Y, Azam F, Anwar M W, Rahim M A and Muzaffar A W 2021 用于有效预测心血管疾病的集成机器学习框架 *IEEE Access* **9** 106575–88
- [15] Shah D, Patel S and Bharti S K 2020 使用机器学习技术进行心脏病预测 *SN Compu. Sci.* **1** 345
- [16] Mustafa J, Awan A A, Khalid M S and Nisar S 2018 使用分类算法开发智能心脏病预测系统的集成方法 *Res. Rep. Clin. Cardiol.* **9** 33–44
- [17] Khateeb N and Usman M 2017 *《国际大数据与物联网会议论文集》* *使用K近邻分类技术的高效心脏病预测系统* 21–6
- [18] Babaoglu İ, Findik O and Ülker E 2010 使用二进制粒子群优化和遗传算法在支持向量机中确定冠状动脉疾病的特征选择模型比较 *Expert Syst. Appl.* **37** 3177–83
- [19] Fernández A, García S, Herrera F and Chawla N 2018 SMOTE用于从不平衡数据中学习：进展与挑战，纪念15周年 *J. Artif. Intell. Res.* **61** 863–905
- [20] Chawla N, Bowyer K W, Hall L O and Kegelmeyer W P 2002 SMOTE：合成少数类过采样技术 1106.1813
- [21] Chawla N, Lazarevic A, Hall L O and Bowyer K W 2003 *《数据库知识发现：PKDD 2003，第七届欧洲数据库知识发现原理与实践会议》* *SMOTEBoost：改进提升法中少数类的预测* (Cavtat-Dubrovnik, Croatia) 107–19
- [22] Kwon O and Sim J M 2013 数据集特征对分类算法性能的影响 *Expert Syst. Appl.* **40** 1847–57
- [23] Dash M and Liu H 1997 用于分类的特征选择 *Intell. Data Anal.* **1** 131–56
- [24] Liu H and Motoda H 1998 *《知识发现与数据挖掘的特征选择》* (New York: Springer) The Springer International Series in Engineering and Computer Science 454
- [25] Katrutsa A and Strijov V 2017 根据评估标准解决多重共线性问题的特征选择方法综合研究 *Expert Syst. Appl.* **76** 1–11
- [26] Talbi E-G 2009 *《元启发式算法：从设计到实现》* (New York: Wiley)
- [27] Holland J H 1992 *《自然与人工系统中的适应》* (Cambridge, MA: MIT Press)
- [28] Storn R and Price K 1997 差分进化-一种简单高效的连续空间全局优化启发式算法 *J. Global Optim.* **11** 4 341–59
- [29] Fernández Martínez J L and Garcia Gonzalo E 2008 广义粒子群优化：粒子群优化进化的新大门 *J. Artif. Evol. Appl.* **2008** 861275
- [30] Chuang L Y, Chang H W, Tu C J and Yang C H 2008 使用基因表达数据进行特征选择的改进二进制粒子群优化 *Comput. Biol. Chem.* **32** 29–38
- [31] Hilbe J M 2011 逻辑回归 *International Encyclopedia of Statistical Science* ed M Lovric (Berlin: Springer) 755–8
- [32] Kingsford C and Salzberg S L 2008 什么是决策树？ *Nat. Biotechnol.* **26** 1011–3
- [33] Biau G and Scornet E 2016 随机森林导览 *Test* **25** 197–227
- [34] Rish I 2001 朴素贝叶斯分类器的实证研究 *IJCAI 2001 Workshop on Empirical Methods in Artificial Intelligence* **3** 41–6
- [35] Guo G, Wang H, Bell D, Bi Y and Greer K 2003 *《迈向有意义的互联网系统2003：CoopIS, DOA, 和 ODBASE》* *基于KNN模型的分类方法* (Catania, Sicily, Italy) 986–96
- [36] https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset
- [37] Rani P, Kumar R, Ahmed N M and Jain A 2021 基于机器学习的心脏病预测决策支持系统 *J. Reliab. Intell. Environ.* **7** 263–75
- [38] Fitriyani N L, Syafrudin M, Alfian G and Rhee J 2020 HDPM：用于临床决策支持系统的有效心脏病预测模型 *IEEE Access* **8** 133034–50
- [39] Ali L, Niamat A, Khan J A, Golilarz N A, Xingzhong X and Noor A *等* 2019 用于有效预测心力衰竭的优化堆叠支持向量机专家系统 *IEEE Access* **7** 54007–14
- [40] Amin M S, Chiam Y K and Varathan K D 2019 在预测心脏病中识别重要特征和数据挖掘技术 *Telemat. Inform.* **36** 82–93
- [41] Rasmy L, Wu Y, Wang N, Geng X, Zheng W J and Wang F *等* 2018 使用大型异构电子健康记录数据集研究基于循环神经网络的心力衰竭发病风险预测模型的泛化性 *J. Biomed. Inform.* **84** 11–6
- [42] Zhang R, Ma S, Shanahan L, Munroe J, Horn S and Speedie S 2018 从电子健康记录中发现和识别纽约心脏协会分类 *BMC Med. Inform. Decis. Mak.* **18** 48
- [43] Nirschl J J, Janowczyk A, Peyster E G, Frank R, Margulies K B, Feldman M D and Madabhushi A 2018 深度学习分类器使用H&E组织全切片图像识别临床心力衰竭患者 *PLoS One* **13** e0192726

## 使用Python进行信号处理

实践方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第6章

### 基于Python的生物信号处理：预记录眼电信号中基线漂移的抑制

K K Mujeeb Rahman

基线漂移是生物信号中常见的伪迹，尤其在心电图（ECG）、眼电图（EOG）和脑电图（EEG）信号中。它指的是信号基线的缓慢漂移或波动，这可能会掩盖潜在的生理信息。基线漂移可由多种因素引起，这些因素向信号中引入低频噪声，导致基线移动。生物信号处理中最大的挑战之一是在不损害信号质量的情况下抑制基线漂移。在本章中，我们以预记录的EOG信号为例，介绍基线漂移及其起源。我们讨论了EOG的归一化和标准化、EOG信号的小波分解以及不同层级信号功率估计等技术。我们还演示了如何使用基于小波能量设定的阈值来过滤EOG样本上的基线漂移。本章配有实践性的Python代码，涵盖了信号加载、小波分解和基线校正。

#### 6.1 引言

生物医学信号，通常称为生物信号，是来自人体各种器官并揭示这些器官健康状态的信号。根据其初始形式，生物信号主要分为两大类：生物电信号和非电生物信号。生物电信号包括但不限于心电图（ECG）、眼电图（EOG）、脑电图（EEG）和肌电图（EMG）[1]。非电生物信号的一些例子包括血压、体温、心率、血氧饱和度（Sp02）等。为了采集生物电信号，必须将生物电极连接到患者身上，而接收非电生物信号则必须使用生物传感器或换能器[2]。此外，还需要一个生物数据采集（Bio-DAQ）模块来记录

##### 6.1.1 基线漂移噪声

基线漂移是一种常见现象，尤其在记录心电图（ECG）、脑电图（EEG）和眼电图（EOG）信号时。基线漂移的原因可能包括以下因素：心脏因呼吸而产生的轻微移动可能导致基线波动。即使是患者最微小的移动或肌肉收缩也可能导致电极移动并影响基线。如果电极与皮肤之间的电接触偶尔中断，也可能引起基线波动。皮肤上的汗液、润滑剂或其他杂质导致电极与皮肤接触不均匀，也可能引起基线波动[7]。此外，随着时间的推移，电极与皮肤接触处会因极化而形成微小的电压电位；该电压电位可能导致基线以缓慢变化的方式漂移。图6.2(a)和(b)分别显示了心电图和眼电信号中的基线漂移。由于基线漂移会扭曲原始基础波形，并使得提取相关特征或检测生物信号中的微小变化变得困难，因此必须将其消除。通过去除基线漂移，生物信号被有效地对齐到一个恒定的参考电平，从而使后续的分析技术（如信号处理或模式识别算法）能够更精确、更有效地运行[8]。

##### 6.1.2 肌肉震颤噪声

在记录生物电信号时，如果肌肉发生非自主收缩或移动，会产生不需要的电脉冲。这些信号被称为“肌肉震颤噪声”。这些震颤会向生物信号中注入噪声，使得准确提取和分析所需信息变得困难[9]。肌电图（EMG）、心电图（ECG）、眼电图（EOG）和脑电图（EEG）等生物信号经常受到肌肉震颤噪声的影响。如果电极放置在肌肉上方，或者受试者过度移动肌肉，这些信号尤其容易受到震颤伪影的污染。图6.3显示了非自主肌肉活动对心电图信号的影响。

##### 6.1.3 电源线干扰

生物信号记录，如心电图、脑电图和肌电信号，经常受到电源线噪声的干扰。电源线与电极或记录设备之间的电磁耦合是干扰的主要来源。根据国家不同，常见的电源线频率为50 Hz或60 Hz[9]。由于其频率与感兴趣的生理信号非常接近，电源线噪声会显著影响生物信号记录，如图6.4所示。这些干扰本质上是周期性的，可能会掩盖或改变潜在的生理数据。

##### 6.1.4 眼电图及其临床应用

眼电图（Electrooculography）是一种测量和捕捉由眼球运动产生的电位的方法，其原理是角膜（眼睛前表面）和视网膜（眼睛后表面）具有不同的电荷。眼电图使用放置在眼睛周围的电极来检测这种偶极子[10, 11]。眼电信号因其无创且相对易于捕捉，成为多种与眼球运动和眼部疾病相关的临床和科学应用的有用工具。本章重点介绍一系列生物信号处理技术，以增强先前采集的原始眼电数据的信噪比，同时最大限度地减少眼电信号引起的基线漂移。眼电图有几个关键用途：在眼球运动分析中，眼电图有助于评估平滑追踪、注视和扫视。通过检查快速眼动期（一个以大脑活动增强和生动梦境为特征的睡眠阶段），眼电图有助于理解不同的睡眠阶段[12]。人机交互系统利用眼球运动使残障人士能够与工具和技术进行交互[13]。眼电图和红外摄像头为跟踪用户视线、增强辅助技术提供了设备。眼电图还用于诊断和监测眼球震颤、动眼神经麻痹和重症肌无力等疾病[14]。在航空、汽车和人因工程研究中，眼电图被用于评估视觉注意力、努力程度和眼睛疲劳。这些评估进而提升了安全性和人机交互。在虚拟现实（VR）和增强现实（AR）系统中，用户可以通过移动眼睛轻松地与虚拟物体交互，从而创造沉浸式体验[15]。眼电图有助于理解视觉感知、注意机制和认知负荷。对于眼球运动障碍患者，基于眼电图的治疗方案可以改善眼球运动协调性和生活质量[18]。

我们在Google Colab平台上使用Python编程来演示这些信号处理技术的实现方法。此外，本章还提供了使用Google Colab进行Python编码的说明。

#### 6.2 Google Colab 简介

Google Colab® (https://colab.google/) 是一款在线应用程序，允许用户在协作环境中编写、运行和协作处理Python代码。该应用程序基于广受欢迎的Jupyter Notebook用户界面，提供了用于Python编程以及数据分析和机器学习（ML）的各种工具和资源。使用Google Colab，用户无需在本地安装或配置任何东西即可编写和执行Python代码。Google Colab提供了一个虚拟机环境，预装了库和依赖项，包括pandas、NumPy和TensorFlow等知名库，使新手和经验丰富的编码人员都能立即上手[19]。

使用Google Colab的一个主要优势是它与Google云端硬盘（Gdrive）的集成。访问Gdrive上的文件和数据集、将文件导入Colab笔记本以及保存工作成果的过程都非常简单。这使得笔记本共享和无缝协作变得轻而易举。此外，Google Colab提供了强大的硬件资源，如张量处理单元（TPU）、图形处理单元（GPU）和中央处理单元（CPU）。这些资源是免费的，并能显著加快计算密集型操作（如开发机器学习模型）的速度。

Colab笔记本中的Markdown单元格允许用户编写格式化文本、添加图片和交互式组件，使其非常适合编写包含代码、可视化和解释的论文。

##### 6.2.1 如何使用 Google Colab

以下步骤和说明将解释如何使用Google Colab：

(a) 打开 Google Colab：打开你的网页浏览器，访问 https://colab.research.google.com/ 以进入 Google Colab。
(b) 登录：登录你的 Google 账户。如果你没有账户，可以免费创建一个新账户。
(c) 创建新笔记本：登录后，点击‘新建笔记本’以创建一个新的 Colab 笔记本。图 6.5 展示了新笔记本页面的截图。它主要有两种单元格：代码单元格和文本单元格。顾名思义，用户可以在代码单元格中输入 Python 代码，在文本单元格中输入文本。主菜单选项包括：‘文件’、‘编辑’、‘查看’、‘插入’、‘工具’和‘帮助’，其含义与通常一致。‘运行时’选项卡用于控制笔记本的运行时环境，包含‘启动’、‘停止’和‘重启’等命令。此外，用户可以更改运行时类型，其中提供了 CPU、GPU 或 TPU 加速器的选项。
(d) 添加代码单元格：在笔记本中，你会看到一个空的代码单元格，你可以在其中编写和执行 Python 代码。点击‘+ 代码’按钮以添加一个新的代码单元格，如图 6.5 所示。
(e) 编写并执行代码：在代码单元格中，你可以编写你的 Python 代码。要执行代码，可以点击代码单元格旁边的‘播放’按钮，或使用键盘快捷键‘Shift + Enter’。代码将被执行，如果有输出，将显示在单元格下方。下面的代码示例在从用户接收两个数字后，计算它们的和。图 6.6 展示了该示例 Python 代码的输出。

```
# A sample program in python
a=input('Enter first number: ')
b=input('Enter first number: ')
c=int(a)+int(b)
print(a, " + ",b," = ",c)
```

(f) 添加 Markdown 单元格：你可以添加 Markdown 单元格来提供解释、添加标题或包含格式化文本。要添加 Markdown 单元格，点击‘+ 文本’按钮，或从菜单中选择‘插入’并选择‘文本单元格’，如图 6.7 所示。
(g) 保存和加载笔记本：Google Colab 会自动将你的笔记本保存到你的 Gdrive。或者，你可以使用‘文件’选项从本地计算机上传现有的笔记本，或将笔记本下载为 .ipynb 文件。
(h) 访问文件和数据集：Google Colab 提供了对存储在 Gdrive 中的文件和数据集的便捷访问。你可以使用提供的代码片段挂载你的 Gdrive，然后使用文件路径访问文件。图 6.7 中显示的第一个代码单元格用于挂载 Google 对 Gdrive 中数据的访问。执行此代码会提示用户提供有效的 Gmail 身份标识和密码以授予访问权限。
(i) 共享与协作：你可以通过点击‘共享’按钮与他人共享你的 Colab 笔记本。你还可以邀请协作者查看或编辑你的笔记本，他们可以实时进行更改。
(j) 安装和导入库：你可以安装和导入新的库（例如 pydicom），如图 6.8 的第二和第三个单元格所述。
(k) 共享与协作：你可以通过点击‘共享’按钮与他人共享你的 Colab 笔记本。你可以邀请协作者查看或编辑你的笔记本，他们可以实时进行更改。

#### 6.3 用于校正预录制 EOG 信号中基线漂移的算法

本节描述了与 EOG 信号相关的基线漂移校正的 Python 实现。本笔记本中使用的信号可根据请求提供。任何信号处理过程都始于从源文件夹导入数据，该文件夹可能位于个人计算机上的指定位置（例如桌面）。然而，Google Colab 可以访问存储在 Gdrive 中的数据。因此，第一步是将数据存储在 Gdrive 中。所以第一步是将 Gdrive 挂载到 Colab，如第 6.2.1 节所述，然后从源文件夹加载数据。我们在‘我的云端硬盘’文件夹中创建了一个名为‘Sample signals’的文件夹，其中包含我们研究中使用的双通道（左通道，水平眼动；右通道，垂直眼动）EOG 信号。图 6.9 说明了一种基线校正的方法。该方法从从源文件加载双通道预录制的 EOG 信号开始，在使用小波分解去除破坏所提供的 EOG 数据的基线漂移噪声之前，将 EOG 数据分离为水平和垂直方向。算法的每个步骤将在以下章节中用 Python 代码和相关输出进行描述。

##### 6.3.1 步骤 1–3

首先，需要导入内置的‘os’库函数，它提供了一种与操作系统交互的方式。该函数提供了许多用于对文件和目录执行操作、管理环境变量以及其他相关活动的方法和函数。步骤 1–3 的 Python 指令如下，相应的屏幕视图如图 6.10 所示。如前所述，单元格 1 用于将 Gdrive 挂载到 Colab，单元格 2 用于获取当前工作目录的路径，单元格 3 用于通过修改当前目录来查找必要的文件。

- 步骤 1→ 导入所需的依赖项
- 步骤 2→ 在 Colab 中挂载 Google 云端硬盘以获取数据
- 步骤 3→ 获取源文件夹的路径
- 步骤 4→ 从源文件夹加载 EOG 数据
- 步骤 5→ 使用 pandas 将数据转换为数据框
- 步骤 6→ 将数据分离为垂直和水平通道
- 步骤 7→ 可视化数据
- 步骤 8→ 对每个通道的数据进行标准化
- 步骤 9→ 使用周期图进行频谱分析
- 步骤 10→ 使用离散小波变换分解 EOG 信号，直到细节系数的能量达到局部最小值
- 步骤 11→ 通过重构上述层级的近似系数并使用逆 DWT 来获得基线。
- 步骤 12→ 获得具有最小基线漂移的输出信号。

```
from google.colab import drive
drive.mount('/content/drive/')

# To get the path of current directory
import os
path=os.getcwd()
print(path)

# To change the directory where the source folder is located
os.chdir('/content/drive/My Drive/Sample signals/')
path=os.getcwd()
os.listdir()
```

```
# To mount the Gdrive
from google.colab import drive
drive.mount("/content/drive/")

# To get the path of working directory
import os
path = os.getcwd()
print(path)

# To change the directory where the source folder is located
os.chdir("/content/drive/My Drive/Sample signals/")
path = os.getcwd()
os.listdir()
```

##### 6.3.2 步骤 4

在此步骤中，使用 Python 库‘SciPy’从源目录加载数据。SciPy 是一个免费的开源 Python 库，用于技术和科学计算。对于科学和工程中的典型任务，SciPy 包含用于优化、线性代数、积分、插值、特殊函数、快速傅里叶变换、信号和图像处理、常微分方程求解器以及其他相关主题的模块。

```
import scipy.io
# Load the .mat file
data = scipy.io.loadmat("EOG.mat")
# To discard the header and retain EOG data only
EOG_data = data["EOG"]
# To show dimensions of the data
print("Dimension of EOG data:", EOG_data.shape)
# To print a few samples of the loaded data
print(EOG_data)
```

图 6.11 显示了上述代码的屏幕视图。第一个单元格的代码将数据和头信息加载到内存中。第二个单元格中的代码指定了 EOG 数据的维度。加载的数据包含两个通道：左侧代表水平眼动数据，右侧代表垂直眼动数据。要打印加载数据的几个样本，请使用单元格 3 中的代码。

## 使用Python进行信号处理

```python
import scipy.io
# 加载 .mat 文件
data = scipy.io.loadmat('EOG.mat')
# 访问 .mat 文件中的变量
data
```

```
{'__header__': b'MATLAB 5.0 MAT-file, Platform: PCWIN64, Created on: Mon Nov 18 08:38:30 2019',
 '__version__': '1.0',
 '__globals__': [],
 'EOG': array([[ 0.00000000e+00, -2.53125000e+00, -3.39062500e+00, ...,
        -1.76262598e+03, -1.76262305e+03,  0.00000000e+00],
       [ 0.00000000e+00,  1.34619141e+00,  1.07324219e+00, ...,
        1.45675195e+03,  1.45539575e+03,  0.00000000e+00]])}
```

```python
EOG_data=data["EOG"]
print('EOG数据的维度:',EOG_data.shape)
```

```
EOG数据的维度: (2, 312190)
```

```python
print(EOG_data)
```

```
[[ 0.00000000e+00 -2.53125000e+00 -3.39062500e+00 ... -1.76262598e+03
  -1.76262305e+03  0.00000000e+00]
 [ 0.00000000e+00  1.34619141e+00  1.07324219e+00 ...  1.45675195e+03
  1.45539575e+03  0.00000000e+00]]
```

图6.11. 从源目录加载EOG数据及其预处理。

##### 6.3.3 步骤5–6

为简化起见，导入的数据被用于生成一个数据框。根据下面提供的Python代码，这需要导入pandas包。pandas模块是Python编程语言中用于数据组织和分析的知名开源工具。该模块的特点包括：从各种文件格式（CSV、Excel、SQL数据库等）加载和保存数据、处理错误数据、合并和组合数据集、数据清洗和转换、数据选择、过滤、排序、数据汇总、统计计算等。使用给定Python代码的指令1导入pandas，指令2将EOG数据转换为数据框。指令3必须用于为左右通道创建数据框。第6-8行可用于显示加载的EOG信号及其左右通道的大小。

```python
import pandas as pd
EOG_pd=pd.DataFrame(EOG_data)
left =EOG_pd.iloc[0]
right=EOG_pd.iloc[1]
# 了解每个通道的维度
print('EOG数据的维度:', EOG_pd.shape)
print('左通道的维度:', left.shape)
print('右通道的维度:', right.shape)
```

##### 6.3.4 步骤7

此阶段的目标是绘制EOG信号的左右通道。使用给定代码，在单个图中显示左右通道的全部长度（312,190个样本）。此步骤需要导入`matplotlib.pyplot`包。该包包含一个matplotlib子模块，它提供了一个实用且简单的接口，用于创建各种图表和可视化。代码第1行导入matplotlib库。第2行和第3行的命令生成红色和蓝色的EOG信号左右通道。第4行在图上显示网格线。第5行和第6行的操作提供x和y轴标签，第6行的命令返回相应的图例。

```python
import matplotlib.pyplot as plt
plt.plot(left, color='red',label='左通道')
plt.plot(right, color='blue',label='右通道')
plt.grid() # 显示网格线
plt.xlabel('样本')
plt.ylabel('幅值')
plt.legend()
```

图6.12显示了整个预录制EOG的水平和垂直图，x轴为样本，y轴为EOG幅值，总计312,190个EOG样本。图表显示，EOG存在相当大的基线漂移噪声，这在两个图中都很明显。在进一步处理或分析之前，应校正基线漂移。

在绝大多数应用中，EOG的时间数据至关重要。可以使用公式(6.1)，利用样本数（$n = 312\ 190$）和采样率（提供的EOG数据为256样本/秒）来计算时间间隔。此时必须包含提供数值计算的Python库`NumPy`，以便使用下面提供的Python代码计算时间间隔。NumPy提供了广泛的数学运算以及大型多维数组和矩阵，可有效操作这些数组。提供的Python代码的第4行和第5行分别构建了时间序列和图表。EOG信号的总持续时间为1219秒。

$$\text{时间（秒）} = \frac{\text{样本数}}{\text{采样率}} \quad (6.1)$$

```python
import numpy as np
number_of_samples = EOG_pd.shape[1]
sampling_rate = 256
time = np.arange(0, number_of_samples / sampling_rate, 1 / sampling_rate)
print('信号持续时间: ', max(np.round(time)),' 秒')
plt.plot(time[1:10240],left[1:10240], color='red',label='左通道')
plt.plot(time[1:10240],right[1:10240], color='blue',label='右通道')
plt.grid()
plt.xlabel('时间（秒）')
plt.ylabel('幅值')
plt.legend()
```

图6.13显示了最初的40秒EOG片段。在两个EOG通道上都可以看到持续一秒的前向扫视（上升沿）、持续一秒的后向扫视（下降沿）和一次眨眼。如图6.13所示，眨眼在垂直通道上比在水平通道上显示得更清楚，而前向和后向扫视在水平通道上更为明显。

##### 6.3.5 步骤8

数据点的标准化，也称为“Z分数归一化”或“特征缩放”，是一种数据准备方法，用于转换数值数据，使其均值为0，标准差为1。此过程旨在将所有特征或变量带到相似的水平，以便进行公平的比较和分析。Z分数转换提供了几个好处，使数据与尺度无关，并移除原始数据的测量单位，以便对具有不同尺度的变量进行公平的比较和分析。此外，Z分数转换使数据异常值更加明显，有助于数据净化，并有利于依赖正态性假设的统计研究和建模策略。此外，标准化可以提高几种机器学习技术的稳定性和收敛性，从而产生更准确和可靠的模型。然而，并非必须对所有数据应用标准化。是否这样做取决于数据的性质和建模类型。一维变量$x$的Z分数可以使用公式(6.2)获得，其中$\bar{x}$是均值，$\sigma(x)$是$x$的标准差。

$$Z_{score}(x) = \frac{x - \bar{x}}{\sigma(x)} \quad (6.2)$$

可以使用以下Python脚本查找Z分数。第1行导入`scipy.stats`模块，该模块是许多数据分析和统计建模任务的关键工具，因为它提供了广泛的统计函数和概率分布。第3行和第4行分别计算左右通道的Z分数。

```python
from scipy import stats
# 计算z分数
left_z = stats.zscore(left)
right_z = stats.zscore(right)
plt.plot(time[1:10240],left_z[1:10240], color='red',label='左通道')
plt.plot(time[1:10240],right_z[1:10240], color='blue',label='右通道')
plt.grid()
plt.xlabel('时间（秒）')
plt.ylabel('标准化幅值')
plt.legend()
```

图6.14显示了归一化EOG的图表；然而，为了提供全面的概述，显示了前40秒。虽然Z分数标准化不改变数据存储的范围，但它确实改变了数据的尺度和单位，这是一个需要区分的关键点。尽管对幅值添加了Z分数（图6.13），但波形看起来与图表的原始版本相似。

##### 6.3.6 步骤9

信号的功率谱密度（PSD）（图6.15）可以使用周期图来确定，这是一种用于频谱分析和信号处理的技术。PSD提供了一个频谱，显示信号中每个频率贡献了多少功率。从根本上说，公式(6.3)用于获得周期图。

离散信号的功率谱密度（PSD）计算公式如下，其中|FFT(x)|是FFT的绝对值，N是采样点数，SR是采样率[20]。

$$PSD(x) = \frac{|FFT(x)|^2}{N*SR}$$ (6.3)

然而，基础周期图法存在一些缺点，包括波动过大和低频分辨率不足。为解决这些问题，已提出多种改进方法，包括对信号加窗、对多个周期图进行平均，以及采用一种更复杂的频谱估计方法——“韦尔奇法”。与简单周期图相比，该技术能提供更优的PSD估计。韦尔奇法因其能提供更优的频率分辨率、更少的频谱泄漏和更一致的结果，成为许多信号处理应用中的首选方法。

韦尔奇法的主要步骤如下[20]：

- (a) 将原始信号分割成‘n’个重叠的片段。
- (b) 对每个片段应用窗函数。
- (c) 通过对每个加窗片段进行FFT来计算其周期图。
- (d) 对各个周期图进行平均，以减小方差并平滑估计的PSD。

现在评估EOG信号的PSD，以更好地理解EOG频率与信号强度之间的关系。此步骤需要使用SciPy Python库中的scipy.signal模块，该模块用于技术和科学计算。该库提供了广泛的信号处理功能，在许多应用中都非常有益。scipy.signal的主要应用包括信号生成、频谱分析、滤波器设计、卷积、频率响应、小波变换和传统信号处理方法。以下是韦尔奇周期图Python脚本的片段。此阶段必须提供采样频率（第2行）和窗口大小（第3行）。signal.welch函数（第4行）生成一个频率列表及其对应的PSD。通常需要计算每个通道的PSD。

```python
from scipy import signal
sf=256 # Sampling rate
win = 10 * sf # choose the window size

freqs, psd = signal.welch(left_z, sf, nperseg=win)
plt.figure(figsize=(8, 4))
plt.plot(freqs, psd, color='k', lw=2,label='Left channel')
plt.ylim([0, psd.max() * 1.1])

freqs, psd = signal.welch(right_z, sf, nperseg=win)
plt.plot(freqs, psd, color='b', lw=2,label='Right channel')
plt.xlim([0, 10])
plt.ylim([0, psd.max() * 1.1])

plt.xlabel('Frequency (Hz)')
plt.ylabel('Power spectral density (V^2 / Hz)')
plt.title("Welch's periodogram")
plt.grid()
plt.legend()
```

图6.19展示了水平（左通道）和垂直（右通道）EOG的PSD。

##### 6.3.7 步骤10

离散小波变换（DWT）是一种强大的信号处理技术，用于分析信号和图像。DWT使用一组小波函数作为基函数，将信号分解为时频表示[21]。要运行DWT，信号会根据各种小波函数被分解为不同层级的近似系数和细节系数。细节系数捕捉信号的高频或细微细节，而近似系数反映信号的低频成分。小波函数的选择通常基于其特性以及对特定应用的适用性。DWT中使用的小波函数示例包括Haar、Daubechies、Symlet、Coiflet和Biorthogonal系列[22, 23]。还有许多其他小波系列，各有其独特的特点和优势。迭代重复此分解过程可实现对信号的多分辨率分析。与其他信号分解技术（如傅里叶变换）相比，DWT具有多种优势。DWT的主要优势在于其能够有效捕捉信号中的局部特征和瞬态活动[23]。其在时域和频域同时进行局部化的能力允许进行精确分析，而多分辨率分析确保了信号频率内容在不同尺度或细节层级上的全面表示。图6.20说明了使用DWT分解一维信号的过程。输入信号在第1层被分解为近似（A1）和细节（D1）分量。A1在第2层分解为D2和A2，此过程重复直至第4层。最终输出系数为D1、D2、D3、D4和A4[24, 25]。

下面给出了一个对EOG信号执行4层分解的Python脚本。在本工作中，Daubechies 2小波（db2）最适合所使用的EOG信号。小波分解使用PyWavelets（pywt）库进行，该库是小波研究中流行且实用的工具。pywt库提供了处理DWT和连续小波变换的广泛例程，支持信号和图像去噪、特征提取、压缩等任务。图6.16显示了分解得到的五个系数：近似系数A4和细节系数D4、D3、D2、D1。这些系数使用5×1的子图布局绘制，如图6.17所示。

**图6.16.** 使用DWT对一维信号进行四层分解的过程。

## 使用Python进行信号处理

图6.17. 近似系数（A4）和细节系数（D4、D3、D2、D1）的绘图。

```python
import pywt
# Perform four-level decomposition
coeffs = pywt.wavedec(signal, 'db2', level=4)

# Extract the approximation and detail coefficients at each level
A4, D4, D3, D2, D1 = coeffs

# Plot the coefficients (five subplots)
plt.figure(figsize=(12, 6))
plt.subplot(5, 1, 1)
plt.plot(A4)
plt.grid()
plt.title("Approximation at level 4")

plt.subplot(5, 1, 2)
plt.plot(D4)
plt.grid()
plt.title("Detail at level 4")

plt.subplot(5, 1, 3)
plt.plot(D3)
plt.grid()
plt.title("Detail at level 3")

plt.subplot(5, 1, 4)
plt.plot(D2)
plt.grid()
plt.title("Detail at level 2")

plt.subplot(5, 1, 5)
plt.plot(D1)
plt.grid()
plt.title("Detail at level 1")
plt.tight_layout()
plt.show()
```

根据具体应用，采用特定的阈值处理方法来省略部分细节系数。对细节系数应用阈值处理方法的目标是选择性地移除信号的某些成分（如噪声或精细细节），同时保留最相关的信息。如图6.16所示，我们使用DWT反复分解EOG信号，直到细节系数的能量达到局部最小值。为找到局部最小值，我们取三个连续的能量点，如果中间点是三者中最小的，则它代表一个局部最小值。分解过程持续进行，直到达到第一个局部最小值。下面给出的Python代码解释了如何反复分解左通道EOG信号（n = 15）并计算每个层级细节系数的能量。

```python
import pywt
arr=[]
ssds = np.zeros((3))
sig = np.copy(left_z)
iterations = 0
i=1
while (i<15):
    lp, hp = pywt.dwt(sig, "db2")
    #print('Energy at level ',i,np.sum(hp ** 2))
    sig=lp
    i=i+1
    arr.append(np.sum(hp ** 2))
plt.plot(arr,label='Left channel')
plt.xlabel('Levels of decomposition')
plt.ylabel('Energy of the detailed coefficients')
plt.legend()
plt.grid()
```

**图6.18.** 不同分解层级细节系数能量的绘图。

根据图6.18中的能量曲线，左EOG的第一个局部最小值（假设为分解结束的位置）出现在第12层，右EOG出现在第11层。

##### 6.3.8 步骤11和12

如前所述，分解操作必须重复进行，直到满足最小能量要求，从而产生近似系数和精确系数。细节系数能量分布中的局部最小值（可能是能量相对较低或噪声成分较弱的区域）可用于检测基线漂移[12, 13]。通过在此阶段省略细节系数，可以使用对应于最低能量层级的近似系数以及与分解相同上采样次数的逆DWT来确定基线。最后，通过从原始输入中减去估计的基线，我们可以减少或消除预记录EOG中存在的基线漂移噪声。下面提供了计算左通道EOG基线的Python脚本。

```python
# Copy left channel EOG
signal = np.copy(left_z)
# to store three consecutive energy values
pnts = np.zeros((3))
latest_lp = np.copy(signal)
iterations = 0
while True:
    # Repeated single level decomposition
    lp, hp = pywt.dwt(latest_lp, "db2")
```

# 平移并计算细节系数的能量
pnts = np.concatenate(([np.sum(hp ** 2)], pnts[:-1]))
# 检查我们是否处于细节系数能量函数的局部最小值
if pnts[2] > pnts[1] and pnts[1] < pnts[0]:
    break
latest_lp = lp[:] # 保存能量最小时的 lp
iterations += 1
baseline = latest_lp[:]

# 从 lp 迭代重构基线，直至恢复到原始长度
for _ in range(iterations):
    baseline = pywt.idwt(baseline, np.zeros((len(baseline))), "db2")
baseline=baseline[: len(signal)]
# 从原始信号中移除基线
output=signal - baseline

# 绘制结果
plt.subplot(3, 1, 1)
plt.plot(signal, "b-", label="Z-scored version of Original EOG signal with baseline wandering")
plt.legend(loc='upper right')
plt.grid()
plt.figure(figsize=(12,8))
plt.subplot(3, 1, 2)
plt.plot(baseline, "r-", label="Estimated baseline")
plt.legend(loc='upper right')
plt.grid()
plt.figure(figsize=(12,8))
plt.subplot(3, 1, 3)
plt.plot(output, "g-", label="Baseline Corrected EOG signal")
plt.legend(loc='upper right')
plt.grid()
plt.show()
**************************************************

图 6.19(a) 显示了原始（标准化）左通道 EOG，(b) 估计的基线，以及 (c) 基线校正后的左通道 EOG。图 6.20 显示了右通道 EOG 对应的图 (a–c)。

上述结果清楚地证明了所提方法在计算左通道和右通道 EOG 基线方面的有效性。此外，结果表明该算法充分校正了基线漂移。

此外，可以使用受基线漂移影响的单通道 ECG 信号来评估所提算法在校正基线漂移伪影方面的有效性。在进行必要的调整后，该算法应用于预先记录的 ECG 信号（从 ecg_sample1.csv 加载）进行基线校正。与 EOG 信号类似，‘db2’ 小波函数被证明是最佳选择。修改后的 Python 代码如下，其中包含加载 ECG 信号、丢弃其头部行以及绘制加载信号的完整长度和短时长的脚本。代码的其余部分保持不变。ECG 的完整长度和短间隔图分别如图 6.21 和 6.22 所示。

# 使用 Python 进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_186_0.png)

图 6.19. 原始、估计基线和基线校正后的左通道 EOG 图。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_186_1.png)

图 6.20. 原始、估计基线和基线校正后的右通道 EOG 图。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_187_0.png)

图 6.21. 用于实验工作的 ECG 信号（完整长度）。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_187_1.png)

图 6.22. ECG 信号的一个短片段。

```
import matplotlib.pyplot as plt
# Read ecg_sample1.csv file
f = open('ecg_sample1.csv', 'r')
lines = f.readlines()
f.close()

# Discard the first two header lines.
signal = [0]*(len(lines)-2)
for i in range(len(signal)):
    signal[i] = float(lines[i+2].split(',')[1])

# To show the ECG signal for the entire length
plt.figure(figsize=(10,3))
plt.plot(signal)
plt.grid()

# To show a small segment of the ECG signal
plt.figure(figsize=(10,3))
plt.plot(signal[2500:4500])
plt.grid()
```

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_188_0.png)

上述结果明确表明，所提技术能够高效可靠地处理生物电信号（如 EEG 信号）中的基线伪影（如图 6.23 所示）。

#### 6.4 结论

本章全面概述了生物电信号的起源、获取此类信号的方法，以及使用 Python 对预先记录的 EOG 信号进行预处理。此外，本章还探讨了基线漂移校正的算法和技术，并附有详细的 Python 代码和解释。本章首先介绍了生物电信号的基本概念及其在各种生理过程中的重要性。为了解决 EOG 信号中的基线漂移问题，本章引入了小波变换作为信号分析和分解的强大工具。随后，本章深入探讨了使用小波变换在 Python 中实现基线漂移校正的实际操作。它提供了一个分步指南和 Python 代码，说明了加载预先记录的 EOG 数据、执行小波分解、识别基线分量以及重构无基线漂移的 EOG 信号的过程。代码示例和解释清晰地阐明了用于基线漂移校正的算法和技术。

## 参考文献

[1] Najarian K and Splinter R 2012 *Biomedical Signal and Image Processing* (Boca Raton: CRC Press) 2nd edn

[2] Sörnmo L and Laguna P 2005 *Bioelectrical Signal Processing in Cardiac and Neurological Applications* (Amsterdam: Elsevier Academic)

[3] Rahman K M and Nasor M 2015 2015 *Int. Conf. Inf. Commun. Technol. Res. (ICTRC) Multipurpose low-cost bio-daq system for real time biomedical applications* (Piscataway, NJ) (IEEE) 286–9

[4] Roncagliolo P, Arredondo L and González A 2007 Biomedical signal acquisition, processing, and transmission using smartphone *J. Phys. Conf. Ser.* **90** 012028

[5] Huigen E, Peper A and Grimbergen C A 2002 Investigation into the origin of the noise of surface electrodes *Med. Biol. Eng. Comput.* **40** 332–8

[6] 1998 *The Measurement, Instrumentation, and Sensors Handbook* ed J G Webster (Boca Raton: CRC Press)

[7] 2011 *Advanced Methods of Biomedical Signal Process.* ed S Cerutti and C Marchesi (Hoboken: Wiley-IEEE Press)

[8] Reilly R B and Lee T C 2010 II.3. Electrograms (ECG, EEG, EMG, EOG) *Stud. Health Technol. Inform.* **152** 90–108

[9] Islam M K, Rastegarnia A and Sanei S 2021 Signal artifacts and techniques for artifacts and noise removal ed M A R Ahad and M U Ahmed *Signal Processing Techniques for Computational Health Informatics. Intelligent Systems Reference Library* **Vol 192** (Cham: Springer)

[10] Bulling A, Ward J A, Gellersen H and Tröster G 2011 Eye movement analysis for activity recognition using electrooculography *IEEE Trans. Pattern Anal. Mach. Intell.* **33** 741–53

[11] Krill A E 1970 The electroretinogram and electro-oculogram: clinical applications *Invest. Ophthalmol* **9** 600–17

[12] Brown M, Marmor M, Vaegan, Zrenner E, Brigell M, Bach M and ISCEV 2006 ISCEV standard for clinical electro-oculography EOG 2006 *Doc. Ophthalmol.* **113** 205–12

[13] Gopal I S and Haddad G G 1981 Automatic detection of eye movements in REM sleep using the electrooculogram *Am. J. Physiol.* **241** R217–21

[14] Belkhiri C, Boudir A, Hurter C and Peysakhovich V 2022 EOG-based human–computer interface: 2000–2020 review *Sensors (Basel)* **22** 4914

[15] Barbara N, Camilleri T A and Camilleri K P 2019 EOG-based eye movement detection and gaze estimation for an asynchronous virtual keyboard *Biomed. Signal Process. Control* **47** 159–67

[16] Zao J K *et al* 2016 Augmenting VR/AR applications with EEG/EOG monitoring and oculo-vestibular recoupling ed D Schmorrow and C Fidopiastis *Foundations of Augmented Cognition: Neuroergonomics and Operational Neuroscience. AC 2016. Lecture Notes in Computer Science* **Vol 9743** (Cham: Springer)

[17] Němcová A, Janoušek O, Vítek M and Provazník I 2017 Testing of features for fatigue detection in EOG *Biomed Mater Eng* **28** 379–92

[18] Dibble J M and Teters C K 2004 Monitoring eye movement with a computer based electro-oculogram (EOG) *Biomed. Sci. Instrum.* **40** 463–8

[19] Bisong E 2019 Google Colaboratory *Building Machine Learning and Deep Learning Models on Google Cloud Platform: A Comprehensive Guide for Beginners* (Berkeley: Apress) 59–64

[20] Solomon O M 1991 *PSD computations using Welch's method [Power Spectral Density (PSD)]* US Dep. Energy Off. Sci. Tech. Inf.

[21] Daubechies I 2004 *An Introduction to Wavelet Analysis* (Berlin: Springer)

## 使用Python进行信号处理

[22] Mallat S 1999 *小波：理论、算法与应用* 第1版 (纽约：学术出版社)
[23] Rioul O and Vetterli M 1991 小波与信号处理 *IEEE信号处理杂志* **8** 14–38
[24] Gandhi T, Panigrahi B K and Anand S 2011 用于EEG信号分类的小波族比较研究 *神经计算* **74** 3051–7
[25] Zhang D 2006 2005 *IEEE工程与医学生物学第27届年会* 用于ECG基线漂移校正和噪声降低的小波方法 (皮斯卡塔韦) (IEEE) 1212–5

## 使用Python进行信号处理
一种实践方法
Irshad Ahmad Ansari 和 Varun Bajaj

## 第7章

### 使用Python中的TensorFlow和Keras库，通过人工神经网络进行高效纳米尺度器件建模

Abhishek Kumar Singh, Rohini Palanisamy 和 Aakash Kumar Jain

本章介绍了开发人工神经网络（ANNs）用于多栅场效应晶体管（MuGFETs）高效建模框架的潜在方法。这些ANNs是使用基于Python的深度学习框架TensorFlow和Keras库开发的，允许进行超参数调优、高效训练、实现以及轻松集成到现有工作流程中。ANNs的性能通过与技术计算机辅助设计（TCAD）仿真的测试数据进行评估和比较，展示了在预测MuGFET器件电学特性方面显著的准确度水平。结果表明，由基于TensorFlow的框架创建的ANNs在MuGFETs的快速准确建模方面具有潜力。此外，还讨论了用于提高性能和减少资源消耗的优化技术。超大规模集成产业所需的基于ANN的器件模型具有快速、准确的特点，并有望通过开创性的进步实现一种新的紧凑建模范式。

#### 7.1 引言

##### 7.1.1 动机与背景

半导体行业正见证着新兴纳米尺度器件复杂性的前所未有的增长，领先的制造商预测，制造先进的亚7纳米节点将需要超过三十多种不同类型的材料。例如，亚10纳米FinFET节点已经由超过二十多种不同的材料组成，而有机材料的引入使情况变得更加复杂。这对建模这些材料的电学行为构成了重大挑战，而这些行为必须使用并发的SPICE模型进行建模。来自众多供应商的多个SPICE仿真器和模型的存在，需要半导体公司、研发机构和电子设计自动化供应商之间进行大量协作。开发和标准化新的SPICE模型以促进这一过程，需要在晶圆厂运行极其昂贵的测试晶圆，在基础知识产权（IP）的开发和表征上花费大量时间和资金，并在执行重复性任务时生成和维护海量数据。因此，迫切需要更有效的方法来建模这些复杂的纳米尺度器件，以降低其开发和表征所需的成本和时间。

##### 7.1.2 问题陈述与目标

复杂纳米尺度器件的开发和表征在生成和维护其建模所需数据方面，在成本和时间上都带来了重大挑战。使用来自众多供应商的紧凑模型和仿真器的传统解决方案需要大量协作，并且通常耗时很长。因此，迫切需要更有效的方法来建模这些器件。

基于人工智能（AI）的器件建模解决方案，使用ANNs，已被证明在处理纳米尺度器件的复杂行为方面是有效的。这些模型旨在从大型数据集中学习模式和关系，并做出准确的预测。神经网络尤其擅长捕捉非线性行为，这对于建模复杂的纳米尺度器件非常重要。与使用SPICE模型和仿真器的传统解决方案相比，基于AI的器件建模解决方案提供了一种更高效、更准确的方法。它们可以降低开发和表征纳米尺度器件的成本和上市时间，同时仍保持准确性和性能。

#### 7.2 简要文献综述

##### 7.2.1 MuGFETs及其特性

由于其改进的静电控制和减少的短沟道效应，MuGFETs是亚10纳米技术节点上传统平面FET的一种有前景且经过验证的替代方案[1]。MuGFETs具有围绕沟道区域的多个栅电极，允许更好的栅极控制和更短的沟道长度。MuGFETs的一些例子包括全包围栅（GAA）FET、FinFET和纳米线FET。大量研究已经证明了MuGFETs相对于传统平面FET的优越性能，包括改进的亚阈值摆幅、更高的驱动电流和更低的漏电流[2]。

本章主要关注GAA金属氧化物半导体场效应晶体管（MOSFET）器件的转移特性（$I_d-V_{gs}$）和输出特性（$I_d-V_{ds}$），因为它们提供了对器件直流行为和性能的全面理解。转移特性提供了关于FET阈值电压、亚阈值摆幅、漏电流和跨导等参数的见解。这些参数对于设计和优化用于低功耗和高性能技术的FET电路非常重要。输出特性提供了关于器件输出电阻（rₒ）、饱和电压（V_Dsat）、沟道长度调制、速度饱和和击穿电压的信息。这些特性对于理解器件的关键工作极限以及设计满足所需性能规格的FET电路至关重要。

##### 7.2.2 ANNs及其在紧凑建模中的应用

ANNs因其捕捉复杂和非线性器件行为的能力，在紧凑建模领域受到了广泛关注。与传统紧凑模型相比，ANNs具有几个优势，包括更高的准确性、更少的计算时间以及对广泛工作条件进行建模的能力[3–7]。ANNs已成功应用于建模各种半导体器件，如MOSFET、双极结型晶体管（BJT）和二极管等。这些模型已被证明能够准确捕捉器件在各种工作条件下的行为，使得ANNs成为现代半导体器件设计和优化的有前景的工具。

总而言之，基于ANN的模型在以下方面优于其他方法：

- 可扩展性：深度神经网络（DNNs）可以轻松扩展以达到所需的准确度和精度水平，而不会随着变量数量的增加而使解空间复杂度呈指数级增长。
- 泛化能力：查找表（LUTs）[8]和物理启发神经网络（Pi-NNs）[9]由于分别相当定制化和物理启发式的修改，无法进行泛化。与它们不同，广泛的学习算法赋予DNN良好的泛化灵活性。
- 平滑性：为了实现理想的模型，它必须具备无限可微性。基于LUT的模型无法在某个极限之外实现可微，因为包含用于曲线拟合的高阶多项式将指数级增加计算复杂度[8]。

##### 7.2.3 之前使用ANNs建模MuGFETs的工作

随着新兴半导体器件的快速发展，为了实现器件-电路协同设计，紧凑模型至关重要且不可或缺[10]。大多数紧凑模型是器件物理驱动的，因此这些基于物理的器件级交互不仅难以理解，而且计算成本高昂[3]。这为创建纯粹基于物理的紧凑模型（如Berkeley短沟道IGFET模型（BSIM）或基于表面电势的模型[4, 5]）设置了障碍。此外，也提出了基于LUT的方法作为传统紧凑建模的替代方案，但它们存在仿真时间较长以及在需要精度的大规模电路中存在其他收敛问题。而且，它们有点僵化，因为它们缺乏可用于改变输出特性的调节器[7]。对于射频（RF）器件应用，ANNs在半导体器件建模领域，人工神经网络（ANN）作为紧凑模型有着**详实的应用历史**[11]。随着机器学习（ML）应用的兴起，以及支持并行训练的硬件和流行软件包的普及，使用ANN对先进FET节点进行紧凑建模已变得**行之有效**。在一些近期研究中，也提出了基于长短期记忆（LSTM）的方法[12]，但后来被证明**计算成本过高**[13]。

在其中一种探索的方法中，进行了一项全面评估，以检验基于ANN的紧凑建模方法在先进FET建模中的有效性[8]。评估聚焦于几个关键方面，包括模型拟合能力（精度）、模型生成（ANN训练）时间、SPICE仿真时间、模型重定向以及变异性建模的可行性。通过引入基于ANN紧凑建模方法的关键要素，在**高模型精度**、**快速ANN训练时间**和**高效SPICE仿真时间**方面取得了显著成就。ANN被用作FET的紧凑模型，其输入层神经元代表施加于FET端子的电压偏置以及诸如$L$、$W$和$T$等实例参数。虽然隐藏层数量可以调整，但它是通过超参数调优确定的。ANN权重以双精度浮点格式表示，ANN的输出变量通过转换函数转换为端子电流（$I$）或端子电荷（$Q$）。对于涉及RF失真仿真的应用，确保$I-V$模型在$V_{\text{ds}} = 0$ V时通过Gummel对称性测试，以保持精度[14]。

另一项研究引入了一种通用的、统一的、工艺感知的基于ML的紧凑模型，针对阻变随机存取存储器（RRAM）及具有迟滞特性的类似器件[15]。此处，部署了一个LSTM模型来精确拟合RRAM的$I-V$特性。由于其独特的记忆能力，LSTM有效地捕捉了RRAM的低阻态和高阻态。模型的训练数据来自采用TaN/HfO$_2$/Pt/Ti/SiO$_2$/Si结构的制备RRAM样品。值得注意的是，所得拟合误差非常低，对于正弦波输入电压为0.0096 mA，对于随机游走电压序列为0.0148 mA。为了展示模型的工艺感知能力，使用了一个覆盖300$^\circ$C–500$^\circ$C温度范围的后氧化退火数据集，其均方根误差（RMSE）小得令人印象深刻，仅为0.0028。

#### 7.3 方法论

##### 7.3.1 所提方法概述

1.  本研究选择的器件是基于[16]规格的GAA MOSFET器件。额外的器件参数，如掺杂分布和功函数，取自BSIM手册[BSIM-CMG 111.0.0 (09/12/2019)] [17]（图7.1）。
2.  使用Synopsys Sentaurus结构编辑器，根据规格构建器件。
3.  为生成训练数据，对器件模型在一系列电压值（$V_{\text{ds}}$和$V_{\text{gs}}$）下进行仿真，其中一个偏置保持恒定，另一个进行扫描。
4.  生成的数据存储在*PLT*文件中，从中提取$I_{\text{ds}}$、$V_{\text{ds}}$和$V_{\text{gs}}$值，并以*CSV*格式存储。这可以通过编写shell或Python脚本完成，也可以通过在Synopsys Sentaurus Visual中绘制和导出曲线手动完成。
5.  然后对提取的数据进行预处理：将其排列成元组格式（$V_{\text{gs}}$，$V_{\text{ds}}$，$I_{\text{ds}}$），存储在numpy ndarray或pandas DataFrame中，进行打乱、缩放，并划分为测试集-训练集-验证集，最后转换为NPZ格式以使其与TensorFlow兼容。
6.  使用Keras tuner包中的超带优化算法来确定神经网络设计的最优超参数（神经元数量、层数、学习率、激活函数等）。由于其显著的加速效果，这比贝叶斯优化更受青睐。
7.  确定超参数后，配置DNN模型并在预处理后的训练数据上进行训练。训练时间取决于数据集大小、神经网络复杂性和硬件。
8.  通过确定MSE（均方误差）和回归系数来评估训练模型的有效性能。从TCAD生成新数据，并通过比较预测的和实际的漏极电流值来验证模型。

##### 7.3.2 实现细节

###### 7.3.2.1 数据集准备

为创建数据集，使用Synopsys Sentaurus结构编辑器构建器件结构，如图7.2所示。结构设计完成后，确定掺杂分布、材料特性、迁移率和有效质量等细节，并生成网格。传输模型和量子力学模型包含在*.cmd*文件中，用于数值仿真求解器。然后使用Synopsys Sentaurus Device的‘sdevice’命令对器件结构进行仿真，并分别对漏极和栅极偏置在0–0.65 V范围内以5 mV步长进行扫描。这为两次扫描总共生成了130个*PLT*文件。使用Synopsys Sentaurus Visual获得输出数据的可视化表示，如下图7.3(a)和(b)所示。

有两种数据提取方法：第一种是使用脚本从*PLT*文件中提取值，第二种是加载所有*PLT*文件，然后将它们合并到一个*CSV*文件中。在此场景中，采用第二种方法提取数据，结果数据如图7.4所示。

然而，需要进行预处理才能使其在工作流中可用。从Synopsys Sentaurus Visual生成的数据集结构不适合用作DNN模型的输入。因此，需要一个预处理步骤将数据集转换为适合输入DNN模型的结构。

在下面的代码片段中，使用pandas库将原始数据作为DataFrame导入。

```python
#Import Pandas and tcad data from SVisual
import pandas as pd
raw_df_svisual = pd.read_csv('gaafet_idvd_all.csv')
```

以下代码生成$V_{gs}$值，将所有数据结构化到一个DataFrame中，重命名其列，进行处理，并返回一个新的DataFrame，其中包含原始数据中每个测量数据点的$V_{gs}(V)$、$V_{ds}(V)$和$I_{ds}(A)$数据。

```python
vgs = 0
newdf = pd.DataFrame()
for i in range(int(raw_df_svisual.shape[1]/2)):
    tempdf = raw_df_svisual.iloc[:,[2*i,2*i+1]].copy()
    #Renaming the columns
    tempdf.rename(columns = {list(raw_df_svisual)[2*i]:'vds(V)', list(raw_df_svisual)[2*i+1]:'ids(A)'}, inplace = True)
    #Adding Vgs column
    vgs = vgs+0.005 #Incrementing vgs by 0.005 in each step
    tempdf['vgs(V)'] = vgs
    #Adding to overall dataframe
    newdf = newdf.append(tempdf, ignore_index = True)
```

预处理后，数据集如图7.5所示。

此外，保存一份*CSV*格式的副本为`dataset_stcad.csv`，以供后续阶段使用。

##### 7.3.3 用于优化性能的超参数调优

现在，我们讨论对数据集执行的初步操作：打乱和缩放。

-   打乱确保模型不会学习数据的顺序，并防止模型对数据序列过拟合。其次，进行缩放以确保数据的所有特征处于相似的尺度。
-   缩放用于归一化数据，并将所有特征置于相同的尺度上。这很重要，因为数据集中的非典型特征可能具有不同的范围、单位和分布，这可能导致神经网络训练困难。缩放还可以提高神经网络的收敛速度和性能。

以下代码片段执行相同的操作。为此，*preprocessing.scale*方法旨在缩放和预处理输入数据，并且由于数据通过缩放进行了转换，原始数据集的方差和均值被保留下来，以便在测试过程中分析真实世界数据时使用。最后，使用*numpy*打乱索引，本质上创建了一个代表数据集行的新随机顺序的打乱索引数组。然后使用打乱的索引来打乱输入和目标数据集。

```python
unscaled_dataset = pd.read_csv('dataset_stcad.csv',delimiter=',')
#Saving the data as inputs containing vgs and vds and targets containing ids
unscaled_inputs = unscaled_dataset[['vgs (V)', 'vds (V)']].values
unscaled_targets = unscaled_dataset[['ids (A)']].values
##Scaling or standardizing the inputs for better accuracy
scaled_inputs = preprocessing.scale(unscaled_inputs)
scaled_targets = preprocessing.scale(unscaled_targets)
#scaled_targets = unscaled_targets
#Extracting mean and std deviation for UNSCALING the output later
vgs_mean, vds_mean = unscaled_inputs.mean(axis=0)
vgs_stddev, vds_stddev = unscaled_inputs.std(axis=0)
ids_mean = unscaled_targets.mean(axis=0)
ids_stddev = unscaled_targets.mean(axis=0)
#Shuffling the inputs and targets
#Make changes for SCALED and UNSCALED datasets
shuffled_indexes = np.arange(unscaled_inputs.shape[0])
np.random.shuffle(shuffled_indexes)

scaled_inputs = scaled_inputs[shuffled_indexes]
scaled_targets = scaled_targets[shuffled_indexes]
```

print(train_samples_count, test_samples_count, validate_samples_count)

21112 2639 2639

图 7.6. DNN 的数据划分。

通常，将数据集划分为三个集合——训练集、测试集和验证集——是深度学习模型开发中的一个必要步骤，标准的 8:1:1 比例被普遍采用。使用此比例可确保训练集中有足够的样本供模型学习，同时验证集和测试集中也有足够的样本用于准确评估模型性能。现在，数据集按 8:1:1 的比例分配到训练集、测试集和验证集中：

```python
NUM_DATAPOINTS = 203*130
train_samples_count = int(0.8*NUM_DATAPOINTS)
test_samples_count = int(0.1*NUM_DATAPOINTS)
validate_samples_count = int(0.1*NUM_DATAPOINTS)

train_inputs = scaled_inputs[:train_samples_count]
train_targets = scaled_targets[:train_samples_count]

validation_inputs = scaled_inputs[train_samples_count:train_samples_count+validate_samples_count]
validation_targets = scaled_targets[train_samples_count:train_samples_count+validate_samples_count]

test_inputs = scaled_inputs[train_samples_count+validate_samples_count:]
test_targets = scaled_targets[train_samples_count+validate_samples_count:]
```

遵循上述流程，创建了一个分布式数据集，其外观如图 7.6 所示。该数据集总共包含 26,390 个数据点，其中 21,112 个数据点被分配用于训练，而 2,639 个数据点分别用于测试和验证。

现在，使用 *NPZ* 文件格式（这是在 TensorFlow 中存储和处理大型数据集的实用选择），为超参数调优创建了一个副本。因此，使用 *numpy* 的 *savez* 方法将数组保存为压缩的 NPZ 文件格式。

```python
np.savez('gaafet_dataset_train', inputs=train_inputs, targets=train_targets)
np.savez('gaafet_dataset_validation', inputs=validation_inputs, targets=validation_targets)
np.savez('gaafet_dataset_test', inputs = test_inputs, targets=test_targets)
```

在本研究中，Keras 调优器被建模并作为单独的程序运行，以实现更灵活的流程控制。但它也可以集成到主程序中。在进一步操作之前，需要安装用于超参数调优的必要软件包。

```python
!pip install -q -U keras-tuner
import keras_tuner as kt
```

需要一个函数来使用 Keras Tuner 包为该任务创建和优化 DNN。调整超参数以发现最有效的值组合，从而最大化模型在指定任务上的性能。

`model_builder` 函数接受一个超参数对象作为输入，并返回一个编译好的神经网络模型。输入层被转换为扁平结构，隐藏层的数量以及每层的单元数可以使用 `hp.Int` 函数进行微调。每个隐藏层的激活函数可以使用 `hp.Choice` 函数配置为 `relu` 或 `elu`。输出层由一个单独的神经元组成。优化器的学习率也使用 `hp.Choice` 函数进行调优。编译后的模型使用 Adam（自适应矩估计）优化器、均方误差损失函数和均方根误差指标。

Adam 优化器是随机梯度下降（SGD）优化算法的增强版本，专门设计用于提高收敛速度并增强模型在训练过程中的准确性。该优化器广泛应用于深度学习模型，特别是涉及大型数据集和复杂架构的模型。它本质上由两个主要组成部分构成：梯度的移动平均和梯度平方的移动平均。它结合这些移动平均来计算自适应学习率，并以迭代方式更新模型参数。

自适应学习率是通过将梯度的移动平均除以平方梯度的移动平均的平方根来推导的。这通过考虑该权重的梯度历史，有效地调整了网络中每个权重的学习率。这有助于克服传统 SGD 算法的缺点，即学习率在整个训练过程中保持不变。

使用的损失函数是 MSE，它计算网络输出层中实际值与预测值之间的平均平方差。该函数量化了预测值与实际值之间的差异，作为模型在给定任务上性能的度量。最后，指标列表包含 RMSE 作为评估指标，它是 MSE 的平方根。它提供了预测值与实际值之间平均偏差的估计。通过使用此指标，可以在训练过程中监控模型的性能和准确性。

```python
def model_builder(hp):
    comp_model = keras.Sequential()
    #Adding the input layer
    comp_model.add(keras.layers.Flatten(input_shape=(2,)))

    for i in range(hp.Int("num_layers", 1, 5)):
        comp_model.add(
            keras.layers.Dense(
                # Tune number of units separately.
                units=hp.Int(f"units_{i}", min_value=32, max_value=512, step=32),
                activation=hp.Choice("activation", ["relu", "elu"]),
            )
        )
    #Add the output layer
    comp_model.add(keras.layers.Dense(1))

    # Tuning the learning rate for the optimizer
    # Choosing an optimal value from 0.0001, 0.001, or 0.01
    hp_learning_rate = hp.Choice('learning_rate', values=[1e-4, 1e-3, 1e-2])

    comp_model.compile(optimizer=keras.optimizers.Adam(learning_rate=hp_learning_rate),
                      loss=tf.keras.losses.MeanSquaredError(),
                      metrics=[tf.keras.metrics.RootMeanSquaredError()])

    return comp_model
```

在以下代码中，使用来自 *keras_tuner* 的 *hyperband* 方法来优化基于 Keras 的模型架构的超参数，以提升性能。此外，*optimizer* 参数指定调优器将最小化验证集损失函数的值。*max_epochs* 参数决定了调优器将训练模型的轮数。*factor* 参数用于缩放后续轮次以及每个超参数配置带的资源分配。

```python
#Setting up the tuner now
tuner = kt.Hyperband(model_builder,
                     objective='val_loss',
                     max_epochs=20,
                     factor=3,
                     directory='my_dir',
                     project_name='dnn_for_device_modeling')
stop_early = tf.keras.callbacks.EarlyStopping(monitor='val_loss', patience=5)
```

在众多可用的优化器中，使用了超参数优化（hyperband），原因在于这种超参数优化算法优于传统方法，如网格搜索、随机搜索和贝叶斯优化。这是因为它能够通过一个称为“连续减半”的过程有效地探索超参数空间，该过程会丢弃表现不佳的模型，并将计算资源优先分配给有潜力的模型。它也更节省内存且更有效，能够快速准确地找到超参数的最佳组合。其直观的设计使其易于应用于复杂的 DNN 架构，使其成为深度学习应用中超参数调优的理想选择。

在以下代码片段中，调用 `search` 方法来探索超参数空间。根据模型构建器中设置的约束，此步骤可能需要较长时间。

```python
tuner.search(train_inputs, train_targets, epochs=50, validation_split=0.2, callbacks=[stop_early])
```

```python
# Getting the optimal hyperparameters now
best_hps=tuner.get_best_hyperparameters(num_trials=1)[0]
```

要显示超参数优化过程的结果，请执行以下操作：

```python
print(f"""
The hyperparameter search is complete.
Optimal number of layers is {best_hps.get('num_layers')}.
The optimal number of units in the first densely-connected layer is {best_hps.get('units_1')}.
The optimal number of units in the second densely-connected layer is {best_hps.get('units_2')}.
The optimal number of units in the third densely-connected layer is {best_hps.get('units_3')}.

The optimal learning rate for the optimizer is {best_hps.get('learning_rate')}.

The optimal activation function is {best_hps.get('activation')}.
""")
```

这将输出以下结果（图 7.7）。

##### 7.3.4 DNN 建模与训练

在本节中，使用从优化步骤获得的超参数来定义模型。在此上下文中，变量 *input_size* 和 *output_size* 分别代表神经网络中输入和输出神经元的数量，这由特征数量和期望的输出维度决定。有三个隐藏层负责从输入数据中提取相关特征。每个隐藏层包含一个修正线性单元（ReLU）激活函数。ReLU 是一种简单、计算高效且非线性的该函数通过将负输入值替换为零而保持正值不变，从而赋予网络建模数据中复杂非线性关系的能力。所有这些层组合起来形成一个顺序模型。Adam优化器的学习率设置为0.001。该优化器负责在训练过程中最小化损失函数并更新神经网络中的权重。此外，使用了`EarlyStopping`回调函数，如果在五个周期内验证损失没有预定的改善，则停止训练过程。这用于防止对训练数据过拟合并减少训练时间。训练使用`fit`方法完成，`verbose = 1`提供训练进度的信息。训练好的模型和历史变量被存储以供后续使用。

```python
inputs_size = 2
output_size = 1
hidden_layer_1_size = 20
hidden_layer_2_size = 24
hidden_layer_3_size = 48
comp_model = tf.keras.Sequential([
    tf.keras.layers.Input(inputs_size),
    tf.keras.layers.Dense(hidden_layer_1_size, activation='relu'),
    tf.keras.layers.Dense(hidden_layer_2_size, activation='relu'),
    tf.keras.layers.Dense(hidden_layer_3_size, activation='relu'),
    tf.keras.layers.Dense(output_size)
])

#Optimizer
opt = tf.keras.optimizers.Adam(learning_rate=0.001)
comp_model.compile(optimizer=opt, loss='mean_squared_error')

early_stopping = tf.keras.callbacks.EarlyStopping(monitor='val_loss', patience=5, verbose=1, mode='min', restore_best_weights=True)

batch_size = 50
max_epochs = 100

history = comp_model.fit(train_inputs,
    train_targets,
    batch_size = batch_size,
    epochs = max_epochs,
    validation_data=(validation_inputs, validation_targets),
    callbacks=[early_stopping],
    verbose = 1)
```

#### 7.4 结果与分析

##### 7.4.1 模型评估与TCAD仿真对比

之后，创建了一个函数来绘制所得模型在增量周期内的训练和验证损失，如下所示：

```python
def plot_loss(history):
    plt.plot(history.history['loss'], label='Training loss')
    plt.plot(history.history['val_loss'], label='Validation loss')

    plt.xlabel('Epoch')
    plt.ylabel('Error')
    plt.legend()
    plt.grid(True)
plot_loss(history)
```

这产生了以下结果（图7.8和图7.9）。
均方根误差（RMSE）为2.3763 × 10⁻⁵，回归系数计算约为0.999 9762，非常接近1。回归系数用于量化两个或多个变量之间的关系，即线性回归中的实际值和预测值。需要注意的是，I<sub>ds</sub>(目标)值是归一化的。为了反归一化，预测值必须乘以训练数据I<sub>ds</sub>的标准差，并加上I<sub>ds</sub>的均值。此归一化过程遵循Sklearn库的预处理方法。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_204_0.png)

**图7.8.** DNN模型的损失曲线。

```
[ ] print(model.evaluate(test_inputs, test_targets))

83/83 [==============================] - 0s 2ms/step - loss: 5.6470e-10
5.647037282230372e-10
```

**图7.9.** 模型均方误差（MSE）。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_205_0.png)

此外，图7.10展示了DNN模型在测试数据集上的性能。

为了验证DNN模型，针对预定值运行了TCAD仿真并提取了数据。对于相同的电压偏置，从DNN模型中获取预测值并进行反归一化。以下是不同输入电压偏置下$I_{\text{ds}}-V_{\text{ds}}$曲线（图7.11）和$I_{\text{ds}}-V_{\text{gs}}$曲线（图7.12）的结果。

三层DNN能够以合理的精度预测所选器件的输出特性和传输特性。基于所得结果，可以得出以下观察：

- DNN模型可以在明显较短的时间内（7毫秒）预测大量电压偏置（约200个）下的$I_{\text{ds}}$。这表明基于ANN的模型具有高度响应性，并有潜力提高真实SPICE仿真的运行时间。
- 紧凑模型的开发可以在数小时内完成，而不是数周，从而显著缩短周转时间，这是工业设计中最关键的因素之一。
- 本研究中用于MuGFETs的ANN架构可以应用于大量类似器件，展示了模型的泛化能力。

# 使用Python进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_206_0.png)

图7.11. 12纳米栅长和5纳米半径下的输出特性（$I_{ds}$ vs $V_{ds}$）。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_206_1.png)

图7.12. 传输特性（$I_{ds}$ vs $V_{gs}$）曲线。

##### 7.4.2 所提方法的潜力与局限性

上述项目的潜力是巨大的。应用DNN预测器件的$I-V$特性有几个优势。开发的紧凑模型可以与电路仿真工具集成，然后用于电路优化。这可以使设计者快速探索不同的电路拓扑结构并找到最优设计参数，从而在更短的时间内实现性能更好的电路。

该紧凑模型也可以作为更大系统级仿真中的构建模块，其中多个器件和电路相互连接。这可以实现复杂系统（如集成电路）的仿真，从而做出更好的设计决策和更高效的系统。深度神经网络的快速预测时间可用于器件特性的实时监控。这可以实现器件性能的持续监控，从而早期检测故障和潜在失效。

然而，基于ANN的框架也有一些局限性。主要局限性之一是DNN的预测精度严重依赖于输入数据的质量。此外，训练DNN需要大量的数据，这对于某些应用可能难以获得。另一个局限性是DNN模型的好坏取决于其训练数据。因此，如果所研究的器件具有异常行为，DNN可能无法检测到。最后，结果的解释可能很困难，因为DNN被认为是黑盒模型，输入和输出之间的关系并不总是清晰的。因此，很难从模型中提取见解来改进所研究的器件。

#### 7.5 结论

节点尺寸的持续缩小将不可避免地导致ANN成为最优的紧凑模型。此类模型将促进设计师和代工厂之间双向信息的顺畅流动，进一步加强设计/技术协同优化。此外，还有几个可操作的范围，包括提取权重和偏置以使用行为Verilog-A模型进行电路仿真。几何尺寸如沟道宽度（$W$）、沟道长度（$L$）、厚度（$T$）等也可以进行扫描，进一步扩展DNN模型的泛化能力。DNN模型还可以感知工艺、电压和温度变化以及失配，这有助于预测蒙特卡洛分析产生的变化，节省宝贵时间。

人工智能在器件建模中的重要性怎么强调都不为过。它提供准确高效预测的能力，加上其可扩展性和泛化潜力，使其成为推动技术进步和创新的宝贵工具。随着该领域的不断发展，基于AI的解决方案无疑将在应对未来挑战中发挥关键作用。

## 参考文献

[1] Soliman S A et al 2011 Multi-gate MOSFETs: a review *IEEE Trans. Electron Devices* **58** 20–38
[2] Appenzeller J 2010 Device physics of nanowire devices for logic and memory applications *Proc. IEEE* **98** 2201–15
[3] Hutchins J, Alam S, Zeumault A, Beckmann K, Cady N, Rose G S and Aziz A 2022 A generalized workflow for creating machine learning-powered compact models for multi-state devices *IEEE Access* **10** 513–51
[4] Xu J and Root D E 2015 Advances in artificial neural network models of active devices *2015 IEEE MTT-S Int. Conf. on Numerical Electromagnetic and Multiphysics Modeling and Optimization (NEMO)* pp 1–3
[5] Mehta K and Wong H Y 2020 Prediction of FinFET current-voltage and capacitance-voltage curves using machine learning with autoencoder *IEEE Electron Device Lett.* **42** 136–9
[6] Zhang L and Chan M 2017 Artificial neural network design for compact modeling of generic transistors *J. Comput. Electron.* **16** 825–32
[7] Wang J, Xu N, Choi W, Lee K-H and Park Y 2015 A generic approach for capturing process variations in lookup-table-based FET models *2015 Int. Conf. on Simulation of Semiconductor Processes and Devices (SISPAD) (Washington, DC)* pp 309–12
[8] Wang J, Kim Y-H, Ryu J, Jeong C, Choi W and Kim D 2021 Artificial neural network-based compact modeling methodology for advanced transistors *IEEE Trans. Electron Devices* **68** 1318–25
[9] Gildenblat G, Li X, Wu W, Wang H, Jha A and Van Langevelde R et al 2006 PSP: An advanced surface-potential-based MOSFET model for circuit simulation *IEEE Trans. Electron Devices* **53** 1979–93
[10] Root D E 2012 Future device modeling trends *IEEE Microwave Mag.* **13** 45–59
[11] Li M, Irsoy O, Cardie C and Xing H G 2016 Physics-inspired neural networks for efficient device compact modeling *IEEE J. Explor. Solid-State Comput. Devices Circuits* **2** 44–9
[12] Lin A S, Pratik S, Ota J, Rawat T S, Huang T-H, Hsu C-L, Su W-M and Tseng T-Y 2021 A process-aware memory compact-device model using long-short term memory *IEEE Access* **9** 3126–39
[13] Lin A S, Liu P-N, Pratik S, Yang Z-K, Rawat T and Tseng T-Y 2022 RRAM compact modeling using physics and machine learning hybridization *IEEE Trans. Electron Devices* **69** 1835–41
[14] Mcandrew C C 2006 Validation of MOSFET model source-drain symmetry *IEEE Trans. Electron Devices* **53** 2202–6
[15] Lin A S, Pratik S, Ota J, Rawat T S, Huang T H, Hsu C L, Su W M and Tseng T Y 2021 A process-aware memory compact-device model using long-short term memory *IEEE Access* **9** 3126–39
[16] Kao M-Y, Kam H and Hu C 2022 Deep-learning-assisted physics-driven mosfet current-voltage modeling *IEEE Electron Device Lett.* **43** 974–7
[17] Dunga M V, Lin C-H, Niknejad A and Hu C 2007 BSIM-CMG: a compact model for multi-gate transistors *FinFETs and Other Multi-Gate Transistors* ed J P Colinge (New York: Springer Science+Business Media, LLC) ch 3 pp 113–53

## 基于Python的信号处理
实用方法
Irshad Ahmad Ansari 与 Varun Bajaj

## 第8章

### 基于卷积神经网络的乳腺癌早期检测方法：一项基于Python的比较研究

Ishrat Jahan Mohima 与 Mosabber Uddin Ahmed

乳腺癌是全球女性面临的严重健康问题，及时识别对于有效治疗至关重要。过去几年，卷积神经网络（CNN）在乳腺癌的及时识别方面展现出良好前景。本文利用组织病理学图像数据，对多种基于CNN的乳腺癌早期检测方法进行了独特分析。所提出的模型包含多个层，其中包括CNN层，用于从提供的输入数据中提取相关特征。模型包含最大池化层，用于对提取的特征进行下采样，并降低输入数据的维度。展平层将池化后的属性重塑为一维（1D）向量。随后加入一个长短期记忆（LSTM）层，LSTM层生成的输出被整合到一些全连接层中，这些层对特征进行非线性变换。最后，使用分类层对输入图像进行分类。模型性能通过组织病理学图像数据集进行评估，达到了88.13%的准确率、88.15%的精确率、88.14%的召回率、88.14%的F1分数以及94.12%的曲线下面积（AUC）分数。结果表明，所提出的方法能够有效识别早期乳腺癌。

#### 8.1 引言

乳腺癌被认为是全球公共卫生领域的关键问题之一。同时，它也被认为是女性癌症相关死亡的下一个主要因素。尽管在资源丰富的国家，该疾病的生存率已取得显著进步，但风险仍在上升，导致低收入和中等收入国家的死亡率居高不下[1]。世界卫生组织估计，2020年乳腺癌将新增230万病例和68.5万死亡病例[2]。在美国，乳腺癌是女性第二常见的恶性肿瘤，仅次于皮肤癌[3]。据估计，每八名女性中就有一名会在其一生中的某个阶段患上此病[4]。

每年约有50万新发现病例，使其成为欧洲女性最常见的癌症[5]。年龄、家族史、遗传异常（如BRCA1和BRCA2）、生活方式选择、激素因素以及接触特定环境条件等，都是影响乳腺癌发展的因素[6]。在低收入和中等收入国家，乳腺癌常在晚期被发现，此时治疗选择更有限，生存率也更低。乳腺癌带来了重大的经济影响，每年的治疗费用和生产力损失估计高达数十亿美元[8]。乳房X光检查和临床乳房检查是常规筛查，对于乳腺癌的早期发现和改善治疗效果至关重要。

但是，如果乳腺癌能够早期发现并准确诊断，死亡率可以降低，成功治疗的机会可以显著提高[9]。目前，一些成像技术是识别乳腺癌的标准方法，例如超声、乳房X光检查、磁共振成像（MRI）等[10]。然而，这些方法存在一些局限性，如灵敏度低、假阳性率高和成本高[7, 11]。深度学习和计算机视觉的最新进展在提高乳腺癌检测的准确性和效率方面非常有前景[12, 13]。特别是，深度卷积神经网络（CNN）已成功应用于包括乳腺癌识别在内的多种医学成像程序[14]。这些网络能够从图像中自动提取相关特征并做出准确预测。

本研究的主要目标是介绍并全面评估一种新颖的、基于深度CNN的方法，该方法经过精心设计，旨在革新乳腺癌检测。这一创新策略拥抱了深度学习技术的前沿领域，旨在超越当前乳腺癌诊断方法的现有局限性，这些局限性历史上一直阻碍着对精确性和早期检测的追求。为实现这一宏伟目标，本研究广泛使用了一个公开可用的乳腺X光图像数据集，在这个因其在乳腺癌识别研究中的关键作用而广受认可的著名组织病理学数据集上训练和评估所提出的方法。该数据集的丰富性和多样性使其不仅对于构建专门用于乳腺癌识别的稳健深度学习算法不可或缺，而且有助于探索和验证计算机辅助检测方法，进一步加强对抗乳腺癌的诊断武器库。通过检查图像的组织病理学数据（也可称为活检的生物医学图像），可以检测到细胞结构的这些变化[15]。然而，由于这些图像的复杂性，恶性肿瘤必须由经验丰富的病理学家来确定。另一方面，深度学习诊断方法可以从照片中提取大量信息，并据此做出判断[16]。组织病理学数据集包括多个乳腺组织样本的数字图像，其中包含健康组织和恶性组织。能够精确识别乳腺活检中恶性组织的图像分析系统的发展依赖于该数据集[17]。

标注数据的稀缺是基于深度CNN的乳腺癌检测的关键障碍之一[18]。获取标注的乳腺图像既需要时间也需要资源，并且难以获得足够数量的数据集来充分训练网络模型[19]。所提出方法的有效性将通过现有的乳腺癌检测模式来衡量。本工作提出了一种独特的基于深度CNN的乳腺癌识别策略。所提出的策略有望提高乳腺癌识别的准确性和及时性，从而带来更好的临床体验并可能降低医疗成本。这项研究对于从事乳腺癌识别领域的医疗保健研究人员和专业人员将非常有价值，为他们的工作提供见解和方法论。通过利用深度CNN和前沿深度学习技术的能力，旨在超越当前乳腺癌检测的局限性，并为医疗保健从业者提供最先进的诊断工具。更早、更精确的检测可能导致更有效的治疗选择，从而可能改善患者的预后和生活质量。这项工作的影响超越了学术界，有望改变乳腺癌的管理方式，并为更可持续和公平的医疗实践做出贡献。

本文结构分为不同部分以全面覆盖内容。8.2节深入探讨了相关文献。8.3节详细阐述了所提系统的完整工作流程，阐明了其复杂的过程。8.4节对所提方法获得的结果进行了批判性评估，为模型性能提供了有价值的见解。最后，8.5节是结论部分，对研究发现和乳腺癌检测的未来意义进行了简明总结。

#### 8.2 相关工作

Rahman等人[20]开发了一个自动化系统，该系统可以分析包含乳腺癌成像样本的整套切片，以精确确定浸润性导管癌（IDC）在切片中的确切位置，并根据结果做出决策。作者处理了其乳腺癌图像数据集中的类别不平衡问题。他们从两个类别（IDC (+) 和 IDC (−)）中随机选择相同数量的图像后，将图像分为训练集和测试集。该网络包含六个卷积层，使用修正线性单元（ReLU）激活、最大池化和丢弃法，随后是一个全连接隐藏层和一个称为softmax的输出层。网络使用Adadelta优化器、学习率衰减、早停法和数据增强进行训练。每层使用的滤波器大小为3×3。最大池化用于将输入形状从50×50×64下采样到25×25×64。参数总数为3,505,474。他们获得了89.34%的准确率。

Aiza M Romano 和 Alexander A Hernandez [21] 开发了一个用于预测浸润性导管癌的深度学习框架。在该研究中，作者训练了一个升级的卷积神经网络，并检验了该模型在浸润性导管癌斑块分类技术上的性能。一些实验结果表明，他们的方法在浸润性导管癌数据集上取得了相对更好的性能。与最近发表的用于识别浸润性导管癌的深度学习策略相比，其F分数为85.28%，计算得到的稳定准确率为85.41%。从他们的模型中还得出，F分数提高了11.5%，模型的平衡准确率提升至0.86%。

Alghodhaifi *等人* [22] 定量测试了两种卷积神经网络架构，分别采用深度可分离卷积和传统卷积，以改进他们所提出的卷积神经网络架构的评估矩阵。他们扫描了162张40倍放大的切片图像。他们的数据集也是不平衡的。卷积神经网络将局部特征检测器应用于整个图像，以比较不同图像斑块和训练集特征模式之间的相似性。随后，通过聚合或子采样（池化）函数最小化特征空间的维度。他们还测试了许多激活函数，包括Tanh、Sigmoid和ReLU，以检查哪个函数性能更好。高斯噪声也被用来测试两个模型的鲁棒性。结果表明，卷积神经网络架构优于softmax分类器，达到了87.5%的分类准确率，包括93.5%的敏感性和71.5%的特异性。

在Cruz-Roa *等人* [23] 的研究中，使用卷积神经网络方法自动检测和分析乳腺癌全切片图像中的浸润性导管癌。为了使用传统方法识别浸润性导管癌以确定恶性程度，病理学家必须扫描大量的良性组织。在深度学习方法中，卷积神经网络在大量的全切片图像斑块数据集上进行训练，以学习浸润性导管癌组织区域的层次化表示。使用包含162名患者的数据集对该方法进行了评估，其在F度量（71.80%）和总体准确率（84.23%）方面均优于传统手工特征和监督分类。此外，该研究认为，分类错误的限制是由于从经验丰富的病理学家那里获取病变区域极其详细的注释存在挑战。

Arevalo *等人* [24] 利用深度学习自动化识别组织病理学图像中的乳腺癌。在作者使用具有残差连接的深度卷积神经网络后，用于识别乳腺癌的受试者工作特征曲线下面积为0.984。

Roy *等人* [25] 的另一种通过纹理分析对乳腺癌进行分类的方法基于机器学习。他们从乳腺超声图像中提取了多种纹理特征，并使用多种机器学习技术进行分类。他们的研究结果表明，他们能够以88.5%的准确率区分良性和恶性乳腺肿瘤。

此外，Shen *等人* [26] 利用深度学习在乳腺X线摄影中进行乳腺癌检测。采用CBIS-DDSM数据库，在乳腺X线图像斑块上训练深度学习模型，旨在提高检测准确性。该研究强调了先进图像分析在医学诊断中的有效性，特别是在早期乳腺癌检测方面。

另外，Li *等人* [27] 提出了一种基于级联卷积神经网络架构的深度学习方法用于乳腺癌识别。他们的模型使用区域建议网络来发现乳腺X线图像中的可疑区域，随后使用分类网络来确定恶性可能性。所提方法在乳腺癌识别中的受试者工作特征曲线下面积为0.936。

Wang *等人* [28] 利用影像组学（一种从医学图像中提取定量信息的方法）提出了一种检测乳腺癌的新方法。他们使用磁共振成像数据和机器学习算法将乳腺病变分类为良性或恶性。他们的技术揭示了影像组学在辅助乳腺癌检测方面的潜力，并达到了87%的准确率。

Huang *等人* [30] 研究了微小核糖核酸在乳腺癌发展中的作用。微小核糖核酸是调控基因表达的小型非编码核糖核酸分子。研究人员通过对乳腺癌患者微小核糖核酸表达谱的深入分析，确定了与肿瘤形成、转移和治疗反应相关的特定微小核糖核酸。这些发现增进了对乳腺癌分子机制的理解，并可能有助于开发个性化治疗方案。

Chen *等人* [31] 对肿瘤浸润淋巴细胞在乳腺癌中的作用进行了全面分析。肿瘤浸润淋巴细胞是浸润肿瘤微环境的免疫细胞，对于宿主防御癌症至关重要。作者在研究肿瘤浸润淋巴细胞在乳腺癌中的预后和预测重要性时，重点关注了其作为治疗反应和患者预后生物标志物的潜力。

Narayanan *等人* [32] 提出，他们的研究代表了一个包含深度学习的卷积神经网络模型，用于正确解读乳腺癌组织病理学图像中的浸润性导管癌。所提设计由五个卷积神经网络层组成，其后是一个全连接层和一个名为“softmax”的分类器用于最终分类。该模型基于一个公开可用的数据集进行训练，该数据集包含277,524个斑块，其中78,786个包含浸润性导管癌。所提方法通过使用一批27,753张图像（其中7,879张包含浸润性导管癌）实现了高性能。达到了0.935的AUC值，为后续研究项目树立了新的标准。

#### 8.3 方法论

乳腺癌的识别过程基于获取乳腺组织样本的组织病理学图像数据集，并预测患乳腺癌的可能性。所提技术的工作流程图如图8.1所示。

##### 8.3.1 数据集

本研究使用了来自Kaggle公开数据集[33]的乳腺组织病理学图像，该数据集由乳腺组织样本的显微图像组成。该数据集来源于加州大学欧文分校机器学习库。它包含总共277,524个图像斑块，在40倍放大倍率下拍摄，并使用扫描仪数字化，分辨率为50×50像素。该数据集严重不平衡，包含198,738个阴性斑块和仅78,786个阳性斑块。为确保数据集平衡，从每个类别中收集了75,000张图像。因此，最终数据集包含150,000张图像，这些图像被随机分为三组：训练集（80%）、验证集（10%）和测试集（10%）。图8.2展示了不平衡数据的比例，图8.3展示了本研究中考虑的平衡训练数据集的分布。数据集中的每张图像都根据专家注释被标记为良性或恶性。最后，图像数据经过预处理并保存为numpy数组或npy文件，用于训练模型。执行此步骤是为了确保在运行模型时数据处理更快，同时节省系统内存空间。本研究旨在生成一个机器学习模型，能够正确地将乳腺组织图像分类为良性或恶性，从而有助于乳腺癌的早期识别。

##### 8.3.2 图像预处理

数据集的预处理包括图像增强和图像归一化。数据增强是解决过拟合问题、从而放大深度学习模型功能的主要途径。为此，为了给模型提供多样化的图像集，采用了多种数据增强技术来提升所提模型的适用范围[34]。具体使用了高度和宽度平移、缩放以及剪切等技术的组合。具体而言，对随机选择的图像应用了20%或1.2倍的缩放，同时对约20%的原始图像进行了剪切操作。此外，还随机地将高度和宽度平移最多20%，以增强数据集。这些技术用于生成额外的合成数据，从而扩大数据集规模，并为框架提供多样化的图像集以供学习。以下代码片段展示了图像预处理技术。所有处理均使用*ImageDataGenerator*函数完成。

```
datagen = ImageDataGenerator(
    height_shift_range=0.2, width_shift_range=0.2, zoom_range=0.2, shear_range=0.2
)
```

##### 8.3.3 卷积神经网络

CNN代表一种独特的神经网络，专门旨在处理图像数据作为输入，其结构类似于网格。图像本质上是一个二维（2D）数组。图像由像素的矩阵表示组成。这些像素值指定了图像的亮度及其反映的颜色。CNN架构主要有三种类型的构建模块或层。它们是卷积层、全连接层和池化层。

在卷积层中，输入图像经过滤波器或卷积核处理，这些滤波器在图像上交织以提取特征。这些滤波器采用逐元素乘法和求和来捕获各种模式或特征，例如边缘、纹理或形状。得益于这种机制，网络可以学习和识别各种尺度的视觉模式。

在卷积层之后，使用池化层压缩特征图。在保留最重要信息的同时，减少了空间维度。常见的池化方法，如最大池化或平均池化，选择特征图特定区域内的最高或最低值。这在捕获最重要信息的同时降低了计算复杂度。

全连接层，有时也称为密集层，将从前面层提取的特征转换为适当的输出格式，例如分类标签。它通过可调整的权重和偏置，将下层的每个神经元与上层全连接层的每个神经元连接起来。该层整合特征，并使用非线性变换来生成预测或分类。

在训练过程中，CNN通过称为反向传播的过程学习理想的权重和偏置。网络通过迭代调整这些参数，最小化其预期输出与实际标签之间的距离，从而提高其生成准确预测的能力。

CNN通常使用卷积层和池化层从输入图像中提取视觉信息的层次表示。然后，全连接层利用这些收集到的特征进行分类或其他任务。由于CNN能够有效处理和理解复杂的视觉数据，因此非常适合语义分割、目标检测和图像识别等任务。

**输入层：** 输入层接收来自数据集的预处理图像数据，并将其传递给后续层进行进一步处理。

**卷积层：** 卷积层是CNN的基本构建模块，深度学习模型通常在计算机视觉功能（如图像识别和目标分类）中实现。卷积层由可学习的滤波器（例如3×3、5×5、7×7）组成，这些滤波器是小矩阵，在输入数据上滑动以执行称为卷积的数学运算。特征图被视为源图像与可学习滤波器进行一系列线性组合的最终结果。在每个CNN层之后，会对特征图进行ReLU修正，为模型提供非线性特性。ReLU通过将负值设置为零来引入非线性。这使得模型对输入数据的变化更具抵抗力，并使网络能够学习复杂的关系。

**池化层：** 池化层用于下采样。它们减少输入参数的数量并执行降维。除了下采样和减少输入参数数量外，池化层在捕获图像最显著特征方面也起着重要作用。它们处理特征图的片段或区域[35]。图像的每个片段都单独进行池化处理。尽管任何池化层中都没有可学习的参数，但池化操作的超参数包括滤波器大小、填充和步幅，这与卷积操作类似。最大池化是最广泛使用的池化操作类型。它从特征图输入中选取特定区域，生成每个区域中的最大值，并忽略其余值。所提方法应用了一个最大池化层，其中滤波器大小为2×2，步幅为2。这导致特征图的空间维度进一步减小，因为池化操作应用于不重叠的2×2区域，步幅为2确保了相邻区域不会重叠。

我们的策略试图通过在架构中加入最大池化来提取并保留最重要的特征，同时降低后续层的计算负担。这有助于提高通用CNN在计算机视觉应用（如目标分类和图像识别）中的效率和效能。

**LSTM层：** 使用称为LSTM层的循环神经网络层的好处在于，它有助于捕获序列数据中的长期依赖关系。与独立处理每个输入的传统神经网络层不同，LSTM层具有记忆机制，允许它们随时间选择性地记住或遗忘信息。这对于输入序列具有长期结构或序列中某些元素比其他元素更重要的任务特别有用。在模型中使用LSTM层可以捕获数据中的复杂时间关联，从而实现更精确的预测或分类。在自然语言处理、语音识别和时间序列预测等情况下，LSTM层在长时间内选择性保留信息的能力尤其有用[36]。在LSTM层之后，还可以实现一个全连接层，将LSTM输出映射到所需的输出格式。全连接层也可以根据问题类型执行回归或分类任务。

**全连接层：** 这是CNN设计中的一个基本组件，用于处理来自最后一个池化层的输出特征图[37]。最后一个池化层的输出特征图通常被展平或重塑为一维数组，并连接到一个或多个全连接层，其中所有输入和输出都与可训练权重相关联。因此，全连接层中的每个神经元都从下层的每个神经元获取输入，并基于获得的权重确定其输出。这些权重使全连接层能够识别数据中的复杂关系和模式。然后，全连接层的一个子集将卷积层生成并提供的特征以及下采样层映射到网络的最终输出。输出可以是发生的概率，即0或1。例如，在二元分类中，结果可能显示输入属于某一类或另一类的可能性。这些全连接层的最后一层可以为每个类别执行分类任务。网络的输出通过适当的激活函数（如softmax）转换为每个类别的概率。基于识别出的模式和特征，模型现在可以将输入数据分配给最合适的类别并进行预测。

通过使用全连接层，CNN可以学习输入数据的复杂表示，并利用全连接网络的力量成功完成分类问题。这些层提取的层次特征并将其转换为预测或分类至关重要[38]。

##### 8.3.4 模型概述

```
1. model = keras.Sequential(
2. [
3. keras.layers.Conv2D(32, (3, 3), padding='same', activation='relu', input_shape=(50, 50, 3)),
4. keras.layers.MaxPooling2D(strides=2),
5. keras.layers.Conv2D(64, (3, 3), padding='same', activation='relu'),
6. keras.layers.MaxPooling2D((3, 3), strides=2),
7. keras.layers.Conv2D(128, (3, 3), padding='same', activation='relu'),
8. keras.layers.MaxPooling2D((3, 3), strides=2),
9. keras.layers.Conv2D(256, (3, 3), padding='same', activation='relu'),
```

##### 8.3.5 评估指标

这些指标用于评判所提模型的性能。它们有助于确定模型的表现如何，以及是否达到了预期目标。

**准确率：** 准确率表示模型在所有预测中正确预测的百分比。然而，在某些场景下，准确率可能不是首要指标，尤其是在处理不平衡数据集时。不平衡数据集是指类别分布高度偏斜的数据集，其中一个类别的样本占大多数，而其他类别的样本占少数。但本数据集的类别不平衡问题已被消除。

$$A = \frac{(TP + TN)}{TP + TN + FN + FP}$$ (8.1)

**精确率：** 精确率量化了真正例预测（正确识别的样本）在所有正例预测（被预测为正例的样本）中所占的百分比。它提供了关于模型提供精确正例预测能力的深刻见解。该指标在假正例代价高昂的情况下非常有用。由于假正例是模型错误地将本应为负例的样本标记为正例的情况，因此这里通过专注于精确率来优先避免它们。较低的假正例率表明模型在正确识别正例方面更可靠，而较高的精确率反映了这一点。

$$P = \frac{TP}{TP + FP}$$ (8.2)

**召回率：** 召回率量化了真正例在所有实际正例（属于正例类别的总样本数）中所占的百分比。它揭示了模型正确检测每个正例实例的能力。该指标在假负例代价高昂或存在类别不平衡的情况下非常有用。当模型无法检测到正例实例时，就会发生假负例，根据应用的不同，这可能会带来严重的后果。例如，在医疗诊断中未能识别患者的疾病，可能导致治疗延误或引发其他问题。

$$R = \frac{TP}{FN + TP}$$ (8.3)

**F1 分数：** F1 分数代表两个指标的调和平均值，其中一个称为精确率，另一个称为召回率。当这两个指标都很重要且类别不平衡时，它效果很好。为了全面评估模型准确识别正例同时避免假正例和假负例的能力，F1 分数将召回率和精确率结合成一个单一的统计量。通过使用调和平均值，F1 分数通过给予精确率和召回率相等的权重来确保平衡的评估。

$$F1 - score = \frac{2xPxR}{P + R}$$ (8.4)

**ROC 曲线和 AUC 分数：** 对于二元分类任务，ROC 曲线和 AUC 分数等评估指标经常被使用。ROC 曲线绘制了在不同分类阈值下，真正例率（灵敏度）与假正例率（特异度）的关系。通过 ROC 曲线，可以检查模型在应用于不同阈值值时的表现，它直观地描绘了灵敏度和特异度之间的权衡。较高的真正例率和较低的假正例率表示更好的分类性能。

AUC 分数衡量了 ROC 曲线下的区域，量化了模型的整体效能。该陈述将模型的判别能力表示为一个单一的数值。AUC 分数是一个介于 0 和 1 之间的数值，其中 1 表示完美的分类器，0.5 表示随机分类器。

ROC 曲线和 AUC 分数为我们提供了关于模型在不同分类阈值下表现的重要信息，使我们能够评估其判别能力，并为给定任务选择最合适的分类阈值。它们是欺诈检测、异常检测和医疗诊断等许多不同领域常用的评估指标。

ROC 曲线下的面积提供了一个单一分数，它代表了模型的整体有效性。

#### 8.4 结果分析

最初，模型中没有 LSTM 层。因此，获得的准确率完全不令人满意。于是，添加了一个 LSTM 层。此外，模型在不同的 epoch 数下进行了训练，例如 20 个 epoch、25 个 epoch 和 65 个 epoch（表 8.2）。对于 20 个 epoch，所提模型达到了 88.13% 的准确率，而 25 个和 65 个 epoch 分别达到了 87.23% 和 87.22% 的准确率（图 8.5）。

```python
plt.plot(history.history["loss"])
plt.plot(history.history["val_loss"])
plt.title("Loss vs Epoch Graph")
plt.ylabel("loss")
plt.xlabel("epoch")
plt.legend(["train", "validation"], loc="upper right")
plt.show()
```

**表 8.2.** 推荐方法的评估矩阵。

| 类别 | 精确率 (%) | 召回率 (%) | F1 分数 (%) | 支持数 |
| :--- | :--- | :--- | :--- | :--- |
| 良性 | 88.95 | 87.08 | 88.01 | 7 500 |
| 恶性 | 87.35 | 89.19 | 88.26 | 7 500 |
| 平均 | 88.15 | 88.14 | 88.14 | 15 000 |

# 使用 Python 进行信号处理

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_220_0.png)

图 8.4. 所提模型的模型架构。

表 8.1. 所提模型架构的数值描述。

| 骨干网络 | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| Conv2D | 50 × 50 × 32 | 896 |
| MaxPooling2D | 25 × 25 × 32 | 0 |
| Conv2D | 25 × 25 × 64 | 18 496 |
| MaxPooling2D | 12 × 12 × 64 | 0 |
| Conv2D | 12 × 12 × 128 | 73 856 |
| MaxPooling2D | 5 × 5 × 128 | 0 |
| Conv2D | 5 × 5 × 256 | 295 168 |
| MaxPooling2D | 2 × 2 × 256 | 0 |
| Flatten | 1 024 | 0 |
| Reshape | 4 × 256 | 0 |
| LSTM | 128 | 197 120 |
| Dense | 512 | 66 048 |
| Dense | 128 | 656 604 |
| Dense | 1 | 129 |

所提方法包含四个卷积层，随后是四个池化层，依次排列。上述代码片段描述了模型架构。卷积层是 CNN 中的基本构建块 [39]。代码片段的第 3、5、7 和 9 行展示了卷积层。首先，从平衡数据集中获取图像，然后将其传递到第一个卷积层，该层包含 32 个大小为 3 × 3 的滤波器。第一个卷积层的输入形状为 50 × 50 × 3，在提取一次特征后，获得的输出为 50 × 50 × 32。然后，应用最大池化层以减少从初始卷积层获得的输出的维度。应用一次池化层后，输出形状减少到 25 × 25 × 32。然后，此方法又重复应用了三次。第二个、第三个和第四个卷积层的滤波器数量分别为 64、128 和 256。每个滤波器的大小均为 3 × 3。应用最后一个池化层后，发现输出形状为 2 × 2 × 256。在所有四个卷积层中，都应用了 ReLU 激活函数，因为它能够产生稀疏、非线性且计算高效的激活，同时还有助于缓解训练过程中的梯度消失问题。从输入数据中提取特征后得到的输出是一组三维特征图。然后，对这些特征图应用展平操作，将其转换为一维向量。展平后，一维输出层的形状为 1 024。然后，为了兼容性，将展平层重塑为 4 × 256，这改进了数据表示，并有助于提升模型性能。通过在重塑层和全连接层之间加入一个 LSTM 层，模型能够更好地学习捕获输入数据中的长期依赖关系和时间模式，这可能在图像分类任务中带来性能提升。

接着，再次添加了两个具有 ReLU 激活函数的全连接密集层，分别包含 512 和 128 个神经元。最后，通过添加两个具有 sigmoid 激活函数的神经元形成分类层，最终预测特定图像是否包含良性或恶性癌细胞。使用“Adam”优化器训练模型，它可以处理非平稳和有噪声的目标函数。这里使用的损失函数是“二元交叉熵”，因为主要目标是二元分类任务。图 8.4 展示了所提模型的模型架构。表 8.1 清晰地呈现了每一层的输出形状和参数数量。

```python
10. keras.layers.MaxPooling2D((3, 3), strides=2),
11. keras.layers.Flatten(),
12. keras.layers.Reshape((-1, 256)),
13. keras.layers.LSTM(128, return_sequences=False),
14. keras.layers.Dense(512, activation='relu'),
15. keras.layers.Dense(128, activation='relu'),
16. keras.layers.Dense(1, activation='sigmoid')
17. # tf.keras.layers.Dense(2, activation = 'softmax')
18. ]
```

#### 8.5 结论

如今，乳腺癌被视为对全球女性的威胁，并被认为是导致女性死亡率上升的原因。这项关于乳腺癌识别的研究，为不断增长的深度学习在医学图像分析领域的研究做出了贡献，并为这些策略在改善乳腺癌诊断方面的未来提供了见解。该研究证明了深度学习方法在从组织病理学图像数据中检测乳腺癌方面的有效性。通过对成像数据进行预处理、使用特定方法提取特征，以及训练和评估不同的分类模型，实现了更高准确率的AUC分数。具体而言，该模型优于许多现有模型，并且更简单、耗时更少。研究结果表明，深度学习模型，特别是卷积神经网络（CNN），在分析医学图像方面是有效的，并且可能由此实现对乳腺癌更早、更准确的诊断。这些结果为致力于实现更准确、高效的乳腺癌诊断和治疗的研究人员和医疗保健专业人员提供了重要见解。

## 致谢

我向孟加拉国专业大学信息与通信技术系的所有教职员工表示感谢，感谢他们的协助与合作。

## 参考文献

- [1] Alwan N A 2016 伊拉克女性乳腺癌：一项区域性比较乳腺癌研究项目的初步发现 *J. Global Oncol.* **2** 255
- [2] Arnold M *et al* 2022 乳腺癌的当前和未来负担：2020年和2040年的全球统计数据 *Breast* **66** 15–23
- [3] *乳腺癌统计数据* (www.cdc.gov/cancer/breast/statistics/index.htm) (访问于2023年5月16日) 更新于2023年6月8日
- [4] *关于乳腺癌* 美国癌症协会 (www.cancer.org/cancer/types/breast-cancer/about/how-common-is-breast-cancer.html) (访问于2023年6月19日) 更新于2023年9月14日
- [5] *乳腺癌* (www.who.int/news-room/fact-sheets/detail/breast-cancer) (访问于2023年5月26日)
- [6] Hulka B S and Moorman P G 2008 乳腺癌重印：激素及其他风险因素 *Maturitas* **61** 203–13
- [7] Mariotto A B, Yabroff R, Shao K, Feuer Y, Brown E J and M L 2011 美国癌症治疗成本预测：2010–2020 *J. Natl. Cancer Inst.* **103** 117–28
- [8] Mathers C D, Lopez A D and Murray C J L *et al* 2006 按疾病状况划分的疾病负担和死亡率：2001年的数据、方法和结果 *Global Burden of Disease and Risk Factors* ed A D Lopez, C D Mathers and M Ezzati (New York: Oxford University Press) 45 10–1596
- [9] Anderson B O, Yip C H, Smith R A, Shyyan R, Sener S F, Eniu A, Carlson R W, Azavedo E and Harford J 2008 低收入和中等收入国家乳腺保健指南实施：2007年乳腺健康全球倡议全球峰会概述 *Cancer* **113** 2221–43
- [10] Lima Z S, Ebadi M R, Amjad G and Younesi L 2019 成像技术在乳腺癌检测中的应用：综述文章 *Macedonian J. Med. Sci.* **7** 838
- [11] Heywang-Köbrunner S, Viehweg P, Heinig A and Küchler C 1997 乳腺对比增强MRI：准确性、价值、争议与解决方案 *Eur. J. Radiol.* **24** 94–108
- [12] Allugunti V R 2022 基于热成像图像使用机器学习和深度学习算法的乳腺癌检测 *Int. J. Eng. Comput. Science* **4** 49–56
- [13] Greenspan H, Ginneken V, Summers B and R M 2016 客座社论：医学影像中的深度学习：一项令人兴奋的新技术的概述与未来前景 *IEEE Trans. Med. Imaging* **35** 1153–9
- [14] Shafi A M A, Maruf M M H and Das S 2022 使用迁移学习通过融合预训练的xception和vgg16网络特征从胸部X光图像检测肺炎 2022年第25届计算机与信息技术国际会议（ICCIT）(Piscataway, NJ) (IEEE) pp 593–8
- [15] Demir C and Yener B 2005 *基于组织病理学图像的自动化癌症诊断：系统性综述* Rensselaer Polytechnic Institute TR–05–09 Rensselaer Polytechnic Institute
- [16] Nguyen T T, Nguyen C M, Nguyen D T, Nguyen D T and Nahavandi S 2019 用于深度伪造创建和检测的深度学习 arXiv:1909.11573
- [17] Spanhol F A, Oliveira L S, Petitjean C and Heutte L 2015 用于乳腺癌组织病理学图像分类的数据集 *IEEE Trans. Biomed. Eng.* **63** 1455–62
- [18] Zuluaga-Gomez J, Masry A Z, Benaggoune K, Meraghni S and Zerhouni N 2021 一种基于CNN的使用热图像进行乳腺癌诊断的方法 *Comp. Methods Biomech. Biomed. Eng.: Imag. Vis.* **9** 131–45
- [19] Laine R F, Arganda-Carreras I, Henriques R and Jacquemet G 2021 避免基于深度学习的生物图像分析中的复制危机 *Nat. Methods* **18** 1136–44
- [20] Rahman M J U, Sultan R I, Mahmud F, Al Ahsan S and Matin A 2018 使用卷积神经网络检测浸润性导管癌的自动化系统 *TENCON 2018 IEEE Region 10 Conf. (Piscataway, NJ)* (IEEE) pp 673–8
- [21] Romano A M and Hernandez A A 2019 用于从组织学图像预测浸润性导管癌的增强深度学习方法 *2019 2nd Int. Conf. on Artificial Intelligence and Big Data (ICAIBD) (Piscataway, NJ)* (IEEE) pp 142–8
- [22] Alghodhaifi H, Alghodhaifi A and Alghodhaifi M 2019 使用卷积神经网络预测乳腺组织学图像中的浸润性导管癌 *2019 IEEE National Aerospace and Electronics Conf. (NAECON) (Piscataway, NJ)* (IEEE) pp 374–8
- [23] Cruz-Roa A, Basavanhally A, Gonz’alez F, Gilmore H, Feldman M, Ganesan S, Shih N, Tomaszewski J and Madabhushi A 2014 使用卷积神经网络在全切片图像中自动检测浸润性导管癌 *Medical Imaging 2014: Digital Pathology* vol 9041 (Bellingham, WA: SPIE) 904103
- [24] Arevalo J, Gonz’alez F A, Ramos-Poll’an R, Oliveira J L and Lopez M A G 2016 使用卷积神经网络进行乳腺X线摄影肿块分类的表示学习 *Comput. Methods Programs Biomed.* **127** 248–57
- [25] Kaushiki R, Banik D, Bhattacharjee D and Nasipuri M 2019 使用深度学习对乳腺组织学图像进行基于图块的分类系统 *Comput. Med. Imaging Graph.* **71** 90–103
- [26] Shen L, Margolies L R, Rothstein J H, Fluder E, McBride R and Sieh W 2019 深度学习以改善筛查乳腺X线摄影中的乳腺癌检测 *Scientific Reports* **9** 12495
- [27] Lingqiao L, Pan X, Yang H, Liu Z, He Y, Li Z, Fan Y, Cao Z and Zhang L 2020 用于乳腺癌组织病理学图像细粒度分类和分级的多任务深度学习 *Multimed. Tools Appl.* **79** 14509–28
- [28] Wang J, Kato F, Oyama-Manabe N, Li R, Cui Y, Tha K K, Yamashita H, Kudo K and Shirato H 2015 使用动态对比增强MRI中的背景实质增强异质性识别三阴性乳腺癌：一项试点放射组学研究 *PLoS One* **10** e0143308
- [29] Pesapane F *et al* 2023 放射组学如何改善乳腺癌的诊断和治疗 *J. Clin. Med.* **12** 1372

## 使用Python进行信号处理
实用方法
Irshad Ahmad Ansari 和 Varun Bajaj

## 第9章

### 使用先进信号处理技术实现部分遮蔽光伏系统的最大功率点跟踪

K P Madhavan

光伏（PV）阵列始终需要在最大功率点（MPP）运行，以从中提取最大功率。然而，在部分遮蔽条件（PSC）下，会出现多个峰值，而传统的MPP方法无法捕获全局最大值，会陷入局部最大值，从而导致显著的功率损失，降低PV系统的效率。文献中提出了多种在PSC下跟踪全局最大值的技术，以确保PV系统始终在全局最大值运行。然而，每种技术都有其自身的优缺点。因此，本章旨在解释PSC条件下的主要MPP技术，并比较其优势和局限性。本章汇编了过去11年（2010–20年）文献中提出的超过106种用于PSC的MPP技术。本章进一步将这些工作分为四类技术：软计算、精确算法、元启发式和硬件配置。它们在各种参数上进行了比较和评估。对于许多方法，还提供了简要分析以及支持的Python代码。本工作旨在让研究人员了解现有方法，并为他们未来的研究奠定基础。

#### 9.1 引言

传统能源储量的枯竭及其相关的环境污染，引发了人们对可再生能源的兴趣，可再生能源提供了一种更清洁、更可行的能源形式（Liu et al 2012）。在可再生能源中，PV系统发电因其环境友好、维护成本低（对于PV系统）、无运动部件因此无噪音以及面板寿命长而备受关注。然而，PV阵列的主要缺点之一是效率，通常在15%到20%之间。因此，为了从PV面板提取最大输出功率，在MPP运行PV系统变得至关重要。传统方法包括扰动观察法、增量电导法和爬山法，用于在正常条件下跟踪MPP（Rezk and Eltamaly 2015, Alsumiri 2019）。然而，这些传统方法无法在PSC下跟踪全局峰值，导致PV阵列在局部峰值运行，造成相当大的功率损失。PSC是指由串联和并联连接的PV模块组成的PV系统，由于云层、灰尘或建筑物阴影而接收到不同辐照度时发生的情况。PSC可能对PV阵列产生严重影响，如热点，并可能完全损坏PV模块。为防止这种情况发生，PV模块通常并联安装旁路二极管。这些旁路二极管在正常条件下反向偏置运行，如果由于遮蔽，PV模块产生的电流小于系统其余部分，则正向偏置运行以短路PV模块；从而避免局部热点，也避免PV模块充当负载。然而，这导致I-V特性出现多个阶梯，相应的P-V曲线出现多个功率峰值。传统的最大功率点跟踪（MPPT）方法无法跟踪它们，会陷入局部最大值。因此，为了在PSC下跟踪MPP，提出了许多新方法，以避免在部分遮蔽下失效。软计算技术因其处理不精确性的能力而相当流行，而元启发式算法的优势在于它们与系统无关。此外，这些元启发式优化算法将PSC视为优化问题，并将寻找最大值设定为目标。

其他技术涉及基于精确算法的方法：这些方法依赖于算法的精确性，而软计算则不需要精确性。其他一些技术还涉及使用电力电子电路和阵列重构技术来控制MPPT。这些技术使用分散控制器，并使用简单的算法来寻找MPP。

由于近年来对MPPT进行了大量研究以解决PSC问题，本工作旨在汇编、分类和比较过去11年（2010–20年）在遮蔽条件下完成的各种MPP技术。Mohapatra et al (2017), Kumar et al (2020), and Yang et al (2020) 已广泛回顾了所有MPPT方法。然而，迄今为止，尚未讨论对所有PSC MPP方法的全面回顾，包括这些方法固有的优缺点，以及每种方法相对于其他方法的竞争优势。本工作旨在填补这一空白，帮助研究人员理解每种方法所具有的显著优势。然而，由于每项工作涵盖的不同环境条件和不同的PV系统，对每种方法进行绝对比较变得困难；本工作已尝试基于实际和逻辑标准进行比较。本文按以下顺序安排：第9.2节讨论PV系统的建模和特性，第9.3节讨论MPP技术和传统MPP技术的必要性，第9.4节讨论传统MPPT系统的挑战，第9.5节讨论软计算方法，第9.6节讨论元启发式技术，第9.7节讨论基于精确算法的方法，第9.8节讨论基于硬件的技术，第9.9节讨论各种方法的分析和比较，第9.10节讨论PV系统中PSC期间MPPT的挑战和未来范围，第9.11节总结本文。此外，还提供了一些示例代码以更好地理解概念。本工作旨在帮助研究人员很好地理解现有系统，并帮助他们在这个领域进行未来的工作。

#### 9.2 PV系统的建模和特性

##### 9.2.1 PV电池的建模

PV电池是PV模块的基本构建单元。通常，一个PV模块由N个串联的电池组成。因此，PV电池的建模对于理解PV模块的特性非常重要。PV电池的理想建模涉及一个电流源，电流 $I_{ph}$ 从中流出。$I_{ph}$ 代表通过太阳能电池产生的电流，与温度和辐照度成正比。由于太阳能电池是一种二极管，p-n结由二极管表示，通过p-n结的电流标记为 $i_d$（如图9.1所示）；然而，实际二极管有损耗，由 $R_s$ 和 $R_{sh}$ 表示。$R_s$ 表示由于金属触点和半导体材料造成的损耗；$R_{sh}$ 表示二极管的漏电流（图9.2）。还提出了双二极管模型，它考虑了扩散和复合（而不是像单二极管模型那样仅考虑p-n结电流），使用两个二极管分别表示这两个电流。尽管双二极管模型（如图9.3所示）能准确模拟太阳能电池的特性，但其仿真复杂性高于单二极管模型。因此，由于其复杂性低于双二极管模型，通常首选单二极管模型。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_232_0.png)

[30] Wang Y, Zeng J, Wu W, Xie S, Yu H, Li G, Zhu T, Li F, Lu J and Wang G Y et al 2019 Nicotinamide n-methyltransferase enhances chemoresistance in breast cancer through sirt1 protein stabilization *Breast Cancer Res.* **21** 1–17

[31] Lyu L, Yao J, Wang M, Zheng Y, Xu P, Wang S, Zhang D, Deng Y, Wu Y and Yang S et al 2020 Overexpressed pseudogene hla-dpb2 promotes tumor immune infiltrates by regulating hla-dpb1 and indicates a better prognosis in breast cancer *Front. Oncol.* **10** 1245

[32] Narayanan B N, Krishnaraja V and Ali R 2019 Convolutional neural network for classification of histopathology images for breast cancer detection *2019 IEEE National Aerospace and Electronics Conf. (NAECON)* (Piscataway, NJ) (IEEE) pp 291–5

[33] *Breast Histopathology Images* (https://www.kaggle.com/datasets/paultimothymooney/breast-histopathology-images) (accessed 6 July 2023)

[34] Prodhan M M A and Yousuf M A 2023 Combination of the features of pre-trained xception and vgg16 models to identify childhood pneumonia from chest x-ray images *2023 Int. Conf. on Electrical, Computer and Communication Engineering (ECCE)* (Piscataway, NJ) (IEEE) pp 1–6

[35] Arel I, Rose D C and Karnowski T P 2010 Deep machine learning-a new frontier in artificial intelligence research [research frontier] *IEEE Comput. Intell. Mag.* **5** 13–8

[36] Weerakody P B, Wong K W, Wang G and Ela W 2021 A review of irregular time series data handling with gated recurrent neural networks *Neurocomputing* **441** 161–78

[37] Anthimopoulos M, Christodoulidis S, Ebner L, Christe A and Mougiakakou S 2016 Lung pattern classification for interstitial lung diseases using a deep convolutional neural network *IEEE Trans. Med. Imaging* **35** 1207–16

[38] Volpi M and Tuia D 2016 Dense semantic labeling of subdecimeter resolution images with convolutional neural networks *IEEE Trans. Geosci. Remote Sens.* **55** 881–93

[39] Yamashita R, Nishio M, Do R K G and Togashi K 2018 Convolutional neural networks: an overview and application in radiology *Insights Imaging* **9** 611–29

# 使用Python进行信号处理

![图 9.2. 光伏电池的单二极管模型。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_233_0.png)

![图 9.3. 光伏电池的双二极管模型。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_233_1.png)

对于图9.2所示的单二极管模型，端电流 $I_{\text{pv}}$ 表示为：

$$I_{\text{pv}} = I_{\text{ph}} - I_{\text{d}} - I_{\text{sh}}$$ (9.1)

其中，

$$I_{\text{d}} = I_{\text{o}} \left( e^{\frac{q(V_{\text{pv}} + i_{\text{pv}}R_{\text{s}})}{\eta K T}} - 1 \right)$$ (9.2)

$$I_{\text{sh}} = \frac{V_{\text{pv}} + I_{\text{pv}}R_{\text{s}}}{R_{\text{sh}}}.$$ (9.3)

$V_{\text{pv}}$ 和 $I_{\text{pv}}$ 是端电压和端电流，$I_{\text{o}}$ 代表反向饱和电流，$\eta$ 表示理想因子，$T$ 是电池温度，$K$ 是玻尔兹曼常数，$R_{\text{s}}$ 是串联电阻，$R_{\text{sh}}$ 是并联电阻。

##### 9.2.2 光伏组件建模

光伏组件通常由 $n$ 个串联连接的光伏电池组成，因此光伏组件的电流输出是 $I_{\text{pv}}$ 的 $n$ 倍（然而，一些面板确实包含电池的串并联组合）。光伏阵列通常根据所需的电压和电流水平，由光伏组件的串联和并联（S–P）配置组成（图9.4）。

##### 9.2.3 光伏组件的特性

光伏组件的 $I–V$ 和 $P–V$ 特性如图9.5所示。光伏组件的 $I–V$ 特性在第一象限运行，短路电流用 $I_{\text{sc}}$ 表示，开路电压用 $V_{\text{oc}}$ 表示。光伏组件的 $I-V$ 特性取决于两个参数，即温度和辐照度。$I-V$ 和 $P-V$ 随这两个参数的变化如图9.6–9.9所示。可以看出，光伏系统的 $P-V$ 特性（图9.5(b)）中存在一个峰值点，该峰值点被称为最大功率点（MPP）。我们的目标是使光伏面板始终在该峰值点运行，以从光伏系统中提取最大功率。

##### 9.2.4 光伏系统原理图

图9.10显示了一个连接到电网的光伏系统。该原理图包括功率电路和控制电路，其中光伏系统被假定为一个固定的直流源，而直流-直流变换器（斩波器）和直流-交流（逆变器）是用于控制和转换电源的控制电路。一个带有最大功率点跟踪（MPPT）控制器的直流-直流变换器对于最大功率传输至关重要，其中直流-直流变换器的占空比由最大功率点（MPP）控制器改变，以从光伏系统中提取最大功率。逆变器用于将直流电转换为交流电，随后馈入交流电网。

#### 9.3 MPPT：概念与传统技术

##### 9.3.1 MPPT的需求与概念

本小节将解释MPPT的需求。为简单起见，假设一个负载连接在光伏面板两端。图（图9.11）显示了一个连接到负载的光伏面板。负载电阻为 $R_{\text{o}}$，电压为 $V_{\text{o}}$，流过负载的电流为 $I_{\text{o}}$。$R_{\text{o}}$ 可以从0（短路时）变化到无穷大（开路时）。

如图9.12所示，斜率为1/Ro (= Io/Vo) 的负载线与光伏面板的I-V曲线相交的点就是光伏面板的工作点。当Ro等于无穷大时，负载线与x轴对齐；如果Ro等于0，负载线与y轴对齐。最大功率点（MPP）的目标是使负载线在峰值点（在图9.12中表示为MPP运行）与特性曲线相交，以便工作点（$P_o$）始终位于 $P_m$（在图9.12中，$I-V$ 曲线和 $P-V$ 曲线叠加以显示工作点处的功率点）。在图9.12中，光伏系统未在MPP运行，因此经历了 $P_m - P_o$ 的功率损失。

图9.13显示了使用MPP控制器的结果，其中光伏面板无论负载如何变化，始终在峰值点运行。

现在，为了使光伏面板始终在MPP（$P_m$）运行，在太阳能光伏面板和负载之间添加了一个以占空比作为控制输入的直流-直流功率接口，这样无论负载电阻如何变化，输入阻抗 $R_i$（如图9.14和9.15所示）都能使负载线（$1/R_i$）始终在MPP处与 $I-V$ 曲线相交（如图9.13所示）。

![图 9.6. 不同辐照度下的I-V特性。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_236_0.png)

![图 9.7. 不同温度下的I-V特性。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_236_1.png)

![图 9.8. 不同温度下的P-V特性。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_236_2.png)

![图 9.9. 不同辐照度下的P-V特性。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_237_0.png)

![图 9.10. 连接到电网的光伏系统。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_237_1.png)

![图 9.11. 直接连接到负载的光伏面板。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_237_2.png)

![图 9.12. 未在MPP运行的光伏系统。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_238_0.png)

![图 9.13. 在MPP运行的光伏系统。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_238_1.png)

![图 9.14. MPPT设置。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_239_0.png)

![图 9.15. 模糊系统。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_239_1.png)

##### 9.3.2 传统MPPT概念

传统的最大功率点跟踪（MPP）技术包括爬山法（Xiao and Dunford 2004, Gules et al 2008）、电导增量法（Kobayashi et al 2006）和扰动观察法（Femia et al 2007）；为了实现更快的跟踪，这些系统已经进行了许多改进（Chiang et al 2002, Wu et al Wu 2003）。

###### 9.3.2.1 电导增量法

电导增量法因其高跟踪精度、稳态低振荡以及对快速变化的大气条件具有高适应性而广受欢迎。电导增量法基于比较电导增量（当前电导与先前电导的差值）与瞬时电导（Eltamaly 2018）。

电导增量法的概念如下所示。
对于光伏面板，任何时刻的功率定义为

$P = V \times I.$

对方程（9.4）关于 $V$ 求导得

$$\frac{dP}{dV} = V\frac{dI}{dV} + I. \tag{9.5}$$

正如我们在图9.5(a)中看到的，在MPP处，功率相对于电压的斜率为0，例如：

$$\frac{dP}{dV} = 0 \text{ (@MPP)}$$
$$V\frac{dI}{dV} + I = 0 \tag{9.6}$$
$$\frac{dI}{dV} = -\frac{I}{V} \tag{9.7}$$
$$\frac{I(t) - I(t-1)}{V(t) - V(t-1)} = -\left(\frac{I(t)}{V(t)}\right) \tag{9.8}$$
$$e = \frac{I(t) - I(t-1)}{V(t) - V(t-1)} + \left(\frac{I(t)}{V(t)}\right). \tag{9.9}$$

方程（9.9）中的误差（$e$）随着工作点接近MPP而不断减小，在MPP处变为0。

以下是实现电导增量法的Python示例代码：

```python
i = 0 # Initialize the iteration counter

def MPPT(V, i, D):
    global i # Use the global variable i

    i += 1 # Increment the iteration counter

    if i == 1:
        V1 = 0
        I1 = 0
    else:
        V1 = V
        I1 = i

    de = (i - I1) / (V - V1) + (i / V)

    if de > 0:
        D += 0.05
    elif de < 0:
        D -= 0.05

    V1 = V
    I1 = i

    return D # Return the updated duty cycle
```

上述代码可以根据给定的输入电压和电流进行调整，以便更好地进行跟踪。

###### 9.3.2.2 扰动观察法

图9.16显示了扰动观察法算法的流程图。

扰动观察法（P&O）技术基于通过增加电压 $\Delta V$ 来扰动系统，并观察其对阵列输出功率的影响。如果功率差为正，则增加电压；如果功率差为负，则减小电压。由于 $\Delta V$ 恒定，即使在达到稳态后，系统也面临高振荡。已经提出了许多改进措施来减少振荡并使其在稳态附近减弱。然而，与电导增量法相比，扰动观察法的优点是复杂度较低，但其鲁棒性不如电导增量法。

![图 9.16. 粒子群优化（PSO）的流程图。](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_241_0.png)

## P&O 示例代码：

```python
i = 0 # 初始化迭代计数器

def MPPT(V, i, D):
    global i # 使用全局变量 i

    i += 1 # 迭代计数器递增

    p = V * i # 计算功率

    if i == 1:
        P1 = 0
    else:
        P1 = V1 * I1 # 计算前一次功率

    de = p - P1

    if p > P1:
        if V > V1:
            V -= 0.05
        else:
            V += 0.05
    elif p < P1:
        if V > V1:
            V -= 0.05
        else:
            V += 0.05

    V1 = V
    I1 = i

    return V # 返回更新后的电压
```

###### 9.3.2.3 爬山法

爬山法因其简单性而成为应用最广泛的MPPT技术之一。它采用基于直接占空比控制的算法：如果功率增加，则持续减小占空比；如果功率减小，则增大占空比。其概念与扰动观察法相似，但输出的是直接占空比，而扰动观察法采用间接控制策略（先获得电压响应，再转换为占空比）。

## 爬山法的Python代码：

```python
i = 0  # 初始化迭代计数器

def MPPT(V, i, D):
    global i, P1  # 使用全局变量 i 和 P1

    i += 1  # 迭代计数器递增

    p = V * i  # 计算功率

    if i == 1:
        P1 = 0

    de = p - P1

    if p > P1:
        D -= 0.05
    elif p < P1:
        D += 0.05

    P1 = p

    return D  # 返回更新后的占空比
```

#### 9.4 MPPT的挑战

使用最大功率点跟踪器可以使光伏系统在负载波动下始终工作在最大功率点。然而，光伏系统的发电量也深受两个环境条件的影响，即温度和辐照度（如前一节所述）。为了使光伏阵列高效、最优地利用太阳能，这些环境条件最好是可预测的；然而，环境条件在一天中持续波动，因此这些参数也不是固定的，全天都在变化。这就要求MPPT控制器必须能够持续跟踪最大功率点，以应对可能周期性发生的环境变化。

MPPT相关的三个主要挑战：

- (i) 环境温度的变化
- (ii) 辐照度水平的动态变化
- (iii) 光伏面板的部分遮蔽

##### 9.4.1 温度和辐照度的动态变化

环境温度和辐照度的动态和突变（挑战(i)和(ii)）在日常中相当常见。温度水平可能在一天中持续变化。红外辐射的变化在一天中也相当频繁，且整个光伏系统接收到的红外辐射量很可能周期性甚至持续性地变化。这些变化会改变最大功率工作点。传统的最大功率点控制器由于持续跟踪光伏系统的电压和电流，能够在挑战(i)和(ii)期间成功跟踪最大功率点。然而，它们可能需要大幅振荡才能找到新的最大功率点。对传统方法进行的改进，如改进的电导增量法、改进的扰动观察法等，已显著减少了振荡时间。

##### 9.4.2 部分遮蔽及其挑战

第三个挑战是部分遮蔽，本小节将对此进行讨论。与云层引起的均匀辐照度变化不同，这里，串联连接的光伏组件由于邻近建筑物、树木的阴影，或光伏面板上的灰尘积累，甚至云层的影响，接收到不均匀的太阳辐射。因此，某些光伏组件可能被遮蔽，导致其产生的电流少于其他光伏面板。这就造成了光伏组件间的电流不匹配。在串联连接的光伏组件中，这会带来危险，因为所有光伏面板都充当电流源，将不同数值的电流源串联连接会导致面板电流不匹配，从而增加发热并在被遮蔽的面板（接收到的辐照度相对低于光伏系统其余部分的面板）上产生热点。为了防止这种情况，所有光伏面板都并联了一个旁路二极管，该二极管在正常条件下通常处于开路状态，但在遮蔽条件下，它会在面板两端形成短路，产生的电流少于光伏阵列的其余部分，从而防止热点产生和光伏面板充当负载。虽然这解决了一个问题，但也带来了另一个挑战：$n$个串联连接的光伏组件，每个面板可能接收到不同的辐照度，可能会在$I-V$曲线上表现出$n$个阶梯；因此，可能存在$n$个多个最大功率点，其中只有一个全局最大值。

在这些部分遮蔽情况下，全局最大峰值可能位于任何位置；因此，需要对$I-V$曲线进行完整扫描。然而，大多数传统技术都容易陷入局部最大值，这可能导致巨大的功率损失。

##### 9.4.3 MPPT的要求

一个理想的MPPT跟踪器应具备以下能力。

- (a) 应具备区分均匀/动态系统和部分遮蔽系统的机制。
- (b) 应能在均匀和动态变化的天气条件下瞬时跟踪最大功率点。
- (c) 应能在各种部分遮蔽模式下搜索全局最大值。
- (d) 应具有稳健的跟踪速度。
- (e) 应在可接受的误差范围内捕获全局最大值。
- (f) 硬件要求应可行。
- (g) 应具有系统独立性。
- (h) 跟踪最大功率点时的振荡应最小化，稳态振荡应在可容忍的限度内。

经过改进的传统方法能够以合理的精度跟踪动态变化的环境条件；然而，在部分遮蔽情况下可能会跟踪失败。因此，近年来提出了许多非常规方法来解决光伏系统的部分遮蔽问题。接下来的几节将讨论近年来提出的各种MPPT技术，以解决部分遮蔽问题。

#### 9.5 软计算方法

软计算是一种利用不精确输入、不确定性以及基于部分真理的推理来得出输出的概念，与硬计算相比，后者对不精确性的容忍度较低，并基于精确算法工作。软计算技术试图模仿人类大脑在不精确和不确定环境条件下的决策能力（Dileep and Singh 2017）。由于这些技术能够处理不精确性、非线性，并在有限数据下工作以产生令人满意的结果，它们引起了研究人员的极大兴趣。

##### 9.5.1 模糊逻辑

模糊逻辑具有处理非线性函数和不精确输入的优势。模糊逻辑控制可分为四种类型：模糊化、模糊推理、聚合和解模糊化。模糊化涉及使用隶属函数将清晰输入映射到模糊子集。隶属函数描述了特定值对语言变量的隶属程度。模糊化的目的是将值转换为语言变量。

下一步涉及推理系统。推理包含表示各种语言变量的if-else规则。基于这些规则/陈述的真假，创建一个模糊集的输出。结合多个规则以确保转换效率。制定这些规则需要系统知识。聚合的下一步涉及将所有规则的所有模糊集输出合并为一个模糊集。最后，解模糊化阶段是将模糊集转换为清晰输出。

模糊系统已被用于在动态变化和部分遮蔽情况下跟踪最大功率点。Al-Majidi等人（2018）改进了模糊逻辑（FL）-MPPT以跟踪最大功率点

##### 9.5.2 人工神经网络

人工神经网络是一种基于人类神经系统的软计算方法。其独特之处在于能够从经验中学习。由于它能够处理非线性系统并具备可训练性，因此变得广受欢迎。人工神经网络主要由三个单元组成：输入层、隐藏层和输出层。其结构如图9.21所示。首先，将输入数据集迭代地送入人工神经网络进行训练。训练过程涉及调整神经元的权重，使得输入能够产生期望的已知输出。这个被称为“epoch”（epoch指整个数据集被送入训练的次数）的迭代过程会持续进行，直到神经元调整权重使得产生的输出与期望的已知输出之间的误差足够低。然后进行在线测试，将人工神经网络加入系统以测试其效率。通常，人工神经网络的输入是电压和电流，或温度和辐照度，同时每个隐藏层都会接收一个偏置值，而输出通常是参考电压或期望的占空比。更多的隐藏层可以提高结果的精度，而较少的层则可能加快计算速度并更快地产生输出。尽管更多的人工神经网络层能够提高精度并降低稳态性能（Asiful Islam 和 Ashfanoor Kabir 2011），但在天气条件快速变化时，其计算时间比隐藏层较少的网络更长。因此，为了使人人工神经网络性能良好，需要对其进行优化。优化人工神经网络指的是确定：

- (a) 最优层数，
- (b) 激活函数，
- (c) 训练算法，
- (d) 以及学习率。

已有多篇论文将人工神经网络应用于寻找最大功率点。在 Duman *等人* (2018) 的研究中，使用了基于模糊逻辑的混合粒子群优化和引力搜索算法（FPSOGSA）来优化人工神经网络。FPSOGSA 结合了粒子群优化捕捉全局最大值的能力和引力搜索算法跟踪局部最优的能力。模糊逻辑用于将最大速度（此处指占空比的变化）限制在一个上限阈值内。该方法在不同温度和红外辐射条件下进行了测试，取得了良好结果。在 Messalti *等人* (2017) 的研究中，使用通过扰动观察法获得的数据集训练人工神经网络；而在 Al-Gizi *等人* (2017) 的研究中，数据集是通过 *I*–*V* 和 *P*–*V* 数据集获得的，并用于训练模糊逻辑控制器。

在 El-Helw *等人* (2017) 的研究中，人工神经网络与一种传统最大功率点方法结合使用。此处，人工神经网络通过估计边界电压（El-Helw *等人* 2017）来检测局部遮荫下的最大功率点区域，而传统技术则用于精确检测全局最大值。大约使用了17,000个数据集来训练神经网络，这些数据集是通过传统技术获得的。所设计的神经网络具有由四个神经元组成的输入层、一个由180个神经元组成的隐藏层以及具有两个神经元的输出层。该算法在各种部分遮荫条件下表现出良好的跟踪能力。结果表明，其跟踪效率优于普通的传统算法。

在 Kota 和 Bhukya (2019) 的研究中，人工神经网络用于寻找遮荫模式，并使用查找表来精确定位与遮荫模式对应的全局最大功率点；而在 Chen 和 Wang (2019) 的研究中，作者在电导增量法中实现了序贯蒙特卡洛方法，并设计了一个人工神经网络，以在部分遮荫期间为序贯蒙特卡洛电导增量法提供更好的引导。

也存在一些研究，其中人工神经网络并非用作主控制器，而是用于优化主控制逻辑（如模糊逻辑、扰动观察法）以产生期望的输出（El-Helw *等人* 2017）。

尽管人工神经网络由于能够处理光伏系统的非线性特性，是应对天气突变的优秀最大功率点控制器，但其训练时间可能长达数月甚至数年才能完全训练完成。尽管一些研究人员声称即使在部分遮荫下也能成功跟踪最大功率点，但神经网络本身并无内在机制来区分部分遮荫和均匀变化的天气条件；此外，部分遮荫是一种动态诱发的现象，人工神经网络不易学习。而且，由于人工神经网络是针对特定类型的系统进行训练的，因此它依赖于系统。用于计算部分遮荫的人工神经网络混合方法也依赖于系统（即，如果未来同一系统规模扩大，人工神经网络将需要重新训练）。因此，其主要缺点——无法区分部分遮荫和均匀天气波动、系统依赖性以及硬件实现成本高——使得人工神经网络在部分遮荫条件下进行最大功率点跟踪时不太受青睐。

##### 9.5.3 自适应神经模糊推理系统

自适应神经模糊推理系统是一种结合了模糊推理系统（具有基于规则的系统）和神经网络（具有从经验中学习的能力）优势的控制器。因此，自适应神经模糊推理系统为模糊系统提供了学习能力，其中人工神经网络用于训练模糊系统处理各种规则。模糊系统的最大缺点是需要具备专家知识的人员来制定由人工神经网络处理的规则。因此，自适应神经模糊推理系统充当了一个鲁棒的控制器。所以，自适应神经模糊推理系统也是最大功率点跟踪的一个热门候选方案。

Kharb *等人* (2014) 是早期将自适应神经模糊推理系统应用于最大功率点跟踪的研究之一，其中温度和辐照度作为输入，采用最小二乘法与反向传播相结合的混合优化策略进行训练。Amara *等人* (2018) 使用来自不同光伏阵列的信息来训练系统，结果显示其跟踪速度优于扰动观察法。Priyadarshi *等人* (2020) 使用了一种自适应神经模糊推理系统模型，其中由于粒子群优化结构简单且鲁棒性强，采用其对自适应神经模糊推理系统进行训练和优化。从光伏阵列提取的最大功率随后通过空间矢量调制和滞环电流控制器（结合了空间矢量调制和滞环电流控制器的优势）馈入电网。与 Kharb *等人* (2014) 提出的最小二乘法和反向传播方法相比，粒子群优化提供了更好的优化效果。逆变后的交流输出经过EE519标准测试，被证明是可靠的。Pachaivannan *等人* (2021) 实现了自适应神经模糊推理系统与拥挤植物高度优化的混合方法。自适应神经模糊推理系统用于估计全局最大功率点，第二阶段结合拥挤植物高度优化用于精确跟踪全局最大功率点。

研究发现，自适应神经模糊推理系统在红外辐射水平快速变化时具有很高的最大功率点跟踪速度，但它也面临与人工神经网络相同的问题，即依赖于系统且无法区分快速变化的天气条件和部分遮荫条件。已提出一些混合自适应神经模糊推理系统来解决部分遮荫问题；然而，它们尚未得到实验验证。

##### 9.5.4 极限学习机制

极限学习是一种前馈人工神经网络，用于聚类、回归和增强特征学习。Behera 和 Saikia (2020) 实现了基于可变梯度上升和PI分数阶积分器的极限学习用于最大功率点跟踪。PI分数阶积分器通过松鼠搜索算法进行优化。结果显示，与PI-扰动观察法和扰动观察法相比，其跟踪速度更优。

##### 9.5.5 极值搜索控制

极值搜索控制（ESC）基于自适应控制（无需系统知识）和搜索，后者是基于随机特征寻找极值点。Bizon（2016）使用了一种需要更高迭代次数才能收敛的传统ESC方法；而一种改进的基于ESC的方法，如Elnosh等人（2014）所提出的，为跟踪最大功率点（MPP）提供了更高的收敛速度。

##### 9.5.6 强化学习

强化学习是机器学习的一个分支，本质上处理的是序贯决策问题。强化学习（RL）基于这样一个原则：可以通过训练使智能体获得新的特性。这种训练基于对智能体表现良好给予奖励，对表现不佳给予惩罚。RL是一种无监督学习过程，而最大功率点跟踪（MPPT）被标记为一个马尔可夫决策过程。RL的三个功能是状态空间、动作空间和奖励函数。

RL的挑战在于：
- (a) 仅能在离散化环境中工作的能力，
- (b) 因离散化导致的数据损失，
- (c) 以及更大的时间需求。

###### 9.5.6.1 深度强化学习

深度强化学习结合了深度神经网络和强化学习的优势。Chou等人（2020）为光伏系统（PSCs）实现了一种基于MPPT的深度Q网络。然而，深度Q优化在离散系统中工作时也存在局限性。

Avila等人（2020）提出了一种在连续状态动作域中的深度强化学习方法。结果显示其具有快速且准确的跟踪能力。

###### 9.5.6.2 模因强化学习

模因强化学习将强化学习的搜索能力与模因结构相结合，以增强搜索效果。Zhang等人（2019）在MPPT中实现了模因强化学习，结果显示其跟踪能力优于许多其他元启发式技术。

##### 9.5.7 贝叶斯网络

贝叶斯网络是一种概率图模型，它根据变量间的条件依赖关系进行映射（Friedman等人，1997）。它可以被视为无监督学习。在Keyrouz和Georges（2011）的研究中，贝叶斯网络被用于映射两种流行的网络MPP方法，即电导增量法（INC）和粒子群优化（PSO）。它将包含20个串联光伏板的系统划分为两组，每组十个光伏板。对于前十个光伏板，使用INC寻找MPP，而剩余的十个光伏板使用PSO计算MPPT。两组的所有属性都是条件独立的。然后，使用贝叶斯网络来寻找两组光伏板之间的相似性。例如，如果第一组中的某个光伏板与另一组中的任何光伏板具有相同的输出，那么根据依赖关系，它们将被融合。对于输出相似的光伏板，赋予融合值1；对于输出不相似的，则赋予0。根据条件概率，确定对应于最优值的节点（表9.1）。

#### 9.6 元启发式技术

元启发式技术是尝试迭代优化给定解的算法，尽管有时可能无法达到最优解。当解析技术无法收敛到解，或者不存在寻找解的精确算法时（Parejo等人，2012），会使用这些技术。这些技术通常是系统无关的（即不需要系统知识）。用于在部分遮挡条件下寻找光伏系统MPP的元启发式技术分为四类：
- (a) 进化算法
- (b) 群体智能
- (c) 基于数学和物理的方法
- (d) 基于社会学的方法

##### 9.6.1 群体智能

群体智能的灵感来源于自然界，例如鸟群或昆虫群的聚集行为，以及鸟类和昆虫寻找最佳食物来源等（Kar，2016）。这种搜索的底层方面是利用群体智能的能力。群体智能指的是群体或集体的智能大于个体智能总和的概念。这是通过所有个体昆虫或鸟随机探索最佳解决方案，并结合它们之间关于各自经验的信息交流来实现的，这有助于群体识别出最佳解决方案。生物启发的元启发式技术试图模仿这些自然发生的现象，并将其作为算法来实现，以解决多目标函数的优化问题。这些技术从随机初始化粒子/智能体开始，每个粒子代表群体中的一只鸟或昆虫。每个粒子代表潜在的解决方案候选者。然后，通过群体智能，这些粒子迭代地尝试优化目标函数。它们有更高的概率不会陷入局部最大值，并找到全局最大值。这些优化技术可用于解决光伏阵列的部分遮挡问题。它们将部分遮挡条件（PSC）视为一个优化问题，使用许多粒子作为寻找最大光伏阵列功率的手段，该功率作为适应度函数，而电压/占空比是优化变量。寻找最大功率被设定为目标。粒子利用群体智能随机扫描整个$I-V$曲线以搜索最大功率。经过几次迭代，当满足收敛准则时，即认为找到了全局最大值。

###### 9.6.1.1 粒子群优化

粒子群优化（PSO）是一种基于群体智能的元启发式算法，其灵感来源于鸟群的运动或鸟类和昆虫寻找食物的行为（Eberhart和Kennedy，1995）。在算法开始时，随机初始化一群粒子（每个粒子由搜索空间中的一个坐标表示）。每个粒子试图搜索适应度函数的全局最大值。这里，适应度函数是光伏板功率，优化变量是占空比。最初，粒子向随机方向移动。在后续迭代中，粒子速度受到其自身最佳位置（称为认知因子）以及整个群体全局最佳位置（社会因子）的影响。

$V_i^{k+1} = w \times V_i^k + C_1 r_1 (P_{besti} - x_i^k) + C_2 r_2 (G_{best} - x_i^k)$ (9.10)

$x_i^{k+1} = x_i^k + V_i^{k+1}$。 (9.11)

公式（9.10）和（9.11）表示粒子在第$k$次迭代（由上标$k$表示）中在第$i$维（由下标$i$表示）的速度和位置更新。$w$指惯性权重，$C_1$和$C_2$是加速常数，$r1$和$r2$是[0,1]范围内的随机值。$P_{besti}$代表粒子的个体最佳值，$G_{best}$指全局最佳值。在$P-V$曲线中，搜索被限制在一维。开始时，占空比的优化变量被发送到功率转换器，获得相应的光伏功率。现在，群体中的最佳功率值被设定为全局最佳值，每个占空比对应的功率被存储为个体最佳值。在后续迭代中，这些值不断更新。经过几次迭代，粒子向全局最佳值收敛。下面提供示例代码以解释寻找二维目标函数全局最大值的PSO算法。

表9.1. 本文讨论的各种软计算技术的比较分析。

| 编号 | 软计算方法 | 系统依赖性 | 光伏部分遮挡检测 | 系统响应 | 硬件成本 | 算法复杂度 | 所需数字控制器 |
|---|---|---|---|---|---|---|---|
| 1. | 模糊逻辑（FL） | 是 | 独立系统：否<br>混合系统：是 | 快 | 中等 | 中等 | 精简指令集计算机（RISC）微控制器（PIC 16F872，PIC 16C74等） |
| 2. | 人工神经网络（ANN） | 是 | 独立系统：否<br>混合系统：是 | 非常快 | 昂贵 | 复杂 | 高端DSP控制器 |
| 3. | 自适应神经模糊推理系统（ANFIS） | 是 | 独立系统：否<br>混合系统：是 | 非常快 | 昂贵 | 复杂 | 数字信号处理（DSP）控制器（dSpace） |
| 4. | 贝叶斯网络 | 否 | 是 | 非常快 | 昂贵 | 复杂 | 需要多个DSP |
| 5. | 极限学习机制 | 是 | 独立系统：否<br>混合系统：是 | 非常快 | 昂贵 | 复杂 | 高端DSP控制器 |
| 6. | 极值搜索控制（ESC） | 否 | 是 | 快 | 尚未在硬件中实现 | 复杂 | 控制器未指定 |
| 7. | 强化学习（深度与模因） | 否 | 是 | 非常快 | 尚未在硬件中实现 | 复杂 | 控制器未指定 |

## PSO 示例 Python 代码：

```python
import numpy as np

# Define the fitness function to be optimized (modify this for your specific problem)
def fitness_function(x):
    return x**2  # Example: Minimize the square of the input

# Define PSO parameters
num_particles = 30
num_dimensions = 1
max_iterations = 100
c1 = 2.0  # Cognitive parameter
c2 = 2.0  # Social parameter
w = 0.7   # Inertia weight

# Initialize particle positions and velocities
positions = np.random.uniform(-10, 10, (num_particles, num_dimensions))
velocities = np.random.uniform(-1, 1, (num_particles, num_dimensions))
personal_best_positions = positions.copy()
personal_best_values = np.array([fitness_function(x) for x in positions])
global_best_position = positions[np.argmin(personal_best_values)]
global_best_value = np.min(personal_best_values)

# PSO main loop
for iteration in range(max_iterations):
    for i in range(num_particles):
        # Update velocity
        r1, r2 = np.random.rand(), np.random.rand()
        cognitive_component = c1 * r1 * (personal_best_positions[i] - positions[i])
        social_component = c2 * r2 * (global_best_position - positions[i])
        velocities[i] = w * velocities[i] + cognitive_component + social_component

        # Update position
        positions[i] += velocities[i]

        # Update personal best
        current_value = fitness_function(positions[i])
        if current_value < personal_best_values[i]:
            personal_best_values[i] = current_value
            personal_best_positions[i] = positions[i]

        # Update global best
        if current_value < global_best_value:
            global_best_value = current_value
            global_best_position = positions[i]

# Print the best solution found
print("Global Best Solution:", global_best_position)
print("Global Best Value:", global_best_value)
```

## PSO 的收敛性分析：

关于参数对 PSO 收敛性影响的研究已有很多；这些研究统称为 PSO 的收敛性分析（Shi and Eberhart 1998, Eberhart and Shi 2000, Clerc and Kennedy 2002, Trelea 2003, Zheng et al 2003, Mendes et al 2004, Zhan et al 2009, Hu et al 2019）。这些研究的主要观察结果是参数需要在一定范围内取值才能实现收敛。令 $C1 + C2 = \phi$，惯性权重用 $w$ 表示。研究证明，当惯性权重值在 [0.4, 0.9] 范围内，且对应的 $\phi$ 值在 [3, 4.1] 范围内时，可获得最佳收敛效果。对于惯性权重的值，可以从图（如图 9.25 所示）中找到对应的 $\phi$ 值。Hu et al (2019) 表明，当参数值接近收敛边界时，收敛性会降低。因此，不建议在收敛边界附近操作。$w$ 对收敛性的影响很大。Shi and Eberhart (1998) 将惯性权重从 0.9 线性递减至 0.4，并证明了更高的效率，即在初始探索阶段，增加随机性以扩大探索区域，而在后期的开发阶段，$w$ 几乎设置为 0.4（通过线性递减）。在 Zhan et al (2009) 中，提出了一种自适应调整 $\phi$ 和 $w$ 权重的方法，其中权重根据搜索所处的状态进行自适应调整。标准 PSO 的缺点是：

- (i) 跟踪过程中存在过度振荡
- (ii) 无法跟踪后续的振荡。

问题 (i) 主要是因为在探索阶段，所有包含占空比的随机粒子都被发送到转换器以寻找功率。由于随机占空比在振荡中被发送到那里，随着粒子收敛，振荡会减小。因此，通常的做法是仅在部分遮挡或动态变化的天气条件下触发 PSO，并在实现收敛后恢复到任何其他混合系统（通常是任何传统技术）；这应该能将振荡减少到稳态。问题 (ii) 是因为在部分遮挡中找到全局最大值后，所有粒子的速度都达到一个低值（几乎为零），对于后续的部分遮挡，粒子分散不存在，从而导致无法探索新的全局最大值。因此，提出了许多对 PSO 的改进，使其在部分遮挡下跟踪 MPP 更加可行。本文回顾了 PSO 的一些精选工作。在 Ishaque et al (2012) 中，提出了一种用于光伏系统的改进 PSO，其中 PSO 具有明确的初始化和粒子分散机制。在初始遮挡期间，PSO 检测到部分遮挡并初始化占空比，PSO 能够捕获全局最大值。对于后续的部分遮挡，使用以下两个方程进行分散：

$$d_{\text{new}} = d_{\text{old}} - \frac{1}{k_1}(P_{\text{old,MPP}} - P_{\text{MPP}})$$

$$d_i^k = \{d_1 - k_2, d_2, d_3 + k_2\}.$$

(9.12)
(9.13)

方程 (9.12) 根据辐照度的变化改变占空比，方程 (9.13) 在当前全局最优值（当前全局最优值由 $d_2$ 表示）之外扰动占空比。所提出的系统在硬件中实现以测试其效率。在部分遮挡和动态变化的天气条件下，跟踪效率为 99%。然而，$k_1$ 的计算需要系统知识。在 Ishaque and Salam (2013) 中，提出了一种改进的 PSO，减少了随机参数 $\phi$ 的影响。这使得系统更具确定性，只需调整 $w$。所提出的系统能够在 PSC 期间准确跟踪 MPP。在 Hu *et al* (2019) 中，与 Ishaque and Salam (2013) 相比，控制参数 $w$ 得到了进一步的微调。在 Ishaque and Salam (2013) 中，惯性权重在整个程序中是恒定的，而在 Hu *et al* (2019) 中，它从探索阶段的 0.9（以帮助探索大区域）线性递减到开发阶段的 0.4（需要收敛到全局峰值）。Ji *et al* (2020) 基于粒子跳跃，其中每个粒子被分配一个特定的搜索空间，如果搜索空间结束，则粒子跳转到具有 GMPP 的空间。Alshareef *et al* (2019) 提出了一种加速 PSO，其中使用从 P&O 方法获得的输出来加速 PSO。Hayder *et al* (2020) 实现了一种基于最优参数选择的改进 PSO 方法，与标准 PSO 相比产生了更好的结果。

## 混合 PSO：

混合 PSO 也日益流行，因为一些算法具有互补的工作方式，结合后可以相互协助，平稳地搜索 GMPP。混合算法通常涉及两个算法合并以寻找全局峰值，或者是一种混合方式，可能涉及 PSO 在部分遮挡期间进行搜索，并在任何其他技术收敛后，对找到的全局最大值进行微调。一些混合算法还涉及使用特定算法来优化 PSO 的搜索，例如 Juang (2004)。在 Kermadi *et al* (2019) 中，一种称为跳过搜索判断（SSJ）的流行方法与 PSO 相结合。SSJ 方法是一种改进的电导增量法，它基于判断，在 $I-V$ 曲线中跳过一些搜索空间，并搜索剩余的 $I-V$ 曲线。SSJ 具有不会陷入局部最大值的能力。PSO 与 SSJ 融合使用，其中所有粒子的搜索空间是固定的，并进行搜索。如果粒子在搜索过程中进入另一个粒子的预定义搜索区域，则两个粒子合并。结果表明，这比标准 SSJ 具有更快的速度。在 Ji *et al* (2020) 中，使用高斯 PSO 和新型模拟退火的混合方法来跟踪 MPP。结果表明，与基本 PSO 相比，具有优越的跟踪性能。Li *et al* (2019) 实现了 PSO 和整体分布的混合，其中整体分布用于限制搜索空间，PSO 用于搜索 GMPP。Farh *et al* (2018) 是另一种混合 PSO-FLC，其中 PSO 用于处理部分或动态遮挡，收敛后控制权交给 FLC，在稳态下对全局最大点进行微调。本节讨论的所有 PSO 方法的总结见表 9.2。

###### 9.6.1.2 蚁群优化

蚁群优化基于蚂蚁在寻找最佳食物源时的群体智能。最初，蚂蚁以随机方式移动寻找食物。在移动过程中，蚂蚁会留下由信息素组成的化学踪迹。信息素会随时间蒸发，因此从蚁巢到最佳食物源的最短路径上信息素浓度最高，所有蚂蚁都会单向地跟随这条路径。蚁群优化通过算法模拟了这一概念。使用解档案来表示一个解。信息素更新方程确保粒子不会陷入局部最大值。因此，信息素本质上是蚂蚁在寻找最佳解决方案时的通信工具。信息素分泌量与蚂蚁行进的距离成反比。信息素分泌方程由公式 (9.14) 和 (9.15) 给出：

$$\Delta\tau_{i,j}^k = \frac{1}{L_k} \quad k^{\text{th}} \text{ ant travels on edge } i, j \quad (9.14)$$
$$=0, \quad \text{otherwise} \quad (9.15)$$
$$\tau_{i,j}^k = (1 - \rho)\tau_{i,j} + \sum_{k=1}^{m} \Delta\tau_{i,j}^k. \quad (9.16)$$

信息素更新如公式 (9.16) 所示。为了考虑蒸发效应，在公式 (9.16) 中添加了另一项 $(1-\rho)$，其中 $\rho = 0$ 表示无蒸发，$\rho = 1$ 表示完全蒸发。$\rho$ 的值在 [0,1] 之间选择。蚂蚁在下一次迭代中行进的概率路径由公式 (9.17) 给出。在最大功率点跟踪中，蚂蚁被假定为智能体，寻找最大光伏功率被设定为目标；在它们的踪迹中会留下信息素，并且根据找到的功率值来决定留下的信息素踪迹的量。Sahoo 等人 (2017) 实现了蚁群优化来实现最大功率点跟踪，并在后续迭代中更新信息素。

$$P_{i,j} = \frac{(\tau_{i,j})^\alpha.(\eta_{i,j})^\beta}{\sum((\tau_{i,j})^\alpha.(\eta_{i,j})^\beta)} \quad \text{where, } \eta_{i,j} = \frac{1}{L_{i,j}}, \alpha, \beta-\text{influence factor.} \quad (9.17)$$

Titri 等人 (2017) 提出了一种新的蚁群优化信息素更新策略；结果表明，在部分遮荫条件下，其跟踪最大功率点的效率高于 Sahoo 等人 (2017)。蚁群优化也用于其他控制器的优化。例如，在 Besheer 和 Adly (2012) 的研究中，蚁群优化用于优化用于最大功率点跟踪的 PI 控制器。这里，蚁群优化调整 PI 控制器的值，以正确调整 $K_P$ 和 $K_I$ 值。

###### 9.6.1.3 灰狼优化

灰狼优化基于狼群捕猎猎物的行为。狼通常以群体生活并遵循社会等级制度 (Mirjalili 等人 2014)。狼群的首领被称为 $\alpha$。其下属被标记为 $\beta$。其次是等级较低的 $\delta$，然后是支配性最弱的 $w$。$w$ 本质上是 $\alpha$、$\beta$ 和 $\delta$ 的下属。灰狼优化在优化中实现了这一点，其中 $\alpha$ 代表最佳解决方案。狼的攻击行为由以下方程表示：

$$\vec{D} = | \vec{C} \cdot x_p(t) - \overline{x_p}(t) |$$ (9.18)

$$\overline{x}(t + 1) = \overline{x_p}(t) - \vec{A} \cdot \vec{D}.$$ (9.19)

t-当前迭代，D, A, C-系数向量，$x_p$-猎物的位置向量，x-灰狼的位置向量，向量 $\vec{A}$ 和 $\vec{C}$ 使用以下方程计算：

$$\vec{A} = 2\vec{a} \cdot \vec{r_1} - \vec{a}$$ (9.20)

$$\vec{C} = 2 \cdot \vec{r_2}$$ (9.21)

其中 a-线性递减从 2 到 0，r1,r2-随机向量在 [0,1] 之间。在 Mohanty 等人 (2016) 的研究中，设计了使用灰狼优化的最大功率点控制。与 Ishaque 等人 (2012) 相比，所提出的系统显示出更快的向最大功率点收敛、更准确地捕获最大功率点以及在最大功率点周围更小的振荡。Mohanty 等人 (2017) 进一步改进了 Mohanty 等人 (2016) 的最大功率点控制。所提出的系统是灰狼优化和扰动观察法的混合，其中灰狼优化用作离线跟踪全局最大功率点，扰动观察法用作在线跟踪全局最大功率点。结果表明，与 Mohanty 等人 (2016) 相比，改进的方法收敛更快。Tjahjono 等人 (2020) 使用改进的 alpha 更新修改了灰狼优化，导致跟踪时间更长。Guo 等人 (2020) 提出并实现了一种灰狼优化，其收敛基于正切三角函数的非线性因子。所提出的系统使用升压全桥隔离转换器实现。该算法与扰动观察法、人工蜂群算法、加权樽海鞘群算法、SSA-PSO 和灰狼优化进行了比较。该算法显示出比其他算法更高的跟踪速度。

###### 9.6.1.4 布谷鸟搜索

布谷鸟搜索基于巢寄生行为。布谷鸟试图将蛋产在其他鸟的巢中。然而，宿主鸟可能会发现蛋来自不同的鸟，如果出现这种情况，宿主鸟可能会扔掉蛋或完全放弃巢。因此，为了最小化这种可能性，理论上认为布谷鸟已经进化，使其蛋在形状、大小和颜色上模仿宿主蛋。布谷鸟搜索基于上述逻辑。布谷鸟搜索有三条规则：

- (i) 通过莱维飞行随机选择产蛋的巢，
- (ii) 根据蛋的质量，最佳巢被保留到下一次迭代，
- (iii) 以及蛋被宿主鸟发现并丢弃的概率，即 $P_a$。$P_a$ 属于 [0,1] 的范围。

巢的随机选择由莱维飞行决定。莱维分布由下式给出：

$$Levy(\lambda) = t^{-\lambda} 1 < \lambda < 3.$$ (9.22)

更新方程为：

$X_i^{t+1} = X_i^t + a \oplus \text{levy}(\lambda)$

其中 $X_i^t$ 是当前位置，$a \oplus \text{levy}(\lambda)$ 是转移概率，$\oplus$ 表示逐项乘法。Mosaad 等人 (2019) 使用布谷鸟搜索实现了最大功率点跟踪，然后将其与电导增量法和神经网络法进行了比较。所提出的系统比电导增量法和神经网络法都具有更高的跟踪能力。跟踪速度与神经网络相当。Peng 等人 (2018) 提出了一种改进的布谷鸟搜索，其中消除了传统布谷鸟搜索中的随机莱维飞行。该方法仅使用三个粒子进行搜索，并且显示出比传统布谷鸟搜索和 Mohanty 等人 (2016) 更好的跟踪速度。Nugraha 等人 (2019) 是布谷鸟搜索和黄金分割搜索的混合。黄金分割搜索是一种传统的最大功率点跟踪方法，用于在均匀辐照度下跟踪最大功率点。黄金分割搜索最初设置边界区域，在其中迭代地尝试跟踪最大功率点，并且边界区域会缩小以找到最大功率点。

###### 9.6.1.5 蝙蝠算法

蝙蝠算法由 Yang 在 2010 年提出，灵感来源于蝙蝠在黑暗中通过一种称为回声定位的特性进行移动。回声定位是蝙蝠在黑暗中飞行和捕猎所使用的特性。通过回声定位，蝙蝠发出频率范围从 10 kHz（低音）到 200 KHz（高音）的脉冲。这些脉冲在撞击到猎物或其他物体后反射回蝙蝠，蝙蝠分析这些信号以区分猎物或障碍物。蝙蝠算法试图模拟这一特性以用于优化。在初始化时，初始化蝙蝠的数量以及脉冲频率、响度和迭代次数。每次迭代后，脉冲频率会被修改（假设波长恒定）。速度和位置也在每次迭代时更新。更新方程如下：

$f_i = f_{\min} + (f_{\max} - f_{\min})\beta$
$v_i^t = v_i^{t-1} + (x_i^t - x) \times f_i$
$x_i^t = x_i^{t-1} + v_i^t$
$\beta \in [0, 1]$.

全局最佳解存储在 $x$ 中。在当前迭代中选择全局最佳解后，通过使用随机游走选择新的最佳解，如下所示：

$x_{\text{new}} = x_{\text{old}} + \epsilon A^t$

其中 $\epsilon \in [-1, 1]$。随着蝙蝠开始收敛到全局最佳解，脉冲率 ($r_i$) 增加，响度 ($A_i$) 减小。

###### 9.6.1.6 松鼠搜索算法

松鼠搜索算法基于松鼠寻找食物的行为，它们在夏天食用橡子获取能量，然后在冬天储存山核桃以备冬季所需。Fares等人（2021）实现了基于SSA的MPPT，并将其与遗传算法（GA）和粒子群优化（PSO）进行了比较。结果表明，与GA和PSO相比，SSA具有更优的跟踪性能。

###### 9.6.1.7 猫群优化

猫群优化基于一群猫的休息或活动状态，分别由搜索模式和追踪模式表示。搜索模式定义为猫处于休息模式但持续追踪环境的状态，而追踪模式则是猫攻击其猎物/目标的状态。Guo等人（2018）对CSO进行了改进，使其跟踪速度高于标准CSO。

###### 9.6.1.8 蛾焰优化

该模型的灵感来源于蛾子围绕人造光源的螺旋运动。Bouakkaz等人（2020）实现了一个结合分数阶比例积分微分和滑模控制器的蛾焰优化模型。与传统方法相比，所提出的模型表现出更高的跟踪能力。

###### 9.6.1.9 人工蜂群优化

ABC算法的灵感来源于蜜蜂的觅食行为。它具有参数控制少、收敛速度快以及不依赖初始初始化等优点。Benyoucef等人（2015）通过仅控制两个参数实现了一种改进的ABC。所提出的系统与基于PSO的MPPT方法进行了比较，结果表明所提方法具有更优的跟踪性能。应用于DC-DC转换器的占空比更新方程计算如下：

$d_e = d_{\min} + \text{rand}[0, 1](d_{\max} - d_{\min})$ (9.30)

$(d_e)_{\text{new}} = d_e + \psi_e(d_e - d_k)$ (9.31)

其中$d_c$是当前占空比，$d_{\min}$是最小可能占空比，$d_{\max}$是最大可能占空比，$\psi_e$是区间$[-1,1]$内的平均常数。Pilakkat和Kanthalakshmi（2019）基于混合ABC-P&O方法改进了ABC算法。该方法显示出跟踪时间减少，降低了30%。

###### 9.6.1.10 蝴蝶优化算法

蝴蝶优化算法的灵感来源于蝴蝶的交配和食物搜索能力。蝴蝶释放一种气味，其他蝴蝶利用这种气味寻找交配对象。BOA利用这一现象优化光伏MPPT。Aygül等人（2019）将BOA应用于光伏MPPT，结果表明BOA比灰狼优化具有更好的跟踪效率。

###### 9.6.1.11 水母群优化

水母群优化基于一群水母寻找食物和更好运动能力的行为（Mirjalili等人，2017）。Mao等人（2020）提出了一种具有双向Cuk转换器系统的动态非线性$w$因子水母群算法。水母群算法用于最大功率点估计。Mirza等人（2020）基于新型SSO实现了局部阴影条件下的MPPT。所提出的系统与五种不同的流行MPP技术进行了比较，结果表明所提系统性能更优。Premkumar等人（2019）提出了一种基于较少搜索代理和较少迭代次数的SSO，与普通SSO相比。结果表明其跟踪效果优于普通SSO。Wan等人（2019）提出了一种SSO和GWO的混合算法；SSO的领导者群体经过修改并使用GWO重构。该算法与扰动观察法、PSO和水母群算法进行了比较。与其他两种算法相比，该算法显示出更优的跟踪速度。

###### 9.6.1.12 鲸鱼优化

鲸鱼优化的灵感来源于座头鲸捕食的行为（Mirjalili和Lewis，2016）。鲸鱼的捕食方法可以用一个向上螺旋的方法来表示，该方法包括鲸鱼寻找猎物的三个阶段、使用气泡网方法进行攻击以及包围猎物。WO算法因其只需微调一个参数且结构稳健而广受欢迎。每只座头鲸被视为一个潜在的解候选者，猎物则是目标函数。Kumar和Rao（2016）提出并实现了基于WO的MPPT。所提出的系统与GWO和PSO相比，显示出更高的跟踪速度。

###### 9.6.1.13 哈里斯鹰优化

哈里斯鹰优化基于哈里斯鹰协同捕猎猎物的行为；它们使用一种称为“七杀”的技术，即鹰从不同角度攻击猎物，然后汇聚于猎物（Heidari *等人*，2019）。Mansoor *等人*（2020）提出了基于哈里斯鹰的MPPT，结果表明其跟踪效率优于GWO和PSO。

###### 9.6.1.14 萤火虫优化

萤火虫是一种在夜间利用体内生物发光来捕食或进行交配过程的昆虫。萤火虫是雌雄同体生物，因此雄性和雌性会相互吸引。它们光的亮度取决于彼此之间的距离。吸引力可能取决于所发光的亮度。Sundareshwaran *等人*（2014a）在光伏MPPT系统中实现了萤火虫优化，用于跟踪全局峰值。

###### 9.6.1.15 萤火虫优化器

萤火虫优化基于萤火虫收敛到全局最优的自然现象。萤火虫优化器基于萤火虫的行为，萤火虫利用荧光素产生其光芒。亮度取决于目标函数的值和萤火虫的位置。Jin *等人*（2017）的一项文献综述实现了在局部阴影条件下使用萤火虫优化器进行光伏系统的MPPT。结果表明，与扰动观察法和分数开路电压技术方法相比，所提方法具有更优的跟踪性能。

##### 9.6.2 进化算法

进化算法是受达尔文提出的自然进化启发的元启发式技术的一个分类。EA模拟生物进化，涉及突变、重组和自然选择（Câmara，2015）。EA基于适者生存的原则。赋予生物优势的特性被保留并传递给下一代，而较弱的特征被淘汰（Vikhar，2017）。EA试图在计算中模拟这一点，以提高后续迭代的适应度。

###### 9.6.2.1 遗传算法

GA是EA的一个子集，使用交叉和变异作为产生后代的两个参数。在GA中，输入被标记为染色体（染色体的长度需要在开始时指定）。GA在两个算子上运行：交叉和变异，更适应的函数被传递到下一次迭代。通常，GA不被优先用于寻找全局最大功率点，因为其收敛速度慢；相反，它被用于其他方法的优化。在Daraban *等人*（2014）中，GA用于优化扰动观察法，其中扰动观察算法被纳入GA的结构中。所提出的系统能够克服扰动观察法的一个主要缺点，即陷入局部最大值。该系统还显示出比普通GA更好的跟踪速度。在Messai *等人*（2011）中，GA用于优化模糊规则及其隶属函数。

###### 9.6.2.2 差分进化算法

在差分进化算法中，更新通过两个算子进行：变异和交叉。然而，它与遗传算法的不同之处在于，遗传算法利用交叉实现收敛，而差分进化算法则通过变异实现收敛。与其他进化技术一样，差分进化算法从随机种群初始化开始。解通过变异后接交叉进行迭代改进。通过迭代，解收敛到最优值。在每次执行变异和交叉的迭代后，子代与其父向量进行适应度比较，如果子代表现出更好的适应度，则将其带入下一次迭代；否则，保留父向量。通过这种方式，函数的适应度在每次迭代中得到改进，直到找到最优值。差分进化算法的工作原理如图9.29所示，并解释如下。首先，初始化一个种群；然后，从该种群中，一个个体成为目标向量。通过将目标向量与另外两个个体进行变异，得到一个试验向量（下面写的方程用于变异）：

> 试验向量 = 目标向量 + 缩放因子 × （随机选择的向量1 – 随机选择的向量2）。 (9.32)

在变异中，选择一个个体作为父向量。接下来，从种群中随机选择三个与父向量不同的个体，其中一个被标记为目标向量。缩放因子可以随机选择，但通常设置为0.5。通过变异过程（如方程(9.32)所示），得到试验向量。现在下一步涉及交叉，其中对试验向量和目标向量进行随机重组，产生子代。该子代与父向量进行函数适应度检查。子代指的是重组后产生的向量。在父向量和子代中具有更好适应度函数的优化变量被传递到下一代（代指迭代），而适应度函数较弱的则被丢弃。在Taheri等人（2010）的研究中，提出了一种基于差分进化的MPP控制器，并与传统的扰动观察法进行了比较。基于差分进化的MPP控制器具有更高的跟踪效率。Tey等人（2018）提供了一种改进的差分进化算法，与Taheri等人（2010）相比，能够以更高的速度跟踪全局最大功率点。许多混合差分进化方法也被提出。混合差分进化的优势在于两种算法可以互补作用，因此可能比单独使用任何一种算法提供更优越的性能。Kumar等人（2017a）是鲸鱼优化算法和差分进化的混合。差分进化的优化减少了鲸鱼优化算法中过度的螺旋运动，从而帮助鲸鱼优化算法避免陷入局部最大值。Seyedmahmoudian等人（2015）使用了另一种混合优化技术，其中差分进化用于优化粒子群优化算法的参数。粒子群优化算法因其简单的结构和更新方程而被认为是鲁棒的；然而，由于其粒子的随机初始化，它可能会陷入局部最大值。差分进化中存在的随机变异有助于粒子群优化算法的探索过程。

###### 9.6.2.3 花授粉算法

花授粉算法是一种受花授粉启发的元启发式优化算法。由于其参数要求较少且收敛速度足够快，它是一种非常流行的算法。Shang *等人*（2018）使用花授粉算法为光伏组件实现了最大功率点跟踪，并将结果与粒子群优化算法和扰动观察法进行了比较。比较表明，花授粉算法在跟踪全局最大功率点方面的速度高于其他两种算法。

##### 9.6.3 基于数学和物理的方法

这些算法基于一些流行的数学/物理模型。

###### 9.6.3.1 正余弦算法

正余弦算法基于正弦和余弦的三角波进行优化。Chandrasekaran *等人*（2020）实现了一种基于最大功率点跟踪的改进正余弦算法用于光伏组件，并将结果与正余弦算法和粒子群优化算法进行了比较。改进的正余弦算法比正余弦算法和粒子群优化算法提供了更好的跟踪时间。Kumar *等人*（2017b）提出了一种柯西密度与高斯分布函数结合正余弦优化的混合算法。这里柯西密度和高斯分布以互补方式使用，其中柯西密度用于探索，高斯分布有助于开发。系统的额外要求是只需要一个传感器。该方法与灰狼优化算法和拉格朗日插值粒子群优化算法进行了比较，结果表明所提出的系统在各种条件下具有更好的跟踪能力。

###### 9.6.3.2 风驱动优化算法

风驱动优化算法基于风遵循牛顿第二定律的运动。空气粒子被表示为一个潜在的解候选。Abdalla *等人*（2019）在光伏系统中为光伏组件实现了一种风驱动优化技术。该工作将所提出的算法与其他七种流行算法进行了比较，结果表明在阴影条件下跟踪全局最大功率点时，所提出的系统具有优越的跟踪性能。

###### 9.6.3.3 引力搜索算法

引力搜索算法基于牛顿万有引力定律（Rashedi *等人* 2009）。Saha（2016）基于引力搜索为光伏组件实现了最大功率点跟踪。尽管结果显示与粒子群优化算法相比具有更好的跟踪速度，但引力搜索算法的局部搜索能力非常差，陷入局部最大值的可能性很高。Li *等人*（2018）通过修改引力常数变化因子改进了传统的引力搜索算法，所提出的算法与粒子群优化算法和引力搜索算法相比显示出优越的跟踪性能。

##### 9.6.4 基于社会学的方法

这些优化方法受到人类社会行为/习惯的启发。

###### 9.6.4.1 教师学习优化算法

教师学习优化算法基于学校中处理的教学方法。学习分为两个阶段：

- (i) 课堂学习，教师向学生传授知识，
- (ii) 学生之间共享知识。

Rezk和Fathy（2017）在光伏系统中实现了光伏组件在阴影条件下的全局最大功率点跟踪，并将跟踪速度与粒子群优化算法和模糊逻辑控制器进行了比较。所提出的系统表现出比其他两种技术更高的跟踪速度。

###### 9.6.4.2 人类心理优化算法

人类心理优化算法基于一个有抱负的人的心理状态。有抱负的人试图不惜一切代价改进并实现梦想/目标。一个有抱负的人经历的四个阶段可以分为兴奋、自我激励、灵感和经验学习。Kumar等人（2017c）基于人类心理实现了最大功率点跟踪。所提出的系统与扰动观察法和粒子群优化算法的混合以及拉格朗日插值粒子群优化算法的混合进行了比较。结果表明，在跟踪十种不同模式时，所提出的系统比其他两种技术具有更优越的跟踪能力。

###### 9.6.4.3 群体教学算法

群体教学算法基于每个学生都有学习能力，教师的作用是正确识别每个学生的能力，并比学习能力强的学生更关注学习能力差的学生这一理念（Zhang和Jin 2020）。Zafar等人（2020）使用群体教学算法为光伏组件实现了最大功率点跟踪，并将响应与扰动观察法、蜻蜓优化算法、粒子群优化引力搜索和布谷鸟搜索算法进行了比较。结果表明，所提出的系统比其他算法具有更优越的跟踪能力。

#### 9.7 精确算法

本节讨论基于精确算法的光伏组件最大功率点跟踪。精确算法/硬计算方法依赖于准确性和模型。这些算法细分为两类，即：

- (a) 基于数学的算法
- (b) 基于光伏系统特性的算法。

##### 9.7.1 基于数学的算法

###### 9.7.1.1 混沌搜索

混沌虽然与随机性互换使用，但与随机性有根本区别，因为它可以确定性地生成，而随机/随机序列本质上是非确定性的（Salam等人 2013，Dileep和Singh 2017）。因此，由于其明确的定义，混沌搜索比随机搜索具有更优越的搜索能力。

边界。分岔通过逻辑映射实现，由以下两个方程表示：

$$x_{n+1} = \lambda x_n(1 - x_n)$$ (9.33)

$$y_{n+1} = \mu \sin(\pi y_n)$$ (9.34)

其中 $\lambda$ 是控制参数，$x_n$ 在 [0,1] 区间内遍历。

单一的混沌迭代效率不高；因此，在 Zhou *等人* (2011) 的研究中，应用了双载波混沌搜索。这里的混沌变量被定义为待优化的光伏电压。

两个优化方程为：

$$x_i^r = a + x_n(b - a)$$ (9.35)

$$y_i^r = a + \frac{1}{4}(y_n + 2)(b - a).$$ (9.36)

$a$ 和 $b$ 用于定义初始搜索区域的范围。

两个点，$P(Y_2^\circ)$ 和 $P(X_3^\circ)$（见图 9.33），被用作连续迭代搜索的端点/边界点；搜索区域的边界变得越来越小，直到获得收敛。由于混沌搜索是在一个明确界定的边界内进行的，与随机初始化相比，收敛的机会更高，收敛时间更短。

###### 9.7.1.2 三次样条

三次样条是一种样条插值技术，因其能避免龙格现象以及插值的平滑性而广受欢迎。Ostadrahimi 和 Mahmoud (2021) 实现了基于三次样条插值的 MPPT。采样频率在不影响精度的情况下达到最优。Huang *等人* (2018) 提出并实现了一种由 Jaya 算法引导的三次样条。这里，三次样条算法被整合到 Jaya 算法中以获得更好的跟踪速度。所提出的系统与 Jaya 算法和 PSO 进行了比较，结果表明该算法的跟踪性能优于其他两种算法。

###### 9.7.1.3 斐波那契搜索

斐波那契搜索基于斐波那契数列处理 MPPT 跟踪。Ramaprabha *等人* (2012) 实现了一种基于改进斐波那契数列的 MPP，其中每次迭代的搜索空间根据斐波那契数列进行缩减。结果显示，与普通的基于斐波那契的搜索相比，跟踪速度更快。

###### 9.7.1.4 DIRECT 算法

与其他方法不同，DIRECT 方法采用一种确定性方法，仅需调整一个参数，这有助于提高精度。Nguyen 和 Low (2010) 基于 DIRECT 方法实现了 MPP。结果显示，与 P&O 相比，跟踪能力更优。

###### 9.7.1.5 黄金分割搜索

GSS 是一种流行的算法，通过重复迭代搜索在搜索空间内寻找最大值/最小值，每次迭代都会缩小搜索空间。GSS 的优势在于能够以较小的波动收敛到全局最大值。

Khelldoun 等人 (2016) 实现了一种基于 GSS 的 MPPT，其中电压范围不断缩小直至达到 MPP。Agrawal 和 Aware (2012) 实现了一种改进的 GSS，其收敛速度比普通 GSS 更快。

###### 9.7.1.6 分段搜索法

分段搜索法是一种在局部阴影条件下搜索 MPP 的两阶段机制。首先，根据大量仿真结果将 I–V 曲线分割成不同区域。第二阶段在指定区域内搜索全局 MPP。文献中采用此方法跟踪 MPP 的少数研究包括 Liu 等人 (2014) 和 Baimel 等人 (2018)。该方法的优点是结构简单，且 MPP 跟踪时间快。

###### 9.7.1.7 随机搜索法

随机搜索法是一种数值优化算法，不需要优化梯度，因此可应用于非连续、不可微的函数。它基于随机采样与更新采样策略相结合的原理工作 (Andradóttir 2006)。Sundareswaran 等人 (2014b) 使用随机搜索为 PSC 实现了 MPP，并将所提出的系统与 PSO 和两阶段 P&O 进行了评估。所提出的系统在精度和跟踪时间方面提供了优越的性能。

###### 9.7.1.8 模式搜索

广义模式搜索是一种无导数搜索，由 Hooke 和 Jeeves 提出 (Audet 2004)。广义模式搜索分为两种类型：搜索和探测。搜索阶段涉及寻找最优值，探测则指更新网格值 (Javed 等人 2016)。

##### 9.7.2 基于光伏阵列特性的技术

Wang 等人 (2016) 提出了一种用于跟踪 MPPT 的 SSJ 方法。它是一种改进的电导增量法，用于扫描整个 I–V 曲线，而不是传统的会陷入局部最大值的电导增量法。SSJ 的流程图如图 9.34 所示。算法的搜索空间的起始点和结束点被提供给算法，然后算法扫描整个 *I*–*V* 曲线；然而，由于判断该区域是否存在 MPP，它会跳过曲线的某些部分。

Ghasemi *等人* (2018) 通过将 *I*–*V* 曲线近似为恒流源，提出了在局部阴影条件下的 MPPT。所提出的系统将 *I*–*V* 曲线划分为多个子区域，并确定性地找到 GMPP。与其他方法相比，它还有一个优点是不需要大量的数据采样。结果显示了对 PSC 的鲁棒跟踪。Alik 和 Jusoh (2018) 提出了一种能够跟踪 GMPP 的改进 P&O。这里，光伏系统参数与光伏电压和电流一起馈送到控制器。最初，使用 P&O 找到最近的峰值，然后将其与如果没有 PSC 时本应获得的电压（假设为 Vact）进行比较。如果参考电压是所需 Vact 的一半，则假定存在局部阴影，并再次启动 P&O 以跟踪整个 *I*–*V* 阵列（而不是停留在局部最大值；Sellami *等人* 2018）。Javed *等人* (2020) 提出了一种用于搜索整个光伏阵列的改进 P&O。在 Sellami *等人* (2018) 中，整个曲线由 P&O 跟踪，GMPP 由跟踪器计算，而在 Javed *等人* (2020) 中，占空比 Δ*D* 根据系统输入进行调节。Furtado *等人* (2018) 提出了一种基于最大功率梯形的 MPPT，它不包含整个搜索，因此与传统技术相比减少了跟踪时间。

#### 9.8 基于硬件配置的 MPP 方法

本节讨论文献中提出的各种基于硬件的 MPPT 技术。这大致分为两类：

- (a) 基于阵列重构
- (b) 基于电力电子

##### 9.8.1 基于阵列重构的方法

本小节讨论用于缓解局部阴影问题的各种阵列重构技术。基于阵列重构的方法是指战略性地放置和连接光伏阵列，以最小化/消除局部阴影的影响。基于重构的 MPP 主要分为两种类型：静态和动态。静态是指用于最大化发电的固定拓扑，而动态是指电气或物理配置的改变。静态重构技术通常实施起来繁琐且复杂，而动态重构需要大量的传感器和开关，加上复杂的控制算法和较大的安装面积需求。各种流行的阵列重构包括 S-P、全交叉连接 (TCT)、桥接连接 (BL) 和蜂窝连接 (HC)。研究表明，TCT 在 PSC 期间的损耗最小。

在 Yadav *等人* (2017) 中，提出了一种称为幻方拼图配置的新阵列重构，并与传统的阵列重构技术（如 TCT、S-P、BL 和 HC 配置）进行了比较。该算法基于数字放置拼图，其中每行、每列和每条对角线的总和都相同。阵列重构利用了这个算法。结果显示，与 TCT、BL、HC 和 S–P 相比，在 PSC 下具有更好的 GMPP 跟踪结果和更少的功率损耗。

Satpathy *等人* (2019) 提出了一种静态阴影分散物理阵列重定位，以最小化局部阴影期间的功率损耗，其中光伏组件被重新编号，随后根据算法进行连接。

Akrami 和 Pourhossein (2018) 提出了一种功率比较技术，其中最优重构结构由算法决定，该算法比较各种拓扑的 GMPP。Pillai *等人* (2018) 提出了一种无传感器和固定重构方案，其中光伏面板的重定位仅按列进行。计算复杂度最小，且与其他方法相比，劳动力需求更低。所提出的系统与优势方技术、传统 TCT 和 S–P 方案进行了比较。证明所提出的系统优于其他传统电气阵列重构和其他类似的物理重定位方案。

##### 9.8.2 基于电力电子的方法

用于缓解局部阴影问题的电力电子技术通常涉及转换器拓扑或转换器拓扑的组合，以有效处理局部阴影并从光伏系统中提取 MPP。

用于处理局部阴影的基于电力电子的方法大致可分为两类：

- (a) 基于电压/电流均衡
- (b) 基于分布式 MPP

###### 9.8.2.1 基于分布式 MPP 的方法

基于分布式 MPP 的方法已被用于消除 PSC 的影响。在 DMPP 中，不使用集中式控制器来跟踪 MPP，而是使用分布式 MPP 控制器，其基于差分功率处理原理运行。这里，在每个光伏面板（或在某些情况下，每个子模块）上设置一个 MPP 控制器，以使每个面板/模块独立地在最大峰值处运行。

(a) *基于多输入单输出转换器的拓扑*：
基于多输入单输出的拓扑由用于分段光伏模块的多个转换器组成（图 9.36）(Dhople *等人* 2010)。Poshtkouhi 和 Trescases (2011) 使用单个时间交错电感器改进了 MISO，与普通 MISO 转换器相比提供了更好的结果。

(b) *基于微型逆变器的拓扑*：
这种方法消除了对 DC–DC 转换器的使用。一个 DC–AC 逆变器单独安装在每个模块上，使光伏模块产生 MPP 并直接送入电网。De Abreu Mateus *等人* (2018) 提出了一种使用级联 H 桥多电平转换器的分布式 MPPT（如图 9.38 所示）。这种拓扑

###### 9.8.2.2 *基于电压/电流均衡的方法*

人们提出了多种变换器拓扑结构，以减少串联连接的光伏组件之间的电流失配。这些方法统称为电压均衡/功率均衡方法。
这些方法减少了不同组件之间的电流产生失配，并使光伏系统工作在最大功率点。
它们的工作原理类似于典型的电流补偿技术，即未被遮挡的光伏组件的多余电流被传递给被遮挡的组件，以减少电流不平衡。Anjana *等人* (2017) 提出了一种反激式变换器，采用输入串联-输出并联的配置，用作电压均衡的功率变换器。一种非常流行的基于电力电子的电压均衡技术是TEODI。TEODI (Petrone *等人* 2012, Balato *等人* 2015) 是一种功率均衡技术，通过连续扰动输入电压，实现连接在每个光伏组件两端的升压变换器的输出功率均衡。其电路图如图9.40所示。
TEODI需要满足以下条件：

+   (a) $I_{a2} = I_{b2}$
(b) $da = db - \Delta d$

其中 $I_{a2}$ 和 $I_{b2}$ 分别代表升压变换器 $A$ 和 $B$，$da$ 和 $db$ 分别是升压变换器 $A$ 和 $B$ 的占空比，$\Delta d = dV/Vs$。
Balato *等人* (2017) 提出了一种改进的TEODI，它还能够跟踪光伏组件内部的局部遮挡。Sharma 和 Agarwal (2014) 实现了一种基于电流均衡的拓扑结构，使用反激式变换器作为功率接口（图9.41）；与使用近似补偿功率的专用直流-直流变换器MPPT方法相比，该方法显示出更好的结果。
也存在基于电压均衡的MPPT方法，例如 Pragallapati *等人* (2013)（图9.42）。在 Pragallapati *等人* (2013) 中，使用带有单个开关的SEPIC变换器在局部遮挡期间进行电压均衡，结果显示，与仅使用旁路二极管的常规方法相比，效率提高了约37%（表9.3）。

**表9.3.** 本文讨论的基于电力电子的MPP方法总结。

| 序号 | MPPT技术 | 参考文献 | 备注 |
| :--- | :--- | :--- | :--- |
| 1. | 分布式MPP | Dhopole *等人* (2010), Poshtkouhi 和 Trescases (2011), Abdalla *等人* (2013), Luo *等人* (2016), De Abreu Mateus *等人* (2018) | 使用去中心化控制器策略，其中每个光伏组件连接一个简单的MPP控制器，以提取每个组件的局部MPP。优点：(i) 计算要求简单 (ii) MPP跟踪可靠且鲁棒。缺点：(i) 由于需要为 *n* 个光伏组件配备 *n* 个开关变换器，导致系统体积庞大 |
| 2. | 电压/电流均衡 | Petrone *等人* (2012), Pragallapati *等人* (2013), Sharma 和 Agarwal (2014), Balato *等人* (2015), Anjana *等人* (2017), Balato *等人* (2017) | 使用电压/电流均衡技术来减少串联连接的光伏组件之间的电流失配。优点：(i) 不需要数字控制 (ii) 跟踪鲁棒。缺点：(i) 硬件要求高 |

#### 9.9 各种技术的分析与比较

前面的章节汇编并回顾了近年来提出的各种光伏系统MPPT技术。这些技术大致可分为：

+   (i) 软计算方法
(ii) 精确算法
(iii) 基于硬件的方法
(iv) 元启发式技术

然而，从本文中可以明显看出，用于局部遮挡的元启发式技术引起了极大的兴趣，所有关于局部遮挡MPPT系统的已发表作品中，约有50%属于元启发式技术。考虑到数字控制器成本的下降以及元启发式技术的无梯度和随机特性，这并不令人惊讶，这使得它们能够以高精度跟踪全局峰值，而不会陷入局部最大值。元启发式技术的随机特性也意味着对系统信息的关注较少。然而，元启发式技术的随机跟踪在搜索阶段也有很高的概率导致系统不稳定。粒子的初始化和粒子数量决定了控制器在处理局部遮挡时的精度和响应速度。

软计算技术因其处理不精确性和在有限知识下运行的能力而引起了研究人员的极大兴趣，使其能够在局部遮挡期间跟踪光伏系统的全局峰值。研究表明，软计算技术能产生高精度的结果，并且跟踪时间快。然而，学习模式所消耗的巨大时间（从几天到几个月不等）以及对硬件组件的高要求（许多需要高端DSP控制器）使其不太受欢迎。大多数提出的软计算技术都是针对特定系统的，强化学习除外（即它们是为特定系统训练的，因此当集成到不同的系统或未来系统升级时，需要重新训练）。

精确算法的方法基于算法的简单精确性，因此需要系统的完整信息。然而，控制器和硬件要求非常可行。基于光伏组件的研究表明，存在一些算法，这些算法是在研究光伏系统特性并利用其特性寻找全局MPP之后实现的。其中一些方法也依赖于对传统算法的修改，以跟踪全局最大值而不陷入局部最大值。基于数学建模的方法利用了数学来搜索全局最大值。然而，这些方法存在一个问题，即并非每种条件下都能跟踪到全局峰值。这些算法的预定义搜索行为使其在大量时间后才稳定下来，从而增加了收敛时间。然而，已经提出了许多混合方法，将这些方法与任何其他元启发式技术相结合，从而显著减少了搜索全局最大值的时间。应该注意的是，实现混合MPP控制器的计算要求会更高。

基于硬件的方法主要包括电力电子和阵列重构方法。它们提供去中心化控制，计算要求较低，并在跟踪全局MPP时提供良好的结果。基于电力电子的方法提供去中心化控制，对于小型光伏系统效果良好。然而，对于大型系统，基于电力电子的系统由于每个光伏组件都单独连接一个功率变换器而使其体积庞大。开关的使用增加了系统的总功率损耗。基于阵列重构的方法能有效抵消局部遮挡，计算要求较低；然而，阵列重构的实施通常繁琐且费力，并且需要大量的传感器。

在部分遮挡条件下比较各种MPPT技术是一项繁琐的任务，原因在于所使用的光伏系统不同、硬件架构各异、缺乏基准测试，以及不同控制器的处理速度存在差异。然而，基于某些逻辑和实际参数来比较各种技术是有益的。本比较旨在让研究人员对各种技术的相对性能有一个基本概念，并深入了解每种技术相对于其他技术的竞争优势和局限性。因此，本比较基于五个参数：算法复杂度、硬件实现、所用控制器类型、跟踪速度和系统依赖性。所有比较结果见表9.4。

#### 9.10 挑战与未来展望

部分遮挡的主要挑战在于缺乏能够准确描述其现象的数学模型。此外，部分遮挡的突然发生使得提前预测全局峰值变得困难。在部分遮挡期间，为了保护单个光伏板，每个光伏板并联了一个旁路二极管。虽然它保护了光伏板免受热点和反向电流的影响，但会呈现出多峰值的P-V曲线。

为了解决部分遮挡问题，文献中提出了许多电力电子方法，其中包含分散式MPP控制器与转换器的组合。尽管这些方法对于小型系统非常高效，但由于使用了开关，它们在大型光伏系统中会造成相当大的功率损耗。数组重构技术尚未被用于任何电力电子方法中以缓解部分遮挡。新的转换器拓扑结构也在被提出，这些结构使用更少的开关以减少转换器的总损耗。所提拓扑结构的主要目标应包括更少的开关、更低的功率损耗、更低的谐波含量以及最大的功率传输能力。

基于精确算法的MPPT方法为跟踪GMPP提供了一种鲁棒且简单的算法，可以使用简单的控制器实现。集中式控制结构增加了控制器的优势。然而，由于这些算法的精确性，它们往往需要较长时间才能收敛到解决方案，从而导致效率较低。基于数学模型的所提MPPT方法可能无法在所有情况下提供准确的GMPP。

由于数字处理器的高性能和低成本的最新进展，利用元启发式技术进行MPPT的兴趣也增加了。软计算技术采用集中控制方案这一事实也增强了这一点。元启发式技术由于其系统独立性和鲁棒跟踪能力，在寻找全局峰值功率方面相当受欢迎。这些算法不需要系统信息，并将部分遮挡视为一个以寻找最大功率为目标的优化问题。由于它们随机搜索解决方案，与精确算法相比，它们有更高的概率收敛到解决方案。然而，跟踪过程中的过度振荡导致搜索期间效率低下。群体智能也有必须调整控制参数的缺点，例如种群大小的选择和粒子坐标的初始化。群体智能的随机性质需要更多的控制参数调整，而确定性群体智能方法减少了所需的控制参数，并且在搜索过程中产生的振荡相对较少，但这会增加收敛时间。许多混合算法也被提出来减少跟踪时间，但它们需要更高的处理能力和复杂的控制结构。软计算方法需要大量数据进行学习，这可能会增加学习时间。

该领域进一步研究的范围建议如下。

- (a) 可以结合一种新的元启发式技术，利用元启发式和精确算法的优势，提供一种具有可负担硬件需求的具有竞争力的MPPT算法。也可以探索两种元启发式技术的混合算法，以便在搜索过程中具有更好的探索和开发能力。这可以通过将一种元启发式技术的更新方程纳入另一种元启发式技术的结构中来实现。然而，调整参数以从这些算法中提取最佳性能仍然需要广泛的研究。
- (b) 现有的元启发式技术可以与任何其他精确算法技术相结合，基于精确算法的输入，在较小的搜索空间区域内高效跟踪MPP，这有助于提高跟踪速度。进化算法在寻找部分遮挡条件下的MPP方面发挥了重要作用。进化算法的最新进展以及控制参数的各种修改可用于获得更好的结果。
- (c) 元启发式技术中的各种控制参数，如粒子初始化、粒子大小、缩放因子、变异因子、各种权重因子等，对于在遮挡条件下准确跟踪GMPP至关重要。然而，关于参数对收敛和跟踪时间影响的研究还不够充分，这些参数通常是通过试错法选择的。对这些参数调整的更多研究可以确保在跟踪MPP时获得更好的性能。
- (d) 可以实施修改现有系统的软计算技术，用于光伏系统MPPT的部分遮挡条件；这些所提系统的主要目标应基于更高的跟踪速度。可以探索新的AI方法，并以互补的方式与元启发式技术或精确算法结合使用，以提高搜索能力，使搜索更快且系统独立。
- (e) 也可以提出新的功率转换器拓扑结构来解决部分遮挡问题。现有电力电子系统的主要缺点是涉及的开关数量过多。更复杂的电力电子电路提供谐波含量更低、MPP更好的输出；然而，它们存在开关损耗。因此，可以设计一个平衡这两点的功率转换器，并在各种参数上与当前的功率转换器拓扑进行比较。这些功率转换器拓扑也可以与数组重构技术结合使用，以获得更好的结果。
- (f) 需要准确的部分遮挡检测机制以实现准确操作。然而，当前文献中关于部分遮挡检测和触发条件的研究不足。可以在这个领域做更多的工作来改进部分遮挡检测算法。
- (g) 也可以探索结合元启发式和软计算技术优势的混合算法。元启发式技术的随机搜索能力可用于训练软计算技术，这可以与现有算法进行比较，以实现更快速的准确GMPP跟踪时间。
- (h) 现有的元启发式算法主要针对简单的部分遮挡条件进行测试。然而，随着光伏板增长成为现实，可能会有更多的峰值，而这些所提系统尚未在许多峰值集群中进行测试。这可能导致粒子在更复杂的遮挡模式下陷入局部模式。因此，未来提出的算法的效率必须针对这些集群MPP进行评估。

#### 9.11 结论

本章汇编、分类并简要讨论了过去11年中提出的107种部分遮挡条件下的MPP技术。本章从MPPT的需求以及传统算法在遮挡条件下跟踪MPP的局限性开始。本工作将部分遮挡条件下跟踪MPP的技术分为四组：软计算方法、精确算法、硬件方法和元启发式技术。简要讨论了这些分类中的各种技术，并在各种实际和逻辑参数上讨论了这些技术相对于其他技术的比较优势。还详细阐述了这些技术的挑战和未来展望。各种遮挡条件下的MPPT技术各有其优缺点。特定光伏系统的MPPT控制器的选择将取决于硬件可用性、计算要求、收敛时间、可靠性以及对不同系统条件的适应性。考虑到上述几点，可以得出结论，在改进和优化当前的MPP控制器集合方面存在大量的研究潜力，以在部分遮挡条件下获得更好的功率提取，同时具有更快的系统响应、更简单的硬件要求和更少的电流传感器需求。算法准确检测部分遮挡的能力也是一个需要研究的关键方面。本工作有望为在部分遮挡条件下研究光伏系统MPPT的研究人员提供关于该问题的基本概念，并激励他们在这个领域进行进一步的研究。

**表9.4. 本文中提出的部分遮挡条件下各种MPP控制器的比较。**

| 编号 | 类型 | 本文引用的作品数量 | 算法复杂度 | 硬件实现 | 所用控制器类型 | 跟踪速度 | 系统依赖性 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1. | 软计算 | 24 | 非常复杂 | 昂贵 | 集中式控制器（数字控制器） | 非常快 | 是 |
| 2. | 精确算法 | 16 | 简单 | 中等 | 集中式控制器（数字控制器） | 慢 | 是 |
| 3. | 基于硬件 | 15 | 简单 | 昂贵 | 分散式控制器（数字/模拟控制器） | 非常快 | 是 |
| 4. | 元启发式 | 51 | 复杂 | 中等 | 集中式控制器（数字控制器） | 快 | 是 |

## 参考文献

Abdalla I, Corda J and Zhang L 2013 多电平直流链路逆变器及克服光伏部分遮蔽的控制算法 *IEEE Trans. Power Electron.* **28** 14–8

Abdalla O, Rezk H and Ahmed E M 2019 基于风驱动优化算法的非均匀太阳辐照度下光伏系统全局最大功率点跟踪 *Sol. Energy* **180** 429–44

Agrawal J and Aware M 2012 *用于光伏系统最大功率点跟踪的黄金分割搜索算法* 2012 IEEE第五届印度国际电力电子会议 (IICPE) (印度，德里)

Akrami M and Pourhossein K 2018 一种从部分遮蔽光伏阵列中提取最大功率的新型重构程序 *Sol. Energy* **173** 110–9

Al-Gizi A G, Craciunescu A and Al-Chlaihawi S J 2017 *使用人工神经网络监督基于模糊逻辑控制的光伏最大功率点跟踪* 2017第十届电气工程高级专题国际研讨会 (ATEE) (罗马尼亚，布加勒斯特) 703–8

Al-Majidi S D, Abbod M F and Al-Raweshidy H S 2018 一种基于模糊逻辑的光伏系统新型最大功率点跟踪技术 *Int. J. Hydrogen Energy* **43** 14158–71

Alik R and Jusoh A 2018 一种用于部分遮蔽光伏组件高跟踪效率的增强型扰动观察检查算法最大功率点跟踪 *Sol. Energy* **163** 570–80

Alshareef M, Lin Z, Ma M and Cao W 2019 部分遮蔽条件下光伏最大功率点跟踪的加速粒子群优化 *Energies* **12** 623

Alsumiri M 2019 基于残差增量电导的太阳能光伏能量转换系统非参数最大功率点跟踪控制 *IEEE Access* **7** 87901–6

Amara K, Fekik A, Hocine D, Bakir M L, Bourennane E B, Malek T A and Malek A 2018 *基于自适应神经模糊推理系统的光伏太阳能电池板改进性能* 2018第七届可再生能源研究与应用国际会议 (ICRERA) (法国，巴黎) 1098–101

Andradóttir S 2006 通过随机搜索进行模拟优化概述 *运筹学与管理科学手册* ed S G Henderson and B L Nelson (纽约: Elsevier) 617–31

Anjana K G, Aniruddha Kamath M and Barai M 2017 部分遮蔽条件下光伏系统的差分电流补偿技术 *2017第11届IEEE兼容性、电力电子与电力工程国际会议 (CPE-POWERENG)* (西班牙，加的斯) 116–20

Asiful Islam M and Ashfanoor Kabir M 2011 基于神经网络的光伏阵列最大功率点跟踪 *TENCON 2011 - 2011 IEEE第十区会议* (印度尼西亚，巴厘岛) 79–82

Audet C 2004 广义模式搜索算法的收敛结果是紧的 *Optim. Eng.* **5** 101–22

Avila L, De Paula M, Trimboli M and Carlucho I 2020 智能电网中部分遮蔽光伏系统最大功率点跟踪控制的深度强化学习方法 *Appl. Soft Comput.* **97** 106711

Aygül K, Cikan M, Demirdelen T and Tumay M 2019 部分遮蔽条件下基于蝴蝶优化算法的光伏系统最大功率点跟踪 *Energy Sources, Part A Recover. Util. Environ. Eff.* **45** 8337–55

Baimel D, Tapuchi S, Bronshtein S, Horen Y and Baimel N 2018 部分遮蔽条件下光伏系统最大功率点跟踪的新型分割算法 2018 IEEE第18届国际电力电子与运动控制会议 (PEMC) (匈牙利，布达佩斯) 406–10

Balato M, Costanzo L, Marino P, Rubino G, Rubino L and Vitelli M 2017 改进的TEODI最大功率点跟踪技术：理论分析与均匀及失配条件下的实验验证 *IEEE J. Photovolt.* **7** 604–13

Balato M, Costanzo L, Marino P, Rubino L and Vitelli M 2015 最大功率点跟踪技术TEODI的双重实现：均匀与失配工作条件 *2015国际清洁电力会议 (ICCEP) (意大利，陶尔米纳)* 422–9

Behera M K and Saikia L C 2020 一种基于优化PI-FOI级联控制器的均匀及部分遮蔽条件下光伏系统新型组合极限学习机可变最陡梯度上升最大功率点跟踪 *Sustain. Energy Technol. Assess.* **42** 100859

Benyoucef A S, Chouder A, Kara K, Silvestre S and Sahed O A 2015 基于人工蜂群算法的光伏系统在部分遮蔽条件下运行的最大功率点跟踪 *Appl. Soft Comput.* **J** **32** 38–48

Besheer A H and Adly M 2012 基于蚁群系统的独立光伏系统PI最大功率点跟踪 *2012 IEEE工业技术国际会议 (雅典)* 693–8

Bizon N 2016 部分遮蔽条件下光伏阵列发电功率的全局极值寻求控制 *Energy Convers. Manag.* **109** 71–85

Bouakkaz M S, Boukadoum A, Boudebbouz O, Fergani N, Boutasseta N, Attoui I, Bouraiou A and Necaibia A 2020 使用蛾焰优化结合分数阶PID和滑模控制器对光伏能量生成系统进行动态性能评估与改进 *Sol. Energy* **199** 411–24

Câmara D 2015 *仿生网络* (纽约: Elsevier)

Chandrasekaran K, Sankar S and Banumalar K 2020 使用正弦余弦算法检测最大功率跟踪系统中光伏阵列的部分遮蔽 *Energy Sustain. Dev.* **55** 105–21

Chen L and Wang X 2019 基于人工神经网络辅助序贯蒙特卡洛和最快变化检测的增强型最大功率点跟踪方法 *IET Smart Grid* **2** 635–44

Chiang M L, Hua C C and Lin J R 2002 分布式光伏电力系统的直接功率控制 *2002电力转换会议-大阪论文集 (日本，大阪)* 311–5

Chou K Y, Yang C S and Chen Y P 2020 基于深度Q网络的部分遮蔽光伏系统全局最大功率点跟踪 *2020 IEEE国际消费电子会议-台湾 (ICCE-Taiwan) (台湾，桃园)* 1–2

Clerc M and Kennedy J 2002 粒子群-多维复空间中的爆炸、稳定性和收敛性 *IEEE Trans. Evol. Comput.* **6** 58–73

da Rocha M V, Sampaio L P and da Silva S A O 2020 基于蝙蝠算法的光伏系统在部分遮蔽条件下最大功率点跟踪算法的比较分析 *Sustain. Energy Technol. Assess.* **40** 100761

Daraban S, Petreus D and Morel C 2014 一种基于改进遗传算法的新型最大功率点跟踪算法，专门用于跟踪受部分遮蔽影响的光伏系统中的全局最大功率点 *Energy* **74** 374–88

De Abreu Mateus T H, Pomilio J A, Godoy R B and Pinto J O P 2018 部分遮蔽条件下使用级联H桥多电平逆变器的光伏系统并网运行的分布式最大功率点跟踪方案 *2017 IEEE南部电力电子会议 (SPEC) (智利，巴拉斯港)* 1–6

Dhople S V, Ehlmann J L, Davoudi A and Chapman P L 2010 用于最小化光伏组件中部分遮蔽导致功率损失的多输入升压转换器 *2010 IEEE能源转换大会暨博览会 (美国佐治亚州亚特兰大)* 2633–6

Dileep G and Singh S N 2017 软计算技术在SPV系统最大功率点跟踪中的应用 *Sol. Energy* **141** 182–202

Duman S, Yorukeren N and Altas I H 2018 基于使用FPSOGSA优化人工神经网络的独立光伏能源系统新型最大功率点跟踪算法 *Neural Comput. Appl.* **29** 257–78

Eberhart R and Kennedy J 1995 使用粒子群理论的新优化器 *MHS'95.第六届国际微机与人文科学研讨会论文集 (日本，名古屋)* 39–43

Eberhart R C and Shi Y 2000 粒子群优化中惯性权重与收缩因子的比较 *2000年进化计算大会论文集，CEC00 (美国加利福尼亚州拉霍亚)* 84–8

El-Helw H M, Magdy A and Marei M I 2017 用于部分遮蔽光伏阵列的混合最大功率点跟踪技术 *IEEE Access* **5** 11900–8

Elnosh A, Khadkikar V, Xiao W and Kirtely J L 2014 用于部分遮蔽并网光伏系统的改进型基于极值寻求的最大功率点跟踪 *2014 IEEE第23届工业电子国际研讨会 (ISIE) (土耳其，伊斯坦布尔)* 2548–53

Eltamaly A M 2018 光伏系统在正常和部分遮蔽条件下最大功率点跟踪技术的性能 *可再生能源与电力技术进展* ed I Yahyaoui (纽约: Elsevier) 115–61

Eltamaly A M, Al-Saud M S and Abokhalil A G 2020 动态部分遮蔽条件下光伏能源系统最大功率点跟踪器的新型蝙蝠算法策略 *IEEE Access* **8** 10048–60

Fares D, Fathi M, Shams I and Mekhilef S 2021 基于松鼠搜索算法的部分遮蔽条件下光伏组件新型全局最大功率点跟踪技术 *Energy Convers. Manag.* **230** 113773

Farh H M H, Eltamaly A M and Othman M F 2018 用于部分遮蔽光伏系统动态全局峰值提取的混合粒子群优化-模糊逻辑控制 *PLoS One* **13** e0206171

Femia N, Granozio D, Petrone G, Spagnuolo G and Vitelli M 2007 预测与自适应最大功率点扰动观察方法 *IEEE Trans. Aerosp. Electron. Syst.* **43** 934–50

Friedman N, Geiger D and Goldszmidt M 1997 贝叶斯网络分类器 *Mach. Learn.* **29** 131–63

Furtado A M S, Bradaschia F, Limongi L R and Cavalcanti M C 2018 部分遮蔽条件下光伏系统的降低电压范围全局最大功率点跟踪算法 *IEEE Trans. Ind. Electron.* **65** 3252–62

Ghasemi M A, Ramyar A and Iman-Eini H 2018 通过近似I–V曲线实现部分遮蔽条件下光伏系统的最大功率点跟踪方法 *IEEE Trans. Ind. Electron.* **65** 3966–75

Gules R, Pacheco J D P, Hey H L and Imhoff J 2008 用于独立光伏应用的并联连接最大功率点跟踪系统 *IEEE Trans. Ind. Electron.* **55** 2674–83

Guo K, Cui L, Mao M, Zhou L and Zhang Q 2020 部分遮蔽条件下具有BFBIC转换器的光伏系统改进型灰狼优化器最大功率点跟踪算法 *IEEE Access* **8** 103476–90

## 参考文献

郭 L，孟 Z，孙 Y 和 王 L 2018 一种基于改进猫群优化的光伏系统局部阴影条件下最大功率点跟踪方法 *Energy* **144** 501–14

海德尔 W，奥利亚里 E，多拉拉 A，阿比德 A，哈米德 M，本 和 斯比塔 L 2020 改进的PSO：在局部阴影条件下PV系统控制MPPT算法的比较研究 *Energies* **13** 2035

海达里 A A，米尔贾利里 S，法里斯 H，阿尔贾拉赫 I，马法尔贾 M 和 陈 H 2019 哈里斯鹰优化：算法与应用 *Futur. Gener. Comput. Syst.* **97** 849–72

胡 K，曹 S，李 W 和 朱 F 2019 一种适用于局部阴影条件下光伏功率跟踪的改进粒子群优化算法 *IEEE Access* **7** 143217–32

黄 C，王 L，杨 R S C，张 Z，钟 H S H 和 本苏桑 A 2018 一种用于PV系统最大功率点跟踪的预测模型引导Jaya算法 *IEEE Trans. Sustain. Energy* **9** 45–55

伊沙克 K 和 萨拉姆 Z 2013 一种用于局部阴影条件下光伏系统的确定性粒子群优化最大功率点跟踪器 *IEEE Trans. Ind. Electron.* **60** 3195–206

伊沙克 K，萨拉姆 Z，阿姆贾德 M 和 梅基莱夫 S 2012 一种改进的基于粒子群优化（PSO）的MPPT，用于PV并减少稳态振荡 *IEEE Trans. Power Electron.* **27** 3627–38

贾维德 K，阿什法克 H 和 辛格 R 2020 一种用于太阳能光伏系统在局部阴影下跟踪MPP的新型简单MPPT算法 *Int. J. Green Energy* **17** 48–61

贾维德 M Y，穆尔塔扎 A F，凌 Q，卡马尔 S 和 古尔扎尔 M M 2016 一种用于局部阴影的基于广义模式搜索的新型MPPT设计 *Energy Build.* **133** 59–69

季 B，畑 K，井村 T，堀 Y，本田 S，岛田 S 和 川崎 O 2020 一种用于局部阴影条件下PV MPPT控制的新型粒子跳跃粒子群优化方法 *IEEE J. Ind. Appl.* **9** 435–43

金 Y，侯 W，李 G 和 陈 X 2017 一种基于萤火虫群优化的光伏/热系统在非均匀太阳辐照度和温度分布下的最大功率点跟踪 *Energies* **10** 541

庄 C F 2004 一种用于循环网络设计的遗传算法与粒子群优化混合算法 *IEEE Trans. Syst. Man Cybern. Part B Cybern.* **34** 997–1006

卡尔 A K 2016 生物启发计算——算法与应用范围综述 *Expert Syst. Appl.* **59** 20–32

克尔马迪 M，萨拉姆 Z，艾哈迈德 J 和 贝尔库克 E M 2019 一种用于复杂局部阴影条件的有效混合光伏阵列最大功率点跟踪器 *IEEE Trans. Ind. Electron.* **66** 6990–7000

凯鲁兹 F 和 乔治 S 2011 使用贝叶斯融合的高效多维最大功率点跟踪 *2011 第二届电力与能量转换系统国际会议（EPECS）（阿拉伯联合酋长国沙迦）* 1–5

卡尔布 R K，希米 S L，查特吉 S 和 安萨里 M F 2014 使用ANFIS的太阳能PV模块建模与最大功率点跟踪 *Renew. Sustain. Energy Rev.* **33** 602–12

赫利敦 A，布拉达伊 R，布克努伊 R 和 梅利特 A 2016 一种基于黄金分割法的光伏系统新型最大功率点跟踪算法 *Energy Convers. Manag.* **111** 125–36

小林 K，高野 I 和 泽田 Y 2006 一种在局部阴影条件下光伏系统两级最大功率点跟踪控制的研究 *Sol. Energy Mater. Sol. Cells* **90** 2975–88

科塔 V R 和 布基亚 M N 2019 一种基于人工神经网络识别阴影模式的新型全局MPP跟踪方案，用于局部阴影条件下的光伏发电 *IET Renew. Power Gener.* **13** 1647–59

库马尔 N，侯赛因 I，辛格 B 和 潘格拉希 B K 2017a 使用WODE技术在局部阴影PV系统动态条件下进行MPPT *IEEE Trans. Sustain. Energy* **8** 1204–14

库马尔 N，侯赛因 I，辛格 B 和 潘格拉希 B K 2017b 基于单传感器的局部阴影PV系统MPPT，用于电池充电，使用柯西和高斯正弦余弦优化 *IEEE Trans. Energy Convers.* **32** 983–92

库马尔 N，侯赛因 I，辛格 B 和 潘格拉希 B K 2017c 基于单传感器的局部阴影太阳能光伏MPPT，使用人类心理优化算法 *IET Gener. Transm. Distrib.* **11** 2562–74

库马尔 N，内马 S，内马 R K 和 维尔马 D 2020 关于光伏应用中阴影缓解的传统、软计算和混合技术的最新综述 *Int. Trans. Electr. Energy Syst.* **30** e12420

李 H，杨 D，苏 W，陆 J 和 余 X 2019 一种用于局部阴影下光伏系统的整体分布粒子群优化MPPT算法 *IEEE Trans. Ind. Electron.* **66** 265–75

李 L L，林 G Q，曾 M L，谭 K 和 林 M K 2018 一种采用改进引力搜索算法的PV系统最大功率点跟踪方法 *Appl. Soft Comput. J.* **65** 333–48

刘 Y H，陈 J H 和 黄 J W 2014 使用分段搜索方法在局部阴影条件下运行的PV系统的全局最大功率点跟踪算法 *Sol. Energy* **103** 350–63

刘 Y H，黄 S C，黄 J W 和 梁 W C 2012 一种基于粒子群优化的最大功率点跟踪算法，用于在局部阴影条件下运行的PV系统 *IEEE Trans. Energy Convers.* **27** 1027–35

卢基尔 K，阿贝斯 H，阿比德 H，阿比德 M 和 图米 A 2020 用于光伏系统的可重构MPPT模糊控制器的设计与实现 *Ain Shams Eng. J.* **11** 319–28

罗 H，温 H 和 李 X 2016 局部阴影条件下的分布式MPPT控制 *2016 IEEE第八届国际电力电子与运动控制会议（IPEMC-ECCE Asia）（中国合肥）* 928–32

麦考利 J 和 周 Z 2018 一种基于模糊逻辑的可变步长P&O MPPT算法，用于光伏系统 *Energies* **11** 1340

曼苏尔 M，米尔扎 A F 和 凌 Q 2020 基于哈里斯鹰优化的局部阴影条件下PV系统MPPT控制 *J. Clean. Prod.* **274** 122857

毛 M，张 L，杨 L，冲 B，黄 H 和 周 L 2020 使用改进的樽海鞘群算法进行MPPT，用于局部阴影和模块失配下的多双向PV-Ćuk转换器系统 *Sol. Energy* **209** 334–49

门德斯 R，肯尼迪 J 和 内维斯 J 2004 完全知情粒子群：更简单，也许更好 *IEEE Trans. Evol. Comput.* **8** 204–10

梅萨伊 A，梅利特 A，格苏姆 A 和 卡洛吉鲁 S A 2011 使用GA优化的模糊逻辑控制器进行最大功率点跟踪及其FPGA实现 *Sol. Energy* **85** 265–77

梅萨尔蒂 S，哈拉格 A 和 卢克里兹 A 2017 一种新的可变步长神经网络MPPT控制器：综述、仿真与硬件实现 *Renew. Sustain. Energy Rev.* **68** 221–33

米尔贾利里 S，甘多米 A H，米尔贾利里 S Z，萨雷米 S，法里斯 H 和 米尔贾利里 S M 2017 樽海鞘群算法：一种用于工程设计问题的生物启发优化器 *Adv. Eng. Softw.* **114** 163–91

米尔贾利里 S 和 刘易斯 A 2016 鲸鱼优化算法 *Adv. Eng. Softw.* **95** 51–67

米尔贾利里 S，米尔贾利里 S M 和 刘易斯 A 2014 灰狼优化器 *Adv. Eng. Softw.* **69** 46–61

米尔扎 A F，曼苏尔 M，凌 Q，尹 B 和 贾维德 M Y 2020 一种基于樽海鞘群优化的MPPT技术，用于在局部阴影条件下从PV系统收集最大能量 *Energy Convers. Manag.* **209** 112625

莫汉蒂 S，苏巴迪 B 和 雷 P K 2017 一种用于PV系统的灰狼辅助扰动与观察MPPT算法 *IEEE Trans. Energy Convers.* **32** 340–7

莫汉蒂 S，苏巴迪 B 和 雷 P K 2016 一种用于局部阴影条件下光伏系统的基于灰狼优化技术的新型MPPT设计 *IEEE Trans. Sustain. Energy* **7** 181–8

莫哈普特拉 A，纳亚克 B，达斯 P 和 莫汉蒂 K B 2017 关于局部阴影条件下PV系统MPPT技术的综述 *Renew. Sustain. Energy Rev.* **80** 854–67

莫萨德 M I，奥·阿贝德·拉乌夫 M，阿尔·阿赫马尔 M A 和 班纳克赫尔 F A 2019 基于布谷鸟搜索算法的PV系统最大功率点跟踪；综述与比较 *Energy Procedia* **162** 117–26

阮 T L 和 刘 K S 2010 一种采用DIRECT搜索算法的光伏系统全局最大功率点跟踪方案 *IEEE Trans. Ind. Electron.* **57** 3456–67

努格拉哈 D A，连 K L 和 苏瓦尔诺 S 2019 一种基于布谷鸟搜索算法和黄金分割搜索算法的局部阴影PV系统新型MPPT方法 *Can. J. Electr. Comput. Eng.* **42** 173–82

奥斯塔德拉希米 A 和 马哈茂德 Y 2021 用于均匀辐照度和局部阴影条件下光伏系统的新型样条-MPPT技术 *IEEE Trans. Sustain. Energy* **12** 524–32

帕查万南 N，苏布拉姆 R，帕德马纳班 M 和 苏布拉马尼安 A 2021 关于ANFIS辅助CPHO算法调谐的MPPT控制器在局部阴影条件下PV阵列的某些研究 *J. Ambient Intell. Humaniz. Comput.* **12** 9923–38

帕雷霍 J A，鲁伊斯-科尔特斯 A，洛萨诺 S 和 费尔南德斯 P 2012 元启发式优化框架：综述与基准测试 *Soft Comput.* **16** 527–61

彭 B R，何 K C 和 刘 Y H 2018 一种新型且快速的MPPT方法，适用于快速变化和局部阴影条件 *IEEE Trans. Ind. Electron.* **65** 3240–51

佩特龙 G，斯帕尼奥洛 G 和 维泰利 M 2012 一种用于分布式MPPT PV应用的模拟技术 *IEEE Trans. Ind. Electron.* **59** 4713–22

皮拉卡特 D 和 坎塔拉克什米 S 2019 一种改进的P&O算法与人工蜂群集成，用于局部阴影条件下的光伏系统 *Sol. Energy* **178** 37–47

皮莱 D S，普拉桑特·拉姆 J，希瓦·赛·尼汉特 M 和 拉贾塞卡 N 2018 一种简单、无传感器且固定重构的方案，用于增强PV系统的最大功率 *Energy Convers. Manag.* **172** 402–17

波什特库希 S 和 特雷斯卡斯 O 2011 用于并联光伏应用MPPT的多输入单电感DC-DC转换器 *2011 第二十六届IEEE应用电力电子会议与博览会（APEC）*（德克萨斯州沃斯堡）41–7

## 使用Python进行信号处理

Pragallapati N, Sharma P 和 Agarwal V 2013 一种基于新型电压均衡的分布式最大功率点提取方法，适用于部分遮挡条件下的光伏源 *2013 IEEE 第39届光伏专家会议 (PVSC) (佛罗里达州坦帕)* 2921–6

Premkumar M, Mohamed Ibrahim A, Mohan Kumar R 和 Sowmya R 2019 部分遮挡条件下光伏系统生物启发智能磷虾群MPPT方法的分析与仿真 *国际计算机与数字系统杂志* **8** 489–96

Priyadarshi N, Padmanaban S, Holm-Nielsen J B, Blaabjerg F 和 Bhaskar M S 2020 基于混合ANFIS-PSO的MPPT在波动太阳辐照度下光伏并网集成的实验估算 *IEEE系统杂志* **14** 1218–29

Ramaprabha R, Balaji M 和 Mathur B L 2012 使用改进的斐波那契搜索法与模糊控制器实现部分遮挡太阳能光伏系统的最大功率点跟踪 *国际电力与能源系统杂志* **43** 754–65

Rashedi E, Nezamabadi-pour H 和 Saryazdi S 2009 GSA：一种引力搜索算法 *信息科学* **179** 2232–48

Rezk H 和 Eltamaly A M 2015 光伏系统不同MPPT技术的综合比较 *太阳能* **112** 1–11

Rezk H 和 Fathy A 2017 基于教学优化技术的全局MPPT在部分遮挡光伏系统中的仿真 *电气工程* **99** 847–59

Saha D 2016 一种基于GSA的改进型光伏并网MPPT系统 *2015 IEEE计算智能与通信网络研究国际会议 (ICRCICN) (印度加尔各答)* 131–6

Sahoo S K, Balumurugan M, Anurag S, Kumar R 和 Priya V 2017 使用蚁群优化实现光伏板最大功率点跟踪 *2017电力与先进计算技术创新 (i-PACT) (印度韦洛尔)* 1–4

Salam Z, Ahmed J 和 Merugu B S 2013 软计算方法在光伏系统MPPT中的应用：技术与现状综述 *应用能源* **107** 135–48

S Kumar C H 和 S Rao R 2016 基于鲸鱼优化算法的光伏系统新型全局MPP跟踪 *国际可再生能源开发杂志* **5** 225–32

Satpathy P R, Sharma R 和 Dash S 2019 一种高效的SD-PAR技术，用于从部分遮挡光伏阵列模块中获取最大功率 *能源* **175** 182–94

Sellami A, Kandoussi K, El Otmani R, Eljouad M, Mesbahi O 和 Hajjaji A 2018 一种基于扰动观察法的新型自动缩放MPPT算法，适用于部分遮挡条件下的光伏模块 *应用太阳能* **54** 149–58

Seyedmahmoudian M, Rahmani R, Mekhilef S, Maung Than Oo A, Stojcevski A, Soon T K 和 Ghandhari A S 2015 使用混合DEPSO方法实现部分遮挡光伏系统新型最大功率点跟踪技术的仿真与硬件实现 *IEEE可持续能源汇刊* **6** 850–62

Seyedmahmoudian M, Soon T K, Jamei E, Thirunavukkarasu G S, Horan B, Mekhilef S 和 Stojcevski A 2018 使用蝙蝠算法实现部分遮挡条件下光伏系统的最大功率点跟踪 *可持续性* **10** 1347

Shang L, Zhu W, Li P 和 Guo H 2018 通过授粉算法实现部分遮挡条件下光伏系统的最大功率点跟踪 *保护控制与现代电力系统* **3** 38

Sharma P 和 Agarwal V 2014 使用电流补偿概念实现并网部分遮挡光伏源的精确最大功率点跟踪 *IEEE电力电子汇刊* **29** 4684–92

Shi Y 和 Eberhart R 1998 改进的粒子群优化器 *1998 IEEE进化计算国际会议论文集；IEEE计算智能世界大会 (阿拉斯加州安克雷奇)* 69–73

Sundareswaran K, Peddapati S 和 Palani S 2014a 通过萤火虫群实现部分遮挡条件下光伏系统的MPPT *IEEE能源转换汇刊* **29** 463–72

Sundareswaran K, Peddapati S 和 Palani S 2014b 随机搜索方法在部分遮挡光伏系统最大功率点跟踪中的应用 *IET可再生能源发电* **8** 670–8

Syafaruddin, Karatepe E 和 Hiyama T 2009 基于人工神经网络-极坐标模糊控制器的最大功率点跟踪控制，在部分遮挡条件下 *IET可再生能源发电* **3** 239–53

Taheri H, Salam Z, Ishaque K 和 Syafaruddin 2010 使用差分进化实现部分遮挡和快速波动阴影条件下光伏系统的新型最大功率点跟踪控制 *2010 IEEE工业电子与应用研讨会 (ISIEA) (马来西亚槟城)* 82–7

Tey K S, Mekhilef S, Seyedmahmoudian M, Horan B, Oo A T 和 Stojcevski A 2018 使用SEPIC改进的基于差分进化的MPPT算法，适用于部分遮挡条件和负载变化下的光伏系统 *IEEE工业信息学汇刊* **14** 4322–33

Titri S, Larbes C, Toumi K Y 和 Benatchba K 2017 基于蚁群优化算法的新型MPPT控制器，适用于部分遮挡条件下的光伏系统 *应用软计算杂志* **58** 465–79

Tjahjono A, Angriawan D O, Habibi M N 和 Prasetyono E 2020 改进的灰狼优化用于部分遮挡条件下光伏系统的最大功率点跟踪 *国际电气工程与信息学杂志* **12** 94–104

Trelea I C 2003 粒子群优化算法：收敛性分析与参数选择 *信息处理快报* **85** 317–25

Verma P, Garg R 和 Mahajan P 2020 基于非对称区间二型模糊逻辑控制的MPPT调谐，用于部分遮挡条件下的光伏系统 *ISA汇刊* **100** 251–63

Vikhar P A 2017 进化算法：批判性综述及其未来展望 *2016信号处理、信息计算与通信全球趋势国际会议 (ICGTSPICC) (印度贾尔冈)* 261–5

Wan Y, Mao M, Zhou L, Zhang Q, Xi X 和 Zheng C 2019 一种基于SSA-GWO算法的新型自然启发最大功率点跟踪 (MPPT) 控制器，用于部分遮挡光伏系统 *电子* **8** 680

Wang Y, Li Y 和 Ruan X 2016 部分遮挡条件下光伏串的高精度快速MPPT方法 *IEEE工业电子汇刊* **63** 235–45

Wu W, Pongratananukul N, Qiu W, Rustom K, Kasparis T 和 Batarseh I 2003 基于DSP的可扩展电力系统多峰值功率跟踪 *第十八届IEEE应用电力电子会议与博览会，2003年 (佛罗里达州迈阿密海滩)* 525–30

Xiao W 和 Dunford W G 2004 一种改进的自适应爬山MPPT方法，用于光伏电力系统 *2004 IEEE第35届年度电力电子专家会议 (德国亚琛)* 1957–63

Yadav A S, Pachauri R K, Chauhan Y K, Choudhury S 和 Singh R 2017 使用新型阴影分散效应在魔方拼图配置上增强部分遮挡光伏阵列的性能 *太阳能* **144** 780–97

Yang B, Zhu T, Wang J, Shu H, Yu T, Zhang X, Yao W 和 Sun L 2020 部分遮挡条件下光伏系统最大功率点跟踪算法的全面综述 *清洁生产杂志* **268** 121983

Zafar M H, Al-Shahrani T, Khan N M, Mirza A F, Mansoor M, Qadir M U, Khan M I 和 Naqvi R A 2020 基于群教学优化算法的MPPT控制，用于部分遮挡和复杂部分遮挡下的光伏系统 *电子* **9** 1962

Zhan Z H, Zhang J, Li Y 和 Chung H S H 2009 自适应粒子群优化 *IEEE系统、人与控制论汇刊B：控制论* **39** 1362–81

Zhang X, Li S, He T, Yang B, Yu T, Li H, Jiang L 和 Sun L 2019 基于模因强化学习的最大功率点跟踪设计，用于部分遮挡条件下的光伏系统 *能源* **174** 1079–90

Zhang Y 和 Jin Z 2020 群教学优化算法：一种求解全局优化问题的新型元启发式方法 *专家系统应用* **148** 113246

Zheng Y L, Ma L H, Zhang L Y 和 Qian J X 2003 粒子群优化中的收敛性分析与参数选择 *2003年机器学习与控制论国际会议论文集 (中国西安)* 1802–7

Zhou L, Chen Y, Guo K 和 Jia F 2011 具有可变尺度双载波混沌搜索的光伏系统MPPT控制新方法 *IEEE电力电子汇刊* **26** 1038–48

## 使用Python进行信号处理

实用方法

Irshad Ahmad Ansari 和 Varun Bajaj

## 第10章

### 在Anaconda环境中使用Python自动化蒙特卡洛模拟数据分析

Abhishek Kumar Singh 和 Aakash Kumar Jain

本章介绍了一种在Anaconda环境中利用Python脚本分析蒙特卡洛模拟数据的方法。蒙特卡洛分析技术用于超大规模集成电路（VLSI）中，通过在其指定范围内随机改变元件和模型参数的容差，来评估电路和系统的统计性能。为了验证执行快速蒙特卡洛仿真的电子设计自动化（EDA）工具的准确性，首先需要验证测试用例的性质。然而，分析大量数据可能是一项耗时且容易出错的任务。该过程可以通过脚本使用各种Python库来自动化，以处理和可视化先进节点设计的海量数据。该过程涉及从不同工艺条件和仿真器设置的蒙特卡洛和瞬态仿真中提取黄金数据，用于基准测试目的，并根据一些标准实践验证生成的数据。结果表明，所提出的方法高效，极大地简化了分析过程，并为分析蒙特卡洛模拟数据以验证新的EDA工具提供了一种可靠且自动化的方法。

#### 10.1 先进节点设计

在先进节点（特别是16纳米及以下）设计集成电路（IC）由于变异性的增加而面临重大挑战[1-3]。控制变异性的传统方法，例如使用为数字电路表征的代工厂提供的角点，在捕捉这些先进节点的复杂性方面正变得越来越不准确。在此背景下，蒙特卡洛分析成为准确捕捉电路行为统计特性并评估性能的关键技术[4]。

##### 10.1.1 一个简单的存储器设计

图10.1描述了一个简单的六晶体管（6T）静态随机存取存储器（SRAM）设计，并用读出放大器进行了解释。

在上图中，提供的电路代表一个6T SRAM单元电路，这是存储器设计中使用的基本构建模块。它由六个晶体管组成，包括p型金属氧化物半导体（pMOS）（M1-M4）和n型金属氧化物半导体（nMOS）（M5-M15）晶体管、电压源（V1-V9）、电容器（C1和C2）以及VDD和SE作为正电压电源和读出使能输入。

电路的核心是M1-M5和M2-M6形成交叉耦合锁存器，创建一个反馈回路，用于保持SRAM单元中存储的数据位（0或1）。这种锁存器配置提供了数据保持功能。M3用于字线，使能对单元的读写操作。M4作为写操作的访问晶体管，允许将数据写入SRAM单元。

在读操作期间，M5和M6作为访问晶体管，允许将数据从单元读取到输出节点q和q_bar（互补输出）。脉冲电压源（V1、V2、V4、V5、V6、V7、V8和V9）产生特定的电压信号，模拟不同的操作，如读取、写入以及为仿真设置初始条件。

电容器C1和C2代表电路中的电容，用于存储电荷并影响电路的行为。

所使用的晶体管模型（cmosp和cmosn）来自TSMC 180纳米库，定义了pMOS和nMOS晶体管的属性和行为，例如阈值电压、迁移率和其他电气特性。

在图10.2中，当写操作使能时，电容根据字信号进行充放电，导致位信号发生相应变化。同样，读操作涉及使用读出放大器和预充电电路，为了保持简单性和相关性，这些已被排除在分析之外。

总体而言，6T SRAM SPICE电路旨在存储和操作单个数据位。交叉耦合锁存器配置确保数据保持，而访问晶体管则使能读写操作。通过应用各种电压脉冲，可以模拟电路的功能，从而深入了解其在不同场景下的性能和行为。

多个这样的单元以结构化的方式连接。这些连接形成行和列，允许数据的存储和检索。存储器阵列被组织成一个网格，由6T SRAM单元的行和列组成。每一行代表一条字线，每一列代表一条位线。字线和位线用于访问和操作存储在存储器中的数据。

要将数据写入存储器，激活所需的字线，使能相应行的访问晶体管。然后通过控制连接到所需列的位线将数据写入单元。要从存储器读取数据，再次激活所需的字线，并对连接到所需列的位线进行预充电。然后，连接到位线的读出放大器感测并放大存储的数据。

##### 10.1.2 蒙特卡洛仿真

蒙特卡洛分析是一种统计仿真技术，用于IC设计中评估工艺变异对电路性能的影响。它涉及在指定范围内随机采样工艺参数，并执行重复仿真以捕捉电路响应的统计分布。在IC设计中，工艺变异可能导致电路性能偏差，影响时序、功耗和良率等重要指标。蒙特卡洛分析使设计人员能够量化与这些变异相关的不确定性，并评估满足设计规格的可能性。

通过模拟随机变异，蒙特卡洛分析为不同的电路性能参数提供统计信息，例如均值、标准差和良率估计。这些信息帮助设计人员识别潜在的设计问题，优化电路性能，并就设计裕度、权衡和可靠性做出明智的决策。

##### 10.1.3 蒙特卡洛仿真的挑战

然而，传统的蒙特卡洛方法有一个缺点：它通常需要大量的仿真才能提供更准确的设计良率图景[5, 6]。进行大量的仿真可能极其耗时，对满足紧迫的项目截止日期构成挑战。设计人员经常面临两难选择：为了时间牺牲准确性，还是投入大量时间运行广泛的仿真。

##### 10.1.4 快速蒙特卡洛仿真

为了应对这一挑战，研究人员和工程师开发了先进技术，这些技术提供与传统蒙特卡洛仿真相同水平的准确性，但运行次数显著减少。这些技术利用智能采样方法、统计分析和先进算法来高效地探索设计空间并识别关键设计参数[7-9]。通过关注这些参数，设计人员可以更有效地调整它们，以提高良率和性能。

要求高可靠性的设计，例如汽车系统，由于其耗时性，在仅依赖传统蒙特卡洛分析时面临挑战。这些设计通常需要4-6西格玛水平的良率估计[10]。然而，我们的算法提供了一种解决方案，无需进行传统蒙特卡洛分析通常所需的数百万或数十亿次仿真，即可准确预测4-6西格玛水平的电路良率。这是通过缩放西格玛采样[11]等技术实现的，该技术逐步缩放变异性，允许使用更大的缩放因子进行良率估计，以及K-Sigma角点算法[12]、最差样本算法[1]等先进算法。这些技术在处理非线性行为方面的准确性以及在管理大量统计参数和规格方面的效率已得到证明。它们为复杂设计（特别是那些优先考虑高可靠性的设计）的良率估计提供了一种更高效、更有效的方法。

通过采用这些先进的蒙特卡洛技术，设计人员获得了将仿真时间从数周减少到仅数百次运行的优势，同时保持准确性。仿真时间的大幅减少使设计人员能够在不牺牲分析彻底性的情况下满足项目截止日期。此外，它允许设计人员对其设计的良率充满信心，而无需在仿真上花费过多时间。

##### 10.1.5 工具评估的设计验证

在为半导体设计公司评估快速蒙特卡洛工具时，至关重要的是确保你考虑了所有表现出显著变化和偏斜蒙特卡洛输出的设计类型。以下是进行这种详尽评估的几个原因：

1.  **全面评估**：通过纳入具有偏斜蒙特卡洛输出的广泛变化设计，你可以彻底评估工具在不同场景下的性能。这使你能够评估工具在处理多样化设计特性和统计分布时的准确性、效率和可靠性。
2.  **现实代表性**：半导体设计通常表现出复杂且不均匀的变化，导致蒙特卡洛输出偏斜。通过在评估中纳入此类设计，你创建了对现实世界设计场景中所面临挑战的更现实的表示。这确保了工具能够有效处理和分析这些设计的复杂性。
3.  **鲁棒性验证**：在具有偏斜蒙特卡洛输出的设计上评估工具的性能，有助于验证其鲁棒性和适应性。它使你能够确定工具是否能够准确捕捉和分析非正态统计行为并提供可靠的结果。这种验证对于确保工具能够处理各种设计场景而不损害准确性至关重要。
4.  **决策信心**：通过在多样化设计（包括具有偏斜输出的设计）上详尽评估快速蒙特卡洛工具，你可以对其能力更有信心。它使你能够就工具是否适合你的特定设计需求做出明智的决定。在更广泛的设计谱系上评估工具，降低了在应用于特定设计类型时可能出现的潜在局限性或偏差的风险。

除此之外，半导体设计在不断发展，未来可能会出现新的挑战。在评估期间考虑广泛的设计，可以评估工具应对即将到来的设计复杂性的潜力，并确保其长期适用性。

总之，在全面的设计集合（包括具有不同特性和偏斜输出的设计）上评估快速蒙特卡洛工具，可以对其性能、适应性以及在半导体设计应用中的适用性提供更稳健的评估。

#### 10.2 仿真设置与工具概述

本实验使用来自 PrimeSim Continuum 设计套件的 Synopsys PrimeSim XA。在 PrimeSim XA 上执行蒙特卡洛分析涉及设置仿真环境并执行必要的步骤以捕获统计变化。以下是该过程的概述：

1.  **仿真设置**：
    (a) 设计设置：设置仿真所需的设计文件和必要的库。这包括网表、模型以及其他任何特定于设计的文件。
    (b) 模型设置：指定仿真所需的模型和参数，包括工艺角、温度和电压条件。
    (c) 蒙特卡洛配置：定义蒙特卡洛分析设置，例如要生成的迭代次数或样本数、随机变化的统计分布，以及数据收集的任何特定要求。
2.  **蒙特卡洛分析执行**：
    (a) 运行蒙特卡洛仿真：在 PrimeSim XA 中执行蒙特卡洛仿真命令，提供必要的参数和选项。
    (b) 迭代生成：PrimeSim XA 将根据定义的统计分布，为指定的设计参数生成随机变化。这些变化代表了在给定统计约束内的可能值范围。
    (c) 电路仿真：对于每次蒙特卡洛迭代，PrimeSim XA 将使用随机生成的参数值对电路进行仿真。这涉及求解电路方程并分析电路在这些变化下的行为。
    (d) 数据收集：收集每次蒙特卡洛迭代的所需电路性能指标或结果。这些指标可能包括时序延迟、功耗、信号完整性或任何其他相关参数。
    (e) 统计分析：使用统计技术分析收集的数据，以提取有意义的见解。计算统计度量，如均值、标准差、良率或任何其他相关的统计指标，以评估电路在所考虑变化下的行为和变异性。
3.  **结果可视化与解释**：
    (a) 绘图：使用直方图、散点图、良率曲线或其他适当的可视化方法，可视化电路性能指标的统计分布。
    (b) 解释：解释结果以理解变化对电路性能的影响。根据分析结果识别设计敏感性、优化参数或做出明智的决策。

```
.MEASURE TRAN tdelay TRIG V(XITOP:xibankbot:xipage_r:xilio:xilio_mux8:xilio_first:xilio_wa_ll:xilio_top.xibase.xisa_ctrl.s_aemb) VAL=pvddmp*0.1 FALL=1 FROM=1.50u TO=1.56u TRIG V(XITOP:xibankbot:xipage_r:xilio:xilio_mux8:xilio_first:xilio_wa_ll:xilio_top.xibase.rdcmm) VAL=pvddmp*0.1 RISE=1 FROM=1.50u TO=1.56u
.extract label=signal1_fall (xdnwn (v(XITOP:xibankbot:xipage_r:xilio:xilio_mux8:xilio_first:xilio_wa_ll:xilio_top.xibase.x), pvddmp*0.1, 1.50u, 1.56u ))
.extract label=signal2_rise (xup (v(XITOP:xibankbot:xipage_r:xilio:xilio_mux8:xilio_first:xilio_wa_ll:xilio_top.xibase.rdcmm),pvddmp*0.1, 1.50u, 1.56u ))
.extract label=tphl (signal1_fall - signal2_rise)
```

图 10.3. HSPICE 语法中的测量和提取语句。

```
1 *
2 * PrimeSim XA linux64 S-2021.09  (built 06:18:22 Aug 26 2021)
3 * build id: 7232024
4 * Copyright (C)  2021 Synopsys Inc. All rights reserved.
5 *
6 
7 meas variable = tdelay
8 nominal        = 1.947534e-10
9 mean           = 1.944671e-10
10 varian         = 1.162189e-22
11 stddev(1-sigma)           = 1.078049e-11
12 avgdev         = 8.654974e-12
13 min            = 1.590366e-10
14 max            = 2.31661e-10
15 median         = 1.946958e-10
16 run_min        = 1994
17 run_max        = 956
18 run_median     = 168, 1757
19 
20 1.626679e-10 , nb = 12 , freq = 0.006 |
21 1.699303e-10 , nb = 47 , freq = 0.0235 |*
22 1.771927e-10 , nb = 152 , freq = 0.076 |***
23 1.844552e-10 , nb = 340 , freq = 0.17 |********
24 1.917176e-10 , nb = 496 , freq = 0.248 |***********
25 1.9898e-10 , nb = 496 , freq = 0.248 |***********
26 2.062425e-10 , nb = 309 , freq = 0.1545 |*******
27 2.135049e-10 , nb = 120 , freq = 0.06 |***
28 2.207673e-10 , nb = 26 , freq = 0.013 |
29 2.280298e-10 , nb = 2 , freq = 0.001 |
```

图 10.4. 蒙特卡洛仿真结果。

图 10.3 展示了为记录 18 nm 存储器设计中感兴趣的量而编写的测量语句，该设计针对 minANmaxAP 工艺角进行了蒙特卡洛分析。

仿真在 PrimeSim XA 上运行，启用了多核（n = 2）选项和分布式处理（dp=10）。日志文件的截图如图 10.4 所示。

#### 10.3 使用 Python 分析仿真结果

为了分析存储在分布式位置并通过脚本整合到逗号分隔值（CSV）文件中的仿真结果，此处提供的代码是一个用于执行蒙特卡洛数据分析的 Python 脚本。它导入必要的包，从 CSV 文件读取数据，计算统计信息，并生成带有拟合概率分布函数（PDF）曲线的直方图。

以下是代码的分解说明：

导入包：在脚本开头导入所需的包。这些包括用于数值操作的 numpy、用于与操作系统交互的 os、用于数据操作的 pandas、用于绘图的 matplotlib.pyplot，以及用于正态分布的 scipy.stats.norm。

```
# Importing Packages

import numpy as np
import os
import pandas as pd
import matplotlib.pyplot as plt
from scipy.stats import norm
```

设置当前工作目录（cwd）：使用 os.getcwd 函数获取 cwd。然后将 cwd 打印到控制台。

```
cwd = os.getcwd()
print(cwd)
```

加载数据：脚本使用 pd.read_csv 从指定路径读取 CSV 文件中的数据。该文件包含名为 'index' 和 'delay' 的两列。数据存储在名为 mcdataframe 的 pandas DataFrame 中。然后脚本将 DataFrame 的前五行及其形状（行数和列数）打印到控制台。

```
coln = ['index', 'delay']
mcdataframe = pd.read_csv(
    '/prj/arcad/users/singhab2/simulation/simulationjob3/TESTCASE_MONTE_MC/sigmaResults4/tfile.csv',
    names=coln)
print(mcdataframe.head(5))
print(mcdataframe.shape)
```

统计计算：使用 mcdataframe.loc[:,'delay'] 提取 DataFrame 的 'delay' 列，并赋值给变量 data。使用 scipy.stats 中的 norm.fit 函数估计 'delay' 数据的正态分布参数（均值和标准差）。计算出的均值和标准差分别存储在变量 mu 和 std 中。将均值和标准差打印到控制台。

```
# Statistics start
data = mcdataframe.loc[:, 'delay']
mu, std = norm.fit(mcdataframe.loc[:, 'delay'])
print(mu, std)
```

绘图：使用 plt.hist 绘制 'delay' 数据的直方图。bins 参数确定直方图中的分箱数量。density 参数设置为 True 以对直方图进行归一化。alpha 参数控制直方图条的透明度，color 参数将颜色设置为红色。使用 scipy.stats 中的 norm.pdf 绘制 PDF 曲线。PDF 是针对跨越 'delay' 数据最小值和最大值的一系列值（x）计算的。计算出的 PDF 值存储在变量 p 中。使用 plt.axvline 绘制垂直线以指示 sigma 值（均值 ± 标准差）和两倍 sigma 值。标题，图表的x轴标签和y轴标签分别通过`plt.title`、`plt.xlabel`和`plt.ylabel`进行设置。最后，使用`plt.show`来显示图表。

```python
# Plot the histogram
plt.hist(data, bins=100, density=True, alpha=0.7, color='r')

# plot the probability distribution function
xmin, xmax = plt.xlim()
x = np.linspace(xmin, xmax, 300)
p = norm.pdf(x, mu, std)
plt.plot(x, p, linewidth=2, color='b')

# Plotting vertical lines for sigma values
plt.axvline(x=mu-std, linestyle='-.')
plt.axvline(x=mu+std, linestyle='-.')
plt.axvline(x=mu-2*std, linestyle='-.')
plt.axvline(x=mu+2*std, linestyle='-.')

title = "Fit results(2000 samples), BIN=100"
plt.title(title)
plt.xlabel("Delay Values")
plt.ylabel("Number of Occurrences")
# plt.legend(["Gaussian Curve", "Data Bins", "/mu /std values"], loc="upper right")
plt.show()
```

此代码允许对“延迟”数据的分布进行可视化，并拟合高斯曲线以分析其特征，并与sigma值进行比较（图10.5）。

![](img/e2c5f3d1c1e3c7eb4529388cb1b0cb24_294_0.png)

图10.5. 蒙特卡洛模拟数据拟合高斯分布。

在图10.5中，针对一个SRAM设计，模拟数据与高斯分布进行了对比分析。该分布略微左偏。

#### 10.4 结论

本章概述了使用Python进行快速蒙特卡洛工具评估以验证集成电路设计的方法。半导体技术的快速发展，尤其是在先进节点，给实现高良率和可靠性带来了新的挑战。蒙特卡洛分析已成为一种有价值的技术，用于捕捉电路行为的统计数据，并评估设计在各种变化下的性能。

通过在评估过程中利用Python，设计人员可以提高蒙特卡洛模拟的效率和效果。Python丰富的库和灵活的编程能力使得模拟设置、数据分析和结果可视化能够实现自动化。在Anaconda环境中集成Python，通过提供一套全面的科学计算工具，进一步增强了其能力。将Python与流行的EDA工具（如PrimeSim XA）结合使用，为快速蒙特卡洛工具评估提供了一个强大的框架。能够从模拟日志文件中提取相关数据、执行统计分析并使用Python脚本可视化结果，简化了验证过程，并为设计性能提供了宝贵的见解。

#### 10.5 未来展望

展望未来，这项研究有几个潜在的未来方向。一个重点可能是开发更先进的算法和方法，以实现高效的蒙特卡洛分析。这包括探索方差缩减方法、重要性采样和机器学习方法等技术，以进一步加速模拟并提高准确性。利用分布式计算框架和高性能计算集群可以显著减少模拟时间，并能够分析更大、更复杂的设计。

此外，使用Python验证集成电路设计可以扩展到设计验证的其他方面，例如可靠性分析、功耗优化和性能表征。Python的多功能性和在行业中的广泛采用使其成为解决集成电路设计验证中各种挑战的合适平台。

总之，利用Python进行快速蒙特卡洛工具评估为高效、准确地验证集成电路设计提供了一种有前景的方法。通过利用Python的强大功能并将其与最先进的EDA工具集成，设计人员可以克服先进节点带来的挑战，并确保其集成电路设计的可靠性和性能。

## 参考文献

[1] Zhang L, Liu H and Lewis S 2021 *Monte Carlo Analysis at Advanced Nodes* Cadence https://www.cadence.com/content/dam/cadence-www/global/en_US/documents/tools/custom-ic-analog-rf-design/monte-carlo-analysis-at-advanced-nodes-wp.pdf (accessed 27 August)

[2] Huard V, Parthasarathy C R, Bravaix A, Guerin C and Pion E 2009 CMOS device design-in reliability approach in advanced nodes *IEEE Int. Reliability Physics Symp.* pp 624–33

[3] Huang V, Kim J, Pentapati S, Lim S K and Naeemi A 2020 Modeling and benchmarking back end of the line technologies on circuit designs at advanced nodes *IEEE Int. Interconnect Technology Conf. (IITC)* pp 37–9

[4] McConaghy T and Drennan P 2011 Variation-aware custom IC design: Improving PVT and Monte Carlo analysis for design performance and parametric yield *Solido White Paper*

[5] Watanabe K and Sasaki M 2011 An efficient Monte-Carlo method for calculating free energy in long-range interacting systems *J. Phys. Soc. Jpn.* **80** 093001

[6] Hung H and Adzic V 2006 Monte Carlo simulation of device variations and mismatch in analog integrated circuits *Proc. NCUR*

[7] Bucher C G 1988 Adaptive sampling—an iterative fast Monte Carlo procedure *Struct. Saf.* **5** 119–26

[8] Singhee A and Rutenbar R A 2007 Statistical blockade: a novel method for very fast Monte Carlo simulation of rare circuit events, and its application *Design, Automation & Test in Europe Conf. & Exhibition (Nice, France)* pp 1–6

[9] Mahapatra S, Vaish V, Wasshuber C, Banerjee K and Ionescu A M 2004 Analytical modeling of single electron transistor for hybrid CMOS-SET analog IC design *IEEE Trans. Electron Devices* **51** 1772–82

[10] Balasubramanian S, Peters L, Fisher K, Dyck J, Song Y, Luque M, Higman J and Nigam T 2020 Hierarchical high sigma Monte Carlo simulation of SRAM Vmin shift by parts for automotive grade fail rate projection *IEEE Int. Integrated Reliability Workshop (IIRW)* pp 1–4

[11] Sun S, Li X, Liu H, Luo K and Gu B 2013 Fast statistical analysis of rare circuit failure events via scaled-sigma sampling for high-dimensional variation space *IEEE Trans. on Computer-Aided Design of Integrated Circuits and Systems* **vol 34** pp 1096–109

[12] Canelas A, Martins R, Póvoa R, Lourenço N and Horta N 2016 Yield optimization using k-means clustering algorithm to reduce Monte Carlo simulations *2016 13th Int. Conf. on Synthesis, Modeling, Analysis and Simulation Methods and Applications to Circuit Design* pp 1–4