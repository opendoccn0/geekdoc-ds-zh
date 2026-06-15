

# 科学可视化：Python + Matplotlib

Nicolas P. Rougier

**引用本版本：**

> Nicolas P. Rougier. Scientific Visualization: Python + Matplotlib. Nicolas P. Rougier. , 2021, 978-2-9579901-0-8. hal-03427242

**HAL Id: hal-03427242**

**https://inria.hal.science/hal-03427242**

提交于 2021年11月13日

**HAL** 是一个跨学科的开放获取档案库，用于存放和传播科学研究文献，无论其是否已发表。这些文献可能来自法国或国外的教学与研究机构，或来自公共或私营研究中心。

L'archive ouverte pluridisciplinaire **HAL**, est destinée au dépôt et à la diffusion de documents scientifiques de niveau recherche, publiés ou non, émanant des établissements d'enseignement et de recherche français ou étrangers, des laboratoires publics ou privés.

根据知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议分发

## 科学 Python 第二卷

### 科学可视化

### PYTHON & MATPLOTLIB

NICOLAS P. ROUGIER

SCIENTIFIC VISUALISATION, PYTHON & MATPLOTLIB

版权所有 © 2021 Nicolas P. Rougier。保留部分权利。

本卷根据知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议授权，允许在任何媒介或格式中使用、共享、改编、分发和复制，只要您向原始作者和来源提供适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了更改。您不得将材料用于商业目的。如果您对材料进行混音、转换或基于其进行构建，则必须在与原始材料相同的许可下分发您的贡献。要了解更多信息，请访问 creativecommons.org。

第一版：2021年11月。
ISBN 978-2-9579901-0-8

本书使用 *Roboto*、*Source Serif Pro* 和 *Source Code Pro* 字体排版。它使用 reStructuredText 编写，通过 docutils 转换为 LaTeX，并使用 XeLaTeX 导出为便携式文档格式。

印刷：
1 2 3 4 5 6 7 8 9 10

### 科学可视化

Python & Matplotlib

NICOLAS P. ROUGIER

SCIENTIFIC PYTHON – VOLUME II

ii

谨以此书纪念 **John D. Hunter** (1968 — 2012)，Matplotlib 库的创建者，以及 **Maxim Shemanarev** (1966 — 2013)，antigrain geometry 库的创建者。两位才华横溢的智者，我们深切怀念。

### 目录

- 前言 ix
- 致谢 xiii
- 引言 xvii

## I 基础

1. 图形剖析 3
2. 坐标系 19
3. 刻度与投影 33
4. 排版要素 45
5. 色彩入门 55

## II 图形设计

6. 十条简单规则 71
7. 掌握默认设置 85
8. 尺寸、纵横比与布局 95
9. 装饰 109

## III 高级概念

10. 动画 121
11. 走进三维 135
12. 架构与优化 149
13. 图形库 159

## IV 展示

- 带阴影的填充等高线 177
- 域着色 179
- 埃舍尔式投影 181
- 自组织映射 183
- 瀑布图 185
- 流线图 187
- 曼德博集合 189
- 递归泰森多边形 191
- 三维高度图 193
- 泰森多边形马赛克 195
- 文本阴影 197
- 文本螺旋 199

## V 结论

## VI 附录

- A 外部资源 207
- B 快速参考 211
- 参考文献 221

### 目录

### 前言

### 关于作者

Nicolas P. Rougier 是法国波尔多的一名全职计算认知神经科学研究员。他在 Inria（法国国家信息与自动化研究所）和神经退行性疾病研究所进行研究，利用大脑的计算模型以及分布式、数值和自适应计算（即人工神经网络和机器学习）来研究决策、学习和认知。他的研究旨在为哲学领域关于心身问题的研究提供滋养，为医学领域解释大脑的正常和病理功能提供依据，并为数字科学领域提供替代计算范式。除了神经科学和哲学，他还对开放和可重复科学（他与 Konrad Hinsen 共同创立了 ReScience C，与 Etienne Roesch 共同创立了 ReScience X）、科学可视化（他创建了 glumpy，共同创建了 VisPy）、科学传播（例如 The Conversation）和计算机图形学（特别是数字排版）感兴趣。

Nicolas P. Rougier 使用 Python 已有 20 多年，使用 Matplotlib 已有 15 年多，用于神经科学建模、机器学习和高级可视化。Nicolas P. Rougier 是多个在线资源和教程的作者，他在波尔多大学以及世界各地的各种会议和学校教授 Python、NumPy 和科学可视化。

### 关于本书

这本开放获取书籍使用 reStructuredText 编写，通过 docutils 转换为 LaTeX，并使用 XeLaTeX 导出为便携式文档格式。源代码可在 github.com/rougier/python-scientific-visualisation 获取

### 如何贡献

如果您想为本书做出贡献，您可以：

- 审阅章节并提出改进建议
- 报告问题并纠正我的英语
- 在 GitHub 上为项目加星并购买印刷版书籍

### 前提条件

本书不是 Python 入门指南，您应该具备中级 Python 水平，最好还有初级 NumPy 水平。如果不符合，请查看参考文献中的精选资源列表。

### 约定

我们将使用常规的命名约定。除非明确说明，每个脚本都应导入 NumPy、SciPy 和 Matplotlib，如下所示：

```python
import scipy
import numpy as np
import matplotlib.pyplot as plt
```

我们将使用（截至撰写时，2019年6月）各软件包的最新版本：

```python
>>> import sys; print(sys.version)
3.7.4 (default, Jul  9 2019, 18:13:23)
[Clang 10.0.1 (clang-1001.0.46.4)]
>>> import numpy; print(numpy.__version__)
1.16.4
>>> import scipy; print(scipy.__version__)
1.3.0
>>> import matplotlib; print(matplotlib.__version__)
3.1.0
```

### 许可证

本卷根据知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议授权，允许在任何媒介或格式中使用、共享、改编、分发和复制，只要您向原始作者和来源提供适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了更改。您不得将材料用于商业目的。如果您对材料进行混音、转换或基于其进行构建，则必须在与原始材料相同的许可下分发您的贡献。要了解更多信息，请访问 [creativecommons.org](https://creativecommons.org)。

除非另有说明，所有图形均根据知识共享署名 4.0 国际许可协议授权，所有代码均根据 BSD 2 条款许可协议授权。

### 致谢

我要感谢所有赞助商和支持者的巨大贡献、评论和问题，这些帮助改进了本书和相关代码。在写书时，有这些人在你身边真是太棒了。

### 赞助商（无特定顺序）

- Scott Lasley (@selasley)
- Steven Armour (@GProtoZeroW)
- Daniel Gomez (@dangom)
- Nathan Howell (@neh)
- Aymen-lng (@Aymen-lng)
- Paniterka (@paniterka)
- t. m. k. (@teehemkay)
- Alberto Mario Ceballos-Arroyo (@alceballosa)
- Panagiotis Simakis (@sp1thas)
- Anton Emelyanov (@emertonymc)
- Florent Langenfeld (@FloLangenfeld)
- Andrei Berceanu (@berceanu)
- Robin Mattheussen (@romatthe)
- Robert Crim (@ottbot)
- Jonas Bernoulli (@tarsius)

### 支持者（无特定顺序）

- Andrew (@ahuang11)
- Alister Burt (@alisterburt)
- @argapost
- @artinus
- Avihay Bar (@avihaybar)
- Georgios Bakirtzis (@bakirtzisg)
- @BCMarquez
- Behrooz Bashokooh (@BehroozBashokooh)
- Bill Little (@bjlittle)
- Benjamin Morgan (@bjmorgan)
- Sébastien Boisgérault (@boisgera)
- Brandon Rohrer (@brohrer)
- Brian Hamilton (@bsxfun)
- Christopher Anderson (@chrisLanderson)
- Chris Short (@ChristopherShort)
- @ciscostud
- Chris Morgan (@cmorgan)
- Onuralp (@cx0)
- Jochen Schröder (@cycomanic)
- David Ignacio Cortes (@davidcortesortuno)
- Danylo Malyuta (@dmalyuta)
- @earlev4
- Eitan Lees (@eitanlees)
- Javier González Monge (@Enterpr1xe)
- Folgert Karsdorp (@fbkarsdorp)
- Federico Vaggi (@FedericoV)
- Francisco (@fpozon)
- Giovanni d'Ario (@gdario)
- Georg Wille (@georgwille)
- Luciano Gerber (@gerberl)
- Jeff Borisch (@horshacktest)
- @imsalte
- @jafvert
- Jonathan Whitmore (@jbwhit)
- Julien Hillairet (@jhillairet)
- Joseph Szymborski (@jszym)
- @ltosti
- Matthieu Leroy (@m-leroy)
- Markus Degen (@MarkusDegen)
- Michael Dick (@midick)
- Niru Maheswaranathan (@nirum)

### 致谢

- @ofrighil
- @oszaar
- @paulgoulain
- Paul Nakroshis (@paulnakroshis)
- @qsandi
- Rik Huygen (@rhuygen)
- Rich Teague (@richteague)
- Rocco Meli (@RMeli)
- @s7oneghos7
- Sébastien Le Maguer (@seblemaguer)
- Andrew Slabko (@slabko)
- wonjun (@sleepyeye)
- Serge Toropov (@sombr)
- @samdani-1729
- Shen Zhou (@szsdk)
- Thomas Lentali (@tlentali)
- VO-PY (@VO-PY)
- Xavier Olive (@xoolive)
- Izaak "Zaak" Beekman (@zbeekman)
- zguo (@zguoch)
- Zhang Zhou (@zznature)

特别感谢 **Eitan Lees**，他审阅了多个章节以修正我拙劣的英文。所有剩余的拼写错误都由我本人负责。我还要感谢 **Sébastien Boisgérault**，他在自动化构建过程中给予了我极大的帮助（嗯，实际上，他搭建了所有环境）。

### 引言

Python 科学可视化领域非常庞大（见图 1）。它由无数工具组成，从最通用和广泛使用的，到更专业和小众的。其中一些工具基于社区开发，而另一些则由公司开发。有些是专门为 Web 制作的，有些仅用于桌面端，有些处理 3D 和大数据，而另一些则追求完美的 2D 渲染。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_19_0.png)

**图 1**
2018 年 Python 科学可视化领域概览（非详尽）。改编自 Jake Vanderplas 的原始想法。**来源：** github.com/rougier/python-visualization-landscape

面对如此众多的选择，找到最适合您需求的包可能很困难，仅仅是因为您可能甚至不知道这个或那个包的存在。为了帮助您做出选择，您可以先问自己几个问题：

- 您的目标是桌面端还是 Web 渲染？
- 您需要复杂的 3D 渲染吗？
- 您需要出版级质量吗？
- 您有非常大的数据集吗？
- 是否有活跃的社区？
- 是否有文档和教程？

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_20_0.png)

**图 2**
Matplotlib 最初由 John D. Hunter 编写，第一个公开版本于 2003 年发布。在 John Hunter 于 2012 年 8 月去世前不久，Michael Droettboom 被任命为 matplotlib 的首席开发者，Thomas Caswell 于 2014 年加入，他现在（2021 年）是首席开发者。最新版本是 3.4（撰写本文时），仅支持 Python 3，而 2.2 版本是长期支持版本，兼容 Python 2 和 Python 3。**来源：** introduction/matplotlib-timeline.py。

根据您的答案，您可能能够决定使用哪个包并投入一些时间学习它。例如，如果您需要在浏览器中进行交互式可视化并与 jupyter 无缝集成，bokeh 可能是一个答案。如果您有非常大的数据集并且需要在桌面端进行 3D 可视化，vispy 或 mayavi 可能是一个选择。如果您对一个非常直观的工具感兴趣，可以快速构建漂亮的图形，那么 seaborn 和 altair 是您的好帮手。然而，如果您在地球科学领域工作，那么您不能忽视 cartopy，等等。我无法列出所有工具，而且我确信在本章撰写完成到本书实际出版之间，新的可视化库将会被创建。一个很好的信息来源是 pyviz 网站（Python 数据可视化工具），它提供了大量指引，并有一个活跃包（相对于休眠包）的最新列表。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_21_0.png)

**图 3**
位于超巨椭圆星系 M87 核心的超大质量黑洞，其质量约为太阳的 70 亿倍，如事件视界望远镜（2019 年 4 月 10 日）发布的第一张图像所示。**来源：** Wikipedia

在这个领域中，Matplotlib 占有非常特殊的地位。它最初由 John D. Hunter 于 2003 年创建，目的是可视化皮层电图数据。以下是 2003 年 5 月 23 日发布在 Python 邮件列表上的官方公告¹。

> Matplotlib
>
> Matplotlib 是一个用于 python 和 pygtk 的纯 python 绘图包。我的目标是让高质量、出版级质量的绘图在 python 中变得容易，并使用 matlab 用户熟悉的语法。matplotlib 还很年轻，要实现这个目标还有几件事需要完成。但它已经足够好，可以制作出漂亮、简单的图表。
>
> # 要求
>
> python 2.2, GTK2, pygtk-1.99.x, 和 Numeric。
>
> # 下载
>
> 请访问主页 - nitace.bsd.uchicago.edu:8080/matplotlib
>
> 以下是 matplotlib 试图做好的一些事情
>
> * 允许轻松浏览大型数据集。右键单击图形窗口以调出导航工具栏，用于平移和缩放 x 和 y 轴。这需要滚轮鼠标。将滚轮鼠标放在导航按钮上并滚动。
> * 通过利用 Numeric 裁剪来高效处理非常大的数据集。我曾在 EEG 绘图应用中使用过 matplotlib，该应用有 128 个通道和几分钟的数据，采样率为 400Hz，例如，绘制维度为 120,000 x 128 的矩阵。
> * 智能地选择刻度线和标签
> * 让简单的事情变得简单（子图、线型、颜色）
> * 让困难的事情成为可能（用于完全控制的面向对象接口）
>
> Matplotlib 是一个类库，可用于在 pygtk 应用程序中制作图表。但有一个 matlab 函数兼容性接口，例如，你可以这样使用：
>
> ```
> from matplotlib.matlab import plot, subplot, show, gca
> ```
>
> 示例脚本和截图可在 http://nitace.bsd.uchicago.edu:8080/matplotlib 获取
>
> John Hunter

¹非常感谢 Anthony Lee 为我指出了这个存档。

最初的目标是取代流行的 Matlab 图形引擎并支持不同平台，实现高质量的栅格和矢量输出，提供对数学表达式的支持，并能够从 shell 交互式地工作。第一个官方版本于 2003 年发布（见图 2），15 年多后，最初的目标保持不变，尽管它们已经得到了进一步的发展和完善。如今，Matplotlib 库已成为 Python 科学可视化的*事实标准*。例如，它已被用于展示有史以来第一张黑洞照片（见图 3）并说明引力波的存在。Matplotlib 既是一个通用又强大的库，允许您设计非常高质量的图形，适合科学出版。它提供了简单直观的接口（pyplot）以及面向对象的架构，允许您调整图形中的任何内容。请注意，它也可以用作常规图形库来设计非科学图形，正如我们将在本书中看到的那样。例如，Matplotlib 时间线图（见图 2）仅由一条带标记的线和一些带样式的注释组成。

本书分为 4 个部分。第一部分考虑 Matplotlib 库的基本原理。这包括回顾构成图形的不同部分、不同的坐标系、可用的比例尺和投影，我们还将介绍一些与排版和颜色相关的概念。第二部分专门介绍图形的实际设计。在介绍了一些生成更好图形的简单规则之后，我们将继续解释 Matplotlib 的默认设置和样式系统，然后深入探讨图形布局组织。接着，我们将探索可用的不同类型的绘图，并了解如何用不同的元素装饰图形。第三部分专门介绍更高级的概念，即 3D 图形、优化、动画和工具包。最后，第四部分也是最后一部分，是案例展示及其分析的集合。

## I 基础

### 1 图形剖析

一个 matplotlib 图形由一系列元素层级组成，当它们组合在一起时，就形成了如图 1.1 所示的实际图形。大多数情况下，这些元素不是由用户显式创建的，而是从各种绘图命令的处理中派生出来的。让我们考虑一下我们可以编写的最简单的 matplotlib 脚本：

```
plt.plot(range(10))
plt.show()
```

为了显示结果，matplotlib 需要创建图 1.1 中显示的大部分元素。确切的列表取决于您的默认设置（见第 7 章），但最基本的是创建一个 Figure，它是所有绘图元素的顶层容器；一个 Axes，它包含大部分图形元素以及您实际的绘图（本例中是一条线）。不指定所有内容的可能性可能很方便，但同时，它也限制了您的选择，因为缺失的元素会使用默认值自动创建。例如，在前面的示例中，您无法控制初始图形大小，因为它是在创建过程中隐式选择的。如果您想更改图形大小或坐标轴纵横比，您需要更明确地指定：

```
fig = plt.figure(figsize=(6,6))
ax = plt.subplot(aspect=1)
ax.plot(range(10))
plt.show()
```

在许多情况下，可以使用 subplots 方法进一步简化。

```
fig, ax = plt.subplots(figsize=(6,6),
                      subplot_kw={"aspect":1})
ax.plot(range(10))
```

#### 图的解剖

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_28_0.png)

图 1.1
一个 matplotlib 图由多个元素的层级结构组成，这些元素组合在一起构成了实际的图形（来源：anatomy/anatomy.py）。

```python
plt.show()
```

#### 元素

你可能在前面的例子中注意到，`plot` 命令是附加到 `ax` 而不是 `plt` 上的。使用 `plt.plot` 实际上是告诉 matplotlib 我们想在当前坐标轴上绘图，即最后创建的坐标轴，无论是隐式还是显式创建的。无需提醒，正如 Tim Peters 在《Python 之禅》（`import this`）中所解释的，*显式优于隐式*。因此，当你有选择时，最好明确指定你想要做什么。因此，了解图的不同元素是什么很重要。

**Figure（图形）**：图形最重要的元素是图形本身。当你调用 `figure` 方法时创建它，我们已经看到你可以指定其大小，但你也可以指定背景颜色（`facecolor`）以及标题（`suptitle`）。重要的是要知道，当你保存图形时，背景颜色不会被使用，因为 `savefig` 函数也有一个 `facecolor` 参数（默认为白色），它会覆盖你的图形背景颜色。如果你不想要任何背景，可以在保存图形时指定 `transparent=True`。

**Axes（坐标轴）**：这是第二重要的元素，对应于你的数据将被渲染的实际区域。它也被称为子图。每个图形可以有一个到多个坐标轴，每个坐标轴通常被四条边（左、上、右和下）包围，这些边被称为 **spines（脊线）**。每条脊线都可以用主要和次要的 **ticks（刻度）**（可以指向内或外）、**tick labels（刻度标签）** 和一个 **label（标签）** 来装饰。默认情况下，matplotlib 只装饰左侧和底部的脊线。

**Axis（轴）**：装饰过的脊线被称为轴。水平的是 **xaxis（x轴）**，垂直的是 **yaxis（y轴）**。每个轴都由一条脊线、主要和次要刻度、主要和次要刻度标签以及一个轴标签组成。

**Spines（脊线）**：脊线是连接 **axis（轴）** 刻度线并标记数据区域边界的线条。它们可以放置在任意位置，并且可以是可见或不可见的。

**Artist（艺术家）**：图形上的所有内容，包括 Figure、Axes 和 Axis 对象，都是艺术家。这包括 Text 对象、Line2D 对象、collection 对象、Patch 对象。当图形被渲染时，所有的艺术家都会被绘制到画布上。一个给定的艺术家只能在一个 Axes 中。

#### 图形基元

一个绘图，无论其性质如何，都是由 patches（补丁）、lines（线条）和 texts（文本）组成的。补丁可以非常小（例如标记）或非常大（例如条形图），并且有各种形状（圆形、矩形、多边形等）。线条可以非常小和细（例如刻度）或非常粗（例如阴影线）。文本可以使用系统上任何可用的字体，也可以使用 latex 引擎来渲染数学公式。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_30_0.png)

图 1.2
所有的图形基元（即艺术家）都可以被访问和修改。在上图中，我们修改了 X 轴刻度标签的粗细（来源：anatomy/bold-ticklabel.py）。

每个这些图形基元还有许多其他属性，例如颜色（facecolor 和 edgecolor）、透明度（从 0 到 1）、图案（例如虚线）、样式（例如端点样式）、特殊效果（例如阴影或轮廓）、抗锯齿（True 或 False）等。大多数时候，你不会直接操作这些基元。相反，你调用使用这些基元集合来构建渲染的方法。例如，当你向图形添加一个新的 Axes 时，matplotlib 会为脊线和刻度构建一个线段集合，并为刻度标签和轴标签添加一个标签集合。尽管这对你来说是完全透明的，但你仍然可以在必要时单独访问这些元素。例如，要使 X 轴刻度加粗，我们可以这样写：

```python
fig, ax = plt.subplots(figsize=(5,2))
for label in ax.get_xaxis().get_ticklabels():
    label.set_fontweight("bold")
plt.show()
```

任何基元的一个重要属性是 `zorder` 属性，它表示基元的虚拟深度，如图 1.3 所示。这个 zorder 值用于在渲染之前将基元从最低到最高排序。这允许控制什么在什么后面。大多数艺术家都有一个默认的 zorder 值，以便事物被正确渲染。例如，脊线、刻度和刻度标签通常位于你的实际绘图的*后面*。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_31_0.png)

#### 后端

后端是负责实际绘制的渲染器和可选的用户界面的组合，用户界面允许与图形交互。到目前为止，我们一直使用默认的渲染器和界面，当调用 `plt.show()` 方法时会显示一个窗口。要了解你的默认后端是什么，你可以输入：

```python
import matplotlib
print(matplotlib.get_backend())
```

在我的情况下，默认后端是 `MacOSX`，但你的可能不同。如果你想测试替代后端，你可以输入：

```python
import matplotlib
matplotlib.use("xxx")
```

如果你将 `xxx` 替换为下面表 1.1 中的渲染器，你将得到一个非交互式图形，即一个不能在屏幕上显示而只能保存在磁盘上的图形。

**表 1.1**
可用的 matplotlib 渲染器。

