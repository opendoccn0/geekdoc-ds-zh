

SpringerBriefs in 信息安全与密码学

Kwangjo Kim

## 实用后量子签名

基于 Python 的 FALCON 与 SOLMAE

![](img/6485958b4bd395b99ad35b415d3a38d1_0_0.png)

### SpringerBriefs in 信息安全与密码学

**主编**
杨翔，澳大利亚墨尔本斯威本科技大学

**丛书编辑**
李立群，英国吉尔福德萨里大学计算机科学系
Kim-Kwang Raymond Choo，美国德克萨斯州圣安东尼奥德克萨斯大学圣安东尼奥分校信息系统系
Sherman S. M. Chow，中国香港香港中文大学
Robert H. Deng，新加坡新加坡管理大学
Dieter Gollmann，德国汉堡汉堡工业大学 FB 4-14
Kuan-Ching Li，中国台湾台中静宜大学计算机科学与信息工程系
Javier Lopez，西班牙马拉加大学
Kui Ren，美国布法罗大学
Jianying Zhou，新加坡科技设计大学

本丛书旨在发展和传播对信息与网络安全系统背景下创新、范式、技术和密码学及相关研究进展的理解。

它出版关于这些领域以及深度案例研究的最新主题的简明、全面和连贯的概述。该丛书还提供了一个单一的覆盖点，涵盖先进和及时的新兴主题，并为可能尚未达到成熟水平以保证编写全面专著或教科书的核心概念提供了一个论坛。

它涉及安全、隐私、可用性和可靠性问题，也欢迎与网络安全研究相关的新兴技术，例如人工智能、云计算、网络物理系统和大数据分析。一些核心研究主题包括：

#### 基础与理论

- 用于网络安全的密码学
- 网络安全理论
- 可证明安全

#### 网络系统与安全网络

- 网络系统安全
- 网络安全
- 安全服务
- 社交网络安全与隐私
- 网络攻击与防御
- 数据驱动的网络安全
- 可信计算与系统

#### 应用与其他

- 硬件与设备安全
- 网络应用安全
- 网络安全的人文与社会方面

Kwangjo Kim

## 实用后量子签名

基于 Python 的 FALCON 与 SOLMAE

![](img/6485958b4bd395b99ad35b415d3a38d1_3_0.png)

Kwangjo Kim
计算学院
韩国科学技术院 (KAIST) / 国际网络安全研究所 (IRCS)
韩国大田

ISSN 2731-9555
ISSN 2731-9563 (电子版)
SpringerBriefs in 信息安全与密码学
ISBN 978-3-031-81249-1
ISBN 978-3-031-81250-7 (电子书)
https://doi.org/10.1007/978-3-031-81250-7

© 编者（如适用）和作者，根据与 Springer Nature Switzerland AG 2025 的独家许可

本作品受版权保护。所有权利均由出版商独家和完全许可，无论涉及材料的全部还是部分，特别是重印、插图重用、朗诵、广播、在微缩胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过现在已知或将来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信本书中的建议和信息在出版之日是真实和准确的。出版商、作者或编辑均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图和机构隶属关系中的管辖权主张保持中立。

本 Springer 印记由注册公司 Springer Nature Switzerland AG 出版
注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

如果处置本产品，请回收纸张。

## 前言

当前的数字签名方法，如 RSA (Rivest-Shamir-Adleman)、DSA (数字签名算法) 和 ECDSA (椭圆曲线数字签名算法)，在数学理解方面相对直接。虽然签名和验证过程因使用的密钥而异，但这些操作所需的时间在这些算法中几乎相同。然而，在量子计算时代，密码学方法必须同时抵御当前的经典攻击和未来的量子攻击。实现这一点需要更深入地理解代数几何、格理论、高斯采样以及高效的多项式计算技术，如 FFT (快速傅里叶变换) 和 NTT (数论变换)，这些对于大多数基于格的密码系统至关重要。

FALCON 算法在经过七年的全球评估后，被选为 NIST (美国国家标准与技术研究院) 后量子密码 (PQC) 标准化项目的决赛入围者，它是一种基于 NTRU (N-th degree TRUncated polynomial) 格问题的哈希签名数字签名方案，位于 GPV 框架内。与其他抗量子签名方案如 DILITHIUM 和 SPHINCS+ 相比，FALCON 的公钥和签名的组合大小显著更小。

在 FALCON 发布之后，SOLMAE 算法于 2021 年推出。与 FALCON 一样，SOLMAE 是另一种在 GPV (Genry Peikert Vaikuntanathan) 框架内运行的哈希签名方案，但它简化了 FALCON 复杂的签名过程。FALCON 和 SOLMAE 都已用 Python 实现，与其他低级编程语言相比，使其更易于理解和使用。为了增强对其功能的理解，我们开发了 Python 脚本，逐步检查每个算法，分解结果和底层的数学概念。

本专著可作为本科生和研究生、从业者、工程师以及任何对后量子数字签名感兴趣的人的入门或教育教科书。本材料旨在以易于理解的方式呈现复杂的密码学概念。

本专著强调：

- 清晰性和重点：书名清楚地表明本书是关于*后量子签名*的，这是现代密码学领域一个关键且及时的主题。
- 实用方法：*实用*一词表明本书将侧重于动手、可应用的知识，这对希望实现这些密码技术的读者很有吸引力。
- 具体算法：在书名中直接提及 FALCON 和 SOLMAE 突出了所涵盖的具体后量子签名方案，吸引对这些算法特别感兴趣的读者。
- 编程语言：包含*基于 Python*告知读者本书将提供使用 Python 的实现示例或练习，Python 是此类目的的流行语言。

韩国龙仁
2024年12月

Kwangjo Kim

## 致谢

作者向设计 SOLMAE 初始版本的志愿者小组表示诚挚的感谢。该小组包括 Mehdi Tibouchi、Alexandre Wallet、Thomas Espitau、Akira Takahashi 和 Yang Yu。作者还感谢 Seungki Kim 和 YeonJun Kim 为准备 SOLMAE 修订规范所做的贡献。

我要感谢我的高中朋友们，他们在 2014 年 8 月从法国霞慕尼开始，徒步勃朗峰一周，陪伴我并帮助激发了本专著的部分概念。

> 我将本专著献给我已故的父母，他们的爱和牺牲为我的力量和韧性奠定了基础。感谢我的妻子 Nami Jang 和我的家人给予的大力支持。在龙仁俯瞰石城山的山丘上。

# 目录

- 1 引言 ........................................................................ 1
- 2 符号与定义 ................................................................. 5
- 3 FALCON 算法 ............................................................... 11
- 4 SOLMAE 算法 ............................................................... 19
- 5 Python 基础 .................................................................. 27
- 6 使用 Python 验证 FALCON .................................................. 31
- 7 使用 Python 验证 SOLMAE ................................................. 61
- 8 结论 ........................................................................ 79
- 参考文献 ........................................................................ 81
- 索引 ............................................................................ 85

## 关于作者

**金光祚** 于1980年和1983年分别获得韩国延世大学电子工程学士和硕士学位，并于1991年获得日本横滨国立大学电气与计算机工程博士学位。1979年至1997年，他在电子通信研究院工作，担任编码一科科长。他曾担任多个重要访问职位，包括2005年在麻省理工学院和加州大学圣地亚哥分校、2012年在阿联酋哈利法科学技术研究大学、2013年在印度尼西亚万隆理工学院的访问教授。金教授于2021年8月从韩国科学技术院退休（他自1998年起在此工作），此后一直担任国际网络安全研究所（IRCS，https://ircs.re.kr）所长，该研究所是经韩国政府批准的非营利组织。他也是韩国科学技术院计算机学院和信息安全研究生院的荣休教授，以及韩国信息密码学会的名誉会长。金教授在密码学领域做出了重大贡献。他于2000年至2004年担任国际密码学研究协会理事会成员，并于2005年至2008年担任亚洲密码学指导委员会主席。他于2009年担任韩国信息密码学会主席，并于2017年至2021年担任国际信息处理联合会TC-11的韩国代表。最近，他被任命为克利夫兰州立大学电气与计算机工程系的兼职教员，任期为2025至2028财年。

他因在密码学设计、教育和领导力方面的贡献，以及对国际密码学研究协会和亚太密码学社区的模范服务，而被授予国际密码学研究协会首位韩国会士的荣誉。除了领导职务外，金教授还担任了2020年亚洲密码学会议（线上）和2021年PQCrypto会议（混合）的大会主席，这两个会议均在韩国大田举行，还包括2014年在韩国釜山举行的CHES会议和2004年在韩国济州岛举行的亚洲密码学会议等。

他与M.E. Aminanto和H.C.Tanuwidjaja合著了《使用深度学习的网络入侵检测——一种特征学习方法》（2018年），并与H.C. Tanuwidjaja合著了《隐私保护深度学习——全面综述》（2021年），这两本书均由Springer网络安全系统与网络简报出版。

他于2023年被斯坦福大学评为世界顶尖2%科学家之一，并且是SOLMAE（一种比FALCON更快、更高效的量子安全签名方案，FALCON于2021年被NIST选为FIPS标准）在Python中实现的关键人物。根据2024年谷歌学术数据，金教授的H指数为48，被引用次数为10,295次，他被引用最多的论文是与F. Zhang合著并在2002年亚洲密码学会议上发表的“基于身份的盲签名和环签名”，该论文已被引用814次。

金教授目前的研究兴趣包括密码学理论与实践、网络安全及其应用，持有10项国际专利和20项国内专利。

