

**终极指南：使用Python逐步掌握数据科学**

**真实世界案例，附可下载代码示例！**

**DANEYAL ANIS**

## 目录

引言

- 1. 入门准备
- 2. 案例一：网络爬虫
- 3. 案例二：图像处理
- 4. 案例三：不同文件类型处理
- 5. 案例四：发送与接收电子邮件
- 6. 案例五：用于语音分析的动态时间规整
- 7. 案例六：时间序列分析与预测
- 8. 案例七：欺诈分析
- 9. 案例八：处理地理空间数据
- 10. 案例九：创建推荐系统

后记

- 11. 发表你的评论
- 12. 网站与免费礼物（代码下载）！
- 13. 参考文献

文本与代码版权 © 2021 Daneyal Anis

保留所有权利。

未经出版商明确书面许可，不得以任何形式或任何方式（电子、机械、磁性、摄影，包括影印、录制，或通过任何信息存储或检索系统或其他方式）复制或传播本书的任何部分。对于使用本书所含信息所造成的任何损害，出版商不承担任何责任。尽管在准备本书时已采取一切预防措施，但出版商和作者对任何错误或遗漏不承担责任。

出版者：Daneyal Anis

出版日期：2021年11月

语言：英语

本书献给所有在艰难时期坚持不懈、心怀梦想的人们

## 引言

欢迎并祝贺你继续你的机器学习和数据科学之旅！机器学习的世界在不断演变，但其美妙之处在于，它在日常生活中的应用方式有一些非常共通的模式。我们一次又一次地看到这些用例和模式的出现——从智能网络爬虫和自动化，到高级时间序列分析和欺诈检测。