| 渲染器 | 类型 | 文件类型 |
| :--- | :--- | :--- |
| Agg | 光栅 | 可移植网络图形 (PNG) |
| PS | 矢量 | Postscript (PS) |
| PDF | 矢量 | 可移植文档格式 (PDF) |
| SVG | 矢量 | 可缩放矢量图形 (SVG) |
| Cairo | 光栅 / 矢量 | PNG / PDF / SVG |

**表 1.2**
可用的 matplotlib 接口。

| 接口 | 渲染器 | 依赖项 |
| :--- | :--- | :--- |
| GTK3 | Agg 或 Cairo | PyGObject & Pycairo |
| Qt4 | Agg | PyQt4 |
| Qt5 | Agg | PyQt5 |
| Tk | Agg | TkInter |
| Wx | Agg | wxPython |
| MacOSX | — | OSX (显然) |
| Web | Agg | 浏览器 |

规范的渲染器是 Agg，它使用 `Anti-Grain Geometry C++ library` 来生成图形的光栅图像（参见图 1.4 了解光栅和矢量之间的区别）。请注意，即使你选择光栅渲染器，你仍然可以将图形保存为矢量格式，反之亦然。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_33_0.png)

**图 1.4** 光栅图形和矢量图形的缩放效果（来源：anatomy/raster-vector.py）。

如果你想与图形进行一些交互，你必须将一个可用的接口（见表 1.2）与一个渲染器结合使用。例如 `GTK3Cairo` 或 `WebAgg`。

例如，要在浏览器中进行渲染，你可以这样写：

```python
import matplotlib
matplotlib.use('webagg')
import matplotlib.pyplot as plt
plt.show()
```

> **警告。** `use` 函数必须在导入 `pyplot` 之前调用。

一旦你选择了一个交互式后端，你可以决定在交互模式下生成图形（图形在每个 matplotlib 命令后更新）：

```python
plt.ion()              # 交互模式开启
plt.plot([1,2,3])      # 绘图显示
plt.xlabel("X Axis")   # 标签更新
plt.ioff()             # 交互模式关闭
```

如果你想了解更多关于后端的信息，你可以查看 matplotlib 网站上的入门教程。

在 OSX 和 iterm2 终端下，一个有趣的后端是 imgcat 后端，它允许直接在终端内渲染图形，模拟一种 jupyter notebook，如图 1.5 所示。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_34_0.png)

图 1.5
Matplotlib imgcat 后端（来源：anatomy/imgcat.py）。

```python
import numpy as np
import matplotlib
matplotlib.use("module://imgcat")
import matplotlib.pyplot as plt

fig = plt.figure(figsize=(8,4), frameon=False)
ax = plt.subplot(2,1,1)
X = np.linspace(0, 4*2*np.pi, 500)
line, = ax.plot(X, np.cos(X))
ax = plt.subplot(2,1,2)
X = np.linspace(0, 4*2*np.pi, 500)
line, = ax.plot(X, np.sin(X))
plt.tight_layout()
plt.show()
```

对于其他终端，你可能需要使用 `sixel` 后端，它可能与 xterm 一起工作（未测试）。

#### 尺寸与分辨率

在本章的第一个例子中，我们指定了一个图形大小为 `(6,6)`，对应于 6 英寸（宽）乘 6 英寸（高），使用默认的 dpi（每英寸点数）为 100。当在屏幕上显示时，点对应于像素，我们可以立即推断出图形大小（即不带工具栏的窗口大小）将正好是 600×600 像素。如果你将图形保存为位图格式，如 png（可移植网络图形），情况也是如此：

```python
fig = plt.figure(figsize=(6,6))
plt.savefig("output.png")
```

如果我们使用 `ImageMagick` 图形套件中的 `identify` 命令来查询生成的图像，我们会得到：

```
$ identify output.png
Image: output.png
  Format: PNG (Portable Network Graphics)
  Mime type: image/png
  Class: DirectClass
  Geometry: 600x600+0+0
  Resolution: 39.37x39.37
  Print size: 15.24x15.24
  Units: PixelsPerCentimeter
  Colorspace: sRGB
  ...
```

这证实了图像的几何尺寸是 600×600，而分辨率是## 39.37 ppc（每厘米像素数）对应于 39.37*2.54 ≈ 100 dpi（每英寸点数）。如果你要在文档中包含此图像并保持相同的 dpi，你需要将图像尺寸设置为 15.24 厘米 × 15.24 厘米。如果你在文档中缩小图像尺寸，比如缩小 3 倍，在这种情况下，图像的 dpi 会机械地增加到 300。对于科学文章，出版商通常要求图像的 dpi 在 300 到 600 之间。因此，为了正确处理，最好了解图像插入文档后的实际物理尺寸。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_36_0.png)

**图 1.6**
在 matplotlib 中渲染并使用不同 dpi（50、100、300 和 600）保存的文本（来源：anatomy/figure-dpi.py）。

为了更具体地说明，让我们考虑这本书，其格式为 A5（148×210 毫米）。左右边距各为 20 毫米，图像通常使用整个文本宽度显示。这意味着图像的物理宽度正好是 108 毫米，或约 4.25 英寸。如果我们使用推荐的 600 dpi，最终宽度将达到 2550 像素，这可能超出屏幕分辨率，因此不太方便。相反，我们可以在屏幕上显示图形时使用默认的 matplotlib dpi（100），仅在保存时使用不同的更高 dpi：

```python
def figure(dpi):
    fig = plt.figure(figsize=(4.25,.2))
    ax = plt.subplot(1,1,1)
    text = "Text rendered at 10pt using %d dpi" % dpi
    ax.text(0.5, 0.5, text, ha="center", va="center",
            fontname="Source Serif Pro",
            fontsize=10, fontweight="light")
    plt.savefig("figure-dpi-%03d.png" % dpi, dpi=dpi)

figure(50), figure(100), figure(300), figure(600)
```

图 1.6 显示了不同 dpi 的输出。只有 600 dpi 的输出是可接受的。请注意，如果可能，最好将结果保存为 PDF（便携式文档格式），因为它是一种矢量格式，可以完美适应任何分辨率。但是，即使你将图形保存为矢量格式，你仍然需要为无法矢量化的图形元素（例如图像）指定 dpi。

最后，你可能注意到图 1.6 中的字体大小与你当前阅读的文本字体大小相同。这并非偶然，因为这个 Latex 文档使用 10 点字体大小，而 matplotlib 图形也使用 10 点字体大小。但一个点到底是什么？在 Latex 中，一个点（pt）对应于 1/72.27 英寸，而在 matplotlib 中对应于 1/72 英寸。

为了帮助你可视化图形的精确尺寸，可以向图形添加标尺，以显示当前图形尺寸，如图 1.7 所示。如果你手动调整图形大小，你会看到图形的实际尺寸发生变化，而如果你只更改 dpi，尺寸将保持不变。用法非常简单：

```python
import ruler
import numpy as np
import matplotlib.pyplot as plt

fig,ax = plt.subplots()
ruler = ruler.Ruler(fig)
plt.show()
```

#### 练习

现在是时候尝试做一些简单的练习，汇集我们目前所学的所有概念（包括查找相关文档）。

**练习 1** 尝试生成一个具有给定（且精确）像素尺寸（例如 512x512 像素）的图形。你将如何指定尺寸并保存图形？

**练习 2** 目标是制作图 1.9，该图显示双轴，一个以英寸为单位，另一个以厘米为单位。难点在于我们希望厘米和英寸在打印时物理上正确。这需要一些简单的计算来找到正确的尺寸，以及一些试验和错误来制作实际图形。不要太关注所有细节，关键是正确设置尺寸。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_38_0.png)

图 1.7 交互式标尺（anatomy/ruler.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_38_1.png)

图 1.8 使用精确图像尺寸的像素字体文本（anatomy/pixel-font.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_38_2.png)

图 1.9 英寸/厘米转换（解决方案：anatomy/inch-cm.py）。

### 练习 3

在这里，我们将尝试重现图 1.10。如果你看这个图形，你会意识到每条曲线都部分覆盖了其他曲线，因此为每条曲线设置适当的 zorder 非常重要，这样渲染将独立于绘制顺序。对于实际的曲线，你可以从以下代码开始：

```python
def curve():
    n = np.random.randint(1,5)
    centers = np.random.normal(0.0,1.0,n)
    widths = np.random.uniform(5.0,50.0,n)
    widths = 10*widths/widths.sum()
    scales = np.random.uniform(0.1,1.0,n)
    scales /= scales.sum()
    X = np.zeros(500)
    x = np.linspace(-3,3,len(X))
    for center, width, scale in zip(centers, widths, scales):
        X = X + scale*np.exp(- (x-center)*(x-center)*width)
    return X
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_40_0.png)

图 1.10
部分相互覆盖的多个绘图（解决方案：anatomy/zorder-plots.py）。

### 2 坐标系

在任何 matplotlib 图形中，至少有两个不同的坐标系同时存在。一个与图形（FC）相关，而其他与每个单独的绘图（DC）相关。每个坐标系都以归一化（NxC）或原生版本（xC）存在，如图 2.1 和 2.2 所示。为了将坐标从一个系统转换到另一个系统，matplotlib 提供了一组 `transform` 函数：

```python
fig = plt.figure(figsize=(6, 5), dpi=100)
ax = fig.add_subplot(1, 1, 1)
ax.set_xlim(0,360), ax.set_ylim(-1,1)

#### FC : Figure coordinates (pixels)
#### NFC : Normalized figure coordinates (0 -> 1)
#### DC : Data coordinates (data units)
#### NDC : Normalized data coordinates (0 -> 1)

DC_to_FC = ax.transData.transform
FC_to_DC = ax.transData.inverted().transform

NDC_to_FC = ax.transAxes.transform
FC_to_NDC = ax.transAxes.inverted().transform

NFC_to_FC = fig.transFigure.transform
FC_to_NFC = fig.transFigure.inverted().transform
```

让我们在一些特定点（角点）上测试这些函数：

```python
#### Top right corner in normalized figure coordinates
print(NFC_to_FC([1,1]))  # (600,500)

#### Top right corner in normalized data coordinates
print(NDC_to_FC([1,1]))  # (540,440)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_44_0.png)

图 2.1
使用笛卡尔投影的图形中共存的坐标系。**FC**：图形坐标，**NFC** 归一化图形坐标，**DC**：数据坐标，**NDC**：归一化数据坐标。

```python
#### Top right corner in data coordinates
print(DC_to_FC([360,1])) # (540,440)
```

由于我们也有反函数，我们可以创建自己的变换。例如，从原生数据坐标（DC）到归一化数据坐标（NDC）：

```python
#### Native data to normalized data coordinates
DC_to_NDC = lambda x: FC_to_NDC(DC_to_FC(x))
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_45_0.png)

图 2.2
使用极坐标投影的图形中共存的坐标系。FC：图形坐标，NFC 归一化图形坐标，DC：数据坐标，NDC：归一化数据坐标。

```python
#### Bottom left corner in data coordinates
print(DC_to_NDC([0, -1]))  # (0.0, 0.0)

#### Center in data coordinates
print(DC_to_NDC([180,0]))  # (0.5, 0.5)

#### Top right corner in data coordinates
print(DC_to_NDC([360,1]))  # (1.0, 1.0)
```

使用笛卡尔投影时，归一化和原生数据坐标之间的对应关系相当清晰。对于其他类型的投影，即使看起来不那么明显，工作原理也相同。例如，让我们考虑一个极坐标投影，我们想绘制外部轴边框。在归一化数据坐标中，我们知道四个角的坐标，即 (0,0)、(1,0)、(1,1) 和 (0,1)。然后我们可以将这些归一化数据坐标转换回原生数据坐标并绘制边框。然而，还有一个额外的困难，因为这些坐标超出了轴限制，我们需要告诉 matplotlib 使用 `clip_on` 参数忽略限制。

```python
fig = plt.figure(figsize=(5, 5), dpi=100)
ax = fig.add_subplot(1, 1, 1, projection='polar')

FC_to_DC = ax.transData.inverted().transform
NDC_to_FC = ax.transAxes.transform
NDC_to_DC = lambda x: FC_to_DC(NDC_to_FC(x))
P = NDC_to_DC([[0,0], [1,0], [1,1], [0,1], [0,0]])

plt.plot(P[:,0], P[:,1], clip_on=False, zorder=-10,
         color="k", linewidth=1.0, linestyle="--", )
plt.scatter(P[:-1,0], P[:-1,1],
            clip_on=False, facecolor="w", edgecolor="k")
plt.show()
```

结果如图 2.3 所示。

然而，大多数时候，你不需要显式使用这些变换函数，而是隐式使用。例如，考虑你想在特定绘图上添加一些文本的情况。为此，你需要使用 `text` 函数并指定要写入的内容（当然）以及要显示文本的坐标。问题（对于 matplotlib）是如何考虑这些坐标？它们是以数据坐标表示的吗？归一化数据坐标？归一化图形坐标？默认是认为它们以数据坐标表示。因此，如果你想使用不同的系统，你需要在调用函数时显式指定 `transform`。例如，假设我们想在右下角添加一个字母。我们可以写：

```python
fig = plt.figure(figsize=(6, 5), dpi=100)
ax = fig.add_subplot(1, 1, 1)

ax.text(0.1, 0.1, "A", transform=ax.transAxes)
```

#### 2.3 坐标变换

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_47_0.png)

**图 2.3**
在极坐标投影中，使用从归一化数据坐标到数据坐标的变换来定义坐标轴边界（coordinates/transform-polar.py）。

```python
plt.show()
```

字母将被放置在距离左侧坐标轴10%、距离底部坐标轴10%的位置。如果两个坐标轴具有相同的物理尺寸（以像素为单位），那么字母将与右侧和底部坐标轴等距。但是，如果它们的尺寸不同，情况就不再如此，结果也不会令人满意（参见图2.4的A面板）。我们真正想做的是指定一个变换，该变换是归一化数据坐标(0,0)加上以图形原生单位（像素）表示的偏移量的组合。为此，我们需要构建自己的变换函数来计算偏移量：

```python
from matplotlib.transforms import ScaleTranslation

fig = plt.figure(figsize=(6, 4))
ax = fig.add_subplot(2, 1, 1)
plt.text(0.1, 0.1, "A", transform=ax.transAxes)

ax = fig.add_subplot(2, 1, 2)
dx, dy = 10/fig.dpi, 10/fig.dpi
offset = ScaledTranslation(dx, dy, fig.dpi_scale_trans)
plt.text(0, 0, "B", transform=ax.transAxes + offset)

plt.show()
```

结果如图2.4的B面板所示。文本现在被正确地定位，并且无论图形的宽高比或数据范围如何变化，它都将保持在正确的位置。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_48_0.png)

**图 2.4**
使用变换在绘图上精确地定位文本。上面板使用归一化数据坐标(0.1,0.1)，下面板使用归一化数据坐标(0.0,0.0)加上以图形坐标表示的偏移量(10,10)（coordinates/transform-letter.py）。

当你需要在X轴和Y轴上使用不同的变换时，情况会变得更加复杂。例如，考虑一下你想在X轴刻度标签下方添加一些文本的情况。刻度标签的X位置是用数据坐标表示的，但如图2.5所示，我们如何在其下方放置内容呢？

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_49_0.png)

**图 2.5**
在极坐标投影中，使用从归一化数据坐标到数据坐标的变换来定义坐标轴边界（coordinates/transform-blend.py）。

文本的自然单位是点，因此我们希望使用以点为单位的Y偏移量来定位我们的箭头。为此，我们需要使用混合变换：

```python
point = 1/72
fontsize = 12
dx, dy = 0, -1.5*fontsize*point
offset = ScaledTranslation(dx, dy, fig.dpi_scale_trans)
transform = blended_transform_factory(
    ax.transData, ax.transAxes+offset)
```

我们也可以将变换用于完全不同的用途，如图2.6所示。为了得到这样的图形，我重写了`imshow`函数以应用平移、缩放和旋转，并使用随机值调用了该函数200次。

```python
def imshow(ax, I, position=(0,0), scale=1, angle=0):
    height, width = I.shape
    extent = scale * np.array([-width/2, width/2,
                            -height/2, height/2])
    im = ax.imshow(I, extent=extent, zorder=zorder)
    t = transforms.Affine2D().rotate_deg(angle).translate(*
        position)
    im.set_transform(t + ax.transData)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_50_0.png)

**图 2.6**
拼贴画（来源：coordinates/collage.py）。

变换是相当强大的工具，尽管在日常工作中你不会经常操作它们。但在少数情况下，你会很高兴了解它们。你可以在matplotlib网站上的变换教程中进一步阅读关于变换和坐标的内容。

#### 实际案例

现在让我们研究一个如图2.7所示的实际变换案例。这是一个简单的散点图，显示了一些高斯数据，并带有两个主轴。我添加了一个与第一主成分轴正交的直方图，以显示在主轴上的分布。这个图形可能看起来很简单（一个散点图和一个定向直方图），但现实情况却大不相同，渲染这样的图形远非易事。主要的困难在于，考虑到位置必须用数据坐标设置，尺寸必须用图形归一化坐标给出，方向用度数表示，如何将直方图放置在正确的位置、大小和方向上。更复杂的是，我们希望用数据点来表示文本在直方图条形上方的高度。

你可以查看源代码以了解完整的故事，但让我们专注于主要的困难，即添加一个旋转的浮动坐标轴。让我们从一个简单的图形开始：

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.transforms import Affine2D
import mpl_toolkits.axisartist.floating_axes as floating

fig = plt.figure(figsize=(8,8))
ax1 = plt.subplot(1,1,1, aspect=1,
                  xlim=[0,10], ylim=[0,10])
```

让我们想象一下，我们想要一个浮动坐标轴，其中心在数据坐标(5,5)，尺寸在数据坐标中为(5,3)，方向为-30度：

```python
center = np.array([5,5])
size = np.array([5,3])
orientation = -30
T = size/2*[(-1,-1), (+1,-1), (+1,+1), (-1,+1)]
rotation = Affine2D().rotate_deg(orientation)
P = center + rotation.transform(T)
```

在上面的代码中，我们定义了界定新坐标轴范围的四个点，并利用了matplotlib的仿射变换来进行实际的旋转。此时，我们有了四个用数据坐标描述坐标轴边界的点，我们需要将它们转换为图形归一化坐标，因为浮动坐标轴需要归一化的图形坐标。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_52_0.png)

**图 2.7**
与第二主PCA轴对齐的旋转直方图（coordinates/transforms-hist.py）。

```python
DC_to_FC = ax1.transData.transform
FC_to_NFC = fig.transFigure.inverted().transform
DC_to_NFC = lambda x: FC_to_NFC(DC_to_FC(x))
```

我们还有一个额外的困难，因为浮动坐标轴的位置需要用非旋转的边界框来定义：

```python
xmin, ymin = DC_to_NFC((P[:,0].min(), P[:,1].min()))
xmax, ymax = DC_to_NFC((P[:,0].max(), P[:,1].max()))
```

我们现在拥有了添加新坐标轴的所有信息：

```python
transform = Affine2D().rotate_deg(orientation)
helper = floating.GridHelperCurveLinear(
    transform, (0, size[0], 0, size[1]))
ax2 = floating.FloatingSubplot(
    fig, 111, grid_helper=helper, zorder=0)
ax2.set_position((xmin, ymin, xmax-xmin, ymax-xmin))
fig.add_subplot(ax2)
```

结果如图2.9所示。

#### 练习

**练习 1** 当你在散点图中指定标记的大小时，这个大小是以点为单位的。尝试制作一个散点图，其大小以数据点为单位表示，从而得到图2.8。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_53_0.png)

**图 2.8** 一个标记大小以数据坐标而非点为单位表示的散点图（coordinates/transforms-exercise-1.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_54_0.png)

**图 2.9**
一个具有受控位置、大小和旋转的浮动且旋转的浮动坐标轴（coordinates/transforms-floating-axis.py）。

### 3 刻度与投影

除了仿射变换，matplotlib还提供了高级变换，可以彻底改变数据的表示方式，而无需修改数据本身。这些变换对应于数据预处理阶段，允许你根据数据的性质调整渲染。正如matplotlib文档中所解释的，变换主要有两类：处理单个维度的可分离变换称为刻度（Scales），而同时处理两个或多个维度的不可分离变换称为投影（Projections）。

#### 刻度

刻度提供了数据与其在给定维度上图形表示之间的映射机制。Matplotlib提供了四种不同的刻度（`linear`、`log`、`symlog`和`logit`），并负责为每种刻度修改图形，以适应刻度位置和标签（见图3.1）。请注意，刻度可以仅应用于x轴（`set_xscale`）、仅应用于y轴（`set_yscale`）或同时应用于两者。

默认（且隐式）的刻度是`linear`，因此通常不需要指定任何内容。你可以通过比较图形坐标中三个点之间的距离（实际上我们应该比较每个点，但你明白意思）来检查刻度是否是线性的，并检查它们在数据空间中的差异是否与在图形空间中的差异相同（模一个给定的因子）（参见`scales-projections/scales-check.py`）：

```python
>>> fig = plt.figure(figsize=(6,6))
>>> ax = plt.subplot(1, 1, 1,
                    aspect=1, xlim=[0,100], ylim=[0,100])
>>> P0, P1, P2, P3 = (0.1, 0.1), (1,1), (10,10), (100,100)
>>> transform = ax.transData.transform
```

#### 标度

对数标度（log）是一种非线性标度，其每个区间并非等量增加，而是按对数底数的倍数递增（因此得名）。对数标度适用于严格正值的数据，因为对数对负数和零值无定义。如果我们应用之前的脚本来检查数据与图形空间的差异，现在可以看到距离是相同的：

```python
>>> fig = plt.figure(figsize=(6,6))
>>> ax = plt.subplot(1, 1, 1,
                    aspect=1, xlim=[0.1,100], ylim=[0.1,100])