更多详情，请访问：[https://caislab.kaist.ac.kr/kkj](https://caislab.kaist.ac.kr/kkj)。

## 缩略语

- **CRYSTALS**：代数格密码套件
- **DH**：Diffie Hellman
- **DS**：数字签名
- **DSA**：数字签名算法
- **ECDSA**：椭圆曲线数字签名算法
- **FALCON**：基于NTRU的快速傅里叶格紧凑签名
- **FFT**：快速傅里叶变换
- **FIPS**：联邦信息处理标准
- **GPV**：Gentry Peikert Vaikuntanathan
- **GSO**：格拉姆-施密特正交化
- **KAT**：已知答案测试
- **KEM**：密钥封装机制
- **NIST**：国家标准与技术研究院
- **NTRU**：数论使用或N次截断多项式
- **NTT**：数论变换
- **PQC**：后量子密码学
- **RSA**：Rivest Shamir Adelmann
- **SAGA**：统计可接受的高斯分布
- **SOLMAE**：用于长期消息认证和加密的安全算法

## 算法列表

1. FALCON 的密钥生成
2. FALCON 的签名
3. 压缩
4. 解压缩
5. FALCON 的验证
6. SOLMAE 的密钥生成
7. SOLMAE 的签名
8. SOLMAE 的验证

## 图表列表

- 图 3.1 FALCON 的谱系树 ................................................ 12
- 图 3.2 FALCON 密钥生成流程图 ........................................ 13
- 图 3.3 FALCON 签名流程图 ............................................ 15
- 图 4.1 SOLMAE 概览 ....................................................... 20
- 图 4.2 SOLMAE 密钥生成流程图 ....................................... 21
- 图 4.3 SOLMAE 签名流程图 ........................................... 23
- 图 5.1 Visual Studio Code 屏幕截图 ..................................... 29
- 图 5.2 我的PC环境中已安装的包 ................................. 30
- 图 6.1 test_split_and_merge() 的输出 ........................................ 34
- 图 6.2 脚本6.3中用于FFT的phi16_roots .................................. 35
- 图 6.3 检查ftt.py的输出 ................................................ 37
- 图 6.4 脚本6.6中用于NTT的phi16_roots .................................. 39
- 图 6.5 检查ntt.py的输出 ................................................ 39
- 图 6.6 检查ntrugen.py的输出 ........................................... 40
- 图 6.7 六个测试用例的输出 .................................................. 42
- 图 6.8 参数描述 ................................................ 43
- 图 6.9 FALCON-512和FALCON-1024的各种参数具体值 ... 44
- 图 6.10 test_samplerz的输出 ................................................ 45
- 图 6.11 生成的随机整数与理想高斯分布的比较 .............. 46
- 图 6.12 FALCON-512的5次ffnp()测试输出 ............................... 48
- 图 6.13 FALCON-1024的5次ffnp()测试输出 .............................. 49
- 图 6.14 执行FALCON-512的三组密钥对和签名示例 ........... 51
- 图 6.15 执行FALCON-1024的三组密钥对和签名示例 ......... 52
- 图 6.16 test.py中使用的测试计算机规格 ....................... 52
- 图 6.17 执行test.py所消耗的时间（毫秒） ............................... 59
- 图 7.1 solmae_params.py的输出 ............................................. 65
- 图 7.2 Unifcrown.py的散点图 ........................................... 66
- 图 7.3 检查N_sampler.py的散点图和QQ图 ........................ 68
- 图 7.4 执行SOLMAE-512的Pairgen.py的示例输出 ........................................................................ 70
- 图 7.5 执行SOLMAE-1024的Pairgen.py的示例输出 ....................................................................... 71
- 图 7.6 执行SOLMAE-512的keygen.py的示例输出 ........................................................................ 74
- 图 7.7 执行SOLMAE-1024的keygen.py的示例输出 ....................................................................... 74
- 图 7.8 SOLMAE-512的密钥生成、签名和验证过程的两次测试 ........................................................................ 77
- 图 7.9 SOLMAE-1024的密钥生成、签名和验证过程的两次测试 ....................................................................... 78

## 第一章 引言

密码学的历史始于对明文字母的简单替换，例如凯撒密码[20]。在第一次世界大战和第二次世界大战期间，采用了使用多重转子等的机械加密设备。现代密码学始于1949年，受到香农题为“保密系统的通信理论”的开创性论文[42]的影响。

现代密码学的目标是通过互联网或其他渠道保障信息传输、存储和处理的安全，防止未经授权的恶意第三方进行非法窃听、篡改和伪造。这种密码学涉及一个加密过程，该过程以明文和密钥作为输入，以及一个解密过程，该过程以密文和密钥作为输入，产生与原始明文相同的解密消息。如果两个过程使用相同的密钥，则称为秘密密钥或对称密钥密码学。如果使用不同的密钥，其中一个公开，另一个保密（或秘密），则称为公钥或非对称密钥密码学。

密码学提供多种安全服务，例如*机密性*，它确保即使第三方窃听，也能在传输介质或信道上进行安全通信。它还提供*认证*，防止第三方故意篡改或伪造消息，保证消息的*完整性*，并包括*身份识别*，用于区分合法和非法实体。密码学包括密码编码学（设计能够抵御各种已知攻击方法的安全密码系统）和密码分析学（使用攻击算法和工具针对公开数据来发现秘密信息）。密码设计者必须确保他们的系统不仅能够抵御已知攻击，还能在预期的使用期内抵御未来的攻击。另一方面，密码分析学家使用最好的可用计算机，利用密码漏洞和统计特性，在可行的时间范围内从密文中恢复明文或密钥。例如，一个*n*位密钥加密需要*O*(2<sup>*n*</sup>)的搜索空间，如果当前技术无法实际探索这个搜索空间，则认为该密码系统是安全的。目前，最小密钥长度为128位，常用高达256位。NIST在FIPS 197 [31]中标准化了AES-128和AES-256算法，这些算法在全球范围内广泛使用。

另一方面，公钥密码学于1976年由Diffie和Hellman（DH）[1]首次提出，作为一种双方希望通过交换公钥进行公开通信的方法，然后使用他们的私钥生成一个只有他们知道的共享秘密。

这种DH方法的安全性依赖于从公钥推导出私钥必须是不可行的这一事实，这个问题被称为离散对数问题。为了抵御数字计算机攻击，DH中使用的模数必须至少为2048位，最高可达8192位。

1977年，RSA（Rivest Shamir Adleman）[40]方法扩展了DH方法，提出了RSA公钥密码系统，该系统在加密和解密过程中使用两个大素数的乘积进行模幂运算。RSA的安全性基于大数分解问题的困难性，目前，模数大小范围从2048位到8192位，以确保抵御数字攻击的安全性。1985年和1987年，Miller [29]和Koblitz [25]同时提出了使用椭圆曲线的密钥交换系统，该系统将DH方法的模数大小减少了六倍。该方法基于椭圆曲线离散对数问题，目前密钥大小范围从256位到521位。

像RSA方法这样的公钥密码系统根据密钥用途分为两类：密钥封装机制（KEM），用于安全地共享随机生成的会话密钥；以及数字签名（DS），用于确保消息完整性。在KEM中，使用接收者的公钥加密一个随机会话密钥，并使用其私钥解密以共享会话密钥。在DS中，发送者（或签名者）对消息进行哈希以创建摘要，然后使用其私钥对其进行签名。接收者（或验证者）使用公钥验证签名。如果验证匹配，则接受消息；否则，拒绝。因此，发送者使用私钥对消息进行签名，而接收者使用公钥验证签名。当前的数字签名（DS）方法分为哈希-签名[14]方法和Fiat-Shamir-with-aborts [27]方法。

基于RSA的签名方法存在伪造风险，因此ElGamal [5]提出了一种基于离散对数问题的概率签名方案。NIST将其作为标准算法采用，并在FIPS 186-4 [32]中定义了数字签名算法（DSA），建议密钥大小至少为2048位。NIST还在FIPS 186-4 [32]中将DSA扩展到椭圆曲线，建立了ECDSA算法，密钥大小范围从256位到521位。

1999年，Shor [43]提出了一种在假想量子计算机上运行的高效随机算法，可以在多项式时间内解决整数分解和离散对数问题。当时构建这种强大计算环境的构想是难以想象的。目前，由于IBM量子计算[19]的激进路线图，使用量子计算机攻击当前（或经典）安全系统的威胁预计已近在咫尺。

我们非常关注所谓的*先收集，后解密*攻击[45]，这是一种监控策略，依赖于获取并长期存储当前无法读取的加密数据，等待未来可能的解密技术突破，使其变得可读。

由于对量子计算机的大量研究，如果构建出大规模量子计算机，可以破解许多基于当前使用的数论难题的公钥密码系统。2016年，NIST [37]启动了后量子密码学（PQC）项目，旨在征集、评估和标准化一种或多种全球范围内用于KEM和DS的抗量子密码算法。经过几轮筛选，NIST最终于2022年选择了CRYSTALS-Kyber [41]用于KEM，以及CRYSTALS-DILITHIUM [28]、FALCON [9]¹和SPHINCS+ [18]用于DS。KYBER、DILITHIUM和SPHINCS+的FIPS PUB标准分别于2024年在[33, 34]和[35]中发布。截至撰写本专著时，FALCON的FIPS PUB标准仍在制定中。

受此NIST PQC项目的影响，由KpqC工作组[26]领导的韩国密码学界呼吁在2022年10月底前征集韩国PQC候选算法。在提交截止日期前，共提交了7个KEM候选算法和8个DS候选算法参加KpqC竞赛，详细信息可在https://kpqc.or.kr/获取。

SOLMAE是量子**安**全的长期消息**认**证和**加**密算法的首字母缩写，作为DS候选算法之一提交给KpqC竞赛，它是一种基于格的签名方案，灵感来源于Gentry等人[12]提出的基于哈希-签名签名范式的几项开创性工作。SOLMAE的设计灵感来自FALCON。一些新的理论基础在MITAKA [7]的介绍中奠定，同时保持了FALCON的安全级别，具有NIST的五个安全级别I到V。从高层次来看，SOLMAE*免费*（即不损失效率）地消除了采样过程固有的技术复杂性及其从实现角度带来的大部分复杂性。这种理论上的简单性转化为更快的操作速度，同时保持签名和验证密钥的大小，并允许FALCON所不具备的额外特性，例如享受更廉价的掩码和可并行化。

RSA和DH方法可以通过数论知识来理解，但要深入理解FALCON和SOLMAE，不仅需要理解代数知识和高斯采样技术，还需要对格理论和多项式算术有基础性的理解。即使阅读了两种签名方法的规范，也需要大量的数学背景知识，使其难以掌握。由于实现了这两种方法的Python包是公开可用的，本专著尽量减少数学解释，而是旨在帮助任何人通过Python脚本轻松理解这两种方法。

本专著的组织结构如下：在第2章中，我们定义了本专著中使用的符号和定义。在第3章和第4章中，我们概述了

> ¹ 它代表首字母缩写：**F**ast **F**ourier **l**attice-based **c**ompact signatures over **N**TRU。

## 第2章
符号与定义

### 2.1 矩阵、向量与标量

矩阵通常用粗体大写字母表示（例如 **B**），向量用粗体小写字母表示（例如 **v**），标量（包括多项式）用斜体表示（例如 $s$）。我们采用行向量约定。矩阵 **B** 的转置可记为 $\mathbf{B}^\mathrm{t}$。向量 $\mathbf{x} = (x_1, \ldots, x_d)$ 的 $\ell_2$-范数为 $\|\mathbf{x}\| = (\sum_i |x_i|^2)^{1/2}$，其 $\ell_\infty$-范数为 $\|\mathbf{x}\|_\infty = \max_i |x_i|$。需要注意的是，对于多项式 $f$，本专著中*不*使用 $f'$ 来表示其导数。

### 2.2 商环

令 $\mathbb{Z}$ 和 $\mathbb{N}$ 分别表示整数集和从1开始的所有自然数集。$\mathbb{Q}$ 和 $\mathbb{R}$ 分别表示有理数集和实数集。对于 $q \in \mathbb{N}^\times$，我们用 $\mathbb{Z}_q$ 表示商环 $\mathbb{Z}/q\mathbb{Z}$。在 FALCON 和 SOLMAE 中，整数模数 $q = 12\,289$ 是素数，因此 $\mathbb{Z}_q$ 也是一个有限域。我们用 $\mathbb{Z}_q^\times$ 表示 $\mathbb{Z}_q$ 的可逆元群，用 $\varphi$ 表示欧拉函数：由于 $q$ 是素数，$\varphi(q) = |\mathbb{Z}_q^\times| = q - 1 = 3 \cdot 2^{12}$。为方便起见，我们将环 $\mathbb{Q}[x]/(\phi)$、$\mathbb{Z}[x]/(\phi)$ 和 $\mathbb{R}[x]/(\phi)$（其中 $\phi$ 是首一极小多项式）分别简写为 $Q$、$\mathbb{Z}$ 和 $K_{\mathbb{R}}$。

### 2.3 数域

令 $a = \sum_{i=0}^{d-1} a_i x^i$ 和 $b = \sum_{i=0}^{d-1} b_i x^i$ 为数域 $Q = \mathbb{Q}[x]/(\phi)$ 中的任意元素。我们记 $a^*$ 并称之为 $a$ 的（埃尔米特）伴随元，它是 $Q$ 中满足以下条件的唯一元素：对于 $\phi$ 的任意根 $\zeta$，$a^*(\zeta) = \overline{a(\zeta)}$，其中 $\overline{\cdot}$ 是 $\mathbb{C}$ 上通常的复共轭。对于 $\phi = x^d + 1$，埃尔米特伴随元 $a^*$ 可以简单表示为：

$$a^* = a_0 - \sum_{i=1}^{d-1} a_i x^{d-i} \qquad (2.1)$$

我们将此定义扩展到向量和矩阵：矩阵 $\mathbf{B} \in Q^{n \times m}$（或向量 $\mathbf{v}$）的伴随元 $\mathbf{B}^*$ 是其转置（或 $\mathbf{v}$）的逐元素伴随元：

$$\mathbf{B} = \begin{bmatrix} a & b \\ c & d \end{bmatrix} \quad \Leftrightarrow \quad \mathbf{B}^* = \begin{bmatrix} a^* & c^* \\ b^* & d^* \end{bmatrix} \qquad (2.2)$$

### 2.4 内积

$Q$ 上的内积 $\langle \cdot, \cdot \rangle$ 及其相关范数 $\| \cdot \|$ 定义为：

$$\langle a, b \rangle = \frac{1}{\deg(\phi)} \sum_{0 < i \leq d} \varphi_i(a) \cdot \overline{\varphi_i(b)} \qquad (2.3)$$

$$\|a\| = \sqrt{\langle a, a \rangle} \qquad (2.4)$$

这些定义可以扩展到向量：对于 $Q^n$ 中的 $u = (u_i)$ 和 $v = (v_i)$，$\langle u, v \rangle = \sum_i \langle u_i, v_i \rangle$。对于我们选择的 $\phi$，内积与通常的逐系数内积一致：

$$\langle a, b \rangle = \sum_{0 \leq i < d} a_i b_i; \qquad (2.5)$$

从算法角度看，如果多项式采用 FFT 表示，使用公式 (2.3) 计算内积或范数最为简便；如果采用系数表示，则使用公式 (2.5)。在公式 (2.3) 和 (2.5) 中令 $b = a$，我们得到

$$\|\varphi(a)\| = \sqrt{d} \cdot \|a\|. \qquad (2.6)$$

其中 $\| \cdot \|$ 是欧几里得范数。由于我们知道

$$\|\varphi(a)\| = \sqrt{2} \cdot \|(Re(\varphi_1(a)), Im(\varphi_1(a)), \cdots Re(\varphi_{d/2}(a)), Im(\varphi_{d/2}(a)))\|, \qquad (2.7)$$

因此得到

$\|(Re(\varphi_1(a)), Im(\varphi_1(a)), \cdots Re(\varphi_{d/2}(a)), Im(\varphi_{d/2}(a)))\| = \sqrt{\frac{d}{2}} \cdot \|a\|.$

如果 $a \in K_{\mathbb{R}}$ 服从 $d$ 维标准正态分布，已知

$(Re(\varphi_1(a)), Im(\varphi_1(a)), \cdots Re(\varphi_{d/2}(a)), Im(\varphi_{d/2}(a)))$ 服从 $N_{d/2}$，

其中 $N_{d/2}$ 表示均值为零、方差为 $\frac{d}{2} \cdot I_d$（即单位矩阵）的连续高斯分布。

### 2.5 格

格是 $\mathbb{R}^n$ 的一个离散子群。等价地，它是从 $\mathbb{R}^n$ 的一个基 $\mathbf{B}$ 获得的*整数*线性组合的集合。格的体积是其任意基的 $\det \mathbf{B}$。

### 2.6 环格

对于环 $Q = \mathbb{Q}[x]/(\phi)$ 和 $\mathcal{Z} = \mathbb{Z}[x]/(\phi)$，正整数 $m \ge n$，以及满秩矩阵 $\mathbf{B} \in Q^{n \times m}$，我们用 $\Lambda(\mathbf{B})$ 表示并称之为由 $\mathbf{B}$ 生成的格，即集合 $\mathcal{Z}^n \cdot \mathbf{B} = \{z\mathbf{B} \mid z \in \mathcal{Z}^n\}$。扩展而言，如果存在矩阵 $\mathbf{B}$ 使得 $\Lambda = \Lambda(\mathbf{B})$，则集合 $\Lambda$ 是一个格。如果 $q\mathbb{Z}^m \subseteq \Lambda$，我们可以说 $\Lambda \subseteq \mathbb{Z}^m$ 是一个 $q$-元格。

### 2.7 NTRU 格

令 $q$ 为整数，$f \in \mathbb{Z}[x]/(x^d + 1)$ 且 $f$ 模 $q$ 可逆（等价地，$\det[f]$ 与 $q$ 互质）。令 $h = g/f \bmod q$，并考虑与 $h$ 相关的 NTRU 模：

$\mathcal{M}_{\text{NTRU}} = \{(u, v) \in K_{\mathbb{R}}^2 : hu - v = 0 \bmod q\}$，

及其格版本

$\mathcal{L}_{\text{NTRU}} = \{(\mathbf{u}, \mathbf{v}) \in \mathbb{Z}^{2d} : [h]\mathbf{u} - \mathbf{v} = 0 \bmod q\}$。

该格的体积为 $q^d$。在 $K_{\mathbb{R}}$ 上，它由 $(f, g)$ 和任何满足 $fG - gF = q$ 的 $(F, G)$ 生成。对于这样一对 $(f, g)$，$(F, G)$，这意味着 $\mathcal{L}_{\text{NTRU}}$ 具有如下形式的基：

$$\mathbf{B}_{f,g} = \begin{bmatrix} [f] & [F] \\ [g] & [G] \end{bmatrix}.$$

可以验证 $([h], -\text{Id}_d) \cdot \mathbf{B}_{f,g} = 0 \pmod q$，因此验证密钥是 $h$。NTRU-search 问题是：给定 $h = g/f \pmod q$，找到任意 $(f' = x^i f, g' = x^i g)$。在其判定变体中，必须区分 $h = g/f \pmod q$ 和均匀随机的 $h \in R_q := \mathbb{Z}[x]/(q, x^d + 1) = (\mathbb{Z}/q\mathbb{Z})[x]/(x^d + 1)$。假设对于大的 $d$，这些问题都是难以处理的。

### 2.8 DFT 表示

对于 $d = 2^n$，我们使用 $\phi(x) = x^d + 1$。它是 $\mathbb{Z}[x]$ 中的首一多项式，在 $\mathbb{Q}[x]$ 中不可约，且在 $\mathbb{C}$ 上有互异的根。那么 $\xi_j = \exp(i(2j - 1)\pi/d)$（$j = 1, 2, \cdots d$）是 $\phi(x)$ 的根。对于 $f = \sum f_i x^i \in K_{\mathbb{R}}$，我们定义系数表示为 $\mathbf{f} = (f_0, f_1, \cdots f_{d-1})$，离散傅里叶变换（DFT）表示为 $\varphi(f) = (\varphi_1(f), \cdots, \varphi_d(f))$。

### 2.9 离散高斯分布

对于 $\sigma, \mu \in \mathbb{R}$ 且 $\sigma > 0$，我们定义高斯函数 $\rho_{\sigma,\mu}$ 为 $\rho_{\sigma,\mu}(x) = \exp(-|x-\mu|^2/2\sigma^2)$，整数上的离散高斯分布 $D_{\mathbb{Z},\sigma,\mu}$ 为：

$$D_{\mathbb{Z},\sigma,\mu}(x) = \frac{\rho_{\sigma,\mu}(x)}{\sum_{z \in \mathbb{Z}} \rho_{\sigma,\mu}(z)} \qquad (2.10)$$

当参数 $\mu$ 等于零时，可以省略。

### 2.10 格拉姆-施密特正交化

任何矩阵 $\mathbf{B} \in Q^{n \times m}$ 都可以分解如下：

$$\mathbf{B} = \mathbf{L} \times \tilde{\mathbf{B}} \qquad (2.11)$$其中 $\mathbf{L}$ 是下三角矩阵，对角线元素为1，且 $\tilde{\mathbf{B}}$ 的行向量 $\tilde{b}_i$ 满足当 $i \neq j$ 时 $\langle \tilde{b}_i, \tilde{b}_j \rangle = 0$。当 $\mathbf{B}$ 是满秩矩阵时，此分解是唯一的，称为格拉姆-施密特正交化（或GSO）。我们也将 $\mathbf{B}$ 的格拉姆-施密特范数定义为以下值：

$$\|\mathbf{B}\|_{GS} = \max_{\tilde{b}_i \in \tilde{\mathbf{B}}} \|\tilde{b}_i\| \qquad (2.12)$$

### 2.11 $	ext{LDL}^*$ 分解

$\text{LDL}^*$ 分解将任意满秩格拉姆矩阵表示为 $\text{LDL}^*$ 的乘积形式，其中 $\mathbf{L} \in \mathbb{Q}^{n \times n}$ 是下三角矩阵且对角线元素为1，$\mathbf{D} \in \mathbb{Q}^{n \times n}$ 是对角矩阵。$\text{LDL}^*$ 分解与GSO密切相关：对于一个基 $\mathbf{B}$，存在唯一的GSO $\mathbf{B} = \mathbf{L} \cdot \tilde{\mathbf{B}}$；对于一个满秩格拉姆矩阵 $\mathbf{G}$，存在唯一的 $\text{LDL}^*$ 分解 $\mathbf{G} = \mathbf{LDL}^*$。如果 $\mathbf{G} = \mathbf{BB}^*$，那么 $\mathbf{G} = \mathbf{L} \cdot (\mathbf{BB}^*) \cdot \mathbf{L}^*$ 就是 $\mathbf{G}$ 的一个有效的 $\text{LDL}^*$ 分解。由于两种分解都是唯一的，两种情况下的矩阵 $\mathbf{L}$ 实际上是相同的。简而言之：

$$[\mathbf{L} \cdot \tilde{\mathbf{B}} \text{ 是 } \mathbf{B} \text{ 的 GSO}] \Leftrightarrow [\mathbf{L} \cdot (\mathbf{BB}^*) \cdot \mathbf{L}^* \text{ 是 } (\mathbf{BB}^*) \text{ 的 } \text{LDL}^* \text{ 分解}]. \qquad (2.13)$$

我们介绍这两种等价分解的原因在于，GSO在基于格的密码学中是一个更熟悉的概念，而使用 $\text{LDL}^*$ 分解则更快，因此从算法角度来看更有意义。

# 第3章
## FALCON算法

### 3.1 概述

Hoffstein等人[16]在1997年提出了一种基于多项式环的新公钥密码系统，作为RSA和DH的替代方案，后两者的困难性分别基于整数分解和离散对数问题等数论难题。他们与Lieman共同创立了所谓的NTRU¹密码系统公司，并启动了一个开源的基于格的密码学项目，包含两个算法：用于加密/解密的NTRUENCRYPT和用于数字签名的NTRUSIGN。它们的安全性依赖于在截断多项式环中将某些多项式分解为两个具有非常小系数的多项式之商的假定困难性。

NTRUSIGN是基于GGH签名方案[13]设计的，该方案于1995年提出，基于在格中求解最近向量问题（CVP），并且在加密、解密、签名和验证的计算时间上渐近地比RSA更高效，所有这些时间在自然安全参数下都是二次的。签名者通过使用一个好基来解决代表消息的点上的CVP，从而证明其知道该格的一个好基；验证者使用同一格的一个坏基来验证所考虑的签名实际上是一个格点，并且与消息点足够接近。

另一方面，Min等人[30]利用给定消息和签名对的零化多项式来生成有效签名，指出了NTRUSIGN的可延展性弱点。Nguyen和Regev[36]在2006年成功地对原始的GGH签名方案（包括NTRUSIGN）进行了密码分析，从许多已知签名中提取了秘密信息，这些签名的特征是多变量优化问题。他们的实验表明，90,000个签名足以恢复NTRUSIGN-251的私钥。

¹ Number Theorists ‘R’ Us，或数论研究单元，或N次截断多项式环。

简而言之，FALCON遵循Gentry等人[12]在2008年引入的一个框架，我们简称其为GPV框架，应用于NTRU格上，并使用典型的“哈希-签名”范式。他们的高层思想如下：

- 1. 公钥是一个 $q$-进格的长基。
- 2. 私钥是（本质上）同一格的短基。
- 3. 在签名过程中，签名者：
    - (a) 生成一个随机值 $salt$；
    - (b) 计算一个目标值 $\mathbf{c} = H(M||salt)$，其中 $H$ 是一个哈希函数，将输入映射到一个随机外观的点（在格上）；
    - (c) 利用其对短基的知识，计算一个接近目标 $\mathbf{c}$ 的格点 $\mathbf{v}$；
    - (d) 输出 $(salt, \mathbf{s})$，其中 $\mathbf{s} = \mathbf{c} - \mathbf{v}$。
- 4. 验证者接受签名 $(salt, \mathbf{s})$ 当且仅当：
    - (a) 向量 $\mathbf{s}$ 是短的；
    - (b) $H(M||salt) - \mathbf{s}$ 是由其公钥生成的格上的一个点。

只有签名者应该能够*高效地*计算出足够接近任意目标的 $v$。这是一个解码问题，当已知一个由*短*向量组成的基时可以解决。另一方面，任何想要检查签名有效性的人应该能够验证格成员资格。FALCON的 $KeyGen$、$Sign$ 和 $Verif$ 过程将在后面章节中通过重述原始规范[9]进行简要介绍。图3.1展示了FALCON的谱系树。详情读者可参考[9]。

![](img/6485958b4bd395b99ad35b415d3a38d1_25_0.png)

**图 3.1** FALCON的谱系树

### 3.2 FALCON的密钥生成

对于NTRU格这一类格，一个陷门对是 $(h, \mathbf{B}_{f,g})$，其中 $h = f^{-1}g$，$\mathbf{B}_{f,g}$ 是 $\mathcal{L}_{\text{NTRU}}$ 上的一个陷门基。Pornin和Prest[38]证明，可以从短多项式 $f, g \in \mathcal{Z}$ 在 $O(d \log d)$ 时间内计算出一个补全 $(F, G)$。在实践中，他们的实现对于这个技术过程来说是尽可能高效的：在FALCON中它被称为NtruSolve。他们的算法仅依赖于底层环，现在对于 $\mathbb{Z}[x]/(x^d + 1)$（其中 $d = 2^n$）有一个稳定的版本。

图3.2展示了FALCON密钥生成过程的流程图。算法1描述了FALCON密钥生成的伪代码。读者可以参考[9]中的算法5和6分别了解如何执行ntrugen和ntrusolve。此外，[9]中的算法8和9分别解释了LDL*和ffLDL*的过程。

![](img/6485958b4bd395b99ad35b415d3a38d1_26_0.png)

图 3.2 FALCON的KeyGen流程图

```
**算法 1 FALCON的KeyGen**
**输入：** 一个首一多项式 $\phi \in \mathbb{Z}[x]$，一个模数 $q$
**输出：** 一个私钥 $sk$，一个公钥 $pk$
1: $f, g, F, G \leftarrow \text{NtruGen}(\phi, q)$ // 求解NTRU方程
2: $\mathbf{B} \leftarrow \begin{bmatrix} g & -f \\ G & -F \end{bmatrix}$;
3: $\hat{\mathbf{B}} \leftarrow \text{FFT}(\mathbf{B})$ // 对每个 $\{g, -f, G, -F\}$ 计算FFT
4: $\mathbf{G} \leftarrow \hat{\mathbf{B}} \times \hat{\mathbf{B}}^*$;
5: $\mathbf{T} \leftarrow \text{ffLDL}^*(\mathbf{G})$ // 计算LDL*树
6: for each leaf of $\mathbf{T}$ do
7: $\quad leaf.value \leftarrow \sigma / \sqrt{leaf.value}$ // 归一化步骤
8: $sk \leftarrow (\hat{\mathbf{B}}, \mathbf{T})$;
9: $h \leftarrow gf^{-1} \mod q$;
10: $pk \leftarrow h$;
11: **return** $sk, pk$
```

### 3.3 FALCON的签名

在高层次上，FALCON中的签名过程首先从消息 $M$ 和一个盐值 $r$ 计算出一个哈希值 $\mathbf{c} \in \mathbb{Z}_q[x]/(\phi)$，然后使用私钥 $f, g, F, G$ 生成两个短值 $(\mathbf{s}_1, \mathbf{s}_2)$，使得 $\mathbf{s}_1 + \mathbf{s}_2 h = \mathbf{c} \bmod q$。一个有趣的特性是，只要验证者可以获得 $h$，签名 $(\mathbf{s}_1, \mathbf{s}_2)$ 的*前半部分*就需要随消息一起发送。这源于定义这些格的恒等式 $h \mathbf{s}_1 = \mathbf{s}_2 \bmod q$，我们将在Verif算法描述中看到。

FALCON签名的核心是使用ffSampling（[9]中的算法11），它对存储在FALCON树 $\mathbf{T}$（在FALCON的KeyGen过程中）中的 $\mathbf{t} = (\mathbf{t}_0, \mathbf{t}_1) \in (\mathbb{Q}[x]/(\phi))^2$ 的系数应用基于高斯分布的随机舍入。

这个快速傅里叶采样算法可以看作是Klein著名的陷门采样器的递归版本，但*不能并行计算*，也被称为GPV采样器。Klein的采样器使用矩阵 $\mathbf{L}$ 和格拉姆-施密特向量的范数作为陷门，而FALCON使用的是这些矩阵中非平凡元素的树。请注意，Fouque等人[10]通过一维高斯采样器实现中的计时侧信道，提出了FALCON中格拉姆-施密特范数泄露的问题。

FALCON不能为一个消息输出两个不同的签名。GPV框架的这个众所周知的问题可以通过多种方式解决，例如，使用有状态方案或通过哈希随机化。FALCON出于效率考虑选择了后一种解决方案。在实践中，$\mathsf{Sign}$ 添加一个随机“盐” $r \in \{0, 1\}^k$，其中 $k$ 足够大，使得不幸的消息碰撞不太可能发生，即它哈希的是 $(r \| M)$ 而不是 $M$。然后签名是 $\mathsf{sig} = (r, \mathsf{Compress}(\mathbf{s}_1))$。

图3.3和算法2分别概述了FALCON的签名过程并展示了其伪代码。

读者可以参考[9]中的算法11了解如何执行 $\mathsf{ffsampling}$。[9]中算法15所示的 $\mathsf{SamplerZ}$，对于给定范围内的输入 $\mu$ 和 $\sigma'$，以同步方式输出一个整数 $z \sim D_{\mathbb{Z}, \sigma', \mu}$。