本系列的[第一本畅销书](http://mybook.to/MachineLearningPython)《终极指南：使用Python逐步掌握机器学习》通过包含设置Python的分步说明、介绍基本语法、数据结构和数据清理，帮助你开启旅程。然后，它将带你通过一个真实案例，从零开始创建一个机器学习预测模型！作为额外的好处，它附带了你可以自己运行和实验的代码示例！如果你不熟悉Python的基本概念、如何设置它，并且希望了解像Numpy、Seaborn和Scikit-learn这样的基础Python库，那么这本书就是为你准备的！要购买这本书，请点击此链接跳转到你当地的亚马逊网站：[http://mybook.to/MachineLearningPython](http://mybook.to/MachineLearningPython)。

本系列的[第二本畅销书](http://mybook.to/DeepLearningPython)《终极指南：使用Python逐步掌握深度学习》深入探讨了深度学习和神经网络的概念。它进一步区分了机器学习模型和深度学习模型，并作为额外内容，向你展示了如何在云端大规模部署和优化你的模型。它深入探讨了线性回归和逻辑回归分析等概念，并直观地展示了决策树、支持向量机（SVM）和其他模型优化算法的工作原理。它揭开了神经网络概念的神秘面纱，包括卷积神经网络和循环神经网络（CNN和RNN），以及流行的高级Python库，如TensorFlow、Keras、PyTorch等等！要购买这本书，请点击此链接跳转到你当地的亚马逊网站：[http://mybook.to/DeepLearningPython](http://mybook.to/DeepLearningPython)。

如果你还没有，我强烈建议你购买本系列的前两本书，因为它们通过实践练习带你从基础概念走向高级概念。由于本系列的前几本书已经涵盖了入门设置和基础概念，我们将在本书中不再赘述。

本书的目标是涵盖最常见的机器学习和数据科学用例，并提供你可以自己执行的代码示例。完成本书及其中包含的练习后，你将准备好运用人工智能的力量解决现实世界的问题。

准备好开始了吗？让我们直接开始吧！

## 入门准备

Python网站上有详细的说明，介绍如何在你的机器上安装Python——无论是Windows、Mac OS还是Linux，可以在[Python网站的入门部分](https://www.python.org/)找到。

我建议你通读一下，因为里面有很多对初学者有用的信息和链接。然而，单独安装Python本身并不是很有用或用户友好。最好将Python与IDE（集成开发环境）一起安装——因为IDE附带了执行和调试代码所需的工具和开发环境。

为此，我建议从[Anaconda发行版](https://www.anaconda.com/)开始。它是一个开源工具，安装了行业标准的IDE和我们将在本书中更详细描述的基础Python库。当你点击上面的链接时，它会带你到一个页面，下载并安装适合你操作系统的软件包，例如Windows、macOS或Linux。

我们将使用[Jupyter Notebook](https://jupyter.org/)作为本书的开发环境——Jupyter是Anaconda发行版的一部分，将与Python一起安装在你的机器上。

Jupyter是一个强大的基于Web的开发环境，我们将在本书中使用它来执行代码，我已经将本书中使用的所有源代码以‘.ipnyb’ Jupyter文件的形式发布在我的网站上。

Anaconda安装到你的机器后，从菜单中启动Anaconda Navigator。参考下面的截图：

打开后，你应该会看到以下Anaconda Navigator仪表板，其中包含所有可用的工具：

通过点击该应用程序图标下的‘Launch’按钮来启动Jupyter Notebook。执行此操作后，以下Web浏览器窗口将打开：

点击右上角的‘New’和‘Python 3’。执行此操作后，一个新的浏览器窗口将打开，你的新项目和Python环境已准备就绪，可以执行。你可以通过点击屏幕顶部的‘Untitled’（如下图高亮所示）将项目重命名为‘My First Python Project’。

完成了吗？好的，你准备好开始了！

## 案例一：网络爬虫

互联网是一个庞大的数据源，但并非所有网站都通过API调用或可下载的.csv文件轻松提供这些数据。为了能够访问和处理这些数据，你需要一种能够从网站上“抓取”数据的方法。这就是Python的威力所在。

它附带了一个名为BeautifulSoup的强大库，允许你解析任何网页并提取数据以供使用。让我们从头到尾介绍一个例子。

从网页中端到端提取数据的主要步骤包括：

- 1. 使用url向网站发起http或https调用，就像你在浏览器中做的那样
- 2. 网站以html形式返回页面
- 3. 由于html代码通常嵌套在开始和结束标签中：<html> </html>，你需要使用像BeautifulSoup这样的Python解析器，它允许你将这些信息组织成一个树状结构，你可以轻松遍历并访问你感兴趣的特定细节。你也可以使用这种方法来解析xml数据

第一步是安装我们需要的Python库。启动你的Anaconda提示符并运行以下命令来安装你需要的库：

```
pip install requests
pip install html5lib
```

`pip install bs4`

我将在下面的Python代码中使用这些库时，逐一解释它们（注意：本章及后续章节中使用的所有Python代码和数据均可从我的网站下载——下载说明位于本书末尾）。

与此同时，一旦你完成这些库的安装，你应该会在Anaconda提示符中看到如下确认信息：

```
Successfully installed bs-4
```

现在我们已准备好执行Python代码，开始探索吧！

Python库`requests`通过发起GET请求，将我们想要解析的网页下载为HTML格式。

```
import requests
```

在本例中，我们将使用 https://daneyalauthor.com/ 网页

```
page = requests.get("https://daneyalauthor.com")
```

供参考，该页面如下所示：

![](img/9bd103cedd7c150d9077d85acfaae6b7_17_0.png)

我们首先检查数据是否成功接收。状态码200表示GET调用成功。

```
page.status_code
```

运行上述代码行时，我们得到输出为‘200’，因此调用成功，如下图所示：

![](img/9bd103cedd7c150d9077d85acfaae6b7_18_0.png)

现在让我们看看通过GET调用代码获得了哪些HTML代码内容。

```
page.content
```

以下是获得的输出：

![](img/9bd103cedd7c150d9077d85acfaae6b7_18_1.png)

内容真不少！我们需要以结构化的方式解析它。这就是BeautifulSoup库的用武之地，它内置了HTML解析器！Python是不是很棒？

```
from bs4 import BeautifulSoup
```

```
soup = BeautifulSoup(page.content, 'html.parser')
```

现在让我们看看BeautifulSoup如何“美化”输出并使其格式清晰。

```
print(soup.prettify())
```

运行上述代码行时，我们得到以下输出：

![](img/9bd103cedd7c150d9077d85acfaae6b7_19_0.png)

好多了！现在开始解析。我们可以通过遍历HTML代码中的嵌套标签来遍历HTML代码。

这是通过使用`children`特性实现的，因为所有嵌套的HTML标签都是父标签的子元素。我们可以将数据组织为Python列表数据结构，这在[本系列第一本畅销书《使用Python的机器学习终极分步指南》](https://example.com)中有解释。

```
list(soup.children)
```

运行上述代码行时，我们得到以下输出：

```
In [7]: #Much better! Now on to the parsing. We can now traverse the HTML code by going through the nest tags in the HTML code.
#That's accomplished by using the 'children' feature as all nest HTML tags are children of the parent tag
#We can organize the data as a Python list data structure
#(explained in the first book in the series called: Ultimate Step by Step Guide to Machine Learning Using Python)

In [8]: list(soup.children)
Out[8]: ['html',
 '\n',
 '[if IE 7]>\n<html class="ie ie7" lang="en-US">\n<![endif]',
 '\n',
 '[if IE 8]>\n<html class="ie ie8" lang="en-US">\n<![endif]',
 '\n',
 '[if !(IE 7) | !(IE 8)  ]><!',
 '\n',
 '<html class="tcb" lang="en-US">',
 '<!--<![endif]-->',
 '<head>',
 '<meta charset="utf-8"/>',
 '<meta content="width=device-width, initial-scale=1.0" name="viewport"/>',
 '<script>(function(html){html.className = html.className.replace(/\bno-js\b/,\'js\')})(document.documentElement);</script>',
 '<title>Daneyal Author Home Page</title>',
 '<link href="//fonts.googleapis.com" rel="dns-prefetch"/>',
 '<link href="//s.w.org" rel="dns-prefetch"/>',
 '<link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>',
 '<link href="https://daneyalauthor.com/feed/" rel="alternate" title="Daneyal Author Home Page » Feed" type="application/r...'
```

现在让我们通过运行以下代码行来找出列表中有哪些不同类型的HTML元素：
**[type(item) for item in list(soup.children)]**

```
In [9]: #Now let's find out what different type of HTML elements we have in our list
[type(item) for item in list(soup.children)]
Out[9]: [bs4.element.Doctype,
 bs4.element.NavigableString,
 bs4.element.Comment,
 bs4.element.NavigableString,
 bs4.element.Comment,
 bs4.element.NavigableString,
 bs4.element.Comment,
 bs4.element.NavigableString,
 bs4.element.Tag,
 bs4.element.NavigableString]
```

很好！我们有以下HTML对象类型：

1.  Doctype对象，顾名思义，包含关于此HTML文档类型的信息
2.  NavigableString，即HTML文档中的文本
3.  Tag，代表文档中的嵌套标签
4.  Comment，代表网页上的注释

在本例中，我们将重点关注Tag对象——即上面列表中的第8项（如果我们从0开始计数）。
**html = list(soup.children)[8]**
让我们使用BeautifulSoup库中的`children`特性，看看Tag对象中包含哪些嵌套标签。
**list(html.children)**

![](img/9bd103cedd7c150d9077d85acfaae6b7_21_0.png)

现在假设我们有兴趣找出HTML代码中`<title>`标签的内容。为此，我们使用`find_all`函数，它将找到特定HTML标签的所有实例。
**soup.find_all('title')**
运行这行代码时，看起来HTML中只有一个‘title’标签实例：

```
In [12]: #Now suppose we are interested in finding what is in the <title> tag of the HTML code. For that we use the find_all function
#which will find all instances of a specific HTML tag
soup.find_all('title')
Out[12]: [<title>Daneyal Author Home Page</title>]
```

让我们也查找一下这个网页中使用的层叠样式表（CSS），因为它有助于页面布局、颜色和字体。通常，我们会看到CSS嵌入在HTML的p标签中。因此，让我们使用返回列表数据结构的`select`方法。

```
soup.select("div p")
```

```
In [13]: #Let's also look for Cascading Style Sheets (CSS) use in this web page as that helps with the page layout, colors and fonts
#Typically we will see CSS embedded in the p tags in HTML. So let's use the select method that returns a list data structure
soup.select("div p")
Out[13]: [<p data-css="tve-u-1640e1d43db"><strong>Ultimate Step by Step Guide To</strong></p>,
<p>Predictive modeling concepts explained in simple terms for beginners</p>,
<p>Copyright 2020 Daneyal Anis - <a class="tve-froala fr-basic" data-css="tve-u-1705659c993" href="https://www.daneyalauthor.com/copyright" style="outline: none;">Disclaimer</a></p>]
```

上述代码返回了所有使用CSS样式表的实例，这些样式表嵌入在p标签中——如上面HTML代码片段中的‘data-css’部分所示。
如果你还记得本章前面 https://daneyalauthor.com 网页的图片，页面上还有一个标签为“Join & Get the Bonus Code Samples”的按钮。如果你好奇那个按钮触发了什么操作，可以运行以下代码行：

```
soup.find_all('button')
```

```
In [32]: #Let's find where does the button on the page takes us
soup.find_all('button')
Out[32]: [<button class="" style="" type="submit">Subscribe Now</button>]
```

从上面的快照可以看出，该按钮触发了一个订阅操作，允许用户注册我的邮件列表，同时获取书中分享的奖励代码示例！这不是很棒吗？

现在让我们使用一个不同的例子，从HTML中提取一个表格并将其组织为Python中的Panda数据框。这些数据结构在[本系列第一本畅销书《使用Python的机器学习终极分步指南》](https://example.com)中有详细解释，因此如果你还没有阅读过，我强烈建议你回顾一下。

为此，让我们使用维基百科上的奥斯卡获奖电影列表。

```
import pandas as pd
url = 'https://en.wikipedia.org/wiki/List_of_Academy_Award-winning_films'
dfs = pd.read_html(url)
print(len(dfs))
```

在上面的代码片段中，我们导入了`pandas`库，它允许我们创建Panda数据框。然后我们使用`read_html`函数读取维基页面的URL，并打印结果。供参考，如果你访问上面引用的维基页面URL，你将看到一个奥斯卡获奖电影的HTML表格，如下所示：| 电影 | 年份 | 获奖 | 提名 |
| :--- | :--- | :--- | :--- |
| 游牧人生 | 2020/21 | 3 | 6 |
| 爸爸 | 2020/21 | 2 | 6 |
| 朱迪与黑弥撒 | 2020/21 | 2 | 6 |
| 米纳里 | 2020/21 | 1 | 6 |
| 曼克 | 2020/21 | 2 | 10 |
| 音乐之声 | 2020/21 | 2 | 6 |
| 雷尼的黑人底色 | 2020/21 | 2 | 5 |
| 前程似锦的年轻女人 | 2020/21 | 1 | 5 |
| 信条 | 2020/21 | 1 | 2 |
| 心灵奇旅 | 2020/21 | 2 | 3 |
| 酩酊大醉 | 2020/21 | 1 | 2 |
| 我的章鱼老师 | 2020/21 | 1 | 1 |
| 科莱特 | 2020/21 | 1 | 1 |
| 如果有事发生，我爱你 | 2020/21 | 1 | 1 |
| 两个遥远的陌生人 | 2020/21 | 1 | 1 |

当我们执行上述代码行时，得到以下结果：

```python
### 现在让我们用一个不同的例子，从HTML中提取一个表格并在Python中组织成Panda数据框
### 为此，让我们使用维基百科上的奥斯卡获奖电影列表
import pandas as pd

url = 'https://en.wikipedia.org/wiki/List_of_Academy_Award-winning_films'
dfs = pd.read_html(url)

print(len(dfs))
```

```
2
```

这意味着维基百科页面上有两个表格。让我们看看第一个表格的输出

```python
df = dfs[0]
print(df)
```

注意我们使用了数据框数组中的[0]来获取第一个表格。当我们执行上述代码行时，得到以下结果：

```python
### 这意味着维基百科页面上有两个表格。让我们看看第一个表格的输出
df = dfs[0]
print(df)
```

| | 电影 | 年份 | 获奖 | \ |
|---|---|---|---|---|
| 0 | 游牧人生 | 2020/21 | 3 | |
| 1 | 爸爸 | 2020/21 | 2 | |
| 2 | 朱迪与黑弥撒 | 2020/21 | 2 | |
| 3 | 米纳里 | 2020/21 | 1 | |
| 4 | 曼克 | 2020/21 | 2 | |
| ... | ... | ... | ... | |
| 1327 | 扬基·杜德利老鼠 | 1943 | 1 | |
| 1328 | 小鹿斑比 | 1946 | 2 | |
| 1329 | 昨日、今日、明日 (Ieri, oggi, dom... | 1964 | 1 | |
| 1330 | 你不能带走它 | 1938 | 2 | |
| 1331 | 希腊人佐巴 (Alexis Zorbas) | 1964 | 3 | |

[1332 行 x 4 列]

我们也可以通过使用表格中的列名来访问单个列：

```python
print(df['Film'])
print(df['Year'])
print(df['Awards'])
```

当我们执行上述代码行时，得到以下结果：

```python
### 我们也可以通过这种方式访问单个列：
print(df['Film'])
print(df['Year'])
print(df['Awards'])
```

```
0 游牧人生
1 爸爸
2 朱迪与黑弥撒
3 米纳里
4 曼克
...
1327 扬基·杜德利老鼠
1328 小鹿斑比
1329 昨日、今日、明日 (Ieri, oggi, dom...
1330 你不能带走它
1331 希腊人佐巴 (Alexis Zorbas)
Name: Film, Length: 1332, dtype: object

0 2020/21
1 2020/21
2 2020/21
3 2020/21
4 2020/21
...
1327 1943
1328 1946
1329 1964
1330 1938
1331 1964
Name: Year, Length: 1332, dtype: object

0 3
1 2
2 2
3 1
4 2
..
1327 1
1328 2
1329 1
1330 2
1331 3
Name: Awards, Length: 1332, dtype: object
```

现在，假设我们只对电影名称和年份感兴趣，不想要表格的其余部分。我们可以创建一个数据框的子集，只包含这两列：

```python
df2 = df[['Film','Year']]
print(df2)
```

```python
### 假设我们只对电影名称和年份感兴趣
df2 = df[['Film','Year']]
print(df2)
```

```
Film  Year
0              游牧人生  2020/21
1              爸爸  2020/21
2  朱迪与黑弥撒  2020/21
3                  米纳里  2020/21
4                   曼克  2020/21
...                   ...     ...
1327  扬基·杜德利老鼠      1943
1328            小鹿斑比      1946
1329  昨日、今日、明日 (Ieri, oggi, dom...      1964
1330      你不能带走它      1938
1331  希腊人佐巴 (Alexis Zorbas)      1964

[1332 行 x 2 列]
```

现在数据已经很好地组织在Panda数据框中，让我们使用'to_excel'函数将其导出到Excel以进行进一步分析。

```python
df2.to_excel('movies.xlsx')
```

```python
### 现在数据已经很好地组织在Panda数据框中，让我们使用'to_excel'函数将其导出到Excel以进行进一步分析
df2.to_excel('movies.xlsx')
```

你现在应该能在你的Python代码所在的文件夹中看到名为'movies.xlsx'的Excel文件。

![](img/9bd103cedd7c150d9077d85acfaae6b7_28_0.png)

就是这样！这就是你如何从HTML网页中抓取数据并将其访问到Python中的方法。

## 用例 2 – 图像处理

图像处理是数据科学中一个非常流行的用例——从简单的应用，如为你的Instagram照片应用图像滤镜，到更复杂的用例，如通过应用模式识别进行癌细胞分析。

正如本系列中第二畅销书《使用Python的终极分步深度学习指南》中详细描述的那样，卷积神经网络（CNN）广泛应用于图像数据。其名称源于每一层中矩阵之间实现的卷积。它本质上是一种数学运算，将每张图像转换为一个矩阵，以便可以根据当前目的进行处理和操作。

幸运的是，Python自带了几个内置的强大图像处理库，我们将在下面更详细地说明这个概念。

我们将从pyplot和scikit-image库开始，这是一个开源的Python库，与Numpy数组配合良好。

```python
import matplotlib.pyplot as plt
%matplotlib inline
```

我们从scikit-image库导入示例图像和滤镜。可用的完整测试图像列表可在此URL查看：

[https://scikit-image.org/docs/dev/api/skimage.data.html](https://scikit-image.org/docs/dev/api/skimage.data.html)

```python
from skimage import data,filters
```

我们使用库中的棋盘测试图像并以灰度打印它

```python
image = data.checkerboard()
```

```python
### 我们将从scikit-image库开始，这是一个开源的Python库，与Numpy数组配合良好。
import matplotlib.pyplot as plt
%matplotlib inline

### 我们从scikit-image库导入示例图像和滤镜
### 可用的完整测试图像列表可在此URL查看
### https://scikit-image.org/docs/dev/api/skimage.data.html
from skimage import data,filters

### 我们使用库中的棋盘测试图像并以灰度打印它
image = data.checkerboard()
plt.imshow(image, cmap='gray')
```

```
Out[11]: <matplotlib.image.AxesImage at 0x288a88ba68>
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_31_0.png)

现在让我们在这个图像上应用一些滤镜。完整的滤镜列表可在此URL查看：
[https://scikit-image.org/docs/stable/api/skimage.filters.html](https://scikit-image.org/docs/stable/api/skimage.filters.html)
我们将首先使用'Sato'图像滤镜，它为图像应用模糊效果。

```python
edges = filters.sato(image)
plt.imshow(edges, cmap='gray')
```

```python
### 现在让我们在这个图像上应用一些滤镜
### 完整的滤镜列表可在此URL查看
### https://scikit-image.org/docs/stable/api/skimage.filters.html
### 我们将首先使用'Sato'图像滤镜，它为图像应用管状效果
edges = filters.sato(image)
plt.imshow(edges, cmap='gray')
```

```
Out[15]: <matplotlib.image.AxesImage at 0x288a89e4b88>
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_32_0.png)

然后我们将使用'Scharr'图像滤镜，它查找图像的边缘强度。

```python
edges = filters.scharr(image)
plt.imshow(edges, cmap='gray')
```

```python
### 然后我们将使用'Scharr'图像滤镜，它查找图像的边缘强度
edges = filters.scharr(image)
plt.imshow(edges, cmap='gray')
```

```
Out[16]: <matplotlib.image.AxesImage at 0x288a8a496c8>
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_32_1.png)

现在让我们使用Numpy，正如本系列第一本书中介绍的，它是Python的基础库之一。Numpy将图像转换为数组数据结构以进行各种操作。我们仍将使用scikit-image库来加载和显示图像。

```python
import numpy as np
image = data.coffee()
plt.imshow(image, cmap='gray')
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_33_0.png)

```python
type(image)
```

让我们将这个图像转换为Numpy数组：

```
np.ndarray
```

现在让我们遮罩这个图像：

```python
mask = image < 85
image[mask]=256
plt.imshow(image, cmap='gray')
```

在 [24] 中：type(image)
#让我们将这张图像转换为一个 Numpy 数组
np.ndarray

#现在让我们为这张图像创建一个掩膜
mask = image < 85
image[mask]=256
plt.imshow(image, cmap='gray')

Out[24]: <matplotlib.image.AxesImage at 0x288a9e9a308>

![](img/9bd103cedd7c150d9077d85acfaae6b7_34_0.png)

正如本系列第一本书中所介绍的，Scipy 是一个用于数学和科学计算的基础 Python 库。它与 Numpy 数据结构配合良好，并内置了图像处理库，作为 `scipy.ndimage` 子模块的一部分。

详细文档可通过此 URL 获取：[https://docs.scipy.org/doc/scipy/reference/tutorial/ndimage.html#correlation-and-convolution](https://docs.scipy.org/doc/scipy/reference/tutorial/ndimage.html#correlation-and-convolution)

让我们看看它的实际应用：

```
from scipy import ndimage
image = data.chelsea()
原始图像：
plt.imshow(image)
```

#正如本系列第一本书中所介绍的，Scipy 是一个用于数学和科学
#计算的基础 Python 库。它与 Numpy 数据结构配合良好，并内置了图像处理库，作为
#scipy.ndimage 子模块的一部分。
#详细文档可通过此 URL 获取：
#https://docs.scipy.org/doc/scipy/reference/tutorial/ndimage.html#correlation-and-convolution

#让我们看看它的实际应用

from scipy import ndimage

image = data.chelsea()

#原始图像
plt.imshow(image)

![](img/9bd103cedd7c150d9077d85acfaae6b7_35_0.png)

现在让我们对这张猫的图像应用一个轻微的高斯滤波器使其变得模糊。高斯滤波器的细节及其工作原理包含在本系列的第二本书中，您也可以通过以下 URL 参考有关可用滤波器类型的额外文档：
https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.gaussian_filter.html

```
blurred_image = ndimage.gaussian_filter(image, sigma=3)
plt.imshow(blurred_image)
```

In [34]:
#现在让我们对这张猫的图像应用一个轻微的高斯滤波器使其变得模糊
#高斯滤波器的细节及其工作原理包含在本系列的第二本书中，您也可以通过以下 URL 参考
#有关可用滤波器类型的额外文档：
#https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.gaussian_filter.html

blurred_image = ndimage.gaussian_filter(image, sigma=3)
plt.imshow(blurred_image)

Out[34]: <matplotlib.image.AxesImage at 0x288aa368788>

![](img/9bd103cedd7c150d9077d85acfaae6b7_36_0.png)

现在，让我们通过增加高斯滤波器的 sigma 值使其更加模糊：
**very_blurred_image = ndimage.gaussian_filter(image, sigma=5)**
**plt.imshow(very_blurred_image)**

```
In [35]:
#现在，让我们通过增加高斯滤波器的 sigma 值使其非常模糊
very_blurred_image = ndimage.gaussian_filter(image, sigma=5)
plt.imshow(very_blurred_image)

Out[35]: <matplotlib.image.AxesImage at 0x288aa8b6688>
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_36_1.png)

Python 中还有更多用于图像处理的高级库，它们需要额外的设置和安装步骤。讨论这些库超出了本书的范围，但欢迎您参考以下链接获取更多详情，如果您想尝试它们：

- 1) PIL (Python Imaging Library) - 这个库适用于额外的卷积函数、颜色格式化和滤波器：
https://pillow.readthedocs.io/en/stable/
- 2) OpenCV (Open-Source Computer Vision Library) - 这个库用于需要大量计算能力的计算机视觉应用。该库使用 C/C++ 构建并带有 Python 封装，因此处理速度更快：
https://github.com/abidrahmank/OpenCV2-Python-Tutorials

好了！现在你已经掌握了足够的知识，可以在 Python 中处理图像和应用滤波器了！

## 用例 3 - 不同文件类型的处理

数据科学家经常处理不同的文件类型，以在数据准备好进行分析之前提取和处理数据。知道如何处理不同的文件类型是你工具箱中的一项重要技能。在本章中，我们将介绍 Python 处理不同文件类型的方法，以及如何将这些数据组织到内置的 Python 数据结构中。让我们开始吧！

Python 可以处理以下文件类型：

- 逗号分隔值 (CSV)
- XLSX (Excel)
- 纯文本 (txt)
- JSON
- XML
- HTML
- PDF (Adobe)
- DOCX (Microsoft Word)
- 图像
- MP3
- MP4
- ZIP

Python 还有不同的文件处理模式：

| 模式 | 描述 |
| :--- | :--- |
| 'r' | 这是默认的读取模式。 |
| 'w' | 这是写入模式。如果文件已存在，它将写入该文件；如果不存在，它将使用提供的名称创建一个新文件。 |
| 'x' | 这是创建新文件的模式，如果文件已存在，它将给出失败消息。 |
| 'a' | 这是添加/追加到现有文件的模式。如果文件不存在，它将创建一个新文件。 |
| 't' | 默认情况下，Python 假定它是一个文本文件。 |
| 'b' | 切换到此模式以二进制模式处理文件。 |
| '+' | 这是更新模式 - 因此文件以读写模式打开。 |

让我们首先从读取 CSV 文件并将其信息存储到 Panda 数据框开始。在这个例子中，我们将在 Python 代码所在的同一文件夹中创建一个 .csv 文件，以便于处理。

让我们首先读取一个包含奥斯卡获奖电影的逗号分隔值的 CSV 文件。文件如下所示：

![](img/9bd103cedd7c150d9077d85acfaae6b7_41_0.png)

我们将把 csv 文件的内容导入到 Pandas 数据框中：

```
import pandas as pd
df_csv = pd.read_csv('csvtest.csv')
```

现在让我们在数据框中显示此文件的内容：

```
display(df_csv)
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_41_1.png)

我们可以对 Excel 文件执行相同的操作。我们的示例 Excel 文件如下所示：

![](img/9bd103cedd7c150d9077d85acfaae6b7_42_0.png)

但是，由于 Excel 可以有多个工作表，我们必须指定工作表名称：

```
df_xls = pd.read_excel('exceltest.xlsx', sheet_name='xlstest')
显示 Excel 文件的内容：
display(df_xls)
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_43_0.png)

现在我们已经将数据很好地组织在 Pandas 数据框中，我们可以像处理数据结构一样处理它。我们可以访问列：
print(df_xls.columns.ravel())

![](img/9bd103cedd7c150d9077d85acfaae6b7_43_1.png)

我们可以通过使用 .tolist() 函数来访问特定列的内容。在下面的例子中，我们列出了 Excel 文件中的所有电影名称：
print(df_xls['Film'].tolist())

```
In [10]: #我们也可以通过使用 .tolist() 函数来访问特定列的内容。在下面的例子中，我们列出了
#Excel 文件中的所有电影名称
print(df_xls['Film'].tolist())

['7 Faces of Dr. Lao', '7th Heaven', '8 Mile', '12 Years a Slave', '20 Feet from Stardom', '20,000 Leagues Under the Sea', '1917', '2001: A Space Odyssey', 'A Fantastic Woman', 'A Force in Readiness', 'A Girl in the River: The Price of Forgiveness', 'A Herb Alpert and the Tijuana Brass Double Feature']
```

您甚至可以将 Excel 文件内容转换为其他格式，如 csv 和 json。首先，我们以 JSON 格式显示结果：
print('Print Excel as JSON:', df_xls.to_json(orient='records'))

```
In [13]: #您甚至可以将 Excel 文件内容转换为其他格式，如 csv 和 json。首先我们以 JSON 格式显示结果
print('Print Excel as JSON:', df_xls.to_json(orient='records'))

Print Excel as JSON: [{"Film":"7 Faces of Dr. Lao","Year":1964,"Awards":"0 (1)","Nominations":1},{"Film":"7th Heaven","Year":"1927/28","Awards":3,"Nominations":5},{"Film":"8 Mile","Year":2002,"Awards":1,"Nominations":1},{"Film":"12 Years a Slave","Year":2013,"Awards":3,"Nominations":9},{"Film":"20 Feet from Stardom","Year":2013,"Awards":1,"Nominations":1},{"Film":"20,000 Leagues Under the Sea","Year":1954,"Awards":2,"Nominations":3},{"Film":"1917","Year":2019,"Awards":3,"Nominations":10},{"Film":"2001: A Space Odyssey","Year":1968,"Awards":1,"Nominations":4},{"Film":"A Fantastic Woman","Year":2017,"Awards":1,"Nominations":1},{"Film":"A Force in Readiness","Year":1961,"Awards":"0 (1)","Nominations":0},{"Film":"A Girl in the River: The Price of Forgiveness","Year":2015,"Awards":1,"Nominations":1},{"Film":"A Herb Alpert and the Tijuana Brass Double Feature","Year":1966,"Awards":1,"Nominations":1}]
```

然后我们以 CSV 格式显示结果：
print('Print Excel as CSV', df_xls.to_csv(index=False))

```
In [14]: #然后我们以 CSV 格式显示结果
print('Print Excel as CSV', df_xls.to_csv(index=False))

Print Excel as CSV Film,Year,Awards,Nominations
7 Faces of Dr. Lao,1964,0 (1),1
7th Heaven,1927/28,3,5
8 Mile,2002,1,1
12 Years a Slave,2013,3,9
20 Feet from Stardom,2013,1,1
"20,000 Leagues Under the Sea",1954,2,3
1917,2019,3,10
2001: A Space Odyssey,1968,1,4
A Fantastic Woman,2017,1,1
A Force in Readiness,1961,0 (1),0
A Girl in the River: The Price of Forgiveness,2015,1,1
A Herb Alpert and the Tijuana Brass Double Feature,1966,1,1
```

要读取 json 文件，就像读取 excel 和 csv 文件一样，您可以使用 Pandas 的 read_json 函数。为此，我们使用来自以下网址的 JSON 文件示例：
https://json.org/example.html
我们的 JSON 文件示例如下所示：

## 用例 4 – 发送和接收电子邮件

Python 使得发送和接收电子邮件变得轻而易举。为此，你只需要两个强大的库：`smtplib` 和 `imap`。你可能会问，为什么想用编程语言来收发电子邮件呢？这是为了自动化向邮件列表群发邮件这一单调的活动，同时使用自定义模板。它还能让你解析不同的收件箱，查找关键信息。Python 让这一切成为可能！

在深入 Python 代码之前，我们先解释一下什么是 SMTP。它代表简单邮件传输协议。它创建于 1982 年，至今仍被 Gmail、Yahoo Mail 等全球主要电子邮件提供商使用。简单来说，它是邮件服务器之间相互通信以发送和接收电子邮件所使用的语言。明白了吗？我们继续。

Python 库 `smtplib` 使用 SMTP 协议，并内置了发送电子邮件的函数。

首先，我们导入将要使用的库。注意，我们也导入了 BeautifulSoup 库，因为稍后我们将用它来解析电子邮件的 HTML 内容。你还会注意到我们导入了 MIME 标准——这将允许我们以二进制、ASCII、HTML 等不同格式发送电子邮件。

```python
import smtplib
from email import encoders
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from bs4 import BeautifulSoup as bs
```

现在，让我们定义参数，如电子邮件地址、密码、邮件主题、发送和接收电子邮件地址——这样我们就可以根据需要输入所需的值。请记住，这些值只是占位符，你可以插入自己的凭据来发送电子邮件。但请注意，我不建议硬编码你的凭据，因为如果你分享代码，你的账户可能会被泄露。此外，在提供收件人电子邮件时，你可以输入多个电子邮件地址，甚至是一个可以从文件中读取的电子邮件列表（请参阅前面关于如何将 Excel 或 CSV 文件作为 Python 数据结构读入的章节）。

首先设置凭据——即我们的电子邮件和密码：

```python
EMAIL = "myemail@test.com"
PASSWORD = "mypassword"
```

然后我们指定发件人和收件人的电子邮件地址：

```python
FROM = "sender@test.com"
TO = "receiver@test.com"
```

最后，我们设置电子邮件的主题：

```python
SUBJECT = "Subject of my email"
```

要处理 XML 文件，我们使用 ElementTree 库。我们将使用 `parse` 函数来处理从以下网址获取的 xmltest 示例：
https://docs.python.org/3/library/xml.etree.elementtree.html
它包含国家及其邻国的示例数据：

```xml
<?xml version="1.0"?>
<data>
    <country name="Liechtenstein">
        <rank>1</rank>
        <year>2008</year>
        <gdppc>141100</gdppc>
        <neighbor name="Austria" direction="E"/>
        <neighbor name="Switzerland" direction="W"/>
    </country>
    <country name="Singapore">
        <rank>4</rank>
        <year>2011</year>
        <gdppc>59900</gdppc>
        <neighbor name="Malaysia" direction="N"/>
    </country>
    <country name="Panama">
        <rank>68</rank>
        <year>2011</year>
        <gdppc>13600</gdppc>
        <neighbor name="Costa Rica" direction="W"/>
        <neighbor name="Colombia" direction="E"/>
    </country>
</data>
```

```python
import xml.etree.ElementTree as ET
tree = ET.parse('countries.xml')
```

现在我们已经将国家数据解析为树结构，让我们获取树的根节点：

```python
root = tree.getroot()
```

让我们看看树的根节点包含什么。树的每个元素，包括根节点，都有描述它的标签：
**root.tag**
**root.attrib**

```python
root.tag
Out[28]: 'data'

root.attrib
Out[26]: {}
```

现在打印树根节点的所有子节点，以及它们对应的标签和属性
**for child in root:**
**... print(child.tag, child.attrib)**

```python
for child in root:
    ...     print(child.tag, child.attrib)
country {'name': 'Liechtenstein'}
country {'name': 'Singapore'}
country {'name': 'Panama'}
```

注意：本章不会涵盖解析 HTML 文件，因为这在前面的网页抓取章节中已经详细介绍过，我们使用了 BeautifulSoup 库。同样，处理图像文件请参阅本书中关于图像处理的章节。
要处理 PDF 文件，你必须首先从以下链接安装 PDF 挖掘库：
[https://euske.github.io/pdfminer/](https://euske.github.io/pdfminer/)

然后你可以运行以下代码行将 PDF 文件提取为 txt

```
pdf2txt.py pdftest.pdf
```

要处理 Word (.docx) 文件，你必须首先使用以下命令安装 `doc2txt` 库：

```
pip install docx2txt
```

安装后，你可以运行以下代码将 DOCX 文件提取为 txt：

```python
import docx2txt
text = docx2txt.process("doctest.docx")
```

打印 Word 文件的内容：

```python
print (text)
```

有时数据科学家也会收到一个存档的 ZIP 文件，需要在 Python 中处理。你必须首先导入 `zipfile` 库，然后将结果读入数据框。

```python
import zipfile
archive = zipfile.ZipFile('data.zip', 'r')
```

让我们看看这个 zip 文件的内容：

一旦我们读入整个存档，我们就可以将存档中的一个文件读入数据框：
df_archive = archive.read('csvtest.csv')
display (df_archive)

```python
import zipfile
archive = zipfile.ZipFile('data.zip', 'r')
df_archive = archive.read('csvtest.csv')
display (df_archive)
```

最后，如果你想在 Python 中处理多媒体文件，你可以通过安装 PyMedia 库来实现，具体请遵循此链接：[http://pymedia.org/tut/index.html](http://pymedia.org/tut/index.html)
好了，就是这样。现在你可以在 Python 中处理不同类型的文件，并为后续分析准备数据。

```json
{
    "glossary": {
        "title": "example glossary",
        "GlossDiv": {
            "title": "S",
            "GlossList": {
                "GlossEntry": {
                    "ID": "SGML",
                    "SortAs": "SGML",
                    "GlossTerm": "Standard Generalized Markup Language",
                    "Acronym": "SGML",
                    "Abbrev": "ISO 8879:1986",
                    "GlossDef": {
                        "para": "A meta-markup language, used to create markup languages such as DocBook.",
                        "GlossSeeAlso": ["GML", "XML"]
                    },
                    "GlossSee": "markup"
                }
            }
        }
    }
}
```

```python
df_json = pd.read_json('jsontest.json')
```

显示 JSON 文件的内容：

```python
display(df_json)
```

### 定义邮件参数

首先，我们定义邮件地址、密码、主题、发送和接收地址等参数。这些值仅为占位符，您可以替换为自己的凭据。请注意，不建议将凭据硬编码在代码中，因为如果共享代码，您的账户可能会被泄露。此外，接收者地址可以是一个电子邮件列表，甚至可以从文件中读取。

```python
#### Credentials
EMAIL = "myemail@test.com"
PASSWORD = "mypassword"
#### Sender's email
FROM = "sender@test.com"
#### Receiver's email
TO = "receiver@test.com"
#### Subject of the email
SUBJECT = "Subject of my email"
```

### 初始化邮件对象

现在，我们初始化邮件对象，使其准备好发送。

```python
msg = MIMEMultipart("alternative")
```

设置邮件的“发件人”属性：

```python
msg["From"] = FROM
```

设置邮件的“收件人”属性：

```python
msg["To"] = TO
```

设置邮件的“主题”：

```python
msg["Subject"] = SUBJECT
```

### 创建邮件内容

现在，我们创建邮件的HTML和文本版本。以下是HTML版本：

```python
html = """
I love <b>Python </b>!
"""
```

然后，我们使用HTML解析器将此HTML版本转换为文本：

```python
text = bs(html, "html.parser").text
```

或者，您也可以从文件夹中的相应文件读取HTML和文本版本。例如，从HTML文件设置邮件正文（假设文件与Python代码在同一文件夹中；如果在不同文件夹中，则必须提供完整路径）：

```python
html = open("message.html").read()
```

然后同样使用HTML解析器转换为文本：

```python
text = bs(html, "html.parser").text
```

### 构建并附加邮件内容

现在，我们通过设置文本和HTML值来完成邮件构建：

```python
text_part = MIMEText(text, "plain")
html_part = MIMEText(html, "html")
```

最后，我们将邮件正文（文本和HTML版本）附加到邮件消息中：

```python
msg.attach(text_part)
msg.attach(html_part)
```

### 查看邮件内容

构建并附加HTML和文本版本后，我们可以查看邮件内容：

```python
print(msg.as_string())
```

您会注意到输出被分成几个部分，由字符分隔：

1.  第一部分是邮件头，包括发件人、收件人和主题。
2.  第二部分是文本格式的邮件正文。
3.  第三部分是HTML格式的邮件正文。

输出示例：

```
Content-Type: multipart/alternative; boundary="================0507507794483387575=="
MIME-Version: 1.0
From: sender@test.com
To: receiver@test.com
Subject: Subject of my email

--================0507507794483387575==
Content-Type: text/plain; charset="us-ascii"
MIME-Version: 1.0
Content-Transfer-Encoding: 7bit

I love Python
--================0507507794483387575==
Content-Type: text/html; charset="us-ascii"
MIME-Version: 1.0
Content-Transfer-Encoding: 7bit

<HTML><B>I love Python</B></HTML>
--================0507507794483387575==--
```

### 创建发送函数

为了使此过程可重复使用，我们创建一个函数，该函数接受发件人、收件人、主题和消息作为参数，以便为我们发送邮件。这样，我们可以在需要使用不同的收件人和消息内容再次发送邮件时调用此函数。

```python
def send_message(EMAIL, PASSWORD, FROM, TO, msg):
```

这里我们使用Gmail SMTP，但您也可以选择其他服务，如Yahoo、Outlook等。完整的SMTP协议和相应端口列表可在此处找到：

https://www.arclab.com/en/kb/email/list-of-smtp-and-pop3-servers-mailserver-list.html

**注意：** 如果您使用Gmail邮箱，需要在Gmail设置中启用“允许不够安全的应用”选项。这确实会降低您的Gmail账户安全性，因此我们建议使用一个单独的账户来发送和接收大量邮件，而不是使用您的个人账户。

初始化SMTP服务器连接：

```python
server = smtplib.SMTP("smtp.gmail.com", 587)
```

以安全TLS（传输层安全）模式连接到SMTP服务器：

```python
server.starttls()
```

使用传递给函数的凭据登录：

```python
server.login(email, password)
```

发送邮件：

```python
server.sendmail(FROM, TO, msg.as_string())
```

终止SMTP会话：

```python
server.quit()
```

### 发送邮件

最后，我们通过调用上面定义的函数来发送邮件。在本例中，由于我们使用的是占位符凭据，将会出现SMTP认证错误。如果您使用真实的凭据，应该会在相应的邮箱应用程序中收到邮件。

```python
send_message(EMAIL, PASSWORD, FROM, TO, msg)
```

### 添加附件

您还可以通过添加要包含在邮件中的文件列表来为邮件添加附件。以下是一个示例文件列表：

```python
files_to_send = [
    "test.txt",
    "test.pdf",
]
```

像之前一样初始化邮件：

```python
msg = MIMEMultipart("alternative")
```

设置发件人邮箱：

```python
msg["From"] = FROM
```

设置收件人邮箱：
**msg["To"] = TO**
设置邮件主题：
**msg["Subject"] = SUBJECT**
设置邮件正文：
**html = open("message.html").read()**
将邮件从HTML格式转换为纯文本格式：
**text = bs(html, "html.parser").text**
**text_part = MIMEText(text, "plain")**
**html_part = MIMEText(html, "html")**
将邮件正文附加到邮件消息中。首先添加纯文本部分，然后添加HTML部分：
**msg.attach(text_part)**
**msg.attach(html_part)**
**for file in files_to_send:**
创建此循环以读取之前创建的文件列表并逐个处理：
**with open(file, "rb") as f:**
读取列表中的每个文件：
**data = f.read()**
将其作为附件添加到文件中：
**attach_part = MIMEBase("application", "octet-stream")**
**attach_part.set_payload(data)**
添加64位编码
**encoders.encode_base64(attach_part)**
包含消息头
**attach_part.add_header("Content-Disposition", f"attachment; filename= {file}")**
**msg.attach(attach_part)**

#### 最后发送消息
send_mail(email, password, FROM, TO, msg)

```
#您也可以通过添加要包含在邮件中的文件列表来为消息添加附件
#下面是一个示例文件列表
files_to_send = [
    "test.txt",
    "test.pdf",
]
#像之前一样初始化消息
msg = MIMEMultipart("alternative")
#发件人邮箱
msg["From"] = FROM
#收件人邮箱
msg["To"] = TO
#邮件主题
msg["Subject"] = SUBJECT
#设置邮件正文
html = open("message.html").read()
#将邮件从HTML格式转换为纯文本格式
text = bs(html, "html.parser").text
text_part = MIMEText(text, "plain")
html_part = MIMEText(html, "html")

#将邮件正文附加到邮件消息中
#首先添加纯文本部分，然后添加HTML部分
msg.attach(text_part)
msg.attach(html_part)
```

```
for file in files_to_send:
    #创建此循环以读取之前创建的文件列表并循环处理
    with open(file, "rb") as f:
        #读取列表中的每个文件
        data = f.read()
        #将其作为附件添加到文件中
        attach_part = MIMEBase("application", "octet-stream")
        attach_part.set_payload(data)
    #添加位编码
    encoders.encode_base64(attach_part)
    #包含消息头
    attach_part.add_header("Content-Disposition", f"attachment; filename= {file}")
    msg.attach(attach_part)
#### 最后发送消息
send_mail(email, password, FROM, TO, msg)
```

就是这样！一种通过Python自动化发送带有不同附件和邮件模板的多封邮件的便捷方法——这是自动化的一个非常好的用例。但为什么要止步于此呢？现在让我们更进一步，看看如何通过Python自动化读取邮件。我们还将了解如何自动化下载邮件附件。为此，我们将使用Python内置的名为`imaplib`的便捷库中的IMAP协议。IMAP与本章前面使用的POP3协议不同，因为POP3协议从服务器读取并下载邮件以供离线阅读，而IMAP协议在读取邮件时将其保留在服务器上。让我们导入读取邮件所需的必要库：

```
import imaplib
import email
from email.header import decode_header
import webbrowser
import os
```

```
#但为什么要止步于此呢？现在让我们更进一步，看看如何通过Python自动化读取邮件
#我们还将了解如何自动化下载邮件附件。为此，我们将使用Python内置的名为imaplib的便捷库中的IMAP
#协议。IMAP与本章前面使用的POP3协议不同，因为POP3协议从服务器读取并下载邮件以供离线阅读，而
#IMAP协议在读取邮件时将其保留在服务器上

#让我们导入读取邮件所需的必要库

import imaplib
import email
from email.header import decode_header
import webbrowser
import os
```

让我们指定我们的占位符账户凭据（注意：您需要使用自己的真实凭据才能使代码正常工作），并创建一个函数，用于在您选择的电子邮件程序中创建不含特殊字符的文件夹。
首先，我们设置凭据，就像之前发送邮件时所做的那样：

```
#让我们指定我们的占位符账户凭据（注意：您需要使用自己的真实凭据才能使代码正常工作），
#并创建一个函数，用于在您选择的电子邮件程序中创建不含特殊字符的文件夹

#凭据
EMAIL = "myemail@test.com"
PASSWORD = "mypassword"

def clean(text):
    #通过移除特殊字符来创建干净的文件夹名称
    return "".join(c if c.isalnum() else "_" for c in text)
```

接下来，我们将连接到IMAP，在此示例中假设使用Gmail账户：

```
imap = imaplib.IMAP4_SSL("imap.gmail.com")
```

在此情况下，身份验证步骤将失败，因为我们使用的是占位符凭据，但如果您使用真实凭据，它应该可以工作。请参阅本章前面关于如何更改Gmail设置以允许非安全应用访问的说明。即使您使用正确的凭据，如果Gmail和其他应用不识别像Python这样的外部应用程序的访问，它们仍可能阻止访问——因此，如果您想使用此功能，您需要启用第三方应用的访问权限：
**imap.login(EMAIL, PASSWORD)**

```
#接下来我们将连接到IMAP，在此示例中假设使用Gmail账户
imap = imaplib.IMAP4_SSL("imap.gmail.com")
#在此情况下，身份验证步骤将失败，因为我们使用的是占位符凭据，但如果您使用真实凭据，它应该可以工作。
#请参阅本章前面关于如何更改Gmail设置以允许非安全应用访问的说明
#即使您使用正确的凭据，如果Gmail和其他应用不识别像Python这样的外部应用程序的访问，它们仍可能阻止访问
#因此，如果您想使用此功能，您需要启用第三方应用的访问权限
imap.login(EMAIL, PASSWORD)
```

一旦您成功登录，您可以通过指定要从中检索邮件的文件夹以及要检索的邮件数量来访问邮件。在下面的示例中，我们使用`select`方法从我们的收件箱文件夹中检索5封邮件：
**status, messages = imap.select("INBOX")**
指示要获取的顶部邮件数量：
**N = 5**
将收件箱中的邮件总数转换为整数值：
**messages = int(messages[0])**

```
#一旦您成功登录，您可以通过指定要从中检索邮件的文件夹以及要检索的邮件数量来访问邮件。
#在下面的示例中，我们使用select方法从我们的收件箱文件夹中检索5封邮件
status, messages = imap.select("INBOX")
#### 要获取的顶部邮件数量
N = 5
#### 邮件总数
messages = int(messages[0])
```

在这种情况下，`messages`变量现在包含我们收件箱中的邮件总数（整数类型），因此我们可以创建一个循环，而`status`变量包含邮件是否成功检索——我们正在寻找状态'OK'。

现在让我们创建一个循环，并使用IMAP的`fetch`函数来检索我们想要获取的前5封邮件的正文。我们将使用'RFC822'标准邮件格式来检索每封邮件：

```
for i in range(messages, messages-N, -1):
```

首先，我们使用前面提到的`fetch`方法和RFC822格式：

```
res, msg = imap.fetch(str(i), "(RFC822)")
for response in msg:
if isinstance(response, tuple):
```

然后我们将字节格式的邮件解析为Python中的消息对象：

```
msg = email.message_from_bytes(response[1])
```

然后我们解码邮件主题：

```
subject, encoding = decode_header(msg["Subject"])[0]
if isinstance(subject, bytes):
```

如果主题是字节格式，我们将其转换为字符串：

```
subject = subject.decode(encoding)
```

之后，我们解码邮件发件人：

```
From, encoding = decode_header(msg.get("From"))[0]
if isinstance(From, bytes):
From = From.decode(encoding)
print("Subject:", subject)
print("From:", From)
```

如果邮件消息是多部分的，我们将转换每个部分并分别处理：

if msg.is_multipart():
    遍历多部分消息：
    for part in msg.walk():
        提取邮件部分的内容类型：
        content_type = part.get_content_type()
        content_disposition = str(part.get("Content-Disposition"))
        try:
            然后我们获取邮件正文：
            body = part.get_payload(decode=True).decode()
        except:
            pass
        if content_type == "text/plain" and "attachment" not in content_disposition:
            我们打印消息的文本部分并查看内容：
            print(body)
        elif "attachment" in content_disposition:
            然后我们下载附件：
            filename = part.get_filename()
            if filename:
                folder_name = clean(subject)
                if not os.path.isdir(folder_name):
                    我们为此下载的邮件创建一个文件夹（使用主题作为标签）：
                    os.mkdir(folder_name)
                filepath = os.path.join(folder_name, filename)
                然后下载附件并保存：
                open(filepath, "wb").write(part.get_payload(decode=True))
            else:
我们提取邮件的内容类型：
**content_type = msg.get_content_type()**
并获取邮件正文：
**body = msg.get_payload(decode=True).decode()**
**if content_type == "text/plain":**
仅打印邮件的文本部分：
**print(body)**
**if content_type == "text/html":**
如果内容类型是HTML，则创建一个新的HTML文件并在浏览器中打开：
**folder_name = clean(subject)**
**if not os.path.isdir(folder_name):**
为此邮件创建一个以邮件主题命名的文件夹：
**os.mkdir(folder_name)**
**filename = "index.html"**
**filepath = os.path.join(folder_name, filename)**
将文件写入文件夹：
**open(filepath, "w").write(body)**
然后在默认浏览器中打开HTML文件：
**webbrowser.open(filepath)**
**print("="*100)**
完成后，我们关闭IMAP连接并登出。
**imap.close()**
**imap.logout()**

```python
#在这种情况下，messages变量现在包含我们收件箱中邮件总数的整数类型，因此我们可以创建一个
#循环，而status变量包含邮件是否成功检索。我们正在寻找状态'OK'
#现在让我们创建一个循环，并使用IMAP fetch函数检索我们想要检索的前5封邮件的正文
#我们将使用'RFC822'标准电子邮件格式来检索每封邮件

for i in range(messages, messages-N, -1):
    # 通过ID获取邮件消息
    res, msg = imap.fetch(str(i), "(RFC822)")
    for response in msg:
        if isinstance(response, tuple):
            # 将字节邮件解析为消息对象
            msg = email.message_from_bytes(response[1])
            # 解码邮件主题
            subject, encoding = decode_header(msg["Subject"])[0]
            if isinstance(subject, bytes):
                # 如果是字节，则解码为字符串
                subject = subject.decode(encoding)
            # 解码邮件发件人
            From, encoding = decode_header(msg.get("From"))[0]
            if isinstance(From, bytes):
                From = From.decode(encoding)
            print("Subject:", subject)
            print("From:", From)
            # 如果邮件消息是多部分的
            if msg.is_multipart():
                # 遍历邮件部分
                for part in msg.walk():
                    # 提取邮件的内容类型
                    content_type = part.get_content_type()
                    content_disposition = str(part.get("Content-Disposition"))
                    try:
                        # 获取邮件正文
                        body = part.get_payload(decode=True).decode()
                    except:
                        pass
                    if content_type == "text/plain" and "attachment" not in content_disposition:
                        # 打印text/plain邮件并跳过附件
                        print(body)
                    elif "attachment" in content_disposition:
                        # 下载附件
                        filename = part.get_filename()
                        if filename:
                            folder_name = clean(subject)
                            if not os.path.isdir(folder_name):
                                # 为此邮件创建一个文件夹（以主题命名）
                                os.mkdir(folder_name)
                            filepath = os.path.join(folder_name, filename)
                            # 下载附件并保存
                            open(filepath, "wb").write(part.get_payload(decode=True))
            else:
                # 提取邮件的内容类型
                content_type = msg.get_content_type()
                # 获取邮件正文
                body = msg.get_payload(decode=True).decode()
                if content_type == "text/plain":
                    # 仅打印文本邮件部分
                    print(body)
            if content_type == "text/html":
                # 如果是HTML，则创建一个新的HTML文件并在浏览器中打开
                folder_name = clean(subject)
                if not os.path.isdir(folder_name):
                    # 为此邮件创建一个文件夹（以主题命名）
                    os.mkdir(folder_name)
                filename = "index.html"
                filepath = os.path.join(folder_name, filename)
                # 写入文件
                open(filepath, "w").write(body)
                # 在默认浏览器中打开
                webbrowser.open(filepath)
            print("="*100)
#### 关闭连接并登出
imap.close()
imap.logout()
```

如果所有访问都成功，我会在Python输出中收到如下确认邮件：
**主题：恭喜邮件测试成功！**

**发件人：** myemail@test.com
**主题：** 一封带有文本文件附件的邮件
**发件人：** 测试账户 <myemail@test.com>
**获取文本附件！**
**主题：** 一封带有附件的测试消息
**发件人：** 测试账户 <myemail@test.com>
**成功了！**

此外，我看到代码在我的Python代码所在的本地目录中为下载的邮件创建了文件夹。就是这样，各位！你现在不仅可以使用电子邮件列表通过Python自动发送群发邮件，还可以下载并将邮件和附件本地存储——这是通过Python实现的强大自动化功能！

有关Python IMAP和email库的进一步阅读，请使用以下链接：

IMAP库：[https://docs.python.org/3/library/imaplib.html](https://docs.python.org/3/library/imaplib.html)
Email库：[https://docs.python.org/3/library/email.html](https://docs.python.org/3/library/email.html)

## 用例5 – 用于语音分析的动态时间规整

既然我们已经介绍了一些基本的Python实际用例，如网络爬虫、文件和图像处理，以及自动化发送和接收邮件，现在是时候讨论更高级的用例了。如何规整时间呢？

好了，好了...别担心...我们不是在扰乱时空连续体，也不想像漫画书中那样开启新的多元宇宙。相反，在本章中，我们将讨论使用Python进行时间规整的概念。你问什么是时间规整？它是对传统时间序列分析的一种变体，你想比较在相同时间段内发生的两个数据集——然而，你遇到了一个挑战，即代表时间的x轴在两个数据集之间不是相同的尺度，也就是说，没有相同的开始和结束时间。

有没有想过像Amazon Alexa和Google Home这样的人工智能家庭助手是如何识别你的声音和特定短语（如“停止”）的，无论你说得快还是慢？或者比较金融市场在不同月份的结果，但前一年的一个月因为闰年而天数较少？这就是时间规整的用武之地——你基本上是“规整”你的时间轴，使两个数据集具有可比性。

在本章的示例中，我们将使用两个以不同节奏说出的匹配音频短语，以及一个长度相同但完全不同的音频短语，然后使用Python中的时间规整库进行比较通过结果来找到正确的匹配。这种用例在现实世界的语音和模式识别中非常常见。

我们将使用的短语是**“飞越疯人院”**，它将被存储在两个不同的音频文件中，由不同的声音和不同的语调说出。我们将使用的对比短语是**“我爱Python，我停不下来”**。我会将音频文件和Python代码提供给你，这样你也可以自己进行测试。

让乐趣开始吧！

首先，你需要从Python安装FastDTW库以进行时间规整分析。在你的Python应用程序提示符中运行以下命令：

```
pip install FastDTW
```

安装完成后，你就可以导入FastDTW库并在代码中使用它了。与此同时，你也可以导入分析所需的其他库，包括用于处理音频文件的scipy wavfile库、用于绘制结果的matplotlib以及用于高级计算的numpy——我们将在下文中介绍。

```
from scipy.io import wavfile
from matplotlib import pyplot as plt
import numpy as np
from scipy.spatial.distance import euclidean
from fastdtw import fastdtw
```

现在让我们读取下面的音频文件进行比较。前两个文件包含相同的短语，第三个文件包含不同的短语用于比较目的。

```
fs1, data1 = wavfile.read("oneflew1.wav")
fs2, data2 = wavfile.read("oneflew2.wav")
fs3, data3 = wavfile.read("ilovepython.wav")
```

```
In [31]: #首先你需要从Python安装FastDTW库以进行时间规整分析
#在你的Python应用程序提示符中运行以下命令：pip install FastDTW

from scipy.io import wavfile
from matplotlib import pyplot as plt
import numpy as np

from scipy.spatial.distance import euclidean
from fastdtw import fastdtw

### 读取存储的音频文件进行比较
fs1, data1 = wavfile.read("oneflew1.wav")
fs2, data2 = wavfile.read("oneflew2.wav")
fs3, data3 = wavfile.read("ilovepython.wav")
```

让我们使用之前导入的Python matplotlib库来可视化刚刚导入的音频文件，并将绘图样式设置为白色背景：
**from matplotlib.pyplot import figure**
**plt.style.use("seaborn-whitegrid")**
第一个音频文件包含一个美国男性声音说出的短语“飞越疯人院”。我们在下面的代码片段中设置绘图的格式和颜色参数：
**ax = plt.subplot(2, 2, 1)**
**ax.plot(data1, color="#67A0DA")**
然后我们最终可视化音频文件：
**fig=plt.show()**
**display(fig)**

```
In [32]: #让我们使用之前导入的Python matplotlib库来可视化刚刚导入的音频文件
from matplotlib.pyplot import figure
### 设置绘图样式
plt.style.use("seaborn-whitegrid")

### 为第一个音频文件“飞越疯人院”创建子图
ax = plt.subplot(2, 2, 1)
ax.plot(data1, color="#67A0DA")
### 显示为第一个音频文件“飞越疯人院”创建的图形
fig=plt.show()
display(fig)
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_71_0.png)

现在让我们使用相同的代码片段但不同的配色方案来显示剩余的两个音频文件：

```
python
### 为第二个音频文件“飞越疯人院”创建子图
ax = plt.subplot(2, 2, 1)
ax.plot(data2, color="#dad867")

### 显示为第二个音频文件“飞越疯人院”创建的图形
fig=plt.show()
display(fig)
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_72_0.png)

```
python
### 为第三个音频文件“我爱Python，我停不下来”创建子图
ax = plt.subplot(2, 2, 1)
ax.plot(data3, color="#da7667")

### 显示为第三个音频文件“我爱Python，我停不下来”创建的图形
fig=plt.show()
display(fig)
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_73_0.png)

从上面的三张图片可以看出，前两个音频文件具有相同的形状，但振幅和节奏不同，因为它们是同一个短语（“飞越疯人院”）。而第三个文件具有不同的形状，因为它是一个完全不同的短语（“我爱Python，我停不下来”）。如果我们将上面的三张图片堆叠在一起并画线标出相似之处，这一点会更容易看出：

![](img/9bd103cedd7c150d9077d85acfaae6b7_74_0.png)

![](img/9bd103cedd7c150d9077d85acfaae6b7_74_1.png)

![](img/9bd103cedd7c150d9077d85acfaae6b7_74_2.png)

首先，为了比较上面不同的音频文件，我们将使用传统的欧几里得距离计算。你可能会问，传统的欧几里得距离计算是如何工作的？简单来说，它计算任意两点之间的距离，作为它们坐标之间的数值差异。

举个例子，如果a和b是直线上的两个点，那么它们之间的距离计算为：(a-b)——这是假设我们在一维平面上。要将这个例子扩展到二维空间，假设点a的坐标是(a1, a2)，点b的坐标是(b1, b2)，你的公式将是sqrt ((a1-b1)^2 + (a2-b2)^2)。在公式中，通过平方然后取平方根，确保你得到一个绝对值并消除任何负值。你可以通过拥有n个坐标但仍然平方然后取平方根来轻松地将此公式扩展到n维：sqrt ((a1-b1)^2 + (a2-b2)^2....+(an-bn)^2)。

Python在numpy库中提供了一个名为linalg的简单函数，如果两个向量表示为数组，它可以计算它们之间的差异。显然，这种方法的问题在于它完全没有考虑任何时间尺度或延迟差异。因此，如果我们应用这个公式来比较前两个都包含相同短语“飞越疯人院”的wav文件。

```
np.linalg.norm(data1[0]-data2[0])
```

结果输出为1.0，比较第一个和第三个wav文件也是如此：

```
np.linalg.norm(data1[0]-data3[0])
```

```
np.linalg.norm(data1[0]-data2[0])
Out[29]: 1.0

In [30]: #我们得到1.0的结果，如果我们比较前两个文件中的一个与包含短语“我爱Python”的第三个文件
np.linalg.norm(data1[0]-data3[0])
Out[30]: 1.0
```

我们得到相同的结果，因为欧几里得向量差没有考虑时间轴和延迟差异，因此无法区分wav文件。对于时间规整比较，我们将使用我们之前安装和导入的FastDTW PyPi库。FastDTW比较不同声音文件之间的距离。预期是匹配度更高的文件距离会更短，因为FastDTW库在计算距离时会考虑不同的节奏和振幅变化。

音频文件1和2之间的距离：
**fastdtw(data1, data2)[0]** 是 103331114.0

```
#音频文件1和2之间的距离
fastdtw(data1, data2)[0]
Out[35]: 103331114.0
```

音频文件1和3之间的距离：
**fastdtw(data1, data3)[0]** 是 110120061.0

```
In [36]: #音频文件1和3之间的距离
fastdtw(data1, data3)[0]
Out[36]: 110120061.0
```

正如预期的那样，前两个音频文件之间的距离更短，因为它们是同一个短语，只是声音、振幅和延迟不同，而第一个和第三个文件之间的距离更长，因为它们是两个完全不同的短语。

就是这样！一个使用时间规整技术比较音频文件及其相似性的简单示例。

## 用例6 – 时间序列分析与预测

时间序列预测是预测分析中一个非常常见的用例——特别是在运营和销售领域，一线经理或销售人员希望根据历史销售模式和季节性来了解他们应该准备多少产品和人员以满足即将到来的需求。这当然是基于过去是未来的预测器这一假设——在像2020年这样疯狂的一年里，情况并非总是如此，因为疫情完全打乱了依赖这一假设的几个预测模型。然而，出于本章的目的和简单起见，我们将坚持过去预测未来的假设。

我们还将介绍一个更复杂的时间序列预测库，来自Facebook的Prophet，它使得更高级的计算和传统模型如ARIMA和卡尔曼滤波器易于大规模应用，而无需统计分析硕士学位。

现在请注意，Prophet库仍然相对较新，必须在市场上进行充分测试，但确实有前景。我发现它在实践中很慢，因为我们使用它处理一个非常小的数据集，来自Kaggle公共数据集的2018年7月至2019年12月的电子商务订单，以预测2020年的销售额（它将与代码一起通过本书后面的下载链接提供给你）。

Facebook Prophet也不是最容易安装的库，因为它有几个依赖项并且需要

## 用例 7 – 欺诈分析

欺诈分析也是一个非常常见的机器学习用例，特别是在金融服务行业。数据科学家们会仔细研究数百万条历史金融交易数据记录，以确定定义欺诈交易的规则集，然后构建算法来检测并阻止欺诈行为。由于欺诈者不断改变其模式，数据科学家使用的算法也必须足够灵活，能够从历史和经验中学习并相应地进行调整。

在本章的示例中，我们将使用一个通过 Kaggle 获取的公开数字金融交易数据集。本书后续将提供一个链接，届时你可以获取此数据以及本章的代码。

用于欺诈分析的最常见算法通常是决策树或其一些变体，包括通过 XGBoost 等实现的梯度提升。我们将探索此数据集的 600 万条记录，然后推荐一种能产生最高预测准确度的算法。

我们将从导入欺诈分析所需的库开始

```python
import pandas as pd
import numpy as np
%matplotlib inline
import matplotlib.pyplot as plt
import matplotlib.lines as mlines
import seaborn as sns
```

```python
from sklearn.model_selection import train_test_split, learning_curve
from sklearn.metrics import average_precision_score
from xgboost.sklearn import XGBClassifier
from xgboost import plot_importance, plot_tree
import warnings
warnings.simplefilter(action='ignore', category=FutureWarning)
warnings.simplefilter(action='ignore', category=DeprecationWarning)
warnings.simplefilter(action='ignore', category=UserWarning)
```

现在，我们将之前提到的公开欺诈数据集导入到一个 pandas 数据框中，并重命名数据中不匹配的列名以保持一致性：

```python
df = pd.read_csv('fraud_data.csv')
df = df.rename(columns={'oldbalanceOrg':'oldBalanceOrig', 'newbalanceOrig':'newBalanceOrig', 'oldbalanceDest':'oldBalanceDest', 'newbalanceDest':'newBalanceDest'})
print(df.head())
```

我们现在进行一些数据清理，检查数据是否有任何空值：

```python
### Check for any null values in the data
df.isnull().values.any()
```

**Out[3]:** False

该数据集确实有一个标志，指示交易是否为欺诈，并且它与现金转出交易的数量非常相关——这基本上意味着快速转入和转出是潜在欺诈交易的一个很好的早期指标。

```python
print('The types of fraudulent transactions are {}'.format(list(df.loc[df.isFraud == 1].type.drop_duplicates().values)))
dfFraudTransfer = df.loc[(df.isFraud == 1) & (df.type == 'TRANSFER')]
dfFraudCashout = df.loc[(df.isFraud == 1) & (df.type == 'CASH_OUT')]
print('The number of fraudulent TRANSFERs = {}'.format(len(dfFraudTransfer)))
print('The number of fraudulent CASH_OUTs = {}'.format(len(dfFraudCashout)))
```

现在让我们进一步清理数据，将其范围缩小到转账和现金转出类型的交易，并丢弃无意义或填充不一致的列，如 nameOrig、nameDest 和 isFlaggedFraud：

```python
### Now let's clean our data to narrow it down to the Transfer and Cash out type of transactions and discard meaningless
### or inconsistently populated columns like nameOrig, nameDest and isFlaggedFraud
X = df.loc[(df.type == 'TRANSFER') | (df.type == 'CASH_OUT')]

randomState = 5
np.random.seed(randomState)

Y = X['isFraud']
del X['isFraud']

### Eliminate columns shown to be irrelevant for analysis
X = X.drop(['nameOrig', 'nameDest', 'isFlaggedFraud'], axis = 1)

### Binary-encoding of labelled data in 'type'
X.loc[X.type == 'TRANSFER', 'type'] = 0
X.loc[X.type == 'CASH_OUT', 'type'] = 1
X.type = X.type.astype(int)
```

由于目标账户在转入和转出后余额为零是潜在欺诈的一个指标，让我们更显著地标记它，以便我们的机器学习模型更容易检测到这种最终余额类型，我们将围绕这一点为模型训练创建一个特定的特征——这将在本章后面发挥作用：

```python
### Since the destination account having zero balance after the transfer in cash out, let's mark it more prominently
### so it is easier for our machine learning model to detect this type of final balance and we will create a specific
### feature around this point for model training - this will come into play later in this chapter
X.loc[(X.oldBalanceDest == 0) & (X.newBalanceDest == 0) & (X.amount != 0), ['oldBalanceDest', 'newBalanceDest']] = - 1
X.loc[(X.oldBalanceOrig == 0) & (X.newBalanceOrig == 0) & (X.amount != 0), ['oldBalanceOrig', 'newBalanceOrig']] = np.nan
X['errorBalanceOrig'] = X.newBalanceOrig + X.amount - X.oldBalanceOrig
X['errorBalanceDest'] = X.oldBalanceDest + X.amount - X.newBalanceDest
```

既然我们已经清洗了数据并构建了我们认为能有效识别欺诈的特征，现在让我们可视化数据，以便更清晰地观察欺诈交易：

```python
limit = len(X)
def plotStrip(x, y, hue, figsize = (15, 10)):
    fig = plt.figure(figsize = figsize)
    colours = plt.cm.tab10(np.linspace(1, 2, 8))
    with sns.axes_style('whitegrid'):
        ax = sns.stripplot(x, y, hue = hue, jitter = 0.5, marker = '.', size = 4, palette = 'colorblind')
        ax.set_xlabel('')
        ax.set_xticklabels(['regular tx', 'fraudulent tx'], size = 18)
        for axis in ['top','bottom','left','right']:
            ax.spines[axis].set_linewidth(2)
        handles, labels = ax.get_legend_handles_labels()
        plt.legend(handles, ['Transfer', 'Cash out'], bbox_to_anchor=(1, 1), loc=2, borderaxespad=0, fontsize = 15);
    return ax
ax = plotStrip(Y[:limit], X.step[:limit], X.type[:limit])
ax.set_ylabel('hours', size = 16)
ax.set_title('Visualizing fraudulent transactions hidden in a sea of regular transactions', size = 25);
```

从上面的可视化结果可以看出，虽然我们能够区分欺诈交易和正常交易，但这种区分并不十分明显。让我们利用基于账户最终余额为零这一特征来构建的特征，使欺诈交易更加显眼：

```python
limit = len(X)
ax = plotStrip(Y[:limit], X.amount[:limit], X.type[:limit], figsize = (15, 10))
ax.set_ylabel('Tx Amount', size = 18)
ax.set_title('Visualizing fraudulent transactions based on final amount in the account', size = 20);
```

正如本章前面提到的，让我们使用一种传统决策树算法的变体——XGBoost。它采用梯度提升技术，通过减少模型偏差并提供更高的准确性，在欺诈分析方面通常优于随机森林等其他机器学习算法。我们将数据集划分为20%的测试集和80%的训练集。

```python
trainX, testX, trainY, testY = train_test_split(X, Y, test_size = 0.2, random_state = randomState)
```

现在，我们在这个数据集上运行XGBoost分类器算法，并测试模型的准确性：

```python
weights = (Y == 0).sum() / (1.0 * (Y == 1).sum())
xgclf = XGBClassifier(max_depth = 3, scale_pos_weight = weights, n_jobs = 4)
probabilities = xgclf.fit(trainX, trainY).predict_proba(testX)
print('Average precision score = {}'.format(average_precision_score(testY, probabilities[:, 1])))
```

上面输出的平均预测分数为99.8%，这非常出色！既然我们已经确认XGBoost机器学习算法能产生最准确的欺诈预测，现在让我们找出数据集中哪个特征对于分类和树的分裂最为重要：

```python
fig = plt.figure(figsize = (15, 10))
ax = fig.add_subplot(111)
colours = plt.cm.Set2(np.linspace(1, 2, 8))
ax = plot_importance(xgclf, height = 1, color = colours, grid = True, show_values = False, importance_type = 'cover', ax = ax);
for axis in ['top','bottom','left','right']:
    ax.spines[axis].set_linewidth(2)
ax.set_xlabel('Importance Value', size = 18);
ax.set_ylabel('Features', size = 18);
ax.set_yticklabels(ax.get_yticklabels(), size = 15);
ax.set_title('Ranking features in order of importance', size = 18);
```

毫不意外，我们基于欺诈性现金提取导致账户最终余额为零而构建的特征，是欺诈模型中最重要的特征。各位，这就是对如何在数据集中分析欺诈行为的高层次概述。通常，数据集本身并不带有欺诈标记，你需要利用更多的历史数据来制定检测欺诈模式的规则——但我们在本例中使用的步骤，包括筛选特征列表、可视化其影响，然后训练模型生成精确的基于决策树的算法，在现实世界中都非常适用！

## 用例8 – 处理地理空间数据

随着能够检测并绕过障碍物的智能无人机和自动驾驶汽车的出现，为智能自动化处理地理和地理空间数据正变得越来越主流。此外，在评估新业务机会时，地理和人口统计分析也变得相当普遍。

罗马是永恒之城，也是我在欧洲最喜欢的城市。当年我和大学朋友们背包旅行穿越罗马时，留下了许多美好的回忆。鉴于它近年来经济遭受重创，我想通过将其纳入本书来向它致敬。

鉴于罗马是一个如此受欢迎的旅游目的地且历史悠久，它拥有昂贵的房地产和较高的人口密度。考虑到其经济受到的影响，投资者可以关注罗马那些人口众多但房地产价格相对较低的行政区。此外，利用FourSquare数据，我还将研究每个行政区的商业类型，以便根据房地产价格和人口密度，推荐在罗马哪个社区创业以及创业的最佳类型。

对于这项分析，我使用了以下数据来源：

- 我通过statista.com网站获取了罗马不同社区的房地产价格数据，该数据截至2019年12月。

### 数据获取与准备

我从 carto.com 网站获取了罗马的 .json 文件，这将帮助我们创建其街区的等值区域图 [https://maurizioman.carto.com/tables/rome_admin/public/map]。

我使用 **Foursquare API** 来获取罗马给定行政区最常见的场所 [https://foursquare.com/]。

作为数据库，我通过填充街区名称、房地产价格和地理坐标，创建了罗马行政区的数据集。然后我将其保存在 pandas 的数据框中，该数据框包含以下列：Borough、Average House Price、Latitude 和 Longitude。

```python
import pandas as pd
import numpy as np
import requests
```

```python
URL = 'ROME_GEO.csv'
df = pd.read_csv(url)
df.head()
```

```python
import pandas as pd
import numpy as np
import requests

url = 'rome_geo.csv'

df = pd.read_csv(url)

df.head()
```

| | Borough | Avg-HousePrice | Latitude | Longitude |
|---|---|---|---|---|
| 0 | CentroStorico | 7817 | 41.8982 | 12.4773 |
| 1 | Caracalla | 6910 | 41.8794 | 12.4931 |
| 2 | Flaminio | 5622 | 42.1919 | 12.4725 |
| 3 | Trastevere | 5435 | 41.8848 | 12.4704 |
| 4 | Della Vittoria | 5137 | 41.9182 | 12.4639 |

由于我们的地理空间数据将以 JSON 文件的形式存在，我们将导入 json 库来读取文件，并导入 matplotlib 库来可视化数据：

```python
pd.set_option('display.max_columns', None)
pd.set_option('display.max_rows', None)
```

我们首先导入并转换 JSON 文件为 pandas 数据框：

```python
import json
from pandas.io.json import json_normalize
```

然后我们导入 Matplotlib 及其关联的绘图模块：

```python
import matplotlib.cm as cm
import matplotlib.colors as colors
```

我们还将导入用于聚类分析的 k-means 机器学习算法库：

```python
from sklearn.cluster import KMeans
print('Libraries imported.')
```

```python
pd.set_option('display.max_columns', None)
pd.set_option('display.max_rows', None)

import json # Library to handle JSON files

from pandas.io.json import json_normalize # tranform JSON file into a pandas dataframe

#### Matplotlib and associated plotting modules
import matplotlib.cm as cm
import matplotlib.colors as colors

#### import k-means from clustering stage
from sklearn.cluster import KMeans

print('Libraries imported.')

Libraries imported.
```

此外，我们将安装并导入用于制图和聚类的外部库，包括 GeoPy Nominatum、Folium 和 FourSquare：

```bash
!conda install -c conda-forge geopy --yes
from geopy.geocoders import Nominatim
!conda install -c conda-forge folium=0.7.0 --yes
import folium
```

```python
!conda install -c conda-forge geopy --yes
from geopy.geocoders import Nominatim

!conda install -c conda-forge folium=0.7.0 --yes
import folium # map rendering library
```

你可以在此处阅读更多关于 GeoPy Nominatum 库的信息：[https://geopy.readthedocs.io/en/stable/](https://geopy.readthedocs.io/en/stable/)
我也鼓励你阅读更多关于 Folium 库的信息。它是一个强大的地图渲染库：[http://python-visualization.github.io/folium/](http://python-visualization.github.io/folium/)

我们现在将使用 geolocator 库来获取罗马的纬度和经度值：

```python
address = 'Rome, IT'
geolocator = Nominatim()
location = geolocator.geocode(address)
latitude = location.latitude
longitude = location.longitude
```

```python
print('The geographical coordinate of Rome are {}, {}'.format(latitude, longitude))
```

```python
In [5]: address = 'Rome, IT'

geolocator = Nominatim()
location = geolocator.geocode(address)
latitude = location.latitude
longitude = location.longitude
print('The geographical coordinate of Rome are {}, {}'.format(latitude, longitude))
```

The geographical coordinate of Rome are 41.8933203, 12.4829321.

现在我们将使用这些纬度和经度值创建罗马及其行政区的地图：

```python
map_rome = folium.Map(location=[latitude, longitude], zoom_start=9.5)
```

下面的代码向地图添加标记：

```python
for lat, lng, borough in zip(df['Latitude'], df['Longitude'], df['Borough']):
    label = '{}'.format(borough)
    label = folium.Popup(label, parse_html=True)
    folium.CircleMarker(
        [lat, lng],
        radius=5,
        popup=label,
        color='blue',
        fill=True,
        fill_color='#3186cc',
        fill_opacity=0.7).add_to(map_rome)
map_rome
```

```python
In [8]: map_rome = folium.Map(location=[latitude, longitude], zoom_start=9.5)

#### add markers to map
for lat, lng, borough in zip(df['Latitude'], df['Longitude'], df['Borough']):
    label = '{}'.format(borough)
    label = folium.Popup(label, parse_html=True)
    folium.CircleMarker(
        [lat, lng],
        radius=5,
        popup=label,
        color='blue',
        fill=True,
        fill_color='#3186cc',
        fill_opacity=0.7).add_to(map_rome)

map_rome
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_102_0.png)

我们现在将使用 FourSquare API 来进一步探索这些行政区。FourSquare 收集并呈现有关该地区社区和企业的信息，并方便地通过 API 提供。有关更多详情，我鼓励你访问：[https://developer.foursquare.com/](https://developer.foursquare.com/)

```python
rome_data = df
borough_latitude = rome_data.loc[0, 'Latitude']
borough_longitude = rome_data.loc[0, 'Longitude']
borough_name = rome_data.loc[0, 'Borough']
```

```python
print('Latitude and longitude values of {} are {}, {}'.format(borough_name, borough_latitude, borough_longitude))
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_103_0.png)

现在让我们深入研究，查看行政区周围 750 米半径内的 100 家企业：

```python
LIMIT = 100
radius = 750
url = 'https://api.foursquare.com/v2/venues/explore?&client_id={}&client_secret={}&v={}&ll={},{}&radius={}&limit={}'.format(
    CLIENT_ID,
    CLIENT_SECRET,
    VERSION,
    borough_latitude,
    borough_longitude,
    radius,
    LIMIT)
url
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_103_1.png)

我们还将定义一个函数，以便轻松提取周围社区中每个场所的类别详情：

```python
def get_category_type(row):
    try:
        categories_list = row['categories']
    except:
        categories_list = row['venue.categories']

    if len(categories_list) == 0:
        return None
    else:
        return categories_list[0]['name']
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_104_0.png)

现在我们准备好清理 json 并将其结构化为 pandas 数据框：

```python
venues = results['response']['groups'][0]['items']
```

首先，我们展平 json 文件并规范化其内容：

```python
nearby_venues = json_normalize(venues)
```

然后我们过滤文件中的列：

```python
filtered_columns = ['venue.name', 'venue.categories', 'venue.location.lat', 'venue.location.lng']
nearby_venues = nearby_venues.loc[:, filtered_columns]
```

然后我们按每一行的类别进行过滤：

```python
nearby_venues['venue.categories'] = nearby_venues.apply(get_category_type, axis=1)
```

最后，我们清理列以便在屏幕上显示：

```python
nearby_venues.columns = [col.split(".")[-1] for col in nearby_venues.columns]
nearby_venues.head(20)
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_105_0.png)

让我们扩展搜索范围，并创建一个函数来获取罗马的所有行政区：

```python
def getNearbyVenues(names, latitudes, longitudes, radius=500, LIMIT=100):
    venues_list=[]
    for name, lat, lng in zip(names, latitudes, longitudes):
```

```python
print(name)
```

首先，我们创建 API 请求 URL：

```python
url = 'https://api.foursquare.com/v2/venues/explore?&client_id={}&client_secret={}&v={}&ll={},{}&radius={}&limit={}'.format(
    CLIENT_ID,
    CLIENT_SECRET,
    VERSION,
    lat,
    lng,
    radius,
    LIMIT)
```

然后我们发出 GET 请求：

```python
results = requests.get(url).json()["response"]['groups'][0]['items']
```

最后，我们只返回每个附近场所的相关信息：

```python
venues_list.append([
    name,
    lat,
    lng,
    v['venue']['name'],
    v['venue']['location']['lat'],
    v['venue']['location']['lng'],
    v['venue']['categories'][0]['name']) for v in results])
nearby_venues = pd.DataFrame([item for venue_list in venues_list for item in venue_list])
nearby_venues.columns = ['Borough',
    'Borough Latitude',
    'Borough Longitude',
```

### 获取附近场所

```python
def getNearbyVenues(names, latitudes, longitudes, radius=500, LIMIT=100):
    venues_list = []
    for name, lat, lng in zip(names, latitudes, longitudes):
        print(name)
        
        # create the API request URL
        url = 'https://api.foursquare.com/v2/venues/explore?&client_id={}&client_secret={}&v={}&ll={},{}&radius={}&limit={}'.format(
            CLIENT_ID, 
            CLIENT_SECRET, 
            VERSION, 
            lat, 
            lng, 
            radius, 
            LIMIT)
            
        # make the GET request
        results = requests.get(url).json()["response"]["groups"][0]['items']
        
        # return only relevant information for each nearby venue
        venues_list.append([(
            name,
            lat,
            lng,
            v['venue']['name'], 
            v['venue']['location']['lat'], 
            v['venue']['location']['lng'],  
            v['venue']['categories'][0]['name']) for v in results])

    nearby_venues = pd.DataFrame([item for venue_list in venues_list for item in venue_list])
    nearby_venues.columns = ['Borough', 
                  'Borough Latitude', 
                  'Borough Longitude', 
                  'Venue', 
                  'Venue Latitude', 
                  'Venue Longitude', 
                  'Venue Category']
    
    return(nearby_venues)
```

在每个行政区运行上述函数，并创建一个名为 `rome_venues` 的新数据框：

```python
rome_venues = getNearbyVenues(names=rome_data['Borough'],
                               latitudes=rome_data['Latitude'],
                               longitudes=rome_data['Longitude']
                              )
```

```
CentroStorico
Caracalla
Flaminio
Trastevere
Della Vittoria
Trieste
Bologna
CorsoFrancia
Termini
Camilluccia
Balduina
GregorioVII
```

检查结果数据框的大小：

```python
print(rome_venues.shape)
rome_venues.head()
```

```
(488, 7)
```

| | Borough | Borough Latitude | Borough Longitude | Venue | Venue Latitude | Venue Longitude | Venue Category |
|---|---|---|---|---|---|---|---|
| 0 | CentroStorico | 41.8982 | 12.4773 | Pantheon | 41.899133 | 12.476805 | Monument / Landmark |
| 1 | CentroStorico | 41.8982 | 12.4773 | Pizza a Mozzarella | 41.897598 | 12.479097 | Pizza Place |
| 2 | CentroStorico | 41.8982 | 12.4773 | Piazza della Rotonda | 41.899253 | 12.476779 | Plaza |
| 3 | CentroStorico | 41.8982 | 12.4773 | Antica Salumeria | 41.899209 | 12.476511 | Sandwich Place |
| 4 | CentroStorico | 41.8982 | 12.4773 | Tazza d'Oro | 41.899435 | 12.477359 | Coffee Shop |

检查每个行政区返回的场所数量：

```python
summary = rome_venues.groupby('Borough').count().reset_index()
summary['Count'] = summary['Venue']
summary = summary.drop(['Borough Latitude', 'Borough Longitude', 'Venue', 'Venue Latitude', 'Venue Longitude', 'Venue Category'], axis=1)
summary = summary.sort_values('Count').reset_index(drop=True)
summary.head(12)
```

| Borough | Count |
|---|---|
| Camilluccia | 1 |
| Caracalla | 11 |
| Balduina | 22 |
| GregorioVII | 25 |
| Della Vittoria | 35 |
| Bologna | 45 |
| CorsoFrancia | 45 |
| Trastevere | 51 |
| Termini | 56 |
| Trieste | 97 |
| CentroStorico | 100 |

创建柱状图并分析结果：

```python
import matplotlib.pyplot as plt; plt.rcdefaults()
import numpy as np
import matplotlib.pyplot as plt

objects = summary.Borough
y_pos = np.arange(len(objects))
performance = summary.Count

plt.bar(y_pos, performance, align='center', alpha=0.4)
plt.xticks(y_pos, objects)
plt.ylabel('Venue')
plt.title('Total Number of Venue in Borough')
plt.xticks(rotation=90)

plt.show()
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_110_0.png)

上面的柱状图显示，Centro Storico 和 Trieste 的场所数量接近 100，其次是 Termini、Trastevere、Corso Francia、Della Vittoria 和 Bologna，它们的场所数量在 40-60 之间。其余行政区的场所较少，如 Gregorio VII、Balduina、Caracalla 和 Camilluccia。特别是 Camilluccia 的场所数量似乎很低，可能适合进一步投资。

让我们找出所有返回的场所中可以整理出多少个独特的类别：

```python
print('There are {} uniques categories.'.format(len(rome_venues['Venue Category'].unique())))
```

![](img/9bd103cedd7c150d9077d85acfaae6b7_111_0.png)

现在，我们将分析每个行政区及其存在的场所，并在此过程中进行一些数据清理，使用独热编码来显示某个场所类别在某个行政区是否存在（存在为 1，不存在为 0）：

我们首先对场所类别应用独热编码：

```python
rome_onehot = pd.get_dummies(rome_venues[['Venue Category']], prefix="", prefix_sep="")
```

然后将行政区列添加回数据框：

```python
rome_onehot['Borough'] = rome_venues['Borough']
```

我们还将行政区列移动到第一列：

```python
list_column = rome_onehot.columns.tolist()
number_column = int(list_column.index('Borough'))
list_column = [list_column[number_column]] + list_column[:number_column] + list_column[number_column+1:]
rome_onehot = rome_onehot[list_column]
rome_onehot.head(20)
```

| | Borough | Argentinian Restaurant | Art Gallery | Art Museum | Asian Restaurant | Bagel Shop | Bakery | Bar | Basketball Court | Bed & Breakfast | Beer Bar | Bistro | Bookstore | Boutique | Brazilian Restaurant | Br |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 7 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 8 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 9 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 10 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 11 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 12 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 14 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 15 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 16 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 17 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 18 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 19 | CentroStorico | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

让我们确定每个场所类别在不同行政区出现的频率：

```python
rome_grouped = rome_onehot.groupby('Borough').mean().reset_index()
rome_grouped.head()
```

| | Borough | Argentinian Restaurant | Art Gallery | Art Museum | Asian Restaurant | Bagel Shop | Bakery | Bar | Basketball Court | Bed & Breakfast | Beer Bar | Bistro | Bookstore | Boutique | Bra Resta |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Balduina | 0.00 | 0.00 | 0.00 | 0.045455 | 0.0 | 0.000000 | 0.000000 | 0.000000 | 0.0 | 0.000000 | 0.00 | 0.00 | 0.0 |
| 1 | Bologna | 0.00 | 0.00 | 0.00 | 0.022222 | 0.0 | 0.044444 | 0.088889 | 0.022222 | 0.0 | 0.044444 | 0.00 | 0.00 | 0.0 |
| 2 | Camilluccia | 0.00 | 0.00 | 0.00 | 0.000000 | 0.0 | 0.000000 | 0.000000 | 0.000000 | 0.0 | 0.000000 | 0.00 | 0.00 | 0.0 |
| 3 | Caracalla | 0.00 | 0.00 | 0.00 | 0.000000 | 0.0 | 0.000000 | 0.000000 | 0.000000 | 0.0 | 0.000000 | 0.00 | 0.00 | 0.0 |
| 4 | CentroStorico | 0.01 | 0.01 | 0.01 | 0.000000 | 0.0 | 0.010000 | 0.000000 | 0.000000 | 0.0 | 0.000000 | 0.01 | 0.01 | 0.0 |

创建一个函数，用于按降序对场所进行排序：

```
def return_most_common_venues(row, num_top_venues):
    row_categories = row.iloc[1:]
    row_categories_sorted = row_categories.sort_values(ascending=False)
    return row_categories_sorted.index.values[0:num_top_venues]
```

现在，让我们创建新的数据框，并显示每个街区的前10个场所：

```
num_top_venues = 10
indicators = ['st', 'nd', 'rd']

#### 我们还根据顶级场所的数量创建列：
columns = ['Borough']
for ind in np.arange(num_top_venues):
    try:
        columns.append('{}{} Most Common Venue'.format(ind+1, indicators[ind]))
    except:
        columns.append('{}th Most Common Venue'.format(ind+1))
```

我们创建一个包含按街区排序的场所的新数据框：

```
boroughs_venues_sorted = pd.DataFrame(columns=columns)
boroughs_venues_sorted['Borough'] = rome_grouped['Borough']
for ind in np.arange(rome_grouped.shape[0]):
    boroughs_venues_sorted.iloc[ind, 1:] = return_most_common_venues(rome_grouped.iloc[ind, :], num_top_venues)
boroughs_venues_sorted.head(12)
```

```
In [113]: num_top_venues = 10

indicators = ['st', 'nd', 'rd']

#### 根据顶级场所的数量创建列
columns = ['Borough']
for ind in np.arange(num_top_venues):
    try:
        columns.append('{}{} Most Common Venue'.format(ind+1, indicators[ind]))
    except:
        columns.append('{}th Most Common Venue'.format(ind+1))

#### 创建一个新数据框
boroughs_venues_sorted = pd.DataFrame(columns=columns)
boroughs_venues_sorted['Borough'] = rome_grouped['Borough']

for ind in np.arange(rome_grouped.shape[0]):
    boroughs_venues_sorted.iloc[ind, 1:] = return_most_common_venues(rome_grouped.iloc[ind, :], num_top_venues)

boroughs_venues_sorted.head(12)
```

Out[113]:

| | 街区 | 第一常见场所 | 第二常见场所 | 第三常见场所 | 第四常见场所 | 第五常见场所 | 第六常见场所 | 第七常见场所 | 第八常见场所 | 第九常见场所 | 第十常见场所 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Balduina | 意大利餐厅 | 酒店 | 水疗中心 | 咖啡店 | 中式餐厅 | 百货商店 | 披萨店 | 广场 | 游泳池 | 酒廊 |
| 1 | Bologna | 意大利餐厅 | 酒吧 | 披萨店 | 餐厅 | 啤酒吧 | 面包店 | 冰淇淋店 | 超市 | 咖啡馆 | 意大利小餐馆/小酒馆 |
| 2 | Camilluccia | 夜总会 | 葡萄酒商店 | 跳蚤市场 | 咖啡店 | 便利店 | 熟食店/杂货店 | 百货商店 | 甜品店 | 小餐馆 | 东欧餐厅 |
| 3 | Caracalla | 公园 | 表演艺术场所 | 广场 | 花园 | 意大利餐厅 | 节日活动 | 夜总会 | 歌剧院 | 历史遗迹 | 田径体育场 |
| 4 | CentroStorico | 意大利餐厅 | 广场 | 冰淇淋店 | 酒店 | 三明治店 | 喷泉 | 餐厅 | 纪念碑/地标 | 披萨店 | 教堂 |
| 5 | CorsoFrancia | 意大利餐厅 | 咖啡馆 | 披萨店 | 广场 | 寿司餐厅 | 皮埃蒙特餐厅 | 酒店 | 意大利薄饼店 | 自助餐厅 | 坎帕尼亚餐厅 |
| 6 | Della Vittoria | 意大利餐厅 | 咖啡馆 | 披萨店 | 广场 | 早餐店 | 巴西餐厅 | 酒店 | 美食广场 | 冰淇淋店 | 便利店 |
| 7 | GregorioVII | 披萨店 | 酒店 | 咖啡馆 | 早餐店 | 意大利餐厅 | 海鲜餐厅 | 花店 | 甜品店 | 广场 | 快餐店 |
| 8 | Termini | 酒店 | 意大利餐厅 | 广场 | 冰淇淋店 | 历史博物馆 | 罗马餐厅 | 披萨店 | 教堂 | 意大利小餐馆/小酒馆 | 百货商店 |
| 9 | Trastevere | 意大利餐厅 | 披萨店 | 咖啡馆 | 冰淇淋店 | 餐厅 | 鸡尾酒吧 | 广场 | 酒吧 | 独立电影院 | 咖啡店 |
| 10 | Trieste | 咖啡馆 | 意大利餐厅 | 广场 | 酒店 | 披萨店 | 酒吧 | 服装店 | 书店 | 鸡尾酒吧 | 小餐馆 |

从上面的分析可以看出，通过使用独热编码，我们进一步对场所类型进行了分类，并根据每个街区的出现频率进行了排序。这为我们提供了以下结果，显示了每个街区的前3个最常见场所。这将帮助我们根据每个街区现有的场所类型，进一步确定最佳的投资机会。

| 街区 | 第一常见场所 | 第二常见场所 | 第三常见场所 |
|---|---|---|---|
| Balduina | 意大利餐厅 | 酒店 | 水疗中心 |
| Bologna | 意大利餐厅 | 酒吧 | 披萨店 |
| Camilluccia | 夜总会 | 葡萄酒商店 | 跳蚤市场 |
| Caracalla | 公园 | 表演艺术场所 | 广场 |
| CentroStorico | 意大利餐厅 | 广场 | 冰淇淋店 |
| CorsoFrancia | 意大利餐厅 | 咖啡馆 | 披萨店 |
| Della Vittoria | 意大利餐厅 | 咖啡馆 | 披萨店 |
| GregorioVII | 披萨店 | 酒店 | 咖啡馆 |
| Termini | 酒店 | 意大利餐厅 | 广场 |
| Trastevere | 意大利餐厅 | 披萨店 | 咖啡馆 |
| Trieste | 咖啡馆 | 意大利餐厅 | 广场 |

我们现在将使用先前导入的K-means算法，来找出哪些类型的场所属于同一类别及其相应的空间距离：

我们首先将聚类数设置为2，因为使用“肘部”法（下面将更详细地解释）将给出最佳结果：

```
kclusters = 2
```

当运行k-means聚类算法时：

```
kmeans = KMeans(n_clusters=kclusters, random_state=0).fit(rome_grouped_clustering)
```

然后我们检查为数据框中每一行生成的聚类标签：

```
labels = kmeans.labels_[0:11]
labels
```

最后，我们可视化结果并找到最佳的K-means值：

```
from scipy.spatial.distance import cdist
distortions = []
K = range(1,10)
for k in K:
    kmeanModel = KMeans(n_clusters=k, random_state=0).fit(rome_grouped_clustering)
    distortions.append(sum(np.min(cdist(rome_grouped_clustering, kmeanModel.cluster_centers_, 'canberra'), axis=1)) / rome_grouped_clustering.shape[0])
```

空间距离有不同的度量距离函数。在这种情况下，我们选择相关性而不是欧几里得方法，因为Canberra函数能更清晰地显示肘部断点。这可以在我们绘制K-distortion图时看到：

```
plt.plot(K, distortions, 'bx-')
plt.xlabel('k')
plt.ylabel('Distortion')
plt.title('The Elbow Method showing the optimal k')
plt.show()
```

```
from scipy.spatial.distance import cdist

distortions = []
K = range(1,10)
for k in K:
    kmeanModel = KMeans(n_clusters=k, random_state=0).fit(rome_grouped_clustering)
    distortions.append(sum(np.min(cdist(rome_grouped_clustering, kmeanModel.cluster_centers_, 'canberra'), axis=1)) / rome_grouped_clustering.shape[0])

#空间距离有不同的度量距离函数。
#我选择相关性而不是欧几里得，因为Canberra函数能更清晰地显示肘部断点。

#### 绘制肘部图
plt.plot(K, distortions, 'bx-')
plt.xlabel('k')
plt.ylabel('Distortion')
plt.title('The Elbow Method showing the optimal k')
plt.show()
```

基于以上分析，最佳K值为2——这意味着我们应该将场所整体分为两个聚类：0和1。我们现在将创建一个新的数据框，其中包含聚类以及每个街区的前10个场所。

```
rome_merged = rome_data
```

然后我们添加聚类标签：

```
boroughs_venues_sorted.insert(0, 'Cluster Labels', kmeans.labels_)
```

并将rome_grouped与rome_data合并，以添加每个街区的纬度/经度：

```
rome_merged = rome_merged.join(boroughs_venues_sorted.set_index('Borough'), on='Borough')
rome_merged.head(20)
```

```
In [73]:
rome_merged = rome_data

#### 添加聚类标签
#rome_merged['Cluster Labels'] = kmeans.labels_
boroughs_venues_sorted.insert(0, 'Cluster Labels', kmeans.labels_)

#### 将rome_grouped与rome_data合并，以添加每个街区的纬度/经度
rome_merged = rome_merged.join(boroughs_venues_sorted.set_index('Borough'), on='Borough')

rome_merged.head(20) # 检查最后几列！
```

| | 街区 | 平均房价 | 纬度 | 经度 | 聚类标签 | 聚类 | 第一常见场所 | 第二常见场所 | 第三常见场所 | 第四常见场所 | 第五常见场所 | 第六常见场所 | 第七常见场所 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | CentroStorico | 7817 | 41.898200 | 12.477300 | 1.0 | 1.0 | 意大利餐厅 | 广场 | 冰淇淋店 | 酒店 | 三明治店 | 喷泉 | 餐厅 |
| 1 | Caracalla | 6910 | 41.879400 | 12.493100 | 1.0 | 1.0 | 公园 | 表演艺术场所 | 广场 | 花园 | 意大利餐厅 | 节日活动 | 夜总会 |
| 2 | Flaminio | 5622 | 42.191900 | 12.472500 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 3 | Trastevere | 5435 | 41.884800 | 12.470400 | 1.0 | 1.0 | 意大利餐厅 | 披萨店 | 咖啡馆 | 冰淇淋店 | 餐厅 | 鸡尾酒吧 | 广场 |
| 4 | Della Vittoria | 5137 | 41.918200 | 12.463900 | 1.0 | 1.0 | 意大利餐厅 | 咖啡馆 | 披萨店 | 广场 | 早餐店 | 巴西餐厅 | 酒店 |
| 5 | Trieste | 4884 | 45.649500 | 13.776800 | 1.0 | 1.0 | 咖啡馆 | 意大利餐厅 | 广场 | 酒店 | 披萨店 | 酒吧 | 服装店 |
| 6 | Bologna | 4531 | 44.498955 | 11.327500 | 1.0 | 1.0 | 意大利餐厅 | 酒吧 | 披萨店 | 餐厅 | 啤酒吧 | 面包店 | 冰淇淋店 |
| 7 | CorsoFrancia | 4289 | 45.079734 | 7.667100 | 1.0 | 1.0 | 意大利餐厅 | 咖啡馆 | 披萨店 | 广场 | 寿司餐厅 | 皮埃蒙特餐厅 | 酒店 |
| 8 | Termini | 4107 | 41.901100 | 12.501200 | 1.0 | 1.0 | 酒店 | 意大利餐厅 | 广场 | 冰淇淋店 | 历史博物馆 | 罗马餐厅 | 披萨店 |
| 9 | Camilluccia | 4099 | 43.968130 | 12.662350 | 0.0 | 0.0 | 夜总会 | 葡萄酒商店 | 跳蚤市场 | 咖啡店 | 便利店 | 熟食店/杂货店 | 百货商店 |
| 10 | Balduina | 4000 | 41.920000 | 12.442100 | 1.0 | 1.0 | 意大利餐厅 | 酒店 | 水疗中心 | 咖啡店 | 中式餐厅 | 百货商店 | 披萨店 |
| 11 | GregorioVII | 3972 | 41.893348 | 12.435962 | 1.0 | 1.0 | 披萨店 | 酒店 | 咖啡馆 | 早餐店 | 意大利餐厅 | 海鲜餐厅 | 花店 |

我们估算每个聚类中“第一常见场所”的数量。然后，我们可以创建一个条形图，这可能有助于我们为每个聚类找到合适的标签名称。

```
count_venue = rome_merged
count_venue = count_venue.drop(['Borough', 'Avg-HousePrice', 'Latitude', 'Longitude'], axis=1)
count_venue = count_venue.groupby(['Cluster Labels', '1st Most Common Venue']).size().unstack(fill_value=0)
```

### 创建“每个集群的场所数量”柱状图

```python
frame=cv_cluster.plot(kind='bar',figsize=(20,8),width = 0.8)
plt.legend(labels=cv_cluster.columns,fontsize= 14)
plt.title("Number of Venues in Each Cluster",fontsize= 16)
plt.xticks(fontsize=14)
plt.xticks(rotation=0)
plt.xlabel('Number of Venue', fontsize=14)
plt.ylabel('Clusters', fontsize=14)
```

```python
In [75]:
#creating a bar chart of "Number of Venues in Each Cluster"
frame=cv_cluster.plot(kind='bar',figsize=(20,8),width = 0.8)

plt.legend(labels=cv_cluster.columns,fontsize= 14)
plt.title("Number of Venues in Each Cluster",fontsize= 16)
plt.xticks(fontsize=14)
plt.xticks(rotation=0)
plt.xlabel('Number of Venue', fontsize=14)
plt.ylabel('Clusters', fontsize=14)

Out[75]: Text(0, 0.5, 'Clusters')
```

当我们审视上面的图表时，可以为每个集群贴上如下标签：
集群 0：“夜店”
集群 1：“多元社交场所”
现在，我们可以将这些新标签分配给现有的集群标签：

```python
Cluster_labels = {'Clusters': [0,1], 'Labels': ["Night Club", "Multiple Social Venues"]}
Cluster_labels = pd.DataFrame(data=Cluster_labels)
Cluster_labels
```

我们也可以如下展示每个街区中不同场所类型的前3名计数：

```python
top3 = rome_venues.groupby(['Borough','Venue Category']).size().reset_index(name='Counts')
top3 = top3.sort_values(['Borough','Counts'],ascending=False).groupby('Borough').head(3).reset_index(drop=True)
top3['Join'] = top3['Counts'].map(str) + " " + top3['Venue Category']
top3 = top3.groupby(['Borough'])['Join'].apply(", ".join).reset_index()
top3.head(12)
```

```python
In [86]: top3 = rome_venues.groupby(['Borough','Venue Category']).size().reset_index(name='Counts')
top3 = top3.sort_values(['Borough','Counts'],ascending=False).groupby('Borough').head(3).reset_index(drop=True)
top3['Join'] = top3['Counts'].map(str) + " " + top3['Venue Category']
top3 = top3.groupby(['Borough'])['Join'].apply(", ".join).reset_index()
top3.head(12)
```

| 街区 | 组合 |
|---|---|
| 0 Balduina | 6 Italian Restaurant, 2 Hotel, 1 Asian Restaurant |
| 1 Bologna | 7 Italian Restaurant, 4 Bar, 3 Pizza Place |
| 2 Camilluccia | 1 Nightclub |
| 3 Caracalla | 2 Park, 1 Festival, 1 Garden |
| 4 CentroStorico | 16 Italian Restaurant, 14 Plaza, 9 Ice Cream Shop |
| 5 CorsoFrancia | 6 Italian Restaurant, 4 Café, 4 Pizza Place |
| 6 Della Vittoria | 7 Italian Restaurant, 4 Café, 2 Breakfast Spot |
| 7 GregorioVII | 3 Café, 3 Hotel, 3 Pizza Place |
| 8 Termini | 16 Hotel, 12 Italian Restaurant, 4 Plaza |
| 9 Trastevere | 12 Italian Restaurant, 5 Pizza Place, 4 Café |
| 10 Trieste | 11 Café, 8 Italian Restaurant, 8 Plaza |

既然我们已经分析了场所分组和各街区最常见的场所类型，现在可以将注意力转向房价——这将帮助我们缩小在不同街区中最佳的投资机会范围。

我们将分析特定价格区间的每平方米房屋销售价格。然后，我们也可以创建包含价格特征的新标签。

```python
data_process = df.sort_values('Avg-HousePrice').reset_index(drop=True)
data_process = data_process.drop(['Latitude', 'Longitude'], axis=1)
data_process.head(12)
```

现在，我们将使用直方图来检查不同价格区间的房屋销售价格频率，为此我们需要将它们放入“分箱”中。下面的其余代码用于格式化直方图，因此您可以根据自己的喜好调整颜色、字体和大小。

```python
num_bins = 5
n, bins, patches = plt.hist(data_process['Avg-HousePrice'], num_bins, facecolor='blue', alpha=0.5)
plt.title("Average Housing Sales Prices in Range", fontsize=16)
plt.xticks(fontsize=14)
plt.xticks(rotation=0)
plt.xlabel('Average Housing Prices (m2/sq.)', fontsize=14)
plt.ylabel('Counts', fontsize=14)
plt.show()
```

```python
num_bins = 5
n, bins, patches = plt.hist(data_process['Avg-HousePrice'], num_bins, facecolor='blue', alpha=0.5)
plt.title("Average Housing Sales Prices in Range", fontsize=16)
plt.xticks(fontsize=14)
plt.xticks(rotation=0)
plt.xlabel("Average Housing Prices (m2/sq.)", fontsize=14)
plt.ylabel('Counts', fontsize=14)
plt.show()
```

根据上面的直方图，房屋销售价格（HSP）区间可以定义如下：
低于4000 AHP：“低水平 HSP”
4000-6000 AHP：“中等水平 HSP”
6000-8000 AHP：“高水平 HSP”
在这种情况下，我们可以用这些级别创建“Level_labels”。中等到高的销售价格表明该地区居民收入良好，因此，如果我们计划在该街区开设新场所，这将是一个良好的投资机会。

```python
level = []
for i in range(0,len(data_process)):
    if (data_process['Avg-HousePrice'][i] < 4000):
        level.append("Low Level HSP")
    elif (data_process['Avg-HousePrice'][i] >= 4000 and data_process['Avg-HousePrice'][i] < 6000):
        level.append("Mid Level HSP")
    elif (data_process['Avg-HousePrice'][i] >= 6000 and data_process['Avg-HousePrice'][i] < 8000):
        level.append("High Level HSP")
data_process['Level_labels'] = level
data_process.head(12)
```

现在，我们可以将房屋销售价格详情添加到集群表中，该表也包含了每个街区的热门场所列表：

```python
import numpy as np
result = pd.merge(rome_merged,
    top3[['Borough', 'Join']],
    left_on = 'Borough',
    right_on = 'Borough',
    how = 'left')
result= pd.merge(result,
    Cluster_labels[['Clusters', 'Labels']],
    left_on = 'Cluster Labels',
    right_on = 'Clusters',
    how = 'left')
result = pd.merge(result,
    data_process[['Borough', 'Level_labels']],
    left_on = 'Borough',
    right_on = 'Borough',
    how = 'left')
result = result.drop(['Clusters'], axis=1)
result.head(12)
```

| | 街区 | 平均房价 | 纬度 | 经度 | 集群标签 | 集群 | 第一常见场所 | 第二常见场所 | 第三常见场所 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | CentroStorico | 7817 | 41.898200 | 12.477300 | 1.0 | 1.0 | Italian Restaurant | Plaza | Ice Cream Shop |
| 1 | Caracalla | 6910 | 41.879400 | 12.493100 | 1.0 | 1.0 | Park | Performing Arts Venue | Plaza |
| 2 | Flaminio | 5622 | 42.191900 | 12.472500 | NaN | NaN | NaN | NaN | NaN |
| 3 | Trastevere | 5435 | 41.884800 | 12.470400 | 1.0 | 1.0 | Italian Restaurant | Pizza Place | Café |
| 4 | Della Vittoria | 5137 | 41.918200 | 12.463900 | 1.0 | 1.0 | Italian Restaurant | Café | Pizza Place |
| 5 | Trieste | 4884 | 45.649500 | 13.776800 | 1.0 | 1.0 | Café | Italian Restaurant | Plaza |
| 6 | Bologna | 4531 | 44.498955 | 11.327500 | 1.0 | 1.0 | Italian Restaurant | Bar | Pizza Place |
| 7 | CorsoFrancia | 4289 | 45.076734 | 7.667100 | 1.0 | 1.0 | Italian Restaurant | Café | Pizza Place |
| 8 | Termini | 4107 | 41.901100 | 12.501200 | 1.0 | 1.0 | Hotel | Italian Restaurant | Plaza |

| | 街区 | 平均房价 | 纬度 | 经度 | 集群标签 | 集群 | 第一常见场所 | 第二常见场所 | 第三常见场所 | 第四常见场所 |
|---|---|---|---|---|---|---|---|---|---|---|
| 9 | Camilluccia | 4099 | 43.968130 | 12.662350 | 0.0 | 0.0 | Nightclub | Wine Shop | Flea Market | Coffee Shop |
| 10 | Balduina | 4000 | 41.920000 | 12.442100 | 1.0 | 1.0 | Italian Restaurant | Hotel | Spa | Coffee Shop |
| 11 | GregorioVII | 3972 | 41.893348 | 12.435962 | 1.0 | 1.0 | Pizza Place | Hotel | Café | Breakfast Spot |

看起来集群 0，Camilluccia，仍然非常有吸引力，因为其房价处于中等水平。

而且附近其他类型的餐厅竞争非常少！

最后，让我们使用 Folium 库来可视化最终的聚类结果，该库非常适合可视化地理空间地图——正如本章前面提到的。

```python
import math
map_clusters = folium.Map(location=[latitude, longitude], zoom_start=9.5)
```

我们在下面的代码中设置地图的配色方案。你可以根据自己的喜好调整颜色和格式——正如之前使用 Python 绘制其他可视化图表时提到的。

```python
x = np.arange(kclusters)
ys = [i+x+(i*x)**2 for i in range(kclusters)]
colors_array = cm.rainbow(np.linspace(0, 1, len(ys)))
rainbow = [colors.rgb2hex(i) for i in colors_array]
```

你还可以在地图上添加标记来标记每个行政区：

```python
markers_colors = []
for lat, lon, poi, cluster, join, cluster_number, label in zip(result['Latitude'], result['Longitude'], result['Borough'], result['Labels'], result['Join'], result['Cluster Labels'], result['Level_labels']):
    label = folium.Popup(str(poi) + " / " + str(cluster) + "-" + str(label) + " / " + str(join), parse_html=True)
    if (math.isnan(cluster_number)== False):
        folium.CircleMarker(
            [lat, lon],
            radius=5,
            color= rainbow[int(cluster_number-1)],
            popup=label,
            fill_color = rainbow[int(cluster_number-1)],
            fill_opacity=1).add_to(map_clusters)
map_clusters
```

作为本次分析的总结，我们使用了一个包含罗马不同街区名称、平均房价以及这些街区经纬度坐标的数据集。我们进一步通过使用 Foursquare API 来增强这个数据集，引入了每个街区最常见场所的详细信息。

然后，我们使用了 K-均值算法和肘部法则，建议将数据整体划分为 2 个聚类，其中 Camillucia 街区最终属于聚类 0，其余街区属于聚类 1。当我们分析每个街区最常见的场所时，也变得相当明显：虽然聚类 1 中有几家意大利餐厅和其他社交场所如咖啡馆和酒店，但聚类 0 主要拥有夜总会和酒吧。

当我们进一步通过叠加房地产价格来可视化数据时，从商业投资的角度来看，聚类 0 看起来更具吸引力，因为房地产价格处于中等销售价格区间。

基于以上分析，我们得出的建议是：聚类 0（Camillucia 街区）是商业投资的一个好选择，更具体地说，是开设一家意大利餐厅或披萨店，因为对于夜总会顾客来说，餐饮场所的竞争极少甚至没有，而且房地产价格处于中等水平。

## 用例 9 – 创建推荐系统

推荐系统是当今世界机器学习应用最广泛的领域之一。在这里，技术与营销和心理学相结合，以找到消费者与产品之间的最佳匹配。我们所有人都有使用推荐系统的经验：

- **YouTube** 推荐我们喜欢的视频
- **Spotify** 根据我们之前听过的歌曲制作播放列表
- **Netflix** 根据我们之前观看的内容或其他类似用户的喜好推荐电影
- **Facebook** 根据我们之前的搜索历史展示广告
- **Amazon** 根据之前的购买记录展示我们可能会购买的产品，或者其他用户经常与我们当前购买的产品一起购买的产品
- **Instagram** 根据我们的兴趣（通过点赞和搜索历史监控）选择向我们展示热门照片

每个使用推荐系统的应用程序都使用不同的方法来形成推荐。一个推荐系统需要以下要素：

1. **用户**
2. **物品**（YouTube 上的视频、Spotify 上的歌曲、Instagram 上的照片等）
3. 用户的**活动**（点赞、购买等）

在本章中，我们将使用来自 Netflix 2019 年片单的 Kaggle 公共数据集，来确定如何根据用户的观看模式和平台上可用的内容来推荐电影。

与前面的章节一样，本章使用的这个数据集和代码将通过本书后面的下载链接提供给您。

我们将从导入必要的库开始：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import matplotlib.pyplot as plt
```

然后加载数据集：

```python
netflix_overall=pd.read_csv("netflix_titles.csv")
netflix_overall.head()
```

| | show_id | type | title | director | cast | country | date_added | release_year | rating | duration | listed_in | description |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | s1 | TV Show | 3% | NaN | João Miguel, Bianca Comparato, Michel Gomes, R... | Brazil | August 14, 2020 | 2020 | TV-MA | 4 Seasons | International TV Shows, TV Dramas, TV Sci-Fi &... | In a future where the elite inhabit an island ... |
| 1 | s2 | Movie | 7:19 | Jorge Michel Grau | Demián Bichir, Héctor Bonilla, Oscar Serrano... | Mexico | December 23, 2016 | 2016 | TV-MA | 93 min | Dramas, International Movies | After a devastating earthquake hits Mexico Cit... |
| 2 | s3 | Movie | 23:59 | Gilbert Chan | Tedd Chan, Stella Chung, Henley Hii, Lawrence... | Singapore | December 20, 2018 | 2011 | R | 78 min | Horror Movies, International Movies | When an army recruit is found dead, his fellow... |
| 3 | s4 | Movie | 9 | Shane Acker | Elijah Wood, John C. Reilly, Jennifer Connelly... | United States | November 16, 2017 | 2009 | PG-13 | 80 min | Action & Adventure, Independent Movies, Sci-Fi... | In a postapocalyptic world, rag-doll robots hi... |
| 4 | s5 | Movie | 21 | Robert Luketic | Jim Sturgess, Kevin Spacey, Kate Bosworth, Aar... | United States | January 1, 2020 | 2008 | PG-13 | 123 min | Dramas | A brilliant group of students become card-coun... |

让我们统计一下 Netflix 数据集中所有变量的数量：

```python
netflix_overall.count()
```

**输出：**

```
show_id         7787
type            7787
title           7787
director        5398
cast            7069
country         7280
date_added      7777
release_year    7787
rating          7780
duration        7787
listed_in       7787
description     7787
dtype: int64
```

让我们为电视剧和电影创建特定的变量，以便进一步探索：

```python
netflix_shows=netflix_overall[netflix_overall['type']=='TV Show']
netflix_movies=netflix_overall[netflix_overall['type']=='Movie']
```

我们现在可以使用 seaborn 库绘制电视剧与电影的条形图进行可视化比较：

```python
sns.set(style="darkgrid")
ax = sns.countplot(x="type", data=netflix_overall, palette="Set1")
```

In [4]: #让我们为电视剧和电影创建特定变量以便进一步探索
netflix_shows=netflix_overall[netflix_overall['type']=='TV Show']
netflix_movies=netflix_overall[netflix_overall['type']=='Movie']

In [6]: #我们现在可以通过使用seaborn库绘制电视剧与电影的条形图来进行视觉比较
sns.set(style="darkgrid")
ax = sns.countplot(x="type", data=netflix_overall, palette="Set1")

![](img/9bd103cedd7c150d9077d85acfaae6b7_137_0.png)

从上述分析可以明显看出，Netflix平台上的电影数量多于电视剧。
现在假设我们想知道在Netflix平台上发布新内容的最佳时间是什么时候。为此，我们将创建一个热力图，该图以年份为x轴，发布月份为y轴，显示剧集的发布情况，以确定新内容发布最繁忙和最空闲的月份。
注意：下面的大部分代码用于格式化图表以及设置绘图的颜色、字体和大小。你可以通过更改代码中的参数来根据自己的喜好进行调整。

netflix_date = netflix_shows[['date_added']].dropna()
netflix_date['year'] = netflix_date['date_added'].apply(lambda x : x.split(', ')[-1])
netflix_date['month'] = netflix_date['date_added'].apply(lambda x : x.lstrip().split(' ')[0])
month_order = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'][::-1]

df = netflix_date.groupby('year')['month'].value_counts().unstack().fillna(0)[month_order].T
plt.figure(figsize=(9, 8), dpi=250)
plt.pcolor(df, cmap='YlGnBu_r', edgecolors='white', linewidths=2)
plt.xticks(np.arange(0.5, len(df.columns), 1), df.columns, fontsize=7, fontfamily='serif')
plt.yticks(np.arange(0.5, len(df.index), 1), df.index, fontsize=7, fontfamily='serif')
plt.title('Netflix Launching New Content', fontsize=12, fontfamily='calibri', fontweight='bold', position=(0.20, 1.0+0.02))
cbar = plt.colorbar()
cbar.ax.tick_params(labelsize=8)
cbar.ax.minorticks_on()
plt.show()

#从上述分析可以明显看出，Netflix平台上的电影数量多于电视剧。
#现在假设我们想知道在Netflix平台上发布新内容的最佳时机是什么时候

netflix_date = netflix_shows[['date_added']].dropna()
netflix_date['year'] = netflix_date['date_added'].apply(lambda x : x.split(', ')[-1])
netflix_date['month'] = netflix_date['date_added'].apply(lambda x : x.lstrip().split(' ')[0])

month_order = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December']
df = netflix_date.groupby('year')['month'].value_counts().unstack().fillna(0)[month_order].T
plt.figure(figsize=(9, 8), dpi=250)
plt.pcolor(df, cmap='YlGnBu_r', edgecolors='white', linewidths=2)
plt.xticks(np.arange(0.5, len(df.columns), 1), df.columns, fontsize=7, fontfamily='serif')
plt.yticks(np.arange(0.5, len(df.index), 1), df.index, fontsize=7, fontfamily='serif')

plt.title('Netflix Launching New Content', fontsize=12, fontfamily='calibri', fontweight='bold', position=(0.20, 1.0+0.02))
cbar = plt.colorbar()

cbar.ax.tick_params(labelsize=8)
cbar.ax.minorticks_on()
plt.show()

![](img/9bd103cedd7c150d9077d85acfaae6b7_139_0.png)

从上面的热力图来看，2019年的1月、4月至6月以及12月是内容相对较少的月份，因此可能是发布新内容的良好时机。现在让我们分析电影评级及其相对分布。

plt.figure(figsize=(12,10))
sns.set(style="whitegrid")
ax = sns.countplot(x="rating", data=netflix_movies, palette="Set1", \
order=netflix_movies['rating'].value_counts().index[0:15])

In [13]: #从上面的热力图来看，2019年的1月、4月至6月以及12月是内容相对较少的月份
#因此可能是发布新内容的良好时机

#现在让我们分析电影评级及其相对分布

plt.figure(figsize=(12,10))
sns.set(style="whitegrid")
ax = sns.countplot(x="rating", data=netflix_movies, palette="Set1", \
order=netflix_movies['rating'].value_counts().index[0:15])

![](img/9bd103cedd7c150d9077d85acfaae6b7_140_0.png)

根据上述比较，被评为MA、14+或R级的成熟内容超过了更家庭友好和PG级的内容。现在让我们看看哪些年份发布的内容最多。

plt.figure(figsize=(11,9))
sns.set(style="whitegrid")
ax = sns.countplot(y="release_year", data=netflix_movies, palette="Set1", \
order=netflix_movies['release_year'].value_counts().index[0:15])

#根据上述比较，被评为MA、14+或R级的成熟内容超过了更家庭友好和PG级的内容
#现在让我们看看哪些年份发布的内容最多

plt.figure(figsize=(11,9))
sns.set(style="whitegrid")
ax = sns.countplot(y="release_year", data=netflix_movies, palette="Set1", \
order=netflix_movies['release_year'].value_counts().index[0:15])

![](img/9bd103cedd7c150d9077d85acfaae6b7_141_0.png)

根据上述比较，2017年和2018年发布的内容最多。我们还可以分析Netflix上电影的平均时长。

netflix_movies['duration']=netflix_movies['duration'].str.replace(' min','')
netflix_movies['duration']=netflix_movies['duration'].astype(str).astype(int)
netflix_movies['duration']

In [15]: #根据上述比较，2017年和2018年发布的内容最多
#现在让我们分析Netflix上电影的平均时长
netflix_movies['duration']=netflix_movies['duration'].str.replace(' min','')
netflix_movies['duration']=netflix_movies['duration'].astype(str).astype(int)
netflix_movies['duration']

Out[15]: 1       93
2       78
3       80
4      123
6       95
...
7781    88
7782    99
7783   111
7784    44
7786    90
Name: duration, Length: 5377, dtype: int32

sns.set(style="whitegrid")
sns.kdeplot(data=netflix_movies['duration'], shade=False)

In [16]: sns.set(style="whitegrid")
sns.kdeplot(data=netflix_movies['duration'], shade=False)
Out[16]: <matplotlib.axes._subplots.AxesSubplot at 0x232a70d3188>

![](img/9bd103cedd7c150d9077d85acfaae6b7_142_0.png)

根据上图，Netflix上电影的平均时长在80到150分钟之间。现在让我们使用词云库生成电影最常见类型的词云。

from wordcloud import WordCloud, STOPWORDS, ImageColorGenerator
from PIL import Image
from collections import Counter
genres=list(netflix_movies['listed_in'])
gen=[]
for i in genres:
    i=list(i.split(','))
    for j in i:
        gen.append(j.replace(' ',''))
g=Counter(gen)
text = list(set(gen))
plt.rcParams['figure.figsize'] = (13, 13)

在下面的代码中，我们通过选择背景颜色和词云中显示的最大单词数来格式化词云：

wordcloud = WordCloud(max_words=1000000,background_color="white").generate(str(text))
plt.imshow(wordcloud,interpolation="bilinear")
plt.axis("off")
plt.show()

#根据上图，Netflix上电影的平均时长在80到150分钟之间
#现在让我们使用词云库生成电影最常见类型的词云
from wordcloud import WordCloud, STOPWORDS, ImageColorGenerator
from PIL import Image

from collections import Counter

genres=list(netflix_movies['listed_in'])
gen=[]

for i in genres:
    i=list(i.split(','))
    for j in i:
        gen.append(j.replace(' ',''))
g=Counter(gen)
text = list(set(gen))
plt.rcParams['figure.figsize'] = (13, 13)

#为词云分配形状
wordcloud = WordCloud(max_words=1000000,background_color='white').generate(str(text))

plt.imshow(wordcloud,interpolation='bilinear')
plt.axis('off')
plt.show()

![](img/9bd103cedd7c150d9077d85acfaae6b7_144_0.png)

根据上面的词云，剧情片、邪典电影和音乐剧似乎是Netflix上最常见的电影类型。为了全面覆盖，让我们为电视剧生成一个类似的词云。

genres=list(netflix_shows['listed_in'])
gen=[]
for i in genres:
    i=list(i.split(','))for j in i:
    gen.append(j.replace(' ',''))
g=Counter(gen)
from wordcloud import WordCloud, STOPWORDS, ImageColorGenerator
text = list(set(gen))
wordcloud = WordCloud(max_words=1000000,background_color="white").generate(str(text))
plt.rcParams['figure.figsize'] = (13, 13)
plt.imshow(wordcloud,interpolation="bilinear")
plt.axis("off")
plt.show()

#根据上面的词云图，可以看出剧情片、邪典电影和音乐剧是Netflix上最常见的电影类型
#现在让我们为电视剧生成一个类似的词云图

genres=list(netflix_shows['listed_in'])
gen=[]

for i in genres:
    i=list(i.split(','))
    for j in i:
        gen.append(j.replace(' ',''))
g=Counter(gen)

from wordcloud import WordCloud, STOPWORDS, ImageColorGenerator

text = list(set(gen))

wordcloud = WordCloud(max_words=1000000,background_color="white").generate(str(text))
plt.rcParams['figure.figsize'] = (13, 13)
plt.imshow(wordcloud,interpolation="bilinear")
plt.axis("off")
plt.show()

根据上面的词云图，动作片、冒险片、国际片和悬疑片是该平台上最常见的电视剧类型。既然我们已经分析了Netflix电影和电视剧的类型、时长和内容长度，现在让我们创建自己的推荐系统，为用户推荐Netflix内容。

为此，我们将使用SKLearn库中的TFidVectorizer，该库内置了推荐系统算法。TF-IDF（词频-逆文档频率）分数是一个词在文档中出现的频率，通过其出现的文档数量进行降权处理。这样做是为了降低在剧情概述中频繁出现的词语的重要性，从而降低它们在计算最终相似度分数时的显著性。

```
from sklearn.feature_extraction.text import TfidfVectorizer
```

我们通过移除停用词和空值对文本进行一些数据清洗。停用词通常在自然语言处理之前被过滤掉。这些是任何语言中最常见的词，如冠词、介词、代词和连词，它们对正在分析的文本没有增加太多信息。

```
tfidf = TfidfVectorizer(stop_words='english')
netflix_overall['description'] = netflix_overall['description'].fillna('')
```

然后我们通过拟合和转换数据来构建所需的TF-IDF矩阵：

```
tfidf_matrix = tfidf.fit_transform(netflix_overall['description'])
```

最后输出tfidf_matrix的形状：

```
tfidf_matrix.shape
```

为了生成我们的推荐，我们将使用余弦相似度分数。余弦相似度衡量内积空间中两个向量之间的相似性。它通过两个向量之间夹角的余弦值来衡量，并确定两个向量是否大致指向同一方向。它使用欧几里得点积公式（如下所示）来寻找两个向量A和B各分量之间的相似性。它通常用于文本分析中衡量文档相似性，并且计算相对简单且计算效率高。

以下是计算余弦相似度矩阵的代码，以及一个名为‘get_recommendations’的函数，我们可以使用它根据用户之前的观看习惯生成推荐。

我们首先导入linear_kernel来计算余弦相似度矩阵：

```
from sklearn.metrics.pairwise import linear_kernel
cosine_sim = linear_kernel(tfidf_matrix, tfidf_matrix)
indices = pd.Series(netflix_overall.index, index=netflix_overall['title']).drop_duplicates()
```

然后我们定义获取推荐的函数：

```
def get_recommendations(title, cosine_sim=cosine_sim):
    idx = indices[title]
```

首先，我们获取所有电影与该电影的成对相似度分数：

```
sim_scores = list(enumerate(cosine_sim[idx]))
```

然后我们根据相似度分数对电影进行排序：

```
sim_scores = sorted(sim_scores, key=lambda x: x[1], reverse=True)
```

我们将其缩小到获取前10部最相似电影的分数：

```
sim_scores = sim_scores[1:11]
```

并获取电影索引：

```
movie_indices = [i[0] for i in sim_scores]
```

最后，我们返回前10部最相似的电影：

```
return netflix_overall['title'].iloc[movie_indices]
```

```
#为了生成我们的推荐，我们将使用余弦相似度分数。余弦相似度衡量内积空间中两个向量之间的相似性。
#它通过两个向量之间夹角的余弦值来衡量，并确定两个向量是否大致指向同一方向。
#它通常用于文本分析中衡量文档相似性，并且计算相对简单且计算效率高

### 导入 linear_kernel
from sklearn.metrics.pairwise import linear_kernel

### 计算余弦相似度矩阵
cosine_sim = linear_kernel(tfidf_matrix, tfidf_matrix)

indices = pd.Series(netflix_overall.index, index=netflix_overall['title']).drop_duplicates()

def get_recommendations(title, cosine_sim=cosine_sim):
    idx = indices[title]

    # 获取所有电影与该电影的成对相似度分数
    sim_scores = list(enumerate(cosine_sim[idx]))

    # 根据相似度分数对电影进行排序
    sim_scores = sorted(sim_scores, key=lambda x: x[1], reverse=True)

    # 获取前10部最相似电影的分数
    sim_scores = sim_scores[1:11]

    # 获取电影索引
    movie_indices = [i[0] for i in sim_scores]

    # 返回前10部最相似的电影
    return netflix_overall['title'].iloc[movie_indices]
```

既然我们已经定义了推荐方法，让我们看看如果我们最喜欢的电影是《黑客帝国》，我们会得到什么类型的推荐。

```
get_recommendations('The Matrix')
```

```
Out[24]: 6396    The Girl with the Dragon Tattoo
3                                      9
4927              Power Rangers Beast Morphers
5537                    Shakti: The Power
2651                              Haunted
5527                            Sextuplets
566                                  Ares
7094                            Time Please
5554    She-Ra and the Princesses of Power
2512                              Grand Army
Name: title, dtype: object
```

有趣...那么如果我们最喜欢的电视剧是《绝命毒师》呢。

```
get_recommendations('Breaking Bad')
```

```
Out[29]: 6156          The Book of Sun
3056          Iron Ladies
394           Alice Junior
1782          Dismissed
380           Alexa & Katie
6357          The Five Venoms
6850          The School of Mischief
6659          The Mess You Leave Behind
4700          Ouran High School Host Club
5954          Taare Zameen Par
Name: title, dtype: object
```

就是这样，各位！一个从零开始创建我们自己的推荐系统的简单方法！恭喜你现在已经了解了现实世界中所有常见的数据科学用例，并且应该对掌握人工智能后应对这个崭新世界充满信心！

## 后记

哇！多么精彩的旅程！感谢你阅读本书中的数据科学用例以及如何在现实世界中应用它们！

你学习了最常见的日常Python和预测分析应用，包括：

- 用例1 – 网页抓取，从相关网站获取所需数据并将其格式化为数据框以进行进一步分析
- 用例2 – 图像处理，分析和格式化图片以进行模式识别
- 用例3 – 不同文件类型处理，以应对任何数据整理挑战
- 用例4 – 发送和接收电子邮件以实现活动自动化
- 用例5 – 时间扭曲，比较不同时间尺度的数据
- 用例6 – 时间序列分析和预测，基于历史预测未来！
- 用例7 – 金融欺诈分析，确定识别此类案件所需的特征
- 用例8 – 处理地理空间数据以进行机会分析
- 用例9 – 推荐系统开发，了解Netflix的工作原理

而你通过使用可随时下载的实践代码示例完成了所有这些（参见免费赠礼章节以获取更多详情）。

另外，如果您尚未阅读，请务必查看本系列前两本畅销书：

本系列[第一本畅销书《Python机器学习终极分步指南》](http://mybook.to/MachineLearningPython)将助您开启学习之旅，书中包含设置Python的分步说明，介绍基础语法、数据结构和数据清洗。随后，它将引导您通过一个真实案例，从零开始创建机器学习预测模型！如需购买本书，请点击此链接跳转至您当地的亚马逊网站：[http://mybook.to/MachineLearningPython](http://mybook.to/MachineLearningPython)。

本系列[第二本畅销书《Python深度学习终极分步指南》](http://mybook.to/DeepLearningPython)深入探讨神经网络概念。它进一步区分了机器学习模型与深度学习模型，并作为额外福利，向您展示如何在云端大规模部署和优化模型！如需购买本书，请点击此链接跳转至您当地的亚马逊网站：[http://mybook.to/DeepLearningPython](http://mybook.to/DeepLearningPython)。

如果您已通读这三本书，那么在掌握机器学习、深度学习和数据科学领域方面将势不可挡！祝您在职业发展道路上一切顺利！

## 发表您的评论

您的评论将帮助我改进本书及未来内容，也将帮助其他读者找到本书！
再次感谢您购买本书及持续的支持！

## 网站与免费礼物（下载代码）！

请别见外，欢迎访问我的网站：[https://daneyalauthor.com/datascience](https://daneyalauthor.com/datascience)。您可以通过上述链接下载本书中使用的代码和数据集。

## 参考资料

1. 内容最丰富的机器学习网站之一：Machine Learning, Medium。https://medium.com/topic/machine-learning
2. 详细教程与文章：Learn Machine learning, artificial intelligence, business analytics, data science, big data, data visualizations tools and techniques, Analytics Vidhya。https://www.analyticsvidhya.com/
3. 机器学习博客与代码：Machine Learning Mastery。https://machinelearningmastery.com/
4. 使用Jupyter notebook开始编码：Running the Jupyter Notebook, Running the Jupyter Notebook - Jupyter/IPython Notebook Quick Start Guide 0.1 documentation https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html
5. 编码时查阅Python文档：Latest Python documentation：https://www.python.org/doc/
6. 遇到困难时，用谷歌搜索问题，并务必查看Stack Overflow：Where Developers Learn, Share, & Build Careers, Stack overflow。https://stackoverflow.com/
7. 包含编码挑战和公共数据集的机器学习社区：Your Machine Learning and Data Science Community, Kaggle。https://www.kaggle.com/

本书中使用的公共数据集遵循知识共享许可协议：

- **时间序列预测：电子商务每日订单数据**
  - https://www.kaggle.com/jyesawtellrickson/ecommerce-bookings-data?select=ecommerce_data.csv
- **欺诈分析：用于欺诈检测的合成金融数据集**
  - https://www.kaggle.com/ealaxi/paysim1
- **Netflix电影与电视节目**
  - https://www.kaggle.com/shivamb/netflix-shows?select=netflix_titles.csv