>>> ax.set_xscale("log")
>>> P0, P1, P2, P3 = (0.1, 0.1), (1,1), (10,10), (100,100)
>>> transform = ax.transData.transform
>>> print( (transform(P1)-transform(P0))[0] )
155.0
>>> print( (transform(P2)-transform(P1))[0] )
155.0
>>> print( (transform(P1)-transform(P0))[0] )
155.0
```

如果你的数据包含负值，则必须使用对称对数标度（symlog），它是线性标度和对数标度的组合。更准确地说，零值附近使用线性标度，而远离零值的区域使用对数标度。当然，你可以在设置标度时指定线性区域的范围。Logit标度用于(0,1]范围内的值，在“边界”处使用对数标度，在中间（约0.5附近）使用准线性标度。如果这些标度都不符合你的需求，你仍然可以选择定义自己的自定义标度：

```python
def forward(x):
    return x**(1/2)
def inverse(x):
    return x**2

ax.set_xscale('function', functions=(forward, inverse))
```

在这种情况下，你必须提供正向和反向函数来转换你的数据。反向函数用于在鼠标指针下显示坐标。

最后，如果你需要具有复杂变换的自定义标度，你可能需要编写一个合适的标度对象，如matplotlib文档中所述。

##### 投影

投影比标度稍微复杂一些，但同时也强大得多。投影允许你在将数据渲染到图形之前对其应用任意变换。只要你懂得如何将数据转换为二维（图形空间）以及反向转换，你可以应用的变换类型几乎没有限制。换句话说，你需要定义一个正向变换和一个反向变换。Matplotlib只附带了少数几个标准投影，但提供了创建新的领域特定投影（例如地图投影）的所有机制。你可能会想知道为什么原生投影这么少。答案是，开发者要实现和维护每一个领域特定的投影将非常耗时且困难。因此，他们选择将投影限制在最通用的类型，即`polar`和`3d`。

我们已经在上一章中看到了极坐标投影。使用它最简单直接的方法是在创建坐标轴时指定投影：

```python
ax = plt.subplot(1, 1, 1, projection='polar')
```

这个坐标轴现在配备了极坐标投影。这意味着你应用的任何绘图命令都会被预处理，以便自动对数据应用正向变换。对于极坐标投影，正向变换必须指定如何从极坐标$(\rho, \theta)$转换到笛卡尔坐标$(x, y) = (\rho\cos(\theta), \rho\sin(\theta))$。当你声明一个极坐标轴时，你可以像之前那样指定轴的范围，但我们还有一些专用设置，如`set_thetamin`、`set_thetamax`、`set_rmin`、`set_rmax`，以及更具体的`set_rorigin`。这使你能够精细控制实际显示的内容，如图3.3所示。

如果你现在尝试绘制一些图形（例如plot、scatter、bar），你会看到所有内容都被变换了，但有几个元素例外。更准确地说，标记的形状没有被变换（圆盘标记在视觉上仍然是圆盘），文本没有被变换（因此保持可读性），线的宽度保持不变。让我们看一个更复杂的图形来更精确地理解其含义。在图3.4中，我主要使用`fill_between`命令绘制了一个简单的信号。同心的灰/白色环是使用`fill_between`命令在两个不同的$\rho$值之间绘制的，而直方图则是用各种$\rho$值绘制的。如果你现在更仔细地观察$\rho$轴（刻度从100到900），你会注意到刻度具有相同的垂直尺寸。这确实是我为了纯粹的美学原因而故意引入的一个*异常*。如果我使用绘图命令指定这些刻度，每个刻度的长度将对应于角度差异（对于垂直尺寸），并且随着我们远离中心，它们会变得越来越高。为了获得规则的刻度，因此我们必须使用反向变换进行一些计算（记住，投影是一个正向和反向变换）。我不会在这里给出所有细节，但你可以阅读代码（`projection-polar-histogram.py`）来了解它是如何制作的。请注意，反向变换的实际作用是将鼠标坐标（笛卡尔2D坐标）链接回你的数据。

相反，在某些情况下，我们可能希望文本和标记也被变换，如图3.5所示。

在这个例子中，标记和文本都是手动变换的。对于标记，技巧是使用`Ellipses`，它被近似为一系列小线段，每条线段都被变换。在相应的代码中，我只指定了伪标记的中心和大小，预处理阶段负责将极坐标投影应用于组成标记（椭圆）的每个单独部分，从而产生一个略微弯曲的椭圆。对于文本，过程相同，但稍微复杂一些，因为我们首先需要将文本转换为可以变换的路径（我们将在下一章更详细地看到这一点）。

Matplotlib提供的第二个投影是3D投影，即从3D笛卡尔空间到2D笛卡尔空间的投影。要开始使用3D投影，你需要使用通常随matplotlib一起分发的Axis3D工具包：

```python
from mpl_toolkits.mplot3d import Axes3D
ax = plt.subplot(1, 1, 1, projection='3d')
```

使用这个3D坐标轴，你可以使用常规的绘图命令，但有一个很大的不同：你现在需要提供3个坐标（x,y,z），而之前只提供两个（x,y），如图3.6所示。请注意，这个图形与你可能从matplotlib获得的默认3D坐标轴有很大不同。在这里，我调整了我能想到的所有设置，以尝试改善默认外观并展示如何更改事物。请查看相应的代码并尝试修改一些设置以查看实际效果。3D Axis API在matplotlib网站上有相当好的文档，我不会解释每一个命令。

> **注意** 3D坐标轴投影受限于缺乏合适的深度缓冲区。

这不是一个缺陷（也不是一个特性），这导致构成图形的各个元素之间出现一些小问题。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_64_0.png)

对于其他类型的投影，你需要根据你打算使用的投影类型安装第三方包：

**Cartopy** 是一个为地理空间数据处理而设计的 Python 包，旨在生成地图和其他地理空间数据分析。Cartopy 利用了强大的 PROJ.4、NumPy 和 Shapely 库，并包含一个基于 Matplotlib 构建的编程接口，用于创建出版质量的地图。

**GeoPandas** 是一个开源项目，旨在让 Python 中处理地理空间数据变得更加容易。GeoPandas 扩展了 pandas 使用的数据类型，以允许对几何类型进行空间操作。几何操作由 Shapely 执行。GeoPandas 进一步依赖 fiona 进行文件访问，以及 descartes 和 matplotlib 进行绘图。

**Python-ternary** 是一个用于与 matplotlib 一起使用的绘图库，用于在投影到二维平面上的二维单纯形中制作三元图。该库提供了绘制投影线、曲线（轨迹）、散点图和热图的功能。下面有几个示例和一个简短的教程。

**pySmithPlot** 是一个 matplotlib 扩展，提供了一个投影类，用于使用 Python 创建高质量的史密斯图。生成的图表与 matplotlib 的风格无缝融合，并支持几乎全部的自定义选项。

**Matplotlib-3D** 是一个实验性项目，旨在为 Matplotlib 提供更好、更通用的 3D 坐标轴。

如果你对现有的投影仍然不满意，你的最后一个选择是创建自己的投影，但这是一项相当高级的操作，尽管 matplotlib 文档提供了一些[示例](https://matplotlib.org/stable/gallery/specialized_plots/custom_projection.html)。

#### 练习

**练习 1** 考虑函数 $f(x) = 10^x$、$f(x) = x$ 和 $f(x) = \log_{10}(x)$，尝试重现图 3.7。

**练习 2** 目标是生成一个显示[麦克风极坐标模式](https://en.wikipedia.org/wiki/Microphone#Polar_patterns)（全指向性、次心形、心形、超心形、双向和枪式）的图形。前五种模式是简单的函数，其中半径随角度变化，而最后一种模式可能需要一些工作。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_66_0.png)

**图 3.7**
结合线性和对数刻度。（来源：scales-projections/scales-log-log.py）。

#### 麦克风极坐标模式

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_67_0.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_67_1.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_67_2.png)

全指向性

次心形

心形

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_67_3.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_67_4.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_67_5.png)

超心形

双向

枪式

**图 3.8**
麦克风极坐标模式（来源：scales-projections/polar-patterns.py）。

### 4 排版要素

排版是*安排字体的艺术，使书面语言在显示时清晰易读、引人入胜*（维基百科）。然而，对于新手来说，排版主要被理解为屏幕上显示的字符的并置；而对于专家来说，排版意味着字体、脚本、Unicode、字形、上伸部、下沉部、字距调整、微调、字偶距、字形塑造、字重、倾斜度等。排版实际上远不止是字形的渲染，它涉及许多不同的概念。如果字形渲染是渲染管线的重要组成部分（如下文所述），那么对排版有一个基本的理解仍然很重要。遗憾的是，我无法在这里写一本完整的排版课程，我建议感兴趣的读者阅读 Matthew Butterick 的 [Practical Typography](https://practicaltypography.com/)。这本开放获取的书籍介绍了主要概念，并提供了改进书面文档的合理建议。

此时，你可能会反对说，科学图形只有很少的书面文字，因此它并不那么重要。然而，它确实重要。让我们看看图 4.1，它仅在排版层面有所不同。上半部分是 Matplotlib 在字体系列、倾斜度、字重和大小方面的默认排版选择。这些默认值实际上已经相当不错，但可以通过使用不同的字体系列（Roboto Condensed 和 Roboto Slab）、大小和字重进行轻微改进，如下图所示。差异可能看起来很微妙，但它确实是科学图形的一个重要维度。

遗憾的是，没有神奇的配方可以告诉你如何为给定的图形调整排版，这取决于许多因素，而大多数时候你无法真正控制这些因素。例如，考虑你为一篇将发表在科学期刊上的文章制作的图形。这类期刊拥有一个模板，该模板决定了你文章（如果被接受）的未来布局以及字体栈，即正文、参考文献和外围信息的字体选择。如果你想让你的图形具有良好的外观，你需要相应地选择字体。为此，你可以查看系统上安装的字体，或浏览在线字体库，如 Font squirrel、dafont.com 或 Google font。

如果你在系统上安装了新字体，不要忘记重建字体列表缓存，否则 Matplotlib 会忽略你新安装的字体：

```python
import matplotlib.font_manager
matplotlib.font_manager._rebuild()
```

#### 字体栈

Matplotlib 字体栈使用四种不同的字体系列定义，即 sans、serif、monospace 和 cursive。默认字体栈基于 DejaVu 字体，而 DejaVu 字体又基于 Bitstream Vera 字体。DejaVu 字体提供了良好的 Unicode 覆盖，但它们只有两种字重（常规和粗体），这可能有点局限，而且该项目似乎自 2016 年以来已被放弃。默认的草书字体是 Apple Chancery。但请注意，这些只是主要的默认选择，如果默认字体未安装，Matplotlib 可以回退到其他字体。要检查实际使用的是哪种字体，你可以输入：

```python
from matplotlib.font_manager import findfont, FontProperties
for family in ["serif", "sans", "monospace", "cursive"]:
    font = findfont(FontProperties(family=family))
    print(family, ":" , os.path.basename(font))
```

你也可以通过选择一组替代字体系列来设计自己的字体栈。图 4.2 显示了一些基于 Roboto 和 Source Pro 系列的替代字体栈，这两个系列都包含衬线、无衬线和等宽字体，并提供多种字重。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_71_0.png)

这个字体栈可以通过修改 rc 文件或样式表（我们将在“掌握默认值”部分看到）用作默认值，但你也可以为任何文本对象（如刻度标签、图例、图形标题等）使用特定的字体。然而，为了保持一致性，最好在整个图形中使用相同的字体系列（衬线、无衬线和等宽）。

#### 数学文本的渲染

数学文本的情况稍微复杂一些，因为它需要几种不同的字体，这些字体必须包含所有必要的数学符号，而这样的字体并不多。Matplotlib 提供了五种不同的系列，即 DejaVu（sans 和 serif）、Styx（sans 和 serif）和 computer modern：

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_72_0.png)

Matplotlib 拥有自己的 TeX 解析器和布局引擎，尽管存在一些不完美之处，但它功能相当强大。作为比较，以下是同一个数学表达式由 LaTeX 渲染的效果：

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_72_1.png)

我们可以注意到一些明显的差异（对齐、字重、线宽）。如果这对你的案例来说不可接受，你仍然可以选择通过设置 usetex 变量来使用真正的 TeX 引擎：

```python
import matplotlib as mpl
plt.rcParams.update({"text.usetex": True})
```

#### 关于大小的说明

当你操作文本对象时，你需要指定一个大小（显式地或通过默认值），该大小以磅（pt）为单位。在 matplotlib 中，1 磅对应于 1/72 英寸（0.35 毫米）（而在 LaTeX 中，1 磅对应于 1/72.27 英寸）。那么，这个大小到底测量的是什么呢？它对应于 1 em，这是一个排版单位，大致对应于一个可以包含任何字形的边界框。此时无需多说，因为重要的信息是字体大小以英寸为单位指定，而显示大小是因此，它直接通过每英寸点数（dpi）参数与您图形的分辨率（而非尺寸）相关联。因此，您可以定义一个非常大或非常小的图形，而10号字体在屏幕上将具有相同的视觉效果。

**练习** 使用不同的字体、字重和大小，尝试重现图4.4。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_73_0.png)

**图4.4** 刻度标签的变化（来源：[typography/tick-labels-variation.py](typography/tick-labels-variation.py)）。

#### 可读性

对于传统文档，文本通常以黑色渲染在白色背景上，以最大化可读性。科学可视化的情况则有些不同，因为在某些情况下，您无法控制背景颜色，因为它是您结果的一部分。

当您在图像上添加文本时尤其如此，如图4.5所示。第一行显示了在随机灰色图像上添加白色或黑色文本时会发生什么。除非放大，否则结果几乎无法阅读。第二行由于字体加粗而稍好一些，但文本仍然难以阅读。在第三行，我添加了半透明背景以增强对比度。这显著提高了可读性，但结果并不美观，同时隐藏了大量数据。最佳选项显示在最后一行，我用细边框勾勒了字体轮廓。这里的文本可读、美观，并且不会隐藏太多数据。

**练习** 尝试精确重现图4.6，该图使用了 [Pacifico](Pacifico) 字体系列。颜色来自 magma 色图。确保使用不同的轮廓宽度，以在每种颜色之间获得细黑线。

此时，重要的是要理解 Matplotlib 提供了两种类型的文本对象。第一种也是最常用的是常规 Text，用于标签、标题或注释。它不能被大幅变换，并且大多数情况下，文本是沿单一方向（例如水平或垂直）渲染的，尽管它可以自由旋转。然而，存在另一种类型的文本对象，即 TextPath。用法非常简单：

```python
from matplotlib.textpath import TextPath
from matplotlib.patches import PathPatch
path = TextPath((0,0), "ABC", size=12)
```

结果是一个路径对象，可以插入到图形中

```python
patch = PathPatch(path)
ax.add_artist(patch)
```

此类路径对象真正有趣之处在于，现在可以在构成字形的单个顶点级别进行变换，如图4.7所示。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_75_0.png)

**图4.7** 使用文本路径改进等高线标签。（来源：typography/typography-text-path.py）。

在这个例子中，我用遵循路径的文本路径对象替换了常规的等高线标签。这需要一些计算，但实际上并不多。在我看来，结果在美学上更好，但必须明智地使用。如果您的等高线太小或有急转弯，它会使文本难以阅读。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_76_0.png)

**图4.8** 3D文本路径示例。（来源：typography/projection-3d-gaussian.py）。

文本路径的另一个有趣用途是3D投影的情况，如图4.8所示。在这张图中，我利用3D文本API来定向和投影刻度标签和轴标题。请注意，只要图形方向正确，这种投影就没问题。如果您旋转，文本可能难以阅读，这就是为什么3D投影的默认设置是让文本始终面向相机，以确保可读性。

**练习** 尝试重现图4.9。根据Y级别对X顶点进行简单的*压缩*应该有效。路径的顶点可以通过 `path.vertices` 访问。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_77_0.png)

**图4.9** 在遥远的星系中。（来源：typography/text-starwar.py）。

### 5 颜色入门

颜色是一个高度复杂的话题，一整本书可能都不足以解释其方方面面。这就是为什么我不打算在这里解释所有内容，另一个原因是我在这个话题上的知识确实不够。尽管如此，有几件事是值得了解的，例如颜色在计算机上是如何表示的。要在计算机上表示一种颜色，我们（大多数时候）使用颜色模型（我们如何表示颜色）和颜色空间（可以表示哪些颜色）的概念。存在多种颜色模型（RGB、HSV、HLS、CMYK、CIEXYZ、CIELAB等）和多种颜色空间（Adobe RGB、sRGB、Colormatch RGB等），因此您可以使用不同的颜色模型访问相同的颜色空间。计算机的标准（自1996年以来）是sRGB颜色空间，其中s代表标准。该颜色空间使用基于RGB模型的加色模型。这意味着要获得特定颜色，您需要混合不同量的红、绿、蓝光。当这些量都为零时，您得到黑色；当这些量都达到最大强度时，您得到白色（D65白点，参见CIE 1931 xy色度空间）。

因此，当您在matplotlib中指定一种颜色（例如“#123456”）时，您需要意识到该颜色是隐式编码在sRGB颜色模型和空间中的。这带来了直接的后果。例如，如果您尝试使用简单方法在两种颜色之间生成渐变，您将得到错误的感知结果，因为sRGB模型不是线性的。这在图5.1中进行了说明，我在其中使用sRGB简单方法绘制了渐变（每个渐变的第一行）。您可以观察到结果远非令人满意。构建渐变的更好方法是首先将颜色转换到线性RGB空间，应用渐变，然后将其转换回sRGB颜色模型。这在每个渐变的第二行中进行了说明，现在感知上更平滑。第三个（也是更好的）解决方案是使用CIE Lab模型，该模型是为人类感知量身定制的，并提供了一个感知均匀的空间。操作起来有点复杂，您需要外部包（如scikit-image或colour）来进行不同模型和空间之间的转换，但结果值得付出努力。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_80_0.png)

另一个流行的模型是HSV模型，代表色调、饱和度和明度（见图5.2）。它提供了一种替代的颜色模型，用于访问与sRGB系统相同的颜色空间。Matplotlib提供了与HSV模型相互转换的方法（参见colors模块）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_81_0.png)

#### 选择颜色

也许此时您心中唯一的问题是“好的，很有趣，但我该如何选择颜色呢？我甚至需要选择吗？”对于第二个问题，您实际上可以让Matplotlib为您选择。当您同时绘制多个图表时，您可能已经注意到这些图表使用了多种不同的颜色。这些颜色是从所谓的颜色循环中选取的：

```python
>>> import matplotlib.pyplot as plt
>>> print(plt.rcParams['axes.prop_cycle'].by_key()['color'])
['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728', '#9467bd',
 '#8c564b', '#e377c2', '#7f7f7f', '#bcbd22', '#17becf']
```

这些颜色来自 `tab10` 色图，而该色图本身来自Tableau软件：

```python
>>> import matplotlib.colors as colors
>>> cmap = plt.get_cmap("tab10")
>>> [colors.to_hex(cmap(i)) for i in range(10)]
['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728', '#9467bd',
 '#8c564b', '#e377c2', '#7f7f7f', '#bcbd22', '#17becf']
```

这些颜色被设计得足够不同，以便

#### 色彩入门

色彩的运用旨在降低视觉感知的差异性，同时又不过于刺眼（例如，与饱和的纯蓝、纯绿或纯红相比）。如果你需要更多颜色，首先应该问自己是否真的需要更多颜色。然后，只有在那时，你才可能考虑使用精心设计的调色板。开放调色板（见图5.4）和材质调色板（见图5.5）就是这样的例子。例如，在图5.3中，我使用了两种颜色堆栈（来自材质调色板的`blue_grey`和`yellow`）来突出显示感兴趣的区域。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_82_0.png)

**图5.3**
使用两种不同颜色堆栈的堆叠图，以更好地突出显示感兴趣的区域（来源：`colors/stacked-plots.py`）。

另一种用法是使用颜色堆栈来识别不同的组，同时允许每个组内部存在变化。这样做时，你需要在所有后续图表中保持相同的颜色语义。

颜色的另一个常见用途是显示与标准差（SD）或标准误（SE）相关的图表。为此，有两种不同的方法：要么使用前面定义的调色板，要么使用`alpha`关键字设置透明度。让我们比较一下结果。

如图5.7左侧所示，使用透明度会导致两个图表在某种程度上混合在一起。这可能是一个有用的效果，因为它允许你显示共享区域中发生的情况。使用不透明颜色时则不是这样，因此你必须决定哪个图表覆盖另一个（使用`zorder`）。请注意，选择哪种解决方案取决于你自己，因为它在很大程度上取决于你的数据。

然而，重要的是要注意，透明度的使用相当特殊，因为视觉结果并未在脚本中明确指定。它实际上取决于图形的实际渲染方式以及matplotlib组合不同元素的方式。让我们考虑一个散点图（正态分布），其中每个点都是透明的（10%）：

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_83_0.png)

**图5.4**
开放颜色（来源：colors/open-colors.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_84_0.png)

**图5.5**
材质颜色（来源：colors/material-colors.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_85_0.png)

**图5.6**
使用颜色堆栈识别具有内部变化的组。（来源：colors/colored-hist.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_85_1.png)

**图5.7**
显示标准差，有或没有透明度（来源：colors/alpha-vs-color.py）。

在图5.8的左侧，我们可以看到中心区域在感知上更暗的结果。这是在中心区域渲染多个小圆盘叠加在一起的直接结果。如果我们想量化这种感知结果，就需要使用一个技巧。这个技巧是将散点图渲染到一个数组中，这样我们就可以将结果视为一张图像。该图像显示在中心部分，然后我们可以像右侧所示那样调整感知密度。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_86_0.png)

**图5.8**
半透明散点图（来源：colors/alpha-scatter.py）。

#### 选择颜色映射

颜色映射对应于将值映射到颜色，使用一个颜色映射表为每个值定义相应的颜色。颜色映射表有不同的类型（顺序型、发散型、循环型、定性型或不属于这些类型），对应不同的用例。使用与你的数据相匹配的正确类型的颜色映射表非常重要。要选择颜色映射表，你可以从回答图5.9所示的问题开始，然后从matplotlib网站上选择相应的颜色映射表。

问题在于，对于每种类型，都存在多种颜色映射表。但如果你选择了正确的类型，选择权就在你手中，主要取决于你的审美品味。只要选择了正确的类型，你就不会出错。图5.10展示了一些与顺序型颜色映射表相关的选择，它们看起来都不错。在这种情况下，一个选择标准可能是图像代表一个人，我们可能更喜欢接近肤色的颜色映射表。

发散型颜色映射表需要特别注意，因为它们实际上是由两个渐变和一个特殊的中心值组成的。默认情况下，这个中心值在归一化线性映射中映射到0.5，只要你的数据的绝对最小值和最大值相同，这效果就很好。现在，考虑图5.11所示的情况。这里我们有一个包含负值的小区域和一个包含正值的大区域。理想情况下，我们希望负值映射为偏蓝色，正值映射为偏黄色。如果我们不加任何预防措施地使用发散型颜色映射表，就无法保证得到我们想要的结果。为了解决这个问题，我们需要告诉matplotlib中心值是什么，为此，我们需要使用TwoSlopeNorm而不是LinearNorm。

```python
>>> import matplotlib.pyplot as plt
>>> import matplotlib.colors as colors
>>> cmap = plt.get_cmap("Spectral")