#### 3.3.1 压缩与解压缩算法

FALCON 规范 [9] 建议采用编码和解码算法来减小密钥和签名的大小。为完整起见，我们分别提供算法 3 和算法 4 所示的压缩和解压缩函数描述。请注意，默认情况下 $slen = 8 \cdot |sgn| - 320$，其中 $|sgn|$ 表示以字节为单位的签名大小。压缩和解压缩技术是通用的，不会影响安全级别。

```
算法 3 压缩

输入：一个多项式 $s = \sum_{i=0}^{d-1} s_i X^i \in R = \mathbb{Z}[X]/(X^d + 1)$ 和一个整数 $slen$。
输出：$s$ 的比特大小为 $slen$ 的压缩表示 $str$，或 $\perp$
1: $str \leftarrow \{\}$
2: for $i = 0$ to $d - 1$ do
3:     $str \leftarrow (str \parallel b)$，其中若 $s_i < 0$ 则 $b = 1$，否则 $b = 0$；
4:     $str \leftarrow (str \parallel b_6 b_5 \cdots b_0)$，其中 $b_j = (|s_i| \gg j)\&0\text{x}1$；
5:     $k \leftarrow |s_i| \gg 7$；
6:     $str \leftarrow (str \parallel 0^k 1)$
7: end for
8: if $|str| > slen$ then
9:     $str \leftarrow \perp$；
10: else
11:     $str \leftarrow (str \parallel 0^{slen-|str|})$
12: end if
13: return $str$
```

```
算法 4 解压缩

输入：一个比特大小为 $slen$ 的比特串 $str$
输出：一个多项式 $s = \sum_{i=0}^{d-1} s_i X^i \in R = \mathbb{Z}[X]/(X^d + 1)$ 或 $\perp$
1: if $|str| \neq slen$ then
2:     return $\perp$；
3: end if
4: for $i = 0$ to $d - 1$ do
5:     $s'_i \leftarrow \sum_{j=0}^{6} 2^{6-j} str[1 + j]$；
6:     $k \leftarrow 0$；
7:     while $str[8 + k] = 0$ do
8:         $k \leftarrow k + 1$
9:     end while
10:     $s_i \leftarrow (-1)^{str[0]} \cdot (s'_i + 2^7 k)$；
11:     if $s_i = 0$ and $str[0] = 1$ then
12:         return $\perp$
13:     end if
14:     $str \leftarrow str[9 + k : ]$
15: end for
16: if $|str| \neq 0^{|str|}$ then
17:     return $\perp$；
18: end if
19: return $s = \sum_{i=0}^{d-1} s_i X^i$
```

### 3.4 FALCON 的验证

该方案的最后一步描述起来相对简单。收到签名 $(r, s)$ 和消息 $M$ 后，验证者将 $\mathbf{s}$ 解压缩为多项式 $\mathbf{s}_1$ 和 $\mathbf{c} = (0, \mathrm{H}(r \| M))$，然后希望恢复完整的签名向量 $\mathbf{v} = (\mathbf{s}_1, \mathbf{s}_2)$。如果 $\mathbf{v}$ 是一个有效签名，则验证等式为 $(h, -1) \cdot (\mathbf{c} - \mathbf{v}) = -\mathrm{H}(r \| M) - h\mathbf{s}_1 + \mathbf{s}_2 \bmod q = 0$，或者等价地，验证者可以计算

$$\mathbf{s}_2 = \mathrm{H}(r \| M) + h\mathbf{s}_1 \bmod q.$$

这在环 $R_q$ 中计算，并且对于模数 $q$ 的良好选择，可以使用数论变换（NTT）非常高效地完成。FALCON 目前遵循 $q = 12\,289$ 的标准选择，因为 NTT 格式下的乘法相当于 $\mathbb{Z}/q\mathbb{Z}$ 中的 $d$ 次整数乘法。最后一步是检查 $\|(\mathbf{s}_1, \mathbf{s}_2)\|^2 \leq \gamma^2$：只有在这种情况下才接受签名。拒绝边界 $\gamma$ 来自 [24] 中描述为算法 4 的 Sample 输出向量的期望长度。

由于它们本质上是高斯分布的，因此集中在它们的标准差周围；一个“松弛”参数 $\tau = 1.042$ 被调整以确保 Sample 生成的 90% 向量能够通过循环：

$$\gamma = \tau \cdot \sigma_{\mathrm{sig}} \cdot \sqrt{2d}.$$

算法 5 展示了 FALCON 验证过程的伪代码。

```
算法 5 FALCON 验证

输入：$M$ 上的签名 $(r, s)$，公钥 $\mathrm{pk} = h$，边界 $\gamma$。
输出：接受或拒绝。
1: $\mathbf{s}_1 \leftarrow \mathrm{Decompress}(s)$
2: $\mathbf{c} \leftarrow \mathrm{H}(r \| M)$
3: $\mathbf{s}_2 \leftarrow \mathbf{c} + h\mathbf{s}_1 \bmod q$
4:
5: if $\|(\mathbf{s}_1, \mathbf{s}_2)\|^2 > \gamma^2$ then
6:     return 拒绝。
7: else
8:     return 接受。
9: end if
```

# 第 4 章
## SOLMAE 算法

### 4.1 概述

受 FALCON 设计的启发，Espitau 等人提出了所谓的 MITAKA [6]，以减少 FALCON 的一些缺点。从高层次来看，它消除了采样过程固有的技术性，以及从实现角度来看的大部分由此产生的复杂性，而且是*免费的*，即没有效率损失。我们设计的简单性转化为更快的操作，同时保持签名和验证密钥的大小，此外还允许 FALCON 中没有的额外特性，例如享受更低成本的掩码，并且可并行化。2023 年，Espitau 等人 [8] 提出了所谓的 ANTRAG，旨在改进 MITAKA，同时不损失安全性，覆盖从 512 到 1024 次分圆环的所有 NIST 安全级别 I 到 V，在特定分圆多项式下的素数模数下，但不仅限于 2 的幂。

SOLMAE 充分利用了 FALCON、MITAKA 和 ANTRAG 的所有优势，是另一种基于 NTRU 陷门的量子安全签名，并在与 FALCON *相同的安全性和优势*下实现了*更好的性能*，而 FALCON 仅专注于 NIST I 和 V 级别的安全性。更准确地说，SOLMAE 在 FALCON、MITAKA 和 ANTRAG 之间提供了“三个世界的最佳”。总体而言，SOLMAE 总结在图 4.1 中。有关 SOLMAE 的详细信息，请参阅 [24]。

本节中提到的所有对象的更多细节将在后面找到。在这里，我们专注于我们方案原则背后的大致框架，将细节保持在最低限度。虽然其前身 FALCON 可以概括为“GPV 框架的高效实例化”，但 SOLMAE 更进一步。图 4.1 中方框背后的内容如下：

- 一个**优化调优的密钥生成算法**，将我们新采样器的安全性提升到 FALCON 的水平；¹
- **混合采样器**是一种更快、更简单、可并行化且可掩码的高斯采样器，用于生成签名；
- **易于实现**，通过结合 MITAKA 和 ANTRAG 的所有优势，使实际应用更快、更简单。

另一方面，其他技术需要调整密钥生成和签名过程。

### 4.2 SOLMAE 的密钥生成

这里的一个重要问题是，并非所有对 $(f, g)$、$(F, G)$ 都能为 [24] 中描述为算法 4 的 Sample 提供良好的陷门对。像 FALCON 和 MITAKA 这样的方案通过在所有可能的基中进行筛选，找到达到 Sample 过程可接受质量的基来解决这个技术问题。这种技术成本很高，并且使用了许多技巧来实现可接受的 KeyGen。*通过完全重新设计如何找到高质量的基，绕过了这个筛选程序。* 这改进了 KeyGen 的运行时间，也增加了 Sample 提供的安全性。无论如何，请注意 NtruSolve 的运行时间在很大程度上主导了 KeyGen 的总时间：这是不可避免的，因为基补全算法需要处理相当大的整数和相对高精度的浮点运算。

在过程结束时，私钥不仅包含私有基，还包含 Sign 和 Sample 所需的数据。这些额外信息可以是

¹ 这对应于 NIST-I 和 NIST-V 的要求。

由 $K_{\mathbb{R}}$ 中的元素表示，并在 NtruSolve 过程中或结束时计算。总而言之，KeyGen 输出：

$\mathbf{sk} = (\mathbf{b}_1 = (f, g), \mathbf{b}_2 = (F, G), \widetilde{\mathbf{b}}_2 = (\widetilde{F}, \widetilde{G}), \Sigma_1, \Sigma_2, \beta_1, \beta_2)),$
$\mathbf{pk} = (h, q, \sigma_{\text{sig}}, \eta),$

其中我们回顾 $h = g/f \mod q$。这些参数及其实际值表在 [24] 中有更详细的描述。非正式地说，它们对应于以下内容：

- $(f, g), (F, G)$ 是与 $h$ 相关联的格 $\mathcal{L}_{\text{NTRU}}$ 的一个好基，其质量为 $Q(f, g) = \alpha$，而 $\widetilde{\mathbf{b}}_2$ 是 $(F, G)$ 相对于 $(f, g)$ 的 Gram-Schmidt 正交化；
- $\sigma_{\text{sig}}, \eta$ 分别是签名向量的标准差，以及“$\mathbb{Z}^d$ 的平滑参数”的一个紧上界；
- $\Sigma_1, \Sigma_2 \in K_{\mathbb{R}}$ 表示 Sample 中两个中间高斯采样的协方差矩阵；
- 向量 $\beta_1, \beta_2 \in K_{\mathbb{R}}^2$ 表示从 $K_{\mathbb{R}}^2$ 到 $K_{\mathbb{R}} \cdot \mathbf{b}_1$ 和 $K_{\mathbb{R}} \cdot \mathbf{b}_2$ 的正交投影。换句话说，它们充当 $K_{\mathbb{R}}^2$ 中向量的“坐标获取”功能。它们被 Sample 使用，并为提高效率而预先计算。

算法 6 计算签名采样所需的数据，然后输出密钥对。请注意，NtruSolve 也可以计算采样数据和公钥，但为了清晰起见，伪代码将这些任务交给了 SOLMAE 的 KeyGen。图 4.2 概述了 SOLMAE 的密钥生成过程。

![](img/6485958b4bd395b99ad35b415d3a38d1_33_0.png)

**图 4.2** SOLMAE 的 KeyGen 流程图

#### 算法 6 SOLMAE 的 KeyGen

输入：一个模数 $q$，一个目标质量参数 $1 < \alpha$，参数 $\sigma_{\text{sig}}, \eta > 0$
输出：一个 NTRU 格 $\mathcal{L}_{\text{NTRU}}$ 的基 $((f, g), (F, G)) \in R^2$，满足 $Q(f, g) = \alpha$；

```
1: while $f$ 在模 $q$ 下可逆 do
2:     $\mathbf{b}_1 := (f, g) \leftarrow \text{PairGen}(q, \alpha, R_-, R_+)$ // 在 $R_-$ 和 $R_+$ 之间计算秘密基
3: end while
4: $\mathbf{b}_2 := (F, G) \leftarrow \text{NtruSolve}(q, f, g)$:
5: $h \leftarrow g/f \mod q$ // 公钥数据计算
6: $\gamma \leftarrow 1.1 \cdot \sigma_{\text{sig}} \cdot \sqrt{2d}$ // 签名长度的容差
7: $\beta_1 \leftarrow \frac{1}{\langle \mathbf{b}_1, \mathbf{b}_1 \rangle_K} \cdot \mathbf{b}_1$ // 采样数据计算，在傅里叶域中
8: $\Sigma_1 \leftarrow \sqrt{\frac{\sigma_{\text{sig}}^2}{\langle \mathbf{b}_1, \mathbf{b}_1 \rangle_K} - \eta^2}$
9: $\widetilde{\mathbf{b}}_2 := (\widetilde{F}, \widetilde{G}) \leftarrow \mathbf{b}_2 - \langle \beta_1, \mathbf{b}_2 \rangle \cdot \mathbf{b}_1$
10: $\beta_2 \leftarrow \frac{1}{\langle \widetilde{\mathbf{b}}_2, \widetilde{\mathbf{b}}_2 \rangle_K} \cdot \widetilde{\mathbf{b}}_2$
11: $\Sigma_2 \leftarrow \sqrt{\frac{\sigma_{\text{sig}}^2}{\langle \widetilde{\mathbf{b}}_2, \widetilde{\mathbf{b}}_2 \rangle_K} - \eta^2}$
12: $\text{sk} \leftarrow (\mathbf{b}_1, \mathbf{b}_2, \widetilde{\mathbf{b}}_2, \Sigma_1, \Sigma_2, \beta_1, \beta_2)$
13: $\text{pk} \leftarrow (q, h, \sigma_{\text{sig}}, \eta, \gamma)$
14: return $\text{sk}, \text{pk}$
```

两个子程序 PairGen 和 NtruSolve 的功能描述如下：

1.  PairGen 算法生成 $d$ 个复数 $(x_j e^{i\theta_j})_{j \le d/2}$，$(y_j e^{i\theta_j})_{j \le d/2}$，作为 $K_{\mathbb{R}}$ 中两个实多项式 $f^{\mathbb{R}}$，$g^{\mathbb{R}}$ 的 FFT 表示。这些复数的模在平面环形区域中采样，其内外半径设置为与 UniCrown [24] 的目标 $Q(f, g)$ 匹配。然后它通过舍入找到接近的元素 $f, g \in \mathbb{Z}$，除非舍入误差可能过大。当过程结束时，它输出一对 $(f, g)$，使得 $Q(f, g) = \alpha$，其中 $\alpha$ 取决于安全级别。
2.  NtruSolve 正是 Pornin 和 Prest 的算法及实现 [38]。它以 $(f, g) \in \mathbb{Z}^2$ 和一个模数 $q$ 作为输入，并输出 $(F, G) \in \mathbb{Z}^2$，使得 $(f, g), (F, G)$ 是与 $h = g/f \mod q$ 相关联的 $\mathcal{L}_{\text{NTRU}}$ 的一个基。它通过递归地使用子域塔来求解 $\mathbb{Z}$ 中的类 Bézout 方程 $fG - gF = q$，以实现最优效率。

### 4.3 SOLMAE 的签名

回顾 NTRU 格存在于 $\mathbb{R}^{2d}$ 中。它们的结构也有助于简化原像计算。实际上，签名者只需要计算 $\mathbf{m} = \text{H}(M) \in \mathbb{R}^d$，因为这样 $\mathbf{c} = (0, \mathbf{m})$ 就是一个有效的原像：相应的多项式满足 $(h, 1) \cdot \mathbf{c} = \mathbf{m}$。

与 FALCON 的 Sign 过程一样，一个有趣的特性是，只需将签名 $(\mathbf{s}_1, \mathbf{s}_2) \in \mathcal{L}_{\text{NTRU}}$ 的前半部分与消息一起发送，

![](img/6485958b4bd395b99ad35b415d3a38d1_35_0.png)

只要验证者可以获得 $h$。这源于定义这些格的恒等式 $h\mathbf{s}_1 = \mathbf{s}_2 \bmod q$，我们将在 $\textit{Verif}$ 算法描述中看到。$^2$

由于它们作为高斯整数向量的性质，签名可以被编码以减少其比特表示的大小。$\text{Sample}$ 的标准差足够大，以至于一个坐标的 $\lfloor \log \sqrt{q} \rfloor$ 个最低有效位基本上是随机的。

在实践中，$\text{Sign}$ 添加一个随机“盐” $r \in \{0, 1\}^k$，其中 $k$ 足够大，使得不幸的消息碰撞不太可能发生，也就是说，它对 $(r||M)$ 进行哈希而不是 $M$——我们在这方面的分析与 FALCON 相同。然后使用第 3.3.1 节中陈述的算法 3，签名是 $\text{sig} = (r, \text{Compress}(\mathbf{s}_1))$。SOLMAE 不能像第 3.3 节中提到的 FALCON 那样为一条消息输出两个不同的签名。

图 4.3 概述了 SOLMAE 的签名过程，算法 7 显示了其伪代码。$\mathbb{Z}$-Sampler 等同于 FALCON 中使用的 $\textbf{SamplerZ}$。$\mathcal{N}$-Sampler（[24] 中的算法 10）指的是从高斯或正态分布中采样。关于 PeikertSampler，请参见 [24] 中的算法 5。

$^2$相同的恒等式也可以仅使用公钥 $h$ 的哈希来检查签名的有效性，这次需要同时发送 $\mathbf{s}_1$ 和 $\mathbf{s}_2$，但我们在此不考虑这种设置。

#### 算法 7 SOLMAE 的 Sign

```
输入：一条消息 $M \in \{0, 1\}^*$，一个元组 $\mathbf{sk} = ((f, g), (F, G), (\widetilde{F}, \widetilde{G}), \sigma_{\text{sig}}, \Sigma_1, \Sigma_2, \eta)$，一个拒绝参数 $\gamma > 0$。
输出：一对 $(r, \text{Compress}(s_1))$，其中 $r \in \{0, 1\}^{320}$ 且 $\|(s_1, s_2)\| \le \gamma$。
1: $r \leftarrow \mathcal{U}(\{0, 1\}^{320})$
2: $\mathbf{c} \leftarrow (0, \text{H}(r \| M))$
3: $\hat{\mathbf{c}} \leftarrow \text{FFT}(\mathbf{c})$
4: while $\|(\text{FFT}^{-1}(\hat{s}_1), \text{FFT}^{-1}(\hat{s}_2))\|^2 \le \gamma^2$ do
5: $(\hat{s}_1, \hat{s}_2) \leftarrow \hat{\mathbf{c}} - \text{Sample}(\hat{\mathbf{c}}, \mathbf{sk})$ // $(s_1, s_2) \leftarrow D_{\text{L}_{\text{NTRU}}, \mathbf{c}, \sigma_{\text{sig}}}$
6: end while
7: $s_1 \leftarrow \text{FFT}^{-1}(\hat{s}_1)$
8: $s \leftarrow \text{Compress}(s_1)$
9: return $(r, s)$
```

### 4.4 SOLMAE 的验证

该方案的最后一步如算法 8 所示，描述起来更简单。收到签名 $(r, s)$ 和消息 $M$ 后，验证者将 $s$ 解压缩为多项式 $s_1$，并将 $\mathbf{c} = (0, \text{H}(r \| M))$ 解压缩以恢复完整的签名向量 $\mathbf{v} = (s_1, s_2)$。如果 $\mathbf{v}$ 是一个有效的签名，则验证恒等式为 $(h, -1) \cdot (\mathbf{c} - \mathbf{v}) = -\text{H}(r \| M) - hs_1 + s_2 \bmod q = 0$，或者等效地，验证者可以计算

$$s_2 = \text{H}(r \| M) + hs_1 \bmod q.$$

这是在环 $R_q$ 中计算的，并且对于模数 $q$ 的良好选择，可以使用数论变换（NTT）非常高效地执行。我们目前遵循标准选择（如 FALCON 中）$q = 12,289$，因为 NTT 格式中的乘法相当于 $\mathbb{Z}/q\mathbb{Z}$ 中的 $d$ 次整数乘法。最后一步是检查 $\|(s_1, s_2)\|^2 \le \gamma^2$：只有在这种情况下才接受签名。

拒绝界限 $\gamma$ 来自 Sample 输出向量的预期长度。由于它们本质上是高斯分布的，它们集中在它们的标准差周围；一个“松弛”参数 $\tau = 1.042$ 被调整以确保 Sample 生成的 90% 的向量将通过循环：

$$\gamma = \tau \cdot \sigma_{\text{sig}} \cdot \sqrt{2d}.$$

#### 算法 8 SOLMAE 的验证

