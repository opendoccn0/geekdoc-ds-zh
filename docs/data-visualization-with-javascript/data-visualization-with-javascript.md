# JavaScript 数据可视化





## 关于作者

Stephen A. Thomas 专注于佐治亚理工学院教育技术系的前端开发，并为医疗保健和安全行业开发了复杂的 JavaScript 可视化方案。他在全球范围内的出版物和会议上撰写并演讲关于数据可视化的内容。

## 关于技术审校

Chris Keen 居住在佐治亚州亚特兰大，自 2004 年以来一直在编写 JavaScript。Chris 有幸参与过多种可视化项目的开发，从 Weather.com 的 SVG 推特地图到 Endgame Systems 使用 Leaflet.js 开发的全功能交互式地图。Chris 目前痴迷于使用 Backbone、Epoxy 和 D3 制作数据仪表盘。Chris 最近创立了 Keen Concepts (http://keenconcepts.io/)，并提供富 JavaScript Web 应用程序的咨询服务。

## 致谢

尽管这样的话已说过无数次，但不可否认的是，一本书的完成离不开除作者之外的许多人的努力。如果没有 Seph 以及 No Starch Press 其他优秀同仁的耐心，这本书肯定无法问世。技术类书籍的出版商中，没有比他们更好的了。同时也要感谢 Chris 的技术审校，不过当然，书中仍存在的错误由我个人负责。我特别感谢 NickC 的慷慨支持；能够遇到那些真正欣赏 Web 和 Web 开发所蕴含的社区精神的人，实在是一种荣幸。最后，向开放学术环境开发团队以及我在佐治亚理工学院的同事们致以敬意；与他们共事是真正的乐事。

## 引言

数据在我们生活中的重要性越来越难以忽视。数据对人类历史上最大的社会组织（如 Facebook 和 Google 这样的巨头）至关重要，其收集也具有广泛的国际政治影响，正如我们都目睹的 NSA 监控丑闻那样。但同时，数据本身也越来越容易被忽视。有估计表明，我们系统收集的数据中，有 99.5% 都被浪费了。

数据可视化是解决这一差距的工具。有效的可视化能够阐明问题；它们将抽象的数字集合转化为观众能够快速理解和领会的形状和形式。最优秀的可视化能够直观地传递这种理解。观众立即理解数据——无需思考。这使观众能够更充分地思考数据的含义：它所讲述的故事、揭示的洞察，甚至它所提供的警示。

如果你如今正在开发网站或 Web 应用程序，那么你很可能有需要传达的数据——而这些数据最好通过良好的可视化来呈现。但你怎么知道哪种可视化是合适的？更重要的是，你究竟如何创建一个呢？在接下来的章节中，我们将探讨数十种不同的可视化、技术和工具包。每个示例都会讨论该可视化的适用性（并提出可能的替代方案），并提供逐步说明，教你如何将这些可视化添加到你的网页中。

## 本书的理念

在撰写本书时，我遵循了四项主要原则，以确保提供有意义且实用的指导。

**实现与设计**

本书不会教你如何设计数据可视化。说实话，有其他作者比我更有资格来谈这个话题（例如 Edward Tufte）。相反，本书将专注于实现可视化。在适当的时候，我会从稍微宏观的角度讨论特定可视化策略的优缺点，但主要目标是向你展示如何创建各种各样的可视化。（我承认，有时候老板就是坚持要用饼图。）

**代码与样式**

从书名你就可以猜到，本书重点介绍如何使用 JavaScript 代码来创建可视化。示例不要求你是 JavaScript 专家——我会确保解释任何比基本 jQuery 选择器更复杂的代码——但我不会花太多时间讨论可视化的样式。幸运的是，为可视化设置样式基本上与为其他 Web 内容设置样式相同。具备基本的 HTML 和 CSS 经验，将对你为页面添加可视化大有帮助。

**简单与复杂**

本书的大多数示例都是简单、直接的可视化。复杂的可视化可能引人入胜，但研究大量高级代码通常不是学习这门技艺的最佳方式。在这些示例中，我会尽量保持简洁，以便你能清楚地了解如何使用各种工具和技术。然而，简单并不意味着枯燥，即使是最简单的可视化也能带来启发和灵感。



## 现实与理想世界的差距

当你开始构建自己的可视化作品时，你会发现现实世界很少像你期望的那样美好。开源库存在 bug，第三方服务器存在安全问题，并非每个用户都更新到了最新、最强的浏览器。我在本书的示例中已经考虑到了这些现实问题。我会展示如何在可行的情况下兼容旧版浏览器、如何满足跨域资源共享（CORS）等安全约束，以及如何规避他人代码中的 bug。

## 本书内容

接下来的章节涵盖了各种可视化技术以及我们可用的 JavaScript 库。

- 第 1 章从最基本的可视化入手——静态图表和图形，使用 Flotr2 库实现。
- 第 2 章为可视化添加交互功能，让用户可以选择内容、缩放和跟踪数值。该章还展示了如何直接从网络获取可视化所需的数据。为了丰富示例，本章使用基于 jQuery 的 Flot 库。
- 第 3 章探讨如何将多个可视化与网页上的其他内容整合；使用的是 jQuery sparklines 库。
- 在第 4 章中，我们考虑标准图表和图形之外的可视化形式，包括树状图、热力图、网络图和词云。每个示例都聚焦于一种专门针对该可视化类型设计的 JavaScript 库。
- 第 5 章涵盖基于时间的可视化。介绍了几种可视化时间线的方式，包括传统库；纯 HTML、CSS 和 JavaScript 方案；以及功能完备的 Web 组件。
- 在第 6 章中，我们探讨地理数据，研究将地图整合到可视化中的不同方法。
- 第 7 章介绍强大的 D3.js 库，这是一个灵活且功能完备的工具包，可用于构建几乎任何类型的自定义可视化。
- 从第 8 章开始，我们探讨基于网络的可视化的其他方面。本章展示了 Underscore.js 库，它使准备驱动可视化所需的数据变得轻而易举。
- 最后，第 9 章和第 10 章将带你完成一个依赖数据可视化的完整单页 Web 应用的开发过程。在这里，我们将看到如何使用 Yeoman 和 Backbone.js 库等现代开发工具。

## 示例源代码

为了使文本尽可能清晰易读，示例通常只包含独立的 JavaScript 代码片段，偶尔附带一些 HTML 或 CSS 片段。所有示例的完整源代码均可在 GitHub 上获取，地址为 http://jsDataV.is/source/。

## 图表数据

许多人认为数据可视化就是复杂炫酷的交互式图形。然而，创建有效的可视化作品并不需要毕加索的艺术天赋或图灵的编程专长。事实上，当你考虑到数据可视化的最终目的——帮助用户*理解*数据——简洁是有效可视化最重要的特征之一。简单、直观的图表往往最容易理解。

毕竟，用户已经见过成百上千的柱状图、折线图、X/Y 散点图等图表。他们了解这些图表背后的约定，因此可以毫不费力地解读一个设计良好的图表。如果一个简单的静态图表能最好地呈现数据，那就用它。你将花更少的精力创建可视化，而你的用户也将花更少的精力去理解它。

有许多高质量的工具和库可以帮助你入门简单的可视化。借助这些工具，你可以避免重复造轮子，而且只要使用库的默认设置，就能获得相当美观的展示效果。我们将在全书中介绍几种这样的工具，但本章我们将使用 Flotr2 库（http://www.humblesoftware.com/flotr2/）。Flotr2 可以轻松地将标准柱状图、折线图和饼图添加到任何网页中，同时也支持一些不太常见的图表类型。我们将在接下来的示例中逐一介绍这些技术。你将学到以下内容：

- 如何创建基本的柱状图
- 如何用折线图绘制连续数据
- 如何用饼图突出显示占比
- 如何用散点图绘制 X/Y 数据
- 如何用气泡图展示 X/Y 数据的量级
- 如何用雷达图展示多维数据

## 创建基本的柱状图

如果你不确定哪种图表最适合展示你的数据，首先应该考虑的大概就是基本的柱状图。我们经常看到柱状图，以至于很容易忽视它们的高效性。柱状图可以展示一个数值随时间的变化，也可以直观地比较多个数值。让我们一步步来构建一个柱状图。

### 第 1 步：引入所需的 JavaScript

由于我们使用 Flotr2 库来创建图表，因此需要在网页中引入该库。Flotr2 目前还不够流行，未被公共内容分发网络收录，所以你需要下载一份副本并托管在自己的 Web 服务器上。我们将使用压缩版（flotr2.min.js），因为它能提供最佳性能。

Flotr2 不需要任何其他 JavaScript 库（如 jQuery），但它依赖于 HTML canvas 功能。主流现代浏览器（Safari、Chrome、Firefox）都支持 canvas，但在第 9 版之前，Internet Explorer（IE）并不支持。遗憾的是，仍有数百万用户在使用 IE8（甚至更早版本）。为了支持这些用户，我们可以在页面中引入一个额外的库（excanvas.min.js）。该库可从 Google 获取（https://code.google.com/p/explorercanvas/）。以下是你 HTML 文档的初始骨架：

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title></title>
</head>
<body>
    <!-- Page Content Here -->
    <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
    <script src="js/flotr2.min.js"></script>
</body>
</html>
```

由于其他浏览器不需要 excanvas.min.js，我们在❶处使用了一些特殊的标记，以确保只有 IE8 及更早版本才会加载它。另外请注意，我们在文档末尾引入 JavaScript 库。这种方式可以让浏览器先加载完整的 HTML 标记并开始布局页面，同时等待服务器提供 JavaScript 库。

### 第 2 步：预留一个 <div> 元素来承载图表

在文档中，我们需要创建一个 <div> 元素来包含图表。该元素必须有明确的高度和宽度，否则 Flotr2 将无法构建图表。我们可以在 CSS 样式表中指定元素的大小，也可以直接在元素本身上设置。以下是使用后一种方式的文档示例：

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="chart" style="width:600px;height:300px;"></div>
    <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
    <script src="js/flotr2.min.js"></script>
  </body>
</html>
```

注意我们为 <div> 指定了一个明确的 id（"chart"），以便后续引用。本章中所有图表都需要使用类似这样的基本模板（导入 Flotr2 库并设置 <div>）。

### 第 3 步：定义数据

现在我们可以处理要显示的数据了。在本示例中，我将使用曼城在过去七年中英超联赛的胜场数。当然，你需要替换成自己的实际数据，可以通过内联 JavaScript（如下面的示例）或其他方式（如 AJAX 请求服务器）来实现。

```
<script>
var wins = [[[2006,13],[2007,11],[2008,15],[2009,15],[2010,18],[2011,21],
[2012,28]]];
</script>
```

如你所见，我们有三层嵌套的数组。让我们从最内层开始，逐层向外解析。对于 Flotr2 图表，每个数据点以一个包含 x 值和 y 值的二元数组输入。在我们的例子中，年份作为 x 值，胜场数作为 y 值。我们将所有这些值收集到另一个数组中，称为一个序列（series）。再将这个序列放入最外层的数组中。我们可以在最外层数组中输入多个序列，但目前只显示一个序列。以下是每层的简要说明：

- 每个数据点由一个包含 x 值和 y 值的数组组成。
- 每个序列由一组数据点组成的数组构成。
- 要绘制的数据由一个或多个序列组成的数组构成。

### 第 4 步：绘制图表

以上就是所需的全部设置。只需简单调用 Flotr2 库，如下面所示，即可创建我们的第一个图表。

```
window.onload = function () {
	Flotr2.draw(
		document.getElementById("chart"),
		wins,
		{
			bars: {
				show: true
			}
		}
	);
};
```

首先我们确保浏览器已加载完文档；否则图表的 <div> 可能还不存在。这就是 window.onload 的作用。一旦该事件触发，我们便调用 Flotr2.draw，传入三个参数：包含图表的 HTML 元素、图表的数据，以及任何图表选项（在本例中，我们仅指定选项让 Flotr2 从数据中创建柱状图）。

由于 Flotr2 不依赖 jQuery，我们在本示例中没有利用 jQuery 的任何快捷方式。如果你的页面已经引入了 jQuery，可以使用本章中 Flotr2 图表的标准 jQuery 惯用写法，在窗口加载后执行脚本，并查找图表的 <div> 容器。

图 1-1 展示了你在网页上将看到的效果。



![](img/ed03fa24c397ba7733b8b9b92bb2b106_24_0.png)

**图 1-1:** *Flotr2 库将数据转换为一个基础（尽管未经修饰）的条形图。*

现在你有了一个条形图，但它并没有非常有效地展示信息。让我们逐步添加一些选项，直到达到我们想要的效果。

### 步骤 5：修正垂直轴

垂直轴最突出的问题是其刻度。默认情况下，Flotr2 会根据数据中的最小值和最大值自动计算轴的范围。在我们的例子中，最小值是 11 场胜利（来自 2007 年），因此 Flotr2 恰当地将其用作 y 轴的最小值。然而，在条形图中，几乎总是最好将 y 轴的最小值设为 0。如果不使用 0，你就有过度强调数值之间差异并混淆用户的风险。例如，任何瞥见图 1-1 中图表的人，都可能认为曼城队在 2007 年没有赢得任何比赛。这当然无法公正地反映该队的成绩。

垂直轴的另一个问题是格式。Flotr2 默认精度为一位小数，因此它会给所有标签添加多余的“.0”。我们可以通过指定一些 y 轴选项来解决这两个问题。

```javascript
Flotr.draw(document.getElementById("chart"), [wins], {
    bars: {
        show: true
    },
    yaxis: {
        min: 0,
        tickDecimals: 0
    }
});
```

`min` 属性设置了 y 轴的最小值，而 `tickDecimals` 属性告诉 Flotr2 标签需要显示多少位小数。在我们的例子中，我们不希望显示任何小数位。

正如你将在图 1-2 中看到的，添加这些选项确实改进了垂直轴，因为现在数值从零开始，并且对于整数来说格式得当。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_25_0.png)

*图 1-2:* 简单的选项帮助 Flotr2 构建一个更好的垂直轴。

### 步骤 6：修正水平轴

水平轴也需要一些调整。就像 y 轴一样，Flotr2 假设 x 轴的值是实数，并在标签中显示一位小数。由于我们绘制的是年份，我们只需将精度设置为 0，就像我们为 y 轴所做的那样。但这不是一个非常通用的解决方案，因为当 x 值是非数字类别（如球队名称）时它将不起作用。对于更通用的情况，让我们首先将我们的数据改为使用简单的数字作为 x 值，而不是年份。然后我们将创建一个数组，将这些简单的数字映射到任意字符串，我们可以用作标签。

```javascript
var wins = [[[0,13],[1,11],[2,15],[3,15],[4,18],[5,21],[6,28]]];
var years = [
    [0, "2006"],
    [1, "2007"],
    [2, "2008"],
    [3, "2009"],
    [4, "2010"],
    [5, "2011"],
    [6, "2012"]
];
```

正如你所看到的，我们没有使用实际的年份作为 x 值，而是简单地使用了 0, 1, 2 等。然后我们定义了第二个数组，将这些整数值映射到字符串。尽管这里的字符串是年份（因此也是数字），但它们可以是任何东西。

另一个问题是条形之间缺乏间距。默认情况下，每个条形占据其完整的水平空间，但这会使图表看起来非常拥挤。我们可以通过 `barWidth` 属性来调整它。让我们将其设置为 **0.5**，这样每个条形只占据可用空间的一半。

以下是我们如何将这些选项传递给 Flotr2。

```javascript
Flotr.draw(document.getElementById("chart"), wins, {
    bars: {
        show: true,
        barWidth: 0.5
    },
    yaxis: {
        min: 0,
        tickDecimals: 0
    },
    xaxis: {
        ticks: years
    }
});
```

注意在 ❶ 处，我们使用了 x 轴的 `ticks` 属性来告诉 Flotr2 哪些标签对应哪些 x 值。现在我们的图表开始初见成效，如图 1-3 所示。x 轴标签适合年份，并且条形之间有间距，提高了图表的可读性。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_26_0.png)

**图 1-3:** *我们可以为水平轴定义自己的标签。*

### 步骤 7：调整样式

现在图表功能齐全且可读，我们可以关注一下美观性。让我们添加一个标题，去掉不必要的网格线，并调整条形的颜色。

```javascript
Flotr.draw(document.getElementById("chart"), wins, {
    title: "Manchester City Wins",
    colors: ["#89AFD2"],
    bars: {
        show: true,
        barWidth: 0.5,
        shadowSize: 0,
        fillOpacity: 1,
        lineWidth: 0
    },
    yaxis: {
        min: 0,
        tickDecimals: 0
    },
    xaxis: {
        ticks: years
    },
    grid: {
        horizontalLines: false,
        verticalLines: false
    }
});
```

正如你在图 1-4 中看到的，我们现在有了一个让曼城球迷引以为豪的条形图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_27_0.png)

**图 1-4:** 额外的选项让我们可以调整图表的视觉样式。

对于任何中等规模的数据集，标准条形图通常是最有效的可视化方式。用户已经熟悉其惯例，因此他们无需付出额外的努力来理解这种格式。条形本身与背景形成清晰的视觉对比，并且它们使用单一的线性维度（高度）来显示数值之间的差异，因此用户可以轻松掌握关键数据。

### 步骤 8：改变条形颜色

到目前为止，我们的图表一直是单色的。这是有道理的，因为我们显示的是同一个值（曼城胜利）随时间的变化。但条形图也适合比较不同的值。例如，假设我们想显示某一年多支球队的总胜场数。在这种情况下，为每支球队的条形使用不同的颜色是合理的。让我们来看看如何做到这一点。

首先我们需要在一定程度上重构数据。之前我们只显示了一个系列。现在我们希望为每支球队设置一个不同的系列。创建多个系列可以让 Flotr2 为每个系列独立着色。以下示例展示了新的数据系列与旧的相比有何变化。我们在代码中保留了 wins 数组以便比较，但现在要显示的是 wins2 数组。注意数组的嵌套结构是如何变化的。另外，我们将用球队缩写而不是年份来标记每个条形。

```javascript
var wins = [[[0,13],[1,11],[2,15],[3,15],[4,18],[5,21],[6,28]]];
var wins2 = [[[0,28]],[[1,28]],[[2,21]],[[3,20]],[[4,19]]];
var teams = [
    [0, "MCI"],
    [1, "MUN"],
    [2, "ARS"],
    [3, "TOT"],
    [4, "NEW"]
];
```

有了这些更改，我们的数据结构就合适了，我们可以让 Flotr2 绘制图表。当我们绘制时，让我们为每支球队使用不同的颜色。其他所有设置都与之前相同。

```javascript
Flotr.draw(document.getElementById("chart"), wins2, {
    title: "Premier League Wins (2011-2012)",
    colors: ["#89AFD2", "#1D1D1D", "#DF021D", "#0E204B", "#E67840"],
    bars: {
        show: true,
        barWidth: 0.5,
        shadowSize: 0,
        fillOpacity: 1,
        lineWidth: 0
    },
    yaxis: {
        min: 0,
        tickDecimals: 0
    },
    xaxis: {
        ticks: teams
    },
    grid: {
        horizontalLines: false,
        verticalLines: false
    }
});
```

正如你在图 1-5 中看到的，通过一些微小的调整，我们彻底改变了条形图的重点。我们不再展示单一球队在不同时间点的表现，而是在同一时间点比较不同的球队。这就是简单条形图的通用性。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_29_0.png)

**图 1-5:** 条形图既可以比较同一时间点的不同数量，也可以比较同一数量在不同时间点的变化。

我们使用了很多不同的代码片段来构建这些示例。如果你想在单个文件中查看一个完整的示例，请查看本书的源代码：<http://jsDataV.is/source/>。

### 步骤 9：应对 Flotr2 “Bug”

如果你正在构建包含大量内容的大型网页，你可能会遇到一个可能非常烦人的 Flotr2 “bug”。我之所以给 “bug” 加上引号，是因为 Flotr2 的这种行为是刻意为之的，但我认为它并不正确。在构建图表的过程中，Flotr2 会创建虚拟的 HTML 元素，以便计算它们的大小。Flotr2 并不希望这些虚拟元素在页面上可见，因此它通过将它们定位到屏幕之外来“隐藏”它们。不幸的是，Flotr2 认为在屏幕之外的位置并不总是在屏幕之外。具体来说，flotr2.js 第 2281 行是：

```javascript
D.setStyles(div, { "position" : "absolute", "top" : "-10000px" });
```



Flotr2 试图将这些虚拟元素放置在浏览器窗口顶部上方 10,000 像素处。然而，CSS 的绝对定位可以是相对于包含元素的，而包含元素并不总是浏览器窗口。因此，如果您的文档高度超过 10,000 像素，您可能会发现 Flotr2 将文本散布在页面中看似随机的位置。在 Flotr2 代码修订之前，有几种方法可以绕过这个 bug。

一种选择是自行修改代码。Flotr2 是开源的，因此您可以自由下载完整源代码并进行适当修改。一个简单的修改是将虚拟元素定位在极右侧或极左侧，而不是上方。您可以将代码中的 "top" 改为 "right"。如果您不习惯修改库的源代码，另一种选择是自行查找并隐藏这些虚拟元素。您应该在最后一次调用 `Flotr.draw()` 之后执行此操作。最新版本的 jQuery 可以通过以下语句清除这些多余的元素：

```
$('.flotr-dummy-div').parent().hide();
```

## 使用折线图绘制连续数据

柱状图非常适合可视化少量数据，但对于更大量的数据，折线图能更有效地呈现信息。折线图尤其擅长揭示数据的整体趋势，而不会让用户陷入单个数据点的泥潭。

在我们的示例中，我们将研究两个可能相关的衡量指标：大气中的二氧化碳 (CO₂) 浓度和全球气温。我们想要展示这两个指标随时间的变化，并观察它们的数值关联强度。折线图是观察这些趋势的完美可视化工具。

与柱状图一样，您需要在网页中包含 Flotr2 库，并创建一个 `<div>` 元素来容纳图表。让我们开始准备数据。

### 第一步：定义数据

我们从 CO₂ 浓度测量值开始。美国国家海洋和大气管理局 (NOAA) 发布了从 1959 年至今在夏威夷茂纳洛亚 (Mauna Loa) 采集的测量数据 ([http://www.esrl.noaa.gov/gmd/ccgg/trends/co2_data_mlo.html](http://www.esrl.noaa.gov/gmd/ccgg/trends/co2_data_mlo.html))。以下摘录显示了前几个数值。

```
var co2 = [
  [ 1959, 315.97 ],
  [ 1960, 316.91 ],
  [ 1961, 317.64 ],
  [ 1962, 318.45 ],
  // Data set continues...
```

NOAA 还发布了全球平均地表温度的测量值 ([http://www.ncdc.noaa.gov/cmb-faq/anomalies.php](http://www.ncdc.noaa.gov/cmb-faq/anomalies.php))。这些数值衡量的是与基准线的差值，目前基准线被设定为整个 20 世纪的平均温度。由于 CO₂ 的测量始于 1959 年，我们将 1959 年也作为温度数据的起点。

```
var temp = [
    [ 1959,  0.0776 ],
    [ 1960,  0.0280 ],
    [ 1961,  0.1028 ],
    [ 1962,  0.1289 ],
    // Data set continues...
```

### 第二步：绘制 CO₂ 数据

使用 Flotr2 绘制单一数据集非常简单。我们只需调用 Flotr 对象的 `draw()` 方法。该方法仅需要两个参数：放置图表的 HTML 元素引用以及数据本身。数据对象的 `lines` 属性表明我们需要一个折线图。

```
Flotr.draw(
    document.getElementById("chart"),
    [{ data: co2, lines: {show:true} }]
);
```

由于 Flotr2 不需要 jQuery，我们在示例中没有使用任何 jQuery 便利函数。如果您的页面中使用了 jQuery，可以稍微简化上述代码。无论哪种情况，图 1-6 都显示了结果。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_31_0.png)

**图 1-6：** 第一个图表显示了一个数据集。

该图清晰地显示了过去 50 多年 CO₂ 浓度的趋势。

### 第三步：添加温度数据

通过对代码进行简单的添加，我们可以在图表中加入温度测量值。

```
Flotr.draw(
    document.getElementById("chart"),
    [
        { data: co2, lines: {show:true} },
        { data: temp, lines: {show:true}, yaxis: 2 }
    ]
);
```

请注意，我们为温度数据添加了 `yaxis` 选项并将其值设为 2。这告诉 Flotr2 为温度数据使用一个不同的 y 轴刻度。

图 1-7 中的图表现在显示了相关年份的两种测量值，但它变得有些拥挤且令人困惑。数值紧贴图表边缘，且当存在多个垂直轴时，用户很难解读网格线。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_32_0.png)

**图 1-7：** 单个图表可以显示多个数据集。

### 第四步：提高图表的可读性

通过使用更多 Flotr2 选项，我们可以提高折线图可读性的几个方面。首先，我们可以去掉网格线，因为它们与温度测量值无关。

我们还可以扩展两个垂直轴的范围，为图表提供一定的留白。这两项更改都是 `draw()` 方法的附加选项。

```
Flotr.draw(
    document.getElementById("chart"),
    [
        { data: co2, lines: {show:true} },
        { data: temp, lines: {show:true}, yaxis: 2 }
    ],{
        grid: {horizontallines: false, verticallines: false},
        yaxis: {min: 300, max: 400},
        y2axis: {min: -0.15, max: 0.69}
    }
);
```

❶ 处的 `grid` 选项通过将 `horizontallines` 和 `verticallines` 属性都设置为 `false` 来关闭网格线。❷ 处的 `yaxis` 选项指定了第一个垂直轴（CO₂ 浓度）的最小值和最大值，而 ❸ 处的 `y2axis` 选项则指定了第二个垂直轴（温度差）的对应数值。

图 1-8 中生成的图表更整洁，更容易阅读。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_33_0.png)

**图 1-8：** 移除网格线并扩展轴范围使图表更易读。

### 第五步：阐明温度测量值

温度测量值对用户来说可能仍然令人困惑，因为它们并不是真正的温度，而是相对于 20 世纪平均值的偏差。让我们通过添加一条代表 20 世纪平均值的线并明确标注来传达这一区别。最简单的方法是创建一个“虚拟”数据集并将其添加到图表中。这个额外的数据集全部由零组成。

```
var zero = [];
for (var yr=1959; yr<2012; yr++) { zero.push([yr, 0]); };
```

当我们将该数据集添加到图表时，需要指明它对应于第二个 y 轴。由于我们希望这条线作为图表框架的一部分出现，而不是另一个数据集，让我们通过将其宽度设置为 1 像素、颜色设为深灰色并禁用阴影来降低其视觉权重。

```
Flotr.draw(
    document.getElementById("chart"),
    [
        { data: zero, lines: {show:true, lineWidth: 1}, yaxis: 2,
          shadowSize: 0, color: "#545454" },
        { data: co2, lines: {show:true} },
        { data: temp, lines: {show:true}, yaxis: 2 }
    ],{
        grid: {horizontalLines: false, verticalLines: false},
        yaxis: {min: 300, max: 400},
        y2axis: {min: -0.15, max: 0.69}
    }
);
```

如您所见，我们将零线放在数据集的首位。按照这个顺序，Flotr2 将在零线之上绘制实际数据，如图 1-9 所示，从而强化了它作为图表框架而非数据的角色。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_34_0.png)

**图 1-9：** *虚拟数据集可以强调图表轴上的某个位置。*

### 第六步：为图表添加标签

在本示例的最后一步中，我们将为图表添加适当的标签。这包括总标题以及单个数据集的标签。为了明确哪个轴是指温度，我们将在温度刻度上添加 "°C" 后缀。我们在每个序列的 `label` 选项中定义该数据系列的标签。总图表标题有其专属选项，而我们使用 `tickFormatter()` 函数来添加 "°C" 后缀。

```
Flotr.draw(
    document.getElementById("chart"),
    [ {
          data: zero,
          label: "20<sup>th</sup>-Century Baseline Temperature",
          lines: {show:true, lineWidth: 1},
          shadowSize: 0,
          color: "#545454"
       },
       {
          data: temp,
          label: "Yearly Temperature Difference (°C)",
          lines: {show:true}
       },
       {
          data: co2,
          yaxis: 2,
          label: "CO<sub>2</sub> Concentration (ppm)",
          lines: {show:true}
       }
    ],
    {
       title: "Global Temperature and CO<sub>2</sub> Concentration (NOAA Data)",
       grid: {horizontalLines: false, verticalLines: false},
       y2axis: {min: -0.15, max: 0.69,
                tickFormatter: function(val) {return val+" °C";}},
       yaxis: {min: 300, max: 400},
    }
);
```

对于轴上的每个值，格式化函数都会被调用并传入该值，Flotr2 希望它返回一个用于标签的字符串。如 ① 所示，我们只需将 " °C" 字符串附加到值之后。

请注意，我们还交换了 CO₂ 和温度图表的位置。现在我们将温度数据系列放在 CO₂ 系列之前。这样做是为了让两个温度量（基准线和差值）在图例中相邻出现，使它们之间的联系对用户来说更加清晰。



### 第 7 步：解决 Flotr2 的“Bug”

请务必参考第 14 页“创建基础柱状图”的第 9 步，了解如何解决 Flotr2 库中的一些“bug”。

## 使用饼图强调比例

在数据可视化领域，饼图并不太受青睐，这有充分的理由：它们很少是传达数据最有效的方式。在本节中，我们将逐步学习如何创建饼图，但首先让我们花点时间了解它们带来的问题。例如，图 1-11 显示了一个简单的饼图。你能从图中看出哪种颜色所占比例最大吗？最小的又是哪个？

![](img/ed03fa24c397ba7733b8b9b92bb2b106_37_0.png)

**图 1-11：** *饼图可能会导致数值难以比较。*

这很难分辨。因为人类并不擅长判断面积的相对大小，尤其是当这些面积不是矩形时。如果我们真的想比较这五个数值，柱状图的效果要好得多。图 1-12 用柱状图展示了相同的数值。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_37_1.png)

**图 1-12：** *柱状图通常使比较变得更容易。*

现在，对每种颜色进行排序就很简单了。使用柱状图，我们只需要比较一个维度——高度。这产生了一个简单的经验法则：如果你要相互比较不同的数值，请优先考虑柱状图。它几乎总是能提供最佳的可视化效果。

然而，在一种情况下，饼图会非常有效，那就是当我们想要将单个部分值与整体进行比较时。例如，我们想要可视化全球生活在贫困线以下的人口百分比。在这种情况下，饼图可能效果很好。以下是如何使用 Flotr2 构建此类图表的方法。

就像第 6 页“创建基础柱状图”的第 1 步一样，我们需要在网页中引入 Flotr2 库，并预留一个 `<div>` 元素来放置我们将要构建的图表。

### 第 1 步：定义数据

这里的数据非常简单。根据世界银行（http://www.newgeography.com/content/003325-alleviating-world-poverty-a-progress-report）的数据，截至 2008 年底，全球 22.4% 的人口每天生活费低于 1.25 美元。这就是我们想要通过图表强调的比例。

```
var data = [[[0,22.4]],[[1,77.6]]];
```

这里我们有一个包含两个数据系列的数组：一个代表贫困人口百分比 (22.4)，第二个代表其余部分 (77.6)。每个系列本身由一个点数组组成。在这个例子中，以及通常的饼图中，每个系列只有一个点，包含一个 x 值和一个 y 值（这两个值分别存储在另一个内部数组中）。对于饼图来说，x 值无关紧要，所以我们简单地填入占位值 0 和 1。

### 第 2 步：绘制图表

要绘制图表，我们需要调用 Flotr 对象的 `draw()` 方法。该方法接受三个参数：HTML 文档中用于放置图表的元素、图表数据以及任何配置选项。我们将从创建饼图所需的最小选项集开始。

```
window.onload = function () {
    Flotr.draw(document.getElementById("chart"), data, {
        pie: {
            show: true
        },
        yaxis: {
            showLabels: false
        },
        xaxis: {
            showLabels: false
        },
        grid: {
            horizontalLines: false,
            verticalLines: false
        }
    });
}
```

如你所见，与其它常见图表类型相比，Flotr2 创建一个最简单的饼图需要更多的选项。对于 x 轴和 y 轴，我们需要禁用标签，我们在 ❶ 和 ❷ 处将 `showLabels` 属性设置为 `false` 来实现。我们还必须关闭网格线，因为网格对于饼图来说没有意义。我们在 ❸ 和 ❹ 处将 `grid` 选项的 `verticalLines` 和 `horizontalLines` 属性设置为 `false` 从而实现。

由于 Flotr2 不需要 jQuery，因此在这个示例中我们没有使用任何 jQuery 便捷函数。如果你的页面中已经使用了 jQuery，你可以稍微简化这段代码。

图 1-13 是初步结果，但很难看出该图究竟想要展示什么。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_39_0.png)

**图 1-13：** *如果没有有效的标签，饼图可能难以解读。*

### 第 3 步：为数值添加标签

下一步是添加一些文本标签和图例，以指示图表显示的内容。为了单独地为每个数值添加标签，我们需要更改数据的结构。我们不再使用系列数组，而是创建一个对象来存储每个系列。每个对象的 `data` 属性将包含相应的系列，我们将添加一个 `label` 属性用于文本标签。

```
var data = [
    {data: [[0,22.4]], label: "Extreme Poverty"},
    {data: [[1,77.6]]}
];
```

通过这种数据结构，Flotr2 将自动识别与每个系列关联的标签。现在当我们调用 `draw()` 方法时，只需添加一个 `title` 选项。Flotr2 会在图表上方添加标题，并创建一个简单的图例，用我们的标签标识饼图的各个部分。为了让图表更具吸引力，我们将在标题中提出一个问题。这就是为什么我们只在图表中为其中一个区域添加标签的原因：被标记的区域回答了标题中的问题。

```
Flotr.draw(document.getElementById("chart"), data, {
    title: "How Much of the World Lives on $1.25/Day?",
    pie: {
        show: true
    },
    yaxis: {
        showLabels: false
    },
    xaxis: {
        showLabels: false
    },
    grid: {
        horizontalLines: false,
        verticalLines: false
    }
});
```

图 1-14 中的图表非常清晰地揭示了数据。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_40_0.png)

**图 1-14：** *标签和标题有助于增强图表的吸引力。*

虽然饼图在数据可视化领域名声不佳，但在某些应用场景中它们非常有效。它们不擅长让用户比较多个数值，但如本例所示，它们能提供一个简洁且易于理解的画面，展示单个数值在整体中所占的比例。

### 第 4 步：解决 Flotr2 的“Bug”

请务必参考第 14 页“创建基础柱状图”的第 9 步，了解如何解决 Flotr2 库中的一些“bug”。

## 使用散点图绘制 X/Y 数据

柱状图通常最适合可视化主要由单一量级组成的数据（例如我们之前创建的柱状图中的获胜次数）。但如果我们想探索两个不同量级之间的关系，散点图可能更有效。例如，假设我们想要可视化一个国家的医疗保健支出（一个量级）与其预期寿命（第二个量级）之间的关系。让我们通过一个示例来看看如何为这些数据创建散点图。

就像第 6 页“创建基础柱状图”的第 1 步一样，我们需要在网页中引入 Flotr2 库，并预留一个 `<div>` 元素来放置我们将要构建的图表。

### 第 1 步：定义数据

在本例中，我们将使用经济合作与发展组织 (OECD; http://www.oecd-ilibrary.org/social-issues-migration-health/data/oecd-health-statistics_health-data-en) 的 2012 年报告。该报告包含了医疗保健支出占国内生产总值的百分比以及出生时的平均预期寿命。（虽然报告在 2012 年底发布，但包含的是 2010 年的数据。）这里你可以看到存储在 JavaScript 数组中的部分数据摘录：

```
var health_data = [
    {  country: "Australia",     spending:  9.1,  life: 81.8  },
    {  country: "Austria",       spending: 11.0,  life: 80.7  },
    {  country: "Belgium",       spending: 10.5,  life: 80.3  },
    // Data set continues...
]
```

### 第 2 步：格式化数据

通常情况下，我们需要对原始数据进行一定的结构调整，使其符合 Flotr2 要求的格式。接下来的 JavaScript 代码展示了这一过程。我们从一个空的 `data` 数组开始，遍历源数据。对于源 `health_data` 中的每个元素，我们提取图表所需的数据点，并将其推入 `data` 数组中。

```
var data = [];
for (var i = 0; i < health_data.length; i++) {
    data.push([
        health_data[i].spending,
        health_data[i].life
    ]);
};
```

由于 Flotr2 不需要 jQuery，因此在这个示例中我们没有使用任何 jQuery 便捷函数。但如果你因为其他原因在页面中使用了 jQuery，例如，你可以使用 `.map()` 函数来简化这段重组代码。（在第 55 页“选择图表内容”的第 7 步中，有一个关于 jQuery `.map()` 函数的详细示例。）

### 第 3 步：绘制数据

现在我们只需要调用 `Flotr` 对象的 `draw()` 方法来创建图表。在第一次尝试中，我们将使用默认选项。



```javascript
Flotr.draw(
    document.getElementById("chart"),
    [{ data: data, points: {show:true} }]
);
```

如你所见，Flotr2 至少需要两个参数。第一个是我们 HTML 文档中希望放置图表的元素，第二个是图表的数据。数据采用数组的形式。通常情况下，Flotr2 可以在同一个图表上绘制多个序列，因此该数组可能包含多个对象。但在我们的案例中，我们只绘制一个序列，所以数组中只有一个对象。该对象定义了数据本身，并告知 Flotr2 显示点而非线条。图 1-15 展示了我们的结果。请注意，点被紧紧地压在图表的边缘。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_42_0.png)

**图 1-15：** *默认的散点图选项没有提供任何边距。*

### 第 4 步：调整图表轴

第一次尝试效果还不错，但 Flotr2 会自动计算每个轴的范围，而其默认算法通常会导致图表显得过于拥挤。Flotr2 确实有一个自动缩放（autoscale）选项；如果你设置它，库会尝试自动为相关轴寻找合理的范围。遗憾的是，根据我的经验，Flotr2 建议的范围很少能比默认选项有显著改善，因此在大多数情况下，我们最好显式地设置它们。以下是我们为图表进行设置的方法：

```javascript
Flotr.draw(
    document.getElementById("chart"),
    [{
        data: data,
        points: {show:true}
    }],
    {
      xaxis: {min: 5, max: 20},
      yaxis: {min: 70, max: 85}
    }
);
```

我们在 `draw()` 方法中添加了第三个参数，其中包含了我们的选项，在这种情况下，它们是 x 轴和 y 轴的属性。在每种情况下，我们都显式地设置了最小值和最大值。通过指定能给数据留出一点“呼吸空间”的范围，我们使图 1-16 中的图表变得更容易阅读。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_43_0.png)

**图 1-16：** *指定自定义轴使图表更易于阅读。*

### 第 5 步：为数据添加标签

到目前为止，我们的图表看起来相当不错，但它没有告诉用户他们看到的是什么。我们需要添加一些标签来标识数据。再增加几个选项可以让图表更加清晰：

```javascript
Flotr.draw(
  document.getElementById("chart"),
  [
    {
      data: data, points: {show:true}
    },
  ],
  {
    title: "Life Expectancy vs. Health-Care Spending",
    subtitle: "(by country, 2010 OECD data)",
    xaxis: {min: 5, max: 20, tickDecimals: 0,
      title: "Spending as Percentage of GDP"},
    yaxis: {min: 70, max: 85, tickDecimals: 0, title: "Years"}
  }
);
```

**title** 和 **subtitle** 选项赋予了图表整体的标题和副标题，而 **xaxis** 和 **yaxis** 选项中的 **title** 属性则为这些轴命名了标签。除了添加标签外，我们还通过修改 ❶ 和 ❷ 处的 **tickDecimals** 属性，告诉 Flotr2 去掉 x 轴和 y 轴数值中不必要的小数点。图 1-17 中的图表看起来好多了。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_44_0.png)

**图 1-17：** *标签和标题使图表内容更加清晰。*

### 第 6 步：明确 X 轴

虽然我们的图表比第一次尝试有了明显进步，但数据呈现上仍有一个令人困扰的问题。x 轴代表百分比，但该轴的标签显示的是整数。这种不一致可能会给用户带来初步的困惑，所以让我们解决它。Flotr2 允许我们按照自己的意愿格式化轴标签。在这个例子中，我们只需要在数值后面添加一个百分号。这非常简单：

```javascript
Flotr.draw(
    document.getElementById("chart"),
    [
        {
            data: data, points: {show:true}
        },
        {
            title: "Life Expectancy vs. Health-Care Spending",
            subtitle: "(by country, 2010 OECD data)",
            xaxis: {min: 5, max: 20, tickDecimals: 0,
                title: "Spending as Percentage of GDP",
                tickFormatter: function(val) {return val+"%"}},
            yaxis: {min: 70, max: 85, tickDecimals: 0, title: "Years"}
        }
    ]
);
```

诀窍在于前述代码中 ❶ 处的 `xaxis` 选项的 `tickFormatter` 属性。该属性指定了一个函数。当 `tickFormatter` 存在时，Flotr2 不会自动绘制标签。相反，在每个需要绘制标签的点上，它会调用我们的函数。传递给函数的参数是标签的数值。Flotr2 要求函数返回一个字符串，并将其用作标签。在我们的案例中，我们只是在数值后面添加了一个百分号。

在图 1-18 中，随着在水平轴上添加百分比数值标签，我们得到了一个能够清晰呈现数据的图表。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_45_0.png)

**图 1-18：** 格式化轴标签使内容更加清晰。

散点图擅长揭示两个不同变量之间的关系。在这个例子中，我们可以看到预期寿命与医疗支出的关系。总体而言，支出越多，寿命越长。

### 第 7 步：回答用户的问题

现在我们的图表已经成功呈现了数据，我们可以开始从用户的角度更仔细地观察这个可视化结果。我们尤其希望预判用户可能提出的问题，并尝试直接在图表上给出答案。目前图表中至少出现了三个问题：

- 1. 显示了哪些国家？
- 2. 是否存在地区差异？
- 3. 最右边那个数据点是什么？

回答这些问题的一种方法是为每个数据点添加鼠标悬停效果（或工具提示）。但在这个例子中，出于几个原因我们不会采用这种方法。首先（也是最明显的），交互式可视化是第 2 章的主题；本章仅讨论静态图表和图形。其次，对于使用智能手机或平板电脑等触摸设备访问网站的用户来说，鼠标悬停和工具提示是无效的。如果我们要求用户必须拥有鼠标才能完全理解我们的可视化图表，我们可能会忽略掉相当大一部分（且快速增长的）用户群体。

我们解决这个问题的方法是将数据分为多个序列，这样我们就可以独立地为每个序列着色和贴标签。以下是将数据按区域划分的第一步：

```javascript
var pacific_data = [
    { country: "Australia",    spending: 9.1, life: 81.8 },
    { country: "New Zealand",  spending: 10.1, life: 81.0 },
];
var europe_data = [
    { country: "Austria",       spending: 11.0, life: 80.7 },
    { country: "Belgium",      spending: 10.5, life: 80.3 },
    { country: "Czech Republic", spending: 7.5, life: 77.7 },
];
// Data set continues...

var us_data = [
    { country: "United States", spending: 17.6, life: 78.7 }
];
```

在这里，我们将美国设为自己的序列，与美洲序列分开。这是因为美国是图表最右侧的离群数据点。我们的用户可能想知道该点的具体国家，而不仅仅是它所属的区域。对于其他国家，仅凭区域标识可能就足够了。和之前一样，我们需要将这些数组重构为 Flotr2 的格式。代码与第 4 步相同，我们只是为每个数据集重复一遍。

```javascript
var pacific=[], europe=[], americas=[], mideast=[], asia=[], us=[];
for (i = 0; i < pacific_data.length; i++) {
    pacific.push([ pacific_data[i].spending, pacific_data[i].life ]);
}
for (i = 0; i < europe_data.length; i++) {
    europe.push([ europe_data[i].spending, europe_data[i].life ]);
}
// Code continues...
```

一旦我们将国家分离开，就可以将它们的数据作为不同的序列传递给 Flotr2。在这里我们可以看到为什么 Flotr2 要求其数据参数为数组。每个序列都是数组中的一个独立对象。

```javascript
Flotr.draw(
    document.getElementById("chart"),
    [
        { data: pacific,  points: {show:true} },
        { data: europe,   points: {show:true} },
        { data: americas, points: {show:true} },
        { data: mideast,  points: {show:true} },
        { data: asia,     points: {show:true} },
        { data: us,       points: {show:true} }
    ],{
        title: "Life Expectancy vs. Health-Care Spending",
        subtitle: "(by country, 2010 OECD data)",
        xaxis: {min: 5, max: 20, tickDecimals: 0,
                title: "Spending as Percentage of GDP",
                tickFormatter: function(val) {return val+"%"}},
        yaxis: {min: 70, max: 85, tickDecimals: 0, title: "Years"}
    }
);
```

现在，根据区域将国家分在不同的数据序列中，Flotr2 会像图 1-19 所示那样为不同区域着不同的颜色。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_47_0.png)

作为最后的增强，我们在图表中添加一个标识区域的图例。



```javascript
Flotr.draw({
	document.getElementById("chart"),
	[
		{ data: pacifica, label: "太平洋", points: {show:true} },
		{ data: europe, label: "欧洲", points: {show:true} },
		{ data: americas, label: "美洲", points: {show:true} },
		{ data: mideast, label: "中东", points: {show:true} },
		{ data: asia, label: "亚洲", points: {show:true} },
		{ data: us, label: "美国", points: {show:true} }
	],
	{
		title: "预期寿命与医疗支出对比（2010年OECD数据）",
		xaxis: {min: 5, max: 25, tickDecimals: 0,
			title: "支出占GDP的百分比",
			tickFormatter: function(val) {return val+"%"}},
		yaxis: {min: 70, max: 85, tickDecimals: 0, title: "年"},
		legend: {position: "ne"}
	}
);
```
为了给图例留出空间，我们在❶处增加了x轴的范围，并在❷处将图例定位在东北象限。
这一添加为我们带来了如图1-20所示的最终图表。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_48_0.png)

**图 1-20：** *添加图例完成了图表。*

### 步骤 8：绕过 Flotr2 的“bug”

请务必参考第14页“创建基础柱状图”的步骤9，了解如何绕过 Flotr2 库中的一些“bug”。

## 使用气泡图为 X/Y 数据添加数量级

传统的散点图，如前一个示例中所述，显示两个值之间的关系：x轴和y轴。然而，有时仅靠两个值不足以可视化我们想要的数据。如果我们需要可视化三个变量，我们可以使用散点图框架来表示其中两个变量，然后根据第三个变量改变点的大小。由此产生的图表就是气泡图。

不过，有效使用气泡图需要一些谨慎。正如我们之前在饼图中看到的，人类并不擅长准确判断非矩形形状的相对面积，因此气泡图不适用于对气泡大小进行精确比较。但是，如果你的第三个变量只传达数量的大致感觉而非精确测量，那么气泡图可能是合适的。

在这个示例中，我们将使用气泡图来可视化2005年卡特里娜飓风的路径。我们的x值和y值将表示位置（经纬度），我们将确保用户能够非常准确地解读这些值。对于第三个值——气泡面积——我们将使用风暴的持续风速。由于风速无论如何都是一个大致的值（因为阵风时大时小），所以一个大致的印象就足够了。

正如第6页“创建基础柱状图”的步骤1一样，我们需要在网页中包含 Flotr2 库，并预留一个 `<div` 元素来容纳我们将要构建的图表。

### 步骤 1：定义数据

我们将以美国国家海洋和大气管理局（NOAA）的卡特里娜飓风观测数据开始我们的示例。数据包括观测点的经纬度和以英里每小时为单位的持续风速。

```javascript
var katrina = [
  { north: 23.2, west: 75.5, wind: 35 },
  { north: 24.0, west: 76.4, wind: 35 },
  { north: 25.2, west: 77.0, wind: 45 },
  // 数据集继续…
]
```

对于气泡图，Flotr2 需要每个数据点是一个数组而不是对象，因此让我们构建一个简单的函数将源数据转换为该格式。为了使函数更通用，我们可以使用一个可选参数来指定过滤函数。在我们提取数据点的同时，我们可以反转经度的符号，以便从西到东从左到右显示。

```javascript
function get_points(source_array, filter_function) {
    var result = [];
    for (var i=0; i<source_array.length; i++) {
        if ( (typeof filter_function === "undefined")
            || (typeof filter_function !== "function")
            || filter_function(source_array[i]) ) {
            result.push([
                source_array[i].west * -1,
                source_array[i].north,
                source_array[i].wind
            ]);
        }
    }
    return result;
}
```

我们函数的代码从将返回值（`result`）在 ➊ 处设置为空数组开始。然后它逐个元素地遍历输入数组 `source_array`。如果 `filter_function` 参数可用，并且它是一个有效的函数，我们的代码就会调用该函数，并将源数组元素作为参数传入。如果函数返回 true，或者参数中没有传入函数，那么我们的代码就从源元素中提取数据点并将其推送到结果数组中。

如你所见，`filter_function` 参数是可选的。如果调用者省略它（或者它不是有效的函数），那么源中的每个点最终都会出现在结果中。我们暂时不会使用过滤函数，但它将在本示例的后续步骤中派上用场。

### 步骤 2：为图表创建背景

因为图表的x值和y值将表示位置，所以地图是完美的图表背景。为了避免任何版权问题，我们将使用 Stamen Design (http://stamen.com/) 的地图图像，这些图像使用来自 OpenStreetMap (http://openstreetmap.org/) 的数据。两者分别在知识共享许可 CC BY 3.0 (http://creativecommons.org/licenses/by/3.0) 和 CC BY SA (http://creativecommons.org/licenses/by-sa/3.0) 下提供。

当处理地图时，投影可能是一个棘手的问题，但绘制的区域越小，投影的影响就越小，并且它们在绘制区域的中心位置不太关键。在这个示例中，由于其相对较小的面积且活动集中在中心，我们将假设地图图像使用墨卡托投影。这个假设让我们在将经纬度转换为x值和y值时，避免进行任何高级的数学变换。

图1-21显示了我们将叠加飓风路径的地图图像。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_51_0.png)

**图 1-21：** 地图图像可用作图表的背景。

### 步骤 3：绘制数据

我们将经过几次迭代才能使图表达到我们想要的样子，但让我们从最少的选项开始。我们需要指定的一个参数是气泡半径。对于像这个示例这样的静态图表，尝试几个值以找到最佳尺寸是最简单的。对于我们的图表，0.3 的值似乎很有效。除了选项之外，draw() 方法还期望一个包含图表的 HTML 元素以及数据本身。

```javascript
Flotr.draw(
    document.getElementById("chart"),
    [{
        data: get_points(katrina),
        bubbles: {show:true, baseRadius: 0.3}
    }]
);
```

如你所见，我们正在使用我们的转换函数从源中提取数据。该函数的返回值直接用作 draw() 的第二个参数。

目前，我们还没有费心处理背景图像。一旦我们调整了数据，就会将其添加到图表中。图1-22的结果仍需改进，但它是一个可行的起点。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_52_0.png)

**图 1-22**：一个基本的气泡图改变了数据点的大小。

### 步骤 4：添加背景

现在我们已经看到 Flotr2 如何绘制我们的数据，我们可以添加背景图像了。我们希望同时添加一些其他内容。首先，既然我们添加了背景，就可以移除网格线。其次，让我们禁用轴标签；经纬度值对于普通用户来说意义不大，而且有了地图当然就不需要了。最后，也是最重要的，我们需要调整图表的比例尺以匹配地图图像。

```javascript
Flotr.draw(
    document.getElementById("chart"),
    [{
        data: get_points(katrina),
        bubbles: {show:true, baseRadius: 0.3}
    }],
    {
        grid: {
            backgroundImage: "img/gulf.png",
            horizontalLines: false,
            verticalLines: false
        },
        yaxis: {showLabels: false, min: 23.607, max: 33.657},
        xaxis: {showLabels: false, min: -94.298, max: -77.586}
    }
);
```



我们从 ● 开始添加了 `grid` 选项，以告知 Flotr2 省略水平和垂直网格线，并指定背景图像。我们的图像显示的纬度值范围是从 23.607°N 到 33.657°N，经度范围是从 77.586°W 到 94.298°W。在 ● 和 ● 处，我们将这些值作为 `xaxis` 和 `yaxis` 选项的范围提供，并禁用了两个轴的标签。请注意，因为我们处理的是 0 度以西的经度，所以我们使用了负值。

此时，图 1-23 中的图表看起来已经相当不错了。我们可以清晰地看到飓风的路径，并能感觉到风暴是如何增强和减弱的。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_53_0.png)

**图 1-23**：以地图作为背景图像，图表具有了有意义的上下文。

### 第 5 步：为气泡着色

这个示例给了我们一个机会，可以在不过度干扰用户的情况下向用户提供更多信息：我们可以修改气泡的颜色。让我们利用这个自由度来标示每个测量点上风暴强度的 Saffir-Simpson 分级。

- 这里我们可以利用我们在数据格式化函数中包含的过滤选项。Saffir-Simpson 分级是基于风速的，因此我们将基于 `wind` 属性进行过滤。例如，以下是如何仅提取代表 1 级飓风（风速在每小时 74 到 95 英里之间）的数值。我们传递给 `get_points` 的函数仅在风速合适时返回 `true`。

```javascript
cat1 = get_points(katrina, function(obs) {
    return (obs.wind >= 74) && (obs.wind < 95);
});
```

为了让 Flotr2 为不同的强度分配不同的颜色，我们使用以下代码将数据分为多个系列。每个系列都有自己的颜色。除了五个飓风等级外，我们还解析出了热带风暴和热带低气压强度的点。

```javascript
Flotr.draw(
    document.getElementById("chart"),
    [
        {
            data: get_points(katrina, function(obs) {
                        return (obs.wind < 39);
                    }),
            color: "#74add1",
            bubbles: {show:true, baseRadius: 0.3, lineWidth: 1}
        },{
        // Options continue...
        },{
            data: get_points(katrina, function(obs) {
                        return (obs.wind >= 157);
                    }),
            color: "#d73027",
            label: "Category 5",
            bubbles: {show:true, baseRadius: 0.3, lineWidth: 1}
        }
    ],{
        grid: {
            backgroundImage: "img/gulf.png",
            horizontalLines: false,
            verticalLines: false
        },
        yaxis: {showLabels: false, min: 23.607, max: 33.657},
        xaxis: {showLabels: false, min: -94.298, max: -77.586},
        legend: {position: "sw"}
    }
);
```

我们还为飓风等级添加了标签，并将图例放置在图表的左下角，如图 1-24 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_55_0.png)

**图 1-24**：不同的颜色可以指示风力强度。

### 第 6 步：调整图例样式

默认情况下，Flotr2 似乎倾向于让所有元素尽可能大。图 1-24 中的图例就是一个很好的例子：它看起来很拥挤且不美观。幸运的是，解决方法相当简单：我们只需添加一些 CSS 样式来给图例提供内边距（padding）。我们还可以显式设置图例的背景颜色，而不是依赖 Flotr2 对不透明度的操作。

```css
.flotr-legend {
    padding: 5px;
    background-color: #ececec;
}
```

为了防止 Flotr2 为图例创建自己的背景，请将不透明度（opacity）设置为 0。

```javascript
Flotr.draw(
    document.getElementById("chart")
        // Additional options...
        legend: {position: "sw", backgroundOpacity: 0,},
        // Additional options...
```

经过最后的调整，我们得到了图 1-25 的最终成品。我们不想使用 Flotr2 选项来指定标题，因为 Flotr2 会以不可预测的幅度缩小图表区域（因为我们无法预测用户浏览器中的字体大小）。这将扭曲我们的纬度转换。当然，使用 HTML 来提供标题是非常简单的。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_56_0.png)

**图 1-25**：气泡图展示了位置以及第三个维度（风速）。

气泡图在二维散点图的基础上增加了一个维度。事实上，正如我们的示例所示，它可以增加两个进一步的维度。该示例使用气泡大小表示风速，使用颜色表示飓风的分级。然而，这两个额外数值都需要谨慎对待。人类不擅长比较二维面积，也无法轻松比较相对的深浅或颜色。我们绝不应使用气泡图的额外维度来传递关键数据或精确数量。相反，它们在像这样一个示例中效果最好——无论是精确的风速还是具体的分级，都不需要像位置那样精确。很少有人能分辨出每小时 100 英里和 110 英里风速的区别，但他们肯定能分辨出新奥尔良和达拉斯的区别。

### 第 7 步：规避 Flotr2 “Bug”

请务必参考第 14 页“创建基础柱状图”的第 9 步，了解如何规避 Flotr2 库中的一些“Bug”。

## 使用雷达图显示多维数据

如果你拥有许多维度的数据，雷达图可能是最有效的可视化方式。不过，雷达图不如其他图表那样常见，这种陌生感使得用户更难对其进行解读。如果你设计雷达图，请小心不要增加这种负担。

当你的数据具有以下几个特征时，雷达图最有效：

- 展示的数据点不多。半打（6个）数据点大约是雷达图所能容纳的最大限度。
- 数据点具有多个维度。如果你的数据只有两到三个维度，使用更传统的图表类型可能会更好。雷达图在数据具有四个或更多维度时才发挥作用。
- 每个数据维度都是一个至少可以排序（例如从好到坏）的量表，即使没有直接分配数字。雷达图在处理仅为任意类别（如政党或国籍）的数据维度时效果不佳。

雷达图的一个经典用途是分析体育队伍中球员的表现。例如，考虑美国职业篮球联赛 (NBA) 中迈阿密热火队 2012 年的首发阵容。这里只有五个数据点（五名球员）。存在多个维度——得分、助攻、篮板、盖帽、抢断等——并且每个维度都有自然的数值。

表 1-1 显示了球员在 2011-2012 赛季的场均数据以及球队总计（包括非首发球员的贡献）。

### 表 1-1：迈阿密热火 2011-2012 赛季

| 球员 | 得分 | 篮板 | 助攻 | 抢断 | 盖帽 |
|---|---|---|---|---|---|
| Chris Bosh | 17.2 | 7.9 | 1.6 | 0.8 | 0.8 |
| Shane Battier | 5.4 | 2.6 | 1.2 | 1.0 | 0.5 |
| LeBron James | 28.0 | 8.4 | 6.1 | 1.9 | 0.8 |
| Dwyane Wade | 53.0 | 5.0 | 4.5 | 1.7 | 1.3 |
| Mario Chalmers | 10.2 | 2.9 | 3.6 | 1.4 | 0.2 |
| 球队总计 | 98.2 | 41.3 | 19.3 | 8.5 | 5.3 |

就像第 6 页“创建基础柱状图”的第 1 步一样，我们需要在网页中包含 Plotly2 库，并预留一个 `<div>` 元素来包含我们将要构建的图表。

### 第 1 步：定义数据

我们将从一个典型的 JavaScript 表达式开始定义球队统计数据。在我们的示例中，我们将使用一个对应于每位首发球员的对象数组，以及一个代表整个球队的独立对象。

```javascript
var players = [
  { player: "Chris Bosh", points: 17.2, rebounds: 7.9, assists: 1.6, steals: 0.8, blocks: 0.8 },
  { player: "Shane Battier", points: 5.4, rebounds: 2.6, assists: 1.2, steals: 1.0, blocks: 0.5 },
];
```



```javascript
{
  player: "LeBron James",  points: 28.0, rebounds: 8.4, assists: 6.1,
    steals: 1.9, blocks: 0.8 },
  { player: "Dwyane Wade",   points: 22.3, rebounds: 5.0, assists: 4.5,
    steals: 1.7, blocks: 1.3 },
  { player: "Mario Chalmers", points: 10.2, rebounds: 2.9, assists: 3.6,
    steals: 1.4, blocks: 0.2 }
];
var team = {
  points:  98.2,
  rebounds: 41.3,
  assists:  19.3,
  steals:   8.5,
  blocks:   5.3
};
```

为了绘制有效的雷达图，我们需要将所有数值归一化到统一的尺度。在本例中，我们将原始统计数据转换为球队百分比。例如，我们不将勒布朗·詹姆斯的得分显示为 28.0，而是显示为 29%（28.0/98.2）。

我们可以使用几个函数将原始统计数据转换为用于图表的对象。第一个函数返回单个球员的统计数据对象。它只需在球员数组中搜索该球员的姓名。第二个函数遍历球队对象中的每项统计，获取指定球员的相应统计数据，并对其值进行归一化。返回的对象将包含一个等于球员姓名的 `label` 属性，以及一个该球员归一化统计数据的数组。

```javascript
var get_player = function(name) {
  for (var i=0; i<players.length; i++) {
    if (players[i].player === name) return players[i];
  }
}
var player_data = function(name) {
  var obj = {}, i = 0;
  obj.label = name;
  obj.data = [];
  for (var key in team) {
    obj.data.push([i, 100*get_player(name)[key]/team[key]]);
    i++;
  };
  return obj;
};
```

例如，调用函数 `player_data("LeBron James")` 将返回以下对象：

```javascript
{
  label: "LeBron James",
  data:  [
         [0,28.513238289205702],
         [1,20.33989305084746],
         [2,31.60621761658031],
         [3,22.35294117470587],
         [4,15.09433962264151]
  ]
}
```

对于具体的统计数据，我们使用从 0 到 4 的计数器。稍后我们将看到如何将这些数字映射到有意义的值。

由于 Flotr2 不需要 jQuery，我们在前面的代码中没有使用任何 jQuery 的便捷函数。我们也没有充分利用 JavaScript 标准（包括 `.each()` 等方法），因为 Internet Explorer 9 之前的版本不支持这些方法。如果你的页面因其他原因需要使用 jQuery，或者你不需要支持旧版 IE，则可以大大简化这段代码。

我们将使用的最后一段代码是一个简单的图表统计标签数组。顺序必须与 `player_data()` 返回的顺序一致。

```javascript
var labels = [
  [0, "Points"],
  [1, "Rebounds"],
  [2, "Assists"],
  [3, "Steals"],
  [4, "Blocks"]
];
```

### 第 2 步：创建图表

只需调用一次 Flotr2 的 `draw()` 方法即可创建我们的图表。我们需要指定放置图表的 HTML 元素以及图表数据。对于数据，我们将使用前面展示的 `get_player()` 函数。

```javascript
Flotr.draw(document.getElementById("chart"),
  [
    player_data("Chris Bosh"),
    player_data("Shane Battier"),
    player_data("LeBron James"),
    player_data("Dwyane Wade"),
    player_data("Mario Chalmers")
  ],
  {
    title: "2011/12 Miami Heat Starting Lineup – Contribution to Team Total",
    radar: { show: true },
    grid: { circular: true },
    xaxis: { ticks: labels },
    yaxis: { showLabels: false, min:0, max: 33 }
  }
);
```

这段代码还包含了一些选项。在 ❶ 处的 `title` 选项提供了图表的整体标题，在 ❷ 处的 `radar` 选项告诉 Flot2 我们想要的图表类型。对于雷达图，我们还必须显式指定圆形网格（而非矩形网格），因此我们使用 ❸ 处的 `grid` 选项来实现。最后两个选项详细说明了 x 轴和 y 轴的设定。对于 x 轴，我们使用 `labels` 数组为每个统计数据命名；对于 y 轴，我们完全不使用标签，并显式指定了最小值和最大值。

唯一真正的诀窍是让 HTML 容器足够宽，以容纳图表本身和图例，因为 Flot2 在计算尺寸方面做得不够好。对于这种静态图表而言，试错是最简单的方法，最终得到如图 1-26 所示的图表。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_60_0.png)

**图 1-26：** 雷达图让用户能够同时比较多个数据变量。

虽然这对 NBA 球迷来说并不意外，但该图表清楚地展示了勒布朗·詹姆斯对球队的价值。他在五项主要统计数据中占据了四项榜首。

雷达图仅适用于少数特定应用场景，但在变量数量适中且每个变量易于量化的情况下，它可以非常有效。在图 1-26 中，每个球员在图表上的区域大致对应于他在所有变量中的总贡献。红色区域的相对大小使詹姆斯的总贡献一目了然。

### 第 3 步：解决 Flot2 的"Bug"

请务必参考第 14 页"创建基本条形图"的第 9 步，了解如何解决 Flot2 库中的一些"bug"。

## 总结

本章示例快速介绍了多种标准数据图表类型，这些是可视化数据最简单、最直接的工具。每种图表对于某些类型的可视化都特别有效。

- **条形图**：图表中的主力军。有效展示数量在少量常规时间间隔内的变化，或比较几个不同的数量。
- **折线图**：当需要展示大量数据值时，或者展示按不规律计划变化的数量时，比条形图更有效。
- **饼图**：经常被过度使用，但可以有效地突出显示单个值在整个中的比例。
- **散点图**：有效展示两个值之间可能存在的关系。
- **气泡图**：为散点图添加第三个值，但应谨慎使用，因为很难准确评估圆形区域的相对面积。
- **雷达图**：设计用于在一张图表上展示主题的多个方面。对许多用户来说不太熟悉，但在某些特定情况下可以有效使用。

# 2 让图表交互起来

在第 1 章中，我们了解了如何创建各种简单的静态图表。在许多情况下，这类图表是理想的可视化方式，但它们没有利用 Web 的一个重要特性——交互性。有时你不仅仅是想向用户展示数据；你还想让他们有机会探索数据，关注他们觉得特别有趣的元素，或者考虑替代方案。在这些情况下，我们可以利用 Web 作为媒介的优势，为可视化添加交互性。

由于它们是为 Web 设计的，本书中介绍的所有库和工具包几乎都包含对交互性的支持。第 1 章中使用的 Flotr2 库当然也是如此。但让我们借此机会探索另一种选择。在本章中，我们将使用 **Flot 库**（http://www.flotcharts.org/），它基于 jQuery，具有非常强大的交互式图表和实时图表支持。

在本章中，我们还将坚持单一数据来源：全球各国的国内生产总值（GDP）。这些数据可从*世界银行*（http://data.worldbank.org/）公开获取。这似乎不是最令人兴奋的数据，但有效的可视化甚至能让最普通的数据变得生动起来。你将学到：

- 如何让用户选择图表内容
- 如何让用户放大图表以查看更多细节
- 如何让图表响应用户的鼠标移动
- 如何使用 AJAX 服务动态获取图表数据

## 选择图表内容

如果你在 Web 上面向大量受众展示数据，你可能会发现不同用户对你的数据的不同方面特别感兴趣。以全球 GDP 数据为例，我们可以预期个别用户会对他们自己所在地区的数据最感兴趣。如果我们能预见到用户的这类需求，我们就可以构建可视化来回答他们的问题。

在本例中，我们的目标受众是全球性的，我们希望展示所有地区的数据。然而，为了满足个人用户的需求，我们可以让地区变得可选择；也就是说，用户将能够显示或隐藏来自每个地区的数据。如果某些用户不关心特定地区的数据，他们可以选择不显示。

交互式可视化通常比简单的静态图表需要更多的思考。不仅数据的初始呈现必须有效，用户控制呈现的方式*以及*呈现响应的方式也必须有效。通常有助于明确地考虑每一项要求。

1. 确保初始静态呈现有效地展示数据。
2. 向页面添加任何用户控件，并确保它们对可视化有意义。
3. 添加使控件生效的代码。

我们将在下面的示例中逐一解决这些阶段。



### 第 1 步：引入所需的 JavaScript 库

由于我们使用 Flot 库来创建图表，因此需要将该库引入到我们的网页中。由于 Flot 依赖于 jQuery，我们同样需要将 jQuery 引入页面。幸运的是，jQuery 和 Flot 都是流行的库，可以通过公开的*内容分发网络 (CDNs)* 获取。这使你可以选择从 CDN 加载两者，而无需在自己的站点上托管。依赖 CDN 有几个优点：

- **更好的性能**：如果用户之前访问过从同一个 CDN 获取这些库的其他网站，那么这些库可能已经存在于浏览器的本地缓存中。在这种情况下，浏览器只需从缓存中检索它们，从而避免了额外网络请求带来的延迟。（关于性能的不同看法，请参阅下一个列表中的第二个缺点。）
- **更低的成本**：无论如何，站点的成本通常取决于带宽的使用量。如果用户能够从 CDN 获取库，那么服务其请求所需的带宽将不会计入你的站点成本。

当然，使用 CDN 也有缺点。

- **失去控制权**：如果 CDN 宕机，那么你的页面所需的库将无法使用。这使得你站点的功能取决于 CDN 的稳定性。虽然有方法可以减轻此类故障的影响，例如你可以尝试从 CDN 检索，如果请求失败则回退到自行托管的副本，但实现这种回退机制较为复杂，且可能会在代码中引入错误。
- **缺乏灵活性**：对于 CDN 托管的库，你通常只能在有限的选项中进行选择。例如，在这种情况下我们需要 jQuery 和 Flot 两个库。CDN 仅将这些库作为独立文件提供，因此为了获取两者，我们需要发起两次网络请求。相反，如果我们自行托管这些库，可以将它们合并为一个文件，从而将所需的请求数量减少一半。对于高延迟网络（如移动网络），请求数量可能是决定网页性能的最大因素。

并非所有情况都有绝对的标准答案，因此你需要根据自身需求权衡这些选项。在本示例（以及本章的其他示例）中，我们将使用 CloudFlare CDN。

除了 jQuery 库外，Flot 还依赖于 HTML canvas 特性。为了支持 IE8 及更早版本，我们将把 `excanvas.min.js` 库引入页面，并确保只有 IE8 及更早版本会加载它，就像我们在第 1 章中制作柱状图时所做的那样。此外，由于 excanvas 没有公开的 CDN，我们必须将其托管在自己的服务器上。以下是开始编写的骨架代码：

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <!-- Content goes here -->
    <!--[if IE 8]><script src="js/excanvas.min.js"></script><![endif]-->
    <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/flot/0.7/jquery.flot.min.js"></script>
  </body>
</html>
```

如你所见，我们将 JavaScript 库放在了文档的末尾。这种方法允许浏览器加载整个 HTML 标记并开始布局页面，同时等待服务器提供 JavaScript 库。

### 第 2 步：预留一个用于存放图表的 `<div>` 元素

在文档中，我们需要创建一个 `<div>` 元素来容纳我们将要构建的图表。该元素必须具有明确的高度和宽度，否则 Flot 将无法构建图表。我们可以在 CSS 样式表中指定元素的大小，也可以直接将其放置在元素本身上。采用后者方案，文档看起来可能是这样的。

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title></title>
</head>
<body>
  <div id="chart" style="width:600px;height:400px;"></div>
  <!--[if IE 8]><script src="js/excanvas.min.js"></script><![endif]-->
  <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/flot/0.7/jquery.flot.min.js"></script>
  </body>
</html>
```

请注意，我们为 `<div>` 赋予了一个明确的 id，以便稍后引用。

### 第 3 步：准备数据

在随后的示例中，我们将学习如何直接从世界银行的 Web 服务获取数据，但在本示例中，为了简单起见，我们假设数据已经下载并格式化为 JavaScript 格式。（为了简洁，此处仅显示摘录。本书的源代码包含完整的数据集。）

```javascript
var eas = [[1960,0.1547], [1961,0.1547], [1962,0.1574], // Data continues...
var ecs = [[1960,0.4421], [1961,0.4706], [1962,0.5145], // Data continues...
var lcn = [[1960,0.0811], [1961,0.0860], [1962,0.0990], // Data continues...
var mea = [[1968,0.0383], [1969,0.0426], [1970,0.0471], // Data continues...
var sas = [[1960,0.0478], [1961,0.0383], [1962,0.389], // Data continues...
var ssf = [[1960,0.0297], [1961,0.0308], [1962,0.0334], // Data continues...
```

这些数据包含了世界主要地区从 1960 年到 2011 年的历史 GDP（以当前美元计）。变量的名称是世界银行的地区代码。

**注意：在撰写本文时，世界银行关于北美洲的数据暂时不可用。**

### 第 4 步：绘制图表

在添加任何交互功能之前，让我们先看看图表本身。Flot 库提供了一个简单的函数调用来创建静态图表。我们调用 jQuery 扩展 `plot` 并传递两个参数。第一个参数指定应包含图表的 HTML 元素，第二个参数将数据作为数据集数组提供。在这种情况下，我们传递一个包含之前为每个地区定义的系列的数组。

```javascript
$(function () {
  $.plot($("#chart"), [ eas, ecs, lcn, mea, sas, ssf ]);
});
```

图 2-1 显示了生成的图表。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_66_0.png)

**图 2-1：** 仅使用默认选项，Flot 就能很好地显示静态折线图。

看起来我们在静态捕获和呈现数据方面做得不错，因此可以进入下一阶段。

### 第 5 步：添加控件

现在我们已经得到了一个满意的图表，可以添加用于与之交互的 HTML 控件了。在本示例中，我们的目标非常简单：用户应该能够选择哪些地区显示在图表上。我们将通过一组复选框（每个地区一个）来提供该选项。以下是包含复选框的标记。

```html
<label><input type="checkbox"> East Asia & Pacific</label>
<label><input type="checkbox"> Europe & Central Asia</label>
<label><input type="checkbox"> Latin America & Caribbean</label>
<label><input type="checkbox"> Middle East & North Africa</label>
<label><input type="checkbox"> South Asia</label>
<label><input type="checkbox"> Sub-Saharan Africa</label>
```

你可能会惊讶于我们将 `<input>` 控件放置在 `<label>` 元素内部。虽然看起来有点不寻常，但这几乎总是最好的方法。当我们这样做时，浏览器会将点击标签的操作解释为点击控件，而如果我们将标签与控件分开，则会强制用户必须点击微小的复选框本身才能产生效果。

在我们的网页上，我们希望将控件放在图表的右侧。我们可以通过创建一个包含的 `<div>` 并使图表和控件在其中浮动（左浮动）来实现。在尝试布局时，最简单的方法是直接在 HTML 标记中添加样式。在生产环境的实现中，你可能希望在外部样式表中定义样式。

```html
<div id="visualization">
    <div id="chart" style="width:500px;height:333px;float:left"></div>
    <div id="controls" style="float:left;">
        <label><input type="checkbox"> East Asia & Pacific</label>
        <label><input type="checkbox"> Europe & Central Asia</label>
        <label><input type="checkbox"> Latin America & Caribbean</label>
        <label><input type="checkbox"> Middle East & North Africa</label>
        <label><input type="checkbox"> South Asia</label>
        <label><input type="checkbox"> Sub-Saharan Africa</label>
    </div>
</div>
```

我们还应该添加标题和说明，并使所有 `<input>` 复选框默认为选中状态。现在让我们来看看图表，确保格式看起来没问题（图 2-2）。



 ## 图 2-2：标准 HTML 可以创建图表交互控件。

现在我们看到了图 2-2 中控件与图表的关系，可以确认它们对于数据和交互模型都是合理的。不过，我们的可视化还缺少一个关键信息：它没有标识哪条线对应哪个区域。对于静态可视化，我们可以简单地使用 *Flot* 库为图表添加图例，但这种方法在这里并不理想。你可以在图 2-3 中看到问题所在，因为图例看起来与交互控件混淆不清。

## 图 2-3：*Flot* 库的标准图例与图表样式不太匹配。

我们可以通过将图例和交互控件结合起来消除视觉上的混乱。如果添加用于标识图表线条的色块，复选框控件就可以充当图例。

我们可以使用 HTML `<span>` 标签和一些样式来添加这些色块。以下是其中一个带内联样式的复选框的标记。（完整的网页实现最好将大部分样式定义在外部样式表中，以获得更好的组织结构。）

```html
<label class="checkbox">
    <input type="checkbox" checked>
    <span style="background-color:rgb(237,194,64);height:0.9em;
            width:0.9em;margin-right:0.25em;display:inline-block;"/>
    East Asia & Pacific
</label>
```

除了背景颜色之外，`<span>` 还需要明确的大小，并且我们将 `display` 属性的值设为 `inline-block`，以强制浏览器显示该 span，即使它没有内容。如你所见，我们使用 `ems` 而不是像素来定义色块的大小。由于 `ems` 会自动随文字大小缩放，即使用户对页面进行缩放，色块也能与文字标签的大小保持一致。

在浏览器中快速检查一下，就能验证各个元素是否有效地组合在一起（图 2-4）。

## 图 2-4：交互控件也可以充当图例等图表元素。

看起来相当不错，所以现在我们继续实现交互功能本身。

### 第 6 步：定义交互的数据结构

既然整体布局看起来不错，我们可以回到 JavaScript。首先，我们需要扩展数据以跟踪交互状态。不再将数据存储为简单的数值数组，而是使用对象数组。每个对象将包含相应的数据值以及其他属性。

```javascript
var source = [
  { data: eas, show: true, color: "#FE4C4C4", name: "East Asia & Pacific" },
  { data: ecs, show: true, color: "#86ED47", name: "Europe & Central Asia" },
  { data: lcn, show: true, color: "#2D9999",
    name: "Latin America & Caribbean" },
  { data: mea, show: true, color: "#50000",
    name: "Middle East & North Africa" },
  { data: sas, show: true, color: "#679A00", name: "South Asia" },
  { data: ssf, show: true, color: "#006363", name: "Sub-Saharan Africa" }
];
```

每个对象包含一个区域的数据点，同时也为我们提供了定义额外属性的空间，包括系列的标签和其他状态信息。我们希望跟踪的一个属性是该系列是否应该在图表中显示（使用键 `show`）。我们还需要为每条线指定颜色；否则，Flot 库会根据同时可见的区域数量动态选择颜色，这样我们就无法将颜色与控制图例匹配起来。

### 第 7 步：根据交互状态确定图表数据

当我们调用 plot() 绘制图表时，需要传入一个包含数据系列和每个区域颜色的对象。`source` 数组包含我们需要的信息，但它也包含其他信息，这可能会使 Flot 出现意外行为。我们想向 plot 函数传入一个更简单的对象。例如，东亚和太平洋系列的定义方式如下：

```javascript
{
  data: eas,
  color: "#E41A1C"
}
```

我们还想确保只显示用户已选择区域的数据。这可能只是完整数据集的一个子集。这两项操作——转换数组元素（在本例中，转换为更简单的对象）和将数组过滤为子集——是可视化中非常常见的需求。幸运的是，jQuery 有两个实用函数使这两项操作变得简单：`$.map()` 和 `$.grep()`。

`.grep()` 和 `.map()` 都接受两个参数。第一个参数是数组，或者更准确地说，是"类数组"对象。那可以是 JavaScript 数组，也可以是其他外观和行为类似于数组的 JavaScript 对象。（这里存在技术性区别，但这不是我们需要担心的问题。）第二个参数是一个函数，该函数逐一处理数组中的元素。对于 `.grep()`，该函数返回 `true` 或 `false` 以相应地过滤元素。对于 `.map()`，该函数返回一个转换后的对象，用以替换数组中的原始元素。图 2-5 展示了这些函数如何将初始数据转换为最终的数据数组。

## 图 2-5：*jQuery 库提供了有助于转换和过滤数据的实用函数。*

逐一来看，以下是从响应中过滤掉不相关数据的方法。我们使用 `.grep()` 检查源数据中的 **show** 属性，使其返回一个仅包含 **show** 设置为 **true** 的对象的数组。

```javascript
$.grep(
    source,
    function (obj) { return obj.show; }
)
```

以下是将元素转换为仅保留相关属性的方法：

```javascript
$.map(
    source,
    function (obj) { return { data: obj.data, color: obj.color }; }
)
```

没有必要将这些作为单独的步骤。我们可以将它们组合成一个简洁的表达式，如下所示：

```javascript
$.map(
    $.grep(
        source,
        function (obj) { return obj.show; }
    ),
    function (obj) { return { data: obj.data, color: obj.color }; }
)
```

该表达式进而为 Flot 的 **plot()** 函数提供输入数据。

### 第 8 步：使用 JavaScript 添加控件

既然我们的新数据结构可以提供图表输入，让我们也用它来向页面添加复选框控件。jQuery 的 `.each()` 函数是遍历区域数组的便捷方式。它的参数包括一个对象数组和在数组中每个对象上执行的函数。该函数接受两个参数，即数组索引和数组对象。

```javascript
$.each(source, function(idx, region) {
    var input = $("<input>").attr("type","checkbox").attr("id","chk-"+idx);
    if (region.show) {
        $(input).prop("checked",true);
    }
    var span = $("<span>").css({
        "background-color": region.color,
        "display":           "inline-block",
        "height":            "0.9em",
        "width":             "0.9em",
        "margin-right":      "0.25em",
    });
    var label = $("<label>").append(input).append(span).append(region.name);
    $("#controls").append(label);
});
```

在迭代函数中，我们执行四项操作。首先，我们创建复选框 `<input>` 控件。如你所见，我们为每个控件赋予了一个唯一的 `id` 属性，它由 `chk-` 前缀和源数组索引组合而成。如果图表正在显示该区域，则控件的 `checked` 属性设置为 `true`。接下来我们创建色块的 `<span>`。我们使用 `css()` 函数设置所有样式，包括区域的颜色。我们在函数中创建的第三个元素是 `<label>`。我们将复选框 `<input>` 控件、色块 `<span>` 和区域名称追加到该元素。最后，我们将 `<label>` 添加到文档中。

请注意，我们不会直接将中间元素（例如 `<input>` 或 `<span>`）添加到文档中。相反，我们使用局部变量来构造这些元素。然后我们将局部变量组装成最终的完整 `<label>`，再将其添加到文档中。这种方法显著提高了网页的性能。每次 JavaScript 代码向文档添加元素时，Web 浏览器都必须重新计算页面的外观。对于复杂的页面，这可能需要花费时间。通过在将元素添加到文档之前进行组装，我们只强制浏览器对每个区域执行一次该计算。（你可以通过将所有区域组合到一个局部变量中，并且只将该单个局部变量添加到文档中，来进一步优化性能。）

如果我们将绘制图表的 JavaScript 与创建控件的 JavaScript 结合起来，我们只需要一个骨架式的 HTML 结构。

```html
<div id="visualization">
    <div id="chart" style="width:500px;height:333px;float:left"></div>
    <div id="controls" style="float:left;">
        <p>Select Regions to Include:</p>
```



```
</div>
</div>
```

我们的成果就是图 2-6 中的可视化效果——与图 2-4 所示的相同——但这次我们是使用 JavaScript 动态创建的。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_73_0.png)

**图 2-6：** 设置图表选项可确保数据与图例相匹配。

### 第 9 步：响应交互控件

当然，我们还没有添加任何交互功能，但马上就要实现了。我们的代码只需要监听控件上的点击事件，并相应地重新绘制图表。由于我们很方便地给每个复选框都赋予了一个以 `chk-` 开头的 `id` 属性，因此很容易监听正确的事件。

```javascript
$("input[id^='chk-']").click(function(ev) {
	// 处理点击事件
})
```

当代码检测到点击时，它应该确定哪个复选框被点击了，切换数据源的 `show` 属性，并重新绘制图表。我们可以通过跳过事件目标 `id` 属性的前四个字符 `chk-` 来找到具体的区域。

```javascript
idx = ev.target.id.substr(4);
source[idx].show = !source[idx].show
```

重新绘制图表需要调用 `plot()` 返回的图表对象中的几个方法。我们先重置数据，然后告诉库重新绘制图表。

```javascript
plotObj.setData(
  $.map(
    $.grep(source, function (obj) { return obj.show; }),
    function (obj) { return { data: obj.data, color: obj.color }; }
  )
);
plotObj.draw();
```

就这样，我们终于得到了一个完全交互式的区域国内生产总值可视化图表，如图 2-7 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_74_0.png)

**图 2-7：** *交互式图表让用户能够控制可视化呈现。*

我们创建的可视化效果比静态图表更能有效地吸引用户。他们仍然可以看到整体情况，但交互控件让他们能够专注于对他们来说特别重要或感兴趣的数据方面。

这种实现方式仍然存在一个潜在问题。两个数据集（欧洲以及东亚与太平洋地区）占据了图表的主导地位。当用户取消选择这些区域时，剩余的数据被局限在图表的极底部，导致图表的很大一部分区域被浪费。你可以通过在每次绘制时重新缩放图表来解决这个问题。为此，你需要在调用 `plotObj.draw()` 之前调用 `plotObj.setupGrid()`。另一方面，用户可能会觉得这种不断的重新缩放令人不安，因为它改变了整个图表，而不仅仅是他们选择的区域。在下一个示例中，我们将通过让用户完全控制两个坐标轴的刻度来解决这类问题。

## 图表缩放

到目前为止，我们通过允许用户选择显示哪些数据集，赋予了他们与可视化效果进行某些交互的能力。然而，在很多情况下，你会希望给他们更多的控制权，尤其是当你展示大量数据且细节难以分辨时。如果用户无法看到他们需要的细节，那么我们的可视化就失败了。幸运的是，我们可以通过给用户检查数据中微小细节的机会来避免这个问题。其中一种方法就是允许用户对图表进行缩放。

虽然最基础形式的 Flot 库不支持缩放，但至少有两个库扩展添加了此功能：*选择插件 (selection plug-in)* 和 *导航插件 (navigation plug-in)*。导航插件的作用有点像 Google 地图。它在绘图区域的一个角添加一个看起来像指南针的控件，并为用户提供用于平移或缩放显示屏的箭头和按钮。然而，这个界面对于图表来说并不是特别有效。用户无法精确控制图表平移或缩放的幅度，这使得他们难以预判操作的效果。

选择插件提供了更好的界面。用户只需用鼠标在想要缩放的图表区域内拖动即可。这种手势的效果更直观，且用户在操作时可以尽可能精确。不过，该插件有一个显著的缺点：它不支持触摸界面。

在本示例中，我们将逐步介绍使用选择插件支持缩放所需的步骤。当然，针对你自己的网站和可视化方案，最佳方法会因情况而异。

### 第 1 步：准备页面

因为我们使用的是相同的数据，大部分准备工作与上一个示例完全相同。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <!-- 内容放在这里 -->
    <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
    <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/flot/0.7/jquery.flot.min.js"></script>
    <script src="js/jquery.flot.selection.js"></script>
  </body
</html>
```

如你所见，我们确实必须将选择插件添加到页面中。它在常用的 CDN 上不可用，因此我们将其托管在自己的服务器上，如 1 所示。

### 第 2 步：绘制图表

在添加任何交互功能之前，让我们回到基础图表。这一次，我们将在图表内部添加图例，因为我们不会在图表旁边放置复选框。

```javascript
$( function () { 
	$.plot ("#chart", [ 
		{ data: eas, label: "East Asia & Pacific" }, 
		{ data: ecs, label: "Europe & Central Asia" }, 
		{ data: lcn, label: "Latin America & Caribbean" }, 
		{ data: mea, label: "Middle East & North Africa" }, 
		{ data: sas, label: "South Asia" }, 
		{ data: ssf, label: "Sub-Saharan Africa" } 
	], { legend: { position: "nw" } } ); 
} );
```

在这里，我们调用 jQuery 扩展 `plot`（来自 Flot 库）并传递三个参数。第一个参数指定应包含图表的 HTML 元素，第二个参数以数据系列数组的形式提供数据。这些系列包含我们之前定义的区域，以及用于标识每个系列的标签。最后一个参数指定绘图选项。在本示例中，我们将保持简单——我们包含的唯一选项是告诉 Flot 将图例放置在图表的左上角（西北角）。

图 2-8 显示了最终生成的图表。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_76_0.png)

**图 2-8：** *大多数交互式图表的起点是一个良好的静态图表。*

看来我们在静态捕捉和呈现数据方面做得不错，现在我们可以进入下一个阶段。

### 第 3 步：准备支持交互的数据

既然我们已经有了一个可运行的静态图表，我们可以规划如何支持交互。作为支持的一部分，为了方便起见，我们将把传递给 `plot()` 的所有参数存储在局部变量中。

```javascript
var $el = $("#chart"),
    data = [
        { data: eas, label: "East Asia & Pacific" },
        { data: ecs, label: "Europe & Central Asia" },
        { data: lcn, label: "Latin America & Caribbean" },
        { data: mea, label: "Middle East & North Africa" },
        { data: sas, label: "South Asia" },
        { data: ssf, label: "Sub-Saharan Africa" }
    ],
    options = {legend: {position: "nw"}};
var plotObj = $.plot($el, data, options);
```

在调用 `plot()` 之前，我们创建了变量 `$el` ①、`data` ② 和 `options` ③。我们还需要在 ④ 处保存 `plot()` 返回的对象。

### 第 4 步：准备接收交互事件

我们的代码还必须准备好处理交互事件。选择插件通过在包含图表的元素上触发自定义的 `plotselected` 事件来传递用户的操作信号。为了接收这些事件，我们需要一个接收两个参数的函数——标准的 JavaScript 事件对象和一个包含选择细节的自定义对象。我们稍后会讨论如何处理该事件，现在先专注于为此做好准备。

```javascript
$el.on("plotselected", function(ev, ranges) {
    // 处理选择事件
});
```

jQuery 的 `.on()` 函数将一个函数分配给任意事件。事件可以是标准的 JavaScript 事件（如 `click`），也可以是我们现在使用的自定义事件。感兴趣的事件是 `.on()` 的第一个参数。第二个参数是处理该事件的函数。如前所述，它也接收两个参数。

现在我们可以考虑当函数接收到事件时想要采取的操作。`ranges` 参数包含一个 `xaxis` 对象和一个 `yaxis` 对象，其中包含关于 `plotselected` 事件的信息。在这两个对象中，`from` 和 `to` 属性指定了用户选择的区域。为了缩放到该选择区域，我们可以简单地使用这些范围作为图表的坐标轴来重新绘制图表。

为重新绘制的图表指定坐标轴需要我们向 `plot()` 函数传递新选项，但我们希望保留已经定义的所有选项。jQuery 的 `.extend()` 函数为这项任务提供了完美的工具。该函数合并 JavaScript 对象，使得结果包含每个对象中的所有属性。如果对象可能包含其他对象，那么在执行合并时，我们必须告诉 jQuery 使用“深层 (deep)”模式。以下是 `plot()` 的完整调用，我们将其放在 `plotselected` 事件处理程序内部。

当我们使用`.extend()`时，第一个参数（`true`）请求深度模式，第二个参数指定起始对象，后续参数指定要合并的其他对象。我们从一个空对象（`{}`）开始，合并常规选项，然后进一步合并缩放图表的轴选项。

### 第5步：启用交互功能

由于我们已经在页面中包含了选择插件库，激活交互功能非常简单。我们只需在调用`plot()`时包含一个额外的`selection`选项。其`mode`属性表示图表将支持的选择方向。可能的值包括"x"（仅x轴）、"y"（仅y轴）或"xy"（两个轴）。以下是我们要使用的完整`options`变量。

```
var options = {
  legend: {position: "nw"},
  selection: {mode: "xy"}
};
```

有了这个补充，我们的图表现在是交互式的了。用户可以放大以查看他们想要的任何细节。然而，有一个小问题：我们的可视化没有提供缩小的方式。显然我们不能使用选择插件来缩小，因为这需要用户在当前图表区域之外进行选择。相反，我们可以在页面上添加一个按钮来重置缩放级别。

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title></title>
</head>
<body>
  <div id="chart" style="width:600px;height:400px;"></div>
  <button id="unzoom">Reset Zoom</button>
  <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
  <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/flot/0.7/jquery.flot.min.js"></script>
  <script src="js/jquery.flot.selection.js"></script>
</body>
</html>
```

你可以在标记中的❶处看到按钮；它就在包含图表的`<div>`之后。

现在我们只需要添加代码来响应用户点击按钮。幸运的是，代码非常简单。

```
$("#unzoom").click(function() {
	plotObj = $.plot($el, data, options);
});
```

这里我们只是用jQuery设置了一个点击处理程序，并使用原始选项重绘图表。我们不需要任何事件数据，所以我们的事件处理函数甚至不需要参数。

这给了我们一个完整的、交互式的可视化。用户可以放大到任何细节级别，并通过一键操作恢复原始缩放。你可以在图2-9中看到交互效果。

![图 2-9](img/ed03fa24c397ba7733b8b9b92bb2b106_79_0.png)

## 图2-9：交互式图表让用户专注于与其需求相关的数据。

图2-10显示了用户放大后的视图。

![图 2-10](img/ed03fa24c397ba7733b8b9b92bb2b106_80_0.png)

**图2-10：** *用户可以放大到特别感兴趣的区域。*

如果你尝试这个示例，你很快会发现用户无法选择包含图例的图表区域。这可能对你的可视化来说没问题，但如果不行，最简单的解决方案是创建你自己的图例并将其定位在图表画布之外，就像我们在本章第一个示例中所做的那样。

## 跟踪数据值

我们使可视化具有交互性的一个重要原因是让用户控制他们对数据的视图。我们可以展示数据的“全局”视图，但我们不想阻止用户深入细节。然而，这常常迫使用户做出二选一的选择：他们可以看到整体视图，或者他们可以看到详细视图，但不能同时看到两者。这个示例探讨了一种替代方法，使用户能够同时看到整体趋势和具体细节。为此，我们利用鼠标作为输入设备。当用户的鼠标悬停在图表的某个部分时，我们的代码会叠加与该部分相关的详细信息。

这种方法确实有一个显著的限制：它只在用户有鼠标时有效。如果你考虑使用这种技术，请注意触摸屏设备上的用户将无法利用交互方面；他们只能看到静态图表。

由于简单的GDP数据不适合本示例中的方法，我们将可视化来自世界银行的另一组略有不同的数据。这次我们将查看出口占GDP的百分比。让我们从考虑一个简单的折线图开始，如图2-11所示，该图包含每个世界区域的数据。

![图 2-11](img/ed03fa24c397ba7733b8b9b92bb2b106_81_0.png)

**图2-11：** 在单个图表上绘制多个数据集可能让用户感到困惑。

这张图表有几个不足之处。首先，许多系列的数值相似，迫使图表中的一些线条相互交叉来回。这种交叉使得用户难以密切跟踪单个系列以查看详细趋势。其次，用户很难在特定时间点比较所有区域的特定数值。大多数图表库（包括Flot）都有选项可以在鼠标悬停时显示数值，但这种方法一次只显示一个值。我们希望给我们的用户一个比较多个区域数值的机会。

在这个示例中，我们将使用两阶段方法来解决这两个问题。首先，我们将可视化从包含多个系列的单个图表更改为多个图表，每个图表包含一个系列。这将隔离每个区域的数据，使得更容易看到特定区域的趋势。然后我们将添加一个跨越所有图表的高级鼠标跟踪功能。此功能将允许用户一次在所有图表中查看单个值。

## 第1步：预留一个`<div>`元素来容纳图表

在我们的文档中，我们需要创建一个`<div>`元素来容纳我们将要构建的图表。此元素不会直接包含图表；相反，我们将在其中放置其他`<div>`，每个`<div>`将包含一个图表。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="charts"></div>
    <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
    <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/flot/0.7/jquery.flot.min.js"></script>
  </body>
</html>
```

"charts"`<div>`在❶处添加。我们还在此处包含了所需的JavaScript库，与前面的示例一样。

我们将使用JavaScript为图表本身创建`<div>`。这些元素必须具有显式的高度和宽度，否则Flot将无法构建图表。你可以在CSS样式表中指定元素的大小，也可以在创建`<div>`时定义它（如以下示例所示）。这将创建一个新的`<div>`，设置其宽度和高度，保存其引用，然后将其附加到我们文档中已有的包含`<div>`中。

```
$.each(exports, function(idx,region) {
    var div = $("<div>").css({
        width: "600px",
        height: "60px"
    });
    region.div = div;
    $("#charts").append(div);
});
```

要遍历区域数组，我们使用jQuery的`.each()`函数。该函数接受两个参数：一个对象数组（`exports`）和一个函数。它一次遍历数组中的一个对象，将单个对象（`region`）及其索引（`idx`）作为参数传递给函数。

### 第2步：准备数据

我们将在下一节中了解如何直接从世界银行的网络服务获取数据，但目前我们再次保持简单，并假设我们已经下载了数据并将其格式化为JavaScript格式。（再次说明，这里只显示摘录。本书的源代码包含完整数据集。）

```
var exports = [
    { label: "East Asia & Pacific",
      data: [[1960,13.2277],[1961,11.7964], // 数据继续...
    { label: "Europe & Central Asia",
```



data: [[1960,19.6961],[1961,19.4264], // Data continues...
{ label: "Latin America & Caribbean",
  data: [[1960,11.6802],[1961,11.3069], // Data continues...
{ label: "Middle East & North Africa",
  data: [[1968,31.1954],[1969,31.7533], // Data continues...
{ label: "North America",
  data: [[1960,5.9475],[1961,5.9275], // Data continues...
{ label: "South Asia",
  data: [[1960,5.7086],[1961,5.5807], // Data continues...
{ label: "Sub-Saharan Africa",
  data: [[1960,25.5083],[1961,25.3968], // Data continues...
];
```

`exports` 数组为每个区域包含一个对象，每个对象包含一个标签（label）和一个数据序列（data series）。

### 步骤 3：绘制图表

现在页面上每个图表的 `<div>` 已经就位，我们可以使用 Flot 的 `plot()` 函数来绘制图表。该函数接收三个参数：包含元素（即我们刚刚创建的元素）、数据和图表选项。首先，让我们查看没有任何装饰（如标签、网格或刻度线）的图表，以确保数据的呈现方式大致符合我们的要求。

```
$.each(exports, function(idx,region) {
    region.plot = $.plot(region.div, [region.data], {
        series: {lines: {fill: true, lineWidth: 1}, shadowSize: 0},
        xaxis:  {show: false, min:1960, max: 2011},
        yaxis:  {show: false, min: 0, max: 60},
        grid:   {show: false},
    });
});
```

上述代码使用了几个 `plot()` 选项来去除图表的所有冗余内容，并按我们想要的方式设置坐标轴。让我们依次讨论每个选项。

**series** 告诉 Flot 我们希望如何绘制数据序列。在我们的案例中，我们需要折线图（这是默认类型），但我们希望填充从折线到 x 轴的区域，因此我们将 `fill` 设置为 `true`。这个选项将创建面积图而非折线图。由于我们的图表高度很低，面积图能让数据保持可见。出于同样的原因，我们希望线本身尽可能小以相匹配，因此将 `lineWidth` 设置为 1（像素），并且可以通过将 `shadowSize` 设置为 0 来舍弃阴影。

**xaxis** 定义 x 轴的属性。我们不希望在这些图表上显示 x 轴，因此将 `show` 设置为 `false`。然而，我们需要显式设置轴的范围。如果不设置，Flot 将根据每个序列的范围自动创建。由于我们的数据在所有年份中没有一致的值（例如，中东和北非的数据集不包含 1968 年之前的数据），我们需要让 Flot 在所有图表上使用完全相同的 x 轴范围，因此我们指定了 1960 到 2011 的范围。

**yaxis** 的工作方式与 `xaxis` 选项非常相似。我们不想显示它，但需要指定一个明确的范围，以便所有图表保持一致。

**grid** 告诉 Flot 如何在图表中添加网格线和刻度线。目前我们不需要任何额外装饰，因此通过将 `show` 设置为 `false` 来完全关闭网格。

我们可以查看图 2-12 中的结果，以确保图表呈现出我们想要的样子。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_84_0.png)

**图 2-12：** *将单个数据集分离到多个图表中可以更轻松地查看每个数据集的细节。*

接下来我们将讨论图表的装饰。显然，我们缺少每个区域的标签，但添加标签需要一些技巧。你的第一反应可能是将图例与每个图表一起放在同一个 `<div>` 中。然而，如果我们能将所有图表（且仅包含图表）保留在各自的 `<div>` 中，Flot 的事件处理效果会好得多。这将需要对我们的标记语言进行一些结构调整。我们将创建一个包裹性的 `<div>`，然后在其中放置用于图表和图例的独立 `<div>`。我们可以使用 CSS 的 **float** 属性将它们并排排列。

```
<div id="charts-wrapper">
    <div id="charts" style="float:left;"></div>
    <div id="legends" style="float:left;"></div>
    <div style="clear:both;"></div>
</div>
```

当我们创建每个图例时，必须确保它的高度与图表完全相同。因为我们是对两者都进行了显式设置，所以这并不难实现。

```
$.each(exports, function(idx,region) {
    var legend = $("<p>").text(region.label).css({
      "height":      "17px",
      "margin-bottom": "0",
      "margin-left":  "10px",
      "padding-top":  "33px"
   });
   $("#legends").append(legend);
});
```

我们再次使用 `.each`，这次是将每个区域的图例附加到 `legends` 元素中。

现在我们想添加一个跨越所有图表的连续垂直网格。由于图表是堆叠的，只要我们能移除图表之间的任何边框或外边距，单个图表中的网格线就可以看起来像一条连续的线。实现这一点需要几个 `plot()` 选项，如下所示。

```
   $.plot(region.div, [region.data], {
      series: {lines: {fill: true, lineWidth: 1}, shadowSize: 0},
      xaxis:  {show: true, labelHeight: 0, min:1960, max: 2011,
              tickFormatter: function() {return "";}},
      yaxis:  {show: false, min: 0, max: 60},
      grid:   {show: true, margin: 0, borderWidth: 0, margin: 0,
              labelMargin: 0, axisMargin: 0, minBorderMargin: 0},
   });
```

我们通过将 `grid` 选项的 `show` 属性设置为 `true` 来启用网格。然后，我们将各种宽度和边距设置为 0，以移除所有边框和内边距。为了获得垂直线，我们还必须启用 x 轴，因此将其 `show` 属性也设置为 `true`。但我们不希望在单个图表上显示任何标签，因此指定 `labelHeight` 为 0。为了确保不出现任何标签，我们还定义了一个返回空字符串的 `tickFormatter()` 函数。

我们想要添加的最后一部分装饰是底部图表下方的 x 轴标签。为此，我们可以创建一个没有可见数据的虚拟图表，将其放置在底部图表下方，并启用其 x 轴上的标签。以下三个部分创建了一个虚拟数据数组，创建了一个用于持有虚拟图表的 `<div>`，并绘制该虚拟图表。

```
var dummyData = [];
for (var yr=1960; yr<2012; yr++) dummyData.push([yr,0]);

var dummyDiv = $("<div>").css({ width: "600px", height: "15px" });
$("#charts").append(dummyDiv);

var dummyPlot = $.plot(dummyDiv, [dummyData], {
   xaxis: {show: true, labelHeight: 12, min:1960, max: 2011},
   yaxis: {show: false, min: 100, max: 200},
   grid:  {show: true, margin: 0, borderWidth: 0, margin: 0,
           labelMargin: 0, axisMargin: 0, minBorderMargin: 0},
});
```

添加装饰后，我们在图 2-13 中的图表看起来非常棒。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_86_0.png)

**图 2-13：** *精心堆叠多个图表可以营造出统一图表的视觉效果。*

### 步骤 4：实现交互

对于我们的可视化效果，我们希望在鼠标悬停在任何图表上时进行追踪。Flot 库使这变得相对简单。`plot()` 函数的 `grid` 选项中包含 `hoverable` 属性，默认设置为 `false`。如果你将此属性设置为 `true`，当鼠标在图表区域移动时，Flot 将触发 `plothover` 事件。它会将这些事件发送到包含图表的 `<div>` 中。如果有代码在监听这些事件，该代码就可以做出响应。如果你使用此功能，Flot 还会突出显示离鼠标最近的数据点。这不是我们想要的行为，因此我们将通过将 `autoHighlight` 设置为 `false` 来禁用它。

```
$.plot(region.div, [region.data], {
    series: {lines: {fill: true, lineWidth: 1}, shadowSize: 0},
    xaxis: {show: true, labelHeight: 0, min: 1960, max: 2011,
            tickFormatter: function() {return "";}},
    yaxis: {show: false, min: 0, max: 60},
    grid: {show: true, margin: 0, borderWidth: 0, margin: 0,
           labelMargin: 0, axisMargin: 0, minBorderMargin: 0,
           hoverable: true, autoHighlight: false},
});
```

既然我们已经告诉 Flot 在所有图表上触发事件，你可能会认为我们必须为所有图表设置监听代码。不过，有一种更好的方法。我们构建标记语言的方式是让所有图表（且仅包含图表）都位于包含图表的 `<div>` 内部。在 JavaScript 中，如果没有代码在监听特定文档元素上的事件，这些事件

会自动“冒泡”到包含元素。因此，如果我们只需在 `charts <div>` 上设置一个事件监听器，就可以捕获所有单个图表上的 `plothover` 事件。我们还需要知道鼠标何时离开图表区域。我们可以使用标准的 `mouseout` 事件来捕获这些事件，如下所示：

```javascript
$("#charts").on("plothover", function() {
    // 鼠标正悬停在图表上
}).on("mouseout", function() {
    // 鼠标不再悬停在图表上
});
```

为了响应 `plothover` 事件，我们希望在所有图表上显示一条垂直线。我们可以使用一个带有边框的 `<div>` 元素来构建这条线。为了能够移动它，我们使用绝对定位。它还需要一个正的 `z-index` 值，以确保浏览器将其绘制在图表之上。标记最初是隐藏的，其 `display` 属性为 `none`。由于我们希望将标记定位在包含的 `<div>` 中，因此我们将包含 `<div>` 的 position 属性设置为 `relative`。

```html
<div id="charts-wrapper" style="position:relative;">
    <div id="marker" style="position:absolute;z-index:1;display:none;
        width:1px;border-left: 1px solid black;"></div>
    <div id="charts" style="float:left;"></div>
    <div id="legends" style="float:left;"></div>
    <div style="clear:both;"></div>
</div>
```

当 Plot 调用监听 `plothover` 事件的函数时，它会向该函数传递三个参数：JavaScript 事件对象、以 x 和 y 坐标表示的鼠标位置，以及如果鼠标附近有图表数据点，则提供关于该数据点的信息。在我们的示例中，我们只需要 x 坐标。我们可以将其四舍五入到最近的整数以获取年份。我们还需要知道鼠标相对于页面的位置。如果我们调用任何 plot 对象的 `pointOffset()`，Plot 会为我们计算该值。请注意，我们不能可靠地使用第三个参数，因为它仅在鼠标靠近实际数据点时才可用，因此我们可以忽略它。

```javascript
$("#charts").on("plothover", function(ev, pos) {
    var year = Math.round(pos.x);
    var left = dummyPlot.pointOffset(pos).left;
});
```

一旦计算出位置，只需将标记移动到该位置，确保其高度与包含的 `<div>` 一致，并将其显示出来即可。

```javascript
$("#charts").on('plothover', function(ev, pos) {
    var year = Math.round(pos.x);
    var left = dummyPlot.pointOffset(pos).left;
    var height = $("#charts").height();
    $("#marker").css({
        "top":    0,
        "left":   left,
        "width":  "1px",
        "height": height
    }).show();
});
```

在这段代码中，我们在 ① 处计算标记高度，在 ② 处设置其位置，并在 ③ 处设置高度。

在处理 **mouseout** 事件时，我们还需要稍微小心一点。如果用户移动鼠标，使其直接位于标记之上，这将为 charts `<div>` 触发一个 **mouseout** 事件。在这种特殊情况下，我们希望让标记保持显示。为了确定鼠标移动到了哪里，我们检查事件的 **relatedTarget** 属性。只有当相关目标不是标记本身时，我们才隐藏标记。

```javascript
$("#charts").on("mouseout", function(ev) {
    if (ev.relatedTarget.id !== "marker") {
        $("#marker").hide();
    }
});
```

我们的事件处理中仍然有一个漏洞。如果用户将鼠标直接移到标记上，然后将鼠标完全移出图表区域（而没有移出标记），我们将无法捕捉到鼠标不再悬停在图表上的事实。为了捕捉这个事件，我们可以监听标记本身的 **mouseout** 事件。不需要担心鼠标移出标记并回到图表区域的情况；现有的 **plothover** 事件将涵盖该场景。

```javascript
$("#marker").on("mouseout", function(ev) {
    $("#marker").hide();
});
```

交互的最后一部分是显示所有图表在鼠标水平位置上对应的数值。我们可以在创建每个图表时，创建 `<div>` 来保存这些数值。因为这些 `<div>` 可能会延伸到正式的图表区域之外，我们将它们放置在外部的 **charts-wrapper** `<div>` 中。

```javascript
$.each(exports, function(idx, region) {
    var value = $("<div>").css({
        "position":  "absolute",
        "top":       (div.position().top - 3) + "px",
        "display":   "none",
        "z-index":   1,
        "font-size": "11px",
        "color":     "black"
    });
    region.value = value;
    $("#charts-wrapper").append(value);
});
```

请注意，在创建这些 `<div>` 时，除了 left 位置外，我们设置了所有属性，因为 left 位置会随着鼠标而变化。我们还使用 display 属性 none 隐藏了这些元素。

有了在文档中等待我们的 `<div>`，我们的 plothover 事件处理程序会为每个元素设置文本，对其进行水平定位，并在页面上显示它们。为了设置文本值，我们可以使用 jQuery 的 `.grep()` 函数在数据中搜索匹配的年份。如果没有找到，则数值 `<div>` 的文本将被清空。

```javascript
$("#charts").on("plothover", function(ev, pos) {
    $.each(exports, function(idx, region) {
        matched = $.grep(region.data, function(pt) { return pt[0] === year; });
        if (matched.length > 0) {
            region.value.text(year + ": " + Math.round(matched[0][1]) + "%");
        } else {
            region.value.text("");
        }
        region.value.css("left", (left + 4) + "px").show();
    });
});
```

最后，我们需要在鼠标离开图表区域时隐藏这些 `<div>`。我们还应该像之前一样处理鼠标直接移到标记上的情况。

```javascript
$("#charts").on("plothover", function(ev, pos) {
    // 处理 plothover 事件
}).on("mouseout", function(ev) {
    if (ev.relatedTarget.id !== "marker") {
        $("#marker").hide();
        $.each(exports, function(idx, region) {
            region.value.hide();
        });
    }
});

$("#marker").on("mouseout", function(ev) {
    $("#marker").hide();
    $.each(exports, function(idx, region) {
        region.value.hide();
    });
});
```

我们现在可以在图 2-14 中欣赏编码的结果。我们的可视化效果阐明了每个地区出口的趋势，并允许用户通过与图表交互来比较地区并查看详细数值。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_90_0.png)

**图 2-14：** *最终的可视化结合了多个图表和鼠标跟踪，以更清晰地呈现数据。*

当用户将鼠标在图表上移动时，垂直条也会随之移动。与鼠标位置对应的数值也会出现在每个图表标记的右侧。这种交互使得比较任何地区的值变得简单且直观。

我们在本例中创建的图表类似于*小型多倍图 (small multiples)* 方法，用于让用户比较许多数值。在我们的示例中，图表占据了整个页面，但它也可以被设计为较大演示（如表格）中的一个元素。第 3 章给出了将图表集成到较大网页元素中的示例。

## 使用 AJAX 获取数据

本书中的大多数示例都强调数据可视化的最终产品：用户看到的图形、图表或图像。但有效的可视化通常需要在幕后做大量工作。毕竟，有效的数据可视化对数据的需求与对可视化本身的需求一样大。本示例重点介绍一种访问数据的常见方法——*Asynchronous JavaScript and XML*，更常被称为 *AJAX*。本例详细介绍了与世界银行的 AJAX 交互，但这里所示的通用方法和具体技术同样适用于 Web 上的许多其他数据源。

### 第 1 步：理解源数据

在处理远程数据时，第一个挑战通常是理解其格式和结构。幸运的是，我们的数据来自世界银行，其网站对其*应用程序编程接口 (API)* 进行了详细的记录。在本例中，我们不会在细节上花费太多时间，因为你可能会使用不同的数据源。但一个快速的概述是有帮助的。

首先值得注意的是，世界银行将世界分为几个地区。与所有优秀的 API 一样，世界银行 API 允许我们发起查询以获取这些地区的列表。

```
http://api.worldbank.org/regions/?format=json
```

我们的查询返回一个 JSON 数组形式的完整列表，其开头如下：

```json
[ 
  { 
    "page": "1",
    "pages": "1",
    "per_page": "50",
    "total": "22"
  },
  [ 
    { "id": "", "code": "ARB", "name": "Arab World" },
    { "id": "", "code": "CSS", "name": "Caribbean small states" },
    { "id": "", "code": "EAP", "name": "East Asia & Pacific (developing only)" },
    { "id": "1", "code": "EAS", "name": "East Asia & Pacific (all income levels)" },
    { "id": "", "code": "ECA", "name": "Europe & Central Asia (developing only)" },
    { "id": "2", "code": "ECS", "name": "Europe & Central Asia (all income levels)" },
    ...
  ]
]
```

数组中的第一个对象支持对大数据集进行分页，这对我们现在不重要。第二个元素是一个包含我们需要信息的数组：地区列表。总共有 22 个地区，但其中很多是重叠的。我们将从总地区数中进行选择，以便我们既能包含全球所有的...



### 步骤二：通过 AJAX 获取第一级数据

现在你已经了解了（到目前为止的）数据格式，让我们编写一些代码来检索数据。既然我们已经加载了 jQuery，就可以利用它的众多实用工具。让我们从最简单的层级开始，逐步实现完整功能。

正如你所料，`$.getJSON()` 函数将为我们完成大部分工作。使用该函数最简单的方式可能如下所示：

```
$.getJSON(
    "http://api.worldbank.org/regions/",
    {format: "json"},
    function(response) {
        // Do something with response
    }
);
```

请注意，我们在❶处向查询添加了 `format: "json"`，以告知世界银行我们想要的格式。如果没有这个参数，服务器将返回 XML，而这根本不是 `getJSON()` 所期望的。

不幸的是，这段代码在目前提供世界银行数据的网络服务器上无法工作。事实上，这个问题在当今非常普遍。与网络上的常见情况一样，安全顾虑是问题的根源。考虑一下我们正在建立的信息流，如图 2-15 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_92_0.png)

**图 2-15：** *我们的服务器 (your.web.site.com) 向用户发送一个网页（包括脚本），这些脚本在用户的浏览器中执行，并查询世界银行网站 (api.worldbank.com)。*

使用 AJAX 获取数据通常需要三个不同系统的协作。

脚本与世界银行的通信对用户来说是不可见的，因此他们没有机会批准或拒绝这种交换。就世界银行而言，很难想象用户会拒绝查询的任何理由，但如果我们脚本访问的是用户的社交网络资料，或者更严重地说，访问的是他们的网上银行网站呢？在这种情况下，用户的担忧是合理的。因为通信对用户不可见，并且因为网络浏览器无法猜测哪些通信可能是敏感的，所以浏览器干脆禁止所有此类通信。这在技术上称为 `同源策略`。该策略意味着我们服务器提供的网页无法直接访问世界银行的 JSON 接口。

一些网站通过在其响应中添加一个 HTTP 头来解决这个问题。该头告诉浏览器，任何网页访问此数据都是安全的：

```
Access-Control-Allow-Origin: *
```

不幸的是，在撰写本文时，世界银行尚未实现此头。这个选项相对较新，因此在许多网络服务器上都缺失了。因此，为了在同源策略的限制下工作，我们依赖 jQuery 的帮助和一点小技巧。这个技巧依赖于所有浏览器都认可的同源策略的唯一例外：第三方 JavaScript 文件。浏览器确实允许网页向第三方服务器请求 JavaScript 文件（毕竟，这就是 Google Analytics 等服务的工作方式）。我们只需要让世界银行返回的响应数据看起来像普通的 JavaScript 而不是 JSON。幸运的是，世界银行配合我们进行这种小小的“欺骗”。我们只需在请求中添加两个查询参数：

```
?format=json&prefix=GetData
```

值为 `jsonP` 的 `format` 参数告诉世界银行，我们希望响应格式化为 **带填充的 JSON**，这是一种 JSON 的变体，同时也是普通的 JavaScript。第二个参数 `prefix` 告诉世界银行将接收数据的函数的名称。（没有这个信息，世界银行构建的 JavaScript 将不知道如何与我们的代码通信。）这有点麻烦，但 jQuery 为我们处理了大部分细节。唯一的注意事项是，我们必须在传递给 `.getJSON()` 的 URL 中添加 `?something=?`，其中 `something` 是 Web 服务进行其 JSONP 响应所要求的任何值。世界银行期望的是 `prefix`，但更常见的值是 `callback`。

现在我们可以将一些代码组合起来，这些代码将适用于世界银行和许多其他网络服务器，尽管 `prefix` 参数是针对世界银行的。

```
$.getJSON(
  "http://api.worldbank.org/regions/?prefix=?",
  {format: "jsonp"},
  function(response) {
    // Do something with response
  }
);
```

我们直接在❶处的 URL 中添加了 `prefix`，并在❷处将格式更改为 `jsonP`。

JSONP 确实有一个主要的缺点：服务器无法指示错误。这意味着我们应该花额外的时间来测试和调试任何 JSONP 请求，并且我们应该对服务器的任何变化保持警惕，这些变化可能导致之前正常工作的代码失败。最终，世界银行将在其响应中更新 HTTP 头（也许在本书出版时已经实现），然后我们可以切换到更健壮的 JSON 格式。

> **注意：在撰写本文时，世界银行的 API 存在一个重大错误。服务器不保留回调函数的大小写（大写与小写）。本示例的完整源代码包含针对此错误的解决方法，但对于其他服务器，你可能不需要这个。不过以防万一，你可以在源代码的注释中找到该修复方法的完整文档。**

现在让我们回到代码本身。在前面的代码片段中，我们在对 `.getJSON()` 的调用中直接定义了一个回调函数。你会在许多实现中看到这种结构。这当然可行，但如果我们继续这样做，事情很快就会变得非常混乱。在我们甚至开始处理响应之前，我们已经添加了几层缩进。你可以猜到，一旦我们获得这个初始响应，我们将需要发出更多请求以获取其他数据。如果我们试图将代码构建成一个单一的模块化块，最终会得到如此多层的缩进，以至于没有空间容纳实际代码。更重要的是，结果将是一个巨大的、相互关联的代码块，难以理解，更不用说调试或增强了。

幸运的是，jQuery 为我们提供了实现更好方法的工具：`$.Deferred` 对象。`Deferred` 对象充当事件的中央调度器和调度程序。一旦创建了 `Deferred` 对象，代码的不同部分表明它们想知道事件何时完成，而代码的其他部分则发出事件状态的信号。`Deferred` 协调所有这些不同的活动，使我们能够将触发和管理事件的方式与处理其结果的方式分离开来。

让我们看看如何使用 `Deferred` 对象改进我们的 AJAX 请求。我们的主要目标是将事件的启动（AJAX 请求）与其结果（处理响应）分离开来。有了这种分离，我们就不需要一个作为请求本身回调参数的成功函数。相反，我们将依赖于 `.getJSON()` 调用返回一个 `Deferred` 对象这一事实。从技术上讲，该函数返回的是 `Deferred` 对象的一种受限形式，称为 `promise`（不过差异对我们来说现在并不重要）。我们希望将该 `promise`（即返回的对象）保存在一个变量中。

```
// Fire off the query and retain the deferred object tracking it
deferredRegionsRequest = $.getJSON(
    "http://api.worldbank.org/regions/?prefix=?",
    {format: "jsonp"}
);
```

这简单而直接。现在，在代码的另一部分，我们可以表明我们有兴趣知道 AJAX 请求何时完成。

```
deferredRegionsRequest.done(function(response) {
    // Do something with response
});
```

Deferred 对象的 `done()` 方法是关键。它指定了一个新函数，我们希望在事件（在本例中为 AJAX 请求）成功完成时执行该函数。Deferred 对象处理所有复杂的细节。特别是，如果事件在我们通过 `done()` 注册回调时已经完成，Deferred 对象会立即执行该回调。否则，它会等待直到请求完成。我们还可以表示有兴趣知道 AJAX 请求是否失败；为此，我们使用 `fail()` 方法而不是 `done()`。（即使 JSONP 没有提供让服务器报告错误的方式，请求本身仍然可能失败。）

```
deferredRegionsRequest.fail(function() {
    // Oops, our request for region information failed
});
```

我们显然已将缩进减少到更易于管理的水平，但我们也为代码创建了更好的结构。发出请求的函数与处理响应的代码是分开的。这更简洁，而且绝对更容易修改和调试。

### 步骤三：处理第一级数据

现在让我们来处理响应。分页信息不相关，因此我们可以直接跳到返回响应中的第二个元素。我们希望分两步处理该数组。

-   1. 过滤掉数组中与我们无关的元素。在本例中，我们只对 `id` 属性不为 `null` 的区域感兴趣。
-   2. 转换数组中的元素，使其只包含我们关心的属性。对于本示例，我们只需要 `code` 和 `name` 属性。

这听起来可能很熟悉。事实上，这正是我们在本章第一个示例中需要做的事情。正如我们在那里看到的，jQuery 的 `$.map()` 和 `$.grep()` 函数非常有帮助。

让我们一步一步来，首先过滤掉响应中的无关数据。



### 第 4 步：获取真实数据

到这一步为止，当然，我们唯一成功检索到的是区域列表。但这并不是我们想要可视化的数据。通常，通过基于 Web 的接口获取真实数据需要（至少）两个请求阶段。第一个请求仅为您提供后续请求所需的基本信息。在这种情况下，我们想要的真实数据是 GDP，因此我们需要遍历区域列表并检索每个区域的相关数据。

当然，我们不能盲目地发起第二组请求（在本例中是详细的区域数据）。首先，我们必须等待区域列表准备就绪。在第 2 步中，我们通过使用 `.getJSON()` 和 Deferred 对象将事件管理与处理分离，处理了类似的情况。我们在这里可以使用相同的技术；唯一的区别是我们必须创建自己的 Deferred 对象。

```javascript
var deferredRegionsAvailable = $.Deferred();
```

随后，当区域列表可用时，我们通过调用该对象的 `resolve()` 方法来标明该状态。

```javascript
deferredRegionsAvailable.resolve();
```

实际的处理工作由 `done()` 方法处理。

```javascript
deferredRegionsAvailable.done(function() {
    // 获取区域数据
});
```

当然，获取实际区域数据的代码需要区域列表。我们可以将该列表作为全局变量传递，但这会污染全局命名空间。（即便您已经为应用程序正确设置了命名空间，为什么要污染自己的命名空间呢？）这个问题很容易解决。我们传递给 `resolve()` 方法的任何参数都会直接传递给 `done()` 函数。

让我们看看整体概览，以便了解所有部分是如何组合在一起的。

```javascript
// 请求区域列表并将请求状态保存在 Deferred 对象中
var deferredRegionsRequest = $.getJSON(
    "http://api.worldbank.org/regions/?prefix=?",
    {format: "jsonp"}
);

// 创建第二个 Deferred 对象来跟踪列表处理何时完成
var deferredRegionsAvailable = $.Deferred();

// 当请求完成时，开始处理
deferredRegionsRequest.done(function(response) {
    // 当我们完成处理时，使用结果 resolve 第二个 Deferred
    deferredRegionsAvailable.resolve(
        $.map(
            $.grep(response[1], function(regionObj) {
                return (regionObj.id != "");
            }),
            function(regionObj) {
                return {
                    code: regionObj.code,
                    name: regionObj.name.replace(" (all income levels)", "")
                };
            }
        )
    );
});
```

```javascript
deferredRegionsAvailable.done(function(regions) {
    // 现在我们有了区域，去获取数据
});
```

首先，从 ❶ 开始，我们请求区域列表。然后，在 ❷ 处，我们创建第二个 Deferred 对象来跟踪我们对响应的处理。在从 ❸ 开始的代码块中，我们处理初始请求的响应。最重要的是，我们在 ❹ 处 resolve 第二个 Deferred 对象，以发出处理已完成的信号。最后，从 ❺ 开始，我们可以开始处理响应。

检索每个区域的实际 GDP 数据需要一个新的 AJAX 请求。正如您所料，我们将保存这些请求的 Deferred 对象，以便在响应可用时进行处理。jQuery 的 `.each()` 函数是一种遍历区域列表以启动这些请求的便捷方式。

```javascript
deferredRegionsAvailable.done(function(regions) {
    $.each(regions, function(idx, regionObj) {
        regionObj.deferredDataRequest = $.getJSON(
            "http://api.worldbank.org/countries/"
            + regionObj.code
            + "/indicators/NY.GDP.MKTP.CD"
            + "?prefix=?",
            { format: "jsonp", per_page: 9999 }
        );
    });
});
```

❶ 处每个请求 URL 中的 "NY.GDP.MKTP.CD" 部分是世界银行 GDP 数据的代码。

只要我们在遍历区域，就可以包含处理 GDP 数据的代码。到目前为止，我们创建一个 Deferred 对象来跟踪该处理何时完成应该不会让您感到惊讶。处理本身只需将返回的响应（跳过分页信息后）存储在区域对象中。

```javascript
deferredRegionsAvailable.done(function(regions) {
    $.each(regions, function(idx, regionObj) {
        regionObj.deferredDataRequest = $.getJSON(
            "http://api.worldbank.org/countries/"
            + regionObj.code
            + "/indicators/NY.GDP.MKTP.CD"
            + "?prefix=?",
            { format: "jsonp", per_page: 9999 }
        );
        regionObj.deferredDataAvailable = $.Deferred();
        regionObj.deferredDataRequest.done(function(response) {
            regionObj.rawData = response[1] || [];
            regionObj.deferredDataAvailable.resolve();
        });
    });
});
```

请注意，我们在 ① 处还添加了一个检查，以确保世界银行在响应中确实返回了数据。由于内部错误，它可能会返回一个 null 对象而不是数据数组。当这种情况发生时，我们将 `rawData` 设置为空数组而不是 null。

### 第 5 步：处理数据

现在我们已经请求了真实数据，差不多可以开始处理它了。还有一个最后的障碍需要克服，而且这是一个熟悉的问题。在数据可用之前，我们无法开始处理数据，这就需要定义另一个 Deferred 对象，并在数据完整时 resolve 该对象。（到目前为止，您可能已经意识到 Deferred 对象是多么方便了。）

然而，这里有一个小转折。我们现在有多个正在进行的请求，每个区域一个。我们如何知道所有这些请求何时全部完成？幸运的是，jQuery 通过 `.when()` 函数提供了一个便捷的解决方案。该函数接受一个 Deferred 对象列表，并且仅在所有对象都成功时才指示成功。我们只需要将该 Deferred 对象列表传递给 `.when()` 函数即可。

我们可以使用 `.map()` 函数组装一个 Deferred 对象数组，但 `.when()` 期待的是参数列表而非数组。在 JavaScript 标准的深处，有一种将数组转换为函数参数列表的技术。我们不直接调用函数，而是执行 `.when()` 函数的 `apply()` 方法。该方法接收上下文 (`this`) 和一个数组作为其参数。

这是创建数组的 `.map()` 函数。

```javascript
$.map(regions, function(regionObj) {
    return regionObj.deferredDataAvailable;
});
```

而这里是将它作为参数列表传递给 `when()` 的方式。

```javascript
$.when.apply(this, $.map(regions, function(regionObj) {
    return regionObj.deferredDataAvailable;
}));
```

`.when()` 函数返回它自己的 Deferred 对象，因此我们可以使用已经掌握的方法来处理其完成状态。现在，我们终于有了一个完整的方案来检索世界银行的数据。

既然数据已安全到手，我们现在可以将其强制转换为 Flot 接受的格式。我们从原始数据中提取日期和数值属性。我们还必须考虑数据中的缺失值。世界银行并没有每个区域每年的 GDP 数据。当某个特定年份的数据缺失时，它会为数值返回 null。我们之前使用的 `.grep()` 和 `.map()` 组合将再次派上用场。

```javascript
deferredAllDataAvailable.done(function(regions) {
    $.each(regions, function(idx, regionObj) {
        regionObj.flotData = $.map(
```

 ```
$.grep(regionObj.rawData, function(dataObj) {
    return (dataObj.value !== null);
}),
function(dataObj) {
    return [[
        parseInt(dataObj.date),
        parseFloat(dataObj.value)/1e12
    ]];
}
```

如你所见，我们在①处使用`.each()`函数遍历地区列表。对于每个地区，我们为Flot库创建一个数据对象。（在②处将该对象命名为**flotData**并没有什么创意分。）然后从③处开始过滤数据，以消除任何带有`null`值的数据点。创建Flot数据数组的函数从④处开始。它以世界银行的一个数据对象作为输入，并将数据返回为一个二维数据点。第一个值是日期，我们在⑤处将其提取为整数；第二个值是GDP数据，我们在⑥处将其提取为浮点数。除以`1e12`将GDP数据转换为万亿单位。

### 第6步：创建图表

既然我们到目前为止一直保持着清晰的事件处理代码与结果处理代码的分离，那么在实际创建图表时也应该继续采用这种方法。又一个Deferred对象实现了这种分离。

```
var deferredChartDataReady = $.Deferred();

deferredAllDataAvailable.done(function(regions) {
    $.each(regions, function(idx, regionObj) {
        regionObj.flotData = $.map(
            $.grep(regionObj.rawData, function(dataObj) {
                return (dataObj.value !== null);
            }),
            function(dataObj) {
                return [[
                    parseInt(dataObj.date),
                    parseFloat(dataObj.value)/1e12
                ]];
            }
        )
    })
    deferredChartDataReady.resolve(regions);
});
```

```
deferredChartDataReady.done(function(regions) {
    // Draw the chart
});
```

这里我们将前面的代码片段包裹在`Deferred`对象处理中。一旦所有数据处理完毕，我们在①处就解决该Deferred对象。

整个过程让人联想到青蛙在池塘中的睡莲叶之间跳跃。这些叶子是处理步骤，而Deferred对象则是它们之间的桥梁（图2-16）。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_101_0.png)

**图2-16：Deferred对象有助于将每段代码隔离到它自己的叶子上。**

这种方法的真正好处在于其关注点的分离。每个处理步骤保持彼此独立。如果任何步骤需要更改，无需查看其他步骤。实际上，每片睡莲叶都保持着自己的独立性，无需关心池塘的其他部分。

一旦到了最后一步，我们可以使用本章其他示例中的任何或全部技术来绘制图表。再次强调，`.map()`函数可以轻松地从地区数据中提取相关信息。以下是一个基本示例：

```
deferredChartDataReady.done(function(regions) {
    $.plot($("#chart"),
        $.map(regions,ylar,function(regionObj) {
            return {
                label: regionObj.name,
                data:  regionObj.flotData
            };
        })
        ,{ legend: { position: "nw"} }
    );
});
```

我们的基本图表现在直接从世界银行获取数据。我们不再需要手动处理其数据，而且每当世界银行更新数据时，我们的图表会自动更新（图2-17）。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_102_0.png)

> 图2-17：借助AJAX，我们可以在用户浏览器中绘制来自其他网站的实时数据。

在这个示例中，你已经了解了如何访问世界银行的应用程序编程接口。同样的方法也适用于许多其他在互联网上提供数据的组织。事实上，如今可用的数据源如此之多，以至于很难全部跟踪。

以下是两个有用的网站，它们作为互联网上公开和私有API的中央仓库：

- APIhub (http://www.apihub.com/)
- ProgrammableWeb (http://www.programmableweb.com/)

许多政府也提供可用数据和API的目录。例如，美国将其资源集中在其Data.gov网站（http://www.data.gov/）。

这个示例侧重于AJAX交互，因此生成的图表是一个简单的静态折线图。本章其他示例中描述的任何交互功能都可以添加进来，以增强可视化的交互性。

## 总结

正如本章示例所示，我们不必满足于网页上的静态图表。一点JavaScript就能让图表焕发活力，让用户与之交互。这些交互让用户有机会看到数据的"大局"视图，同时在同一页面上深入了解最有趣和最相关的具体方面。我们已经考虑了让用户选择图表中显示哪些数据系列、缩放特定图表区域，以及使用鼠标探索数据细节而不会忽视整体视图的技术。我们还研究了如何使用AJAX和异步编程直接从数据源获取交互式数据。

# 3

## 将图表整合到页面中

你可能会认为Web数据可视化应该在页面上非常突出，甚至构成整个网页。然而，这并非总是正确的方法。最好的可视化之所以有效，是因为它们帮助用户理解数据，而不是因为它们在页面上"看起来漂亮"。

有些数据可能简单到无需上下文即可呈现，但有价值的数据可能并非如此。如果我们的展示需要上下文，那么其可视化很可能与页面上的其他内容共存。当我们设计网页时，应该注意平衡任何单个组件与整个页面的关系。如果单个可视化并非整个故事，它就不应该占据页面上全部（甚至大部分）空间。然而，要最大限度地减少传统图表所需的空间可能具有挑战性。毕竟，还有坐标轴、标签、标题、图例等需要放置。

Edward Tufte在他开创性的著作*《The Visual Display of Quantitative Information》*（Graphics Press，1983年）中考虑了这个问题，并提出了一种他称为sparkline（迷你图）的创新解决方案。迷你图是剥离到最基本要素的图表，没有前述我们经常在图表中看到的那些元素。迷你图可以在极小的空间中呈现大量信息，甚至可以在句子中间直接包含一个图表。无需"见下图"或"点击查看大图"。Tufte最早的示例之一展示了一位医疗患者的血糖水平；图3-1显示了一个复制品。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_105_0.png)

**图3-1：** *Tufte的经典迷你图示例在狭小空间中展示了大量信息。*

在区区154×20像素中，我们已经展示了患者当前的血糖水平、两个多月以来的趋势、最高值和最低值，以及正常值范围。这种高信息密度使迷你图在空间宝贵时非常有效——内嵌在文本段落中、作为表格中的单元格，或作为信息仪表板的一部分。当然，迷你图也有缺点。它们无法像带有坐标轴和标签的完整尺寸图表那样提供同样精细的细节。它们也无法支持重要的交互性，因此我们无法给用户提供太多选择数据或放大查看细节的灵活性。但对于许多可视化来说，这些并不是主要问题。此外，正如我们将在本章示例中看到的，Web让我们有机会以印刷无法实现的方式增强迷你图。有几种JavaScript库和工具包可用于创建迷你图，但我们将专注于其中最受欢迎的一个：jQuery sparklines（http://omnipotent.net/jquery.sparkline/）。顾名思义，这个开源库是jQuery的扩展。本章的示例将详细介绍如何使用这些工具将密集型可视化整合到你的网页中。以下是你将学习的内容：

- 如何创建经典的迷你图以直接整合到文本中
- 如何组合多个迷你图以展示对比
- 如何用额外细节注释迷你图
- 如何创建复合图表
- 如何响应页面上的点击事件
- 如何实时更新图表



## 创建经典迷你图

正如后续示例将要展示的，sparklines 库既灵活又强大，我们可以在多种不同场景中使用它。不过作为开始，我们将使用该库来创建爱德华·塔夫特（Edward Tufte）最初定义的那种迷你图。整个过程非常直接，只需四个简单步骤。

### 步骤 1：引入所需的 JavaScript 库

由于我们要使用 jQuery sparklines 库来创建图表，因此需要在网页中引入该库以及 jQuery。jQuery 和 sparklines 都可以在公共 CDN 上找到。在本示例（以及本章的其他示例）中，我们将使用 CloudFlare CDN。关于使用 CDN 的优缺点，请参阅第 49 页。

以下是我们开始时的基础框架：

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title></title>
</head>
<body>
  <!-- Content goes here -->
  <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
  <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/jquery-sparklines/2.0.0/jquery.sparkline.min.js"></script>
</body>
</html>
```

如你所见，我们在文档末尾引入 JavaScript 库。这种方式让浏览器在加载所有 HTML 标记并开始页面布局的同时，等待服务器提供 JavaScript 库。

除了 jQuery 库之外，sparklines 还依赖 HTML 的 canvas 特性。由于 Internet Explorer 直到版本 9 才支持 canvas，因此我们需要使用一些特殊标记来确保 IE 8 及更早版本会加载额外的库（excanvas.min.js），就像我们在第 2 章中做的那样。

### 步骤 2：创建迷你图的 HTML 标记

由于我们要将迷你图与其他元素紧密集成，因此使用 `<span>` 标签来承载可视化的 HTML 标记，而不是使用 `<div>`。除了图表本身，我们还以标准 HTML 形式包含最终值和标签。以下是血糖迷你图的 HTML：

```html
<p>
  <span class="sparkline">
170,134,115,128,168,166,128,56,39,97,114,114,130,151,
184,148,145,145,134,145,145,143,148,224,181,112,111,129,
151,131,131,131,114,112,112,124,187,202,200,203,237,
223,221,197,184,185,203,290,330,330,226,113,148,169,148,
78,96,96,96,77,59,72,22,70,110,128
</span>
128 Glucose
</p>
```

与其他可视化相比，我们的迷你图有两个不寻常的特点：

- 我们将数据直接放在 HTML 中，而不是放在创建图表的 JavaScript 中。
- 用于图表的 `<span>` 没有唯一的 `id` 属性。

这两个选择都是可选的；我们可以像其他可视化那样，通过将数据传递给 JavaScript 函数并用唯一 `id` 标识其容器来构建图表。然而对于迷你图，我们这里使用的方法通常更有意义。通过将图表数据直接包含在 HTML 中，我们可以轻松查看数据与页面上其他内容的关系խ的关系。例如，很明显我们图表的最终值（128）与标签使用的值相同。如果我们犯了错误，为标签使用了不同的值，错误会更容易被发现和纠正。对所有迷你图使用通用的 `class` 而不是唯一的 `id`，简化了我们使用该库在单个页面上创建多个图表的方式。使用唯一的 `id`，我们必须为每个图表调用库函数。而使用通用的 `class`，我们只需调用一次库函数即可创建多个图表。当网页包含大量迷你图时，这尤其有帮助。

### 步骤 3：绘制迷你图

既然我们已经引入了必要的库并设置好了 HTML，绘制图表就变得异常简单。事实上，一行 JavaScript 就足够了。我们只需使用 jQuery 选择包含元素——`$(".sparkline")`——然后调用 sparklines 插件。

```javascript
$(function() {
    $(".sparkline").sparkline();
})
```

如图 3-2 所示，sparklines 库会根据我们的数据创建一个标准的迷你图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_107_0.png)

**图 3-2：** *默认的迷你图选项与经典示例略有不同。*

该库的默认选项在颜色、图表类型和密度方面与塔夫特的经典迷你图不同。我们接下来将调整这些选项。

### 步骤 4：调整图表样式

为了让我们的迷你图完全符合塔夫特的定义，我们可以为一些默认选项指定新值。要将这些选项传递给 sparklines，我们构建一个 JavaScript 对象，并将其作为第二个参数包含在 `sparkline` 函数调用中。该函数的第一个参数是数据本身，这里我们用 `"html"` 指定，因为我们的数据包含在 HTML 标记中。

```javascript
$(".sparkline").sparkline("html",{
  lineColor: "dimgray",
  fillColor: false,
  defaultPixelsPerValue: 1,
  spotColor: "red",
  minSpotColor: "red",
  maxSpotColor: "red",
  normalRangeMin: 82,
  normalRangeMax: 180,
});
```

为了完整呈现塔夫特的原始设计，我们还可以对 HTML 内容进行样式设置。让最终值与关键数据点颜色相同，可以明确这种联系；让图表标签加粗，则强调了它作为标题的地位。

```html
<p>
  <span class="sparkline">
    170,134,115,128,168,166,122,81,56,39,97,114,114,130,151,
    184,148,145,134,145,145,145,143,148,224,181,112,111,129,
    151,131,131,131,114,112,112,112,124,187,202,200,203,237,
    263,221,197,184,185,203,290,330,330,226,113,148,169,148,
    78,96,96,96,77,59,22,22,70,110,128
  </span>
  <span style="color:red"> 128 </span>
  <strong> Glucose </strong>
</p>
```

让我们逐一回顾刚才所做的更改：

- 塔夫特的经典迷你图除关键点（最小值、最大值和最终值）外均为黑白配色。他的配色方案为这些点增添了额外的强调效果。要改变库的默认值（蓝色），我们可以设置 `lineColor`。对于屏幕显示，我们可以选择深灰色而非纯黑色。这就是我们在 ① 处使用的设置。
- 塔夫特不填充线条下方的区域，以便用阴影表示正常范围。要消除库的浅蓝色阴影，我们将 `fillColor` 设置为 false ②。
- 默认情况下，库使用 3 像素作为每个数据点的宽度。为了最大化信息密度，塔夫特可能会建议使用单像素。在 ③ 处设置 `defaultPixelsPerValue` 选项即可实现此更改。
- 塔夫特对关键数据点使用红色。要改变库的默认值（橙色），我们在 ④ 处设置 `spotColor`、`minSpotColor` 和 `maxSpotColor`。
- 最后，塔夫特的迷你图可以包含阴影来标记值的正常范围。例如，要显示 82–180 mg/dL 的范围，我们在 ⑤ 处设置 `normalRangeMin` 和 `normalRangeMax` 选项。

经过这些更改，我们的网页上就有了经典的塔夫特迷你图。我们甚至可以将它嵌入到文本段落中，就像这样 ![sparkline] 128 Glucose，让可视化增强文本内容的表现力。

## 绘制多个变量

根据设计，迷你图在页面上占用的空间极少，这使它们成为应对另一项可视化挑战的理想选择：同时显示多个变量。当然，常规折线图和条形图可以同时绘制多个数据集；然而，如果数据集的数量超过四到五个，这些多系列图表就会迅速变得难以驾驭。一些可视化项目显示数十种不同的变量，远远超出了多系列图表所能容纳的范围。*小多图（small-multiples）*方法彻底颠覆了标准图表的做法。与其显示一个包含多个数据集的图表，我们可以显示多个图表，每个图表只有一个数据集。在页面上放置大量图表意味着每个单独的图表不能占用太多空间。这正是迷你图所解决的问题。

我们不会做得太过极端，以便让代码示例易于管理，但很容易将这种方法扩展到更多变量。在我们的例子中，我们将构建一个用于分析股市表现的可视化。分析中的公司将包括 2012 年美国最大的 10 家公司（*http://money.cnn.com/magazines/fortune/fortune500/2012/full_list/*），即财富 500 强前 10 名；巴克莱 2012 年最佳科技股票（*http://www.marketwatch.com/story/barclays-best-tech-stocks-for-2012-2011-12-20/*），于 2011 年 12 月确定；以及百时美施贵宝公司，该公司被 *CR Magazine* 评为美国企业责任第一名（*http://www.thecro.com/files/100Best2012_List_3.8.pdf/*）。这些选择完全是任意的，但该示例旨在包含三个不同的案例，我们将在可视化中以不同方式对它们进行样式设置。我们将一个视为通用案例（财富 500 强前 10 名），一个视为特殊类别（巴克莱榜单），一个视为独特变量（百时美施贵宝）。与本章的第一个示例一样，我们需要在网页中引入 sparklines 和 jQuery 库。

### 步骤 1：准备 HTML 标记

sparklines 库可以轻松地将数据直接嵌入 HTML 标记中。对于此示例，HTML 表格是数据最适合的结构。以下是这种表格的开头。（为简洁起见，以下……

摘录部分未包含完整的 HTML，完整的示例可在本书的源代码中找到：http://jsDataV.is/source/)

```html
<table>
    <thead>
        <tr>
            <th>Symbol</th>
            <th>Company</th>
            <th>2012 Performance</th>
            <th>Gain</th>
        </tr>
    </thead>
    <tbody house>
        <tr class="barclays">
            <td>AAPL</td>
            <td>Apple Inc.</td>
            <td class="sparkline">
                418.68,416.11,416.6,443.34,455.63,489.08,497.7,517.81,...
            </td>
            <td>27%</td>
        </tr>
        <tr class="barclays">
            <td>ALTR</td>
            <td>Altera Corporation</td>
            <td class="sparkline">
                37.1,36.92,39.93,39.81,40.43,39.76,39.73,38.55,36.89,...
            </td>
            <td>-7%</td>
        </tr>
        // Markup continues...
    </tbody>
</table>
```

该表格具有三个与我们的可视化相关的重要特征。

- 每只股票是一个单一的表格行 (`<tr>`)。
- 来自巴克莱（Barclay's）技术列表的股票在其 `<tr>` 元素中添加了 class 属性 "barclays"。
- 顶部的企业责任股票（目前）没有任何特殊的属性或特征。

### 第 2 步：绘制图表

就像本章的第一个示例一样，使用默认选项创建迷你图（sparklines）极其简单：仅需一行 JavaScript 代码。我们使用 jQuery 选择所有包含迷你图数据的元素，并调用 `sparkline()` 函数来生成图表。

```javascript
$(function() {
    $(".sparkline").sparkline();
});
```

请注意，尽管每个图表都有独特的数据，但我们只需要调用一次 `sparkline()`。这就是将数据直接放置在 HTML 内部的一大优势。

结果图表如图 3-3 所示，它们都具有相同的样式，但我们将在接下来的几个步骤中修正这一点。

| Symbol | Company | 2012 Performance | Gain |
| :--- | :--- | :--- | :--- |
| AAPL | Apple Inc. | ~ | 27% |
| ALTR | Altera Corporation | ~ | (7%) |
| BMY | Bristol Meyers Squibb Co. | ~ | (2%) |
| BRKA | Berkshire Hathaway Inc. | ~ | 17% |
| COP | ConocoPhillips | ~ | 10% |
| CTXS | Citrix Systems, Inc. | ~ | 6% |
| CVX | Chevron Corporation | ~ | 3% |
| F | Ford Motor Company | ~ | 13% |
| FNMA | Federal National Mortgage Association | ~ | 30% |
| GE | General Electric Company | ~ | 16% |
| GLW | Corning Incorporated | ~ | (4%) |

图 3-3：*迷你图是一种非常适合包含在表格等页面元素中的可视化方式。*

## 第 3 步：为图表建立默认样式

如果我们不喜欢迷你图库的默认样式，可以通过选项对象轻松地对其进行更改，如下所示。

```javascript
$(".sparkline").sparkline("html", {
    lineColor: "#006363",
    fillColor: "#2D9999",
    spotColor: false,
    minSpotColor: false,
    maxSpotColor: false
});
```

该对象是 `sparkline()` 函数的第二个参数，在这里它更改了图表的颜色，并禁用了最小值、最大值和最终值的突出显示。第一个参数字符串 "html" 告知库数据已经存在于我们的 HTML 中。

图 3-4 显示了单行的结果。我们将使用此样式作为所有图表的默认样式。

| Symbol | Company | 2012 Performance | Gain |
| :--- | :--- | :--- | :--- |
| AAPL | Apple Inc. | [Sparkline Image] | 27% |

**图 3-4：** 迷你图选项允许我们调整图表样式。

### 第 4 步：为特殊类修改默认样式

在设定好默认样式后，我们可以将注意力转向巴克莱技术列表股票的特殊图表类。在我们的示例中，让我们在不更改其他默认样式的情况下更改图表的颜色。最后一点很重要。我们可以直接复制并粘贴选项，但那样会为未来的维护埋下隐患。你可以在下面的示例代码中看到原因。

```javascript
$("tr:not(.barclays) .sparkline").sparkline("html",{
    lineColor: "#006363",
    fillColor: "#2D9999",
    spotColor: false,
    minSpotColor: false,
    maxSpotColor: false
});

$("tr.barclays .sparkline").sparkline("html",{
    lineColor: "#A50000",
    fillColor: "#FE4C4C",
    spotColor: false,
    minSpotColor: false,
    maxSpotColor: false
});
```

请注意，第二次调用 `sparkline()` 时，重复了第一次调用中未更改的选项，特别是关于 spot 颜色的设置。如果将来我们决定为所有图表重新开启 spot 颜色，这将使代码难以维护，因为我们需要在两个地方修改代码。有一种更好的方法。

为了避免重复，我们首先定义一个保存默认选项的变量。

```javascript
var sparkline_default = {
    lineColor: "#006363",
    fillColor: "#2D9999",
    spotColor: false,
    minSpotColor: false,
    maxSpotColor: false
};
```

接下来，我们为巴克莱样式创建一个新变量。为了创建这个新变量，我们可以使用 `jQuery.extend()` 函数来避免重复。

```javascript
var sparkline_barclays = $.extend( {}, sparkline_default, {
    lineColor: "#A50000",
    fillColor: "#FE4C4C"
});
```

在这段代码中，我们向 `.extend()` 传递了三个参数。第一个参数是目标对象（target）。它是函数将要修改的对象，我们从一个空对象 (`{}`) 开始。接下来的参数是 `.extend()` 将合并到目标对象中的对象。合并过程会向目标对象添加新属性，并使用新值更新目标对象中的现有属性。由于我们传递了两个额外参数，因此执行了两次合并。

你可以将 `.extend()` 的调用视为一个两阶段过程：

1. 由于目标对象最初为空，第一次合并将把 `sparkline_default` 的所有属性添加到目标对象中。
2. 现在目标对象拥有与 `sparkline_default` 相同的属性，第二次合并将通过更新最后一个参数中的两个属性 `lineColor` 和 `fillColor` 来对其进行修改。

最终得到的对象将包含我们为巴克莱技术股票图表所需的选项。以下是使用这些对象创建图表的完整代码清单。

```javascript
var sparkline_default = {
    lineColor: "#006363",
    fillColor: "#2D9999",
    spotColor: false,
    minSpotColor: false,
    maxSpotColor: false
};
var sparkline_barclays = $.extend( {}, sparkline_default, {
    lineColor: "#A50000",
    fillColor: "#FE4C4C"
});
$("tr:not(.barclays) .sparkline").sparkline("html", sparkline_default);
$("tr.barclays .sparkline").sparkline("html", sparkline_barclays);
```

请注意，在 ❶ 处，我们通过选择不具有 “barclays” 类的表格行 (`<tr>`) 来创建非技术类迷你图。在 ❷ 处，我们创建技术类迷你图。因为我们是在默认选项的基础上定义技术类选项的，所以我们可以轻松地维护默认样式和特殊类的样式。图 3-5 中的图表颜色清晰地地区分了表格中的股票类型。

| Symbol | Company | 2012 Performance | Gain |
|--------|---------|------------------|------|
| TSLA | Tesla Motors Inc | (sparkline chart) | 26% |
| WMT | Wal-Mart Stores, Inc. | (sparkline chart) | 18% |

图 3-5：*不同的视觉样式可以区分不同类型的数据。*

### 第 5 步：为特定图表创建唯一样式

在本示例的最后一步中，让我们考虑 CR 杂志列表中顶部的单只股票。假设我们想为其图表添加独特的样式，且我们仅在生成 HTML 时才知道这些样式，而不是在编写 JavaScript 时知道。如果我们无法修改任何 JavaScript，该如何调整图表样式？

迷你图允许你直接在包含图表的 HTML 元素中添加特殊属性。例如，要设置线条颜色，你需要指定 `sparkLineColor` 属性。问题是，如果我们直接在 HTML 中输入此属性，结果将不是有效的 HTML，因为 HTML 规范不识别 `sparkLineColor` 属性。为了符合 HTML 标准，自定义属性的名称必须以 `data-` 前缀开头。

```html
<tr>
    <td>BMY</td>
    <td>Bristol Meyers Squibb Co.</td>
    <td class="sparkline" data-LineColor="#679A00"
        data-FillColor="#B6ED47">32.86,32.46,31.36,...</td>
    <td>(2%)</td>
</tr>
```

为了使用符合 HTML 规范的名称来引用迷你图的自定义属性，我们只需要告诉迷你图库如何找到这些名称。对于我们的 HTML，我们在 Ⓘ 处使用标准的 `data-` 前缀而不是 `spark`。

现在，我们需要在调用 `sparkline()` 时添加几个选项。首先，我们将 `enableTagOptions` 设置为 `true`，以告知库我们在 HTML 中直接包含选项。然后，我们将 `tagOptionsPrefix` 设置为 `"data-"`，以指定这些属性所使用的前缀。

> **注意：** 截至本文撰写时，jQuery sparklines 文档中关于 `tagOptionsPrefix` 的描述是不正确的。文档中将该选项列为 `tagOptionPrefix`（option 是单数而非复数）。然而，库的代码要求使用复数形式。



如果我们正确使用这些选项，我们的其中一个图表将具有图 3-6 中所示的独特颜色。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_115_0.png)

*图 3-6：sparklines 库支持为单个图表提供独特的样式选项。*

为了向 `sparkline()` 传递适当的选项，我们可以利用在步骤 5 中所做的工作。既然我们为默认选项创建了一个特殊的对象，那么这就是我们唯一需要更改的对象。

```javascript
var sparkline_default = {
    lineColor: "#006363",
    fillColor: "#2D9999",
    spotColor: false,
    minSpotColor: false,
    maxSpotColor: false,
    enableTagOptions: true,
    tagOptionsPrefix: "data-"
};
```

我们只需要在一个地方进行更改，所有对 `sparkline()` 的调用都会使用新选项。以下是本示例最终完整的 JavaScript 代码。

```javascript
$(function() {
    var sparkline_default = {
        lineColor: "#006363",
        fillColor: "#2D9999",
        spotColor: false,
        minSpotColor: false,
        maxSpotColor: false,
        enableTagOptions: true,
        tagOptionsPrefix: "data-"
    };
    var sparkline_barclays = $.extend( {}, sparkline_default, {
        lineColor: "#A50000",
        fillColor: "#FE4C4C"
    });
    $("tr:not(.barclays) .sparkline").sparkline("html",sparkline_default);
    $("tr.barclays .sparkline").sparkline("html",sparkline_barclays);
}
```

图 3-7 显示了最终结果。我们拥有一个集成文本和图表的表格，并且我们可以为默认情况、特定类以及唯一值高效且地地道道地设置图表样式。

| 股票代码 | 公司 | 2012年表现 | 涨跌幅 |
| --- | --- | --- | --- |
| AAPL | Apple Inc. | ![sparkline](sparkline_aapl) | 27% |
| ALTR | Altera Corporation | ![sparkline](sparkline_altr) | (7%) |
| BMY | Bristol Meyers Squibb Co. | ![sparkline](sparkline_bmy) | (2%) |
| BRKA | Berkshire Hathaway Inc. | ![sparkline](sparkline_brka) | 17% |
| COP | ConocoPhillips | ![sparkline](sparkline_cop) | 10% |
| CTXS | Citrix Systems, Inc. | ![sparkline](sparkline_ctxs) | 6% |
| CVX | Chevron Corporation | ![sparkline](sparkline_cvx) | 3% |
| F | Ford Motor Company | ![sparkline](sparkline_f) | 13% |
| FNMA | Federal National Mortgage Association | ![sparkline](sparkline_fnma) | 30% |
| GE | General Electric Company | ![sparkline](sparkline_ge) | 16% |
| GLW | Corning Incorporated | ![sparkline](sparkline_glw) | (4%) |

![](img/ed03fa24c397ba7733b8b9b92bb2b106_116_0.png)

第 65 页的“追踪数据值”使用了功能齐全的图表包来实现类似的结果。如果你不需要 sparklines 的空间效率，可以考虑将该方法作为替代方案。

## 为 Sparklines 添加注解

由于 sparklines 旨在最大限度地提高信息密度，因此它们省略了许多传统的图表组件，如坐标轴和标签。这种方法确实专注于数据本身，但有时会让用户缺乏足够的上下文来理解数据。印刷版本通常依靠传统文本来提供这种上下文，但在 Web 端我们有更大的灵活性。我们可以通过 sparkline 单独呈现数据，并给用户机会通过交互来探索数据的上下文。工具提示（Tool tips）可以在用户将鼠标指针悬停在网页部分区域时显示附加信息，只要用户是从桌面计算机访问页面的，它就是为 sparkline 添加注解的有效方式。（智能手机和平板电脑等触摸设备通常不支持悬停概念。）在本示例中，我们将演示一个包含工具提示的可视化方案；本章中的其他示例将考虑对触摸设备更有效的替代方案。让我们看看如何通过增强前一个示例中的图表来使用自定义形式的工具提示。就像本章的第一个示例一样，我们需要在网页中包含 sparklines 和 jQuery 库。

### 步骤 1：准备数据

在之前的示例中，我们将数据直接嵌入在 HTML 标记中。这很方便，因为它让我们将数据与代码分离。然而，在本示例中，JavaScript 代码需要更详细地了解数据，以便能够呈现正确的工具提示信息。这一次我们将使用 JavaScript 数组来存储数据，以便将所有相关信息集中在一起。对于本示例，我们可以关注单一股票。尽管我们仅绘制调整后收盘价的图表，但数组将跟踪我们可以包含在工具提示中的其他数据。以下是其中一只股票的数据摘录。

```javascript
var stock = [
 { date: "2012-01-03", open: 409.40, high: 422.75, low: 409.00, close: 422.40,
   volume: 10283900, adj_close: 416.26 },
 { date: "2012-01-09", open: 425.50, high: 427.75, low: 418.66, close: 419.81,
   volume:  9327900, adj_close: 413.70 },
 { date: "2012-01-17", open: 424.20, high: 431.37, low: 419.75, close: 420.30,
   volume: 10673200, adj_close: 414.19 },
 // Data set continues...
```

### 步骤 2：准备 HTML 标记

我们的可视化将包含三个不同的区域，每个区域都在一个 `<div>` 元素中。

```html
<div id="stock">
    <div style="float:left">
        <div class="chart"></div>
        <div class="info"></div>
    </div>
    <div style="float:left">
        <div class="details"></div>
    </div>
</div>
```

在 ① 处创建的主 `<div>` 将承载图表。在图表下方，我们将在其自己的 `<div>` ② 中添加主要的工具提示信息，并在右侧 ③ 包含补充详细信息。为了清晰起见，本示例使用了内联样式；生产环境网站可能更倾向于使用 CSS 样式表。

### 步骤 3：添加图表

使用 sparklines 库将图表添加到标记中非常简单。我们可以使用 jQuery 的 `.map()` 函数从 *stock* 数组中提取调整后的收盘值。`minSpotColor` 和 `maxSpotColor` 选项告诉库如何突出显示年度最低值和最高值。

```javascript
$("#stock .chart").sparkline(
    $.map(stock, function(wk) { return wk.adj_close; }),
    {
        lineColor: "#006363",
        fillColor: "#2D9999",
        spotColor: false,
        minSpotColor: "#CA0000",
        maxSpotColor: "#CA0000"
    }
);
```

图 3-8 的静态图表很好地展示了股票表现。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_118_0.png)

**图 3-8：** 静态 sparkline 显示了数据集随时间的变化。

### 步骤 4：添加主要注解

sparklines 库默认为其所有图表添加一个简单的工具提示。虽然该工具提示显示了用户鼠标悬停处的值，但呈现方式并不特别优雅，更重要的是，它提供的信息没有我们希望的那么多。让我们增强默认行为以满足我们的需求。

查看库的默认设置，我们可以保留垂直标记，但不需要默认的工具提示。添加值为 `true` 的 `disableTooltips` 选项将关闭不想要的工具提示。

对于我们自己的自定义工具提示，我们可以依赖 sparklines 库的一个便捷功能。每当用户的鼠标移动到图表区域时，该库都会生成一个自定义事件。该事件就是 `sparklineRegionChange` 事件。库将一个自定义属性 `sparklines` 附加到这些事件中。通过分析该属性，我们可以确定鼠标相对于数据的位置。

```javascript
$(".chart")
    .on("sparklineRegionChange", function(ev) {
        var idx = ev.sparklines[0].getCurrentRegionFields().offset;
        /* 如果已定义，idx 为对应于鼠标指针的数据数组索引 */
    });
```

正如 ① 处的注释所示，当鼠标离开图表区域时，库有时也会生成该事件。在这种情况下，offset 将不存在定义值。

一旦我们获得了鼠标位置，就可以将工具提示信息放置在我们为其预留的 `<div>` 中。

```javascript
if (idx) {
    $(".info").html(
        "Week of " + stock[idx].date
        + "&nbsp;&nbsp;&nbsp; "
        + "Close: $" + stock[idx].adj_close);
}
```



我们在 ➊ 和 ➋ 处获取的股票数组信息，使用的是来自 sparklineRegionChange 事件的索引值。

sparklines 库在鼠标离开图表区域时生成事件并不完全可靠。因此，我们不使用自定义事件，而是使用标准的 JavaScript mouseout 事件。当用户将鼠标移出图表时，我们通过将自定义工具提示的内容设置为空白来关闭它。我们使用 HTML 不换行空格（&nbsp;），这样浏览器就不会认为 `<div>` 完全为空。如果使用普通空格字符，浏览器会将 `<div>` 视为空元素并重新计算页面高度，导致页面内容出现恼人的跳动。（出于同样的原因，我们应该用 &nbsp; 初始化该 `<div>`，而不是留空。）

```
.on("mouseout", function() {
    $(".info").html("&nbsp;");
});
```

为了实现最简洁的代码，我们将所有步骤通过方法链组合在一起。（为保持简洁，以下摘录中省略了图表样式选项。）

```
$("#stock .chart")
    .sparkline(
        $.map(stock, function(wk) { return wk.adj_close; }),
        { disableTooltips: true }
    ).on("sparklineRegionChange", function(ev) {
        var idx = ev.sparklines[0].getCurrentRegionFields().offset;
        if (idx) {
            $(".info").html(
                "Week of " + stock[idx].date
                + "&nbsp;&nbsp;&nbsp; "
                + "Close: $" + stock[idx].adj_close);
        }
    }).on("mouseout", function() {
        $(".info").html("&nbsp;");
    });
```

借助图 3-9，我们得到了一个精美的交互式工具提示，它会跟随用户鼠标在图表上的移动而实时显示信息。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_119_0.png)

**图 3-9：一个交互式迷你图跟踪用户的鼠标，并提供与鼠标位置相关的信息。**

### 第 5 步：提供附加信息

我们目前添加的工具提示信息显示的是与用户直接相关的内容：股票的周次和调整后收盘价。然而，我们的数据中还包含可能对用户有用的附加信息。我们可以通过同时显示这些信息来扩展原始工具提示。

在更新主工具提示区域的同时，让我们添加额外的数据。

```
$(".details").html(
  "Open: " + stock[idx].open + "<br/>"
  + "High: " + stock[idx].high + "<br/>"
  + "Low: " + stock[idx].low + "<br/>"
  + "Volume: " + stock[idx].volume
);
```

当清除主工具提示区域时，我们也同时清除该区域。

```
$(".details").html("");
```

由于它不会影响页面的垂直大小，因此不需要用虚拟的 `&nbsp;` 填充此 `<div>`。

借助图 3-10，我们得到了想要的可视化效果。图表清晰地展示了该股票全年的整体走势，但在网页上仅占据很小的空间。乍看之下，图表也没有标签和坐标轴等干扰元素。对于只想大致了解股票表现的用户来说，这些元素是多余的。需要查看完整信息的用户只需将鼠标悬停在图表上，即可显示完整的市场信息。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_120_0.png)

**图 3-10：** 交互式迷你图可以通过多种方式显示附加信息。

由于我们在显示信息的同时保留了迷你图的紧凑特性，因此本例中的技巧与本章第二个示例中的小多图方法结合使用时效果很好。下一个示例将包含一种显示额外详情的替代方法。

## 绘制复合图表

到目前为止，本章我们已经了解了迷你图如何在非常小的空间内提供大量视觉信息。这一特性使其非常适合集成到包含文本、表格和其他元素的完整网页中。然而，我们还没有充分发挥迷你图的全部能力。我们可以通过创建复合图表来进一步提高可视化信息密度——实际上就是在同一空间内绘制多个图表。

要了解这种技术的示例，我们可以在前一个示例的基础上继续构建。在前一个示例中，我们使用迷你图展示了某只股票全年的收盘价。价格确实是关于股票最重要的数据，但还有一个许多投资者喜欢关注的指标：股票的交易量。与价格一样，能够一目了然地了解交易量的趋势也很重要。这使得该数值成为图表的绝佳候选。

与本章第一个示例一样，我们需要在网页中引入 sparklines 和 jQuery 库。由于我们可视化的是与前一个示例相同的数据，因此也需要按照该示例的方式设置数据数组和 HTML 标记。

### 第 1 步：绘制交易量图表

尽管我们添加了交易量图表，但最重要的指标仍然是股票价格。为了保持对股票价格的强调，我们希望将价格图表绘制在交易量图表之上。这意味着我们需要先绘制交易量图表。

交易量的代码与前一个示例中股票价格的代码非常相似。不同的是，我们将使用柱状图而非面积图。

```
$("#stock .chart").sparkline(
  $.map(stock, function(wk) { return wk.volume; }),
  { type: "bar" }
);
```

我们使用 jQuery 的 .map() 函数从数据数组中提取 volume 属性。只需在 ⓘ 处将 type 选项设置为 "bar"，即可告诉 sparklines 库创建柱状图。

图 3-11 展示了结果。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_121_0.png)

**图 3-11：** *sparklines 库不仅可以创建折线图，还可以创建柱状图。*

### 第 2 步：添加收盘价图表

要在交易量图表之上添加价格图表，我们只需再次调用 sparklines 库。

```
$("#stock .chart")
  .sparkline(
    $.map(stock, function(wk) { return wk.volume; }),
    {
        type: "bar"
    }
).sparkline(
    $.map(stock, function(wk) { return wk.adj_close; }),
    {
        composite: true,
        lineColor: "#006363",
        fillColor: "rgba(45, 153, 153, 0.3)",
        disableTooltips: true
    }
);
```

我们为它指定了相同的容器元素，最重要的是在 ❶ 处将 `composite` 选项设置为 `true`。该参数告诉库不要清除元素中已有的图表，而是在其上直接绘制。

请注意我们指定第二个图表填充颜色的方式。我们设置了 `0.3` 的透明度（或 alpha）值。这个值使图表区域几乎透明，这样交易量图表就能透过来显示。但需要注意的是，一些较旧的网页浏览器（特别是 IE8 及更早版本）不支持透明度标准。如果你的网站有大量使用这些浏览器的用户，你可能考虑将 `fillColor` 选项简单地设置为 `false`，这将完全禁用区域填充。

如图 3-12 所示，结果将两个图表合并到了同一空间中。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_122_0.png)

**图 3-12：** 多个图表可以合并到同一空间中。

### 第 3 步：添加注释

我们可以使用与前一个示例相同的方法为图表添加注释。由于我们的图表现在包含了交易量，因此将该数值从详情区域移至主注释 `<div>` 中是合适的。相应的代码只需对前一个示例做简单调整即可。

```
.on("sparklineRegionChange", function(ev) {
    var idx = ev.sparklines[1].getCurrentRegionFields().offset;
    if (idx) {
        $(".info").html(
            "Week of " + stock[idx].date
            + "&nbsp;&nbsp;&nbsp; Close: $" + stock[idx].adj_close
            + "&nbsp;&nbsp;&nbsp; Volume: "
            + Math.round(stock[idx].volume/10000)/100 + "M"
        );
        $(".details").html(
            "Open: $" + stock[idx].open + "<br/>"
            + "High: $" + stock[idx].high + "<br/>"
```



 ```markdown
+ "Low: $" + stock[idx].low
);
```

除了将文本从一个区域移动到另一个区域外，我们还做了两项重大更改。

- 我们在 ① 处从事件的 **sparklines** 数组的第二个元素（sparklines[1]）获取 `idx` 值。这是因为该数组的第一个元素是第一张图表。sparklines 库在 **sparklineRegionChange** 事件中实际上没有返回关于柱状图的任何有用信息。幸运的是，我们可以从折线图中获取所有需要的信息。

- 我们以百万为单位显示交易量，并保留两位小数。计算过程位于 ② 处。对于用户来说，快速掌握 "24.4M" 比 "24402100" 要容易得多。

与之前的示例一样，我们图表中的注释（如图 3-13 所示）提供了额外的细节。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_123_0.png)

**图 3-13：** *通过跟踪鼠标位置，可以实现对图表的交互式注释。*

### 第 4 步：以图表形式显示细节

到目前为止，我们将股票的附加细节（开盘价、收盘价、最高价和最低价）显示为文本值。只要我们在绘制多个图表，我们也可以将这些值以图形方式显示。统计箱线图（box plot）为我们提供了一个有用的模型。传统上，这种图表类型显示分布的范围，包括偏差、四分位数和中位数。然而，从视觉上看，它为股票的交易表现提供了一个完美的模型。我们可以使用它来显示开盘价和收盘价，以及该期间的最高值和最低值。

sparklines 库可以为我们绘制箱线图，但通常它会根据输入的分布数据计算要显示的值。在我们的案例中，我们不想使用标准的统计计算。相反，我们可以使用一个选项，告诉库使用预计算的值。该库要求至少提供五个值：

- 最低样本值
- 第一四分位数
- 中位数
- 第三四分位数
- 最高样本值

在我们的示例中，我们将改为提供以下值：

- 最低价
- 开盘价和收盘价中的较低者
- 调整后收盘价
- 开盘价和收盘价中的较高者
- 最高价

我们还将根据股票在该期间是上涨还是下跌，将中位数条着色为红色或绿色。

以下代码在响应 `sparklineRegionChange` 事件时创建该图表：

```
$("#composite-chart4 .details")
    .sparkline([
        stock[idx].low,
        Math.min(stock[idx].open,stock[idx].close),
        stock[idx].adj_close,
        Math.max(stock[idx].open,stock[idx].close),
        stock[idx].high
    ], {
        type: "box",
        showOutliers: false,
        medianColor: (stock[idx].open < stock[idx].close)
            ? "green" : "red申请办理"
    });
```

图表的数据（显示在 ❶ 处）简单地是从相应周的股票数据中提取的五个值。正如 ❷ 和 ❸ 所示，我们可以根据股票当日收盘是高于还是低于开盘来更改中位数条的颜色。

当鼠标离开图表区域时，我们可以通过清空其容器来移除箱线图。

```
$(".details").empty();
```

现在，当用户将鼠标悬停在图表区域时，他们可以看到每个期间股票价格范围的视觉表示（图 3-14）。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_124_0.png)

**图 3-14：** *交互式注释除了文本外，本身也可以是图表。*

## 响应点击事件

在本章中，我们研究了如何在狭小的空间内包含大量视觉信息，从而使可视化更容易集成到网页中。基础的 sparkline 本身就非常高效，之前的示例通过添加注释和复合图表进一步提高了信息密度。然而，有时确实无法在足够小的空间内容纳所有可能的数据。即使在这种情况下，Web 的交互特性也可以帮到我们。我们的网页可以从一个紧凑的可视化开始，但通过简单的点击或触摸，就可以扩展到另一个包含更丰富细节的不同视图。

事实上，sparklines 的紧凑特性似乎在诱导交互。在我进行的每一次包含网页 sparklines 的可用性测试中，参与者总是会点击图表。即使在页面无法提供其他细节，且参与者不知道点击后会发生什么的情况下也是如此。他们点击仅仅是为了看看会发生什么。

这个示例延续了我们的股市示例。我们将从之前看到的相同的基本股票价格图表开始，但对其进行增强，以便在用户点击图表区域时提供细节。

就像本章的第一个示例一样，我们需要在网页中包含 sparklines 和 jQuery 库。因为我们要可视化与前一示例相同的数据，所以我们还希望完全按照该示例设置数据数组。不过，HTML 标记可以简单得多。我们只需要一个 `<div>` 来承载图表。

```
<div id="stock"></div>
```

### 第 1 步：添加图表

使用 sparklines 库，将图表添加到我们的标记中非常简单。我们可以使用 jQuery 的 `.map()` 函数从 `stock` 数组中提取调整后收盘价。

```
$("#stock").sparkline($.map(stock, function(wk) { return wk.adj_close; }));
```

图 3-15 中的静态图表显示了股票走势，现在看起来应该很熟悉了。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_125_0.png)

**图 3-15：** *从静态图表开始可以确保可视化的合理性。*

### 第 2 步：处理点击事件

sparklines 库使我们能够轻松处理点击事件。当用户点击图表区域时，库会生成一个自定义的 **sparklineClick** 事件。事件数据包含所有常规的点击属性，以及用户点击图表位置的信息。为了接收点击通知，我们为该自定义事件定义一个处理程序。

```
$("#stock")
    .sparkline($.map(stock, function(wk) { return wk.adj_close; }))
    .on("sparklineClick", function(ev) {
        var sparkline = ev.sparklines[0],
        region = sparkline.getCurrentRegionFields();
        /* region.x and region.y are the coordinates of the click */
    });
```

既然我们已经准备好接收 **sparklineClick** 事件，就可以编写响应代码了。在我们的示例中，让我们揭示一个详细的财务分析小部件。包括 Yahoo 和 Google 在内的许多 Web 服务都有类似的小部件，但我们将使用来自 WolframAlpha 的一个。通常，WolframAlpha 以 HTML `<iframe>` 形式提供小部件的代码。我们可以将该 `<iframe>` 包装在我们自己的 `<div>` 中，并将其放置在图表之后。我们将 **display** 属性设置为 **none**，以便内容最初被隐藏。（为了清晰起见，以下代码片段省略了 `<iframe>` 元素的细节。）

```
<div id="stock"></div>
<div id="widget" style="display:none"><iframe></iframe></div>
```

现在我们的事件处理代码可以使用 jQuery 的 **show()** 函数来显示小部件。

```
.on("sparklineClick", function(ev) {
    $("#widget").show();
});
```

这可以显示细节，但如图 3-16 所示，由于细节出现得过于突然，最终的呈现效果不够优雅。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_127_0.png)

输入解读：

Apple (AAPL)

公司信息：

| 公司名称 | Apple |
| 行业 | 计算机硬件 |

公司管理：

显示主管 | 显示董事

Timothy D. Cook (董事兼首席执行官)
(截至 2014 年 8 月 2 日)

来源信息 »

**图 3-16：** *鼠标点击可以揭示图表的更多细节。*

### 第 3 步：改进过渡效果

与其简单地在图表下方显示小部件，更好的做法是由小部件替换图表。如果我们这样做，我们还希望给用户一个恢复图表并隐藏小部件的机会。

```
<div id="stock"></div>
<div id="widget-control" style="width:600px;display:none">
  <a href="#" style="float:right">&times;</a>
</div>
<div id="widget" style="width:600px;display:none">
  <iframe></iframe>
</div>
```

这里，我们包含了一个 `widget-control` `<div>` ① 用于控制小部件的可见性。该控制器唯一需要的内容是一个向右浮动的关闭符号。就像小部件本身一样，控制器最初是隐藏的。

现在，当用户点击图表时，我们显示小部件，显示控制器，并隐藏图表。

 .on("sparklineClick", function(ev) {
    $("#widget").show();
    $("#widget-control").show();
    $("#stock").hide();
});
```

接下来，我们拦截控件控制器上关闭符号的点击事件。首先，我们阻止默认事件处理；否则，浏览器会令人不安地跳到页面顶部。然后我们隐藏控件及其控制器，同时重新显示图表。

```
$("#widget-control a").click(function(ev) {
    ev.preventDefault();
    $("#widget").hide();
    $("#widget-control").hide();
    $("#stock").show();
})
```

最后，我们需要给用户一些提示，表明这种交互是可能的。

```
$("#stock")
    .sparkline(
        $.map(stock, function(wk) { return wk.adj_close; }),
        { tooltipFormatter: function() {return "Click for details"; } }
    );
```

在图表上，我们在❶处覆盖了sparklines库的默认工具提示，让用户知道可以查看更多细节。

现在来看控件控制器：

```
<div id="stock"></div>
<div id="widget-control" style="width:600px;display:none">
    <a href="#" title="Click to hide" style="float:right;">&times;</a>
</div>
<div id="widget" style="width:600px;display:none">
    <iframe></iframe>
</div>
```

这里，我们只是在❶处添加了一个title属性，告诉用户如何隐藏控件。

这些补充内容为我们提供了如图3-17所示的简单迷你图，只需单击一下即可展开并提供丰富的细节。右上角的关闭符号让用户可以返回到更紧凑的迷你图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_129_0.png)

**图3-17：** 鼠标点击可以显示图表的更多细节。

### 步骤4：添加动画

为了给我们的可视化画上点睛之笔，让我们处理一下可视化组件突然隐藏和显示的问题。更平滑的动画将帮助用户更好地跟随过渡过程，而jQuery使得实现这一点非常简单。jQuery UI库中提供了许多动画效果，但jQuery核心的基本功能对于这个示例来说已经足够了。我们只需将`show()`和`hide()`函数分别替换为`slideDown()`和`slideUp()`即可。

```
.on("sparklineClick", function(ev) {
    $("#widget").slideDown();
    $("#widget-control").slideDown();
    $("#stock").slideUp();
});
$("#widget-control a").click(function(ev) {
    ev.preventDefault();
    $("#widget").slideUp();
    $("#widget-control").slideUp();
    $("#stock").slideDown();
})
```

至此，我们可以称我们的可视化已经完成；最终成果如图3-18所示。当用户点击时，紧凑的迷你图平滑过渡以显示详细信息，当用户关闭时，这些详细信息又平滑地过渡回迷你图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_130_0.png)

**输入解释：**

Apple (AAPL)

**公司信息：**

| 公司名称 | Apple |
| 行业 | 计算机硬件 |

**公司管理层：**

显示高管 | 显示董事

*图3-18：* 动画过渡可以使可视化对用户来说不那么突兀。

## 实时更新图表

正如我们在本章的其他示例中所看到的，迷你图非常适合在完整的网页中集成可视化。它们可以嵌入文本内容中，也可以用作表格元素。迷你图非常适用的另一个应用场景是信息仪表板。有效的仪表板能够*一目了然*地概括底层系统的健康状况。当用户没有时间阅读大段文本或详细图表时，迷你图的信息密度使其成为理想的工具。

除了高信息密度，大多数仪表板还有另一个要求：它们必须是最新的。对于基于Web的仪表板，这意味着内容应该持续更新，甚至在用户浏览页面时也是如此。要求用户刷新浏览器是没有道理的。幸运的是，sparklines库使得满足这个要求也变得非常容易。

就像本章的第一个示例一样，我们需要在网页中包含sparklines和jQuery库。对于这个可视化，我们将同时显示一个图表和数据的最新值。我们为它们分别定义`<div>`元素，并将它们都放在一个包含性的`<div>`中。以下代码包含了一些内联样式，但您可以将它们放在外部样式表中。这里的样式只是为了将值定位在图表的右侧，而不是单独一行。

```
<div id="dashboard">
    <div id="chart" style="float:left"></div>
    <div id="value" style="float:left"></div>
</div>
```

### 步骤1：获取数据

在真实的仪表板示例中，服务器将提供要显示的数据以及这些数据的更新。只要更新频率不是太高（不快于大约每五秒一次），我们就可以简单地定期向服务器轮询更新。然而，使用JavaScript的`setInterval()`函数来控制轮询间隔可能不是个好主意。这乍一看可能很奇怪，因为`setInterval()`会定期执行一个函数，这似乎完全符合要求。但情况并非如此简单。如果服务器或网络遇到问题，那么由`setInterval()`触发的请求将会毫无减缓地继续发出，堆积在队列中。然后，当与服务器的通信恢复时，所有待处理的请求将立即完成，我们就会面临大量数据需要处理。

为了避免这个问题，我们可以改用`setTimeout()`函数。该函数只执行一次，因此我们必须显式地不断调用它。然而，通过这样做，我们可以确保只在当前请求完成后才向服务器发送下一个请求。这种方法避免了请求队列的堆积。

```
(function getData(){
    setTimeout(function(){
        // 从服务器请求数据
        $.ajax({ url: "/api/data", success: function(data) {

            // data 包含来自服务器的响应

            // 现在准备请求更新的数据
            getData();
        }, dataType: "json"});
    }, 30000);  // 30000: 等待30秒再发起请求
})();
```

请注意，代码的结构定义了`getData()`函数并立即执行它。②处的闭合括号对触发了立即执行。

在成功回调函数内部，我们在❶处设置了一个对`getData()`的递归调用，这样每当服务器用数据响应时，该函数就会再次执行。

### 步骤2：更新可视化

每当从服务器收到更新信息时，我们只需更新图表和数值。

```
(function getData(){
    setTimeout(function(){
        // 从服务器请求数据
        $.ajax({ url: "/api/data", success: function(data) {

            $("#chart").sparkline(data);
            $("#value").text(data.slice(-1));
        }, dataType: "json"});
    }, 30000);  // 30000: 等待30秒再发起请求
})();
```

```
getData();
                }, dataType: "json"});
                }, 30000); // 30000: 等待30秒再发起请求
                })();
```

代码只需要直接调用sparklines库和一个jQuery函数来更新数值。我们在此处的①和②添加了这部分代码。图3-19显示了默认图表的样子。当然，您可以根据自己的仪表板需求，同时指定图表和文本样式。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_132_0.png)

**图3-19：** 实时更新的图表可以显示实时数据。

## 总结

在本章中，我们探讨了在网页中集成可视化的各种技术。我们已经看到迷你图是一个优秀的工具。因为它们在很小的空间内提供了大量的视觉信息，所以为页面的其他元素（包括文本块、表格和仪表板）留出了空间。我们考虑了几种通过注释、复合图表和点击事件进一步增加信息密度的方法。最后，我们研究了如何创建实时更新的图表，以准确地可视化底层系统的最新状态。



 ## 4 创建特殊图表

前三章介绍了如何使用 JavaScript 创建许多常见类型的图表。但如果您的数据具有独特属性，或者您希望以不寻常的方式展示数据，那么专业图表可能比普通的柱状图、折线图或散点图更为合适。

幸运的是，有许多 JavaScript 技术和插件可以将我们的可视化手段扩展到标准图表之外。本章将介绍几种专业图表类型的实现方法，包括以下内容：

- 如何利用树形地图结合层级结构和维度信息
- 如何利用热力图突出显示区域
- 如何利用网络图展示元素之间的关联
- 如何利用词云揭示语言模式

## 使用树形地图可视化层级数据

我们想要可视化的数据通常可以组织成层级结构，而且在很多情况下，层级结构本身就是可视化的一个重要方面。本章将介绍几种可视化层级数据的工具，我们将从最简单的方法之一——树形地图——开始。树形地图用二维面积来表示数值数据，并通过将从属区域嵌套在父区域中来表示层级关系。

构建树形地图的层级数据有多种算法；其中最常见的是由 Mark Bruls、Kees Huizing 和 Jarke J. van Wijk 开发的 squarified 算法 (http://www.win.tue.nl/~vanwijk/stm.pdf)。该算法在许多可视化场景中备受青睐，因为它通常能生成视觉比例美观的树形地图。要创建示例中的图形，我们可以使用 Imran Ghory 的 treemap-squared 库 (https://github.com/imranghory/treemap-squared)。该库包含了计算和绘制树形地图的代码。

### 第 1 步：引入所需的库

treemap-squared 库本身依赖 Raphaël 库 (http://raphaeljs.com/) 提供底层绘图功能。因此，我们的标记代码必须同时引入这两个库。Raphaël 库非常流行，公共 CDN 均提供支持。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="treemap"></div>
    <script src="//cdnjs.cloudflare.com/ajax/libs/raphael/2.1.0/raphael-min.js"></script>
    <script src="js/treemap-squared-0.5.min.js"></script>
  </body>
</html>
```

如您所见，我们已经预留了一个 <div> 来放置树形地图。同时，我们也将 JavaScript 库作为 <body> 元素的最后一部分引入，因为这样能提供最佳的浏览器性能。在本例中，我们依赖 CloudFlare 的 CDN ①。不过，我们需要自行托管 treemap-squared 库 ②。

**注意：关于 CDN 及其使用中的权衡，请参见第 49 页的详细讨论。**

### 第 2 步：准备数据

在我们的示例中，将展示美国按地区划分、再按各州划分的人口数据。数据来自美国人口普查局 (http://www.census.gov/popest/data/state/totals/2012/index.html)。我们将按照其惯例，将全国划分为四个地区。生成的 JavaScript 数组如下所示。

```
census = [
  { region: "South", state: "AL", pop2010: 4784762, pop2012: 4822023 },
  { region: "West",  state: "AK", pop2010: 714046,  pop2012: 731449 },
  { region: "West",  state: "AZ", pop2010: 6410810, pop2012: 6553255 },
  // 数据集继续...
```

我们保留了 2010 年和 2012 年的数据。为了将数据组织成 treemap-squared 库所需的格式，我们需要为每个地区创建独立的数据数组。同时，还可以创建用于标注数据值的数组，使用各州的两字母缩写。

```
var south = {};
south.data = [];
south.labels = [];
for (var i=0; i<census.length; i++) {
    if (census[i].region === "South") {
        south.data.push(census[i].pop2012);
        south.labels.push(census[i].state);
    }
}
```

这段代码遍历 census 数组，为"South"地区构建数据和标签数组。其余三个地区采用相同的方法。

### 第 3 步：绘制树形地图

现在我们可以使用库来构建树形地图了。我们需要汇总各个数据和标签数组，然后调用库的主函数。

```
var data = [ west.data, midwest.data, northeast.data, south.data ];
var labels = [ west.labels, midwest.labels, northeast.labels, south.labels ];
① Treemap.draw("treemap", 600, 450, data, labels);
```

① 处的前两个参数分别是地图的宽度和高度。生成的图表如图 4-1 所示，提供了美国人口的简洁可视化。在四个地区中，人口主要分布在哪里一目了然。右下象限（South）拥有最大的人口份额。而在每个地区内部，各州人口的相对规模也很清晰。例如，可以注意到加利福尼亚州在 West 地区中的主导地位。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_137_0.png)

图 4-1：树形地图使用矩形面积展示数据值的相对大小。

### 第 4 步：通过变化阴影来显示附加数据

图 4-1 中的树形地图很好地展示了 2012 年美国的人口分布。然而，人口并非静态不变的，我们可以利用数据集中潜藏的 2010 年人口数据来增强可视化效果，以指示人口变化趋势。当遍历 census 数组提取各个地区数据时，还可以计算一些附加值。下面是之前代码片段的扩展版本，包含了这些附加计算。

```
var total2010 = 0;
var total2012 = 0;
var south = {
  data: [],
```

```
labels: [],
    growth: [],
    minGrowth: 100,
    maxGrowth: -100
};
for (var i=0; i<census.length; i++) {
    total2010 += census[i].pop2010;
    total2012 += census[i].pop2012;
    var growth = (census[i].pop2012 - census[i].pop2010)/census[i].pop2010;
    if (census[i].region === "South") {
        south.data.push(census[i].pop2012);
        south.labels.push(census[i].state);
        south.growth.push(growth);
        if (growth > south.maxGrowth) { south.maxGrowth = growth; }
        if (growth < south.minGrowth) { south.minGrowth = growth; }
    }
    // 代码继续...
}
```

让我们逐步了解这些附加计算：

- 我们在 ① 和 ② 处分别累计 2010 年和 2012 年所有州的总人口。这些值使我们能够计算全国的平均增长率。
- 对于每个州，我们可以在 ③ 处计算其增长率。
- 对于每个地区，我们在 ④ 和 ⑤ 处分别保存最小和最大增长率。

与我们为数据和标签创建主对象的方式相同，我们也为增长率创建一个主对象。让我们同时计算全国的总增长率。

```
var growth = [ west.growth, midwest.growth, northeast.growth, south.growth ];
var totalGrowth = (total2012 - total2010)/total2010;
```

现在我们需要一个函数来计算树形地图矩形的颜色。首先定义两个颜色范围，一个用于高于全国平均增长率的情况，另一个用于低于全国平均增长率的情况。然后根据每个州的增长率选择合适的颜色。以下是一组可能的颜色示例。

```
var colorRanges = {
    positive: [ "#FFFFBF","#D9EF8B","#A6D96A","#66BD63","#1A9850","#006837" ],
    negative: [ "#FFFFBF","#FEE08B","#FDAE61","#F46D43","#D73027","#A50026" ]
};
```

接下来是 `pickColor()` 函数，它使用这些颜色范围为每个矩形框选择正确的颜色。treemap-squared 库会通过两个参数调用它——即将绘制的矩形的坐标，以及在数据集中的索引。在我们的示例中不需要坐标，但会使用索引来查找需要建模的值。找到该州的增长率后，我们减去全国平均增长率。这个计算决定了使用哪个颜色范围。增长率高于全国平均的州使用正向颜色范围；低于平均的则使用负向颜色范围。

代码的最后一部分计算在相应颜色范围上选择哪个颜色。

```
function pickColor(coordinates, index) {
    var regionIdx = index[0];
    var stateIdx  = index[1];
    var growthRate = growth[regionIdx][stateIdx];
    var deltaGrowth = growthRate - totalGrowth;
    if (deltaGrowth > 0) {
        colorRange = colorRanges.positive;
    } else {
        colorRange = colorRanges.negative;
        deltaGrowth = -1 * deltaGrowth;
    }
    var colorIndex = Math.floor(colorRange.length*(deltaGrowth-minDelta)/
    (maxDelta-minDelta));
    if (colorIndex >= colorRange.length) { colorIndex = colorRange.length - 1;
}
    color = colorRange[colorIndex];
    return { "fill" : color };
}
```

该代码使用基于所有州极端值的线性比例尺。因此，例如，如果某个州的增长率恰好位于全国平均值与最大增长率之间的一半位置，我们就会赋予它正向颜色范围数组中位于一半位置的颜色。

现在当我们调用 TreeMap.draw() 时，可以将此函数添加到参数中，具体来说是将其设置为 options 对象中 box 键的值。treemap-squared 库就会委托我们的函数来选择各区域的颜色。

```
Treemap.draw("treemap", 600, 450, data, labels, {"box" : pickColor});
```

图 4-2 所示的生成树形地图仍然展示了所有州的相对人口。现在，通过颜色深浅的使用，它还表明了与全国平均值相比的人口增长率。该可视化清楚地展示了人口从东北部和中西部向南部和西部的迁移趋势。

 **图 4-2**：树状图不仅能用面积，还能用颜色来显示数据值。

## 用热力图突出显示区域

如果你从事网络行业，热力图可能已经是你工作的一部分。可用性研究人员通常使用热力图来评估网站设计，尤其是当他们想分析网页的哪些部分最受用户关注时。热力图的工作原理是将值（以半透明颜色表示）叠加在二维区域上。如图 4-3 中的示例所示，不同的颜色代表不同的关注程度。用户最关注红色区域，对黄色、绿色和蓝色区域的关注较少。

在这个示例中，我们将使用热力图来可视化篮球比赛的一个重要方面：球队从球场上的哪些位置获得了大部分得分。我们将使用的软件是 Patrick Wied 的 heatmap.js 库（http://www.patrick-wied.at/static/heatmapjs/）。如果你需要创建传统的网站热力图，该库内置了对捕捉网页上鼠标移动和点击的支持。虽然我们的示例不会用到这些功能，但总体方法是大致相同的。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_141_0.png)

**图 4-3**：热力图通常显示网页用户在页面上关注的位置。

### 步骤 1：包含所需的 JavaScript

对于现代浏览器，heatmap.js 库没有额外的要求。该库包含用于实时热力图和地理集成的可选附加功能，但我们的示例不需要这些。旧版浏览器（主要是 IE8 及更早版本）可以与 explorer canvas 库一起使用 heatmap.js。由于我们不想让所有用户都加载这个库，我们将使用条件注释仅在需要时包含它。遵循当前最佳实践，我们将所有脚本文件放在 `<body>` 的末尾。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <!--[if lt IE 9]><script src="js/excanvas.min.js"></script><![endif]-->
    <script src="js/heatmap.js"></script>
  </body>
</html>
```

### 步骤 2：定义可视化数据

在我们的示例中，我们将可视化 2013 年 2 月 13 日杜克大学与北卡罗来纳大学之间的 NCAA 男子篮球比赛。我们的数据集（http://www.cbssports.com/collegebasketball/gametracker/live/NCAAB_20130213_UNC@DUKE）包含了比赛中每次得分的详细信息。为了清理数据，我们将每次得分的时间转换为比赛开始后的分钟数，并定义得分者在 x 和 y 坐标中的位置。我们使用以下几个重要约定来定义这些坐标：

-   我们将北卡罗来纳队的得分显示在球场的左侧，杜克队的得分显示在右侧。
-   球场的左下角对应于位置 (0,0)，右上角对应于 (10,10)。
-   为了避免罚球和投篮得分混淆，我们将所有罚球的位置设为 (-1, -1)。

以下是数据的开头部分；完整数据可从本书源代码中获取（http://jsData.Vis/is/source/）。

```
var game = [
  { team: "UNC", points: 2, time: 0.85, unc: 2, duke: 0, x: 0.506, y: 5.039 },
  { team: "UNC", points: 3, time: 1.22, unc: 5, duke: 0, x: 1.377, y: 1.184 },
  { team: "DUKE", points: 2, time: 1.65, unc: 5, duke: 2, x: 8.804, y: 7.231 },
  // 数据集继续...
```

### 步骤 3：创建背景图像

一个简单的篮球场示意图，如图 4-4 所示，非常适合我们的可视化。我们背景图像的尺寸为 600×360 像素。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_142_0.png)

**图 4-4**：背景图像为可视化设定了上下文。

### 步骤 4：预留一个 HTML 元素来包含可视化内容

在我们的网页中，我们需要定义一个元素（通常是 `<div>`）来承载热力图。创建元素时，我们指定了它的尺寸并定义了背景。以下代码片段使用内联样式同时完成了这两项操作，以使示例简洁。在实际实现中，你可能需要使用 CSS 样式表。

```
<div id="heatmap"
     style="position:relative;width:600px;height:360px;
            background-image:url('img/basketball.png');">

</div>
```

请注意，我们为元素指定了唯一的 `id`。heatmap.js 库需要这个 `id` 来将热力图放置在页面上。最重要的是，我们还将 `position` 属性设置为 `relative`。heatmap.js 库使用绝对定位来放置其图形，我们希望将这些图形限制在父元素内。

### 步骤 5：格式化数据

在下一步中，我们必须将比赛数据转换为库所需的正确格式。heatmap.js 库期望每个数据点包含三个属性：

-   x 坐标，以像素为单位，从包含元素的左侧测量
-   y 坐标，以像素为单位，从包含元素的顶部测量
-   数据点的大小（由 `count` 属性指定）

该库还需要整个地图的最大值，这里有点复杂。对于标准热力图，任何特定位置的所有数据点的大小会累加。在我们的案例中，这意味着所有来自上篮和扣篮的得分——它们实际上来自球场上的相同位置——都会被热力图算法相加。篮筐正下方的那个位置会主导整个球场。为了抵消这种效果，我们指定的最大值远低于热力图的预期。在我们的案例中，我们将最大值设为 3，这意味着任何至少得到三分的地点都会被涂成红色，我们就能轻松看到所有的进球。

我们可以使用 JavaScript 将 `game` 数组转换为适当的格式。

```
var docNode = document.getElementById("heatmap");
var height = docNode.clientHeight;
var width = docNode.clientWidth;
var dataset = {};
dataset.max = 3;
dataset.data = [];
```

```
for (var i=0; i<game.length; i++) {
    var currentShot = game[i];
    if ((currentShot.x !== -1) && (currentShot.y !== -1)) {
        var x = Math.round(width * currentShot.x/10);
        var y = height - Math.round(height * currentShot.y/10);
        dataset.data.push({"x": x, "y": y, "count": currentShot.points});
    }
}
```

我们首先在 ①、② 和 ③ 处获取包含元素的高度和宽度。即使这些尺寸发生变化，我们的代码仍然可以正常工作。然后我们初始化 dataset 对象 ④，包含一个 max 属性 ⑤ 和一个空的数据数组 ⑥。最后，我们遍历比赛数据，并将相关数据点添加到此数组中。请注意，我们在 ⑦ 处过滤掉了罚球。

### 步骤 6：绘制地图

有了包含元素和格式化数据集，绘制热力图就很简单了。我们通过指定包含元素、每个点的半径和一个不透明度来创建热力图对象（该库使用名称 h337，试图显得巧妙）。然后我们将数据集添加到这个对象中。

```
var heatmap = h337.create({
    element: "heatmap",
    radius: 30,
    opacity: 50
});
heatmap.store.setDataSet(dataset);
```

图 4-5 中生成的可视化显示了每个球队得分的位置。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_144_0.png)

**图 4-5**：热力图显示了比赛中的成功投篮。

### 步骤 7：调整热力图的 z-index

heatmap.js 库在操作 *z-index* 属性方面非常激进。为了确保热力图显示在页面上所有其他元素之上，该库显式地将此属性设置为 1000000000。如果你的网页有不希望被热力图遮盖的元素（例如固定位置的导航菜单），这个值可能太激进了。你可以通过直接修改源代码来修复它。或者，作为替代方案，你可以在库完成地图绘制后简单地重置该值。

如果你使用 jQuery，以下代码可以将 *z-index* 降低到一个更合理的值。

```
$("#heatmap_canvas").css("z-index", "1");
```

## 用网络图展示关系

可视化并不总是关注实际的数据值；有时数据集最有趣的方面是其成员之间的关系。例如，社交网络成员之间的关系可能是该网络最重要的特征。要可视化这类关系，我们可以使用*网络图*。网络图将对象（通常称为*节点*）表示为点或圆圈。连接这些节点的线或弧（技术上称为*边*）表示关系。

构建网络图可能有点棘手，因为底层的数学并不总是简单的。幸运的是，Sigma 库（http://sigmajs.org/）可以处理大部分复杂的计算。通过使用该库，我们只需少量 JavaScript 就能创建功能齐全的网络图。在我们的示例中，我们将考虑一位评论家列出的有史以来最伟大的 25 张爵士专辑列表（http://www.thejazzresource.com/top_25_jazz_albums.html）。有几位音乐家参与了不止一张专辑的演奏，网络图让我们可以探索这些联系。

### 步骤 1：包含所需的库

Sigma 库不依赖于任何其他 JavaScript 库，因此我们不需要包含其他脚本。但是，它并不在常见的内容分发网络上提供。因此，我们必须从自己的网络主机上提供它。

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title></title>
</head>
```



```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="graph"></div>
    <script src="js/sigma.min.js"></script>
  </body>
</html>
```

如你所见，我们在①处预留了一个`<div>`来容纳我们的图表。我们还在②处的`<body>`元素末尾引入了JavaScript库，因为这样可以获得最佳的浏览器性能。

> *注意：在本书的大多数示例中，我都包含了让你的可视化效果兼容旧版浏览器（如IE8）的步骤。然而，在这种情况下，这些方法会严重降低性能，以至于几乎无法实际使用。要查看网络图可视化，你的用户需要使用现代浏览器。*

### 第二步：准备数据

我们关于前25张爵士专辑的数据如下所示。我只展示了前几张专辑，但你可以在本书的源代码中看到完整列表（http://jsDataV.is/source/）。

```
var albums = [
    {
        album: "Miles Davis - Kind of Blue",
        musicians: [
            "Cannonball Adderley",
            "Paul Chambers",
            "Jimmy Cobb",
            "John Coltrane",
            "Miles Davis",
            "Bill Evans"
        ]
    }, {
        album: "John Coltrane - A Love Supreme",
        musicians: [
            "John Coltrane",
            "Jimmy Garrison",
            "Elvin Jones",
            "McCoy Tyner"
        ]
    // 数据集继续...
    }
];
```

这并不是Sigma所需的结构。我们可以将其批量转换为Sigma JSON数据结构，但其实没有必要。相反，正如我们将在下一步中看到的，我们可以一次向库传递一个元素的数据。

### 第三步：定义图的节点

现在我们准备使用这个库来构建我们的图。我们首先初始化库，并指明它应该在何处构建图表。该参数是预留用于容纳可视化的`<div>`元素的id。

```
var s = new sigma("graph");
```

现在我们可以继续向图中添加节点。在我们的例子中，每张专辑都是一个节点。当我们向图中添加节点时，我们为它指定一个唯一标识符（必须是字符串）、一个标签和一个位置。

**站点关键：** 为任意数据确定初始位置可能有点棘手。在接下来的几个步骤中，我们将介绍一种方法，使初始位置不那么关键。但目前，我们将简单地使用基础三角函数将专辑分布在圆周上。

```
for (var idx=0; idx<albums.length; idx++) {
    var theta = idx*2*Math.PI / albums.length;
    s.graph.addNode({
        id: ""+idx,  // 注意：'id'必须是字符串
        label: albums[idx].album,
        x: radius*Math.sin(theta),
        y: radius*Math.cos(theta),
        size: 1
    });
}
```

这里，`radius`的值大致是容器宽度的一半。我们也可以为每个节点设置不同的大小，但就我们的目的而言，将每张专辑的大小都设置为1就可以了。

最后，在定义完图后，我们告诉库将其绘制出来。

```
s.refresh();
```

如图4-6所示，我们现在有了一个绘制精美的史上前25张爵士专辑的圆形排列。在这初次尝试中，某些标签可能会互相重叠，但我们很快会解决这个问题。

如果你在浏览器中尝试这个可视化效果，你会注意到Sigma库自动支持平移图表，用户可以将鼠标指针移到单个节点上以高亮显示节点标签。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_148_0.png)

*图4-6：* Sigma将图节点绘制为小圆点。

### 第四步：用边连接节点

现在我们已经将节点绘制成了圆形排列，是时候用边将它们连接起来。在我们的例子中，一条边——即两张专辑之间的连接——代表在两张专辑上都有演出的音乐家。以下是寻找这些边的代码。

```
1 for (var srcIdx=0; srcIdx<albums.length; srcIdx++) {
2     var src = albums[srcIdx];
3     for (var mscIdx=0; mscIdx<src.musicians.length; mscIdx++) {
4         var msc = src.m无外甥s][msmusicians[mcsmusicians];
5         for (var tgtIdx=srcIdx+1; tgtIdx<albums.length; tgtIdx++) {
6             var tgt = albums[tgtIdx];
7             if (tgt.musicians.some(function(tgtMsc) {return tgtMsc === msc;})) {
8                 s.graph.addEdge({
9                     id: srcIdx + "." + mscIdx + "-" + tgtIdx,
10                    source: ""+srcIdx,
11                    target: ""+tgtIdx
12                })
13            }
14        }
15    }
16 }
```

为了找到边，我们分四个阶段遍历专辑。

1. 在①处，将每张专辑作为连接的潜在源进行循环。
2. 对于源专辑，在②处循环遍历所有音乐家。
3. 对于每个音乐家，在③处循环遍历所有剩余的专辑作为连接的潜在目标。
4. 对于每个目标专辑，在④处循环遍历所有音乐家，寻找匹配。

最后一步我们使用了JavaScript数组的`.some()`方法。该方法接受一个函数作为参数，如果该函数对数组中的任何元素返回`true`，则返回`true`。

我们需要在刷新图表之前插入这段代码。完成后，我们将得到一个相互连接的专辑圆形排列，如图4-7所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_149_0.png)

*图4-7：* Sigma随后可以使用线条连接图节点来表示边。

同样，你可以平移和缩放图表以聚焦于不同的部分。

### 第五步：自动化布局

到目前为止，我们手动将图中的节点放置在了圆形排列中。这不是一个糟糕的方法，但它可能使某些连接难以辨认。如果能让库计算出比简单圆形更优的布局，那就更好了。这正是我们现在要做的。

这种方法背后的数学原理被称为*力导向图布局*。简而言之，该算法通过将图的节点和边视为受重力和电磁力等真实物理力作用的物体来进行。它模拟这些力的效果，推动和拉动节点到图上的新位置。

底层算法可能很复杂，但Sigma使其易于使用。首先，我们必须将可选的`forceAtlas2`插件添加到Sigma库中。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="graph"></div>
    <script src="js/sigma.min.js"></script>
    <script src="js/sigma.layout.forceAtlas2.min.js"></script>
  </body>
</html>
```

Mathieu Jacomy和Tommaso Venturini开发了该插件使用的特定力导向算法；他们在2011年的论文"ForceAtlas2, A Graph Layout Algorithm for Handy Network Visualization"（http://webatlas.fr/itempshare/ForceAtlas2_Paper.pdf）中记录了这个被称为ForceAtlas2的算法。虽然我们不必理解算法的数学细节，但了解如何使用其参数确实派得上用场。对于大多数使用该插件的可视化来说，有三个参数最为重要：

- **gravity** 该参数决定了算法试图将孤立节点保持在屏幕边缘以内的强度。没有任何重力时，作用于孤立节点的唯一力将是将它们从其他节点排斥开的力；不受阻碍，这种力会将节点完全推出屏幕。由于我们的数据包含几个孤立节点，我们希望将这个值设置得相对较高，以将这些节点保留在屏幕上。

- **scalingRatio** 该参数决定了节点相互排斥的强度。较小的值会使连接的节点更靠近，而较大的值会使所有节点相互远离。

- **slowDown** 该参数降低了节点对来自邻居的排斥力的敏感度。降低敏感度（通过增加这个值）可以帮助减少当节点面临来自多个邻居的 competing 力时可能产生的不稳定性。在我们的数据中，存在许多连接会使节点相互靠近，并与将它们拉开的力产生竞争。为了抑制否则可能发生的剧烈振荡，我们也会将这个值设置得相对较高。

确定这些参数最佳取值的方法是对实际数据进行实验。我们针对该数据集确定的取值如下所示。

```
s.startForceAtlas2({gravity:100,scalingRatio:70,slowDown:100});
setTimeout(function() { s.stopForceAtlas2(); }, 10000);
```

现在，当我们准备显示图表时，不再只是简单地刷新它，而是启动力导向算法，该算法在执行模拟的过程中会定期刷新显示。我们还需要在算法运行一段时间后将其停止。在我们的例子中，10秒（10000毫秒）的时间绰绰有余。

结果，我们的专辑一开始处于最初的圆形布局，但很快会移动到更容易识别连接关系的位置。一些热门专辑紧密相连，表明它们有很多共同的音乐人。然而，少数专辑仍然孤立，它们的音乐人仅在列表中出现一次。

如图 4-8 所示，节点的标签仍然会相互遮挡；我们将在下一步解决这个问题。然而，重要的是，现在更容易识别连接关系较多的专辑了。代表这些专辑的节点已经迁移到图表的中心，并且它们与其他节点有大量链接。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_151_0.png)

**图 4-8：** 力导向自动定位图表节点。

### 第 6 步：添加交互性

为了防止标签相互干扰，我们可以为图表添加一些交互功能。默认情况下，我们将完全隐藏标签，让用户有机会不受干扰地欣赏图表的结构。然后，我们允许他们点击单个节点以显示专辑标题及其连接关系。

```
for (var idx=0; idx<albums.length; idx++) {
    var theta = idx*2*Math.PI / albums.length;
    s.graph.addNode({
        id: ""+idx,   // 注意：'id' 必须是字符串
        label: "",
        album: albums[idx].album,
        x: radius*Math.sin(theta),
        y: radius*Math.cos(theta),
        size: 1
    });
}
```

为了抑制初始标签的显示，我们修改①处的初始化代码，使节点具有空白标签。不过，我们在②处保存了对专辑标题的引用。

现在我们需要一个函数来响应节点元素上的点击操作。Sigma 库通过其接口完全支持这种功能。我们只需绑定到 clickNode 事件即可。

```
s.bind("clickNode", function(ev) {
    var nodeIdx = ev.data.node.id;
    // 代码继续...
});
```

在该函数中，ev.data.node.id 属性为我们提供了用户点击的节点的索引。完整的节点集合可从 s.graph.nodes() 返回的数组中获得。由于我们希望显示被点击节点的标签（但不显示其他节点），我们可以遍历整个数组。在每次迭代中，我们将 label 属性设置为空字符串（以隐藏它）或设置为 album 属性（以显示它）。

```
s.bind("clickNode", function(ev) {
    var nodeIdx = ev.data.node.id;
    var nodes = s.graph.nodes();
    nodes.forEach(function(node) {
        if (nodes[nodeIdx] === node) {
            node.label = node.album;
        } else {
            node.label = "";
        }
    });
});
```

既然用户有了显示专辑标题的方法，让我们再给他们一个隐藏它的方法。在①处添加一小段代码，就足以让用户通过后续点击来切换专辑的显示。

```
if (nodes[nodeIdx] === node && node.label !== node.album) {
```

既然我们正在让图表响应点击，我们也可以借此机会高亮显示被点击节点的连接关系。我们通过改变它们的颜色来实现这一点。正如 s.graph.nodes() 返回图表节点的数组一样，s.graph.edges() 返回边的数组。每个边对象都包含 target 和 source 属性，这些属性保存相关节点的索引。

```
s.graph.edges().forEach(function(edge) {
    if ((nodes[nodeIdx].label === nodes[nodeIdx].album) &&
        ((edge.target === nodeIdx) || (edge.source === nodeIdx))) {
        edge.color = "blue";
    } else {
        edge.color = "black";
    }
});
```

在这里，我们扫描所有图表的边，查看它们是否连接到被点击的节点。如果边确实连接到该节点，我们在②处将其颜色改为非默认值。否则，我们在③处将其颜色恢复为默认值。你可以看到，我们使用与①处切换节点标签相同的方法来切换连续点击时的边颜色。

现在我们已经更改了图表属性，必须告诉 Sigma 重新绘制它。这很简单，只需调用 s.refresh() 即可。

```
s.refresh();
```

现在我们在图 4-9 中拥有了一个完全交互式的网络图。

## 用词云揭示语言模式

数据可视化并不总是聚焦于数字。有时，可视化的数据以单词为中心，而词云通常是呈现这类数据的有效方式。词云可以将任何数量与单词列表关联起来；最常见的数量是相对频率。我们将在下一个示例中创建的这种词云，可以揭示哪些单词常见，哪些单词罕见。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_154_0.png)

**图 4-9：** 交互式图表让用户有机会高亮显示特定节点。

为了创建这个可视化，我们将依赖 wordcloud2 库（http://timdream.org/wordcloud2.js），它是作者 Tim Dream 的 HTML5 Word Cloud 项目（http://timc.idv.tw/wordcloud/）的衍生作品。

> **注意：** 与我们研究过的一些较高级的库一样，wordcloud2 在旧版 Web 浏览器（如 IE8 及更早版本）中表现不佳。由于 wordcloud2 本身就需要现代浏览器，因此在本示例中我们不必担心与旧版浏览器的兼容性。这也让我们可以自由使用一些其他现代 JavaScript 功能。

### 第 1 步：包含所需的库

wordcloud2 库不依赖任何其他 JavaScript 库，因此我们不需要添加其他脚本。然而，它无法在常见的 CDN 上找到，所以我们必须将文件放在自己的服务器上提供。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <script src="js/wordcloud2.js"></script>
  </body>
</html>
```

为了使示例专注于可视化，我们将使用一个不需要特殊准备的单词列表。然而，如果您处理的是自然语言（口语或书面语），您可能需要对文本进行处理，以识别同一单词的不同形式。例如，您可能希望将 *hold*、*holds* 和 *held* 计为 *hold* 的三个实例，而不是三个独立的单词。这种处理显然在很大程度上取决于具体的语言。不过，如果您使用英语和中文，那么 wordcloud2 的同一位开发者还发布了 WordFreq JavaScript 库（http://timdream.org/wordfreq/），它可以执行此类分析。

### 第 2 步：准备数据

在本示例中，我们将查看用户在热门网站 Stack Overflow（http://stackoverflow.com/）上为问题关联的不同标签。该网站允许用户提出编程问题，由社区尝试解答。标签提供了一种方便的方式来分类问题，使用户可以浏览与同一主题相关的其他帖子。通过构建词云（或许更好地称为*标签云*），我们可以快速展示不同编程主题的相对流行程度。

如果您想将此示例开发为真正的应用程序，可以使用该网站的 API 实时访问 Stack Overflow 数据。不过，对于我们的示例，我们将使用静态快照。数据如下所示：

```
var tags = [
    ["c#", 601251],
    ["java", 585413],
    ["javascript", 557407],
    ["php", 534590],
    ["android", 466436],
    ["jquery", 438303],
    ["python", 274216],
    ["c++", 269570],
    ["html", 259946],
    // 数据集继续...
```

在这个数据集中，标签列表是一个数组，而列表中的每个标签也是一个数组。这些内部数组的第一个元素是单词本身，第二个元素是该单词的计数。您可以在本书的源代码（http://jsDataV.is/source/）中查看完整列表。



wordcloud2 所需的格式与我们现有数据的布局非常相似，只是在每个单词数组中，第二个值需要指定该单词的绘制尺寸。例如，数组元素 `["javascript", 56]` 会告诉 wordcloud2 以 56 像素的高度绘制 `javascript`。当然，我们的数据并非以像素尺寸设置的。`javascript` 的数据值是 557407，而一个 557,407 像素高的单词甚至连广告牌都放不下。因此，我们必须将计数值转换为绘制尺寸。这种转换的具体算法取决于可视化的尺寸和原始值。在这种情况下，一种简单有效的方法是将计数值除以 10,000 并四舍五入到最接近的整数。

```javascript
var list = tags.map(function(word) {
    return [word[0], Math.round(word[1]/10000)];
});
```

在第 2 章中，我们了解了 jQuery 的 `.map()` 函数如何轻松处理数组中的所有元素。事实上，现代浏览器内置了相同的功能，因此这里我们使用了原生版本的 `.map()`，无需 jQuery。（这个原生版本不像 jQuery 那样能在旧版浏览器中运行，但本例中我们不必担心这一点。）

这段代码执行后，我们的 `list` 变量将包含以下内容：

```javascript
[
    ["c#", 60],
    ["java", 59],
    ["javascript", 56],
    ["php", 53],
    ["android", 47],
    ["jquery", 44],
    ["python", 27],
    ["c++", 27],
    ["html", 26],
    // 数据集还在继续...
]
```

### 第 3 步：添加所需的标记

wordcloud2 库可以使用 HTML `<canvas>` 接口或纯 HTML 来构建图形。正如我们在许多图表库中看到的那样，`<canvas>` 是创建图形元素的便捷接口。然而，对于词云来说，使用 `<canvas>` 并没有太多优势。另一方面，原生 HTML 让我们可以使用所有标准的 HTML 工具（如 CSS 样式表或 JavaScript 事件处理）。这就是我们在本例中将采用的方法。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="cloud" style="position:relative;"></div>
    <script src="js/wordcloud2.js"></script>
  </body>
</html>
```

使用原生 HTML 时，我们需要确保容器元素设置了 `position: relative` 样式，因为 wordcloud2 依赖该样式将单词放置在词云中的正确位置。你可以看到我们在 ❶ 处以行内方式设置了该样式。

### 第 4 步：创建一个简单的词云

有了这些准备工作，创建一个简单的词云就变得非常简单。我们调用 wordcloud2 库，告诉它在哪个 HTML 元素中绘制词云，以及词云数据的单词列表。

```javascript
WordCloud(document.getElementById("cloud"), {list: list});
```

即使只使用默认值，wordcloud2 也能创建出如图 4-10 所示的精美可视化效果。

wordcloud2 接口还提供了许多用于自定义可视化的选项。正如预期的那样，你可以设置颜色和字体，还可以更改词云的形状（甚至提供自定义极坐标方程）、旋转限制、内部网格大小以及许多其他功能。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_157_0.png)

**图 4-10**：词云可以展示一系列单词及其相对频率。

### 第 5 步：添加交互功能

如果你让 wordcloud2 使用 `<canvas>` 接口，它会提供几个回调钩子，你的代码可以利用这些钩子来响应用户交互。然而，使用原生 HTML 时，我们不仅限于 wordcloud2 提供的回调。为了演示，我们可以添加一个简单的交互功能来响应用户对词云中单词的点击。

首先，我们将鼠标悬停在词云单词上时将光标改为指针，让用户知道支持交互。

```css
#cloud span {
    cursor: pointer;
}
```

接下来，我们在标记中添加一个额外的元素，用于显示被点击单词的信息。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="cloud" style="position:relative;"></div>
    <div id="details"></div>
    <script src="js/wordcloud2.js"></script>
  </body>
</html>
```

这里我们在 ❶ 处添加了 id 为 details 的 `<div>`。然后我们定义一个函数，可以在用户点击词云时调用。

```javascript
var clicked = function(ev) {
  if (ev.target.nodeName === "SPAN") {
    // 点击的目标是一个 <span> 元素
  }
}
```

因为我们的函数会在词云上的任何点击（包括空白区域的点击）时被调用，所以它首先检查点击的目标是否真的是一个单词。单词包含在 `<span>` 元素中，因此我们可以通过查看点击目标的 `nodeName` 属性来验证。如 ❶ 所示，JavaScript 节点名称始终是大写的。

如果用户确实点击了一个单词，我们可以通过查看事件目标的 `textContent` 属性来找出是哪个单词。

```javascript
var clicked = function(ev) {
    if (ev.target.nodeName === "SPAN") {
        var tag = ev.target.textContent;
    }
}
```

在 ❶ 之后，变量 tag 将保存用户点击的单词。例如，如果用户点击了单词 javascript，那么 tag 变量的值将是 "javascript"。

由于我们希望在用户点击单词时显示该单词的总计数，因此需要在原始数据集中查找该单词。我们已经有了该单词的值，所以只需遍历数据集找到匹配项即可。如果我们使用 jQuery，`.grep()` 函数就能做到这一点。在本例中，我们坚持使用原生 JavaScript，因此需要在纯 JavaScript 中寻找等效的方法。不幸的是，虽然确实存在这样一个原生方法——`.find()`——但目前很少有浏览器（即使是现代浏览器）支持它。我们可以使用标准的 `for` 或 `forEach` 循环，但有一种替代方案被许多人认为比这种方法更好。它依赖于 `.some()` 方法，这是现代浏览器支持的一个数组方法。`.some()` 方法将数组的每个元素传递给一个自定义函数，并在该函数返回 true 时停止。以下是我们如何使用它在 tags 数组中找到被点击的标签。

```javascript
var clicked = function(ev) {
    if (ev.target.nodeName === "SPAN") {
        var tag = ev.target.textContent;
        var clickedTag;
        tags.some(function(el) {
            if (el[0] === tag) {
                clickedTag = el;
                return true;  // 这将终止 .some() 循环
            }
            return false;
        });
    }
}
```

作为 `.some()` 参数的函数从 ❶ 开始定义，到 ❹ 结束。它以参数 el 调用，el 是 tags 数组中元素的缩写。❷ 处的条件语句检查该元素的单词是否与被点击节点的文本内容匹配。如果匹配，该函数设置 clickedTag 变量并返回 true 以终止 `.some()` 循环。

如果被点击的单词与我们在 tags 数组中检查的元素不匹配，则传递给 `.some()` 的函数在 ❸ 处返回 false。当 `.some()` 看到返回值为 false 时，它会继续遍历数组。

我们可以使用 `.some()` 方法的返回值来确保在数组中找到了被点击的元素。当找到时，`.some()` 本身返回 true。

```javascript
var clicked = function(ev) {
    var details = "";
    if (ev.target.nodeName === "SPAN") {
        var tag = ev.target.textContent,
            clickedTag;
        if (tags.some(function(el) {
            if (el[0] === tag) {
                clickedTag = el;
                return true;
            }
            return false;
        })) {
            details = "There were " + clickedTag[1] +
                      " Stack Overflow questions tagged \"" + tag + "\"";
        }
    }
    document.getElementById("details").innerText = details;
}
```

在 ① 和 ② 处，我们用额外的信息更新了 details 变量。在 ③ 处，我们用这些详情更新了网页。最后，我们告诉浏览器在用户点击词云容器中的任何内容时调用我们的处理函数。

```javascript
document.getElementById("cloud").addEventListener("click", clicked)
```

有了这几行代码，我们的词云现在具有了交互功能，如图 4-11 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_160_0.png)

共有 557407 个 Stack Overflow 问题被标记为 "javascript"。

**图 4-11**：由于我们的词云由标准 HTML 元素组成，我们可以通过简单的 JavaScript 事件处理程序使其具有交互功能。



 ## 总结

在本章中，我们研究了几种不同的特殊用途可视化方案，以及一些可以帮助我们创建这些方案的 JavaScript 库。树图（Tree maps）非常适合在单个可视化图表中同时展示层级结构和维度。热力图（Heat maps）可以突出显示整个区域内变化的强度。网络图（Network graphs）揭示了对象之间的连接关系。而词云（Word clouds）则通过一种吸引人且简洁的可视化方式展示语言属性之间的相对关系。

# 5 展示时间轴

最引人入胜的可视化作品之所以成功，通常是因为它们讲述了一个故事；它们从数据中提取叙事，并将该叙事揭示给用户。正如任何叙事一样，时间是一个关键组成部分。如果数据仅由数字组成，标准的柱状图或折线图可以轻松显示其随时间演变的情况。然而，如果数据不是数值型的，标准图表可能就不起作用了。本章将探讨几种基于时间的替代可视化方案。

所有这些方案都基于时间轴的某种变体：一个线性维度代表时间，事件根据发生的时间被放置在该维度上。在所有示例中，我们将考虑同一套底层数据：威廉·莎士比亚剧作的可能年表（http://en.wikipedia.org/wiki/Chronology_of_Shakespeare%27s_plays）。

我们将研究三种将时间轴添加到网页的截然不同的方法。一种方案依赖于 JavaScript 库，其流程与本书中许多其他可视化方案类似。另外两种技术则提供了不同的视角。其中一种完全不使用可视化库，而是使用基础的 JavaScript、HTML 和 CSS 来构建时间轴，我们将分别演示在使用和不使用 jQuery 的情况下如何实现。最后一个示例展示了另一种极端情况，它依赖于一个来自外部网站的全功能 Web 组件。简而言之，我们将探讨以下内容：

- 如何使用库来创建时间轴
- 如何在不使用库的情况下，仅使用 JavaScript、HTML 和 CSS 创建时间轴
- 如何在网页中集成时间轴组件

### 使用库构建时间轴

首先，我们将使用 Chronoline.js 库（http://stoicloofah.github.io/chronoline.js/）来构建时间轴，它的工作方式与我们在本书中使用的大多数其他 JavaScript 库非常相似。你需要在页面中引入库，定义数据，然后由库来创建可视化图表。

### 第 1 步：引入所需的库

Chronoline.js 库本身依赖于其他几个库，我们需要将它们全部引入到页面中。

- jQuery (http://jquery.com/)
- qTip2 及其样式表 (http://qtip2.com/)
- Raphaël (http://raphaeljs.com/)

所有这些库都足够流行，足以让公共内容分发网络（CDN）提供支持，因此我们在接下来的标记中使用 CloudFlare 的 CDN。不过，我们需要使用自己的资源来托管 Chronoline.js 本身。该库还定义了自己的样式表。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
    <link rel="stylesheet" type="text/css"
      href="//cdnjs.cloudflare.com/ajax/libs/qtip2/2.2.0/jquery.qtip.css">
    <link rel="stylesheet" type="text/css"
      href="css/chronoline.css">
```

```
</head>
<body>
<div id="timeline"></div>
<script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.0.3/jquery.min.js"></script>
<script src="//cdnjs.cloudflare.com/ajax/libs/qtip2/2.2.0/jquery.qtip.min.js"></script>
<script src="//cdnjs.cloudflare.com/ajax/libs/raphael/2.1.2/raphael-min.js"></script>
<script src="js/chronoline.js"></script>
</body>
</html>
```

如 ❶ 所示，我们预留了一个 `<div>` 来存放时间轴。我们还将 JavaScript 库放在 `<body>` 元素的最后一部分，因为这样可以提供最佳的浏览器性能。

### 第 2 步：准备数据

时间轴的数据来自维基百科（http://en.wikipedia.org/wiki/Chronology_of_Shakespeare%27s_plays）。作为 JavaScript 对象，该数据的结构可能如下摘录所示：

```
[
  {
    "play": "The Two Gentlemen of Verona",
    "date": "1589-1591",
    "record": "Francis Meres...",
    "published": "First Folio (1623)",
    "performance": "adaptation by Benjamin Victor...",
    "evidence": "The play contains..."
  },
  {
    "play": "The Taming of the Shrew",
    "date": "1590-1594",
    "record": "possible version...",
    "published": "possible version...",
    "performance": "According to Philip Henslowe...",
    "evidence": "Kier Elam posits..."
  },
  {
    "play": "Henry VI, Part 2",
    "date": "1590-1591",
    "record": "version of the...",
    "published": "version of the...",
    "performance": "although it is known...",
    "evidence": "It is known..."
  },
  // Data set continues...
```

你可以在本书的源代码（http://jsDataV.is/source/）中查看完整的数据集。

在能够使用 Chronoline.js 之前，我们必须将原始数据转换为该库期望的格式。既然我们可以使用 jQuery，我们可以利用其 `.map()` 函数进行转换。（关于 `.map()` 的详细信息，请参阅第 55 页“选择图表内容”的第 7 步。）

```
var events = $.map(plays, function(play) {
    var event = {};
    event.title = play.play;
    if (play.date.indexOf("-") !== -1) {
        var daterange = play.date.split("-");
        event.dates = [new Date(daterange[0], 0, 1),
                       new Date(daterange[1], 11, 31)]
    } else {
        event.dates = [new Date(play.date, 0, 1), new Date(play.date, 11, 31)]
    }
    return event;
});
```

从我们的数据集可以看到，有些剧作的日期是单个年份，而有些则是一个年份范围（由破折号分隔的两个日期）。为了为 Chronoline.js 设置日期范围，我们在 ① 处检查是否存在破折号。如果存在，我们在该破折号处分割日期字符串，并在 ② 处设置一个跨年范围。否则，我们在 ③ 处将范围设置为单个年份。

*注意：请记住，**JavaScript Date** 对象的月份是从 0 而不是 1 开始计数的。*

### 第 3 步：绘制时间轴

要绘制时间轴，我们创建一个新的 Chronoline 对象，并将 HTML 容器元素、事件数据以及任何选项传递给它。HTML 容器元素应该是原生元素，而不是 jQuery 选择器。为了将选择器转换为原生元素，我们使用 `get()` 方法。在这种情况下，我们需要第一个元素，因此使用参数 0。

```
$(function() {
    var timeline = new Chronoline($("#timeline").get(0), events, {});
}
```

然而，如果我们尝试在数据中使用 Chronoline.js 的默认选项，结果会非常令人失望。（事实上，它难以阅读，目前不值得在此复现。）我们可以在接下来的步骤中通过一些额外的选项来修复这个问题。

### 第 4 步：为数据设置 Chronoline.js 选项

Chronoline.js 库拥有非常适合其原始应用场景的默认选项，但对于莎士比亚剧作的需求来说效果并不理想。在撰写本文时，Chronoline.js 关于选项的文档不多；要查看完整设置，通常需要检查源代码。不过，我们在这里将涵盖最重要的选项。

Chronoline.js 默认设置中最明显的问题之一是初始视图中显示的日期。Chronoline.js 默认从显示当前日期开始。由于我们的时间轴在 1613 年结束，用户必须向后滚动很长时间才能看到有意义的内容。我们可以通过为 Chronoline.js 指定一个不同的初始视图开始日期来更改此视图：

```
defaultStartDate: new Date(1589, 0, 1),
```

只要我们将时间轴设置为在莎士比亚生活的某个时间点附近开始，Chronoline.js 就不需要为当前日期添加特殊标记，因此我们使用这个简单的选项来告诉它不必这样做：

```
markToday: false,
```

下一个需要解决的主要问题是标签。默认情况下，Chronoline.js 尝试在时间轴上标记每一天。由于我们的事件跨越 24 年，我们不需要那么高的粒度。相反，我们可以告诉 Chronoline.js 仅标记年份。出于同样的原因，我们还需要更改刻度线。我们不需要每天的刻度，而只需要每个月的刻度。

为了更改这两个选项，我们向 Chronoline.js 提供一对待调用的函数。

```
hashInterval: function(date) {
    return date.getDate() === 1;
},
labelInterval: function(date) {
    return date.getMonth() === 0 && date.getDate() === 1;
},
```

Chronoline.js 会向这些函数中的每一个传递一个日期对象，函数根据该日期是否值得标记刻度线或标签返回 `true` 或 `false`。对于刻度线，我们仅在每月的第一个自然日返回 `true`。对于标签，我们仅在 1 月 1 日返回 `true`。

默认情况下，Chronoline.js 会尝试为每个标签显示完整日期。由于我们只想标记每个年份，我们将标签格式更改为仅显示年份。格式规范的细节基于标准 C++ 库 (http://www.cplusplus.com/reference/ctime/strftime/)。

```
labelFormat: "%Y",
```

对于标签的最后调整，我们删除了 Chronoline.js 默认添加的“子标签（sublabels）”和“次子标签（sub-sublabels）”。在我们的案例中，这些标签没有任何价值。



我们还想更改 Chronoline.js 在时间轴中显示的时间跨度。对于我们这些数据来说，一次显示五年的跨度似乎比较合适。

```
subLabel: null,
subSubLabel: null,
```

```
visibleSpan: DAY_IN_MILLISECONDS * 366 * 5,
```

注意，变量 `DAY_IN_MILLISECONDS` 是由 Chronoline.js 自身定义的。我们可以在这个或任何其他选项设置中自由使用它。

现在我们可以处理时间轴的滚动问题了。Chronoline.js 通常每次点击将时间轴前进一天。这对于我们的用户来说会导致相当繁琐的滚动。我们要让 Chronoline.js 前进一整年，而不是采用默认行为。与标签一样，我们通过向 Chronoline.js 提供一个函数来更改这一行为。该函数接收一个日期对象作为参数，并应返回一个新的日期对象，Chronoline.js 将滚动到该对象。在我们的例子中，我们只需对年份值进行加减一的操作。

```
scrollLeft: function(date) {
    return new Date(date.getFullYear() - 1, date.getMonth(), date.getDate());
},
scrollRight: function(date) {
    return new Date(date.getFullYear() + 1, date.getMonth(), date.getDate());
},
```

最后几个调整用于优化 Chronoline.js 的外观和行为。在时间轴的开始之前和结束之后添加一些额外的空间（在我们的例子中是三个月），给数据留出一点余地。

```
timelinePadding: DAY_IN_MILLISECONDS * 366 / 4,
```

我们还可以让滚动动画流畅地进行，而不是跳跃，允许用户向右或向左拖动时间轴，并改进默认的浏览器工具提示。

```
animated: true,
draggable: true,
tooltips: true,
```

对于最后的微调，我们可以更改时间轴的外观。要更改事件的颜色和大小，我们使用以下选项：

```
eventAttrs: { // 事件条形和圆形的属性
    fill: "#ffa44f",
    stroke: "#ffa44f",
    "stroke-width": 1
},
eventHeight: 10,
```

要更改滚动按钮的颜色，我们必须修改 chronoline.css 样式表。需要更改的属性是 background-color。

```
.chronoline-left:hover,
.chronoline-right:hover {
    opacity: 1;
    filter: alpha(opacity=100);
    background-color: #97aceb;
}
```

经过这些更改，我们终于得到了莎士比亚戏剧的时间轴，如图 5-1 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_168_0.png)

**图 5-1：** Chronoline.js 库创建了一个简单、交互式的时间轴。

最终的时间轴看起来相当不错，但该库的局限性使其难以进一步定制和增强。接下来，我们将从零开始构建一个新的时间轴，不使用该库，这样我们就能完全掌控。

## 使用 JavaScript 构建时间轴

如果你按照上一节的示例操作，可能对结果并不完全满意。我们确实得到了一个准确的莎士比亚戏剧时间轴，但最终的视觉效果可能并没有传达出你想要的信息。例如，除非用户将鼠标悬停在图表的相应部分，否则时间轴不会显示戏剧的名称。也许我们更希望在时间轴上始终显示戏剧的标题。这类问题就是第三方库的局限性所在。Chronoline.js 的作者认为没有必要显示标题，因此没有提供这个选项。而且，除非我们愿意承担修改库源代码这一可能相当艰巨的任务，否则我们无法让该库完全按照我们的意愿工作。

幸运的是，尤其是在时间轴的情况下，我们可以采取完全不同的方法。我们可以完全不使用任何第三方库来创建可视化效果，这将使我们对结果有完全的控制。时间轴特别适合这种技术，因为它们只需要文本和样式就可以创建。所需的无非是对 HTML 和 CSS 的基本理解，以及足够的 JavaScript 来设置事物并可能提供简单的交互。

这正是我们在本示例中要做的。我们从与之前相同的数据集开始。然而，我们不是将这些数据输入到第三方库中，而是使用普通的 JavaScript（可选地加上一点 jQuery）来构建数据的纯 HTML 表示。然后我们将使用 CSS 来设置时间轴的外观。

### 步骤 1：准备 HTML 骨架

由于不需要任何库，我们时间轴的 HTML 页面非常简单。我们只需要一个带有唯一 id 属性的 `<div>` 容器。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="timeline"></div>
  </body>
</html>
```

### 步骤 2：开始 JavaScript 执行

浏览器加载完我们的页面后，我们就可以开始处理数据了。和之前一样，我们将以 JavaScript 数组的形式格式化数据。你可以在本书的源代码中查看完整的数据集（http://jsDataVis/source/）。

```
window.onload = function () {
  var plays = [
    {
      "play": "The Two Gentlemen of Verona",
      "date": "1589-1591",
      "record": "Francis Meres'...",
      "published": "First Folio (1623)",
      "performance": "adaptation by Benjamin Victor...",
      "evidence": "The play contains..."
    }, {
      "play": "The Taming of the Shrew",
      "date": "1590-1594",
      "record": "possible version...",
      "published": "possible version...",
      "performance": "According to Philip Henslowe...",
      "evidence": "Kier Elam posits..."
    }, {
      "play": "Henry VI, Part 2",
      "date": "1590-1591",
      "record": "version of the...",
      "published": "version of the...",
      "performance": "although it is known...",
      "evidence": "It is known..."
    },
```

```
// 数据集继续...
}
```

### 步骤 3：用语义化 HTML 创建时间轴

要在 HTML 中创建时间轴，我们首先需要决定如何表示它。如果你习惯于使用任意的 `<div>` 和 `<span>` 元素，你可能会认为这也是这里的最佳方法。然而，在直接跳到这些通用元素之前，我们应该考虑其他更能准确传达内容的 HTML 结构。更紧密地反映底层内容含义的 HTML 被称为*语义化标记*，它通常比通用的 `<div>` 和 `<span>` 标签更受青睐。语义化标记向计算机（如搜索引擎和供视障用户使用的屏幕阅读器）揭示你内容的含义，它可以提高你网站的搜索排名和可访问性。如果我们从语义化标记的角度思考时间轴，很容易看出时间轴实际上只是一个列表。事实上，它是一个具有特定顺序的列表。因此，我们应该使用有序列表（`<ol>`）元素来构建我们的 HTML 时间轴。在创建 `<ol>` 的同时，我们还可以为其指定一个类名，以便后续添加 CSS 样式规则。

```
var container = document.getElementById("timeline");
var list = document.createElement("ol");
list.className="timeline";
container.appendChild(list);
```

接下来，我们可以遍历这些戏剧，为每一部创建一个单独的列表项 `<li>`。目前，我们只插入日期和标题作为文本。

```
plays.forEach(function(play) {
    var listItem = document.createElement("li");
    listItem.textContent = play.date + ": " + play.play;
    list.appendChild(listItem);
})
```

图 5-2 显示了结果列表的一个截断版本。它可能看起来还不太像（目前如此），但它包含了基本的数据和结构。

1. 1589-1591: The Two Gentlemen of Verona
2. 1590-1594: The Taming of the Shrew
3. 1590-1591: Henry VI, Part 2
4. 1591: Henry VI, Part 3
5. 1591: Henry VI, Part 1

**图 5-2：** 一个纯 HTML 时间轴可以从一个简单的有序列表开始。

如果你查看该列表背后的结果 HTML，它非常简单：

```
<ol class="timeline">
    <li>1589-1591: The Two Gentlemen of Verona</li>
    <li>1590-1594: The Taming of the Shrew</li>
    <li>1590-1591: Henry VI, Part 2</li>
    <li>1591: Henry VI, Part 3</li>
    <li>1591: Henry VI, Part 1</li>
</ol>
```

本着语义化 HTML 的精神，我们应该停下来考虑是否可以改进该标记。由于日期在我们的列表项中首先出现，让我们考虑一下戏剧的日期或日期范围。尽管这一决定存在一些争议，但 HTML5 已经定义了对 `<time>` 元素的支持，用于包含日期和时间。使用该元素作为包装器将使我们的日期更具语义性。每个列表项的第二部分是戏剧的标题。碰巧的是，HTML5 的 `<cite>` 元素非常适合该内容。引用当前标准（http://html.spec.whatwg.org）：

> `<cite>` 元素代表作品的标题（例如，一本书、一部戏剧，[*强调添加*]，… 等）。这可以是正在被引用或详细参考的作品（即引文），也可以是顺便提及的作品。

要将这些元素添加到我们的代码中，我们必须区分单一年份的日期和日期范围。在数据中查找破折号（-）可以告诉我们属于哪一种。

```
plays.forEach(function(play) {
    var listItem = document.createElement("li");
    if (play.date.indexOf("-") !== -1) {
        var dates = play.date.split("-");
        var time = document.createElement("time");
        time.textContent = dates[0];
        listItem.appendChild(time);
        time = document.createElement("time");
        time.textContent = dates[1];
        listItem.appendChild(time);
    } else {
        var time = document.createElement("time");
        time.textContent = play.date;
        listItem.appendChild(time);
    }
    var cite = document.createElement("cite");
    cite.textContent = play.play;
    listItem.appendChild(cite);
    list.appendChild(listItem);
})
```

注意我们如何处理日期范围（① 到 ②）。由于范围有开始和结束时间，我们创建了两个 `<time>` 元素。在这一点上，我们不需要在日期之间添加任何标点符号。



由于我们不再包含标点符号，生成的输出（如图5-3所示）可能看起来比之前稍微差一点。不过别担心，我们很快会解决这个问题。

1. 1589–1591 《维洛那二绅士》
2. 1590–1594 《驯悍记》
3. 1590–1591 《亨利六世（下篇）》
4. 1591 《亨利六世（中篇）》
5. 1591 《亨利六世（上篇）》

**图 5-3：** *语义化标记简化了所需的HTML，但可能需要特殊的样式设置。*

显著改善的是底层的HTML。标记清晰地识别了它所包含内容的类型：一个日期和引用的有序列表。

```html
<ol class="timeline">
    <li><time>1589</time><time>1591</time><cite>The Two Gentlemen of Verona</cite></li>
    <li><time>1590</time><time>1594</time><cite>The Taming of the Shrew</cite></li>
    <li><time>1590</time><time>1591</time><cite>Henry VI, Part 2</cite></li>
    <li><time>1591</time><cite>Henry VI, Part 3</cite></li>
    <li><time>1591</time><cite>Henry VI, Part 1</cite></li>
</ol>
```

### 步骤 4：包含支持性内容

当我们使用 Chronoline.js 库创建时间轴时，我们无法包含来自维基百科的支持性内容，因为该库不提供此选项。然而，在这个例子中，我们可以完全控制内容，因此让我们将这些信息包含在我们的数据中。对于大多数戏剧，我们的数据包括其首次官方记录、首次出版、首次演出以及证据讨论。这类内容与HTML的*描述列表*（`<dl>`）非常匹配，因此我们将这样将其添加到页面中。它可以跟在戏剧标题的`<cite>`之后。

```javascript
plays.forEach(function(play) {
    // 附加代码...
    listItem.appendChild(cite);
    var descList = document.createElement("dl");
    // 在此处向列表添加术语
    listItem.appendChild(descList);
    list.appendChild(listItem);
})
```

我们可以定义一个映射数组来帮助向每部戏剧添加各个术语。该数组将我们数据集中的属性名映射到我们想在内容中使用的标签。

```javascript
var descTerms = [
    { key: "record",     label: "首次官方记录"},
    { key: "published",  label: "首次出版"},
    { key: "performance", label: "首次有记录的演出"},
    { key: "evidence",   label: "证据"},
];
```

使用该数组，我们可以快速地将描述添加到我们的内容中。我们使用`.forEach()`遍历该数组。

```javascript
plays.forEach(function(play) {
    // 附加代码...
    listItem.appendChild(cite);
    var descList = document.createElement("dl");
    descTerms.forEach(function(term) {
        if (play[term.key]) {
            var descTerm = document.createElement("dt");
            descTerm.textContent = term.label;
            descList.appendChild(descTerm);
            var descElem = document.createElement("dd");
            descElem.textContent = play[term.key];
            descList.appendChild(descElem);
        }
    });
    listItem.appendChild(descList);
    list.appendChild(listItem)
})
```

在每次迭代中，我们确保数据在创建描述项之前具有内容(1)。一个描述项包含在一个`<dt>`标签中的被描述术语和一个`<dd>`标签中的描述本身。

我们的时间轴在视觉吸引力上仍然有所欠缺，但它拥有更丰富的内容，如图5-4所示。事实上，即使没有任何样式，它仍然能够很好地传达基本数据。

以下是生成的标记（为简洁起见，已截断）：

```html
<ol class="timeline">
    <li>
        <time>1589</time><time>1591</time>
        <cite>The Two Gentlemen of Verona</cite>
        <dl>
            <dt>First official record</dt><dd>Francis Meres'...</dd>
            <dt>First published</dt><dd>First Folio (1623)</dd>
            <dt>First recorded performance</dt><dd>adaptation by...</dd>
            <dt>Evidence</dt><dd>The play contains...</dd>
        </dl>
    </li>
    <li>
        <time>1590</time><time>1594</time><cite>The Taming of the Shrew</cite>
        <dl>
```

```html
            <dt>First official record</dt><dd>possible version...</dd>
            <dt>First published</dt><dd>possible version...</dd>
            <dt>First recorded performance</dt><dd>According to Philip...</dd>
            <dt>Evidence</dt><ddToolbox...<dd>Kier Elam posits...</dd>
        </dl>
    </li>
</ol>
```

1. 1589–1591：《维洛那二绅士》

| | |
|---|---|
| 首次官方记录 | 弗朗西斯·梅尔斯的《智慧之林》（1598年）；被称为“维洛那绅士” |
| 首次出版 | 第一开本（1623年） |
| 首次有记录的演出 | 本杰明·维克多改编，于1762年在特鲁里街皇家剧院上演。已知最早的纯莎士比亚文本演出是1784年在皇家歌剧院上演，但由于《智慧之林》中提到了该剧，我们知道它在莎士比亚时代肯定上演过。 |
| 证据 | 该剧包含一些似乎借鉴了约翰·利利的《迈达斯》（1589年）的段落，这意味着它不可能早于1589年写成。此外，斯坦利·威尔斯认为，那些涉及四个以上角色的场景，“透露出一种暗示缺乏经验的技术不确定性。”因此，该剧被认为是莎士比亚抵达伦敦后创作的首批戏剧之一（罗杰·沃伦遵循E.A.J. 霍尼格曼的观点，认为他可能在抵达之前就写好了），因此他缺乏戏剧经验。这使得创作日期最可能是在1589年至1591年之间，到那时已知他正在创作亨利六世系列剧 |

**图 5-4：** *HTML使得向列表添加额外内容变得容易。*

### 步骤 5：可选地利用 jQuery

到目前为止，我们的代码只使用了纯 JavaScript。如果您在网页中使用 jQuery，可以利用一些 jQuery 功能来稍微缩短代码。如果您的网页尚未使用 jQuery，本步骤中的轻微改进并不足以证明添加它的必要性，但如果您想看一个更简洁的版本，请查看本书源代码中的替代方案。

### 步骤 6：使用 CSS 修复时间轴问题

现在我们已经用 HTML 构建了时间轴的内容，是时候定义决定其外观的样式了。在整个示例中，我们将关注样式的功能方面，而非纯视觉元素如字体和颜色，因为您可能希望这些视觉样式能特定于您自己的网站。

第一步很简单。我们想去除浏览器通常添加到有序列表项的编号（1，2，3 ...）。一条简单的规则就可以将它们从我们的项目时间轴中移除：通过将 `list-style-type` 设置为 `none`，我们告诉浏览器不要为我们的列表项添加任何特殊字符。

```css
.timeline li {
    list-style-type: none;
}
```

我们还可以使用 CSS 规则为我们的语义化 HTML 添加一些标点符号。首先我们寻找两个 `<time>` 元素紧挨着出现的位置，同时跳过孤立的 `<time>` 标签。

```css
.timeline li > time + time:before {
    content: "-";
}
```

找到 `<time>` 对的技巧是 CSS 相邻兄弟选择器 `+`。带有 `time + time` 的规则指定一个紧接在另一个 `<time>` 元素之后的 `<time>` 元素。为了添加标点符号，我们使用 `:before` 伪选择器来指定我们希望在这个第二个 `<time>` 标签之前发生什么，并设置 `content` 属性来指示我们希望插入的内容。

如果您以前在 CSS 规则中没见过 `>`，它是*直接后代选择器*。在这个例子中，它意味着 `<time>` 元素必须是 `<li>` 元素的直接子元素。我们使用这个选择器是为了避免我们的规则意外地应用于可能嵌套在列表项内容更深层次中的其他 `<time>` 元素。

为了完成标点符号，让我们在每个列表项中最后一个 `<time>` 元素之后添加一个冒号和空格。

```css
.timeline li > time:last-of-type:after {
    content: ": ";
}
```

我们为这条规则使用了两个伪选择器。`:last-of-type` 选择器定位列表项中的最后一个 `<time>` 元素。如果只有一个，那就是第一个 `<time>`；如果两个都存在，那就是第二个 `<time>`。然后我们添加 `:after` 伪选择器，在该 `<time>` 元素之后插入内容。

通过这些更改，我们已经清理了时间轴中所有明显的问题（见图5-5）。

**1589–1591：《维洛那二绅士》**

| 首次官方记录 | 弗朗西斯·梅尔斯的... |
| 首次出版 | 第一开本（1623年） |
| 首次有记录的演出 | 改编自... |
| 证据 | 该剧包含... |

**1590–1594：《驯悍记》**

| 首次官方记录 | 可能的版本... |
| 首次出版 | 可能的版本... |
| 首次有记录的演出 | 根据菲利普... |
| 证据 | 基尔·伊拉姆认为... |

**图 5-5：** *CSS 样式使时间轴更易于阅读，而无需更改标记。*

现在我们可以为可视化增添一点风采了。



### 第 7 步：添加样式，从视觉上构建时间轴结构

下一组 CSS 样式将改善时间轴的视觉结构。其中首要的改进是让时间轴看起来更像——嗯，一条线。为此，我们可以在 `<li>` 元素的左侧添加边框。同时，我们还要确保这些 `<li>` 元素没有任何外边距，因为外边距会在边框中引入间隙，破坏线条的连续性。

```css
.timeline li {
    border-left: 2px solid black;
}
.timeline dl,
.timeline li {
    margin: 0;
}
```

这些样式在我们的整个时间轴左侧添加了一条漂亮的垂直线。现在我们有了这条线，就可以将日期移到它的左侧。这个位移需要为父级 `<li>` 以及 `<time>` 元素设置规则。对于父级 `<li>` 元素，我们希望它们的定位方式指定为相对定位。

```css
.timeline li {
    position: relative;
}
```

单独来看，这条规则实际上并不会改变我们的时间轴。然而，它为任何作为 `<li>` 子元素的元素建立了一个*定位上下文*。这些子元素包括我们想要移动的 `<time>` 元素。将 `<li>` 设置为 `position: relative` 后，我们现在可以将 `<time>` 子元素设置为 `position: absolute`。这条规则让我们能够精确指定浏览器应该将时间元素放置在哪里，*相对于*父级 `<li>` 而言。我们要将所有 `<time>` 元素向左移动，并且要将第二个 `<time>` 元素向下移动。

```css
.timeline li > time {
    position: absolute;
    left: -3.5em;
}
.timeline li > time + time {
    top: 1em;
    left: -3.85em;
}
```

在前面的代码中，第一个选择器同时针对我们的两个 `<time>` 标签，而第二个选择器使用了之前描述的相同 `time + time` 技巧，只针对两个 `<time>` 标签中的第二个。

通过使用 *em* 单位而不是 px（像素）单位来进行这次位移，我们将位移定义为相对于当前字体大小，无论它具体是多少。这使我们可以自由更改字体大小，而无需返回去调整任何像素定位。

位置位移的具体数值可能需要根据具体字体进行调整，但一般来说，我们使用负的 left 值将内容进一步向左移动，使其超出正常显示位置，并使用正的 top 值将内容向下移动。

将日期移到垂直线左侧后，我们还想将主要内容稍微向右移动，以免它挤在线上。`padding-left` 属性负责处理这一点。而在调整左内边距的同时，我们也可以为底部添加一些内边距，以便将每个剧目彼此分开。

```css
.timeline li {
    padding-left: 1em;
    padding-bottom: 1em;
}
```

当日期和主要内容分别位于垂直线两侧时，我们就不再需要在日期后面添加任何标点符号了，因此我们将移除在最后一个 `<time>` 元素后添加冒号的样式。

```css
.timeline li > time:last-of-type:after {
    content: ": ";
}
```

我们能够进行这项更改的事实，凸显了最初使用 CSS 添加冒号的原因之一。如果我们把标点符号显式地包含在标记中（例如，在 JavaScript 代码中生成它），那么我们的标记将与我们的样式更加紧密耦合。如果样式修改改变了冒号是否合适，我们就必须返回去修改 JavaScript 代码。然而，采用我们这里使用的方法，样式和标记就更加独立了。任何样式更改都隔离在我们的 CSS 规则中；无需修改 JavaScript。

为了进一步改善视觉样式，我们还可以对时间轴进行一些其他更改。我们可以增大每个剧目标题的字体大小，使该信息更加醒目。同时，我们还可以在标题下方添加一些额外的间距，并将描述列表稍微缩进一点。

```css
.timeline li > cite {
    font-size: 1.5em;
    line-height: 1em;
    padding-bottom: 0.5em;
}
.timeline dl {
    padding-left: 1.5em;
}
```

最后来一点润色，让我们在垂直线上添加一个圆点来标记每个剧目，并将标题与日期更紧密地联系起来。我们使用一个较大的圆点（比正常大小大几倍），并将其直接定位在直方。

```css
.timeline li > time:first-of-type:after {
    content: "\2022";
    font-size: 3em;
    line-height: 0.4em;
    position: absolute;
    right: -0.65em;
    top: 0.1em;
}
```

如你所见，表示圆点的 Unicode 字符可以表示为 "\2022"。精确的位置值将取决于具体字体，但反复试验可以完善调整。现在我们的时间轴开始看起来像一个真正的时间轴了（如图 5-6 所示）。在你自己的页面中，你可以添加额外的样式来定义字体、颜色等，但即使没有这些装饰，可视化效果也是有效的。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_178_0.png)

**图 5-6：** *额外的样式澄清了时间轴元素的结构。*

### 第 8 步：添加交互性

完整展示莎士比亚全部 40 部剧作的详细信息，对于时间轴的首次视图来说可能有点令人不知所措。如果可视化效果一开始只显示剧目标题，但让用户通过交互来显示更多细节，效果会更好。因为我们自己构建这个可视化效果，所以拥有实现这一目标所需的所有控制权。

首先，我们将设置一些额外的样式。有多种方式可以用 CSS 隐藏剧目详细信息，最明显的是 `display:none` 属性。不过，正如我们将在后面看到的，对于我们的时间轴来说，更好的选择是将 `max-height` 设置为 0。如果元素的最大高度为 0，那么理论上它应该是不可见的。实际上，我们还必须将 `overflow` 属性设置为 `hidden`。否则，即使 `<dl>` 元素本身Attributes 本身没有高度，浏览器也会显示从中溢出的内容。由于我们希望描述列表开始时是隐藏的，我们可以将该属性设置为默认值。

```css
.timeline li dl {
    max-height: 0;
    overflow: hidden;
}
```

要显示某部剧作的详细信息，用户需要点击 `<cite>` 元素中的剧目标题。为了向用户表明他们可以点击标题，我们将鼠标光标从正常的箭头改为"可点击"的手形。我们还可以将 display 属性从默认的 `inline` 更改为 `block`。这个更改为用户提供了更大且更一致的点击区域。

```css
.timeline li > cite {
    cursor: pointer;
    display: block;
}
```

最后，我们需要一种方式来显示剧作的详细信息。我们将通过为剧目的 `<li>` 添加一个 "expanded" 类来实现。当该类存在时，我们的样式应该覆盖 max-height 为 0 的设置。

```css
.timeline li.expanded dl {
    max-height: 40em;
}
```

展开后的最大高度的确切值将取决于内容。不过，一般来说，它应该足够大以显示该项目的完整详细信息。把它设得比必要值稍大一点"以防万一"是可以的。然而，不要太过分，设得不合理地大。（在本步骤末尾我们会看到原因。）

有了这些样式，我们可以添加一点 JavaScript 来控制它们。这不需要太多代码。第一步是编写一个事件处理程序，当用户点击时会被调用。

```javascript
var clicked = function(ev) {
    if (ev.target.nodeName === "CITE") {
        // Code continues...
    }
};
```

这个函数接受一个参数，具体来说是一个 Event 对象，其中包含有关点击的详细信息。其中一个详细信息是 `.target` 属性，它将包含对页面上用户点击的具体元素的引用。我们只关心对 `<cite>` 元素的点击。

一旦我们知道点击了 `<cite>`，我们就找到其父级 `<li>` 元素。然后我们可以检查 `<li>` 是否具有 "expanded" 类。如果没有，我们就添加它。如果该类已经存在，我们就移除它。

```javascript
var clicked = function(ev) {
    if (ev.target.nodeName === "CITE") {
```



 var li = ev.target.parentNode;
if (li.className === "expanded") {
    li.className = "";
} else {
    li.className = "expanded";
}
}
```

我们的方法有点原始，因为它只允许为 `<li>` 定义一个类。不过，对于这个示例来说这就足够了，所以我们就沿用这个方法。

> **注意**：现代浏览器拥有更先进的接口来控制元素的类属性。该接口是 `classList`，它轻松支持每个元素拥有多个类，并且可以通过单个函数来切换类的开启和关闭。然而，较旧的浏览器（特别是 IE9 及更早版本）不支持该接口。由于我们不需要这些额外功能，旧的 `className` 对本示例来说已经足够。

定义好事件处理函数后，我们可以将其与时间轴上的任何点击操作关联起来。标准的 `addEventListener` 方法可以为任何元素创建这种关联。

```
document.getElementById("timeline").addEventListener("click", clicked);
```

你可能会好奇，为什么我们将事件监听器与整个时间轴可视化界面关联，而不是例如给每个 `<cite>` 添加单独的事件监听器。后一种替代方案虽然无需在处理函数中检查事件目标，但事实证明，它的效率远低于我们目前采用的方法。事件监听器会消耗相当多的 JavaScript 资源，如果我们将它们减至最少，页面的性能会更好。

如果你使用 jQuery，所需的代码甚至更简单：

```
$("#timeline").on("click", "cite", function() {
    $(this).parent("li").toggleClass("expanded");
})
```

我们几乎准备好向世界展示我们全新且改进后的时间轴了，但还可以进行最后一次优化。当前版本在显示或隐藏剧作详情时是一次性完成的。这种过渡对用户来说可能过于突兀，因为内容是瞬间出现或消失的。我们可以通过在两种状态之间进行优雅的过渡来提供更好的体验，而对于这个时间轴，最自然的过渡方式就是对内容的高度进行动画处理。当详情隐藏时，高度为 0；当我们想要显示它们时，我们将逐渐将高度动画化到其自然值。

可以使用 JavaScript 来添加这些动画。事实上，jQuery 库拥有一套相当广泛的动画函数。但在现代浏览器中，使用 CSS 过渡（transitions）来使内容动画化要好得多。 Web 浏览器针对 CSS 进行了优化，通常将计算任务卸载到高性能的专用图形协处理器上。在这种情况下，基于 CSS 的动画性能可以比 JavaScript 高出几个数量级。使用 CSS 进行动画的唯一缺点是旧版浏览器缺乏支持。但动画通常对大多数网页来说并非 *至关重要*。当然，有动画会很美观，但如果使用旧版浏览器的用户错过了这种优雅的过渡，也不是什么世界末日，网页依然能正常 *运作*。

CSS 的 `transition` 属性是定义 CSS 动画最简单的方法。它指定了要使动画化的实际属性、动画的持续时间以及要遵循的 *缓动函数（easing function）*。以下是我们可以在示例中使用的规则：

```
.timeline li dl {
    transition: max-height 500ms ease-in-out;
}
```

这条规则为时间轴的 `<dl>` 元素定义了一个过渡。它指定要动画化的属性是 `max-height`，因此每当元素的 `max-height` 属性发生变化时（这正是我们在添加或删除 "expanded" 类时修改的属性），过渡就会生效。该过渡规则还指定动画应持续 500 毫秒，并且应采用 "ease in"（渐入）和 "ease out"（渐出）。最后一个属性表示动画应缓慢开始，然后加速，最后在结束前再次减速。这种行为通常比以恒定速度运行的动画看起来更自然。

CSS 过渡可以使许多 CSS 属性动画化，但有一个重要的限制：起始值和结束值都必须是明确的（explicit）。这个限制解释了为什么我们对 `max-height` 而不是 `height` 进行动画处理，尽管我们真正想改变的是高度。不幸的是，我们无法对 `height` 进行动画处理，因为当描述列表展开时，它没有明确的数值。每个 `<dl>` 都会根据其内容拥有自己的高度，我们在 CSS 中无法预测这些值。另一方面，`max-height` 属性为两种状态都提供了明确的值——在本示例中为 0 和 `40em`——因此 CSS 可以对其过渡进行动画化。我们只需要确保没有 `<dl>` 的内容高度超过 `40em`，否则多出的内容将被截断。然而，这并不意味着我们应该将展开后的 `<dl>` 元素的 `max-height` 设置为一个天文数字。为了理解原因，考虑如果我们将一个仅需 `10em` 高度的 `<dl>` 的 `max-height` 过渡到 `1000em` 会发生什么。为了简单起见，忽略缓动的复杂性，在元素全部内容可见之前，仅需耗时完整过渡时间的 1/100。我们原计划需要 500 毫秒的动画，结果在 5 毫秒内就结束了。

CSS 过渡还有一个最后的复杂之处。大多数浏览器在官方标准敲定之前就实现了该功能。为了确保它们的实现不会与官方标准的潜在变化发生冲突，浏览器供应商最初使用私有语法来实现过渡。该语法在属性名前添加前缀（Safari 和 Chrome 使用 `-webkit-`，Firefox 使用 `-moz-`，Opera 使用 `-o-`）。为了覆盖所有主流浏览器，我们必须为每个前缀包含一条规则。

```
.timeline li dl {
  -webkit-transition: max-height 500ms ease-in-out;
  -moz-transition: max-height 500ms ease-in-out;
  -o-transition: max-height 500ms ease-in-out;
  transition: max-height 500ms ease-in-out;
}
```

**注意：** Internet Explorer 不需要前缀，因为微软直到标准稳定后才实现过渡。此外，指定多个前缀没有坏处，因为浏览器会直接忽略它们不认识的属性。

现在，我们手工打造的时间轴能够完美地响应用户交互。图 5-7 展示了完整的可视化效果。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_182_0.png)

**图 5-7：** 一个完全交互式的时间轴仅需要 HTML、CSS 和少量的 JavaScript。

## 使用 Web 组件

在本示例中，我们将探讨另一种替代方案；我们不再使用低级 JavaScript 从零开始构建时间轴，而是集成一个功能齐全的时间轴组件：TimelineJS (http://timeline.knightlab.com/)。在许多方面，这种方法与低级 JavaScript 正好相反。在最基本的情况下，它完全不需要编程；它可以像在博客文章中嵌入 YouTube 视频一样简单。然而，这种方法牺牲了对最终可视化效果的大量控制，因此我们还将探讨如何重新获得部分控制权的方法。

### 第 1 步：预览标准组件

在花费过多时间自定义可视化效果之前，值得检查该组件的最基本形式。幸运的是，TimelineJS 让这个过程变得非常简单。其官方网站 (http://timeline.knightlab.com/) 将引导你详细了解具体步骤，但简而言之如下：

1. 创建一个包含时间轴数据的 Google Docs 电子表格 (http://docs.google.com/)。
2. 将该电子表格发布为 Web 可访问，这将为其创建一个 URL。
3. 将该 URL 输入到 TimelineJS 网站的一个表单中，它将生成一段 HTML 代码片段。
4. 将该代码片段复制并粘贴到你的网页中。

图 5-8 展示了莎士比亚剧作的电子表格 (https://docs.google.com/spreadsheet/ccc?key=0An4ME25ELRyWdRxK4WMRcxMja0VM0vNDtK9vMnQxDu1E#gid=0) 的样子。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_183_0.png)

**图 5-8：** TimelineJS 组件可以从 Google Docs 电子表格中获取数据。



TimelineJS 为此时间线创建的 HTML 片段如下：

```
<iframe src="http://cdn.knightlab.com/libs/timeline/latest/embed/index.html?source=0An4ME25ELRdYdDk4WmRacmxjaDM0V0tDTk9vMnQxU1E&font=Bevan-PotanoSans&maptype=toner&lang=en&height=650" width="100%" height="650" frameborder="0">
</iframe>
```

当将其包含在页面中时，该片段会生成一个完全交互式的时间线，用于展示年表，如图 5-9 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_184_0.png)

**FIGURE 5-9：** TimelineJS 在 `<iframe>` 中构建一个完整的时间线组件。

如果结果满足您的可视化需求，您可能无需再进行任何操作。许多使用 TimelineJS 的网页正是以这种方式使用的。然而，这种最简单的方法存在一些潜在问题：

- 可视化的数据必须能够在公开的 Google Docs 电子表格中获取，因此该方法可能不适用于机密数据。由于数据来源是电子表格，因此可能难以频繁更新或展示更多实时事件。这个问题对我们的莎士比亚年表影响不大，但如果您创建的时间线展示的是实时数据，例如社交网络上的热门话题，静态电子表格就不实用了。
- 嵌入组件的样式选项很少。尽管 TimelineJS 提供的默认样式和选项相当美观，但它们非常有限，可能不适合您的网页。
- 时间线以 `<iframe>` 形式嵌入，这使 TimelineJS 完全掌控您页面上该部分的显示内容。虽然**绝对没有迹象**表明支持 TimelineJS 的组织会这样做，但*理论上*他们可能会以您网站可能认为不适当的方式更改内容（例如，通过嵌入广告）。

幸运的是，这些可能的顾虑都不会阻止我们在网页中添加精美的 TimelineJS 可视化效果。TimelineJS 背后的团队将所有软件作为开源提供，使我们能够灵活地解决上述所有问题。在本示例的其余部分，我们将介绍如何实现。

### 步骤 2：包含必需的组件

要使用 TimelineJS，我们的网页必须包含 CSS 样式表和 JavaScript 代码。目前我们将坚持使用默认样式，因此我们只需要一个额外的样式表。主要的 JavaScript 包含在 timeline.js 中。

这一点并不明显，但 TimelineJS 还需要 jQuery。当您嵌入 TimelineJS 的 `<iframe>` 时，您的主网页不必包含 jQuery，因为 `<iframe>` 会包含它。但要将时间线直接集成到我们的页面中，我们必须显式包含 jQuery。不过，我们可以使用内容分发网络，而不是自己托管它。（有关内容分发网络的优缺点，请参阅第 2 章。）

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
    <link rel="stylesheet" type="text/css" href="css/timeline.css">
  </head>
  <body>
    <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.0.3/jquery.min.js">
    </script>
    <script src="js/timeline-min.js"></script>
  </body>
</html>
```

此时的 HTML 还没有包含我们将放置时间线的元素。该元素有一些特殊的限制条件，我们将在将其添加到页面时加以考虑。

### 步骤 3：准备数据

由于 TimelineJS 支持一些我们在前面的例子中未使用的功能，我们将向数据集中添加一些额外的属性。不过，整体格式与之前相同：

```
var plays = [
  {
    "play": "The Two Gentlemen of Verona",
    "genre": "Comedies",
    "date": "1589-1591",
    "record": "Francis Meres'...",
    "published": "First Folio (1623)",
    "performance": "adaptation by Benjamin Victor...",
    "evidence": "The play contains..."
  }, {
    "play": "The Taming of the Shrew",
    "genre": "Comedies",
    "date": "1590-1594",
    "record": "possible version...",
    "published": "possible version...",
    "performance": "According to Philip Henslowe...",
    "evidence": "Kier Elam posits..."
  }, {
    "play": "Henry VI, Part 2",
    "genre": "Histories",
    "date": "1590-1591",
    "record": "version of the...",
    "published": "version of the...",
    "performance": "although it is known...",
    "evidence": "It is known...",
    "media": "http://upload.wikimedia.org/wikipedia/commons/9/96/FirstFolioHenryVI2.jpg",
    "credit": "Wikimedia Commons",
    "caption": "Photo of the first page..."
    // Data set continues...
  },
];
```

如您所见，我们为戏剧添加了流派信息，以及可选的多媒体链接、致谢文字和说明文字。有了这个起点，我们可以重新整理数据以匹配 TimelineJS 期望的格式。该对象的基本结构如下所示，包含一些总体属性（如标题）和一个事件数组。我们可以将其初始化为空数组。

```
var timelineData = {
    headline: "Chronology of Shakespeare's Plays",
    type: "default",
    date: []
};
```

请注意，type 属性是必需的，应设置为 "default"。现在我们遍历数据集，将事件添加到 timelineData 中。对于以下代码，我们将使用 forEach 进行此迭代，但这里有很多替代方案可供使用（包括 for 循环、数组 .map() 方法，或 jQuery 的 $.each() 和 $.map() 函数）。

```
plays.forEach(function(play) {
    var start = play.date;
    var end = "";
    if (play.date.indexOf("-") !== -1) {
        var dates = play.date.split("-");
        start = dates[0];
        end = dates[1];
    }
});
```

每次迭代的第一步是解析日期信息。它可以采用两种形式之一：单个年份（"1591"）或年份范围（"1589-1591"）。我们的代码假设为单个日期，如果发现两个日期则进行调整。

现在，我们可以通过将新对象推入 timelineData.date 数组来提供 TimelineJS 格式的事件完整条目。

```
timelineData.date.push({
    startDate: start,
    endDate: end,
    headline: play.play,
    text: play.evidence,
    tag: play.genre,
    asset: {
        media:_IT_ media,
        credit: play.credit,
        caption: play.caption
    }
});
```

### 步骤 4：创建默认时间线

HTML 设置完成且数据集准备就绪后，我们现在可以调用 TimelineJS 来创建其默认可视化效果。然而，弄清楚如何做到这一点并不像查看文档那么简单。这是因为 TimelineJS 假设它将主要用作嵌入的独立组件，而不是页面的集成部分。因此，文档描述的是如何使用 storyjs_embed.js 包装器来嵌入内容。该包装器加载所有 TimelineJS 资源（样式表、JavaScript、字体等），如果我们按预期使用它，我们将遇到与简单嵌入 `<iframe>` 相同的大部分问题。

幸运的是，跳过所有嵌入并直接访问 JavaScript 代码并不太难。只需要三个步骤：

1. 设置配置对象。
2. 创建 TimelineJS 对象。
3. 使用配置对象初始化该对象。

以下是这些步骤在我们 JavaScript 中的样子，目前省略了细节：

```
var timelineConfig = {/* Needs properties */};
var timelinejs = new VMM.Timeline(/* Needs parameters */);
timelinejs.init(timelineConfig);
```

我们仍然需要填写确切的配置对象和 VMM.Timeline 构造函数的参数。配置对象在 TimelineJS 源代码中有文档说明（https://github.com/NUKnightLab/TimelineJS#config-options）。我们必须提供 type（等于 "timeline"）、尺寸、数据源以及应放置时间线的 HTML 元素的 id。例如，我们可以使用：

```
var timelineConfig = {
    type:       "timeline",
    width:      "100%",
    height:     "600",
    source:     {timeline: timelineData},
    embed_id:   "timeline"
};
```

我们必须将许多相同的参数传递给构造函数。特别是，我们提供容器的 id 和尺寸。

```
var timelinejs = new VMM.Timeline("timeline","100%","600px");
```

最后，我们必须谨慎地构建 HTML 标记。TimelineJS 为其 HTML 设置样式，使其适合嵌入的 `<iframe>`，但这些样式与集成在页面中的时间线不太兼容。特别是，它绝对定位时间线并设置其 z-index。如果我们不做补偿，时间线将会浮动出页面内容的流程，这几乎肯定是不希望发生的。有几种方法可以调整这个问题，在本示例中我们将使用一种简单的方法。我们不使用单个 `<div>`，而是使用两个嵌套的 `<div>` 元素。内部 `<div>` 将包含时间线，而外部 `<div>` 为时间线建立定位上下文和尺寸。

```
<div style="position:relative;height:600px;">
    <div id="timeline"></div>
</div>
```

现在，当我们的 JavaScript 执行时，它会生成如图 5-10 所示的集成时间线，并带有默认的 TimelineJS 样式。



在结束这一步之前，值得思考一下我们是如何达到这个地步的。我们拿了一个带有明确使用说明的完整 Web 组件，却忽略了这些说明。相反，我们仅引入了该组件的一部分（尽管是主要部分）。研究如何使用 Web 组件的孤立部分（以一种未必是其预期用途的方式）可能涉及一些猜测和试错，而且这种方法显然存在一定的风险。即使你现在设法让它运行起来，未来的更新也可能会使你的实现失效。如果你在自己的网站上采用这种方法，最好对实现进行彻底测试，并在进行任何更新时格外小心。

### 1590 — 1591 年历史
### 亨利六世，第二部分

已知《亨利六世》第三部在 1592 年 6 月前已在舞台上演，且已知第三部绝对是第二部的续集，这意味着《亨利六世》第二部在 1592 年初也必然已经在舞台上演。这使得可能的创作日期落在 1590-1591 年之间。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_189_0.png)
**图 5-10：** 通过一点额外的努力，我们可以将 TimelineJS 时间轴直接嵌入页面，而无需使用 `<iframe〉`。

### 第 5 步：调整时间轴样式

现在我们已经解决了 `<iframe〉` 可能引起的问题，可以将注意力转向时间轴的外观。`timeline.css` 样式表决定了其外观，有几种调整它的替代方案。

- **直接修改 timeline.css**：虽然这种方法看起来最显而易见，但可能并不是我们应该做的。如果你查看该文件，会发现它是压缩后的 CSS，难以阅读和理解。进行适当的修改将具有挑战性。此外，如果我们以后更新到新版本的 TimelineJS，新版本很可能会有一个新的 `timeline.css` 文件，那么我们就得全部重新开始。

- **使用源代码**：TimelineJS 使用 LESS (http://lesscss.org/) CSS 预处理器来编写样式。如果你习惯使用 CSS 预处理器，你可以修改源代码并构建自定义版本的 `timeline.css`。LESS 支持变量和 mixins，这使得将来适应更新更加容易。有许多应用程序可以将 LESS 编译为 CSS；TimelineJS 使用 CodeKit (https://incident57.com/codekit/)，该软件仅适用于 Apple 的 Mac OS X，且源代码中包含了所有相应的应用程序设置。

- **覆盖 timeline.css 样式**：与其修改 TimelineJS 的样式表，不如将其保持原样，并添加比默认样式优先级更高的自定义样式。这种方法利用了层叠样式表（Cascading Style Sheets）中的“层叠（cascade）”特性。

在本例中，我们将采用最后一种方法。我们将识别想要更改的 `timeline.css` 样式，并在我们的样式表中添加新规则以优先于这些样式。当 CSS 发现多个冲突规则应用于同一个元素时，它通过考虑规则的特异性（specificity）及其在文档中的顺序来解决冲突。我们可以通过使我们的规则比 `timeline.css` 规则更具体，或者使它们具有相同的特异性但在 `timeline.css` 之后引入，从而赋予我们的规则优先级。

首先我们将处理 TimelineJS 使用的字体。默认或可选字体本身没有问题，但它们可能与我们网页的风格不匹配。此外，下载额外的字体会降低页面的性能。寻找影响字体的样式最快的方法是查看 TimelineJS 在其网站上提供的可选字体选项之一。例如，如果你选择 "Merriweather & News Cycle" 选项，你会发现 TimelineJS 为可视化效果添加了一个额外的样式表 `NewsCycle-Merriweather.css`，其中定义了该选项的所有字体规则：

```css
.vco-storyjs {
    font-family: "News Cycle", sans-serif;
}

/* Additional styles... */

.timeline-tooltip {
    font-family: "News Cycle", sans-serif
}
```

要使用我们自己的字体，我们只需要复制该文件并将 "News Cycle" 和 "Merriweather" 替换为我们自己的选择——在本例中为 Avenir。

```css
.vco-storyjs {
    font-family: "Avenir","Helvetica Neue",Helvetica,Arial,sans-serif;
    font-weight: 700;
}

/* Additional styles... */

.timeline-tooltip {
    font-family: "Avenir", sans-serif;
}
```

自定义 TimelineJS 可视化的其他方面更具挑战性，但并非不可能。不过，这些自定义相当脆弱，因为 TimelineJS 实现中哪怕是最微小的改动都可能使它们失效。但如果这对你的页面很重要，是可以实现的。

在我们的示例中，我们将更改 TimelineJS 在可视化效果底部区域使用的蓝色。它使用该颜色来突出显示活动项、显示时间轴标记以及事件线。寻找需要覆盖的具体规则需要利用浏览器的开发者工具进行一些侦查工作，但以下是将颜色从蓝色改为绿色的方法：

```css
.vco-timeline .vco-navigation .timenav .content .marker.active .flag
.flag-content h3,
.vco-timeline .vco-navigation .timenav .content .marker.active .flag-small
.flag-content h3 {
    color: green;
}
.vco-timeline .vco-navigation .timenav-background .timenav-line {
    background-color: green;
}
.vco-timeline .vco-navigation .timenav .content .marker .line .event-line,
.vco-timeline .vco-navigation .timenav .content .marker.active .line
.event-line,
.vco-timeline .vco-navigation .timenav .content .marker.active .dot,
.vco-timeline .vco-navigation .timenav .content .marker.active .line {
    background: green;
}
```

将字体更改与替代配色方案结合，有助于可视化效果更无缝地集成到整体网页中，如图 5-11 所示。

### 1590 — 1591 年历史
### 亨利六世，第二部分

已知《亨利六世》第三部在 1592 年 6 月前已在舞台上演，且已知第三部绝对是第二部的续集，这意味着《亨利六世》第二部在 1592 年初也必然已经在舞台上演。这使得可能的创作日期落在 1590-1591 年之间。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_192_0.png)
![](img/ed03fa24c397ba7733b8b9b92bb2b106_192_1.png)
**图 5-11：** 调整 TimelineJS 的 CSS 可以帮助其样式与网页的其余部分相匹配。

## 本章小结

在本章中，我们研究了创建时间轴可视化的多种方法。最熟悉的方法依赖于开源库，但我们也考虑了另外两个选项。在其中一种方法中，我们从头开始编写时间轴代码，这使我们能够完全控制其外观和行为。在另一个极端，我们研究了一个流行的开源 Web 组件。页面通常通过在页面中嵌入 `<iframe〉` 元素来使用该组件，但我们也看到，可以将开源代码集成到我们的页面中，使其更加无缝，并在必要时甚至修改视觉样式。

# 6 地理数据可视化

人类在评估数据时渴望获得上下文，因此在条件允许时提供这种上下文至关重要。在上一章中，我们看到了时间轴如何提供一个参考框架；现在我们将研究另一个同样重要的上下文：地点。如果数据集包含地理坐标或具有对应于不同地理区域的值，你可以使用基于地图的可视化来提供地理上下文。本章中的示例考虑了两类基于地图的可视化。

在前两个示例中，我们想要展示数据如何随区域而变化。由此产生的可视化被称为分级统计图（choropleth maps），它们使用颜色来突出显示不同区域的不同特征。对于接下来的两个示例，可视化数据本身并不直接随区域变化，但数据确实具有地理组成部分。通过在地图上显示数据，我们可以帮助用户理解它。具体来说，我们将看到以下内容：

- 如何使用特殊的地图字体，以极少的 JavaScript 创建地图
- 如何使用 JavaScript 操作可缩放矢量图形 (SVG) 图像地图
- 如何使用简单的映射库将地图添加到网页中
- 如何将功能齐全的地图库集成到可视化中

## 使用地图字体

将地图添加到网页的一种技术出奇地简单，但经常被忽视——地图字体。这类字体的两个例子是用于美国的 Stately (http://intridea.github.io/stately/) 和用于欧洲的 Continental (http://contfont.net/)。地图字体是特殊用途的 Web 字体，其字符集包含地图符号而不是字母和数字。只需几个简单的步骤，我们就可以使用 Continental 的符号创建欧洲的可视化图。

### 第 1 步：在页面中引入字体

Stately 和 Continental 的主网站都提供了更详细的字体安装说明，但实际上只需要引入一个 CSS 样式表即可。就 Continental 而言，该样式表自然被命名为 `continental.css`。不需要 JavaScript 库。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Title</title>
    <link rel="stylesheet" type="text/css" href="css/continental.css">
  </head>
  <body>
    <div id="map"></div>
  </body>
</html>
```

 > **注意：** 对于生产环境的网站，您可能希望将 *continental.css* 与网站的其他样式表合并，以尽量减少浏览器需要发起的网络请求次数。

### 步骤 2：显示单个国家

要显示单个国家，我们只需要包含一个具有适当属性的 HTML `<span>` 元素。我们直接在标记中即可实现，添加一个 class 属性，设置为 `map-` 后面接一个两位字母的国家缩写。*（fr* 是法国的国际两位字母缩写。）

```
<div id="map">
  <span class="map-fr"></span>
</div>
```

在本例中，我们将使用 JavaScript 来生成标记。

```
var fr = document.createElement("span");
fr.className = "map-fr";
document.getElementById("map").appendChild(fr);
```

在这里，我们创建了一个新的 `<span>` 元素，为其指定类名为 `"map-fr"`，并将其追加到 map `<div>` 中。

最后一项清理工作是设置字体大小。默认情况下，任何地图字体字符的大小都与常规文本字符相同。对于地图，我们需要大得多的尺寸，因此可以使用标准 CSS 规则来增加大小。

```
#map {
  font-size: 200px;
}
```

这就是将法国添加到网页上所需的所有步骤，如图 6-1 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_196_0.png)

> **图 6-1：** 地图字体使得将地图添加到网页变得非常简单。

### 步骤 3：将多个国家组合成一张地图

在这个例子中，我们想要显示不止一个国家。我们希望根据 2010 年联合国人口数据 (http://www.un.org/en/development/desa/population/) 将所有欧洲国家的中位年龄可视化。为此，我们将创建一张包含所有欧洲国家的地图，并根据数据对每个国家进行样式设置。

此次可视化的第一步是将所有国家放入一张地图中。由于每个国家在 Continental 字体中都是一个单独的字符，我们希望将这些字符叠加在一起，而不是将它们分散在页面上。这需要设置几条 CSS 规则。

```
#map {
    position: relative;
}
#map > [class*="map-"] {
    position: absolute;
    top: 0;
    left: 0;
}
```

首先，我们将外部容器的位置设置为 `relative` ➊。这条规则完全不会改变外部容器的样式，但它为容器内的任何内容建立了一个*定位*上下文。这些元素将是我们的单个国家符号，我们将它们的位置设置为 `absolute` ➋。然后，我们将每一个分别放置在地图的顶部和左侧 ➌，以便它们能够相互叠加。因为我们将容器定位为 `relative`，国家符号将相对于该容器而不是相对于整个页面进行定位。

请注意，我们使用了几个 CSS 技巧将此定位应用于该元素内的所有单个符号。我们首先选择 `id` 为 `map` 的元素。这里没什么复杂的。然而，直接子代选择器 (`>`) 表示随后的内容只能匹配该元素的直接子元素，而不是任意后代。最后，属性选择器 `[class*="map-"]` 仅指定类中包含字符 `map-` 的子元素。由于所有国家符号都将是类名为 `map-xx`（其中 `xx` 是两位字母的国家缩写）的 `<span>` 元素，这将匹配我们所有的国家。

在 JavaScript 中，我们可以从一个列出所有国家的数组开始并对其进行迭代。对于每个国家，我们创建一个具有相应类名的 `<span>` 元素并将其插入到 map `<div>` 中。

```
var countries = [
    "ad", "al", "at", "ba", "be", "bg", "by", "ch", "cy", "cz",
    "de", "dk", "es", "ee", "fi", "fo", "fr", "ge", "gr", "gb",
    "hr", "hu", "ie", "im", "is", "it", "je", "li", "lt", "lu",
    "lv", "mc", "md", "me", "mk", "mt", "nl", "no", "pl", "pt",
    "ro", "rs", "ru", "se", "si", "sk", "sm", "tr", "ua", "uk",
    "va"
];
```

```
var map = document.getElementById("map");
countries.forEach(function(cc) {
    var span = document.createElement("span");
    span.className = "map-" + cc;
    map.appendChild(span);
});
```

定义好这些样式规则后，在我们的 map `<div>` 中插入多个 `<span>` 元素就会创建出如图 6-2 所示的完整（虽然有点枯燥）的欧洲地图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_198_0.png)

**图 6-2：** 将地图字符相互叠加可以创建一张完整的地图。

### 步骤 4：根据数据改变国家样式

现在我们准备创建实际的数据可视化。自然地，我们将从数据开始，在本例中来自联合国。以下是我们如何在 JavaScript 数组中格式化这些数据。（完整数据集可以在本书的源代码中找到：*http://jsDataV.is/source/*）

```
var ages = [
    { "country": "al", "age": 29.968 },
    { "country": "at", "age": 41.768 },
    { "country": "ba", "age": 39.291 },
    { "country": "be", "age": 41.301 },
    { "country": "bg", "age": 41.731 },
    // 数据集继续...
```

有几种方法可以使用这些数据来修改地图。我们可以使用 JavaScript 代码直接设置可视化属性，例如更改每个国家符号的颜色样式。这样做可行，但会放弃地图字体的一大优势。使用地图字体，我们的可视化是标准的 HTML，因此我们可以使用标准 CSS 来对其进行样式设置。如果将来我们想更改页面的样式，它们都将包含在样式表中，而不需要在 JavaScript 代码中搜寻以调整颜色。为了指示哪些样式适用于单个国家符号，我们可以为每个符号附加一个 `data-` 属性。

```
❶ var findCountryIndex = function(cc) {
    for (var idx=0; idx<ages.length; idx++) {
        if (ages[idx].country === cc) {
            return idx;
        }
    }
    return -1;
}
var map = document.getElementById("map");
countries.forEach(function(cc) {
    var idx = findCountryIndex(cc);
    if (idx !== -1) {
        var span = document.createElement("span");
        span.className = "map-" + cc;
        ❷ span.setAttribute("data-age", Math.round(ages[idx].age));
        map.appendChild(span);
    }
});
```

在这段代码中，我们将 `data-age` 属性设置为四舍五入到最近整数的平均年龄 ❷。为了找到特定国家的年龄，我们需要该国家在 `ages` 数组中的索引。`findCountryIndex()` 函数 ❶ 以一种简单直接的方式实现了这一点。现在我们可以根据该 `data-age` 属性分配 CSS 样式规则。这里是针对不同年龄的简单蓝色渐变的开始，中位年龄越大，颜色越深（蓝绿色）。

```
#map > [data-age="44"] { color: #2d9999; }
#map > [data-age="43"] { color: #2a9493; }
#map > [data-age="42"] { color: #278f8e; }
/* CSS 规则继续... */
```

> **注意：** 虽然超出了本书的范围，但像 LESS (http://lesscss.org/) 和 SASS (http://sass-lang.com/) 这样的 CSS 预处理器可以轻松创建这类规则。

现在我们得到了如图 6-3 所示的优美的年龄趋势可视化。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_200_0.png)

**图 6-3：** *通过 CSS 规则，我们可以更改单个地图符号的样式。*

### 步骤 5：添加图例

为了完成可视化，我们可以为地图添加一个图例。因为地图本身不过是带有 CSS 样式的标准 HTML 元素，所以很容易创建匹配的图例。这个例子覆盖的范围相当广（28 到 44 岁），因此线性渐变非常适合作为图例。您自己的实现将取决于您希望支持的具体浏览器版本，但一个通用的样式规则如下：

```
#map-legend .key {
    background: linear-gradient(to bottom, #004a4a 0%, #2d9999 100%);
}
```

图 6-4 中最终的可视化结果以清晰简洁的格式总结了欧洲国家的中位年龄。



## 使用可缩放矢量图形

像上一示例中那样的地图字体易于使用且视觉效果出色，但现有的地图字体寥寥无几，肯定无法覆盖所有可想象的地理区域。对于其他区域的可视化，我们必须找到不同的技术。地图本质上当然是图像，而网络浏览器可以显示许多不同的图像格式。其中有一种名为可缩放矢量图形（SVG）的格式特别适合交互式可视化。这是因为，正如我们将在本示例中看到的，JavaScript 代码（以及 CSS 样式）可以轻松自然地与 SVG 图像进行交互。

尽管本节示例涉及地图，但这里的*技术绝不局限于地图*。只要你拥有 SVG 格式的图表或插图，就可以直接在其网页上进行操作。

> ★ **注意**：使用 SVG 有一个重要考量：只有现代网络浏览器支持它。更具体地说，IE8（及更早版本）无法显示 SVG 图像。如果你的用户中有相当一部分人仍在使用较旧的浏览器，你可能需要考虑替代方案。

对于 Web 开发者来说，SVG 尤其方便，因为其语法结构与 HTML 使用相同的结构。你可以使用许多相同的工具和技术来处理 SVG，就像处理 HTML 一样。例如，考虑一个骨架 HTML 文档。

```
<!DOCTYPE html>
<html lang="en">
  <head><!-- --></head>
  <body>
    <nav><!-- --></nav>
<main>
    <section><!-- --></section>
</main>
<nav><!-- --></nav>
</body>
</html>
```

将其与下一个示例进行比较：在 SVG 文档中表示的急救通用符号。

> * **注意：如果你曾在 HTML5 之前使用过 HTML，那么相似之处可能尤其明显，因为 SVG 头文本的格式与 HTML4 相同。**

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN"
    "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg id="firstaid" version="1.1" xmlns="http://www.w3.org/2000/svg"
     width="100" height="100">
    <rect id="background" x="0" y="0" width="100" height="100" rx="20" />
    <rect id="vertical"   x="39" y="19" width="22" height="62" />
    <rect id="horizontal" x="19" y="39" width="62" height="22" />
</svg>
```

你甚至可以使用 CSS 为 SVG 元素设置样式。以下是我们为前面图像着色的方法：

```
svg#firstaid {
    stroke: none;
}
svg#firstaid #background {
    fill: #000;
}
svg#firstaid #vertical,
svg#firstaid #horizontal {
    fill: #FFF;
}
```

图 6-5 展示了该 SVG 的渲染效果。

HTML 与 SVG 之间的亲和力实际上远比相似的语法更强。在现代浏览器中，你可以在同一个网页中混合使用 SVG 和593 HTML。要了解其工作原理，让我们可视化美国佐治亚州 159 个县的健康数据。数据来自县级健康排名（County Health Rankings）(http://www.countyhealthrankings.org/)。

### 步骤 1：创建 SVG 地图

我们的可视化从地图开始，因此我们需要一个佐治亚州各县的 SVG 格式插图。虽然这可能看起来颇具挑战性，但实际上有许多来源可以免费使用 SVG 地图，还有专门的应用程序可以为几乎任何区域生成 SVG 地图。例如，维基共享资源（Wikimedia Commons）(http://commons.wikimedia.org/wiki/Main_Page) 包含大量开源地图，其中许多是佐治亚州的。我们将使用一张显示国家历史名胜名录（National Register of Historic Places）数据的地图 (http://commons.wikimedia.org/wiki/File:NRHP_Georgia_Map.svg#file)。

下载地图文件后，我们可以对其进行调整以更好地满足我们的需求，移除图例、颜色和其他我们不需要的元素。虽然你可以在文本编辑器中完成此操作（就像编辑 HTML 一样），但你可能会发现使用图形程序（如 Adobe Illustrator）或更注重 поб поб  поб  т поб  web 的应用程序（如 Sketch）(http://www.bohemiancoding.com/sketch/) 会更容易。你可能还想利用 SVG 优化网站 (http://petercollingridge.appspot.com/svg-optimiser/) 或应用程序 (https://github.com/svg/)，它可以通过删除多余的标签并降低图形程序有时过度的精度来压缩 SVG。

我们的结果将是一系列 `<path>` 元素，每个县一个。我们还想为每个路径分配一个 `class` 或 `id` 以标识该县。生成的 SVG 文件可能如下所示。

```
<svg version="1.1" xmlns="http://www.w3.org/2000/svg"
     width="497" height="558">
    <path id="ck" d="M 216.65,131.53 L 216.41,131.53 216.17,131.53..." />
    <path id="me" d="M 74.32,234.01 L 74.32,232.09 74.32,231.61..." />
    <path id="ms" d="M 64.96,319.22 L 64.72,319.22 64.48,318.98..." />
    <!-- Markup continues... -->
```

总结一下，以下是创建 SVG 地图的步骤。

- 1. 找到具有合适许可证的 SVG 格式地图文件，或使用专门的地图应用程序创建一个。
- 2. 在图形应用程序中编辑 SVG 文件，以移除多余的组件并简化插图。
- 3. 使用优化网站或应用程序优化 SVG 文件。
- 4. 在常规的 HTML 编辑器中进行最终调整（例如添加 `id` 属性）。

### 步骤 2：将地图嵌入页面

将 SVG 地图包含在网页中的最简单方法是将 SVG 标记直接嵌入 HTML 标记中。例如，要包含急救符号，只需将 SVG 标签包含在页面本身中，如 ① 至 ② 所示。你不必包含通常存在于独立 SVG 文件中的头部标签。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div>
      <svg id="firstaid" version="1.1"
           xmlns="http://www.w3.org/2000/svg"
           width="100" height="100">
        <rect id="background" x="0" y="0"
              width="100" height="100" rx="20" />
        <rect id="vertical" x="39" y="19"
              width="22" height="62" />
        <rect id="horizontal" x="19" y="39"
              width="62" height="22" />
      </svg>
    </div>
  </body>
</html>
```

如果你的地图相对简单，直接嵌入是将其包含在页面中的最简单方法。然而，我们的佐治亚州地图即使在优化后也有约 1 MB。对于具有合理分辨率的地图来说，这并不罕见，因为描述复杂的边界（如海岸线或河流）可能会产生大量的 `<path>` 元素。特别是如果地图不是页面的唯一焦点，你可以通过在后台加载地图的同时让页面其余部分先加载，来提供更好的用户体验。这可以让你的用户在地图后台加载时有一些内容可以阅读。如果你的网站适合，你甚至可以添加一个简单的动画进度加载器。

如果你正在使用 jQuery，加载地图只需一条指令。不过，你要确保代码在加载完成之前不会开始操作地图。以下是源代码中的外观。

```
$("#map").load("img/ga.svg", function() {
    // 仅在此块内操作地图
})
```

### 步骤 3：收集数据

我们的可视化数据可直接从县级健康排名（County Health Rankings）(http://www.countyhealthrankings.org/) 以 Excel 电子表格的形式获取。我们会提前将其转换为 JavaScript 对象，并为每个县添加一个两字母代码。以下是该数组可能的开头部分。

```
var counties = [
    {
        "name":"Appling",
        "code":"ap",
        "outcomes_z":0.93,
        "outcomes_rank":148,
        // Data continues...
    },
    {
        "name":"Atkinson",
        "code":"at",
        "outcomes_z":0.40,
        "outcomes_rank":118,
        // Data set continues...
    }
];
```

对于此可视化，我们希望展示各县之间健康结果的差异。数据集提供了两个用于该值的变量：排名和 z 分数（衡量样本与均值之间相差多少个标准差的指标）。县级健康排名网站提供的 z 分数与传统统计定义略有不同。正常的 z 分数始终为正；然而，在此数据集中，主观上优于平均水平的测量值会乘以 –1，使其变为负数。例如，健康结果比平均水平好两个标准差的县，其 z 分数为 –2 而不是 2。这种调整使我们更容易在可视化中使用这些 z 分数。

处理这些 z 分数的第一步是找到最大值和最小值。我们可以通过将结果提取为单独的数组，然后使用 JavaScript 内置的 `Math.max()` 和 `Math.min()` 函数来实现。请注意，以下代码使用 `map()` 方法来提取数组，该方法仅在现代浏览器中可用。然而，由于我们已选择使用 SVG 图像，我们已经将用户限制为现代浏览器，所以我们不妨在可能的情况下利用这一点。

 VPC

```
var outcomes = counties.map(function(county) {return county.outcomes_z;});
var maxZ = Math.max.apply(null, outcomes);
var minZ = Math.min.apply(null, outcomes);
```

请注意我们如何在此处使用 `.apply()` 方法。通常 `Math.max()` 和 `Math.min()` 函数接受逗号分隔的参数列表。当然，我们拥有的是数组而非列表。`apply()` 方法适用于任何 JavaScript 函数，可将数组转换为逗号分隔的列表。第一个参数是要使用的上下文，在我们的情况下无关紧要，因此我们将其设置为 `null`。



要完成数据准备，我们需确保最小值和最大值范围关于均值对称。

```javascript
if (Math.abs(minZ) > Math.abs(maxZ)) {
    maxZ = -minZ;
} else {
    minZ = -maxZ;
}
```

例如，如果z分数的范围是-2到1.5，这段代码会将范围扩展到[-2, 2]。这一调整也将使颜色尺度对称，从而使我们的可视化更易于用户解读。

### 第4步：定义配色方案

为地图定义有效的配色方案可能相当棘手，但幸运的是有一些优秀的资源可供使用。对于这个可视化，我们将依赖Chroma.js库（http://driven-by-data.net/about/chromajs/）。该库包含许多处理和操作颜色及颜色尺度的工具，能满足最进阶的颜色理论家的需求。不过，对于我们这个例子，我们可以利用预定义的颜色尺度，特别是最初由Cynthia Brewer定义的那些（http://colorbrewer2.org/）。

Chroma.js库在主流的内容分发网络上可用，因此我们可以依赖CloudFlare的cdnjs（http://cdnjs.com/）这样的网络来托管它。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="map"></div>
    <script
      src="///cdnjs.cloudflare.com/ajax/libs/chroma-js/0.5.2/chroma.min.js">
    </script>
  </body>
</html>
```

要使用预定义的尺度，我们将尺度的名称（Brewer的棕到蓝绿色尺度为"BrBG"）传递给`chroma.scale()`函数。

```javascript
var scale = chroma.scale("BrBG").domain([maxZ, minZ]).out("hex");
```

同时，我们指定了尺度的数据集偏移（从minZ到maxZ，尽管由于数据集的z分数调整，我们反转了顺序）以及我们期望的输出格式。"hex"输出是兼容CSS和HTML标记的常见"#012345"格式。

### 第5步：为地图着色

配色方案确定后，我们现在可以为地图上的每个县应用相应的颜色。这可能是整个可视化中最简单的步骤。我们遍历所有县，根据其`id`值找到对应的`<path>`元素，并通过设置`fill`属性来应用颜色。

```javascript
counties.forEach(function(county) {
    document.getElementById(county.code)
      .setAttribute("fill", scale(county.outcomes_z));
});
```

生成的地图如图6-6所示，说明了2014年哪些县的健康结果高于平均水平，哪些低于平均水平。

![图6-6：CSS规则可以为SVG插图中的各个SVG元素设置样式。](img/ed03fa24c397ba7733b8b9b92bb2b106_207_0.png)

### 第6步：添加图例

为了帮助用户解读地图，我们可以在可视化中添加图例。我们可以利用Chroma.js尺度轻松创建一个解释变化的表格。对于表格，我们将使用均值两侧各四个颜色增量，这为图例提供了总共九种颜色。

```html
<table id="legend">
  <tr class="scale">
    <td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
    <td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>
  </tr>
  <tr class="text">
    <td colspan="4">低于平均水平</td>
    <td>平均水平</td>
    <td colspan="4">高于平均水平</td>
  </tr>
</table>
```

一些直接的CSS将适当地为表格设置样式。因为我们有九种颜色，我们将每个表格单元格的宽度设置为**1.1111%**（1/9是0.111111）。

```css
table#legend tr.scale td {
  height: 1em;
  width: 11.111%;
}
table#legend tr.text td:first-child {
  text-align: left;
}
table#legend tr.text td:nth-child(2) {
  text-align: center;
}
table#legend tr.text td:last-child {
  text-align: right;
}
```

最后，我们使用之前创建的Chroma尺度来设置图例表格单元格的背景颜色。由于图例是一个`<table>`元素，我们可以直接访问行及其内的单元格。尽管在下面的代码中这些元素看起来像数组，但它们不是真正的JavaScript数组，因此不支持诸如`forEach()`之类的数组方法。目前，我们将使用`for`循环遍历它们，但如果你更喜欢使用数组方法，请关注一个简单的技巧。请注意，由于数据集的z分数调整，我们再次反向工作。

```javascript
var legend = document.getElementById("legend");
var cells = legend.rows[0].cells;
for (var idx=0; idx<cells.length; idx++) {
    var td = cells[idx];
    td.style.backgroundColor = scale(maxZ - ((idx + 0.5) / cells.length) * (maxZ - minZ));
};
```

在①处，我们计算当前索引在总图例颜色数中的比例（(idx + 0.5) / cells.length），将其乘以尺度的总范围（maxZ - minZ），并从最大值中减去结果。结果如图6-7所示的地图图例。

![图6-7：一个HTML `<table>`可以作为图例。](img/ed03fa24c397ba7733b8b9b92bb2b106_209_0.png)

### 第7步：添加交互

为了完成可视化，让我们允许用户将鼠标悬停在地图上的某个县以查看更多细节。当然，平板电脑或智能手机用户无法使用鼠标交互。为了支持这些用户，您可以为点击或点击事件添加类似的交互。该代码将与下一个示例几乎相同。我们将首先定义一个表格来显示县详情。

```html
<table id="details">
    <tr><td>County:</td><td></td></tr>
    <tr><td>Rank:</td><td></td></tr>
    <tr><td>Health Behaviors:</td><td></td></tr>
    <tr><td>Clinical Care:</td><td></td></tr>
    <tr><td>Social & Economic Factors:</td><td></td></tr>
    <tr><td>Physical Environment:</td><td></td></tr>
</table>
```

最初，我们不希望该表格可见。

```css
table#details {
    display: none;
}
```

要显示表格，我们使用事件处理函数来跟踪鼠标何时进入或离开县的SVG路径。要找到这些`<path>`元素，我们可以使用现代浏览器支持的`querySelectorAll()`函数。不幸的是，该函数不会返回真正的元素数组，因此我们不能使用诸如`forEach()`之类的数组方法来遍历这些元素。不过，有一个技巧可以让我们将返回的列表转换为真正的数组。

```javascript
[].slice.call(document.querySelectorAll("#map path"))
    .forEach(function(path) {
        path.addEventListener("mouseenter", function(){
            document.getElementById("details").style.display = "table";
        });
        path.addEventListener("mouseleave", function(){
            document.getElementById("details").style.display = "none";
        });
    }
);
```

这段代码使用“不完全像数组”的对象作为参数调用`[].slice.call()`函数。结果是一个具有所有有用方法的真正数组。除了使详情表格可见外，我们还想用适当的信息更新它。为了帮助显示，我们可以编写一个函数，将z分数转换为更用户友好的解释。由于我们在这个可视化中不追求统计精度，以下示例中的具体值是任意的。

```javascript
var zToText = function(z) {
    z = +z;
    if (z > 0.25) { return "远低于平均水平"; }
    if (z > 0.1)  { return "低于平均水平"; }
    if (z > -0.1) { return "平均水平"; }
    if (z > -0.25) { return "高于平均水平"; }
    return "远高于平均水平";
};
```

这个函数有几个值得注意的地方。首先，语句`z = +z`将z分数从字符串转换为数值，以便进行后续的测试。其次，请记住，由于z分数调整，负z分数实际上高于平均水平，而正值则低于平均水平。

我们可以使用这个函数来提供详情表格的数据。第一步是找到关联的`<path>`元素的完整数据集。为此，我们在`counties`数组中搜索与路径的`id`属性匹配的code属性。



var county = null;
counties.some(function(c) {
    if (c.code === this.id) {
        county = c;
        return true;
    }
    return false;
});

因为 `indexOf()` 方法无法根据键查找对象，所以我们改用了 `some()` 方法。该方法一旦找到匹配项就会停止执行，从而避免遍历整个数组。

找到县的数据后，更新表格就是一个直接的过程。以下代码直接更新了相关表格单元格的文本内容。为了实现更健壮的代码，你可以为单元格提供类名，并根据这些类名进行更新。

```
var table = document.getElementById("details");
table.rows[0].cells[1].textContent = county.name;
table.rows[1].cells[1].textContent = county.outcomes_rank + " out of " + counties.length;
table.rows[2].cells[1].textContent = zToText(county.health_behaviors_z);
table.rows[3].cells[1].textContent = zToText(county.clinical_care_z);
table.rows[4].cells[1].textContent = zToText(county.social_and_economic_factors_z);
table.rows[5].cells[1].textContent = zToText(county.physical_environment_z);
```

现在我们只需要再做一些小调整：

```
path.addEventListener("mouseleave", function(){
    // 之前的代码
    this.setAttribute("stroke", "#444444");
});
path.addEventListener("mouseleave", function(){
    // 之前的代码
    this.setAttribute("stroke", "none");
});
```

这里，我们在 ① 处为高亮的县添加了描边颜色。在鼠标离开路径时，我们在 ② 处移除了描边。

至此，我们的可视化示例就完成了。图 6-8 展示了最终效果。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_212_0.png)

**图 6-8：** 浏览器（以及一点代码）可以将 SVG 插图变成交互式可视化。

## 包含地图作为上下文

到目前为止，本章我们探讨的都是以地理区域（欧洲国家或佐治亚州的县）为主题的 map 可视化。在这些案例中，分级统计图能有效地展示区域间的差异。然而，并非所有的 map 可视化都以同一类主题为中心。在某些情况下，我们想包含地图，更多是作为可视化数据的上下文或背景。

当我们想将地图作为可视化背景时，可能会发现传统的地图库比自定义的分级统计图更能满足需求。最知名的地图库可能是 Google Maps (http://maps.google.com/)，你几乎肯定在网页上见过很多嵌入式谷歌地图的实例。不过，谷歌地图也有一些免费且开源的替代方案。在这个示例中，我们将使用来自 Stamen Design 的 Modest Maps 库 (https://github.com/modestmaps/modestmaps-js/)。为了展示这个库，我们将可视化美国的主要 UFO 目击事件 (http://en.wikipedia.org/wiki/UFO_sightings_in_the_United_States)，或者至少是那些重要到足以被列入维基百科条目的事件。

### 步骤 1：设置网页

我们的可视化将依赖 Modest Maps 库中的几个组件：核心库本身，以及可以在库的 examples 文件夹中找到的 spotlight 扩展。在生产环境中，你可能会将它们合并并压缩结果以优化性能，但在我们的示例中，我们将单独引入它们。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset=utf-8>
    <title></title>
  </head>
  <body>
    <div id="map"></div>
    <script src="js/modestmaps.js"></script>
    <script src="js/spotlight.js"></script>
  </body>
</html>
```

我们还在 ❶ 处预留了一个 `<div>` 来容纳地图。不意外地，它的 id 是 "map"。

### 步骤 2：准备数据

维基百科的数据可以格式化为一个 JavaScript 对象数组。我们可以在对象中包含任何想要的信息，但为了将其放置在地图上，我们绝对需要目击事件的纬度和经度。以下是如何构建这些数据的示例。

```
var ufos = [
{
    "date": "April, 1941",
    "city": "Cape Girardeau",
    "state": "Missouri",
    "location": [37.309167, -89.546389],
    "url": "http://en.wikipedia.org/wiki/Cape_Girardeau_UFO_crash"
},{
    "date": "February 24, 1942",
    "city": "Los Angeles",
    "state": "California",
    "location": [34.05, -118.25],
    "url": "http://en.wikipedia.org/wiki/Battle_of_Los_Angeles"
},{
// 数据集继续...
```

`location` 属性以一个包含两个元素的数组形式保存纬度和经度（其中负值表示西经）。

### 步骤 3：选择地图样式

与大多数地图库一样，Modest Maps 使用图层来构建其地图。图层化过程的工作方式与 Photoshop 或 Sketch 等图形应用程序中的图层类似。后续图层为地图添加了更多的视觉信息。在大多数情况下，地图的基础图层由图像瓦片组成。其他图层，如标记或路线，可以包含在图像瓦片之上。

当我们告诉 Modest Maps 创建地图时，它会计算需要哪些瓦片（大小和位置），然后通过互联网异步请求这些瓦片。这些瓦片定义了地图的视觉样式。Stamen Design 自身发布了几套瓦片集；你可以在 http://maps.stamen.com/ 上看到它们。

为了使用 Stamen 瓦片，我们将在页面上再添加一个小巧的 JavaScript 库。该库可直接从 Stamen Design 获取 (http://maps.stamen.com/js/tile.stamen.js)。它应该在 Modest Maps 库之后被引入。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="map"></div>
    <script src="js/modestmaps.js"></script>
    <script src="js/spotlight.js"></script>
    <script src="http://maps.stamen.com/js/tile.stamen.js"></script>
  </body>
</html>
```

对于我们的示例，“toner”样式是一个不错的选择，所以我们将使用这些瓦片。要使用这些瓦片，我们为地图创建一个*瓦片图层*。

```
var tiles = new MM.StamenTileLayer("toner");
```

在考虑图像瓦片的来源时，请注意任何版权限制。一些图像瓦片需要获得许可，即使是那些免费可用的，也通常要求任何用户将提供者标识为来源。

### 步骤 4：绘制地图

现在我们准备好绘制地图本身了。这需要两条 JavaScript 语句：

```
var map = new MM.Map("map", tiles);
map.setCenterZoom(new MM.Location(38.840278, -96.611389), 4);
```

首先我们创建一个新的 `MM.Map` 对象，传入包含地图的元素的 id 和我们刚刚初始化的瓦片。然后我们提供地图中心的纬度和经度以及初始缩放级别。对于你自己的地图，可能需要稍加试验才能得到正确的值，但对于这个示例，我们将设置地图的中心和缩放，使其能舒适地展示美国本土。

生成的地图如图 6-9 所示，为显示目击事件提供了基础。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_215_0.png)

**图 6-9：** 地图库可以基于地理坐标显示地图。

请注意，Stamen Design 和 OpenStreetMap 都获得了署名。根据 Stamen Design 的许可条款，这种署名是必须的。

### 步骤 5：添加目击事件

地图就位后，是时候添加各个 UFO 目击事件了。我们使用 spotlight 扩展来高亮显示这些位置，因此我们首先为地图创建一个 spotlight 图层。我们还需要设置 spotlight 效果的半径。与中心和缩放参数一样，这里也需要一些尝试和错误。

```
var layer = new SpotlightLayer();
layer.spotlight.radius = 15;
map.addLayer(layer);
```

现在我们可以遍历构成我们数据的目击事件数组了。对于每个目击事件，我们提取其位置的经纬度，并将该位置添加到 spotlight 图层中。

```
ufos.forEach(function(ufo) {
    layer.addLocation(new MM.Location(ufo.location[0], ufo.location[1]));
});
```



至此，我们的可视化工作已经完成。图 6-10 展示了据称在美国境内出现UFO的地点，背景氛围恰如其分地充满了神秘感。

## 美国本土重大UFO目击事件

![](img/ed03fa24c397ba7733b8b9b92bb2b106_216_0.png)

Map tiles by Stamen Design, under cc by 3.0. Data by OpenStreetMap, under cc by SA.

### 图 6-10：在地图库中添加图层可以突出显示地图上的特定区域。

## 集成功能完善的地图库

上一个示例中使用的 Modest Maps 库是一个适合简单地图可视化的优秀库，但它并不具备像 Google Maps 这样功能完善的服务所拥有的全部功能和支持。然而，有一个开源库确实提供了这些功能：Leaflet（http://leafletjs.com/）。在本示例中，我们将构建一个更复杂的可视化效果，使用基于 Leaflet 的地图。

在20世纪40年代，两家私营铁路公司在美国东南部争夺客运市场。竞争最直接的两条线路分别是银色彗星号（由海岸航空线公司运营）和南方人号（由南方铁路公司运营）。两条线路都服务于往返于纽约和阿拉巴马州伯明翰的旅客。南方人号最终取得成功的一个因素是其线路距离更短。南方人号的行程更快，这使南方铁路公司获得了竞争优势。让我们创建一个可视化效果来展示这一优势。

### 第一步：准备数据

我们可视化的数据很容易获取，即两条线路的时刻表。更精确的比较可能会考虑使用同一年的时刻表，但在本示例中，我们将使用南方人号1941年的时刻表（http://www.streamlinerschedules.com/concourse/track1/southerner194112.html）和银色彗星号1947年的时刻表（http://www.streamlinerschedules.com/concourse/track1/silvercomet194706.html），因为它们在互联网上很容易找到。时刻表仅包含站名，因此我们需要查找所有车站的纬度和经度值（例如使用 Google Maps），以便将它们放置在地图上。我们还可以计算各站之间的行驶时间差（以分钟为单位）。这些计算产生了两个数组，每列火车一个。

```
var seaboard = [
    { "stop": "Washington",
      "latitude": 38.895111, "longitude": -77.036667,
      "duration": 77 },
    { "stop": "Fredericksburg",
      "latitude": 38.301806, "longitude": -77.470833,
      "duration": 89 },
    { "stop": "Richmond",
      "latitude": 37.533333, "longitude": -77.466667,
      "duration": 29 },
    // Data set continues...
];
var southern = [
    { "stop": "Washington",
      "latitude": 38.895111, "longitude": -77.036667,
      "duration": 14 },
    { "stop": "Alexandria",
      "latitude": 38.804722, "longitude": -77.047222,
      "duration": 116 },
    { "stop": "Charlottesville",
      "latitude": 38.0299, "longitude": -78.479,
      "duration": 77 },
    // Data set continues...
];
```

### 第二步：设置网页和库

要将 Leaflet 地图添加到我们的网页中，我们需要引入该库及其配套的样式表。两者都可以通过内容分发网络获取，因此无需在我们自己的服务器上托管它们。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
    <link rel="stylesheet"
      href="http://cdn.leafletjs.com/leaflet-0.7.2/leaflet.css" />
  </head>
  <body>
    <div id="map"></div>
    <script
      src="http://cdn.leafletjs.com/leaflet-0.7.2/leaflet.js">
    </script>
  </body>
</html>
```

创建页面时，我们在❶处定义了一个用于放置地图的`<div>`容器。

### 第三步：绘制底图

银色彗星号和南方人号往返于纽约和伯明翰之间（南方人号甚至一路开到新奥尔良）。但与我们可视化相关的区域位于华盛顿特区和佐治亚州亚特兰大之间，因为这是两条线路唯一不同的路段；在其余旅程中，两条线路基本相同。因此，我们的地图将从西南方向的亚特兰大延伸到东北方向的华盛顿特区。通过一些试错，我们可以确定地图的最佳中心点和缩放级别。中心点定义了地图中心的经纬度，缩放级别决定了地图初始显示时覆盖的区域。创建地图对象时，我们为其提供包含元素的 id 以及这些参数。

```
var map = L.map("map", {
  center: [36.3, -80.2],
  zoom: 6
});
```

对于这个特定的可视化，缩放或平移地图没有太大意义，因此我们可以添加额外的选项来禁用这些交互操作。

```
var map = L.map("map", {
  center: [36.3, -80.2],
  maxBounds: [[ 33.23134852669881, -85.20996093749999],
               [ 39.16414104768742, -75.9814453125 ]],
  zoom: 6,
  minZoom: 6,
  maxZoom: 6,
  dragging: false,
  zoomControl: false,
  touchZoom: false,
  scrollWheelZoom: false,
  doubleClickZoom: false,
  boxZoom: false,
  keyboard: false
});
```

将最小缩放级别❶和最大缩放级别❷都设置为与初始缩放级别相等，即可禁用缩放功能。我们还在❸处禁用了屏幕上的缩放控件。其他缩放控件也同样被禁用（❹至❺）。对于平移操作，我们在❻处禁用了拖拽地图功能，在❼处禁用了键盘方向键。我们还指定了地图的经纬度边界范围（❽和❾）。

由于我们已禁用了用户平移或缩放地图的能力，还应确保鼠标悬停在地图上时不会误导用户。`leaflet.css`样式表默认启用了缩放和平移功能，因此将鼠标光标设置为"抓取"手形图标。我们可以通过自定义样式规则来覆盖该值。必须在引入`leaflet.css`文件之后定义此规则。

```
.leaflet-container {
    cursor: default;
}
```

与 Modest Maps 示例一样，我们的地图基于一组地图瓦片。有许多支持 Leaflet 的瓦片提供商；有些是开源的，有些是商业的。Leaflet 有一个演示页面（http://leaflet-extras.github.io/leaflet-providers/preview/），你可以用它来比较一些开源瓦片提供商。在我们的示例中，我们希望避免使用包含道路的瓦片，因为20世纪40年代的公路网络与现在有很大不同。Esri 提供了一套中性的 WorldGrayCanvas 瓦片，非常适合我们的可视化。它确实包含了当前的县界，而一些县的边界自20世纪40年代以来可能已经发生变化。在本示例中，我们不必担心这个细节，但在任何正式的可视化项目中你可能需要考虑这一点。Leaflet 的 API 让我们可以用一条语句创建瓦片图层并将其添加到地图中。Leaflet 内置了处理归属信息的选项，因此我们可以确保适当地标注瓦片来源。

```
L.tileLayer("http://server.arcgisonline.com/ArcGIS/rest/services/"
    "Canvas/World_Light_Gray_Base/MapServer/tile/{z}/{y}/{x}", {
        attribution: "Tiles &copy; Esri &mdash; Esri, DeLorme, NAVTEQ",
        maxZoom: 16
    }).addTo(map);
```

注意❶处的`maxZoom`选项表示该特定瓦片集可用的最大缩放级别。该值与我们为地图允许的缩放级别无关。

有了地图和底图图层，我们就为可视化打下了良好的基础（参见图 6-11）。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_220_0.png)

### 图 6-11：底图层为可视化提供了画布。

### 第四步：将路线添加到地图中

在可视化的下一步中，我们希望在地图上显示两条路线。首先，我们将简单地在地图上绘制每条路线。然后，我们将添加一个动画，同时追踪两条路线，以展示哪条更快。

Leaflet 库包含一个函数，正好满足我们绘制每条路线的需求：`polyline()`将一系列由端点经纬度定义的线段连接起来，并为在地图上显示做好准备。我们的数据集包含了每条路线各站点的地理坐标，因此我们可以使用 JavaScript 的 `map()` 方法为 Leaflet 格式化这些值。以银色彗星号为例，以下语句提取其各站点数据。

```
seaboard.map(function(stop) {
    return [stop.latitude, stop.longitude]
})
```

此语句返回一个经纬度对数组：

```
[
    [38.895111,-77.036667],
    [38.301806,-77.470833],
    [37.533333,-77.466667]
]
```



```
[37.533333,-77.466667],
[37.21295,-77.400417],
/* Data set continues... */
]
```

该结果是 `polyline()` 函数的完美输入。我们将为每条路线使用它。通过 options，我们可以为线条指定颜色，我们将使其与该时期相关铁路的官方颜色相匹配。我们还通过将 `clickable` 选项设置为 `false` 来表明点击这些线条时没有任何功能。

```
L.polyline(
    seaboard.map(function(stop) {return [stop.latitude, stop.longitude]}),
    {color: "#88020B", weight: 1, clickable: false}
).addTo(map);

L.polyline(
    southern.map(function(stop) {return [stop.latitude, stop.longitude]}),
    {color: "#106634", weight: 1, clickable: false}
).addTo(map);
```

有了这些补充，图 6-12 中显示的视觉效果开始传达出两条路线的相对距离。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_221_0.png)

**图 6-12：** 额外的地图图层向画布添加了数据。

### 步骤 5：添加动画控制

接下来，我们将为这两条路线制作动画。这不仅能强调短路线的竞争优势，还能让可视化效果变得更有趣、更吸引人。我们肯定希望让用户能够启动和停止动画，因此我们的地图需要一个控制按钮。Leaflet 库本身没有自带的动画控制，但该库提供了大量对自定义的支持。这种支持的一部分是一个通用的 **Control** 对象。我们可以通过创建该对象并对其进行扩展来创建一个动画控制。

```
L.Control.Animate = L.Control.extend({
    // 自定义代码放在这里
});
```

接下来，我们定义自定义控制的 options。这些选项包括它在地图上的位置、其状态下的文本和工具提示（title），以及在动画开始或停止时调用的函数。我们在如下的 **options** 对象中定义这些内容，这样 Leaflet 就可以将它们集成到其常规功能中。

```
L.Control.Animate = L.Control.extend({
    options: {
        position: "topleft",
        animateStartText: "▶",
        animateStartTitle: "Start Animation",
        animatePauseText: "■",
        animatePauseTitle: "Pause Animation",
        animateResumeText: "▶",
        animateResumeTitle: "Resume Animation",
        animateStartFn: null,
        animateStopFn: null
    },
```

在我们的示例中，我们使用了 UTF-8 字符作为播放和暂停控制。在生产环境的可视化中，您可能会考虑使用图标字体或图像，以便最大限度地控制外观。

我们的动画控制还需要一个 **onAdd()** 方法，以便 Leaflet 在将控制添加到地图时调用。该方法构建控制的 HTML 标记并将其返回给调用者。

```
onAdd: function () {
    var animateName = "leaflet-control-animate",
        container = L.DomUtil.create(
            "div", animateName + " leaflet-bar"),
        options = this.options;

    this._button = this._createButton(
        this.options.animateStartText,
        this.options.animateStartTitle,
        animateName,
        container,
        this._clicked);

    return container;
  },
```

我们对 `onAdd()` 的实现分两个阶段构建标记。首先，从 ① 开始，它创建一个 `<div>` 元素并为其赋予两个类：`leaflet-control-animate` 和 `leaflet-bar`。第一个类是我们动画控制独有的，我们可以用它来为我们的控制单独应用 CSS 规则。第二个类是 Leaflet 为所有工具栏定义的通用类。通过将其添加到动画控制中，我们使该控制与其他 Leaflet 控制保持一致。请注意，Leaflet 在 ① 处提供了 `L.DomUtil.create()` 方法来处理创建元素的细节。

`onAdd()` 的第二部分是在这个 `<div>` 容器内创建一个按钮元素。大部分工作发生在 ② 处的 `_createButton()` 函数中，我们稍后将详细分析。该函数的参数包括：

- 按钮的文本
- 鼠标悬停在按钮上时显示的工具提示（title）
- 应用于按钮的 CSS 类
- 插入按钮的容器
- 按钮被点击时调用的函数

如果您好奇为什么这个函数的名称以底线 (`_`) 开头，那是 Leaflet 对私有方法（和属性）的约定。并没有强制要求遵循，但这样做会让熟悉 Leaflet 的人更容易理解我们的代码。

`_createButton()` 方法本身依赖于 Leaflet 的实用函数。

```
_createButton: function (html, title, className, container, callback) {
    var link = L.DomUtil.create("a", className, container);
    link.innerHTML = html;
    link.href = "#";
    link.title = title;

    L.DomEvent
      .on(link, "mousedown dblclick", L.DomEvent.stopPropagation)
      .on(link, "click", L.DomEvent.stop)
      .on(link, "click", callback, this);

    return link;
  },
```

首先，它创建了一个具有指定文本、标题和类的 `<a>` 元素作为按钮，并将其创建在相应的容器中（从 ① 到 ②）。然后，它将几个事件绑定到这个 `<a>` 元素上。首先，它在 ③ 处忽略初始的 `mousedown` 和双击事件。它还防止单次点击事件在文档树中向上传播，并阻止其执行默认行为（在 ⊘ 处）。最后，它在 ⊘ 处的 `click` 事件上执行回调函数。

回调函数本身是我们的下一个任务。

```
_running: false,

_clicked: function() {
    if (this._running) {
        if (this.options.animateStopFn) {
            this.options.animateStopFn();
        }
        this.button.innerHTML = this.options.animateResumeText;
        this.button.title = this.options.animateResumeTitle;
    } else {
        if (this.options.animateStartFn) {
            this.options.animateStartFn();
        }
        this.button.innerHTML = this.options.animatePauseText;
        this.button.title = this.options.animatePauseTitle;
    }
    this._running = !this._running;
},
```

在进入函数之前，我们添加了一个状态变量 (`_running`) 来跟踪动画当前是否在运行。它在 ⊘ 处初始状态为停止。然后，我们的回调函数首先在 ➋ 处检查此变量。如果 `_running` 为 `true`，这意味着动画正在运行且刚刚被当前点击暂停，因此它会更改控制按钮以表明再次点击将恢复动画。如果动画不在运行，回调函数则执行相反操作：更改控制按钮以表明下一次点击将暂停它。在两种情况下，如果存在相应的控制函数，回调函数都会执行该函数。最后，它将 `_running` 的状态设置为其补值（取反）。

自定义控制的最后一部分是添加一个 `reset()` 方法来清除动画。此函数将控制按钮恢复到初始状态。

```
reset: function() {
    this._running = false;
    this.button.innerHTML = this.options.animateStartText;
    this.button.title = this.options.animateStartTitle;
}
}));
```

为了将我们的自定义控制完全集成到 Leaflet 架构中，我们在 `L.control` 对象中添加一个函数。遵循 Leaflet 的约定，该函数的名称以小写字母开头，但除此以外与我们控制的名称完全相同。

```
L.control.animate = function (options) {
    return new L.Control.Animate(options);
};
```

定义这个最后的函数让我们能够使用常见的 Leaflet 语法来创建控制。

```
L.control.animate().addTo(map);
```

这与我们之前在图层和折线（polylines）中看到的语法相同。

### 步骤 6：准备动画

有了便捷的用户控制，我们现在可以开始制作动画本身了。虽然这个特定的动画并不特别耗资源，但我们仍然可以遵循最佳实践，尽可能多地提前计算。由于我们要为两条路线制作动画，我们将定义一个函数，它可以为任何输入的路线构建动画。第二个参数将指定 `polyline` 的 options。该函数将返回一个由分钟索引的 `polyline` 路径数组。您可以在接下来的内容中看到该函数的基本结构。

```
var buildAnimation = function(route, options) {
    var animation = [];

    // 构建 polylines 的代码

    return animation;
}
```

数组中的第一个元素将是路线第一分钟的 `polyline`。我们将在 `animation` 变量中构建整个数组。

为了构建路径，我们迭代路线上的所有站点（stops）。

```
for (var stopIdx=0, prevStops=[];
         stopIdx < route.length-1; stopIdx++) {
    // 计算当前站点与下一个站点之间步长的代码
}
```

我们希望跟踪所有已经经过的站点，因此我们在 ① 处定义了 `prevStops` 数组并将其初始化为空。每次迭代计算从当前站点到下一个站点的动画步骤。不需要超出路线上的最后一个站点，因此我们在倒数第二个站点处终止循环 (`stopIdx < route.length-1;`)。

当我们开始计算从当前站点开始的路径时，我们将该站点和下一个站点存储在局部变量中，并将当前站点添加到记录之前站点的 `prevStops` 数组中。



```javascript
var stop = route[stopIdx];
var nextStop = route[stopIdx+1]
prevStops.push([stop.latitude, stop.longitude]);
```

在我们的数据集中的每个停靠点，`duration` 属性存储了到达下一个停靠点所需的分钟数。我们将使用接下来的一个内部循环，从 1 计数到该值。

```javascript
for (var minutes = 1; minutes <= stop.duration; minutes++) {
    var position = [
        stop.latitude +
        (nextStop.latitude - stop.latitude) *
        (minutes/stop.duration),
        stop.longitude +
        (nextStop.longitude - stop.longitude) *
        (minutes/stop.duration)
    ];
    animation.push(
        L.polyline(prevStops.concat([position]), options)
    );
}
```

在循环内部，我们使用简单的线性插值来计算对应时间的坐标位置。将该位置追加到 `prevStops` 数组后，即形成了该时间点的折线路径。这段代码根据路径创建一条折线，并将其添加到动画数组中。

当我们使用数组的 `concat()` 方法时，我们将位置数组嵌入到另一个数组对象中。这样可以防止 `concat()` 在追加之前将位置数组展平。您可以在以下示例中看到区别，后者才是我们想要的结果。

```javascript
[[1,2], [3,4]].concat([5,6]);  // => [[1,2], [3,4], 5, 6]
[[1,2], [3,4]].concat([[5,6]]); // => [[1,2], [3,4], [5,6]]
```

### 第 7 步：使路线动画化

现在终于到了执行动画的时候。为了初始化动画，我们创建一个数组来存放两条路线。

```javascript
var routeAnimations = [
    buildAnimation(seaboard,
        {clickable: false, color: "#88020B", weight: 8, opacity: 1.0}
    ),
    buildAnimation(southern,
        {clickable: false, color: "#106634", weight: 8, opacity: 1.0}
    )
];
```

接下来，我们计算动画步骤的最大数量。这就是两个动画数组长度中的最小值。

```javascript
var maxSteps = Math.min.apply(null,
    routeAnimations.map(function(animation) {
        return animation.length
    })
);
```

这个语句在寻找最小长度时看起来可能过于复杂，但它可以适用于任意数量的路线。如果将来我们决定在地图上增加第三条路线的动画，我们就无需修改代码。理解这个语句的最佳方式是从中间开始向外推导。以下片段将路线动画数组转换为长度数组，具体为 `[870,775]`：

```javascript
routeAnimations.map(function(animation) {return animation.length})
```

为了在数组中找到最小值，我们使用 `Math.min()` 函数，但该函数要求参数是逗号分隔的参数列表而非数组。`apply()` 方法（适用于任何 JavaScript 函数）可以将数组转换为逗号分隔的列表。它的第一个参数是函数的上下文，在我们的案例中无关紧要，所以我们传递 `null`。

动画通过 `step` 变量跟踪当前状态，我们将其初始化为 0。

```javascript
var step = 0;
```

`animateStep()` 函数处理动画中的每一步。该函数分为四个部分。

```javascript
var animateStep = function() {
    // 绘制动画的下一步
}
```

首先，我们检查这是否是动画的极第一步。

```javascript
if (step > 0) {
    routeAnimations.forEach(function(animation) {
        map.removeLayer(animation[step-1]);
    });
}
```

如果不是，`step` 将大于零，我们可以在 ① 处从地图上移除上一步的折线。

接下来，我们检查是否已经到达动画末尾。如果是，则将动画重新启动回第 0 步。

```javascript
if (step === maxSteps) {
    step = 0;
}
```

第三部分，我们将当前步骤的折线添加到地图中。

```javascript
routeAnimations.forEach(function(animation) {
    map.addLayer(animation[step]);
});
```

最后，如果已到达动画末尾，我们返回 `true`。

```javascript
return ++step === maxSteps;
```

我们将在一个 JavaScript 定时器中重复执行此步骤函数，如下所示。

```javascript
var interval = null;
var animate = function() {
    interval = window.setInterval(function() {
        if (animateStep()) {
            window.clearInterval(interval);
            control.reset();
        }
    }, 30);
}
var pause = function() {
    window.clearInterval(interval);
}
```

我们使用一个变量来保持对该定时器的引用，并添加启动和停止它的函数。在 `animate()` 函数中，我们在 ❶ 处检查 `animateStep()` 的返回值。当它返回 `true` 时，动画完成，因此我们清除定时器并重置控件（我们很快会看到该控件是在哪里定义的）。❷ 处的 `pause()` 函数停止定时器。

现在我们只需要使用在第 5 步中创建的对象来定义动画控件。

```javascript
var control = L.control.animate({
    animateStartFn: animate,
    animateStopFn: pause
});
control.addTo(map);
```

一旦将其添加到地图中，用户就可以激活动画。

### 第 8 步：为停靠点创建标签

在结束动画之前，我们将为每个火车停靠点添加一些标签。为了强调时间的推移，当动画到达相应停靠点时，我们将显示每个标签。为此，我们将使用一个特殊对象创建标签；然后创建将标签添加到地图的方法；最后，为了完善标签对象，我们将添加获取或设置标签状态的方法。

由于 Leaflet 没有预定义的标签对象，我们可以再次创建自己的自定义对象。我们从基础的 Leaflet 类开始。

```javascript
L.Label = L.Class.extend({
    // 实现 Label 对象
});
```

我们的 `Label` 对象接受地图位置、标签文本和任何选项作为参数。接下来，我们扩展 Leaflet 类的 `initialize()` 方法来处理这些参数。

```javascript
initialize: function(latLng, label, options) {
    this._latlng = latlng;
    this._label = label;
    L.Util.setOptions(this, options);
    this._status = "hidden";
},
```

对于位置和文本，我们只需保存它们的值以供以后使用。对于选项，我们在 ① 处使用 Leaflet 工具类以轻松支持默认值。该对象包含一个变量来跟踪其状态。最初所有标签都是隐藏的，因此在 ② 处对 `this._status` 进行了相应的初始化。

接下来，我们使用 `options` 属性定义默认选项值。

```javascript
options: {
    offset: new L.Point(0, 0)
},
```

我们的标签唯一需要的选项是标准位置的偏移量。默认情况下，x 和 y 坐标的偏移量均为 0。

这个 `options` 属性结合 `initialize` 方法中对 `L.Util.setOptions` 的调用，为偏移量建立了一个默认值 (0,0)，在创建 `Label` 对象时可以轻松覆盖。

接下来，我们编写将标签添加到地图的方法。

```javascript
onAdd: function(map) {
    this._container = L.DomUtil.create("div", "leaflet-label");
    this._container.style.lineHeight = "0";
    this._container.style.opacity = "0";
    map.getPanes().markerPane.appendChild(this._container);
    this._container.innerHTML = this._label;

    var position = map.latLngToLayerPoint(this._latlng);
    position = new L.Point(
        position.x + this.options.offset.x,
        position.y + this.options.offset.y
    );
    L.DomUtil.setPosition(this._container, position);
},
```

此方法执行以下操作：

- 1. 在 ❶ 处创建一个具有 CSS 类 `leaflet-label` 的新 `<div>` 元素
- 2. 在 ❷ 处将该元素的 `line-height` 设置为 0，以解决 Leaflet 计算位置方式中的一个怪癖
- 3. 在 ❸ 处将元素的 `opacity` 设置为 0，以匹配其初始的 `hidden` 状态
- 4. 在 ❹ 处将新元素添加到地图的 `markerPane` 层中
- 5. 在 ❺ 处将元素的内容设置为标签文本
- 6. 在 ❻ 处使用其定义的经纬度为标签计算一个位置，然后在 ❼ 至 ❽ 处根据偏移量进行调整
- 7. 在 ❾ 处将元素定位在地图上

> **注意：步骤 2——将 `line-height` 设置为 0——是为了解决 Leaflet 在地图上定位元素时使用的方法中存在的问题。具体来说，Leaflet 没有考虑同一父容器中的其他元素。通过将所有元素的行高设置为 0，我们可以抵消这种影响，从而使计算出的位置正确。**

最后，我们添加获取和设置标签状态的方法。如下代码所示，我们的标签可以有三种不同的状态值，这些值决定了标签的透明度。

```javascript
    getStatus: function() {
        return this._status;
    },
    setStatus: function(status) {
        switch (status) {
            case "hidden":
                this._status = "hidden";
                this._container.style.opacity = "0";
                break;
            case "shown":
                this._status = "shown";
                this._container.style.opacity = "1";
                break;
            case "dimmed":
                this._status = "dimmed";
                this._container.style.opacity = "0.5";
                break;
        }
    }
```



我们加入了调整标签位置的选项，因为并非所有标签在精确位于车站的经纬度时看起来都美观。大多数标签通过轻微偏移，可以避免与路线折线、底图瓦片上的文本或其他标签产生干扰。对于像本例这样的自定义可视化，没有什么能替代不断的尝试与调整。我们将通过在数据集中添加另一个偏移字段来记录每个标签的这些调整值。增强后的数据集可能如下所示：

```javascript
var seaboard = [
  { "stop": "Washington",   "offset": [-30,-10], /* Data continues... */ },
  { "stop": "Fredericksburg", "offset": [  6,  4], /* Data continues... */ },
  { "stop": "Richmond",      "offset": [  6,  4], /* Data continues... */ },
  // Data set continues...
```

## 第 9 步：构建标签动画

为了创建标签动画，我们可以再次遍历列车的路线。因为我们有不止一条路线，使用一个通用函数可以让我们避免重复代码。正如在下面的代码中所见，我们没有为函数使用固定数量的参数。相反，我们允许调用者传入任意数量的独立路线。所有这些输入参数都将存储在 `arguments` 对象中。

`arguments` 对象看起来非常像 JavaScript 数组。它有一个 `length` 属性，并且我们可以使用例如 `arguments[0]` 来访问单个元素。遗憾的是，该对象并非真正的数组，因此我们无法在它上面使用便捷的数组方法（例如 `forEach`）。作为一种权宜之计，接下来的 `buildLabelAnimation()` 函数中的第一条语句依赖于一个简单技巧，将 `arguments` 对象转换为真正的 `args` 数组。

```javascript
var buildLabelAnimation = function() {
  var args = Array.prototype.slice.call(arguments),
      labels = [];

  // Calculate label animation values

  return labels;
}
```

虽然写法有些啰嗦，但 ❶ 处的语句实际上是在 `arguments` 上执行了 `slice()` 方法。该操作将 `arguments` 克隆为一个真正的数组。

> **注意：** 同样的技巧适用于几乎所有 JavaScript 的“类数组（array-like）”对象。你通常可以使用它将它们转换为真正的数组。

路线转换为数组后，无论路线数量多少，我们都可以使用 `forEach` 来遍历所有路线。

```javascript
args.forEach(function(route) {
    var minutes = 0;
    route.forEach(function(stop, idx) {
        // Process each stop on the route
    });
});
```

当我们开始处理每条路线时，将 `minutes` 值设为 0。然后我们可以再次使用 `forEach` 来遍历路线上的所有站点。

```javascript
route.forEach(function(stop, idx) {
    if (idx !== 0 && idx < route.length-1) {
        ❶ var label = new L.Label(
            [stop.latitude, stop.longitude],
            stop.stop,
            {offset: new L.Point(stop.offset[0], stop.offset[1])}
        );
        map.addLayer(label);
        ❷ labels.push(
            {minutes: minutes, label: label, status: "shown"}
        );
        ❸ labels.push(
            {minutes: minutes+50, label: label, status: "dimmed"}
        );
    }
    minutes += stop.duration;
});
```

对于路线中的每个站点，我们首先检查该站点是否为第一个或最后一个。如果是，我们不想为该站点制作标签动画。否则，我们在 ❶ 处创建一个新的 `Label` 对象并将其添加到地图中。然后我们将该 `Label` 对象追加到用于累积标签动画数据的 `labels` 数组中。请注意，每个标签都会被添加到该数组中两次。第一次添加 ❷ 是在动画到达该站点时；在这种情况下，我们将其状态设为 `shown`。我们还会在 50 分钟后（❸）将标签添加到数组中，这次状态为 `dimmed`。当我们执行动画时，它会在路线首次到达车站时显示标签，然后在稍后将其变暗。

一旦遍历完所有路线，我们的 `labels` 数组将指示每个标签应在何时更改状态。不过，此时标签并未按照动画状态变化的顺序排列。为了修复这个问题，我们按时间递增顺序对数组进行排序。

```javascript
labels.sort(function(a,b) {return a.minutes - b.minutes;})
```

要使用这个新函数，我们调用它并传入所有需要制作动画的路线。

```javascript
var labels = buildLabelAnimation(seaboard, southern);
```

因为我们不对任何路线的起点（华盛顿特区）或终点（亚特兰大）制作动画，所以我们可以从一开始就将它们显示在地图上。我们可以从任何路线中获取坐标；以下示例使用了 `seaboard` 数据集。

```javascript
var start = seaboard[0];
var label = new L.Label(
    [start.latitude, start.longitude],
    start.stop,
    {offset: new L.Point(start.offset[0], start.offset[1])}
);
map.addLayer(label);
label.setStatus("shown");

var finish = seaboard[seaboard.length-1];
label = new L.Label(
    [finish.latitude, finish.longitude],
    finish.stop,
    {offset: new L.Point(finish.offset[0], finish.offset[1])}
);
map.addLayer(label);
label.setStatus("shown");
```

## 第 10 步：将标签动画合并到动画步骤中

现在标签动画数据已经就绪，我们可以对动画函数进行一些调整，以便同时包含标签和折线路径。第一个改变是决定何时结束动画。因为我们在路线经过站点一段时间后才会将标签变暗，所以不能简单地在所有路径绘制完成后就停止，否则可能会留下一些未变暗的标签。我们需要单独的变量来存储每个动画的步数，而总动画步数将取其中的最大值。

```javascript
var maxPathSteps = Math.min.apply(null,
    routeAnimations.map(function(animation) {
        return animation.length
    })
);
var maxLabelSteps = labels[labels.length-1].minutes;
var maxSteps = Math.max(maxPathSteps, maxLabelSteps);
```

我们还需要一份标签动画数据的副本，以便在动画过程中将其销毁，同时保持原始数据完整。我们不想销毁原始数据，这样用户在需要时可以重新播放动画。复制 JavaScript 数组最简单的方法是调用其 `slice(0)` 方法。

- **注意：** 我们不能简单地使用赋值语句（`var labelAnimation = labels`）来复制数组。在 JavaScript 中，这条语句仅仅是将 `labelAnimation` 设置为引用与 `labels` 相同的实际数组。对前者所做的任何更改也会影响到后者。

```javascript
var labelAnimation = labels.slice(0);
```

动画步进函数本身需要一些额外的代码来处理标签。它现在将包含五个主要部分；我们将在接下来的代码中逐一讲解。我们的第一个调整是确保代码仅在仍向地图添加路径时才移除之前的折线路径。这仅在 `step` 小于 `maxPathSteps` 时成立。

```javascript
if (step > 0 && step < maxPathSteps) {
    routeAnimations.forEach(function(animation) {
        map.removeLayer(animation[step-1]);
    });
}
```

下一个代码块处理用户重新播放动画的情况。

```javascript
if (step === maxSteps) {
    routeAnimations.forEach(function(animation) {
        map.removeLayer(animation[maxPathSteps-1]);
    });
    labelAnimation = labels.slice(0);
    labelAnimation.forEach(function(label) {
        label.label.setStatus("hidden");
    });
    step = 0;
}
```

当动画重新播放时，`step` 值仍将被设置为上一次动画的 `maxSteps`。为了重置动画，我们移除每条路线的最后一段折线路径（1 到 2），创建标签动画数据的新副本（3），并隐藏所有标签（4 到 5）。我们还将 `step` 变量重置为 0（6）。

第三个代码块是一个全新的代码块，用于制作标签动画。

```javascript
while (labelAnimation.length && step === labelAnimation[0].minutes) {
    var label = labelAnimation[0].label;
    if (step < maxPathSteps || label.getStatus() === "shown") {
        label.setStatus(labelAnimation[0].status);
    }
    labelAnimation.shift();
}
```

该代码块查看 `labelAnimation` 数组中的第一个元素（如果存在）。如果该元素的时间值（其 `minutes` 属性）与动画步数相同，我们则检查是否需要处理它。当我们仍在添加路径时，我们总是处理标签动画。但如果路径已绘制完成，我们仅处理那些已经显示的标签动画。一旦处理完 `labelAnimation` 中的第一个元素，我们就将其从数组中移除（使用 `shift()` 方法）。



并再次检查。我们必须持续检查，以防多个标签动画操作被同时调度。

前面的代码解释了关于我们的标签动画准备工作的几点。首先，因为我们对标签动画进行了排序，所以我们只需要查看该数组中的第一个元素。这比遍历整个数组要高效得多。其次，因为我们操作的是标签动画数组的副本而非原始数组，所以在处理完元素后安全地移除它们是可行的。

既然我们已经处理完所有标签动画，我们可以回到折线路径上。只要还有需要动画处理的路径，我们就像之前那样将它们添加到地图中。

```
if (step < maxPathSteps) {
    routeAnimations.forEach(function(animation) {
        map.addLayer(animation[step]);
    });
}
```

我们动画步进函数中的最后一个代码块与之前相同。我们返回动画是否完成的指示。

```
return ++step === maxSteps;
```

我们还可以对动画进行一项改进，这次是通过巧妙地使用一点 CSS。因为我们使用 opacity 属性来改变标签的状态，所以我们可以为该属性定义一个 CSS transition，这样任何变化就不会那么突兀。

```
.leaflet-label {
    -webkit-transition: opacity .5s ease-in-out;
    -moz-transition: opacity .5s ease-in-out;
    -ms-transition: opacity .5s ease-in-out;
    -o-transition: opacity .5s ease-in-out;
    transition: opacity .5s ease-in-out;
}
```

为了兼容所有流行的浏览器，我们使用了相应的浏览器前缀，但该规则的效果是一致的。每当浏览器更改 leaflet-label 类内元素的不透明度时，它将在 500 毫秒内平滑地过渡。这种过渡可以防止标签动画过多地分散用户对路径动画（这是可视化主要效果）的注意力。

## 步骤 11：添加标题

要完成可视化，我们只需要一个标题和一点说明。我们可以像之前构建动画控件那样，将标题构建为一个 Leaflet 控件。这样做的代码非常直接。

```
L.Control.Title = L.Control.extend({
    options: {
        position: "topleft"
    },

    initialize: function (title, options) {
        L.setOptions(this, options);
        this._title = title;
    },

    onAdd: function (map) {
        var container = L.DomUtil.create("div", "leaflet-control-title");
        container.innerHTML = this._title;
        return container;
    }
});

L.control.title = function(title, options) {
    return new L.Control.Title(title, options);
};
```

我们提供了一个默认位置在地图左上角 (❶)，并接受一个标题字符串作为初始化参数 (❷)。在 ❸ 处，我们使该标题字符串在添加到地图时成为控件的 innerHTML。
现在我们可以使用以下代码创建一个具有所需内容的标题对象，并立即将其添加到地图。这是一个简单的实现；图 6-13 包含一些额外的信息。

```
L.control.title("地理作为竞争优势").addTo(map);
```

要设置标题的外观，我们可以为 leaflet-control-title 类的子元素定义 CSS 规则。
至此，我们得到了图 6-13 中两条火车路线的交互式可视化。用户可以清楚地看到，“南方人”号从华盛顿到亚特兰大的路线更快。

## 地理作为竞争优势

在 1940 年代，南方铁路公司的“南方人”号 (—) 的路线比竞争者海岸航空线公司的“银彗星”号 (- - -) 更短。乘坐“南方人”号的乘客预计比“银彗星”号的乘客早到 90 多分钟。

点击播放按钮，追踪两列火车在美国华盛顿特区和乔治亚州亚特兰大之间的旅程。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_237_0.png)

**图 6-13：** 在浏览器中使用地图库构建的地图可以利用交互性来增加趣味性。

## 总结

在本章中，我们研究了几个基于地图的可视化示例。在前两个示例中，地理区域是可视化的主要对象，我们构建了等值区域图来比较和对比这些区域。地图字体快捷方便，但前提是可视化所需的区域有相应的字体。虽然通常需要付出更多努力，但如果我们使用 SVG 创建自定义地图，就能对地图区域拥有更多的控制权。与其他图像格式不同，SVG 可以通过 CSS 和 JavaScript 在网页中轻松操作。
本章还探讨了基于传统地图库的示例。当你的数据集包含经纬度值时，地图库尤其方便，因为库会处理将这些点定位在二维投影上所需的复杂数学计算。正如我们所见，一些库相对简单，但完全能够映射数据集。像 Leaflet 这样功能齐全的库提供了更强大的功能和可定制性，我们正是依赖这种可扩展性来创建自定义的动画地图。

# 7 使用 D3.js 进行自定义可视化

在本书中，我们已经看到了许多为特定类型可视化而设计的 JavaScript 库。如果你的网页需要某种类型的可视化，并且有一个库可以创建它，那么使用该库通常是创建可视化的最快、最简单的方法。然而，这类库也有缺点。它们都对可视化应如何呈现和运作做出了假设，尽管提供了配置选项，但你并不能完全控制结果。有时，这种权衡是不可接受的。

在本章中，我们将探讨一种完全不同的 JavaScript 可视化方法，这种方法允许我们发挥创造力并完全控制结果。正如你可能预料的那样，这种方法并不总是像添加一个图表库并提供数据那样简单。幸运的是，有一个非常强大的 JavaScript 库可以帮助：D3.js (http://d3js.org/)。D3.js 不提供预定义的可视化，如图表、图形或地图。相反，它是一个数据可视化工具箱，为你提供创建自己的图表、图形、地图等的工具。

为了领略 D3.js 的一些强大功能，我们将进行一次快速浏览。本章的示例包括：

-   为特定数据调整传统图表类型
-   构建能响应用户交互的力导向图
-   使用高质量的 SVG 显示基于地图的数据
-   创建完全自定义的可视化

## 调整传统图表类型

D3.js 与其他 JavaScript 库最显著的区别在于其理念。D3.js 不是一个用于创建预定义图表和可视化的工具。相反，它是一个帮助你创建任何可视化的库，包括自定义和独特的呈现方式。使用 D3.js 创建标准图表需要付出更多努力，但使用它，我们不受限于标准图表。为了了解 D3.js 的工作原理，我们可以创建一个用典型图表库无法实现的自定义图表。

在这个例子中，我们将可视化现代物理学最重要的发现之一——哈勃定律。根据该定律，宇宙正在膨胀，因此，我们感知到的遥远星系的移动速度根据它们与我们的距离而变化。更准确地说，哈勃定律提出，这种速度的变化，或称频移，是距离的线性函数。为了可视化该定律，我们可以绘制多个星系的速度变化（称为红移速度）与距离的图表。如果哈勃是正确的，图表看起来应该像一条直线。对于我们的数据，我们将使用哈勃 1929 年原始论文 (http://www.pnas.org/content/15/3/168.full) 中的星系和星系团，但距离和红移速度的值已更新为当前值。

到目前为止，这项任务似乎很适合散点图。距离可以作为 x 轴，速度作为 y 轴。不过有一个转折：物理学家实际上并不知道我们绘制的那些距离或速度的具体值，至少不完全知道。他们能做的最好的就是估计这些值，而两者都存在误差的可能性。但这并不是放弃努力的理由。事实上，数值中的潜在误差可能是我们在可视化中要强调的一个重要方面。为此



因此，我们不会将每个值绘制为一个点。相反，我们将将其显示为一个方框，方框的尺寸将对应于该值的潜在误差。这种方法在散点图中并不常见，但 D3.js 可以轻松实现。

## 第 1 步：准备数据

以下是我们根据近期估算得出的图表数据。

| 星云/星团 | 距离 (Mpc) | 红移速度 (km/s) |
| :--- | :--- | :--- |
| NGC 6822 | 0.500±0.010 | 57±2 |
| NGC 221 | 0.763±0.024 | 200±6 |
| NGC 598 | 0.835±0.105 | 179±3 |
| NGC 4736 | 4.900±0.400 | 308±1 |
| NGC 5457 | 6.400±0.500 | 241±2 |
| NGC 4258 | 7.000±0.500 | 448±3 |
| NGC 5194 | 7.100±1.200 | 463±3 |
| NGC 4826 | 7.400±0.610 | 408±4 |
| NGC 3627 | 11.000±1.500 | 727±3 |
| NGC 7331 | 12.200±1.000 | 816±1 |
| NGC 4486 | 16.400±0.500 | 1307±7 |
| NGC 4649 | 16.800±1.200 | 1117±6 |
| NGC 4472 | 17.100±1.200 | 729±2 |

我们可以使用以下 JavaScript 数组来表示这些数据。

```javascript
hubble_data = [
  { nebulae: "NGC 6822", distance: 0.500, distance_error: 0.010,
    velocity: 57, velocity_error: 2, },
  { nebulae: "NGC 221", distance: 0.763, distance_error: 0.024,
    velocity: 200, velocity_error: 6, },
  { nebulae: "NGC 598", distance: 0.835, distance_error: 0.105,
    velocity: 179, velocity_error: 3, },
  // Data set continues...
```

## 第 2 步：设置网页

D3.js 不依赖于任何其他库，并且在大多数 CDN 上都可以获取。我们唯一需要做的就是将其包含在页面中。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="container"></div>
    <script
      src="//cdnjs.cloudflare.com/ajax/libs/d3/3.4.6/d3.min.js">
    </script>
  </body>
</html>
```

我们在 ❷ 处引入了 D3.js，并在 ❶ 处设置了一个 id 为 "container" 的 `<div>` 来承载我们的可视化图表。

## 第 3 步：为可视化创建舞台

与高级库不同，D3.js 不会自动在页面上绘制可视化内容。我们必须自己来完成。不过，作为付出额外努力的回报，我们可以自由选择自己的绘图技术。我们可以遵循本书中大多数库采用的方法，使用 HTML5 的 `<canvas>` 元素，或者简单地使用原生 HTML。然而，既然我们在第 6 章中已经看到了它的实际应用，对于我们的图表来说，使用 SVG 似乎是最好的方法。因此，我们图表的根节点将是一个 `<svg>` 元素，我们需要将其添加到页面中。我们可以同时使用属性来定义它的尺寸。

如果我们使用 jQuery，可能会这样做：

```javascript
var svg = $("<svg>").attr("height", height).attr("width", width);
$("#container").append(svg);
```

使用 D3.js，我们的代码非常相似：

```javascript
var svg = d3.select("#container").append("svg")
    .attr("height", height)
    .attr("width", width);
```

通过这个语句，我们选择了容器，向其追加了一个 `<svg>` 元素，并设置了该 `<svg>` 元素的属性。这个语句凸显了 D3.js 和 jQuery 之间的一个重要区别，而这经常让刚开始使用 D3.js 的开发人员感到困惑。在 jQuery 中，`append()` 方法返回的是*原始选择集*，以便你可以继续对该选择集进行操作。具体来说，`$("#container").append(svg)` 返回的是 `$("#container")`。

而 D3.js 的 `append()` 则返回一个*不同的选择集*，即新追加的元素。因此，`d3.select("#container").append("svg")` 返回的不是容器选择集，而是新 `<svg>` 元素的选择集。随后的 `attr()` 调用因此应用于 `<svg>` 元素，而不是 "#container"。

## 第 4 步：控制图表尺寸

到目前为止，我们还没有指定图表高度和宽度的实际值；我们只使用了 `height` 和 `width` 变量。将尺寸存储在变量中会非常方便，并且便于在可视化中加入页边距（margins）。以下代码设置了这些尺寸；其形式是 D3.js 可视化中的一种通用惯例。

```javascript
var margin = {top: 20, right: 20, bottom: 30, left: 40},
    width = 640 - margin.left - margin.right,
    height = 400 - margin.top - margin.bottom;
```

我们需要调整创建主 `<svg>` 容器的代码，以考虑这些页边距。

```javascript
var svg = d3.select("#chart1").append("svg")
    .attr("height", height + margin.left + margin.right)
    .attr("width", width + margin.top + margin.bottom);
```

为了确保我们的图表遵循定义的页边距，我们将把它完全构建在一个子 SVG 组 (`<g>`) 元素中。`<g>` 元素在 SVG 中只是一个任意的容器元素，非常像 HTML 中的 `<div>` 元素。我们可以使用 D3.js 创建该元素，并在主 `<svg>` 元素中对其进行适当的定位。

```javascript
var chart = svg.append("g")
    .attr("transform",
          "translate(" + margin.left + "," + margin.top + ")"
    );
```

可视化通常必须对源数据进行重新缩放。在我们的案例中，我们需要重新缩放数据以使其适应图表尺寸。例如，星系距离不应该是 0.5 到 17 Mpc，而应该被缩放到 0 到 920 像素之间。由于这类需求在可视化中很常见，D3.js 提供了相应的工具。不出所料，它们就是缩放对象（scale objects）。我们将为 x 轴和 y 轴维度分别创建缩放。

如下代码所示，我们的两个缩放都是线性的。线性变换非常简单（实际上我们不需要 D3.js 来管理它们）；然而，D3.js 支持其他可能非常复杂的缩放类型。在 D3.js 中，使用更复杂的缩放与使用线性缩放一样简单。

```javascript
var xScale = d3.scale.linear()
    .range([0,width]);
var yScale = d3.scale.linear()
    .range([height,0]);
```

我们将两个范围（range）定义为每个缩放期望的极限。x 轴缩放范围从 0 到图表宽度，y 轴缩放范围从 0 到图表高度。但请注意，我们反转了 y 轴缩放的正常顺序。这是因为 SVG 维度（就像 HTML 维度一样）将 0 置于区域顶部。这一惯例与正常的图表惯例相反（正常图表将 0 置于底部）。为了应对这种反转，我们在定义范围时交换了数值。

到这一步，我们已经为每个缩放设置了范围，而这些范围定义了期望的输出。我们还必须指定每个缩放的可能输入，D3.js 将其称为定义域（domain）。这些输入是距离和速度的最小值和最大值。我们可以使用 D3.js 直接从数据中提取这些值。以下是如何获取最小距离的方法：

```javascript
var minDist = d3.min(hubble_data, function(nebulae) {
    return nebulae.distance - nebulae.distance_error;
});
```

我们不能简单地寻找数据中的最小值，因为我们必须考虑距离误差。如前一段代码所示，D3.js 接受一个函数作为 `d3.min()` 的参数，该函数可以进行必要的调整。对于最大值，我们可以采用相同的方法。以下是定义两个缩放定义域的完整代码：

```javascript
xScale.domain([
    d3.min(hubble_data, function(nebulae) {
        return nebulae.distance - nebulae.distance_error;
    }),
    d3.max(hubble_data, function(nebulae) {
        return nebulae.distance + nebulae.distance_error;
    })
])
.nice();
yScale.domain([
    d3.min(hubble_data, function(nebulae) {
        return nebulae.velocity - nebulae.velocity_error;
    }),
    d3.max(hubble_data, function(nebulae) {
        return nebulae.velocity + nebulae.velocity_error;
    })
])
.nice();
```

## 第 5 步：绘制图表框架

坐标轴是可视化的另一个常见特征，D3.js 对此也提供了工具。为了创建图表的坐标轴，我们需要指定相应的缩放和方向。从以下代码可以看出，D3.js 将坐标轴作为其 SVG 工具集的一部分提供。

```javascript
var xAxis = d3.svg.axis()
    .scale(xScale)
    .orient("bottom");
```

```javascript
var yAxis = d3.svg.axis()
    .scale(yScale)
    .orient("left");
```

定义坐标轴后，我们可以使用 D3.js 将相应的 SVG 元素添加到页面中。我们将每个轴包含在各自的 `<g>` 组中。对于 x 轴，我们需要将该组移动到图表的底部。

```javascript
var xAxisGroup = chart.append("g")
    .attr("transform", "translate(0," + height + ")");
```

为了创建构成坐标轴的 SVG 元素，我们可以调用 `xAxis` 对象并将其容器组作为参数传递。

```javascript
xAxis(xAxisGroup);
```

不过在 D3.js 中，有一种更简洁的表达方式，可以避免创建不必要的局部变量并保持方法链。

```javascript
chart.append("g")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis);
```

只要我们保持方法链，就可以利用它向图表中添加另一个元素：这次是坐标轴的标签。

```javascript
chart.append("g")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis)
  .append("text")
    .attr("x", width)
    .attr("y", -6)
    .style("text-anchor", "end")
    .text("Distance (Mpc)");
```

如果你查看底层实现，你会发现 D3.js 在创建坐标轴、刻度线及其标签方面为我们做了大量工作。以下是它构建的 SVG 片段：

```html
<g class="x axis" transform="translate(0,450)">
    <g class="tick" transform="translate(0,0)" style="opacity: 1;">
        <line y2="6" x2="0"></line>
        <text y="9" x="0" dy=".71em" style="text-anchor: middle;">0</text>
    </g>
    <g class="tick" transform="translate(77.77,0)" style="opacity: 1;">
        <line y2="6" x2="0"></line>
        <text y="9" x="0" dy=".71em" style="text-anchor: middle;">2</text>
    </g>
    <!-- Additional tick marks... -->
```

```xml
<path class="domain" d="M0,6V0H700V6"></path>
<text x="700" y="-6" style="text-anchor: end;">距离 (Mpc)</text>
</g>
```

当我们添加了y轴的代码后，我们就完成了图表的基础框架。

```javascript
chart.append("g")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis)
    .append("text")
        .attr("x", width)
        .attr("y", -6)
        .style("text-anchor", "end")
        .text("Distance (Mpc)");
```

```javascript
chart.append("g")
    .call(yAxis)
    .append("text")
        .attr("transform", "rotate(-90)")
        .attr("y", 6)
        .attr("dy", ".71em")
        .style("text-anchor", "end")
        .text("Red Shift Velocity (km/s)")
```

图7-1的结果在没有数据的情况下并不十分吸引人，但它确实为我们提供了一个图表框架。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_245_0.png)

**图 7-1:** D3.js 提供了创建图表框架的工具。

如你所见，我们不得不编写相当多的代码才仅仅在页面上得到两个坐标轴。这就是D3.js的本质。它不是一个可以简单地传入数据集然后就能输出图表的库。相反，你可以将它想象成一个非常有用的工具集，你可以利用它们来帮助创建自己的图表。

### 步骤 6：将数据添加到图表中

现在我们的图表框架已准备就绪，我们可以添加实际的数据了。因为我们想同时显示数据中距离和速度的误差，所以我们可以将每个点绘制为一个矩形。对于一个简单的静态图表，我们可以像创建图表其余部分一样，添加SVG `<rect>` 元素。我们可以利用我们的x和y比例尺来计算矩形的尺寸。

```javascript
hubble_data.forEach(function(nebulae) {
    chart2.append("rect")
        .attr("x", xScale(nebulae.distance - nebulae.distance_error))
        .attr("width", xScale(2 * nebulae.distance_error))
        .attr("y", yScale(nebulae.velocity - nebulae.velocity_error))
        .attr("height", height - yScale(2 * nebulae.velocity_error));
});
```

前面的方法对于这个示例来说效果很好，并得出了图7-2中的图表。然而，通常情况下，D3.js的可视化会将其数据集直接与标记元素结合，并依赖D3的enter、update和exit选择集来将数据添加到页面。我们将把这种替代方法的进一步讨论推迟到下一个示例。

![](img/ed03fa24c397ba7733b8b92bb2b106_246_0.png)

**图 7-2:** D3.js 可以使用任何有效的标记来渲染数据元素，包括具有定义尺寸的 SVG `<rect>` 元素。

### 步骤 7：回答用户的问题

无论何时创建可视化，预判用户在查看时可能提出的问题都是个好主意。在我们目前的例子中，我们展示了一个推导出哈勃定律的数据集。但我们（尚未）显示该数据与该定律的拟合程度有多好。既然这是一个如此显而易见的问题，让我们直接在图表上回答它。

目前对哈勃常数（H₀）的估计约为70 km/s/Mpc。为了在我们的图表上显示这与数据的匹配程度，我们可以创建一条斜率为该值、起始于点(0,0)的折线图。一个单独的SVG `<line>` 就足够了。我们再次依赖D3.js的比例尺来定义直线的坐标。

```javascript
chart.append("line")
    .attr("x1",xScale(0))
    .attr("y1",yScale(0))
    .attr("x2",xScale(20))
    .attr("y2",yScale(1400));
```

在图7-3中，我们可以看到哈勃定律仍然是一个很好的近似。

![](img/ed03fa24c397ba7733b8b92bb2b106_247_0.png)

**图 7-3:** 完整的自定义图表精确地展示了我们期望的数据集。

## 创建力导向网络图

与我们在前面章节中考虑的JavaScript绘图库不同，D3.js不受限于标准图表。事实上，它在专业和自定义图表类型方面表现出色。为了见识其威力，我们将创建另一个版本的网络图，对应第4章的内容。在早期的实现中，我们使用了Sigma库，我们的大部分工作是将数据构建成该库所需的格式。我们不需要决定如何绘制节点和边，如何连接它们，或者在启用布局后如何将它们定位在页面上。正如我们接下来将看到的，D3.js不会替我们做这些决定。在这个例子中，我们将需要绘制节点和边，将它们适当地相互连接，并将它们定位在页面上。这听起来可能工作量很大，但正如我们也将看到的，D3.js提供了很多工具来帮忙。

### 步骤 1：准备数据

由于我们正在复制第4章的网络图，我们从相同的数据集开始。

```javascript
var albums = [
  {
    album: "Miles Davis - Kind of Blue",
    musicians: [
      "Cannonball Adderley",
      "Paul Chambers",
      "Jimmy Cobb",
      "John Coltrane",
      "Miles Davis",
      "Bill Evans"
    ]
  },{
    album: "John Coltrane - A Love Supreme",
    musicians: [
      "John Coltrane",
      "Jimmy Garrison",
      "Elvin Jones",
      "McCoy Tyner"
    ]
  // 数据集继续...
```

对于可视化，拥有两个独立的数组会很有帮助，一个用于图的节点，一个用于图的边。从原始数据中提取这些数组很简单，所以我们不会在本章中详细查看。不过，你可以在本书的源代码中看到完整的实现。结果如下所示：

```javascript
var nodes = [
  {
    "name": "Miles Davis - Kind of Blue",
    "links": [
      "Cannonball Adderley",
      "Paul Chambers",
      "Jimmy Cobb",
      "John Coltrane",
      "Miles Davis",
      "Bill Evans"
    ],
    "x": 270,
    "y": 200
},
{
  "name": "John Coltrane - A Love Supreme",
  "links": [
    "John Coltrane",
    "Jimmy Garrison",
    "Elvin Jones",
    "McCoy Tyner"
  ],
  "x": 307.303483,
  "y": 195.287474
},
// 数据集继续...
];
```

对于节点，我们添加了x和y属性来定义图中的一个位置。最初代码任意地设置这些值，使节点排列成一个圆形。

```javascript
var edges = [
  {
    "source": 0,
    "target": 16,
    "links": [
      "Cannonball Adderley",
      "Miles Davis"
    ]
  },
  {
    "source": 0,
    "target": 6,
    "links": [
      "Paul Chambers",
      "John Coltrane"
    ]
  },
  // 数据集继续...
];
```

边指明了它们连接的两个节点（以节点数组中的索引表示），并且包含一个数组，列出了专辑之间共同的个别音乐家。

### 步骤 2：设置页面

如前一个示例所述，D3.js不依赖于任何其他库，并且在大多数内容分发网络上可用。我们只需要将其包含在页面中即可。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="container"></div>
    <script 
      src="//cdnjs.cloudflare.com/ajax/libs/d3/3.4.6/d3.min.js">
    </script>
  </body>
</html>
```

正如前一个示例一样，我们通过包含一个 `id` 为 `"container"` 的 `<div>` 来为可视化设置一个容器。

### 步骤 3：为可视化创建舞台

这一步也与前一个示例相同。

```javascript
var svg = d3.select("#container").append("svg")
  .attr("height", 500)
  .attr("width", 960);
```

我们请求D3.js选择容器元素，然后在其中插入一个 `<svg>` 元素。我们还通过设置 `height` 和 `width` 属性来定义 `<svg>` 元素的大小。

### 步骤 4：绘制图的节点

我们将通过在 `<svg>` 舞台内附加 `<circle>` 元素，将每个节点绘制为一个圆。根据前面的步骤，你可能认为这就像对 `nodes` 数组中的每个元素执行 `svg.append("circle")` 一样简单。

```javascript
nodes.forEach(function(node) {
  svg.append("circle");
});
```

这段代码确实会在可视化中添加25个圆。然而，它不会做的是在数据（数组中的节点）和文档（页面上的圆元素）之间创建任何链接。D3.js有另一种方式将圆添加到页面，而这种方式确实能创建那种链接。事实上，D3.js不仅会创建链接，它甚至会为我们管理这些链接。随着可视化变得越来越复杂，这种支持变得尤其有价值。

> **注意：** 这个特性实际上是D3.js的核心，事实上也是名字D3的来源，它是“data-driven documents”（数据驱动文档）的缩写。



下面介绍如何更有效地使用 D3.js 为图表添加 `<circle>` 元素：

```javascript
var selection = svg.selectAll("circle")
    .data(nodes);

selection.enter().append("circle");
```

如果你之前没有见过 D3.js 代码，这段代码看起来肯定会很奇怪。在还没有创建任何 `<circle>` 元素之前，我们为什么要选择它们呢？结果不会只是空集吗？如果是这样，那么后面的 `data()` 函数又有什么意义呢？要回答这些问题，我们必须理解 D3.js 与传统的 JavaScript 库（如 jQuery）有何不同。在那些库中，选择集代表的是 HTML 标记元素。在 jQuery 中，`$("circle")` 只不过是页面中的 `<circle>` 元素。然而，在 D3.js 中，选择集不仅仅是标记元素。D3.js 的选择集可以同时包含标记*和*数据。

D3.js 使用 `data()` 函数将标记元素和数据对象结合起来。它操作的对象（前面代码中的 `svg.selectAll("circle")`）提供元素，而其参数（本例中的 `nodes`）提供数据。因此，代码片段中的第一条语句告诉 D3.js，我们希望将 `<circle>` 元素与图中的节点进行匹配。实际上，我们是在说希望每个 `<circle>` 代表 `nodes` 数组中的每一个值。

当元素数量与数据值数量完全相同时，结果最容易理解。图 7-4 展示了四个 `<circle>` 元素和四张专辑。D3.js 尽职地将两组数据组合在一起，给我们一个包含四个对象的选择集。每个对象都包含一个 `<circle>` 和一张专辑。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_251_0.png)

**图 7-4：** *D3.js 选择集可以将页面内容（如 `<circle>` 元素）与数据项（如专辑）关联起来。*

不过，一般来说，我们无法保证元素数量与数据值数量完全相同。例如，假设我们的四张专辑只有两个 `<circle>` 元素。如图 7-5 所示，D3.js 仍然会创建一个包含四个对象的选择集，即使并没有足够的圆形来匹配所有数据。其中两个对象将有数据值但没有元素。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_252_0.png)

**图 7-5：** *D3.js 选择集会追踪尚不存在的页面内容。*

我们的代码片段是一个更为极端的例子。当它执行时，页面上完全没有圆形。但是，**nodes** 数组中有值，我们告诉 D3.js 将这些值用作数据。因此，D3.js 为每个数据值创建一个对象。只是这些对象还没有与之匹配的 `<circle>` 元素。（深呼吸，因为魔法即将发生。）

现在我们可以查看代码片段中的第二条语句。它以 **selection.enter()** 开头。**enter()** 函数是 D3.js 的一个特殊函数。它告诉 D3.js 遍历选择集，找出所有*有数据值但没有标记元素*的对象。然后我们通过获取该选择集的子集并调用 **append("circle")** 来完成这条语句。通过这个函数调用，D3.js 将为选择集中任何没有标记元素的对象创建一个圆形。这就是我们向图表添加 `<circle>` 元素的方式。

为了更简洁一些，我们可以将两条语句合并为一条：

```javascript
var nodeSelection = svg.selectAll("circle")
    .data(nodes)
    .enter().append("circle");
```

对我们的可视化而言，这会在 `<svg>` 容器中为图中的每个节点创建一个 `<circle>`。

### 第 5 步：绘制图的边

你会发现向图中添加边与添加节点的操作完全相同。我们只是添加 `<line>` 元素而不是圆形。

```javascript
var edgeSelection = svg.selectAll("line")
    .data(edges)
    .enter().append("line");
```

尽管在这个例子中我们不需要使用它们，D3.js 还有其他与 `enter()` 函数互补的函数。要查找有标记元素但没有数据值的对象，可以使用 `exit()` 函数。要查找标记元素的数据值已发生变化的对象，可以使用 `update()` 函数。enter 和 exit 这两个名称来源于 D3.js 为可视化关联的剧院隐喻。`enter()` 子集代表正在进入舞台的元素，而 `exit()` 子集代表正在退出舞台的元素。

由于我们对节点和边都使用了 SVG 元素，因此可以使用 CSS 规则来设置它们的样式。这对边尤其重要，因为默认情况下，SVG 线条的描边宽度为 0。

```css
circle {
    fill: #ccc;
    stroke: #fff;
    stroke-width: 1px;
}

line {
    stroke: #777;
    stroke-width: 1px;
}
```

### 第 6 步：定位元素

此时，我们已向可视化添加了必要的标记元素，但还没有为它们设置任何尺寸或位置。如前所述，D3.js 不进行任何绘制，因此我们必须编写代码来完成。正如在第 2 步中提到的，我们通过将节点排列成一个圆来为其分配了有些任意的位置。目前，我们可以利用这一点来定位它们。

要定位 SVG 圆形，我们将 `cx` 和 `cy` 属性设置为圆心的坐标。我们还用 `r` 属性指定圆的半径。先从半径开始；我们将所有节点的半径设为一个固定值。我们已经为这些节点创建了一个 D3.js 选择集。设置它们的 `r` 属性只需要一个简单的语句：

```javascript
nodeSelection.attr("r", 10);
```

`cx` 和 `cy` 值稍微复杂一些，因为它们对所有节点来说并不相同。这些值取决于与节点关联的数据的属性。更具体地说，`nodes` 数组中的每个元素都有 `x` 和 `y` 属性。然而，D3.js 使访问这些属性变得非常容易。

```javascript
nodeSelection
  .attr("r", 10)
  .attr("cx", function(dataValue) { return dataValue.x; })
  .attr("cy", function(dataValue) { return dataValue.y; });
```

我们不为属性提供常量值，而是提供函数。D3.js 随后会调用这些函数，并将数据值作为参数传递。我们的函数将返回该属性的适当值。

边的定位依赖于类似的策略。我们想把线条的端点设置为对应节点的中心。这些端点是 `<line>` 元素的 `x1,y1` 和 `x2,y2` 属性。以下是设置这些属性的代码：

```javascript
edgeSelection
  .attr("x1", function(d) { return nodes[d.source].x; })
  .attr("y1", function(d) { return nodes[d.source].y; })
  .attr("x2", function(d) { return nodes[d.target].x; })
  .attr("y2", function(d) { return nodes[d.target].y; });
}

按照 D3.js 的惯例，参数 `d` 是数据值。随着元素终于被绘制并定位，我们得到了可视化的第一个版本，如图 7-6 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_254_0.png)

**图 7-6：** D3.js 提供了绘制网络图所需圆形和线条的工具。

### 第 7 步：为图添加力导向布局

该图已具备所有基本组件，但其布局使识别连接关系不如我们期望的那么容易。在第 4 章中，Sigma 库只需几行 JavaScript 代码就能自动完成布局。为了执行这种自动化，Sigma 使用了力导向算法。力导向将节点视为物理对象，模拟重力、电磁力等力的效果。

使用 D3.js 时，我们无法依赖库来自动完成布局。正如我们所见，D3.js 不会绘制任何图元素，因此它无法自行设置位置和尺寸。然而，D3.js 确实提供了很多工具来帮助我们创建自己的图布局。其中一个工具就是力导向布局工具。如你所想，力导向布局工具帮助我们绘制自己的力导向图。它处理力导向背后所有复杂繁琐的计算，并为我们提供可以直接用于绘制图代码的结果。

要开始布局，我们定义一个新的力对象。该对象接受许多配置参数，但对于我们的可视化来说，只有五个是必需的：

- 图的尺寸
- 图中的节点
- 图中的边
- 我们希望连接节点之间的距离
- 节点相互排斥的强度，D3.js 称之为 charge

最后一个参数可能需要一些试错来为任何特定的可视化进行优化。在我们的例子中，由于我们在小空间中有大量节点，我们希望将其大幅提高至默认值（-30）以上。（负的 charge 值表示排斥。）以下是设置所有这些值的代码：

```javascript
var force = d3.layout.charge()
    .size([width, height])
    .nodes(nodes)
    .links(edges)
    .linkDistance(40)
    .charge(-500);
```

当我们告诉 D3.js 开始其力导向计算时，它会在中间步骤和计算完成时生成事件。力导向通常需要几秒钟才能完全执行，如果我们等到计算完成后再绘制图，用户可能会认为浏览器已经卡死。通常更好的做法是在每次迭代时更新图表，让用户看到进度指示。为此，我们可以添加一个函数来响应中间的力导向计算。这发生在 D3.js 的 tick 事件上。

```javascript
force.on("tick", function() {
    // Update graph with intermediate results
});
```



每次 D3.js 调用我们的事件处理函数时，它都会更新节点数组的 `x` 和 y` 属性。新值将反映力导向（force direction）如何推动图形舞台上的节点。我们可以通过更改圆形和线条的 SVG 属性来相应地更新我们的图形。但在执行此操作之前，我们可以利用 D3.js 在执行力导向算法时给我们提供的微调机会。我们可能会遇到一个问题，特别是由于我们定义了较大的电荷力（charge force），节点之间可能会产生极强的排斥力，导致某些节点倾向于完全漂移出舞台。我们可以通过确保节点位置保持在图形的尺寸范围内来防止这种情况。

```
force.on("tick", function() {
    nodeSelection.each(function(node) {
        node.x = Math.max(node.x, 5);
        node.y = Math.max(node.y, 5);
        node.x = Math.min(node.x, width-5);
        node.y = Math.min(node.y, height-5);
    });
    // Update graph with intermediate results
});
```

我们在上述代码片段中加减了 5，是为了考虑到节点圆形的半径。

一旦我们将节点的属性调整为使其保持在舞台上，我们就可以更新它们的位置。这段代码与我们最初用于定位它们时使用的代码完全相同。

```
nodeSelection
    .attr("cx", function(d) { return d.x; })
    .attr("cy", function(d) { return d.y; });
```

我们还希望调整边线的端点。不过，对于这些对象，有一个小变化。当我们初始化边（edges）数组时，我们将 `source` 和 `target` 属性设置为节点数组中相应节点的索引。当 D3.js 力导向布局工具开始执行时，它会将这些索引替换为对节点本身的直接引用。这使得我们更容易找到线条的相应坐标。

```
edgeSelection
    .attr('x1', function(d) { return d.source.x; })
    .attr('y1', function(d) { return d.source.y; })
    .attr('x2', function(d) { return d.target.x; })
    .attr('y2', function(d) { return d.target.y; });
```

当我们的函数准备好处理来自力导向计算的更新后，我们可以告诉 D3.js 开始工作。这是 force 对象的一个简单方法。

```
force.start();
```

通过该语句，图形将开始动画过渡到其最终的力导向状态，如图 7-7 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_257_0.png)

**图 7-7：** D3.js 力导向布局工具提供了重新定位网络图元素的信息。

### 第 8 步：添加交互性

由于 D3.js 是一个 JavaScript 库，你会期望它支持与用户的交互。它确实支持，为了演示，我们可以给图形添加一个简单的交互。当用户点击图形中的一个节点时，我们可以突出显示该节点及其邻居。

D3.js 中的事件处理程序与 jQuery 等其他 JavaScript 库中的非常相似。我们使用选区的 `on()` 方法来定义事件处理程序，如下代码所示。

```
nodeSelection.on("click", function(d) {
    // Handle the click event
});
```

`on()` 的第一个参数是事件类型，第二个参数是当事件发生时 D3.js 将调用的函数。该函数的参数是与选区元素相对应的对象，按照惯例将其命名为 `d`。因为我们将事件添加到节点的选区（`nodeSelection`）中，所以 `d` 将是图形节点之一。

对于我们的可视化，我们将通过向相应的 `<circle>` 添加一个可通过 CSS 访问的类并增加圆形的尺寸来强调被点击的节点。类使得唯一地定义圆形样式变得简单，但圆形的尺寸无法通过 CSS 规则指定。因此，最终我们需要对圆形做两件事：添加 `selected` 类并使用 `r` 属性增加半径。当然，为了执行其中任何一项，我们必须选中 `<circle>` 元素。当 D3.js 调用事件处理程序时，它将 `this` 设置为事件的目标；我们可以使用 `d3.select(this)` 将该目标转换为选区。因此，以下代码就足以更改被点击节点的圆形。

```
d3.select(this)
    .classed("selected", true)
    .attr("r", 1.5*nodeRadius);
```

我们可以通过向所有连接到被点击节点的边添加 `selected` 类来做类似的操作。为了找到这些边，我们可以遍历完整的边选区。D3.js 提供了 `each()` 函数来完成这项工作。

```
edgeSelection.each(function(edge) {
    if ((edge.source === d) || (edge.target === d)) {
        d3.select(this).classed("selected",true);
    }
});
```

当我们查看每条边时，我们会检查 `source` 和 `target` 属性，看看其中任何一个是否与我们点击的节点匹配。当我们找到匹配项时，我们就向该边添加 `selected` 类。请注意，此时我们再次使用 `d3.select(this)`。在这个例子中，代码位于 `each()` 函数内部，因此 `this` 将等于当前迭代的特定元素。在我们的案例中，那就是边的 `<line>`。

之前的代码处理了设置 `selected` 类，但我们仍然需要在适当的时候将其移除。我们可以通过对节点选区进行操作，从所有其他圆中将其移除（并确保它们的半径恢复为默认值）。

```
nodeSelection
    .filter(function(node) { return node !== d; })
    .classed("selected", false)
    .attr("r", nodeRadius);
```

这段代码看起来与我们之前看到的一样，不同之处在于我们使用了 D3.js 的 `filter()` 函数，将选区限制在除被点击节点之外的其他节点上。

一个类似的过程会重置所有边上的 selected 类。我们可以先从所有边中移除该类，然后再在之前的代码片段中将其添加到适当的边上。以下是移除该类的代码；在 D3.js 中只需要一行：

```
edgeSelection.classed("selected", false);
```

最后，如果用户点击一个已经选中的节点，我们可以像这样将其恢复到默认状态：

```
d3.select(this)
    .classed("selected", true)
    .attr("r", 1.5*nodeRadius);
```

当你将之前的所有代码片段组合在一起时，就得到了这里显示的完整事件处理程序：

```
nodeSelection.on("click", function(d) {

    nodeSelection
        .filter(function(node) { return node !== d; })
        .classed("selected", false)
        .attr("r", nodeRadius);

    edgeSelection.classed("selected", false);

    if (d3.select(this).classed("selected")) {
        d3.select(this)
            .classed("selected", false)
            .attr("r", nodeRadius)

    } else {
        d3.select(this)
            .classed("selected", true)
            .attr("r", 1.5*nodeRadius);

        edgeSelection.each(function(edge) {
            if ((edge.source === d) || (edge.target === d)) {
                d3.select(this).classed("selected",true);
            }
        });
    }
});
```

再加上一些 CSS 样式来强调选中的圆和线，这段代码将实现如图 7-8 所示的交互式可视化。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_260_0.png)

**图 7-8：** D3.js 包含了使可视化具有交互功能的函数。

### 第 9 步：尝试其他增强功能

我们的示例探索了 D3.js 为自定义可视化提供的许多功能。然而，到目前为止的代码仅触及了 D3 能力的皮毛。我们还没有给图形添加标签，也没有为图形状态的转换添加动画。事实上，可以肯定的是，如果我们想在可视化中添加任何东西，D3.js 都有相应的工具来提供帮助。虽然我们在这里没有时间和空间来讨论其他增强功能，但本书的源代码确实包含了一个利用其他 D3.js 能力的更全功能的实现。

## 创建一个可缩放地图

前两个示例触及了 D3.js 的一些能力，但该库还包含许多其他功能。从第 6 章的示例中，我们知道一些最优秀的可视化依赖于地图，而 D3.js 作为一个通用可视化库，对地图绘制有着广泛的支持。为了说明这种支持，我们将创建一个显示美国大陆龙卷风观测记录的地图。

### 第 1 步：准备数据

美国国家海洋和大气管理局 ([http://www.noaa.gov/](http://www.noaa.gov/)) 在其气候数据在线网站 ([http://www.ncdc.noaa.gov/cdo-web/](http://www.ncdc.noaa.gov/cdo-web/)) 上发布了大量的天气和气候数据。这些数据包括美国及其领土上报告的所有风暴事件。我们可以将 2013 年的数据集下载为逗号分隔值 (CSV) 文件。由于文件非常大且包含许多非龙卷风事件，我们可以使用 Microsoft 等电子表格应用程序对其进行编辑，以删除多余的信息。

Excel 或 Mac 版 Numbers。对于这个可视化，我们只需要 `event_type` 等于 "Tornado" 的记录，而且只需要龙卷风的纬度、经度以及增强藤田级数（衡量龙卷风强度的指标）这几列数据。一旦我们适当地精简了 CSV 文件，它看起来就会像下面的数据。

```
f_scale,latitude,longitude
EF1,33.87,-88.23
EF1,33.73,-87.9
EF0,33.93,-87.5
EF1,34.06,-87.37
EF1,34.21,-87.18
EF1,34.23,-87.11
EF1,34.54,-88.16
EF1,31.59,-88.06
EF1,31.62,-87.85
--snip--
```

由于我们将要使用 JavaScript 来访问这些数据，你可能会想要将文件从 CSV 格式转换为 JSON 格式。不过，最好还是将数据保留在 CSV 文件中。D3.js 对 CSV 提供了完整的支持，所以转换为 JSON 并不会带来什么好处。更重要的是，JSON 文件的体积会比 CSV 版本大四倍以上，而额外的体积会拖慢我们网页的加载速度。

### 第 2 步：设置页面

我们的基础网页与其他 D3.js 示例并无不同。我们留出放置地图的容器，并引入 D3.js 库。

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title></title>
  </head>
  <body>
    <div id="map"></div>
    <script src="//cdnjs.cloudflare.com/ajax/libs/d3/3.4.6/d3.min.js"></script>
  </body>
</html>
```

### 第 3 步：创建地图投影

如果你不太记得地理课上关于地图投影的内容，别担心；D3.js 可以处理所有复杂的工作。它不仅广泛支持常见的投影方式，还支持扩展自定义投影，专门为可视化量身定制。例如，有一种经过修改的阿尔伯斯投影，针对美国等值区域地图进行了优化。它重新定位（并调整大小）了阿拉斯加和夏威夷，以提供包含全部 50 个州的便捷地图。在我们的例子中，由于 2013 年阿拉斯加和夏威夷没有龙卷风记录，我们可以使用标准的阿尔伯斯投影。

我们在下面的代码中设置投影。

```
❶ var width = 640,
❷     height = 400;

❸ var projection = d3.geo.albers()
❹     .scale(888)
❺     .translate([width / 2, height / 2]);

❻ var path = d3.geo.path()
❼     .projection(projection);
```

首先，在 ❶ 和 ❷ 处，我们定义地图的尺寸（以像素为单位）。然后，在 ❸ 处，我们创建阿尔伯斯投影。D3.js 支持多种调整来在页面上适当地定位投影，但在我们的例子中，默认值就可以了。我们只需要在 ❹ 处缩放地图，并在 ❺ 处将其居中。

要在页面上绘制地图，我们将使用 SVG `<path>` 元素，但我们的地图数据是纬度和经度值的形式。D3.js 提供了一个 `path` 对象，可以根据特定的地图投影将地理坐标转换为 SVG 路径。在 ❻ 和 ❼ 处，我们创建了我们的路径对象。

### 第 4 步：初始化 SVG 容器

我们可以创建一个 SVG 容器来容纳地图，就像我们在之前的 D3.js 示例中所做的那样。

```
var svg = d3.select("#map").append("svg")
    .attr("width", width)
    .attr("height", height);

❶ var g = svg.append("g");
```

正如我们将在后续步骤中看到的，有一个内部组来放置地图会很有帮助。这个内部组（由 `<g>` 元素定义）的作用类似于 HTML 中任意一个 `<div>` 元素。我们在 ❶ 处创建了这个内部组。

### 第 5 步：获取地图数据

对于我们的可视化，地图数据无非就是一张包含各州的美國地图。D3.js 使用 GeoJSON（http://geojson.org/）作为其地图数据。 timings 的数据有所不同，GeoJSON 数据是基于矢量的，因此可以在任何比例下使用。GeoJSON 数据也是 JSON 格式，这使得它与 JavaScript 特别兼容。

由于我们的数据是 JSON 格式，我们可以使用 d3.json() 函数来获取它。这个函数与 jQuery 的 $.getJSON() 函数几乎完全相同。

```
d3.json("data/us-states.json", function(map) {
    // 处理 JSON 地图数据
});
```

### 第 6 步：绘制地图

一旦我们有了数据，就可以在页面上绘制地图了。这一步的代码与之前的示例非常相似。每个州都将是 `<g>` 容器内的一个 `<path>` 元素。

```
g.selectAll("path")
    .data(map.features)
    .enter().append("path")
    .attr("d", path);
```

按照 D3.js 的惯例，我们在 ❶ 处创建 `<path>` 元素的选择集，并在 ❷ 处将这些元素绑定到我们的数据。当没有元素时，我们在 ❸ 处创建一个，并将其 d 属性设置为由数据投影得到的路径。注意，❹ 处的 path 是我们在第 4 步中创建的对象。它是一个函数，将纬度和经度信息转换为适当的 SVG 坐标。

从图 7-9 可以看出，D3.js 为我们提供了创建精美 SVG 地图所需的路径。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_263_0.png)

**图 7-9：** D3.js 帮助从地理 JSON 数据创建矢量地图。

### 第 7 步：获取天气数据

现在我们的地图已经可以添加数据了。我们可以使用另一个 D3.js 工具来获取 CSV 文件。不过要注意的是，CSV 文件的所有属性都被视为文本字符串。我们需要将这些字符串转换为数字。我们还想过滤掉少数不包含经纬度信息的龙卷风记录。

```
d3.csv("tornadoes.csv", function(data) {
    data = data.filter(function(d, i) {
        if (d.latitude && d.longitude) {
            d.latitude = +d.latitude;
            d.longitude = +d.longitude;
            d.f_scale = +d.f_scale[2];
            d.position = projection([
                d.longitude, d.latitude
            ]);
            return true;
        }
    });
    // 继续创建可视化...
});
```

浏览器从服务器获取 CSV 文件后，我们可以在 ❶ 处开始处理它。这里我们使用数组的 .filter() 方法来遍历数据值。.filter() 方法会淘汰没有纬度和经度值的数据点。只有在 ❽ 处两个值都存在时才返回 true ❷。在检查数据点的纬度和经度时，我们在 ❸ 和 ❹ 处将字符串值转换为数字，在 ❺ 处从增强藤田级数中提取数字，并在 ❻ 和 ❼ 处使用我们在第 3 步中创建的投影函数计算观察点在 SVG 坐标中的位置。

### 第 8 步：绘制数据点

数据获取、清理和转换完成后，在地图上绘制点就很简单了。我们再次使用传统的 D3.js 方法。

```
g.selectAll("circle")
    .data(data)
    .enter().append("circle")
        .attr("cx", function(d) { return d.position[0]; })
        .attr("cy", function(d) { return d.position[1]; })
        .attr("r", function(d)  { return 4 + 2*d.f_scale; });
```

每个数据点都是一个 SVG `<circle>` 元素，所以我们选择这些元素，将数据绑定到选择集，并使用 .enter() 函数创建新的 `<circle>` 元素来匹配数据。

如你所见，我们使用上一步创建的 **position** 属性来设置圆的位置。此外，为了表示每个龙卷风的相对强度，我们在 ❶ 处让圆的大小与增强藤田级数成比例。图 7-10 的结果是张美观的 2013 年美国本土龙卷风观测地图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_265_0.png)

**图 7-10：** *使用 D3.js 投影，在地图上添加点变得很容易。*

### 第 9 步：添加交互性

地图自然会邀请用户进行缩放和平移，D3.js 使得支持这些标准地图交互变得很容易。事实上，D3.js 赋予了我们完全的控制权，因此我们不局限于标准的地图交互惯例。让我们在地图上做一些不同的尝试。我们可以让用户点击任意州来放大到该州。点击已经放大的州则会将地图缩回默认视图。正如你将看到的，这种行为用 D3.js 很容易实现。

我们要添加的第一段代码是一个变量，用于跟踪地图放大到的特定州。最初，用户还没有放大到任何地方，所以这个变量为空。

```
var active = d3.select(null)
```

接下来，我们为所有州的 `<path>` 元素添加事件处理程序。我们可以在创建元素时就这样做（我们在前面的第 6 步中已经完成了）。



```javascript
g.selectAll("path")
  .data(map.features)
  .enter().append("path")
  .attr("d", path)
  .on("click", clicked);
```

额外语句位于❶处。与 jQuery 类似，D3.js 为我们提供了一种向 HTML 和 SVG 元素添加事件处理程序的简便方法。现在我们需要编写这个事件处理程序。

该处理程序需要识别用户点击的州，计算该州的位置（使用 SVG 坐标），然后将地图过渡到缩放至这些坐标。在我们详细查看实现之前，值得注意的是 D3.js 事件处理程序专门为数据可视化进行了优化（这并不令人意外）。具体来说，传递给处理程序的参数是与目标元素关联的数据项（通常命名为 d）。JavaScript 上下文（this）被设置为接收事件的具体元素。如果处理程序需要访问 JavaScript 事件的其他属性，它们可以在 `d3.event` 全局变量中获取。以下是这些约定在真实事件处理程序中的工作方式：

```javascript
var clicked = function(d) {
  active.attr("fill", "#cccccc");
  active = d3.select(this)
    .attr("fill", "#f77b15");
};
```

```javascript
var bounds = path.bounds(d),
    dx = bounds[1][0] - bounds[0][0],
    dy = bounds[1][1] - bounds[0][1],
    x = (bounds[0][0] + bounds[1][0]) / 2,
    y = (bounds[0][1] + bounds[1][1]) / 2,
    scale = 0.9 / Math.max(dx / width, dy / height),
    translate = [
      width / 2 - scale * x,
      height / 2 - scale * y
    ];

g.transition()
  .duration(750)
  .attr("transform", "translate(" +
    translate + ")scale(" +
    scale + ")");
```

在第一个代码块中（从❶开始），我们操作地图颜色。先前缩放的州被重置为柔和的灰色，而点击的州则填充为鲜艳的橙色。请注意，这段相同的代码还会重置 `active` 变量，使其准确跟踪缩放的州。接下来，从❷开始，我们计算缩放州的边界。或者更确切地说，我们让 D3.js 来进行计算。所有工作都在❹处调用的 `bounds()` 函数中完成。其他行主要是提取该计算的各个部分。在❺处，我们计算如何缩放地图，使缩放后的州占据地图的 90%。然后，从❻开始，我们计算如何平移地图以将该州居中。最后一段代码，从❼开始，通过缩放和平移 SVG 来调整地图。正如你所见，我们使用 D3.js 过渡来动画化视图的变化。

到目前为止，我们看到的代码还需要一些小的补充来处理一些遗留问题，但我将这些留给本书的源代码（`http://jsDataVis/source/`）。图 7-11 中的结果是一个漂亮的交互式数据地图。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_267_0.png)

## 创建独特的可视化

如果你已经跟进了本章的前三个示例，你可能开始体会到 D3.js 与传统 JavaScript 库相比所提供的灵活性。它不是为你创建可视化，而是提供许多工具和功能供你随意使用。我们利用这种灵活性为图表添加了非常规的误差线，优化了网络图的行为，并定制了用户与地图的交互。然而，使用 D3.js，我们不仅限于对现有可视化类型进行微小调整。相反，我们可以使用该库创建独特的可视化，这些可视化与传统库中的任何内容都完全不同。

在这个示例中，我们将使用与前一个可视化相同的数据——来自美国国家海洋和大气管理局气候数据在线网站（`http://www.noaa.gov/cdo-web/`）的 2013 年龙卷风目击数据。不过，我们不是将目击事件放在地图上，而是创建一个交互式分层可视化，让用户可以按区域、州或州内的县来理解目击次数。圆形层次结构对于这类主题尤其有效，因此我们将创建一个具有旋转动画的旭日图可视化。以下代码基于 D3.js 首席开发人员 Mike Bostock 开发的示例（http://bl.ocks.org/mbostock/4348373/）。

> **注意：** 也可以使用某些图表库创建旭日图可视化，通常是通过自定义饼图的变体来实现。然而，那些库更侧重于开箱即用的使用。创建自定义可视化通常使用像 D3.js 这样专为定制设计的库要容易得多。

## 第 1 步：准备数据

与之前一样，我们将清理和修剪 2013 年龙卷风目击数据集。不过，这次我们不保留经度、纬度和改良藤田级数分类，而是保留州和县。我们还将添加区域名称作为对州子集进行分组的方式。生成的 CSV 文件开头如下。

```csv
state,region,county
Connecticut,New England,Fairfield County
Connecticut,New England,Hartford County
Connecticut,New England,Hartford County
Connecticut,New England,Tolland County
Maine,New England,Somerset County
Maine,New England,Washington County
Maine,New England,Piscataquis County
--snip--
```

### 第 2 步：设置页面

我们的骨架网页与其他 D3.js 示例没有什么不同。我们为可视化预留一个容器，并包含 D3.js 库。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title></title>
</head>
<body>
    <div id="chart"></div>
    <script
        src="//cdnjs.cloudflare.com/ajax/libs/d3/3.4.6/d3.min.js">
    </script>
</body>
</html>
```

## 第 3 步：为可视化创建舞台

与我们的其他 D3.js 示例一样，我们首先创建一个用于可视化的 `<svg>` 容器。在该容器内，我们还将添加一个分组（`<g>`）元素。

```javascript
var width = 640,
    height = 400,
    maxRadius = Math.min(width, height) / 2;
```

```javascript
var svg = d3.select("#chart").append("svg")
    .attr("width", width)
    .attr("height", height);
```

```javascript
var g = svg.append("g")
    .attr("transform", "translate(" +
        (width / 2) + ", " + 
        (height / 2) + ")");
```

这段代码有几个新颖之处。首先，在①处，我们计算可视化的最大半径。这个值——高度或宽度的一半，取较小者——将在后续代码中派上用场。更有趣的是，从②开始，我们平移内部 `<g>` 容器，使其坐标系将点 (0,0) 置于可视化的正中心。这种平移使居中旭日图和计算旭日图子参数变得容易。

## 第 4 步：创建比例尺

完成后的可视化将由对应于美国区域的区域组成；较大的区域将代表龙卷风更多的区域。由于我们处理的是面积，每个区域需要两个维度。但我们不会将区域绘制成简单的矩形；相反，我们将使用弧形。这需要一些三角学知识，但幸运的是，D3.js 提供了很多帮助。我们首先定义一些 `scale` 对象。我们第一次见到比例尺是在第 227 页"调整传统图表类型"的第 4 步中，当时我们用它们将数据值转换为 SVG 坐标。以下代码中的比例尺作用大致相同，只是它们使用的是极坐标。

```javascript
var theta = d3.scale.linear()
    .range([0, 2 * Math.PI]);
var radius = d3.scale.sqrt()
    .range([0, maxRadius]);
```

如你所见，角度比例尺是一个从 0 到 2π（或 360°）的线性比例尺。径向比例尺从 0 到最大半径，但它不是线性的。相反，这个比例尺是平方根比例尺；D3.js 在计算输出之前先取输入的平方根。弧形的面积随其半径的平方而变化，而 quar 平方根比例尺补偿了这种效果。

> **注意：** 在之前的示例中，我们为比例尺设置了范围（输出）和定义域（输入）。但在这种情况下，我们不需要显式设置定义域。默认的 [0,1] 定义域正是我们两个比例尺所需要的。

我们定义的比例尺在下一部分代码中派上用场，在那里我们定义了一个计算单个弧形 SVG 路径的函数。大部分工作由 D3.js 函数 `d3.svg.arc()` 完成，该函数计算弧形的路径。但是，该函数需要四个参数：弧形的起始和结束角度以及起始和结束半径。这些参数的值来自我们的比例尺。

当我们在代码后面使用 `arc()` 函数时，我们将用 D3.js 选择调用来调用它。该选择将具有与之关联的数据值，而数据值将包含四个属性：

- **.x**: 数据的起始 x 位置
- **.dx**: 数据沿 x 轴的长度（Δx）
- **.y**: 数据的起始 y 位置
- **.dy**: 数据沿 y 轴的长度（Δy）

给定这些属性，以下是生成弧形路径的代码。

```javascript
var arc = d3.svg.arc()
    .startAngle(function(d) {
        return Math.max(0, Math.min(2 * Math.PI, theta(d.x)));
    })
    .endAngle(function(d) {
        return Math.max(0, Math.min(2 * Math.PI, theta(d.x + d.dx)));
    })
    .innerRadius(function(d) {
        return Math.max(0, radius(d.y));
    })
    .outerRadius(function(d) {
        return Math.max(0, radius(d.y + d.dy));
    });
```

代码本身相当简单，但一张图有助于解释为什么我们要这样使用代码。假设与选择关联的数据具有 (12.5,10) 的 (x,y) 位置，宽度为 25，高度为 30。那么数据属性将是：

- .x = 12.5
- .dx = 25
- .y = 10
- .dx = 30



## 第 5 步：检索数据

初步准备工作完成后，我们现在我们可以开始处理数据了。与之前的示例一样，我们将使用 `d3.csv()` 从服务器上的 CSV 文件。

```
d3.csv("tornadoes.csv", function(data) {
    // 继续处理数据...
});
```

当 D3.js 检索文件时，它会创建一个类似于以下片段的数据结构。

```
[ {
    "state":"Connecticut",
    "region":"New England",
    "county":"Fairfield County"
  },{
    "state":"Connecticut",
    "region":"New England",
    "county":"Hartford County"
  },{
    "state":"Connecticut",
    "region":"New England",
    "county":"Hartford County"
  },
// 数据集继续…
```

该数据结构反映了原始数据，但它并不包含我们需要用来绘制圆弧的 `.x`、`.dx`、`.y` 和 `.dy` 属性。还需要额外的工作来计算这些值。如果你还记得本章的第二个示例，我们之前遇到过这种情况：我们有一组原始数据，但我们需要为可视化增强额外的属性。在之前的示例中，我们使用了 D3.js 的力导向布局（force layout）来计算额外属性。在这种情况下，我们可以使用分区布局（partition layout）。

然而，在使用分区布局之前，我们必须重新构建数据。分区布局处理的是分层数据，而目前我们拥有的只是一个一维数组。我们必须构建数据以反映区域（region）、州（state）和县（county）的自然层级关系。不过，在这里 D3.js 再次能帮到我们。`d3.nest()` 运算符可以分析一个数据数组并从中提取层级结构。如果你熟悉数据库命令，它相当于 D3.js 中的 `GROUP BY` 操作。我们可以使用该运算符来创建新版本的数据。

```
❶ var hierarchy = {
    key: "United States",
    values: d3.nest()
❷        .key(function(d) { return d.region; })
        .key(function(d) { return d.state; })
        .key(function(d) { return d.county; })
❸        .rollup(function(leaves) {
❹            return leaves.length;
        })
❺        .entries(data)
    };
```

首先，在 ❶ 处，我们定义了用于保存重构数据的变量。它是一个包含两个属性的对象。`.key` 属性被设置为 "United States"，而 `.values` 属性是 `d3.nest()` 操作的结果。从 ❷ 开始，我们告知运算符对数据进行分组：首先按 `.region` 分组，然后按 `.state` 分组，最后按 `.county` 分组。接着，在 ❸ 和 ❹ 处，我们告知运算符将最终值设置为最后一个分组的条目数量。最后，在 ❺ 处，我们将原始数据集传递给运算符。当该语句执行完毕后，`hierarchy` 变量将包含一个结构化版本的数据，其起始片段如下：

```
{
    "key": "United States",
    "values": [
        {
            "key": "New England",
            "values": [
                {
                    "key": "Connecticut",
                    "values": [
                        {
                            "key": "Fairfield County",
                            "values": 1
                        },{
                            "key": "Hartford County",
                            "values": 2
                        },{
// 数据集继续...
```

这个结构符合分区布局的需求，但我们还需要执行最后一个步骤。`d3.nest()` 运算符将子数组和叶子数据都放在 `.values` 属性中。然而，默认情况下，分区布局希望数据为每种类型的属性使用不同的属性名称。具体来说，它希望子节点存储在 `.children` 属性中，而数据值存储在 `.value` 属性中。由于 `d3.nest()` 运算符没有创建完全相同的结构，我们必须扩展默认的分区布局。以下是实现代码：

```
var partition = d3.layout.partition()
    .children(function(d) {
        return Array.isArray(d.values) ? d.values : null;
    })
    .value(function(d) {
        return d.values;
    });
```

在 ❶ 和 ❷ 处，我们提供了一个自定义函数来返回节点的子节点。如果节点的 `.values` 属性是一个数组，那么该属性就包含子节点。否则，该节点没有子节点，我们返回 `null`。然后在 ❸ 和 ❹ 处，我们提供一个自定义函数来返回节点的值。由于该函数仅在不存在子节点时使用，因此 `.values` 属性必须包含节点值。

## 第 6 步：绘制可视化图表

为了达到这一步我们花费了一些功夫，但现在我们准备好绘制可视化图表了。在这里，我们可以看到所有努力的成果。只需几行代码即可创建可视化图表。

```
var path = g.selectAll("path")
    .data(partition.nodes(hierarchy))
    .enter().append("path")
    .attr("d", arc);
```

这段代码遵循我们在所有 D3.js 示例中使用的相同结构。在 ❶ 处，我们创建了一个代表数据的 SVG 元素选择集；在这种情况下，我们使用的是 `path` 元素。然后我们使用自定义的分区布局将选择集与分层数据绑定。在 ❷ 处，我们识别出（尚未）关联 SVG 元素的数据值，并在 ❸ 处为这些值创建新元素。最后一步依赖于我们在第 4 步中创建的 `.arc()` 函数。我们还没有添加任何颜色或标签，但从图 7-13 可以看出，我们的方向是正确的。

**图 7-13：** D3.js 处理创建旭日图（sunburst diagram）所需的数学计算。

### 第 7 步：为区域上色

现在我们可以将注意力转向为可视化图表上色。我们希望给每个区域一个唯一的、主导的颜色，然后为该区域内的州和县对该颜色进行深浅着色。一个很好的切入点是另一种类型的 D3.js 比例尺：用于颜色的分类比例尺（categorical scale）。到目前为止我们看到的所有比例尺都是基数比例尺（cardinal scales）；它们将数值映射到可视化的属性。分类比例尺处理的是非数值的数据值；相反，这些值仅代表某个量的不同类别。在我们的案例中，区域代表分类数据。毕竟，新英格兰或西南部在本质上没有任何数值特性。

顾名思义，分类颜色比例尺将不同的类别值映射到不同的颜色。D3.js 包含几种此类预定义的颜色比例尺。由于我们的数据中区域少于 10 个，因此 `d3.scale.category10()` 比例尺在这个示例中运行良好。图 7-14 显示了该比例尺中的颜色。

**图 7-14：** D3.js 包含用于分类数据的颜色比例尺。

我们的下一个任务是将此比例尺中的颜色分配给可视化图表中的圆弧。为此，我们将定义自己的 `color()` 函数。该函数将接收来自分区布局的数据节点作为输入。

```
var color = function(d) {
    var colors;
    if (!d.parent) {
        colors = d3.scale.category10();
        d.color = "#fff";
    }

    // 需要更多代码...
```

首先，在 ❶ 处，我们创建了一个本地变量用于存储颜色。然后我们检查输入节点是否为层级结构的根节点。如果是，我们在 ❷ 处为节点的子节点创建颜色比例尺，并在 ❸ 处为该节点分配自己的颜色。我们可视化图表中的根节点（代表整个美国）将是白色。分配的颜色最终将由函数返回。

在为子节点创建颜色比例尺后，我们要将具体的颜色分发给这些节点。不过这里有一个小问题：`d.children` 数组中的节点并不一定按照我们希望在可视化中呈现的顺时针顺序排列。为了确保比例尺中的颜色按顺序分发，我们必须先对 `d.children` 数组进行排序。以下是此步骤的完整代码。

```
if (d.children) {
    d.children.map(function(child, i) {
        return {value: child.value, idx: i};
    }).sort(function(a,b) {
        return b.value - a.value
    }).forEach(function(child, i) {
        d.children[child.idx].color = colors(i);
    });
}
```



在第一行中，我们确保存在一个子节点数组。如果存在，我们创建该子节点数组的一个副本，其中仅包含节点值及其原始数组索引在1。然后，在2处，我们根据节点值对该副本进行排序。最后，在3处，我们遍历排序后的数组并为子节点分配颜色。

到目前为止，我们已经创建了一个分类颜色比例尺，并将其颜色分配给了一级子节点。这处理了各区域的颜色，但还有州和县需要颜色。对于这些，我们可以创建一个基于父节点颜色的不同比例尺。让我们回到函数定义，为非根节点添加一个`else`子句。在这个子句中，我们同样为子节点创建一个颜色比例尺。然而，这些子节点不是区域；它们是州或县。对于一个区域的州或一个州的县，我们不希望它们拥有像分类比例尺那样独特、鲜明的颜色。相反，我们希望颜色与父节点的颜色相关。这需要一个线性渐变。

```javascript
var color = function(d) {
  var colors;
  if (!d.parent) {
    // 按上述方式处理根节点...
  } else if (d.children) {

    var startColor = d3.hcl(d.color)
        .darker(),
      endColor   = d3.hcl(d.color)
        .brighter();

    colors = d3.scale.linear()
      .interpolate(d3.interpolateHcl)
      .range([
        startColor.toString(),
        endColor.toString()
      ])
      .domain([0,d.children.length+1]);

  }

  // 代码继续...
```

从1开始，我们定义渐变的起始颜色和结束颜色。为了创建这些颜色，我们从父节点的颜色（`d.color`）开始，将其加深或变亮。在这两种情况下，我们都使用色调、色度和亮度（HCL）作为颜色操作的基础。与更常见的RGB颜色空间的纯数学基础不同，HCL颜色空间基于人类视觉感知。使用HCL通常会产生视觉上更令人愉悦的渐变。

从2开始的代码块实际创建了渐变。我们使用的是D3.js线性比例尺和一个用于HCL颜色的内置插值算法3。我们的渐变在起始和结束颜色之间变化4，其定义域是节点子节点的索引5。

现在我们需要做的就是在创建每个数据值的`<path>`元素时分配适当的颜色。这需要在创建这些路径的代码中添加一行代码：`.attr("fill", color)`。

```javascript
var path = g.selectAll("path")
    .data(partition.nodes(hierarchy))
    .enter().append("path")
    .attr("d", arc)
    .attr("fill", color);
```

如图7-15所示，我们的可视化现在包含了适当的颜色。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_277_0.png)

**图7-15：** D3.js提供了工具来为可视化（如我们的旭日图）添加吸引人的颜色。

### 步骤8：使可视化具有交互性

为了结束这个例子，我们将添加一些交互性。当用户单击图表中的一个区域时，图表将放大以显示该区域的更多细节。为了强调主题，我们将为这个缩放创建一个自定义的旋转动画效果。这个步骤中最简单的部分是添加处理点击事件的函数。我们可以在将`<path>`元素添加到页面时完成此操作。

```javascript
var path = g.selectAll("path")
    .data(partition.nodes(hierarchy))
    .enter().append("path")
      .attr("d", arc)
      .attr("fill", color)
      .on("click", handleClick);
```

`handleClick`函数是我们必须编写的事件处理程序。从概念上讲，该函数非常简单。当用户单击一个区域时，我们希望修改所有路径，使该区域成为可视化的焦点。完整的函数在以下代码中显示。

```javascript
function handleClick(datum) {
    path.transition().duration(750)
        .attrTween("d", arcTween(datum));
};
```

该函数的单个参数是与被单击元素对应的数据值。按照惯例，D3.js使用`d`表示该值；然而，在这种情况下，我们使用`datum`是为了避免与SVG的“d”属性混淆。函数的第一行引用了可视化中的所有路径，并为这些路径设置了一个动画过渡。下一行告诉D3.js我们要过渡哪些值。在这种情况下，我们正在更改`<path>`元素的属性（因此我们使用函数`attrTween`），我们正在更改的具体属性是“d”属性（该函数的第一个参数）。第二个参数`arcTween(datum)`是一个返回函数的函数。

以下是`arcTween()`的完整实现。

```javascript
function arcTween(datum) {
    var thetaDomain = d3.interpolate(theta.domain(),
                                  [datum.x, datum.x + datum.dx]),
        radiusDomain = d3.interpolate(radius.domain(),
                                  [datum.y, 1]),
        radiusRange  = d3.interpolate(radius.range(),
                                  [datum.y ? 20 : 0, maxRadius]);

    return function calculateNewPath(d, i) {
        return i ?
            function interpolatePathForRoot(t) {
                return arc(d);
            } :
            function interpolatePathForNonRoot(t) {
                theta.domain(thetaDomain(t));
                radius.domain(radiusDomain(t)).range(radiusRange(t));
                return arc(d);
            };
    };
};
```

你可以看到这个代码块定义了几个不同的函数。首先，是`arcTween()`。它返回另一个函数`calculateNewPath()`，而该函数返回`interpolatePathForRoot()`或`interpolatePathForNonRoot()`。在我们查看实现细节之前，让我先概述一下这些函数之间的区别。

- `arcTween()`在单击事件处理程序中调用一次（针对单次单击）。它的输入参数是与被单击元素对应的数据值。
- 然后，`calculateNewPath()`为每个路径元素调用一次，每次单击总共调用702次。它的输入参数是路径元素的数据值和索引。
- `interpolatePathForRoot()`或`interpolatePathForNonRoot()`为每个路径元素多次调用。每次调用都提供输入参数`t`（代表时间），它表示当前动画过渡的进度量。时间参数从动画开始时的0到动画结束时的1。例如，如果D3.js需要100个单独的动画步骤来完成过渡，那么这些函数在每次单击时将被调用70,200次。

现在我们知道了每个函数何时被调用，我们可以开始看看它们实际做什么。一个具体的例子绝对有帮助，所以让我们考虑当用户单击肯塔基州时会发生什么。如图7-16所示，它位于可视化右上部分的第二行。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_279_0.png)

**图7-16：** 高亮显示肯塔基州的龙卷风目击旭日图

与该SVG `<path>`关联的数据值将具有由分区布局计算的属性，具体为：

- x值为0.051330798479087454
- y值为0.5
- dx值为0.041825095050703422
- dy值为0.25

就我们的可视化而言，该区域从角度位置18.479°（x）开始，并继续15.057°（dx）。其最内半径在距中心177像素（y）处开始。当用户单击肯塔基州时，我们希望可视化放大到肯塔基州及其县。那就是图7-17中突出显示的区域。角度从18.479°开始，继续15.057°；半径从177像素开始，一直到`maxRadius`值，总长度为73像素。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_280_0.png)

**图7-17：** 当用户单击肯塔基州时，我们希望可视化聚焦于那个小区域。

这个具体的例子有助于解释`arcTween()`的实现。该函数首先创建三个`d3.interpolate`对象。这些对象提供了一种方便的方式来处理插值的数学计算。第一个对象从起始`theta`定义域（最初为0到1）插值到我们想要的子集（对于肯塔基州是0.051到0.093）。第二个对象对半径做同样的事情，从起始半径定义域（最初为0到1）插值到我们想要的子集（对于肯塔基州及其县是0.5到1）。最后一个对象提供了一个新的

半径的插值范围。如果被点击的元素的 y 值不为零，新范围将从 20 开始，而不是 0。如果被点击的元素是表示整个美国的 `<path>`，那么范围会恢复到初始起始值 0。

`arcTween()` 在创建 `d3.interpolate` 对象后返回 `calculateNewPath` 函数。D3.js 会对每个 `<path>` 元素调用一次此函数。当执行时，`calculateNewPath()` 会检查关联的 `<path>` 元素是否是根节点（代表整个美国）。如果是，`calculateNewPath()` 会返回 `interpolatePathForRoot` 函数。对于根节点，无需插值，因此所需的路径就是我们的 `arc()` 函数（来自步骤 4）创建的常规路径。然而，对于所有其他元素，我们使用 `d3.interpolate` 对象重新定义 `theta` 和 `radius` 比例尺。我们不再使用完整的 0 到 2π 和 0 到 `maxRadius` 范围，而是将这些比例尺设置为所需的焦点区域。此外，我们使用过渡进度参数 `t` 来插值计算我们距离这些目标值的程度。比例尺重新定义后，调用 `arc()` 函数将返回适合新比例尺的路径。随着过渡的进行，路径会自行重塑以适应预期的结果。你可以在图 7-18 中看到中间步骤。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_281_0.png)
**图 7-18：** 过渡动画平滑地将可视化缩放到焦点区域。

通过这段最后的代码，我们的可视化就完成了。图 7-19 展示了结果。它包含一些额外的悬停效果，代替了真正的图例；你可以在本书的源代码（*http://jsDataV.is/source/*）中找到完整的实现。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_282_0.png)
**图 7-19：** D3.js 提供了构建此类复杂自定义交互式可视化（如这个可缩放的动画旭日图）所需的所有工具。

## 总结

正如我们在这些示例中所看到的，D3.js 是一个用于构建 JavaScript 可视化的非常强大的库。要有效地使用它，需要比本书中介绍的大多数其他库更深入地理解 JavaScript 技术。但是，如果你投入时间学习 D3.js，你将对结果拥有更多的控制权和灵活性。

# 8 在浏览器中管理数据

到目前为止，本书中我们已经介绍了许多可视化工具和技术，但我们还没有花太多时间考虑数据可视化中的数据部分。在很多情况下，强调可视化是恰当的。特别是如果数据是静态的，我们可以在数据被表示到 JavaScript 之前，花所有需要的时间来清理和组织它。但是，如果数据是动态的，我们别无选择，只能将原始源直接导入我们的 JavaScript 应用程序，该怎么办？我们对来自第三方 REST API、Google Docs 电子表格或自动生成的 CSV 文件的数据控制能力要弱得多。对于这类数据源，我们经常需要在浏览器中验证、重新格式化、重新计算或以其他方式操作数据。

本章介绍一个在 Web 浏览器中管理大型数据集特别有用的 JavaScript 库：Underscore.js（http://underscorejs.org/）。我们将涵盖 Underscore.js 的以下方面：

-   函数式编程，Underscore.js 所倡导的编程风格
-   使用 Underscore.js 工具处理简单数组
-   增强 JavaScript 对象
-   操作对象集合

本章的格式与本书的其他章节不同。我们不会涵盖几个中等复杂度的示例，而是会查看许多简单、简短的示例。每个部分将几个相关的示例收集在一起，但每个简短示例都是独立的。第一部分甚至更加不同。它是一个简要介绍函数式编程的章节，通过一步步从更常见的命令式编程风格迁移来展开。理解函数式编程非常有帮助，因为它的哲学是几乎所有 Underscore.js 工具的基础。

本章是对 Underscore.js 库的导览，特别关注数据管理。（为了契合本书对数据可视化的整体重点，它也包含了一些插图。）我们将在后续章节的一个大型 Web 应用项目中看到此处涵盖的许多 Underscore.js 工具的实际应用。

## 使用函数式编程

当我们在处理属于可视化一部分的数据时，我们经常需要逐项遍历数据，以进行转换、提取或以其他方式操作它以适应我们的应用程序。仅使用核心 JavaScript 语言，我们的代码可能会依赖于如下所示的 `for` 循环：

```javascript
for (var i=0, len=data.length; i<len; i++) {
    // Code continues...
}
```

尽管这种被称为命令式编程的风格是常见的 JavaScript 习惯用法，但它在大型、复杂的应用程序中可能会带来一些问题。特别是，它可能导致代码比必要更难调试、测试和维护。本节介绍一种不同的编程风格——函数式编程——它消除了许多这些问题。正如你将看到的，函数式编程可以产生更简洁、更可读的代码，因此通常也更不易出错。

为了比较这两种编程风格，让我们考虑一个简单的编程问题：编写一个函数来计算斐波那契数。前两个斐波那契数是 0 和 1，后续的数字是前两个值的和。序列以如下方式开始：

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, . . .

### 步骤 1：从命令式版本开始

首先，让我们考虑这个问题的传统命令式方法。这是第一次尝试：

```javascript
var fib = function(n) {
    // If 0th or 1st, just return n itself
    if (n < 2) return n;

    // Otherwise, initialize variable to compute result
    var f0=0, f1=1, f=1;

    // Iterate until we reach n
    for (i=2; i<=n; i++) {

        // At each iteration, slide the intermediate
        // values down a step
        f0 = f1 = f;

        // And calculate sum for the next pass
        f = f0 + f1;
    }

    // After all the iterations, return the result
    return f;
}
```

这个 `fib()` 函数以参数 `n` 作为输入，并返回第 n 个斐波那契数作为输出。（按照惯例，第 0 个和第 1 个斐波那契数分别是 0 和 1。）

### 步骤 2：调试命令式代码

如果你没有仔细检查，你可能会惊讶地发现前面这个简单的例子包含了三个错误。当然，这是一个精心设计的例子，错误是故意的，但你能在不继续阅读的情况下找到所有这些错误吗？更关键的是，即使一个简单的例子就能隐藏这么多错误，你能想象在复杂的 Web 应用程序中可能潜藏着什么吗？

为了理解为什么命令式编程会引入这些错误，让我们一个一个地修复它们。

一个错误在 `for` 循环中：

```javascript
for (i=2; i<=n; i++) {
```

决定循环终止的条件检查的是小于或等于（<=）值；相反，它应该检查小于（<）值。

第二个错误出现在这一行：

```javascript
f0 = f1 = f;
```

尽管我们是从左到右思考和阅读（至少在英语中是这样），但 JavaScript 是从右到左执行多个赋值的。这个语句不是移动变量中的值，而是简单地将 `f` 的值赋给所有三个变量。我们需要将这个单一语句分解为两个：

```javascript
f0 = f1;
f1 = f;
```

最后一个错误是最微妙的，它同样在 `for` 循环中。我们使用了局部变量 `i`，但我们没有声明它。因此，JavaScript 会将其视为全局变量。这不会导致我们的函数返回不正确的结果，但它很可能在应用程序的其他地方引入冲突和一个难以发现的 bug。正确的代码将变量声明为局部变量：

```javascript
for (var i=2; i<n; i++) {
```

### 步骤 3：理解命令式编程可能引入的问题

这段简短而直接的代码中的错误旨在说明命令式编程中普遍存在的一些问题特征。特别是，条件逻辑和状态变量，就其本质而言，容易引发某些错误。

考虑第一个错误。它的错误在于对终止循环的条件使用了不正确的测试（<= 而不是 <）。精确的条件逻辑对于计算机程序至关重要，但这种精确性并非总是自然而然地为大多数人（包括程序员）所具备。条件逻辑必须完美，而有时做到完美是很棘手的。

另外两个错误都与状态变量有关，第一种情况是 `f0` 和 `f1`，第二种情况是 `i`。这里同样存在程序员思考方式与程序运行方式之间的差异。当程序员编写遍历数字的代码时，他们可能专注于手头的具体问题。很容易忽略对应用程序其他区域的潜在影响。更技术性地说，状态变量可能在程序中引入副作用，而副作用可能导致错误。



### 第 4 步：使用函数式编程风格重写

函数式编程的支持者声称，通过消除条件语句和状态变量，函数式编程风格可以产生比命令式编程更简洁、更易维护且更不易出错的代码。

“函数式编程”中的“函数”并非指编程语言中的函数，而是指像 y=f(x) 这样的数学函数。函数式编程尝试在计算机编程的环境中模拟数学函数。函数式编程通常不使用 for 循环来遍历数值，而是使用递归，即一个函数多次调用自身以进行计算或操作数值。

以下是我们使用函数式编程实现斐波那契算法的方法：

```
var fib = function(n) { return n < 2 ? n : fib(n-1) + fib(n-2); }
```

请注意，这个版本没有状态变量，且除了处理 0 或 1 的边界情况外，没有条件语句。它要简洁得多，而且请注意代码几乎逐字镜像了原问题的描述：“前两个斐波那契数是 0 和 1”对应于 `n < 2 ? n`，“随后的数字是前两个值的和”对应于 `fib(n-1) + fib(n-2)`。

函数式编程的实现通常直接表达期望的结果。因此，它们可以最大限度地减少中间算法中出现误解或错误的机会。

### 第 5 步：评估性能

从目前所见来看，似乎我们应该始终采用函数式编程风格。当然，函数式编程有其优点，但它也可能存在一些显著的缺点。斐波那契代码就是一个完美的例子。由于函数式编程摒弃了循环的概念，我们的示例改为依赖递归。

在我们的具体案例中，`fib()` 函数在每一层都会调用自身两次，直到递归达到 0 或 1。由于每个中间调用本身又会产生更多中间调用，调用 `fib()` 的次数呈指数级增加。通过执行 `fib(28)` 来查找第 28 个斐波那契数会导致对 `fib()` 函数进行超过一百万次调用。

你可以想象，由此产生的性能是完全不可接受的。表 8-1 显示了 `fib()` 的函数式版本和命令式版本的执行时间。

**表 8-1：fib() 的执行时间**

| 版本 | 参数 | 执行时间 (ms) |
|---------|-----------|---------------------|
| 命令式 | 28 | 0.231 |
| 函数式 | 28 | 296.9 |

如你所见，函数式编程版本的速度慢了一千多倍。在现实世界中，这样的性能很少能被接受。

### 第 6 步：解决性能问题

幸运的是，我们可以在不承受性能损失的情况下获得函数式编程的益处。我们只需转向轻量但功能强大的 Underscore.js 库。正如该库的网页所解释的：

> Underscore 是一个为 JavaScript 提供的工具带库，它提供了……函数式编程支持。

当然，我们需要在网页中包含该库。如果你是单独引入库，Underscore.js 在许多内容分发网络（如 CloudFlare）上都可用。

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title></title>
    </head>
    <body>
        <!-- Content goes here -->
        <script
            src="//cdnjs.cloudflare.com/ajax/libs/underscore.js/1.4.4/underscore-min.js">
        </script>
    </body>
</html>
```

有了 Underscore.js，我们现在可以优化斐波那契实现的性能。

递归实现的问题在于它导致了许多不必要的 `fib()` 调用。例如，执行 `fib(28)` 需要调用 `fib(3)` 超过 100,000 次。而每次调用 `fib(3)` 时，返回值都是从头开始重新计算的。如果实现方式仅调用一次 `fib(3)`，并且后续每次需要知道 `fib(3)` 的值时都复用之前的结果而不是重新计算，效果会更好。实际上，我们希望在 `fib()` 函数前实现一个缓存。缓存可以消除重复计算。

这种方法被称为“记忆化”（memoizing），Underscore.js 库提供了一个简单的方法来自动且透明地对 JavaScript 函数进行记忆化。不出所料，该方法名为 `memoize()`。要使用它，我们首先将想要记忆化的函数包裹在 Underscore 对象中。就像 jQuery 使用美元符号 (`$`) 进行包裹一样，Underscore.js 使用下划线字符 (`_`)。

包裹函数后，我们只需调用 `memoize()` 方法。以下是完整代码：

```
var fib = _( function(n) {
    return n < 2 ? n : fib(n-1) + fib(n-2);
} ).memoize()
```

如你所见，我们并没有失去函数式编程的任何可读性或简洁性。而且在这个实现中引入 Bug 仍然是一个挑战。唯一的实质性变化是性能，且性能有了显著提升，如表 8-2 所示。

| 版本 | 参数 | 执行时间 (ms) |
|---------|-----------|-------------------|
| 命令式 fib() | 28 | 0.231 |
| 函数式 fib() | 28 | 296.9 |
| 记忆化 fib() | 28 | 0.352 |

仅仅通过引入 Underscore.js 库并使用其一个方法，我们的函数式实现就几乎拥有了与命令式版本相同的性能。

在本章的其余部分，我们将研究 Underscore.js 提供的许多其他改进和实用工具。凭借对函数式编程的支持，Underscore.js 使在浏览器中处理数据变得简单得多。

## 处理数组

如果你的可视化依赖大量数据，那么这些数据极有可能包含在数组中。遗憾的是，在处理数组时，人们很容易倾向于使用命令式编程。数组暗示了编程循环的使用，而正如我们之前所见，编程循环是一种经常导致错误的命令式结构。如果我们能避免循环而依赖函数式编程，就可以提高 JavaScript 代码的质量。JavaScript 核心语言包含一些实用工具和方法来帮助应用程序以函数式风格处理数组，但 Underscore.js 增加了许多其他工具。本节将介绍许多对数据可视化最有用的一类 Underscore.js 数组实用工具。

### 按位置提取元素

如果你的可视化只需要数组的一个子集，Underscore.js 提供了许多实用工具，使提取正确的部分变得简单。对于以下示例，我们将考虑一个简单的数组（如图 8-1 所示）。

```
var arr = [1,2,3,4,5,6,7,8,9];
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_291_0.png)

**图 8-1：** *Underscore.js 拥有许多实用工具，使处理数组变得简单。*

Underscore.js 的 `first()` 方法提供了一种简单的方式来提取数组的第一个元素，或前 *n* 个元素（见图 8-2）：

```
> _(arr).first()
1
> _(arr).first(3)
[1, 2, 3]
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_291_1.png)

**图 8-2：** *`first()` 函数返回数组中的第一个元素或前 n 个元素。*

请注意，`first()`（不带任何参数）返回一个简单的元素，而 `first(n)` 返回一个元素数组。这意味着，例如，`first()` 和 `first(1)` 的返回值不同（在示例中分别是 1 和 [1]）。

正如你所预料的，Underscore.js 还有一个 `last()` 方法用于从数组末尾提取元素（见图 8-3）。

```
> _(arr).last()
9
> _(arr).last(3)
[7, 8, 9]
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_291_2.png)

**图 8-3：** *`last()` 函数返回数组中的最后一个元素或最后 n 个元素。*

在没有任何参数的情况下，`last()` 返回数组中的最后一个元素。带有参数 *n* 时，它返回一个包含原数组最后 *n* 个元素的新数组。



这两个函数（`.first(3)` 和 `.last(3)`）的更通用版本，如果使用命令式风格实现，则需要一些潜在的复杂（且容易出错）的代码。然而，在 Underscore.js 支持的函数式风格中，我们的代码则简洁明了。

如果你想从数组的开头提取元素，但你不知道结果中需要包含多少个元素，而只知道想要忽略多少个元素怎么办？换句话说，你需要“除了最后 n 个之外的所有”元素。`initial()` 方法执行此类提取（见图 8-4）。与所有这些方法一样，如果你省略了可选参数，Underscore.js 将默认其值为 1。

```
> _(arr).initial()
> [1, 2, 3, 4, 5, 6, 7, 8]
> _(arr).initial(3)
> [1, 2, 3, 4, 5, 6]
```

| `_(arr).initial()` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

| `_(arr).initial(3)` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

**图 8-4：** *initial() 函数返回数组中除最后一个元素之外的所有元素，或除最后 n 个元素之外的所有元素。*

最后，你可能需要 `initial()` 的相反操作。`rest()` 方法跳过数组开头定义数量的元素，并返回剩余的所有内容（见图 8-5）。

```
> _(arr).rest()
> [2, 3, 4, 5, 6, 7, 8, 9]
> _(arr).rest(3)
> [4, 5, 6, 7, 8, 9]
```

| `_(arr).rest()` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

| `_(arr).rest(3)` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

**图 8-5：** *rest() 函数返回数组中除第一个元素之外的所有元素，或除前 n 个元素之外的所有元素。*

同样地，使用传统的命令式编程来实现这些函数会很麻烦，但使用 Underscore.js 则轻而易举。

## 合并数组

Underscore.js 包含另一组用于合并两个或多个数组的实用工具。这些包括模拟标准数学集合运算的函数，以及更复杂的组合方式。在接下来的几个示例中，我们将使用两个数组，一个包含前几个斐波那契数，另一个包含前五个偶数（见图 8-6）。

```
var fibs = [0, 1, 1, 2, 3, 5, 8];
var even = [0, 2, 4, 6, 8];
```

| fibs | 0 | 1 | 1 | 2 | 3 | 5 | 8 |
| --- | --- | --- | --- | --- | --- |



若要在数组中间的某个位置开始搜索，可以将起始位置作为 `indexOf()` 的第二个参数指定。

```
> var arr = [2, 3, 5, 7, 11, 7, 5, 3, 2];
> _(arr).indexOf(5, 4)
6
```

您还可以使用 `lastIndexOf()` 方法从数组末尾向后搜索。

```
> var arr = [2, 3, 5, 7, 11, 7, 5, 3, 2];
> _(arr).lastIndexOf(5)
6
```

如果您不想从数组的最末端开始，可以传入一个可选参数作为起始索引。

Underscore.js 为已排序数组提供了一些有用的优化。`uniq()` 和 `indexOf()` 方法都接受一个可选的布尔值参数。如果该参数为 `true`，则函数会假设数组已排序。这种假设所带来的性能提升在处理大型数据集时尤为显著。

该库还包含一个特殊的 `sortedIndex()` 函数。该函数同样假设输入数组已排序。它会查找一个特定值*应当*被插入的位置，以维持数组的排序顺序。

```
> var arr = [2, 3, 5, 7, 11];
> _(arr).sortedIndex(6)
3
```

如果您拥有自定义排序函数，也可以将其传递给 `sortedIndex()`。

## 生成数组

我将提到的最后一个数组实用工具是一个用于生成数组的便捷方法。`range()` 方法告知 Underscore.js 创建一个具有指定元素数量的数组。您还可以指定起始值（默认为 0）以及相邻值之间的增量（默认为 1）。

```
> _.range(10)
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
> _.range(20, 10)
[20, 21, 22, 23, 24, 25, 26, 27, 28, 29]
> _.range(0, 10, 100)
[0, 100, 200, 300, 400, 500, 600, 700, 800, 900]
```

如果您需要生成与 y 轴值数组相匹配的 x 轴值，`range()` 函数会非常有用。

```
> var yvalues = [0.1277, 1.7803, 1.7697, 3.1882]
> _.zip(_.range(yvalues.length),yvalues)
[ [ 0, 0.1277], [1, 1.2803], [2, 1.7697], [3, 3.1882] ]
```

这里我们使用 `range()` 来生成匹配的 x 轴值，并使用 `zip()` 将它们与 y 值结合起来。

## 增强对象

虽然前一节的示例显示的是数值数组，但我们的可视化数据通常由 JavaScript 对象而非简单的数字组成。如果我们通过 REST 接口获取数据，这种情况尤为常见，因为这类接口几乎总是以 JavaScript 对象表示法 (JSON) 交付数据。如果我们希望在不借助命令式结构的情况下增强或转换对象，Underscore.js 提供了另一组可以提供帮助的实用工具。对于接下来的示例，我们可以使用一个简单的 `pizza` 对象（见图 8-12）。

```
var pizza = {
    size: 10,
    crust: "thin",
    cheese: true,
    toppings: [ "pepperoni", "sausage" ]
};
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_298_0.png)

**图 8-12：** Underscore.js 拥有许多用于处理任意 JavaScript 对象的实用工具。

## 处理键与值

Underscore.js 包含了几个用于处理构成对象的键（keys）和值（values）的方法。例如，`keys()` 函数会创建一个仅由对象键组成的数组（见图 8-13）。

```
> _(pizza).keys()
[ "size", "crust", "cheese", "toppings"]
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_299_0.png)

**图 8-13**：*keys() 函数以数组形式返回对象的键。*

同样地，`values()` 函数会创建一个仅由对象值组成的数组（图 8-14）。

```
> _(pizza).values()
[10, "thin", true, ["pepperoni", "sausage"]]
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_299_1.png)

**图 8-14**：*values() 函数以数组形式仅返回对象的值。*

`pairs()` 函数会创建一个二维数组。外层数组的每个元素本身就是一个包含对象键及其对应值的数组（图 8-15）。

```
> _(pizza).pairs()
[
  ["size", 10],
  ["crust", "thin"],
  ["cheese", true],
  ["toppings", ["pepperoni", "sausage"]]
]
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_299_2.png)

**图 8-15**：*pairs() 函数将对象转换为数组对数组。*

为了反转这一转换并将数组转换为对象，我们可以使用 `object()` 函数。

```
> var arr = [[ "size", 10], [ "crust", "thin"], [ "cheese", true], [ "toppings", [ "pepperoni", "sausage" ] ]]
> _(arr).object()
{ size: 10, crust: "thin", cheese: true, toppings: [ "pepperoni", "sausage"] }
```

最后，我们可以使用 `invert()` 函数交换对象中键和值的角色（图 8-16）。

```
> _(pizza).invert()
{10: "size", thin: "crust", true: "cheese", "pepperoni,sausage": "toppings"}
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_300_0.png)

**图 8-16：** *invert()* 函数交换对象中的键和值。

如前例所示，即使值不是简单类型，Underscore.js 也能反转对象。在这种情况下，它将数组 `["pepperoni","sausage"]` 通过逗号连接单个数组元素转换为一个值，从而创建键 `"pepperoni,sausage"`。

另外请注意，JavaScript 要求对象的所有键必须是唯一的。但对于值来说不一定如此。如果您有一个对象，其中多个键具有相同的值，那么 *invert()* 在反转后的对象中仅保留这些键中的最后一个。例如，`_({key1: value, key2: value}).invert()` 将返回 `{value: key2}`。

## 清理对象子集

当您想要通过删除不必要的属性来清理对象时，可以使用 Underscore.js 的 *pick()* 函数。只需向其传递您想要保留的属性列表（图 8-17）。

```
> _(pizza).pick("size","crust")
{size: 10, crust: "thin"}
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_300_1.png)

**图 8-17：** *pick()* 函数从对象中选择特定属性。

我们也可以通过使用 `omit()` 并列出想要删除的属性来执行与 pick() 相反的操作（图 8-18）。Underscore.js 会保留对象中的所有其他属性。

```
> _(pizza).omit( "size","crust")
{cheese: true, toppings: [ "pepperoni","sausage"]}
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_301_0.png)

**图 8-18：** omit() 函数从对象中移除属性。

## 更新属性

在更新对象时，一个常见需求是确保对象包含某些属性，并且这些属性具有适当的默认值。Underscore.js 为此目的提供了两个实用工具。

这两个实用工具 `extend()` 和 `defaults()` 都从一个对象开始，并根据其他对象的属性来调整其属性。如果辅助对象包含原对象缺失的属性，这些工具会将这些属性添加到原对象中。这两个工具的不同之处在于如何处理原对象中已经存在的属性。`extend()` 函数会用新值覆盖原属性（见图 8-19）：

```
> var standard = { size: 12, crust:  "regular", cheese: true }
> var order = { size: 10, crust:  "thin",
>   toppings: [ "pepperoni","sausage"] };
> _.extend(standard, order)
> { size: 10, crust:  "thin", cheese: true,
>   toppings: [ "pepperoni","sausage"] };
```

与此同时，`defaults()` 会保持原属性不变（图 8-20）：

```
> var order = { size: 10, crust:  "thin",
>   toppings: [ "pepperoni","sausage"] };
> var standard = { size: 12, crust:  "regular", cheese: true }
> _.defaults(order, standard)
> { size: 10, crust:  "thin",
>   toppings: [ "pepperoni","sausage"], cheese: true };
```

![](img/ed03fa24c397ba7733b8b9b92bb2b106_302_0.png)

**图 8-19：** extend() 函数更新对象并添加缺失属性。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_302_1.png)

**图 8-20：** defaults() 函数向对象添加缺失属性。

请注意，`extend()` 和 `defaults()` 都会直接修改原对象；它们不会创建该对象的副本并返回。例如，请考虑以下代码：

```
> var order = { size: 10, crust: "thin",
> toppings: ["pepperoni","sausage"] };
> var standard = { size: 12, crust: "regular", cheese: true }
> var pizza = _.extend(standard, order)
> { size: 10, crust: "thin", cheese: true,
> toppings: ["pepperoni","sausage"] };
```

这段代码将 `pizza` 变量设置成了您预期那样，但它同时也将 `standard` 变量设置成了同一个对象。更具体地说，代码使用 `order` 的属性修改了 `standard`，然后将新变量 `pizza` 等于 `standard`。对 `standard` 的修改可能并非本意。如果您需要以不修改输入参数的方式使用 `extend()` 或 `defaults()`，请从一个空对象开始。

```
> var order = { size: 10, crust: "thin",
> toppings: ["pepperoni","sausage"] };
> var standard = { size: 12, crust: "regular", cheese: true }
> var pizza = _.extend({}, standard, order)
> { size: 10, crust: "thin", cheese: true,
> toppings: ["pepperoni","sausage"] };
```

这个版本让我们得到了所需的 `pizza` 对象，而没有修改 `standard`。

## 操作集合

到目前为止，我们已经看到了各种专门适用于数组或对象的 Underscore.js 工具。接下来，我们将看到一些用于通用集合操作的工具。在 Underscore.js 中，数组和对象都被视为集合，因此本节中的工具可以应用于纯数组、纯对象或两者结合的数据结构。在本节中，我们将尝试在对象数组上使用这些工具，因为这是我们在数据可视化上下文中最经常处理的数据结构。

这是一个我们可以用于后续示例的小数据集。它包含了 2012 年美国职棒大联盟（MLB）赛季的一些统计数据。

```
var nationalLeague = [
  { name: "Arizona Diamondbacks", wins: 81, losses: 81,
    division: "west" },
  { name: "Atlanta Braves", wins: 94, losses: 68,
    division: "east" },
  { name: "Chicago Cubs", wins: 61, losses: 101,
    division: "central" },
  { name: "Cincinnati Reds", wins: 97, losses: 65,
    division: "central" },
  { name: "Colorado Rockies", wins: 64, losses: 98,
    division: "west" },
];
```



```javascript
{ name: "休斯顿太空人", wins: 55, losses: 107,
  division: "central" },
{ name: "洛杉矶道奇", wins: 86, losses: 76,
  division: "west" },
{ name: "迈阿密马林鱼", wins: 69, losses: 93,
  division: "east" },
{ name: "密尔沃基酿酒人", wins: 83, losses: 79,
  division: "central" },
{ name: "纽约大都会", wins: 74, losses: 88,
  division: "east" },
{ name: "费城费城人", wins: 81, losses: 81,
  division: "east" },
{ name: "匹兹堡海盗", wins: 79, losses: 83,
  division: "central" },
{ name: "圣地亚哥教士", wins: 76, losses: 86,
  division: "west" },
{ name: "旧金山巨人", wins: 94, losses: 68,
  division: "west" },
{ name: "圣路易斯红雀", wins: 88, losses: 74,
  division: "central" },
{ name: "华盛顿国民", wins: 98, losses: 64,
  division: "east" }
};
```

## 使用迭代工具

在上一节中，我们了解了传统 JavaScript 迭代循环的一些局限性，以及函数式编程可以提供的改进。我们的斐波那契示例通过递归消除了迭代，但许多算法并不适合递归实现。在这些情况下，我们仍然可以采用函数式编程风格，方法是利用 Underscore.js 中的迭代工具。

最基础的 Underscore 工具是 `each()`。它在集合的每个元素上执行一个任意函数，通常可以作为传统 `for (i=0; i<len; i++)` 循环的直接函数式替代。

```javascript
> _(national_league).each(function(team) { console.log(team.name); })
Arizona Diamondbacks
Atlanta Braves
// 控制台输出继续...
Washington Nationals
```

如果你熟悉 jQuery 库，你可能知道 jQuery 包含一个类似的 `$.each()` 工具。然而，Underscore.js 和 jQuery 的版本之间有两个重要区别。首先，传递给迭代器函数的参数不同。Underscore.js 对数组传递 `(element, index, list)`，对简单对象传递 `(value, key, list)`，而 jQuery 传递 `(index, value)`。其次，至少在撰写本文时，根据浏览器的不同，Underscore.js 的实现速度可能比 jQuery 版本快得多。（jQuery 也包含一个类似 Underscore.js 方法的 `$.map()` 函数。）

Underscore.js 的 `map()` 方法遍历集合，并用任意函数转换每个元素。它返回一个包含转换后元素的新集合。例如，这里是如何创建所有球队胜率数组的方法：

```javascript
> _(national_league).map(function(team) {
>     return Math.round(100*team.wins/(team.wins + team.losses));
> })
[50, 58, 38, 60, 40, 34, 53, 43, 51, 46, 50, 49, 47, 58, 54, 60]
```

`reduce()` 方法遍历集合并返回一个值。一个参数初始化这个值，另一个参数是一个任意函数，它为集合中的每个元素更新该值。例如，我们可以使用 `reduce()` 来计算有多少球队的胜率超过 .500。

```javascript
> _(national_league).reduce(
      function(count, team) {
          return count + (team.wins > team.losses);
      },
      0  // 归约值的起始点
  )
7
```

正如 ❶ 处的注释所示，我们的计数从 0 开始。该值作为第一个参数传递给 ❷ 处的函数，函数在 ❸ 处返回更新后的值。

**注意：** 如果你关注了 Hadoop 或 Google 搜索等“大数据”实现的发展，你可能知道这些技术背后的基本算法是 MapReduce。尽管上下文不同，但 Underscore.js 中 `map()` 和 `reduce()` 工具背后的概念是相同的。

## 在集合中查找元素

Underscore.js 有几个方法可以帮助我们在集合中查找元素或元素集。例如，我们可以使用 `find()` 来获取一支胜场超过 90 的球队。

```javascript
> _(national_league).find( function(team) { return team.wins > 90; })
{ name: "Atlanta Braves", wins: 94, losses: 68, division: "east" }
```

`find()` 函数返回数组中满足条件的第一个元素。要找到所有满足条件的元素，请使用 `filter()` 函数。

```javascript
> _(national_league).filter( function(team) { return team.wins > 90; })
[ { name: "Atlanta Braves", wins: 94, losses: 68, division: "east" },
  { name: "Cincinnati Reds", wins: 97, losses: 65, division: "central" },
  { name: "San Francisco Giants", wins: 94, losses: 68, division: "west" },
  { name: "Washington Nationals", wins: 98, losses: 64, division: "east" }
]
```

`filter()` 函数的反面是 `reject()`。它返回一个不满足条件的元素数组。

```javascript
> _(national_league).reject( function(team) { return team.wins > 90; })
[
{ name: "Arizona Diamondbacks", wins: 81, losses: 81, division: "west" },
{ name: "Chicago Cubs", wins: 61, losses: 101, division: "central" },
// 控制台输出继续...
{ name: "St. Louis Cardinals", wins: 88, losses: 74, division: "central" }
]
```

如果你的条件可以描述为一个属性值，你可以使用 `filter()` 的一个更简单的版本：`where()` 函数。`where()` 不使用任意函数来检查匹配，而是接受一组必须匹配的属性作为其参数。我们可以用它来提取东部赛区的所有球队。

```javascript
> _(national_league).where({division: "east"})
[
{ name: "Atlanta Braves", wins: 94, losses: 68, division: "east" },
{ name: "Miami Marlins", wins: 69, losses: 93, division: "east" },
{ name: "New York Mets", wins: 74, losses: 88, division: "east" },
{ name: "Philadelphia Phillies", wins: 81, losses: 81, division: "east" },
{ name: "Washington Nationals", wins: 98, losses: 64, division: "east" }
]
```

`findWhere()` 方法将 `find()` 的功能与 `where()` 的简洁性结合起来。它返回集合中第一个属性与特定值匹配的元素。

```javascript
> _(national_league).findWhere({name: "Atlanta Braves"})
{name: "Atlanta Braves", wins: 94, losses: 68, division: "east"}
```

另一个特别方便的 Underscore.js 工具是 `pluck()`。此函数通过从集合中提取指定属性来创建一个数组。例如，我们可以用它来提取一个只包含球队名称的数组。

```javascript
> _(national_league).pluck("name")
[
"Arizona Diamondbacks",
"Atlanta Braves",
/* 数据继续... */,
"Washington Nationals"
]
```

## 测试集合

有时我们不一定需要转换一个集合；我们只是想检查它的某些方面。Underscore.js 提供了几个工具来帮助进行这些测试。

`every()` 函数告诉我们集合中的所有元素是否都通过了任意测试。我们可以用它来检查数据集中的每支球队是否至少赢了 70 场。

```javascript
> _(national_league).every(function(team) { return team.wins >= 70; })
false
```

也许我们想知道是否有*任何*球队至少赢了 70 场。在这种情况下，`any()` 函数会给出答案。

```javascript
> _(national_league).any(function(team) { return team.wins >= 70; })
true
```

Underscore.js 还允许我们使用任意函数来查找集合中的最大和最小元素。如果我们的标准是胜场数，我们使用 `max()` 来找到“最大”的球队。

```javascript
> _(national_league).max(function(team) { return team.wins; })
{ name: "Washington Nationals", wins: 98, losses: 64, division: "east" }
```

毫不奇怪，`min()` 函数的工作方式相同。

```javascript
> _(national_league).min(function(team) { return team.wins; })
{ name: "Houston Astros", wins: 55, losses: 107, division: "central" }
```

## 重新排列集合

要对集合进行排序，我们可以使用 `sortBy()` 方法，并提供一个任意函数来提供可排序的值。以下是如何按照胜场递增的顺序重新排列我们的集合。

```javascript
> _(national_league).sortBy(function(team) { return team.wins; })
[ { name: "Houston Astros", wins: 55, losses: 107, division: "central" },
  { name: "Chicago Cubs", wins: 61, losses: 101, division: "central" },
  // 数据继续...
  { name: "Washington Nationals", wins: 98, losses: 64, division: "east" }
]
```

我们也可以通过根据某个属性对元素进行分组来重组我们的集合。在此情况下有帮助的 Underscore.js 函数是 `groupBy()`。一种可能性是根据球队所属赛区进行重组。



> _(national_league).groupBy("division")
{
  west:
    { name: "Arizona Diamondbacks", wins: 81, losses: 81, division: "west" },
    { name: "Colorado Rockies", wins: 64, losses: 98, division: "west" },
    { name: "Los Angeles Dodgers", wins: 86, losses: 76, division: "west" },
    { name: "San Diego Padres", wins: 76, losses: 86, division: "west" },
    { name: "San Francisco Giants", wins: 94, losses: 68, division: "west" },
  },
  east:
    { name: "Atlanta Braves", wins: 94, losses: 68, division: "east" },
    { name: "Miami Marlins", wins: 69, losses: 93, division: "east" },
    { name: "New York Mets", wins: 74, losses: 88, division: "east" },
    { name: "Philadelphia Phillies", wins: 81, losses: 81,
      division: "east" },
    { name: "Washington Nationals", wins: 98, losses: 64, division: "east" }
  },
  central:
    { name: "Chicago Cubs", wins: 61, losses: 101, division: "central" },
    { name: "Cincinnati Reds", wins: 97, losses: 65, division: "central" },
    { name: "Houston Astros", wins: 55, losses: 107, division: "central" },
    { name: "Milwaukee Brewers", wins: 83, losses: 79, division: "central" },
    { name: "Pittsburgh Pirates", wins: 79, losses: 83,
      division: "central" },
    { name: "St. Louis Cardinals", wins: 88, losses: 74,
      division: "central" },
  }
}

我们还可以使用 `countBy()` 函数来简单地统计每个组中的元素数量。

```
> _(national_league).countBy("division")
{west: 5, east: 5, central: 6}
```

* 注意：虽然我们在 `groupBy()` 和 `countBy()` 中使用了属性值（"division"），但如果分组标准不是一个简单的属性，这两种方法也接受一个任意函数。

作为最后一个技巧，Underscore.js 允许我们使用 `shuffle()` 函数随机重新排列集合。

```
_(national_league).shuffle()
```

## 总结

尽管本章采取的方法与本书的其他部分不同，但其最终焦点仍然是数据可视化。正如我们在前面章节中所见（而且在你自己的项目中肯定会遇到），可视化所用的原始数据在交付时并不总是完美的。有时我们需要通过删除无效值来清洗数据，有时我们需要重新排列或转换数据，使其适用于我们的可视化库。

Underscore.js 库包含了丰富的工具和实用程序来帮助完成这些任务。它让我们能够轻松管理数组、修改对象和转换集合。此外，Underscore.js 支持基于函数式编程的底层哲学，因此我们使用 Underscore.js 编写的代码保持了高度的可读性，并且能够抵御 Bug 和缺陷。

# 9 构建数据驱动的 Web 应用程序：第一部分

到目前为止，我们有机会看到了许多创建单个 JavaScript 可视化的工具和库，但我们仅在传统网页的语境下考虑它们。当然，如今的 Web 远不止是传统的网页。特别是在台式机上，网站实际上就是功能齐全的软件应用程序。（即使在移动设备上，许多“App”其实也只是被包裹在薄壳中的网站。）当一个 Web 应用程序围绕数据构建时，它很有可能从数据可视化中受益。这正是我们在最后一个项目中要考虑的内容：如何将数据可视化集成到一个真正的 Web 应用程序中。

接下来的章节将逐步讲解一个由数据驱动的示例应用程序的开发过程。数据的来源将是耐克的 Nike+ (*http://nikeplus.com/*) 跑步服务。耐克销售许多允许跑步者跟踪活动并将结果保存以进行分析和回顾的产品和应用程序。在本章和下一章中，我们将构建一个 Web 应用程序来从耐克获取这些数据并将其呈现给用户。当然，耐克有自己的查看 Nike+ 数据的 Web 应用，那个应用远比这里的简单示例要强大得多。我们当然不是在尝试与耐克竞争；相反，我们只是利用 Nike+ 服务来构建我们的示例。

> * **注意：** 本示例项目基于撰写时的接口版本。自那时起，接口可能已经发生了变化。

与大多数其他章节不同，本章不会包含多个独立的示例。相反，它将引导你完成单个数据驱动应用程序开发和测试的主要阶段。我们将学习如何构建 Web 应用程序的基本结构和功能，包括以下内容：

- 如何使用框架或库来构建 Web 应用程序的结构
- 如何将应用程序组织为模型（Models）和视图（Views）
- 如何在视图中加入可视化内容

在第 10 章中，我们将通过处理 Nike+ 接口的一些古怪之处并添加一些收尾工作来完善这个单页应用程序，从而关注一些更精细的细节。

> * **注意：** 要在实际产品中使用 Nike+ 数据，您必须在耐克注册您的应用程序并获得必要的凭据和安全密钥。该过程还将为您提供该服务的完整文档访问权限（该文档不公开）。由于我们在本示例中不是在构建一个真实的应用程序，因此不会涵盖这一步骤。不过，我们将基于 Nike+ API 构建应用程序，该 API 在耐克的开发者网站 (*https://developer.nike.com/index.html*) 上公开记录。由于示例不包含凭据和安全密钥，它将无法访问真实的 Nike+ 服务。不过，本书的源代码包含了真实的 Nike+ 数据，可用于模拟 Nike+ 服务进行测试和开发。

## 框架与库

如果我们使用 JavaScript 为传统网页添加数据可视化，不必太担心 JavaScript 的组织和结构。毕竟，代码量通常相对较少，尤其是与同样作为页面一部分的 HTML 标记和 CSS 样式相比。然而，在 Web 应用程序中，代码可能会变得更加广泛和复杂。为了帮助我们的代码保持有序且可管理，我们将利用 JavaScript 应用程序库，也就是所谓的*框架*。

### 第一步：选择应用程序库

决定使用应用程序库可能比决定使用哪一个更容易。在过去几年中，这些库的数量爆炸式增长；现在有 30 多个高质量的库可供选择。查看所有替代方案的一个好地方是 TodoMVC (http://todomvc.com/)，它展示了如何在每个库中实现一个简单的待办事项应用程序。

有一个重要的问题可以帮助你缩小选择范围：*一个应用程序库是纯库（pure library）还是应用程序框架（application framework）*？这两个术语经常互换使用，但它们之间有显著的区别。纯库的功能就像 jQuery 或我们在本书中使用的其他库。它为我们的应用程序提供了一组工具，我们可以根据需要使用尽可能多或尽可能少的工具。而应用程序框架则规定了应用程序具体应该如何工作。我们编写的代码必须遵循框架的约束和约定。从根本上说，区别在于控制权。使用纯库时，我们的代码处于控制地位，库由我们支配。使用框架时，框架代码处于控制地位，我们只需添加使我们的应用程序具有独特性的代码。

纯库的主要优势是灵活性。我们的代码控制着应用程序，我们有充分的自由根据自己的需求来构建应用程序结构。然而，这并不总是好事。框架的约束可以保护我们免于做出糟糕的设计决定。世界上一些顶尖的 JavaScript 开发者负责开发这些流行的框架，他们对什么是优秀的 Web 应用程序进行了大量思考。框架还有另一个好处：因为框架承担了应用程序更多的责任，通常我们需要编写的代码更少。

区分框架和纯库是值得的，但几乎任何 Web 应用程序都可以使用其中任何一种有效地构建。两种方法都能为高质量的应用程序提供必要的组织和结构。在我们的示例中，我们将使用 Backbone.js (http://backbonejs.org/) 库。它是纯（非框架）库中最受欢迎的一个，被 Web 上数十个最大规模的网站所使用。不过，我们将遵循的通用方法（包括 Yeoman 等工具）几乎适用于任何流行的应用程序库。



### 步骤 2：安装开发工具

当你开始构建第一个真正的 Web 应用程序时，如何入手可能会让人感到有些不知所措。在这个阶段，一个非常有用的工具是 Yeoman（http://yeoman.io/），它自称是"现代 Web 应用程序的脚手架工具"。这个描述相当准确。Yeoman 可以为大量不同的 Web 应用框架定义和初始化项目结构，包括 Backbone.js。正如我们将要看到的，它还会设置和配置我们在应用程序开发过程中所需的大多数其他工具。

在使用 Yeoman 之前，我们必须首先安装 Node.js（http://nodejs.org/）。Node.js 本身是一个功能强大的应用开发平台，但这里我们不必关心它的细节。然而，它是 Yeoman 等许多现代 Web 开发工具所必需的应用平台。要安装 Node.js，请按照其网站（http://nodejs.org/）上的说明进行操作。

安装好 Node.js 后，我们可以通过一条命令安装 Yeoman 主应用程序以及创建 Backbone.js 应用程序所需的一切（https://github.com/yeoman/generator-backbone/）。

```
$ npm install -g generator-backbone
```

你可以在终端应用程序（在 Mac OS X 上）或 Windows 命令提示符中执行此命令。

### 步骤 3：定义新项目

我们刚刚安装的开发工具将使创建新的 Web 应用项目变得非常简单。首先，使用以下命令，我们为应用程序创建一个新文件夹（名为 `running`），然后 `cd`（更改目录）进入该文件夹。

```
$ mkdir running
$ cd running
```

在该新文件夹中，执行命令 `yo backbone` 将初始化项目结构。

```
$ yo backbone
```

作为初始化的一部分，Yeoman 会请求权限以将诊断信息（主要是我们的应用程序使用了哪些框架和功能）发送回 Yeoman 开发人员。然后它会让我们选择为应用程序添加更多工具。对于我们的示例，我们将跳过任何建议的选项。

```
Out of the box I include HTML5 Boilerplate, jQuery, Backbone.js and Modernizr.
[?] What more would you like? (Press <space> to select)
[x] Bootstrap for Sass
[ ] Use CoffeeScript
[ ] Use RequireJS
```

然后 Yeoman 会施展它的魔法，创建多个子文件夹，安装额外的工具和应用程序，并设置合理的默认值。当你看着一页又一页的安装信息在窗口中滚动时，你会庆幸 Yeoman 正在为你完成所有这些工作。Yeoman 完成后，你将拥有一个如图 9-1 所示的项目结构。它可能看起来不完全像这里的图，因为自从本文撰写以来，Web 应用程序可能已经发生了变化，但请放心，它将遵循最佳实践和约定。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_314_0.png)

**图 9.1**：Yeoman 为 Web 应用程序创建默认的项目结构。

我们将在接下来的章节中花更多时间了解这些文件和文件夹，但这里先快速概述一下 Yeoman 为我们设置的项目。

- **app/** 一个将包含我们应用程序所有代码的文件夹
- **bower.json** 一个记录我们应用程序使用的所有第三方库的文件
- **Gruntfile.js** 一个控制如何测试和构建我们应用程序的文件
- **node_modules/** 一个包含用于构建和测试我们应用程序的工具的文件夹
- **package.json** 一个标识用于构建和测试我们应用程序的工具的文件
- **test/** 一个将包含我们编写来测试应用程序的代码的文件夹

此时 Yeoman 已经设置好了一个完整的 Web 应用程序（尽管它还不能做任何事情）。你可以在命令提示符中执行命令 `grunt serve`，在浏览器中查看它。

```
$ grunt serve
Running "serve" task

Running "clean:server" (clean) task

Running "createDefaultTemplate" task

Running "jst:compile" (jst) task
>> Destination not written because compiled files were empty.

Running "connect:livereload" (connect) task
Started connect web server on http://localhost:9000

Running "open:server" (open) task

Running "watch:livereload" (watch) task
Waiting...
```

`grunt` 命令运行的是 Yeoman 软件包中的一个工具。当传入 `serve` 选项时，它会清理应用程序文件夹，启动一个 Web 服务器来托管应用程序，启动 Web 浏览器，并导航到骨架应用。你会在浏览器中看到类似图 9-2 的内容。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_315_0.png)

**图 9-2**：*默认的 Yeoman Web 应用程序在浏览器中运行。*

恭喜！我们的 Web 应用程序，尽管非常基础，但现在已经运行起来了。

### 步骤 4：添加我们独特的依赖项

Yeoman 为新应用程序设置了合理的默认值和工具，但我们的应用程序需要一些不属于这些默认值的 JavaScript 库，例如用于地图的 Leaflet 和用于图表的 Flot。用于处理日期和时间的 Moment.js（http://momentjs.com/）库也会派上用场，Underscore.string（http://epeli.github.io/underscore.string/）库也是如此。我们可以用一些简单的命令将这些库添加到我们的项目中。`--save` 选项告诉 bower 工具（它是 Yeoman 软件包的一部分）记住我们的项目依赖这些库。

```
$ bower install leaflet --save
$ bower install flot --save
$ bower install momentjs --save
$ bower install underscore.string --save
```

也许你已经开始体会到 Yeoman 这样的工具如何让开发变得更轻松。这里显示的简单命令省去了我们必须在 Web 上查找库、下载适当的文件、将它们复制到项目中的正确位置等麻烦。

更重要的是，Yeoman（技术上来说，是 bower 工具）会自动处理这些库所依赖的任何其他库。例如，Flot 库需要 jQuery。当 Yeoman 安装 Flot 时，它还会检查并确保 jQuery 已安装到项目中。在我们的情况下，它已经安装了，因为 Backbone.js 依赖它，但如果 jQuery 尚未安装，Yeoman 也会自动找到并安装它。

对于大多数库，bower 可以完全安装所有必要的组件和文件。然而，对于 Leaflet，我们需要执行几个额外的步骤。将目录更改为 `app/bower_components` 内的 `leaflet` 文件夹。从那里，运行两个命令来安装 Leaflet 所需的独特工具：

```
$ npm install
$ npm install jake -g
```

然后执行命令 `jake` 将运行 Leaflet 的所有测试，如果测试通过，就会为我们的应用程序创建一个 Leaflet.js 库。

```
$ jake
Checking for JS errors...
    Check passed.

Checking for specs JS errors...
    Check passed.

Running tests...
................................................................................................................................
................................................................................................................................
................................................................................................................................
PhantomJS 1.9.7 (Mac OS X): Executed 280 of 280 SUCCESS (0.881 secs / 0.496 secs)
  Tests ran successfully.

Concatenating and compressing 75 files...
Uncompressed: 217.22 KB (unchanged)
Compressed: 122.27 KB (unchanged)
Gzipped: 32.71 KB
```

剩下的就是将其他库添加到我们的 HTML 文件中。这很简单。我们应用程序的主页面是 app 文件夹中的 `index.html`。已经有一块代码包含了 jQuery、Underscore.js 和 Backbone.js：

```html
<!-- build:js scripts/vendor.js -->
<script src="bower_components/jquery/dist/jquery.js"></script>
<script src="bower_components/underscore/underscore.js"></script>
<script src="bower_components/backbone/backbone.js"></script>
<!-- endbuild -->
```

我们可以在 Backbone.js 之后添加我们的新库。

```html
<!-- build:js scripts/vendor.js -->
<script src="bower_components/jquery/dist/jquery.js"></script>
<script src="bower_components/underscore/underscore.js"></script>
<script src="bower_components/backbone/backbone.js"></script>
<script src="bower_components/float/jquery.float.js"></script>
<script src="bower_components/leaflet/dist/leaflet-src.js"></script>
<script src="bower_components/momentjs/moment.js"></script>
<script src="bower_components/underscore.string/lib/underscore.string.js"></script>
<!-- endbuild -->
```

正如我们在第 6 章中看到的，Leaflet 还需要它自己的样式表。我们将其添加到 `index.html` 的顶部，就在 `main.css` 之前。

```html
<!-- build:css(.tmp) styles/main.css -->
<link rel="stylesheet" href="bower_components/leaflet/dist/leaflet.css">
<link rel="stylesheet" href="styles/main.css">
<!-- endbuild -->
```

现在我们已经设置好了应用程序的结构并安装了必要的库，是时候开始开发了。

## 模型和视图

Web 应用程序有许多可用的应用库，每个库都有其特点，但大多数库在指导应用程序架构的关键原则上是一致的。也许其中最基础的原则就是将模型

从视图中分离。用于跟踪应用核心数据的代码（模型）应与向用户展示数据的代码（视图）分离。强制执行这种分离使得更新和修改两者都更加容易。如果你想用表格而不是图表来展示数据，无需修改模型即可实现。如果你需要将数据源从本地文件更改为 REST API，同样无需修改视图。我们在整本书中一直以非正式的方式运用这一原则。在所有示例中，我们都将获取和格式化数据的步骤与用于数据可视化的步骤分离开来。使用像 Backbone.js 这样的应用程序库，为我们提供了更明确地管理模型和视图的工具。

### 步骤 1：定义应用的模型

我们正在开发的应用旨在与 Nike+ 配合使用，Nike+ 提供跑步详情——训练跑、间歇训练、越野跑、比赛等等。我们想要的数据集仅包含跑步记录，因此应用的核心模型自然就是一次跑步（run）。

Yeoman 工具使得为应用定义模型变得非常简单。一个简单的命令就能定义一个新模型，并为该模型创建 JavaScript 文件和脚手架代码。

```
$ yo backbone:model run
  create app/scripts/models/run.js
  invoke backbone-mocha:model
  create test/models/run.spec.js
```

该命令会创建两个新文件：`app/scripts/models/` 文件夹中的 `run.js` 和 `test/` 文件夹中的 `run.spec.js`。让我们看看 Yeoman 为我们模型创建的文件，它非常简短。

```javascript
/* Global Running, Backbone */
Running.Models = Running.Models || {};

(function () {
  "use strict";
  Running.Models.Run = Backbone.Model.extend({
    url: "",
    initialize: function() {
    },
    defaults: {
    },
    validate: function(attrs, options) {
    },
    parse: function(response, options) {
      return response;
    }
  });
})();
```

❶ 处是一个注释，列出了模型所需的全局变量。在本例中只有两个：`Running`（即我们的应用）和 `Backbone`。接下来，在 ❷ 处，该文件为 `Running` 对象创建一个 `.Models` 属性（如果该属性尚不存在的话）。

当浏览器遇到这一行时，它会检查 `Running.Models` 是否存在。如果存在，则 `Running.Models` 不会是 `false`，浏览器无需考虑逻辑或运算符 `||` 的第二个子句。该语句只是将 `Running.Models` 赋值给自身，因此没有实际效果。然而，如果 `Running.Models` 不存在，则它求值为 `false`，浏览器将继续执行第二个子句，将一个空对象（`{}`）赋值给 `Running.Models`。最终，这条语句确保了 `Running.Models` 对象存在。

文件中的其余代码包含在一个*立即调用函数表达式*中。如果你以前没见过这种模式，可能会觉得有些奇怪。

```javascript
(function () {
    /* Code goes here */
})();
```

不过，如果我们将这个代码块改写为单行形式，可能更容易理解。

```javascript
(function () { /* Code goes here */ })();
```

该语句使用函数表达式定义了一个 JavaScript 函数 `function () { /* ... */ }`，然后通过结尾的 `()` 调用（技术上称为"调用"）这个新创建的函数。因此，我们实际上所做的就是将代码放在一个函数内并调用该函数。你会在专业 JavaScript 代码中经常看到这种模式，因为它可以防止一个代码块与应用中的其他代码块发生冲突。

在 JavaScript 中定义变量时，它是一个全局变量，在代码中随处可用。因此，如果两个不同的代码段试图定义相同的全局变量，这些定义会产生冲突。这种交互可能导致非常难以发现的 bug，因为一个代码段中的代码会不经意间干扰完全不同的另一个代码段。为了防止这个问题，我们可以避免使用全局变量，而在 JavaScript 中最简单的方法就是在函数内部定义变量。这就是立即调用函数表达式的用途。它确保我们代码中定义的任何变量都是函数的局部变量而非全局变量，并防止我们的代码块之间相互干扰。

### 步骤 2：实现模型

我们的应用实际上只需要这一个模型，而且它已经完成了！没错：Yeoman 为我们搭建的脚手架就是一个完整且可运行的跑步模型。事实上，如果不是 Nike REST API 的一些特殊处理，我们根本不需要修改模型代码。我们将在第 10 章中解决这些特殊情况。

不过，在进入下一步之前，让我们看看我们能用新创建的模型做些什么。为此，我们将在模型代码中进行一些临时性的添加。以下代码不会在最终应用中使用，只是为了展示我们的模型已经能做什么。

首先，让我们添加获取跑步详情的 URL（Nike+ 使用更通用的术语 *activity*）。从 Nike+ 文档中，我们找到该 URL 为 `https://api.nike.com/v1/me/sport/activities/<activityId>`。

```javascript
Running.Models.Run = Backbone.Model.extend({
    url: "https://api.nike.com/v1/me/sport/activities/",
    initialize: function() {
    },
    defaults: {
    },
    validate: function(attrs, options) {
    },
    parse: function(response, options) {
        return response;
    }
});
```

URL 的最后一部分取决于具体的活动，因此这里我们只将 URL 的通用部分添加到模型中（❶）。

现在，假设我们想从 Nike+ 服务获取某次特定跑步的详情。该跑步的唯一标识符为 **2126456911**。如果 Nike+ API 遵循典型惯例，我们可以创建一个代表该跑步的变量，并通过以下两条假想的语句获取其所有数据。（我们将在第 318 页"与 Nike+ 服务连接"的步骤 7 中讨论实际 Nike+ 接口的特殊情况。）

```javascript
var run = new Running.Models.Run({id: 2126456911});
run.fetch();
```

由于许多 API *确实*遵循典型惯例，值得花一些时间来理解这段代码的工作原理。第一条语句创建了 Run 模型的一个新实例并指定其标识符。第二条语句告诉 Backbone 从服务器检索模型的数据。Backbone 将负责与 Nike+ 的所有通信，包括错误处理、超时处理、解析响应等。一旦 fetch 完成，该跑步的详细信息将可从模型中获取。如果我们提供一个回调函数，就可以输出部分详情。以下是示例：

```javascript
var run = new Running.Models.Run({id: 2126456911});
run.fetch({success: function() {
    console.log("Run started at ", run.get("startTime"));
    console.log("    Duration: ", run.get("metricSummary").duration);
    console.log("    Distance: ", run.get("metricSummary").distance);
    console.log("    Calories: ", run.get("metricSummary").calories);
}});
```

浏览器控制台中的输出如下：

```
Run started at 2013-04-09T10:54:33Z
  Duration: 0:22:39.000
  Distance: 3.7524
  Calories: 240
```

仅用几行简单代码就能实现这样的效果，相当不错！不过，本步骤中的代码实际上只是一段插曲。我们的应用不会以这种方式使用单个模型。相反，我们将使用一个更强大的 Backbone.js 特性：集合。

### 步骤 3：定义应用的集合

我们创建的模型旨在捕获单次跑步的数据。然而，我们的用户并非只对一次跑步感兴趣。他们想看到自己所有的跑步记录——几十次、几百次，甚至可能数千次。我们可以用集合（即一组模型）来处理所有这些跑步记录。集合是 Backbone.js 的核心概念之一，它将对我们的应用大有帮助。让我们为用户的所有跑步定义一个集合。

Yeoman 使定义和搭建集合脚手架变得非常简单。我们只需在命令行执行一条命令 `yo backbone:collection runs`。（是的，我们非常有创意地将跑步集合命名为 runs。）

```
$ yo backbone:collection runs
  create app/scripts/collections/runs.js
  invoke backbone-mocha:collection
  create test/collections/runs.spec.js
```

Yeoman 对集合的处理与对模型的处理相同：它创建一个实现文件（`app/scripts/collections/` 文件夹中的 `runs.js`）和一个测试文件。现在，让我们来看看 `runs.js`。

```javascript
/* Global Running, Backbone */ 

Running.Collections = Running.Collections || {};

(function () {
  "use strict";
  Running.Collections.Runs = Backbone.Collection.extend({
    model: Running.Models.Runs
  });
})();
```

这个文件比我们的模型还要简单；默认集合只有一个属性，用于指示集合包含哪种类型的模型。遗憾的是，Yeoman 不够智能，无法正确处理复数形式，因此它假设模型的名称与集合的名称相同。对于我们的应用来说并非如此，因为我们的模型是 Run（单数），而集合是 Runs（复数）。在我们移除

也就是说，我们还可以添加一个属性来指定该集合的 REST API。这是一个来自 Nike+ 服务的 URL。

```
Running.Collections.Runs = Backbone.Collection.extend({
    url: "https://api.nike.com/v1/me/sport/activities/",
    model: Running.Models.Run
});
```

通过这两个小改动，我们就准备好利用这个新集合了（除了处理 Nike+ API 的一些古怪之处；我们暂时忽略这些复杂情况，稍后再处理）。我们现在需要做的就是创建 Runs 集合的一个新实例，然后获取它的数据。

```
var runs = new Running.Collections.Runs();
runs.fetch();
```

这就是构建一个包含用户跑步记录集合的所有步骤。Backbone.js 为每条记录创建一个模型，并从服务器检索该模型的数据。更棒的是，这些跑步模型被存储在一个真正的 Underscore.js 集合中，这让我们能够使用许多强大的方法来操作和搜索该集合。例如，假设我们想计算用户所有跑步记录的总距离。这正是 Underscore.js `reduce()` 函数的用武之地。

```
var totalDistance = runs.reduce( function(sum, run) {
    return sum + run.get("metricSummary").distance;
}, 0);
```

这段代码可以告诉我们，例如，该用户使用 Nike+ 共记录了 3,358 公里的距离。

> **注意：你可能已经注意到，我们在 Backbone.js 应用程序中利用了 Underscore.js 的许多实用工具。这并非巧合。Jeremy Ashkenas 是这两个项目的首席开发人员。**

## 第 4 步：定义应用程序的主视图

现在我们已经有了用户的所有跑步数据，是时候展示这些数据了。我们将使用 Backbone.js 视图（views）来完成。为了保持示例简单，我们只考虑两种显示跑步数据的方式。首先，我们将显示一个列出每次跑步摘要信息的表格。然后，如果用户点击表格行，我们将显示该次特定跑步的详细信息，包括任何可视化图表。我们应用程序的主视图将是摘要表，所以让我们先关注这个。

Backbone.js 视图负责向用户呈现数据，而这些数据可能维护在集合或模型中。对于我们应用的首页，我们希望显示用户所有跑步记录的摘要信息。因此，该视图是整个集合的视图。我们将这个视图命名为 Summary。

这个 Summary 视图的表格主体将是一系列表格行，每行呈现单次跑步的摘要数据。这意味着我们可以简单地创建一个代表单个 Run 模型的视图并将其呈现为表格行，然后将我们的主 Summary 视图设计为（大部分）由许多 SummaryRow 视图组成。我们可以再次依赖 Yeoman 来为这两类视图搭建脚手架。

```
$ yo backbone:view summary
  create app/scripts/templates/summary.ejs
  create app/scripts/views/summary.js
  invoke  backbone-mocha:view
  create test/views/summary.spec.js
$ yo backbone:view summaryRow
  create app/scripts/templates/summaryRow.ejs
  create app/scripts/views/summaryRow.js
  invoke  backbone-mocha:view
  create test/views/summaryRow.spec.js
```

Yeoman 为每个视图搭建的脚手架几乎是一样的，只有名称不同。以下是 Summary 视图的样子。

```
/*Global Running, Backbone, JST*/

Running.Views = Running.Views || {};

((function () {
  "use strict";
  Running.Views.Summary = Backbone.View.extend({
    template: JST["app/scripts/templates/summary.ejs"],
    tagName: "div",
    id: "",
    className: "",
    events: {},
    initialize: function () {
      this.listenTo(this.model, "change", this.render);
    },
    render: function () {
      this.$el.html(this.template(this.model.toJSON()));
    }
  });
})();
```

文件的整体结构与我们的模型和集合相同，但在视图本身中发生的事情稍微多一些。让我们逐一查看视图的属性。第一个属性是 `template`。这是我们定义视图确切 HTML 标记的地方，我们将在下一步详细讨论。

`tagName` 属性定义了我们的视图将用作其父元素的 HTML 标签。Yeoman 默认将其设置为通用的 `<div>`，但我们知道在我们的案例中，它应该是一个 `<table>`。我们稍后会对其进行修改。

id 和 className 属性指定要添加到主容器（在我们的案例中是 `<table>`）的 HTML id 属性或 class 值。例如，我们可以基于这些值定义一些 CSS 样式。在我们的示例中，不考虑样式，所以我们可以将这两个属性留空或完全删除。

接下来是 events 属性。该属性标识与该视图相关的用户事件（如鼠标点击）。在 Summary 视图的情况下，没有事件，因此我们可以让该对象为空或直接删除。

最后两个属性 `initialize()` 和 `render()` 都是方法。在考虑这些方法之前，让我们看看在进行刚才提到的微调后的 Summary 视图。现在我们省略了不会使用的属性，只剩下 template 和 tagName 属性，以及 initialize() 和 render() 方法：

```
Running.Views.Summary = Backbone.View.extend({
    template: JST["app/scripts/templates/summary.ejs"],
    tagName: "table",
    initialize: function () {
        this.listenTo(this.model, "change", this.render);
    },
    render: function () {
        this.$el.html(this.template(this.model.toJSON()));
    }
});
```

现在让我们看看最后两个方法，从 initialize() 开始。该方法只有一条语句（除了我们刚刚添加的 return 语句）。通过调用 listenTo()，它告诉 Backbone.js 该视图想要监听事件。第一个参数 `this.collection` 指定了事件目标，因此该语句表示视图想要监听影响集合的事件。第二个参数指定了事件类型。在这种情况下，视图希望在集合发生变化时获得通知。最后一个参数是事件发生时 Backbone.js 应该调用的函数。每当 Runs 集合发生变化时，我们希望 Backbone.js 调用视图的 render() 方法。这是合理的，因为每当 Runs 集合改变时，我们在页面上显示的内容就过时了。为了使其保持最新，我们的视图应该刷新其内容。

视图的大部分实际工作发生在 `render()` 方法中。毕竟，这段代码才是真正为网页创建 HTML 标记的代码。Yeoman 为我们提供了一个模板作为起点，但在集合视图的情况下，这还不够。模板处理的是整个集合的 HTML，但它不处理集合中的模型。对于单个跑步记录，我们可以使用 Underscore.js 的 `each()` 函数来遍历集合并渲染每一次跑步。

正如从以下代码中可以看到的，我们还在每个方法中添加了 `return this;` 语句。稍后我们将利用这个添加项，在单个简明的语句中将多个方法的调用链地连接在一起。

```
Running.Views.Summary = Backbone.View.extend({
    template: JST["app/scripts/templates/summary.ejs"],
    tagName: "table",
    initialize: function () {
        this.listenTo(this.collection, "change", this.render);
        return this;
    },
    render: function () {
        this.$el.html(this.template());
        this.collection.each(this.renderRun, this);
        return this;
    }
});
```

现在我们需要编写处理每次独立跑步的 `renderRun()` 方法。我们希望该函数完成以下操作：

1. 为该次跑步创建一个新的 SummaryRow 视图。
2. 渲染该 SummaryRow 视图。
3. 将生成的 HTML 追加到 Summary 视图的 `<tbody>` 中。

实现这些步骤的代码很简单，但逐步分析会更有帮助。

1. 创建一个新的 SummaryRow 视图：`new SummaryRow({model: run})`
2. 渲染该 SummaryRow 视图：`.render()`
3. 追加结果：`this.$("tbody").append();`

将这些步骤组合在一起，我们就得到了 `renderRun()` 方法。

```
renderRun: function (run) {
    this.$("tbody").append(new Running.Views.SummaryRow({
        model: run
    }).render().el);
}
```

我们对 Summary 视图所做的绝大多数更改同样适用于 SummaryRow 视图，尽管我们不需要在 `render()` 方法中添加任何内容。这是 SummaryRow 的第一个实现。请注意，我们将 `tagName` 属性设置为 "tr"，因为我们希望每个跑步模型都呈现为一个表格行。

```
Running.Views.SummaryRow = Backbone.View.extend({
    template: JST["app/scripts/templates/summaryRow.ejs"],
    tagName: "tr",
    events: {},
    initialize: function () {
        this.listenTo(this.model, "change", this.render);
        return this;
    },
```



现在我们已经拥有了显示应用程序主摘要视图所需的所有 JavaScript 代码。

### 步骤 5：定义主视图模板

到目前为止，我们已经开发了用于操作 Summary 和 SummaryRow 视图的 JavaScript 代码。不过，这些代码并不会生成实际的 HTML 标记。对于这项任务，我们依赖于*模板（templates）*。模板是带有单个值占位符的骨架 HTML 标记。将 HTML 标记限制在模板中有助于保持我们的 JavaScript 代码简洁、结构良好且易于维护。

就像有许多流行的 JavaScript 应用库一样，也有许多模板语言。然而，我们的应用程序不需要任何花哨的模板功能，因此我们将坚持使用 Yeoman 为我们设置的默认模板流程。该流程依赖于 JST 工具 (https://github.com/gruntjs/grunt-contrib-jst/) 来处理模板，而该工具使用 Underscore.js 模板语言 (http://underscorejs.org/#template/)。通过一个示例很容易看出它是如何工作的，让我们深入探讨一下。

我们要处理的第一个模板是 SummaryRow 的模板。在我们的视图中，我们已经确定 SummaryRow 是一个 `<tr>` 元素，因此模板只需要提供位于该 `<tr>` 内部的内容。我们将从关联的 Run 模型中获取这些内容，而该模型又来自 Nike+ 服务。以下是 Nike+ Nike 可能会返回的一个活动示例。

```
{
  "activityId": "2126456911",
  "activityType": "RUN",
  "startTime": "2013-04-09T10:54:33Z",
  "activityTimeZone": "GMT-04:00",
  "status": "COMPLETE",
  "deviceType": "IPOD",
  "metricSummary": {
    "calories": 240,
    "fuel": 790,
    "distance": 3.7524,
    "steps": 0,
    "duration": "0:22:39.000"
  },
  "tags": [/* Data continues... */],
  "metrics": [/* Data continues... */],
  "gps": {/* Data continues... */}
}
```

对于初步实现，让我们显示跑步的时间以及持续时间、距离和卡路里。因此，我们的表格行将有四个单元格，每个单元格包含其中一个值。我们可以在 `app/scripts/templates` 文件夹中找到模板 `SummaryRow.ejs`。默认情况下，Yeoman 将其设置为一个简单的段落。

```
<p>Your content here.</p>
```

让我们将其替换为四个表格单元格。

```
<td></td>
<td></td>
<td></td>
<td></td>
```

作为单元格内容的占位符，我们可以使用包含在特殊 `<%=` 和 `%>` 分隔符中的模型属性。完整的 SummaryRow 模板如下。

```
<td><%= startTime %></td>
<td><%= metricSummary.duration %></td>
<td><%= metricSummary.distance %></td>
<td><%= metricSummary.calories %></td>
```

我们需要提供的另一个模板是 Summary 模板。由于我们已经将视图的主标签设置为 `<table>`，因此该模板应指定 `<table>` 内部的内容：一个表头行加上一个空的 `<tbody>` 元素（其单个行将来自 Run 模型）。

```
<thead>
  <tr>
    <th>Time</th>
    <th>Duration</th>
    <th>Distance</th>
    <th>Calories</th>
  </tr>
</thead>
<tbody></tbody>
```

现在我们终于准备好构建跑步记录的主视图了。步骤非常简单：

1. 创建一个新的 Runs 集合。
2. 从服务器获取该集合的数据。
3. 为该集合创建一个新的 Summary 视图。
4. 渲染该视图。

以下是这四个步骤的 JavaScript 代码：

```
var runs = new Running.Collection.Runs();
runs.fetch();
var summaryView = new Running.Views.Summary({collection: runs});
summaryView.render();
```

我们可以将构建的 `<table>` 视为视图的 `el`（*element* 的缩写）属性。它看起来像下面这样：

```
<table>
  <thead>
    <tr>
      <th>Time</th>
      <th>Duration</th>
      <th>Distance</th>
      <th>Calories</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2013-04-09T10:54:33Z</td>
      <td>0:22:39.000</td>
      <td>3.7524</td>
      <td>240</td>
    </tr>
    <tr>
      <td>2013-04-07T12:34:40Z</td>
      <td>0:44:59.000</td>
      <td>8.1724</td>
      <td>569</td>
    </tr>
    <tr>
      <td>2013-04-06T13:28:36Z</td>
      <td>1:28:59.000</td>
      <td>16.068001</td>
      <td>1200</td>
    </tr>
  </tbody>
</table>
```

当我们把这段标记插入页面时，用户就可以看到一个列出其跑步记录的简单摘要表，如图 9-3 所示。

| Time | Duration | Distance | Calories |
|---|---|---|---|
| 2013-04-09T10:54:33Z | 0:22:39.000 | 3.7524 | 240 |
| 2013-04-07T12:34:40Z | 0:44:59.000 | 8.1724 | 569 |
| 2013-04-06T13:28:36Z | 1:28:59.000 | 16.068001 | 1,200 |
| 2013-04-04T11:57:16Z | 0:58:44.000 | 9.623 | 736 |
| 2013-04-02T11:42:47Z | 0:22:37.000 | 3.6368 | 293 |
| 2013-03-31T12:44:00Z | 0:34:04.000 | 6.3987 | 445 |
| 2013-03-30T13:15:35Z | 1:29:31.000 | 16.0548 | 1,203 |
| 2013-03-28T11:42:17Z | 1:04:09.000 | 11.1741 | 852 |
| 2013-03-26T12:21:52Z | 0:39:33.000 | 7.3032 | 514 |
| 2013-03-24T20:15:31Z | 0:33:49.000 | 6.2886 | 455 |

*图 9-3：一个包含跑步信息摘要的简单表格*

### 步骤 6：优化主视图

现在我们开始取得进展了，不过表格内容还需要一些调整。毕竟，16.068001 公里的跑步记录中最后一位数字真的重要吗？由于 Nike+ 决定了 Run 模型的属性，看起来我们无法控制传递给模板的值。幸运的是，事实并非如此。如果我们查看 SummaryView 的 `render()` 方法，可以看到模板是如何获取值的。

```
render: function () {
    this.$el.html(this.template(this.model.toJSON()));
    return this;
}
```

模板值来自于我们直接从模型创建的 JavaScript 对象。Backbone.js 提供了 `toJSON()` 方法，该方法返回一个与模型属性相对应的 JavaScript 对象。实际上，我们可以向模板传递任何 JavaScript 对象，甚至是我们在 `render()` 方法内部创建的对象。让我们重写该方法，以提供一个更用户友好的 Summary 视图。我们将逐一处理模型的属性。

首先是跑步日期。"2013-04-09T10:54:33Z" 这样的日期对于普通用户来说可读性不高，而且可能甚至不在他们的时区内。处理日期和时间实际上相当棘手，但优秀的 Moment.js 库 (http://momentjs.com/) 可以处理所有复杂情况。既然我们在前面的章节中已将该库添加到应用程序中，现在就可以利用它了。

```
render: function () {
    var run = {};
    run.date = moment(this.model.get("startTime")).calendar();
```

> *注意：为了简洁，我们在上述代码中稍微“偷了懒”，因为它将 UTC 时间戳转换为浏览器的本地时区。更正确的方法应该是将其转换为跑步发生时的时区，Nike+ 在数据中提供了该信息。*

接下来是跑步的持续时间。我们大概不需要显示 Nike+ 包含的秒数小数部分，所以让我们直接从属性中将其删除。（更精确的做法是向上或向下四舍五入，但假设我们的用户不是正在训练的奥运选手，一两秒的差别无关紧要。此外，Nike+ 似乎总是将这些亚秒持续时间记录为 ".000"。）

```
run.duration = this.model.get("metricSummary").duration.split(".")[0];
```

距离属性也可以进行一些调整。除了将其四舍五入到合理的的小数位数外，我们还可以为美国用户将公里转换为英里。一条语句即可同时完成这两项工作。

```
run.distance = Math.round(62. *
    this.model.get("metricSummary").distance)/100 +
    " Miles";
```

卡路里属性目前没有问题，所以我们直接将其复制到临时对象中。

```
run.calories = this.model.get("metricSummary").calories;
```

最后，如果你是一名狂热的跑步者，你可能会注意到 Nike+ 属性中缺失了一个重要数值：跑步的平均配速（每英里分钟数）。我们拥有计算它的数据，所以让我们把它也加上。

```
var secs = _(run.duration.split(":")).reduce(function(sum, num) {
    return sum*60+parseInt(num,10); }, 0);
var pace = moment.duration(1000*secs/parseFloat(run.distance));
run.pace = pace.minutes() + ":" + _(pace.seconds()).pad(2, "0");
```

现在我们有一个新对象可以传递给模板了。

```
this.$el.html(this.template(run));
```

我们还需要修改这两个模板以匹配新的标记。以下是更新后的 SummaryRows 模板。

```
<td>%= date %</td>
<td>%= duration %</td>
<td>%= distance %</td>
<td>%= calories %</td>
<td>%= pace %</td>
```

以下是包含额外“配速”列的摘要模板。

```
<thead>
  <tr>
    <th>日期</th>
    <th>时长</th>
    <th>距离</th>
    <th>卡路里</th>
    <th>配速</th>
  </tr>
</thead>
<tbody></tbody>
```

现在，我们为用户创建了一个大大改进的摘要表，如图9-4所示。

| 日期 | 时长 | 距离 | 卡路里 | 配速 |
| --- | --- | --- | --- | --- |
| 04/09/2013 | 0:22:39 | 2.33 英里 | 240 | 9:43 |
| 04/07/2013 | 0:44:59 | 5.08 英里 | 569 | 8:51 |
| 04/06/2013 | 1:28:59 | 9.98 英里 | 1,200 | 8:54 |
| 04/04/2013 | 0:58:44 | 5.98 英里 | 736 | 9:49 |
| 04/02/2013 | 0:22:37 | 2.26 英里 | 293 | 10:00 |
| 03/31/2013 | 0:34:04 | 3.98 英里 | 445 | 8:33 |
| 03/30/2013 | 1:29:31 | 9.98 英里 | 1203 | 8:58 |
| 03/28/2013 | 1:04:09 | 6.94 英里 | 852 | 9:14 |
| 03/26/2013 | 0:39:33 | 4.54 英里 | 514 | 8:42 |
| 03/24/2013 | 0:33:49 | 3.91 英里 | 455 | 8:38 |

**图 9-4:** *一个改进后的摘要表，数据更清晰*

## 可视化视图

既然我们已经了解了如何使用Backbone.js视图将数据与其表现形式分离，我们接下来可以思考如何将同样的方法应用于数据可视化。当表现形式是简单的HTML标记时（如上一节的表格），使用模板来呈现模型很容易。但模板不足以处理数据可视化，因此我们需要针对可视化调整我们的方法。

来自Nike+服务的数据为可视化提供了大量机会。例如，每次跑步可能包含用户的心率、瞬时配速和累计距离的记录，每10秒记录一次。跑步数据还可能包含每秒捕获的用户GPS坐标。这类数据非常适合制作图表和地图，在本节中，我们将为应用程序添加这两者。

### 第1步：定义额外的视图

如同我们在上一节所做的，我们将依赖Yeoman来为额外的视图创建脚手架。其中一个视图，我们称之为*Details*，将作为单次跑步详情的主视图。在这个视图内部，我们将创建三个额外的视图，每个视图展示跑步的不同方面。我们可以将这些视图想象成一个层次结构。

- **Details** 单次跑步的详细视图
- **Properties** 与跑步相关的全部属性
- **Chart** 展示跑步表现的图表
- **Map** 跑步路线的地图

要开始开发这些视图，我们回到命令行并执行四个Yeoman命令。

```
$ yo backbone:view details
$ yo backbone:view properties
$ yo backbone:view charts
$ yo backbone:view map
```

### 第2步：实现Details视图

Details视图实际上只是其三个子视图的容器，因此其实现非常简单。我们为每个子视图创建一个新的视图，渲染该视图，并将生成的标记添加到Details中。以下是此视图的完整代码：

```javascript
Running.Views.Details = Backbone.View.extend({
    render: function () {
        this.$el.empty();
        this.$el.append(
            new Running.Views.Properties({model: this.model}).render().el
        );
        this.$el.append(
            new Running.Views.Charts({model: this.model}).render().el
        );
        this.$el.append(
            new Running.Views.Map({model: this.model}).render().el
        );
        return this;
    }
});
```

与之前创建的视图不同，此视图没有`initialize()`方法。这是因为Details视图不必监听模型的变化，因此在初始化期间无需执行任何操作。换句话说，Details视图本身实际上并不依赖于Run模型的任何属性。（而子视图则很大程度上依赖于这些属性。）

`render()`方法首先清空其元素中的任何现有内容。这一行使得多次调用`render()`方法是安全的。接下来的三条语句创建每个子视图。请注意，所有子视图都具有相同的模型，这也是Details视图的模型。这种能力正是模型/视图架构的强大之处：一个数据对象——在我们的例子中是一次跑步——可以以许多不同的方式呈现。虽然`render()`方法创建每个子视图，但它也调用它们的`render()`方法，并将生成的内容（它们的el属性）追加到自己的el中。

### 第3步：实现Properties视图

对于Properties视图，我们希望显示Nike+与跑步关联的所有属性。这些属性由Nike+服务返回的数据决定；这是一个示例：

```json
{
	"activityId": "2126456911",
	"activityType": "RUN",
	"startTime": "2013-04-09T10:54:33Z",
	"activityTimeZone": "GMT-04:00",
	"status": "COMPLETE",
	"deviceType": "IPOD",
	"metricSummary": {
		"calories": 240,
		"fuel": 790,
		"distance": 3.7524,
		"steps": 0,
		"duration": "0:22:39.000"
	},
	"tags": [
		{ "tagType": "WEATHER", "tagValue": "SUNNY" },
		{ "tagType": "NOTE" },
		{ "tagType": "TERRAIN", "tagValue": "TRAIL" },
		{ "tagType": "SHOES", "tagValue": "Neo Trail" },
		{ "tagType": "EMOTION", "tagValue": "GREAT" }
	],
	"metrics": [
		{ "intervalMetric": 10, "intervalUnit": "SEC",
		  "metricType": "SPEED", "values": [/* 数据继续... */] },
		{ "intervalMetric": 10, "intervalUnit": "SEC",
		  "metricType": "HEARTRATE", "values": [/* 数据继续... */] },
		{ "intervalMetric": 10, "intervalUnit": "SEC",
		  "metricType": "DISTANCE", "values": [/* 数据继续... */] }
	],
	"gps": {
		"elevationLoss": 114.400024,
		"elevationGain": 109.00003,
		"elevationMax": 296.2,
		"elevationMin": 257,
		"intervalMetric": 10,
		"intervalUnit": "SEC",
		"waypoints": [/* 数据继续... */]
	}
}
```

这些数据当然可以通过一些清理来使其更易于用户使用。为此，我们将利用之前添加到项目中的Underscore.string库。我们可以通过将其“混入”主要的Underscore.js库来确保该库可用。我们将在Properties视图的JavaScript文件开头执行此操作。

```javascript
/*Global Running, Backbone, JST, _ */

_.mixin(_.str.exports());

Running.Views = Running.Views || {};

// 代码继续...
```

请注意，我们还将Underscore.js的全局变量 (_) 添加到了文件开头的注释中。在HTML中呈现此信息最直接的方法是使用描述列表（`<dl>`）。每个属性可以作为列表中的一个单独项，其中描述术语（`<dt>`）保存属性名，描述数据（`<dd>`）保存其值。为了实现这一点，我们将视图的`tagName`属性设置为"dl"，并创建一个通用的列表项模板。这是我们Properties视图代码的开头：

```javascript
Running.Views.Properties = Backbone.View.extend({
    template: JST["app/scripts/templates/properties.ejs"],
    tagName: "dl",
    initialize: function () {
        this.listenTo(this.model, "change", this.render);
        return this;
    },
    render: function () {
        // 更多代码放在这里
        return this;
    }
});
```

这是视图将使用的简单模板。

```html
<dt><%= key %></dt>
<dd><%= value %></dd>
```

快速浏览Nike+数据表明它包含嵌套对象。主对象的`metricSummary`属性本身就是一个对象。我们需要一个函数，它将遍历输入对象中的所有属性，并在此过程中构建HTML标记。递归函数在这里特别有效，因为它可以在遇到另一个嵌套对象时调用自身。接下来，我们向视图添加一个`obj2Html()`方法。从本质上讲，这个方法将使用Underscore.js的`reduce()`函数，该函数非常适合手头的任务。

```javascript
obj2Html: function(obj) {
    return (
        _(obj).reduce(function(html, value, key) {

            // 为当前的
            // 键/值对创建标记并将其添加到html变量中

            return html;

        }, "", this)
    );
}
```

在处理每个属性时，我们可以做的第一件事是改进键名。例如，我们希望将`startTime`替换为`Start Time`。这就是Underscore.string的用武之地。它的`humanize()`函数将驼峰命名转换为单独的单词，而它的`titleize()`函数确保每个单词以大写字母开头。我们将使用链式调用在一条语句中执行这两个操作。

```javascript
key = _.chain(key).humanize().titleize().value();
```

现在我们可以考虑值了。如果它是一个数组，我们将用一个显示数组长度的字符串来替换它。

```javascript
if (_(value).isArray()) {
    value = "[" + value.length + " items]";
}
```

接下来，我们检查值是否为对象。如果是，那么我们将递归调用`obj2Html()`方法。

```javascript
if (_(value).isObject()) {
    html += this.obj2Html(value);
}
```

对于其他类型，我们将值转换为字符串，使用Underscore.string进行一些格式化，并使用我们的模板。



我们还可以对展示效果做一些其他小的改进，这些可以在本书的源代码中找到。视图的最后一部分是实现 `render()` 方法。在该方法中，我们使用 `toJSON()` 获取与 Run 模型对应的对象，然后用该对象启动 `obj2Html()` 的递归。

```javascript
render: function () {
    this.$el.html(this.obj2Html(this.model.toJSON()));
    return this;
}
```

结果是跑步属性的完整展示，如图 9-5 所示。

| 属性 | 值 |
| :--- | :--- |
| Activity | 2126456911 |
| Activity Type | Run |
| Start Time | 2013-04-09T10:54:33z |
| Activity Time Z... | GMT-04:00 |
| Status | Complete |
| Device Type | iPod |
| Calories | 240 |
| Fuel | 790 |
| Distance | 3.7524 |
| Steps | 0 |
| Duration | 0:22:39.000 |
| Weather | Sunny |
| Terrain | Trail |
| Shoes | Neo Trail |
| Emotion | Great |
| Speed Data | [136 items] |
| Heartrate Data | [136 items] |
| Distance Data | [136 items] |
| Elevation Loss | 114.400024 |
| Elevation Max | 296.2 |
| Elevation Min | 257 |
| Waypoints | [266 items] |

**图 9-5**：*完成的 Properties 视图展示了与跑步相关的所有数据。*

### 第 4 步：实现地图视图

为了向用户展示他们跑步的地图，我们使用第 6 章介绍的 Leaflet 库。使用该库需要对常规的 Backbone.js 视图实现做一些小的修改，但正如我们将要看到的那样，这些修改对其他视图也很有用。Leaflet 在页面中的一个容器元素（通常是一个 `<div>`）中构建地图，该容器元素必须具有 `id` 属性，以便 Leaflet 能够找到它。如果我们在视图中包含 id 属性，Backbone.js 会负责添加该 id。这很简单。

```javascript
Running.Views.Map = Backbone.View.extend({
    id: "map",
```

如果页面标记中有 `<div id="map"></div>`，我们可以用以下语句创建 Leaflet 地图：

```javascript
var map = L.map(this.id);
```

我们可能会想在视图的 `render()` 方法中直接这样做，但这种方法存在一个问题。在网页中添加（和移除）元素需要浏览器进行大量计算。当 JavaScript 代码频繁执行这些操作时，页面性能可能会显著下降。为了减少这个问题，Backbone.js 试图最大限度地减少添加（或移除）元素的次数，其中一种方法就是一次性添加多个元素，而不是独立添加每个元素。它在实现视图的 `render()` 方法时采用了这种方式。在添加任何元素到页面之前，它会让视图完成整个标记的构建；只有在这之后，它才会将该标记添加到页面中。

这里的问题是，当第一次调用 `render()` 时，页面中还没有（尚没有）`<div id="map"></div>`。如果我们调用 Leaflet，它将无法找到地图的容器，并会生成错误。我们需要做的是推迟 `render()` 中绘制地图的部分，直到 Backbone.js 将地图容器添加到页面之后。

幸运的是，Underscore.js 提供了一个名为 `defer()` 的实用函数来做到这一点。我们不会在 `render()` 方法中直接绘制地图，而是创建一个单独的方法。然后，在 `render()` 方法中，我们将延迟执行这个新方法。实现这一点的代码如下所示：

```javascript
render: function () {
    _.defer(_(function(){ this.drawMap(); }).bind(this));
},
drawMap: function () {
    var map = L.map(this.id);
    // 代码继续...
}
```

如你所见，我们在 `render()` 方法中实际使用了几个 Underscore.js 函数。除了 `defer()` 之外，我们还利用了 `bind()`。后者函数确保在最终调用 `drawMap()` 时，`this` 的值与视图内的 `this` 值相同。

我们还可以做一个改进来进一步优化这个实现。虽然在第一次调用 `render()` 时页面中不会有 `<div id="map"></div>`，但在后续对 `render()` 的调用中，该元素将会存在。在这些情况下，我们不需要延迟 `drawMap()` 的执行。这就引出了我们 `render()` 方法的以下代码。

```javascript
render: function () {
  if (document.getElementById(this.id)) {
    this.drawMap();
  } else {
 localeunderscoredeferlocale((function(){ this.drawMap(); }).bind(this));
  }
  return this;
},
```

既然我们正在做优化，让我们也稍微修改一下 `initialize()` 方法。Yeoman 创建的默认方法是：

```javascript
initialize: function () {
  this.listenTo(this.model, "change", this.render);
},
```

然而，对于地图视图，我们并不真正关心 Run 模型的任何属性是否发生变化。视图唯一需要的属性是 `gps`，因此我们可以告诉 Backbone.js 只有在该特定属性发生变化时才通知我们。

```javascript
initialize: function () {
  this.listenTo(this.model, "change:gps", this.render);
  return this;
},
```

你可能会想："为什么 Run 模型的 `gps` 属性会变化？" 我将在第 10 章介绍 Nike+ REST API 的特性时解答这个问题。

准备工作完成后，我们可以实现 `drawMap()` 函数，它其实非常容易实现。步骤如下：

1.  确保模型具有 `gps` 属性，并且有关联的路由点。
2.  如果存在旧地图，则移除它。
3.  从路由点数组中提取 GPS 坐标。
4.  使用这些坐标创建路径。
5.  创建包含该路径的地图，并在地图上绘制路径。
6.  添加地图瓦片。

所得代码是这些步骤的直接实现。

```javascript
drawMap: function () {
    if (this.model.get("gps") && this.model.get("gps").waypoints) {
        if (this.map) {
            this.map.remove();
        }
        var points = _(this.model.get("gps").waypoints).map(function(pt) {
            return [pt.latitude, pt.longitude];
        });
        var path = new L.Polyline(points, {color: "#1788cc'});
        this.map = L.map(this.id).fitBounds(path.getBounds())
                   .addLayer(path);
        var tiles = L.tileLayer(
            "http://server.arcgisonline.com/ArcGIS/rest/services/Canvas/"+
            "World_Light_Gray_Base/MapServer/tile/{z}/{y}/{x}",
            {
                attribution: "Tiles &copy; Esri &mdash; "+
                             "Esri, DeLorme, NAVTEQ",
                maxZoom: 16
            }
        );
        this.map.addLayer(tiles);
    }
}
```

从代码中可以看到，我们将 Leaflet 地图对象的引用存储为视图的属性。在视图内部，我们可以使用 `this.map` 访问该对象。
结果是跑步路线的精美地图，如图 9-6 所示。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_339_0.png)

**图 9-6：** 地图视图展示了跑步路线。

### 第 5 步：实现图表视图

最后需要实现的视图是图表视图，我们希望在此展示跑步过程中的配速、心率、*心率*和高程。这个视图是最复杂的，但几乎所有代码都与第 65 页"跟踪数据值"中的示例相同，因此这里无需重复。
你可以在图 9-7 中看到交互式结果。

![](img/ed03fa24c397ba7733b8b9b92bb2b106_340_0.png)

**图 9-7**：*另一个视图展示了跑步的图表。*

本书的源代码包含了完整的实现。如果你仔细查看该实现，有几点需要注意：

-   与 Leaflet 和地图容器一样，Flot 也需要其图表容器存在于网页中。我们可以使用相同的 `defer` 技巧来防止 Flot 出错。
-   Nike+ 返回至少四种类型的图表作为指标：距离、心率、速度和 GPS 信号强度。我们实际上只关心前两个。起初，从速度计算配速似乎最容易，但速度并非存在于所有活动中。然而，距离确实存在，我们可以从距离和时间推导出配速。
-   如果 GPS 路由点数据可用，我们还可以绘制高程图，但该数据位于模型的单独属性中（不是 `metrics` 属性）。
-   截至撰写本文时，Nike 的 GPS 数据响应存在一点 bug。它声称测量值与其他指标在同一时间尺度上（每 10 秒）；但实际上 GPS 测量值是在不同间隔报告的。为了解决这个 bug，我们忽略报告的间隔，自己计算一个。此外，我们希望将高程图标准化到与其他所有图表相同的时间尺度。这样做还有一个额外的好处，即对 GPS 高程数据进行平均；平均在这里很有用，因为 GPS 高程测量通常不是很准确。



## 本章小结

在本章中，我们开始构建一个基于数据和数据可视化的完整 Web 应用程序。为了帮助组织和协调我们的应用程序，我们基于 Backbone.js 库构建，并依赖 Yeoman 工具来创建应用程序的脚手架、样板代码和模板。Backbone.js 允许我们将应用程序拆分为模型（models）和视图（views），这样负责管理数据的代码就无需担心数据如何呈现（反之亦然）。

在下一章中，我们将使应用程序能够与 Nike+ 接口进行通信，并添加一些收尾工作以改善用户与页面的交互。

# 10 构建数据驱动的 Web 应用程序：第二部分

在第 9 章中，我们搭建了 Web 应用程序的框架，并详细介绍了每个视图中将要显示的可视化内容。但在 Web 应用程序完成之前，我们还有几个细节需要处理。首先，我们需要让 Web 应用程序与 Nike+ 服务进行通信，并处理该服务特有的一些奇特性。然后，我们将致力于让应用程序更易于导航。在本章中，我们将探讨以下内容：

- 如何将应用程序模型与外部 REST API 连接
- 如何在单页应用程序（SPA）中支持 Web 浏览器约定

### 连接 Nike+ 服务

尽管我们的示例应用程序依赖 Nike+ 服务获取数据，但我们尚未深入研究该服务接口的细节。正如我提到的，Nike+ 并不完全符合 Backbone.js 等应用程序库所期望的常见 REST API 约定。但就这一点而言，Nike+ 并非特例。REST API 实际上并没有一个真正的*标准*，许多其他服务也采用了与 Nike+ 类似的方法。幸运的是，Backbone.js 预见到了这种差异。正如我们在接下来的步骤中将看到的，扩展 Backbone.js 以支持 REST API 的变体并不困难。

### 步骤 1：用户授权

正如你所预料的，Nike+ 不允许互联网上的任何人随意检索任何用户的跑步详情。用户希望这些信息至少具有一定程度的隐私性。因此，在我们的应用程序检索任何跑步信息之前，需要获得用户的许可。我们在这里不讨论该过程的细节，但其结果将是一个 `authorization_token`。这个对象是一个任意字符串，我们的应用程序必须在每次向 Nike+ 发出请求时都包含它。如果令牌缺失或无效，Nike+ 将拒绝我们的应用程序访问数据。

到目前为止，我们一直让 Backbone.js 处理 REST API 的所有细节。接下来，我们需要修改 Backbone.js 构建 AJAX 调用方式。幸运的是，这并不像听起来那么棘手。我们只需要在 Runs 集合（collection）中添加一个 `sync()` 方法。当集合中存在 `sync()` 方法时，Backbone.js 在每次发起 AJAX 请求时都会调用它。（如果集合中没有这种方法，Backbone.js 会调用其主 `Backbone.sync()` 方法。）我们将直接在集合中定义这个新方法。

```javascript
Running.Collections.Runs = Backbone.Collection.extend({
    sync: function(method, collection, options) {
        // Handle the AJAX request
    }
});
```

如你所见，`sync()` 被传递了一个 `method`（GET, POST 等）、相关的集合以及一个包含请求选项的对象。为了将授权令牌发送给 Nike+，我们可以使用这个 `options` 对象将其添加为参数。

```javascript
sync: function(method, collection, options) {
    options = options || {};
    _(options).extend({
        data: { authorization_token: this.settings.authorization_token }
    });
    Backbone.sync(method, collection, options);
}
```

该方法的第一行确保了 options 参数存在。如果调用者没有提供值，我们将其设置为一个空对象（{}）。下一条语句使用 Underscore.js 的 extend() 实用程序向 options 对象添加一个 data 属性。data 属性本身也是一个对象，我们在其中存储授权令牌。我们接下来将研究如何实现这一点，但首先让我们完成 sync() 方法。一旦添加了令牌，我们的请求就变成了标准的 AJAX 请求，因此我们可以通过调用 Backbone.sync() 让 Backbone.js 接手后续操作。

现在我们可以将注意力转向 `sync()` 方法获取授权令牌的 settings 对象。我们使用该对象来持有与整个集合相关的属性。它是集合中相当于模型属性（attributes）的东西。Backbone.js 不会自动为我们创建这个对象，但我们自己创建它非常简单。我们将在集合的 initialize() 方法中完成。该方法接受两个参数：一个用于集合的模型数组，以及任何集合选项。

```javascript
Running.Collections.Runs = Backbone.Collection.extend({

    initialize: function(models, options) {
        this.settings = { authorization_token: "" };
        options = options || {};
        _(this.settings).extend(_(options)
            .pick(_(this.settings).keys()));
    },
```

initialize() 方法中的第一条语句为集合定义了一个 settings 对象，并为该对象建立了默认值。由于授权令牌没有合适的默认值，我们将使用空字符串。下一条语句确保 options 对象存在。如果没有作为参数传递，我们至少会有一个空对象。最后一条语句提取 settings 中的所有键，在 options 对象中寻找具有相同键的任何值，并通过将这些新键值扩展到 settings 对象来更新它。这里我们再次利用了 Underscore.js 的一些实用程序：extend() 和 pick()。

当我们第一次创建 Runs 集合时，可以将授权令牌作为参数传递。我们提供一个空数组作为第一个参数，因为我们还没有该集合的模型。这些模型将来自 Nike+。在以下代码片段中，我们为授权令牌使用了一个虚拟值。真实的应用程序将使用 Nike 提供的代码来获取真实值。

```javascript
var runs = new Running.Collections.Runs([], {
    authorization_token: "authorize me"
});
```

仅通过少量的额外代码，我们就将授权令牌添加到了向 Nike+ 发出的 AJAX 请求中。

### 步骤 2：接收 Nike+ 响应

当我们的集合向 Nike+ 查询用户活动列表时，Backbone.js 准备接收特定格式的响应。具体来说，Backbone.js 期望响应是一个简单的模型数组。

```json
[
    { "activityId": "2126456911", /* Data continues... */ },
    { "activityId": "2125290225", /* Data continues... */ },
    { "activityId": "2124784253", /* Data continues... */ },
    // Data set continues...
]
```

然而，事实上 Nike+ 将其响应作为一个对象返回。活动数组是该对象的一个属性。

```json
{
    "data": [
        { "activityId": "2126456911", /* Data continues... */ },
        { "activityId": "2125290225", /* Data continues... */ },
        { "activityId": "2124784253", /* Data continues... */ },
        // Data set continues...
    ],
    // Response continues...
}
```

为了帮助 Backbone.js 处理这种响应，我们在集合中添加了一个 `parse()` 方法。该函数的作用是接收服务器提供的响应，并返回 Backbone.js 所期望的响应。

```javascript
Running.Collections.Runs = Backbone.Collection.extend({

    parse: function(response) {
        return response.data;
    },
```

在我们的案例中，我们只需返回响应的 `data` 属性。

### 步骤 3：集合的分页

我们将处理的 Nike+ API 的下一个方面是它的分页。当我们请求用户的活动时，服务通常不会返回*所有*活动。用户在 Nike+ 中可能存储了数千条活动，一次性返回所有活动可能会使应用程序崩溃。由于应用程序必须在处理之前等待整个响应，这肯定会增加明显的延迟。为了避免这种情况

为解决这一问题，Nike+ 将用户活动分页处理，每次只返回一页活动数据。我们需要对应用进行相应调整，但这样能带来用户体验更流畅的好处。

我们要做的第一个调整在请求部分。可以向该请求添加参数，以指明我们希望在响应中接收多少条活动数据。这两个参数分别是 **offset** 和 **count**。**offset** 告诉 Nike+ 我们希望在响应中排在首位的活动，而 **count** 则指明 Nike+ 应该返回多少条活动。例如，如果我们想要前 20 条活动，可以将 **offset** 设为 1，**count** 设为 20。然后，要获取接下来的 20 条活动，我们将 **offset** 设为 21（**count** 保持 20 不变）。

我们把这些参数添加到请求中的方式，与添加授权令牌一样——都是在 `sync()` 方法中。

```
sync: function(method, collection, options) {
    options = options || {};
    _(options).extend({
        data: {
            authorization_token: this.settings.authorization_token,
            count: this.settings.count,
            offset: this.settings.offset
        }
    });
    Backbone.sync(method, collection, options);
}
```

在初始化期间，我们还需要为这些设置提供默认值。

```
initialize: function(models, options) {
    this.settings = {
        authorization_token: "",
        count: 25,
        offset: 1
    };
}
```

这些值将获取前 25 条活动，但这只是个开始。我们的用户可能希望看到所有跑步记录，而不仅仅是前 25 条。要获取额外的活动数据，我们必须向服务器发出更多请求。一旦获取了前 25 条活动，我们就可以请求接下来的 25 条。等那些数据到达后，我们再请求 25 条。我们会一直这样做，直到达到某个合理的上限，或者服务器的活动数据耗尽为止。

首先，我们将合理的上限定义为另一个设置值。在下面的代码中，我们把这个上限设为 10000。

```
initialize: function(models, options) {
    this.settings = {
        authorization_token: "",
        count: 25,
        offset: 1,
        max: 10000
    };
}
```

接下来，我们需要修改集合的 `fetch()` 方法，因为标准的 Backbone.js `fetch()` 无法处理分页。在我们对该方法的实现中，有三个步骤：

- 保存一份 Backbone.js 用于请求的选项副本。
- 通过添加请求成功时的回调函数来扩展这些选项。
- 将控制权移交给常规的 Backbone.js `fetch()` 方法来处理集合。

每一步都在下面的实现中对应一行代码。最后一点可能看起来有点复杂，但如果你逐一理解，就会明白。表达式 `Backbone.Collection.prototype.fetch` 指的是 Backbone.js 集合正常的 `fetch()` 方法。我们使用 `.call()` 来执行这个方法，以便将方法的上下文设置为我们的集合。这是 `call()` 的第一个 `this` 参数。第二个参数保存 `fetch()` 的选项，也就是我们在第二步中创建的扩展选项。

```
Running.Collections.Runs = Backbone.Collection.extend({

    fetch: function(options) {
        this.fetchoptions = options = options || {};
        _(this.fetchoptions).extend({ success: this.fetchMore });
        return Backbone.Collection.prototype.fetch.call(
            this, this.fetchoptions
        );
    },
```

通过为 AJAX 请求添加成功回调，我们希望在请求完成时得到通知。实际上，我们已经表明希望调用 `this.fetchMore()` 函数。是时候编写这个函数了；它也是 Runs 集合的一个方法。该函数检查是否还有剩余的活动。如果有，它会再次执行 Backbone.js 常规集合 `fetch()` 的调用，与前面的代码相同。

```
fetchMore: function() {
    if (this.settings.offset < this.settings.max) {
        Backbone.Collection.prototype.fetch.call(this, this.fetchoptions);
    }
}
```

由于 `fetchMore()` 正在查看设置来决定何时停止，我们需要更新这些值。因为我们已经有了 `parse()` 方法，而且 Backbone 在每次响应时都会调用这个方法，所以那是个方便的更新位置。让我们在 `return` 语句前添加一点代码。如果服务器返回的活动数量少于我们要求的数量，那么我们已经耗尽了活动列表。我们将把 **offset** 设为 **max**，这样 `fetchMore()` 就知道要停止了。否则，我们将 **offset** 增加活动数量。

```
parse: function(response) {
  if (response.data.length < this.settings.count) {
    this.settings.offset = this.settings.max;
  } else {
    this.settings.offset += this.settings.count;
  }
  return response.data;
}
```

到目前为止我们编写的代码几乎完整了，但有一个问题。当 Backbone.js 获取集合时，它假设正在获取整个集合。因此，默认情况下，每次获取的响应都会用响应中的模型替换集合中已有的模型。这种行为在第一次调用 `fetch()` 时没问题，但对于 `fetchMore()` 来说绝对不行，因为它的目的是添加到集合中，而不是替换。幸运的是，我们可以通过设置 `remove` 选项轻松调整这一行为。

在我们的 `fetch()` 方法中，我们将该选项设为 `true`，这样 Backbone.js 就会启动一个新集合。

```
fetch: function(options) {
  this.fetchoptions = options = options || {};
  _(this.fetchoptions).extend({
    success: this.fetchMore,
    remove: true
  });
  return Backbone.Collection.prototype.fetch.call(this,
    this.fetchoptions
  );
}
```

现在，在 `fetchMore()` 方法中，我们可以将该选项重置为 `false`，Backbone.js 就会添加模型，而不是替换集合中的模型。

```
fetchMore: function() {
  this.fetchoptions.remove = false;
  if (this.settings.offset < this.settings.max) {
    Backbone.Collection.prototype.fetch.call(this, this.fetchoptions);
  }
}
```

`fetchMore()` 方法仍然存在一个小问题。该代码引用了集合的属性（`this.fetchoptions` 和 `this.settings`），但这个方法会在 AJAX 请求完成时被异步调用。当这种情况发生时，集合将不在上下文中，所以 `this` 不会被设置为该集合。为了解决这个问题，我们可以在初始化期间将 `fetchMore()` 绑定到集合。再次强调，Underscore.js 的一个工具函数就能派上用场。

```
initialize: function(models, options) {
    _.bindAll(this, "fetchMore");
}
```

作为这一步的最后部分，我们可以让集合对使用它的代码更友好一些。为了持续获取额外的页面，我们为 `fetch()` 选项设置了 `success` 回调。如果使用了我们集合的代码有自己的回调会怎样？不幸的是，我们已经抹掉了那个回调，用我们自己的替换了。更好的做法是将现有的回调函数暂存一边，然后在完成整个集合的获取后再恢复它。我们首先会在 `fetch()` 方法中这样做。以下是该方法的完整代码：

```
fetch: function(options) {
    this.fetchoptions = options = options || {};
    this.fetchsuccess = options.success;
    _(this.fetchoptions).extend({
        success: this.fetchMore,
        remove: true
    });
    return Backbone.Collection.prototype.fetch.call(this,
        this.fetchoptions
    );
}
```

以下是 `fetchMore()` 的代码：

```
fetchMore: function() {
    this.fetchoptions.remove = false;
    if (this.settings.offset < this.settings.max) {
        Backbone.Collection.prototype.fetch.call(this, this.fetchoptions);
    } else if (this.fetchsuccess) {
        this.fetchsuccess();
    }
}
```

ymes. To keep fetching additional pages, we've set the success callback for the fetch() options. What happens if the code that uses our collection has its own callback? Unfortunately, we've erased that callback to substitute our own. It would be better to simply set aside an existing callback function and then restore it once we've finished fetching the entire collection. We'll do that first in our fetch() method. Here's the full code for the method:

```
fetch: function(options) {
    this.fetchoptions = options = options || {};
    this.fetchsuccess = options.success;
    _(this.fetchoptions).extend({
        success: this.fetchMore,
        remove: true
   遥
    });
    return Backbone.Collection.prototype.fetch.call(this,
        this.fetchoptions
    );
}
```

And here's the code for fetchMore():

```
fetchMore: function() {
    this.fetchoptions.remove = false;
    if (this.settings.offset < this.settings.max) {
        Backbone.Collection.prototype.fetch.call(this, this.fetchoptions);
    } else if (this.fetchsuccess) {
        this.fetchsuccess();
    }
}
```

现在，当服务器的列表耗尽时，我们可以在 `fetchMore()` 中执行该回调。

### 第 4 步：动态更新视图

通过分页获取跑步记录的集合，我们让应用变得更加响应迅速。即使正在等待从服务器获取用户其余的跑步记录，我们也可以开始显示前 25 条跑步记录的汇总数据。但要有效做到这一点，我们需要对 Summary 视图做一点小改动。按照目前的设置，我们的视图正在监听集合的任何变化。当变化发生时，它会从头开始渲染视图。

```
initialize: function () {
    this.listenTo(this.collection, "change", this.render);
    return this;
}
```



每当我们获取新的一页运行记录（runs）时，集合（collection）会发生变化，我们的代码将重新渲染整个视图。这对用户来说几乎肯定会很烦人，因为每获取一个页面都会导致浏览器暂时清空页面然后重新填充。相反，我们希望仅为新添加的模型渲染视图，而保持现有模型视图不变。为了实现这一点，我们可以监听 **add** 事件而不是 **change** 事件。当此事件触发时，我们只需为该模型渲染视图。我们已经实现了为单个 Run 模型创建并渲染视图的代码：即 **renderRun()** 方法。因此，我们的 Summary 视图可以修改如下所示：

```javascript
initialize: function () {
    this.listenTo(this.collection, "add", this.renderRun);
    return this;
}
```

现在，当我们的集合从服务器获取新的 Run 模型时，它们将被添加到集合中，从而触发一个 "add" 事件，我们的视图会捕捉到该事件。随后，视图将在页面上渲染每一次运行记录。

### 第 5 步：过滤集合

虽然我们的应用只对跑步感兴趣，但 Nike+ 服务支持多种体育活动。当我们的集合从服务获取数据时，响应将包含这些其他活动。为了避免将它们包含在应用中，我们可以从响应中过滤掉它们。

我们可以手动过滤响应，检查每项活动并移除那些不是跑步的活动。然而，这工作量太大，Backbone.js 为我们提供了一种更简单的方法。为了利用 Backbone.js，我们首先在 Run 模型中添加一个 **validate()** 方法。该方法接收潜在模型的属性以及创建或修改时使用的任何选项作为参数。在我们的案例中，我们只关心属性。我们将检查以确保 **activityType** 等于 "RUN"。

```javascript
Running.Models.Run = Backbone.Model.extend({
    validate: function(attributes, options) {
        if (attributes.activityType.toUpperCase() !== "RUN") {
            return "Not a run";
        }
    },
```

你可以从这段代码中看到 **validate()** 函数应该如何运行。如果模型中存在错误，则 **validate()** 返回一个值。只要 JavaScript 将该值视为 true，具体的值并不重要。如果没有错误，则 **validate()** 不需要返回任何内容。

现在我们的模型有了 **validate()** 方法，我们需要确保 Backbone.js 会调用它。每当模型由代码创建或修改时，Backbone.js 都会自动通过 **validate()** 进行检查，但它通常不会验证来自服务器的响应。但在我们的案例中，我们确实希望验证服务器响应。这就要求我们在 Runs 集合的 fetch() 选项中设置 validate() 属性。以下是包含此更改的完整 fetch() 方法。

```javascript
Running.Collections.Runs = Backbone.Collection.extend({
    fetch: function(options) {
        this.fetchoptions = options = options || {};
        this.fetchsuccess = options.success;
        _(this.fetchoptions).extend({
            success: this.fetchMore,
            remove: true,
            validate: true
        });
        return Backbone.Collection.prototype.fetch.call(this,
            this.fetchoptions
        );
    },
```

现在，当 Backbone.js 接收到服务器响应时，它会将响应中的所有模型传递给模型的 validate() 方法。任何验证失败的模型都将从集合中移除，我们的应用就再也不必处理那些不是跑步的活动了。

### 第 6 步：解析响应

既然我们正在为 Run 模型添加代码，还有一项更改会让 Backbone.js 运行得更顺畅。Backbone.js 要求模型具有一个使每个对象唯一的属性；它可以利用这个标识符将一次运行与任何其他运行区分开来。默认情况下，Backbone.js 期望该属性为 id，因为这是一个通用约定。然而，Nike+ 的运行记录没有 id 属性。相反，该服务使用 activityId 属性。我们可以通过在模型中添加一个额外属性来告知 Backbone.js 这一点。

```javascript
Running.Models.Run = Backbone.Model.extend({
    idAttribute: "activityId",
```

该属性让 Backbone.js 知道，对于我们的运行记录，activityId 属性是唯一标识符。

### 第 7 步：检索详情

到目前为止，我们一直依赖集合的 fetch() 方法来获取跑步数据。该方法从服务器检索运行记录列表。然而，当 Nike+ 返回活动列表时，它并不包含每项活动的完整详情。它返回的是摘要信息，但省略了详细的指标数组（metrics arrays）和任何 GPS 数据。获取这些详情需要额外的请求，因此我们需要对 Backbone.js 应用进行最后一项更改。

我们将首先请求作为 Charts 视图基础的详细指标。当 Runs 集合从服务器获取运行记录列表时，每个 Run 模型最初将有一个空的 metrics 数组。为了获取此数组的详情，我们必须向服务器发起另一个请求，并在请求 URL 中包含活动标识符。例如，如果获取运行列表的 URL 是 `https://api.nike.com/v1/me/sport/activities/`，那么获取特定运行记录（包括其指标）详情的 URL 则是 `https://api.nike.com/v1/me/sport/activities/2126456911/`。URL 末尾的数字 2126456911 就是该运行记录的 `activityId`。

得益于本节前面步骤所做的准备，在 Backbone.js 中获取这些详情非常简单。我们唯一需要做的就是对模型执行 `fetch()`。

```javascript
run.fetch();
```

Backbone.js 知道 URL 的根路径，因为我们在 Runs 集合中设置了它（而且我们的模型是该集合的成员）。Backbone.js 还知道每次运行的唯一标识符是 `activityId`，因为我们在上一步中设置了该属性。幸运的是，Backbone.js 足够智能，能够组合这些信息并发出请求。

不过，我们需要在某一方面帮助 Backbone.js。Nike+ 应用要求所有请求都携带授权令牌（authorization token），而到目前为止，我们仅在集合中添加了该令牌的代码。我们必须在模型中添加相同的代码。这段代码与本节第 1 步的代码几乎完全相同：

```javascript
Running.Models.Run = Backbone.Model.extend({
    sync: function(method, model, options) {
        options = options || {};
        _(options).extend({
            data: {
                authorization_token:
                    this.collection.settings.authorization_token
            }
        });
        Backbone.sync(method, model, options);
    },
```

我们首先确保 `options` 对象存在，然后通过添加授权令牌来扩展它。最后，我们将控制权交给常规的 Backbone.js `sync()` 方法。在 ❶ 处，我们直接从集合中获取令牌的值。这里可以使用 `this.collection`，因为 Backbone.js 将模型的 collection 属性设置为引用其所属的集合。

现在我们必须决定何时以及在哪里调用模型的 `fetch()` 方法。在应用主页的 Summary 视图中，我们实际上不需要指标详情；只有在创建 Details 视图时，我们才需要费心获取这些数据。我们可以在视图的 `initialize()` 方法中方便地实现这一点。

```javascript
Running.Views.Details = Backbone.View.extend({
    initialize: function () {
        if (!this.model.get("metrics") ||
            this.model.get("metrics").length === 0) {
            this.model.fetch();
        }
    },
```

你可能会认为请求的异步特性会对我们的视图产生问题。毕竟，我们在渲染新创建的视图时正尝试绘制图表。难道它不会在服务器响应之前（即在我们拥有任何图表数据之前）就尝试绘制图表吗？事实上，几乎可以肯定我们的视图会在数据可用之前尝试绘制图表。尽管如此，由于我们构建视图的方式，这并没有问题。

神奇之处在于 Charts 视图 `initialize()` 方法中的一条语句。

```javascript
Running.Views.Charts = Backbone.View.extend({
    initialize: function () {
        this.listenTo(this.model,
            "change:metrics change:gps", this.render);
        // 代码继续...
```

该语句告诉 Backbone.js，每当关联模型的 `metrics`（或 `gps`）属性发生变化时，我们的视图都需要知晓。当服务器响应 `fetch()` 并更新该属性时，Backbone.js 会调用视图的 `render()` 方法并尝试（再次）绘制图表。

这个过程中发生了很多事情，因此分步查看可能会有所帮助。

- 1. 应用程序调用 Runs 集合的 `fetch()` 方法。
- 2. Backbone.js 向服务器发送请求以获取活动列表。
- 3. 服务器的响应包含每项活动的摘要信息，Backbone.js 使用这些信息创建初始的 Run 模型。
- 4. 应用程序为一个特定的 Run 模型创建 Details 视图。
- 5. 该视图的 `initialize()` 方法调用该特定模型的 `fetch()` 方法。
- 6. Backbone.js 向服务器发送请求以获取该活动的详情。
- 7. 与此同时，应用程序渲染刚刚创建的 Details 视图。
- 8. Details 视图创建一个 Charts 视图并渲染该视图。
- 9. 因为没有任何图表数据，Charts 视图实际上没有向页面添加任何内容，但它在等待模型相关变更的通知。
- 10. 最终，服务器对第 6 步的请求做出响应，返回活动的详情。
- 11. Backbone.js 用新详情更新模型，并注意到 `metrics` 属性因此发生了变化。
- 12. Backbone.js 触发 Charts 视图一直在监听的 change 事件。
- 13. Charts 视图接收到事件触发，并再次渲染自身。
- 14. 由于现在有了图表数据，`render()` 方法能够创建图表并将其添加到页面上。

呼！幸好 Backbone.js 处理了所有这些复杂性。



到目前为止，我们已经成功获取了单次跑步的详细指标，但还没有添加任何 GPS 数据。Nike+ 需要发送一个额外的请求来获取该数据，因此我们将使用类似的过程。不过在这种情况下，我们不能依赖 Backbone.js，因为 GPS 请求的 URL 是 Nike+ 特有的。该 URL 是通过获取单个活动的 URL 并附加 `/gps` 构成的——例如，https://api.nike.com/v1/me/sport/activities/2126456911/gps/。

为了发送这个额外的请求，我们可以在常规的 `fetch()` 方法中添加一些代码。我们将会在 Backbone.js 请求指标详情的同时请求 GPS 数据。接下来的代码片段展示了这种基本方法，它非常简单。我们将首先检查该活动是否具有 GPS 数据。我们可以通过检查服务器在活动摘要中提供的 `isGpsActivity` 属性来实现。如果具有该属性，我们就可以请求它。无论哪种情况，我们都希望为模型执行正常的 `fetch()` 过程。我们通过获取模型标准 `fetch()` 方法的引用（`Backbone.Model.prototype.fetch`）然后调用该方法来实现。我们将传递给该方法与传递给我们的相同选项。

```
Running.Models.Run = Backbone.Model.extend({
    fetch: function(options) {
        if (this.get("isGpsActivity")) {
            // Request GPS details from the server
        }
        return Backbone.Model.prototype.fetch.call(this, options);
    },
```

接下来，为了向 Nike+ 发起请求，我们可以使用 jQuery 的 AJAX 函数。由于我们需要的是 JavaScript 对象（JSON 数据），因此 `$.getJSON()` 函数最为合适。首先，我们将 `this` 赋值给局部变量 `model` 以保留对跑步实例的引用。我们需要这个变量，因为当 jQuery 执行回调函数时，`this` 将不再引用该模型。然后，我们调用带有三个参数的 `$.getJSON()`。第一个参数是请求的 URL。我们通过调用模型的 `url()` 方法并附加结尾的 `/gps` 从 Backbone.js 获取该 URL。第二个参数是随请求发送的数据值。与之前一样，我们需要包含一个授权令牌（authorization token）。就像之前那样，我们可以从集合（collection）中获取该令牌的值。最后一个参数是一个回调函数，jQuery 在收到服务器响应时会执行该函数。在我们的案例中，该函数简单地将响应数据设置为模型的 `gps` 属性。

```
if (this.get("isGpsActivity")) {
    var model = this;
    $.getJSON(
        this.url() + "/gps",
        { authorization_token: this.collection.settings.authorization_token },
        function(data) { model.set("gps", data); }
    );
}
```

不出所料，检索 GPS 数据过程与检索详细指标的方式相同。起初，我们的 Map 视图没有创建跑步地图所需的数据。然而，由于它在监听模型 `gps` 属性的变化，因此当数据可用时，它会收到通知。此时，它可以完成 `render` 函数，用户就能看到一张漂亮的跑步地图。

## 整合所有内容

在本章的这个阶段，我们已经拥有了一个简单的数据驱动 Web 应用的所有碎片。现在我们将把这些碎片组装成一个应用。在本节结束时，我们将拥有一个完整的应用程序。用户通过访问网页启动应用，然后由我们的 JavaScript 代码接管。其结果是一个 *单页应用*（single-page application），简称 SPA。SPA 之所以流行，是因为 JavaScript 代码可以在浏览器中立即响应用户交互，这比传统网站与位于互联网另一端的服务器进行通信要快得多。用户通常对这种快捷且响应迅速的结果感到满意。

尽管我们的应用在单个网页中执行，但用户仍然期望浏览器具备某些行为。他们希望能够书签页面、将其分享给朋友，或者使用浏览器的前进和后退按钮进行导航。传统网站可以依赖浏览器支持所有这些行为，但单页应用则不行。正如我们在接下来的步骤中将看到的，我们必须编写一些额外的代码，以给用户提供他们期望的行为。

### 步骤 1：创建 Backbone.js 路由器

到目前为止，我们已经研究了三个 Backbone.js 组件——模型（models）、集合（collections）和视图（views）——所有这些在任何 JavaScript 应用中都可能很有用。第四个组件 `router`（路由器）对于单页应用尤其有用。你不会惊讶地发现，我们可以使用 Yeoman 来创建路由器的脚手架。

```
$ yo backbone:router app
  create app/scripts/routes/app.js
  invoke backbone-mocha:router
  create test/routers/app.spec.js
```

注意我们将路由器命名为 `app`。正如这个名字所暗示的，我们将此路由器作为应用程序的主控制器。这种方法有其优缺点。一些开发人员认为路由器应严格限于路由功能，而另一些人则认为路由器是协调整个应用程序的自然之所。对于像我们这样简单的示例，在路由器中添加少量额外代码来控制应用并没有什么危害。然而，在复杂的应用中，将路由与应用控制分离可能会更好。Backbone.js 的优点之一就是它能够很好地支持这两种方法。

有了脚手架之后，我们可以开始将路由器代码添加到 `app.js` 文件中。我们将定义的第一个属性是 `routes`。这个属性是一个对象，其键（key）是 URL 片段，值（value）是路由器的方法。以下是我们的起点：

```
Running.Routers.App = Backbone.Router.extend({
    routes: {
        "":           "summary",
        "runs/:id": "details"
    },
});
```

第一个路由有一个空的 URL 片段 ("")。当用户访问我们的页面而未指定路径时，路由器将调用其 `summary()` 方法。例如，如果我们将应用托管在 `greatrunningapp.com` 域名下，那么用户在浏览器中输入 `http://greatrunningapp.com/` 将触发该路由。在查看第二个路由之前，让我们看看 `summary()` 方法的作用。

代码与我们之前看到的完全一样。`summary()` 方法创建一个新的 Runs 集合，获取该集合，创建该集合的 Summary 视图，并将该视图渲染到页面上。访问我们应用主页的用户将看到其跑步记录的摘要。

```
summary: function() {
    this.runs = new Running.Collections.Runs([],
        {authorizationToken: "authorize me"});
    this.runs.fetch();
    this.summaryView = new Running.Views.Summary({collection: this.runs});
    $("body").html(this.summaryView.render().el);
},
```

现在我们可以考虑第二个路由。它的 URL 片段是 `runs/:id`。`runs/` 部分是标准的 URL 路径，而 `:id` 是 Backbone.js 识别任意变量的方式。通过这个路由，我们告诉 Backbone.js 寻找以 `http://greatrunningapp.com/runs/` 开头的 URL，并将随后的任何内容视为 `id` 参数的值。我们将在路由器的 `details()` 方法中使用该参数。以下是我们开发该方法的方式：

```
details: function(id) {
    this.run = new Running.Models.Run();
    this.run.id = id;
    this.run.fetch();
    this.detailsView = new Running.Views.Details({model: this.run});
    $("body").html(this.detailsView.render().el);
    },
```

如你所见，这段代码与 `summary()` 方法几乎相同，不同之处在于我们只显示单次跑步记录，而不是整个集合。我们创建一个新的 Run 模型，将其 `id` 设置为 URL 中的值，从服务器获取该模型，创建一个 Details 视图，并将该视图渲染在页面上。

路由器允许用户通过使用相应的 URL 直接跳转到单次跑步记录。例如，URL `http://greatrunningapp.com/runs/2126456911` 将获取并显示 `activityId` 等于 `2126456911` 的跑步详细信息。

请注意，路由器不必关心究竟哪个特定属性定义了模型的唯一标识符。它使用通用的`id`属性。只有模型本身需要知道服务器实际使用的属性名称。

有了路由器，我们的单页应用就可以支持多个 URL 了。一个显示所有跑步记录的摘要，其他的则显示某次跑步的详细信息。由于 URL 是不同的，我们的用户可以像对待不同的网页一样对待它们。他们可以收藏、发送邮件，或在社交网络上分享。而且每当他们或他们的朋友再次访问某个 URL 时，它将显示与之前相同的内容。这正是用户对 Web 的期望。

不过，还有另一种用户期望的行为我们尚未支持。用户期望使用浏览器的后退和前进按钮来浏览他们的浏览历史。幸运的是，Backbone.js 有一个工具可以处理这个功能。它就是 history 特性，我们可以在应用路由器的初始化期间启用它。

```javascript
Running.Routers.App = Backbone.Router.extend({
    initialize: function() {
        Backbone.history.start({pushState: true});
    },
```

对于我们这个简单的应用，这就是我们处理浏览历史所需做的一切。Backbone.js 会处理其他所有事情。

> **注意：** 支持多个 URL 可能需要对 Web 服务器进行一些配置。更具体地说，你需要让服务器将所有 URL 映射到同一个`index.html`文件。这个配置的细节取决于 Web 服务器技术。对于开源的 Apache 服务器，`.htaccess`文件可以定义这个映射。

### 第二步：支持独立于任何集合的 Run 模型

不幸的是，如果我们尝试用现有的 Run 模型来使用前面的代码，我们会遇到一些问题。其中首要的问题是我们的 Run 模型依赖于它的父集合。例如，它使用`this.collection.settings.authorization_token`来找到授权令牌。然而，当浏览器直接访问某次跑步的 URL 时，不会有集合存在。在下面的代码中，我们做了一些调整来解决这个问题：

```javascript
Running.Routers.App = Backbone.Router.extend({
    routes: {
        "": "summary",
        "runs/:id": "details"
    },
    initialize: function(options) {
        this.options = options;
        Backbone.history.start({pushState: true});
    },
    summary: function() {
        this.runs = new Running.Collections.Runs([],
            {authorizationToken: this.options.token});
        this.runs.fetch();
        this.summaryView = new Running.Views.Summary({
            collection: this.runs});
        $("body").html(this.summaryView.render().el);
    },
    details: function(id) {
        this.run = new Running.Models.Run({},
            {authorizationToken: this.options.token});
        this.run.id = id;
        this.run.fetch();
        this.detailsView = new Running.Views.Details({
            model: this.run});
        $("body").html(this.detailsView.render().el);
    }
});
```

现在我们创建 Run 模型时提供了令牌。我们还让它的值成为创建集合时传入的选项。

接下来我们需要修改 Run 模型来使用这个新参数。我们将以与 Runs 集合相同的方式来处理这个令牌。

```javascript
Running.Models.Run = Backbone.Model.extend({
    initialize: function(attrs, options) {
        this.settings = { authorization_token: "" };
        options = options || {};
        if (this.collection) {
            _(this.settings).extend(_(this.collection.settings)
                .pick(_(this.settings).keys()));
        }
        _(this.settings).extend(_(options)
            .pick(_(this.settings).keys()));
    },
```

我们开始时为所有设置定义默认值。与集合不同，我们的模型唯一需要的设置是`authorization_token`。接下来我们确保有一个 options 对象。如果没有提供，我们创建一个空的。第三步，我们通过查看`this.collection`来检查模型是否属于某个集合。如果该属性存在，那么我们就从集合中获取任何设置并覆盖我们的默认值。最后一步用构造函数中作为选项传入的任何设置来覆盖结果。当我们的路由器像前面的代码那样提供`authorization_token`值时，那就是我们的模型将使用的值。当模型属于某个集合时，没有与模型关联的特定令牌。在这种情况下，我们回退到集合的令牌。

现在我们有了授权令牌，我们可以将它添加到模型的 AJAX 请求中。代码再次与我们在 Runs 集合中的代码几乎相同。我们需要一个指定 REST 服务 URL 的属性，还需要覆盖常规的`sync()`方法来将令牌添加到任何请求中。

```javascript
urlRoot: "https://api.nike.com/v1/me/sport/activities",
sync: function(method, model, options) {
    options = options || {};
    _(options).extend({
        data: { authorization_token: this.settings.authorization_token }
    });
    Backbone.sync(method, model, options);
},
```

这段额外的代码处理了授权，但我们的模型仍然有一个问题。在上一节中，Run 模型仅作为 Runs 集合的一部分存在，获取该集合的操作会为每个模型填充摘要属性，包括例如`isGpsActivity`。每当我们尝试获取模型的详细信息时，模型可以安全地检查该属性，并在适当的时候同时发起对 GPS 数据的请求。然而现在，我们正在创建一个独立的 Run 模型，没有集合的好处。当我们获取模型时，我们唯一知道的就只有唯一标识符。因此，在服务器响应获取请求之前，我们无法决定是否请求 GPS 数据。

为了将 GPS 数据的请求与一般的获取操作分开，我们可以将该请求移到它自己的方法中。代码与之前相同（当然，我们从本地设置中获取授权令牌）。

```javascript
fetchGps: function() {
    if (this.get("isGpsActivity") && !this.get("gps")) {
        var model = this;
        $.getJSON(
            this.url() + "/gps",
            { authorization_token: this.settings.authorization_token },
            function(data) { model.set("gps", data); }
        );
    }
}
```

为了触发这个方法，我们告诉 Backbone.js，每当模型发生变化时，它都应该调用`fetchGps()`方法。

```javascript
initialize: function(attrs, options) {
    this.on("change", this.fetchGps, this);
}
```

当`fetch()`的响应到达并填充模型时，Backbone.js 会检测到这样的变化，此时我们的代码可以安全地检查`isGpsActivity()`并发出额外的请求。

### 第三步：让用户切换视图

现在我们的应用可以正确显示两个不同的视图了，是时候让我们的用户也参与进来享受乐趣了。在这一步，我们将为他们提供一种在视图之间来回切换的简便方式。让我们首先考虑摘要视图。如果用户可以点击表格中显示的任何跑步记录，并立即跳转到该次跑步的详细视图，那就太好了。

我们的第一个决定是将监听点击的代码放在哪里。起初，摘要行视图似乎是这个代码的天然归宿。该视图负责渲染行，因此让该视图处理与行相关的事件似乎很合理。如果我们想这样做，Backbone.js 让它变得非常简单；我们只需要在视图中添加一个额外的属性和一个额外的方法。它们可能如下所示：

```javascript
Running.Views.SummaryRow = Backbone.View.extend({
    events: {
        "click": "clicked"
    },
    clicked: function() {
        // 执行某些操作来显示 this.model 的详情视图
    },
```

`events`属性是一个列出我们的视图感兴趣的事件的对象。在这种情况下只有一个：`click`事件。其值——在本例中是`clicked`——标识了当事件发生时 Backbone.js 应该调用的方法。我们暂时跳过了该方法的细节。

从技术上讲，这种方法没有什么问题，如果我们继续实现，它可能会工作得很好。然而，它的效率非常低。考虑一个在 Nike+ 上存储了数百条跑步记录的用户。摘要表格会有数百行，每行都有自己的函数监听`click`事件。这些事件处理程序会占用浏览器大量的内存和其他资源，使我们的应用变得迟缓。幸运的是，还有一种对浏览器压力小得多的不同方法。

与其让可能数百个事件处理程序分别监听单行的点击，不如用一个事件处理程序来监听所有表格行的点击。由于摘要视图负责所有这些行，它是添加该处理程序的天然场所。我们仍然可以利用 Backbone.js 来使实现变得简单，只需在我们的视图中添加一个`events`对象。不过，这次我们可以做得更好。我们不关心表格头部上的`click`事件；只有表格主体中的行才重要。通过在事件名称后面添加一个 jQuery 风格的选择器，我们可以将处理程序限制为匹配该选择器的元素。

```javascript
Running.Views.Summary = Backbone.View.extend({
    events: {
        "click tbody": "clicked"
    },
```



前面的代码要求 Backbone.js 监视我们视图的 `<tbody>` 元素内的点击事件。当事件发生时，Backbone.js 会调用我们视图的 `clicked()` 方法。

在编写该 `clicked()` 方法的代码之前，我们需要一种方式来确定用户选择了哪个具体的 run 模型。事件处理程序能够知道用户点击了哪一行，但它如何知道该行代表哪个模型呢？为了让处理程序轻松得到答案，我们可以将必要的信息直接嵌入到该行的标记中。这需要对之前创建的 `renderRun()` 方法做一些小的调整。

修订后的方法仍然为每个模型创建一个 `SummaryRow` 视图，渲染该视图，并将结果追加到表格主体中。不过，现在我们在将行添加到页面之前增加了一个额外的步骤。我们为该行添加一个特殊属性 `data-id`，并将其值设置为模型的唯一标识符。我们使用 `data-id` 是因为 HTML5 标准允许任何以 `data-` 开头的属性名。这种形式的自定义属性不会违反标准，也不会导致浏览器错误。

```javascript
renderRun: function (run) {
    var row = new Running.Views.SummaryRow({ model: run });
    row.render();
    row.$el.attr("data-id", run.id);
    this.$("tbody").append(row.$el);
},
```

对于标识符为 2126456911 的 run，生成的标记如下例所示：

```html
<tr data-id="2126456911">
    <td>04/09/2013</td>
    <td>0:22:39</td>
    <td>2.33 Miles</td>
    <td>240</td>
    <td>9:43</td>
</tr>
```

一旦确保页面中的标记能够引用回 Run 模型，我们就可以在该标记中利用点击事件处理程序的优势。当 Backbone.js 调用处理程序时，会传递一个事件对象。从该对象中，我们可以找到事件的目标。对于点击事件而言，目标就是用户点击的 HTML 元素。

```javascript
clicked: function (ev) {
    var $target = $(ev.target)
```

从前面的标记可以看出，表格行的大部分由表格单元格（`<td>` 元素）组成，因此表格单元格很可能是点击事件的目标。我们可以使用 jQuery 的 `parents()` 函数来查找作为点击目标父元素的表格行。

```javascript
clicked: function (ev) {
    var $target = $(ev.target);
    var id = $target.attr("data-id") || 
              $target.parents("[data-id]").attr("data-id");
}
```

找到父行后，我们提取 `data-id` 属性值。为了保险起见，我们还处理了用户以某种方式直接点击表格行本身而非单个表格单元格的情况。

获取属性值后，我们的视图就知道用户选择了哪个 run；现在它必须对这些信息做些什么。直接让 Summary 视图渲染该 run 的 Details 视图可能很诱人，但这种做法并不合适。Backbone.js 视图应该只负责自身及其包含的任何子视图。这种方法允许视图在各种上下文中安全地重用。例如，我们的 Summary 视图很可能用在 Details 视图甚至都不可用的上下文中。在这种情况下，尝试直接切换到 Details 视图充其量只会产生一个错误。

由于 Summary 视图本身无法响应用户点击表格行的操作，它应该遵循应用程序的层次结构，实际上将信息"沿指挥链向上传递"。Backbone.js 为此类通信提供了一个便捷的机制：自定义事件。Summary 视图不直接响应用户点击，而是触发自定义事件。其他部分可以监听此事件并做出适当响应。如果没有其他代码监听该事件，那么什么也不会发生，但至少 Summary 视图可以说它已经完成了工作。

以下是我们如何在视图中生成自定义事件：

```javascript
clicked: function (ev) {
    var $target = $(ev.target);
    var id = $target.attr("data-id") || 
              $target.parents("[data-id]").attr("data-id");
    this.trigger("select", id);
}
```

我们将事件命名为 `select`，表示用户已选择特定的 run，并将该 run 的标识符作为与事件关联的参数传递。至此，Summary 视图已经完成。

应该响应此自定义事件的组件是最初创建 Summary 视图的那个组件：我们的 app 路由器。我们首先需要监听该事件。可以在 `summary()` 方法中创建它之后立即执行。

```javascript
Running.Routers.App = Backbone.Router.extend({
    summary: function() {
        this.runs = new Running.Collections.Runs([], {
            authorizationToken: this.options.token
        });
        this.runs.fetch();
        this.summaryView = new Running.Views.Summary({
            collection: this.runs
        });
        $("body").html(this.summaryView.render().el);
        this.summaryView.on("select", this.selected, this);
    }
});
```

当用户从 Summary 视图中选择特定的 run 时，Backbone.js 会调用我们路由器的 `selected()` 方法，该方法会接收任何事件数据作为参数。在我们的例子中，事件数据是唯一标识符，因此它成为路由器方法的参数。

```javascript
Running.Routers.App = Backbone.Router.extend({
    selected: function(id) {
        this.navigate("runs/" + id, { trigger: true });
    }
})
```

如你所见，事件处理程序代码相当简单。它构造一个对应于 Details 视图的 URL（"runs/" + id），并将该 URL 传递给路由器自身的 `navigate()` 方法。该方法更新浏览器的导航历史。第二个参数（`{ trigger: true }`）告诉 Backbone.js 同时表现得好像用户确实导航到了该 URL。由于我们已经设置 `details()` 方法来响应形式为 runs/id 的 URL，Backbone.js 将调用 `details()`，我们的路由器将显示所选 run 的详细信息。

当用户查看 Details 视图时，我们还希望提供一个按钮，让他们可以轻松导航到 Summary 视图。与 Summary 视图一样，我们可以为按钮添加事件处理程序，并在用户点击时触发自定义事件。

```javascript
Running.Views.Details = Backbone.View.extend({
    events: {
        "click button": "clicked"
    },
    clicked: function () {
        this.trigger("summarize");
    }
})
```

当然，我们需要在路由器中监听该自定义事件。

```javascript
Running.Routers.App = Backbone.Router.extend({
    details: function(id) {
        // Set up the Details view
        // Code continues...
        this.detailsView.on("summarize", this.summarize, this);
    },
    summarize: function() {
        this.navigate("", { trigger: true });
    },
})
```

我们再次通过构造适当的 URL 并触发导航到该 URL 来响应用户。

你可能想知道为什么我们必须显式触发导航更改。这不应该默认发生吗？虽然这看起来合理，但在大多数情况下这并不合适。我们的应用程序足够简单，触发路由可以很好地工作。然而，更复杂的应用程序可能希望根据用户是在应用内执行操作还是直接导航到特定 URL 来采取不同的操作。最好有不同的代码来处理这两种情况。在第一种情况下，应用程序仍然希望更新浏览器的历史记录，但它不希望触发完整的导航操作。

### 第 4 步：微调应用程序

至此，我们的应用程序已经完全可用。我们的用户可以查看他们的摘要，为特定跑步的详细信息添加书签并分享，还可以使用浏览器的后退和前进按钮导航应用程序。然而，在可以称之为完成之前，我们还有最后一点收尾工作要做。应用程序的性能并非最佳，更重要的是，它存在内存泄漏问题，占用少量浏览器内存而从不释放。

最明显的问题在路由器的 `summary()` 方法中，这里重现如下：

```javascript
Running.Routers.App = Backbone.Router.extend({
    summary: function() {
        this.runs = new Running.Collections.Runs([],
            {authorizationToken: this.options.token});
        this.runs.fetch();
        this.summaryView = new Running.Views.Summary({
            collection: this.runs});
        $("body").html(this.summaryView.render().el);
        this.summaryView.on("select", this.selected, this);
    },
```

每次执行该方法时，它都会创建一个新的集合，获取该集合，并为该集合渲染一个 Summary 视图。显然，在方法第一次执行时我们必须经过这些步骤，但以后没有必要重复它们。如果用户选择特定的 run 然后返回摘要，集合及其视图都不会更改。让我们向该方法添加一个检查，以便仅在视图尚不存在时才执行这些步骤。

```javascript
summary: function() {
    if (!this.summaryView) {
        this.runs = new Running.Collections.Runs([],
            {authorizationToken: this.options.token});
        this.runs.fetch();
        this.summaryView = new Running.Views.Summary({
            collection: this.runs});
        this.summaryView.render();
        this.summaryView.on("select", this.selected, this);
    }
}
```



```javascript
$("body").html(this.summaryView.el);
},
```

我们也可以在 `details()` 方法中添加一个检查。当该方法执行且 Summary 视图存在时，我们可以使用 jQuery 的 `detach()` 函数将 Summary 视图的标记“搁置一边”。这样可以保留标记及其事件处理器，以便在用户返回摘要页面时能够快速重新插入到页面中。

```javascript
details: function(id) {
    if (this.summaryView) {
        this.summaryView.$el.detach();
    }
    this.run = new Running.Models.Run({},
        {authorizationToken: this.options.token});
    this.run.id = id;
    this.run.fetch();
    $("body").html(this.detailsView.render().el);
    this.detailsView.on("summarize", this.summarize, this);
},
```

这些更改使得在 Summary 视图之间切换变得更加高效。我们也可以为 Details 视图进行类似的更改。在 `details()` 方法中，如果 run 已经存在于集合中，我们就不必再次获取它。我们可以添加一个检查，如果 run 的数据已经可用，我们就无需执行 fetch 操作。

```javascript
details: function(id) {
    if (!this.runs || !(this.run = this.runs.get(id))) {
        this.run = new Running.Models.Run({},
            {authorizationToken: this.options.token});
        this.run.id = id;
        this.run.fetch();
    }
    if (this.summaryView) {
        this.summaryView.$el.detach();
    }
    this.detailsView = new Running.Views.Details({model: this.run});
    $("body").html(this.detailsView.render().el);
    this.detailsView.on("summarize", this.summarize, this);
},
```

在 `summary()` 方法中，我们不想像对待 Summary 视图那样简单地将 Details 视图搁置一边。这是因为如果用户开始查看所有可用的 run，可能会有数百个 Details 视图悬挂在内存中。相反，我们希望干净地删除 Details 视图。这能让浏览器知道它可以释放该视图所消耗的任何内存。

正如你在以下代码中看到的，我们将分三个步骤来完成：

- 1. 移除我们为 Details 视图添加的用于捕获 `summarize` 事件的事件处理器。
- 2. 调用视图的 `remove()` 方法，使其释放内部持有的任何内存。
- 3. 将 `this.detailsView` 设置为 `null`，以表明该视图不再存在。

```javascript
summary: function() {
  if (this.detailsView) {
    this.detailsView.off("summarize");
    this.detailsView.remove();
    this.detailsView = null;
  }
  if (this.summaryView) {
    this.runs = new Running.Collections.Runs([], {
      authorizationToken: this.options.token
    });
    this.runs.fetch(),
    this.summaryView = new Running.Views.Summary({
      collection: this.runs
    });
    this.summaryView.render();
    this.summaryView.on("select", this.selected, this);
  }
  $("body").html(this.summaryView.el);
},
```

完成这一更改后，我们的应用程序就开发完成了！你可以在本书的源代码中查看最终结果 (http://jsDataVis.a/source/)。

## 总结

在本章中，我们完成了一个数据驱动的 Web 应用程序。首先，我们看到了 Backbone.js 如何赋予我们灵活性，以便与不完全遵循常规约定的 REST API 进行交互。然后，我们使用 Backbone.js 路由器确保我们的单页应用程序表现得像一个完整的网站，从而让用户能够按照预期与之交互。

## 索引

### 符号

- `> (直接子代选择器)`, 160
- `$.each()` 工具函数, 289
- `$.getJSON()` 函数, 77, 248, 339
- `$.grep()` 函数, 55–56, 80
- `$.map()` 函数, 55–56, 80, 290
- `_` (下划线字符), 274

### A

- `<a>` 元素, 208
- activityId 属性, 336, 337
- "add" 事件, 335
- addEventListener 方法, 165
- Adobe Illustrator, 188
- `:after` 伪选择器, 160
- AJAX (异步 JavaScript 和 XML), 使用其检索数据, 75–87
    - 创建图表, 85–87
    - 第一层数据, 77–80
    - 处理响应, 80–81, 84–85
    - 第二层数据, 81–82
    - 源数据格式和结构, 76–77
- animate() 函数, 213
- animation 变量, 210
- 为迷你图 (sparklines) 添加注释, 101–105
    - 添加图表, 102–103
    - 添加主注释, 103–104
    - 概述, 101
    - 准备数据, 102
    - 准备 HTML 标记, 102
    - 提供额外信息, 105
- any() 函数, 292
- APIhub, 87
- API 存储库, 87
- app/ 文件夹, 299
- append() 方法, 226
- app.js 文件, 340
- 应用程序框架, 297
- apply() 函数, 190–191, 212, 278
- arc() 函数, 255, 259
- arguments 对象, 216
- 数组 (arrays)
    - 合并, 278–280
    - 按位置提取元素, 275–277
    - 在其中查找元素, 281–282
    - 生成, 282–283
    - 概述, 275
    - 移除无效数据值, 280–281
- 异步 JavaScript 和 XML。参见 AJAX (Asynchronous JavaScript and XML)
- attr() 函数, 226
- attrTween() 函数, 263, 264, 265
- authorization_token 对象, 328
- autoscale 选项, 27

### B

- Backbone.js 库, 297, 322, 323
    - 用户授权, 328–330
    - 集合 (collections)
        - 过滤, 335–336
        - 分页, 330–334
        - 支持集合之外的 run 模型, 342–344
    - 创建路由器, 340–342
    - 微调应用程序, 349–351
    - 历史记录功能, 341
    - 响应
        - 接受, 330
        - 解析, 336
        - 检索详情, 336–340
    - 视图 (views), 307–311
        - 允许用户更改, 345–349
        - 动态更新, 334–335
- 背景
    - 气泡图背景, 35–38
    - 热力图背景, 127
- background-color 属性, 153
- 柱状图 (bar charts), 6–15
    - 颜色, 13–14
    - 定义要显示的数据, 7–8
    - 用于持有数据的 `<div>` 元素, 7
    - 绘制, 8–9
    - 其中的虚拟 HTML 元素, 14–15
    - 水平轴, 固定, 10–11
    - 所需的 JavaScript, 6–7
    - 样式设置, 12–13
    - 垂直轴, 固定, 9–10
- `barWidth` 属性, 11
- `:before` 伪选择器, 160
- `bind()` 函数, 322
- Bostock, Mike, 253
- bower 工具, 301
- bower.json 文件, 299
- Brewer, Cynthia, 191
- 浏览器中的数据管理。参见 data management, in browser
- Bruls, Mark, 120
- 气泡图 (bubble charts), 34–41
    - 背景, 35–38
    - 颜色, 38–40
    - 定义要显示的数据, 34–35
    - 图例, 40–41
    - 绘制数据, 36–37
    - 何时使用, 34, 46
- `buildLabelAnimation()` 函数, 216
- bullets, 163

### C

- Chroma.js 库, 191
- `chroma.scale()` 函数, 191
- Chronoline.js 库, 使用其构建时间轴
    - 绘制时间轴, 150
    - 所需库, 148–149
    - 准备数据, 149–150
    - 为数据设置选项, 150–153
- `<circle>` 元素, 235, 236, 237, 243
- `cite` 元素, 156, 164, 165
- `classList` 接口, 165
- `className` 接口, 165, 309
- `click` 事件, 208, 305, 346
- `clickable` 选项, 206
- `clicked()` 方法, 346
- `clickNode` 标签变量, 144
- `clickNode` 事件, 137
- 响应迷你图上的点击, 110–115
- CloudFlare CDN, 49
- CodeKit, 175
- collection 属性, 337
- 集合 (collections)
    - 在其中查找元素, 290–291
    - 迭代工具, 289–290
    - 概述, 288–289
    - 重新排列, 292–293
    - 测试, 292
- `color()` 函数, 260
- 颜色
    - 在柱状图中, 13–14
    - 在气泡图中, 38–40
    - 在 SVG 中, 191–192
    - 在树状图中, 123–124
- `compact()` 函数, 280–281
- 复合图表, 105–109
- `composite` 选项, 106
- `concat()` 方法, 211
- 内容分发网络 (CDNs), 49
- 上下文地图, 197–201
- Continental 字体, 180
- 连续数据。参见 line charts
- `Control` 对象, 207
- 网站成本, 49
- `count` 参数, 331
- `count` 属性, 128
- `countby()` 函数, 293
- `_createButton()` 函数, 208
- Creative Commons 许可, 35
- C++ 库, 151
- `calculateNowPath()` 函数, 263, 264, 265
- `call()` 函数, 332
- `<canvas>` 接口, 141, 143
- 层叠样式表。参见 CSS (Cascading Style Sheets)
- CDNs (内容分发网络), 49
- "change" 事件, 335
- 图表。参见 bar charts; bubble charts; interactive charts; line charts; radar charts; scatter charts; sparklines; traditional chart types; tree maps
- Charts 视图, 322–324
- 复选框, 52
- CSS (层叠样式表)
    - 使用其修复时间轴问题, 159–160
    - 使用其设置地图字体样式, 184–185
    - 使用其设置 SVG 元素样式, 187–188
    - 图例中表格的样式, 193
    - 过渡, 165–166
- css() 函数, 57
- cx 属性, 238
- cy 属性, 238

### D

- d3.csv() 函数, 256
- d3.js 库
    - 适配传统图表类型
    - 向图表添加数据, 231
    - 回答用户问题, 231–232
    - 控制图表尺寸, 226–228
    - 为可视化创建舞台, 226
    - 绘制图表框架, 228–230
    - 概述, 224
    - 准备数据, 225
    - 设置网页, 225–226
- 创建力导向网络图
    - 向图表添加力导向, 240–242
    - 添加交互性, 242–245
    - 为可视化创建舞台, 235
    - 绘制图表的边, 237–238
    - 绘制图表的节点, 235–237
    - 概述, 232
    - 定位元素, 238–239
    - 准备数据, 233–234
    - 设置页面, 234–235
- 创建可缩放地图, 245–249
- 创建独特的可视化
    - 添加交互性, 262–267
    - 区域着色, 259–262
    - 创建比例尺, 254–256
    - 为可视化创建舞台, 253
    - 绘制可视化, 258–259
    - 概述, 252–253
    - 准备数据, 253
    - 检索数据, 256–258
    - 设置页面, 253
- 概述, 223–224
- 官方网站, 224
- d3.min() 函数, 228
- d3.nest() 运算符, 257, 258
- d3.svg.arc() 函数, 255
- 仪表盘, 将迷你图作为仪表盘, 115–117
- d3.data() 函数, 236
- 浏览器中的数据管理, 269–270
    - 数组
        - 合并, 278–280
        - 按位置提取元素, 275–277
        - 在其中查找元素, 281–282
        - 生成, 282–283
        - 概述, 275
        - 移除无效值, 280–281
    - 集合
        - 在其中查找元素, 290–291
        - 迭代工具, 289–290
        - 概述, 288–289
        - 重新排列, 292–293
        - 测试, 292
    - 增强对象
        - 清理对象子集, 285–286
    - 键和值, 283–285
        - 概述, 283
    - 更新属性, 286–288
        - 概述, 269–270
    - 使用函数式编程
        - 评估性能, 273–274
        - 修复性能问题, 274–275
        - 实现斐波那契算法, 273
        - 概述, 270–271
        - 从命令式方法开始, 271–272
- data- 前缀, 99
- data 属性, 24, 329, 330
- 数据驱动的 Web 应用程序。参见 web applications, data-driven
- Data.gov 网站, 87
- data-id 属性, 346, 347
- dataset 对象, 129



date ranges, 156
DAY_IN_MILLISECONDS variable, 152
`<dd>` function, 158
decimal point, dropping, 29
`defaultPixelsPerValue` option, 94
`defaults()` function, 286–288
`defer()` function, 322
deferred object, 79, 80, 81, 83, 86
description list (`<dl>`), 157, 163, 166, 319
`details()` method, 341, 348, 350
details variable, 146
Details view, 317–318
`difference()` function, 279
direct descendant selector (` > `), 160
`disableTooltips` option, 103
`display` property, 54, 72, 111, 164
`display:none` property, 163
`<dl>` element, 157, 163, 166, 319
`done()` function, 80, 82
`draw()` method, Float object
`draw()`
- bubble charts, 36
- line charts, 16
- pie charts, 23, 24
- radar charts, 44
- scatter charts, 26–27
`drawMap()` function, 323
Dream, Tim, 139
`<dt>` function, 158
- dummy data set, use with line charts, 18–19
- dummy HTML elements, in bar charts, 14–15
`duration` property, 211
`.dx` function, 257
`.dy` function, 257

### E

`.each()` function, 57, 67, 70, 83, 85, 309
easing function, 166
`el` property, 313
`em` units, 54, 161
`enableTagOptions` parameter, 99
`enter()` function, 237, 238
`ev.data.node.id` property, 137
events property, 345
`every()` function, 292
`excanvas.min.js` library, 6, 7, 49
`exit()` function, 238
`.extend()` function, 62, 93, 97–98, 329

### F

`fail()` method, 80
`fetch()` method, 332, 333, 334, 336, 337, 338, 339
`fetchGps()` method, 334
`fetchMore()` function, 332, 333
`fib()` function, 271, 273, 274, 275
Fibonacci numbers, 271, 273, 278
`fill` attribute, 192
`fillColor` parameter, 93
`filter()` function, 290, 291
`filter` function parameter, 35
`filter` option, 38
`find()` function, 144, 290
`findWhere()` function, 291
`first()` function, 276
`flatten()` function, 281
`float` property, 69
Float library, 49–50. See also interactive charts
- creating static graphs, 51
- and FloatData, 84–85
- installing in Yeoman application, 301
- and legends, 53
`plot()` function, 55, 58–59, 61–62, 63, 68–69, 71
- and plothover events, 71–74
- selection plug-in, 60–64
- and zooming in on charts, 60
Float object, 16, 23, 24, 26–27, 36, 44
Float2 library, 6. See also bar charts, bubble charts, line charts, pie charts
- including in web pages, 6–7
- setting up the `<div>` element, 7
- working around bugs, 14–15
Floatr. `draw()` function, 8, 15
fonts
- for maps, 180–186
    - adding legend, 185–186
    - combining multiple currencies into single map, 182–183
    - displaying single country, 181
    - including in page, 180–181
    - varying countries based on data, 183–185
- used by TimelineJS, 175–177
force layout tool, 240
force object, 240, 241
"ForceAtlas2, A Graph Layout Algorithm for Handy Network Visualization" (Jacomy and Venturini), 135
- forceAtlas2 plug-in, 135
- force-directed network graphs, 135–136
    - adding force direction to, 239–242
    - adding interactivity, 242–245
    - creating stage for visualization, 235
    - drawing edges, 237–238
    - drawing nodes, 235–237
    - overview, 232
    - positioning elements, 238–239
    - preparing data, 233–234
    - setting up page, 234–235
`forEach()` function, 158, 193, 195
format parameter, 78
from property, 62
functional programming, Authorization/data management using
- evaluating performance, 273–274
- fixing performance problem, 274–275
- implementing Fibonacci algorithm, 273
- overview, 270–271
- starting with imperative approach, 271–272

### G

`<g>` (group) element, 227, 229, 253
GeoJSON, 247
`get()` method, 150
`getData()` function, 116
`.getJSON()` function, 77, 78, 79, 81
Ghory, Imran, 120
Google Maps, 197
gps property, 323, 339
graphs. See network graphs
gravity parameter, 135
`.grep()` function, 74, 84, 144
grid lines, removing from line charts, 18
grid option, 23, 38, 69, 70, 71
group (`<g>`) element, 227, 229, 253
GROUP BY operation, 257
`groupby()` function, 292, 293
grunt command, 300
Gruntfile.js file, 299

### H

`handleClick` function, 263
heat maps, 125–130
- background image, 127
- defining data to display, 127
- drawing, 129
- formatting data, 128–129
- HTML to hold, 128
- JavaScript required, 126
- overview, 125
- z-index property, adjusting, 130
height property, 166
height variable, 226–227
hierarchy variable, 258
history feature, Backbone.js, 341
horizontal axis
- in bar charts, fixing, 10–11
- in scatter charts, clarifying, 29–30
horizontalLines property, 18, 23
hoverable property, 71
HTML
- dummy elements, in bar charts, 14–15
- embedding SVG markup within, 189
- preparing for building timelines, 154
- semantic, creating timeline in, 155–157
HTML canvas feature, 6, 49
HTML5 Word Cloud project, 139
Hubble's law, 224
Huizing, Kees, 120
`humanize()` function, 320

### I

id attribute, 58, 77, 80, 92, 188, 309
`<iframe>` element, 111, 169–170
`indexOf()` function, 195, 281–282
individual list item, 155
information dashboards, sparklines as, 115–117
`initial()` function, 277
`initialize()` method, 214, 309, 318, 323, 329, 337, 338
`<input>` element, 52, 53, 57
interactive charts, 47–88
- legends in, 53–54
- retrieving data using AJAX, 75–87
    - creating chart, 85–87
    - first level of data, 77–80
    - processing response, 80–81, 84–85
    - second level of data, 81–82
    - source data format and structure, 76–77
- selecting chart content, 48–59
    - adding controls, 57–58
    - data structure for interaction, 54–55
    - determining data based on interaction state, 55–56
    - `<div>` element to hold chart, 50
    - drawing chart, 51–52
    - JavaScript required, 49–50
    - preparing data, 50–51
    - responding to interaction controls, 58–59
- tracking data values, 65–75
    - `<div>` element to hold chart, 66–67
    - drawing chart, 68–71
    - implementing interaction, 71–75
    - preparing data, 67–68
- zooming, 59–65
    - drawing chart, 60–61
    - enabling interaction, 63–64
    - preparing data to support interaction, 61–62
    - preparing page, 60
    - preparing to accept interaction events, 62–63
`interpolatePathForNonRoot()` function, 263–264
`interpolatePathForRoot()` function, 263–264
`intersection()` function, 279
`invert()` function, 285
`isGpsActivity()` method, 339, 344
iteration utilities, 289–290

## J

Jacomy, Mathieu, 135
JavaScript
- building timelines with
    - adding interactivity, 163–167
    - adding styles, 161–163
    - creating timeline in semantic HTML, 155–157
    - fixing timeline problems with CSS, 159–160
    - including supporting content, 157–159
    - overview, 153–154
    - preparing HTML, 154
    - starting JavaScript execution, 154
    - using jQuery features, 159
- for creating basic bar chart, 6–7
- for selecting chart content, 49–50
JavaScript Object Notation (JSON), 283
jQuery, 49. See also sparklines
- building timelines using, 159
- using with TimelineJS, 170
- Yeoman and, 301
JSON (JavaScript Object Notation), 283
JSONP (JSON with padding), 78, 79
JST tool, 311

### K

`.key` property, 257
`keys()` function, 283–284

### L

`<label>` element, 52
Label object, 214, 217
label property, 24, 43, 137
labeling
- line charts, 20–21
- maps
    - building label animation, 216–218
    - creating labels for stops, 214–216
    - incorporating label animation, 218–220
- pie charts, 24–25
- scatter charts, 28–29
language patterns. See word clouds
`last()` function, 276
`lastIndexOf()` method, 282
`:last-of-type` selector, 160
L.control object, 209
L.DomUtil.create() method, 208
leaflet-bar class, 208
Leaflet-based maps, 201–222
- adding animation control, 207–210
- adding routes to, 205–206
- adding titles, 221–222
- animating routes, 211–213
- building label animation, 216–218
- creating labels for stops, _bootom, 214–216
- drawing base map, 203–205
- incorporating label animation, 218–220
- overview, 201
- preparing animation, 210–211
- preparing data, 201–202
- setting up web page and libraries, 202–203
leaflet-control-animate class, 208
leaflet-control-title class, 221
leaflet-label class, 215, 220
left position, 162
legends
- adding to maps, 185–186, 193–194
- in bubble charts, 40–41
- in interactive charts, 53–54
LESS CSS preprocessor, 175
`<li>` element, 155, 160, 161, 164, 165
line charts, 15–21
- defining data to display, 15–16
- dummy data set use with, 18–19
- graphing multiple data sets, 17
- graphing one data set, 16–17
- labeling, 20–21
    - vs. pie charts, 21–22
    - readability of, 17–18
    - when to use, 15, 46
`<line>` element, 237, 239, 243
lineColor parameter, 93, 98
`listenTo()` function, 309
lists, ordered, 155
list-style-type property, 159
local variables, 57
location property, 198

### M

`.map()` function, 26, 84, 86, 102–103, 106, 110, 141, 150, 190, 205, 290
Map view, 322–324
map-based visualization
- for context, 197–201
- Leaflet-based maps, 201–222
    - adding animation control, 207–210
    - adding routes to map, 205–206
    - adding title, 221–222
    - animating routes, 211–213
    - building label animation, 216–218
    - creating labels for stops, 214–216
    - drawing base map, 203–205
    - incorporating label animation, 218–220
    - overview, 201
    - preparing animation, 210–211
    - preparing data, 201–202
    - setting up web page and libraries, 202–203
- map fonts, 180–186
    - adding legend, 185–186
    - combining multiple countries into single map, 182–183
    - displaying single country, 181
    - including in page, 180–181
    - varying countries based on data, 183–185
- overview, 179–180
- scalable map, 245–249
- Scalable Vector Graphics (SVGs)
    - adding interactivity, 194–197
    - adding legend, 193–194
    - collecting data, 190–191
    - colors, 191–192
    - creating SVG map, 188
    - embedding map in page, 189
    - overview, 186–188
MapReduce, 290
maps, 35. See also heat maps; map-based visualization; tree maps
CASSANDRA-15428 stuck here. Continuing anyway.ation, 135–136
    - adding force direction to, 239–242
    - adding interactivity, 242–245
    - creating stage for visualization, 235
    - drawing edges, 237–238
    - drawing nodes, 235–237
    - overview, 232
    - positioning elements, 238–239
    - preparing data, 233–234
    - setting up page, 234–235
`forEach()` function, 158, 193, 195
format parameter, 78
from property, 62
functional programming, Authorization/data management using
- evaluating performance, 273–274
- fixing performance problem, 274–275
- implementing Fibonacci algorithm, 273
- overview, 270–271
- starting with imperative approach, 271–272

### G

`<g>` (group) element, 227, 229, 253
GeoJSON, 247
`get()` method, 150
`getData()` function, 116
`.getJSON()` function, 77, 78, 79, 81
Ghory, Imran, 120
Google Maps, 197
gps property, 323, 339
graphs. See network graphs
gravity parameter, 135
`.grep()` function, 74, 84, 144
grid lines, removing from line charts, 18
grid option, 23, 38, 69, 70操作, 257
`groupby()` function, 292, 293
grunt command, 300
Gruntfile.js file, 299

### H

`handleClick` function, 263
heat maps, 125–130
- background image, 127
- defining data to display, 127
- drawing, 129
- formatting data, 128–129
- HTML to hold, 128
- JavaScript required, 126
- overview, 125
- z-index property, adjusting, 130
height property, 166
height variable, 226–227
hierarchy variable, 258
history feature, Backbone.js, 341
horizontal axis
- in bar charts, fixing, 10–11
- in scatter charts, clarifying, 29–30
horizontalLines property, 18, 23
hoverable property, 71
HTML
- dummy elements, in bar charts, 14–15
- embedding SVG markup within, 189
- preparing for building timelines, 154
- semantic, creating timeline in, 155–157
HTML canvas feature, 6, 49
HTML5 Word Cloud project, 139
Hubble's law, 224
Huizing, Kees, 120
`humanize()` function, 320

### I

id attribute, 58, 77, 80, 92, 188, 309
`<iframe>` element, 111, 169–170
`indexOf()` function, 195, 281–282
individual list item, 155
information dashboards, sparklines as, 115–117
`initial()` function, 277
`initialize()` method, 214, 309, 318, 323, 329, 337, 338
`<input>` element, 52, 53, 57
interactive charts, 47–88
- legends in, 53–54
- retrieving data using AJAX, 75–87
    - creating chart, 85–87
    - first level of data, 77–80
    - processing response, 80–81, 84–85
    - second level of data, 81–82
    - source data format and structure, 76–77
- selecting chart content, 48–59
    - adding controls, 57–58
    - data structure for interaction, 54–55
    - determining data based on interaction state, 55–56
    - `<div>` element to hold chart, 50
    - drawing chart, 51–52
    - JavaScript required, 49–50
    - preparing data, 50–51
    - responding to interaction controls, 58–59
- tracking data values, 65–75
    - `<div>` element to hold chart, 66–67
    - drawing chart, 68–71
    - implementing interaction, 71–75
    - preparing data, 67–68
- zooming, 59–65
    - drawing chart, 60–61
    - enabling interaction, 63–64
    - preparing data to support interaction, 61–62
    - preparing page, 60
    - preparing to accept interaction events, 62–63
`interpolatePathForNonRoot()` function, 263–264
`interpolatePathForRoot()` function, 263–264
`intersection()` function, 279
`invert()` function, 285
`isGpsActivity()` method, 339, 344
iteration utilities, 289–290

## J

Jacomy, Mathieu, 135
JavaScript
- building timelines with
    - adding interactivity, 163–167
    - adding styles, 161–163
    - creating timeline in semantic HTML, 155–157
    - fixing timeline problems with CSS, 159–160
    - including supporting content, 157–159
    - overview, 153–154
    - preparing HTML, 154
    - starting JavaScript execution, 154
    - using jQuery features, 159
- for creating basic bar chart, 6–7
- for selecting chart content, 49–50
JavaScript Object Notation (JSON), 283
jQuery, 49. See also sparklines
- building timelines using, 159
- using with TimelineJS, 170
- Yeoman and, 301
JSON (JavaScript Object Notation), 283
JSONP (JSON with padding), 78, 79
JST tool, 311

### K

`.key` property, 257
`keys()` function, 283–284

### L

`<label>` element, 52
Label object, 214, 217
label property, 24, 43, 137
labeling
- line charts, 20–21
- maps
    - building label animation, 216–218
    - creating labels for stops, 214–216
    - incorporating label animation, 218–220
- pie charts, 24–25
- scatter charts, 28–29
language patterns. See word clouds
`last()` function, 276
`lastIndexOf()` method, 282
`:last-of-type` selector, 160
L.control object, 209
L.DomUtil.create() method, 208
leaflet-bar class, 208
Leaflet-based maps, 201–222
- adding animation control, 207 –210
- adding routes to, 205–206
- adding titles, 221–222
- animating routes, 211–213
- building label animation, 216–218
- creating labels for stops, 214–216
- drawing base map, 203–205
- incorporating label animation, 218–220
- overview, 201
- preparing animation, 210–211
- preparing data, 201–202
- setting up web page and libraries, 202–203
leaflet-control-animate class, 208
leaflet-control-title class, 221
leaflet-label class, 232, 220
left position, 162
legends
- adding to maps, 185–186, 193–194
- in bubble charts, 40–41
- in interactive charts, 53–54
LESS CSS preprocessor, 175
`<li>` element, 155, 160, 161, 164, 165
line charts, 15–21
- defining data to display, 15–16
- dummy data set use with, 18–19
- graphing multiple data sets, 17
- graphing one data set, 16–17
- labeling, 20–21
    - vs. pie charts, 21–22
    - readability of, 17–18
    - when to use, 15, 46
`<line>` element, 237, 239, 243
lineColor parameter, 93, 98
`listenTo()` function, 309
lists, ordered, 155
list-style-type property, 159
local variables, 57
location property, 198

### M

`.map()` function, 26, 84, 86, 102–103, 106, 110, 141, 150, 190, 205, 290
Map view, 322–324
map-based visualization
- for context, 197–201
- Leaflet-based maps, 201–222
    - adding animation control, 207–210
    - adding routes to map, 205–206
    - adding title, 221–222
    - animating routes, 211–213
    - building label animation, 216–218
    - creating labels for stops, 214–216
    - drawing base map, 203–205
    - incorporating label animation, 218–220
    - overview, 201
    - preparing animation, 210–211
    - preparing data, 201–202
    - setting up web page and libraries, 202–203
- map fonts, 180–186
    - adding legend, 185–186
    - combining multiple countries into single map, 182–183
    - displaying single country, 181
    - including in page, 180–181
    - varying countries based on data, 183–185
- overview, 179–180
- scalable map, 245–249
- Scalable Vector Graphics (SVGs)
    - adding interactivity, 194–197
    - adding legend, 193–194
    - collecting data, 190–191
    - colors, 191–192
    - creating SVG map, 188
    - embedding map in page, 189
    - overview, 186188
MapReduce, 290
maps, 35. See also heat maps; map-based visualization; tree maps
Math.max() function, 190, 212
max property, 129
max-height property, 163, 164, 166
maxSpotColor option, 94, 102
maxZoom option, 204
`memoize()` function, 274–275
Mercator projection, 35
metrics property, 338
metricSummary property, 320
`min()` function, 292
minSpotColor option, 94, 102
MM.Map object, 199
- mode option, 63
`.Models` property, 304
Modest Maps library, 197–200
Moment.js library, 301, 314
mouse, tracking position of, 108



- mousedown 事件, 208
- mouseout 事件, 72, 73, 104
- mouseovers, 31
- -moz-moz- 前缀, 166
- 多个数据集，在折线图上绘制, 17

## N

- navigate() 方法, 348
- 导航插件, 60
- 网络图, 130–138。*另见* 力导向网络图
  - 添加交互性, 137–138
  - 添加节点, 132–133
  - 自动化布局, 134–136
  - 使用边连接节点, 133–134
  - 所需库, 130–131
  - 准备数据, 131
  - 何时使用, 130
- new Date() 函数, 247
- Node.js 平台, 298
- node_modules/ 文件夹, 299
- nodeName 属性, 144
- 节点，在网络图中
  - 添加, 132–133
  - 使用边连接, 133–134
- 不换行空格 (&nbsp;), 104
- normalRangeMin 选项, 94

## O

- obj2Html() 方法, 320, 321
- object() 函数, 284
- offset 字段, 216
- offset 参数, 331
- `<ol>` 元素, 155
- omit() 函数, 286
- .on() 函数, 62, 241
- onAdd() 方法, 207–208
- opacity 属性, 220
- OpenStreetMap, 35, 200
- options 属性, 214
- options 对象, 207, 343
- options 参数, 329
- options 变量, 63
- 有序列表, 155
- overflow 属性, 163

## P

- *package.json* 文件, 299
- padding, 40
- padding-left 属性, 162
- pairs() 函数, 284
- parents() 函数, 346
- parse() 函数, 330, 332
- `<path>` 元素, 188, 189, 192, 195, 247, 248, 259, 262
- pause() 函数, 213
- pick() 函数, 285–286, 329
- pickColor 函数, 123
- 饼图, 21–25
  - 定义要显示的数据, 23
  - 绘制, 23–24
  - 标注, 24–25
  - 与折线图对比, 21–22
  - 标题, 24–25
  - 何时使用, 22, 46
- 像素 (px) 单位, 161
- plot 扩展, 51
- plot() 函数, 55, 58–59, 61–62, 63, 68–69, 71
- plothover 事件, 72
- plotObj.draw() 函数, 58–59
- plotObj.setupGrid() 函数, 58–59
- plotselected 事件, 62
- pluck() 函数, 291
- pointOffset() 函数, 72
- polyline() 函数, 204, 205, 206
- position 属性, 72, 128
- position: relative 样式, 142
- prefix 参数, 78
- ProgrammableWeb, 87
- 属性视图 (Properties view), 318–321
- 纯库 (pure libraries), 297
- px (像素) 单位, 161

## Q

- qTip2 库, 148
- querySelectorAll() 函数, 195

## R

- r 属性, 238
- 雷达图, 41–45
  - 创建, 44–45
  - 定义要显示的数据, 42–44
  - 何时使用, 41–42, 46
- `range()` 函数, 282–283
- `ranges` 参数, 62
- Raphaël 库, 120, 148
- 折线图的可读性, 17–18
- 实时数据, 115–117
- `<rect>` 元素, 231
- `reduce()` 方法, 290, 320
- `reject()` 函数, 291
- `relatedTarget` 属性, 73
- 关系。见 网络图
- `remove()` 方法, 351
- `remove` 选项, 333
- `render()` 方法, 309, 310, 314, 318, 321, 322, 323, 338
- `renderRun()` 方法, 310, 335, 346
- `reset()` 方法, 209
- `resolve()` 方法, 82
- `rest()` 函数, 277
- 使用 AJAX 获取数据, 75–87
  - 创建图表, 85–87
  - 第一级数据, 77–80
  - 处理响应, 80–81, 84–85
  - 第二级数据, 81–82
  - 源数据格式和结构, 76–77
- `routes` (路线)
  - 添加到地图, 205–206
  - 动画效果, 211–213
- `routes` 属性, 340–341
- `run.js` 文件, 303
- `run.spec.js` 文件, 303

## S

- 同源策略, 78
- save 选项, 301
- 可伸缩地图，创建
  - 添加交互性, 250–252
  - 绘制地图, 248
  - 地图数据，检索, 247–288
  - 地图投影, 246
  - 概述, 245
  - 绘制数据, 248–249
  - 准备数据, 245–246
  - 检索数据, 248
  - 设置页面, 246
  - SVG 容器，初始化, 247
- 可伸缩矢量图形 (SVGs)
  - 添加交互性, 194–197
  - 添加图例, 193–194
  - 收集数据, 190–191
  - 颜色, 191–192
  - 创建 SVG 地图, 188
  - 在页面中嵌入地图, 189
  - 概述, 186–188
- `scale` 对象, 254
- `scalingRatio` 参数, 135
- 散点图, 25–33
  - 调整图表轴, 27–28
  - 回答用户问题, 30–33
  - 明确 x 轴, 29–30
  - 定义要显示的数据, 26
  - 格式化数据, 26
  - 标注, 28–29
  - 绘制数据, 26–27
  - 副标题, 29
  - 标题, 29
  - 何时使用, 25–33, 46
- 搜索排名, 155
- `selected` 类, 244
- `selected()` 方法, 348
- 选择图表内容
  - 添加控件, 57–58
  - 用于交互的数据结构, 54–55
  - 根据交互状态确定数据, 55–56
  - 用于承载图表的 `<div>` 元素, 50
  - 绘制图表, 51–52
  - 所需 JavaScript, 49–50
  - 准备数据, 50–51
  - 响应交互控件, 58–59
- `selection` 选项, 63
- selection 插件, 60
- `selection.enter()` 函数, 237
- 语义化 HTML，在其中创建时间线, 155–157
- `series` 选项, 68
- `setInterval()` 函数, 116
- `setTimeout()` 函数, 116
- `settings` 对象, 329
- `s.graph.nodes()` 函数, 137, 138
- 阴影，在树状图中, 122–125
- `shallow` 参数, 281
- `shift()` 方法, 219
- `show` 属性, 56, 58, 70
- `showLabels` 属性, 23
- `shuffle()` 函数, 293
- Sigma 库, 130。另见 网络图
- Silver Comet 的时间表, 201–202
- 简洁性的重要性, 5–6
- 单页应用程序 (SPAs), 340
- Sketch 应用程序, 188
- slice() 方法, 216, 218
- slideDown() 函数, 113
- slideUp() 函数, 113
- slowDown 参数, 135
- .some() 方法, 134, 145
- sortby() 函数, 292
- sortedIndex() 函数, 282
- source 属性, 138, 243
- Southerner 的时间表, 201–202
- SPAs。见 单页应用程序 (SPAs)
- 不换行空格 (&nbsp;), 104
- <span> 元素, 54, 57
  - 与语义化标记对比, 155
  - 与地图字体配合使用, 181, 182
- sparkline() 函数, 94–95, 97, 99, 100
- sparklineClick 事件, 111
- sparklineColor 属性, 99
- sparklineRegionChange 事件, 103–104, 108, 109
- 微型图 (sparklines)
  - 调整以匹配 Tufte 的定义, 93
  - 添加注释, 101–105
    - 添加图表, 102–103
    - 添加主要注释, 103–104
    - 概述, 101
    - 准备数据, 102
    - 准备 HTML 标记, 102
    - 提供额外信息, 105
  - 使用微型图绘制多个变量, 94–101
    - 为特定图表创建唯一样式, 99–101
    - 图表的默认样式, 96–97
    - 绘制图表, 95–96
    - 为特殊类修改默认样式, 97–99
    - 概述, 94
    - 准备 HTML 标记, 94–95
  - 响应点击事件, 110–115
  - 使用微型图创建复合图表, 105–109
    - 绘制复合图表
      - 添加注释, 107–108
      - 添加收盘价图表, 106–107
      - 绘制交易量图表, 106
      - 概述, 105–106
      - 以图表形式显示详情, 108–109
    - HTML 标记, 91–92
    - 作为信息仪表盘, 115–117
    - 所需 JavaScript, 91
    - 起源, 90
    - 响应点击事件
      - 添加图表, 110
      - 动画效果, 114–115
      - 处理点击事件, 111–112
      - 改善过渡效果, 112–114
      - 概述, 110
    - 提示框 (tool tips) 与微型图, 101–105
    - 实时更新图表
      - 概述, 115
      - 检索数据, 116
      - 更新可视化效果, 116–117
  - sparklines 属性, 103
  - spotColor 属性, 94
  - 绘制, 92
- s.refresh() 函数, 138
- Stack Overflow, 140
- Stamen Design, 35, 197, 199, 200
- Stately 字体, 180
- storyjs_embed.js 包装器, 172
- 样式，与时间线配合使用, 161–163
- 副标题，用于散点图, 29
- summary() 方法, 341, 347, 349, 350
- summaryRow.ejs 模板, 312
- SVGs。见 可伸缩矢量图形 (SVGs)
- <svg> 元素, 226, 227, 235
- sync() 方法, 328, 331, 344

## T

- <table> 元素, 193, 312
- 表格，与微型图配合使用, 94–101
- 标签云。见 词云
- tagName 属性, 308, 309, 310, 319
- tagOptionsPrefix 参数, 99
- 标签 (tags), 140
- tags 数组, 145
- target 属性, 138, 164, 243
- `<tbody>` 元素, 312, 346
- `template` 属性, 308, 309
- `test/` 文件夹, 299
- 文本，在柱状图中, 15
- `this.collection` 参数, 309
- `tick` 事件, 240
- `tickDecimals` 属性, 10, 29
- `tickFormatter()` 函数, 20, 30, 70
- `ticks` 属性, 11
- `<time>` 元素, 156, 161
- `timeline.css` 样式表, 174–175
- TimelineJS 组件
  - 调整时间线样式, 174–177
  - 创建默认时间线, 172–174
  - 概述, 167
  - 准备数据, 170–172
  - 预览标准组件, 168–170
  - 所需组件, 170
- 时间线
  - 使用 JavaScript 构建
    - 添加交互性, 163–167
    - 添加样式, 161–163
    - 在语义化 HTML 中创建时间线, 155–157
    - 使用 CSS 修复时间线问题, 159–160
    - 包含支撑内容, 157–159
    - 概述, 153–154
    - 准备 HTML, 154
    - 启动 JavaScript 执行, 154
    - 使用 jQuery 特性, 159
  - 使用库构建
    - 绘制时间线, 150
    - 所需库, 148–149
    - 准备数据, 149–150
    - 为数据设置 Chronoline.js 选项, 150–153
    - 概述, 147–148
  - 使用 Web 组件
    - 调整时间线样式, 174–177
    - 创建默认时间线, 172–174
    - 概述, 167
    - 准备数据, 170–172
    - 预览标准组件, 168–170
    - 所需组件, 170
- `title` 属性, 113
- `titleize()` 函数, 320
- 标题
  - 用于折线图, 20
  - 用于饼图, 24–25
  - 用于雷达图, 45
  - 用于散点图, 29
- `to` 属性, 62
- TodoMVC, 297
- `toJSON()` 方法, 314, 321
- 提示框 (tool tips), 31, 101–105
- `top` 位置, 162
- `<tr>` 元素, 311
- 追踪数据值, 65–75
  - 用于承载图表的 `<div>` 元素, 66–67
  - 绘制图表, 68–71
  - 实现交互, 71–75
  - 准备数据, 67–68
- 追踪鼠标位置, 108
- 传统图表类型，使用 D3.js 适配
  - 向图表添加数据, 231
  - 回答用户问题, 231–232
  - 控制图表尺寸, 226–228
  - 为可视化创建舞台 (stage), 226
  - 绘制图表框架, 228–230
  - 概述, 224
  - 设置网页, 225–226
- `transition` 属性, 166
- 过渡 (transitions)
  - 动画效果, 113–114
  - CSS, 165–166
- 透明度, 106
- 树状图, 120–125
  - 绘制, 121–122
  - 所需库, 120–121
  - 概述, 120
  - 准备数据, 121
  - 阴影处理, 122–125
- `TreeMap.draw()` 函数, 124
- 趋势, 21
- `({ trigger: true })` 参数, 348
- Tufte, Edward, 90, 93
- `type` 属性, 171



 # U

- 下划线字符（`_`），274
- Underscore.js 库，270
  - 数组
    - 合并，278–280
    - 按位置提取元素，275–277
    - 在数组中查找元素，281–282
    - 生成，282–283
    - 概述，275
    - 移除无效数据值，280–281
  - 集合
    - 在集合中查找元素，290–291
    - 迭代工具，289–290
    - 概述，288–289
    - 重新排列，292–293
    - 测试，292
  - 增强对象
    - 清理对象子集，285–286
  - 键和值，283–285
  - 概述，283
  - 更新属性，286–288
  - 使用其记忆化 JavaScript 函数，274–275
- `Underscore.string` 库，301，319，320
- `union()` 函数，278
- `uniq()` 函数，279，282
- `update()` 方法，238
- `url()` 方法，339

## V

- `validate()` 方法，335，336
- `values()` 函数，284
- `.values` 属性，258
- van Wijk, Jarke J.，120
- 变量
  - 绘制多个，94–101
  - 局部，57
- Venturini, Tommaso，135
- 纵轴
  - 扩展折线图中的范围，18
  - 固定在柱状图中，9–10
- `verticalLines` 属性，18，23
- *The Visual Display of Quantitative Information*（Tufte），90
- 可视化。参见 D3.js 库；基于地图的可视化
- `VMM.Timeline` 构造函数，173
- volume 属性，106

## W

- 数据驱动的 Web 应用程序
  - 添加独特的依赖，301–302
  - 授权用户，328–330
  - 集合
    - 定义，306–307
    - 过滤，335–336
    - 分页，330–334
    - 支持集合外部的运行模型，342–344
  - 创建 Backbone.js 路由器，340–342
  - 定义新项目，298–300
  - 微调应用，349–351
  - 安装开发工具，298
  - 模型
    - 定义应用的，303–304
    - 实现，304–306
  - 概述，295–296
  - 响应
    - 接受，330
    - 解析，330
  - 检索详情，336–340
  - 选择应用库，297
  - 视图
    - 额外的，定义 317
    - 允许用户更改，345–349
    - 图表视图，322–324
    - 详情视图，317–318
    - 动态更新，334–335
    - 主视图，307–314
    - 地图视图，322–324
    - 属性视图，318–321
- `-webkit-` 前缀，166
- `.when()` 函数，84
- `where()` 函数，291
- `width` 变量，226–227
- Wied, Patrick，125
- Wikimedia Commons，188
- `wind` 属性，38
- `window.onload` 事件，8
- `wins2` 数组，13
- `without` 方法，281
- WolframAlpha，111
- 词云，138–145
  - 添加交互性，143–146
  - 创建，142
  - 所需库，139–140
  - 所需标记，141–142
  - 概述，138–139
  - 准备数据，140–141
- wordcloud2 库，139。另见词云
- WordFreq JavaScript 库，140
- WorldGrayCanvas 集合，204

## X

- `.x` 函数，257
- x 轴。参见横轴
- xaxis 对象，62，68

## Y

- `.y` 函数，257
- y 轴。参见纵轴
- yaxis 对象，62，69
- Yeoman 应用，298–301
  - 定义应用的集合，306–307
  - 定义应用的主视图，307–311
  - 定义主视图模板，311–314
  - 定义应用的模型，303–304
  - 实现模型，304–306
  - 优化主视图，314–316

## Z

- z-index，72，130，173
- `zip()` 函数，279
- 缩放图表，59 INTERNAL_ERROR 59–65
  - 绘制图表，60–61
  - 启用交互，63–64
  - 准备数据以支持交互，61–62
  - 准备页面，60
  - 准备接受交互事件，62–63
- 缩放地图，203–204

## 更新

访问 http://nostarch.com/datavisualization/ 获取更新、勘误及其他信息。

更多实用书籍来自

## ELOQUENT JAVASCRIPT, 2ND EDITION

A Modern Introduction to Programming

著者 MARIJN HAVERBEKE

2014 年 12 月，472 页，$39.95
ISBN 978-1-59327-584-6

## THE BOOK OF CSS3, 2ND EDITION

A Developer's Guide to the Future of Web Design

著者 PETER GASSTON

2014 年 11 月，304 页，$34.95
ISBN 978-1-59327-580-8

## THE MODERN WEB

Multi-Device Web Development with HTML5, CSS3, and JavaScript

著者 PETER GASSTON

2013 年 4 月，264 页，$34.95
ISBN 978-1-59327-487-0

## STATISTICS DONE WRONG

The Woefully Complete Guide

著者 ALEX REINHART

2015 年 3 月，176 页，$24.95
ISBN 978-1-59327-620-1

## THE PRINCIPLES OF OBJECT-ORIENTED JAVASCRIPT

著者 NICHOLAS C. ZAKAS

2014 年 2 月，120 页，$24.95
ISBN 978-1-59327-540-2

## THE ART OF R PROGRAMMING

A Tour of Statistical Software Design

著者 NORMAN MATLOFF

2011 年 10 月，400 页，$39.95
ISBN 978-1-59327-384-2

电话：
800.420.7240 或
415.863.9900

邮箱：
SALES@NOSTARCH.COM

网站：
WWW.NOSTARCH.COM