>>> norm = mpl.colors.Normalize(vmin=-3, vmax=10)
>>> print(norm(0))
0.23076923076923078
>>> print(cmap(norm(0)))
(0.968, 0.507, 0.300, 1.0)

>>> norm = mpl.colors.TwoSlopeNorm(vmin=-3, vcenter=0, vmax=10)
>>> print(norm(0))
0.5
>>> cmap = plt.get_cmap("Spectral")
>>> print(cmap(norm(0)))
(0.998, 0.999, 0.746, 1.0)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_87_0.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_88_0.png)

**图5.10**
蒙娜丽莎的变体（列奥纳多·达·芬奇，1503年）。（来源：colors/mona-lisa.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_89_0.png)

#### 练习

**练习1** 目标是重现图5.12。技巧是将每条线分割成小段，这样每段都可以有自己的颜色，因为使用常规绘图无法做到这一点。然而，出于性能原因，你需要使用LineCollection。你可以从以下代码开始：

```python
X = np.linspace(-5*np.pi, +5*np.pi, 2500)
for d in np.linspace(0,1,15):
    dx, dy = 1 + d/3, d/2 + (1-np.abs(X)/X.max())**2
    Y = dy * np.sin(dx*X) + 0.1*np.cos(3+5*X)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_89_1.png)

**练习2** 这个练习有点棘手，需要使用PolyCollection。棘手的部分是以通用方式定义每个多边形，这取决于分支和段的数量。这主要是三角学。我建议先只绘制主线，然后创建小的补丁。颜色部分应该很容易，因为它只取决于角度，因此你可以使用HSV编码。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_90_0.png)

**图5.13**
花朵极坐标图（来源：colors/flower-polar.py）。

## II 图形设计

### 6 十条简单规则

> 注意。本章是我与Michael Droettboom和Philip E. Bourne合著的一篇文章。它于2014年9月在PLOS Computational Biology上发表，采用知识共享CC0公共领域贡献。它已有五年历史，但仍然相关且非常受欢迎。

科学可视化经典定义为图形化显示科学数据的过程。然而，这个过程远非直接或自动。表示相同数据的方式有很多种：散点图、线图、条形图和饼图，仅举几例。此外，相同的数据，使用相同类型的图表，根据观察者的不同，感知可能大不相同。对科学可视化更准确的定义是人与数据之间的图形界面。在这篇短文中，我们并不试图解释关于这个界面的所有内容。相反，我们的目标是提供一套基本规则来改进图形设计，并解释一些常见的陷阱。

#### 规则1：了解你的受众

根据上述定义，当视觉感知与传达者的意图存在显著差异时，问题就会出现。因此，在设计过程中尽早确定受众以及视觉要传达的信息非常重要。视觉的图形设计应基于此意图。如果你是为自己和直接合作者制作图表，你可能可以跳过设计过程中的许多步骤，因为你们每个人都知道图表的内容。然而，如果你打算在科学期刊上发表图表，你应该确保你的图表是正确的，并传达所有相关信息。

#### 规则二：明确你的信息

图表旨在表达一个想法，或介绍一些事实、结果——这些内容若仅用文字解释会过于冗长（或几乎不可能），无论是用于文章还是在时间有限的口头报告中。在此背景下，明确图表的角色至关重要，即：其核心信息是什么？图表如何才能最好地表达这一信息？一旦信息被明确，它将成为图表设计的有力指导，如图6.2所示。只有在明确了信息之后，才值得花时间去制作图表，正如在撰写文章时，只有在确定了文本要点之后，你才会花时间去斟酌词句。如果你的图表能够一眼就传达出引人注目的信息，那么你的文章就更有可能引起学界的更多关注。

#### 规则三：使图表适应展示媒介

图表可以在多种媒介上展示，例如海报、电脑显示器、投影屏幕（如口头报告中）或一张简单的纸（如印刷文章中）。这些媒介中的每一种都意味着图表的不同物理尺寸，但更重要的是，它们也意味着观看和与图表互动的不同方式。例如，在口头报告中，图表的展示时间有限。因此，观众必须在听你讲解的同时，快速理解图表展示的内容及其代表的意义。在这种情况下，图表必须保持简洁，信息必须在视觉上突出以吸引注意力，如图6.3所示。同样重要的是要记住，在口头报告中，图表将被视频投影并从远处观看，因此图表元素必须相应地做得更粗（线条）或更大（点、文字），颜色应具有强对比度，并应避免使用竖排文字等。对于期刊文章，情况则完全不同，因为读者可以随心所欲地长时间查看图表。这意味着可以添加大量细节，并在图注中提供补充说明。如果我们考虑到现在越来越多的人在电脑屏幕上阅读文章，他们还可以放大和拖动图表。理想情况下，每种类型的展示媒介都需要不同的图表，你应该摒弃那种将文章中的图表原封不动地直接用于口头报告的做法。

#### 规则四：图注不可或缺

无论是描述实验设置、介绍新模型，还是展示新结果，你都无法在图表本身内解释所有内容——图表应配有图注。图注解释了如何阅读图表，并为无法用图形表示的内容提供额外的精确说明。这可以看作是你在口头报告或海报前会给出的解释，但区别在于，你必须提前思考人们可能会提出的问题。例如，如果你有一个条形图，不要期望读者仅通过观察和测量图中相对高度来猜测不同条形的数值。如果数值很重要，它们必须在文章的其他地方提供，或者在图表上非常清晰地标注出来。同样，如果图表中存在一个关注点（关键区域、特定点等），请确保它在视觉上与众不同，并且不要犹豫在图注中再次指出它。

#### 规则五：不要依赖默认设置

任何绘图库或软件都附带一套默认设置。当最终用户没有指定任何内容时，这些默认设置将用于指定尺寸、字体、颜色、样式、刻度、标记等（图6.4）。实际上，几乎任何设置都可以被指定，而且你通常可以通过这些默认设置的选择来识别每个软件包（Matlab、Excel、Keynote等）或库（LaTeX、matplotlib、gnuplot等）的特定风格。由于这些设置几乎适用于任何类型的图表，它们并未针对特定类型的图表进行微调。换句话说，它们对任何图表都足够好，但对任何图表都不是最佳的。所有图表都需要至少对不同的设置进行一些手动调整，以更好地传达信息，无论是为了让精确的图表对广大受众更突出，还是为了根据数据的性质选择最佳的颜色映射表。例如，关于如何在matplotlib库的情况下从默认设置调整到更美观的视觉效果，请参见第7章。

#### 规则六：有效使用颜色

颜色是人类视觉中的一个重要维度，因此在科学图表的设计中同样重要。然而，正如爱德华·塔夫特所解释的那样，如果使用不当，颜色既可能是你最强大的盟友，也可能是你最糟糕的敌人。如果你决定使用颜色，你应该考虑使用哪些颜色以及在哪里使用它们。例如，为了突出图表的某个元素，你可以为该元素使用颜色，同时将其他元素保持为灰色或黑色。这会产生一种增强效果。然而，如果你没有这种需求，你需要问自己：“这个图表是蓝色而不是黑色，有什么理由吗？”如果你不知道答案，

##### 十条简单规则

**图 6.4**
**不要相信默认设置。** 左侧面板展示了 matplotlib 使用默认设置渲染的正弦和余弦函数。虽然这个图形已经足够清晰，但通过调整各种可用设置，可以在视觉上进行改进，如右侧面板所示。（rules/rule-5-left.py 和 rules/rule-5-right.py）

只需保持黑色即可。对于颜色映射表（colormap）也是如此。除非有明确的理由，否则不要使用默认的颜色映射表（例如，jet 或 rainbow）（见图 6.5）。颜色映射表传统上分为三大类：

- **顺序型（Sequential）：** 单一颜色的不同深浅变化，用于表示从低到高的定量数据。
- **发散型（Diverging）：** 从一种颜色到另一种颜色的变化，用于突出显示偏离中值的程度。
- **分类型（Qualitative）：** 颜色的快速变化，主要用于离散或分类数据。

使用与你的数据最相关的颜色映射表。最后，避免使用太多相似的颜色，因为色盲可能会使人难以分辨某些颜色差异。

#### 规则 7：不要误导读者

科学图形与其他图形艺术的区别在于，它包含需要尽可能客观展示的数据。从定义上讲，科学图形与数据紧密相连（无论是实验设置、模型还是某些结果），如果你放松了这种联系，可能会无意中传达出与预期不同的信息。然而，客观地呈现结果并非总是直截了当。例如，你所使用的库或软件做出的一些隐含选择，旨在大多数情况下保持准确，但在某些情况下也可能误导观众。如果你的软件自动重新缩放数值，你可能会获得数据的客观表示（因为标题、标签和刻度清楚地表明了实际显示的内容），但这在视觉上却具有误导性（见图 6.6 中的条形图）；你无意中误导了你的读者，让他们在视觉上相信了数据中不存在的东西。你也可以做出设计上错误的明确选择，例如使用饼图或 3D 图表来比较数量。众所周知，这两种图表会诱导对数量的错误感知，需要一些专业知识才能正确使用它们。作为经验法则，请确保始终使用最简单的图表类型来传达你的信息，并确保在相关时使用标签、刻度、标题以及完整的值范围。最后，不要犹豫，向同事询问他们对你图形的解读。

**图 6.5**
**有效使用颜色。** 该图使用三种不同的颜色映射表表示同一个信号，该信号的频率向右增加，强度向底部增加。彩虹颜色映射表（分类型）和地震颜色映射表（发散型）对于这样的信号同样糟糕，因为它们倾向于隐藏高频域（右下部分）的细节。使用顺序型颜色映射表（如紫色），更容易看到高频域的细节。（rules/rule-6.py）

**图 6.6**
**不要误导读者。** 在图的左侧部分，我们表示了一系列四个值：30、20、15、10。在左上部分，我们使用圆盘面积来表示数值，而在底部部分，我们使用圆盘半径。结果在视觉上非常不同。在后一种情况（红色圆圈）中，最后一个值（10）与第一个值（30）相比显得非常小，而这两个值之间的比例仅为 3:1。这种情况在文献中实际上非常常见，因为用于生成圆圈或散点图（具有不同点大小）的命令（或接口）默认使用半径来指定圆盘大小。因此，使用数值作为半径似乎合乎逻辑，但这具有误导性。在图的右侧部分，我们使用顶部部分的完整值范围（y 轴从 0 到 100）或底部部分的部分范围（y 轴从 80 到 100）显示了一系列十个值，并且我们明确没有标记 y 轴以增强混淆。两个系列的视觉感知完全不同。在顶部部分（黑色系列），我们倾向于将数值解释为非常相似，而在底部部分，我们倾向于认为存在显著差异。即使我们使用标签来指示实际范围，这种效果也会持续存在，因为条形是这些图形中最突出的信息。（rules/rule-7.py）

#### 规则 8：避免“图表垃圾”

图表垃圾（Chartjunk）指的是图形中所有不必要的或令人困惑的视觉元素，它们要么没有改善信息（最好的情况），要么增加了混淆（最坏的情况）。例如，图表垃圾可能包括使用太多颜色、太多标签、无端的彩色背景、无用的网格线等（见图 6.7 左侧部分）。这个术语最早由 Edward Tufte 提出，他认为任何不能给观众带来新信息的装饰都必须被禁止：“无论原因如何，这都是非数据墨水或冗余的数据墨水，而且通常是图表垃圾。”因此，为了避免图表垃圾，尽量节省墨水，或者在计算时代节省电子。Stephen Few 提醒我们，图表理想情况下应该“代表所有需要看到和理解有意义内容的数据”。然而，在一个图形中可能被视为图表垃圾的元素，在另一个图形中可能是合理的。例如，在常规图中使用背景颜色通常是个坏主意，因为它不带来有用的信息。然而，在图 7 的右侧部分，我们使用灰色背景框来表示 [-1,+1] 的范围，如标题所述。如果你有疑问，不要犹豫，去查阅 Kaiser Fung 的优秀博客，他通过研究许多例子相当清楚地解释了图表垃圾的概念。

#### 规则 9：信息胜于美观

自古以来，图形就被用于科学文献中。多年来，取得了很大进展，每个科学领域都发展出了自己的一套最佳实践。了解这些标准很重要，因为它们有助于在模型、研究或实验之间进行更直接的比较。更重要的是，它们可以帮助你发现结果中的明显错误。然而，大多数时候，你可能需要设计一个全新的图形，因为没有标准的方式来描述你的研究。在这种情况下，浏览科学文献是一个很好的起点。如果某篇文章展示了一个令人惊叹的图形来介绍与你类似的结果，你可能想尝试调整该图形以适应你自己的需求（注意，我们没有说复制；注意图像版权）。如果你转向网络，你必须非常小心，因为数据可视化、信息图表、设计和艺术之间的界限变得越来越模糊 [9]。存在无数的在线图形，其中美学是首要标准，内容次之。即使其中许多图形可能被认为是美丽的，但大多数并不适合科学框架。记住，在科学中，图形的信息和可读性是最重要的方面，而美观只是一个选项，如图 6.8 所示的那样戏剧性。

#### 规则 10：使用正确的工具

存在许多工具可以在创建图形时让你的生活更轻松，了解其中一些可以为你节省大量时间。根据你试图创建的视觉类型，通常有一个专门的工具可以实现你想要达到的效果。重要的是要理解，用于创建可视化的软件或库可能与用于进行研究和/或分析数据的软件或库不同。你总是可以导出数据以便

### 7 掌握默认设置

我们刚刚解释过（参见第6章规则5），任何可视化库或软件都带有一套能标识其身份的默认设置。例如，图7.1展示了Google计算器、Julia、Gnuplot和Matlab渲染的正弦和余弦函数。即使对于如此简单的函数，这些显示方式也相当有特色。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_109_0.png)

**图 7.1**
由 (A) Google计算器、(B) Julia、(C) Gnuplot、(D) Matlab 显示的正弦和余弦函数。

让我们使用Matplotlib的默认设置来绘制正弦和余弦函数。

```
import numpy as np
import matplotlib.pyplot as plt

X = np.linspace(-np.pi, np.pi, 256, endpoint=True)
C, S = np.cos(X), np.sin(X)
plt.plot(X, C)
plt.plot(X, S)
plt.show()
```

图7.3展示了具有Matplotlib典型特征的结果。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_110_0.png)

**图 7.2**
使用隐式默认设置绘制的正弦和余弦函数（源文件 defaults/defaults-step-1.py）

#### 显式设置

现在让我们重新绘制图形，但这次明确指定所有不同的设置。这包括图形尺寸、线条颜色、宽度和样式、刻度位置和标签、坐标轴范围等。

```
fig = plt.figure(figsize = p['figure.figsize'],
                  dpi = p['figure.dpi'],
                  facecolor = p['figure.facecolor'],
                  edgecolor = p['figure.edgecolor'],
                  frameon = p['figure.frameon'])
ax = plt.subplot(1,1,1)

ax.plot(X, C, color="C0",
        linewidth = p['lines.linewidth'],
        linestyle = p['lines.linestyle'])
ax.plot(X, S, color="C1",
        linewidth = p['lines.linewidth'],
        linestyle = p['lines.linestyle'])

xmin, xmax = X.min(), X.max()
xmargin = p['axes.xmargin']*(xmax - xmin)
ax.set_xlim(xmin - xmargin, xmax + xmargin)

ymin, ymax = min(C.min(), S.min()), max(C.max(), S.max())
ymargin = p['axes.ymargin']*(ymax - ymin)
ax.set_ylim(ymin - ymargin, ymax + ymargin)

ax.tick_params(axis = "x", which="major",
                direction = p['xtick.direction'],
                length = p['xtick.major.size'],
                width = p['xtick.major.width'])
ax.tick_params(axis = "y", which="major",
                direction = p['ytick.direction'],
                length = p['ytick.major.size'],
                width = p['ytick.major.width'])
plt.show()
```

得到的图7.3是图7.2的精确副本。这并不奇怪，因为我仔细读取了Matplotlib隐式使用的默认值，并将它们显式地设置了出来。事实上，在这个简短的例子中，还有更多我没有体现出来的默认选择。例如，刻度标签的字体系列、倾斜度、粗细和大小都可以在默认设置中进行配置。

#### 用户设置

请注意，我们也可以反其道而行之，在创建图形之前更改默认设置。这样，matplotlib将使用我们自定义的默认值。

---

**图 6.7**
**避免图表垃圾。** 我们有七个同等重要的样本系列，我们希望将它们全部显示出来以便进行视觉比较（具体的信号值应在别处给出）。左图展示了最糟糕的设计之一。所有曲线相互覆盖，不同的颜色（由软件糟糕地自动选择）无助于区分它们。图例框覆盖了部分图形，使得无法检查该区域是否有任何有趣的信息。刻度太多了：x标签相互重叠，无法阅读，三位数的精度似乎不携带任何重要信息。最后，网格没有帮助，因为（除其他批评外）它没有与信号对齐，考虑到样本点数量少，信号可以被视为离散的。右图采用了完全不同的布局，同时使用了纸张上的相同区域。系列被分成七个子图，每个子图显示一个系列，而其他系列则在主要系列后面非常浅地绘制。系列标签放在每个子图的左侧，避免了使用颜色和图例框。x刻度的数量减少到三个，一条细线为所有子图指示这三个值。最后，y刻度被完全移除，灰色背景框的高度表示[-1,+1]的范围（如果用于文章中，这也应在图注中说明）。(rules/rule-8.py)

在另一个工具中使用它。无论是绘制图表、设计实验方案还是绘制数据，都有开源工具可供你使用。它们只是在等待被发现和使用。下面是一小部分开源工具列表。

- **Matplotlib** 是一个Python绘图库，主要用于二维绘图，但也提供一些三维支持，它能以多种硬拷贝格式和跨平台的交互环境生成出版物质量的图形。它附带了一个庞大的示例库，几乎涵盖了所有科学领域。
- **R** 是用于统计计算和图形的语言和环境。R提供了广泛的统计（线性和非线性建模、经典统计检验、时间序列分析、分类、聚类等）和图形技术，并且具有高度的可扩展性。
- **Inkscape** 是一个专业的矢量图形编辑器。它允许你设计复杂的图形，例如，可用于改进脚本生成的图形，或读取PDF文件以提取图形并按你喜欢的方式进行转换。
- **TikZ and PGF** 是用于以编程方式创建图形的TeX包。TikZ构建在PGF之上，允许你以相当直观和简单的方式创建复杂的图形，如Tikz画廊所示。
- **GIMP** 是GNU图像处理程序。它是一个用于照片修饰、图像合成和图像创作等任务的应用程序。如果你需要快速修饰图像或添加一些图例或标签，GIMP是完美的工具。
- **ImageMagick** 是一个用于从命令行创建、编辑、组合或转换位图图像的软件套件。它可用于快速将图像转换为另一种格式，Fred Weinhaus庞大的[脚本画廊](https://www.imagemagick.org/script/gallery.php)几乎可以提供你可能想要实现的任何效果。
- **D3.js**（或简称D3，代表数据驱动文档）是一个JavaScript库，提供了一种简单的方法来创建和控制在Web浏览器中运行的交互式数据图形，如[画廊](https://d3js.org/#examples)所示。
- **Cytoscape** 是一个用于可视化复杂网络并将这些网络与任何类型的属性数据集成的软件平台。如果你的数据或结果非常复杂，cytoscape可能有助于减轻这种复杂性。
- **Circos** 最初是为可视化基因组数据而设计的，但可以从任何领域的数据创建图形。如果你有描述一个或多个尺度上关系或多层次注释的数据，Circos会很有用。

**图 6.8**
**信息胜于美观。** 这是一个极端的例子，其中信息特别清晰，即使图形的美学值得商榷。恐怖谷假说是机器人学领域的一个著名假说，它将我们对机器人的舒适度与机器人的拟人化程度联系起来。为了表达这种假设性质，使用了假设数据（$y = x^2 - 5e^{-5(x-2)^2}$），并且图形被赋予了草图外观（matplotlib上的xkcd滤镜），并搭配了卡通字体以增强整体效果。刻度标签也被移除，因为只有曲线的整体形状才重要。使用草图风格向观众传达了数据是近似的，并且重要的是更高层次的概念，而不是低层次的细节。(rules/rule-9.py)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_112_0.png)

图 7.3
使用 matplotlib 显式默认值绘制的正弦和余弦函数（源文件 defaults/defaults-step-2.py）

标准设置。结果如图 7.4 所示，其中我修改了一些设置。遗憾的是，并非所有设置都能通过这种方式修改。例如，标记的位置（`markevery`）目前还无法设置。

```
p["figure.figsize"] = 6,2.5
p["figure.edgecolor"] = "black"
p["figure.facecolor"] = "#f9f9f9"

p["axes.linewidth"] = 1
p["axes.facecolor"] = "#f9f9f9"
p["axes.ymargin"] = 0.1
p["axes.spines.bottom"] = True
p["axes.spines.left"] = True
p["axes.spines.right"] = False
p["axes.spines.top"] = False
```

```
p["font.sans-serif"] = ["Fira Sans Condensed"]

p["axes.grid"] = False
p["grid.color"] = "black"
p["grid.linewidth"] = .1

p["xtick.bottom"] = True
p["xtick.top"] = False
p["xtick.direction"] = "out"
p["xtick.major.size"] = 5
p["xtick.major.width"] = 1
p["xtick.minor.size"] = 3
p["xtick.minor.width"] = .5
p["xtick.minor.visible"] = True