**输入：** 对 $M$ 的签名 $(r, s)$，公钥 $\mathrm{pk} = h$，边界 $\gamma$。

**输出：** 接受或拒绝。

```
1: $s_1 \leftarrow \mathrm{Decompress}(s)$;
2: $c \leftarrow \mathrm{H}(r \| M)$;
3: $s_2 \leftarrow c + h s_1 \bmod q$;
4: **if** $\|(s_1, s_2)\|^2 > \gamma^2$ **then**
5:     **return** Reject.
6: **else**
7:     **return** Accept.
8: **end if**
```

## 第 5 章
Python 基础

### 5.1 Python 编程语言

Python 编程语言，简称 Python，是一种高级、解释型的编程语言，以其简洁性和可读性而闻名。它由 Guido van Rossum 在 1980 年代末创建，如今已成为最受欢迎的编程语言之一，广泛应用于 Web 开发、科学计算、数据分析、人工智能等多个领域。

1. 主要特性：
- 清晰易读的语法：Python 简单、易于学习的语法强调可读性，使其成为初学者的绝佳选择，并降低了程序维护成本。
- 动态类型和绑定：这些特性使 Python 具有高度灵活性，适合快速应用开发。
- 模块化和代码重用：Python 支持模块和包，鼓励程序模块化和代码重用。
- 广泛的标准库：Python 附带了一个庞大的标准库，为几乎所有任务提供了工具和功能，并且还有额外的第三方模块可用。
- 跨平台：Python 代码无需修改即可在不同平台上运行，使其具有高度可移植性。
- 多种编程范式：Python 支持面向对象、过程式和函数式编程风格，允许开发者为项目选择最佳方法。
- 基于异常的错误处理：Python 通过引发异常来处理错误，这使得调试更容易。源代码级调试器允许检查变量、设置断点和单步执行代码。
- 可嵌入：Python 可以作为脚本接口嵌入到应用程序中，为大型系统增加灵活性。
- 可扩展性：Python 可以使用 C、C++、Java（用于 Jython）或 .NET 语言（用于 IronPython）编写的模块进行扩展。

2. 生产力：Python 快速的编辑-测试-调试循环提高了生产力。由于没有编译步骤，开发者可以快速迭代代码。调试过程简单直接，Python 的内省能力允许开发者在运行时检查和操作对象。

3. 流行的框架和库：
- Web 开发：Flask 和 Django 是构建 Web 应用程序的流行框架。
- 科学计算和数据分析：NumPy 和 Pandas 被广泛用于数据操作和分析。
- 人工智能和机器学习：TensorFlow、Keras 和 PyTorch 等库使 Python 成为 AI/ML 领域的热门选择。

总之，Python 的简洁性、灵活性和广泛的库支持使其成为处理各种任务的强大语言，对初学者和经验丰富的开发者都具有吸引力。

### 5.2 Windows 操作系统的 Python 环境

你可以从 https://code.visualstudio.com/download 为你的平台——Windows 10 或 11、Debian、Ubuntu 或 macOS 10.15+——下载 Visual Studio Code（或你偏好的 IDE 应用程序）。安装过程很简单；只需按照提供的说明操作即可。同样，要设置 Visual Studio Code，请解压 VSCode-win32-arm64-1.92.2.zip 压缩包（解压后大小：391,456,013 字节），并将其安装到你计算机上的所需文件夹中。在运行 Windows 操作系统的个人计算机上安装 WSL（Windows Subsystem for Linux）非常方便，它允许你在同一平台上验证你的程序在 Windows 和 Unix 操作系统上的工作情况。WSL 允许开发者在 Windows 应用程序旁边使用 Linux 命令行工具和实用程序，使得在 Linux 环境中进行软件开发、系统管理等任务变得更加容易，而无需离开 Windows 生态系统。最好安装 WSL 2.0，它于 2019 年推出，提供了更好的 Linux 软件兼容性、更快的文件 I/O 性能和完整的系统调用兼容性。对于 Unix 或 MacOS 平台，设置 Python 环境也很容易。图 5.1 显示了 Visual Studio Code 在 Windows 10 上的执行屏幕。最左边的窗口显示文件夹信息，右上角的窗口显示所选可执行文件的编辑屏幕，右下角的窗口显示执行终端。在此屏幕中，文件 `test_merge_and_split.py` 正在使用 Python 3.8.9 运行，右下角的窗口通过显示五个测试用例的结果来展示执行结果。其详细信息在第 6.1.1 节中描述。这种设置使得在个人计算机上直接编辑和执行 Python 脚本变得极其方便。

### 5.3 有用的 Python 包

要查看已安装的必要包，请在 Microsoft Visual Studio Code 中使用命令 `pip install list`，这将显示已安装的包，如图 5.2 所示。例如，你可能需要安装 numpy 等包。

| 包名 | 版本 |
| --- | --- |
| certifi | 2022.12.7 |
| charset-normalizer | 2.1.1 |
| contourpy | 1.0.6 |
| cycler | 0.11.0 |
| ecdsa | 0.19.0 |
| fonttools | 4.38.0 |
| idna | 3.4 |
| kiwisolver | 1.4.4 |
| matplotlib | 3.6.2 |
| Naked | 0.1.32 |
| numpy | 1.24.1 |
| packaging | 22.0 |
| pandas | 1.5.3 |
| Pillow | 9.3.0 |
| pip | 22.3.1 |
| pycryptodome | 3.16.0 |
| pycryptodome-test-vectors | 1.0.11 |
| pyparsing | 3.0.9 |
| python-dateutil | 2.8.2 |
| pytz | 2022.7.1 |
| PyYAML | 6.0 |
| requests | 2.28.1 |
| scipy | 1.10.1 |
| setuptools | 49.2.1 |
| shellescape | 3.8.1 |
| six | 1.16.0 |
| urllib3 | 1.26.13 |
| wheel | 0.41.2 |

图 5.2 我的 PC 环境中已安装的包

## 第 6 章
使用 Python 检查 FALCON

https://github.com/tprest/falcon.py 包含一个在 GitHub 仓库中用 Python 实现的 FALCON 后量子密码签名方案。该仓库包含以下文件（大致按依赖顺序排列）：

1. common.py 包含共享函数和常量
2. encoding.py 包含压缩和解压缩
3. rng.py 实现了一个基于 ChaCha20 的伪随机数生成器，对 KAT 有用（独立）
4. samplerz.py 实现了一个整数上的高斯采样器（独立）
5. fft_constants.py 包含 FFT 中使用的预计算常量
6. ntt_constants.py 包含 NTT 中使用的预计算常量
7. fft.py 实现了 $R[x]/(x^n + 1)$ 上的 FFT
8. ntt.py 实现了 $Z_q[x]/(x^n + 1)$ 上的 NTT
9. ntrugen.py 生成 $Z[x]/(x^n + 1)$ 中的多项式 $f, g, F, G$，使得 $f \cdot G - g \cdot F = q$
10. ffsampling.py 实现了快速傅里叶采样算法
11. falcon.py 实现了 FALCON
12. test.py 实现了测试以检查所有内容是否正确实现

在 ..\scripts 文件夹下包含一些有助于实现 FALCON、测试它以及理解参数/常量来源的文件。该仓库包含以下文件：

1. generate_constants.sage 可以在 SageMath 中使用，用于生成 FFT 和 NTT 常量。
2. parameters.py 是一个脚本，用于生成第 3 轮规范以及 C 实现中使用的参数。
3. saga.py 包含 SAGA（统计上可接受的高斯）测试 [17] 套件，用于测试高斯采样器。它在 test.py 中使用。
4. samplerz_KAT512.py 和 samplerz_KAT1024.py 包含整数采样器的测试向量。它们在 test.py 中使用。
5. sign_KAT.py 包含签名过程的测试向量。它在 test.py 中使用。

要执行 generate_constants.sage，需要熟悉 SageMath 编程语言（https://www.sagemath.org），这超出了本专著的范围。有关更多详细信息，请查阅相关参考文献。

### 6.1 FALCON 的实用模块

#### 6.1.1 检查 common.py

脚本 6.1 中的 Python 脚本在实现 FALCON 或 SOLMAE 时通常在其他 Python 脚本中使用。模数值 q 固定为 12,289，但可以根据你的具体应用进行调整。由于 FALCON 使用多项式算术，该脚本支持将多项式分成两个相等的部分，并将它们合并回一个多项式，如脚本 6.1 所示。common.py 中的 sqnorm(v) 定义在此测试中不需要。

```python
"""Contains methods and objects which are reused through multiple files."""
"""q is the integer modulus which is used in Falcon."""
q = 12 * 1024 + 1
def split(f):
    """Split a polynomial f in two polynomials.
    Args:
        f: a polynomial
    Format: coefficient
    """
    n = len(f)
    f0 = [f[2 * i + 0] for i in range(n // 2)]
    f1 = [f[2 * i + 1] for i in range(n // 2)]
    return [f0, f1]
def merge(f_list):
    """Merge two polynomials into a single polynomial f.
    Args:
        f_list: a list of polynomials
    Format: coefficient
    """
    f0, f1 = f_list
    n = 2 * len(f0)
    f = [0] * n
    for i in range(n // 2):
        f[2 * i + 0] = f0[i]
        f[2 * i + 1] = f1[i]
    return f
def sqnorm(v):
    """Compute the square euclidean norm of the vector v."""
```

#### 6.1.2 检查 fft.py

为了执行FFT（快速傅里叶变换）和IFFT（逆快速傅里叶变换），从而将多项式乘法的复杂度从学校方法中的 $O(n^2)$ 降低到 $O(n \log n)$，我们需要对脚本6.3中所示的具有实数值和复数值的多项式进行拆分和合并，该脚本我们之前已经检查过。

```python
def split_fft(f_fft):
    """Split a polynomial f in two polynomials.
    Args:
        f: a polynomial
    Format: FFT
    Corresponds to algorithm 1 (splitfft_2) of Falcon's documentation.
    """
    n = len(f_fft)
    w = roots_dict[n]
    f0_fft = [0] * (n // 2)
    f1_fft = [0] * (n // 2)
    for i in range(n // 2):
        f0_fft[i] = 0.5 * (f_fft[2 * i] + f_fft[2 * i + 1])
        f1_fft[i] = 0.5 * (f_fft[2 * i] - f_fft[2 * i + 1]) * w[2 * i].conjugate()
    return [f0_fft, f1_fft]

def merge_fft(f_list_fft):
    """Merge two or three polynomials into a single polynomial f.
    Args:
        f_list: a list of polynomials
    Format: FFT
    Corresponds to algorithm 2 (mergefft_2) of Falcon's documentation.
    """
    f0_fft, f1_fft = f_list_fft
    n = 2 * len(f0_fft)
    w = roots_dict[n]
    f_fft = [0] * n
    for i in range(n // 2):
        f_fft[2 * i + 0] = f0_fft[i] + w[2 * i] * f1_fft[i]
        f_fft[2 * i + 1] = f0_fft[i] - w[2 * i] * f1_fft[i]
    return f_fft
```

脚本 6.3 用于 fft.py 的多项式拆分与合并函数

```python
""" The roots of phi_16 = x^8 + 1
The second half of the roots are is the conjugates of the first half.
The root at index (2 * i + 1) is the negation of the root at index (2*i).
"""
phi16_roots = [0.923879532511287 + 0.382683432365090j,
               -0.923879532511287 - 0.382683432365090j,
               0.382683432365090 - 0.923879532511287j,
               -0.382683432365090 + 0.923879532511287j,
               0.923879532511287 - 0.382683432365090j,
               -0.923879532511287 + 0.382683432365090j,
               0.382683432365090 + 0.923879532511287j,
               -0.382683432365090 - 0.923879532511287j]
```

图 6.2 脚本 6.3 中用于 FFT 的 phi16_roots

为了正确运行脚本 6.3，我们需要调用由 generate_constants.sage 预先计算并存储在 fft_constants.py 部分中的 x^8+1 的 phi_16 根的计算列表，如图 6.2 所示。

脚本 6.4 展示了 FFT 和 IFFT 函数，它们使用 merge_fft()、split_fft() 和其他相关函数，递归地将时域中的实数转换为频域中的复数，反之亦然。

```python
def fft(f):
    """Compute the FFT of a polynomial mod (x ** n + 1).
    Args:  f: a polynomial
    Format: input as coefficients, output as FFT
    """
    n = len(f)
    if (n > 2):
        f0, f1 = split(f)
        f0_fft = fft(f0)
        f1_fft = fft(f1)
        f_fft = merge_fft([f0_fft, f1_fft])
    elif (n == 2):
        f_fft = [0] * n
        f_fft[0] = f[0] + 1j * f[1]
        f_fft[1] = f[0] - 1j * f[1]
    return f_fft

def ifft(f_fft):
    """Compute the inverse FFT of a polynomial mod (x ** n + 1).
    Args:    f: a FFT of a polynomial
    Format: input as FFT, output as coefficients
    """
    n = len(f_fft)
    if (n > 2):
        f0_fft, f1_fft = split_fft(f_fft)
        f0 = ifft(f0_fft)
        f1 = ifft(f1_fft)
        f = merge([f0, f1])
    elif (n == 2):
        f = [0] * n
        f[0] = f_fft[0].real
        f[1] = f_fft[0].imag
    return f
```

脚本 6.4 fft.py 中使用的 Python 函数

脚本 6.5 展示了一个测试程序，用于验证脚本 6.4 中所示的 FFT 和 IFFT 实现的正确性。

```python
from fft import fft,ifft
import numpy as np
def test_fft_ifft():
    # Define a polynomial of degree 8 (which has 9 coefficients)
    poly = [1, 2, 3, 4, 5, 6, 7, 8]
    print("\nBefore FFT:")
    print(np.array(poly))
    # Perform FFT
    fft_result = fft(poly)
    print("\nFFT Result:")
    print(np.array(fft_result))
    # Perform IFFT
    ifft_result = ifft(fft_result)
    print("\nIFFT Result:")
    print(np.array(ifft_result))
    # Check if IFFT result is close to original polynomial
    is_close = np.allclose(poly, ifft_result)
    print("\nTest passed:", is_close)
if __name__ =="__main__":
    # Run the test
    test_fft_ifft()
```

脚本 6.5 fft.py 的测试程序

```
Before FFT:
[1 2 3 4 5 6 7 8]

FFT Result:
[-8.13707118+25.13669746j  4.48021694 -0.99456184j
  3.3800856  -7.48302881j  4.27676865 +3.34089319j
-8.13707118-25.13669746j  4.48021694 +0.99456184j
  3.3800856  +7.48302881j  4.27676865 -3.34089319j]

IFFT Result:
[1. 2. 3. 4. 5. 6. 7. 8.]

Test passed: True
```

图 6.3 检查 fft.py 的输出

图 6.3 展示了测试程序的示例输出，证明了 FFT 和 IFFT 的功能均正确。

#### 6.1.3 检查 ntt.py

与 FFT 类似，数论变换（NTT）及其逆变换（INTT）利用模运算对数域中的多项式执行各种操作。这些操作的实现细节可以在 FALCON Python 包中的 ntt.py 和 ntt_constants.py 文件中找到。脚本 6.6 展示了利用模运算的 NTT 和 INTT 的操作。它还包括一个测试程序来验证它们的正确性。图 6.5 展示了一个测试示例，用于验证 NTT 和 INTT 的正确功能。

```python
from common import split, merge, q
from ntt_constants import roots_dict_Zq, inv_mod_q
import numpy as np
i2 = 6145 # modular inverse of 2 for a given q
sqr1 = roots_dict_Zq[2][0]
def split_ntt(f_ntt):
    """Split a polynomial f in two or three polynomials."""
    n = len(f_ntt); w = roots_dict_Zq[n]
    f0_ntt = [0] * (n // 2); f1_ntt = [0] * (n // 2)
    for i in range(n // 2):
        f0_ntt[i] = (i2 * (f_ntt[2 * i] + f_ntt[2 * i + 1])) % q
        f1_ntt[i] = (i2 * (f_ntt[2 * i] - f_ntt[2 * i + 1]) *
            inv_mod_q[w[2 * i]]) % q
    return [f0_ntt, f1_ntt]
def merge_ntt(f_list_ntt):
    """Merge two or three polynomials into a single polynomial."""
    f0_ntt, f1_ntt = f_list_ntt
```

#### 6.1.4 检查 ntrugen.py

要生成私有签名密钥，需要两个随机生成的多项式 $f$ 和 $g$。从这些多项式出发，在模 $q$ 下使用扩展欧几里得算法推导出另外两个多项式 $F$ 和 $G$。此过程在函数 `ntrugen.py` 中实现，该函数是 FALCON Python 包的一部分。为验证 `ntrugen.py` 的正确性，我们开发了一个 Python 测试脚本，如脚本 6.7 所示。此步骤有时可能比较耗时。

```python
from common import q
from fft import sub
from ntrugen import karamul, ntru_gen
import numpy as np

def polynomial_mod(a, mod):
    n = len(mod)
    result = np.polydiv(a, mod)[1]
    return np.round(result).astype(int).tolist()

def check_ntru_properties(f, g, F, G, q):
    n = len(f)
    x_n_plus_1 = [0] * (n + 1)
    x_n_plus_1[0] = 1; x_n_plus_1[n] = 1
    fG = karamul(f, G); gF = karamul(g, F)
    fG_minus_gF = sub(fG, gF)
    print("fG_minus_gF:")
    print(np.array(fG_minus_gF))
    mod_result = polynomial_mod(fG_minus_gF, x_n_plus_1)
    q_poly = [q] + [0] * (n-1)
    return mod_result == q_poly

def test_ntru_gen(n):
    """Test the ntru_gen function."""
    # Generate polynomials
    f, g, F, G = ntru_gen(n)
    print("f:"); print(np.array(f))
    print("g:"); print(np.array(g))
    print("F:"); print(np.array(F));
    print("G:"); print(np.array(G));
    # Check if f and g are non-zero
    if all(coef == 0 for coef in f) or all(coef == 0 for coef in g):
        raise AssertionError("Generated polynomials f or g are zero.")
    # Check if the NTRU property is satisfied
    if not check_ntru_properties(f, g, F, G, q):
        raise AssertionError("f * G - g * F = q mod(x^n+1) is not satisfied.")
    print("NTRU generation test passed.")

if __name__ == "__main__":
    n = 16 # Fix polynomial degree to test
    test_ntru_gen(n)
```

**脚本 6.7** ntrugen.py 的测试脚本

为验证 ntrugen.py 的正确性，我们设定 $n = 16$ 并创建了一个 Python 测试脚本。如图 6.6 所示，该脚本生成了一组多项式 $f, g, F$ 和 $G$ 的示例。

**图 6.6** 检查 ntrugen.py 的输出

```
f:
[ 10  -5   6  16  28  -4 -27  -8  39 -29  30  11 -11  25 -47  13]
g:
[ 47   1 -18  -4 -10 -29  -7  -9  25  14 -18  -5 -21  -2   6  11]
F:
[ -9 -19  -8 -45 -51  -9  12  15   0   6 -57 -13 -12  -1 -13  47]
G:
[  7  -6  51   0  36   9 -28  35 -58 -16  30  42 -52 -15 -56  -9]
fG_minus_gF:
[12289     0     0     0     0     0     0     0     0     0     0
     0     0     0     0]
NTRU generation test passed.
```

#### 6.1.5 检查 encoding.py

本节解释了用于在需要时减少签名和其他数据内存占用的压缩和解压缩函数的正确性。`compress(v,slen)` 和 `decompress(x,slen,n)` 函数的定义已在 FALCON Python 包的 `encoding.py` 模块中提供。脚本 6.8 展示了为验证 `compress(v,slen)` 和 `decompress(x,slen,n)` 函数联合使用时的正确性而编写的 6 个测试用例。

