

# 使用Python进行光学电磁场分析

金属与介电纳米结构中的实际应用

Kotaro Kajikawa 与 Takayuki Okamoto

![img](img/6257e3cb567c70d58857dd6a4dda7f8d_0_0.png)

# 使用Python进行光学电磁场分析

在本书中，Kajikawa 和 Okamoto 阐述了如何使用 Python 来计算和可视化微观结构与系统的光学响应。全书通过多样化的示例，指导读者将理论知识应用于实际场景。

电磁场分析对于确定具有微观结构的材料的光学响应通常是必要的。尽管其原理被广泛阐述，但结果的实际计算和可视化却未被充分介绍，且仍具挑战性。Python 是进行此项工作的理想语言，因为它拥有庞大的功能库用于可视化分析结果，并且适合编程初学者以低成本使用，因此相较于 Fortran、BASIC 和 C 等语言具有诸多优势。在此，作者介绍了 Python 在纳米光子学领域各种电磁场分析场景中的应用。本书前半部分描述了具有解析解的结构案例，涉及球形和圆柱形结构中的散射与吸收，以及旋转椭球体、球体聚集体和半球形结构等复杂结构等场景。后半部分则描述了包括严格耦合波分析、时域有限差分法和离散偶极近似在内的数值求解各种结构的方法。本书使读者能够快速、低成本且准确地进行自己的电磁场分析，而无需深入研究其他复杂且耗时的方法或程序。

本书对于光学和光子学领域的研究人员和研究生来说非常宝贵。此外，其内容不仅对进行电磁场分析的人有用，对模拟物理、化学和生物现象的人也同样适用。

**Kotaro Kajikawa** 是东京科学大学（前身为东京工业大学）的教授。他于1987年、1989年和1992年分别获得东京工业大学的学士、硕士和博士学位。Kajikawa 教授是日本应用物理学会的会员和会士。他发表了约140篇期刊文章并著有10本书。

**Takayuki Okamoto** 于2022年从理化学研究所退休，他自1986年起在那里担任研究科学家。他于1981年、1983年和1986年分别获得大阪大学的学士、硕士和博士学位。他发表了超过80篇经同行评审的论文。

![img](img/6257e3cb567c70d58857dd6a4dda7f8d_2_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 使用Python进行光学电磁场分析

金属与介电纳米结构中的实际应用

Kotaro Kajikawa 与 Takayuki Okamoto

![img](img/6257e3cb567c70d58857dd6a4dda7f8d_3_0.png)

第一版于2025年由CRC Press出版
地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及由CRC Press出版
地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press 是 Taylor & Francis Group, LLC 的一个印记*

© 2025 Kotaro Kajikawa 与 Takayuki Okamoto

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以这种形式出版的许可，我们向版权所有者致歉。如果任何版权材料未被确认，请写信告知我们，以便我们在任何未来的重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式（无论是电子、机械或其他方式，无论是目前已知或今后发明的，包括影印、缩微拍摄和录音）进行重印、复制、传输或利用，也不得用于任何信息存储或检索系统，除非获得出版商的书面许可。

要获得复印许可或以电子方式使用本作品的材料，请访问 [www.copyright.com](http://www.copyright.com) 或联系版权结算中心 (CCC)，地址：222 Rosewood Drive, Danvers, MA 01923, 978-750-8400。对于在CCC上不可用的作品，请联系 [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-41351-8 (精装)
ISBN: 978-1-032-41352-5 (平装)
ISBN: 978-1-003-35767-4 (电子书)

DOI: [10.1201/9781003357674](https://doi.org/10.1201/9781003357674)

由 KnowledgeWorks Global Ltd. 使用 CMR10 字体排版。

## 目录

前言 ix

关于作者 xi

1 分层结构的反射率和透射率计算 1

1.1 引言 1

1.2 界面处的反射和透射 3

1.3 薄膜的反射和透射 11

1.4 传输矩阵 16

1.5 各向异性介质的传输矩阵方法 21

1.5.1 本征传播模式与边界条件 21

1.5.2 各向异性介质的传输矩阵方法 24

1.5.3 双曲超材料 26

2 球体的电磁分析 36

2.1 理论 36

2.1.1 长波近似 36

2.1.2 考虑延迟的球体光学响应计算 37

2.1.3 核壳结构（长波近似） 39

2.1.4 核壳结构（考虑延迟） 40

2.2 编程 41

2.2.1 长波近似 41

2.2.2 考虑延迟的球体计算 44

2.2.3 核壳结构 47

3 圆柱体的电磁分析 54

3.1 引言 54

3.2 理论 55

3.2.1 圆柱体 55

3.2.2 核壳圆柱体 56

3.3 编程 58

3.3.1 圆柱体 58

3.3.2 核壳圆柱体 60

4 其他形状粒子的解析计算 65

4.1 椭球体 65

4.1.1 雪茄形 65

4.1.2 煎饼形 68

4.1.3 核壳椭球体 69

4.2 基底上方的球体 69

4.2.1 法向分量 70

4.2.2 面内分量 71

4.3 双球体 75

4.4 基底上的截断球体 77

5 严格耦合波分析：RCWA 82

5.1 引言 82

5.1.1 TE偏振 83

5.1.2 TM偏振 86

5.1.3 正确的傅里叶级数 90

5.2 S（散射）矩阵方法 92

5.2.1 T矩阵、S矩阵和R矩阵 92

5.2.2 S矩阵方法 93

5.2.3 无需T矩阵的方法 98

5.2.4 入射场、反射场和透射场之间的关系 99

5.2.5 光栅区域中的场 100

5.2.6 从入射侧递归计算S矩阵 102

5.3 二维光栅 103

5.3.1 笛卡尔坐标系中的二维光栅 104

5.3.2 收敛性的改进 109

6.3.1 Drude色散 110

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 前言

在讨论纳米结构材料的光学响应时，通常需要进行电磁场分析。虽然光学教科书中描述了相关原理，但通常需要借助计算机计算才能更好地理解光学响应。使用商用软件进行电磁场分析具有良好的编程前景，并能以较小的努力提供出色的洞察力，但并非人人都能轻松掌握。

Python 是一种具有优秀程序代码描述性的计算机语言；任何人都可以编写出有前景的程序。此外，由于其拥有用于科学和技术计算的各种函数的广泛库，它易于使用。由于它们在机器学习和统计学中被广泛使用，互联网上提供了丰富的信息。在许多情况下，它们提供了足够的计算速度。这种编程语言适合像作者这样需要使用计算设施来解释实验结果或设计光学结构的非编程专家。最重要的是，它是开源的，并且在各种平台（如 Linux、Windows 和 Mac OS）上广泛可用，且免费。

本书是一本关于计算和可视化纳米结构及系统光学响应的实用指南，其中包含 Python 程序示例。我们的目标是弥合理解语言与实际编程之间的差距。虽然程序可能不是最优的，但我们努力以直接的方式解释背景电磁场分析，将其转化为程序，并呈现真实研究中的有价值内容。这种实用方法将使你对编程充满信心。

第 1-4 章和第 7 章的作者 Kajikawa 深入研究了解析计算，而第 5 章和第 6 章的作者 Okamoto 则专注于数值计算。这两种方法各有优缺点，根据问题的不同，恰当地使用它们至关重要。我们希望本书能激发光学和纳米结构材料领域的新发现和突破。本书中的所有程序均基于 Python 3 版本。

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 关于作者

**Kotaro Kajikawa** 是东京科学大学（前东京工业大学）的教授。他于 1987 年、1989 年和 1992 年分别获得东京工业大学的学士、硕士和博士学位。Kajikawa 教授是日本应用物理学会的会员和会士。他是大约 140 篇期刊文章和 10 本书的作者。

**Takayuki Okamoto** 于 2022 年从理化学研究所退休，他自 1986 年起在那里担任研究科学家。他于 1981 年、1983 年和 1986 年分别获得大阪大学的学士、硕士和博士学位。他是 80 多篇经同行评审论文的作者。

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 1 层状结构的反射率和透射率计算

计算光入射到层状结构时的反射率和透射率在光学以及物理、化学、生物学、材料科学和电子学等各个领域都是必要的。例如，它用于测量薄膜的厚度。本章使用 Python 描述计算界面和多层膜处光传输和反射的程序。

### 1.1 引言

作为准备，简要介绍光作为电磁波。¹ 光具有粒子性和波动性。反射、透射、散射等被认为具有波动性，其中光是像无线电波一样的电磁波。真空中的波长 $\lambda_0$ 和频率 $\nu$ 具有以下关系：

$$\lambda_0 = \frac{c}{\nu} \quad (1.1)$$

其中 $c$ 是真空中的光速。折射率 $n$ 决定了电磁波在介质中的相速度，是最基本的光学常数。如果光在折射率为 $n$ 的介质中传播，波长 $\lambda$ 会从 $\lambda_0$ 发生变化。

$$\lambda = \frac{\lambda_0}{n} = \frac{c}{n\nu}. \quad (1.2)$$

折射率 $n$ 与介质的介电常数 $\epsilon$ 的关系为 $n = \sqrt{\epsilon}$。²

¹该领域的教科书列于参考文献 [1, 2, 3] 中。
²在本书中，当简单提及“介电常数”时，我们指的是相对磁导率。磁导率同理。

除了频率 $\nu$，角频率 $\omega$（即 $\nu$ 乘以 $2\pi$）也经常被使用。角频率 $\omega$ 对应于波数 $k$，表示每 $2\pi$ 的波数。波数矢量 $\boldsymbol{k}$ 是一个矢量，其长度是波数 $k$，方向是波前方向。它是一个与光的动量矢量 $\boldsymbol{p}$ 相关的量，关系为 $\boldsymbol{p} = \hbar\boldsymbol{k}$，其中参数 $\hbar$ 是普朗克常数 $h$ 除以 $2\pi$。另一方面，角频率 $\omega$ 是一个与光的能量 $U$ 相关的量，关系为 $U = \hbar\omega$。$\omega$ 和 $k$ 之间的关系称为色散关系。在没有边界（自由空间）的折射率为 $n$ 的介质中，关系为 $k = nk_0$。这里，$k_0$ 是真空中的波数，且 $k_0 = \omega/c$。然而，当光通过光子晶体、波导或其他受限结构传播时，色散关系有时会变得复杂。

考虑波数矢量为 $\boldsymbol{k}$ 的光在折射率为 $n$ 的均匀介质中传播的情况。在自由空间中传播的电磁波在位置 $\boldsymbol{r}$ 处的电场 $\boldsymbol{E}$ 表示为

$$\boldsymbol{E} = \boldsymbol{E}_0 \exp(i(\boldsymbol{k} \cdot \boldsymbol{r} - \omega t)). \tag{1.3}$$

这里，$\boldsymbol{E}_0$ 是光电场的振幅矢量。电场 $\boldsymbol{E}$ 的方向称为偏振。在自由空间中，存在一个垂直于电场 $\boldsymbol{E}$ 的磁场 $\boldsymbol{H}$。磁场也是一个矢量，其表达式类似于公式 (1.3)。它与电场 $\boldsymbol{E}$ 的关系为

$$\boldsymbol{H} = \frac{\boldsymbol{k} \times \boldsymbol{E}}{\mu_0 \mu \omega} \tag{1.4}$$
$$\boldsymbol{E} = -\frac{\boldsymbol{k} \times \boldsymbol{H}}{\epsilon_0 \epsilon \omega}, \tag{1.5}$$

其中 $\times$ 是外积，$\mu$ 是相对磁导率，$\epsilon_0$ 和 $\mu_0$ 分别是真空介电常数和磁导率。我们有电场和磁场之间的关系，$c = 1/\sqrt{\epsilon_0 \mu_0}$。使用真空阻抗 $Z_0$，

$$H = \frac{nE}{Z_0}, \tag{1.6}$$

其中

$$Z_0 = \sqrt{\frac{\mu_0}{\epsilon_0}}. \tag{1.7}$$

光通常通过光电探测器或其他方式观测为强度。单位时间内观测到的光能流（坡印廷矢量）$\boldsymbol{S}$ 表示如下：

$$\boldsymbol{S} = \boldsymbol{E} \times \boldsymbol{H} \tag{1.8}$$

在各向同性介质中，坡印廷矢量的方向是能量流动的方向，与波数矢量 $\boldsymbol{k}$ 的方向相同。坡印廷矢量的时间平均值定义为强度（辐照度），表示为 $I$，如下所示³：

$$I = \int_0^{2\pi} \boldsymbol{S} \, dt = \int_0^{2\pi} \boldsymbol{E} \times \boldsymbol{H} \, dt = \frac{1}{2} |\boldsymbol{E}_0| |\boldsymbol{H}_0| = \frac{n}{2Z_0} |\boldsymbol{E}_0|^2 \quad (1.9)$$

我们经常忽略比例常数。那么，$I = |\boldsymbol{E}|^2$。在本书中，除非另有说明，我们认为电场的平方就是强度。由于 $\boldsymbol{E}$ 是一个复矢量，通常 $I = \boldsymbol{E}\boldsymbol{E}^*$，其中 $\boldsymbol{E}^*$ 是 $\boldsymbol{E}$ 的复共轭。

### 1.2 界面处的反射和透射

作为最基本的示例，考虑光入射到两种介质之间的界面的情况，如图 1.1 所示。设入射侧为介质 1，透射侧为介质 2。在这种情况下，光有两个偏振方向：一个是 p 偏振，光的电场在入射面内振荡；⁴ 另一个是 s 偏振，电场在垂直于入射面的方向振荡。前者也称为 TM（横磁）偏振，后者称为 TE（横电）偏振。p 偏振的方向有两种可能的定义，但在本书中，它被定义为图 1.1(a)。当光通过具有不同折射率的界面时，会发生反射和折射。入射角 $\theta_1$ 和折射角 $\theta_2$ 的关系为

$$n_1 \sin \theta_1 = n_2 \sin \theta_2. \quad (1.10)$$

这被称为斯涅尔定律，意味着波数矢量的切向分量在界面处守恒，并且是从最小作用原理推导出来的。因此，斯涅尔定律也可以写成 $k_{1x} = k_{2x}$，其中 $k_{ix}(i = 1 \text{ 或 } 2)$ 是通过介质 $i$ 传播的光的波数矢量的切向（$x$ 方向）分量。

电场是一个矢量，但在考虑透射和反射问题时，我们通常区分 p 偏振和 s 偏振，并将其视为每个偏振的标量 $E$。

³光强度 $I$ 与单位时间内落在单位面积上的光子数成正比。另一方面，光的功率是其总量，即光强度 $I$ 在面积上的积分。

⁴包含入射光的波数矢量和表面法向量的平面称为入射面。

## 4 分层结构的反射率和透射率计算

![img/6257e3cb567c70d58857dd6a4dda7f8d_16_0.png](img/6257e3cb567c70d58857dd6a4dda7f8d_16_0.png)

**图 1.1**
光学几何：(a) p-偏振 和 (b) s-偏振。

设入射光电场强度的大小为 $E_1^+$，反射光电场强度的大小为 $E_1^-$，透射光电场强度的大小为 $E_2^+$。下标表示介质编号，上标 $+$ 和 $-$ 分别表示向下和向上传播的光。反射光电场强度与入射光电场强度之比称为反射系数，光从介质1入射到介质2的反射系数记为 $r_{12}$。类似地，透射光电场强度与入射光电场强度之比称为透射系数，从介质1到介质2的透射系数记为 $t_{12}$。反射系数和透射系数是复数。

反射系数 $r_{12}$ 和透射系数 $t_{12}$ 取决于偏振。对于s-偏振光，它们分别记为 $r_{12}^s$、$t_{12}^s$。对于p-偏振光，它们分别记为 $r_{12}^p$、$t_{12}^p$。给定入射角 $\theta_1$、折射角 $\theta_2$、介质1的折射率 $n_1$ 和介质2的折射率 $n_2$，它们的表达式为

$$r_{12}^s = \frac{n_1 \cos \theta_1 - n_2 \cos \theta_2}{n_1 \cos \theta_1 + n_2 \cos \theta_2} = \frac{k_{1z} - k_{2z}}{k_{1z} + k_{2z}} \quad (1.11)$$
$$t_{12}^s = \frac{2n_1 \cos \theta_1}{n_1 \cos \theta_1 + n_2 \cos \theta_2} = \frac{2k_{1z}}{k_{1z} + k_{2z}} \quad (1.12)$$
$$r_{12}^p = \frac{n_2 \cos \theta_1 - n_1 \cos \theta_2}{n_2 \cos \theta_1 + n_1 \cos \theta_2} = \frac{n_2^2 k_{1z} - n_1^2 k_{2z}}{n_2^2 k_{1z} + n_1^2 k_{2z}} \quad (1.13)$$
$$t_{12}^p = \frac{2n_1 \cos \theta_1}{n_2 \cos \theta_1 + n_1 \cos \theta_2} = \frac{2n_1 n_2 k_{1z}}{n_2^2 k_{1z} + n_1^2 k_{2z}}, \quad (1.14)$$

其中 $k_{iz}$ 是介质 $i$ 中波矢的 $z$ 分量，且 $k_{iz} = n_i k_0 \cos \theta_i$。反射光强度与入射光强度之比是反射率 $R$，透射光强度与入射光强度之比是透射率 $T$，它们都是介于0和1之间的实数。光强由公式 (1.9) 给出，

$$R = rr^*$$
$$T = \frac{n_2 \cos \theta_2}{n_1 \cos \theta_1} tt^*.$$
(1.15)
(1.16)

在透射率计算中取 $\cos \theta$ 的比值，是因为折射角与入射角不同。如果介质中没有吸收，则能量守恒定律

$$R + T = 1$$
(1.17)

成立。

基于上述讨论，我们计算光从折射率为1.0的介质1入射到折射率为1.5的介质2时，每种偏振的反射系数 $r$ 和透射系数 $t$。示例如程序1.1所示，第一行加载了数值库scipy。第二行加载matplotlib库以绘制计算结果。首先，第7行将介质1的折射率赋值给变量n1，第8行将介质2的折射率赋值给变量n2。接下来，第10行的linspace命令用于指定入射角数组。linspace命令的参数是（起始值，结束值，分割数）。数组t1是起始值、结束值和分割数对应的弧度值。在使用数组的简单计算中，我们不需要像Fortran或C那样编写逐个赋值分量的代码。在第12行，我们使用公式 (1.10) 所示的斯涅尔定律，创建折射角数组t2。使用公式 (1.11)–(1.14)，在第13–16行计算p-偏振的透射系数数组tp和反射系数数组rp，以及s-偏振的透射系数数组ts和反射系数数组rs。下一部分是绘制结果。matplotlib库的plot命令参数是（$x$轴变量数组，$y$轴变量数组，图形名称定义）。第18行之后，指定了$x$轴和$y$轴的标签名称和字体大小。上标、希腊字母等可以写成r "$...$"，使用TeX命令。在指定图形标题、字体大小、网格、绘图范围等（使用title命令）后，使用show()命令显示图形。

### 程序 1.1

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi,sin,cos,tan,arcsin,linspace
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid,axis,tight_layout

n1 = 1    # refractive index of medium 1
n2 = 1.5  # refractive index of medium 2

t1Deg = linspace(0, 90, 91)  # Generate array of incident angle t1
t1 = t1Deg /180*pi            # Convert angle of incidence into radians.
t2 = arcsin((n1/n2)*sin(t1))  # Find the refraction angle t2
tp = 2*n1*cos(t1)/(n2*cos(t1)+n1*cos(t2))  # tp
rp = (n2*cos(t1)-n1*cos(t2))/(n2*cos(t1)+n1*cos(t2))  # rp
ts = 2*n1*cos(t1)/(n1*cos(t1)+n2*cos(t2))  # ts
rs = (n1*cos(t1)-n2*cos(t2))/(n1*cos(t1)+n2*cos(t2))  # rs

plt.figure(figsize=(8,6))  # Set figure size
plot(t1Deg,rp, label=r"$r_{12}^{\rm{p}}$",linewidth = 3.0, color
    ='black', linestyle='dashed')  # Plot rp
plot(t1Deg,tp, label=r"$t_{12}^{\rm{p}}$",linewidth = 3.0, color
    ='black')  # Plot tp
plot(t1Deg,rs, label=r"$r_{12}^{\rm{s}}$",linewidth = 3.0, color
    ='gray', linestyle='dashed')  # Plot rs
plot(t1Deg,ts, label=r"$t_{12}^{\rm{s}}$",linewidth = 3.0, color
    ='gray')  # Plot ts
xlabel(r"$\theta_1$ (deg.)",fontsize=20) # Label x-axis
ylabel(r"$r, t$",fontsize=20) # Label y-axis
title("Reflection and Transmission Coefficient",fontsize=18)
# Title of graph
grid(True) # Show grid
axis([0.0,90,-1,1]) # Plot region
legend(fontsize=20,loc='lower right') # Legend and font size
plt.tick_params(labelsize=20) # Axis scales and font size
tight_layout() # Commands to make the graph fit into a frame.
show() # Display graph
```

使用此程序得到的结果如图1.2所示。在入射角为0°时，两种偏振的透射系数相等：$t_{12}^p = t_{12}^s = 0.8$。这是因为此时偏振没有区别。随着角度增加，透射系数单调减小，在90°时为零。反射系数 $r_{12}^p$ 在0°时为0.2，而 $r_{12}^s = -0.2$。p-偏振和s-偏振之间符号相反，是由于p-偏振中入射光和反射光电场正方向的定义所致。$r_{12}^p$ 穿过零点。在穿过零点前后，反射光电场的符号发生反转。

![img/6257e3cb567c70d58857dd6a4dda7f8d_19_0.png](img/6257e3cb567c70d58857dd6a4dda7f8d_19_0.png)

**图 1.2**
透射系数和反射系数（$n_1 = 1$, $n_2 = 1.5$）。

接下来，使用[程序1.2](Program_1.2)，我们考虑光从介质1入射时，针对每种偏振计算的反射率 $R$ 和透射率 $T$。结果如[图1.3](Figure_1.3)所示。偏振方向以上标表示，$T_{12}^p$、$T_{12}^s$、$R_{12}^p$ 和 $R_{12}^s$。在入射角为 $0^\circ$ 时，$R_{12}^p$ 和 $R_{12}^s$ 均为0.04。p-偏振光的反射率 $R_{12}^p$ 减小直到

![img/6257e3cb567c70d58857dd6a4dda7f8d_19_1.png](img/6257e3cb567c70d58857dd6a4dda7f8d_19_1.png)

**图 1.3**
反射率 $R$ 和透射率 $T$（$n_1 = 1.0$, $n_2 = 1.5$）。布儒斯特角 $\theta_B$ 为 $56.3^\circ$。

布儒斯特角 $\theta_{\mathrm{B}}$，此时其值为零。此后，随着入射角增大，$T_{12}^{\mathrm{p}}$ 急剧上升，并在入射角为 $90^{\circ}$ 时达到1。另一方面，s偏振光的反射率 $R_{12}^{\mathrm{s}}$ 单调递增，在入射角为 $90^{\circ}$ 时达到1。注意，在任何入射角下，$R_{12}^{\mathrm{p}} \leq R_{12}^{\mathrm{s}}$。s偏振光的反射率高于p偏振光。

布儒斯特角 $\theta_{\mathrm{B}}$ 通过求解式 (1.13) 中 $r_{\mathrm{p}}$ 为零的角度得到。因此，

$$\tan \theta_{\mathrm{B}} = \frac{n_{2}}{n_{1}}. \tag{1.18}$$

在布儒斯特角，p偏振光的反射率为零，即透射率为1。高功率激光器的输出窗口设计在此角度，以防止损坏激光晶体。至于透射率，在法向入射时，$T_{12}^{\mathrm{p}}$ 和 $T_{12}^{\mathrm{s}}$ 均为0.96。随着入射角增大，s偏振光的 $T_{12}^{\mathrm{s}}$ 单调递减，并在入射角为 $90^{\circ}$ 时变为零。另一方面，$T_{12}^{\mathrm{p}}$ 增加到布儒斯特角 $\theta_{\mathrm{B}}$，此时其值为1。然后，随着入射角继续增大，$T_{12}^{\mathrm{p}}$ 迅速下降，在入射角为 $90^{\circ}$ 时降为零。

### 程序 1.2

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from numpy import pi,sin,cos,tan,arcsin,linspace,arange
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid, axis,tight_layout

n1 = 1     # 介质1的折射率
n2 = 1.5   # 介质2的折射率

t1Deg = linspace(0, 90, 90)  # 生成入射角 t1 的数组（度）
t1  = t1Deg /180*pi           # 将入射角转换为弧度
t2 = arcsin((n1/n2)*sin(t1))  # 求折射角 t2

tp = 2*n1*cos(t1)/(n2*cos(t1)+n1*cos(t2))
    # tp: p偏振的透射系数
rp = (n2*cos(t1)-n1*cos(t2))/(n2*cos(t1)+n1*cos(t2))
    # rp: p偏振的反射系数
ts = 2*n1*cos(t1)/(n1*cos(t1)+n2*cos(t2))
    # ts: s偏振的透射系数
rs = (n1*cos(t1)-n2*cos(t2))/(n1*cos(t1)+n2*cos(t2))
    # rs: s偏振的反射系数

Rp = rp**2                    # Rp: p偏振的反射率
Tp = tp**2*(n2*cos(t2))/(n1*cos(t1)) # Tp: p偏振的透射率
Rs = rs**2                    # Rs: s偏振的反射率
Ts = ts**2*(n2*cos(t2))/(n1*cos(t1)) # Ts: s偏振的透射率

plt.figure(figsize=(8,6))     # 图形尺寸
plot(t1Deg,Rp, label=r"$R_{12}^{\rm{p}}$",linewidth = 3.0, color
    ='black', linestyle='dashed')  # 绘制 Rp
plot(t1Deg,Tp, label=r"$T_{12}^{\rm{p}}$",linewidth = 3.0, color ='black')  # 绘制 Tp
plot(t1Deg,Rs, label=r"$R_{12}^{\rm{s}}$",linewidth = 3.0, color ='gray', linestyle='dashed')    # 绘制 Rs
plot(t1Deg,Ts, label=r"$T_{12}^{\rm{s}}$",linewidth = 3.0, color ='gray')            # 绘制 Ts
xlabel(r"$\theta_1$ (deg.)",fontsize=20)    # x轴标签
ylabel(r"$R, T$",fontsize=20)    # y轴标签
title("Reflectivity and Transmittance",fontsize=18)    # 图形标题
grid(True)    # 显示网格
axis([0.0,90,0,1.1])    # 绘图范围
legend(fontsize=20,loc='lower left')    # 显示图例并设置字体大小
plt.tick_params(labelsize=20)            # 轴刻度
tight_layout()    # 使图形适应框架的命令
show()            # 显示图形
```

接下来，考虑入射介质的折射率大于透射介质的情况。根据斯涅尔定律（式 (1.2)），$\sin \theta_2$ 为

$$\sin \theta_2 = \frac{n_1}{n_2} \sin \theta_1. \tag{1.19}$$

当入射角大于临界角 $\theta_c$ 时发生全反射，其中 $\sin \theta_c = n_2/n_1$，此时 $\sin \theta_2 > 1$。这个问题在数学上通过将 $\theta_2$ 设为复数来解决。然而，在Python编程时需要一些技巧。$\cos \theta_2$ 是一个纯虚数，因为

$$\cos \theta_2 = \pm \sqrt{1 - \sin \theta_2} = \pm i \sqrt{\left(\frac{n_1}{n_2}\right)^2 \sin \theta_1 - 1}. \tag{1.20}$$

这里，$i = \sqrt{-1}$。因此，在程序1.3中，$\sin \theta_1$、$\sin \theta_2$、$\cos \theta_1$ 和 $\cos \theta_2$ 分别被写为复数变量 s1、s2、c1 和 c2。反射系数 rs 和 rp 也是复数，因此在将它们转换为反射率和透射率时，必须取其绝对值的平方，如第24和25行所述。在程序1.3中，使用 abs 函数计算反射率。

### 程序 1.3

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi,sin,cos,tan,arcsin,linspace,arrange,sqrt, zeros
from matplotlib.pyplot import plot,show,xlabel,ylabel,title, legend,grid, axis

n1 = 1.5  # 介质1的折射率
n2 = 1.0  # 介质2的折射率
ep1 = n1**2  # 介质1的介电常数
ep2 = n2**2  # 介质2的介电常数

t1Deg = linspace(0, 90, 90)  # 生成入射角 t1 的数组（度）
t1 = t1Deg /180*pi  # 将入射角转换为弧度
s1 = sin(t1)  # sin(t1)
c1 = cos(t1)  # cos(t1)
s2 = n1/n2*s1  # sin(t2)
c2 = sqrt(1-s2**2)  # cos(t2)
n1z = n1*c1  # n1z=k1z/k0
n2z = n2*c2  # n2z=k2z/k0

rs = (n1z-n2z)/(n1z+n2z)  # s偏振的反射系数
rp = (ep2*n1z-ep1*n2z)/(ep2*n1z+ep1*n2z)  # p偏振的反射系数

RsAbs = abs(rs)**2  # s偏振的反射率
RpAbs = abs(rp)**2  # p偏振的反射率

plot(t1Deg,RpAbs, label=r"$R_{12}^{\rm{p}}$") # 绘制 Rp
plot(t1Deg,RsAbs, label=r"$R_{12}^{\rm{s}}$") # 绘制 Rs
xlabel(r"$\theta_1$ (deg.)",fontsize=20)  # x轴标签
ylabel(r"$R, T$",fontsize=20)  # y轴标签
title("Reflectivity",fontsize=20)  # 图形标题
grid(True)  # 显示网格
axis([0.0,90,0,1.1])  # 绘图范围
legend(fontsize=20,loc='lower right')  # 显示图例并设置字体大小
plt.tick_params(labelsize=20)  # 轴刻度
tight_layout()  # 使图形适应框架的命令
show()  # 显示图形
```

图1.4显示了使用此程序获得的结果。即使光从折射率较高的一侧入射，p偏振光也存在布儒斯特角。s偏振光的反射率始终高于p偏振光。随着入射角增大，反射率在超过临界角后达到1，表明所有光能都被反射。这种状态称为全反射。所有光能都在介质1中被反射，但介质2中存在一种消逝波（称为“倏逝波”）。它是一种随距离界面增加而衰减的电磁波。倏逝波可以用以下方程表示。

$$E_2^+ = t_{12}E_1^+ \exp\left(i\left(\frac{n_1}{n_2}k_2\sin\theta_1x\right)\right)$$
$$\times \exp\left(-k_2\sqrt{\left(\frac{n_1}{n_2}\right)^2 - \sin^2\theta_1} \cdot z\right)\exp(-i\omega t) \quad (1.21)$$

![](img/6257e3cb567c70d58857dd6a4dda7f8d_23_0.png)

**图 1.4**
当介质1的折射率大于介质2（$n_1 = 1.5$，$n_2 = 1$）时，反射率随入射角的变化。

在 $x$ 方向，存在一个波数为 $(\frac{n_1}{n_2})k_2$ 的振荡波，其振幅在 $z$ 方向随距离界面增加而衰减。振幅强度降为 $1/e$ 的距离称为穿透深度 $z_d$。由式 (1.21) 可得，$z_d$ 为

$$z_d = \frac{\lambda_0}{2\pi\sqrt{n_1^2 \sin^2 \theta_1 - n_2^2}}$$ (1.22)

穿透长度通常在光波长的量级。当入射角接近临界角 $\theta_c$ 时，它迅速增加，并在临界角处发散到无穷大。

### 1.3 薄膜的反射与透射

上一节描述了两种各向同性介质界面上的反射和透射计算。虽然这可以应用于水面或厚玻璃板的反射，但对象通常是薄膜或平板。因此，需要确定多层膜的反射率和透射率。在本节中，我们首先考虑一个简单的三层问题，然后描述传递矩阵法，该方法允许计算任意多层膜的反射率和透射率。

考虑光入射到薄膜上，如图1.5所示。例如，这是肥皂泡的情况，其中介质1和介质3是空气

## 12 层状结构的反射率与透射率计算

![img](img/6257e3cb567c70d58857dd6a4dda7f8d_24_0.png)

**图 1.5**
薄膜中的多次反射。

介质2是肥皂膜。设各层的折射率为 $n_1$、$n_2$ 和 $n_3$，该多层膜的反射系数 $r_{13}$、透射系数 $t_{13}$、总反射率 $R_{13}$ 和总透射率 $T_{13}$。如图所示，反射和透射系数可以计算为反射和透射光光电场的无穷级数和。结果为

$$r_{13} = \frac{r_{12} + r_{23} \exp(2k_{2z}d_2i)}{1 + r_{23}r_{12} \exp(2k_{2z}d_2i)}$$ (1.23)

$$t_{13} = \frac{t_{12}t_{23} \exp(k_{2z}d_2i)}{1 + r_{23}r_{12} \exp(2k_{2z}d_2i)}.$$ (1.24)

其中 $r_{ij}$ 和 $t_{ij}$ 是光从介质 $i$ 入射到介质 $j$ 时的反射和透射系数。此外，$k_{2z}$ 是波矢量在 $z$ 方向的分量，使用层2中的折射角 $\theta_2$ 和真空波长 $\lambda_0$ 描述如下：

$$k_{2z} = \frac{2\pi}{\lambda_0} n_2 \cos \theta_2$$ (1.25)

程序1.4展示了一个计算不同入射角下透射系数或透射率的示例程序。在第17行，入射角 t1Deg 被定义为一个数组；在第18-24行，三角函数被定义为变量，例如 s1= sin $\theta_1$ 和 c1= cos $\theta_1$。对应于 t1Deg 中定义的数组，t1、s1-s3 和 c1-c3 也是数组。第35和36行中 exp 参数里使用的 1j 是在 Python 中表示虚数单位的方式。

薄膜的反射与透射

13

### 程序 1.4

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi,sin,cos,tan,exp,arcsin,linspace,arrange,sqrt,zeros
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,legend,grid,axis,tight_layout

n1=1.0   # refractive index of medium 1
n2=1.5   # refractive index of medium 2
n3=1.0   # refractive index of medium 3
ep1=n1**2   # dielectric constant of medium 1
ep2=n2**2   # dielectric constant of medium 2
ep3=n3**2   # dielectric constant of medium 3
d2=100   # Thickness of medium 2 d2 (nm)
WL=500   # Vacuum wavelength WL (nm)
k0=2*pi/WL   # Vacuum wavenumber

t1Deg = linspace(0, 90, 90)   # Generation of an array of incident angles t1. (deg.)
t1 = t1Deg /180*pi   # Convert the angle of incidence into radians.
s1 = sin(t1)         # sin(t1)
c1 = cos(t1)         # cos(t1)
s2 = n1/n2*s1        # sin(t1)
c2 = sqrt(1-s2**2)   # cos(t2)
s3 = n1/n3*s1        # sin(t1)
c3 = sqrt(1-s3**2)   # cos(t3)

n1z=n1*c1            # n1z=k1z/k0
n2z=n2*c2            # n2z=k1z/k0
n3z=n3*c3            # n2z=k1z/k0

rs12=(n1z-n2z)/(n1z+n2z)   # Reflection coefficient for s-pol rs12
rp12=(ep2*n1z-ep1*n2z)/(ep2*n1z+ep1*n2z)   # Reflection coefficient for p-pol rp12
rs23=(n2z-n3z)/(n2z+n3z)           # Reflection coefficient for s-pol rs23
rp23=(ep3*n2z-ep2*n3z)/(ep3*n2z+ep2*n3z)   # Reflection coefficient for p-pol rp23

rs=(rs12+rs23*exp(2*1j*n2z*k0*d2))/(1+rs23*rs12*exp(2*1j*n2z*k0*d2))
rp=(rp12+rp23*exp(2*1j*n2z*k0*d2))/(1+rp23*rp12*exp(2*1j*n2z*k0*d2))

RsAbs=abs(rs)**2   # Reflectivity for s-pol
RpAbs=abs(rp)**2   # Reflectivity for s-pol

plt.figure(figsize=(8,6))     # figure size
plot(t1Deg,RpAbs, label="Rp",linewidth = 3.0, color='black') # Plot Rp
plot(t1Deg,RsAbs, label="Rs",linewidth = 3.0, color='gray') # Plot Rs
xlabel(r"$\theta_1$ (deg.)",fontsize=20)   # Label x-axis
ylabel(r"Reflectivity",fontsize=20) # Label y-axis
title("Reflectivity",fontsize=20) # Graph title
grid(True) # Show grid
axis([0.0,90,-1,1]) # Plot Range
legend(fontsize=20,loc='lower right') # Show legend and set font size
plt.tick_params(labelsize=20) # Axis scales
tight_layout() # Commands to make the graph fit into a frame.
show() # Show graph.
```

入射角与所得反射率和透射率的关系如图1.6(a)所示。由于折射率均为实数，存在一个角度使得p偏振光的反射率为零（布儒斯特角）。另一方面，对于s偏振光，反射率随入射角的增加而单调增加。

![img](img/6257e3cb567c70d58857dd6a4dda7f8d_26_0.png)

**图 1.6**
(a) 对于s偏振和p偏振光，从100 nm厚的自支撑薄膜反射的反射率 $R$ 随入射角 $\theta_1$ 的变化。薄膜的折射率为1.5。(b) 在500 nm波长下，从自支撑薄膜反射的反射率 $R$ 随厚度的变化。

接下来，使用程序1.5，我们计算当 $\lambda = 500$ nm 的光垂直入射到该薄膜时，反射率对厚度的依赖性。第18行定义的入射角 t1Deg 被设置为常数零，第20-25行定义的 s1-s3 和 c1-c3 是常数。结果如图1.6(b)所示。反射率随着薄膜厚度的增加而增加并达到最大值。之后，反射率随着薄膜厚度的增加而减小并达到零。因此，可以看出反射率随薄膜厚度振荡。

薄膜的反射与透射

15

### 程序 1.5

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi,sin,cos,tan,arcsin,linspace,sqrt,exp
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,legend,grid,axis,tight_layout

n1=1.0   # refractive index of medium 1
n2=1.5   # refractive index of medium 2
n3=1.0   # refractive index of medium 3
ep1=n1**2   # dielectric constant of medium 1
ep2=n2**2   # dielectric constant of medium 2
ep3=n3**2   # dielectric constant of medium 3
WL=500     # Vacuum wavelength WL (nm)
k0=2*pi/WL  # Vacuum wavenumber

d2=linspace(0, 500, 501) # Thickness of medium 2

t1Deg = 0  # Angle of incidence
t1 = t1Deg /180*pi   # Convert the angle of incidence into radians.
s1 = sin(t1)         # sin(t1)
c1 = cos(t1)         # cos(t1)
s2 = n1/n2*s1        # sin(t1)
c2 = sqrt(1-s2**2)   # cos(t2)
s3 = n1/n3*s1        # sin(t1)
c3 = sqrt(1-s3**2)   # cos(t3)

n1z=n1*c1            # n1z=k1z/k0
n2z=n2*c2            # n2z=k1z/k0
n3z=n3*c3            # n2z=k1z/k0

rs12=(n1z-n2z)/(n1z+n2z)  # Reflection coefficient for s-pol rs12
rp12=(ep2*n1z-ep1*n2z)/(ep2*n1z+ep1*n2z)  # Reflection coefficient for p-pol rp12
rs23=(n2z-n3z)/(n2z+n3z)  # Reflection coefficient for s-pol rs23
rp23=(ep3*n2z-ep2*n3z)/(ep3*n2z+ep2*n3z)  # Reflection coefficient for s-pol rp23

rs=(rs12+rs23*exp(2*1j*n2z*k0*d2))/(1+rs23*rs12*exp(2*1j*n2z*k0*d2))
rp=(rp12+rp23*exp(2*1j*n2z*k0*d2))/(1+rp23*rp12*exp(2*1j*n2z*k0*d2))

RsAbs=abs(rs)**2  # Reflectivity for s-pol
RpAbs=abs(rp)**2  # Reflectivity for s-pol

plot(d2,RpAbs, label="$R_p$",linewidth = 3.0, color='black')# Plot Rp
xlabel(r"$d_2$ (nm)",fontsize=20)   # Label x-axis
ylabel("Reflectivity",fontsize=20)   # Label y-axis
title("Reflectivity",fontsize=20)    # Graph title
grid(True)                           # Show grid
axis([0.0,500,0,0.2])                # Plot Range
plt.tick_params(labelsize=20)        # Axis scales
tight_layout()  # Commands to make the graph fit into a frame.
show()          # Show graph.
```

### 1.4 传输矩阵

传输矩阵法 [4] 是计算多层膜光学响应的一种简单方法。这里，我们考虑如图1.7所示的具有 $f$ 层的各向同性介质薄膜结构。设 $n_1$、$n_2$、$\cdots$ $n_f$ 为各层介质的折射率，并求出该多层膜的反射系数 $r_{1f}$、透射系数 $t_{1f}$ 以及反射率 $R_{1f}$ 和透射率 $T_{1f}$。偏振用上标 $R_{1f}^P$ 表示，如果两种偏振的表达式相同，则省略偏振符号。第一层和第 $f$ 层的厚度不考虑，但考虑第二层到第 $(f-1)$ 层的厚度，分别为 $d_2$、$d_3$、$\cdots d_{f-1}$。

该多层结构的透射和反射系数可以使用传输矩阵 $\boldsymbol{G}$ 获得，其计算如下：

$$\boldsymbol{G} = \boldsymbol{M}_{f(f-1)}\boldsymbol{\Phi}_{f-1} \cdots \boldsymbol{M}_{32}\boldsymbol{\Phi}_{2}\boldsymbol{M}_{21}. \qquad (1.26)$$

这里，$\boldsymbol{M}_{ij}$ 是表示 $i$ 层和 $j$ 层之间边界条件的矩阵，$\boldsymbol{\Phi}_{i}$ 是表示光在 $i$ 层中传播时相位变化的矩阵。虽然 $\boldsymbol{M}_{ij}$ 随偏振而变化，但 $\boldsymbol{\Phi}_{i}$ 与偏振无关。

![img](img/6257e3cb567c70d58857dd6a4dda7f8d_28_0.png)

**图 1.7**
传输矩阵法的几何结构。

## 传输矩阵

$$M_{ij} = \frac{1}{2n_i n_j k_{iz}} \begin{pmatrix} n_i^2 k_{jz} + n_j^2 k_{iz} & n_i^2 k_{jz} - n_j^2 k_{iz} \\ n_i^2 k_{jz} - n_j^2 k_{iz} & n_i^2 k_{jz} + n_j^2 k_{iz} \end{pmatrix} \quad (\text{p-偏振})$$

$$M_{ij} = \frac{1}{2k_{iz}} \begin{pmatrix} k_{iz} + k_{jz} & k_{iz} - k_{jz} \\ k_{iz} - k_{jz} & k_{iz} + k_{jz} \end{pmatrix} \quad (\text{s-偏振})$$

$$\Phi_i = \begin{pmatrix} \exp(ik_{iz}d_i) & 0 \\ 0 & \exp(-ik_{iz}d_i) \end{pmatrix} \quad (\text{两种偏振})$$

这里，$k_{iz}$ 是 $z$ 方向的波矢分量。对于真空波长为 $\lambda_0$ 的光，设第1层中的入射角为 $\theta_1$，其他第 $i$ 层中的折射角为 $\theta_i$，则它们描述如下：

$$k_{iz} = \frac{2\pi}{\lambda_0} n_i \cos \theta_i$$

利用 $2\times2$ 矩阵 $G$ 的分量 $G_{ij}$，整个层的反射系数 $r_{1f}$ 和透射系数 $t_{1f}$ 可写为

$$r_{1f} = -\frac{G_{21}}{G_{22}}$$

$$t_{1f} = G_{11} + r_{1f}G_{12} = G_{11} - G_{12}\frac{G_{21}}{G_{22}}.$$

反射率 $R_{1f}$ 和透射率 $T_{1f}$ 由下式给出：

$$R_{1f} = r_{1f}r_{1f}^*$$

$$T_{1f} = \frac{k_{fz}}{k_{1z}}t_{1f}t_{1f}^*,$$

其中 $r_{1f}^*$ 和 $t_{1f}^*$ 分别是 $r_{1f}$ 和 $t_{1f}$ 的复共轭。

程序 1.6 使用传输矩阵法计算薄膜的反射率。第 7、10 和 15 行定义了使用 `matrix` 命令创建 $M_{ij}$ 和 $\Phi_i$ 的函数。第 46 至 52 行准备了一个数组，包含每个角度的反射和透射系数。第 59 至 64 行计算薄膜的反射系数。在第 66 和 67 行，我们将 $M_{ij}$ 和 $\Phi_i$ 相乘以创建传输矩阵 $G$。由此，在第 69–75 行获得总的反射和透射系数，在第 78 和 79 行获得总的反射率和透射率。所得结果与程序 1.5 中获得的结果相同。

## 18 层状结构的反射率和透射率计算

### 程序 1.6

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi,sin,cos,tan,arcsin,exp,linspace,arange,sqrt,zeros,array,matrix,asmatrix
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,legend,grid, axis

def mMATs(n1z,n2z):
    return (1/(2*n1z))*matrix([[n1z+n2z,n1z-n2z],[n1z-n2z,n1z+n2z]])
                                # s-偏振的 Mij 矩阵定义
def mMATp(n1z,n2z,n1,n2):
    return (1/(2*n1*n2*n1z))*matrix([[n1**2*n2z+n2**2*n1z,n1**2*n2z-n2**2*n1z],
                    [n1**2*n2z-n2**2*n1z,n1**2*n2z+n2**2*n1z]])
                                # p-偏振的 Mij 矩阵定义
def matFAI(n1z,d1,k0):
    return matrix([[exp(1j*n1z*k0*d1), 0],[0,exp(-1j*n1z*k0*d1)]])
                                # Phi 矩阵定义

n1=1.0            # 介质1的折射率
n2=1.5            # 介质2的折射率
n3=1.0            # 介质3的折射率
ep1=n1**2         # 介质1的介电常数
ep2=n2**2         # 介质2的介电常数
ep3=n3**2         # 介质3的介电常数
d2=100            # 介质2的厚度 d2 (nm)
WL=500            # 真空波长 WL (nm)
k0=2*pi/WL        # 真空波数

t1start=0         # 起始角度
t1end=89          # 结束角度
t1points=90       # 绘图点数

t1Deg = linspace(t1start,t1end,t1points)  # 生成入射角 t1 的数组 (度)
t1 = t1Deg /180*pi   # 将入射角转换为弧度
s1 = sin(t1)         # sin(t1)
c1 = cos(t1)         # cos(t1)
s2 = n1/n2*s1        # sin(t2)
c2 = sqrt(1-s2**2)   # cos(t2)
s3 = n1/n3*s1        # sin(t3)
c3 = sqrt(1-s3**2)   # cos(t3)

n1z=n1*c1            # n1z=k1z/k0
n2z=n2*c2            # n2z=k2z/k0
n3z=n3*c3            # n3z=k3z/k0

mMats21=zeros((t1points,2,2),dtype=complex)    # s-偏振的 M21 矩阵初始化
mMats32=zeros((t1points,2,2),dtype=complex)    # s-偏振的 M32 矩阵初始化
mMatp21=zeros((t1points,2,2),dtype=complex)    # p-偏振的 M21 矩阵初始化
mMatp32=zeros((t1points,2,2),dtype=complex)    # p-偏振的 M32 矩阵初始化
matFAI2=zeros((t1points,2,2),dtype=complex)    # Phi2 矩阵初始化
matTs=zeros((t1points,2,2),dtype=complex)      # s-偏振的传输矩阵初始化
matTp=zeros((t1points,2,2),dtype=complex)      # p-偏振的传输矩阵初始化
rs=zeros((t1points),dtype=complex)             # rs 初始化
ts=zeros((t1points),dtype=complex)             # ts 初始化
rp=zeros((t1points),dtype=complex)             # rp 初始化
tp=zeros((t1points),dtype=complex)             # tp 初始化

for i in range(t1points):
    mMats21[i]=mMATs(n2z[i],n1z[i])     # 生成 M21
    mMats32[i]=mMATs(n3z[i],n2z[i])     # 生成 M32
    mMatp21[i]=mMATp(n2z[i],n1z[i],n2,n1)     # 生成 M21
    mMatp32[i]=mMATp(n3z[i],n2z[i],n3,n2)     # 生成 M32

    matFAI2[i]=matFAI(n2z[i],d2,k0)     # 生成 Phi2

    matTs[i]=mMats32[i]@matFAI2[i]@mMats21[i]  # 生成 s-偏振的传输矩阵
    matTp[i]=mMatp32[i]@matFAI2[i]@mMatp21[i] # 生成 p-偏振的传输矩阵

    rs[i]=-matTs[i,1,0]/matTs[i,1,1]
                # s-偏振的反射系数
    ts[i]=matTs[i,0,0]-matTs[i,0,1]*matTs[i,1,0]/matTs[i,1,1]
                # s-偏振的透射系数
    rp[i]=-matTp[i,1,0]/matTp[i,1,1]
                # p-偏振的反射系数
    tp[i]=matTp[i,0,0]-matTp[i,0,1]*matTp[i,1,0]/matTp[i,1,1]
                # p-偏振的透射系数

RsAbs=abs(rs)**2       # s-偏振的反射率
RpAbs=abs(rp)**2       # p-偏振的反射率

plot(t1Deg,RpAbs, label="Rp")       # 绘制 Rp
plot(t1Deg,RsAbs, label="Rs")       # 绘制 Rs
xlabel(r"$\theta_1$ (deg.)",fontsize=20)   # x轴标签
ylabel(r"$r, t$",fontsize=20)              # y轴标签
title("Reflectivity",fontsize=20)          # 图标题
grid(True)                                 # 显示网格
legend(fontsize=16)                # 显示图例并设置字体大小
plt.tick_params(labelsize=20)              # 轴刻度
tight_layout()  # 使图形适应框架的命令
show()          # 显示图形
```

在 Python 2 中，我们不能在第 66 和 67 行使用“@”来创建传播矩阵 $G$ 的 $M_{ij}$ 和 $\Phi_i$ 的乘法。这部分必须使用嵌套的 `dot` 命令编写，如程序 1.7 所示。

### 程序 1.7

```python
tmatrixs = mMATs(n3z,n2z).dot(matFAI(n2z,d2,k0)).dot(mMATs(n2z,n1z))
tmatrixp = mMATp(n3z,n2z,n3,n2).dot(matFAI(n2z,d2,k0)).dot(mMATp(n2z,n1z,n2,n1))
```

最后，作为一个应用示例，我们使用全内反射衰减法计算表面等离子体共振谱。表面等离子体共振是在特定条件下，薄金属膜中的自由电子波与表面光相互作用的现象。共振表现为光吸收或表面附近电场强度的增强。例如，当测量通过棱镜入射的 p-偏振光的反射率时，如图 1.8(a) 所示，反射率在共振入射角处降至最小值。这个角度称为共振角。当介电层吸附在金属表面或环境介质的折射率发生变化时，共振角会改变，因此它被用作折射率或蛋白质和 DNA 等生物物质的光学传感器。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_32_0.png)

使用附录中的程序 8.1 计算的结果如图 1.8(b) 所示。由于假设水（折射率 1.33）作为环境介质，我们使用了高折射率玻璃（折射率1.86）作为棱镜。金被用作金属薄膜，厚度为47 nm。入射角 t1DegOut 到直角棱镜被定义为一个数组。当光入射到棱镜时，由斜面折射引起的内角 $\theta_1$（程序中的 s1）是不同的。在空气中，入射到折射率为 $n_1$ 的直角棱镜的入射角 $\theta_{\text{ext}}$（外部角）与棱镜内部的入射角 $\theta_1$ 之间存在关系 $\theta_1 = 45^\circ + \sin(\theta_{\text{ext}} - 45^\circ)/n_1$。结果表明，共振角偏移了 $2.1^\circ$，这源于金膜表面一层10 nm厚、折射率为1.5的薄膜。由于角度测量的精度为1/1000~1/100$^\circ$，因此可以测量对应于0.1 Å或更小薄膜厚度的微量物质的吸附和解吸。

### 1.5 各向异性介质的传输矩阵法

#### 1.5.1 本征传播模式与边界条件

光学各向异性介质是一种折射率随偏振方向而变化的介质。大多数光学晶体、液晶和拉伸聚合物薄膜都是各向异性的。双轴介质有三个不同的折射率，单轴介质有两个不同的折射率。这里，我们考虑一个单轴介质，其光轴与层表面的法线方向重合，如图1.9所示。在这种情况下，存在一个非常光主折射率 $n_{\text{e}}$，即沿光轴方向偏振光的折射率，以及一个寻常光折射率 $n_{\text{o}}$，即偏振光$^5$的折射率。在单轴介质中传播的光分为寻常光和非常光，它们的偏振方向相差 $90^\circ$。寻常光和非常光的折射率分别为 $n_{\text{o}}$ 和 $n_{\text{e}}(\theta_{2\text{e}})$，其中光的方向与光轴之间的夹角为 $\theta$。非常光折射率的值介于非常光主折射率和寻常光折射率之间。例外情况是当光沿光轴传播时，此时只存在寻常光，并且寻常折射率适用于所有偏振方向。

我们引入计算各向异性介质多层膜中反射和透射的方法。光学配置如图1.9所示。$z$轴定义为垂直于表面，光传播方向为正方向。光以入射角 $\theta_1$ 从各向同性介质1入射，穿过各向异性介质2的薄膜（膜厚 $d_2$），并以折射角 $\theta_3$ 透射到各向同性介质3。设介质1和介质3的折射率分别为 $n_1$ 和 $n_3$，$\eta_i = k_{iz}/k_0$（$i = 1$ 或 3），其中 $k_{iz}$ 是介质 $i$ 中波矢的 $z$ 分量。我们还有介质2的非常光主折射率 $n_e$ 和寻常光折射率 $n_o$。设 $\theta_{2e}$ 和 $\theta_{2o}$ 为相应的折射角。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_34_0.png)

**图 1.9** 各向异性薄膜的反射和透射。

找出光在介质2中传播的波矢 $\boldsymbol{k}_2$ 与本征偏振之间的关系。光的本征方程用介质2的光电场 $\boldsymbol{E}_2$ 和真空中的波数 $k_0$ 表示为

$$\left(k_2^2 - \boldsymbol{k}_2\boldsymbol{k}_2 - k_0^2\hat{\epsilon}\right)\boldsymbol{E}_2 = 0. \tag{1.35}$$

$\hat{\epsilon}$ 是介质2的介电常数张量。对于非常光折射率 $n_e$ 和寻常光折射率 $n_o$，它是

$$\hat{\epsilon} = \begin{pmatrix} n_o^2 & 0 & 0 \\ 0 & n_o^2 & 0 \\ 0 & 0 & n_e^2 \end{pmatrix}. \tag{1.36}$$

$\boldsymbol{E}_2 = (E_{2x}, E_{2y}, E_{2z})$ 计算如下：

$$\begin{pmatrix} \eta_2^2 - n_o^2 & 0 & -\kappa\eta_2 \\ 0 & \kappa^2 + \eta_2^2 - n_o^2 & 0 \\ -\kappa\eta_2 & 0 & \kappa^2 - n_e^2 \end{pmatrix} \begin{pmatrix} E_{2x} \\ E_{2y} \\ E_{2z} \end{pmatrix} = 0 \tag{1.37}$$

这里，$\kappa$ 对应于波矢的 $x$ 方向分量 $k_x$，定义为 $\kappa = k_x/k_0$，并且在每一层中都相等。此外，$\eta_2$ 是介质2中波矢 $z$ 分量 $k_{2z}$ 对应的量，定义为 $\eta_2 = k_{2z}/k_0$。为了使这个表达式有意义，行列式必须等于零，从而得到以下关系：

$$(\kappa^2 + \eta_2^2 - n_o^2)(n_e^2 n_o^2 - \eta_2^2 n_o^2 - \kappa^2 n_e^2) = 0 \quad (1.38)$$

由于 $\kappa$、$n_o$ 和 $n_e$ 是已知的，$\eta_2$ 是未知的。对应于寻常光的 $\eta_2$ 的绝对值写为 $\eta_{2o}$，对应于非常光的写为 $\eta_{2e}$。每个都有多个解，正负号对应于光的传播方向——正号表示光向前传播（沿 $z$ 轴正方向），负号表示光向后传播。它们如下：

$$\eta_2 = \pm \eta_{2o}, \text{ 其中 } \eta_{2o} = \sqrt{n_o^2 - \kappa^2} \quad (1.39)$$
$$\eta_2 = \pm \eta_{2e}, \text{ 其中 } \eta_{2e} = \left(\frac{n_o}{n_e}\right)\sqrt{n_e^2 - \kappa^2} \quad (1.40)$$

为了区分四种本征传播模式，我们将它们编号为 $\eta_2^{(1)} = \eta_{2e}$、$\eta_2^{(2)} = -\eta_{2e}$、$\eta_2^{(3)} = \eta_{2o}$ 和 $\eta_2^{(4)} = -\eta_{2o}$。$\eta_2^{(1)}$ 对应于在介质2中向前传播的非常光，$\eta_2^{(2)}$ 对应于向后传播的非常光，$\eta_2^{(3)}$ 对应于向前传播的寻常光，$\eta_2^{(4)}$ 对应于向后传播的寻常光。

对于光轴垂直于表面的单轴介质，p偏振光和s偏振光互不影响，可以独立处理。首先，描述p偏振光中介质1和介质2之间的边界条件，因为电场和磁场的切向分量必须连续，

$$\frac{\eta_1}{n_1} E_1^+ - \frac{\eta_1}{n_1} E_1^- = \cos \theta_2' E_2^+ - \cos \theta_2' E_2^- \quad (1.41)$$
$$n_1 E_1^+ + n_1 E_1^- = \frac{n_{2o}^2}{n_{2e}} \cos \theta_2' E_2^+ + \frac{n_{2o}^2}{n_{2e}} \cos \theta_2' E_2^- . \quad (1.42)$$

这里，$\theta_2'$ 是表面法线与坡印廷矢量之间的夹角。在各向异性介质中，波矢和坡印廷矢量方向不同，这与折射角 $\theta_{2o}$ 和 $\theta_{2e}$ 不同。$\theta_2'$ 的余弦和正弦用 $n_e$ 和 $n_o$ 表示如下：

$$\cos \theta_2' = \frac{n_e \sqrt{n_e^2 - \kappa^2}}{\sqrt{n_e^4 + \kappa^2(n_o^2 - n_e^2)}} = \frac{n_e^2 \eta_{2e}}{n_o \sqrt{n_e^4 + \kappa^2(n_o^2 - n_e^2)}} \quad (1.43)$$
$$\sin \theta_2' = \frac{n_o \kappa}{\sqrt{n_e^4 + \kappa^2(n_o^2 - n_e^2)}} \quad (1.44)$$

介质2和介质3之间的边界条件是

$$\cos \theta_2' \phi_{2e}^+ E_2^+ - \cos \theta_2' \phi_{2e}^- E_2^- = \frac{\eta_3}{n_3} E_3^+ \quad (1.45)$$
$$\frac{n_{2o}^2}{n_{2e}} \cos \theta_2' \phi_{2e}^+ E_2^+ + \frac{n_{2o}^2}{n_{2e}} \cos \theta_2' \phi_{2e}^- E_2^- = n_3 E_3^+ . \quad (1.46)$$

此处，$\phi_2$ 是传播过程中的相位差，且 $\phi_{2e}^{\pm} = \exp(\pm i \eta_{2e} d_2)$。尽管存在五个未知数，但这些方程可以求解，因为 $E_1^-$ 与 $E_1^+$ 的比值是反射系数 $r = E_1^- / E_1^+$，而 $E_3^+$ 与 $E_1^+$ 的比值是透射系数 $t = E_3^+ / E_1^+$。

接下来，我们描述 s 偏振光在介质 1 和介质 2 之间的边界条件。

$$E_1^+ + E_1^- = E_2^+ + E_2^- \quad (1.47)$$
$$\eta_1 E_1^+ - \eta_1 E_1^- = \eta_{2o} E_2^+ - \eta_{2o} E_2^- \quad (1.48)$$

介质 2 和介质 3 之间的边界条件如下：

$$\phi_{2o}^+ E_2^+ + \phi_{2o}^- E_2^- = E_3^+ \quad (1.49)$$
$$\eta_{2o} \phi_{2o}^+ E_2^+ - \eta_{2o} \phi_{2o}^- E_2^- = \eta_3 E_3^+ \quad (1.50)$$

此处，$\phi_{2o}^{\pm} = \exp(\pm i \eta_{2o} d_2)$。s 偏振光的透射系数和透射率可以从这些方程中获得。

#### 1.5.2 各向异性介质的传输矩阵法

通过边界条件求解一系列方程，其物理意义易于理解，但对于处理多层结构的计算并不实用。当光轴不垂直于表面或不在入射面内时，计算会变得复杂。这里，我们介绍一种使用传输矩阵的计算方法来解决这些问题，该方法由 Bethune [5] 提出。

首先，获得与每个特征向量对应的偏振单位矢量 $\boldsymbol{u}$。对于光轴沿表面法线方向的单轴介质，$\boldsymbol{u}$ 可以很容易地获得，如下所示，但在其他情况下，需要进行一些计算。对于非常光，根据三个条件：电场矢量在 $xz$ 平面内、与波矢正交且为单位矢量，我们有

$$\boldsymbol{u}^{(1)} = \begin{pmatrix} -\cos \theta' \\ 0 \\ \sin \theta' \end{pmatrix} \quad \boldsymbol{u}^{(2)} = \begin{pmatrix} \cos \theta' \\ 0 \\ \sin \theta' \end{pmatrix}. \quad (1.51)$$

此处，$\theta'$ 是坡印廷矢量与 $z$ 轴之间的夹角。寻常光的偏振方向为

$$\boldsymbol{u}^{(3)} = \boldsymbol{u}^{(4)} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}. \quad (1.52)$$

边界条件是电场和磁场的切向分量连续。如第 1.4 节所示，对于介质 $i$ 中的 p 偏振和 s 偏振光，将前向和后向传播光的电场进行汇总，并定义一个矢量 $\boldsymbol{E}_i$。偏振态和光传播方向分别表示为上标。

$$\boldsymbol{E}_i = \begin{pmatrix} E_i^{\mathrm{p}+} \\ E_i^{\mathrm{p}-} \\ E_i^{\mathrm{s}+} \\ E_i^{\mathrm{s}-} \end{pmatrix} \qquad (1.53)$$

另一方面，为了纳入边界处的连续性条件，只需考虑电场和磁场分量的以下四个分量，称为 Berreman 矢量 $\psi$。

$$\psi_i = \begin{pmatrix} E_x \\ B_y \\ E_y \\ -B_x \end{pmatrix} \qquad (1.54)$$

$\psi_i$ 与 $\boldsymbol{E}_i$ 之间的关系写为

$$\psi_i = \boldsymbol{\Pi}_i \boldsymbol{E}_i. \qquad (1.55)$$

此处，$\boldsymbol{\Pi}_i$ 可以使用公式 (1.5) 中介质 2 的 $\eta$ 和 $u$ 写为：

$$\boldsymbol{\Pi}_i = \begin{pmatrix} u_x^{(1)} & u_x^{(2)} & u_x^{(3)} & u_x^{(4)} \\ \eta^{(1)}u_x^{(1)} - \kappa u_z^{(1)} & \eta^{(2)}u_x^{(2)} - \kappa u_z^{(2)} & \eta^{(3)}u_x^{(3)} - \kappa u_z^{(3)} & \eta^{(4)}u_x^{(4)} - \kappa u_z^{(4)} \\ u_y^{(1)} & u_y^{(2)} & u_y^{(3)} & u_y^{(4)} \\ \eta^{(1)}u_y^{(1)} & \eta^{(2)}u_y^{(2)} & \eta^{(3)}u_y^{(3)} & \eta^{(4)}u_y^{(4)} \end{pmatrix} \qquad (1.56)$$

如果介质 2 是单轴的且光轴沿表面法线方向，

$$\boldsymbol{\Pi}_2 = \begin{pmatrix} \cos \theta_2' & -\cos \theta_2' & 0 & 0 \\ \frac{n_{2\mathrm{o}}^2}{n_{2\mathrm{e}}} \cos \theta_2' & \frac{n_{2\mathrm{o}}^2}{n_{2\mathrm{e}}} \cos \theta_2' & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & \eta_{2\mathrm{o}} & -\eta_{2\mathrm{o}} \end{pmatrix}. \qquad (1.57)$$

它由两个独立的 $2\times 2$ 矩阵组成，表明 p 偏振和 s 偏振光可以独立处理，尽管通常会出现对角分量，使得 p 偏振和 s 偏振光发生相互作用。换句话说，当 p 偏振光入射时，反射或透射光会包含 s 偏振分量。

介质 1 和介质 3 是各向同性介质，则 $\boldsymbol{\Pi}_i$（$i = 1$ 或 3）写为：

$$\boldsymbol{\Pi}_i = \begin{pmatrix} \frac{\eta_i}{n_i} & -\frac{\eta_i}{n_i} & 0 & 0 \\ n_i & n_i & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & \eta_i & -\eta_i \end{pmatrix} \qquad (1.58)$$

现在，令 $\psi_i$ 为介质 $i$ 中的 Berreman 矢量，

$$\mathbf{\Pi}_2 \psi_2 = \mathbf{\Pi}_1 \psi_1 \quad (1.59)$$
$$\mathbf{\Pi}_3 \psi_3 = \mathbf{\Pi}_2 \mathbf{\Phi}_2 \psi_2. \quad (1.60)$$

$\mathbf{\Phi}_2$ 给出了光通过介质 2 传播时的相位差，表示如下：

$$\mathbf{\Phi}_2 = \begin{pmatrix} \phi_{2e}^+ & 0 & 0 & 0 \\ 0 & \phi_{2e}^- & 0 & 0 \\ 0 & 0 & \phi_{2o}^+ & 0 \\ 0 & 0 & 0 & \phi_{2o}^- \end{pmatrix} \quad (1.61)$$

此处，$\phi_{2e}^\pm = \exp(\pm i \eta_{2e} d_2)$ 且 $\phi_{2o}^\pm = \exp(\pm i \eta_{2o} d_2)$。
由公式 (1.59) 和 (1.60)，我们有

$$\mathbf{\Pi}_3 \psi_3 = (\mathbf{\Pi}_3^{-1} \mathbf{\Pi}_2) \mathbf{\Phi}_2 (\mathbf{\Pi}_2^{-1} \mathbf{\Pi}_1) \psi_1 = \mathbf{M}_{32} \mathbf{\Phi}_2 \mathbf{M}_{21}, \quad (1.62)$$

其中 $\mathbf{M}_{ji} = \mathbf{\Pi}_j^{-1} \mathbf{\Pi}_i$。尽管在各向同性介质中或当表面法线与光轴重合的单轴介质中，$\mathbf{\Pi}$ 的逆矩阵不存在，但此处考虑的光学模型允许使用下面所示的有效逆矩阵。

$$\mathbf{\Pi}_2^{-1} = \frac{1}{2} \begin{pmatrix} \frac{1}{\cos \theta_2^r} & \frac{\eta_{2o}}{n_{2o}^2 \cos \theta_2^r} & 0 & 0 \\ -\frac{1}{\cos \theta_2^r} & \frac{\eta_{2e}}{n_{2o}^2 \cos \theta_2^r} & 0 & 0 \\ 0 & 0 & 1 & \frac{1}{\eta_{2o}} \\ 0 & 0 & 1 & -\frac{1}{\eta_{2o}} \end{pmatrix} \quad (1.63)$$

$$\mathbf{\Pi}_i^{-1} = \frac{1}{2} \begin{pmatrix} \frac{n_i}{\eta_i} & \frac{1}{n_i} & 0 & 0 \\ -\frac{n_i}{\eta_i} & \frac{1}{n_i} & 0 & 0 \\ 0 & 0 & 1 & \frac{1}{\eta_i} \\ 0 & 0 & 1 & -\frac{1}{\eta_i} \end{pmatrix} \quad (i = 1 \text{ 或 } 3) \quad (1.64)$$

#### 1.5.3 双曲超材料

这里，我们以双曲超材料（HMMs）为例，计算有效各向异性介质的反射率和透射率。如图 1.10(a) 所示，由比光波长更薄的薄膜组成的多层结构是一种有效各向异性介质，其在表面法线方向和平面内方向具有不同的特征波矢。特别是，当使用金属和电介质的交替层时，等波矢面变为 HMM，即双曲面，并且表面法线方向的波矢可以增大，并表现出其他奇特的光学性质 [6]。这可以通过有效介质近似（EMA）来理解，即将多层结构视为有效介质，如图 1.10(b) 所示。考虑 HMM 由两种介质 A 和 B 组成的情况。设它们的介电常数分别为 $\epsilon_A$ 和 $\epsilon_B$。薄膜的厚度相等，分别为 $d_A$ 和 $d_B$。有效介电常数取决于偏振方向，可以写为以下形式，其中 $z$ 方向和平面内方向的介电常数分别为 $\epsilon_z$ 和 $\epsilon_{\parallel}$。

![多层结构(a)和有效介质(b)。](img/6257e3cb567c70d58857dd6a4dda7f8d_39_0.png)

**图 1.10**
多层结构(a)和有效介质(b)。

$$\epsilon_z = \frac{\epsilon_A \epsilon_B}{q\epsilon_B + (1-q)\epsilon_A} \quad (1.65)$$

$$\epsilon_{\parallel} = q\epsilon_A + (1-q)\epsilon_B \quad (1.66)$$

此处，$q$ 是介质 A 的体积分数，且 $q = d_A/(d_A + d_B)$。因此，垂直于表面的 $z$ 方向分量与平面内分量不同，HMM 可以被视为光轴垂直于表面的单轴各向异性介质。

通常，光轴在 $x$、$y$ 和 $z$ 方向的各向异性介质具有对角化的介电常数张量。如果 $x$、$y$ 和 $z$ 方向的分量分别为 $\epsilon_{xx}$、$\epsilon_{yy}$ 和 $\epsilon_{zz}$，我们可以考虑由以下方程表示的介电常数椭球：

$$\frac{x^2}{\epsilon_{xx}} + \frac{y^2}{\epsilon_{yy}} + \frac{z^2}{\epsilon_{zz}} = 1 \quad (1.67)$$

光通过此介质传播的色散关系可以从公式 (1.38) 获得。由于 $\epsilon_{xx} = \epsilon_{yy} = \epsilon_{\parallel}$ 且 $\epsilon_z = \epsilon_{zz}$，并且通过将两边乘以真空中的波矢，对于寻常光，色散关系为

$$\frac{k_x^2}{\epsilon_{\parallel}} + \frac{k_y^2}{\epsilon_{\parallel}} + \frac{k_z^2}{\epsilon_{\parallel}} = \left(\frac{\omega}{c}\right)^2, \quad (1.68)$$

对于非常光，

$$\frac{k_x^2}{\epsilon_z} + \frac{k_y^2}{\epsilon_z} + \frac{k_z^2}{\epsilon_{\parallel}} = \left(\frac{\omega}{c}\right)^2. \quad (1.69)$$

既然普通光的色散关系明确是一个半径为 $\sqrt{\epsilon_{\parallel}}\left(\frac{\omega}{c}\right)$ 的球面，我们现在来处理非常光的色散关系。根据 $\epsilon_{\parallel}$ 和 $\epsilon_{z}$ 的符号，需要考虑三种情况。程序 1.8 计算了当 $\epsilon_{\parallel}$ 和 $\epsilon_{z}$ 的符号为正时，波数矢量分量取值之间的色散关系。如果用极角 $\theta$ 和方位角 $\phi$ 来表示中介变量，方程 (1.68) 就很容易理解了。由此，我们可以写出

$$x = \sqrt{\epsilon_{z}} \sin \theta \cos \phi \quad (1.70)$$
$$y = \sqrt{\epsilon_{z}} \sin \theta \sin \phi \quad (1.71)$$
$$z = \sqrt{\epsilon_{\parallel}} \cos \theta. \quad (1.72)$$

### 程序 1.8

```python
import scipy as sp
from scipy import pi,sin,cos,tan, meshgrid,arrange
import pylab as pylab
import mpl_toolkits.mplot3d.axes3d as pylab3

u=arrange(0,2*pi,0.1)    # Creation of mesh Phi
v=arrange(0,1*pi,0.1)    # Creation of mesh Theta

epz = 4          # Dielectric constant in z-direction
epx = 9          # Dielectric constant in x-direction

uu,vv=meshgrid(u,v)          # Creation of mesh

x=epz*cos(uu)*sin(vv)    # Dielectric constant in x-direction
y=epz*sin(uu)*sin(vv)    # Dielectric constant in y-direction
z=epx*cos(vv)            # Dielectric constant in z-direction

fig=pylab.figure()
ax = pylab3.Axes3D(fig,aspect=1)    # Declaration of the creation
                                    # of 3D diagrams.
ax.plot_wireframe(x,y,z)              # Wireframe plotting.
ax.set_xlabel('X')    # x-direction label
ax.set_ylabel('Y')    # y-direction label
ax.set_zlabel('Z')    # z-direction label

ax.set_xlim3d(-10, 10)    # x-directional plotting range
ax.set_ylim3d(-10, 10)    # y-directional plotting range
ax.set_zlim3d(-10, 10)    # z-directional plotting range

pylab.show( )    # Display graph
```

在绘图和存储到列表 `uu` 和 `vv` 之前，网格是通过第 12 行的网格命令创建的。绘图使用 `plot_wireframe` 命令完成。计算结果是一个旋转椭球体，如图 1.11(a) 所示。

## 各向异性介质的传输矩阵法

**图 1.11**
多层膜的色散关系。(a) ε∥ 和 εz 均为正，(b) ε∥ 为正且 εz 为负，以及 (c) ε∥ 为负且 εz 为正。

另一方面，如果 ε∥ 为正且 εz 为负，色散关系变为双曲面，如图 1.11(b) 所示。用参数表示的方程 (1.68) 为

$$x = \sqrt{\epsilon_z} \sec \theta \cos \phi \quad (1.73)$$
$$y = \sqrt{\epsilon_z} \sec \theta \sin \phi \quad (1.74)$$
$$z = \sqrt{\epsilon_{\parallel}} \tan \theta. \quad (1.75)$$

当 ε∥ 为负且 εz 为正时，它是

$$x = \sqrt{\epsilon_z} \tan \theta \cos \phi \quad (1.76)$$
$$y = \sqrt{\epsilon_z} \tan \theta \sin \phi \quad (1.77)$$
$$z = \sqrt{\epsilon_{\parallel}} \sec \theta. \quad (1.78)$$

程序 1.9 说明了这种关系，其中 `epx` 和 `epz` 都是绝对介电常数值，其正负通过描述参数来选择。色散关系是双曲面这一事实表明，有可能获得大的波数矢量分量。

### 程序 1.9

```python
import scipy as sp
import matplotlib.pyplot as plt
from matplotlib.pyplot import plot,show,grid,axis,figure
from scipy import pi,sin,cos,tan,arcsin,meshgrid,linspace,sqrt
import mpl_toolkits.mplot3d.axes3d as p3d

def sec(x):
    return 1/cos(x)  #  Define function sec

u=linspace(0, 2*pi, 20)  #  Creation of mesh Theta
v=linspace(0, 2*pi, 20)  #  Creation of mesh Phi

epz = 3  #  Dielectric constant in z-direction (negative value)
epx = 5  #  Dielectric constant in x-direction (positive value)

uu,vv=meshgrid(u,v)  #  Create mesh

x=sqrt(epz)*sec(uu)*cos(vv)  #  Dielectric constant in x-
                            #  direction
y=sqrt(epz)*sec(uu)*sin(vv)  #  Dielectric constant in y-
                            #  direction
z=sqrt(epx)*tan(uu)  #  Dielectric constant in z-direction

fig=figure()
ax = p3d.Axes3D(fig,aspect=1)  #  Declaration of the creation of
                                #  3D diagrams.
ax.plot_wireframe(x,y,z)  #  Wireframe plotting.
ax.set_xlabel('X')  #  x-direction label
ax.set_ylabel('Y')  #  y-direction label
ax.set_zlabel('Z')  #  z-direction label

ax.set_xlim3d(-20, 20)  #  x-directional plotting range
ax.set_ylim3d(-20, 20)  #  y-directional plotting range
ax.set_zlim3d(-30, 30)  #  z-directional plotting range

show()  #  Display graph
```

最后，负 $\epsilon_{\parallel}$ 和正 $\epsilon_{z}$ 的计算结果如图 1.11(c) 所示。程序 1.10 显示了 `epx` 和 `epz`，它们是绝对介电常数值。为了方便网格制作，z 轴的正负部分分别绘制，最后显示为一个单一的曲面。这种情况的特点是 $k_{z}$ 中存在一个间隙。

### 程序 1.10

```python
import scipy as sp
import matplotlib.pyplot as plt
from matplotlib.pyplot import plot,show,grid, axis,subplot,figure
from scipy import pi,sin,cos,tan,arcsin,meshgrid,linspace,sqrt
import mpl_toolkits.mplot3d.axes3d as p3d

def sec(x):
    return 1/cos(x)  #  Define function sec

u=linspace(0, 0.4*pi, 20)  #  Creation of mesh Theta
v=linspace(0, 2*pi, 20)  #  Creation of mesh Phi

epz = 3  #  Dielectric constant in z-direction (positive value)
epx = 5  #  Dielectric constant in x-direction (negative value)

uu,vv=meshgrid(u,v)        #  Create mesh

x1=sqrt(epz)*tan(uu)*cos(vv)  #  Dielectric constant in x-
                             #  direction
y1=sqrt(epz)*tan(uu)*sin(vv)  #  Dielectric constant in y-
                             #  direction
z1=sqrt(epx)*sec(uu)  #  Dielectric constant in z-direction

x2=sqrt(epz)*tan(uu)*cos(vv)  #  Dielectric constant in x-
                             #  direction
y2=sqrt(epz)*tan(uu)*sin(vv)  #  Dielectric constant in y-
                             #  direction
z2=-sqrt(epx)*sec(uu)  #  Dielectric constant in z-direction

fig=figure()
ax = p3d.Axes3D(fig,aspect=1)  #  Wireframe Plotting
ax.plot_wireframe(x1,y1,z1)    #  Wireframe Plotting
ax.plot_wireframe(x2,y2,z2)  #  Wireframe Plotting

ax.set_xlabel('X')  #  x-direction label
ax.set_ylabel('Y')  #  y-direction label
ax.set_zlabel('Z')  #  z-direction label

ax.set_xlim3d(-6, 6)    #  x-direction plotting range
ax.set_ylim3d(-6, 6)    #  y-direction plotting range
ax.set_zlim3d(-7, 7)    #  z-direction plotting range

show()  #  Show graph
```

**图 1.12**
银和二氧化钛多层膜 (a) 和 (b)。它们的有效介质 (c)。

对于由八层介质 (TiO2) 和金属 (Ag) 组成、每层厚度为 10 nm 的多层结构，如图 1.12(a) 和 1.12(b) 所示，我们计算了反射率和透射率的波长依赖性。它们与图 1.12(c) 所示的 80 nm 厚有效介质薄膜的反射率和透射率的波长依赖性进行了比较。(a) 和 (b) 之间的结构差异在于顶层是金属 (Ag) 还是介质 (TiO2)。多层结构的计算可以使用第 1.4 节介绍的方法进行。另一方面，由于有效介质是单层但各向异性介质，因此采用了第 1.5 节介绍的计算方法。此外，介质 (TiO2) 的介电常数 εTiO2 和金属 (Ag) 的介电常数 εAg 被假定遵循以下函数 [7]。

$$\epsilon_{\text{TiO2}} = 5.193 + \frac{0.244}{(\lambda/1000)^2 - 0.0803} \quad (1.79)$$

$$\epsilon_{\text{Ag}} = 3.691 - \frac{9.1522}{(1242/\lambda)^2 + i0.021 * (1242/\lambda)} \quad (1.80)$$

**图 1.13**
计算得到的多层膜在正入射下的反射率和透射率；ML1 和 ML2 分别指图 1.12(a) 和 (b) 中的结构；EMA 是图 1.12(c) 所示的有效介质。

使用附录中所示的程序 8.2，图 1.13 显示了入射角为 0° 时的反射率和透射率，图 1.14 显示了入射角为 45° 时的反射率和透射率。ML1 和 ML2 的反射率略有不同，但透射率一致。反射率的差异是由于 Ag 的吸收略有不同，而透射率的一致性可以用透射中的光学互易定理来解释。在短波长侧数值不同，但特性相似。当入射角为 45° 时，在 0° 入射角下波长大于 450 nm 的一侧，EMA 和 ML 模型几乎重合。

## 各向异性介质的传输矩阵法

![](img/6257e3cb567c70d58857dd6a4dda7f8d_45_0.png)

![](img/6257e3cb567c70d58857dd6a4dda7f8d_45_1.png)

![](img/6257e3cb567c70d58857dd6a4dda7f8d_45_2.png)

![](img/6257e3cb567c70d58857dd6a4dda7f8d_45_3.png)

**图 1.14**
在45°入射角下计算的多层膜反射率和透射率。(a) s偏振光的反射光谱，(b) p偏振光的反射光谱，(c) s偏振光的透射光谱，(d) p偏振光的透射光谱。ML1和ML2分别指图1.12(a)和(b)中的结构。EMA是图1.12(c)所示的有效介质。

使用程序1.11绘制的有效介质的有效介电常数$\epsilon_{\parallel}$和$\epsilon_{z}$如图1.15所示。$\epsilon_{\parallel}$的虚部非常小，但其实部在短波长侧为正，在450 nm之后的长波长侧为负。换句话说，该有效介质在短波长下表现为电介质，在长波长下表现为金属。此外，在450 nm处实现了$\epsilon_{\parallel} = 0$，表明折射率的实部接近于零。另一方面，$\epsilon_{z}$实部的符号与$\epsilon_{\parallel}$相反。

## 层状结构反射率和透射率的计算

### 程序 1.11

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi,arange,sqrt,zeros,array
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid,axis

def func_nAg(WLs):
    ep=3.691-9.1522**2/((1240/WLs)**2+1j*0.021*(1240/WLs))
    index=sqrt(ep)
    return index  #  Dielectric function of silver

def func_nTiO2(WLs):
    ep=5.193 + 0.244/((WLs/1000)**2-0.0803)
    index=sqrt(ep)
    return index  #  Dielectric function of TiO2

WLmin = 300  #  Wavelength (shortest)  (nm)
WLmax = 1000  #  Wavelength (longest)  (nm)
WLperiod = 1  #  Wavelength period  (nm)
WLx = arange(WLmin, WLmax+1, WLperiod)  #  Array of wavelengths
NumWLx = int((WLmax-WLmin)/WLperiod)+1  #  Number of wavelengths
k0=2*pi/WLx  #  Wavenumber

nTiO2=zeros((NumWLx),dtype=complex)
                    #  TiO2 refractive index initialization
nAg=zeros((NumWLx),dtype=complex)
                    #  Ag refractive index initialization

for i in range(NumWLx):
    nTiO2[i]=func_nTiO2(WLx[i])
                #  Generation of refractive index of TiO2
    nAg[i]=func_nAg(WLx[i])
                #  Generation of refractive index of Ag

epx=0.5*(nTiO2**2 + nAg**2)
                    #  Dielectric constant by EMA x-direction
epz=2*(nTiO2**2)*(nAg**2)/((nTiO2**2)+(nAg**2))
                    #  Dielectric constant by EMA z-direction

plot(WLx,epx.real, label=r"Re$(\epsilon_{\rm \parallel})$")
                    #  Plot x  (real)
plot(WLx,epx.imag, label=r"Im$(\epsilon_{\rm \parallel})$")
                    #  Plot x  (imaginary)
xlabel(r"Wavelength(nm)",fontsize=20)  #  x-axis labeling
ylabel(r"$ \epsilon_{\rm \parallel}$",fontsize=20)
                    #  y-axis labeling
title("",fontsize=20)  #  Graph title
grid(True)  #  Show grid
axis([300,1000,-30,30])  #  Plot range
legend(fontsize=16)  #  Show legend
plt.tick_params(labelsize=20)  #  Axis scales
show()  #  Show graph

plot(WLx,epz.real, label=r"Re$(\epsilon_{\rm z})$")
                    # Plot z (real)
plot(WLx,epz.imag, label=r"Im$(\epsilon_{\rm z})$")
                    # Plot z (imaginary)
xlabel(r"Wavelength(nm)",fontsize=20) # Label x-axis
ylabel(r"$ \epsilon_{\rm z}$",fontsize=20) # Label y-axis
title("",fontsize=20) # Graph title
grid(True) # Show grid
axis([300,1000,-100,100]) # Plot range
legend(fontsize=16) # Show legend
plt.tick_params(labelsize=18) # Axis scales
show() # Show graph
```

![](img/6257e3cb567c70d58857dd6a4dda7f8d_47_0.png)

**图 1.15**
有效介质的介电常数 (a) $\epsilon_{\parallel}$ 和 (b) $\epsilon_{z}$。图中绘制了实部和虚部。

## 2 球体的电磁分析

当光照射到小物体上时，会发生散射和吸收。对于小球体和小圆柱体，可以使用解析解。本章使用Python描述小球体散射和吸收的计算程序。如果球体远小于光的波长，可以采用长波长近似，计算很简单。否则，需要基于米氏理论进行计算，这比较复杂。本章将处理这两种情况。

### 2.1 理论

#### 2.1.1 长波长近似

当球体的直径与光的波长相比足够小（大约为波长的1/7或更小）时，可以应用长波长近似（准静态近似）。当光的电场可以被视为静态时，处理起来比考虑延迟效应的计算要容易得多。考虑如图2.1(a)所示的纳米球的吸收和散射光谱，其中周围介质的折射率为$n_1$，球体的折射率为$n_2$。半径为$R$的球体的极化率$\alpha$由以下方程给出[8, 9, 10]：

$$\alpha = 4\pi n_1^2 R^3 \frac{n_1^2 - n_2^2}{2n_1^2 + n_2^2}$$

对于金属球体，$n_2$是复数且依赖于波长。在$2n_1^2 + n_2^2$最小的波长处，极化率$\alpha$最大。这种现象被称为局域表面等离子体共振。如果只考虑实部，则发生在$n_2^2 = -2n_1^2$的波长处。另一方面，请注意共振波长仅由球体的折射率$n_2$决定，与球体的半径无关。散射截面$C_{\text{sca}}$、消光截面$C_{\text{ext}}$和吸收截面$C_{\text{abs}}$由下式给出：

$$\begin{aligned} C_{\text{sca}} &= \frac{k^4}{6\pi} |\alpha|^2 \\ C_{\text{abs}} &= k \text{Im}(\alpha) \\ C_{\text{ext}} &= C_{\text{sca}} + C_{\text{abs}}. \end{aligned}$$

这里，$k$是光在周围介质中的波数。散射效率$Q_{\text{sca}}$、消光效率$Q_{\text{ext}}$和吸收效率$Q_{\text{abs}}$通过将截面除以横截面积来获得。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_49_0.png)

**图 2.1** (a) 球体和 (b) 核壳结构。

#### 2.1.2 考虑延迟效应的球体光学响应计算

如果球体较大，则需要进行包含延迟效应的计算。我们定义相对折射率$m$为$m = n_2/n_1$。设$\lambda$和$k_0$分别为光在真空中的波长和波数，$\omega$为角频率。入射光电场矢量$\mathbf{E}_i$使用矢量球谐函数展开为球面波：

$$\mathbf{E}_i = \sum_{n=1}^{\infty} E_n (\mathbf{M}_{o1n}^{(1)} - i\mathbf{N}_{e1n}^{(1)}).$$

这里，$E_n = i^n \frac{2n+1}{n(n+1)} E_0$。此外，磁场$\mathbf{H}_i$为：

$$\mathbf{H}_i = -\frac{k_0}{\omega \mu_0} \sum_{n=1}^{\infty} E_n (\mathbf{M}_{e1n}^{(1)} + i\mathbf{N}_{o1n}^{(1)}).$$

球体内部的电场$\boldsymbol{E}_2$和磁场$\boldsymbol{H}_2$使用系数$c_n$和$d_n$获得：

$$\boldsymbol{E}_2 = \sum_{n=1}^{\infty} E_n(c_n \mathbf{M}_{o1n}^{(1)} - i d_n \mathbf{N}_{e1n}^{(1)})$$
$$\boldsymbol{H}_2 = -\frac{mk_0}{\omega\mu_0} \sum_{n=1}^{\infty} E_n(d_n \mathbf{M}_{e1n}^{(1)} + i c_n \mathbf{N}_{o1n}^{(1)}). \quad (2.5)$$

此外，散射场$\boldsymbol{E}_{\mathrm{s}}$和$\boldsymbol{H}_{\mathrm{s}}$使用系数$a_n$和$b_n$表示如下：

$$\boldsymbol{E}_{\mathrm{s}} = \sum_{n=1}^{\infty} E_n(i a_n \mathbf{N}_{e1n}^{(3)} - i b_n \mathbf{M}_{o1n}^{(3)})$$
$$\boldsymbol{H}_{\mathrm{s}} = \frac{k_0}{\omega\mu_0} \sum_{n=1}^{\infty} E_n(i b_n \mathbf{N}_{o1n}^{(3)} + i a_n \mathbf{M}_{e1n}^{(3)}). \quad (2.6)$$

系数$a_n$、$b_n$、$c_n$和$d_n$来自球体表面的边界条件。它们写为：

$$a_n = \frac{m\psi_n(mx)\psi_n'(x) - \psi_n(x)\psi_n'(mx)}{m\psi_n(mx)\xi_n'(x) - \xi_n(x)\psi_n'(mx)}$$
$$b_n = \frac{\psi_n(mx)\psi_n'(x) - m\psi_n(x)\psi_n'(mx)}{\psi_n(mx)\xi_n'(x) - m\xi_n(x)\psi_n'(mx)}$$
$$c_n = \frac{m\psi_n(x)\xi_n'(x) - m\xi_n(x)\psi_n'(x)}{\psi_n(mx)\xi_n'(x) - m\xi_n(x)\psi_n'(mx)}$$
$$d_n = \frac{m\psi_n(x)\xi_n'(x) - m\xi_n(x)\psi_n'(x)}{m\psi_n(mx)\xi_n'(x) - \xi_n(x)\psi_n'(mx)} \quad (2.7)$$

$'$表示对括号内变量的导数。$x$被称为尺寸参数，$x = k_0R$。$\psi_n(\rho)$和$\xi_n(\rho)$是Riccati-Bessel函数。它们使用球贝塞尔函数$j_n(\rho)$和球汉克尔函数$h_n(\rho)$来获得。

$$\psi_n(\rho) = \rho j_n(\rho)$$
$$\xi_n(\rho) = \rho h_n(\rho) \quad (2.8)$$

由于我们设定时间依赖性为$e^{-i\omega t}$，因此使用第一类球汉克尔函数。散射截面$C_{\mathrm{sca}}$和消光截面$C_{\mathrm{ext}}$表示为：

$$C_{\mathrm{sca}} = \frac{2\pi}{k_0^2} \sum_{n=1}^{\infty} (2n+1)(|a_n|^2 + |b_n|^2)$$
$$C_{\mathrm{ext}} = \frac{2\pi}{k_0^2} \sum_{n=1}^{\infty} (2n+1)\mathrm{Re}(a_n + b_n). \quad (2.9)$$

#### 2.1.3 核壳结构（长波近似）

考虑一个核壳结构，其核心折射率为 $n_3$，外壳折射率为 $n_2$，并被折射率为 $n_1$ 的环境介质所包围，如图 2.1(b) 所示。首先，我们考虑核壳结构尺寸远小于波长，从而可以应用长波近似的情况。

计算中使用了球坐标系 $(\rho, \theta, \phi)$。为简化计算，$\rho$ 以核心半径 $R_3$ 进行归一化。因此，$r = 1$ 对应核心表面，而外壳表面为 $r = R_2/R_3 = s$。当施加 $z$ 方向的单位电场时，介质 $i$ 中产生的电势为 $\psi_i$，使用勒让德函数 $P_j(t)$ 表示。

$$\psi_1 = rt + \sum_{j=1}^{\infty} B_{1j} r^{-(j+1)} P_j(t)$$
$$\psi_2 = \sum_{j=1}^{\infty} \left( A_{2j} r^j P_j(t) + B_{2j} r^{-(j+1)} P_j(t) \right)$$
$$\psi_3 = \sum_{j=1}^{\infty} A_{3j} r^j P_j(t) \quad (2.10)$$

其中 $t = \cos \theta$。同时，$A_{ij}$ 和 $B_{ij}$ 是介质 $i$ 中 $j$ 阶的系数。在核心与外壳之间的界面 $r = 1$ 处以及外壳与周围介质之间的界面 $r = s$ 处的边界条件导出了以下四个方程$^1$：

$$A_{31} - A_{21} - B_{21} = 0$$
$$\epsilon_3 A_{31} - \epsilon_2 A_{21} + 2\epsilon_2 B_{21} = 0$$
$$s^3 A_{21} + B_{21} - B_{11} - s^3 = 0$$
$$\epsilon_2 s^3 A_{21} - 2\epsilon_2 B_{21} + 2\epsilon_1 B_{11} = \epsilon_1 s^3, \quad (2.11)$$

其中介质 $i$ 中的介电常数 $\epsilon_i$ 为 $\epsilon_i = n_i^2$。求解该方程组得到以下结果 [11]。

$$A_{21} = \frac{s^3}{\Delta} (3\epsilon_1(2\epsilon_2 + \epsilon_3))$$
$$B_{21} = \frac{s^3}{\Delta} (3\epsilon_1(\epsilon_2 - \epsilon_3))$$
$$A_{31} = \frac{s^3}{\Delta} (9\epsilon_1\epsilon_2)$$
$$B_{11} = \frac{s^3}{\Delta} (\epsilon_2(\epsilon_1(1 + 2s^3) - \epsilon_3(2 + s^3)) + (2\epsilon_2^2 - \epsilon_1\epsilon_3)(1 - s^3)). \quad (2.12)$$

> $^1$电势在边界处连续，且电势的导数乘以介电常数也是连续的。

此处，

$$\Delta = \epsilon_2(2\epsilon_1(1 + 2s^3) + \epsilon_3(2 + s^3)) - 2(\epsilon_2^2 + \epsilon_1\epsilon_3)(1 - s^3) \quad (2.13)$$

极化率 $\alpha$ 由以下方程获得：

$$\alpha = -4\pi\epsilon_1 R_2^3 B_{11} \quad (2.14)$$

散射截面 $C_{\text{sca}}$、吸收截面 $C_{\text{abs}}$ 和消光截面 $C_{\text{ext}}$ 可以使用公式 (2.2) 获得。

#### 2.1.4 核壳结构（考虑延迟效应）

接下来，对于较大的核壳球体，必须考虑延迟效应 [8]。其处理方式类似于第 2.1.2 节中描述的米氏散射情况。考虑一个核壳结构，其核心半径为 $R_3$、折射率为 $n_3$，外壳半径为 $R_2$、折射率为 $n_2$，并被折射率为 $n_1$ 的环境介质所包围，如图 2.1(b) 所示。核心和外壳的相对折射率分别为 $m_3 = n_3/n_1$ 和 $m_2 = n_2/n_1$，并定义了两个尺寸参数 $x = k_0 R_3$ 和 $y = k_0 R_2$。

令 $\boldsymbol{E}_3$ 和 $\boldsymbol{H}_3$ 表示球体内部的电场和磁场，$\boldsymbol{E}_2$ 和 $\boldsymbol{H}_2$ 表示外壳中的电场和磁场，$\boldsymbol{E}_\text{i}$ 和 $\boldsymbol{H}_\text{i}$ 表示入射场的电场和磁场，$\boldsymbol{E}_\text{s}$ 和 $\boldsymbol{H}_\text{s}$ 表示散射场的电场和磁场。入射场和散射场为

$$\boldsymbol{E}_\text{i} = \sum_{n=1}^{\infty} E_n (\mathbf{M}_{\text{o}1n}^{(1)} - i\mathbf{N}_{\text{e}1n}^{(1)})$$
$$\boldsymbol{H}_\text{i} = -\frac{k_0}{\omega\mu_0} \sum_{n=1}^{\infty} E_n (\mathbf{M}_{\text{e}1n}^{(1)} + i\mathbf{N}_{\text{o}1n}^{(1)})$$
$$\boldsymbol{E}_\text{s} = \sum_{n=1}^{\infty} E_n (ia_n\mathbf{N}_{\text{e}1n}^{(3)} - ib_n\mathbf{M}_{\text{o}1n}^{(3)})$$
$$\boldsymbol{H}_\text{s} = \frac{k_0}{\omega\mu_0} \sum_{n=1}^{\infty} E_n (ib_n\mathbf{N}_{\text{o}1n}^{(3)} + ia_n\mathbf{M}_{\text{e}1n}^{(3)}). \quad (2.15)$$

核心（介质 3）中的电场和磁场描述如下：

$$\boldsymbol{E}_3 = \sum_{n=1}^{\infty} E_n (c_n\mathbf{M}_{\text{o}1n}^{(1)} - id_n\mathbf{N}_{\text{e}1n}^{(1)})$$
$$\boldsymbol{H}_3 = -\frac{m_3 k_0}{\omega\mu_0} \sum_{n=1}^{\infty} E_n (d_n\mathbf{M}_{\text{e}1n}^{(1)} + ic_n\mathbf{N}_{\text{o}1n}^{(1)}) \quad (2.16)$$

另一方面，在外壳中，由于它是向球体内部传播的波和向外部传播的波的叠加，因此写为

$$\boldsymbol{E}_2 = \sum_{n=1}^{\infty} E_n (f_n \mathbf{M}_{\text{o}1n}^{(1)} - ig_n \mathbf{N}_{\text{e}1n}^{(1)} + v_n \mathbf{M}_{\text{o}1n}^{(3)} - iw_n \mathbf{N}_{\text{e}1n}^{(3)})$$

$$\boldsymbol{H}_2 = -\frac{m_2 k_0}{\omega \mu_0} \sum_{n=1}^{\infty} E_n (g_n \mathbf{M}_{\text{e}1n}^{(1)} + if_n \mathbf{N}_{\text{o}1n}^{(1)} + w_n \mathbf{M}_{\text{e}1n}^{(3)} + iv_n \mathbf{N}_{\text{o}1n}^{(3)}). \quad (2.17)$$

利用 $\rho = R_2$ 和 $\rho = R_3$ 处的边界条件求解这些方程，得到

$$a_n = \frac{\psi_n(y)(\psi'_n(m_2 y) - A_n \chi'_n(m_2 y)) - m_2 \psi'_n(y)(\psi_n(m_2 y) - A_n \chi_n(m_2 y))}{\xi_n(y)(\psi'_n(m_2 y) - A_n \chi'_n(m_2 y)) - m_2 \xi'_n(y)(\psi_n(m_2 y) - A_n \chi_n(m_2 y))}$$

$$b_n = \frac{m_2 \psi_n(y)(\psi'_n(m_2 y) - B_n \chi'_n(m_2 y)) - \psi'_n(y)(\psi_n(m_2 y) - B_n \chi_n(m_2 y))}{m_2 \xi_n(y)(\psi'_n(m_2 y) - B_n \chi'_n(m_2 y)) - \xi'_n(y)(\psi_n(m_2 y) - B_n \chi_n(m_2 y))} \quad (2.18)$$

其中 $A_n$ 和 $B_n$ 为

$$A_n = \frac{m_2 \psi_n(m_2 x) \psi'_n(m_3 x) - m_1 \psi'_n(m_2 x) \psi(m_3 x)}{m_2 \chi_n(m_2 x) \psi'_n(m_3 x) - m_1 \chi'_n(m_2 x) \psi(m_3 x)}$$

$$B_n = \frac{m_2 \psi_n(m_2 x) \psi'_n(m_2 x) - m_1 \psi_n(m_2 x) \psi'_n(m_3 x)}{m_2 \chi_n(m_2 x) \psi(m_3 x) - m_1 \psi'_n(m_3 x) \chi(m_2 x)}. \quad (2.19)$$

此处，Riccati 贝塞尔函数 $\chi(\rho)$ 使用第二类球贝塞尔函数 $y_n(\rho)$ 定义为 $\chi(\rho) = -\rho y_n(\rho)$。

### 2.2 编程

#### 2.2.1 长波近似

此处，我们计算散射、吸收和消光光谱。计算了尺寸远小于波长的金属球的散射截面 ($C_{\text{sca}}$)、吸收截面 ($C_{\text{abs}}$) 和消光截面 ($C_{\text{ext}}$)。需要金属（金和银）在不同波长下的折射率数据。金属的折射率依赖于波长，在论文中以离散形式给出 [12]。因此，使用插值来获得连续光谱。尽管有各种其他类型的插值（如样条插值）可用，但这里使用了最简单的线性插值 `interpolate.interp1d`。这些被制作成模块 `RI.py`，并放置在同一目录（文件夹）中。通过导入此模块（程序 2.1），可以在程序中使用折射率和介电常数。

### 程序 2.1

```python
from scipy import array, interpolate, arrange, zeros

RIAu = array([
    [292.4, 1.49, 1.878], [300.9, 1.53, 1.889], [310.7, 1.53, 1.893],
    [320.4, 1.54, 1.898], [331.5, 1.48, 1.883], [342.5, 1.48, 1.871],
    [354.2, 1.50, 1.866], [367.9, 1.48, 1.895], [381.5, 1.46, 1.933],
    [397.4, 1.47, 1.952], [413.3, 1.46, 1.958], [430.5, 1.45, 1.948],
    [450.9, 1.38, 1.914], [471.4, 1.31, 1.849], [495.9, 1.04, 1.833],
    [520.9, 0.62, 2.081], [548.6, 0.43, 2.455], [582.1, 0.29, 2.863],
    [616.8, 0.21, 3.272], [659.5, 0.14, 3.697], [704.5, 0.13, 4.103],
    [756.0, 0.14, 4.542], [821.1, 0.16, 5.083], [892.0, 0.17, 5.663],
    [984.0, 0.22, 6.350], [1088.0, 0.27, 7.150]])

RIAg = array([
    [292.4, 1.39, 1.161], [300.9, 1.34, 0.964], [310.7, 1.13, 0.616],
    [320.4, 0.81, 0.392], [331.5, 0.17, 0.829], [342.5, 0.14, 1.142],
    [354.2, 0.10, 1.419], [367.9, 0.07, 1.657], [381.5, 0.05, 1.864],
    [397.4, 0.05, 2.070], [413.3, 0.05, 2.275], [430.5, 0.04, 2.462],
    [450.9, 0.04, 2.657], [471.4, 0.05, 2.869], [495.9, 0.05, 3.093],
    [520.9, 0.05, 3.324], [548.6, 0.06, 3.586], [582.1, 0.05, 3.858],
    [616.8, 0.06, 4.152], [659.5, 0.05, 4.483], [704.5, 0.04, 4.838],
    [756.0, 0.03, 5.242], [821.1, 0.04, 5.727], [892.0, 0.04, 6.312],
    [984.0, 0.04, 6.992], [1088.0, 0.04, 7.795]])

NumWL = 26
WL = zeros(NumWL, dtype=int)
RIAuRe = zeros(NumWL, dtype=float)
RIAuIm = zeros(NumWL, dtype=float)
RIAgRe = zeros(NumWL, dtype=float)
RIAgIm = zeros(NumWL, dtype=float)

WLmin = 300
WLmax = 1000
WLperiod = 1
WLx = arrange(WLmin, WLmax + 1, WLperiod)
# 插值波长 300-1000nm，1nm 间隔
NumWLx = int((WLmax + 1 - WLmin) / WLperiod)  # 插值后的波长数量
```

编程

43

```python
39 for i in range(NumWL):
40     WL[i]=RIAu[i,0]    #  二维数组的第0列是波长
41     RIAuRe[i]=RIAu[i,1]  # 二维数组的第1列是实部（Au）
42     RIAuIm[i]=RIAu[i,2]  # 二维数组的第2列是虚部（Au）
43     RIAgRe[i]=RIAg[i,1]  # 二维数组的第1列是实部（Ag）
44     RIAgIm[i]=RIAg[i,2]  # 二维数组的第2列是虚部（Ag）
45
46 fRIAuReInt2 = interpolate.splrep(WL,RIAuRe,s=0)
47     # 插值（Au 实部）
48 RIAuReInt2 = interpolate.splev(WLx,fRIAuReInt2,der=0)
49     # 插值（Au，实部）
50
51 fRIAuImInt2 = interpolate.splrep(WL,RIAuIm,s=0)
52     # 插值（Au，虚部）
53 RIAuImInt2 = interpolate.splev(WLx,fRIAuImInt2,der=0)
54     # 插值（Au，虚部）
55
56 fRIAgReInt2 = interpolate.splrep(WL,RIAgRe,s=0)
57     #  插值（Ag，实部）
58 RIAgReInt2 = interpolate.splev(WLx,fRIAgReInt2,der=0)
59     # 插值（Ag，实部）
60
61 fRIAgImInt2 = interpolate.splrep(WL,RIAgIm,s=0)
62     # 插值（Ag，虚部）
63 RIAgImInt2 = interpolate.splev(WLx,fRIAgImInt2,der=0)
64     # 插值（Ag，虚部）
65
66 RIAu=zeros(NumWLx, dtype=complex)
67 epAu=zeros(NumWLx, dtype=complex)
68 RIAg=zeros(NumWLx, dtype=complex)
69 epAg=zeros(NumWLx, dtype=complex)
70
71 RIAu=RIAuReInt2+1j*RIAuImInt2  #   RIAu：Au的折射率
72 RIAg=RIAgReInt2+1j*RIAgImInt2  #   RIAg：Ag的折射率
73 epAu=RIAu**2       #   epAu：Au的介电常数
74 epAg=RIAg**2       #   epAg：Ag的介电常数
```

首先，对银纳米球进行计算。在程序2.2中，第6行从RI.py加载银的折射率和介电常数后，程序计算纳米球的极化率。图2.2(a)是银的折射率光谱，图2.2(b)是银的介电常数光谱。银的介电常数虚部很小，表明其在可见光区域的损耗很小。图2.2(c)显示了银纳米球（$R = 25$ nm）的散射（$C_{\text{sca}}$）和吸收（$C_{\text{abs}}$）截面光谱。图2.2(d)显示了纳米球的散射效率（$Q_{\text{sca}}$）和吸收效率（$Q_{\text{abs}}$）光谱。极化率的虚部在波长360 nm处达到峰值，此时银介电常数的实部变为$-2$。这个峰值源于银纳米球的局域表面等离子体共振。使用类似的程序，图2.3绘制了金纳米球的光学常数随波长变化的依赖关系以及极化率的变化。局域表面等离子体共振发生在约510 nm处。与银相比，其介电常数的虚部更大，因此极化率峰的宽度更宽，绝对值更小。

### 程序 2.2

```python
1 import scipy as sp
2 import matplotlib as mpl
3 import matplotlib.pyplot as plt
4 from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid,axis,rcParams,tight_layout
5 from scipy import real,imag,pi
6 from RI import WLx, epAg, epAu, RIAu, RIAg
7
n1 = 1                # 环境折射率
n2 = RIAg             # 球体折射率
r=25                 # 球体半径
k = 2 * pi / WLx     # 波数数组
alpha = 4 * pi * (r**3) * (n1**2) * (n2**2 - n1**2) / (n2**2 + 2
    * n1**2)
                    # 极化率计算
Csca = k**4 / (6 * pi) * abs(alpha)**2
                    # 散射截面
Cabs = k * imag(alpha) # 吸收截面
Qsca = Csca / ((r**2) * pi) # 散射效率
Qabs = Cabs / ((r**2) * pi) # 吸收效率

plt.figure(figsize=(8,6))
plot(WLx,real(RIAg), label="real",linewidth = 3.0, color='black')
plot(WLx,imag(RIAg), label="imaginary",linewidth = 3.0, color='gray')
xlabel("wavelength (nm)",fontsize=22)
ylabel("refractive index",fontsize=22)
title("Refractive index of Ag",fontsize=22)
grid(True)
axis([300,700,0,5])
plt.tick_params(labelsize=20)
legend(fontsize=20,loc='lower right')
tight_layout()
show()
```

#### 2.2.2 考虑延迟效应的球体计算

在程序2.3的第5行，我们从RI.py读取金属的折射率数据。在第8行，我们使用了贝塞尔函数和汉克尔函数，因此我们读入它们并准备其导数。在第10行和第12行，我们定义了里卡蒂-贝塞尔函数（$\psi$ 和 $\xi$）及其导数。在计算 $C_{\text{sca}}$ 和 $C_{\text{abs}}$ 时，我们需要求和。我们从第39行开始对n求和。注意n从零开始。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_57_0.png)

![](img/6257e3cb567c70d58857dd6a4dda7f8d_57_1.png)

![](img/6257e3cb567c70d58857dd6a4dda7f8d_57_2.png)

![](img/6257e3cb567c70d58857dd6a4dda7f8d_57_3.png)

图 2.2
(a) 银的折射率，(b) 银的介电常数，(c) 银球（$R = 25$ nm）的散射截面（$C_{\text{sca}}$）和吸收截面（$C_{\text{abs}}$），以及其 (d) 散射效率（$Q_{\text{sca}}$）和吸收效率（$Q_{\text{abs}}$）光谱。

### 程序 2.3

```python
1 import scipy as sp
2 import scipy.special
3 import matplotlib as mpl
4 import matplotlib.pyplot as plt
5 from RI import WLx, NumWLx, epAu, RIAu
6 from scipy import pi,arange,zeros,array,real,imag
7 from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid, axis
8 from scipy.special import spherical_jn,spherical_yn
9
10 def psi(n,z):    # 第一类里卡蒂-贝塞尔函数
11     return z*spherical_jn(n,z)
12 def psiDz(n,z):  # 第一类里卡蒂-贝塞尔函数的导数
13     return spherical_jn(n,z)+z*spherical_jn(n,z,1)
14 def xi(n,z):     # 第三类里卡蒂-贝塞尔函数
15    return z*(spherical_jn(n,z)+1j*spherical_yn(n,z))
16 def xiDz(n,z):    # 第三类里卡蒂-贝塞尔函数的导数
17    return (spherical_jn(n,z)+1j*spherical_yn(n,z))  # 球贝塞尔函数
18                +z*(spherical_jn(n,z,1)+1j*spherical_yn(n,z,1))
19 def a(n,m,x):
20    return (m*psi(n,m*x)*psiDz(n,x)-psi(n,x)*psiDz(n,m*x))/  #an
21            (m*psi(n,m*x)*xiDz(n,x)-xi(n,x)*psiDz(n,m*x))
22 def b(n,m,x):
23    return (psi(n,m*x)*psiDz(n,x)-m*psi(n,x)*psiDz(n,m*x))/  #bn
24            (psi(n,m*x)*xiDz(n,x)-m*xi(n,x)*psiDz(n,m*x))
25
n1 = 1.0        # 环境折射率
n2 = RIAu        # 球体折射率
r = 100          # 球体半径
qq = 50         # 贝塞尔函数的阶数

Csca = zeros(NumWLx, dtype=complex)
Cext = zeros(NumWLx, dtype=complex)
Cabs = zeros(NumWLx, dtype=complex)

k0 = 2*pi/WLx  # 真空波数
x = k0*n1*r     # 尺寸参数
m = n2/n1       # 相对折射率

for n in range(qq):           # 0-qq阶求和
   Csca = Csca + (2*pi/k0**2)*(2*(n+1)+1)*(abs(a(n+1,m,x)**2)+
           abs(b(n+1,m,x)**2))
   Cext = Cext + (2*pi/k0**2)*(2*(n+1)+1)*(real(a(n+1,m,x)+b(n+1,m,x)))
   Cabs = Cext - Csca

Qsca = Csca / ((r**2) * pi)    # 散射效率
Qabs = Cabs / ((r**2) * pi)    # 吸收效率

plot(WLx,Qsca, label=r"$Q_{\rm sca}$",linewidth = 3.0, color='black')
plot(WLx,Qabs, label=r"$Q_{\rm abs}$",linewidth = 3.0, color='gray')

xlabel("wavelength (nm)",fontsize=22)
ylabel("efficiency",fontsize=22)
title(r"$Q_{\rm sca}$, $Q_{\rm abs}$ of Au sphere",fontsize=22)
grid(True)
axis([400,800,0,5])
legend(fontsize=20,loc='lower right')
plt.tick_params(labelsize=18)
show()
```

对于半径为10、25、50和100 nm的金纳米球，计算得到的散射（$C_{\text{sca}}$）、吸收（$C_{\text{abs}}$）和消光（$C_{\text{ext}}$）截面如图2.4所示。对于小半径的球体，散射可以忽略不计，

#### 2.2.3 核壳结构

程序 2.4 展示了在忽略延迟效应的假设下，核壳结构的散射效率（$Q_{\text{sca}}$）和吸收效率谱（$Q_{\text{abs}}$）的计算程序。考虑一个折射率为 1.5（半径 25 nm）的球体作为核，并使用一层薄金膜作为壳。首先，加载金属的折射率数据，然后使用公式 (2.12)–(2.14) 进行计算。

使用程序 2.4 进行计算的结果如图 2.5 所示。壳层厚度由 $s = R_2/R_3$ 描述，其结构如图 2.1(b) 所示。与波长相比足够小的金纳米球的光谱峰值在 510 nm 左右，而对于相同尺寸的纳米球，通过选择金壳的厚度，可以在宽达近红外区域的范围内获得大的消光（主要是吸收）效率。此外，与图 2.4(b) 中所示的相同尺寸的金球相比，消光、吸收和散射效率都大约大一个数量级。

### 程序 2.4

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid,axis,rcParams,tight_layout
from scipy import real,imag,pi
from RI import WLx, epAg, epAu, RIAu, RIAg

r3 = 25    # radius of core
s = 1.1    # radius of shell / radius of core
r2 = r3*s  # radius of shell
n1 = 1     #   refractive index of ambient
n2 = 1.5   #   refractive index of core
n3 = RIAu  #   refractive index of shell
k = 2 * pi / WLx  #   array of wavenumber

delta = (n2**2) * (2 * (n1**2) * (1 + 2 * (s**3)) + (n3**2) * (2
    + s**3)) - 2 * ((n2**2)**2 + (n1**2) * (n3**2)) * (1 - s**3)
b11 = (s**3 / delta) * ((n2**2) * ((n1**2) * (1 + 2*s**3) - (n3
    **2) * (2 + s**3)) + (2 * (n2**2)**2 - (n1**2) * (n3**2)) * (1
    - s**3))

alpha = -4 * pi * r2**3 * (n1**2) * b11  # polarizability
Csca = k**4 / (6 * pi) * abs(alpha)**2   # scattering cross-section
Cabs = k * imag(alpha)       #  absorption cross-section
Qsca = Csca / ((r2**2) * pi)   # scattering efficiency
Qabs = Cabs / ((r2**2) * pi)   # absorption efficiency

plt.figure(figsize=(8,6))
plot(WLx,Qsca, label=r"$Q_{\rm sca}$",linewidth = 3.0, color='black')
plot(WLx,Qabs, label=r"$Q_{\rm abs}$",linewidth = 3.0, color='gray')
xlabel("wavelength (nm)",fontsize=22)
ylabel("efficiency",fontsize=22)
title(r"$Q_{\rm sca}$, $Q_{\rm abs}$ of Au ($R=25$ nm)",
    fontsize=22)
grid(True)
axis([300,1000,0,15])
plt.tick_params(labelsize=20)
legend(fontsize=20,loc='lower left')
tight_layout()
show()
```

接下来，程序 2.5 展示了考虑核壳结构延迟效应的计算。它可应用于大尺寸的球体。首先，我们定义 Riccati 贝塞尔函数（$\psi_n(\rho)$、$\xi_n(\rho)$、$\chi_n(\rho)$）。由于存在两个界面，我们定义两个尺寸参数 $x$ 和 $y$。然后使用公式 (2.18) 和 (2.19) 获得散射系数。计算结果如图 2.6 所示。可以将图 2.5(a) 中所示的长波近似下的结果（内壳半径为 25 nm，$s = 1.1$）与图 2.6(b) 中考虑了延迟效应的结果进行比较。峰值位置几乎相同，但强度不同。这是由于在 25 nm 半径处的延迟效应。球体越小，两者越接近。将图 2.5(a) 的光谱与图 2.4 中所示的考虑了延迟效应的金纳米球的计算结果相比，核壳结构的每个截面都大一个数量级以上，并且峰值向长波方向移动。峰的宽度也更窄。

### 程序 2.5

```python
import scipy as sp
import scipy.special
import matplotlib as mpl
import matplotlib.pyplot as plt
from RI import WLx, NumWLx, epAu, RIAu
from scipy import pi, arrange, zeros, array, real, imag
from matplotlib.pyplot import plot, show, xlabel, ylabel, title,
    legend, grid, axis
from scipy.special import spherical_jn, spherical_yn

def psi(n,z):          # Riccati-Bessel function of first kind
    return z*spherical_jn(n,z)
def psiDz(n,z):                # Derivative of Riccati-Bessel
    return spherical_jn(n,z)+z*spherical_jn(n,z,1)
def xi(n,z):                    # Riccati-Bessel function of
    return z*(spherical_jn(n,z)+1j*spherical_yn(n,z))
def xiDz(n,z):                  # Derivative of Riccati-Bessel
    return (spherical_jn(n,z)+1j*spherical_yn(n,z)) \
           +z*(spherical_jn(n,z,1)+1j*spherical_yn(n,z,1))
def chi(n,z):
    return -z*spherical_yn(n,z)
def chiDz(n,z):
    return -spherical_yn(n,z)-z*spherical_yn(n,z,1)

def aa(n,m1,m2,x):
    return (m2*psi(n,m2*x)*psiDz(n,m1*x)-m1*psiDz(n,m2*x)*psi(n,
          m1*x)) \
          /(m2*chi(n,m2*x)*psiDz(n,m1*x)-m1*chiDz(n,m2*x)*psi(n,
          m1*x))
def bb(n,m1,m2,x):
    return (m2*psi(n,m1*x)*psiDz(n,m2*x)-m1*psi(n,m2*x)*psiDz(n,
          m1*x)) \
          /(m2*chiDz(n,m2*x)*psi(n,m1*x)-m1*psiDz(n,m1*x)*chi(n,
          m2*x))

def a(n,m1,m2,x,y):
    return (psi(n,y)*(psiDz(n,m2*y)-aa(n,m1,m2,x)*chiDz(n,m2*y))) \
          -m2*psiDz(n,y)*(psi(n,m2*y)-aa(n,m1,m2,x)*chi(n,m2*y))) \
          /(xi(n,y)*(psiDz(n,m2*y)-aa(n,m1,m2,x)*chiDz(n,m2*y))) \
          -m2*xiDz(n,y)*(psi(n,m2*y)-aa(n,m1,m2,x)*chi(n,m2*y)))

def b(n,m1,m2,x,y):
    return (m2*psi(n,y)*(psiDz(n,m2*y)-bb(n,m1,m2,x)*chiDz(n,m2*y))) \
          -psiDz(n,y)*(psi(n,m2*y)-bb(n,m1,m2,x)*chi(n,m2*y))) \
          /(m2*xi(n,y)*(psiDz(n,m2*y)-bb(n,m1,m2,x)*chiDz(n,m2*y))) \
          -xiDz(n,y)*(psi(n,m2*y)-bb(n,m1,m2,x)*chi(n,m2*y)))

r3 = 100    # core radius
s = 1.1     # shell radius/core radius
r2 = r3*s   # shell radius
qq = 20     # order of Bessel function

k0 = 2*pi/WLx   # vacuum wavenumber
n1 = 1     # ambient refractive index
n2 = RIAu  # core refractive index
n3 = 1.5   # shell refractive index

x = k0 * n1 * r3   # size parameter(core)
y = k0 * n1 * r2   # size parameter(shell)
```

## 3 圆柱体的电磁分析

与球体类似，对于无限长的圆柱体结构，可以获得解析解。在这种情况下，如果圆柱体的直径相对于波长足够小，则可以应用长波长近似。本章同样给出了圆柱体散射、吸收和消光的严格计算。

### 3.1 引言

如公式 (2.1) 所示，极化率 $\alpha$ 可以在球体的情况下进行描述，但对于圆柱体，它不能用这种形式表示。取而代之的是，我们描述了在距离圆柱体中心轴 $r$ 处散射光电场的大小 $E$。光学几何结构如图 3.1 所示。散射光电场的大小 $E$ 使用入射光电场 $E_0$（其偏振方向垂直于轴，即 TE 偏振）、圆柱体（半径 $R$）的折射率 $n_1$ 和周围介质的折射率 $n_2$ 描述如下：

$$E = 4\pi n_2^2 \left(\frac{R}{r}\right)^2 \frac{n_1^2 - n_2^2}{n_1^2 + n_2^2} E_0. \quad (3.1)$$

对于金属圆柱体，折射率 $n_1$ 具有波长依赖性（波长色散），并且散射电场 $E$ 在分子 $n_1^2 + n_2^2$ 最小的波长处达到最大值，这表明可能发生共振$^1$。对于球体，共振条件在 $n_1^2 + 2n_2^2$ 最小的波长处实现，但在圆柱体的情况下，条件略有不同。在静电近似成立的范围内，它同样与圆柱体的尺寸无关。由于计算与球体的计算类似，我们在此给出了包含延迟效应的解。

$^1$注意，在本章中，介质编号的顺序与第 2 章的球体情况相反。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_67_0.png)

**图 3.1**
圆柱体结构的几何结构。

### 3.2 理论

#### 3.2.1 圆柱体

考虑如图 3.1 所示的半径为 $R$（折射率 $n_1$）的圆柱体结构的散射和吸收。环境介质的折射率为 $n_2$。由沿 $x$ 轴正方向传播的光电场 $\boldsymbol{E}$ 产生的势，可以使用圆柱坐标系表示如下，对于圆柱体外部的 $\phi_1$ 和内部的 $\phi_2$ 分别为 [8, 9]，

$$\phi_1 = \sum_{n=-\infty}^{\infty} F_n(b_n J_n(kr)) \quad (3.2)$$

$$\phi_2 = \sum_{n=-\infty}^{\infty} F_n(J_n(kr) - a_n H_n(kr)), \quad (3.3)$$

其中 $F_n = E e^{in\theta + i\omega t}(-1)^n$ 且 $E = |\boldsymbol{E}|$。同时，$k$ 是每个介质中的波数，$k = mk_0$，使用真空中的波数 $k_0$ 和介质的折射率 $m$。

在圆柱体表面 $r = R$ 处的连续性条件取决于偏振。对于平行于圆柱体轴的偏振（TM 偏振），

$$m_1 \phi_1 = m_2 \phi_2 \quad (3.4)$$

$$m_1 \frac{\partial \phi_1}{\partial r} = m_2 \frac{\partial \phi_2}{\partial r}, \quad (3.5)$$

而对于垂直于圆柱体轴的偏振（TE 偏振），连续性条件为

$$m_1^2 \phi_1 = m_2^2 \phi_2 \quad (3.6)$$
$$\frac{\partial \phi_1}{\partial r} = \frac{\partial \phi_2}{\partial r} \quad (3.7)$$

在 TM 偏振的情况下，我们有两个方程

$$m_1 J_n(m_1 x) b_n = m_2 J_n(m_2 x) - m_2 H_n(m_2 x) a_n \quad (3.8)$$
$$m_1^2 J'_n(m_1 x) b_n = m_2^2 J'_n(m_2 x) - m_2^2 H'_n(m_2 x) a_n \quad (3.9)$$

这里，$x$ 被称为尺寸参数，$x = k_0 R$。那么，散射光的系数 $a_n$ 如下：

$$a_n = \frac{m_1 J'_n(m_1 x) J_n(m_2 x) - m_2 J_n(m_1 x) J'_n(m_2 x)}{m_1 J'_n(m_1 x) H_n(m_2 x) - m_2 H'_n(m_2 x) J_n(m_1 x)} \quad (3.10)$$

在 TE 偏振的情况下，我们有两个方程

$$m_1^2 J_n(m_1 x) b_n = m_2^2 J_n(m_2 x) - m_2^2 H_n(m_2 x) a_n \quad (3.11)$$
$$m_1 J'_n(m_1 x) b_n = m_2 J'_n(m_2 x) - m_2 H'_n(m_2 x) a_n \quad (3.12)$$

那么，散射光的系数 $a_n$ 如下：

$$a_n = \frac{m_2 J_n(m_2 x) J'_n(m_1 x) - m_1 J_n(m_1 x) J'_n(m_2 x)}{m_2 J'_n(m_1 x) H_n(m_2 x) - m_1 H'_n(m_2 x) J_n(m_1 x)} \quad (3.13)$$

散射截面 $Q_{\text{sca}}$、消光截面 $Q_{\text{ext}}$ 和吸收截面 $Q_{\text{abs}}$ 使用 $b_n$ 计算如下：

$$Q_{\text{sca}} = \frac{2}{x} \sum_{n=-\infty}^{\infty} |a_n|^2 \quad (3.14)$$
$$Q_{\text{ext}} = \frac{2}{x} \sum_{n=-\infty}^{\infty} \text{Re}(a_n) \quad (3.15)$$
$$Q_{\text{abs}} = Q_{\text{ext}} - Q_{\text{sca}} \quad (3.16)$$

#### 3.2.2 核壳圆柱体

接下来，我们讨论计算包含延迟效应的核壳圆柱体结构的光学响应。结构如图 3.2 所示。核的半径为 $R_1$，壳的半径为 $R_2$。壳的厚度为 $R_2 - R_1$。介质从内向外编号。由沿 $x$ 轴正方向传播的光电场 $\boldsymbol{E}$ 产生的每个介质中的势 $\phi_1 - \phi_3$ 使用系数 $a_n - d_n$ 表示如下 [13]。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_69_0.png)

**图 3.2** 核壳圆柱体结构的几何结构。

根据边界条件，对于 TM 偏振，可以得到以下四个方程，

$$m_1 J_n(m_1 x_1) a_n = m_2 J_n(m_2 x_1) b_n - m_2 H_n(m_2 x_1) c_n \quad (3.17)$$
$$m_1^2 J_n'(m_1 x_1) a_n = m_2^2 J_n'(m_2 x_1) b_n - m_2^2 H_n'(m_2 x_1) c_n \quad (3.18)$$
$$m_2 J_n(m_2 x_2) b_n - m_2 H_n(m_2 x_2) c_n = m_3 J_n(m_3 x_2) - m_3 H_n(m_3 x_2) d_n \quad (3.19)$$
$$m_2^2 J_n'(m_2 x_2) b_n - m_2^2 H_n'(m_2 x_2) c_n = m_3^2 J_n'(m_3 x_2) - m_3^2 H_n'(m_3 x_2) d_n \quad (3.20)$$

其中 $x_1 = k_0 R_1$ 且 $x_2 = k_0 R_2$。

对于 TE 偏振，同样给出：

$$m_1^2 J_n(m_1 x_1) a_n = m_2^2 J_n(m_2 x_1) b_n - m_2^2 H_n(m_2 x_1) c_n \quad (3.21)$$
$$m_1 J_n'(m_1 x_1) a_n = m_2 J_n'(m_2 x_1) b_n - m_2 H_n'(m_2 x_1) c_n \quad (3.22)$$
$$m_2^2 J_n(m_2 x_2) b_n - m_2^2 H_n(m_2 x_2) c_n = m_3^2 J_n(m_3 x_2) - m_3^2 H_n(m_3 x_2) d_n \quad (3.23)$$
$$m_2 J_n'(m_2 x_2) b_n - m_2 H_n'(m_2 x_2) c_n = m_3 J_n'(m_3 x_2) - m_3 H_n'(m_3 x_2) d_n \quad (3.24)$$

使用矩阵来求解这些方程；Python 有求解联立方程的命令，因此你可以使用这些命令。散射截面 $Q_{\text{sca}}$、消光截面 $Q_{\text{ext}}$ 和吸收截面 $Q_{\text{abs}}$ 使用 $d_n$ 计算如下：

$$Q_{\text{sca}} = \frac{2}{x_2} \sum_{n=-\infty}^{\infty} |d_n|^2 \quad (3.25)$$
$$Q_{\text{ext}} = \frac{2}{x_2} \sum_{n=-\infty}^{\infty} \text{Re}(d_n) \quad (3.26)$$
$$Q_{\text{abs}} = Q_{\text{ext}} - Q_{\text{sca}} \quad (3.27)$$

### 3.3 编程

#### 3.3.1 圆柱体

此处，我们考虑银圆柱体，以确认包含延迟效应的严格计算给出了约330 nm的共振波长，这与长波长近似下的预测一致。

在第11行和第14行，我们描述了分别给出TE和TM偏振散射系数 $a_n$ 和 $b_n$ 的函数。第17行中的 $F_n$ 在此计算中未使用，但对于计算散射光强度的角度依赖性是必要的。

![img/6257e3cb567c70d58857dd6a4dda7f8d_70_0.png](img/6257e3cb567c70d58857dd6a4dda7f8d_70_0.png)

**图 3.3** 计算得到的圆柱体散射效率 $Q_{\text{sca}}$：(a) $R = 10$ nm 和 (b) $R = 50$ nm。

该程序的计算结果如图3.3所示。此处，银圆柱体的半径设置为10 nm。如图2.2(b)所示，银的介电常数实部在335 nm附近值为 $-1$。此后，银介电常数实部的值随波长单调递减。另一方面，虚部的值几乎恒定在 $0 - 0.1$ 之间，表明损耗很小。TE和TM偏振的散射效率分别绘制在图3.3(a)和3.3(b)中，结果显示TE偏振由于预期的局域等离子体共振在335 nm处出现峰值，而TM偏振仅单调增加，未显示共振。当银圆柱体的半径为50 nm时，峰值移至约350 nm，且峰宽变宽。这是由于延迟效应，随着圆柱体半径的增大，该效应不可忽略。

### 程序 3.1

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from matplotlib.pyplot import plot, show, xlabel, ylabel, title, legend, grid, axis, tight_layout
from scipy import pi, sqrt, zeros, array, real, imag
from scipy.special import jv, jvp, hankel1, h1vp
from RI import WLx, NumWLx, epAg, epAu, RIAu, RIAg

def h1v(n, x):
    return hankel1(n, x)  # Hankel function

def a(n, x, mA, mB):
    return (mB * jv(n, mB * x) * jvp(n, mA * x) - mA * jv(n, mA * x) * jvp(n, mB * x)) / \
           (mB * jv(n, mB * x) * h1vp(n, mA * x) - mA * h1v(n, mA * x) * jvp(n, mB * x))

def b(n, x, mA, mB):
    return (mA * jv(n, mB * x) * jvp(n, mA * x) - mB * jv(n, mA * x) * jvp(n, mB * x)) / \
           (mA * jv(n, mB * x) * h1vp(n, mA * x) - mB * h1v(n, mA * x) * jvp(n, mB * x))

def fn(n, phi):
    return (1 / k0) * (cos(n * phi) + 1j * sin(n * phi)) * (pow(-1j, n))  # fn

rr = 25    # radius of cylinder
qq = 20    # order of Bessel function

k0 = 2 * pi / WLx    # vacuum wavenumber
m1 = RIAg             # refractive index of cylinder
m2 = 1.0              # refractive index of ambient
x = k0 * m2 * rr      # size parameter

Qsca_tm = zeros(NumWLx, dtype=float)
Qext_tm = zeros(NumWLx, dtype=float)
Qsca_te = zeros(NumWLx, dtype=float)
Qext_te = zeros(NumWLx, dtype=float)

for n in range(-qq, qq):
    Qsca_tm = Qsca_tm + (2 / x) * abs(b(n, x, m2, m1))**2   # TM scattering efficiency
    Qext_tm = Qext_tm + (2 / x) * real(b(n, x, m2, m1))     # TM extinction efficiency
    Qsca_te = Qsca_te + (2 / x) * abs(a(n, x, m2, m1))**2   # TE scattering efficiency
    Qext_te = Qext_te + (2 / x) * real(a(n, x, m2, m1))     # TE extinction efficiency

Qabs_tm = Qext_tm - Qsca_tm
Qabs_te = Qext_te - Qsca_te

plt.figure(figsize=(8, 6))
plot(WLx, Qsca_tm, label=r"$Q_{\rm sca}(\rm TM)$", linewidth=3.0, color='black')
plot(WLx, Qsca_te, label=r"$Q_{\rm sca}(\rm TE)$", linewidth=3.0, color='gray')
xlabel("wavelength (nm)", fontsize=22)
ylabel("efficiency", fontsize=22)
title("Qsca", fontsize=22)
grid(True)
axis([300, 800, 0, 5])
legend(fontsize=20, loc='lower right')
plt.tick_params(labelsize=20)
tight_layout()
show()
```

#### 3.3.2 核壳圆柱体

接下来，描述核壳圆柱体结构的计算程序：散射系数 $a_n$ 在3.3.1节的圆柱体程序中已给出。对于核壳圆柱体结构，散射系数 $d_n$ 如下所示。首先，对于TM偏振，散射系数 $d_n = p_n/q_n$ 为

$p_n = m_1 m_2^3 m_3^2 J_n'(m_2 x_1) J_n'(m_3 x_2) H_n(m_2 x_2) J_n(m_1 x_1)$
$- m_1^2 m_2^2 m_3^2 J_n'(m_1 x_1) J_n'(m_3 x_2) H_n(m_2 x_2) J_n(m_2 x_1)$
$+ m_1^2 m_2^2 m_3^2 J_n'(m_1 x_1) J_n'(m_3 x_2) H_n(m_2 x_1) J_n(m_2 x_2)$
$- m_1 m_2^3 m_3^2 J_n'(m_2 x_1) J_n'(m_3 x_2) J_n(m_1 x_1) J_n(m_2 x_2)$
$- m_1^2 m_2^3 m_3 J_n'(m_1 x_1) J_n'(m_2 x_2) H_n(m_2 x_1) J_n(m_3 x_2)$
$- m_1 m_2^4 m_3 J_n'(m_2 x_2) J_n'(m_2 x_1) J_n(m_1 x_1) J_n(m_3 x_2)$
$+ m_1 m_2^4 m_3 J_n'(m_2 x_1) J_n'(m_2 x_2) J_n(m_1 x_1) J_n(m_3 x_2)$
$+ m_1^2 m_2^3 m_3 J_n'(m_2 x_2) J_n'(m_1 x_1) J_n(m_2 x_1) J_n(m_3 x_2)$

$q_n = -m_1^2 m_2^3 m_3 J_n'(m_1 x_1) J_n'(m_2 x_2) H_n(m_2 x_1) H_n(m_3 x_2)$
$+ m_1 m_2^3 m_3^2 J_n'(m_3 x_2) J_n'(m_2 x_1) H_n(m_2 x_2) J_n(m_1 x_1)$
$- m_1 m_2^4 m_3 J_n'(m_2 x_2) J_n'(m_2 x_1) H_n(m_3 x_2) J_n(m_1 x_1)$
$+ m_1 m_2^4 m_3 J_n'(m_2 x_1) J_n'(m_2 x_2) H_n(m_3 x_2) J_n(m_1 x_1)$
$- m_1^2 m_2^3 m_3^2 J_n'(m_3 x_2) J_n'(m_1 x_1) H_n(m_2 x_2) J_n(m_2 x_1)$
$+ m_1^2 m_2^3 m_3 J_n'(m_2 x_2) J_n'(m_1 x_1) H_n(m_3 x_2) J_n(m_2 x_1)$
$+ m_1^2 m_2^3 m_3^2 J_n'(m_3 x_2) J_n'(m_1 x_1) H_n(m_2 x_1) J_n(m_2 x_2)$
$- m_1 m_2^3 m_3^2 J_n'(m_2 x_1) J_n'(m_3 x_2) J_n(m_1 x_1) J_n(m_2 x_2). \quad (3.28)$

对于TE偏振，散射系数 $d_n = p_n/q_n$ 为

$p_n = m_1^2 m_2^3 m_3 J_n'(m_2 x_1) J_n'(m_3 x_2) H_n(m_2 x_2) J_n(m_1 x_1)$
$- m_1 m_2^4 m_3 J_n'(m_1 x_1) J_n'(m_3 x_2) H_n(m_2 x_2) J_n(m_2 x_1)$
$+ m_1 m_2^4 m_3 J_n'(m_1 x_1) J_n'(m_3 x_2) H_n(m_2 x_1) J_n(m_2 x_2)$
$- m_1^2 m_2^3 m_3 H_n'(m_2 x_1) J_n'(m_3 x_2) J_n(m_1 x_1) J_n(m_2 x_2)$
$- m_1 m_2^3 m_3^2 J_n'(m_1 x_1) J_n'(m_2 x_2) H_n(m_2 x_1) J_n(m_3 x_2)$
$- m_1^2 m_2^2 m_3^2 H_n'(m_2 x_2) J_n'(m_2 x_1) J_n(m_1 x_1) J_n(m_3 x_2)$
$+ m_1^2 m_2^2 m_3^2 H_n'(m_2 x_1) J_n'(m_2 x_2) J_n(m_1 x_1) J_n(m_3 x_2)$
$+ m_1 m_2^3 m_3^2 H_n'(m_2 x_2) J_n'(m_1 x_1) J_n(m_2 x_1) J_n(m_3 x_2)$

$q_n = -m_1 m_2^3 m_3^2 J_n'(m_1 x_1) J_n'(m_2 x_2) H_n(m_2 x_1) H_n(m_3 x_2)$
$+ m_1^2 m_2^2 m_3 H_n'(m_3 x_2) J_n'(m_2 x_1) H_n(m_2 x_2) J_n(m_1 x_1)$
$- m_1^2 m_2^2 m_3^2 H_n'(m_2 x_2) J_n'(m_2 x_1) H_n(m_3 x_2) J_n(m_1 x_1)$
$+ m_1^2 m_2^2 m_3^2 H_n'(m_2 x_1) J_n'(m_2 x_2) H_n(m_3 x_2) J_n(m_1 x_1)$
$- m_1 m_2^4 m_3 H_n'(m_3 x_2) J_n'(m_1 x_1) H_n(m_2 x_2) J_n(m_2 x_1)$
$+ m_1 m_2^3 m_3^2 H_n'(m_2 x_2) J_n'(m_1 x_1) H_n(m_3 x_2) J_n(m_2 x_1)$
$+ m_1 m_2^4 m_3 H_n'(m_3 x_2) J_n'(m_1 x_1) H_n(m_2 x_1) J_n(m_2 x_2)$
$- m_1^2 m_2^3 m_3 H_n'(m_2 x_1) H_n'(m_3 x_2) J_n(m_1 x_1) J_n(m_2 x_2). \quad (3.29)$

如果将这些写成函数并在计算中使用，可以快速执行计算。然而，在程序中编写这些函数可能很麻烦。

Python提供了求解联立方程的命令；如果计算速度不是优先考虑的因素，使用这些命令会更容易。换句话说，将公式 (3.17)–(3.20) 和 (3.21)–(3.24) 的系数写成一个数组。程序如下所示。第21行和第36行使用 `sp.array` 来编写系数矩阵 `matA` 的左侧。类似地，第27行和第42行将右侧定义为纵向向量 `matF`，第33行或第48行使用 `sp.linalg.solve` 命令来求解联立方程组，得到纵向向量 `matX`。该程序为每个波长和阶数 $n$ 求解联立方程，虽然速度不快，但可读性好。

### 程序 3.2

```python
import scipy as sp
import scipy.special
import matplotlib as mpl
import matplotlib.pyplot as plt
from scipy import pi, arange, sqrt, zeros, array, matrix, asmatrix, real, imag
from matplotlib.pyplot import plot, show, xlabel, ylabel, title, legend, grid, axis, tight_layout
from scipy.special import jv, jvp, hankel1, h1vp
from RI import WLx, NumWLx, epAg, epAu, RIAu, RIAg

def h1v(n, x):
    return hankel1(n, x)

def a(n, x, mA, mB):
```

## 62 圆柱体的电磁分析

```python
def a(n,x,mA,mB):
    return (mB*jv(n,mB*x)*jvp(n,mA*x)-mA*jv(n,mA*x)*jvp(n,mB*x))/ \
           (mB*jv(n,mB*x)*h1vp(n,mA*x)-mA*h1v(n,mA*x)*jvp(n,mB*x))
def b(n,x,mA,mB):
    return (mA*jv(n,mB*x)*jvp(n,mA*x)-mB*jv(n,mA*x)*jvp(n,mB*x))/ \
           (mA*jv(n,mB*x)*h1vp(n,mA*x)-mB*h1v(n,mA*x)*jvp(n,mB*x))
def fn(n,phi):
    return (1/k0)*(cos(n*phi)+1j*sin(n*phi))*(pow(-1j,n))

def matA_tm(n,m1,m2,m3,x1,x2):
    return array([[     m1*jv(n,m1*x1),      -m2*jv(n,m2*x1),
                   m2*h1v(n,m2*x1),              0],
                  [m1**2*jvp(n,m1*x1), -m2**2*jvp(n,m2*x1), m2
                   **2*h1vp(n,m2*x1),              0],
                  [           0,      m2*jv(n,m2*x2),      -
                   m2*h1v(n,m2*x2),      m3*h1v(n,m3*x2)],
                  [           0,  m2**2*jvp(n,m2*x2),-m2
                   **2*h1vp(n,m2*x2), m3**2*h1vp(n,m3*x2)]])

def matF_tm(n,m3,x2):
    return array([[              0],
                  [              0],
                  [     m3*jv(n,m3*x2)],
                  [m3**2*jvp(n,m3*x2)]])

def matX_tm(n,m1,m2,m3,x1,x2):
    return sp.linalg.solve(matA_tm(n,m1,m2,m3,x1,x2), matF_tm(n,
                   m3,x2))

def matA_te(n,m1,m2,m3,x1,x2):
    return array([[  m1**2*jv(n,m1*x1),  -m2**2*jv(n,m2*x1),  m2
                   **2*h1v(n,m2*x1),              0],
                  [     m1*jvp(n,m1*x1),      -m2*jvp(n,m2*x1),
                   m2*h1vp(n,m2*x1),              0],
                  [           0,  m2**2*jv(n,m2*x2), -m2
                   **2*h1v(n,m2*x2), m3**2*h1v(n,m3*x2)],
                  [           0,      m2*jvp(n,m2*x2),   -
                   m2*h1vp(n,m2*x2),   m3*h1vp(n,m3*x2)]])

def matF_te(n,m3,x2):
    return array([[              0],
                  [              0],
                  [m3**2*jv(n,m3*x2)],
                  [  m3*jvp(n,m3*x2)]])

def matX_te(n,m1,m2,m3,x1,x2):
    return sp.linalg.solve(matA_te(n,m1,m2,m3,x1,x2), matF_te(n,
                   m3,x2))

r1=50  # radius of core
r2=55  # radius of shell
qq=5   # order of Bessel function

Qsca_tm=zeros(NumWLx, dtype=float)
Qext_tm=zeros(NumWLx, dtype=float)
Qabs_tm=zeros(NumWLx, dtype=float)
Qsca_te=zeros(NumWLx, dtype=float)
Qext_te=zeros(NumWLx, dtype=float)
Qabs_te=zeros(NumWLx, dtype=float)

k0 = 2 * pi / WLx   # vacuum wavenumber
m1 = 1.5        # refractive index of shell
m2 = RIAg        # refractive index of core
m3 = 1.0    # refractive index of ambient
x1 = k0*r1  # size parameter(core)
x2 = k0*r2  # size parameter(shell)

for i in range(NumWLx):
    for n in range(-qq,qq):
        Qsca_tm[i] = Qsca_tm[i] + (2/x2[i])*abs(matX_tm(n,m1,m2[i],m3,x1[i],x2[i])[3,0])**2
        Qext_tm[i] = Qext_tm[i] + (2/x2[i])*real(matX_tm(n,m1,m2[i],m3,x1[i],x2[i])[3,0])
        Qsca_te[i] = Qsca_te[i] + (2/x2[i])*abs(matX_te(n,m1,m2[i],m3,x1[i],x2[i])[3,0])**2
        Qext_te[i] = Qext_te[i] + (2/x2[i])*real(matX_te(n,m1,m2[i],m3,x1[i],x2[i])[3,0])

Qabs_tm = Qext_tm - Qsca_tm
Qabs_te = Qext_te - Qsca_te

plt.figure(figsize=(8,6))
plot(WLx,Qsca_tm, label=r"$Q_{\rm sca}$",linewidth = 3.0, color='black')
plot(WLx,Qabs_tm, label=r"$Q_{\rm abs}$",linewidth = 3.0, color='gray')
xlabel("wavelength (nm)",fontsize=22)     # x-axis label
ylabel("efficiency",fontsize=22)        # y-axis label
title(r"$Q_{\rm sca}$(TM) and $Q_{\rm abs}$(TM)",fontsize=22)
grid(True)
axis([300,800,0,1])
legend(fontsize=20,loc='lower right')
plt.tick_params(labelsize=20)
tight_layout()
show()

plt.figure(figsize=(8,6))
plot(WLx,Qsca_te, label=r"$Q_{\rm sca}$",linewidth = 3.0,color='black')
plot(WLx,Qabs_te, label=r"$Q_{\rm abs}$",linewidth = 3.0,color='gray')
xlabel("wavelength (nm)",fontsize=22)
ylabel("efficiency",fontsize=22)
title(r"$Q_{\rm sca}$(TE) and $Q_{\rm abs}$(TE)",fontsize=22)
grid(True)
axis([300,1000,0,10])
legend(fontsize=20,loc='lower left')
plt.tick_params(labelsize=20)
tight_layout()
show()
```

该程序得到的结果如图3.4(a)所示。对于TM偏振，散射效率在450 nm附近为零。虽然由于轻微吸收并非完全透明，但这种方法可以使物体隐形。另一方面，在图3.4(b)所示的TE偏振中，可以在880 nm附近观察到吸收和散射效率的峰值。利用这一结果，结合非线性光学材料，可以制造具有极大散射的光学介质或提出光学开关器件。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_76_0.png)

**图3.4** 圆柱形核壳结构的散射效率 $Q_{\text{sca}}$ 计算结果：(a) TM偏振和 (b) TE偏振。

## 4 其他形状粒子的解析计算

本章描述了使用长波近似对非圆形或圆柱形结构（如纳米棒、基底上的球体、聚集球体和纳米岛薄膜）的光学响应进行计算。它们有时用于纳米光子学研究。本章讨论的结构具有麦克斯韦方程的解析解。因此，可以严格计算光学响应。

### 4.1 椭球体

在计算纳米棒和纳米盘等纳米结构的光学响应时，椭球体常被用作近似模型，如图4.1所示。旋转椭球体有两种类型：雪茄形（$a = b < c$），其旋转轴（$c$轴）的长度大于旋转体的半径；以及薄饼形（$a = b > c$），其旋转轴的长度小于旋转体的半径。它们的处理方式不同。在这两种情况下，如果结构尺寸远小于光学波长，都可以应用准静态近似。假设旋转椭球体的折射率为 $n_1$，环境介质的折射率为 $n_2$。在这种情况下，可以得到极化率 $\alpha_i$，并通过以下公式[8]找到关于轴 $i$ 的退极化场系数 $L_i$ 来计算光学响应：

$$\alpha_i = 4\pi abc \frac{n_1^2 - n_2^2}{3(n_2^2 + L_i(n_1^2 - n_2^2))}$$

这里，旋转轴定义为 $\parallel$，垂直于旋转轴的轴定义为 $\perp$。

#### 4.1.1 雪茄形

在雪茄形椭球体中，长轴方向的极化率 $\alpha_{\parallel}$ 由以下方程给出，其中 $L_{\parallel}$ 是旋转轴方向的退极化场系数。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_78_0.png)

**图4.1** 椭球体的光学几何结构。

$L_{\parallel} = \frac{1-e^2}{2e^2} \left( \frac{1}{2e} \ln \frac{1+e}{1-e} - 1 \right)$ (4.2)

这里，$e$ 称为离心率，衡量形状偏离球体的程度。对于雪茄形椭球体，它是

$e^2 = 1 - \frac{a^2}{c^2}$ (4.3)

短轴方向的极化率通过关系式 $L_{\parallel} + 2L_{\perp} = 1$ 获得退极化场系数 $L_{\perp}$ 来得到。有了极化率 $\alpha$，就可以像球体情况一样评估散射和吸收截面。

程序4.1计算了雪茄形旋转椭球体的极化率。长轴长度 $c$ 为50 nm，短轴长度（$a$ 或 $b$）为10 nm。获得的退极化场系数为 $L_{\parallel} = 0.058$ 和 $L_{\perp} = 0.472$。评估极化率后，使用公式(2.2)获得散射截面 $C_{\text{sca}}$ 和吸收截面 $C_{\text{abs}}$。通过截面积归一化得到散射效率 $Q_{\text{sca}}$ 和吸收效率 $Q_{\text{abs}}$。

**程序4.1**

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid,axis,rcParams,tight_layout
from scipy import real,imag,pi,sqrt,log
from RI import WLx, epAg, epAu, RIAu, RIAg
```

## 椭球体

```python
n1 = RIAu  # 椭球体的折射率
n2 = 1  # 环境介质的折射率
a = b = 10  # 非旋转轴长度 (nm)
c = 50  # 旋转轴长度 (nm)
ee = sqrt(1-(a/c)**2)           # 离心率
lz = (1-ee**2)/ee**2 * (1/(2*ee) * log((1+ee)/(1-ee))-1)
    # z方向的退极化因子
lx = (1-lz)/2  # x方向的退极化因子
k = 2 * pi / WLx               # 真空波数

alphax = 4*pi*a*b*c*(n2**2)*((n1**2)-(n2**2))/(3*((n2**2)+lx*((n1**2)-(n2**2))))  # x方向的极化率
alphaz = 4*pi*a*b*c*(n2**2)*((n1**2)-(n2**2))/(3*((n2**2)+lz*((n1**2)-(n2**2))))  # z方向的极化率

Csca_x = k**4 / (6 * pi) * abs(alphax)**2     # x方向的散射截面
Cabs_x = k * imag(alphax)      # x方向的吸收截面
Qsca_x = Csca_x / (a*a*pi)     # x方向的散射效率
Qabs_x = Cabs_x / (a*a*pi)     # x方向的吸收效率

Csca_z = k**4 / (6 * pi) * abs(alphaz)**2     # z方向的散射截面
Cabs_z = k * imag(alphaz)      # z方向的吸收截面
Qsca_z = Csca_z / (a*c*pi)     # z方向的散射效率
Qabs_z = Cabs_z / (a*c*pi)     # z方向的吸收效率

plt.figure(figsize=(8,6))
plot(WLx,Qsca_x, label=r"$Q_{\rm sca},a$",linewidth = 3.0, color='black')
plot(WLx,Qabs_x, label=r"$Q_{\rm abs},a$",linewidth = 3.0, color='gray')
xlabel("wavelength (nm)",fontsize=22)     # x轴标签
ylabel("efficiency",fontsize=22)          # y轴标签
title("Efficiency $a$-axis",fontsize=22)  # 图表标题
grid(True)                                # 显示网格
axis([300,1000,0,1])                      # 绘图范围
plt.tick_params(labelsize=20)
legend(fontsize=20,loc='lower right')
tight_layout()
show()

plt.figure(figsize=(8,6))
plot(WLx,Qsca_z, label=r"$Q_{\rm sca},c$",linewidth = 3.0, color='black')
plot(WLx,Qabs_z, label=r"$Q_{\rm abs},c$",linewidth = 3.0, color='gray')
xlabel("wavelength (nm)",fontsize=22)     # x轴标签
ylabel("efficiency",fontsize=22)          # y轴标签
title("Efficiency $c$-axis",fontsize=22)  # 图表标题
grid(True)                                # 显示网格
axis([300,1000,0,50])                     # 绘图范围
plt.tick_params(labelsize=20)
legend(fontsize=20,loc='lower left')
tight_layout()
show()
```

当光在短轴方向偏振时，散射效率 $Q_{\text{sca}}$ 和吸收效率 $Q_{\text{abs}}$ 如图 4.2(a) 所示。图 4.2(b) 显示了光在长轴方向偏振时的 $Q_{\text{sca}}$ 和 $Q_{\text{abs}}$。在光沿短轴方向偏振的情况下，即使在峰值波长（约 500 nm）处，峰值散射和吸收效率也很小，小于 1.0。这与球形金纳米粒子的表面等离子体共振类似。另一方面，当光沿长轴方向偏振时，在约 700 nm 处观察到由表面等离子体引起的尖锐峰值，吸收效率和散射效率很高，分别约为 35 和 8。随着旋转椭球体的纵横比 ($c/a$) 增加，峰值向长波长方向移动，散射和吸收效率提高。这些特性对于形状类似于旋转椭球体的金属棒结构的应用非常有用。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_80_0.png)

**图 4.2** 计算得到的金旋转椭球体结构（$a = 10$ nm，$c = 50$ nm）的散射效率 $Q_{\text{sca}}$ 和吸收效率 $Q_{\text{abs}}$：(a) 偏振方向为短轴方向时；(b) 偏振方向为长轴方向时。

#### 4.1.2 煎饼状

对于旋转轴较短的煎饼状旋转椭球体，垂直于旋转轴方向的退极化场系数 $L_{\perp}$ 由以下方程表示：

$$L_{\perp} = \frac{g}{2e^2} \left( \frac{\pi}{2} - \tan^{-1} g \right) - \frac{g^2}{2}$$
$$g^2 = \frac{1 - e^2}{e^2}$$
$$e^2 = 1 - \frac{c^2}{a^2}$$
$$(4.4)$$

与雪茄状情况类似，短轴方向的退极化场系数 $L_{\parallel}$ 可由关系式 $L_{\parallel} + 2L_{\perp} = 1$ 得到。使用退极化场系数，可以通过公式 (4.1) 获得每个方向的极化率。

#### 4.1.3 核壳椭球体

本节讨论旋转椭球体核壳结构的光学响应 [8]。设 $n_1$ 为核的折射率，$n_2$ 为壳的折射率，$n_3$ 为周围介质的折射率。设 $c_1$ 为核在旋转轴方向的半径，$a_1 = b_1$ 为其他轴的半径；设 $c_2$ 和 $a_2 = b_2$ 分别为壳的旋转轴和短轴的半径。对于雪茄状和煎饼状，退极化场系数均可由公式 (4.2) 和 (4.4) 获得。设 $L_i$ 为由形状决定的 $i$ 方向偏振的退极化场系数。如果壳的厚度恒定，则壳的退极化场系数也相等，极化率 $\alpha_i$ 可由以下方程获得：

$$\alpha_i = \frac{4\pi abc}{3} \frac{L_i(n_2^2 - n_3^2)(n_2^2 + (n_1^2 - n_2^2)(1 - Q))) + Qn_2^2(n_1^2 - n_2^2)}{(n_2^2 + L_i(n_1^2 - n_2^2)(1 - Q)))(n_3^2 + L_i(n_2^2 - n_3^2)) + QL_i n_2^2(n_1^2 - n_2^2)} \quad (4.5)$$

其中，$Q$ 是核与壳的体积比，由 $Q = a_1 b_1 c_1 / (a_2 b_2 c_2)$ 给出。对于球体，$L_i = \frac{1}{3}$，这简化为第 2 章讨论的公式 (2.14)。

### 4.2 基底上的球体

实验中经常涉及基底上的粒子。因此，有时需要讨论固定在基底上的球体的光学响应。当基底是折射率相对较低的介质（如石英）时，基底的影响很小，可以讨论孤立球体的响应。然而，当使用金属、高折射率介质或半导体作为基底时，粒子的光学响应会受到基底的很大影响。此时，基底上球体的光学响应与孤立粒子的响应不同。这个问题由 Wind [14] 进行了解析求解，并由 Okamoto [15] 应用于金属表面上的金球体。

考虑一个半径为 $R$、介电常数为 $\epsilon_3$ 的球体，固定在介电常数为 $\epsilon_2$ 的基底上，距离为间隙 $g$，周围介质的介电常数为 $\epsilon_1$，如图 4.3 所示。使用介电常数代替折射率使描述更简单。考虑以球心为原点的球坐标系 $(\rho, \theta, \phi)$，

70 其他形状粒子的解析计算

![](img/6257e3cb567c70d58857dd6a4dda7f8d_82_0.png)

**图 4.3** 用于计算基底上球体光学响应的光学构型。使用以球心为原点的极坐标 ($\rho$, $\theta$, $\phi$)。

其中 $\rho = r/R$。那么，球体表面为 $r = 1$。当施加电场 $E_0$ 时，介质 $i$ 中产生的电势 $V_i$。$\psi_i$ 是通过 $-E_0R$ 归一化的电势。定义 $r_0$ 为 $r_0 = 1 + g/R$。

#### 4.2.1 法向分量

当电场 $E_0$ 垂直于基底表面（沿 $z$ 方向）施加时，考虑多极子后，介质 1-3 中的归一化电势 $\psi$ 表示如下：

$$\begin{aligned}
\psi_1 &= rt + \sum_{j=1}^{\infty} r^{-(j+1)} P_j^0(t) A_{1j} + V_j^0(r, t) A'_{1j} \\
\psi_2 &= \psi'_2 + \alpha rt + \sum_{j=1}^{\infty} r^{-(j+1)} P_j^0(t) A_{2j} \\
\psi_3 &= \sum_{j=1}^{\infty} r^j P_j^0(t) A_{3j}
\end{aligned}$$
(4.6)

$P_j^0(t)$ 是勒让德多项式，我们设 $t = \cos \theta$。

$$\begin{aligned}
A'_{1j} &= \frac{\epsilon_1 - \epsilon_2}{\epsilon_1 + \epsilon_2} (-1)^j A_{1j} \\
A_{2j} &= \frac{2\epsilon_1}{\epsilon_1 + \epsilon_2} A_{1j}
\end{aligned}$$
(4.7) (4.8)

公式 (4.6) 中的 $V_j^0(r, t)$ 可以写成如下形式：

$$V_j^m(r, t) = \frac{P_j^m\left(\frac{rt - 2r_0}{(r^2 - 4rr_0t + 4r_0^2)^{1/2}}\right)}{(r^2 - 4rr_0t + 4r_0^2)^{(j+1)/2}}$$
(4.9)

## 基底上方的球体

这代表了基底中镜像的贡献。$A_{ij}$ 是介质 $i$ 中 $j$ 阶的多极系数。尽管 $\alpha$ 和 $\psi'_2$ 未知，但通过适当的边界条件求解可得：

$$\sum_{j=1}^{\infty} \left( \delta_{ij} + \frac{k(\epsilon_2 - \epsilon_1)(\epsilon_1 - \epsilon_3)}{(\epsilon_2 + \epsilon_1)((k+1)\epsilon_1 + k\epsilon_3)} \frac{(k+j)!}{k!j!(2r_0)^{k+j+1}} \right) A_{1j} = \frac{\epsilon_1 - \epsilon_3}{2\epsilon_1 + \epsilon_3} \delta_{k1}. \tag{4.10}$$

此处，$\delta_{pq}$ 是克罗内克δ函数。这是一个包含无限多个待定系数的联立方程，但在实践中，考虑10-15个待定系数就足够了。从获得的系数 $A_{11}$ 出发，可以使用以下方程得到极化率的垂直分量 $\alpha_z$：

$$\alpha_z = -4\pi\epsilon_1 R^3 A_{11} \tag{4.11}$$

由此，垂直于表面的光电场分量的散射截面 $C_{\text{sca},z}$ 和吸收截面 $C_{\text{abs},z}$ 为：

$$C_{\text{sca},z} = \frac{k^4}{6\pi} |\alpha_z|^2$$
$$C_{\text{abs},z} = k \text{ Im}(\alpha_z). \tag{4.12}$$

此处，$k$ 是光的波数。将其用球体大圆的面积归一化，得到散射效率 $Q_{\text{sca},z}$ 和吸收效率 $Q_{\text{abs},z}$。

#### 4.2.2 面内分量

当电场 $E_0$ 水平（沿 $x$ 或 $y$ 方向）施加于基底表面时产生的势表示如下：

$$\psi_1 = r\sqrt{1-t^2}\cos\phi + \sum_{j=1}^{\infty} r^{-(j+1)} P_j^1(t) B_{1j} \cos\phi + V_j^1(r,t) B'_{1j} \cos\phi$$
$$\psi_2 = \psi'_2 + \beta r\sqrt{1-t^2}\cos\phi + \sum_{j=1}^{\infty} r^{-(j+1)} P_j^1(t) B_{2j} \cos\phi$$
$$\psi_3 = \sum_{j=1}^{\infty} r^j P_j^1(t) \cos\phi B_{3j} \tag{4.13}$$

此处，$P_j^m(t)$ 是连带勒让德多项式，$B_{ij}$ 是介质 $i$ 中 $j$ 阶的多极系数。

$$B'_{1j} = \frac{\epsilon_1 - \epsilon_2}{\epsilon_1 + \epsilon_2} (-1)^{j+1} B_{1j} \tag{4.14}$$
$$B_{2j} = \frac{2\epsilon_1}{\epsilon_1 + \epsilon_2} B_{1j} \tag{4.15}$$

包括 $\beta$ 和 $\psi'_2$ 并求解它们，以及垂直分量，可得：

$$\sum_{j=1}^{\infty} \left( \delta_{ij} + \frac{k(\epsilon_2 - \epsilon_1)(\epsilon_1 - \epsilon_3)}{(\epsilon_2 + \epsilon_1)((k+1)\epsilon_1 + k\epsilon_3)} \frac{(k+j)!}{(k+1)!(j-1)!(2r_0)^{k+j+1}} \right) B_{1j} = \frac{\epsilon_1 - \epsilon_3}{2\epsilon_1 + \epsilon_3} \delta_{k1}. \tag{4.16}$$

利用获得的系数 $B_{11}$，可以得到极化率的面内分量 $\alpha_{\parallel}$，并进而得到散射效率 $Q_{\text{sca},\parallel}$ 和吸收效率 $Q_{\text{abs},\parallel}$。

##### 4.2.2.1 编程

基于上述结果，下面展示了一个计算固定在基底上的球体光学响应的程序示例。预先加载了阶乘函数 `math.factorial`。然而，由于该函数名较长，在第14行将其重新定义为 `kjo`。将方程 (4.10) 和 (4.16) 中要计算的系数分别定义为 `perpen` 和 `parallel` 函数。联立方程中的待定系数数量为 `qq`。此处 `qq = 15`，意味着我们正在求解一个15元线性方程组。待定系数矩阵在第52-70行描述，并在第72和73行使用 `linalg.solve` 求解。

### 程序 4.2

```python
import numpy as np
import scipy as sp
import scipy.special
import math
import cmath
import matplotlib as mpl
import matplotlib.pyplot as plt
from RI import WLx, NumWLx, epAg, epAu, RIAu, RIAg

from scipy import pi,sin,cos,tan,arcsin,exp,linspace,arange,sqrt,zeros,array,matrix,asmatrix,real,imag
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,legend,grid,axis,tight_layout
from scipy.special import factorial

def kjo(k):
    return math.factorial(k)

def perpen(k,j,r0,ep1,ep2,ep3):
    return ((ep2-ep1)*(ep1-ep3)*k*kjo(k+j))/((ep2+ep1)*((k+1)*ep1+k*ep3)*kjo(k)*kjo(j)*(2*r0)**(k+j+1))

def parallel(k,j,r0,ep1,ep2,ep3):
    return ((ep2-ep1)*(ep1-ep3)*k*kjo(k+j))/((ep2+ep1)*((k+1)*ep1+k*ep3)*kjo(k+1)*kjo(j-1)*(2*r0)**(k+j+1))

def uhen(ep1,ep2,ep3):
    return (ep1-ep3)/(2*ep1+ep3)

k0 = 2 * pi / WLx  # 真空波数

qq=15  # 多极阶数
r=50  # 球体半径
gap=1  # 间隙
d=gap+r  # d 参数
r0=d/r # r0 参数

alpha_A=zeros(NumWLx, dtype=complex) # 初始化 A
alpha_B=zeros(NumWLx, dtype=complex) # 初始化 B

ep1=zeros(NumWLx, dtype=complex)
ep2=zeros(NumWLx, dtype=complex)
ep3=zeros(NumWLx, dtype=complex)
al=zeros([NumWLx,qq,qq], dtype=complex)
bl=zeros([NumWLx,qq,qq], dtype=complex)
fl=zeros([NumWLx,qq], dtype=complex)
Xal=zeros([NumWLx,qq], dtype=complex)
Xbl=zeros([NumWLx,qq], dtype=complex)
a11l=zeros([NumWLx,qq], dtype=complex)
b11l=zeros([NumWLx,qq], dtype=complex)

for i in range(NumWLx):
    ep1[i] = 1                     # 环境介电常数
    ep2[i] = epAu[i]   # 球体介电常数
    ep3[i] = epAu[i]   # 基底介电常数
    for k in range(qq):  # A 系数
        for j in range(qq):
            if k==j:
                al[i,k,j]=1+perpen(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])
            else:
                al[i,k,j]=perpen(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])

    for k in range(qq):
        for j in range(qq):
            if k==j:
                bl[i,k,j]=1+parallel(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])
            else:
                bl[i,k,j]=parallel(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])

    for k in range(qq):
        if k==0:
            fl[i,k]=uhen(ep1[i],ep2[i],ep3[i])
        else:
            fl[i,k]=0

    Xal[i]=np.linalg.solve(al[i],fl[i])
    Xbl[i]=np.linalg.solve(bl[i],fl[i])

    alpha_A[i]=-4*pi*r**3*ep1[i]*Xal[i,0]  # 极化率 (垂直)
    alpha_B[i]=-4*pi*r**3*ep1[i]*Xbl[i,0]  # 极化率 (面内)

Csca_A = k0**4/(6*pi)*abs(alpha_A)**2  # 散射截面 (垂直)
Csca_B = k0**4/(6*pi)*abs(alpha_B)**2  # 散射截面 (面内)
Cabs_A = k0*imag(alpha_A) # 吸收截面 (垂直)
Cabs_B = k0*imag(alpha_B) # 吸收截面 (面内)

plt.figure(figsize=(8,6))
plot(WLx,Cabs_A, label=r"$C_{\rm abs}$")
axis([400,700,0,100000])
xlabel(r"wavelength (nm)",fontsize=12)
ylabel(r"$C_{\rm ext}$",fontsize=12)
legend(fontsize=20,loc='lower right')
tight_layout()
show()
```

金球在金基底上的光学构型的计算结果如图4.4所示。球体半径为50 nm，间隙为1 nm。垂直于表面的电场分量的散射效率 $Q_{\text{sca},z}$ 和吸收效率 $Q_{\text{abs},z}$ 如图4.4(a)所示，同时也展示了面内分量的散射效率 $Q_{\text{sca},\parallel}$ 和吸收效率 $Q_{\text{abs},\parallel}$。可以看出，垂直于表面的分量产生了一个向长波长方向移动的峰，该峰大于孤立金粒子的吸收峰。这是球体与基底相互作用的结果。当基底是玻璃等介电材料时，不会发生如此显著的位移。如图4.4(b)所示，面内分量有轻微位移，但位移不大。这表明与基底的相互作用不是很大。

**图 4.4**
基底上球体的计算光学响应。(a) 垂直于表面的光电场分量，以及 (b) 面内光电场分量的散射效率 $Q_{\text{sca},z}$ 和吸收效率 $Q_{\text{abs},z}$。

### 4.3 双球体

图4.5所示的双球体光学响应的计算方法已被提出 [16]，也可以使用方程 (4.10) 和 (4.16) 获得 [14]。这是因为如果基底是理想金属，我们可以将另一个球体视为基底的镜像。注意，在这种情况下，球体之间的间隙为 $2g$。在实际计算中，在方程 (4.10) 和 (4.16) 中，

$$\frac{\epsilon_2 - \epsilon_1}{\epsilon_2 + \epsilon_1} = 1. \tag{4.17}$$

对于面内分量，设

$$\frac{\epsilon_2 - \epsilon_1}{\epsilon_2 + \epsilon_1} = -1 \tag{4.18}$$

**图 4.5**
双球体的光学几何结构。

并进行计算。即，求解以下联立方程以获得适当数量的待定系数，从而得到极化率，并计算散射和吸收截面。

$$\sum_{j=1}^{\infty} \left( \delta_{ij} + \frac{k(\epsilon_1 - \epsilon_3)}{((k+1)\epsilon_1 + k\epsilon_3)} \frac{(k+j)!}{k!j!(2r_0)^{k+j+1}} \right) A_{1j} = \frac{\epsilon_1 - \epsilon_3}{2\epsilon_1 + \epsilon_3} \delta_{k1} \quad (4.19)$$

$$\sum_{j=1}^{\infty} \left( \delta_{ij} - \frac{k(\epsilon_1 - \epsilon_3)}{((k+1)\epsilon_1 + k\epsilon_3)} \frac{(k+j)!}{(k+1)!(j-1)!(2r_0)^{k+j+1}} \right) B_{1j} = \frac{\epsilon_1 - \epsilon_3}{2\epsilon_1 + \epsilon_3} \delta_{k1} \quad (4.20)$$

附录程序 A.3 (Bisphere.py) 中的程序展示了图 4.6 中的计算结果。金球的半径为 50 nm，间隙为 1 nm。在该程序中，间隙的一半被设置为 0.5 nm。此条件可与图 4.4 所示的基底上球体的计算光学响应进行比较。在上述基底上球体的情况下，垂直分量的吸收峰在 635 nm 左右，吸收效率也相当显著。另一方面，在双球体的情况下，垂直分量的吸收峰在 590 nm 左右，其吸收效率略低于基底上的球体。这似乎是因为基底的介电常数具有虚部，导致其相互作用比理想金属更强。例如，当使用银作为基底时，吸收峰出现在 605 nm 左右，介于理想金属和金之间。对于水平分量，其结果与孤立粒子的计算结果差异不大。这可能是由于粒子间的相互作用较弱。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_88_0.png)

**图 4.6**
为金双球体计算的吸收和散射截面。间隙间距设置为 1 nm。

### 4.4 基底上的截断球体

如图 4.7 所示的截断球体的光学响应，也可以通过 Wind 等人 [14] 推导的解析计算获得。设介质 1 为周围介质，介质 2 为基底，介质 3 为截断球体，介质 4 为基底。设 $\epsilon_i(i = 1 \sim 4)$ 为其介电常数。使用球坐标系 $(\rho, \theta, \phi)$。介质 2 和介质 4 相同，即 $\epsilon_2 = \epsilon_4$。截断球体的切割角定义为 $\theta_{\text{sh}}$，如图 4.7 所示。对于球体，$\theta_{\text{sh}} = 180^\circ$；对于半球，$\theta_{\text{sh}} = 90^\circ$。为便于计算，程序定义 $\theta_{\text{a}} = 180^\circ - \theta_{\text{sh}}$。球心到基底表面的距离 $D$ 和 $\rho$ 分别用球半径 $R$ 归一化，即 $r_0 = \cos \theta_{\text{a}} = D/R$ 和 $r = \rho/R$。同时，设 $V_i$ 为施加电场 $E$ 时介质 $i$ 中产生的电势。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_89_0.png)

**图 4.7**
截断球体的光学几何结构。

假设归一化电势 $\psi_i(i = x, y, z)$ 为 $\psi_i = -V_i/(ER)$，则可以使用多极系数 $A_j^q$ 和 $\bar{A}_j^q$，电势可写为

$$\psi_x = r \sin \theta \cos \phi + \sum_{j=1}^{\infty} \frac{A_j^{\parallel} P_j^1(\cos \theta) \cos \phi}{r^{j+1}} + \bar{A}_j^{\parallel} V_j^1(r, \cos \theta) \cos \phi \quad (4.21)$$

$$\psi_y = r \sin \theta \sin \phi + \sum_{j=1}^{\infty} \frac{A_j^{\parallel} P_j^1(\cos \theta) \sin \phi}{r^{j+1}} + \bar{A}_j^{\parallel} V_j^1(r, \cos \theta) \sin \phi \quad (4.22)$$

$$\psi_z = r \cos \theta + \sum_{j=1}^{\infty} \frac{A_j^{\perp} P_j^0(\cos \theta)}{r^{j+1}} + \bar{A}_j^{\perp} V_j^0(r, \cos \theta). \quad (4.23)$$

这里，$P_j^m(\cos \theta)$ 是勒让德函数，$V_j^m(r, \cos \theta)$ 和镜像上的 $W_j^m(r, \cos \theta)$ 分别为

$$V_j^m(r, \cos \theta) = \frac{P_j^m\left(\frac{r \cos \theta - 2r_0}{\sqrt{r^2 - 4rr_0 \cos \theta + 4r_0^2}}\right)}{\left(\sqrt{r^2 - 4rr_0 \cos \theta + 4r_0^2}\right)^{j+1}} \quad (4.24)$$

和

$$W_j^m(r, \cos \theta) = \left( \sqrt{r^2 - 4rr_0 \cos \theta + 4r_0^2} \right)^j P_j^m \left( \frac{r \cos \theta - 2r_0}{\sqrt{r^2 - 4rr_0 \cos \theta + 4r_0^2}} \right)$$

$\bar{A}_j^q$ 与 $A_j^q$ 具有以下关系：

$$\bar{A}_j^z = \frac{\epsilon_1 - \epsilon_2}{\epsilon_1 + \epsilon_2} (-1)^j A_j^z$$
$$\bar{A}_j^{\parallel} = \frac{\epsilon_1 - \epsilon_2}{\epsilon_1 + \epsilon_2} (-1)^{j+1} A_j^{\parallel}.$$

其中 $q = \parallel$ 用于求解多极系数的分量。
多极系数 $A_j^q$ 和 $B_j^q$ 需通过求解以下联立方程获得：

$$\sum_{j=1}^{\infty} (C_{kj}^q A_j^q + D_{kj}^q B_j^q) = E_k^q \quad (k = 1, 2, 3...)$$

$$\sum_{j=1}^{\infty} (F_{kj}^q A_j^q + G_{kj}^q B_j^q) = H_k^q \quad (k = 1, 2, 3...).$$

以下方程给出了垂直偏振联立方程中的各个系数：

$$C_{kj}^z = \frac{4\epsilon_1 \delta_{kj}}{(\epsilon_1 + \epsilon_2)(2k + 1)} - \frac{\epsilon_1 - \epsilon_2}{\epsilon_1 + \epsilon_2} \int_{-1}^{r_0} dt P_k^0(t) \left( P_j^0(t) - (-1)^j V_j^0(1, t) \right)$$
$$D_{kj}^z = -\frac{4\epsilon_3 \delta_{kj}}{(\epsilon_2 + \epsilon_3)(2k + 1)} - \frac{\epsilon_2 - \epsilon_3}{\epsilon_2 + \epsilon_3} \int_{-1}^{r_0} dt P_k^0(t) \left( P_j^0(t) - (-1)^j W_j^0(1, t) \right)$$
$$E_k^z = -\frac{2\epsilon_1 \delta_{k1}}{3\epsilon_2} - \left( 1 - \frac{\epsilon_1}{\epsilon_2} \right) \int_{-1}^{r_0} dt P_k^0(t) (t - r_0)$$
$$F_{kj}^z = -\frac{4\epsilon_1 \epsilon_2 (k + 1) \delta_{kj}}{(\epsilon_1 + \epsilon_2)(2k + 1)} - \frac{\epsilon_1 (\epsilon_1 - \epsilon_2)}{\epsilon_1 + \epsilon_2} \int_{-1}^{r_0} dt P_k^0(t) \left( (j + 1) P_j^0(t) - (-1)^j \left. \frac{\partial V_j^0(r, t)}{\partial r} \right|_{r=1} \right)$$
$$G_{kj}^z = -\frac{4\epsilon_2 \epsilon_3 k \delta_{kj}}{(\epsilon_2 + \epsilon_3)(2k + 1)} + \frac{\epsilon_3 (\epsilon_2 - \epsilon_3)}{\epsilon_2 + \epsilon_3} \int_{-1}^{r_0} dt P_k^0(t) \left( j P_j^0(t) + (-1)^j \left. \frac{\partial W_j^0(r, t)}{\partial r} \right|_{r=1} \right)$$
$$H_k^z = -\frac{2\epsilon_1 \delta_{k1}}{3}.$$

对于面内分量，

$$C_{kj}^{\parallel} = \frac{4\epsilon_1 k(k+1)\delta_{kj}}{(\epsilon_1 + \epsilon_2)(2k+1)} - \frac{\epsilon_1 - \epsilon_2}{\epsilon_1 + \epsilon_2} \int_{-1}^{r_0} dt P_k^1(t)(P_j^1(t) + (-1)^j V_j^1(1, t))$$
$$D_{kj}^{\parallel} = -\frac{4\epsilon_3 k(k+1)\delta_{kj}}{(\epsilon_2 + \epsilon_3)(2k+1)} - \frac{\epsilon_2 - \epsilon_3}{\epsilon_2 + \epsilon_3} \int_{-1}^{r_0} dt P_k^1(t)(P_j^1(t) + (-1)^j W_j^1(1, t))$$
$$E_k^{\parallel} = -\frac{4\delta_{k1}}{3}$$
$$F_{kj}^{\parallel} = -\frac{4\epsilon_1 \epsilon_2 k(k+1)^2 \delta_{kj}}{(\epsilon_1 + \epsilon_2)(2k+1)} - \frac{\epsilon_1(\epsilon_1 - \epsilon_2)}{\epsilon_1 + \epsilon_2} \int_{-1}^{r_0} dt P_k^1(t) \left( (j+1)P_j^1(t) + (-1)^j \frac{\partial V_j^1(r, t)}{\partial r} \bigg|_{r=1} \right)$$
$$G_{kj}^{\parallel} = -\frac{4\epsilon_2 \epsilon_3 k^2(k+1)\delta_{kj}}{(\epsilon_2 + \epsilon_3)(2k+1)} + \frac{\epsilon_3(\epsilon_2 - \epsilon_3)}{\epsilon_2 + \epsilon_3} \int_{-1}^{r_0} dt P_k^1(t) \left( j P_j^1(t) - (-1)^j \frac{\partial W_j^1(r, t)}{\partial r} \bigg|_{r=1} \right)$$
$$H_{\parallel} = -\frac{4\epsilon_2 \delta_{k1}}{3} - (\epsilon_1 - \epsilon_2) \int_{-1}^{r_0} dt P_k^1(t) P_1^1(t). \quad (4.31)$$

附录中的程序 8.4 旨在计算这些系数。各种形状截断球体的吸收效率谱结果如图 4.8 [17] 所示。在图 4.8(a) 所示的 $\theta_a = 0^\circ$ 情况下，垂直于表面的光的电场吸收效率 $Q_{\text{abs},z}$ 和表面面内方向电场的吸收效率 $Q_{\text{abs},\parallel}$ 与球体的情况几乎相同。微小的差异是由于基底的影响。由于面内分量对形状敏感，因此可以通过测量垂直入射下的吸收光谱来确定截断球体的近似形状。与截面透射电子显微镜图像相比，已报道了良好的一致性 [18]。

接下来，图 4.9 显示了具有不同折射率的基底上截断球体的吸收效率谱。这里考虑了一个半球（$\theta_{sh} = 90^\circ$）。随着基底折射率的增加，$Q_{\text{abs},\parallel}$ 显著向长波长方向移动，从而提高了效率。另一方面，平面法线方向光的电场吸收效率 $Q_{\text{abs},z}$ 的峰位变化不大，并且随着折射率的增加，吸收效率反而降低。这可以认为是由于基底的镜像效应。半球形结构的岛状蒸发薄膜可用作高灵敏度折射率和生物分子的传感器。

**其他形状粒子的解析计算**

![](img/6257e3cb567c70d58857dd6a4dda7f8d_92_0.png)

**图 4.8** 不同几何形状的切割球体计算吸收效率谱比较。(a) $\theta_{\mathrm{a}} = 0^{\circ}$（球体），(b) $\theta_{\mathrm{a}} = 30^{\circ}$，(c) $\theta_{\mathrm{a}} = 60^{\circ}$，以及 (d) $\theta_{\mathrm{a}} = 180^{\circ}$（半球）。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_93_0.png)

**图 4.9** 计算的切割球体吸收效率谱，按基底折射率 $n_2$ 进行比较。(a) $n_2 = 1.0$，(b) $n_2 = 1.5$，(c) $n_2 = 2.0$，以及 (d) $n_2 = 2.5$。

## 5 严格耦合波分析：RCWA

严格耦合波分析（RCWA）方法被提出用于分析衍射光栅的光学特性。早期，对于金属光栅中的TM偏振，存在计算不稳定和收敛缓慢的问题，但这两个问题都已得到解决，RCWA 现已成为最广泛使用的衍射光栅分析方法。

### 5.1 引言

严格耦合波分析（RCWA）方法由 Moharam 和 Gaylord [19, 20, 21, 22] 提出。RCWA 方法的基本思想与多层膜的传输矩阵法相同。首先，将光栅分成多层，如图 5.1 所示，并用阶梯形状进行近似。在此示例中，各层被划分得厚度相等，但各层的厚度不必相同。在每一层内，介电常数在 $z$ 方向上被假定为均匀的，仅在 $x$ 方向上被调制。第 $l$ 层的介电常数分布表示为 $\varepsilon^{(l)}(x)$。如果光栅的周期为 $\Lambda$，则 $\varepsilon^{(l)}(x+\Lambda) = \varepsilon^{(l)}(x)$。第 0 层对应透射侧，第 $L$ 层对应入射侧。第 $L$ 层的介电常数必须是均匀的。RCWA 方法将每一层中的光波描述为本征模的叠加，并确定光波的振幅，以满足相邻层之间的边界条件。图 5.1 中的向量 $\boldsymbol{u}^{(l)}$ 和 $\boldsymbol{d}^{(l)}$ 是系数向量，分别给出第 $l$ 层中沿 $+z$ 和 $-z$ 方向传播的每个本征模的振幅。第 $l$ 层的厚度为 $h^{(l)}$。与多层膜情况的不同之处在于，由于衍射光的存在，波数的切向分量不是一个标量值，而是一个向量，其元素是入射光波数加上晶格向量的整数倍。换句话说，如果入射光的面内波数为 $k_{x0}$，则衍射光的波数为

$k_{xm} = k_{x0} + mK,$

![](img/6257e3cb567c70d58857dd6a4dda7f8d_95_0.png)

**图 5.1** RCWA 方法中的几何建模。任意形状的周期性结构被分成多层。在将结构分层时，每一层在 z 方向上应是均匀的。图中各层厚度相等，但并非必须如此。

$$K = \frac{2\pi}{\Lambda},$$ (5.2)

其中 $K$ 是光栅常数，$m$ 是衍射级次。

#### 5.1.1 TE 偏振

首先，考虑 TE 偏振的情况。在这种情况下，只需考虑电场的 $y$ 分量 $E_y$。电场的其他分量为零，即 $E_x = E_z = 0$。考虑介电常数周期性变化的光栅区域中的电场。第 $l$ 层中的电场也是周期性的，可以写成如下形式

$$E_y^{(l)} = \sum_m S_{ym}^{(l)}(z) \exp(ik_{xm}x),$$ (5.3)

其中 $z$ 坐标的原点是每一层的下界面。仅对于第 0 层，$z = 0$ 取在上界面。这里，我们得到角频率为 $\omega$ 的 TE 偏振的波动方程。根据法拉第方程，

$$\boldsymbol{H} = \left( \frac{i}{\omega\mu_0} \right) \nabla \times \boldsymbol{E},$$ (5.4)

$$\frac{\partial E_y^{(l)}}{\partial z} = i\omega\mu_0 H_x^{(l)},$$ (5.5)

以及

$$\frac{\partial E_y^{(l)}}{\partial x} = -i\omega\mu_0 H_z^{(l)}$$ (5.6)

被得到。同时，根据安培方程，

$$\boldsymbol{E} = \left[ \frac{-i}{\omega\varepsilon_0\varepsilon(x)} \right] \nabla \times \boldsymbol{H},$$ (5.7)

$$\frac{\partial H_x^{(l)}}{\partial z} - \frac{\partial H_z^{(l)}}{\partial x} = i\omega\varepsilon_0\varepsilon^{(l)}(x)E_y^{(l)}$$ (5.8)

被得到。将方程 (5.5) 和 (5.6) 分别对 $z$ 和 $x$ 求导，并代入方程 (5.8)，

$$\frac{1}{i\omega\mu_0} \frac{\partial^2 E_y^{(l)}}{\partial z^2} + \frac{1}{i\omega\mu_0} \frac{\partial^2 E_y^{(l)}}{\partial x^2} = i\omega\varepsilon_0\varepsilon^{(l)}(x)E_y^{(l)}$$ (5.9)

被得到。这里，利用光在真空中传播的波数 $k_0 = \sqrt{\varepsilon_0\mu_0}\omega$，TE 偏振的波动方程被重写为

$$\frac{\partial^2 E_y^{(l)}}{\partial z^2} + \frac{\partial^2 E_y^{(l)}}{\partial x^2} = -k_0^2\varepsilon^{(l)}(x)E_y^{(l)}.$$ (5.10)

接下来，我们用傅里叶级数表示介电常数 $\varepsilon^{(l)}(x)$，

$$\varepsilon^{(l)}(x) = \sum_p \varepsilon_p^{(l)} \exp(ipKx).$$ (5.11)

将方程 (5.3) 和 (5.11) 代入方程 (5.10)，我们得到

$$\sum_m \frac{\partial^2 S_{ym}^{(l)}(z)}{\partial z^2} \exp(ik_{xm}) =$$ (5.12)

$$\sum_m k_{xm}^2 S_{ym}^{(l)}(z) \exp(ik_{xm}) - k_0^2 \sum_p \sum_m \varepsilon_{m-p}^{(l)} S_{yp}^{(l)}(z) \exp(ik_{xm}).$$

因此，

$$\frac{\partial^2 S_{ym}^{(l)}(z)}{\partial z^2} = k_{xm}^2 S_{ym}^{(l)}(z) - k_0^2 \sum_p \varepsilon_{m-p}^{(l)} S_{yp}^{(l)}(z).$$ (5.13)

如果写成矩阵形式，我们得到

$$\frac{\partial^2 \boldsymbol{S}_y^{(l)}}{\partial z^2} = k_0^2 \left( \mathbf{K}_x^2 - \mathbf{E}^{(l)} \right) \boldsymbol{S}_y^{(l)},$$ (5.14)

其中 $\mathbf{K}_x$ 是一个对角矩阵，其元素为 $k_{xm}/k_0$。矩阵 $\mathbf{E}^{(l)}$ 是一个 Toeplitz 矩阵，其元素为 $\varepsilon_{(m-p)}^{(l)}$，即

$$\mathbf{E}^{(l)} = \begin{bmatrix} \varepsilon_0^{(l)} & \varepsilon_{-1}^{(l)} & \varepsilon_{-2}^{(l)} & \cdots \\ \varepsilon_1^{(l)} & \varepsilon_0^{(l)} & \varepsilon_{-1}^{(l)} & \cdots \\ \varepsilon_2^{(l)} & \varepsilon_1^{(l)} & \varepsilon_0^{(l)} & \cdots \\ \vdots & \vdots & \vdots & \ddots \end{bmatrix} . \tag{5.15}$$

方程 5.14 的解表示为

$$S_{ym}^{(l)}(z) = \sum_{j=1}^{\infty} w_{mj}^{(l)} \left[ u_j^{(l)} \exp(ik_{zj}^{(l)} z) + d_j^{(l)} \exp(-ik_{zj}^{(l)} z) \right] , \tag{5.16}$$

其中 $-\left[k_{zj}^{(l)}\right]^2$ 和 $w_{mj}^{(l)}$ 分别是矩阵 $k_0^2(\mathbf{K}_x^2 - \mathbf{E}^{(l)})$ 的特征值和特征向量的元素。需要注意的是，$j$ 并不对应衍射级次，而仅仅对应特征值的阶数。量 $k_{zj}^{(l)}$ 对应于波数的 $z$ 分量，通过取矩阵 $k_0^2(\mathbf{K}_x^2 - \mathbf{E}^{(l)})$ 特征值的相反数并对其开平方根得到。如果 $k_{zj}^{(l)}$ 是复数，我们必须取满足 $\mathrm{Im}\left[k_{zj}^{(l)}\right] \geq 0$ 的平方根。这意味着我们采用指数衰减的倏逝波。然而，即使在介质的介电常数没有虚部的情况下，在实际计算中也必须小心。在这种情况下，所有特征值都是实数。因此，它们的平方根是实数或纯虚数。然而，即使特征值是实数（对应于传播光），由于计算精度不高，也可能包含一个不为零的微小虚部。结果，平方根也包含非零的虚部。当使用本应为零的虚部符号来确定平方根的符号时，就会出现问题。这个问题的解决方案是同时使用平方根的实部。换句话说，符号应取为 $\mathrm{Re}\left[k_{zj}^{(l)}\right] + \mathrm{Im}\left[k_{zj}^{(l)}\right] \geq 0$。但是，如果介电常数有虚部，则必须使用上述 $\mathrm{Im}\left[k_{zj}^{(l)}\right] \geq 0$ 条件。

系数 $u_j^{(l)}$ 和 $d_j^{(l)}$ 由边界条件确定。磁场的切向分量 $H_x$ 对于边界条件也是必要的。假设磁场 $H_x$ 可以写成如下形式，

$$H_x^{(l)} = \left(\frac{\varepsilon_0}{\mu_0}\right)^{1/2} \sum_m U_{xm}^{(l)}(z) \exp(ik_{xm}x). \tag{5.17}$$

将方程 (5.16) 和 (5.17) 代入方程 (5.5)，

$$U_{xm}^{(l)}(z) = \sum_{j=1}^{\infty} v_{mj}^{(l)} \left[ u_j^{(l)} \exp(ik_{zj}^{(l)} z) - d_j^{(l)} \exp(-ik_{zj}^{(l)} z) \right] \tag{5.18}$$可得，其中

$$v_{mj}^{(l)} = -\frac{1}{k_0} k_{zj}^{(l)} w_{mj}^{(l)}.$$

以矩阵形式表示，

$$\mathbf{V}^{(l)} = -\frac{1}{k_0} \mathbf{W}^{(l)} \mathbf{Q}^{(l)},$$

其中 $\mathbf{V}^{(l)}$ 和 $\mathbf{W}^{(l)}$ 是矩阵，其元素分别为 $v_{mj}^{(l)}$ 和 $w_{mj}^{(l)}$，而 $\mathbf{Q}^{(l)}$ 是一个对角矩阵，其元素为 $k_{zj}^{(l)}$。

以矩阵形式表示，方程 (5.16) 和 (5.18) 为

$$\mathbf{S}_y^{(l)}(z) = \mathbf{W}^{(l)} \left[ \begin{array}{cc} \phi_+^{(l)}(z) & \phi_-^{(l)}(z) \end{array} \right] \left[ \begin{array}{c} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{array} \right],$$

以及

$$\mathbf{U}_x^{(l)}(z) = \mathbf{V}^{(l)} \left[ \begin{array}{cc} \phi_+^{(l)}(z) & -\phi_-^{(l)}(z) \end{array} \right] \left[ \begin{array}{c} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{array} \right],$$

其中 $\phi_{\pm}^{(l)}(z)$ 是一个对角矩阵，其元素为 $\exp(\pm i k_{zj}^{(l)} z)$。方程 (5.21) 和 (5.22) 可以合并为一个：

$$\left[ \begin{array}{c} \mathbf{S}_y^{(l)}(z) \\ \mathbf{U}_x^{(l)}(z) \end{array} \right] = \left[ \begin{array}{cc} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & -\mathbf{V}^{(l)} \end{array} \right] \left[ \begin{array}{cc} \phi_+^{(l)}(z) & \mathbf{O} \\ \mathbf{O} & \phi_-^{(l)}(z) \end{array} \right] \left[ \begin{array}{c} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{array} \right],$$

其中 $\mathbf{O}$ 是所有元素均为零的零矩阵。由于层 $l$ 和 $l+1$ 之间的边界条件由下式给出

$$\left[ \begin{array}{c} \mathbf{S}_y^{(l+1)}(0) \\ \mathbf{U}_x^{(l+1)}(0) \end{array} \right] = \left[ \begin{array}{c} \mathbf{S}_y^{(l)}(h^{(l)}) \\ \mathbf{U}_x^{(l)}(h^{(l)}) \end{array} \right],$$

因此，

$$\left[ \begin{array}{cc} \mathbf{W}^{(l+1)} & \mathbf{W}^{(l+1)} \\ \mathbf{V}^{(l+1)} & -\mathbf{V}^{(l+1)} \end{array} \right] \left[ \begin{array}{c} \mathbf{u}^{(l+1)} \\ \mathbf{d}^{(l+1)} \end{array} \right] = \left[ \begin{array}{cc} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & -\mathbf{V}^{(l)} \end{array} \right] \left[ \begin{array}{cc} \mathbf{\Phi}_+^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_-^{(l)} \end{array} \right] \left[ \begin{array}{c} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{array} \right],$$

其中 $\mathbf{\Phi}_{\pm}^{(l)} = \phi_{\pm}^{(l)}(h^{(l)})$。这就是边界条件的最终形式。

#### 5.1.2 TM 偏振

让我们考虑 TM 偏振的情况。在这种情况下，我们只需要考虑磁场的 $y$ 分量 $H_y$。光栅区域中的磁场可以写成如下形式：

$$H_y^{(l)} = \sum_m U_{ym}^{(l)}(z) \exp(i k_{xm} x).$$

接下来，我们考虑 TM 偏振的波动方程。由方程 (5.7)，

$$\frac{\partial H_y^{(l)}}{\partial z} = -i\omega\varepsilon_0\varepsilon(x)E_x^{(l)}.$$

因此，

$$\sum_{p} \tilde{\varepsilon}_{m-p}^{(l)} \frac{\partial^2 U_{yp}^{(l)}(z)}{\partial z^2} = \sum_{p} \tilde{\varepsilon}_{m-p}^{(l)} k_{xp} k_{xm} U_{yp}^{(l)}(z) - k_0^2 U_{ym}^{(l)}(z) \qquad (5.35)$$

得以成立。以矩阵形式表示，可得

$$\frac{\partial^2 \mathbf{U}_y^{(l)}}{\partial z^2} = k_0^2 \mathbf{A}^{(l)-1} \left( \mathbf{K}_x \mathbf{A}^{(l)} \mathbf{K}_x - \mathbf{I} \right) \mathbf{U}_y^{(l)}, \qquad (5.36)$$

其中 $\mathbf{A}^{(l)}$ 是 $\tilde{\varepsilon}_p^{(l)}$ 的 Toeplitz 矩阵，$\mathbf{I}$ 是单位矩阵。另一方面，如果我们从方程 (5.30) 开始傅里叶级数表示，则得到

$$\frac{\partial^2 \mathbf{U}_y^{(l)}}{\partial z^2} = k_0^2 \mathbf{E}^{(l)} \left( \mathbf{K}_x \mathbf{A}^{(l)} \mathbf{K}_x - \mathbf{I} \right) \mathbf{U}_y^{(l)}, \qquad (5.37)$$

其形式与方程 (5.36) 不同。

Moharam 在与 Li [23] 的私人通信中指出，方程 (5.36) 右侧括号中的 $\mathbf{A}^{(l)}$ 最好替换为 $\mathbf{E}^{(l)-1}$。事实上，Moharam 等人 [24] 采用了以下方程：

$$\frac{\partial^2 \mathbf{U}_y^{(l)}}{\partial z^2} = k_0^2 \mathbf{E}^{(l)} \left( \mathbf{K}_x \mathbf{E}^{(l)-1} \mathbf{K}_x - \mathbf{I} \right) \mathbf{U}_y^{(l)}. \qquad (5.38)$$

然而，其原因并未说明。即使使用了这个公式，问题依然存在。在金属光栅的 TM 极化情况下，其收敛速度比 TE 极化情况慢 [22, 23]。

后来，Granet 和 Guizal [25] 以及 Lalanne [26] 发现，将方程 (5.36) 括号中的 $\mathbf{A}^{(l)}$ 替换为 $\mathbf{E}^{(l)-1}$ 可以获得更好的结果。换句话说，

$$\frac{\partial^2 \mathbf{U}_y^{(l)}}{\partial z^2} = k_0^2 \mathbf{A}^{(l)-1} \left( \mathbf{K}_x \mathbf{E}^{(l)-1} \mathbf{K}_x - \mathbf{I} \right) \mathbf{U}_y^{(l)}. \qquad (5.39)$$

使用此方程，对于 TM 极化，可以获得与 TE 极化相同阶数的解收敛性。然而，这个方程是凭经验得到的，没有给出数学证明。随后，Li [27] 给出了方程 (5.39) 的理论基础。详细内容将在下一节讨论。另一方面，如果层厚度与波长相比非常薄，则方程 (5.37) 的收敛速度更快 [28]。Popov 等人 [29] 详细讨论了其原因。

方程 (5.39) 的解表示为

$$U_{ym}^{(l)}(z) = \sum_{j=1}^{\infty} w_{mj}^{(l)} \left[ u_j^{(l)} \exp(ik_{zj}^{(l)} z) + d_j^{(l)} \exp(-ik_{zj}^{(l)} z) \right], \qquad (5.40)$$

其中 $-\left[k_{zj}^{(l)}\right]^{2}$ 和 $w_{mj}^{(l)}$ 分别是矩阵 $k_{0}^{2}\mathbf{A}^{(l)-1}\left(\mathbf{K}_{x}\mathbf{E}^{(l)-1}\mathbf{K}_{x}-\mathbf{I}\right)$ 的特征值和特征向量的元素。这里，必须满足 $\mathrm{Im}\left[k_{zj}^{(l)}\right] \geq 0$。

接下来，让我们考虑层与层之间的边界条件。假设光栅区域中电场的切向分量 $E_{x}$ 可以写成以下形式。

$$E_{x}^{(l)}=\left(\frac{\mu_{0}}{\varepsilon_{0}}\right)^{1 / 2} \sum_{m} S_{xj}^{(l)}(z) \exp \left(i k_{x m} x\right). \tag{5.41}$$

将方程 (5.26)、(5.32) 和 (5.41) 代入方程 (5.27) 并重新整理，我们得到

$$\sum_{m} S_{x m}^{(l)}(z) \exp \left(i k_{x m} x\right)=\frac{1}{i k_{0}} \sum_{p} \sum_{m} \tilde{\varepsilon}_{m-p}^{(l)} \frac{\partial U_{y p}^{(l)}(z)}{\partial z} \exp \left(i k_{x m} x\right), \tag{5.42}$$

然后

$$S_{x m}^{(l)}(z)=\frac{1}{i k_{0}} \sum_{p} \tilde{\varepsilon}_{m-p}^{(l)} \frac{\partial U_{y p}^{(l)}(z)}{\partial z}. \tag{5.43}$$

将方程 (5.40) 代入此方程，得到

$$S_{x m}^{(l)}(z)=\frac{1}{k_{0}} \sum_{p} \tilde{\varepsilon}_{m-p}^{(l)} \sum_{j=1}^{\infty} k_{z j}^{(l)} w_{p j}^{(l)}\left[u_{j}^{(l)} \exp \left(i k_{z j}^{(l)} z\right)-d_{j}^{(l)} \exp \left(-i k_{z j}^{(l)} z\right)\right] \tag{5.44}$$

$$S_{x m}^{(l)}(z)=\sum_{j=1}^{\infty} v_{m j}^{(l)}\left[u_{j}^{(l)} \exp \left(i k_{z j}^{(l)} z\right)-d_{j}^{(l)} \exp \left(-i k_{z j}^{(l)} z\right)\right], \tag{5.45}$$

其中

$$v_{m j}^{(l)}=\frac{1}{k_{0}} \sum_{p} \tilde{\varepsilon}_{m-p}^{(l)} k_{z j}^{(l)} w_{p j}^{(l)}. \tag{5.46}$$

以矩阵形式表示，

$$\mathbf{V}^{(l)}=\frac{1}{k_{0}} \mathbf{A}^{(l)} \mathbf{Q}^{(l)} \mathbf{W}^{(l)}. \tag{5.47}$$

将方程 (5.40) 和 (5.45) 结合成矩阵形式，我们得到

$$\left[\begin{array}{c}\boldsymbol{U}_{y}^{(l)} \\ \boldsymbol{S}_{x}^{(l)}\end{array}\right]=\left[\begin{array}{cc}\mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & -\mathbf{V}^{(l)}\end{array}\right]\left[\begin{array}{cc}\boldsymbol{\phi}_{+}^{(l)}(z) & \mathbf{O} \\ \mathbf{O} & \boldsymbol{\phi}_{-}^{(l)}(z)\end{array}\right]\left[\begin{array}{c}\boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(l)}\end{array}\right]. \tag{5.48}$$

使用此方程，层 $l$ 和层 $l+1$ 之间界面的边界条件由下式给出

$$\left[\begin{array}{cc}\mathbf{W}^{(l+1)} & \mathbf{W}^{(l+1)} \\ \mathbf{V}^{(l+1)} & -\mathbf{V}^{(l+1)}\end{array}\right]\left[\begin{array}{c}\boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)}\end{array}\right]=\left[\begin{array}{cc}\mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & -\mathbf{V}^{(l)}\end{array}\right]\left[\begin{array}{cc}\boldsymbol{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \boldsymbol{\Phi}_{-}^{(l)}\end{array}\right]\left[\begin{array}{c}\boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(l)}\end{array}\right]. \tag{5.49}$$

此方程的形式与方程 (5.25) 相同。但请注意，与 TE 极化情况相比，$\boldsymbol{U}$ 和 $\boldsymbol{S}$ 的顺序被交换了。

此外，还可以获得 $z$ 方向的电场分量。该分量也可以用相同的方式写为

$$E_z^{(l)} = \left(\frac{\mu_0}{\varepsilon_0}\right)^{1/2} \sum_m S_{zm}^{(l)}(z) \exp(ik_{xm}x). \tag{5.50}$$

将方程 (5.50) 代入方程 (5.28)，我们得到

$$\sum_m S_{zm}^{(l)}(z) \exp(ik_{xm}x) = -\frac{1}{k_0} \sum_p \sum_m \hat{\varepsilon}_{m-p}^{(l)} k_{xp} U_{yp}^{(l)}(z) \exp(ik_{xm}x), \tag{5.51}$$

然后

$$S_{zm}^{(l)}(z) = \sum_p \hat{\varepsilon}_{m-p}^{(l)} k_{xp} U_{yp}^{(l)}(z). \tag{5.52}$$

#### 5.1.3 正确的傅里叶级数

方程 (5.39) 的理论基础由 Li [27] 给出。问题在于找到由两个周期函数 $f(s)$ 和 $g(x)$ 的乘积给出的周期函数 $h(x)$ 的正确傅里叶级数，

$$h(x) = f(x)g(x). \tag{5.53}$$

设 $f_m$ 和 $g_m$ 分别为 $f(x)$ 和 $g(x)$ 的傅里叶系数。$h(x)$ 的傅里叶系数 $h_m$ 通常使用 Laurent 规则（卷积定理的傅里叶级数版本）表示如下。傅里叶系数 $h_n$ 由下式给出

$$h_n = \sum_{m=-\infty}^{\infty} f_{m-n} g_m = \sum_{m=-\infty}^{\infty} g_{m-n} f_m. \tag{5.54}$$

当级数无限延续时，此公式总是给出正确的结果。然而，在实际计算中，$m$ 必须截断到有限值。如果 $f(x)$ 和 $g(x)$ 都是分段连续的周期函数，并且不连续点的位置不重合，

$$h_n = \sum_{m=-M}^{M} f_{m-n} g_m \tag{5.55}$$

是正确的。

当 $f(x)$ 和 $g(x)$ 在同一位置不连续时，问题就出现了。在这种情况下，通常没有正确表示系数的方法 [27]。然而，在 RCWA 方法中存在一种特殊情况，即 $f(x)$ 和 $g(x)$ 在同一位置不连续，但乘积 $h(x) = f(x)g(x)$ 是连续的。在这种情况下，方程 (5.55) 不是正确答案。Nevière 和 Popov [30] 给出了一个易于理解的例子。如图 5.2 所示，我们考虑两个函数

$$f(x) = \begin{cases} 0.5 & (-d/2 \le x < 0) \\ 2 & (0 \le x < d/2) \end{cases} \tag{5.56}$$

和

$$g(x) = \begin{cases} 2 & (-d/2 \le x < 0) \\ 0.5 & (0 \le x < d/2) \end{cases}. \tag{5.57}$$

在这种情况下，两个函数的乘积 $h(x) = f(x)g(x) = 1$ 在整个区域是连续的。傅里叶系数的零阶项均为

$$f_0 = g_0 = 1.25. \tag{5.58}$$

因此，两个函数的乘积为

$$f_0 g_0 = 1.5625. \tag{5.59}$$

另一方面，

$$h_0 = [fg]_0 = 1. \tag{5.60}$$

因此，截断到零阶的级数会导致较大的误差。另一方面，取 $f(x)$ 的倒数（等于 $g(x)$）并计算其傅里叶级数，我们得到

$$\left[\frac{1}{f}\right]_0 = 1.25. \tag{5.61}$$

进一步，使用其倒数，我们得到

$$\left[\frac{1}{f}\right]_0^{-1} g_0 = 1, \tag{5.62}$$

这与 $h_0$ 一致。

由上述类比可知，若 $f(x)$ 与 $g(x)$ 在相同位置不连续但其乘积连续，则正确的傅里叶级数表示为 [27]

$$h_n = \sum_{m=-M}^{M} \left[ \frac{1}{f} \right]_{n-m}^{-1} g_m. \qquad (5.63)$$

现在，让我们考察在TM极化情况下，两个此类互补函数的乘积出现在本征方程中的位置。其一是式 (5.27) 中的 $\varepsilon E_x$，对应于 $D_x$，在 $x$ 方向连续。其二是式 (5.30) 中的 $(1/\varepsilon)(\partial H_y/\partial x)$，对应于 $E_z$，如式 (5.28) 所示，其在 $x$ 方向同样连续。考虑这些因素后，傅里叶级数表示的结果即为式 (5.39)。

### 5.2 S（散射）矩阵法

利用式 (5.25) 和 (5.49) 中的边界条件，T（透射）矩阵法（如同在多层膜情况中）提供了入射光、反射衍射光和透射衍射光之间的关系。然而，尽管这在数学上是正确的，但在进行实际计算时，当光栅凹槽（层厚度）较深时，可能会出现不稳定性问题。这是由于计算中存在指数增长的倏逝场。S（散射）矩阵法 [27, 31] 仅处理指数衰减的倏逝波，因此不会引起此类不稳定性。Moharam 等人 [32] 提出了另一种使用增强透射矩阵的稳定方法。此处将描述 S 矩阵法。

#### 5.2.1 T 矩阵、S 矩阵和 R 矩阵

![](img/6257e3cb567c70d58857dd6a4dda7f8d_104_0.png)

**图 5.3** 系统（四端口电路）的响应。

表示图 5.3 所示系统（四端口电路）响应的典型矩阵是 T 矩阵和 S 矩阵。T 矩阵 $\mathbf{T}$ 定义为

$$\begin{bmatrix} a_2 \\ b_2 \end{bmatrix} = \mathbf{T} \begin{bmatrix} a_1 \\ b_1 \end{bmatrix}.$$

如果我们将图 5.3 的左侧视为输入，右侧视为输出，这个方程很容易理解。但是，如果考虑箭头的方向，就难以理解了。另一方面，S 矩阵 $\mathbf{S}$ 定义为

$$\begin{bmatrix} a_2 \\ b_1 \end{bmatrix} = \mathbf{S} \begin{bmatrix} a_1 \\ b_2 \end{bmatrix}.$$

指向系统的箭头是输入，远离系统的箭头是输出。这是一个易于理解的物理图像。实际上，S 矩阵的元素写为

$$\begin{bmatrix} a_2 \\ b_1 \end{bmatrix} = \begin{bmatrix} t_{21} & r_{22} \\ r_{11} & t_{12} \end{bmatrix} \begin{bmatrix} a_1 \\ b_2 \end{bmatrix},$$

其中 $t$ 对应透射系数，$r$ 对应反射系数。在实际系统中，输入和输出通常是向量而非标量。在这种情况下，$t$ 是透射矩阵，$r$ 是反射矩阵。

顺便提一下，在 Li 关于 RCWA 方法的早期论文 [33] 中，他误将“S 矩阵”写成了“R 矩阵”。R 矩阵是电抗矩阵，它给出 $E$ 和 $H$ 之间的关系，如下式所示 [27]

$$\begin{bmatrix} E_1 \\ E_2 \end{bmatrix} = \mathbf{R} \begin{bmatrix} H_1 \\ H_2 \end{bmatrix}.$$

#### 5.2.2 S 矩阵法

如前节所示，整个系统的 T 矩阵可以通过相邻层 T 矩阵的乘积轻松获得。然而，在 S 矩阵法中，整个系统的 S 矩阵并非如此容易获得。必须使用以下递推关系来获得整个系统的 S 矩阵。

从第 0 层到第 $l$ 层的 S 矩阵，记为 $\mathbf{S}^{0=l}$，定义为

$$\begin{bmatrix} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(0)} \end{bmatrix} = \mathbf{S}^{0=l} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0=l} & \mathbf{R}_{ud}^{0=l} \\ \mathbf{R}_{du}^{0=l} & \mathbf{T}_{dd}^{0=l} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(l)} \end{bmatrix}.$$

类似地，从第 0 层到第 $l+1$ 层的 S 矩阵 $\mathbf{S}^{0=l+1}$ 定义为

$$\begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(0)} \end{bmatrix} = \mathbf{S}^{0=l+1} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0=l+1} & \mathbf{R}_{ud}^{0=l+1} \\ \mathbf{R}_{du}^{0=l+1} & \mathbf{T}_{dd}^{0=l+1} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix}.$$

问题在于找到从 $\mathbf{S}^{0=l}$ 推导出 $\mathbf{S}^{0=l+1}$ 的递推方程，换句话说，用 $\mathbf{T}_{uu}^{0=l}$、$\mathbf{R}_{ud}^{0=l}$、$\mathbf{R}_{du}^{0=l}$ 和 $\mathbf{T}_{dd}^{0=l}$ 表示 $\mathbf{T}_{uu}^{0=l+1}$、$\mathbf{R}_{ud}^{0=l+1}$、$\mathbf{R}_{du}^{0=l+1}$ 和 $\mathbf{T}_{dd}^{0=l+1}$。为了解决这个问题，我们为两个相邻层引入两个新的 S 矩阵。其一是界面 S 矩阵 $\mathbf{s}^{(l)}$，定义为（见图 5.4）

$$\left[\begin{array}{c}\mathbf{u}^{(l+1)}\\\tilde{\mathbf{d}}^{(l)}\end{array}\right]=\mathbf{s}^{(l)}\left[\begin{array}{c}\tilde{\mathbf{u}}^{(l)}\\\mathbf{d}^{(l+1)}\end{array}\right],$$
(5.70)

其中 $\tilde{\mathbf{u}}^{(l)}$ 和 $\tilde{\mathbf{d}}^{(l)}$ 是在第 $l$ 层上界面位置定义的系数向量。$\tilde{\mathbf{u}}$ 和 $\tilde{\mathbf{d}}$ 之间的关系如下，使用表示层内传播的矩阵

$$\left[\begin{array}{c}\tilde{\mathbf{u}}^{(l)}\\\tilde{\mathbf{d}}^{(l)}\end{array}\right]=\left[\begin{array}{cc}\mathbf{\Phi}_{+}^{(l)}&\mathbf{O}\\\mathbf{O}&\mathbf{\Phi}_{-}^{(l)}\end{array}\right]\left[\begin{array}{c}\mathbf{u}^{(l)}\\\mathbf{d}^{(l)}\end{array}\right].$$
(5.71)

其二是层 S 矩阵 $\tilde{\mathbf{s}}^{(l)}$，定义为

$$\left[\begin{array}{c}\mathbf{u}^{(l+1)}\\\mathbf{d}^{(l)}\end{array}\right]=\tilde{\mathbf{s}}^{(l)}\left[\begin{array}{c}\mathbf{u}^{(l)}\\\mathbf{d}^{(l+1)}\end{array}\right]=\left[\begin{array}{cc}\tilde{\mathbf{t}}_{uu}^{(l)}&\tilde{\mathbf{r}}_{ud}^{(l)}\\\tilde{\mathbf{r}}_{du}^{(l)}&\tilde{\mathbf{t}}_{dd}^{(l)}\end{array}\right]\left[\begin{array}{c}\mathbf{u}^{(l)}\\\mathbf{d}^{(l+1)}\end{array}\right].$$
(5.72)

将式 (5.71) 代入式 (5.70)，我们得到

$$\left[\begin{array}{c}\mathbf{u}^{(l+1)}\\\mathbf{\Phi}_{-}^{(l)}\mathbf{d}^{(l)}\end{array}\right]=\mathbf{s}^{(l)}\left[\begin{array}{c}\mathbf{\Phi}_{+}^{(l)}\mathbf{u}^{(l)}\\\mathbf{d}^{(l+1)}\end{array}\right],$$
(5.73)

$$\left[\begin{array}{cc}\mathbf{I}&\mathbf{O}\\\mathbf{O}&\mathbf{\Phi}_{-}^{(l)}\end{array}\right]\left[\begin{array}{c}\mathbf{u}^{(l+1)}\\\mathbf{d}^{(l)}\end{array}\right]=\mathbf{s}^{(l)}\left[\begin{array}{cc}\mathbf{\Phi}_{+}^{(l)}&\mathbf{O}\\\mathbf{O}&\mathbf{I}\end{array}\right]\left[\begin{array}{c}\mathbf{u}^{(l)}\\\mathbf{d}^{(l+1)}\end{array}\right],$$
(5.74)

$$\left[\begin{array}{c}\mathbf{u}^{(l+1)}\\\mathbf{d}^{(l)}\end{array}\right]=\left[\begin{array}{cc}\mathbf{I}&\mathbf{O}\\\mathbf{O}&\mathbf{\Phi}_{-}^{(l)-1}\end{array}\right]\mathbf{s}^{(l)}\left[\begin{array}{cc}\mathbf{\Phi}_{+}^{(l)}&\mathbf{O}\\\mathbf{O}&\mathbf{I}\end{array}\right]\left[\begin{array}{c}\mathbf{u}^{(l)}\\\mathbf{d}^{(l+1)}\end{array}\right].$$
(5.75)

于是，得到以下关系

$$\tilde{\mathbf{s}}^{(l)}=\left[\begin{array}{cc}\mathbf{I}&\mathbf{O}\\\mathbf{O}&\mathbf{\Phi}_{-}^{(l)-1}\end{array}\right]\mathbf{s}^{(l)}\left[\begin{array}{cc}\mathbf{\Phi}_{+}^{(l)}&\mathbf{O}\\\mathbf{O}&\mathbf{I}\end{array}\right]$$
(5.76)

接下来，我们用界面 T 矩阵表示界面 S 矩阵，界面 T 矩阵定义为（见图 5.4）

$$\begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix} = \begin{bmatrix} \boldsymbol{t}_{uu}^{(l)} & \boldsymbol{t}_{ud}^{(l)} \\ \boldsymbol{t}_{du}^{(l)} & \boldsymbol{t}_{dd}^{(l)} \end{bmatrix} \begin{bmatrix} \tilde{\boldsymbol{u}}^{(l)} \\ \tilde{\boldsymbol{d}}^{(l)} \end{bmatrix} .$$

由此方程可得

$$\boldsymbol{u}^{(l+1)} = \boldsymbol{t}_{uu}^{(l)} \tilde{\boldsymbol{u}}^{(l)} + \boldsymbol{t}_{ud}^{(l)} \tilde{\boldsymbol{d}}^{(l)}$$

以及

$$\boldsymbol{d}^{(l+1)} = \boldsymbol{t}_{du}^{(l)} \tilde{\boldsymbol{u}}^{(l)} + \boldsymbol{t}_{dd}^{(l)} \tilde{\boldsymbol{d}}^{(l)}$$

然后，我们得到

$$\boldsymbol{u}^{(l+1)} - \boldsymbol{t}_{uu}^{(l)} \tilde{\boldsymbol{u}}^{(l)} = \boldsymbol{t}_{ud}^{(l)} \tilde{\boldsymbol{d}}^{(l)},$$

$$-\boldsymbol{t}_{dd}^{(l)} \tilde{\boldsymbol{d}}^{(l)} = \boldsymbol{t}_{du}^{(l)} \tilde{\boldsymbol{u}}^{(l)} - \boldsymbol{d}^{(l+1)},$$

$$\begin{bmatrix} \mathbf{I} & -\boldsymbol{t}_{ud}^{(l)} \\ \mathbf{O} & -\boldsymbol{t}_{dd}^{(l)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \tilde{\boldsymbol{d}}^{(l)} \end{bmatrix} = \begin{bmatrix} \boldsymbol{t}_{uu}^{(l)} & \mathbf{O} \\ \boldsymbol{t}_{du}^{(l)} & -\mathbf{I} \end{bmatrix} \begin{bmatrix} \tilde{\boldsymbol{u}}^{(l)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix},$$

$$\begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \tilde{\boldsymbol{d}}^{(l)} \end{bmatrix} = \begin{bmatrix} \boldsymbol{t}_{uu}^{(l)} - \boldsymbol{t}_{ud}^{(l)} \boldsymbol{t}_{dd}^{(l)-1} \boldsymbol{t}_{du}^{(l)} & \boldsymbol{t}_{ud}^{(l)} \boldsymbol{t}_{dd}^{(l)-1} \\ -\boldsymbol{t}_{dd}^{(l)-1} \boldsymbol{t}_{du}^{(l)} & \boldsymbol{t}_{dd}^{(l)-1} \end{bmatrix} \begin{bmatrix} \tilde{\boldsymbol{u}}^{(l)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix}.$$

因此，得到

$$\mathbf{s}^{(l)} = \begin{bmatrix} \boldsymbol{t}_{uu}^{(l)} - \boldsymbol{t}_{ud}^{(l)} \boldsymbol{t}_{dd}^{(l)-1} \boldsymbol{t}_{du}^{(l)} & \boldsymbol{t}_{ud}^{(l)} \boldsymbol{t}_{dd}^{(l)-1} \\ -\boldsymbol{t}_{dd}^{(l)-1} \boldsymbol{t}_{du}^{(l)} & \boldsymbol{t}_{dd}^{(l)-1} \end{bmatrix}$$

现在我们回到第一个问题。变换式 (5.72)，我们得到

$$\begin{bmatrix} \mathbf{I} & -\tilde{\boldsymbol{r}}_{ud}^{(l)} \\ \mathbf{O} & -\tilde{\boldsymbol{t}}_{dd}^{(l)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix} = \begin{bmatrix} \tilde{\boldsymbol{t}}_{uu}^{(l)} & \mathbf{O} \\ \tilde{\boldsymbol{r}}_{du}^{(l)} & -\mathbf{I} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(l)} \end{bmatrix}.$$

类似地，由式 (5.68) 可得

$$\begin{bmatrix} \mathbf{I} & -\mathbf{R}_{ud}^{0=l} \\ \mathbf{O} & -\mathbf{T}_{dd}^{0=l} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0=l} & \mathbf{O} \\ \mathbf{R}_{du}^{0=l} & -\mathbf{I} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(0)} \end{bmatrix}$$

由这两个方程，我们得到

$$\begin{bmatrix} \tilde{\boldsymbol{t}}_{uu}^{(l)} & \mathbf{O} \\ \tilde{\boldsymbol{r}}_{du}^{(l)} & -\mathbf{I} \end{bmatrix}^{-1} \begin{bmatrix} \mathbf{I} & -\tilde{\boldsymbol{r}}_{ud}^{(l)} \\ \mathbf{O} & -\tilde{\boldsymbol{t}}_{dd}^{(l)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix}$$

$$= \begin{bmatrix} \mathbf{I} & -\mathbf{R}_{ud}^{0=l} \\ \mathbf{O} & -\mathbf{T}_{dd}^{0=l} \end{bmatrix}^{-1} \begin{bmatrix} \mathbf{T}_{uu}^{0=l} & \mathbf{O} \\ \mathbf{R}_{du}^{0=l} & -\mathbf{I} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(0)} \end{bmatrix}.$$

利用以下关系式，

$$\left[\begin{array}{cc}\mathbf{A} & \mathbf{O} \\ \mathbf{B} & -\mathbf{I}\end{array}\right]^{-1} = \left[\begin{array}{cc}\mathbf{A}^{-1} & \mathbf{O} \\ \mathbf{B}\mathbf{A}^{-1} & -\mathbf{I}\end{array}\right], \quad (5.88)$$

式 (5.87) 的左边为

$$\left[\begin{array}{cc}\tilde{\mathbf{t}}_{uu}^{(l)} & \mathbf{O} \\ \tilde{\mathbf{r}}_{du}^{(l)} & -\mathbf{I}\end{array}\right]^{-1} \left[\begin{array}{cc}\mathbf{I} & -\tilde{\mathbf{r}}_{ud}^{(l)} \\ \mathbf{O} & -\tilde{\mathbf{t}}_{dd}^{(l)}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(l+1)} \\ \mathbf{d}^{(l+1)}\end{array}\right]$$
$$= \left[\begin{array}{cc}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & \mathbf{O} \\ \tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -\mathbf{I}\end{array}\right]^{-1} \left[\begin{array}{cc}\mathbf{I} & -\tilde{\mathbf{r}}_{ud}^{(l)} \\ \mathbf{O} & -\tilde{\mathbf{t}}_{dd}^{(l)}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(l+1)} \\ \mathbf{d}^{(l+1)}\end{array}\right]$$
$$= \left[\begin{array}{cc}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1}\tilde{\mathbf{r}}_{ud}^{(l)} \\ \tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -\tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1}\tilde{\mathbf{r}}_{ud}^{(l)} + \tilde{\mathbf{t}}_{dd}^{(l)}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(l+1)} \\ \mathbf{d}^{(l+1)}\end{array}\right]. \quad (5.89)$$

类似地，利用以下关系式，

$$\left[\begin{array}{cc}\mathbf{I} & -\mathbf{A} \\ \mathbf{O} & -\mathbf{B}\end{array}\right]^{-1} = \left[\begin{array}{cc}\mathbf{I} & \mathbf{O} \\ \mathbf{A}\mathbf{B}^{-1} & -\mathbf{B}^{-1}\end{array}\right], \quad (5.90)$$

式 (5.87) 的右边变为

$$\left[\begin{array}{cc}\mathbf{I} & -\mathbf{R}_{ud}^{0 \Rightarrow l} \\ \mathbf{O} & -\mathbf{T}_{dd}^{0 \Rightarrow l}\end{array}\right]^{-1} \left[\begin{array}{cc}\mathbf{T}_{uu}^{0 \Rightarrow l} & \mathbf{O} \\ \mathbf{R}_{du}^{0 \Rightarrow l} & -\mathbf{I}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(0)} \\ \mathbf{d}^{(0)}\end{array}\right]$$
$$= \left[\begin{array}{cc}\mathbf{I} & -\mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1} \\ \mathbf{O} & -(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\end{array}\right]^{-1} \left[\begin{array}{cc}\mathbf{T}_{uu}^{0 \Rightarrow l} & \mathbf{O} \\ \mathbf{R}_{du}^{0 \Rightarrow l} & -\mathbf{I}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(0)} \\ \mathbf{d}^{(0)}\end{array}\right]$$
$$= \left[\begin{array}{cc}\mathbf{T}_{uu}^{0 \Rightarrow l} - \mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\mathbf{R}_{du}^{0 \Rightarrow l} & \mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1} \\ -(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\mathbf{R}_{du}^{0 \Rightarrow l} & (\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(0)} \\ \mathbf{d}^{(0)}\end{array}\right]. \quad (5.91)$$

因此，得到以下方程，

$$\left[\begin{array}{cc}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1}\tilde{\mathbf{r}}_{ud}^{(l)} \\ \tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -\tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1}\tilde{\mathbf{r}}_{ud}^{(l)} + \tilde{\mathbf{t}}_{dd}^{(l)}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(l+1)} \\ \mathbf{d}^{(l+1)}\end{array}\right]$$
$$= \left[\begin{array}{cc}\mathbf{T}_{uu}^{0 \Rightarrow l} - \mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\mathbf{R}_{du}^{0 \Rightarrow l} & \mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1} \\ -(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\mathbf{R}_{du}^{0 \Rightarrow l} & (\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(0)} \\ \mathbf{d}^{(0)}\end{array}\right] \quad (5.92)$$

重新排列元素得到

$$\left[\begin{array}{cc}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -\mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1} \\ \tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1} & -(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(l+1)} \\ \mathbf{d}^{(0)}\end{array}\right]$$
$$= \left[\begin{array}{cc}\mathbf{T}_{uu}^{0 \Rightarrow l} - \mathbf{R}_{ud}^{0 \Rightarrow l}(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\mathbf{R}_{du}^{0 \Rightarrow l} & [\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1}\tilde{\mathbf{r}}_{ud}^{(l)} \\ -(\mathbf{T}_{dd}^{0 \Rightarrow l})^{-1}\mathbf{R}_{du}^{0 \Rightarrow l} & \tilde{\mathbf{r}}_{du}^{(l)}[\tilde{\mathbf{t}}_{uu}^{(l)}]^{-1}\tilde{\mathbf{r}}_{ud}^{(l)} - \tilde{\mathbf{t}}_{dd}^{(l)}\end{array}\right] \left[\begin{array}{c}\mathbf{u}^{(0)} \\ \mathbf{d}^{(l+1)}\end{array}\right] \quad (5.93)$$

最终得到

$$\begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(0)} \end{bmatrix} = \begin{bmatrix} [\tilde{\boldsymbol{t}}_{uu}^{(l)}]^{-1} & -\boldsymbol{R}_{ud}^{0 \Rightarrow l} (\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \\ \tilde{\boldsymbol{r}}_{du}^{(l)} [\tilde{\boldsymbol{t}}_{uu}^{(l)}]^{-1} & -(\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \end{bmatrix}^{-1} \times \begin{bmatrix} \boldsymbol{T}_{uu}^{0 \Rightarrow l} - \boldsymbol{R}_{ud}^{0 \Rightarrow l} (\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \boldsymbol{R}_{du}^{0 \Rightarrow l} & [\tilde{\boldsymbol{t}}_{uu}^{(l)}]^{-1} \tilde{\boldsymbol{r}}_{ud}^{(l)} \\ -(\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \boldsymbol{R}_{du}^{0 \Rightarrow l} & \tilde{\boldsymbol{r}}_{du}^{(l)} [\tilde{\boldsymbol{t}}_{uu}^{(l)}]^{-1} \tilde{\boldsymbol{r}}_{ud}^{(l)} - \tilde{\boldsymbol{t}}_{dd}^{(l)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(0)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix} \quad (5.94)$$

分块矩阵的逆由下式给出

$$\begin{bmatrix} \boldsymbol{A} & \boldsymbol{B} \\ \boldsymbol{C} & \boldsymbol{D} \end{bmatrix}^{-1} = \begin{bmatrix} \boldsymbol{A}^{-1} + \boldsymbol{A}^{-1} \boldsymbol{B} \boldsymbol{S}^{-1} \boldsymbol{C} \boldsymbol{A}^{-1} & -\boldsymbol{A}^{-1} \boldsymbol{B} \boldsymbol{S}^{-1} \\ -\boldsymbol{S}^{-1} \boldsymbol{C} \boldsymbol{A}^{-1} & \boldsymbol{S}^{-1} \end{bmatrix}, \quad (5.95)$$

其中 $\boldsymbol{S} = \boldsymbol{D} - \boldsymbol{C} \boldsymbol{A}^{-1} \boldsymbol{B}$，且整个矩阵以及子矩阵 $\boldsymbol{A}$ 和 $\boldsymbol{D}$ 必须是方阵。利用此关系，我们得到

$$\begin{bmatrix} \tilde{\boldsymbol{t}}_{uu}^{(l)-1} & -\boldsymbol{R}_{ud}^{0 \Rightarrow l} (\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \\ \tilde{\boldsymbol{r}}_{du}^{(l)} \tilde{\boldsymbol{t}}_{uu}^{(l)-1} & -(\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \end{bmatrix}^{-1} = \begin{bmatrix} \tilde{\boldsymbol{t}}_{uu}^{(l)} + \tilde{\boldsymbol{t}}_{uu}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \tilde{\boldsymbol{r}}_{du}^{(l)} & -\tilde{\boldsymbol{t}}_{uu}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \\ \boldsymbol{T}_{dd}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \tilde{\boldsymbol{r}}_{du}^{(l)} & -\boldsymbol{T}_{dd}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \end{bmatrix}. \quad (5.96)$$

式 (5.94) 右边矩阵乘积的第一行第一列元素应等于 $\boldsymbol{T}_{uu}^{0 \Rightarrow l+1}$，且

$$\boldsymbol{T}_{uu}^{0 \Rightarrow l+1} = \{\tilde{\boldsymbol{t}}_{uu}^{(l)} + \tilde{\boldsymbol{t}}_{uu}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \tilde{\boldsymbol{r}}_{du}^{(l)}\} \{\boldsymbol{T}_{uu}^{(l-1)} - \boldsymbol{R}_{ud}^{0 \Rightarrow l} (\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \boldsymbol{R}_{du}^{0 \Rightarrow l}\} + \tilde{\boldsymbol{t}}_{uu}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} (\boldsymbol{T}_{dd}^{0 \Rightarrow l})^{-1} \boldsymbol{R}_{du}^{(l-1)} = \tilde{\boldsymbol{t}}_{uu}^{(l)} \{\boldsymbol{I} + \boldsymbol{R}_{ud}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \tilde{\boldsymbol{r}}_{du}^{(l)}\} \boldsymbol{T}_{uu}^{0 \Rightarrow l} = \tilde{\boldsymbol{t}}_{uu}^{(l)} [\boldsymbol{I} - \boldsymbol{R}_{ud}^{0 \Rightarrow l} \tilde{\boldsymbol{r}}_{du}^{(l)}]^{-1} \boldsymbol{T}_{uu}^{0 \Rightarrow l}. \quad (5.97)$$

这里，我们使用了以下关系式

$$\boldsymbol{I} + \boldsymbol{A} (\boldsymbol{I} - \boldsymbol{B} \boldsymbol{A})^{-1} \boldsymbol{B} = (\boldsymbol{I} - \boldsymbol{A} \boldsymbol{B})^{-1} \quad (5.98)$$

来变换上述方程的最后一行。通过进行类似的计算，我们最终得到以下四组递推公式：

$$\boldsymbol{T}_{uu}^{0 \Rightarrow l+1} = \tilde{\boldsymbol{t}}_{uu}^{(l)} [\boldsymbol{I} - \boldsymbol{R}_{ud}^{0 \Rightarrow l} \tilde{\boldsymbol{r}}_{du}^{(l)}]^{-1} \boldsymbol{T}_{uu}^{0 \Rightarrow l}, \quad (5.99)$$
$$\boldsymbol{R}_{ud}^{0 \Rightarrow l+1} = \tilde{\boldsymbol{r}}_{ud}^{(l)} + \tilde{\boldsymbol{t}}_{uu}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \tilde{\boldsymbol{t}}_{dd}^{(l)}, \quad (5.100)$$
$$\boldsymbol{R}_{du}^{0 \Rightarrow l+1} = \boldsymbol{R}_{du}^{0 \Rightarrow l} + \boldsymbol{T}_{dd}^{0 \Rightarrow l} \tilde{\boldsymbol{r}}_{du}^{(l)} [\boldsymbol{I} - \boldsymbol{R}_{ud}^{0 \Rightarrow l} \tilde{\boldsymbol{r}}_{du}^{(l)}]^{-1} \boldsymbol{T}_{uu}^{0 \Rightarrow l}, \quad (5.101)$$
$$\boldsymbol{T}_{dd}^{0 \Rightarrow l+1} = \boldsymbol{T}_{dd}^{0 \Rightarrow l} [\boldsymbol{I} - \tilde{\boldsymbol{r}}_{du}^{(l)} \boldsymbol{R}_{ud}^{0 \Rightarrow l}]^{-1} \tilde{\boldsymbol{t}}_{dd}^{(l)}. \quad (5.102)$$

#### 5.2.3 不使用 T 矩阵的方法

Li [31] 给出了一个不使用界面 T 矩阵的 S 矩阵递推公式。所考虑的方程为

$$\begin{bmatrix} \mathbf{W}_{11}^{(l+1)} & \mathbf{W}_{12}^{(l+1)} \\ \mathbf{W}_{21}^{(l+1)} & \mathbf{W}_{22}^{(l+1)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix} = \begin{bmatrix} \mathbf{W}_{11}^{(l)} & \mathbf{W}_{12}^{(l)} \\ \mathbf{W}_{21}^{(l)} & \mathbf{W}_{22}^{(l)} \end{bmatrix} \begin{bmatrix} \boldsymbol{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \boldsymbol{\Phi}_{-}^{(l)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(l)} \end{bmatrix}.$$ (5.103)

该方程的 S 矩阵递推公式为

$$\mathbf{R}_{ud}^{0 \Rightarrow l+1} = (\mathbf{Z}^{-1}\mathbf{X}_{2})_{1},$$ (5.104)
$$\mathbf{T}_{dd}^{0 \Rightarrow l+1} = \tilde{\mathbf{T}}_{dd}^{0 \Rightarrow l}(\mathbf{Z}^{-1}\mathbf{X}_{2})_{2},$$ (5.105)
$$\mathbf{T}_{uu}^{0 \Rightarrow l+1} = (\mathbf{Z}^{-1}\mathbf{X}_{1})_{1},$$ (5.106)
$$\mathbf{R}_{du}^{0 \Rightarrow l+1} = \mathbf{R}_{du}^{0 \Rightarrow l} + \tilde{\mathbf{T}}_{dd}^{0 \Rightarrow l}(\mathbf{Z}^{-1}\mathbf{X}_{1})_{2},$$ (5.107)

其中

$$\mathbf{Z} = \begin{bmatrix} \mathbf{W}_{11}^{(l+1)} & -\mathbf{W}_{11}^{(l)}\tilde{\mathbf{R}}_{ud}^{0 \Rightarrow l} - \mathbf{W}_{12}^{(l)} \\ \mathbf{W}_{21}^{(l+1)} & -\mathbf{W}_{21}^{(l)}\tilde{\mathbf{R}}_{ud}^{0 \Rightarrow l} - \mathbf{W}_{22}^{(l)} \end{bmatrix},$$ (5.108)
$$\mathbf{X} = \begin{bmatrix} \mathbf{W}_{11}^{(l)}\tilde{\mathbf{T}}_{uu}^{0 \Rightarrow l} & -\mathbf{W}_{12}^{(l+1)} \\ \mathbf{W}_{21}^{(l)}\tilde{\mathbf{T}}_{uu}^{0 \Rightarrow l} & -\mathbf{W}_{22}^{(l+1)} \end{bmatrix} = [\mathbf{X}_{1}, \mathbf{X}_{2}],$$ (5.109)
$$\tilde{\mathbf{R}}_{ud}^{0 \Rightarrow l} = \boldsymbol{\Phi}_{+}^{(l)}\mathbf{R}_{ud}^{0 \Rightarrow l}[\boldsymbol{\Phi}_{-}^{(l)}]^{-1},$$ (5.110)
$$\tilde{\mathbf{T}}_{dd}^{0 \Rightarrow l} = \mathbf{T}_{dd}^{0 \Rightarrow l}[\boldsymbol{\Phi}_{-}^{(l)}]^{-1},$$ (5.111)
$$\tilde{\mathbf{T}}_{uu}^{0 \Rightarrow l} = \boldsymbol{\Phi}_{+}^{(l)}\mathbf{T}_{uu}^{0 \Rightarrow l}.$$ (5.112)

公式 (5.104)–(5.107) 中的下标 1 和 2 分别指代矩阵的上块和下块。公式 (5.109) 中的下标 1 和 2 分别指代矩阵 $\mathbf{X}$ 的左块和右块。在实际计算中，应使用 $\boldsymbol{\Phi}_{+}^{(l)}$ 代替 $[\boldsymbol{\Phi}_{-}^{(l)}]^{-1}$，利用关系式 $[\boldsymbol{\Phi}_{-}^{(l)}]^{-1} = \boldsymbol{\Phi}_{+}^{(l)}$，因为 $\boldsymbol{\Phi}_{-}^{(l)}$ 本身的值可能变得非常大，导致溢出。

对于 RCWA 方法，公式 (5.103) 中出现的矩阵具有以下对称性，即

$$\mathbf{W}_{11}^{(l)} = \mathbf{W}_{12}^{(l)} = \mathbf{W}_{1}^{(l)},$$ (5.113)
$$\mathbf{W}_{21}^{(l)} = -\mathbf{W}_{22}^{(l)} = \mathbf{W}_{2}^{(l)}.$$ (5.114)

在这种情况下，递推公式变得更加简单 [31]。公式 (5.108) 可表示为

$$\mathbf{Z} = \begin{bmatrix} \mathbf{W}_{1}^{(l+1)} & \mathbf{O} \\ \mathbf{O} & \mathbf{W}_{2}^{(l+1)} \end{bmatrix} \begin{bmatrix} \mathbf{I} & -\mathbf{F}^{(l)} \\ \mathbf{I} & \mathbf{G}^{(l)} \end{bmatrix},$$ (5.115)

其中

$$\mathbf{F}^{(l)} = \mathbf{Q}_1^{(l)} (\mathbf{I} + \tilde{\mathbf{R}}_{ud}^{0 \Rightarrow l}),$$ (5.116)
$$\mathbf{G}^{(l)} = \mathbf{Q}_2^{(l)} (\mathbf{I} - \tilde{\mathbf{R}}_{ud}^{0 \Rightarrow l}),$$ (5.117)
$$\mathbf{Q}_p^{(l)} = \mathbf{W}_p^{(l+1)-1} \mathbf{W}_p^{(l)}, (p = 1, 2).$$ (5.118)

公式 (5.115) 右侧第二个矩阵的逆矩阵可以利用以下关系式轻松求得：

$$\left[ \begin{array}{cc} \mathbf{I} & \mathbf{A} \\ \mathbf{I} & \mathbf{B} \end{array} \right]^{-1} = \left[ \begin{array}{cc} -\mathbf{B} & \mathbf{A} \\ \mathbf{I} & -\mathbf{I} \end{array} \right] (\mathbf{A} - \mathbf{B})^{-1}.$$ (5.119)

于是，我们得到

$$\mathbf{R}_{ud}^{0 \Rightarrow l+1} = \mathbf{I} - 2\mathbf{G}^{(l)} \tau^{(l)},$$ (5.120)
$$\mathbf{T}_{dd}^{0 \Rightarrow l+1} = 2\tilde{\mathbf{T}}_{dd}^{0 \Rightarrow l} \tau^{(l)},$$ (5.121)
$$\mathbf{T}_{uu}^{0 \Rightarrow l+1} = (\mathbf{F}^{(l)} \tau^{(l)} \mathbf{Q}_2^{(l)} + \mathbf{G}^{(l)} \tau^{(l)} \mathbf{Q}_1^{(l)}) \tilde{\mathbf{T}}_{uu}^{0 \Rightarrow l},$$ (5.122)
$$\mathbf{R}_{du}^{0 \Rightarrow l+1} = \mathbf{R}_{du}^{0 \Rightarrow l} + \tilde{\mathbf{T}}_{dd}^{0 \Rightarrow l} \tau^{(l)} (\mathbf{Q}_2^{(l)} - \mathbf{Q}_1^{(l)}) \tilde{\mathbf{T}}_{uu}^{0 \Rightarrow l},$$ (5.123)

其中

$$\tau^{(l)} = (\mathbf{F}^{(l)} + \mathbf{G}^{(l)})^{-1}.$$ (5.124)

顺便提一下，使用 $\mathbf{Q}_q^{(l)} (q = 1, 2)$，界面 T 矩阵 $\mathbf{t}^{(l)}$ 由下式给出

$$\mathbf{t}^{(l)} = \frac{1}{2} \left[ \begin{array}{cc} \mathbf{Q}_1^{(l)} + \mathbf{Q}_2^{(l)} & \mathbf{Q}_1^{(l)} - \mathbf{Q}_2^{(l)} \\ \mathbf{Q}_1^{(l)} - \mathbf{Q}_2^{(l)} & \mathbf{Q}_1^{(l)} + \mathbf{Q}_2^{(l)} \end{array} \right].$$ (5.125)

#### 5.2.4 入射场、反射场和透射场之间的关系

首先考虑 TE 偏振的情况。考虑入射电场与层 $L$ 中的 $\mathbf{u}^{(L)}$ 和 $\mathbf{d}^{(L)}$ 之间的关系。入射场由下式给出，

$$E_y^i = \exp[i(k_{x0}x - k_{z0}^L z)].$$ (5.126)

为方便起见，振幅取为 1，因为下面得到的反射和透射衍射场的系数向量直接表示衍射系数。将公式 (5.126) 与公式 (5.3) 和 (5.16) 进行比较，得到关系式

$$\boldsymbol{i}^e = \mathbf{W}_1^{(L)} \boldsymbol{d}^{(L)}$$ (5.127)

向量 $\boldsymbol{i}^e$ 是入射电场的系数向量，其中只有对应于波数 $k_{x0}$ 的元素为 1，其余元素均为零。类似地，反射电场的系数向量 $\boldsymbol{r}^e$ 与 $\mathbf{u}^{(L)}$ 和 $\mathbf{d}^{(L)}$ 之间的关系为

$$\boldsymbol{r}^e = \mathbf{W}_1^{(L)} \boldsymbol{u}^{(L)}.$$ (5.128)

接下来，考虑透射电场系数向量 $\boldsymbol{t}^e$、层 0 中的 $\boldsymbol{u}^{(0)}$ 和 $\boldsymbol{d}^{(0)}$ 之间的关系。该关系为

$$\boldsymbol{t}^e = \mathbf{W}_1^{(0)}\boldsymbol{d}^{(0)}. \tag{5.129}$$

将这些关系代入公式 (5.68)，得到

$$\left[ \begin{array}{c} [\mathbf{W}^{(L)}]^{-1}\boldsymbol{r}^e \\ [\mathbf{W}^{(0)}]^{-1}\boldsymbol{t}^e \end{array} \right] = \left[ \begin{array}{cc} \mathbf{T}_{uu}^{0 \Rightarrow L} & \mathbf{R}_{ud}^{0 \Rightarrow L} \\ \mathbf{R}_{du}^{0 \Rightarrow L} & \mathbf{T}_{dd}^{0 \Rightarrow L} \end{array} \right] \left[ \begin{array}{c} \boldsymbol{o} \\ [\mathbf{W}^{(L)}]^{-1}\boldsymbol{i}^e \end{array} \right]. \tag{5.130}$$

因为 $\boldsymbol{u}^{(0)} = \boldsymbol{o}$（其中 $\boldsymbol{o}$ 是所有元素均为零的零向量）。由此方程我们得到

$$\boldsymbol{r}^e = \mathbf{W}^{(L)}\mathbf{R}_{ud}^{0 \Rightarrow L}[\mathbf{W}^{(L)}]^{-1}\boldsymbol{i}^e, \tag{5.131}$$
$$\boldsymbol{t}^e = \mathbf{W}^{(0)}\mathbf{T}_{dd}^{0 \Rightarrow L}[\mathbf{W}^{(L)}]^{-1}\boldsymbol{i}^e. \tag{5.132}$$

使用这些系数向量，第 $m$ 阶的（功率）反射和（功率）透射衍射效率分别为

$$R_m^{\text{TE}} = |r_m^e|^2, \tag{5.133}$$
$$T_m^{\text{TE}} = |t_m^e|^2 \frac{\text{Re}(k_{zm}^{(0)})}{\text{Re}(k_{z0}^{(L)})}. \tag{5.134}$$

类似地，对于 TM 偏振情况，磁场的各系数向量为

$$\boldsymbol{r}_h = \mathbf{W}^{(L)}\mathbf{R}_{ud}^{0 \Rightarrow L}[\mathbf{W}^{(L)}]^{-1}\boldsymbol{i}^h, \tag{5.135}$$
$$\boldsymbol{t}_h = \mathbf{W}^{(0)}\mathbf{T}_{dd}^{0 \Rightarrow L}[\mathbf{W}^{(L)}]^{-1}\boldsymbol{i}^h. \tag{5.136}$$

因此，第 $m$ 阶的反射和透射衍射效率分别为

$$R_m^{\text{TM}} = |r_m^h|^2, \tag{5.137}$$
$$T_m^{\text{TM}} = |t_m^h|^2 \frac{\text{Re}(k_{zm}^{(0)}/\varepsilon^{(0)})}{\text{Re}(k_{z0}^{(L)}/\varepsilon^{(L)})}. \tag{5.138}$$

#### 5.2.5 光栅区域中的场

在 T 矩阵方法中，可以直接计算光栅区域中每个衍射波的振幅。然而，S 矩阵方法需要一些技巧来获得这些振幅。考虑层 $l$ 中的场。部分 S 矩阵

$$\left[ \begin{array}{c} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(0)} \end{array} \right] = \mathbf{S}^{0 \Rightarrow l} \left[ \begin{array}{c} \boldsymbol{o} \\ \boldsymbol{d}^{(l)} \end{array} \right], \tag{5.139}$$
$$\left[ \begin{array}{c} \boldsymbol{u}^{(L)} \\ \boldsymbol{d}^{(l)} \end{array} \right] = \mathbf{S}^{l \Rightarrow L} \left[ \begin{array}{c} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(L)} \end{array} \right], \tag{5.140}$$

被使用。由式 (5.139)，我们得到

$$\boldsymbol{d}^{(0)} = \mathbf{T}_{ud}^{0 \rightleftharpoons l} \boldsymbol{d}^{(l)},$$
$$\boldsymbol{d}^{(l)} = [\mathbf{T}_{ud}^{0 \rightleftharpoons l}]^{-1} \boldsymbol{d}^{(0)}.$$
(5.141)
(5.142)

类似地，由式 (5.140)，我们得到

$$\boldsymbol{u}^{(L)} = \mathbf{T}_{uu}^{l \rightleftharpoons L} \boldsymbol{u}^{(l)} + \mathbf{R}_{ud}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)},$$
$$\boldsymbol{u}^{(l)} = (\mathbf{T}_{uu}^{l \rightleftharpoons L})^{-1} (\boldsymbol{u}^{(L)} - \mathbf{R}_{ud}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)}).$$
(5.143)
(5.144)

在使用整个系统的 S 矩阵获得透射系数向量 $\boldsymbol{d}^{(0)}$ 和反射系数向量 $\boldsymbol{u}^{(L)}$ 之后，可以使用部分 S 矩阵和上述方程获得 $\boldsymbol{d}^{(l)}$ 和 $\boldsymbol{u}^{(l)}$。然而，这种方法是不稳定的。这是因为 $\mathbf{T}_{dd}$ 和 $\mathbf{T}_{uu}$ 可能包含绝对值非常小的元素，在这种情况下，它们的逆矩阵会发散。可以使用以下方法来避免这种不稳定性 [34]。

由式 (5.139) 和 (5.140)，我们得到

$$\boldsymbol{u}^{(l)} = \mathbf{R}_{ud}^{0 \rightleftharpoons l} \boldsymbol{d}^{(l)},$$
$$\boldsymbol{d}^{(l)} = \mathbf{R}_{du}^{l \rightleftharpoons L} \boldsymbol{u}^{(l)} + \mathbf{T}_{dd}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)}.$$
(5.145)
(5.146)

将式 (5.146) 代入式 (5.145) 得到

$$\boldsymbol{u}^{(l)} = \mathbf{R}_{ud}^{0 \rightleftharpoons l} (\mathbf{R}_{du}^{l \rightleftharpoons L} \boldsymbol{u}^{(l)} + \mathbf{T}_{dd}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)}),$$
$$\boldsymbol{u}^{(l)} = \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{R}_{du}^{l \rightleftharpoons L} \boldsymbol{u}^{(l)} + \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{T}_{dd}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)},$$
$$\boldsymbol{u}^{(l)} (\mathbf{I} - \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{R}_{du}^{l \rightleftharpoons L}) = \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{T}_{dd}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)},$$
$$\boldsymbol{u}^{(l)} = (\mathbf{I} - \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{R}_{du}^{l \rightleftharpoons L})^{-1} \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{T}_{dd}^{l \rightleftharpoons L} \boldsymbol{d}^{(L)}.$$
(5.147)
(5.148)
(5.149)
(5.150)

请注意，即使 $\mathbf{R}_{ud}^{0 \rightleftharpoons l}$ 和 $\mathbf{R}_{du}^{l \rightleftharpoons L}$ 包含绝对值非常小的元素，$(\mathbf{I} - \mathbf{R}_{ud}^{0 \rightleftharpoons l} \mathbf{R}_{du}^{l \rightleftharpoons L})^{-1}$ 也不会发散。将式 (5.150) 代入式 (5.146) 可得到 $\boldsymbol{d}^{(l)}$。

然而，仍然存在一个问题：使用 $\boldsymbol{d}^{(l)}$ 计算场会导致不稳定，因为我们正在计算指数增长的倏逝场。为了避免这种不稳定性，我们可以使用图 5.4 所示的层 $l$ 上界面的系数向量 $\tilde{\boldsymbol{d}}^{(l)}$。当矩阵对称时，$\tilde{\boldsymbol{u}}^{(l)}$ 和 $\tilde{\boldsymbol{d}}^{(l)}$ 与 $\boldsymbol{u}^{(l+1)}$ 和 $\boldsymbol{d}^{(l+1)}$ 的关系由下式给出

$$\left[\begin{array}{cc}\mathbf{W}^{(l+1)} & \mathbf{W}^{(l+1)} \\ \mathbf{V}^{(l+1)} & -\mathbf{V}^{(l+1)}\end{array}\right] \left[\begin{array}{c}\boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)}\end{array}\right] = \left[\begin{array}{cc}\mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & -\mathbf{V}^{(l)}\end{array}\right] \left[\begin{array}{c}\tilde{\boldsymbol{u}}^{(l)} \\ \tilde{\boldsymbol{d}}^{(l)}\end{array}\right].$$
(5.151)

使用以下关系，

$$\left[\begin{array}{cc}\mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & -\mathbf{V}^{(l)}\end{array}\right]^{-1} = \frac{1}{2}\left[\begin{array}{cc}\mathbf{W}^{(l)-1} & \mathbf{V}^{(l)-1} \\ \mathbf{W}^{(l)-1} & -\mathbf{V}^{(l)-1}\end{array}\right],$$
(5.152)

我们得到

$$\begin{bmatrix} \tilde{\boldsymbol{u}}^{(l)} \\ \tilde{\boldsymbol{d}}^{(l)} \end{bmatrix} = \frac{1}{2} \begin{bmatrix} \mathbf{W}^{(l)-1} & \mathbf{V}^{(l)-1} \\ \mathbf{W}^{(l)-1} & -\mathbf{V}^{(l)-1} \end{bmatrix} \begin{bmatrix} \mathbf{W}^{(l+1)} & \mathbf{W}^{(l+1)} \\ \mathbf{V}^{(l+1)} & -\mathbf{V}^{(l+1)} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix}$$
$$= \frac{1}{2} \begin{bmatrix} \mathbf{W}^{(l)-1}\mathbf{W}^{(l+1)} + \mathbf{V}^{(l)-1}\mathbf{V}^{(l+1)} & \mathbf{W}^{(l)-1}\mathbf{W}^{(l+1)} - \mathbf{V}^{(l)-1}\mathbf{V}^{(l+1)} \\ \mathbf{W}^{(l)-1}\mathbf{W}^{(l+1)} - \mathbf{V}^{(l)-1}\mathbf{V}^{(l+1)} & \mathbf{W}^{(l)-1}\mathbf{W}^{(l+1)} + \mathbf{V}^{(l)-1}\mathbf{V}^{(l+1)} \end{bmatrix} \times \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix}.$$
(5.153)

使用这样获得的 $\boldsymbol{u}^{(l)}$ 和 $\tilde{\boldsymbol{d}}^{(l)}$，可以稳定地计算层 $l$ 中的振幅。例如，在 TM 偏振的情况下，

$$U_{ym}^{(l)}(z) = \sum_j w_{mj}^{(l)} \{ u_j^{(l)} \exp(ik_{zj}^{(l)} z) + \tilde{d}_j^{(l)} \exp[ik_{zj}^{(l)}(h^{(l)} - z)] \}.$$
(5.154)

#### 5.2.6 从入射侧递归计算 S 矩阵

为了使用上述方法计算光栅区域中的场，必须获得 S 矩阵 $S^{l \Leftarrow L}$。这可以从入射侧递归地获得。

从层 $l+1$ 到层 $L$ 的 S 矩阵表示为

$$\begin{bmatrix} \boldsymbol{u}^{(L)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{l+1 \Leftarrow L} & \mathbf{R}_{ud}^{l+1 \Leftarrow L} \\ \mathbf{R}_{du}^{l+1 \Leftarrow L} & \mathbf{T}_{dd}^{l+1 \Leftarrow L} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(L)} \end{bmatrix}.$$
(5.155)

从层 $l$ 到层 $L$ 的 S 矩阵表示为

$$\begin{bmatrix} \boldsymbol{u}^{(L)} \\ \boldsymbol{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{l \Leftarrow L} & \mathbf{R}_{ud}^{l \Leftarrow L} \\ \mathbf{R}_{du}^{l \Leftarrow L} & \mathbf{T}_{dd}^{l \Leftarrow L} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(L)} \end{bmatrix}.$$
(5.156)

由式 (5.155)，

$$\begin{bmatrix} \mathbf{I} & -\mathbf{R}_{ud}^{l+1 \Leftarrow L} \\ \mathbf{O} & -\mathbf{T}_{dd}^{l+1 \Leftarrow L} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(L)} \\ \boldsymbol{d}^{(L)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{l+1 \Leftarrow L} & \mathbf{O} \\ \mathbf{R}_{du}^{l+1 \Leftarrow L} & -\mathbf{I} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l+1)} \\ \boldsymbol{d}^{(l+1)} \end{bmatrix}$$
(5.157)

得到。由式 (5.85) 和 (5.157)，

$$\begin{bmatrix} \mathbf{T}_{uu}^{l+1 \Leftarrow L} & \mathbf{O} \\ \mathbf{R}_{du}^{l+1 \Leftarrow L} & -\mathbf{I} \end{bmatrix}^{-1} \begin{bmatrix} \mathbf{I} & -\mathbf{R}_{ud}^{l+1 \Leftarrow L} \\ \mathbf{O} & -\mathbf{T}_{dd}^{l+1 \Leftarrow L} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(L)} \\ \boldsymbol{d}^{(L)} \end{bmatrix}$$
$$= \begin{bmatrix} \mathbf{I} & -\tilde{\mathbf{r}}_{ud}^{(l)} \\ \mathbf{O} & -\tilde{\mathbf{t}}_{dd}^{(l)} \end{bmatrix}^{-1} \begin{bmatrix} \tilde{\mathbf{t}}_{uu}^{(l)} & \mathbf{O} \\ \tilde{\mathbf{r}}_{du}^{(l)} & -\mathbf{I} \end{bmatrix} \begin{bmatrix} \boldsymbol{u}^{(l)} \\ \boldsymbol{d}^{(l)} \end{bmatrix}$$
(5.158)

得到。比较式 (5.158) 与式 (5.87)，我们看到这正是以下替换

$$\tilde{\mathbf{r}}_{ud}^{(l)} \rightarrow \mathbf{R}_{ud}^{l+1 \Leftarrow L},$$
(5.159)

$$\tilde{\mathbf{t}}_{dd}^{(l)} \rightarrow \mathbf{T}_{dd}^{l+1 \Leftarrow L},$$
(5.160)

$$\tilde{\mathbf{r}}_{du}^{(l)} \rightarrow \mathbf{R}_{du}^{l+1 \Leftarrow L},$$
(5.161)

$$\tilde{\mathbf{t}}_{uu}^{(l)} \rightarrow \mathbf{T}_{uu}^{l+1 \Leftarrow L},$$
(5.162)

$$\mathbf{R}_{ud}^{0 \Leftarrow l-1} \rightarrow \tilde{\mathbf{r}}_{ud}^{(l)},$$
(5.163)

$$\mathbf{T}_{dd}^{0 \Leftarrow l-1} \rightarrow \tilde{\mathbf{t}}_{dd}^{(l)},$$
(5.164)

$$\mathbf{R}_{du}^{0 \Leftarrow l-1} \rightarrow \tilde{\mathbf{r}}_{du}^{(l)},$$
(5.165)

$$\mathbf{T}_{uu}^{0 \Leftarrow l-1} \rightarrow \tilde{\mathbf{t}}_{uu}^{(l)}.$$
(5.166)

将这些替换应用于式 (5.87) 并使用式 (5.156)，我们得到

$$\mathbf{T}_{uu}^{l \Leftarrow L} = \mathbf{T}_{uu}^{l+1 \Leftarrow L}[\mathbf{I} - \tilde{\mathbf{r}}_{ud}^{(l)}\mathbf{R}_{du}^{l+1 \Leftarrow L}]^{-1}\tilde{\mathbf{t}}_{uu}^{(l)},$$
(5.167)

$$\mathbf{R}_{ud}^{l \Leftarrow L} = \mathbf{R}_{ud}^{l+1 \Leftarrow L} + \mathbf{T}_{uu}^{l+1 \Leftarrow L}\tilde{\mathbf{r}}_{ud}^{(l)}[\mathbf{I} - \mathbf{R}_{du}^{l+1 \Leftarrow L}\tilde{\mathbf{r}}_{ud}^{(l)}]^{-1}\mathbf{T}_{dd}^{l+1 \Leftarrow L},$$
(5.168)

$$\mathbf{R}_{du}^{l \Leftarrow L} = \tilde{\mathbf{r}}_{du}^{(l)} + \tilde{\mathbf{t}}_{dd}^{(l)}\mathbf{R}_{du}^{l+1 \Leftarrow L}[\mathbf{I} - \tilde{\mathbf{r}}_{ud}^{(l)}\mathbf{R}_{du}^{l+1 \Leftarrow L}]^{-1}\tilde{\mathbf{t}}_{uu}^{(l)},$$
(5.169)

$$\mathbf{T}_{dd}^{l \Leftarrow L} = \tilde{\mathbf{t}}_{dd}^{(l)}[\mathbf{I} - \mathbf{R}_{du}^{l+1 \Leftarrow L}\tilde{\mathbf{r}}_{ud}^{(l)}]^{-1}\mathbf{T}_{dd}^{l+1 \Leftarrow L}.$$
(5.170)

### 5.3 二维光栅

二维 (2D) 光栅的 RCWA 方法基本上可以与一维 (1D) 光栅以相同的方式计算。由于一维光栅上的入射面是包含光栅矢量的平面，因此 $x$ 和 $y$ 方向的偏振分量不耦合，只需考虑 TE 偏振的 $y$ 方向电场和 TM 偏振的 $y$ 方向磁场。当然，当入射面不是包含光栅矢量的平面（锥形衍射）时，两者之间会发生耦合。有关锥形衍射的更多信息，请参见参考文献 [24, 26]。然而，在二维光栅中，两者总是耦合的，因此不能分别处理两种偏振。另一个区别是必须考虑 $x$ 和 $y$ 两个方向的衍射光；在一维光栅中，表示衍射光的各种系数可以表示为一维向量，但在二维光栅中，这些系数变成二阶张量，这在计算上会很困难。因此，在二维光栅中，这个二阶张量的元素被重新排列成单列并被视为向量。这两点是与一维光栅情况的区别。因此，计算量比一维光栅大得多。

#### 5.3.1 笛卡尔坐标系中的二维光栅

考虑一个二维周期结构，其在 $x$ 方向的周期为 $\Lambda_x$，在 $y$ 方向的周期为 $\Lambda_y$。光栅区域内的电场和磁场可以写成如下形式

$$\boldsymbol{E}^{(l)} = \sum_{m,n} [S_{xmn}^{(l)}(z)\hat{\boldsymbol{x}} + S_{ymn}^{(l)}(z)\hat{\boldsymbol{y}} + S_{zmn}^{(l)}(z)\hat{\boldsymbol{z}}] \exp[i(k_{xm}x + k_{yn}y)], \quad (5.171)$$

$$\boldsymbol{H}^{(l)} = i\left(\frac{\varepsilon_0}{\mu_0}\right)^{1/2} \sum_{m,n} [U_{xmn}^{(l)}(z)\hat{\boldsymbol{x}} + U_{ymn}^{(l)}(z)\hat{\boldsymbol{y}} + U_{zmn}^{(l)}(z)\hat{\boldsymbol{z}}] \exp[i(k_{xm}x + k_{yn}y)]. \quad (5.172)$$

请注意，方程 (5.172) 右侧开头的虚数单位 $i$ 仅是为了在方程推导过程中避免出现虚数单位，本身并无内在含义。此处，$\hat{\boldsymbol{x}}$、$\hat{\boldsymbol{y}}$ 和 $\hat{\boldsymbol{z}}$ 是单位矢量。$m$ 和 $n$ 分别是 $x$ 和 $y$ 方向的衍射级次。$k_{xm}$ 和 $k_{yn}$ 是衍射波波矢的 $x$ 和 $y$ 分量。下文中，为避免方程复杂化，变量右上角的 $(l)$（表示第 $l$ 层）将被省略。

如果入射波的面内波矢为 $[k_{x0}, k_{y0}]$，则衍射波的面内波矢由下式给出

$$k_{xm} = k_{x0} + mK_x, \quad (5.173)$$

$$k_{yn} = k_{y0} + nK_y, \quad (5.174)$$

其中 $[K_x, K_y]$ 是晶格矢量：

$$K_x = \frac{2\pi}{\Lambda_x}, \quad (5.175)$$

$$K_y = \frac{2\pi}{\Lambda_y}. \quad (5.176)$$

由麦克斯韦方程（法拉第方程，方程 (5.4)）

$$\frac{\partial E_z}{\partial y} - \frac{\partial E_y}{\partial z} = i\omega\mu_0 H_x, \quad (5.177)$$

$$\frac{\partial E_x}{\partial z} - \frac{\partial E_z}{\partial x} = i\omega\mu_0 H_y, \quad (5.178)$$

$$\frac{\partial E_y}{\partial x} - \frac{\partial E_x}{\partial y} = i\omega\mu_0 H_z \quad (5.179)$$

将方程 (5.171) 和 (5.172) 代入方程 (5.177)、(5.178) 和 (5.179)，得到矩阵形式：

$$i\boldsymbol{K}_y\boldsymbol{S}_z - \boldsymbol{S}'_y = -\boldsymbol{U}_x \quad (5.180)$$

$$\boldsymbol{S}'_x - i\boldsymbol{K}_x\boldsymbol{S}_z = -\boldsymbol{U}_y \quad (5.181)$$

$$i\mathbf{K}_x \mathbf{S}_y - i\mathbf{K}_y \mathbf{S}_x = -\mathbf{U}_z \quad (5.182)$$

其中撇号 $'$ 表示对 $k_0z$ 的导数，$\mathbf{K}_x$ 和 $\mathbf{K}_y$ 分别是 $k_{xm}/k_0$ 和 $k_{yn}/k_0$ 的对角矩阵。具体来说，$\mathbf{K}_x$ 是由 $(2N+1)$ 个矩阵 $\overline{\mathbf{K}}_x$ 组成的块对角矩阵，即

$$\mathbf{K}_x = \begin{bmatrix} \overline{\mathbf{K}}_x & & \mathbf{O} \\ & \overline{\mathbf{K}}_x & \\ & & \ddots \\ \mathbf{O} & & \overline{\mathbf{K}}_x \end{bmatrix} \quad (5.183)$$

且

$$\overline{\mathbf{K}}_x = \frac{1}{k_0} \begin{bmatrix} k_{x,-N} & & & & & \mathbf{O} \\ & \ddots & & & & \\ & & k_{x,-1} & & & \\ & & & k_{x,0} & & \\ & & & & k_{x,1} & \\ & & & & & \ddots \\ \mathbf{O} & & & & & k_{x,N} \end{bmatrix}, \quad (5.184)$$

其中 $N$ 是计算中使用的最大衍射级次数。矩阵 $\mathbf{K}_y$ 为

$$\mathbf{K}_y = \begin{bmatrix} \overline{\mathbf{K}}_{y,-N} & & & & & \mathbf{O} \\ & \ddots & & & & \\ & & \overline{\mathbf{K}}_{y,-1} & & & \\ & & & \overline{\mathbf{K}}_{y,0} & & \\ & & & & \overline{\mathbf{K}}_{y,1} & \\ & & & & & \ddots \\ \mathbf{O} & & & & & \overline{\mathbf{K}}_{y,N} \end{bmatrix}, \quad (5.185)$$

且

$$\overline{\mathbf{K}}_{y,n} = \frac{k_{yn}}{k_0} \mathbf{I}, \quad (5.186)$$

其中 $\overline{\mathbf{K}}_{y,n}$ 的对角元素数量为 $(2N+1)$。此外，$\mathbf{S}_a(a=x,y)$ 表示为

$$\mathbf{S}_a = \begin{bmatrix} \overline{S}_{a,-N} \\ \vdots \\ \overline{S}_{a,-1} \\ \overline{S}_{a,0} \\ \overline{S}_{a,1} \\ \vdots \\ \overline{S}_{a,N} \end{bmatrix}, \quad (5.187)$$

其中

$$\overline{\mathbf{S}}_{a,n} = \begin{bmatrix} S_{a,n,-N} \\ \vdots \\ S_{a,n,-1} \\ S_{a,n,0} \\ S_{a,n,1} \\ \vdots \\ S_{a,n,N} \end{bmatrix} . \quad (5.188)$$

由麦克斯韦方程（安培方程，方程 (5.7)），

$$\frac{\partial H_z}{\partial y} - \frac{\partial H_y}{\partial z} = -i\omega\varepsilon_0\varepsilon(x,y)E_x, \quad (5.189)$$

$$\frac{\partial H_x}{\partial z} - \frac{\partial H_z}{\partial x} = -i\omega\varepsilon_0\varepsilon(x,y)E_y, \quad (5.190)$$

$$\frac{\partial H_y}{\partial x} - \frac{\partial H_x}{\partial y} = -i\omega\varepsilon_0\varepsilon(x,y)E_z \quad (5.191)$$

此处介电常数 $\varepsilon(x,y)$ 由二维傅里叶级数表示，

$$\varepsilon(x,y) = \sum_{p,q} \varepsilon_{p,q} \exp[i(pK_x x + qK_y y)]. \quad (5.192)$$

将方程 (5.171)、(5.172) 和 (5.192) 代入方程 (5.189)、(5.190) 和 (5.191)，得到矩阵形式：

$$i\mathbf{K}_y U_z - U'_y = -\mathbf{E}S_x, \quad (5.193)$$

$$U'_x - i\mathbf{K}_x U_z = -\mathbf{E}S_y, \quad (5.194)$$

$$i\mathbf{K}_x U_y - i\mathbf{K}_y U_x = -\mathbf{E}S_z \quad (5.195)$$

矩阵 $\mathbf{E}$ 是傅里叶系数 $\varepsilon_{p,q}^{(l)}$ 的二维托普利兹矩阵。具体来说，它由下式给出

$$\mathbf{E} = \begin{bmatrix} \mathbf{E}_0 & \mathbf{E}_{-1} & \mathbf{E}_{-2} & \dots & \mathbf{E}_{-2N} \\ \mathbf{E}_1 & \mathbf{E}_0 & \mathbf{E}_{-1} & \dots & \mathbf{E}_{-2N+1} \\ \mathbf{E}_2 & \mathbf{E}_1 & \mathbf{E}_0 & \dots & \mathbf{E}_{-2N+2} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ \mathbf{E}_{2N} & \mathbf{E}_{2N-1} & \mathbf{E}_{2N-2} & \dots & \mathbf{E}_0 \end{bmatrix} \quad (5.196)$$

这是子矩阵 $\mathbf{E}_n$ 的托普利兹矩阵。矩阵 $\mathbf{E}_n$ 也是一个托普利兹矩阵，由下式给出

$$\mathbf{E}_n = \begin{bmatrix} \varepsilon_{0,n} & \varepsilon_{-1,n} & \dots & \varepsilon_{-2N,n} \\ \varepsilon_{1,n} & \varepsilon_{0,n} & \dots & \varepsilon_{-2N+1,n} \\ \vdots & \vdots & \ddots & \vdots \\ \varepsilon_{2N,n} & \varepsilon_{2N-1,n} & \dots & \varepsilon_{0,n} \end{bmatrix} . \quad (5.197)$$

从方程 (5.180)、(5.181)、(5.182)、(5.193)、(5.194) 和 (5.195) 中消去 $\boldsymbol{S}_z$ 和 $\boldsymbol{U}_z$，我们得到

$$\left[\begin{array}{c} S'_y \\ S'_x \\ U'_y \\ U'_x \end{array}\right] = \left[\begin{array}{cccc} \mathbf{O} & \mathbf{O} & \mathbf{K}_y\mathbf{E}^{-1}\mathbf{K}_x & \mathbf{I} - \mathbf{K}_y\mathbf{E}^{-1}\mathbf{K}_y \\ \mathbf{O} & \mathbf{O} & \mathbf{K}_x\mathbf{E}^{-1}\mathbf{K}_x - \mathbf{I} & -\mathbf{K}_x\mathbf{E}^{-1}\mathbf{K}_y \\ \mathbf{K}_x\mathbf{K}_y & \mathbf{E} - \mathbf{K}_y^2 & \mathbf{O} & \mathbf{O} \\ \mathbf{K}_x^2 - \mathbf{E} & -\mathbf{K}_x\mathbf{K}_y & \mathbf{O} & \mathbf{O} \end{array}\right] \left[\begin{array}{c} S_y \\ S_x \\ U_y \\ U_x \end{array}\right], \tag{5.198}$$

此方程可以分离为两个方程

$$\left[\begin{array}{c} S'_y \\ S'_x \end{array}\right] = \mathbf{F} \left[\begin{array}{c} U_y \\ U_x \end{array}\right], \tag{5.199}$$

和

$$\left[\begin{array}{c} U'_y \\ U'_x \end{array}\right] = \mathbf{G} \left[\begin{array}{c} S_y \\ S_x \end{array}\right], \tag{5.200}$$

其中

$$\mathbf{F} = \left[\begin{array}{cc} \mathbf{K}_y\mathbf{E}^{-1}\mathbf{K}_x & \mathbf{I} - \mathbf{K}_y\mathbf{E}^{-1}\mathbf{K}_y \\ \mathbf{K}_x\mathbf{E}^{-1}\mathbf{K}_x - \mathbf{I} & -\mathbf{K}_x\mathbf{E}^{-1}\mathbf{K}_y \end{array}\right], \tag{5.201}$$

$$\mathbf{G} = \left[\begin{array}{cc} \mathbf{K}_x\mathbf{K}_y & \mathbf{E} - \mathbf{K}_y^2 \\ \mathbf{K}_x^2 - \mathbf{E} & -\mathbf{K}_x\mathbf{K}_y \end{array}\right]. \tag{5.202}$$

将方程 (5.200) 代入方程 (5.199) 两边对 $k_0z$ 的导数，我们得到

$$\left[\begin{array}{c} S''_y \\ S''_x \end{array}\right] = \mathbf{FG} \left[\begin{array}{c} S_y \\ S_x \end{array}\right], \tag{5.203}$$

$$\mathbf{FG} = \left[\begin{array}{cc} \mathbf{K}_y^2 + (\mathbf{K}_y\mathbf{E}^{-1}\mathbf{K}_y - \mathbf{I})\mathbf{E} & \mathbf{K}_y(\mathbf{E}^{-1}\mathbf{K}_x\mathbf{E} - \mathbf{K}_x) \\ \mathbf{K}_x(\mathbf{E}^{-1}\mathbf{K}_y\mathbf{E} - \mathbf{K}_y) & \mathbf{K}_x^2 + (\mathbf{K}_x\mathbf{E}^{-1}\mathbf{K}_x - \mathbf{I})\mathbf{E} \end{array}\right]. \tag{5.204}$$

类似地，将方程 (5.199) 代入方程 (5.200) 两边对 $k_0z$ 的导数，得到

$$\left[\begin{array}{c} U''_y \\ U''_x \end{array}\right] = \mathbf{GF} \left[\begin{array}{c} U_y \\ U_x \end{array}\right], \tag{5.205}$$

$$\mathbf{GF} = \left[\begin{array}{cc} \mathbf{K}_y^2 + \mathbf{E}(\mathbf{K}_x\mathbf{E}^{-1}\mathbf{K}_x - \mathbf{I}) & (\mathbf{K}_x - \mathbf{E}\mathbf{K}_x\mathbf{E}^{-1})\mathbf{K}_y \\ (\mathbf{K}_y - \mathbf{E}\mathbf{K}_y\mathbf{E}^{-1})\mathbf{K}_x & \mathbf{K}_x^2 + \mathbf{E}(\mathbf{K}_y\mathbf{E}^{-1}\mathbf{K}_y - \mathbf{I}) \end{array}\right]. \tag{5.206}$$

对于介电常数为 $\varepsilon$ 的无光栅均匀层，

$$\mathbf{F} = \left[\begin{array}{cc} \frac{1}{\varepsilon}\mathbf{K}_y\mathbf{K}_x & \mathbf{I} - \frac{1}{\varepsilon}\mathbf{K}_y^2 \\ \frac{1}{\varepsilon}\mathbf{K}_x^2 - \mathbf{I} & -\frac{1}{\varepsilon}\mathbf{K}_x\mathbf{K}_y \end{array}\right], \tag{5.207}$$

$$\mathbf{G} = \left[\begin{array}{cc} \mathbf{K}_x\mathbf{K}_y & \varepsilon\mathbf{I} - \mathbf{K}_y^2 \\ \mathbf{K}_x^2 - \varepsilon\mathbf{I} & -\mathbf{K}_x\mathbf{K}_y \end{array}\right], \tag{5.208}$$

那么，

$$\mathbf{FG} = \left[ \begin{array}{cc} \mathbf{K}_x^2 + \mathbf{K}_y^2 - \varepsilon \mathbf{I} & \mathbf{O} \\ \mathbf{O} & \mathbf{K}_x^2 + \mathbf{K}_y^2 - \varepsilon \mathbf{I} \end{array} \right]. \tag{5.209}$$

由于该矩阵是对角矩阵，我们可以省略下文所需的特征值计算。

设 $d_j^2$ 为式 (5.203) 中矩阵 $\mathbf{FG}$ 的特征值，$w_{jk}$ 为特征向量的元素（其中 $j, k = 1, 2, \ldots, 2(2N+1)^2$），则 $\mathbf{S}_x$ 和 $\mathbf{S}_y$ 由下式给出：

$$S_{y,k}(z) = \sum_{j=1}^{2(2N+1)^2} w_{jk} [u_j \exp(k_0 q_j z) + d_j \exp(-k_0 q_j z)], \text{ for } k = 1, \ldots, (2N+1)^2, \tag{5.210}$$

$$S_{x,k}(z) = \sum_{j=1}^{2(2N+1)^2} w_{jk} [u_j \exp(k_0 q_j z) + d_j \exp(-k_0 q_j z)],$$

$$\text{for } k = 1, \ldots, (2N+1)^2, \tag{5.211}$$

其中 $S_{x,k}$ 和 $S_{y,k}$ 分别是向量 $\mathbf{S}_x$ 和 $\mathbf{S}_y$ 的第 $k$ 个元素。注意，这里 $q_j$ 是一个约定符号，但在一维光栅的情况下，该量对应于 $ik_{zj}/k_0$。

式 (5.210) 和 (5.211) 可以写成矩阵形式：

$$\left[ \begin{array}{c} \mathbf{S}_y \\ \mathbf{S}_x \end{array} \right] = \left[ \begin{array}{cc} \mathbf{W} & \mathbf{W} \end{array} \right] \left[ \begin{array}{cc} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{array} \right] \left[ \begin{array}{c} \mathbf{u} \\ \mathbf{d} \end{array} \right]. \tag{5.212}$$

将式 (5.212) 代入式 (5.199) 得到：

$$\left[ \begin{array}{c} \mathbf{U}_y \\ \mathbf{U}_x \end{array} \right] = \mathbf{F}^{-1} \left[ \begin{array}{cc} \mathbf{QW} & -\mathbf{QW} \end{array} \right] \left[ \begin{array}{cc} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{array} \right] \left[ \begin{array}{c} \mathbf{u} \\ \mathbf{d} \end{array} \right], \tag{5.213}$$

最终得到以下方程：

$$\left[ \begin{array}{c} \mathbf{S}_y \\ \mathbf{S}_x \\ \mathbf{U}_y \\ \mathbf{U}_x \end{array} \right] = \left[ \begin{array}{cc} \mathbf{W} & \mathbf{W} \\ \mathbf{F}^{-1}\mathbf{QW} & -\mathbf{F}^{-1}\mathbf{QW} \end{array} \right] \left[ \begin{array}{cc} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{array} \right] \left[ \begin{array}{c} \mathbf{u} \\ \mathbf{d} \end{array} \right]. \tag{5.214}$$

在式 (5.214) 中，令

$$\mathbf{S} = \left[ \begin{array}{c} \mathbf{S}_y \\ \mathbf{S}_x \end{array} \right], \tag{5.215}$$

$$\mathbf{U} = \left[ \begin{array}{c} \mathbf{U}_y \\ \mathbf{U}_x \end{array} \right], \tag{5.216}$$

我们得到以下方程：

$$\left[ \begin{array}{c} \mathbf{S} \\ \mathbf{U} \end{array} \right] = \left[ \begin{array}{cc} \mathbf{W} & \mathbf{W} \\ \mathbf{V} & -\mathbf{V} \end{array} \right] \left[ \begin{array}{cc} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{array} \right] \left[ \begin{array}{c} \mathbf{u} \\ \mathbf{d} \end{array} \right], \tag{5.217}$$

其中 $\mathbf{V} = \mathbf{F}^{-1}\mathbf{Q}\mathbf{W}$。该方程与一维光栅的方程具有相同的形式。因此，可以使用与对称情况下 S 矩阵相同的方法来获得边界条件。

#### 5.3.2 收敛性的改进

在考虑收敛性时，Lalanne [28] 建议

$$\mathbf{G}^{\dagger} = \left[ \begin{array}{cc} \mathbf{K}_x\mathbf{K}_y & \mathbf{A}^{-1} - \mathbf{K}_y^2 \\ \mathbf{K}_x^2 - \mathbf{E} & -\mathbf{K}_x\mathbf{K}_y \end{array} \right] \quad (5.218)$$

应代替 $\mathbf{G}$ 使用，就像一维光栅中 TM 偏振的情况一样。然而，这并没有取得很大成功。另一方面，Li [35] 提出了获得介电常数分布的傅里叶级数的 Toeplitz 矩阵的正确方法。这里我们引入新符号 $\lfloor \cdot \rfloor$ 和 $\lceil \cdot \rceil$ 如下：

$$\lfloor \varepsilon \rfloor_{mn} = \frac{1}{\Lambda_x} \int_0^{\Lambda_x} \varepsilon(x, y) \exp[-i(m - n)K_x x] dx, \quad (5.219)$$

$$\lceil \varepsilon \rceil_{mn} = \frac{1}{\Lambda_y} \int_0^{\Lambda_y} \varepsilon(x, y) \exp[-i(m - n)K_y y] dy. \quad (5.220)$$

得到的 $\lfloor \cdot \rfloor$ 和 $\lceil \cdot \rceil$ 分别是 $y$ 和 $x$ 的函数。我们进一步定义 $\lfloor \lfloor \cdot \rfloor \rfloor$ 和 $\lceil \lceil \cdot \rceil \rceil$ 如下：

$$\lfloor \lfloor \varepsilon \rfloor \rfloor_{mn,pq} = \lfloor \{ [1/\varepsilon]^{-1} \}_{mp} \rfloor_{nq} = \frac{1}{\Lambda_y} \int_0^{\Lambda_y} \{ [1/\varepsilon]^{-1} \}_{mp}(y) \exp[-i(n - q)K_y y] dy, \quad (5.221)$$

$$\lceil \lceil \varepsilon \rceil \rceil_{mn,pq} = \lceil \{ [1/\varepsilon]^{-1} \}_{nq} \rceil_{mp} = \frac{1}{\Lambda_x} \int_0^{\Lambda_x} \{ [1/\varepsilon]^{-1} \}_{nq}(x) \exp[-i(m - p)K_x x] dx. \quad (5.222)$$

利用这些，我们引入一个替代的 $\mathbf{G}$，定义为

$$\mathbf{G}^{\ddagger} = \left[ \begin{array}{cc} \mathbf{K}_x\mathbf{K}_y & \lfloor \lfloor \varepsilon \rfloor \rfloor - \mathbf{K}_y^2 \\ \mathbf{K}_x^2 - \lceil \lceil \varepsilon \rceil \rceil & -\mathbf{K}_x\mathbf{K}_y \end{array} \right]. \quad (5.223)$$

接下来，我们展示矩阵的具体形式。我们将讨论 $\lfloor \lfloor \varepsilon \rfloor \rfloor$ 的情况。首先，在单位胞上对 $1/\varepsilon(x, y)$ 进行二维等间距采样。采样数为 $M \times M$。然而，为了构建 Toeplitz 矩阵，必须满足 $M > 4N + 1$。然后，在 $y$ 方向的每个采样点 $y = y_p$ 处，计算关于 $x$ 的从 $-2N$ 阶到 $2N$ 阶的傅里叶系数，创建 Toeplitz 矩阵，并获得其逆矩阵 $\boldsymbol{\alpha}(y_p)$。然后，将该逆矩阵的元素 $\alpha_{mn}(y_p)$ 排列成一行。对于所有 $y_p$，我们得到以下矩阵：

$$[1/\varepsilon]^{-1} = \begin{bmatrix} \alpha_{11}(y_1) & \alpha_{12}(y_1) & \dots & \alpha_{1,2N+1}(y_1) & \alpha_{21}(y_1) & \dots & \alpha_{2N+1,2N+1}(y_1) \\ \alpha_{11}(y_2) & \alpha_{12}(y_2) & \dots & \alpha_{1,2N+1}(y_2) & \alpha_{21}(y_2) & \dots & \alpha_{2N+1,2N+1}(y_2) \\ \vdots & \vdots & & \vdots & \vdots & & \vdots \\ \vdots & \vdots & & \vdots & \vdots & & \vdots \\ \alpha_{11}(y_M) & \alpha_{12}(y_M) & \dots & \alpha_{1,2N+1}(y_M) & \alpha_{21}(y_M) & \dots & \alpha_{2N+1,2N+1}(y_M) \end{bmatrix} \tag{5.224}$$

接下来，计算关于 $y$（在上述矩阵的垂直方向）的傅里叶系数，并保留到 $\pm 2N$ 阶，我们得到

$$\mathcal{F}_y\left([1/\varepsilon]^{-1}\right) = \begin{bmatrix} \beta_{11}^{(-2N)} & \beta_{12}^{(-2N)} & \dots & \beta_{1,2N+1}^{(-2N)} & \beta_{21}^{(-2N)} & \dots & \beta_{2N+1,2N+1}^{(-2N)} \\ \vdots & \vdots & \ddots & \vdots & \vdots & \ddots & \vdots \\ \beta_{11}^{(-1)} & \beta_{12}^{(-1)} & \dots & \beta_{1,2N+1}^{(-1)} & \beta_{21}^{(-1)} & \dots & \beta_{2N+1,2N+1}^{(-1)} \\ \beta_{11}^{(0)} & \beta_{12}^{(0)} & \dots & \beta_{1,2N+1}^{(0)} & \beta_{21}^{(0)} & \dots & \beta_{2N+1,2N+1}^{(0)} \\ \beta_{11}^{(1)} & \beta_{12}^{(1)} & \dots & \beta_{1,2N+1}^{(1)} & \beta_{21}^{(1)} & \dots & \beta_{2N+1,2N+1}^{(1)} \\ \vdots & \vdots & \ddots & \vdots & \vdots & \ddots & \vdots \\ \beta_{11}^{(2N)} & \beta_{12}^{(2N)} & \dots & \beta_{1,2N+1}^{(2N)} & \beta_{21}^{(2N)} & \dots & \beta_{2N+1,2N+1}^{(2N)} \end{bmatrix}, \tag{5.225}$$

其中 $\mathcal{F}_y$ 表示 $y$ 方向的离散傅里叶变换。通过重新排列这些元素，得到矩阵 $[[\varepsilon]]$ 如下：

$$[[\varepsilon]] = \begin{bmatrix} \beta^{(0)} & \beta^{(-1)} & \dots & \beta^{(-2N)} \\ \beta^{(1)} & \beta^{(0)} & \dots & \beta^{(-2N+1)} \\ \vdots & \vdots & \ddots & \vdots \\ \beta^{(2N)} & \beta^{(2N-1)} & \dots & \beta^{(0)} \end{bmatrix}, \tag{5.226}$$

其中

$$\beta^{(n)} = \begin{bmatrix} \beta_{11}^{(n)} & \beta_{12}^{(n)} & \dots & \beta_{1,2N+1}^{(n)} \\ \beta_{21}^{(n)} & \beta_{22}^{(n)} & \dots & \beta_{2,2N+1}^{(n)} \\ \vdots & \vdots & \ddots & \vdots \\ \beta_{2N+1,1}^{(n)} & \beta_{2N+1,2}^{(n)} & \dots & \beta_{2N+1,2N+1}^{(n)} \end{bmatrix}. \tag{5.227}$$

矩阵 $[[\varepsilon]]$ 是通过重新排列对 $x$ 和 $y$ 的操作顺序得到的。

在 $y$ 方向上进行类似的计算。即

$\mathcal{F}_x\left([1/\varepsilon]^{-1}\right) =$

$$\left[\begin{array}{ccccccc} \gamma_{11}^{(-2N)} & \cdots & \gamma_{11}^{(-1)} & \gamma_{11}^{(0)} & \gamma_{11}^{(1)} & \cdots & \gamma_{11}^{(2N)} \\ \gamma_{12}^{(-2N)} & \cdots & \gamma_{12}^{(-1)} & \gamma_{12}^{(0)} & \gamma_{12}^{(1)} & \cdots & \gamma_{12}^{(2N)} \\ \vdots & \ddots & \vdots & \vdots & \vdots & \ddots & \vdots \\ \gamma_{1,2N+1}^{(-2N)} & \cdots & \gamma_{1,2N+1}^{(-1)} & \gamma_{1,2N+1}^{(0)} & \gamma_{1,2N+1}^{(1)} & \cdots & \gamma_{1,2N+1}^{(2N)} \\ \gamma_{21}^{(-2N)} & \cdots & \gamma_{21}^{(-1)} & \gamma_{21}^{(0)} & \gamma_{21}^{(1)} & \cdots & \gamma_{21}^{(2N)} \\ \vdots & \ddots & \vdots & \vdots & \vdots & \ddots & \vdots \\ \gamma_{2N+1,2N+1}^{(-2N)} & \cdots & \gamma_{2N+1,2N+1}^{(-1)} & \gamma_{2N+1,2N+1}^{(0)} & \gamma_{2N+1,2N+1}^{(1)} & \cdots & \gamma_{2N+1,2N+1}^{(2N)} \end{array}\right]$$

(5.228)

最后，

$$\lceil[\varepsilon]\rceil = \left[\begin{array}{cccc} \gamma_{11} & \gamma_{12} & \cdots & \gamma_{1,2N+1} \\ \gamma_{21} & \gamma_{22} & \cdots & \gamma_{2,2N+1} \\ \vdots & \vdots & \ddots & \vdots \\ \gamma_{2N+1,1} & \gamma_{2N+1,2} & \cdots & \gamma_{2N+1,2N+1} \end{array}\right],$$

(5.229)

$$\gamma_{mn} = \left[\begin{array}{cccc} \gamma_{mn}^{(0)} & \gamma_{mn}^{(-1)} & \cdots & \gamma_{mn}^{(-2N)} \\ \gamma_{mn}^{(1)} & \gamma_{mn}^{(0)} & \cdots & \gamma_{mn}^{(-2N+1)} \\ \vdots & \vdots & \ddots & \vdots \\ \gamma_{mn}^{(2N)} & \gamma_{mn}^{(2N-1)} & \cdots & \gamma_{mn}^{(0)} \end{array}\right].$$

(5.230)

#### 5.3.3 斜坐标系中的二维光栅

对于三角晶格的情况，如图5.5所示的斜坐标系比笛卡尔坐标系更为方便。在三角晶格的计算中使用相同的衍射级次时，使用斜坐标系得到的结果比使用笛卡尔坐标系的结果精度高 $\sqrt{3}$ 倍。

Li [35] 提出了斜坐标系中的RCWA方法。考虑图5.5所示的坐标系，其中 $x_3$ 垂直于纸面。在三角晶格的情况下，$d_1 = d_2$ 且 $\zeta = 30^\circ$，但此方法可以处理 $\zeta = 30^\circ$ 以外的情况。在笛卡尔坐标系中，实空间的基矢量和倒易空间的基矢量方向相同。然而，在斜坐标系中，它们的方向不同。这里使用了协变矢量和逆变矢量的概念。协变基矢量用 $\boldsymbol{b}_1$、$\boldsymbol{b}_2$ 和 $\boldsymbol{b}_3$ 表示。另一方面，逆变基矢量用 $\boldsymbol{b}^1$、$\boldsymbol{b}^2$ 和 $\boldsymbol{b}^3$ 表示（见图5.5）。两者之间的关系如下：

$$\boldsymbol{b}_i \cdot \boldsymbol{b}^j = \delta_i^j, \tag{5.231}$$

其中 $\delta_i^j$ 是克罗内克δ符号。使用这些基矢量，任何矢量 $\boldsymbol{A}$ 都可以表示为：

$$\boldsymbol{A} = x_1 \boldsymbol{b}^1 + x_2 \boldsymbol{b}^2 + x_3 \boldsymbol{b}^3 = x^1 \boldsymbol{b}_1 + x^2 \boldsymbol{b}_2 + x^3 \boldsymbol{b}_3. \tag{5.232}$$

按照惯例，上标矢量具有下标系数，下标矢量具有上标系数。

坐标矢量用协变基矢量表示，而电场、磁场和波矢量用逆变基矢量表示。即，波矢量 $\boldsymbol{k}$ 表示为

$$\boldsymbol{k} = \alpha \boldsymbol{b}^1 + \beta \boldsymbol{b}^2 + \gamma \boldsymbol{b}^3. \tag{5.233}$$

斜坐标系中的波矢量 $[k_1, k_2, k_3]$ 与笛卡尔坐标系中的波矢量 $[k_x, k_y, k_z]$ 之间的关系由下式给出：

$$k_x = \alpha, \tag{5.234}$$
$$k_y = (\beta - \alpha \sin \zeta) / \cos \zeta = \beta \sec \zeta - \alpha \tan \zeta, \tag{5.235}$$
$$k_z = \gamma. \tag{5.236}$$

由这些关系可得，

$$|\boldsymbol{k}|^2 = \frac{\alpha^2 + \beta^2 - 2\alpha\beta \sin \zeta}{\cos^2 \zeta} + \gamma^2 \tag{5.237}$$

二维光栅

113

层 $l$ 中的电场和磁场写为：

$$\boldsymbol{E}^{(l)} = \sum_{m,n} [S_{1mn}^{(l)}(z)\boldsymbol{x}_1 + S_{2mn}^{(l)}(x_3)\boldsymbol{x}_2 + S_{3mn}^{(l)}(x_3)\boldsymbol{x}_3] \exp[i(k_{1m}x_1 + k_{2n}x_2)],$$
(5.238)

$$\boldsymbol{H}^{(l)} = i \left(\frac{\varepsilon_0}{\mu_0}\right)^{1/2} \times \sum_{m,n} [U_{1mn}^{(l)}(x_3)\boldsymbol{x}_1 + U_{2mn}^{(l)}(x_3)\boldsymbol{x}_2 + U_{3mn}^{(l)}(x_3)\boldsymbol{x}_3] \exp[i(k_{1m}x_1 + k_{2n}x_2)],$$
(5.239)

其中 $k_{1m} = k_{10} + mK_1$，$k_{2n} = k_{20} + nK_2$，$K_1 = 2\pi/\Lambda_1$，$K_2 = 2\pi/\Lambda_2$。$k_{10}$ 和 $k_{20}$ 是入射光面内波矢量的分量。与之前一样，此后省略右肩上的上标 $(l)$。根据麦克斯韦方程（法拉第方程，公式 (5.4)），

$$\frac{\partial E_3}{\partial x_2} - \frac{\partial E_2}{\partial x_3} = i\omega\mu_0 \sec \zeta (H_1 - \sin \zeta H_2),$$
(5.240)

$$\frac{\partial E_1}{\partial x_3} - \frac{\partial E_3}{\partial x_1} = i\omega\mu_0 \sec \zeta (H_2 - \sin \zeta H_1),$$
(5.241)

$$\frac{\partial E_2}{\partial x_1} - \frac{\partial E_1}{\partial x_2} = i\omega\mu_0 \cos \zeta H_3$$
(5.242)

将公式 (5.238) 和 (5.239) 代入公式 (5.240)、(5.41) 和 (5.242)，我们得到以下矩阵方程：

$$i\boldsymbol{K}_2\boldsymbol{S}_3 - \boldsymbol{S}'_2 = -\sec \zeta (\boldsymbol{U}_1 - \sin \zeta \boldsymbol{U}_2),$$
(5.243)

$$\boldsymbol{S}'_1 - i\boldsymbol{K}_1\boldsymbol{S}_3 = -\sec \zeta (\boldsymbol{U}_2 - \sin \zeta \boldsymbol{U}_1),$$
(5.244)

$$i\boldsymbol{K}_1\boldsymbol{S}_2 - i\boldsymbol{K}_2\boldsymbol{S}_1 = -\cos \zeta \boldsymbol{U}_3,$$
(5.245)

其中撇号 $'$ 表示对 $k_0x_3$ 的导数。矩阵 $\boldsymbol{K}_1$ 和 $\boldsymbol{K}_2$ 分别是 $k_{1m}/k_0$ 和 $k_{2n}/k_0$ 的对角矩阵。根据麦克斯韦方程（安培方程，公式 (5.7)），

$$\frac{\partial H_3}{\partial x_2} - \frac{\partial H_2}{\partial x_3} = -i\omega\varepsilon_0\varepsilon(x_1, x_2) \sec \zeta (E_1 - \sin \zeta E_2),$$
(5.246)

$$\frac{\partial H_1}{\partial x_3} - \frac{\partial H_3}{\partial x_1} = -i\omega\varepsilon_0\varepsilon(x_1, x_2) \sec \zeta (E_2 - \sin \zeta E_1),$$
(5.247)

$$\frac{\partial H_2}{\partial x_1} - \frac{\partial H_1}{\partial x_2} = -i\omega\varepsilon_0\varepsilon(x_1, x_2) \cos \zeta E_3$$
(5.248)

接下来，我们将介电常数 $\varepsilon(x_1, x_2)$ 表示为其傅里叶级数：

$$\varepsilon(x_1, x_2) = \sum_{p,q} \varepsilon_{p,q} \exp[i(pK_1x_1 + qK_2x_2)].$$
(5.249)

将公式 (5.238)、(5.239) 和 (5.249) 代入公式 (5.246)、(5.247) 和 (5.248)，我们得到矩阵形式：

$$i\mathbf{K}_2\mathbf{U}_3 - \mathbf{U}'_2 = -\mathbf{E}\sec\zeta(\mathbf{S}_1 - \sin\zeta\mathbf{S}_2)$$
$$\mathbf{U}'_1 - i\mathbf{K}_1\mathbf{U}_3 = -\mathbf{E}\sec\zeta(\mathbf{S}_2 - \sin\zeta\mathbf{S}_1)$$
$$i\mathbf{K}_1\mathbf{U}_2 - i\mathbf{K}_2\mathbf{U}_1 = -\mathbf{E}\cos\zeta\mathbf{S}_3$$

其中矩阵 $\mathbf{E}$ 是通过将公式 (5.196) 和 (5.197) 中的 $\varepsilon_{p,q}$ 替换为公式 (5.249) 中的 $\varepsilon_{p,q}$ 得到的。

由公式 (5.243)、(5.244) 和 (5.252)，消去 $\mathbf{S}_3$ 得到

$$\cos\zeta \begin{bmatrix} \mathbf{S}'_2 \\ \mathbf{S}'_1 \end{bmatrix} = \mathbf{F} \begin{bmatrix} \mathbf{U}_2 \\ \mathbf{U}_1 \end{bmatrix} = \begin{bmatrix} \mathbf{K}_2\mathbf{E}^{-1}\mathbf{K}_1 - \sin\zeta\mathbf{I} & \mathbf{I} - \mathbf{K}_2\mathbf{E}^{-1}\mathbf{K}_2 \\ \mathbf{K}_1\mathbf{E}^{-1}\mathbf{K}_1 - \mathbf{I} & \sin\zeta\mathbf{I} - \mathbf{K}_1\mathbf{E}^{-1}\mathbf{K}_2 \end{bmatrix} \begin{bmatrix} \mathbf{U}_2 \\ \mathbf{U}_1 \end{bmatrix}.$$

类似地，由公式 (5.245)、(5.250) 和 (5.251)，消去 $\mathbf{U}_3$ 得到

$$\cos\zeta \begin{bmatrix} \mathbf{U}'_2 \\ \mathbf{U}'_1 \end{bmatrix} = \mathbf{G} \begin{bmatrix} \mathbf{S}_2 \\ \mathbf{S}_1 \end{bmatrix} = \begin{bmatrix} \mathbf{K}_1\mathbf{K}_2 - \sin\zeta\mathbf{E} & \mathbf{E} - \mathbf{K}_2^2 \\ \mathbf{K}_1^2 - \mathbf{E} & \sin\zeta\mathbf{E} - \mathbf{K}_1\mathbf{K}_2 \end{bmatrix} \begin{bmatrix} \mathbf{S}_2 \\ \mathbf{S}_1 \end{bmatrix}.$$

将公式 (5.254) 代入公式 (5.253) 两边对 $k_0x_3$ 的导数，我们得到

$$\cos^2\zeta \begin{bmatrix} \mathbf{S}''_2 \\ \mathbf{S}''_1 \end{bmatrix} = \mathbf{FG} \begin{bmatrix} \mathbf{S}_2 \\ \mathbf{S}_1 \end{bmatrix}.$$

对于无调制的均匀介电常数层，

$$\mathbf{F} = \begin{bmatrix} \frac{1}{\varepsilon}\mathbf{K}_1\mathbf{K}_2 - \sin\zeta\mathbf{I} & \mathbf{I} - \frac{1}{\varepsilon}\mathbf{K}_2^2 \\ \frac{1}{\varepsilon}\mathbf{K}_1^2 - \mathbf{I} & \sin\zeta\mathbf{I} - \frac{1}{\varepsilon}\mathbf{K}_1\mathbf{K}_2 \end{bmatrix},$$
$$\mathbf{G} = \begin{bmatrix} \mathbf{K}_1\mathbf{K}_2 - \varepsilon\sin\zeta\mathbf{I} & \varepsilon\mathbf{I} - \mathbf{K}_2^2 \\ \mathbf{K}_1^2 - \varepsilon\mathbf{I} & \varepsilon\sin\zeta\mathbf{I} - \mathbf{K}_1\mathbf{K}_2 \end{bmatrix},$$
$$\mathbf{FG} = \begin{bmatrix} \mathbf{K}_1^2 + \mathbf{K}_2^2 - 2\sin\zeta\mathbf{K}_1\mathbf{K}_2 - \varepsilon\cos^2\zeta\mathbf{I} & \mathbf{O} \\ \mathbf{O} & \mathbf{K}_1^2 + \mathbf{K}_2^2 - 2\sin\zeta\mathbf{K}_1\mathbf{K}_2 - \varepsilon\cos^2\zeta\mathbf{I} \end{bmatrix}.$$

为了提高收敛性，可以使用 $\mathbf{G}^{\ddagger}$ 代替 $\mathbf{G}$：

$$\mathbf{G}^{\ddagger} = \begin{bmatrix} \mathbf{K}_1\mathbf{K}_2 - \sin\zeta\mathbf{A}^{-1} & (\cos^2\zeta\lfloor\lfloor\varepsilon\rfloor\rfloor + \sin^2\zeta\mathbf{A}^{-1}) - \mathbf{K}_2^2 \\ \mathbf{K}_1^2 - (\cos^2\zeta\lfloor\lfloor\varepsilon\rfloor\rfloor + \sin^2\zeta\mathbf{A}^{-1}) & \sin\zeta\mathbf{A}^{-1} - \mathbf{K}_1\mathbf{K}_2 \end{bmatrix}$$

其中矩阵 $\mathbf{A}$ 是通过将公式 (5.196) 和 (5.197) 中的 $\varepsilon_{p,q}$ 替换为介电常数倒数的傅里叶系数 $\tilde{\varepsilon}_{p,q}$ 得到的。

由下式给出的常数

$$\frac{1}{\varepsilon(x_1, x_2)} = \sum_{p,q} \tilde{\varepsilon}_{p,q} \exp[i(pK_1x_1 + qK_2x_2)].$$

令 $q_j^2 \cos^2 \zeta$ 为方程 (5.255) 中矩阵 $\mathbf{FG}$ 的特征值，$w_{jk}$ 为特征向量（$j,k = 1,2,\dots,2(2N+1)^2$），则 $S_1$ 和 $S_2$ 由下式给出

$$S_{2,k}(x_3) = \sum_{j=1}^{2(2N+1)^2} w_{jk}[u_j \exp(k_0 q_j x_3) + d_j \exp(-k_0 q_j x_3)],$$

其中 $k = 1, \dots, (2N+1)^2$

$$S_{1,k}(x_3) = \sum_{j=1}^{2(2N+1)^2} w_{jk}[u_j \exp(k_0 q_j x_3) + d_j \exp(-k_0 q_j x_3)],$$

其中 $k = 1, \dots, (2N+1)^2$

上述两式可以写成矩阵形式

$$\begin{bmatrix} S_2 \\ S_1 \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \end{bmatrix} \begin{bmatrix} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{bmatrix} \begin{bmatrix} u \\ d \end{bmatrix}.$$

将方程 (5.263) 代入方程 (5.253) 得到

$$\begin{bmatrix} U_2 \\ U_1 \end{bmatrix} = \cos \zeta \mathbf{F}^{-1} \begin{bmatrix} \mathbf{QW} & -\mathbf{QW} \end{bmatrix} \begin{bmatrix} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{bmatrix} \begin{bmatrix} u \\ d \end{bmatrix}$$

最终得到以下方程：

$$\begin{bmatrix} S_2 \\ S_1 \\ U_2 \\ U_1 \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \\ \cos \zeta \mathbf{F}^{-1}\mathbf{QW} & -\cos \zeta \mathbf{F}^{-1}\mathbf{QW} \end{bmatrix} \begin{bmatrix} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{bmatrix} \begin{bmatrix} u \\ d \end{bmatrix}.$$

在方程 (5.265) 中，令

$$S = \begin{bmatrix} S_2 \\ S_1 \end{bmatrix}$$

$$U = \begin{bmatrix} U_2 \\ U_1 \end{bmatrix},$$

我们得到以下方程

$$\begin{bmatrix} S \\ U \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \\ \cos \zeta \mathbf{F}^{-1}\mathbf{QW} & -\cos \zeta \mathbf{F}^{-1}\mathbf{QW} \end{bmatrix} \begin{bmatrix} \mathbf{\Phi}_+ & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_- \end{bmatrix} \begin{bmatrix} u \\ d \end{bmatrix}.$$

后续步骤与之前相同。

### 5.4 RCWA 的局限性

在 RCWA 方法中，计算是通过用阶梯形状近似任意光栅形状来进行的。例如，如果一层的厚度足够小且层数足够多，正弦或锯齿形光栅能否以足够小的误差进行计算？这个问题由 Popov 等人 [29] 讨论过。在金属光栅的 TM 偏振情况下，这个问题变得更加突出。

他们用不同层数的阶梯近似了具有正弦表面形状的铝衍射光栅，并研究了收敛性。他们发现，收敛所需的傅里叶级数（衍射级次）的阶数随着层数的增加而增加，即随着一层厚度的减小而增加。其原因在于，在 TM 偏振中，电场的不连续性导致电荷集中在光栅边缘，产生电场峰值（局域表面等离子体激元）。随着层变薄，这个峰值的宽度变小。因此，表示它所需的傅里叶级数的阶数也随之增加。这个问题的出现是因为在阶梯近似中，界面总是包含直角拐角。

### 5.5 程序代码示例

一维 RCWA 的示例程序 (rcwa.py) 如附录中的程序 A.5 所示。函数 `Rcwa1d(pol, lambda0, kx0, period, layer, norder)` 是 RCWA 的主体。各参数含义如下：

- pol：入射光的偏振，‘s’ 或 ‘p’。
- lambda0：入射光在真空中的波长，单位为 μm。
- kx0：入射光的面内波数，单位为 1/μm。
- period：光栅的周期，单位为 μm。
- layer：光栅的结构（见下文）。
- norder：计算中考虑的总衍射级次（对于 ±N 级，为 2N+1）。

给出光栅（一维周期结构）结构的层由双层列表结构给出，如下所示：

```
layer = ((d_0, n_{00}, w_{00}), (d_1, n_{10}, w_{10}, n_{11}, w_{11}, ...),
         (d_2, n_{20}, w_{20}, n_{21}, w_{21}, ...), ...)
```

其中 $d_l$ 是第 $l$ 层的厚度，$n_{li}$ 是构成第 $l$ 层一个周期的第 $i$ 种介质的（复）折射率，$w_{li}$ 是构成第 $l$ 层一个周期的第 $i$ 种介质的宽度归一化到周期的量。一个周期的起点可以是任意的，但所有层必须相同。在图 5.6 所示的示例光栅中，

$layer = ((0, n_s, 1), (d_1, n_s, w_{10}, n_c, w_{11}, n_s, w_{12}),$
$(d_2, n_s, w_{20}, n_c, w_{21}), (0, n_c, 1))$。

第一层和最后一层的厚度以及第二个及后续介质被忽略。

**图 5.6**
一维周期结构（衍射光栅）的模型和参数。

**图 5.7**
计算得到的透射和反射衍射效率的波长依赖性。

一个示例结构的计算结果如图 5.7 所示。假设的结构是一个一维光栅，参数为 $d_1 = d_2 = 0.25 \mu m$，$n_s = 1.5$，$n_c = 1.0$，$w_{10} = 1/2$，$w_{11} = 1/3$，$w_{12} = 1/6$，$w_{20} = 1/3$，$w_{21} = 2/3$，以及 Λ = 1 μm。计算中考虑的衍射级次设置为 2N + 1 = 21。入射光为 TM(p) 偏振，入射角为 30°。注意，当入射光和衍射光的面内波数与光栅矢量重合时，矩阵会变得奇异，因此无法用 RCWA 进行计算。因此，入射光的波长从 0.5 μm 略微偏移以避免这种情况。

## 6 FDTD（时域有限差分）方法

FDTD（时域有限差分）方法是由 Yee 发明的用于计算电磁场的数值方法。该方法具有以下优点：
(1) 建模与物体几何形状无关。
(2) 可以获得时间响应。
(3) 易于编程，适合并行计算。
作为这些优点的交换，FDTD 方法也有以下缺点
(4) 需要大的内存容量和长的计算时间。
(5) 精度不是很高。

### 6.1 引言

在 FDTD 方法中，电场和磁场以及介电常数和磁导率被离散化，并用称为 Yee 网格的特殊网格上的点的值来表示，其中定义电场和磁场的点是互斥的 [36]。此外，在时间离散化中，定义电场的时间和定义磁场的时间彼此不同。FDTD 方法计算在这些网格点上给定的初始电磁场的时间演化。
一维 (1D) 情况下 Yee 网格的示例如图 6.1 所示。这是在 $z$ 轴上只有 $x$ 方向的 $E_x$ 电场分量和 $y$ 方向的 $H_y$ 磁场分量的情况，表示为

$$E_x|_k^n = E_x(k\Delta z, n\Delta t),$$
$$H_y|_{k+\frac{1}{2}}^{n+\frac{1}{2}} = H_y\left[\left(k+\frac{1}{2}\right)\Delta z, \left(n+\frac{1}{2}\right)\Delta t\right],$$

其中 $\Delta z$ 和 $\Delta t$ 分别是 $z$ 方向和时间的采样间隔。在 FDTD 中，电场 $E_x|_k^n$ 是由电场 $E_x|_k^{n-1}$ 和磁场 $H_y|_{k-\frac{1}{2}}^{n-1/2}$ 与 $H_y|_{k+\frac{1}{2}}^{n-1/2}$ 计算得到的。磁场 $H_y|_{k+\frac{1}{2}}^{n+1/2}$ 是由磁场 $H_y|_{k+1/2}^{n-1/2}$ 和电场 $E_x|_k^n$ 与 $E_x|_{k+1}^n$ 计算得到的。重复相同的计算以获得场的时间演化。

**图 6.1**
一维 FDTD。

### 6.2 离散化与时间演化

一般三维 (3D) 空间的 Yee 网格如图 6.2 所示。麦克斯韦方程组的安培定律和法拉第定律

$$\nabla \times \boldsymbol{H} = \varepsilon_0 \varepsilon \frac{\partial \boldsymbol{E}}{\partial t} + \sigma \boldsymbol{E}$$ (6.3)

$$\nabla \times \boldsymbol{E} = -\mu_0 \mu \frac{\partial \boldsymbol{H}}{\partial t}$$ (6.4)

用于时间演化，其中 $\boldsymbol{E}$ 和 $\boldsymbol{H}$ 分别是电场和磁场矢量，$\varepsilon_0$、$\mu_0$、$\varepsilon$、$\mu$ 和 $\sigma$ 分别是真空介电常数、真空磁导率、相对介电常数、相对磁导率和电导率。在 FDTD 中，这些方程中关于时间和空间的微分运算被中心差分所取代。如果我们从方程 (6.3) 中取出 $x$ 分量，我们得到

$$\varepsilon_0 \varepsilon \frac{\partial E_x}{\partial t} + \sigma E_x = \frac{\partial H_z}{\partial y} - \frac{\partial H_y}{\partial z}.$$ (6.5)

离散化与时间演化

![](img/6257e3cb567c70d58857dd6a4dda7f8d_133_0.png)

图 6.2
三维空间的 Yee 网格。

将式 (6.5) 中的导数替换为中心差分，我们得到

$$\varepsilon_0 \varepsilon \frac{E_x|_{i+\frac{1}{2},j,k}^n - E_x|_{i+\frac{1}{2},j,k}^{n-1}}{\Delta t} + \sigma \frac{E_x|_{i+\frac{1}{2},j,k}^n + E_x|_{i+\frac{1}{2},j,k}^{n-1}}{2}$$
$$= \frac{H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}}}{\Delta y} - \frac{H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}}}{\Delta z}, \quad (6.6)$$

$$E_x|_{i+\frac{1}{2},j,k}^n = \left( \frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t} \right) E_x|_{i+\frac{1}{2},j,k}^{n-1}$$
$$+ \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta y} \right] \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right)$$
$$- \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta z} \right] \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right). \quad (6.7)$$

对于 $y$ 和 $z$ 分量，同理可得，

$$E_y|_{i,j+\frac{1}{2},k}^n = \left( \frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t} \right) E_y|_{i,j+\frac{1}{2},k}^{n-1}$$
$$+ \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta z} \right] \left( H_x|_{i,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x|_{i,j+\frac{1}{2},k-\frac{1}{2}}^{n-\frac{1}{2}} \right)$$
$$- \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta x} \right] \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i-\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} \right), \quad (6.8)$$

$$E_z|_{i,j,k+\frac{1}{2}}^n = \left(\frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t}\right) E_z|_{i,j,k+\frac{1}{2}}^{n-1} + \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta x}\right] \left(H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}}\right) - \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta y}\right] \left(H_x|_{i,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x|_{i,j-\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}}\right). \quad (6.9)$$

同样的规则用于离散化式 (6.4)。如果我们取出 $x$ 分量，我们得到

$$\mu_0\mu \frac{\partial H_x}{\partial t} = -\left(\frac{\partial E_z}{\partial y} - \frac{\partial E_y}{\partial z}\right), \quad (6.10)$$

$$\mu_0\mu \frac{H_x|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n+\frac{1}{2}} - H_x|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}}}{\Delta t} = -\left(\frac{E_z|_{i+1,j+\frac{1}{2},k}^n - E_z|_{i,j+\frac{1}{2},k}^n}{\Delta y} - \frac{E_y|_{i+\frac{1}{2},j+1,k}^n - E_y|_{i+\frac{1}{2},j,k}^n}{\Delta z}\right), \quad (6.11)$$

$$H_x|_{i,j+\frac{1}{2},k+\frac{1}{2}}^{n+\frac{1}{2}} = H_x|_{i,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - \left(\frac{\Delta t}{\mu_0\mu\Delta y}\right) \left(E_z|_{i,j+1,k+\frac{1}{2}}^n - E_z|_{i,j,k+\frac{1}{2}}^n\right) + \left(\frac{\Delta t}{\mu_0\mu\Delta z}\right) \left(E_y|_{i,j+\frac{1}{2},k+1}^n - E_y|_{i,j+\frac{1}{2},k}^n\right). \quad (6.12)$$

对于 $y$ 和 $z$ 分量，同理可得，

$$H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n+\frac{1}{2}} = H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - \left(\frac{\Delta t}{\mu_0\mu\Delta z}\right) \left(E_x|_{i+\frac{1}{2},j,k+1}^n - E_x|_{i+\frac{1}{2},j,k}^n\right) + \left(\frac{\Delta t}{\mu_0\mu\Delta x}\right) \left(E_z|_{i+1,j,k+\frac{1}{2}}^n - E_z|_{i,j,k+\frac{1}{2}}^n\right), \quad (6.13)$$

$$H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n+\frac{1}{2}} = H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - \left(\frac{\Delta t}{\mu_0\mu\Delta x}\right) \left(E_y|_{i+1,j+\frac{1}{2},k}^n - E_y|_{i,j+\frac{1}{2},k}^n\right) + \left(\frac{\Delta t}{\mu_0\mu\Delta y}\right) \left(E_x|_{i+\frac{1}{2},j+1,k}^n - E_x|_{i+\frac{1}{2},j,k}^n\right). \quad (6.14)$$

在 FDTD 中，电场的时间演化使用式 (6.7)–(6.9) 计算，磁场的时间演化使用式 (6.12)–(6.14) 计算。重复这些计算以获得三维空间中电磁场分布的时间演化。

#### 6.2.1 在计算机上

![](img/6257e3cb567c70d58857dd6a4dda7f8d_135_0.png)

图 6.3
计算机数组上的 Yee 晶格。

在实际计算中，电磁场、介电常数和磁导率存储在程序代码的数组中。然而，数组没有半整数下标，因此必须存储在具有整数下标的数组中。通常，常见的是将它们存储在下标不包含 1/2 的数组中。这种情况下的 Yee 晶格如图 6.3 所示。使用这种下标，式 (6.7)–(6.9) 变为：

$$E_x|_{i,j,k}^n = \left(\frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t}\right) E_x|_{i,j,k}^{n-1} + \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta y}\right] \left(H_z|_{i,j,k}^{n-\frac{1}{2}} - H_z|_{i,j-1,k}^{n-\frac{1}{2}}\right) - \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta z}\right] \left(H_y|_{i,j,k}^{n-\frac{1}{2}} - H_y|_{i,j,k-1}^{n-\frac{1}{2}}\right), \quad (6.15)$$

$$E_y|_{i,j,k}^n = \left(\frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t}\right) E_y|_{i,j,k}^{n-1} + \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta z}\right] \left(H_x|_{i,j,k}^{n-\frac{1}{2}} - H_x|_{i,j,k-1}^{n-\frac{1}{2}}\right) - \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta x}\right] \left(H_z|_{i,j,k}^{n-\frac{1}{2}} - H_z|_{i-1,j,k}^{n-\frac{1}{2}}\right), \quad (6.16)$$

$$E_z|_{i,j,k}^n = \left( \frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t} \right) E_z|_{i,j,k}^{n-1} + \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta x} \right] \left( H_y|_{i,j,k}^{n-\frac{1}{2}} - H_y|_{i-1,j,k}^{n-\frac{1}{2}} \right) - \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta y} \right] \left( H_x|_{i,j,k}^{n-\frac{1}{2}} - H_x|_{i,j-1,k}^{n-\frac{1}{2}} \right), \quad (6.17)$$

而式 (6.12)–(6.14) 变为

$$H_x|_{i,j,k}^{n+\frac{1}{2}} = H_x|_{i,j,k}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0\mu\Delta y} \right) \left( E_z|_{i,j+1,k}^n - E_z|_{i,j,k}^n \right) + \left( \frac{\Delta t}{\mu_0\mu\Delta z} \right) \left( E_y|_{i,j,k+1}^n - E_y|_{i,j,k}^n \right), \quad (6.18)$$
$$H_y|_{i,j,k}^{n+\frac{1}{2}} = H_y|_{i,j,k}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0\mu\Delta z} \right) \left( E_x|_{i,j,k+1}^n - E_x|_{i,j,k}^n \right) + \left( \frac{\Delta t}{\mu_0\mu\Delta x} \right) \left( E_z|_{i+1,j,k}^n - E_z|_{i,j,k}^n \right), \quad (6.19)$$
$$H_z|_{i,j,k}^{n+\frac{1}{2}} = H_z|_{i,j,k}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0\mu\Delta x} \right) \left( E_y|_{i+1,j,k}^n - E_y|_{i,j,k}^n \right) + \left( \frac{\Delta t}{\mu_0\mu\Delta y} \right) \left( E_x|_{i,j+1,k}^n - E_x|_{i,j,k}^n \right). \quad (6.20)$$

作为时间序列数据，只需要存储最后两个时间步的场，即 $\boldsymbol{E}^{n-1}$、$\boldsymbol{E}^n$、$\boldsymbol{H}^{n-\frac{1}{2}}$ 和 $\boldsymbol{H}^{n+\frac{1}{2}}$。

#### 6.2.2 单元尺寸与时间步长

在实际计算中，一个重要的问题是单元尺寸和时间步长应该取多大。自然地，必须满足奈奎斯特采样定理，因此单元尺寸必须小于计算域内最短波长的一半。单元尺寸越小，称为网格色散的误差就越小，精度就越高。在实际计算中，使单元尺寸小于最短波长的十分之一就足够了。然而，在处理等离子体激元等纳米区域结构时，这个尺寸不足以表示精细形状，通常使用 10 nm、5 nm 甚至更小的单元尺寸。

现在，一旦确定了单元尺寸，就需要相应的时间步长。为了使解在时间演化上稳定，

#### 6.2.3 物体在Yee网格上的放置

首先，我们来讨论E单元和H单元。如图6.4所示，E单元是电场定义在边中点的单元，而H单元是磁场定义在边中点的单元。

现在，要放置一个物体，必须根据物体的形状和位置，在Yee网格上设置其介电常数和磁导率。通常，使用的是电场定义位置处的物体介电常数，以及磁场定义位置处的物体磁导率。然而，这里会出现一个问题。以图6.5所示的$E_z$位置处的介电常数为例。图6.5(a)是四个具有不同相对介电常数的物体在$E_z|_{i,j,k+1/2}$定义位置处接触的情况。此时，可以使用介电常数：

$$\varepsilon_{i,j,k+1/2} = \frac{1}{4}(\varepsilon_1 + \varepsilon_2 + \varepsilon_3 + \varepsilon_4) \qquad (6.22)$$

在如图6.5(b)所示的一般情况下，使用以每种介电常数物体所占面积为权重的介电常数平均值就足够了。然而，当实际物体的介电常数被设置到Yee网格上时，用这种方法计算介电常数的编程会很繁琐。因此，通常的做法是将物体形状近似为E单元的集合，并将属于这些E单元的所有电场定义位置处的介电常数设置为相同的值。在这种情况下，不同介电常数物体边界处的理想介电常数应该是上述的平均值，但实践中仍存在复杂问题，例如，如何编程设置非色散物体与遵循Drude色散的物体之间边界处的介电常数。因此，一个更简单的方法是使用最后放置的物体的介电常数，而不是边界处的平均介电常数。

由于FDTD方法本身不是一种非常精确的计算方法，使用这种粗略近似不会导致精度显著下降。为了提高精度，减小单元尺寸是有效的。

#### 6.2.4 完美电导体与完美磁导体

在完美导体内部，电场和磁场均为零。此外，在完美电导体（PEC）表面，电场方向总是垂直于表面，其切向分量为零。类似地，在完美磁导体表面，磁场方向总是垂直于表面，其切向分量为零。我们将以PEC为例，说明这些完美导体表面的电磁场在时间演化中如何处理。

如果完美电导体的表面位于$x = $ PEC处，并且与E单元边界重合，如图6.6(a)所示，那么很简单：

$E_y|_{\text{PEC}} = 0, \quad E_z|_{\text{PEC}} = 0.$

另一方面，如果H单元边界与PEC表面重合，如图6.6(b)所示，则需要一点技巧。这是因为用于时间演化PEC表面上磁场切向分量$H_y$和$H_z$所必需的$E_z$和$E_y$的一部分位于PEC内部，无法计算。为了解决这个问题，利用了PEC表面的镜像效应，即：

$E_y|_{\text{PEC}+\frac{1}{2}} = -E_y|_{\text{PEC}-\frac{1}{2}},$
$E_z|_{\text{PEC}+\frac{1}{2}} = -E_z|_{\text{PEC}-\frac{1}{2}},$

将这些关系代入方程(6.13)和(6.14)，在垂直于$x$轴的PEC表面上，我们得到：

$$H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n+\frac{1}{2}} = H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta z} \right) \left( E_x|_{i+\frac{1}{2},j,k+1}^n - E_x|_{i+\frac{1}{2},j,k}^n \right) - 2 \left( \frac{\Delta t}{\mu_0 \mu \Delta x} \right) E_z|_{i,j,k+\frac{1}{2}}^n \qquad (6.26)$$

$$H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n+\frac{1}{2}} = H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} + 2 \left( \frac{\Delta t}{\mu_0 \mu \Delta x} \right) E_y|_{i,j+\frac{1}{2},k}^n + \left( \frac{\Delta t}{\mu_0 \mu \Delta y} \right) \left( E_x|_{i+\frac{1}{2},j+1,k}^n - E_x|_{i+\frac{1}{2},j,k}^n \right). \qquad (6.27)$$

对于完美磁导体的情况，可以使用相同的方法。

#### 6.2.5 利用系统对称性降低计算复杂度

如果整个系统存在对称性，计算复杂度可以降低到1/2、1/4甚至1/8。假设物体和介质的介电常数和磁导率分布关于包含系统中心的平面对称。电场和磁场不可能同时具有镜像对称性。这是因为它们构成一个右手系，所以如果电场是对称的，那么磁场将是反对称的。反之，如果磁场是对称的，那么电场就是反对称的。以图6.7(a)所示的物体和入射电场关于$x = 0$平面对称的情况为例。此时，磁场关于$x = 0$平面是反对称的，电场和磁场之间的关系如下：

$$E_x(-x, y, z) = -E_x(x, y, z),$$
$$E_y(-x, y, z) = E_y(x, y, z),$$
$$E_z(-x, y, z) = E_z(x, y, z),$$
(6.28)

$$H_x(-x, y, z) = H_x(x, y, z),$$
$$H_y(-x, y, z) = -H_y(x, y, z),$$
$$H_z(-x, y, z) = -H_z(x, y, z).$$
(6.29)

因此，在$x = 0$平面上，反对称场为零。具体来说，

$$E_x(0, y, z) = 0,$$
$$H_y(0, y, z) = 0,$$
$$H_z(0, y, z) = 0.$$
(6.30)

通过在$x = 0$平面的一侧放置完美磁导体（PMC），可以自动满足此条件。另一方面，如果电场是反对称的，如图6.7(b)所示，则情况相反，

$$H_x(0, y, z) = 0,$$
$$E_y(0, y, z) = 0,$$
$$E_z(0, y, z) = 0.$$
(6.31)

通过在$x = 0$平面的一侧放置PEC，可以自动满足此条件。在这两种情况下，我们都可以看到，我们只需要计算系统$x \ge 0$或$x \le 0$的半区域。此外，如果$x = 0$和$y = 0$平面都是镜像对称中心，如图6.7(c)所示，我们可以通过在各自的对称平面上放置完美磁导体和完美电导体，将计算量减少到四分之一。

为了在$x = 0$平面的一侧设置完美磁导体和完美电导体，在前一种情况下，H单元边界必须与$x = 0$重合；在后一种情况下，E单元边界必须与$x = 0$重合。E单元和H单元的定义如图6.4所示，用于电场的定义位置。但是，如果我们想对同一个系统计算对称和反对称情况，就需要为每种对称性将Yee网格相对于物体的位置进行平移。如果不想这样做，那么就需要与上一节描述的相同的技巧。

考虑E单元边界与$x = 0$平面对齐的情况。如果电场是反对称的，我们只需要在$x = 0$平面上放置一个完美电导体。接下来，考虑电场是对称的情况。如上所述，在$x = 0$平面上必须满足的条件是：

$$E_x = H_y = H_z = 0.$$
(6.32)

然而，在Yee网格中，这些值在 $x = 0$ 平面上并未定义。因此，我们只能使用 $x = \pm \Delta x/2$ 处的值。根据对称性，我们得到

$$H_y \left( -\frac{\Delta x}{2}, y, z \right) = -H_y \left( \frac{\Delta x}{2}, y, z \right), \quad (6.33)$$
$$H_z \left( -\frac{\Delta x}{2}, y, z \right) = -H_z \left( \frac{\Delta x}{2}, y, z \right). \quad (6.34)$$

考虑物体定义在 $x \ge 0$ ($i \ge 0$) 区域的情况。利用式 (6.33) 和 (6.34) 以及式 (6.8) 和 (6.9) 之间的关系，我们得到

$$E_y|_{0,j+\frac{1}{2},k}^n = \left( \frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t} \right) E_y|_{0,j+\frac{1}{2},k}^{n-1} + \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta z} \right] \left( H_x|_{0,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x|_{0,j+\frac{1}{2},k-\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta x} \right] \left( 2H_z|_{\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} \right), \quad (6.35)$$
$$E_z|_{0,j,k+\frac{1}{2}}^n = \left( \frac{2\varepsilon_0\varepsilon - \sigma\Delta t}{2\varepsilon_0\varepsilon + \sigma\Delta t} \right) E_z|_{0,j,k+\frac{1}{2}}^{n-1} + \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta x} \right] \left( 2H_y|_{\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left[ \frac{2\Delta t}{(2\varepsilon_0\varepsilon + \sigma\Delta t)\Delta y} \right] \left( H_x|_{0,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x|_{0,j-\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} \right). \quad (6.36)$$

我们可以根据这些方程计算 $x = 0$ 处的 $E_y$ 和 $E_z$。

### 6.3 色散介质

在处理介电材料时，如果介电常数在感兴趣的频率区域内是常数，通常问题不大。然而，对于金属，介电常数（理想情况下）遵循德鲁德色散，因此在大多数情况下不能忽略色散（介电常数的频率依赖性）。此外，在单频计算中，人们可能认为具有负相对介电常数的介质（如金属）可以采用 $\sigma/\omega$ 的形式处理，使用电导率 $\sigma$ 和角频率 $\omega$ 而无需考虑色散，但在实际的时间演化计算中，场会迅速发散。

处理色散介质最常用的方法是递归卷积（RC）方法、分段线性递归卷积（PLRC）方法（RC方法的扩展）以及辅助微分方程（ADE）方法。这里描述应用范围广泛的ADE方法。讨论德鲁德和洛伦兹色散。

#### 6.3.1 德鲁德色散

相对介电常数 $\varepsilon$ 由下式给出

$$\varepsilon(\omega) = \varepsilon_{\infty} + \chi(\omega) \quad (6.37)$$

其中 $\varepsilon_{\infty}$ 是频率趋于无穷大时的相对介电常数，$\chi(\omega)$ 是电极化率。在德鲁德色散介质中，电极化率 $\chi(\omega)$ 由下式给出，

$$\chi(\omega) = -\frac{\omega_p^2}{\omega^2 + i\Gamma\omega} \quad (6.38)$$

其中 $\omega_p$ 是等离子体频率，$\Gamma$ 是阻尼常数。极化强度 $\boldsymbol{P}$ 与电极化率 $\chi$ 之间的关系是

$$\boldsymbol{P} = \varepsilon_0 \chi \boldsymbol{E}, \quad (6.39)$$

极化电流 $\boldsymbol{J}$ 与极化强度 $\boldsymbol{P}$ 之间的关系是

$$\boldsymbol{J} = \frac{\partial \boldsymbol{P}}{\partial t}. \quad (6.40)$$

由这些关系，得到

$$\boldsymbol{J} = \varepsilon_0 \chi \frac{\partial \boldsymbol{E}}{\partial t} \quad (6.41)$$

这里我们描述由Okoniewski等人[38]开发的方法。将式 (6.38) 代入式 (6.41)，我们得到

$$\omega^2 \boldsymbol{J}(\omega) + i\omega\Gamma \boldsymbol{J}(\omega) = -\varepsilon_0 \omega_p^2 \frac{\partial \boldsymbol{E}}{\partial t}. \quad (6.42)$$

利用极化电流 $\boldsymbol{J}$ 的时间相关项为 $\exp(-i\omega t)$ 这一事实，时域中的式 (6.42) 为

$$\frac{\partial^2 \boldsymbol{J}}{\partial t^2} + \Gamma \frac{\partial \boldsymbol{J}}{\partial t} = \varepsilon_0 \omega_p^2 \frac{\partial \boldsymbol{E}}{\partial t}. \quad (6.43)$$

两边对 $t$ 积分一次，我们得到

$$\frac{\partial \boldsymbol{J}}{\partial t} + \Gamma \boldsymbol{J} = \varepsilon_0 \omega_p^2 \boldsymbol{E}. \quad (6.44)$$

这就是所需的辅助微分方程（ADE）。离散化式 (6.44)

$$\frac{\boldsymbol{J}^n - \boldsymbol{J}^{n-1}}{\Delta t} + \Gamma \frac{\boldsymbol{J}^n + \boldsymbol{J}^{n-1}}{2} = \varepsilon_0 \omega_p^2 \frac{\boldsymbol{E}^n + \boldsymbol{E}^{n-1}}{2}, \quad (6.45)$$

即

$$\boldsymbol{J}^n = \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \boldsymbol{J}^{n-1} + \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} (\boldsymbol{E}^n + \boldsymbol{E}^{n-1}) \quad (6.46)$$

更新 $\boldsymbol{J}^n$ 需要 $\boldsymbol{J}^{n-1}$、$\boldsymbol{E}^{n-1}$ 和 $\boldsymbol{E}^n$，但更新 $\boldsymbol{E}^n$ 也需要 $\boldsymbol{J}^n$，因此我们必须创造性地处理。

包含位移电流（$\sigma \boldsymbol{E}$）的安培定律方程为

$$\nabla \times \boldsymbol{H} = \varepsilon_0 \varepsilon_\infty \frac{\partial \boldsymbol{E}}{\partial t} + \sigma \boldsymbol{E} + \boldsymbol{J}. \quad (6.47)$$

这里，右边第一项的系数不是 $\varepsilon_0$，而是 $\varepsilon_0 \varepsilon_\infty$。此后，我们使用这个方程。离散化式 (6.47)，我们得到

$$\nabla \times \boldsymbol{H}^{n-\frac{1}{2}} = \varepsilon_0 \varepsilon_\infty \frac{\boldsymbol{E}^n - \boldsymbol{E}^{n-1}}{\Delta t} + \sigma \frac{\boldsymbol{E}^n + \boldsymbol{E}^{n-1}}{2} + \boldsymbol{J}^{n-\frac{1}{2}}, \quad (6.48)$$

其中

$$\boldsymbol{J}^{n-\frac{1}{2}} = \frac{1}{2} (\boldsymbol{J}^n + \boldsymbol{J}^{n-1}) \quad (6.49)$$

以匹配时间。将式 (6.49) 代入式 (6.46)，我们得到

$$\boldsymbol{J}^{n-\frac{1}{2}} = \frac{1}{2} \left( 1 + \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \boldsymbol{J}^{n-1} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) (\boldsymbol{E}^n + \boldsymbol{E}^{n-1}). \quad (6.50)$$

将式 (6.50) 代入式 (6.48)，

$$\nabla \times \boldsymbol{H}^{n-\frac{1}{2}} = \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} (\boldsymbol{E}^n - \boldsymbol{E}^{n-1}) + \frac{\sigma}{2} (\boldsymbol{E}^n + \boldsymbol{E}^{n-1}) + \frac{1}{2} \left( 1 + \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \boldsymbol{J}^{n-1} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) (\boldsymbol{E}^n + \boldsymbol{E}^{n-1}) \quad (6.51)$$

因此，

$$\boldsymbol{E}^n = \frac{\left[ \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]}{\left[ \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \boldsymbol{E}^{n-1} + \frac{1}{\left[ \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \times \left[ \nabla \times \boldsymbol{H}^{n-\frac{1}{2}} - \frac{1}{2} \left( 1 + \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \boldsymbol{J}^{n-1} \right]. \quad (6.52)$$

计算过程是使用式 (6.52) 更新 $\boldsymbol{E}^n$，然后使用式 (6.46) 更新 $\boldsymbol{J}^n$。写出式 (6.52) 的 $x$ 分量，

$$E_x|_{i+\frac{1}{2},j,k}^n = \frac{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]} E_x|_{i+\frac{1}{2},j,k}^{n-1}$$
$$+ \frac{1/\Delta y}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}$$
$$\times \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right)$$
$$- \frac{1/\Delta z}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}$$
$$\times \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right)$$
$$- \frac{1}{2} \frac{1}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}$$
$$\times \left( 1 + \frac{1-\Gamma \Delta t/2}{1+\Gamma \Delta t/2} \right) J_x|_{i+\frac{1}{2},j,k}^{n-1} \quad (6.53)$$

此外，如果存在电流源 $\boldsymbol{j}$，

$$E_x|_{i+\frac{1}{2},j,k}^n = \frac{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]} E_x|_{i+\frac{1}{2},j,k}^{n-1}$$
$$+ \frac{1/\Delta y}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}$$
$$\times \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right)$$
$$- \frac{1/\Delta z}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}$$
$$\times \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right)$$
$$- \frac{1}{2} \frac{1}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]}$$
$$\times \left( 1 + \frac{1-\Gamma \Delta t/2}{1+\Gamma \Delta t/2} \right) J_x|_{i+\frac{1}{2},j,k}^{n-1}$$
$$- \frac{1}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2} \right) \right]} j_x|_{i+\frac{1}{2},j,k}^{n-\frac{1}{2}} \quad (6.54)$$

对于实际计算，参数 $\varepsilon_{\infty}$、$\omega_p$ 和 $\Gamma$ 通过拟合获得

将Drude色散方程与实验获得的介电常数进行拟合。例如，在红外区域的金，有Padalka和Shklyarevskii [39]获得的实验值。这些实验值是波长从1 $\mu$m到11 $\mu$m的复介电常数。通过拟合这些实验值获得的参数为 $\varepsilon_{\infty} = -16.74$，$\omega_p = 1.034 \times 10^{16}$ Hz，以及 $\Gamma = 5.384 \times 10^{13}$ Hz。然而，使用这些值进行计算时，结果会迅速发散。这是因为 $\varepsilon_{\infty}$ 是一个负值。为了避免这种情况，我们可以固定 $\varepsilon_{\infty} = 1$ 并拟合剩余参数。在这种情况下，得到 $\omega_p = 1.038 \times 10^{16}$ Hz 和 $\Gamma = 5.354 \times 10^{13}$ Hz。

如果我们处理的是在单一频率下介电常数实部为负的任意介质，我们可以将其视为仅在该频率下满足的Drude色散介质。假设在该频率 $\omega_0$ 下的相对介电常数 $\varepsilon = \varepsilon' + i\varepsilon''$ 由下式给出

$$\varepsilon = \varepsilon' + i\varepsilon'' = 1 - \frac{\omega_p^2}{\omega_0^2 + i\Gamma\omega}. \qquad (6.55)$$

由此方程，

$$\varepsilon' = 1 - \frac{\omega_p^2}{\omega_0^2\Gamma^2}, \qquad (6.56)$$
$$\varepsilon'' = \frac{\omega_p^2\Gamma}{\omega_0(\omega_0^2 + \Gamma^2)}, \qquad (6.57)$$

被得到。利用这些，我们得到

$$\omega_p = \sqrt{1 - \varepsilon' + \frac{\varepsilon''^2}{1 - \varepsilon'}}\omega_0, \qquad (6.58)$$
$$\Gamma = \frac{\varepsilon''}{1 - \varepsilon'}\omega_0, \qquad (6.59)$$

其中 $\varepsilon_{\infty} = 1$。

Drude色散也可用于处理ENZ（介电常数近零）介质等情况。

#### 6.3.2 Lorentz色散

这里考虑Lorentz色散的情况。在这种情况下，频域中的极化率为

$$\chi(\omega) = \frac{\Delta\varepsilon\omega_p^2}{\omega_p^2 - 2i\omega\Gamma - \omega^2}. \qquad (6.60)$$

将方程 (6.60) 代入方程 (6.41)，我们得到

$$\boldsymbol{J}(\omega) = \varepsilon_0 \frac{\Delta\varepsilon\omega_p^2}{\omega_p^2 - 2i\omega\Gamma - \omega^2} \frac{\partial\boldsymbol{E}}{\partial t} \qquad (6.61)$$

$$\omega_p^2 \boldsymbol{J}(\omega) - 2i\omega\Gamma \boldsymbol{J}(\omega) - \omega^2 \boldsymbol{J}(\omega) = \varepsilon_0 \Delta\varepsilon \omega_p^2 \frac{\partial \boldsymbol{E}}{\partial t}.$$
(6.62)

将极化电流 $\boldsymbol{J}$ 在时域中表示，我们得到

$$\omega_p^2 \boldsymbol{J} + 2\Gamma \frac{\partial \boldsymbol{J}}{\partial t} + \frac{\partial^2 \boldsymbol{J}}{\partial t^2} = \varepsilon_0 \Delta\varepsilon \omega_p^2 \frac{\partial \boldsymbol{E}}{\partial t}.$$
(6.63)

这就是所需的ADE。
对方程 (6.63) 进行离散化，

$$\omega_p^2 \boldsymbol{J}^{n-1} + 2\Gamma \frac{\boldsymbol{J}^n + \boldsymbol{J}^{n-2}}{2\Delta t} + \frac{\boldsymbol{J}^n - 2\boldsymbol{J}^{n-1} + \boldsymbol{J}^{n-2}}{(\Delta t)^2} = \varepsilon_0 \Delta\varepsilon \omega_p^2 \frac{\boldsymbol{E}^n - \boldsymbol{E}^{n-2}}{2\Delta t}$$
(6.64)

被得到。进一步，求解 $\boldsymbol{J}^n$，

$$\boldsymbol{J}^n = \frac{2 - \omega_p^2(\Delta t)^2}{1 + \Gamma\Delta t} \boldsymbol{J}^{n-1} + \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \boldsymbol{J}^{n-2} + \frac{\varepsilon_0 \Delta\varepsilon \omega_p^2 \Delta t}{2 + 2\Gamma\Delta t} (\boldsymbol{E}^n - \boldsymbol{E}^{n-2})$$
(6.65)

被得到。
与Drude色散的情况一样，我们使用以下近似

$$\boldsymbol{J}^{n-\frac{1}{2}} = \frac{1}{2}(\boldsymbol{J}^n + \boldsymbol{J}^{n-1}).$$
(6.66)

将方程 (6.66) 代入方程 (6.65)，我们得到

$$\boldsymbol{J}^{n-\frac{1}{2}} = \frac{1}{2} \left[ 1 + \frac{2 - \omega_p^2(\Delta t)^2}{1 + \Gamma\Delta t} \right] \boldsymbol{J}^{n-1} + \frac{1}{2} \left( \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \right) \boldsymbol{J}^{n-2} + \frac{1}{2} \left( \frac{\varepsilon_0 \Delta\varepsilon \omega_p^2 \Delta t}{2 + 2\Gamma\Delta t} \right) (\boldsymbol{E}^n - \boldsymbol{E}^{n-2}).$$
(6.67)

进一步，将方程 (6.67) 代入方程 (6.48)，我们得到

$$\nabla \times \boldsymbol{H}^{n-\frac{1}{2}} = \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} (\boldsymbol{E}^n - \boldsymbol{E}^{n-1}) + \frac{\sigma}{2} (\boldsymbol{E}^n + \boldsymbol{E}^{n-1}) + \frac{1}{2} \left[ 1 + \frac{2 - \omega_p^2(\Delta t)^2}{1 + \Gamma\Delta t} \right] \boldsymbol{J}^{n-1} + \frac{1}{2} \left( \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \right) \boldsymbol{J}^{n-2} + \frac{1}{2} \left( \frac{\varepsilon_0 \Delta\varepsilon \omega_p^2 \Delta t}{2 + 2\Gamma\Delta t} \right) (\boldsymbol{E}^n - \boldsymbol{E}^{n-2}).$$
(6.68)

因此，

$$\boldsymbol{E}^{n} = \frac{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2}\right]}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} \boldsymbol{E}^{n-1} - \frac{\frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} \boldsymbol{E}^{n-2} + \frac{1}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} \times\left\{\nabla \times \boldsymbol{H}^{n-\frac{1}{2}} - \frac{1}{2}\left[1+\frac{2-\omega_{p}^{2}(\Delta t)^{2}}{1+\Gamma \Delta t}\right] \boldsymbol{J}^{n-1} - \frac{1}{2}\left(\frac{\Gamma \Delta t-1}{1+\Gamma \Delta t}\right) \boldsymbol{J}^{n-2}\right\} .$$
(6.69)

计算过程是使用方程 (6.69) 更新 $\boldsymbol{E}^{n}$，然后使用方程 (6.65) 更新 $\boldsymbol{J}^{n}$。写出方程 (6.69) 的 $x$ 分量，

$$E_{x}|_{i+\frac{1}{2}, j, k}^{n} = \frac{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2}\right]}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} E_{x}|_{i+\frac{1}{2}, j, k}^{n-1} - \frac{\frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} E_{x}|_{i+\frac{1}{2}, j, k}^{n-2} + \frac{1 / \Delta y}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} \times\left(H_{z}|_{i+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_{z}|_{i+\frac{1}{2}, j-\frac{1}{2}, k}^{n-\frac{1}{2}}\right) - \frac{1 / \Delta z}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} \times\left(H_{y}|_{i+\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_{y}|_{i+\frac{1}{2}, j, k-\frac{1}{2}}^{n-\frac{1}{2}}\right) - \frac{1}{2} \frac{\left[1+\frac{2-\omega_{p}^{2}(\Delta t)^{2}}{1+\Gamma \Delta t}\right]}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} J_{x}|_{i+\frac{1}{2}, j, k}^{n-1} - \frac{1}{2} \frac{\left(\frac{\Gamma \Delta t-1}{1+\Gamma \Delta t}\right)}{\left[\frac{\varepsilon_{0} \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_{0} \Delta \varepsilon \omega_{p}^{2} \Delta t}{2+2 \Gamma \Delta t}\right)\right]} J_{x}|_{i+\frac{1}{2}, j, k}^{n-2} .$$

从这个方程和方程 (6.65) 可以看出，Lorentz色散具有二阶极点，因此时间演化不仅需要 $\Delta t$ 之前的 $\boldsymbol{J}$ 和 $\boldsymbol{E}$ 值，还需要 $2 \Delta t$ 之前的值。

### 6.4 完美匹配层（PML）吸收边界

由于计算机内存有限，计算域也是有限的。因此，如果不使用周期性边界条件，计算域将会有一个端面。在这个端面上，差分计算所需的某个点不存在，因此无法进行中心差分。所以，必须在端面上使用完美导体。然而，完美导体会产生100%的反射，这是巨大误差的来源。因此，电磁场在到达完美导体之前必须被充分衰减。这里，我们描述由Berenger [40]提出的完美匹配层（PML）吸收边界，这是解决此问题最常用的方案。

#### 6.4.1 场分裂PML

![图 6.8](img/6257e3cb567c70d58857dd6a4dda7f8d_149_0.png)

**图 6.8**
电磁波从介质1入射到介质2。

考虑从无损介质1入射到有损介质2的情况（介质1也有损耗的情况将在后面讨论），如图6.8所示。介质2中的电磁波在传播过程中会衰减。然而，如上所述，为了将此介质用作吸收边界，重要的是在介质1和介质2的边界处不发生反射。考虑一个TE_y极化的电磁波，它在y方向上均匀，传播方向在xz平面内（在FDTD中，常用TE_y和TM_x来描述极化。前者表示电场垂直于y轴，后者表示磁场垂直于x轴）。假设界面由z = z_0给出。该电磁波在介质1中必须满足的麦克斯韦方程组由下式给出：

$$\varepsilon_0 \varepsilon_1 \frac{\partial E_x}{\partial t} = -\frac{\partial H_y}{\partial z}, \quad (6.71)$$
$$\varepsilon_0 \varepsilon_1 \frac{\partial E_z}{\partial t} = \frac{\partial H_y}{\partial x}, \quad (6.72)$$
$$\mu_0 \mu_1 \frac{\partial H_y}{\partial t} = -\frac{\partial E_x}{\partial z} + \frac{\partial E_z}{\partial x}. \quad (6.73)$$

另一方面，该电磁波在介质2中必须满足的麦克斯韦方程组由以下方程给出：

$$\varepsilon_0 \varepsilon_2 \frac{\partial E_x}{\partial t} + \sigma_z E_x = -\frac{\partial H_y}{\partial z}, \quad (6.74)$$
$$\varepsilon_0 \varepsilon_2 \frac{\partial E_z}{\partial t} + \sigma_x E_z = \frac{\partial H_y}{\partial x}, \quad (6.75)$$
$$\mu_0 \mu_2 \frac{\partial H_y}{\partial t} + \sigma^* H_y = -\frac{\partial E_x}{\partial z} + \frac{\partial E_z}{\partial x}, \quad (6.76)$$

其中$\sigma^*$是磁导率。这里，令磁场$H_y$为两个分量$H_{yx}$和$H_{yz}$之和，

$$H_y = H_{yx} + H_{yz}. \quad (6.77)$$

此外，$H_{yx}$和$H_{yz}$被设定为满足以下两个方程，

$$\mu_0 \mu_2 \frac{\partial H_{yx}}{\partial t} + \sigma_x^* H_{yx} = \frac{\partial E_z}{\partial x}, \quad (6.78)$$
$$\mu_0 \mu_2 \frac{\partial H_{yz}}{\partial t} + \sigma_z^* H_{yz} = -\frac{\partial E_x}{\partial z}. \quad (6.79)$$

将式(6.77)代入式(6.74)和(6.75)，并考虑时间依赖性$\exp(-i\omega t)$，我们得到

$$-i\omega \varepsilon_0 \varepsilon_2 E_x + \sigma_z E_x = -\frac{\partial}{\partial z}(H_{yx} + H_{yz}), \quad (6.80)$$
$$-i\omega \varepsilon_0 \varepsilon_2 E_z + \sigma_x E_z = \frac{\partial}{\partial x}(H_{yx} + H_{yz}). \quad (6.81)$$

类似地，从式(6.78)和(6.79)，我们得到

$$-i\omega \mu_0 \mu_2 H_{yx} + \sigma_x^* H_{yx} = \frac{\partial E_z}{\partial x}, \quad (6.82)$$
$$-i\omega \mu_0 \mu_2 H_{yz} + \sigma_z^* H_{yz} = -\frac{\partial E_x}{\partial z}. \quad (6.83)$$

这里，令

$$s_{\nu} = 1 - \frac{\sigma_{\nu}}{i\omega \varepsilon_0 \varepsilon_2}, \quad (6.84)$$
$$s_{\nu}^{*} = 1 - \frac{\sigma_{\nu}^{*}}{i\omega\mu_{0}\mu_{2}}, \quad (6.85)$$

其中$\nu = x$或$z$。使用式(6.84)和(6.85)，式(6.80)–(6.83)变为

$$-i\omega\varepsilon_{0}\varepsilon_{2}s_{z}E_{x} = -\frac{\partial}{\partial z}(H_{yx} + H_{yz}), \quad (6.86)$$
$$-i\omega\varepsilon_{0}\varepsilon_{2}s_{x}E_{z} = \frac{\partial}{\partial x}(H_{yx} + H_{yz}), \quad (6.87)$$
$$-i\omega\mu_{0}\mu_{2}s_{x}^{*}H_{yx} = \frac{\partial E_{z}}{\partial x}, \quad (6.88)$$
$$-i\omega\mu_{0}\mu_{2}s_{z}^{*}H_{yz} = -\frac{\partial E_{x}}{\partial z}. \quad (6.89)$$

接下来，我们从这些方程推导波动方程。对式(6.86)关于$z$进行偏微分，并代入式(6.89)，得到

$$-\omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}s_{z}s_{z}^{*}H_{yz} = \frac{\partial^{2}}{\partial z^{2}}(H_{yx} + H_{yz}). \quad (6.90)$$

类似地，通过对式(6.87)关于$z$进行偏微分并代入式(6.88)，我们得到

$$-\omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}s_{x}s_{x}^{*}H_{yx} = \frac{\partial^{2}}{\partial x^{2}}(H_{yx} + H_{yz}). \quad (6.91)$$

将式(6.90)和(6.91)左右两边分别相加，我们得到

$$-\omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}(H_{yx} + H_{yz}) = \left(\frac{1}{s_{z}s_{z}^{*}}\frac{\partial^{2}}{\partial z^{2}} + \frac{1}{s_{x}s_{x}^{*}}\frac{\partial^{2}}{\partial x^{2}}\right)(H_{yx} + H_{yz}). \quad (6.92)$$

现在，再次使用式(6.77)，我们得到

$$\left(\frac{1}{s_{x}s_{x}^{*}}\frac{\partial^{2}}{\partial x^{2}} + \frac{1}{s_{z}s_{z}^{*}}\frac{\partial^{2}}{\partial z^{2}} + \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}\right)H_{y} = 0. \quad (6.93)$$

这就是介质2中电磁波的波动方程。

满足此方程的平面波解的磁场分量$H_{y}^{t}$表示为

$$H_{y}^{t} = tH_{y}^{i}\exp(ik_{2x}x + ik_{2z}z), \quad (6.94)$$

其中$H_{y}^{i}$是入射磁场的振幅，$t$是透射系数。波数$k_{2x}$和$k_{2z}$满足由下式给出的平面波色散关系：

$$\frac{k_{2x}^{2}}{s_{x}s_{x}^{*}} + \frac{k_{2z}^{2}}{s_{z}s_{z}^{*}} = \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}. \quad (6.95)$$

使用式(6.77)、(6.86)、(6.94)和(6.95)，透射电场的$x$分量由下式给出：

$$E_x^t = \frac{\beta_{2z}}{\omega \varepsilon_0 \varepsilon_2} \sqrt{\frac{s_z^*}{s_z}} H_y^t. \tag{6.96}$$

另一方面，介质1中的反射磁场$H_y^r$由下式给出：

$$H_y^r = r H_y^i \exp(i k_{1x} x - i k_{1z} z), \tag{6.97}$$

其中$r$是反射系数。使用式(6.97)，反射电场的$x$分量为

$$E_x^r = -\frac{k_{1z}}{\omega \varepsilon_0 \varepsilon_1} H_y^r. \tag{6.98}$$

根据界面处$H_y$的连续性以及式(6.94)和(6.97)，我们得到

$$1 + r = t. \tag{6.99}$$

类似地，根据$E_x$的连续性以及式(6.96)和(6.98)，我们得到

$$\frac{k_{1z}}{\omega \varepsilon_1} - \frac{k_{1z}}{\omega \varepsilon_1} r = \frac{k_{2z}}{\omega \varepsilon_2 s_z} t. \tag{6.100}$$

即，

$$1 - r = \frac{\varepsilon_1 k_{2z}}{\varepsilon_2 s_z k_{1z}} t \tag{6.101}$$

从式(6.99)和(6.101)，透射系数$t$和反射系数$r$由下式给出：

$$t = \frac{2 \frac{k_{1z}}{\varepsilon_1}}{\frac{k_{1z}}{\varepsilon_1} + \frac{k_{2z}}{\varepsilon_2 s_z}}, \tag{6.102}$$

$$r = \frac{\frac{k_{1z}}{\varepsilon_1} - \frac{k_{2z}}{\varepsilon_2 s_z}}{\frac{k_{1z}}{\varepsilon_1} + \frac{k_{2z}}{\varepsilon_2 s_z}}. \tag{6.103}$$

接下来，我们推导反射系数$r$为零的条件。首先，令$\varepsilon_2 = \varepsilon_1$且$\mu_2 = \mu_1$。由式(6.95)，

$$k_{2z} = \left( \omega^2 \varepsilon_0 \varepsilon_2 \mu_0 \mu_2 - \frac{s_z s_z^*}{s_x s_x^*} k_{2x}^2 \right)^{1/2} = \left( \omega^2 \varepsilon_0 \varepsilon_1 \mu_0 \mu_1 - \frac{s_z s_z^*}{s_x s_x^*} k_{2x}^2 \right)^{1/2} \tag{6.104}$$

## 完美匹配层（PML）吸收边界

由此可得。同时，根据界面处的相位匹配条件，

$$k_{2x} = k_{1x}$$

(6.105)

必须满足。此外，若 $\sigma_x = \sigma_x^* = 0$，则 $s_x = s_x^* = 1$。在此条件下，由式 (6.104) 可得

$$k_{2z} = \sqrt{s_z s_z^*} (\omega^2 \varepsilon_0 \varepsilon_1 \mu_0 \mu_1 - k_{1x}^2)^{1/2} = \sqrt{s_z s_z^*} k_{1z}$$

(6.106)

利用这些关系式和式 (6.103)，反射系数为

$$r = \frac{1 - \sqrt{\frac{s_z^*}{s_z}}}{1 + \sqrt{\frac{s_z^*}{s_z}}}$$

(6.107)

因此，要使反射系数为零，必须满足

$$s_z = s_z^*$$

(6.108)

由式 (6.84) 和 (6.85) 可知，当满足以下方程时，此条件得以实现：

$$\frac{\sigma_z}{\varepsilon_0 \varepsilon_2} = \frac{\sigma_z^*}{\mu_0 \mu_2}$$

(6.109)

总之，界面处无反射的条件是

$$\varepsilon_2 = \varepsilon_1,$$

(6.110)

$$\mu_2 = \mu_1,$$

(6.111)

$$\sigma_x = \sigma_x^* = 0,$$

(6.112)

$$\frac{\sigma_z}{\varepsilon_0 \varepsilon_2} = \frac{\sigma_z^*}{\mu_0 \mu_2}.$$

(6.113)

在此条件下，由式 (6.106) 可得

$$k_{z2} = \left( 1 - \frac{\sigma_z}{i \omega \varepsilon_0 \varepsilon_1} \right) k_{1z}.$$

(6.114)

因此，介质 2（PML）中的透射磁场为

$$H_y^t = H_y^i \exp \left( -\frac{\sigma_z}{\omega \mu_0 \mu_1} k_{1z} z \right) \exp(i k_{1x} x + i k_{1z} z).$$

(6.115)

该方程表明，透射波以与入射波相同的相位速度传播，并沿 z 方向衰减。因此，介质 2 被用作 PML。

当入射波是传播光时，衰减没有问题，但让我们考虑当入射波是倏逝波时会发生什么。在这种情况下，$k_{z1}$ 是一个纯虚数。如果 $k_{1z} = i|k_{1z}|$，式 (6.114) 表示为

$$k_{2z} = -\frac{\sigma_z}{\omega\varepsilon_0}|k_{1z}| + i|k_{1z}|, \quad (6.116)$$

并且透射波在介质 2 中的衰减不小于入射倏逝波在介质 1 中的衰减。Gedney [41] 提出了一种解决此问题的方法。他使用

$$s_z = \kappa - \frac{\sigma_z}{i\omega\varepsilon_0\varepsilon_1}, \quad (6.117)$$

代替方程 (6.84)。使用此 $s_z$，式 (6.116) 变为

$$k_{2z} = -\frac{\sigma_z}{\omega\varepsilon_0\varepsilon_1}|k_{1z}| + i\kappa|k_{1z}|. \quad (6.118)$$

也就是说，倏逝波的衰减被加速了 $\kappa$ 倍。然而，如果 $\kappa$ 太大，会对传播光产生副作用。

我们将讨论系统为三维时 PML 的一般情况。所有电场和磁场都分为两个分量。对于电场，

$$E_x = E_{xy} + E_{xz}, \quad (6.119)$$
$$E_y = E_{yz} + E_{yx}, \quad (6.120)$$
$$E_z = E_{zx} + E_{zy}, \quad (6.121)$$

对于磁场，

$$H_x = H_{xy} + H_{xz}, \quad (6.122)$$
$$H_y = H_{yz} + H_{yx}, \quad (6.123)$$
$$H_z = H_{zx} + H_{zy}. \quad (6.124)$$

PML 的 12 个基本方程是

$$\varepsilon_0\varepsilon_2 \frac{\partial E_{xy}}{\partial t} + \sigma_y E_{xy} = \frac{\partial H_z}{\partial y}, \quad (6.125)$$
$$\varepsilon_0\varepsilon_2 \frac{\partial E_{xz}}{\partial t} + \sigma_z E_{xz} = -\frac{\partial H_y}{\partial z}, \quad (6.126)$$
$$\varepsilon_0\varepsilon_2 \frac{\partial E_{yz}}{\partial t} + \sigma_z E_{yz} = \frac{\partial H_x}{\partial z}, \quad (6.127)$$
$$\varepsilon_0\varepsilon_2 \frac{\partial E_{yx}}{\partial t} + \sigma_x E_{yx} = -\frac{\partial H_z}{\partial x}, \quad (6.128)$$
$$\varepsilon_0\varepsilon_2 \frac{\partial E_{zx}}{\partial t} + \sigma_x E_{zx} = \frac{\partial H_y}{\partial x}, \quad (6.129)$$
$$\varepsilon_0\varepsilon_2 \frac{\partial E_{zy}}{\partial t} + \sigma_y E_{zy} = -\frac{\partial H_x}{\partial y}, \quad (6.130)$$

$$\mu_0\mu_2 \frac{\partial H_{xy}}{\partial t} + \sigma_y^* H_{xy} = -\frac{\partial E_z}{\partial y}, \quad (6.131)$$

$$\mu_0\mu_2 \frac{\partial H_{xz}}{\partial t} + \sigma_z^* H_{xz} = \frac{\partial E_y}{\partial z}, \quad (6.132)$$

$$\mu_0\mu_2 \frac{\partial H_{yz}}{\partial t} + \sigma_z^* H_{yz} = -\frac{\partial E_z}{\partial x}, \quad (6.133)$$

$$\mu_0\mu_2 \frac{\partial H_{yx}}{\partial t} + \sigma_x^* H_{yx} = \frac{\partial E_x}{\partial z}, \quad (6.134)$$

$$\mu_0\mu_2 \frac{\partial H_{zx}}{\partial t} + \sigma_x^* H_{zx} = -\frac{\partial E_y}{\partial x}, \quad (6.135)$$

$$\mu_0\mu_2 \frac{\partial H_{zy}}{\partial t} + \sigma_y^* H_{zy} = \frac{\partial E_x}{\partial y}. \quad (6.136)$$

无反射的条件是 $\varepsilon_2 = \varepsilon_1$ 和 $\mu_2 = \mu_1$，并且在垂直于 $x$ 轴的 PML 中，

$$\frac{\sigma_x}{\varepsilon_0\varepsilon_2} = \frac{\sigma_x^*}{\mu_0\mu_2}, \quad \sigma_y = \sigma_z = \sigma_y^* = \sigma_z^* = 0. \quad (6.137)$$

在垂直于 $y$ 轴的 PML 中，

$$\frac{\sigma_y}{\varepsilon_0\varepsilon_2} = \frac{\sigma_y^*}{\mu_0\mu_2}, \quad \sigma_z = \sigma_x = \sigma_z^* = \sigma_x^* = 0. \quad (6.138)$$

在垂直于 $z$ 轴的 PML 中，

$$\frac{\sigma_z}{\varepsilon_0\varepsilon_2} = \frac{\sigma_z^*}{\mu_0\mu_2}, \quad \sigma_x = \sigma_y = \sigma_x^* = \sigma_y^* = 0. \quad (6.139)$$

在实际计算中，必须对式 (6.125)–(6.136) 进行离散化。例如，如果我们对式 (6.125) 进行离散化，

$$E_{xy}|_{i+\frac{1}{2},j,k}^n = \left(\frac{2\varepsilon_0\varepsilon_2 - \sigma_y\Delta t}{2\varepsilon_0\varepsilon_2 + \sigma_y\Delta t}\right) E_{xy}|_{i+\frac{1}{2},j,k}^{n-1} + \left[\frac{2\Delta t}{(2\varepsilon_0\varepsilon_2 + \sigma_y\Delta t)\Delta y}\right] \left(H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}}\right). \quad (6.140)$$

#### 6.4.2 非分裂场 PML

Berenger 的 PML 也称为分裂场 PML。尽管这种吸收边界非常有效，但 PML 中的电磁波不遵循麦克斯韦方程组，难以从物理上解释。相比之下，Chew 和 Weedon [42] 提出了一种不分裂场的 PML。

由式 (6.85) 和 PML 条件式 (6.108)，式 (6.78) 和 (6.79) 变为

$$\mu_0\mu_2 \frac{\partial H_{yx}}{\partial t} = \frac{1}{s_x} \frac{\partial E_z}{\partial x}$$ (6.141)

$$\mu_0\mu_2 \frac{\partial H_{yz}}{\partial t} = -\frac{1}{s_z} \frac{\partial E_x}{\partial z}.$$ (6.142)

将式 (6.141) 和 (6.142) 两边相加，我们得到

$$\mu_0\mu_2 \frac{\partial H_y}{\partial t} = -\frac{1}{s_z} \frac{\partial E_x}{\partial z} + \frac{1}{s_x} \frac{\partial E_z}{\partial x}.$$ (6.143)

对于 $E$ 同样成立，

$$\varepsilon_0\varepsilon_2 \frac{\partial E_y}{\partial t} = \frac{1}{s_z} \frac{\partial H_x}{\partial z} - \frac{1}{s_x} \frac{\partial H_z}{\partial x}.$$ (6.144)

这些是 PML 内的法拉第定律和安培定律。由于右侧的 $1/s_z$ 和 $1/s_x$ 等效于拉伸坐标系，这些表达式被称为拉伸坐标公式。

这些方程可以很容易地扩展到三维。利用式 (6.125)–(6.136)，我们得到

$$\varepsilon_0\varepsilon_2 \frac{\partial E_x}{\partial t} = \frac{1}{s_y} \frac{\partial H_z}{\partial y} - \frac{1}{s_z} \frac{\partial H_y}{\partial z}$$ (6.145)

$$\varepsilon_0\varepsilon_2 \frac{\partial E_y}{\partial t} = \frac{1}{s_z} \frac{\partial H_x}{\partial z} - \frac{1}{s_x} \frac{\partial H_z}{\partial x}$$ (6.146)

$$\varepsilon_0\varepsilon_2 \frac{\partial E_z}{\partial t} = \frac{1}{s_x} \frac{\partial H_y}{\partial x} - \frac{1}{s_y} \frac{\partial H_x}{\partial y}$$ (6.147)

$$\mu_0\mu_2 \frac{\partial H_x}{\partial t} = -\frac{1}{s_y} \frac{\partial E_z}{\partial y} + \frac{1}{s_z} \frac{\partial E_y}{\partial z}$$ (6.148)

$$\mu_0\mu_2 \frac{\partial H_y}{\partial t} = -\frac{1}{s_z} \frac{\partial E_x}{\partial z} + \frac{1}{s_x} \frac{\partial E_z}{\partial x}$$ (6.149)

$$\mu_0\mu_2 \frac{\partial H_z}{\partial t} = -\frac{1}{s_x} \frac{\partial E_y}{\partial x} + \frac{1}{s_y} \frac{\partial E_x}{\partial y}.$$ (6.150)

例如，对于垂直于 $z$ 轴的 PML 层，需要满足条件

$$s_x = s_y = 1, s_z \neq 1$$ (6.151)

另一方面，Gedney [43] 表明，通过将 PML 中的介质定义为具有单轴各向异性的介质，其效果与 Berenger 的 PML 类似。这种 PML 称为单轴 PML（UPML）。UPML 在平行于界面的电磁场分量上与 Berenger 的 PML 完全相同，但在垂直分量上两者略有差异。Gedney [41] 还表明，UPML 可以适用于有耗和/或色散介质。

#### 6.4.3 卷积完全匹配层（CPML）

Roden 和 Gedney [44] 提出了一种将非分裂 PML 应用于色散介质 FDTD 的高效方法。该方法被称为卷积完全匹配层（CPML）。为了将非分裂 PML 应用于 FDTD，我们使用卷积定理将方程 (6.145) 和 (6.148) 表示为时域形式：

$$\varepsilon_0 \varepsilon_2 \frac{\partial E_x}{\partial t} = \bar{s}_y * \frac{\partial H_z}{\partial y} - \bar{s}_z * \frac{\partial H_y}{\partial z}$$

$$\mu_0 \mu_2 \frac{\partial H_x}{\partial t} = -\bar{s}_y * \frac{\partial E_z}{\partial y} + \bar{s}_z \frac{\partial E_y}{\partial z},$$

其中 $*$ 表示卷积积分，且

$$\bar{s}_\nu = \mathcal{F}^{-1} \left( \frac{1}{s_\nu} \right)$$

其中 $\mathcal{F}^{-1}$ 表示逆傅里叶变换。这里我们使用 $s_\nu$ 的以下广义形式 [45]：

$$s_\nu = \kappa_\nu + \frac{\sigma_\nu}{a_\nu - i\omega\varepsilon_0}.$$

使用此形式的 PML 被称为复频移完全匹配层（CFS-PML）。引入参数 $a_\nu$ 是为了防止 $s_\nu$ 的虚部在低频区域（$\omega \sim 0$）发散。然而，$a_\nu$ 越大，低频区域的衰减就越小。在对 $1/s_\nu$ 进行逆傅里叶变换之前，我们将方程 (6.155) 转换为：

$$\frac{1}{s_\nu} = \frac{1}{\kappa_\nu + \frac{\sigma_\nu}{a_\nu - i\omega\varepsilon_0}} = \frac{a_\nu + i\omega\varepsilon_0}{a_\nu\kappa_\nu + \sigma_\nu - i\omega\kappa_\nu\varepsilon_0}.$$

这里，我们考虑以下一般形式：

$$\frac{a - i\omega b}{c - i\omega d} = \frac{ad - i\omega bd}{d(c - i\omega d)}$$
$$= \frac{b(c - i\omega d) + ad - bc}{d(c - i\omega d)}$$
$$= \frac{b}{d} + \frac{a/c - b/d}{1 - i\omega d/c}$$

以及

$$\mathcal{F}^{-1} \left( \frac{1}{1 - i\omega\tau} \right) = \frac{1}{\tau} \exp \left( -\frac{t}{\tau} \right) u(t),$$

其中 $u(t)$ 是阶跃函数，

$$u(t) = \begin{cases} 0 & (t < 0) \\ 1 & (t \ge 0) \end{cases}.$$

将方程 (6.157) 代入方程 (6.158)，

$$\mathcal{F}^{-1}\left(\frac{b}{d}+\frac{a/c-b/d}{1-i\omega d/c}\right)=\frac{b}{d}\delta(t)+\frac{ad-bc}{d^2}\exp\left(-\frac{ct}{d}\right)u(t),$$ (6.160)

其中 $\delta(t)$ 是狄拉克δ函数。进一步，代入 $a=a_{\nu}$, $b=\varepsilon_0$, $c=a_{\nu}\kappa_{\nu}+\sigma_{\nu}$, 和 $d=\kappa\varepsilon_0$，最终我们得到

$$\bar{s}_{\nu}=\frac{1}{\kappa_{\nu}}\delta(t)-\zeta_{\nu}(t),$$ (6.161)

其中

$$\zeta_{\nu}(t)=-\frac{\sigma_{\nu}}{\kappa_{\nu}^2\varepsilon_0}\exp\left[-\left(\frac{a_{\nu}}{\varepsilon_0}+\frac{\sigma_{\nu}}{\kappa_{\nu}\varepsilon_0}\right)t\right]u(t).$$ (6.162)

将方程 (6.161) 代入方程 (6.152)，

$$\varepsilon_0\varepsilon_2\frac{\partial E_x}{\partial t}=\frac{1}{\kappa_y}\frac{\partial H_z}{\partial y}-\frac{1}{\kappa_z}\frac{\partial H_y}{\partial z}+\zeta_y(t)*\frac{\partial H_z}{\partial y}-\zeta_z(t)*\frac{\partial H_y}{\partial z}$$ (6.163)

使用以下记法，

$$\Psi_{Exy}(t)=\zeta_y(t)*\frac{\partial H_z}{\partial y},$$ (6.164)

$$\Psi_{Exz}(t)=\zeta_z(t)*\frac{\partial H_y}{\partial z},$$ (6.165)

方程 (6.163) 可写为

$$\varepsilon_0\varepsilon_2\frac{\partial E_x}{\partial t}=\frac{1}{\kappa_y}\frac{\partial H_z}{\partial y}-\frac{1}{\kappa_z}\frac{\partial H_y}{\partial z}+\Psi_{Exy}-\Psi_{Exz}.$$ (6.166)

#### 6.4.4 卷积积分的递归计算

由于 $\zeta(t)$ 是指数函数，上述方程中的卷积积分可以在 FDTD 中递归计算。考虑以下方程所示的卷积积分：

$$G(t)=F(t)*\chi(t)=\chi(t)*F(t)=\int_{-\infty}^{\infty}F(t-\tau)\chi(\tau)d\tau.$$ (6.167)

然后，令 $\chi(t)$ 为如下形式的函数

$$\chi(t)=a\exp(-\Gamma t)u(t),$$ (6.168)

方程 (6.167) 的积分范围从零开始。此外，对方程 (6.167) 关于时间 $t$ 进行离散化，我们得到

$$G^n = \int_0^{n\Delta t} F(n\Delta t - \tau)\chi(\tau)d\tau. \tag{6.169}$$

同样对 $\tau$ 进行离散化，我们得到

$$G^n = \sum_{m=0}^{n-1} F^{n-m}\chi^m$$
$$= F^n\chi^0 + \sum_{m=1}^{n-1} F^{n-m}\chi^m$$
$$= F^n\chi^0 + \sum_{m=0}^{n-2} F^{n-1-m}\chi^{m+1}, \tag{6.170}$$

其中

$$\chi^m = \int_{m\Delta t}^{(m+1)\Delta t} \chi(\tau)d\tau. \tag{6.171}$$

将方程 (6.168) 代入方程 (6.171)，我们得到

$$\chi^m = \int_{m\Delta t}^{(m+1)\Delta t} a \exp(-\Gamma\tau)d\tau$$
$$= \frac{a}{\Gamma}[1 - \exp(-\Gamma\Delta t)] \exp(-\Gamma m\Delta t) \tag{6.172}$$

因此，

$$\chi^{m+1} = \exp(-\Gamma\Delta t)\chi^m. \tag{6.173}$$

使用方程 (6.173)，方程 (6.170) 最终变为

$$G^n = F^n\chi^0 + \sum_{m=0}^{n-2} F^{n-1-m}\chi^{m+1}$$
$$= F^n\chi^0 + \exp(-\Gamma\Delta t) \sum_{m=0}^{n-2} F^{n-1-m}\chi^m$$
$$= F^n\chi^0 + \exp(-\Gamma\Delta t)G^{n-1}, \tag{6.174}$$

其中

$$\chi^0 = \frac{b}{\Gamma}[1 - \exp(-\Gamma\Delta t)]. \tag{6.175}$$

比较方程 (6.162) 与方程 (6.174)，我们得到

$$b_y = \exp \left[ -\left( \frac{a_y}{\varepsilon_0} + \frac{\sigma_y}{\kappa_y \varepsilon_0} \right) \Delta t \right]$$

并且从方程 (6.175) 得到，

$$c_y = \frac{-\frac{\sigma_y}{\kappa_y \varepsilon_0}}{\frac{a_y}{\varepsilon_0} + \frac{\sigma_y}{\kappa_y \varepsilon_0}} \left\{ 1 - \exp \left[ -\left( \frac{a_y}{\varepsilon_0} + \frac{\sigma_y}{\kappa_y \varepsilon_0} \right) \Delta t \right] \right\}$$
$$= -\frac{\sigma_y}{\sigma_y \kappa_y + a_y \kappa_y^2} (1 - b_y)$$

等等。
使用此结果对方程 (6.166) 进行离散化，我们得到

$$\frac{\varepsilon_0 \varepsilon_2}{\Delta t} \left( E_x|_{i+\frac{1}{2},j,k}^n - E_x|_{i+\frac{1}{2},j,k}^{n-1} \right)$$
$$= \frac{1}{\kappa_y \Delta y} \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right)$$
$$- \frac{1}{\kappa_z \Delta z} \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right)$$
$$+ \left( \Psi_{Exy}|_{i+\frac{1}{2},j,k}^n - \Psi_{Exz}|_{i+\frac{1}{2},j,k}^n \right),$$

$$E_x|_{i+\frac{1}{2},j,k}^n = E_x|_{i+\frac{1}{2},j,k}^{n-1}$$
$$+ \frac{\Delta t}{\varepsilon_0 \varepsilon_2 \kappa_y \Delta y} \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right)$$
$$- \frac{\Delta t}{\varepsilon_0 \varepsilon_2 \kappa_z \Delta z} \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right)$$
$$+ \frac{\Delta t}{\varepsilon_0 \varepsilon_2} \left( \Psi_{Exy}|_{i+\frac{1}{2},j,k}^n - \Psi_{Exz}|_{i+\frac{1}{2},j,k}^n \right),$$

其中

$$\Psi_{Exy}|_{i+\frac{1}{2},j,k}^n = b_y \Psi_{Exy}|_{i+\frac{1}{2},j,k}^{n-1}$$
$$+ \frac{c_y}{\Delta y} \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right),$$

$$\Psi_{Exz}|_{i+\frac{1}{2},j,k}^n = b_z \Psi_{Exz}|_{i+\frac{1}{2},j,k}^{n-1}$$
$$+ \frac{c_z}{\Delta z} \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right).$$

#### 6.4.5 有耗介质

CPML 可以同样方式应用于有耗介质。在这种情况下，方程 (6.163) 修改为

$$\varepsilon_0 \varepsilon \frac{\partial E_x}{\partial t} + \sigma E_x = \frac{1}{\kappa_y} \frac{\partial H_z}{\partial y} - \frac{1}{\kappa_z} \frac{\partial H_y}{\partial z} + \zeta_y(t) * \frac{\partial H_z}{\partial y} - \zeta_z(t) * \frac{\partial H_y}{\partial z} \quad (6.183)$$

对方程 (6.183) 关于时间进行离散化，我们得到

$$\varepsilon_0 \varepsilon \frac{E_x^n - E_x^{n-1}}{\Delta t} + \sigma \frac{E_x^n + E_x^{n-1}}{2} = \frac{1}{\kappa_y} \frac{\partial H_z^{n-\frac{1}{2}}}{\partial y} - \frac{1}{\kappa_z} \frac{\partial H_y^{n-\frac{1}{2}}}{\partial z} + \zeta_y(t) * \frac{\partial H_z^{n-\frac{1}{2}}}{\partial y} - \zeta_z(t) * \frac{\partial H_y^{n-\frac{1}{2}}}{\partial z}, \quad (6.184)$$

然后

$$E_x^n = \left( \frac{2\varepsilon_0 \varepsilon - \sigma \Delta t}{2\varepsilon_0 \varepsilon + \sigma \Delta t} \right) E_x^{n-1} + \left( \frac{2\Delta t}{2\varepsilon_0 \varepsilon + \sigma \Delta t} \right) \times \left[ \frac{1}{\kappa_y} \frac{\partial H_z^{n-\frac{1}{2}}}{\partial y} - \frac{1}{\kappa_z} \frac{\partial H_y^{n-\frac{1}{2}}}{\partial z} + \zeta_y(t) * \frac{\partial H_z^{n-\frac{1}{2}}}{\partial y} - \zeta_z(t) * \frac{\partial H_y^{n-\frac{1}{2}}}{\partial z} \right]. \quad (6.185)$$

##### 6.4.5.1 色散介质

CPML 不过是将 $\nabla \times \mathbf{H}$ 的计算替换为涉及卷积积分的计算。以 $x$ 分量为例，

$$(\nabla \times \mathbf{H})_x \rightarrow \frac{1}{\kappa_y} \frac{\partial H_z}{\partial y} - \frac{1}{\kappa_z} \frac{\partial H_y}{\partial z} + \zeta_y(t) * \frac{\partial H_z}{\partial y} - \zeta_z(t) * \frac{\partial H_y}{\partial z}. \quad (6.186)$$

对于使用 ADE 方法的 Drude 色散介质，只需将方程 (6.52)（下面重新给出）中的 $\nabla \times \mathbf{H}$ 替换为方程 (6.186)，我们得到

$$\mathbf{E}^n = \frac{\left[ \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]}{\left[ \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \mathbf{E}^{n-1} + \frac{1}{\left[ \frac{\varepsilon_0 \varepsilon_\infty}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \times \left[ \nabla \times \mathbf{H}^{n-\frac{1}{2}} - \frac{1}{2} \left( 1 + \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \mathbf{J}^{n-1} \right]. \quad (6.187)$$

如果我们写出 $x$ 分量，

$$E_x^n = \frac{\left[ \frac{\varepsilon_0 \tilde{\varepsilon}_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]}{\left[ \frac{\varepsilon_0 \tilde{\varepsilon}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} E_x^{n-1} + \frac{1}{\left[ \frac{\varepsilon_0 \tilde{\varepsilon}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \times \left[ \frac{1}{\kappa_y} \frac{\partial H_z^{n-\frac{1}{2}}}{\partial y} - \frac{1}{\kappa_z} \frac{\partial H_y^{n-\frac{1}{2}}}{\partial z} + \zeta_y(t) * \frac{\partial H_z^{n-\frac{1}{2}}}{\partial y} - \zeta_z(t) * \frac{\partial H_y^{n-\frac{1}{2}}}{\partial z} - \frac{1}{2} \left( 1 + \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) J_x^{n-1} \right]. \quad (6.188)$$

对于洛伦兹色散介质，情况也是如此。

#### 6.4.6 PML 中的参数

PML 的厚度必须是有限的，其外壁必须以 PEC 终止。为了消除在 PEC 处的反射，逐步增加 PML 中的损耗非常重要。CFS-PML 中用于实现此目的的 $s_{\nu}$ 为

$$s_{\nu} = \kappa_{\nu} + \frac{\sigma_{\nu}}{a_{\nu} - i\omega\varepsilon_0}. \quad (6.189)$$

下面说明如何设定 $s_{\nu}$ 中包含的 $\sigma_{\nu}$、$\kappa_{\nu}$ 和 $a_{\nu}$。

电导率 $\sigma_z$ 给出了传播光的衰减。假设 PML 界面在 $+z$ 侧的坐标为 $z = z_0$，PML 层的厚度为 $d$，则设定电导率 $\sigma_z$ 的常用方法是

$$\sigma_z = \sigma_{\max} \left( \frac{z - z_0}{d} \right)^m, \quad (6.190)$$

其中 $\sigma_{\max}$ 是 PEC 之前的电导率。由该方程给出的电导率分布的 PML 的反射系数是入射角 $\theta$ 的函数，由下式给出

$$|r(\theta)| \simeq \exp \left[ - \frac{2\sigma_{\max} d}{(m+1)\varepsilon_0 c} \cos \theta \right]. \quad (6.191)$$

系数 2 是由 PML 往返引起的。如果允许的最大反射系数为 $|r_{\max}|$，则电导率的最大值 $\sigma_{\max}$ 由式 (6.191) 计算得出

$$\sigma_{\max} = - \frac{(m+1)\varepsilon_0 c}{2d} \ln |r_{\max}|, \quad (6.192)$$

并且应使用此值。

$\kappa_{\nu}$ 给出了倏逝波衰减的乘数，通常与 $\sigma_{\max}$ 类似，

$$\kappa_z = 1 + (\kappa_{\max} - 1) \left( \frac{z - z_0}{d} \right)^m \quad (6.193)$$

被使用 [46]。

另一方面，$a_{\nu}$ 给出了低频处的衰减。$a_{\nu}$ 越大，衰减越小。因此，与上述两个参数相反，$a_{\nu}$ 在 PML 界面处设置为最大值，在 PEC 处设置为零，即

$$a_z = a_{\max} \left( \frac{z_0 + d - z}{d} \right)^m \quad (6.194)$$

通常被使用。图 6.9 总结了上述 PML 参数。

关于乘数，$\sigma_{\nu}$ 和 $\kappa_{\nu}$ 通常使用 $3 \le m \le 4$。另一方面，对于 $a_{\nu}$，Gedney 的书 [46] 以 $m = 1$ 为例。在本书中，使用了 $\kappa_{\max} = 15$ 和 $a_{\max} = 0.2$。

![PML 中的参数。](img/6257e3cb567c70d58857dd6a4dda7f8d_163_0.png)

**图 6.9**
PML 中的参数。

### 6.5 源

我们将讨论源是振荡电偶极子和平面波的情况。对于平面波，描述了总场/散射场 (TF/SF) 方法。

#### 6.5.1 偶极子源

考虑源是微振荡偶极子的情况。偶极矩 $\boldsymbol{\mu}(t)$ 由下式给出

$$\boldsymbol{\mu}(t) = \boldsymbol{\mu}_0 \sin \omega t. \tag{6.195}$$

电流 $\boldsymbol{I}(t)$ 由偶极矩的时间导数给出，为

$$\boldsymbol{I}(t) = \frac{d\boldsymbol{\mu}(t)}{dt} = \omega \boldsymbol{\mu}_0 \cos \omega t. \tag{6.196}$$

使用 Yee 网格的单元尺寸，电流密度 $\boldsymbol{j}(t)$ 给出为

$$\boldsymbol{j}(t) = \left[ \frac{I_x(t)}{\Delta y \Delta z}, \frac{I_y(t)}{\Delta x \Delta z}, \frac{I_z(t)}{\Delta x \Delta y} \right]. \tag{6.197}$$

当存在电流源时，安培定律给出为

$$\nabla \times \boldsymbol{H} = \varepsilon_0 \varepsilon \frac{\partial \boldsymbol{E}}{\partial t} + \boldsymbol{j}. \tag{6.198}$$

像之前一样离散化这个方程，我们得到

$$E_x|_{i+\frac{1}{2},j,k}^n = E_x|_{i+\frac{1}{2},j,k}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i+\frac{1}{2},j-\frac{1}{2},k}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon} \right) j_x^{n-\frac{1}{2}}, \tag{6.199}$$

$$E_y|_{i,j+\frac{1}{2},k}^n = E_y|_{i,j+\frac{1}{2},k}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_x|_{i,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x|_{i,j+\frac{1}{2},k-\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta x} \right) \left( H_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} - H_z|_{i-\frac{1}{2},j+\frac{1}{2},k}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon} \right) j_y^{n-\frac{1}{2}}, \tag{6.200}$$

$$E_z|_{i,j,k+\frac{1}{2}}^n = E_z|_{i,j,k+\frac{1}{2}}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta x} \right) \left( H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y|_{i-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_x|_{i,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x|_{i,j-\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon} \right) j_z^{n-\frac{1}{2}}. \tag{6.201}$$

从这些方程可以看出，电流源定义的位置与电场相同，时间与磁场相同。在电流源所在的网格点，可以使用方程 (6.199)、(6.200) 和 (6.201) 代替方程 (6.7)、(6.8) 和 (6.9) 来计算时间演化。在存在德鲁德色散的情况下，我们可以遵循方程 (6.54)。

#### 6.5.2 TF/SF 方法

当平面波沿 $z$ 轴入射到在 $x$ 和 $y$ 方向上周期性的系统时，入射平面波的范围实际上是无限的，该波确实是平面波。通过将 $z = z_0$ 平面上的电场和 $z = z_0 + \Delta z/2$ 平面上的磁场添加到场中，可以很容易地引入平面波。然而，被 PML 包围的孤立系统需要一些技巧。一种常用的方法是总场/散射场 (TF/SF) 方法。在该方法中，在物体所在的区域计算整个电磁场，而在该区域之外仅计算散射场。因此，必须在两者之间的边界处进行修正以使它们一致。

![TE$_y$ 极化入射情况下的 TF/SF 方法。标有 * 的场需要修正。](img/6257e3cb567c70d58857dd6a4dda7f8d_165_0.png)

**图 6.10** TE$_y$ 极化入射情况下的 TF/SF 方法。标有 * 的场需要修正。

考虑如图 6.10 所示的 TE$_y$ 极化（电场垂直于 $y$ 轴）的平面波入射。在这种情况下，入射平面波的非零分量是 $E_x$、$E_z$ 和 $H_y$。我们在区域 $I_1\Delta x \leq x \leq I_2\Delta x$、$J_1\Delta y \leq y \leq J_2\Delta y$ 和 $K_1\Delta z \leq z \leq K_2\Delta z$ 内处理总电磁场，而在此区域之外仅处理散射场。当计算总电磁场区域和散射场区域之间边界（TF/SF 边界）附近的场的时间演化时，计算每个区域中的场所需的一些电磁场包含在不同的区域中。$x =$ 上的 $H_y$$(I_1 - 1/2)\Delta x$，这是计算总电磁场区域中 $x = I_1\Delta x$ 处 $E_z$ 时间演化所必需的，它位于散射场区域。因此，有必要加入入射场以构成总电磁场。即，

$$H_y^t|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} = H_y^s|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y^i|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}}, \quad (6.202)$$

其中上标 $t$、$s$ 和 $i$ 分别指代总电磁场、散射场和入射场。利用此关系，时间演化由下式给出

$$E_z^t|_{I_1,j,k+\frac{1}{2}}^n = E_z^t|_{I_1,j,k+\frac{1}{2}}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0\varepsilon\Delta x} \right) \left( H_y^t|_{I_1+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^s|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^i|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0\varepsilon\Delta y} \right) \left( H_x^t|_{I_1,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x^t|_{I_1,j-\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} \right). \quad (6.203)$$

类似地，由于

$$E_z^s|_{I_1,j,k+\frac{1}{2}}^n = E_z^t|_{I_1,j,k+\frac{1}{2}}^n - E_z^i|_{I_1,j,k+\frac{1}{2}}^n, \quad (6.204)$$

散射场区域中与 TF/SF 边界相切的磁场为

$$H_y^s|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n+\frac{1}{2}} = H_y^s|_{I_1-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0\mu\Delta z} \right) \left( E_x^s|_{I_1-\frac{1}{2},j,k+1}^n - E_x^s|_{I_1-\frac{1}{2},j,k}^n \right) + \left( \frac{\Delta t}{\mu_0\mu\Delta x} \right) \left( E_z^s|_{I_1,j,k+\frac{1}{2}}^n - E_z^i|_{I_1,j,k+\frac{1}{2}}^n - E_z^s|_{I_1-1,j,k+\frac{1}{2}}^n \right). \quad (6.205)$$

除了上述两个分量外，无需进行其他修正，因为时间演化计算不包含非零的入射场分量。此外，在 $x = I_2\Delta x$ 边界处，

$$E_z^t|_{I_2,j,k+\frac{1}{2}}^n = E_z^t|_{I_2,j,k+\frac{1}{2}}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0\varepsilon\Delta x} \right) \left( H_y^s|_{I_2+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y^i|_{I_2+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^t|_{I_2-\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0\varepsilon\Delta y} \right) \left( H_x^t|_{I_2,j+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x^t|_{I_2,j-\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} \right), \quad (6.206)$$

$$H_y^s|_{I_2+\frac{1}{2},j,k+\frac{1}{2}}^{n+\frac{1}{2}} = H_y^s|_{I_2+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0\mu\Delta z} \right) \left( E_x^s|_{I_2+\frac{1}{2},j,k+1}^n - E_x^s|_{I_2+\frac{1}{2},j,k}^n \right) + \left( \frac{\Delta t}{\mu_0\mu\Delta x} \right) \left( E_z^s|_{I_2+1,j,k+\frac{1}{2}}^n - E_z^t|_{I_2,j,k+\frac{1}{2}}^n + E_z^i|_{I_2,j,k+\frac{1}{2}}^n \right). \quad (6.207)$$

另一方面，在 $z = K_1 \Delta z$ 边界处，

$$E_x^t|_{i+\frac{1}{2}, j, K_1}^n = E_x^t|_{i+\frac{1}{2}, j, K_1}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_z^t|_{i+\frac{1}{2}, j+\frac{1}{2}, K_1}^{n-\frac{1}{2}} - H_z^t|_{i+\frac{1}{2}, j-\frac{1}{2}, K_1}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_y^t|_{i+\frac{1}{2}, j, K_1+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^s|_{i+\frac{1}{2}, j, K_1-\frac{1}{2}}^{n-\frac{1}{2}} - H_y^i|_{i+\frac{1}{2}, j, K_1-\frac{1}{2}}^{n-\frac{1}{2}} \right) \quad (6.208)$$

$$H_y^s|_{i+\frac{1}{2}, j, K_1-\frac{1}{2}}^{n+\frac{1}{2}} = H_y^s|_{i+\frac{1}{2}, j, K_1-\frac{1}{2}}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta z} \right) \left( E_x^t|_{i+\frac{1}{2}, j, K_1}^n - E_x^i|_{i+\frac{1}{2}, j, K_1}^n - E_x^s|_{i+\frac{1}{2}, j, K_1-1}^n \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta x} \right) \left( E_z^s|_{i+1, j, K_1-\frac{1}{2}}^n - E_z^s|_{i, j, K_1-\frac{1}{2}}^n \right). \quad (6.209)$$

同样，在 $z = K_2 \Delta z$ 边界处，

$$E_x^t|_{i+\frac{1}{2}, j, K_2}^n = E_x^t|_{i+\frac{1}{2}, j, K_2}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_z^t|_{i+\frac{1}{2}, j+\frac{1}{2}, K_2}^{n-\frac{1}{2}} - H_z^t|_{i+\frac{1}{2}, j-\frac{1}{2}, K_2}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_y^s|_{i+\frac{1}{2}, j, K_2+\frac{1}{2}}^{n-\frac{1}{2}} + H_y^i|_{i+\frac{1}{2}, j, K_2+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^t|_{i+\frac{1}{2}, j, K_2-\frac{1}{2}}^{n-\frac{1}{2}} \right) \quad (6.210)$$

$$H_y^s|_{i+\frac{1}{2}, j, K_2+\frac{1}{2}}^{n+\frac{1}{2}} = H_y^s|_{i+\frac{1}{2}, j, K_2+\frac{1}{2}}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta z} \right) \left( E_x^s|_{i+\frac{1}{2}, j, K_2+1}^n - E_x^t|_{i+\frac{1}{2}, j, K_2}^n + E_x^i|_{i+\frac{1}{2}, j, K_2}^n \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta x} \right) \left( E_z^s|_{i+1, j, K_2+\frac{1}{2}}^n - E_z^s|_{i, j, K_2+\frac{1}{2}}^n \right). \quad (6.211)$$

此外，在 $y = J_1 \Delta y$ 边界处，

$$H_x^s|_{i, J_1-\frac{1}{2}, k+\frac{1}{2}}^{n+\frac{1}{2}} = H_x^s|_{i, J_1-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta y} \right) \left( E_z^t|_{i, J_1, k+\frac{1}{2}}^n - E_z^i|_{i, J_1, k+\frac{1}{2}}^n - E_z^s|_{i, J_1-1, k+\frac{1}{2}}^n \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta z} \right) \left( E_y^s|_{i, J_1-\frac{1}{2}, k+1}^n - E_y^s|_{i, J_1-\frac{1}{2}, k}^n \right), \quad (6.212)$$

$$H_z^s|_{i+\frac{1}{2}, J_1-\frac{1}{2}, k}^{n+\frac{1}{2}} = H_z^s|_{i+\frac{1}{2}, J_1-\frac{1}{2}, k}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta x} \right) \left( E_y^s|_{i+1, J_1-\frac{1}{2}, k}^n - E_y^s|_{i, J_1-\frac{1}{2}, k}^n \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta y} \right) \left( E_x^t|_{i+\frac{1}{2}, J_1, k}^n - E_x^i|_{i+\frac{1}{2}, J_1, k}^n - E_x^s|_{i+\frac{1}{2}, J_1-1, k}^n \right). \quad (6.213)$$

同样，在 $y = J_2 \Delta y$ 边界处，

$$H_{x}^{s}|_{i, J_{2}+\frac{1}{2}, k+\frac{1}{2}}^{n+\frac{1}{2}} = H_{x}^{s}|_{i, J_{2}+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - \left(\frac{\Delta t}{\mu_{0} \mu \Delta y}\right)\left(E_{z}^{n}|_{i, J_{2}+1, k+\frac{1}{2}} - E_{z}^{n}|_{i, J_{2}, k+\frac{1}{2}} + E_{z}^{i}|_{i, J_{2}, k+\frac{1}{2}}^{n}\right) + \left(\frac{\Delta t}{\mu_{0} \mu \Delta z}\right)\left(E_{y}^{n}|_{i, J_{2}-\frac{1}{2}, k+1} - E_{y}^{n}|_{i, J_{2}-\frac{1}{2}, k}\right), \quad (6.214)$$

$$H_{z}^{s}|_{i+\frac{1}{2}, J_{2}+\frac{1}{2}, k}^{n+\frac{1}{2}} = H_{z}^{s}|_{i+\frac{1}{2}, J_{2}+\frac{1}{2}, k}^{n-\frac{1}{2}} - \left(\frac{\Delta t}{\mu_{0} \mu \Delta x}\right)\left(E_{y}^{s}|_{i+1, J_{2}+\frac{1}{2}, k}^{n} - E_{y}^{s}|_{i, J_{2}+\frac{1}{2}, k}^{n}\right) + \left(\frac{\Delta t}{\mu_{0} \mu \Delta y}\right)\left(E_{x}^{n}|_{i+\frac{1}{2}, J_{2}+1, k+1} - E_{x}^{n}|_{i+\frac{1}{2}, J_{2}, k} + E_{x}^{i}|_{i+\frac{1}{2}, J_{2}, k}^{n}\right). \quad (6.215)$$

在计算中唯一需要存储的场是总场区域中的总电磁场和散射场区域中的散射场。使用这些场执行通常的时间演化计算后，我们可以对入射场进行修正。

对于 TMy 极化（磁场垂直于 $y$ 轴）情况同样如此。此时，入射平面波仅包含 $E_y$、$H_x$ 和 $H_z$ 分量。在 $x = I_1 \Delta x$ 边界处，

$$E_{y}^{t}|_{i, j+\frac{1}{2}, k}^{n} = E_{y}^{t}|_{i, j+\frac{1}{2}, k}^{n-1} + \left(\frac{\Delta t}{\varepsilon_{0} \varepsilon \Delta y}\right)\left(H_{x}^{t}|_{i, j+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_{x}^{t}|_{i, j-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}}\right) - \left(\frac{\Delta t}{\varepsilon_{0} \varepsilon \Delta x}\right)\left(H_{z}^{t}|_{i+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_{z}^{s}|_{i-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_{z}^{i}|_{i-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}}\right). \quad (6.216)$$

类似地，

$$H_{z}^{s}|_{i-\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} = H_{z}^{s}|_{i-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - \left(\frac{\Delta t}{\mu_{0} \mu \Delta x}\right)\left(E_{y}^{t}|_{i, j+\frac{1}{2}, k}^{n} - E_{y}^{i}|_{i, j+\frac{1}{2}, k}^{n} - E_{y}^{s}|_{i-1, j+\frac{1}{2}, k}^{n}\right) + \left(\frac{\Delta t}{\mu_{0} \mu \Delta y}\right)\left(E_{x}^{s}|_{i-\frac{1}{2}, j+1, k}^{n} - E_{x}^{s}|_{i-\frac{1}{2}, j, k}^{n}\right). \quad (6.217)$$

在 $x = I_2 \Delta x$ 边界处，

$$E_{y}^{t}|_{I, j+\frac{1}{2}, k}^{n} = E_{y}^{t}|_{I, j+\frac{1}{2}, k}^{n-1} + \left(\frac{\Delta t}{\varepsilon_{0} \varepsilon \Delta y}\right)\left(H_{x}^{t}|_{I, j+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_{x}^{t}|_{I, j-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}}\right) - \left(\frac{\Delta t}{\varepsilon_{0} \varepsilon \Delta x}\right)\left(H_{z}^{s}|_{I+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} + H_{z}^{i}|_{I+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_{z}^{t}|_{I-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}}\right), \quad (6.218)$$

来源

157

$$H_z^s|_{I+\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} = H_z^s|_{I+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta x} \right) \left( E_y^s|_{I+1, j+\frac{1}{2}, k}^n - E_y^s|_{I, j+\frac{1}{2}, k}^n + E_y^i|_{I, j+\frac{1}{2}, k}^n \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta y} \right) \left( E_x^s|_{I+\frac{1}{2}, j+1, k}^n - E_x^s|_{I+\frac{1}{2}, j, k}^n \right).$$

(6.219)

另一方面，在 $y = J_1 \Delta y$ 边界上，

$$E_x^t|_{i+\frac{1}{2}, J, k}^n = E_x^t|_{i+\frac{1}{2}, J, k}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_z^t|_{i+\frac{1}{2}, J+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_z^s|_{i+\frac{1}{2}, J-\frac{1}{2}, k}^{n-\frac{1}{2}} - H_z^i|_{i+\frac{1}{2}, J-\frac{1}{2}, k}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_y^t|_{i+\frac{1}{2}, J, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^t|_{i+\frac{1}{2}, J, k-\frac{1}{2}}^{n-\frac{1}{2}} \right),$$

(6.220)

$$E_z^t|_{i, J, k+\frac{1}{2}}^n = E_z^t|_{i, J, k+\frac{1}{2}}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta x} \right) \left( H_y^t|_{i+\frac{1}{2}, J, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^t|_{i-\frac{1}{2}, J, k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_x^t|_{i, J+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x^s|_{i, J-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x^i|_{i, J-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} \right).$$

(6.221)

同样，在 $y = J_2 \Delta y$ 边界上，

$$E_x^t|_{i+\frac{1}{2}, J, k}^n = E_x^t|_{i+\frac{1}{2}, J, k}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_z^s|_{i+\frac{1}{2}, J+\frac{1}{2}, k}^{n-\frac{1}{2}} + H_z^i|_{i+\frac{1}{2}, J+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_z^t|_{i+\frac{1}{2}, J-\frac{1}{2}, k}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_y^t|_{i+\frac{1}{2}, J, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^t|_{i+\frac{1}{2}, J, k-\frac{1}{2}}^{n-\frac{1}{2}} \right),$$

(6.222)

$$E_z^t|_{i, J, k+\frac{1}{2}}^n = E_z^t|_{i, J, k+\frac{1}{2}}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta x} \right) \left( H_y^t|_{i+\frac{1}{2}, J, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_y^t|_{i-\frac{1}{2}, J, k+\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta y} \right) \left( H_x^s|_{i, J+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} + H_x^i|_{i, J+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x^t|_{i, J-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} \right).$$

(6.223)

此外，在 $z = K_1 \Delta z$ 边界上，

$$E_y^t|_{i, j+\frac{1}{2}, k}^n = E_y^t|_{i, j+\frac{1}{2}, k}^{n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_x^t|_{i, j+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} - H_x^s|_{i, j+\frac{1}{2}, k-\frac{1}{2}}^{n-\frac{1}{2}} - H_x^i|_{i, j+\frac{1}{2}, k-\frac{1}{2}}^{n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta x} \right) \left( H_z^t|_{i+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} - H_z^t|_{i-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} \right),$$

(6.224)

158 FDTD（时域有限差分）方法

$$H_{x|_{i,j+\frac{1}{2},k-\frac{1}{2}}}^{s|n+\frac{1}{2}} = H_{x|_{i,j+\frac{1}{2},k-\frac{1}{2}}}^{s|n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta y} \right) \left( E_{z|_{i,j+1,k-\frac{1}{2}}}^{s|n} - E_{z|_{i,j,k-\frac{1}{2}}}^{s|n} \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta z} \right) \left( E_{y|_{i,j+\frac{1}{2},k}}^{t|n} - E_{y|_{i,j+\frac{1}{2},k-1}}^{t|n} - E_{y|_{i,j+\frac{1}{2},k-1}}^{s|n} \right). \quad (6.225)$$

同样，在 $z = K_2 \Delta z$ 边界上，

$$E_{y|_{i,j+\frac{1}{2},K}}^{t|n} = E_{y|_{i,j+\frac{1}{2},K}}^{t|n-1} + \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta z} \right) \left( H_{x|_{i,j+\frac{1}{2},K+\frac{1}{2}}}^{s|n-\frac{1}{2}} + H_{x|_{i,j+\frac{1}{2},K+\frac{1}{2}}}^{t|n-\frac{1}{2}} - H_{x|_{i,j+\frac{1}{2},K-\frac{1}{2}}}^{t|n-\frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_0 \varepsilon \Delta x} \right) \left( H_{z|_{i+\frac{1}{2},j+\frac{1}{2},K}}^{t|n-\frac{1}{2}} - H_{z|_{i-\frac{1}{2},j+\frac{1}{2},K}}^{t|n-\frac{1}{2}} \right). \quad (6.226)$$

$$H_{x|_{i,j+\frac{1}{2},K+\frac{1}{2}}}^{s|n+\frac{1}{2}} = H_{x|_{i,j+\frac{1}{2},K+\frac{1}{2}}}^{s|n-\frac{1}{2}} - \left( \frac{\Delta t}{\mu_0 \mu \Delta y} \right) \left( E_{z|_{i,j+1,K+\frac{1}{2}}}^{s|n} - E_{z|_{i,j,K+\frac{1}{2}}}^{s|n} \right) + \left( \frac{\Delta t}{\mu_0 \mu \Delta z} \right) \left( E_{y|_{i,j+\frac{1}{2},K+1}}^{s|n} - E_{y|_{i,j+\frac{1}{2},K}}^{t|n} + E_{y|_{i,j+\frac{1}{2},K}}^{t|n} \right). \quad (6.227)$$

#### 6.5.3 色散介质穿越 TF/SF 边界

当介质遵循德鲁德色散且入射场为 $\text{TE}_y$ 偏振时，在 $x = I_1 \Delta x$ 处的电场 $E_z$ 的一个例子，

$$E_{z|_{I_1,j,k+\frac{1}{2}}}^{t|n} = \frac{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} E_{z|_{I_1,j,k+\frac{1}{2}}}^{t|n-1} + \frac{1/\Delta x}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \times \left( H_{y|_{I_1+\frac{1}{2},j,k+\frac{1}{2}}}^{t|n-\frac{1}{2}} - H_{y|_{I_1+\frac{1}{2},j,k-\frac{1}{2}}}^{s|n-\frac{1}{2}} - H_{y|_{I_1+\frac{1}{2},j,k-\frac{1}{2}}}^{t|n-\frac{1}{2}} \right) - \frac{1/\Delta y}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \left( H_{x|_{I_1,j+\frac{1}{2},k+\frac{1}{2}}}^{t|n-\frac{1}{2}} - H_{x|_{I_1,j-\frac{1}{2},k+\frac{1}{2}}}^{t|n-\frac{1}{2}} \right) + \frac{1}{2} \frac{1}{\left[ \frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2} \left( \frac{\varepsilon_0 \omega_p^2 \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) \right]} \left( 1 + \frac{1 - \Gamma \Delta t / 2}{1 + \Gamma \Delta t / 2} \right) J_{z|_{I_1,j,k+\frac{1}{2}}}^{t|n-1}. \quad (6.228)$$

因此，在使用常规 ADE 进行计算后，仅需要对应于入射场的修正项，即

$$-\frac{1/\Delta x}{\left[\frac{\varepsilon_0 \varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left(\frac{\varepsilon_0 \omega_p^2 \Delta t/2}{1+\Gamma \Delta t/2}\right)\right]} H_{y|_{I_1+\frac{1}{2}, j, k-\frac{1}{2}}}^{i|n-\frac{1}{2}} \quad (6.229)$$

换句话说，我们只需要改变入射场的系数。

#### 6.5.4 数值色散

如果所有 TF/SF 边界都设置在无色散的自由空间中，似乎不会出现问题，因为边界处的入射电磁场可以解析计算。然而，实际上会出现问题。这个问题是由 FDTD 固有的数值色散引起的。数值色散也称为网格色散。

由 FDTD 方法获得的波数 $\tilde{k}$ 偏离理论波数，由下式给出

$$\left[\frac{1}{v_p \Delta t} \sin\left(\frac{\omega \Delta t}{2}\right)\right]^2 = \left[\frac{1}{\Delta x} \sin\left(\frac{\tilde{k}_x \Delta x}{2}\right)\right]^2 + \left[\frac{1}{\Delta y} \sin\left(\frac{\tilde{k}_y \Delta y}{2}\right)\right]^2 + \left[\frac{1}{\Delta z} \sin\left(\frac{\tilde{k}_z \Delta z}{2}\right)\right]^2, \quad (6.230)$$

其中 $v_p$ 是相速度。这个关系式就是 FDTD 中的数值色散。在 $\Delta x, \Delta y, \Delta z, \Delta t \to 0$ 的极限下，该方程收敛于普通平面波的以下色散关系，

$$\left(\frac{\omega}{v_p}\right)^2 = k_x^2 + k_y^2 + k_z^2. \quad (6.231)$$

当解析确定的入射场应用于 TF/SF 边界时，随着时间的推移，它与在 TF 区域中传播的入射场之间存在相位差，如图 6.11 所示。这是实际不存在的散射场的来源，并成为误差的来源。

TF/SF 边界可能设置在均匀介质中，例如如图 6.12(a) 所示的自由空间中孤立物体的平面波入射。然而，在实际系统中，如图 6.12(b) 所示，物体通常放置在某种基板上。在这种情况下，即使忽略数值色散，解析获得入射场也相当复杂。对于脉冲光源，频率分布很宽，因此必须对时间波形进行傅里叶变换并表示在频域中，并且必须计算每个频率分量的反射和透射系数，然后变换回时域。

#### 6.5.5 斜入射平面波

解决这类问题的一个常用方法是，在入射场的传播方向（波矢量方向）上进行一维 FDTD 辅助计算，并将结果用作 TF/SF 方法中的入射场。这种方法的优点在于，即使计算域包含基底或多层结构，也能轻松应用。

如果入射场的传播方向沿坐标轴，这种方法很简单；但如果传播方向与坐标轴成一定角度，那么一维 FDTD 中定义电磁场的位置就与三维 FDTD 中不同。因此，如果试图将一维 FDTD 的结果作为三维 FDTD 的输入，就需要进行插值等创新处理。而且，这种方法也无法应用于包含基底的系统。

我们介绍 Zhang 和 Seideman [47] 提出的方法，用于处理当介质包含一个界面垂直于某一坐标轴的基底或多层结构时的斜入射平面波。以一个在 $y$ 方向上均匀的系统为例，考虑一个 $\text{TE}_y$ 偏振的入射平面波，其波矢量 $\boldsymbol{k}$ 位于 $xz$ 平面内，磁场指向 $y$ 方向。假设介电常数仅在 $z$ 方向上变化。

频域中的麦克斯韦方程组为

$$\frac{\partial E_x}{\partial z} - \frac{\partial E_z}{\partial x} = i\omega\mu_0 H_y, \quad (6.232)$$
$$\frac{\partial H_y}{\partial x} = -i\omega\varepsilon_0\varepsilon(\omega)E_z, \quad (6.233)$$
$$\frac{\partial H_y}{\partial z} = i\omega\varepsilon_0\varepsilon(\omega)E_x, \quad (6.234)$$

其中 $\varepsilon(\omega)$ 是包含损耗和色散的复相对介电常数，并假设所有介质的相对磁导率为 $\mu = 1$。首先，我们必须将这些方程表示为沿 $z$ 方向的一维传播。将方程 (6.233) 对 $x$ 求导并代入方程 (6.232)，我们得到

$$\frac{\partial E_x}{\partial z} = i\omega\mu_0 H_y + \frac{1}{-i\omega\varepsilon_0\varepsilon(\omega)} \frac{\partial^2 H_y}{\partial x^2}. \quad (6.235)$$

由于相位匹配条件，$x$ 方向的波数 $k_x$ 在所有层中取相同的值，因此，

$$\frac{\partial^2 H_y}{\partial x^2} = -k_x^2 H_y \quad (6.236)$$

如果入射侧的第一层无损耗，其相对介电常数为 $\varepsilon_{1r}$，入射角为 $\theta$，则 $k_x$ 由下式给出

$$k_x = \omega\sqrt{\varepsilon_0\varepsilon_{1r}\mu_0} \sin\theta. \quad (6.237)$$

将方程 (6.237) 代入方程 (6.236)，并进一步将方程 (6.236) 代入方程 (6.235)，我们得到

$$\frac{\partial E_x}{\partial z} = i\omega\mu_0 \left[ \frac{\varepsilon(\omega) - \varepsilon_{1r} \sin^2\theta}{\varepsilon(\omega)} \right] H_y. \quad (6.238)$$

如果介质既无损耗也无色散，这些方程可以很容易地转换到时域并适用于 FDTD。然而，对于有损耗或色散的介质，则需要额外的工作。Jiang 等人 [48] 进行了这种巧妙的处理。

我们引入一个新变量 $H'_z$，将方程 (6.238) 分解为以下两部分：

$$\frac{\partial E_x}{\partial z} = i\omega\mu_0 H'_y, \quad (6.239)$$
$$H'_y = \frac{\varepsilon(\omega) - \varepsilon_{1r} \sin^2 \theta}{\varepsilon(\omega)} H_y. \quad (6.240)$$

对于色散介质，方程 (6.234) 和 (6.239) 可以使用常规的 ADE 方法在时域中进行离散化。接下来，将方程 (6.240) 两边乘以 $\varepsilon_z(\omega)$，我们得到

$$\varepsilon(\omega) H'_y = [\varepsilon(\omega) - \varepsilon_{1r} \sin^2 \theta] H_y. \quad (6.241)$$

首先，考虑有损耗介质的情况，即

$$\varepsilon(\omega) = \varepsilon_{\infty} - \frac{\sigma}{i\omega\varepsilon_0}. \quad (6.242)$$

将方程 (6.242) 代入方程 (6.241)，我们得到

$$\left(\varepsilon_{\infty} - \frac{\sigma}{i\omega\varepsilon_0}\right) H'_y = \left(\varepsilon' - \frac{\sigma}{i\omega\varepsilon_0}\right) H_y, \quad (6.243)$$
$$(-i\omega\varepsilon_0\varepsilon_{\infty} + \sigma) H'_y = (-i\omega\varepsilon_0\varepsilon' + \sigma) H_y, \quad (6.244)$$

其中

$$\varepsilon' = \varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta. \quad (6.245)$$

将方程 (6.244) 表示在时域中，我们得到

$$\varepsilon_0\varepsilon_{\infty} \frac{\partial H'_y}{\partial t} + \sigma H'_y = \varepsilon_0\varepsilon' \frac{\partial H_y}{\partial t} + \sigma H_y. \quad (6.246)$$

时域方程 (6.234)、(6.239) 和 (6.246) 是一维 FDTD 时间演进所必需的。这些方程可以总结为

$$\varepsilon_0\varepsilon_{\infty} \frac{\partial E_x}{\partial t} + \sigma E_x = -\frac{\partial H_y}{\partial z}, \quad (6.247)$$
$$\mu_0 \frac{\partial H'_y}{\partial t} = -\frac{\partial E_x}{\partial z}, \quad (6.248)$$
$$\varepsilon_0\varepsilon_{\infty} \frac{\partial H'_y}{\partial t} + \sigma H'_y = \varepsilon_0\varepsilon' \frac{\partial H_y}{\partial t} + \sigma H_y. \quad (6.249)$$

接下来，我们考虑方程 (6.249) 的离散化，即

$$\varepsilon_0 \varepsilon_{\infty} \frac{H_y|^{n+\frac{1}{2}} - H_y|^{n-\frac{1}{2}}}{\Delta t} + \sigma \frac{H_y|^{n+\frac{1}{2}} + H_y|^{n-\frac{1}{2}}}{2}$$
$$= \varepsilon_0 \varepsilon' \frac{H_y|^{n+\frac{1}{2}} - H_y|^{n-\frac{1}{2}}}{\Delta t} + \sigma \frac{H_y|^{n+\frac{1}{2}} + H_y|^{n-\frac{1}{2}}}{2}.$$
(6.250)

因此，我们得到

$$H_y|^{n+\frac{1}{2}} = \frac{2\varepsilon_0 \varepsilon' - \sigma \Delta t}{2\varepsilon_0 \varepsilon' + \sigma \Delta t} H_y|^{n-\frac{1}{2}} + \frac{2\varepsilon_0 \varepsilon_{\infty} + \sigma \Delta t}{2\varepsilon_0 \varepsilon' + \sigma \Delta t} H_y'|^{n+\frac{1}{2}}$$
$$- \frac{2\varepsilon_0 \varepsilon_{\infty} - \sigma \Delta t}{2\varepsilon_0 \varepsilon' + \sigma \Delta t} H_y'|^{n+\frac{1}{2}}.$$
(6.251)

作为一个例子，让我们考虑介质的介电常数服从 Drude 色散的情况，表示为

$$\varepsilon(\omega) = \varepsilon_{\infty} - \frac{\omega_p^2}{\omega^2 + i\Gamma\omega}.$$
(6.252)

将方程 (6.252) 代入方程 (6.241)，我们得到

$$\left( \varepsilon_{\infty} - \frac{\omega_p^2}{\omega^2 + i\Gamma\omega} \right) H_y' = \left( \varepsilon_{\infty} - \frac{\omega_p^2}{\omega^2 + i\Gamma\omega} - \varepsilon_{1r} \sin^2 \theta \right) H_y,$$
(6.253)

$$(\varepsilon_{\infty} \omega^2 + i\Gamma \varepsilon_{\infty} \omega - \omega_p^2) H_y'$$
$$= [(\varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta)\omega^2 + i\Gamma(\varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta)\omega - \omega_p^2] H_y.$$
(6.254)

在时域中，它表示为

$$\varepsilon_{\infty} \frac{\partial^2 H_y'}{\partial t^2} + \Gamma \varepsilon_{\infty} \frac{\partial H_y'}{\partial t} + \omega_p^2 H_y'$$
$$= (\varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta) \frac{\partial^2 H_y}{\partial t^2} + \Gamma(\varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta) \frac{\partial H_y}{\partial t} + \omega_p^2 H_y.$$
(6.255)

方程 (6.234)、(6.239) 和 (6.255) 是一维 FDTD 时间演进所必需的。这些方程在时域中表示并总结为

$$\varepsilon_0 \varepsilon_{\infty} \frac{\partial E_x}{\partial t} + J_x = -\frac{\partial H_y}{\partial z},$$
(6.256)
$$\mu_0 \frac{\partial H_y}{\partial t} = -\frac{\partial E_x}{\partial z},$$
(6.257)

$$\varepsilon_{\infty} \frac{\partial^2 H_y'}{\partial t^2} + \Gamma \varepsilon_{\infty} \frac{\partial H_y'}{\partial t} + \omega_p^2 H_y'$$
$$= (\varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta) \frac{\partial^2 H_y}{\partial t^2} + \Gamma(\varepsilon_{\infty} - \varepsilon_{1r} \sin^2 \theta) \frac{\partial H_y}{\partial t} + \omega_p^2 H_y.$$
(6.258)

接下来，我们考虑方程 (6.258) 的离散化。这里我们需要处理关于时间的二阶导数。采用与之前相同的方式离散化这个二阶导数，我们得到

$$\frac{\partial^2 H}{\partial t^2} = \frac{H|^{n+\frac{1}{2}} - 2H|^{n-\frac{1}{2}} + H|^{n-\frac{3}{2}}}{\Delta t^2}$$ (6.259)

通常使用的一阶和零阶导数为

$$\frac{\partial H}{\partial t} = \frac{H|^{n+\frac{1}{2}} - H|^{n-\frac{1}{2}}}{\Delta t}$$ (6.260)

$$H = \frac{H|^{n+\frac{1}{2}} + H|^{n-\frac{1}{2}}}{2}$$ (6.261)

方程 (6.259) 是在时间 $t = (n - 1/2)\Delta t$ 处的场，而方程 (6.260) 和 (6.261) 是在时间 $t = n\Delta t$ 处的场，因此时间并不相同。所以，为了将时间匹配到 $t = (n - 1/2)\Delta t$，

$$\frac{\partial H}{\partial t} = \frac{H|^{n+\frac{1}{2}} - H|^{n-\frac{3}{2}}}{2\Delta t}$$ (6.262)

$$H = H|^{n-\frac{1}{2}}$$ (6.263)

必须被使用。作为替代，Zhang 等人 [47] 使用以下方程代替上述方程：

$$H = \frac{H|^{n+\frac{1}{2}} + H|^{n-\frac{3}{2}}}{2}$$ (6.264)

将方程 (6.259)、(6.262) 和 (6.263) 代入方程 (6.258)，我们得到

$$\varepsilon_{\infty} \frac{H_y'|^{n+\frac{1}{2}} - 2H_y'|^{n-\frac{1}{2}} + H_y'|^{n-\frac{3}{2}}}{\Delta t^2} + \Gamma \varepsilon_{\infty} \frac{H_y'|^{n+\frac{1}{2}} - H_y'|^{n-\frac{3}{2}}}{2\Delta t} + \omega_p^2 H_y'|^{n-\frac{1}{2}}$$
$$= \varepsilon' \frac{H_y|^{n+\frac{1}{2}} - 2H_y|^{n-\frac{1}{2}} + H_y|^{n-\frac{3}{2}}}{\Delta t^2} + \Gamma \varepsilon' \frac{H_y|^{n+\frac{1}{2}} - H_y|^{n-\frac{3}{2}}}{2\Delta t} + \omega_p^2 H_y|^{n-\frac{1}{2}}.$$ (6.265)

因此，

$$H_y|^{n+\frac{1}{2}} = \frac{4\varepsilon' - 2\omega_p^2 \Delta t^2}{\varepsilon'(2 + \Gamma \Delta t)} H_y|^{n-\frac{1}{2}} - \frac{\varepsilon'(2 - \Gamma \Delta t)}{\varepsilon'(2 + \Gamma \Delta t)} H_y|^{n-\frac{3}{2}}$$ (6.266)
$$+ \frac{\varepsilon_{\infty}(2 + \Gamma \Delta t)}{\varepsilon'(2 + \Gamma \Delta t)} H_y'|^{n+\frac{1}{2}} - \frac{4\varepsilon_{\infty} - 2\omega_p^2 \Delta t^2}{\varepsilon'(2 + \Gamma \Delta t)} H_y'|^{n-\frac{1}{2}}$$
$$+ \frac{\varepsilon_{\infty}(2 - \Gamma \Delta t)}{\varepsilon'(2 + \Gamma \Delta t)} H_y'|^{n-\frac{3}{2}}.$$ (6.267)

对于一维 FDTD，通常的 CPML 可以不加修改地应用 [48]。

在 CPML 区域内，方程 (6.256) 和 (6.257) 可以分别重写如下，

$$\varepsilon_0 \varepsilon_{\infty} \frac{\partial E_x}{\partial t} + \sigma E_x + J_x = -\frac{1}{\kappa_z} \frac{\partial H_y}{\partial z} - \zeta_z * \frac{\partial H_y}{\partial z}, \quad (6.268)$$

$$\mu_0 \frac{\partial H_y'}{\partial t} = -\frac{1}{\kappa_z} \frac{\partial E_x}{\partial z} - \zeta_z * \frac{\partial E_x}{\partial z}. \quad (6.269)$$

在实际执行 $z$ 方向的一维 FDTD 时，必须考虑 Courant 条件。$z$ 方向的相速度 $v_z$ 为

$$v_z = \frac{c}{\sqrt{\varepsilon_{1r}} \cos \theta}. \quad (6.270)$$

因此，时间步长必须满足以下条件：

$$\Delta t_{\text{1D}} < \frac{\Delta z}{v_z} = \frac{\sqrt{\varepsilon_{1r}} \cos \theta}{c} \Delta z. \quad (6.271)$$

随着入射角 $\theta$ 的增大，$v_z$ 会变得比真空中的光速更快。因此，$\Delta t_{\text{1D}}$ 必须相应地减小。另一方面，如果三维 FDTD 中的时间步长 $\Delta t_{\text{3D}}$ 设置为与一维 FDTD 中的 $\Delta t_{\text{1D}}$ 相同的值，计算时间会变长。然而，在三维 FDTD 中，我们可以采用通常的 Courant 条件来设置时间步长 $\Delta t_{\text{3D}}$。Çapoğlu 和 Smith [49] 提出了一种解决此问题的方法。该方法使用满足 $\Delta t_{\text{1D}} = \Delta t_{\text{3D}}/k, (k = 3, 5, 7, ...)$ 的一维 FDTD 时间步长。然后，通过抽取一维 FDTD 的结果，将其用作三维 FDTD 的入射场。

在一维 FDTD 计算中，如方程 (6.256) 和 (6.257) 所示，必须对 $E_x$ 和 $H_y'$ 在 TF/SF 边界处进行修正。如果入射场是 $\text{TE}_y$ 极化，那么在垂直于 $x$ 轴的 TF/SF 边界处需要补偿的场是图 6.13 中 A 线上的 $H_y$ 和 B 线上的 $E_z$。在垂直于 $z$ 轴的 TF/SF 边界处，需要补偿的是 D 线上的 $H_y$ 和 E 线上的 $E_x$。在垂直于 $y$ 轴的 TF/SF 边界处，需要对 $E_x$ 和 $E_z$ 进行补偿。计算过程如下。首先，在 A 线上执行一维 FDTD 以获得 $H_y$。接下来，获得 B 线上的 $E_z$，这无法直接获得。因此，首先通过对 A 线上的 $H_y$ 施加时间延迟来获得 C 线上的 $H_y$。然后，根据 A 线和 C 线上的 $H_y$，获得 B 线上的 $E_z$。F 线上的 $H_y$ 和 G 线上的 $E_x$ 分别通过对 A 线上的 $H_y$ 和 $E_x$ 施加时间延迟获得。

在具有相同 $z$ 位置且 $x$ 方向距离为 $I\Delta x$ 的位置处的场的时间延迟 $\tau$ 可以计算如下。$x$ 方向的相速度由下式给出

$$v_x = \frac{c}{k_x} = \frac{c}{\sqrt{\varepsilon_{1r}} \sin \theta}. \quad (6.272)$$

![](img/6257e3cb567c70d58857dd6a4dda7f8d_178_0.png)

**图 6.13**
TF/SF 边界。

因此，时间延迟为

$$\tau = \frac{I\Delta x}{v_x} = \frac{\sqrt{\varepsilon_{1r}}\sin\theta}{c}I\Delta x. \quad (6.273)$$

当延迟时间表示为 $\tau = (l+w)\Delta t$（$l$ 是整数，$0 \le w < 1$）时，例如，可以通过插值获得 $E_x$：

$$E_x^i|_{i+I+\frac{1}{2},j,k}^n = (1-w)E_x^i|_{i+\frac{1}{2},j,k}^{n-l} + wE_x^i|_{i+\frac{1}{2},j,k}^{n-l+1}. \quad (6.274)$$

#### 6.5.6 源波形

在确定波源的时间波形时，需要考虑几件事。一个是直流分量的存在与否，它不传播，因此会永远停留在原地。另一个是当源由单频连续波 (CW) 激励时，会包含高频分量。如果使用在时间 $t = 0$ 处振幅阶跃变化的正弦波，会产生具有大振幅的高频分量。为了避免这种情况，需要使用振幅缓慢变化的正弦波。一个例子是以下方程给出的波形：

$$j(t) = \begin{cases} 0 & (t < 0) \\ \frac{1}{2}(1 - \cos a\omega t)\sin\omega t & (0 \le t < \pi/a\omega) \\ \sin\omega t & (\pi/a\omega \le t) \end{cases} \quad (6.275)$$

图 6.14(a) 是 $a = 1/4$ 时的波形。虚线是通过下式计算的电荷 $Q(t)$

![](img/6257e3cb567c70d58857dd6a4dda7f8d_179_0.png)

**图 6.14**
由 (a) 方程 (6.275) 和 (b) 方程 (6.277) 给出的源波形。实线代表 $j(t)$，虚线代表 $Q(t)$。

$$Q(t) = \int_0^t j(t')dt'. \tag{6.276}$$

从图中可以看出，稳态电荷的平均值不为零，而是向负侧偏移，表明产生了稳态电荷（直流分量）。解决这个问题的方法是使用余弦波代替正弦波作为载波。即，

$$j(t) = \begin{cases} 0 & (t < 0) \\ \frac{1}{2}(1 - \cos a\omega t)\cos \omega t & (0 \le t < \pi/a\omega) \\ \cos \omega t & (\pi/a\omega \le t) \end{cases} \tag{6.277}$$

图 6.14(b) 显示了其波形。可以看出，积分的平均值（直流分量）为零。当 $a = 1/m$（$m$ 是整数）时，这总是成立的。

#### 6.5.7 频率分析

一种方法是使用单频连续波作为入射光，并计算系统的稳态，这需要在不同频率下依次进行。这种方法并不合适，因为使用 FDTD 方法获得稳态解需要时间，这与 RCWA 等频域方法不同，后者从一开始就直接获得稳态解。然而，由于 FDTD 方法提供时域解，可以通过使用短脉冲光作为输入来获得频率响应。短脉冲的频率分量与短脉冲的时间波形呈傅里叶变换关系。因此，通过对输出的时间波形进行傅里叶变换并除以输入的时间波形，即可获得系统的频率响应。这种方法的优点在于，只需进行一次时间演化的计算即可完成频率分析。进行傅里叶变换时，需要存储所需观测位置处电场和磁场的时间序列值。然而，只需存储经过适当稀疏化后的值即可。通过稀疏化这些值，可以显著减少存储所需的内存。

正弦调制高斯波形常被用作确定频率响应的脉冲。正弦调制高斯脉冲由下式给出

$$E(t) = \exp\left[-\left(\frac{t}{\tau}\right)^2\right] \sin \omega_0 t. \qquad (6.278)$$

该波形的频谱 $\hat{E}(\omega)$ 通过傅里叶变换得到

$$\hat{E}(\omega) = \int_{-\infty}^{\infty} E(t) \exp(-i\omega t) dt$$
$$= \frac{\sqrt{\pi}\tau}{2i} \left\{ \exp\left[-\left(\frac{\tau}{2}\right)^2 (\omega + \omega_0)^2\right] - \exp\left[-\left(\frac{\tau}{2}\right)^2 (\omega - \omega_0)^2\right] \right\}. \qquad (6.279)$$

![](img/6257e3cb567c70d58857dd6a4dda7f8d_180_0.png)

**图 6.15**
TM 极化平面波。

作为在真空中传播的入射场示例，考虑如**图 6.15** 所示的以入射角 $\theta$ 入射的 $\text{TE}_y$ 波。对于上述正弦调制高斯脉冲，电场和磁场由下式给出

$$E_x = \exp\left[-\left(\frac{t - t_0 - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta}{\tau}\right)^2\right] \times \sin\left[\omega_0\left(t - t_0 - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta\right)\right]\cos\theta, \quad (6.280)$$

$$E_z = -\exp\left[-\left(\frac{t - t_0 - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta}{\tau}\right)^2\right] \times \sin\left[\omega_0\left(t - t_0 - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta\right)\right]\sin\theta, \quad (6.281)$$

$$H_y = \frac{1}{z_0}\exp\left[-\left(\frac{t - t_0 - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta}{\tau}\right)^2\right] \times \sin\left[\omega_0\left(t - t_0 - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta\right)\right]. \quad (6.282)$$

这里的问题是 $t_0$ 应取多大。如果 $t_0$ 太小，会产生残余电荷。根据我们的经验，设置 $t_0 \geq 5\tau$ 就足够了，当然，这取决于所需的精度。

#### 6.5.8 周期性边界下的斜入射

在计算空间周期性物体的光学响应时，如果入射方向垂直于周期方向，则完全没有问题。然而，对于斜入射，在设置周期性边界条件时会出现困难。

已经提出了多种方法来引入周期性边界下的斜入射光。它们的特点如图 6.16 所示。正弦-余弦法 [51] 允许在 $k_x - \omega$ 空间中同时计算一个点，其中 $k_x$ 是面内波矢。最复杂的是由 Roden 等人 [52] 开发的分裂场方法。该方法为单个入射角提供了宽带频率响应。相比之下，Aminian 和 Rahmat-Samii [53] 提出了一种更简单的方法，称为谱 FDTD。该方法允许一次性计算 $k_x - \omega$ 空间中 $k_x = const.$ 线上的频率响应。这种方法的问题在于入射脉冲平面波包含倏逝波。由于倏逝波平行于周期传播，而 PML 对它们没有影响，因此在存在某些谐振的地方，倏逝波会发散。Yang 等人 [50] 提出了解决这个问题的方法。Schurig [54] 利用了当单元格的整数倍等于该方向上波长的整数倍时，周期性边界条件可直接应用这一事实。然而，这种方法仅适用于入射角和频率所张成的空间中的离散曲线上的点。因此，Schurig 还描述了一种在它们之间进行插值的方法。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_182_0.png)

**图 6.16** 各种方法在 $k - \omega$ 空间中一次可获得的波数和频率组合 [50]。

### 6.6 从近场到远场的变换

在计算散射体的散射场时，直接使用 FDTD 计算远场是不切实际的。因此，需要一种从近场计算远场的方法。一种方法是计算包围散射体的闭合面上的虚拟电电流和磁电流源，然后计算远场（表面积分法）[55]。另一方面，也提出了体积分法。该方法计算散射体中电场的能量耗散。仅使用散射体中的电场。当介质中存在吸收时，该方法也可适用。

Zhai 等人 [56] 比较了表面积分法和体积分法在所需计算机资源方面的优劣。他们表明，当散射体的折射率较高或尺寸参数（$= \pi nd/\lambda$；$n$ 和 $d$ 分别是散射体的折射率和尺寸，$\lambda$ 是真空中的波长）较大时，表面积分法具有优势。其原因是，折射率越高，粒子内部的波长越短；尺寸参数越大，粒子内部的场变化越剧烈，这需要更精细的网格。这里，我们介绍 Luebbers 等人 [57] 提出的表面积分法。

如果电电流源和磁电流源被限制在闭合空间 $V$ 内，则可以根据它们的分布 $\boldsymbol{J}(\boldsymbol{r})$ 和 $\boldsymbol{M}(\boldsymbol{r})$ 计算远场。这可以表示为

$$\boldsymbol{E}(\boldsymbol{r}) = i\omega\mu_0\mu\boldsymbol{A}(\boldsymbol{r}) - \frac{1}{i\omega\varepsilon_0\varepsilon}\nabla\nabla \cdot \boldsymbol{A}(\boldsymbol{r}) - \nabla \times \boldsymbol{F}(\boldsymbol{r}), \quad (6.283)$$

$$\boldsymbol{H}(\boldsymbol{r}) = i\omega\varepsilon_0\varepsilon\boldsymbol{F}(\boldsymbol{r}) - \frac{1}{i\omega\mu_0\mu}\nabla\nabla \cdot \boldsymbol{F}(\boldsymbol{r}) + \nabla \times \boldsymbol{A}(\boldsymbol{r}), \quad (6.284)$$

其中 $\boldsymbol{r}$ 是位置矢量，$\boldsymbol{A}$ 是磁矢量势，$\boldsymbol{F}$ 是电矢量势，分别由下式给出

$$\boldsymbol{A}(\boldsymbol{r}) = \int_V \boldsymbol{J}(\boldsymbol{r}') \frac{e^{ikR}}{4\pi R} d^3\boldsymbol{r}', \quad (6.285)$$

$$\boldsymbol{F}(\boldsymbol{r}) = \int_V \boldsymbol{M}(\boldsymbol{r}') \frac{e^{ikR}}{4\pi R} d^3\boldsymbol{r}', \quad (6.286)$$

其中 $R = |\boldsymbol{r} - \boldsymbol{r}'|$。使用这些方程可以计算远场，但需要对闭合空间内的所有电电流源和磁电流源进行计算，这需要大量的计算时间。因此，我们考虑将体积分替换为表面积分。

考虑一个包围电电流源和磁电流源的任意闭合面 $S$。然后，在该表面上考虑一个虚拟电电流源 $\boldsymbol{J}_s$ 和一个虚拟磁电流源 $\boldsymbol{M}_s$。这些电电流源和磁电流源可以根据闭合面上的电场 $\boldsymbol{E}(\boldsymbol{r}_s)$ 和磁场 $\boldsymbol{H}(\boldsymbol{r}_s)$ 计算得出，表示如下：

$$\boldsymbol{J}_s(\boldsymbol{r}_s) = \hat{\boldsymbol{n}} \times \boldsymbol{H}(\boldsymbol{r}_s), \quad (6.287)$$

$$\boldsymbol{M}_s(\boldsymbol{r}_s) = \boldsymbol{E}(\boldsymbol{r}_s) \times \hat{\boldsymbol{n}}, \quad (6.288)$$

其中 $\hat{\boldsymbol{n}}$ 是指向闭合面外部的单位法向量。利用格林定理，向闭合面外部的辐射可以用闭合面上的表面电电流和磁电流的辐射来表示。因此，方程 (6.285) 和 (6.286) 可以表示为

$$\boldsymbol{A}(\boldsymbol{r}) = \int_S \boldsymbol{J}_s(\boldsymbol{r}') \frac{e^{ikR}}{4\pi R} d^2\boldsymbol{r}', \quad (6.289)$$

$$\boldsymbol{F}(\boldsymbol{r}) = \int_S \boldsymbol{M}_s(\boldsymbol{r}') \frac{e^{ikR}}{4\pi R} d^2\boldsymbol{r}'. \quad (6.290)$$

## FDTD（时域有限差分）法

接下来，我们描述具体的计算方法。首先，我们在远场对 $e^{-jkR}/4\pi R$ 进行近似：

$$R = [r^2 + r'^2 - 2rr'(\hat{r} \cdot \hat{r}')]^{1/2}, \quad (6.291)$$

其中 $r = |\mathbf{r}|$，$r' = |\mathbf{r}'|$，$\hat{\mathbf{r}} = \mathbf{r}/r$，且 $\hat{\mathbf{r}}' = \mathbf{r}'/r'$。由于 $r \gg r'$，可以近似为 $R \simeq r$，但当考虑相位时，此近似并不充分。因此，应使用

$$R \simeq r - r'(\hat{\mathbf{r}} \cdot \hat{\mathbf{r}}') \quad (6.292)$$

在远场，如果使用这些近似，我们得到

$$\frac{e^{ikR}}{4\pi R} \simeq \frac{e^{ikr} e^{-ikr'(\hat{\mathbf{r}} \cdot \hat{\mathbf{r}}')}}{4\pi r}. \quad (6.293)$$

利用公式 (6.283)、(6.284)、(6.289)、(6.290) 和 (6.293)，远场近似为

$$E_r \simeq 0, \quad (6.294)$$
$$E_\theta \simeq ik \frac{e^{ikr}}{4\pi r} (L_\phi + ZN_\theta), \quad (6.295)$$
$$E_\phi \simeq -ik \frac{e^{ikr}}{4\pi r} (L_\theta - ZN_\phi), \quad (6.296)$$
$$H_r \simeq 0, \quad (6.297)$$
$$H_\theta \simeq -ik \frac{e^{ikr}}{4\pi r} \left(N_\phi - \frac{1}{Z} L_\theta\right) = -\frac{1}{Z} E_\phi, \quad (6.298)$$
$$H_\phi \simeq ik \frac{e^{ikr}}{4\pi r} \left(N_\theta + \frac{1}{Z} L_\phi\right) = \frac{1}{Z} E_\theta, \quad (6.299)$$

其中 $Z$ 是波阻抗，$N_\theta$、$N_\phi$、$L_\theta$ 和 $L_\phi$ 是以下向量的分量：

$$\mathbf{N}(\theta, \phi) = \int_S \mathbf{J}_s e^{-i\mathbf{k} \cdot \mathbf{r}'} d^2\mathbf{r}', \quad (6.300)$$
$$\mathbf{L}(\theta, \phi) = \int_S \mathbf{M}_s e^{-i\mathbf{k} \cdot \mathbf{r}'} d^2\mathbf{r}', \quad (6.301)$$

其中 $(\theta, \phi)$ 是 $\mathbf{r}$ 的方向，即观测角（$\theta$ 是极角，$\phi$ 是方位角），向量 $\mathbf{k}$ 是指向该方向的波矢量，

$$\mathbf{k} = k\hat{\mathbf{r}} = k(\sin \theta \cos \phi \hat{\mathbf{e}}_x + \sin \theta \sin \phi \hat{\mathbf{e}}_y + \cos \theta \hat{\mathbf{e}}_z), \quad (6.302)$$

其中 $\hat{\mathbf{r}}$、$\hat{\mathbf{e}}_x$、$\hat{\mathbf{e}}_y$ 和 $\hat{\mathbf{e}}_z$ 是单位向量。利用公式 (6.294) 和 (6.299)，坡印廷矢量仅剩下 $r$ 方向的分量，

$$S_r = E_\theta H_\phi^* - E_\phi H_\theta^* = \frac{k^2}{16\pi^2 r^2 Z} \left(|L_\phi + ZN_\theta|^2 + |L_\theta - ZN_\phi|^2\right). \quad (6.303)$$

## 从近场到远场的转换

接下来，我们将讨论如何获得面电电流和面磁电流。通常，取一个由一组 E 单元格组成的矩形实体作为闭合曲面 $S$。设 $(i_{s1}\Delta x, j_{s1}\Delta y, k_{s1}\Delta z)$ 和 $(i_{s2}\Delta x, j_{s2}\Delta y, k_{s2}\Delta z)$ 分别表示该矩形实体的对角坐标。磁流 $\boldsymbol{M}$ 与电场 $\boldsymbol{E}$ 之间的关系由下式给出

$$\boldsymbol{M} = \boldsymbol{E} \times \boldsymbol{n}. \qquad (6.304)$$

例如，考虑矩形 $S$ 的 $x = i_{s1}\Delta x$ 表面上的磁流，

$$\hat{e}_z M_z|_{i_{s1}, j+\frac{1}{2}, k}^n = -\hat{e}_y E_y|_{i_{s1}, j+\frac{1}{2}, k}^n \times \hat{e}_x = \hat{e}_z E_y|_{i_{s1}, j+\frac{1}{2}, k}^n. \qquad (6.305)$$

类似地，

$$\hat{e}_y M_y|_{i_{s1}, j, k+\frac{1}{2}}^n = -\hat{e}_y E_z|_{i_{s1}, j, k+\frac{1}{2}}^n. \qquad (6.306)$$

因此，

$$M_z|_{i_{s1}, j+\frac{1}{2}, k}^n = E_y|_{i_{s1}, j+\frac{1}{2}, k}^n, \qquad (6.307)$$
$$M_y|_{i_{s1}, j, k+\frac{1}{2}}^n = -E_z|_{i_{s1}, j, k+\frac{1}{2}}^n. \qquad (6.308)$$

类似地，在 $x = i_{s2}\Delta x$ 表面上，

$$M_z|_{i_{s2}, j+\frac{1}{2}, k}^n = -E_y|_{i_{s2}, j+\frac{1}{2}, k}^n, \qquad (6.309)$$
$$M_y|_{i_{s2}, j, k+\frac{1}{2}}^n = E_z|_{i_{s2}, j, k+\frac{1}{2}}^n. \qquad (6.310)$$

在 $y = j_{s1}\Delta y$ 表面上，

$$M_x|_{i, j_{s1}, k+\frac{1}{2}}^n = E_z|_{i, j_{s1}, k+\frac{1}{2}}^n, \qquad (6.311)$$
$$M_z|_{i+\frac{1}{2}, j_{s1}, k}^n = -E_x|_{i+\frac{1}{2}, j_{s1}, k}^n. \qquad (6.312)$$

在 $y = j_{s2}\Delta y$ 表面上，

$$M_x|_{i, j_{s2}, k+\frac{1}{2}}^n = -E_z|_{i, j_{s2}, k+\frac{1}{2}}^n, \qquad (6.313)$$
$$M_z|_{i+\frac{1}{2}, j_{s2}, k}^n = E_x|_{i+\frac{1}{2}, j_{s2}, k}^n. \qquad (6.314)$$

类似地，在 $z = k_{s1}\Delta z$ 表面上，

$$M_y|_{i+\frac{1}{2}, j, k_{s1}}^n = E_x|_{i+\frac{1}{2}, j, k_{s1}}^n, \qquad (6.315)$$
$$M_x|_{i, j+\frac{1}{2}, k_{s1}}^n = -E_y|_{i, j+\frac{1}{2}, k_{s1}}^n. \qquad (6.316)$$

例如，$z = k_{s2}\Delta z$ 表面上的 $L_x(\theta, \phi)$ 可以利用公式 (6.318) 表示如下：

$$L_x(\theta, \phi)|_{k_{s2}}^n \simeq \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i M_x|_{i, j+\frac{1}{2}, k_{s2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i, j+\frac{1}{2}, k_{s2}}) \Delta x \Delta y$$
$$= \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i E_y|_{i, j+\frac{1}{2}, k_{s2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i, j+\frac{1}{2}, k_{s2}}) \Delta x \Delta y, \quad (6.319)$$

其中

$$\nu_{i_{s1}, i_{s2}}^i = \begin{cases} \frac{1}{2} & \text{if } i = i_{s1} \text{ or } i = i_{s2} \\ 1 & \text{else} \end{cases}. \quad (6.320)$$

考虑矩形 $S$ 所有表面的贡献，我们得到

$$L_x(\theta, \phi)|^n \simeq - \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i E_y|_{i, j+\frac{1}{2}, k_{s1}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i, j+\frac{1}{2}, k_{s1}}) \Delta x \Delta y$$
$$+ \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i E_y|_{i, j+\frac{1}{2}, k_{s2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i, j+\frac{1}{2}, k_{s2}}) \Delta x \Delta y$$
$$+ \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i E_z|_{i, j_{s1}, k+\frac{1}{2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i, j_{s1}, k+\frac{1}{2}}) \Delta z \Delta x$$
$$- \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i E_z|_{i, j_{s2}, k+\frac{1}{2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i, j_{s2}, k+\frac{1}{2}}) \Delta z \Delta x. \quad (6.321)$$

垂直于 $x$ 轴的表面没有贡献。类似地，我们得到

$$L_y(\theta, \phi)|^n \simeq - \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1}, j_{s2}}^j E_z|_{i_{s1}, j, k+\frac{1}{2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i_{s1}, j, k+\frac{1}{2}}) \Delta y \Delta z$$
$$+ \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1}, j_{s2}}^j E_z|_{i_{s2}, j, k+\frac{1}{2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i_{s2}, j, k+\frac{1}{2}}) \Delta y \Delta z$$
$$+ \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1}, j_{s2}}^j E_x|_{i+\frac{1}{2}, j, k_{s1}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2}, j, k_{s1}}) \Delta x \Delta y$$
$$- \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1}, j_{s2}}^j E_x|_{i+\frac{1}{2}, j, k_{s2}}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2}, j, k_{s2}}) \Delta x \Delta y, \quad (6.322)$$

$$L_z(\theta, \phi)|^n \simeq - \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1}, k_{s2}}^k E_x|_{i+\frac{1}{2}, j_{s1}, k}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2}, j_{s1}, k}) \Delta z \Delta x$$
$$+ \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1}, k_{s2}}^k E_x|_{i+\frac{1}{2}, j_{s2}, k}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2}, j_{s2}, k}) \Delta z \Delta x$$
$$+ \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1}, k_{s2}}^k E_y|_{i_{s1}, j+\frac{1}{2}, k}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i_{s1}, j+\frac{1}{2}, k}) \Delta y \Delta z$$
$$- \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1}, k_{s2}}^k E_y|_{i_{s2}, j+\frac{1}{2}, k}^n \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i_{s2}, j+\frac{1}{2}, k}) \Delta y \Delta z. \quad (6.323)$$

磁场的切向分量对于获得面电电流是必要的，但由于它们定义在由 E 单元格组成的闭合曲面之外 1/2 个单元格处，因此需要一些技巧。只需取跨越闭合曲面仅相隔 $\pm 1/2$ 个单元格的两个值的平均值即可。由于磁场的定义时间也与电场相差 $\Delta t/2$，因此也需要对时间取平均值。即，在表面 $z = k_{s2}\Delta z$ 上，

$$J_y|_{i, j+\frac{1}{2}, k_{s2}}^n = \frac{1}{4} \left( H_x|_{i, j+\frac{1}{2}, k_{s2}-\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s2}+\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s2}-\frac{1}{2}}^{n-\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s2}+\frac{1}{2}}^{n-\frac{1}{2}} \right), \quad (6.324)$$
$$J_x|_{i+\frac{1}{2}, j, k_{s2}}^n = -\frac{1}{4} \left( H_y|_{i+\frac{1}{2}, j, k_{s2}-\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2}, j, k_{s2}+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2}, j, k_{s2}-\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2}, j, k_{s2}+\frac{1}{2}}^{n-\frac{1}{2}} \right). \quad (6.325)$$

类似地，在 $x = i_{s2}\Delta x$ 表面上，

$$J_z|_{i_{s2}, j, k+\frac{1}{2}}^n = \frac{1}{4} \left( H_y|_{i_{s2}-\frac{1}{2}, j, k+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i_{s2}+\frac{1}{2}, j, k+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i_{s2}-\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i_{s2}+\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} \right), \quad (6.326)$$
$$J_y|_{i_{s2}, j+\frac{1}{2}, k}^n = -\frac{1}{4} \left( H_z|_{i_{s2}-\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} + H_z|_{i_{s2}+\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} + H_z|_{i_{s2}-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} + H_z|_{i_{s2}+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} \right). \quad (6.327)$$

在 $y = j_{s2}\Delta y$ 表面上，

$$J_x|_{i+\frac{1}{2}, j, k_{s2}}^n = \frac{1}{4} \left( H_z|_{i+\frac{1}{2}, j_{s2}-\frac{1}{2}, k}^{n+\frac{1}{2}} + H_z|_{i+\frac{1}{2}, j_{s2}+\frac{1}{2}, k}^{n+\frac{1}{2}} + H_z|_{i+\frac{1}{2}, j_{s2}-\frac{1}{2}, k}^{n-\frac{1}{2}} + H_z|_{i+\frac{1}{2}, j_{s2}+\frac{1}{2}, k}^{n-\frac{1}{2}} \right). \quad (6.328)$$

$$J_z|_{i,j_{s2},k+\frac{1}{2}}^n = -\frac{1}{4} \left( H_x|_{i,j_{s2}-\frac{1}{2},k+\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i,j_{s2}+\frac{1}{2},k+\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i,j_{s2}-\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} + H_x|_{i,j_{s2}+\frac{1}{2},k+\frac{1}{2}}^{n-\frac{1}{2}} \right).$$

已知采用几何平均值代替算术平均值可以提高精度[58]。

$z = k_{s2}\Delta z$ 表面上 $N_x(\theta, \phi)$ 的贡献可以利用公式 (6.325) 表示为

$$N_x(\theta, \phi)|_{k_{s2}}^n \simeq \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1},j_{s2}}^j J_x|_{i+\frac{1}{2},j,k_{s2}}^n \exp(j\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2},j,k_{s2}}) \Delta x \Delta y$$
$$= \frac{1}{4} \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1},j_{s2}}^j \left( H_y|_{i+\frac{1}{2},j,k_{s2}-\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s2}+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s2}-\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s2}+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(j\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2},j,k_{s2}}) \Delta x \Delta y.$$

考虑所有表面的贡献，我们得到

$$N_x(\theta, \phi)|^n \simeq$$
$$+ \frac{1}{4} \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1},j_{s2}}^j \left( H_y|_{i+\frac{1}{2},j,k_{s1}-\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s1}+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s1}-\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s1}+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2},j,k_{s1}}) \Delta x \Delta y$$
$$- \frac{1}{4} \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1},j_{s2}}^j \left( H_y|_{i+\frac{1}{2},j,k_{s2}-\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s2}+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s2}-\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k_{s2}+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2},j,k_{s2}}) \Delta x \Delta y$$
$$- \frac{1}{4} \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1},k_{s2}}^k \left( H_z|_{i+\frac{1}{2},j_{s1}-\frac{1}{2},k}^{n+\frac{1}{2}} + H_z|_{i+\frac{1}{2},j_{s1}+\frac{1}{2},k}^{n+\frac{1}{2}} + H_z|_{i+\frac{1}{2},j_{s1}-\frac{1}{2},k}^{n-\frac{1}{2}} + H_z|_{i+\frac{1}{2},j_{s1}+\frac{1}{2},k}^{n-\frac{1}{2}} \right) \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2},j_{s1},k}) \Delta z \Delta x$$
$$+ \frac{1}{4} \sum_{i=i_{s1}}^{i_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1},k_{s2}}^k \left( H_z|_{i+\frac{1}{2},j_{s2}-\frac{1}{2},k}^{n+\frac{1}{2}} + H_z|_{i+\frac{1}{2},j_{s2}+\frac{1}{2},k}^{n+\frac{1}{2}} + H_z|_{i+\frac{1}{2},j_{s2}-\frac{1}{2},k}^{n-\frac{1}{2}} + H_z|_{i+\frac{1}{2},j_{s2}+\frac{1}{2},k}^{n-\frac{1}{2}} \right) \exp(-i\mathbf{k} \cdot \mathbf{r}'_{i+\frac{1}{2},j_{s2},k}) \Delta z \Delta x,$$

从近场到远场的变换

177

$N_y(\theta, \phi)|^n \simeq$
$+ \frac{1}{4} \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1}, k_{s2}}^k \left( H_z|_{i_{s1}-\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} + H_z|_{i_{s1}+\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} \right.$
$\left. +H_z|_{i_{s1}-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} + H_z|_{i_{s1}+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i_{s1}, j+\frac{1}{2}, k}) \Delta y \Delta z$
$- \frac{1}{4} \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{k=k_{s1}}^{k_{s2}} \nu_{k_{s1}, k_{s2}}^k \left( H_z|_{i_{s2}-\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} + H_z|_{i_{s2}+\frac{1}{2}, j+\frac{1}{2}, k}^{n+\frac{1}{2}} \right.$
$\left. +H_z|_{i_{s2}-\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} + H_z|_{i_{s2}+\frac{1}{2}, j+\frac{1}{2}, k}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i_{s2}, j+\frac{1}{2}, k}) \Delta y \Delta z$
$- \frac{1}{4} \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i \left( H_x|_{i, j+\frac{1}{2}, k_{s1}-\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s1}+\frac{1}{2}}^{n+\frac{1}{2}} \right.$
$\left. +H_x|_{i, j+\frac{1}{2}, k_{s1}-\frac{1}{2}}^{n-\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s1}+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i, j+\frac{1}{2}, k_{s1}}) \Delta x \Delta y$
$+ \frac{1}{4} \sum_{j=j_{s1}}^{j_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i \left( H_x|_{i, j+\frac{1}{2}, k_{s2}-\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s2}+\frac{1}{2}}^{n+\frac{1}{2}} \right.$
$\left. +H_x|_{i, j+\frac{1}{2}, k_{s2}-\frac{1}{2}}^{n-\frac{1}{2}} + H_x|_{i, j+\frac{1}{2}, k_{s2}+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i, j+\frac{1}{2}, k_{s2}}) \Delta x \Delta y, \quad (6.332)$

$N_z(\theta, \phi)|^n \simeq$
$+ \frac{1}{4} \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i \left( H_x|_{i, j_{s1}-\frac{1}{2}, k+\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i, j_{s1}+\frac{1}{2}, k+\frac{1}{2}}^{n+\frac{1}{2}} \right.$
$\left. +H_x|_{i, j_{s1}-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} + H_x|_{i, j_{s1}+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i, j_{s1}, k+\frac{1}{2}}) \Delta z \Delta x$
$- \frac{1}{4} \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{i=i_{s1}}^{i_{s2}} \nu_{i_{s1}, i_{s2}}^i \left( H_x|_{i, j_{s2}-\frac{1}{2}, k+\frac{1}{2}}^{n+\frac{1}{2}} + H_x|_{i, j_{s2}+\frac{1}{2}, k+\frac{1}{2}}^{n+\frac{1}{2}} \right.$
$\left. +H_x|_{i, j_{s2}-\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} + H_x|_{i, j_{s2}+\frac{1}{2}, k+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i, j_{s2}, k+\frac{1}{2}}) \Delta z \Delta x$
$- \frac{1}{4} \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1}, j_{s2}}^j \left( H_y|_{i_{s1}-\frac{1}{2}, j, k+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i_{s1}+\frac{1}{2}, j, k+\frac{1}{2}}^{n+\frac{1}{2}} \right.$
$\left. +H_y|_{i_{s1}-\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i_{s1}+\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i_{s1}, j, k+\frac{1}{2}}) \Delta y \Delta z$
$+ \frac{1}{4} \sum_{k=k_{s1}}^{k_{s2}-1} \sum_{j=j_{s1}}^{j_{s2}} \nu_{j_{s1}, j_{s2}}^j \left( H_y|_{i_{s2}-\frac{1}{2}, j, k+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i_{s2}+\frac{1}{2}, j, k+\frac{1}{2}}^{n+\frac{1}{2}} \right.$
$\left. +H_y|_{i_{s2}-\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i_{s2}+\frac{1}{2}, j, k+\frac{1}{2}}^{n-\frac{1}{2}} \right) \exp(-i\boldsymbol{k} \cdot \boldsymbol{r}'_{i_{s2}, j, k+\frac{1}{2}}) \Delta y \Delta z. \quad (6.333)$

如果将上面得到的 $\boldsymbol{L}(\theta, \phi)$ 和 $\boldsymbol{N}(\theta, \phi)$ 用极坐标系表示，我们得到

$L_{\theta}(\theta, \phi) = L_x \cos \theta \cos \phi + L_y \cos \theta \sin \phi - L_z \sin \theta$ (6.334)

$L_{\phi}(\theta, \phi) = -L_x \sin \phi + L_y \cos \phi,$ (6.335)

$N_{\theta}(\theta, \phi) = N_x \cos \theta \cos \phi + N_y \cos \theta \sin \phi - N_z \sin \theta$ (6.336)

$N_{\phi}(\theta, \phi) = -N_x \sin \phi + N_y \cos \phi.$ (6.337)

将公式 (6.334)–(6.337) 代入公式 (6.294)–(6.299)，即可得到远场中的电磁场。

### 6.7 后处理

#### 6.7.1 散射、吸收、消光截面

散射体的散射截面可以通过计算离开完全包围散射体的闭合表面的散射波功率之和来求得。令 $\boldsymbol{E}_{\mathrm{sca}}$ 和 $\boldsymbol{H}_{\mathrm{sca}}$ 分别为散射电场和磁场，散射体的坡印廷矢量 $\boldsymbol{S}_{\mathrm{sca}}$ 由下式给出

$\boldsymbol{S}_{\mathrm{sca}} = \frac{1}{2} \mathrm{Re} \left( \tilde{\boldsymbol{E}}_{\mathrm{sca}} \times \tilde{\boldsymbol{H}}_{\mathrm{sca}}^{*} \right),$ (6.338)

其中 $*$ 表示复共轭。此方程中使用的电场和磁场是频域中的量。在 FDTD 方法中，电场和磁场通常用实数表示。频域中的值是通过对短脉冲波源的响应进行傅里叶变换得到的，如前所述。因此，频域中的电磁场通常是带有相位项的复数。

总散射功率 $W_{\mathrm{sca}}$ 由下式给出

$W_{\mathrm{sca}} = \int_{S} \boldsymbol{S}_{\mathrm{sca}} \cdot \hat{\boldsymbol{n}} dS.$ (6.339)

在 FDTD 方法中，通常将此闭合表面取为长方体。此外，通过使用 TF/SF 方法并将此长方体的所有面设置在散射场区域，可以很容易地仅计算散射波的功率。

假设该长方体由 E 单元的集合构成，则计算通过 E 单元一个面的能量流。该面上的坡印廷矢量由 E 单元面中心的值表示。作为一个例子，考虑一个垂直于 $z$ 轴的 E 单元面。为了计算该面中心的坡印廷矢量，我们需要以下值$E_x$ 与 $H_y$ 以及 $E_y$ 与 $H_x$ 在频域中的分量。然而，由于该位置仅定义了 $H_z$，因此需要一些技巧来处理其他场分量。此外，$E$ 和 $H$ 的定义时间相差 $\Delta t/2$，这也必须加以考虑。在获取频谱时，需要存储电场和磁场的时间序列数据，并且在每个时间演化序列中修正这些位置和时间是很方便的。这里，时间需要与 $E$ 定义的时间对齐。即，在垂直于 $z$ 轴的 $E$ 单元格面的中心：

$$E_x|_{i+\frac{1}{2},j+\frac{1}{2},k}^n = \frac{1}{2} \left( E_x|_{i+\frac{1}{2},j,k}^n + E_x|_{i+\frac{1}{2},j+1,k}^n \right), \tag{6.340}$$

$$H_y|_{i+\frac{1}{2},j+\frac{1}{2},k}^n = \frac{1}{8} \left( H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j+1,k-\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j+1,k+\frac{1}{2}}^{n-\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k-\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j+1,k-\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j,k+\frac{1}{2}}^{n+\frac{1}{2}} + H_y|_{i+\frac{1}{2},j+1,k+\frac{1}{2}}^{n+\frac{1}{2}} \right). \tag{6.341}$$

$E_y$ 和 $H_x$ 可以用同样的方法计算。流出该面沿 $+z$ 方向的功率 $W_z$ 由下式给出：

$$W_z|_{i+\frac{1}{2},j+\frac{1}{2},k}^n = \Delta x \Delta y \left( \tilde{E}_x|_{i+\frac{1}{2},j+\frac{1}{2},k} \tilde{H}_y^*|_{i+\frac{1}{2},j+\frac{1}{2},k} - \tilde{E}_y|_{i+\frac{1}{2},j+\frac{1}{2},k} \tilde{H}_x^*|_{i+\frac{1}{2},j+\frac{1}{2},k} \right). \tag{6.342}$$

对长方体的六个面进行类似的计算，并将它们求和，即可得到散射光的总功率。散射截面通过将此总散射功率除以入射光强度（单位面积的入射功率）得到。

接下来，我们将讨论如何获得吸收截面和消光截面。散射体周围介质中的坡印廷矢量 $\boldsymbol{S}$ 由三项之和给出 [8]，

$$\boldsymbol{S} = \frac{1}{2} \mathrm{Re}(\tilde{\boldsymbol{E}}_{\mathrm{tot}} \times \tilde{\boldsymbol{H}}_{\mathrm{tot}}^*) = \boldsymbol{S}_{\mathrm{inc}} + \boldsymbol{S}_{\mathrm{sca}} + \boldsymbol{S}_{\mathrm{ext}}, \tag{6.343}$$

其中 $\boldsymbol{S}_{\mathrm{inc}}$ 是入射场的坡印廷矢量，$\boldsymbol{S}_{\mathrm{sca}}$ 和 $\boldsymbol{S}_{\mathrm{ext}}$ 分别是流出和流入散射体的坡印廷矢量。$\boldsymbol{S}_{\mathrm{sca}}$ 和 $\boldsymbol{S}_{\mathrm{ext}}$ 分别表示为

$$\boldsymbol{S}_{\mathrm{inc}} = \frac{1}{2} \mathrm{Re}(\tilde{\boldsymbol{E}}_{\mathrm{inc}} \times \tilde{\boldsymbol{H}}_{\mathrm{inc}}^*), \tag{6.344}$$

$$\boldsymbol{S}_{\mathrm{sca}} = \frac{1}{2} \mathrm{Re}(\tilde{\boldsymbol{E}}_{\mathrm{sca}} \times \tilde{\boldsymbol{H}}_{\mathrm{sca}}^*). \tag{6.345}$$

由于在介质中 $\tilde{\boldsymbol{E}}_{\text{tot}} = \tilde{\boldsymbol{E}}_{\text{inc}} + \tilde{\boldsymbol{E}}_{\text{sca}}$，从式 (6.343) 可得

$$\boldsymbol{S} = \frac{1}{2} \text{Re}[(\tilde{\boldsymbol{E}}_{\text{inc}} + \tilde{\boldsymbol{E}}_{\text{sca}}) \times (\tilde{\boldsymbol{H}}_{\text{inc}}^* + \tilde{\boldsymbol{H}}_{\text{sca}}^*)]$$
$$= \frac{1}{2} \text{Re}(\tilde{\boldsymbol{E}}_{\text{inc}} \times \tilde{\boldsymbol{H}}_{\text{inc}}^* + \tilde{\boldsymbol{E}}_{\text{sca}} \times \tilde{\boldsymbol{H}}_{\text{sca}}^* + \tilde{\boldsymbol{E}}_{\text{inc}} \times \tilde{\boldsymbol{H}}_{\text{sca}}^* + \tilde{\boldsymbol{E}}_{\text{sca}} \times \tilde{\boldsymbol{H}}_{\text{inc}}^*).$$
$$(6.346)$$

将式 (6.344) 和 (6.345) 代入式 (6.346)，我们得到

$$\boldsymbol{S} = \boldsymbol{S}_{\text{inc}} + \boldsymbol{S}_{\text{sca}} + \frac{1}{2} \text{Re}(\tilde{\boldsymbol{E}}_{\text{inc}} \times \tilde{\boldsymbol{H}}_{\text{sca}}^* + \tilde{\boldsymbol{E}}_{\text{sca}} \times \tilde{\boldsymbol{H}}_{\text{inc}}^*).$$
$$(6.347)$$

将此方程与式 (6.343) 比较，

$$\boldsymbol{S}_{\text{ext}} = \frac{1}{2} \text{Re}(\tilde{\boldsymbol{E}}_{\text{inc}} \times \tilde{\boldsymbol{H}}_{\text{sca}}^* + \tilde{\boldsymbol{E}}_{\text{sca}} \times \tilde{\boldsymbol{H}}_{\text{inc}}^*)$$
$$(6.348)$$

由此得到。散射体引起的消光功率 $W_{\text{ext}}$ 由下式给出

$$W_{\text{ext}} = - \int_S \boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}} dS.$$

如上所述，取一个封闭曲面为长方体的表面，并使用该表面上的入射场和散射场。在长方体的 $-x$ 侧表面，我们得到

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-x} = \frac{1}{2} \left( \tilde{E}_{iy}' \tilde{H}_{sz}' + \tilde{E}_{iy}'' \tilde{H}_{sz}'' - \tilde{E}_{iz}' \tilde{H}_{sy}' - \tilde{E}_{iz}'' \tilde{H}_{sy}'' \right.$$
$$\left. + \tilde{E}_{sy}' \tilde{H}_{iz}' + \tilde{E}_{sy}'' \tilde{H}_{iz}'' - \tilde{E}_{sz}' \tilde{H}_{iy}' - \tilde{E}_{sz}'' \tilde{H}_{iy}'' \right),$$
$$(6.350)$$

其中 $'$ 表示实部，$''$ 表示虚部。在 $-y$ 侧表面，

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-y} = \frac{1}{2} \left( -\tilde{E}_{ix}' \tilde{H}_{sz}' - \tilde{E}_{ix}'' \tilde{H}_{sz}'' + \tilde{E}_{iz}' \tilde{H}_{sx}' + \tilde{E}_{iz}'' \tilde{H}_{sx}'' \right.$$
$$\left. - \tilde{E}_{sx}' \tilde{H}_{iz}' - \tilde{E}_{sx}'' \tilde{H}_{iz}'' + \tilde{E}_{sz}' \tilde{H}_{ix}' + \tilde{E}_{sz}'' \tilde{H}_{ix}'' \right).$$
$$(6.351)$$

在 $-z$ 侧表面，

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-z} = \frac{1}{2} \left( \tilde{E}_{ix}' \tilde{H}_{sy}' + \tilde{E}_{ix}'' \tilde{H}_{sy}'' - \tilde{E}_{iy}' \tilde{H}_{sx}' - \tilde{E}_{iy}'' \tilde{H}_{sx}'' \right.$$
$$\left. + \tilde{E}_{sx}' \tilde{H}_{iy}' + \tilde{E}_{sx}'' \tilde{H}_{iy}'' - \tilde{E}_{sy}' \tilde{H}_{ix}' - \tilde{E}_{sy}'' \tilde{H}_{ix}'' \right).$$
$$(6.352)$$

在 $+$ 侧表面，各项的符号全部反转。对长方体的所有表面进行这些计算，并将总和除以入射光强度，即可得到消光截面。

例如，如果入射场是沿 $z$ 方向传播的 $x$ 偏振波，在 $-x$ 侧表面 $\tilde{E}_{iy} = \tilde{E}_{iz} = \tilde{H}_{ix} = \tilde{H}_{iz} = 0$，式 (6.350) 变为

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-x} = -\frac{1}{2} (\tilde{E}_{sz}' \tilde{H}_{iy}' + \tilde{E}_{sz}'' \tilde{H}_{iy}'').$$
$$(6.353)$$

在 $-y$ 侧表面，式 (6.351) 变为

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-y} = -\frac{1}{2}(\tilde{E}_{ix}' \tilde{H}_{sz}' + \tilde{E}_{ix}'' \tilde{H}_{sz}'').$$
$$(6.354)$$

在 $-z$ 侧表面，式 (6.352) 变为

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-z} = \frac{1}{2}(\tilde{E}_{ix}' \tilde{H}_{sy}' + \tilde{E}_{ix}'' \tilde{H}_{sy}'' + \tilde{E}_{sx}' \tilde{H}_{iy}' + \tilde{E}_{sx}'' \tilde{H}_{iy}'').$$
$$(6.355)$$

此外，如果入射场是沿 $z$ 方向传播的 $y$ 偏振波，在 $-x$ 侧表面 $\tilde{E}_{ix} = \tilde{E}_{iz} = \tilde{H}_{iy} = \tilde{H}_{iz} = 0$，式 (6.350)–(6.352) 变为

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-x} = \frac{1}{2}(\tilde{E}_{iy}' \tilde{H}_{sz}' + \tilde{E}_{iy}'' \tilde{H}_{sz}''),$$
$$(6.356)$$

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-y} = \frac{1}{2}(\tilde{E}_{sz}' \tilde{H}_{ix}' + \tilde{E}_{sz}'' \tilde{H}_{ix}''),$$
$$(6.357)$$

$$(\boldsymbol{S}_{\text{ext}} \cdot \hat{\boldsymbol{n}})_{-z} = -\frac{1}{2}(\tilde{E}_{iy}' \tilde{H}_{sx}' - \tilde{E}_{iy}'' \tilde{H}_{sx}'' + \tilde{E}_{sy}' \tilde{H}_{ix}' - \tilde{E}_{sy}'' \tilde{H}_{ix}'').$$
$$(6.358)$$

吸收截面 $C_{\text{abs}}$ 可以根据以下定义计算：

$$C_{\text{abs}} = C_{\text{ext}} - C_{\text{sca}}.$$
$$(6.359)$$

#### 6.7.2 吸收分布

每个单元格吸收的功率 $\Delta P$ 可以根据坡印廷定理计算，

$$\Delta P = \frac{1}{2} \sigma |\boldsymbol{E}|^2 \Delta x \Delta y \Delta z.$$
$$(6.360)$$

在光学领域，通常使用复介电常数代替电导率 $\sigma$。复相对介电常数 $\varepsilon^*$ 与 $\sigma$ 之间的关系由下式给出

$$\varepsilon^* = \varepsilon + \frac{i\sigma}{\varepsilon_0 \omega}.$$
$$(6.361)$$

因此，在 Drude 色散的情况下，电导率为

$$\sigma = \frac{\varepsilon_0 \omega_p^2 \Gamma}{\omega^2 + \Gamma^2}.$$
$$(6.362)$$

同样，在 Lorenz 色散的情况下，

$$\sigma = \frac{2\varepsilon_0 \Delta \varepsilon_p \omega_p^2 \omega^2 \Gamma}{(\omega_p^2 - \omega^2)^2 + 4\omega^2 \Gamma^2}.$$
$$(6.363)$$

#### 6.7.3 电荷密度分布

电荷密度 $\rho(\mathbf{r})$ 由高斯定律得到，

$$\nabla \cdot \mathbf{D}(\mathbf{r}) = \rho(\mathbf{r}). \tag{6.364}$$

很容易获得E单元格顶点（H单元格中心）的值，如下所示：

$$\rho|_{i,j,k} = \frac{\varepsilon_x|_{i+\frac{1}{2},j,k} E_x|_{i+\frac{1}{2},j,k} - \varepsilon_x|_{i-\frac{1}{2},j,k} E_x|_{i-\frac{1}{2},j,k}}{\Delta x} + \frac{\varepsilon_y|_{i,j+\frac{1}{2},k} E_y|_{i,j+\frac{1}{2},k} - \varepsilon_y|_{i,j-\frac{1}{2},k} E_y|_{i,j-\frac{1}{2},k}}{\Delta y} + \frac{\varepsilon_z|_{i,j,k+\frac{1}{2}} E_z|_{i,j,k+\frac{1}{2}} - \varepsilon_z|_{i,j,k-\frac{1}{2}} E_z|_{i,j,k-\frac{1}{2}}}{\Delta z}. \tag{6.365}$$

#### 6.7.4 阻尼谐振的振幅与相位

当使用连续波光源时，我们常常不仅需要获得某一时刻的电场，还需要获得包含相位的电场振幅。此外，例如，当需要获得由偶极子激发引起的局域表面等离子体共振的模式图时，需要获得阻尼谐振的振幅。在这种情况下，未知量包括阻尼常数（时间常数的倒数）$\Gamma$、振幅 $a$、相位 $\phi$ 以及无法完全去除的偏置分量 $b$。此外，如果恒定的采样间隔 $\Delta T$ 也是另一个未知量，那么总共有五个未知量。因此，为了获得这五个未知量，我们需要在恒定间隔 $\Delta T$ 下至少采样五次电磁场值。五次采样得到的电场为

$$E_1 = E[t_0 - (3/2)\Delta T] = b + a \exp[(3/2)\Gamma\Delta T] \cos\{\omega[t_0 - (3/2)\Delta T] + \phi'\}, \tag{6.366}$$

$$E_2 = E[t_0 - (1/2)\Delta T] = b + a \exp[(1/2)\Gamma\Delta T] \cos\{\omega[t_0 - (1/2)\Delta T] + \phi'\}, \tag{6.367}$$

$$E_3 = E[t_0 + (1/2)\Delta T] = b + a \exp[-(1/2)\Gamma\Delta T] \cos\{\omega[t_0 + (1/2)\Delta T] + \phi'\}, \tag{6.368}$$

$$E_4 = E[t_0 + (3/2)\Delta T] = b + a \exp[-(3/2)\Gamma\Delta T] \cos\{\omega[t_0 + (3/2)\Delta T] + \phi'\}, \tag{6.369}$$

$$E_5 = E[t_0 + (5/2)\Delta T] = b + a \exp[-(5/2)\Gamma \Delta T] \cos\{\omega[t_0 + (5/2)\Delta T] + \phi'\}. \tag{6.370}$$

偏置分量 $b$ 由上述五个方程得到为

$$b = \frac{E_3^2 - 2E_2E_3E_4 + E_1E_4^2 + E_2^2E_5 - E_1E_3E_5}{E_2^2 - E_1E_3 - 2E_2E_3 + 3E_3^2 + 2E_1E_4 - 2E_2E_4 - 2E_3E_4 + E_4^2 - E_1E_5 + 2E_2E_5 - E_3E_5}. \tag{6.371}$$

从方程 (6.366)-(6.370) 中减去这个偏置分量，我们得到

$$E_1' = a \exp[(3/2)\gamma] \cos(\phi - 3\Phi), \tag{6.372}$$

$$E_2' = a \exp[(1/2)\gamma] \cos(\phi - \Phi), \tag{6.373}$$

$$E_3' = a \exp[-(1/2)\gamma] \cos(\phi + \Phi), \tag{6.374}$$

$$E_4' = a \exp[-(3/2)\gamma] \cos(\phi + 3\Phi), \tag{6.375}$$

其中 $\gamma = \Gamma \Delta T$, $\phi = \omega t_0 + \phi'$, 且 $\Phi = (1/2)\omega \Delta T$。通过取这些方程的乘积或平方，

$$E_1' E_3' = \frac{1}{2} a^2 \exp(\gamma) [\cos(2\phi - 2\Phi) + \cos 2\Phi], \tag{6.376}$$

$$E_2'^2 = \frac{1}{2} a^2 \exp(\gamma) [\cos(2\phi - 2\Phi) + 1], \tag{6.377}$$

$$E_2' E_4' = \frac{1}{2} a^2 \exp(-\gamma) [\cos(2\phi + 2\Phi) + \cos 2\Phi], \tag{6.378}$$

$$E_3'^2 = \frac{1}{2} a^2 \exp(-\gamma) [\cos(2\phi + 2\Phi) + 1], \tag{6.379}$$

被得到。使用方程 (6.376) 和 (6.377)，

$$E_2'^2 - E_1' E_3' = \frac{1}{2} a^2 \exp(\gamma) [1 - \cos 2\Phi], \tag{6.380}$$

$$E_3'^2 - E_2' E_4' = \frac{1}{2} a^2 \exp(-\gamma) [1 - \cos 2\Phi], \tag{6.381}$$

被得到。将方程 (6.380) 除以方程 (6.381) 并取平方根，我们得到

$$\exp(-\gamma) = \sqrt{\frac{E_3'^2 - E_2' E_4'}{E_2'^2 - E_1' E_3'}}. \tag{6.382}$$

接下来，我们使用除以上述阻尼项后的电场，得到

$$E_1'' = a \cos(\phi - 3\Phi), \tag{6.383}$$

$$E_2'' = a \cos(\phi - \Phi), \tag{6.384}$$

$$E_3'' = a \cos(\phi + \Phi), \tag{6.385}$$

$$E_4'' = a \cos(\phi + 3\Phi). \tag{6.386}$$

将方程 (6.383) 和 (6.386) 以及方程 (6.384) 和 (6.385) 分别相加和相减，我们得到

$$E_1'' + E_4'' = 2a \cos \phi \cos 3\Phi, \tag{6.387}$$

$$E_1'' - E_4'' = 2a \sin \phi \sin 3\Phi, \tag{6.388}$$

$$E_2'' + E_3'' = a \cos \phi \cos \Phi, \tag{6.389}$$

$$E_2'' - E_3'' = a \sin \phi \sin \Phi. \tag{6.390}$$

由方程 (6.387) 到 (6.390)，我们得到

$$\frac{E_1'' + E_4''}{E_2'' + E_3''} = \frac{\cos 3\Phi}{\cos \Phi} = 4 \cos^2 \Phi - 3, \tag{6.391}$$

$$\frac{E_1'' - E_4''}{E_2'' - E_3''} = \frac{\sin 3\Phi}{\sin \Phi} = -4 \sin^2 \Phi + 3. \tag{6.392}$$

由这些方程，我们得到

$$\cos^2 \Phi = \frac{1}{4} \left( 3 + \frac{E_1'' + E_4''}{E_2'' + E_3''} \right), \tag{6.393}$$

$$\sin^2 \Phi = \frac{1}{4} \left( 3 - \frac{E_1'' - E_4''}{E_2'' - E_3''} \right). \tag{6.394}$$

另一方面，如果我们对方程 (6.389) 到 (6.390) 的两边平方，

$$(E_2'' + E_3'')^2 = a^2 \cos^2 \phi \cos^2 \Phi, \tag{6.395}$$

$$(E_2'' - E_3'')^2 = a^2 \sin^2 \phi \sin^2 \Phi, \tag{6.396}$$

被得到。由方程 (6.393) 和 (6.395) 以及方程 (6.394) 和 (6.396)，

$$\frac{(E_2'' + E_3'')^2}{\left( 3 + \frac{E_1'' + E_4''}{E_2'' + E_3''} \right)} = a^2 \cos^2 \phi, \tag{6.397}$$

$$\frac{(E_2'' - E_3'')^2}{\left( 3 - \frac{E_1'' - E_4''}{E_2'' - E_3''} \right)} = a^2 \sin^2 \phi, \tag{6.398}$$

被得到。将方程 (6.397) 和 (6.398) 的两边分别相加，我们得到振幅

$$a^2 = \frac{(E_2'' + E_3'')^3}{(E_1'' + E_4'') + 3(E_2'' + E_3'')} - \frac{(E_2'' - E_3'')^3}{(E_1'' - E_4'') - 3(E_2'' - E_3'')}. \tag{6.399}$$

接下来，我们计算相位。由方程 (6.389) 和 (6.390)，

$$\tan \phi = \frac{\cos \Phi \ E_2'' - E_3''}{\sin \Phi \ E_2'' + E_3''} \quad (6.400)$$

被得到。使用这个方程以及方程 (6.393) 和 (6.394)，我们得到相位 $\phi$。考虑方程 (6.400) 分母和分子的符号，$\phi$ 在范围 $(-\pi, \pi]$ 内被唯一确定。此外，如果我们取 $\Phi \sim \pi/4$，即 $\Delta T \sim \pi/2\omega$，$\cos \Phi$ 和 $\sin \Phi$ 的符号均为正。

在实际计算中，由于舍入误差，当振幅较小时，方程 (6.393) 和 (6.394) 的右边可能变为负数。在这种情况下，$\cos \Phi$ 和 $\sin \Phi$ 会变成虚数。为避免这种情况，在实际计算中，例如，当计算 $\cos \Phi$ 时，最好使用

$$\cos \Phi = \frac{1}{2} \sqrt{3 + \left| \frac{E_1'' + E_4''}{E_2'' + E_3''} \right|}. \quad (6.401)$$

一旦获得了电场和磁场的振幅和相位，就可以获得稳态下任意时刻的电场和磁场分布。问题在于应该显示哪个时间（相位）的场。如果我们想显示增强的场，例如局域表面等离子体共振，最好使用振幅最大值位置处的场相位作为参考。如果这个相位是 $\phi_0$，例如，要显示的电场 $E_x$ 的振幅为

$$E_x(x, y, z) = |E_x(x, y, z)| \sin [\phi_{E_x}(x, y, z) - \phi_0 + \pi/2]. \quad (6.402)$$

需要注意的是，在谐振频率下，谐振模式振荡的相位比入射场的相位延迟 $\pi/2$。因此，当根据上述方程计算场时，入射场的振幅几乎为零。另一方面，如果上述方程中花括号内的 $\pi/2$ 设置为零，则只得到入射场，而由于谐振引起的增强场几乎为零。

### 6.8 局域表面等离子体共振计算示例

作为FDTD计算的一个例子，我们描述金属纳米颗粒中局域表面等离子体共振的分析。局域表面等离子体共振是一种金属纳米颗粒中的自由电子集合对入射场产生共振振荡的现象 [59]。在这里，我们研究金盘中的局域表面等离子体共振

## 局域表面等离子体共振计算示例

如图6.17所示，一个直径150纳米、厚度50纳米的圆盘置于真空中。该圆盘位于坐标系中心，其中心轴与z轴重合；Yee单元格尺寸为2.5 × 2.5 × 2.5 nm³，计算区域为500 × 500 × 500 nm³。整个计算区域由八层完美匹配层（PML）截断。金的相对介电常数通过Drude色散公式拟合文献值[12]获得，波长范围为0.5–2.0 μm。拟合得到的参数为：ε∞ = 10.38，ωp = 1.375 × 10¹⁶ Hz，Γ = 1.181 × 10¹⁴ Hz。使用这些参数计算得到的金的相对介电常数也示于图6.17中。实验值在短波长区域与Drude模型的偏差源于金的带间跃迁。为了更精确地表达金的介电常数，有必要将其表示为Drude色散与Lorentz色散之和。

首先，使用TS/FS方法入射一个沿+z方向传播的x偏振平面波，以获取圆盘的吸收、散射和消光谱。为此，在物体区域外设置了三个单元格厚度的散射场区域。脉冲波形为正弦调制的高斯脉冲，其中心频率对应于真空中600 nm的波长。高斯波形的标准差设置为调制波周期的一半。得到的散射、吸收和消光谱如图6.18(a)所示。观察到在598 nm波长处有一个大峰，在458 nm和491 nm波长处有两个较小的峰。

接下来，为了探究这些峰对应何种局域表面等离子体共振模式，我们可视化了共振模式的电磁场分布。首先研究598 nm波长处的共振模式。为此，入射波长为598 nm的连续单色平面波，并计算稳态下的电磁场分布。结果如图6.19(a)和(b)所示，分别为z = 0和y = 0截面上的电场$E_x$分布图。计算了各位置的电场振幅和相位，并据此显示了电场达到最大值时的分布。从图6.19(b)可以看出，电场分布并非仅是共振模式的分布，因为局域表面等离子体共振增强的电场与入射电场发生了叠加。另一方面，图6.19(c)和(d)显示了相对于图6.19(a)和(b)时间偏移四分之一周期的电场分布，其中增强场几乎不可见，几乎只显示了入射场。

为了去除入射场，应在激发过程中途终止入射场的激发。由于共振模式具有较长的寿命，在激发终止后仍会持续振荡一段时间。因此，剩余振荡的振幅仅给出共振模式的振幅。这里必须注意所用入射场的频谱波形。入射场表示为正弦波与具有有限时间宽度的包络函数（envelope function）的乘积。该波形的频谱由δ函数与包络函数的傅里叶变换的卷积表示。包络函数的傅里叶变换通常会产生具有一定宽度的峰。此外，在峰的两侧会出现不可忽略的旁瓣，这些旁瓣随远离峰值而衰减，但会无限延续。因此，如果在所需共振模式附近存在另一个高Q值的共振模式，该旁瓣会同时激发这个高Q值模式。由于入射光的峰值频率与所需低Q值模式的共振频率匹配，该模式会以较大振幅被激发。但与此同时，附近的一个高Q值模式也会被激发，尽管振幅较小。由于Q值较高的模式寿命更长，如果激发持续进行，该模式会被更强地激发。此外，在激发终止后，其振荡会持续很长时间。结果是，如果在所有入射光离开计算区域后检测振幅分布，可能会检测到附近高Q值模式的振幅分布，而非所需的低Q值模式。

为避免这种情况，应设计入射场包络函数的形状。这与频率分析中研究的窗函数问题一致。包络函数本身就是窗函数。入射场频谱中峰和旁瓣的形状取决于窗函数的形状。在这种情况下，峰的宽度与旁瓣的幅度处于矛盾关系。当峰宽减小时，旁瓣变大；而当旁瓣减小时，峰宽变大。满足上述期望条件的一个函数是Nuttall窗[60]，其表达式为

$$w(t) = \frac{1}{L} \sum_{k=0}^{K} a_k \cos(2\pi k t / L) \quad \text{for} \quad |t| \leq L/2, \qquad (6.403)$$

目前已提出多种$a_k$的组合。其中一种称为“具有连续一阶导数的4项窗”，其系数为

$$a_0 = 0.355768,$$
$$a_1 = 0.487396,$$
$$a_2 = 0.144232,$$
$$a_3 = 0.012604. \qquad (6.404)$$

该组系数具有优异的特性：最大旁瓣强度为$-93.32$ dB，旁瓣衰减率为18 dB/倍频程。

以此方式获得的598 nm波长处共振模式的分布如图6.20所示。得到了去除入射场后高度对称的电场分布。该图表明此模式为偶极模式。

接下来，我们考察492 nm波长处的共振峰。与598 nm波长处的偶极模式情况类似，图6.21显示了在492 nm波长单色平面波连续激发一段时间后以及激发终止后的电场分布。该分布的对称性低于598 nm波长模式。一个可能的原因是，此电场分布并非仅代表单一模式，而是多个模式的叠加。从图6.18(a)所示的频谱可以看出，598 nm处共振峰的尾部延伸至此波长，表明该模式发生了叠加。在这种情况下，无论旁瓣宽度如何窄，激发谱的宽度使得无法消除其他具有重叠共振峰的模式的影响。

因此，对于通过平面波激发所获得的光谱无法完全分离的模式，必须使用仅激发待观察模式的源来进行分离，而不是使用平面波激发。其中一种方法是使用一组偶极子进行激发。图6.18(b)显示了在x轴上距离圆盘侧面6.25 nm处放置一个沿x方向振荡的单个偶极子，并用脉冲激发时，四个位置处的电场功率谱。探测器的位置和被探测电场的方向如图6.17所示。在514 nm和468 nm处出现了新的共振峰，但图6.18(a)中短波长一侧的两个峰消失了。因此，使用这种偶极子配置无法观察到492 nm处的共振模式。

为了再现更接近平面波入射的电场分布，在圆盘两侧对称位置放置了两个沿x方向（相对于x=0平面对称）的偶极子进行激发。探测到的电场功率谱如图6.18(c)所示。可以看出，与偶极子模式峰相比，图6.18(a)中观察到的短波长一侧的共振峰被强烈激发。此外，在图6.18(a)中表现为一个峰的最短波长一侧的峰，显示出两个共振峰发生了重叠。使用这种偶极子排列，在对应于494 nm波长的频率处激发并终止偶极子振荡后绘制的电场分布结果如图6.22所示。由于仅通过E_x显示难以理解该模式，图6.22(c)显示了在圆盘下表面下方1.25 nm处垂直于z轴的平面上E_z的振幅分布。从该图可以清楚地看出，该模式是一个六极模式。最短波长处的两个模式无法通过这组偶极子位置很好地分离。为了分离这两个模式，我们需要进一步改进偶极子的排列。

接下来，我们获取图6.18(b)中所示的514 nm波长模式的电场分布。由于该模式与598 nm波长处的偶极子模式的大峰重叠，因此很难通过单个偶极子的激发来仅激发该模式。因此，使用以下偶极子排列。激发方式与图6.18(c)的情况相同，即在圆盘两侧放置两个偶极子，但偶极子的振荡相位彼此偏移π，使其振荡对称。结果如图6.18(d)所示。使用这种激发方法，偶极子模式被完全掩盖，同时短波长一侧的峰强度变得更大且更清晰。图6.23显示了在对应于513 nm和487 nm波长的频率处，由两个偶极子的振荡激发并终止后获得的E_z分布。可以看出，它们分别是四极和八极模式。需要进一步研究偶极子配置，以识别更短波长处的共振峰。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_204_0.png)

**图6.22** 在对应于494 nm波长的频率处激发并终止偶极子振荡后的电场分布，(a)和(b)是包含原点的平面内x方向的电场$E_x$，(c)是$z = 26.25$ nm平面内z方向的电场$E_z$。

### 6.9 示例程序

FDTD方法的示例程序见附录（A.6.1 (runfdtd.py)、A.6.2 (fdtd.py)和A.6.3 (preprocess.py)）。物体空间外部由PML终止。源对应于$x$偏振$z$传播的平面波或偶极子。平面波使用TF/SF方法引入。所有单位均为SI单位制。

**regionx**、**regiony**和**regionz**是物体空间的尺寸，$dx$、$dy$和$dz$是单元格尺寸。**source**指定源是平面波（‘plane’）还是偶极子（‘dipole’）。**pulse**指定源是连续波（‘cw’）还是用正弦波调制的高斯脉冲（‘pulse’）。**lambda0**是源的中心波长。**mt**是时间演化步数，`mfft`是计算波形的采样数，`extrapol`是用于延长波形持续时间以进行频谱计算的零填充倍数。该倍数等于所得频谱中采样点的插值密度。`msf`以单元格尺寸为单位给出散射区域的宽度，`mpml`给出PML层数。此外，`kappamax`、`amax`和`mpow`分别是PML参数$\kappa_{\max}$、$a_{\max}$和乘数$m$。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_205_0.png)

**图6.23**
在对应于(a) 513 nm和(b) 487 nm波长的频率处，由偶极子脉冲激发后，$z = 26.25$ nm平面内z方向的电场$E_z$分布。

`objs`指定要放置在物体空间中的物体。本程序中包含的唯一物体形状是球体和平坦基板。已安装的介质有真空（‘vacuum’）、二氧化硅（‘SiO2’）、金（‘Au’）和银（‘Ag’）。`dipoles`指定作为源的偶极子的极化、相位（仅0或$\pi$）和位置。`fieldmons`指定在固定时间间隔内保存垂直于坐标轴的横截面中电场或磁场分布的参数。`epsmons`指定要保存的垂直于坐标轴的横截面中填充物体空间的介质分布的位置。`detectors`指定要保存的时间演化波形和频谱的电场或磁场及其位置。

存储电场和磁场的数组索引值对应于以单元格尺寸为单位的坐标，如图6.24所示。

![](img/6257e3cb567c70d58857dd6a4dda7f8d_206_0.png)

**图6.24**
计算机中电场和磁场数组的索引与以单元格尺寸为单位的空间坐标之间的关系。z方向同理。

## 7 离散偶极近似

电磁场分析有多种方法，其中之一是离散偶极近似（DDA）。该方法通过将目标结构近似为由入射光电场和偶极子-偶极子相互作用诱导的偶极子集合来推导光学响应。它适用于估计孤立结构的光学响应，特别是散射和吸收。该方法最初用于预测星际物质的散射、吸收和消光光谱。Draine和Flatau开发的软件（DDSCAT）可用。用户指南详细描述了如何使用该软件。本章介绍了一些使用DDSCAT处理输出数据的程序。

### 7.1 DDA原理

在DDA中，通过将目标结构近似为由入射光电场和偶极子-偶极子相互作用诱导的偶极子集合来推导光学响应，如图7.1所示[61,62]。在位置$\boldsymbol{r}_j$处产生的偶极子$\boldsymbol{p}_j$可以使用局部电场$\boldsymbol{E}_{j,\text{loc}}$和极化张量$\tilde{\alpha}$表示如下：

$$\boldsymbol{p}_j = \tilde{\alpha} \boldsymbol{E}_{j,\text{loc}} \qquad (7.1)$$

局部电场$\boldsymbol{E}_{j,\text{loc}}$是位置$\boldsymbol{r}_j$处的外部入射光电场$\boldsymbol{E}_{j,\text{ext}}$与其他偶极子在位置$\boldsymbol{r}_j$处产生的电场$\boldsymbol{E}_{j,\text{dip}}$之和。

$$\boldsymbol{E}_{j,\text{loc}} = \boldsymbol{E}_{j,\text{ext}} + \boldsymbol{E}_{j,\text{dip}} \qquad (7.2)$$

$\boldsymbol{E}_{j,\text{dip}}$可以使用位置$\boldsymbol{r}_k$处的偶极子$\boldsymbol{p}_k$表示，并包含传播引起的延迟效应，如下所示：

$$\boldsymbol{E}_{j,\text{dip}} = \frac{\exp(ikr_{jk})}{r_{jk}} \left( k^2 (\boldsymbol{r}_{jk} \times (\boldsymbol{r}_{jk} \times \boldsymbol{p}_k)) + \frac{1 - ikr_{jk}}{r_{jk}^2} (r_{jk}^2 \boldsymbol{p}_k - 3\boldsymbol{r}_{jk}(\boldsymbol{r}_{jk} \cdot \boldsymbol{p}_k)) \right) \qquad (7.3)$$

这里，$k$是真空中的波数，$\boldsymbol{r}_{jk} = \boldsymbol{r}_k - \boldsymbol{r}_j$，$r_{jk} = |\boldsymbol{r}_{jk}|$。偶极子数量$N$是考虑的偶极子数目。总结方程(7.2) 和 (7.3)，我们有

$$\boldsymbol{E}_{j,\mathrm{loc}} = \boldsymbol{E}_{j,\mathrm{ext}} + \sum_{j \neq k}^{N} \tilde{A}_{jk} \boldsymbol{p}_{k}. \qquad (7.4)$$

![](img/6257e3cb567c70d58857dd6a4dda7f8d_208_0.png)

**图 7.1**
离散偶极近似。

$\tilde{A}_{jk}$ 可以通过分量计算得到，而 $\boldsymbol{p}_{k}$ 是由位置 $\boldsymbol{r}_{k}$ 处的局域电场 $\boldsymbol{E}_{k,\mathrm{loc}}$ 诱导的偶极矩。求解此式，$\boldsymbol{E}_{j,\mathrm{ext}}$ 由下式给出：

$$\boldsymbol{E}_{j,\mathrm{ext}} = \tilde{\alpha}^{-1} \boldsymbol{p}_{j} + \sum_{j \neq k}^{N} \tilde{A}_{jk} \boldsymbol{p}_{k}. \qquad (7.5)$$

为了考虑所有偶极子，将每个位置的电场和偶极矩垂直排列。将对应的张量 $\tilde{A}_{jk}$ 写成矩阵形式，我们得到

$$\begin{pmatrix} \boldsymbol{E}_{1,\mathrm{ext}} \\ \vdots \\ \boldsymbol{E}_{j,\mathrm{ext}} \\ \vdots \\ \boldsymbol{E}_{N,\mathrm{ext}} \end{pmatrix} = \begin{pmatrix} \tilde{A}_{11} & \dots & \tilde{A}_{1j} & \dots & \tilde{A}_{1N} \\ \vdots & \ddots & & & \vdots \\ \tilde{A}_{j1} & \dots & \tilde{A}_{jj} & \dots & \tilde{A}_{jN} \\ \vdots & & \ddots & & \vdots \\ \tilde{A}_{N1} & \dots & \tilde{A}_{Nj} & \dots & \tilde{A}_{NN} \end{pmatrix} \begin{pmatrix} \boldsymbol{p}_{1} \\ \vdots \\ \boldsymbol{p}_{j} \\ \vdots \\ \boldsymbol{p}_{N} \end{pmatrix}. \qquad (7.6)$$

垂直排列的外部电场向量 $\boldsymbol{E}_{\mathrm{ext}}$ 和 $\tilde{A}_{jk}$ 是已知的。垂直排列的偶极矩向量 $\boldsymbol{P}$ 是未知的。看起来我们可以求解一个以 $\boldsymbol{P}$ 的分量为未知数的联立方程，但考虑到 $\tilde{A}$ 有 $3N \times 3N$ 个分量且 $N = 10^{3} - 10^{7}$，求逆矩阵是困难的。因此，使用非平稳迭代方法（如共轭梯度法）的算法来收敛解；DDSCAT 7.3 实现了五种不同的算法，可以根据需要切换。

极化率 $\alpha$ 从物质的折射率获得。物质的折射率 $n$ 与其极化率 $\alpha$ 之间的著名关系是克劳修斯-莫索提关系。在 cgs 单位制中，它是

$$\alpha = \frac{3V}{4\pi} \frac{n^2 - 1}{n^2 + 2}, \quad (7.7)$$

其中 $V$ 是一个偶极子占据的体积，对于立方晶格，$V = d^3$，$d$ 是偶极子间距。克劳修斯-莫索提关系近似于零频率，对于光学频率不一定是很好的近似。已经提出并实现了几种考虑频率依赖性的更高级近似方法 [63]。

### 7.2 DDSCAT 的实际使用

DDSCAT 以 Fortran 源代码形式分发，可以通过编译使用；Windows 系统有可执行文件。如果要发表计算结果，必须提及用户指南中指定的源代码。执行条件在名为 ddscat.par 的文件中描述。如果它们在其他名称的文件中描述，请将该文件名指定为参数。要计算的波长和尺寸范围，以及偏振方向和结构的旋转方向，也在此文件中描述。通过指定关键字，可以计算球体、椭球体、直角棱镜和聚集体等典型结构。关键字列在 ddscat.par 中。包含某些材料折射率和介电常数（Au、石墨等）的文件存储在 diel 目录中。如果希望处理其他物质，可以自行准备。格式可以在文件中找到。

要计算未准备好的形状，请将 "FROM_FILE" 指定为关键字，并在同一目录中放置一个名为 shape.dat 的文件，该文件列出了偶极子的坐标和材料。如何列出偶极子坐标等的详细信息在用户指南中描述。坐标在样品坐标系中通过偶极子间距 $d$ 进行归一化。

虽然其他计算方法（如 FDTD）直接指定单元格尺寸，但 DDSCAT 计算不直接指定 $d$。而是指定要计算的结构的偶极子数量 $N$，以及与结构体积相等的球体的半径作为执行半径 $a_{\text{eff}}$。它们之间的关系是

$$d = a_{\text{eff}} \left( \frac{3N}{4\pi} \right)^{-1/3}. \quad (7.8)$$

如果指定提供的形状，$N$ 会自动计算。$d$ 列在计算结果文件中，但如果想在计算前知道 $d$，请从形状参数计算 $N$，然后根据公式 (7.8) 获得 $d$。$N$ 的计算取决于几何形状，因此请参考用户指南。指定 "FROM_FILE" 时，$N$ 的值直接输入到 shape.dat 中。

计算结果存储在多个文件中：mtable 列出了计算中使用的波长、折射率和介电常数；qtable 列出了每个波长和每个有效半径 $a_{\text{eff}}$ 的消光效率 $Q_{\text{ext}}$、吸收效率 $Q_{\text{abs}}$、散射效率 $Q_{\text{sca}}$、微分散射效率 $Q_{\text{bk}}$ 等。消光效率 $Q_{\text{ext}}$ 由以下方程计算。

$$Q_{\text{ext}} = \frac{C_{\text{ext}}}{\pi a_{\text{eff}}^2} = \frac{1}{\pi a_{\text{eff}}^2} \frac{4\pi k}{|E_{\text{ext}}|^2} \sum_{j=1}^{N} \text{Im}(E_{\text{ext}}^* \cdot p_j). \quad (7.9)$$

这里，$C_{\text{ext}}$ 是消光截面，$p_j$ 是偶极矩，$k$ 是波数。吸收效率 $Q_{\text{abs}}$ 由以下方程计算：

$$Q_{\text{abs}} = \frac{C_{\text{abs}}}{\pi a_{\text{eff}}^2} = \frac{1}{\pi a_{\text{eff}}^2} \frac{4\pi k}{|E_{\text{ext}}|^2} \sum_{j=1}^{N} \left( \text{Im}(p_j \cdot (\tilde{\alpha}_j^{-1})^* \cdot p_j^*) - \frac{2}{3} k^3 |p_j|^2 \right). \quad (7.10)$$

其中 $C_{\text{abs}}$ 是吸收截面。散射效率 $Q_{\text{sca}}$ 由 $Q_{\text{sca}} = Q_{\text{ext}} - Q_{\text{abs}}$ 获得。

相位滞后效率 $Q_{\text{pha}}$、偏振效率指数 $Q_{\text{pol}}$ 和圆偏振效率指数 $Q_{\text{cpol}}$ 列在 qtable2 中。偏振效率指数 $Q_{\text{pol}}$ 是两个正交偏振的消光效率 $Q_{\text{ext}}$ 之差。圆偏振效率指数 $Q_{\text{cpol}}$ 定义为 $Q_{\text{cpol}} = Q_{\text{pol}} Q_{\text{pha}}$。相位滞后效率 $Q_{\text{pha}}$ 是一个参数，表示光通过结构时发生的相位延迟程度，对于计算光通过尘埃等的相位延迟很有用。相移效率由下式给出

$$Q_{\text{pha}} = \frac{C_{\text{pha}}}{\pi a_{\text{eff}}^2} = \frac{1}{\pi a_{\text{eff}}^2} \frac{2\pi k}{|E_{\text{ext}}|^2} \sum_{j=1}^{N} \text{Re}(E_{\text{ext}}^* \cdot p_j). \quad (7.11)$$

这里，$C_{\text{pha}}$ 是相位滞后截面。

文件 wXXXrYYYY.avg 包含第 XXXX 个波长和第 YYYY 个有效半径的计算结果。当使用关键字创建结构时生成的文件 target.out 包含偶极子的坐标，对应于使用 FROM_FILE 时使用的 shape.dat 文件。

### 7.3 DDSCAT 的程序

在 DDSCAT 中，可以通过指定关键字来计算代表性形状。例如，在 ddscat.par 文件中，在第 11 行的 "Target Geometry and Composition" 字段中指定 "ELLIPSOID"，在第 12 行的 "shape parameters" 中指定例如 "30 30 30"，对于金粒子，指定 "/diel/Au_evap"。球体的尺寸在第 31 行以有效半径指定。每个波长的消光、吸收和散射效率存储在 qtable 中。程序 7.1 直接读取存储在 qtable 中的数据并绘制它们，如下所示。

在第 6 行，f = open("qtable", "r") 打开文件并将其内容读入变量 dat，使用 split 函数进行分隔。然后，将其赋值给 Qext 并绘图。使用 float 命令将字符串转换为数值。

### 程序 7.1

```python
import matplotlib.pyplot as plt
import numpy as np
from scipy import zeros
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid,axis,tight_layout

f = open("qtable","r")  # open "qtable" file
dat = f.read()   # Read all strings
f.close()        # close "qtable" file

dat = dat.split("\n")   # split character variable dat
datLEN=len(dat)-15   # Find the number of lines excluding the
    header section

WLx=zeros(datLEN)
Qext=zeros(datLEN)
Qabs=zeros(datLEN)
Qsca=zeros(datLEN)

DDSversion=dat[0] # Line 0 of "qtable" DDSCAT version
Target=dat[1]  # Line 1 "qtable" Keyword (target type)
Shape=dat[4]   # Line 4 of "qtable"  Shape of target
NumDipole=dat[5]   # Line 5 of "qtable"  number of dipoles
aEff=dat[15][1:11]   # Line 15 of "qtable"  effective radius

i=14
j=0
while j <= datLEN-1:
    WLx[j]=float(dat[i][12:22])*1000      # read wavelength in nm
    Qext[j]=float(dat[i][23:33])   #  read extinction cross-
        section in nm
    Qabs[j]=float(dat[i][34:44])   #  read absorption cross-
        section in nm
    Qsca[j]=float(dat[i][45:55])   #  read scattering cross-
        section in nm
    i=i+1
    j=j+1

plot(WLx,Qsca, label=r"$Q_{\rm sca}$",linewidth = 3.0, color='black')
```

### 程序 7.2

```python
import matplotlib.pyplot as plt
import numpy as np
from scipy import zeros, array
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,legend,grid, axis,subplot
xmin = -100     # 计算范围设置
xmax = 100
ymin = -100
ymax = 100
zmin = -100
zmax = 100

numx = xmax-xmin+1  #  x方向计算点数
numy = ymax-ymin+1  #  y方向计算点数
numz = zmax-zmin+1  #  z方向计算点数
num = numx*numy*numz  #  所有方向总计算点数

p = np.zeros([numx,numy,numz],dtype=int)  #  标志位 p(x,y,z) 初始化

iii=0
xorigin=0  #  x方向质心初始化
yorigin=0  #  y方向质心初始化
zorigin=0  #  z方向质心初始化

for z in range(zmin, zmax):
    for y in range(ymin, ymax):
        for x in range(xmin, xmax):
            if x**2 + y**2 + z**2 <= 10**2:  #  判断坐标是否构成形状
                p[x-xmin,y-ymin,z-zmin] = 1  #  构成形状的坐标，p=1
                    #  由于p数组是大于等于0的整数，因此进行了偏移
                xorigin=xorigin+(x-xmin)  #  累加x坐标以求质心
                yorigin=yorigin+(y-ymin)  #  累加y坐标以求质心
                zorigin=zorigin+(z-zmin)  #  累加z坐标以求质心
                iii+=1
            else:
                p[x-xmin,y-ymin,z-zmin] = 0  #  坐标不构成形状时，p=0

Xorigin=xorigin/iii  #  质心x分量
Yorigin=yorigin/iii  #  质心y分量
Zorigin=zorigin/iii  #  质心z分量

l1="--- ddscat calc for FROM_FILE ---"

l3="1.000  0.000  0.000"  #  a1向量
l4="1.000  1.000  0.000"  #  a2向量
l5="1.      1.      1.    "  #  d_x/d  d_y/d  d_z/d  (通常为1 1 1)
l7="J     JX      JY      JZ      ICOMPX   ICOMPY   ICOMPZ"

f = open("shape.dat","w")  #  以写模式打开 "shape.dat"
f.write(l1+"\n")  #  写入第1行
f.write(str(iii)+"\n")  #  写入第2行（偶极子数量）
f.write(l3+"\n")  #  写入第3行（a1向量）
f.write(l4+"\n")  #  写入第4行（a2向量）
f.write(l5+"\n")  #  写入第5行
f.write(str(Xorigin)+" "+str(Yorigin)+" "+str(Zorigin)+"\n")  #  写入第6行
f.write(l7+"\n")  #  写入第7行

ii=1
for z in range(zmin, zmax):
    for y in range(ymin, ymax):
        for x in range(xmin, xmax):
            if p[x-xmin,y-ymin,z-zmin] == 1:
                f.write(str(ii)+" "+str(x-xmin)+" "+str(y-ymin)+" "+str(z-zmin)+" 1 1 1\n")
                ii+=1
f.close()
```

接下来，我们介绍程序 7.2，它使用 `FROM_FILE` 关键字来输出计算下一个任意结构所需的 `shape.dat` 文件。`shape.dat` 包含偶极子数量、每个偶极子的坐标以及材料信息。首先，在 `xmin` 和 `xmax` 中指定坐标范围。实际尺寸由 `ddscat.par` 文件第 31 行中的有效半径指定。偶极子间距 $d$ 由有效半径 $a_{\rm eff}$ 和偶极子数量根据公式 (7.8) 确定。结构的形状在第 25-36 行确定。也就是说，在 $x$、$y$ 和 $z$ 方向上从 `xmin` 到 `xmax` 进行循环，如果第 28 行描述的表达式成立（为真），则将 1 赋值给 `p[x,y,z]`，如果不成立（为假），则赋值为 0。最后，将 `p[x,y,z]=1` 的坐标输出到文件。通过重写第 28 行，可以输出任意形状的 `shape.dat` 文件。附录中所示的程序 A.7 (ShapePlot) 可用于检查第 25-36 行描述的条件是否为所需的结构。

## 8 附录

### 8.1 表面等离子体共振程序

程序 A.1 (plannerSPR.py)

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt

from scipy import pi,sin,cos,tan,arcsin,exp,linspace,arange,sqrt,zeros,array,matrix,asmatrix
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,legend,grid,axis,tight_layout

def mMATs(n1z,n2z):
    return (1/(2*n1z))*matrix([[n1z+n2z,n1z-n2z],[n1z-n2z,n1z+n2z]])

def mMATp(n1z,n2z,n1,n2):
    return (1/(2*n1*n2*n1z))*\
        matrix([[n1**2*n2z+n2**2*n1z,n1**2*n2z-n2**2*n1z],\
            [n1**2*n2z-n2**2*n1z,n1**2*n2z+n2**2*n1z]])

def matFAI(n1z,d1,k0):
    return matrix([[exp(1j*n1z*k0*d1), 0],[0,exp(-1j*n1z*k0*d1)]])


n1=1.86            # 介质1（棱镜）折射率
n2=sqrt(-10.8 + 1j*1.47)    # 介质2（金）折射率
n3=1.5             # 介质3（电介质）折射率
n4=1.33            # 介质4（水）折射率
ep1=n1**2          # 介质1介电常数
ep2=n2**2          # 介质2介电常数
ep3=n3**2          # 介质3介电常数
ep4=n4**2          # 介质4介电常数
d2=47              # 介质2厚度（nm）
d3=10              # 介质3厚度（nm）
WL=633             # 真空波长（nm）
k0=2*pi/WL         # 真空波数

t1start=40         # 起始角度
t1end=70           # 结束角度
t1points=300       # 点数

t1DegOut = linspace(t1start,t1end,t1points)    # 入射角数组
t1 = 0.25*pi+(1/n1)*arcsin((t1DegOut-45) /180*pi)      # 角度转换为弧度
s1 = sin(t1)            # sin(t1)
c1 = cos(t1)            # cos(t1)
s2 = n1/n2*s1           # sin(t2)
c2 = sqrt(1-s2**2)      # cos(t2)
s3 = n1/n3*s1           # sin(t3)
c3 = sqrt(1-s3**2)      # cos(t3)
s4 = n1/n4*s1           # sin(t4)
c4 = sqrt(1-s4**2)      # cos(t4)

n1z=n1*c1               # n1z=k1z/k0
n2z=n2*c2               # n2z=k1z/k0
n3z=n3*c3               # n2z=k1z/k0
n4z=n4*c4               # n2z=k1z/k0

matT0=zeros((t1points,2,2),dtype=complex)          # T0矩阵初始化
matT1=zeros((t1points,2,2),dtype=complex)          # T1矩阵初始化
r0=zeros((t1points),dtype=complex) # 无电介质层时的反射系数初始化
r1=zeros((t1points),dtype=complex) # 有电介质层时的反射系数初始化

for i in range(t1points):

    matT0[i]=mMATp(n4z[i],n2z[i],n4,n2)@matFAI(n2z[i],d2,k0)\
          @mMATp(n2z[i],n1z[i],n2,n1)
    matT1[i]=mMATp(n4z[i],n3z[i],n4,n3)@matFAI(n3z[i],d3,k0)\
          @mMATp(n3z[i],n2z[i],n3,n2)@matFAI(n2z[i],d2,k0)@mMATp(n2z[i],n1z[i],n2,n1)

    r0[i]=-matT0[i,1,0]/matT0[i,1,1]     # 无电介质层时的反射系数
    r1[i]=-matT1[i,1,0]/matT1[i,1,1]     # 有电介质层时的反射系数

R0Abs=abs(r0)**2           # 无电介质层时的反射率
R1Abs=abs(r1)**2           # 有电介质层时的反射率

plt.figure(figsize=(8,6))
plt.figure(figsize=(8,6))
plot(t1DegOut,R1Abs, label="R1",linewidth = 3.0, color='gray')
plot(t1DegOut,R0Abs, label="R0",linewidth = 3.0, color='black')
xlabel(r"$\theta_1$ (deg.)",fontsize=20)
ylabel(r"Reflectivity",fontsize=20)
title("Surface Plasmon Resonance",fontsize=20)
grid(True)
legend(fontsize=20,loc='lower right')
```

### 8.2 多层EMA计算程序

程序 A.2 (multilayerEMA.py)

```python
import scipy as sp
import matplotlib as mpl
import matplotlib.pyplot as plt

from scipy import pi, sin, cos, tan, arcsin, exp, linspace, sqrt, zeros, matrix, arrange
from matplotlib.pyplot import plot, show, xlabel, ylabel, title, legend, grid, axis, tight_layout


def func_nAg(WLs):
    ep = 3.691 - 9.1522**2 / ((1240 / WLs)**2 + 1j * 0.021 * (1240 / WLs))
    index = sqrt(ep)
    return index

def func_nTiO2(WLs):
    ep = 5.193 + 0.244 / ((WLs / 1000)**2 - 0.0803)
    index = sqrt(ep)
    return index

def mMATs(n1z, n2z):
    return (1 / (2 * n1z)) * matrix([[n1z + n2z, n1z - n2z], [n1z - n2z, n1z + n2z]])
    # s偏振 Mij 矩阵

def mMATp(n1z, n2z, n1, n2):
    return (1 / (2 * n1 * n2 * n1z)) * matrix([[n1**2 * n2z + n2**2 * n1z, n1**2 * n2z - n2**2 * n1z], [n1**2 * n2z - n2**2 * n1z, n1**2 * n2z + n2**2 * n1z]])
    # p偏振 Mij 矩阵

def matFAI1(n1z, d1, k0):
    return matrix([[exp(1j * n1z * k0 * d1), 0], [0, exp(-1j * n1z * k0 * d1)]])
    # Phi 矩阵

def matPI1(n1, n1z):
    return matrix([[n1z / n1, n1z / n1, 0, 0], [n1, -n1, 0, 0], [0, 0, 1, 1], [0, 0, n1z, -n1z]])

def matPI2(n2o, n2oz, n2ez, c2dash):
    return matrix([[c2dash, -c2dash, 0, 0], [n2o**2 / n2ez * c2dash, n2o**2 / n2ez * c2dash, 0, 0], [0, 0, 1, 1], [0, 0, n2oz, -n2oz]])

def matPI2inv(n2o, n2oz, n2ez, c2dash):
    return 0.5 * matrix([[1 / c2dash, n2ez / (n2o**2 * c2dash), 0, 0], [-1 / c2dash, n2ez / (n2o**2 * c2dash), 0, 0], [0, 0, 1, 1 / n2oz], [0, 0, 1, -1 / n2oz]])

def matPI3(n3, n3z):
    return matrix([[n3z / n3, n3z / n3, 0, 0], [n3, -n3, 0, 0], [0, 0, 1, 1], [0, 0, n3z, -n3z]])

def matPI3inv(n3, n3z):
    return 0.5 * matrix([[n3 / n3z, 1 / n3, 0, 0], [n3 / n3z, -1 / n3, 0, 0], [0, 0, 1, 1 / n3z], [0, 0, 1, -1 / n3z]])

def matFAI2(k0, n2ez, n2oz, d2):
    return matrix([[exp(1j * n2ez * k0 * d2), 0, 0, 0], [0, exp(-1j * n2ez * k0 * d2), 0, 0], [0, 0, exp(1j * n2oz * k0 * d2), 0], [0, 0, 0, exp(-1j * n2oz * k0 * d2)]])

############### 初始化 ###############
WLmin = 300            # 起始波长
WLmax = 1000           # 结束波长
WLperiod = 1           # 波长周期
WLx = arrange(WLmin, WLmax + 1, WLperiod) # 波长数组
NumWLx = int((WLmax - WLmin) / WLperiod) + 1 # 波长数量
k0 = 2 * pi / WLx            # 波数数组

t1Deg = 45             # 入射角
t1 = t1Deg / 180 * pi # 将入射角转换为弧度

############### 多层A模型计算 ###############

n1 = 1
nA = 1
n2 = zeros(NumWLx, dtype=complex)
n3 = zeros(NumWLx, dtype=complex)
n4 = zeros(NumWLx, dtype=complex)
n5 = zeros(NumWLx, dtype=complex)
n6 = zeros(NumWLx, dtype=complex)
n7 = zeros(NumWLx, dtype=complex)
n8 = zeros(NumWLx, dtype=complex)
n9 = zeros(NumWLx, dtype=complex)
d2 = d4 = d6 = d8 = 10
d3 = d5 = d7 = d9 = 10

for i in range(NumWLx):
    n2[i] = n4[i] = n6[i] = n8[i] = func_nAg(WLx[i])
    n3[i] = n5[i] = n7[i] = n9[i] = func_nTiO2(WLx[i])

s1 = sin(t1)
c1 = cos(t1)
s2, s3, s4, s5, s6, s7, s8, s9, sA = n1 / n2 * s1, n1 / n3 * s1, n1 / n4 * s1, n1 / n5 * s1, n1 / n6 * s1, n1 / n7 * s1, n1 / n8 * s1, n1 / n9 * s1, n1 / nA * s1
c2, c3, c4, c5, c6, c7, c8, c9, cA = sqrt(1 - s2**2), sqrt(1 - s3**2), sqrt(1 - s4**2), sqrt(1 - s5**2), sqrt(1 - s6**2), sqrt(1 - s7**2), sqrt(1 - s8**2), sqrt(1 - s9**2), sqrt(1 - sA**2),
n1z, n2z, n3z, n4z, n5z, n6z, n7z, n8z, n9z, nAz = n1 * c1, n2 * c2, n3 * c3, n4 * c4, n5 * c5, n6 * c6, n7 * c7, n8 * c8, n9 * c9, nA * cA

matTs = zeros((NumWLx, 2, 2), dtype=complex)  # s偏振传输矩阵初始化
matTp = zeros((NumWLx, 2, 2), dtype=complex)  # p偏振传输矩阵初始化
rsML1 = zeros((NumWLx), dtype=complex)   # s偏振反射系数初始化
tsML1 = zeros((NumWLx), dtype=complex)   # s偏振透射系数初始化
rpML1 = zeros((NumWLx), dtype=complex)   # p偏振反射系数初始化
tpML1 = zeros((NumWLx), dtype=complex)   # p偏振透射系数初始化

for i in range(NumWLx):

    matTs[i] = mMATs(nAz, n9z[i]) @ matFAI1(n9z[i], d9, k0[i]) @ mMATs(n9z[i], n8z[i]) @ matFAI1(n8z[i], d8, k0[i]) @ mMATs(n8z[i], n7z[i]) \
        @ matFAI1(n7z[i], d7, k0[i]) @ mMATs(n7z[i], n6z[i]) @ matFAI1(n6z[i], d6, k0[i]) @ mMATs(n6z[i], n5z[i]) @ matFAI1(n5z[i], d5, k0[i]) \
        @ mMATs(n5z[i], n4z[i]) @ matFAI1(n4z[i], d4, k0[i]) @ mMATs(n4z[i], n3z[i]) @ matFAI1(n3z[i], d3, k0[i]) @ mMATs(n3z[i], n2z[i]) \
        @ matFAI1(n2z[i], d2, k0[i]) @ mMATs(n2z[i], n1z)
    # s偏振传输矩阵
    matTp[i] = mMATp(nAz, n9z[i], nA, n9[i]) @ matFAI1(n9z[i], d9, k0[i]) @ mMATp(n9z[i], n8z[i], n9[i], n8[i]) @ matFAI1(n8z[i], d8, k0[i]) \
        @ mMATp(n8z[i], n7z[i], n8[i], n7[i]) @ matFAI1(n7z[i], d7, k0[i]) @ mMATp(n7z[i], n6z[i], n7[i], n6[i]) @ matFAI1(n6z[i], d6, k0[i]) \
        @ mMATp(n6z[i], n5z[i], n6[i], n5[i]) @ matFAI1(n5z[i], d5, k0[i]) @ mMATp(n5z[i], n4z[i], n5[i], n4[i]) @ matFAI1(n4z[i], d4, k0[i]) \
        @ mMATp(n4z[i], n3z[i], n4[i], n3[i]) @ matFAI1(n3z[i], d3, k0[i]) @ mMATp(n3z[i], n2z[i], n3[i], n2[i]) @ matFAI1(n2z[i], d2, k0[i]) \
        @ mMATp(n2z[i], n1z, n2[i], n1)
    # p偏振传输矩阵
    rsML1[i] = -matTs[i, 1, 0] / matTs[i, 1, 1]    # s偏振反射系数计算
    tsML1[i] = matTs[i, 0, 0] - matTs[i, 0, 1] * matTs[i, 1, 0] / matTs[i, 1, 1]  # s偏振透射系数计算
    rpML1[i] = -matTp[i, 1, 0] / matTp[i, 1, 1]    # p偏振反射系数计算
    tpML1[i] = matTp[i, 0, 0] - matTp[i, 0, 1] * matTp[i, 1, 0] / matTp[i, 1, 1]  # p偏振透射系数计算

RsML1 = abs(rsML1)**2   # s偏振反射率（多层模型A）
RpML1 = abs(rpML1)**2   # p偏振反射率（多层模型A）
TsML1 = abs(tsML1)**2   # s偏振透射率（多层模型A）
TpML1 = abs(tpML1)**2   # p偏振透射率（多层模型A）

############ 多层B模型计算 ############

n1 = 1
nA = 1
n2 = zeros(NumWLx, dtype=complex)
n3 = zeros(NumWLx, dtype=complex)
n4 = zeros(NumWLx, dtype=complex)
n5 = zeros(NumWLx, dtype=complex)
n6 = zeros(NumWLx, dtype=complex)
n7 = zeros(NumWLx, dtype=complex)
n8 = zeros(NumWLx, dtype=complex)
n9 = zeros(NumWLx, dtype=complex)
d2 = d4 = d6 = d8 = 10
d3 = d5 = d7 = d9 = 10

for i in range(NumWLx):
    n2[i] = n4[i] = n6[i] = n8[i] = func_nTiO2(WLx[i])
    n3[i] = n5[i] = n7[i] = n9[i] = func_nAg(WLx[i])

s1 = sin(t1)
c1 = cos(t1)
s2, s3, s4, s5, s6, s7, s8, s9, sA = n1 / n2 * s1, n1 / n3 * s1, n1 / n4 * s1, n1 / n5 * s1, n1 / n6 * s1, n1 / n7 * s1, n1 / n8 * s1, n1 / n9 * s1, n1 / nA * s1
c2, c3, c4, c5, c6, c7, c8, c9, cA = sqrt(1 - s2**2), sqrt(1 - s3**2), sqrt(1 - s4**2), sqrt(1 - s5**2), sqrt(1 - s6**2), sqrt(1 - s7**2), \
    sqrt(1 - s8**2), sqrt(1 - s9**2), sqrt(1 - sA**2),
n1z, n2z, n3z, n4z, n5z, n6z, n7z, n8z, n9z, nAz = n1 * c1, n2 * c2, n3 * c3, n4 * c4, n5 * c5, n6 * c6, n7 * c7, n8 * c8, n9 * c9, nA * cA

matTs = zeros((NumWLx, 2, 2), dtype=complex)   # s偏振传输矩阵初始化
matTp = zeros((NumWLx, 2, 2), dtype=complex)   # p偏振传输矩阵初始化
rsML2 = zeros((NumWLx), dtype=complex)       # rs 初始化
tsML2 = zeros((NumWLx), dtype=complex)       # ts 初始化
rpML2 = zeros((NumWLx), dtype=complex)       # rp 初始化
tpML2 = zeros((NumWLx), dtype=complex)       # tp 初始化

for i in range(NumWLx):

    matTs[i] = mMATs(nAz, n9z[i]) @ matFAI1(n9z[i], d9, k0[i]) @ mMATs(n9z[i], n8z[i]) @ matFAI1(n8z[i], d8, k0[i]) @ mMATs(n8z[i], n7z[i]) \
        @ matFAI1(n7z[i], d7, k0[i]) @ mMATs(n7z[i], n6z[i]) @ matFAI1(n6z[i], d6, k0[i]) @ mMATs(n6z[i], n5z[i]) @ matFAI1(n5z[i], d5, k0[i]) \
        @ mMATs(n5z[i], n4z[i]) @ matFAI1(n4z[i], d4, k0[i]) @ mMATs(n4z[i], n3z[i]) @ matFAI1(n3z[i], d3, k0[i]) @ mMATs(n3z[i], n2z[i]) \
        @ matFAI1(n2z[i], d2, k0[i]) @ mMATs(n2z[i], n1z)
    # s偏振传输矩阵
    matTp[i] = mMATp(nAz, n9z[i], nA, n9[i]) @ matFAI1(n9z[i], d9, k0[i]) @ mMATp(n9z[i], n8z[i], n9[i], n8[i]) @ matFAI1(n8z[i], d8, k0[i]) \
        @ mMATp(n8z[i], n7z[i], n8[i], n7[i]) @ matFAI1(n7z[i], d7, k0[i])
```

## 多层EMA计算程序

209

```
@mMATp(n7z[i],n6z[i],n7[i],n6[i])@matFAI1(n6z[i],d6,k0[i]) \n@mMATp(n6z[i],n5z[i],n6[i],n5[i])@matFAI1(n5z[i],d5,k0[i]) \n@mMATp(n5z[i],n4z[i],n5[i],n4[i])@matFAI1(n4z[i],d4,k0[i]) \n@mMATp(n4z[i],n3z[i],n4[i],n3[i])@matFAI1(n3z[i],d3,k0[i]) \n@mMATp(n3z[i],n2z[i],n3[i],n2[i])@matFAI1(n2z[i],d2,k0[i]) \n@mMATp(n2z[i],n1z,n2[i],n1)
# p偏振传输矩阵
rsML2[i]=-matTs[i,1,0]/matTs[i,1,1]    # s偏振反射系数
tsML2[i]=matTs[i,0,0]-matTs[i,0,1]*matTs[i,1,0]/matTs[i,1,1]
    # s偏振透射系数计算
rpML2[i]=-matTp[i,1,0]/matTp[i,1,1]    # p偏振反射系数
tpML2[i]=matTp[i,0,0]-matTp[i,0,1]*matTp[i,1,0]/matTp[i,1,1]
    # p偏振透射系数计算

RsML2=abs(rsML2)**2    # s偏振反射率（多层模型B）
RpML2=abs(rpML2)**2    # p偏振反射率（多层模型B）
TsML2=abs(tsML2)**2    # s偏振透射率（多层模型B）
TpML2=abs(tpML2)**2    # p偏振透射率（多层模型B）

##### EMA模型计算（各向异性薄膜的3层问题）######

n1=1
n3=1
d2=80

nTiO2=zeros((NumWLx),dtype=complex)
nAg=zeros((NumWLx),dtype=complex)

for i in range(NumWLx):
    nTiO2[i]=func_nTiO2(WLx[i])
    nAg[i]=func_nAg(WLx[i])

epx=0.5*(nTiO2**2 + nAg**2)
epz=2*(nTiO2**2)*(nAg**2)/((nTiO2**2)+(nAg**2))

no=sqrt(epx)
ne=sqrt(epz)

s1 = sin(t1)
c1 = cos(t1)
kappa=n1*s1
s3 = n1/n3*s1
c3 = sqrt(1-s3**2)

n1z=n1*c1
n3z=n3*c3

n2oz=sqrt(no**2-kappa**2)
n2ez=(no/ne)*sqrt(ne**2-kappa**2)
n2eEff=sqrt(kappa**2+n2ez**2)

matT=zeros((NumWLx,4,4),dtype=complex)  # s偏振传输矩阵初始化
rsEMA=zeros((NumWLx),dtype=complex)     # rs初始化
tsEMA=zeros((NumWLx),dtype=complex)     # ts初始化
rpEMA=zeros((NumWLx),dtype=complex)     # rp初始化
tpEMA=zeros((NumWLx),dtype=complex)     # tp初始化

for i in range(NumWLx):
    matT[i]=matPI3inv(n3,n3z)@matPI2(n2ez[i],n2eEff[i],n2oz[i])
        @matFAI2(k0[i],n2ez[i],n2oz[i],d2)@matPI2inv(n2ez[i],
        n2eEff[i],n2oz[i])@matPI1(n1,n1z)
    rsEMA[i]=-matT[i,3,2]/matT[i,3,3]
    tsEMA[i]=matT[i,2,2]-matT[i,2,3]*matT[i,3,2]/matT[i,3,3]
    rpEMA[i]=-matT[i,1,0]/matT[i,1,1]
    tpEMA[i]=matT[i,0,0]-matT[i,0,1]*matT[i,1,0]/matT[i,1,1]

RsEMA=abs(rsEMA)**2       # s偏振反射率（EMA模型）
RpEMA=abs(rpEMA)**2       # p偏振反射率（EMA模型）
TsEMA=abs(tsEMA)**2       # s偏振透射率（EMA模型）
TpEMA=abs(tpEMA)**2       # p偏振透射率（EMA模型）

############### 绘图 ###############

plt.figure(figsize=(8,6))
plot(WLx,RsML1, label="RsML1",linewidth = 3.0, color='black')
plot(WLx,RsML2, label="RsML2",linewidth = 3.0, color='gray')
plot(WLx,RsEMA, label="RsEMA",linewidth = 3.0, color='black',
    linestyle='dashed')
xlabel(r"波长(nm)",fontsize=22)
ylabel(r"反射率",fontsize=22)
title("",fontsize=22)
grid(True)
axis([300,1000,0,1.1])
legend(fontsize=20,loc='lower right')
plt.tick_params(labelsize=20)
tight_layout()
show()

plt.figure(figsize=(8,6))
plot(WLx,RpML1, label="RpML1",linewidth = 3.0, color='black')
plot(WLx,RpML2, label="RpML2",linewidth = 3.0, color='gray')
plot(WLx,RpEMA, label="RpEMA",linewidth = 3.0, color='black',
    linestyle='dashed')
xlabel(r"波长(nm)",fontsize=22)
ylabel(r"反射率",fontsize=22)
title("",fontsize=22)
grid(True)
axis([300,1000,0,1.1])
legend(fontsize=20,loc='lower right')
plt.tick_params(labelsize=20)
tight_layout()
show()

plt.figure(figsize=(8,6))
plot(WLx,TsML1, label="TsML1",linewidth = 3.0, color='black')
plot(WLx,TsML2, label="TsML2",linewidth = 3.0, color='gray')
plot(WLx,TsEMA, label="TsEMA",linewidth = 3.0, color='black',
    linestyle='dashed')
xlabel(r"波长(nm)",fontsize=22)
ylabel(r"透射率",fontsize=22)
title("",fontsize=22)
grid(True)
axis([300,1000,0,1.1])
legend(fontsize=20,loc='lower right')
plt.tick_params(labelsize=20)
tight_layout()
show()

plt.figure(figsize=(8,6))
plot(WLx,TpML1, label="TpML1",linewidth = 3.0, color='black')
plot(WLx,TpML2, label="TpML2",linewidth = 3.0, color='gray')
plot(WLx,TpEMA, label="TpEMA",linewidth = 3.0, color='black',
    linestyle='dashed')
xlabel(r"波长(nm)",fontsize=22)
ylabel(r"透射率",fontsize=22)
title("",fontsize=22)
grid(True)
axis([300,1000,0,1.1])
legend(fontsize=20,loc='lower right')
plt.tick_params(labelsize=20)
tight_layout()
show()
```

### 8.3 双球体的光学响应

程序 A.3 (Bisphere.py)

```
import scipy as sp
import scipy.special
import matplotlib as mpl
import matplotlib.pyplot as plt
import math
from scipy import pi,sin,cos,tan,arcsin,exp,linspace,arange,sqrt
    ,zeros,array,matrix,asmatrix,real,imag,interpolate
from matplotlib.pyplot import plot,show,xlabel,ylabel,title,
    legend,grid, axis,tight_layout
from scipy.special import spherical_jn,spherical_yn, factorial
from RI import WLx, epAg, epAu, RIAu, RIAg

def kjo(k):
    return math.factorial(k)

def perpendi(k,j,r0,ep1,ep2,ep3):
    return ((ep1-ep3)*k*kjo(k+j))/(((k+1)*ep1+k*ep3)*kjo(k)*kjo(j)*(2*r0)**(k+j+1))

def paralleldi(k,j,r0,ep1,ep2,ep3):
    return -((ep1-ep3)*k*kjo(k+j))/(((k+1)*ep1+k*ep3)*kjo(k+1)*kjo(j-1)*(2*r0)**(k+j+1))

def uhen(ep1,ep2,ep3):
    return (ep1-ep3)/(2*ep1+ep3)

k0=2*pi/WLx  # 真空波数
qq=15  # 多极子阶数
r=50  # 球体半径
gap=1/2 # 间隙的一半
d=gap+r  # d参数
r0=d/r  # r0参数

alpha_A=zeros(NumWLx, dtype=complex)  # A初始化
alpha_B=zeros(NumWLx, dtype=complex)  # B初始化

ep1=zeros(NumWLx, dtype=complex)
ep2=zeros(NumWLx, dtype=complex)
ep3=zeros(NumWLx, dtype=complex)
al=zeros([NumWLx,qq,qq], dtype=complex)
bl=zeros([NumWLx,qq,qq], dtype=complex)
fl=zeros([NumWLx,qq], dtype=complex)
Xal=zeros([NumWLx,qq], dtype=complex)
Xbl=zeros([NumWLx,qq], dtype=complex)
a11l=zeros([NumWLx,qq], dtype=complex)
b11l=zeros([NumWLx,qq], dtype=complex)

for i in range(NumWLx):
    ep1[i]=1                    # 环境介电常数
    ep2[i]=RI.epAu[i]   # 球体介电常数
    ep3[i]=RI.epAu[i]   # 基底介电常数
    for k in range(qq):  # A系数
        for j in range(qq):
            if k==j:
                al[i,k,j]=1+perpendi(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])
            else:
                al[i,k,j]=perpendi(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])

    for k in range(qq):          # B系数
        for j in range(qq):
            if k==j:
                bl[i,k,j]=1+paralleldi(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])
            else:
                bl[i,k,j]=paralleldi(k+1,j+1,r0,ep1[i],ep2[i],ep3[i])

for k in range(qq):
    if k==0:
        fl[i,k]=uhen(ep1[i],ep2[i],ep3[i])
    else:
        fl[i,k]=0

Xal[i]=sp.linalg.solve(al[i],fl[i])  # 求解联立方程（A系数）
Xbl[i]=sp.linalg.solve(bl[i],fl[i])  # 求解联立方程（B系数）

alpha_A[i]=-4*pi*r**3*ep1[i]*Xal[i,0]  # 极化率（A系数）
alpha_B[i]=-4*pi*r**3*ep1[i]*Xbl[i,0]  # 极化率（B系数）

Csca_A = k0**4/(6*pi)*abs(alpha_A)**2  # 散射截面（A系数）
Csca_B = k0**4/(6*pi)*abs(alpha_B)**2  # 散射截面（B系数）
Cabs_A = k0*imag(alpha_A)              # 吸收截面（A系数）
Cabs_B = k0*imag(alpha_B)              # 吸收截面（B系数）

Qsca_A = Csca_A / (2* (r**2) * pi) # 散射效率（A系数）
Qabs_A = Cabs_A / (2* (r**2) * pi) # 吸收效率（A系数）
Qsca_B = Csca_B / ((r**2) * pi) # 散射效率（B系数）
Qabs_B = Cabs_B / ((r**2) * pi) # 吸收效率（B系数）

plt.figure(figsize=(8,6))
plot(WLx,Qsca_A, label=r"$Q_{\rm sca}$",linewidth = 3.0, color='black')
plot(WLx,Qabs_A, label=r"$Q_{\rm abs}$",linewidth = 3.0, color='gray')
axis([400,700,0,12])
#xlabel("波长 (nm)",fontsize=22)
#ylabel("效率",fontsize=22)
plt.tick_params(labelsize=20)
#legend(fontsize=20,loc='upper left')
tight_layout()
show()

plt.figure(figsize=(8,6))
plot(WLx,Qsca_B, label=r"$Q_{\rm sca}$",linewidth = 3.0, color='black')
plot(WLx,Qabs_B, label=r"$Q_{\rm abs}$",linewidth = 3.0, color='gray')
axis([400,700,0,4])
#xlabel("波长 (nm)",fontsize=12)
#ylabel("效率",fontsize=12)
plt.tick_params(labelsize=20)
#legend(fontsize=20,loc='upper right')
tight_layout()
show()
```

### 8.4 截断球体的光学响应

程序 A.4 (truncated.py)

```python
import scipy as sp
import scipy.special
import math
import matplotlib as mpl
import matplotlib.pyplot as plt

from scipy import pi, sin, cos, tan, arcsin, exp, linspace, arange, sqrt, zeros, array, matrix, asmatrix, real, imag, interpolate, integrate
from matplotlib.pyplot import plot, show, xlabel, ylabel, title, legend, grid, axis, tight_layout
from scipy.special import spherical_jn, spherical_yn, factorial, lpmv, eval_legendre
from RI import WLx, NumWLx, epAg, epAu, RIAu, RIAg

def kjo(k):
    return math.factorial(k)

def perpen(k, j, r0, ep1, ep2, ep3):
    return ((ep2 - ep1) * (ep1 - ep3) * k * kjo(k + j)) / ((ep2 + ep1) * ((k + 1) * ep1 + k * ep3) * kjo(k) * kjo(j) * (2 * r0) ** (k + j + 1))

def parallel(k, j, r0, ep1, ep2, ep3):
    return ((ep2 - ep1) * (ep1 - ep3) * k * kjo(k + j)) / ((ep2 + ep1) * ((k + 1) * ep1 + k * ep3) * kjo(k + 1) * kjo(j - 1) * (2 * r0) ** (k + j + 1))

def uhen(ep1, ep2, ep3):
    return (ep1 - ep3) / (2 * ep1 + ep3)

def funcIMG(r, r0, t):
    return r * r - 4 * r * r0 * t + 4 * r0 * r0

def funcIMG2(r0, t):
    return 1 + 4 * r0 * r0 - 4 * r0 * t

def funcV(m, j, r, t, r0):
    return funcIMG(r, r0, t) ** (-(j + 1) / 2) * lpmv(m, j, (r * t - 2 * r0) * funcIMG(r, r0, t) ** (-1 / 2))

def funcV2(m, j, t, r0):
    return funcIMG2(r0, t) ** (-0.5 * (3 + j)) * (-(1 + j) * funcIMG2(r0, t) * lpmv(m, j, (t - 2 * r0) / sqrt(funcIMG2(r0, t))) - 2 * (1 + j - m) * r0 * sqrt(funcIMG2(r0, t)) * lpmv(m, j + 1, (t - 2 * r0) / sqrt(funcIMG2(r0, t))))

def funcW(m, j, r, t, r0):
    return funcIMG(r, r0, t) ** (j / 2) * lpmv(m, j, (r * t - 2 * r0) * funcIMG(r, r0, t) ** (-1 / 2))

def funcW2(m, j, t, r0):
    return funcIMG2(r0, t) ** (j / 2 - 1) * ((j - 4 * j * r0 * r0 + 2 * r0 * (t - 2 * r0)) * lpmv(m, j, (t - 2 * r0) / sqrt(funcIMG2(r0, t))) - 2 * (1 + j - m) * r0 * sqrt(funcIMG2(r0, t)) * lpmv(m, j + 1, (t - 2 * r0) / sqrt(funcIMG2(r0, t))))

qq = 11  # 多极子的阶数
theta_a = 90  # theta_a = 180 - theta_sh   球体: 0deg
# 半球体: 90 deg
theta_a = theta_a * pi / 180
r0 = cos(theta_a)
rr = 25  # 半径

k0 = 2 * pi / WLx

ep1 = zeros(NumWLx, dtype=complex)
ep2 = zeros(NumWLx, dtype=complex)
ep3 = zeros(NumWLx, dtype=complex)
ep4 = zeros(NumWLx, dtype=complex)

matrixCinteg = zeros([qq, qq], dtype=float)
matrixDinteg = zeros([qq, qq], dtype=float)
matrixEinteg = zeros([qq], dtype=float)
matrixFinteg = zeros([qq, qq], dtype=float)
matrixGinteg = zeros([qq, qq], dtype=float)
matrixHinteg = zeros([qq, qq], dtype=float)
matrixJinteg = zeros([qq, qq], dtype=float)
matrixKinteg = zeros([qq, qq], dtype=float)
matrixLinteg = zeros([qq, qq], dtype=float)
matrixMinteg = zeros([qq, qq], dtype=float)
matrixNinteg = zeros([qq, qq], dtype=float)
matrixPinteg = zeros([qq], dtype=float)

matrixClist = zeros([NumWLx, qq, qq], dtype=complex)
matrixDlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixElist = zeros([NumWLx, qq], dtype=complex)
matrixFlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixGlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixHlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixJlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixKlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixLlist = zeros([NumWLx, qq], dtype=complex)
matrixMlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixNlist = zeros([NumWLx, qq, qq], dtype=complex)
matrixPlist = zeros([NumWLx, qq], dtype=complex)

matrixRA = zeros([NumWLx, 2 * qq, 2 * qq], dtype=complex)
matrixRB = zeros([NumWLx, 2 * qq, 2 * qq], dtype=complex)
matrixQA = zeros([NumWLx, 2 * qq], dtype=complex)
matrixQB = zeros([NumWLx, 2 * qq], dtype=complex)
vectorA = zeros([NumWLx, 2 * qq], dtype=complex)
vectorB = zeros([NumWLx, 2 * qq], dtype=complex)
alpha_A = zeros([NumWLx], dtype=complex)
alpha_B = zeros([NumWLx], dtype=complex)

ep1 = 1
ep2 = ep4 = 1.5 ** 2
ep3 = epAu

for k in range(qq):
    matrixEinteg[k], dummy = integrate.quad(lambda t: lpmv(0, k + 1, t) * (t - r0), -1, r0)
    matrixPinteg[k], dummy = integrate.quad(lambda t: lpmv(1, k + 1, t) * lpmv(1, 1, t), -1, r0)

    for j in range(qq):
        matrixCinteg[k, j], dummy = integrate.quad(lambda t: lpmv(0, k + 1, t) * (lpmv(0, j + 1, t) - (-1) ** (j + 1) * funcV(0, j + 1, 1, t, r0)), -1, r0)
        matrixDinteg[k, j], dummy = integrate.quad(lambda t: lpmv(0, k + 1, t) * (lpmv(0, j + 1, t) - (-1) ** (j + 1) * funcW(0, j + 1, 1, t, r0)), -1, r0)
        matrixFinteg[k, j], dummy = integrate.quad(lambda t: lpmv(0, k + 1, t) * ((j + 2) * lpmv(0, j + 1, t) - (-1) ** (j + 1) * funcV2(0, j + 1, t, r0)), -1, r0)
        matrixGinteg[k, j], dummy = integrate.quad(lambda t: lpmv(0, k + 1, t) * ((j + 1) * lpmv(0, j + 1, t) + (-1) ** (j + 1) * funcW2(0, j + 1, t, r0)), -1, r0)

        matrixJinteg[k, j], dummy = integrate.quad(lambda t: lpmv(1, k + 1, t) * (lpmv(1, j + 1, t) + (-1) ** (j + 1) * funcV(1, j + 1, 1, t, r0)), -1, r0)
        matrixKinteg[k, j], dummy = integrate.quad(lambda t: lpmv(1, k + 1, t) * (lpmv(1, j + 1, t) + (-1) ** (j + 1) * funcW(1, j + 1, 1, t, r0)), -1, r0)
        matrixMinteg[k, j], dummy = integrate.quad(lambda t: lpmv(1, k + 1, t) * ((j + 2) * lpmv(1, j + 1, t) + (-1) ** (j + 1) * funcV2(1, j + 1, t, r0)), -1, r0)
        matrixNinteg[k, j], dummy = integrate.quad(lambda t: lpmv(1, k + 1, t) * ((j + 1) * lpmv(1, j + 1, t) - (-1) ** (j + 1) * funcW2(1, j + 1, t, r0)), -1, r0)

for i in range(NumWLx):
    for k in range(qq):
        for j in range(qq):
            if k == j:
                matrixClist[i, k, j] = 4 * ep1 / ((ep1 + ep2) * (2 * (k + 1) + 1)) - (ep1 - ep2) / (ep1 + ep2) * matrixCinteg[k, j]
            else:
                matrixClist[i, k, j] = -(ep1 - ep2) / (ep1 + ep2) * matrixCinteg[k, j]

    for k in range(qq):
        for j in range(qq):
            if k == j:
                matrixDlist[i, k, j] = -4 * ep3[i] / ((ep3[i] + ep4) * (2 * (k + 1) + 1)) + (ep3[i] - ep4) / (ep3[i] + ep4) * matrixDinteg[k, j]
            else:
                matrixDlist[i, k, j] = (ep3[i] - ep4) / (ep3[i] + ep4) * matrixDinteg[k, j]

    for k in range(qq):
        if k == 0:
            matrixElist[i, k] = -2 * ep1 / (3 * ep2) - (1 - ep1 / ep2) * matrixEinteg[k]
        else:
            matrixElist[i, k] = -(1 - ep1 / ep2) * matrixEinteg[k]

    for k in range(qq):
        for j in range(qq):
            if k == j:
                matrixFlist[i, k, j] = -4 * ep1 * ep2 * (k + 2) / ((ep1 + ep2) * (2 * (k + 1) + 1)) - (ep1 * (ep1 - ep2)) / (ep1 + ep2) * matrixFinteg[k, j]
            else:
                matrixFlist[i, k, j] = -(ep1 * (ep1 - ep2)) / (ep1 + ep2) * matrixFinteg[k, j]

    for k in range(qq):
        for j in range(qq):
            if k == j:
                matrixGlist[i, k, j] = -4 * ep3[i] * ep4 * (k + 1) / ((ep3[i] + ep4) * (2 * (k + 1) + 1)) - (ep3[i] * (ep3[i] - ep4)) / (ep3[i] + ep4) * matrixGinteg[k, j]
            else:
                matrixGlist[i, k, j] = -(ep3[i] * (ep3[i] - ep4)) / (ep3[i] + ep4) * matrixGinteg[k, j]

    for k in range(qq):
        if k == 0:
            matrixHlist[i, k] = -2 * ep1 / 3
        else:
            matrixHlist[i, k] = 0

    for k in range(qq):
        for j in range(qq):
            if k == j:
                matrixJlist[i, k, j] = 4 * ep1 * (k + 1) * (k + 2) / ((ep1 + ep2) * (2 * (k + 1) + 1)) - (ep1 - ep2) / (ep1 + ep2) * matrixJinteg[k, j]
            else:
                matrixJlist[i, k, j] = -(ep1 - ep2) / (ep1 + ep2) * matrixJinteg[k, j]

    for k in range(qq):
        for j in range(qq):
            if k == j:
                matrixKlist[i, k, j] = -4 * ep3[i] * (k + 1) * (k + 2) / ((ep3[i] + ep4) * (2 * (k + 1) + 1)) + (ep3[i] - ep4) / (ep3[i] + ep4) * matrixKinteg[k, j]
            else:
                matrixKlist[i, k, j] = (ep3[i] - ep4) / (ep3[i] + ep4) * matrixKinteg[k, j]

    for k in range(qq):
        if k == 0:
            matrixLlist[i, k] = -4 / 3
        else:
            matrixLlist[i, k] = 0
```

168
169     for k in range(qq):
170         for j in range(qq):
171             if k==j:
172                 matrixMlist[i,k,j]=-4*ep1*ep2*(k+1)*(k+2)**2/((ep1+ep2)*(2*(k+1)+1))-(ep1*(ep1-ep2))/(ep1+ep2)*matrixMinteg[k,j]
173             else:
174                 matrixMlist[i,k,j]=-(ep1*(ep1-ep2))/(ep1+ep2)*matrixMinteg[k,j]
175
176     for k in range(qq):
177         for j in range(qq):
178             if k==j:
179                 matrixNlist[i,k,j]=-4*ep3[i]*ep4*(k+1)**2*(k+2)/((ep3[i]+ep4)*(2*(k+1)+1))-(ep3[i]*(ep3[i]-ep4))/(ep3[i]+ep4)*matrixNinteg[k,j]
180             else:
181                 matrixNlist[i,k,j]=-(ep3[i]*(ep3[i]-ep4))/(ep3[i]+ep4)*matrixNinteg[k,j]
182
183     for k in range(qq):
184         if k==0:
185             matrixPlist[i,k]=-4*ep2/3-(ep1-ep2)*matrixPinteg[k]
186         else:
187             matrixPlist[i,k]=-(ep1-ep2)*matrixPinteg[k]
188
189 for i in range(NumWLx):
190     for k in range(qq):
191         for j in range(qq):
192             matrixRA[i,k,j]=matrixClist[i,k,j]
193             matrixRA[i,k,j+qq]=matrixDlist[i,k,j]
194             matrixRA[i,k+qq,j]=matrixFlist[i,k,j]
195             matrixRA[i,k+qq,j+qq]=matrixGlist[i,k,j]
196
197 for i in range(NumWLx):
198     for k in range(qq):
199         matrixQA[i,k]=matrixElist[i,k]
200         matrixQA[i,k+qq]=matrixHlist[i,k]
201
202 for i in range(NumWLx):
203     for k in range(qq):
204         for j in range(qq):
205             matrixRB[i,k,j]=matrixJlist[i,k,j]
206             matrixRB[i,k,j+qq]=matrixKlist[i,k,j]
207             matrixRB[i,k+qq,j]=matrixMlist[i,k,j]
208             matrixRB[i,k+qq,j+qq]=matrixNlist[i,k,j]
209
210 for i in range(NumWLx):
211     for k in range(qq):
212         matrixQB[i,k]=matrixLlist[i,k]
213         matrixQB[i,k+qq]=matrixPlist[i,k]
214
215 for i in range(NumWLx):
216     vectorA[i]=sp.linalg.solve(matrixRA[i],matrixQA[i])
217     vectorB[i]=sp.linalg.solve(matrixRB[i],matrixQB[i])
218
219     alpha_A[i]=-4*pi*rr**3*ep1*vectorA[i,0]
220     alpha_B[i]=-4*pi*rr**3*ep1*vectorB[i,0]
221
222 alpha_A_Re = real(alpha_A)
223 alpha_B_Re = real(alpha_B)
224 alpha_A_Im = imag(alpha_A)
225 alpha_B_Im = imag(alpha_B)
226 alpha_A_Abs = abs(alpha_A)
227 alpha_B_Abs = abs(alpha_B)
228
229 Csca_A = k0**4 / (6*pi) * abs(alpha_A)**2
230 Csca_B = k0**4 / (6*pi) * abs(alpha_B)**2
231 Cabs_A = k0 * imag(alpha_A)
232 Cabs_B = k0 * imag(alpha_B)
233
234 crossA = rr**2 * ((pi - theta_a) + 0.5 * sin(2 * theta_a))
235 crossB = rr**2 * pi
236
237 Qsca_A = Csca_A / crossA
238 Qabs_A = Cabs_A / crossA
239 Qsca_B = Csca_B / crossB
240 Qabs_B = Cabs_B / crossB
241
242 plt.figure(figsize=(8,6))
243 plot(WLx,Qabs_A, label=r"$Q_{\rm abs}^{z}$",linewidth = 3.0,
244       color='black')
245 plot(WLx,Qabs_B, label=r"$Q_{\rm abs}^{||}$",linewidth = 3.0,
246       color='gray')
247 axis([400,800,0,5])
248 xlabel("wavelength (nm)",fontsize=22)
249 ylabel("efficiency",fontsize=25)
250 plt.tick_params(labelsize=20)  # scale fontsize=18pt
251 legend(fontsize=20,loc='upper right')
252 tight_layout()
253 show()

## 8.5  RCWA 程序

程序 A.5 (RCWA.py)

```
import scipy.interpolate, scipy.special, scipy.linalg
import math
import cmath
import numpy as np
import matplotlib.pyplot as plt

def Rcwa1d(pol, lambda0, kx0, period, layer, norder):
    """ 一维二元光栅的 RCWA
    pol: 偏振，'p' 或 's'
    lambda0: 入射波波长 (μm)
    kx0: 入射波的面内波数 (1/μm)
    period: 周期 (μm)
    layer: 层结构
    norder: 最大衍射级次 (对于 ±m 级次为 2m+1) """

    nlayer = len(layer) # 包括入射空间和出射空间在内的层数
    depth = np.zeros(nlayer) # 每层的厚度
    metal = np.array([False]*nlayer) # 如果至少一种介质的介电常数具有虚部，则为 True
    maxsect = max([len(v) for v in layer])//2 # 构成 1 个周期的最大元素数
    nsect = np.zeros(nlayer, dtype=int) # 构成 1 个周期的元素数
    refra = np.zeros((nlayer, maxsect)) # 元素的（复）折射率
    filfac = np.zeros((nlayer, maxsect)) # 归一化到周期的元素宽度

    for j in range(nlayer): # 从层中检索参数
        nsect[j] = len(layer[j])//2
        nsect[0] = 1
        nsect[nlayer-1] = 1
        depth[j] = layer[j][0]
        for i in range(nsect[j]):
            refra[j][i] = layer[j][i*2+1]
            if abs(refra[j][i].imag) > 1e-100:
                metal[j] = True
            filfac[j][i] = layer[j][i*2+2]
        filfac[0][0] = 1.
        filfac[nlayer-1][0] = 1.

    k0 = 2.0*math.pi/lambda0 # 真空中的波数
    kc = k0*refra[nlayer-1][0] # 入射空间中的波数
    ks = k0*refra[0][0] # 出射空间中的波数

    nmax = (norder-1)/2 # 最大衍射级次
    I = np.arange(-nmax, nmax+1) # 衍射级次数组

    Zm = np.zeros([norder, norder]) # 零矩阵
    p = norder//2 # 零级在矩阵中的位置
    Eye = np.eye(norder) # 单位矩阵
    M = norder-1 # 介电常数傅里叶级数的最大阶数

    K = 2.0*math.pi/period # 光栅矢量
    kx = kx0+I*K # 衍射波的面内波数

    kzc = np.sqrt((kc**2-kx**2).astype(np.complex))
    # 入射空间中衍射波波数的法向分量
    np.where((kzc.real+ kzc.imag)>0, kzc, -kzc) # 符号修正

    kzs = np.sqrt((ks**2-kx**2).astype(np.complex))
    # 出射空间中衍射波波数的法向分量
    if metal[0]:
        np.where((kzs.imag)>0, kzs, -kzs) # 符号修正
    else:
        np.where((kzs.real+ kzs.imag)>0, kzs, -kzs) # 符号修正

    Kx = np.diag(kx)/k0 # 衍射波面内波数的对角矩阵
    Kzc = np.diag(kzc)/k0
    # 入射空间中衍射波波数法向分量的对角矩阵
    Kzs = np.diag(kzs)/k0
    # 出射空间中衍射波波数法向分量的对角矩阵

    EpsilonX = np.zeros([nlayer, norder, norder], dtype=np.complex)
    # 介电常数傅里叶系数的 Toeplitz 矩阵
    AlphaX = np.zeros([nlayer, norder, norder], dtype=np.complex)
    # 介电常数倒数的傅里叶系数的 Toeplitz 矩阵

    for kk in range(0, nlayer):
        if nsect[kk] > 1:
            vX = np.zeros(M*2+1) # 介电常数傅里叶系数的数组
            ivX = np.zeros(M*2+1) # 介电常数倒数的傅里叶系数的数组

            for jj in range(0, nsect[kk]): # 计算傅里叶系数
                disp = np.sum(filfac[kk][0:jj+1])-filfac[kk][jj]/2.0
                epsX = refra[kk][jj]**2 # 介电常数
                asinc = filfac[kk][jj]*np.sinc(filfac[kk][jj]* np.arange(1, M+ 1))
                vm = epsX*asinc[::-1]
                v0 = np.array([epsX*filfac[kk][jj]])
                vp = epsX*asinc
                vX = vX+ np.concatenate((vm, v0, vp)) \
                    * np.exp(-1j*2*math.pi*disp*np.arange(-M, M +1))

                ivm = 1/epsX* asinc[::-1]
                iv0 = np.array([1/epsX*filfac[kk][jj]])
                ivp = 1/epsX* asinc
                ivX = ivX+np.concatenate((ivm, iv0, ivp)) \
                    * np.exp(-1j*2*math.pi*disp*np.arange(-M, M +1))

            EpsilonX[kk, :, :] = scipy.linalg.toeplitz(vX[norder -1: 2*norder-1], \
                vX[norder-1::-1]) # 生成介电常数傅里叶系数的 Toeplitz 矩阵
            AlphaX[kk, :, :] = scipy.linalg.toeplitz(ivX[norder -1: 2* norder-1], \

## 附录

```python
98 | ivX[norder-1::-1]) # 生成托普利兹矩阵
99 | else: # 为均匀介质生成托普利兹矩阵
100 | EpsilonX[kk, :, :] = Eye*(refra[kk][0]**2)
101 | AlphaX[kk, :, :] = Eye/(refra[kk][0]**2)
102 |
103 | if pol == "s": # s偏振情况
104 | Rdu = Zm
105 | Rud = Zm
106 | Tuu = Eye
107 | Tdd = Eye
108 | for ii in range(0, nlayer):
109 | epsr = refra[ii][0]**2 # 介电常数
110 | if nsect[ii] > 1:
111 | A = Kx*Kx-EpsilonX[ii, :, :] # 右手边的矩阵
112 | Eigen, W1 = np.linalg.eig(A) # 特征值和
113 | else:
114 | W1 = Eye # 均匀层的特征向量
115 | Eigen = ((kx/k0)**2-epsr).astype(np.complex) #
116 | if ii == 0:
117 | W00 = W1
118 | Q = np.sqrt(-Eigen) # 矩阵Q的对角元素
119 | if metal[ii]:
120 | Q = np.where(Q.imag>0.0, Q, -Q) # 符号修正
121 | else:
122 | Q = np.where((Q.real+ Q.imag)> 0.0, Q, -Q) #
123 | V1 = np.dot(W1, np.diag(Q)) # 公式 5.20
124 | if ii > 0:
125 | Q1 = np.dot(np.linalg.inv(W1), W0) # 公式 5.118
126 | Q2 = np.dot(np.linalg.inv(V1), V0) # 公式 5.118
127 | RudTilde = np.dot(Phip, np.dot(Rud, Phip)) # 公式
128 | TddTilde = np.dot(Tdd, Phip) # 公式 5.111
129 | F = np.dot(Q1, Eye+RudTilde) # 公式 5.116
130 | G = np.dot(Q2, Eye-RudTilde) # 公式 5.117
131 | Tau = np.linalg.inv(F+G) # 公式 5.117
132 | Rud = Eye-2.0* np.dot(G, Tau) # 公式 5.120
133 | Tdd = 2.0*np.dot(TddTilde, Tau) # 公式 5.121
134 | if ii != nlayer-1:
135 | Phip = np.diag(np.exp(1j*k0*Q*depth[ii])) # Φ+ 在
136 | W0 = W1
137 | V0 = V1
138 | Rud = np.dot(np.dot(W1, Rud), np.linalg.inv(W1))
139 | # 公式 5.131 的右手边（除 i 外）
140 | Tdd = np.dot(np.dot(W00, Tdd), np.linalg.inv(W1))
141 | # 公式 5.132 的右手边（除 i 外）
142 | Rs = Rud[:, p] # 公式 5.131
143 | Ts = Tdd[:, p] # 公式 5.132
144 | IR = (np.abs(Rs)**2)*np.real(kzc)/np.real(kzc[p]) #
145 |     反射波的衍射效率
146 | IT = (np.abs(Ts)**2)*np.real(kzs)/np.real(kzc[p]) #
147 |     透射波的衍射效率
148 |
149 | else: # p偏振情况
150 |     Rdu = Zm
151 |     Rud = Zm
152 |     Tuu = Eye
153 |     Tdd = Eye
154 |     for ii in range(0, nlayer):
155 |         epsr = refra[ii][0]**2 # 出射空间的
156 |             介电常数
157 |         if nsect[ii] > 1:
158 |             A = np.dot(Kx, np.dot(np.linalg.inv(EpsilonX[ii,
159 |                 :, :]), Kx)) \
160 |                 - Eye # 公式 5.39 右手边括号内的
161 |                 内容
162 |             Eigen, W1 = np.linalg.eig(np.dot(np.linalg.inv(
163 |                 AlphaX[ii, :, :]), A))
164 |                 # 公式 5.39 右手边矩阵的
165 |                 特征值和特征向量
166 |         else:
167 |             W1 = Eye # 均匀层的特征向量
168 |             Eigen = ((kx/k0)**2-epsr).astype(np.complex) #
169 |                 均匀层的特征值
170 |         if ii == 0:
171 |             W00 = W1
172 |         Q = np.sqrt(-Eigen) # 公式 5.39 中矩阵 Q 的
173 |             对角元素
174 |         if metal[ii]:
175 |             Q = np.where(Q.imag>0.0, Q, -Q) # 符号
176 |                 修正
177 |         else:
178 |             Q = np.where((Q.real+Q.imag)>0.0, Q, -Q) #
179 |                 符号修正
180 |         if nsect[ii] > 1:
181 |             V1 = np.dot(np.dot(AlphaX[ii, :, :], W1), np.diag
182 |                 (Q)) # 公式 5.47
183 |         else:
184 |             V1 = np.diag(Q)/epsr # 公式 5.47
185 |         if ii > 0:
186 |             Q1 = np.dot(np.linalg.inv(W1), W0) # 公式 5.118
187 |             Q2 = np.dot(np.linalg.inv(V1), V0) # 公式 5.118
188 |             RudTilde = np.dot(np.dot(Phip, Rud), Phip) # 公式
189 |                 5.110
190 |             TddTilde = np.dot(Tdd, Phip) # 公式 5.111
191 |             F = np.dot(Q1, (Eye+RudTilde)) # 公式 5.116
192 |             G = np.dot(Q2, (Eye-RudTilde)) # 公式 5.117
193 |             Tau = 2.0*np.linalg.inv(F+G) # 公式 5.117
194 |             Rud = Eye-np.dot(G, Tau) # 公式 5.120
195 |             Tdd = np.dot(TddTilde, Tau) # 公式 5.121
196 |         if ii != nlayer-1:
197 |             Phip = np.diag(np.exp(1j*k0*Q*depth[ii])) # Φ+ 在
198 |                 公式 5.25 中
199 |             W0 = W1
200 |             V0 = V1
201 |         Rud = np.dot(np.dot(W1, Rud), np.linalg.inv(W1))
202 |             # 公式 5.131 的右手边（除 i 外）
203 |         Tdd = np.dot(np.dot(W00, Tdd), np.linalg.inv(W1))
204 |             # 公式 5.132 的右手边（除 i 外）
205 |         Rp = Rud[:, p] # 公式 5.131
206 |         Tp = Tdd[:, p] # 公式 5.132
207 |         IR = (np.abs(Rp)**2)*np.real(kzc)/np.real(kzc[p]) #
208 |             反射波的衍射效率
209 |         IT = (np.abs(Tp)**2)*np.real(kzs/refra[0][0]**2) \
210 |             /np.real(kzc[p]/refra[nlayer-1][0]**2) # 透射
211 |             波的衍射效率
212 |     return IR, IT
213 |
214 | if __name__ == "__main__":
215 |     layer = ((0, 1.5, 1.0), (0.25, 1.5, 1/2, 1.0, 1/3, 1.5, 1/6),
216 |         (0.25, 1.5, 1/3, 1.0, 2/3), (0, 1.0, 1.0)) # 层
217 |             结构
218 |     pitch = 1. # 周期 (μm)
219 |     norder = 21 # 考虑的衍射级次 (2m+1)
220 |     disporer = range(-2,3) # 要显示的衍射级次
221 |             (2m+1)
222 |     angle = 30*math.pi/180 # 入射角 (rad)
223 |     wl_start = 0.5+1e-10 # 起始波长 (μm)
224 |     wl_end = 1.5 # 结束波长 (μm)
225 |     wl = np.linspace(wl_start, wl_end, 200) # 波长
226 |             数组
227 |     imax = len(wl)
228 |     ir = np.zeros([imax, norder]) # 存储反射波衍射
229 |             效率的数组
230 |     it = np.zeros([imax, norder]) # 存储透射波衍射
231 |             效率的数组
232 |     for i in range(0, imax):
233 |         ir[i,:], it[i,:] = Rcwa1d('p', wl[i], 2*math.pi*math.sin(
234 |             angle)/wl[i], \
235 |             pitch, layer, norder) # 调用 RCWA 函数
236 |
237 |     plt.figure(1) # 显示透射波的衍射效率
238 |             效率
239 |     lines= ('solid', 'dashed', 'dashdot', 'dotted', 'solid')
240 |     for m in disporer:
241 |         plt.plot(wl, it[:, m+norder//2], label="m = {0}".format(
242 |             m), \
243 |             linewidth=3, linestyle=lines[m-disporer[0]])
244 |     plt.xlim(wl_start, wl_end)
245 |     plt.xlabel('波长 (μm)', fontsize=16)
246 |     plt.ylabel('透射率', fontsize=16)
247 |     plt.legend(loc='center', frameon=False, fontsize=16)
248 |
249 |     plt.figure(2) # 显示反射波的衍射效率
250 |             效率
251 |     for m in disporer:
252 |         plt.plot(wl, ir[:, m+norder//2], label="m = {0}".format(
253 |             m), \
254 |             linewidth=3, linestyle=lines[m-disporer[0]])
255 |     plt.xlim(wl_start, wl_end)
256 |     plt.xlabel('波长 (μm)', fontsize=16)
257 |     plt.ylabel('反射率', fontsize=16)
258 |     plt.legend(loc='center', frameon=False, fontsize=16)
259 |
260 |     plt.show()
```

### 8.6 FDTD 程序

程序 A.6.1 (runfdtd.py)

```python
1  import time
2  from collections import namedtuple
3  from fdtd import *
4  
5  if __name__ == "__main__":
6  
7      regionx = 200.0e-9  # 物体区域
8      regiony = 200.0e-9  # 物体区域
9      regionz = 200.0e-9  # 物体区域
10     dxtarget = 2.5e-9  # dx [m]
11     dytarget = 2.5e-9  # dy [m]
12     dztarget = 2.5e-9  # dz [m]
13 
14     source = 'dipole'  # '偶极子' 或 '平面波' 波源
15     pulse = 'pulse'  # '脉冲' 或 '连续波' 源
16 
17     lambda0 = 0.561e-6  # 真空中的中心波长 [m]
18     courantfac = 0.98  # 库朗因子
19     mt = 2**15  # 迭代次数，必须是2的整数次幂
20     mfft = 2**9  # FFT的采样点数，必须是2的整数次幂
21     extrapol = 4  # FFT前的零填充因子
22 
23     msf = 3  # 散射场区域的宽度 (>=3)
24     mpml = 8  # 完美匹配层的数量
25     kappamax = 100.0  # CFS-CPML 参数
26     amax = 10.0  # CFS-CPML 参数
27     mpow = 3  # CFS-CPML 参数
28 
29     r1 = 25.0e-9  # 内球体的半径
30     Obj = namedtuple('Obj', ('shape', 'material', 'position', 'size'))
31     objs = (
32         Obj('background', 'vacuum', 0, 0),
33         Obj('substrate', 'SiO2', (0, 0, r1), 0),
34         Obj('sphere', 'Au', (0, 0, 0), r1)
35         )
36 
37     Dipole = namedtuple('Dipole', ('pol', 'phase', 'x', 'y', 'z'))
```

## 程序A.6.2 (fdtd.py)

```python
import sys
import math
import os
import numpy as np
from preprocess import *

class Fdtd(Preprocess):

    def sweep(self):
        """ Time development with CFS-PML and ADE """

        self.save_idv()
        numt = 0
        for jt in range(self.mt):
            # update E-field
            self.sweep_isolate_e()
            self.sweep_boundary_e()
            # E-field source injection
            if self.source == 'plane':
                self.normalinc_p_e(jt)
            else:
                self.dipole_source(jt)
            # auxiary E-field update
            self.develop_pcurrent()

            # update H-field
            self.sweep_isolate_h()
            self.sweep_boundary_h()
            # H-field source injection
            if self.source == 'plane':
                self.normalinc_p_h()

            # store H and E fields
            if (jt+1)%self.saveint == 0 and numt < self.savenum:
                self.save_ehfield(numt)
                numt = numt+1
            self.detect_efield(jt)

            # update arrays
            self.update_field()

        # calculate spectra
        self.detect_spectra()

    def dipole_source(self, jt):
        """ Dipole source """

        env_factor = 1.0/4.0

        tau = math.pi/self.omega0
        if self.pulse == 'pulse':
            t0 = 5.0*tau
        else:
            t0 = 0.0
            omega_env = self.omega0*env_factor
        tempe = (jt-1)*self.dt - t0

        if self.pulse == 'pulse':
            campe = math.sin(self.omega0*tempe)
            j00 = math.exp(-tempe*tempe/tau/tau) * campe
        else:
            tempe2 = tempe - math.pi/omega_env
            campe = math.cos(self.omega0*tempe2)
            if tempe2 < -math.pi/omega_env:
                j00 = 0
            elif tempe2 < 0:
                j00 = 0.5 * (1+math.cos(omega_env*tempe2)) * campe
            else:
                j00 = campe

        for dipole in self.idipoles:
            if dipole.pol == 'x':
                self.Ex2[dipole.iz, dipole.iy, dipole.ix] = \
                    self.Ex2[dipole.iz, dipole.iy, dipole.ix] - \
                    dipole.phase* j00
            elif dipole.pol == 'y':
                self.Ey2[dipole.iz, dipole.iy, dipole.ix] = \
                    self.Ey2[dipole.iz, dipole.iy, dipole.ix] - \
                    dipole.phase* j00
            elif dipole.pol == 'z':
                self.Ez2[dipole.iz, dipole.iy, dipole.ix] = \
                    self.Ez2[dipole.iz, dipole.iy, dipole.ix] - \
                    dipole.phase* j00
            else:
                print('Error at dipole_source!')

        self.esource[jt] = j00

    def normalinc_p_e(self, jt):
        """
        Source: x-polarized and z-propagating plane wave
        TF/SF compensation for E
        """

        # generation of the temporal shape of the source wave
        iz00 = self.mz1   # origin for incident wave
        env_factor = 1.0/4.0
        tau = math.pi/self.omega0
        if self.pulse == 'pulse':
            t0 = 5.0*tau
        else:
            t0 = 0.0
            omega_env = self.omega0*env_factor

        tempe = (jt+ 0.5)*self.dt - t0 \
            - (self.izst- iz00)*self.dz*math.sqrt(self.epsr[self.
            bgmater])/self.cc
        temph = jt*self.dt - t0- (self.izst-iz00-0.5) \
            * self.dz*math.sqrt(self.epsr[self.bgmater])/self.cc
        campe = math.sin(self.omega0*tempe)
        camph = math.sin(self.omega0*temph)
        if self.pulse == 'pulse':
            SEx00 = math.exp(-tempe*tempe/tau/tau)*campe
            SHy00 = math.exp(-temph*temph/tau/tau)*camph \
                / (self.zz0/math.sqrt(self.epsr[self.bgmater]))
        else:
            if tempe < 0.0:
                SEx00 = 0.0
            elif tempe < math.pi/omega_env:
                SEx00 = 0.5 * (1.0-math.cos(omega_env*tempe)) * \
                    campe
            else:
                SEx00 = campe

        if temph < 0.0:
            SHy00 = 0.0
        elif temph < math.pi/omega_env:
            SHy00 = 0.5*(1.0-math.cos(omega_env* temph))* \
                    camph \
                    / (self.zz0/math.sqrt(self.epsr[self.bgmater]))
        else:
            SHy00= camph / (self.zz0/math.sqrt(self.epsr[self.bgmater]))

        # store source E field
        self.esource[jt] = SEx00

        # store source E and H fields for FFT
        if jt%self.sampint == 0:
            jfft = jt//self.sampint

        #   Ex development
        for iz in range(1, self.mzz):
            imater = self.isdx[iz]
            self.SEx2[iz] = self.SEx1[iz]*self.ce1[imater] \
                - self.spx2[iz]*self.ce3[imater] \
                - (self.SHy1[iz]-self.SHy1[iz-1])*self.ckez[iz]*
                    self.ce2[imater]

        #   -z pml
        for iz in range(1, self.mz1):
            self.SpsiExz2m[iz] = self.SpsiExz1m[iz]*self.cbze[iz] \
                + (self.SHy1[iz]-self.SHy1[iz-1])*self.ccze[iz]
            self.SEx2[iz] = self.SEx2[iz] - self.SpsiExz2m[iz]*
                self.ce2[self.isdx[iz]]

        #   +z pml
        for iz in range(self.mz2+ 1, self.mzz):
            izz = iz - self.mz2
            izzr = self.mzz - iz
            self.SpsiExz2p[izz] = self.SpsiExz1p[izz]*self.cbze[izzr] \
                + (self.SHy1[iz]-self.SHy1[iz-1])*self.ccze[izzr]
            self.SEx2[iz] = self.SEx2[iz] - self.SpsiExz2p[izz]*
                self.ce2[self.isdx[iz]]

        # source compensation for E
        self.SEx2[self.izst] = self.SEx2[self.izst] + self.cez2[
            self.isdx[self.izst]]*SHy00

        self.SEx2[0] = 0.0
        self.SEx2[self.mzz] = 0.0

        #   Hy development
        for iz in range(self.mzz):
            self.SHy2[iz] = self.SHy1[iz] - (self.SEx2[iz+1]-self
                .SEx2[iz])*self.ckhz1[iz]
```

# 程序A.6.1 (main.py)

```python
# phase: 'in' in-phase, 'anti' antiphase
dipoles = (
    Dipole('z', 'in', 0, 0, -30e-9),
    )

# field monitors
savenum = 32  # total number of data saving
saveint = mt//savenum  # interval for data saving
Fmon= namedtuple('Fmon', ('ehfield', 'axis', 'position'))
fieldmons = (savenum, saveint,
    Fmon('Ex', 'y', 0),
    Fmon('Ex', 'z', 0),
    Fmon('Ez', 'y', 0),
    Fmon('Hy', 'x', 0)
    )

# epsilon monitors
Epsmon = namedtuple('Epsmon', ('pol', 'axis', 'position'))
epsmons = (
    Epsmon('x', 'z', 0),
    Epsmon('x', 'y', 0),
    Epsmon('z', 'z', 0))

r1 = 25.0e-9  # radius of sphere
Dtct = namedtuple('Dtct', ('pol', 'x', 'y', 'z'))
detectors = (
    Dtct('x', 0, 0, 0),
    Dtct('x', r1 + 5.0e-9, 0, 0),
    Dtct('z', r1 + 5.0e-9, 0, 0),
    Dtct('x', r1, 0, r1),
    Dtct('z', r1, 0, r1),
    )

em = Fdtd(
    source, pulse, lambda0, courantfac, mt, mfft, extrapol,
    regionx, regiony, regionz, dxtarget, dytarget, dztarget,
    mpml, msf, kappamax, amax, mpow,
    objs, fieldmons, epsmons, detectors, dipoles)
start = time.time()
em.sweep()
print('Elapsed time = %f s' % (time.time() - start))
```

## 附录

```python
165
166         #   -z pml
167         for iz in range(self.mz1):
168             self.SpsiHyz2m[iz] = self.SpsiHyz1m[iz]*self.cbzh[iz] \
169                 + (self.SEx2[iz+1]-self.SEx2[iz])*self.cczh[iz]
170             self.SHy2[iz] = self.SHy2[iz]- self.SpsiHyz2m[iz]*
171                             self.coefh
172
173         #   +z pml
174         for iz in range(self.mz2, self.mzz):
175             izz = iz - self.mz2
176             izzr = self.mzz - iz- 1
177             self.SpsiHyz2p[izz] = self.SpsiHyz1p[izz]*self.cbzh[
178                                     izzr] \
179                 + (self.SEx2[iz+1]-self.SEx2[iz])*self.cczh[izzr]
180             self.SHy2[iz] = self.SHy2[iz] - self.SpsiHyz2p[izz]*
181                             self.coefh
182
183         # H场的源补偿
184         self.SHy2[self.izst-1] = self.SHy2[self.izst-1] + self.
185         ckhz1[self.izst]*SEx00
186
187         iy1 = self.mox1
188         iy2 = self.moy2
189         iz1 = self.moz1
190         iz2 = self.moz2 - 1
191
192         # -x 边界
193         ix = self.mxx1
194         for iz in range(iz1, iz2):
195             self.Ez2[iz,iy1:iy2,ix] = self.Ez2[iz,iy1:iy2,ix] \
196                 - self.cex2[self.isdz[iz]]*self.SHy2[iz]
197
198         # +x 边界
199         ix = self.mox2
200         for iz in range(iz1, iz2):
201             self.Ez2[iz,iy1:iy2,ix] = self.Ez2[iz,iy1:iy2,ix] \
202                 + self.cex2[self.isdz[iz]]*self.SHy2[iz]
203
204         ix1 = self.mox1
205         ix2 = self.mox2 - 1
206
207         # -z 边界
208         iz = self.moz1
209         self.Ex2[iz,iy1:iy2,ix1:ix2] = self.Ex2[iz,iy1:iy2,ix1:
210                                             ix2] \
211             + self.cez2[self.isdx[iz]]*self.SHy2[iz-1]
212
213         # +z 边界
214         iz = self.moz2 - 1
215         self.Ex2[iz,iy1:iy2,ix1:ix2] = self.Ex2[iz,iy1:iy2,ix1:
216                                             ix2] \
217             - self.cez2[self.isdx[iz]]*self.SHy2[iz]
218
219         # 为ADE发展spx2
220         iz1 = 1
221         iz2 = self.mzz
222         self.spx2[iz1:iz2] = self.cj1[self.isdx[iz1:iz2]]*self.spx2[iz1:iz2] \
223             + self.cj3[self.isdx[iz1:iz2]]*(self.SEx2[iz1:iz2]+self.SEx1[iz1:iz2])
224
225         # 更新
226         self.SEx1[:] = self.SEx2[:]
227         self.SHy1[:] = self.SHy2[:]
228         self.SpsiExz1m[:] = self.SpsiExz2m[:]
229         self.SpsiExz1p[:] = self.SpsiExz2p[:]
230         self.SpsiHyz1m[:] = self.SpsiHyz2m[:]
231         self.SpsiHyz1p[:] = self.SpsiHyz2p[:]
232
233     def normalinc_p_h(self):
234         """
235         源：x极化且沿z方向传播的平面波
236         H场的TF/SF补偿
237         """
238
239         ix1 = self.mox1
240         ix2 = self.mox2 - 1
241         iz1 = self.moz1
242         iz2 = self.moz2
243
244         # -y 边界
245         iy = self.my1+ self.msf
246         for iz in range(iz1, iz2):
247             for ix in range(ix1, ix2):
248                 self.Hz2[iz,iy-1,ix] = self.Hz2[iz,iy-1,ix] \
249                     - self.ckhy1[iy-1]*self.SEx1[iz]
250
251         # +y 边界
252         iy = self.my2- self.msf
253         for iz in range(iz1, iz2):
254             for ix in range(ix1, ix2):
255                 self.Hz2[iz,iy,ix] = self.Hz2[iz,iy,ix] + self.ckhy1[iy]*self.SEx1[iz]
256
257         iy1 = self.moy1
258         iy2 = self.moy2
259
260         # -z 边界
261         iz = self.moz1
262         for iy in range(iy1, iy2):
263             for ix in range(ix1, ix2):
264                 self.Hy2[iz-1,iy,ix] = self.Hy2[iz-1,iy,ix] \
265                     + self.ckhz1[iz-1]*self.SEx1[iz]
266
267         # +z 边界
268         iz = self.moz2 - 1
269         for iy in range(iy1, iy2):
270             for ix in range(ix1, ix2):
271                 self.Hy2[iz,iy,ix] = self.Hy2[iz,iy,ix]- self.ckhz1[iz]*self.SEx1[iz]
272
273     def sweep_isolate_h(self):
274         ix1 = 0
275         iy1 = 0
276         iz1 = 0
277
278         # Hx 发展
279
280         ix2 = self.mxx+ 1
281         iy2 = self.myy
282         iz2 = self.mzz
283
284         for iy in range(iy1, iy2):
285             self.Hx2[iz1:iz2,iy,ix1:ix2] = self.Hx1[iz1:iz2,iy,ix1:ix2] \
286                 - (self.Ez2[iz1:iz2,iy+1,ix1:ix2]-self.Ez2[iz1:iz2,iy,ix1:ix2]) \
287                 * self.ckhy1[iy]
288         for iz in range(iz1, iz2):
289             self.Hx2[iz,iy1:iy2,ix1:ix2] = self.Hx2[iz,iy1:iy2,ix1:ix2] \
290                 + (self.Ey2[iz+1,iy1:iy2,ix1:ix2]-self.Ey2[iz,iy1:iy2,ix1:ix2]) \
291                 * self.ckhz1[iz]
292
293         # Hy 发展
294
295         ix2 = self.mxx
296         iy2 = self.myy+ 1
297         iz2 = self.mzz
298
299         for iz in range(iz1, iz2):
300             self.Hy2[iz,iy1:iy2,ix1:ix2] = self.Hy1[iz,iy1:iy2,ix1:ix2] \
301                 - (self.Ex2[iz+1,iy1:iy2,ix1:ix2]-self.Ex2[iz,iy1:iy2,ix1:ix2]) \
302                 * self.ckhz1[iz]
303         for ix in range(ix1, ix2):
304             self.Hy2[iz1:iz2,iy1:iy2,ix] = self.Hy2[iz1:iz2,iy1:iy2,ix] \
305                 + (self.Ez2[iz1:iz2,iy1:iy2,ix+1]-self.Ez2[iz1:iz2,iy1:iy2,ix]) \
306                 * self.ckhx1[ix]
307
308         # Hz 发展
309
310         ix2 = self.mxx
311         iy2 = self.myy
312         iz2 = self.mzz+ 1
313
314         for ix in range(ix1, ix2):
315             self.Hz2[iz1:iz2,iy1:iy2,ix] = self.Hz1[iz1:iz2,iy1:iy2,ix] \
316                 - (self.Ey2[iz1:iz2,iy1:iy2,ix+1]-self.Ey2[iz1:iz2,iy1:iy2,ix]) \
317                 * self.ckhx1[ix]
318         for iy in range(iy1, iy2):
319             self.Hz2[iz1:iz2,iy,ix1:ix2] = self.Hz2[iz1:iz2,iy,
320                 ix1:ix2] \
321                 + (self.Ex2[iz1:iz2,iy+1,ix1:ix2]-self.Ex2[iz1:
322                 iz2,iy,ix1:ix2]) \
323                 * self.ckhy1[iy]
324
325     def sweep_boundary_h(self):
326
327         # -x 边界
328
329         # Hy PML
330         ix1 = 0
331         iy1 = 0
332         iz1 = 0
333         ix2 = self.mx1
334         iy2 = self.myy+ 1
335         iz2 = self.mzz
336
337         for ix in range(ix1, ix2):
338             self.psiHyx2m[iz1:iz2,iy1:iy2,ix] \
339                 = self.psiHyx1m[iz1:iz2,iy1:iy2,ix]*self.cbxh[ix] \
340                 + (self.Ez2[iz1:iz2,iy1:iy2,ix+1]-self.Ez2[iz1:
341                 iz2,iy1:iy2,ix]) \
342                 * self.ccxh[ix]
343             self.Hy2[iz1:iz2,iy1:iy2,ix]= self.Hy2[iz1:iz2,iy1:
344                 iy2,ix] \
345                 + self.psiHyx1m[iz1:iz2,iy1:iy2,ix]* self.coefh
346
347         # Hz PML
348         ix2 = self.mx1
349         iy2 = self.myy
350         iz2 = self.mzz+ 1
351
352         for ix in range(ix1, ix2):
353             self.psiHzx2m[iz1:iz2,iy1:iy2,ix] \
354                 = self.psiHzx1m[iz1:iz2,iy1:iy2,ix]*self.cbxh[ix] \
355                 + (self.Ey2[iz1:iz2,iy1:iy2,ix+1]-self.Ey2[iz1:
356                 iz2,iy1:iy2,ix]) \
357                 * self.ccxh[ix]
358             self.Hz2[iz1:iz2,iy1:iy2,ix]= self.Hz2[iz1:iz2,iy1:
359                 iy2,ix] \
360                 - self.psiHzx1m[iz1:iz2,iy1:iy2,ix]*self.coefh
361
362         # +x 边界
363
364         # Hy PML
365         ix1 = self.mx2
366         iy1 = 0
367         iz1 = 0
368         ix2 = self.mxx
369         iy2 = self.myy+ 1
370         iz2 = self.mzz
371
372         for ix in range(ix1, ix2):
373             ixx = ix- self.mx2
374             ixxr = self.mxx- ix- 1
375             self.psiHyx2p[iz1:iz2,iy1:iy2,ixx] \
376                 = self.psiHyx1p[iz1:iz2,iy1:iy2,ixx]* self.cbxh[ixxr] \
377                 + (self.Ez2[iz1:iz2,iy1:iy2,ix+1]-self.Ez2[iz1:iz2,iy1:iy2,ix]) \
378                 * self.ccxh[ixxr]
379             self.Hy2[iz1:iz2,iy1:iy2,ix]= self.Hy2[iz1:iz2,iy1:iy2,ix] \
380                 + self.psiHyx1p[iz1:iz2,iy1:iy2,ixx]*self.coefh
381
382         # Hz PML
383         ix2 = self.mxx
384         iy2 = self.myy
385         iz2 = self.mzz+ 1
386
387         for ix in range(ix1, ix2):
388             ixx = ix- self.mx2
389             ixxr = self.mxx- ix- 1
390             self.psiHzx2p[iz1:iz2,iy1:iy2,ixx] \
391                 = self.psiHzx1p[iz1:iz2,iy1:iy2,ixx]*self.cbxh[ixxr] \
392                 + (self.Ey2[iz1:iz2,iy1:iy2,ix+1]-self.Ey2[iz1:iz2,iy1:iy2,ix]) \
393                 * self.ccxh[ixxr]
394             self.Hz2[iz1:iz2,iy1:iy2,ix]= self.Hz2[iz1:iz2,iy1:iy2,ix] \
395                 - self.psiHzx1p[iz1:iz2,iy1:iy2,ixx]*self.coefh
396
397         # -y 边界
398
399         # Hx PML
400         ix1 = 0
401         iy1 = 0
402         iz1 = 0
403         ix2 = self.mxx+ 1
404         iy2 = self.my1
405         iz2 = self.mzz
406
407         for iy in range(iy1, iy2):
408             self.psiHxy2m[iz1:iz2,iy,ix1:ix2] \
409                 = self.psiHxy1m[iz1:iz2,iy,ix1:ix2]*self.cbyh[iy] \
410                 + (self.Ez2[iz1:iz2,iy+1,ix1:ix2]-self.Ez2[iz1:iz2,iy,ix1:ix2]) \
411                 * self.ccyh[iy]
412             self.Hx2[iz1:iz2,iy,ix1:ix2]= self.Hx2[iz1:iz2,iy,ix1:ix2] \
413                 - self.psiHxy1m[iz1:iz2,iy,ix1:ix2]*self.coefh
414
415         # Hz PML
416         ix2 = self.mxx
417         iy2 = self.my1
418         iz2 = self.mzz+ 1
419
420         for iy in range(iy1, iy2):
421             self.psiHzy2m[iz1:iz2,iy,ix1:ix2] \
```

FDTD 程序

235

```
411                     = self.psiHzy1m[iz1:iz2,iy,ix1:ix2]*self.cbyh[iy] \n412                     + (self.Ex2[iz1:iz2,iy+1,ix1:ix2]-self.Ex2[iz1:
413                         iz2,iy,ix1:ix2]) \n414                     * self.ccyh[iy]
415         self.Hz2[iz1:iz2,iy,ix1:ix2]= self.Hz2[iz1:iz2,iy,ix1:
416                         :ix2] \n417                     + self.psiHzy1m[iz1:iz2,iy,ix1:ix2]*self.coefh
418 
419         # +y 边界
420 
421         # Hx PML
422         ix1 = 0
423         iy1 = self.my2
424         iz1 = 0
425         ix2 = self.mxx+ 1
426         iy2 = self.myy
427         iz2 = self.mzz
428 
429         for iy in range(iy1, iy2):
430             iyy = iy- self.my2
431             iyyr = self.myy- iy- 1
432             self.psiHxy2p[iz1:iz2,iyy,ix1:ix2] \n433                 = self.psiHxy1p[iz1:iz2,iyy,ix1:ix2]*self.cbyh[
434                     iyyr] \n435                 + (self.Ez2[iz1:iz2,iy+1,ix1:ix2]-self.Ez2[iz1:
436                     iz2,iy,ix1:ix2]) \n437                 * self.ccyh[iyyr]
438             self.Hx2[iz1:iz2,iy,ix1:ix2]= self.Hx2[iz1:iz2,iy,ix1:
439                         :ix2] \n440                 - self.psiHxy1p[iz1:iz2,iyy,ix1:ix2]*self.coefh
441 
442         # Hz PML
443         ix2 = self.mxx
444         iy2 = self.myy
445         iz2 = self.mzz+ 1
446 
447         for iy in range(iy1, iy2):
448             iyy = iy- self.my2
449             iyyr = self.myy- iy- 1
450             self.psiHzy2p[iz1:iz2,iyy,ix1:ix2] \n451                 = self.psiHzy1p[iz1:iz2,iyy,ix1:ix2]*self.cbyh[
452                     iyyr] \n453                 + (self.Ex2[iz1:iz2,iy+1,ix1:ix2]-self.Ex2[iz1:
454                     iz2,iy,ix1:ix2]) \n455                 * self.ccyh[iyyr]
456             self.Hz2[iz1:iz2,iy,ix1:ix2]= self.Hz2[iz1:iz2,iy,ix1:
457                         :ix2] \n458                     + self.psiHzy1p[iz1:iz2,iyy,ix1:ix2]*self.coefh
459 
460         # -z 边界
461 
462         # Hx PML
463         ix1 = 0
464         iy1 = 0
465         iz1 = 0
466         ix2 = self.mxx+ 1
467 iy2 = self.myy
468 iz2 = self.mz1
469 
470 for iz in range(iz1, iz2):
471     self.psiHxz2m[iz,iy1:iy2,ix1:ix2] \n        = self.psiHxz1m[iz,iy1:iy2,ix1:ix2]*self.cbzh[iz] \n        + (self.Ey2[iz+1,iy1:iy2,ix1:ix2]-self.Ey2[iz,iy1:iy2,ix1:ix2]) \n        * self.cczh[iz]
472     self.Hx2[iz,iy1:iy2,ix1:ix2]= self.Hx2[iz,iy1:iy2,ix1:ix2] \n        + self.psiHxz1m[iz,iy1:iy2,ix1:ix2]*self.coefh
473 
474 # Hy PML
475 ix2 = self.mxx
476 iy2 = self.myy+ 1
477 iz2 = self.mz1
478 
479 for iz in range(iz1, iz2):
480     self.psiHyz2m[iz,iy1:iy2,ix1:ix2] \n        = self.psiHyz1m[iz,iy1:iy2,ix1:ix2]*self.cbzh[iz] \n        + (self.Ex2[iz+1,iy1:iy2,ix1:ix2]-self.Ex2[iz,iy1:iy2,ix1:ix2]) \n        * self.cczh[iz]
481     self.Hy2[iz,iy1:iy2,ix1:ix2]= self.Hy2[iz,iy1:iy2,ix1:ix2] \n        - self.psiHyz1m[iz,iy1:iy2,ix1:ix2]*self.coefh
482 
483 # +z 边界
484 
485 # Hx PML
486 ix1 = 0
487 iy1 = 0
488 iz1 = self.mz2
489 ix2 = self.mxx+ 1
490 iy2 = self.myy
491 iz2 = self.mzz
492 
493 for iz in range(iz1, iz2):
494     izz = iz- self.mz2
495     izzr = self.mzz- iz- 1
496     self.psiHxz2p[izz,iy1:iy2,ix1:ix2] \n        = self.psiHxz1p[izz,iy1:iy2,ix1:ix2]*self.cbzh[izzr] \n        + (self.Ey2[iz+1,iy1:iy2,ix1:ix2]-self.Ey2[iz,iy1:iy2,ix1:ix2]) \n        * self.cczh[izzr]
497     self.Hx2[iz,iy1:iy2,ix1:ix2]= self.Hx2[iz,iy1:iy2,ix1:ix2] \n        + self.psiHxz1p[izz,iy1:iy2,ix1:ix2]*self.coefh
498 
499 # Hy PML
500 ix2 = self.mxx
501 iy2 = self.myy+ 1
502 iz2 = self.mzz
503 
504         for iz in range(iz1, iz2):
505             izz = iz- self.mz2
506             izzr = self.mzz- iz- 1
507             self.psiHyz2p[izz,iy1:iy2,ix1:ix2] \n508                 = self.psiHyz1p[izz,iy1:iy2,ix1:ix2]*self.cbzh[izzr] \n509                 + (self.Ex2[iz+1,iy1:iy2,ix1:ix2]-self.Ex2[iz,iy1:iy2,ix1:ix2]) \n510                 * self.cczh[izzr]
511             self.Hy2[iz,iy1:iy2,ix1:ix2]= self.Hy2[iz,iy1:iy2,ix1:ix2] \n512                 - self.psiHyz1p[izz,iy1:iy2,ix1:ix2]*self.coefh
513 
514     def sweep_isolate_e(self):
515 
516         ix2 = self.mxx
517         iy2 = self.myy
518         iz2 = self.mzz
519         """-------------------
            Ex 演进
520         -------------------"""
521         ix1 = 0
522         iy1 = 1
523         iz1 = 1
524         for iy in range(iy1, iy2):
525             self.Ex2[iz1:iz2,iy,ix1:ix2] \n526                 = self.Ex1[iz1:iz2,iy,ix1:ix2]*self.ce1[self.idx[iz1:iz2,iy,ix1:ix2]] \n527                 - self.px2[iz1:iz2,iy,ix1:ix2]*self.ce3[self.idx[iz1:iz2,iy,ix1:ix2]] \n528                 + (self.Hz1[iz1:iz2,iy,ix1:ix2]-self.Hz1[iz1:iz2,iy-1,ix1:ix2]) \n529                 * self.ckey[iy]*self.ce2[self.idx[iz1:iz2,iy,ix1:ix2]]
530 
531         for iz in range(iz1, iz2):
532             self.Ex2[iz,iy1:iy2,ix1:ix2]= self.Ex2[iz,iy1:iy2,ix1:ix2] \n533                 - (self.Hy1[iz,iy1:iy2,ix1:ix2]-self.Hy1[iz-1,iy1:iy2,ix1:ix2]) \n534                 * self.ckez[iz]*self.ce2[self.idx[iz,iy1:iy2,ix1:ix2]]
535 
536         """-------------------
            Ey 演进
537         -------------------"""
538         ix1 = 1
539         iy1 = 0
540         iz1 = 1
541         for iz in range(iz1, iz2):
542             self.Ey2[iz,iy1:iy2,ix1:ix2] \n543                 = self.Ey1[iz,iy1:iy2,ix1:ix2]*self.ce1[self.idy[iz,iy1:iy2,ix1:ix2]] \n544                 - self.py2[iz,iy1:iy2,ix1:ix2]*self.ce3[self.idy[iz,iy1:iy2,ix1:ix2]] \n545                 + (self.Hx1[iz,iy1:iy2,ix1:ix2]-self.Hx1[iz-1,iy1:iy2,ix1:ix2]) \n546                 * self.ckez[iz]*self.ce2[self.idy[iz,iy1:iy2,ix1:ix2]]
547 
548         for ix in range(ix1, ix2):
549             self.Ey2[iz1:iz2,iy1:iy2,ix] = self.Ey2[iz1:iz2,iy1:iy2,ix] \n550                 - (self.Hz1[iz1:iz2,iy1:iy2,ix]-self.Hz1[iz1:iz2,iy1:iy2,ix-1]) \n551                 * self.ckex[ix]*self.ce2[self.idy[iz1:iz2,iy1:iy2,ix]]
552 
553         """-------------------
            Ez 演进
554         -------------------"""
555         ix1 = 1
556         iy1 = 1
557         iz1 = 0
558         for ix in range(ix1, ix2):
559             self.Ez2[iz1:iz2,iy1:iy2,ix] \n560                 = self.Ez1[iz1:iz2,iy1:iy2,ix]*self.ce1[self.idz[iz1:iz2,iy1:iy2,ix]] \n561                 - self.pz2[iz1:iz2,iy1:iy2,ix]*self.ce3[self.idz[iz1:iz2,iy1:iy2,ix]] \n562                 + (self.Hy1[iz1:iz2,iy1:iy2,ix]-self.Hy1[iz1:iz2,iy1:iy2,ix-1]) \n563                 * self.ckex[ix]*self.ce2[self.idz[iz1:iz2,iy1:iy2,ix]]
564         for iy in range(iy1, iy2):
565             self.Ez2[iz1:iz2,iy,ix1:ix2]= self.Ez2[iz1:iz2,iy,ix1:ix2] \n566                 - (self.Hx1[iz1:iz2,iy,ix1:ix2]-self.Hx1[iz1:iz2,iy-1,ix1:ix2]) \n567                 * self.ckey[iy]*self.ce2[self.idz[iz1:iz2,iy,ix1:ix2]]
568 
569     def sweep_boundary_e(self):
570 
571         ix2 = self.mxx
572         iy2 = self.myy
573         iz2 = self.mzz
574 
575         # -x 侧边界
576         # Ey PML
577         iy1 = 0
578         iz1 = 1
579         for ix in range(1, self.mx1):
580             self.psiEyx2m[iz1:iz2,iy1:iy2,ix] \n581                 = self.psiEyx1m[iz1:iz2,iy1:iy2,ix]*self.cbxe[ix] \n582                 + (self.Hz1[iz1:iz2,iy1:iy2,ix]-self.Hz1[iz1:iz2,iy1:iy2,ix-1]) \n583                 * self.ccxe[ix]
584             self.Ey2[iz1:iz2,iy1:iy2,ix] = self.Ey2[iz1:iz2,iy1:iy2,ix] \n585                 - self.psiEyx2m[iz1:iz2,iy1:iy2,ix] \n586                 * self.ce2[self.idy[iz1:iz2,iy1:iy2,ix]]
587         self.Ey2[:,:,0] = 0.0
588 
589         # Ez PML
590         iy1 = 1
591         iz1 = 0
592         for ix in range(1, self.mx1):
593             self.psiEzx2m[iz1:iz2,iy1:iy2,ix] \n594                 = self.psiEzx1m[iz1:iz2,iy1:iy2,ix]*self.cbxe[ix] \n595                     + (self.Hy1[iz1:iz2,iy1:iy2,ix]-self.Hy1[iz1:iz2,
596                         iy1:iy2,ix-1]) \n597                     * self.ccxe[ix]
598             self.Ez2[iz1:iz2,iy1:iy2,ix]= self.Ez2[iz1:iz2,iy1:
599                 iy2,ix] \n600                     + self.psiEzx2m[iz1:iz2,iy1:iy2,ix] \n601                     * self.ce2[self.idz[iz1:iz2,iy1:iy2,ix]]
602         self.Ez2[:,:,0] = 0.0
603 
604         # +x 侧边界
605         # Ey PML
606         iy1 = 0
607         iz1 = 1
608         for ix in range(self.mx2+ 1, self.mxx):
609             ixx = ix- self.mx2
610             ixxr = self.mxx- ix
611             self.psiEyx2p[iz1:iz2,iy1:iy2,ixx] \n612                 = self.psiEyx1p[iz1:iz2,iy1:iy2,ixx]*self.cbxe[
613                     ixxr] \n614                     + (self.Hz1[iz1:iz2,iy1:iy2,ix]-self.Hz1[iz1:iz2,
615                         iy1:iy2,ix-1]) \n616                     * self.ccxe[ixxr]
617             self.Ey2[iz1:iz2,iy1:iy2,ix] = self.Ey2[iz1:iz2,iy1:
618                 iy2,ix] \n619                     - self.psiEyx2p[iz1:iz2,iy1:iy2,ixx] \n620                     * self.ce2[self.idy[iz1:iz2,iy1:iy2,ix]]
621         self.Ey2[:,:,self.mxx] = 0.0
622 
623         # Ez PML
624         iy1 = 1
625         iz1 = 0
626         for ix in range(self.mx2+ 1, self.mxx):
627             ixx = ix- self.mx2
628             ixxr = self.mxx- ix
629             self.psiEzx2p[iz1:iz2,iy1:iy2,ixx] \n630                 = self.psiEzx1p[iz1:iz2,iy1:iy2,ixx]*self.cbxe[
631                     ixxr] \n632                     + (self.Hy1[iz1:iz2,iy1:iy2,ix]-self.Hy1[iz1:iz2,
633                         iy1:iy2,ix-1]) \n634                     * self.ccxe[ixxr]
635             self.Ez2[iz1:iz2,iy1:iy2,ix] = self.Ez2[iz1:iz2,iy1:
636                 iy2,ix] \n637                     + self.psiEzx2p[iz1:iz2,iy1:iy2,ixx] \n638                     * self.ce2[self.idz[iz1:iz2,iy1:iy2,ix]]
639         self.Ez2[:,:,self.mxx] = 0.0
640 
641         # -y 侧边界
642         # Ex PML
643         ix1 = 0
644         iz1 = 1
```

## 附录

```python
642    for iy in range(1, self.my1):
643        self.psiExy2m[iz1:iz2,iy,ix1:ix2] \
644            = self.psiExy1m[iz1:iz2,iy,ix1:ix2]*self.cbye[iy] \
645            + (self.Hz1[iz1:iz2,iy,ix1:ix2]-self.Hz1[iz1:iz2,
646                iy-1,ix1:ix2]) \
647            * self.ccy[ey]
648        self.Ex2[iz1:iz2,iy,ix1:ix2] = self.Ex2[iz1:iz2,iy,
649            ix1:ix2] \
650            + self.psiExy2m[iz1:iz2,iy,ix1:ix2] \
651            * self.ce2[self.idx[iz1:iz2,iy,ix1:ix2]]
652    self.Ex2[:,0,:] = 0.0
653
654    # Ez PML
655    ix1 = 1
656    iz1 = 0
657    for iy in range(1, self.my1):
658        self.psiEzy2m[iz1:iz2,iy,ix1:ix2] \
659            = self.psiEzy1m[iz1:iz2,iy,ix1:ix2]*self.cbye[iy] \
660            + (self.Hx1[iz1:iz2,iy,ix1:ix2]-self.Hx1[iz1:iz2,
661                iy-1,ix1:ix2]) \
662            * self.ccy[ey]
663        self.Ez2[iz1:iz2,iy,ix1:ix2] = self.Ez2[iz1:iz2,iy,
664            ix1:ix2] \
665            - self.psiEzy2m[iz1:iz2,iy,ix1:ix2] \
666            * self.ce2[self.idz[iz1:iz2,iy,ix1:ix2]]
667    self.Ez2[:,0,:] = 0.0
668
669    # +y侧边界
670    # Ex PML
671    ix1 = 0
672    iz1 = 1
673    for iy in range(self.my2+ 1, self.myy):
674        iyy = iy - self.my2
675        iyyr = self.myy - iy
676        self.psiExy2p[iz1:iz2,iyy,ix1:ix2] = \
677            self.psiExy1p[iz1:iz2,iyy,ix1:ix2]*self.cbye[iyyr
678            ] \
679            + (self.Hz1[iz1:iz2,iy,ix1:ix2]-self.Hz1[iz1:iz2,
680                iy-1,ix1:ix2]) \
681            * self.ccy[iyyr]
682        self.Ex2[iz1:iz2,iy,ix1:ix2] = self.Ex2[iz1:iz2,iy,
683            ix1:ix2] \
684            + self.psiExy2p[iz1:iz2,iyy,ix1:ix2] \
685            * self.ce2[self.idx[iz1:iz2,iy,ix1:ix2]]
686    self.Ex2[:,self.myy,:] = 0.0
687
688    # Ez PML
689    ix1 = 1
690    iz1 = 0
691    for iy in range(self.my2+ 1, self.myy):
692        iyy = iy - self.my2
693        iyyr = self.myy- iy
694        self.psiEzy2p[iz1:iz2,iyy,ix1:ix2] \
695            = self.psiEzy1p[iz1:iz2,iyy,ix1:ix2]*self.cbye[
696                iyyr] \
697            + (self.Hx1[iz1:iz2,iy,ix1:ix2]-self.Hx1[iz1:iz2,
698                iy-1,ix1:ix2]) \
699            * self.ccy[iyyr]
700        self.Ez2[iz1:iz2,iy,ix1:ix2] = self.Ez2[iz1:iz2,iy,
701            ix1:ix2] \
702            - self.psiEzy2p[iz1:iz2,iyy,ix1:ix2] \
703            * self.ce2[self.idz[iz1:iz2,iy,ix1:ix2]]
704    self.Ez2[:,self.myy,:] = 0.0
705
706    # -z侧边界
707    # Ex PML
708    ix1 = 0
709    iy1 = 1
710    for iz in range(1, self.mz1):
711        self.psiExz2m[iz,iy1:iy2,ix1:ix2] \
712            = self.psiExz1m[iz,iy1:iy2,ix1:ix2]*self.cbze[iz] \
713            + (self.Hy1[iz,iy1:iy2,ix1:ix2]-self.Hy1[iz-1,iy1
714                :iy2,ix1:ix2]) \
715            * self.ccze[iz]
716        self.Ex2[iz,iy1:iy2,ix1:ix2] = self.Ex2[iz,iy1:iy2,
717            ix1:ix2] \
718            - self.psiExz2m[iz,iy1:iy2,ix1:ix2] \
719            * self.ce2[self.idx[iz,iy1:iy2,ix1:ix2]]
720    self.Ex2[0,:,:] = 0.0
721
722    # Ey PML
723    ix1 = 1
724    iy1 = 0
725    for iz in range(1, self.mz1):
726        self.psiEyz2m[iz,iy1:iy2,ix1:ix2] \
727            = self.psiEyz1m[iz,iy1:iy2,ix1:ix2]*self.cbze[iz] \
728            + (self.Hx1[iz,iy1:iy2,ix1:ix2]-self.Hx1[iz-1,iy1
729                :iy2,ix1:ix2]) \
730            * self.ccze[iz]
731        self.Ey2[iz,iy1:iy2,ix1:ix2]= self.Ey2[iz,iy1:iy2,ix1
732            :ix2] \
733            + self.psiEyz2m[iz,iy1:iy2,ix1:ix2] \
734            * self.ce2[self.idy[iz,iy1:iy2,ix1:ix2]]
735    self.Ey2[0,:,:] = 0.0
736
737    # +z侧边界
738    # Ex PML
739    ix1 = 0
740    iy1 = 1
741    for iz in range(self.mz2+ 1, self.mzz):
742        izz = iz- self.mz2
743        izzr = self.mzz- iz
744        self.psiExz2p[izz,iy1:iy2,ix1:ix2] \
745            = self.psiExz1p[izz,iy1:iy2,ix1:ix2]*self.cbze[
746                izzr] \
747            + (self.Hy1[iz,iy1:iy2,ix1:ix2]-self.Hy1[iz-1,iy1
748                :iy2,ix1:ix2]) \
749            * self.ccze[izzr]
750        self.Ex2[iz,iy1:iy2,ix1:ix2] = self.Ex2[iz,iy1:iy2,
751            ix1:ix2] \
752            - self.psiExz2p[izz,iy1:iy2,ix1:ix2] \
753            * self.ce2[ self.idx[iz,iy1:iy2,ix1:ix2]]
754    self.Ex2[self.mzz,:,:] = 0.0
755
756    # Ey PML
757    ix1 = 1
758    iy1 = 0
759    for iz in range(self.mz2+ 1, self.mzz):
760        izz = iz- self.mz2
761        izzr = self.mzz- iz
762        self.psiEyz2p[izz,iy1:iy2,ix1:ix2] \
763            = self.psiEyz1p[izz,iy1:iy2,ix1:ix2]*self.cbze[
764                izzr] \
765            + (self.Hx1[iz,iy1:iy2,ix1:ix2]-self.Hx1[iz-1,iy1
766                :iy2,ix1:ix2]) \
767            * self.ccze[izzr]
768        self.Ey2[iz,iy1:iy2,ix1:ix2]= self.Ey2[iz,iy1:iy2,ix1
769            :ix2] \
770            + self.psiEyz2p[izz,iy1:iy2,ix1:ix2] \
771            * self.ce2[ self.idy[iz,iy1:iy2,ix1:ix2]]
772    self.Ey2[self.mzz,:,:] = 0.0
773
774    def develop_pcurrent(self):
775
776        ix2 = self.mxx
777        iy2 = self.myy
778        iz2 = self.mzz
779
780        #  px2 发展
781        ix1 = 0
782        iy1 = 1
783        iz1 = 1
784        self.px2[iz1:iz2,iy1:iy2,ix1:ix2] \
785            = self.cj1[self.idx[iz1:iz2,iy1:iy2,ix1:ix2]] \
786            * self.px2[iz1:iz2,iy1:iy2,ix1:ix2] \
787            + self.cj3[self.idx[iz1:iz2,iy1:iy2,ix1:ix2]] \
788            * (self.Ex2[iz1:iz2,iy1:iy2,ix1:ix2]+ self.Ex1[iz1:
789                iz2,iy1:iy2,ix1:ix2])
790
791        #  py2 发展
792        ix1 = 1
793        iy1 = 0
794        iz1 = 1
795        self.py2[iz1:iz2,iy1:iy2,ix1:ix2] \
796            = self.cj1[self.idy[iz1:iz2,iy1:iy2,ix1:ix2]] \
797            * self.py2[iz1:iz2,iy1:iy2,ix1:ix2] \
798            + self.cj3[self.idy[iz1:iz2,iy1:iy2,ix1:ix2]] \
799            * (self.Ey2[iz1:iz2,iy1:iy2,ix1:ix2]+ self.Ey1[iz1:
800                iz2,iy1:iy2,ix1:ix2])
801
802        #  pz2 发展
803        ix1 = 1
804        iy1 = 1
805        iz1 = 0
806        self.pz2[iz1:iz2,iy1:iy2,ix1:ix2] \
807            = self.cj1[self.idz[iz1:iz2,iy1:iy2,ix1:ix2]] \
808            * self.pz2[iz1:iz2,iy1:iy2,ix1:ix2] \
809            + self.cj3[self.idz[iz1:iz2,iy1:iy2,ix1:ix2]] \
810            * (self.Ez2[iz1:iz2,iy1:iy2,ix1:ix2]+ self.Ez1[iz1:
811                iz2,iy1:iy2,ix1:ix2]))
812
813    def update_field(self):
814
815        self.Ex1[:,:,:] = self.Ex2[:,:,:]
816        self.Ey1[:,:,:] = self.Ey2[:,:,:]
817        self.Ez1[:,:,:] = self.Ez2[:,:,:]
818        self.Hz1[:,:,:] = self.Hz2[:,:,:]
819        self.Hx1[:,:,:] = self.Hx2[:,:,:]
820        self.Hy1[:,:,:] = self.Hy2[:,:,:]
821
822        self.psiEzx1m[:,:,:] = self.psiEzx2m[:,:,:]
823        self.psiEyx1m[:,:,:] = self.psiEyx2m[:,:,:]
824        self.psiHzx1m[:,:,:] = self.psiHzx2m[:,:,:]
825        self.psiHyx1m[:,:,:] = self.psiHyx2m[:,:,:]
826        self.psiHzx1p[:,:,:] = self.psiHzx2p[:,:,:]
827        self.psiHyx1p[:,:,:] = self.psiHyx2p[:,:,:]
828        self.psiEzx1p[:,:,:] = self.psiEzx2p[:,:,:]
829        self.psiEyx1p[:,:,:] = self.psiEyx2p[:,:,:]
830
831        self.psiEzy1m[:,:,:] = self.psiEzy2m[:,:,:]
832        self.psiExy1m[:,:,:] = self.psiExy2m[:,:,:]
833        self.psiHzy1m[:,:,:] = self.psiHzy2m[:,:,:]
834        self.psiHxy1m[:,:,:] = self.psiHxy2m[:,:,:]
835        self.psiEzy1p[:,:,:] = self.psiEzy2p[:,:,:]
836        self.psiExy1p[:,:,:] = self.psiExy2p[:,:,:]
837        self.psiHzy1p[:,:,:] = self.psiHzy2p[:,:,:]
838        self.psiHxy1p[:,:,:] = self.psiHxy2p[:,:,:]
839
840        self.psiEyz1m[:,:,:] = self.psiEyz2m[:,:,:]
841        self.psiExz1m[:,:,:] = self.psiExz2m[:,:,:]
842        self.psiHyz1m[:,:,:] = self.psiHyz2m[:,:,:]
843        self.psiHxz1m[:,:,:] = self.psiHxz2m[:,:,:]
844        self.psiEyz1p[:,:,:] = self.psiEyz2p[:,:,:]
845        self.psiExz1p[:,:,:] = self.psiExz2p[:,:,:]
846        self.psiHyz1p[:,:,:] = self.psiHyz2p[:,:,:]
847        self.psiHxz1p[:,:,:] = self.psiHxz2p[:,:,:]
848
849    def save_idv(self):
850        """ 保存材料索引分布 """
851
852        for epsmon in self.iepsmons:
853            if epsmon.pol == 'x':
854                if epsmon.axis == 'x': # 垂直于x轴
855                    ieps2d = self.idx[:self.mzz+1, \
856                        :self.myy+1, epsmon.position]
857                elif epsmon.axis == 'y':
858                    ieps2d = self.idx[:self.mzz+1, \
859                        epsmon.position, :self.mxx]
860                else:
861                    ieps2d = self.idx[epsmon.position, \
862                        :self.myy+1, :self.mxx]
863            elif epsmon.pol == 'y':
864                if epsmon.axis == 'x':
865                    ieps2d = self.idy[:self.mzz+1, \

## 附录

```python
843                     :self.myy, sepsmon.position]
844                 elif epsmon.axis == 'y':
845                     ieps2d = self.idy[:self.mzz+1,
846                                 epsmon.position, :self.mxx+1]
847                 else:
848                     ieps2d = self.idy[epsmon.position,
849                                 :self.myy, :self.mxx+1]
850             else:
851                 if epsmon.axis == 'x':
852                     ieps2d = self.idz[:self.mzz,
853                                 :self.myy+1, epsmon.position]
854                 elif epsmon.axis == 'y':
855                     ieps2d = self.idz[:self.mzz,
856                                 epsmon.position, :self.mxx+1]
857                 else:
858                     ieps2d = self.idz[epsmon.position,
859                                 :self.myy+1, :self.mxx+1]
860 
861         if not os.path.exists('./field'):
862             os.mkdir('./field')
863         np.savetxt(epsmon.fname, ieps2d, fmt='%d', delimiter=' ')
864 
865     def save_ehfield(self, numt):
866         """ 保存电场和磁场 """
867 
868         for ifieldmon in self.ifieldmons:
869             location = ifieldmon.position
870             ehfield = ifieldmon.ehfield
871 
872             # 法线垂直于 x 轴
873             if ifieldmon.axis == 'x':
874                 if ehfield == 'Ex':
875                     field2d = self.Ex2[0:self.mzz+1, 0:self.myy+1,
876                                       location]
877                 elif ehfield == 'Ey':
878                     field2d = self.Ey2[0:self.mzz+1, 0:self.myy,
879                                       location]
880                 elif ehfield == 'Ez':
881                     field2d = self.Ez2[0:self.mzz, 0:self.myy+1,
882                                       location]
883                 elif ehfield == 'Hx':
884                     field2d = self.Hx2[0:self.mzz, 0:self.myy,
885                                       location]
886                 elif ehfield == 'Hy':
887                     field2d = self.Hy2[0:self.mzz, 0:self.myy+1,
888                                       location]
889                 elif ehfield == 'Hz':
890                     field2d = self.Hz2[0:self.mzz+1, 0:self.myy,
891                                       location]
892 
893             # 法线垂直于 y 轴
894             elif ifieldmon.axis == 'y':
895                 if ehfield == 'Ex':
896                     field2d = self.Ex2[0:self.mzz+1, location, 0:
897                                       self.mxx]
898                 elif ehfield == 'Ey':
899                     field2d = self.Ey2[0:self.mzz+1, location, 0:self.mxx+1]
900                 elif ehfield == 'Ez':
901                     field2d = self.Ez2[0:self.mzz, location, 0:self.mxx+1]
902                 elif ehfield == 'Hx':
903                     field2d = self.Hx2[0:self.mzz, location, 0:self.mxx+1]
904                 elif ehfield == 'Hy':
905                     field2d = self.Hy2[0:self.mzz, location, 0:self.mxx]
906                 elif ehfield == 'Hz':
907                     field2d = self.Hz1[0:self.mzz+1, location, 0:self.mxx]
908 
909             # 法线垂直于 z 轴
910             elif ifieldmon.axis == 'z':
911                 if ehfield == 'Ex':
912                     field2d = self.Ex2[location, 0:self.myy+1, 0:self.mxx]
913                 elif ehfield == 'Ey':
914                     field2d = self.Ey2[location, 0:self.myy, 0:self.mxx+1]
915                 elif ehfield == 'Ez':
916                     field2d = self.Ez2[location, 0:self.myy+1, 0:self.mxx+1]
917                 elif ehfield == 'Hx':
918                     field2d = self.Hx2[location, 0:self.myy, 0:self.mxx+1]
919                 elif ehfield == 'Hy':
920                     field2d = self.Hy2[location, 0:self.myy+1, 0:self.mxx]
921                 elif ehfield == 'Hz':
922                     field2d = self.Hz2[location, 0:self.myy, 0:self.mxx]
923 
924         if not os.path.exists('./field'):
925             os.mkdir('./field')
926         fname = ifieldmon.prefix + '{0:0>3}'.format(numt) + '.txt'
927         np.savetxt(fname, field2d, fmt='%e', delimiter=' ')
928 
929     def detect_efield(self, jt):
930         """ 电场检测 """
931 
932         for i, detector in enumerate(self.idetectors):
933             ix = detector.x
934             iy = detector.y
935             iz = detector.z
936             if detector.pol == 'x':
937                 self.edetect[i][jt] = self.Ex1[iz, iy, ix]
938             elif detector.pol == 'y':
939                 self.edetect[i][jt] = self.Ey1[iz, iy, ix]
940             else:
941                 self.edetect[i][jt] = self.Ez1[iz, iy, ix]
942 
943     def detect_spectra(self):
944         """ 傅里叶变换以获取电场频谱 """
945 
946         if not os.path.exists('field'):
947             os.mkdir('field')
948         fname = 'field/Response.txt'
949         col = 'Time(ps) Source'
950         for i in range(len(self.idetectors)):
951             col = col + ' Detector[' + str(i) + ']'
952         atime = np.arange(0, self.mt) * self.dt * 1.0e12
953         atime = np.append([atime], [self.esource], axis=0)
954         atime = np.append(atime, self.edetect, axis=0)
955         np.savetxt(fname, atime.T, fmt='%.4e', delimiter=' ',
956                    header=col, comments='')
957 
958         esource2 = self.esource[::self.sampint]
959         esourceft = np.absolute(np.fft.rfft(esource2, n=self.mfft2)) ** 2
960         edetect2 = self.edetect[:, ::self.sampint]
961         edetectft = np.absolute(np.fft.rfft(edetect2, n=self.mfft2)) ** 2
962         col = 'Frequency(THz) Wavelength(um) Source'
963         for i in range(len(self.idetectors)):
964             col = col + ' Detector[' + str(i) + ']'
965         thz = np.arange(self.mfft2 // 2 + 1, dtype=np.float64) \
966             * 1.0e-12 / (self.dt * self.sampint * self.mfft2)
967         wavelength = np.ones(self.mfft2 // 2 + 1) * self.cc * 1.0e-6
968         wavelength[1:] = wavelength[1:] / thz[1:]
969         wavelength[0] = wavelength[1]
970         thz = np.append([thz], [wavelength], axis=0)
971         thz = np.append(thz, [esourceft], axis=0)
972         thz = np.append(thz, edetectft, axis=0)
973         if not os.path.exists('./field'):
974             os.mkdir('./field')
975         fname = './field/Spectra.txt'
976         np.savetxt(fname, thz.T, fmt='%.4e', delimiter=' ',
977                    header=col, comments='')
```

### 8.7 可视化形状（用于 DDSCAT）

程序 A.7 (ShapePlot.py)

```python
import matplotlib.pyplot as plt
import numpy as np
from mpl_toolkits.mplot3d import Axes3D
from scipy import zeros, array
from matplotlib.pyplot import plot, show, xlabel, ylabel, title, \
    legend, grid, axis, subplot

num = 1
xmin = -100     # 计算范围设置
xmax = 100
ymin = -100
ymax = 100
zmin = -100
zmax = 100

numx = xmax - xmin + 1  # x 方向的点数
numy = ymax - ymin + 1  # y 方向的点数
numz = zmax - zmin + 1  # z 方向的点数
num = numx * numy * numz  # x 方向的总点数

p = np.zeros([numx, numy, numz], dtype=int)  # 初始化
    # 标志 p(x,y,z)

iii = 0
xorigin = 0  # 初始化 x 方向的重心
yorigin = 0  # 初始化 y 方向的重心
zorigin = 0  # 初始化 z 方向的重心

for z in range(zmin, zmax):
    for y in range(ymin, ymax):
        for x in range(xmin, xmax):
            if (x / 10) ** 2 + (y / 25) ** 2 + (z / 10) ** 2 <= 1:  #
                # 确定坐标是否构成一个形状
                p[x - xmin, y - ymin, z - zmin] = 1  # 对于构成形状的坐标，p=1
                    # 由于 p 的数组是大于等于 0 的整数
                    # 因此通过 xmin 进行偏移
                xorigin = xorigin + x  # 累加 x 坐标以
                    # 寻找重心
                yorigin = yorigin + y  # 累加 y 坐标以
                    # 寻找重心
                zorigin = zorigin + z  # 累加 z 坐标以
                    # 寻找重心
                iii += 1
            else:
                p[x - xmin, y - ymin, z - zmin] = 0  # 如果坐标不构成形状，则 p=0

Xorigin = xorigin / iii  # 重心 x 分量
Yorigin = yorigin / iii  # 重心 y 分量
Zorigin = zorigin / iii  # 重心 z 分量

xx = zeros(iii, dtype=int)
yy = zeros(iii, dtype=int)
zz = zeros(iii, dtype=int)

i = 0
for z in range(zmin, zmax):
    for y in range(ymin, ymax):
        for x in range(xmin, xmax):
            if p[x - xmin, y - ymin, z - zmin] == 1:
                xx[i] = x
                yy[i] = y
```

57 |             zz[i]=z
58 |             i+=1
59 | 
60 | fig = plt.figure()
61 | ax = Axes3D(fig)
62 | ax.scatter3D(np.ravel(xx),np.ravel(yy),np.ravel(zz))    #3D plot
63 | 
64 | plt.show()

## 参考文献

[1] M. Born and E. Wolf. *Principles of Optics*. Pergamon Press, Oxford, 1959.

[2] G. R. Fowles. *Introduction to Modern Optics*. Dover, New York, 1968.

[3] B. E. A. Saleh and M. C. Teich. *Fundamentals of Photonics*. Wiley, New York, 2007.

[4] D. S. Bethune. Optical harmonic generation and mixing in multilayer media: Analysis using optical transfer matrix techniques. *J. Opt. Soc. Am. B*, 6:910–916, 1989.

[5] D. S. Bethune. Optical harmonic generation and mixing in multilayer media: Extension of optical transfer matrix approach to include anisotropic materials. *J. Opt. Soc. Am. B*, 8:367–373, 1991.

[6] A. Poddubny, I. Iorsh, P. Belov, and Kivshar Y. Optical harmonic generation and mixing in multilayer media: Extension of optical transfer matrix approach to include anisotropic materials. *Nat. Photon.*, 7:958–967, 2013.

[7] K.-H. Kim, Y.-S. No, S. Chang, J.-H. Choi, and H.-G. Park. Invisible hyperbolic metamaterial nanotube at visible frequency. *Sci. Rep.*, 5:16027, 2015.

[8] C. F. Bohren and D. R. Huffman. *Absorption and Scattering of Light by Small Particles*. Wiley, New York, 1983.

[9] van de Hulst. *Light Scattering by Small Particles*. Dover, New York, 1957.

[10] J. A. Stratton. *Electromagnetic Theory*. McGraw-Hill, New York, 1941.

[11] A. E. Neeves and M. H. Birnboim. Composite structures for the enhancement of nonlinear-optical susceptibility. *J. Opt. Soc. Am. B*, 6:787–796, 1989.

[12] R. B. Johnson and R. W. Christy. Optical constants of the noble metals. *Phys. Rev. B*, 6:4370–4379, 1972.

[13] M. Kerker and E. Matijević. Scattering of electromagnetic waves from concentric infinite cylinders. *J. Opt. Soc. Am.*, 51:506–508, 1961.

[14] M. M. Wind, J. Vliger, and D. Bedeaux. The polarizability of a truncated sphere on a substrate I. *Physica A*, 141A:33–57, 1987.

[15] T. Okamoto and Yamaguchi I. Optical absorption study of the surface plasmon resonance in gold nanoparticles immobilized onto a gold substrate by self-assembly technique. *J. Phys. Chem. B*, 107:10321–10324, 2003.

[16] R. Ruppin. Optical absorption of two spheres. *J. Phys. Soc. Jpn.*, 58:1446–1451, 1989.

[17] G. Gupta, D. Tanaka, Y. Ito, D. Shibata, M. Shimojo, K. Furuya, K. Mitsui, and K. Kajikawa. Absorption spectroscopy of gold nanoisland films: Optical and structural characterization. *Nanotechnology*, 20:025703, 2009.

[18] G. Gupta, Y. Nakayama, K. Furuya, K. Mitsuishi, M. Shimojo, and K. Kajikawa. Cross-sectional transmission electron microscopy and optical characterization of gold nanoislands. *Jpn. J. Appl. Phys.*, 48:080207, 2009.

[19] M. G. Moharam and T. K. Gaylord. Rigorous coupled-wave analysis of planar-grating diffraction. *J. Opt. Soc. Am.*, 71:811–818, 1981.

[20] M. G. Moharam and T. K. Gaylord. Diffraction analysis of dielectric surface-relief gratings. *J. Opt. Soc. Am.*, 72:1385–1392, 1982.

[21] M. G. Moharam and T. K. Gaylord. Rigorous coupled-wave analysis of grating diffraction– *E*-mode polarization and losses. *J. Opt. Soc. Am.*, 73:451–455, 1983.

[22] M. G. Moharam and T. K. Gaylord. Rigorous coupled-wave analysis of metallic surface-relief gratings. *J. Opt. Soc. Am. A*, 3:1780–1787, 1986.

[23] L. Li and C. W. Haggans. Convergence of the coupled-wave method for metallic lamellar diffraction gratings. *J. Opt. Soc. Am. A*, 10:1184–1189, 1993.

[24] M. G. Moharam, E. B. Grann, and D. A. Pommet. Formulation for stable and efficient implementation of the rigorous coupled-wave analysis of binary grating. *J. Opt. Soc. Am. A*, 12:1068–1076, 1995.

[25] G. Granet and B. Guizal. Efficient implementation of the coupled-wave method for metallic lamellar gratings in tm polarization. *J. Opt. Soc. Am. A*, 13:1019–1023, 1996.

[26] P. Lalanne and G. M. Morris. Highly improved convergence of the coupled-wave method for tm polarization. *J. Opt. Soc. Am. A*, 13:779–784, 1996.

[27] L. Li. Formulation and comparison of two recursive matrix algorithms for modeling layered diffraction gratings. *J. Opt. Soc. Am. A*, 13:1024–1035, 1996.

[28] P. Lalanne. Improved formulation of the coupled-wave method for two-dimensional gratings. *J. Opt. Soc. Am. A*, 14:1592–1598, 1997.

[29] E. Popov, M. Nevière, B. Gralak, and G. Tayeb. Staircase approximation validity for arbitrary-shaped gratings. *J. Opt. Soc. Am. A*, 19:33–42, 2002.

[30] M. Nevière and E. Popov. *Light Propagation in Periodic Media*. Marcel Dekker, New York, 2003.

[31] L. Li. Note on the S-matrix propagation algorithm. *J. Opt. Soc. Am. A*, 20:655–661, 2003.

[32] M. G. Moharam, D. A. Pommet, E. B. Grann, and T. K. Gaylord. Stable implementation of the rigorous coupled-wave analysis for surface-relief gratings: Enhanced transmittance matrix approach. *J. Opt. Soc. Am. A*, 12:1077–1086, 1995.

[33] L. Li. Bremmer series, R-matrix propagation algorithm, and numerical modeling of diffraction gratings. *J. Opt. Soc. Am. A*, 11:2829–2836, 1994.

[34] T. Vallius, J. Tervo, P. Vahimaa, and J. Turunen. Electromagnetic field computation in semiconductor laser resonators. *J. Opt. Soc. Am. A*, 23:906–911, 2006.

[35] L. Li. New formulation of the fourier modal method for crossed surface-relief gratings. *J. Opt. Soc. Am. A*, 14:2758–2767, 1997.

[36] K. S. Yee. Numerical solution of initial boundary value problems involving maxwell's equations in isotropic media. *IEEE Trans. Antennas Propagat.*, 14:302–307, 1966.

[37] A. Taflove and S. C. Hagness. *Computational Electrodynamics: The Finite-Difference Time-Domain Method*, 3rd ed. Artech House, Boston, 2005.

[38] M. Okoniewski, M. Mrozowski, and M. A. Stuchly. Simple treatment of multi-term dispersion in FDTD. *IEEE Microwave Guided Wave Lett.*, 7:121–123, 1997.

[39] V. G. Padalka and I. N. Shklyarevskii. Determination of the microcharacteristics of silver and gold from the infrared optical constants and the conductivity at 82 and 295°k. *Opt. Spectrosc.*, 11:285–288, 1961.

[40] J.-P. Berenger. A perfectly matched layer for the absorption of electromagnetic waves. *J. Comput. Phys.*, 114:185–200, 1994.

[41] S. D. Gedney. An anisotropic PML absorbing media for the FDTD simulation for fields in lossy and dispersive media. *Electromagnetics*, 16:399–415, 1996.

[42] W. C. Chew and W. H. Weedon. A 3D perfectly matched medium from modified Maxwell’s equations with stretched coordinates. *Microwave Opt. Tech. Lett.*, 7:599–604, 1994.

[43] S. D. Gedney. An anisotropic perfectly matched layer-absorbing medium for truncation of FDTD lattices. *IEEE Trans. Antennas and Propagation*, 44:1630–1639, 1996.

[44] J. A. Roden and S. D. Gedney. Convolution PML (CPML): An efficient FDTD implementation of the CFS-PML for arbitrary media. *Microwave Opt. Tech. Lett.*, 27:334–339, 2000.

[45] M. Kuzuoglu and R. Mittra. Frequency dependence of the constitutive parameters of causal perfectly matched anisotropic absorbers. *IEEE Microwave Guided Wave Lett.*, 6:447–449, 1996.

[46] S. D. Gedney. *Introduction to the Finite-Difference Time-Domain (FDTD) Method for Electromagnetics*. Mprgan & Claypool, 2011.

[47] L. Zhang and T. Seideman. Rigorous formulation of oblique incidence scattering from dispersive media. *Phys. Rev. B*, 82:155117, 2010.

[48] Y.-N. Jiang, D.-B. Ge, and S.-J. Ding. Analysis of TF-SF boundary for 2D-FDTD with plane P-wave propagation in layered dispersive and lossy media. *Prog. Electromagn. Res.*, 83:157–172, 2008.

[49] I. R. Çapoğlu and G. S. Smith. A total-field/scattered-field plane-wave source for the FDTD analysis of layered media. *IEEE Tran. Anttenas Propag.*, 56:158–169, 2008.

[50] F. Yang, J. Chen, R. Qiang, and A. Elsherbeni. A simple and efficient FDTD/PBC algorithm for scattering analysis of periodic structures. *Radio Sci.*, 42:RS4004, 2007.

[51] P. Harms, R. Mittra, and W. Ko. Implementation of the periodic boundary condition in the finite-difference time domain algorithm for FSS structures. *IEEE Trans. Antennas Propag.*, 42:1317–1324, 1994.

[52] J. A. Roden, S. D. Gedney, M. P. Kesler, J. G. Maloney, and P. H. Harms. Time-domain analysis of periodic structures at oblique incidence: Orthogonal and nonorthogonal FDTD implementations. *IEEE Trans. Microwave Theory Tech.*, 46:420–427, 1998.

## 参考文献

[54] D. Schurig. 使用FDTD模拟超材料的离法线入射情况。*Int. J. Numer. Model.*, 19:215–228, 2006.

[55] K. Umashankar and A. Taflove. 一种分析复杂物体电磁散射的新方法。*IEEE Trans. Electromagn. Compa.*, EMC-24:397–405, 1982.

[56] P. W. Zhai, C. H. Li, G. W. Kattawar, and P. Yang. FDTD远场散射振幅：表面积分法与体积分法的比较。*J. Quant. Spectrosc. Radiat. Transfer*, 106:590–594, 2007.

[57] R. J. Luebbers, K. S. Kunz, M. Shneider, and F. Hunsberger. 一种有限差分时域近场到远场的变换方法。*IEEE Trans. Antennas Propagat.*, 39:429–433, 1991.

[58] D. J. Robinson and J. B. Schneider. 论几何平均在FDTD近远场变换中的应用。*IEEE Trans. Antennas Propagat.*, 55:3204–3211, 2007.

[59] S. A. Maier. *等离激元学：基础与应用*. Springer, New York, 2007.

[60] A. H. Nuttall. 一些具有优异旁瓣特性的窗函数。*IEEE Trans. Acoust. Speech Signal Process.*, ASSP-29:84–91, 1981.

[61] B. T. Draine and P. J. Flatau. 用于散射计算的离散偶极近似。*J. Opt. Soc. Am. A*, 11:1491–1499, 1994.

[62] M. A. Yurkin, V. P. Maltsevb, and A. G. Hoekstra. 用于模拟远大于波长的粒子光散射的离散偶极近似。*J. Quantitative Spectroscopy & Radiative Transfer*, 106:546–557, 2007.

[63] B. T. Draine and J. Goodman. 超越克劳修斯-莫索提近似：可极化点阵上的波传播与离散偶极近似。*Astrophys. J.*, 405:685–697, 1993.

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 索引

- 吸收截面 37, 40, 179
- 吸收效率 37, 56
- ADE方法 131
- 辅助衍射方程 132
- 辅助衍射方程方法 131
- Berreman矢量 25
- 双轴介质 21
- 双球体 75
- 布儒斯特角 8
- 中心差分 120
- CFS-PML 145
- 雪茄形 65
- 圆偏振效率因子 198
- 克劳修斯-莫索提关系 197
- 复频移完美匹配层 145
- 锥形衍射 103
- 逆变矢量 111
- 核壳结构 39, 60, 69
- 库朗条件 125
- 协变矢量 111
- 临界角 9
- 阻尼谐振荡 182
- DDA 195
- DDSCAT 195
- 退极化场系数 65
- 衍射级次 83
- 偶极模式 189
- 色散关系 2
- E单元 125
- 离心率 66
- 有效介质近似 26
- 效率 37
- 本征传播模式 21
- 电流源 170
- 电偶极子 151
- ENZ介质 134
- 消逝光 10
- 消逝波 85
- 消光截面 37, 49, 180
- 消光效率 37, 56
- 非寻常光 21
- 非寻常主折射率 21
- 非寻常折射率 21
- 高斯脉冲 168
- 网格色散 159
- 光栅常数 83
- H单元 125
- HMM 26
- 双曲超材料 26
- 强度 3
- 界面S矩阵 94
- 界面T矩阵 94
- 洛朗规则 90
- 层S矩阵 94
- 局域场 195
- 局域表面等离激元共振 36
- 长波近似 36
- 磁流源 170
- 米氏理论 36
- 模块 41
- 数值色散 159
- Nuttall窗 189
- 八极模式 192
- 寻常折射率 21
- 寻常光 21
- p偏振 3
- 薄饼形 65, 68
- PEC 127
- 穿透深度 11
- 理想电导体 127
- 理想磁导体 127
- 相位滞后效率 198
- 分段线性递归卷积方法 131
- PLRC方法 131
- PMC 129
- 极化率 36, 65
- 偏振 2
- 偏振效率因子 198
- 坡印廷矢量 2
- 四极模式 191
- 准静态近似 36
- R矩阵 93
- RC方法 131
- 电抗矩阵 93
- 递归卷积方法 131
- 反射系数 4
- 反射衍射效率 100
- 反射率 5
- 共振角 20
- 里卡蒂-贝塞尔函数 41, 49
- 旋转椭球体 65
- s偏振 3
- 散射截面 37, 40
- 散射效率 37, 56
- 六极模式 191
- 正弦-余弦方法 169
- 尺寸参数 38, 40, 56
- 斯涅尔定律 3
- 谱FDTD方法 169
- 分裂场方法 169
- 拉伸坐标公式 144
- 表面积分法 170
- 表面等离激元共振 20
- T矩阵 92
- T矩阵方法 92
- TE偏振 3
- TM偏振 3
- 托普利兹矩阵 85
- 全反射 10
- 传递矩阵 16, 24
- 透射系数 4
- 透射衍射效率 100
- 透射率 5
- 截断球体 77
- 单轴介质 21
- 单轴完美匹配层 144
- UPML 144
- 真空阻抗 2
- 体积分法 170
- 窗函数 189
- Yee网格 119