p["ytick.left"] = True
p["ytick.right"] = False
p["ytick.direction"] = "out"
p["ytick.major.size"] = 5
p["ytick.major.width"] = 1
p["ytick.minor.size"] = 3
p["ytick.minor.width"] = .5
p["ytick.minor.visible"] = True

p["lines.linewidth"] = 2
p["lines.markersize"] = 5

fig = plt.figure(linewidth=1)
ax = plt.subplot(1,1,1,aspect=1)
ax.plot(X, C)
ax.plot(X, S)

plt.show()
```

#### 样式表

因此，更改默认设置是自定义图表样式的一种简便方法。但像我们之前那样在图表脚本内部编写这样的样式并不十分方便，这就是样式表发挥作用的地方。样式表是小的文本文件，以与主资源文件 `matplotlibrc` 中定义相同的方式描述（部分）设置：

```
figure.figsize: 6,2.5
figure.edgecolor: black
figure.facecolor: ffffff
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_114_0.png)

图 7.4
使用自定义默认值绘制的正弦和余弦函数（源文件 defaults/defaults-step-3.py）

```
axes.linewidth: 1
axes.facecolor: ffffff
axes.ymargin: 0.1
axes.spines.bottom: True
axes.spines.left: True
axes.spines.right: False
axes.spines.top: False
font.sans-serif: Fira Sans Condensed

axes.grid: False
grid.color: black
grid.linewidth: .1

xtick.bottom: True
xtick.top: False
xtick.direction: out
xtick.major.size: 5
xtick.major.width: 1
xtick.minor.size: 3
xtick.minor.width: .5
xtick.minor.visible: True

ytick.left: True
ytick.right: False
ytick.direction: out
ytick.major.size: 5
ytick.major.width: 1
ytick.minor.size: 3
ytick.minor.width: .5
ytick.minor.visible: True

lines.linewidth: 2
lines.markersize: 5
```

现在我们可以这样写：

```
plt.style.use("./mystyle.txt")

fig = plt.figure(linewidth=1)
ax = plt.subplot(1,1,1,aspect=1)
ax.plot(X, C)
ax.plot(X, S)
ax.set_yticks([-1,0,1])
```

#### 超越样式表

虽然样式表允许设置相当多的参数，但仍有大量其他内容可以更改以改善图表的样式，尽管我们无法使用样式表来完成。原因之一是这些设置特定于给定的图表，在样式表中设置它们没有意义。在正弦和余弦的例子中，我们可以利用我们正在处理三角函数这一事实，显式指定 x 轴刻度的位置和标签：

```
ax.set_yticks([-1,1])
ax.set_xticklabels(["-1", "+1"])

ax.set_xticks([-np.pi, -np.pi/2, np.pi/2, np.pi])
ax.set_xticklabels(["π-", "π-/2", "π+/2", "π+"])
```

我们还可以移动坐标轴线使其居中：

```
ax.spines['bottom'].set_position(('data',0))
ax.spines['left'].set_position(('data',0))
```

并在坐标轴末端添加一些箭头：

```
ax.plot(1, 0, ">k",
        transform=ax.get_yaxis_transform(), clip_on=False)
ax.plot(0, 1, "^k",
        transform=ax.get_xaxis_transform(), clip_on=False)
```

你可以在图 7.5 中看到结果。由此，你可以开始进一步完善图表。但请记住，虽然稍微调整参数是可以的，但你也可以为此浪费大量时间（相信我）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_116_0.png)

**图 7.5**
使用自定义默认值和微调绘制的正弦和余弦函数。（源文件 defaults/defaults-step-5.py）

#### 练习

从下面的代码开始，尝试仅通过修改 rc 设置来重现图 7.6。

```
python
fig = plt.figure()
ax = plt.subplot(1,1,1,aspect=1)
ax.plot(X, C, markevery=(0, 64), clip_on=False, zorder=10)
ax.plot(X, S, markevery=(0, 64), clip_on=False, zorder=10)
ax.set_yticks([-1,0,1])
ax.set_xticks([-np.pi, -np.pi/2, 0, np.pi/2, np.pi])
ax.set_xticklabels(["$\pi-$", "$\pi-/2$", "$0$", "$\pi+/2$", "$\pi+$"])
ax.spines['bottom'].set_position(('data',0))
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_117_0.png)

**图 7.6**
正弦和余弦的另一种渲染方式（解决方案 `defaults/defaults-exercice-1.py`）

### 8 尺寸、宽高比与布局

图表和子图的布局无疑是 matplotlib 最令人沮丧的方面之一，对于新用户来说，通常很难在不经过大量试错的情况下获得所需的布局。但这并非 matplotlib 特有的问题，实际上任何软件都同样困难（有些甚至更糟）。要理解为什么困难，有必要更好地理解其底层机制。

#### 图表和坐标轴的宽高比

当你创建一个新图表时，该图表具有特定的尺寸，要么隐式使用默认值（如前一章所述），要么通过 `figsize` 关键字显式指定。如果我们用图表的高度除以宽度，就得到了图表的宽高比。当你创建一个坐标轴时，你也可以指定一个宽高比，matplotlib 将强制执行该宽高比。在这里，我们遇到了第一个困难。你有一个具有给定宽高比的容器，你想在其中放入一个可能具有不同宽高比的项目，而 matplotlib 必须解决这些约束。图 8.1 展示了不同的情况：

A：图表宽高比为 1，坐标轴宽高比为 1，x 和 y 范围相等

```
fig = plt.figure(figsize=(6,6))
ax = plt.subplot(1,1,1, aspect=1)
ax.set_xlim(0,1), ax.set_ylim(0,1)
```

B：图表宽高比为 1/2，坐标轴宽高比为 1，x 和 y 范围相等

```
fig = plt.figure(figsize=(6,3))
ax = plt.subplot(1,1,1, aspect=1)
ax.set_xlim(0,1), ax.set_ylim(0,1)
```

C：图表宽高比为 1/2，坐标轴宽高比为 1，x 和 y 范围不同

```
fig = plt.figure(figsize=(6,3))
ax = plt.subplot(1,1,1, aspect=1)
ax.set_xlim(0,2), ax.set_ylim(0,1)
```

D：图表宽高比为 2，坐标轴宽高比为 1，x 和 y 范围相等

```
fig = plt.figure(figsize=(3,6))
ax = plt.subplot(1,1,1, aspect=1)
ax.set_xlim(0,1), ax.set_ylim(0,1)
```

E：图表宽高比为 1，坐标轴宽高比为 1，x 和 y 范围不同

```
fig = plt.figure(figsize=(6,6))
ax = plt.subplot(1,1,1, aspect=1)
ax.set_xlim(0,2), ax.set_ylim(0,1)
```

F：图表宽高比为 1，坐标轴宽高比为 0.5，x 和 y 范围相等

```
fig = plt.figure(figsize=(6,6))
ax = plt.subplot(1,1,1, aspect='auto')
ax.set_xlim(0,1), ax.set_ylim(0,1)
```

G：图表宽高比为 1/2，坐标轴宽高比为 1，x 和 y 范围不同

```
fig = plt.figure(figsize=(3,6))
ax = plt.subplot(1,1,1, aspect=1)
ax.set_xlim(0,1), ax.set_ylim(0,2)
```

H：图表宽高比为 1，坐标轴宽高比为 1，x 和 y 范围不同

```
fig = plt.figure(figsize=(6,6))
ax = plt.subplot(1,1,1, aspect='auto')
ax.set_xlim(0,1), ax.set_ylim(0,2)
```

I：图表宽高比为 1，坐标轴宽高比为 2，x 和 y 范围相等

```
fig = plt.figure(figsize=(6,6))
ax = plt.subplot(1,1,1, aspect='auto')
ax.set_xlim(0,1), ax.set_ylim(0,1)
```

图表的最终布局是一系列约束的结果，这使得预测最终结果变得困难。当你在同一图表上组合多个坐标轴时，这一点实际上更加明显，如图 8.2、8.3 和 8.4 所示。根据图表中什么最重要（宽高比、范围或尺寸），你会优先选择其中一种布局。无论如何，你现在应该已经

#### 坐标轴布局

既然我们已经了解了图形和坐标轴纵横比可能如何相互作用，现在是时候将我们的图形组织成子图了。我们在上一节中已经看到了一个例子，但现在让我们看看细节。确实存在几种不同的创建子图的方法，每种方法都有其优缺点。让我们以一个非常简单的例子为例，我们希望将两个坐标轴并排放置。为此，我们可以使用 `add_subplot`、`add_axes`、`GridSpec` 和 `subplot_mosaic`：

```python
fig = plt.figure(figsize=(6,2))

#### Using subplots
ax1 = fig.add_subplot(1,2,1)
ax2 = fig.add_subplot(1,2,2)

#### Using gridspecs
G = GridSpec(1,2)
ax1 = fig.add_subplot(G[0,0])
ax2 = fig.add_subplot(G[0,1])

#### Using axes
ax1 = fig.add_axes([0.1, 0.1, 0.35, 0.8])
ax2 = fig.add_axes([0.6, 0.1, 0.35, 0.8])

#### Using mosaic
ax1, ax2 = fig.add_mosaic("AB")
```

作为一般性建议，我鼓励用户使用 gridspec 方法，因为它与传统方法相比提供了更大的灵活性。例如，图 8.5 展示了一个漂亮且简单的 3x3 布局，但对每个坐标轴的相对纵横比控制不多，而在图 8.6 中，我们可以非常容易地为每个坐标轴指定不同的大小。

**图 8.5**
使用传统布局的子图。（源文件 layout/layout-classical.py）

**图 8.6**
使用 gridspec 布局的子图（源文件 layout/layout-gridspec.py）

gridspec 最大的难点在于正确设置坐标轴，即在正确的位置设置正确的大小，这取决于网格规范的初始划分，同时需要考虑不同的高度和宽度比例。让我们以图 8.7 为例，它展示了一个中等复杂的布局。问题是：我们如何划分它？对于单个坐标轴的小图像，我们需要一个单独的坐标轴吗？左侧的文本是在坐标轴内还是使用它们自己的坐标轴？确实有几种解决方案，图 8.8 展示了我选择设计此图的解决方案。子图和左侧标签有单独的坐标轴。还有一小行坐标轴用于标题，以确保子图都具有相同的大小。如果我在第一行子图上使用标题，这将改变它们与其他子图的相对大小。顶部的图例使用两个坐标轴，一个用于颜色图例，另一个用于详细说明。在这种情况下，我使用中央坐标轴，并在坐标轴外书写文本，指定这不需要被裁剪。

**图 8.7**
复杂布局（源文件 layout/complex-layout.py）

**图 8.8**
复杂布局结构（源文件 layout/complex-layout-bare.py）

#### 练习

**标准布局 1** 使用 gridspec，目标是重现图 8.9，其中颜色条与主坐标轴大小相同，其宽度是主坐标轴宽度的十分之一。

**图 8.9**
图像和颜色条（源文件 layout/standard-layout-1.py）

**标准布局 2** 使用 gridspec，目标是重现图 8.10，其中顶部和右侧的直方图与主坐标轴对齐。

**图 8.10**
散点图和直方图（源文件 layout/standard-layout-2.py）

### 9 装饰元素

装饰元素指的是你可以添加到图形中以美化或使其更清晰的所有额外元素。装饰元素包括标准元素，如图例、注释、颜色条、文本，但你也可以为你的图形设计自己的特定元素。例如，图 9.1 展示了标准元素（注释和文本）以及特定元素（使用垂直标记在 x 轴上报告的根）的混合。

**图 9.1** 贝塞尔函数（源文件：ornaments/bessel-functions.py）。

你可以添加到图形中的装饰元素数量没有理论限制。但是，你必须确保你的图形仍然易于阅读，不会过于杂乱。

#### 图例

图例非常容易使用，只需要用户为绘图命名。Matplotlib 会自动处理图例的放置（这确实很棘手，因此可能会失败）并显示必要的信息（见图 9.2）。图例提供了多个选项，允许你控制图例的各个方面，即使大多数情况下，一个简单的 `legend()` 调用就足够了，如下所示：

```python
fig = plt.figure(figsize=(6,2.5))
ax = plt.subplot()

X = np.linspace(-np.pi, np.pi, 256, endpoint=True)
ax.plot(X, np.cos(X), label="cosine")
ax.plot(X, np.sin(X), label="sine")
ax.legend()

plt.show()
```

**图 9.2**
常规图例（源文件：ornaments/legend-regular.py）。

然而，在某些情况下，图例可能不是添加信息的最合适方式。例如，当你有多个绘图时，读者在绘图和图例之间来回切换可能会变得乏味。一种替代方法是直接在绘图上添加信息，如图 9.3 所示。

该图介绍了四种直接标记绘图的不同方式，尽管没有最佳替代方案，因为它确实取决于数据。对于显示的正弦/余弦示例（相当简单），这四种解决方案都是合适的，但当用于真实数据时，可能没有一种替代方案适合数据。在这种情况下，你可能需要一种替代的数据标记方式，或者你可能需要将图形分成多个绘图。

**图 9.3**
替代图例（源文件：ornaments/legend-alternatives.py）。

#### 标题和标签

我们已经使用 `set_title`、`set_xlabel` 和 `set_ylabel` 方法操作了标题和标签。当不带任何额外参数使用时，它们做得相当好，它们的放置通常对大多数图形来说都很好。尽管如此，可以调整各种参数来美化图形，如图 9.4 所示。在这个例子中，我只是将标签移动得更靠近坐标轴，并注意移除了中心刻度，否则它会与标签冲突。对于标题，我只是将其向右移动，并相应地移动了图例框（使用两列），即放在标题下方。这里没什么复杂的，但我认为结果在视觉上更令人愉悦。

**图 9.4**
常规标题（源文件：`ornaments/title-regular.py`）。

在某些情况下（例如会议海报），你可能需要标题更引人注目一些，如图 9.5 所示。这可以通过使用 `make_axes_locatable` 方法划分每个坐标轴，并为实际标题保留 15% 的高度来实现。在这个图中，我还插入了使用 Latex 的完全对齐文本，这可以被视为另一种形式的（高级）装饰。

#### 注释

注释可能是 matplotlib 中最难处理的对象。原因是它涉及许多不同的概念，导致潜在的参数数量很多。此外，还有一个额外的困难，因为注释涉及以点为单位表示大小的文本。最终，你可能需要混合使用像素、点、分数或数据单位的绝对或相对坐标。如果你再加上你可以注释任何具有任何类型投影的坐标轴，你现在就能理解为什么 annotate 方法提供了这么多参数。

标注图形最简单的方法是将标签添加在非常靠近要标注的点的位置，如图9.6所示。在这张图中，我特意为标签添加了白色轮廓，使其无论数据分布如何都能保持可读性。然而，如果点太多，所有不同的标签最终可能会使图形变得杂乱，并隐藏潜在的重要信息。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_138_0.png)

**图 9.6**
直接标注（来源：ornaments/annotation-direct.py）。

另一种方法是将标签推到图形的侧面，并使用虚线建立点与标签之间的连接，如图9.7所示。但这远非自动化，为了设计这张图，我几乎计算了所有内容。首先，为了使线条不相互交叉，我对要标注的点进行了排序：

```python
X = np.random.normal(0, .35, 1000)
Y = np.random.normal(0, .35, 1000)
ax.scatter(X, Y, edgecolor="None", facecolor="C1", alpha=0.5)

I = np.random.choice(len(X), size=5, replace=False)
Px, Py = X[I], Y[I]
I = np.argsort(Y[I])[::-1]
Px, Py = Px[I], Py[I]
```

基于这些点，我能够使用相当复杂的连接样式对它们进行标注：

```python
y, dy = .25, 0.125
style = "arc,angleA=-0,angleB=0,armA=-100,armB=0,rad=0"
for i in range(len(I)):
    ax.annotate("Point " + chr(ord("A")+i),
                xy = (Px[i], Py[i]),    xycoords='data',
                xytext = (1.25, y-i*dy),  textcoords='data',
                arrowprops=dict(arrowstyle="->", color="black",
                                linewidth=.75,
                                shrinkA=20, shrinkB=5,
                                patchA=None, patchB=None,
                                connectionstyle=style))
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_139_0.png)

**图 9.7**
侧面标注（来源：ornaments/annotation-side.py）。

也可以使用连接补丁标注坐标轴外的对象，如图9.8所示。在这个例子中，我创建了几个矩形来显示某些点周围的感兴趣区域，并创建了到相应缩放坐标轴的连接。请注意连接如何从矩形的外部开始，这是标注提供的一个很好的特性：你可以指定要标注对象的性质（通过提供一个补丁），matplotlib会负责将连接的起点放在补丁的边界上。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_140_0.png)

**图 9.8**
缩放标注（来源：ornaments/annotation-zoom.py）。

#### 练习

现在轮到你通过尝试重现图9.9来实验装饰了，该图展示了几个装饰，包括左侧和底部的一个自定义装饰。这个装饰提供了一种快速显示体重和身高各自分布的方法，可以使用带有大垂直和水平标记的散点图来渲染。

#### 按性别和年龄划分的身高与体重分布（模拟数据）

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_141_0.png)

图 9.9 优雅的散点图（来源：ornaments/elegant-scatter.py）。

## III 高级概念

### 10 动画

使用matplotlib的动画框架可以非常容易地创建动画。让我们从一个非常简单的动画开始。我们想制作一个动画，其中正弦和余弦函数在屏幕上逐步绘制。为此，我们首先需要告诉matplotlib我们想制作一个动画，然后我们必须指定在每一帧要绘制什么。一个常见的错误是在每一帧重新绘制所有内容，这会使整个过程非常慢。相反，我们可以只更新必要的部分，因为我们知道（在我们的例子中）很多东西在帧与帧之间不会改变。对于线图，我们将使用`set_data`方法来更新绘图，matplotlib会处理其余部分。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

fig = plt.figure(figsize=(7,2), dpi=100)
ax = plt.subplot()

X = np.linspace(-np.pi, np.pi, 256, endpoint=True)
C, S = np.cos(X), np.sin(X)
line1, = ax.plot(X, C, marker="o", markevery=[-1],
                 markeredgecolor="white")
line2, = ax.plot(X, S, marker="o", markevery=[-1],
                 markeredgecolor="white")

def update(frame):
    line1.set_data(X[:frame], C[:frame])
    line2.set_data(X[:frame], S[:frame])

ani = animation.FuncAnimation(fig, update, interval=10)
plt.show()
```

注意随着动画移动的终点标记。原因是我们指定了在末尾的单个标记（`markevery=[-1]`），这样每次我们设置新数据时，标记会自动更新并随动画移动。参见图10.1。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_146_0.png)

**图 10.1**
正弦余弦动画的快照（来源：`chapter-12/sine-cosine.py`）。

如果我们现在想保存这个动画，matplotlib可以创建一个电影文件，但选项相当有限。一个更好的解决方案是使用外部库，如`FFMpeg`，它在大多数系统上都可用。安装后，我们可以使用专用的`FFMpegWriter`，如下所示：

```python
writer = animation.FFMpegWriter(fps=30)
anim = animation.FuncAnimation(fig, update, interval=10, frames=len(X))
anim.save("sine-cosine.mp4", writer=writer, dpi=100)
```

你可能已经注意到，当我们保存电影时，动画不会立即开始，因为实际上有一个对应于电影创建的延迟。对于正弦和余弦，延迟相当短，这不是什么问题。然而，对于长而复杂的动画，这个延迟可能变得相当显著，因此有必要跟踪其进度。所以让我们使用`tqdm`库添加一些信息。

```python
from tqdm.autonotebook import tqdm
bar = tqdm(total=len(X))
anim.save("../data/sine-cosine.mp4", writer=writer, dpi=300,
          progress_callback = lambda i, n: bar.update(1))
bar.close()
```

创建时间保持不变，但至少现在我们可以检查它有多慢或多快。以下是动画的一些输出：

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_147_0.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_147_1.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_147_2.png)

**图 10.2**
正弦/余弦动画的静帧（来源 animation/sine-cosine.py）。

#### 制造下雨效果

一个非常简单的雨效果可以通过在图形上随机放置小的、不断增长的圆环来获得。当然，它们不会永远增长，因为涟漪应该随时间减弱。为了模拟这种现象，我们可以使用随着圆环增长而变得越来越透明的颜色，直到它不再可见。此时，我们移除圆环并创建一个新的。第一步是创建一个空白图形。

```python
fig = plt.figure(figsize=(6,6), facecolor='white', dpi=50)
ax = fig.add_axes([0,0,1,1], frameon=False, aspect=1)
ax.set_xlim(0,1), ax.set_xticks([])
ax.set_ylim(0,1), ax.set_yticks([])
```

然后我们创建一个空的散点图，但我们注意设置线宽（0.5）和面颜色（"None"），这些将应用于任何新数据。

```python
scatter = ax.scatter([], [], s=[], lw=0.5,
                     edgecolors=[], facecolors="None")
```

接下来，我们需要创建几个圆环。为此，我们可以使用通常用于可视化点云的散点图对象，但我们也可以通过指定没有面颜色来使用它绘制圆环。我们还必须注意每个圆环的初始大小和颜色，以便所有大小都在最小和最大大小之间。此外，我们需要确保最大的圆环几乎是透明的。

```python
n = 50
R = np.zeros(n, dtype=[ ("position",  float, (2,)),
                       ("size",      float, (1,)),
                       ("color",     float, (4,)) ])
R["position"] = np.random.uniform(0, 1, (n,2))
R["size"] = np.linspace(0, 1, n).reshape(n,1)
R["color"][:,:3] = np.linspace(0, 1, n)
```

现在，我们需要为动画编写更新函数。我们知道在每个时间步，每个圆环都应该增长并变得更透明，而最大的圆环应该完全透明，因此被移除。当然，我们不会实际移除最大的圆环，而是重新利用它来设置一个新的圆环在新的随机位置，具有标称大小和颜色。因此，我们保持圆环数量恒定。

```python
def rain_update(frame):
    global R, scatter

    # 每个圆环的透明度增加
    R["color"][:,:3] = np.maximum(0, R["color"][:,:3] - 1/len(R))

    # 每个圆环的大小增加
    R["size"] += 1/len(R)

    # 重置最后一个圆环
    i = frame % len(R)
    R["position"][i] = np.random.uniform(0, 1, 2)
    R["size"][i] = 0