```python
from encoding import compress, decompress

def test_compress_decompress():
    # Test cases
    test_cases = [
        ([-128, 127, 0], 5),  # Mixed negative, positive, and zero values
        ([0, 0, 0, 0], 2),  # All zeros
        ([1, 2, 3, 4, 5, 6, 7], 3),  # Small positive integers
        ([-1, -2, -3, -4, -5, -6, -7], 3),  # Small negative integers
        ([255, -255, 128, -128], 6),  # Edge cases for low and high bits
        ([32767, -32768], 6),  # Large positive and negative integers
    ]
    for i, (v, slen) in enumerate(test_cases):
        print(f"Test case {i + 1}: v = {v}, slen = {slen}")
        compressed = compress(v, slen)
        if compressed is False:
            print("Compression failed (encoding too long)")
        else:
            decompressed = decompress(compressed, slen, len(v))
            if decompressed is False:
                print("Decompression failed (invalid encoding)")
            elif decompressed == v:
                print("Success! Decompressed list matches the original list.")
            else:
                print("Failure! Decompressed list does not match the original list.")
            print(f"Compressed data: {compressed}\nDecompressed data: {decompressed}")
        print("-" * 40)

if __name__ == "__main__":
    test_compress_decompress()
```

**脚本 6.8** encoding.py 的测试程序

图 6.7 显示了运行脚本 6.8 中所示程序后六个测试用例的输出。两个测试用例成功，但其他四个用例因编码过长错误而失败。实际上，可以处理更长的数据进行压缩和解压缩。

**图 6.7** 六个测试用例的输出

```
Test case 1: v = [-128, 127, 0], slen = 5
Success! Decompressed list matches the original list.
Compressed data: b'\x80\_\xe0\x10\x00'
Decompressed data: [-128, 127, 0]
--------------------------------------------------
Test case 2: v = [0, 0, 0, 0], slen = 2
Compression failed (encoding too long)
--------------------------------------------------
Test case 3: v = [1, 2, 3, 4, 5, 6, 7], slen = 3
Compression failed (encoding too long)
--------------------------------------------------
Test case 4: v = [-1, -2, -3, -4, -5, -6, -7], slen = 3
Compression failed (encoding too long)
--------------------------------------------------
Test case 5: v = [255, -255, 128, -128], slen = 6
Success! Decompressed list matches the original list.
Compressed data: b'\x7f\x7f\xd0\x06\x01\x00'
Decompressed data: [255, -255, 128, -128]
Decompressed data: [255, -255, 128, -128]
--------------------------------------------------
Test case 6: v = [32767, -32768], slen = 6
Compression failed (encoding too long)
--------------------------------------------------
```

### 6.2 FALCON 特定模块

本节概述了 FALCON-512 和 FALCON-1024 两者共有的特定函数和操作。

#### 6.2.1 检查 parameters.py

`parameters.py` 位于 FALCON Python 包的 `..\scripts` 文件夹下，用于生成 FALCON-512 和 FALCON-1024 的两组关键安全参数。它侧重于这些方案的参数、指标和安全方面。本节概述了执行 `parameters.py` 后的性能和输出。

图 6.8 提供了关于 FALCON 安全使用的三个方面的关键定义摘要——参数、指标和安全。所有参数值可在设置阶段确定，并提供给授权的签名者和验证者。括号中的值使用了 [2] 中的优化。

图 6.9 展示了 FALCON-512 和 FALCON-1024 各种参数的具体值。请注意，beta 和 beta² 的值已近似为小于其实际值的最接近整数。

参数：
- 环 Z[x]/(x^n + 1) 的次数为 n。
- 整数模数为 q。
- 格拉姆-施密特范数为 gs_norm：其签名的标准差为 sigma。
- 在 Z 上采样的最小标准差为 sigmin。
- 在 Z 上采样的最大标准差为 sigmax。
- 签名的尾部截断率为 tailcut。
- 当 ||(s1, s2)||^2 > beta^2 时，签名将被拒绝。

度量指标：
- 最大签名查询次数为 nb_queries。
- 签名拒绝率为 rejection_rate。
- 签名的最大大小为 sig_bytesize（硬编码）。

安全性：
- 目标安全级别为 target_bitsec。
- 对于 x ∈ {keyrec, forgery}（即密钥恢复或伪造）：
  - 实现 x 所需的 BKZ 分块大小为 x_blocksize。
  - x 的经典 CoreSVP 难度为 x_coresvp_c。
  - x 的量子 CoreSVP 难度为 x_coresvp_q。

图 6.8 参数描述

#### 6.2.2 检查 samplerz.py

SamplerZ 根据具有指定均值和标准差的高斯分布生成随机整数。它利用 Basesampler()、Berexp() 以及 [9] 中算法 15 概述的其他计算。
samplerz.py 的测试脚本（如脚本 6.9 所示）验证了 500 个生成的随机整数（给定均值为 0，标准差为 2.0）是否符合理想的高斯分布。

```python
from samplerz import samplerz
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

def test_samplerz():
    mu = 0.0     # Mean of the distribution
    sigma = 2.0  # Standard deviation
    sigmin = 1.5 # sigmin scaling factor (must be 1 < sigmin < sigma < MAX_SIGMA)

    # Run the sampler multiple times to generate samples
    samples = [samplerz(mu, sigma, sigmin) for _ in range(500)]
    # Print out the first few samples
    print("First 15 generated integers: ", f"{samples[:15]} ...]")

    # Calculate sample mean and sample standard deviation
    sample_mean = np.mean(samples)
    sample_std = np.std(samples)

    # Generate a range of values for the theoretical Gaussian distribution
    x_values = np.linspace(min(samples), max(samples), 1000)

    # Calculate the Gaussian probability density function (PDF) for comparison
    gaussian_pdf = norm.pdf(x_values, loc=mu, scale=sigma)

    # Plot the histogram of the samples and overlay the theoretical Gaussian curve
    plt.figure(figsize=(8, 6))
    plt.hist(samples, bins=20, density=True, edgecolor='black', alpha=0.7, label='Sample Histogram')
    plt.plot(x_values, gaussian_pdf, 'r-', label='Theoretical Gaussian PDF', linewidth=2)
    plt.title('Comparison of Sample Distribution with Gaussian Distribution')
    plt.xlabel('Sample Value'); plt.ylabel('Density')
    plt.legend(); plt.grid(True); plt.show()

    # Print the sample mean and standard deviation
    print(f'Sample Mean: {sample_mean}')
    print(f'Sample Standard Deviation: {sample_std}')

if __name__ == "__main__":
    test_samplerz()
    print("\nTest passed:")
```

**脚本 6.9** samplerz.py 的测试程序

图 6.10 展示了前 10 个生成的遵循高斯分布的整数，仅凭视觉很难确定其底层分布。
为了将生成的随机整数与均值为 0.21、标准差为 1.870 的理想高斯分布进行比较，图 6.11 展示了对比结果。对于给定的参数，生成的值似乎与高斯分布一致。由于每次测试生成的随机整数不同，因此每次运行的图形都会有所不同。有时测试会失败。如果发生这种情况，重试可能会产生预期的结果。

```
First 10 generated integers:  [1, -1, -1, 4, 3, 5, 3, 2, 0] ...]
Sample Mean: 0.21
Sample Standard Deviation: 1.8702673605663978

Test passed:
```

图 6.10 test_samplerz 的输出

![](img/6485958b4bd395b99ad35b415d3a38d1_57_0.png)

图 6.11 生成的随机整数与理想高斯分布的比较

#### 6.2.3 检查 ffsampling.py 中的 ffnp()

本节描述如何测试 ffsampling.py 中使用的 ffnp() 函数的正确性，该函数在傅里叶域中采样接近理论边界的随机值。这是 FALCON 中使用的独特想法。脚本 6.10 展示了其 Python 测试脚本。

```python
"""
This file tests ffnp() function used at ffsampling.py in Falcon
    Python package.
"""
from common import q, sqnorm
from fft import add, sub, mul, div, neg, fft, ifft
from ffsampling import ffldl, ffldl_fft, ffnp, ffnp_fft
from ffsampling import gram
from random import randint, random, gauss, uniform
from ntrugen import karamul, ntru_gen, gs_norm
from scripts.sign_KAT import sign_KAT

def vecmatmul(t, B):
    """Compute the product t * B, where t is a vector and B is a
        square matrix.
    Args:
        B: a matrix
    Format: coefficient
    """
    nrows = len(B)
    ncols = len(B[0])
    deg = len(B[0][0])
    assert(len(t) == nrows)
    v = [[0 for k in range(deg)] for j in range(ncols)]
    for j in range(ncols):
        for i in range(nrows):
            v[j] = add(v[j], mul(t[i], B[i][j]))
    return v

def test_ffnp(n, iterations):
    """Test ffnp.
    This functions check that:
    1. the two versions (coefficient and FFT embeddings) of ffnp
       are consistent
    2. ffnp output lattice vectors close to the targets.
    """
    f = sign_KAT[n][0]["f"]
    g = sign_KAT[n][0]["g"]
    F = sign_KAT[n][0]["F"]
    G = sign_KAT[n][0]["G"]
    B = [[g, neg(f)], [G, neg(F)]]
    G0 = gram(B)
    G0_fft = [[fft(elt) for elt in row] for row in G0]
    T = ffldl(G0)
    T_fft = ffldl_fft(G0_fft)
    sqgsnorm = gs_norm(f, g, q)
    m = 0
    for i in range(iterations):
        t = [[random() for i in range(n)], [random() for i in range(n)]]
        t_fft = [fft(elt) for elt in t]
        z = ffnp(t, T)
        z_fft = ffnp_fft(t_fft, T_fft)
        zb = [ifft(elt) for elt in z_fft]
        zb = [[round(coef) for coef in elt] for elt in zb]
        if z != zb:
            print("ffnp and ffnp_fft are not consistent")
            return False
        diff = [sub(t[0], z[0]), sub(t[1], z[1])]
        diffB = vecmatmul(diff, B)
        norm_zmc = int(round(sqnorm(diffB)))
        m = max(m, norm_zmc)
    th_bound = (n / 4.) * sqgsnorm
    if m > th_bound:
        print("Warning: ffnp does not output vectors as short as expected")
        return False
    else:
        print("m={}, th_bound={:.3f}".format(m, th_bound))
        print("ffnp output vectors as short as expected since m <= th_bound")
        return True

if __name__ == "__main__":
    n = 512  # select Falcon-512 or Falcon-1024
    cases = 5 # Number of tests
    print("** Testing ffNP of Falcon-",n)
    for i in range(cases):
        print("\n<<< Test Case :", i+1,">>>")
        test_ffnp(n,i)
    print("\nTest passed:")
```

**脚本 6.10** ffnp() 的测试程序

```
** Testing ffNP of Falcon-512

<< Test Case : 1 >>
m=0, th_bound=2136281.741
ffnp output vectors as short as expected since m  <= th_bound
<< Test Case : 2 >>
m=1020056, th_bound=2136281.741
ffnp output vectors as short as expected since m  <= th_bound
<< Test Case : 3 >>
m=1084552, th_bound=2136281.741
ffnp output vectors as short as expected since m  <= th_bound
<< Test Case : 4 >>
m=1083516, th_bound=2136281.741
ffnp output vectors as short as expected since m  <= th_bound
<< Test Case : 5 >>
m=1108812, th_bound=2136281.741
ffnp output vectors as short as expected since m  <= th_bound
Test passed:
```

图 6.12 FALCON-512 的 5 次 ffnp() 测试输出

n 的值固定为 512 或 1024，具体取决于你正在测试的 FALCON 版本。图 6.12 和 6.13 分别展示了用于 FALCON-512 和 FALCON-1024 的 ffnp() 函数的 5 个测试用例的打印输出。

#### 6.2.4 检查 falcon.py

本节描述了从预定的多项式 *f, g, F, 和 G* 执行 FALCON-512 和 FALCON-1024 的正确性，这些多项式作为 falcon.py 包含在 FALCON Python 包中。测试脚本列为脚本 6.11。n 的值固定为 512 或 1024，具体取决于你正在验证的 FALCON 版本。

## 6.2 FALCON 专用模块

**测试 Falcon-1024 的 ffNP**

```
<< 测试用例 : 1 >>
m=0, th_bound=4228608.000
由于 m  <= th_bound，ffnp 输出向量长度符合预期
<< 测试用例 : 2 >>
m=2187656, th_bound=4228608.000
由于 m  <= th_bound，ffnp 输出向量长度符合预期
<< 测试用例 : 3 >>
m=2144881, th_bound=4228608.000
由于 m  <= th_bound，ffnp 输出向量长度符合预期
<< 测试用例 : 4 >>
m=2139078, th_bound=4228608.000
由于 m  <= th_bound，ffnp 输出向量长度符合预期
<< 测试用例 : 5 >>
m=2150386, th_bound=4228608.000
由于 m  <= th_bound，ffnp 输出向量长度符合预期
测试通过：
```

图 6.13 FALCON-1024 的 5 次 ffnp() 测试输出

```python
from common import q
from falcon import SecretKey, PublicKey
from scripts.sign_KAT import sign_KAT

import random
import string

# 生成随机消息的函数
def generate_random_message(length=26):
    letters = string.ascii_lowercase  # 小写字母 a-z
    message = ''.join(random.choice(letters) for i in
        range(length))
    return message.encode()  # 将消息编码为字节

def test_f_signature(n, iterations=1):
    f = sign_KAT[n][0]["f"]
    g = sign_KAT[n][0]["g"]
    F = sign_KAT[n][0]["F"]
    G = sign_KAT[n][0]["G"]

    sk = SecretKey(n, [f, g, F, G])
    print("== 私钥的前 10 个值")
    print("f = ".ljust(3) + "[" + ", ".join(["{}".format(x) for
        x in f[:10]]) + ", ...]")
    print("g = ".ljust(3) + "[" + ", ".join(["{}".format(x) for
        x in g[:10]]) + ", ...]")
    print("F = ".ljust(3) + "[" + ", ".join(["{}".format(x) for
        x in F[:10]]) + ", ...]")
    print("G = ".ljust(3) + "[" + ", ".join(["{}".format(x) for
        x in G[:10]]) + ", ...]")

    pk = PublicKey(sk)
    print("== 公钥的前 10 个值",)
    print("h = ".ljust(3) + "[" + ", ".join(["{}".format(x) for x in pk.h[:10]]) + ", ...]")

    for i in range(iterations):
        message = generate_random_message()
        print("消息 = ",str(message))

        sig = sk.sign(message); sig_str= sig.hex()
        print("签名 =", sig_str[:30], '...', sig_str[-20:])
        print("签名长度:",
              int(len(sig_str)/2),"字节");

        if (pk.verify(message, sig)== True):
            print("验证通过！！")
        else:
            print("验证失败！！")
            return False
    return True

if __name__ == "__main__":
    n = 512   # 选择 Falcon-512 或 Falcon-1024
    cases = 3 # 测试次数
    print("** 测试 Falcon-",n,"的密钥生成、签名和验证流程")
    for i in range(cases):
        print("\n<< 测试用例 :", i+1,">>")
        test_f_signature(n,i) # 分圆多项式的次数。
                              # (2的幂)
    print("\n测试通过:")
```

**脚本 6.11** *falcon.py* 的测试脚本

通过将脚本 6.11 第 46 行的 n 值设置为 512 或 1024，图 6.14 和图 6.15 分别展示了 FALCON-512 和 FALCON-1024 的三个内置密钥对示例、一条随机消息、其十六进制表示的签名以及签名验证。

#### 6.2.5 检查 test.py

本节讨论 FALCON Python 包中提供的 test.py 的结果。图 6.16 显示了执行 test.py 所用计算机的规格，完整的 Python 脚本可在 FALCON Python 包中找到。

```python
from common import q, sqnorm
from fft import add, sub, mul, div, neg, fft, ifft
from ntt import mul_zq, div_zq
from samplerz import samplerz, MAX_SIGMA
from ffsampling import ffldl, ffldl_fft, ffnp, ffnp_fft
```

**测试 FALCON-512 的密钥生成、签名和验证流程**

```
<< 测试用例 : 1 >>
== 私钥的前 10 个值
f = [1, -3, 0, 4, 0, 5, -3, -4, 4, -2, ...]
g = [-4, -7, 4, -2, 3, 3, -2, 4, -7, -1, ...]
F = [30, -32, -19, 0, -14, 46, -28, -18, 1, 19, ...]
G = [-25, -14, 10, 8, 28, 18, 7, 12, 34, -18, ...]
== 公钥的前 10 个值
h = [11496, 8750, 6367, 8513, 9698, 2801, 11184, 7720, 3044, 6551, ...]

<< 测试用例 : 2 >>
== 私钥的前 10 个值
f = [1, -3, 0, 4, 0, 5, -3, -4, 4, -2, ...]
g = [-4, -7, 4, -2, 3, 3, -2, 4, -7, -1, ...]
F = [30, -32, -19, 0, -14, 46, -28, -18, 1, 19, ...]
G = [-25, -14, 10, 8, 28, 18, 7, 12, 34, -18, ...]
== 公钥的前 10 个值
h = [11496, 8750, 6367, 8513, 9698, 2801, 11184, 7720, 3044, 6551, ...]
消息 = b'zyggautvsowlwphccrpgbaxlcj'
签名 = 393d488cde1b60858f3c5c23944a81 ... 00000000000000000000
签名长度: 666 字节
验证通过！！

<< 测试用例 : 3 >>
== 私钥的前 10 个值
f = [1, -3, 0, 4, 0, 5, -3, -4, 4, -2, ...]
g = [-4, -7, 4, -2, 3, 3, -2, 4, -7, -1, ...]
F = [30, -32, -19, 0, -14, 46, -28, -18, 1, 19, ...]
G = [-25, -14, 10, 8, 28, 18, 7, 12, 34, -18, ...]
== 公钥的前 10 个值
h = [11496, 8750, 6367, 8513, 9698, 2801, 11184, 7720, 3044, 6551, ...]
消息 = b'xfhnneoyqmqtndbaizmhujeycn'
签名 = 396d1dee149ee6a37f8e131f76d7a0 ... 00000000000000000000
签名长度: 666 字节
验证通过！！
消息 = b'jrcnohrzzrtysfrbedikqjpqnf'
签名 = 395660877d26f70a301e439f0bc2e8 ... 00000000000000000000
签名长度: 666 字节
验证通过！！

测试通过：
```

图 6.14 执行 FALCON-512 的三个密钥对和签名示例

**测试 FALCON-1024 的密钥生成、签名和验证流程**

```
<< 测试用例 : 1 >>
== 私钥的前 10 个值
f = [2, 1, 3, 3, 2, 2, 2, -4, 2, 0, ...]
g = [3, -3, -3, -1, 2, 3, 1, -2, 0, 2, ...]
F = [14, -13, -33, 46, 31, 8, 12, 29, 22, -2, ...]
G = [-58, 19, -8, 0, 6, -11, 2, 1, -1, 20, ...]
== 公钥的前 10 个值
h = [3680, 7862, 6250, 919, 1038, 11753, 2971, 2770, 12273, 2831, ...]

<< 测试用例 : 2 >>
== 私钥的前 10 个值
f = [2, 1, 3, 3, 2, 2, 2, -4, 2, 0, ...]
g = [3, -3, -3, -1, 2, 3, 1, -2, 0, 2, ...]
F = [14, -13, -33, 46, 31, 8, 12, 29, 22, -2, ...]
G = [-58, 19, -8, 0, 6, -11, 2, 1, -1, 20, ...]
== 公钥的前 10 个值
h = [3680, 7862, 6250, 919, 1038, 11753, 2971, 2770, 12273, 2831, ...]
消息 = b'rtkczofilqmoajhnnjrzycsojd'
签名 = 3a0b6d34bfc1b8baf6c08a409f9bbf ... bc24999fe5424e1a0000
签名长度: 1280 字节
验证通过！！

<< 测试用例 : 3 >>
== 私钥的前 10 个值
f = [2, 1, 3, 3, 2, 2, 2, -4, 2, 0, ...]
g = [3, -3, -3, -1, 2, 3, 1, -2, 0, 2, ...]
F = [14, -13, -33, 46, 31, 8, 12, 29, 22, -2, ...]
G = [-58, 19, -8, 0, 6, -11, 2, 1, -1, 20, ...]
== 公钥的前 10 个值
h = [3680, 7862, 6250, 919, 1038, 11753, 2971, 2770, 12273, 2831, ...]
消息 = b'cjsxpaqeohtuovrytwlgxzclpc'
签名 = 3a7cea22a29574edb4e11473f9eb3a ... f9b8bcfb254f93000000
签名长度: 1280 字节
验证通过！！
消息 = b'hdytylffiiiipohcmxlrvyuyqde'
签名 = 3ababef5736137d8eba24de16e1163 ... 00000000000000000000
签名长度: 1280 字节
验证通过！！

测试通过：
```

