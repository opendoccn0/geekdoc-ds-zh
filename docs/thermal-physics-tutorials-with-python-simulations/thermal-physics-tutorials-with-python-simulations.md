

# 基于Python模拟的热物理学教程

Minjoon Kouh
Taejoon Kouh

本书以计算方法为辅助，对热物理学进行了易于理解的介绍，以补充经典热力学和统计力学的传统数学处理方式。它引导读者通过Python编程语言进行可视化和模拟，帮助他们发展自己的技术计算能力（包括数值和符号计算、优化、递归操作和可视化）。Python是一种高度可读且实用的编程语言，使得本书适合没有广泛编程经验的学生。

本书可作为为期一学期的本科热物理学课程的教材，也可作为以热物理学为重点示例的科学计算教程。本书还将吸引学习中级热力学的工程专业学生，以及希望了解如何将计算机编程技能应用于科学的计算机科学专业学生。

# 计算物理学丛书

丛书编辑：Steven A. Gottlieb 和 Rubin H. Landau

**并行科学与工程应用：Charm++方法**
*Laxmikant V. Kale, Abhinav Bhatele*

**数值编程导论：面向科学家和工程师的Python与C/C++实用指南**
*Titus A. Beu*

**物理学计算问题：基于Python的引导式解决方案**
*Rubin H. Landau, Manual José Páez*

**面向科学与工程的Python导论**
*David J. Pine*

**基于Python解决方案的热物理学教程**
*Minjoon Kouh 和 Taejoon Kouh*