```

```python
R["color"][i,3] = 1

#### 相应地更新散点对象
scatter.set_edgecolors(R["color"])
scatter.set_sizes(1000*R["size"].ravel())
scatter.set_offsets(R["position"])
```

最后一步是告诉 matplotlib 将此函数用作动画的更新函数并显示结果（或将其保存为影片）：

```python
animation = animation.FuncAnimation(fig, rain_update,
                                    interval=10, frames=200)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_149_0.png)

#### 在地球上可视化地震

我们现在将使用降雨动画来可视化过去30天内地球上的地震。美国地质调查局地震灾害计划是国家地震灾害减少计划的一部分，并在其网站上提供多项数据。这些数据根据地震震级进行排序，从仅显著地震到所有地震，无论大小。你会惊讶于地球上每小时发生的轻微地震数量。由于这对我们来说数据量过大，我们将坚持使用震级 > 4.5 的地震。在撰写本文时，这已经代表了过去30天内超过300次地震。

第一步是读取和转换数据。我们将使用 urllib 库，它允许我们打开和读取远程数据。网站上的数据使用 CSV 格式，其内容由第一行给出：

```
time,latitude,longitude,depth,mag,magType,nst,gap,dmin,rms,...
2015-08-17T13:49:17.320Z,37.8365,-122.2321667,4.82,4.01,mw,...
2015-08-15T07:47:06.640Z,-10.9045,163.8766,6.35,6.6,mwp,...
```

我们只对纬度、经度和震级感兴趣，因此我们不会解析事件发生的时间。

```python
import urllib
import numpy as np

#### -> http://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php
feed = "http://earthquake.usgs.gov/" \
    + "earthquakes/feed/v1.0/summary/"

#### 震级 > 4.5
url = urllib.request.urlopen(feed + "4.5_month.csv")

#### 震级 > 2.5
#### url = urllib.request.urlopen(feed + "2.5_month.csv")

#### 震级 > 1.0
#### url = urllib.request.urlopen(feed + "1.0_month.csv")

#### 读取和存储数据
data = url.read().split(b'\n')[+1:-1]
E = np.zeros(len(data), dtype=[('position', float, (2,)),
                              ('magnitude', float, (1,))])

for i in range(len(data)):
    row = data[i].split(b',')
    E['position'][i] = float(row[2]),float(row[1])
    E['magnitude'][i] = float(row[4])
```

我们需要绘制地球以精确显示地震中心的位置，并将纬度/经度转换为 matplotlib 可以处理的坐标。幸运的是，有一个 cartopy 库，它安装起来并不那么简单，但使用起来非常容易。

第一步是定义一个投影，将地球绘制到屏幕上。存在许多不同的投影，但我们将使用等距圆柱投影，这对于像我这样的非专业人士来说相当标准。

```python
import cartopy.crs as ccrs
import matplotlib.pyplot as plt

fig = plt.figure(figsize=(10,5))
ax = plt.axes(projection=ccrs.PlateCarree())
ax.coastlines()

plt.show()
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_151_0.png)

我们现在可以调整降雨动画以显示地震。为此，我们只需在散点图中添加一个 `transform`，这样坐标就会自动转换（由 cartopy 完成）。

```python
scatter = ax.scatter([], [], transform=ccrs.PlateCarree())
```

#### 场景化动画

我们已经了解了动画的基本原理。现在是时候为我们的动画定义一个更精细的场景了。为此，我们将玩转流体模拟，因为它很有趣。在 `animation/fluid.py` 中，你会找到由 Gregory Johnson 基于 Joe Stam 的论文编写的稳定流体模拟实现。

我修改了原始脚本，并编写了一个 `inflow` 方法，该方法在给定位置（角度）定义一个源。在每一帧中，我们希望定义活动源，以便整体动画显示一系列发射源。

在下面的场景中，我任意定义了一个旋转的源序列，以最大化中心的混合效果，但你也可以想象将此动画与某些音乐同步。

```python
import numpy as np
from fluid import Fluid, inflow
from scipy.special import erf
import matplotlib.pyplot as plt
import matplotlib.animation as animation

shape = 256, 256
duration = 500
fluid = Fluid(shape, 'dye')
inflows = [inflow(fluid, x)
           for x in np.linspace(-np.pi, np.pi, 8, endpoint=False)]

#### 动画设置
fig = plt.figure(figsize=(5, 5), dpi=100)
ax = fig.add_axes([0, 0, 1, 1], frameon=False)
ax.set_xlim(0, 1); ax.set_xticks([]);
ax.set_ylim(0, 1); ax.set_yticks([]);
im = ax.imshow( np.zeros(shape), extent=[0, 1, 0, 1],
                vmin=0, vmax=1, origin="lower",
                interpolation='bicubic', cmap=plt.cm.RdYlBu)

#### 动画场景
scenario = []
for i in range(8):
    scenario.extend( [[i]]*20 )
scenario.extend([[0,2,4,6]]*30)
scenario.extend([[1,3,5,7]]*30)

#### 动画更新
def update(frame):
    frame = frame % len(scenario)
    for i in scenario[frame]:
        inflow_velocity, inflow_dye = inflows[i]
        fluid.velocity += inflow_velocity
        fluid.dye += inflow_dye
    divergence, curl, pressure = fluid.step()
    Z = curl
    Z = (erf(Z * 2) + 1) / 4

    im.set_data(Z)
    im.set_clim(vmin=Z.min(), vmax=Z.max())

anim = animation.FuncAnimation(fig, update, interval=10, frames=
    duration)
plt.show()
```

请注意，在更新函数中，我注意更新颜色映射的限制。这是必要的，因为显示的图像是动态的，最小值和最大值可能在帧与帧之间变化。如果你不这样做，可能会出现闪烁。

你也可以有更精细的场景，例如下面的示例，它是对 dark horse analytics 最初设计的动画的重制。

#### 练习

本练习的目标是创建一个动画，展示利萨如曲线是如何生成的。图10.8显示了动画的静态帧。请确保尝试复制完全相同的样式。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_154_0.png)

**图10.6**
流体模拟（来源：`animation/fluid-animation.py`）。

##### 少即是多

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_0.png)

##### 移除背景

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_1.png)

##### 移除冗余标签

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_2.png)

##### 移除边框

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_3.png)

##### 减少颜色

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_4.png)

##### 移除特殊效果

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_5.png)

##### 移除加粗

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_6.png)

##### 减淡标签

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_7.png)

##### 减淡线条

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_8.png)

##### 或移除线条

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_9.png)

##### 直接标签

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_10.png)

##### 少即是多

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_155_11.png)

**图10.7**
少即是多（来源：animation/less-is-more.py）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_156_0.png)

**图10.8**
利萨如曲线（来源：animation/lissajous.py）。

### 11 进入3D

Matplotlib 拥有一个非常出色的3D接口，具有许多功能（和一些限制），在用户中相当受欢迎。然而，3D 对于某些用户（或者可能是大多数用户）来说仍然被认为是某种黑魔法。因此，我想在本章中解释，一旦你理解了一些概念，3D 渲染真的很容易。为了证明这一点，我们将用60行 Python 和一个 matplotlib 调用来渲染上面的兔子。也就是说，不使用3D轴。

#### 加载兔子

首先，我们需要加载我们的模型。我们将使用斯坦福兔子的简化版本。该文件使用 wavefront 格式，这是最简单的格式之一，所以让我们编写一个非常简单（但容易出错）的加载器，它将仅为此特定模型完成工作。否则，你可以使用 meshio 库。

```python
V, F = [], []
with open("bunny.obj") as f:
    for line in f.readlines():
        if line.startswith('#'): continue
        values = line.split()
        if not values: continue
        if values[0] == 'v':
            V.append([float(x) for x in values[1:4]])
        elif values[0] == 'f':
            F.append([int(x) for x in values[1:4]])
V, F = np.array(V), np.array(F)-1
```

V 现在是一组顶点（如果你愿意，可以是3D点），F 是一组面（=三角形）。每个三角形由相对于顶点数组的3个索引描述。现在，让我们归一化顶点，使整个兔子适合

#### 透视投影

我们刚刚完成的渲染实际上是正交投影，而之前的兔子模型使用的是透视投影：

在这两种情况下，定义投影的正确方法是首先定义一个视锥体，即我们希望在屏幕上渲染的三维空间中的体积。为此，我们需要考虑6个裁剪平面（左、右、上、下、远、近），它们相对于相机围成视锥体。如果我们定义了相机位置和观察方向，每个平面都可以用一个标量来描述。一旦我们有了这个视锥体，就可以使用正交投影或透视投影将其投影到屏幕上。

幸运的是，这些投影方法广为人知，并且可以用4x4矩阵来表示：

```python
def frustum(left, right, bottom, top, znear, zfar):
    M = np.zeros((4, 4), dtype=np.float32)
    M[0, 0] = +2.0 * znear / (right - left)
    M[1, 1] = +2.0 * znear / (top - bottom)
    M[2, 2] = -(zfar + znear) / (zfar - znear)
    M[0, 2] = (right + left) / (right - left)
    M[2, 1] = (top + bottom) / (top - bottom)
    M[2, 3] = -2.0 * znear * zfar / (zfar - znear)
    M[3, 2] = -1.0
    return M

def perspective(fovy, aspect, znear, zfar):
    h = np.tan(0.5*radians(fovy)) * znear
    w = h * aspect
    return frustum(-w, w, -h, h, znear, zfar)
```

对于透视投影，我们还需要指定一个视角（aperture angle），它（大致）决定了近平面相对于远平面的大小。因此，视角越大，产生的“变形”就越多。

然而，如果你观察上面的两个函数，你会发现它们返回的是4x4矩阵，而我们的坐标是3维的。那么如何使用这些矩阵呢？答案是齐次坐标。简而言之，齐次坐标最适合处理三维空间中的变换和投影。在我们的例子中，因为我们处理的是顶点（而不是向量），我们只需要为所有顶点添加第四个坐标（w），其值为1。然后，我们就可以使用点积来应用透视变换。

```python
V = np.c_[V, np.ones(len(V))] @ perspective(25,1,1,100).T
```

最后一步，我们需要重新归一化齐次坐标。这意味着我们将每个变换后的顶点除以其最后一个分量（w），使得每个顶点的w值始终为1。

```python
V /= V[:,3].reshape(-1,1)
```

现在，我们可以在图11.4中查看结果，它看起来完全错误。

它看起来是错的，因为相机实际上位于兔子内部。为了获得正确的渲染效果，我们需要将兔子移离相机，或者将相机移离兔子。我们选择后者。相机当前位于(0,0,0)，并沿着z轴正方向观察（由于视锥体变换）。因此，我们需要在透视变换之前，将相机沿z轴负方向稍微移动一点。

```python
V = V - (0,0,3.5)
V = np.c_[V, np.ones(len(V))] @ perspective(25,1,1,100).T
V /= V[:,3].reshape(-1,1)
```

修正后的输出如图11.5所示。

#### 模型、视图、投影（MVP）

可能不太明显，但最后的渲染实际上是一个透视变换。为了使其更明显，我们将旋转兔子。为此，我们需要一些旋转矩阵（4x4），同时我们也可以定义平移矩阵：

```python
def translate(x, y, z):
    return np.array([[1, 0, 0, x],
                     [0, 1, 0, y],
                     [0, 0, 1, z],
                     [0, 0, 0, 1]], dtype=float)

def xrotate(theta):
    t = np.pi * theta / 180
    c, s = np.cos(t), np.sin(t)
    return np.array([[1, 0,  0, 0],
                     [0, c, -s, 0],
                     [0, s,  c, 0],
                     [0, 0,  0, 1]], dtype=float)

def yrotate(theta):
    t = np.pi * theta / 180
    c, s = np.cos(t), np.sin(t)
    return  np.array([[ c, 0, s, 0],
                      [ 0, 1, 0, 0],
                      [-s, 0, c, 0],
                      [ 0, 0, 0, 1]], dtype=float)
```

现在，我们将要应用的变换分解为模型（局部变换）、视图（全局变换）和投影，这样我们就可以计算一个全局MVP矩阵，一次性完成所有操作：

```python
model = xrotate(20) @ yrotate(45)
view  = translate(0,0,-3.5)
proj  = perspective(25, 1, 1, 100)
MVP   = proj  @ view  @ model
```

现在我们这样写：

```python
V = np.c_[V, np.ones(len(V))] @ MVP.T
V /= V[:,3].reshape(-1,1)
```

你应该能得到图11.6所示的结果。

现在让我们稍微调整一下视角，以便你能看到区别（见图11.7）。注意，我们还需要调整到相机的距离，以使兔子具有相同的视觉大小。

#### 深度排序

现在让我们尝试填充三角形，看看会发生什么（图11.8）。

如你所见，结果完全错误。问题在于PolyCollection按照给定的顺序绘制三角形，而我们希望它们从后到前绘制。这意味着我们需要根据它们的深度进行排序。好消息是，我们在应用MVP变换时已经计算了这些信息。它存储在新的z坐标中。然而，这些z值是基于顶点的，而我们需要对三角形进行排序。因此，我们将取z值的平均值作为三角形深度的代表。如果三角形相对较小且不相交，这种方法效果非常好：

```python
T = V[:,:,2]
Z = -V[:,:,2].mean(axis=1)
I = np.argsort(Z)
T = T[I,:]
```

现在一切都正确渲染了，如图11.9所示。

让我们使用深度缓冲添加一些颜色。我们将根据每个三角形的深度为其着色。PolyCollection对象的妙处在于，你可以使用numpy数组指定每个三角形的颜色，所以我们就这么做：

```python
zmin, zmax = Z.min(), Z.max()
Z = (Z-zmin)/(zmax-zmin)
C = plt.get_cmap("magma")(Z)
I = np.argsort(Z)
```

### 12 架构与优化

尽管深入理解 matplotlib 的架构并非使用它的必要条件，但了解其架构的一些知识对于优化速度、内存乃至渲染效果仍然很有帮助。

#### 透明度级别

我们已经了解了如何在散点图中使用透明度来感知数据密度。如果你的数据量不是太大，这种方法效果相当不错。但“太大”具体指多少呢？很难给出一个确切的界限，因为它取决于许多参数，例如图形的大小、标记的形状和大小以及 alpha 级别（即透明度）。对于后者，颜色的透明度实际上存在一个极限，恰好是 0.002（= 1/500）。这意味着，如果你绘制 500 个透明度为 0.002 的黑色点，你会得到一个近乎黑色的标记，如图 12.1 所示。

对于 500 个点来说，它并非完全黑色，因为这也取决于内部 alpha 合成的计算方式，但它提供了一个有用的近似值。知道这个极限的存在，可以解释为什么当你有大量数据时，在密集区域会得到实心颜色。图 12.2 说明了这一点，其中数据量分别为 10,000、100,000 和 1,000,000。对于 10,000 和 100,000 个点，我们可以调整透明度级别来显示密集区域的位置。在这种情况下，这是一个简单的正态分布，我们可以观察到中心区域颜色更深。对于一百万个点，我们达到了透明度技巧的极限（alpha=0.002），现在我们得到了一个隐藏信息的中心暗斑。

**图 12.2**
散点图、hist2d 和 hexbin（来源：optimization/scatters.py）。

这意味着我们需要一种新的策略来显示数据。幸运的是，matplotlib 提供了 hist2d 和 hexbin，它们都将点聚合到 bin 中（方形或六边形），最终根据 bin 中的数量进行着色。这允许可视化任意数量数据点的密度，而无需操作标记的大小和/或透明度。你现在可以重现 Todd W. Schneider 关于纽约市出租车出行的惊人可视化（Analyzing 1.1 Billion NYC Taxi and Uber Trips, with a Vengeance）。

Alpha 合成在折线图中会引发其他类型的问题，特别是当图形自我覆盖时，如图 12.4 所示的高频信号示例。该信号是两个不同频率正弦波的乘积，表达式为：

```
xmin, xmax = 0*np.pi, 5*np.pi
ymin, ymax = -1.1, +1.1
def f(x): return np.sin(np.power(x,3)) * np.sin(x)
X = np.linspace(xmin,xmax,10000)
Y = f(X)
```

当我们绘制这个信号时，可以看到线条密度从左到右变得越来越高。在图形右侧附近，频率最高，实际上高于屏幕分辨率，以至于连续波之间没有空白。然而，当我们使用带有一定透明度的常规绘图（图 12.4 的第一行）时，我们看不到颜色的变化（尽管我们可能期望图形自我覆盖）。原因是 matplotlib 渲染引擎会注意不重绘属于同一图形的区域，如下图所示：

**图 12.3**
自我覆盖示例（来源：optimization/self-cover.py）。

这解释了为什么图 12.4 中没有颜色变化。为了抵消这种效果，我们可以使用由单个线段组成的线集合来渲染相同的图形。在这种情况下，每个线段被单独考虑，并会影响其他线段。这对应于图中的第二行，现在我们可以观察到颜色的变化，右侧颜色更深，表明频率更高。

我们也可以采用完全不同的策略，即对信号进行多重采样，这是信号处理中的标准技术。我没有绘制信号，而是创建了一个具有足够分辨率的空图像，对于该图像的每个点（像素），我考虑了 8 个随机但紧密分布在该点周围的采样点来决定其值。这当然比常规绘图慢，但渲染更忠实于信号，如第三行所示。

**图 12.4**
高频信号。（来源：optimization/multisample.py）。

#### 加速渲染

渲染给定图形的整体速度取决于许多 matplotlib 内部因素，了解这些因素很有好处。尽管在大多数情况下渲染速度相当不错，但当你有大量对象时，情况可能会明显恶化，我们在之前的散点图示例中已经体验过这种减速。你可能已经注意到有两种渲染散点图的方法。要么使用仅带标记的 plot 命令，要么使用专用的 scatter 命令。这两种方法相似但又不同。如果你需要一个标记大小、形状和颜色都相同的散点图，那么你可以使用更快的 plot 命令（大约快两倍）。对于任何其他情况，应使用 scatter 命令。我们可以尝试使用以下代码测量准备一百万个散点图所需的时间：

**图 12.5**
散点图基准测试（来源：`optimization/scatter-benchmark.py`）。

顺便说一句，你可能已经注意到 plot（`markersize=2`）和 scatter（`s=2**2`）在大小上的差异。原因是 plot 中标记的大小以点为单位测量，而 scatter 中标记的大小以平方点为单位测量。

对于折线图，不同渲染方案之间的速度差异可能是巨大的，如图 12.6 所示。在这个例子中，我使用 1,000 次调用 plot 方法（左）、一次 plot 调用（中，各线段坐标用 `None` 分隔）和一个线集合（右）绘制了 1,000 条线段。在这个特定情况下，渲染方法的选择会产生很大差异，因此对于大量线条，你的渲染可能需要几秒钟或几分钟。请注意，最快的渲染（统一 plot，中）由于没有自我覆盖（如前所述），与其他方法并不完全等效。

**图 12.6**
折线图基准测试（来源：optimization/line-benchmark.py）。

#### 文件大小

根据你保存图形的格式，生成的文件可能相对较小，但也可能非常大，达到几兆字节，这与脚本的复杂性无关，而与细节量或元素数量有关。让我们考虑以下脚本：

```
plt.scatter(np.random.rand(n=int(1e6)), np.random.rand(n=int(1e6)))
plt.savefig("vector.pdf")
```

生成的文件大小约为 15 兆字节。文件如此之大的原因是 PDF 格式是矢量格式。这意味着需要编码每个点的坐标。在我们的例子中，我们有一百万个点，每个点有两个浮点坐标。如果我们考虑一个浮点数由 4 字节表示，那么仅存储坐标就需要 8,000,000 字节。如果我们再添加单独的颜色（4 字节，RGBA）和大小（1 个浮点数，4 字节），很容易达到 16 兆字节。

现在让我稍微修改一下代码：

```
plt.scatter(np.random.rand(n=int(1e6)), np.random.rand(n=int(1e6)),
            rasterized=True)
plt.savefig("vector.pdf", dpi=600)
```

新文件大小约为 50 千字节，质量大致相当，尽管它不再是纯矢量格式。事实上，

#### 多线程渲染

Matplotlib 并不原生支持多线程渲染，但仍然可以实现。最常见的情况是需要渲染多个不同的图表。在这种情况下，真正的难点并不存在，只需同时启动多个线程即可。更有趣的是使用多线程渲染来生成单个图形。为此，我们需要将图形分割成不同的、不重叠的部分，以便每个部分可以独立渲染。例如，考虑一个完整范围为 xlim=[0,9] 和 ylim=[0,9] 的图形。在这种情况下，我们可以相当容易地定义 9 个不重叠的部分：

```python
X = np.random.normal(4.5, 2, 5_000_000)
Y = np.random.normal(4.5, 2, 5_000_000)

extents = [[x,x+3,y,y+3] for x in range(0,9,3)
                    for y in range(0,9,3)]
```

对于每个部分，我们可以使用 Figure Canvas 绘制一个离线图形，并将结果保存为图像：

```python
def plot(extent):
    xmin, xmax, ymin, ymax = extent
    fig = Figure(figsize=(2,2))
    canvas = FigureCanvas(fig)
    ax = fig.add_axes([0,0,1,1], frameon=False,
                      xlim = [xmin,xmax], xticks=[],
                      ylim = [ymin,ymax], yticks=[])
    epsilon = 0.1
    I = np.argwhere((X >= (xmin-epsilon)) &
                    (X <= (xmax+epsilon)) &
                    (Y >= (ymin-epsilon)) &
                    (Y <= (ymax+epsilon)))
    ax.scatter(X[I], Y[I], 3, clip_on=False,
               color="black", edgecolor="None", alpha=.0025)
    canvas.draw()
    return np.array(canvas.renderer.buffer_rgba())
```

请注意，我小心地选择了在给定范围内（模 epsilon）的 X 和 Y。这一点非常重要，因为我们不希望在每个子部分中绘制所有数据。否则，这会拖慢速度。

我们现在可以使用多个 imshow 将所有部分重新组合在一起：

```python
from multiprocessing import Pool