图 6.15 执行 FALCON-1024 的三个密钥对和签名示例

| CPU | Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz 3.19 GHz |
| --- | --- |
| 内存 | 32.0GB |
| 系统 | 64 位操作系统，x64 |
| 版本 | Windows 10 专业版 |
| 版本号 | 22H2 |

图 6.16 test.py 中使用的测试计算机规格

## 6.2 FALCON 专用模块

```python
from ffsampling import gram
from random import randint, random, gauss, uniform
from math import sqrt, ceil
from ntrugen import karamul, ntru_gen, gs_norm
from falcon import SecretKey, PublicKey, Params
from falcon import SALT_LEN, HEAD_LEN, SHAKE256
from encoding import compress, decompress
from scripts import saga
from scripts.samplerz_KAT512 import sampler_KAT512
from scripts.sign_KAT import sign_KAT
from scripts.samplerz_KAT1024 import sampler_KAT1024
# https://stackoverflow.com/a/25823885/4143624
from timeit import default_timer as timer

def vecmatmul(t, B):
    """计算乘积 t * B，其中 t 是向量，B 是方阵。

    参数：
        B：一个矩阵

    格式：系数
    """
    nrows = len(B)
    ncols = len(B[0])
    deg = len(B[0][0])
    assert(len(t) == nrows)
    v = [[0 for k in range(deg)] for j in range(ncols)]
    for j in range(ncols):
        for i in range(nrows):
            v[j] = add(v[j], mul(t[i], B[i][j]))
    return v

def test_fft(n, iterations=10):
    """测试 FFT。"""
    for i in range(iterations):
        f = [randint(-3, 4) for j in range(n)]
        g = [randint(-3, 4) for j in range(n)]
        h = mul(f, g)
        k = div(h, f)
        k = [int(round(elt)) for elt in k]
        if k != g:
            print("(f * g) / f =", k)
            print("g =", g)
            print("不匹配")
            return False
    return True

def test_ntt(n, iterations=10):
    """测试 NTT。"""
    for i in range(iterations):
        f = [randint(0, q - 1) for j in range(n)]
        g = [randint(0, q - 1) for j in range(n)]
        h = mul_zq(f, g)
```

## 6 使用Python验证FALCON

```python
try:
    k = div_zq(h, f)
    if k != g:
        print("(f * g) / f =", k)
        print("g =", g)
        print("mismatch")
        return False
except ZeroDivisionError:
    continue
return True
```

```python
def check_ntru(f, g, F, G):
    """Check that f * G - g * F = q mod (x ** n + 1)."""
    a = karamul(f, G)
    b = karamul(g, F)
    c = [a[i] - b[i] for i in range(len(f))]
    return ((c[0] == q) and all(coef == 0 for coef in c[1:]))
```

```python
def test_ntrugen(n, iterations=10):
    """Test ntru_gen."""
    for i in range(iterations):
        f, g, F, G = ntru_gen(n)
        if check_ntru(f, g, F, G) is False:
            return False
    return True
```

```python
def test_ffnp(n, iterations):
    """Test ffnp.

    This functions check that:
    1. the two versions (coefficient and FFT embeddings) of ffnp are consistent
    2. ffnp output lattice vectors close to the targets.
    """
    f = sign_KAT[n][0]["f"]
    g = sign_KAT[n][0]["g"]
    F = sign_KAT[n][0]["F"]
    G = sign_KAT[n][0]["G"]
    B = [[g, neg(f)], [G, neg(F)]]
    G0 = gram(B)
    G0_fft = [[fft(elt) for elt in row] for row in G0]
    T = ffldl(G0)
    T_fft = ffldl_fft(G0_fft)
    sqgsnorm = gs_norm(f, g, q)
    m = 0
    for i in range(iterations):
        t = [[random() for i in range(n)], [random() for i in range(n)]]
        t_fft = [fft(elt) for elt in t]
        z = ffnp(t, T)
        z_fft = ffnp_fft(t_fft, T_fft)
        zb = [ifft(elt) for elt in z_fft]
        zb = [[round(coef) for coef in elt] for elt in zb]
        if z != zb:
            print("ffnp and ffnp_fft are not consistent")
            return False
        diff = [sub(t[0], z[0]), sub(t[1], z[1])]
        diffB = vecmatmul(diff, B)
        norm_zmc = int(round(sqnorm(diffB)))
        m = max(m, norm_zmc)
        th_bound = (n / 4.) * sqgsnorm
        if m > th_bound:
            print("Warning: ffnp does not output vectors as short as expected")
            return False
        else:
            return True
```

### 6.2 FALCON专用模块

```python
def test_compress(n, iterations):
    """Test compression and decompression."""
    try:
        sigma = 1.5 * sqrt(q)
        slen = Params[n]["sig_bytelen"] - SALT_LEN - HEAD_LEN
    except KeyError:
        return True
    for i in range(iterations):
        while(1):
            initial = [int(round(gauss(0, sigma))) for coef in range(n)]
            compressed = compress(initial, slen)
            if compressed is not False:
                break
        decompressed = decompress(compressed, slen, n)
        if decompressed != initial:
            return False
    return True
```

```python
def test_samplerz(nb_mu=100, nb_sig=100, nb_samp=1000):
    """
    Test our Gaussian sampler on a bunch of samples.
    This is done by using a light version of the SAGA test suite,
    see ia.cr/2019/1411.
    """
    # Minimal size of a bucket for the chi-squared test (must be >= 5)
    chi2_bucket = 10
    assert(nb_samp >= 10 * chi2_bucket)
    sigmin = 1.3
    nb_rej = 0
    for i in range(nb_mu):
        mu = uniform(0, q)
        for j in range(nb_sig):
            sigma = uniform(sigmin, MAX_SIGMA)
            list_samples = [samplerz(mu, sigma, sigmin) for _ in range(nb_samp)]
            v = saga.UnivariateSamples(mu, sigma, list_samples)
            if (v.is_valid is False):
                nb_rej += 1
            return True
        if (nb_rej > 5 * ceil(saga.pmin * nb_mu * nb_sig)):
            return False
        else:
            return True
```

```python
def KAT_randbytes(k):
    """
    Use a fixed bytestring 'octets' as a source of random bytes
    """
    global octets
    oc = octets[: (2 * k)]
    if len(oc) != (2 * k):
        raise IndexError("Randomness string out of bounds")
    octets = octets[(2 * k):]
    return bytes.fromhex(oc)[::-1]
```

```python
def test_samplerz_KAT(unused, unused2):
    # octets is a global variable used as samplerz's randomness.
    # It is set to many fixed values by test_samplerz_KAT,
    # then used as a randomness source via KAT_randbits.
    global octets
    for D in sampler_KAT512 + sampler_KAT1024:
        mu = D["mu"]
        sigma = D["sigma"]
        sigmin = D["sigmin"]
        # Hard copy. octets is the randomness source for samplez
        octets = D["octets"][:]
        exp_z = D["z"]
        try:
            z = samplerz(mu, sigma, sigmin,
                         randombytes=KAT_randbytes)
        except IndexError:
            return False
        if (exp_z != z):
            print("SamplerZ does not match KATs")
            return False
    return True
```

```python
def test_signature(n, iterations=10):
    """
    Test Falcon.
    """
    f = sign_KAT[n][0]["f"]
    g = sign_KAT[n][0]["g"]
    F = sign_KAT[n][0]["F"]
    G = sign_KAT[n][0]["G"]
    sk = SecretKey(n, [f, g, F, G])
    pk = PublicKey(sk)
    for i in range(iterations):
        message = b"abc"
        sig = sk.sign(message)
        if pk.verify(message, sig) is False:
            return False
    return True
```

```python
def test_sign_KAT():
    """
    Test the signing procedure against test vectors obtained from
    the Round 3 implementation of Falcon.

    Starting from the same private key, same message, and same
    SHAKE256
    context (for randomness generation), we check that we obtain
    the
    same signatures.
    """
    message = b"data1"
    shake = SHAKE256.new(b"external")
    for n in sign_KAT:
        sign_KAT_n = sign_KAT[n]
        for D in sign_KAT_n:
            f = D["f"]
            g = D["g"]
            F = D["F"]
            G = D["G"]
            sk = SecretKey(n, [f, g, F, G])
            # The next line is done to synchronize the SHAKE256
            # context
            # with the one in the Round 3 C implementation of
            # Falcon.
            _ = shake.read(8 * D["read_bytes"])
            sig = sk.sign(message, shake.read)
            if sig != bytes.fromhex(D["sig"]):
                return False
    return True
```

```python
def wrapper_test(my_test, name, n, iterations):
    """
    Common wrapper for tests. Run the test, print whether it is
    successful,
    and if it is, print the running time of each execution.
    """
    d = {True: "OK    ", False: "Not OK"}
    start = timer()
    rep = my_test(n, iterations)
    end = timer()
    message = "Test {name}".format(name=name)
    message = message.ljust(20) + ": " + d[rep]
    if rep is True:
        diff = end - start
        msec = round(diff * 1000 / iterations, 3)
        message += " ({msec} msec / execution)".format(msec=msec).rjust(30)
    print(message)
```

```python
# Dirty trick to fit test_samplerz into our test wrapper
def test_samplerz_simple(n, iterations):
    return test_samplerz(10, 10, iterations // 100)

def test(n, iterations=500):
    """A battery of tests."""
    wrapper_test(test_fft, "FFT", n, iterations)
    wrapper_test(test_ntt, "NTT", n, iterations)
    # test_ntrugen is super slow, hence performed over a single iteration
    wrapper_test(test_ntrugen, "NTRUGen", n, 1)
    wrapper_test(test_ffnp, "ffNP", n, iterations)
    # test_compress and test_signature are only performed
    # for parameter sets that are defined.
    if (n in Params):
        wrapper_test(test_compress, "Compress", n, iterations)
        wrapper_test(test_signature, "Signature", n, iterations)
    #    wrapper_test(test_sign_KAT, "Signature KATs", n, iterations)
    print("")
# Run all the tests
if (__name__ == "__main__"):
    print("Test Sig KATs          : ", end="")
    print("OK" if (test_sign_KAT() is True) else "Not OK")
    # wrapper_test(test_samplerz_simple, "SamplerZ", None, 100000)
    # raise ValueError(msg)
    #ValueError: For each axis slice, the sum of the observed
    # frequencies must agree with the sum of the expected
    # frequencies to a relative tolerance of 1e-08, but the
    # percent differences are:
    # 0.002004008016032064
    wrapper_test(test_samplerz_KAT, "SamplerZ KATs", None, 1)
    print("")

    for i in range(9, 11):
        n = (1 << i)
        it = 1000
        print("Test battery for n = {n}".format(n=n))
        test(n, it)
```

**脚本 6.12** *falcon.py* 的测试脚本

图 6.17 展示了执行 *test.py* 的输出结果，其中包含了对FALCON签名已知答案测试（KAT）和FALCON SamplerZ KAT的验证。测试在度数为 *n* = 512 和 *n* = 1024 的环上进行。此外，图 6.17 显示了在迭代1,000次后，各项操作（测试FFT、测试NTT、测试NTRUGen、测试ffNP、测试压缩和测试签名）所花费的平均时间。根据您的测试计算机配置，消耗的时间可能会略有不同。

测试 Sig KATs      : 通过
测试 SamplerZ KATs : 通过          (37.693 毫秒 / 次执行)

针对 n = 512 的测试集
测试 FFT           : 通过          (8.091 毫秒 / 次执行)
测试 NTT           : 通过          (8.822 毫秒 / 次执行)
测试 NTRUGen       : 通过          (4827.332 毫秒 / 次执行)
测试 ffNP          : 通过          (52.428 毫秒 / 次执行)
测试 Compress      : 通过          (1.458 毫秒 / 次执行)
测试 Signature     : 通过          (29.658 毫秒 / 次执行)

针对 n = 1024 的测试集
测试 FFT           : 通过          (17.68 毫秒 / 次执行)
测试 NTT           : 通过          (19.158 毫秒 / 次执行)
测试 NTRUGen       : 通过          (16984.991 毫秒 / 次执行)
测试 ffNP          : 通过          (118.489 毫秒 / 次执行)
测试 Compress      : 通过          (2.865 毫秒 / 次执行)
测试 Signature     : 通过          (60.529 毫秒 / 次执行)

图 6.17 执行 test.py 所消耗的时间（单位：毫秒）

## 第 7 章
使用 Python 检查 SOLMAE

SOLMAE Python 软件包可在网页获取：https://solmae-sign.info。
该代码库包含以下文件（大致按依赖顺序排列）：

1. common.py 包含共享函数和常量
2. encoding.py 实现压缩和解压缩
3. rng.py 实现基于 ChaCha20 的伪随机数生成器（独立）
4. samplerz.py 实现整数上的高斯采样器（独立）
5. fft_constants.py 包含 FFT 使用的预计算常量
6. ntt_constants.py 包含 NTT 使用的预计算常量
7. fft.py 实现 R[x]/(x^n + 1) 上的 FFT
8. ntt.py 实现 Z_q[x]/(x^n + 1) 上的 NTT
9. ntrugen.py 生成 Z[x]/(x^n + 1) 中的多项式 f, g, F, G，使得 f · G - g · F = q
10. params.py 包含安全参数
11. Unifcrown.py 实现 Unifcrown 采样器及其测试脚本
12. Pairgen.py 实现 Pairgen 及其测试脚本
13. keygen.py 实现密钥生成及其测试脚本
14. PeikertSampler.py 实现 Peikert 采样器
15. N_sampler.py 实现 N-采样器
16. Sampler.py 实现采样器
17. solmae.py 实现 SOLMAE-512 或 SOLMAE-1024 的密钥生成、签名和验证过程
18. test.py 包含如何使用以及检查所有功能是否正确实现。（与 FALCON Python 软件包相同）

为了在 Python 中实现 SOLMAE，FALCON 所使用的模块如 common.py、encoding.py、rng.py、samplerz.py、fft_constants.py、fft.py、ntt_constants.py、ntt.py 和 ntrugen.py 被重复使用，因为它们的功能对于 SOLMAE 的运行也至关重要。

### 7.1 SOLMAE 特定模块

本节概述了 SOLMAE-512 和 SOLMAE-1024 独有的特定功能和操作。它包括生成安全参数、生成多项式对 $f$ 和 $g$、创建私钥和公钥、使用均匀皇冠采样器生成随机数，以及包括 SOLMAE-512 和 SOLMAE-1024 所有过程测试在内的高斯采样器。

#### 7.1.1 检查 parameters.py

在文件夹 ..\..\script 下，有一个名为 solmae_params.py 的文件，如脚本 7.1 所示。该脚本改编自 FALCON Python 软件包中的 parameters.py，以适用于 SOLMAE。

```python
from math import sqrt, exp, log, pi, floor
# Constants
e = exp(1)
q = 1024 * 12 + 1  # Modulo
NB_QUERIES = 2 ** 64  # NIST Recommendation
eta = 1 / (2 ** 41)
sigmax = 1.8205  # Max. acceptable std. dev for Gaussian sampler
DEBUG = True
def smooth(eps, n, normalized=True):
    """Calculate the smoothing parameter."""
    rep = sqrt(log(2 * n * (1 + 1 / eps)) / pi)
    if normalized:
        return rep / sqrt(2 * pi)
    else:
        return rep
def ssmooth(eps, n):
    """Estimation of the smoothing parameter of ZZ^n."""
    return sqrt(log(2 * n * (1 + 1 / eps)) / pi) / sqrt(2 * pi)
def dimensionsforfree(B):
    """Calculate dimensions for free."""
    return round(B * log(4 / 3) / log(B / (2 * pi * exp(1))))
def print_security(B):
    """Print the security parameters."""
    sec_qrec_classical = floor(B * 0.292)
    sec_qrec_quantum = floor(B * 0.265)
    print(f"BIKZ:\t{B}")
    print(f"Classical:\t{sec_qrec_classical}")
    print(f"Quantum:\t{sec_qrec_quantum}")
def compute_para(d, alp, delt, corr):
    """Compute parameters based on input."""
    gs_norm = alp * sqrt(q)
    smoothing = 1 / pi * sqrt(1 / 2 * log(2 * d * (1 + 1 / eta)))
    sigma_sig = smoothing * alp * sqrt(q)
    gamma = corr * sigma_sig * sqrt(2 * d)
    R_minus = (1 / alp + delt) * sqrt(q)
    R_plus = (alp - delt) * sqrt(q)
    return gs_norm, smoothing, sigma_sig, gamma, R_minus, R_plus
def solmae_security(n, sigma_offset, fg_norm, target_bitsec,
    target_rejection=0.1, verbose=True):
    """Calculate security parameters for SOLMAE."""
    eps = 1 / sqrt(target_bitsec * NB_QUERIES)
    sigma = sigma_offset * sqrt(q) * smooth(eps, 2 * n)
    tau = 1.1  # Estimate of the signature size w.r.t rejection prob.

    while True:
        max_sig_norm = floor(tau * sqrt(2 * n) * sigma)
        rejection_rate = exp(2 * n * (1 - tau ** 2) / 2) * tau ** (2 * n)
        if rejection_rate > target_rejection:
            break
        else:
            tau -= 0.001

    B = 100  # Initial block for Key recovery
    sigma_fg = fg_norm / sqrt(2 * n)

    while True:
        left = (B / (2 * pi * e)) ** (1 - n / B) * sqrt(q)
        right = sqrt(3 * B / 4) * sigma_fg
        if left > right:
            break
        else:
            B += 1
    if verbose:
        print(" -----[ Key Recovery ] -----")
        print_security(B)

    B = 100  # Signature forgery

    def condition_LH(beta):
        return min([(((pi * B) ** (1 / B) * B / (2 * pi * e)) **
            ((2 * n - k) / (2 * B - 2))) *
                q ** (n / (2 * n - k)) for k in range(n)])
    while condition_LH(B) > max_sig_norm:
        B += 1
    sec_forgery_classical = (B * 0.292)
    sec_forgery_quantum = (B * 0.265)
    if verbose:
        print(" -----[ Signature forgery ] -----")
        print_security(B)
    return
def para_gen():
    input_para = [
        {"d": 512, "alpha": 1.17, "delta": 0.065, "correction": 1.04},
        {"d": 1024, "alpha": 1.64, "delta": 0.3, "correction": 1.04}
    ]
    for params in input_para:
        d = params["d"]
        alp = params["alpha"]
        delt = params["delta"]
        corr = params["correction"]
        gs_norm, smoothing, sigma_sig, gamma, R_minus, R_plus = compute_para(d, alp, delt, corr)

        if DEBUG:
            print(f"\n ** Security parameters for d = {d} **")
            print("alpha(quality)     = {:.3f}".format(alp).ljust(25))
            print("GS_norm            = {:.3f}".format(gs_norm).ljust(25))
            print("smoothing          = {:.3f}".format(smoothing).ljust(25))
            print("sigma_sig(sig width) = {:.3f}".format(sigma_sig).ljust(25))
            print("gamma              = {:.3f}".format(gamma).ljust(25))
            print("gamma^2(sig. bound) = {:.3f}".format(gamma * gamma).ljust(25))
            print("R_minus            = {:.3f}".format(R_minus).ljust(25))
            print("R_plus             = {:.3f}".format(R_plus).ljust(25))
    print("\n== C/Q security of SOLMAE_512 ==")
    solmae_security(512, 2.04, 1.17 * sqrt(q), 128, verbose=True)
    print("\n== C/Q security of SOLMAE_1024 ==")
    solmae_security(1024, 2.33, 1.17 * sqrt(q), 256, verbose=True)
if __name__ == "__main__":
    para_gen()
    print("Test passed.")
```

脚本 7.1 solmae_params.py

图 7.1 展示了用于配置 SOLMAE-512 和 SOLMAE-1024 程序的安全参数及其估计的经典和量子安全级别。

#### 7.1.2 检查 Unifcrown.py

脚本 7.2 所示的 Python 脚本旨在高效地在具有固定半径的环形区域内生成随机值。这种方法确保值在指定的环形区域内均匀分布，使其适用于需要在该几何约束内进行随机采样的应用。