有关本丛书的更多信息，请访问：[https://www.crcpress.com/Series-in-Computational-Physics/book-series/CRCSERCOMPHY](https://www.crcpress.com/Series-in-Computational-Physics/book-series/CRCSERCOMPHY)

# 基于Python模拟的热物理学教程

Minjoon Kouh 和 Taejoon Kouh

第一版于2023年由CRC出版社出版
地址：6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

以及CRC出版社
地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC出版社是Taylor & Francis Group, LLC的旗下品牌*

© 2023 Minjoon Kouh 和 Taejoon Kouh

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以本形式出版的许可，我们向版权所有者致歉。如果任何版权材料未被确认，请写信告知我们，以便我们在未来的任何重印中予以更正。

除美国版权法允许的情况外，未经出版商书面许可，不得以任何形式（无论是电子、机械或其他方式，无论是现在已知或未来发明的，包括影印、缩微拍摄和录制）或任何信息存储或检索系统，对本书的任何部分进行重印、复制、传输或利用。

如需获得影印或以电子方式使用本作品材料的许可，请访问 www.copyright.com 或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。对于CCC上不可用的作品，请联系 [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)。

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-25756-3 (精装)
ISBN: 978-1-032-26343-4 (平装)
ISBN: 978-1-003-28784-1 (电子书)

DOI: [10.1201/9781003287841](https://doi.org/10.1201/9781003287841)

由KnowledgeWorks Global Ltd.使用SFRM字体排版

*出版者注*：本书由作者提供的付印稿编制而成。

献给我们的父母，Yong Woo 和 Byung Ok Kouh

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 目录

前言

xi

第1章 ■ 计算 $\pi$

1

- 1.1 用多边形估算 $\pi$
- 1.2 用随机点估算 $\pi$

3
6

第一部分 经典热力学

第2章 ■ 气体动理论

13

- 2.1 入门
- 2.2 理想气体定律的推导
- 2.3 示例计算
- 2.4 进一步探索
- 2.5 温度

14
21
22
23
26

第3章 ■ 速度分布

29

- 3.1 粒子碰撞
- 3.2 一维示例
- 3.3 多重解
- 3.4 用代码寻找解
- 3.5 能量分布
- 3.6 经过大量碰撞事件后的能量分布

29
30
33
35
43
45

- 3.7 经过大量碰撞事件后的速度分布 51
- 3.8 关于更复杂编程项目的说明 55

第4章 ■ 热力学过程 57

- 4.1 状态与过程 57
- 4.2 绘图与数值积分 58
- 4.3 PV图 59
- 4.4 绝热过程 60
- 4.5 理想气体绝热过程 $PV^\gamma = \text{常数}$ 的证明 61
- 4.6 卡诺循环 64

第二部分 统计力学

第5章 ■ 统计力学的前提 73

- 5.1 类比：财富分布 73
- 5.2 数学符号 76
- 5.3 列举排列 77
- 5.4 可视化 78
- 5.5 计数练习 81
- 5.6 枚举所有可能性的代码（版本1） 83
- 5.7 枚举所有可能性的代码（版本2） 86
- 5.8 玻尔兹曼分布 89
- 5.9 数学：拉格朗日乘数法 90
- 5.10 数学：斯特林近似 90
- 5.11 回到玻尔兹曼分布 93

第6章 ■ 重温理想气体

- 6.1 一点量子力学
- 6.2 简并度
- 6.3 配分函数
- 6.4 理想气体的平均能量
- 6.5 可视化具有简并度的能级

第7章 ■ 重温热力学过程

- 7.1 复习
- 7.2 热力学过程
- 7.3 检验

第8章 ■ 熵、温度、能量及其他势

- 8.1 熵
- 8.2 热力学定律
- 8.3 温度作为能量与熵变化的比率
- 8.4 确定 $\beta = 1/k_BT$
- 8.5 数学：球体的体积
- 8.6 理想气体的熵
- 8.7 再论理想气体的熵
- 8.8 热力学系统其他度量的动机
- 8.9 四种热力学势：$U, H, F, G$
- 8.10 热力学关系

第三部分 示例

第9章 ■ 两态系统

- 9.1 动态情况
- 9.2 平衡势
- 9.3 动作电位
- 9.4 二极管

第10章 ■ 比热

- 10.1 比热的定义
- 10.2 两态系统
- 10.3 简谐振子（SHO）
- 10.4 能量和比热的温度依赖性
- 10.5 爱因斯坦固体模型

第11章 ■ 随机行走与引导行走

- 11.1 一维随机行走
- 11.2 二维随机行走
- 11.3 一个题外话
- 11.4 引导随机行走

附录

- 附录A：Python入门
- 附录B：Python编程基础
- 附录C：绘图
- 附录D：颜色
- 附录E：动画

后记

索引

# 前言

“做”物理是一项综合性的多模态活动，人们运用多种不同的智力工具和方法来思考自然现象。数学是物理学家最强大和最基本的工具之一，甚至可以被视为物理学的语言。然而，近年来，计算方法兴起，以补充和完善传统的物理学数学处理方式。由于新一代物理学家被期望精通现代计算工具，本教程旨在经典热力学和统计物理的背景下，介绍使用流行（截至2020年代）的编程语言Python进行数据可视化、建模和模拟的一些基本技能。

本书为每个编程示例提供了分步说明，无需Python的先前经验。如果你刚刚踏入Python的世界，Python语言的官方网站（[www.python.org](http://www.python.org)）是一个很好的起点。还有其他关于Python的资源，其中许多是免费且易于在线获取的。有多种方法可以设置你自己的计算环境，以便跟随本书中的代码。例如，你可以下载并安装Anaconda发行版，它包含一个交互式Jupyter Notebook环境以及关键的Python模块。你也可以使用基于云的Python环境，如Google Colab。更多信息请参见附录。

第2、3和4章涵盖了经典热力学的几个热门主题。第5和6章介绍了现代统计力学的前提。第7和8章在理想气体的背景下讨论了经典热力学与统计力学之间的联系。接下来的章节介绍了热力学系统的其他示例（两态系统、简谐振子和

## 关于作者

T. Kouh 在波士顿大学获得物理学学士学位，在布朗大学获得物理学硕士和博士学位。在罗德岛州普罗维登斯完成学业后，他回到马萨诸塞州波士顿，在波士顿大学航空航天与机械工程系担任博士后研究助理。他是韩国首尔国民大学纳米与电子物理系的正式教职员工，负责教授和指导本科生及研究生。他目前的研究涉及纳米机电系统的动力学，以及基于微小运动的快速可靠转换方法和创新应用的开发。

M. Kouh 拥有麻省理工学院物理学博士和学士学位，以及加州大学伯克利分校文学硕士学位。他在加利福尼亚州拉霍亚的索尔克生物研究所完成了博士后研究奖学金。他的研究包括灵长类动物视觉皮层的计算建模、神经反应的信息论分析、机器学习以及本科科学教育的教学创新。他在德鲁大学（新泽西州麦迪逊）教授过30多种不同的课程，包括两个海外学习项目。他的专业经历包括担任一项慈善计划的项目科学家、一家医疗人工智能初创公司的数据科学家以及一家软件公司的IT顾问。

## 致谢

T. Kouh 感谢国民大学纳米与电子物理系的教职员工以及他实验室的现任和前任学生给予的支持。与学生们就物理学各种主题进行的富有启发性和吸引力的讨论，促使他开始思考如何以引人入胜且有趣的方式来回答问题，这对于完成本书非常宝贵。他也感谢他的导师，布朗大学的 J. Valles 教授和波士顿大学的 K. Ekinci 教授，在他的学术生涯中给予指导，并向他展示了做物理学的乐趣。最后但同样重要的是，他最大最深的感谢献给他最亲爱的 Sarah。

M. Kouh 感谢德鲁大学物理系的同事们，R. Fenstermacher、J. Supplee、D. McGee、R. Murawski 和 B. Larson，以及他的学生们。他们帮助他从第一性原理和不同角度深入思考物理学。他感谢他的学术导师 T. Poggio 和 T. Sharpee，他们展示了计算方法的力量和广泛适用性，特别是当这些方法与数学和实验方法巧妙结合时。他的家人是他灵感和能量的持续源泉。谢谢你，Yumi、Chris 和 Cailyn！

## Taylor & Francis

Taylor & Francis 集团

http://taylorandfrancis.com

# 第 1 章

# 计算 $\pi$

本章介绍几个关键的编程术语和概念，同时我们进行一个热身练习：数值估算 $\pi$。这个重要的无理数以 $3.141592\cdots$ 开头，出现在许多数学情境中，并且可以用不同的方法进行估算。例如，通过巧妙的几何方法，可以将一个圆近似为一个精细的多边形，并计算圆的周长与直径之比，因为圆的周长除以直径等于 $\frac{2\pi r}{2r} = \pi$。或者，可以使用一个收敛到 $\pi$ 的无穷级数。$^{\dagger}$

也许获得 $\pi$ 值最简单的方法之一是利用 $\cos \pi = -1$ 这一事实，这意味着 $\cos^{-1}(-1) = \arccos(-1) = \pi$。以下几行代码打印出反余弦函数的值，该值等于 $\pi$。Python 中的 `import` 命令通过“导入”或允许访问其他模块或库来扩展调用脚本的功能。这里，`import math` 命令导入了数学库 `math`，其中包含许多预定义的数学函数和公式，例如反余弦函数 `acos()`。

```
# 代码块 1.1

import math
print(math.acos(-1))
```

3.141592653589793

> $^{\dagger}$关于这些方法，请参阅 Veritasium 的视频“改变圆周率的发现”，网址为 www.youtube.com/watch?v=gMlf1ELvRzc。

# 2 ■ 使用 Python 模拟的热物理教程 (TPTPS)

让我们介绍其他编程语法和有用的数值工具。下一段代码导入了我们将在本书中依赖的另外两个模块。第一行（import numpy）使我们能够高效地处理向量、矩阵或多维数组。numpy 或 NumPy 代表数值 Python。短语 `as np` 允许我们使用一个简短易记的名称 `np` 来引用导入的 numpy 模块。类似地，第二行（import matplotlib.pyplot as plt）使我们能够轻松地在代码中绘制图表和数据可视化。本书中的大多数代码示例几乎总是以这两个 import 语句开始。

```
# 代码块 1.2

import numpy as np
import matplotlib.pyplot as plt
```

让我们从几个简单的绘图开始。试着解读每一行代码的作用。你可以通过在行首添加或移除 `#` 来运行带或不带特定行的代码。

命令 `plt.plot((-1,1),(1,1),color='black', linewidth=5)` 绘制一条连接点 (-1,1) 和 (1,1) 的黑色水平线——这是正方形的上边——其余的边在随后的命令中使用 `plt.plot()` 类似地添加。`plt.xlim()` 和 `plt.ylim()` 用于设置 x 轴和 y 轴的范围。`plt.axis()` 根据命令中的参数控制绘图的轴属性。例如，通过在 `plt.axis()` 中使用 `equal`，我们可以生成一个 x 轴和 y 轴比例相等的绘图，而参数 `off` 将隐藏坐标轴。最后，`plt.savefig()` 和 `plt.show()` 允许我们保存和显示生成的绘图。

```
# 代码块 1.3
# 绘制一个边长为 2 的正方形。
plt.plot((-1,1),(1,1),color='black',linewidth=5)
plt.plot((1,1),(1,-1),color='gray',linewidth=10)
plt.plot((1,-1),(-1,-1),color='black',linewidth=5,linestyle='dashed')
plt.plot((-1,-1),(-1,1),color='gray',linewidth=5,linestyle='dotted')
plt.xlim((-2,2))
plt.ylim((-2,2))
plt.axis('equal')
plt.axis('off')
plt.savefig('fig_ch1_box.eps')
plt.show()
```

## 1.1 使用多边形估算 $\pi$

为了绘制一个近似圆的图形，让我们创建一个角度 $\theta$ 值的数组，这些值在 0 到 $2\pi$ 弧度之间，步长为小的 $\Delta\theta$。然后，单位圆（半径 = 1）的坐标由以下公式给出：$(x, y) = (\cos\theta, \sin\theta)$。我们可以用短线连接这些连续的点，这些线共同近似一个圆。

```
# 代码块 1.4

pi = 3.141592
delta_theta = 0.4
theta = np.arange(0,2*pi+delta_theta,delta_theta)
x = np.cos(theta)
y = np.sin(theta)

N = len(theta)
print("Number of data points = %d"%N)
for i in range(N-1):
    plt.plot((x[i],x[i+1]),(y[i],y[i+1]),color='black')

# 将最后一个点连接到第一个点。
plt.plot((x[-1],x[0]),(y[-1],y[0]),color='black')
```

```
# 在多边形周围画一个框。
plt.plot((-1,1),(1,1),color='gray')
plt.plot((1,1),(1,-1),color='gray')
plt.plot((1,-1),(-1,-1),color='gray')
plt.plot((-1,-1),(-1,1),color='gray')
plt.xlim((-2,2))
plt.ylim((-2,2))
plt.axis('equal')
plt.axis('off')
plt.savefig('fig_ch1_draw_circle.eps')
plt.show()
```

数据点数量 = 17

图 1.2

让我们回顾一下上面代码中的几个关键行。等号 `=` 将右边的值赋给左边的变量。因此，**pi = 3.141592** 意味着名为 **pi** 的变量被赋值为 3.141592。类似地，变量 **delta_theta** 被赋值为 0.4（弧度），这个值可以设置得更小以创建更精细的多边形。

**theta = np.arange(0, 2*pi+delta_theta, delta_theta)** 这行代码做了很多事情。这里，我们正在创建一个数字数组或向量，并将其赋值给名为 **theta** 的变量。这个数组是用之前导入的 **numpy** 模块创建的。由于我们使用了昵称 **np** 来导入 **numpy**，我们可以访问一个非常在**numpy**模块中，可以使用**arange()**函数，通常写作**np.arange()**。**arange()**函数通过括号内的三个数字来创建一个数字数组。第一个数字指定范围的起点（包含），第二个数字指定终点（不包含），第三个数字指定连续数字之间的间隔。例如，**np.arange(0,1,0.2)**会生成一个包含数字0、0.2、0.4、0.6和0.8的数组。另一个类似的函数**range()**也经常使用，它不需要**numpy**模块，因此调用**range()**时无需在前面加上**np.**。它默认返回一个从零开始、增量为1的数字序列。**range(5)**返回0、1、2、3和4。

接下来的两行代码**x = np.cos(theta)**和**y = np.sin(theta)**使用**numpy**模块中的**cos()**和**sin()**函数，对角度值数组**theta**执行计算$\cos \theta$和$\sin \theta$的数学运算。因此，得到的变量**x**和**y**也是一个数字数组。

**len()**函数返回数组的长度，因此**N = len(theta)**将**theta**数组中的元素数量赋值给变量**N**。这很有用，因为在接下来的几行代码中，我们将绘制多边形中两个连续点之间的连线。**for i in range(N-1):**被称为**for循环**，当变量**i**从0（包含）到N-1（不包含）变化时，它会在其缩进的代码块中重复执行相同的操作。我们使用**i**作为索引来访问数组**x**和**y**的每个元素。例如，**x[i]**指的是数组**x**的第i个元素。**x[i+1]**指的是下一个元素。因此，**plt.plot((x[i],x[i+1]),(y[i],y[i+1]))**在第i个和第i+1个元素之间绘制一条线。

数组的第一个元素索引为零，而不是一。第二个元素索引为一，依此类推。因此，数组**x**的最后一个元素通过**x[N-1]**（而不是**x[N]**）来访问，它也可以表示为**x[-1]**，这在不知道数组长度时很有用。倒数第二个元素是**x[-2]**。**plt.plot((x[-1],x[0]),(y[-1],y[0]))**在最后一个和第一个坐标之间绘制一条线。

现在，我们得到了一个近似圆形的多边形。我们可以通过计算多边形的总周长来估算$\pi$的值，这个周长应该接近圆的周长，即$2\pi r$。

## 6 ■ 使用Python模拟的热物理教程 (TPTPS)

```
# 代码块 1.5

# 计算多边形的周长，
# 通过累加两个连续点之间的距离。
d = 0 # 从零开始。
for i in range(N-1):
    # 持续累加下两个点之间的距离。
    d = d + np.sqrt((x[i]-x[i+1])**2 + (y[i]-y[i+1])**2)
# 最后加上第一个点和最后一个点之间的距离。
d = d + np.sqrt((x[-1]-x[0])**2 + (y[-1]-y[0])**2)

pi_estimate = d/2 # 因为对于单位圆，d = 2*pi*r，其中r=1
print('Our estimate of pi (with a polygon of %d sides)'%N)
print(pi_estimate)
```

Our estimate of pi (with a polygon of 17 sides)
3.237083436148559

在上面的代码块中，我们计算了两个连续点之间的欧几里得距离$\sqrt{(x_i - x_{i+1})^2 + (y_i - y_{i+1})^2}$，然后在**for循环**中使用变量**d**来跟踪总距离。为了获得更精确的估算，可以尝试减小**delta_theta**的值，并从头开始重新运行代码块。

## 1.2 使用随机点估算$\pi$

这是另一种估算$\pi$的方法，利用了圆的面积为$\pi r^2$这一事实。让我们考虑一个边长为2的正方形，其内切圆的半径$r$为1。正方形的面积为4，圆的面积为$\pi$。圆与正方形的面积之比为$\pi/4$。为了估算这个面积比，我们将在正方形内生成大量随机点，就像在盘子上均匀地撒盐或胡椒一样。这些点的位置将从均匀分布中生成。然后，我们可以比较内切圆内和正方形内的点数。*

> *我们可以想象在现实生活中进行这个模拟，通过投掷许多飞镖，并比较落在圆内的飞镖数量。估算的精度会随着飞镖数量的增加而提高，但谁会做这样的事情呢？请参阅Physics Girl YouTube频道上的“用飞镖计算Pi”（www.youtube.com/watch?v=M34T071SKGk）。

```
# 代码块 1.6

# 使用np.random.rand()生成0到1之间的随机数。
# 通过乘以2再减去1来扩展它们的范围，
# 使得所有点都位于边长为2的正方形内。

N = 5000 # 点的数量。
x = np.random.rand(N)*2-1
y = np.random.rand(N)*2-1

plt.scatter(x,y,s=5,color='black')
plt.xlim((-2,2))
plt.ylim((-2,2))
plt.axis('equal')
plt.axis('off')
plt.savefig('fig_ch1_random_num.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_21_0.png)

图 1.3

在上面的代码块中，通过**np.random.rand()**函数生成了大量（N = 5000）介于0和1之间的随机值。通过将这些值乘以2再减去1，可以轻松地操纵它们的范围，从而创建一个介于-1和1之间的值数组。

## 8 ■ 使用Python模拟的热物理教程 (TPTPS)

在下面的代码块中，每个点到原点的距离通过**dist = np.sqrt(x**2+y**2)**计算，因此**dist**也是一个数组。代码中的下一行**is_inside = dist < 1**将距离与常数1进行比较。如果距离确实小于1，则比较结果< 1为真（或布尔值为1），该点位于圆内。如果距离不小于1，则比较结果< 1为假（或布尔值为0）。因此，变量**is_inside**是一个布尔值数组（真/假或1/0），指示每个点是否位于圆内。最后，通过**np.sum(is_inside)**对该数组的值求和，我们可以计算出单位圆内的点数。

我们还注意到一种巧妙的选择性索引数组的方法。**x[dist<1]**返回数组**x**的一个子集，该子集满足**dist<1**的条件。换句话说，它返回位于圆内的点的**x**坐标。因此，**plt.scatter(x[dist<1],y[dist<1],color='black')**用黑色标记绘制圆内点的散点图。

有时将几行代码打包成一个函数会很方便，该函数接受输入参数并返回输出。在下面的代码块中，我们创建了一个自定义函数**estimate_pi()**，它接受一个可选的输入参数N，默认值为500。这个函数使用N个随机点来计算π的估算值。

```
# 代码块 1.7

# 计算每个点到原点的距离。
# 如果距离小于1，则该点在圆内。
dist = np.sqrt(x**2+y**2)
is_inside = dist < 1
N_inside = np.sum(is_inside)

# 基于点数的比例估算pi。
pi_estimate = 4*N_inside/N
print('Our estimate of pi (with %d random dots)'%N)
print(pi_estimate)

plt.scatter(x[dist<1],y[dist<1],s=5,c='black')
plt.scatter(x[dist>1],y[dist>1],s=5,c='#CCCCCC')
plt.xlim((-2,2))
plt.ylim((-2,2))
plt.axis('equal')
plt.axis('off')
plt.savefig('fig_ch1_pi_circle_square.eps')
plt.show()
```

Our estimate of pi (with 5000 random dots)
3.1256

![](img/d6bd39320b0789a00d3e4ce0012d4483_23_0.png)

图 1.4

```
# 代码块 1.8

# 让我们定义一个函数，用于估算不同N值下的pi。
def estimate_pi (N=500):
    xy = np.random.rand(N,2)*2-1
    dist = np.sqrt(np.sum(xy**2,axis=1))
    pi_estimate = 4*np.sum(dist<1)/N
    return pi_estimate
```

我们将使用自定义函数**estimate_pi()**来研究对于不同的点数N，我们的π估算值有多好。我们将尝试**N**为100、500、1000、5000和10000。因为每次运行我们都会选择**N**个随机值，所以对于每个**N**，我们将进行30次（**N_trial**）π的估算。

最后一个代码块展示了如何处理二维数组。数组**result**存储每次模拟的结果。它被初始化为一个包含30行（**N_trial**）和5列（**len(N_range)**）的零数组。其内容通过嵌套**for循环**中的命令**result[trial,i] = pi_estimate**进行更新，这些循环独立地递增索引**trial**和**i**。这段代码还使用了**enumerate()**，这是一个内置的Python函数，它遍历数组的元素并带有相应的索引值。最终的图表如预期所示，

## 10 ■ 使用Python模拟的热物理教程（TPTPS）

随着N值增大，估算结果更加一致，或者说估算值的分布范围更小。

```python
# 代码块 1.9

N_range = [100,500,1000,5000,10000]
N_trial = 30
result = np.zeros((N_trial,len(N_range)))
for i, N in enumerate(N_range):
    for trial in range(N_trial):
        pi_estimate = estimate_pi(N)
        result[trial,i] = pi_estimate
    plt.scatter(i+np.zeros(N_trial)+1,result[:,i],color='gray')
# 叠加一个箱线图（也称为须图）。
plt.boxplot(result)
plt.xticks(ticks=np.arange(len(N_range))+1,labels=N_range)
plt.xlabel('N')
plt.ylabel('Estimate of $\pi$')
plt.savefig('fig_ch1_boxplot.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_24_0.png)

图 1.5

# I
---
经典热力学

![](img/d6bd39320b0789a00d3e4ce0012d4483_26_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 第2章

# 气体动理论

气体由许多微小运动粒子构成的观点如今对我们来说显而易见，但这一观点经过了数个世纪的科学探索才被接受为经过验证的理论。我们称这一观点为“气体动理论”。它是物理学的一个重大突破，连接了两个不同的知识领域：经典力学（通常处理单个粒子的力、动量和动能）和热力学（处理气体的压强、体积和温度）。

气体动理论的关键见解包括温度的力学解释以及理想气体定律 $PV = nRT$ 的推导，其中 $P$ 是压强，$V$ 是体积，$T$ 是温度，$nR$ 与气体的量有关。更具体地说，$n$ 是气体的摩尔数，1摩尔相当于 $6.02 \times 10^{23}$ 个粒子（这个量被称为阿伏伽德罗常数 $N_A$）。比例常数 $R$ 被称为普适气体常数。有时，理想气体定律也写作 $PV = NkT$，其中 $N$ 是粒子数，$k$ 被称为玻尔兹曼常数。因此，$n = N/N_A$ 且 $N_A = R/k$。

正如我们将在本章中展示的，理想气体的压强是气体粒子与容器壁大量微观碰撞的宏观表现。气体温度直接与组成粒子的平均动能相关。打个比方，考虑一个由许多个人买卖产品的交易组成的市场经济。这些金融交易共同决定了市场的宏观状况，经济学家甚至可能将其描述为“过热”或“过冷”。

## 2.1 入门

让我们考虑一个简单的一维上下运动，其中粒子从初始位置 $y_0 = 0.5$ 开始，以恒定速度 $v = -0.1$ 运动。负速度表示粒子向下运动。在没有外力的情况下，粒子在不同时间的位置可以用 $y(t) = v \cdot t + y_0$ 描述。在下面的代码中，这个表达式被编码为 `y = v*t + y0`，这是最重要的一行。

当粒子在时间 $t = 5$ 时撞击到位置 $y = 0$ 的刚性墙壁时，它会反弹，没有任何能量损失。这个过程可以通过取粒子位置的绝对值 $|y(t)|$ 来数学表达，因为被限制在 $y = 0$ 墙壁处的粒子位置不能为负。粒子现在将具有正速度0.1。因此，$y$ 对 $t$ 的图呈V形。

```python
# 代码块 2.1

import numpy as np
import matplotlib.pyplot as plt

# 计算不同时间的位置。
t = np.arange(0,10,0.1)
v = -0.1 # 恒定速度
y0 = 0.5 # 初始位置
y = v*t + y0
y = np.abs(y) # 取绝对值。

plt.plot(t,y,color='black')
plt.xlabel('Time')
plt.ylabel('Position')
plt.savefig('fig_ch2_y_vs_t.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_29_0.png)

图 2.1

现在让我们将这段代码放入一个更通用和可重用的格式中，一个可以用不同参数调用的函数。下面实现了这样一个函数。我们将用一个小的增量 $dt$ 来更新粒子的位置，使得 $y(t + dt) = y(t) + v \cdot dt$。换句话说，经过短时间后，粒子从旧位置 $y(t)$ 移动到新位置 $y(t + dt)$，位移为 $v \cdot dt$。

在下面的代码中，我们使用一个 **for循环** 结构，以小的增量 **dt** 从 **tmin** 到 **tmax** 随时间更新粒子的位置。更新从初始位置 **y0** 开始。增量更新通过 **current_y = y[i] + current_v*dt** 完成。请注意，在这个 **for循环** 计算中使用 **time_range[1:]**，我们只考虑 **time_range** 数组中排除第一个元素（**tmin**）的元素，因为更新只需要针对后续时间进行。

当粒子撞到墙壁时，它会反弹，速度不变或动能不损失。只有其速度的符号翻转。在代码中，这个过程通过语句 **current_v = -current_v** 实现。第一个 **if语句** 处理与位于 **ymin** 的底部墙壁的碰撞事件，第二个 **if语句** 处理与位于 **ymax** 的顶部墙壁的碰撞。

## 16 ■ 使用Python模拟的热物理教程（TPTPS）

当粒子从原点（$y = 0$）的墙壁反弹时，简单地取位置的绝对值可以禁止负位置值，并阻止粒子穿透墙壁。然而，如果我们模拟与放置在原点以外某处的墙壁碰撞，则需要更仔细地更新粒子的位置。当粒子刚刚以负速度（$\text{current\_v} < 0$）撞击到底部墙壁时，计算 $\text{current\_y} = y[i] + \text{current\_v}*dt$ 将得到一个小于 $\text{ymin}$ 的值。因此，粒子的当前位置需要通过 $\text{current\_y} = \text{ymin} + (\text{ymin}-\text{current\_y})$ 进行校正。此命令正确计算出反弹粒子的位置在底部墙壁上方，距离为 $(\text{ymin}-\text{current\_y})$。当粒子撞击到 $\text{ymax}$ 处的顶部墙壁时，类似的计算 $\text{current\_y} = \text{ymax} - (\text{current\_y}-\text{ymax})$ 正确地将反弹粒子置于顶部墙壁下方。我们还通过在每个 $\text{if}$ 语句内将 $\text{Nbounce}$ 加一来跟踪反弹次数。

```python
# 代码块 2.2

def calculate_position (y0,v,ymin=0,ymax=1,
                       dt=0.01,tmin=0,tmax=10,plot=False):
    # ymin 和 ymax 是运动的边界（墙壁）。
    current_v = v
    time_range = np.arange(tmin,tmax,dt)
    y = np.zeros(len(time_range))
    y[0] = y0

    Nbounce = 0
    for i, t in enumerate(time_range[1:]):
        current_y = y[i] + current_v*dt # 更新位置。
        if current_y <= ymin:
            # 如果粒子撞击到底部墙壁。
            current_v = -current_v # 速度符号改变。
            current_y = ymin + (ymin - current_y)
            Nbounce = Nbounce+1
        if current_y >= ymax:
            # 如果粒子撞击到顶部墙壁。
            current_v = -current_v # 速度符号改变。
            current_y = ymax - (current_y - ymax)
            Nbounce = Nbounce+1
        y[i+1] = current_y
    if (plot):
        plt.plot(time_range,y,color='black')
        plt.xlabel('Time')
        plt.ylabel('Position')
        plt.savefig('fig_ch2_bounce.eps')
        plt.show()
    return y, time_range, Nbounce

# 获取返回的 y 和 Nbounce 值。
# 下划线符号 _ 忽略返回的值。
y, _, Nbounce = calculate_position(0.5,0.2,dt=0.1,tmax=30,
                                   plot=True)
print("Number of collisions with the wall: ", Nbounce)
```

Number of collisions with the wall: 6

![](img/d6bd39320b0789a00d3e4ce0012d4483_31_0.png)

图 2.2

我们可以在上述代码的基础上模拟多个粒子的运动。在下面的代码块中，有一个 **for** 循环，用于处理具有随机速度和初始位置的 *N* 个粒子。**np.random.randn(N)** 生成 *N* 个随机数，这些随机数取自均值为0、标准差为1的正态分布。因此，将其乘以0.5可以创建变化较小的随机数。（需要注意的是，气体粒子的速度不是正态分布，而是遵循麦克斯韦-玻尔兹曼分布。然而，无论分布类型如何，本章讨论的主要思想都成立。我们将在后面的章节中重新讨论这个话题。）

一系列介于最小和最大时间之间、步长为 **dt** 的时间戳可以通过 **t = np.arange(tmin,tmax,dt)** 创建。

## 18 ■ 使用Python模拟的热物理教程 (TPTPS)

在时间范围内，$N$个粒子的位置存储在一个名为**pos**的矩阵中，该矩阵的维度为$N \times T$，其中$T$是时间戳的数量，即`len(t)`。

```python
# 代码块 2.3

# 多个粒子。
N = 30
tmin = 0
tmax = 10
dt = 0.1
t = np.arange(tmin, tmax, dt)
pos = np.zeros((N, len(t)))  # 初始化矩阵。
Nbounce = np.zeros(N)

v = np.random.randn(N) * 0.5
y0 = np.random.rand(N)
for i in range(N):
    # pos[i,:] 引用数组pos的第i行。
    # 即第i个粒子在所有时间戳的位置。
    pos[i, :], _, Nbounce[i] = calculate_position(y0[i], v[i], dt=dt,
                                                  tmin=tmin, tmax=tmax)

plt.hist(v, color='black')
plt.xlabel('Velocity (m/sec)')
plt.ylabel('Number of Particles')
plt.title("Initial velocities (randomly chosen).")
plt.savefig('fig_ch2_v0_distrib.eps')
plt.show()

for i in range(N):
    plt.plot(t, pos[i, :], color='gray')
plt.xlabel('Time (sec)')
plt.ylabel('Position (m)')
plt.ylim((-0.1, 1.1))
plt.title('Position of $N$ particles versus time')
plt.savefig('fig_ch2_Nbounces.eps')
plt.show()

print("Do faster particles hit the walls more often?  Yes.")
plt.scatter(np.abs(v), Nbounce, color='gray')
plt.xlabel('Speed (m/sec) = |v|')
plt.ylabel('Number of Bounces')
plt.savefig('fig_ch2_bounce_vs_speed.eps')
plt.show()
```

![图 2.3](img/d6bd39320b0789a00d3e4ce0012d4483_33_0.png)

![图 2.4](img/d6bd39320b0789a00d3e4ce0012d4483_33_1.png)

尽管我们在上述模拟中使用的数字并非特指任何单位，但我们将假设它们具有标准单位：位置为米，时间为秒，速度为米/秒。我们将在每个坐标轴上标注适当的单位，以此来说明良好的绘图实践。

上述$N$粒子模拟的最后一个图表显示了碰撞次数与速度之间的线性关系。这种关系源于一个简单的事实：速度更快的粒子在两壁之间移动得更快，因此撞击这些墙壁的次数也更多。我们可以计算粒子完成一次往返所需的时间：

$$\Delta t = \frac{2L}{|v|},$$

其中$L$是两壁之间的距离（或**ymax-ymin**），$v$是粒子的速度。粒子在撞击同一面墙之前行进的距离为$2L$。碰撞频率为$1/\Delta t$，因此，碰撞次数与$|v|$成线性正比，如图2.5所示。

速度更快的粒子会更频繁地撞击墙壁吗？是的。

![图 2.5](img/d6bd39320b0789a00d3e4ce0012d4483_34_0.png)

## 2.2 理想气体定律的推导

现在让我们想象一位超级英雄，他强大的身体能够偏转反派从机关枪射出的一连串子弹。当这些子弹撞击并从我们的超级英雄身上弹开时，它们会对身体施加力。单个气体粒子对容器壁的微观碰撞同样会施加力，宏观上表现为压力。接下来，我们将从数学上发展这个想法并推导出理想气体定律。

当一个粒子从墙上弹回时，它的方向改变，速度从$-v$变为$v$（或从$v$变为$-v$）。这种速度变化，$\Delta v = v - (-v) = 2v$，源于墙壁对粒子施加的力。根据牛顿第三运动定律，粒子反过来对墙壁施加一个大小相等、方向相反的力。

根据牛顿第二运动定律，这个力$F$等于粒子的质量$m$乘以其加速度（速度变化率）$a$，所以$F = ma$。物体的加速度是速度的变化率，即$\frac{\Delta v}{\Delta t}$，我们之前也讨论过$\Delta t = 2L/|v|$。因此，

$$F_{\text{单个粒子}} = m \frac{\Delta v}{\Delta t} = m \frac{2v|v|}{2L}.$$

力的大小为$|F_{\text{单个粒子}}| = mv^2/L$。

由于有许多具有不同速度的粒子会与墙壁碰撞，我们应该考虑$N$个不同粒子施加的平均力。让我们使用一对尖括号$< \cdot >$的符号来表示平均量。那么，对于$N$个粒子对墙壁施加的平均总力：

$$< F > = N \frac{m < v^2 >}{L}.$$

通过将这个平均力除以墙壁的横截面积$A$，我们可以得到压力$P = F/A$。我们还注意到$V = LA$，其中$V$是容器的体积，所以

$$P = \frac{< F >}{A} = N \frac{m < v^2 >}{LA} = Nm \frac{< v^2 >}{V}.$$

我们可以将上述表达式重写为：

$PV = Nm < v^2 >$。

到目前为止，我们的讨论都是一维运动，所以$v$实际上是$v_x$，即总三维速度$\vec{v}$的水平分量。由于$|\vec{v}|^2 = v_x^2 + v_y^2 + v_z^2$，并且由于$x$维度并不比$y$或$z$维度更特殊，我们之前讨论的水平速度平方的平均值$< v^2 >$等于总速度平方平均值的三分之一$\frac{1}{3} < |\vec{v}|^2 >$。

我们的表达式变为

$PV = \frac{1}{3} Nm < |\vec{v}|^2 > = N \frac{2}{3} < \text{动能} >$，

其中我们确认了粒子的动能由$\frac{1}{2} m v^2$给出。

通过将此关系与理想气体定律$PV = NkT$进行比较，我们得出结论：

$< \text{动能} > = \frac{3}{2} kT$，

以及

$\sqrt{< |\vec{v}|^2 >} = v_{\text{rms}} = \sqrt{\frac{3kT}{m}}$。

换句话说，温度$T$是$N$个气体粒子平均动能的度量，其均方根（rms）速度为$\sqrt{3kT/m}$。这是气体动理论的主要结果。

## 2.3 示例计算

考虑1摩尔的氮气$N_2$，它是空气中含量最丰富的气体分子类型。每个$N_2$的质量为$4.68 \times 10^{-26}$ kg。在300 K（约室温）的温度下，平均均方根速度是多少？玻尔兹曼常数$k$的值为$1.38 \times 10^{-23}$ kg m$^2$ / sec$^2$ K。

答案：515 m/sec。还会有其他粒子以比此速度更快或更慢的速度运动。

假设一种情况，如果所有$N_2$粒子都以这个速度运动，并且它们在0.5秒内正面碰撞（即一维运动）撞击面积为$100 \text{ cm}^2$的墙壁，那么这些粒子对墙壁施加的压力是多少？

答案：这些粒子都会经历$2 \times 515 \text{ m/sec}$的速度变化和$a = \Delta v / \Delta t = 2060 \text{ m/sec}^2$的加速度。每个粒子将施加$ma$的力，由于有$N_A$个分子，压力将等于$5.80 \times 10^3 \text{ Pa}$。

## 2.4 进一步探索

以下代码块比较了平均值$< x >$和均方根值$x_{\text{rms}} = \sqrt{< x^2 >}$。如果$x$是一组$N$个数字$(x_1, x_2, ..., x_N)$，

$$< x > = \frac{x_1 + x_2 + ... + x_N}{N},$$

以及

$$x_{\text{rms}} = \sqrt{\frac{x_1^2 + x_2^2 + ... + x_N^2}{N}}.$$

```python
# 代码块 2.4

# 如何用numpy数组计算 <x> 和 x_rms。
import numpy as np

x = np.array([0, 1, 2, 3, 4])

# 你可以用下面这行代码尝试5个随机数。
#x = np.random.randn(5)

N = len(x)
print("Number of items = %d" % N)
print("x   = ", np.array2string(x, precision=3, sign=' '))
print("x^2 = ", np.array2string(x**2, precision=3, sign=' '))
print("<x>   = %4.3f" % (np.sum(x) / N))
print("<x^2> = %4.3f" % (np.sum(x**2) / N))
print("x_rms = %4.3f" % (np.sqrt(np.sum(x**2) / N)))
```

```
Number of items = 5
x   = [0 1 2 3 4]
x^2 = [ 0  1  4  9 16]
<x> = 2.000
<x^2> = 6.000
x_rms = 2.449
```

让我们用两种方法计算作用在墙上的力，使用我们对弹性碰撞的力学解释。一种计算力的方法是将多个粒子多次碰撞墙壁引起的动量变化$m\Delta v$相加，然后将总和除以时间$\Delta t$。另一种方法是使用之前推导出的结果之一，$< F >= N\frac{m<v^2>}{L}$。我们可以直接从固定时间点的粒子速度列表中计算$< v^2 >$。

换句话说，第一种方法需要在一个地方（即墙壁）长时间观察和测量碰撞事件。另一方面，第二种方法需要在某一时刻收集所有气体粒子在各处的速度值（即速度分布的快照）。两种方法得出的结果是一致的。

以下代码块计算了具有随机速度分布的N个粒子对墙壁施加的力。F1基于动量变化，F2基于速度平方的平均值。为了比较这两种不同的计算方法，还计算了F1和F2之间的百分比差异。

```python
# 代码块 2.5

N = 100  # 粒子数量

ymin = 0
ymax = 2

tmin = 0
tmax = 10
dt = 0.1

t = np.arange(tmin, tmax, dt)
Nbounce = np.zeros(N)

y0 = np.random.rand(N)
v = np.random.randn(N) * 2
v = np.sort(v)
for i in range(N):
    _, _, Nbounce[i] = calculate_position(y0[i], v[i], dt=dt,
                                          ymin=ymin, ymax=ymax,
```

## 2.5 温度

我们对理想气体定律的推导表明，温度与气体粒子的平均动能成正比，而平均动能又与 $v_{\text{rms}}^2$ 成正比。

在下面的代码块中，我们将比较 $T$ 和 $v_{\text{rms}}^2$。对于 $T$，我们将参考理想气体定律 $PV = NkT$，因此 $kT = PV/N$。量 $P$ 将通过测量模拟中 $N$ 个气体粒子单独碰撞产生的力来计算，正如我们之前所做的那样。然后，$PV = (F/A)(AL) = FL$，其中 $A$ 是墙壁的面积，$L$ 是两面墙之间的距离。

均方根速度 $v_{\text{rms}}$ 可以简单地通过 **np.sqrt(np.sum(v**2)/N)** 计算得出，因为在这个模拟中，每个粒子保持其速度不变。粒子只与墙壁碰撞，因此它们的速度始终是 $v$ 或 $-v$。在下一章中，我们将考虑粒子碰撞时会发生什么。

我们将通过生成不同大小的随机速度来模拟不同的温度值，这通过 **v = np.random.randn(N)*T** 实现，这样较高的 $T$ 会增加 $v_{\text{rms}}$。换句话说，更高的温度导致粒子运动更快，碰撞事件更多，这反过来又会表现为对墙壁的压力增加。

以下模拟验证了气体动理论在不同情况下都“有效”。模拟参数 T 通过 v = np.random.randn(N)*T 缩放速度范围，因此高 T 会增加 v_rms。正如结果图所示，PV/N 确实等于 m < v^2 > 或 mv_rms^2。数据点沿对角线分布。理想气体推导中的因子 3 在这里没有出现，因为我们的模拟是一维的。

```python
# Code Block 2.6

def run_with_different_T (T=1,N=100,m=1):
    ymin = 0
    ymax = 2
    L = ymax-ymin # distance between the walls.

    tmin=0
    tmax=10
    dt = 0.1

    t = np.arange(tmin,tmax,dt)
    Nbounce = np.zeros(N)
    v = np.random.randn(N)*T # T scales the v_rms.
    y0 = np.random.rand(N)
    v = np.sort(v)
    for i in range(N):
        _, _, Nbounce[i] = calculate_position(y0[i],v[i],dt=dt,
                                            ymin=ymin,ymax=ymax,
                                            tmin=tmin,tmax=tmax)
    delta_t = tmax - tmin
    delta_v = 2*np.abs(v)
    v_rms = np.sqrt(np.sum(v**2)/N)
    F = np.sum( Nbounce * delta_v / delta_t )*0.5
    PV = F*L
    return PV, v_rms

T_range = np.arange(0.1,5,0.2) # Range of temperatures to consider.
N = 100 # number of particles.
m = 1 # mass of each particle.

perc_diff = np.zeros(len(T_range))
maxval = 0 # keep track of max value for scaling the plot.
for i,T in enumerate(T_range):
    PV, v_rms = run_with_different_T(T=T,N=N,m=m)
    plt.scatter(m*v_rms**2,PV/N,color='black')
    # Calculate percent difference as (A-B)/average(A,B)*100.
    perc_diff[i] = (m*v_rms**2 - PV/N)*2/(m*v_rms**2+PV/N)*100
    if maxval < PV/N:
        maxval = PV/N
```

```python
# Draw a diagonal line.
plt.plot([0,maxval*1.1],[0,maxval*1.1],color='black',linewidth=1)
plt.xlabel('m*v_rms^2')
plt.ylabel('PV/N')
plt.axis('square')
plt.savefig('fig_ch2_KineticTheorySummary.eps')
plt.show()

print("Mean Percent Difference = %3.2f"%np.mean(perc_diff))
```

平均百分比差异 = 1.49

![](img/d6bd39320b0789a00d3e4ce0012d4483_42_0.png)

图 2.6

总之，气体动理论成功地解释了理想气体的宏观性质（$P$ 和 $T$）是如何从微观事件中产生的。气体压力来自于容器与气体分子之间大量的弹性碰撞。气体的温度是气体粒子平均动能的体现。

# 第 3 章

## 速度分布

### 3.1 粒子碰撞

粒子的运动可以用其速度 $\vec{v}$ 来描述，这是一个具有大小（运动快慢）和方向（朝向何处）的矢量量。粒子的速度 $\vec{v}$ 和质量 $m$ 决定了粒子的动量（$\vec{p} = m\vec{v}$）和动能（$mv^2/2$）。注意，$v$ 上方没有箭头表示矢量的大小，即 $|\vec{v}|$。当两个粒子在弹性碰撞中相遇时，它们的动量和动能可能会改变，但它们的总动量和总动能是守恒的。

$m_1\vec{v}_{1, \text{ before}} + m_2\vec{v}_{2, \text{ before}} = m_1\vec{v}_{1, \text{ after}} + m_2\vec{v}_{2, \text{ after}}$

$\frac{1}{2}m_1v_{1, \text{ before}}^2 + \frac{1}{2}m_2v_{2, \text{ before}}^2 = \frac{1}{2}m_1v_{1, \text{ after}}^2 + \frac{1}{2}m_2v_{2, \text{ after}}^2$

由于 $\vec{v}$ 具有 $x$、$y$ 和 $z$ 分量 $v_x$、$v_y$ 和 $v_z$，上述方程也可以这样写出来。

$m_1v_{1x, \text{ before}} + m_2v_{2x, \text{ before}} = m_1v_{1x, \text{ after}} + m_2v_{2x, \text{ after}}$

$m_1v_{1y, \text{ before}} + m_2v_{2y, \text{ before}} = m_1v_{1y, \text{ after}} + m_2v_{2y, \text{ after}}$

$m_1v_{1z, \text{ before}} + m_2v_{2z, \text{ before}} = m_1v_{1z, \text{ after}} + m_2v_{2z, \text{ after}}$

$$\frac{1}{2}m_1(v_{1x, \text{ before}}^2 + v_{1y, \text{ before}}^2 + v_{1z, \text{ before}}^2)$$
$$+ \frac{1}{2}m_2(v_{2x, \text{ before}}^2 + v_{2y, \text{ before}}^2 + v_{2z, \text{ before}}^2)$$
$$=\frac{1}{2}m_1(v_{1x, \text{ after}}^2 + v_{1y, \text{ after}}^2 + v_{1z, \text{ after}}^2)$$
$$+ \frac{1}{2}m_2(v_{2x, \text{ after}}^2 + v_{2y, \text{ after}}^2 + v_{2z, \text{ after}}^2)$$

同时满足上述方程组的可能解有很多，因为有 12 个变量（三个空间维度和两个粒子在碰撞前后的条件），但只有四个关系式（三个动量守恒和一个能量守恒）来约束它们。

### 3.2 一维示例

让我们考虑两个粒子的正碰（一维碰撞）。由于我们假设在其他维度上没有运动（即碰撞前后 $v_y = v_z = 0$），我们可以只结合描述动量和动能守恒的两个方程。经过几行代数运算，我们可以求解出沿 $x$ 维度的碰撞后速度。

$$v_{1x, \text{ after}} = \frac{m_1 - m_2}{m_1 + m_2} v_{1x, \text{ before}} + \frac{2m_2}{m_1 + m_2} v_{2x, \text{ before}}$$
$$v_{2x, \text{ after}} = \frac{2m_1}{m_1 + m_2} v_{1x, \text{ before}} + \frac{m_2 - m_1}{m_1 + m_2} v_{2x, \text{ before}}$$

上述结果是对称的。当我们交换索引 1 和 2 时，得到的表达式在数学上保持不变，这是理所当然的，因为哪个粒子被称为 1 或 2 并没有什么特别之处。另一个有趣的考虑是交换“碰撞前”和“碰撞后”的区别，然后求解碰撞后的速度。经过几行代数运算，我们再次得到数学上相同的表达式，这也是理所当然的，因为粒子碰撞在时间反演下是对称的。这意味着粒子碰撞的时间反演过程是可能的。如果两个速度分别为 $v_{1x, \text{ after}}$ 和 $v_{2x, \text{ after}}$ 的粒子发生碰撞当它们相互碰撞时，碰撞后的速度分别为 $v_{1x, \text{ before}}$ 和 $v_{2x, \text{ before}}$。请注意，我将碰撞后的速度标记为“before”并非笔误，因为我们正在考虑一个时间反转的碰撞事件。如果我们录制一段微观粒子碰撞的影片并将其倒放，它看起来在物理上与原始影片同样合理，因为动量和动能守恒定律依然成立。（思考时间反转的另一种方式是在运动方程中将 $t$ 替换为 $-t$，并注意到这个额外的负号不会改变方程。）

那么，深刻的问题在于，为什么我们宏观体验到的时间具有箭头或方向性。例如，一团集中的气体会扩散到空间中，就像香水瓶的气味会弥漫到整个房间，而不是反过来。这个问题将在后续章节中讨论，届时我们将进一步发展对各种物理现象的统计描述。

作为一个有趣的两粒子碰撞案例，让我们考虑 $m_2 >> m_1$ 且 $v_{2x, \text{ before}} = 0$ 的情况。那么，我们会得到合理的结果：$v_{1x, \text{ after}} = -v_{1x, \text{ before}}$ 和 $v_{2x, \text{ after}} = 0$。换句话说，$m_1$ 会从一个质量更大的粒子 $m_2$ 上反弹回来。另一个有趣的案例是 $m_1 = m_2$ 且 $v_{2x, \text{ before}} = 0$。我们得到 $v_{1x, \text{ after}} = 0$ 和 $v_{2x, \text{ after}} = v_{1x, \text{ before}}$。换句话说，第一个粒子停止运动，第二个粒子以与第一个粒子碰撞前相同的速度被踢出。我们有时会在台球桌上看到这种类型的碰撞，当白色母球撞击一个静止的球，将所有动量传递给那个球，并立即停止。最后一个例子是 $m_1 = m_2$ 且 $v_{1x, \text{ before}} = -v_{2x, \text{ before}}$，其中两个粒子以相同的动量相向运动。这次碰撞使每个粒子以相同的速度向相反方向运动。

以下代码以编程方式绘制了这三个例子的示意图。碰撞后速度的计算在函数 `headon_collision()` 中实现。绘图程序封装在函数 `plot_pre_post_collision()` 中，该函数将图形窗口分为两个子图。左子图绘制碰撞前的条件，右子图显示碰撞后的条件。每个粒子使用 `scatter()` 命令放置，其速度使用 `arrow()` 命令绘制。使用 `for` 循环为构建每个子图发出相同的命令。

## 32 ■ 使用 Python 模拟的热物理教程 (TPTPS)

以下代码还说明了 **assert** 命令的使用，该命令可用于检查测试用例并可能捕获编程错误。

```python
# Code Block 3.1

import matplotlib.pyplot as plt

def headon_collision (u1,u2,m1,m2):
    # u1 and u2: pre-collision velocities
    # v1 and v2: post-collision velocities
    v1 = ((m1-m2)*u1 + 2*m2*u2)/(m1+m2)
    v2 = (2*m1*u1 + (m2-m1)*u2)/(m1+m2)
    return v1, v2

def plot_pre_post_collision(velocity1,velocity2,m1,m2):
    x1, x2 = (-1,1) # Location on m1 and m2.
    y = 1 # Arbitrary location along y.
    marker_size = 100
    scale = 0.5 # the length scale of the velocity arrow.
    title_str = ('Before','After')
    c1 = 'black'
    c2 = 'gray'
    fig,ax = plt.subplots(1,2,figsize=(8,1))
    for i in range(2):
        ax[i].scatter(x1,y,s=marker_size,color=c1)
        ax[i].scatter(x2,y,s=marker_size,color=c2)
        # Draw an arrow if the velocity is not too small.
        if abs(velocity1[i])>0.01:
            ax[i].arrow(x1,y,velocity1[i]*scale,0,color=c1,
                        head_width=0.1)
        if abs(velocity2[i])>0.01:
            ax[i].arrow(x2,y,velocity2[i]*scale,0,color=c2,
                        head_width=0.1)
        ax[i].set_xlim((-2,2))
        ax[i].set_ylim((0.8,1.2))
        ax[i].set_title(title_str[i])
        ax[i].axis('off')
    plt.tight_layout()

print('Case 1: m2 is much more massive than m1 and is at rest.')
m1, m2 = (1, 2000) # Like an electron and a proton.
u1, u2 = (1, 0)
v1, v2 = headon_collision(u1,u2,m1,m2)
plot_pre_post_collision((u1,v1),(u2,v2),m1,m2)
plt.savefig('fig_ch3_collision_case1.eps')

print('Case 2: m1 = m2, and m2 is initially at rest.')
```

```python
m1, m2 = (1, 1)
u1, u2 = (1, 0)
v1, v2 = headon_collision(u1,u2,m1,m2)
plot_pre_post_collision((u1,v1),(u2,v2),m1,m2)
plt.savefig('fig_ch3_collision_case2.eps')
assert v1==0
assert v2==u1

print('Case 3: m1 = m2, and they move toward each other.')
m1, m2 = (1, 1)
u1, u2 = (1, -1)
v1, v2 = headon_collision(u1,u2,m1,m2)
plot_pre_post_collision((u1,v1),(u2,v2),m1,m2)
plt.savefig('fig_ch3_collision_case3.eps')
assert v1==-u1
assert v2==-u2
```

案例 1：m2 比 m1 质量大得多且处于静止状态。

![](img/d6bd39320b0789a00d3e4ce0012d4483_47_0.png)

案例 2：m1 = m2，且 m2 初始时静止。

![](img/d6bd39320b0789a00d3e4ce0012d4483_47_1.png)

案例 3：m1 = m2，且它们相向运动。

![](img/d6bd39320b0789a00d3e4ce0012d4483_47_2.png)

图 3.1

## 3.3 多重解

与只有一个解的简单一维例子不同，完整的三维碰撞有不止一个解。考虑两个质量相同 $m = 1$ 的相同粒子。不失一般性，我们可以假设第一个粒子沿 $x$ 方向以速度 1 运动，第二个粒子静止。

## 34 ■ 使用 Python 模拟的热物理教程 (TPTPS)

让我们使用以下符号来跟踪各种速度分量：

$$(\vec{v}_1, \vec{v}_2)_{\text{before}} = (v_{1x}, v_{1y}, v_{1z}, v_{2x}, v_{2y}, v_{2z})_{\text{before}} = (1, 0, 0, 0, 0, 0).$$

现在考虑以下速度集合：

$$(v_{1x}, v_{1y}, v_{1z}, v_{2x}, v_{2y}, v_{2z})_{\text{after}} = (0.9, 0.3, 0.0, 0.1, -0.3, 0.0).$$

我们可以验证每个维度上的动量守恒，因为

$$v_{1x, \text{ after}} + v_{2x, \text{ after}} = 0.9 + 0.1 = 1,$$
$$v_{1y, \text{ after}} + v_{2y, \text{ after}} = 0.3 - 0.3 = 0,$$
$$v_{1z, \text{ after}} + v_{2z, \text{ after}} = 0.$$

此外，碰撞后的总动能为

$$\frac{1}{2}m(v_{1x}^2 + v_{1y}^2 + v_{1z}^2 + v_{2x}^2 + v_{2y}^2 + v_{2z}^2)$$
$$=\frac{1}{2}(0.9^2 + 0.3^2 + 0.1^2 + 0.3^2)$$
$$=\frac{1}{2}(0.81 + 0.09 + 0.01 + 0.09)$$
$$=\frac{1}{2}(1.0^2),$$

这与初始动能 $\frac{1}{2}(1.0^2)$ 相同。

还有其他满足相同约束条件的数字集合：$(0.8, 0.4, 0.0, 0.2, -0.4, 0.0)$、$(0.5, 0.5, 0.0, 0.5, -0.5, 0.0)$、$(0.5, 0.0, -0.5, 0.5, 0.0, 0.5)$ 等等。

我们已经证明存在多个解。这里我们将进一步展示系统的总动能可以以不同的比例在两个粒子之间分配。

与之前一样，我们将使用一组六个数字来表示两个粒子的速度分量 $(v_{1x}, v_{1y}, v_{1z}, v_{2x}, v_{2y}, v_{2z})$，并假设碰撞前的速度为 $(1, 0, 0, 0, 0, 0)$。以下是碰撞后的速度以及动能比 $E_1 : E_2$ 的列表，该比值等于 $\frac{1}{2}m(v_{1x}^2 + v_{1y}^2 + v_{1z}^2) : \frac{1}{2}m(v_{2x}^2 + v_{2y}^2 + v_{2z}^2)$。

| 碰撞后的 $(v_{1x}, v_{1y}, v_{1z}, v_{2x}, v_{2y}, v_{2z})$ | $E_1 : E_2$ |
|---|---|
| $(+1.0, +0.0, +0.0, +0.0, +0.0, +0.0)$ | $1.0:0.0$ |
| $(+0.9, +0.3, +0.0, +0.1, -0.3, +0.0)$ | $0.9:0.1$ |
| $(+0.8, +0.4, +0.0, +0.2, -0.4, +0.0)$ | $0.8:0.2$ |
| $(+0.5, +0.5, +0.0, +0.5, -0.5, +0.0)$ | $0.5:0.5$ |
| $(+0.5, +0.3, +0.4, +0.5, -0.3, -0.4)$ | $0.5:0.5$ |
| $(+0.2, +0.4, +0.0, +0.8, -0.4, +0.0)$ | $0.2:0.8$ |
| $(+0.1, +0.3, +0.0, +0.9, -0.3, +0.0)$ | $0.1:0.9$ |
| $(+0.0, +0.0, +0.0, +1.0, +0.0, +0.0)$ | $0.0:0.1$ |
| $(+0.1, +0.3, +0.0, +0.9, -0.3, +0.0)$ | $0.1:0.9$ |
| $(+0.0, +0.0, +0.0, +1.0, +0.0, +0.0)$ | $0.0:0.1$ |

上述结果是可能的碰撞后速度，因为它们同时满足动量和能量守恒原理。不同的解在 $x$、$y$ 和 $z$ 速度分量上具有不同的值，表明这些粒子以不同的角度相向或相背运动。这些解还表明，根据这两个粒子以不同角度接近和反弹的方式，碰撞后的总动量和能量可能以许多不同的方式分配。第一个粒子可能最终获得大部分能量，第二个粒子也可能带着更多能量离开。

## 3.4 使用代码寻找解

在接下来的几段代码中，我们将系统而详尽地搜索可能的速度。尽管暴力搜索可能不是数学上最复杂或最优雅的方法，但在解析方法不易获得时，它可以作为依靠。

我们将开发几个版本的搜索代码，以便后续版本比之前的版本更快。主要思想将相同。我们将使用六个 **for** 循环遍历 $(v_{1x}, v_{1y}, v_{1z}, v_{2x}, v_{2y}, v_{2z})_{\text{after}}$ 的可能值，并检查它们是否共同满足动量和能量守恒原理。不同代码版本的改进将来自缩小搜索空间。打个比方，假设你试图在房子里找到丢失的钥匙，你可以通过只去你去过的地方来优化搜索。

最近。也就是说，如果你没去过浴室，就不要去那里找钥匙。

以下代码中有两个主要变量：**v_before** 和 **v_after**，每个变量包含六个数字，它们被放入单独的变量中以使代码更具可读性。例如，**v1x_b** 对应 $v_{1x, \text{before}}$，**v2z_a** 对应 $v_{2z, \text{after}}$。**v_before** 和 **v_after** 中的这六个数字中的每一个都可以使用 0 到 5 之间的索引值（0, 1, 2, 3, 4, 5）来访问。可以使用 `:` 符号访问多个值。例如，**v_before[:3]** 返回完整列表中的前三个值：**v_before[0]**、**v_before[1]** 和 **v_before[2]**，从索引 0 开始，到索引 3 之前结束。这三个值是 **v1x_b**、**v1y_b** 和 **v1z_b**。类似地，**v_before[3:]** 返回剩余的三个值，从索引 3 开始，它们被分配给 **v2x_b**、**v2y_b** 和 **v2z_b**。

我们可以通过询问碰撞前速度之和与碰撞后速度之和的差值是否为零来检查动量守恒。然而，数值没有无限精度。例如，我们知道像 $\sqrt{2}$、$\pi$ 和 $1/3$ 这样的数字在它们的十进制表示中是无限长的，例如 1.414...、3.141592... 和 0.333...，但典型的数值计算处理固定数量的小数点，可能会产生小但非零的舍入误差。（请注意，存在处理无限精度或任意精度算术的方法，我们这里不使用。）因此，在我们的实现中，我们将检查差值的绝对值是否小于一个相对微小的数字 **tol**，而不是将差值与零进行比较。

以下代码块说明了这个想法：`if (num1-num2)==0:` 检查 **num1** 和 **num2** 在数值上是否相同，而 `if abs(num1-num2)<tol:` 检查这两个值是否在容差阈值 **tol** 内足够接近。

```
# Code Block 3.2

# Illustration of comparing two numbers,
# while considering limited numerical precision.

num1 = 1.0/3.0
num2 = 0.33333333
tol = 0.0001

print('Compare two numbers')
print('num1 = ',num1)
print('num2 = ',num2)

if (num1-num2)==0:
    print('num1 is equal to num2.')
else:
    if abs(num1-num2)<tol:
        print('num1 is practically equal to num2.')
    else:
        print('num1 is not equal to num2.')
```

比较两个数字
num1 = 0.3333333333333333
num2 = 0.33333333
num1 实际上等于 num2。

在以下函数 `is_conserved()` 中，`if np.abs((v1x_b+v2x_b) - (v1x_a+v2x_a) ) < tol:` 检查沿 x 方向的动量是否在数值容差阈值内守恒。请注意，我们假设所有粒子的质量相同，因此我们可以只比较速度，而不是质量与速度的乘积。类似地，`if np.abs(e_b - e_a) < tol:` 检查能量守恒。如果所有四个条件（3 个动量守恒和 1 个能量守恒）都通过，那么 `v_after` 就是一个解，因此 `is_conserved()` 函数返回 `True`，如果任何一项守恒检查失败，该函数返回 `False`。

```
# Code Block 3.3

import numpy as np

def is_conserved(v_before,v_after,tol=0.0001):
    v1x_b, v1y_b, v1z_b = v_before[:3]
    v2x_b, v2y_b, v2z_b = v_before[3:]
    v1x_a, v1y_a, v1z_a = v_after[:3]
    v2x_a, v2y_a, v2z_a = v_after[3:]

    # defining kinetic energy
    e_b = v1x_b**2+v1y_b**2+v1z_b**2+v2x_b**2+v2y_b**2+v2z_b**2
    e_a = v1x_a**2+v1y_a**2+v1z_a**2+v2x_a**2+v2y_a**2+v2z_a**2
    if np.abs( (v1x_b+v2x_b) - (v1x_a+v2x_a) ) < tol:
        if np.abs( (v1y_b+v2y_b) - (v1y_a+v2y_a) ) < tol:
            if np.abs( (v1z_b+v2z_b) - (v1z_a+v2z_a) ) < tol:
                if np.abs(e_b - e_a) < tol:
                    return True
    return False

# A few simple test cases.
v_before = np.array([1,0,0,0,0,0])
assert is_conserved(v_before,np.array([0,0,0,1,0,0]))==True
assert is_conserved(v_before,np.array([0,0,0,1.1,0,0]))==False
assert is_conserved(v_before,np.array([0.5,0.5,0,0.5,-0.5,0]))==True
assert is_conserved(v_before,np.array([0.5,0.5,0,0.5,0.5,0]))==False
```

以下代码块有一个函数 `generate_solutions_very_slow()`，它以 `v_before` 作为输入，并使用六个嵌套的 `for` 循环考虑六个不同速度值在 `-maxval` 和 `maxval` 之间的一系列可能值。这六个值被打包到 `v_after` 变量中，并传递给 `is_conserved()` 函数，该函数检查动量和能量是否守恒。如果 `v_after` 通过检查，它将被添加到名为 `solutions` 的列表中，然后考虑下一组数字。

要搜索的值范围由 `np.arange(-maxval,maxval+dv,dv)` 创建。最大值 `maxval` 由所有碰撞前速度的平方和的平方根给出：`np.sqrt(np.sum(np.array(v_before)**2))` 或 $\sqrt{|\vec{v}_{1, \text{before}}|^2 + |\vec{v}_{2, \text{before}}|^2}$，因为如果任何碰撞后的速度大于此值，能量守恒原理将不成立。例如，假设 `v_before` 是 $(1,0,0,0,0,0)$，因此 `maxval` 等于 1。那么如果 `v_after` 中的任何一个大于 1（假设为 $(1.1,0,0,0,0,0)$），碰撞后的动能将大于碰撞前的动能。因此，解只会在 `-maxval` 和 `maxval` 之间找到。

此函数中的另一个重要参数是 `dv`，它决定了我们将在该范围内搜索解的彻底程度。例如，假设 `maxval` = 1 且 `dv` = 0.5。那么，对于每个速度分量，我们将尝试五个不同的值：-1、-0.5、0、0.5 和 1。对于 `dv` = 0.1，我们将尝试 21 个值：-1、-0.9、-0.8、...、0.8、0.9 和 1。对于 `dv` = 0.01，有 201 个值。要考虑的值的数量与 1/dv 成正比。因为有六个嵌套的 **for** 循环，v_after 的可能组合总数呈指数增长，类似于 (1/dv)^6。这种指数行为使得 `generate_solutions_very_slow()` 非常慢且效率低下。对于 **maxval** = 1 和 dv = 0.5，此函数将处理超过 15625 (=5^6) 种情况。对于 dv = 0.1，情况数将超过 8500 万，而对于 dv = 0.01，数量将增加到超过 6.5×10^13。事实上，除非你能让计算机运行非常非常长的时间，否则不要使用此函数。

```
# Code Block 3.4

def generate_solutions_very_slow (v_before,dv=0.1):
    maxval = np.sqrt(np.sum(np.array(v_before)**2))
    num = 0
    solutions = list()
    for v1x in np.arange(-maxval,maxval+dv,dv):
        for v1y in np.arange(-maxval,maxval+dv,dv):
            for v1z in np.arange(-maxval,maxval+dv,dv):
                for v2x in np.arange(-maxval,maxval+dv,dv):
                    for v2y in np.arange(-maxval,maxval+dv,dv):
                        for v2z in np.arange(-maxval,maxval+dv,dv):
                            v_after = [v1x,v1y,v1z,v2x,v2y,v2z]
                            # keep track of number of trials.
                            num = num+1
                            if is_conserved(v_before,v_after):
                                solutions.append(v_after)
    return solutions, num

# You can make dv smaller,
# but the code will take a really long time.
dv = 0.5
solutions, num = generate_solutions_very_slow([1,0,0,0,0,0],dv=dv)
print("Number of solutions tried = ", num, ' with dv = ', dv)
assert num==(5**6)
```

尝试的解的数量 = 15625，dv = 0.5

以下函数 `generate_solutions()` 具有类似的六个嵌套 **for** 循环结构（用于考虑可能的碰撞后速度集）和一个 **if** 语句（用于检查守恒）。与之前实现的区别在于，它进一步缩小了搜索空间，因此代码运行速度显著加快。因为总能量需要守恒，内部的 **for** 循环考虑了剩余能量所能容纳的速度值范围。打个比方，假设我们有一群兄弟姐妹，他们总共得到 $100。最大的孩子（A）拿走一部分（比如 $40）并将剩余部分交给下一个最年长的（B），B从剩余资金中取出一部分，再将剩余部分交给下一个（C）。我们知道A+B+C=$100，因此B不可能拥有超过$60，因为A已经拿走了$40。

一个辅助函数**my_range()**为每个嵌套循环生成一个缩减的范围。在第一个**for循环**中，对于**v1x**，我们考虑**-maxval**和**maxval**之间的完整范围；但在第二个循环中，对于**v1y**，我们考虑一个更小的范围，因为**v1x**缩减了**v1y**可能值的范围。下一个循环对于**v1z**考虑的范围更小，因为**v1x**和**v1y**都占用了一部分能量，留给**v1z**的能量更少。因此，**my_range()**的输入参数从[0,0,0,0,0,0]开始，并逐步添加来自先前循环的贡献：[v1x,0,0,0,0,0]、[v1x,v1y,0,0,0,0]、[v1x,v1y,v1z,0,0,0]，依此类推。

缩减的范围由**np.arange(-new_maxval,new_maxval+dv,dv)**给出，其中**new_maxval**是剩余的能量量。它是**maxval**\*\*2-np.sum(np.array(trial)\*\*2)的平方根，其中**trial**是在先前的外部**for循环**中正在考虑的速度值集合。在上述兄弟类比中，这个**trial**将是记录年长兄弟已拿走多少钱的记录。

有几行代码可能需要一些澄清。**tmp_maxval**是**maxval**\*\*2-np.sum(np.array(trial)\*\*2)平方根的临时变量，由于罕见的不幸数值舍入误差，它可能略小于0，因此在这种情况下**my_sqrt()**函数返回零。

为什么我们可能会遇到这种情况？这是因为代码的编写方式使得我们考虑的任何试验解都来自**np.arange(-maxval,maxval+dv,dv)**的范围，这是一组均匀间隔的数字。如果新返回的**tmp_maxval**恰好是一个不包含在此离散集合中的数字，我们使用**np.argmin()**函数选择最接近的数字来确定**new_maxval**，从而引入了微小的数值不精确性。

与**generate_solutions_very_slow()**相比，这个新函数**generate_solutions()**是一个显著的改进。对于**maxval** = 1和**dv** = 0.1，慢速代码考虑超过8500万种可能性，而这个函数考虑5,827,203种可能性，速度提升了十倍以上。这种优化的几何洞察是：慢速代码在（六维）立方体的整个体积内搜索解，而新代码在（六维）球体的表面上搜索。

```python
# 代码块 3.5

def my_range(maxval,trial,dv):
    
    def my_sqrt (v):
        return np.sqrt(np.max([v,0]))
    
    def_range = np.arange(0,maxval+dv,dv) # 默认范围
    tmp_maxval = my_sqrt(maxval**2-np.sum(np.array(trial)**2))
    new_maxval = def_range[np.argmin(np.abs(def_range-tmp_maxval))]
    return np.arange(-new_maxval,new_maxval+dv,dv)

def generate_solutions (v_before,dv=0.1):
    maxval = np.sqrt(np.sum(np.array(v_before)**2))
    num = 0
    solutions = list()
    trial = [0,0,0,0,0,0]
    for v1x in my_range(maxval,trial,dv):
        trial = [v1x,0,0,0,0,0]
        for v1y in my_range(maxval,trial,dv):
            trial = [v1x,v1y,0,0,0,0]
            for v1z in my_range(maxval,trial,dv):
                trial = [v1x,v1y,v1z,0,0,0]
                for v2x in my_range(maxval,trial,dv):
                    trial = [v1x,v1y,v1z,v2x,0,0]
                    for v2y in my_range(maxval,trial,dv):
                        trial = [v1x,v1y,v1z,v2x,v2y,0]
                        for v2z in my_range(maxval,trial,dv):
                            trial = [v1x,v1y,v1z,v2x,v2y,v2z]
                            v_after = np.array(trial)
                            num = num+1
                            if is_conserved(v_before,v_after):
                                solutions.append(v_after)
    return solutions, num

dv = 0.5
solutions, num = generate_solutions([1,0,0,0,0,0],dv=dv)
print("Number of solutions tried = ", num, ' with dv = ', dv)
```

Number of solutions tried = 545 with dv = 0.5

## 42 ■ 使用Python模拟的热物理教程 (TPTPS)

这里展示了`generate_solutions()`的使用。一个辅助函数`print_solutions_neatly()`接收解列表并以固定宽度格式打印它们。`datetime`模块用于跟踪运行时间。

```python
# 代码块 3.6

from datetime import datetime

def print_solutions_neatly (solutions):
    for sol in np.array(solutions):
        print(np.array2string(sol, precision=2, suppress_small=True,
                              floatmode='fixed', sign=' '))
    return

# 碰撞前的速度。
v_before = [1,0,0,0,0,0] # [v1x,v1y,v1z,v2x,v2y,v2z]

# 设置搜索的分辨率。
# 推荐 dv = 0.1。
dv = 0.1
# 使用小的dv时，计算时间显著增加（数小时）。
#dv = 0.05

print("\n尝试 generate_solutions() 函数。")
print("开始于 ====> ", datetime.now().strftime("%H:%M:%S"))
solutions, num = generate_solutions (v_before,dv=dv)
print("结束于 ====> ", datetime.now().strftime("%H:%M:%S"))
print_solutions_neatly(solutions)
print("Number of solutions tried = ", num, ' with dv = ', dv)
```

尝试 generate_solutions() 函数。
开始于 ====> 10:25:45
结束于 ====> 10:26:34
[-0.00 -0.00 -0.00 1.00 -0.00 -0.00]
[ 0.10 -0.30 -0.00 0.90 0.30 -0.00]
[ 0.10 -0.00 -0.30 0.90 0.00 0.30]
[ 0.10 -0.00 0.30 0.90 0.00 -0.30]
[ 0.10 0.30 -0.00 0.90 -0.30 -0.00]
[ 0.20 -0.40 -0.00 0.80 0.40 -0.00]
[ 0.20 -0.00 -0.40 0.80 -0.00 0.40]
[ 0.20 -0.00 0.40 0.80 -0.00 -0.40]
[ 0.20 0.40 -0.00 0.80 -0.40 -0.00]
[ 0.50 -0.50 -0.00 0.50 0.50 -0.00]
[ 0.50 -0.40 -0.30 0.50 0.40 0.30]
[ 0.50 -0.40 0.30 0.50 0.40 -0.30]
[ 0.50 -0.30 -0.40 0.50 0.30 0.40]
[ 0.50 -0.30 0.40 0.50 0.30 -0.40]
[ 0.50 -0.00 -0.50 0.50 -0.00 0.50]
[ 0.50 -0.00 0.50 0.50 -0.00 -0.50]
[ 0.50 0.30 -0.40 0.50 -0.30 0.40]
[ 0.50 0.30 0.40 0.50 -0.30 -0.40]
[ 0.50 0.40 -0.30 0.50 -0.40 0.30]
[ 0.50 0.40 0.30 0.50 -0.40 -0.30]
[ 0.50 0.50 -0.00 0.50 -0.50 -0.00]
[ 0.80 -0.40 -0.00 0.20 0.40 -0.00]
[ 0.80 -0.00 -0.40 0.20 -0.00 0.40]
[ 0.80 -0.00 0.40 0.20 -0.00 -0.40]
[ 0.80 0.40 -0.00 0.20 -0.40 -0.00]
[ 0.90 -0.30 0.00 0.10 0.30 -0.00]
[ 0.90 -0.00 -0.30 0.10 0.00 0.30]
[ 0.90 -0.00 0.30 0.10 0.00 -0.30]
[ 0.90 0.30 0.00 0.10 -0.30 -0.00]
[ 1.00 -0.00 -0.00 -0.00 -0.00 -0.00]
Number of solutions tried =  5827203  with dv =  0.1
```

```python
# 代码块 3.7

# 较慢的函数。
# 如果你想尝试这个，请取消注释。
v_before = [1,0,0,0,0,0] # [v1x,v1y,v1z,v2x,v2y,v2z]
dv = 0.1
#print("\n尝试 generate_solutions_very_slow() 函数。")
#print("开始于 ====> ", datetime.now().strftime("%H:%M:%S"))
#solutions, num = generate_solutions_very_slow (v_before,dv=dv)
#print("结束于 ====> ", datetime.now().strftime("%H:%M:%S"))
#print_solutions_neatly(solutions)
#print("Number of solutions tried = ", num, ' with dv = ', dv)
```

## 3.5 能量分布

上述计算展示了双粒子碰撞问题的许多可能解。碰撞后的速度可能取各种值；因此，两个粒子在碰撞后可以以许多不同的方式分配总能量。如果一个购物者带着一定数量的现金进入商店，该购物者在其他日子可能花费不同金额的钱。购物者和商店持有的总现金应等于购物者的初始金额，但这笔总金额可以以许多不同的方式分配。

## 44 ■ 使用Python模拟的热物理教程 (TPTPS)

以下代码绘制了总能量分配的直方图。它计算能量比，即一个粒子带走的碰撞后动能除以碰撞前的总动能，

$$\frac{E_{1, \text{after}}}{E_{1, \text{before}} + E_{2, \text{before}}}$$

直方图显示，这个比值可以是0（如果所有碰撞后动能都给了第二个粒子）、0.5（如果能量平均分配）、1（如果第一个粒子拿走了碰撞后的所有动能），或其他值。

```python
# 代码块 3.8

# 绘制能量比的直方图。
energy_ratio = np.zeros((len(solutions),2))
for i, sol in enumerate(solutions):
    e_before = np.sum(np.array(v_before)**2)
    e1_after = np.sum(np.array(sol[:3])**2)
    e2_after = np.sum(np.array(sol[3:])**2)
    energy_ratio[i,0] = e1_after/e_before
    energy_ratio[i,1] = e2_after/e_before

# 为第一个粒子绘制直方图，使用
# energy_ratio数组第一列的值。
plt.hist(energy_ratio[:,0],bins=11)
plt.title('能量比直方图')
plt.xlabel('$E_1$ (after) / Total Energy')
plt.ylabel('Number')
plt.xticks((0,0.5,1))
plt.savefig('fig_ch3_energy_ratio_hist.eps')
plt.show()
```

## 3.6 多次碰撞事件后的能量分布

那么，一个有趣的问题是：许多粒子的能量是否存在一个稳定（即平衡）的分布？换句话说，即使最初只有一个粒子在运动，它也会与其他粒子碰撞，其动能将开始扩散并与其它粒子共享。随着时间的推移，速度分布曲线会波动，因为一个快速粒子可能被减速，而一个慢速粒子可能从与具有更高动能的粒子的随机碰撞中获得额外能量。经过足够长的时间后，结果表明这种分布会呈现出稳定的形状。

在接下来的模拟中，我们将基于之前观察到的能量以多种不同方式分裂的现象，通过随机分配能量来生成这种分布。作为初步步骤，让我们先编写一个随机选取两个粒子的代码。我们将使用 **np.random.randint()**，它可以在指定范围内选取随机整数值。例如，**np.random.randint(5, size=(10,2))** 将创建十对介于0到5之间的随机整数。

# 46 ■ 使用Python模拟的热物理教程 (TPTPS)

```python
# 代码块 3.9

N = 1000 # 粒子数量。
Tmax = 10 # 迭代次数（或选取次数）
random_picks = np.random.randint(N,size=(Tmax,2))
for t in range(Tmax):
    pick1 = random_picks[t,0]
    pick2 = random_picks[t,1]
    print("Random pick %2d = (%3d,%3d)"%(t,pick1,pick2))
```

Random pick 0 = (909,322)
Random pick 1 = (827,778)
Random pick 2 = (818,165)
Random pick 3 = (145,948)
Random pick 4 = (536,847)
Random pick 5 = (950, 65)
Random pick 6 = (609,213)
Random pick 7 = (123,756)
Random pick 8 = (293,440)
Random pick 9 = (170,308)

我们将开始模拟，其中随机选择两个粒子，在保持总能量不变的情况下交换它们的能量。结果会得到什么样的能量分布？在这个模拟中，我们使用 **np.random.randint()** 函数选取两个粒子 i 和 j。如果这两个粒子不同（如果 (i!=j):），则随机分配它们的总能量（e[i]+e[j]）。这种随机分配是通过选取一个介于0和1之间的数字（**p = np.random.rand()**）来实现的。这是一个简化假设，因为我们之前计算得到的能量分裂直方图并非均匀分布。尽管如此，它将我们的模拟简化为一行代码。

```python
# 代码块 3.10

import numpy as np
import matplotlib.pyplot as plt

# 模拟粒子随时间如何交换能量。

N = 1000 # 粒子数量
T = 2000 # 迭代次数。

e = np.zeros(N) # N个粒子的当前能量分布。
e_all = np.zeros((T,N)) # 随时间变化的能量分布。

# 用相同的能量初始化所有粒子。
e0 = 10
e = e + e0

# 这是另一种初始化能量分布的方法：
# 让一个粒子拥有所有能量。
#e = np.zeros(N)
#e[0] = e0*N

for t in range(T):
    e_all[t,:] = e

    # 选取一对粒子。
    i = np.random.randint(N)
    j = np.random.randint(N)
    if (i!=j):
        # 如果选择了两个不同的粒子，则交换能量。
        e_total = e[i]+e[j]
        p = np.random.rand() # 比例（介于0和1之间）
        e[i] = np.round(e_total*p) # 将一部分能量给i。
        e[j] = e_total-e[i] # 将剩余能量给j。
```

```python
# 代码块 3.11

# 显示开始和结束时的直方图。
def show_hist (e_all, t):
    T,N = e_all.shape
    width = 5
    maxlim = np.ceil(np.max(e_all)*width)/width
    bins = np.arange(0,maxlim,width)
    h, b = np.histogram(e_all[t,:], bins=bins)
    plt.bar(b[:-1],h/N,width=width,color='black')
    plt.ylim((0,1.1))
    plt.ylabel('粒子比例')
    plt.yticks((0,0.5,1))
    plt.xlabel('能量（任意单位）')
    plt.title('能量分布')

print('初始分布')
show_hist(e_all,0)
plt.savefig('fig_ch3_energy_dist_initial.eps')
plt.show()

print('长时间后的分布（平衡态）')
show_hist(e_all,-1)
plt.savefig('fig_ch3_energy_dist_final.eps')
plt.show()
```

# 48 ■ 使用Python模拟的热物理教程 (TPTPS)

初始分布

![](img/d6bd39320b0789a00d3e4ce0012d4483_62_0.png)

图 3.3

长时间后的分布（平衡态）

![](img/d6bd39320b0789a00d3e4ce0012d4483_62_1.png)

图 3.4

```python
# 代码块 3.12
# 显示随时间变化的直方图。

import numpy as np
import matplotlib.pyplot as plt

T,N = e_all.shape
width = 5
maxlim = np.ceil(np.max(e_all)*width)/width
bins = np.arange(0,maxlim,width)

nrow = 5
ncol = 5
fig, axes = plt.subplots(nrow,ncol,figsize=(8,8),
                        sharex=True,sharey=True)
step = int(T/(nrow*ncol))
for i in range(nrow):
    for j in range(ncol):
        ax = axes[i,j]
        t = (i*ncol + j)*step
        h, b = np.histogram(e_all[t,:], bins=bins)
        ax.bar(b[:-1],h/N,width=width,color='black')
        ax.set_title("t = %d"%t)
        ax.set_yticklabels([])
        ax.set_xticklabels([])
        ax.set_ylim((0,1.1))

# 在最后一个子图上放置坐标轴标签。
ax = axes[i,0]
ax.set_yticks((0,0.5,1))
ax.set_ylabel('粒子比例')
ax.set_xlabel('能量（任意单位）')
plt.tight_layout()
plt.savefig('fig_ch3_energy_dist_evolution.eps')
plt.show()
```

50 ■ 使用Python模拟的热物理教程 (TPTPS)

![](img/d6bd39320b0789a00d3e4ce0012d4483_64_0.png)

图 3.5 总结了结果。经过多次随机弹性碰撞的能量交换后，气体粒子以特定的方式共享和分配总能量。如直方图所示，能量 $\epsilon$ 的稳定分布看起来像一个指数函数，$e^{-\beta\epsilon}$。（注意，我们将使用 $\epsilon$ 表示能量的连续变量。）根据这种分布的形状，大多数粒子具有较小的能量，但某些粒子携带高动能的可能性是存在的。

我们将粒子具有介于 $\epsilon$ 和 $\epsilon + d\epsilon$ 之间的动能的概率写为 $P(\epsilon)d\epsilon$。$P(\epsilon)$ 称为概率密度函数。能量分布可以写为 $P(\epsilon)d\epsilon \propto e^{-\beta\epsilon}d\epsilon$，其中比例常数由归一化条件确定：

$1 = \int_{0}^{\infty} P(\epsilon)d\epsilon$。这个归一化源于任何粒子的能量必然介于0和 $\infty$ 之间的事实。

$P(\epsilon)$ 的指数行为也可以通过以下观察推断出来。考虑两个粒子的碰撞，碰撞前后的能量分别为 $(\epsilon_{1, \text{ before}}, \epsilon_{2, \text{ before}})$ 和 $(\epsilon_{1, \text{ after}}, \epsilon_{2, \text{ after}})$。碰撞的概率与各个概率的乘积成正比。此外，在平衡状态下，碰撞前后能量值互换的逆碰撞过程也应具有相同的概率。因此，我们有：

$P(\epsilon_{1, \text{ before}})P(\epsilon_{2, \text{ before}}) = P(\epsilon_{1, \text{ after}})P(\epsilon_{2, \text{ after}})$，

或

$\ln P(\epsilon_{1, \text{ before}}) + \ln P(\epsilon_{2, \text{ before}}) = \ln P(\epsilon_{1, \text{ after}}) + \ln P(\epsilon_{2, \text{ after}})$。

我们还要求能量守恒。

$\epsilon_{1, \text{ before}} + \epsilon_{2, \text{ before}} = \epsilon_{1, \text{ after}} + \epsilon_{2, \text{ after}}$。

通过观察最后两个表达式，我们可以推断出 $P(\epsilon) \propto e^{-\beta\epsilon}$。我们稍后将用更严格的证明回到这个结果。

## 3.7 多次碰撞事件后的速度分布

我们将在以下分析中假设一定的数学复杂性。我们将使用之前得到的指数能量分布结果，推导气体粒子的速度分布。

速度是三维空间中的一个向量，其大小 $|\vec{v}|$（或 $v$）是速率。因此，速度的分布涉及三维概率密度，而上面得到的能量分布是一维的。

## 3.8 关于一个更具雄心的编码项目的说明

更逼真地模拟粒子碰撞是可能的。这样的编码项目可能涉及以下步骤。

1.  $N$个粒子随机分布在体积$V$内（或为了便于用散点图可视化，分布在二维区域内）。它们被赋予随机的初始速度。
2.  在每个时间步，更新每个粒子的位置时需要考虑两个重要因素。首先，如果粒子撞到墙壁（即新位置超出了$V$的边界），则假设发生了与不可移动墙壁的弹性碰撞，粒子反弹回$V$内。其次，如果两个粒子靠得太近（即$|\vec{r}_1 - \vec{r}_2| < 2r$，其中$|\vec{r}_1 - \vec{r}_2|$是两个粒子之间的距离，$r$是每个粒子的半径），则假设发生了弹性碰撞，并通过应用能量和动量守恒原理来更新它们的位置和速度。
3.  向前运行模拟，并汇编速度分布，该分布会收敛到麦克斯韦-玻尔兹曼分布。

然而，不断更新$N$个粒子的位置并检查$N(N-1)/2$对粒子可能发生的碰撞，计算量非常大，因此还需要实现周到的搜索优化。†

> †有许多关于此类粒子动力学模拟的优秀教程和示例。参考如下：
-   Reducible的“构建碰撞模拟”：[www.youtube.com/watch?v=eED4bSkYCB8](http://www.youtube.com/watch?v=eED4bSkYCB8)
-   碰撞模拟可以调整以模拟流行病（如3B1B所做）：[www.youtube.com/watch?v=gxAa02rsdIs](http://www.youtube.com/watch?v=gxAa02rsdIs)
-   Python代码示例：[scipython.com/blog](http://scipython.com/blog)上的“二维麦克斯韦-玻尔兹曼分布”

# 第4章

## 热过程

### 4.1 状态与过程

前面的章节考察了理想气体模型，将其视为$N$个粒子在随机方向上飞行并相互碰撞的集合。这种气体动理论是一个令人满意的直观模型，因为这样的运动和碰撞在我们打台球、保龄球或冰壶时都很熟悉。在任何给定时间点，理想气体的状态可以用其当前的$P$（压强）、$V$（体积）和$T$（温度）值来指定。本章将考虑这些状态变量平滑变化的过程。这种变化可能来自向气体添加或移除热能，以及对气体施加力（例如，压缩容器）。

在许多可能的热过程中，有几个简单的过程特别重要且易于进行理论分析。等压过程处理的是$V$和$T$的变化，同时$P$保持不变（即，将气体置于一个容易膨胀或收缩的柔性容器中，使其与恒定的外部压力保持平衡）。前缀“iso”意为“相等”，“bar”是压强的一个旧单位。测量压强的仪器称为“气压计”。因此，“isobaric”意为“等压的”。

等温过程指的是在$T$保持不变的情况下，$V$和$P$的任何变化（即，将气体与温度不变的大型热库进行热接触）。等容过程指的是在$V$保持不变的情况下，$T$和$P$的任何变化（即，将气体置于不膨胀或收缩的刚性盒子中）。绝热过程指的是指没有向气体添加或移除热能（即，将气体隔离在隔热容器中）的情况。

理想气体的热力学过程通常被可视化为PV图（一个以P和V为坐标轴的图表）上的曲线。PhET的以下模拟是思考理想气体不同热力学过程的绝佳资源：[https://phet.colorado.edu/en/simulation/gas-properties](https://phet.colorado.edu/en/simulation/gas-properties)

## 4.2 绘图与数值积分

在我们深入探讨热力学过程的物理原理之前，让我们先熟悉一些绘图技巧。研究并尝试以下代码，以便理解每一行的作用。一个重要的经验是，使用**matplotlib.pyplot**模块可以轻松地叠加不同类型的图表（本例中是折线图和条形图）。

生成的图表直观地展示了如何通过许多宽度较小的矩形面积之和来近似计算函数曲线下的面积，即积分。这种数值积分方法在使用更小宽度的矩形时能提供更好的近似效果，但代价是计算中需要处理更多的项，因此运行时间更长。

```python
# Code Block 4.1

import numpy as np
import matplotlib.pyplot as plt

dx = 5
x = np.arange(0,100+dx,dx)
y = x**2/100

# Other functions you may try.
# y = np.log(0.01*x+0.1)+3
# y = 2*x + 150

# Calculate the area under curve
# by adding up the areas of the small rectangles.
A = np.sum(y)*dx
print('area under curve:', A)

plt.plot(x,y,'o-',color='k')
plt.bar(x,y,width=dx*0.85,color='gray')
# width = how wide each bar is.

plt.ylim([-dx, np.max(y)+dx])
plt.xlim([-dx, np.max(x)+dx])
plt.xlabel('x')
plt.ylabel('y')
plt.savefig('fig_ch4_numerical_integ.eps')
plt.show()
```

area under curve: 3587.5

![](img/d6bd39320b0789a00d3e4ce0012d4483_73_0.png)

图 4.1

## 4.3 PV图

热力学过程的研究与热机（如内燃机）的工程设计高度相关。在内燃机中，气体的膨胀以消耗热能为代价产生有用功（例如驱动汽车车轮旋转）。同样，可以设想气体被封闭在一个活塞内，该活塞可以在一个方向上以固定的横截面积$A$膨胀。气体施加的力为$PA$，如果气体推动活塞移动$dx$，则体积变化为$dV = Adx$。根据机械功的定义，膨胀气体所做的总功可以通过以下公式计算：

$$W = \int \vec{F} \cdot d\vec{x} = \int_{x_a}^{x_b} (PA)dx = \int_{V_a}^{V_b} PdV.$$

气体的压力和体积可以通过多种不同的方式变化。最简单的方式之一是等压过程，即气体在保持压力不变的情况下膨胀。例如，活塞可能被允许在恒定的大气压力下缓慢向外推动。这类似于你通过“对抗”恒定的重力$mg$将重物提升高度$h$的情况。你所做的功将是$mgh$。在等压过程中，当体积从$V_a$变化到$V_b$时，气体所做的总功为：

$$W_{\text{isobaric}} = \int_{V_a}^{V_b} PdV = P(V_b - V_a).$$

另一种情况是等容过程，即即使$P$或$T$发生变化，$V$也保持不变。你可以将这种情况想象为气体被封闭在一个壁面不可移动的刚性盒子中。那么$dV = 0$，因此总功为零。这类似于你试图举起一个重物，但它太重了，无论你施加多大的力都无法移动它。尽管你施加了力，但由于重物的位移为零，因此没有做机械功。

$$W_{\text{isochoric}} = \int_{V_a}^{V_a} PdV = 0.$$

另一种情况是等温过程，其中压力和体积成反比，如[第2章](Chapter 2)中的理想气体定律所示。

$$W_{\text{isothermal}} = \int_{V_a}^{V_b} PdV = \int_{V_a}^{V_b} \frac{NkT}{V} dV = NkT \ln \frac{V_b}{V_a}.$$

## 4.4 绝热过程

绝热过程稍微复杂一些。在等温膨胀过程中，气体保持其温度，这意味着额外的热能以与气体做功相同的速率添加到气体中，从而维持气体的平均内能（即其温度）。然而，在绝热膨胀过程中，根据定义不允许这种能量注入。这类似于你在没有任何热量摄入的情况下举起重物的情况。从长远来看，你正在消耗自身的内能，并且将无法做同样多的功。换句话说，与在相同体积变化范围内的等温膨胀过程相比，绝热膨胀过程将产生较少的功，并最终达到较低的温度。

因此，在状态$a$和$b$之间经历绝热过程的理想气体，除了通常的$PV = NkT$之外，还有一个额外的约束条件：

$$PV^\gamma = \text{constant, or } P_a V_a^\gamma = P_b V_b^\gamma,$$

其中$\gamma = C_P/C_V$是恒压和恒容下的比热系数之比。对于理想单原子气体，其值为$5/3$。这个结果的证明有些复杂，但它涉及许多有趣的见解，因此在此给出。

## 4.5 理想气体绝热过程满足 $PV^\gamma$ = 常数的证明

让我们从一个非常普遍的陈述开始：一个热力学系统可以用其状态变量$T$、$V$和$P$来描述。如果这些变量通过一个状态方程（例如，理想气体的$PV = NkT$）相关联，那么该系统最终仅由两个变量确定。考虑内能$U(T, V)$作为$T$和$V$的多元函数，我们可以做出以下一般性陈述：

$$dU = \left(\frac{\partial U}{\partial T}\right)_V dT + \left(\frac{\partial U}{\partial V}\right)_T dV.$$

表达式$\left(\frac{\partial U}{\partial T}\right)_V$是$U$对$T$的偏导数，同时保持$V$不变。同样，$\left(\frac{\partial U}{\partial V}\right)_T$是在恒定$T$下$U$对$V$的偏导数。

我们可以做出的另一个一般性陈述是：

$$dU = dQ + dW = dQ - PdV.$$

上述陈述意味着热力学系统的内能会因热传递（$dQ$）或对系统所做的机械功（$dW$）而改变。后者为$dW = Fdx = -PdV$，如气体动理论章节所示。$-PdV$中的负号表示，如果气体被压缩（$dV$为负），则外力对系统做功，因此$dU$应为正。

这两个陈述的普适性如何？$T$和$V$是否完全确定了物理系统的内能？是否存在其他方式（超出$dQ$和$dW$）来改变物理系统的内能？可能存在其他相关的状态变量以及影响内能的其他方式。例如，某些材料的内能可能受到光子吸收或发射的影响。其他材料在受到电势作用时可能会改变内能。然而，在我们经典热力学的背景下，这些陈述是足够严谨的。

现在，让我们将背景进一步缩小到理想气体。根据气体动理论，理想气体的内能是单个粒子动能的总和，这决定了$T$，因此理想气体的$U$不依赖于$V$。因此，$\left(\frac{\partial U}{\partial V}\right)_T = 0$。此外，由于$PV = NkT$，我们有$PdV + VdP = NkdT$，这将在后面用到。

现在，利用关于$dU$的前两个表达式，我们有：

$$dQ - PdV = \left(\frac{\partial U}{\partial T}\right)_V dT + \left(\frac{\partial U}{\partial V}\right)_T dV.$$

$$dQ = PdV + \left(\frac{\partial U}{\partial T}\right)_V dT.$$

$$dQ = (-VdP + NkdT) + \left(\frac{\partial U}{\partial T}\right)_V dT = -VdP + \left[Nk + \left(\frac{\partial U}{\partial T}\right)_V\right] dT.$$

定义比热容$C_V = \left(\frac{dQ}{dT}\right)_V$是方便的，它表示在恒定体积下使系统温度升高所需的热能。类似地，$C_P = \left(\frac{dQ}{dT}\right)_P$被定义为恒压下的比热容。根据上述关系，我们看到对于理想气体，$C_V = \left(\frac{\partial U}{\partial T}\right)_V$且$C_P = C_V + Nk$。后一个关系被称为迈耶公式，表明$C_P > C_V$。当热力学系统被允许膨胀（即$V$不是常数）时，添加的热能不仅会转化为系统的内能，还会通过推动环境做机械功而消耗掉。因此，与体积不变的系统相比，允许膨胀的系统需要更多的热能来提高其温度。

现在我们有

$$dQ = C_V dT + P dV,$$

以及

$$dQ = C_P dT - V dP.$$

在绝热过程中，$dQ = 0$，因此 $P dV = -C_V dT$ 且 $V dP = C_P dT$。结合这两个表达式，

$$\gamma \equiv \frac{C_P}{C_V} = \frac{-V dP}{P dV}.$$

$$\frac{dP}{P} + \gamma \frac{dV}{V} = 0.$$

对上述分离变量的表达式进行积分，

$$\ln P + \ln V^\gamma = \ln (PV^\gamma) = \text{常数}.$$

换句话说，我们已经证明了对于理想气体，在绝热过程中 $PV^\gamma$ 是常数。

最后，根据气体动理论，理想气体的总内能为 $\frac{3}{2}NkT$，因此 $C_V = \left(\frac{\partial U}{\partial T}\right)_V = \frac{3}{2}Nk$。此外，根据迈耶公式，$C_P = C_V + Nk = \frac{5}{2}Nk$。因此，$\gamma = \frac{5}{3}$，如前所述。

```python
# 代码块 4.2

# 绘制不同热过程的 P-V 曲线。
Va = 5
Pa = 20
NkT = Va*Pa

Vb = 20

dV = 0.1
V = np.arange(Va,Vb,dV)

P_isobaric = np.zeros(len(V))+Pa
P_isotherm = NkT/V
P_adiabat = Pa*(Va/V)**(5/3)

plt.plot(V,P_isobaric,color='black',linestyle='solid')
plt.plot(V,P_isotherm,color='black',linestyle='dotted')
plt.plot(V,P_adiabat,color='black',linestyle='dashed')
plt.legend(('isobaric','isothermal','adiabatic'),framealpha=1.0)
plt.xlim((0,25))
plt.ylim((0,25))
plt.xlabel('V (m$^3$)')
plt.ylabel('P (pascal)')
plt.savefig('fig_ch4_thermal_processes.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_78_0.png)

## 4.6 卡诺循环

热机（或冰箱，即反向运行的热机）可以通过将不同的热过程组合成一个循环来设计。卡诺循环是一个特别重要的例子，它由两组交替的等温和绝热过程组成。

想象一下，理想气体被封闭在一个带有可移动活塞的气缸中。卡诺循环从用高温热源加热气体开始。添加的热量增加了气体的内能，气体在恒定温度下膨胀（等温膨胀）。接下来，装有气体的气缸与热源分离，但气体继续膨胀并做机械功。然而，由于没有添加热能，气体温度在此过程中下降（绝热膨胀）。在循环的下一部分，通过将活塞推入气缸从而压缩气体，对气体做外部功。同时，通过将装有气体的气缸与低温热源接触并允许热量从气体中逸出，使气体温度保持在恒定的低温（等温压缩）。在循环的最后部分，气体的压缩继续进行，但热源被移除，气体温度在不与环境交换热量的情况下升高，直到气体返回其初始热力学状态（绝热压缩）。然后，循环重复。以下代码块可视化了卡诺循环。

![](img/d6bd39320b0789a00d3e4ce0012d4483_79_0.png)

图 4.3

```python
# 代码块 4.3

# 绘制卡诺循环的 PV 图，
# 经过 a、b、c 和 d 四个不同的热力学状态。

Nk = 1 # 为简化起见，令 Nk = 1，因此 PV = T
gamma = 5/3

dV = 0.1

# 下面定义起始点。
Pa = 20  # 初始状态 a 的压强。

Va = 10  # a 点的体积。
Vb = 20  # b 点的体积。
Vc = 40  # c 点的体积。
Vd = 20  # d 点的体积。

V_ab = np.arange(Va,Vb,dV)
V_bc = np.arange(Vb,Vc,dV)
V_cd = np.arange(Vc,Vd,-dV)
V_da = np.arange(Vd,Va,-dV)

# 沿等温线 (a->b 和 c->d)：P = T/V
# 沿绝热线 (b->c 和 d->a)：P*V**gamma = 常数 = k
# (注意 P*V**gamma = T*V**(gamma-1)，因为 P = T/V)

T_high = Va*Pa # 高温 T
Pa = T_high/Va
P_ab = T_high/V_ab # 等温过程

Pb = T_high/Vb
kb = T_high*Vb**(gamma-1) # 沿绝热线的常数
P_bc = kb/V_bc**(gamma) # 绝热过程

Pc = kb/Vc**(gamma)
T_low = Vc*Pc # 低温 T
P_cd = T_low/V_cd # 等温过程

Pd = T_low/Vd
kd = T_low*Vd**(gamma-1) # 沿绝热线的常数
P_da = kd/V_da**(gamma) # 绝热过程

plt.plot(V_ab,P_ab,color='gray',linestyle='solid')
plt.plot(V_bc,P_bc,color='black',linestyle='dotted')
plt.plot(V_cd,P_cd,color='gray',linestyle='solid')
plt.plot(V_da,P_da,color='black',linestyle='dotted')
plt.legend(('a->b: isothermal','b->c: adiabatic',
            'c->d: isothermal','d->a: adiabatic'),framealpha=1)

spacing = 1
plt.text(Va+spacing,Pa,'a')
plt.text(Vb+spacing,Pb,'b')
plt.text(Vc+spacing,Pc,'c')
plt.text(Vd+spacing,Pd,'d')
plt.text((Va+Vb)/2+spacing,Pa-6,'high T')
plt.text((Vc+Vd)/2-spacing,Pd-4,'low T')
plt.xlim((0,50))
plt.ylim((0,30))
plt.xlabel('V (m$^3$)')
plt.ylabel('P (pascal)')
plt.savefig('fig_ch4_carnot.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_81_0.png)

如上所述，热过程中所做的机械功可以通过 $W = \int PdV$ 计算，因此一个完整卡诺循环中所做的总机械功等于 PV 图中由两条等温线和两条绝热线组成的四条曲线所围成的面积。因为一个完整的循环使气体回到具有相同内能的初始状态，所以消耗的功必然来自热能。输出功为 $W = Q_{\text{in}} + Q_{\text{out}}$。这里，$Q_{\text{in}}$ 是添加到气体的热量，$Q_{\text{out}}$ 是离开气体的热量。因此，$Q_{\text{in}} > 0$ 且 $Q_{\text{out}} < 0$。

热机或热循环的效率定义为其输出（有用的机械功）与输入（运行期间添加的总热量）之比。

$$\eta = \frac{\text{输出}}{\text{输入}} = \frac{W}{Q_{\text{in}}} = \frac{Q_{\text{in}} + Q_{\text{out}}}{Q_{\text{in}}} = 1 + \frac{Q_{\text{out}}}{Q_{\text{in}}}.$$

对于卡诺循环，热量的添加仅发生在等温膨胀（$a \rightarrow b$）期间，并且这部分热能等于气体在体积从 $V_a$ 膨胀到 $V_b$ 时所做的机械功。这两个状态处于相同的温度 $T_a = T_b = T_{\text{high}}$。

$$Q_{\text{in}} = \int_{V_a}^{V_b} P dV = NkT_{\text{high}} \ln(V_b/V_a).$$

在等温压缩（$c \rightarrow d$）期间，发生在恒定温度 $T_c = T_d = T_{\text{low}}$ 下，热量从气体中流出，这部分热能等于

$$Q_{\text{out}} = \int_{V_c}^{V_d} P dV = NkT_{\text{low}} \ln(V_d/V_c).$$

由于 $V_d < V_c$，$Q_{\text{out}}$ 是一个负值，正如预期的那样，因为在气体被压缩时，机械功是对气体做的。

与两个等温过程不同，在绝热过程（$b \rightarrow c$ 和 $d \rightarrow a$）中没有热交换。因为 $PV^\gamma$ 沿绝热线是常数，我们有 $P_b V_b^\gamma = P_c V_c^\gamma$，或者在 $b \rightarrow c$ 过程中 $T_b V_b^{\gamma-1} = T_c V_c^{\gamma-1}$。类似地，沿路径 $d \rightarrow a$，$P_d V_d^\gamma = P_a V_a^\gamma$，或者 $T_d V_d^{\gamma-1} = T_a V_a^{\gamma-1}$。

由于 $T_a = T_b = T_{\text{high}}$ 且 $T_c = T_d = T_{\text{low}}$，我们可以结合上述表达式得到 $V_b/V_a = V_c/V_d$。那么，$Q_{\text{out}}/Q_{\text{in}} = -T_{\text{low}}/T_{\text{high}}$。因此，对于卡诺循环，效率可以仅用两个工作温度来计算：

$$\eta_{\text{Carnot}} = 1 - \frac{T_{\text{low}}}{T_{\text{high}}}.$$

以下代码以两种不同的方式计算卡诺循环的效率。第一种方法基于上述涉及温度比的理论公式。第二种方法通过数值积分（或 $PV$ 图上曲线内部的面积）计算一个循环中所做的功，并根据等温膨胀期间的机械功计算添加的热量，因为绝热过程期间与环境没有热交换。

```python
# 代码块 4.4
# 计算卡诺循环的效率。

# 通过数值积分得到的总功。
W_ab = np.sum(P_ab)*dV
W_bc = np.sum(P_bc)*dV
W_cd = -np.sum(P_cd)*dV
W_da = -np.sum(P_da)*dV
W_total = W_ab+W_bc+W_cd+W_da

# Q_in 等于 a->b 期间的总机械功，因为
# b->c 和 d->a：绝热过程，所以没有添加热量。
# c->d：等温压缩，所以热量流出，而不是流入。
# a->b：等温膨胀，所以内能不变。
# 添加的热量必须与气体所做的机械功相匹配。
Q_in = W_ab

eta_measure = W_total/Q_in
eta_theory = 1 - T_low/T_high

print("示例卡诺循环的效率：")
print("    %4.3f (通过数值积分计算)"%eta_measure)
print("    %4.3f (根据理论)"%eta_theory)
print("百分比差异 = %3.2f perc，dV = %4.3f"
      %((1-eta_measure/eta_theory)*100,dV))
print("更小的 dV 会使百分比差异更小。")
```

示例卡诺循环的效率：
    0.381 (通过数值积分计算)
    0.370 (根据理论)
百分比差异 = -2.91 perc，dV = 0.100
更小的 dV 会使百分比差异更小。

通过数值计算得到的结果与理论结果相当吻合。同样，通过使用更小的步长 $dV$ 改进数值积分，可以获得更精确的值。

## 泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

## II
---
统计力学

## 泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

## 第五章

## 统计力学的前提

### 5.1 类比：财富分布

考虑三个具有不同财富分布的社会，如下图所示的模拟直方图所示。这些假设的社会可能拥有相同的人均财富（即总财富除以总人口），但经济特征却大相径庭。在第一个社会（a）中，大部分财富集中在少数“超级富豪”（小矩形）手中，而大多数人处于平均线以下（大矩形）。在第二个社会（b）中，由中间的矩形表示，人口中处于平均财富水平之上、之下和恰好处于该水平的比例相等，如三个大小相等的矩形所示。在第三个社会（c）中，大多数人过着平均收入的生活，只有一小部分人口处于平均水平之上或之下。在这些社会中，一个普通人的生活方式将大不相同。

# 74 ■ 使用Python模拟的热物理教程 (TPTPS)

以下是一个创建条形图以描绘三种不同分布的简短代码示例。

```
# 代码块 5.1

# 制作假设财富分布的垂直和水平条形直方图。

import numpy as np
import matplotlib.pyplot as plt

# 不同分布的示例。
dist1 = np.array([70,25,5])
dist2 = np.array([100,100,100])/3
dist3 = np.array([10,80,10])
dists = (dist1,dist2,dist3)

titles = ('(a)','(b)','(c)')
xaxis = ('Low','Med','High')
fig, axes = plt.subplots(1,3,sharey=True,figsize=(8,3))
# 绘制垂直条形图。
axes[0].bar(xaxis,dist1,color='black')
axes[1].bar(xaxis,dist2,color='black')
axes[2].bar(xaxis,dist3,color='black')
axes[0].set_ylabel('Percent')
for i in range(3):
    axes[i].set_title(titles[i])
    axes[i].set_ylim((0,100))
    axes[i].set_yticks((0,50,100))
    axes[i].set_xlim((-1,3))
plt.tight_layout()
plt.savefig('fig_ch5_distrib_vertical.eps')
plt.show()

xaxis = ('Low','Med','High')
fig, axes = plt.subplots(1,3,sharey=True,figsize=(8,3))
# 绘制水平条形图。
for i in range(3):
    axes[i].barh(xaxis,dists[i],color='black')
    axes[i].set_title(titles[i])
    axes[i].set_xlim((0,100))
    axes[i].set_xticks((0,50,100))
    axes[i].set_ylim((-1,3))
    axes[i].set_xlabel('Percent')
axes[0].set_ylabel('Levels')
plt.tight_layout()
plt.savefig('fig_ch5_distrib_horizontal.eps')
plt.show()
```

除了收入水平的相对人口分布外，还有其他因素。例如，人口中富人和穷人的收入水平是多少？他们之间的差距是大还是小？应该考虑多少个不同的收入阶层？只考虑三个（低、中、高）水平是否过于简单？如果是，那么考虑多少个水平是合适的？如果你是政策制定者，你将设计和实施的经济政策类型将因你所处的社会而有很大不同。

这个类比的关键点在于，要对像社会经济这样复杂的系统有足够深入的理解，单一的平均值（如人均平均收入）是不够的。另一方面，某个特定个人的财富又是一个不必要详细且不切实际的信息。进行有意义分析的一个良好折中方案是介于两者之间，处理个人财富的阶层划分以及人口在这些阶层中的分布。

同样，一个班级的成绩分布（有多少学生在最近的考试中获得了高、中、低分）将有助于老师为她的下一堂课做准备。一家公司的CEO将根据一份有意义、信息丰富、细节足够但不过多的收入报告来制定公司的运营策略。

对物理学中多粒子系统的一些深入理解，也可以通过类似的分析方法得出，其中关于可用能级以及粒子在这些能级中概率分布的知识，可以得出整体的统计理解。

### 5.2 数学符号

这里我们将介绍后续章节中使用的一些数学符号。正如我们讨论了不同的收入群体（低、中、高），我们可以考虑具有能量 $\epsilon_i$ 的离散能级。粒子占据第 $i$ 个能级的概率可以表示为 $p_i$。$N$ 表示粒子总数，第 $i$ 个能级的平均粒子数由 $n_i = Np_i$ 给出。

以下条件成立：

$$1 = \sum_i p_i.$$
$$N = \sum_i n_i.$$
$$U = \sum_i n_i \epsilon_i,$$
$$<U> = \sum_i \epsilon_i p_i,$$

其中 $U$ 是粒子共享的总能量，$<U>$ 是平均能量。$N$ 和 $U$ 是守恒量。

当粒子被允许自由地相互交换能量时，它们会稳定在一种称为玻尔兹曼分布的特定分布中。也就是说，在平衡状态下，每个能级中的粒子数量呈现出稳定的数学形式，如下所示：

$$n_i = \alpha e^{-\epsilon_i / kT},$$

其中归一化条件可以确定 $\alpha$，$N = \sum_i n_i$。常数 $k$ 和 $T$ 的含义将在后面更详细地讨论，但目前，它们使得 $\epsilon_i/kT$ 成为一个无量纲的量。根据这个指数表达式，较低的能级倾向于被更多的粒子占据，而较高的能级则有更少的粒子。

### 5.3 列举排列

为了对 $N$ 个粒子分配总能量 $U$ 形成一些直观认识，让我们考虑一个简单的例子：三个人分五张1美元的钞票。思考所有可能性有几种不同的方式。一种方式是列出每个人持有的金额。如果我们想区分个体但不区分钞票，我们可以采用符号 $\$(A, B, C) = \$ 3个人的金额$，使得 $A+B+C = \$5$。以下是所有可能的组合：

(5,0,0),
(4,1,0), (4,0,1),
(3,2,0), (3,1,1), (3,0,2),
(2,3,0), (2,2,1), (2,1,2), (2,0,3),
(1,4,0), (1,3,1), (1,2,2), (1,1,3), (1,0,4),
(0,5,0), (0,4,1), (0,3,2), (0,2,3), (0,1,4), (0,0,5).

在上述21种可能性中，让我们计算一下 $A$ 拥有全部五张钞票的可能性有多大。在所有21种可能的方式中只有1种。四张钞票呢？2种可能的方式。三张呢？3种。两张呢？4种。一张呢？5种。没有钞票呢？6种。一个人拥有较少金额的可能性更大。它们对应的概率是

p($5) = 1/21,
p($4) = 2/21,
p($3) = 3/21,
p($2) = 4/21,
p($1) = 5/21,
p($0) = 6/21.

思考这种情况的另一种方式，我们将更经常使用，是考虑每个人财富的不同可能状态。这与前面的列举不同之处在于，我们现在不区分个体。我们可以使用符号 $(n_0, n_1, n_2, n_3, n_4, n_5)$，其中 $n_i$ 是拥有 $i$ 张1美元钞票的人数。更一般地，我们将 $n_i$ 称为第 $i$ 个状态的占据数。当这些数字相加时，应该等于总人数：$n_0 + n_1 + n_2 + n_3 + n_4 + n_5 = 3$。此外，当我们计算分配给三个人的所有1美元钞票时，总数应该正好是 $5，等于原始金额。那么，将三个不可区分的个体分配到这些状态的所有可能性是：

$(2,0,0,0,0,1)$,
$(1,1,0,0,1,0)$,
$(1,0,1,1,0,0)$,
$(0,2,0,1,0,0)$,
$(0,1,2,0,0,0)$.

第一种可能性 $(2,0,0,0,0,1)$ 可以通过给一个人所有五张钞票（$n_5 = 1$）来构建，这使得另外两个人别无选择，只能没有钞票（$n_0 = 2$）。同样，下一个可能性 $(1,1,0,0,1,0)$ 是通过给一个人四张钞票（$n_4 = 1$）并将剩下的一张给另一个人（$n_1 = 1$）来构建的。剩下的一个人没有得到任何钞票（$n_0 = 1$）。你可以用这种方式系统地列出所有可能性。这种列举方法类似于社会财富分配的起始例子，它再次揭示了拥有较少金额的可能性更大。换句话说，较低值的“占据”状态更高，因为它创造了更多分配固定总金额的方式。

顺便说一句，我们将始终假设个体是不可区分的，因为对于包含在固定体积内的气体分子来说，不可区分性是成立的。这是一个微妙的概念，曾让许多物理学家着迷，后来随着量子力学解释的出现而得以解决。

### 5.4 可视化

以下是生成能级（方框）及其占据数（点）可视化的示例代码。我们将使用 `plt.fill()` 绘制代表能级的灰色方框，其中每个方框的宽度和高度在代码中定义为 `w` 和 `h`。为了保持方框分离，减去了一个边距值 `marg`。在每个方框中，我们使用 `plt.scatter()` 放置指定数量的点。这些点被分散随机地，使用 `np.random.uniform()`。在以下示例图中，我们放置了 `n` 中指定的不同数量的点，显示每个能级上的不同占据数。我们将这些不同的构型称为微观状态。

```python
# Code Block 5.2

# 可视化能级和占据数。
import numpy as np
import matplotlib.pyplot as plt

def sketch_occupancy(n):
    # 绘制占据数示意图。
    # 方框：能级或状态（例如，钞票的面额）
    # 点：占据数（例如，人数）

    # 定义方框的大小
    marg = 0.1 # 边距大小
    h = 1.0-2*marg
    w = 1.0-2*marg
    xbox = np.array([marg,marg+w,marg+w,marg])
    ybox = np.array([marg,marg,marg+h,marg+h])

    N = len(n) # 能级数量
    for i in range(N):
        plt.fill(xbox,ybox+i,color='#CCCCCC')
        x = (np.random.uniform(size=n[i])-0.5)*w*0.9+0.5
        y = (np.random.uniform(size=n[i])-0.5)*h*0.9+0.5+i
        plt.scatter(x,y,marker='.',color='k',s=50,zorder=2.5)

    plt.ylim(-0.5,N+0.5)
    plt.yticks(ticks=np.arange(N)+0.5,labels=np.arange(N)+1)
    plt.xticks([])
    #plt.ylabel('能级')
    plt.axis('equal')
    plt.title("占据数:\n%s"%n)
    plt.box(on=False)

# 尝试不同的构型（微观状态）。

n = [2,0,0,0,0,1]
fig = plt.figure(figsize=(2,8))
sketch_occupancy(n)
plt.savefig('fig_ch5_occupancy_ex1.eps')
plt.show()

n = [1,1,0,0,1,0]
fig = plt.figure(figsize=(2,8))
sketch_occupancy(n)
plt.savefig('fig_ch5_occupancy_ex2.eps')
plt.show()

n = [0,1,2,0,0,0]
fig = plt.figure(figsize=(2,8))
sketch_occupancy(n)
plt.savefig('fig_ch5_occupancy_ex3.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_94_0.png)

## 5.5 计数练习

在我们开发一个列出所有可能组合的计算程序之前，让我们先找出所有可能性数量的上界或高估值。为简单起见，我们可以首先假设总财富 $U$ 只能被分成非负整数（0, 1, 2, ...），就像用多张 $1$ 面额的钞票分钱一样。我们可以将财富状态或能级表示为 $\epsilon_0, \epsilon_1, ..., \epsilon_{E-1}, \epsilon_E$。有 $N$ 个不可区分的人，他们将属于这 $E + 1$ 个状态中的一个。

为了对他们进行分组，我们可以将所有 $N$ 个人排成一列，并在他们之间随机插入 $E$ 个分隔符。第一个分隔符将标记 $\epsilon_0$ 和 $\epsilon_1$ 之间的边界，下一个分隔符将标记 $\epsilon_1$ 和 $\epsilon_2$ 之间的边界。排列 $N$ 个可区分的个体和 $E$ 个可区分的分隔符有 $(N+E)!$ 种方式。队列中的第一个项目可以是 $N$ 个个体或 $E$ 个分隔符中的任何一个，因此有 $N + E$ 种可能性。下一个项目可以是剩余的 $(N + E - 1)$ 种可能性中的任何一个。因此，排列总共 $(N + E)$ 个可区分的个体和分隔符有 $(N + E)(N + E - 1) \cdots (3)(2)(1)$ 种可能的方式。然而，由于个体和分隔符的不可区分性，我们必须除以冗余计数，因此组合数为 $\frac{(N+E)!}{N!E!}$，这也被称为“从 $N+E$ 中选 $N$”或 $_{N+E}C_N$ 或 $\binom{N+E}{N}$。这个计数肯定是一个高估值，因为其中一些可能性不满足总财富固定的约束。以下代码块用几个例子说明了这个想法。

```python
# Code Block 5.3

# 计算将人随机分配到组中的可能方式。

import matplotlib.pyplot as plt
import numpy as np

N = 10 # 个体数量
E = 5 # 分隔符数量，因此将有 E+1 个类别
# 个体用零表示。
# 分隔符用一表示。
arrayN = np.zeros(N)
arrayE = np.ones(E)
# 初始排列：N 个个体，后跟 E 个分隔符。
x = np.hstack((arrayN,arrayE)).astype('int')

Nexamples = 4

print("将 %d 个个体随机放入 %d 个组中。"%(N,E+1))
print(' ')
for i in range(Nexamples):
    print('示例 %d'%(i+1))
    # 现在随机打乱 x。
    x_permute = np.random.permutation(x)
    print(x_permute)
    # 计算一之间的零的数量。
    n = np.zeros(E+1)
    j = 0
    for k in x_permute:
        if k<1: # 如果不是分隔符，则增加计数。
            n[j] = n[j]+1
        else:
            print('\tn[%d] = %d'%(j,n[j]))
            j = j+1

    # 处理最后一组。
    print('\tn[%d] = %d'%(j,n[j]))
    print(' ')
```

将十个个体随机放入六个组中。

```
示例 1
[1 0 0 0 0 0 1 0 0 1 1 1 0 0 0]
        n[0] = 0
        n[1] = 5
        n[2] = 2
        n[3] = 0
        n[4] = 0
        n[5] = 3

示例 2
[0 0 1 0 1 0 0 0 0 0 0 0 1 1 0 1]
        n[0] = 2
        n[1] = 1
        n[2] = 6
        n[3] = 0
        n[4] = 1
        n[5] = 0

示例 3
[1 1 0 1 0 1 0 0 0 0 0 0 0 0 1 0]
        n[0] = 0
        n[1] = 0
        n[2] = 1
        n[3] = 1
        n[4] = 7
        n[5] = 1

示例 4
[0 1 0 1 1 0 0 1 0 0 1 0 0 0 0]
    n[0] = 1
    n[1] = 1
    n[2] = 0
    n[3] = 2
    n[4] = 2
    n[5] = 4
```

## 5.6 枚举所有可能性的代码（版本 1）

现在让我们开发代码来枚举满足我们约束的所有可能性。我们将实现两种不同的方法。

下面的第一种计算方法是一种暴力算法。为了系统地遍历所有可能性，我们考虑一个 (E + 1) 位的 (N + 1) 进制数。这 (E + 1) 位中的每一位都可以取 0 到 N 之间的值，它代表每个能级上的粒子数。因此，这些 (E+1) 位数字共同对应于占据数 (n₀, n₁, ..., n_{E-1}, n_E)。

让我们考虑一个简单的例子。假设有 9 个独立的粒子 (N = 9) 可以进入三个不同的能级：ε₀, ε₁ 和 ε₂。每个能级的占据数将写成一个 3 位数。数字 216 表示 ε₀ 中有 2 个粒子，ε₁ 中有 1 个，ε₂ 中有 6 个。我们可以列出 000 到 999 之间所有可能的 3 位十进制数。这个列表中的许多数字将包含不可能的情况，例如 217，它违反了有九个独立粒子的条件，因此必须排除这些无关的情况。尽管如此，我们有一种系统的方法来考虑所有可能性。

这是另一个例子。假设只有一个粒子，有三个不同的能级。那么，一个 3 位二进制数可以用来指定所有可能性。以下三种构型是可行的：100、010 和 001，但其他构型不行，例如 110、101 或 111，因为它们的总粒子数超过了 1。

除了总粒子数固定的约束外，还有一个额外的约束。在之前将五张 $1$ 面额钞票分给三个人的例子中，在分钱过程中有两个量必须保持不变：总人数和总金额。这个类比在处理具有固定粒子数（即人数）和固定总能量（即总财富）的多粒子系统时很有帮助。让我们想象一下气体粒子在恒温容器中运动。除了气体粒子的数量外，如果容器是孤立的（与环境没有热交换）且刚性的（不对气体做机械功），气体粒子共享的总能量是固定的。这个总能量可以通过多种方式共享，因为单个气体粒子通过弹性碰撞交换能量。能量守恒或总能量固定的约束对于其他孤立的物理系统也是成立的，例如固体中的电子，它们对量子力学决定的离散能级的占据取决于总可用能量。因此，在暴力算法中考虑所有可能的构型时，必须满足这些约束。

```python
# Code Block 5.4

# 以暴力方式找到满足数量和能量约束的可能构型。

import math
import numpy as np

def num2base (num, base=10, max_num_digits=0):
    if num<=0: return np.array([0],dtype=int)
    num_digits = int(np.floor(math.log(num,base))+1)
    num_digits = np.max([num_digits,max_num_digits])
    n_new = num
    n = np.zeros(num_digits,dtype=int)
    for i in range(num_digits):
        j = num_digits - i - 1
        n[i] = np.floor(n_new/base**j)
        n_new = n_new - base**j*n[i] # 余数
    n = n[::-1] # 反转
    # 检查
    assert np.sum(n* (base**np.arange(num_digits))) == num
    return n

# 用几个例子测试 num2base() 函数。
assert all(num2base(9,base=10)==np.array([9]))
assert all(num2base(9,base=3)==np.array([0,0,1]))
```

## 5.7 枚举所有可能性的代码（版本二）

第二个计算程序执行相同的任务——列出所有排列组合，但使用了一种称为递归的强大技术。其核心思想是创建一个通用函数（下文称为 `perm_recursive()`），该函数可以在其自身内部被调用。当它被“递归”调用时，它会考虑一个更小的可能排列范围。

例如，假设有九个粒子，三个能级（$\epsilon_0, \epsilon_1, \epsilon_2$）。我们可以将一个粒子分配到三个能级中的一个，然后在同一个函数 `perm_recursive()` 的下一次递归调用中，考虑剩余八个粒子的可能排列。在这个针对八个粒子的递归调用中，函数将再次将一个粒子分配到一个特定的能级，并用七个粒子进行另一次递归调用，如此过程持续进行。除了在后续函数调用中考虑更少的粒子外，每个递归步骤考虑的能量也更少，因为部分能量已在上一步被占用。一旦函数达到基本情况，即没有剩余粒子需要分配到能级时，递归调用就会停止。

比较运行以下代码块和之前代码块所需的时间。你会注意到，这种递归方法快得多，同时产生与暴力方法相同的结果。

```python
# Code Block 5.5

# Consider a more powerful method.
import numpy as np

def perm_recursive(e, N, E):
    # n = d-dim vector
    # e = d-dim vector
    # sum(n) = N, sum(e*n) = E
    # e(0) = 0
    # call perm with N-1 and with less E.

    assert E >= 0
    assert N >= 0
    assert all(e >= 0)
    N = int(N)
    E = int(E)
    dim = len(e)  # dimension of vectors (number of energy levels)
    if (N == 0):  # base case.
        if E == 0:
            return np.zeros((1, dim))  # Solution found.
        else:
            return np.zeros((0, dim))  # No solution.

    n = np.zeros((0, dim))
    for i in range(dim):
        if (E - e[i]) >= 0:  # enough energy to drill down recursively.
            n_next = perm_recursive(e, N - 1, E - e[i])
            if len(n_next) > 0:  # Solution(s) was found.
                n_next[:, i] = n_next[:, i] + 1
                n = np.vstack((n, n_next))  # Keep adding solutions
    return n

N = 3
E = 5
e = np.arange(0, E + 1, 1)

n = perm_recursive(e, N, E)

# remove duplicate solutions.
n, counts = np.unique(n, axis=0, return_counts=True)

# Check the number and energy constraints of all solutions.
assert all(np.sum(n, axis=1) == N)
assert all(np.dot(n, e) == E)

print(np.array(n).astype(int))
```

```
[[0 1 2 0 0 0]
 [0 2 0 1 0 0]
 [1 0 1 1 0 0]
 [1 1 0 0 1 0]
 [2 0 0 0 0 1]]
```

上述代码块中的变量 **n** 是一个二维数组，其列对应于每个能级中的单个粒子数。因此，每行的总和等于 *N*，满足粒子数守恒约束。沿每列的平均值给出了每个能级的平均占据数。事实证明，无论 *N* 和 *U* 是什么，低能级比高能级更有可能被占据。这种趋势源于一个事实：当大多数个体只占用 *U* 的一小部分时，在 *N* 个实体之间分配 *U* 的方式要多得多。我们在前面模拟气体动力学理论的章节中已经看到了这种效应。当气体粒子随机分配能量时，平衡分布看起来像指数衰减。如图 5.3 所示，平均占据数的图显示了相同的趋势。通过考虑在固定数量的粒子之间分配固定能量的所有可能方式，我们可以获得相同的指数行为，如下所示。

```python
# Code Block 5.6

# Draw average occupancy graph of the multi-particle system.

N = 10
E = 5
e = np.arange(0, E + 1, 1)

n = perm_recursive(e, N, E)
n, counts = np.unique(n, axis=0, return_counts=True)

# Check the number and energy constraints of all solutions.
assert all(np.sum(n, axis=1) == N)
assert all(np.dot(n, e) == E)

print('All possibilities:')
print(np.array(n).astype(int))

print('Bar graph of average occupancy')
plt.bar(np.arange(0, E + 1), np.mean(n, axis=0), color='k')
plt.ylabel('Average Occupancy')
plt.xlabel('E')
plt.savefig('fig_ch5_avg_occupancy.eps')
plt.show()
```

All possibilities:
[[5 5 0 0 0 0]
 [6 3 1 0 0 0]
 [7 1 2 0 0 0]
 [7 2 0 1 0 0]
 [8 0 1 1 0 0]
 [8 1 0 0 1 0]
 [9 0 0 0 0 1]]

Bar graph of average occupancy

![](img/d6bd39320b0789a00d3e4ce0012d4483_103_0.png)

图 5.3

## 5.8 玻尔兹曼分布

现在让我们从数学上展示这种指数分布是如何产生的。我们可以从 $f(\epsilon)$ 开始，它代表找到具有特定能量 $\epsilon$ 的粒子的概率。让我们考虑一个具有 $N$ 个粒子、总能量为 $U$ 的系统中的两个特定粒子，它们分别具有能量 $\epsilon_1$ 和 $\epsilon_2$ 的概率为 $f(\epsilon_1)$ 和 $f(\epsilon_2)$。假设这两个粒子是独立的，这种情况的联合概率将是各个概率的乘积，即 $f(\epsilon_1)f(\epsilon_2)$。

现在，让我们考虑另一个具有 $N - 1$ 个粒子、总能量为 $U$ 的系统。由于我们通常处理的是包含大量粒子的系统（$N >> 1$），这个少一个粒子的新系统与原始具有 $N$ 个粒子和 $U$ 的系统几乎相同。因此，在这个简化系统中，一个特定粒子具有能量 $\epsilon_1 + \epsilon_2$ 的概率是 $f(\epsilon_1 + \epsilon_2)$。我们也可以将原始系统中具有 $N$ 个粒子的这对粒子视为新系统中具有 $(N - 1)$ 个粒子的单个粒子。因此，可以预期 $f(\epsilon_1 + \epsilon_2)$ 等于 $f(\epsilon_1)f(\epsilon_2)$。我们知道指数函数 $e^{-\beta\epsilon}$ 满足这种关系，因为 $e^{-\beta(\epsilon_1+\epsilon_2)} = e^{-\beta\epsilon_1}e^{-\beta\epsilon_2}$。

我们可以使用微积分对指数分布进行更严格的证明，但让我们先简要讨论一个更通用的有用数学技巧。

## 5.9 数学：拉格朗日乘数法

我们将使用一种称为拉格朗日乘数法的技术。这里有一个例子：假设我们想用有限数量的围栏材料围住一个区域。如果围栏材料的总长度是 $L$，我们能围住的最大面积 $A$ 是多少？这个问题可以用数学表述如下：最优的 $x$ 和 $y$ 是什么，使得 $A = xy$ 最大化，同时满足约束条件 $2x + 2y = L$？我们可以说，我们是在最大化 $A(x, y)$，受约束于 $\phi(x, y) = x + y - L/2 = 0$。我们可以写出一个带有拉格朗日乘数 $\lambda$ 的拉格朗日函数：

$$\mathcal{L}(x, y, \lambda) = A(x, y) + \lambda \phi(x, y) = xy + \lambda(x + y - L/2)$$

我们将关于 $x$ 和 $y$ 的偏导数设为零，并求解所得方程，包括约束条件 $\phi(x, y) = 0$。

$$\frac{\partial \mathcal{L}}{\partial x} = y + \lambda = 0$$

$$\frac{\partial \mathcal{L}}{\partial y} = x + \lambda = 0$$

$$x + y - L/2 = 0$$

有三个方程和三个未知数 $(x, y, \lambda)$，这个方程组是可解的，得到解 $x = y = L/4$，最大面积为 $L^2/16$。也就是说，制作一个正方形围栏可以得到最大面积。

## 5.10 数学：斯特林近似

我们将使用的另一个数学关系是斯特林近似。它提供了一个大数阶乘的近似值斯特林近似指出，对于较大的 $n$，

$$\ln n! \approx n \ln n - n.$$

验证该近似的有效性非常直接，如下方代码块所示。

```
# Code Block 5.7

# Test Stirling's approximation.

import numpy as np
import matplotlib.pyplot as plt

n_range = np.arange(5,20)
for n in n_range:
    v1 = np.log(np.math.factorial(n))
    v2 = n*np.log(n) - n
    print("For n =%3d: ln(n!) = %4.1f, nln(n)-n = %4.1f"%(n,v1,v2))
    perc_diff = (v1-v2)/v1*100
    plt.scatter(n,perc_diff,color='black')
plt.ylabel('Perc. Difference')
plt.xlabel('n')
plt.title("Goodness of Stirling's Approximation")
plt.savefig('fig_ch5_stirling_goodness.eps')
plt.show()
print("Percent Difference = (Actual-Approx)*100/Actual.")
print("The approximation gets better with large n.")
```

For n =  5: ln(n!) =  4.8, nln(n)-n =  3.0
For n =  6: ln(n!) =  6.6, nln(n)-n =  4.8
For n =  7: ln(n!) =  8.5, nln(n)-n =  6.6
For n =  8: ln(n!) = 10.6, nln(n)-n =  8.6
For n =  9: ln(n!) = 12.8, nln(n)-n = 10.8
For n = 10: ln(n!) = 15.1, nln(n)-n = 13.0
For n = 11: ln(n!) = 17.5, nln(n)-n = 15.4
For n = 12: ln(n!) = 20.0, nln(n)-n = 17.8
For n = 13: ln(n!) = 22.6, nln(n)-n = 20.3
For n = 14: ln(n!) = 25.2, nln(n)-n = 22.9
For n = 15: ln(n!) = 27.9, nln(n)-n = 25.6
For n = 16: ln(n!) = 30.7, nln(n)-n = 28.4
For n = 17: ln(n!) = 33.5, nln(n)-n = 31.2
For n = 18: ln(n!) = 36.4, nln(n)-n = 34.0
For n = 19: ln(n!) = 39.3, nln(n)-n = 36.9

92 ■ Thermal Physics Tutorials with Python Simulations (TPTPS)

![](img/d6bd39320b0789a00d3e4ce0012d4483_106_0.png)

图 5.4

百分比差异 = (实际值-近似值)*100/实际值。
随着 n 增大，近似效果变得更好。

为了说明这个近似为何有效，我们首先注意到：

$$\ln n! = \ln n + \ln(n-1) + \dots + \ln 2 + \ln 1 = \sum_{i=1,2,\dots,n} \ln(i).$$

上述级数是 $n$ 个矩形面积之和，这些矩形的宽度为 1，高度为 $\ln(i)$，其中 $i$ 取值从 1 到 $n$。因此，该级数可以被视为从 1 到 $n$ 的自然对数函数积分的近似，如图 5.5 所示。

```
# Code Block 5.8

n_max = 22
n = np.arange(1,n_max,1)
n_smooth = np.arange(1,n_max,0.1)
plt.plot(n_smooth,np.log(n_smooth),color='black')
plt.legend(('ln x',),framealpha=1.0)
plt.bar(n,np.log(n),width=0.8,color='gray')
plt.xticks((0,10,20))
plt.savefig('fig_ch5_stirling_approx.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_107_0.png)

图 5.5

因此，

$$\ln n! \approx \int_1^n \ln x \, dx = (x \ln x - x) \Big|_1^n = n \ln n - n + 1.$$

同时，由于 $n$ 远大于 1，$-n + 1 \approx -n$，从而得到最终表达式：

$$\ln n! \approx n \ln n - n.$$

## 5.11 回到玻尔兹曼分布

现在来证明玻尔兹曼分布，我们从一个函数 $\omega(n_0, n_1, \dots)$ 开始，它表示具有 $n_0$ 个能量为 $\epsilon_0$ 的粒子、$n_1$ 个能量为 $\epsilon_1$ 的粒子等的构型数或微观状态数。在本章中，我们已经对 $\omega$ 建立了直观理解。假设我们有 $N$ 个可区分的粒子，需要选择 $n_0$ 个粒子放入能量为 $\epsilon_0$ 的能级；有 $\binom{N}{n_0} = \frac{N!}{(N-n_0)!n_0!}$ 种可能的组合。然后，从剩余的 $(N - n_0)$ 个粒子中选择 $n_1$ 个放入 $\epsilon_1$ 能级，给出 $\binom{N-n_0}{n_1} = \frac{(N-n_0)!}{(N-n_0-n_1)!n_1!}$ 种组合。这两个数的乘积给出 $\binom{N}{n_0}\binom{N-n_0}{n_1} = \frac{N!}{n_0!n_1!(N-n_0-n_1)!}$。

继续处理 $n_2$、$n_3$ 等，我们得到 $\omega(n_0, n_1, \dots)$ 的表达式。

$$\omega(n_0, n_1, \dots) = \frac{N!}{n_0! n_1! \dots} = N! \prod_{i=0,1,\dots} \frac{1}{n_i!}.$$

为了更具普遍性，让我们假设每个能级可能具有简并度 $g_i$。例如，如果只有一种方式获得能量 $\epsilon_4$，则 $g_4 = 1$，但如果 $\epsilon_4$ 有两个不同的状态，则 $g_4 = 2$。打个比方，我们可以想象一栋多层建筑，楼层对应能级，每层有多个房间或区域，对应简并度。我们也可以想象不同的财富或收入水平，有许多不同的职业选择具有相同的收入。电子的特定轨道可以容纳一个自旋向上或向下的电子，因此存在二重简并。

想象一下，六个人（$n_7=6$）被派往第七层（$\epsilon_7$），那里有 10 个空的办公空间（$g_7=10$）可用。他们被允许随机选择一个办公室。将六个人分配到十个可能办公室的所有可能方式的数量是 $g_7^{n_7} = 10^6$。一个不幸的情况是所有六个人都挤在一个办公室里。因此，上述 $\omega(n_0, n_1, \dots)$ 的表达式需要考虑每个能级简并度带来的额外可能性。最终表达式为：

$$\omega(n_0, n_1, \dots) = N! \prod_{i=0,1,\dots} \frac{g_i^{n_i}}{n_i!}.$$

注意，如果粒子是不可区分的，整体的排列因子 $N!$ 可以被约去。这个额外的常数因子不会改变我们下面的推导。

我们的目标是找到一组 $n_0^*, n_1^*, \dots$ 来最大化 $\omega$，因为它们将是最可能的微观状态，并将在平衡时显现。为了找到这些最优占据数，我们使用拉格朗日乘数法。

$$\mathcal{L}(n_0, n_1, \dots; \alpha, \beta) = \ln \omega + \alpha \phi - \beta \psi,$$

其中 $\alpha$ 和 $\beta$ 是两个拉格朗日乘数，$\phi = \sum_i n_i$ 和 $\psi = \sum_i n_i \epsilon_i$，因为总粒子数和总能量是固定的。我们还注意到，最大化 $\omega$ 等价于最大化 $\ln \omega$。利用对数的加法性质和斯特林近似，我们有

$$\ln \omega = \ln N! + \sum_i (n_i \ln g_i - n_i \ln n_i + n_i),$$

所以

$$\frac{\partial \ln \omega}{\partial n_i} = \ln g_i - \ln n_i - 1 + 1 = \ln \frac{g_i}{n_i}.$$

遵循拉格朗日乘数技术的步骤，我们得到：

$$\frac{\partial \mathcal{L}}{\partial n_i} = \frac{\partial \ln \omega}{\partial n_i} + \alpha \frac{\partial \phi}{\partial n_i} - \beta \frac{\partial \psi}{\partial n_i} = \ln \frac{g_i}{n_i} + \alpha - \beta \epsilon_i = 0.$$

上述表达式导出

$$\ln \frac{n_i}{g_i} = \alpha - \beta \epsilon_i,$$

或

$$n_i = g_i e^{\alpha} e^{-\beta \epsilon_i},$$

这就是我们一直在寻找的指数行为。

![](img/d6bd39320b0789a00d3e4ce0012d4483_110_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 重温理想气体

## 6.1 一点量子力学

量子力学提供了一种思考理想气体的不同方式。理想气体中的单个粒子可以用一个波函数来描述，该波函数代表了它们存在的概率性质。让我们从一个一维例子开始，其中波函数 $\psi(x)$ 满足与时间无关的薛定谔方程：

$$-\frac{\hbar^2}{2m} \frac{d^2\psi(x)}{dx^2} + V(x)\psi(x) = \epsilon\psi(x).$$

一个质量为 $m$、能量为 $\epsilon$ 的粒子被限制在指定体积内，可以被建模为受到一个势能 $V(x)$ 的作用，该势能在指定范围内（0 到 $L$ 之间）为零，在范围外为无穷大，因此 $\psi(x \leq 0) = 0$ 且 $\psi(x \geq L) = 0$。粒子在内部的相应波函数满足以下微分方程和边界条件：

$$-\frac{\hbar^2}{2m} \frac{d^2\psi(x)}{dx^2} = \epsilon\psi(x),$$
$$\psi(0) = \psi(L) = 0.$$

解可以写成如下形式：

$$\psi_n(x) = A\sin(k_n x),$$

其中 $k_n = \frac{n\pi}{L}$，$n = 1, 2, 3, \ldots$

归一化条件决定了振幅 $A$。通过将解代回薛定谔方程，我们可以找到粒子的能量为

$$\epsilon(n) = \frac{\hbar^2 k_n^2}{2m} = \frac{h^2}{8mL^2}n^2,$$

这揭示了能级的离散性质，取决于量子数 $n$。注意 $\hbar = \frac{h}{2\pi}$。

让我们可视化前几个能级。为方便起见，我们将在代码中假设 $\frac{h^2}{8mL^2} = 1$。

```
# Code Block 6.1

# Sketch the wavefunctions of a particle
# in an infinite well for the first 4 energy levels.

import numpy as np
import matplotlib.pyplot as plt

pi = 3.1415
L = 1
dx = 0.01
x = np.arange(0,L,dx)

for n in range(1,5):
    E = n**2
    kn = n*pi/L
    psi = np.sin(kn*x)
    psi = psi/np.sqrt(np.sum(psi**2)) # normalization
    # but the normalized wavefunction looks too short or tall,
    # so adjust the height of psi a bit (just for cosmetics).
    psi = psi*8

    plt.plot((0,L),(E,E),color='gray')
    plt.plot(x,psi+E,color='black',linewidth=3)
    plt.text(L+0.15,E,"n = %d"%n)

xbox_left = np.array([-0.1*L,0,0,-0.1*L])
ybox_left = np.array([0,0,E*1.1,E*1.1])

xbox_right = np.array([1.1*L,L,L,1.1*L])
ybox_right = np.array([0,0,E*1.1,E*1.1])

plt.fill(xbox_left,ybox_left,color='#CCCCCC')
plt.fill(xbox_right,ybox_right,color='#CCCCCC')
```

plt.plot((0,0),(0,E*1.1),color='gray')
plt.plot((L,L),(0,E*1.1),color='gray')
plt.ylim((0,E*1.1))
plt.xlabel('位置')
plt.ylabel('能量')
plt.axis('off')
plt.savefig('fig_ch6_wavefunc.eps')
plt.show()

![](img/d6bd39320b0789a00d3e4ce0012d4483_113_0.png)

## 6.2 简并度

上述计算表明，受限空间（无限深势阱）中的粒子具有离散的、量子化的能级，且只有这些能量是允许的。如果我们将这个模型扩展到三维空间，我们将考虑一个被限制在边长为 $L$ 的立方体中的三维波函数 $\psi(x, y, z)$。

此时，总能量将由三个量子数 $(n_x, n_y, n_z)$ 指定，并且 $L = V^{1/3}$，因此

$$\epsilon(n) = \frac{h^2}{8mL^2}(n_x^2 + n_y^2 + n_z^2) = \frac{h^2}{8mV^{2/3}}n^2.$$

然后，我们会遇到这样的情况：即使总能量相同，粒子的量子态也可能不同。例如，对于单个能量值 $\epsilon = h^2/(8mV^{2/3})$，可能存在三种不同的量子态：$n_x = 1, n_y = n_z = 0$，或 $n_y = 1, n_x = n_z = 0$，或 $n_z = 1, n_x = n_y = 0$。打个比方，考虑一栋有许多不同房间和不同楼层的建筑。一个人在不同楼层可能具有不同的重力势能，但在同一楼层的不同位置也可能具有相同的能量。正如前一章简要介绍的，我们将具有相同能量的不同状态称为“简并”。以下代码计算了不同能量值的简并情况数量，揭示了在理想气体情况下，简并度平均随能量增加而增加。

```
# 代码块 6.2

# 让我们计算不同能级的简并情况。

import numpy as np
import matplotlib.pyplot as plt

# E = 总能量
# i, j, k = 量子数 nx, ny, nz
# g = 简并态的数量

def break_into_sum_square (E,verbose=False):
    g = 0
    Emax = int(np.sqrt(E))+1
    for i in range(1,Emax):
        for j in range(1,Emax):
            for k in range(1,Emax):
                if i**2+j**2+k**2 == E:
                    g = g+1
                    if verbose:
                        print("%d^2 + %d^2 + %d^2 = %d"%(i,j,k,E))
    if verbose: print("简并度 = %d\n"%g)
    return g

break_into_sum_square(3,verbose=True)
break_into_sum_square(99,verbose=True)
break_into_sum_square(101,verbose=True)

assert break_into_sum_square(3)==1
assert break_into_sum_square(9)==3
```

1^2 + 1^2 + 1^2 = 3
简并度 = 1

1^2 + 7^2 + 7^2 = 99
3^2 + 3^2 + 9^2 = 99
3^2 + 9^2 + 3^2 = 99
5^2 + 5^2 + 7^2 = 99
5^2 + 7^2 + 5^2 = 99
7^2 + 1^2 + 7^2 = 99
7^2 + 5^2 + 5^2 = 99
7^2 + 7^2 + 1^2 = 99
9^2 + 3^2 + 3^2 = 99
简并度 = 9

1^2 + 6^2 + 8^2 = 101
1^2 + 8^2 + 6^2 = 101
2^2 + 4^2 + 9^2 = 101
2^2 + 9^2 + 4^2 = 101
4^2 + 2^2 + 9^2 = 101
4^2 + 6^2 + 7^2 = 101
4^2 + 7^2 + 6^2 = 101
4^2 + 9^2 + 2^2 = 101
6^2 + 1^2 + 8^2 = 101
6^2 + 4^2 + 7^2 = 101
6^2 + 7^2 + 4^2 = 101
6^2 + 8^2 + 1^2 = 101
7^2 + 4^2 + 6^2 = 101
7^2 + 6^2 + 4^2 = 101
8^2 + 1^2 + 6^2 = 101
8^2 + 6^2 + 1^2 = 101
9^2 + 2^2 + 4^2 = 101
9^2 + 4^2 + 2^2 = 101
简并度 = 18

```
# 代码块 6.3

# 现在观察一个较大的范围。

E_range = range(1000)
g_range = np.zeros(len(E_range))
for E in E_range:
    g_range[E] = break_into_sum_square(E)

plt.scatter(E_range,g_range,color='gray',s=3)
plt.xlabel('E')
plt.ylabel('简并度')
plt.savefig('fig_ch6_degeneracy_scatter.eps')
plt.show()
```

102 ■ 使用 Python 模拟的热物理教程 (TPTPS)

![](img/d6bd39320b0789a00d3e4ce0012d4483_116_0.png)

图 6.2

![](img/d6bd39320b0789a00d3e4ce0012d4483_116_1.png)

图 6.3

这个计数过程可以通过想象一个八分之一球体来近似。想象一个位于正卦限的球体，它包围着整数格点。你可能还记得第3章中的球壳图形，但现在三个轴被替换为正整数 $n_x$、$n_y$ 和 $n_z$。具有相同能量的简并态的数量将等于与半径为 $n$ 的球体相交的格点数量，其中 $n^2 = n_x^2 + n_y^2 + n_z^2$。

为了使这个论证更正式，我们定义 $N(n)$ 为半径为 $n$ 的球体内所包围的整数格点数量。那么 $N(n)$ 将近似等于球体的体积，$\frac{4}{3}\pi n^3$。我们可以定义格点密度为 $g(n)$，因此在 $n$ 和 $n + dn$ 之间的格点数量将是 $g(n)dn = N(n + dn) - N(n)$。因此，$g(n) = \frac{dN(n)}{dn}$。接下来，我们建立关系 $n^2 = n_x^2 + n_y^2 + n_z^2 = \epsilon \frac{8mV^{2/3}}{h^2}$。通过变量替换（$n \rightarrow \epsilon$），

$$n = \sqrt{\epsilon \frac{8mV^{2/3}}{h^2}}, \quad \text{所以} \quad \frac{dn}{d\epsilon} = \frac{1}{2\sqrt{\epsilon}} \sqrt{\frac{8mV^{2/3}}{h^2}}.$$

这导出了 $\epsilon$ 处简并度的数学表达式：

$$g(\epsilon) = \frac{dN(n)}{dn} \frac{dn}{d\epsilon} = \frac{\pi}{4} \left( \frac{8mV^{2/3}}{h^2} \right)^{3/2} \epsilon^{1/2} = \frac{4\sqrt{2}\pi V m^{3/2}}{h^3} \epsilon^{1/2}.$$

我们取整个球体的八分之一，因为量子数仅为正整数。

图 6.4 显示这个近似相当好。

```
# 代码块 6.4

# 将简并度及其移动平均与连续近似进行比较。

# 连续近似
g_cont = (3.1415/4)*np.sqrt(E_range)
plt.scatter(E_range,g_range,color='gray',s=4)
plt.plot(E_range,g_cont,color='black',linewidth=3)
plt.xlabel('E')
plt.ylabel('简并度')
legend_txt = ('直接计数','连续近似')
plt.legend(legend_txt,framealpha=1)
plt.savefig('fig_ch6_degeneracy_scatter_cont_approx.eps')
plt.show()

# 移动平均
window = 10
newE = len(E_range)-window
g_avg = np.zeros(newE)
E_avg = np.zeros(newE)

for i in range(newE):
    E_avg[i] = np.sum(E_range[i:i+window])/window
    g_avg[i] = np.sum(g_range[i:i+window])/window
# 注意：减去 window/2，因为我们是在一个值周围取平均。
E_avg = E_avg - window/2

plt.scatter(E_avg,g_avg,color='gray',s=3)
plt.plot(E_range,g_cont,color='black',linewidth=3)
plt.xlabel('E')
plt.ylabel('简并度')
legend_txt = ('移动平均','连续近似')
plt.legend(legend_txt,framealpha=1)
plt.savefig('fig_ch6_degeneracy_scatter_cont_approx_moving_avg.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_119_0.png)

图 6.4

## 6.3 配分函数

在力学和电动力学中，一个标量函数——势能，可以揭示力的方向和大小。另一个标量函数——拉格朗日量，可用于推导物体的运动方程。在统计力学中，一个被称为配分函数（通常记为 Z）的标量函数扮演着类似的角色。它使我们能够方便地推导出各种热力学量，如内能。

在前几章中，我们运用了统计力学的关键原理：由许多独立组分构成的热系统，其行为可以通过能量和熵（即概率）两方面的考量来计算和预测。

根据玻尔兹曼分布，处于量子态 $\epsilon$ 的概率与以下表达式成正比：

$$P(\epsilon) = \frac{N(\epsilon)}{N} \propto g(\epsilon)e^{-\epsilon/k_B T}.$$

在前面的章节中，我们使用 $k$ 表示玻尔兹曼分布，但我们将采用符号 $k_B$ 以表示它是著名的玻尔兹曼常数，并将其与波数 $k_n = n\pi/L$ 区分开来。

上式中的比例常数定义为 $1/Z$，即配分函数的倒数。它可以通过归一化约束 $\int_0^\infty P(\epsilon)d\epsilon = 1$（注意 $\epsilon \ge 0$）来确定。

换句话说，

$$Z = \int_0^\infty g(\epsilon)e^{-\epsilon/k_B T}d\epsilon.$$

将上述表达式与理想气体的 $g(\epsilon)$ 表达式结合起来，我们得到

$$Z = \int_0^\infty \frac{4\sqrt{2}\pi V m^{3/2}}{h^3} \epsilon^{1/2} e^{-\epsilon/k_B T} d\epsilon.$$

为了简化积分，我们可以进行变量替换，$\frac{\epsilon}{k_B T} \to x$，这样同一个积分可以写成如下形式：

$$Z = \alpha \int_0^\infty x^{1/2} e^{-x} dx,$$

其中 $\alpha = 4\sqrt{2}\pi \left(\frac{mk_B}{h^2}\right)^{3/2} VT^{3/2}$，而 $x$ 是一个无量纲的积分变量。我们注意到，除了 $V$ 和 $T$ 之外，其他所有量都只是常数。该积分是有限的，且等于 $\frac{\sqrt{\pi}}{2}$，这将在后续的代码块中展示。

因此，我们得到了理想气体配分函数的最终表达式：

$$Z = \left(\frac{2\pi mk_B}{h^2}\right)^{3/2} VT^{3/2}.$$

这里我们将展示如何使用 Python 进行符号计算。我们将数值计算和符号计算 $x^{1/2}e^{-x}$ 的积分。`sympy` 模块允许我们进行符号计算，它给出了精确的数值 0.886226925452758，而使用 `np.sum()` 的数值计算在积分步长 `dx` 足够小时会趋近于这个值。

```
# 代码块 6.5

# 数值计算。

import numpy as np
import matplotlib.pyplot as plt

dx = 0.001
x = np.arange(0,10,dx)
y = x**(0.5)*np.exp(-x)
plt.plot(x,y,color='k')
plt.xlabel('x')
plt.savefig('fig_ch6_integral_demo.eps')
plt.show()
# 曲线下面积
print("Integral = %8.7f"%(np.sum(y)*dx))
```

Integral = 0.8860699

![](img/d6bd39320b0789a00d3e4ce0012d4483_122_0.png)

图 6.5

```
# 代码块 6.6

# 符号计算版本 1

import sympy as sym

x = sym.Symbol('x')
# sym.oo 是表示无穷大的符号常数。
sym.integrate(x**(0.5)*sym.exp(-x), (x,0,sym.oo))
```

0.886226925452758

让我们再做一个巧妙的变量替换，$x \rightarrow y^2$，于是有

> $$\int_0^\infty x^{1/2}e^{-x}dx = \int_0^\infty ye^{-y^2}(2ydy) = 2\int_0^\infty y^2e^{-y^2}dy.$$

当后一个积分按如下方式输入到 **sympy** 中时，我们得到了解析解 $\frac{\sqrt{\pi}}{2}$。

```
# 代码块 6.7

# 符号计算版本 2

y = sym.Symbol('y')
sym.integrate(2*(y**2)*sym.exp(-y**2), (y,0,sym.oo))
```

$$\frac{\sqrt{\pi}}{2}$$

## 6.4 理想气体的平均能量

让我们考虑另一个数学关系：配分函数的自然对数对温度的导数，$\frac{\partial \ln Z}{\partial T}$，其中 $T$ 被视为配分函数的变量。

$$\frac{\partial \ln Z}{\partial T} = \frac{\partial \ln Z}{\partial Z} \frac{\partial Z}{\partial T} = \frac{1}{Z} \frac{\partial Z}{\partial T} = \frac{1}{Z} \frac{\partial}{\partial T} \int_0^\infty g(\epsilon) e^{-\epsilon/k_B T} d\epsilon = \frac{1}{k_B T^2} \frac{1}{Z} \int_0^\infty \epsilon g(\epsilon) e^{-\epsilon/k_B T} d\epsilon.$$

在后一个表达式中，我们可以识别出被积函数除以 $Z$ 后是 $\epsilon$ 乘以概率 $P(\epsilon)$，因此可以进一步写成

$$\frac{\partial \ln Z}{\partial T} = \frac{1}{k_B T^2} \int_0^\infty \epsilon P(\epsilon) d\epsilon.$$

因为平均能量 $<U> = \int_0^\infty \epsilon P(\epsilon) d\epsilon$，我们得出结论

$$<U> = k_B T^2 \frac{\partial \ln Z}{\partial T}.$$

换句话说，如果已知配分函数的数学形式，它允许我们计算热力学系统的平均能量。我们可以对 $T$ 求其偏导数。让我们将这个结果应用于理想气体的情况：

$$<U> = k_B T^2 \frac{\partial \ln Z}{\partial T} = k_B T^2 \frac{\partial}{\partial T} \ln \left[ \left( \frac{2\pi m k_B}{h^2} \right)^{3/2} V T^{3/2} \right] = k_B T^2 \left( \frac{3}{2} \right) \frac{\partial \ln T}{\partial T} = \frac{3}{2} k_B T.$$

我们刚刚重现了 $<U> = \frac{3}{2}k_BT$，这是气体动理论的主要结论之一。这是一个重要且令人振奋的结果，因为我们使用两种不同的方法推导出了这个关系。

## 6.5 可视化简并能级

以下代码块生成了一个用于可视化简并能级的示例图。与之前一样，纵轴代表能级，水平轴上的方框数量对应于每个能级的简并态数量。正如我们上面讨论的，较高的能级往往具有更多的简并态，如图 6.6 所示。

```
# 代码块 6.8

def sketch_occupancy_with_degeneracy(n):

    # 定义方框大小
    marg = 0.1 # 边距大小
    h = 1.0-2*marg
    w = 1.0-2*marg
    xbox = np.array([marg,marg+w,marg+w,marg])
    ybox = np.array([marg,marg,marg+h,marg+h])

    N = len(n) # 能级数量
    max_g = 1 # 最大简并态数
    for each_level in n:
        max_g = np.max([max_g,len(each_level)])

    for i in range(N):
        for j in range(len(n[i])):
            plt.fill(xbox+j,ybox+i,color="#AAAAAA")
            x = (np.random.uniform(size=n[i][j])-0.5)*w*0.9+0.5+j
            y = (np.random.uniform(size=n[i][j])-0.5)*h*0.9+0.5+i
            plt.scatter(x,y,marker='.',color='k',s=50,zorder=2.5)

    plt.yticks([])
    plt.xticks([])
    plt.ylabel('Energy Levels')
    plt.axis('equal')
    plt.title("Occupancy:\n%s"%n)
    plt.box(on=False)

n = list([[5],[2,1,0],[0,0,1,2,0],[0,1,0,0,0,0,0]])
fig = plt.figure(figsize=(6,4))
```

```
sketch_occupancy_with_degeneracy(n)
plt.arrow(0, 0, 0, len(n)-0.1, head_width=0.05, head_length=0.1)
plt.savefig('fig_ch6_occupancy_with_degeneracy.eps')
plt.show()
```

Occupancy:
[[5], [2, 1, 0], [0, 0, 1, 2, 0], [0, 1, 0, 0, 0, 0, 0]]

![](img/d6bd39320b0789a00d3e4ce0012d4483_125_0.png)

图 6.6

![](img/d6bd39320b0789a00d3e4ce0012d4483_126_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 第 7 章

## 重温热力学过程

### 7.1 复习

热力学第一定律是能量守恒原理的表述。在经典表述中，它通常写作

$$dU = \delta Q - \delta W,$$

其中 $U$ 是热力学系统（如理想气体）的内能，$U$ 的变化来自热量交换 $Q$ 或系统对外做功 $W$。（符号 $\delta$ 表示 $Q$ 和 $W$ 是非恰当微分，这意味着这些变量是路径依赖的。换句话说，即使起点和终点可能相同，热力学过程的细节也会影响 $Q$ 和 $W$ 的积分。例如，一个理想气体可以从特定的初始条件 $P_i$ 和 $V_i$ 出发，通过两种不同的过程达到终态 $P_f$ 和 $V_f$：(1) 等温过程，或 (2) 先等容后等压过程。

114 ■ 使用 Python 模拟的热物理教程 (TPTPS)

![](img/d6bd39320b0789a00d3e4ce0012d4483_128_0.png)

图 7.1

这两种不同过程中涉及的 $Q$ 和 $W$ 的总量会不同，但内能的总变化 $U_f - U_i$ 将是相同的。换句话说，我们可以通过许多不同的方式改变热力学系统的内能，每种方式都涉及 $Q$ 和 $W$ 的不同组合。）

在统计力学中，第 $i$ 个能级 $\epsilon_i$ 上有 $N_i$ 个粒子，因此总能量由所有粒子的能量之和给出，$U = \sum_i N_i \epsilon_i$，这提供了一种思考内能变化的不同方式：

$$dU = \sum_i dN_i \epsilon_i + \sum_i N_i d\epsilon_i.$$

换句话说，$U$ 的任何变化可能是由于能级占据数的变化或能级本身的变化。可以想象这样一种情况：一栋楼里有 $N$ 个人，当人们在楼层间移动（$dN$）或当载人的电梯垂直移动（$d\epsilon$）时，这些人的总重力势能可能会改变。

关于 $dU$ 的这两种表达式提供了关于热力学系统能量的不同见解。我们可以将 $U$ 描述为受热量 Q 流入/流出或对系统做功 W 的影响。或者，我们可以将 U 视为由 N_i 和 ε_i 的变化引起。当统一这些描述时，热量影响 N_i，而功影响能级 ε_i。例如，总内能可以通过向系统添加热量或对系统做功来增加。当添加热量时，低能级的粒子被提升到更高的能级。当绝热做功（无任何热交换）时，能级本身上升，而占据数保持不变。更一般地说，这两种机制的组合决定了内能的变化。

在本节中，我们将重温理想气体的热力学过程主题，并利用我们在前几章中建立的统计力学见解来审视它们。我们将使用关于玻尔兹曼分布的结果，其中

$$\frac{N_i}{N} = \frac{g(\epsilon_i)e^{-\epsilon_i/k_B T}}{Z}$$ (占据数方程)，

其中 Z 是配分函数，g(ε_i) 是简并度。

当我们将理想气体视为封闭在三维刚性盒子中的 N 个不可区分的量子粒子时，我们得到以下结果：

$$\epsilon_i = \frac{h^2}{8mV^{2/3}}(n_x^2 + n_y^2 + n_z^2)$$ (能量方程)，

其中 n 是正整数。

能级的简并度 g(ε_i) 可以用以下表达式近似：

$$g(\epsilon_i) = \frac{4\sqrt{2}\pi V m^{3/2}}{h^3} \epsilon_i^{1/2}$$ (简并度方程)。

理想气体的配分函数为

$$Z = \left(\frac{2\pi m k_B}{h^2}\right)^{3/2} V T^{3/2}$$ (配分函数)。

## 7.2 热力学过程

在接下来的数值分析中，我们将改变 $T$ 和 $V$。当我们改变 $T$ 时，不同能级的占据情况将根据上述占据方程发生变化。随着 $T$ 的升高，较低的能级仍然比较高的能级更受青睐，但不同能级上粒子数的差异会减小，占据数在量级上变得更加可比。当气体被压缩且 $V$ 减小时，能级 $\epsilon_i$ 会根据上述能量方程增加。每个能级的简并度也会根据上述简并度方程发生变化。以下辅助函数实现了这些方程。为了数值计算的简便，我们假设常数 $k_B$、$m$ 和 $h$ 在所有计算中取值为 1。

```python
# 代码块 7.1

import numpy as np
import matplotlib.pyplot as plt

# 常数。
h = 1. # 普朗克常数
k_b = 1. # 玻尔兹曼常数
m = 1. # 粒子质量
pi = 3.141592

def e_n (V,n): # 能量方程
    e = h**2/(8*m)*n**2/(V**(2/3))
    return e

def g_n (n): # 给定 n 的简并度（在正卦限内）
    g = (1/8)*4*pi*n**2 # 格点密度
    return g

def g_e (V,e): # 简并度方程
    g = np.zeros(len(e))
    g = 4*np.sqrt(2)*pi*m**(3/2)*V*e**(1/2)/h**3
    return g

def Z (V,T): # 配分函数
    Z = V*(2*pi*m*k_b*T/h**2)**(3/2)
    return Z
```

```python
def P_n (V,T,n): # 占据方程
    # 占据概率
    e = e_n(V,n)
    bf = np.exp(-e/k_b/T) # 玻尔兹曼分布
    P = bf*g_n(n)/Z(V,T)
    return P
```

请注意，能量方程中的 $n$（$n_x, n_y, n_z$）是正整数，用于指定单个粒子的量子态，且 $n^2 = n_x^2 + n_y^2 + n_z^2$。一个很好的几何图像是半径为 $n$ 的三维球体以及整数格点，如[第 6 章](Chapter 6)所示。对于给定的 $T$ 和 $V$，每个粒子将占据正卦限（即球体的八分之一）内格点所代表的状态之一。在实现上述辅助函数时，我们也根据这个量子数 $n$ 定义了简并度为 $g(n) = 4\pi n^2/8$。根据你选择的变量（能量 $\epsilon$ 或量子数 $n$），存在简并度函数：$g(\epsilon)$，`g_e()` 或 $g(n)$，`g_n()`。

一个有趣的问题是，是否可以有多个粒子占据同一个状态（参见费米子与玻色子），但在我们的讨论中，我们将假设即使对于很大的 $N$，状态数也远多于粒子数，因此多个粒子占据同一状态的可能性极小。这个假设被称为稀薄气体极限。

那么，对于给定的 $T$ 和 $V$，我们可以用函数 `e_n()` 计算能量 $\epsilon(n)$ 的分布。我们也可以考察 $P(n)$ 的分布，即函数 `P_n()`，它根据玻尔兹曼分布确定占据概率。对于每个 $n$，$\epsilon(n)P(n)$ 代表能量密度，其积分 $\int_0^\infty \epsilon(n)P(n)dn$ 等于平均内能。以下代码块中的函数 `U_n(V,T,n)` 通过数值求和能量密度来计算给定 $V$、$T$ 和 $n$ 时的总内能：`U = np.sum(P*e)*dn`。$n$ 表示量子态（例如 $n_x, n_y, n_z$），这与占据数 $N_i$ 不同。让我们针对特定的 $T$ 和 $V$ 值来考察这些。

```python
# 代码块 7.2

def U_n (V,T,n):
    # 数值积分能量密度并得到 U。
    e = e_n(V,n)
    dn = n[1]-n[0]
    P = P_n(V,T,n)
    U = np.sum(P*e)*dn
    return U
```

```python
def plot_results (V_range,T_range,n,plot_filename=''):
    N = len(T_range)
    U_range = np.zeros(N)

    if N>1:
        color_range = np.linspace(0.8,0.2,N)
    else:
        color_range = np.zeros(N)

    fig, axes = plt.subplots(1,5,figsize=(8,3))
    for j in range(N):
        col = (color_range[j],color_range[j],color_range[j])
        T = T_range[j]
        V = V_range[j]
        e = e_n(V,n)
        U = U_n(V,T,n)

        axes[0].plot(T,V,'o',color=col)
        axes[1].plot(n,e,'-',color=col)
        axes[2].plot(n,P_n(V,T,n),'-',color=col)
        axes[3].plot(n,e*P_n(V,T,n),'-',color=col)
        axes[4].plot(T,U,'o',color=col)

    axes[0].set_xlabel('T')
    axes[0].set_ylabel('V')
    axes[0].set_xlim((0.0,2.5))
    axes[0].set_ylim((0.0,2.5))
    axes[1].set_xlabel('量子态 (n)')
    axes[1].set_ylabel('$\epsilon(n)$')
    axes[2].set_xlabel('量子态 (n)')
    axes[2].set_ylabel('$P(n)$')
    axes[3].set_xlabel('量子态 (n)')
    axes[3].set_ylabel('$\epsilon(n) P(n)$')
    axes[4].plot(np.array([0,2]),3/2*np.array([0,2]),'k-')
    axes[4].set_xlabel('T')
    axes[4].set_ylabel('U')
    axes[4].set_xlim((0,2.1))

    plt.tight_layout()
    if len(plot_filename)>0:
        plt.savefig(plot_filename)
    plt.show()

n = np.arange(0,15,0.1)
T_range = [1]
V_range = [1]
plot_results(V_range,T_range,n,plot_filename='fig_ch7_singleTV.eps')
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_133_0.png)

以上五个图需要仔细观察。第一个图中的点指定了理想气体在 $V$-vs.-$T$ 空间中的状态。接下来的 3 个图显示了 $\epsilon(n)$、$P(n)$ 和 $\epsilon(n)P(n)$ 作为量子数 $n$ 的函数。$\epsilon(n)$ 显示了能级。$P(n)$ 显示了玻尔兹曼分布（即，较高能级被占据的可能性较小），同时考虑了简并度和状态空间的大小（即，较低量子态被占据的可能性较小，因为对于低 $n$，状态数很少），正如我们在第 3 章中通过描述气体粒子速度的麦克斯韦-玻尔兹曼分布所观察到的那样。$\epsilon(n)P(n)$ 显示了能量密度的谱，其积分等于总内能 $U$。最后一个图中的点再次指定了理想气体的状态，现在是在 $U$-vs.-$T$ 空间中。正如预期的那样，该点位于直线 $U = \frac{3}{2}Nk_BT$ 上。

现在让我们考察不同热力学过程中 $\epsilon(n)$ 和 $P(n)$ 的分布，这些过程覆盖了不同的 $T$ 和 $V$ 范围，在每个图中通过点和曲线的对比来区分。

第一个过程是等容过程，其中 $V$ 保持不变，如图 7.3 所示。我们注意到，通过 $\epsilon(n)$-vs.-$n$ 图可视化的能级没有变化。对于更高的 $T$，具有更高 $n$ 值的量子态更有可能被占据，如中间图中向右移动的曲线所示。因此，在温度升高的等容过程中，粒子从较低能级移动到较高能级，导致内能整体增加。等容过程中的功 $\delta W$ 为零，因此注入理想气体的热量 $\delta Q$ 负责 $U$ 的变化。

第二个过程如图 7.4 所示，是绝热过程，其中没有热量进出（$\delta Q = 0$），因此每个量子态的占据情况不变，而能级本身发生变化。因此，沿着由 $PV^\gamma = \text{constant}$ 或 $TV^{\gamma-1} = \text{constant}$ 描述的绝热线，对于不同的 $V$ 和 $T$ 值，$P(n)$ 的分布是相同的。在更高 $T$ 时内能 $U$ 的增加来自于能级的提升。

想象一下，一群人分散在一栋高层建筑中。集体的重力势能（类似于 $U$）可以通过人们移动到更高的楼层来增加。另一种情况是每个人都停留在同一楼层，但每一层都神秘地升高了。

我们考察的第三个过程是等温过程，其中 $T$ 保持不变。在这种情况下，$\epsilon(n)$ 和 $P(n)$ 都会变化，但变化方式使得 $\epsilon(n)P(n)$ 的积分保持不变。例如，随着 $V$ 增加，与每个量子态 $n$ 相关联的能级降低。然而，增加的热量能量将较低量子态的气体粒子提升到较高的状态。在等温过程中，这两个相反的趋势完美匹配，因此综合结果是 $U$ 保持不变，如图 7.5 所示。

```python
# 代码块 7.3
# 比较不同的热力学过程。

# 情况 1：de = 0（或 dW = 0）
print('V = const（等容过程）')
print('e(n)-vs-n 相同。')
T_range = np.arange(0.5,2.1,0.25)
V_range = np.ones(len(T_range))
plot_results(V_range,T_range,n,plot_filename='fig_ch7_dVzero.eps')

# 情况 2：dn = 0（或 dQ = 0）
# 根据 PV**gamma = const = TV**(gamma-1) 改变 V
print('Q = const（绝热过程）')
print('P(n)-vs-n 相同。')
T_range = np.arange(0.5,2.1,0.25)
gamma = 5./3.
V_range = 1/T_range**(1/(gamma-1))
plot_results(V_range,T_range,n,plot_filename='fig_ch7_dQzero.eps')

# 情况 3：dT = 0（或 dU = 0）。
print('T = const（等温过程）')
print('e(n)P(n) 的积分相同。')
V_range = np.arange(0.5,2.1,0.25)
T_range = np.ones(len(V_range))
plot_results(V_range,T_range,n,plot_filename='fig_ch7_dTzero.eps')
```

V = 常数（等容过程）
e(n)-vs-n 曲线相同。

![](img/d6bd39320b0789a00d3e4ce0012d4483_135_0.png)

Q = 常数（绝热过程）
P(n)-vs-n 曲线相同。

![](img/d6bd39320b0789a00d3e4ce0012d4483_135_1.png)

T = 常数（等温过程）
e(n)P(n) 的积分相同。

![](img/d6bd39320b0789a00d3e4ce0012d4483_135_2.png)

122 ■ 使用 Python 模拟的热物理教程 (TPTPS)

上述绘图练习说明，热力学过程可以从量子态的占据数和能量角度进行分析。这种分析补充了涉及改变 V 的机械功和热力学过程中热通量的经典观点。

## 7.3 检查

以下代码块对之前的数值程序进行了几项合理性检查。首先，函数 P_n 创建 P(n)，使得无论 T 和 V 取何值，$\int_0^\infty P(n)dn = 1$。其次，函数 U_n 近似计算 $\int_0^\infty \epsilon(n)P(n)dn$，该值应等于 $\frac{3}{2}Nk_BT$。鉴于我们数值上简化了 $k_B = 1$ 和 $N = 1$，U_n 在 T = 1 时应返回接近 1.5 的值，在 T = 2 时应返回接近 3.0 的值。

```
# Code Block 7.4

T = 1
V = 1
print('Normalization Check: Following values should be close to 1.0')
dn = 0.0001
n = np.arange(0,100,dn)
print("%.16f (for V=%f, T=%f) "%(dn*np.sum(P_n(V,2*T,n)),V, 2*T))
print("%.16f (for V=%f, T=%f) "%(dn*np.sum(P_n(V,2*T,n)),V, T))
print("%.16f (for V=%f, T=%f) "%(dn*np.sum(P_n(V,2*T,n)),2*V, T))
print("%.16f (for V=%f, T=%f) "%(dn*np.sum(P_n(V,2*T,n)),2*V, 2*T))
print('')
print('Total Energy Check: U = (3/2)*NkT')
print("U = %f (for V=%f, T=%f)"%(U_n (V,T,n),V,T))
print("U = %f (for V=%f, T=%f)"%(U_n (2*V,T,n),2*V, T))
print("U = %f (for V=%f, T=%f)"%(U_n (V,2*T,n),V, 2*T))
print("U = %f (for V=%f, T=%f)"%(U_n (2*V,2*T,n),2*V, 2*T))
```

归一化检查：以下值应接近 1.0
1.0000001040220627 (for V=1.000000, T=2.000000)
1.0000001040220627 (for V=1.000000, T=1.000000)
1.0000001040220627 (for V=2.000000, T=1.000000)
1.0000001040220627 (for V=2.000000, T=2.000000)

总能量检查：U = (3/2)*NkT
U = 1.500000 (for V=1.000000, T=1.000000)
U = 1.500000 (for V=2.000000, T=1.000000)
U = 3.000000 (for V=1.000000, T=2.000000)
U = 3.000000 (for V=2.000000, T=2.000000)

# 第 8 章

## 熵、温度、能量及其他势

### 8.1 熵

在统计力学中，熵 $S$ 定义如下：

$$S = k_B \ln \omega.$$

它正比于微观状态数 $\omega$，比例常数是玻尔兹曼常数 $k_B$。熵是热物理学中最基本的概念之一，它帮助我们理解热力学状态如何随时间演化。在一个简单的力学系统中，比如一个放置在有山丘和山谷的地形上的小球，我们可以根据其初始速度和当前位置地形形状（即梯度）的分析来预测小球的轨迹。如果小球静止处西侧有一个陡坡，它将开始向那个方向滚动，降低其重力势能并获得动能。

类似地，我们可以通过分析其熵来预测一个具有固定内能的孤立热力学系统将如何演化，因为系统将向熵更高的状态移动。换句话说，系统倾向于具有更多可能构型的状态，因为高熵状态更可能出现。

让我们重新审视之前将 5 美元分给三个人的例子。我们列出了所有可能的排列，并表明一个人拥有所有钱的可能性最小，因为只有一种方式可以安排这种情况。然而，将五张 1 美元纸币广泛分配给所有人的方式则更多。我们在模拟气体分子的弹性碰撞时观察到了类似的行为。即使我们从模拟开始时让一个粒子拥有所有能量（这是一种不太可能的情况），总动能最终也会在所有粒子之间共享（不是均匀地，而是以指数形式），因为这种分布更有可能。在前面的章节中，我们证明了玻尔兹曼分布使微观状态数最大化，因此热力学系统在平衡时将呈现这种状态。请注意，系统将继续围绕最终分布动态波动，因为组成粒子将继续通过现有的相互作用机制交换能量。

有些人将熵松散地描述为“无序”的度量，这是一个合理但有限的类比。当排列其组成部分的方式很少时，我们可能认为系统是高度有序的。例如，如果一堆硬币平放且所有硬币的正面都朝上，那么这堆硬币就是高度有序的，熵很低。只有一种方式可以让硬币正面朝上。如果一半硬币正面朝上，另一半正面朝下，只要我们不关心哪些特定的硬币正面朝上，那么可能的构型就多得多，硬币系统就被认为具有高熵。这堆硬币看起来会更无序。类似的类比可以应用于图书馆中的一堆书籍。当书籍按照指定的索书号整齐排列时，系统具有低熵。如果我们忽略索书号系统，将书籍放在图书馆书架上的方式则多得多。除非有主动的过程或代理来组织图书馆，否则系统将倾向于高熵状态。然而，简单地将熵称为“无序”并不能完全捕捉微观状态和概率的概念。

### 8.2 热力学定律

热力学有四条基本定律。

热力学第零定律指出，当两个物体处于热接触时，热量会从热的物体流向冷的物体。最终，它们将在相同的温度 $T$ 下达到热平衡。

热力学第一定律指出，总能量是守恒的，因此它不会神奇地增加或减少。热力学系统内能的任何变化都必须归因于其与环境的热交换或其机械功。正如我们在第 4 章所见，这个概念通常表示为 $dU = \delta Q + \delta W$。

热力学第二定律指出，孤立热力学系统的熵永远不会减少。正如我们之前所讨论的，这是高熵状态更可能出现的结果。

热力学第三定律也涉及熵，并指出在绝对零度极限下，熵趋近于一个常数值。例如，想象一个理想气体接近绝对零度。暂时忽略量子力学，我们会预期所有气体粒子都冻结静止并占据单一的最低能级（$\omega = 1$）。其熵将是一个常数值零，因为 $S = k_B \ln(1) = 0$，这是热力学系统可能的最小值。打个比方，想象一家公司遭遇严重的经济衰退，必须出售所有资产，所有员工必须共享位于一栋大楼地下室的一间办公室。该公司的熵将为零。

现在让我们讨论这三个量 $T$、$U$ 和 $S$ 之间的关系。

### 8.3 温度作为能量与熵变化之比

考虑两个处于热接触的系统，共享固定的总能量 $U$。联合系统的微观状态数是多少？令 $\omega_1(U_1)$ 表示第一个系统在能量为 $U_1$ 时的微观状态数，令 $\omega_2(U_2)$ 表示第二个系统的相同量。那么，具有 $U_1$ 和 $U_2$ 的微观状态数为 $\omega_1(U_1) \omega_2(U_2)$。由于第一个系统的能量 $U_1$ 可以在 0 到 $U$ 之间变化，而 $U_2$ 在 $U$ 到 0 之间变化，因此总微观状态数是所有可能性的总和：

$$\omega(U) = \sum_{U_1} \omega_1(U_1) \omega_2(U_2),$$

其中 $U_1 + U_2 = U$。

在热平衡时，根据热力学第零定律，这两个系统将具有相同的温度，$T_1 = T_2 = T$。根据热力学第二定律，在热平衡时，将达到最可能的状态，即具有最高熵或最大 $\omega(U)$ 的状态。对于两个系统之间的无穷小能量交换，$\omega(U)$ 的微分将为零。数学上，

$$d\omega = \left(\frac{\partial \omega_1}{\partial U_1}\right) \omega_2 dU_1 + \omega_1 \left(\frac{\partial \omega_2}{\partial U_2}\right) dU_2 = 0.$$

将上述表达式除以 $\omega_1 \omega_2$ 并利用 $dU_1 + dU_2 = 0$（这是热力学第一定律的结果），我们得到

$$\left(\frac{\partial \ln \omega_1}{\partial U_1}\right) = \left(\frac{\partial \ln \omega_2}{\partial U_2}\right).$$

根据玻尔兹曼的熵定义 $S = k_B \ln \omega$，上述关系可以写成：

$$\left(\frac{\partial S_1}{\partial U_1}\right) = \left(\frac{\partial S_2}{\partial U_2}\right).$$

换句话说，在热平衡时，这两个系统具有相同的温度和相同的 $\frac{\partial S}{\partial U}$ 值。因此，$T$ 与熵和内能变化之比密切相关，而其他状态变量如 $V$ 保持不变。让我们对 $T$ 做如下定义：

$$T = \left(\frac{\partial U}{\partial S}\right)_V.$$

如果我们进一步允许另一个状态变量 $V$ 发生变化，内能的变化 $dU$ 可以被拆分为两项，其中第一项对应 $dS$ 引起的变化，第二项则对应 $dV$ 引起的变化：

$$dU = \left(\frac{\partial U}{\partial S}\right)_V dS + \left(\frac{\partial U}{\partial V}\right)_S dV = TdS - PdV,$$

其中后一项被识别为机械功的贡献。这是热力学第一定律的另一个有用表达式。这种表述引出了另一个识别式：

$$\delta Q_{\text{reversible}} = TdS.$$

上述表达式中“可逆”过程的限定是一个相当微妙的要点。它与我们为什么对 $Q$ 和 $W$ 使用符号 $\delta$ 而非标准微分符号 $d$ 的原因有关。虽然内能 $U$ 的变化仅取决于热力学过程的起点和终点，但 $Q$ 和 $W$ 则取决于热力学过程的确切路径。这个主题超出了本书的范围，我们鼓励读者在其他热物理学书籍中进一步探究。

## 8.4 确定 $eta = 1/k_B T$

继续熵的定义和玻尔兹曼分布，我们将确定拉格朗日乘子 $\beta$ 是 $k_B T$ 的倒数。我们在第5章中已经得到了以下结果：

$$n_i = g_i e^{\alpha} e^{-\beta \epsilon_i} \quad (\text{玻尔兹曼分布})$$

以及

$$\omega(n_0, n_1, \dots) = N! \prod_{i=0,1,\dots} \frac{g_i^{n_i}}{n_i!} \quad (\text{微观状态数})$$

现在，让我们应用玻尔兹曼的熵定义，并使用斯特林近似和一些代数运算来简化得到的表达式。

$$S = k_B \ln \omega$$
$$= k_B \ln N! + k_B \sum_i (\ln g_i^{n_i} - \ln n_i!)$$
$$= k_B \ln N! + k_B \sum_i (n_i \ln g_i - n_i \ln n_i + n_i)$$
$$= k_B \ln N! + k_B \sum_i (-n_i) \left( \ln \frac{n_i}{g_i} - 1 \right)$$
$$= k_B \ln N! + k_B \sum_i (-n_i) \left( \ln (e^{\alpha} e^{-\beta \epsilon_i}) - 1 \right)$$
$$= k_B \ln N! + k_B \sum_i (-n_i) (\alpha - \beta \epsilon_i - 1)$$
$$= k_B \ln N! - k_B (\alpha - 1) \sum_i n_i + k_B \beta \sum_i n_i \epsilon_i$$
$$= k_B (\ln N! - (\alpha - 1)N) + k_B \beta U$$
$$= S_o + k_B \beta U,$$

其中我们将不依赖于能量的三项合并为 $S_o$。

当我们对熵关于能量求偏导数时，我们得出结论 $k_B \beta = \frac{\partial S}{\partial U}$。此外，正如我们将 $T$ 定义为内能变化与熵变之比（同时保持其他状态变量，如体积 $V$ 和粒子数 $N$ 不变，即 $T = \frac{\partial U}{\partial S}$），我们得到：

$$\beta = \frac{1}{k_B T}.$$

后续关于两能级系统的章节将详细讨论 $T$ 如何影响粒子在两个能级之间的分布。

## 8.5 数学：球体的体积

让我们稍作离题，讨论一下 $d$ 维空间中半径为 $r$ 的球体。这个超球体的体积由下式给出：

$$V_d(r) = \frac{\pi^{d/2}r^d}{\Gamma\left(\frac{d}{2} + 1\right)}.$$

一个称为伽马函数的特殊函数具有以下性质：

$$\Gamma\left(\frac{d}{2} + 1\right) = \begin{cases} k(k-1)\cdots(2)(1) & \text{若 } d = 2k \\ (k-\frac{1}{2})(k-\frac{3}{2})\cdots(\frac{1}{2})\sqrt{\pi} & \text{若 } d = 2k-1 \end{cases}$$

其中 $k$ 是正整数。

伽马函数有一个更通用的定义，$\Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt$，其值对所有复数（非正整数除外）都有定义。伽马函数的阶乘行为可以通过反复进行分部积分来证明。对伽马函数的广泛讨论超出了本书的范围，因此我们将对几个 $d$ 值验证上述体积公式，并建议读者参考其他关于特殊函数的书籍。$\dagger$

以下代码块使用 **sympy** 模块定义了伽马函数 **gamma**。你可以验证，例如，伽马函数在 **d=6** 时的值为 $\Gamma(6/2 + 1) = 3! = 6$，在 **d=8** 时为 $\Gamma(8/2 + 1) = 4! = 24$，这与预期相符。该代码块将此结果应用于 $r = 1$ 的球体体积公式，得到了不同维度下单位球体的体积。特别地，在三维空间（**d=3**）中，体积公式正确地返回了 **4.189**，因为球体的体积是 $\frac{4}{3}\pi r^3 \approx 4.189r^3$。二维球体是一个圆，因此对于 **d=2**，体积公式正确地返回了 **3.142**，因为圆的面积是 $\pi r^2$。一维球体是一条长度为2、从 $-1$ 延伸到 1 的线段，因此 **d=1** 的体积公式返回 2，这与预期相符。

> $\dagger$Brian Hayes 在《美国科学家》杂志上写了一篇关于超球体的有趣文章，题为“第N维的冒险”。(www.americanscientist.org/article/an-adventure-in-the-nth-dimension)

130 ■ 使用Python模拟的热物理学教程 (TPTPS)

```python
# 代码块 8.1

# 获取伽马函数的符号表达式。
import sympy as sym
t = sym.Symbol('t')
z = sym.Symbol('z', positive=True)
gamma = sym.integrate(t**(z-1)*sym.exp(-t), (t,0,sym.oo))

dim_range = range(1,10,1)

print("计算几个样本值的伽马函数。")
for d in dim_range:
    # 将 z 替换为 d/2+1。
    gamma_value = gamma.subs(z,d/2+1)
    print("d = %d, gamma(%2.1f) = %4.3f"%(d,d/2+1,gamma_value))

print("")
print("计算不同维度下单位球体的体积。")
for d in dim_range:
    gamma_value = gamma.subs(z,d/2+1)
    vol_value = (3.1419**(d/2))/gamma_value
    print("d = %d, 球体体积 = %4.3f"%(d,vol_value))
```

计算几个样本值的伽马函数。
d = 1, gamma(1.5) = 0.886
d = 2, gamma(2.0) = 1.000
d = 3, gamma(2.5) = 1.329
d = 4, gamma(3.0) = 2.000
d = 5, gamma(3.5) = 3.323
d = 6, gamma(4.0) = 6.000
d = 7, gamma(4.5) = 11.632
d = 8, gamma(5.0) = 24.000
d = 9, gamma(5.5) = 52.343

计算不同维度下单位球体的体积。
d = 1, 球体体积 = 2.000
d = 2, 球体体积 = 3.142
d = 3, 球体体积 = 4.189
d = 4, 球体体积 = 4.936
d = 5, 球体体积 = 5.265
d = 6, 球体体积 = 5.169
d = 7, 球体体积 = 4.726
d = 8, 球体体积 = 4.060
d = 9, 球体体积 = 3.300

我们可以用类似于第1章计算 π 的方法来进一步探索超球体体积的主题。在下面的代码块中，我们使用 `np.random.random()` 函数在每个维度上生成大量（N_total）介于 -1 和 1 之间的随机点。

d维坐标存储在变量 **coord** 中，这是一个具有 **N_total** 行和 d 列的数组。我们将统计位置距离原点小于1的点的数量，即 **np.sum(dist<1)**，因为这些点位于单位球体内。单位球体内的点数与总点数的比率，将近似于d维空间中单位超球体与边长为2的超立方体的体积之比。

$$\text{比率} = \frac{N_{\text{球内点数}}}{N_{\text{总点数}}} \approx \frac{V_{\text{球体}}}{V_{\text{边长为2的立方体}}} = \frac{V_{\text{球体}}}{2^d}.$$

因此，我们可以通过将点数比率乘以 $2^d$ 来获得球体体积的合理近似值。以下代码块和生成的图表展示了这种方法。有几个有趣的趋势值得注意。随着维度的增加，估计值的波动增大或精度降低，因为要以相同的密度采样更高维度需要指数级更多的点。因此，在固定资源下探索更高维度会迅速变得具有挑战性，并最终变得不可能。这有时被称为“维度灾难”。另一个有趣的趋势是，随着 d 的增加，单位球体的体积变得极其微小，这是由于超球体无法到达的超立方体角落区域随着维度的增加而急剧增长。

```python
# 代码块 8.2

# 估计超球体的体积。

import numpy as np
import matplotlib.pyplot as plt

N_trials = 10
N_total = 50000

volumes = np.zeros((N_trials,len(dim_range)))
for d in dim_range:
    for i in range(N_trials): # 多次试验
        coord = np.random.random(size=(N_total,d))
        coord = coord*2 - 1 # 数字介于 -1 和 1 之间。
        dist = np.sqrt(np.sum(coord**2,axis=1))
        ratio = np.sum(dist<1) / N_total
        volumes[i,d-1] = ratio*(2**d)

plt.boxplot(volumes)
plt.xlabel('维度')
```

## 8.6 理想气体的熵

在第6章中，我们建立了一种计算盒子中粒子所有可能状态数目的策略。在本章中，我们将扩展这一策略，推导出理想气体熵的表达式：即体积为 $V$ 的盒子中的 $N$ 个气体粒子。我们需要 $3N$ 个量子数，因为每个粒子在每个维度上都需要一个量子数。例如，粒子1获得三个量子数 $(n_{1x}, n_{1y}, n_{1z})$，粒子2获得 $(n_{2x}, n_{2y}, n_{2z})$，依此类推，直到最后一个粒子获得 $(n_{Nx}, n_{Ny}, n_{Nz})$。每个量子数都是一个正整数。所有量子数的集合决定了能量 $U$，其表达式为 $U = \frac{h^2}{8mV^{2/3}}n^2$，其中 $n^2 = \sum_{i=1}^N (n_{ix}^2 + n_{iy}^2 + n_{iz}^2)$。

与之前单个粒子的三维球体情况不同，我们现在必须处理一个 $3N$ 维的球体，这在纸面上既无法想象也无法绘制。尽管如此，可用状态的总数可以近似为 $3N$ 维空间中半径为 $n$ 的球体体积的一部分。回想一下，当我们处理单个粒子时，我们取了三维球体的八分之一，因为量子数是正的。同样地，对于 $3N$ 维，我们将球体体积 $V_{3N}(n)$ 乘以 $(\frac{1}{2})^{3N}$。利用上一节讨论的高维球体体积公式，$n$ 以内的可用状态总数 $\Omega(n)$ 变为：

$$\Omega(n) = \left(\frac{1}{2}\right)^{3N} V_{3N}(n) = \left(\frac{1}{2}\right)^{3N} \frac{\pi^{3N/2}n^{3N}}{\left(\frac{3N}{2}\right)!}.$$

然后，介于 $n$ 和 $n + dn$ 之间的微观状态数，对应于嵌入在厚度为 $dn$ 的球壳内（而非整个球体体积内）的格点数，为：

$$\omega(n)dn = \Omega(n + dn) - \Omega(n).$$

转换为变量 $U$ 而不是 $n$，我们有：

$$\omega(U) = \frac{d\Omega(n)}{dn} \frac{dn}{dU}$$
$$= \left(\frac{1}{N!}\right)\left(\frac{1}{2}\right)^{3N+1} \frac{3N\pi^{3N/2}}{\left(\frac{3N}{2}\right)!} \left(\frac{8mV^{2/3}}{h^2}\right)^{3N/2} U^{3N/2-1}.$$

注意，我们处理的是不可区分的粒子，因此引入了额外的因子 $1/N!$ 以避免重复计数。

我们现在可以对 ω(U) 取自然对数来求理想气体的熵。经过相当冗长的代数运算和基于大 $N$ 的近似，理想气体的熵 $S$ 为：

$$S = k_B \ln \omega = k_B N \left\{ \frac{3}{2} \ln \left( \frac{4\pi m V^{2/3} U}{3N^{5/3} h^2} \right) + \frac{5}{2} \right\}.$$

这个结果被称为萨克尔-特特罗德方程。如果我们计算熵随能量的变化率 $(\frac{\partial S}{\partial U})_V$，我们得到 $\frac{3}{2} \frac{k_B N}{U}$，这也等于 $\frac{1}{T}$。由此可得 $U = \frac{3}{2} N k_B T$，这是我们已经遇到过几次的理想气体的一个重要结果。

## 8.7 再论理想气体的熵

让我们用另一种方法再次求理想气体的熵。第5章的主要思想之一是：

$$\omega(n_0, n_1, \cdots) = \prod_{i=0,1,\dots} \frac{g_i^{n_i}}{n_i!},$$

其中因子 $N!$ 被省略了，这是基于不可区分性的假设。现在我们应用熵的定义并使用斯特林近似。

$$S = k_B \ln \omega$$
$$= k_B \sum_i (n_i \ln g_i - \ln n_i!)$$
$$= k_B \left( \sum_i n_i \ln g_i - \sum_i n_i \ln n_i + \sum_i n_i \right).$$

让我们通过应用玻尔兹曼分布结果 $\frac{n_i}{N} = \frac{g_i e^{-\epsilon_i/k_B T}}{Z}$ 来处理上述表达式中的第二项。

$$\sum_i n_i \ln n_i = \sum_i n_i \ln \left( N \frac{g_i e^{-\epsilon_i/k_B T}}{Z} \right)$$
$$= \sum_i n_i \left( \ln N + \ln g_i + \ln e^{-\epsilon_i/k_B T} - \ln Z \right)$$
$$= \sum_i n_i \left( \ln N + \ln g_i - \left( \frac{\epsilon_i}{k_B T} \right) - \ln Z \right)$$
$$= N \ln N + \sum_i n_i \ln g_i - \frac{U}{k_B T} - N \ln Z,$$

其中我们在最后一步使用了 $\sum_i n_i = N$ 和 $\sum_i n_i \epsilon_i = U$。

当我们将最后的表达式代回熵的第二项时，我们得到以下结果：

$$S = k_B \left( \sum_i n_i \ln g_i - \left( N \ln N + \sum_i n_i \ln g_i - \frac{U}{k_B T} - N \ln Z \right) + N \right)$$
$$= k_B N \left( \ln \frac{Z}{N} + \frac{U}{N k_B T} + 1 \right).$$

到目前为止，这个 $S$ 的表达式相当通用，适用于任何处于平衡态的热力学系统。具体到理想气体，我们知道 $U = \frac{3}{2} N k_B T$，并且在第6章中已经找到了理想气体配分函数的表达式：

$$Z = \left( \frac{4 \pi m V^{2/3} U}{3 N h^2} \right)^{3/2}.$$

因此，我们最终的理想气体熵的表达式为：

$$S = k_B N \left\{ \frac{3}{2} \ln \left( \frac{4 \pi m V^{2/3} U}{3 N^{5/3} h^2} \right) + \frac{5}{2} \right\}.$$

这与通过超球体体积计算微观状态数得到的熵表达式完全相同。

利用这个 $S$ 的表达式，让我们绘制单原子氩气（一种被限制在刚性盒子中的理想气体）的熵。在下面的代码块中，我们使用了基本常数的精确值来计算氩气（Ar）的熵，同时改变温度。

```python
# Code Block 8.3

# Entropy of argon gas as a function of temperature.

import numpy as np
import matplotlib.pyplot as plt

m = 6.6*10**-26 # mass of Ar atom in [kg]
h = 6.63*10**-34 # Planck constant in [J sec]
pi = 3.14
N = 6.0*10**23 # Number of Ar particles (= Avogadro's number)
V = 10**-3 # Volume of container in [m^3]
dt = 0.0001 # Temperature step
T = np.arange(dt,300,dt) # Temperature in [K]
k = 1.38*10**-23 # Boltzmann constant in [J/K]
U =(3/2)*N*k*T # Energy in [J]

# Entropy in a unit of [J/K]
S = (3/2)*np.log((4*pi*m*(V**(2/3))*U)/(3*(N**(5/3))*(h**2)))+(5/2)
S = k*N*S
plt.plot(T,S,color='k')
plt.xlabel('T (K)')
plt.ylabel('S (J/K)')
plt.savefig('fig_ch8_entropy_Ar.eps')
plt.show()
```

图 8.2

在上面的 $S$-对-$T$ 图中，我们可以看到当 $T$ 趋近于零时，熵发散到 $-\infty$，这似乎与上面 $S$ 的表达式一致，其中 $S \propto \ln U \propto \ln T$。然而，这与热力学第三定律相矛盾，该定律指出在绝对零度时熵必须趋近于一个常数值。

这种矛盾的出现是因为我们对理想气体的处理依赖于连续近似。气体粒子的每个离散状态被概念化为量子数相空间中的一个整数格点。然而，这些量子态的总数被近似为相空间中球体的连续体积。当 $T$ 趋近于零时，气体粒子占据最低能量状态。理想气体可用的状态数随着 $T$ 的降低而减少，但这个数不会变为零。想象一个球体及其包含的整数格点。随着球体体积的减小，所包含的格点数减少。然而，即使在体积为零的极限情况下，所包含的格点数仍然为一，因为一个无穷小的球体仍然会包含原点处的一个点。因此，在这个极端极限下，连续的体积值无法很好地近似离散的格点数。

## 8.8 热力学系统其他度量的动机

到目前为止，在本书中，我们广泛使用了内能 $U$ 作为热力学系统的一个基本度量。然而，在不同的条件下，其他相关度量变得更加有用。

作为一个动机，让我们考虑一个简单的例子：评估一家销售单一产品的假设公司的价值。公司的收入计算为 $N_p V_p$，其中 $N_p$ 是销售的产品数量，$V_p$ 是产品的价格。作为一个非常粗略的模型，公司的总价值可能由 $U_{\text{company}} = N_p V_p + U_o$ 给出，其中 $U_o$ 考虑了其他量，如运营费用和房地产价值。公司的首席执行官可能对公司价值的变化 $\Delta U_{\text{company}}$ 感兴趣。如果公司销售更多的产品，公司的增长可以通过 $(\Delta N_p)V_p$ 来计算。另一方面，如果以更高的单价销售相同数量的产品，感兴趣的量是 $N_p(\Delta V_p)$。

我们可以通过加入项 $N_e V_e$ 来使这个例子更有趣，其中 $N_e$ 是员工数量，$V_e$ 是每位员工的工资。那么，$H_{\text{company}} = U_{\text{company}} - N_e V_e$，其中 $H_{\text{company}}$ 是描述公司价值的另一个函数，如果员工数量或其工资率发生变化，它将比 $U_{\text{company}}$ 更有用。即使在这个简单的例子中，变量之间也可能存在有趣的相互作用。例如，$N_p$ 和 $V_p$ 可能呈反比关系，因为如果产品太贵，客户可能会购买更少的产品；而 $V_p$ 和 $V_e$ 可能呈正相关，因为高价值产品可能需要高薪员工来制造。

其他因素呢？我们能否开发一个单一的“主”函数，包含所有可能的因素，并在任何情况下都考虑公司的原始价值？理论上也许可以，但实际上不行。对CEO来说，有趣的是少数动态因素，而不是其他不随时间变化的静态因素。因此，CEO和她的团队将使用不同的变量和各种指标，这些指标在不同条件下可能有用。

同样，存在不同的经济指标，例如国内生产总值（GDP）或国民生产总值（GNP）。一位经济学家可能使用GDP，即一个国家境内生产的最终商品和服务的价值，来衡量一个国家的经济价值。另一位经济学家可能使用GNP，即一个国家公民拥有的所有最终商品和服务的价值，无论这些商品是否在该国生产。在美国，像标准普尔500指数、道琼斯工业平均指数和纳斯达克综合指数这样的金融指数，提供了跟踪和衡量股市或经济部门表现的不同方式。选择哪些股票被纳入（以及哪些被排除）是这些指数的一个基本考量。同样，在热物理学中，我们使用各种指标，或具有适当变量的热力学势，来分析不同的热系统或过程，正如我们将在下文中看到的。

在我们之前关于 $U_{\text{company}}$ 的例子中，我们讨论了一对变量 $(N_p, V_p)$，它们密切相关。另一对变量 $(N_e, V_e)$ 也密切相关，并且总是相伴出现。为了描述一个热系统，我们也将处理成对的状态变量，每一对被称为共轭变量。压强 $P$ 和体积 $V$ 构成一对共轭变量。熵 $S$ 和温度 $T$ 构成另一对共轭变量。另一个热力学状态变量是 $N$，它表示粒子总数。到目前为止，它一直是固定的，因为我们只考虑了粒子数始终恒定的封闭热系统。然而，在粒子可以进入或离开系统的开放热系统中，$N$ 变成了一个可变量。与 $N$ 配对的共轭变量称为化学势 $\mu$，它表示向热系统中添加一个粒子时伴随的能量变化。

正如温度差决定了热量从高温流向低温的方向，化学势决定了粒子从高化学势区域流向低化学势区域的方向。化学反应或相变的驱动力最自然地用化学势来描述，因为在这些过程中，属于特定化学物种或相的原子或分子数量会发生变化。

另一个需要化学势概念的有趣例子是费米能的情况。在固体中，电子占据的能级类似于[第6章](Chapter 6)中讨论的盒中粒子。根据泡利不相容原理，每个能态只能容纳一对自旋相反的电子：向上和向下。这些电子对将从最低能级开始填充可用的能态。这种情况可以想象成一栋高层建筑，每层只能容纳两个人，并且在允许人们搬到楼上之前，所有较低楼层必须被占满。由于固体中的电子数量是有限的，最终会有一个顶层能级，其下的所有能级都被填满，这被称为费米能级。相关的最大电子能量称为费米能，它决定了固体中的电子分布并表征其电子结构。如果我们想向固体中添加一个额外的电子，唯一的方法是将其放置在费米能级正上方的能级上，因为费米能级下方将没有任何可用位置。因此，新电子的化学势必须刚好高于费米能。随着我们添加更多电子，固体中的化学势将相应增加。

## 8.9 四种热力学势：$U, H, F, G$

有四种热力学势：内能 $U$、焓 $H$、亥姆霍兹自由能 $F$ 和吉布斯自由能 $G$。这些是描述热系统在任何给定时刻的不同指标。让我们从现在熟悉的内能开始。

根据热力学第一定律，内能 $U$ 的定义以微分形式给出为

$$dU = TdS - PdV + \mu dN.$$

这是我们之前见过的表达式，加上一个包含化学势和粒子数的新项，暗示内能变化所涉及的相关变量是熵、体积和粒子数。这些被称为自然变量，使内能成为 $S$、$V$ 和 $N$ 的函数。$U(S, V, N)$ 的全微分是

$$dU = \left(\frac{\partial U}{\partial S}\right)_{V,N} dS + \left(\frac{\partial U}{\partial V}\right)_{S,N} dV + \left(\frac{\partial U}{\partial N}\right)_{S,V} dN,$$

其中右括号旁边的下标符号表示在偏导数中保持不变的状态变量。

比较这两个表达式，我们可以做出以下等同，这些并不新鲜。

$$T = \left(\frac{\partial U}{\partial S}\right)_{V,N} \quad (\text{温度的定义})$$
$$P = -\left(\frac{\partial U}{\partial V}\right)_{S,N} \quad (\text{与机械功相关的表达式})$$
$$\mu = \left(\frac{\partial U}{\partial N}\right)_{S,V} \quad (\text{化学势的定义})$$

焓 $H$ 定义为 $U + PV$，其微分为：

$$dH = dU + (PdV + VdP)$$
$$= (TdS - PdV + \mu dN) + (PdV + VdP)$$
$$= TdS + VdP + \mu dN$$

其中 $dU$ 被上面的微分表达式替换。这告诉我们，对于焓，$S$、$P$ 和 $N$ 是自然变量。这种交换共轭对中自然变量角色的数学技巧称为勒让德变换。现在让我们对 $H(S, P, N)$ 关于这些自然变量求全微分，并发现几个热变量如何与 $H$ 的偏导数相关：

$$dH = \left(\frac{\partial H}{\partial S}\right)_{P,N} dS + \left(\frac{\partial H}{\partial P}\right)_{S,N} dP + \left(\frac{\partial H}{\partial N}\right)_{S,P} dN.$$

$$T = \left(\frac{\partial H}{\partial S}\right)_{P,N}$$

$$V = \left(\frac{\partial H}{\partial P}\right)_{S,N}$$

$$\mu = \left(\frac{\partial H}{\partial N}\right)_{S,P}$$

类似地，让我们继续讨论亥姆霍兹自由能 $F$，它定义为 $F = U - TS$。

$$dF = dU - (TdS + SdT)$$
$$= (TdS - PdV + \mu dN) - (TdS + SdT)$$
$$= -SdT - PdV + \mu dN.$$

对于 $F$，自然变量是 $T$、$V$ 和 $N$。因此，

$$dF = \left(\frac{\partial F}{\partial T}\right)_{V,N} dT + \left(\frac{\partial F}{\partial V}\right)_{T,N} dV + \left(\frac{\partial F}{\partial N}\right)_{T,V} dN.$$

$$S = -\left(\frac{\partial F}{\partial T}\right)_{V,N}$$

$$P = -\left(\frac{\partial F}{\partial V}\right)_{T,N}$$

$$\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V}$$

## 8.10 热力学关系

让我们再进一步，处理上述表达式的二阶偏导数。我们可以得到一些其他有用的等式，称为麦克斯韦关系，其推导基于这样一个事实：混合二阶偏导数——即对一个函数关于两个独立变量依次求导——其结果与求导顺序无关。例如，考虑内能的二阶偏导数，先对熵求导，再对体积求导：

$$\left(\frac{\partial}{\partial V}\left(\frac{\partial U}{\partial S}\right)_{V,N}\right)_{S,N} = \left(\frac{\partial T}{\partial V}\right)_{S,N}$$

其中我们使用了 $\left(\frac{\partial U}{\partial S}\right)_{V,N} = T$。

现在让我们反转求导顺序，得到：

$$\left(\frac{\partial}{\partial S}\left(\frac{\partial U}{\partial V}\right)_{S,N}\right)_{V,N} = -\left(\frac{\partial P}{\partial S}\right)_{V,N}$$

其中我们使用了 $\left(\frac{\partial U}{\partial V}\right)_{S,N} = -P$。

由于这两个二阶导数应该相等，我们有：

$$\left(\frac{\partial T}{\partial V}\right)_{S,N} = -\left(\frac{\partial P}{\partial S}\right)_{V,N}.$$

类似地，我们可以计算 $H$、$F$ 和 $G$ 的混合二阶导数，得到以下关系：

$$\left(\frac{\partial T}{\partial P}\right)_{S,N} = \left(\frac{\partial V}{\partial S}\right)_{P,N}$$
$$\left(\frac{\partial S}{\partial V}\right)_{T,N} = \left(\frac{\partial P}{\partial T}\right)_{V,N}$$
$$-\left(\frac{\partial S}{\partial P}\right)_{T,N} = \left(\frac{\partial V}{\partial T}\right)_{P,N}$$

让我们通过分别计算理想气体的 $\left(\frac{\partial S}{\partial V}\right)_{T,N}$ 和 $\left(\frac{\partial P}{\partial T}\right)_{V,N}$ 来验证麦克斯韦关系。

```
# Code Block 8.5

import sympy as sym
k, T, N, V, h, m, pi = sym.symbols('k_{B} T N V h m \pi')

# U, S, and P for ideal gas.
U = (3/2)*N*k*T
S = (3/2)*sym.ln((4*pi*m*(V**(2/3))*U)/(3*(N**(5/3))*(h**2)))+(5/2)
S = k*N*S
P = N*k*T/V

print('dS/dV for fixed T and N')
dS_over_dV = sym.diff(S,V)
display(sym.nsimplify(dS_over_dV))

print('dP/dT for fixed V and N')
dP_over_dT = sym.diff(P,T)
display(sym.nsimplify(dP_over_dT))

print('Note that these two expressions are equal.')
```

固定 T 和 N 时的 dS/dV

$$\frac{Nk_B}{V}$$

固定 V 和 N 时的 dP/dT

$$\frac{Nk_B}{V}$$

注意这两个表达式是相等的。

我们已经证明了 $\left(\frac{\partial S}{\partial V}\right)_{T,N}$ 与 $\left(\frac{\partial P}{\partial T}\right)_{V,N}$ 相等，作为麦克斯韦关系之一的例证。这些关系意味着，如果知道一对变量的变化率，也可以找到另一对变量的变化率。例如，在恒定温度和粒子数下，熵随体积的变化率可以通过固定体积和气体粒子数下压强随温度的变化率来确定。后者可以通过气压计和温度计进行实验测量，而涉及熵的前者可能无法直接测量。

有趣的是，许多热力学关系和定义都是用两个变量之间的变化率或偏导数来表达的。我们通常将函数定义为输入值 $x$ 与相应的逐点输出 $f(x)$ 之间的映射。我们对微积分的研究展示了处理函数的另一种方式。如果我们知道所有点的导数 $\frac{df(x)}{dx}$ 以及某个参考点 $x_o$ 处的单个值 $f(x_o)$，我们可以通过积分确定函数的逐点值：$f(x) = \int_{x_o}^x \left(\frac{df(s)}{ds}\right) ds + f(x_o)$。也就是说，如果我们知道 $f(x)$，当然可以计算 $\frac{df}{dx}$，但有趣的是，如果我们知道 $\frac{df}{dx}$ 和 $f(x_o)$，我们也可以确定 $f(x)$。

导数或变化率可能比函数值更有趣、更有用。例如，当我们徒步旅行时，我们倾向于注意并觉得有用的是当地地形的陡峭或平缓程度，而不是相对于海平面的确切高度。在运动学中，运动物体的瞬时速度 $v(t)$（位置的时间变化率）比其确切位置 $x(t)$ 提供了更有趣的信息，例如其动能或动量。同时，知道 $v(t)$ 允许我们通过 $x(t) = \int_0^t v(s)ds + x(0)$ 来计算 $x(t)$。变化量也可能比原始值更容易、更直接地测量，因为前者不需要设定参考值。例如，在经典力学中，处理下落物体重力势能的变化 $mg\Delta x$ 很方便，但如果你想处理特定高度处重力势能的确切值，则需要引入关于参考点（$x = 0$）的额外定义。因此，热力学势（如重力势或电势）的效用在于它在不同状态之间的热力学过程中的变化，而不是它在特定状态下的逐点值。

## III

---

## 示例

## Taylor & Francis

Taylor & Francis 出版集团

http://taylorandfrancis.com

## 第九章

## 二能级系统

想象一个只有两层公寓的小镇。住在上层单元比住在下层单元更贵。我们可以调查居民，了解他们的居住情况。发现上层单元入住率较低并不奇怪，因为它们更贵。上下层单元之间的价格差异越大，入住率的差异就越显著。然而，价格差异的重要性取决于居民的平均财富水平。

从数学上讲，我们将两个状态之间的能量差表示为 $\Delta\epsilon = \epsilon_2 - \epsilon_1$，这对应于上下层单元之间的价格差。温度乘以玻尔兹曼常数，$k_B T$，可以类比为居民的平均财富。这两个能级的占据数由玻尔兹曼分布决定，其占据数之比为

$$\frac{N_2}{N_1} = \frac{e^{-\epsilon_2/k_B T}}{e^{-\epsilon_1/k_B T}} = e^{-\frac{\Delta\epsilon}{k_B T}}.$$

当 $\Delta\epsilon = 0$ 时，两个状态没有区别，因此 $N_1 = N_2$。对于 $\Delta\epsilon > 0$，$\frac{N_2}{N_1} < 1$，即 $N_2$ 小于 $N_1$。$N_2$ 和 $N_1$ 之间的差异也受 $k_B T$ 值的影响。它可以被解释为一个代表性的能量尺度，或者温度为 $T$ 的热系统的平均热能。如果能量差 $\Delta\epsilon$ 显著小于 $k_B T$（即上层单元没那么贵），$N_2$ 会略小于 $N_1$。另一方面，如果 $\Delta\epsilon$ 明显大于 $k_B T$，$N_1$ 将显著大于 $N_2$。下面的代码块通过绘制两个不同 $T$ 值（低温和高温）下 $\frac{N_2}{N_1}$ 与 $\frac{\Delta\epsilon}{k_B T}$ 的关系图来说明这一趋势。注意 $\frac{N_2}{N_1}$ 始终小于 1。

```python
# 代码块 9.1
# 比较两个状态之间的占据数。

import matplotlib.pyplot as plt
import numpy as np

kT_hi = 100
kT_lo = 1
e = np.arange(0,5,0.1)
plt.plot(e,np.exp(-e/kT_hi),color='k',linestyle='solid')
plt.plot(e,np.exp(-e/kT_lo),color='k',linestyle='dotted')
plt.legend(['High T','Low T'],framealpha=1)
plt.ylabel('$N_2 / N_1$')
plt.xlabel('$\Delta \epsilon / k_B T$')
plt.ylim((0,1.1))
plt.yticks(ticks=(0,0.5,1))
plt.savefig('fig_ch9_ratio_vs_epsilon.eps')
plt.show()
```

图 9.1

让我们创建一个函数来可视化二能级系统中的粒子分布或占据情况。这个新函数 `sketch_distrib_2states()` 建立在第五章的 `sketch_occupancy()` 函数基础上。除了熟悉的代表能级和粒子的方框和点之外，还将叠加一个额外的条形图和代表玻尔兹曼分布的指数曲线。由于我们主要关注两个状态之间的能量差，我们将假设较低状态的能量为零，较高状态的能量为 $\Delta\epsilon$。这样，我们可以轻松地将二能级系统的配分函数定义为 $Z = e^{-0/k_BT} + e^{-\Delta\epsilon/k_BT} = 1 + e^{-\Delta\epsilon/k_BT}$。由此，每个能级上的粒子概率或比例将是 $\frac{N_1}{N_1+N_2} = \frac{e^{-0/k_BT}}{Z} = \frac{1}{Z}$ 和 $\frac{N_2}{N_1+N_2} = \frac{e^{-\Delta\epsilon/k_BT}}{Z}$，正如我们在第六章所讨论的。

这种双重表示使我们能够以多种方式可视化热系统的当前状态。粒子分布可以从每个方框中点的密度直观地推断出来，左侧标注了总粒子的比例值。右侧条形图中条形的高度也显示了占据比例。条形的灰色阴影对应于方框的阴影，其中较低能级用较深的阴影编码。因此，较深条形的高度由 $\frac{N_1}{N_1+N_2}$ 给出，较浅条形的高度为 $\frac{N_2}{N_1+N_2}$。

```python
# 代码块 9.2

import matplotlib.pyplot as plt
import numpy as np

def sketch_distrib_2states (n,de=1,kT=None,xmax=1.1,figsize=(4,5)):

    # 绘制占据数示意图。
    gridspec = {'width_ratios':[1,2*xmax]}
    fig, (ax1,ax2) = plt.subplots(1,2,figsize=figsize,
                                  gridspec_kw=gridspec)

    # 以下示意图的基本逻辑与前面章节的
    # sketch_occupancy() 相同，
    # 但它还包含一个额外的条形图。

    # 定义方框的大小
    marg = 0.05 # 边距大小
    h = 1.0-2*marg
    w = 1.0-2*marg
    xbox = np.array([marg,marg+w,marg+w,marg])
    ybox = np.array([marg,marg,marg+h,marg+h])
    colors = ['#999999','#DDDDDD'] # 较深、较浅的灰色

    n = np.array(n)

    for i in range(2):
        ax1.fill(xbox,ybox+i,color=colors[i])
        x = (np.random.uniform(size=n[i])-0.5)*w*0.9+0.5
        y = (np.random.uniform(size=n[i])-0.5)*h*0.9+0.5+i
        ax1.scatter(x,y,marker='.',color='k',s=50,zorder=2.5)
        # 在每个方框左侧显示比例。
        ax1.text(-0.35,i+0.2,'%3.2f'%(n[i]/np.sum(n)))
    ax1.set_ylim(0,2)
    ax1.set_yticks([])
    ax1.set_xticks([])
    ax1.set_aspect('equal')
    ax1.axis('off')

    # 如果未将 kT 指定为可选输入参数，
    # 则根据 n[0] 和 n[1] 计算平衡时的 kT。
    if kT==None:
        kT = -de/np.log(n[1]/n[0])

    f = n/np.sum(n) # 占据比例。
    e = np.array([0,de])
    for i in range(2):
        ax2.bar(e[i],f[i],width=0.1,color=colors[i])

    Z = 1 + np.exp(-de/kT) # 配分函数

    de_range = np.arange(0,xmax,0.01) # 能量差
    boltzmann_dist = np.exp(-de_range/kT)/Z
    ax2.plot(de_range,boltzmann_dist,color='black')
    ax2.set_xlabel('$\epsilon$')
    ax2.set_xticks(np.arange(0,xmax+0.1,0.5))
    ax2.set_xlim((-0.1,xmax+0.1))
    ax2.set_ylim((0,1))
    ax2.set_yticks((0,0.5,1))
    ax2.set_ylabel('Fraction')
    ax2.set_aspect('equal')
    plt.tight_layout()
    return kT

n = [40,10]
de = 0.5
sketch_distrib_2states(n,de=de,figsize=(4,5))
plt.savefig('fig_ch9_sketch_distrib_2states_demo.eps',
            bbox_inches='tight')
plt.show()
```

图 9.2

条形图携带了额外信息。两个条形之间的水平距离对应于能级差。在上面的例子中，$\Delta\epsilon$ 等于 0.5 (de = 0.5)。

指数曲线说明了预期的归一化玻尔兹曼分布曲线 $\frac{e^{-\Delta\epsilon/k_BT}}{Z}$ 应该是什么样子。因此，在热平衡时，两个条形的顶部应该与曲线相切，如图 9.2 所示。因为 $\frac{N_2}{N_1} = e^{-\Delta\epsilon/k_BT}$，对于给定的 $N_1$ 和 $N_2$ 值，热平衡时的 $k_BT$ 值可以通过 $-\Delta\epsilon / \ln(\frac{N_2}{N_1})$ 获得，这个计算在上面的代码块中体现为 kT = -de/np.log(n[1]/n[0])。

使用这个便捷的可视化函数，让我们创建一系列图表，说明二能级热系统在一系列 $\Delta\epsilon/k_BT$ 值下的行为。为简单起见，我们将固定 $k_BT$ 为常数值（代码中 kT = 1）。随着能量间隙 $\Delta\epsilon$ 的增加，我们可以探索相对占据数如何变化。正如预期的那样，对于给定的平均热能 $k_BT$，更高的能量间隙意味着粒子分布将更严重地偏向较低能级。打个比方，当上下层公寓之间的价格差增加时，更多的人会选择更便宜的下层单元。图 9.3 中的以下图表通过显示随着 $\Delta\epsilon$ 增加或条形之间距离增加，较低能级中点的密度更高和粒子比例更高来展示这一趋势。

粒子分布，即 $N_1$ 和 $N_2$ 的确切值，按如下方式计算。如前所述，令 $r = \frac{N_2}{N_1} = e^{-\Delta\epsilon/k_BT}$。则 $N_2 = N_1r$。将其与 $N_2 = N - N_1$ 结合，可得 $N_1 = N/(1 + r)$ 和 $N_2 = Nr/(1 + r)$。

```python
# Code Block 9.3
# Sketch a series of distribution plots for a range of energy gaps.

N_total = 50
kT = 1
de_range = np.array([0.1,0.5,1,2])
for i, de in enumerate(de_range):
    r = np.exp(-de/kT)
    N1 = np.round(N_total/(1+r))
    N2 = np.round(N_total-N1)
    n = np.array([N1,N2],dtype='int')
    sketch_distrib_2states (n,de=de,kT=kT,xmax=2,figsize=(6,8))
    str = '$\Delta \epsilon/kT$ = %2.1f, $\Delta \epsilon$ = %2.1f'
    plt.title(str%(de/kT,de))
    plt.savefig('fig_ch9_occupancy_fixed_T_%d.eps'%i,
                bbox_inches='tight')
    plt.show()
```

在下一组可视化中，让我们在保持 $\Delta \epsilon$ 固定（代码中 de = 0.5）的同时改变 $k_B T$。随着平均热能 $k_B T$ 的增加，能级差在决定相对占据数方面变得不那么重要。因此，在较高的 $k_B T$ 值下，两个能级的占据数变得更加可比，导致两个能级上的粒子数几乎相等。

```python
# Code Block 9.4

# Sketch a series of distribution plots for different thermal energy.

N_total = 50
de = 0.5
kT_range = np.array([0.25,0.5,1,5])
for i, kT in enumerate(kT_range):
    r = np.exp(-de/kT)
    N1 = np.round(N_total/(1+r))
    N2 = np.round(N_total-N1)
    n = np.array([N1,N2],dtype='int')
    sketch_distrib_2states (n,de=de,kT=kT,xmax=2,figsize=(6,8))
    str = '$\Delta \epsilon/kT$ = %2.1f, kT = %3.2f'
    plt.title(str%(de/kT,kT))
    plt.savefig('fig_ch9_occupancy_fixed_de_%d.eps'%i,
                bbox_inches='tight')
    plt.show()
```

图 9.4

## 9.1 动态情况

我们迄今为止的分析处理的是热平衡时能级的占据情况，这由 $\Delta\epsilon$ 和 $k_BT$ 的比值决定。当系统不完全处于热平衡时会发生什么？这个问题的答案是，系统将向玻尔兹曼分布所描述的状态移动，因为该状态具有最多的微观状态数或最高的熵，因此是最可能的状态。

下一个代码块演示了一个具有固定能量差 $\Delta\epsilon$（代码中 de = 0.5）和恒定 $k_BT$ 的二能级系统。它最初处于非平衡态，低能级上的粒子数远多于玻尔兹曼分布所预期的。这种与玻尔兹曼分布的偏差表现为柱状图的顶部与指数曲线不重合。然而，这个处于非平衡态的系统会向玻尔兹曼分布的稳态移动，因为一些粒子从低能级迁移到了高能级。促进这些粒子跃迁所需的额外能量将来自环境。粒子将通过释放或吸收能量在能级之间随机来回移动。随着时间的推移，每个能级上的粒子数将与玻尔兹曼分布预期的值相匹配，并达到稳态。

```python
# Code Block 9.5
# Sketch of transition toward equilibrium state.

N_total = 50
de = 0.5
kT = 1
r_range = np.array([0.1,0.2,0.4,0.6])
for i, r in enumerate(r_range):
    N1 = np.round(N_total/(1+r))
    N2 = np.round(N_total-N1)
    n = np.array([N1,N2],dtype='int')
    sketch_distrib_2states (n,de=de,kT=kT,figsize=(4,5))
    plt.savefig('fig_ch9_occupancy_dynamic_%d.eps'%i,
                bbox_inches='tight')
    plt.show()
```

图 9.5

## 9.2 平衡势

让我们考虑一个更具动态性的情况。上述情况假设粒子在能级之间的移动不会影响能级差 Δε，系统只是向静态的玻尔兹曼分布移动。然而，如果粒子的移动也改变了能级差，会发生什么呢？

作为一个启发性的类比，我们可以再次考虑一栋两层楼的建筑，其中上层单元比下层单元更贵，但价格差不再是固定的。随着更多人搬入上层单元，由于供需效应，价格差可能会增加。假设最初大多数人住在下层单元。随着一些人开始搬入上层单元，上层单元的供应减少，因此可以想象它们的价格可能会上涨，而下层单元的价格会下降。结果，搬到上层单元在经济上变得更加困难。在这种情况下，是否存在一个均衡的市场价格？

值得注意的是，这里有一些潜在的假设。例如，支付上层公寓的额外财富从何而来？我们可以假设，向上搬迁会导致下层单元价格集体下跌。或者，我们可以假设这个城镇不是一个完全封闭的系统，由于外部资金的流入和流出，城镇的总财富可能会有一些波动。

这个类比暗示了人口分布和两个能级之间的差距可能密切相关。类似的情况可以通过半透性隔板或膜来创造，这种膜可以选择性地通过特定类型的离子，例如 Na⁺。假设我们在一个水箱中注满水，在中间放置这个特殊的隔板，并在水箱的一侧溶解盐 NaCl。NaCl 会分解成 Na⁺ 和 Cl⁻ 离子。由于隔板只对 Na⁺ 离子有渗透性，它们会穿过膜，主要朝着平衡水箱两侧 Na⁺ 浓度的方向移动。然而，由于 Cl⁻ 不能穿过隔板，Na⁺ 离子的移动将导致隔板两侧净电荷的分化。在最初添加 NaCl 的一侧，由于 Cl⁻ 离子将多于 Na⁺ 离子，净负电荷会增加。另一侧由于 Na⁺ 离子的流入和净积累（因为 Cl⁻ 离子不能穿过隔板），净正电荷会增加。

根据库仑著名的电磁学定律，同种电荷（例如两个正电荷）相互排斥，异种电荷（例如一个正电荷和一个负电荷）相互吸引。因此，一侧 Na⁺ 离子的净增加不会无限期地持续下去。在某个点，Na⁺ 离子之间的排斥电力将与从高浓度一侧扩散过来的 Na⁺ 离子的扩散运动相平衡。换句话说，两侧之间的电压差最终会变得太高，以至于 Na⁺ 离子无法克服浓度差而跨越。

电压差是单位电荷的电势能量。就像一定高度的物体具有重力势能一样，电场中的电荷具有电势能。电场是由空间中的电荷分布产生的。就像在相同高度下，质量较大的物体比质量较小的物体具有更多的重力势能一样，在相同电压差下，电荷量较大的物体比电荷量较小的物体具有更高的电势能。

将一个正电荷带到一群其他正电荷附近需要做功（在物理学意义上，力作用在距离上），因为必须克服排斥力。因此，被带到其他正电荷区域的正电荷获得了电势能。换句话说，这个正电荷区域相对于单个电荷的原点具有正的电势。不幸的是，我们正在处理两个概念不同但听起来惊人相似的术语：势能与电势。电势与不同的位置相关联，而势能是物体在具有不同电势的位置之间移动时获得或失去的。电势差和电压差指的是同一个概念，其测量单位称为伏特，相当于焦耳每库仑，即能量单位除以电荷单位。

让我们根据水箱两侧的离子浓度（或离子数）来计算这个电压差。根据玻尔兹曼分布，离子数之比为：

$$\frac{N_2}{N_1} = e^{-\Delta\epsilon/k_B T}.$$

每个离子的能量差 $\Delta\epsilon$ 等于其电荷量与膜两侧电势差 $V$ 的乘积。因此，$\Delta\epsilon = -ZeV$，其中 $|Ze|$ 是每个离子以库仑为单位的电荷量。对于 $\text{Na}^+$，$Z = 1$。由此，上述表达式可简化为

$$\ln \frac{N_2}{N_1} = \frac{ZeV}{k_B T}$$

或

$$V = \frac{k_B T}{Ze} \ln \frac{N_2}{N_1}.$$

这被称为能斯特方程。它捕捉了这个特殊“容器”内两种竞争趋势之间的微妙平衡：(1) 离子从高浓度区域向低浓度区域扩散的、熵驱动的运动；(2) 正离子从高电势向低电势移动的、能量驱动的运动。

以下代码块用一个双态系统模拟了这种情况。我们将从大多数粒子处于较低能级、且能量差 $\Delta\epsilon$ 较小的状态开始。温度固定为一个常数（代码中 $kT = 1$）。让我们做一个简单的假设：能量间隙随着每个粒子从低能级向高能级迁移而线性增加，或者说 $\Delta\epsilon$ 与高能级上的粒子数成正比：

$$\Delta\epsilon = \frac{1}{C} N_2,$$

其中 $\frac{1}{C}$ 是比例常数（$C$ 在概念上类似于电容，等于 $Q/V$）。

在每个时间点，根据玻尔兹曼分布，会确定 $\Delta\epsilon/k_B T$ 的值，并有一个预期的占据数。我们可以再做一个简单的假设：粒子跨越能级移动的速率与每个能级上预期和实际离子数的差值成正比。当双态系统远离平衡态，或者预期与实际数量的差异很大时，移动会更多。当系统接近平衡时，移动会减少。在代码中，这个想法通过 `discrepancy = n1_actual - n1_expected` 和 `n[1] = int(n[1] + discrepancy*efficiency)` 来实现，其中变量 **efficiency** 决定了在给定差异下，离子跨越分隔膜移动的速度和效率。

```
# Code Block 9.6

# Sketch of transition toward an equilibrium state
# with varying energy gap.

kT = 1

C = 50 # capacitance or rate of change in energy gap per particle.
efficiency = 0.3 # efficiency of particle movement across membrane.

# initial condition.
n = np.array([95,5],dtype='int')

# Different initial conditions to try.
#n = np.array([50,50],dtype='int')

N_total = np.sum(n)
for i in range(8):
    de = n[1]/C # energy difference
    sketch_distrib_2states(n,de=de,kT=kT,figsize=(4,5))
    plt.savefig('fig_ch9_dynamic_2states_%d.eps'%i,
                bbox_inches='tight')
    plt.title('$\Delta \epsilon = %3.2f, kT = %2.1f$'%(de,kT))
    plt.show()

    # Update the occupancy.
    r = np.exp(-de/kT)
    n1_expected = np.sum(n)/(1+r)
    n1_actual = n[0]
    discrepancy = n1_actual - n1_expected
    n[1] = int(n[1] + discrepancy*efficiency)
    n[0] = N_total-n[1]
```

164 ■ 使用Python模拟的热物理教程 (TPTPS)

![](img/d6bd39320b0789a00d3e4ce0012d4483_178_0.png)

图 9.6

图 9.6 中的上述图表显示了双态系统如何随时间动态地趋向平衡态。请注意，目标平衡态（显示为指数曲线）也在变化，因为 $\Delta\epsilon$ 随着离子的每次移动而改变。存在两种竞争的驱动力：熵驱动（源于浓度梯度）和能量驱动（源于电压梯度），最终达到平衡态，使得实际相对占据数与预期值相匹配。此外，我们可以看到，对于给定的热系统配置，存在一个 $\Delta\epsilon$ 的平衡值（即，一套公寓单元达到了均衡的市场价格）。

## 9.3 动作电位

这种离子的选择性通过发生在细胞膜上，细胞膜包含称为离子通道的特化蛋白质。这些蛋白质允许特定的离子，如 $\text{Na}^+$ 或 $\text{K}^+$，流入或流出细胞体。令人印象深刻的是，大多数离子通道不仅仅是被动的孔道，它们会在特定条件下开启和关闭。一些离子通道，称为电压门控通道，当细胞膜两侧的电压差超过某个阈值时就会打开。其他离子通道则对膜上的机械压力、特定形状分子的结合或光子的吸收作出反应。就像有许多具有专门开锁机制的不同门一样，离子通道也有多种类型。

细胞膜上的另一种特化蛋白质称为离子泵。它利用能量（通常以ATP的形式）主动地逆浓度梯度运输离子。例如，钠钾泵利用一个ATP分子的能量，输出三个 $\text{Na}^+$ 离子并输入两个 $\text{K}^+$ 离子，每个泵送周期净输出一个正电荷。结果，细胞体外的 $\text{Na}^+$ 离子浓度较高，而细胞内的 $\text{K}^+$ 离子浓度较低，结合其他离子的影响，产生的电势差为70毫伏，其中细胞内电势低于细胞外。

每个细胞都投入能量来建立浓度梯度和电压差，这样当离子通道因特定刺激而打开时，由此产生的离子运动会导致膜两侧电势差的快速波动，这被称为动作电位，其传播可用作信号机制。这种情况可以比作一个滑雪者费力地将自己带到山顶，然后享受沿着斜坡快速滑下的过程。

![](img/d6bd39320b0789a00d3e4ce0012d4483_180_0.png)

图 9.7

## 9.4 二极管

类似的机制（涉及电荷的扩散和电势的建立）是许多电子设备工作的基础。半导体材料可以通过称为掺杂的制造工艺赋予不同的特性。在n型半导体中，许多自由电子充当电流的载流子。在p型半导体中，电子的缺失，也称为空穴，充当正电荷载流子。当p型和n型半导体相邻放置时，不同载流子的相对丰度将驱动它们跨越两种半导体之间的边界扩散。更多的电子将向p型半导体迁移，在那里它们将填补现有的空穴。相反的情况发生在n型半导体中，来自p型半导体的空穴将扩散到n型半导体中。

扩散的净结果是，在两种半导体边界附近，将缺乏载流子。这个特殊层被称为耗尽区。此外，在结边界附近，p型一侧由于迁移的电子而整体带负电。同样，n型一侧在边界附近会整体带正电。换句话说，在结处建立了一个平衡电势（所谓的内建电压，通常约为几百毫伏，取决于所使用的半导体材料）。可以施加一个正向或反向的外部电压来控制电流的流动。这种两种半导体材料的排列称为二极管或p-n结。更复杂的半导体排列是可能的，并且当然是现代电子技术进步的基础。

![](img/d6bd39320b0789a00d3e4ce0012d4483_182_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 第十章

## 比热

### 10.1 比热的定义

比热是将给定物质的温度升高所需热量的度量，其正式定义为：

$$C = \left(\frac{dQ}{dT}\right).$$

这是一个可以通过实验测量的量。例如，可以添加已知量的热量（通过燃烧规定量的燃料或提供已知量的电功率），并测量相关物质的温度变化。

比热可能因热量添加到物质的具体过程不同而有所差异。例如，可以在保持物质体积或压力恒定的情况下添加热量，正如我们在第4章讨论理想气体的热过程时那样。

比热可以通过我们之前引入的热力学势来更一般地描述添加的热能。对于定容比热 $C_V$，让我们考虑以下关系：

$$dU(V, T) = \left(\frac{\partial U}{\partial V}\right)_T dV + \left(\frac{\partial U}{\partial T}\right)_V dT.$$

由于在固定粒子数下 $dU = dQ - PdV$，这两个表达式导致

$$C_V = \left(\frac{dQ}{dT}\right)_V = \left(\frac{\partial U}{\partial T}\right)_V.$$

对于定压比热 $C_P$，让我们考虑焓 $H(P, T)$：

$$dH(P, T) = \left(\frac{\partial H}{\partial P}\right)_T dP + \left(\frac{\partial H}{\partial T}\right)_P dT.$$

由于 $H = U + PV$，焓的微分形式也可以写为 $dH = dU + PdV + VdP = dQ + VdP$，其中我们再次使用了 $dU = dQ - PdV$。通过比较 $H$ 的两种不同形式，我们得出结论

$$C_P = \left(\frac{dQ}{dT}\right)_P = \left(\frac{\partial H}{\partial T}\right)_P.$$

作为快速验证，我们可以将 $C_V$ 和 $C_P$ 的这些通用定义应用于理想气体情况。理想气体的内能为 $U = \frac{3}{2}Nk_BT$，其焓为 $H = U + PV = \frac{3}{2}Nk_BT + Nk_BT = \frac{5}{2}Nk_BT$。因此，理想气体的 $C_V = \frac{3}{2}Nk_B$ 和 $C_P = \frac{5}{2}Nk_B$，这与迈耶方程的结果一致。

本章将考虑不同的热力学系统并研究它们的比热。我们将从一个简单的二能级系统和一个简谐振子开始，并将我们的讨论扩展到固体的情况，将其建模为原子的集合。我们将使用第6章的以下结果：

$$U = Nk_BT^2\frac{\partial \ln Z}{\partial T},$$

该结果适用于任何热力学系统。

### 10.2 二能级系统

对于一个能级差为 $\Delta\epsilon$ 的二能级系统，我们已经确定其配分函数为

$$Z = 1 + e^{-\Delta\epsilon/k_BT}.$$

因此，二能级系统的内能为

$$U = Nk_B T^2 \frac{\partial \ln Z}{\partial T} = Nk_B T^2 \frac{\Delta \epsilon}{k_B T^2} e^{-\Delta \epsilon / k_B T} \frac{1}{Z} = \frac{N}{Z} \Delta \epsilon e^{-\Delta \epsilon / k_B T}.$$

然后，可以通过对 $T$ 求导来计算 $C_V$。为简单起见，在下面的代码块中，我们将考虑每个粒子的内能 $U/N$ 和每个粒子的比热 $C_V/N$，其中 $\Delta \epsilon / k_B = 1$。

```
# 代码块 10.1

# 计算二能级系统的内能和比热。

import sympy as sym
import matplotlib.pyplot as plt
import numpy as np

de = sym.Symbol('\Delta \epsilon')
k = sym.Symbol('k_B')
T = sym.Symbol('T')

Z = 1+sym.exp(-de/(k*T))
u = k*T**2*sym.diff(sym.ln(Z),T)
c = sym.diff(u,T)

print('Internal Energy, U/N')
display(u)
print(' ')
print('Specific Heat, C/N')
display(c)

# 计算数值。
T_range = np.arange(0,3,0.01)
u_range = np.zeros(len(T_range))
c_range = np.zeros(len(T_range))
for i in range(len(T_range)):
    u_range[i] = u.subs({k:1,de:1,T:T_range[i]}).evalf()
    c_range[i] = c.subs({k:1,de:1,T:T_range[i]}).evalf()

plt.plot(T_range,u_range,color='#000000',linestyle='dotted')
plt.plot(T_range,c_range,color='#AAAAAA',linestyle='solid')
plt.legend(('Internal Energy, U/N','Specific Heat, C/N'),
           framealpha=1)
plt.xlabel('T')
plt.ylabel('U/N (Joules), C/N (Joules/Kelvin)')
plt.title('$\Delta \epsilon/k_B = 1$')
plt.savefig('fig_ch10_specific_heat_2states.eps')
plt.show()
```

内能，U/N

$$\frac{\Delta\epsilon e^{-\frac{\Delta\epsilon}{Tk_B}}}{1 + e^{-\frac{\Delta\epsilon}{Tk_B}}}$$

比热，C/N

$$\frac{\Delta\epsilon^2 e^{-\frac{\Delta\epsilon}{Tk_B}}}{T^2k_B\left(1 + e^{-\frac{\Delta\epsilon}{Tk_B}}\right)} - \frac{\Delta\epsilon^2 e^{-\frac{2\Delta\epsilon}{Tk_B}}}{T^2k_B\left(1 + e^{-\frac{\Delta\epsilon}{Tk_B}}\right)^2}$$

![](img/d6bd39320b0789a00d3e4ce0012d4483_186_0.png)

图 10.1

### 10.3 简谐振子 (SHO)

简谐振子 (SHO) 的一个典型模型是一个一维机械系统，其中集总质量（如小球或物块）连接在弹簧的一端。当质量被拉动或推动以压缩弹簧时，弹簧提供相反方向的恢复力，使质量围绕平衡位置振荡。简谐振子的总机械能是运动质量的动能和弹簧中储存的势能之和。尽管在任意位置的动能和势能可能不同，但它们的平均值都将等于总能量的一半。

经典 SHO 具有连续的能量值，但量子力学的 SHO 可以被视为一个具有无限多个能级的热力学系统，相邻能级之间具有相等的能量差 $\Delta\epsilon$。也就是说，量子 SHO 只能取离散能级中的一个，连续的能级可以描述为 $n\Delta\epsilon$，其中 $n$ 是非负整数 (0, 1, 2, ...)。这样一个系统的配分函数可以写为$^\dagger$：

$$Z = 1 + e^{-\frac{\Delta\epsilon}{k_B T}} + e^{-\frac{2\Delta\epsilon}{k_B T}} + e^{-\frac{3\Delta\epsilon}{k_B T}} \cdots .$$

这是一个无穷等比级数，由于 $e^{-\frac{\Delta\epsilon}{k_B T}} < 1$，它收敛于 $Z = \frac{1}{1-e^{-\frac{\Delta\epsilon}{k_B T}}}$。我们可以按照与二能级系统相同的步骤获得 SHO 的 $U$ 和 $C_V$。

```
# 代码块 10.2

# 计算 SHO 的内能和比热。

import sympy as sym
import matplotlib.pyplot as plt
import numpy as np

de = sym.Symbol('\Delta \epsilon')
k = sym.Symbol('k_B')
T = sym.Symbol('T')

Z = 1/(1-sym.exp(-de/(k*T)))
u = k*T**2*sym.diff(sym.ln(Z),T)
c = sym.diff(u,T)

print('Internal Energy of SHO, U')
display(u)
print(' ')
print('Specific Heat of SHO, C')
display(c)

# 计算数值。
T_range = np.arange(0,2,0.01)
u_range = np.zeros(len(T_range))
c_range = np.zeros(len(T_range))
for i in range(len(T_range)):
    u_range[i] = u.subs({k:1,de:1,T:T_range[i]}).evalf()
    c_range[i] = c.subs({k:1,de:1,T:T_range[i]}).evalf()

plt.plot(T_range,u_range,color='#000000',linestyle='dotted')
plt.plot(T_range,c_range,color='#AAAAAA',linestyle='solid')
plt.legend(('Internal Energy, U','Specific Heat, C'),framealpha=1)
plt.xlabel('T')
plt.ylabel('U (Joules), C (Joules/Kelvin)')
plt.title('$\Delta \epsilon/k_B = 1$')
plt.savefig('fig_ch10_specific_heat_SHO.eps')
plt.show()
```

SHO 的内能，U

$$\frac{\Delta\epsilon e^{-\frac{\Delta\epsilon}{T k_B}}}{1 - e^{-\frac{\Delta\epsilon}{T k_B}}}$$

SHO 的比热，C

$$\frac{\Delta\epsilon^2 e^{-\frac{\Delta\epsilon}{T k_B}}}{T^2 k_B \left(1 - e^{-\frac{\Delta\epsilon}{T k_B}}\right)} + \frac{\Delta\epsilon^2 e^{-\frac{2\Delta\epsilon}{T k_B}}}{T^2 k_B \left(1 - e^{-\frac{\Delta\epsilon}{T k_B}}\right)^2}$$

![](img/d6bd39320b0789a00d3e4ce0012d4483_188_0.png)

图 10.2

> $^\dagger$最低能级，或基态，实际上具有非零的能量值，我们将在后面关于固体的部分中考虑这一点。这个基态能量只会为 $U$ 引入一个整体的加性常数，不会影响 $C_V$。

## 10.4 能量与比热的温度依赖性

对于这两种热力学系统，在低温下，大多数粒子占据最低能级，因此整个系统的内能较低。随着温度升高，较高能级的占据数逐渐增加。对于二能级系统，当 $k_B T \gg \Delta\epsilon$ 时，较高能级的占据数变得与较低能级的占据数相当，因此平均内能 $\frac{U}{N}$ 为 $\frac{1}{2}(0 + \Delta\epsilon)$。（根据玻尔兹曼分布，较高能级的占据数不可能高于较低能级。）因此，二能级系统的 $U/N$ 曲线（虚线）在低温下从零开始，在较高温度下趋近于 0.5。（你可以通过扩展相应代码块中的温度范围 **T_range** 来验证这一点。这样做时，为了保持合理的计算时间，请将温度步长设置得大一些。）对于简谐振子系统，存在无限多个能级，因此内能可以随着温度升高而持续增加。

比热（实线）在低温下为零，因为如果 $k_B T$ 不够大，无法克服能级间距 $\Delta\epsilon$，只有少数粒子能够跃迁到较高能级。对于二能级系统，平均内能存在上限，因此在高温下比热再次趋近于零，因为进一步添加热量无法使能量超过这个上限。对于简谐振子系统，随着 $T$ 升高，比热趋近于一个非零值，表明随着更多热能的加入，系统将继续增加其内能。在高温 $T$ 下，可用的热能 $k_B T$ 远大于 $\Delta\epsilon$，离散能级可以用连续变量来近似。此时，简谐振子可以与理想气体相比较，后者的组成粒子具有连续的动能值。对于理想气体，我们已经注意到，其沿一个空间维度的平均动能等于 $\frac{1}{2}k_B T$，因此在三个空间维度下 $U = \frac{3}{2}Nk_B T$。类似地，一维简谐振子的平均动能为 $\frac{1}{2}k_B T$，并且它也具有等量的平均势能 $\frac{1}{2}k_B T$。这样的结果被称为能量均分定理。因此，在高温 $T$ 下，简谐振子的内能（动能与势能之和）为 $\frac{1}{2}k_B T + \frac{1}{2}k_B T = k_B T$，比热将是 $k_B$。在我们的代码块中，我们对常数进行了缩放，使得 $k_B$（代码中的 k）等于 1。因此，在上述图中，高温下比热的极限值趋近于 1。

## 10.5 固体的爱因斯坦模型

我们可以扩展简谐振子模型来理解固体的热行为。让我们从两个相邻中性原子的情况开始，其势能是它们之间距离的函数。存在一个平衡间距，此时势能最小，它们之间的净力为零。当两个原子分离距离超过平衡距离时，一个净吸引力会使原子靠近。这种吸引力通常被称为范德华力，源于原子中电偶极子的自发形成以及由此产生的偶极-偶极相互作用。其势能随距离的6次方变化。固体中其他一些键合机制包括：来自静电相互作用的离子键或通过共享电子形成的共价键。当两个原子靠得太近时，排斥力会将它们推开。这种排斥源于泡利不相容原理，该原理禁止在近距离内电子云重叠。来自排斥相互作用的势能随距离的12次方变化。这种势能模型被称为伦纳德-琼斯6-12势。在平衡点附近，吸引力和排斥力的相互作用形成了一个势阱，类似于弹簧的恢复力。因此，由许多原子组成的三维固体可以被视为一组围绕其平衡位置振动的简谐振子集合。

![](img/d6bd39320b0789a00d3e4ce0012d4483_190_0.png)

在固体的爱因斯坦模型中，每个原子被视为一个具有离散能级的独立简谐振子。与一维简谐振子一样，能级是等间距的。每个能级由以下公式描述：

$$\epsilon(n) = hf_E \left(\frac{1}{2} + n\right),$$

其中 $h$ 是普朗克常数，$n$ 是一个非负整数。$f_E$ 是由与相邻原子的相互作用决定的原子的特征振动频率。它类似于由弹簧常数与质量之比决定的经典振子的固有频率。因此，能级是等间距的，间距为 $\Delta\epsilon = hf_E$。爱因斯坦模型的一个关键假设是，同一固体中的所有原子都以相同的特征频率 $f_E$ 振动。具有不同原子组成的不同材料将具有其独特的频率，因为它们的原子间相互作用会不同。

固体中单个原子的配分函数可以通过扩展一维简谐振子的方法得到。三维固体中的每个原子可以在 $x$、$y$ 和 $z$ 方向振动。因此，完整的配分函数可以构建为三个配分函数的乘积，每个对应一个方向：

$$Z = Z_x \times Z_y \times Z_z$$
$$= \left(e^{-\frac{hf_E}{2k_BT}} + e^{-\frac{3hf_E}{2k_BT}} + \cdots\right) \times \left(e^{-\frac{hf_E}{2k_BT}} + \cdots\right) \times \left(e^{-\frac{hf_E}{2k_BT}} + \cdots\right)$$
$$= \left(\frac{e^{-\frac{hf_E}{2k_BT}}}{1 - e^{-\frac{hf_E}{k_BT}}}\right) \times \left(\frac{e^{-\frac{hf_E}{2k_BT}}}{1 - e^{-\frac{hf_E}{k_BT}}}\right) \times \left(\frac{e^{-\frac{hf_E}{2k_BT}}}{1 - e^{-\frac{hf_E}{k_BT}}}\right)$$
$$= \left(\frac{e^{-\frac{hf_E}{2k_BT}}}{1 - e^{-\frac{hf_E}{k_BT}}}\right)^3$$

其中我们利用了括号内的每个级数都是收敛级数这一事实。具有 $N$ 个原子的固体的总内能可以通过 $U = Nk_BT^2 \frac{\partial \ln Z}{\partial T}$ 获得。我们将在下面的代码块中再次使用 **sympy** 模块。

```
# Code Block 10.3

# Calculate internal energy and specific heat of Einstein solid.

import sympy as sym
import matplotlib.pyplot as plt
import numpy as np

h = sym.Symbol('h')
f = sym.Symbol('f_E')
k = sym.Symbol('k_B')
T = sym.Symbol('T')
N = sym.Symbol('N')

Z = (sym.exp(-h*f/(2*k*T))/(1-sym.exp(-h*f/(k*T))))**3
u = N*k*T**2*sym.diff(sym.ln(Z),T)
c = sym.diff(u,T)

print('Internal Energy of Einstein solid, U')
display(sym.factor(u))
print(' ')
print('Specific Heat of Einstein solid, C')
display(sym.factor(c))
print(' ')
print('Specific Heat at the high-temperature limit')

display(sym.limit(c,T,sym.oo))

# Calculate numerical values.
T_range = np.arange(0.01,2,0.01)
u_range = np.zeros(len(T_range))
c_range = np.zeros(len(T_range))
for i in range(len(T_range)):
    u_range[i] = u.subs({k:1,T:T_range[i],N:1,h:1,f:1}).evalf()
    c_range[i] = c.subs({k:1,T:T_range[i],N:1,h:1,f:1}).evalf()

plt.plot(T_range,u_range,color='#000000',linestyle='dotted')
plt.plot(T_range,c_range,color='#AAAAAA',linestyle='solid')
plt.legend(('Internal Energy, U','Specific Heat, C'),framealpha=1)
plt.xlabel('T')
plt.ylabel('U/N, C /N$k_B$')
plt.title('$h f_E/k_B = 1$')
plt.savefig('fig_ch10_specific_heat_einstein.eps')
plt.show()
```

爱因斯坦固体的内能，U

$$\frac{3Nf_Eh\left(e^{\frac{f_Eh}{Tk_B}}+1\right)}{2\left(e^{\frac{f_Eh}{Tk_B}}-1\right)}$$

爱因斯坦固体的比热，C

$$\frac{3Nf_E^2h^2e^{\frac{f_Eh}{Tk_B}}}{T^2k_B\left(e^{\frac{f_Eh}{Tk_B}}-1\right)^2}$$

高温极限下的比热

$$3Nk_B$$

上述比热的符号计算结果可以写为：

$$C_{V, \text{ Einstein}} = 3Nk_B \frac{x^2e^x}{(e^x - 1)^2},$$

其中 $x = \frac{hf_E}{k_BT}$。

固体的爱因斯坦模型建立在这样一个思想之上：固体中的每个原子都像一个简谐振子，因此其能量和比热的温度依赖性可以与简谐振子以相同的方式理解。与一维简谐振子讨论的一个区别是，能级的表达式包含一个常数项 $\frac{1}{2}hf_E$。这是最低能量，也称为零点能（对应 $n=0$），意味着即使在绝对零度温度下，系统仍然具有非零能量。因此，在 $T=0$ 时，爱因斯坦固体具有非零内能。由于三维固体中的每个原子有三个自由度，总零点能的值为 $3 \times \frac{1}{2}hf_EN$。鉴于我们在代码块中对常数进行了缩放（h、k 和 f 分别对应 $h$、$k_B$ 和 $f_E$，均设置为 1），图 10.4 中的 $U/N$ 在低温 $T$ 下趋近于 1.5。在高温下，这个三维固体中的 $N$ 个原子集体具有的总能量是一维简谐振子能量的 $3N$ 倍，该能量随 $T$ 线性增加。因此，爱因斯坦固体的比热趋近于 $3Nk_B$，如上图中 $C/Nk_B$ 趋近于 3 所示。这一趋势被称为杜隆-珀蒂定律。

## 11.1 一维随机游走

在随机游走过程中，粒子连续进行许多随机步，最终到达的位置可能远离或接近其起点。当粒子浸没在液体或气体中，并具有量级为 $k_BT$ 的平均动能时，就会观察到这种随机运动，也称为布朗运动，其中 $T$ 是环境温度。由于热诱导运动没有特定的方向，粒子表现出随机的之字形运动。在纳米技术中，需要精确理解和控制这种热涨落，因为它们可能对开发纳米尺度机械系统构成严峻挑战，或者成为可利用的环境热能来源。在金融领域，股票市场的快速涨跌波动可以用与布朗运动数学模型类似的框架来解释。

作为起点，让我们考虑粒子的一维随机运动。在每个连续的时间步之后，粒子在正方向或负方向移动固定距离 $d$。那么，$N$ 步后的总位移 $D(N)$ 可以计算为

$$D(N) = d_1 + d_2 + \cdots = \sum_{i=1}^{N} d_i,$$

其中 $d_i$ 是正或负的 $d$。

如果粒子向正方向或负方向移动的概率相等，那么平均位移 $\mathbb{E}(D)$ 将为零。因此，$D(N)$ 的方差为 $\mathbb{E}(D^2) - \mathbb{E}(D)^2 = \mathbb{E}(D^2)$。$\mathbb{E}(\cdot)$ 和在前一章引入的 $< \cdot >$ 都是表示平均值或均值的常规符号。

$$\mathbb{E}(D^2) = \mathbb{E}\left(\left(\sum_{i=1}^{N} d_i\right)^2\right) = \mathbb{E}\left(\left(\sum_{i=1}^{N} d_i\right)\left(\sum_{j=1}^{N} d_j\right)\right)$$
$$= \mathbb{E}\left(\sum_{i} d_i^2\right) + \mathbb{E}\left(2 \sum_{i \neq j} d_i d_j\right).$$

这里，$d_i^2$ 总是等于正的 $d^2$。最后一项 $\mathbb{E}(d_i d_j) = 0$，因为假设每个时间步的运动是独立的，因此乘积 $d_i d_j$ 为 $+d^2$ 的次数平均上会与为 $-d^2$ 的次数相匹配。因此，$\mathbb{E}(D^2) = Nd^2$。关键趋势是方差随 $N$ 线性增加。

我们在以下代码块中模拟单个和多个粒子的一维随机游走。总共 $N$ 步存储在数组 **each_walk** 中，其中每个元素是 $-1$ 或 $1$。为了累积计算每一步后的位移，使用了 **np.cumsum()**。

```
# Code Block 11.1

# 1D Random walk for a single particle.

import numpy as np
import matplotlib.pyplot as plt

N = 1000
d = 1

# np.random.randint gives either 0 or 1,
# so (*2) and (-1) give either -1 or 1.
each_walk = np.random.randint(2,size=N)*2 - 1

disp = np.cumsum(d*each_walk)

plt.plot(disp,color='#AAAAAA')
plt.ylabel('Displacement')
plt.xlabel('Time Step')
plt.title('Single Random Walk')
plt.savefig('fig_ch11_random_walk_single.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_199_0.png)

图 11.1

```
# Code Block 11.2

# We can simulate 1D random walks for multiple particles.

N_particles = 20
N = 1000
d = 1

# np.random.randint gives either 0 or 1,
# so (*2) and (-1) give either -1 or 1.
each_walk = np.random.randint(2,size=(N,N_particles))*2 - 1

disp = np.cumsum(d*each_walk,axis=0)
max_disp = np.abs(np.max(disp))

plt.plot(disp,color='#AAAAAA')
plt.ylim(np.array([-1,1])*1.5*max_disp)
plt.ylabel('Displacement')
plt.xlabel('Time Step')
plt.title('Multiple Random Walks')
plt.savefig('fig_ch11_random_walks.eps')
plt.show()

step = 25
plt.errorbar(range(0,N,step), np.mean(disp,axis=1)[::step],
             np.std(disp,axis=1)[::step], color='black')
plt.ylim(np.array([-1,1])*1.5*max_disp)
plt.xlabel('Time Step')
plt.ylabel('Displacement')
plt.title('Mean and Standard deviation of Random Walks')
plt.savefig('fig_ch11_random_walks_mean_std.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_200_0.png)

图 11.2

在以下代码块中，我们展示 $\mathbb{E}(D^2) = Nd^2$。通过使用 `np.var()` 计算多个随机游走轨迹的方差并将其与 $N$ 作图，我们可以验证 $\mathbb{E}(D^2)/d^2$ 与 $N$ 的关系确实呈现出斜率为 1 的线性趋势。

```
# Code Block 11.3

# We can numerically confirm the linear trend of the variance.
# var(displacement) = N*(d^2), so the following plot should be
# close to a diagonal line (with some variations).

# We want to simulate many random walks, so
# increase N and N_particles.
N_particles = 2000
N = 100000

each_walk = np.random.randint(2,size=(N,N_particles))*2 - 1
disp = np.cumsum(d*each_walk,axis=0)

var_disp = np.var(disp,axis=1)

plt.plot(var_disp/(d**2),color='k')

# Draw a straight line for comparison.
plt.plot((0,N),(0,N),color='#AAAAAA')
plt.xlabel('Time Step')
plt.ylabel('Variance')
plt.axis('square')
plt.savefig('fig_ch11_var_time_linear.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_201_0.png)

图 11.3

爱因斯坦固体是一个相当粗糙的模型，因为它将每个原子视为具有相同特征频率的独立振子。尽管这种简化的假设足以捕捉 $C_V$ 与 $T$ 关系的整体趋势，但对块体 Al、Cu 和 Ag 的 $C_V$ 进行仔细的实验测量表明，爱因斯坦模型的预测与实验数据之间存在轻微的不匹配，尤其是在较低温度下。德拜提出的另一个固体模型能更好地拟合实验数据。德拜模型考虑了具有多个频率的原子的集体运动，使用了声子的概念（类似于光子，但用于固体中负责热和声传播的集体振动）。存在一个最大截止频率，称为德拜频率 $f_D$。德拜的方法更严格地处理了耦合原子之间的复杂相互作用，并与实验数据更准确地匹配。

对德拜模型的更全面讨论将留给其他固体教科书，这里我们仅给出其比热结果：

$$C_{V, \text{Debye}} = 9Nk_B \left(\frac{k_B T}{hf_D}\right)^3 \int_0^{\frac{hf_D}{k_B T}} \frac{x^4 e^x}{(e^x - 1)^2} dx,$$

其中 $x$ 是一个无量纲的积分变量。在以下代码块中，我们将比较爱因斯坦模型和德拜模型的 $C_V$。我们利用 np.sum() 函数从零到最大德拜频率 $f_D$ 对上述积分进行数值计算。

```
# Code Block 10.4

# Comparing Einstein solid and Debye solid.

import numpy as np
import matplotlib.pyplot as plt

# Constants are set to a value of 1 for simplicity.
h = 1
k = 1
N = 1

T = np.arange(0.01,2,0.01)

# Integral necessary for calculating Debye model.
def Debye_integal(T_range,f_D=1,h=1,k=1):
    result = np.zeros(len(T_range))
    df = 0.01
    f_range = np.arange(df,f_D,df)
    for i, T in enumerate(T_range):
        dx = h*df/(k*T)
        x = (h*f_range)/(k*T)
        y = (x**4)*np.exp(x)/((np.exp(x)-1)**2) # integrand
        y = np.sum(y)*dx # numerical integration over frequencies.
        result[i] = y
    return result

# Debye solid.
f_D = 1
x = (h*f_D)/(k*T)
cD = 9*N*k*(x**(-3))*Debye_integal(T,f_D)

# Einstein solid
f_E = 1
x = (h*f_E)/(k*T)
cE = 3*N*k*(x**2)*np.exp(x)/(np.exp(x)-1)**2

plt.plot(T,cD,color='black',linestyle='solid')
plt.plot(T,cE,color='black',linestyle='dotted')
plt.legend(('Debye','Einstein'),framealpha=1)
plt.xlabel('T')
plt.ylabel('C / N$k_B$')
plt.title('Debye versus Einstein Models')
plt.savefig('fig_ch10_einstein_vs_debye.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_196_0.png)

图 10.5

德拜固体和爱因斯坦固体在高温下的比热都趋近于相同的常数值 $3Nk_B$，这符合杜隆-珀蒂定律的预期。然而，这两种固体模型并不相同，并且在低温下表现出不同的温度依赖性。德拜固体模型预测比热的下降与温度的立方成正比，这被称为著名的德拜 $T^3$ 定律，并且它与实验数据显示出更好的一致性。

## 11.2 二维随机游走

上述一维随机游走的模拟可以轻松扩展到二维游走。

```python
# Code Block 11.4

# We can simulate 2D random walks for multiple particles.

N_particles = 6
N = 2000
d = 1
# np.random.randint gives either 0 or 1,
# so (*2) and (-1) give either -1 or 1.
each_walk_x = np.random.randint(2,size=(N,N_particles))*2 - 1
each_walk_y = np.random.randint(2,size=(N,N_particles))*2 - 1
disp_x = np.cumsum(d*each_walk_x,axis=0)
disp_y = np.cumsum(d*each_walk_y,axis=0)

for i in range(N_particles):
    # x0, y0 = initial position of a particle.
    # Stagger the locations so that they are easily distinguished.
    x0 = i*100
    y0 = 100*(-1)**i
    plt.plot(disp_x[:,i]+x0,disp_y[:,i]+y0,color='black')
plt.xlabel('Displacement in x')
plt.ylabel('Displacement in y')
plt.axis('equal')
plt.savefig('fig_ch11_random_walks_2dim.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_202_0.png)

在上述模拟中，只允许大小为 $d$ 的水平和垂直步长，导致纯粹的对角线运动，有效步长为 $\sqrt{2}d$。我们可以用更多可能的方向来推广模拟，使得沿 $x$ 和 $y$ 的每一步可以由 $(\Delta x, \Delta y) = (d \cos \theta, d \sin \theta)$ 给出，其中 $\theta$ 可以取 0 到 $2\pi$ 之间的任何值。这可以通过不同的方式实现。例如，我们可以使用类似 `np.random.rand()*2*np.pi` 的方式随机选择一个方向。或者，我们可以使用类似 `np.linspace(0,2*np.pi,num=num_dir,endpoint=False)` 的方式将所有方向均匀划分，并随机选择其中一个方向。我们在下面的代码块中通过一个函数实现了后一种方法。

```python
# Code Block 11.5

# We can simulate 2D random walks for multiple particles
# along the random directions.

import numpy as np
import matplotlib.pyplot as plt

def random_walk_2D(N=2000,num_dir=10,d=1):
    possible_dir = np.linspace(0,2*np.pi,num=num_dir,endpoint=False)
    random_int = np.random.randint(num_dir,size=(N))
    theta = np.array([possible_dir[i] for i in random_int])
    x = np.cumsum(d*np.cos(theta))
    y = np.cumsum(d*np.sin(theta))
    return x,y

N_particles = 6
for i in range(N_particles):
    x,y = random_walk_2D()
    # x0, y0 = initial position of a particle.
    # Stagger the locations so that they are easily distinguished.
    x0 = i*100
    y0 = 100*(-1)**i
    plt.plot(x+x0,y+y0,color='black')
plt.xlabel('Displacement in x')
plt.ylabel('Displacement in y')
plt.axis('equal')
plt.savefig('fig_ch11_random_walks_2dim_general.eps')
plt.show()
```

190 ■ Thermal Physics Tutorials with Python Simulations (TPTPS)

![](img/d6bd39320b0789a00d3e4ce0012d4483_204_0.png)

图 11.5

将随机游走粒子的轨迹想象成一条具有自由关节的长链是很有启发性的。模拟中的步长 **d** 相当于链中每个单元的长度，而总游走步数 **N** 相当于构成链的单元数量。因此，粒子可以行进的最大距离或链的总长度等于 **N*d**。自由连接链意味着链中两个相邻单元之间的关节可以处于任何角度，就像随机游走的每一步都可以朝任何方向一样。直链和弯曲链之间没有能量差异。

上述模拟表明，自由连接链几乎不可能是直的，就像随机游走不太可能产生直线轨迹一样。因此，像上述结果那样卷曲或挤压的链在熵上更有利，即使没有任何能量偏好。这种行为被称为熵弹性，在一些表现出温度依赖性弹性力的聚合物中可以观察到。人们可以做一个简单的实验：将一条橡胶带（一种聚合物）垂直悬挂，下端挂一个重物。当橡胶带被加热（例如用吹风机）时，橡胶带会收缩并提起重物。这种收缩不一定很显著，因为重物只会被稍微提起。然而，这个结果很好地说明了熵效应如何在力学上表现出来。对许多人来说，这个结果令人惊讶，因为热膨胀通常比这里看到的收缩更明显。

更正式地说，可以用热力学势 $F$ 来分析这个实验。如第 8 章所述，$F = U - TS$，对于一维拉伸和收缩，我们可以使用链的线性长度 $x$ 作为状态变量，而不是通常的 $V$。那么，

$$\frac{\partial F}{\partial x} = \frac{\partial U}{\partial x} - T\frac{\partial S}{\partial x}.$$

由于 $T$ 不依赖于橡胶带的长度，因此没有 $\frac{\partial T}{\partial x}$ 项。假设橡胶带是自由连接链，其内能 $U$ 不依赖于其长度，所以 $\frac{\partial U}{\partial x} = 0$。因此，

$$f = -\frac{\partial F}{\partial x} = T\frac{\partial S}{\partial x},$$

其中我们使用了第 8 章的一个结果，$P = -\left(\frac{\partial F}{\partial V}\right)_{T,N}$。我们使用其线性类似物 $f$ 代替 $P$，即橡胶带上的张力。张力的大小随 $T$ 的增加而增加。橡胶带的拉伸会降低其熵，因为直链不太可能，所以 $\frac{\partial S}{\partial x} < 0$。因此，$f$ 的整体符号变为负值，意味着张力 $f$ 是恢复性的，就像弹簧力一样。因此，橡胶带在变热时收缩被解释为一种熵现象。

## 11.3 一个题外话

上述代码可以被调整，用有理数和无理数创建有趣的图案。* 例如，我们可以使用一个数字的连续数字，比如 $\pi$ 的 3141592...，作为每一步的方向。

> *这个有趣的题外话灵感来自 Numberphile 的一集节目，“绘制 pi”，网址为 www.youtube.com/watch?v=tkC1HHuuk7c。

192 ■ Thermal Physics Tutorials with Python Simulations (TPTPS)

```python
# Code Block 11.6

# Make a visual pattern of a number: pi or 1/7 or e.

import numpy as np
import matplotlib.pyplot as plt
import math
import mpmath as m # Multi-precision math
m.mp.dps = 20000

def guided_walk_2D (guide,d=1):
    possible_dir = np.linspace(0,2*np.pi,num=10,endpoint=False)
    theta = np.array([possible_dir[i] for i in guide])
    # The cumsum() makes the next heading angle be
    # relative to the previous direction.
    theta = np.cumsum(theta)
    x = np.cumsum(d*np.cos(theta))
    y = np.cumsum(d*np.sin(theta))
    return x,y

# Try different numbers by changing the case.
case = 'pi'
if case == 'pi':
    num = (4 * m.atan(1))/10
elif case == '1_over_7':
    num = m.power(7,-1)
elif case == 'e':
    num = m.exp(1)/10

num_str = m.nstr(num,n=m.mp.dps)[2:] # Ignore "0."

print('Digits of %s'%case)
print(num_str[:60])

# Convert individual digits into an array.
num = [int(x) for x in num_str]
x,y = guided_walk_2D(num)

# plot() function will work fine, but quiver() will also work.
#plt.plot(x,y,color='black',linewidth=0.25)
plt.quiver(x[:-1],y[:-1],x[1:]-x[:-1],y[1:]-y[:-1],
           units='xy',scale=1,color='black')
plt.axis('equal')
plt.axis('square')
plt.axis('off')
plt.savefig('fig_ch11_guided_walk_%s.eps'%(case),
            bbox_inches='tight')
plt.show()
```

Digits of pi
314159265358979323846264338327950288419716939937510582097494

![](img/d6bd39320b0789a00d3e4ce0012d4483_207_0.png)

图 11.6

一个有趣的数学思考是，如果我们让模拟无限期运行，这个图是否会描绘出所有可能的形状（甚至是一幅著名画作如蒙娜丽莎的线条草图），因为 $\pi$ 永远不会重复。其他迷人的图案可以用 $e$ 或 $1/7$ 的循环小数生成，如下所示。

## 11.4 引导式随机游走

我们可以通过让粒子的轨迹跟随地形的梯度来模拟目标寻觅行为。梯度是一个向量，它量化了某点处最陡坡度的方向和大小。形式上，函数 $f(x, y)$ 的二维梯度由下式给出：

$$\nabla f = \frac{\partial f}{\partial x} \hat{x} + \frac{\partial f}{\partial y} \hat{y},$$

其中 $\hat{x}$ 和 $\hat{y}$ 分别是 $x$ 和 $y$ 方向上的单位向量。如果你让粒子沿着梯度 $\nabla f$ 以小步长移动，粒子将不断攀爬由 $f(x, y)$ 定义的地形。如果你让粒子沿着梯度的反方向以小步长移动，它将沿地形向下攀爬。

这正是小球滚下山坡的方式，它沿着重力势能的负梯度移动，朝向山谷。这也是正电荷沿着电势能的负梯度移动的方式。在力学中，物体所受的力是势能的负梯度。因此，物体的运动是为了最小化其势能。

以下代码块在一个简单的抛物线函数上实现了上述梯度下降的思想，该函数在 $(x_o, y_o) = (2, 3)$ 处有一个全局最小值：

$$f(x, y) = (x - 2)^2 + 3(y - 3)^2.$$

其梯度为：

$$\nabla f(x, y) = 2(x - 2)\hat{x} + 6(y - 3)\hat{y}.$$

然后，我们可以引入一个位置更新规则：

$$x(t + \Delta t) = x(t) + \Delta x = x(t) - d \left( \frac{\partial f}{\partial x} \right)$$
$$y(t + \Delta t) = y(t) + \Delta y = y(t) - d \left( \frac{\partial f}{\partial y} \right),$$

其中 $d$ 是一个小步长。$\Delta x = -d \frac{\partial f}{\partial x}$ 和 $\Delta y = -d \frac{\partial f}{\partial y}$ 中的负号表示粒子是沿着函数向其最小值下降，而不是上升。每次更新后，位置都更接近 $f(x, y)$ 的最小值。需要注意的是：如果 $d$ 太大，下一个位置可能会越过最小值；如果 $d$ 太小，则需要多次位置更新才能达到最小值。

```python
# Code Block 11.7

# Simulating the gradient descent.

import numpy as np
import matplotlib.pyplot as plt

def gradient_simple_2D (x,y):
    # Calculates the gradient of a simple function.
    # f = (x-x0)**2 + 3*(y-y0)**2
    x0 = 2
    y0 = 3
    df_x = 2*(x-x0)
    df_y = 6*(y-y0)

    # Add noise.
    noise_level = 5
    df_x = df_x + np.random.randn()*noise_level
    df_y = df_y + np.random.randn()*noise_level
    return df_x,df_y

N = 200
d = 0.01 # step size.

x = np.zeros(N)
y = np.zeros(N)

# starting position
x[0] = -3
y[0] = -3
for i in range(N-1):
    dx, dy = gradient_simple_2D(x[i],y[i])
    x[i+1] = x[i] - d*dx
    y[i+1] = y[i] - d*dy

plt.plot(x,y,color='gray')
plt.plot(x[0],y[0],'ko')
plt.plot(x[-1],y[-1],'k*')
plt.text(x[0]+0.5,y[0],'start')
plt.text(x[-1]+0.5,y[-1],'end')

plt.axis('square')
plt.xlim((-5,5))
plt.ylim((-5,5))
plt.savefig('fig_ch11_guided_walk_simple.eps')
plt.show()
```

如图 11.9 所示，粒子从初始位置 **x[0]** 和 **y[0]** 出发。它最终到达了由顶点为 (**x0**, **y0**) = (2,3) 的抛物线所定义的地形的全局最小值附近。上述代码块中有几个参数可以进行实验。例如，**d** 决定了粒子每一步行进的距离。如果 **d** 太小，粒子需要更多时间（更高的 **N**）才能到达目标。如果 **d** 太大，粒子可能无法在给定时间内到达目标位置。可以通过从一个较大的步长开始（以实现快速的初始接近），然后在目标位置附近逐渐减小步长（以实现更精确的收敛）来改善收敛性。

我们还通过向梯度添加 **np.random.randn()*noise_level** 引入了少量噪声，使得粒子在每一步都会稍微徘徊，这也是另一个可以进行实验的参数。也可以通过修改 **gradient_simple_2D()** 函数来尝试不同的函数 $f(x,y)$ 及其梯度。

下一个代码块扩展了上述内容，引入了多个从不同起点出发的粒子。这种集体目标寻觅行为让人联想到一群蚂蚁聚集到食物源。第 8 章中介绍的化学势 $\mu$ 的概念（它决定了粒子从一个热力学系统移动到另一个系统）与此思想相关。

```python
# Code Block 11.8

# Simulating the gradient descent for multiple particles.

P = 100 # number of particles
x = np.zeros((P,N))
y = np.zeros((P,N))

# starting position (randomly distributed)
x[:,0] = np.random.rand(P)*10-5
y[:,0] = np.random.rand(P)*10-5

# Calculate the trajectories.
for i in range(N-1):
    dx, dy = gradient_simple_2D(x[:,i],y[:,i])
    x[:,i+1] = x[:,i] - d*dx
    y[:,i+1] = y[:,i] - d*dy

# Display the trajectories of the particles.
for i in range(P):
    plt.plot(x[i,:],y[i,:],color='gray',linewidth=0.25)
    # Show the starting point of each particle.
    plt.plot(x[i,0],y[i,0],color='gray',marker='.')

# Show the average ending point.
plt.plot(np.mean(x[:,-1]),np.mean(y[:,-1]),'*',color='black')
plt.axis('square')
plt.xlim((-6,6))
plt.ylim((-6,6))
plt.savefig('fig_ch11_guided_walk_simple_multi.eps')
plt.show()
```

接下来，考虑一个更复杂的、具有两个局部最小值的地形，有时称为双阱。作为一个明确的例子，我们将使用

$$f(x, y) = -e^{-((x-x_0)^2+(y-y_0)^2)/4} - 2e^{-((x-x_1)^2+(y-y_1)^2)},$$

其中 $(x_0, y_0) = (-3, 3)$ 且 $(x_1, y_1) = (3, 3)$。上述函数的偏导数（如 `gradient_double_2D()` 中所示）为

$$\frac{\partial f}{\partial x} = \frac{1}{2}(x - x_0)e^{-((x-x_0)^2+(y-y_0)^2)/4} + 4(x - x_1)e^{-((x-x_1)^2+(y-y_1)^2)}$$

$$\frac{\partial f}{\partial y} = \frac{1}{2}(y - y_0)e^{-((x-x_0)^2+(y-y_0)^2)/4} + 4(y - y_1)e^{-((x-x_1)^2+(y-y_1)^2)}$$

在 $y = 3$ 处对该二维函数进行一维切片，如下图所示，显示了在 $x_0$ 和 $x_1$ 处的两个局部最小值。全局最小值位于 $x_1$。

```python
# Code Block 11.9

# Simulating the gradient descent for double well.

def double_well_2D(x,y):
    x0, y0 = -3, 3
    x1, y1 = 3, 3
    f0 = -np.exp(-((x-x0)**2+(y-y0)**2)/4)
    f1 = -2*np.exp(-((x-x1)**2+(y-y1)**2))
    f = f0 + f1

    # Gradient
    df_x = -2*(x-x0)/4*f0 -2*(x-x1)*f1
    df_y = -2*(y-y0)/4*f0 -2*(y-y1)*f1

    return f, df_x, df_y

N = 100
d = 0.1 # step size
P = 100 # number of particles
x = np.zeros((P,N))
y = np.zeros((P,N))

# starting position (randomly distributed)
x[:,0] = np.random.rand(P)*10-5
y[:,0] = np.random.rand(P)*10-5

# Calculate the trajectories.
for i in range(N-1):
    _, df_x, df_y = double_well_2D(x[:,i],y[:,i])

    # Here is a slight modification.
    # We will make the gradient to be a unit vector,
    # so that each step size is always d.
    grad_norm = np.sqrt(df_x**2+df_y**2)
    df_x = df_x / grad_norm
    df_y = df_y / grad_norm

    x[:,i+1] = x[:,i] - d*df_x
    y[:,i+1] = y[:,i] - d*df_y

# Display the slice of the function, f(x,y)
x_range = np.arange(-5,5,0.01)
f, _, _ = double_well_2D(x_range,3)
plt.plot(x_range,f,color='k')

# Display where all particles ended on the slice.
x_range = x[:,-1]
f, _, _ = double_well_2D(x_range,3)

plt.plot(x_range,f,'ko')
plt.legend(('$f(x,y=3) = -e^{-(x+3)^2/4} -2e^{-(x-3)^2}$',
           'End points of trajectories'), framealpha=1.0)
plt.title('1D slice')
plt.xlabel('$x$')
plt.savefig('fig_ch11_guided_walk_double_slice.eps')
plt.show()

# Display the trajectories of the particles.
for i in range(P):
    plt.plot(x[i,:],y[i,:],color='gray',linewidth=0.25)
    # Show the starting point of each particle.
    plt.plot(x[i,0],y[i,0],color='gray',marker='.')
plt.axis('square')
plt.xlim((-6,6))
plt.ylim((-6,6))
plt.savefig('fig_ch11_guided_walk_double_multi.eps')
plt.show()

def find_neighbors (x,y,x0,y0,d_threshold):
    dist = np.sqrt((x-x0)**2 + (y-y0)**2)
    return np.sum(dist<d_threshold)

N0 = find_neighbors (x[:,:-1],y[:,:-1],-3,3,d*5)
N1 = find_neighbors (x[:,:-1],y[:,:-1], 3,3,d*5)
print('Number of neighbors near (%2d,%2d) = %d'%(-3,3,N0))
print('Number of neighbors near (%2d,%2d) = %d'%( 3,3,N1))
```

Number of neighbors near (-3, 3) = 71
Number of neighbors near ( 3, 3) = 29

## 附录

## 附录 A：Python 入门

在本书中，跟随代码实践最具挑战性的第一步，或许就是开始使用 Python。幸运的是，在撰写本文时，已有几种用户友好的选择。

第一种选择是使用免费的、基于云端的 Python 环境，例如 Google Colaboratory（或 Colab）（[research.google.com/colaboratory](https://research.google.com/colaboratory)）。你可以通过浏览器在 Jupyter Notebook 环境中打开、编辑和运行 Python 代码。第二种选择是下载并安装一个已包含相关包（如 **numpy** 和 **matplotlib**）以及其他实用工具（如 Jupyter Notebook）的 Python 发行版（[jupyter.org](https://jupyter.org)）。我们推荐 Anaconda 发行版（[www.anaconda.com](https://www.anaconda.com)），它支持不同的操作系统（Windows、iOS 和 Linux），并能轻松配置你的计算机。† 第三种选择是单独安装每个模块和依赖项。

> † Lex Fridman 对 Travis Oliphant 有一次有趣的采访，他们讨论了 **numpy**、**scipy**、Anaconda 的开发历史以及其他科学计算相关话题，采访视频可在 [www.youtube.com/watch?v=gFEE3w7F0ww](https://www.youtube.com/watch?v=gFEE3w7F0ww) 观看。

## 附录 B：Python 编程基础

无论是 Python 还是其他编程语言，都存在许多标准实践、符号、结构和技术。如果你是编程新手，本附录将介绍一些基本概念。

以下代码块演示了使用变量保存值并进行计算的实践。

```
# Code Block Appendix B.1

x = 5
y = 2
print(x+y)
print(x-y)
print(x*y)
print(x/y)
print(x**y)
```

```
7
3
10
2.5
25
```

两种强大的控制结构是 **if** 条件语句和 **for** 循环，如下所示。**for** 循环允许你遍历循环内由缩进标记的代码块。迭代次数通常由内置函数 **range()** 指定。你也可以轻松地处理数组中的单个元素。如果 **if** 条件语句中给出的条件评估为真，则会执行一组由缩进标记的代码。

```
# Code Block Appendix B.2

for i in range(5):
    print(i**2)
    if (i**2 == 9):
        print('This was a nice number.')
```

```
0
1
4
9
This was a nice number.
16
```

编程中另一个强大的实践是将复杂的任务或过程分解成更小、更易于管理的部分，这些部分被称为函数或模块。例如，你可能需要反复计算多个值的平均值。那么，创建一个函数，该函数接受一个任意值数组作为输入参数并返回其平均值，将是理想的选择。

除了能够编写自己的函数或模块外，能够使用编写良好且广泛采用的模块也至关重要。例如，许多常见且关键的计算例程已经编写在 **numpy** 和 **scipy** 等模块中。通过使用它们，而不是自己编写，你的代码将更具可读性，更易于他人使用，并且可能更健壮、更不易出错。

```
# Code Block Appendix B.3

import numpy as np

def calculate_average(x):
    avg = 0
    for val in x:
        avg = avg + val
    return avg/len(x)

x = [1,5,3,7,2]

# Using a function created above.
print(calculate_average(x))

# Using a function from numpy module.
print(np.mean(np.array(x)))
```

```
3.6
3.6
```

编程的另一个重要方面是犯错并从中学习。以下代码块演示了你可能遇到的一些常见错误消息。

```
# Code Block Appendix B.4

# Using numpy module without importing it ahead will
# generate an error message like:
# "NameError: name 'np' is not defined"

# Because we are demonstrating the importance of import,
# let's unimport or del numpy.
del numpy

x = np.array([1,2,3])
```

```
NameError                                Traceback (most recent call last)
<ipython-input-4-976cd16bfa8a> in <module>
      7 # Because we are demonstrating the importance of import,
      8 # let's unimport or del numpy.
----> 9 del numpy
     10 
     11 x = np.array([1,2,3])

NameError: name 'numpy' is not defined
```

```
# Code Block Appendix B.5

# Python's indexing convention is to start at zero.
# The first element in an array is indexed by 0.
# The last element in an array is indexed by -1 or its length-1.
# If you try to index after the last element,
# you will get an error like:
# "IndexError: list index out of range"

x = [10,20,30]
print(x[0])
print(x[1])
print(x[2])
print(x[3])
```

```
10
20
30
```

```
IndexError                                Traceback (most recent call last)
<ipython-input-5-1487e342efb9> in <module>
     11 print(x[1])
     12 print(x[2])
----> 13 print(x[3])

IndexError: list index out of range
```

以下代码块演示了我们如何索引数组中的元素。可以使用冒号符号 : 来引用单个元素或一系列值。因此，我们可以访问数组的一个切片并创建一个元素子集。

```
# Code Block Appendix B.6

import numpy as np

print('Working with a one-dimensional numpy array.')
x = np.array([10,20,30,40,50,60,70,80,90,100])
print(x)
print(x[0]) # first element in the array.
print(x[-1]) # last element
print(x[4:8]) # range of elements
print(x[4:]) # everything starting with the fifth element.

print('')

print('Working with a two-dimensional numpy array.')
y = np.array([[11, 12, 13],[21, 22, 23],[31, 32, 33]])
print(y)
print(y[0][2]) # element located at the first row and third column.
print(y[0,2]) # same element as the above.
print(y[1,:]) # second row.
print(y[:,1]) # second column.
```

```
Working with a one-dimensional numpy array.
[ 10  20  30  40  50  60  70  80  90 100]
10
100
[50 60 70 80]
[ 50  60  70  80  90 100]

Working with a two-dimensional numpy array.
[[11 12 13]
 [21 22 23]
 [31 32 33]]
13
13
[21 22 23]
[12 22 32]
```

## 附录 C：绘图

正如本书通篇所演示的，`matplotlib.pyplot` 模块非常适合制作单个或多个图表。让我们简要总结一下创建和管理图表的一些关键步骤。

## 210 ■ 附录

```python
# 代码块 附录 C.1

import numpy as np
import matplotlib.pyplot as plt

t = np.arange(0, 2*np.pi, 0.01)

plt.plot(t, np.sin(t-0.0), color='black', linestyle='solid')
plt.plot(t, np.sin(t+np.pi/2), color='black', linestyle='dotted')

plt.title('单图示例')
plt.legend(('第一条曲线', '第二条曲线'), framealpha=1)
plt.ylabel('y')
plt.xlabel('x')
plt.ylim((-1.1))
plt.yticks((-1, -0.5, 0, 0.5, 1))

plt.savefig('fig_appC_single.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_224_0.png)

如果你想显示多个图形，可以在单个绘图中逐条绘制每条曲线，如上面的代码块所示。或者，你可以使用 `matplotlib.pyplot` 模块中的 `subplots()` 准备一个绘图网格。下面我们将演示如何修改每个子图。

```python
# 代码块 附录 C.2

import numpy as np
import matplotlib.pyplot as plt

fig, ax = plt.subplots(2, 2)

t = np.arange(0, 3*np.pi, 0.01)

ax[0,0].plot(t, np.sin(t-0.0), color='black', linestyle='solid')
ax[0,1].plot(t, np.sin(t-0.0), color='black', linestyle='dotted')
ax[1,0].plot(t, np.sin(t-0.0), color='gray', linestyle='solid')
ax[1,1].plot(t, np.sin(t-0.0), color='gray', linestyle='dotted')

plt.subplots_adjust(left=0.1, right=0.9, top=0.9, bottom=0.1,
                    wspace=0.4, hspace=0.4)

fig.suptitle('多图示例')

ax[0,0].set_xlim((0, 2))
ax[0,1].set_xlim((0, 4))
ax[1,0].set_xlim((0, 6))
ax[1,1].set_xlim((0, 8))

ax[0,0].set_xlabel('x 在 0 到 2 之间')
ax[0,1].set_xlabel('x 在 0 到 4 之间')
ax[1,0].set_xlabel('x 在 0 到 6 之间')
ax[1,1].set_xlabel('x 在 0 到 8 之间')

# 你也可以通过编程方式引用不同的子图。
for i in range(2):
    for j in range(2):
        ax[i,j].set_ylim((-1.2, 1.2))

plt.savefig('fig_appC_subplots.eps')
plt.show()
```

## 212 ■ 附录

多图示例

![](img/d6bd39320b0789a00d3e4ce0012d4483_226_0.png)

## 附录 D：颜色

本书正文中的所有图形均以灰度呈现。然而，在 Python 中为图形增添色彩非常简单。在 `matplotlib.pyplot` 模块中，可选参数 `color` 允许你通过颜色名称或其简称轻松指定颜色。例如，`color='red'` 和 `color='r'` 都会使绘图呈现红色。在接下来的几个代码块中，我们将创建一些彩色图形，这些图形最好在屏幕上查看，而非打印出来。

```python
# 代码块 附录 D.1

import numpy as np
import matplotlib.pyplot as plt

t = np.arange(0, 2*np.pi, 0.01)

plt.plot(t, np.sin(t-0.0), color='black')
plt.plot(t, np.sin(t-0.2), color='k') # black
plt.plot(t, np.sin(t-0.4), color='red')
plt.plot(t, np.sin(t-0.6), color='r') # red
plt.plot(t, np.sin(t-0.8), color='green')
plt.plot(t, np.sin(t-1.0), color='g') # green
plt.plot(t, np.sin(t-1.2), color='blue')
plt.plot(t, np.sin(t-1.4), color='b') # blue
plt.savefig('fig_appD_color1.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_227_0.png)

另一种指定颜色的方法是使用 RGB 值，这是一个对应于红、绿、蓝光强度的三元组。例如，**(1,0,0)** 代表红色，**(1,0,1)** 代表紫色，它是红色和蓝色的等量混合。

```python
# 代码块 附录 D.2

plt.plot(t, np.sin(t-0.0), color=(0,0,0)) # black
plt.plot(t, np.sin(t-0.2), color=(1,0,0)) # red
plt.plot(t, np.sin(t-0.4), color=(0,1,0)) # green
plt.plot(t, np.sin(t-0.6), color=(0,0,1)) # blue
plt.plot(t, np.sin(t-0.8), color=(1,1,0)) # red+green = yellow
plt.plot(t, np.sin(t-1.0), color=(0,1,1)) # green+blue = cyan
plt.plot(t, np.sin(t-1.2), color=(1,0,1)) # red+blue = violet
plt.plot(t, np.sin(t-1.4), color=(1,0,0.5)) # reddish violet
plt.plot(t, np.sin(t-1.6), color=(0.5,0,1)) # bluish violet
plt.savefig('fig_appD_color2.eps')
plt.show()
```

## 214 ■ 附录

![](img/d6bd39320b0789a00d3e4ce0012d4483_228_0.png)

因此，一系列灰度阴影可以用三元组表示：(0,0,0)（黑色）；(0.2,0.2,0.2)（深灰色）；(0.8,0.8,0.8)（浅灰色）；(1,1,1)（白色）。

```python
# 代码块 附录 D.3

plt.plot(t, np.sin(t-0.0), color=(0,0,0)) # black
plt.plot(t, np.sin(t-0.2), color=(0.2,0.2,0.2))
plt.plot(t, np.sin(t-0.4), color=(0.4,0.4,0.4))
plt.plot(t, np.sin(t-0.6), color=(0.6,0.6,0.6))
plt.plot(t, np.sin(t-0.8), color=(0.8,0.8,0.8))
plt.plot(t, np.sin(t-1.0), color=(1,1,1)) # white (not visible)
plt.savefig('fig_appD_color3.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_228_1.png)

类似地，通过平滑地改变 RGB 三元组中红色强度的值，可以创建一系列红色阴影。

```python
# 代码块 附录 D.4

plt.plot(t, np.sin(t-0.0), color=(0.0,0,0))
plt.plot(t, np.sin(t-0.2), color=(0.2,0,0))
plt.plot(t, np.sin(t-0.4), color=(0.4,0,0))
plt.plot(t, np.sin(t-0.6), color=(0.6,0,0))
plt.plot(t, np.sin(t-0.8), color=(0.8,0,0))
plt.plot(t, np.sin(t-1.0), color=(1.0,0,0))
plt.savefig('fig_appD_color4.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_229_0.png)

RGB 三元组中的每个强度值通常表示为一个 8 位数字。由于一个二进制位可以取 0 或 1，一个 2 位数字可以表示四个 (2^2) 不同的值：00、01、10 和 11。一个 3 位数字可以表示八个 (2^3) 不同的值：000、001、010、011、100、101、110、111。同样，一个 8 位数字可以覆盖 256 个不同的值。在我们常用的十进制系统中，这些值从 0 到 255。

在不太熟悉的十六进制系统中，每个数字可以取 16 个不同的符号：0、1、...、8、9、A、B、...、E、F。在这个十六进制系统中，十进制值 11 表示为 B，十进制值 26 表示为 1A。一个 8 位数字（或八位二进制数）可以写成一个两位十六进制数。例如，一个 8 位数字 00000000，等于常规十进制表示法中的 0，可以写成十六进制数 00。一个 8 位数字 10000000，相当于十进制表示法中的 128，在十六进制系统中是 80。

## 216 ■ 附录

11111111 作为二进制数等于十进制的 255 和十六进制的 FF。

你在计算机编程中可能遇到的一种颜色表示法称为十六进制代码，它使用十六进制表示法来表示 RGB 三元组。例如，#FF0080 是 FF、00 和 80 的连接，分别代表十进制的 255、0 和 128。因此，这个十六进制代码等于 (255,0,128)。如果我们使用像前面代码块中那样的归一化编号系统中的 0 到 1 之间的数字，#FF0080 对应于 (1,0,0.5)。下面的代码块演示了如何使用这些不同的颜色代码。

```python
# 代码块 附录 D.5

# 都是黑色
plt.plot(t, np.sin(t-0.0), color=(0,0,0))
plt.plot(t, np.sin(t-0.2), color='#000000')

# 都是灰色
plt.plot(t, np.sin(t-0.4), color=(0.5,0.5,0.5))
plt.plot(t, np.sin(t-0.6), color='#808080')

# 都是红色
plt.plot(t, np.sin(t-0.8), color=(1,0,0))
plt.plot(t, np.sin(t-1.0), color='#FF0000')

plt.savefig('fig_appD_color5.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_230_0.png)

## 附录 E：动画

第 2 章中的碰撞过程可以通过动画很好地可视化。作为热身，让我们创建一个容器内单个气体粒子的草图。我们将用变量 x 和 y 指定粒子的位置，并使用 matplotlib 模块中的 scatter 命令。我们将使用 plot 命令绘制代表墙壁的粗垂直线。为了数学上的简便，我们只考虑一维的、垂直的上下运动。研究以下代码行。尝试修改代码，以便你理解每一行的作用。例如，你能改变墙壁的颜色吗？你能把墙壁加粗吗？你能移动粒子的位置吗？

```python
# 代码块 附录 E.1
import matplotlib.pyplot as plt

# 放置粒子。
x, y = (0.4, 0.5) # 粒子的位置。
plt.scatter(x, y)
plt.text(x+0.05, y-0.05, '粒子位于 (%2.1f, %2.1f)'%(x, y),
         color='red')

# 绘制墙壁，位于 0 和 1 处。
plt.plot((-0.1, 1.1), (0, 0), color='black', linewidth=5)
plt.plot((-0.1, 1.1), (1, 1), color='black', linewidth=5)
plt.xlim((-0.1, 1.1))
plt.ylim((-0.1, 1.1))

plt.axis('off')
plt.savefig('fig_appE_particle_in_box.eps')
plt.show()
```

![](img/d6bd39320b0789a00d3e4ce0012d4483_231_0.png)

以下代码块使用Python模块**matplotlib.animation**制作了一个粒子在两面墙之间移动的动画。该动画例程依赖于先前开发的函数**calculate_position()**，该函数用于追踪粒子在不同时间点的位置。

我们还使用了**plt.subplots()**命令，它返回生成的图形和坐标轴属性（**fig**和**ax**），以便于操作。例如，**ax.cla()**会清除坐标轴上的当前数据点，从而可以为动画的下一帧绘制新的数据点集。

请随意尝试不同的参数来操作代码。例如，你可以改变由变量**x0**、**y0**、**v**表示的粒子的初始位置和速度。

```python
# 代码块附录 E.2

# 动画化位置。
import numpy as np
import matplotlib.animation as animation
from matplotlib import rc
rc('animation', html='jshtml')

def calculate_position(y0, v, ymin=0, ymax=1, dt=0.01,
                       tmin=0, tmax=10, plot=False):
    # ymin 和 ymax 是运动的边界（墙壁）。
    current_v = v
    time_range = np.arange(tmin, tmax, dt)
    y = np.zeros(len(time_range))
    y[0] = y0

    Nbounce = 0
    for i, t in enumerate(time_range[1:]):
        current_y = y[i] + current_v * dt  # 更新位置。
        if current_y <= ymin:
            # 如果粒子撞到底部墙壁。
            current_v = -current_v  # 速度改变符号。
            current_y = ymin + (ymin - current_y)
            Nbounce = Nbounce + 1
        if current_y >= ymax:
            # 如果粒子撞到顶部墙壁。
            current_v = -current_v  # 速度改变符号。
            current_y = ymax - (current_y - ymax)
            Nbounce = Nbounce + 1
        y[i+1] = current_y
    if (plot):
        plt.plot(time_range, y)
        plt.xlabel('Time')
        plt.ylabel('Position')
        plt.savefig('fig_ch2_bounce.eps')
        plt.show()
    return y, time_range, Nbounce

fig, ax = plt.subplots()
x0 = 0.3
y0 = 0.5
v = -0.2
position, _, _ = calculate_position(y0, v, dt=0.5, tmax=20)

def animate(i):
    ax.cla()
    plt.scatter(x0, position[i])
    # 绘制墙壁
    plt.plot((-0.1, 1.1), (0, 0), color='black')
    plt.plot((-0.1, 1.1), (1, 1), color='black')
    plt.xlim((-0.1, 1.1))
    plt.ylim((-0.1, 1.1))
    plt.axis('off')

ani = animation.FuncAnimation(fig, animate,
                             interval=50, frames=len(position),
                             repeat=False)
ani
```

上述代码块将生成一个单个粒子上下移动的动画。在下面的代码块中，我们动画化了$N$个均匀分布的粒子的运动。

```python
# 代码块附录 E.3

# 动画化多个粒子。
# 注意此代码可能需要一些时间来完成。

N = 30
tmin = 0
tmax = 10
dt = 0.1
t = np.arange(tmin, tmax, dt)
pos = np.zeros((N, len(t)))  # 初始化矩阵。
Nbounce = np.zeros(N)

v = np.random.randn(N) * 0.5
y0 = np.random.rand(N)
for i in range(N):
    # pos[i,:] 引用数组 pos 的第 i 行。
    # 即第 i 个粒子在所有时间戳的位置。
    pos[i, :], _, Nbounce[i] = calculate_position(y0[i], v[i], dt=dt,
                                                tmin=tmin, tmax=tmax)

fig, ax = plt.subplots()

def animate_Nparticles(i):
    ax.cla()
    N, frames = pos.shape
    x = np.linspace(0, 1, N)
    for j in range(N):
        plt.scatter(x[j], pos[j, i], color='gray')
    # 绘制墙壁
    plt.plot((-0.1, 1.1), (0, 0), color='black')
    plt.plot((-0.1, 1.1), (1, 1), color='black')
    plt.xlim((-0.1, 1.1))
    plt.ylim((-0.1, 1.1))
    plt.axis('off')

N, frames = pos.shape
ani = animation.FuncAnimation(fig, animate_Nparticles,
                             interval=50, frames=frames,
                             repeat=False)
ani
```

## 220 ■ 附录

## 后记

一位世界著名的物理学家†在谈到热物理学时说：“这是唯一一个我确信在其基本概念的适用框架内永远不会被推翻的、具有普遍内容的物理理论。”确实，热物理学的概念和框架正被用于研究诸如黑洞、通信、计算、生物现象、人工智能以及现实本质（“it from bit”）等广泛的主题。我们很享受撰写这本书的过程，并希望读者也能喜欢我们对热物理学的呈现。

†参见马丁·克莱因在《科学》第157卷，第3788期（1967年）上的文章“爱因斯坦思想中的热力学”。

![](img/d6bd39320b0789a00d3e4ce0012d4483_236_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 索引

- 绝热过程, 57
- 理想气体的平均动能, 22, 110
- 玻尔兹曼分布, 76
- 布朗运动, 183
- 卡诺循环, 64
- 化学势, 139
- 共轭变量, 138
- 固体的德拜模型, 180
- 简并度, 94, 100
- 稀薄气体极限, 117
- 固体的爱因斯坦模型, 177
- 焓, 140
- 熵弹性, 190
- 熵, 123
- 能量均分定理, 175
- 热力学基本定律, 125
- 吉布斯自由能, 140
- 梯度下降, 195
- 亥姆霍兹自由能, 140
- 理想气体定律, 13
- 等压过程, 57
- 等容过程, 57
- 等温过程, 57
- 气体动理论, 13
- 拉格朗日乘数法, 90
- 杜隆-珀蒂定律, 179
- 麦克斯韦关系, 144
- 麦克斯韦-玻尔兹曼分布, 52
- 迈耶方程, 62
- 能斯特方程, 162
- 配分函数, 105
- 概率密度函数, 50
- 随机游走, 183
- 萨克尔-特罗德方程, 134
- 薛定谔方程, 97
- 简谐振子, 172
- 比热, 62, 169
- 斯特林近似, 90
- 温度, 26, 126
- 热力学势, 138