extents = [[x,x+3,y,y+3] for x in range(0,9,3)
                           for y in range(0,9,3)]
pool = Pool()
images = pool.map(plot, extents)
pool.close()

fig = plt.figure(figsize=(6,6))
ax = plt.subplot(xlim=[0,9], ylim=[0,9])
for img, extent in zip(images, extents):
    ax.imshow(img, extent=extent, interpolation="None")

plt.show()
```

如果你查看图 12.7 中的结果，你可以观察到不同部分的无缝拼接。如果你将 epsilon 值设置为零，你会观察到不同部分之间出现白色空隙。原因是，如果你强制执行非常严格的裁剪，中心在范围之外的标记将不会被绘制，而它可能因为其大小而重叠。

这种多线程渲染的实现并非完全直接，因为它取决于将图形分割成独立元素的可能性。然而，如果你有一个非常复杂的图表，需要几分钟才能渲染，那么这是一个值得探索的选项。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_181_0.png)

**图 12.7**
多线程渲染（来源：optimization/multithread.py）。

### 13 图形库

除了用于科学可视化之外，matplotlib 也是一个用于在 Python 中创建静态、动画和交互式可视化的综合库，正如网站上所写的那样。换句话说，matplotlib 是一个图形库，几乎可以用于任何目的，尽管性能可能因应用程序而异，取决于渲染的复杂性。这种多功能性可以由许多低级对象的存在来解释，这些对象允许生成几乎任何渲染，并由许多标准操作支持，如图 13.1 所示。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_183_0.png)

**图 13.1**
多边形裁剪（来源：beyond/polygon-clipping.py）。

这是一个展示 matplotlib 在多边形和裁剪方面能力的第一个例子。正如你在图 13.1 中看到的，裁剪允许渲染两个多边形的任何组合。

这种裁剪也可以用于常规图形，以产生一些有趣的效果，如图 13.2 所示。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_184_0.png)

**图 13.2**
多边形裁剪（来源：beyond/interactive-loupe.py）。

#### Matplotlib 地牢

如果你曾经玩过角色扮演游戏（尤其是《龙与地下城》），你可能遇到过“戴森阴影线”，如图 13.5 所示（查看墙壁的外边界）。这种阴影线非常独特，能立即识别出该平面是某种地牢。这种阴影线最初由 Dyson Logos 设计，他很友善地解释了他是如何（手工）绘制它的。那么问题来了，如何使用 matplotlib 来复制它呢？

实际上这并不太难，但也并非完全直接，因为我们必须注意几个细节才能获得良好的结果。起点是一个随机的二维分布，其中点需要彼此不太接近。为了实现这样的结果，可以使用 Bridson 算法，这是一种非常流行的方法，用于生成这种蓝噪声样本点分布，保证没有两个点比给定距离更近。如果你观察图 13.3，你可以看到该算法与纯均匀分布或带有一些正态抖动的规则网格相比，确实有显著的不同。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_185_0.png)

**图 13.3** 均匀分布、抖动网格和蓝噪声分布（来源：beyond/bluenoise.py）。

从这种蓝噪声分布中，我们可以在每个位置以随机方向插入阴影线图案。阴影线图案是一组带有噪声的 n 条平行线：

```python
def hatch(n=4, theta=None):
    theta = theta or np.random.uniform(0,np.pi)
    P = np.zeros((n,2,2))
    X = np.linspace(-0.5,+0.5,n,endpoint=True)
    P[:,0,1] = -0.5 + np.random.normal(0, 0.05, n)
    P[:,1,1] = +0.5 + np.random.normal(0, 0.05, n)
    P[:,1,0] = X + np.random.normal(0, 0.025, n)
    P[:,0,0] = X + np.random.normal(0, 0.025, n)
    c, s = np.cos(theta), np.sin(theta)
    Z = np.array([[ c, s],[-s, c]])
    return P @ Z.T
```

你可以在图 13.4 的中心看到结果。这开始看起来像戴森阴影线，但还不令人满意，因为阴影线相互覆盖。为了避免这种情况，我们需要使用相应的 voronoi 单元格来裁剪阴影线。最简单的方法是使用 shapely 库，它提供了计算与通用多边形相交的方法。你可以在图 13.4 的右侧部分看到结果，它看起来好多了（在我看来）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_186_0.png)

**图 13.4**
戴森阴影线（来源：beyond/dyson-hatching.py）。

我们还没有完成。下一步是生成一个地牢。如果你在互联网上搜索地牢生成器，你会发现许多生成器，从最基本的到更复杂的。在我的案例中，我简单地使用 inkscape 设计了地牢，并从 svg 文件中提取了墙壁的坐标：

```python
Walls = np.array([
    [1,1],[5,1],[5,3],[8,3],[8,2],[11,2],[11,5],[10,5],
    [10,6],[12,6],[12,8],[13,8],[13,10],[11,10],[11,12],
    [2,12],[2,10],[1,10],[1,7],[4,7],[4,10],[3,10],
    [3,11],[10,11],[10,10],[9,10],[9,8],[11,8],[11,7],
    [9,7],[9,5],[8,5],[8,4],[5,4],[5,6],[1,6], [1,1]])
walls = Polygon(Walls, closed=True, zorder=10,
               facecolor="white", edgecolor="None",
               lw=3, joinstyle="round")
ax.add_patch(walls)
```

下一步是将阴影线限制在墙壁附近。由于阴影线对应于我们最初的点分布，因此只需过滤其中心足够靠近任何墙壁的阴影线。因此，只需要计算一个点到一条线段的距离。此时，我们不关心阴影线是在地牢内部还是外部，因为内部的阴影线被地牢的内部隐藏了（参见上面的 zorder）。我通过使用垂直和水平线的集合在走廊内添加点状正方形，以及一些随机的“岩石”（实际上是小椭圆的集合）来进行处理。最后，我使用一种看起来古老的字体添加了一个漂亮的标题。我使用了 Dieter Steffmann 的 Morris Roman 字体。

结果看起来不错，但可以进一步改进。例如，我们可以在墙壁中引入一些噪声以暗示手工绘制，我们可以通过添加噪声来改进岩石，等等。Matplotlib 提供了所需的一切，唯一的限制是你的想象力。如果你好奇可以实现什么效果，请务必查看 Oleg Dolya 的单页地牢或 Martin O'Leary 的奇幻地图生成器。

#### 微型机器人模拟器

使用相同的方法，可以设计一个微型机器人模拟器，如图 13.6 所示，这是模拟的快照。为了设计这个模拟器，我首先使用 gridspec 如下分割图形：

```python
fig = plt.figure(figsize=(10,5), frameon=False)
G = GridSpec(8, 2, width_ratios=(1,2))
ax = plt.subplot( G[:,0], aspect=1, frameon=False)
...

for i in range(8): # 8 sensors
    sax = plt.subplot( G[i,1])
    ...
```

ax 是左侧显示迷宫和机器人的坐标轴，而 sax 是坐标轴

#### Matplotlib 地牢

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_188_0.png)

**图 13.5**
Matplotlib 地牢（来源：`beyond/dungeon.py`）。

用于在右侧显示传感器数值。迷宫墙壁使用线条集合渲染，而机器人则使用一个圆（表示身体）、一条线（表示“头部”，即指示方向的线）和一个用于传感器的线条集合来渲染。整个模拟是一个 matplotlib 动画，其中更新函数负责更新机器人位置和传感器数值。

真正的难点在于计算传感器与墙壁的交点，这可以使用 Numpy 进行向量化以提高速度：

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_189_0.png)

**图 13.6**
微型机器人模拟器（来源：`beyond/tinybot.py`）。

```python
def line_intersect(p1, p2, P3, P4):

    p1 = np.atleast_2d(p1)
    p2 = np.atleast_2d(p2)
    P3 = np.atleast_2d(P3)
    P4 = np.atleast_2d(P4)

    x1, y1 = p1[:,0], p1[:,1]
    x2, y2 = p2[:,0], p2[:,1]
    X3, Y3 = P3[:,0], P3[:,1]
    X4, Y4 = P4[:,0], P4[:,1]

    D = (Y4-Y3)*(x2-x1) - (X4-X3)*(y2-y1)

    # Colinearity test
    C = (D != 0)
    UA = ((X4-X3)*(y1-Y3) - (Y4-Y3)*(x1-X3))
    UA = np.divide(UA, D, where=C)
    UB = ((x2-x1)*(y1-Y3) - (y2-y1)*(x1-X3))
    UB = np.divide(UB, D, where=C)

    # Test if intersections are inside each segment
    C = C * (UA > 0) * (UA < 1) * (UB > 0) * (UB < 1)
    X = np.where(C, x1 + UA*(x2-x1), np.inf)
    Y = np.where(C, y1 + UA*(y2-y1), np.inf)
    return np.stack([X,Y],axis=1)
```

这个模拟器可以轻松扩展，使用我在第 11 章介绍的渲染器添加一个以 3D 方式显示环境的摄像头。最终，用几行 Python 代码就能编写一个完整的模拟器。当然，其目的并非取代真实的模拟器，但它对于快速原型化一个想法非常方便，这正是我使用储备计算范式研究决策时所做的。

#### 真实示例

当这些图形原语组合在一起时，可以绘制出相当复杂的图形，如图 13.7 所示。该图来自文章《一种用于生物细胞放置和连接的图形化、可扩展且直观的方法》，该文章介绍了一种源自计算机图形学领域的图形方法，用于在二维流形上任意放置细胞。该图表示基底神经节（纹状体和苍白球）的示意图切片，被分为四个不同的子图：

- **子图 A** 由一个显示任意神经元密度的位图图像组成。我使用位图图像，是因为目前还无法使用 matplotlib 渲染这种任意渐变。但是，我也读取了相应的 SVG 图像，以提取界定每个结构的路径并将其绘制在图上。
- **子图 B** 代表了实际用于定位任意数量神经元的方法，强制执行由颜色渐变表示的密度。为了表示它们，我使用了一个简单的散点图，并根据神经元的输入/输出状态为其中一些着色。
- **子图 C** 表示神经元活动的插值，是使用 2D 直方图制作的。为此，我简单地构建了一个代表整个图像的大数组，并使用一个恒定半径的圆盘设置神经元周围的活动。这仅仅是将神经元的 2D 坐标转换为图像数组内的 2D 索引的问题。然后我使用 `imshow` 显示结果，并在每个结构的边界上绘制。这种渲染有助于查看结构内的整体活动。
- **子图 D** 可能是最复杂的，因为它涉及计算 Voronoi 单元格及其与结构边界的交集。再次强调，shapely 库对于实现此类结果非常有用。一旦计算出单元格，只需根据其活动使用颜色映射表为它们着色即可。为了提高效率，这是使用多边形集合完成的。

这实际上是一个相当复杂的例子，但一旦你编写了代码，它就可以适应任何输入（本例中是 SVG 文件），从而使你的最终结果完全自动化。当然，这所代表的工作量应与你的实际需求相平衡。如果你只需要这张图一次，如果你可以手动完成，可能就不值得费这个劲了。

#### 练习

**印章效果** *花式方框* 提供了多种样式，可用于实现不同的效果，如图 13.8 所示。目标是实现相同的效果。

**放射状迷宫** 尝试重新绘制图 13.9，该图显示了一个放射状迷宫（在神经科学中经常用于研究小鼠或大鼠的行为）和一条模拟路径，代表一只探索迷宫的大鼠（这是通过记录（计算机）鼠标移动生成的）。每个方块的颜色代表占用率，即方块内记录的点数。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_192_0.png)

**图 13.7**
基底神经节切片的示意图。来源可在 GitHub 的 spatial-computation 仓库中找到。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_193_0.png)

**图 13.8**
蒙娜丽莎印章（来源：`beyond/stamp.py`）。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_194_0.png)

**图 13.9**
放射状迷宫（来源：`beyond/radial-maze.py`）。

## IV 展示

表演时间。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_200_0.png)

**带投影的填充等高线** 是一种很好的效果，允许你使用顺序颜色映射表（此处为 Viridis）同时区分正值和负值。如果你仔细观察该图，可以看到对于正值，投影是外部的，而对于负值，投影是内部的。为了实现此结果，需要单独渲染等高线两次。在第一次渲染中，我在屏幕外渲染一条等高线，并将生成的图像读入数组。然后我使用高斯滤波器对其进行轻微模糊，并转换图像使其完全变黑，但保留 alpha 通道。然后我可以使用 imshow 显示图像，它将与图中已存在的元素优雅地融合。然后我使用颜色映射表添加相同的等高线，并重复此过程。诀窍是从底部到顶部开始，这样投影才能保持可见。

**来源：** showcases/contour-dropshadow.py

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_202_0.png)

**域着色** 是一种“通过为复平面上的每个点分配颜色来可视化复函数的技术。通过将复平面上的点分配给不同的颜色和亮度，域着色使得四维复函数能够被轻松表示和理解。这提供了对复函数流动性的洞察，并展示了实函数的自然几何扩展” [维基百科](https://en.wikipedia.org/wiki/Domain_coloring)。在左侧的图中，我在域 $[-2.5, 2.5]^2$ 中表示了虚函数 $z + 1/z$。我使用（复数）结果的角度来设置颜色，并使用范数的绝对余弦值来周期性地调制它。我本可以使用循环颜色映射表，如 `twilight`，但我认为 `Spectral` 在视觉上更令人愉悦，尽管它会引入一些不连续性。为了绘制网格，我使用了一个等高线图，其中实部和虚部使用整数值。

**来源：** [showcases/domain-coloring.py](https://github.com/matplotlib/matplotlib/blob/main/showcases/domain-coloring.py)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_204_0.png)

**埃舍尔式投影** 可以使用复指数函数和一些可以相当容易计算的特定周期来获得。为了绘制左侧的图，我主要遵循了滑铁卢大学教授 Craig S. Kaplan 在他的博客文章《埃舍尔式螺旋镶嵌》（2019）[链接] 中给出的解释。制作此图的唯一难点在于线条粗细。如果你将此图与前一个图进行比较，你可能已经注意到，在前一个图中，线条具有恒定的粗细，而在此图中，粗细是变化的。为了实现这种效果，我们必须使用由多个粗细变化的线段组成的多边形。这没有真正的难度，只是一些几何计算。

**来源：** showcases/escher.py [链接]

#### 自组织映射

**自组织映射**（SOM）"是一种人工神经网络，它通过无监督学习进行训练，以生成训练样本输入空间的低维（通常是二维）离散化表示，称为映射，因此是一种降维方法" [维基百科](https://en.wikipedia.org/wiki/Self-organizing_map)。我与乔治奥斯·德托拉基斯合作开发了一种基于神经元蓝噪声分布的随机自组织映射。左侧的图展示了当输入随机RGB颜色时映射的自组织过程。该图本身由多边形集合构成，每个多边形都用神经元的颜色绘制。虽然没有真正的技术难点，但我必须注意禁用抗锯齿，否则多边形之间会出现细线。

**来源：** [github.com/rougier/VSOM](https://github.com/rougier/VSOM)

#### 瀑布图

**瀑布图**"是一种三维图表，其中多条数据曲线（通常是光谱）同时显示。通常，曲线在屏幕和垂直方向上交错排列，'较近'的曲线会遮挡后面的曲线。结果是一系列并排出现的'山形'。瀑布图常用于展示二维信息如何随时间或其他变量变化" [维基百科]。为了绘制该图，我使用了三维坐标轴和多边形（即非填充图）。使用多边形的原因是为了在每条曲线上获得颜色渐变效果。据我所知，唯一的方法是将每条曲线水平切分成若干条带，并使用特定颜色渲染每个切片。难点在于计算这些不规则切片，这也是我使用Shapely库的原因，该库除了其他众多功能外，还能计算多边形之间的交集。

**来源：** showcases/waterfall-3d.py

#### 流线

**流线**是"一族在任意时刻与流体速度矢量相切的曲线。这些曲线显示了无质量流体微元在任意时刻的运动方向" [维基百科](https://en.wikipedia.org/wiki/Streamlines,_streaklines,_and_pathlines)。左侧的图展示了这样的流线，实际上它是动画中的一帧。每条流线被分割成线段，并收集到一个线集合中，使得每条线段都有自己的颜色。由此，可以很容易地使用渐变来暗示流动方向。请注意，我本可以为所有流线使用单个线集合。奇怪的是，这幅图中唯一的难点是线条的圆形端点。由于[此处](https://github.com/processing/processing/issues/2341)解释的原因，我必须创建一个特定的图形上下文以获得圆形端点。

**来源：** [showcases/windmap.py](https://github.com/processing/processing-docs/blob/master/content/examples/Basics/Shape/Shape%20Primitives/ShapePrimitives.pde)

#### 曼德博集合

**曼德博集合**"是复数$c$的集合，当从$z = 0$开始迭代时不会发散，即序列$f_c(0)$、$f_c(f_c(0))$等的绝对值保持有界" [维基百科](https://en.wikipedia.org/wiki/Mandelbrot_set)。为了绘制左侧的图，我使用了带有着色和归一化重计数的常规imshow，这在本文[曼德博外部区域的平滑着色](https://matplotlib.org/stable/gallery/images_contours_and_fields/interpolation_methods.html)中有解释。该脚本也存在于matplotlib画廊中，我几年前曾为其做出贡献。

**来源：** [showcases/mandelbrot.py](https://matplotlib.org/stable/gallery/images_contours_and_fields/interpolation_methods.html)

#### 递归Voronoi集

这个**递归Voronoi集**的设计相当费力，因为它需要一些相当精确的设置才能获得我认为是美丽的结果。这些设置包括放置具有良好视觉特性的随机点，为此我使用了Robert Bridson的[快速泊松盘采样](https://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph07-poissondisk.pdf)，该方法简单且快速。我还广泛使用了shapely库来裁剪不同的多边形，并在此期间发现了如何在多边形内绘制随机点。最后，我调整了线条粗细、多边形颜色和透明度以实现这个结果，涉及5个递归级别。在我的电脑上，计算大约需要1分钟。

**来源：** [showcases/recursive-voronoi.py](https://github.com/rougier/scientific-visualization-book/blob/master/code/showcases/recursive-voronoi.py)

#### 3D高度图

圣海伦斯火山爆发后的**3D高度图**。这是用我实验性的3D坐标轴制作的。这里没有什么真正复杂的，只是有点慢，因为需要对一堆三角形进行排序。

#### Voronoi马赛克

这个**Voronoi马赛克**基于蓝噪声分布，其中每个Voronoi单元都根据原始图像中Voronoi单元中心的颜色进行绘制。这产生了一种廉价的彩色玻璃窗效果。

**来源：** showcases/mosaic.py

### MATPLOTLIB

一个多功能的科学可视化库

#### 阴影文本

这个**阴影文本**比看起来更难设计。我从一个文本路径对象开始，遍历构成路径的线段，以创建构成阴影的倾斜矩形。为了使阴影在背景中消失，我使用半透明颜色（顶部完全透明，底部完全不透明）创建了一个带有垂直渐变的图像。这产生了一个漂亮的渐隐阴影效果。

**来源：** showcases/text-shadow.py

#### 螺旋文本

这个**螺旋文本**是使用阿基米德螺旋线（$r = a + b\theta$）制作的，该螺旋线保证了沿一条以恒定角速度旋转的线具有恒定速度。换句话说，螺旋线的连续圈具有恒定的间距。从一个非常长的文本路径开始（使用mpmath库表示π的一些小数位），然后只需将顶点变换以跟随螺旋线即可。

**来源：** showcases/text-spiral.py

## V 结论

### 结论

您现在已经到达本书的结尾，这本书花了我近两年的时间来写，主要是由于疫情大大减缓了进度。我对结果并不完全满意，因为有很多我想介绍的功能，但我从未找到时间去做，而这本书必须在某个时候发布。这将包含在第二版中，取决于社区对第一版的评价。

无论如何，我希望您发现这本书对您自己的工作有用，如果您喜欢，请传播这个消息。如果您想支持我的工作，可以在亚马逊上购买印刷版。

Nicolas P. Rougier,
波尔多，2021年11月12日。

## VI 附录

### A 外部资源

matplotlib的优势之一是网站上提供的广泛文档。但还有一大套外部资源，当您想要设计特定图表时，这些资源非常有用：

- matplotlib文档是了解此函数或彼函数参数的主要信息来源。它还有一套写得非常好的教程，值得一读：
  - 入门指南帮助您开始使用Matplotlib
  - pyplot教程是pyplot接口的介绍
  - 图像教程解释了图像显示的基础
  - 目录展示了一些简洁和标准的可视化
  - 常见问题值得一读
- 在线帮助可通过两个邮件列表（用户和开发者）以及stack overflow获得，后者有一个专门的matplotlib标签，已经提出并回答了很多问题：
  - matplotlib用户邮件列表
  - matplotlib开发者邮件列表
  - Stack overflow（超过40,000个与matplotlib相关的问题）
- 网上存在各种画廊，其中matplotlib画廊可能是最好的入门画廊。其他画廊也值得一看，因为它们解释了每种图表背后的原理：
  - Matplotlib画廊可能是如果您想了解如何制作特定图表的最佳资源。只需搜索最接近的示例并获取代码。
  - 数据可视化目录是由Severino开发的一个项目

Ribbecca 创建了一个包含不同信息可视化类型的库。

- [Python Graph gallery](https://www.python-graph-gallery.com/) 展示了数百种图表，旨在展示 Python 强大的数据可视化可能性。
- [R Graph Gallery](https://www.r-graph-gallery.com/) 是一个图表集合，分为多个部分展示，并始终提供其 (R) 可复现的代码。

最后，关于 matplotlib 和数据可视化有许多书籍。我只挑选了几本写得好且开放获取的。你可以在参考文献附录中找到它们。

### B 快速参考

这是我为 Matplotlib 设计的速查表和讲义。它们也提供 A4 格式，可在 [github.com/matplotlib/cheatsheets](https://github.com/matplotlib/cheatsheets) 获取。

#### matplotlib 速查表 版本 3.3.4

##### 基本绘图

##### 快速入门

```
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt

X = np.linspace(0, 2*np.pi, 100)
Y = np.cos(X)