```
** Security parameters for d = 512 **
alpha(quality)     = 1.170
GS_norm            = 129.701
smoothing          = 1.338
sigma_sig(sig width) = 173.571
gamma              = 5776.442
gamma^2(sig. bound) = 33367279.487
R_minus            = 101.954
R_plus             = 122.496

** Security parameters for d = 1024 **
alpha(quality)     = 1.640
GS_norm            = 181.803
smoothing          = 1.351
sigma_sig(sig width) = 245.670
gamma              = 11562.453
gamma^2(sig. bound) = 133690311.392
R_minus            = 100.852
R_plus             = 148.547

== C/Q security of SOLMAE_512 ==
-----[ Key Recovery ] -----
BIKZ:   458
Classical:     133
Quantum:       121
-----[ Signature forgery ] -----
BIKZ:   349
Classical:     101
Quantum:       92

== C/Q security of SOLMAE_1024 ==
-----[ Key Recovery ] -----
BIKZ:   936
Classical:     273
Quantum:       248
-----[ Signature forgery ] -----
BIKZ:   798
Classical:     233
Quantum:       211
Test passed.
```

图 7.1 solmae_params.py 的输出

```python
##############################
# This is for SOLMAE only.
##############################
import numpy as np
from rng import ChaCha20
from os import urandom
import matplotlib.pyplot as plt
def Unifcrown(R_min, R_max, randombytes=urandom):
```

#### 7.1.3 检查 N_sampler.py

N_sampler.py 脚本为 SOLMAE 签名过程生成遵循高斯（或正态）分布的随机数，如图 4.3 所示。为验证 N_sampler.py Python 脚本的正确性，提供了一个测试脚本，如脚本 7.3 所示，其中未提及 N_sampler.py Python 模块。

```python
from rng import ChaCha20
from os import urandom
from params import SOLMAE_D
import numpy as np
import matplotlib.pyplot as plt
import scipy.stats as stats

if __name__ == '__main__':
    # generate datas
    x_list = []; y_list = []; datas = []
    n = 1000 # Set the number of test
    for _ in range(n):
        coeffs = n_sampler(); data = []
        for i in range(SOLMAE_D//2):
            x = coeffs[2*i]; y = coeffs[2*i+1]
            x_list.append(x); y_list.append(y)
            data.append(x); data.append(y)
        datas.append(data)
    # plot the data in 2D
    fig = plt.figure(figsize = (20, 40)); ax1 = fig.add_subplot(2, 1, 1)
    plt.title("Distribution represented in 2D")
    plt.plot(x_list, y_list, 'o', markersize=3)
    plt.xlim([-80, 80]); plt.ylim([-80, 80])
    # calculate sample mean and sample variance
    datas = np.array(datas); mu = np.array([0 for _ in range(SOLMAE_D)])
    cov_matrix = SOLMAE_D/2*np.eye(SOLMAE_D)
    cov_matrix_inv = np.linalg.inv(cov_matrix)
    data_mean = np.mean(datas, axis = 0)
    print("mean:", data_mean)
    data_cov_matrix = np.cov(datas.T, ddof = 1)
    print("covariance: ", data_cov_matrix)
    data_cov_matrix_inv = np.linalg.inv(data_cov_matrix)
    # check if the datas follow the distribution N_{d/2} with qq plot
    ax2 = fig.add_subplot(2, 1, 2)
    Maha_dist = []
    for data in datas:
        data = np.array(data)
        Maha_dist.append(float(np.dot(np.dot(data.T, cov_matrix_inv), data)))
    Maha_dist = np.array(Maha_dist)
    stats.probplot(Maha_dist, dist = stats.chi2(SOLMAE_D), plot=ax2)
    plt.title("chi-square QQ-plot")
    plt.show()
```

**脚本 7.3** N_sampler.py 的测试 Python 脚本

QQ（分位数-分位数）图是一种图形工具，通过绘制两个概率分布的分位数来比较它们。它通常用于评估数据集是否遵循由 matplotlib.pyplot Python 包提供的特定理论分布（例如，正态分布）。

- 数据分位数：来自样本数据的分位数绘制在 y 轴上。
- 理论分位数：来自理论分布（例如，正态分布）的相应分位数绘制在 x 轴上。

如果点大致落在一条直线上（通常是 45° 线），则样本数据很可能遵循该理论分布。

图 7.3 展示了检查 N_sampler.py 的散点图和 QQ 图。图 7.3 的上半部分显示了数据在二维中的分布散点图，下半部分显示了卡方 QQ 图。QQ 图表明生成的数据紧密遵循高斯分布。

#### 7.1.4 检查 Pairgen.py

验证算法 4 中使用的生成的短多项式 f 和 g，Pairgen.py 及其测试脚本如脚本 7.4 所示。

```python
##############################################################
# This is (f,g) pair generation and its test program for SOLMAE.
##############################################################

import numpy as np
from params import SOLMAE_D, Params, SOLMAE_Q
from Unifcrown import Unifcrown
from os import urandom
from fft import fft, ifft

m_pi = 3.14159265358979323846
count = 0

def Pairgen(randombytes=urandom):
    global count
    R_min = Params[SOLMAE_D]["lower_radius"]
    R_max = Params[SOLMAE_D]["upper_radius"]
    while True:
        flag = True
        count += 1
        f_fft = [0 for _ in range(SOLMAE_D)]
        g_fft = [0 for _ in range(SOLMAE_D)]
        for i in range(SOLMAE_D//2):
            x, y = Unifcrown(R_min, R_max)
            u_1 = int.from_bytes(randombytes(8), 'little')
            theta_x = 2 * m_pi * (u_1 & 0x1fffffffffffff) * 2**(-53)
            u_2 = int.from_bytes(randombytes(8), 'little')
            theta_y = 2 * m_pi * (u_2 & 0x1fffffffffffff) * 2**(-53)
            # multiplied 2pi before this line
            x_re = x * np.cos(theta_x); x_im = x * np.sin(theta_x)
            y_re = y * np.cos(theta_y); y_im = y * np.sin(theta_y)
            f_fft[i] = complex(x_re, x_im)
            f_fft[i + SOLMAE_D//2] = complex(x_re, -x_im)
            g_fft[i] = complex(y_re, y_im)
            g_fft[i + SOLMAE_D//2] = complex(y_re, -y_im)
        f = list(map(lambda n: round(n), ifft(f_fft)))
        g = list(map(lambda n: round(n), ifft(g_fft)))
        res_f_fft = fft(f); res_g_fft = fft(g)
        for i in range(SOLMAE_D//2):
            norm_sq = res_f_fft[i].real**2 + \
                res_f_fft[i].imag**2 + \
                res_g_fft[i].real**2 + res_g_fft[i].imag**2
            if norm_sq < SOLMAE_Q / Params[SOLMAE_D]["quality"]**2 \
                or \
                norm_sq > SOLMAE_Q * Params[SOLMAE_D]["quality"]**2:
                # 8977 16822
                flag = False
                continue
        if flag:
            return f, g

if __name__ == '__main__':
    print("==(f,g) pair generation for SOLMAE-", SOLMAE_D)
    cases = 5 # number of tests
    for i in range(cases):
        count = 0
        f, g = Pairgen()
        print("\n << Test Cases :", i+1, ">>")
        print("\count is ", count)
        print("Leading 10 coeffs of f = ".ljust(8) + "[" + ",".join(["{}".format(x) for x in f[:10]]) + ", ...]")
        print("Leading 10 coeffs of g = ".ljust(8) + "[" + ",".join(["{}".format(x) for x in g[:10]]) + ", ...]")
        print("Test passed!!")
```

脚本 7.4 Pairgen.py 及其测试脚本

图 7.4 展示了通过在 params.py 中设置 SOLMAE_D = 512，为 SOLMAE-1024 执行 Pairgen.py 五次的示例输出。每次生成都涉及拒绝采样，采样次数在 1 次（非常幸运！）到 106 次（非常不走运！）之间。尽管采样尝试次数存在差异，但在每次实例中都成功生成了所需的短多项式 f 和 g。

类似地，图 7.5 展示了通过在 params.py 中设置 SOLMAE_D = 1024，为 SOLMAE-1024 执行 Pairgen.py 五次的示例输出。每次生成都涉及拒绝采样，仅进行了 1 次采样（非常幸运的情况）。该实验表明，在每次实例中，经过一次采样就成功生成了所需的短多项式 f 和 g。

```
== (f,g) pair generation for SOLMAE- 512
 << Test Cases : 1 >>
\count is 1
Leading 10 coeffs of f = [-2,2,5,3,0,-2,5,2,1,-2, ...]
Leading 10 coeffs of g = [0,-1,1,5,-1,3,-3,-7,0,-5, ...]
 << Test Cases : 2 >>
\count is 41
Leading 10 coeffs of f = [-2,-2,1,0,0,-1,-3,3,5,9, ...]
Leading 10 coeffs of g = [3,-3,4,-2,-1,1,2,3,7,-4, ...]
 << Test Cases : 3 >>
\count is 106
Leading 10 coeffs of f = [1,1,0,-5,3,-1,0,-3,1,4, ...]
Leading 10 coeffs of g = [1,-3,-5,5,-1,1,1,-1,5,0, ...]
 << Test Cases : 4 >>
\count is 2
Leading 10 coeffs of f = [3,-9,0,1,5,-3,8,1,3,0, ...]
Leading 10 coeffs of g = [7,0,-5,3,2,0,3,4,-4,0, ...]
 << Test Cases : 5 >>
\count is 30
Leading 10 coeffs of f = [-2,-4,-3,4,-7,-2,0,1,-3,-2, ...]
Leading 10 coeffs of g = [-5,4,5,4,-3,1,-4,2,-2,3, ...]
Test passed!!
```

图 7.4 为 SOLMAE-512 执行 Pairgen.py 的示例输出

#### 7.1.5 检查 keygen.py

本节描述了执行 `keygen.py` 的一个示例，该脚本用于生成 SOLMAE 的私钥和公钥。此示例的详细信息在脚本 7.5 中说明。

```python
############################################################
#This is to generate all keys and its test program for SOLMAE.
############################################################
from Pairgen import Pairgen
from ntt import ntt, intt, div_ntt
from ntrugen import ntru_solve
from fft import fft, ifft, add_fft, sub_fft, mul_fft, div_fft,
     adj_fft, cut_half_fft
from numpy import sqrt
from params import Params, SOLMAE_D
from os import urandom
class secret_key:
    def __init__(self):
        self.f = []; self.g = []; self.F = []; self.G = []
        self.Sigma1 = []; self.Sigma2 = []
        self.b10_fft = []; self.b11_fft = []; self.b20_fft = [];
            self.b21_fft = []
        self.beta10_fft = []; self.beta11_fft = []
        self.beta20_fft = []; self.beta21_fft = []
class public_key:
    def __init__(self):
        self.h = []
def keygen(randombytes=urandom):
    sk = secret_key()
    pk = public_key()
    while True:
        f, g = Pairgen(randombytes)
        try:
            f_ntt = ntt(f)
            g_ntt = ntt(g)
            h_ntt = div_ntt(g_ntt, f_ntt)
        except ZeroDivisionError:
            continue
        try:
            F, G = ntru_solve(f, g)
        except ValueError:
            continue

        sk.f = f; sk.g = g; sk.F = F; sk.G = G
        pk.h = intt(h_ntt)
        break
    # Consistency values (2023.8.10, kkj)
    eta_sq = Params[SOLMAE_D]["smoothing"] ** 2
    sig_width = Params[SOLMAE_D]["signature_width"] ** 2
    eta_sq_fft = [eta_sq for _ in range(SOLMAE_D)]
    sig_width_fft = [sig_width for _ in range(SOLMAE_D)]

    sk.b10_fft = fft(f); sk.b11_fft = fft(g)

    b1_norm = add_fft(mul_fft(adj_fft(sk.b10_fft), sk.b10_fft), mul_fft(adj_fft(sk.b11_fft), sk.b11_fft))
    sk.beta10_fft = div_fft(sk.b10_fft, b1_norm)
    sk.beta11_fft = div_fft(sk.b11_fft, b1_norm)
    sk.Sigma1 = [sqrt(elem) for elem in cut_half_fft(sub_fft(div_fft(sig_width_fft, b1_norm), eta_sq_fft))]
    sk.b20_fft = fft(F); sk.b21_fft = fft(G)
    temp_fft = add_fft(mul_fft(adj_fft(sk.beta10_fft), sk.b20_fft), mul_fft(adj_fft(sk.beta11_fft), sk.b21_fft))
    sk.b20_tild_fft = sub_fft(sk.b20_fft, mul_fft(temp_fft, sk.b10_fft))
    sk.b21_tild_fft = sub_fft(sk.b21_fft, mul_fft(temp_fft, sk.b11_fft))
    b2_tild_norm = add_fft(mul_fft(adj_fft(sk.b20_tild_fft), sk.b20_tild_fft), mul_fft(adj_fft(sk.b21_tild_fft), sk.b21_tild_fft))
    sk.beta21_fft = div_fft(sk.b21_tild_fft, b2_tild_norm)
    sk.Sigma2 = [sqrt(elem) for elem in cut_half_fft(sub_fft(div_fft(sig_width_fft, b2_tild_norm), eta_sq_fft))]
    return sk, pk

if __name__ == '__main__':
    sk, pk = keygen()
    print("== Leading 3 to 10 values of key pairs for SOLMAE_", SOLMAE_D, "==")
    print("f            = " + ".ljust(8) + "[" + ",
    ".join(["{}".format(x) for x in sk.f[:10]]) + ", ...]")
    print("g            = " + ".ljust(8) + "[" + ",
    ".join(["{}".format(x) for x in sk.g[:10]]) + ", ...]")
    print("F            = " + ".ljust(8) + "[" + ",
    ".join(["{}".format(x) for x in sk.F[:10]]) + ", ...]")
    print("G            = " + ".ljust(8) + "[" + ",
    ".join(["{}".format(x) for x in sk.G[:10]]) + ", ...]")
    print("h            = " + ".ljust(8) + "[" + ",
    ".join(["{}".format(x) for x in pk.h[:9]]) + ", ...]")
    print("f_fft        = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b10_fft[:3]]) + ", ...]")
    print("g_fft        = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b11_fft[:3]]) + ", ...]")
    print("F_fft        = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b20_fft[:3]]) + ", ...]")
    print("G_fft        = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b21_fft[:3]]) + ", ...]")
    print("beta10_fft   = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b10_fft[:3]]) + ", ...]")
    print("beta11_fft   = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b11_fft[:3]]) + ", ...]")
    print("beta20_fft   = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b20_fft[:3]]) + ", ...]")
    print("beta21_fft   = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.b21_fft[:3]]) + ", ...]")
    print("Sigma1       = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.Sigma1[:3]]) + ", ...]")
    print("Sigma2       = " + ".ljust(8) + "[" + ",
    ".join(["{:.3f}".format(x) for x in sk.Sigma2[:3]]) + ", ...]")
```

**脚本 7.5** keygen.py 及其测试脚本

图 7.6 展示了通过在 `params.py` 中将 `SOLMAE_D` 的值设置为 512 来执行 SOLMAE-512 的 `keygen.py` 所得到的示例输出，其中包含了一组典型的 f、g、F、G、h、f_fft、g_fft、F_fft、G_fft、beta10_fft、beta11_fft、beta20_fft、beta21_fft、Sigma1 和 Sigma2 的值。

类似地，图 7.7 展示了通过在 `params.py` 中将 `SOLMAE_D` 的值设置为 1024 来执行 SOLMAE-1024 的 `keygen.py` 所得到的示例输出，其中同样包含了一组典型的 f、g、F、G、h、f_fft、g_fft、F_fft、G_fft、beta10_fft、beta11_fft、beta20_fft、beta21_fft、Sigma1 和 Sigma2 的值。

#### 7.1.6 检查 solmae.py

本节描述了 SOLMAE-512 和 SOLMAE-1024 从随机生成的私钥及其对应公钥开始的密钥生成、签名和验证过程。

测试脚本列为脚本 7.6。`params.py` 中 `SOLMAE_D` 的值固定为 512 或 1024，具体取决于你正在验证的 SOLMAE 类型。

```python
###############################################################################
# This is test of keygen, sign and verify procedures of SOLMAE
###############################################################################
from solmae import sign, verify
from keygen import secret_key, public_key, keygen
from os import urandom
from params import SOLMAE_D

def test_s_signature(iterations=1):
    sk = secret_key()
    pk = public_key()
    sk, pk = keygen()
    print("==Leading 10 values of keygen function for SOLMAE-", SOLMAE_D)
    print("f            = ".ljust(8) + "[" + ", ".join(["{}".format(x) for x in sk.f[:5]]) + ", ...]")
    print("g            = ".ljust(8) + "[" + ", ".join(["{}".format(x) for x in sk.g[:5]]) + ", ...]")
    print("F            = ".ljust(8) + "[" + ", ".join(["{}".format(x) for x in sk.F[:5]]) + ", ...]")
    print("G            = ".ljust(8) + "[" + ", ".join(["{}".format(x) for x in sk.G[:5]]) + ", ...]")
    print("h            = ".ljust(8) + "[" + ", ".join(["{}".format(x) for x in pk.h[:5]]) + ", ...]")
    print("f_fft        = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b10_fft[:3]]) + ", ...]")
    print("g_fft        = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b11_fft[:3]]) + ", ...]")
    print("F_fft        = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b20_fft[:3]]) + ", ...]")
    print("G_fft        = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b21_fft[:3]]) + ", ...]")
    print("beta10_fft   = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b10_fft[:3]]) + ", ...]")
    print("beta11_fft   = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b11_fft[:3]]) + ", ...]")
    print("beta20_fft   = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b20_fft[:3]]) + ", ...]")
    print("beta21_fft   = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.b21_fft[:3]]) + ", ...]")
    print("Sigma1       = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.Sigma1[:3]]) + ", ...]")
    print("Sigma2       = ".ljust(8) + "[" + ", ".join(["{:.3f}".format(x) for x in sk.Sigma2[:3]]) + ", ...]")
    message = urandom(SOLMAE_D)  # generate SOLMAE-D Bytes message randomly
    hex_message = message.hex()
    print("Message =", hex_message[:40], '...', hex_message[-17:])
    print("Length of Message: ", len(message))
    signature = sign(sk, message)  # signing
    str_signature = signature.hex()
    print("Signature =", str_signature[:40], '...', str_signature[-17:])
    print("Length of Sig. = ", len(signature))
    if (verify(pk, message, signature) == True):  # verifying
        print("Verification passed!!")
    else:
        print("Verification failed!!")
        return False
    return True

if __name__ == "__main__":
    cases = 2  # Number of tests
    print("**Testing of keygen, sign and verify procedures of SOLMAE-", SOLMAE_D)
    for i in range(cases):
        print("\n<< Test Case :", i+1, ">>")
        test_s_signature(i)  # degree of cyclotomic poly. (power of 2)
    print("\nTest passed:")
```

**脚本 7.6** solmae.py 的测试脚本

根据 `params.py` 中 `SOLMAE_D` 的值，图 7.8 和图 7.9 分别展示了 SOLMAE-512 和 SOLMAE-1024 的两次测试，包括随机生成的密钥数据、随机生成的 512 字节消息、其十六进制表示的签名以及签名验证。

**SOLMAE-512 的密钥生成、签名和验证过程测试**

<< 测试用例 : 1 >>
==SOLMAE-512 密钥生成函数的前 10 个值
f           = [-5, 5, 3, 0, 2, ...]
g           = [-2, -1, 0, -5, -3, ...]
F           = [15, -3, 17, -36, -9, ...]
G           = [-29, -4, 22, -4, -37, ...]
h           = [10584, 7983, 3214, 11619, 2601, ...]
f_fft       = [18.000-106.311j, 51.018-54.726j, 98.702-53.016j, ...]
g_fft       = [33.266+53.408j, -56.722+65.946j, -0.474+5.675j, ...]
F_fft       = [491.941+455.316j, 251.152+124.845j, 239.141+322.386j, ...]
G_fft       = [-372.041+103.780j, -185.559-13.212j, 76.266+53.164j, ...]
beta10_fft  = [18.000-106.311j, 51.018-54.726j, 98.702-53.016j, ...]
beta11_fft  = [33.266+53.408j, -56.722+65.946j, -0.474+5.675j, ...]
beta20_fft  = [491.941+455.316j, 251.152+124.845j, 239.141+322.386j, ...]
beta21_fft  = [-372.041+103.780j, -185.559-13.212j, 76.266+53.164j, ...]
Sigma1      = [0.377, 0.705, 0.776, ...]
Sigma2      = [1.148, 0.914, 0.848, ...]
Message = 3ec29088765e80f921aeb648ea26a2f990774b0f ... c24af424a492e304a
消息长度：  512
Signature = 3904988187c26069f7c51cca41f625f9f53096c2 ... 5b88000000000000
签名长度：  666
验证通过！！

<< 测试用例 : 2 >>
==SOLMAE-512 密钥生成函数的前 10 个值
f           = [0, 1, -5, 0, -3, ...]
g           = [-6, -1, -3, -1, -2, ...]
F           = [51, 4, 2, 22, 51, ...]
G           = [16, -6, 13, 5, 12, ...]
h           = [6845, 7786, 11420, 8450, 5856, ...]
f_fft       = [-61.847+80.484j, 19.041+50.656j, 0.231-62.664j, ...]
g_fft       = [-20.460+49.238j, 99.208-36.054j, -67.567-74.826j, ...]
F_fft       = [176.840+328.914j, -144.564+256.211j, -32.664+83.685j, ...]
G_fft       = [60.618+46.905j, 576.527+74.884j, 52.452+331.064j, ...]
beta10_fft  = [-61.847+80.484j, 19.041+50.656j, 0.231-62.664j, ...]
beta11_fft  = [-20.460+49.238j, 99.208-36.054j, -67.567-74.826j, ...]
beta20_fft  = [176.840+328.914j, -144.564+256.211j, -32.664+83.685j, ...]
beta21_fft  = [60.618+46.905j, 576.527+74.884j, 52.452+331.064j, ...]
Sigma1      = [0.708, 0.592, 0.589, ...]
Sigma2      = [0.912, 1.008, 1.010, ...]
Message = 4334893654155d5775a36745639d558ce560f90e ... 725c8b75fb1be718a
消息长度：  512
Signature = 39f0ec9b78f3115807b58bb7c4ae478234b8a42e ... 0000000000000000
签名长度：  666
验证通过！！

测试通过：

图 7.8 SOLMAE-512 的密钥生成、签名和验证过程的两次测试

**SOLMAE-1024 的密钥生成、签名和验证过程测试**

<< 测试用例 : 1 >>
==SOLMAE-1024 密钥生成函数的前 10 个值
f           = [-3, -2, -4, -1, 5, ...]
g           = [2, -1, -2, 1, -2, ...]
F           = [-22, 10, -21, -9, 3, ...]
G           = [30, 3, 58, -15, -14, ...]
h           = [6723, 11180, 8130, 1914, 7378, ...]
f_fft       = [-104.280-96.797j, -69.196-56.365j, 34.935-44.066j, ...]
g_fft       = [21.710+25.918j, 67.878+30.724j, -55.365+120.224j, ...]
F_fft       = [-226.288+2151.829j, 35.686+60.839j, -400.363+278.509j, ...]
G_fft       = [53.959-441.838j, -148.546+45.477j, 896.346-688.553j, ...]
beta10_fft  = [-104.280-96.797j, -69.196-56.365j, 34.935-44.066j, ...]
beta11_fft  = [21.710+25.918j, 67.878+30.724j, -55.365+120.224j, ...]
beta20_fft  = [-226.288+2151.829j, 35.686+60.839j, -400.363+278.509j, ...]
beta21_fft  = [53.959-441.838j, -148.546+45.477j, 896.346-688.553j, ...]
Sigma1      = [0.998, 1.624, 1.045, ...]
Sigma2      = [2.592, 1.891, 2.537, ...]
Message = 9ba020beb78f34e3b1f52596c519c754cd6079ed ... d8ba0867d484b8fc6
消息长度：  1024
Signature = 3adeee535b7f475a7cdcf9fb6ac0874885711af9 ... 0000000000000000
签名长度：  1375
验证通过！！

<< 测试用例 : 2 >>
==SOLMAE-1024 密钥生成函数的前 10 个值
f           = [2, 1, 0, -2, -2, ...]
g           = [1, 0, 2, -1, 0, ...]
F           = [-11, -24, -25, 40, -8, ...]
G           = [24, -24, 6, -12, 13, ...]
h           = [7104, 9935, 3501, 9095, 4081, ...]
f_fft       = [-37.253+120.370j, -33.444-47.082j, 73.358-60.210j, ...]
g_fft       = [82.878-10.505j, 47.505+103.520j, -38.000+51.986j, ...]
F_fft       = [-153.026-842.464j, 136.612-8.505j, -325.009+21.104j, ...]
G_fft       = [-495.479+230.134j, -391.067+139.759j, 310.058+13.235j, ...]
beta10_fft  = [-37.253+120.370j, -33.444-47.082j, 73.358-60.210j, ...]
beta11_fft  = [82.878-10.505j, 47.505+103.520j, -38.000+51.986j, ...]
beta20_fft  = [-153.026-842.464j, 136.612-8.505j, -325.009+21.104j, ...]
beta21_fft  = [-495.479+230.134j, -391.067+139.759j, 310.058+13.235j, ...]
Sigma1      = [0.902, 1.369, 1.662, ...]
Sigma2      = [2.703, 2.166, 1.852, ...]
Message = 264c693071384b6f504be07550470cbc07aa6b0e ... a1f380fcbb19e03fa
消息长度：  1024
Signature = 3a710d9db76fd70aac9dc1f4a89d79b6b5ce7f9 ... 0000000000000000
签名长度：  1375
验证通过！！

测试通过：

图 7.9 SOLMAE-1024 的密钥生成、签名和验证过程的两次测试

## 第八章
结语

在本专著中，我们总结了FALCON与SOLMAE在比较分析中的关键见解，特别是在后量子密码学不断发展的背景下。鉴于量子计算的快速发展，它强调了对能够抵御量子攻击的安全算法日益增长的需求。虽然FALCON作为NIST选定的后量子密码标准后量子签名之一，已被广泛认为是开创性的签名方案，但SOLMAE提供了更简单的实现和增强的性能等实际优势。

FALCON和SOLMAE都确保了消息在面对攻击者修改或伪造时的完整性，即使在未来量子计算时代也能保证长期安全性。与基于数论的DSA或ECDSA相比，这些方案需要对代数有更深入的理解。为了帮助理解FALCON和SOLMAE的详细内部操作，我们逐步测试了用Python脚本实现的主要模块，以增强具有本科知识水平读者的理解。

FALCON和SOLMAE的密钥生成、签名和验证过程依赖于一组安全参数，这些参数在`parameters.py`模块中生成和验证。这些参数的结果允许配置FALCON-512和SOLMAE-512（NIST安全级别I），以及FALCON-1024和SOLMAE-1024（NIST安全级别V）。我们还使用Python的可视化和统计测量包提供了随机生成数的高斯分布和均匀分布的可视化。

后量子密码学的主要关注点之一仍然是侧信道攻击，这些攻击随着密码算法的发展而演变。SOLMAE通过简化采样程序并引入可并行化特性，似乎比FALCON更能应对这些挑战，其掩码技术的复杂性更低。持续改进性能对于领先于量子威胁至关重要。此外，确保跨不同平台的安全性——特别是针对功耗、计时和电磁攻击等——仍然是一个关键问题。

这些考虑强调了在开发稳健的后量子密码学中进行持续研究和优化的必要性。

最后，随着该领域研究的继续，密码学界必须保持警惕，解决潜在的弱点，构建不仅抗量子而且能够适应互联世界动态需求的系统。

在Kim的工作[21]中，基于其Python实现，对FALCON和SOLMAE进行了性能比较。该研究通过分析执行速度和整体效率来评估它们的效率，以获得全面的理解。他在[22]中的配套论文使用其C实现对FALCON和SOLMAE进行了渐近复杂度和性能比较，以进行更现实的性能评估。

最后，SOLMAE于2024年12月6日被确立为韩国TTA标准，标题为《基于NTRU格的量子安全数字签名 - 第1部分：通用规范》（韩语），TTAK.KO-12.0410-Part 1 [23]，其第2部分计划于2025年确立为TTA标准。

## 参考文献

1.  Diffie, W., Hellman, M.E.: New directions in cryptography. IEEE Trans. Inf. Theory 22(6), 644–654 (1976). https://doi.org/10.1109/TIT.1976.1055638
2.  Ducas, L.: Shortest vector from lattice sieving: a few dimensions for free. In: Nielsen, J.B., Rijmen, V. (eds.) EUROCRYPT 2018, Part I, vol. 10820, pp. 125–145. Springer, Heidelberg (2018)
3.  Ducas, L., Prest, T.: Fast Fourier orthogonalization. In: Abramov, S.A., Zima, E.V., Gao, X.S. (eds.) Proceedings of the ACM on International Symposium on Symbolic and Algebraic Computation, ISSAC 2016, pp. 191–198. ACM, Waterloo (2016)
4.  Ducas, L., Lyubashevsky, V., Prest, T.: Efficient identity-based encryption over NTRU lattices. In: Sarkar, P., Iwata, T. (eds.) ASIACRYPT 2014, Part II. LNCS, vol. 8874, pp. 22–41. Springer, Heidelberg (2014)
5.  ElGamal, T.: A public key cryptosystem and a signature scheme based on discrete logarithms. IEEE Trans. Inf. Theory 31(4), 469–472 (1985). https://doi.org/10.1109/TIT.1985.1057074
6.  Espitau, T., Fouque, P.A., Gérard, F., Rossi, M., Takahashi, A., Tibouchi, M., Wallet, A., Yu, Y.: Mitaka: a simpler, parallelizable, maskable variant of FALCON. In: Dunkelman, O., Dziembowski, S. (eds.) Advances in Cryptology – EUROCRYPT 2022, pp. 222–253. Springer International Publishing, Cham (2022)
7.  Espitau, T., Fouque, P.A., Gérard, F., Rossi, M., Takahashi, A., Tibouchi, M., Wallet, A., Yu, Y.: Mitaka: a simpler, parallelizable, maskable variant of Falcon. In: Advances in Cryptology, Proc. of EUROCRYPT 2022, Part III, pp. 222–253 (2022)
8.  Espitau, T., Nguyen, T.T.Q., Sun, C., Tibouchi, M., Wallet, A.: Antrag: annular NTRU trapdoor generation. In: Proc. of Asiacrypt 2023, Part VII, Guangzhou, pp. 3–32 (2023)
9.  Fouque, P.A., Hoffstein, J., Kirchner, P., Lyubashevsky, V., Pornin, T., Prest, T., Ricosset, T., Seiler, G., Whyte, W., Zhang, Z.: Falcon: Fast-fourier lattice-based compact signatures over NTRU. https://falcon-sign.info/
10. Fouque, P.A., Kirchner, P., Tibouchi, M., Wallet, A., Yu, Y.: Key recovery from Gram-Schmidt norm leakage in hash-and-sign signatures over NTRU lattices. Cryptology ePrint Archive, Paper 2019/1180 (2019). https://eprint.iacr.org/2019/1180
11. Gentry, C., Peikert, C., Vaikuntanathan, V.: How to use a short basis: trapdoors for hard lattices and new cryptographic constructions. In: Proc. of 40th ACM STOC 2008, pp. 197–206 (2008)
12. Gentry, C., Peikert, C., Vaikuntanathan, V.: Trapdoors for hard lattices and new cryptographic constructions. In: Proceedings of the 40th Annual ACM Symposium on Theory of Computing (STOC), pp. 197–206. ACM, Victoria (2008). https://doi.org/10.1145/1374376.1374407
13. Goldreich, O., Goldwasser, S., Halevi, S.: Public-key cryptosystems from lattice reduction problems. In: Advances in Cryptology, Proc. of Crypto 1997, pp. 112–131 (1997)
14. Goldwasser, S., Bellare, M.: Lecture Notes on Cryptography. Massachusetts Institute of Technology (2001). Available online at https://cseweb.ucsd.edu/~mihir/papers/gb.html
15. Hoffstein, J., Pipher, J., Silverman, J.H.: NTRU: a ring-based public key cryptosystem. In: Algorithmic Number Theory, Third International Symposium, ANTS-III, Portland, June 21–25, 1998. Lecture Notes in Computer Science, vol. 1423, pp. 267–288. Springer, Berlin (1998)
16. Hoffstein, J., Howgrave-Graham, N., Pipher, J., Silverman, J.H., Whyte, W.: NTRUSIGN: digital signatures using the NTRU lattice. In: Joye, M. (ed.) CT-RSA 2003. LNCS, vol. 2612, pp. 122–140. Springer, Heidelberg (2003)
17. Howe, J., Prest, T., Ricosset, T., Rossi, M.: Isochronous gaussian sampling: from inception to implementation. Cryptology ePrint Archive, Paper 2019/1411 (2019). https://eprint.iacr.org/2019/1411
18. Hulsing, A., Bernstein, D.J., Dobraunig, C., Eichlseder, M., Fluhrer, S., Gazdag, S.L., Kampanakis, P., Kolbl, S., Lange, T., Lauridsen, M.M., Mendel, F., Niederhagen, R., Rechberger, C., Rijneveld, J., Schwabe, P., Aumasson, J.P., Westerbaan, B., Beullens, W.: Sphincs+. https://sphincs.org/
19. IBM: Expanding the IBM quantum roadmap to anticipate the future of quantum-centric supercomputing (2022). https://research.ibm.com/blog/ibm-quantum-roadmap-2025
20. Kahn, D.: The Codebreakers: The Comprehensive History of Secret Communication from Ancient Times to the Internet. Scribner, New York (1996)
21. Kim, K.: Theoretical and empirical analysis of FALCON and SOLMAE using their python implementation. In: Seo, H., Kim, S. (eds.) Information Security and Cryptology – ICISC 2023, pp. 235–260. Springer Nature Singapore, Singapore (2024)
22. Kim, K., Kim, Y.: Asymptotic complexity and performance comparison of FALCON and SOLMAE using their C implementation. Springer Briefs in Information Security and Cryptography, ISBN 978-3-031-81249-1, Springer
23. Kim, K., Kim, Y.: Quantum-safe digital signature based on NTRU lattices - Part 1: General (in Korean). TTAK.KO-12.0410-Part 1 (2024)
24. Kim, K., Tibouchi, M., Espitau, T., Takashima, A., Wallet, A., Yu, Y., Guiley, S., Kim, S.: SOLMAE: algorithm specification. Updated SOLMAE, IRCS Blog (2023). https://ircs.re.kr/?p=1714
25. Koblitz, N.: Elliptic curve cryptosystems. Math. Comput. 48(177), 203–209 (1987). https://doi.org/10.2307/2007884
26. KpqC: Korean post-quantum cryptography (2020). https://kpqc.or.kr/
27. Lyubashevsky, V.: Fiat-shamir with aborts: applications to lattice and factoring-based signatures. In: Advances in Cryptology - ASIACRYPT 2009. Lecture Notes in Computer Science, vol. 5912, pp. 598–616. Springer (2009). https://doi.org/10.1007/978-3-642-10366-7_35
28. Lyubashevsky, V., Ducas, L., Kiltz, E., Lepoint, T., Schwabe, P., Seiler, G., Stehle, D., Bai, S.: CRYSTALS-Dilithium. https://pq-crystals.org/dilithium/index.shtml
29. Miller, V.S.: Use of elliptic curves in cryptography. In: Advances in Cryptology – CRYPTO ’85. Lecture Notes in Computer Science, vol. 218, pp. 417–426. Springer (1986). https://doi.org/10.1007/3-540-39799-X_31
30. Min, S., Yamamoto, G., Kim, K.: Weak property of malleability in NTRUSign. In: Proc. of ACISP 2004. LNCS, vol. 3108, pp. 379–390 (2004)
31. National Institute of Standards and Technology: FIPS 197: Advanced Encryption Standard (AES) (November 2001). https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf
32. National Institute of Standards and Technology: FIPS 186-4: Digital Signature Standard (DSS) (July 2013). https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-4.pdf
33. National Institute of Standards and Technology: FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (August 2024). https://doi.org/10.6028/NIST.FIPS.203
34. National Institute of Standards and Technology: FIPS 204: Module-Lattice-Based Digital Signature Standard (August 2024). https://doi.org/10.6028/NIST.FIPS.204
35. National Institute of Standards and Technology: FIPS 205: Stateless Hash-Based Digital Signature Standard (August 2024). https://doi.org/10.6028/NIST.FIPS.205

## 参考文献

36. Nguyen, P.Q., Regev, O.: 学习平行六面体：对GGH和NTRU签名的密码分析。J. Cryptol. **22**(2), 139–160 (2009)

37. NIST: 后量子密码学 (2016)。[https://csrc.nist.gov/projects/post-quantum-cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)

38. Pornin, T., Prest, T.: 使用域范数进行NTRU密钥生成的更高效算法。见：Lin, D., Sako, K. (编) 公钥密码学 – PKC 2019, pp. 504–533. Springer International Publishing, Cham (2019)

39. Prest, T.: 格密码中的高斯采样。博士论文，巴黎高等师范学院 (2015)

40. Rivest, R.L., Shamir, A., Adleman, L.: 一种获取数字签名和公钥密码系统的方法。Commun. ACM **21**(2), 120–126 (1978)。[https://doi.org/10.1145/359340.359342](https://doi.org/10.1145/359340.359342)

41. Schwabe, P., Avanzi, R., Bos, J., Ducas, L., Kiltz, E., Lepoint, T., Lyubashevsky, V., Schanck, J.M., Seiler, G., Stehle, D., Ding, J.: Crystal-kyber。[https://pq-crystals.org/kyber/index.shtml](https://pq-crystals.org/kyber/index.shtml)

42. Shannon, C.E.: 保密系统的通信理论。Bell Syst. Tech. J. **28**(4), 656–715 (1949)

43. Shor, P.W.: 量子计算机上用于质因数分解和离散对数的多项式时间算法。SIAM Rev. **41**(2), 303–332 (1999)

44. Stehlé, D., Steinfeld, R.: 使NTRU的安全性与理想格上的最坏情况问题相当。见：Paterson, K.G. (编) EUROCRYPT 2011. LNCS, vol. 6632, pp. 27–47. Springer, Heidelberg (2011)

45. Wikipedia: 现在收集，以后解密 (2023)。[https://en.wikipedia.org/wiki/Harvest_now_decrypt_later](https://en.wikipedia.org/wiki/Harvest_now_decrypt_later)

## 索引

**符号**
- $\ell_2$-范数, 5
- $\ell_\infty$-范数, 5
- $q$-元格, 7
- ANTRAG, 19
- DILITHIUM, 3
- FALCON-512, 42
- FALCON-1024, 42
- KYBER, 3
- MITAKA, 19
- NTRUENCRYPT, 11
- NTRUSIGN, 11
- NtruSolve, 22
- SOLMAE-512, 61
- SOLMAE-1024, 61
- SPHINCS+, 3

**B**
- 类Bézout方程, 22

**C**
- 最近向量问题 (CVP), 11
- 分圆多项式, 19
- 分圆环, 19

**D**
- Diffie和Hellman (DH), 2
- 数字签名算法 (DSA), 2
- 数字签名 (DS), 2
- 离散傅里叶变换 (DFT), 8
- 离散高斯分布, 8

**E**
- ElGamal, 2
- 欧拉函数, 5

**F**
- 快速傅里叶变换 (FFT), 22
- ffSampling, 14
- 带中止的Fiat-Shamir, 2
- 满秩矩阵, 7

**G**
- GGH, 11
- 格拉姆-施密特正交化 (GSO), 8

**H**
- 哈希-然后-签名, 2

**I**
- 内积, 6

**K**
- 密钥封装机制 (KEM), 2

**L**
- 格, 7
- LDL*分解, 9

**M**
- 矩阵, 5

**N**
- NTRU格, 7
- NTRU判定问题, 8
- NTRU搜索问题, 8
- 数域, 5
- 数论变换 (NTT), 17, 24
- 数论应用/第N次截断多项式 (NTRU), 11

**P**
- 后量子密码学 (PQC), 3
- Python, 27

**Q**
- 商环, 5

**R**
- 环格, 7
- Rivest Shamir Adleman (RSA), 2

**S**
- 标量, 5
- Shor, P.W., 2
- 侧信道攻击, 79

**V**
- 向量, 5
- 格的体积, 7

© 编者（如适用）和作者，根据Springer Nature Switzerland AG 2025的独家许可
K. Kim, *Practical Post-Quantum Signatures*, SpringerBriefs in Information Security and Cryptography, https://doi.org/10.1007/978-3-031-81250-7