fig, ax = plt.subplots()
ax.plot(X,Y,color='C1')

fig.savefig("figure.pdf")
fig.show()
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_236_0.png)

##### 图形剖析

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_236_1.png)

##### 高级绘图

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_236_2.png)

##### 子图布局

```
subplot[s](rows,cols,...)
fig, axs = plt.subplots(3,3)

G = gridspec(rows,cols,...)
ax = G[0,:]

ax.inset_axes(extent)

d=make_axes_locatable(ax)
ax=d.new_horizontal('10%')
```

##### 获取帮助

- matplotlib.org
- github.com/matplotlib/matplotlib/issues
- discourse.matplotlib.org
- stackoverflow.com/questions/tagged/matplotlib
- gitter.im/matplotlib
- twitter.com/matplotlib
- Matplotlib 用户邮件列表

##### 坐标轴刻度

```
ax.set_[xy]scale(scale,...)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_0.png)

##### 投影

```
subplot(..., projection=p)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_1.png)

##### 线条

```
linestyle or ls
capstyle or dash_capstyle
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_2.png)

##### 标记

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_3.png)

```
markevery
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_4.png)

#### 颜色

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_5.png)

##### 颜色映射

```
plt.get_cmap(name)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_6.png)

##### 刻度定位器

```
from matplotlib import ticker
ax.[xy]axis.set_[minor|major]_locator(locator)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_7.png)

##### 刻度格式化器

```
from matplotlib import ticker
ax.[xy]axis.set_[minor|major]_formatter(formatter)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_8.png)

##### 装饰元素

```
ax.legend(...)
handles, labels, loc, title, frameon
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_9.png)

```
ax.colorbar(...)
mappable, ax, cax, orientation
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_10.png)

```
ax.annotate(...)
text, xy, xytext, xycoords, textcoords, arrowprops
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_237_11.png)

##### 事件处理

```
fig, ax = plt.subplots()
def on_click(event):
    print(event)
fig.canvas.mpl_connect(
    'button_press_event', on_click)
```

##### 动画

```
import matplotlib.animation as mpla

T = np.linspace(0, 2*np.pi, 100)
S = np.sin(T)
line, = plt.plot(T, S)
def animate(i):
    line.set_ydata(np.sin(T+i/50))
anim = mpla.FuncAnimation(
    plt.gcf(), animate, interval=5)
plt.show()
```

##### 坐标轴调整

```
plt.subplots_adjust(...)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_238_0.png)

##### 样式

```
plt.style.use(style)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_238_1.png)

##### 范围与原点

```
ax.imshow( extent=..., origin=... )
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_238_2.png)

##### 快速提醒

```
ax.grid()
ax.patch.set_alpha(0)
ax.set_[xy]lim(vmin, vmax)
ax.set_[xy]label(label)
ax.set_[xy]ticks(list)
ax.set_[xy]ticklabels(list)
ax.set_[sup]title(title)
ax.tick_params(width=10, ...)
ax.set_axis_[on|off]()

ax.tight_layout()
plt.gcf(), plt.gca()
mpl.rc('axes', linewidth=1, ...)
fig.patch.set_alpha(0)
text=r'$\frac{-e^{i\pi}}{2^n}$'
```

##### 文本对齐

```
ax.text( ..., ha=..., va=..., ... )
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_238_3.png)

##### 键盘快捷键

- **ctrl+s** 保存
- **ctrl+w** 关闭绘图
- **r** 重置视图
- **f** 全屏 0/1
- **f** 前视图
- **b** 后视图
- **p** 平移视图
- **o** 缩放到矩形
- **x** X 轴平移/缩放
- **y** Y 轴平移/缩放
- **g** 次要网格 0/1
- **G** 主要网格 0/1
- **l** X 轴对数/线性
- **L** Y 轴对数/线性

##### 文本参数

```
ax.text( ..., family=..., size=..., weight = ... )
ax.text( ..., fontproperties = ... )
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_238_4.png)

##### 十条简单规则

1. 了解你的受众
2. 明确你的信息
3. 调整图形
4. 图注不可或缺
5. 不要依赖默认设置
6. 有效使用颜色
7. 不要误导读者
8. 避免“图表垃圾”
9. 信息胜于美观
10. 使用正确的工具

##### 均匀颜色映射

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_0.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_1.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_2.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_3.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_4.png)

##### 顺序颜色映射

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_5.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_6.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_7.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_8.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_9.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_10.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_11.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_12.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_13.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_14.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_15.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_16.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_17.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_18.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_19.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_20.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_21.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_22.png)

##### 发散颜色映射

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_23.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_24.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_25.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_26.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_27.png)

##### 颜色名称

- black
- k
- dimgray
- dimgrey
- gray
- grey
- darkgray
- darkgrey
- silver
- lightgray
- lightgrey
- gainsboro
- whitesmoke
- white
- snow
- rosybrown
- lightcoral
- indianred
- crimson
- firebrick
- darkred
- red
- orangered
- tomato
- coral
- darkorange
- orange
- gold
- yellow
- lightyellow
- lemonchiffon
- khaki
- palegoldenrod
- darkkhaki
- olive
- yellowgreen
- olivedrab
- lawngreen
- chartreuse
- limegreen
- lime
- springgreen
- mediumspringgreen
- lightgreen
- palegreen
- darkseagreen
- mediumaquamarine
- mediumseagreen
- seagreen
- forestgreen
- green
- darkgreen
- bluegreen
- aqua
- cyan
- lightcyan
- paleturquoise
- aquamarine
- turquoise
- mediumturquoise
- darkturquoise
- cadetblue
- steelblue
- lightsteelblue
- powderblue
- lightblue
- skyblue
- lightskyblue
- deepskyblue
- dodgerblue
- cornflowerblue
- royalblue
- blue
- mediumblue
- darkblue
- navy
- midnightblue
- blueviolet
- indigo
- darkslateblue
- slateblue
- mediumslateblue
- mediumpurple
- rebeccapurple
- purple
- darkmagenta
- darkviolet
- darkorchid
- orchid
- violet
- plum
- thistle
- magenta
- fuchsia
- mediumvioletred
- deeppink
- hotpink
- pink
- lightpink
- antiquewhite
- beige
- bisque
- blanchedalmond
- wheat
- moccasin
- navajowhite
- peachpuff
- mistyrose
- lavenderblush
- seashell
- oldlace
- floralwhite
- ivory
- linen
- mintcream
- snow
- honeydew
- aliceblue
- ghostwhite
- lavender
- lavenderblush
- mistyrose
- seashell
- oldlace
- floralwhite
- ivory
- linen
- mintcream
- snow
- honeydew
- aliceblue
- ghostwhite
- lavender

##### 图像插值

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_28.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_29.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_30.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_31.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_32.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_33.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_34.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_35.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_36.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_37.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_38.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_39.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_40.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_41.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_42.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_43.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_44.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_45.png)

##### 定性颜色映射

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_46.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_47.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_48.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_49.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_50.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_51.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_52.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_53.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_54.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_55.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_56.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_57.png)

##### 杂项颜色映射

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_58.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_59.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_60.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_61.png)

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_239_62.png)

#### 图例放置

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_240_0.png)

`ax.legend(loc="string", bbox_to_anchor=(x,y))`

2: 左上 / 9: 上中 1: 右上
6: 左中 10: 中 7: 右中
3: 左下 8: 下中 4: 右下

A: 右上 / (-0.1,0.9) B: 右中 / (-0.1,0.5)
C: 右下 / (-0.1,0.1) D: 左上 / (0.1,-0.1)
E: 上中 / (0.5,-0.1) F: 右上 / (0.9,-0.1)
G: 左下 / (1.1,0.1) H: 左中 / (1.1,0.5)
I: 左上 / (1.1,0.9) J: 右下 / (0.9,1.1)
K: 下中 / (0.5,1.1) L: 左下 / (0.1,1.1)

#### 如何...

... 调整图形大小？
→ `fig.set_size_inches(w,h)`

... 保存图形？
→ `fig.savefig("figure.pdf")`

... 保存透明图形？
→ `fig.savefig("figure.pdf", transparent=True)`

... 清除图形？
→ `ax.clear()`

... 关闭所有图形？
→ `plt.close("all")`

... 移除刻度线？
→ `ax.set_xticks([])`

... 移除刻度标签？
→ `ax.set_[xy]ticklabels([])`

... 旋转刻度标签？
→ `ax.set_[xy]ticks(rotation=90)`

... 隐藏顶部轴脊？
→ `ax.spines["top"].set_visible(False)`

... 隐藏图例边框？
→ `ax.legend(frameon=False)`

... 将误差显示为阴影区域？
→ `ax.fill_between(X, Y+error, Y-error)`

... 绘制矩形？
→ `ax.add_patch(plt.Rectangle((0,0),1,1))`

... 绘制垂直线？
→ `ax.axvline(x=0.5)`

... 在框架外绘制？
→ `ax.plot(..., clip_on=False)`

... 使用透明度？
→ `ax.plot(..., alpha=0.25)`

... 将 RGB 图像转换为灰度图像？
→ `gray = 0.2989*R+0.5870*G+0.1140*B`

... 设置图形背景颜色？
→ `fig.patch.set_facecolor("grey")`

... 获取反转的颜色映射？
→ `plt.get_cmap("viridis_r")`

... 获取离散的颜色映射？
→ `plt.get_cmap("viridis", 10)`

... 显示图形一秒钟？
→ `fig.show(block=False), time.sleep(1)`

#### 注释连接样式

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_240_1.png)

#### 性能提示

`scatter(X, Y)` 慢
`plot(X, Y, marker="o", ls="")` 快

`for i in range(n): plot(X[i])` 慢
`plot(sum([x+[None] for x in X],[]))` 快

`cla(), imshow(), canvas.draw()` 慢
`im.set_data(...), canvas.draw()` 快

#### 注释箭头样式

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_240_2.png)

#### 超越 Matplotlib

- Seaborn: 统计数据可视化
- Cartopy: 地理空间数据处理
- yt: 体数据可视化
- mpld3: 将 Matplotlib 带到浏览器
- Datashader: 大数据处理管道
- plotnine: Python 的图形语法

Matplotlib 速查表
版权所有 (c) 2021 Matplotlib 开发团队
根据 CC-BY 4.0 国际许可协议发布

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_240_3.png)

#### Matplotlib 初学者指南

Matplotlib 是一个用于在 Python 中创建二维图形的库。其设计理念是，你应该能够仅用几条命令就创建出简单的图形：

1.  **初始化**
```python
import numpy as np
import matplotlib.pyplot as plt
```

2.  **准备**
```python
X = np.linspace(0, 4*np.pi, 1000)
Y = np.sin(X)
```

3.  **渲染**
```python
fig, ax = plt.subplots()
ax.plot(X, Y)
fig.show()
```

4.  **观察**

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_241_0.png)

#### 选择

Matplotlib 提供多种类型的图形（参见图库）。

```python
X = np.random.uniform(0, 1, 100)
Y = np.random.uniform(0, 1, 100)
ax.scatter(X, Y)
```

```python
X = np.arange(10)
Y = np.random.uniform(0, 1, 10)
ax.bar(X, Y)
```

```python
Z = np.random.uniform(0, 1, (8, 8))
ax.imshow(Z)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_241_1.png)

#### 组织

你可以在同一个图形上绘制多个数据，也可以将一个图形分割成多个子图（称为 Axes）：

```python
Z = np.random.uniform(0, 1, (8, 8))
ax.contour(Z)
```

```python
Z = np.random.uniform(0, 1, 4)
ax.pie(Z)
```

```python
Z = np.random.normal(0, 1, 100)
ax.hist(Z)
```

```python
X = np.arange(5)
Y = np.random.uniform(0, 1, 5)
ax.errorbar(X, Y, Y/4)
```

```python
Z = np.random.normal(0, 1, (100, 3))
ax.boxplot(Z)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_241_2.png)

```python
x = np.linspace(0, 10, 100)
y1, y2 = np.sin(x), np.cos(x)
ax.plot(x, y1, y2)
```

```python
fig, (ax1, ax2) = plt.subplots((2, 1))
ax1.plot(x, y1, color='c1')
ax2.plot(x, y2, color='c0')
```

```python
fig, (ax1, ax2) = plt.subplots((1, 2))
ax1.plot(y1, x, color='c1')
ax2.plot(y2, x, color='c0')
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_241_3.png)

#### 标记（所有内容）

```python
ax.plot(X, Y)
fig.suptitle(None)
ax.set_title('A Sine wave')
```

```python
ax.plot(X, Y)
ax.set_ylabel(None)
ax.set_xlabel('Time')
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_241_4.png)

#### 调整

你可以修改图形中的几乎所有内容，包括限制、颜色、标记、线宽和样式、刻度和刻度标签、标题等。

```python
X = np.linspace(0, 10, 100)
Y = np.sin(X)
ax.plot(X, Y, color='black')
```

```python
X = np.linspace(0, 10, 100)
Y = np.sin(X)
ax.plot(X, Y, linestyle='--')
```

```python
X = np.linspace(0, 10, 100)
Y = np.sin(X)
ax.plot(X, Y, linewidth=5)
```

```python
X = np.linspace(0, 10, 100)
Y = np.sin(X)
ax.plot(X, Y, marker='o')
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_241_5.png)

#### 探索

图形通过图形用户界面显示，该界面允许缩放和平移图形、在不同视图之间导航以及显示鼠标下的值。

#### 保存（位图或矢量格式）

```python
fig.savefig('my-first-figure.png', dpi=300)
fig.savefig('my-first-figure.pdf')
```

Matplotlib 3.4.2 初学者手册。版权所有 (c) 2021 Matplotlib 开发团队。根据 CC BY 4.0 国际许可协议发布。由 NumFOCUS 支持。

#### Matplotlib 中级用户指南

一个 matplotlib 图形由形成实际图形的元素层次结构组成。每个元素都可以被修改。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_242_0.png)

#### 图形、坐标轴与轴脊

```python
fig, axes = plt.subplots((3, 3))
axes[0, 0].set_facecolor('#ddddff')
axes[0, 1].set_facecolor('#ddddff')
axes[2, 2].set_facecolor('#ffffdd')

gs = fig.add_gridspec(3, 3)
ax = fig.add_subplot(gs[0, :])
ax.set_facecolor('#ddddff')

fig, ax = plt.subplots()
ax.spines['top'].set_color('None')
ax.spines['right'].set_color('None')
```

#### 刻度与标签

```python
from mpl.ticker import MultipleLocator as ML
from mpl.ticker import ScalarFormatter as SF
ax.xaxis.set_major_locator(ML(0.2))
ax.xaxis.set_minor_locator(ML(0.02))
ax.xaxis.set_major_formatter(SF())
ax.tick_params(axis='x', which='minor', rotation=90)
```

#### 线条与标记

```python
X = np.linspace(0, 1, 10*np.pi, 1000)
Y = np.sin(X)
ax.plot(X, Y, 'C1o-', markevery=25, mec='1.0')
```

#### 刻度与投影

```python
fig, ax = plt.subplots()
ax.set_yscale('log')
ax.plot(X, Y, 'C1o-', markevery=25, mec='1.0')
```

#### 文本与装饰

```python
ax.fill_between(x, [-1, 1], [0, 1+np.pi])
ax.text(0, -1, r'Period $\frac{\pi}{2}$')
```

#### 图例

```python
ax.plot(X, np.sin(X), 'C0', label='Sine')
ax.plot(X, np.cos(X), 'C1', label='Cosine')
ax.legend(bbox_to_anchor=(0, 1, 1, 0), ncol=2,
          mode='expand', loc='lower left')
```

#### 注释

```python
ax.annotate('A', (X[250], Y[250]), (X[250], -1),
            ha='center', va='center', arrowprops=
            {'arrowstyle': '->', 'color': 'C1'})
```

#### 颜色

可以使用任何颜色，但 Matplotlib 提供了颜色集合：

#### 尺寸与 DPI

考虑一个要包含在双栏 A4 纸中的正方形图形，每边有 2cm 边距，栏间距为 1cm。图形的宽度为 (21 - 2*2 - 1)/2 = 8cm。一英寸等于 2.54cm，因此图形尺寸应为 3.15 x 3.15 英寸。

```python
fig = plt.figure(figsize=(3.15, 3.15), dpi=50)
plt.savefig('figure.pdf', dpi=50)
```

#### Matplotlib 技巧与窍门

散点图可以通过使用透明度（alpha）来增强，以显示密度较高的区域。多个散点图可用于勾勒边界。

```python
X = np.random.normal(-1, 1, 500)
Y = np.random.normal(-1, 1, 500)
### 可选
X = np.random.normal(-1, 1, 500)
Y = np.random.normal(-1, 1, 500)
ax.scatter(X, Y, c='C1', lw=0, label='A')
ax.scatter(X, Y, c='C1', lw=0, alpha=0.1)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_0.png)

如果你的图形包含许多图形元素，例如一个巨大的散点图，你可以将它们栅格化以节省内存，同时保持其他元素为矢量格式。

```python
X = np.random.normal(-1, 1, 10_000)
Y = np.random.normal(-1, 1, 10_000)
ax.scatter(X, Y, rasterized=True)
fig.savefig('rasterized_figure.pdf', dpi=600)
```

使用 Agg 后端直接将图形渲染到数组中。

```python
from matplotlib.backends.backend_agg import FigureCanvas
fig = Figure()
canvas = FigureCanvas(fig)
### 绘制一些内容
canvas.draw()
z = np.array(canvas.buffer_rgba())
```

你可以使用颜色映射从一系列连续颜色中选择。

```python
X = np.random.randn(1000, 4)
cmap = plt.get_cmap('Oranges')
colors = cmap(np.linspace(0.2, 0.8, 4))
ax.hist(X, 2, histtype='bar', color=colors)
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_1.png)

使用文本轮廓使文本更清晰可见。

```python
import matplotlib.patheffects as fx
text = ax.text(0.5, 0.5, "Label")
text.set_path_effects([
    fx.Stroke(linewidth=3, foreground='C1'),
    fx.Normal()])
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_2.png)

你可以使用 `None` 作为分隔符一次绘制多条线。

```python
X = []
Y = []
for x in np.linspace(0, 10*np.pi, 100):
    X.extend([x, x, None])
    Y.extend([np.sin(x), np.cos(x), None])
ax.plot(X, Y, 'black')
```

你可以在添加颜色条时调整其大小。

```python
im = ax.imshow(Z)
cb = plt.colorbar(im, fraction=0.046, pad=0.04)
cb.ax.set_yticks((0, 1))
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_3.png)

你可以使用紧凑字体（如 Roboto Condensed）来节省刻度标签的空间。

```python
for tick in ax.get_xticklabels(which='both'):
    tick.set_fontname('Roboto Condensed')
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_4.png)

图形完成后，你可以调用 `tight_layout()` 来移除白色边距。如果仍有边距，你可以使用 prf 裁剪工具（随 TeX live 提供）。

要获得圆角虚线，请使用自定义线型并修改 `dash_capstyle`。

```python
ax.plot([0, 1], [0, 1], 'C1',
        linestyle=(0, (1, 1)), dash_capstyle='round')
ax.plot([0, 1], [1, 0], 'C1',
        linestyle=(0, (1, 1)), dash_capstyle='round')
```

你可以通过粗的填充图案实现良好的视觉效果。

```python
cmap = plt.get_cmap('Oranges')
plt.rcParams['hatch.color'] = cmap(0.2)
plt.rcParams['hatch.linewidth'] = 2
ax.bar(X, Y, color=cmap(0.6), hatch='/')
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_5.png)

你可以使用具有不同投影的叠加坐标轴。

```python
ax1 = fig.add_axes([0, 0, 1, 1],
                   projection='polar')
ax2 = fig.add_axes([0, 0, 1, 1],
                   projection='polar')
```

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_243_6.png)

Matplotlib 附带了详尽的文档，解释了每个命令的细节，并通常附有示例。结合庞大的在线图库，这份文档是宝贵的资源。

Matplotlib 3.4 技巧与窍门手册。版权所有 (c) 2021 Matplotlib 开发团队。根据 CC BY 4.0 国际许可协议发布。由 NumFOCUS 支持。

#### 参考文献

Butterick, M. (2013). *实用排版*<sup>🔗</sup>. 在线资源。

- ••• 这本开放获取的书籍将使你成为更出色的排版师。我并非在此宣称排版比你写作的内容更重要。事实并非如此。但排版能提升你的写作效果。排版能创造更好的第一印象。排版能强化你的关键观点。排版能延长读者的注意力。

Hunter, J. D. (2007). "Matplotlib：一个二维图形环境"<sup>🔗</sup>. 载于：*计算科学与工程* 9.3, 第 90–95 页。

Rougier, N. P. (2017). *从Python到Numpy*<sup>🔗</sup>. Zenodo。

- •• 有许多技巧你在书本中找不到，而这些技巧大多通过经验习得。这本开放获取书籍的目标就是解释其中一些技巧，并提供在过程中积累这种经验的机会。

– (2018年3月). "一种基于密度的生物细胞在二维流形上放置的方法"<sup>🔗</sup>. 载于：12。

Rougier, N. P., M. Droettboom, and P. E. Bourne (2014). "改进图表的十条简单规则"<sup>🔗</sup>. 载于：*PLoS 计算生物学* 10.9。

- ••• 这篇经典且广受欢迎的文章提供了一套基本规则，用于改进图表设计，并解释了一些常见的误区。

VanderPlas, J. (2016). *Python数据科学手册*<sup>🔗</sup>. O'Reilly。

- •• 本书旨在帮助Python用户学习使用Python的数据科学工具栈——包括IPython、NumPy、Pandas、Matplotlib、Scikit-Learn及相关工具——以有效地存储、操作数据并从中获取洞见。

Wilke, C. O. (2019). *数据可视化基础*<sup>🔗</sup>. O'Reilly。

- •• 这本开放获取的书籍带你了解许多常见的可视化问题，并提供了如何将大型数据集转化为清晰且引人注目的图表的指导。

谨以此纪念
**John D. Hunter 与 Maxim Shemanarev**
两位我们深切怀念的杰出才俊。

![](img/6a7e1d27312ed60b612a0a2c632cf3b7_248_0.png)