# 营销分析数据科学：使用 Python 通过数据分析制定杀手级营销策略的实用指南




## 前言

## 关于本书

释放数据的力量，以实现您的营销目标——这是一本关于商业数据科学的实用指南。

本书将帮助您开启成为营销分析大师的旅程。您将使用相关数据集，并通过解决模拟真实市场分析项目的引人入胜的练习和活动来构建您的实践技能。

您将学习像数据科学家一样思考，构建解决问题的能力，并发现如何以新的方式审视数据，以提供商业洞察并做出明智的数据驱动决策。

除了学习如何清理、探索和可视化数据外，您还将实现机器学习算法并构建模型以进行预测。在学习本书的过程中，您将使用Python工具来分析销售数据、可视化广告数据、预测收入、解决客户流失问题，并实施客户细分以理解客户行为。

第二版已更新，包含新的案例研究，为您的营销分析之旅带来更具应用导向的方法。代码也已更新，以支持本书中使用的最新版本的Python和流行的数据科学库。实践练习和活动也进行了重新设计，以帮助您应对营销分析师需要解决的实际问题。这将向您展示如何为大小企业创造可衡量的影响。

读完本书后，您将具备实施数据科学和机器学习技术的知识、技能和信心，以更好地理解您的营销数据并改进决策。

## 关于作者

*Mirza Rahim Baig* 是一位热衷解决问题的人，他使用深度学习和人工智能来解决复杂的商业问题。他在利用数据创造价值方面拥有超过十年的经验，精通利用最新的机器学习和AI技术，熟练处理营销、客户体验、目录、供应链和其他电子商务子领域的非结构化和结构化数据。Rahim也是一位教师——为各种学习平台设计、创建和教授数据科学课程。他喜欢将复杂的事物变得易于理解。他也是 *《深度学习工作坊》* 的作者，这是一本帮助您开启深度学习之旅并构建自己的下一代深度学习模型的实践指南。

*Gururajan Govindan* 是一位数据科学家、内部创业者和培训师，拥有超过七年在金融和保险等领域的经验。他也是 *《数据分析工作坊》* 的作者，这是一本专注于数据分析的书籍。他以在数据驱动决策和使用Python进行机器学习方面的专业知识而闻名。

*Vishwesh Ravi Shrimali* 毕业于BITS Pilani，主修机械工程。他对编程和人工智能有着浓厚的兴趣，并将这种兴趣应用于机械工程项目中。他还撰写了多篇关于OpenCV、深度学习和计算机视觉的博客。在不写博客或从事项目时，他喜欢长时间散步或弹奏他的原声吉他。他也是 *《计算机视觉工作坊》* 的作者，这是一本专注于OpenCV及其在现实场景中应用的书籍；以及 *《OpenCV机器学习（第2版）》* ——该书介绍了如何将OpenCV用于机器学习应用。

## 本书适合谁

这本营销书籍适合任何想要学习如何使用Python进行前沿营销分析的人。无论您是希望进入营销领域的开发者，还是希望学习更复杂工具和技术的营销分析师，本书都将引导您走上正确的道路。要完成本书提供的练习和活动，需要具备基本的Python先验知识。

## 关于各章节

第1章，*数据准备与清理*，通过真实案例教授您与数据清理相关的技能以及各种数据预处理技术。

第2章，*数据探索与可视化*，教授您如何借助各种聚合技术以及使用Matplotlib和Seaborn进行可视化来探索和分析数据。

第3章，*无监督学习与客户细分*，教授您客户细分——这是营销领域数据科学专业人员最重要的技能之一。您将学习如何使用scikit-learn进行机器学习以执行客户细分。您还将学习从商业角度评估细分市场。

第4章，*评估和选择最佳细分方法*，扩展您的技能库，涵盖各种高级聚类技术，并教授评估聚类性能的原则性数值方法。

第5章，*使用线性回归预测客户收入*，通过介绍回归并使用scikit-learn以实践方式教授简单线性回归，让您开始数量预测建模。

第6章，*评估回归模型的更多工具和技术*，深入探讨回归技术，以及可用的不同正则化方法以防止过拟合。您还将发现可用于识别模型性能的各种评估指标。

第7章，*监督学习：预测客户流失*，以客户流失预测问题作为贯穿本章的核心问题陈述，涵盖不同的分类算法及其使用scikit-learn的实现。

第8章，*微调分类算法*，介绍支持向量机和基于树的分类器，以及分类算法的评估指标。您还将了解超参数调优的过程，这将帮助您使用这些算法获得更好的结果。

第9章，*多分类算法*，介绍多分类问题陈述以及可用于解决此类问题的分类器。您将详细了解不平衡数据集及其处理方法。您还将发现scikit-learn中为这些分类器提供的微观和宏观评估指标。

## 约定

文本中的代码词、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL 和用户输入均以下列格式显示：

"**df.head(n)** 将返回 DataFrame 的前 **n** 行。如果未传递 **n**，则该函数默认将 **n** 视为 **5**。"

您在屏幕上看到的单词，例如菜单或对话框中的单词，也以相同格式出现。

代码块设置如下：

```
sales = pd.read_csv("sales.csv")
sales.head()
```

新的重要单词显示如下："**箱线图**用于描述数值数据的分布，主要用于比较"。

代码片段的关键部分加粗显示如下：

```
df1 = pd.read_csv("**timeSpent.csv**")
```

## 代码呈现

跨多行的代码行使用反斜杠（\）进行拆分。执行代码时，Python 将忽略反斜杠，并将下一行的代码视为当前行的直接延续。

例如，

```
df = pd.DataFrame({'Currency': pd.Series(['USD','EUR','GBP']),\n                   'ValueInINR': pd.Series([70, 89, 99])})

df = pd.DataFrame.from_dict({'Currency': ['USD','EUR','GBP'],\n                             'ValueInINR':[70, 89, 99]})
df.head()
```

注释被添加到代码中以帮助解释特定的逻辑部分。单行注释使用 # 符号表示，如下所示：

```
# Importing the matplotlib library
import matplotlib.pyplot as plt

#Declaring the color of the plot as gray
plt.bar(sales['Product line'], sales['Revenue'], color='gray')
```

多行注释使用方式如下：

```
"""
Importing classification report and confusion matrix from
sklearn metrics
"""
from sklearn.metrics import classification_report
from sklearn.metrics import precision_recall_fscore_support
```

## 最低硬件要求

为了获得最佳体验，我们建议使用以下硬件配置：

- 处理器：双核或更高
- 内存：4 GB RAM
- 存储：10 GB 可用空间

## 下载代码包

从 GitHub 下载代码文件：[https://packt.link/59F3X](https://packt.link/59F3X)。请参考这些代码文件获取完整的代码包。此处的文件包含每章的练习、活动和一些中间代码。当您遇到困难时，这可以作为有用的参考。

在 GitHub 仓库页面上，您可以点击绿色的 **Code** 按钮，然后点击 **Download ZIP** 选项，将完整的代码作为 ZIP 文件下载到您的磁盘（参见 *图 0.1*）。然后，您可以将这些代码文件解压到您选择的文件夹中，例如 **C:\Code**。

![](img/389bbabc92eedb1411d3fb01f85446d7_18_0.png)

图 0.1：GitHub 上的下载 ZIP 选项

在您的系统上，解压后的 ZIP 文件应包含 GitHub 仓库中的所有文件：

![](img/389bbabc92eedb1411d3fb01f85446d7_18_1.png)

图 0.2：GitHub 代码目录结构（Windows 资源管理器）

## 设置您的环境

在详细探索本书之前，您需要设置特定的软件和工具。在以下部分，您将了解如何操作。

## 在您的系统上安装 Anaconda

本书中所有练习和活动的代码都可以使用 Jupyter Notebooks 执行。您首先需要安装 Anaconda Navigator，这是一个您可以访问 Jupyter Notebooks 的界面。Anaconda Navigator 将作为 Anaconda Individual Edition 的一部分安装，这是一个适用于 Windows、macOS 和 Linux 的开源 Python 分发平台。安装 Anaconda 也会安装 Python。请访问 [https://www.anaconda.com/distribution/](https://www.anaconda.com/distribution/)。

1.  从打开的页面中，点击 **Download** 按钮（由 1 标注）。确保您下载的是 **Individual Edition**。

![](img/389bbabc92eedb1411d3fb01f85446d7_19_0.png)

2.  安装程序应立即开始下载。网站将默认根据您的系统配置选择安装程序。如果您希望下载适用于不同操作系统（Windows、macOS 或 Linux）和系统配置（32 位或 64 位）的 Anaconda，请点击框底部的 **Get Additional Installers** 链接（参见 *图 0.3*）。页面应滚动到一个部分（参见 *图 0.4*），让您根据所需的操作系统和配置从各种选项中进行选择。对于本书，建议您使用最新版本的 Python（3.8 或更高版本）。

![](img/389bbabc92eedb1411d3fb01f85446d7_20_0.png)

图 0.4：根据操作系统下载 Anaconda 安装程序

3.  按照屏幕上显示的安装步骤操作。

![](img/389bbabc92eedb1411d3fb01f85446d7_20_1.png)

图 0.5：Anaconda 设置

4.  在 Windows 上，如果您以前从未在系统上安装过 Python，您可以选择提示您将 Anaconda 添加到 **PATH** 的复选框。这将允许您从默认命令提示符运行 Anaconda 特定的命令（如 **conda**）。如果您已安装 Python 或以前安装过早期版本的 Anaconda，建议您取消选中该复选框（您可以改为从 Anaconda Prompt 应用程序运行 Anaconda 命令）。安装可能需要一段时间，具体取决于您的系统配置。

![](img/389bbabc92eedb1411d3fb01f85446d7_21_0.png)

**图 0.6：Anaconda 安装步骤**

有关更详细的说明，您可以参考官方文档：Linux 请点击此链接（[https://docs.anaconda.com/anaconda/install/linux/](https://docs.anaconda.com/anaconda/install/linux/)），macOS 使用此链接（[https://docs.anaconda.com/anaconda/install/mac-os/](https://docs.anaconda.com/anaconda/install/mac-os/)），Windows 使用此链接（[https://docs.anaconda.com/anaconda/install/windows/](https://docs.anaconda.com/anaconda/install/windows/)）。

5.  要检查 Anaconda Navigator 是否正确安装，请在您的应用程序中查找 **Anaconda Navigator**。查找具有以下图标的应用程序。根据您的操作系统，图标的外观可能略有不同。

![](img/389bbabc92eedb1411d3fb01f85446d7_22_0.png)

**图 0.7：Anaconda Navigator 图标**

您也可以使用操作系统的搜索功能搜索该应用程序。例如，在 Windows 10 上，您可以使用 *Windows 键* + *S* 组合键并输入 **Anaconda Navigator**。在 macOS 上，您可以使用 Spotlight 搜索。在 Linux 上，您可以打开终端并输入 **anaconda-navigator** 命令，然后按 *回车* 键。

![](img/389bbabc92eedb1411d3fb01f85446d7_22_1.png)

**图 0.8：在 Windows 10 上搜索 Anaconda Navigator**

有关如何验证 Anaconda Navigator 是否已安装的详细步骤，请参考以下链接：[https://docs.anaconda.com/anaconda/install/verify-install/](https://docs.anaconda.com/anaconda/install/verify-install/)。

6.  点击图标打开 Anaconda Navigator。首次加载可能需要一段时间，但成功安装后，您应该会看到类似的屏幕：

![](img/389bbabc92eedb1411d3fb01f85446d7_23_0.png)

**图 0.9：Anaconda Navigator 屏幕**

如果您对安装过程有更多疑问，可以参考 Anaconda 文档中的常见问题列表：[https://docs.anaconda.com/anaconda/user-guide/faq/](https://docs.anaconda.com/anaconda/user-guide/faq/)。

## 启动 Jupyter Notebook

Anaconda Navigator 打开后，您可以从此屏幕启动 Jupyter Notebook 界面。以下步骤将向您展示如何操作：

1.  打开 Anaconda Navigator。您应该会看到以下屏幕：

![](img/389bbabc92eedb1411d3fb01f85446d7_24_0.png)

图 0.10：Anaconda Navigator 屏幕

2.  现在，点击 **Jupyter Notebook** 面板下的 **Launch**，在您的本地系统上启动笔记本界面。

![](img/389bbabc92eedb1411d3fb01f85446d7_24_1.png)

图 0.11：Jupyter notebook 启动选项

3. 点击**Launch**按钮后，你会注意到尽管前一个截图中显示的窗口没有任何变化，但你的默认浏览器中会打开一个新标签页。这就是**Notebook Dashboard**。默认情况下，它会打开你的根文件夹。对于Windows用户，这个路径类似于`C:\Users\<username>`。在macOS和Linux上，则是`/home/<username>/`。

![](img/389bbabc92eedb1411d3fb01f85446d7_25_0.png)

请注意，你也可以通过在终端或命令提示符中运行命令`jupyter notebook`来打开Jupyter Notebook。或者，你可以像在*图0.8*中那样，在应用程序中搜索Jupyter Notebook。

4. 你可以将此Dashboard用作文件浏览器，导航到你下载或存储本书代码文件的目录（关于如何从GitHub下载文件，请参阅*下载代码包*部分）。导航到所需目录后，你可以从创建一个新的Notebook开始。或者，如果你已经从我们的仓库下载了代码，你也可以打开一个现有的Notebook（Notebook文件的扩展名为**.ipynb**）。这里的菜单使用起来相当简单：

![](img/389bbabc92eedb1411d3fb01f85446d7_26_0.png)

**图0.13：Jupyter notebook导航器菜单选项详解**

如果你使用操作系统的文件浏览器对目录进行了任何更改，但更改后的文件没有在Jupyter Notebook Navigator中显示，请点击**Refresh Notebook List**按钮（标注为1）。要退出，请点击**Quit button**（标注为2）。要创建一个新文件（一个新的Jupyter Notebook），你可以点击**New**按钮（标注为3）。

5. 点击**New**按钮将打开一个如下所示的下拉菜单：

![](img/389bbabc92eedb1411d3fb01f85446d7_26_1.png)

**图0.14：创建新的Jupyter notebook**

> **注意**

关于Jupyter Notebooks界面和键盘快捷键的详细教程可以在这里找到：
https://jupyter-notebook.readthedocs.io/en/stable/notebook.html。

你可以通过选择**Python 3**来开始并创建你的第一个notebook；但是，建议你也设置我们提供的虚拟环境。安装该环境还将安装运行本书代码所需的所有包。下一节将向你展示如何操作。

## 安装 DS-MARKETING 虚拟环境

当你运行练习和活动的代码时，你会注意到即使安装了Anaconda，随着你在本书中的深入学习，仍有一些库（如**kmodes**）需要你单独安装。此外，你可能已经安装了这些库，但它们的版本可能与我们使用的不同，这可能导致结果不一致。这就是为什么我们为本书提供了一个**environment.yml**文件，它将：

1. 一次性安装本书所需的所有包和库。
2. 确保你的库版本与我们编写本书代码时使用的版本一致。
3. 确保你基于本书编写的代码与你可能拥有的任何其他编码环境保持分离。

你可以通过点击以下链接下载**environment.yml**文件：[http://packt.link/dBv1k](http://packt.link/dBv1k)。

保存此文件，最好放在你将运行本书代码的同一文件夹中。如果你已经按照*下载代码包*部分的详细说明从GitHub下载了代码，那么此文件应该已经存在于父目录中，你无需单独下载。

要设置环境，请按照以下步骤操作：

1. 在macOS上，从Launchpad打开终端（你可以在这里找到更多关于终端的信息：[https://support.apple.com/en-in/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac](https://support.apple.com/en-in/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac)）。在Linux上，打开你的发行版自带的终端应用程序。在Windows上，你可以通过搜索应用程序来打开Anaconda Prompt。你可以通过打开开始菜单并搜索*Anaconda Prompt*来完成此操作。

![](img/389bbabc92eedb1411d3fb01f85446d7_28_0.png)

图0.15：在Windows上搜索Anaconda Prompt

应该会打开一个如下所示的新终端。默认情况下，它将在你的主目录中启动：

![](img/389bbabc92eedb1411d3fb01f85446d7_29_0.png)

**图0.16：Anaconda终端提示符**

在Linux的情况下，它看起来会像这样：

![](img/389bbabc92eedb1411d3fb01f85446d7_29_1.png)

**图0.17：Linux中的终端**

2. 在终端中，使用**cd**命令导航到你保存**environment.yml**文件的目录。假设你将文件保存在**Documents\Data-Science-for-Marketing-Analytics-Second-Edition**中。在这种情况下，你将在提示符中键入以下命令并按*Enter*：

```
cd Documents\Data-Science-for-Marketing-Analytics-Second-Edition
```

请注意，命令可能会因你的目录结构和操作系统而略有不同。

3. 现在你已经导航到正确的文件夹，通过在终端中键入或粘贴以下命令来创建一个新的**conda**环境。按*Enter*运行命令。

```
conda env create -f environment.yml
```

这将安装**ds-marketing**虚拟环境以及运行本书代码所需的库。如果你看到提示要求你在继续之前确认，请键入*y*并按*Enter*以继续创建环境。根据你的系统配置，此过程可能需要一些时间才能完成。

> **注意**

有关**conda**命令的完整列表，请访问以下链接：[https://conda.io/projects/conda/en/latest/index.html](https://conda.io/projects/conda/en/latest/index.html)。有关如何管理**conda**环境的详细指南，请访问以下链接：[https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)。

4. 完成后，在shell中键入或粘贴以下命令以激活新安装的环境**ds-marketing**。

```
conda activate ds-marketing
```

如果安装成功，你会看到括号中的环境名称从**base**变为**ds-marketing**：

![](img/389bbabc92eedb1411d3fb01f85446d7_30_0.png)

5. 运行以下命令在新激活的**conda**环境中安装**ipykernel**：

```
pip install ipykernel
```

> **注意**

在macOS和Linux上，你需要指定**pip3**而不是**pip**。

6. 在同一环境中，运行以下命令将**ipykernel**添加为Jupyter内核：

```
python -m ipykernel install --user --name=ds-marketing
```

7. **仅限Windows：** 如果你使用的是Windows，请键入或粘贴以下命令。否则，你可以跳过此步骤并退出终端。

```
conda install pywin32
```

8. 启动Jupyter notebook时，选择创建的内核**ds-marketing**。

![](img/389bbabc92eedb1411d3fb01f85446d7_31_0.png)

将打开一个新标签页，其中包含一个全新的无标题Jupyter notebook，你可以开始编写代码：

![](img/389bbabc92eedb1411d3fb01f85446d7_31_1.png)

## 使用 BINDER 在线运行代码

你也可以通过一个名为Binder的交互式Jupyter Notebook接口，在完全在线的环境中尝试运行本书的代码文件。除了可以本地下载的单个代码文件外，我们还提供了一个链接，帮助你快速访问本书GitHub仓库的Binder版本。使用此链接，你可以在基于云的在线交互环境中运行本书的任何`.ipynb`代码文件。点击以下链接打开本书仓库的在线Binder版本进行尝试：[https://packt.link/GdQOp](https://packt.link/GdQOp)。建议你将此链接保存在浏览器书签中以备将来参考（你也可以使用本书GitHub页面`README`部分提供的`launch binder`链接）。

根据你的网络连接情况，加载可能需要一些时间，但一旦加载完成，你将获得与在本地Jupyter Notebook中运行代码时相同的界面（你所有的快捷键也应该可以使用）：

![](img/389bbabc92eedb1411d3fb01f85446d7_32_0.png)

## 前言

Binder 是一项在线服务，可帮助您在基于云的环境中读取和执行任何公共 GitHub 仓库中的 Jupyter Notebook 文件（.ipynb）。但请注意，Binder 存在一定的内存限制。这意味着同时运行多个 Jupyter Notebook 实例或运行消耗大量内存的进程（如模型训练）可能会导致内核崩溃或内核重置。此外，您在这些在线 Notebook 中所做的任何更改都不会被保存，每当您关闭并重新打开 Binder 链接时，Notebook 都会重置为仓库中的最新版本。使用 Binder 需要稳定的互联网连接。您可以在以下链接了解更多关于 Binder 项目的信息：https://jupyter.org/binder。

对于希望快速查看代码并进行实验，而无需在本地机器上下载整个仓库的读者，我们推荐使用此选项。

## 联系我们

我们始终欢迎读者的反馈。

**一般反馈：** 如果您对本书有任何疑问，请在邮件主题中注明书名，并发送至 customercare@packtpub.com。

**勘误：** 尽管我们已尽一切努力确保内容的准确性，但错误仍有可能发生。如果您在本书中发现了错误，我们将非常感激您能向我们报告。请访问 www.packtpub.com/support/errata 并填写表格。

**盗版：** 如果您在互联网上以任何形式发现我们作品的非法副本，我们将非常感激您能提供其位置地址或网站名称。请通过 copyright@packt.com 与我们联系，并附上相关材料的链接。

**如果您有兴趣成为作者：** 如果您对某个主题有专业知识，并且有兴趣撰写或参与编写一本书，请访问 https://authors.packtpub.com/。

## 请留下评论

请在亚马逊上留下详细、公正的评论，让我们知道您的想法。我们感谢所有反馈——它帮助我们持续打造优秀的产品，并帮助有抱负的开发者提升技能。请花几分钟时间分享您的看法——这对我们意义重大。您可以通过点击以下链接留下评论：[https://packt.link/r/1800560478](https://packt.link/r/1800560478)。

> 献给 Azra、Aiza、Duha 和 Aidama——你们激发了勇气、力量与优雅。
- Mirza Rahim Baig

> 献给 Appa、Amma、Vindhya、Madhu 和 Ishan——我生命中的五大支柱。
- Gururajan Govindan

> 献给 Nanaji、Dadaji 和 Appa——感谢他们的智慧、灵感和无条件的爱。
- Vishwesh Ravi Shrimali

# 1

## 数据准备与清洗

**概述**

在本章中，您将学习处理和清洗数据所需的技能，以便为后续分析做好有效准备。您将学习如何使用 Python 中的 **pandas** 库从各种文件格式（包括 JSON 和 CSV）读取和导入数据到 DataFrame 中。然后，您将学习如何对 DataFrame 进行切片、聚合和过滤。在本章结束时，您将通过学习如何连接 DataFrame、处理缺失值，甚至合并来自不同来源的数据，来巩固您的数据清洗技能。

## 引言

“既然您喜欢这位艺术家，您也会喜欢他们的新专辑”，“购买了面包的顾客也购买了黄油”，以及“您附近的 1,000 人也订购了此商品”。每天，这样的推荐都会影响顾客的购物决策，帮助他们发现新产品。这样的推荐之所以成为可能，得益于数据科学技术，它利用数据创建复杂模型、执行复杂任务，并以极高的精度获取有价值的客户洞察。虽然在营销分析中使用数据科学原理已被证明是一种具有成本效益且高效的策略，但许多公司仍未充分发挥这些技术的潜力。这些技术的可能用途与实际用途之间存在巨大差距。

本书旨在教授您有助于弥合这一差距的技能。它涵盖了广泛实用的技术，使您能够在营销领域的策略和决策中充分利用数据科学所能提供的一切。在本书结束时，您应该能够成功地在 Python 中创建和管理端到端的营销分析解决方案，根据提供的数据对客户进行细分，预测他们的生命周期价值，并使用数据科学技术对他们的决策行为进行建模。

您的旅程将从学习如何清洗和准备数据开始。来自外部来源的原始数据不能直接使用；在进一步使用之前，需要对其进行分析、结构化和过滤。在本章中，您将学习如何操作行和列，并对数据应用转换，以确保您拥有具有正确属性的正确数据。这是数据分析师技能库中的一项基本技能，因为否则，您的分析结果将基于不正确的数据，从而成为“垃圾进，垃圾出”的经典案例。但在开始处理数据之前，了解其性质非常重要——换句话说，了解您将要处理的不同类型的数据。

## 数据模型与结构化数据

当您构建分析解决方案时，首先需要做的是构建一个数据模型。数据模型是您将使用的数据源的概览，它们与其他数据源的关系，特定来源的数据将从何处获取，以及以何种形式获取（例如 Excel 文件、数据库或来自互联网源的 JSON）。

> **注意**

请记住，随着数据源和流程的变化，数据模型也会演变。

数据模型可以包含以下三种类型的数据：

- **结构化数据：** 也称为完全结构化或良好结构化的数据，这是管理信息最简单的方式。数据以扁平的表格形式排列，正确的值对应正确的属性。有一个唯一的列，称为 **索引**，用于轻松快速地访问数据，并且没有重复的列。例如，在 *图 1.1* 中，**employee_id** 是唯一的列。使用此列中的数据，您可以运行 SQL 查询，并轻松快速地访问数据集中特定行和列的数据。此外，没有空行、缺失条目或重复列，因此该数据集非常易于处理。结构化数据之所以最普遍且易于分析，是因为它以标准化的表格格式存储，使得添加、更新、删除和更新条目变得容易且可编程。使用结构化数据，您在数据准备和清洗阶段可能不需要付出太多努力。

存储在关系数据库（如 MySQL、Amazon Redshift 等）中的数据就是结构化数据的例子：

| employee_id | first_name | last_name | hire_date | confirmation_date | employee_level |
|---|---|---|---|---|---|
| FTE_1782 | John | Doe | 31-03-2016 | 29-07-2016 | EE |
| FTE_1783 | Patrick | Forrester | 24-05-2013 | 21-09-2013 | MGR |
| FTE_1784 | Pierre | Blanchet | 25-08-2007 | 23-12-2007 | TL |
| FTE_1785 | Prachi | Jain | 28-03-2011 | 26-07-2011 | AM |
| FTE_1786 | Sally | Pressfield | 01-01-2012 | 30-04-2012 | SR_MGR |
| FTE_1787 | Sean | Lobo | 15-10-2020 | 12-02-2021 | VP |
| FTE_1788 | Abhishek | Rane | 19-02-2012 | 18-06-2012 | EE |
| FTE_1789 | George | Allen | 01-01-2016 | 30-04-2016 | TL |
| FTE_1790 | Jacob | Shapiro | 22-07-2006 | 19-11-2006 | MGR |
| FTE_1791 | Jane | Doe | 29-07-2016 | 26-11-2016 | SR_MGR |
| FTE_1792 | Isabella | Lopez | 14-06-2015 | 12-10-2015 | EE |
| FTE_1793 | Joseph | Tennenbaum | 13-03-2007 | 11-07-2007 | EE |
| FTE_1794 | Karl | Weber | 12-01-2002 | 12-05-2002 | MGR |
| FTE_1795 | Valentina | Garcia | 22-03-2014 | 20-07-2014 | TL |
| FTE_1796 | Hans | Schmidt | 30-04-2020 | 28-08-2020 | SR_MGR |
| FTE_1797 | Scott | James | 27-03-2017 | 25-07-2017 | MGR |
| FTE_1798 | Sonali | Dsouza | 02-02-2001 | 02-06-2001 | TL |
| FTE_1799 | Shubham | Gupta | 19-08-2013 | 17-12-2013 | EE |
| FTE_1800 | Vincent | Cosentino | 22-06-2012 | 20-10-2012 | MGR |

图 1.1：MySQL 表中的数据

## 4 | 数据准备与清洗

- **半结构化数据：** 你不会发现半结构化数据像*图1.1*中那样以严格的表格层次结构存储。然而，它仍然会有自己的层次结构来组织其元素并建立它们之间的关系。例如，一首歌的元数据可能包含封面艺术、艺术家、歌曲长度甚至歌词的信息。你可以通过搜索艺术家的名字来找到你想要的歌曲。这类数据没有固定的层次结构来将唯一列与行以预期格式映射，但你仍然可以找到所需的信息。

半结构化数据的另一个例子是JSON文件。JSON文件是自描述的，易于理解。在*图1.2*中，你可以看到一个包含Jack Jones个人身份信息的JSON文件。

半结构化数据可以准确地存储在NoSQL数据库中。

```json
[
    {
        "id": "E101",
        "name": "Jack Jones",
        "email": "jackjones123@example.com",
        "age": 35,
        "address": "31, Chivas Place",
        "city": "San Diego",
        "state": "California"
    }
]
```

**图1.2：JSON文件中的数据**

- **非结构化数据：** 非结构化数据可能不是表格形式的，即使它是表格形式的，每个观测值的属性或列数也可能是完全任意的。相同的数据可能以不同的方式表示，属性可能彼此不匹配，值可能会泄露到其他部分。

例如，想想存储在Excel表格行中的各种产品评论，或者公司Twitter个人资料的最新推文转储。我们只能在该数据中搜索特定的关键词，但我们无法将其存储在关系数据库中，也无法在不同元素或行之间建立具体的层次结构。非结构化数据可以存储为文本文件、CSV文件、Excel文件、图像和音频片段。

传统上，营销数据包含上述所有三种数据类型。最初，大多数数据点来自不同的数据源。这会导致不同的含义，例如，一个字段的值可能长度不同，一个字段的值可能因为字段名不同而与其他字段的值不匹配，并且某些行可能在某些字段上缺少值。

你很快就会学习如何使用Python有效地处理数据中的此类问题。下图说明了营销分析的数据模型是什么样子的。该数据模型包含各种类型的数据：结构化数据如数据库（顶部）、半结构化数据如JSON（中部）和非结构化数据如Excel文件（底部）：

![](img/389bbabc92eedb1411d3fb01f85446d7_42_0.png)

**图1.3：营销分析的数据模型**

随着数据模型变得复杂，出现不良数据的概率也会增加。例如，处理客户人口统计细节的营销分析师可能会错误地将客户的年龄读取为文本字符串而不是数字（**整数**）。在这种情况下，分析会出错，因为分析师无法执行任何聚合函数，例如查找客户的平均年龄。通过适当的数据质量检查，可以确保为后续分析选择的数据具有正确的数据类型，从而克服这类情况。

这就是Python等编程语言发挥作用的地方。Python是一种通用的通用编程语言，几乎可以与任何平台集成，并有助于自动化数据生产和分析。

除了理解模式并为数据提供至少基本的结构外，Python还强制数据模型为属性接受正确的值。下图说明了当今大多数营销分析如何通过将不同类型的数据传递给脚本，使其至少成为半结构化数据来构建数据：

![](img/389bbabc92eedb1411d3fb01f85446d7_43_0.png)

**图1.4：大多数使用Python的营销分析的数据模型**

通过使用此类强制结构的脚本，你将拥有一个半结构化数据的数据模型，其中预期值位于正确的字段中；但是，数据尚未处于执行分析的最佳可能格式。如果你能完全结构化你的数据（即，将其排列在扁平表中，正确的值指向正确的属性且没有嵌套），那么借助公共字段，很容易看到每个数据点如何与其他点进行比较。你可以通过简单地滚动浏览数据来轻松了解数据——即，查看大多数值所在的范围，识别明显的异常值等。

虽然有很多工具可以用于将数据从非结构化/半结构化格式转换为完全结构化格式（例如，Spark、STATA和SAS），但最广泛用于数据科学、几乎可以与任何框架集成、功能丰富、成本最低且在我们的用例中易于使用的工具是**pandas**。

## PANDAS

pandas是一个用Python编写的软件库，是数据操作和分析的基本构建块。它提供了一系列高性能、易于使用且直观的数据结构和分析工具，对营销分析师和数据科学家都非常有用。当你安装**Anaconda**时，该库会作为默认包提供（有关详细说明，请参阅*前言*）。

> **注意**

在运行本书中的代码之前，建议你使用我们在本书的GitHub仓库中提供的**environment.yml**文件安装并设置虚拟环境。

你可以在以下链接找到**environment.yml**文件：
[https://packt.link/dBv1k](https://packt.link/dBv1k)。

它将安装所有必需的库，并确保你系统上的库版本号与我们的匹配。有关如何设置的更多说明，请参阅*前言*。

但是，如果你使用的是任何其他未预装pandas的发行版，你可以在终端应用程序或命令提示符中运行以下命令来安装该库：

```bash
pip install pandas
```

> **注意**

在macOS或Linux上，你需要将前面的命令修改为使用**pip3**而不是**pip**。

下图说明了如何借助pandas将不同类型的数据转换为结构化格式：

![](img/389bbabc92eedb1411d3fb01f85446d7_45_0.png)

使用pandas时，你将处理其两种主要对象类型：**DataFrames**和**Series**。接下来是对这些对象类型的简要解释。如果你无法理解它们的结构和工作原理等事情，请不要担心；你将在本章后面更详细地学习这些内容。

- **DataFrame**：这是存储行和列中数据的基本表格结构（类似于电子表格）。执行数据分析时，你可以直接对DataFrames应用函数和操作。
- **Series**：这指的是DataFrame的单列。Series相加形成DataFrame。可以通过其索引访问值，索引在定义DataFrame时自动分配。

在下图中，由2标注的**users**列是一个Series，而**viewers**、**views**、**users**和**cost**列以及索引构成一个DataFrame（由1标注）：

![](img/389bbabc92eedb1411d3fb01f85446d7_46_0.png)

现在你已经对pandas对象有了简要了解，让我们看看一些可用于在pandas中导入和导出数据的函数。

## 使用PANDAS DATAFRAMES导入和导出数据

营销组中的每个团队都可以为其特定用例拥有自己首选的数据源。处理大量客户数据（如人口统计细节和购买历史）的团队会更喜欢MySQL或Oracle等数据库，而处理大量文本的团队可能更喜欢JSON、CSV或XML。由于使用了多个数据源，我们最终会拥有各种各样的文件。在这种情况下，pandas库可以拯救我们，因为它提供了各种**API（应用程序编程接口）**，可用于将多种不同类型的数据读取到pandas DataFrame中。一些最常用的API如下所示：

| 数据源类型 | 读取函数 | 写入函数 | 格式类型 |
|---|---|---|---|
| CSV | read_csv | to_csv | 文本 |
| JSON | read_json | to_json | 文本 |
| HTML | read_html | to_html | 文本 |
| XML | read_xml | to_xml | 文本 |
| Excel | read_excel | to_excel | 二进制 |
| Stata | read_stata | to_stata | 二进制 |
| SAS | read_sas | to_sas | 二进制 |
| 剪贴板 | read_clipboard | to_clipboard | 文本 |
| Python Pickle文件格式 | read_pickle | to_pickle | 二进制 |

**图1.7：使用pandas DataFrames导入和导出不同类型数据的方法**

## 10 | 数据准备与清洗

那么，假设你想读取一个CSV文件。首先，你需要按如下方式导入**pandas**库：

```python
import pandas as pd
```

然后，你将运行以下代码，将CSV文件存储到一个名为**df**的DataFrame中（**df**是一个变量）：

```python
df = pd.read_csv("sales.csv")
```

在上面这行代码中，**sales.csv**是待导入的文件。如果你的Jupyter notebook（或Python进程）是从文件所在的同一目录运行的，这个命令应该能正常工作。如果文件存储在其他路径，你就必须指定确切的路径。例如，在Windows系统上，你需要这样指定路径：

```python
df = pd.read_csv(r"C:\Users\abhis\Documents\sales.csv")
```

请注意，我们在路径前添加了**r**，以处理路径中的任何特殊字符。在你处理本书练习和活动中的各种数据文件时，我们经常会提醒你注意CSV文件的路径。

加载数据时，pandas还提供了可以传递给**read**函数的额外参数，以便你能按需加载数据。这里列出了一些参数。请注意，这些参数大多是可选的。同样值得注意的是，DataFrame中索引的默认值从0开始：

- **skiprows = k**：此参数跳过前**k**行。
- **nrows = k**：此参数仅解析前**k**行。
- **names = [col1, col2...]**：此参数列出要在解析的DataFrame中使用的列名。
- **header = k**：此参数将第**k**<sup>行</sup>对应的列名用作DataFrame的表头。**k**也可以是**None**。
- **index_col = col**：此参数将**col**设置为所用DataFrame的索引。

**index_col**也可以是一个列名列表（用于创建**MultiIndex**），或者可以是**None**。MultiIndex DataFrame使用DataFrame的多个列作为索引。

- **usecols = [11, 12...]**：这可以是文档列中的整数位置索引，也可以是对应于要读取的DataFrame中列名的字符串；例如，`[0, 1, 2]`或`['foo', 'bar', 'baz']`。

例如，如果你想将CSV文件导入到DataFrame `df`中，并满足以下条件：

- 文件的第一行必须是表头。
- 你只需要将前100行导入到文件中。
- 你只需要导入前3列。

对应上述条件的代码如下：

```python
df = pd.read_csv("sales.csv", header=1, nrows=100, usecols=[0, 1, 2])
```

> **注意**

pandas中几乎每个内置函数都有类似的特定参数。你可以在以下链接的pandas文档中找到它们的详细信息：[https://pandas.pydata.org/pandas-docs/stable/](https://pandas.pydata.org/pandas-docs/stable/)。

数据导入后，你需要验证它是否已正确导入。让我们在下一节中了解如何操作。

## 查看和检查DataFrame中的数据

一旦你成功使用pandas库读取了DataFrame，你就需要检查数据，以确认正确的属性是否接收到了正确的值。你可以使用几个内置的pandas函数来完成此操作。

检查已加载数据最常用的方法是使用`head()`命令。默认情况下，此命令将显示DataFrame的前**五**行。以下是在名为`df`的DataFrame上使用此命令的示例：

```python
df.head()
```

输出应如下所示：

| | Year | Product | line | Product.1 | type | Product.2 | Order |
|---|---|---|---|---|---|---|---|
| 0 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water |
| 1 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water |
| 2 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water |
| 3 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water |
| 4 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water |

图1.8：df.head()命令的输出

类似地，要显示最后**五**行，你可以使用**df.tail()**命令。除了默认的**五**行，你甚至可以指定要显示的行数。例如，**df.head(11)**命令将显示前**11**行。

以下是这两个命令的完整用法，以及一些在检查数据时可能有用的其他命令。同样，假设你已将DataFrame存储在名为**df**的变量中：

- **df.head(n)** 将返回DataFrame的前**n**行。如果未传递**n**，则函数默认将**n**视为5。
- **df.tail(n)** 将返回DataFrame的最后**n**行。如果未传递**n**，则函数默认将**n**视为5。
- **df.shape** 将返回DataFrame的维度（行数和列数）。
- **df.dtypes** 将返回pandas DataFrame中每列的数据类型（例如**float**、**object**、**int64**等）。
- **df.info()** 将总结DataFrame并打印其大小、值的类型以及非空值的计数。

到目前为止，你已经了解了可用于DataFrame的不同函数。在第一个练习中，你将练习使用这些函数将JSON文件导入到DataFrame中，然后检查数据。

## 练习1.01：加载存储在JSON文件中的数据

你公司的技术团队一直在测试其旗舰购物应用的网页版。一些自愿测试该网站的忠实用户被要求通过在线表格提交他们的详细信息。该表格捕获了一些有用的信息（如年龄、收入等）以及一些不太有用的信息（如眼睛颜色）。然后，技术团队测试了他们的新个人资料页面模块，通过该模块捕获了一些额外的详细信息。所有这些数据都存储在一个名为**user_info.json**的JSON文件中，技术团队将其发送给你进行验证。

> **注意**

你可以在以下链接找到**user_info.json**文件：
[https://packt.link/Gi2O7](https://packt.link/Gi2O7)。

你的目标是将这个JSON文件导入到pandas中，并让技术团队知道以下问题的答案，以便他们可以为网站添加更多模块：

- 数据是否正确加载？
- 任何列中是否存在缺失值？
- 所有列的数据类型是什么？
- 数据集中有多少行和多少列？

> **注意**

本章中的所有练习和活动都可以在Jupyter notebook和Python shell中执行。虽然你现在可以在shell中完成它们，但强烈建议使用Jupyter notebook。要了解如何安装Jupyter并设置Jupyter notebook，请参阅*前言*。从现在起，将假设你正在使用Jupyter notebook。

1. 如果你按照*前言*中的描述安装了Anaconda，你的系统上应该会出现一个Jupyter Notebook的快捷方式。点击它启动*Jupyter Notebook*。

## 14 | 数据准备与清洗

2. **Notebook Dashboard**应该会出现在一个新的浏览器窗口中（它在你的默认系统浏览器中打开），如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_51_0.png)

**图1.9：Notebook Dashboard**

3. 使用**Notebook Dashboard**，导航到你想创建第一个Jupyter notebook的目录。点击**New**。你会看到**Python 3**以及其他几个选项（如*图1.10*所示）。如果你安装了虚拟环境，你还会看到**ds-marketing**作为一个选项。如果你打算使用虚拟环境，请点击**ds-marketing**；否则，点击**Python 3**。这两种操作都会在单独的浏览器标签页中打开一个新的Jupyter notebook：

![](img/389bbabc92eedb1411d3fb01f85446d7_51_1.png)

**图1.10：加载YML环境**

## 练习 1.01：从 JSON 文件加载数据

> **注意**
为确保我们编写本书时使用的库版本号与您的版本匹配，请确保安装并使用我们提供的 **ds-marketing** 虚拟环境。详细说明请参阅*前言*。

4.  点击标题栏中显示 **Untitled** 的位置，将文件重命名为 **Exercise1.01**。系统会自动添加 **.ipynb** 扩展名：

![](img/389bbabc92eedb1411d3fb01f85446d7_52_0.png)

**图 1.11：重命名文件**

5.  在新的代码单元格中，输入或粘贴以下命令以导入 **pandas** 库。使用 *Shift + Enter* 键盘组合执行代码：

```python
import pandas as pd
```

> **注意**
您可以通过访问官方文档中的此指南，了解更多关于代码单元格、可用键盘快捷键以及笔记本结构的信息：[https://jupyter-notebook.readthedocs.io/en/stable/](https://jupyter-notebook.readthedocs.io/en/stable/)。

6.  创建一个名为 **user_info** 的新 DataFrame，并使用以下命令将 **user_info.json** 文件读入其中：

```python
user_info = pd.read_json("user_info.json")
```

> **注意**
**user_info.json** 应存储在您运行 **Exercise1.01.ipynb** 的同一目录中。否则，您必须提供文件的精确路径，如前面的*使用 pandas DataFrame 导入和导出数据*部分所示。

7.  现在，通过检查 DataFrame 中的前五个值来检查数据是否已正确加载。使用 **head()** 命令执行此操作：

```python
user_info.head()
```

您应该看到以下输出：

| _id | index | guid | isActive | balance | picture | age |
|---|---|---|---|---|---|---|
| 0 | 5c0a28d7a647437fd3d3a6aa | 0 | 832f1af4-fb18-4ba8-b032-f4cbf343dbe9 | False | $3,806.93 | http://placehold.it/32x32 | 20 |
| 1 | 5c0a28d780f6278b11586ab1 | 1 | 4306cb37-9506-48c2-8ccf-e69a063589ee | True | $3,330.01 | http://placehold.it/32x32 | 22 |
| 2 | 5c0a28d722e2e29d9bce2b64 | 2 | 5019e436-7cc4-48ee-a384-3483131f8ee1 | True | $1,619.46 | http://placehold.it/32x32 | 40 |

**图 1.12：查看 user_info.json 的前几行**

> **注意**
上图并未包含 DataFrame 的所有列。它仅用于演示目的。

从前面的截图可以看出，数据已成功加载到 pandas DataFrame 中。因此，您现在可以回答第一个问题为“是”。

8.  现在，要回答第二个问题，您需要使用 **info()** 命令：

```python
user_info.info()
```

您应该得到以下输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 22 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   _id               6 non-null      object 
 1   index             6 non-null      int64  
 2   guid              6 non-null      object 
 3   isActive          6 non-null      bool   
 4   balance           6 non-null      object 
 5   picture           6 non-null      object 
 6   age               6 non-null      int64  
 7   eyeColor          6 non-null      object 
 8   name              6 non-null      object 
 9   gender            6 non-null      object 
 10  company           6 non-null      object 
 11  email             6 non-null      object 
 12  phone             6 non-null      object 
 13  address           6 non-null      object 
 14  about             6 non-null      object 
 15  registered        6 non-null      object 
 16  latitude          6 non-null      float64
 17  longitude         6 non-null      float64
 18  tags              6 non-null      object 
 19  friends           6 non-null      object 
 20  greeting          6 non-null      object 
 21  favoriteFruit     6 non-null      object 
dtypes: bool(1), float64(2), int64(2), object(17)
memory usage: 1.1+ KB
```

**图 1.13：user_info 中数据的信息**

> **注意**
上面类型中显示的 **64** 是精度指示器，在不同平台上会有所不同。

从前面的输出中，您可以看到 JSON 文件中总共有 **22** 列和 **6** 行。您可能会注意到 **isActive** 列是布尔型，**age** 和 **index** 列是整数，**latitude** 和 **longitude** 列是浮点数。其余列是 Python 对象。此外，每列中的观测值数量相同（**6**），这意味着 DataFrame 中没有缺失值。前面的命令不仅为我们提供了第二个问题的答案，还帮助我们回答了第三个和第四个问题。但是，还有另一种快速方法可以检查 DataFrame 中的行数和列数，那就是使用 DataFrame 的 **shape** 属性。

9.  运行以下命令以检查 **user_info** DataFrame 中的行数和列数：

```python
user_info.shape
```

这将输出 **(6, 22)**，表示 JSON 创建的 DataFrame 有 **6** 行和 **22** 列。

在本练习中，您加载了数据，检查了它是否已正确加载，并收集了其中包含条目的更多信息。所有这些都是通过加载存储在单一来源（即 JSON 文件）中的数据完成的。作为营销分析师，您将遇到需要从不同来源加载和处理数据的情况。让我们在接下来的练习中进行实践。

## 练习 1.02：从多个来源加载数据

您在一家使用 Facebook 进行营销活动的公司工作。**data.csv** 文件包含用于营销活动的 100 个不同 Facebook 帖子的浏览量和点赞数。团队还使用历史销售数据来获取洞察。**sales.csv** 文件包含一些以 CSV 文件形式记录的历史销售数据，涉及过去几年不同客户的店内购买情况。

您的目标是将文件读入 pandas DataFrame 并检查以下内容：

-   任一数据集是否包含空值或缺失值
-   数据是否存储在正确的列中，以及相应的列名是否合理（换句话说，列名是否正确传达了行中存储的信息类型）

> **注意**
您可以在 [https://packt.link/NmBJT](https://packt.link/NmBJT) 找到 **data.csv** 文件，在 [https://packt.link/ER7fz](https://packt.link/ER7fz) 找到 **sales.csv** 文件。

让我们首先处理 **data.csv** 文件：

1.  启动一个新的 Jupyter notebook。您可以将其命名为 **Exercise 1.02**。然后，在新的 Jupyter notebook 单元格中运行以下命令导入 **pandas**。使用 *Shift + Enter* 键盘组合运行代码：

```python
import pandas as pd
```

2.  创建一个名为 **campaign_data** 的新 DataFrame。使用 **read_csv** 方法将 **data.csv** 文件的内容读入其中：

```python
campaign_data = pd.read_csv("data.csv")
```

> **注意**
同样，请确保您从存储 **data.csv** 文件的同一目录运行 Jupyter notebook。否则，请更改路径（加粗部分），如前面的*使用 pandas DataFrame 导入和导出数据*部分所示。

3.  使用 **head()** 函数检查 DataFrame 的前五行：

```python
campaign_data.head()
```

您的输出应如下所示：

| | Campaign Data |
|---|---|
| **views** | likes |
| **90006** | 402 |
| **101141** | 389 |
| **97297** | 403 |
| **117182** | 397 |

**图 1.14：查看原始活动数据**

从前面的输出中，您可以观察到 **views** 和 **likes** 显示为行。相反，它们应该显示为列名。

4.  要读取列名，您现在需要再次将数据读入 **campaign_data**（即再次运行*步骤 2* 中的代码），但这次您需要使用 **header** 参数来确保第一行中的条目被读取为列名。**header = 1** 参数将第一行读取为标题：

```python
campaign_data = pd.read_csv("data.csv", header = 1)
```

再次运行 **head** 命令：

```python
campaign_data.head()
```

您应该得到以下输出：

| | views | likes |
|---|---|---|
| 0 | 90006 | 402 |
| 1 | 101141 | 389 |
| 2 | 97297 | 403 |
| 3 | 117182 | 397 |
| 4 | 99637 | 404 |

**图 1.15：head 命令的输出**

您将观察到 **views** 和 **likes** 现在显示为列名。

5.  现在，使用 **tail()** 函数检查最后五行：

```python
campaign_data.tail()
```

## PANDAS 数据帧与序列的结构

你正在犹豫使用哪种数据结构来存储来自不同营销团队的部分信息。根据你的经验，你知道数据中的一些元素会有缺失值。你还预计两个不同的团队会收集相同的数据，但对其进行不同的分类。也就是说，他们可能使用自定义标签而不是数字索引（0-10）来访问特定值。pandas 提供了有助于存储和处理此类数据的数据结构。其中一种数据结构称为 **pandas 序列**。

pandas 序列不过是一个带索引的 NumPy 数组。要创建一个 pandas 序列，你只需创建一个数组并为其指定索引。如果你创建一个没有索引的序列，它将创建一个从 **0** 开始、长度与序列相同的默认数字索引，如下图所示：

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 数组 | 'one' | 'five' | 'seven' | 'fourteen' | 'Six' | 'ninety' | 'eight' | 'twelve' | 'fourteen' | 'ten' |

图 1.20：pandas 序列示例

> **注意**
> 由于序列仍然是一个 NumPy 数组，所有适用于 NumPy 数组的函数在 pandas 序列上也以相同的方式工作。要了解更多关于这些函数的信息，请参考以下链接：
> https://pandas.pydata.org/pandas-docs/stable/reference/series.html.

随着你的活动规模扩大，序列的数量也在增加。随之而来的是新的需求。现在，你希望能够对多个序列中的特定条目同时执行连接等操作。然而，要访问这些值，这些不同的序列必须共享相同的索引。而这正是数据帧发挥作用的地方。pandas 数据帧只是一个字典，其中列名作为键，值作为不同的 pandas 序列，通过索引连接在一起。

当不同的列（实际上就是序列）通过索引连接在一起时，就创建了一个数据帧：

![](img/389bbabc92eedb1411d3fb01f85446d7_62_0.png)

在前面的截图中，你会看到 **age** 列左侧的数字 **0-4**。这些是索引。**age**、**balance**、**_id**、**about** 和 **address** 列以及其他列都是序列，它们共同构成了一个数据帧。

这种存储数据的方式使得对所需数据执行所需操作变得非常容易。你可以通过选择一列并直接根据该列中的值切片索引来轻松选择要修改的序列。你还可以将一列中具有相似值的索引分组在一起，并查看其他列中的值如何变化。

pandas 还允许对数据帧的行和列都应用操作。你可以通过指定轴来选择应用到哪一轴，**0** 表示行，**1** 表示列。

例如，如果你想将 **sum** 函数应用于数据帧 **balance** 列中的所有行，你将使用以下代码：

```
df['balance'].sum(axis=0)
```

你应该得到以下输出：

| | views | likes |
|---|---|---|
| 95 | 100464 | 391 |
| 96 | 96382 | 387 |
| 97 | 94971 | 389 |
| 98 | 103070 | 410 |
| 99 | 110387 | 411 |

图 1.16：campaign_data 的最后几行

在数据帧的末尾似乎没有任何数据错位或缺失值。

6. 虽然我们已经看到了最后几行，但我们仍然无法确定数据帧中间（隐藏）部分的所有值是否都没有任何空值。使用以下命令检查数据帧的数据类型以确保：

```
campaign_data.info()
```

你应该得到以下输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 100 entries, 0 to 99
Data columns (total 2 columns):
 #   Column     Non-Null Count  Dtype 
---  ------     --------------  ----- 
 0   views      100 non-null    int64 
 1   likes      100 non-null    int64 
dtypes: int64(2)
memory usage: 1.7 KB
```

图 1.17：campaign_data 的 info() 输出

从前面的输出可以看出，数据帧有两列，共 **100** 行，并且没有空值。

7. 现在，分析 **sales.csv** 文件。创建一个名为 **sales** 的新数据帧。使用 **read_csv()** 方法将 **sales.csv** 文件的内容读入其中：

```
sales = pd.read_csv("sales.csv")
```

> **注意**
> 请确保根据 CSV 文件在你系统上的位置更改路径（加粗部分）。如果你从存储 CSV 文件的同一目录运行 Jupyter notebook，你可以无需任何修改地运行前面的代码。

8. 使用以下命令查看 **sales** 数据帧的前五行：

```
sales.head()
```

你的输出应如下所示：

| | Year | Product | line | Product.1 | type | Product.2 | Order | method | type.1 | Retailer | country | Revenue |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | United | States | 315044.33 |
| 1 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Canada | NaN | 14313.48 |
| 2 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Mexico | NaN | 156644.47 |
| 3 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Brazil | NaN | 59191.72 |
| 4 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Japan | NaN | 7029.33 |

图 1.18：sales.csv 的前几行

从前面的截图来看，**Year** 列似乎有正确的值，但 **line** 列中的条目没有意义。仔细检查后，很明显，本应加载到名为 **Product line** 的单个列下的数据被分成了两列（**Product** 和 **line**）。因此，该列下的前几个产品本应读作 **Camping Equipment**。**Product.1** 和 **type** 列存在类似的问题。此外，**Order** 和 **method** 列没有太大意义。事实上，其中一行中 **Order** 和 **method** 列的值为 **Water** 和 **Bag**，无法传达任何关于数据的信息。

9. 要检查空值并查看列的数据类型，请运行以下命令：

```
sales.info()
```

你的输出应如下所示：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 100 entries, 0 to 99
Data columns (total 12 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Year          100 non-null    int64  
 1   Product       100 non-null    object 
 2   line          100 non-null    object 
 3   Product.1     100 non-null    object 
 4   type          100 non-null    object 
 5   Product.2     100 non-null    object 
 6   Order         100 non-null    object 
 7   method        100 non-null    object 
 8   type.1        100 non-null    object 
 9   Retailer      100 non-null    object 
 10  country       9 non-null      object 
 11  Revenue       100 non-null    float64
dtypes: float64(1), int64(1), object(10)
memory usage: 9.5+ KB
```

图 1.19：sales.info() 的输出

从前面的输出中，你可以看到 **country** 列有缺失值（因为所有其他列都有 100 个条目）。你需要深入挖掘并找出这个问题的确切原因。在本章结束时，你将学习如何有效地解决此类问题。

现在你已经加载了数据并查看了结果，你可以观察到营销活动团队收集的数据（**data.csv**）看起来不错，没有缺失值。另一方面，销售团队收集的数据（存储在 **sales.csv** 中）有相当多的缺失值和不正确的列名。

根据你目前对 pandas 的了解，你将无法标准化数据。在学习如何做到这一点之前，你首先需要深入了解 pandas 对象的内部结构，以及数据在 pandas 中是如何存储的。

在下面的截图中，通过指定 **axis=0**，你可以对特定列中的所有行应用一个函数（例如 **sum**）：

![](img/389bbabc92eedb1411d3fb01f85446d7_63_0.png)

通过指定 **axis=1**，你可以对跨越所有列的一行应用一个函数。在下一节中，你将学习如何使用 pandas 操作原始数据，从中获取有用的见解。

## 数据操作

既然我们已经将 pandas DataFrame 的结构解构到了基础层面，那么剩余的整理任务——即创建新的 DataFrame、选择或切片 DataFrame 的部分、过滤 DataFrame 以获取某些值、连接不同的 DataFrame 等——将变得非常直观。让我们从下一节的选择和过滤开始。

> **注意**

本章列出的代码示例的 Jupyter 笔记本可以在以下链接找到：[https://packt.link/xTvR2](https://packt.link/xTvR2) 和 [https://packt.link/PGIzK](https://packt.link/PGIzK)。

## 在 PANDAS 中选择和过滤

如果你想访问电子表格中的某个特定单元格，你会通过熟悉的（列名，行名）格式来寻址该单元格。例如，当你调用单元格 A63 时，A 指的是列，63 指的是行。pandas 中的数据存储方式类似，但顺序是（行名，列名），我们可以使用相同的约定来访问 DataFrame 中的单元格。

例如，看下面的 DataFrame。**viewers** 列是 DataFrame 的索引：

| | viewers | views | users | cost | Gender |
|---|---|---|---|---|---|
| 0 | Sushmita | 31.20 | Sushmita | 2.000000 | F |
| 1 | Adam | 17.90 | Adam | 20.000000 | M |
| 2 | Benny | 265.23 | Benny | 15.000000 | M |
| 3 | Anurag | 42.47 | Anurag | 12.333333 | F |

图 1.23：示例 DataFrame

要查找 Adam 和 Anurag 的获取成本及其浏览量，我们可以使用以下代码。这里，**Adam** 和 **Anurag** 是行，**cost** 和 **views** 是列：

```
df.loc[['Adam','Anurag'], ['cost','views']]
```

运行前面的命令将生成以下输出：

| | cost | views |
|---|---|---|
| viewers | | |
| Adam | 20.000000 | 17.90 |
| Anurag | 12.333333 | 42.47 |

图 1.24：loc 函数的使用

如果你需要访问多个单元格，例如 DataFrame 中某些行和列的子集，或者更改 DataFrame 上某些列的显示顺序，你可以使用下表中列出的语法：

| 操作 | 语法 | 结果 |
|---|---|---|
| 选择一列 | df [col] | Series |
| 选择多列 | df [[col1, col2.. ]] | DataFrame |
| 按标签选择一行 | df.loc[label] | Series |
| 按整数位置选择一行 | df.iloc[loc] | Series |
| 切片行 | af [start_idx: end_idx] | DataFrame |
| 按布尔向量选择多行 | df[bool_vec] | DataFrame |

图 1.25：列出用于 pandas DataFrame 不同操作的语法的表格

在下一节中，你将学习如何在 Python 中创建 DataFrame。

## 在 PYTHON 中创建 DATAFRAME

假设你已将活动数据加载到一个 DataFrame 中。在 **revenue** 列中，你看到数字不是以期望的货币表示的。要将收入数字转换为其他各种货币，你可能需要创建一个 *测试 DataFrame*，其中包含在你的收入计算过程中保持不变的汇率。

创建此类测试 DataFrame 有两种方法——创建全新的 DataFrame，或者复制或切片先前存在的 DataFrame：

- **创建新的 DataFrame**：你通常使用 **DataFrame** 函数来创建一个全新的 DataFrame。该函数直接将 Python 对象转换为 pandas DataFrame。**DataFrame** 函数通常适用于任何可迭代的数据集合，例如 **dict** 和 **list**。你也可以向它传递一个空集合或单例集合。

例如，通过以下任一行代码，你将得到相同的 DataFrame：

```
df=pd.DataFrame({'Currency': pd.Series(['USD','EUR','GBP']),\n                  'ValueInINR': pd.Series([70, 89, 99])})

df=pd.DataFrame.from_dict({'Currency': ['USD','EUR','GBP'],\n                           'ValueInINR':[70, 89, 99]})
df.head()
```

以这两种方式中的任何一种运行命令都将生成以下输出：

| | Currency | ValueInINR |
|---|---|---|
| 0 | USD | 70 |
| 1 | EUR | 89 |
| 2 | GBP | 99 |

图 1.26：通过两种不同方式创建 DataFrame 生成的输出

- **复制或切片先前存在的 DataFrame**：创建 DataFrame 的第二种方法是复制先前存在的 DataFrame。你的第一直觉可能是做类似 `obj1 = obj2` 的事情。然而，由于两个对象共享对内存中同一对象的引用，更改 `obj2` 也会更改 `obj1`，反之亦然。

你可以使用一个名为 **deepcopy** 的标准库函数来解决这个问题。**deepcopy** 函数允许用户递归地遍历引用所指向的对象，并创建全新的对象。

因此，当你想要复制先前存在的 DataFrame 并且不希望先前的 DataFrame 受新 DataFrame 中修改的影响时，你需要使用 **deepcopy** 函数。你也可以切片先前存在的 DataFrame 并将其传递给该函数，它将被视为一个新的 DataFrame。

例如，以下代码片段将递归地将 `df`（参见 *图 1.26*）中的所有内容复制到 `df1`。现在，你对 `df1` 所做的任何更改都不会影响 `df`：

```
import pandas
import copy
df1 = df.copy(deep=True)
```

`df1` 的内容将与我们在 *图 1.26* 中看到的相同。

在下一节中，你将了解可以帮助你向 pandas DataFrame 添加或删除属性的函数。

## 添加和删除属性和观测值

pandas 提供以下函数来添加和删除行（观测值）和列（属性）：

- **df['col'] = s**：这会向 DataFrame **df** 添加一个新列 **col**，创建一个包含来自 Series **s** 的值的新列。
- **df.assign(c1 = s1, c2 = s2...)**：此方法一次性向 **df** DataFrame 添加新列 **c1**、**c2** 等，以及对应的 Series **s1**、**s2** 等。
- **df.append(df2)**：此方法将 **df2** DataFrame 中的值添加到 **df** DataFrame 的底部，前提是 **df2** 的列与 **df** 的列匹配。
- **df.drop(labels, axis)**：此方法删除由标签和相应轴指定的行或列，或直接由索引或列名指定的行或列。

例如，在 *图 1.26* 中创建的 DataFrame 中，如果我们想删除 **Currency** 列，相应的代码如下：

```
df=df.drop(['Currency'],axis=1)
```

输出应如下所示：

| | ValueInINR |
|---|---|
| **0** | 70 |
| **1** | 89 |
| **2** | 99 |

图 1.27：从 df DataFrame 中删除 Currency 列时的输出

- **df.dropna(axis, how)**：根据传递给 **how** 的参数，此方法决定是删除在任何字段或所有字段中具有缺失值的行（或如果 **axis = 1** 则为列）。如果未传递参数，**how** 的默认值为 **any**，**axis** 的默认值为 **0**。
- **df.drop_duplicates(keep)**：此方法删除 DataFrame 中具有重复值的行，并保留第一个（**keep = 'first'**）、最后一个（**keep = 'last'**）或不保留任何出现（**keep = False**）。

DataFrame 也可以使用 **concat** 函数顺序组合：

- **pd.concat([df1, df2...])**：此方法创建一个新的 DataFrame，其中按顺序组合了 **df1**、**df2** 和所有其他 DataFrame。它将自动组合组合 DataFrame 中具有相同名称的列。

在下一节中，你将学习如何将来自不同 DataFrame 的数据组合到单个 DataFrame 中。

## 组合数据

假设产品团队向你发送了公司生产的热门产品的价格详情。数据存储在一个名为 **df_products** 的 DataFrame 中，包含以下信息：

| | CampaignYear | ProductPrice | ProductVersion |
|---|---|---|---|
| 0 | 2015 | 199 | v1 |
| 1 | 2016 | 199 | v1 |
| 2 | 2017 | 199 | v1 |
| 3 | 2018 | 299 | v2 |
| 4 | 2019 | 299 | v2 |
| 5 | 2020 | 349 | v2 |
| 6 | 2021 | 349 | v3 |

图 1.28：df_products DataFrame 的内容

财务团队也向你发送了这些产品的收入详情，存储在一个名为 **df_revenue** 的 DataFrame 中。它包含以下详细信息：

| | CampaignYear | Revenue |
|---|---|---|
| 0 | 2016 | 9473 |
| 1 | 2017 | 8422 |
| 2 | 2018 | 9987 |
| 3 | 2019 | 7994 |
| 4 | 2020 | 9530 |
| 5 | 2021 | 9444 |

图 1.29：df_revenue DataFrame 的内容

请注意，在这两个 DataFrame 中，**CampaignYear** 列是共有的；然而，由于财务团队没有 2015 年活动的详细信息，该条目在 **df_revenue** DataFrame 中缺失。现在，假设你想将这两个 DataFrame 中的数据合并到一个 DataFrame 中。最简单的方法是使用 **pd.merge** 函数：

```
df_combined = pd.merge(df_products, df_revenue)
```

> **注意**

在前面的代码中，**df_products** 被视为左侧 DataFrame，而 **df_revenue** 被视为右侧 DataFrame。

合并后的 DataFrame 内容应如下所示：

| | CampaignYear | ProductPrice | ProductVersion | Revenue |
|---|---|---|---|---|
| 0 | 2016 | 199 | v1 | 9473 |
| 1 | 2017 | 199 | v1 | 8422 |
| 2 | 2018 | 299 | v2 | 9987 |
| 3 | 2019 | 299 | v2 | 7994 |
| 4 | 2020 | 349 | v2 | 9530 |
| 5 | 2021 | 349 | v3 | 9444 |

**图 1.30：** 合并后的 DataFrame 内容

从 *图 1.30* 的输出中可以看到，DataFrame 是基于共有列（即 **CampaignYear**）合并的。你会注意到 **CampaignYear 2015** 的数据缺失了。为了解释这一现象，让我们了解一下幕后发生了什么。

当我们运行 **merge()** 命令时，pandas 基于两个数据集中的共有列——即 **CampaignYear**——合并了 **df_products** 和 **df_revenue**。如果两个数据集中有多个共享列，我们需要指定要合并的确切列，如下所示：

```
df_combined = pd.merge(df_products, df_revenue, on = "CampaignYear")
```

现在，由于 **CampaignYear** 列是两个 DataFrame 之间唯一共享的列，并且其中一个 DataFrame 中缺少 2015 年的条目（因此不是一个共享值），它在合并后的数据集中被排除了。

如果我们仍然想查看 2015 年产品的价格和版本，并让该年的收入为空白呢？我们可以使用 **how** 参数来微调 DataFrame 的合并方式。

借助 **how** 参数，你可以用四种不同的方式合并 DataFrame：

| 连接方式 | 语法 | 描述 |
| :--- | :--- | :--- |
| 内连接 | pd.merge(df, df1, how = "inner") | 连接两个 DataFrame 中都存在键的行。 |
| 外连接 | pd.merge(df, df1, how = 'outer') | 连接任一 DataFrame 中存在键的行。 |
| 左连接 | pd.merge(df, df1, how = 'left') | 连接第一个 DataFrame 中存在键的行。 |
| 右连接 | pd.merge(df, df1, how = 'right') | 连接第二个 DataFrame 中存在键的行。 |

图 1.31：描述不同连接方式的表格

下图显示了两个示例 DataFrame **df1** 和 **df2**，以及对这些 DataFrame 执行各种连接的结果：

![](img/389bbabc92eedb1411d3fb01f85446d7_71_0.png)

在前面的图中，**外连接** 返回 **df1** 和 **df2** 中的所有记录，无论是否匹配（任何缺失值都用 **NaN** 条目填充）。例如，如果我们想对产品和收入 DataFrame 进行外连接，我们需要运行以下命令：

```
df_combined_outer = pd.merge(df_products, df_revenue, how = 'outer')
```

输出应如下所示：

| | CampaignYear | ProductPrice | ProductVersion | Revenue |
|---|---|---|---|---|
| 0 | 2015 | 199 | v1 | NaN |
| 1 | 2016 | 199 | v1 | 9473.0 |
| 2 | 2017 | 199 | v1 | 8422.0 |
| 3 | 2018 | 299 | v2 | 9987.0 |
| 4 | 2019 | 299 | v2 | 7994.0 |
| 5 | 2020 | 349 | v2 | 9530.0 |
| 6 | 2021 | 349 | v3 | 9444.0 |

图 1.33：外连接

你可以看到，使用 **外连接**，即使未匹配的行（**2015**）也被包含在内。

**内连接** 返回 **df1** 和 **df2** 中具有匹配值的记录。从 *图 1.32* 中，你可以看到这些是 **6** 和 **7**。如果你使用内连接合并产品和收入 DataFrame，你将得到与 *图 1.33* 中相同的输出。默认情况下，pandas 使用内连接。

**左连接** 返回左侧 DataFrame 中的所有记录以及右侧 DataFrame 中的匹配记录。如果有任何值缺失，它将用 **NaN** 值填充这些条目。在产品和收入 DataFrame 中，对 **CampaignYear** 列进行左连接将返回代表 **2015** 的行，只是收入条目将是 **NaN**。

**右连接** 的工作方式类似于左连接，不同之处在于它返回右侧 DataFrame 中的所有记录以及左侧 DataFrame 中的匹配记录。

到目前为止，你已经了解了如何合并具有相同列名的 DataFrame。但是，如果你尝试合并包含共同数据但列名不同的 DataFrame 呢？在这种情况下，你必须指定左侧和右侧 DataFrame 的列名，如下所示：

```
df_combined_specific = pd.merge(df_products, df_revenue, left_on="CampaignYear", right_on="CampaignYear2")
```

在前面的代码块中，`left_on` 指定了左侧 DataFrame（`df_products`）的列名，而 `right_on` 指定了右侧 DataFrame（`df_revenue`）的列名。

在本节中，你已经了解了如何连接 DataFrame。在下一节中，你将了解如何处理缺失值。

## 处理缺失数据

作为营销分析师，你会经常遇到包含缺失值的数据。例如，假设你将一个 **产品类别** 表与一个 **广告观看量** 表连接起来。合并这两个表后，你可能会发现并非所有产品类别在 **广告观看量** 表中都有对应的值。例如，如果一家公司在热带国家没有为冬季服装投放广告，那么这些产品在 **广告观看量** 表中的值就会缺失。在处理现实世界的数据时，这种情况相当常见。

这是另一个缺失数据的例子，其中 DataFrame 中的 **category** 列有一个缺失值（由 **NaN** 标记）：

| | cities | adult_viewers | aged_viewers | young_viewers |
|---|---|---|---|---|
| 0 | [Delhi, Mumbai] | 2500000 | 2300000 | 2000000 |
| 1 | [Lucknow, Bhopal] | 3500000 | 2800000 | 3000000 |
| 2 | [Chennai, Bangalore] | 1600000 | 2000000 | 1500000 |
| 3 | [Kolkata, Hyderabad] | 2000000 | 2000000 | 1500000 |

图 1.34：示例 DataFrame

虽然处理缺失值的方法因缺失值的位置和特定的业务用例而异，但这里有一些你可以采用的一般策略：

- 你可以使用 `df.dropna` 完全删除缺失值，如前面 *添加和删除属性与观察值* 部分所述。
- 你也可以使用 `df.fillna()` 同时替换所有缺失值。

使用 **fillna()** 时，要填入的值在很大程度上取决于上下文和数据的用例。例如，你可以用缺失值所在列的平均值替换所有缺失值：

```
df.fillna(df.mean())
```

然后你应该得到以下输出：

| | category | cities | adult_viewers | aged_viewers | young_viewers |
|---|---|---|---|---|---|
| 0 | 1.0 | [Delhi, Mumbai] | 2500000 | 2300000 | 2000000 |
| 1 | 2.0 | [Lucknow, Bhopal] | 3500000 | 2800000 | 3000000 |
| 2 | 3.0 | [Chennai, Bangalore] | 1600000 | 2000000 | 1500000 |
| 3 | 2.0 | [Kolkata, Hyderabad] | 2000000 | 2000000 | 1500000 |

图 1.35：`df.fillna(df.mean())` 命令的输出

或者使用数据的中位数，如本例所示：

```
df.fillna(df.median())
```

然后你应该得到以下输出：

| | category | cities | adult_viewers | aged_viewers | young_viewers |
|---|---|---|---|---|---|
| 0 | 1.0 | [Delhi, Mumbai] | 2500000 | 2300000 | 2000000 |
| 1 | 2.0 | [Lucknow, Bhopal] | 3500000 | 2800000 | 3000000 |
| 2 | 3.0 | [Chennai, Bangalore] | 1600000 | 2000000 | 1500000 |
| 3 | 2.0 | [Kolkata, Hyderabad] | 2000000 | 2000000 | 1500000 |

图 1.36：`df.fillna(df.median())` 命令的输出

或者，使用一些值，例如 –1（或你选择的任何数字），如果你想让该记录在分析中脱颖而出：

```
df.fillna(-1)
```

然后你应该得到以下输出：

| | category | cities | adult_viewers | aged_viewers | young_viewers |
|---|---|---|---|---|---|
| 0 | 1.0 | [Delhi, Mumbai] | 2500000 | 2300000 | 2000000 |
| 1 | 2.0 | [Lucknow, Bhopal] | 3500000 | 2800000 | 3000000 |
| 2 | 3.0 | [Chennai, Bangalore] | 1600000 | 2000000 | 1500000 |
| 3 | -1.0 | [Kolkata, Hyderabad] | 2000000 | 2000000 | 1500000 |

图 1.37：使用 df.fillna 函数

为了更好地处理缺失值，你可以使用一些其他内置函数。这些函数将帮助你快速检查 DataFrame 是否包含任何缺失值。

你可以使用 **isnull()** 函数检查包含缺失值的切片：

```
df.isnull()
```

此命令将返回如下输出：

| | category | cities | adult_viewers | aged_viewers | young_viewers |
|---|---|---|---|---|---|
| 0 | False | False | False | False | False |
| 1 | False | False | False | False | False |
| 2 | False | False | False | False | False |
| 3 | True | False | False | False | False |

图 1.38：使用 .isnull 函数

包含空值的条目将显示为 **True**。如果不是，则显示为 **False**。

类似地，你可以使用 **isna** 函数检查单个元素是否为 **NA**。这里，我们对 **category** 列使用 **isna** 函数：

```
df[['category']].isna
```

该命令将为你提供一个布尔输出。**True** 表示元素为空，**False** 表示不为空：

| | category |
|---|---|
| 0 | False |
| 1 | False |
| 2 | False |
| 3 | True |

图 1.39：在列上使用 isna 函数

在下一个练习中，你将合并不同的 DataFrame 并处理缺失值。

## 练习 1.03：合并 DataFrame 并处理缺失值

作为即将到来的假日营销活动的一部分，公司希望了解一家专门销售儿童玩具的电子商务网站的客户获取成本。作为营销分析师，你现在需要深入研究之前活动的历史记录，并为当前活动提出营销预算建议。

在这个练习中，你将把两个 CSV 文件 **timeSpent.csv** 和 **cost.csv** 导入到 DataFrame **df1** 和 **df2** 中。**df1** DataFrame 包含用户的详细信息以及在网站上花费的时间。**df2** DataFrame 包含用户获取成本。

你将把包含用户花费时间的 DataFrame 与包含用户获取成本的另一个 DataFrame 合并。你将合并这两个 DataFrame 以了解用户行为。

执行以下步骤以实现本练习的目标：

1.  导入你将在本练习中使用的 **pandas** 模块：

```
import pandas as pd
```

2.  将 CSV 文件加载到 DataFrame **df1** 和 **df2** 中：

```
df1 = pd.read_csv("timeSpent.csv")
df2 = pd.read_csv("cost.csv")
```

> **注意**
> 你可以在 [https://packt.link/bpfVk](https://packt.link/bpfVk) 找到 **timeSpent.csv** 文件，在 [https://packt.link/pmpkK](https://packt.link/pmpkK) 找到 **cost.csv** 文件。
> 另外，请务必根据这些文件在你系统上的保存位置修改路径（加粗部分）。

3.  使用 **head()** 函数检查第一个 DataFrame 的前几行：

```
df1.head()
```

你应该得到以下输出：

| | users | timeSpent |
|---|---|---|
| 0 | Sushmita | 31.266056 |
| 1 | Adam | 17.900529 |
| 2 | Benny | 265.236086 |
| 3 | Anurag | 42.470696 |

图 1.40：df1 的内容

你可以看到 DataFrame **df1** 有两列——**users** 和 **timeSpent**。

4.  接下来，查看第二个数据集的前几行：

```
df2.head()
```

你应该得到以下输出：

| | users | cost |
|---|---|---|
| 0 | Adam | 20.0 |
| 1 | Anurag | NaN |
| 2 | Benny | 15.0 |
| 3 | Sushmita | 2.0 |
| 4 | Apoorva | 7.0 |

图 1.41：df2 的内容

如你所见，DataFrame **df2** 有两列——**users** 和 **cost**。在 cost 列中，有一个 **NaN** 值。

5.  对 **df1** 和 **df2** 进行左连接，并将输出存储在 DataFrame **df** 中。使用左连接，因为我们只对在网站上花费时间的用户感兴趣。指定连接键为 **"users"**：

```
df = df1.merge(df2, on="users", how="left")
df.head()
```

你的输出现在应该如下所示：

| | users | timeSpent | cost |
|---|---|---|---|
| 0 | Sushmita | 31.266056 | 2.0 |
| 1 | Adam | 17.900529 | 20.0 |
| 2 | Benny | 265.236086 | 15.0 |
| 3 | Anurag | 42.470696 | NaN |

图 1.42：使用 merge 和 fillna 函数

6.  你会在前面的输出中观察到一些缺失值（**NaN**）。这类场景非常常见，因为你可能无法捕获与用户相关的某些细节。这可能是因为一些用户是自然访问网站的，因此获取成本为零。

这些缺失值可以用值 **0** 替换。使用以下代码：

```
df = df.fillna(0)
df.head()
```

你的输出现在应该如下所示：

| | users | timeSpent | cost |
|---|---|---|---|
| 0 | Sushmita | 31.266056 | 2.0 |
| 1 | Adam | 17.900529 | 20.0 |
| 2 | Benny | 265.236086 | 15.0 |
| 3 | Anurag | 42.470696 | 0.0 |

**图 1.43：使用 fillna 函数填充缺失值**

现在，DataFrame 没有缺失值，你可以计算平均获取成本以及平均花费时间。要计算平均值，你将使用内置函数 **describe**，它提供 DataFrame 中数值列的统计信息。运行以下命令：

```
df.describe()
```

然后你应该得到以下结果：

| | timeSpent | cost |
|---|---|---|
| **count** | 4.000000 | 4.000000 |
| **mean** | 89.218342 | 9.250000 |
| **std** | 117.774200 | 9.776673 |
| **min** | 17.900529 | 0.000000 |
| **25%** | 27.924674 | 1.500000 |
| **50%** | 36.868376 | 8.500000 |
| **75%** | 98.162044 | 16.250000 |
| **max** | 265.236086 | 20.000000 |

**图 1.44：列的平均值**

从前面的截图中，你可以推断出用户的平均获取成本为 **$9.25**，平均而言，用户在网站上花费大约 **89** 秒。根据你希望在即将到来的假日季节吸引的流量，你现在可以使用以下公式计算营销预算：

```
营销预算 = 用户数量 * 获取成本
```

在这个练习中，你已经成功处理了数据中的缺失值。请记住，处理缺失值更像是一门艺术而非科学，每个场景可能都不同。在下一节中，你将学习如何在 DataFrame 上应用函数和操作。

## 在 DataFrame 上应用函数和操作

默认情况下，所有 pandas 对象上的操作都是逐元素的，并返回相同类型的 pandas 对象。例如，看以下代码：

```
df['viewers'] = df['adult_viewers'] + df['aged_viewers'] + df['young_viewers']
```

前面的代码将向 DataFrame 添加一个 **viewers** 列，其中每个观测值的值等于 **adult_viewers**、**aged_viewers** 和 **young_viewers** 列中值的总和。

类似地，以下代码将 DataFrame 中 **viewers** 列的每个数值乘以 **0.03** 或你希望作为目标 **CTR（点击率）** 的任何值：

```
df['expected clicks'] = 0.03 * df['viewers']
```

因此，执行这些操作后，你的 DataFrame 将如下所示：

| | category | cities | adult_viewers | aged_viewers | young_viewers | viewers | expected clicks |
|---|---|---|---|---|---|---|---|
| 0 | 1.0 | [Delhi, Mumbai] | 2500000 | 2300000 | 2000000 | 6800000 | 204000.0 |
| 1 | 2.0 | [Lucknow, Bhopal] | 3500000 | 2800000 | 3000000 | 9300000 | 279000.0 |
| 2 | 3.0 | [Chennai, Bangalore] | 1600000 | 2000000 | 1500000 | 5100000 | 153000.0 |
| 3 | NaN | [Kolkata, Hyderabad] | 2000000 | 2000000 | 1500000 | 5500000 | 165000.0 |

图 1.45：pandas DataFrame 上的操作

pandas 还支持对 pandas 对象执行若干内置函数：

| 函数名 | 描述 |
|---|---|
| sum | 计算元素的总和 |
| prod | 计算元素的乘积 |
| mean | 计算元素的平均值 |
| std | 计算标准差 |
| var | 计算方差 |
| min | 查找最小值 |
| max | 查找最大值 |
| median | 计算元素的中位数 |
| any | 评估传递给集合的任何元素是否为真 |
| all | 评估传递给集合的所有元素是否为真 |

图 1.46：pandas 中使用的内置函数

> **注意**
> 请记住，pandas 对象也是 Python 对象。因此，你可以编写自定义函数来对它们执行特定任务。

要将内置或自定义函数应用于 pandas，你可以利用 **map** 和 **apply** 函数。你可以将任何内置函数、NumPy 函数或自定义函数作为参数传递给这些函数，它们将应用于列中的所有元素：

- **map**：`map` 对列中存在的每个值执行一个函数。例如，查看以下 DataFrame：

| | viewers | views | users | cost | Gender |
|---|---|---|---|---|---|
| 0 | Sushmita | 31.266056 | Sushmita | 2.000000 | Female |
| 1 | Adam | 17.900529 | Adam | 20.000000 | Male |
| 2 | Benny | 265.236086 | Benny | 15.000000 | Male |
| 3 | Anurag | 42.470696 | Anurag | 12.333333 | Female |

图 1.47：一个示例 DataFrame

现在，假设你想将 **Gender** 列的值更改为 **Female** 表示为 **F**，**Male** 表示为 **M**。这可以通过 `map` 函数来实现。你需要以字典的形式将值传递给 `map` 函数：

```
df['Gender']=df['Gender'].map({"Female":"F","Male":"M"})
```

你应该得到以下结果：

| | viewers | views | users | cost | Gender |
|---|---|---|---|---|---|
| 0 | Sushmita | 31.266056 | Sushmita | 2.000000 | F |
| 1 | Adam | 17.900529 | Adam | 20.000000 | M |
| 2 | Benny | 265.236086 | Benny | 15.000000 | M |
| 3 | Anurag | 42.470696 | Anurag | 12.333333 | F |

图 1.48：使用 map 函数

在前面的截图中，你可以看到 **Gender** 列中的值现在显示为 **M** 和 **F**。

- **apply**：这会将函数应用于传递的对象并返回一个 DataFrame。它可以轻松地接受多个列作为输入。它还接受 **axis** 参数，具体取决于函数的应用方式。例如，假设在以下 DataFrame 中，你想对用户在不同类别中的所有购买进行求和，并将总和存储在一个新列中：

| | viewers | views | users | electronics | food | furniture |
|---|---|---|---|---|---|---|
| 0 | Sushmita | 31.266056 | Sushmita | 42.470696 | 14.177886 | 77.557639 |
| 1 | Adam | 17.900529 | Adam | 31.266056 | 209.896774 | 107.488676 |
| 2 | Benny | 265.236086 | Benny | 265.236086 | 0.658621 | 112.095155 |
| 3 | Anurag | 42.470696 | Anurag | 17.900529 | 192.594603 | 152.935554 |

图 1.49：示例 DataFrame

你可以借助 **apply** 函数来实现这一点，如下所示：

```
df1['purchase']=df1[['electronics','food','furniture']]\
    .apply(np.sum,axis=1)
df1
```

> **注意**
> 在前面的代码中，由于你使用了 NumPy，因此在尝试运行代码之前需要导入 **numpy** 库。你可以通过使用 **import numpy as np** 来完成此操作。

然后你应该得到以下结果：

| viewers | views | users | electronics | food | furniture | purchase |
|---|---|---|---|---|---|---|
| 0 | Sushmita | 31.266056 | Sushmita | 42.470696 | 14.177886 | 77.557639 | 134.206221 |
| 1 | Adam | 17.900529 | Adam | 31.266056 | 209.896774 | 107.488676 | 348.651506 |
| 2 | Benny | 265.236086 | Benny | 265.236086 | 0.658621 | 112.095155 | 377.989862 |
| 3 | Anurag | 42.470696 | Anurag | 17.900529 | 192.594603 | 152.935554 | 363.430686 |

图 1.50：使用 apply 函数

在前面的截图中，你可以看到创建了一个新列 **purchase**，它是 **electronics**、**food** 和 **furniture** 列的总和。

在本节中，你学习了如何将函数和操作应用于 DataFrame 的列和行。在下一节中，你将了解如何对数据进行分组。

## 数据分组

假设根据某些条件，你想将函数应用于 DataFrame 的多行。例如，当你想分别计算每种货币的产品价格总和时，可能需要这样做。解决这个问题的 Pythonic 方法是根据你想要聚合的键对 DataFrame 进行切片，然后将函数应用于该组，存储值，然后继续处理下一组。pandas 提供了一种更好的方法来执行此操作，即使用 **groupby** 函数。

让我们看以下 DataFrame：

| | viewers | views | users | cost | Gender |
|---|---|---|---|---|---|
| 0 | Sushmita | 31.266056 | Sushmita | 2.000000 | F |
| 1 | Adam | 17.900529 | Adam | 20.000000 | M |
| 2 | Benny | 265.236086 | Benny | 15.000000 | M |
| 3 | Anurag | 42.470696 | Anurag | 12.333333 | F |

图 1.51：示例 DataFrame

如果你想根据性别找出总获取成本，可以使用以下代码：

```
df.groupby('Gender')['cost'].sum()
```

然后你应该得到以下输出：

```
Gender
F    14.333333
M    35.000000
Name: cost, dtype: float64
```

图 1.52：使用 groupby 函数

在前面的截图中，你可以看到男性用户的获取成本高于女性用户。在下一个练习中，你将实现一些到目前为止学到的操作。

## 练习 1.04：应用数据转换

在 *练习 1.01，加载存储在 JSON 文件中的数据* 中，你处理了一个包含购物应用用户详细信息的 JSON 文件。在那里，你的任务是验证数据是否正确加载，并提供一些关于其中包含信息的答案。既然你已确认数据加载正确，你将再次使用相同的数据集，但这次，你将分析底层数据。此外，这次你将回答营销团队提出的一些有趣问题：

- 用户的平均年龄是多少？
- 用户最喜欢的水果是什么？
- 你有更多女性客户吗？
- 有多少用户是活跃的？

本练习旨在让你习惯于对 DataFrame 执行常规和 **groupby** 操作，并对其应用函数。你将使用 GitHub 上的 **user_info.json** 文件。

> **注意**
> 你可以在以下链接找到 **user_info.json** 文件：
> https://packt.link/Gi2O7。

1. 使用以下命令导入 **pandas** 模块：

```
import pandas as pd
```

2. 使用以下命令将 **user_info.json** 文件读入 pandas DataFrame **user_info**：

```
user_info = pd.read_json('user_info.json')
```

> **注意**
> 确保根据 JSON 文件在你系统上的位置更改路径（加粗部分）。如果你从存储 JSON 文件的同一目录运行 Jupyter notebook，你可以无需任何修改即可运行前面的代码。

3. 现在，通过检查 DataFrame 中的前几个值来检查数据是否正确加载。使用 **head()** 命令执行此操作：

```
user_info.head()
```

你应该得到以下输出：

| _id | index | guid | isActive | balance | picture | age |
|---|---|---|---|---|---|---|
| 0 | 5c0a28d7a647437fd3d3a6aa | 0 | 832f1af4-fb18-4ba8-b032-f4cbf343dbe9 | False | $3,806.93 | http://placehold.it/32x32 | 20 |
| 1 | 5c0a28d780f6278b11586ab1 | 1 | 4306cb37-9506-48c2-8ccf-e69a063589ee | True | $3,330.01 | http://placehold.it/32x32 | 22 |

图 1.53：head 函数在 user_info 上的输出

> **注意**
> 前面的输出中并未显示所有列和行。

数据包含客户的会话信息，以及他们的人口统计详细信息、联系信息和其他详细信息。

4. 现在，使用以下命令查看属性及其内部的数据：

```
user_info.info()
```

## 活动 1.01：处理数据泄露

在大多数情况下，我们接收到的数据并不干净。可能会存在诸如缺失值、数据类型错误、数据未正确加载到列中等问题。作为营销分析师，你必须清理这些数据并将其转换为可用格式，以便进一步分析并挖掘有用信息。

在本活动中，你将解决在*练习 1.02：从多个来源加载数据*中遇到的问题。你将首先加载 **sales.csv**，其中包含过去几年不同客户在商店购买的一些历史销售数据。你可能还记得，加载到 DataFrame 中的数据不正确，因为某些列的值被错误地填充到了其他列中。本活动的目标是清理 DataFrame 并将其转换为可用形式。

你需要将文件读取到 pandas DataFrame 中，并准备输出以便用于进一步分析。请遵循以下步骤：

1.  打开一个新的 Jupyter notebook 并导入 **pandas** 模块。
2.  将 **sales.csv** 中的数据加载到一个名为 **sales** 的单独 DataFrame 中，并查看生成的 DataFrame 的前几行。

> **注意**
> 你可以在 [https://packt.link/IDGB4](https://packt.link/IDGB4) 找到 **sales.csv** 文件。

你应该得到以下输出：

| | Year | Product | line | Product.1 | type | Product.2 | Order | method | type.1 | Retailer | country | Revenue |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | United | States | 315044.33 |
| 1 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Canada | NaN | 14313.48 |
| 2 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Mexico | NaN | 156644.47 |
| 3 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Brazil | NaN | 59191.72 |
| 4 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Japan | NaN | 7029.33 |

图 1.58：对 sales.csv 执行 head 函数的输出

3.  分析字段的数据类型。
4.  查看第一列。如果该列中的值与预期值匹配，则继续下一列；否则，用正确的值进行修复。
5.  修复第一列后，逐一检查其他列，并尝试确定值是否正确。

> **提示**
> 根据产品团队的信息，该文件包含有关其产品线（即露营设备）的信息，以及有关其旗舰产品的信息。

清理完 DataFrame 后，你的最终输出应如下所示：

| | Year | Order method | Revenue | Product line | Product type | Product | Retailer country |
|---|---|---|---|---|---|---|---|
| 0 | 2004 | Telephone | 315044.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag | United States |
| 1 | 2004 | Telephone | 14313.48 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Canada |
| 2 | 2004 | Telephone | 156644.47 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Mexico |
| 3 | 2004 | Telephone | 59191.72 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Brazil |
| 4 | 2004 | Telephone | 7029.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Japan |

图 1.59：结构化 DataFrame 的前几行

> **注意**
> 本活动的解决方案可以通过[此链接](this link)找到。

## 总结

在本章中，你学习了如何通过将数据集排列成表格格式来构建数据集。然后，你学习了如何合并来自多个来源的数据。你还学习了如何删除重复项和不必要的列。此外，你发现了如何有效处理数据中的缺失值。通过学习如何执行这些步骤，你现在具备了为进一步分析准备数据的技能。

数据处理和整理是营销分析中最重要的步骤。在任何项目中，大约 60% 的工作都花在数据处理和探索上。正确的数据处理可以揭示大量价值和见解。作为营销分析师，你将处理各种各样的数据源，因此你在本章中获得的技能将帮助你对各种格式的数据执行常见的数据清理和整理任务。

在下一章中，你将加深对 pandas 的理解，并学习如何重塑和分析 DataFrame，以便更好地可视化和总结数据。你还将看到如何直接高效地解决通用的业务关键问题。

## 2

## 数据探索与可视化

**学习目标**

在本章中，你将学习如何探索、分析和重塑数据，从而揭示对业务至关重要的数据属性——这是营销分析师技能库中的一项关键技能。你将发现能够帮助你从数据中提取汇总和描述性统计信息的函数。你将构建数据透视表，并执行比较测试和分析，以发现不同数据点之间隐藏的关系。之后，你将使用两个最受欢迎的Python包——Matplotlib和seaborn——来创建具有影响力的可视化图表。

## 引言

“这些数据对业务有什么意义？”这是你每次开始处理新的原始数据集时都需要提出的关键问题。即使你已经清理和准备好了原始数据，仅仅通过浏览成千上万的行和列，你也无法从中得出可操作的见解。为了能够以一种为业务提供价值的方式呈现数据，你可能需要将相似的行分组、重新排列列、生成详细的图表等等。操作和可视化数据，以揭示利益相关者能够轻松理解和实施的见解，是营销分析师工具箱中的一项关键技能。本章将重点学习这项技能。

在上一章中，你学习了如何借助pandas转换原始数据。你了解了如何清理数据和处理缺失值，之后数据可以被组织成表格形式。结构化的数据可以进一步分析，从而从中提取有意义的信息。

在本章中，你将发现能够帮助你更详细地探索和可视化数据的函数和库。你将通过解决一些对企业至关重要的问题来学习探索和分析数据的技术，例如识别对营销有用的属性、分析关键绩效指标、执行比较分析以及生成见解和可视化图表。你将使用Python中的pandas、Matplotlib和seaborn库来解决这些问题。

让我们首先了解如何识别能够帮助我们从数据中获取见解的属性。

## 识别并聚焦于正确的属性

无论你是试图实现营销目标还是解决现有营销活动中的问题，一个结构化的数据集都可能包含大量的行和列。在这种情况下，通过研究每个属性来得出可操作的见解可能既具有挑战性又耗时。你的数据分析技能越好，你就能在更短的时间内生成更有价值的见解。一个谨慎的营销分析师会利用他们的经验来确定研究中不需要的属性；然后，利用他们的数据分析技能，将这些属性从数据集中移除。本章将重点培养你的这些数据分析技能。

然而，学会识别正确的属性只是问题的一个方面。营销目标和活动通常涉及目标指标。这些指标可能依赖于领域知识和商业敏锐度，被称为**关键绩效指标（KPIs）**。作为一名营销分析师，你需要能够分析数据属性之间的关系，以便根据这些指标量化你的数据。例如，你可能被要求从一个包含约30列的数据集中推导出以下任何常用KPI：

- **收入**：公司在给定时间段内产生的总销售额是多少？
- **利润**：公司在扣除费用后从总销售额中赚取的金额是多少？
- **客户生命周期价值**：该指标表示公司在客户整个合作期间可预期的总收入是多少？
- **客户获取成本**：公司将潜在潜在客户转化为客户所花费的金额是多少？
- **转化率**：在你针对营销活动所针对的所有人中，实际购买了产品或使用了公司服务的人数比例是多少？
- **流失率**：有多少客户停止使用公司的服务或停止购买产品？

> **注意**

这些只是常用的KPI。你会发现营销领域中还有更多。

当然，你必须先删除不需要的列，然后使用你的数据分析工具来计算所需的指标。我们在上一章中遇到的pandas库，以函数和集合的形式提供了许多这样的工具，有助于生成见解和摘要。其中一个有用的函数是`groupby`。

## groupby() 函数

查看存储在Excel工作表中的以下数据：

![](img/389bbabc92eedb1411d3fb01f85446d7_97_0.png)

你不需要研究数据的所有属性，因为你稍后会处理它。但假设，使用这个数据集，你想分别计算以下列中存储的值的总和：**收入**、**计划收入**、**产品成本**、**数量**（所有四列由2标注）和**毛利润**（由3标注）。然后，你想按**零售商国家**列（由1标注）中列出的国家对每列的值总和进行分类。在对数据进行任何更改之前，你的首要任务是直观地分析数据并找出其中的模式。

观察数据，你可以看到国家名称重复出现的次数很多。现在，与其计算有多少个唯一出现的国家，你可以简单地使用数据透视表将这些行*分组*如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_98_0.png)

在上图中，数据不仅按不同国家分组，**计划收入**、**收入**、**产品成本**和**毛利润**的值也被求和了。这解决了我们的问题。但如果这些数据存储在DataFrame中呢？

这就是**groupby**函数派上用场的地方。

```
groupby(col) [cols].agg_func
```

此函数将**col**列中具有相似值的行分组，并将聚合函数**agg_func**应用于DataFrame中由**cols**表示的列。

例如，将示例销售数据视为一个DataFrame **df**。现在，你想按国家找出总的计划收入。为此，你需要对国家进行分组，并专注于**计划收入**列，对分组国家对应的所有值求和。在以下命令中，我们对**零售商国家**列中的值进行分组，并对**计划收入**列的相应值求和。

```
df.groupby('Retailer country')['Planned revenue'].sum()
```

你将得到类似于以下的输出：

```
Retailer country
Australia    15528551.26
Austria      16639182.90
Belgium      14347134.58
Brazil       17186250.76
Canada       39755474.14
China        44323471.84
Denmark       8657222.76
Finland      27687052.15
France       36403358.11
Germany      35657691.13
Name: Planned revenue, dtype: float64
```

图2.3：使用groupby()计算总计划收入

前面的输出显示了按国家分组的计划收入总和。为了帮助我们更好地将此处得到的结果与*图2.2*中数据透视表的结果进行比较，我们还可以链接另一个命令如下：

```
df.groupby('Retailer country')['Planned revenue'].sum().round()
```

你应该得到以下输出：

```
Retailer country
Australia    15528551.0
Austria      16639183.0
Belgium      14347135.0
Brazil       17186251.0
Canada       39755474.0
China        44323472.0
Denmark       8657223.0
Finland      27687052.0
France       36403358.0
Germany      35657691.0
Name: Planned revenue, dtype: float64
```

图2.4：链接多个函数到groupby

如果我们将前面的输出与*图2.2*中得到的结果进行比较，可以看到，我们使用pandas内置函数实现了与Excel中数据透视表功能相同的结果。

与**groupby**函数一起使用的最常见聚合函数如下：

- **count()**：此函数返回列中值的总数。
- **min()**：此函数返回列中的最小值。
- **max()**：此函数返回列中的最大值。
- **mean()**：此函数返回列中所有值的平均值。
- **median()**：此函数返回列中的中位数。
- **mode()**：此函数返回列中出现频率最高的值。

接下来，让我们探讨另一个可以帮助我们获取有用洞察的pandas函数。

## UNIQUE( ) 函数

虽然你知道如何根据某些属性对数据进行分组，但有时你不知道应该选择哪个属性来分组数据（甚至进行其他分析）。例如，假设你想关注*客户生命周期*价值，以设计有针对性的营销活动。你的数据集包含诸如*最近购买时间*、*购买频率*和*消费金额*等属性。仅查看数据集，你无法理解每列中属性的变化情况。例如，一列可能包含许多具有大量唯一值的行，使得难以对其使用**groupby()**函数。另一列则可能充满重复值，且只有两个唯一值。因此，在进行进一步分析之前，检查列中值的变化程度至关重要。pandas提供了一个非常方便的函数来完成此操作，它被称为**unique()**。

例如，假设你有一个名为**customerdetails**的数据集，其中包含客户姓名、ID和国家/地区。数据存储在DataFrame **df**中，你想查看所有客户所在国家/地区的列表。

| 客户ID | 客户姓名 | 国家/地区 |
|---|---|---|
| 0 | 101 | Tom | 澳大利亚 |
| 1 | 102 | Fred | 加拿大 |
| 2 | 103 | Amy | 西班牙 |
| 3 | 104 | Sergio | 西班牙 |
| 4 | 105 | Amy | 印度 |
| 5 | 106 | Dominic | 奥地利 |
| 6 | 107 | Xi | 中国 |
| 7 | 108 | Hector | 日本 |
| 8 | 109 | Annie | 瑞士 |

**图2.5：DataFrame df**

仅通过查看数据，你就会发现**Country**列中有很多国家/地区。一些国家/地区名称被多次重复。要了解你的客户在全球的分布情况，你需要*筛选出*此列中的所有唯一值。为此，你可以按如下方式使用unique函数：

```
df['Country'].unique()
```

你应该得到以下输出：

```
array(['Australia', 'Canada', 'Spain', 'India', 'Austria', 'China',
       'Japan', 'Switzerland', 'UK', 'New Zealand', 'USA'], dtype=object)
```

**图2.6：不同的国家/地区名称**

从前面的输出中，你可以看到客户来自以下国家/地区——澳大利亚、加拿大、西班牙、印度、奥地利、中国、日本、瑞士、英国、新西兰和美国。

现在你知道了你的客户属于哪些国家/地区，你可能还想知道每个国家/地区有多少客户。这可以通过pandas提供的**value_counts()**函数来处理。

## VALUE_COUNTS( ) 函数

有时，除了查看列中的唯一值是什么，你还想知道该列中每个唯一值的计数。例如，如果在运行**unique()**函数后，你发现在一个包含1,000行的列中，只有**Product 1**、**Product 2**和**Product 3**这三个值是重复的；你可能想知道该列中每个产品的条目数。在这种情况下，你可以使用**value_counts()**函数。此函数显示类别的唯一值及其计数。

让我们重新审视上一节中遇到的**customerdetails**数据集。要找出每个国家/地区的客户数量，我们可以按如下方式使用**value_counts()**函数：

```
df['Country'].value_counts()
```

你将得到类似以下的输出：

```
UK                 2
Australia          2
Spain              2
USA                2
Austria            2
Canada             2
New Zealand        2
India              2
Japan              2
Switzerland        1
China              1
Name: Country, dtype: int64
```

**图2.7：value_counts函数的输出**

从前面的输出中，你可以看到每个国家/地区的计数都列在国家/地区名称旁边。现在你已经掌握了这些方法，让我们来实现它们，从销售数据中获取一些洞察。

## 练习2.01：探索销售数据中的属性

你和你的团队正在为客户创建一个营销活动。他们只交给你一个名为**sales.csv**的文件，正如他们解释的那样，其中包含公司的历史销售记录。除此之外，你对这个数据集一无所知。

使用这些数据，你需要获取可用于创建全面营销活动的洞察。并非所有洞察都可能对业务有用，但既然你将首先向各个团队展示你的发现，那么对一个团队有用的洞察可能对另一个团队并不重要。因此，你的方法是收集尽可能多的可操作洞察，并将其呈现给利益相关者。

你既不知道这些历史销售的时间范围，也不知道公司销售哪些产品。从GitHub下载文件**sales.csv**，并创建尽可能多的可操作洞察。

> **注意**
你可以在以下链接找到**sales.csv**：https://packt.link/Z2gRS。

1. 打开一个新的Jupyter Notebook来实现此练习。将文件保存为**Exercise2-01.ipynb**。在一个新的Jupyter Notebook单元格中，按如下方式导入**pandas**库：

```
import pandas as pd
```

2. 创建一个名为**sales**的新pandas DataFrame，并将**sales.csv**文件读入其中。通过使用**head()**命令检查DataFrame中的前几个值，来检查数据是否正确加载：

```
sales = pd.read_csv('sales.csv')
sales.head()
```

> **注意**
请确保根据CSV文件在你系统上的位置更改路径（高亮显示）。如果你从CSV文件存储的同一目录运行Jupyter Notebook，你可以无需任何修改即可运行前面的代码。

你的输出应如下所示：

| | 年份 | 产品线 | 产品类型 | 产品 | 订单方式类型 | 零售商国家/地区 | 收入 | 计划收入 | 产品成本 | 数量 | 单位成本 | 单位价格 | 毛利润 | 单位销售价格 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2004 | 高尔夫装备 | 高尔夫配件 | Course Pro Golf and Tee Set | 销售拜访 | 美国 | 5819.70 | 6586.16 | 1733.2 | 619.0 | 2.8 | 10.64 | 4086.50 | 5.105 |
| 1 | 2004 | 高尔夫装备 | 高尔夫配件 | Course Pro Golf and Tee Set | 销售拜访 | 英国 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2005 | 高尔夫装备 | 高尔夫配件 | Course Pro Golf and Tee Set | 销售拜访 | 美国 | 10904.28 | 11363.52 | 2990.4 | 1068.0 | 2.8 | 10.64 | 7913.88 | 10.210 |
| 3 | 2005 | 高尔夫装备 | 高尔夫配件 | Course Pro Golf and Tee Set | 销售拜访 | 英国 | 27987.84 | 28855.68 | 7593.6 | 2712.0 | 2.8 | 10.64 | 20394.24 | 10.320 |
| 4 | 2006 | 高尔夫装备 | 高尔夫配件 | Course Pro Golf and Tee Set | 销售拜访 | 美国 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

**图2.8：sales.csv的前五行**

3. 使用以下代码检查DataFrame的列：

```
sales.columns
```

这将产生以下输出：

```
Index(['Year', 'Product line', 'Product type', 'Product', 'Order method type',
       'Retailer country', 'Revenue', 'Planned revenue', 'Product cost',
       'Quantity', 'Unit cost', 'Unit price', 'Gross profit',
       'Unit sale price'],
      dtype='object')
```

**图2.9：sales.csv中的列**

4. 使用以下代码，利用**info**函数打印**sales** DataFrame各列的数据类型：

```
sales.info()
```

这应该会给你以下输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 17823 entries, 0 to 17822
Data columns (total 14 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Year              17823 non-null  int64  
 1   Product line      17823 non-null  object 
 2   Product type      17823 non-null  object 
 3   Product           17823 non-null  object 
 4   Order method type 17823 non-null  object 
 5   Retailer country  17823 non-null  object 
 6   Revenue           6045 non-null   float64
 7   Planned revenue   6045 non-null   float64
 8   Product cost      6045 non-null   float64
 9   Quantity          5860 non-null   float64
 10  Unit cost         6045 non-null   float64
 11  Unit price        6045 non-null   float64
 12  Gross profit      6045 non-null   float64
 13  Unit sale price   6045 non-null   float64
dtypes: float64(8), int64(1), object(5)
memory usage: 1.9+ MB
```

图 2.10：关于销售 DataFrame 的信息

从前面的输出中，你可以看到 **Year** 是 **int** 数据类型，而诸如 **Product line**、**Product type** 等列是 **object** 类型。

5.  要检查数据的时间范围，请在 **Year** 列上使用 **unique** 函数：

```
sales['Year'].unique()
```

你将得到以下输出：

```
array([2004, 2005, 2006, 2007], dtype=int64)
```

图 2.11：数据跨越的年份数

你可以看到我们拥有 **2004 – 2007** 年的数据。

6.  再次使用 **unique** 函数来找出公司正在销售的产品类型：

```
sales['Product line'].unique()
```

你应该得到以下输出：

```
array(['Golf Equipment', 'Camping Equipment', 'Outdoor Protection',
       'Mountaineering Equipment'], dtype=object)
```

**图 2.12：数据涵盖的不同产品线**

你可以看到公司正在销售四种不同类型的产品。

7.  现在，检查 **Product type** 列：

```
sales['Product type'].unique()
```

你将得到以下输出：

```
array(['Golf Accessories', 'Sleeping Bags', 'Cooking Gear', 'First Aid',
       'Insect Repellents', 'Climbing Accessories'], dtype=object)
```

**图 2.13：数据涵盖的不同产品类型**

从上面的输出中，你可以看到你有六种不同的产品类型，即 **Golf Accessories, Sleeping Bags, Cooking Gear, First Aid, Insect Repellents,** 和 **Climbing Accessories**。

8.  检查 **Product** 列以找出其中存在的唯一类别：

```
sales['Product'].unique()
```

你将得到以下输出：

```
array(['Course Pro Golf and Tee Set', 'Hibernator Self - Inflating Mat',
       'TrailChef Deluxe Cook Set', 'Deluxe Family Relief Kit',
       'Course Pro Golf Bag', 'TrailChef Water Bag',
       'TrailChef Kitchen Kit', 'TrailChef Cook Set',
       'TrailChef Single Flame', 'TrailChef Double Flame',
       'Hibernator Camp Cot', 'BugShield Lotion Lite',
       'Compact Relief Kit', 'Insect Bite Relief', 'Course Pro Umbrella',
       'Course Pro Gloves', 'Firefly Climbing Lamp',
       'Firefly Rechargeable Battery', 'Granite Chalk Bag',
       'TrailChef Canteen', 'TrailChef Cup', 'TrailChef Kettle',
       'TrailChef Utensils', 'Hibernator Lite', 'Hibernator Extreme',
       'Hibernator Pad', 'Hibernator Pillow', 'BugShield Natural',
       'BugShield Spray', 'BugShield Lotion', 'BugShield Extreme',
       'Calamine Relief', 'Aloe Relief', 'Granite Carabiner',
       'Granite Belay', 'Granite Pulley', 'Firefly Charger', 'Hibernator'],
      dtype=object)
```

**图 2.14：数据集中涵盖的不同产品**

上面的输出显示了正在销售的不同产品。

9.  现在，检查 **Order method type** 列以找出客户可以下订单的方式：

```
sales['Order method type'].unique()
```

你将得到以下输出：

```
array(['Sales visit', 'Telephone', 'Web', 'Special', 'Mail', 'E-mail',
       'Fax'], dtype=object)
```

**图 2.15：人们进行购买时使用的不同方式**

正如你在前面的图中看到的，客户可以通过七种不同的订单方式下订单。

10. 在 **Retailer country** 列上再次使用相同的函数，以找出客户有业务存在的国家：

```
sales['Retailer country'].unique()
```

你将得到以下输出：

```
array(['United States', 'United Kingdom', 'Canada', 'Mexico', 'Brazil',
       'Japan', 'Korea', 'China', 'Singapore', 'Australia', 'Netherlands',
       'Sweden', 'Finland', 'Denmark', 'France', 'Germany', 'Belgium',
       'Switzerland', 'Austria', 'Italy', 'Spain'], dtype=object)
```

**图 2.16：产品已售出的国家**

前面的输出显示了公司的地理分布。

11. 既然你已经分析了分类值，现在使用 **describe** 函数快速获取数值字段的摘要：

```
sales.describe()
```

这会给出以下输出：

| | Year | Revenue | Planned revenue | Product cost | Quantity | Unit cost | Unit price | Gross profit | Unit sale price |
|---|---|---|---|---|---|---|---|---|---|
| count | 17823.000000 | 6.045000e+03 | 6.045000e+03 | 6.045000e+03 | 5860.000000 | 6045.000000 | 6045.000000 | 6.045000e+03 | 6045.000000 |
| mean | 2005.164955 | 1.038455e+05 | 1.058923e+05 | 5.701932e+04 | 4691.273549 | 58.882618 | 48.900855 | 4.336203e+04 | 44.795072 |
| std | 0.956260 | 1.836042e+05 | 1.881274e+05 | 1.117846e+05 | 8950.955313 | 348.369401 | 62.814500 | 7.185831e+04 | 58.399255 |
| min | 2004.000000 | 0.000000e+00 | 0.000000e+00 | 3.360000e+01 | 5.000000 | 0.850000 | 3.660000 | -1.336560e+04 | 0.000000 |
| 25% | 2004.000000 | 1.364924e+04 | 1.383736e+04 | 5.759760e+03 | 625.000000 | 2.760000 | 7.000000 | 7.009650e+03 | 6.580000 |
| 50% | 2005.000000 | 4.154119e+04 | 4.189571e+04 | 1.906720e+04 | 1695.000000 | 9.000000 | 18.000000 | 1.894653e+04 | 17.650000 |
| 75% | 2006.000000 | 1.120026e+05 | 1.144758e+05 | 5.796000e+04 | 4858.000000 | 34.970000 | 66.770000 | 5.002308e+04 | 62.760000 |
| max | 2007.000000 | 3.644349e+06 | 3.477910e+06 | 2.061750e+06 | 164142.000000 | 7833.000000 | 265.140000 | 1.416160e+06 | 265.140000 |

**图 2.17：sales.csv 中数值列的描述**

你可以观察到公司赚取的平均收入约为 **$103,846**。**describe** 函数用于让我们对 DataFrame 中数据的范围有一个整体的了解。

12. 使用 **value_counts()** 函数分析数据中分类列的分布情况。这将揭示数据的分布情况。从 **Year** 列开始：

```
sales['Year'].value_counts()
```

这会给出以下输出：

```
2004    5451
2005    5451
2006    5451
2007    1470
Name: Year, dtype: int64
```

**图 2.18：Year 列的频率表**

从上面的结果中，你可以看到在 **2004**、**2005** 和 **2006** 年，你有大约 **5451** 条记录，而在 **2007** 年的记录数是 **1470**。

13. 在 **Product line** 列上使用相同的函数：

```
sales['Product line'].value_counts()
```

这会给出以下输出：

```
Camping Equipment        8562
Outdoor Protection      4410
Mountaineering Equipment 3087
Golf Equipment           1764
Name: Product line, dtype: int64
```

**图 2.19：Product line 列的频率表**

正如你在前面的输出中看到的，**Camping Equipment** 在数据集中拥有最多的观测值，其次是 **Outdoor Protection**。

14. 现在，检查 **Product type** 列：

```
sales['Product type'].value_counts()
```

这会给出以下输出：

```
Cooking Gear          5880
Climbing Accessories  3087
Sleeping Bags         2682
First Aid             2205
Insect Repellents     2205
Golf Accessories      1764
Name: Product type, dtype: int64
```

图 2.20：Product type 列的频率表

**Cooking gear** 紧随其后的是 **climbing accessories**，在数据集中拥有最多的观测值，这意味着这些产品类型在客户中相当受欢迎。

15. 现在，使用以下代码找出最受欢迎的订单方式：

```
sales['Order method type'].value_counts()
```

这会给出以下输出：

```
Mail            2547
Web             2547
Telephone       2547
Special         2547
Fax             2547
E-mail          2547
Sales visit     2541
Name: Order method type, dtype: int64
```

图 2.21：Order method type 列的频率表

几乎所有的订单方式在数据集中都得到了同等的体现，这意味着客户通过这些方式中的任何一种下单的概率是相等的。

16. 最后，检查**零售商国家**列及其各自的计数：

```python
sales['Retailer country'].value_counts()
```

你应该得到以下输出：

```
United Kingdom    865
United States     865
Switzerland       847
Netherlands       847
Japan             847
Singapore         847
China             847
France            847
Spain             847
Korea             847
Denmark           847
Austria           847
Sweden            847
Australia         847
Italy             847
Canada            847
Belgium           847
Germany           847
Finland           847
Brazil            847
Mexico            847
Name: Retailer country, dtype: int64
```

**图 2.22：产品线列的频率表**

上述结果表明，数据点在所有国家之间均匀分布，没有偏差。

17. 现在获取全国范围内的统计数据。按国家分组**收入**、**计划收入**、**产品成本**、**数量**和**毛利**等属性，并对其相应值求和。使用以下代码：

```python
sales.groupby('Retailer country')[['Revenue',
                                'Planned revenue',
                                'Product cost',
                                'Quantity',
                                'Gross profit']].sum()
```

你应该得到以下输出：

| 零售商国家 | 收入 | 计划收入 | 产品成本 | 数量 | 毛利 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 澳大利亚 | 1.526422e+07 | 1.552855e+07 | 8367046.10 | 649467.0 | 6384806.59 |
| 奥地利 | 1.631419e+07 | 1.663918e+07 | 8923176.61 | 719084.0 | 6871597.34 |
| 比利时 | 1.415299e+07 | 1.434713e+07 | 7695759.79 | 622150.0 | 5964513.37 |
| 巴西 | 1.686686e+07 | 1.718625e+07 | 9210809.34 | 744353.0 | 7092849.29 |
| 加拿大 | 3.918371e+07 | 3.975547e+07 | 21435997.54 | 1701123.0 | 16670505.63 |
| 中国 | 4.350234e+07 | 4.432347e+07 | 23925152.71 | 1935454.0 | 18003637.37 |
| 丹麦 | 8.455457e+06 | 8.657223e+06 | 4695594.80 | 368479.0 | 3496915.24 |
| 芬兰 | 2.714528e+07 | 2.768705e+07 | 14879340.33 | 1207265.0 | 11335187.27 |
| 法国 | 3.595367e+07 | 3.640336e+07 | 19646425.37 | 1620252.0 | 14968952.89 |
| 德国 | 3.509449e+07 | 3.565769e+07 | 19213400.37 | 1576459.0 | 14637047.69 |
| 意大利 | 2.601864e+07 | 2.649849e+07 | 14223866.13 | 1142868.0 | 10910074.30 |
| 日本 | 4.603330e+07 | 4.691096e+07 | 25256321.68 | 2047615.0 | 19208447.45 |
| 韩国 | 3.174933e+07 | 3.226426e+07 | 17388109.35 | 1432122.0 | 13189782.95 |
| 墨西哥 | 2.660842e+07 | 2.720830e+07 | 14559723.33 | 1173878.0 | 11175487.89 |
| 荷兰 | 2.506122e+07 | 2.554392e+07 | 13716572.61 | 1121981.0 | 10464386.40 |
| 新加坡 | 2.886032e+07 | 2.945750e+07 | 15901641.50 | 1270886.0 | 11959852.99 |
| 西班牙 | 2.367628e+07 | 2.415171e+07 | 12929558.31 | 1052358.0 | 9962395.94 |
| 瑞典 | 9.718640e+06 | 9.804136e+06 | 5258635.87 | 432962.0 | 4079646.04 |
| 瑞士 | 1.065317e+07 | 1.079256e+07 | 5785329.90 | 465683.0 | 4489793.93 |
| 英国 | 3.988824e+07 | 4.081019e+07 | 22100106.53 | 1656837.0 | 16542988.78 |
| 美国 | 1.075452e+08 | 1.104916e+08 | 59569196.14 | 4549587.0 | 44714622.05 |

**图 2.23：过去四年中每个国家的总收入、成本、销售数量和利润**

从上图可以推断，过去四年中丹麦的收入最低，而美国的收入最高。大多数国家的收入约为 20,000,000 美元，并且几乎达到了他们的收入目标。

18. 现在找出在销售下滑时，产品表现受负面影响最严重的国家。使用以下代码按**零售商国家**分组数据：

```python
sales.dropna().groupby('Retailer country')
[['Revenue',
 'Planned revenue',
 'Product cost',
 'Quantity',
 'Unit cost',
 'Unit price',
 'Gross profit',
 'Unit sale price']].min()
```

你应该得到以下输出：

| 零售商国家 | 收入 | 计划收入 | 产品成本 | 数量 | 单位成本 | 单位价格 | 毛利 | 单位售价 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 澳大利亚 | 0.0 | 294.00 | 120.78 | 49.0 | 0.85 | 3.66 | -558.00 | 0.000000 |
| 奥地利 | 0.0 | 0.00 | 33.60 | 5.0 | 0.85 | 3.66 | -360.00 | 0.000000 |
| 比利时 | 0.0 | 0.00 | 70.18 | 6.0 | 0.85 | 3.66 | -280.72 | 0.000000 |
| 巴西 | 966.0 | 966.00 | 455.63 | 138.0 | 0.85 | 3.66 | 510.37 | 3.192857 |
| 加拿大 | 198.0 | 198.00 | 93.39 | 33.0 | 0.85 | 3.66 | 53.40 | 2.875000 |
| 中国 | 0.0 | 618.00 | 291.49 | 103.0 | 0.85 | 3.66 | -840.00 | 0.000000 |
| 丹麦 | 0.0 | 738.00 | 312.96 | 40.0 | 0.85 | 3.66 | -2561.74 | 0.000000 |
| 芬兰 | 486.0 | 486.00 | 223.56 | 81.0 | 0.85 | 3.66 | 262.44 | 3.141429 |
| 法国 | 0.0 | 230.12 | 90.24 | 43.0 | 0.85 | 3.66 | -190.40 | 0.000000 |
| 德国 | 234.0 | 0.00 | 110.37 | 32.0 | 0.85 | 3.66 | -1119.04 | 0.000000 |
| 意大利 | 0.0 | 330.00 | 154.56 | 55.0 | 0.85 | 3.66 | -224.00 | 0.000000 |
| 日本 | 0.0 | 0.00 | 67.20 | 22.0 | 0.85 | 3.66 | -1225.18 | 0.000000 |
| 韩国 | 276.0 | 276.00 | 130.18 | 46.0 | 0.85 | 3.66 | -3831.84 | 3.137143 |
| 墨西哥 | 432.0 | 432.00 | 203.76 | 51.0 | 0.85 | 3.66 | -542.00 | 2.615000 |
| 荷兰 | 0.0 | 308.57 | 113.28 | 40.0 | 0.85 | 3.66 | -13365.60 | 0.000000 |
| 新加坡 | 576.0 | 576.00 | 271.68 | 32.0 | 0.85 | 3.66 | 1.28 | 3.142857 |
| 西班牙 | 348.0 | 348.00 | 160.08 | 40.0 | 0.85 | 3.66 | 103.68 | 2.200000 |
| 瑞典 | 0.0 | 0.00 | 67.76 | 23.0 | 0.85 | 3.66 | -1438.56 | 0.000000 |
| 瑞士 | 0.0 | 162.00 | 74.52 | 27.0 | 0.85 | 3.66 | -2790.00 | 0.000000 |
| 英国 | 0.0 | 264.00 | 124.52 | 44.0 | 0.85 | 3.66 | -4009.68 | 0.000000 |
| 美国 | 0.0 | 156.90 | 57.60 | 24.0 | 0.85 | 3.66 | -186.00 | 0.000000 |

**图 2.24：每个国家的最低价格、数量、成本价等**

由于毛利列中的大多数值为负数，可以推断几乎每种产品在目标市场都曾出现过亏损。巴西、西班牙、芬兰和加拿大是一些例外。

19. 类似地，为其他分类变量生成统计数据，例如**年份**、**产品线**、**产品类型**和**产品**。使用以下代码处理**年份**变量：

```python
sales.groupby('Year')[['Revenue',
    'Planned revenue',
    'Product cost',
    'Quantity',
    'Unit cost',
    'Unit price',
    'Gross profit',
    'Unit sale price']].sum()
```

这将给出以下输出：

| 年份 | 收入 | 计划收入 | 产品成本 | 数量 | 单位成本 | 单位价格 | 毛利 | 单位售价 |
|---|---|---|---|---|---|---|---|---|
| 2004 | 1.528977e+08 | 1.567331e+08 | 8.538058e+07 | 7318558.0 | 97750.174438 | 92781.46 | 62482134.57 | 84841.786496 |
| 2005 | 1.908502e+08 | 1.947044e+08 | 1.029861e+08 | 8453776.0 | 113381.098628 | 103147.42 | 81126260.32 | 93071.003707 |
| 2006 | 2.228721e+08 | 2.270020e+08 | 1.209524e+08 | 8786835.0 | 134772.241249 | 82126.84 | 95563977.64 | 76786.074337 |
| 2007 | 6.112591e+07 | 6.167953e+07 | 3.536268e+07 | 2931694.0 | 10041.912620 | 17549.95 | 22951118.87 | 16087.343791 |

**图 2.25：每年的总收入、成本、数量等**

从上图可以看出，收入、利润和数量在 **2007** 年有所下降。

20. 使用以下代码处理**产品线**变量：

```python
sales.groupby('Product line')[['Revenue',
    'Planned revenue',
    'Product cost',
    'Quantity',
    'Unit cost',
    'Unit price',
    'Gross profit',
    'Unit sale price']].sum()
```

你应该得到以下输出：

| 产品线 | 收入 | 计划收入 | 产品成本 | 数量 | 单位成本 | 单位价格 | 毛利 | 单位售价 |
|---|---|---|---|---|---|---|---|---|
| 露营装备 | 4.860065e+08 | 4.966410e+08 | 2.862390e+08 | 15200145.0 | 323199.354903 | 214876.61 | 1.825174e+08 | 195361.436414 |
| 高尔夫装备 | 4.205702e+07 | 4.235803e+07 | 1.525444e+07 | 2367637.0 | 14195.740000 | 39488.03 | 2.483757e+07 | 36115.529168 |
| 登山装备 | 5.254793e+07 | 5.293751e+07 | 2.522232e+07 | 3672582.0 | 11540.322032 | 24108.88 | 2.639106e+07 | 23103.209617 |
| 户外防护 | 4.713449e+07 | 4.818252e+07 | 1.796598e+07 | 6250499.0 | 7010.010000 | 17132.15 | 2.837751e+07 | 16206.033132 |

**图 2.26：每个产品部门产生的总收入、成本、数量等**

上图表明，**露营装备**的销售对公司总收入的贡献最高。

21. 现在，找出哪种订单方式贡献了最大收入：

```python
sales.groupby('Order method type')[['Revenue',
    'Planned revenue',
    'Product cost',
    'Quantity',
    'Gross profit']].sum()
```

你应该得到以下输出：

| 订单方式类型 | 收入 | 计划收入 | 产品成本 | 数量 | 毛利 |
|---|---|---|---|---|---|
| 电子邮件 | 3.238293e+07 | 3.301196e+07 | 1.768881e+07 | 1503654.0 | 1.352462e+07 |
| 传真 | 1.376507e+07 | 1.399805e+07 | 7.399451e+06 | 653190.0 | 5.993243e+06 |
| 邮件 | 9.749679e+06 | 9.942812e+06 | 5.211545e+06 | 483151.0 | 4.175907e+06 |
| 销售拜访 | 6.946909e+07 | 7.141927e+07 | 3.870416e+07 | 3084491.0 | 2.890578e+07 |
| 特殊 | 6.642340e+06 | 6.618693e+06 | 3.550795e+06 | 324760.0 | 2.824776e+06 |
| 电话 | 7.056328e+07 | 7.230265e+07 | 3.889483e+07 | 3200421.0 | 2.907046e+07 |
| 网络 | 4.251736e+08 | 4.328256e+08 | 2.332322e+08 | 18241196.0 | 1.776287e+08 |

**图 2.27：每种订购方式产生的平均收入、成本、数量等**

请注意，通过互联网产生的销售额最高（超过了所有其他来源的总和）。

既然你已经生成了洞察，现在是时候选择最有用的洞察，进行总结，并按如下方式呈现给业务部门：

| 指标 | 观察结果 |
| :--- | :--- |
| 收入贡献最大的产品 | 露营装备 |
| 销售额最高的订单方式 | 互联网 |
| 毛利润为正的市场 | 巴西、加拿大、芬兰、西班牙和新加坡 |
| 过去四年收入最低的国家 | 丹麦 |
| 过去四年收入最高的国家 | 美国 |

**图 2.28：生成的洞察总结**

在本练习中，你已成功探索了数据集中的属性。在下一节中，你将学习如何从准备好的数据中生成有针对性的洞察。

> **注意**
你将在接下来的部分继续使用 **sales.csv** 数据。建议你保持 Jupyter Notebook 打开，并在那里继续操作。

## 微调生成的洞察

既然你已经生成了一些洞察，重要的是要微调你的结果以满足业务需求。这可能涉及小的更改，如重命名列，或相对较大的更改，如将一组行转换为列。pandas 提供了丰富的工具来帮助你微调数据，以便从中提取对业务更易理解且更有价值的洞察。让我们在接下来的部分中研究其中的一些工具。

## 选择和重命名属性

有时，你可能会注意到数据集中某些属性存在差异。你可能希望隔离这些属性，以便更详细地检查它们。以下函数对于执行此类任务非常方便：

- **loc[label]**：此方法通过**标签**或布尔条件选择行和列。
- **loc[row_labels, cols]**：此方法选择存在于 **row_labels** 中的行及其在 **cols** 列中的值。
- **iloc[location]**：此方法通过整数位置选择行。它可以用于传递行索引列表、切片等。

在 **sales** DataFrame 中，你可以使用 loc 方法根据特定条件选择 **Revenue**、**Quantity** 和 **Gross Profit** 列的值：

```
sales.loc[sales['Retailer country']=='United States', \
        ['Revenue', 'Quantity', 'Gross profit']].head()
```

此代码仅在零售商国家为美国时，选择 **Revenue**、**Quantity** 和 **Gross profit** 列的值。前五行的输出应为：

| | Revenue | Quantity | Gross profit |
|---|---|---|---|
| **0** | 5819.70 | 619.0 | 4086.50 |
| **2** | 10904.28 | 1068.0 | 7913.88 |
| **4** | NaN | NaN | NaN |
| **63** | 159492.97 | 16137.0 | 114309.37 |
| **65** | 159040.72 | 15773.0 | 114876.32 |

**图 2.29：在 pandas 中子选择观测值和属性**

让我们也了解一下 **iloc**。即使你不会在分析中主要使用它，了解它的工作原理也是有益的。例如，在 **sales** DataFrame 中，你可以使用 **iloc** 方法选择前两行（0,1）和前三列（0,1,2），如下所示。

```
sales.iloc[[0,1], [0,1,2]]
```

这应该会给你以下输出：

| | Year | Product line | Product type |
|---|---|---|---|
| **0** | 2004 | Golf Equipment | Golf Accessories |
| **1** | 2004 | Golf Equipment | Golf Accessories |

**图 2.30：使用 iloc 子选择观测值**

有时，你可能会发现你感兴趣的属性可能没有有意义的名称，或者在某些情况下，它们可能被错误地命名。例如，Profit 可能被命名为 P&L，这使得解释更加困难。为了解决此类问题，你可以使用 pandas 中的 **rename** 函数来重命名列以及索引。

**rename** 函数接受一个字典作为输入，该字典包含当前列名作为键，以及所需的重命名属性名作为值。它还接受一个轴参数，该参数表示应重命名索引还是列。

该函数的语法如下。

```
df.rename({'old column name':'new column name'},axis=1)
```

前面的代码将把 **'old column name'** 更改为 **'new column name'**。这里，**axis=1** 用于跨列重命名。以下代码将 **Revenue** 列重命名为 **Earnings**：

```
sales=sales.rename({'Revenue':'Earnings'}, axis = 1)
sales.head()
```

由于我们使用了参数 **axis=1**，我们正在跨列重命名。生成的 DataFrame 现在将是：

| Year | Product line | Product type | Product | Order method type | Retailer country | Earnings | Planned revenue | Product cost | Quantity |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 2004 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United States | 5819.70 | 6586.16 | 1733.2 | 619.0 |
| 1 | 2004 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United Kingdom | NaN | NaN | NaN | NaN |
| 2 | 2005 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United States | 10904.28 | 11363.52 | 2990.4 | 1068.0 |

**图 2.31：在 sales 上使用 rename 函数后的输出**

> **注意**

前面的图像未显示输出的所有行。

从前面的输出中，你可以观察到 **Revenue** 列现在表示为 **Earnings**。在下一节中，我们将了解如何将数值转换为分类值，反之亦然。

到本章为止，我们一直在使用 **sales.csv** 数据集并从中提取洞察。现在，在接下来的部分和练习中，我们将在另一个数据集上工作（我们将在 *练习 2.03，使用 pandas 可视化数据* 中重新访问 **sales.csv**）。

在下一节中，我们将研究如何重塑数据及其实施。

## 重塑数据

有时，改变某些属性和观测值的排列方式可以帮助更好地理解数据，专注于相关部分，并提取更多信息。

让我们考虑 **CTA_comparison.csv** 中的数据。该数据集包含手机广告的各种变体的点击行动数据，以及相应的浏览量和销售额。**点击行动 (CTA)** 是一个营销术语，提示用户做出某种响应。

> **注意**

你可以在此处找到 **CTA_comparison.csv** 文件：
https://packt.link/RHxDI。

让我们将数据存储在名为 **cta** 的 DataFrame 中，如下所示：

```
cta = pd.read_csv('CTA_comparison.csv')
cta
```

> **注意**

请确保根据 CSV 文件在你系统上的位置更改路径（突出显示）。如果你从存储 CSV 文件的同一目录运行 Jupyter Notebook，你可以无需任何修改即可运行前面的代码。

你应该得到以下 DataFrame：

| time | CTA Variant | views | sales |
|---|---|---|---|
| 0 | 12:30:00 | A | 500 | 100 |
| 1 | 13:30:00 | B | 800 | 50 |
| 2 | 14:30:00 | C | 300 | 14 |
| 3 | 15:30:00 | A | 700 | 94 |
| 4 | 16:30:00 | C | 300 | 20 |
| 5 | 17:30:00 | B | 800 | 45 |
| 6 | 18:30:00 | B | 800 | 56 |

**图 2.32：CTA_comparison.csv 中数据的快照**

> **注意**

*图 2.32*、*图 2.33* 和 *图 2.34* 中的输出被截断了。
这些仅用于演示目的。

该 DataFrame 包含广告各种变体的 CTA 数据以及相应的时间戳。

但是，由于我们需要详细分析变体，**CTA Variant** 列应该是 DataFrame 的索引，而不是 **time**。为此，我们需要重塑 DataFrame，使 **CTA Variant** 成为索引。这可以使用 pandas 中的 **set_index** 函数完成。

你可以使用以下代码将 **cta** DataFrame 的索引设置为 **CTA Variant**：

```
cta.set_index('CTA Variant')
```

DataFrame 现在将显示如下：

| CTA Variant | time | views | sales |
| :--- | :--- | :--- | :--- |
| A | 12:30:00 | 500 | 100 |
| B | 13:30:00 | 800 | 50 |
| C | 14:30:00 | 300 | 14 |
| A | 15:30:00 | 700 | 94 |
| C | 16:30:00 | 300 | 20 |
| B | 17:30:00 | 800 | 45 |
| B | 18:30:00 | 800 | 56 |
| C | 19:30:00 | 250 | 18 |

**图 2.33：借助 set_index 更改索引**

你还可以通过创建多个索引来重塑数据。这可以通过将多个列传递给 **set_index** 函数来完成。例如，你可以将 **CTA Variant** 和 **views** 设置为 DataFrame 的索引，如下所示：

```
cta.set_index(['CTA Variant', 'views'])
```

DataFrame 现在将显示如下：

| CTA Variant | views | time | sales |
| :--- | :--- | :--- | :--- |
| A | 500 | 12:30:00 | 100 |
| B | 800 | 13:30:00 | 50 |
| C | 300 | 14:30:00 | 14 |
| A | 700 | 15:30:00 | 94 |
| C | 300 | 16:30:00 | 20 |
| B | 800 | 17:30:00 | 45 |
| B | 800 | 18:30:00 | 56 |
| C | 250 | 19:30:00 | 18 |

**图 2.34：通过 set_index 在 pandas 中实现层次化数据**

在上图中，你可以看到 **CTA Variant** 和 **views** 被设置为索引。通过向 **groupby** 函数传递多个列，也可以创建相同的层次结构：

```python
cta_views = cta.groupby(['CTA Variant', 'views']).count()
cta_views
```

这将产生以下输出：

| CTA Variant | views | | |
| :--- | :--- | :--- | :--- |
| A | 500 | 2 | 2 |
| | 700 | 1 | 1 |
| B | 800 | 3 | 3 |
| C | 250 | 1 | 1 |
| | 300 | 2 | 2 |

图 2.35：按多列分组以生成层次结构

使用此层次结构，你可以看到 **CTA Variant** **B** 且 **views** 为 **800** 的条目在数据中出现了三次。

有时，将索引从行切换到列，反之亦然，可以揭示数据中更深层次的见解。这种重塑转换在 pandas 中通过使用 **unstack** 和 **stack** 函数来实现：

- **unstack(level)**：此函数将具有指定名称或整数位置 level 的行索引移动到最内层的列索引。默认情况下，它移动最内层的行：

```python
h1 = cta_views.unstack(level = 'CTA Variant')
h1
```

这将产生以下输出：

| CTA Variant | A | B | C | A | B | C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **views** | | | | | | |
| 250 | NaN | NaN | 1.0 | NaN | NaN | 1.0 |
| 300 | NaN | NaN | 2.0 | NaN | NaN | 2.0 |
| 500 | 2.0 | NaN | NaN | 2.0 | NaN | NaN |
| 700 | 1.0 | NaN | NaN | 1.0 | NaN | NaN |
| 800 | NaN | 3.0 | NaN | NaN | 3.0 | NaN |

图 2.36：DataFrame unstack 示例

你可以看到行索引已更改为仅包含 **views**，而列索引则在现有的 **time** 和 **sales** 列之外，增加了 **CTA Variant** 属性作为索引。

- **stack(level)**：此函数将具有指定名称或整数位置 level 的列索引移动到最内层的行索引。默认情况下，它移动最内层的列：

```python
h1.stack(0)
```

这将产生以下输出：

| CTA Variant | A | B | C |
| :--- | :--- | :--- | :--- |
| **views** | | | |
| 250 | sales | NaN | NaN | 1.0 |
| | time | NaN | NaN | 1.0 |
| 300 | sales | NaN | NaN | 2.0 |
| | time | NaN | NaN | 2.0 |
| 500 | sales | 2.0 | NaN | NaN |
| | time | 2.0 | NaN | NaN |
| 700 | sales | 1.0 | NaN | NaN |
| | time | 1.0 | NaN | NaN |
| 800 | sales | NaN | 3.0 | NaN |
| | time | NaN | 3.0 | NaN |

图 2.37：DataFrame stack 示例

现在，stack 函数已将其他 **sales** 和 **time** 列的值移至行索引，而只有 **CTA Variant** 特征成为了列索引。
在下一个练习中，你将借助一个数据集来实现 stack 和 unstack 操作。

## 练习 2.02：计算网站广告的转化率

你是一个网站的所有者，该网站每次加载页面时会随机向用户展示广告 **A** 或 **B**。这些广告的表现记录在一个名为 **conversion_rates.csv** 的简单文件中。该文件包含两列：**converted** 和 **group**。如果广告成功让用户点击了它，**converted** 字段的值为 1，否则默认为 0；**group** 字段表示被点击的广告是 **A** 还是 **B**。

如你所见，当数据以这种格式存储时，比较这两个广告的表现并不容易。运用你目前学到的技能，将这些数据存储在一个数据框中，并修改它，以便在一个表格中显示以下信息：

1.  每组广告获得的浏览次数。
2.  每组广告的转化次数。
3.  每组的转化率。

> **注意**
> 你可以在此处找到 **conversion_rates.csv** 文件：
> https://packt.link/JyEic。

1.  打开一个新的 Jupyter Notebook 来实现此练习。将文件保存为 **Exercise2-02.ipynb**。使用 **import** 命令导入 **pandas** 库，如下所示：

```python
import pandas as pd
```

2.  创建一个新的 pandas DataFrame，命名为 **data**，并将 **conversion_rates.csv** 文件读入其中。通过使用 **head()** 命令检查 DataFrame 中的前几个值，以验证数据是否正确加载：

```python
data = pd.read_csv('conversion_rates.csv')
data.head()
```

> **注意**
> 请确保根据 CSV 文件在你系统上的位置更改路径（高亮显示的部分）。如果你从 CSV 文件所在的同一目录运行 Jupyter Notebook，则可以无需任何修改直接运行上述代码。

你应该得到以下输出：

| | converted | group |
|---|---|---|
| 0 | 0 | B |
| 1 | 0 | B |
| 2 | 0 | A |
| 3 | 0 | B |
| 4 | 0 | A |

图 2.38：conversion_rates.csv 的前几行

3.  按 **group** 列对数据进行分组，并计算转化次数。将结果存储在名为 **converted_df** 的 DataFrame 中：

```python
converted_df = data.groupby('group').sum()
converted_df
```

你将得到以下输出：

| | converted |
|---|---|
| group | |
| A | 90 |
| B | 21 |

图 2.39：转化次数统计

从上述输出中，你可以看到 **A** 组有 **90** 人完成了转化。这意味着广告 **A** 相比 **B** 相当成功。

4.  我们想找出有多少人浏览了广告。为此，使用 **groupby** 函数对数据进行分组，并使用 **count()** 函数计算每个广告被展示的次数。将结果存储在 DataFrame **viewed_df** 中。同时，确保将列名从 **converted** 更改为 **viewed**：

```python
viewed_df = data.groupby('group').count()\
                  .rename({'converted':'viewed'}, \
                           axis = 'columns')
viewed_df
```

你将得到以下输出：

| | viewed |
|---|---|
| group | |
| A | 1030 |
| B | 970 |

图 2.40：浏览次数统计

你可以看到大约有 **1030** 人浏览了广告 **A**，**970** 人浏览了广告 **B**。

5.  使用以下命令将 **converted_df** 和 **viewed_df** 数据集合并到一个新的 DataFrame **stats** 中：

```python
stats = converted_df.merge(viewed_df, on = 'group')
stats
```

这将产生以下输出：

| | converted | viewed |
|---|---|---|
| group | | |
| A | 90 | 1030 |
| B | 21 | 970 |

图 2.41：合并后的数据集

从上图中，你可以看到 **A** 组有 **1030** 人浏览了广告，其中 **90** 人完成了转化。

6.  创建一个名为 **conversion_ratio** 的新列，显示转化广告数与广告浏览次数的比率：

```python
stats['conversion_ratio'] = stats['converted']\
                                /stats['viewed']
stats
```

这将产生以下输出：

| | converted | viewed | conversion_ratio |
|---|---|---|---|
| **group** | | | |
| **A** | 90 | 1030 | 0.087379 |
| **B** | 21 | 970 | 0.021649 |

**图 2.42：向 stats 添加一列**

从上图中，你可以看到 **A** 组的转化率优于 **B** 组。

7.  创建一个 DataFrame **df**，其中 **A** 组的转化率可以通过 **df['A'] ['conversion_ratio']** 访问。为此操作使用 **stack** 函数：

```python
df = stats.stack()
df
```

这将产生以下输出：

```
group
A    converted          90.000000
     viewed          1030.000000
     conversion_ratio    0.087379
B    converted          21.000000
     viewed          970.000000
     conversion_ratio    0.021649
dtype: float64
```

**图 2.43：理解数据集的不同层级**

从上图中，你可以看到按组划分的详细信息，这更容易理解。

8.  使用以下代码检查 **A** 组的转化率：

```python
df['A']['conversion_ratio']
```

你应该得到一个值 **0.08738**。

9.  要将数据恢复到原始形式，我们可以使用 **unstack()** 函数两次，将 **stats** DataFrame 中的行与列互换：

```python
stats.unstack().unstack()
```

这将产生以下输出：

| group | A | B |
|---|---|---|
| **converted** | 90.000000 | 21.000000 |
| **viewed** | 1030.000000 | 970.000000 |
| **conversion_ratio** | 0.087379 | 0.021649 |

图 2.44：行与列互换

这正是我们练习目标所需的信息，以整洁的表格格式存储。现在很清楚，鉴于其更好的转化率，广告 **A** 的表现远优于广告 **B**。

在这个练习中，你已经将数据重塑为可读的格式。pandas 还提供了一种更简单的方法来重塑数据，使得在分析数据时进行比较变得非常容易。让我们在下一节中看看它。

## 数据透视表

数据透视表可用于汇总、排序或分组存储在表格中的数据。你已经见过 Excel 中数据透视表功能的一个例子；这个与之类似。使用数据透视表，你可以将行转换为列，将列转换为行。**pivot** 函数用于创建数据透视表。它创建一个新表，其行和列索引分别是相应参数的唯一值。

例如，考虑你在前面练习的*步骤2*中看到的**data** DataFrame：

| | converted | group |
|---|---|---|
| 0 | 0 | B |
| 1 | 0 | B |
| 2 | 0 | A |
| 3 | 0 | B |
| 4 | 0 | A |

图2.45：所考虑数据集的前几行

你可以使用**pivot**函数将列转换为行，如下所示：

```
data=data.pivot(columns = 'group', values='converted')
data.head()
```

这将产生以下输出：

| group | A | B |
|---|---|---|
| 0 | NaN | 0.0 |
| 1 | NaN | 0.0 |
| 2 | 0.0 | NaN |
| 3 | NaN | 0.0 |
| 4 | 0.0 | NaN |

图2.46：经过pivot命令处理后的数据

在上图中，请注意列和索引已经改变，但各个观测值本身没有变化。你可以看到，具有**0**或**1**值的数据保持不变，但未被考虑的组，其剩余值被填充为**NaN**。

还有一个名为**pivot_table**的函数，它使用**aggfunc**参数中指定的函数将字段聚合在一起，并相应地创建输出。它是**groupby**函数等聚合操作的替代方案。例如，如果我们对同一个DataFrame应用**pivot_table**函数来聚合数据：

```
data.pivot_table(index='group', columns='converted', aggfunc=len)
```

这将产生以下输出：

| converted | 0 | 1 |
| :--- | :--- | :--- |
| **group** | | |
| **A** | 940 | 90 |
| **B** | 949 | 21 |

图2.47：对数据应用pivot_table

请注意，使用**len**参数会生成列**0**和**1**，显示每个值在每个组中出现的次数。请记住，与pivot不同，在使用**pivot_table**函数时，必须传递**aggfunc**函数。

在下一节中，你将学习如何通过可视化表示来更好地理解你的数据。

## 数据可视化

以可视化方式呈现数据有很多好处。可视化的数据易于理解，并且可以帮助揭示数据中隐藏的趋势和模式，这些趋势和模式在数据以数字格式呈现时可能不那么明显。此外，解释视觉数据要快得多。这就是为什么你会注意到许多企业依赖于包含多个图表的仪表板。在本节中，你将学习通过生成引人入胜的图表来帮助你可视化数字数据的函数。pandas再次以其内置的**plot**函数拯救了我们。这个函数有一个名为**kind**的参数，让你可以在不同类型的图表之间进行选择。让我们看看一些你将能够创建的常见图表类型。

### 密度图：

密度图帮助我们找到变量的分布。在密度图中，峰值显示值集中的位置。

这是一个为**sales** DataFrame中的**Product cost**列绘制的样本密度图：

![](img/389bbabc92eedb1411d3fb01f85446d7_130_0.png)

图2.48：样本密度图

在此图中，**Product cost**的分布峰值非常接近0。在pandas中，你可以使用以下命令创建密度图：

```
python
df['Column'].plot(kind = 'kde', color='gray')
```

> **注意**
属性**color**的值**gray**用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图表。

### 条形图：

条形图用于分类变量以查找其分布。这是一个样本条形图：

![](img/389bbabc92eedb1411d3fb01f85446d7_131_0.png)

图2.49：样本条形图

在此图中，你可以看到产品通过不同订单方式的收入分布。在pandas中，你可以通过将**bar**作为值传递给**kind**参数来创建条形图。

```
python
df['Column'].plot(kind = 'bar', color='gray')
```

### 箱线图：

箱线图用于描述数值数据的分布，主要用于比较。这是一个样本箱线图：

![](img/389bbabc92eedb1411d3fb01f85446d7_132_0.png)

图2.50：样本箱线图

箱内的线代表每个数值变量的中位数。在pandas中，你可以通过将**box**作为值传递给**kind**参数来创建箱线图：

```
python
df['Column'].plot(kind = 'box', color='gray')
```

### 散点图：

散点图用于表示两个数值变量的值。散点图帮助你确定变量之间的关系。

这是一个样本散点图：

![](img/389bbabc92eedb1411d3fb01f85446d7_133_0.png)

图2.51：样本散点图

在此图中，你可以观察两个变量之间的关系。在pandas中，你可以通过将**scatter**作为值传递给**kind**参数来创建散点图。

```
python
df['Column'].plot(kind = 'scatter', color='gray')
```

让我们在接下来的练习中实现这些概念。

## 练习2.03：使用pandas可视化数据

在本练习中，你将重新审视在*练习2.01：探索销售数据中的属性*中处理过的**sales.csv**文件。这次，你需要可视化销售数据以回答以下两个问题：

- 1. 哪种订单模式产生的收入最多？
- 2. 以下参数在四年中如何变化：收入、计划收入和毛利润？

> **注意**
你可以在此处找到**sales.csv**文件：[https://packt.link/dhAbB](https://packt.link/dhAbB)。

你将使用条形图和箱线图来探索**Revenue**列的分布。

- 1. 打开一个新的Jupyter Notebook来实现此练习。将文件保存为**Exercise2-03.ipynb**。
- 2. 使用**import**命令导入**pandas**库，如下所示：
- 3. 创建一个新的pandas DataFrame，命名为**sales**，并将**sales.csv**文件加载到其中。通过使用**head()**命令检查DataFrame中的前几个值来检查数据是否正确加载：

```
import pandas as pd
```

```
sales = pd.read_csv("sales.csv")
sales.head()
```

> **注意**
请确保根据CSV文件在你系统上的位置更改路径（高亮显示）。如果你从CSV文件存储的同一目录运行Jupyter notebook，你可以无需任何修改即可运行前面的代码。

你将得到以下输出：

| Year | Product line | Product type | Product | Order method type | Retailer country | Revenue | Planned revenue | Product cost | Quantity | Unit cost | Unit price | Gross profit | Unit sale price |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2004 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United States | 5819.70 | 6586.16 | 1733.2 | 619.0 | 2.8 | 10.64 | 4086.50 | 5.105 |
| 1 | 2004 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United Kingdom | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2005 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United States | 10904.28 | 11363.52 | 2990.4 | 1068.0 | 2.8 | 10.64 | 7913.88 | 10.210 |
| 3 | 2005 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United Kingdom | 27987.84 | 28855.68 | 7593.6 | 2712.0 | 2.8 | 10.64 | 20394.24 | 10.320 |
| 4 | 2006 | Golf Equipment | Golf Accessories | Course Pro Golf and Tee Set | Sales visit | United States | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |

图2.52：sales.head()的输出

4. 按**Order method type**对**Revenue**进行分组，并创建条形图：

```
sales.groupby('Order method type').sum()\
    .plot(kind = 'bar', y = 'Revenue', color='gray')
```

这将产生以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_135_0.png)

**图2.53：sales.csv中每种订单方式产生的收入**

从上图中，你可以推断出网络订单产生的收入最多。

5. 现在按年份对列进行分组，并创建箱线图以获得相对规模的概念：

```
sales.groupby('Year')[['Revenue', 'Planned revenue', \
    'Gross profit']].plot(kind= 'box',\
    color='gray')
```

## 通过 Seaborn 进行可视化

尽管 pandas 为我们提供了分析所需的许多常见图表，但 Python 还有一个有用的可视化库，**seaborn**。它提供了一个高级 API，可以轻松生成高质量的图表，并提供大量自定义选项。

你可以通过 **seaborn** 的 **set** 函数，直接将环境从常规的 **pandas/Matplotlib** 切换到 **seaborn**。**Seaborn** 还支持 **displot** 函数，该函数可以绘制传入的 pandas 序列的实际分布。要通过 **seaborn** 生成直方图，你可以使用以下代码：

```
import seaborn as sns
sns.set()
sns.displot(sales['Gross profit'].dropna(), color='gray')
```

前面的代码绘制了 **Gross profit** 列值的直方图。我们设置了参数 **dropna()**，它告诉绘图函数忽略数据中存在的空值。**sns.set()** 函数将环境从常规的 **pandas/Matplotlib** 切换到 **seaborn**。

**color** 属性用于为图表提供颜色。在前面的代码中，使用了 **gray** 颜色来生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值，以获得彩色图表。

这将产生以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_139_0.png)

**图 2.58：通过 Seaborn 绘制的毛利润直方图**

从前面的图表中，你可以推断出大部分毛利润在 **$1,000** 左右。

### 配对图：

配对图是探索性数据分析中最有效的工具之一。它们可以被视为数据集中变量之间散点图的集合。通过配对图，可以轻松研究一个变量的分布及其与其他变量的关系。这些图表还揭示了可能需要进一步探索的趋势。

例如，如果你的数据集有四个变量，配对图将生成 16 个图表，显示所有变量组合之间的关系。

要通过 **seaborn** 生成配对图，你可以使用以下代码：

```
import seaborn as sns
sns.pairplot(dataframe, palette='gray')
```

**palette** 属性用于定义配对图的颜色。在前面的代码中，使用了 **gray** 颜色来生成灰度图。

使用 **seaborn** 生成的配对图示例如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_140_0.png)

从上面的图表中可以得出以下推断。

- 1. 收入和毛利润呈线性关系；即当收入增加时，毛利润也增加。
- 2. 数量和收入没有显示出趋势；即两者之间没有关系。

> **注意**
有关 **seaborn** 库的更多详细信息，请参考以下链接：[https://seaborn.pydata.org/tutorial.html](https://seaborn.pydata.org/tutorial.html)。

在下一节中，我们将了解如何使用 **matplotlib** 库可视化洞察。

## 使用 Matplotlib 进行可视化

Python 的默认可视化库是 **matplotlib**。matplotlib 最初开发是为了将 MATLAB 学术工具的可视化功能引入到开源编程语言 Python 中。matplotlib 提供了低级附加功能，可以添加到由任何其他可视化库（如 **pandas** 或 **seaborn**）制作的图表中。

要开始使用 **matplotlib**，你需要首先将 **matplotlib.pyplot** 对象导入为 **plt**。这个 **plt** 对象成为在 **matplotlib** 中生成图形的基础。

```
import matplotlib.pyplot as plt
```

然后我们可以在这个对象上运行任何函数，如下所示：

```
plt.<function name>
```

我们可以在这个 **plt** 对象上调用的一些函数如下：

| 函数 | 描述 |
| :--- | :--- |
| legend(*args, **kwargs) | 在坐标轴上放置图例 |
| grid([b, which, axis]) | 配置网格线 |
| axes([arg]) | 向当前图形添加一个坐标轴并使其成为当前坐标轴 |
| xlabel, ylabel | 设置 x 轴、y 轴的标签 |
| xticks, yticks | 获取或设置 x 轴、y 轴的当前刻度位置和标签 |
| tick-params | 更改刻度、刻度标签和网格线的外观 |
| title(label[, fontdict, loc, pad]) | 为坐标轴设置标题 |

**图 2.60：可在 plt 上使用的函数**

例如，对于 **sales** DataFrame，你可以使用以下代码绘制产品和收入之间的条形图。

```
# 导入 matplotlib 库
import matplotlib.pyplot as plt

# 将图表颜色声明为灰色
plt.bar(sales['Product line'], sales['Revenue'], color='gray')

# 为图表添加标题
plt.title("Products with their corresponding revenue")

# 命名 x 轴和 y 轴
plt.xlabel('Products')
plt.ylabel('Revenue')

# 将 X 轴标签旋转 45 度
plt.xticks(rotation = 45)

# 显示条形图
plt.show()
```

这将产生以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_143_0.png)

图 2.61：示例条形图

图表的颜色可以通过 **color** 参数更改。我们可以使用不同的颜色，如 **blue**、**black**、**red** 和 **cyan**。

> **注意**

请随时通过阅读官方文档 [https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html) 来探索你可以直接用 Matplotlib 做的一些事情。

有关数据可视化的一般完整课程，你可以参考 *Data Visualization Workshop*：[https://www.packtpub.com/product/the-data-visualization-workshop/9781800568846](https://www.packtpub.com/product/the-data-visualization-workshop/9781800568846)。

在我们进入活动之前，下表显示了一些关键图表及其用途：

| 图表类型 | 用途 |
|---|---|
| 条形图 | 显示分类变量的频率分布 |
| 直方图 | 显示数值变量的频率分布 |
| 饼图 | 显示一个组的构成。 |
| 散点图 | 显示两个连续变量之间的关系。可用于理解数据的分布 |
| 配对图 | 用于理解数据集中所有可能的数值变量组合之间的关系 |
| 密度图 | 用于可视化连续变量的分布 |

图 2.62：关键图表及其用途

至此，是时候在接下来的活动中测试你到目前为止所学到的一切了。

#### 活动 2.01：分析广告

你的公司整理了一份名为 **Advertising.csv** 的文件，其中包含通过各种媒介的广告浏览数据。广告活动通过广播、电视、网络和报纸进行，你需要挖掘数据以回答以下问题：

- 1. **Products** 列中存在哪些唯一值？
- 2. **Products** 列中每个类别有多少个数据点？
- 3. **Products** 列中每个类别的总浏览量是多少？
- 4. 哪个产品在电视上的收视率最高？
- 5. 哪个产品在网络上的收视率最低？

为此，你需要借助已学的函数来检查数据集，并在需要时使用图表。

> **注意**
> 你可以在此处找到 **Advertising.csv** 文件：[https://packt.link/q1c34](https://packt.link/q1c34)。

请按照以下步骤完成本活动的目标：

1.  打开一个新的 Jupyter Notebook，并加载所需的 **pandas** 和可视化库。
2.  将数据加载到名为 **ads** 的 pandas DataFrame 中，并查看前几行。你的 DataFrame 应如下所示：

| | Products | Web | Newspaper | Radio | TV |
|---|---|---|---|---|---|
| **Date** | | | | | |
| **01/01/2018** | Mobile | 230100 | 69200 | 37800 | 22100 |
| **01/02/2018** | Mobile | 44500 | 45100 | 39300 | 10400 |
| **01/03/2018** | Mobile | 17200 | 69300 | 45900 | 9300 |
| **01/04/2018** | Mobile | 151500 | 58500 | 41300 | 18500 |
| **01/05/2018** | Mobile | 180800 | 58400 | 10800 | 12900 |

图 2.63：Advertising.csv 的前几行

3.  使用 **describe** 函数理解数据集中数值变量的分布。
4.  借助配对图绘制数据集中变量之间的关系。你可以将 **hue** 参数设置为 **Products**。**hue** 参数决定了可用于颜色编码的列。使用 **Products** 作为 **hue** 参数将以不同的灰度显示不同的产品。

你应该得到如下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_146_0.png)

图 2.64：活动 2.01 的预期输出

> **注意**
> 本活动的解答可通过[此链接](this link)找到。

## 总结

在本章中，你学习了探索性数据分析。你了解了如何利用 pandas 帮助你专注于对业务目标至关重要的属性。随后，你学习了如何使用工具来优化这些洞察，使其更容易被利益相关者理解。在本章末尾，你使用了 seaborn 和 matplotlib 等可视化库来直观地展示你的洞察。有效的数据可视化也有助于揭示数据中隐藏的洞察。你目前掌握的技能应能为你精通营销分析的旅程奠定坚实的基础。

在下一章中，你将在此基础上，通过学习一些在实践中可能遇到的营销分析师案例，来掌握探索性数据分析的实际应用。

# 3 无监督学习与客户细分

**概述**

在本章中，你将实施营销中最强大的技术之一——**客户细分**。你将首先理解客户细分的必要性，然后研究并实施基于机器学习的细分方法。你将使用 **k-means** 聚类算法对客户进行细分，然后分析获得的细分结果，以便企业能够据此采取行动。

学完本章后，你将能够使用相关工具和技术进行细分，并分析细分数据的结果。你还将熟练使用 **k-means** 算法，这是一种基于机器学习的细分方法。

## 引言

假设你是一家拥有 100 万交易客户的电子商务公司的营销主管。你希望提高营销活动的效率，将正确的信息传递给正确的客户。你明白，通过更好地了解客户及其需求，营销活动可以为业务带来显著的提升。当你开始解决这个问题时，你会考虑客户体验。一个普通客户会从你的平台收到多条关于最新优惠和活动的信息。这些信息通过电子邮件、推送通知和社交媒体活动发送。这对他们来说可能不是很好的体验，尤其是如果这些信息是通用的/群发的活动。如果公司能更好地了解客户的需求，并向他们发送相关的内容，他们购物的频率会高得多。

许多这样的例子表明，深入了解客户及其需求不仅对公司有益，对客户也有益。如果你经营的是一家小公司，了解所有客户的需求就像进行一次快速调查一样简单。然而，对于一个拥有数百万客户庞大用户群的公司来说，考虑到每个客户都有自己不同的品味和需求，了解他们的需求将极其困难。此外，由于客户来自不同的背景、文化和年龄群体，这个问题变得更加难以解决。

如果我们能简化这项任务，将客户浓缩成几个群体，事情肯定会变得容易得多。与其处理一百万客户，处理，比如说，五种类型的客户不是更容易吗？客户细分正是让你这样做——将可能数百万的客户抽象为几个细分群体，并了解他们的特征和需求。有了这样的理解，你能实现的影响是巨大的。你可以通过营销活动发送更具针对性和定向性的信息，提供差异化服务，做出更好的产品推荐等等，从而改善整体客户体验；所有这些都会带来显著的业务影响——不仅是通过更高效的营销活动带来的即时收入影响，还有对客户为平台带来的长期价值的显著积极影响。

在前面的章节中，你已经熟悉了处理数据和进行详细分析。在本章中，你将了解什么是客户细分，它是如何使用的，以及如何使用机器学习在 Python 中构建自己的客户细分模型。

## 细分

简而言之，细分就是将相似的实体分组在一起。每个组内的实体彼此相似，即“组是同质的”，意味着实体具有相似的属性。在进一步讨论之前，我们需要理解这里的两个关键方面——**实体**和**属性**。

哪些实体可以细分？你可以细分客户、产品、优惠、车辆、水果、动物、国家，甚至恒星。如果你能通过数据表达实体的属性，你就可以将该实体与其他实体进行比较并进行细分。在本章中，我们将重点讨论客户细分——即对现有/潜在客户进行分组和细分，这在营销中具有巨大的实用价值。

谈到第二个关键方面，我们谈论的是哪些属性？我们谈论的是与分组练习相关的属性。假设你正试图根据客户购买某种产品的频率来对他们进行分组。在这种情况下，诸如客户性别之类的数据，即使你可能很容易获得，也可能与你的分析无关。这就是为什么选择相关属性至关重要。我们将在本章后面的*选择相关属性（细分标准）*部分更详细地讨论这个方面。

一般的客户细分练习涉及以下关键步骤：

1.  为实体选择相关属性
2.  聚类/分组实体
3.  理解和描述细分结果

虽然*步骤 1* 和 *步骤 2* 通常会被讨论并受到相当多的关注，但*步骤 3* 往往被忽视。由此活动确定的细分结果应该对业务有意义且可操作。作为“人在回路”中关键角色的业务利益相关者必须能够清楚地理解这些细分。然后，根据他们的反馈，可以进一步优化这些细分，使其更具可操作性和业务导向性。营销团队随后可以轻松理解并利用它们来创建成功的营销活动。因此，以业务能够理解的方式描述获得的细分结果是一个必要的步骤。

我们将在本章中详细探讨所有这些步骤。首先，让我们动手实践，加载一些数据并开始整个过程，其结果将是您自己的细分模型。你将帮助一家商场更好地了解其客户，以实现更好的定向营销并提升销售。

在接下来的练习中，你将加载数据，执行一些清理操作，并建立对后续客户细分至关重要的理解。

## 练习 3.01：商场客户细分——理解数据

你是一家领先咨询公司的数据科学家，他们最新的客户之一是一家遍布多国的知名连锁商场。该商场希望更好地了解其客户，以重新设计现有产品和营销传播，从而提升某一地理区域的销售额。客户数据存储在 `Mall_Customers.csv` 文件中。

> **注意**
> `Mall_Customers.csv` 可在此处找到：[https://packt.link/Dgl1z](https://packt.link/Dgl1z)。

为此练习创建一个新的 Jupyter notebook。除非另有说明，后续练习我们将继续使用同一个 Jupyter notebook。本练习的目标是对数据集中的字段进行基本分析，并执行基本的数据清理。这些理解和清理工作对于帮助我们进行客户细分至关重要：

> **注意**
> 本章所有练习需在同一个 Jupyter Notebook 中完成。同样，所有活动也是相互关联的，因此需要在一个单独的、统一的 Jupyter Notebook 中完成。你可以从这里下载本章的练习和活动 Notebook：
> [https://packt.link/89fGH](https://packt.link/89fGH)。

这些活动和练习使用的数据集可在此处找到：
[https://packt.link/gjMjf](https://packt.link/gjMjf)。

1.  使用以下代码导入 **numpy**、**pandas**，以及从 **matplotlib** 和 **seaborn** 中导入 **pyplot**：

    ```
    import numpy as np, pandas as pd
    import matplotlib.pyplot as plt, seaborn as sns
    %matplotlib inline
    ```

2.  使用 **pandas** 的 **read_csv** 方法，将 **Mall_Customers.csv** 文件导入到一个名为 **data0** 的 **pandas** DataFrame 中，并打印前五行：

    ```
    data0 = pd.read_csv("Mall_Customers.csv")
    data0.head()
    ```

    > **注意**
    > 请确保根据 CSV 文件在你系统上的位置更改路径（高亮部分）。如果你在存储 CSV 文件的同一目录下运行 Jupyter notebook，可以直接运行上述代码而无需修改。

    你应该看到以下输出：

    | | CustomerID | Gender | Age | Annual Income (k$) | Spending Score (1-100) |
    |---|---|---|---|---|---|
    | **0** | 1 | Male | 19 | 15 | 39 |
    | **1** | 2 | Male | 21 | 15 | 81 |
    | **2** | 3 | Female | 20 | 16 | 6 |
    | **3** | 4 | Female | 23 | 16 | 77 |
    | **4** | 5 | Female | 31 | 17 | 40 |

    图 3.1：数据集的前五行

    我们看到，数据包含客户的性别和年龄信息，以及他们的估计年收入（**Annual Income (k$)**）。我们还有一个由商场计算的消费分数（**Spending Score (1-100)**），它表示客户在商场的消费金额——分数越高，消费越多。

3.  使用 DataFrame 的 **info** 方法打印其信息：

    ```
    data0.info()
    ```

    你应该得到以下输出：

    ```
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 200 entries, 0 to 199
    Data columns (total 5 columns):
     #   Column                    Non-Null Count  Dtype 
    ---  ------                    --------------  ----- 
     0   CustomerID                200 non-null    int64 
     1   Gender                    200 non-null    object
     2   Age                       200 non-null    int64 
     3   Annual Income (k$)        200 non-null    int64 
     4   Spending Score (1-100)    200 non-null    int64 
    dtypes: int64(4), object(1)
    memory usage: 7.9+ KB
    ```

    图 3.2：DataFrame 的信息

    你可以观察到，数据集包含 **200** 位客户的数据。你还可以看到数据集中没有需要处理的缺失值。

4.  为方便起见，将 **Annual Income (k$)** 和 **Spending Score (1-100)** 列分别重命名为 **Income** 和 **Spend_score**，并使用以下代码打印前五条记录：

    ```
    data0.rename({'Annual Income (k$)':'Income', \
                  'Spending Score (1-100)':'Spend_score'}, axis=1, \
                 inplace=True)
    data0.head()
    ```

    表格应如下图所示，列名更短，便于处理：

    | | CustomerID | Gender | Age | Income | Spend_score |
    |---|---|---|---|---|---|
    | 0 | 1 | Male | 19 | 15 | 39 |
    | 1 | 2 | Male | 21 | 15 | 81 |
    | 2 | 3 | Female | 20 | 16 | 6 |
    | 3 | 4 | Female | 23 | 16 | 77 |
    | 4 | 5 | Female | 31 | 17 | 40 |

    图 3.3：重命名列后数据集的前五行

5.  为了对客户数据有一个高层次的理解，使用 DataFrame 的 **describe** 方法打印数据中数值字段的描述性摘要：

    ```
    data0.describe()
    ```

    描述性摘要应如下所示：

    | | CustomerID | Age | Income | Spend_score |
    |---|---|---|---|---|
    | count | 200.000000 | 200.000000 | 200.000000 | 200.000000 |
    | mean | 100.500000 | 38.850000 | 60.560000 | 50.200000 |
    | std | 57.879185 | 13.969007 | 26.264721 | 25.823522 |
    | min | 1.000000 | 18.000000 | 15.000000 | 1.000000 |
    | 25% | 50.750000 | 28.750000 | 41.500000 | 34.750000 |
    | 50% | 100.500000 | 36.000000 | 61.500000 | 50.000000 |
    | 75% | 150.250000 | 49.000000 | 78.000000 | 73.000000 |
    | max | 200.000000 | 70.000000 | 137.000000 | 99.000000 |

    图 3.4：数据集的描述性摘要

总体平均值显示，客户的平均年龄约为 **39** 岁，平均收入约为 **61,000 美元**。消费分数似乎是基于百分位数计算的——最小值为 **1**，最大值为 **99**，这在百分位数中很常见（分数从 **0** 到 **1** 也常见于百分位数）。最高收入约为 **137,000 美元**。观察这些数值，我们不怀疑数据中存在异常值。至此，我们完成了对数据非常高层次的理解。

接下来，我们将开始了解如何利用此类数据进行客户细分的方法。

## 细分方法

实际上，每个营销团队都会进行一定程度的客户细分。然而，他们使用的方法可能并不总是清晰的。这些方法可能基于对某些人口统计群体的直觉和猜测，也可能是某些营销软件的输出，而所使用的方法则晦涩难懂。每种可能的方法都有其优缺点，理解它们可以让你为工作选择合适的工具。在接下来的章节中，我们将讨论一些最常用的客户细分方法，以及使用这些方法时的注意事项。

## 传统细分方法

营销分析师偏爱的一种方法是基于直觉和任意阈值提出粗略的分组。为此，他们利用手头拥有的任何客户数据——通常是人口统计或行为数据。一个例子是决定根据每 10,000 美元的增量将客户划分为不同的收入层级。另一种方法是观察属性值的分布情况，并从数据中寻找自然阈值。

为了更好地理解这个概念，让我们使用客户的收入数据，对商场客户数据应用一个简单的细分方法。

## 练习 3.02：商场客户的传统细分

商场希望对其客户进行细分，并计划使用得出的细分结果来改进其营销活动。业务团队认为，基于收入水平进行细分与其产品相关。你被要求使用传统的、基于规则的方法来定义客户细分。

> **注意**
> 请继续使用上一个练习中的 Jupyter notebook。在开始当前练习之前，你需要完成上一个练习。

在本练习中，你将使用客户的收入进行第一次客户细分，采用传统的基于规则的方法来定义客户细分。你将绘制 **Income** 变量的分布图，并根据你看到的数值分布情况为客户分配组别：

1.  使用 DataFrame 的 **plot** 方法，使用以下代码绘制 **Income** 列的直方图：

    ```
    data0.Income.plot.hist(color='gray')
    plt.xlabel('Income')
    plt.show()
    ```

    > **注意**
    > **color** 属性的 **gray** 值用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图的代码和彩色输出：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你应该会看到如下直方图：

![](img/389bbabc92eedb1411d3fb01f85446d7_159_0.png)

超过90k后，各分箱的频率急剧下降，这些客户似乎可以自然地被视为一个代表高收入客户的独立群体。相当一部分客户似乎集中在50k-90k的范围内，这些可以被视为中等收入客户。收入低于40k的客户则属于低收入客户。我们可以使用这些分界点将客户分为三组，如下图所示。虚线段表示分界点/阈值。

这些组可以命名为**低收入**、**中等收入**和**高收入者**：

![](img/389bbabc92eedb1411d3fb01f85446d7_160_0.png)

2. 创建一个新列 **Cluster**，使用以下代码，为收入分别在 < 50、50–90 和 >= 90 范围内的客户赋予 **低收入**、**中等收入** 和 **高收入者** 的值：

```
data0['Cluster'] = np.where(data0.Income >= 90, 'High earners', \n                            np.where(data0.Income < 50, \n                            'Low Income', 'Moderate Income'))
```

3. 要检查每个聚类中的客户数量，并确认聚类中 **Income** 列的值是否在正确的范围内，请使用以下命令获取这些组的 **Income** 描述性摘要：

```
data0.groupby('Cluster')['Income'].describe()
```

摘要应如下所示：

| | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| **Cluster** | | | | | | | | |
| **High earners** | 22.0 | 108.181818 | 13.661334 | 93.0 | 98.25 | 103.0 | 118.25 | 137.0 |
| **Low Income** | 72.0 | 33.027778 | 11.091136 | 15.0 | 22.50 | 33.5 | 43.00 | 49.0 |
| **Moderate Income** | 106.0 | 69.377358 | 10.651584 | 50.0 | 61.00 | 70.0 | 78.00 | 88.0 |

**图 3.7：Income 列的描述性摘要**

每个聚类的最大值和最小值证实了聚类是按照我们的意图定义的。大多数客户位于 **中等收入** 聚类中。你还可以看到，只有22名客户被标记为高收入者。

至此，你的第一次客户细分练习就完成了。你成功创建了一个简单但极其有用的解决方案，营销团队可以利用它来产生商业影响。

这类方法的优点在于简单易懂。然而，当你添加更多变量（如年龄、性别、其他相关人口统计信息或业务确定的其他相关属性）时，使用传统方法进行细分就会变得复杂得多。重要的是，随着变量数量的增加，很难选择阈值，以至于最终不会得到客户数量非常少的组。例如，*18至25岁、收入超过10万美元* 的群体中会有多少人？

在查看客户的**行为数据**时，这一点变得更加重要。基于直觉创建组可能会忽略数据中的潜在模式。例如，可能存在对特定类型的营销优惠反应良好的细分人群。如果进行细分的分析师恰好不了解这个特定群体以及该群体客户对哪些类型的广告有反应，分析师可能会错过将其作为一个独特群体捕捉的机会。例如，一个将客户分为对昂贵产品优惠有反应和对廉价产品优惠有反应的营销分析师，可能会错过一群只对电子产品感兴趣的客户，无论这些产品是昂贵还是廉价。

另一个重要的考虑因素是，即使是最谨慎的人也可能从他们的直觉或经验中带来无意识的偏见。这些考虑因素使得基于机器学习的细分方法成为必要，我们接下来将讨论这一点。

## 用于客户细分的无监督学习（聚类）

执行客户细分的另一种方法是使用无监督机器学习。它通常是一种非常强大的技术，因为它倾向于捕捉数据中可能被忽略的模式。它非常适合客户细分，因为它能找到彼此最相似的数据点并将它们分组，这正是优秀的客户细分技术应该做的。

> **注意**

无监督学习是机器学习的一个分支，我们没有一些“基本事实”来验证我们的解决方案。在聚类中，我们没有客户所属的真实聚类的概念，无法据此验证我们获得的聚类。

相比之下，监督学习是机器学习的一个分支，我们有一些带标签/标记的数据，也就是说，对于每个样本/记录，我们事先知道输出应该是什么。我们将在*第5章，使用线性回归预测客户收入*中更详细地讨论这种区别。

**聚类**是一种无监督机器学习技术，它在事先不知道数据中存在哪些组或**聚类**的情况下寻找它们。以下是使用聚类进行客户细分的一些优点和缺点。

聚类的优点如下：

- 可以发现分析师意想不到或未知的客户群体
- 灵活，可用于广泛的数据类型
- 减少了对客户人口统计特征与行为之间联系的深度专业知识的需求
- 执行快速；可扩展到非常大的数据集

聚类的缺点如下：

- 创建的客户群体可能不容易解释。
- 如果数据不是基于消费者行为（如购买的产品或服务），则可能不清楚如何使用发现的聚类。

正如你可能预料到的，聚类的一个缺点是它可能发现表面上看起来不太合理的群体。通常，这可以通过使用更合适的聚类算法来解决。如何评估和微调聚类算法将在下一章中介绍。

无论你选择哪种聚类方法，识别正确的属性纳入细分都是一个极其重要的步骤。如果输入数据不相关，此练习的输出价值将非常小。让我们在下一节中讨论这个关键步骤。

## 选择相关属性（细分标准）

要使用聚类进行客户细分（将客户与其他具有相似特征的客户分组），你首先必须决定**相似**意味着什么，或者换句话说，你需要精确定义什么样的客户是相似的。选择纳入细分过程的属性是一个极其重要的决定，因为它定义了实体的表示方式，并指导了所形成组的性质。

假设我们希望仅根据客户的购买频率和交易价值进行细分。在这种情况下，年龄、性别或其他人口统计数据等属性将不相关。另一方面，如果意图纯粹基于人口统计特征对客户进行细分，那么他们的购买频率和交易价值将是与我们无关的属性。

一个好的细分标准可以是客户参与度，涉及诸如在网站上花费的时间、在定义时间段内访问平台的次数、在网站上查看的页面数、自上次登录以来的天数等特征。当处理涉及此类数据的数据集时，我们需要将每个实体（例如客户）的数据存储在一行中。数据中每一行的值将代表一个客户，更一般地说，代表数据集中每个感兴趣的实体（例如，在网站上花费的时间）。这种表示方式有助于将一个实体与数据集中的其他实体进行比较。

对于我们的案例研究，让我们确定细分的标准。不考虑年龄，假设我们希望根据客户的收入水平和消费评分来对他们进行分类。利用这些，我们可以为那些高收入但低消费评分的客户，与那些低收入但高消费评分的客户，制定差异化的营销策略。细分标准确定后，即选择了相关属性，让我们理解一些使聚类过程得以进行的关键概念。

## 数据标准化

为了能够基于连续变量对客户进行分组，我们首先需要重新缩放这些参数，使数据处于相似的尺度上。为什么？以年龄和收入为例。它们的尺度差异很大。两个人的年收入相差10,000美元是很常见的，但他们的年龄相差10,000岁就非常奇怪了。因此，我们需要更好地控制一个变量的变化如何影响客户之间的整体相似性。例如，我们可能希望两个客户之间10岁的年龄差异，等同于10,000美元的收入差异。然而，手动为每个变量做出这类判断是困难的。这就是为什么我们通常要对数据进行标准化，将它们都置于一个标准尺度上。

尺度对实体间感知的相似性有显著影响。为了以简单、直观的方式理解尺度和计量单位的影响，请看*图3.9*中的三个图表。这些图表代表了四位客户（**C1, C2, C3, C4**）的数据。原始数据在下表中，其中包含客户的年龄（岁）和年收入（单位：千**印度卢比（INR）**）：

| 客户 | 年龄 | 收入（千INR） |
| :--- | :--- | :--- |
| C1 | 35 | 3500 |
| C2 | 40 | 3500 |
| C3 | 35 | 3250 |
| C4 | 40 | 3250 |

**图3.8：四位客户的数据**

如果我们将客户作为点绘制在散点图上，**年龄**在x轴，**收入**在y轴，我们会看到客户**C3**和**C4**的收入非常接近，而客户**C1**和**C2**的收入形成一对。但是，如果我们把年收入转换成美元（为简单起见，除以70）会怎样？让我们看看*图3.9*中的中间图表。令人惊讶的是，现在**C1**和**C3**形成一对，而**C2**和**C4**形成另一对。这显然是有问题的。通过改变计量单位（从INR到USD），我们的聚类发生了巨大变化：

![](img/389bbabc92eedb1411d3fb01f85446d7_165_0.png)

处理这个问题的一个自然策略是“标准化”数据，即将数值转换到相似的、可比较的尺度上。一种这样的策略被应用于前面四位客户的数据，得到了*图3.9*中最右边的图。确实，有趣的是，在标准化之后，似乎没有任何一个点与另一个点形成任何自然的聚类。这个例子说明了标准化的重要性，以及我们如何可能被误导，相信存在实际上并不存在的自然聚类。

虽然有多种方法可以标准化或重新缩放特征，但聚类中常用的一种方法是**标准缩放**，即计算它们的**z分数**。这分两步完成，对每一列：

1.  首先，从每个数据点中减去数据的均值。这使数据围绕**0**居中，使数据更易于查看和解释，尽管这对于聚类并非严格必需。
2.  第二步是将参数除以其**标准差**。

标准差是衡量数据点分散程度的指标。它通过将数据的平均值与每个数据点进行比较来计算。像收入这样的数据，其点可能分散数千，其标准差会比年龄这样的数据大得多，因为年龄数据点之间的差异往往小得多。以下公式用于计算数据点的标准化值：

![](img/389bbabc92eedb1411d3fb01f85446d7_166_0.png)

**图3.10：标准化方程**

这里，**Z**<sub>i</sub> 对应于第 *i* 个标准化值，**x** 代表所有值，**mean (x)** 是所有 **x** 值的平均值，**std (x)** 是 **x** 值的标准差。

在这个例子中，通过将所有**年龄**值除以年龄的标准差，我们转换数据，使得标准差等于**1**。当我们对收入做同样的事情时，收入的标准差也将等于**1**。因此，两个客户在任一指标上相差**1**，将表明他们之间存在相似程度的差异。这确保了所有特征对聚类的形成具有相似的影响。

这种方法有缺点吗？想想这些值的可解释性。我们都有一个直观的概念，知道10,000美元或10年意味着什么，但要理解一个标准差的收入意味着什么就更难了。然而，这对机器学习算法来说并不重要，因为它没有我们对数据的那种直观理解。

关于数据标准化的Python实现，我们将使用scikit-learn中的**StandardScaler**工具。可以使用以下代码导入并实例化该工具：

```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
```

**scaler**对象有方法可以拟合给定的数据集。这里的拟合意味着计算每一列的均值和标准差。要应用转换，你只需使用**scaler**对象的**transform**方法。要一步完成这两个操作，即计算均值和标准差（即**拟合**），然后应用转换（即**转换**），或者你可以简单地使用**fit_transform**方法，如下所示：

```
scaler.fit_transform(data_orig[cols])
```

前面的命令将拟合、转换并返回缩放后的数据。**cols**变量可以是**data_orig**数据集中要缩放的列的列表。

现在，让我们在下一个练习中将标准化应用于商场客户数据。

> **注意**

标准化确保所有变量对聚类形成具有相似的影响。虽然这是标准做法，但在商业情况下，你应该评估所有变量具有相似影响是否符合业务要求。根据业务领域和手头的任务，你有时可能希望某些变量比其他变量更能指导和影响聚类。实现这一点可以通过让这些变量保持与其他变量不同的尺度来完成。

## 练习3.03：标准化客户数据

在这个练习中，你将通过执行一个重要的步骤来进一步我们的细分练习，即确保所有变量在练习中获得相似的重要性，正如业务所要求的那样。你将使用z分数对商场客户数据进行标准化，采用scikit-learn中的**StandardScaler**。请在迄今为止用于练习的同一个笔记本中继续。请注意，此练习基于*练习3.02，商场客户的传统细分*中修改后的数据。在开始此练习之前，请确保你已完成所有先前的练习：

1.  从**sklearn**导入**StandardScaler**方法，并使用以下代码创建**StandardScaler**的实例：

```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
```

2.  创建一个名为**cols_to_scale**的列表，用于保存你希望缩放的列名，即**Age**、**Income**和**Spend_score**。同时，复制DataFrame（以保留原始值）并将其命名为**data_scaled**。你将在复制的数据集上缩放列：

```
cols_to_scale = ['Age', 'Income', 'Spend_score']
data_scaled = data0.copy()
```

3.  使用scaler的**fit_transform**方法，对选定的列应用转换：

```
data_scaled[cols_to_scale] = scaler.fit_transform(data0[cols_to_scale])
```

4.  为了验证这是否有效，打印这些修改后列的描述性摘要：

```
data_scaled[cols_to_scale].describe()
```

输出应如下所示：

| | Age | Income | Spend_score |
|---|---|---|---|
| **count** | 2.000000e+02 | 2.000000e+02 | 2.000000e+02 |
| **mean** | -9.603429e-17 | -6.128431e-16 | -1.121325e-16 |
| **std** | 1.002509e+00 | 1.002509e+00 | 1.002509e+00 |
| **min** | -1.496335e+00 | -1.738999e+00 | -1.910021e+00 |
| **25%** | -7.248436e-01 | -7.275093e-01 | -5.997931e-01 |
| **50%** | -2.045351e-01 | 3.587926e-02 | -7.764312e-03 |
| **75%** | 7.284319e-01 | 6.656748e-01 | 8.851316e-01 |
| **max** | 2.235532e+00 | 2.917671e+00 | 1.894492e+00 |

**图3.11：** 修改后列的描述性摘要

所有列的平均值实际上为**0**，所有列的标准差为**1**。这证实了标准化已经生效。将其与*图3.4*中的表格进行比较，可以看到每列的平均值和标准差都已标准化。这确保了在计算客户之间的相似性或距离时，所有列都获得相等的权重。

## 计算距离

你可能已经明白，计算实体之间的相似度是聚类的关键步骤。它帮助我们量化两个实体有多相似，从而实现对实体的分组。另一种聚类方法是计算实体之间的不相似度。这样，我们可以了解实体之间有多不同（或相距多远）。特征空间中实体之间的几何距离是衡量不相似度的一种自然方式。在二维散点图上，两个客户之间的**欧几里得距离**就是它们点之间的距离，如*图3.12*所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_169_0.png)

在上图中，线的长度就是两点之间的欧几里得距离。这个距离越大，客户就越不相似。虽然这在二维中更容易思考和可视化，但计算欧几里得距离的数学原理同样适用于多维空间。

对于两个数据点 $p$ 和 $q$，它们之间的距离计算如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_170_0.png)

**图3.13：** 计算两点间欧几里得距离的公式

这里，**p** = (p₁+p₂+...pₙ)，**q** = (q₁+q₂+...qₙ)，**n** 是特征的数量。

因此，无论我们想使用多少个特征/维度，我们都可以找到客户之间的距离。

对于Python实现，我们将使用SciPy中的**cdist**工具。该工具的使用很简单，以下代码示例进行了演示：

```
from scipy.spatial.distance import cdist
cdist(array1, array2, metric='euclidean')
```

在上面的命令中，**array1** 是第一个数据数组。它可以代表一个客户或多个客户（二维数组）的数据。**array2** 是另一个数组。距离是在 **array1** 的实体和 **array2** 的实体之间计算的。将度量标准指定为 **euclidean** 会计算 **array1** 和 **array2** 实体之间的欧几里得距离。

计算点之间的距离是聚类的关键步骤。现在，让我们通过计算客户之间的距离来巩固我们对本节内容的理解，这是对客户进行聚类的前奏。

> **注意**
本节描述了如何计算两点之间的欧几里得距离，这是聚类中最常用的距离度量。另一种常见的距离度量是曼哈顿距离。你可以在这里阅读更多关于不同距离度量的信息：[https://numerics.mathdotnet.com/Distance.html](https://numerics.mathdotnet.com/Distance.html)。

## 练习3.04：计算客户之间的距离

在本练习中，你将计算三个客户之间的欧几里得距离。本练习的目标是能够计算客户之间的相似度。相似度计算是客户细分的关键步骤。在对前三个客户的 **Income** 和 **Spend_score** 字段进行标准化（如下表 *图3.14* 所示）之后，你将使用 **scipy** 中的 **cdist** 方法计算距离。

> **注意**

请在同一个Jupyter笔记本中继续操作。请注意，前面的练习是本练习的先决条件。

1. 从数据集（在 *练习3.03，标准化客户数据* 中创建的 **data_scaled**）中，提取前三个记录的 **Income** 和 **Spend_score** 字段到一个名为 **cust3** 的数据集中，并使用以下代码打印该数据集：

```
sel_cols = ['Income', 'Spend_score']
cust3 = data_scaled[sel_cols].head(3)
cust3
```

结果应如下所示：

| | Income | Spend_score |
|---|---|---|
| 0 | -1.738999 | -0.434801 |
| 1 | -1.738999 | 1.195704 |
| 2 | -1.700830 | -1.715913 |

**图3.14：** 三个客户的收入和消费分数

你可以看到前三个记录。本练习将计算这三个客户之间的距离。

2. 接下来，使用以下代码从 **scipy.spatial.distance** 导入 **cdist** 方法：

```
from scipy.spatial.distance import cdist
```

3. **cdist** 函数可用于计算两个输入集合中每对实体之间的距离。要计算 **cust3** 中客户之间的距离，请将 **cust3** 数据集同时作为两个数据输入提供给 **cdist**，并指定 **euclidean** 作为度量标准，使用以下代码片段：

```
cdist(cust3, cust3, metric='euclidean')
```

你应该得到以下结果，这是一个显示每对客户之间距离的二维网格：

```
array([[0.        , 1.63050555, 1.28167999],
       [1.63050555, 0.        , 2.91186723],
       [1.28167999, 2.91186723, 0.        ]])
```

**图3.15：** cdist函数的输出

输出显示，第一个和第二个客户之间的距离是 **1.63** 单位，而第一个和第三个客户之间的距离是 **1.28** 单位。第二个和第三个客户之间的距离是 **2.92** 单位。

4. 使用以下代码手动计算，验证 **1.6305** 确实是客户1和客户2之间的**欧几里得距离**：

```
np.sqrt((-1.739+1.739)**2 + (-0.4348-1.1957)**2)
```

结果是 **1.6305**。

这与 **cdist** 方法计算出的距离完全一致。

在本练习中，你使用 **cdist** 包计算了三个点之间的距离。你看到数值相似的点之间的距离较小。这种距离计算是确定实体之间相似度的关键步骤，并被机器学习算法用于聚类。

你现在将学习最流行的机器学习聚类方法——**k-means** 算法。

## K-MEANS 聚类

**K-means** 聚类是一种非常常见的无监督学习技术，应用广泛。它之所以强大，是因为其概念相对简单，可扩展到非常大的数据集，并且在实践中往往效果良好。在本节中，你将学习k-means聚类的概念基础，如何将k-means聚类应用于数据，以及如何在聚类的背景下处理高维数据（即具有许多不同变量的数据）。

K-means聚类是一种算法，它试图找到将数据点分组到 $k$ 个不同组的最佳方式，其中 $k$ 是提供给算法的一个参数。目前，我们将任意选择 $k$。我们将在下一章重新讨论如何在实践中选择 $k$。然后，该算法通过迭代来尝试找到最佳分组。该算法有两个步骤：

1. 算法首先在空间中随机选择 $k$ 个点作为聚类的质心。然后，每个数据点被分配给离它最近的质心。
2. 质心被更新为分配给它们的所有数据点的均值。然后，数据点被重新分配给离它们最近的质心。

*步骤2* 会重复进行，直到在质心更新后，没有数据点改变其分配的质心。

这里需要注意的一点是，该算法不是确定性的，也就是说，算法的结果取决于质心的起始位置。因此，不能保证总是找到最佳分组。然而，在实践中，它往往能找到好的分组，即使对于大型数据集，计算成本也不高。**K-means** 聚类速度快且易于扩展，因此是最常用的聚类算法。

我们将在本章的实践练习和活动中使用scikit-learn包中的 **KMeans** 模块进行聚类。scikit-learn中的 **KMeans** 模块使得聚类实现变得极其简单。让我们了解其用法。我们首先需要导入 **KMeans** 并实例化一个 **KMeans** 对象：

```
from sklearn.cluster import KMeans
model = KMeans(n_clusters=N, random_state=random_state)
```

上面的命令将创建一个具有 **N** 个聚类的模型实例。请注意，此命令不会执行任何聚类。指定随机状态可确保我们在重复执行时获得相同的结果，因为k-means算法不是确定性的。接下来，模型在数据上进行拟合，并提取结果聚类分配：

```
model.fit(data[cols])
data['Cluster'] = model.predict(data[cols])
```

在前面的命令中，**KMeans** 对象的 **fit** 方法从数据集中创建了指定数量的聚类。**cols** 是一个列表，包含用于聚类的 **data** 数据集中的列。模型拟合后，使用 **predict** 方法提取数据集中每条记录的聚类分配。聚类分配可以作为新列添加到原始数据集中，如前面的示例所示。

对于商场客户，我们应用了传统的客户细分方法，创建了一些简单且可操作的细分。现在我们准备执行基于机器学习的聚类来创建分组。在下一个练习中，我们将对商场客户执行 k-means 聚类。

## 练习 3.05：商场客户的 K-MEANS 聚类

在本练习中，你将使用机器学习来发现商场客户中的自然分组。你将对上一个练习中标准化的商场客户数据执行 **k-means** 聚类。你将仅使用 **Income** 和 **Spend_score** 列。继续使用与前面练习相同的 Jupyter notebook。使用 scikit-learn 包执行聚类并可视化聚类结果：

1.  创建一个名为 **cluster_cols** 的列表，包含用于聚类的 **Income** 和 **Spend_score** 列。打印数据集的前三行，仅限于这些列，以确保你正确筛选了数据：

```
cluster_cols = ['Income', 'Spend_score']
data_scaled[cluster_cols].head(3)
```

你应该得到以下输出：

| | Income | Spend_score |
|---|---|---|
| 0 | -1.738999 | -0.434801 |
| 1 | -1.738999 | 1.195704 |
| 2 | -1.700830 | -1.715913 |

图 3.16：数据集的前三行

2.  使用散点图可视化数据，分别以 **Income** 和 **Spend_score** 作为 x 轴和 y 轴，使用以下代码：

```
data_scaled.plot.scatter(x='Income', y='Spend_score', color='gray')
plt.show()
```

> **注意**
在 *步骤 2 和 5* 中，**color** 属性的 **gray** 值用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

生成的图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_175_0.png)

图 3.17：收入和消费分数的散点图

从图中可以看出，数据中有 5 个自然聚类。这告诉我们，需要为 k-means 算法指定 5 作为聚类数量。

3.  从 **sklearn.cluster** 导入 **KMeans**。创建一个 **KMeans** 模型实例，指定 5 个聚类（**n_clusters**）和 42 作为 **random_state**：

```
from sklearn.cluster import KMeans
model = KMeans(n_clusters=5, random_state=42)
```

模型实例已创建。注意，尚未对数据执行任何聚类。**n_clusters** 指定要创建的聚类数量为 5。指定随机状态可确保在重复执行时获得相同的结果，因为 **k-means** 算法不是确定性的。42 是一个任意选择。

4.  接下来，使用 **cluster_cols** 中的列将模型拟合到数据上。使用 k-means 模型的 **predict** 方法，将每个客户的聚类分配给 'Cluster' 变量。打印 **data_scaled** 数据集的前三条记录：

```
model.fit(data_scaled[cluster_cols])
data_scaled['Cluster'] = model.predict(data_scaled[cluster_cols])
data_scaled.head(3)
```

你应该得到以下输出：

| | CustomerID | Gender | Age | Income | Spend_score | Cluster |
|---|---|---|---|---|---|---|
| 0 | 1 | Male | -1.424569 | -1.738999 | -0.434801 | 2 |
| 1 | 2 | Male | -1.281035 | -1.738999 | 1.195704 | 3 |
| 2 | 3 | Female | -1.352802 | -1.700830 | -1.715913 | 2 |

图 3.18：data_scaled 数据集的前三条记录

你可以从前三条记录推断出，聚类值现在作为单独的列在数据集中可用。

> **注意**

你看到的聚类分配可能与 *图 3.18* 中的不同。这是由于 k-means 算法执行的随机聚类中心初始化过程中引入了一些额外的随机性。不幸的是，即使设置了随机种子，随机性仍然存在，我们无法控制它。然而，虽然分配的聚类编号可能不同，但你应该得到具有相同特征的聚类，整体结果应该相似。

5.  现在你需要将其可视化，以查看分配给每个聚类的点。使用以下代码为每个聚类绘制带有标记的图。你将为每个聚类子集化数据集，并使用字典指定聚类的标记：

```
markers = ['x', '*', '.', '|', '_']

for clust in range(5):
    temp = data_scaled[data_scaled.Cluster == clust]
    plt.scatter(temp.Income, temp.Spend_score, marker=markers[clust], color='gray', label="Cluster "+str(clust))
plt.xlabel('Income')
plt.ylabel('Spend_score')
plt.legend()
plt.show()
```

你将得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_178_0.png)

图 3.19：数据图，其中颜色/形状表示每个数据点被分配到哪个聚类

散点图上不同形状表示的聚类似乎与我们在 *图 3.18* 中直观识别的自然分组一致。**k-means** 算法在识别数据中的“自然”聚类方面做得很好。

> **注意**

你得到的细分的形状和颜色可能与上图略有不同。这是由于 k-means 算法执行的随机聚类中心初始化过程中引入了一些额外的随机性。不幸的是，即使设置了随机种子，随机性仍然存在，我们无法控制它。然而，虽然分配的形状可能不同，但你应该得到具有相同特征的聚类，整体结果应该相似。

在本练习中，你已成功使用 **scikit-learn 包** 执行了 **k-means** 聚类。但细分练习尚未结束。你仍然需要理解这些聚类，并以业务部门能够理解的方式描述它们。

## 理解和描述聚类

营销分析师需要清楚地理解这些聚类，以便向业务中的各种利益相关者解释它们。如前所述，业务利益相关者在细分练习中扮演着关键角色，他们从业务角度审查细分。要理解聚类，一个简单的方法是研究每个聚类客户的各种特征。为此，我们不必局限于用于聚类的特征。实际上，用其他相关特征补充分析有助于我们更好地理解客户细分及其行为。这种理解需要传达给业务部门。此外，由于业务部门将反复参考这些聚类，我们需要确保更好地标记和描述这些细分。

让我们理解在 *练习 3.05：商场客户的 K-Means 聚类* 中获得的聚类。我们将继续使用相同的 Jupyter notebook。另外，请注意，所有前面的练习都是运行以下代码的先决条件。

为了更好地理解聚类的特征，我们将分析原始尺度上的特征，而不是标准化特征。为此，让我们首先将聚类信息添加到我们在 *练习 3.01：商场客户细分——理解数据* 中准备的 **data0** 数据集中。回想一下，这是未应用标准化的数据集，因此 **Income** 和 **Spend_Score** 以其原始尺度可用。然后，让我们看看 **Income** 和 **Spend_score** 的值在不同聚类中的变化情况。我们将按 **Cluster** 对数据集进行分组，并使用以下代码计算和绘制这些变量的平均值：

```
data0['Cluster'] = data_scaled.Cluster
data0.groupby('Cluster')[['Income', 'Spend_score']].mean().plot.bar(color=['gray', 'black'])
plt.show()
```

这将生成以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_180_0.png)

图 3.20：收入和消费评分变量均值的条形图

> **注意**

运行前面的代码时，你可能会遇到一些关于软件包版本的警告。可以安全地忽略这些警告。

此处的信息在某种程度上是*图 3.20*中图表的总结。每个聚类可以描述如下：

- **聚类 0**：低收入高消费者
- **聚类 1**：中等收入中等消费者
- **聚类 2**：高收入低消费者
- **聚类 3**：低收入低消费者
- **聚类 4**：高收入高消费者

> **注意**
你观察到的聚类顺序可能与上述顺序不同。这是由于 k-means 算法的一些随机性所致。尽管如此，虽然聚类编号/顺序可能不同，但你应该得到具有相同特征的聚类，并且整体结果应该是相似的。

此外，你可以为这些聚类分配一些引人注目和/或富有创意的名称，以捕捉其行为的本质。这有助于更好地注册和传达理解，并且更容易处理。请继续尝试为这些细分市场起一些有创意的名字。

> **注意**
另一种有用的方法是为每个细分市场赋予人物角色，即用一个虚构的个性来代表每个客户细分。人物角色有一个名字和一些属性，以帮助理解其个性。例如，上一个练习中的**聚类 1**可以用“乔”来代表。乔是典型的“普通客户”，他的收入水平正好处于平均水平，消费也是如此。他不会超支。赋予一个名字和个性有助于将细分市场的理解整合到一个单一的、虚构的人物中，这比记住细分市场属性的值要容易得多。

这个关键步骤完成了细分练习。这种理解将呈现给业务消费者，正如前面提到的，他们通常会提供一些反馈，你可以将其纳入，从而形成更精细的细分。既然你理解了所有关键步骤，现在是时候将你新学到的技能付诸实践了。在接下来的活动中，你将执行一个端到端的细分练习，并帮助为一家银行创造业务影响。

## 活动 3.01：银行客户细分用于贷款营销活动

银行经常为其个人产品举办营销活动。Therabank 是一家成熟的银行，提供个人贷款产品。Therabank 的大多数客户都有存款，这对银行来说是负债，且无利可图。贷款对银行来说是有利可图的。因此，让更多客户选择个人贷款可以使这个等式更有利可图。手头的任务是创建客户细分，以最大化其个人贷款营销活动的效果。

银行拥有客户数据，包括人口统计信息、一些财务信息以及这些客户对先前营销活动的响应情况（见图 3.21）。此处描述了一些关键列：

- **经验**：客户的工作经验（年）
- **收入**：客户的估计年收入（千美元）
- **CCAvg**：每月信用卡平均消费（千美元）
- **抵押贷款**：客户房屋抵押贷款的价值（如有）
- **年龄**：客户的年龄（岁）

| | ID | 年龄 | 经验 | 收入 | 邮政编码 | 家庭人数 | CCAvg | 教育程度 | 抵押贷款 | 个人贷款 | 证券账户 | 存款证账户 | 在线银行 | 信用卡 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 25 | 1 | 49 | 91107 | 4 | 1.6 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 2 | 45 | 19 | 34 | 90089 | 3 | 1.5 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 2 | 3 | 39 | 15 | 11 | 94720 | 1 | 1.0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 4 | 35 | 9 | 100 | 94112 | 1 | 2.7 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 5 | 35 | 8 | 45 | 91330 | 4 | 1.0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |

图 3.21：Therabank 数据集的前几条记录

你的目标是为营销活动创建客户细分。你还将识别哪些细分市场对活动的响应倾向最高——这些信息将极大地帮助优化未来的活动。

请注意，虽然你可以获得先前活动的响应数据，但如果你将其用作细分的标准/特征，你将无法对从未进行过先前活动的其他客户进行细分，从而严重限制了你可以定位的客户数量。因此，你将排除**（先前活动响应）**特征用于聚类，但你可以使用它来评估你的聚类整体上对活动的响应情况。在一个新的 Jupyter 笔记本中执行以下步骤以完成活动：

> **注意**

活动的文件 **Bank_Personal_Loan_Modelling-1.csv** 可以在这里找到：[https://packt.link/lJG24](https://packt.link/lJG24)。

1. 导入数据处理、可视化和聚类所需的库。
2. 将数据加载到 **pandas** DataFrame 中，并显示前五行。使用 **info** 方法，了解各列及其类型。
3. 对 **Income** 和 **CCAvg** 列执行标准缩放，以创建新的 **Income_scaled** 和 **CCAvg_scaled** 列。你将使用这两个变量进行客户细分。获取处理后列的描述性摘要，以验证缩放是否正确应用。
4. 执行 k-means 聚类，使用 **Income** 和 **CCAvg** 作为特征，指定 **3** 个聚类。指定 **random_state** 为 **42**（任意选择）以确保结果的一致性。创建一个新列 **Cluster**，包含模型预测的聚类。
5. 通过在 **Income** 和 **CCAvg** 的散点图上使用不同的标记来可视化聚类。输出应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_184_0.png)

图 3.22：散点图上的聚类

6. 为了理解聚类，打印三个聚类的 **Income** 和 **CCAvg** 的平均值。
7. 使用 **Income** 和 **CCAvg** 的标准化值对聚类进行视觉比较。你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_185_0.png)

图 3.23：使用 Income 和 CCAvg 的标准化值对聚类进行视觉比较

8. 为了使用其他相关特征更好地理解聚类，打印 **Age**、**Mortgage**、**Family**、**CreditCard**、**Online** 和 **Personal Loan** 特征的平均值。检查哪个聚类具有最高的个人贷款倾向。
9. 根据你对聚类的理解，为聚类分配描述性标签。

> **注意**

此活动的解决方案可以通过[此链接](this link)找到。

如果你完成了此活动，你一定已经执行了完成整个细分练习的所有关键步骤。你不仅执行了必要的数据处理并应用了 k-means 算法，而且还创建了有用的聚类并获得了对业务有价值的见解。到目前为止，在练习和活动中，你最多使用了两个变量（或维度）进行聚类。虽然这很方便，但许多业务场景将需要你处理众多的客户属性，从而需要你处理高维数据。接下来，让我们了解相关的考虑因素和过程。

## 高维数据的聚类

拥有超过两个维度的数据集是很常见的。在我们之前练习中看到的商场客户数据集中，除了收入和消费评分外，我们还有客户的年龄。我们之前只使用收入和消费评分进行细分。年龄可能是一个有趣的特征，因为不同年龄段的客户在行为和对营销活动的响应上可能存在差异。此外，除了通常的人口统计信息外，如果我们有一些关于这些客户如何响应广告销售、他们购买我们产品的次数或他们家庭中居住人数的信息，我们可能会有更多的维度。

对高维表示的实体进行聚类与使用两个维度进行聚类并无不同。关键步骤是相似性/距离计算。回想一下，我们采用的距离度量**欧几里得距离**定义如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_186_0.png)

**图 3.24：** 计算两点之间欧几里得距离的公式

这里，**p** = (p₁+p₂+...pₙ)，**q** = (q₁+q₂+...qₙ)，而 **n** 是特征的数量。**欧几里得距离**可以很好地处理多个维度。一旦定义了距离，就可以采用通常的机器学习聚类算法，例如 k-means。

不过，改变的是我们可视化聚类的方式。在*练习3.05，对商场顾客进行K-Means聚类*中，我们只有两个变量，可以轻松地可视化数据点和形成的聚类。然而，对于高维数据，我们需要先将数据降维到二维。

为此，通常会使用**降维**技术。降维的思想是将多维数据（通常降至二维）进行压缩，以便于可视化，同时保持数据点之间的距离。理解降维的一个简单直观的方式是，我们在二维屏幕上观看的图片和视频，实际上是三维世界的表示，它们被降维到二维，以便在二维屏幕上显示。虽然我们在图像中确实丢失了一个维度（深度），但这种损失是最小的，并不会破坏观看体验。将降维应用于我们的多维数据集时，它会将大部分信息压缩到两个维度中，从而实现可视化。

> **NOTE**

有关众多降维技术的概述，请参阅*The Data Science Workshop - Second Edition*，网址为 https://www.packtpub.com/product/the-data-science-workshop-second-edition/9781800566927。

降维技术有很多。你将学习并应用迄今为止最流行的方法——**主成分分析（PCA）**。**PCA**是一种数据转换方法。它获取原始特征/维度，并创建能够捕捉数据中最大方差的新特征/维度。换句话说，它创建了包含最多数据信息的维度，这样当你取前两个**主成分（PCs）**，即维度时，你就保留了关于数据的大部分信息，但维度减少到只有两个：

![](img/389bbabc92eedb1411d3fb01f85446d7_188_0.png)

图3.25：PCA的工作原理

对于Python实现，你将使用scikit-learn包中的**PCA**模块。该包的使用方式与**KMeans**模块类似。与**KMeans**模块类似，**PCA**模块也有**fit**和**transform**方法。拟合意味着从数据中计算主成分，转换意味着将数据表示在这些新的主成分中。**fit_transform**方法结合了这两个方法。以下代码说明了**PCA**模块的用法：

```python
from sklearn import decomposition
pca = decomposition.PCA(n_components=N)
pca_res = pca.fit_transform(data[cols])
```

这里，**N**是要计算的主成分数，**cols**是要计算PCA的列列表，**data**是包含这些列的数据集。**pca_res**将包含转换后的数据。

总结一下关于PCA的讨论，当使用高维数据进行聚类时，聚类形成的方法保持不变。只是可视化现在需要一个额外的步骤——使用降维技术（如PCA）将数据降至二维。在接下来的练习中，你将通过使用年龄、收入和消费分数对商场顾客进行聚类来亲身体验这一点。

## 练习3.06：处理高维数据

在本练习中，你将使用年龄、收入和消费分数对商场顾客数据集进行聚类。目标是根据这三个标准在数据中找到自然的聚类，并分析客户细分以识别其差异化特征，为业务提供关于其客户性质的一些有价值的见解。不过，这次可视化将不会那么容易。你需要使用PCA将数据降至两个维度以可视化聚类：

> **NOTE**

继续使用直到*练习3.05，对商场顾客进行K-Means聚类*为止的同一个Jupyter笔记本。或者，你也可以启动一个新的笔记本，并复制直到特征标准化步骤的代码。

1. 创建一个列表**cluster_cols**，包含用于聚类的**Age**、**Income**和**Spend_score**列。打印这些列的前三行数据：

```python
cluster_cols = ['Age', 'Income', 'Spend_score']
data_scaled[cluster_cols].head(3)
```

你应该得到以下输出：

| | Age | Income | Spend_score |
|---|---|---|---|
| 0 | -1.424569 | -1.738999 | -0.434801 |
| 1 | -1.281035 | -1.738999 | 1.195704 |
| 2 | -1.352802 | -1.700830 | -1.715913 |

图3.26：数据集的前三行

2. 使用缩放后的特征执行**k-means**聚类，指定**4**个聚类。将**random_state**指定为**42**。将聚类分配给**Cluster**列：

```python
model = KMeans(n_clusters=4, random_state=42)
model.fit(data_scaled[cluster_cols])

data_scaled['Cluster'] = model.predict(data_scaled[cluster_cols])
```

3. 对缩放后的列使用**PCA**，创建两个新列**pc1**和**pc2**，分别包含PC1和PC2的数据：

```python
from sklearn import decomposition

pca = decomposition.PCA(n_components=2)
pca_res = pca.fit_transform(data_scaled[cluster_cols])

data_scaled['pc1'] = pca_res[:,0]
data_scaled['pc2'] = pca_res[:,1]
```

4. 使用以下代码，在**pc1**和**pc2**之间的散点图上，为聚类使用不同的标记和颜色来可视化聚类：

```python
markers = ['x', '*', 'o','|']

for clust in range(4):
    temp = data_scaled[data_scaled.Cluster == clust]
    plt.scatter(temp.pc1, temp.pc2, marker=markers[clust], \
                label="Cluster "+str(clust), \
                color='gray')
plt.xlabel('PC1')
plt.ylabel('PC2')
plt.show()
```

> **NOTE**
**color**属性的**gray**值用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

应该出现以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_191_0.png)

图3.27：数据降至两个维度后的图表，表示三个聚类

请注意，这里的x轴和y轴是主成分，因此不容易解释（因为它们是原始特征的派生组合）。然而，通过可视化聚类，我们可以根据它们的重叠程度来判断聚类的好坏。

> **NOTE**

你得到的细分形状和颜色可能与上图略有不同。这是由于过程中的一些额外随机性造成的，这种随机性是由k-means算法执行的随机聚类中心初始化引入的。不幸的是，即使设置了随机种子，随机性仍然存在，我们无法控制它。尽管如此，虽然分配的形状可能不同，但你应该得到具有相同特征的聚类。

5. 为了理解聚类，打印用于聚类的原始特征在四个聚类中的平均值：

```python
data0['Cluster'] = data_scaled.Cluster
data0.groupby('Cluster')[['Age', 'Income', 'Spend_score']].mean()
```

你将得到以下输出：

| Cluster | Age | Income | Spend_score |
| :--- | :--- | :--- | :--- |
| 0 | 39.368421 | 86.500000 | 19.578947 |
| 1 | 32.875000 | 86.100000 | 81.525000 |
| 2 | 25.438596 | 40.000000 | 60.298246 |
| 3 | 53.984615 | 47.707692 | 39.969231 |

图3.28：每个聚类的平均值

从上表可以看出，消费分数在聚类之间差异显著。年龄和收入也是如此。

6. 接下来，使用条形图可视化此信息。使用以下代码检查哪些特征对聚类最具区分度：

```python
data0.groupby('Cluster')[['Age', 'Income', \
                         'Spend_score']].mean() \
        .plot.bar(color=['lightgray', 'darkgray', 'black'])
plt.show()
```

> **NOTE**
**color**属性的**lightgray**、**darkgray**和**black**值用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

![](img/389bbabc92eedb1411d3fb01f85446d7_193_0.png)

**图 3.29：** 用于检查各簇最具区分度特征的条形图

你可以看到，所有三个列在不同簇之间都有显著差异。簇 **0** 的平均收入最高，但消费评分和平均年龄最低。簇 **2** 的年龄居中，收入较高，消费最高。我们将在下一步更详细地描述这些。

7.  根据你对簇的理解，为簇分配描述性标签。

描述这些簇的一种方式如下：

- **簇 0：** 中年节俭者（高收入，低消费）
- **簇 1：** 年轻豪客（年龄较轻，高收入，高消费）
- **簇 2：** 年轻奋斗者（低收入，高消费）
- **簇 3：** 普通老年人（平均收入，平均消费）

> **注意**

这只是一个研究不同簇的示例。你也可以查看每个簇的前几个数据点示例，以了解其差异。在更复杂的情况下，使用各种可视化技术更深入地探究不同簇可能会很有用。

在本练习中，你已成功使用 **PCA** 进行 **降维** 和簇的可视化。借助 **PCA**，你看到簇被很好地分开了。你还分析了这些簇，并给出了企业能够理解和解释的描述。

至此，我们已经完成了客户细分练习中采用的所有步骤。重要的是要认识到并记住，“聚类”——即客户的实际分组——只是整个练习的一部分。变量的标准化、选择正确的细分标准以及建立对簇的良好理解都是关键步骤。更不用说业务利益相关者在获得最具可操作性的客户细分方面的重要性了。

现在，让我们在接下来的活动中检验我们目前所学的所有知识。你将再次处理 Therabank 问题陈述，并帮助该银行最大化其个人贷款营销活动的效果。

## 活动 3.02：基于多特征的银行客户细分

在本活动中，你将重新审视 Therabank 问题陈述。你需要创建客户细分，以最大化其个人贷款活动的效果。你将通过发现数据中的自然客户类型并找出区分它们的特征来实现这一目标。然后，你将识别出具有最高贷款倾向的客户细分。

在 *活动 3.01，用于贷款活动的银行客户细分* 中，你仅使用了客户的两个特征。在本活动中，你将使用额外的特征，即 **年龄**、**经验** 和 **抵押贷款**。由于你处理的是高维数据，你将使用 **PCA** 来可视化簇。你将理解获得的客户细分，并为其提供易于理解的业务标签。作为评估和理解细分的一部分，你还将检查所获得细分的历史响应率。

> **注意**

请在 *活动 3.01，用于贷款活动的银行客户细分* 创建的 Jupyter notebook 中继续操作。我们将使用该活动中创建的数据集。

执行以下步骤以完成活动：

1.  创建一个名为 **bank_scaled** 的数据集副本，并对 **Income**、**CCAvg**、**Age**、**Experience** 和 **Mortgage** 列进行标准缩放。
2.  获取处理后列的描述性摘要，以验证缩放是否正确应用。
3.  使用缩放后的特征执行 **k-means** 聚类，指定 **3** 个簇。将 **random_state** 指定为 **42**。
4.  对缩放后的列使用 **PCA**，创建两个新列 **pc1** 和 **pc2**，分别包含 PC1 和 PC2 的数据。
5.  通过在 **pc1** 和 **pc2** 之间的散点图上使用不同的标记来可视化簇。该图应如下图所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_195_0.png)

图 3.30：降维至二维的数据图，表示三个簇

6.  为了理解这些簇，打印用于聚类的特征在三个簇上的平均值。检查哪些特征对簇最具区分度。
7.  为了使用其他相关特征更好地理解这些簇，打印 **Age**、**Mortgage**、**Family**、**CreditCard**、**Online** 和 **Personal Loan** 特征在各簇上的平均值，并检查哪个簇具有最高的个人贷款倾向。
8.  根据你对簇的理解，为簇分配描述性标签。

> **注意**
本活动的解决方案可通过[此链接](this link)找到。

## 总结

在本章中，我们探讨了细分的概念及其对业务的效用。我们讨论了细分的关键考虑因素，即标准/特征以及细分的解释。我们首先讨论并实现了一种传统的客户细分方法。注意到其缺点后，我们接着探索并执行了用于客户细分的无监督机器学习。我们确立了如何思考客户数据特征空间中的相似性，并学习了如果数据尺度差异很大时标准化数据的重要性。最后，我们学习了 k-means 聚类——一种常用、快速且易于扩展的聚类算法。我们运用这些概念和技术，帮助一家商场通过细分更好地了解其客户。我们还帮助一家银行识别客户细分及其对以往营销活动的响应情况。

在本章中，我们为要求 k-means 算法寻找的组数使用了预定义值。在下一章中，我们将学习如何选择组数并评估我们的分组。我们还将发现使用机器学习进行客户细分的其他方法。

# 4

## 评估和选择最佳细分方法

### 概述

在本章中，你将继续你的客户细分之旅。你将通过学习和实施更新的聚类和簇评估技术来改进你的客户细分方法。你将学习一种选择最优簇数的原则性方法，以便保持客户细分在统计上的稳健性和对企业的可操作性。你将把评估方法应用于多个业务问题。你还将学习应用其他一些流行的聚类方法，如 **均值漂移**、**k-modes** 和 **k-prototypes**。将这些方法添加到你的细分技术库中，将进一步提升你作为营销领域数据科学家的技能，并帮助你提出能产生重大业务影响的解决方案。

## 引言

一家大型电子商务公司正在为其年度最大活动——年度促销——做准备。公司目标雄心勃勃，旨在实现迄今为止的最佳销售业绩，希望比去年的活动有显著增长。营销预算是有史以来最高的。自然，营销活动将是决定活动成功与否的关键因素。根据我们目前所学，我们知道，要使这些活动最有效，理解客户并为他们选择正确的信息传递至关重要。

在这种情况下，表现良好的客户细分可以产生天壤之别，并帮助最大化营销支出的 **ROI（投资回报率）**。通过分析客户细分，营销团队可以为每个细分精心制定策略。但在将宝贵的资源投入客户细分项目之前，数据科学团队以及业务团队需要回答几个关键问题，以确保项目达到预期结果。

我们应如何决定活动应产生的细分数量？我们如何评估细分的稳健性？当然，在花费数百万使用这些细分之前，企业会希望确保这些细分在技术层面也是稳健的；它们确实是同质的这一事实必须通过数值来确立。作为分析师，你还希望探索可能更适合数据性质的替代机器学习聚类技术。如果大多数特征是分类特征怎么办？所有这些都是任何高风险现实世界客户细分的相关问题。

在上一章中，我们介绍了聚类的概念，并使用 **k-means 聚类** 进行了实践——这是一种简单而强大的聚类方法，它将数据点划分为预先指定数量的簇。但我们在上一章中使用了几个假设。我们创建了预定数量的簇，假设我们拥有正确的簇数，无论是来自直觉还是业务约束。此外，为了评估生成的簇，我们使用业务视角来评估簇的可操作性和质量。为了完善我们对聚类的理解，并确保我们拥有正确的知识基础来处理任何与细分相关的问题，我们需要能够为任何细分练习回答以下问题：

- 我们如何选择簇的数量？
- 我们如何从统计/数值上评估簇？
- 对于该任务，哪种聚类算法最好？

与数据科学中的许多问题一样，这些问题的简短答案是“视情况而定”。但我们不会止步于这个模糊的答案。相反，在本章中，我们将理解做出选择时需要考虑的所有因素。我们将从回答第一个问题开始。为了选择合适的聚类数量，除了业务考量外，我们将探讨三种不同的统计方法来确定一个数字。我们将应用这些方法，进行比较，并亲自了解每种方法的优缺点。

然后，我们还将探索那些不需要我们预先指定所需聚类数量的方法。这些技术会带来它们自身的权衡，我们必须理解。了解多种方法并知道如何在它们之间进行选择，将是你数据科学技能库的重要补充。

到目前为止，我们只处理了**k-means**算法相对容易处理的数据：连续变量或二元变量。在本章中，我们将解释如何使用**k-mode**和**k-prototype**聚类方法来处理包含具有许多不同可能值的分类变量的数据。

最后，我们将学习如何判断一种聚类方法是否优于另一种。为此，我们希望能够调整建模算法的超参数，并能够判断这是否导致了更好或更差的聚类，以及比较完全不同类型的算法。在此过程中，我们将回答上面提出的剩余两个问题。

## 选择聚类数量

在上一章执行细分时，我们向**k-means**算法指定了聚类数量。然而，在实践中，我们通常不知道数据中预期的聚类数量。虽然分析师或业务团队可能有一些直觉，但这可能与数据中存在的“自然”聚类非常不同。例如，一个企业可能直觉上认为通常有三种类型的客户。但数据分析可能指出有五个不同的客户群体。回想一下，我们选择的特征以及这些特征的尺度在定义客户之间的“相似性”方面也起着重要作用。

因此，有必要理解我们可以选择“正确”聚类数量的不同方法。在本章中，我们将讨论三种方法。首先，我们将了解**简单目视检查**，其优点是简单直观，但严重依赖个人判断和主观性。然后我们将了解**误差平方和肘部法则**，它部分是定量的，但仍然依赖于个人判断。我们还将学习使用**轮廓系数**，它消除了判断中的主观性，但不是一个非常直观的指标。

在学习这些不同方法时，有一个最重要的原则你应该始终牢记：定量指标只告诉你该聚类数量对数据的拟合程度。它们并不告诉你这些聚类对业务有多大用处。我们在上一章讨论过，通常是业务团队消费并基于这些细分采取行动。聚类无论在统计上有多好，如果业务无法对其采取行动，就是无用的。聚类可能无法采取行动有两种情况：

- 聚类在业务上没有意义。
- 聚类数量太多。

聚类必须能够被业务理解，才能采取行动。例如，为了使营销活动最有效，你需要很好地理解聚类的性质以及每个聚类关心什么，以便相应地调整信息传递。关于聚类数量，为30个不同的聚类创建差异化的营销策略或客户体验是不切实际的。通常，对于一个企业来说，可操作的聚类数量有一个上限。

使用更少的聚类和更少的变量通常可以得到更容易解释的聚类。一般来说，现实世界的数据相当混乱，需要做出很多判断。了解这些方法将帮助你判断你的聚类有多好，同时确保方法本身是可靠的。但请记住，它们只是一个因素。从定量的角度来看，选择四个聚类与五个聚类之间的差异可能很小，此时，你应该准备好运用你的判断来决定什么是最好的。

现在我们理解了选择正确聚类数量时的考量因素，让我们看看这些方法在实践中的应用。让我们从在下一个练习中对商场客户使用简单的目视方法开始。

> **注意**
> 除非另有说明，你需要在同一个Jupyter笔记本中运行本章的练习。

## 练习4.01：数据准备与可视化

你将重新审视你在*第3章，无监督学习与客户细分*中处理过的业务问题。你是一家领先咨询公司的数据科学家，其新客户是一家遍布许多国家的知名连锁商场。该商场希望重新设计其现有优惠和营销传播，以提高其关键市场之一的销售额。了解其客户对于实现这一目标至关重要，为此，需要进行良好的客户细分。

本练习的目标是加载数据并执行基本清理，以便你可以方便地将其用于后续任务。此外，你将可视化数据，以更好地理解客户在两个关键属性上的分布情况——`收入`和`消费评分`。你稍后将使用这些字段进行聚类。

> **注意**
> 本章的所有练习都需要在同一个Jupyter笔记本中执行。同样，活动也是相互构建的，因此它们需要在一个单独的、单一的Jupyter笔记本中执行。你可以从这里下载本章的练习和活动笔记本：
> https://packt.link/ZC4An.
>
> 这些活动和练习使用的数据集可以在这里找到：
> https://packt.link/mfNZY.

1. 在一个新的Jupyter笔记本中，导入`pandas`、`numpy`、`matplotlib`和`seaborn`库，并使用下面的代码将商场客户数据从文件`Mall_Customers.csv`加载到DataFrame（`mall10`）中，并打印前五条记录。

```python
import numpy as np, pandas as pd
import matplotlib.pyplot as plt, seaborn as sns

mall10 = pd.read_csv("Mall_Customers.csv")
mall10.head()
```

> **注意**
> 确保将CSV文件放在运行Jupyter笔记本的同一目录中。如果不是，请确保更改路径（加粗部分）以匹配你存储文件的路径。

你应该得到以下输出：

| | CustomerID | Gender | Age | Annual Income (k$) | Spending Score (1-100) |
|---|---|---|---|---|---|
| 0 | 1 | Male | 19 | 15 | 39 |
| 1 | 2 | Male | 21 | 15 | 81 |
| 2 | 3 | Female | 20 | 16 | 6 |
| 3 | 4 | Female | 23 | 16 | 77 |
| 4 | 5 | Female | 31 | 17 | 40 |

图4.1：商场客户数据集的前五条记录

我们看到，我们拥有客户性别和年龄等信息，以及他们的估计年收入（**年收入（k$）**）。我们还有一个由商场计算的消费评分（**消费评分（1-100）**），这是一个基于百分位数的分数，表示客户在商场的购物程度——分数越高意味着消费越多（最高消费者得分为**100**）。

2. 将列名'**年收入（k$）**'和'**消费评分（1-100）**'分别重命名为'**收入**'和'**消费评分**'。打印数据集的前五条记录以确认更改已完成。以下是代码：

```python
mall0.rename({'Annual Income (k$)':'Income', \
              'Spending Score (1-100)':'Spend_score'}, \
             axis=1, inplace=True)

mall0.head()
```

输出结果如下：

| | CustomerID | Gender | Age | Income | Spend_score |
|---|---|---|---|---|---|
| 0 | 1 | Male | 19 | 15 | 39 |
| 1 | 2 | Male | 21 | 15 | 81 |
| 2 | 3 | Female | 20 | 16 | 6 |
| 3 | 4 | Female | 23 | 16 | 77 |
| 4 | 5 | Female | 31 | 17 | 40 |

图 4.2：重命名列后的 mall0 DataFrame

3. 使用以下代码绘制 **Income** 和 **Spend_score** 字段的散点图。稍后你将使用这两个特征作为标准进行聚类。

```
mall0.plot.scatter(x='Income', y='Spend_score', color='gray')
plt.show()
```

> **注意**

属性 **color**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你得到的图表应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_205_0.png)

**图 4.3：Spend_score 与 Income 的散点图**

*图 4.3* 展示了客户在这两个属性上的分布情况。我们看到，在图表的中间部分，有一群收入中等、消费分数中等的客户。这些客户形成了一个密集的群体，可以被视为一个自然的聚类。同样，收入低、消费分数低的客户也形成了一个相对紧密的群体，也可以被视为一个自然的聚类。图表右下角区域中，收入高于 70 且消费分数低于 40 的客户很有趣。这些客户分布稀疏，没有形成紧密的群体。然而，这些客户与其他客户有显著不同，可以被视为一个松散的聚类。

可视化数据可以很好地洞察数据的分布情况，并让我们对数据中的自然分组有所了解。这些洞察可以为我们选择聚类活动的参数提供依据。让我们在下一节中进一步讨论这个想法。

## 通过简单视觉检查选择最佳聚类数量

选择聚类数量的一种直观且直接的方法是使用一系列不同的聚类数量进行聚类，并目视检查结果。通常，通过观察数据，你可以判断不同聚类的分离程度如何。

聚类分离良好、重叠不多，并且能捕捉到数据空间中人口最密集的部分时，效果更好。在 *图 4.3* 中，图表中心的聚类——具有大约平均收入和消费分数——是一个很好的紧密聚类，因为点在密集区域内彼此靠近。另一方面，右下角的聚类则稀疏地分布在一个较大的区域。在理想情况下，我们只希望有密集、不重叠的聚类。

聚类数量的选择对聚类的分配方式有显著影响。聚类太少通常会导致图表看起来像是一个聚类跨越了多个密集区域。另一方面，聚类太多则常常看起来像是两个聚类在争夺一个密集区域。当处理超过两个维度的数据时，我们可以使用降维技术来进行视觉评估。请记住，由于高维空间的二维表示并不完美，维度越多，数据实际聚类情况的可视化效果就越差。

基于视觉检查选择聚类数量通常很吸引人，因为它是一种最直接地观察数据情况的决策方式。人们通常很擅长观察不同聚类的重叠程度，并判断给定的聚类数量是否导致了过多的重叠。这不是一种定量方法；然而，由于它很大程度上依赖于主观性和个人判断，对于许多简单问题来说，它是一种决定使用多少聚类的好方法。让我们在接下来的练习中看看这种方法的实际应用。

## 练习 4.02：基于视觉检查选择聚类数量

本练习的目标是通过使用视觉检查来决定最佳聚类数量，从而进一步优化客户细分方法。你将尝试不同的聚类数量（从两个到六个），并使用视觉检查来评估结果并选择正确的聚类数量。请从 *练习 4.01，数据准备与可视化* 的 Jupyter notebook 继续，并执行以下步骤。

1. 使用 **sklearn** 中的 **StandardScaler** 对 **Age**、**Income** 和 **Spend_score** 列进行标准化，首先将信息复制到名为 **mall_scaled** 的新数据集中，使用以下代码：

```
mall_scaled = mall0.copy()
cols_to_scale = ['Age', 'Income', 'Spend_score']

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()

mall_scaled[cols_to_scale] = scaler.fit_transform(mall_scaled[cols_to_scale])
```

2. 从 **sklearn** 包中导入 **Kmeans** 模块。创建一个列表 'cluster_cols'，存储字段（**Income** 和 **Spend_score**）的名称，并定义你将用于每个聚类的颜色和形状（因为你将总共可视化最多七个聚类，所以定义七种不同的形状），如下所示：

```
from sklearn.cluster import KMeans
cluster_cols = ['Income', 'Spend_score']
markers = ['x', '*', '.', '|', '_', '1', '2']
```

在绘制获得的聚类时，聚类中的项目将按列表中的顺序用符号表示。'x' 将代表第一个聚类（聚类 0）。对于最终的 7 个聚类的聚类结果，列表中的所有形状都将被使用，**聚类 6** 将由标记 '2'（称为 'tickup'）表示。

3. 然后，使用 **for** 循环，使用不同的聚类数量（从两个到七个）对数据进行聚类，并在 **subplot** 中可视化获得的结果图。使用单独的 **for** 循环在每个 **subplot** 中绘制每个 **聚类**，这样我们就可以为每个聚类使用不同的形状。使用以下代码片段：

```
plt.figure(figsize=[12,8])

for n in range(2,8):
    model = KMeans(n_clusters=n, random_state=42)
    mall_scaled['Cluster']= model.fit_predict(mall_scaled[cluster_cols])

    plt.subplot(2,3, n-1)
    for clust in range(n):
        temp = mall_scaled[mall_scaled.Cluster == clust]
        plt.scatter(temp.Income, temp.Spend_score,
                    marker=markers[clust],
                    label="Cluster "+str(clust), color='gray')
    plt.title("N clusters: "+str(n))
    plt.xlabel('Income')
    plt.ylabel('Spend_score')
    plt.legend()

plt.show()
```

> **注意**
属性 **color**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

> **注意**
如果你得到的图表重叠或不清晰，你可以尝试通过修改加粗代码行中的尺寸来改变图表的尺寸。

完成后，你应该看到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_209_0.png)

通过观察结果图，我们可以看到，当聚类太少（2、3 或 4 个）时，我们最终得到的聚类会跨越更密集区域之间的稀疏区域。例如，当有 3 个聚类时，我们看到低收入客户形成了一个巨大的聚类。另一方面，当聚类太多（6 或 7 个）时，我们最终得到的聚类彼此相邻，但似乎没有被稀疏区域分隔开。五个聚类似乎能很好地捕捉数据，聚类不重叠且相当密集。因此，五是“正确”的聚类数量。这与我们在练习 4.01，数据准备与可视化中建立的预期一致。这种简单的视觉方法是有效的，但请注意它完全是主观的。现在让我们尝试一种定量方法，这是确定最佳聚类数量最流行的方法。

## 使用误差平方和的肘部法则

通常，仅凭可视化很难判断解决特定问题应使用多少个聚类。不同的人可能对聚类数量有不同看法，且可能没有明确、一致的答案。对于高维数据，还存在一个额外问题：*降维技术并不完美*。它们试图将多维中的所有信息缩减到仅两维。在某些情况下，这可能效果良好，但随着维度增加，数据变得更加复杂，这些可视化方法很快就会达到其局限性。当这种情况发生时，通过目视检查来确定合适的聚类数量并不容易。在这些情况下，通常最好采用更量化的度量方法。一种经典的度量方法是观察误差平方和图中的*肘部*，该图也称为**惯性图**。

**误差平方和（SSE）**是所有数据点的“误差”（数据点与其所属聚类中心之间的差异）的平方和。它的另一个术语是惯性。聚类越紧密，各点越接近其所属聚类，SSE/惯性值就越低。模型的误差平方和可以使用以下公式计算：

$$SS = \sum_k \sum_{x_i \in k} (x_i - \mu_k)^2$$

图4.5：计算数据集中数据点误差平方和的公式

其中，$\mu_k$是聚类$k$的中心位置，每个$x_i$是分配给聚类$k$的数据点。当所有实体被视为单个聚类时，该SSE值对于数据集达到最大值。随着我们增加$k$，我们预计误差平方和会减少，因为有了更多的聚类中心。在极端情况下，当每个点都是一个聚类时，SSE/惯性值为**0**，因为每个点都是其自身聚类的中心。在scikit-learn中，你将使用拟合模型后可用的**`inertia_`**属性。例如，如果**`model`**是你在数据上拟合的Kmeans实例的名称，提取和打印SSE就像以下命令一样简单：

```
print(model.inertia_)
```

这将把SSE的值作为一个简单数字打印出来。我们将在下一个练习中看到实际应用。

> **注意**

Python中的Kmeans模型计算SSE的方式与*图4.5*中的公式完全一致。SSE/惯性值可在训练模型的`inertia_`属性中找到。有关此内容的文档可在以下链接中找到：
https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html。

这种直觉有助于确定最佳聚类数量。当绘制不同聚类数量的SSE/惯性时，图中通常会出现一个**肘部**，即每增加一个新聚类所带来的误差减少**增益**似乎会放缓。一个示例图如下*图4.6*所示。

![](img/389bbabc92eedb1411d3fb01f85446d7_211_0.png)

图4.6：不同k值的SSE/惯性，在k=4处有一个“肘部”（拐点）

肘部法是一种简单且常用的选择聚类数量的方法。理解了理论后，让我们现在看看该方法的实际应用，以使我们的理解具体化。在下面的练习中，让我们为商场客户数据创建一个惯性图，并选择最佳的聚类数量。

## 练习4.03：使用肘部法则确定聚类数量

在本练习中，你将使用肘部法则来确定最佳聚类数量。目标是通过使用一种有原则的方法来确定聚类数量，从而改进商场客户细分方法，使所有相关利益相关者（包括业务团队）对该方法的合理性和产生的聚类更有信心。尝试使用年龄和收入数据，将聚类数量范围设为2到10。继续使用你迄今为止用于练习的同一个Jupyter笔记本。

1.  在缩放后的商场客户数据（**mall_scaled**）上，使用“Income”和“Spend_score”列，使用**KMeans**算法创建三个聚类：

```
K = 3
model = KMeans(n_clusters=K, random_state=42)
model.fit(mall_scaled[cluster_cols])
```

2.  模型拟合后，SSE/惯性值非常方便地存储在模型对象的 '**inertia_**' 属性中。使用以下代码打印出具有3个聚类的模型的SSE/惯性：

```
print(model.inertia_)
```

你会看到惯性值为**157.70**。请注意，这个数字本身对我们意义不大。我们更感兴趣的是这个数字如何随聚类数量变化。

> **注意**
你可能会观察到数值上的微小差异，这是由于过程中的一些随机化造成的，其中一些我们无法控制。这些值应该具有相似的数量级。

3.  接下来，拟合多个**KMeans**模型，聚类数量范围从2到10，并将不同模型的惯性值存储在一个列表中。代码如下：

```
X = mall_scaled[cluster_cols]

inertia_scores = []
for K in range(2,11):
    inertia = KMeans(n_clusters=K, random_state=42).fit(X)\n                                .inertia_
    inertia_scores.append(inertia)
```

列表**inertia_scores**现在应包含不同**K**值的误差平方和。

4.  使用以下代码创建SSE/惯性折线图。

```
plt.figure(figsize=[7,5])
plt.plot(range(2,11), inertia_scores, color='gray')
plt.title("SSE/Inertia vs. number of clusters")
plt.xlabel("Number of clusters: K")
plt.ylabel('SSE/Inertia')
plt.show()
```

> **注意**
属性**color**的值**gray**用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获得彩色图。你也可以参考以下文档获取彩色图的代码和彩色输出：http://packt.link/NOjgT。

你应该得到以下图表。

![](img/389bbabc92eedb1411d3fb01f85446d7_214_0.png)

**图4.7：** 不同k值的SSE图，在k=5处显示一个“肘部”（拐点）

通过观察前面的图表，你会注意到在**K=5**处有一个肘部。因此，我们取五作为最佳聚类数量，即**KMeans**算法的最佳**K**值。在此之前，每增加一个聚类都能在减少误差平方和方面带来巨大收益。超过五之后，我们似乎获得的收益极低。

在本练习中，你创建了误差平方和图，以直观地确定最佳聚类数量。你现在理解并实现了两种方法来完成此任务，使你的整体聚类方法，从而客户细分方法，在技术上更加稳健。是时候在下一个活动中测试你的学习成果了，你将运用这两种方法来解决一个使用客户细分的业务问题。

## 活动4.01：使用聚类优化奢侈服装品牌的营销活动

你在一家销售奢侈服装的公司工作。他们的销售团队收集了客户年龄、收入、在公司的年消费额以及上次购买至今的天数等数据。公司希望开始有针对性的营销活动，但不知道他们有多少种不同类型的客户。如果他们了解不同细分市场的数量，将有助于更好地设计活动，例如帮助确定使用的渠道、采用的信息传递等。

你的目标是为公司进行客户细分，以帮助他们优化活动。为了使你的方法稳健且对业务更可靠，你需要通过可视化方法以及使用误差平方和的肘部法则来确定正确的细分数量。执行以下步骤完成活动：

> **注意**
活动的文件**Clothing_Customers.csv**可在GitHub上找到：[https://packt.link/rwW7j](https://packt.link/rwW7j)。

为此活动创建一个新的Jupyter笔记本。

1.  导入处理DataFrame和绘图所需的库（**pandas**、**numpy**、**matplotlib**）。从文件'Clothing_Customers.csv'读取数据到DataFrame中，并打印前5行以更好地理解数据。
2.  标准化数据中的所有列。你将使用所有四列进行细分。

3.  可视化数据以获得良好理解。由于处理的是四维数据，请使用 **PCA** 将其降至二维后再绘图。最终的图表应如下所示。

![](img/389bbabc92eedb1411d3fb01f85446d7_216_0.png)

图 4.8：降维后数据的散点图

4.  可视化从两个到七个聚类的结果。你应该得到如下图表。

![](img/389bbabc92eedb1411d3fb01f85446d7_217_0.png)

使用肘部法则选择聚类数——创建一个误差平方和图并寻找“肘部”。将聚类数从2变化到11。你应该得到如下图表。

![](img/389bbabc92eedb1411d3fb01f85446d7_218_0.png)

图 4.10：不同 k 值的 SSE 图

5.  这两种方法对最佳聚类数的判断是否一致？综合两种方法的结果以及你的业务理解，你会选择多少个聚类？请解释你的决定。

> **注意**

本练习的解答可通过[此链接](this link)找到。

## 更多聚类技术

如果你完成了前面的练习，你一定已经意识到需要使用更稳健的方法来确定聚类数。你处理的是高维数据进行聚类，因此对聚类的可视化分析需要使用 PCA。然而，基于惯性图的视觉评估法和肘部法则的结果并不十分一致。这种差异可以通过理解使用 PCA 进行可视化会丢失大量信息，从而提供不完整的图景来解释。认识到这一点后，你结合了从肘部法则学到的知识以及你的业务视角，得出了最佳的聚类数。

这种结合了业务约束的综合方法有助于数据科学家创建可操作且有价值的客户细分。在掌握了这些技术并建立了这种理解之后，让我们来看看更多的聚类技术，这些技术将使数据科学家在客户细分方面更加高效和熟练。

到目前为止，我们一直在多个数据集上使用 **k-means** 算法进行聚类。我们看到 **k-means** 是一种有用的聚类算法，因为它简单、适用性广，并且能很好地扩展到大型数据集。然而，它并不是唯一可用的聚类算法。有些技术不需要预先指定聚类数，而另一些技术则更擅长处理不同的数据类型。每种聚类算法都有其自身的优缺点，因此在你的工具包中拥有多种算法是非常有用的。我们将在本节中介绍一些其他流行的聚类算法。

## 均值漂移聚类

**均值漂移聚类** 是一种有趣的算法，与 k-means 算法形成对比，因为它不像 k-means 那样需要你指定聚类数。其工作原理的直觉相当简单——它从每个数据点开始，将数据点（将它们分配给聚类）向密度最高的区域移动——即向自然的聚类质心移动。当所有数据点都找到了它们的局部密度峰值时，算法就完成了。这往往计算成本很高，因此这种方法不能很好地扩展到大型数据集（而 k-means 聚类则能很好地扩展）。

下图说明了这一点：

![](img/389bbabc92eedb1411d3fb01f85446d7_220_0.png)

图 4.11 展示了 **均值漂移** 算法的工作过程。请注意，点的“漂移”并不意味着点本身被改变，而是被分配到一个高密度中心。实际上，当我们从 *步骤 1* 进展到 *步骤 5* 时，聚类变得更加清晰，高密度区域也变得更加明确。

虽然不需要选择聚类数听起来很棒，但还有另一个超参数会强烈影响算法的行为——**带宽**。带宽也称为 **窗口大小**，它定义了每个数据点在搜索更高密度区域时会查看多远。正如你所料，较高的带宽允许点查看更远的距离，并与更远的聚类相关联，可能导致更少、更松散、更大的聚类。考虑 *图 4.11* 中的 *步骤 1* 图像：如果使用极高的带宽参数（接近 1），所有点都会被归入一个聚类。另一方面，较低的带宽值可能导致更多、更紧密的聚类。再次参考 *图 4.11* 的 *步骤 1*，如果我们使用非常低的带宽值（接近 0），我们可能会得到数十个聚类。因此，该参数对结果有很强的影响，需要进行权衡。

一种确定最佳带宽的常用方法（我们很快将使用）是根据附近点之间的距离进行估计（使用一个分位数参数，该参数指定要查看的数据点比例），但这种方法要求你选择一个分位数来确定要查看的点的比例。这并非易事。在实践中，这最终会变成一个与选择聚类数非常相似的问题，即在某个时刻，你作为用户必须选择使用哪个超参数。

对于估计带宽的 Python 实现，你将使用 scikit-learn 中的 **estimate_bandwidth** 工具。你需要首先从 sklearn 导入 **estimate_bandwidth** 工具，然后通过提供数据和 **quantile** 参数（在上一段中讨论过）来简单执行它。该函数返回计算出的带宽。以下命令演示了 **estimate_bandwidth** 的用法。

```
from sklearn.cluster import estimate_bandwidth
bandwidth = estimate_bandwidth(data, quantile=quantile_value)
```

其中 **data** 是你最终希望聚类的数据集，**quantile_value** 是你可以指定的分位数值。

让我们通过将 **均值漂移** 算法应用于商场客户数据来具体化这种理解。

> **注意**

对于估计带宽的 Python 实现，我们将使用 scikit-learn 中的 **estimate_bandwidth** 工具。更多详细信息和使用示例可在官方文档中找到：[https://scikit-learn.org/stable/modules/generated/sklearn.cluster.estimate_bandwidth.html](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.estimate_bandwidth.html)。

### 练习 4.04：对商场客户进行均值漂移聚类

在本练习中，你将使用均值漂移算法对商场客户进行聚类。你将使用 **Income** 和 **Spend_score** 列作为标准。你将首先手动指定带宽参数。然后，你将使用 **estimate_bandwidth** 方法估计带宽参数，并查看它如何随分位数的选择而变化。从 *练习 4.03，使用肘部法则确定聚类数* 的 Jupyter notebook 继续，并执行以下步骤。

1.  从 **sklearn** 导入 **MeanShift** 和 **estimate_bandwidth**，并创建一个值为 **0.9** 的变量 'bandwidth'——要使用的带宽（一个任意的高值）。代码如下 -

```
from sklearn.cluster import MeanShift, estimate_bandwidth
bandwidth = 0.9
```

2.  要对标准化数据执行均值漂移聚类，请创建一个 **MeanShift** 实例，指定带宽并将 **bin_seeding** 设置为 **True**（以加速算法）。在数据上拟合模型并将聚类分配给变量 'Cluster'。使用以下代码：

```
ms = MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(mall_scaled[cluster_cols])

mall_scaled['Cluster']= ms.predict(X)
```

3.  使用散点图可视化聚类。

```
markers = ['x', '*', '.', '|', '_', '1', '2']

plt.figure(figsize=[8,6])
for clust in range(mall_scaled.Cluster.nunique()):
    temp = mall_scaled[mall_scaled.Cluster == clust]
    plt.scatter(temp.Income, temp.Spend_score, \
                marker=markers[clust], \
                label="Cluster"+str(clust), \
                color='gray')

plt.xlabel("Income")
plt.ylabel("Spend_score")
plt.legend()
plt.show()
```

> **注意**
属性 **color**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获得彩色图表。你也可以参考以下文档获取彩色绘图的代码和彩色输出：http://packt.link/NOjgT。

你应该会得到如下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_223_0.png)

**图 4.12：带宽为 0.9 时均值漂移算法得到的聚类**

该模型发现了五个不同的聚类。它们与你之前使用 **K-means** 算法指定 **5** 个聚类时得到的结果非常吻合。但请注意，右侧的聚类存在密度非常低的区域。带宽的选择导致了这种松散的聚类。

4. 使用 **estimate_bandwidth** 方法估计所需的带宽。使用 **estimate_bandwidth** 函数，设置分位数值为 **0.1**（一个任意选择）来估计最佳带宽。打印该值，拟合模型，并使用以下代码记录聚类数量：

```python
bandwidth = estimate_bandwidth(mall_scaled[cluster_cols], quantile=0.1)

print(bandwidth)
```

你将得到一个大约 **0.649** 的值。使用此值，在数据上拟合模型。

```python
ms = MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(mall_scaled[cluster_cols])
mall_scaled['Cluster']= ms.predict(mall_scaled[cluster_cols])
mall_scaled.Cluster.nunique()
```

唯一聚类数量的输出为 **7**。

5. 使用散点图可视化获得的聚类。

```python
plt.figure(figsize=[8,6])

for clust in range(mall_scaled.Cluster.nunique()):
    temp = mall_scaled[mall_scaled.Cluster == clust]
    plt.scatter(temp.Income, temp.Spend_score, marker=markers[clust], label="Cluster"+str(clust), color='gray')
plt.xlabel("Income")
plt.ylabel("Spend_score")
plt.legend()
plt.show()
```

> **注意**
属性 **color** 的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获得彩色图表。你也可以参考以下文档获取彩色图表的代码和彩色输出：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

输出应如下图所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_225_0.png)

6. 再次估计带宽，这次使用分位数值 **0.15**。打印出获得的聚类数量。

```python
bandwidth = estimate_bandwidth(mall_scaled[cluster_cols], quantile=0.15)
print(bandwidth)
```

计算出的带宽为 **0.858**。

7. 使用上一步计算出的带宽来拟合并提取聚类数量。

```python
ms = MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(mall_scaled[cluster_cols])
mall_scaled['Cluster']= ms.predict(mall_scaled[cluster_cols])
mall_scaled.Cluster.nunique()
```

结果应为 **5**。

8. 可视化获得的聚类。

```python
plt.figure(figsize=[8,6])

for clust in range(mall_scaled.Cluster.nunique()):
    temp = mall_scaled[mall_scaled.Cluster == clust]
    plt.scatter(temp.Income, temp.Spend_score, marker=markers[clust], label="Cluster"+str(clust), color='gray')

plt.xlabel("Income")
plt.ylabel("Spend_score")
plt.legend()
plt.show()
```

> **注意**

属性 **color**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获得彩色图表。你也可以参考以下文档获取彩色图表的代码和彩色输出：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

输出应如下所示。

![](img/389bbabc92eedb1411d3fb01f85446d7_227_0.png)

**图 4.14：** 使用均值漂移聚类（分位数值为 0.15）对数据进行聚类的结果

从 *图 4.14* 可以看出，你获得了五个聚类。正如你从多种方法（包括目视检查）中看到的，这是最优的数量。

在本练习中，你成功地使用了具有不同参数的 **均值漂移** 聚类，使你的理解更加具体。当你使用分位数值 **0.15** 时，这意味着你查看了更多的点来估计所需的带宽，最终得到大约 **0.86** 的带宽，并获得了 **5** 个聚类。然而，当你使用分位数值 **0.1** 时，估计的带宽约为 **0.65**，并获得了 **7** 个聚类。这证明了 **带宽** 参数（或者用于估计带宽的 **分位数** 参数）的影响。

## 均值漂移技术的优缺点

在前面的练习中，我们看到均值漂移算法也有其关键的超参数。这同样是用户需要做出的选择。那么，为什么还要使用均值漂移聚类呢？为了回答这个问题，让我们了解一下均值漂移算法的优缺点。

### 均值漂移算法的优点

- 1. 我们不需要预先指定聚类的数量。
- 2. 单一参数 **带宽** 具有物理意义，其效果易于解释。
- 3. 它可以识别复杂形状的聚类（**k-means** 只能给出球形/球状聚类）。
- 4. 对异常值具有鲁棒性。

### 均值漂移算法的缺点

- 1. 计算成本高，无法很好地扩展到大型数据集。
- 2. 在维度很高时效果不佳（会导致聚类不稳定）。
- 3. 无法直接控制聚类数量，当业务对聚类数量有限制时，这会成为问题。

我们可以看到，**均值漂移** 算法是另一种强大的、基于密度的聚类方法。虽然它有自己的超参数，并且在可扩展性方面存在一些问题，但它确实有其优点，在某些情况下可能非常有用。但到目前为止，我们看到的两种方法都只适用于定量数据。在实践中，我们遇到许多需要处理非数值数据的情况。现在让我们探索另一种聚类技术，它能帮助我们更好地处理不同类型的数据。

## K-MODES 和 K-PROTOTYPES 聚类

当你专门处理定量数据时，k-means 聚类非常棒。然而，当你拥有分类数据（即无法转换为数值顺序的数据，例如种族、语言和国家）且类别超过两个时，使用数字表示这些数据就成为一个关键考虑因素。在统计学中，处理分类数据的一个常见策略是使用虚拟变量——为每个类别创建一个新的 **指示** 变量——使得每个虚拟变量都是二元的。在聚类时，这可能会导致复杂化，因为如果你有许多不同的类别，你会为每个分类变量添加许多不同的维度，结果通常无法正确反映你正在寻找的分组类型。

为了处理这种情况，有两种相关的方法使处理分类数据更加自然。k-modes 是一种聚类算法，它使用聚类的众数而不是均值，但其他方面与 k-means 算法完全一样。就像均值是连续变量的典型/中心值的良好度量一样，“众数”或最常出现的类别是分类变量的典型值。K-modes 算法是分类数据的绝佳选择。

k-prototypes 聚类允许你处理分类变量和连续变量混合的情况。它不像 k-means 或 k-modes 那样为每个聚类定义一个质心，而是选择一个数据点作为原型，并将其用作聚类的质心，使用与 k-means 或 k-modes 相同的过程更新为更接近分配给该聚类的所有数据点中心的新数据点。

对于 Python 实现，你将使用 **kmodes** 包。确保你安装了该包，可以使用 **pip** 命令完成：

```python
!pip install kmodes
```

该包包含 **kmodes** 和 **Kprototypes** 技术，可以使用与 Kmeans 技术相同的语法来调用。例如，可以使用以下命令导入 **Kprototypes** 并创建其实例：

```python
from kmodes.kprototypes import KPrototypes
kp = KPrototypes(n_clusters=N, random_state=seed_value)
```

其中**N**是聚类的数量，**seed_value**是**random_state**，用于确保结果的可复现性。然后，可以使用如下命令在任何数据集上拟合模型：

```
kp.fit(dataset)
```

其中**dataset**包含您希望聚类的数据。请注意，其语法与Kmeans包一致，**fit_predict**和**predict**方法的使用方式也相同。类似的语法也适用于Kmodes技术。

## 练习 4.05：使用K-原型方法对数据进行聚类

在本练习中，您将重新审视在*活动 3.01，银行客户细分用于贷款活动*中遇到的Therabank客户细分问题。业务目标是让更多客户选择个人贷款，以提高银行投资组合的盈利能力。创建客户细分将帮助银行识别客户类型，并在个人贷款产品的营销活动中调整其信息传递。提供的数据集包含客户数据，包括人口统计信息、一些财务信息以及这些客户对先前活动的响应情况。

> **注意**

练习文件**Bank_Personal_Loan_Modelling-2.csv**可在此处找到：[https://packt.link/b0J5j](https://packt.link/b0J5j)。

对业务而言，一个重要的特征是客户的教育水平，需要将其纳入细分中。数据中的值为**Primary**、**Secondary**和**Tertiary**。由于这是一个分类特征，K-means不是合适的方法。您需要通过对包含分类变量（**education**）和连续变量（**income**）的混合数据应用**k-prototype**聚类来创建客户细分。

您可以继续使用与之前练习相同的Jupyter笔记本，或者随意使用一个新的。执行以下步骤。

> **注意**

如果所有变量都是分类变量，我们将使用**k-modes**而不是**k-prototypes**聚类。代码将是相同的，只是所有对**kprototypes**的引用都将更改为**kmodes**。您将在下一个活动中使用**kmodes**。

1. 导入pandas并将文件**Bank_Personal_Loan_Modelling-2.csv**中的数据读入名为**bank0**的pandas DataFrame：

```
import pandas as pd
bank0 = pd.read_csv("Bank_Personal_Loan_Modelling-2.csv")
bank0.head()
```

> **注意**

确保将CSV文件放在运行Jupyter Notebook的同一目录中。如果不是，请确保更改路径（加粗部分）以匹配您存储文件的位置。

输出应为：

| | ID | Age | Experience | Income | ZIP Code | Family | CCAvg | Education | Mortgage | Personal Loan | Securities Account | CD Account | Online | CreditCard |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 25 | 1 | 49 | 91107 | 4 | 1.6 | Primary | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 2 | 45 | 19 | 34 | 90089 | 3 | 1.5 | Primary | 0 | 0 | 1 | 0 | 0 | 0 |
| 2 | 3 | 39 | 15 | 11 | 94720 | 1 | 1.0 | Primary | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 4 | 35 | 9 | 100 | 94112 | 1 | 2.7 | Secondary | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 5 | 35 | 8 | 45 | 91330 | 4 | 1.0 | Secondary | 0 | 0 | 0 | 0 | 0 | 1 |

图 4.15：DataFrame的前五行

2. 标准化**Income**列：

```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()

bank_scaled = bank0.copy()
bank_scaled['Income'] = scaler.fit_transform(bank0[['Income']])
```

3. 从**kmodes**模块导入**KPrototypes**。使用三个聚类执行**k-prototypes**聚类，指定**education**列（在列索引1处）为**categorical**，并将聚类结果保存为名为**cluster**的新列。指定**random_state**为**42**以保持一致性。

```
from kmodes.kprototypes import KPrototypes
cluster_cols = ['Income', 'Education']

kp = KPrototypes(n_clusters=3, random_state=42)

bank_scaled['Cluster'] = kp.fit_predict(bank_scaled[cluster_cols], categorical=[1])
```

4. 为了理解获得的聚类，使用以下代码获取每个聚类中不同教育水平的比例。

```
res = bank_scaled.groupby('Cluster')['Education'].value_counts(normalize=True)

res.unstack().plot.barh(figsize=[9, 6], color=['black', 'lightgray', 'dimgray'])
plt.show()
```

> **注意**

属性**color**（加粗部分）的值**black**、**lightgray**和**dimgray**用于生成灰度图。您可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图表。您也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

您应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_233_0.png)

图 4.16：每个聚类中不同教育水平客户的比例

> **注意**

您可能会在图表中得到不同的聚类顺序。不过，比例应该是相同的。这是因为您获得的聚类是相同的。聚类编号的顺序，换句话说，哪个聚类成为**Cluster 0**，受到我们无法通过设置种子来控制的随机化影响。因此，虽然分配给聚类的数字可能不同，但最终的分组及其各自的属性不会改变。

您可以在*图 4.16*中看到，**聚类2**以受过初等教育的客户为主。在**聚类1**中，受过初等教育的客户数量大致等于受过中等和高等教育的客户数量之和。在**聚类0**中，受过高等教育（中等或高等教育）的客户数量显著超过受过初等教育的客户。

> **注意**

我们使用这种可视化教育数据的方法，而不是通常的散点图，是因为分类数据增加了维度。如果我们使用降维来可视化数据，我们将无法可视化聚类如何捕捉不同的教育水平。

通过这个练习，您已经成功地使用**k-prototypes**聚类根据收入和教育水平对人员进行了细分。视觉分析提供了对聚类性质的洞察。视觉分析很好，但带有很大的主观性，在处理高维数据时并不总是好主意。拥有用于评估聚类的量化指标总是好的。让我们在下一节讨论一些方法。

## 评估聚类

到目前为止，我们已经看到了执行聚类的各种方法，每种方法都有其优点。对于相同的任务，我们看到这些方法提供了不同的结果。其中哪一个更好？在回答这个问题之前，我们需要能够评估聚类结果的好坏。只有这样，我们才能比较不同的细分方法。因此，我们需要有评估聚类质量的方法。

聚类评估方法的另一个动机是重申聚类是更大细分练习的一部分，其中聚类是关键部分，但远非全部。回顾上一章的讨论，在细分练习中，业务通常是细分的最终消费者并对其采取行动。因此，细分也需要对业务有意义并且可操作。这就是为什么我们也需要能够从业务角度评估聚类。我们在上一章讨论了这个方面，并陈述了相关的考虑因素。让我们进一步讨论聚类的技术评估。

一种有原则、客观的评估聚类的方法至关重要。主观方法，如视觉检查，总是可以使用的，但我们承认它们有严重的局限性。用于聚类评估的定量方法消除了主观性，并具有实现一定程度自动化的额外优势。其中一个指标是**轮廓分数** - 一个强大的客观方法，可用于更难以可视化的数据。我们将在下一节中了解更多关于此的内容。

## 轮廓系数

请注意，轮廓系数是衡量聚类效果的一个通用指标，因此它不仅可以用于比较两种不同类型的模型，还可以用于选择超参数，例如聚类数量或均值漂移聚类中计算带宽的分位数选择。

评估聚类的一种自然方式如下：如果聚类分离良好，那么聚类中的任何点都应该比来自另一个聚类的点更接近同一聚类中的大多数点。

这种直觉通过轮廓系数进行了量化。轮廓系数是衡量聚类效果的一个正式指标。分数越高，聚类效果越好。该分数为每个数据点单独计算，并取平均值作为模型整体拟合数据集效果的度量。

让我们更好地理解这个分数。分数有两个主要组成部分。第一个组成部分衡量数据点与其被分配到的聚类的拟合程度。这被定义为该数据点与同一聚类中所有其他成员之间的平均距离。第二个组成部分衡量数据点与下一个最近聚类的拟合程度。它的计算方式相同，通过测量数据点与分配到下一个最近聚类的所有数据点之间的平均距离来计算。这两个数字之间的差值可以作为衡量数据点与其被分配到的聚类相对于另一个聚类的拟合程度的指标。因此，当对所有数据点进行计算时，它是衡量每个数据点与其被分配到的特定聚类的拟合程度的指标。

更正式地说，给定数据点 $x_i$，其中 $a_{x_i}$ 是该数据点与同一聚类中所有其他数据点之间的平均距离，$b_{x_i}$ 是数据点 $x_i$ 与下一个最近聚类中的数据点之间的平均距离，**轮廓系数**定义如下：

$$s(x_i) = \frac{b_{x_i} - a_{x_i}}{\max(a_{x_i}, b_{x_i})}$$

图 4.17：计算数据点轮廓系数的公式

请注意，由于我们除以 $a_{x_i}$ 和 $b_{x_i}$ 的最大值，最终得到一个介于 $-1$ 和 $1$ 之间的数字。负分意味着该数据点实际上平均更接近另一个聚类，而高正分意味着它更符合其被分配到的聚类。接近 $0$ 的值意味着样本接近两个聚类。因此，当我们对所有数据点取平均分数时，我们仍然会得到一个介于 $-1$ 和 $1$ 之间的数字，其中越接近 1 表示拟合效果越好。

Python 中的轮廓系数使用 scikit-learn 中的 **silhouette_score** 工具计算，其计算方式与 *图 4.17* 中描述的完全一致。要计算轮廓系数，你需要数据和分配的聚类。你可以导入 **silhouette_score** 工具，并使用以下命令计算分数：

```python
from sklearn.metrics import silhouette_score
silhouette_avg = silhouette_score(data, cluster_assignments)
```

其中 **data** 包含你聚类的数据，**cluster_assignments** 是分配给各行的聚类。

请注意，轮廓系数是衡量聚类效果的一个通用指标，因此它可以用于为数据集选择最佳聚类数量。我们也可以使用该指标来比较不同算法的聚类，这个想法我们将在本章后面探讨。让我们继续，使用轮廓系数来选择聚类数量。

## 练习 4.06：使用轮廓系数选择最佳聚类数量

在本练习中，你将继续处理商场客户细分案例。练习的目标是使用统计方法（即轮廓系数）来确定正确的聚类数量。你将使用不同的聚类数量对商场客户执行 k-means 聚类，并使用轮廓系数来确定要使用的最佳聚类数量。你需要继续使用迄今为止用于练习的 Jupyter notebook。

1.  在 *练习 4.02，基于视觉检查选择聚类数量* 中创建的缩放后的商场客户数据集（**mall_scaled**）上，使用特征 '**Income**' 和 '**Spend_score**' 拟合一个 **KMeans** 模型，指定 **3** 个聚类。使用模型的 **fit_predict** 方法提取每个点的分配聚类，如下代码所示：

```python
cluster_cols = ['Income', 'Spend_score']
X = mall_scaled[cluster_cols]

model = KMeans(n_clusters=3, random_state=42)
cluster_assignments = model.fit_predict(X)
```

2.  从 **sklearn** 导入 **silhouette_score** 方法，并使用以下代码计算当前三个聚类分配的平均轮廓系数：

```python
from sklearn.metrics import silhouette_score
silhouette_avg = silhouette_score(X, cluster_assignments)
print(silhouette_avg)
```

你应该得到值 **0.467**。请注意，这个数字本身并不直观，可能意义不大，但作为相对度量很有用，我们将在下一步中看到。

3.  现在你知道如何计算轮廓系数了，你可以循环遍历不同的 **K** 值（2-10）来计算分数，如下所示：

```python
silhouette_scores = []

for K in range(2, 11):
    model = KMeans(n_clusters=K, random_state=42)
    cluster_assignments = model.fit_predict(X)
    silhouette_avg = silhouette_score(X, cluster_assignments)
    silhouette_scores.append(silhouette_avg)
```

4.  绘制不同 **K** 值的轮廓系数折线图。然后从图中识别出最佳的 **K** 值。

```python
plt.figure(figsize=[7,5])
plt.plot(range(2,11), silhouette_scores, color='gray')
plt.xlabel("Number of clusters: K")
plt.ylabel('Avg. Silhouette Score')
plt.show()
```

> **注意**
属性 **color**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[https://packt.link/ZC4An](https://packt.link/ZC4An)。

你的图表将如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_238_0.png)

**图 4.18：** 平均轮廓系数与 K 的关系。K=5 具有最佳值。

从前面的图表中，你可以推断出 **K=5** 具有最佳的 **轮廓系数**，因此是最佳的聚类数量。

在本练习中，你使用了 **轮廓系数** 来选择最佳的聚类数量。这是你看到并应用的第三种选择聚类数量的方法。

> **注意**
对于许多数据集，特别是高维数据集，选择最佳聚类的三种方法可能不一致，其中视觉检查方法可能不可靠。在这种情况下，请结合 **轮廓系数** 和 **肘部法则** 以及你的业务理解/业务团队的输入来选择正确的聚类数量。

## 训练集和测试集划分

到目前为止讨论的方法都是围绕检查聚类分离程度的，无论是通过视觉还是通过数字。聚类质量的另一个重要方面是它们对新数据的泛化能力。机器学习中一个相当常见的问题是过拟合问题。**过拟合** 是指机器学习模型过于拟合用于创建它的数据，以至于无法泛化到新数据。这个问题通常在监督学习中更受关注，因为监督学习中有一个标签，期望算法给出正确的结果。

然而，当你试图选择最适合数据的最佳聚类技术或超参数时，它也可能成为聚类中的一个问题。其中一个问题是仅仅通过偶然获得好结果。因为我们尝试了许多参数和算法的组合，有可能某组参数之所以胜出，仅仅是因为它在训练数据上的一些特殊性。同样的参数组合在模型未见过的类似数据集上可能效果不佳。我们希望模型能够很好地泛化，并在新数据上同样好地识别聚类。因此，最佳实践是使用称为**测试集**的数据保留部分来评估模型。*图4.19*展示了此过程采用的步骤。首先对数据集进行打乱，使行不再保持原有顺序，从而数据中用于排序行的任何潜在逻辑不再适用。这确保了在下一步将部分记录分配到训练集和测试集时，分配是随机进行的。这种随机抽样有助于使每个集合都能代表整个数据集。这很有用，因为如果你构建的任何模型在测试集（模型从未见过的数据）上也表现良好，那么你可以确信该模型也能很好地泛化到其他未见过的数据。

在进行任何聚类之前，数据会被划分为**训练集**和**测试集**。然后使用训练集拟合模型，这意味着质心是基于在该部分数据上运行**k-means**算法来定义的。接着，根据这些质心将测试数据分配到簇中，并根据测试数据的拟合程度来评估模型。由于模型未使用测试集进行训练，这就像模型遇到了新数据，你可以看到你的模型对这种新数据的泛化能力如何，而这才是最重要的。

对于训练-测试划分的Python实现，我们将使用scikit-learn中的**train_test_split**函数。该函数使用简单，可以从提供的任何数据集中返回训练集和测试集。你首先使用以下命令从scikit-learn导入该工具：

```
from sklearn.model_selection import train_test_split
```

接下来，通过向函数提供要划分的数据集、进入训练集的数据比例以及用于结果一致性的**random_state**来执行函数，如下所示：

```
data_train, data_test = train_test_split(data, train_size=0.8, random_state=seed_value)
```

在上面的示例中，80%的数据点被分配到训练集，20%被分配到测试集。该函数返回两个数据集，分别对应训练数据集和测试数据集。然后，训练和测试数据集将可供你继续建模过程。现在让我们看看训练-测试划分的实际应用，并用它来评估聚类性能。

## 练习4.07：使用训练-测试划分评估聚类性能

在本练习中，你将使用**训练-测试划分**方法来评估聚类的性能。本练习的目标是确保从商场客户中获得可靠且稳健的客户细分。你需要首先将数据划分为训练集和测试集。然后，你将使用次优数量的簇来拟合一个**K-means**模型。如果聚类效果良好，**轮廓系数**在训练数据和测试数据之间应保持一致。请继续使用迄今为止用于所有先前练习的同一个Jupyter笔记本。

> **注意**
数据缩放需要在**训练-测试划分**之后进行。在划分之前进行缩放会导致测试集的数据在计算均值和标准差时泄露。之后，当我们对测试数据应用模型时，它实际上并非“未见过的”。这是“数据泄露”的一个例子，应仔细避免。

1. 从**sklearn**导入**train_test_split**函数，并对商场客户数据执行划分。指定**训练集比例**为**0.75**，**random_state**为**42**。打印结果数据集的形状。

```
from sklearn.model_selection import train_test_split
df_train, df_test = train_test_split(mall0, train_size=0.75, random_state=42)
```

指定**训练集比例**为**0.75**会将75%的记录分配到训练集，其余分配到测试集。使用**random_state**可确保结果可重现。

```
print(df_train.shape)
print(df_test.shape)
```

形状将打印如下：

```
(150, 5)
(50, 5)
```

2. 在**训练数据**上拟合一个具有**6个簇**的**Kmeans**模型。计算平均**轮廓系数**。忽略此步骤可能产生的任何警告。

```
model = KMeans(n_clusters=6, random_state=42)
df_train['Cluster'] = model.fit_predict(df_train[cluster_cols])
silhouette_avg = silhouette_score(df_train[cluster_cols], df_train['Cluster'])
print(silhouette_avg)
```

分数应为**0.545**。接下来，找出模型应用于测试集时的分数。

3. 使用模型的**predict**方法，预测测试数据的簇。然后，使用以下代码计算测试数据的平均**轮廓系数**。忽略代码可能产生的任何警告。

```
df_test['Cluster'] = model.predict(df_test[cluster_cols])
silhouette_avg = silhouette_score(df_test[cluster_cols], df_test['Cluster'])
print(silhouette_avg)
```

**轮廓系数**为**0.495**，相比训练集的**0.545**有大幅下降。要理解这种下降的原因，你需要可视化测试数据上的聚类。

4. 使用散点图可视化测试数据上的预测簇，标记不同的簇。

```
for clust in range(df_test.Cluster.nunique()):
    temp = df_test[df_test.Cluster == clust]
    plt.scatter(temp.Income, temp.Spend_score, marker=markers[clust], color='gray')
plt.xlabel("Income")
plt.ylabel("Spend_score")
plt.show()
```

> **注意**
属性**color**（加粗）的值**gray**用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图的代码和彩色输出：http://packt.link/NOjgT。

你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_243_0.png)

你从图表中得到了什么信息？首先，右上角的簇似乎不是一个好的簇。有两个点远离簇的密集部分。这不是一个紧密的簇。其次，右下角的簇只包含两个点，这两个点都非常靠近另一个簇。这个簇应该与相邻的簇合并。

在本练习中，你看到如果你的聚类不是最优的，并且过于拟合训练数据，那么聚类在未见过的数据上泛化效果不佳。使用**训练-测试划分**方法可以非常有效地衡量在未见过数据上的性能。

## 活动4.02：评估客户数据上的聚类

你是一家大型跨国酒精饮料公司市场部的数据科学经理。在过去一年中，市场团队发起了**32**项旨在提高销售额的举措。你的团队获得了数据，这些数据告诉你哪些客户最近对**32**项营销举措中的哪些做出了响应（这些数据存在于`customer_offers.csv`文件中）。业务目标是通过精准定位来改进未来的营销活动，以便为倾向于对类似优惠做出响应的群体提供定制化优惠。解决方案是基于客户对过去举措的响应来构建客户细分。

在本活动中，你将采用一种全面的聚类方法，尝试多种聚类技术。此外，你将采用统计方法进行聚类评估，以确保你的结果可靠且稳健。使用聚类评估技术，你还将根据需要调整聚类算法的超参数。请在一个新的Jupyter笔记本中开始本活动。

> **注意**
`customer_offers.csv`可在此处找到：[https://packt.link/nYpaw](https://packt.link/nYpaw)。

执行以下步骤来完成此活动：

1.  导入用于数据处理、聚类和可视化所需的库。将 `customer_offers.csv` 中的数据导入 pandas DataFrame。

2.  打印 DataFrame 的前五行，其应如下表所示。

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | ... | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | ... | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |

图 4.21：customer_offers 数据的前五条记录

3.  使用 scikit-learn 中的 `train_test_split` 方法将数据集划分为训练集和测试集。为保持一致性，将 `random_state` 指定为 100。

4.  对数据执行 k-means 聚类。通过在训练数据上使用轮廓系数方法，绘制从 2 到 10 不同聚类数量的得分图，来确定最佳聚类数。轮廓系数图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_245_0.png)

图 4.22：不同聚类数量的轮廓系数

5.  使用上一步找到的 **k** 值执行 K-means 聚类。打印测试集上的 **轮廓系数**。

6.  对数据执行 **均值漂移** 聚类，使用 **estimate_bandwidth** 方法，分位数值设为 **0.1** 来估计带宽。打印模型在测试集上的轮廓系数。

7.  对数据执行 k-modes 聚类。通过在训练数据上使用轮廓系数方法，绘制从 **3** 到 **10** 不同聚类数量的得分图，来确定最佳聚类数。你应该得到以下输出。

![](img/389bbabc92eedb1411d3fb01f85446d7_246_0.png)

8.  使用上一步找到的 **K** 值，对数据执行 K-modes 聚类。打印测试集上的 **轮廓系数**。

9.  这三种技术中，哪一种给出了最佳结果？你最终将采用多少个聚类？

> **注意**
> 此活动的解决方案可通过[此链接](this link)找到。

## 业务在聚类评估中的作用

至此，我们理解了聚类需要对业务合理且可操作。基于机器学习的方法识别数据中自然存在的聚类。我们也知道这个过程存在一定的主观性，确定正确的聚类数量并非易事。即使算法正确识别了数据中真实的、自然的聚类，它们也可能不可行。统计指标可能建议 20 个最佳聚类，但业务可能只能对四个聚类采取行动。

考虑另一种情况，聚类活动输出了两个具有特定性质的聚类。业务可能会对这些聚类的有效性提出强烈观点。例如，业务可能断言，凭借对自身业务和客户的深入了解，他们期望至少有四个具有特定行为的明显聚类。或者在不同的场景中，他们可能不同意你用于聚类的至少一个特征。又或者他们坚信某个特定特征在所有特征中应获得更高的权重。

所有这些情况都表明，业务输入可能导致你的聚类发生重大变化。对聚类过程以及由此产生的细分市场进行业务审查是必要的。业务不仅在细分过程中扮演着重要的“人在回路中”的角色，还提供了不可或缺的输入，使你的细分市场对组织更有用并创造业务影响。

## 总结

基于机器学习的聚类技术非常出色，因为它们有助于加速细分过程，并能发现可能被高度熟练的分析师忽略的数据模式。几十年来，已经开发了多种聚类技术，每种都有其优点和缺点。作为营销领域的数据科学从业者，了解不同的技术将使你在实践中更加高效。然而，面对技术和超参数的多种选择，能够客观地比较技术结果非常重要。这反过来又要求你量化聚类过程产生的聚类质量。

在本章中，你学习了选择聚类数量的各种方法，包括基于判断的方法（如目视检查聚类重叠和使用误差平方和/惯性确定肘部）和客观方法（如评估轮廓系数）。这些方法各有优缺点——度量越抽象、越量化，你就越难理解为什么某个聚类似乎失败或成功。然而，正如我们所看到的，做出判断通常很困难，尤其是在复杂数据的情况下，这正是可量化方法，特别是轮廓系数，往往大放异彩的地方。在实践中，有时一个度量无法给出明确答案，而另一个却可以；这正是你需要在工具包中拥有多种工具的原因。

除了学习评估聚类的新方法外，我们还学习了新的聚类方法，例如均值漂移算法、k-modes 和 k-prototypes 算法。最后，我们学习了评估模型的基本概念之一，这在我们前进的过程中将非常重要：使用测试集。通过将数据分为训练集和测试集，我们将测试集视为开发模型时没有的新数据。这使我们能够看到模型在新数据上的表现如何。当我们进入监督学习的示例时，这个概念变得更加重要。

在下一章中，我们将学习使用回归（一种监督学习）来预测连续结果，例如收入。

# 5

## 使用线性回归预测客户收入

### 概述

在本章中，你将学习如何解决需要预测数量的业务问题。你将学习回归，一种预测连续结果的监督学习方法。你将探索线性回归，一种简单而强大的技术，是行业预测建模的主力。然后你将学习如何在建模过程中实施一些关键步骤——特征工程和数据清理。之后，你将实施你的线性回归模型，最后解释结果以获得业务洞察。

## 引言

Azra 是一家大型高端快时尚零售商，在全球各地都有业务，已批准其在特定国家最新营销活动的预算。营销团队现在正寻求将预算分配给每个营销渠道，但他们有许多问题：

- 他们应该在电子邮件上花多少钱？阅读率低，但转化质量高。
- 社交媒体呢？它似乎总体上是一个有效的渠道。
- 他们应该做任何线下促销吗？如果是，到什么程度？
- 付费搜索作为一个渠道怎么样？

公司明白每个渠道提供不同的 **投资回报率 (ROI)** ——也就是说，有些渠道比其他渠道更有效。然而，所有渠道都应该被考虑。自然，不同的分配方式会带来不同的结果。在一个具有高 ROI 的渠道上投入极低的资金是错失潜力，而在一个 ROI 极低的渠道上投入大量资金则是浪费资源。当然，这项任务并非易事。如果公司能很好地理解在各种渠道上的支出如何影响销售，那将大有帮助。更具体地说，如果公司能够从数学上建模各种渠道对销售的影响，或者换句话说，建模渠道支出与销售之间的关系，他们就可以预测任何分配下的销售，并相应地选择合适的水平。值得庆幸的是，机器学习再次向我们伸出援手——基于机器学习的销售预测方法将解决这个问题。

在前两章中，你使用机器学习从数据中发现实体的自然分组；这是通过手动计算难以完成的。你在前面的章节中使用了无监督学习。也就是说，你没有任何预定义的目标标签/数量需要预测。你只是观察数据中的隐藏结构，并使用它们来分组数据点。你没有 *真实标签* 来 *监督* 机器的学习——没有 *真实细分* 的概念。例如，当你在 *第 3 章，无监督学习与客户细分* 和 *第 4 章，评估和选择最佳细分方法* 中创建商场客户的细分时，你事先并没有得到细分结果。你没有这些细分的真实标签来验证其正确性。

现在，你将探索另一种机器学习风格——**监督学习**。与之相反，监督学习拥有可以利用的历史数据以及可供机器学习的示例。在监督学习中，你训练机器执行特定任务——从历史数据中学习以进行预测。你可以预测数量——收入、股价、房价、信用额度、产品评级等。或者你可以预测类别/分类——点击广告、客户流失（客户不再访问网站）、产品购买、打开促销推送通知、首选流量渠道等。利用客户的交易历史数据，你可以使用监督学习让机器学习如何根据过去的活动预测客户未来带来的收入。这正是你在本章中将要做的事情，帮助跨国电商连锁企业 Azra 评估客户的潜在收入。这反过来将帮助 Azra 识别高价值客户，并为他们定义差异化的营销体验。在本章中，你将探索并应用线性回归——一种监督式机器学习方法，用于预测数量，并理解其在营销决策中的效用。

你将处理多个业务问题。你将使用线性回归帮助公司理解各渠道广告支出如何影响收入。这种理解将有助于公司进行渠道预算分配，并最大化其营销投资回报率（ROI）。你还将帮助零售连锁店识别并定位高价值客户。为此，你将使用回归分析客户的购买历史，以预测其未来收入。

现在，让我们从接下来的部分开始，研究什么是回归问题。

## 回归问题

数量的预测是营销中一项反复出现的任务。例如，根据分配给品牌产品的可见度（展示次数）支出来预测该品牌的销售量。另一个例子可能是根据电视广告活动的支出来预测销售额。根据客户属性预测客户的生命周期价值（客户在特定时期内带来的总收入）是另一个常见需求。所有这些情况都可以表述为**回归问题**。

> **注意**

一个常见的误解是回归是一种特定的算法/技术。回归是一个更广泛的术语，指的是一类问题。许多人将回归等同于线性回归，而线性回归只是可用于解决回归问题的众多技术之一。

回归指的是预测值为数量的一类问题。有各种回归技术可供选择，从简单且易于解释的（例如，简单线性回归）到极其复杂的黑盒方法（实际上无法理解模型如何做出预测；例如，深度神经网络或集成方法如梯度提升）。由于回归是一种监督学习表述，它依赖于历史数据来对新数据进行预测。它从历史数据中学习模式，以便对新数据进行预测。回归技术发展出的理解可以以数学形式表达，这就是我们所说的**模型**。

> **注意**

将模型的概念与建模技术区分开来很重要。我们可能在数据集上使用某种算法或技术。其结果，即对数据中不同变量与结果之间模式或关系的理解，被称为**模型**。

我们可以将模型视为用数学方式描述**目标/结果/因变量**与**预测变量/特征/自变量**之间关系的方法。让我们更好地理解这些术语。**因变量**是你试图预测的变量。例如，如果你想根据社交媒体营销支出来预测收入，那么收入就是目标/因变量。用于预测收入的变量——社交媒体支出，就是预测变量/自变量。

因变量和自变量之间可能存在不同类型的关系。实际上，在实践中，你可能会遇到各种各样的关系。*图 5.1* 展示了你可能在数据中遇到的几种关系类型。

![](img/389bbabc92eedb1411d3fb01f85446d7_254_0.png)

上图中的前两个图显示了线性关系，其中因变量（在纵轴上）与自变量（在横轴上）以简单的线性方式相关——图上的一条线可以很好地描述这种关系。第三个图显示了一种更复杂的非线性关系，其中曲线能更好地捕捉这种关系。

以社交媒体支出为例，考虑 *图 5.2* 中的数据，其中绘制了一些假设数据，表示**收入**与**支出**之间的关系——图上的每个点代表过去的某个时间段，其中获得了与社交媒体支出相对应的特定收入。

![](img/389bbabc92eedb1411d3fb01f85446d7_254_1.png)

如果你用数学方式描述上述关系，你可以做以下事情：

-   预测任何社交媒体支出水平下的收入。
-   计算达到所需收入所需的社交媒体支出。

这对营销团队来说可能非常有用。你认为哪种关系最能描述观察到的数据？这里你可以有多种方法，因此需要做出决定。看看 *图 5.3*，其中可视化了三种可能的描述数据的关系选择。我们中的一些人可能更喜欢简单的直线（*a*），认为它足以拟合数据，而另一些人可能更喜欢由 *c* 表示的复杂曲线。有些人可能更喜欢 *b*，因为它在 *a* 和 *c* 之间取得了一定的平衡。这三种都是建模关系的有效选择。

![](img/389bbabc92eedb1411d3fb01f85446d7_255_0.png)

图 5.3：建模关系的选择

在本章中，你将专注于简单的线性模型（*a*），即使用直线来描述关系。这种使用直线描述目标/结果与预测变量之间关系的方法称为**线性回归**。或者换句话说，在线性回归中，你通过将目标与预测变量之间的关系建模为一条直线，来从预测变量预测目标。

> **注意**

你将在 *第 6 章，评估回归模型的更多工具和技术* 中学习如何建模非线性关系。

线性回归模型的数学形式很简单。对于单个预测变量/自变量，模型可以用一个简单的方程描述，如下所示：

```
Y = b₀ + b₁ · X₁
```

这里，**Y** 是因变量的预测值，**X₁** 代表自变量。让我们看看 *图 5.4* 来理解这个方程，并快速回顾一些基本的坐标几何知识。**b₀** 是截距（直线与 y 轴相交的地方）——当自变量为 **0** 时的预测结果。**b₁** 是直线的斜率，它捕捉了自变量每变化一个单位时，因变量值增加的急剧程度。**b₁** 也称为自变量的**系数**。对于多个自变量，几何解释会变得复杂。我们将在后面的章节 *执行和解释线性回归* 中再次讨论这一点。

![](img/389bbabc92eedb1411d3fb01f85446d7_256_0.png)

## 220 | 使用线性回归预测客户收入

线性回归这种看似简单的方法极其强大。它也相当流行，通常被认为是行业中数量预测建模的主力。其流行的一些原因如下：

-   即使非技术利益相关者（业务团队）也易于解释
-   数学上简单
-   执行速度快

我们将在本章中不断探讨其好处，并亲自发现这种方法有多有用。现在，让我们首先熟悉回归的概念，并使用 scikit-learn 构建我们的线性回归模型，这个包使得仅用几行代码就能进行预测建模。

你将使用 scikit-learn 中的 **LinearRegression** 模型，它具有极其简单的语法。语法类似于你在 *第 3 章，无监督学习和客户细分* 和 *第 4 章，评估和选择最佳细分方法* 中用于聚类技术的 **fit** 和 **predict** 方法。首先，你需要使用以下代码导入并创建 **LinearRegression** 类的实例：

```
from sklearn.linear_model import LinearRegression
lr = LinearRegression()
```

然后，你只需使用 **fit** 方法，向其提供因变量和自变量：

```
lr.fit(independent_variable, dependent_variable)
```

这应该会*拟合*模型。要进行预测，只需像聚类时那样使用 **predict** 方法。这就是在 Python 中训练线性回归模型所需的全部步骤。

让我们继续，在以下练习中训练我们的第一个线性回归模型，以帮助一家**快速消费品（FMCG）**巨头预测销售额。

## 练习 5.01：使用线性回归从广告支出预测销售额

HINA Inc. 是一家大型快速消费品公司，正在精简其营销预算。这涉及盘点其所有营销策略。这反过来又意味着重新评估其在各种营销渠道上现有支出的有效性。作为营销分析师，你需要弄清楚在电视广告活动上花钱是否会导致销售额的直接增长。换句话说，你需要找出电视广告支出和销售数字之间是否存在线性关系。线性回归似乎非常适合这项工作，因为它将关系建模为一条直线。你将获得近4年的历史广告数据——每周的销售额和各渠道的支出。使用线性回归，你将建立一个基于电视频道支出预测销售额的模型，并研究所得出的关系。

> **注意：**

本练习的数据集**advertising.csv**可在[https://packt.link/CsvBU](https://packt.link/CsvBU)找到。

1.  导入用于绘图和数据操作的相关库，将**advertising.csv**数据集加载到**pandas** DataFrame中，并使用以下代码打印前五条记录：

```
import numpy as np, pandas as pd
import matplotlib.pyplot as plt, seaborn as sns
advertising = pd.read_csv("advertising.csv")
advertising.head()
```

> **注意**

请确保根据CSV文件在你系统上的位置更改路径（高亮部分）。如果你在存储CSV文件的同一目录中运行Jupyter notebook，你可以直接运行上述代码而无需任何修改。

数据集应打印如下：

| | TV | Radio | Newspaper | Sales |
|---|---|---|---|---|
| 0 | 230.1 | 37.8 | 69.2 | 22.1 |
| 1 | 44.5 | 39.3 | 45.1 | 10.4 |
| 2 | 17.2 | 45.9 | 69.3 | 12.0 |
| 3 | 151.5 | 41.3 | 58.5 | 16.5 |
| 4 | 180.8 | 10.8 | 58.4 | 17.9 |

**图5.5：** 广告数据集的前五条记录

2.  使用以下代码通过散点图可视化**TV**和**Sales**之间的关联：

```
plt.scatter(advertising.TV, advertising.Sales, marker="+", color='gray')
plt.xlabel("TV")
plt.ylabel("Sales")
plt.show()
```

> **注意**

在*步骤2和6*中，属性**color**（加粗）的值**gray**用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获得彩色图。你也可以参考以下文档获取彩色绘图的代码和彩色输出：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_259_0.png)

从上图可以看出，**TV**支出与**Sales**之间存在明显的密切关联——销售额似乎随着电视支出的增加而增加。让我们使用**Sales**来构建线性回归模型。

3.  使用以下代码从**sklearn**导入**LinearRegression**并创建**LinearRegression**的实例：

```
from sklearn.linear_model import LinearRegression
lr = LinearRegression()
```

4.  使用**LinearRegression**的**fit**方法，提供**TV**列作为特征，**Sales**作为结果，拟合线性回归模型：

```
lr.fit(advertising[['TV']], advertising[['Sales']])
```

5.  使用模型的**predict**方法，创建一个包含模型预测结果的**sales_pred**变量：

```
sales_pred = lr.predict(advertising[['TV']])
```

6.  将预测的销售额作为一条线绘制在**Sales**与**TV**的散点图上（使用简单的线图）。这将帮助你评估这条线对数据的拟合程度，以及它是否确实是这种关系的良好表示：

```
plt.plot(advertising.TV, sales_pred, "k--")
plt.scatter(advertising.TV, advertising.Sales, marker='+', color='gray')
plt.xlabel("TV")
plt.ylabel('Sales')
plt.show()
```

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_261_0.png)

图5.7：拟合在数据上的回归线

如你所见，回归线在描述销售额与电视广告支出之间的关系方面做得相当不错。从这条线可以看出，销售额随着电视广告支出的增加而显著增长，并且电视广告可以成为预期销售额的一个不错的预测指标。这告诉HINA公司，这是一个非常适合进行营销投资的渠道。

在这个练习中，你构建了一个快速简单的线性回归模型来模拟销售额与电视支出之间的关系。你使用的数据集很方便，可以直接构建模型。我们没有讨论模型的任何工作原理，这将在本章中详细讨论。

> **注意**

本练习旨在让你熟悉**sklearn**包和**LinearRegression**方法。预测建模的整个过程涉及许多细微差别和步骤，我们稍后将进行讨论。

营销中的许多问题都与预测连续结果有关。因此，回归在营销中有许多不同的用例。预测客户在未来一年的支出以评估客户价值是一个例子。预测下个月单个商店或连锁店所有商店的销售额是另一个例子。事实上，能够使用机器学习预测数量是营销领域的数据科学专业人员必须具备的最有用的技能之一。然而，在通过线性回归执行数学建模之前，你需要在通用的预测建模流程中执行一些其他关键步骤。

让我们从转换数据和创建对预测你的结果有用的特征/变量开始。你将在下一节中学习如何做到这一点。

## 回归的特征工程

**原始数据**是指你从数据源获取的数据——未经你任何操作。很少有原始数据集可以直接用于建模活动。通常，你需要对数据执行多次操作，而这个过程被称为**特征工程**。简单来说，**特征工程**是将数据转换为可用于预测的特征的过程。特征工程可能有多种动机：

-   创建能够捕捉对感兴趣结果重要的方面的特征（例如，创建平均订单价值，这可能比使用订单数量和总收入更能预测客户收入）
-   使用你的领域知识（例如，标记某些高价值指标以预测客户收入）
-   将变量聚合到所需的级别（例如，创建客户级别的特征以预测客户收入）

这个过程既需要数据专业知识，也需要领域知识——你需要知道如何处理你拥有的数据，以及了解什么可能对你感兴趣的结果具有预测性。

一旦创建了特征，就需要从数据分析师和业务两个角度进行评估。在大多数营销案例中，建模活动的结果必须对使用该模型进行决策的企业有意义。这可以通过简单地寻找特征与感兴趣结果之间的关系来实现。

你将首先了解如何转换数据以创建特征，然后如何清理生成的特征数据，以确保模型在高质量数据上进行训练。

## 特征创建

要执行回归，首先需要数据处于允许回归的格式。在许多情况下，数据以客户交易的形式存在。需要将数据转换为可用于执行预测的特征。这些特征随后成为你的预测变量。

特征是数据的转换版本，捕捉了你认为可能对感兴趣结果具有预测性的内容。假设你试图预测客户的未来价值（即，你期望客户在未来在公司产品上花费多少），有用的特征示例可能包括客户之前进行的购买次数、他们花费的金额或自上次订单以来的时间。

![](img/389bbabc92eedb1411d3fb01f85446d7_263_0.png)

图5.8说明了特征工程在机器学习工作流程中的作用。你从原始数据开始——通常是从多个来源积累的数据。原始数据很少适合建模。它可能存在许多问题——错误、不完善（如缺失值或错误值），或者可能只需要聚合。数据需要被清理和转换，从转换结果中产生模型的特征。然后模型从这些特征中学习。模型的预测或理解随后被用于做出业务决策。

让我们首先讨论数据中的不完善之处。确实，现实世界场景中的数据集存在不完善之处，如垃圾值或缺失值。你可能还会遇到意外的高/低值，这可能会干扰你的分析/模型。你需要在建模之前修复这些问题，这就是数据清理派上用场的地方。

## 数据清理

通常，特征创建和数据清理是相辅相成的。在创建特征时，你可能会注意到数据中需要处理的问题。以下是你将注意到的数据常见问题：

-   **缺失数据：** 处理缺失数据最简单的方法是，如果合理的话，直接删除缺少某些数据的数据点。否则，你可以尝试根据其他数据点的平均值或中位数为缺失变量插入一个值。
-   **异常值：** 异常值是远离变量正常范围的数据点，换句话说，远离常态。一个常见的定义是，异常值是任何高于/低于中位数三个标准差的数据点。它们是危险的，因为它们可能不反映正常行为，但可能对你的模型产生不成比例的影响。

下图展示了一个异常值：

![](img/389bbabc92eedb1411d3fb01f85446d7_265_0.png)

**图 5.9：显示异常值的直方图**

前面的直方图显示，对于变量 **x**，大多数值都在 **0 到 9** 的范围内。但有少数值远高于其他值。这些值被认为是异常值。它们可能是由于数据中的某些错误，或者是由于数据的某些特殊性而产生的有效值，只是远高于其他值。建议你了解这些高值的来源，并根据分析和这些高值的重要性，选择合适的处理策略。一般来说，处理异常值的一种简单且极其常见的方法是直接将其移除。

既然你已经理解了数据清洗和特征创建的重要性和必要性，现在是时候将这些想法付诸实践了。在下一个练习中，你将进行广泛的特征工程。这将是你帮助一家大型零售公司通过预测其客户的未来收入来评估客户这一过程的第一步。

## 练习 5.02：为客户收入预测创建特征

Azra 是一家大型高端时装零售商，业务遍及多个国家。为了优化其营销活动，Azra 试图识别高价值客户——即预计将为零售商带来高收入的客户——并为他们制定差异化的营销策略。你是 Azra 的营销分析经理，对这个业务问题有一个解决方案。关键思想是，可以利用预测模型根据客户上一年的购买情况来预测其下一年的收入。预测收入较高的客户自然就是更高价值的客户。

为了验证这种方法，你计划构建一个模型，根据 2019 年的购买情况来预测客户在 2020 年的收入。如果模型表现良好，则该方法得到验证。然后，可以使用 2020 年的购买数据来预测客户 2021 年的收入，并帮助公司识别高价值客户。

你拥有 2019 年和 2020 年的历史交易数据，文件名为 `azra_retail_transactions.csv`。

> **注意**
`azra_retail_transactions.csv` 可在此处找到：
https://packt.link/WqWMe。

前几条记录如 *图 5.10* 所示。对于每笔交易，你拥有以下信息：

- 客户标识符 (`CustomerID`)
- 购买的商品数量 (`Quantity`)
- 购买的日期和时间 (`InvoiceDate`)
- 单价 (`UnitPrice`)
- 关于所购商品 (`StockCode`, `Description`) 和客户 (`Country`) 的一些其他信息

数据集如下所示：

| InvoiceNo | StockCode | Description | Quantity | InvoiceDate | UnitPrice | CustomerID | Country |
|---|---|---|---|---|---|---|---|
| 546729 | 22775 | PURPLE DRAWERKNOB ACRYLIC EDWARDIAN | 12 | 16-03-2020 11:36 | 1.25 | 18231 | United Kingdom |
| 559898 | 21868 | POTTING SHED TEA MUG | 6 | 13-07-2020 12:18 | 1.25 | 16225 | United Kingdom |
| 548648 | 71459 | HANGING JAM JAR T-LIGHT HOLDER | 24 | 01-04-2020 13:20 | 0.85 | 12949 | United Kingdom |
| 540543 | 22173 | METAL 4 HOOK HANGER FRENCH CHATEAU | 4 | 09-01-2020 15:23 | 2.95 | 14395 | United Kingdom |

图 5.10：文件 azra_retail_transactions.csv 中的示例记录

本练习的目标是处理数据并创建变量，以便根据过去的活动对客户 2020 年的消费进行建模。因此，2020 年的客户总消费将成为因变量。自变量将是捕捉客户过去购买行为信息的特征。请注意，这还需要对数据进行聚合，以便为每个客户获取一条记录。

更具体地说，你将从交易数据中创建以下变量：

- **revenue_2019**（2019 年的总收入）
- **days_since_first_purchase**（自客户首次购买以来的天数）
- **days_since_last_purchase**（自客户最近一次购买以来的天数）
- **number_of_purchases**（客户在 2019 年的总购买次数）
- **avg_order_cost**（客户在 2019 年的订单平均价值）
- **revenue_2020**（2020 年的总收入）

**revenue_2020** 将是模型中的因变量，其余为自变量。包含已创建特征的修改后数据集应如 *图 5.11* 中的表格所示。

| CustomerID | revenue_2019 | days_since_first_purchase | days_since_last_purchase | number_of_purchases | avg_order_cost | revenue_2020 |
|---|---|---|---|---|---|---|
| 12347.0 | 711.79 | 23.0 | 23.0 | 1.0 | 711.79 | 3598.21 |
| 12348.0 | 892.80 | 14.0 | 14.0 | 1.0 | 892.80 | 904.44 |
| 12370.0 | 1868.02 | 16.0 | 13.0 | 2.0 | 934.01 | 1677.67 |
| 12377.0 | 1001.52 | 10.0 | 10.0 | 1.0 | 1001.52 | 626.60 |
| 12383.0 | 600.72 | 8.0 | 8.0 | 1.0 | 600.72 | 1249.84 |

图 5.11：包含已创建变量的预期结果

执行以下步骤以完成本练习。请继续使用你在前面练习中使用的同一个 Jupyter notebook：

1. 导入 **pandas** 并将 **retail_transactions.csv** 中的数据加载到名为 **df** 的 DataFrame 中，然后打印 DataFrame 的前五条记录。同时，导入 **datetime** 模块，因为它在后面会派上用场：

```
import pandas as pd
import datetime as dt
df = pd.read_csv('azra_retail_transactions.csv')
df.head()
```

> **注意**
请确保根据 CSV 文件在你系统上的位置更改路径（高亮显示）。如果你从存储 CSV 文件的同一目录运行 Jupyter notebook，你可以直接运行上面的代码而无需任何修改。

你的数据集的前五条记录应如下所示：

| InvoiceNo | StockCode | Description | Quantity | InvoiceDate | UnitPrice | CustomerID | Country |
|---|---|---|---|---|---|---|---|
| 546729 | 22775 | PURPLE DRAWERKNOB ACRYLIC EDWARDIAN | 12 | 2020-03-16 11:36:00 | 1.25 | 18231.0 | United Kingdom |
| 559898 | 21868 | POTTING SHED TEA MUG | 6 | 2020-07-13 12:18:00 | 1.25 | 16225.0 | United Kingdom |
| 548648 | 71459 | HANGING JAM JAR T-LIGHT HOLDER | 24 | 2020-04-01 13:20:00 | 0.85 | 12949.0 | United Kingdom |
| 540543 | 22173 | METAL 4 HOOK HANGER FRENCH | 4 | 2020-01-09 15:23:00 | 2.95 | 14395.0 | United Kingdom |

**图 5.12：** 零售交易数据前五行的截断输出

图中显示的前五条记录包含与 *图 5.10* 中表格相同的信息。这确认了数据已正确加载。**InvoiceDate** 包含发票的日期和精确到分钟的时间。发票的时间信息过多，我们只需使用日期部分即可。另外，请注意，虽然我们有单价和商品数量，但我们没有交易的总价值（收入）。我们可以通过简单地将单价乘以商品数量来得出。

2. 使用 pandas 的 **to_datetime** 方法将 **InvoiceDate** 列转换为日期格式：

```
df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'])
```

3. 通过将 **Quantity** 乘以 **UnitPrice** 来计算每一行的 **revenue**。打印数据集的前五条记录以验证结果：

```
df['revenue'] = df['UnitPrice']*df['Quantity']
df.head()
```

前五条记录打印如下：

| | InvoiceNo | StockCode | Description | Quantity | InvoiceDate | UnitPrice | CustomerID | Country | revenue |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 546729 | 22775 | PURPLE DRAWERKNOB ACRYLIC EDWARDIAN | 12 | 2020-03-16 11:36:00 | 1.25 | 18231.0 | United Kingdom | 15.0 |
| 1 | 559898 | 21868 | POTTING SHED TEA MUG | 6 | 2020-07-13 12:18:00 | 1.25 | 16225.0 | United Kingdom | 7.5 |
| 2 | 548648 | 71459 | HANGING JAM JAR T-LIGHT HOLDER | 24 | 2020-04-01 13:20:00 | 0.85 | 12949.0 | United Kingdom | 20.4 |
| 3 | 540543 | 22173 | METAL 4 HOOK HANGER FRENCH CHATEAU | 4 | 2020-01-09 15:23:00 | 2.95 | 14395.0 | United Kingdom | 11.8 |
| 4 | 561390 | 20726 | LUNCH BAG WOODLAND | 10 | 2020-07-27 09:52:00 | 1.65 | 17068.0 | United Kingdom | 16.5 |

**图 5.13：创建收入列后的前五条记录**

收入似乎是 **UnitPrice** 和 **Quantity** 列值的乘积，计算正确。

4. 在数据集中，一张发票可能分布在多行中，每行对应一种购买的产品类型（因为每行对应一种产品，而一个客户可以在一个订单中购买多种产品）。可以将这些行合并，使得每笔交易的数据都在单行中。为此，对 **InvoiceNo** 执行 **groupby** 操作。但是，在此之前，你需要指定如何合并那些被分组在一起的行。使用以下代码：

```
operations = {'revenue':'sum',
              'InvoiceDate':'first',
              'CustomerID':'first'}
df = df.groupby('InvoiceNo').agg(operations)
```

在上面的代码片段中，你首先指定了将用于每列的聚合函数，然后执行了 **groupby** 操作。对于同一张发票的所有行，**InvoiceDate** 和 **CustomerID** 是相同的，因此你可以只取它们的第一个条目。对于 **revenue**，你需要将同一张发票的所有商品的收入相加，以获得该发票的总收入。

5. 最后，使用 **head** 函数显示结果：

```
df.head()
```

你的DataFrame现在应该如下所示：

| InvoiceNo | revenue | InvoiceDate | CustomerID |
| :--- | :--- | :--- | :--- |
| 536365 | 139.12 | 2019-12-01 08:26:00 | 17850.0 |
| 536366 | 22.20 | 2019-12-01 08:28:00 | 17850.0 |
| 536367 | 278.73 | 2019-12-01 08:34:00 | 13047.0 |
| 536368 | 70.05 | 2019-12-01 08:34:00 | 13047.0 |
| 536369 | 17.85 | 2019-12-01 08:35:00 | 13047.0 |

图5.14：按发票号聚合后的前五行数据

6.  你将使用交易年份来为2019年和2020年创建特征。为此，创建一个名为**year**的单独列来表示年份。使用**InvoiceDate**列的**year**属性，如下所示：

```
df['year'] = df['InvoiceDate'].dt.year
```

7.  对于每笔交易，使用以下代码计算2019年最后一天与发票日期之间的天数差。使用我们之前导入的**datetime**模块：

```
df['days_since'] = (dt.datetime(year=2019, month=12, day=31) \
                  - df['InvoiceDate']).apply(lambda x: x.days)
```

8.  接下来，创建自首次和末次购买以来的天数特征，以及2019年的购买次数和总收入。为每个变量定义一组聚合函数，并使用**groupby**方法应用它们。你将计算收入的总和。对于**days_since**列，你将计算最大和最小天数，以及唯一值的数量（这将告诉你该客户在多少个不同的日期进行了购买）。由于这些是你的预测变量，使用以下代码将结果存储在变量**X**中：

```
operations = {'revenue':'sum',\
              'days_since':['max','min','nunique']}

X = df[df['year'] == 2019].groupby('CustomerID').agg(operations)
```

9.  现在，使用**head**函数查看结果：

```
X.head()
```

你应该看到以下内容：

| CustomerID | revenue sum | days_since max | days_since min | days_since nunique |
|---|---|---|---|---|
| 12347.0 | 711.79 | 23 | 23 | 1 |
| 12348.0 | 892.80 | 14 | 14 | 1 |
| 12370.0 | 1868.02 | 16 | 13 | 2 |
| 12377.0 | 1001.52 | 10 | 10 | 1 |
| 12383.0 | 600.72 | 8 | 8 | 1 |

图5.15：按客户ID聚合后的前五行数据

如上图所示，由于你对**days_since**列执行了多种类型的聚合，最终得到了多级列标签。

10. 为了简化，重置列名以便后续更容易引用。使用以下代码并使用**head**函数打印结果：

```
X.columns = [' '.join(col).strip() for col in X.columns.values]

X.head()
```

你的列现在应该如下所示：

| CustomerID | revenue sum | days_since max | days_since min | days_since nunique |
|---|---|---|---|---|
| 12347.0 | 711.79 | 23 | 23 | 1 |
| 12348.0 | 892.80 | 14 | 14 | 1 |
| 12370.0 | 1868.02 | 16 | 13 | 2 |
| 12377.0 | 1001.52 | 10 | 10 | 1 |
| 12383.0 | 600.72 | 8 | 8 | 1 |

图5.16：简化列名后的前五行数据

你可以看到名称已被成功修改，使用起来更加方便。

11. 再创建一个特征：每笔订单的平均消费。通过将**revenue sum**除以**days_since nunique**来计算（注意这是每日平均消费。为简单起见，假设客户一天只下一笔订单）：

```
X['avg_order_cost'] = X['revenue sum']/X['days_since nunique']
```

12. 你需要预测的结果，即2020年的收入总和。使用简单的**groupby**操作计算此值，并将值存储在变量**y**中，如下所示：

```
y = df[df['year'] == 2020].groupby('CustomerID')['revenue'].sum()
```

13. 将你的预测变量和结果放入单个DataFrame **wrangled_df**中，并重命名列以使其具有更直观的名称。最后，使用**head**函数查看结果DataFrame：

```
wrangled_df = pd.concat([X,y], axis=1)
wrangled_df.columns = ['revenue_2019',\
                       'days_since_first_purchase',\
                       'days_since_last_purchase',\
                       'number_of_purchases',\
                       'avg_order_cost',\
                       'revenue_2020']
wrangled_df.head()
```

你的DataFrame将如下所示：

| CustomerID | revenue_2019 | days_since_first_purchase | days_since_last_purchase | number_of_purchases | avg_order_cost | revenue_2020 |
|---|---|---|---|---|---|---|
| 12346.0 | NaN | NaN | NaN | NaN | NaN | 77183.60 |
| 12347.0 | 711.79 | 23.0 | 23.0 | 1.0 | 711.79 | 3598.21 |
| 12348.0 | 892.80 | 14.0 | 14.0 | 1.0 | 892.80 | 904.44 |
| 12349.0 | NaN | NaN | NaN | NaN | NaN | 1757.55 |
| 12350.0 | NaN | NaN | NaN | NaN | NaN | 334.40 |

**图5.17：创建特征后的前五行数据**

请注意，我们DataFrame中的许多值都是**NaN**。这是由仅在2019年或仅在2020年活跃的客户造成的，因此另一年没有数据。在*第7章，监督学习：预测客户流失*中，你将致力于预测哪些客户会流失，但现在，你将只删除所有在两年内都不活跃的客户。请注意，这意味着你的模型将假设客户保持活跃来预测他们下一年的支出。

14. 要删除没有值的客户，请删除**revenue**列中任一列为null的行，如下所示：

```
wrangled_df = wrangled_df[~wrangled_df.revenue_2019.isnull()]
wrangled_df = wrangled_df[~wrangled_df.revenue_2020.isnull()]
```

15. 作为数据清理的最后一步，通常最好去除异常值。一个标准定义是，异常值是任何高于中位数三个标准差的数据点。使用此标准删除在2019年或2020年收入方面为异常值的客户：

```
wrangled_df = wrangled_df[wrangled_df.revenue_2020 \
                        < ((wrangled_df.revenue_2020.median()) \
                        + wrangled_df.revenue_2020.std()*3)]
wrangled_df = wrangled_df[wrangled_df.revenue_2019 \
                        < ((wrangled_df.revenue_2019.median()) \
                        + wrangled_df.revenue_2019.std()*3)]
```

16. 在完成数据清理和特征工程后，通常最好将新数据保存为新文件，这样在开发模型时，每次重新运行代码都不需要重新运行整个特征工程和清理流程。你可以使用**to_csv**函数来完成此操作。同时，使用**head**函数查看你的最终DataFrame：

```
wrangled_df.to_csv('wrangled_transactions.csv')
wrangled_df.head()
```

你的DataFrame现在将如下所示：

| CustomerID | revenue_2019 | days_since_first_purchase | days_since_last_purchase | number_of_purchases | avg_order_cost | revenue_2020 |
|---|---|---|---|---|---|---|
| 12347.0 | 711.79 | 23.0 | 23.0 | 1.0 | 711.79 | 3598.21 |
| 12348.0 | 892.80 | 14.0 | 14.0 | 1.0 | 892.80 | 904.44 |
| 12370.0 | 1868.02 | 16.0 | 13.0 | 2.0 | 934.01 | 1677.67 |
| 12377.0 | 1001.52 | 10.0 | 10.0 | 1.0 | 1001.52 | 626.60 |
| 12383.0 | 600.72 | 8.0 | 8.0 | 1.0 | 600.72 | 1249.84 |

**图5.18：最终清理后的数据集**

*图5.18*中的输出确认你已成功处理数据，并从原始交易数据中创建了变量（因变量和自变量）。此数据集现在处于适合建模过程的格式。

## 使用可视化和相关性评估特征

一旦你创建了感兴趣的特征，下一步就是评估这些特征。评估的动机可能有很多——执行健全性检查（确保值在预期范围内的基本检查）、更好地理解各个列、理解特征之间的关联以及数据中可能为任务增加信息并可被利用的模式。通常遵循的顺序如下：

- 1. 首先，对你的特征进行健全性检查，确保其值符合预期。你可以绘制每个特征的直方图，以确保特征的分布也符合预期。这通常可以揭示数据中意想不到的问题——例如，在一个应该只有**True**或**False**值的字段中出现**1000**这样的值。

## 2. 下一步是检查你的特征与感兴趣结果之间的关系。这可以通过以下两种方式完成：

**a) 创建散点图：** 通常，评估关系最有效的方法是创建一个散点图，将一个特征与感兴趣的结果进行绘制，并观察是否存在任何明显的关系。

**b) 评估相关性：** 评估关系的另一种快速有效的方法是查看变量之间是否存在相关性。相关性是对两个变量之间线性关联的量化。相关性可以是正的，这意味着随着一个变量的增加，另一个变量也增加。例如，你预计销售额与营销支出之间存在正相关。相关性也可以是负的，即随着一个变量值的增加，另一个变量减少。例如，你预计抵押贷款较高的客户在奢侈品平台上的消费会减少。

相关性值用一个数字量化了变量之间的关联。该值的大小和符号告诉我们变量之间关联的性质，或缺乏关联。

![](img/389bbabc92eedb1411d3fb01f85446d7_276_0.png)

图5.19展示了散点图上的各种关系及其对应的相关性值。在*图1*中，**X**和**Y**具有完美的线性关系，**Y**随**X**增加而增加。这种关系的相关性值为**1**，这是对应于完美正相关的最高可能值。另一个极端是*图7*，其中**X**和**Y**具有完美的负相关，值为**-1**。**Y**随**X**的增加而减少。在*图1*和*图7*中，这种关系可以用一条直线很好地描述，没有一个点会偏离那条线。*图2*也是一个强正相关的案例。但这一次，如果你为这种关系画一条线，一些点会偏离这条线。偏差会很小但确实存在。因此，相关性值不是**1**，而是一个接近**1**的高值。在*图3*中，**Y**随**X**增加，但点会显著偏离一条直线。相关性值为**0.5**，表示正相关但较弱。*图5*和*图6*的模式分别类似于*图2*和*图3*，尽管**X**和**Y**之间是负相关。当**X**和**Y**之间没有关系时，即**X**的变化对**Y**没有影响，你会得到一个像*图4*这样的图。这种关系（或缺乏关系）的相关性值为**0**。使用统计软件包可以轻松计算相关性，得到一个数字，通常可以揭示两个变量之间是否存在强关系。

在Python中计算相关性有多种方法。最简单的方法之一是通过pandas DataFrame的**corr**方法。如果你想计算DataFrame **df**中所有变量对的相关性，你可以简单地使用**corr**方法，如以下代码所示：

```
df.corr()
```

如果你只想计算任何两个数字序列/列表/数组之间的相关性，你可以使用**numpy**库的**corrcoef**函数。以下命令展示了如何导入**numpy**并计算两个变量**var1**和**var2**之间的相关性：

```
import numpy as np
np.corrcoef(var1, var2)
```

**var1**和**var2**可以是pandas序列、NumPy数组，甚至是列表。

相关性是衡量两个定量变量之间关联的极其有用的指标。你已经看到相关性值的大小和符号如何揭示变量之间的关联。接近0的值意味着变量之间没有相关性，而接近1的大小表示强关联。相关系数的符号告诉你两个变量是否一起增加。

既然你理解了这个重要的度量，是时候将其应用于一个业务问题，并帮助电子商务公司在预测客户收入的方法上取得进展。你将通过检查预测变量与结果之间的关系来推进模型构建过程。

## 练习5.03：检查预测变量与结果之间的关系

在*练习5.02，为客户收入预测创建特征*中，你帮助电子商务公司Azra将原始交易数据转换为一个转换后的数据集，该数据集包含可用于模型构建的有用因变量和自变量特征。在本练习中，你将通过分析预测变量（自变量）与结果（因变量）之间的关系来继续模型构建过程。这将帮助你识别不同的购买历史相关特征如何影响客户的未来收入。这也将帮助你评估数据中的关联是否具有商业意义。

你将使用散点图来可视化这些关系，并使用相关性来量化它们。继续使用你之前练习使用的同一个Jupyter笔记本。执行以下步骤：

1. 使用**pandas**导入你在上次练习结束时保存的数据（**wrangled_transactions.csv**）。**CustomerID**字段不需要用于分析。将**CustomerID**分配为DataFrame的索引：

```
df = pd.read_csv('wrangled_transactions.csv', index_col='CustomerID')
```

> **注意**
>
> `wrangled_transactions.csv`可以在这里找到：
> http://packt.link/5NcUX。
>
> 另外，请确保根据CSV文件在你系统上的位置更改路径（高亮显示）。如果你从存储CSV文件的同一目录运行Jupyter笔记本，你可以无需任何修改地运行前面的代码。

2. 使用pandas DataFrame的**plot**方法，创建一个散点图，x轴为**days_since_first_purchase**，y轴为**revenue_2020**，以检查它们之间的关系：

```
df.plot.scatter(x="days_since_first_purchase",
                y="revenue_2020",
                figsize=[6,6], color='gray')
plt.show()
```

> **注意**
>
> 属性**color**（加粗）的值**gray**用于生成灰度图。你可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获得彩色图。你也可以参考以下文档获取彩色图的代码和彩色输出：http://packt.link/NOjgT。

输出应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_280_0.png)

图5.20：散点图中的revenue_2020与days_since_first_purchase

你可以看到，虽然它们之间没有非常强的相关性，但总体而言，我们看到客户任期较长（**days_since_first_purchase**值较高）时，高收入的情况更多。

3. 使用**seaborn**库的**pairplot**函数，创建所有特征的成对散点图。使用以下代码：

```
import seaborn as sns
sns.set_palette('Greys_r')
sns.pairplot(df)
plt.show()
```

> **注意**
>
> 值**Greys_r**（加粗）用于生成灰度图。你也可以参考以下文档获取彩色图的代码和彩色输出：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你将得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_281_0.png)

在*图5.21*中，对角线显示每个变量的直方图，而每一行显示一个变量与其他每个变量之间的散点图。图表的最后一行显示了2020年收入（我们感兴趣的结果）与其他每个变量的散点图。由于数据点重叠且存在相当大的方差，这些关系在可视化中看起来不是很清晰。花些时间在这张图片上，理解数据中的关联。

4. 使用**pairplot**函数和**y_vars**参数，将视图限制为目标变量**revenue_2020**所在的行：

```
sns.pairplot(df, x_vars=df.columns, y_vars="revenue_2020")
plt.show()
```

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_282_0.png)

从这个专注于**revenue_2020**与自变量之间关联的视图中，你直观地评估出没有一个预测变量与2020年客户收入有强关系。最强的关系似乎与**revenue_2019**有关，并且是正相关。

5. 接下来，使用相关性来量化变量之间的关联。在pandas DataFrame上使用**corr**方法，如以下代码所示：

```
df.corr()
```

你的输出应如下所示：

| | revenue_2019 | days_since_first_purchase | days_since_last_purchase | number_of_purchases | avg_order_cost | revenue_2020 |
|---|---|---|---|---|---|---|
| revenue_2019 | 1.000000 | 0.109692 | -0.254964 | 0.504438 | 0.779401 | 0.548234 |
| days_since_first_purchase | 0.109692 | 1.000000 | 0.641574 | 0.327502 | -0.074321 | 0.061743 |
| days_since_last_purchase | -0.254964 | 0.641574 | 1.000000 | -0.398268 | -0.054051 | -0.171294 |
| number_of_purchases | 0.504438 | 0.327502 | -0.398268 | 1.000000 | -0.012466 | 0.355751 |
| avg_order_cost | 0.779401 | -0.074321 | -0.054051 | -0.012466 | 1.000000 | 0.357384 |
| revenue_2020 | 0.548234 | 0.061743 | -0.171294 | 0.355751 | 0.357384 | 1.000000 |

图5.23：数据集中每个变量与其他每个变量之间的相关性

同样，你可以查看最后一行，了解你的预测变量与感兴趣的结果（2020年收入）之间的关系。正数表示正相关关系——例如，客户2019年的收入越高，预计其2020年的收入也应该越高。负数则意味着相反的关系——例如，客户上次购买距今的天数越多，你预计其2020年的收入就越低。相关系数值与视觉评估一致，表明**revenue_2019**与**revenue_2020**之间的关系最强。

在本练习中，你了解了如何使用相关性来量化变量之间的关联。单个相关系数值可以告诉我们关系的强度以及性质，即它们是同向变化还是反向变化（一个增加时另一个减少）。这是数据分析中一个极其有用的工具。现在，让我们将这些概念应用到一个不同的问题陈述中，看看相关性如何帮助我们从数据中获得重要见解。

## 活动 5.01：考察门店位置与收入之间的关系

时尚巨头Azra也拥有多家实体零售店，顾客可以在那里试穿和购买服装及时尚配饰。随着互联网普及率的提高和客户对电子商务采用率的增加，实体门店的客流量一直在下降。为了优化运营成本，公司希望了解影响门店收入的因素。这将有助于他们更好地决定未来门店的选址以及对现有门店的决策。

本活动的数据位于文件**location_rev.csv**中。该文件包含多个门店位置的数据以及周边区域的信息。这些信息包括以下内容：

- **revenue**（每个位置门店的收入）
- **location_age**（门店开业以来的年数）
- **num_competitors**（20英里半径内的竞争对手数量）
- **median_income**（该地区居民的收入中位数）
- **num_loyalty_members**（该地区参与忠诚度计划的会员数量）
- **population_density**（该地区的人口密度）

本活动的目标是利用数据揭示一些商业洞察，以帮助公司决定其门店的选址。你将可视化数据中的不同关联，然后使用相关性对其进行量化。你将解释结果并回答一些与业务相关的问题：

- 哪个变量与收入的关联最强？
- 所有关联都符合直觉且具有商业意义吗？

请执行以下步骤来完成本活动。在一个新的Jupyter notebook中开始：

1. 加载必要的库（`pandas`、`matplotlib`中的`pyplot`和`seaborn`），将`location_rev.csv`中的数据读入DataFrame，并通过打印前五行来检查数据。

> **注意**
> `location_rev.csv`可以在此处找到：[https://packt.link/FPXO2](https://packt.link/FPXO2)。

你应该得到以下输出：

| revenue | num_competitors | median_income | num_loyalty_members | population_density | location_age |
|---|---|---|---|---|---|
| 42247.80 | 3.0 | 30527.57 | 1407.0 | 3302.0 | 12.0 |
| 38628.37 | 3.0 | 30185.49 | 1025.0 | 4422.0 | 11.0 |
| 39715.16 | 1.0 | 32182.24 | 1498.0 | 3260.0 | 12.0 |
| 35593.30 | 5.0 | 29728.65 | 2340.0 | 4325.0 | 10.0 |
| 35128.18 | 4.0 | 30691.17 | 847.0 | 3774.0 | 11.0 |

**图 5.24：** 门店数据的前五条记录

2. 使用pandas DataFrame的**plot**方法，在**median_income**和门店收入之间创建一个散点图。输出应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_285_0.png)

图 5.25：median_income与收入的散点图

3. 使用seaborn的**pairplot**函数来可视化数据及其关系。你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_286_0.png)

图 5.26：整个数据集的seaborn pairplot

4. 使用**y_vars**参数，仅绘制与**revenue**变量关联的行。输出应如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_287_0.png)

5. 最后，使用适当的方法计算相关性，以量化不同变量与门店收入之间的关系。分析数据，以便你能够回答以下问题：

a) 哪些变量与收入的关联最高？

b) 这些关联是否具有商业意义？

> **注意**
> 本活动的解决方案可以通过[此链接](#)找到。

到目前为止，我们已经讨论并实施了预测建模过程中的一些关键步骤。我们从数据清理和特征工程开始，了解了它如何帮助我们从原始数据转变为可用于模型的特征。然后，我们了解了如何使用相关性来分析和量化变量之间的不同类型关系。完成这两个步骤后，我们现在准备好处理建模关系的核心技术——线性回归。现在让我们理解线性回归并看看它的实际应用。

## 执行和解释线性回归

在*练习 5.01：使用线性回归从广告支出预测销售额*中，我们实现并看到了线性回归模型的输出，但没有讨论其内部工作原理。现在让我们更好地理解线性回归技术。线性回归是一种回归模型，它使用预测变量和结果之间的线性关系来预测结果。线性回归模型可以看作是一条穿过特征空间的线，它最小化了该线与数据点之间的距离。

线性回归学习到的**模型**就是这条线的方程。这是一个将因变量表示为自变量线性函数的方程。当只有一个预测变量时，这一点可视化效果最佳（见*图 5.28*）。在这种情况下，你可以在两个变量的散点图上画出一条最能拟合数据的线。

![](img/389bbabc92eedb1411d3fb01f85446d7_288_0.png)

图 5.28：线性回归线拟合数据的可视化

这条线是通过尝试找到*最佳拟合线*生成的。这将是能最好地最小化其自身与数据点之间误差（差异）的线。

> **注意**
> 你将在下一章中了解更多关于误差类型的知识，届时你将学习如何使用它们来评估模型，但重要的是要注意，误差也用于模型拟合过程中。

线性回归的一大优点是它是一个极其简单的模型。该模型可以用一个简单的方程来描述，如下所示：

```
Y = b_0 + b_1X_1 + b_2X_2 ... b_iX_i
```

这里，**Y**是结果变量的预测值，**b_0**是截距（线与x轴相交的地方），每个**X**是一个变量的值，每个**b**是分配给该变量的相应权重。

### 线性回归的优点

这个方程的一个巨大优势是它使模型易于解释。通过查看系数，你可以轻松地看出预测变量每变化一个单位，你预测**Y**会变化多少。例如，如果你有一个预测每位客户明年销售收入的模型，并且“上一年购买次数”预测变量的系数是**10**，你可以说，上一年每增加一次购买，你预计该客户的收入将增加**10美元**。

### 线性回归的缺点

线性回归模型也有显著的弱点，这些弱点源于其简单性。*它们只能建模线性关系*，而现实世界中的关系通常更为复杂。线性模型假设，无论预测变量的值有多高，增加更多值的效果与预测变量值较低时相同。在现实场景中，情况往往并非如此。如果一个产品吸引中等收入范围的客户，你会预期，对于低收入客户，收入的增加会增加对该客户的销售，而对于高收入客户，收入的增加很可能会减少对该客户的销售。这将是一种非线性关系，其例子可以在下图中看到。

![](img/389bbabc92eedb1411d3fb01f85446d7_289_0.png)

除了非线性关系，线性模型也难以捕捉变量之间的交互作用。在统计学中，交互作用指的是当两个变量组合时，其效果大于（或小于）各自单独效果之和的情况。例如，电视广告和广播广告单独投放时都对某地区的销售额有正向影响，但当两者同时投放时，由于广告市场饱和，它们的总效果可能小于各自单独投放的效果之和。线性模型没有内置处理这类效应的方法，因为它们假设预测变量与结果之间存在简单的线性关系。

这并不意味着线性模型完全无法处理非线性关系或交互作用。通过对预测变量进行变换，可以将非线性关系转化为线性关系；通过将两个预测变量相乘可以创建交互项，然后将这些项添加到模型中。然而，这样做可能既困难又耗时，并且会增加模型的复杂性，使其更难解释，从而在一开始就消除了使用线性模型的许多优势。

对于Python实现，我们将使用scikit-learn包中的**LinearRegression**。scikit-learn中的**LinearRegression**对象遵循与我们之前用于聚类相同的语法。我们使用**fit**方法用提供的数据训练模型。以下命令将导入**LinearRegression**，创建一个实例，并在提供的数据（自变量和因变量）上进行拟合：

```
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)
```

这里，**X_train**包含自变量，**y_train**包含因变量。

模型拟合后，只需使用模型的**predict**方法并将其存储在变量中，即可对任何新数据进行预测，如下所示：

```
predictions = model.predict(new_data)
```

在上面的命令中，变量predictions将保存**new_data**中每条记录的预测结果。模型训练完成后，不同自变量的系数可在模型的**coef_**属性中找到。可以使用以下命令显示这些值：

```
model.coef_
```

线性回归方程的截距可在**intercept_**属性中找到，并可使用以下命令显示：

```
model.intercept_
```

通过这几个简单的命令，你就可以轻松构建一个回归模型。这就是在scikit-learn中训练线性回归模型的简单程度。

线性回归模型简单但功能强大，执行速度快，并提供企业易于解释的结果。在下一个练习中，你将使用此模型帮助时装公司估算客户的未来收入，并帮助识别高价值客户。

## 练习 5.04：构建预测客户消费的线性模型

基于历史交易预测客户的未来收入是线性回归可以解决的经典问题。在本练习中，你将创建一个线性回归模型，为高端时装公司Azra预测2020年的客户收入。在之前的练习中，你进行了特征工程以准备建模数据，并分析了数据中的关系。现在，使用线性回归，你将创建一个模型，描述基于历史交易的未来收入与特征之间的关系。

你将使用**revenue_2020**作为因变量，其余变量作为自变量来训练线性回归模型。你将使用训练-测试方法，确保在部分数据上训练模型，并在未见过的测试数据上评估它。你将解释训练模型的系数，并检查它们是否具有商业意义。为了从数学上评估模型的性能，你将检查**revenue_2020**的预测值与实际值之间的相关性。更高的相关性表明模型性能更高。

你将使用在*练习 5.02：为交易数据创建特征*中创建的文件**wrangled_transactions.csv**。

> **注意**

**wrangled_transactions.csv**可在此处找到：
https://packt.link/5NcUX。

继续在之前练习使用的Jupyter笔记本中工作，并执行以下任务：

1. 使用以下代码导入**pandas**和**numpy**：

```
import pandas as pd, numpy as np
```

2. 创建一个名为**df**的新DataFrame，并从**wrangled_transactions.csv**读取数据，以**CustomerID**作为索引：

```
df = pd.read_csv('wrangled_transactions.csv', index_col='CustomerID')
```

> **注意**

请确保根据CSV文件在你系统上的位置更改路径（高亮显示）。如果你从CSV文件存储的同一目录运行Jupyter笔记本，你可以直接运行上面的代码而无需任何修改。

3. 再次使用**corr**函数查看变量之间的相关性：

```
df.corr()
```

你的DataFrame将如下所示：

| | revenue_2019 | days_since_first_purchase | days_since_last_purchase |
|---|---|---|---|
| revenue_2019 | 1.000000 | 0.109692 | -0.254964 |
| days_since_first_purchase | 0.109692 | 1.000000 | 0.641574 |
| days_since_last_purchase | -0.254964 | 0.641574 | 1.000000 |
| number_of_purchases | 0.504438 | 0.327502 | -0.398268 |
| avg_order_cost | 0.779401 | -0.074321 | -0.054051 |
| revenue_2020 | 0.548234 | 0.061743 | -0.171294 |

图 5.30：每对变量之间的相关性

> **注意**

上图并未包含DataFrame的所有列。该图仅用于演示目的。

回想一下，**days_since_first_purchase**和**revenue_2020**之间只有微弱的关系（相关性接近0）。因此，我们不会在模型中包含该预测变量。

4. 将自变量和因变量分别存储在**X**和**y**变量中：

```
X = df[['revenue_2019',
        'days_since_last_purchase',
        'number_of_purchases',
        'avg_order_cost']]
y = df['revenue_2020']
```

5. 使用**sklearn**对数据进行训练-测试划分，以便你可以在模型未训练过的数据集上评估模型：

```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=100)
```

6. 使用以下代码从**sklearn**导入**LinearRegression**：

```
from sklearn.linear_model import LinearRegression
```

7. 创建一个**LinearRegression**模型，并在训练数据上进行拟合：

```
model = LinearRegression()
model.fit(X_train, y_train)
```

8. 通过检查**coef_**属性来查看模型系数。注意，这些系数的顺序与你的**X**列顺序相同：**revenue_2019**、**days_since_last_purchase**、**number_of_purchases**和**avg_order_cost**：

```
model.coef_
```

这应该会产生一个包含值**5.788**、**7.477**、**336.608**和**-2.056**的数组。

9. 通过检查**intercept_**属性来检查模型的截距项：

```
model.intercept_
```

这应该给出一个值**264.86**。从*步骤8和9*，你可以得出模型的完整方程：

```
revenue_2020 = 264.86 + 5.79*(revenue_2019) + 7.477*(days_since_last_purchase) + 336.61*(number_of_purchases) - 2.056*(avg_order_cost)
```

10. 现在你可以使用拟合好的模型对数据集之外的客户进行预测。创建一个DataFrame，其中包含一个客户的数据，该客户2019年的收入为**1,000**，距离上次购买的天数为**20**，购买次数为**2**，平均订单成本为**500**。让模型对这个客户的数据进行预测：

```
single_customer = pd.DataFrame({'revenue_2019': [1000],
                                'days_since_last_purchase': [20],
                                'number_of_purchases': [2],
                                'avg_order_cost': [500]})

model.predict(single_customer)
```

结果应该是一个包含单个值的数组，大约为**5847.67**，表示具有此数据的客户在2020年的预测收入。

## 11. 你可以在测试集上绘制模型的预测值与真实值。
首先，导入 **matplotlib**，并绘制模型在 **X_test** 上的预测值与 **y_test** 的散点图。将 x 轴和 y 轴的最大值限制为 **10,000**，以便我们能更清楚地看到大多数数据点的位置。最后，添加一条斜率为 **1** 的线作为参考——如果所有点都落在这条线上，就意味着你的预测与真实答案之间存在完美的关系：

```python
import matplotlib.pyplot as plt
%matplotlib inline

plt.scatter(model.predict(X_test), y_test, color='gray')
plt.xlim(0,10000)
plt.ylim(0,10000)
plt.plot([0, 10000], [0, 10000], 'k-')
plt.xlabel('Model Predictions')
plt.ylabel('True Value')
plt.show()
```

> **注意**
属性 **color** 的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获得彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

你的图将如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_296_0.png)

**图 5.31：模型预测值与真实值的散点图**

在上图中，这条线表示预测值与真实值相同时点的位置。由于你的许多点离这条线相当远，这表明模型并非完全准确。然而，似乎确实存在某种关系，即模型预测值越高，真实值也越高。

## 12. 为了进一步检查这种关系，你可以使用相关性。
使用 NumPy 的 `corrcoef` 方法计算测试数据中 `revenue_2020` 的预测值与实际值之间的相关性：

```python
np.corrcoef(model.predict(X_test), y_test)
```

你应该得到以下输出（与 pandas DataFrame 的 `corr` 方法使用相同的约定）：

```
array([[1.        , 0.61257401],
       [0.61257401, 1.        ]])
```

**图 5.32：测试数据中 revenue_2020 的预测值与实际值之间的相关性**

相关性值大约为 **0.613**。这是一个相当强的关系，告诉我们模型在根据过去一年的交易预测客户未来收入方面做得相当不错。

> **注意**
R平方是另一个常用的指标，用于判断模型的拟合度，它通过简单地将模型预测值与实际结果之间的相关性平方来计算。你将在 *第6章，评估回归模型的更多工具和技术* 中了解更多关于它的内容。

在这个练习中，你完成了整个预测建模过程的最后部分——实际的模型构建。请注意，得益于 scikit-learn，实际的模型构建部分被大大简化了。你还看到，你可以非常容易地从线性回归模型中推导出一个方程，该方程易于被业务部门理解。

你现在也明白了，除了在数据上训练模型之外，建模过程中还有其他重要的步骤。特征工程是一个关键步骤，它将原始数据转换为预测模型可以处理的形式。相关性分析是另一个重要的工具，可以帮助我们识别与因变量高度相关的变量，以及与因变量几乎没有关联的变量。

有了这些理解和实践，现在让我们使用线性回归来解决另一个问题。你将通过构建一个基于门店位置信息预测门店收入的模型，帮助时尚公司 Azra 为即将开设的门店选择合适的地点。

## 活动 5.02：使用线性回归预测门店收入

回顾你之前为高端时尚公司 Azra 解决的问题。深入理解哪些因素驱动门店收入，对于帮助公司以最大化整体收入的方式决定即将开设门店的地点至关重要。

你将继续处理在 *活动 5.01，检查门店位置与收入之间的关系* 中探索过的数据集。对于每家门店，你拥有收入以及门店位置的相关信息。在 *活动 5.01，检查门店位置与收入之间的关系* 中，你分析了门店收入与位置相关特征之间的关系。

现在，你将使用线性回归构建一个预测模型，利用门店位置信息预测其收入。你将使用训练-测试分割方法，在部分数据上训练模型，并在未见过的测试数据上评估其性能。你将通过计算收入的实际值与预测值之间的相关性来评估测试数据的性能。此外，你将检查模型的系数，以确保模型在业务上是合理的。

完成以下任务。请在用于 *活动 5.01，检查门店位置与收入之间的关系* 的 Jupyter notebook 中继续操作。

1. 导入必要的库并从 `location_rev.csv` 加载数据，查看前几行，结果应如下所示：

| | revenue | num_competitors | median_income | num_loyalty_members | population_density | location_age |
|---|---|---|---|---|---|---|
| 0 | 42247.80 | 3.0 | 30527.57 | 1407.0 | 3302.0 | 12.0 |
| 1 | 38628.37 | 3.0 | 30185.49 | 1025.0 | 4422.0 | 11.0 |
| 2 | 39715.16 | 1.0 | 32182.24 | 1498.0 | 3260.0 | 12.0 |
| 3 | 35593.30 | 5.0 | 29728.65 | 2340.0 | 4325.0 | 10.0 |
| 4 | 35128.18 | 4.0 | 30691.17 | 847.0 | 3774.0 | 11.0 |

图 5.33：门店位置收入数据的前五行

2. 创建一个变量 `x`，包含预测变量（除 `revenue` 外的所有列），并将结果变量（`revenue`）存储在单独的变量 `y` 中。
3. 将数据分割为训练集和测试集。使用 `random_state = 100`。
4. 创建一个线性回归模型并在训练数据上进行拟合。
5. 打印出模型系数。
6. 打印出模型截距。
7. 为一个具有三个竞争对手；中位数收入为 30,000；1,200 名忠诚会员；人口密度为 2,000；且门店年龄为 10 的位置生成预测。结果应是一个包含单个值 27573.21782447 的数组，表示具有此数据的客户的预测收入。
8. 在测试数据上绘制模型的预测值与真实值。你的图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_299_0.png)

图 5.34：模型预测值与真实值的散点图

9. 计算模型预测值与测试数据真实值之间的相关性。

结果应约为 **0.91**。

> **注意**
此活动的解决方案可通过 [此链接](this link) 找到。

## 总结

在本章中，你探索了一种新的机器学习方法，即监督式机器学习，并看到了它如何帮助企业做出预测。这些预测来自算法学习到的模型。这些模型本质上是预测变量与目标之间关系的数学表达式。你学习了线性回归——一种简单、可解释，因此对企业预测数量非常有用的工具。你看到特征工程和数据清理在预测建模过程中扮演着重要角色，然后使用 scikit-learn 构建并解释了你的线性回归模型。在本章中，你还使用了一些基本方法来评估模型的性能。线性回归是一种极其有用且可解释的技术，但它也有其缺点。

在下一章中，你将扩展你的技能库，包括更多预测数量的方法，并探索额外的数值方法用于模型评估。

## 6

## 评估回归模型的更多工具与技巧

**概述**

本章将介绍如何使用常见的准确度度量来评估各种回归模型。你将学习如何计算**平均绝对误差（MAE）**和**均方根误差（RMSE）**，它们是衡量回归模型准确度的常用指标。随后，你将使用**递归特征消除（RFE）**为线性模型进行特征选择。你将综合运用这些模型来预测客户消费习惯如何随年龄变化，并找出表现最优的模型。本章结束时，你将学会比较不同基于树的回归模型（如回归树和随机森林回归）的准确度，并选择最适合你应用场景的回归模型。

## 引言

你正在一家承接各类客户项目的营销公司工作。你的团队接到一个项目，需要预测团队计划举办的黑色星期五促销活动的转化率。根据客户的定义，转化率是指实际购买产品的人数与最初通过访问网站注册获取促销信息的人数之比。你的第一反应是使用回归模型来预测转化率。然而，你拥有数百万行数据和数百列特征。在这种情况下，遇到多重共线性问题非常常见，即两个或多个特征实际上传达了相同的信息。这最终可能会影响模型的稳健性。这正是**递归特征消除（RFE）**等解决方案可以提供帮助的地方。

在上一章中，你学习了如何为回归建模准备数据，以及如何将线性回归应用于数据并解释结果。

在本章中，你将学习如何评估回归模型以判断其性能。具体来说，你将重点关注**平均绝对误差（MAE）**和**均方根误差（RMSE）**等指标。

你将在此基础上学习如何评估模型。掌握这项技能将帮助你为模型选择合适的特征，并根据MAE和RMSE值比较不同的模型。在本章后面，你将了解RFE，这是一种强大且常用的技术，用于仅选择与构建回归模型最相关的特征，从而去除冗余特征。最后，你将学习基于树的回归方法，以及它们为何有时能优于线性回归技术。

让我们开始本章的学习，首先了解如何评估回归模型的准确度。

## 评估回归模型的准确度

要评估回归模型，首先需要定义一些度量指标。用于评估回归模型的常见指标依赖于*残差*和*误差*的概念，它们量化了模型对特定数据点预测错误的程度。在接下来的章节中，你将首先了解残差和误差。然后，你将学习两种评估指标：MAE和RMSE，以及它们如何用于评估回归模型。

## 残差与误差

理解如何评估回归模型的一个重要概念是**残差**。残差是指模型预测值与数据点真实值之间的差值。可以将其理解为你的模型偏离某个特定值的程度。在下图中，我们可以看到一条最佳拟合（或回归）线，数据点散布在其上下。数据点与直线之间的距离表示预测值（$x_i, y_i$）与实际值（$x_i, y_j$）的偏离程度。这个差值被称为**残差**。直线以下的数据点将取负值，而直线以上的将取正值：

![](img/389bbabc92eedb1411d3fb01f85446d7_304_0.png)

残差被视为模型误差的估计，其中误差是数据生成背后的真实过程与模型之间的差异，或者换句话说，是实际值与预测值之间的差异。我们无法直接观察误差，因为我们不知道真实过程，因此，我们使用残差值作为对误差的最佳猜测。出于这个原因，误差和残差密切相关，并且经常可以互换使用。例如，如果你被要求构建一个机器学习模型来预测一个国家所有人的平均年龄，*误差*将意味着实际平均年龄与预测平均年龄之间的差异。然而，找到实际平均年龄将是一项艰巨的任务，因为你需要收集整个国家的数据。尽管如此，你可以通过计算该国部分人群年龄的平均值来对平均年龄做出最佳猜测。这个猜测随后可用于计算残差，从而作为误差。

此时，你可能会想，为什么我们需要任何其他评估指标？为什么不直接取残差的平均值呢？让我们通过一个例子来理解这一点。下表展示了一些物品的实际售价和机器学习模型预测的相同物品的售价（所有价格均为印度卢比）：

| 实际售价 | 预测售价 | 残差（=实际售价 – 预测售价） |
| :--- | :--- | :--- |
| 650 卢比 | 660 卢比 | -10 |
| 540 卢比 | 500 卢比 | 40 |
| 200 卢比 | 210 卢比 | -10 |
| 500 卢比 | 520 卢比 | -20 |
| 残差之和 | | 0 |
| 平均残差 = (残差之和) / (条目数) | | 0 |

图 6.2：平均残差计算

正如你在*图 6.2*中观察到的，平均残差为零；然而，请注意模型表现并不好。它偏离了每一个数据点。因此，我们确信误差是非零的。我们得到平均残差为零的原因是残差的负值和正值相互抵消了，因此我们必须采用残差的绝对值或平方值。这有助于只关注**残差的大小**。

让我们讨论两种最常用的评估指标——MAE和RMSE，它们都遵循我们在前一段讨论的逻辑。MAE和RMSE都不关注残差的正负号，而是将残差转换为大小，从而给出模型性能的正确估计。

## 平均绝对误差

有多种方法可以使用残差来评估模型。一种方法是简单地取所有残差的绝对值并计算平均值。这被称为**平均绝对误差（MAE）**，直观上可以理解为你的模型预测值与真实值之间预期的平均差异：

$$MAE = \frac{1}{n} \sum_{j=1}^{n} |y_j - \hat{y}_j|$$

图 6.3：计算模型MAE的公式

在上述公式中，$\mathbf{y}_j$ 是数据点 $\mathbf{j}$ 的结果变量的真实值，$\hat{\mathbf{y}}_j$ 是模型对该数据点的预测值。通过将这些项相减并取绝对值，我们得到残差。$\mathbf{n}$ 是数据点的数量，因此通过对所有数据点求和并除以 $\mathbf{n}$，我们得到绝对误差的平均值。

因此，**零**值意味着你的模型完美地预测了一切，而较大的值则意味着模型准确度较低。如果我们有多个模型，我们可以查看MAE，并优先选择值较低的模型。

我们可以使用scikit-learn库来实现MAE，如下所示：

- 1. 我们将从 **sklearn.metrics** 模块导入 **mean_absolute_error** 指标：

```
from sklearn.metrics import mean_absolute_error
```

- 2. 接下来，我们只需要用两个参数调用 **mean_absolute_error** 函数——**predictions**（预测值）和 **ground_truth**（真实值）：

```
MAE = mean_absolute_error(predictions, ground_truth)
```

MAE的一个问题是它对所有误差一视同仁。对于许多实际应用来说，小的误差是可以接受和预期的，而大的误差可能导致更大的问题。然而，使用MAE时，两个中等大小的误差可能加起来超过一个大误差。这意味着MAE可能更倾向于一个在大多数预测中相当准确但偶尔极不准确的模型，而不是一个在所有预测中误差更一致的模型。出于这个原因，一种常见的技术是使用**平方误差**而不是绝对误差。

## 均方根误差

正如我们之前讨论的，另一种只关注残差大小的方法是对其值进行平方，这有助于消除正负号。这个概念是RMSE指标的核心。在深入探讨该指标的细节之前，让我们先理解为什么需要取平方残差的平方根（正如其名称所示）。

通过对误差项进行平方处理，较大的误差会比那些加起来总和相同的小误差获得更大的权重。如果我们接着尝试优化**均方误差（MSE）**而不是平均绝对误差（MAE），我们最终会倾向于选择预测结果更一致的模型，因为那些大的误差会受到如此严厉的惩罚。下图说明了随着残差大小的增加，平方误差比绝对误差增长得更快：

| 残差 | 绝对误差 | 平方误差 |
| :--- | :---: | :---: |
| +1 或 -1 | 1 | 1 |
| +2 或 -2 | 2 | 4 |
| +3 或 -3 | 3 | 9 |
| +4 或 -4 | 4 | 16 |

图 6.4：平方误差与绝对误差的对比

然而，这样做的一个缺点是误差项变得更难解释。MAE 让我们了解预测值与真实值平均应该相差多少，而 MSE 则更难解释。例如，在前面的年龄预测问题中，假设年龄以年为单位，MSE 的单位将是“年平方”。你可以看到，说一个模型有 5 年平方的误差是多么难以理解。因此，通常取 MSE 的平方根，得到 RMSE，如下方公式所示：

$$RMSE = \sqrt{\frac{1}{n} \sum_{j=1}^{n} (y_j - \hat{y}_j)^2}$$

图 6.5：计算模型 RMSE 的公式

与 MAE 类似，我们可以使用 scikit-learn 库来实现 RMSE，如下所示：

- 1. 我们将从 `sklearn.metrics` 模块导入 `mean_squared_error` 度量：

```
from sklearn.metrics import mean_squared_error
```

- 2. 接下来，我们只需要用两个参数调用 `mean_squared_error` 函数——`predictions` 和 `ground_truth` 值：

```
RMSE = mean_squared_error(predictions, ground_truth)
```

既然我们已经详细讨论了 RMSE 和 MAE，现在是时候使用 scikit-learn 库来实现它们，并理解评估指标如何帮助理解模型性能了。我们还将使用相同的概念来比较移除一个预测变量（数据中的特征或列）对模型性能的影响。

## 练习 6.01：使用 MAE 和 RMSE 评估门店收入的回归模型

一家连锁店已经筛选出五个预测变量，认为它们会影响其一家门店的收入。这些变量是：竞争对手数量、该地区收入中位数、忠诚计划会员数量、该地区人口密度以及门店的营业年限。营销团队凭直觉认为，竞争对手数量可能不是影响收入的重要因素。你的任务是找出这种直觉是否正确。

在本练习中，你将使用 *第 5 章，使用线性回归预测客户收入* 中使用的门店位置收入数据，为构建的模型计算 MAE 和 RMSE。你将比较使用所有预测变量构建的模型与排除其中一个预测变量构建的模型。这将有助于理解该预测变量在解释数据中的重要性。如果移除某个特定预测变量导致性能大幅下降，这意味着该预测变量对模型很重要，不应被丢弃。

执行以下步骤以实现本练习的目标：

- 1. 导入 **pandas** 并使用它从 **location_rev.csv** 中的数据创建一个 DataFrame。将此 DataFrame 命名为 **df**，并使用 **head** 函数查看前五行：

```
import pandas as pd

df = pd.read_csv('location_rev.csv')
df.head()
```

> **注意**

你可以在以下链接获取 **location_rev.csv**：
[https://packt.link/u8vHg](https://packt.link/u8vHg)。如果你不是在存储 Jupyter notebook 的同一目录下运行 **read_csv** 命令，你需要指定正确的路径，而不是加粗显示的那个。

你应该看到以下输出：

| | revenue | num_competitors | median_income | num_loyalty_members | population_density | location_age |
|---|---|---|---|---|---|---|
| 0 | 42247.80 | 3.0 | 30527.57 | 1407.0 | 3302.0 | 12.0 |
| 1 | 38628.37 | 3.0 | 30185.49 | 1025.0 | 4422.0 | 11.0 |
| 2 | 39715.16 | 1.0 | 32182.24 | 1498.0 | 3260.0 | 12.0 |
| 3 | 35593.30 | 5.0 | 29728.65 | 2340.0 | 4325.0 | 10.0 |
| 4 | 35128.18 | 4.0 | 30691.17 | 847.0 | 3774.0 | 11.0 |

图 6.6：location_rev.csv 中数据的前五行

- 2. 从 **sklearn** 导入 **train_test_split**。将 **y** 变量定义为 **revenue**，将 **X** 定义为 **num_competitors**、**median_income**、**num_loyalty_members**、**population_density** 和 **location_age**：

```
from sklearn.model_selection import train_test_split

X = df[['num_competitors',
        'median_income',
        'num_loyalty_members',
        'population_density',
        'location_age']]

y = df['revenue']
```

- 3. 对数据执行训练集-测试集划分，使用 **random_state=15**，并将结果保存在 **X_train**、**X_test**、**y_train** 和 **y_test** 中：

```
X_train, X_test, y_train, y_test = train_test_split(
    X, y, random_state = 15)
```

- 4. 从 **sklearn** 导入 **LinearRegression**，并使用它对训练数据拟合一个线性回归模型：

```
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

- 5. 获取模型对 **X_test** 数据的预测，并将结果存储在名为 **predictions** 的变量中：

```
predictions = model.predict(X_test)
```

- 6. 你不必自己计算 RMSE 和 MAE，可以从 **sklearn** 导入函数来为你完成。请注意，**sklearn** 只包含计算 MSE 的函数，因此我们需要取该值的平方根来得到 RMSE（这就是 **0.5** 的由来）。使用以下代码计算 RMSE 和 MAE：

```
from sklearn.metrics import mean_squared_error, mean_absolute_error
print('RMSE: ' + str(mean_squared_error(predictions, y_test)**0.5))
print('MAE: ' + str(mean_absolute_error(predictions, y_test)))
```

这应该会产生以下值：

```
RMSE: 5133.736391468814
MAE: 4161.387875602789
```

- 7. 现在，从预测变量中移除 **num_competitors** 后重新构建模型，并评估新模型。通过从 **X_train** 和 **X_test** 中移除 **num_competitors** 来创建 **X_train2** 和 **X_test2** 变量。使用 **X_train2** 训练模型，并使用 **X_test2** 从该模型生成新的预测：

```
X_train2 = X_train.drop('num_competitors', axis=1)
X_test2 = X_test.drop('num_competitors', axis=1)

model.fit(X_train2, y_train)
predictions2 = model.predict(X_test2)
```

- 8. 计算新模型预测的 RMSE 和 MAE 并打印出来，如下所示：

```
print('RMSE: ' + str(mean_squared_error(predictions2, y_test)**0.5))
print('MAE: ' + str(mean_absolute_error(predictions2, y_test)))
```

这应该会产生以下输出：

```
RMSE: 5702.030002037039
MAE: 4544.416946418695
```

请注意，这两个值都高于我们为之前模型计算的值。这意味着从我们的模型中移除 `num_competitors` 增加了模型在测试集上的误差。换句话说，当模型包含 `num_competitors` 时，我们的模型更准确。因此，营销团队的直觉是不正确的。

因此，我们可以看到 MAE 和 RMSE 如何被用来确定哪些特征对模型很重要，哪些对性能影响很小，因此可以被省略。

在下一个活动中，你将把相同的概念应用于一个营销数据集，以找出最重要的变量。回想一下，找到重要的变量意味着不太重要的变量可以被丢弃，这将增加模型的鲁棒性并减少计算时间。

#### 活动 6.01：寻找预测营销活动响应的重要变量

你获得了一些关于公司营销活动的数据，其中对各种产品提供了折扣。你希望建立一个模型来预测对某个优惠的响应数量。它还应提供有关该优惠包含多少折扣（`offer_discount`）、该优惠覆盖了多少客户（`offer_reach`）以及营销团队为该优惠分配的代表优惠质量的值（`offer_quality`）的信息。你想建立一个准确但不包含不必要变量的模型。使用 RMSE 来评估当包含所有变量时模型的表现，并将其与从模型中移除每个变量时的情况进行比较。这将有助于找出预测营销活动响应数量的最重要变量。请遵循以下步骤：

| 响应值 | 提供折扣 | 提供质量 | 提供覆盖范围 |
|---|---|---|---|
| 0 | 4151.0 | 26.0 | 10.257680 | 31344.0 |
| 1 | 3397.0 | 35.0 | 15.194380 | 24016.0 |
| 2 | 3274.0 | 21.0 | 13.971468 | 28832.0 |
| 3 | 3426.0 | 27.0 | 6.054338 | 26747.0 |
| 4 | 5745.0 | 42.0 | 16.801365 | 46968.0 |

图 6.7：offer_responses 数据的前五行

> **注意**

你可以通过点击以下链接下载 **offer_responses.csv** 文件：[https://packt.link/M0wuH](https://packt.link/M0wuH)。

2. 从 **sklearn** 导入 **train_test_split**，并使用它将数据分割为训练集和测试集，其中 **responses** 作为 **y** 变量，其余所有列作为预测变量（**X**）。在进行训练-测试分割时，使用 **random_state=10**。

3. 从 **sklearn** 导入 **LinearRegression** 和 **mean_squared_error**。将模型拟合到训练数据（使用所有预测变量），在测试数据上获取模型的预测结果，并打印出在测试数据上计算得到的 RMSE。使用所有变量时的 RMSE 应约为 **966.2461828577945**。

4. 通过从 **X_train** 和 **X_test** 中删除 **offer_quality** 列，创建 **X_train2** 和 **X_test2**。使用 **X_train2** 和 **X_test2** 训练模型并评估其 RMSE。不包含 **offer_quality** 时的 RMSE 应约为 **965.5346123758474**。

5. 执行与*步骤 4*相同的步骤序列，但这次删除的是 **offer_discount** 而不是 **offer_quality**。不包含 **offer_discount** 时的 RMSE 应约为 **1231.6766556327284**。

6. 执行相同的步骤序列，但这次删除 **offer_reach**。不包含 **offer_reach** 时的 RMSE 应约为 1185.8456831644114。

> **注意**
本练习的解答可通过[此链接](#)找到。

## 使用递归特征消除进行特征选择

到目前为止，我们已经讨论了两个重要的评估指标——MAE 和 RMSE。我们还看到了如何借助 scikit-learn 库使用这些指标，以及这些指标值的变化如何可以作为特征重要性的指示器。然而，如果你有大量的特征，一次移除一个特征将变得非常繁琐，这就是 RFE（递归特征消除）发挥作用的地方。当数据集包含的特征（除我们想要预测的列之外的所有列）要么与目标列无关，要么与其他列相关时，如果使用所有特征进行模型训练，模型的性能可能会受到不利影响。让我们理解其背后的基本原理。

例如，假设你想根据产品的成本价、可用折扣、销售价格以及产品首次上市的日期来预测产品的销售数量。正如你所料，原始产品的上市日期不会影响产品的当前销售量。这意味着该特征（原始产品的上市日期）与目标列（产品销售量）无关。同样，如果销售价格和折扣信息已经可用，那么产品的成本价就成了一条冗余信息，这属于第二种情况的一个例子，即一列与其他列相关。

当一个或多个特征与目标列的相关性（两列之间的依赖关系）较低时，这意味着这些列不会为模型提供任何有用的信息。然而，如果我们在训练模型时仍然包含它们，模型将被迫（错误地）学习这些列对目标列有某种影响。这可能导致**过拟合**，即模型在训练数据集上表现非常好，但在测试数据集上表现不佳。

当特征之间具有高相关性时，也可能出现类似的情况。在这种情况下，模型会过度拟合相关列提供的冗余信息。为避免这种情况，建议在训练模型之前从数据集中移除无关列（与感兴趣的结果无关的变量）。

在本章中，我们将讨论一种强大的特征消除技术，称为 RFE。顾名思义，RFE 是一种递归技术，它通过一次移除一个特征并比较移除该特征对模型性能的影响来工作。基于这种比较，移除对模型性能影响最小（或正面影响最大）的特征，然后继续这个过程。你可能已经理解，这与我们在前一个练习中遵循的过程非常相似。在实现方面，RFE 是 scikit-learn 包的一部分，可以按如下方式使用：

1. 首先，从 scikit-learn 包导入 **RFE**：
2. 接下来，创建一个 RFE 实例，同时指定你想要选择的特征数量。例如，如果你想选择 **5** 个特征，你将使用以下代码：
3. 在训练数据集上拟合 RFE 模型：
4. 然后，你可以使用以下代码找出哪些列被 RFE 选中，哪些没有被选中：

```
from sklearn.feature_selection import RFE
```

```
rfe = RFE(estimator=LinearRegression(), n_features_to_select=5)
```

```
rfe.fit(X_train, y_train)
```

```
for featureNum in range(X_train.shape[1]):
    # If feature was selected
    if rfe.support_[featureNum] == True:
        # Print feature name and rank
        print("Feature: {}, Rank:{}"\n              .format(X_train.columns[featureNum],\n                      rfe.ranking_[featureNum]))
```

你将得到以下输出：

```
Feature: offer_quality, Rank:1 Feature: offer_discount, Rank:1 Feature: offer_reach, Rank:1
```

现在，让我们在下一个练习中获得一些使用 RFE 的实践经验。我们将在下一个练习中重用我们在这里学习的 RFE 代码。

## 练习 6.02：使用 RFE 进行特征选择

在本练习中，你获得了不同位置商店的收入数据，以及 **20scores.csv** 文件中基于内部指标的一系列 20 个分数。你没有被告知这些分数的含义，但被要求构建一个预测模型，该模型在不牺牲预测位置收入能力的前提下，尽可能少地使用这些分数。

> **注意**

你可以在以下链接获取 **20scores.csv** 文件：
https://packt.link/KfBrK。

1. 导入 **pandas**，将 **20scores.csv** 中的数据读取到名为 **df** 的 DataFrame 中，并使用 **head** 函数显示数据的前五行：

```
import pandas as pd

df = pd.read_csv('20scores.csv')
df.head()
```

> **注意**

请确保根据 CSV 文件在你系统上的位置更改路径（加粗部分）。如果你从存储 CSV 文件的同一目录运行 Jupyter notebook，你可以无需任何修改直接运行前面的代码。

你应该看到以下输出：

| | 收入 | 分数0 | 分数1 | 分数2 | 分数3 | 分数4 | 分数5 | 分数6 | 分数7 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 30698.74 | 0.067763 | 1.762772 | 0.211119 | 0.619655 | -1.586284 | 0.051320 | -0.529940 | -0.177908 |
| 1 | 46813.75 | 0.943657 | -0.696100 | 3.503075 | 1.323145 | -0.579567 | -1.379598 | 0.013465 | 1.061996 |
| 2 | 39493.35 | -0.070838 | -1.817580 | -0.156724 | -0.159741 | -1.564338 | -0.817489 | 0.125174 | -1.053015 |
| 3 | 48130.55 | -0.133306 | 0.815997 | 2.261204 | 0.794839 | -0.947440 | 0.049189 | -0.042403 | 1.657086 |
| 4 | 35129.09 | 0.452780 | 1.529394 | 0.085364 | -0.787245 | 1.351148 | -0.340774 | 0.354099 | -0.319731 |

图 6.8：20scores.csv 数据的前五行

> **注意**
上图并未包含 DataFrame 的所有列。
该图仅用于演示目的。

2. 从数据中提取目标变量（**y**）和预测变量（**X**）：

```
x_cols = df.columns[1:]
X = df[x_cols]

y = df['revenue']
```

3. 导入 **train_test_split** 并使用 **random_state=10** 对数据进行训练-测试分割，将收入存储在 **y** 变量中，所有其他特征存储在 **X** 变量中：

```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split\n                                (X, y, random_state = 10)
```

4. 从 **sklearn** 导入 **LinearRegression**，并在训练数据上拟合一个线性回归模型：

```
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

## 5. 使用以下代码查看模型的系数：

```python
model.coef_
```

你应该得到以下结果：

```
array([ 3.10465458e+01,  1.35929333e+00, -1.71996170e+01, -4.26396854e+00,
       -4.56514104e+00,  2.71178012e+01,  1.12523398e+01, -9.62768549e+00,
        1.28097189e+01, -3.82102937e+01, -3.92691076e+00, -4.49267755e+00,
        9.12581579e+03,  2.81237962e+01,  1.26722148e+01,  1.99096955e+01,
       -1.73401880e+01,  3.77047162e+03, -7.57356369e+00,  4.99844116e+03]))
```

**图 6.9：模型的系数**

请注意，所有这些值都是非零的。因此，模型使用了所有变量。

## 6. 现在从 **sklearn** 中导入 **RFE**。使用 **LinearRegression** 模型作为估计器，RFE 将在每次迭代中使用它。此外，你需要指定要选择的特征数量。目前，只保留五个特征：

```python
from sklearn.feature_selection import RFE
rfe = RFE(estimator=LinearRegression(), n_features_to_select=5)
```

## 7. 使用以下命令，在训练数据上训练你在上一步创建的 RFE 模型：

```python
rfe.fit(X_train, y_train)
```

这将提供以下输出：

```
RFE(estimator=LinearRegression(copy_X=True, fit_intercept=True,
    n_jobs=None, normalize=False), n_features_to_select=5, step=1,
    verbose=0)
```

> **注意**
输出可能因系统而异。

## 8. 打印由 RFE 选出的列及其排名：

```python
for featureNum in range(X_train.shape[1]):
    # If feature was selected
    if rfe.support_[featureNum] == True:
        # Print feature name and rank
        print("Feature: {}, Rank: {}".format(X_train.columns[featureNum],
              rfe.ranking_[featureNum]))
```

此代码的输出如下：

```
Feature: score0, Rank: 1
Feature: score9, Rank: 1
Feature: score12, Rank: 1
Feature: score17, Rank: 1
Feature: score19, Rank: 1
```

请注意，RFE 只选择了五个特征，并且所有这些特征都被赋予了排名 **1**，这意味着 RFE 认为这五个特征同等重要。

## 9. 利用上述信息，现在创建一个仅包含 RFE 选定列的精简数据集：

```python
X_train_reduced = X_train[X_train.columns[rfe.support_]]
X_test_reduced = X_test[X_train.columns[rfe.support_]]
```

## 10. 接下来，使用精简后的训练数据集来拟合一个新的线性回归模型：

```python
rfe_model = LinearRegression()
rfe_model.fit(X_train_reduced, y_train)
```

## 11. 从 **sklearn** 导入 **mean_squared_error**，并用它来计算线性回归模型在测试数据上的 RMSE：

```python
from sklearn.metrics import mean_squared_error

predictions = model.predict(X_test)
print(mean_squared_error(predictions, y_test)**0.5)
```

输出应类似于 **491.78833768572633**。

## 12. 类似地，计算在*步骤 9*中生成的模型在测试数据上的 RMSE：

```python
rfe_predictions = rfe_model.predict(X_test_reduced)
print(mean_squared_error(rfe_predictions, y_test)**0.5)
```

输出应类似于 **487.6184171986599**。

你可以观察到，尽管使用 RFE 获得的精简数据集只有五个特征，但其 RMSE 低于使用所有特征的线性模型。这表明，即使通过移除变量极大地简化了模型，它也没有损失任何预测能力。

在下一个活动中，我们将使用 RFE 来找出预测客户消费的前三个特征。这将让你了解如何在通常存在大量列的营销问题中使用 RFE。

#### 活动 6.02：使用 RFE 选择特征以预测客户消费

你获得了关于不同客户的以下信息（特征）：

- **prev_year_spend**：他们在上一年的消费金额
- **days_since_last_purchase**：自上次购买以来的天数
- **days_since_first_purchase**：自首次购买以来的天数
- **total_transactions**：总交易次数
- **age**：客户的年龄
- **income**：客户的收入
- **engagement_score**：客户参与度得分，这是一个基于客户对先前营销活动的参与情况创建的分数。

你需要调查这些特征中哪些与客户当年的消费（**cur_year_spend**）相关。你还需要创建一个简单的线性模型来描述这些关系。

请遵循以下步骤：

1. 导入 **pandas**，使用它读取 **customer_spend.csv** 中的数据，并使用 **head** 函数查看数据的前五行。输出应如下所示：

| cur_year_spend | prev_year_spend | days_since_last_purchase | days_since_first_purchase |
|---|---|---|---|
| 5536.46 | 1681.26 | 7 | 61 |
| 871.41 | 1366.74 | 12 | 34 |
| 2046.74 | 1419.38 | 10 | 81 |
| 4662.70 | 1561.21 | 12 | 32 |
| 3539.46 | 1397.60 | 17 | 72 |

图 6.10：customer_spend.csv 的前五行

> **注意**
你可以通过点击以下链接下载 **customer_spend.csv** 文件：[https://packt.link/tKJn8](https://packt.link/tKJn8)。

2. 使用 **sklearn** 中的 **train_test_split** 将数据分割为训练集和测试集，设置 **random_state=100**，并将 **cur_year_spend** 作为 **y** 变量。
3. 使用 RFE 获取三个最重要的特征，并仅使用选定的列获得训练集和测试集的精简版本。
4. 在精简后的训练数据集上训练一个线性回归模型，并计算测试数据集上的 RMSE 值。

RMSE 值应约为 **1075.9083016269915**。

> **注意**
此活动的解决方案可通过[此链接](https://packt.link/tKJn8)找到。

## 基于树的回归模型

在前面的活动中，你已经能够识别出可用于预测客户消费的三个最重要的特征。现在，想象一下通过逐个移除每个特征并找出 RMSE 来做同样的事情。RFE 旨在通过内部处理来消除遍历每个特征的冗余任务，而无需用户手动费力去做。

到目前为止，我们已经介绍了线性回归模型。现在是时候更进一步，讨论一些基于树的回归模型了。

线性模型并非唯一的回归模型类型。另一种强大的技术是使用**回归树**。回归树基于**决策树**的概念。决策树有点像流程图，在每一步，你都会询问一个变量是大于还是小于某个值。*经过*几个这样的步骤后，你到达树的末端，并获得预测值的答案。下图说明了回归树的工作原理。例如，如果你想预测一个身高 1.7 米、体重 80 公斤的人的年龄，那么使用回归树（左侧），由于身高小于 1.85 米，你将沿着左分支走。同样，由于体重小于 90 公斤，你将沿着左分支走，最终到达 18。这意味着这个人的年龄是 18 岁：

![](img/389bbabc92eedb1411d3fb01f85446d7_321_0.png)

决策树很有趣，因为它们可以捕捉到线性回归可能遗漏或捕捉不佳的数据趋势。线性模型假设预测变量和结果之间存在简单的线性关系，而回归树则产生更复杂的函数，可以更准确地拟合某些类型的关系。

在 scikit-learn 中的实现与线性回归模型相同，唯一的区别是这次不是导入 **LinearRegression**，而是需要导入 **DecisionTreeRegressor**，如下所示：

```python
from sklearn.tree import DecisionTreeRegressor
```

然后你可以创建一个决策树回归器的实例。在下面的代码中，你可以根据需要更改树的最大深度：

```python
tree_model = DecisionTreeRegressor(max_depth=2)
```

回归树的一个重要参数是*树的最大深度*。允许的树深度越大，它能建模的关系就越复杂。虽然这听起来是件好事，但选择过高的最大深度可能导致模型对数据过拟合。事实上，过拟合的倾向是回归树最大的缺点之一。这就是随机森林派上用场的地方。

## 随机森林

为了克服过拟合问题，我们不再训练单棵树来寻找数据中的模式，而是在数据的随机子集上训练多棵树。然后，对这些树的预测结果取平均值，从而得到最终预测。以这种方式将多棵树组合起来的方法被称为**随机森林**。人们发现，这种技术能够克服与回归树相关的许多弱点。下图展示了一个树模型集成，其中每个模型的预测结果都被平均，以产生集成的预测。我们看到，**n** 棵树在数据的随机子集上进行训练。然后，这些树预测结果的平均值就是所需的预测：

![](img/389bbabc92eedb1411d3fb01f85446d7_323_0.png)

随机森林基于创建**集成**的思想，即组合多个模型以产生单一预测。这是一种强大的技术，通常能带来非常好的结果。就随机森林而言，以这种方式创建回归树集成已被证明不仅能减少过拟合，还能在各种场景中产生非常好的预测。

与上一节讨论的回归树类似，可以在 scikit-learn 库的帮助下，按照以下步骤创建随机森林。

首先，从 scikit-learn 模块导入 **RandomForestRegressor**：

```
from sklearn.module import RandomForestRegressor
```

然后，你可以创建一个随机森林回归器的实例。在下面的代码中，你可以根据需要更改随机森林中树的最大深度：

```
forest_model = RandomForestRegressor(max_depth=2)
```

由于基于树的方法和线性回归在拟合数据的方式上差异巨大，它们通常在不同的情况下表现良好。当数据中的关系是线性（或接近线性）时，线性模型往往能产生更准确的预测，并且易于解释。当关系更复杂时，基于树的方法可能表现更好。例如，一家公司获得的利润与其投放的每则广告获得的利润之间是线性关系。如果每则广告的利润翻倍，公司的总利润也会翻倍。然而，广告数量与利润之间不一定遵循线性关系，因为你可能有100则广告表现不佳，而只有一则广告表现非常好。这是一种复杂的，或非线性的关系。测试每种方法并选择最适合的模型，需要根据预测准确性（例如使用 RMSE 这样的指标）来评估模型。选择最终取决于你所处理的数据。

例如，如果你在数据分析的初始阶段（假设你注意到数据点大致遵循一条线性曲线）意识到线性模型能够准确拟合数据，那么最好选择线性回归模型，而不是更复杂的基于树的回归模型。在最坏的情况下，你可以尝试两种方法，并选择最准确的那一个。

现在，是时候运用我们学到的技能，使用基于树的回归模型，根据客户的年龄来预测他们的消费了。

## 练习 6.03：使用基于树的回归模型捕捉非线性趋势

在这个练习中，你将研究一个非常简单的数据集，其中包含客户消费和年龄的数据。你想弄清楚客户的消费习惯如何随年龄变化，以及不同的模型能在多大程度上捕捉这种关系。拥有这样的模型可以帮助你为不同年龄段的客户构建特定的网站模式，因为你将能够推荐适合客户消费水平的产品。

执行以下步骤以实现本练习的目标：

1. 导入 **pandas** 并使用它读取 **age_spend.csv** 中的数据。使用 **head** 函数查看数据的前五行：

```
import pandas as pd

df = pd.read_csv('age_spend.csv')
df.head()
```

> **注意**
请确保根据 CSV 文件在你系统上的位置更改路径（加粗部分）。如果你从存储 CSV 文件的同一目录运行 Jupyter notebook，你可以直接运行前面的代码而无需任何修改。

你的输出将如下所示：

| | spend | age |
|---|---|---|
| **0** | 2725.0 | 20.0 |
| **1** | 3010.0 | 38.0 |
| **2** | 2782.0 | 25.0 |
| **3** | 2809.0 | 31.0 |
| **4** | 2774.0 | 54.0 |

图 6.13：age_spend 数据的前五行

> **注意**
你可以从以下链接下载 **age_spend.csv** 文件：
https://packt.link/NxEiK。

2. 从数据中提取目标变量（**y**）和预测变量（**X**）：

```
X = df[['age']]

y = df['spend']
```

3. 从 **sklearn** 导入 **train_test_split**，并使用它对数据进行训练集-测试集划分，设置 **random_state=10**，其中 **y** 是消费，**X** 是年龄：

```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, random_state = 10)
```

4. 从 **sklearn** 导入 **DecisionTreeRegressor**，并将两个决策树拟合到训练数据上，一个设置 **max_depth=2**，另一个设置 **max_depth=5**：

```
from sklearn.tree import DecisionTreeRegressor

max2_tree_model = DecisionTreeRegressor(max_depth=2)
max2_tree_model.fit(X_train,y_train)

max5_tree_model = DecisionTreeRegressor(max_depth=5)
max5_tree_model.fit(X_train,y_train)
```

5. 从 **sklearn** 导入 **LinearRegression**，并将一个线性回归模型拟合到训练数据上，如下所示：

```
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train,y_train)
```

你将得到以下输出：

```
LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None,
                normalize=False)
```

> **注意**
输出可能因系统而异。

6. 从 **sklearn** 导入 **mean_squared_error**。对于线性模型和两个回归树模型，获取模型对测试集的预测，并使用这些预测计算 RMSE。使用以下代码：

```
from sklearn.metrics import mean_squared_error

linear_predictions = model.predict(X_test)
print('Linear model RMSE: ' + str(mean_squared_error(linear_predictions, y_test)**0.5))

max2_tree_predictions = max2_tree_model.predict(X_test)
print('Tree with max depth of 2 RMSE: ' + str(mean_squared_error(max2_tree_predictions, y_test)**0.5))

max5_tree_predictions = max5_tree_model.predict(X_test)
print('tree with max depth of 5 RMSE: ' + str(mean_squared_error(max5_tree_predictions, y_test)**0.5))
```

你应该得到线性模型和最大深度分别为 2 和 5 的决策树模型的 RMSE 值：**159.07639273785358**、**125.1920405443602** 和 **109.73376798374653**。

请注意，线性模型的误差最大，最大深度为 2 的决策树表现更好，而最大深度为 5 的决策树在三者中误差最低。

7. 导入 **matplotlib**。创建一个名为 **ages** 的变量，用于存储一个包含从 18 到 70 岁年龄的单列 DataFrame，以便我们可以让模型对所有这些年龄给出预测：

```
import matplotlib.pyplot as plt
%matplotlib inline

ages = pd.DataFrame({'age':range(18,70)})
```

8. 创建一个包含测试数据的散点图，并在其上绘制线性回归模型对年龄范围的预测。使用 **color='k'** 和 **linewidth=5** 进行绘制，以便更容易观察：

```
plt.scatter(X_test.age.tolist(), y_test.tolist(), color='gray')
plt.plot(ages,model.predict(ages), color='k', linewidth=5, label="Linear Regression")
plt.xlabel("age")
plt.ylabel("spend")
plt.show()
```

> **注意**

在*步骤 8、9、10、13 和 14*中，属性 **color**（加粗部分）的值 **gray** 和 **k** 用于生成灰度图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

下图显示了线性回归模型在 **age** 范围内的预测，绘制在实际数据点之上：

![](img/389bbabc92eedb1411d3fb01f85446d7_328_0.png)

图 6.14：线性回归模型的预测

你可以看到，线性回归模型仅显示出一条横跨各年龄段的平直线；它无法捕捉到40岁左右的人群消费更高，而比40岁年轻或年长的人群消费更低这一事实。

9.  使用测试数据创建另一个散点图，这次将 **max2_tree** 模型的预测结果绘制在上方，使用 **color='k'** 和 **linewidth=5**：

```python
plt.scatter(X_test.age.tolist(), y_test.tolist(), color='gray')
plt.plot(ages, max2_tree_model.predict(ages),
         color='k', linewidth=5, label="Tree with max depth 2")
plt.xlabel("age")
plt.ylabel("spend")
plt.show()
```

下图展示了最大深度为 **max_depth** 2 的回归树模型在 **age** 范围内的预测结果，绘制在实际数据点之上：

![](img/389bbabc92eedb1411d3fb01f85446d7_329_0.png)

图 6.15：最大深度为 2 的回归树模型的预测结果

这个模型在捕捉关系方面做得更好，尽管它没有捕捉到最年长或最年轻人群的急剧下降。

10. 使用测试数据再创建一个散点图，这次将 **max5_tree** 模型的预测结果绘制在上方，使用 **color='k'** 和 **linewidth=5**：

```python
plt.scatter(X_test.age.tolist(), y_test.tolist(), color='gray')
plt.plot(ages, max5_tree_model.predict(ages), color='k',
         linewidth=5, label="Tree with max depth 5")
plt.xlabel("age")
plt.ylabel("spend")
plt.show()
```

下图展示了最大深度为 **max_depth** 5 的回归树模型在 **age** 范围内的预测结果，绘制在实际数据点之上：

![](img/389bbabc92eedb1411d3fb01f85446d7_330_0.png)

图 6.16：最大深度为 5 的回归树模型的预测结果

这个模型在捕捉关系方面做得更好，恰当地捕捉到了最年长或最年轻人群的急剧下降。

11. 现在让我们对相同的数据执行随机森林回归。从 **sklearn** 导入 **RandomForestRegressor**。拟合两个随机森林模型，设置 **random_state=10**，一个 **max_depth=2**，另一个 **max_depth=5**，并分别保存为 **max2_forest_model** 和 **max5_forest_model**：

```python
from sklearn.ensemble import RandomForestRegressor

max2_forest_model = RandomForestRegressor
                    (max_depth=2, random_state=10)
max2_forest_model.fit(X_train, y_train)

max5_forest_model = RandomForestRegressor
                    (max_depth=5, random_state=10)
max5_forest_model.fit(X_train, y_train)
```

你将得到以下输出：

```
RandomForestRegressor(max_depth=5, random_state=10)
```

12. 使用以下代码计算并打印两个随机森林模型的 RMSE：

```python
max2_forest_predictions = max2_forest_model.predict(X_test)
print('Max depth of 2 RMSE: ' +
      str(mean_squared_error(max2_forest_predictions,
                             y_test)**0.5))

max5_forest_predictions = max5_forest_model.predict(X_test)
print('Max depth of 5 RMSE: ' +
      str(mean_squared_error(max5_forest_predictions,
                             y_test)**0.5))
```

对于最大深度分别为 2 和 5 的随机森林模型，应获得以下 RMSE 值：**115.51279667457273** 和 **109.61188562057568**。请注意，这些值可能存在细微差异。

根据获得的 RMSE 值，我们可以看到随机森林模型的表现优于相同深度的回归树模型。此外，所有基于树的回归模型都优于线性回归模型。

13. 使用测试数据创建另一个散点图，这次将 **max2_forest_model** 模型的预测结果绘制在上方，使用 **color='k'** 和 **linewidth=5**：

```python
plt.scatter(X_test.age.tolist(), y_test.tolist(), color='gray')
plt.plot(ages, max2_forest_model.predict(ages), color='k',
         linewidth=5, label="Forest with max depth 2")
plt.xlabel("age")
plt.ylabel("spend")
plt.show()
```

下图展示了最大深度为 **max_depth** 2 的随机森林模型在 **age** 范围内的预测结果，绘制在实际数据点之上：

![](img/389bbabc92eedb1411d3fb01f85446d7_332_0.png)

图 6.17：最大深度为 2 的随机森林模型的预测结果

我们可以看到，这个模型比决策树更好地捕捉了数据趋势，但仍然没有完全捕捉到我们范围两端（非常高或非常低）的趋势。

14. 使用测试数据创建另一个散点图，这次将 **max5_forest_model** 模型的预测结果绘制在上方，使用 **color='k'** 和 **linewidth=5**：

```python
plt.scatter(X_test.age.tolist(), y_test.tolist(), color='gray')
plt.plot(ages, max5_forest_model.predict(ages), color='k',
         linewidth=5, label="Forest with max depth 5")
plt.xlabel("age")
plt.ylabel("spend")
plt.show()
```

下图展示了最大深度为 **max_depth** 5 的随机森林模型在 **age** 范围内的预测结果，绘制在实际数据点之上：

![](img/389bbabc92eedb1411d3fb01f85446d7_333_0.png)

图 6.18：最大深度为 5 的随机森林模型的预测结果

同样，在这个模型中，更大的最大深度在捕捉关系方面做得更好，恰当地捕捉到了最年长和最年轻人群的急剧下降。

前面的结果可以很容易地组合在一起，创建此处显示的图表，该图表很好地比较了在训练随机森林模型时使用不同的 `max_depth` 属性的效果。

用于生成该图的代码如下：

```python
plt.figure(figsize=(12,8))
plt.scatter(X_test.age.tolist(), y_test.tolist())
plt.plot(ages, model.predict(ages), color='r', linewidth=5,
         label="Linear Regression")
plt.plot(ages, max2_tree_model.predict(ages), color='g',
         linewidth=5, label="Tree with max depth 2")
plt.plot(ages, max5_tree_model.predict(ages), color='k',
         linewidth=5, label="Tree with max depth 5")
plt.plot(ages, max2_forest_model.predict(ages), color='c',
         linewidth=5, label="Forest with max depth 2")
plt.plot(ages, max5_forest_model.predict(ages), color='m',
         linewidth=5, label="Forest with max depth 5")
plt.legend()
plt.xlabel("age")
plt.ylabel("spend")
plt.show()
```

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_335_0.png)

**图 6.19：训练随机森林模型时使用不同 max_depth 值的比较**

在这个练习中，你看到由于数据是非线性的，基于树的模型优于线性回归模型。在基于树的模型中，随机森林模型的 RMSE 值最低。你还看到，通过将最大深度从 2 增加到 5，曲线开始更紧密地拟合训练数据集。你将在后面的章节中详细探讨这部分内容。你还看到，对于年龄在 20 到 40 岁之间的人，总支出随年龄增长而增加；然而，对于年龄超过 50 岁的人，趋势则完全相反。

现在，让我们利用目前获得的知识，构建一个回归模型，根据给定的用户数据预测客户支出。你将再次需要拟合不同类型的回归模型，并从中选择最佳模型。

## 活动 6.03：基于人口统计数据构建最佳客户支出回归模型

你获得了客户在你企业的支出数据以及每位客户的一些基本人口统计数据（年龄、收入和受教育年限）。你需要构建一个尽可能好的预测模型，能够根据这些人口统计因素预测给定客户将在你企业的支出。以下是解决此活动的高级步骤：

1.  导入 **pandas**，将 **spend_age_income_ed.csv** 中的数据读入 DataFrame，并使用 **head** 函数查看数据的前五行。输出应如下所示：

| spend | age | income | years_of_education |
|---|---|---|---|
| 0 | 3304.0 | 36.0 | 45125.0 | 12 |
| 1 | 3709.0 | 43.0 | 41695.0 | 10 |
| 2 | 3305.0 | 47.0 | 39253.0 | 17 |
| 3 | 2170.0 | 33.0 | 32384.0 | 13 |
| 4 | 2113.0 | 30.0 | 33182.0 | 10 |

图 6.20：spend_age_income_ed 数据的前五行

> **注意**
你可以通过以下链接获取 **spend_age_income_ed.csv** 文件：https://packt.link/LGGyB。

2.  使用 **random_state=10** 进行训练测试集划分。
3.  将线性回归模型拟合到训练数据。
4.  将两个回归树模型拟合到数据，一个 **max_depth=2**，另一个 **max_depth=5**。
5.  将两个随机森林模型拟合到数据，一个 **max_depth=2**，另一个 **max_depth=5**，两者均设置 **random_state=10**。
6.  计算并打印所有五个模型在测试数据上的 RMSE。

下表总结了所有模型的预期输出。你得到的值可能与这些预期值不完全匹配，可能会有5%以内的偏差。

| 模型 | RMSE |
|---|---|
| 线性模型 | 348.19771532747865 |
| 最大深度为2的决策树 | 268.51069264082935 |
| 最大深度为5的决策树 | 125.53257106419696 |
| 最大深度为2的随机森林 | 267.88627970886233 |
| 最大深度为5的随机森林 | 115.88545042221628 |

图6.21：所有五个模型的预期输出

> **注意**

本活动的解决方案可通过[此链接](this link)找到。

## 总结

在本章中，我们学习了如何评估回归模型。我们使用残差来计算MAE和RMSE，然后使用这些指标来比较模型。我们还学习了RFE以及它如何用于特征选择。我们看到了特征消除对MAE和RMSE指标的影响，并将其与模型的鲁棒性联系起来。我们运用这些概念验证了在我们的案例研究中，关于“竞争对手数量”特征重要性的直觉是错误的。最后，我们学习了基于树的回归模型，并研究了它们如何拟合线性回归无法处理的一些非线性关系。我们看到了随机森林模型如何能够比回归树模型表现更好，以及增加最大树深度对模型性能的影响。我们运用这些概念来建模人们随年龄变化的消费行为。

在下一章中，我们将学习分类模型，这是监督学习模型的另一种主要类型。

# 7

## 监督学习：预测客户流失

**概述**

在本章中，你将使用逻辑回归执行分类任务，并实现最广泛使用的数据科学流程——**获取、清洗、探索、建模**和**解释**（OSEMN）。你将通过执行数据探索来解释目标变量和解释变量之间的关系。这反过来将有助于为构建预测模型选择特征。你将运用这些概念来训练你的流失模型。你还将执行逻辑回归作为基线模型来预测客户流失。

## 引言

公司的成功在很大程度上取决于其吸引新客户同时留住现有客户的能力。**流失**指的是公司客户停止使用其产品并离开公司的情况。流失可以是任何情况——员工从公司流失、客户从移动订阅中流失等等。预测客户流失对组织很重要，因为获取新客户很容易，但留住他们则更困难。同样，高员工流失率也会影响公司，因为公司在培养人才上花费了巨额资金。此外，拥有高留存率的组织受益于持续增长，这也可能带来现有客户的高推荐率。流失预测是机器学习最常见的用例之一。

你在前面的章节中学习了监督学习，并获得了解决回归问题的实践经验。当涉及到预测客户流失时，你会发现大多数用例都涉及监督分类任务。这就是为什么你将从学习分类问题开始本章。然后你将学习逻辑回归算法。你不仅会理解这个算法背后的直觉，还会理解它的实现。接下来，你将看到如何组织数据来构建流失模型，然后探索数据以查看是否可以从中得出统计推断。你将找出构建流失模型的重要特征，最后，你将应用逻辑回归来预测客户流失。在整个章节中，你将通过一个客户流失预测的案例研究来理解和实现前面的概念。到本章结束时，你将构建一个模型，该模型可以根据客户的某些属性预测客户流失的可能性。

## 分类问题

考虑这样一种情况：你被要求构建一个模型来预测客户购买的产品是否会被退回。由于我们到目前为止一直专注于回归模型，让我们试着想象一下它们是否适合这里。回归模型将输出连续值（例如，0.1、100、100.25等），但在我们的案例研究中，我们只有两个输出值——产品将被退回，或者不会被退回。在这种情况下，除了这两个值，所有其他值都是不正确/无效的。虽然我们可以说*产品退回*可以被视为值**0**，*产品未退回*可以被视为值**1**，但我们仍然无法定义1.5的值意味着什么。

在这样的场景中，分类模型就派上用场了。分类问题是机器学习问题中最常见的类型。分类任务与回归任务的不同之处在于，在分类任务中，我们预测一个离散的类别标签（例如，产品将被退回，或不会被退回），而在回归的情况下，我们预测连续值（例如，房屋的价格、人的年龄等）。分类问题和回归问题之间的另一个显著区别在于性能指标的选择。对于分类问题，准确率通常被选为性能指标，而在回归的情况下，均方根误差相当常见。

分类问题有许多重要的业务用例，其中因变量（也称为目标变量，即我们试图预测的值）是离散的，例如*流失*或*欺诈检测*。在这些情况下，响应变量只有两个值，即流失或不流失，欺诈或不欺诈。例如，假设我们想预测客户在签订移动服务合同后是否会流失（$y = 1$）或不会流失（$y = 0$）。这里，客户流失的概率表示为 $\mathbf{p} = \mathbf{P} (\mathbf{Churn})$，可能的解释变量 $x$ 包括账户年龄、当前账单金额和平均逾期天数（即一个人错过付款的平均天数）。下图说明了监督分类任务的工作原理：

![](img/389bbabc92eedb1411d3fb01f85446d7_342_0.png)

作为监督者，我们向模型提供变量（**x**, **y**），让模型计算参数theta（θ）。这个参数是从训练数据中学习到的，也被称为**系数**。**x** 包括解释变量，**y** 是我们提供给模型的目标标签，以便模型学习参数。利用这些，模型产生一个函数 **h** (**θ**)，它将输入 **x** 映射到预测 **h**(**x**)。

对于流失预测案例研究，**x** 将指代客户的属性，这些属性将被输入到映射函数 **h** (**θ**) 中，以预测客户流失的可能性（目标变量 **y**）。

分类问题通常可以分为两种类型：

- **二元分类**：目标变量只能有两个类别值或类别。例如，给定一张图像，将其分类为猫或不是猫。
- **多类分类**：目标变量可以有多个类别。例如，给定一张图像，将其分类为猫、狗、兔子或鸟。

既然我们已经了解了监督分类任务的基础知识，让我们从学习分类中常用的基线模型——逻辑回归开始。

## 理解逻辑回归

**逻辑回归**是最广泛使用的分类方法之一，当数据线性可分时效果良好。逻辑回归的目标是将线性回归的输出压缩到类别0和1。让我们首先理解名称中的“回归”部分，以及为什么尽管名为逻辑回归，它却是一个分类模型。

## 重温线性回归

在线性回归的情况下，我们的映射函数如下：

$$h_{\theta}(x) = \theta_0 + \theta_1 * x$$

**图7.2：线性回归方程**

这里，**x** 指代输入数据，$\theta_0$ 和 $\theta_1$ 是从训练数据中学习到的参数。

此外，在线性回归的情况下，需要最小化的代价函数是**均方根误差（RMSE）**，我们在前面的章节中讨论过。

这种方法对于连续数据效果很好，但当我们遇到分类目标变量（例如 **0** 或 **1**）时，问题就出现了。当我们尝试使用线性回归来预测目标变量时，我们可能得到一个介于 $-\infty$ 到 $+\infty$ 之间的值，而这并非我们所需。既然我们已经知道为什么线性回归不能用于分类任务，接下来让我们理解逻辑回归如何作为分类模型使用。

## 逻辑回归

如果响应变量具有二元值，线性回归的假设在以下情况下不再成立：

- 自变量与预测变量之间的关系不是线性的。
- 误差项是异方差的。回想一下，异方差意味着误差项的方差在整个 $x$（输入数据）范围内并不相同。
- 误差项不服从正态分布。

如果我们忽略这些违规情况继续进行，结果将是：

- 预测的概率可能大于1或小于0。
- 自变量的影响程度可能被低估。

使用逻辑回归，我们关注的是将响应变量的均值 **p** 建模为解释变量 **x** 的函数，即一个基于**优势比**的概率模型。优势比是两个概率的比值——事件发生的概率与事件不发生的概率。高优势比意味着事件发生的可能性很高。同样，很少发生的事件将具有低优势比。一个利用优势比概念的简单逻辑回归模型公式如下：

$$logit(p) = log\left(\frac{p}{1-p}\right) = \theta_0 + \theta_1 * x_1 + \theta_2 * x_2 + \theta_3 * x_3 ...$$

其中，$p$ 是事件 $y$ 发生的概率，$p(y = 1)$

$\frac{p}{1-p}$ 是优势比

$log\left(\frac{p}{1-p}\right)$ 是对数优势，或称为 logit

图 7.3：简单逻辑回归模型公式

使用逻辑回归，我们仍然使用线性回归公式。但是，我们将使用 sigmoid 函数将线性函数的输出压缩到 0 和 1 之间的范围。sigmoid 函数是 logit 函数的反函数：

$$p = g(z) = \frac{1}{1 + e^{-z}}$$

图 7.4：Sigmoid 函数

这里，**z** 是任意实数。

将线性方程的输出压缩如下：

$$linear\ function:\ h_{\theta}(x) = \theta_0 + \theta_1 * x_1 + \theta_2 * x_2 + \theta_3 * x_3 \dots$$
$$taking\ (\theta_0 + \theta_1 * x_1 + \theta_2 * x_2 + \theta_3 * x_3 \dots)\ as\ \theta^T x$$
$$g(\theta^T x) = \frac{1}{1 + e^{-\theta^T x}}$$

图 7.5：使用 sigmoid 压缩线性方程的输出

这里，我们取 **h<sub>θ</sub>(x)** 的输出并将其传递给 **g(z)** 函数，该函数返回一个压缩到 0 到 1 范围内的函数。

如果我们现在尝试绘制 sigmoid 函数，我们将得到一条 S 形曲线，如 *图 7.6* 所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_345_0.png)

图 7.6：Sigmoid 函数图

从前面的图中可以明显看出，sigmoid 函数将 -10 到 +10 的值压缩到 0 和 1 之间，而线性函数无法做到这一点。

到目前为止，我们已经介绍了 sigmoid 函数的概念。然而，我们还没有讨论这里可以使用的代价函数。所有机器学习算法都旨在最小化代价函数的值以找到最佳拟合。我们还讨论了为什么 RMSE 在分类任务中不是一个好的代价函数。让我们在下一节讨论逻辑回归中使用的代价函数。

## 逻辑回归的代价函数

我们之前描述的 sigmoid 函数包含一个非线性项。我们必须将其转换为线性项，否则我们将得到一个难以优化的复杂函数。逻辑回归的**代价**函数可以定义如下：

$$cost(g(\theta^T x), y) = \begin{cases} -log(g(\theta^T x)) & y = 1 \ -log(1 - g(\theta^T x)) & y = 0 \end{cases}$$

图 7.7：逻辑回归代价函数

当我们有一个线性项时（见下图左侧的图），算法很容易优化**代价**函数，而如果我们的代价函数是非线性的（见下图右侧的图），算法优化起来就会变得困难：

![](img/389bbabc92eedb1411d3fb01f85446d7_346_0.png)

将逻辑回归的代价函数（**J (θ)**）转换为线性项后，我们最终得到以下方程：

![](img/389bbabc92eedb1411d3fb01f85446d7_347_0.png)

**图 7.9：优化后的逻辑回归代价函数**

这里，θ 是模型从训练数据中学习到的参数。既然我们已经介绍了逻辑回归的映射函数和代价函数，让我们回顾一下逻辑回归算法的假设，这将帮助我们理解它可以应用的场景。

> **注意**

代价函数的推导超出了本书的范围。我们建议您单独进行推导。您可以在以下网址找到推导过程：[https://mathworld.wolfram.com/SigmoidFunction.html](https://mathworld.wolfram.com/SigmoidFunction.html)。

## 逻辑回归的假设

以下是逻辑回归算法的假设：

- 与线性回归不同，逻辑回归不假设自变量（**x**）和目标变量（**y**）之间存在线性关系。
- 因变量必须是二元的（即，有两个类别）。
- 自变量不需要具有区间、正态分布、线性关系或在每个组内具有相等的方差。
- 类别必须是互斥且完备的。

既然我们已经介绍了逻辑回归的理论和假设，让我们看看如何使用 scikit-learn 模块来实现它。我们需要遵循以下步骤：

1. 从 scikit-learn 导入 **linear_model** 模块：

```python
from sklearn import linear_model
```

2. 创建一个逻辑回归模型：

```python
logit = linear_model.LogisticRegression()
```

3. 接下来，我们可以在训练数据集上训练模型，如下所示：

```python
logit.fit(X_train, y_train)
```

4. 最后，类似于线性回归，我们可以使用 **logit.predict(X)** 对特定值进行预测。此外，我们可以使用 **logit.score(X_train, y_train)** 获取训练分数，使用 **logit.score(X_test, y_test)** 获取训练后模型的测试分数。

在前面的章节中，我们讨论了逻辑回归的假设、映射函数和代价函数。我们还看到了如何在 Python 中使用 scikit-learn 库实现逻辑回归。现在是时候在实际问题陈述中应用这些概念了。

## 练习 7.01：比较线性回归和逻辑回归在 Shill 竞标数据集上的预测

考虑 **Shill_Bidding_Dataset.csv** 数据集，该数据集包含 eBay.com 上各种产品拍卖的详细信息。目标列 **Class** 提供了关于竞标行为的信息，**0** 表示正常，**1** 表示异常行为。异常行为可能类似于恶意点击或自动竞标。你被要求开发一个机器学习模型，以预测特定拍卖中的竞标行为是正常（0）还是不正常（1）。应用线性回归和逻辑回归来预测输出，并检查在这种情况下哪一个有用：

> **注意**

**Shill_Bidding_Dataset.csv** 数据集可以在此处找到：
https://packt.link/eLnAi。

1. 使用以下代码导入 **pandas**、**numpy**、**sklearn** 和 **matplotlib** 库：

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn import linear_model
import matplotlib.pyplot as plt
```

2. 创建一个新的 DataFrame 并将其命名为 **data**。使用以下代码查看前几行：

```python
data = pd.read_csv("Shill_Bidding_Dataset.csv")
data.head()
```

> **注意**
请确保根据 CSV 文件在您系统上的位置更改代码片段中加粗的路径。如果您从存储 CSV 文件的同一目录运行 Jupyter notebook，您可以直接运行前面的代码而无需任何修改。

您将得到以下输出。您可能会注意到我们有一些每行唯一的 ID 列：

| Record_ID | Auction_ID | Bidder_ID | Bidder_Tendency | Bidding_Ratio | Successive_Outbidding | Last_Bidding | Auction_Bids |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 732 | _***i | 0.200000 | 0.400000 | 0.0 | 0.000028 | 0.0 |
| 1 | 2 | 732 | g***r | 0.024390 | 0.200000 | 0.0 | 0.013123 | 0.0 |
| 2 | 3 | 732 | t***p | 0.142857 | 0.200000 | 0.0 | 0.003042 | 0.0 |
| 3 | 4 | 732 | 7***n | 0.100000 | 0.200000 | 0.0 | 0.097477 | 0.0 |
| 4 | 5 | 900 | z***z | 0.051282 | 0.222222 | 0.0 | 0.001318 | 0.0 |

图 7.10：数据的前五行

> **注意**
前面的图像不包含 DataFrame 的所有列。
该图像仅用于演示目的。

3. 接下来，移除与案例研究无关的列；即移除 **Record_ID**、**Auction_ID** 和 **Bidder_ID** 列。这是因为这些列包含唯一ID，因此不会为模型增加任何新信息：

```
data.drop(["Record_ID","Auction_ID","Bidder_ID"],axis=1,
          inplace=True)
```

4. 现在查看修改后数据的前五行：

```
data.head()
```

你应该得到以下输出。从以下输出中，你可以看到数据集现在已不包含我们在*步骤3*中移除的不需要的列：

| | Bidder_Tendency | Bidding_Ratio | Successive_Outbidding | Last_Bidding | Auction_Bids | Starting_Price_Average |
|---|---|---|---|---|---|---|
| 0 | 0.200000 | 0.400000 | 0.0 | 0.000028 | 0.0 | 0.993593 |
| 1 | 0.024390 | 0.200000 | 0.0 | 0.013123 | 0.0 | 0.993593 |
| 2 | 0.142857 | 0.200000 | 0.0 | 0.003042 | 0.0 | 0.993593 |
| 3 | 0.100000 | 0.200000 | 0.0 | 0.097477 | 0.0 | 0.993593 |
| 4 | 0.051282 | 0.222222 | 0.0 | 0.001318 | 0.0 | 0.000000 |

**图 7.11：** 精简后数据的前五行

> **注意**

上图并未包含DataFrame的所有列。
该图仅用于演示目的。

5. 按如下方式将数据划分为**训练集**和**测试集**。我们坚持使用测试数据大小的默认值（整个数据的30%）。此外，为了增加可重复性，我们使用`random_state`为**1**，并且为了处理任何类别不平衡问题，我们将使用分层划分。可重复性将确保其他人运行代码时，会得到类似的结果。分层划分将确保我们在将数据划分为训练集和测试集时，考虑到目标列的类别分布：

```
X = data.drop("Class",axis=1)
y = data["Class"]
# 将数据集划分为训练集和测试集
X_train,X_test,y_train,y_test = train_test_split
                            (X,y,test_size=0.3,
                            random_state=1, stratify=y)
```

6. 打印训练集和测试集的大小：

```
print("Training dataset size: {}, Testing dataset size: {}"
      .format(X_train.shape,X_test.shape))
```

上述代码将生成以下输出：

```
Training dataset size: (4424, 9), Testing dataset size: (1897, 9)
```

注意训练集和测试集大小的比例为7:3，这与我们对测试集大小的计算相符（测试集大小30%，训练集大小70%）。

7. 使用线性回归拟合模型：

```
linear = linear_model.LinearRegression()
linear.fit(X_train,y_train)
```

上述代码将生成以下输出。你得到的输出可能因系统不同而略有差异：

```
LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None,
                normalize=False)
```

8. 使用以下代码对前10个测试数据点进行预测：

```
linear.predict(X_test)[:10]
```

这将给出以下输出：

```
array([-0.00375542, -0.00248633, -0.01090699, -0.02753235,
       0.01939224,  0.99493654,  0.02761226, -0.00565047,  0.48101551,
       0.00471959])
```

9. 现在使用 **y_test[:10] .values** 检查实际的目标值：

```
y_test[:10].values
```

你的输出将如下所示：

```
array([0, 0, 0, 0, 0, 1, 0, 0, 0, 0])
```

你可以观察到，线性回归无法将值预测为 **1** 和 **0**，而是给出了连续值作为输出（正如我们在上一步中看到的）。因此，该模型无法正确区分类别。

10. 评估线性回归模型在训练集和测试集上的得分：

```
print("Score on training dataset: {}",
      "Score on testing dataset: {}"
      .format(linear.score(X_train,y_train),
              linear.score(X_test,y_test)))
```

你的输出将如下所示：

```
Score on training dataset: 0.8166836356918417, Score on testing dataset: 0.8119909602893055
```

我们现在将把这个结果与使用逻辑回归算法拟合的模型进行比较。

11. 按如下方式使用逻辑回归拟合模型：

```
logit = linear_model.LogisticRegression()
logit.fit(X_train,y_train)
```

12. 对测试数据进行预测：

```
logit.predict(X_test)[:10]
```

你应该得到以下输出：

```
array([0, 0, 0, 0, 0, 1, 0, 0, 0, 0])
```

注意使用逻辑回归获得的值是离散的 **0** 和 **1**，这与使用线性回归获得的连续值不同。

13. 使用 **y_test[:10] .values** 检查实际的目标值：

```
y_test[:10].values
```

你应该得到以下输出：

```
array([0, 0, 0, 0, 0, 1, 0, 0, 0, 0])
```

14. 与线性回归类似，按如下方式计算训练集和测试集上的得分：

```
print("Score on training dataset: {}, "
      "Score on testing dataset: {}"
      .format(logit.score(X_train,y_train),
              logit.score(X_test,y_test)))
```

你应该得到以下输出：

```
Score on training dataset: 0.9794303797468354, Score on testing dataset: 0.9715340010542962
```

我们可以从这个案例研究中注意到关于逻辑回归算法的几点。首先，逻辑回归可以预测离散类别作为输出，而线性回归则给出了非离散值。其次，注意逻辑回归能够获得比线性回归高得多的得分。这意味着逻辑回归的表现比线性回归好得多，并且更适合分类任务。

到目前为止，我们处理的数据集不需要任何清理或预处理。然而，我们在现实生活中遇到的大多数数据集都存在一些质量问题，在用于模型训练之前需要解决。在下一节中，我们将介绍数据科学流程的各个步骤以及如何应用它们。

## 创建数据科学流程

“流程”是数据科学中常用的术语，它意味着按照适当的顺序——一个接一个地执行预先定义的一系列步骤。指令越清晰，获得的结果在质量和数量方面的标准就越高。OSEMN是最常用的数据科学流程之一，用于处理任何类型的数据科学问题。该首字母缩写词的发音为 *awesome*。

下图概述了数据分析师为创建数据科学流程通常遵循的典型操作序列：

![](img/389bbabc92eedb1411d3fb01f85446d7_354_0.png)

图 7.12：OSEMN流程

让我们更详细地了解OSEMN流程中的步骤：

1. **获取**数据，数据可以来自任何来源：结构化、非结构化或半结构化。
2. **清洗**数据，这意味着动手清理数据，可能包括重命名列和填充缺失值。
3. **探索**数据，以找出每个变量之间的关系。这意味着搜索变量之间的任何相关性，并找出解释变量和响应变量之间的关系。
4. **建模**数据，可以包括预测、预报和聚类。
5. **解释**数据，这是将所有分析和结果结合起来得出结论。

你将在接下来的案例研究中进一步学习这些步骤并实施它们。

## 客户流失预测案例研究

你在一家跨国银行工作，该银行旨在提高其在欧洲的市场份额。最近，使用银行服务的客户数量有所下降，银行担心现有客户已停止将其作为主要银行。作为数据科学家，你的任务是找出客户流失背后的原因并预测未来的客户流失。营销团队对你的发现感兴趣，并希望更好地了解现有客户行为，并可能预测未来的客户流失。你的结果将帮助营销团队明智地使用预算，以针对潜在的流失客户。

在开始分析问题之前，你首先需要掌握数据。

## 获取数据

此步骤指的是收集数据。数据可以从单一来源或多个来源获取。在现实世界中，收集数据并非总是容易，因为数据通常是分散的。它可能存在于一个组织的多个部门中，可能需要从各种来源收集然后合并。在大型组织中，数据收集是通过从内部来源（如公司概况表和内部报告）和外部来源（如社交媒体或新闻报道）收集数据来完成的。在接下来的练习中，你将从一个.csv文件中获取数据。

## 练习 7.02：获取数据

在本练习中，你将导入银行提供的银行数据（Churn_Modelling.csv），并进行一些初步检查，例如查看有多少行和列。这将让你快速了解营销分析师和数据科学家将要处理的实际问题陈述，其中数据集并不总是干净的。你花在改进和熟悉数据集上的时间越多，你对趋势的观察就会越好：

1. 导入 **pandas**、**numpy**、**matplotlib** 和 **seaborn** 库：
2. 将数据读入名为 **data** 的 pandas DataFrame。同时，查看数据集的前五行：

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

```python
data = pd.read_csv('Churn_Modelling.csv')
data.head(5)
```

> **注意**
> 请确保根据CSV文件在你系统上的位置，更改代码片段中加粗的路径。如果你从CSV文件存储的同一目录运行Jupyter notebook，你可以无需任何修改地运行前面的代码。

你应该得到以下输出：

| | CustomerId | CredRate | Geography | Gender | Age | Tenure | Balance | Prod Number | HasCrCard | ActMem | EstimatedSalary | Exited |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 15634602 | 619 | France | Female | 42.0 | 2 | 0.00 | 1 | 1 | 1 | 101348.88 | 1 |
| 1 | 15647311 | 608 | Spain | Female | 41.0 | 1 | 83807.86 | 1 | 0 | 1 | 112542.58 | 0 |
| 2 | 15619304 | 502 | France | Female | 42.0 | 8 | 159660.80 | 3 | 1 | 0 | 113931.57 | 1 |
| 3 | 15701354 | 699 | France | Female | 39.0 | 1 | 0.00 | 2 | 0 | 0 | 93826.63 | 0 |
| 4 | 15737888 | 850 | Spain | Female | 43.0 | 2 | 125510.82 | 1 | 1 | 1 | 79084.10 | 0 |

图 7.13：流失建模数据的前几行

3. 检查数据集中的行数和列数：

```python
len(data)
data.shape
```

该数据集有 **10,000** 行和 **12** 列。

现在，你对数据有了基本的了解。你知道它包含多少行和列。让我们看看它是否有任何缺失或不正确的值。

## 清洗数据

数据清洗通常涉及缺失值填充（填补缺失值的过程）、数据类型转换、特征标准化和重命名列。你将在下一个练习中执行这些步骤。

## 练习 7.03：填充缺失值

读取银行数据后，你必须找到数据中的任何缺失值，并对缺失值进行填充：

> **注意**
> 你需要在与前面练习相同的Jupyter notebook中继续。或者，如果你跳过了那个练习，你可以使用位于 https://packt.link/ezFqO 的Jupyter notebook，其中包含了*练习 7.02，获取数据*的所有代码。通过在notebook末尾创建一个新单元格来继续本练习（确保在开始之前从工具栏中选择 **Cell**，然后选择 **Run All**）。

320 | 监督学习：预测客户流失

1. 首先使用以下代码检查是否有任何缺失值：

```python
data.isnull().values.any()
```

这将给你一个 **True** 的输出。这意味着有一些列存在缺失值。让我们在下一步中看看哪些列有缺失值。

2. 使用以下代码探索具有这些缺失值的列：

```python
data.isnull().any()
```

你应该得到以下输出：

```
CustomerId          False
CredRate            False
Geography           False
Gender               True
Age                  True
Tenure              False
Balance             False
Prod Number         False
HasCrCard           False
ActMem              False
EstimatedSalary      True
Exited              False
dtype: bool
```

**图 7.14：检查缺失值**

看起来 **Gender**、**Age** 和 **EstimatedSalary** 列存在缺失值。

3. 使用 **describe** 函数探索 **Age** 和 **EstimatedSalary** 列中的数据：

> **注意**
> 由于 **Gender** 是一个只有两个值的分类变量，我们只对 **Age** 和 **EstimatedSalary** 使用了 **describe** 函数。

```python
data[["EstimatedSalary","Age"]].describe()
```

你应该得到以下输出：

| | EstimatedSalary | Age |
|---|---|---|
| **count** | 9996.000000 | 9994.000000 |
| **mean** | 100074.744083 | 38.925255 |
| **std** | 57515.774555 | 10.489248 |
| **min** | 11.580000 | 18.000000 |
| **25%** | 50974.077500 | 32.000000 |
| **50%** | 100168.240000 | 37.000000 |
| **75%** | 149388.247500 | 44.000000 |
| **max** | 199992.480000 | 92.000000 |

图 7.15：EstimatedSalary 和 Age 列的描述性统计

4. 现在也对整个 DataFrame 使用 **describe** 函数。这将有助于理解各列的统计描述：

```python
data.describe()
```

你应该得到以下输出：

| | CustomerId | CredRate | Age | Tenure | Balance | Prod Number | HasCrCard | ActMem | EstimatedSalary | Exited |
|---|---|---|---|---|---|---|---|---|---|---|
| **count** | 1.000000e+04 | 10000.000000 | 9994.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 9996.000000 | 10000.000000 |
| **mean** | 1.569094e+07 | 650.528800 | 38.925255 | 5.012800 | 76485.889288 | 1.530200 | 0.705500 | 0.515100 | 100074.744083 | 0.203700 |
| **std** | 7.193619e+04 | 96.653299 | 10.489248 | 2.892174 | 62397.405202 | 0.581654 | 0.455840 | 0.499797 | 57515.774555 | 0.402769 |
| **min** | 1.556570e+07 | 350.000000 | 18.000000 | 0.000000 | 0.000000 | 1.000000 | 0.000000 | 0.000000 | 11.580000 | 0.000000 |
| **25%** | 1.562853e+07 | 584.000000 | 32.000000 | 3.000000 | 0.000000 | 1.000000 | 0.000000 | 0.000000 | 50974.077500 | 0.000000 |
| **50%** | 1.569074e+07 | 652.000000 | 37.000000 | 5.000000 | 97198.540000 | 1.000000 | 1.000000 | 1.000000 | 100168.240000 | 0.000000 |
| **75%** | 1.575323e+07 | 718.000000 | 44.000000 | 7.000000 | 127644.240000 | 2.000000 | 1.000000 | 1.000000 | 149388.247500 | 0.000000 |
| **max** | 1.581569e+07 | 850.000000 | 92.000000 | 10.000000 | 250898.090000 | 4.000000 | 1.000000 | 1.000000 | 199992.480000 | 1.000000 |

图 7.16：描述性统计

从描述性统计中，我们可以观察到 **HasCrCard** 列的最小值为0，最大值为1。看起来这个变量是分类变量。

5. 现在，使用以下语法检查此列中0和1的计数：

```python
data['HasCrCard'].value_counts()
```

你应该得到一个输出，显示1的数量为 **7055**，0的数量为 **2945**。这表明大约70%的客户拥有信用卡，而29%的客户没有信用卡。

6. 使用以下语法找出缺失值的总数：

```python
data.isnull().sum()
```

你应该得到以下输出：

```
CustomerId          0
CredRate            0
Geography           0
Gender              4
Age                 6
Tenure              0
Balance             0
Prod Number         0
HasCrCard           0
ActMem              0
EstimatedSalary     4
Exited              0
dtype: int64
```

**图 7.17：检查数据集中的缺失值**

前面的输出表明 **Gender**、**Age** 和 **EstimatedSalary** 列分别有 **4**、**6** 和 **4** 个缺失值。

此时，你可能想知道为什么从寻找缺失值突然转变为处理分类变量。这是因为通过探索分类变量，我们可以找出哪些值可以用来替换分类变量的缺失值。这确保了所有的缺失值处理/填充可以同时完成。

7. 使用以下代码找出缺失值的百分比：

```
round(data.isnull().sum()/len(data)*100,2)
```

你应该得到以下输出：

```
CustomerId          0.00
CredRate            0.00
Geography           0.00
Gender              0.04
Age                 0.06
Tenure              0.00
Balance             0.00
Prod Number         0.00
HasCrCard           0.00
ActMem              0.00
EstimatedSalary     0.04
Exited              0.00
dtype: float64
```

**图 7.18：数据集中缺失值的百分比**

输出表明，缺失值分别占 **Gender**、**Age** 和 **EstimatedSalary** 列总值的 **4%**、**6%** 和 **4%**。

8. 检查缺失列的数据类型：

```
data[["Gender","Age","EstimatedSalary"]].dtypes
```

你的输出应如下所示。如你所见，所有列的数据类型都是正确的——**age** 和 **salary** 是浮点数据类型，而 **gender** 是字符串或对象类型：

```
Gender              object
Age                 float64
EstimatedSalary     float64
dtype: object
```

**图 7.19：具有缺失值的列的数据类型**

9. 现在你需要填充缺失值。你可以通过删除包含缺失值的行、用测试统计量（如均值、众数或中位数）填充缺失值，或使用机器学习算法预测缺失值来实现。对于 **EstimatedSalary**，使用以下代码用该列数据的均值填充缺失值：

```
mean_value=data['EstimatedSalary'].mean()
data['EstimatedSalary']=data['EstimatedSalary']\n    .fillna(mean_value)
```

> **注意**

对于 **EstimatedSalary**，由于该列是连续变量，你可以使用估算薪资的均值来替换缺失值。

10. 对于 **Gender**，使用 **value_count()** 查看每种性别的实例数量：

```
data['Gender'].value_counts()
```

你的输出应该是：

```
Male        5457
Female      4543
Name: Gender, dtype: int64
```

**图 7.20：按性别划分的人员分布**

如你所见，男性（**5453**）多于女性（**4543**）。根据经验法则，你用出现频率更高的条目（本例中为 **Male**）来填充缺失值：

```
data['Gender']=data['Gender'].fillna(data['Gender']\n    .value_counts().idxmax())
```

11. 对于 **Age**，使用 **mode ()** 获取数据的众数，即 **37**，然后使用以下代码用该列值的众数替换缺失值：

```
data['Age'].mode()
mode_value=data['Age'].mode()
data['Age']=data['Age'].fillna(mode_value[0])
```

12. 检查缺失值是否已被填充：

```
data.isnull().any()
```

你应该得到以下输出。如你所见，你的数据集中已没有缺失值：

```
CustomerId          False
CredRate            False
Geography           False
Gender              False
Age                 False
Tenure              False
Balance             False
Prod Number         False
HasCrCard           False
ActMem              False
EstimatedSalary     False
Exited              False
dtype: bool
```

**图 7.21：检查缺失值**

在本练习中，你首先使用了 **describe ()** 函数来找出数据的描述性统计信息。然后，你学习了如何查找缺失值，并对 **EstimatedSalary**、**Gender** 和 **Age** 列执行了缺失值填充。

在下一个练习中，你将专注于更改列的名称和数据类型。这不仅可以确保列名更清晰地反映其包含的数据，还能提高项目的整体工作质量。

## 练习 7.04：重命名列并更改数据类型

数据清洗还包括以正确的格式重命名列，这可能包括删除列名中的任何特殊字符和空格、将目标变量移到最左侧或最右侧以提高可见性，以及检查列的数据类型是否正确。在本练习中，你必须将列名转换为更易于人类阅读的格式。例如，你一定注意到了像 **ActMem** 和 **CredRate** 这样的列名。这些可以重命名，以便更清楚地了解列所代表的含义。这样做的主要原因是，如果其他人查看你的工作，模糊的列名会降低清晰度。因此，在本练习中，你将重命名一些列，更改数据类型，并将 **Churn** 列移到最右侧位置。这将有助于区分独立特征和因变量：

> **注意**
你需要在与前面练习相同的 Jupyter 笔记本中继续操作。或者，如果你跳过了前面的练习，可以使用位于 https://packt.link/GdDU5 的 Jupyter 笔记本，其中包含截至 *练习 7.03，填充缺失值* 的所有代码。通过在笔记本末尾创建一个新单元格来继续本练习（开始前，请确保从工具栏中选择 **Cell**，然后选择 **Run All**）。

1. 使用以下命令重命名 **CredRate**、**ActMem**、**Prod Number** 和 **Exited** 列：

```
data = data.rename(columns={'CredRate': 'CreditScore',\n                            'ActMem' : 'IsActiveMember',\n                            'Prod Number': 'NumOfProducts',\n                            'Exited':'Churn'})
```

2. 使用 **columns** 命令检查上述列是否已适当重命名：

```
data.columns
```

你应该得到以下输出：

```
Index(['CreditScore', 'Geography', 'Gender', 'Age', 'Tenure', 'Balance',
       'NumOfProducts', 'HasCrCard', 'IsActiveMember', 'EstimatedSalary',
       'Churn'],
      dtype='object')
```

**图 7.22：重命名后的列**

3. 使用以下代码将 **Churn** 列移到右侧并删除 **CustomerId** 列。你需要删除 **CustomerId** 列，因为它对每个条目都是唯一的，因此不提供任何有用信息：

```
data.drop(labels=['CustomerId'], axis=1,inplace = True)

column_churn = data['Churn']
data.drop(labels=['Churn'], axis=1,inplace = True)
data.insert(len(data.columns), 'Churn', column_churn.values)
```

4. 使用以下代码检查列的顺序是否已固定：

```
data.columns
```

前面的代码将给出以下输出：

```
Index(['CreditScore', 'Geography', 'Gender', 'Age', 'Tenure', 'Balance',
       'NumOfProducts', 'HasCrCard', 'IsActiveMember', 'EstimatedSalary',
       'Churn'],
      dtype='object')
```

**图 7.23：data.columns 命令的输出**

请注意，**CustomerId** 列已被移除，**Churn** 列已按预期移到最右侧位置。

5. 如图所示，将 **Geography**、**Gender**、**HasCrCard**、**Churn** 和 **IsActiveMember** 列的数据类型更改为 **category**。回想一下，这些列最初是字符串或对象类型。然而，由于这些是不同的值，你需要通过将数据类型转换为 **category** 来将它们转换为分类变量：

```
data["Geography"] = data["Geography"].astype('category')
data["Gender"] = data["Gender"].astype('category')
data["HasCrCard"] = data["HasCrCard"].astype('category')
data["Churn"] = data["Churn"].astype('category')
data["IsActiveMember"] = data["IsActiveMember"]\n                        .astype('category')
```

6. 现在使用以下代码检查数据类型是否已转换：

```
data.dtypes
```

你应该得到以下输出。请注意，列的数据类型已更新：

```
CreditScore          int64
Geography         category
Gender            category
Age                float64
Tenure               int64
Balance            float64
NumOfProducts        int64
HasCrCard         category
IsActiveMember    category
EstimatedSalary    float64
Churn             category
dtype: object
```

**图 7.24：列的数据类型**

在本练习中，你成功重命名了几列，使其描述更清晰。你将 **Geography**、**Gender**、**HasCrCard**、**Churn** 和 **IsActiveMember** 列转换为 **category** 类型，以将它们转换为分类特征。接下来，你将 **Churn** 列移到最右侧，以区分目标变量（**Churn**）和其他列。

到目前为止，你已经加载并清理了数据，但你尚未探索列本身之间以及与目标列之间的关系。你将在下一节中了解如何做到这一点。

## 探索数据

数据探索是构建机器学习模型之前最重要的步骤之一。在应用任何类型的机器学习算法之前，了解数据非常重要。通常，数据探索阶段包括以下步骤：**统计概览**、**相关性**和**可视化**。这些步骤可以按任何顺序执行。让我们逐一讨论这些步骤：

### a) 统计概览

此步骤通常涉及使用通用描述性统计数据来检查数据。在统计概览中，我们使用数据的集中趋势和分布来总结数据，并使用**均值**、**计数**以及前面章节学过的其他函数来检查目标变量。

### b) 相关性

相关系数衡量两个变量之间的线性关系。它通常用 *r* 表示，取值范围从 **+1** 到 **–1**。我们可以根据下表来解释相关值。例如，如果一个人的工资与其月支出之间存在正相关，我们可以推断，如果工资增加，该人往往会花更多钱，反之亦然：

| 相关值 | 解释 |
| :--- | :--- |
| –1 | 两个变量之间存在完全负线性关系 |
| –0.80 | 强负线性关系 |
| –0.50 | 中等负线性关系 |
| –0.30 | 弱负线性关系 |
| 0 | 无线性关系 |
| +0.30 | 弱正相关关系 |
| +0.50 | 中等正相关关系 |
| +0.80 | 强正相关关系 |
| +1 | 两个变量之间存在完全正线性关系 |

**图 7.25：相关系数**

我们使用相关图来更好地可视化变量之间的关系，尽管关于可视化的详细解释将在后续章节中介绍。我们可以通过以下步骤获得可视化图：

1. 导入 **seaborn** 和 **matplotlib** 模块：
2. 然后我们可以使用 **data.corr()** 来获取 DataFrame data 中变量之间的相关性。

```python
import matplotlib.pyplot as plt
import seaborn as sns
```

3. 为了创建一个热力图来可视化变量之间相关性的强弱，我们可以使用以下代码：

```python
corr = data.corr()
sns.heatmap(corr, 
            xticklabels=corr.columns.values,
            yticklabels=corr.columns.values, annot=True)
corr
```

> **注意**

在计算相关系数时，我们的假设之一是两个变量之间存在线性关系。然而，实际上它们之间可能存在也可能不存在线性关系。因此，明智的做法是绘制数据并进行视觉验证。

在我们探索第三步（可视化）之前，让我们先在下一个练习中实践前两个步骤（统计概览和相关性）。

## 练习 7.05：获取统计概览和相关图

要求你使用基本的探索技术找出流失的客户数量。**churn** 列有两个属性：**0** 表示客户未流失，**1** 表示客户已流失。你需要获取流失客户的百分比、拥有信用卡的客户的百分比等。这些信息在后续阶段推断消费者行为时将非常有价值。你还需要绘制相关矩阵，这将使你对目标变量与其他变量之间的关系有一个基本的了解。

> **注意**

你需要在与前面练习相同的 Jupyter notebook 中继续操作。或者，如果你跳过了前面的练习，可以使用位于 [https://packt.link/Lz7fB](https://packt.link/Lz7fB) 的 Jupyter notebook，其中包含了直到 *练习 7.04，重命名列和更改数据类型* 的所有代码。通过在 notebook 末尾创建一个新单元格来继续此练习（在开始之前，请确保从工具栏中选择 **Cell**，然后选择 **Run All**）。

1. 使用以下代码检查目标变量，查看有多少客户流失：

```python
data['Churn'].value_counts(0)
```

以下输出告诉你，**7963** 名客户未流失，而 **2037** 名客户已流失：

```
0    7963
1    2037
Name: Churn, dtype: int64
```

**图 7.26：流失的客户数量**

2. 使用以下代码检查离开银行的客户的百分比：

```python
data['Churn'].value_counts(1)*100
```

这将再次给我们输出 **79.63** 和 **20.37** 的百分比，分别对应未流失和已流失的客户。因此，你可以推断流失客户的比例为 20.37%（2,037），未流失客户的比例为 79.63%（7,963）：

```
0    79.63
1    20.37
Name: Churn, dtype: float64
```

**图 7.27：离开银行的客户的百分比**

3. 使用以下代码检查拥有信用卡的客户的百分比：

```python
data['HasCrCard'].value_counts(1)*100
```

你应该得到 **70.55**（对应 1 的数量）和 **29.45**（对应 0 的数量）的输出，这意味着 70.55% 的客户拥有信用卡，而 29.45% 的客户没有信用卡。这样的信息有助于我们了解特征是否存在不平衡。假设所有成员都拥有活跃的信用卡。在这种情况下，使用该特征就没有任何意义。这样的特征不会为模型增加任何价值。然而，这里的情况并非如此：

```
1    70.55
0    29.45
Name: HasCrCard, dtype: float64
```

**图 7.28：拥有信用卡的客户的百分比**

4. 获取数据的统计概览：

```python
data.describe()
```

你应该得到以下输出：

| | CreditScore | Age | Tenure | Balance | NumOfProducts | EstimatedSalary |
|---|---|---|---|---|---|---|
| count | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 |
| mean | 650.528800 | 38.924100 | 5.012800 | 76485.889288 | 1.530200 | 100074.744083 |
| std | 96.653299 | 10.486207 | 2.892174 | 62397.405202 | 0.581654 | 57504.269099 |
| min | 350.000000 | 18.000000 | 0.000000 | 0.000000 | 1.000000 | 11.580000 |
| 25% | 584.000000 | 32.000000 | 3.000000 | 0.000000 | 1.000000 | 51002.110000 |
| 50% | 652.000000 | 37.000000 | 5.000000 | 97198.540000 | 1.000000 | 100134.325000 |
| 75% | 718.000000 | 44.000000 | 7.000000 | 127644.240000 | 2.000000 | 149382.097500 |
| max | 850.000000 | 92.000000 | 10.000000 | 250898.090000 | 4.000000 | 199992.480000 |

**图 7.29：数据的统计概览**

检查上图中的一些统计量，例如**均值**和**最大值**。这些统计量将帮助你回答诸如客户的平均年龄、工资、购买的产品数量，或者客户群购买产品的最大和最小数量等问题。这些统计量还应帮助营销团队和高级管理层了解某个特征对于模型训练是否重要，以及他们正在处理什么样的数据。

5. 检查流失客户与未流失客户的平均属性：

```python
summary_churn = data.groupby('Churn')
summary_churn.mean()
```

你应该得到以下输出：

| | CreditScore | Age | Tenure | Balance | NumOfProducts | EstimatedSalary |
|---|---|---|---|---|---|---|
| **Churn** | | | | | | |
| **0** | 651.853196 | 37.411277 | 5.033279 | 72745.296779 | 1.544267 | 99718.932023 |
| **1** | 645.351497 | 44.837997 | 4.932744 | 91108.539337 | 1.475209 | 101465.677531 |

**图 7.30：客户相对于流失的平均属性**

从上图中，你可以推断流失客户的平均信用评分为 **645.35**，流失客户的平均年龄为 **44.83** 岁。流失客户的平均余额和估计工资分别为 **91108.53** 美元和 **101465.67** 美元，均高于未流失客户的数值。

6. 同时，找出客户的中位数属性：

```python
summary_churn.median()
```

你应该得到以下输出：

| | CreditScore | Age | Tenure | Balance | NumOfProducts | EstimatedSalary |
|---|---|---|---|---|---|---|
| **Churn** | | | | | | |
| **0** | 653 | 36.0 | 5 | 92072.68 | 2 | 99645.04 |
| **1** | 646 | 45.0 | 5 | 109349.29 | 1 | 102460.84 |

**图 7.31：客户相对于流失的中位数属性**

请注意，流失客户购买产品的中位数是 **1**。

## 数据可视化

进行数据探索的最佳方式是可视化数据，以了解每个变量与其他变量之间的交互方式。正如普渡大学统计学教授威廉·S·克利夫兰所指出的，"*没有数据可视化的数据分析不是真正的数据分析。*" 在统计学中，使用图形方法（参见*图 7.31*）来揭示所选变量的分布和/或统计特征，通常被称为**探索性数据分析（EDA）**。

简要回顾一下，单变量数据分析仅关注一个变量，而双变量数据分析则需要理解一个变量对另一个变量的影响。

对于营销分析师而言，EDA 有助于探索数据并得出关于数据分布的一些陈述。这些陈述或假设有助于创建更好的模型。根据所探索特征的数量，可以使用多种图形方法。例如，条形图和直方图有助于理解数据集中某个特征的分布（例如，营销数据集中的性别分布），因此它们是单变量数据 EDA 方法的一部分。另一方面，散点图有助于分析数据集中存在的两个连续变量（例如，个人薪资与其年龄之间的关系），因此它是双变量数据 EDA 方法的一部分。

下图总结了属于这两个类别的 EDA 方法：

| 单变量数据的 EDA | 双变量数据的 EDA |
| :--- | :--- |
| 1. 分布分析<br>   a. 条形图<br>   b. 直方图 | 1. 两个分类变量分析<br>   a. 马赛克图<br>   b. 格子条形图 |
| 2. 偏差分析<br>   a. 箱线图 | 2. 两个连续变量<br>   a. 散点图<br>   b. 散点图矩阵<br>   c. 格子散点图 |
| 3. 部分整体分析<br>   a. 饼图<br>   b. 帕累托图 | 3. 部分整体分析<br>   a. 饼图<br>   b. 帕累托图 |
| 4. 趋势模式<br>   a. 折线图 | 4. 一个分类变量和一个连续变量<br>   a. 格子箱线图/直方图 |

**图 7.34：单变量和双变量数据的 EDA 图表**

在我们进入将使用这些图表的练习之前，让我们快速看看如何使用 **seaborn** 和 **matplotlib** 库来实现它们：

1.  导入 **seaborn** 和 **matplotlib** 库：

```
import seaborn as sns
import matplotlib.pyplot as plt
```

2.  接下来，你可以使用 **seaborn** 库来绘制*图 7.34*中指定的所有类型的图表：

**sns.distplot** 用于分布图，通常用于连续变量的单变量分析。你可以在文档 [https://seaborn.pydata.org/generated/seaborn.distplot.html](https://seaborn.pydata.org/generated/seaborn.distplot.html) 中阅读更多相关信息。

**sns.countplot** 用于显示分类/离散变量的分布，这是双变量分析的一部分。你可以在 [https://seaborn.pydata.org/generated/seaborn.countplot.html](https://seaborn.pydata.org/generated/seaborn.countplot.html) 阅读更多相关信息。

**sns.kdeplot** 用于显示连续变量观测值的分布，作为单变量分析的一部分。你可以在 [https://seaborn.pydata.org/generated/seaborn.kdeplot.html](https://seaborn.pydata.org/generated/seaborn.kdeplot.html) 阅读更多相关信息。

类似地，**sns.barplot** 可用于绘制条形图，作为双变量分析的一部分。你可以在 [https://seaborn.pydata.org/generated/seaborn.barplot.html](https://seaborn.pydata.org/generated/seaborn.barplot.html) 阅读更多相关信息。

> **注意**

由于本书的范围，我们将不会涵盖所有的 EDA 技术。不过，我们鼓励你进一步探索它们。一本详细涵盖 EDA 技术的有趣书籍可以在 [https://www.packtpub.com/product/hands-on-exploratory-data-analysis-with-python/9781789537253](https://www.packtpub.com/product/hands-on-exploratory-data-analysis-with-python/9781789537253) 找到。

## 练习 7.06：执行探索性数据分析（EDA）

在这个练习中，你将对 **Churn_Modelling.csv** 数据集执行 EDA，包括单变量分析和双变量分析。你将使用此分析得出关于数据集以及地理、客户年龄、客户银行余额等特征与流失率之间关系的推断：

> **注意**

你需要在与前面练习相同的 Jupyter notebook 中继续。或者，如果你跳过了前面的练习，可以使用 [https://packt.link/QFQFT](https://packt.link/QFQFT) 处的 Jupyter notebook，其中包含截至*练习 7.05，获取统计概览和相关性图*的所有代码。通过在 notebook 末尾创建一个新单元格来继续此练习（确保在开始之前从工具栏中选择 **Cell**，然后选择 **Run All**）。

1.  从单变量分析开始。使用以下代码绘制 **EstimatedSalary**、**Age** 和 **Balance** 变量的客户分布图：

```
f, axes = plt.subplots(ncols=3, figsize=(15, 6))

sns.distplot(data.EstimatedSalary, kde=True, color="gray", ax=axes[0]).set_title('EstimatedSalary')
axes[0].set_ylabel('No of Customers')

sns.distplot(data.Age, kde=True, color="gray", ax=axes[1]).set_title('Age')
axes[1].set_ylabel('No of Customers')

sns.distplot(data.Balance, kde=True, color="gray", ax=axes[2]).set_title('Balance')
axes[2].set_ylabel('No of Customers')

plt.show()
```

7.  现在使用 **seaborn** 库，使用以下代码绘制相关性图：

```
corr = data.corr()
plt.figure(figsize=(15,8))
sns.heatmap(corr, xticklabels=corr.columns.values, yticklabels=corr.columns.values, annot=True, cmap='Greys_r')
corr
```

> **注意**

**cmap** 属性的 **Greys_r** 值（在前面的代码片段中加粗）用于生成灰度图。你可以移除此属性以获得彩色图表。代码将如下所示：

**sns.heatmap(corr, xticklabels=corr.columns.values, yticklabels=corr.columns.values, annot=True)**

你也可以参考以下文档获取彩色图表的代码和相应的彩色输出：http://packt.link/NOjgT。

相关性统计和图表提供了我们连续特征之间的相关性。它告诉我们这些变量中每一个与其他变量的关系。例如，参考*图 7.32*，**NumOfProducts** 和 **Balance** 具有 **−0.304** 的负相关性，而 **Balance** 和 **Age** 具有 **0.028** 的正相关性。负相关意味着如果一个值增加，另一个值将减少，而相关性的大小决定了一个特征中值的变化在多大程度上影响第二个特征中值的变化。因此，**NumOfProducts** 的变化对 **Balance** 的影响将比对 **Age** 的影响更强。

然而，由于负相关，影响将是相反的：

| | CreditScore | Age | Tenure | Balance | NumOfProducts | EstimatedSalary |
|---|---|---|---|---|---|---|
| **CreditScore** | 1.000000 | -0.004179 | 0.000842 | 0.006268 | 0.012238 | -0.001352 |
| **Age** | -0.004179 | 1.000000 | -0.009996 | 0.028141 | -0.030590 | -0.007215 |
| **Tenure** | 0.000842 | -0.009996 | 1.000000 | -0.012254 | 0.013444 | 0.007407 |
| **Balance** | 0.006268 | 0.028141 | -0.012254 | 1.000000 | -0.304180 | 0.013129 |
| **NumOfProducts** | 0.012238 | -0.030590 | 0.013444 | -0.304180 | 1.000000 | 0.014132 |
| **EstimatedSalary** | -0.001352 | -0.007215 | 0.007407 | 0.013129 | 0.014132 | 1.000000 |

**图 7.32：特征的相关性统计**

相关性图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_372_0.png)

**图 7.33：不同特征的相关性图**

在相关性图中，似乎购买的产品数量与余额之间存在负相关（-0.3%）关系。

> **注意**

关于解释相关性结果的一个警告。相关性并不意味着因果关系。即使矩阵显示了关系，也不要假设一个变量导致了另一个变量。两者都可能受到第三个变量的影响。

从这个分析中可以获得许多其他有趣的观察结果。我们鼓励你从统计概览中找出更多有用的见解。进行初步的统计审查始终是一个好习惯。

到目前为止，我们已经讨论了特征的统计概览如何帮助我们理解特征与目标变量之间的关系。然而，正如我们所知，一图胜千言。这就是为什么我们将看到如何使用数据可视化来更好地了解我们正在处理的数据集。我们将在下一节中详细介绍这些内容。

## 5. 检查流失与年龄的关系：

```python
plt.figure(figsize=(15,4))
ax=sns.kdeplot(data.loc[(data['Churn'] == 0),'Age'] , \
               color=sns.color_palette("Greys_r")[0],\
               shade=True,label='no churn', \
               linestyle='--')
ax=sns.kdeplot(data.loc[(data['Churn'] == 1),'Age'] , \
               color=sns.color_palette("Greys_r")[1],\
               shade=True, label='churn')
ax.set(xlabel='Customer Age', ylabel='Frequency')
plt.title('Customer Age - churn vs no churn')
plt.legend()
```

你应该得到以下输出。左侧的峰值代表**未流失**类别的分布图，而右侧的峰值（大约在45岁左右）代表**流失**类别的分布。

![](img/389bbabc92eedb1411d3fb01f85446d7_380_0.png)

**图 7.39：客户年龄分布（流失与未流失）**

35至45岁年龄段的客户似乎流失更多。随着客户年龄的增长，他们通常流失得更多。

## 6. 绘制**余额**与**流失**的关系图：

```python
plt.figure(figsize=(15,4))
ax=sns.kdeplot(data.loc[(data['Churn'] == 0),'Balance'] , \
               color=sns.color_palette("Greys_r")[0],\
               shade=True,label='no churn',linestyle='--')
ax=sns.kdeplot(data.loc[(data['Churn'] == 1),'Balance'] , \
               color=sns.color_palette("Greys_r")[1],\
               shade=True, label='churn')
ax.set(xlabel='Customer Balance', ylabel='Frequency')
plt.title('Customer Balance - churn vs no churn')
plt.legend()
```

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_381_0.png)

**图 7.40：客户余额分布（流失与未流失）**

余额为负或较低的客户，其流失率低于余额在75,000至150,000之间的客户。

## 7. 绘制**信用评分**与**流失**的关系图：

```python
plt.figure(figsize=(15,4))
ax=sns.kdeplot(data.loc[(data['Churn'] == 0),'CreditScore'] , \
               color=sns.color_palette("Greys_r")[0],\
               shade=True,label='no churn',linestyle='--')
ax=sns.kdeplot(data.loc[(data['Churn'] == 1),'CreditScore'] , \
               color=sns.color_palette("Greys_r")[1],\
               shade=True, label='churn')
ax.set(xlabel='CreditScore', ylabel='Frequency')
plt.title('Customer CreditScore - churn vs no churn')
plt.legend()
```

你应该得到以下输出。请注意，流失客户中比例最大的群体信用评分在600左右，而未流失客户的信用评分则在650左右：

![](img/389bbabc92eedb1411d3fb01f85446d7_382_0.png)

**图 7.41：客户信用评分分布（流失与未流失）**

## 8. 到目前为止，你一直在一次分析两个变量。通过绘制按**流失**情况划分的**余额**与**产品数量**关系图，来比较三个变量：

```python
plt.figure(figsize=(16,4))
p=sns.barplot(x='NumOfProducts',y='Balance',hue='Churn',\
              data=data, palette="Greys_r")
p.legend(loc='upper right')
legend = p.get_legend()
legend_txt = legend.texts
legend_txt[0].set_text("No Churn")
legend_txt[1].set_text("Churn")
p.set_title('Number of Product VS Balance')
```

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_382_1.png)

**图 7.42：按流失情况划分的产品数量与余额关系**

在上图中，似乎随着产品数量的增加，流失客户的余额仍然非常高。

在本练习中，你学习了如何借助不同类型的图表进行单变量、双变量和多变量分析，以及如何从这些图表中得出推论。你将在接下来的活动中测试你目前所学的知识。

#### 活动 7.01：执行 OSEMN 中的 OSE 技术

一家大型电信公司想知道客户流失的原因。你的任务是首先找出客户流失背后的原因，然后制定一个减少流失的计划。为此，你获得了一些关于客户当前账单金额（**Current Bill Amt**）、每位客户的平均通话次数（**Avg Calls**）、客户在工作日的平均通话次数（**Avg Calls Weekdays**）、每个账户的活跃时长（**Account Age**）以及客户平均逾期未付账单的天数（**Avg Days Delinquent**）的数据。为了解决第一个问题，你将使用 OSEMN 中的 OSE 技术对数据进行初步探索。

请遵循以下步骤：

1.  导入必要的库。
2.  从 https://packt.link/g3yft 下载数据集，并将其保存为名为 **Telco_Churn_Data.csv** 的文件。
3.  读取 **Telco_Churn_Data.csv** 数据集，并查看数据集的前几行。你应该得到以下输出：

| Target Churn | Target Code | Current Bill Amt | Avg Calls | Avg Calls Weekdays | Account Age | Percent Increase MOM | Acct Plan Subtype | Complaint Code | Avg Days Delinquent | Current TechSupComplaints |
|---|---|---|---|---|---|---|---|---|---|---|
| No Churn | 0 | 14210 | 17950.000000 | 30297.0000 | 24 | -0.334193 | Gold | Billing Problem | 6.2 | 0 |
| Churn | 1 | 14407 | 0.000000 | 0.0000 | 28 | 0.000000 | Silver | Moving | 1.0 | 0 |
| Churn | 1 | 12712 | 204.666667 | 10393.6667 | 23 | 0.000000 | Gold | Billing Problem | 17.6 | 0 |
| No Churn | 0 | 13807 | 15490.333300 | 41256.3333 | 39 | 0.148986 | Silver | Billing Problem | 0.0 | 0 |
| No Churn | 0 | 3805 | 5075.000000 | 12333.3333 | 23 | -0.686047 | Gold | Billing Problem | 3.8 | 0 |

**图 7.43：read.csv 输出的前几行**

4. 检查数据的长度和形状（行数和列数）。长度应为**4708**，形状应为**(4708, 15)**。

5. 将所有列重命名为可读的格式。通过使用`_`而不是空格来分隔列名，使列名看起来一致，例如，将**Target Code**重命名为**Target_Code**。同时，修复**Avg_Hours_WorkOrderOpenned**列中的拼写错误。你的列名最终应如下所示。

```
Index(['Target_Churn', 'Target_Code', 'Current_Bill_Amt', 'Avg_Calls',
       'Avg_Calls_Weekdays', 'Account_Age', 'Percent_Increase_MOM',
       'Acct_Plan_Subtype', 'Complaint_Code', 'Avg_Days_Delinquent',
       'Current_TechSupComplaints', 'Current_Days_OpenWorkOrders',
       'Equipment_Age', 'Condition_of_Current_Handset',
       'Avg_Hours_WorkOrderOpened'],
      dtype='object')
```

图 7.44：重命名后的列名

> **提示**

你可以使用以下代码来重命名列：
`data.columns=data.columns.str.replace(' ','_')`。

检查数据的描述性统计和分类变量。

6. 将**Target_Code**、**Condition_of_Current_Handset**和**Current_TechSupComplaints**列的数据类型从连续型更改为分类对象类型。

7. 检查是否有任何缺失值。

> **注意**

对于分类值，使用`count()`来替换缺失值；对于连续变量，使用`mean()`来替换缺失值。需要进行插补的列是**Complaint_Code**和**Condition_of_Current_Handset**。

8. 通过首先探索**Target_Churn**变量来进行数据探索。你应该得到以下摘要：

| Target_Churn | Target_Code | Current_Bill_Amt | Avg_Calls | Avg_Calls_Weekdays | Account_Age | Percent_Increase_MOM |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Churn | 1.0 | 20182.709226 | 9348.878298 | 37524.030899 | 25.418452 | -0.281309 |
| No Churn | 0.0 | 19494.510120 | 9194.885309 | 38698.530221 | 26.704254 | 0.255769 |

图 7.45：Target_Churn 的摘要

9. 查找不同变量之间的相关性并解释结果。你应该得到以下统计数据：

| | Target_Code | Current_Bill_Amt | Avg_Calls | Avg_Calls_Weekdays | Account_Age |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Target_Code | 1.000000 | 0.019995 | 0.007375 | -0.014987 | -0.089890 |
| Current_Bill_Amt | 0.019995 | 1.000000 | 0.352535 | 0.428040 | 0.003292 |
| Avg_Calls | 0.007375 | 0.352535 | 1.000000 | 0.727226 | -0.023758 |
| Avg_Calls_Weekdays | -0.014987 | 0.428040 | 0.727226 | 1.000000 | 0.029957 |
| Account_Age | -0.089890 | 0.003292 | -0.023758 | 0.029957 | 1.000000 |
| Percent_Increase_MOM | -0.059899 | -0.015588 | -0.040899 | -0.044496 | -0.004022 |
| Avg_Days_Delinquent | 0.460092 | 0.024285 | 0.019407 | 0.017134 | -0.047542 |
| Current_Days_OpenWorkOrders | 0.002891 | 0.076418 | 0.078428 | 0.065318 | -0.026270 |
| Equipment_Age | 0.042373 | -0.040732 | -0.099348 | -0.103769 | 0.073503 |
| Avg_Hours_WorkOrderOpened | 0.002611 | 0.016852 | 0.013441 | 0.013577 | 0.005059 |

图 7.46：变量的相关性统计

你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_386_0.png)

图 7.47：不同特征的相关性图

> **注意**
相关性仅针对连续变量获得，不适用于分类变量。

350 | 监督学习：预测客户流失

## 10. 执行单变量和双变量分析。

对于单变量分析，使用以下列：**Avg_Calls_Weekdays**、**Avg_Calls**和**Current_Bill_Amt**。你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_387_0.png)

对于双变量分析，你应该得到以下图表。

首先，**Complaint_Code**与**Target_Churn**的关系图：

![](img/389bbabc92eedb1411d3fb01f85446d7_387_1.png)

然后，**Acct_Plan_Subtype**与**Target_Churn**的关系图：

![](img/389bbabc92eedb1411d3fb01f85446d7_388_0.png)

**图 7.50：** 按流失状态划分的客户账户计划子类型分布

然后，**Current_TechSupComplaints**与**Target_Churn**的关系图：

![](img/389bbabc92eedb1411d3fb01f85446d7_388_1.png)

**图 7.51：** 按流失状态划分的客户技术支持投诉分布

接下来，**Avg_Days_Delinquent**与**Target_Code**的关系图：

![](img/389bbabc92eedb1411d3fb01f85446d7_388_2.png)

**图 7.52：** 按流失状态划分的平均逾期天数分布

然后，**Account_Age**与**Target_Code**的关系图：

![](img/389bbabc92eedb1411d3fb01f85446d7_389_0.png)

图 7.53：按流失状态划分的账户年龄分布

最后，**Percent_Increase_MOM**与**Target_Code**的关系图：

![](img/389bbabc92eedb1411d3fb01f85446d7_389_1.png)

图 7.54：按流失/未流失状态划分的月环比使用量百分比增长分布

> **注意**
此活动的解决方案可以通过[此链接](link)找到。

## 数据建模

数据建模，顾名思义，是指创建一个可以定义数据并可用于对新数据点进行推断和预测的模型的过程。数据建模不仅包括构建你的机器学习模型，还包括选择将进入模型的重要特征/列。本节将分为两个部分：*特征选择*和*模型构建*。例如，在尝试解决具有大量特征的流失预测问题时，特征选择可以帮助选择最相关的特征。然后，这些相关特征可用于训练模型（在模型构建阶段）以执行流失预测。

## 特征选择

在构建我们的第一个机器学习模型之前，我们必须进行一些特征选择。考虑一个流失预测的场景，你有大量的列，并且想要执行预测。并非所有特征都会对你的预测模型产生影响。拥有不相关的特征会降低模型的准确性，尤其是在使用线性回归和逻辑回归等算法时。

特征选择的好处如下：

- **减少训练时间：** 更少的列意味着更少的数据，这反过来使算法运行得更快。
- **减少过拟合：** 移除不相关的列使你的算法更不容易受到噪声的影响，从而减少过拟合。
- **提高准确性：** 这提高了你的机器学习模型的准确性。

选择特征的方法如下：

- **单变量特征选择**：这通过基于单变量统计测试选择最佳特征来工作。它找到与输出变量关系最强的特征。
- **递归特征选择**：这通过递归地移除特征并基于剩余特征构建机器学习模型来工作。然后，它使用模型的准确性来找到对预测目标贡献最大的特征组合。
- **主成分分析（PCA）**：PCA是一种创建彼此之间相关性非常低的新变量的方法。这有助于确保每个特征提供额外的信息，而不是冗余信息。
- **基于树的特征选择**：基于树的估计器，如随机森林、装袋和提升，可用于计算特征重要性，进而可用于丢弃不相关的特征。

从前面列表中提到的各种方法中，让我们看看如何在下一个练习中使用基于树的特征选择来处理我们处理过的流失预测数据集。

> **注意**
特征选择方法的详细解释将在下一章中提供。

## 练习 7.07：执行特征选择

在本练习中，你将使用一种在分类任务上表现良好的基于树的选择方法来执行特征选择。在本练习结束时，你将能够提取最相关的特征，然后用于模型构建。

在本练习中，你将使用一种名为**随机森林**的不同分类器。虽然我们将在下一章详细介绍其原理，但本练习的目的是展示如何使用给定模型进行特征选择。使用随机森林分类器的过程与使用scikit-learn进行逻辑回归相同，唯一的区别在于，你需要使用`sklearn.ensemble`包来导入`RandomForestClassifier`，而不是导入`linear_model`。本练习中的步骤将提供更多详细信息。

> **注意**
你需要继续使用与前一个练习相同的Jupyter笔记本。或者，如果你跳过了前一个练习，可以使用位于 https://packt.link/r0YYz 的Jupyter笔记本，其中包含了直到*练习7.06：执行探索性数据分析（EDA）*的所有代码。请在笔记本末尾创建一个新单元格来继续本练习（开始前，请确保从工具栏中选择**Cell**，然后选择**Run All**）。

1. 从`sklearn`库中导入`RandomForestClassifier`和`train_test_split`：

```
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
```

2. 使用以下代码对分类变量进行编码：

```
data.dtypes
### 对分类变量进行编码
data["Geography"] = data["Geography"].astype('category').cat.codes
data["Gender"] = data["Gender"].astype('category').cat.codes
data["HasCrCard"] = data["HasCrCard"].astype('category').cat.codes
data["Churn"] = data["Churn"].astype('category').cat.codes
```

你将从代码中得到以下输出：

```
CreditScore            int64
Geography            category
Gender               category
Age                  float64
Tenure                 int64
Balance              float64
NumOfProducts          int64
HasCrCard            category
IsActiveMember       category
EstimatedSalary      float64
Churn                category
dtype: object
```

图7.55：对分类值进行编码

3. 按如下方式将数据拆分为训练集和测试集：

```
target = 'Churn'
X = data.drop('Churn', axis=1)
y=data[target]

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.15, random_state=123, stratify=y)
```

4. 使用随机森林分类器进行特征选择，拟合模型的代码如下：

```
forest=RandomForestClassifier(n_estimators=500,random_state=1)

forest.fit(X_train,y_train)
```

> **注意**
这里使用随机森林分类器进行特征选择。随机森林模型可以提供出色的结果，因为它使用了大量的分类器，并且也考虑了过拟合问题。

5. 调用随机森林的**feature_importances_**属性以找到重要特征，并将其存储在名为**importances**的变量中：

```
importances=forest.feature_importances_
```

6. 创建一个名为**features**的变量来存储除目标变量**Churn**之外的所有列。使用NumPy的**argsort**函数对**importances**变量中的重要特征进行排序：

```
features = data.drop(['Churn'],axis=1).columns

indices = np.argsort(importances)[::-1]
```

7. 使用Matplotlib的**plt**属性绘制从随机森林获得的重要特征：

```
plt.figure(figsize=(15,4))
plt.title("Feature importances using Random Forest")
plt.bar(range(X_train.shape[1]), importances[indices], color="gray", align="center")
plt.xticks(range(X_train.shape[1]), features[indices], rotation='vertical',fontsize=15)
plt.xlim([-1, X_train.shape[1]])
plt.show()
```

> **注意**
**color**属性的**gray**值用于生成灰度图。你可以使用**red**、**r**等值作为**color**参数的值来获得彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

你应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_395_0.png)

**图7.56：使用随机森林的特征重要性**

从上图中，你可以看到从基于树的特征选择中选出的五个最重要的特征是**年龄**、**估计工资**、**信用评分**、**余额**和**产品数量**。

你还可以将特征重要性显示为pandas DataFrame，当特征数量很多时，这比条形图更有用，因为那种情况下你会得到大量的条形。在这种情况下，使用pandas DataFrame的表格视图来推断特征重要性要容易得多。

8. 使用以下代码将特征及其重要性放入pandas DataFrame中：

```
feature_importance_df = pd.DataFrame({"Feature":features, "Importance":importances})
print(feature_importance_df)
```

你应该获得以下输出。你可以看到**年龄**特征的重要性最高，这与从先前绘制的条形图中推断出的信息相同：

| 特征 | 重要性 |
|---|---|
| CreditScore | 0.143886 |
| Geography | 0.038548 |
| Gender | 0.019299 |
| Age | 0.241954 |
| Tenure | 0.081503 |
| Balance | 0.141760 |
| NumOfProducts | 0.128461 |
| HasCrCard | 0.019139 |
| IsActiveMember | 0.038878 |
| EstimatedSalary | 0.146571 |

**图7.57：** 将特征及其重要性放入pandas DataFrame

现在我们已经提取了所有特征的重要性，我们可以选择最重要的特征并使用它们来训练模型。这个模型构建步骤将在下一节中讨论。

## 模型构建

到目前为止，OSEMN流程步骤帮助我们获取和清理数据、执行EDA并提取最相关的特征。现在，根据我们试图解决的问题，我们可以使用这些特征来训练基于分类或回归的模型。例如，在客户流失预测的情况下，我们可以在最相关的特征上拟合一个逻辑回归模型。

与之前的练习不同，我们将使用**statsmodel**包来拟合逻辑回归模型，因为它提供了额外的功能，如**summary**和**params**。让我们快速看一下它的实现：

1. 导入**statsmodel**包：
2. 创建一个逻辑回归模型并在训练数据集上训练它：

```
import statsmodels.api as sm
```

```
logReg = sm.Logit(y_train, X_train)
logistic_regression = logReg.fit()
```

3. 现在我们可以轻松地获取摘要和模型参数，如下所示：

```
logistic_regression.summary
logistic_regression.params
```

让我们在下一个练习中看看如何做到这一点。

## 练习7.08：构建逻辑回归模型

在上一个练习中，你提取了所有特征的重要性值。接下来，要求你使用五个最相关的特征构建一个逻辑回归模型，以预测客户流失。客户的属性如下：

- **年龄**：50
- **估计工资**：100,000
- **信用评分**：600
- **余额**：100,000
- **产品数量**：2

选择逻辑回归作为流失预测的基础模型是因为其易于解释。

> **注意**

你需要继续使用与前一个练习相同的Jupyter笔记本。或者，如果你跳过了前一个练习，可以使用位于 https://packt.link/T5n4Z 的Jupyter笔记本，其中包含了直到*练习7.07：执行特征选择*的所有代码。请在笔记本末尾创建一个新单元格来继续本练习（开始前，请确保从工具栏中选择**Cell**，然后选择**Run All**）。

执行以下步骤：

1. 导入**statsmodel**包，并仅选择你在上一个练习中获得的前五个特征来拟合你的模型。使用以下代码：

```
import statsmodels.api as sm

top5_features = ['Age','EstimatedSalary','CreditScore','Balance','NumOfProducts']
logReg = sm.Logit(y_train, X_train[top5_features])
logistic_regression = logReg.fit()
```

> **注意**

**statsmodels**是一个Python模块，它提供了用于估计许多不同统计模型的类和函数，以及进行统计检验和统计数据探索的功能。

2. 模型拟合后，获取摘要和你的参数：

```
logistic_regression.summary
logistic_regression.params
```

你将得到以下输出：

```
Age                     0.048335
EstimatedSalary        -0.000001
CreditScore            -0.004470
Balance                 0.000003
NumOfProducts          -0.361678
dtype: float64
```

**图7.58：** 每个特征的系数

请注意，**估计工资**和**余额**的参数可以忽略不计，这表明它们对目标变量的影响比其他三个特征小得多。

3. 创建一个函数来计算系数。该函数将首先将每个特征乘以其系数（在上一步中获得），然后将所有特征的值相加，以计算最终的目标值：

```
coef = logistic_regression.params
def y(coef, Age, EstimatedSalary, CreditScore, Balance, NumOfProducts):
    return coef[0]*Age + coef[1]*EstimatedSalary + coef[2]*CreditScore + coef[1]*Balance + coef[2]*NumOfProducts
```

4. 通过输入以下值来计算客户流失的概率：

**年龄：50**

**预估年薪：100,000**

**信用评分：600**

**账户余额：100,000**

**持有产品数：2**

使用以下代码（这里，我们实现了在*图7.4*中看到的公式）：

```
import numpy as np
y1 = y(coef, 50, 100000, 600, 100000, 2)
p = np.exp(y1) / (1 + np.exp(y1))
p
```

你的输出结果将大约为 **0.38**，这意味着一位*50岁*、预估年薪为*$100,000*、信用评分为*600*、账户余额为*$100,000*且已购买*2*件产品的客户，其流失的可能性为*38.23%*。

5. 在前面的步骤中，你学习了如何使用 **statsmodel** 包。在这一步，你将实现 scikit-learn 的 **LogisticRegression** 模块来构建你的分类器，并在测试数据上进行预测，以找出我们模型的准确率：

```
from sklearn.linear_model import LogisticRegression
```

6. 在之前准备好的分区训练数据上拟合逻辑回归模型：

```
clf = LogisticRegression(random_state=0, solver='lbfgs').fit(X_train[top5_features], y_train)
```

7. 在测试数据上调用 **predict** 和 **predict_proba** 函数：

```
clf.predict(X_test[top5_features])
clf.predict_proba(X_test[top5_features])
```

你将得到以下输出：

```
array([[0.61565033, 0.38434967],
       [0.76717157, 0.23282843],
       [0.78137389, 0.21862611],
       ...,
       [0.552548  , 0.447452  ],
       [0.85311964, 0.14688036],
       [0.75851722, 0.24148278]])
```

图7.59：使用前五个特征对测试数据的预测概率

考虑第一组值——**[0.61565033, 0.38434967]**。第一个索引处的值较高，意味着客户不流失的概率为61.56%，而客户流失的概率为38.44%。

8. 通过调用 **score** 函数来计算模型的准确率：

```
clf.score(X_test[top5_features], y_test)
```

你的输出结果将是 **0.79**。这表明训练好的模型在测试数据集上的准确率为79%。

> **注意**

我们使用了 **lbfgs** 作为优化算法，它近似于 **Broyden-Fletcher-Goldfarb-Shanno** 算法，推荐用于较小的数据集。更多详情可在 scikit-learn 文档 [https://scikit-learn.org/stable/modules/linear_model.html](https://scikit-learn.org/stable/modules/linear_model.html) 中找到。

你已成功使用 **statsmodel** 包实现了逻辑回归。回归模型的系数在*步骤2*中获得，逻辑回归方程在*步骤3*中创建，客户流失的概率在*步骤4*中使用 sigmoid 函数计算。最后，你使用了 scikit-learn 的逻辑回归来预测你的测试数据，并获得了 **79%** 的准确率，这意味着你的模型能够准确预测 **79%** 的测试数据。你将在下一章学习更多关于如何检查模型准确率的内容。

## 解读数据

分析的最后一部分是解读数据，这意味着总结你从分析中获得的见解。这也是我们在整个案例研究中遵循的 OSEMN 流程的最后一步：

- 流失客户的百分比为20.37%（2,037人），未流失客户的百分比为79.63%（7,963人）。
- 总体而言，流失客户的平均信用评分为645.35，平均年龄为44.83岁。
- 流失客户的平均账户余额和预估年薪分别为911,108.53和101,465.67，均高于未流失的客户。
- 流失客户购买产品数量的中位数为1。
- 客户年龄与流失呈29%的正相关。
- 账户余额与流失呈12%的正相关。
- 购买产品数量与客户账户余额呈30%的负相关。
- 德国和西班牙的流失与非流失客户之间的差异小于法国。
- 相对而言，更多的女性客户流失了。购买了3-4件产品的客户流失数量更大。
- 35-45岁年龄段的客户似乎流失更多。随着客户年龄的增长，他们通常流失更多。
- 账户余额为负或较低的客户，其流失量少于账户余额在75,000–150,000之间的客户。
- 从基于树的特征选择中选出的最重要的特征是 **年龄**、**预估年薪**、**信用评分**、**账户余额** 和 **持有产品数**。

既然你已经学习了如何在给定的数据集上训练自己的模型并解读数据，是时候在下一个活动中对流失预测问题执行相同的步骤了。

## 活动 7.02：执行 OSEMN 中的 MN 技术

你正在一家大型电信公司担任数据科学家。营销团队想知道客户流失背后的原因。利用这些信息，他们想制定一个减少客户流失的计划。你的任务是分析客户流失背后的原因并展示你的发现。

在你向营销团队报告了初步发现后，他们希望你构建一个可以预测客户流失的机器学习模型。有了你的结果，营销团队可以向可能流失的客户发送折扣券。使用 OSEMN 中的 MN 技术来构建你的模型。

> **注意**

我们将在本次活动中使用 *活动 7.01，执行 OSEMN 中的 OSE 技术* 的结果。你可以从 [https://packt.link/ogN5G](https://packt.link/ogN5G) 下载笔记本。请使用这个相同的笔记本作为本次活动的起始文件。

1. 导入必要的库。
2. 使用 `the.astype('category').cat.codes` 命令对 `Acct_Plan_Subtype` 和 `Complaint_Code` 列进行编码。
3. 将数据分为训练集（80%）和测试集（20%）。
4. 使用随机森林分类器进行特征选择。你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_403_0.png)

图7.60：使用随机森林的特征重要性

5. 选择前七个特征，并将它们保存在一个名为 **top7_features** 的变量中。
6. 使用 **statsmodel** 包拟合一个逻辑回归模型。
7. 当使用以下数据时，找出客户流失的概率：**平均逾期天数：40，月环比增长百分比：5，工作日平均通话数：39000，当前账单金额：12000，平均通话数：9000，投诉代码：0，以及账户年龄：17。**
给定的客户应有大约81.939%的流失可能性。

> **注意**
本活动的解决方案可通过 [此链接](https://example.com) 找到。

## 总结

预测客户流失是营销分析中最常见的用例之一。流失预测不仅帮助营销团队更好地制定营销活动策略，还帮助组织明智地分配资源。

在本章中，我们探索了如何将数据科学流程用于任何机器学习问题。我们还学习了使用逻辑回归背后的直觉，并看到了它与线性回归的不同之处。我们通过使用 pandas DataFrame 读取数据来查看数据的结构。然后，我们使用了数据清洗技术，如缺失值填充、重命名列和数据类型操作，为数据探索准备数据。我们实现了各种数据可视化技术，如单变量和双变量分析以及相关性图，这使我们能够从数据中发现有用的见解。特征选择是数据建模的另一个重要部分。我们使用基于树的分类器为我们的机器学习模型选择重要特征。最后，我们实现了逻辑回归来找出客户流失的可能性。

在下一章中，我们将学习如何评估我们的模型，如何调整我们的模型，以及如何应用其他更强大的机器学习算法。

# 8 微调分类算法

**概述**

本章将帮助你优化使用分类算法的预测分析，例如**支持向量机**、**决策树**和**随机森林**，这些是scikit-learn机器学习库中最常见的分类算法。此外，你将学习如何实现**基于树的分类模型**，这些模型你之前已用于回归问题。接下来，你将学习如何选择合适的性能指标来评估分类模型的性能。最后，你将把这些技能应用于解决客户流失预测问题，优化并评估预测给定客户是否会流失的最佳分类算法。

## 引言

考虑这样一个场景：你是一家营销分析公司的机器学习负责人。你的公司从亚马逊接手了一个项目，预测用户在节日促销活动期间是否会购买产品。你获得了关于亚马逊网站上客户活动的匿名数据——购买的产品数量、价格、产品类别等。在这种目标变量是离散值的情况下——例如，客户要么购买产品，要么不购买——这类问题被称为**分类问题**。现在有大量分类算法可用于解决此类问题，选择正确的算法是一项关键任务。因此，你将首先开始探索数据集，对其提出一些观察。接下来，你将尝试不同的分类算法，并评估每个分类模型的性能指标，以了解该模型是否足够好，可以被公司使用。最后，你将从训练的所有模型中选出最佳分类算法，该模型将用于预测用户在促销期间是否会购买产品。

在本章中，你将处理类似的问题，了解如何通过使用各种指标评估性能来选择正确的分类算法。选择正确的性能指标并优化、微调和评估模型是构建任何监督机器学习模型的重要部分。此外，选择合适的机器学习模型是一门需要经验的艺术，每种算法都有其优点和缺点。

在上一章中，你学习了最常见的数据科学流程：**OSEMN**。你还学习了如何预处理、探索、建模并最终解释数据。本章建立在你在那里学到的技能之上。你将首先使用最常见的Python机器学习API scikit-learn构建逻辑回归模型，然后学习不同的分类算法及其背后的原理，最后学习如何优化、评估和选择最佳模型。

## 支持向量机

在处理线性可分数据时，**支持向量机（SVM）**学习算法的目标是找到类别之间的边界，以减少分类错误。然而，问题在于可能存在多个决策边界（**B₁**、**B₂**），如下图所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_408_0.png)

因此，问题出现了：哪个边界更好，以及如何定义*更好*。解决方案是使用**间隔**作为优化目标。间隔可以描述为边界与两个最近点（来自不同类别）之间的距离。*图8.2*给出了间隔的直观定义。

SVM算法的目标是最大化间隔。你将在下一节中了解最大化间隔背后的原理。现在，你需要理解SVM线性分类器的目标是在碰到数据点之前增加边界的宽度。算法首先找出超平面的宽度，然后最大化间隔。它选择具有最大间隔的决策边界。

虽然一开始可能看起来太复杂，但你不需要担心，因为算法将在内部执行所有这些任务，并能够为给定的数据点提供目标类别。例如，在上图中，它选择**B₁**，因为与**B₂**相比，它具有更大的间隔。你可以参考*图8.2*中**B₁**和**B₂**决策边界的间隔：

> **注意**

在几何学中，超平面是一个子空间，其维度比其环境空间少一维。例如，在二维空间（例如*图8.1*）的情况下，超平面将是一条线。

![](img/389bbabc92eedb1411d3fb01f85446d7_409_0.png)

图8.2：具有不同宽度/间隔的决策边界

以下是SVM算法的优点和缺点：

### 优点

- SVM在处理高维数据时非常有效，其中维度数量多于训练样本数量。
- SVM以其使用**核**函数而闻名，使其成为一个非常通用的算法。

> **注意**

核方法是用于将数据从低维空间转换到高维空间，或反之亦然的数学函数。核函数背后的思想是，在一个维度空间中线性不可分的数据可能在更高维度空间中线性可分。

### 缺点

- SVM不直接计算概率，而是使用五折交叉验证来计算概率，这可能使算法相当慢。
- 对于高维数据，选择**核**函数和正则化项非常重要，这可能使过程非常慢。

## 最大间隔背后的原理

![](img/389bbabc92eedb1411d3fb01f85446d7_410_0.png)

SVM中采用大间隔的逻辑在于，与小间隔相比，它们具有更低的泛化误差，小间隔可能导致数据过拟合。

考虑图8.3，其中你有两个类别的数据点——正方形和圆形。最接近边界的数据点被称为支持向量，因为它们用于计算间隔。边界左侧的间隔被称为负超平面，边界右侧的间隔被称为正超平面。

让我们考虑正负超平面如下：

$$w^T x_{pos} + b_0 = 1$$
$$w^T x_{neg} + b_1 = -1$$

**图8.4：正负超平面方程**

在前面的方程中：

- **w** 指的是超平面的斜率。
- **b₀** 和 **b₁** 指的是超平面的截距。
- **T** 指的是转置。
- **x_pos** 和 **x_neg** 分别指正负超平面穿过的点。

前面的方程也可以看作是直线方程：**y = mx + c**，其中**m**是斜率，**c**是截距。由于这种相似性，SVM被称为SVM**线性**分类器。

将前面两个方程相减，你得到以下结果：

$$w^T(x_{pos} - x_{neg}) = 2$$

**图8.5：两个独立超平面的组合方程**

通过向量**w**对方程进行归一化，你得到以下结果，其中**m**指的是你拥有的数据点，**i**指的是第$i^{th}$个数据点：

![](img/389bbabc92eedb1411d3fb01f85446d7_412_0.png)

图8.6：归一化方程

你将前面的方程简化如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_412_1.png)

图8.7：间隔m的方程

现在，**目标函数**是通过在决策边界应正确分类所有点的约束下最大化间隔获得的。

现在，一旦你有了决策边界，你可以使用以下方程根据点位于决策边界的哪一侧来对点进行分类：

![](img/389bbabc92eedb1411d3fb01f85446d7_412_2.png)

图8.8：在超平面上分离数据点的方程

要实现基于SVM的分类器，你可以使用scikit-learn模块，如下所示：

1. 从scikit-learn导入**svm**：

```
from sklearn import svm
```

2. 创建一个SVM模型实例，随后将用于在数据集上进行训练：

```
model = svm.SVC()
```

在上述函数中，你还可以指定核函数类型（**linear**、**sigmoid**、**rbf** 等）、正则化参数 **C**、核函数的 gamma 值等。你可以在此处查阅所有可用参数及其默认值的完整列表：[https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC)。

3. 一旦你有了模型实例，就可以使用 **model.fit(X_train, y_train)** 来训练模型，并使用 **model.predict(X)** 来获取预测结果。

到目前为止，你一直在处理硬间隔，它不允许任何错误。换句话说，来自一个类的所有实例必须位于间隔的一侧。然而，这种严格的行为可能会影响模型的泛化能力。为了解决这个问题，你可以使用软间隔分类器。

## 线性不可分情况

对于线性不可分的情况，如下图所示，你无法使用硬间隔分类器。解决方案是引入一种新型分类器，称为软间隔分类器，它使用松弛变量 ξ。松弛变量通过允许一些错误，将上一节讨论的方程转化为不等式，如 *图 8.9* 所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_413_0.png)

> **注意**

硬间隔指的是零误差的模型拟合；因此，你不能对上图使用硬间隔分类器。另一方面，软间隔允许模型拟合存在一些误差，如上图中蓝色圆圈标出的点所示。

软间隔SVM的工作原理如下：

1. 引入松弛变量
2. 放松约束条件
3. 对松弛进行惩罚

![](img/389bbabc92eedb1411d3fb01f85446d7_414_0.png)

可以通过将松弛变量添加到 *图 8.5* 中的方程来改变线性约束，如下所示：

```
$$w^T x_i + b_0 \geq 1 - \xi_i \quad if \ y_i = 1$$
$$w^T x_i + b_0 \leq -1 + \xi_i \quad if \ y_i = -1$$
$$for \ i = 1 \ldots \ldots N \ where \ N \ is \ the \ no \ of \ sample$$
```

线性不可分数据点的**目标函数**通过最小化以下表达式获得：

$$\frac{1}{2}||w||^2 + C\left(\sum_{i} \xi_{i}\right)$$

图 8.12：需要最小化的目标函数

这里，**C** 是惩罚成本参数（正则化）。这个参数 **C** 可以在调用 **svm.SVC()** 函数时指定为参数，如上一节所述。

## 使用核函数的线性不可分情况

在前面的例子中，你看到了如何使用软间隔SVM和松弛变量来对数据集进行分类。然而，可能存在数据很难分离的情况。例如，在下图中，使用松弛变量和线性超平面将不可能找到决策边界：

![](img/389bbabc92eedb1411d3fb01f85446d7_415_0.png)

图 8.13：线性不可分的数据点

在这种情况下，你可以使用核函数的概念，它创建原始特征（$\mathbf{x}_1, \mathbf{x}_2$）的非线性组合，通过映射函数 $\phi$ 投影到更高维的空间，使其线性可分：

![](img/389bbabc92eedb1411d3fb01f85446d7_416_0.png)

这种显式特征映射的问题在于特征的维度可能非常高，这使得在内存中显式表示变得困难。这可以通过使用核技巧来缓解。**核技巧**基本上是用核 $\phi \cdot \mathbf{x}_i^T \phi (\mathbf{x}_j)$ 替换了点积 $\mathbf{x}_i^T \mathbf{x}_j$，其定义如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_416_1.png)

核函数有不同的类型，即：

- 线性核：$\varkappa(x_i, x_j) = (x_i, x_j) = (x_i)^T(x_j)$
- 多项式核（度 d）：$\varkappa(x_i, x_j) = (x_i^T x_j + 1)^d$
- 高斯核：$\varkappa(x_i, x_j) = exp\left(-\frac{\|x_i-x_j\|^2}{2\sigma^2}\right)$

这也表示为 $\varkappa(x_i, x_j) = exp\left(-\gamma\|x_i - x_j\|^2\right)$

其中 $\gamma = \frac{1}{2\sigma^2}$ 是一个需要优化的自由参数，也称为 gamma。

**图 8.16：不同的核函数**

核函数也可以被解释为一个相似度函数，其值介于 0（完全不相似的样本）和 1（完全相同的样本）之间。

在 scikit-learn 中，有以下核函数可用：

- linear: $(x, x')$
- polynomial: $(\gamma(x, x') + r)^d$。$d$ 由关键字 degree 指定，$r$ 由 coef0 指定。
- rbf: $exp(-\gamma\|x - x'\|^2)$。gamma 由关键字 gamma 指定，必须大于 0。
- sigmoid ($tanh(\gamma(x, x') + r)$)，其中 $r$ 由 coef0 指定。

**图 8.17：scikit-learn 中实现的不同核函数**

因此，你可以如下使用它们：

```
svm.SVC(kernel='poly', C=1)
```

在这里，你可以使用不同的核函数（如 **'linear'**、**'poly'** 等）来更改核函数，这与我们在 *图 8.17* 中描述的类似。

既然你已经了解了SVM算法的细节以及如何使用 scikit-learn 模块实现SVM分类器，现在是时候将这些技能付诸实践，在 Shill Bidding 数据集上训练一个SVM分类器了。

## 练习 8.01：在数据集上训练SVM算法

在这个练习中，你将使用 Shill Bidding 数据集，其文件名为 **Shill_Bidding_Dataset.csv**。你可以从以下链接下载此数据集：[https://packt.link/GRn3G](https://packt.link/GRn3G)。这是你在 *练习 7.01：在 Shill Bidding 数据集上比较线性回归和逻辑回归的预测* 中介绍过的同一个数据集。你的目标是使用这些信息来预测拍卖是否表现出正常行为（0 表示正常行为，1 表示异常行为）。你将使用SVM算法来构建你的模型：

1. 从 **sklearn** 库中导入 **pandas**、**numpy**、**train_test_split**、**cross_val_score** 和 **svm**：

```
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn import svm
from sklearn.model_selection import cross_val_score
import numpy as np
```

2. 使用 pandas 将数据集读入名为 **data** 的 DataFrame，如下所示，并查看数据的前几行：

```
data=pd.read_csv("Shill_Bidding_Dataset.csv")
```

> **注意**

如果你下载的 CSV 文件存储在与运行 Jupyter notebook 不同的目录中，你需要更改上述命令中加粗的路径。

3. 首先，删除与案例研究无关的列。这些是 ID 列，因此对于每个条目都是唯一的。由于它们的唯一性，它们不会为模型增加任何价值，因此可以删除：

```
# 删除无关列
data.drop(["Record_ID","Auction_ID","Bidder_ID"],axis=1,
          inplace=True)

data.head()
```

你的输出将如下所示：

| Bidder_Tendency | Bidding_Ratio | Successive_Outbidding | Last_Bidding | Auction_Bids | Starting_Price_Average | Early_Bidding |
|---|---|---|---|---|---|---|
| 0 | 0.200000 | 0.400000 | 0.0 | 0.000028 | 0.0 | 0.993593 | 0.000028 |
| 1 | 0.024390 | 0.200000 | 0.0 | 0.013123 | 0.0 | 0.993593 | 0.013123 |
| 2 | 0.142857 | 0.200000 | 0.0 | 0.003042 | 0.0 | 0.993593 | 0.003042 |
| 3 | 0.100000 | 0.200000 | 0.0 | 0.097477 | 0.0 | 0.993593 | 0.097477 |
| 4 | 0.051282 | 0.222222 | 0.0 | 0.001318 | 0.0 | 0.000000 | 0.001242 |

图 8.18：拍卖数据的前几行

4. 检查数据类型，如下所示：

```
data.dtypes
```

你将得到以下输出。浏览一下，你可以看到所有列都有合适的数据类型，因此你不需要在这里进行任何进一步的预处理：

```
Bidder_Tendency          float64
Bidding_Ratio            float64
Successive_Outbidding    float64
Last_Bidding             float64
Auction_Bids             float64
Starting_Price_Average   float64
Early_Bidding            float64
Winning_Ratio            float64
Auction_Duration           int64
Class                      int64
dtype: object
```

图 8.19：拍卖数据集的数据类型

5. 使用以下代码查找任何缺失值：

```
data.isnull().sum()  ### 检查缺失值
```

你应该得到以下输出：

```
Bidder_Tendency           0
Bidding_Ratio             0
Successive_Outbidding     0
Last_Bidding              0
Auction_Bids              0
Starting_Price_Average    0
Early_Bidding             0
Winning_Ratio             0
Auction_Duration          0
Class                     0
dtype: int64
```

**图 8.20：检查缺失值**

既然没有缺失值了，就在数据集上训练SVM算法。

6. 将数据拆分为训练集和测试集，并保存为 **X_train**、**X_test**、**y_train** 和 **y_test**，如下所示：

```
target = 'Class'
X = data.drop(target,axis=1)
y = data[target]
X_train, X_test, y_train, y_test = train_test_split(X.values,y,test_size=0.50,random_state=123, stratify=y)
```

7. 拟合一个 **C=1** 的线性SVM模型：

> **注意**
>
> C是正则化的惩罚成本参数。请参考*图 8.12*中提到的SVM算法中关于线性不可分数据点的目标函数。

```
clf_svm=svm.SVC(kernel='linear', C=1)
clf_svm.fit(X_train,y_train)
```

你将得到以下输出：

```
SVC(C=1, kernel='linear')
```

> **注意**
>
> 输出可能会因你的系统不同而略有差异。

8. 使用以下代码计算准确率得分：

```
clf_svm.score(X_test, y_test)
```

你将得到以下输出：

```
0.9775387535590003
```

对于拍卖数据集，SVM分类器的准确率得分约为97.75%。这意味着它可以准确预测 **97.75%** 的测试数据。

## 决策树

**决策树**主要用于分类任务。它们是一种非参数形式的监督学习方法，这意味着与SVM中需要指定**核类型、C、gamma**和其他参数不同，决策树不需要指定此类参数。这也使得它们非常容易使用。顾名思义，决策树使用基于树的结构来做出决策（找到目标变量）。决策树的每个“分支”都是通过遵循一个规则形成的，例如，“某个特征是否大于某个值？——是或否。”决策树只需极少的修改即可同时用作回归器和分类器。以下是使用决策树进行分类的优缺点：

### 优点

- 决策树易于理解和可视化。
- 它们可以处理数值型和分类型数据。
- 决策树对数据清洗的要求非常低，因为它们可以处理缺失数据。
- 它们是非参数机器学习算法，不对空间分布和分类器结构做任何假设。
- 它是一个白盒模型，而不是像神经网络那样的黑盒模型，并且可以使用布尔值解释分裂的逻辑。

### 缺点

- 决策树很容易过拟合数据，需要剪枝来防止模型过拟合。简单回顾一下，当模型开始学习数据点中的随机性，而不是只关注数据点中的固有模式时，就会发生过拟合。这会导致模型失去泛化能力。
- 它们不适合不平衡数据，在这种情况下你可能会得到一个有偏的决策树。决策树会尝试根据多数类来分裂节点，因此泛化能力不是很好。解决方法是在应用决策树之前平衡你的数据。例如，大多数医疗数据集，如印度脊髓灰质炎患者数量的数据集，都是不平衡数据集。这是因为患病人群的百分比与未患病人群相比非常小。

与SVM分类器类似，使用scikit-learn模块实现决策树分类器非常容易：

1. 从scikit-learn模块导入 **tree** 子模块：
2. 同时，导入 **export_graphviz** 函数，该函数将用于可视化创建的树：
3. 要在Jupyter Notebooks中绘制树，请导入 **Image** 子模块：
4. 你还需要导入 **StringIO** 模块，将文本转换为图像：
5. 创建一个决策树分类器实例：

```
from sklearn import tree
```

```
from sklearn.tree import export_graphviz
```

```
from IPython.display import Image
```

```
from sklearn.externals.six import StringIO
```

```
clf_tree = tree.DecisionTreeClassifier()
```

你可以使用 **clf_tree.fit(X_train,y_train)** 将决策树分类器拟合到训练数据集上。

6. 同样，为了使用分类器进行预测，请使用 `clf_tree.predict(X)`。
7. 决策树训练完成后，使用以下代码通过 `export_graphviz` 函数绘制它：

```
dot_data = StringIO()
export_graphviz(clf_tree, out_file=dot_data, filled=True, rounded=True, class_names=['Positive','Negative'], max_depth = 3, special_characters=True, feature_names=X.columns.values)
graph = pydotplus.graph_from_dot_data(dot_data.getvalue())
Image(graph.create_png())
```

这里，`class_names` 是一个存储目标变量类名的列表。例如，如果你想预测给定的人是否患有脊髓灰质炎，目标类名可以是 **Positive** 或 **Negative**。

既然我们已经讨论了决策树及其实现，让我们在下一个练习中使用它们，这个练习使用的是我们之前用过的同一个Shill Bidding数据集。

## 练习 8.02：在数据集上实现决策树算法

在这个练习中，你将使用决策树在上一个练习中使用的同一个拍卖数据集上构建模型。在处理任何分类任务时，在同一个数据集上训练不同的分类器是非常常见的做法。训练多个不同类型的分类器可以更容易地为任务选择合适的分类器。

> **注意**
>
> 确保你使用与上一个练习相同的Jupyter notebook。

1. 导入 **tree, graphviz, StringIO, Image, export_graphviz,** 和 **pydotplus**：

```
import graphviz
from sklearn import tree
from sklearn.externals.six import StringIO
from IPython.display import Image
from sklearn.tree import export_graphviz
import pydotplus
```

2. 使用以下代码拟合决策树分类器：

```
clf_tree = tree.DecisionTreeClassifier()
clf_tree = clf_tree.fit(X_train, y_train)
```

3. 使用图形绘制决策树。在这个图中，你将使用 **export_graphviz** 来可视化决策树。你将使用决策树分类器的输出作为输入 **clf**。目标变量将是 **class_names**，即 **Normal** 或 **Abnormal**。

```
dot_data = StringIO()
export_graphviz(clf_tree, out_file=dot_data, filled=True, rounded=True, class_names=['Normal','Abnormal'], max_depth = 3, special_characters=True, feature_names=X.columns.values)
graph = pydotplus.graph_from_dot_data(dot_data.getvalue())
Image(graph.create_png())
```

上述代码片段的输出将是一个深度为3的决策树的图形可视化。虽然一开始可能看起来不太直观，但它有一个有趣的目的，即显示每个节点使用了什么规则。例如，在最开始，比较的是 **Successive_Outbidding** 特征。如果值小于或等于0.25，则遵循左分支，否则遵循右分支。请注意，输出可能会略有不同，因为决策树使用随机性来拟合模型。

![](img/389bbabc92eedb1411d3fb01f85446d7_425_0.png)

4. 使用以下代码计算准确率得分：

```
clf_tree.score(X_test, y_test)
```

你应该得到一个接近0.9981的输出，这意味着我们的决策树分类器的准确率得分约为99.81%。因此，我们的分类器可以正确预测99.81%的测试数据。

虽然我们已经讨论了决策树的基础知识及其实现，但我们还没有深入探讨该算法的理论细节。在接下来的章节中，我们将首先介绍与决策树相关的术语以及决策树算法的工作原理。

## 决策树的重要术语

决策树因其遵循的倒置树状结构而得名。在普通树中，底部是根，最顶端是树的叶子。由于决策树遵循相反的结构，最顶端的节点被称为**根节点**。简单来说，节点是决策树中最小的单元。每个节点都有特定的规则来决定下一步走向（遵循哪个**分支**）。决策树的最后节点或**终端节点**被称为**叶子**。这是进行目标变量预测的地方。当提供新的输入进行预测时，它首先到达根节点，然后向下移动到叶子节点进行预测。

如你所理解，根据数据集中可用的特征，可以创建大量的决策树。在下一节中，你将看到如何在节点上选择特定特征，这有助于从庞大的样本空间中选择一棵决策树。

## 决策树算法公式化

决策树使用多种算法在根节点或子节点处进行分裂。决策树会遍历所有特征，并选择能产生最同质子节点的特征。对于分类任务，它基于信息增益来决定最同质的子节点。让我们先讨论信息增益。简而言之，决策树中的每个节点代表一个特征，每个分支代表一个决策规则，每个叶子代表一个结果。它是一种类似流程的结构。

### 信息增益

这详细说明了一个特征将包含多少关于类别的“信息”。完全可分离或可分区的特征将给我们最大的信息，而不能完全分离或可分区的特征将给我们较少的信息：

$$IG(D_p, f) = I(D_p) - \frac{N_{left}}{N_p} I(D_{left}) - \frac{N_{right}}{N_p} I(D_{right})$$

图 8.22：信息增益公式

这里，**IG** = 信息增益，**I** = 不纯度，**f** = 特征，**D_p** = 父数据集，**D_left** = 左子数据集，**D_right** = 右子数据集，**N_p** = 父数据集中的样本总数，**N_left** = 左子数据集中的样本数，**N_right** = 右子数据集中的样本数。

不纯度可以使用以下三种标准中的任何一种来计算：

- 基尼不纯度
- 熵
- 误分类率

让我们逐一探讨每个标准。

### 基尼不纯度

基尼指数可以定义为最小化误分类概率的标准：

$$I_g(t) = \sum_{i=1}^{k} p(i|t)(1 - p(i|t)) = 1 - \sum_{i=1}^{k} p(i|t)^2$$

**图 8.23：基尼不纯度**

这里，**k** = 类别数量，**p (i | t)** = 属于特定节点 **t** 的类别 **k** 的样本比例。

对于二分类问题，你可以将上述方程简化如下：

$$I_g(t) = 1 - (p^2 + q^2)$$

其中
$p = 成功概率$
$q = 失败概率$

**图 8.24：二分类的简化基尼不纯度公式**

### 熵

熵可以定义为最大化互信息的标准：

$$I_h(t) = -\sum_{i=1}^{k} p(i|t) \log_2 p(i|t)$$

图 8.25：熵公式

这里，**p(i|t)** = 属于特定节点 **t** 的类别 **k** 的样本比例。如果所有样本都属于同一类，则熵为零；而如果类别分布均匀，则熵达到最大值。

对于二分类问题，你可以将上述方程简化如下：

$$I_h(t) = -p \log_2 p - q \log_2 q$$
其中，
$p$ = 成功概率
$q$ = 失败概率

图 8.26：简化方程

### 误分类误差

误分类误差的公式如下：

$$I_e(t) = 1 - \max\{p(i|t)\}$$

图 8.27：误分类公式

基尼不纯度和熵通常给出相同的结果，可以使用其中任何一个来计算不纯度。为了剪枝，你可以使用误分类误差。

示例：让我们参考一个非常流行的数据集——泰坦尼克号数据集。该数据集提供了关于1912年泰坦尼克号在大西洋沉没这一不幸事件的数据。虽然该数据集有大量特征——例如乘客的性别、登船记录以及支付的票价——但为了简单起见，你将只考虑两个特征，**性别**和**登船地点**，来判断一个人是否幸存：

![](img/389bbabc92eedb1411d3fb01f85446d7_429_0.png)

**登船地点**的基尼指数不纯度如下：

$I_g(D_p) = 1 - (0.5^2 + 0.5^2) = 0.5$

$I_g(D_{\text{left}}^{\text{embarked}}) = 1 - \left(\left(\frac{30}{50}\right)^2 + \left(\frac{20}{50}\right)^2\right) = 0.48$

$I_g(D_{\text{right}}^{\text{Not embarked}}) = 1 - \left(\left(\frac{20}{50}\right)^2 + \left(\frac{30}{50}\right)^2\right) = 0.48$

$IG(D_p, embarked) = I(D_p) - \frac{N_{left}}{N_p}I(D_{left}) - \frac{N_{right}}{N_p}I(D_{right}) = 0.5 - \frac{50}{100}0.48 - \frac{50}{100}0.48 = 0.02$

图 8.29：使用基尼不纯度计算的信息增益（登船地点）

**性别**的基尼指数不纯度如下：

$I_g(D_p) = 1 - (0.5^2 + 0.5^2) = 0.5$

$I_g(D_{\frac{left}{male}}) = 1 - \left(\left(\frac{0}{40}\right)^2 + \left(\frac{40}{40}\right)^2\right) = 0$

$I_g(D_{\frac{right}{female}}) = 1 - \left(\left(\frac{50}{60}\right)^2 + \left(\frac{10}{60}\right)^2\right) = 0.28$

$IG(D_p, sex) = I(D_p) - \frac{N_{left}}{N_p}I(D_{left}) - \frac{N_{right}}{N_p}I(D_{right}) = 0.5 - \frac{40}{100} * 0 - \frac{60}{100} * 0.28 = 0.33$

**图 8.30：** 使用基尼不纯度计算的信息增益（性别）

根据计算出的信息增益，决策树将基于**性别**特征进行分裂，其信息增益值为**0.33**。

> **注意**

同样，可以使用熵和误分类来计算信息增益。鼓励你自己尝试这两种计算。

到目前为止，我们已经介绍了两种流行的分类算法——SVM和决策树分类器。现在是时候提升一个层次，讨论一个非常强大的分类算法——随机森林。顾名思义，随机森林分类器不过是一个森林或决策树的集合。让我们在下一节中更详细地探讨。

## 随机森林

你之前看到的决策树算法面临着过拟合的问题。由于你只在训练数据上拟合了一棵树，如果没有适当的剪枝，这棵树很有可能会过拟合数据。例如，参考我们在本章开头讨论的亚马逊销售案例研究，如果你的模型学会关注数据中的内在随机性，它将尝试将其作为未来预测的基准。考虑这样一种情况：100名顾客中有90人购买了胡须清洗剂，主要是因为他们大多数是留胡子的男性。

然而，你的模型开始认为这与性别无关，因此下次有人在促销期间登录时，它将开始推荐胡须清洗剂，即使那个人可能是女性。不幸的是，这些事情非常常见，但确实会损害业务。这就是为什么处理模型的过拟合非常重要。**随机森林**算法通过平均多个决策树来减少方差/过拟合，而这些决策树各自都存在高方差的问题。

随机森林是监督机器学习的一种集成方法。集成方法结合从多个基础估计器/分类器获得的预测，以提高整体预测的鲁棒性。集成方法分为以下两种类型：

- **Bagging**：数据被随机分成几个子集，模型在每个子集上进行训练。多个估计器彼此独立地构建，然后将预测结果取平均，这最终有助于减少方差（过拟合）。随机森林属于这一类。
- **Boosting**：在提升的情况下，基础估计器是顺序构建的，每个构建的模型都非常弱。因此，目标是按顺序构建模型，其中后续模型试图减少前一个模型的误差，从而减少偏差（欠拟合）。像CatBoost和XGBoost这样的高级机器学习算法属于这一类。

让我们借助*图 8.31*来理解随机森林算法的工作原理：

1. 从训练数据中随机选择一个大小为 *m* 的自助样本（有放回抽样）。这将训练数据分成诸如**Data1**、**Data2**等子集。
2. 在每个自助样本实例上生长决策树。这些决策树可以称为**Learner1**、**Learner2**等。
3. 随机选择 *d* 个特征，不放回。
4. 每个节点使用基于目标函数（可能是信息增益）选择的 *d* 个特征进行分裂。
5. 重复*步骤 1-4* *k* 次。最终，这为每个子集生成**Model1**、**Model2**等。

6. 所有来自多棵树的预测结果被汇总，并通过多数投票分配一个类别标签。这一步在*图8.31*中被称为**模型组合器**：

![](img/389bbabc92eedb1411d3fb01f85446d7_432_0.png)

图8.31：随机森林模型的工作原理

以下是随机森林算法的优缺点：

## **优点**

-   它不会过拟合，因为你取的是所有预测结果的平均值。
-   它可用于获取特征重要性。
-   它可用于回归和分类任务。
-   它可用于高度不平衡的数据集。
-   它可以处理缺失数据。

## **缺点**

-   它存在偏差，尽管它降低了方差。
-   它主要是一个黑箱模型，难以解释。

与决策树算法类似，你可以使用scikit-learn模块实现一个随机森林分类器，如下所示：

1.  从scikit-learn导入**RandomForestClassifier**：

```
from sklearn.ensemble import RandomForestClassifier
```

2.  创建一个随机森林分类器的实例。你可以指定树的数量（**n_estimators**）、树的最大深度、随机状态（以增加结果的可重复性）等。完整的参数列表可以在[https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)找到。

```
clf = RandomForestClassifier(n_estimators=20, max_depth=None,
                            min_samples_split=7,
                            random_state=0)
```

3.  接下来，你可以使用**clf.fit(X_train,y_train)**在训练数据集上拟合分类器，并使用**clf.predict(X)**对输入数据进行预测。

既然我们已经讨论了使用scikit-learn实现随机森林，让我们在Shill Bidding数据集上训练一个随机森林模型，看看它与我们目前训练的其他分类器所获得的准确率相比如何。

## 练习8.03：在数据集上实现随机森林模型

在这个练习中，你将使用随机森林在之前使用的相同拍卖数据集上构建一个模型。请确保使用与前面练习相同的Jupyter笔记本：

1.  导入随机森林分类器：

```
from sklearn.ensemble import RandomForestClassifier
```

2.  使用以下代码将随机森林分类器拟合到训练数据：

```
clf = RandomForestClassifier(n_estimators=20, max_depth=None,
                            min_samples_split=7, random_state=0)
clf.fit(X_train,y_train)
```

运行上述代码后，你将得到以下输出。请注意，输出可能因系统而异。

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

3.  计算准确率分数：

```
clf.score(X_test, y_test)
```

你应该得到一个接近**0.9896**的输出，这意味着随机森林分类器的准确率约为99%。

既然你已经在相同的数据集上实现了所有三种经典算法，让我们快速比较一下它们的准确率。

## 经典算法——准确率比较

在前面的章节中，我们介绍了每种算法背后的数学原理，并了解了它们的优缺点。通过三个练习，你在相同的数据集上实现了每种算法。在*图8.32*中，你可以看到你获得的准确率百分比的总结。回到本章开头我们讨论的亚马逊案例研究，很明显你会选择决策树分类器来预测客户是否会在促销期间购买产品：

| 分类器 | 准确率百分比 |
| :--- | :--- |
| SVM | 97.75% |
| 决策树 | 99.81% |
| 随机森林 | 98.96% |

**图8.32：** 准确率百分比比较

让我们测试一下你目前学到的技能，进行一个活动，在这个活动中你将实现你目前学到的所有算法。稍后，你将了解为什么准确率不一定是选择模型的唯一因素。

## 活动8.01：实现不同的分类算法

在这个活动中，你将继续使用上一章使用的电信数据集（**Telco_Churn_Data.csv**），并使用scikit-learn API从该数据集构建不同的模型。你的营销团队对初步发现印象深刻，他们现在希望你构建一个可以预测客户流失的机器学习模型。该模型将被营销团队用来向可能流失的客户发送折扣券。为了构建最佳预测模型，尝试不同的算法并找出表现最佳的算法供营销团队使用非常重要。在这个活动中，你将使用逻辑回归、SVM和随机森林算法，并比较从这三个分类器获得的准确率。

> **注意**

在*活动7.02，执行OSEMN的MN*中，你将七个最重要的特征保存到了**top7_features**变量中。你将使用这些特征来构建我们的机器学习模型。请从[https://packt.link/buxSG](https://packt.link/buxSG)处的**Activity8.01_starter.ipynb**笔记本继续，以实现以下部分给出的步骤。

请按照以下步骤操作：

1.  导入逻辑回归、决策树、SVM和随机森林算法的库。
2.  将各个模型拟合到**clf_logistic**、**clf_svm**、**clf_decision**和**clf_random**变量。

    使用以下参数以确保你的结果与我们的结果大致接近：对于逻辑回归模型，使用**random_state=0**和**solver='lbfgs'**；对于SVM，使用**kernel='linear'**和**C=1**；对于随机森林模型，使用**n_estimators=20**、**max_depth=None**、**min_samples_split=7**和**random_state=0**。
3.  使用**score**函数获取每种算法的准确率。

在本活动结束时，你应该得到与下图中列出的每个模型相似的准确率分数：

| 算法 | 准确率 |
| :--- | :--- |
| 逻辑回归 | 0.745 |
| SVM | 0.765 |
| 决策树 | 0.748 |
| 随机森林 | 0.810 |

图8.33：电信数据集上不同算法准确率的比较

> **注意**

此活动的解决方案可通过[此链接](https://packt.link/buxSG)找到。

## 机器学习模型的数据预处理

在训练任何机器学习模型之前预处理数据可以在很大程度上提高模型的准确性。因此，在数据集上训练机器学习算法之前预处理数据非常重要。数据预处理包括以下方法：标准化、缩放和归一化。让我们逐一看看这些方法。

## 标准化

大多数机器学习算法假设所有特征都以零为中心，并且具有相同数量级的方差。在逻辑回归和线性回归等线性模型的情况下，目标函数中使用的一些参数假设所有特征都以零为中心并具有单位方差。如果某个特征的值远高于其他一些特征，那么该特征可能会主导目标函数，估计器可能无法从其他特征中学习。在这种情况下，可以使用标准化来重新缩放特征，使其均值为0，方差为1。以下公式用于标准化：

![](img/389bbabc92eedb1411d3fb01f85446d7_436_0.png)

图8.34：标准化

这里，$x^i$是输入数据，$\mu_x$是均值，$\sigma_x$是标准差。标准化对于梯度下降等优化算法最有用。scikit-learn API有**StandardScaler**实用程序类。让我们在下一个练习中看看如何使用**StandardScaler**实用程序类来标准化数据，你将使用*第7章，监督学习：预测客户流失*中使用的流失预测数据。我们提供以下使用**StandardScaler**实用程序类的示例实现：

1.  从scikit-learn导入**preprocessing**库。它包含**StandardScaler**实用程序类的实现：

```python
from sklearn import preprocessing
```

2.  接下来，在一组值上拟合缩放器——这些值通常是训练数据集的属性：

```python
scaler = preprocessing.StandardScaler().fit(X_train)
```

3. 一旦准备好缩放器，你就可以用它来转换训练集和测试集的属性：

```
X_train_scalar=scaler.transform(X_train)
X_test_scalar=scaler.transform(X_test)
```

现在，你将在下一个练习中使用相同的步骤来标准化银行客户流失预测问题中的数据。

## 练习 8.04：标准化数据

在本练习中，你将使用*第7章，监督学习：预测客户流失*中使用的银行客户流失预测数据。在上一章中，你使用随机森林进行了特征选择。为你的银行客户流失预测数据选择的特征是**年龄**、**估计薪资**、**信用评分**、**余额**和**产品数量**。

在本练习中，你的目标是在完成特征选择后对数据进行标准化。通过回顾上一章，可以清楚地看到数据未经过标准化；因此，在本练习中，你将实现**StandardScaler**来将数据标准化为零均值和单位方差。确保你使用与前两个练习相同的笔记本。你可以从这个链接复制笔记本：[https://packt.link/R0vtb](https://packt.link/R0vtb)：

1. 导入**preprocessing**库：

```
from sklearn import preprocessing
```

2. 查看包含**年龄**、**估计薪资**、**信用评分**、**余额**和**产品数量**特征的前五行：

```
X_train[top5_features].head()
```

你将得到以下输出：

| | Age | EstimatedSalary | CreditScore | Balance | NumOfProducts |
|---|---|---|---|---|---|
| **490** | 29.0 | 196356.17 | 591 | 97541.24 | 1 |
| **5555** | 39.0 | 164018.98 | 614 | 0.00 | 2 |
| **9235** | 27.0 | 80587.27 | 462 | 176913.52 | 1 |
| **6594** | 40.0 | 57817.84 | 747 | 0.00 | 1 |
| **6671** | 49.0 | 187811.71 | 677 | 0.00 | 2 |

图 8.35：top5_features 的前几行

3. 使用以下代码在**X_train**数据上拟合**StandardScaler**函数：

```
scaler = preprocessing.StandardScaler().fit(X_train[top5_features])
```

4. 检查均值和缩放值。使用以下代码显示五列的均值：

```
scaler.mean_
```

你应该得到以下输出：

```
array([3.89098824e+01, 1.00183902e+05, 6.49955882e+02,
       7.61412119e+04, 1.52882353e+00])
```

5. 现在检查缩放值：

```
scaler.scale_
```

你应该得到以下输出：

```
array([1.03706201e+01, 5.74453373e+04, 9.64815072e+01,
       6.24292333e+04, 5.80460085e-01])
```

前面的输出显示了五列的缩放值。你可以注意到均值略有降低，使得整个数据集成为一个更好的缩小版本。

> **注意**

你可以在 [https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html) 阅读更多关于前面两个函数的信息。

6. 将**transform**函数应用于**X_train**数据。此函数通过居中和缩放训练数据来执行标准化：

```
X_train_scalar=scaler.transform(X_train[top5_features])
```

7. 接下来，将**transform**函数应用于**X_test**数据并检查输出：

```
X_test_scalar=scaler.transform(X_test[top5_features])
X_train_scalar
```

检查缩放转换数据时，你将得到以下输出：

```
array([[-0.95557279,  1.67415272, -0.61105889,  0.34278858, -0.91104202],
       [ 0.00868971,  1.11123166, -0.37267123, -1.21964035,  0.81172932],
       [-1.14842529, -0.3411353 , -1.94810268,  1.61418462, -0.91104202],
       ...,
       [-0.56986779, -0.72635385,  0.36322108, -1.21964035, -0.91104202],
       [-0.37701529, -1.47154105,  0.91254915, -1.21964035, -0.91104202],
       [-0.08773654, -0.55862971, -1.11892823, -0.16336821, -0.91104202]])
```

**图 8.36：缩放转换后的数据**

正如你在前面的输出中注意到的，标准化后数值已经改变。同样重要的是要注意，仅通过查看数值，标准化后无法做出任何重要推断。在下一节中，你将了解另一种数据预处理方法——缩放，届时你将看到数值被缩放到特定范围。

## 缩放

**缩放**是预处理数据的另一种方法。缩放数据会使特征位于某个最小值和最大值之间，通常在零和一之间。因此，每个特征的最大绝对值被缩放。

这里需要指出的是，**StandardScaler** 专注于将数据集的标准差缩小到 1，这就是为什么它对均值的影响不显著。然而，缩放则专注于将数值直接降低到给定范围——通常是从 0 到 1。

缩放对于使用欧几里得距离的机器学习算法（如**K-近邻（KNN）**或k-means聚类）可能有效：

![](img/389bbabc92eedb1411d3fb01f85446d7_439_0.png)

**图 8.37：数据缩放公式**

这里，**x'** 是输入数据，**x<sub>min</sub>** 是特征的最小值，**x<sub>max</sub>** 是特征的最大值。在 scikit-learn 中，你使用 **MinMaxScaler** 或 **MaxAbsScaler** 来缩放数据。让我们快速看看如何使用 scikit-learn 实现这一点：

1. 从 scikit-learn 导入 **preprocessing** 库。它包含 **MinMaxScaler** 工具的实现：

```
from sklearn import preprocessing
```

2. 与 **StandardScaler** 的用法类似，你将在训练属性上拟合缩放器：

```
scaler = preprocessing.MinMaxScaler().fit(X_train)
```

3. 一旦准备好缩放器，你就可以用它来转换训练集和测试集的属性：

```
X_train_scalar=scaler.transform(X_train)
X_test_scalar=scaler.transform(X_test)
```

现在，你可以在接下来的练习中使用相同的步骤来缩放银行客户流失预测问题中的数据。

> **注意**
你可以在 [https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html) 和 [https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MaxAbsScaler.html](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MaxAbsScaler.html) 阅读更多关于 **MinMaxScaler** 和 **MaxAbsScaler** 的信息。

## 练习 8.05：特征选择后缩放数据

在本练习中，你的目标是在特征选择后缩放数据。你将使用相同的银行客户流失预测数据来执行缩放。确保你继续使用同一个 Jupyter 笔记本。你可以参考*图 8.35*来查看前五个特征：

1. 在训练数据上拟合 **min_max** 缩放器：

```
min_max = preprocessing.MinMaxScaler().fit(X_train[top5_features])
```

2. 检查最小值和缩放值：

```
min_max.min_
```

你将得到以下均值：

```
array([-2.43243243e-01, -5.79055300e-05, -7.00000000e-01,
       0.00000000e+00, -3.33333333e-01])
```

注意 **MinMaxScaler** 已强制数据集将最小值更改为 0。这是因为，默认情况下，**MinMaxScaler** 将值缩放到 0 到 1 的范围。如前所述，**StandardScaler** 改变标准差，而 **MinMaxScaler** 直接改变数值，旨在改变数据集的上下界。

3. 现在检查缩放值：

```
min_max.scale_
```

你将得到以下缩放值：

```
array([1.35135135e-02, 5.00047755e-06, 2.00000000e-03, 3.98568200e-06, 3.33333333e-01])
```

4. 使用 **min_max** 转换训练和测试数据：

```
X_train_min_max=min_max.transform(X_train[top5_features])
X_test_min_max=min_max.transform(X_test[top5_features])
```

在本练习中，你学习了如何使用 scikit-learn 模块的 **MinMaxScaler** 执行缩放。接下来，你将学习第三种数据预处理方法——归一化。

## 归一化

在归一化中，单个训练样本被缩放为具有单位范数。（向量的范数是向量的大小或长度。因此，每个训练样本的向量长度都将被缩放为1。）当你想使用二次形式（如点积或任何核函数）来量化样本相似性时，此方法最为常用。它在聚类和文本分类中最为有效。

你可以使用L1范数或L2范数进行归一化。L1范数用于查找向量“大小”的总和，这就是为什么方程中有“绝对值”部分。另一方面，L2范数查找值的平方和，然后取平方根来计算向量的范数。

通常，L2范数更受青睐，仅仅是因为由于实现方式，它比L1范数快得多：

**L1范数：**
$$\|x\|_1 = \sum_i |x_i|$$

**L2范数：**
$$\|x\|_2 = \sqrt{\sum_i |x_i|^2}$$

图8.38：归一化

**x**<sub>i</sub>是输入的训练样本。

> **注意**
在scikit-learn中，你可以使用**Normalize**和**Normalizer**工具类。这两种归一化之间的区别超出了本章的范围。

你可以按照以下方式在scikit-learn中使用**Normalizer**类：

1. 从scikit-learn导入**preprocessing**库。这包含了**Normalizer**工具的实现：

```
from sklearn import preprocessing
```

2. 与**StandardScaler**的用法类似，你将在训练属性上拟合**Normalizer**类：

```
normalize = preprocessing.Normalizer().fit(X_train)
```

3. 一旦你准备好了**Normalizer**，你可以用它来转换训练和测试数据集的属性：

```
X_train_normalize=normalize.transform(X_train)
X_test_normalize=normalize.transform(X_test)
```

既然你已经了解了归一化的理论，让我们在下一个练习中使用scikit-learn中可用的工具函数来执行归一化。

## 练习8.06：对数据执行归一化

在这个练习中，你需要在特征选择后对数据进行归一化。你将使用相同的银行客户流失预测数据进行归一化。继续使用与前面练习相同的Jupyter笔记本：

1. 在训练数据上拟合**Normalizer()**：

```
normalize = preprocessing.Normalizer().fit(X_train[top5_features])
```

2. 检查**normalize**函数：

```
normalize
```

这将给你以下输出：

```
Normalizer()
```

3. 使用**normalize**转换训练和测试数据：

```
X_train_normalize=normalize.transform(X_train[top5_features])
X_test_normalize=normalize.transform(X_test[top5_features])
```

你可以使用以下代码验证范数现在已更改为**1**：

```
np.sqrt(np.sum(X_train_normalize**2, axis=1))
```

这将给出以下输出：

```
array([1., 1., 1., ..., 1., 1., 1.])
```

4. 类似地，你也可以评估归一化后测试数据集的范数：

```
np.sqrt(np.sum(X_test_normalize**2, axis=1))
```

这将给出以下输出：

```
array([1., 1., 1., ..., 1., 1., 1.])
```

在前面的练习中，你使用了基于L2范数的**Normalizer**执行了数据归一化。这完成了三种数据预处理技术的实现。这里还需要注意的是，你不需要执行所有三种预处理技术；这三种方法中的任何一种就足够了。虽然这些方法是在将数据输入模型进行训练之前执行的，但接下来你将讨论模型训练完成后评估模型的方法。这将有助于从给定的模型集合中选择最佳模型。

## 模型评估

当你训练模型时，通常会将数据拆分为训练集和测试集。这是为了确保模型不会过拟合。**过拟合**是指模型在训练数据上表现非常好，但在测试数据上无法给出良好结果的现象，换句话说，模型无法泛化。

在scikit-learn中，有一个名为**train_test_split**的函数，它会随机将数据拆分为训练集和测试集。

在评估模型时，你首先会根据测试数据更改参数以提高准确性。如果你仅使用测试集数据来优化参数，很有可能会将一些信息从测试集泄露到训练集中。为了避免这种情况，你可以将数据拆分为三部分——训练集、测试集和验证集。然而，这种技术的缺点是你会进一步减少训练数据集。

解决方案是使用**交叉验证**。在这个过程中，你不需要单独的验证数据集；相反，你将数据集拆分为训练数据和测试数据。然而，训练数据使用一种称为*k*折交叉验证的技术拆分为*k*个更小的子集，这可以用下图来解释：

![](img/389bbabc92eedb1411d3fb01f85446d7_445_0.png)

算法如下。假设**k=10**；也就是说，你将有10折，如上图所示：

1. 整个训练数据被分成*k*折，在本例中是10折。在上图中，你可以看到所有10折，每一折都有10个数据集的分割。
2. 模型在*k*-1个部分上进行训练（上图中突出显示的白色块，黑色块表示未训练的部分）。在这种情况下，你将在每一折中训练9个不同的部分。你可以注意到黑色块在10折中的位置各不相同，这表明每一折中训练的是不同的部分。
3. 模型训练完成后，分类器在剩余的1个部分（上图中突出显示的黑色块）上进行评估。
   *步骤2和3重复**k**次。这就是为什么上图中有10折。*
4. 分类器完成评估后，会计算一个总体平均分数。

如果你存在**类别不平衡**，这种方法效果不佳，因此你会使用一种称为**分层K折**的方法。

> **注意**

在许多分类问题中，你会发现类别分布不均匀。一个类别可能占比很高，例如90%，而另一个类别可能只占样本的10%。例如，在处理包含电子商务网站上购买产品信息的数据集以预测购买是否会被退回时，退货订单的百分比将明显小于未退货订单。我们将在下一章介绍如何处理不平衡数据集。

你使用分层k折来处理存在类别不平衡的数据集。在存在类别不平衡的数据集中，拆分时必须注意保持类别比例。在分层k折的情况下，它在每个部分中保持类别的比例。

为了实现分层k折交叉验证，请使用以下步骤：

1. 从scikit-learn模块导入**StratifiedKFold**：

```python
from sklearn.model_selection import StratifiedKFold
```

2. 创建一个**StratifiedKFold**实例。你可以选择要进行的拆分数（*k*）的值，并设置随机状态以使结果可重现：

```python
skf = StratifiedKFold(n_splits=10, random_state=1)
```

3. 接下来，使用*步骤2*中创建的实例来拆分**X**和**y**值：

```python
skf.split(X, y)
```

既然我们已经讨论了交叉验证、分层k折交叉验证及其实施的细节，让我们在下一个练习中将其应用于银行客户流失预测数据集。

## 练习8.07：分层K折

在这个练习中，你将把scikit-learn的分层k折函数拟合到银行客户流失预测数据上，并使用上一个练习中的逻辑回归分类器来拟合我们的k折数据。此外，你还将实现scikit-learn的k折交叉验证评分函数：

> **注意**

请继续使用与前面练习相同的笔记本。

1. 从**sklearn**导入**StratifiedKFold**：

```
from sklearn.model_selection import StratifiedKFold
```

2. 使用**n_splits=10**在训练和测试数据上拟合分类器：

```
skf = StratifiedKFold(n_splits=10).split(X_train[top5_features].values, y_train.values)
```

3. 计算k折交叉验证分数：

```
results=[]
for i, (train,test) in enumerate(skf):
    clf.fit(X_train[top5_features].values[train],
            y_train.values[train])
    fit_result=clf.score(X_train[top5_features].values[test],
                         y_train.values[test])
    results.append(fit_result)
    print('k-fold: %2d, Class Ratio: %s, Accuracy: %.4f'
          % (i, np.bincount(y_train.values[train]), fit_result))
```

你将得到以下结果：

```
k-fold:  0, Class Ratio: [6092 1558], Accuracy: 0.7894
k-fold:  1, Class Ratio: [6092 1558], Accuracy: 0.7918
k-fold:  2, Class Ratio: [6092 1558], Accuracy: 0.7882
k-fold:  3, Class Ratio: [6092 1558], Accuracy: 0.7929
k-fold:  4, Class Ratio: [6092 1558], Accuracy: 0.7882
k-fold:  5, Class Ratio: [6092 1558], Accuracy: 0.7988
k-fold:  6, Class Ratio: [6092 1558], Accuracy: 0.7824
k-fold:  7, Class Ratio: [6092 1558], Accuracy: 0.7894
k-fold:  8, Class Ratio: [6092 1558], Accuracy: 0.7800
k-fold:  9, Class Ratio: [6093 1557], Accuracy: 0.7941
```

**图 8.40：** 计算 k 折交叉验证得分

你可以看到，在所有 k 折中，类别比例保持不变。

4.  计算准确率：

```
print('accuracy for CV is:%.3f' % np.mean(results))
```

你将得到一个输出，显示准确率接近 **0.790**。

5.  导入 scikit-learn 的 **cross_val_score** 函数：

```
from sklearn.model_selection import cross_val_score
```

6.  拟合分类器并打印准确率：

```
results_cross_val_score=cross_val_score
                    (estimator=clf,
                     X=X_train[top5_features].values,
                     y=y_train.values,cv=10,n_jobs=1)
print('accuracy for CV is:%.3f '
      % np.mean(results_cross_val_score))
```

你将得到一个输出，显示准确率为 **0.790**。尽管两个准确率相同，但当存在类别不平衡时，仍然建议使用分层 k 折验证。

在本练习中，你使用了两种方法实现了 k 折交叉验证：一种是使用 **for** 循环，另一种是使用 **sklearn** 的 **cross_val_score** 函数。你使用了逻辑回归作为基础分类器，该分类器存储在 *第 7 章 监督学习：预测客户流失* 的 *练习 7.08 构建逻辑回归模型* 中的 **clf** 变量中。通过交叉验证，你的逻辑回归模型整体准确率约为 79%。

在本节中，我们介绍了模型评估的一个重要方面。你可以使用相同的概念，通过调整定义模型的超参数来使你的模型变得更好。在下一节中，你将学习这个概念，它也被称为微调。

## 模型的微调

对于机器学习模型，可以执行两种类型的参数调优：

-   第一种包括模型用于自我学习的参数，例如线性回归中的 *系数* 或 SVM 中的 *间隔*。
-   第二种包括必须单独优化的参数。这些被称为 **超参数**，例如 lasso 线性回归中的 *alpha* 值或决策树中的 *叶节点数量*。对于一个机器学习模型，可能存在多个超参数，因此手动调整每个超参数来调优模型对某人来说变得很困难。考虑一个场景，你构建了一个决策树来预测给定产品是否会被客户退回。然而，在构建模型时，你使用了超参数的默认值。你注意到你获得了 75% 的中等准确率。虽然你可以继续使用下一个分类器，例如随机森林，但首先确保你使用相同类别的分类器（本例中为决策树）获得了最佳结果是很重要的。这是因为你可以构建的不同类别的分类器是有限的，如果你一直使用默认值，你并不总能得到最佳结果。通过改变超参数来优化模型性能有助于从你正在使用的分类器中获得最佳结果，从而为你提供一个更好的模型样本空间，以便从中选择最佳模型。

在 scikit-learn 中执行超参数搜索操作有两种方法，描述如下：

-   **网格搜索**：网格搜索使用暴力穷举搜索来排列所有超参数组合，这些组合以值列表的形式提供给它。
-   **随机化网格搜索**：随机化网格搜索是网格搜索的一种更快的替代方案，由于使用暴力方法，网格搜索可能非常慢。在这种方法中，参数是从用户提供的分布中随机选择的。此外，用户可以提供一个由 **n_iter** 指定的采样迭代次数，这被用作计算预算。

在网格搜索和随机化网格搜索的情况下，使用 scikit-learn 的实现大致相同：

1.  从 scikit-learn 模块导入 **GridSearchCV** 和 **RandomizedSearchCV**：

```
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV
```

2.  指定要搜索的超参数：

```
parameters = [ {'kernel': ['linear'], 'C':[0.1, 1, 10]},
              {'kernel': ['rbf'], 'gamma':[0.5, 1, 2],
              'C':[0.1, 1, 10]}]
```

3.  创建 **GridSearchCV** 和 **RandomizedSearchCV** 的实例，指定要使用的估计器（分类器）和超参数列表。你还可以选择指定要使用的交叉验证方法，例如，对于不平衡数据，你可以选择 **StratifiedKFold** 交叉验证：

```
clf = GridSearchCV(svm.SVC(), parameters)
clf_random = RandomizedSearchCV(svm.SVC(), parameters)
```

4.  接下来，在训练数据集上拟合前面的网格搜索和随机化网格搜索实例：

```
clf.fit(X_train, y_train)
clf_random.fit(X_train, y_train)
```

5.  然后你可以获得最佳得分和最佳超参数列表，如下所示：

```
print(clf.best_score_, clf_random.best_score_)
print(clf.best_params_, clf_random.best_params_)
```

在本节中，我们讨论了使用网格搜索和随机化网格搜索对模型进行微调的概念。你还看到了如何使用 scikit-learn 模块实现这两种方法。现在是时候运用这些技能，在你一直在处理的银行客户流失预测数据上对 SVM 模型进行微调了。

## 练习 8.08：微调模型

在本练习中，你将实现一个网格搜索，以找出银行客户流失预测数据上 SVM 的最佳参数。你将继续使用与前面练习相同的笔记本：

1.  导入 **SVM**、**GridSearchCV** 和 **StratifiedKFold**：

```
from sklearn import svm
from sklearn.model_selection import GridSearchCV
from sklearn.model_selection import StratifiedKFold
```

2.  如下指定网格搜索的参数：

```
parameters = [{'kernel': ['linear'], 'C':[0.1, 1]},
              {'kernel': ['rbf'], 'C':[0.1, 1]}]
```

3.  使用 **StratifiedKFold** 拟合网格搜索，将参数设置为 **n_splits = 3**。

> **注意**
> 由于上述参数组合数量众多，模型拟合可能需要长达 2 小时。

```
clf = GridSearchCV(svm.SVC(), parameters,
                   cv = StratifiedKFold(n_splits = 3),
                   verbose=4,n_jobs=-1)
clf.fit(X_train[top5_features], y_train)
```

前面的步骤产生以下输出：

```
GridSearchCV(cv=StratifiedKFold(n_splits=3, random_state=None, shuffle=False),
           error_score=nan,
           estimator=SVC(C=1.0, break_ties=False, cache_size=200,
                        class_weight=None, coef0=0.0,
                        decision_function_shape='ovr', degree=3,
                        gamma='scale', kernel='rbf', max_iter=-1,
                        probability=False, random_state=None, shrinking=True,
                        tol=0.001, verbose=False),
           iid='deprecated', n_jobs=-1,
           param_grid=[{'C': [0.1, 1], 'kernel': ['linear']},
                       {'C': [0.1, 1], 'kernel': ['rbf']}],
           pre_dispatch='2*n_jobs', refit=True, return_train_score=False,
           scoring=None, verbose=4)
```

**图 8.41：** 拟合模型

4.  打印最佳得分和最佳参数：

```
print('best score train:', clf.best_score_)
print('best parameters train: ', clf.best_params_)
```

你将得到以下输出：

```
best score train: 0.7963529355398448
best parameters train:  {'C': 0.1, 'kernel': 'rbf'}
```

**图 8.42：** 从网格搜索中获得的最佳得分和参数

> **注意**
> 网格搜索需要大量时间来找到最佳参数，因此，应明智地选择搜索参数。

从本练习中，你可以得出结论，网格搜索选择的最佳参数是 **C: 0.1**、**Gamma: 0.5** 和 **kernel: rbf**。

通过本练习，你看到了模型调优如何帮助实现更高的准确率。首先，你实现了数据预处理，这是提高模型准确率的第一步。后来，你学习了交叉验证和网格搜索如何使你能够进一步调整机器学习模型并提高准确率。现在是时候运用这些技能，对 *活动 8.01 实现不同的分类算法* 中训练的随机森林模型进行微调和优化了。

## 活动 8.02：调优与优化模型

你在上一个活动中构建的模型取得了良好结果，尤其是随机森林模型，其准确率得分超过了80%。现在你需要提高随机森林模型的准确率并使其泛化。通过使用不同的预处理步骤、交叉验证和网格搜索来调优模型，将提高模型的准确率。你将使用与上一个活动相同的 Jupyter notebook。请遵循以下步骤：

1.  将七个特征中的五个，即 **Avg_Calls_Weekdays**、**Current_Bill_Amt**、**Avg_Calls**、**Account_Age** 和 **Avg_Days_Delinquent**，存储在一个名为 **top5_features** 的变量中。将另外两个特征 **Percent_Increase_MOM** 和 **Complaint_Code** 存储在一个名为 **top2_features** 的变量中。这些特征的值范围在 -1 到 7 之间，而其他五个特征的值范围在 0 到 374457 之间。因此，你可以保留这些特征，并对剩余的五个特征进行标准化。
2.  使用 **StandardScaler** 对这五个特征进行标准化。
3.  创建一个名为 **X_train_scalar_combined** 的变量，并将标准化后的五个特征与未标准化的两个特征（**Percent_Increase_MOM** 和 **Complaint_Code**）组合起来。
4.  对测试数据（**X_test_scalar_combined**）应用相同的标准化。
5.  拟合随机森林模型。
6.  对随机森林模型进行评分。你应该得到一个接近 **0.81** 的值。
7.  导入网格搜索库并使用以下参数：
8.  使用分层 k 折交叉验证的网格搜索来找出最佳参数。使用 **StratifiedKFold(n_splits = 3)** 和 **RandomForestClassifier()**。

```python
parameters = [{'min_samples_split': [9, 10],
               'n_estimators': [100, 150, 160],
               'max_depth': [5, 7]}]
```

9.  打印最佳得分和最佳参数。你应该得到以下值：

```
best score train: 0.8033092269326684
best parameters train: {'max_depth': 7, 'min_samples_split': 10, 'n_estimators': 150}
```

**图 8.43：最佳得分和最佳参数**

10. 使用测试数据对模型进行评分。你应该得到一个接近 **0.824** 的分数。

结合在*活动 8.01：实现不同分类算法*和*活动 8.02：调优与优化模型*中获得的准确率得分结果，以下是随机森林实现的结果：

| 算法 | 准确率 |
| :--- | :--- |
| 随机森林（默认） | 0.810 |
| 随机森林（预处理） | 0.811 |
| 随机森林（网格搜索与交叉验证） | 0.824 |

**图 8.44：比较使用不同方法的随机森林准确率**

你可以得出结论，数据预处理和模型调优方法可以大大提高模型准确率。

> **注意**
> 本活动的解决方案可通过[此链接](this link)找到。

在前面的章节中，你一直使用准确率作为主要评估指标，然而，还有其他几种性能指标。选择正确的评估指标（性能指标）是一个非常重要的决定。让我们在下一节中回顾你可以使用的各种性能指标。

## 性能指标

在分类算法的情况下，我们使用混淆矩阵，它给出了学习算法的性能。它是一个方阵，统计了**真正例 (TP)**、**真负例 (TN)**、**假正例 (FP)** 和**假负例 (FN)** 的结果数量：

![](img/389bbabc92eedb1411d3fb01f85446d7_455_0.png)

为简单起见，让我们用 1 表示正类，0 表示负类，那么：

**TP**：被观察到且预测为 1 的案例数量。

**FN**：被观察到为 1 但预测为 0 的案例数量。

**FP**：被观察到为 0 但预测为 1 的案例数量。

**TN**：被观察到为 0 且预测为 0 的案例数量。

考虑预测产品是否会被退回的同一案例研究。在这种情况下，可以使用下表来理解上述指标：

| 问题陈述：给定客户购买的产品，预测其是否会被退回。 | 预测结果（商品是否退回） |
| :--- | :--- |
| | 商品退回 | 商品未退回 |
| **实际结果（商品是否退回）** | 商品退回 | TP | FN |
| | 商品未退回 | FP | TN |

图 8.46：理解指标

## 精确率

精确率是分类器不将负样本标记为正样本的能力。算法的精确率使用以下公式计算：

$$precision = \frac{t_p}{t_p + f_p}$$

图 8.47：精确率

这在电子邮件垃圾邮件检测的情况下很有用。在这种情况下，你不希望任何重要邮件被检测为垃圾邮件。换句话说，你希望将 FP 保持在尽可能低的水平，即使这意味着将一些垃圾邮件识别为非垃圾邮件。在类似的情况下，精确率是推荐使用的评估指标。

与精确率类似，当你希望尽可能减少 FN 时，还有另一个常用的评估指标。让我们在下一节中回顾这个评估指标。

## 召回率

召回率是指分类器正确识别所有正样本的能力，即在所有正例发现（$t_p + f_n$）中，有多少被正确识别。这也被称为**真正例率 (TPR)** 或**灵敏度**，由以下公式给出：

$$Recall = \frac{t_p}{t_p + f_n}$$

图 8.48：召回率

这在例如你想要检测客户是否会流失的情况下很有用。在这种情况下，你可以使用召回率分数，因为你的主要目标是检测所有将要流失的客户，以便你可以给他们一些诱人的优惠，以确保他们留在你的公司。即使分类器将一个不会离开公司的客户预测为“流失”，该客户也只是免费获得一个优惠，这并不是巨大的损失。

## F1 分数

这是精确率和召回率的调和平均值。它由以下公式给出：

![](img/389bbabc92eedb1411d3fb01f85446d7_457_0.png)

当你想要获得精确率和召回率的最佳平衡时，F1 分数会很有用。例如，参考预测商品是否会被退回的案例研究，假设公司决定提供一些折扣以确保商品不会被退回（这将意味着额外的物流费用）。如果你错误地预测一个商品容易被退回，那么即使不需要，公司也必须提供折扣，从而给公司造成损失。另一方面，如果你错误地预测一个商品*不会被退回*，公司将不得不承担物流费用，同样造成损失。在这种情况下，F1 分数可以派上用场，因为它同时考虑了精确率和召回率。

你还将使用 scikit-learn 库中存在的 **classification_report** 实用函数。该报告以表格形式显示了精确率、召回率、准确率和 F1 分数，有助于总结分类器的性能。要实现它，请遵循以下步骤：

1.  从 scikit-learn 的 **metrics** 模块导入 **classification_report**：

```python
from sklearn.metrics import classification_report
```

2.  接下来，你可以通过传递如下所示的参数来打印分类报告：

```python
print(classification_report(y_test, y_pred,
                            target_names=target_names))
```

这里，**y_test** 指的是实际目标值，**y_pred** 指的是预测值，**target_names** 指的是类别名称，例如 **Churn** 和 **No Churn**。

既然你已经了解了三种常用的评估指标，让我们在银行客户流失预测数据集上训练的随机森林模型上评估这些指标。

## 练习 8.09：评估模型的性能指标

在本练习中，你将计算银行客户流失预测数据集上随机森林模型的 F1 分数和准确率。请继续使用与前一个练习相同的笔记本：

1. 导入 **RandomForestClassifier、metrics、classification_report、confusion_matrix 和 accuracy_score**：

```
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report,confusion_matrix,accuracy_score
from sklearn import metrics
```

2. 使用以下代码在训练数据上拟合随机森林分类器：

```
clf_random = RandomForestClassifier(n_estimators=20,
                                    max_depth=None,
                                    min_samples_split=7,
                                    random_state=0)
clf_random.fit(X_train[top5_features],y_train)
```

执行此代码将产生以下输出：

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

> **注意**
输出在你的系统上可能会略有不同。

3. 在测试数据上进行预测：

```
y_pred=clf_random.predict(X_test[top5_features])
```

4. 打印分类报告：

```
target_names = ['No Churn', 'Churn']
print(classification_report(y_test, y_pred,
                           target_names=target_names))
```

你的输出将如下所示：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| No Churn | 0.86 | 0.94 | 0.90 | 1194 |
| Churn | 0.65 | 0.40 | 0.49 | 306 |
| accuracy | | | 0.83 | 1500 |
| macro avg | 0.75 | 0.67 | 0.70 | 1500 |
| weighted avg | 0.82 | 0.83 | 0.82 | 1500 |

图 8.50：分类报告

5. 拟合混淆矩阵并将其保存到名为 **cm_df** 的 pandas DataFrame 中：

```
cm = confusion_matrix(y_test, y_pred)
cm_df = pd.DataFrame(cm,
                     index = ['No Churn','Churn'],
                     columns = ['No Churn','Churn'])
```

6. 使用以下代码绘制混淆矩阵：

```
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True,fmt='g',cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}'
          .format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**
**Greys_r**（加粗）值用于生成灰度图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_460_0.png)

通过本练习，你可以得出结论：随机森林模型的整体 F1 分数为 **0.82**（参见分类报告）。然而，已流失客户的 F1 分数低于 50%。这是由于数据高度不平衡，导致模型无法很好地泛化。在下一章中，你将学习如何使模型更稳健，并提高不平衡数据的 F1 分数。

## ROC 曲线

**受试者工作特征（ROC）** 曲线是一种图形化方法，用于通过改变分类器的决策阈值来检查二元分类模型的性能。它基于 **TPR**（或召回率）和 **假阳性率（FPR）** 绘制。你在上一节中已经了解了 TPR。FPR 由以下公式给出：

$$FPR = \frac{f_p}{f_p + t_n}$$

图 8.52：FPR（1−特异性）

这等同于 *1−特异性*。

特异性定义为 **负类召回率**。

**负类召回率** 是分类器正确找出所有负类样本的能力，即在所有负类样本（$t_n + f_p$）中，有多少被正确识别为负类。它由以下公式表示：

$$-ve\ Recall = \frac{t_n}{t_n + f_p}$$

图 8.53：负类召回率

下图说明了如何绘制 ROC 曲线：

![](img/389bbabc92eedb1411d3fb01f85446d7_461_0.png)

图 8.54：ROC 曲线

ROC 曲线的对角线代表随机猜测。位于对角线下方的分类器被认为性能比随机猜测更差。一个完美的分类器的 ROC 曲线将位于左上角，其 TPR 为 1，FPR 为 0。

既然我们已经讨论了一些新的评估指标，让我们在下一个练习中将它们应用于银行客户流失预测数据集，以绘制 ROC 曲线并获取 ROC 曲线下面积。

## 练习 8.10：绘制 ROC 曲线

在本练习中，你将为上一个练习中的随机森林模型在银行客户流失数据上绘制 ROC 曲线。请继续使用与前一个练习相同的 Jupyter 笔记本：

1. 导入 **roc_curve**、**auc**：

```
from sklearn.metrics import roc_curve,auc
```

2. 使用以下代码计算 TPR、FPR 和阈值：

```
fpr, tpr, thresholds = roc_curve(y_test, y_pred, pos_label=1)
roc_auc = metrics.auc(fpr, tpr)
```

3. 使用以下代码绘制 ROC 曲线：

```
plt.figure()
plt.title('Receiver Operating Characteristic')
plt.plot(fpr, tpr, label='%s AUC = %0.2f' %
         ('Random Forest', roc_auc), color = 'gray')
plt.plot([0, 1], [0, 1],'k--')
plt.xlim([0.0, 1.0])
plt.ylim([0.0, 1.05])
plt.ylabel('Sensitivity(True Positive Rate)')
plt.xlabel('1-Specificity(False Positive Rate)')
plt.title('Receiver Operating Characteristic')
plt.legend(loc="lower right")
plt.show()
```

> **注意**
**color** 属性的 **gray** 值用于生成灰度图。你可以使用 **red**、**r** 等值作为 **color** 参数的值来获取彩色图形。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你的绘图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_463_0.png)

图 8.55：ROC 曲线

通过我们的练习，可以得出结论：该模型的曲线下面积为 **0.67**。尽管模型的 F1 分数计算为 0.82，但从我们的分类报告来看，AUC（曲线下面积）分数要低得多。FPR 接近 0，然而，TPR 接近 0.4。通过预处理数据并使用你在前一个练习中实现的技术对模型进行微调，可以大大提高 AUC 曲线和整体 F1 分数。

在 *活动 8.02，调整和优化模型* 中，你看到了使用微调技术如何大大提高模型准确率。在本章的最后一个活动中，你将需要找出随机森林模型的性能，并比较所有模型的 ROC 曲线。

#### 活动 8.03：模型比较

在上一个活动中，你将随机森林模型的准确率分数提高到了 0.82。然而，你没有使用正确的性能指标。在本活动中，你将需要找出在前几个活动中训练的随机森林模型的 F1 分数，并比较在 *活动 8.01，实现不同的分类算法* 中创建的不同机器学习模型的 ROC 曲线。

确保你使用与前一个活动相同的 Jupyter 笔记本。请按照以下步骤操作：

1. 导入所需的库。
2. 使用前一个活动中通过网格搜索获得的参数拟合随机森林分类器。使用 `clf_random_grid` 变量。
3. 在标准化的标量测试数据 `X_test_scalar_combined` 上进行预测。
4. 拟合分类报告。你应该得到以下输出：

```
              precision    recall  f1-score   support

    No Churn       0.85      0.80      0.82       364
       Churn       0.80      0.85      0.82       343

    accuracy                           0.82       707
   macro avg       0.82      0.82      0.82       707
weighted avg       0.82      0.82      0.82       707
```

图 8.56：分类报告

5. 绘制混淆矩阵。你的输出应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_464_0.png)

## 6. 导入用于AUC和ROC曲线的库。

## 7. 使用在*活动8.01，实现不同分类算法*中创建的分类器，即`clf_logistic`、`clf_svm`、`clf_decision`和`clf_random_grid`。创建一个包含所有这些模型的字典。

## 8. 绘制ROC曲线。以下**for**循环可作为提示：

```
for m in models:
    model = m['model']
    ------ FIT THE MODEL
    ------ PREDICT
    ------ FIND THE FPR, TPR AND THRESHOLD
    roc_auc =FIND THE AUC
    plt.plot(fpr, tpr, label='%s AUC = %0.2f' \n             % (m['label'], roc_auc))
plt.plot([0, 1], [0, 1],'r--')
plt.xlim([0.0, 1.0])
plt.ylim([0.0, 1.05])
plt.ylabel('Sensitivity(True Positive Rate)')
plt.xlabel('1-Specificity(False Positive Rate)')
plt.title('Receiver Operating Characteristic')
plt.legend(loc="lower right")
plt.show()
```

你的绘图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_465_0.png)

图8.58：ROC曲线

> **注意**
> 本活动的解答可通过[此链接](this link)找到。

## 总结

在本章中，你学习了如何使用一些最常用的算法进行分类。在了解了基于树的模型如何工作之后，你能够计算信息增益、基尼值和熵。你将这些概念应用于在两个数据集上训练决策树和随机森林模型。

在本章的后续部分，你探讨了为什么需要使用标准化等技术对数据进行预处理。你实现了各种用于优化机器学习模型的微调技术。接下来，你为分类问题确定了合适的性能指标，并使用混淆矩阵可视化了性能摘要。你还探讨了其他评估指标，包括精确率、召回率、F1分数、ROC曲线和曲线下面积。

你在电信数据集和客户流失预测等案例研究中实现了这些技术，并发现在预测客户在销售季节是否会购买产品时，可以遵循类似的方法。

在下一章中，你将学习多分类问题以及如何处理不平衡数据。

# 9 多分类算法

**概述**

在本章中，你将学习如何识别和实现能够帮助你解决营销分析中多分类问题的算法。你将了解不同类型的分类器，并使用Python中的scikit-learn库来实现它们。接下来，你将学习如何解释用于评估多分类问题中分类器性能的微观和宏观性能指标。此外，你还将学习不同的采样技术来解决数据不平衡问题。在本章结束时，你将能够应用不同的算法和评估指标来解决多分类问题。

## 引言

你在上一章合作的在线购物公司正在忙于规划一项新功能。目前，每当客户在其网站或应用程序上搜索产品时，他们会看到所需产品以及从不同卖家购买同一产品的选项。例如，如果客户正在寻找洗衣机，他们会看到从卖家A、卖家B、卖家C等购买产品的选项。现在，公司希望预测特定用户更倾向于从哪个卖家那里购买产品。然后，他们将最受欢迎的卖家纳入其“认证卖家”计划，从而将该卖家作为第一个选项展示给用户。这反过来将有助于公司增加用户购买产品的可能性，从而提高公司的利润。公司首先针对洗衣机执行此任务，并已筛选出四个供应商来解决此问题。

凭直觉，你可能倾向于使用你在前几章中学到的内容。毕竟，到现在为止，你的营销分析师工具箱中应该已经掌握了不少技术。回想一下，在学习本书的过程中，你已经了解了常见的分类算法，如逻辑回归、**支持向量机（SVM）**、决策树和随机森林。你还了解了每种算法的优缺点。你使用最流行的机器学习API **scikit-learn** 实现了这些算法。之后，你对不同的机器学习模型进行了微调、优化和评估。然而，令你沮丧的是，这些技术都无法帮助你解决这个问题。

请记住，在讨论二分类算法时，我们讨论过一个问题，即预测在销售季节购买的产品是否会被退回。对于此类问题，二分类效果很好，因为有两个类别（*产品已退回*和*产品未退回*）。但是，对于有超过两个类别的案例呢？

在你刚刚看到的场景中，对于每个输入数据，你有四个可能的正确答案（四个卖家）。正是在这样的情况下，二分类算法显得力不从心。对于这类问题，你不能使用逻辑回归等技术。此类问题被称为**多分类问题**。

在本章中，你将首先探索多分类。然后，你将深入了解多分类问题背后的原理，并了解如何处理类别不平衡数据。最后，你将创建一个多分类分类器。如果一个特定类别的样本比其他类别多，则该数据集被认为是**类别不平衡**的。

你将主要使用从一家英国在线商店获得的数据集来训练模型，以提供针对客户细分的折扣，而不是通用折扣。

让我们首先更深入地了解多分类及其类别。

## 理解多分类

到目前为止，你看到的分类算法大多是二分类器，其中目标变量只能有两个分类值或类别。然而，可能存在需要将样本分类到超过两个类别的情况。例如，给定客户交易数据，营销团队可能需要确定最适合客户的信用卡，例如返现、航空里程、加油站或购物。在类似这样的场景中，当有超过两个类别时，需要与二分类略有不同的方法。

多分类问题大致可分为以下三类：

- **多分类：** 多分类问题涉及将实例或样本分类到多个类别（超过两个）中的一个类别。每个样本只分配一个标签，一次不能分配多个标签。例如，一个产品只能从一个卖家那里购买。
- **多标签分类：** 在多标签分类的情况下，每个样本被分配一组目标标签。例如，给定一部你想宣传的电影，它可以被归类到多个类型中——恐怖、喜剧、惊悚等。
- **多输出回归：** 在多输出回归的情况下，每个样本被分配具有不同属性的多个目标变量。例如，给定一个特定产品，你可能需要预测购买数量、退货数量、每次购买的折扣百分比等。

在本章中，你将只关注第一类——多分类——因为这是作为营销分析师最常遇到的问题陈述。其他两类超出了本书的范围。让我们首先了解可用于多分类的分类器是什么，以及如何使用Python中的scikit-learn库来实现它们。

## 多分类中的分类器

让我们考虑两个问题陈述：

- 一家在线交易公司希望为其客户提供额外福利。营销分析团队根据客户上次登录平台的时间将其分为五类。
- 同一家交易公司希望为共同基金构建一个推荐系统。这将根据用户愿意承担的风险、计划投资的金额以及其他一些特征向其用户推荐共同基金。共同基金的数量远超过100只。

在你深入了解这两个问题陈述之间的差异之前，让我们首先了解处理多分类的两种常见方法。

scikit-learn可以通过以下两种方式实现多分类：

**一对多（一对剩余）分类器：** 这里，一个分类器针对一个类别进行拟合。对于每个分类器，该类别然后与所有其他类别进行拟合，产生一个实数值决策置信度分数，而不是类别标签。从决策置信度分数中，选取最大值以获得最终的类别标签。一对多的优点是其可解释性和效率。下图说明了该分类器的工作原理，其中每个类别都有一个分类器来预测数据点是否属于该特定类别或任何其他类别。因此，你拥有三个分类器（针对三个类别），而不是只有一个分类器：

### 9.1 一对多分类器的工作原理图

一对多分类器可以通过执行以下步骤，使用scikit-learn模块实现：

1.  首先，定义分类器类型。为一对多分类器方法创建的所有分类器都将仅属于此类型。例如，如果要使用SVM解决多分类问题，所有分类器都将是SVM分类器。要创建逻辑回归模型，可以按如下方式从scikit-learn导入**LogisticRegression**模型：

```python
from sklearn.linear_model import LogisticRegression
```

2.  然后，可以通过从scikit-learn导入**OneVsRestClassifier**并将其应用于基础模型来创建一对多分类器。这里，基础模型是**LogisticRegression**：

```python
from sklearn.multiclass import OneVsRestClassifier
ovr = OneVsRestClassifier(LogisticRegression())
```

3.  与前面章节讨论的其他模型一样，现在可以使用以下代码将上一步创建的模型拟合到训练数据上：

```python
ovr.fit(X_train, y_train)
```

4.  也可以使用一对多分类器进行预测，如以下代码所示，使用**predict**函数，就像之前在二元分类问题中看到的那样：

```python
ovr.predict(X)
```

**一对一分类器：** 这为每一对类别构建一个分类器。直观的想法是为每一对可能的类别开发一个二元分类器，推导出这两个类别之间的决策边界，并构建一个集成。在预测期间，标签通过多数投票分配，如果出现平局，则选择具有最高聚合分类置信度的类别。快速提醒一下，多数投票的概念是取每个决策树或每个分类器输出的最频繁类别。

使用一对多技术生成的分类器总数为 **N * (N-1) / 2**，其中 **N** 是类别数。

使用scikit-learn模块实现一对一分类器遵循与一对多分类器相同的步骤。唯一的区别是，这次你需要从scikit-learn导入**OneVsOneClassifier**并将其应用于基础模型：

```python
from sklearn.linear_model import LogisticRegression
from sklearn.multiclass import OneVsOneClassifier
ovo = OneVsOneClassifier(LogisticRegression())
ovo.fit(X_train, y_train)
ovo.predict(X)
```

现在你已经很好地理解了一对一和一对多分类器，让我们回到关于在线交易公司的两个案例。前面讨论的两个案例都属于多分类问题的范畴；然而，类别数量存在巨大差异（在第一种情况下，你将有5个类别，而在第二种情况下，你将有100个类别）。这种差异非常重要，因为如果你为每个类别训练一个单独的分类器（一对一），在第二种情况下你最终会得到大约5,000个分类器（**100 * 99 / 2 = 4,950** 个类别），这将使其计算成本非常高。

然而，如果你采用一对多方法，你最终会为每个分类器获得高度类别不平衡的数据（每个分类器的数据相当于一个类别在一边，99个类别在另一边），这最终会降低分类器的性能。结论是，讨论的两种方法各有优缺点，你需要非常清楚何时使用特定技术。

现在你已经对多分类中使用的两种分类器以及如何在Python中使用scikit-learn模块有了很好的了解，是时候在一个来自英国在线商店的数据集上测试这些技能，并比较一对一和一对多技术了。

## 练习9.01：在数据集上实现多分类算法

考虑**Segmentation.csv**数据集。该数据集包含一家英国在线商店从2010年到2011年的客户交易。**Segmentation.csv**包含描述客户交易以及客户与商店关系的多个特征。你很快将详细阅读这些特征。

> **注意**

你可以在以下链接找到**Segmentation.csv**：
https://packt.link/U9jht。

该商店的经理已联系你，希望通过将客户正确细分到不同类别（例如，忠诚客户、潜在客户、观望者等）来帮助增加销售额。商店将利用这些知识为客户提供特定细分的折扣，这将有助于增加销售额并将更多客户转移到忠诚客户类别。

由于类别超过两个，给定问题属于多分类问题的范畴。你将可以访问数据集的以下特征：

- **Frequency**：客户进行的购买次数。
- **Recency**：客户最近一次从在线零售商购买的时间（以天为单位）。
- **MonetaryValue**：客户在2010年至2011年之间的总消费金额。
- **Tenure**：客户与零售商关联的时间长度（以天为单位）。
- **Segment**：客户所属的细分；即他们是忠诚客户还是潜在客户？借助细分详情，可以有效地针对营销活动。

给定客户的细分详情，你需要对样本客户属于哪个细分进行分类。你需要实现一个多分类算法，使用**OneVsRestClassifier**和**OneVsOneClassifier**将客户分类到三个不同的类别中。对于这两种分类器，你都将使用**LinearSVC**作为基础分类器。

执行以下步骤以实现本练习的目标：

1.  导入**OneVsRestClassifier**、**OneVsOneClassifier**和**LinearSVC**，并创建一个新的pandas DataFrame，命名为**segmentation**。同时，导入**numpy**模块，用于在DataFrame上进行任何计算。将**Segmentation.csv**文件读入其中：

```python
import pandas as pd
import numpy as np
from sklearn.multiclass import OneVsRestClassifier, OneVsOneClassifier
from sklearn.svm import LinearSVC
segmentation = pd.read_csv('Segmentation.csv')
```

> **注意**
确保根据CSV文件在你系统上的位置更改路径（高亮显示）。如果你从存储CSV文件的同一目录运行Jupyter notebook，你可以无需任何修改即可运行前面的代码。

2.  将所有特征和目标分别加载到变量**X**和**y**中。你还需要删除**CustomerID**，因为它对每个客户都不同，不会为模型增加任何价值。同时，你需要从特征变量（**X**）中移除目标变量**Segment**列：

```python
# 将特征变量放入X
X = segmentation.drop(['CustomerID', 'Segment'], axis=1)
# 将响应变量放入y
y = segmentation['Segment']
```

3.  使用一对多分类器进行拟合和预测。使用以下代码：

```python
OneVsRestClassifier(LinearSVC(random_state=0)).fit(X, y).predict(X)
```

你将收到以下数组作为输出：

```
array(['Fence Sitter', 'Potential', 'Fence Sitter', ..., 'Potential',
       'Potential', 'Potential'], dtype='<U12')
```

**图9.2：一对多分类器的输出**

从前面的输出中，你可以看到我们的一对多分类器已将所有样本分类到不同的类别中，这也是预期的行为。

4.  使用一对一分类器进行拟合和预测。使用以下代码：

```python
OneVsOneClassifier(LinearSVC(random_state=0)).fit(X, y).predict(X)
```

你将收到以下数组作为输出：

```
array(['Fence Sitter', 'Potential', 'Fence Sitter', ..., 'Potential',
       'Potential', 'Potential'], dtype=object)
```

**图9.3：一对一分类器的输出**

从前面的输出中，你将观察到两种分类器给出相同的结果。然而，两者之间的区别在于计算时间，如前所述。

在这个练习中，你看到了如何轻松地使用基础分类器（如**LinearSVC**）创建一对一或一对多分类器，将其拟合到训练数据集上（在这种情况下，训练和测试数据集是相同的），并在训练数据集上进行预测。

到目前为止，我们只讨论了如何训练这两种分类器，你看到一对一和一对多分类器主要区别在于它们用于训练和预测步骤的计算时间；然而，计算时间因系统配置和正在进行的进程数量而异。这使得它成为一个不可靠的性能指标。

在下一节中，你将看到如何将用于二元分类的相同指标（F1分数、召回率、精确度等）用于多分类问题。

## 性能指标

在多分类问题中，性能指标与上一章二分类问题中使用的指标相同，即**精确率**、**召回率**和**F1分数**，这些指标通过混淆矩阵计算得出。

在多分类问题中，你需要对指标进行平均，以找到k类系统中精确率、召回率和F1分数的微平均或宏平均，其中**k**是类别数量。在多分类情况下，平均化非常有用，因为你有多个类别标签。这是因为每个分类器都会给出一个预测类别；但最终，你只关注一个类别。在这种情况下，像平均化这样的聚合方法有助于获得最终输出。

宏平均独立计算每个类别的指标，如精确率（**PRE**）、召回率（**Recall**）或F1分数（**F1**），然后取平均值（所有类别被平等对待）：

![](img/389bbabc92eedb1411d3fb01f85446d7_477_0.png)

微平均则汇总所有类别的贡献来计算平均值。如果你怀疑你的数据集不平衡（某个类别的出现频率高于其他类别），那么请使用微平均。精确率、召回率和F1指标的微平均通过汇总各个**真正例（TPs）**、**假正例（FPs）**和**假反例（FNs）**来计算，如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_478_0.png)

图9.5：性能指标的微平均

Scikit-learn提供了两个非常有用的函数来评估性能指标的微平均和宏平均。第一个是**classification_report**，你在上一章已经见过。另一个是**precision_recall_fscore_support**函数，它允许用户一次性找出精确率、召回率、F1分数等。让我们看看如何使用这第二个函数：

1. 从**sklearn**导入**precision_recall_fscore_support**函数：

```python
from sklearn.metrics import precision_recall_fscore_support
```

2. 你可以使用以下代码找到微平均性能指标：

```python
precision_recall_fscore_support(y, y_pred, average='micro')
```

这里，**y**是真实类别，**y_pred**是预测类别。

3. 类似地，要找到宏平均性能指标，你可以使用以下代码调用该函数：

```python
precision_recall_fscore_support(y, y_pred, average='macro')
```

现在你已经理解了目标且可靠的性能指标，是时候在下一个练习中运用它们了。

## 练习9.02：使用多分类性能指标评估性能

在本练习中，你将继续使用与*练习9.01，在数据集上实现多分类算法*相同的案例研究。这次，你将训练一个决策树分类器，并使用上一节讨论的性能指标的微平均和宏平均来评估模型。为了评估模型性能，请使用**80:20**的比例（**训练集:测试集**）对数据集进行分层划分，并将**random_state**设置为**123**。你应该能够获得如下所示的分类报告（与我们得到的值有5%以内的偏差是可以接受的）：

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| Fence Sitter | 1.00 | 1.00 | 1.00 | 206 |
| Loyal | 0.99 | 1.00 | 0.99 | 86 |
| Potential | 1.00 | 0.99 | 1.00 | 318 |
| 准确率 | | | 1.00 | 610 |
| 宏平均 | 0.99 | 1.00 | 0.99 | 610 |
| 加权平均 | 1.00 | 1.00 | 1.00 | 610 |

图9.6：预期的分类报告

执行以下步骤以实现本练习的目标：

1. 导入**numpy**、**DecisionTreeClassifier**、**train_test_split**、**precision_recall_fscore_support**、**classification_report**、**confusion_matrix**和**accuracy_score**：

```python
import numpy as np
import pandas as pd
# Importing decision tree classifier from sklearn library
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
"""
Importing classification report and confusion matrix from sklearn metrics
"""
from sklearn.metrics import classification_report, \
                            confusion_matrix, \
                            accuracy_score
from sklearn.metrics import precision_recall_fscore_support
```

2. 将**Segmentation.csv**数据集加载到名为**segmentation**的变量中：

```python
segmentation = pd.read_csv('Segmentation.csv')
```

> **注意**
> 请确保根据CSV文件在你系统上的位置更改路径（高亮部分）。如果你从CSV文件所在的同一目录运行Jupyter notebook，你可以直接运行前面的代码而无需任何修改。

3. 使用**head()**函数检查DataFrame的前五行：

```python
segmentation.head()
```

你应该得到以下输出：

| | CustomerID | Recency | Tenure | Frequency | MonetaryValue | Segment |
|---|---|---|---|---|---|---|
| 0 | 12346 | 326 | 326 | 2 | 0.00 | Fence Sitter |
| 1 | 12349 | 19 | 19 | 73 | 1757.55 | Potential |
| 2 | 12350 | 310 | 310 | 17 | 334.40 | Fence Sitter |
| 3 | 12353 | 204 | 204 | 4 | 89.00 | Fence Sitter |
| 4 | 12354 | 232 | 232 | 58 | 1079.40 | Fence Sitter |

图9.7：DataFrame的前五行

如前一个练习所述，前面的列具有以下含义：

**Recency**表示客户最近一次从在线零售商购买的时间（以天为单位）。

**Tenure**表示客户与零售商关联的时长（以天为单位）。

**Frequency**表示客户的购买次数。

**MonetaryValue**表示客户在2010年至2011年间的总消费金额。

**Segment**表示客户所属的细分市场；即他们是忠诚客户还是潜在客户？

4. 使用**info()**命令打印DataFrame的摘要，并检查是否存在任何缺失值：

```python
segmentation.info()
```

你应该得到以下输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3046 entries, 0 to 3045
Data columns (total 6 columns):
 #   Column          Non-Null Count  Dtype  
---  ------          --------------  -----  
 0   CustomerID      3046 non-null   int64  
 1   Recency         3046 non-null   int64  
 2   Tenure          3046 non-null   int64  
 3   Frequency       3046 non-null   int64  
 4   MonetaryValue   3046 non-null   float64
 5   Segment         3046 non-null   object 
dtypes: float64(1), int64(4), object(1)
memory usage: 142.9+ KB
```

**图9.8：segmentation DataFrame的摘要**

从上图可以看出，有**3046**行数据，没有空值。

5. 使用**value_counts()**函数找出每个细分市场的客户数量：

```python
segmentation['Segment'].value_counts()
```

你应该得到以下输出：

```
Potential        1587
Fence Sitter     1030
Loyal             429
Name: Segment, dtype: int64
```

**图9.9：每个细分市场的客户数量**

从上图可以推断出，潜在客户的数量多于忠诚客户的数量。

6. 将数据拆分为训练集和测试集，并将其存储在**X_train**、**X_test**、**y_train**和**y_test**变量中，如下所示：

```python
# Putting feature variable to X
X = segmentation.drop(['CustomerID','Segment'],axis=1)
# Putting response variable to y
y = segmentation['Segment']
X_train, X_test, y_train, y_test = train_test_split\
    (X,y,test_size=0.20, \
     random_state=123, \
     stratify=y)
```

7. 将**DecisionTreeClassifier**模型存储在**model**变量中，并将分类器拟合到训练集。将拟合后的模型存储在**clf**变量中：

```python
model = DecisionTreeClassifier()
clf = model.fit(X_train,y_train)
```

8. 使用分类器的**predict**函数对测试数据进行预测，并将结果存储在**y_pred**中：

```python
y_pred=clf.predict(X_test)
```

9. 使用**precision_recall_fscore_support**函数拟合宏平均和微平均。**precision_recall_fscore_support**函数可以直接计算微平均和宏平均的指标，如下所示：

```python
precision_recall_fscore_support(y_test, y_pred, average='macro')
precision_recall_fscore_support(y_test, y_pred, average='micro')
```

你将分别获得与以下值大致相似的宏平均和微平均输出：**0.993, 0.996, 0.994, None** 和 **0.995, 0.995, 0.995, None**。这些值分别代表精确率、召回率、F1分数和支持度指标（5%以内的偏差是可以接受的）。

10. 你也可以使用**classification_report**函数计算更详细的指标统计信息。使用**y_test**和**y_pred**变量生成分类报告：

```python
print(classification_report(y_test, y_pred))
```

精确率    召回率  F1分数   支持度

  犹豫不决者      1.00      1.00      1.00       206
        忠诚者      0.99      1.00      0.99        86
    潜在客户      1.00      0.99      1.00       318

    准确率                           1.00       610
   宏平均      0.99      1.00      0.99       610
加权平均      1.00      1.00      1.00       610

图 9.10：classification_report 函数的输出

从前面的分类报告中，你可以看到，当使用微平均时，由于每个类别被赋予相同的权重，你会得到相似的精确率、召回率和F1分数，而宏平均则赋予最频繁的类别标签更高的权重，从而导致不同的分数。

既然我们已经讨论了一些关于如何训练一对一和一对多分类器，并使用性能指标的微平均和宏平均来评估其性能的例子，现在是时候在下一个活动中运用这些概念了，在这个活动中，你将帮助一家大型零售公司的营销团队预测针对不同产品的最有效沟通渠道。

## 活动 9.01：执行多类别分类并评估性能

你已获得一家大型零售公司20,000名客户的年度消费金额数据。该公司的营销团队使用不同的渠道销售商品，并根据使用不同渠道进行的购买情况对客户进行了细分，具体如下：

- 0：零售店
- 1：路演
- 2：社交媒体
- 3：电视

作为一名营销分析师，你的任务是构建一个机器学习模型，该模型能够根据客户在公司销售的以下七种产品（特征）上的年度消费，预测可用于定位该客户的最有效渠道：新鲜农产品、牛奶、杂货、冷冻产品、洗涤剂、纸制品和熟食。

要完成此任务，你将需要训练一个随机森林分类器，并使用混淆矩阵和分类报告对其进行评估。请执行以下步骤来完成此活动：

1.  导入所需的库。在此活动中，你需要 **pandas**、**numpy**、**sklearn**、**matplotlib** 和 **seaborn** 库。
2.  将营销数据加载到名为 **data** 的 DataFrame 中，并查看该 DataFrame 的前五行。它应如下所示：

| | Fresh | Milk | Grocery | Frozen | Detergents_Paper | Delicassen | Channel |
|---|---|---|---|---|---|---|---|
| 0 | 6623.613537 | 5513.093240 | 6019.057354 | 5669.568008 | 5898.660607 | 5179.234947 | 2 |
| 1 | 5642.542497 | 5829.866565 | 3960.339943 | 4270.020548 | 3498.818262 | 4327.423268 | 2 |
| 2 | 5292.078175 | 6634.370556 | 4444.335138 | 4888.286021 | 3265.391352 | 4887.560190 | 2 |
| 3 | 5595.227928 | 4754.860698 | 2977.856511 | 3462.490957 | 3609.264559 | 4268.641413 | 0 |
| 4 | 5126.693267 | 6009.649079 | 3811.569943 | 4744.115976 | 3829.516831 | 5097.491872 | 2 |

图 9.11：data DataFrame 的前五行

> **注意**
你可以在以下链接找到 **MarketingData.csv**：
https://packt.link/ou76r。

3.  检查数据的形状和缺失值，并显示数据的摘要报告。
形状应为 **(20000, 7)**，且数据中不应有空值。数据摘要应如下所示：

| | Fresh | Milk | Grocery | Frozen | Detergents_Paper | Delicassen | Channel |
|---|---|---|---|---|---|---|---|
| count | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 |
| mean | 5853.350191 | 5267.873868 | 4873.362341 | 4899.477763 | 4786.331781 | 5613.672184 | 1.499350 |
| std | 1128.370297 | 1177.563192 | 1265.579790 | 1220.923393 | 1154.682284 | 1343.743103 | 1.118464 |
| min | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 0.000000 |
| 25% | 5155.249455 | 4438.167387 | 3983.317183 | 4071.997222 | 3877.943500 | 4705.582182 | 0.000000 |
| 50% | 5988.720207 | 5337.741327 | 4828.100401 | 5048.099489 | 4857.070488 | 5425.888761 | 1.000000 |
| 75% | 6573.895741 | 6081.755179 | 5784.992859 | 5684.876863 | 5602.146034 | 6574.281056 | 3.000000 |
| max | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 3.000000 |

图 9.12：数据摘要

4.  检查目标变量 **Channel**，查看每个渠道的交易数量。你应该得到以下输出：

```
0    5007
3    5002
1    5001
2    4990
Name: Channel, dtype: int64
```

图 9.13：每个渠道的交易数量

5.  使用 **80:20** 的比例（`训练集:测试集`）将数据分割为训练集和测试集。
6.  拟合一个随机森林分类器，并将模型存储在 `clf_random` 变量中。将估计器数量设置为 **20**，最大深度设置为 **None**，样本数量设置为 **7**，并使用 `random_state=0`。
7.  在测试数据上进行预测，并将预测结果存储在 `y_pred` 中。
8.  使用 `precision_recall_fscore_support` 函数查找微平均和宏平均报告。
9.  打印分类报告。它应如下所示：

```
            precision    recall  f1-score   support

     Retail       0.90      0.90      0.90      1002
  RoadShow       0.87      0.85      0.86      1000
SocialMedia       0.93      0.92      0.92       998
 Television       0.87      0.89      0.88      1000

    accuracy                           0.89      4000
   macro avg       0.89      0.89      0.89      4000
weighted avg       0.89      0.89      0.89      4000
```

图 9.14：随机森林分类器的分类报告

10. 绘制混淆矩阵。它应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_486_0.png)

图 9.15：随机森林分类器的混淆矩阵

450 | 多类别分类算法

> **注意**
此活动的解决方案可通过[此链接](#)找到。

考虑这样一种情况：公司为每种产品使用最常用的沟通渠道作为首选。在这种情况下，公司不仅会错过特定产品的正确受众，而且在某些情况下，还可能增加宣传成本。通过提出一个机器学习模型，你现在可以提出针对特定产品的选择，而不是一个全局选择。这是机器学习如何在营销案例研究中有用的一个绝佳例子。

到目前为止，你主要关注的是所有类别具有相似数量数据点的数据集。例如，在此活动中，每个类别大约有5,000个数据点。

在下一节中，你将看到如何处理其中一个或多个类别相对于其他类别具有非常低或非常高数量数据点的数据集。

## 类别不平衡数据

考虑我们在本章开头讨论的关于在线购物公司的场景。想象一下，在四家入围的卖家中，有一家是非常知名的公司。在这种情况下，这家公司获得大部分订单的可能性远高于其他三家卖家。如果在线购物公司决定将所有客户都导向这个卖家，对于大量客户来说，这实际上最终会匹配他们的偏好。这是一个典型的类别不平衡场景，因为一个类别在数据点数量上主导了其他类别。类别不平衡也出现在欺诈检测、反洗钱、垃圾邮件检测、癌症检测以及许多其他情况中。

在深入了解如何处理类别不平衡之前，让我们先通过以下练习看看它如何在营销分析师的工作中构成一个大问题。

## 练习 9.03：在不平衡数据上执行分类

在本练习中，你将与一家在线商店公司合作，帮助根据客户的年收入对其进行分类，具体来说，是判断其是否超过50,000美元。为此目的使用的数据集是来自UCI的成人人口普查数据集。

> **注意**
数据集来源：Ronny Kohavi 和 Barry Becker (1996)。UCI 机器学习库 [https://archive.ics.uci.edu/ml/datasets/adult]。数据挖掘与可视化。Silicon Graphics。

> **注意**
你可以在以下链接找到 **adult.csv**：[https://packt.link/paedp](https://packt.link/paedp)。

然而，该数据集存在一个大问题。大约74%的数据集是收入低于50,000美元的人；因此，这是一个高度不平衡的数据集。在本练习中，你将观察不平衡数据如何影响模型的性能，以及为什么在处理不平衡数据集时修改你的流程如此重要。在开始使用数据集进行模型训练步骤之前，你还必须删除存储在数据集中作为 `?` 的缺失值：

1.  使用以下代码导入 **pandas**、**RandomForestClassifier**、**train_test_split**、**classification_report**、**confusion_matrix**、**accuracy_score**、**metrics**、**seaborn** 和 **svm**：

```
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
from sklearn import metrics
import matplotlib.pyplot as plt
import seaborn as sns
```

## 454 | 多类别分类算法

2. 创建一个名为 **data** 的 DataFrame，并将 **adult.csv** 加载到其中：

```
data = pd.read_csv('adult.csv')
```

> **注意**
请确保根据 CSV 文件在您系统上的位置更改（高亮显示的）路径。如果您从 CSV 文件所在的同一目录运行 Jupyter notebook，则可以无需任何修改直接运行前面的代码。

3. 使用以下代码检查 **data** DataFrame 的前五行：

```
data.head()
```

您应该得到以下输出：

| | age | workclass | fnlwgt | education | educational-num | marital-status | occupation | relationship | race |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 25 | Private | 226802 | 11th | 7 | Never-married | Machine-op-inspct | Own-child | Black |
| 1 | 38 | Private | 89814 | HS-grad | 9 | Married-civ-spouse | Farming-fishing | Husband | White |
| 2 | 28 | Local-gov | 336951 | Assoc-acdm | 12 | Married-civ-spouse | Protective-serv | Husband | White |
| 3 | 44 | Private | 160323 | Some-college | 10 | Married-civ-spouse | Machine-op-inspct | Husband | Black |
| 4 | 18 | ? | 103497 | Some-college | 10 | Never-married | ? | Own-child | White |

图 9.16：成人人口普查数据集的前五行

> **注意**
前面的图像并未包含 DataFrame 的所有列。该图像仅用于演示目的。

4. 从 *步骤 3* 的输出中可以看到，数据集中有一些值被填充为 ?。将它们替换为 **np.nan**：

```
data.replace('?',np.nan,inplace=True)
```

5. 删除包含空值的行：

```
data.dropna(inplace=True)
```

6. 使用以下代码检查收入小于或等于 50,000 美元和大于 50,000 美元的人数：

```
data['income'].value_counts()
```

收入大于 50,000 美元的人数将是 **11208**，收入小于或等于 50,000 美元的人数将是 **34014**。

7. 您可以在 **data.head()** 的输出中看到，DataFrame 中有许多分类值。为了执行分类，您需要将分类值（**workclass**、**education**、**marital-status**、**occupation**、**relationship**、**race**、**gender**、**native country** 和 **income**）转换为数值。您可以使用标签编码器进行此转换。标签编码器将分类值转换为数值：

```
#使用LabelEncoder将分类值编码为数值
from sklearn.preprocessing import LabelEncoder

Labelenc_workclass = LabelEncoder()
data['workclass'] = Labelenc_workclass.fit_transform(data['workclass'])

Labelenc_education = LabelEncoder()
data['education'] = Labelenc_education.fit_transform(data['education'])

Labelenc_marital_status = LabelEncoder()
data['marital-status'] = Labelenc_marital_status.fit_transform(data['marital-status'])

Labelenc_occupation = LabelEncoder()
data['occupation'] = Labelenc_occupation.fit_transform(data['occupation'])

Labelenc_relationship = LabelEncoder()
data['relationship'] = Labelenc_relationship.fit_transform(data['relationship'])

Labelenc_race = LabelEncoder()
data['race'] = Labelenc_race.fit_transform(data['race'])

Labelenc_gender = LabelEncoder()
data['gender'] = Labelenc_gender.fit_transform(data['gender'])

Labelenc_native_country = LabelEncoder()
data['native-country'] = Labelenc_native_country.fit_transform(data['native-country'])

Labelenc_income = LabelEncoder()
data['income'] = Labelenc_income.fit_transform(data['income'])
```

请注意，当您对 **income** 列使用标签编码器时，小于或等于 50,000 被编码为 0，大于 50,000 被编码为 1。这样做是因为您最终将预测收入类别，而机器学习模型总是会预测一个数字作为输出，而不是直接预测类别。一旦您得到预测类别为数字 0 或 1，您就必须将其解码回相应的收入类别（分别对应小于或等于 50,000 和大于 50K）。

8. 使用以下命令查看编码后的 DataFrame：

```
data.head()
```

您应该得到类似以下的输出：

| age | workclass | fnlwgt | education | educational-num | marital-status | occupation | relationship | race | gender | capital-gain | capital-loss | hours-per-week | native-country | income |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 25 | 2 | 226802 | 1 | 7 | 4 | 6 | 3 | 2 | 1 | 0 | 0 | 40 | 38 | 0 |
| 1 | 38 | 2 | 89814 | 11 | 9 | 2 | 4 | 0 | 4 | 1 | 0 | 0 | 50 | 38 | 0 |
| 2 | 28 | 1 | 336951 | 7 | 12 | 2 | 10 | 0 | 4 | 1 | 0 | 0 | 40 | 38 | 1 |
| 3 | 44 | 2 | 160323 | 15 | 10 | 2 | 6 | 0 | 2 | 1 | 7688 | 0 | 40 | 38 | 1 |
| 5 | 34 | 2 | 198693 | 0 | 6 | 4 | 7 | 1 | 4 | 1 | 0 | 0 | 30 | 38 | 0 |

图 9.17：DataFrame 的前五行

9. 将所有自变量放入变量 **X**，因变量放入 **y**：

```
# 将特征变量放入X
X = data.drop(['income'],axis=1)
# 将响应变量放入y
y = data['income']
```

10. 将数据拆分为训练集和测试集，如下所示：

```
X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.20, random_state=123)
```

11. 现在，使用以下代码拟合一个随机森林分类器，并将模型保存到 **clf_random** 变量中：

```
clf_random = RandomForestClassifier(random_state=0)
clf_random.fit(X_train,y_train)
```

您应该得到以下输出：

```
RandomForestClassifier(random_state=0)
```

12. 在测试数据上进行预测，并将预测结果保存到 **y_pred** 变量中：

```
y_pred=clf_random.predict(X_test)
```

13. 使用以下代码生成分类报告：

```
print(classification_report(y_test, y_pred))
```

您的输出将如下所示：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.88 | 0.93 | 0.91 | 6808 |
| 1 | 0.74 | 0.63 | 0.68 | 2237 |
| accuracy | | | 0.85 | 9045 |
| macro avg | 0.81 | 0.78 | 0.79 | 9045 |
| weighted avg | 0.85 | 0.85 | 0.85 | 9045 |

图 9.18：classification_report 函数的输出

您可以推断出，该模型能够以 88% 的精确度对 **类别 0**（小于或等于 50,000）进行分类，而 **类别 1**（大于 50,000）的精确度为 74%。

**类别 1**（大于 50,000）在精确度和召回率方面的得分都较低。这可以归因于数据集高度不平衡，从而导致模型性能不佳。

14. 最后，绘制混淆矩阵：

```
cm = confusion_matrix(y_test, y_pred)

cm_df = pd.DataFrame(cm,index = ['<=50K', '>50K'], columns = ['<=50K', '>50K'])
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True,fmt='g',cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}'.format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**

值 **Greys_r**（加粗显示）用于生成灰度图。您也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

您的输出应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_494_0.png)

从前面的混淆矩阵中，您可以说该模型将 **836** 人分类为收入小于或等于 50,000 美元；然而，他们实际上收入大于 50,000 美元。同样，该模型将 **490** 人分类为收入大于 50,000 美元，而他们实际上收入小于或等于 50,000 美元。

在现实世界中，您总是会遇到像本练习中看到的问题陈述。分析师的工作始终是确定数据集中的不平衡情况，并据此决定处理方法。通常，公司永远不会说他们的数据集不平衡，这就是他们得到糟糕结果的原因。这就是为什么您需要在直接进入模型训练步骤之前，使用 EDA 仔细分析数据集。

因此很明显，类别不平衡影响了机器学习模型，使其更偏向于多数类（收入小于或等于 50,000 美元的人）。这是因为机器学习算法通过隐式优化预测来学习，这些预测依赖于数据集中最丰富的类别，以在训练期间最小化成本函数。结果，分类器未能正确预测少数类（收入大于 50,000 美元的人）。

既然您已经很好地理解了类别不平衡对模型性能的影响，现在是时候学习如何处理类别不平衡的数据集了。

## 处理类别不平衡数据

处理不平衡数据集的一种方法是对少数类的每个错误预测分配一个惩罚。这可以使用 scikit-learn 中可用的 `class_weight` 参数来完成，该参数为少数类的每个错误预测分配一个惩罚。例如，让我们看看如何在 `RandomForestClassifier` 中使用这个 `class_weight` 参数：

```
clf_random = RandomForestClassifier(n_estimators=20, max_depth=None, min_samples_split=7, random_state=0, class_weight='balanced')
```

`class_weight='balanced'` 确保根据类别的分布调整每个错误预测的惩罚。例如，对于多数类，权重的调整会较小，因为与少数类相比，您会更频繁地遇到多数类的样本。

处理不平衡数据还有其他策略。以下是一些方法：

- **随机欠采样**：在随机欠采样中，多数类样本被随机移除以维持类别平衡。使用此方法的优点是减少了训练样本数量，从而缩短训练时间；然而，它可能导致模型欠拟合。
- **随机过采样**：在随机过采样中，少数类样本被随机复制，以在训练样本中提高少数类的代表性。使用此方法的优点是没有信息损失；然而，它可能导致数据过拟合。
- **合成少数类过采样技术（SMOTE）**：此技术用于缓解你在随机过采样中遇到的问题。该方法选取少数类数据的一个子集，并创建与之相似的副本，将其添加到主数据集中。使用此方法的优点是减少了数据过拟合，并且不会导致任何信息损失。然而，它对高维数据效果不佳。

下表总结了前述三种采样技术对采样后数据点数量的影响。考虑一个样本数据集，其中存在明显的类别不平衡情况，因为**类别2**的样本数量是**类别1**的五倍。执行随机欠采样后，**类别2**的样本数量减少到与**类别1**相同；而在随机过采样和SMOTE的情况下，**类别1**的样本数量增加到与**类别2**的样本数量匹配。唯一的区别在于，在随机过采样的情况下，现有样本会被重复以增加**类别1**的样本数量。如前所述，这可能导致过拟合。另一方面，在SMOTE的情况下，新样本将基于（但不完全等同于）已存在的样本生成。随机欠采样最终会减少总数据量，这可能导致信息损失和欠拟合：

| 类别 | 原始数据集中的数据点数量 | 采样后的数据点数量 | | |
|---|---|---|---|---|
| | | 随机欠采样 | 随机过采样 | SMOTE |
| 类别1 | 1,000 | 1,000 | 5,000（重复现有数据点） | 5,000（生成新数据点） |
| 类别2 | 5,000 | 1,000 | 5,000 | 5,000 |

图9.20：采样技术对数据点数量的影响

从上表可以看出，在这三种采样技术中，SMOTE是最推荐使用的，因为它确保了没有数据点丢失，同时确保生成的新数据点不是重复的（这可能导致过拟合）。要使用SMOTE，请执行以下步骤：

1. 从**imblearn**模块导入**SMOTE**函数：
2. 接下来，要生成具有更多样本的重采样数据集，请使用以下代码：

```
from imblearn.over_sampling import SMOTE
```

```
X_resampled, y_resampled = SMOTE().fit_resample(X_train, y_train)
```

然后，可以使用此重采样数据集来训练模型。

既然你已经了解了各种采样技术以及如何使用**imblearn**模块实现SMOTE，让我们将这些概念应用到你在*练习9.03：在不平衡数据上执行分类*中使用的成人人口普查数据集。

## 练习9.04：使用SMOTE修复数据集的不平衡

在*练习9.03：在不平衡数据上执行分类*中，你注意到由于数据不平衡，你的模型无法泛化，并且精确率和召回率得分都很低。在本练习中，你将首先使用SMOTE技术对数据集进行重采样，以获得平衡的数据集。然后，你将使用相同的平衡数据集来拟合随机森林分类器（在上一个练习中初始化）。

在本练习结束时，你应该能看到年收入超过50,000美元类别的模型性能有所提高。这应该会发生，因为通过使用SMOTE技术，少数类（大于50,000）的样本数量会增加，这将解决你在上一个练习中看到的过拟合问题。这反过来应该会增加该类别（大于50,000）的正确分类样本数量。你将能够借助混淆矩阵看到此信息。

完成本练习的详细步骤如下：

> **注意**

使用与上一个练习相同的Jupyter笔记本。
你可以从[https://packt.link/828oK](https://packt.link/828oK)下载*练习9.03：在不平衡数据上执行分类*的笔记本。

1. 首先，导入**imblearn**库和**SMOTE**函数，你将在本练习中专门使用它们：

```
import imblearn
from imblearn.over_sampling import SMOTE
```

2. 输入以下代码，使用**SMOTE**对**X_train**和**y_train**数据进行采样，以构建你的分类器：

```
X_resampled, y_resampled = SMOTE().fit_resample(X_train, y_train)
```

3. 使用以下代码在采样数据上拟合随机森林分类器：

```
clf_random.fit(X_resampled, y_resampled)
```

4. 在测试数据上进行预测：

```
y_pred = clf_random.predict(X_test)
```

5. 生成分类报告，如下所示：

```
print(classification_report(y_test, y_pred))
```

你的输出将如下所示：

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.90 | 0.89 | 0.89 | 6808 |
| 1 | 0.68 | 0.68 | 0.68 | 2237 |
| 准确率 | | | 0.84 | 9045 |
| 宏平均 | 0.79 | 0.79 | 0.79 | 9045 |
| 加权平均 | 0.84 | 0.84 | 0.84 | 9045 |

**图9.21：** classification_report函数的输出

你会立即注意到的一件事是，与上一个练习中获得的分类报告输出相比，所有评估指标都有小幅下降。虽然这乍一看可能令人沮丧，但它实际上显示了真实的模型性能。如果将此模型用于现实场景，现在可以预期相同的性能，这与上一个练习中训练的模型不同，后者在一个类别上过拟合。过拟合的模型会偏向多数类，这在现实用例中可能产生强烈的负面影响。

6. 使用以下代码绘制混淆矩阵：

```
cm = confusion_matrix(y_test, y_pred)

cm_df = pd.DataFrame(cm,
                    index = ['<=50K', '>50K'],
                    columns = ['<=50K', '>50K'])
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True,fmt='g',cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}'
          .format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**

值**Greys_r**（加粗）用于生成灰度图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

它将显示如下：

![](img/389bbabc92eedb1411d3fb01f85446d7_500_0.png)

在*图9.19*中，你看到在不使用类别不平衡处理的情况下，你的分类器只能识别出**1401**个年收入超过50,000美元的人，而通过使用采样技术（**SMOTE**），分类器识别出了**1528**个年收入超过50,000美元的人。

464 | 多类分类算法

你现在已经了解了SMOTE技术的细节以及如何使用它从不平衡数据集生成平衡数据集。在练习中，你还看到了如何使用这个重采样（平衡）数据集来训练随机森林分类器，以在先前的少数类上实现模型性能的改进。

在下一个活动中，你将把这些技术应用于葡萄牙一家银行机构的营销活动。

## 活动9.02：使用scikit-learn处理不平衡数据

很多时候，银行会组织营销活动，向人们介绍他们的存款计划并增加这些计划的订阅者。这些活动通常涉及给大量人员打电话，然后根据他们的数据集，逐一联系他们，以使他们加入存款计划。

在本活动中，你将处理一个类似的场景，你将拥有一个从葡萄牙银行营销活动中收集的数据集。

> **注意**

数据集来源：[Moro et al., 2014] S. Moro, P. Cortez and P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems, Elsevier, 62:22-31, June 2014.

与大多数活动类似，同一个客户会被多次联系，以检查他们是否对银行定期存款感兴趣。数据集包含一些客户信息（如年龄、职业等）和活动相关信息（如联系或沟通类型、日期、月份和联系持续时间）。

对于下一次营销活动，你的公司希望使用这些数据，只联系那些可能订阅定期存款的潜在客户，从而减少联系那些不感兴趣的客户所需的努力。为此，你需要创建一个能够预测客户是否会订阅定期存款（变量**y**）的模型。

> **注意**

你可以从[https://packt.link/TrTiQ](https://packt.link/TrTiQ)下载数据集。

要完成此活动，请按照以下步骤操作：

1.  导入所有必要的库。你将主要使用 **sklearn**、**numpy**、**pandas**、**matplotlib** 和 **seaborn** 模块。
2.  将数据集读入名为 **bank** 的 pandas DataFrame，并查看数据的前五行。你的输出应如下所示：

| age | job | marital | education | default | balance | housing | loan | contact | day | month | duration | campaign | pdays | previous | poutcome | y |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 30 | unemployed | married | primary | no | 1787 | no | no | cellular | 19 | oct | 79 | 1 | -1 | 0 | unknown | no |
| 1 | 33 | services | married | secondary | no | 4789 | yes | yes | cellular | 11 | may | 220 | 1 | 339 | 4 | failure | no |
| 2 | 35 | management | single | tertiary | no | 1350 | yes | no | cellular | 16 | apr | 185 | 1 | 330 | 1 | failure | no |
| 3 | 30 | management | married | tertiary | no | 1476 | yes | yes | unknown | 3 | jun | 199 | 4 | -1 | 0 | unknown | no |
| 4 | 59 | blue-collar | married | secondary | no | 0 | yes | yes | unknown | 5 | may | 226 | 1 | -1 | 0 | unknown | no |

图 9.23：银行数据的前几行

3.  将 **y** 列重命名为 **Target**。这将提高数据集的可读性。
4.  将 **no** 值替换为 **0**，将 **yes** 替换为 **1**。这将有助于将基于字符串的类别转换为数值类别，从而使后续处理更容易。
5.  检查数据的形状和缺失值。形状应为 **(4334, 17)**，且不应有缺失值。
6.  使用 **describe** 函数检查连续值和分类值。对于连续变量，你应该得到以下输出：

| | age | balance | day | duration | campaign | pdays | previous | Target |
|---|---|---|---|---|---|---|---|---|
| count | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 |
| mean | 40.991924 | 1410.637517 | 15.913936 | 264.544301 | 2.806876 | 39.670974 | 0.544070 | 0.115828 |
| std | 10.505378 | 3010.612091 | 8.216673 | 260.642141 | 3.129682 | 99.934062 | 1.702219 | 0.320056 |
| min | 19.000000 | -3313.000000 | 1.000000 | 4.000000 | 1.000000 | -1.000000 | 0.000000 | 0.000000 |
| 25% | 33.000000 | 67.000000 | 9.000000 | 104.000000 | 1.000000 | -1.000000 | 0.000000 | 0.000000 |
| 50% | 39.000000 | 440.000000 | 16.000000 | 186.000000 | 2.000000 | -1.000000 | 0.000000 | 0.000000 |
| 75% | 48.000000 | 1464.000000 | 21.000000 | 329.000000 | 3.000000 | -1.000000 | 0.000000 | 0.000000 |
| max | 87.000000 | 71188.000000 | 31.000000 | 3025.000000 | 50.000000 | 871.000000 | 25.000000 | 1.000000 |

图 9.24：连续变量的输出

> **提示**
> 使用 **describe()** 函数时，指定 **include=['O']** 作为参数，以获取分类变量的摘要。

你将得到分类变量的以下输出：

| | job | marital | education | default | housing | loan | contact | month | poutcome |
|---|---|---|---|---|---|---|---|---|---|
| **count** | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 |
| **unique** | 12 | 3 | 3 | 2 | 2 | 2 | 3 | 12 | 4 |
| **top** | management | married | secondary | no | yes | no | cellular | may | unknown |
| **freq** | 942 | 2680 | 2306 | 4261 | 2476 | 3650 | 2801 | 1339 | 3555 |

图 9.25：分类变量的输出

7.  检查目标变量中存在的类别标签计数。你应该得到以下输出：

```
0    3832
1     502
Name: Target, dtype: int64
```

图 9.26：类别标签计数

8.  使用 `cat.codes` 函数对 `job`、`marital`、`default`、`housing`、`loan`、`contact` 和 `poutcome` 列进行编码。由于 `education` 和 `month` 是有序列，请按如下方式转换：
    a) 将 `primary education` 替换为 0，`secondary education` 替换为 1，`tertiary education` 替换为 2。
    b) 将月份 `January` 到 `December` 替换为对应的月份数字 1 到 12。
9.  检查转换后银行数据的前五行。你将得到以下输出：

| | age | job | marital | education | default | balance | housing | loan | contact | day | month | duration | campaign | pdays | previous | poutcome | Target |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 30 | 10 | 1 | 0 | 10 | 1787 | 1 | 0 | 0 | 19 | 10 | 79 | 1 | -1 | 0 | 3 | 0 |
| 1 | 33 | 7 | 1 | 1 | 7 | 4789 | 1 | 1 | 0 | 11 | 5 | 220 | 1 | 339 | 4 | 0 | 0 |
| 2 | 35 | 4 | 2 | 2 | 4 | 1350 | 2 | 0 | 0 | 16 | 4 | 185 | 1 | 330 | 1 | 0 | 0 |
| 3 | 30 | 4 | 1 | 2 | 4 | 1476 | 1 | 1 | 2 | 3 | 6 | 199 | 4 | -1 | 0 | 3 | 0 |
| 4 | 59 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 2 | 5 | 5 | 226 | 1 | -1 | 0 | 3 | 0 |

图 9.27：转换后银行数据的前几行

10. 使用 `train_test_split` 函数将数据分割为训练集和测试集。使用 85:15（`train:test`）的比例分割数据集。
11. 使用 **value_counts** 方法检查 **y_train** 和 **y_test** 中每个类别的项目数。对于 **y_train** 中每个类别的条目数，你应该得到以下输出：

```
0    3256
1     427
Name: Target, dtype: int64
```

图 9.28：y_train 中每个类别的条目数

对于 **y_test** 中每个类别的条目数，你应该得到以下输出：

```
0    576
1     75
Name: Target, dtype: int64
```

图 9.29：y_test 中每个类别的条目数

12. 使用 **standard_scalar** 函数对 **X_train** 和 **X_test** 数据进行缩放。将其赋值给 **X_train_sc** 和 **X_test_sc** 变量。
13. 使用 **n_estimators=20**、**max_depth=None**、**min_samples_split=7** 和 **random_state=0** 参数调用随机森林分类器。
14. 在训练数据集上拟合随机森林模型。
15. 使用随机森林模型对测试数据进行预测。
16. 使用测试数据的预测值和真实类别获取分类报告。你应该得到以下输出：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| No | 0.92 | 0.98 | 0.95 | 576 |
| Yes | 0.67 | 0.32 | 0.43 | 75 |
| accuracy | | | 0.90 | 651 |
| macro avg | 0.79 | 0.65 | 0.69 | 651 |
| weighted avg | 0.89 | 0.90 | 0.89 | 651 |

图 9.30：分类报告

17. 获取训练好的随机森林模型的混淆矩阵。你应该得到与以下类似的输出（允许最多 5% 的差异）：

![](img/389bbabc92eedb1411d3fb01f85446d7_505_0.png)

图 9.31：混淆矩阵

18. 对 `x_train` 和 `y_train` 使用 `smote()` 函数，将不平衡数据集转换为平衡数据集。分别将其赋值给 `x_resampled` 和 `y_resampled` 变量。
19. 使用 `standard_scalar` 在 `x_resampled` 和 `x_test` 上进行拟合。将其赋值给 `X_train_sc_resampled` 和 `X_test_sc` 变量。
20. 在 `X_train_sc_resampled` 和 `y_resampled` 上拟合随机森林分类器。
21. 对 `X_test_sc` 进行预测，并使用预测值和真实类别生成分类报告。它应如下所示（允许最多 5% 的差异）：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| No | 0.95 | 0.91 | 0.93 | 576 |
| Yes | 0.46 | 0.60 | 0.52 | 75 |
| accuracy | | | 0.87 | 651 |
| macro avg | 0.70 | 0.75 | 0.73 | 651 |
| weighted avg | 0.89 | 0.87 | 0.88 | 651 |

图 9.32：随机森林分类器的分类报告

22. 绘制新训练的随机森林模型的混淆矩阵。它应如下所示（允许最多 5% 的差异）：

![](img/389bbabc92eedb1411d3fb01f85446d7_506_0.png)

图 9.33：随机森林分类器的混淆矩阵

> **注意**
> 此活动的解决方案可通过[此链接](this link)找到。

## 总结

在本章中，你首先了解了多类分类问题的重要性及其不同类别。你学习了一对一和一对多分类器，以及如何在 Python 的 scikit-learn 模块中实现它们。接下来，你了解了性能指标的各种微观和宏观平均值，并利用它们理解了类别不平衡对模型性能的影响。你还学习了各种采样技术，特别是 SMOTE，并在 Python 的 **imblearn** 库中实现了它们。在本章末尾，你使用了一个不平衡的营销活动数据集，执行了数据集探索、数据转换、模型训练、性能评估，并使用 SMOTE 进行了数据集平衡。

本书从数据科学的基础知识开始，逐步涵盖了营销分析师的整个端到端数据科学流程。在处理问题陈述时，根据需要，你将必须使用大部分（如果不是全部）这些技术，从数据集中获取重要且有用的信息。如果有一件事你应该从整本书中带走，那就是你在理解数据上花费的时间和精力越多，你的最终结果就越好。数据才是最重要的，而不是模型。

## 附录

### 第1章：数据准备与清洗

#### 活动1.01：处理数据溢出

解决方案：

1.  使用以下命令导入 **pandas** 和 **copy** 库：

    ```python
    import pandas as pd
    import copy
    ```

2.  创建一个新的 DataFrame，**sales**，并使用 **read_csv** 函数将 **sales.csv** 文件读入其中：

    ```python
    sales = pd.read_csv("sales.csv")
    ```

    > **注意**
    > 请确保根据 CSV 文件在您系统上的位置更改路径（加粗部分）。如果您从存储 CSV 文件的同一目录运行 Jupyter notebook，您可以直接运行前面的代码，无需任何修改。

3.  现在，通过检查 DataFrame 的前五行来查看数据是否已正确加载。使用 **head()** 命令执行此操作：

    ```python
    sales.head()
    ```

    您应该得到以下输出：

    | | Year | Product | line | Product.1 | type | Product.2 | Order | method | type.1 | Retailer | country | Revenue |
    |---|---|---|---|---|---|---|---|---|---|---|---|---|
    | 0 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | United | States | 315044.33 |
    | 1 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Canada | NaN | 14313.48 |
    | 2 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Mexico | NaN | 156644.47 |
    | 3 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Brazil | NaN | 59191.72 |
    | 4 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Japan | NaN | 7029.33 |

    图 1.60：DataFrame 的前五行

4.  使用以下命令查看 **sales** 的数据类型：

    ```python
    sales.dtypes
    ```

    您应该得到以下输出：

    ```
    Year            int64
    Product         object
    line            object
    Product.1       object
    type            object
    Product.2       object
    Order           object
    method          object
    type.1          object
    Retailer        object
    country         object
    Revenue         float64
    dtype: object
    ```

    **图 1.61：** 查看 sales.csv 各列的数据类型

    您可以看到，除了 **Year** 和 **Revenue** 列之外，其他列都是 object 类型。

5.  现在，使用以下命令获取有关各列的更多信息：

    ```python
    sales.info()
    ```

    您应该得到以下输出：

    ```
    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 100 entries, 0 to 99
    Data columns (total 12 columns):
     #   Column        Non-Null Count  Dtype  
    ---  ------        --------------  -----  
     0   Year          100 non-null    int64  
     1   Product       100 non-null    object 
     2   line          100 non-null    object 
     3   Product.1     100 non-null    object 
     4   type          100 non-null    object 
     5   Product.2     100 non-null    object 
     6   Order         100 non-null    object 
     7   method        100 non-null    object 
     8   type.1        100 non-null    object 
     9   Retailer      100 non-null    object 
     10  country       9 non-null      object 
     11  Revenue       100 non-null    float64
    dtypes: float64(1), int64(1), object(10)
    memory usage: 9.5+ KB
    ```

    图 1.62：查看 sales DataFrame 的信息

    从前面的截图中，您可以看到 **country** 列有很多空值。

    重新查看 *步骤 3* 的输出，您可以看到 **Year** 和 **Revenue** 列的数据类型似乎是正确的：

    | | Year | Product | line | Product.1 | type | Product.2 | Order | method | type.1 | Retailer | country | Revenue |
    |---|---|---|---|---|---|---|---|---|---|---|---|---|
    | 0 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | United | States | 315044.33 |
    | 1 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Canada | NaN | 14313.48 |
    | 2 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Mexico | NaN | 156644.47 |
    | 3 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Brazil | NaN | 59191.72 |
    | 4 | 2004 | Camping | Equipment | Cooking | Gear | TrailChef | Water | Bag | Telephone | Japan | NaN | 7029.33 |

    图 1.63：sales DataFrame 的前五行

6.  现在，查看 **Product** 和 **Line** 列。根据产品团队的信息，这两列本应合并为一列。为此，通过连接 **Product** 和 **Line** 列创建一个新列 **Product line**。创建该列后，您可以删除旧列：

    > **注意**
    >
    > 在 DataFrame 中，可以使用 + 符号连接两个或多个列，前提是您要连接的列是 **object** 类型。

    ```python
    sales['Product line'] = sales['Product']+' '+sales['line']
    sales = sales.drop(['Product', 'line'], axis = 1)
    sales.head()
    ```

    DataFrame 现在应如下所示，您可以看到新列 **Product line**：

    | | Year | Product.1 | type | Product.2 | Order | method | type.1 | Retailer | country | Revenue | Product line |
    |---|---|---|---|---|---|---|---|---|---|---|---|
    | 0 | 2004 | Cooking | Gear | TrailChef | Water | Bag | Telephone | United | States | 315044.33 | Camping Equipment |
    | 1 | 2004 | Cooking | Gear | TrailChef | Water | Bag | Telephone | Canada | NaN | 14313.48 | Camping Equipment |
    | 2 | 2004 | Cooking | Gear | TrailChef | Water | Bag | Telephone | Mexico | NaN | 156644.47 | Camping Equipment |
    | 3 | 2004 | Cooking | Gear | TrailChef | Water | Bag | Telephone | Brazil | NaN | 59191.72 | Camping Equipment |
    | 4 | 2004 | Cooking | Gear | TrailChef | Water | Bag | Telephone | Japan | NaN | 7029.33 | Camping Equipment |

    图 1.64：连接两列

7.  现在，使用 **groupby** 命令查看 **Product.1** 和 **type** 列中存在的值：

    ```python
    sales.groupby(['Product.1','type'])['Year'].count()
    ```

    您应该得到以下输出：

    ```
    Product.1  type
    Cooking    Gear     100
    Name: Year, dtype: int64
    ```

    图 1.65：groupby 操作的输出

    您可以看到只有一种产品类型，**Cooking Gear**。

8.  与 *步骤 7* 类似，将 **Product.1** 和 **type** 列合并为一个新列 **Product Type**：

    ```python
    sales['Product type'] = sales['Product.1']+' '+sales['type']
    sales = sales.drop(['Product.1', 'type'], axis = 1)
    sales.head()
    ```

    DataFrame 现在应如下所示，您可以看到新列 **Product type**：

    | | Year | Product.2 | Order | method | type.1 | Retailer | country | Revenue | Product line | Product type |
    |---|---|---|---|---|---|---|---|---|---|---|
    | 0 | 2004 | TrailChef | Water | Bag | Telephone | United | States | 315044.33 | Camping Equipment | Cooking Gear |
    | 1 | 2004 | TrailChef | Water | Bag | Telephone | Canada | NaN | 14313.48 | Camping Equipment | Cooking Gear |
    | 2 | 2004 | TrailChef | Water | Bag | Telephone | Mexico | NaN | 156644.47 | Camping Equipment | Cooking Gear |
    | 3 | 2004 | TrailChef | Water | Bag | Telephone | Brazil | NaN | 59191.72 | Camping Equipment | Cooking Gear |
    | 4 | 2004 | TrailChef | Water | Bag | Telephone | Japan | NaN | 7029.33 | Camping Equipment | Cooking Gear |

    图 1.66：连接两列

9.  接下来处理下一组列——**Product.2**、**Order** 和 **method**。根据现有信息，产品名称是 **TrailChef Water Bag**。您可以通过将这三列合并为一个新列 **Product** 来获取产品名称：

    ```python
    sales['Product']=sales['Product.2']+' '+sales['Order']+' '+sales['method']
    sales = sales.drop(['Product.2', 'Order','method'], axis = 1)
    sales.head()
    ```

    DataFrame 现在应如下所示，您可以看到新列 **Product**：

    | | Year | type.1 | Retailer | country | Revenue | Product line | Product type | Product |
    |---|---|---|---|---|---|---|---|---|
    | 0 | 2004 | Telephone | United | States | 315044.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
    | 1 | 2004 | Telephone | Canada | NaN | 14313.48 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
    | 2 | 2004 | Telephone | Mexico | NaN | 156644.47 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
    | 3 | 2004 | Telephone | Brazil | NaN | 59191.72 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
    | 4 | 2004 | Telephone | Japan | NaN | 7029.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag |

    图 1.67：将三列连接到一个新列

10. 现在，查看 **type.1** 列。请记住，您在上一步中删除了 **order** 和 **method** 列（这大概指的是 **Order method** 列）。在这一步中，尝试查看 **type.1** 列中的数据是否包含您想要从已删除列中获取的信息：

    ```python
    sales.groupby('type.1')['Year'].count()
    ```

    您应该得到以下输出：

    ```
    type.1
    Mail          16
    Special       21
    Telephone     21
    Web           21
    visit         21
    Name: Year, dtype: int64
    ```

    图 1.68：groupby 操作的输出

    从前面的截图中，您可以看到这些值是不同的订单方式。因此，将 **type.1** 列重命名为 **Order method**：

    ```python
    sales=sales.rename(columns = {'type.1':'Order method'})
    ```

    使用 **head()** 函数检查结果：

    ```python
    sales.head()
    ```

DataFrame 现在应该如下所示：

| | Year | Order method | Retailer | country | Revenue | Product line | Product type | Product |
|---|---|---|---|---|---|---|---|---|
| 0 | 2004 | Telephone | United | States | 315044.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
| 1 | 2004 | Telephone | Canada | NaN | 14313.48 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
| 2 | 2004 | Telephone | Mexico | NaN | 156644.47 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
| 3 | 2004 | Telephone | Brazil | NaN | 59191.72 | Camping Equipment | Cooking Gear | TrailChef Water Bag |
| 4 | 2004 | Telephone | Japan | NaN | 7029.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag |

图 1.69：重命名列

11. 现在你只剩下 **Retailer** 和 **country** 两列。从前面的截图可以看出，**Retailer** 和 **country** 可以合并为一列，因为它们都代表国家名称，但你首先需要处理 **country** 列中的 **NaN** 值。你将通过填充 **NaN** 值来修复此问题。使用以下代码：

```
sales=sales.fillna('')
```

你已将 **NaN** 填充为空值，以便可以合并 **Retailer** 和 **country** 列。现在，使用以下代码将这两列合并到一个新列 **Retailer country** 中：

```
sales['Retailer country']=sales['Retailer']+' '+sales['country']
sales = sales.drop(['Retailer', 'country'], axis = 1)
sales.head()
```

DataFrame 现在应该如下所示：

| | Year | Order method | Revenue | Product line | Product type | Product | Retailer country |
|---|---|---|---|---|---|---|---|
| 0 | 2004 | Telephone | 315044.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag | United States |
| 1 | 2004 | Telephone | 14313.48 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Canada |
| 2 | 2004 | Telephone | 156644.47 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Mexico |
| 3 | 2004 | Telephone | 59191.72 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Brazil |
| 4 | 2004 | Telephone | 7029.33 | Camping Equipment | Cooking Gear | TrailChef Water Bag | Japan |

图 1.70：清理后的 DataFrame

你可以看到 DataFrame 现在很干净，其列中具有正确的值。这个 DataFrame 现在可以用于执行进一步的分析。

### 第 2 章：数据探索与可视化

#### 活动 2.01：分析广告

**解决方案：**

执行以下步骤来完成此活动：

1. 使用以下代码导入 **pandas** 和 **seaborn**：

```
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
sns.set()
```

2. 将 **Advertising.csv** 文件加载到名为 **ads** 的 DataFrame 中，并通过使用 **head()** 命令检查 DataFrame 中的前几个值来查看数据是否正确加载：

```
ads = pd.read_csv("Advertising.csv", index_col = 'Date')
ads.head()
```

输出应如下所示：

| Date | Products | Web | Newspaper | Radio | TV |
|---|---|---|---|---|---|
| 01/01/2018 | Mobile | 230100 | 69200 | 37800 | 22100 |
| 01/02/2018 | Mobile | 44500 | 45100 | 39300 | 10400 |
| 01/03/2018 | Mobile | 17200 | 69300 | 45900 | 9300 |
| 01/04/2018 | Mobile | 151500 | 58500 | 41300 | 18500 |
| 01/05/2018 | Mobile | 180800 | 58400 | 10800 | 12900 |

图 2.65：DataFrame ads 的前五行

3. 使用以下命令查看 DataFrame 的内存使用情况和其他内部信息：

```
ads.info
```

这将给出以下输出：

```
<class 'pandas.core.frame.DataFrame'>
Index: 200 entries, 01/01/2018 to 07/06/2019
Data columns (total 5 columns):
 #   Column        Non-Null Count  Dtype 
---  ------        --------------  ----- 
 0   Products      200 non-null    object
 1   Web           200 non-null    int64 
 2   Newspaper     200 non-null    int64 
 3   Radio         200 non-null    int64 
 4   TV            200 non-null    int64 
dtypes: int64(4), object(1)
memory usage: 9.4+ KB
```

图 2.66：ads.info() 的结果

从前面的图中，你可以看到你有五列，每列有 200 个数据点，并且没有缺失值。

4. 使用 **describe()** 函数查看数值列的基本统计详情：

```
ads.describe()
```

这将给出以下输出：

| | Web | Newspaper | Radio | TV |
|---|---|---|---|---|
| **count** | 200.000000 | 200.000000 | 200.000000 | 200.000000 |
| **mean** | 147042.500000 | 30554.000000 | 23264.000000 | 14022.500000 |
| **std** | 85854.236315 | 21778.620839 | 14846.809176 | 5217.456566 |
| **min** | 700.000000 | 300.000000 | 0.000000 | 1600.000000 |
| **25%** | 74375.000000 | 12750.000000 | 9975.000000 | 10375.000000 |
| **50%** | 149750.000000 | 25750.000000 | 22900.000000 | 12900.000000 |
| **75%** | 218825.000000 | 45100.000000 | 36525.000000 | 17400.000000 |
| **max** | 296400.000000 | 114000.000000 | 49600.000000 | 27000.000000 |

图 2.67：ads.describe() 的结果

从前面的图中，你可以看到网络浏览量的平均值约为 147,042。一天中发生的最小浏览量为 0，对应于广播，而最大值为 296,400，对应于网络。这清楚地表明，通过网络进行的活动比报纸、广播和电视等传统媒体拥有更高的收视率。

5. 要检查 **Products** 列中有多少个唯一类别，请使用 **unique** 函数，如下所示：

```
ads['Products'].unique()
```

你应该得到以下输出：

```
array(['Mobile', 'Electronics', 'Laptops'], dtype=object)
```

你可以看到 **Products** 列中有三个不同的类别，即 **Mobile**、**Electronics** 和 **Laptops**。

6. 现在，借助 **value_counts** 函数检查 **Products** 列的每个类别中有多少个数据点。

```
ads['Products'].value_counts()
```

你应该得到以下输出：

```
Mobile          129
Electronics      53
Laptops          18
Name: Products, dtype: int64
```

**图 2.68：Products 列每个类别中的数据点数量**

从前面的输出中，你可以推断出 **Mobile** 类别比 Electronics 和 Laptops 拥有更多的数据点，这意味着我们为手机运行的广告活动比为电子产品或笔记本电脑运行的更多。

7. 要找出不同 **Product** 类别的总浏览量，请使用 **groupby** 函数并按活动的不同媒介进行聚合。

```
ads.groupby('Products')[['Web', 'Newspaper', 'Radio', 'TV']].sum()
```

你应该得到以下输出：

| Products | Web | Newspaper | Radio | TV |
| :--- | :--- | :--- | :--- | :--- |
| Electronics | 7734400 | 1500100 | 1161200 | 698300 |
| Laptops | 2711700 | 379200 | 374000 | 257800 |
| Mobile | 18962400 | 4231500 | 3117600 | 1848400 |

图 2.69：不同产品类别的总浏览量

对于所有产品，通过网络的浏览量最高。根据这个数据点，我们可以建议企业更多地关注网络，因为它为我们带来了良好的收视率，但仅凭这些数据无法帮助我们做出决策，因为我们需要查看其他参数，如转化率，以确定活动的有效性。

8. 要找出哪些产品在电视上的收视率更高，请绘制产品与电视之间的条形图。

```
ads.groupby('Products').sum().plot(kind = 'bar', y = 'TV', color='gray')
```

> **注意**

在 *步骤 8* 和 9 中，属性 **color**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

输出应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_523_0.png)

**图 2.70：产品与电视之间的条形图**

你可以观察到，移动设备类别在电视上的收视率最高，其次是电子产品。

9. 要找出哪些产品在网络上的收视率最低，请使用以下命令绘制 **Products** 和 **Web** 之间的条形图：

```
ads.groupby('Products').sum().plot(kind = 'bar', y = 'Web', color='gray')
```

![](img/389bbabc92eedb1411d3fb01f85446d7_524_0.png)

**图 2.71：跨产品和网络的柱状图**

你可以看到，**笔记本电脑**类别在网络上的观看量最低。

10. 借助配对图理解数据框中各列之间的关系。使用以下命令：

```python
sns.pairplot(ads, hue='Products', palette='gray')
```

> **注意**
> 属性 **palette**（加粗）的值 **gray** 用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。
> 你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

这应该会得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_525_0.png)

图 2.72：ads 特征的配对图输出

你可以从数据中得出以下见解：查看配对图中的图表，你可以看到 **电视** 和 **广播** 之间存在正相关关系，**电视** 和 **网络** 之间也是如此。**电视** 和 **报纸** 之间的相关性是随机的；也就是说，你无法确定是正相关还是负相关。

问题的答案可以总结在下表中：

| 问题 | 观察结果 |
| :--- | :--- |
| 产品列中存在哪些唯一值？ | 手机、电子产品和笔记本电脑 |
| 产品列中每个类别有多少个数据点？ | 手机 129<br>电子产品 53<br>笔记本电脑 18 |
| 哪个产品在电视上的观看量最高？ | 手机 |
| 哪个产品在网络上的观看量最低？ | 笔记本电脑 |

图 2.73：得出见解的总结

### 第三章：无监督学习与客户细分

#### 活动 3.01：贷款活动的银行客户细分

**解决方案：**

1. 使用以下代码导入数据处理、可视化和聚类所需的库：

```python
import numpy as np, pandas as pd
import matplotlib.pyplot as plt, seaborn as sns
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
```

2. 将数据加载到 **pandas** 数据框中，并显示前五行：

```python
bank0 = pd.read_csv("Bank_Personal_Loan_Modelling-1.csv")
bank0.head()
```

> **注意**
> 请确保根据 CSV 文件在您系统上的位置更改路径（高亮显示）。如果您从存储 CSV 文件的同一目录运行 Jupyter notebook，您可以无需任何修改即可运行前面的代码。

前五行显示如下：

| ID | Age | Experience | Income | ZIP Code | Family | CCAvg | Education | Mortgage | Personal Loan | Securities Account | CD Account | Online | CreditCard |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 25 | 1 | 49 | 91107 | 4 | 1.6 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 2 | 45 | 19 | 34 | 90089 | 3 | 1.5 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 2 | 3 | 39 | 15 | 11 | 94720 | 1 | 1.0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 4 | 35 | 9 | 100 | 94112 | 1 | 2.7 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 5 | 35 | 8 | 45 | 91330 | 4 | 1.0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |

图 3.31：数据集的前五行

你可以看到，你拥有客户人口统计数据，如 **年龄**、**经验**、**家庭** 和 **教育**。你还有关于客户财务状况和所使用服务的数据。客户的收入对我们这个练习来说应该特别有趣。

3. 使用 **info** 方法获取有关列类型和缺失值的更多信息：

```python
bank0.info()
```

这会得到以下关于数据的信息：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5000 entries, 0 to 4999
Data columns (total 14 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   ID                5000 non-null   int64  
 1   Age               5000 non-null   int64  
 2   Experience        5000 non-null   int64  
 3   Income            5000 non-null   int64  
 4   ZIP Code          5000 non-null   int64  
 5   Family            5000 non-null   int64  
 6   CCAvg             5000 non-null   float64
 7   Education         5000 non-null   int64  
 8   Mortgage          5000 non-null   int64  
 9   Personal Loan     5000 non-null   int64  
 10  Securities Account 5000 non-null  int64  
 11  CD Account        5000 non-null   int64  
 12  Online            5000 non-null   int64  
 13  CreditCard        5000 non-null   int64  
dtypes: float64(1), int64(13)
memory usage: 547.0 KB
```

**图 3.32：** info 方法的输出

你可以看到数据集中没有需要处理的空值。

4. 对 **Income** 和 **CCAvg** 列执行标准缩放，以创建新列 **Income_scaled** 和 **CCAvg_scaled**。你将使用这两个变量进行客户细分。获取处理后列的描述性摘要，以验证缩放是否正确应用：

```python
scaler = StandardScaler()
bank0[['Income_scaled', 'CCAvg_scaled']] = scaler.fit_transform(bank0[['Income', 'CCAvg']])

bank0[['Income_scaled', 'CCAvg_scaled']].describe()
```

你应该得到以下输出：

| | Income_scaled | CCAvg_scaled |
|---|---|---|
| **count** | 5.000000e+03 | 5.000000e+03 |
| **mean** | 1.939449e-16 | -2.078338e-17 |
| **std** | 1.000100e+00 | 1.000100e+00 |
| **min** | -1.428969e+00 | -1.108987e+00 |
| **25%** | -7.554825e-01 | -7.084116e-01 |
| **50%** | -2.123482e-01 | -2.506106e-01 |
| **75%** | 5.263146e-01 | 3.216407e-01 |
| **max** | 3.263712e+00 | 4.613525e+00 |

图 3.33：处理后列的描述性摘要

5. 执行 **k-means** 聚类，指定 **3** 个簇，使用 **Income** 和 **CCAvg** 作为特征。将 **random_state** 指定为 **42**。创建一个新列 **Cluster**，包含模型预测的簇：

```python
model = KMeans(n_clusters=3, random_state=42)

cluster_cols = ['Income_scaled', 'CCAvg_scaled']
model.fit(bank0[cluster_cols])

bank0['Cluster'] = model.predict(bank0[cluster_cols])
```

6. 通过在 **Income** 和 **CCAvg** 的散点图上使用不同的标记和颜色来可视化簇：

```python
markers = ['x', '.', '_']

plt.figure(figsize=[8,5])
for clust in range(3):
    temp = bank0[bank0.Cluster == clust]
    plt.scatter(temp.Income, temp.CCAvg,
                marker=markers[clust],
                color='gray',
                label="Cluster "+str(clust) )

plt.xlabel('Income')
plt.ylabel('CCAvg')
plt.legend()
plt.show()
```

> **注意**
> **color** 属性的 **gray** 值用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

你应该得到以下输出：

![](img/389bbabc92eedb1411d3fb01f85446d7_531_0.png)

图 3.34：使用不同标记可视化簇

> **注意**
> 你得到的细分形状和颜色可能与上图略有不同。这是由于 k-means 算法执行的随机簇中心初始化过程中引入了一些额外的随机性。分配给每个组的簇编号也可能不同。不幸的是，即使设置了随机种子，随机性仍然存在，我们无法控制它。然而，尽管分配的形状可能不同，但所得簇的特征不会不同。

7. 打印三个簇的 **Income** 和 **CCAvg** 的平均值：

```python
bank0.groupby('Cluster')[['Income', 'CCAvg']].mean()
```

你应该看到以下表格：

| | Income | CCAvg |
|---|---|---|
| **Cluster** | | |
| **0** | 150.390282 | 5.540345 |
| **1** | 39.135072 | 0.982417 |
| **2** | 96.142777 | 2.025165 |

**图 3.35：** 三个簇的 Income 和 CCAvg 平均值

你可以看到，**Income** 和 **CCAvg** 在不同簇之间差异显著。

8. 使用 **Income** 和 **CCAvg** 的标准化值对簇进行视觉比较：

```python
bank0.groupby('Cluster')[['Income_scaled', 'CCAvg_scaled']]\
    .mean().plot\
    .bar(color=['gray','black'])

plt.show()
```

> **注意**
> **color** 属性的 **gray** 和 **black** 值用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

![](img/389bbabc92eedb1411d3fb01f85446d7_533_0.png)

图 3.36：使用标准化后的收入和信用卡平均支出值对聚类进行的可视化比较

在*图 3.36*中，你可以看到各特征在“标准化”尺度上相对于每个聚类的平均值。请注意**聚类 0**在**收入**和**信用卡平均支出**上都更接近平均值（标准尺度上的 0）。**聚类 2**在这两个变量上都高得多，而**聚类 1**在这两个变量上的值都低于平均水平。

> **注意**

你观察到的聚类编号可能与前面图像中的不同。这同样是由于 k-means 算法引入的额外随机性所致。然而，尽管分配的聚类编号可能不同，但最终聚类的特征不会不同。

9.  为了使用其他相关特征更好地理解聚类，打印**年龄**、**抵押贷款**、**家庭**、**信用卡**、**网上银行**和**个人贷款**特征相对于聚类的平均值，并检查哪个聚类具有最高的个人贷款倾向。

可以通过使用以下代码进行简单的 **groupby** 和 **mean** 计算来找到相对于聚类的平均值：

```
sel_cols = ['Income', 'CCAvg', 'Age', 'Mortgage', 'Family', \n            'CreditCard', 'Online', 'Personal Loan']

bank0.groupby('Cluster')[sel_cols].mean()
```

摘要应如下所示：

| | Income | CCAvg | Age | Mortgage | Family | CreditCard | Online | Personal Loan |
|---|---|---|---|---|---|---|---|---|
| **Cluster** | | | | | | | | |
| **0** | 150.390282 | 5.540345 | 43.924765 | 89.537618 | 2.017241 | 0.285266 | 0.605016 | 0.413793 |
| **1** | 39.135072 | 0.982417 | 45.797197 | 42.231218 | 2.513429 | 0.294667 | 0.592448 | 0.000000 |
| **2** | 96.142777 | 2.025165 | 45.184049 | 65.185165 | 2.363636 | 0.296152 | 0.600112 | 0.120468 |

**图 3.37：相对于聚类的平均值摘要**

各聚类在获取个人贷款方面的倾向性差异很大。**聚类 2**的倾向性最高——约为 42%——而**聚类 1**获取贷款的可能性为 0。我们可以看到，这里发现的聚类与个人贷款营销活动相关性很好，并且可以用于此类活动。

10. 根据你对聚类的理解，为聚类分配描述性标签。

聚类的关键区分特征是**收入**、**信用卡平均支出**和**抵押贷款**。

这些聚类的一些基本标签可以是：

- **聚类 0**：普通大众（中等收入，中等支出）
- **聚类 1**：低消费潜力（低收入，低支出）
- **聚类 2**：高消费人群（高收入，高支出）

#### 活动 3.02：使用多特征进行银行客户细分

解决方案：

1.  创建一个名为 **bank_scaled** 的数据集副本（在*活动 3.01，用于贷款活动的银行客户细分*中创建），并使用以下代码对其**收入、信用卡平均支出、年龄、经验**和**抵押贷款**列进行标准缩放：

```
bank_scaled = bank0.copy()

cluster_cols = ['Income', 'CCAvg', 'Age', 'Experience', \n                'Mortgage']

bank_scaled[cluster_cols] = scaler.fit_transform\n                          (bank_scaled[cluster_cols])
```

2.  获取处理后列的描述性摘要，以验证缩放是否正确应用：

```
bank_scaled[cluster_cols].describe()
```

摘要应如下所示：

| | Income | CCAvg | Age | Experience | Mortgage |
|---|---|---|---|---|---|
| **count** | 5.000000e+03 | 5.000000e+03 | 5.000000e+03 | 5.000000e+03 | 5.000000e+03 |
| **mean** | 1.939449e-16 | -2.078338e-17 | 2.478018e-17 | -1.693312e-16 | 2.810197e-16 |
| **std** | 1.000100e+00 | 1.000100e+00 | 1.000100e+00 | 1.000100e+00 | 1.000100e+00 |
| **min** | -1.428969e+00 | -1.108987e+00 | -1.948906e+00 | -2.014911e+00 | -5.555239e-01 |
| **25%** | -7.554825e-01 | -7.084116e-01 | -9.019702e-01 | -8.812043e-01 | -5.555239e-01 |
| **50%** | -2.123482e-01 | -2.506106e-01 | -2.952359e-02 | -9.121982e-03 | -5.555239e-01 |
| **75%** | 5.263146e-01 | 3.216407e-01 | 8.429230e-01 | 8.629604e-01 | 4.375576e-01 |
| **max** | 3.263712e+00 | 4.613525e+00 | 1.889859e+00 | 1.996667e+00 | 5.688108e+00 |

图 3.38：处理后列的描述性摘要

平均值实际上都为 **0**，标准差为 **1**，这证实了标准化是正确完成的。

3.  使用缩放后的特征执行 k-means 聚类，指定 **3** 个聚类。将 **random_state** 指定为 **42**。将聚类分配给 **Cluster** 列：

```
model = KMeans(n_clusters=3, random_state=42)
model.fit(bank_scaled[cluster_cols])

bank_scaled['Cluster'] = model.predict(bank_scaled[cluster_cols])
```

4.  使用 **PCA** 对缩放后的列进行处理，创建两个新列 **pc1** 和 **pc2**，分别包含 PC1 和 PC2 的数据：

```
from sklearn import decomposition

pca = decomposition.PCA(n_components=2)
pca_res = pca.fit_transform(bank_scaled[cluster_cols])

bank_scaled['pc1'] = pca_res[:,0]
bank_scaled['pc2'] = pca_res[:,1]
```

5.  通过在 **pc1** 和 **pc2** 之间的散点图上使用不同的标记和颜色来可视化聚类：

```
markers = ['x', '.', '_']
plt.figure(figsize=[10,12])
for clust in range(3):
    temp = bank_scaled[bank_scaled.Cluster == clust]
    plt.scatter(temp.pc1, temp.pc2, marker=markers[clust], \n                label="Cluster "+str(clust), \n                color='gray')

plt.xlabel('PC1')
plt.ylabel('PC2')
plt.legend()
plt.show()
```

> **注意**

**color** 属性的 **gray** 值用于生成灰度图。你可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

绘图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_537_0.png)

图 3.39：数据降维到二维后表示三个聚类的绘图

在前面的图中，我们可以看到机器学习算法识别出的三个聚类。我们可以看到，在这种情况下，聚类并非非常清晰地自然分离，这在许多现实世界的情况中都是如此。

> **注意**

你得到的区段的形状和颜色可能与前面的图略有不同。这是由于过程中的一些额外随机性造成的，这些随机性是由 k-means 算法执行的随机聚类中心初始化引入的。分配给每个组的聚类编号也可能不同。不幸的是，即使设置了随机种子，随机性仍然存在，我们无法控制它。然而，尽管分配的形状可能不同，但最终聚类的特征不会不同。

6.  打印用于聚类的原始特征相对于三个聚类的平均值，并检查哪些特征对聚类的区分度最高。

我们首先在包含原始尺度变量的数据集 **bank0** 中创建一个新列 **Cluster**。然后，我们使用 **groupby** 计算每个聚类的平均值，如以下代码所示：

```
bank0['Cluster'] = bank_scaled.Cluster
bank0.groupby('Cluster')[cluster_cols].mean()
```

你将得到以下输出：

| | Income | CCAvg | Age | Experience | Mortgage |
|---|---|---|---|---|---|
| **Cluster** | | | | | |
| **0** | 58.941774 | 1.367514 | 55.536044 | 30.233826 | 45.134935 |
| **1** | 147.650185 | 4.856403 | 43.672435 | 18.644005 | 116.279357 |
| **2** | 60.124322 | 1.382121 | 35.116428 | 9.873705 | 44.771584 |

图 3.40：每个聚类的平均值

我们看到，只有**年龄**和**经验**在三个聚类之间有所不同。所有其他特征在三个聚类中的两个具有相似的值。

7.  为了使用其他相关特征更好地理解聚类，打印**年龄**、**抵押贷款**、**家庭**、**信用卡**、**网上银行**和**个人贷款**特征相对于聚类的平均值，并检查哪个聚类具有最高的个人贷款倾向：

```
sel_cols = ['Income', 'CCAvg', 'Age', 'Experience', \n            'Mortgage', 'Family', 'CreditCard', 'Online', \n            'Personal Loan']

bank0.groupby('Cluster')[sel_cols].mean()
```

不同聚类的平均值如下所示：

| Cluster | Income | CCAvg | Age | Experience | Mortgage | Family | CreditCard | Online | Personal Loan |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 58.941774 | 1.367514 | 55.536044 | 30.233826 | 45.134935 | 2.397874 | 0.300370 | 0.604898 | 0.039741 |
| 1 | 147.650185 | 4.856403 | 43.672435 | 18.644005 | 116.279357 | 2.002472 | 0.299135 | 0.613103 | 0.398022 |
| 2 | 60.124322 | 1.382121 | 35.116428 | 9.873705 | 44.771584 | 2.552047 | 0.285150 | 0.581648 | 0.035520 |

**图 3.41：** 使用其他相关特征的每个聚类的平均值

我们可以清楚地看到，**聚类 0**具有最高的个人贷款倾向。**聚类 1**和**聚类 2**的倾向性非常相似。看起来我们已经识别出了一个高潜力区段。

### 第四章：评估与选择最佳细分方法

#### 活动 4.01：使用聚类优化奢侈服装品牌的营销活动

解决方案：

1.  导入处理 DataFrame 和绘图所需的库（**pandas**、**numpy**、**matplotlib**）。从文件 '**Clothing_Customers.csv**' 中读取数据到 DataFrame，并打印前 5 行以更好地理解数据。

```python
import numpy as np, pandas as pd
import matplotlib.pyplot as plt, seaborn as sns
data0 = pd.read_csv('Clothing_Customers.csv')
data0.head()
```

> **注意**
> 请确保将 CSV 文件放在运行 Jupyter Notebook 的同一目录下。如果不是，请确保更改路径（加粗部分）以匹配您存储文件的位置。

结果应为下表：

| | income | age | days_since_purchase | annual_spend |
|---|---|---|---|---|
| 0 | 37453 | 48 | 504 | 4441 |
| 1 | 50775 | 50 | 566 | 4239 |
| 2 | 71047 | 41 | 326 | 5834 |
| 3 | 52239 | 52 | 259 | 5456 |
| 4 | 112343 | 27 | 279 | 1749 |

图 4.24：数据的前 5 条记录

数据包含客户的收入、年龄、距上次购买的天数以及年消费额。所有这些都将用于进行细分。

2.  标准化数据中的所有列。使用全部四列进行细分。

```python
cluster_cols = data0.columns
data_scaled = data0.copy()

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()

data_scaled[cluster_cols] = scaler.fit_transform(data0[cluster_cols])
```

3.  可视化数据以获得良好理解。由于处理的是四个维度，在绘图前使用 **PCA** 降至二维。

```python
from sklearn import decomposition

pca = decomposition.PCA(n_components=2)
pca_res = pca.fit_transform(data_scaled[cluster_cols])

data_scaled['pc1'] = pca_res[:,0]
data_scaled['pc2'] = pca_res[:,1]

plt.figure(figsize=[8,5])
plt.scatter(data_scaled.pc1, data_scaled.pc2, color='gray')
plt.xlabel("PC1")
plt.ylabel("PC2")
plt.show()
```

生成的图应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_543_0.png)

图 4.25：降维后数据的散点图

4.  可视化从两个到七个聚类的聚类结果：

```python
from sklearn.cluster import KMeans

markers = ['x', '*', '.', '|', '_', '1', '2']

plt.figure(figsize=(15,10))
for n in range(2,8):
    model = KMeans(n_clusters=n, random_state=42)
    data_scaled['Cluster']= model.fit_predict(data_scaled[cluster_cols])

    plt.subplot(2,3, n-1)
    for clust in range(n):
        temp = data_scaled[data_scaled.Cluster == clust]
        plt.scatter(temp.pc1, temp.pc2,
                    marker=markers[clust],
                    label="Cluster "+str(clust),
                    color='gray')
    plt.xlabel("PC1")
    plt.ylabel("PC2")
    plt.legend()
    plt.title("N clusters: "+str(n))

plt.show()
```

> **注意**
> *步骤 3、4 和 5* 中属性 **color**（加粗）的值 **gray** 用于生成灰度图。您可以使用其他颜色，如 **darkgreen、maroon** 等作为 **color** 参数的值来获取彩色图。您也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

这应生成以下图表。

![](img/389bbabc92eedb1411d3fb01f85446d7_544_0.png)

通过目视检查，**3** 似乎是正确的聚类数量。超过 **3** 个聚类后，聚类重叠严重。

5.  使用**肘部**法选择聚类 - 创建误差平方和图并寻找肘部。将聚类数量从 **2** 变化到 **11**。

```python
inertia_scores = []

for K in range(2,11):
    inertia = KMeans(n_clusters=K, random_state=42).fit(data_scaled).inertia_
    inertia_scores.append(inertia)

plt.figure(figsize=(7,5))
plt.plot(range(2,11), inertia_scores, color='gray')
plt.xlabel("Number of clusters: K")
plt.ylabel('SSE/Inertia')
plt.show()
```

您应得到如下图表 –

![](img/389bbabc92eedb1411d3fb01f85446d7_545_0.png)

注意肘部在 **K = 5** 处。**肘部**法建议使用五个作为最佳聚类数量。

6.  让我们评估这些方法在聚类数量上是否一致。

肘部法建议五个聚类是最佳的，而目视检查法建议 **3** 个。回想一下，使用 **PCA** 的降维数据在**降维过程**中会丢失一些信息。因此，目视检查法并非完全可靠。同时，考虑企业可以处理的客户数量。

基于此理解，我们决定 –

尽管目视检查建议 **3** 个聚类，但这并非最佳聚类数量。查看*图 4.27* 中的 **SSE** 图，我们发现超过 **3** 个聚类有显著收益。

肘部法建议 **5** 个聚类是最佳的，这对企业来说数量并非太多而无法处理。除非企业有硬性约束只能使用最多 **4** 个聚类，否则我们选择 **5** 作为最佳聚类数量。

在本活动中，您彻底研究了客户细分，尝试了不同的聚类技术，并使用统计度量评估了聚类，同时采用训练-测试方法以确保聚类的更高可靠性和稳定性。您使用轮廓系数不仅确定了技术的正确聚类数量，还在测试集上对模型进行了最终比较。通过这种方式，您利用机器学习技术优化了客户细分方法，从而能够提出优化的客户细分。这些客户细分将帮助饮料公司优化其活动并产生显著的业务影响。

#### 活动 4.02：评估客户数据上的聚类

解决方案：

1.  导入数据处理、聚类和可视化所需的必要库。
    从 **customer_offers.csv** 导入数据到 pandas DataFrame。打印 DataFrame 的前五行。

```python
import pandas as pd
from sklearn import cluster
from sklearn import metrics
import matplotlib.pyplot as plt
%matplotlib inline
df = pd.read_csv('customer_offers.csv')
df.head()
```

> **注意**
> 请确保将 CSV 文件放在运行 Jupyter Notebook 的同一目录下。如果不是，请确保更改路径（加粗部分）以匹配您存储文件的位置。

前五行打印如下：

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | ... | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 |
| **1** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | ... | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| **2** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| **3** | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| **4** | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |

5 行 × 32 列

图 4.28：customer_offers 数据的前 5 条记录

**32**列对应过去一年的**32**项举措。每一行代表一位客户。我们看到数值为**0**或**1**，表示客户是否对该营销活动做出了响应，其中**1**代表有响应。

2. 使用scikit-learn中的**train_test_split**方法将数据集划分为训练集和测试集。为保持一致性，将**random_state**指定为**100**。

```
from sklearn import model_selection

X_train, X_test = model_selection.train_test_split(df, random_state=100)
```

3. 对数据执行k-means聚类。通过在训练数据上绘制不同聚类数量（从**2**到**10**）的轮廓系数图，使用轮廓系数法确定最佳聚类数。

```
krange = list(range(2,11))
avg_silhouettes = []

for n in krange:
    model = cluster.KMeans(n_clusters=n, random_state=100)
    model.fit(X_train)
    cluster_assignments = model.predict(X_train)
    
    silhouette_avg = metrics.silhouette_score(X_train, cluster_assignments)
    avg_silhouettes.append(silhouette_avg)

plt.plot(krange, avg_silhouettes, color='gray')
plt.xlabel("Number of clusters")
plt.ylabel("Average Silhouette Score")
plt.show()
```

> **注意**
属性**color**（加粗）的值**gray**用于生成灰度图。您可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图表。您也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

您应该得到以下图表。

![](img/389bbabc92eedb1411d3fb01f85446d7_549_0.png)

图4.29：不同聚类数量的轮廓系数

从轮廓系数图中，您会观察到最大轮廓系数在**k=4**时获得，约为**0.135**。

4. 使用上一步找到的**k**值执行**K-Means聚类**。打印测试集上的轮廓系数：

```
model = cluster.KMeans(n_clusters=3, random_state=100)
model.fit(X_train)

km_labels = model.predict(X_test)
km_silhouette = metrics.silhouette_score(X_test, km_labels)

print('k-means silhouette score: ' + str(km_silhouette))
```

得到的轮廓系数应约为**0.103**。这略低于训练集的**0.135**。请注意，该结果在测试数据上的泛化能力不是很好。

> **注意**

您可能会发现，即使设置了随机种子，您得到的轮廓系数也可能与我们得到的结果略有不同。这是由于KMeans在聚类中心初始化时的随机性造成的，不幸的是，我们无法控制这一点。不过，虽然数值可能略有不同，但主要结论和学习要点不会改变。

5. 对数据执行均值漂移聚类，使用**estimate_bandwidth**方法，分位数值为**0.1**来估计带宽。打印模型在测试集上的轮廓系数。

```
bandwidth = cluster.estimate_bandwidth(X_train, quantile=0.1)

ms = cluster.MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(X_train)

ms_labels = ms.predict(X_test)

ms_silhouette = metrics.silhouette_score(X_test, ms_labels)
print('mean-shift silhouette score: ' + str(ms_silhouette))
```

得到的轮廓系数应约为**0.073**。请注意，这已经明显低于k-means技术的得分。

6. 对数据执行**k-modes聚类**。通过在训练数据上绘制不同聚类数量（从**3**到**10**）的轮廓系数图，使用轮廓系数法确定最佳聚类数。

```
from kmodes.kmodes import KModes

krange = list(range(3,11))
avg_silhouettes = []

for n in krange:
    km = KModes(n_clusters=n, random_state=100)
    km.fit(X_train)

    kmode_labels = km.predict(X_train)
    kmode_silhouette = metrics.silhouette_score(X_train, kmode_labels)
    avg_silhouettes.append(kmode_silhouette)

plt.plot(krange, avg_silhouettes, color='gray')
plt.xlabel("Number of clusters")
plt.ylabel("Average Silhouette Score")
plt.show()
```

> **注意**

属性**color**（加粗）的值**gray**用于生成灰度图。您可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图表。您也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

轮廓系数图如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_552_0.png)

**图4.30：K-modes不同K值的轮廓系数**

**4**和**5**个聚类的轮廓系数几乎相同。我们更倾向于选择**K=4**，因为在聚类数更少的情况下获得了相同的轮廓系数。

7. 使用上一步找到的**K**值，对数据执行K-modes聚类。打印测试集上的轮廓系数：

```
km = KModes(n_clusters=4, random_state=100)
km.fit(X_train)

kmode_labels = km.predict(X_test)
kmode_silhouette = metrics.silhouette_score(X_test, kmode_labels)

print('k-mode silhouette score: ' + str(kmode_silhouette))
```

测试集的轮廓系数约为**0.118**。请注意，这是三种方法中最高的值。

8. 比较三种技术的轮廓系数 –

测试集上的轮廓系数是对聚类效果的真实评估。

k-means方法得分为**0.103**，相比训练集的**0.135**有显著下降。

均值漂移方法得分约为**0.07**。

k-modes技术得分约为**0.118**。

k-mode产生的聚类最稳定且泛化能力良好。我们最终使用的聚类数为**4**。正如我们之前讨论的，这个数字既不太低也不太高，对业务来说是一个方便的数字。

既然我们确定了有4种不同类型的客户，这些细分市场可以用来优化该饮料公司未来的营销活动。

### 第5章：使用线性回归预测客户收入

#### 活动5.01：检查门店位置与收入之间的关系

解决方案：

1. 导入**pandas**、**matplotlib**中的**pyplot**和**seaborn**库。使用以下代码将数据读入名为**df**的DataFrame，并打印前五条记录：

```
import pandas as pd
import matplotlib.pyplot as plt, seaborn as sns
df = pd.read_csv('location_rev.csv')
df.head()
```

> **注意**
请确保根据CSV文件在您系统上的位置更改路径（高亮显示）。如果您从存储CSV文件的同一目录运行Jupyter notebook，可以无需任何修改直接运行前面的代码。

数据应如下所示：

| revenue | num_competitors | median_income | num_loyalty_members | population_density | location_age |
|---|---|---|---|---|---|
| 42247.80 | 3.0 | 30527.57 | 1407.0 | 3302.0 | 12.0 |
| 38628.37 | 3.0 | 30185.49 | 1025.0 | 4422.0 | 11.0 |
| 39715.16 | 1.0 | 32182.24 | 1498.0 | 3260.0 | 12.0 |
| 35593.30 | 5.0 | 29728.65 | 2340.0 | 4325.0 | 10.0 |
| 35128.18 | 4.0 | 30691.17 | 847.0 | 3774.0 | 11.0 |

图5.35：门店收入数据的前五行

您可以看到，如前所述，您拥有门店的收入、其经营年限，以及关于门店位置的各种字段。从前五条记录中，您可以大致了解不同列数值的量级。您注意到收入值在数万的量级，中位数收入也是如此。同样，您也注意到了各列的尺度和一些示例值。

2. 使用**plot**方法创建**median_income**与门店**revenue**之间的散点图：

```
df.plot.scatter("median_income", 'revenue', figsize=[5,5], color='gray')
plt.show()
```

> **注意**
属性**color**的值**gray**用于生成灰度图。您可以使用其他颜色，如**darkgreen**、**maroon**等作为**color**参数的值来获取彩色图表。您也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

输出结果应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_556_0.png)

这两个变量之间似乎存在相当强的关联。让我们检查数据中的其他关联。

3. 使用 seaborn 的 **pairplot** 函数来可视化数据及其关系：

```
sns.set_palette('Greys_r')
sns.pairplot(df)
plt.show()
```

> **注意**
加粗的值 **Greys_r** 用于生成灰度图。您也可以参考以下文档获取彩色图表和彩色输出的代码：http://packt.link/NOjgT。

图表应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_557_0.png)

**图 5.37：整个数据集的 seaborn pairplot**

pairplot 为所有可能的变量组合生成散点图。请注意，只有少数情况下任何变量对之间存在相当强的关联。最强的关系似乎存在于 **revenue** 和 **location_age** 之间，以及 **revenue** 和 **median_income** 之间。

4. 使用 **y_vars** 参数，绘制与 **revenue** 变量关联的行：

```
sns.pairplot(df, x_vars=df.columns, y_vars="revenue")
plt.show()
```

您应该得到以下图表：

![](img/389bbabc92eedb1411d3fb01f85446d7_558_0.png)

从这个专注于收入的视图中，您可以看到收入与 **location_age** 和 **median_income** 变量存在相当强的关联。一个数值将有助于确定其中哪个更强。

5. 最后，使用相关性来研究不同变量与地点收入之间的关系：

```
df.corr()
```

您应该得到以下输出表格：

| | revenue | num_competitors | median_income | num_loyalty_members | population_density | location_age |
|---|---|---|---|---|---|---|
| revenue | 1.000000 | -0.156685 | 0.601888 | 0.173432 | 0.311653 | 0.552773 |
| num_competitors | -0.156685 | 1.000000 | -0.018398 | -0.027283 | 0.035768 | 0.053796 |
| median_income | 0.601888 | -0.018398 | 1.000000 | 0.011891 | -0.041697 | 0.045621 |
| num_loyalty_members | 0.173432 | -0.027283 | 0.011891 | 1.000000 | -0.028611 | 0.036016 |
| population_density | 0.311653 | 0.035768 | -0.041697 | -0.028611 | 1.000000 | -0.009977 |
| location_age | 0.552773 | 0.053796 | 0.045621 | 0.036016 | -0.009977 | 1.000000 |

图 5.39：数据集中每个变量与其他每个变量之间的相关性

从上图可以看出，收入与 **median_income** 的相关性最高。查看数值大小和符号，您可以评估结果是否具有商业意义。该地区的竞争对手越多，该地点的收入就越低。此外，您可以观察到中位数收入、忠诚会员数和人口密度都呈正相关。地点的年龄也与收入呈正相关，这表明一个地点开业时间越长，其知名度越高，吸引的客户就越多（或者，也许只有经营良好的地点才能长久生存）。

#### 活动 5.02：使用线性回归预测商店收入

**解决方案：**

1. 导入 **numpy**、**pandas**、**matplotlib** 的 **pyplot** 和 **seaborn** 库。将数据读入名为 **df** 的 pandas DataFrame，并使用 **head** 方法打印前五条记录：

```
import numpy as np, pandas as pd
import matplotlib.pyplot as plt, seaborn as sns
df = pd.read_csv('location_rev.csv')
df.head()
```

> **注意**
请确保根据 CSV 文件在您系统上的位置更改路径（高亮显示）。如果您从存储 CSV 文件的同一目录运行 Jupyter notebook，您可以无需任何修改即可运行上述代码。

您应该得到以下输出：

| | revenue | num_competitors | median_income | num_loyalty_members | population_density | location_age |
|---|---|---|---|---|---|---|
| 0 | 42247.80 | 3.0 | 30527.57 | 1407.0 | 3302.0 | 12.0 |
| 1 | 38628.37 | 3.0 | 30185.49 | 1025.0 | 4422.0 | 11.0 |
| 2 | 39715.16 | 1.0 | 32182.24 | 1498.0 | 3260.0 | 12.0 |
| 3 | 35593.30 | 5.0 | 29728.65 | 2340.0 | 4325.0 | 10.0 |
| 4 | 35128.18 | 4.0 | 30691.17 | 847.0 | 3774.0 | 11.0 |

图 5.40：商店数据的前五条记录

您可以看到，如前所述，您拥有商店的收入及其年龄，以及关于商店位置的各种字段。

2. 创建一个变量 **X**，其中包含预测变量（除 **revenue** 之外的所有内容），并将结果（**revenue**）存储在单独的变量 **y** 中：

```
X = df[['num_competitors',
        'median_income',
        'num_loyalty_members',
        'population_density',
        'location_age']]
y = df['revenue']
```

3. 将数据拆分为训练集和测试集。使用 **random_state = 100**（一个任意选择，以确保结果一致）：

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state = 100)
```

4. 创建一个线性回归模型并在训练数据上拟合它：

```
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train,y_train)
```

5. 使用以下代码打印模型系数：

```
model.coef_
```

系数应如下所示：

```
array([-2.14765128e+03,  1.71903196e+00,  3.50665069e+00,
       4.31777912e+00,  2.06703103e+03])
```

6. 使用以下代码打印模型截距：

```
model.intercept_
```

您应该得到一个大约 **-51068.6** 的值。

7. 为一个具有 **3** 个竞争对手；中位数收入为 **30,000**；**1,200** 名忠诚会员；人口密度为 **2,000**；且地点年龄为 **10** 的地点生成预测：

```
single_location = pd.DataFrame({'num_competitors': [3],
                                'median_income': [30000],
                                'num_loyalty_members': [1200],
                                'population_density': [2000],
                                'location_age': [10]})

model.predict(single_location)
```

预测值应约为 **27573**。

8. 在测试数据上绘制模型预测值与真实值的对比图：

```
plt.scatter(model.predict(X_test), y_test)
plt.xlabel('Model Predictions')
plt.ylabel('True Value')
plt.plot([0, 100000], [0, 100000], 'k-', color = 'gray')
plt.show()
```

> **注意**
属性 **color** 的值 **gray** 用于生成灰度图。您可以使用其他颜色，如 **darkgreen**、**maroon** 等作为 **color** 参数的值来获取彩色图表。您也可以参考以下文档获取彩色图表和彩色输出的代码：http://packt.link/NOjgT。

结果应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_562_0.png)

**图 5.41：真实值与预测值**

从图中可以明显看出，预测值和实际值之间存在非常强的关联。这告诉我们，该模型在预测商店的收入值方面做得很好。一个相关值将量化这种关联。

9. 使用以下代码计算模型预测值与测试数据真实值之间的相关性：

```
np.corrcoef(model.predict(X_test), y_test)
```

相关性应约为 **0.91**。综合来看，这证实了您的模型在测试数据上也表现得非常好，因此可以可靠地用于新的、未见过的数据。

在这个活动中，您使用了线性回归来有效地创建一个模型，根据商店的年龄和位置信息预测其收入。该模型在未见过的测试数据上表现极其出色。利用从模型中获得的理解，公司可以预测任何商店的收入。更重要的是，这种理解可以帮助公司最佳地放置即将开设的商店，以最大化这些商店的收入。您现在已经看到，像线性回归这样易于实现的模型如何帮助解决业务问题。

### 第六章：评估回归模型的更多工具与技术

#### 活动 6.01：寻找预测营销活动响应的重要变量

**解决方案：**

执行以下步骤以实现本活动的目标：

1.  导入 **pandas**，从 **offer_responses.csv** 读取数据，并使用 **head** 函数查看数据的前五行：

```python
import pandas as pd

df = pd.read_csv('offer_responses.csv')
df.head()
```

> **注意**
>
> 请确保根据 CSV 文件在您系统上的位置更改路径（加粗部分）。如果您从存储 CSV 文件的同一目录运行 Jupyter notebook，则可以无需任何修改直接运行前面的代码。

您应该得到以下输出：

| | responses | offer_discount | offer_quality | offer_reach |
|---|---|---|---|---|
| 0 | 4151.0 | 26.0 | 10.257680 | 31344.0 |
| 1 | 3397.0 | 35.0 | 15.194380 | 24016.0 |
| 2 | 3274.0 | 21.0 | 13.971468 | 28832.0 |
| 3 | 3426.0 | 27.0 | 6.054338 | 26747.0 |
| 4 | 5745.0 | 42.0 | 16.801365 | 46968.0 |

图 6.22：offer_responses 数据的前五行

2.  从数据中提取目标变量（**y**）和预测变量（**X**）：

```python
X = df[['offer_quality',
        'offer_discount',
        'offer_reach']]

y = df['responses']
```

3.  从 **sklearn** 导入 **train_test_split**，并使用它将数据分割为训练集和测试集，使用 responses 作为 **y** 变量，所有其他变量作为预测（**X**）变量。为 **train_test_split** 使用 **random_state=10**：

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=10)
```

4.  从 **sklearn** 导入 **LinearRegression** 和 **mean_squared_error**。将模型拟合到训练数据（使用所有预测变量），获取模型在测试数据上的预测，并打印出在测试数据上计算的 RMSE：

```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

model = LinearRegression()
model.fit(X_train, y_train)

predictions = model.predict(X_test)

print('RMSE with all variables: ' + str(mean_squared_error(predictions, y_test)**0.5))
```

您将得到类似以下的输出：

```
RMSE with all variables: 966.2461828577945
```

5.  通过从 **X_train** 和 **X_test** 中删除 **offer_quality** 列来创建 **X_train2** 和 **X_test2**。使用 **X_train2** 和 **X_test2** 训练并评估模型的 RMSE：

```python
X_train2 = X_train.drop('offer_quality', axis=1)
X_test2 = X_test.drop('offer_quality', axis=1)

model = LinearRegression()
model.fit(X_train2, y_train)

predictions = model.predict(X_test2)

print('RMSE without offer quality: ' + str(mean_squared_error(predictions, y_test)**0.5))
```

您将得到以下输出：

```
RMSE without offer quality: 965.5346123758474
```

如您所见，通过删除 **offer_quality** 列，RMSE 下降了，这表明模型能够给出更准确的预测。这显示了模型性能和鲁棒性的提升，这是一个积极的信号。

6.  重复*步骤 5*中给出的说明，但这次删除的是 **offer_discount** 列，而不是 **offer_quality** 列：

```python
X_train3 = X_train.drop('offer_discount', axis=1)
X_test3 = X_test.drop('offer_discount', axis=1)

model = LinearRegression()
model.fit(X_train3, y_train)

predictions = model.predict(X_test3)

print('RMSE without offer discount: ' + str(mean_squared_error(predictions, y_test)**0.5))
```

您将得到以下输出：

```
RMSE without offer discount: 1231.6766556327284
```

7.  执行相同的步骤序列，但这次删除 **offer_reach** 列：

```python
X_train4 = X_train.drop('offer_reach', axis=1)
X_test4 = X_test.drop('offer_reach', axis=1)

model = LinearRegression()
model.fit(X_train4, y_train)

predictions = model.predict(X_test4)

print('RMSE without offer reach: ' + str(mean_squared_error(predictions, y_test)**0.5))
```

您将得到以下输出：

```
RMSE without offer reach: 1185.8456831644114
```

让我们总结一下目前获得的 RMSE 值：

| 变量 | RMSE 值 |
| :--- | :--- |
| 使用所有变量 | 966.2461828577945 |
| 不含 offer_quality | 965.5346123758474 |
| 不含 offer_discount | 1231.6766556327284 |
| 不含 offer_reach | 1185.8456831644114 |

图 6.23：RMSE 值汇总

您应该注意到，当从模型中移除 **offer_reach** 列或 **offer_discount** 列时，RMSE 上升了，但当移除 **offer_quality** 列时，RMSE 基本保持不变。RMSE 值的变化与被移除特征的重要性直接相关。

例如，如果 RMSE 下降，这意味着模型做出的预测更加准确。这进一步意味着新模型比原始模型更准确。同样，如果移除一个特征导致 RMSE 增加，这意味着预测值与原始值的差距变大，表明该特征很重要，不应该被移除。

这表明 **offer_quality** 列对模型的准确性没有贡献，可以安全地移除以简化模型。

#### 活动 6.02：使用 RFE 选择特征以预测客户消费

**解决方案：**

执行以下步骤以实现本活动的目标：

1.  导入 **pandas**，使用它读取 **customer_spend.csv** 中的数据，并使用 **head** 函数查看数据的前五行：

```python
import pandas as pd

df = pd.read_csv('customer_spend.csv')
df.head()
```

> **注意**
>
> 请确保根据 CSV 文件在您系统上的位置更改路径（加粗部分）。如果您从存储 CSV 文件的同一目录运行 Jupyter notebook，则可以无需任何修改直接运行前面的代码。

您应该得到以下输出：

| | cur_year_spend | prev_year_spend | days_since_last_purchase | days_since_first_purchase |
|---|---|---|---|---|
| 0 | 5536.46 | 1681.26 | 7 | 61 |
| 1 | 871.41 | 1366.74 | 12 | 34 |
| 2 | 2046.74 | 1419.38 | 10 | 81 |
| 3 | 4662.70 | 1561.21 | 12 | 32 |
| 4 | 3539.46 | 1397.60 | 17 | 72 |

图 6.24：customer_spend.csv 的前五行

> **注意**
>
> 上图并未包含 DataFrame 的所有列。该图仅用于演示目的。

2.  从数据中提取目标变量（**y**）和预测变量（**X**）：

```python
cols = df.columns[1:]
X = df[cols]

y = df['cur_year_spend']
```

3.  使用 **sklearn** 中的 **train_test_split** 将数据分割为训练集和测试集，设置 **random_state=100**，并使用 **cur_year_spend** 作为 **y** 变量：

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=100)
```

4.  从 **sklearn** 导入 **RFE**，并使用 **LinearRegression** 作为估计器。使用 **n_features_to_select = 3**，因为我们只想要前三个特征：

```python
from sklearn.feature_selection import RFE
rfe = RFE(estimator=LinearRegression(), n_features_to_select=3)
```

5.  接下来，在训练数据集上拟合 RFE（在上一步中创建）：

```python
rfe.fit(X_train, y_train)
```

您将能够看到以下输出：

```
RFE(estimator=LinearRegression(copy_X=True, fit_intercept=True,
n_jobs=None, normalize=False), n_features_to_select=3, step=1,
verbose=0)
```

> **注意**
>
> 输出可能因系统而异。

6.  打印 RFE 选择的列及其排名：

```python
for featureNum in range(X_train.shape[1]):
    # If feature was selected
    if rfe.support_[featureNum] == True:
        # Print feature name and rank
        print("Feature: {}, Rank: {}".format(X_train.columns[featureNum],
                      rfe.ranking_[featureNum]))
```

此代码的输出结果如下：

```
Feature: days_since_first_purchase, Rank: 1
Feature: total_transactions, Rank: 1
Feature: engagement_score, Rank: 1
```

请注意，RFE 仅选择了三个特征，并且所有这些特征的排名均为 **1**，这意味着 RFE 认为这三个特征同等重要。

7.  使用上一步的信息，创建一个仅包含 RFE 所选列的精简数据集：

```
X_train_reduced = X_train[X_train.columns[rfe.support_]]
X_test_reduced = X_test[X_train.columns[rfe.support_]]
```

8.  接下来，使用精简后的训练数据集来拟合一个新的线性回归模型：

```
rfe_model = LinearRegression()
rfe_model.fit(X_train_reduced,y_train)
```

你将得到以下输出：

```
LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None,
normalize=False)
```

> **注意**
输出结果可能因系统而异。

9.  从 **sklearn** 中导入 **mean_squared_error**，并使用它来计算线性回归模型在测试数据上的 RMSE：

```
from sklearn.metrics import mean_squared_error

rfe_predictions = rfe_model.predict(X_test_reduced)
print(mean_squared_error(rfe_predictions, y_test)**0.5)
```

输出结果应为 **1075.9083016269915**。

#### 活动 6.03：基于人口统计数据构建最佳客户消费回归模型

**解决方案：**

执行以下步骤以实现活动目标：

1.  导入 **pandas**，将 **spend_age_income_ed.csv** 中的数据读入 DataFrame，并使用 **head** 函数查看数据的前五行：

```
import pandas as pd

df = pd.read_csv('spend_age_income_ed.csv')
df.head()
```

> **注意**
请确保根据 CSV 文件在你系统上的位置更改路径（在前面的代码片段中加粗显示）。如果你从 CSV 文件所在的同一目录运行 Jupyter notebook，则无需任何修改即可运行前面的代码。

你应该得到以下输出：

| | spend | age | income | years_of_education |
|---|---|---|---|---|
| 0 | 3304.0 | 36.0 | 45125.0 | 12 |
| 1 | 3709.0 | 43.0 | 41695.0 | 10 |
| 2 | 3305.0 | 47.0 | 39253.0 | 17 |
| 3 | 2170.0 | 33.0 | 32384.0 | 13 |
| 4 | 2113.0 | 30.0 | 33182.0 | 10 |

图 6.25：spend_age_income_ed 数据的前五行

2.  从数据中提取目标变量（**y**）和预测变量（**X**）：

```
X = df[['age','income','years_of_education']]
y = df['spend']
```

3.  执行训练集-测试集划分，设置 **random_state=10**：

```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, random_state = 10)
```

4.  将线性回归模型拟合到训练数据：

```
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train,y_train)
```

你将得到以下输出：

```
LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None,
                normalize=False)
```

> **注意**
输出结果可能因系统而异。

5.  将两个回归树模型拟合到数据，一个设置 **max_depth=2**，另一个设置 **max_depth=5**：

```
from sklearn.tree import DecisionTreeRegressor

max2_tree_model = DecisionTreeRegressor(max_depth=2)
max2_tree_model.fit(X_train,y_train)

max5_tree_model = DecisionTreeRegressor(max_depth=5)
max5_tree_model.fit(X_train,y_train)
```

你将得到以下输出：

```
DecisionTreeRegressor(ccp_alpha=0.0, criterion='mse', max_depth=5,
                      max_features=None, max_leaf_nodes=None,
                      min_impurity_decrease=0.0, min_impurity_split=None,
                      min_samples_leaf=1, min_samples_split=2,
                      min_weight_fraction_leaf=0.0, presort='deprecated',
                      random_state=None, splitter='best')
```

> **注意**
输出结果可能因系统而异。

6.  将两个随机森林模型拟合到数据，一个设置 **max_depth=2**，另一个设置 **max_depth=5**，两者均使用 **random_state=10**：

```
from sklearn.ensemble import RandomForestRegressor

max2_forest_model = RandomForestRegressor(max_depth=2,
                                        random_state=10)
max2_forest_model.fit(X_train, y_train)

max5_forest_model = RandomForestRegressor(max_depth=5,
                                        random_state=10)
max5_forest_model.fit(X_train, y_train)
```

你将得到以下输出：

```
RandomForestRegressor(bootstrap=True, criterion='mse', max_depth=5,
                      max_features='auto', max_leaf_nodes=None,
                      min_impurity_decrease=0.0, min_impurity_split=None,
                      min_samples_leaf=1, min_samples_split=2,
                      min_weight_fraction_leaf=0.0, n_estimators=10, n_jobs=1,
                      oob_score=False, random_state=10, verbose=0,
                      warm_start=False)
```

> **注意**
输出结果可能因系统而异。

7.  计算并打印所有五个模型在测试数据上的 RMSE：

```
from sklearn.metrics import mean_squared_error

linear_predictions = model.predict(X_test)
print('Linear model RMSE: ' +
        str(mean_squared_error(linear_predictions, y_test)**0.5))

max2_tree_predictions = max2_tree_model.predict(X_test)
print('Tree with max depth of 2 RMSE: ' +
        str(mean_squared_error(max2_tree_predictions, y_test)**0.5))

max5_tree_predictions = max5_tree_model.predict(X_test)
print('Tree with max depth of 5 RMSE: ' +
        str(mean_squared_error(max5_tree_predictions, y_test)**0.5))

max2_forest_predictions = max2_forest_model.predict(X_test)
print('Random Forest with max depth of 2 RMSE: ' +
        str(mean_squared_error(max2_forest_predictions,
                              y_test)**0.5))

max5_forest_predictions = max5_forest_model.predict(X_test)
print('Random Forest with max depth of 5 RMSE: ' +
        str(mean_squared_error(max5_forest_predictions,
                              y_test)**0.5))
```

运行前面的代码后，你将得到以下输出：

```
Linear model RMSE: 348.19771532747865
Tree with max depth of 2 RMSE: 268.51069264082935
Tree with max depth of 5 RMSE: 125.53257106419696
Random Forest with max depth of 2 RMSE: 266.45844988320863
Random Forest with max depth of 5 RMSE: 115.2014058797442
```

你可以看到，对于这个特定问题，最大深度为 5 的随机森林在我们尝试的模型中表现最佳，因为它的 RMSE 在五个回归模型中最低。这与我们在上一个练习中的观察结果相似。这进一步表明了在非线性数据情况下，基于树的模型相对于线性回归模型的优势。

通常，尝试几种不同类型的模型和参数值（例如，最大深度）是很好的，以确保你获得能够很好地捕捉数据中关系的模型。

### 第 7 章：监督学习：预测客户流失

#### 活动 7.01：执行 OSEMN 中的 OSE 技术

**解决方案：**

1.  导入必要的库：

```
# 移除警告
import warnings
warnings.filterwarnings('ignore')
# 导入必要的包
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

2.  从 https://packt.link/80blQ 下载数据集，并将其保存为 **Telco_Churn_Data.csv**。确保从与数据集相同的文件夹中运行 notebook。

3.  创建一个名为 **data** 的 DataFrame，并使用 pandas 的 **read.csv** 方法读取数据集。查看 DataFrame 的前几行：

```
data= pd.read_csv(r'Telco_Churn_Data.csv')
data.head(5)
```

> **注意**
请确保根据 CSV 文件在你系统上的位置更改路径（在前面的代码片段中加粗显示）。如果你从 CSV 文件所在的同一目录运行 Jupyter notebook，则无需任何修改即可运行前面的代码。

代码将产生以下输出：

| | 目标流失 | 目标代码 | 当前账单金额 | 平均通话次数 | 工作日平均通话次数 | 账户年龄 | 月环比增长率 | 账户套餐子类型 | 投诉代码 | 平均逾期天数 | 当前技术支持投诉 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 未流失 | 0 | 14210 | 17950.000000 | 30297.0000 | 24 | -0.334193 | 金卡 | 账单问题 | 6.2 | 0 |
| 1 | 流失 | 1 | 14407 | 0.000000 | 0.0000 | 28 | 0.000000 | 银卡 | 搬家 | 1.0 | 0 |
| 2 | 流失 | 1 | 12712 | 204.666667 | 10393.6667 | 23 | 0.000000 | 金卡 | 账单问题 | 17.6 | 0 |
| 3 | 未流失 | 0 | 13807 | 15490.333300 | 41256.3333 | 39 | 0.148986 | 银卡 | 账单问题 | 0.0 | 0 |
| 4 | 未流失 | 0 | 3805 | 5075.000000 | 12333.3333 | 23 | -0.686047 | 金卡 | 账单问题 | 3.8 | 0 |

图 7.61：Telco_Churn_Data.csv 的前五行

> **注意**
上图并未包含 DataFrame 的所有列。
该图仅用于演示目的。

4.  检查数据的长度和形状：

```
len(data)
data.shape
```

长度应为 **4708**，形状应为 **(4708, 15)**。

5.  使用以下命令检查数据集中是否存在任何缺失值：

```
data.isnull().values.any()
```

这将返回 **True**，意味着存在缺失值。

6.  使用 **info** 方法检查每一列的缺失值：

```
data.info()
```

这将产生以下输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 4708 entries, 0 to 4707
Data columns (total 15 columns):
 #   Column                    Non-Null Count  Dtype  
---  ------                    --------------  -----  
 0   Target Churn              4708 non-null   object 
 1   Target Code               4708 non-null   int64  
 2   Current Bill Amt          4708 non-null   int64  
 3   Avg Calls                 4708 non-null   float64
 4   Avg Calls Weekdays        4708 non-null   float64
 5   Account Age               4708 non-null   int64  
 6   Percent Increase MOM      4708 non-null   float64
 7   Acct Plan Subtype         4708 non-null   object 
 8   Complaint Code            4701 non-null   object 
 9   Avg Days Delinquent       4708 non-null   float64
 10  Current TechSupComplaints 4708 non-null   int64  
 11  Current Days OpenWorkOrders 4708 non-null float64
 12  Equipment Age             4708 non-null   int64  
 13  Condition of Current Handset 4264 non-null float64
 14  Avg Hours WorkOrderOpenned 4708 non-null  float64
dtypes: float64(7), int64(5), object(3)
memory usage: 551.8+ KB
```

图 7.62：data.info 的输出

你可以看到，只有两列，**当前手机状况** 和 **投诉代码**，存在缺失值。

7.  将列名中的所有空格转换为 _；例如，将 **目标代码** 重命名为 **目标_代码**：

```
data.columns=data.columns.str.replace(' ','_')
```

8.  接下来，通过首先创建一个具有正确拼写（**平均工单处理时长**）的新列，然后删除原始列，来修复 **平均工单处理时长** 列中的拼写错误。

```
# 修复平均工单处理时长列中的拼写错误
data['Avg_Hours_WorkOrderOpened'] = data['Avg_Hours_WorkOrderOpenned']
# 让我们删除旧列（有拼写错误的）
data.drop(["Avg_Hours_WorkOrderOpenned"],axis=1,inplace=True)
```

9.  接下来，获取数据集中所有列的列表：

```
data.columns
```

你应该得到以下输出：

```
Index(['Target_Churn', 'Target_Code', 'Current_Bill_Amt', 'Avg_Calls',
       'Avg_Calls_Weekdays', 'Account_Age', 'Percent_Increase_MOM',
       'Acct_Plan_Subtype', 'Complaint_Code', 'Avg_Days_Delinquent',
       'Current_TechSupComplaints', 'Current_Days_OpenWorkOrders',
       'Equipment_Age', 'Condition_of_Current_Handset',
       'Avg_Hours_WorkOrderOpened'],
      dtype='object')
```

图 7.63：数据集中的列

请注意，所有带空格的列名现在都已修改，并且 **平均工单处理时长** 列中的拼写错误也已修复，正如我们所期望的那样。

10. 使用以下命令检查数据的描述性统计信息：

```
data.describe()
```

代码将产生以下输出：

| | 目标_代码 | 当前账单金额 | 平均通话次数 | 工作日平均通话次数 | 账户年龄 |
|---|---|---|---|---|---|
| count | 4708.000000 | 4708.000000 | 4708.000000 | 4708.000000 | 4708.000000 |
| mean | 0.485769 | 19828.815845 | 9269.690314 | 38127.994973 | 26.079652 |
| std | 0.499851 | 17204.510108 | 10437.339850 | 39172.244943 | 7.149933 |
| min | 0.000000 | -690.000000 | 0.000000 | 0.000000 | 15.000000 |
| 25% | 0.000000 | 12288.000000 | 2602.250002 | 13031.250025 | 20.000000 |
| 50% | 0.000000 | 15254.000000 | 6396.333330 | 26765.833350 | 25.000000 |
| 75% | 1.000000 | 22799.000000 | 12250.499975 | 50061.416675 | 32.000000 |
| max | 1.000000 | 325127.000000 | 181786.000000 | 374457.667000 | 40.000000 |

图 7.64：describe 函数的输出

> **注意**

上图并未包含 DataFrame 的所有列。该图仅用于演示目的。

11. 检查分类变量的描述性统计信息：

```
data.describe(include='object')
```

此代码将生成以下输出。请注意，**未流失** 的频率大约是总数的一半，这意味着数据集中没有显著的类别不平衡问题：

| | 目标_流失 | 账户_套餐_子类型 | 投诉_代码 |
|---|---|---|---|
| count | 4708 | 4708 | 4701 |
| unique | 2 | 2 | 6 |
| top | 未流失 | 银卡 | 账单问题 |
| freq | 2421 | 3914 | 2908 |

图 7.65：describe 函数的输出

12. 将 **目标_代码**、**当前_手机_状况** 和 **当前_技术支持_投诉** 列的数据类型从连续型更改为分类对象类型。这样做是为了将它们转换为分类特征，因为它们只有不同的值：

```
data['Target_Code']=data.Target_Code.astype('object')
data['Condition_of_Current_Handset']=data.Condition_of_Current_Handset.astype('object')
data['Current_TechSupComplaints']=data.Current_TechSupComplaints.astype('object')
data['Target_Code']=data.Target_Code.astype('int64')
data.describe(include='object')
```

这将产生以下输出：

| | 目标_流失 | 账户_套餐_子类型 | 投诉_代码 | 当前_技术支持_投诉 | 当前_手机_状况 |
|---|---|---|---|---|---|
| count | 4708 | 4708 | 4701 | 4708 | 4264.0 |
| unique | 2 | 2 | 6 | 11 | 3.0 |
| top | 未流失 | 银卡 | 账单问题 | 0 | 1.0 |
| freq | 2421 | 3914 | 2908 | 3589 | 4186.0 |

图 7.66：分类变量的 describe 函数输出

13. 检查缺失值的百分比，然后用最常出现的值填充 **投诉_代码** 和 **当前_手机_状况** 的值：

```
round(data.isnull().sum()/len(data)*100,2)
```

你应该得到以下输出。请注意，**当前_手机_状况** 列中大约有 9.43% 的缺失值。另一方面，**投诉_代码** 列只有 0.15% 的缺失值：

```
Target_Churn                    0.00
Target_Code                     0.00
Current_Bill_Amt                0.00
Avg_Calls                       0.00
Avg_Calls_Weekdays              0.00
Account_Age                     0.00
Percent_Increase_MOM            0.00
Acct_Plan_Subtype               0.00
Complaint_Code                  0.15
Avg_Days_Delinquent             0.00
Current_TechSupComplaints       0.00
Current_Days_OpenWorkOrders     0.00
Equipment_Age                   0.00
Condition_of_Current_Handset    9.43
Avg_Hours_WorkOrderOpened       0.00
dtype: float64
```

图 7.67：检查各列缺失值的百分比

14. 既然我们知道了各列缺失值的百分比，我们就可以通过用相应列中最常出现的值替换这些缺失值来填充它们。首先，找出两个存在缺失值的列中不同值的频率：

```
data.Complaint_Code.value_counts()
```

你应该得到以下输出。如你所见，该列中最常出现的值是**计费问题**：

```
Billing Problem          2908
Call Quality             1070
Moving                    511
Check Account             195
Inaccurate Sales Inf       13
Pricing                     4
Name: Complaint_Code, dtype: int64
```

图 7.68：检查 Complaint_Code 列中的缺失值

15. 接下来，查找 **Condition_of_Current_Handset** 列中值的频率：

```
data.Condition_of_Current_Handset.value_counts()
```

你应该得到以下输出。请注意，**1.0** 在该列中出现最频繁：

```
1.0    4186
2.0      74
3.0       4
Name: Condition_of_Current_Handset, dtype: int64
```

图 7.69：检查 Condition_of_Current_Handset 列中的缺失值

16. 既然你已经知道了这两列中最常出现的值，可以使用以下代码将缺失值替换为这些值：

```
data['Complaint_Code']=data['Complaint_Code']\n                        .fillna(value='Billing Problem')
data['Condition_of_Current_Handset']=\ndata['Condition_of_Current_Handset'].fillna(value=1)
data['Condition_of_Current_Handset']=\ndata.Condition_of_Current_Handset.astype('object')
```

17. 首先通过探索客户 **Target_Churn** 变量来进行数据探索。首先查找该列中不同值的频率：

```
data['Target_Churn'].value_counts(0)
```

这将给出以下输出。

```
No Churn    2421
Churn       2287
Name: Target_Churn, dtype: int64
```

**图 7.70：该列中不同值的频率**

请注意，这些值的频率相似，表明数据集中不存在类别不平衡。

18. 查找百分比形式的频率，这是一种更好的呈现和分析值的方式：

```
data['Target_Churn'].value_counts(1)*100
```

这将给出以下输出：

```
No Churn    51.42311
Churn       48.57689
Name: Target_Churn, dtype: float64
```

**图 7.71：该列中不同值的频率百分比**

同样，你可以看到这些值的出现百分比大致相同。

19. 最后，通过按 **Target_Churn** 列对数据进行分组，比较流失客户与未流失客户的数据：

```
summary_churn = data.groupby('Target_Churn')
summary_churn.mean()
```

这将给出以下输出。这有助于理解哪些列在 **Churn** 和 **No Churn** 值上存在显著差异。例如，**Avg_Hours_WorkOrderOpened** 在两种情况下具有相似的值。另一方面，**Avg_Days_Delinquent** 在 **Churn** 中更高。这些推断可以帮助营销分析师对给定客户的行为提出某些假设陈述：

| | Target_Code | Current_Bill_Amt | Avg_Calls | Avg_Calls_Weekdays | Account_Age |
|---|---|---|---|---|---|
| **Target_Churn** | | | | | |
| **Churn** | 1.0 | 20182.709226 | 9348.878298 | 37524.030899 | 25.418452 |
| **No Churn** | 0.0 | 19494.510120 | 9194.885309 | 38698.530221 | 26.704254 |

图 7.72：流失客户与未流失客户的数据比较

> **注意**

上图并未包含 DataFrame 的所有列。该图仅用于演示目的。

20. 查找不同变量之间的相关性：

```
corr = data.corr()
plt.figure(figsize=(15,8))
sns.heatmap(corr, \n            xticklabels=corr.columns.values, \n            yticklabels=corr.columns.values,annot=True,\n            cmap='Greys_r')
corr
```

> **注意**

**cmap** 属性的 **Grey_r** 值用于以灰度生成图表。你可以移除此属性以获取彩色图表。代码将如下所示：

```python
sns.heatmap(corr, \n            xticklabels=corr.columns.values,\n            yticklabels=corr.columns.values,\n            annot=True)
```

你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

这将给出以下结果：

![](img/389bbabc92eedb1411d3fb01f85446d7_584_0.png)

从图中，你会观察到 **Avg_Calls_Weekdays** 和 **Avg_Calls** 高度相关，因为它们都代表同一件事——平均通话次数。**Current_Bill_Amt** 似乎与这两个变量都相关，这是预料之中的，因为你拨打的电话越多，你的账单就越高。

21. 接下来，执行单变量和双变量分析。以下是单变量分析：

```
f, axes = plt.subplots(ncols=3, figsize=(15, 6))
sns.distplot(data.Avg_Calls_Weekdays, kde=True, \n            color="gray", \n            ax=axes[0]).set_title('Avg_Calls_Weekdays')
axes[0].set_ylabel('No of Customers')
sns.distplot(data.Avg_Calls, kde=True, color="gray", \n            ax=axes[1]).set_title('Avg_Calls')
axes[1].set_ylabel('No of Customers')
sns.distplot(data.Current_Bill_Amt, kde=True, color="gray", \n            ax=axes[2]).set_title('Current_Bill_Amt')
axes[2].set_ylabel('No of Customers')
```

> **注意**
**color** 属性的 **gray** 值用于以灰度生成图表。你可以使用其他颜色，例如 **darkgreen**、**maroon** 等，作为 **color** 参数的值来获取彩色图表。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你应该得到以下输出。请忽略任何警告：

![](img/389bbabc92eedb1411d3fb01f85446d7_586_0.png)

22. 现在，执行双变量分析。

绘制 `Complaint_Code` 与 `Target_Churn` 关系图的代码如下：

```
plt.figure(figsize=(17,10))
p=sns.countplot(y="Complaint_Code", hue='Target_Churn', \n                data=data, palette="Greys_r")
legend = p.get_legend()
legend_txt = legend.texts
legend_txt[0].set_text("No Churn")
legend_txt[1].set_text("Churn")
p.set_title('Customer Complaint Code Distribution')
```

你应该得到如下输出：

> **注意**
**palette** 属性的 **Greys_r** 值用于以灰度生成图表。你可以使用 **palette="Set2"** 来获取彩色条形图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

![](img/389bbabc92eedb1411d3fb01f85446d7_587_0.png)

**图 7.75：双变量分析**

从该图中，你会观察到通话质量和计费问题是客户流失的两个主要原因。

绘制 **Acct_Plan_Subtype** 与 **Target_Churn** 关系图的代码如下：

```
plt.figure(figsize=(15,4))
p=sns.countplot(y="Acct_Plan_Subtype", hue='Target_Churn', \n                data=data,palette="Greys_r")
legend = p.get_legend()
legend_txt = legend.texts
legend_txt[0].set_text("No Churn")
legend_txt[1].set_text("Churn")
p.set_title('Customer Acct_Plan_Subtype Distribution')
```

你应该得到以下结果：

![](img/389bbabc92eedb1411d3fb01f85446d7_588_0.png)

**图 7.76：Acct_Plan_Subtype 与 Target_Churn 的关系图**

从上图中，我们可以推断出，来自 Gold 计划的客户中有更大比例的人流失了。这可能表明需要审查 Gold 计划，以了解为什么客户在该计划下的流失率更高。

绘制 **Current_TechSupComplaints** 与 **Target_Churn** 关系图的代码如下：

```
plt.figure(figsize=(15,4))
p=sns.countplot(y="Current_TechSupComplaints", hue='Target_Churn', \n                data=data,palette="Greys_r")
legend = p.get_legend()
legend_txt = legend.texts
legend_txt[0].set_text("No Churn")
legend_txt[1].set_text("Churn")
p.set_title('Customer Current_TechSupComplaints Distribution')
```

你应该得到以下结果：

![](img/389bbabc92eedb1411d3fb01f85446d7_589_0.png)

**图 7.77：Current_TechSupComplaints 与 Target_Churn 的关系图**

从上图中，正如预期的那样，我们可以看到零技术投诉的 **No Churn** 计数最高。此外，对于所有非零技术投诉，流失客户的数量都高于未流失客户。

绘制 **Avg_Days_Delinquent** 与 **Target_Code** 关系图的代码如下：

```
plt.figure(figsize=(15,4))
ax=sns.kdeplot(data.loc[(data['Target_Code'] == 0), \n                        'Avg_Days_Delinquent'] , \n              color=sns.color_palette("Greys_r")[0],\n              shade=True,label='no churn',\n              linestyle='--')
ax=sns.kdeplot(data.loc[(data['Target_Code'] == 1),\n                        'Avg_Days_Delinquent'] , \n              color=sns.color_palette("Greys_r")[1],\n              shade=True, label='churn')
ax.set(xlabel='Average No of Days Deliquent/Defaulted \n       from paying', ylabel='Frequency')
plt.title('Average No of Days Deliquent/Defaulted from \n          paying - churn vs no churn')
plt.legend()
```

#### 活动 7.02：执行 OSEMN 流程中的 MN 技术

**解决方案：**

1.  导入 **RandomForestClassifier**、**train_test_split** 和 **numpy** 库：

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
import numpy as np
```

2.  对列进行编码，将连续列转换为分类列，然后显示数据集的前五行：

```python
data["Acct_Plan_Subtype"] = data["Acct_Plan_Subtype"]\
    .astype('category').cat.codes
data["Complaint_Code"] = data["Complaint_Code"]\
    .astype('category').cat.codes
data[["Acct_Plan_Subtype","Complaint_Code"]].head()
```

上述代码将生成以下输出：

| | Acct_Plan_Subtype | Complaint_Code |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 1 | 4 |
| 2 | 0 | 0 |
| 3 | 1 | 0 |
| 4 | 0 | 0 |

**图 7.81：将连续列转换为分类列后查看 DataFrame 的前五列**

3.  将数据拆分为训练集和测试集：

```python
target = 'Target_Code'
X = data.drop(['Target_Code','Target_Churn'], axis=1)
y = data[target]
X_train, X_test, y_train, y_test = train_test_split\
    (X, y, test_size=0.15, \
     random_state=123, stratify=y)
```

4.  使用随机森林分类器进行特征选择。为此，首先在数据集上拟合一个随机森林分类器，然后获取特征重要性。借助条形图绘制特征重要性：

```python
forest=RandomForestClassifier(n_estimators=500,random_state=1)
forest.fit(X_train,y_train)

importances=forest.feature_importances_
features = data.drop(['Target_Code','Target_Churn'],axis=1)\
    .columns
indices = np.argsort(importances)[::-1]
plt.figure(figsize=(15,4))
plt.title("Feature importances using Random Forest")
plt.bar(range(X_train.shape[1]), importances[indices],\
        color='gray', align='center')
plt.xticks(range(X_train.shape[1]), features[indices], \
           rotation='vertical', fontsize=15)
plt.xlim([-1, X_train.shape[1]])
plt.show()
```

> **注意**
> **color** 属性的 **gray** 值用于生成灰度图。你可以使用 **red**、**r** 等值作为 **color** 参数的值来获取彩色图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

上述代码将生成以下条形图：

![](img/389bbabc92eedb1411d3fb01f85446d7_594_0.png)

**图 7.82：使用随机森林的特征重要性**

5.  导入 **statsmodels** 库，并使用它在前七个特征（基于上一步计算的特征重要性）上拟合一个逻辑回归模型：

```python
import statsmodels.api as sm
top7_features = ['Avg_Days_Delinquent','Percent_Increase_MOM',\
                 'Avg_Calls_Weekdays','Current_Bill_Amt',\
                 'Avg_Calls','Complaint_Code','Account_Age']
logReg = sm.Logit(y_train, X_train[top7_features])
logistic_regression = logReg.fit()
```

6.  找出逻辑回归模型的参数：

```python
logistic_regression.summary
logistic_regression.params
```

代码将生成以下输出。请注意，**Avg_Days_Delinquent** 具有最高的系数，表明它对目标变量的影响最大：

```
Avg_Days_Delinquent      1.109226e-01
Percent_Increase_MOM    -3.922044e-01
Avg_Calls_Weekdays      -3.315366e-06
Current_Bill_Amt        -2.385475e-07
Avg_Calls               -1.817086e-06
Complaint_Code          -2.083688e-01
Account_Age             -4.794911e-02
dtype: float64
```

**图 7.83：逻辑回归模型的参数**

7.  创建一个函数来计算给定客户属性的目标值。该函数将计算每个属性/变量与其对应系数的乘积之和：

```python
coef = logistic_regression.params

def y (coef, Avg_Days_Delinquent, Percent_Increase_MOM, \
      Avg_Calls_Weekdays, Current_Bill_Amt, Avg_Calls, \
      Complaint_Code, Account_Age): return coef[0]\
      *Avg_Days_Delinquent\
      +coef[1]\
      *Percent_Increase_MOM\
      +coef[2]\
      *Avg_Calls_Weekdays\
      +coef[3]\
      *Current_Bill_Amt\
      +coef[4]\
      *Avg_Calls\
      +coef[5]\
      *Complaint_Code\
      +coef[6]\
      *Account_Age
```

8.  将给定的客户属性输入函数以获得输出。请注意，我们使用 sigmoid 计算来获得概率：

**Avg_Days_Delinquent:** 40
**Percent_Increase_MOM:** 5
**Avg_Calls_Weekdays:** 39000
**Current_Bill_Amt:** 12000
**Avg_Calls:** 9000
**Complaint_Code:** 0
**Account_Age:** 17

使用以下代码：

```python
import numpy as np
y1 = y(coef, 40, 5, 39000,12000,9000,0,17)
p = np.exp(y1) / (1+np.exp(y1))
p
```

上述代码将给出给定客户流失的概率为 **0.8193916658925812** 或 **81.94%**。

在本活动中，我们首先训练了一个随机森林分类器来计算特征重要性。基于特征重要性，选择了前七个特征来拟合一个逻辑回归模型，然后用于预测给定客户的流失概率。在现实场景中，OSEMN 流程中的步骤也将保持不变。

### 第八章：微调分类算法

#### 活动 8.01：实现不同的分类算法

解决方案：

1.  导入逻辑回归库：

```python
from sklearn.linear_model import LogisticRegression
```

2.  拟合模型：

```python
clf_logistic = LogisticRegression(random_state=0, solver='lbfgs') \
    .fit(X_train[top7_features], y_train)
clf_logistic
```

上述代码将产生以下输出：

```
LogisticRegression(random_state=0)
```

3.  评估模型：

```python
clf_logistic.score(X_test[top7_features], y_test)
```

你将得到以下输出：**0.7454031117397454**。

这表明逻辑回归模型的准确率为74.5%，这是一个中等水平的准确率，但可以作为你可预期的最低准确率的良好估计。

4.  导入 **svm** 库：

```python
from sklearn import svm
```

5.  按如下方式缩放训练和测试数据：

```python
from sklearn.preprocessing import MinMaxScaler
scaling = MinMaxScaler(feature_range=(-1, 1)) \
    .fit(X_train[top7_features])
X_train_svm = scaling.transform(X_train[top7_features])
X_test_svm = scaling.transform(X_test[top7_features])
```

6.  拟合模型：

```python
clf_svm = svm.SVC(kernel='linear', C=1)
clf_svm.fit(X_train_svm, y_train)
```

上述代码将产生以下输出：

```
SVC(C=1, kernel='linear')
```

7.  评估模型：

```python
clf_svm.score(X_test_svm, y_test)
```

这将产生以下输出：**0.7637906647807637**。

这表明SVM分类器的表现优于逻辑回归模型，这是符合预期的。

8.  导入决策树库：

```python
from sklearn import tree
```

9.  拟合模型：

```python
clf_decision = tree.DecisionTreeClassifier()
clf_decision.fit(X_train[top7_features], y_train)
```

上述代码将产生以下输出：

```
DecisionTreeClassifier()
```

> **注意**
> 输出在你的系统上可能会略有不同。

10. 评估模型：

```python
clf_decision.score(X_test[top7_features], y_test)
```

这将产生大约 **0.751060820367751** 的输出。虽然这个准确率优于逻辑回归模型，但低于SVM分类器的准确率。这是一个需要注意的重要事项——更强大的模型并不总是能保证更好的性能。因此，最好尝试不同的分类器，然后选择最佳的一个。

11. 导入随机森林库：

```python
from sklearn.ensemble import RandomForestClassifier
```

12. 拟合模型：

```python
clf_random = RandomForestClassifier(n_estimators=20, \
                                    max_depth=None, \
                                    min_samples_split=7, \
                                    random_state=0)
clf_random.fit(X_train[top7_features], y_train)
```

上述代码将产生以下输出：

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

> **注意**
> 输出在你的系统上可能会略有不同。

13. 评估模型：

```python
clf_random.score(X_test[top7_features], y_test)
```

上述代码将产生 **0.8104667609618105** 的准确率，这远优于使用其他分类器获得的准确率。

从结果中，你可以得出结论：随机森林的表现优于其他所有算法，而逻辑回归的准确率最低。在本章的后续部分，你将了解为什么准确率不是衡量模型性能的正确方法。

#### 活动 8.02：调整和优化模型

解决方案：

1.  将七个特征中的五个，即 **Avg_Calls_Weekdays**、**Current_Bill_Amt**、**Avg_Calls**、**Account_Age** 和 **Avg_Days_Delinquent**，存储在一个名为 **top5_features** 的变量中。将另外两个特征 **Percent_Increase_MOM** 和 **Complaint_Code** 存储在一个名为 **top2_features** 的变量中：

```python
from sklearn import preprocessing
## 要转换的特征
top5_features = ['Avg_Calls_Weekdays', 'Current_Bill_Amt', \
                 'Avg_Calls', 'Account_Age', 'Avg_Days_Delinquent']
## 剩余的特征
top2_features = ['Percent_Increase_MOM', 'Complaint_Code']
```

2.  使用 **StandardScaler** 标准化这五个特征：

```python
scaler = preprocessing.StandardScaler() \
                            .fit(X_train[top5_features])
X_train_scalar = pd.DataFrame \
                (scaler.transform(X_train[top5_features]), \
                 columns=X_train[top5_features].columns)
X_test_scalar = pd.DataFrame \
                (scaler.transform(X_test[top5_features]), \
                 columns=X_test[top5_features].columns)
```

3.  创建一个名为 **X_train_scalar_combined** 的变量，将标准化的五个特征与未标准化的两个特征（**Percent_Increase_MOM** 和 **Complaint_Code**）组合起来：

```python
X_train_scalar_combined = pd.concat([X_train_scalar, \
                                     X_train[top2_features] \
                                     .reset_index(drop=True)], \
                                     axis=1, sort=False)
```

4.  对测试数据（**X_test_scalar_combined**）应用相同的标量标准化：

```python
X_test_scalar_combined = pd.concat([X_test_scalar, \
                                    X_test[top2_features] \
                                    .reset_index(drop=True)], \
                                    axis=1, sort=False)
```

5.  拟合随机森林模型：

```python
clf_random.fit(X_train_scalar_combined, y_train)
```

这将产生以下输出：

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

6.  评估随机森林模型：

```python
clf_random.score(X_test_scalar_combined, y_test)
```

这将产生 **0.8118811881188119** 的准确率。这比你在 *活动 8.01：实现不同的分类算法* 中获得的准确率有所提高。

> **注意**
> 请注意，获得的输出可能存在微小差异。例如，准确率等指标可能在5%到10%之间波动。同样，拟合模型的输出可能比书中呈现的要短得多。这些变化是可以接受的，可能由多种原因引起，包括你使用的库版本差异、运行代码的操作系统差异等。

7.  导入网格搜索库并使用给定的参数：

```python
from sklearn.model_selection import GridSearchCV
from sklearn.model_selection import StratifiedKFold
parameters = [{'min_samples_split': [9, 10], \
              'n_estimators': [100, 150, 160], \
              'max_depth': [5, 7]}]
```

8.  使用分层K折交叉验证的网格搜索来找出最佳参数：

```python
clf_random_grid = GridSearchCV(RandomForestClassifier(), \
                               parameters, cv=StratifiedKFold \
                               (n_splits=3))

clf_random_grid.fit(X_train_scalar_combined, y_train)
```

上述代码将产生以下输出：

```
GridSearchCV(cv=StratifiedKFold(n_splits=3, random_state=None, shuffle=False),
            estimator=RandomForestClassifier(),
            param_grid=[{'max_depth': [5, 7], 'min_samples_split': [9, 10],
                         'n_estimators': [100, 150, 160]}])
```

图 8.59：寻找最佳参数

> **注意**
> 输出在你的系统上可能会略有不同。

9.  打印最佳分数和最佳参数：

```python
print('best score train:', clf_random_grid.best_score_)
print('best parameters train: ', clf_random_grid.best_params_)
```

这将产生以下分数和参数列表：

```
best score train: 0.800047650593308
best parameters train:  {'max_depth': 7, 'min_samples_split': 9,
'n_estimators': 160}
```

图 8.60：打印最佳分数和最佳参数

10. 使用测试数据评估模型：

```python
clf_random_grid.score(X_test_scalar_combined, y_test)
```

你将获得大约 **0.82826025459688826** 的分数，这甚至高于你使用网格搜索得到的结果。这主要是因为使用随机网格搜索，你能够通过检查随机值（而不是每一个值）来搜索更多超参数的最佳值，而后者将花费大量的时间和资源。

#### 活动 8.03：模型比较

解决方案：

1.  导入所需的库：

```python
from sklearn.metrics import classification_report, \
                            confusion_matrix, accuracy_score
from sklearn import metrics
```

2.  使用网格搜索获得的参数拟合随机森林分类器：

```python
clf_random_grid = RandomForestClassifier(n_estimators=100, \
                                        max_depth=7,
                                        min_samples_split=10, \
                                        random_state=0)
clf_random_grid.fit(X_train_scalar_combined, y_train)
```

上述代码执行后将产生以下输出：

```
RandomForestClassifier(max_depth=7, min_samples_split=10, random_state=0)
```

> **注意**
> 输出在你的系统上可能会略有不同。

3.  在标准化的标量测试数据 **X_test_scalar_combined** 上进行预测：

```python
y_pred = clf_random_grid.predict(X_test_scalar_combined)
```

4.  拟合分类报告：

```python
target_names = ['No Churn', 'Churn']
print(classification_report(y_test, y_pred, \
                           target_names=target_names))
```

上述代码将生成以下分类报告：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| No Churn | 0.85 | 0.80 | 0.82 | 364 |
| Churn | 0.80 | 0.85 | 0.82 | 343 |
| accuracy | | | 0.82 | 707 |
| macro avg | 0.82 | 0.82 | 0.82 | 707 |
| weighted avg | 0.82 | 0.82 | 0.82 | 707 |

**图 8.61：拟合分类报告**

5.  绘制混淆矩阵：

```python
cm = confusion_matrix(y_test, y_pred)
cm_df = pd.DataFrame(cm, \
                    index = ['No Churn','Churn'], \
                    columns = ['No Churn','Churn'])
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True, fmt='g', cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}' \
          .format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**
> 值 **Greys_r**（加粗显示）用于生成灰度图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

上述代码将绘制以下混淆矩阵。你也可以尝试使用下图手动计算精确率和召回率值，并与上一步获得的值进行比较：

![](img/389bbabc92eedb1411d3fb01f85446d7_605_0.png)

6.  导入用于 `auc` 和 `roc_curve` 的库：

```python
from sklearn.metrics import roc_curve, auc
```

7.  使用在*活动 8.02：调整和优化模型*中创建的分类器，即 `clf_logistic`、`clf_svm`、`clf_decision` 和 `clf_random_grid`。创建一个包含所有这些模型的字典：

```python
models = [
    {
        'label': 'Logistic Regression',
        'model': clf_logistic,
    },
    {
        'label': 'SVM',
        'model': clf_svm,
    },
    {
        'label': 'Decision Tree',
        'model': clf_decision,
    },
    {
        'label': 'Random Forest Grid Search',
        'model': clf_random_grid,
    }
]
```

8.  绘制 ROC 曲线：

```python
for m in models:
    model = m['model']
    model.fit(X_train_scalar_combined, y_train)
    y_pred = model.predict(X_test_scalar_combined)
    fpr, tpr, thresholds = roc_curve(y_test, y_pred, pos_label=1)
    roc_auc = metrics.auc(fpr, tpr)
    plt.plot(fpr, tpr, label='%s AUC = %0.2f' \
             % (m['label'], roc_auc))
plt.plot([0, 1], [0, 1], 'r--')
plt.xlim([0.0, 1.0])
plt.ylim([0.0, 1.05])
plt.ylabel('Sensitivity(True Positive Rate)')
plt.xlabel('1-Specificity(False Positive Rate)')
plt.title('Receiver Operating Characteristic')
plt.legend(loc='lower right')
plt.show()
```

上述代码将生成以下 ROC 曲线。回想一下，曲线越靠近左上角，模型的性能就越高。基于此，我们可以得出结论，在这个特定案例中，随机森林（网格搜索）是我们目前讨论的四个模型中最好的模型：

![](img/389bbabc92eedb1411d3fb01f85446d7_607_0.png)

图 8.63：ROC 曲线

比较不同算法的 AUC 结果（逻辑回归：**0.78**；SVM：**0.79**，决策树：**0.77**，随机森林：**0.82**），我们可以得出结论，随机森林是性能最好的模型，AUC 分数为 **0.82**，可以选择供营销团队用于预测客户流失。

### 第 9 章：多分类算法

#### 活动 9.01：执行多分类并评估性能

解决方案：

1.  导入所需的库：

```python
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, \
                            confusion_matrix, \
                            accuracy_score
from sklearn import metrics
from sklearn.metrics import precision_recall_fscore_support
import matplotlib.pyplot as plt
import seaborn as sns
```

2.  将营销数据加载到名为 **data** 的 DataFrame 中，并使用以下代码查看 DataFrame 的前五行：

```python
data = pd.read_csv('MarketingData.csv')
data.head()
```

> **注意**
> 请确保根据 CSV 文件在你系统上的位置更改路径（高亮显示）。如果你从存储 CSV 文件的同一目录运行 Jupyter notebook，你可以无需任何修改即可运行上述代码。

这将产生以下输出：

| | Fresh | Milk | Grocery | Frozen | Detergents_Paper | Delicassen | Channel |
|---|---|---|---|---|---|---|---|
| 0 | 6623.613537 | 5513.093240 | 6019.057354 | 5669.568008 | 5898.660607 | 5179.234947 | 2 |
| 1 | 5642.542497 | 5829.866565 | 3960.339943 | 4270.020548 | 3498.818262 | 4327.423268 | 2 |
| 2 | 5292.078175 | 6634.370556 | 4444.335138 | 4888.286021 | 3265.391352 | 4887.560190 | 2 |
| 3 | 5595.227928 | 4754.860698 | 2977.856511 | 3462.490957 | 3609.264559 | 4268.641413 | 0 |
| 4 | 5126.693267 | 6009.649079 | 3811.569943 | 4744.115976 | 3829.516831 | 5097.491872 | 2 |

图 9.34：data DataFrame 的前五行

3.  要检查数据集的形状，请使用 **shape** 属性，如以下代码所示：

```python
data.shape
```

这将输出 **(20000, 7)**，这意味着有 20,000 个数据点和 7 个特征。

4.  接下来，要检查数据中是否有任何缺失值，请使用以下代码：

```python
data.isnull().values.any()
```

这将输出 **False**，这意味着数据集中没有缺失值。

5.  同样，使用 **describe()** 方法检查数据摘要：

```python
data.describe()
```

数据摘要应如下所示。请注意，除了 **Channel1** 之外，每个特征的最小值为 1，而所有特征（除了 **Channel1**）的最大值为 **10000**：

| | Fresh | Milk | Grocery | Frozen | Detergents_Paper | Delicassen | Channel |
|---|---|---|---|---|---|---|---|
| count | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 | 20000.000000 |
| mean | 5853.350191 | 5267.873868 | 4873.362341 | 4899.477763 | 4786.331781 | 5613.672184 | 1.499350 |
| std | 1128.370297 | 1177.563192 | 1265.579790 | 1220.923393 | 1154.682284 | 1343.743103 | 1.118464 |
| min | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 0.000000 |
| 25% | 5155.249455 | 4438.167387 | 3983.317183 | 4071.997222 | 3877.943500 | 4705.582182 | 0.000000 |
| 50% | 5988.720207 | 5337.741327 | 4828.100401 | 5048.099489 | 4857.070488 | 5425.888761 | 1.000000 |
| 75% | 6573.895741 | 6081.755179 | 5784.992859 | 5684.876863 | 5602.146034 | 6574.281056 | 3.000000 |
| max | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 10000.000000 | 3.000000 |

图 9.35：数据摘要

6.  你可以使用 **value_counts()** 函数找出每个渠道的交易数量，如下所示：

```python
data['Channel'].value_counts()
```

你应该得到以下输出：

```
0    5007
3    5002
1    5001
2    4990
Name: Channel, dtype: int64
```

图 9.36：每个渠道的交易数量

你可以看到每个渠道大约有 5,000 笔交易。

7. 由于你需要为给定的数据点预测渠道，因此必须将目标列设置为 **Channel**，并从数据集中分离出 **X** 和 **y** 数据：

```
target = 'Channel'
X = data.drop(['Channel'],axis=1)
y=data[target]
```

8. 使用 **train_test_split** 函数将数据划分为训练集和测试集。将 **random_state** 设置为 **123** 以确保结果可复现：

```
X_train, X_test, y_train, y_test = train_test_split(X.values,y,
                                                     test_size=0.20,
                                                     random_state=123,
                                                     stratify=y)
```

9. 输入以下命令，使用问题陈述中提供的参数创建一个随机森林分类器：

```
clf_random = RandomForestClassifier(n_estimators=20,
                                    max_depth=None,
                                    min_samples_split=7,
                                    random_state=0)
```

10. 接下来，使用以下代码在训练数据集上拟合模型：

```
clf_random.fit(X_train,y_train)
```

这将产生以下输出，显示用于初始化分类器的参数：

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

11. 使用训练好的模型获取测试数据（**X_test**）的预测结果：

```
y_pred=clf_random.predict(X_test)
```

12. 现在你已经有了预测的类别，使用 **precision_recall_fscore_support** 函数来查找性能指标的宏平均值：

```
precision_recall_fscore_support(y_test, y_pred, average='macro')
```

这将产生以下输出：

```
(0.8910950272506314, 0.8910093250373001, 0.891010381018051, None)
```

这意味着精确率、召回率和 F1 分数的宏平均值约为 **0.89**。

13. 类似地，使用 **precision_recall_fscore_support** 函数查找微平均值报告：

```
precision_recall_fscore_support(y_test, y_pred, average='micro')
```

这将产生以下输出：

```
(0.891, 0.891, 0.891, None)
```

与宏平均值类似，你可以看到精确率、召回率和 F1 分数的微平均值为 **0.891**。

14. 你也可以使用分类报告来获取性能指标的微平均值和宏平均值。输入以下代码：

```
target_names = ["Retail","RoadShow","SocialMedia","Television"]
print(classification_report(y_test, y_pred,
                            target_names=target_names))
```

输出应如下所示。

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| Retail | 0.90 | 0.90 | 0.90 | 1002 |
| RoadShow | 0.87 | 0.85 | 0.86 | 1000 |
| SocialMedia | 0.93 | 0.92 | 0.92 | 998 |
| Television | 0.87 | 0.89 | 0.88 | 1000 |
| accuracy | | | 0.89 | 4000 |
| macro avg | 0.89 | 0.89 | 0.89 | 4000 |
| weighted avg | 0.89 | 0.89 | 0.89 | 4000 |

图 9.37：随机森林分类器的分类报告

你可以看到，你获得的性能指标的微平均值和宏平均值与前两步中得到的结果相同。

15. 你也可以使用混淆矩阵来了解预测类别和真实类别。这将有助于将分类器的性能与准确率联系起来：

```
cm = confusion_matrix(y_test, y_pred)
```

16. 一旦你有了混淆矩阵，使用以下代码绘制它：

```
cm_df = pd.DataFrame(cm,
                    index = target_names,
                    columns = target_names)
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True,fmt='g',cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}'
          .format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**
值 **Greys_r**（加粗）用于生成灰度图。你也可以参考以下文档获取彩色绘图和彩色输出的代码：http://packt.link/NOjgT。

它应该如下所示。你可以看到许多预测与真实类别匹配，这表明分类器具有很高的准确率：

![](img/389bbabc92eedb1411d3fb01f85446d7_614_0.png)

在这个活动中，你使用了迄今为止讨论的概念来训练一个随机森林分类器，以解决一个多类分类问题。你还应该看到，使用 **classification_report** 和 **precision_recall_fscore_support** 函数获得的性能指标值是相同的。此外，混淆矩阵显示该模型能够准确预测大多数测试数据点的类别。从营销分析的角度来看，你现在训练了一个模型，可用于预测给定产品的最佳沟通渠道。

#### 活动 9.02：使用 SCIKIT-LEARN 处理不平衡数据

**解决方案：**

1. 导入所有必要的库：

```
# 移除警告
import warnings
warnings.filterwarnings('ignore')
from sklearn.metrics import classification_report,
                        confusion_matrix,
                        accuracy_score

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from imblearn.over_sampling import SMOTE
from sklearn.preprocessing import StandardScaler
```

2. 使用 pandas 的 **read_csv** 函数将数据集读入名为 **bank** 的 pandas DataFrame，并使用 **head()** 方法查看数据的前几行。该数据集的值用分号分隔，而不是常用的逗号。这就是为什么在读取数据集时必须提供 **sep=';'**：

```
bank = pd.read_csv('bank.csv', sep = ';')
bank.head()
```

> **注意**

确保根据 CSV 文件在你系统上的位置更改路径（高亮显示）。如果你从存储 CSV 文件的同一目录运行 Jupyter notebook，你可以无需任何修改即可运行前面的代码。

你的输出应如下所示：

| age | job | marital | education | default | balance | housing | loan | contact | day | month | duration | campaign | pdays | previous | poutcome | y |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 30 | unemployed | married | primary | no | 1787 | no | no | cellular | 19 | oct | 79 | 1 | -1 | 0 | unknown | no |
| 1 | 33 | services | married | secondary | no | 4789 | yes | yes | cellular | 11 | may | 220 | 1 | 339 | 4 | failure | no |
| 2 | 35 | management | single | tertiary | no | 1350 | yes | no | cellular | 16 | apr | 185 | 1 | 330 | 1 | failure | no |
| 3 | 30 | management | married | tertiary | no | 1476 | yes | yes | unknown | 3 | jun | 199 | 4 | -1 | 0 | unknown | no |
| 4 | 59 | blue-collar | married | secondary | no | 0 | yes | no | unknown | 5 | may | 226 | 1 | -1 | 0 | unknown | no |

图 9.39：银行数据的前几行

3. 使用 **rename()** 方法将 **y** 列重命名为 **Target**：

```
bank = bank.rename(columns={'y': 'Target'})
```

4. 在上一步创建的 **Target** 列中，将 **no** 值替换为 0，将 **yes** 替换为 1：

```
bank['Target']=bank['Target'].replace({'no': 0, 'yes': 1})
```

5. 现在使用 DataFrame 的 **shape** 属性检查数据集的形状：

```
bank.shape
```

这将输出 **(4334, 17)**。这意味着数据集中有 **4334** 个样本和 **17** 个特征。

6. 接下来，要检查数据集中的缺失值，使用 **isnull()** 方法：

```
bank.isnull().values.any()
```

这将输出 **False**，这意味着数据集中没有缺失值。

7. 现在，使用 **describe** 函数检查连续值的统计信息：

```
bank.describe()
```

你应该得到以下输出：

| | age | balance | day | duration | campaign | pdays | previous | Target |
|---|---|---|---|---|---|---|---|---|
| **count** | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 | 4334.000000 |
| **mean** | 40.991924 | 1410.637517 | 15.913936 | 264.544301 | 2.806876 | 39.670974 | 0.544070 | 0.115828 |
| **std** | 10.505378 | 3010.612091 | 8.216673 | 260.642141 | 3.129682 | 99.934062 | 1.702219 | 0.320056 |
| **min** | 19.000000 | -3313.000000 | 1.000000 | 4.000000 | 1.000000 | -1.000000 | 0.000000 | 0.000000 |
| **25%** | 33.000000 | 67.000000 | 9.000000 | 104.000000 | 1.000000 | -1.000000 | 0.000000 | 0.000000 |
| **50%** | 39.000000 | 440.000000 | 16.000000 | 186.000000 | 2.000000 | -1.000000 | 0.000000 | 0.000000 |
| **75%** | 48.000000 | 1464.000000 | 21.000000 | 329.000000 | 3.000000 | -1.000000 | 0.000000 | 0.000000 |
| **max** | 87.000000 | 71188.000000 | 31.000000 | 3025.000000 | 50.000000 | 871.000000 | 25.000000 | 1.000000 |

**图 9.40：连续变量的输出**

请注意，特征的最小值、最大值、均值和标准差值存在很大差异。这可能导致一个特征主导其他特征。为了解决这个问题，你需要缩放这些特征。但是，在你这样做之前，也要检查分类值的统计信息。这将有助于同时缩放所有特征（连续和分类）。

8. 使用 **describe** 函数，通过向函数传递 **include = ['O']** 参数来检查分类值：

```
bank.describe(include=['O'])
```

你应该得到以下输出：

| | job | marital | education | default | housing | loan | contact | month | poutcome |
|---|---|---|---|---|---|---|---|---|---|
| **count** | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 | 4334 |
| **unique** | 12 | 3 | 3 | 2 | 2 | 2 | 3 | 12 | 4 |
| **top** | management | married | secondary | no | yes | no | cellular | may | unknown |
| **freq** | 942 | 2680 | 2306 | 4261 | 2476 | 3650 | 2801 | 1339 | 3555 |

**图 9.41：分类变量的输出**

你可以看到，每个特征中唯一值的数量范围从 **2** 到 **12**。在接下来的几个步骤中，你将通过用数字替换这些类别，将这些分类列转换为数值列。但在此之前，让我们也看看类别标签中样本的分布。这将完成数据集的统计描述。

9. 使用 **value_counts** 函数检查目标变量中类别标签的数量：

```
bank['Target'].value_counts(0)
```

你应该得到以下输出：

```
0    3832
1     502
Name: Target, dtype: int64
```

**图 9.42：类别标签计数**

你可以看到，0 和 1 类别标签的样本数量存在巨大差异，这意味着这是一个不平衡的数据集。然而，在立即尝试解决此问题之前，让我们先看看使用不平衡数据集对模型性能的影响。

10. 使用 **cat.codes** 函数对 **job**、**marital**、**default**、**housing**、**loan**、**contact** 和 **poutcome** 列进行编码：

```
bank["job"] = bank["job"].astype('category').cat.codes
bank["marital"] = bank["marital"].astype('category').cat.codes
bank["default"] = bank["default"].astype('category').cat.codes
bank["housing"] = bank["housing"].astype('category').cat.codes
bank["loan"] = bank["loan"].astype('category').cat.codes
bank["contact"] = bank["contact"].astype('category').cat.codes
bank["poutcome"] = bank["poutcome"].astype('category').cat.codes
```

由于 **education** 和 **month** 是有序列，按如下方式转换它们：

```
bank['education'].replace({'primary': 0, 'secondary': 1,
                           'tertiary':2}, inplace= True)

bank['month'].replace(['jan', 'feb', 'mar', 'apr','may','jun',
                       'jul', 'aug', 'sep', 'oct','nov','dec'],
                      [1,2,3,4,5,6,7,8,9,10,11,12],
                      inplace = True)
```

11. 使用 **head()** 方法检查转换后的银行数据：

```
bank.head()
```

你将得到以下输出：

| age | job | marital | education | default | balance | housing | loan | contact | day | month | duration | campaign | pdays | previous | poutcome | Target |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 30 | 10 | 1 | 0 | 10 | 1787 | 1 | 0 | 0 | 19 | 10 | 79 | 1 | -1 | 0 | 3 | 0 |
| 1 | 33 | 7 | 1 | 1 | 7 | 4789 | 1 | 1 | 0 | 11 | 5 | 220 | 1 | 339 | 4 | 0 | 0 |
| 2 | 35 | 4 | 2 | 2 | 4 | 1350 | 2 | 0 | 0 | 16 | 4 | 185 | 1 | 330 | 1 | 0 | 0 |
| 3 | 30 | 4 | 1 | 2 | 4 | 1476 | 1 | 1 | 2 | 3 | 6 | 199 | 4 | -1 | 0 | 3 | 0 |
| 4 | 59 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 2 | 5 | 5 | 226 | 1 | -1 | 0 | 3 | 0 |

**图 9.43：转换后银行数据的前几行**

你可以看到，所有分类列都已转换为数值列，这将使后续步骤中的处理更加容易。

12. 接下来，使用 **train_test_split** 将数据分为训练集和测试集。使用 **85:15** 的比例划分数据集。因此，在 **train_test_split** 函数中使用 **test_size = 0.15** 参数：

```
target = 'Target'
X = bank.drop(['Target'], axis=1)
y=bank[target]

X_train, X_test, y_train, y_test = train_test_split
    (X,y,test_size=0.15,
     random_state=123,
     stratify=y)
```

13. 现在使用 **value_counts()** 函数检查训练集和测试集中两个类别的样本数量。首先，在训练集上使用该函数：

```
y_train.value_counts()
```

你将得到以下输出。

```
0    3256
1     427
Name: Target, dtype: int64
```

**图 9.44：y_train 中每个类别的条目数**

你可以看到训练数据集中也存在类别不平衡。在下一步中验证测试集的情况。

14. 在测试列上使用 **value_counts()** 函数以获取每个类别的条目数：

```
y_test.value_counts()
```

你将得到以下输出：

```
0    576
1     75
Name: Target, dtype: int64
```

**图 9.45：y_test 中每个类别的条目数**

与训练数据集一样，测试集中也明显存在类别不平衡。

15. 现在，如前所述，缩放训练集和测试集的特征，以消除这些特征的均值、最小值、最大值和标准差的不同数量级带来的任何影响。这将使用 **standard_scalar** 函数完成：

```
standard_scalar = StandardScaler()
X_train_sc = standard_scalar.fit_transform(X_train)
X_test_sc = standard_scalar.transform(X_test)
```

16. 你现在已准备好在不平衡数据集上训练随机森林分类器。首先，使用以下代码创建一个随机森林分类器：

```
clf_random = RandomForestClassifier(n_estimators=20,
                                    max_depth=None,
                                    min_samples_split=7,
                                    random_state=0)
```

17. 在训练数据集上拟合上一步创建的随机森林模型：

```
clf_random.fit(X_train_sc, y_train)
```

这将给出以下输出，显示初始化随机森林分类器时传递的参数：

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

18. 接下来，使用训练好的随机森林分类器获取测试数据集的预测结果。这些预测结果将在下一步中用于获取分类报告：

```
y_pred=clf_random.predict(X_test_sc)
```

19. 使用 **classification_report** 函数获取分类报告。将 ['No', 'Yes'] 列表分配给 **target_names** 变量，以增加分类报告的可读性：

```
target_names = ['No', 'Yes']
print(classification_report(y_test, y_pred,
                        target_names=target_names))
```

你应该得到如下输出：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| No | 0.92 | 0.98 | 0.95 | 576 |
| Yes | 0.67 | 0.32 | 0.43 | 75 |
| accuracy | | | 0.90 | 651 |
| macro avg | 0.79 | 0.65 | 0.69 | 651 |
| weighted avg | 0.89 | 0.90 | 0.89 | 651 |

**图 9.46：分类报告**

注意 **Yes** 类别的精确率、召回率和 F1 分数都很低。这显示了不平衡数据集对模型性能的明显影响。

你也可以使用混淆矩阵看到类别不平衡的影响。输入以下代码：

```
cm = confusion_matrix(y_test, y_pred)

cm_df = pd.DataFrame(cm,
                    index = ['No', 'Yes'],
                    columns = ['No', 'Yes'])
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True,fmt='g',cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}'
          .format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**
值 **Greys_r**（加粗）用于生成灰度图。你也可以参考以下文档获取彩色图表和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

你将得到以下混淆矩阵，它显示只有 24 个 **Yes** 值被正确分类：

![](img/389bbabc92eedb1411d3fb01f85446d7_622_0.png)

20. 在 **x_train** 和 **y_train** 上使用 **SMOTE()** 函数对数据集进行重采样，以消除训练数据集中的类别不平衡。将其分别分配给 **x_resampled** 和 **y_resampled** 变量：

```
X_resampled, y_resampled = SMOTE().fit_resample(X_train,y_train)
```

21. 与之前的步骤类似，使用 **standard_scalar** 缩放重采样后的数据集和测试集：

```
standard_scalar = StandardScaler()
X_train_sc_resampled = standard_scalar.fit_transform(X_resampled)
X_test_sc = standard_scalar.transform(X_test)
```

22. 在 **X_train_sc_resampled** 和 **y_resampled** 上拟合之前初始化的随机森林分类器：

```
clf_random.fit(X_train_sc_resampled,y_resampled)
```

这将给出以下输出，再次显示用于初始化当前随机森林分类器的参数：

```
RandomForestClassifier(min_samples_split=7, n_estimators=20, random_state=0)
```

23. 与之前的步骤类似，使用训练好的分类器在测试集上获取预测结果：

```
y_pred=clf_random.predict(X_test_sc)
```

先前获得的预测结果现在可用于生成分类报告。输入以下代码：

```
target_names = ['No', 'Yes']
print(classification_report(y_test, y_pred,
                           target_names=target_names))
```

输出结果应如下所示：

| | 精确率 | 召回率 | F1分数 | 支持数 |
|---|---|---|---|---|
| No | 0.95 | 0.91 | 0.93 | 576 |
| Yes | 0.46 | 0.60 | 0.52 | 75 |
| 准确率 | | | 0.87 | 651 |
| 宏平均 | 0.70 | 0.75 | 0.73 | 651 |
| 加权平均 | 0.89 | 0.87 | 0.88 | 651 |

**图 9.48：** 随机森林分类器的分类报告

上述输出中需要注意的主要点是**Yes**类标签的精确率、召回率和F1分数值有所提高，这显示了平衡数据集对模型性能的影响。

24. 使用以下代码绘制混淆矩阵：

```
cm = confusion_matrix(y_test, y_pred)

cm_df = pd.DataFrame(cm,
                     index = ['No', 'Yes'], 
                     columns = ['No', 'Yes'])
plt.figure(figsize=(8,6))
sns.heatmap(cm_df, annot=True,fmt='g',cmap='Greys_r')
plt.title('Random Forest \nAccuracy:{0:.3f}'
          .format(accuracy_score(y_test, y_pred)))
plt.ylabel('True Values')
plt.xlabel('Predicted Values')
plt.show()
```

> **注意**

值**Greys_r**（加粗）用于生成灰度图。您也可以参考以下文档获取彩色图表和彩色输出的代码：[http://packt.link/NOjgT](http://packt.link/NOjgT)。

输出结果应如下所示：

![](img/389bbabc92eedb1411d3fb01f85446d7_625_0.png)

**图 9.49：随机森林分类器的混淆矩阵**

请注意，**Yes**类中正确分类的点数已增加到**46**，这进一步表明了平衡不平衡数据集的重要性。这也与您在活动开始时设定的目标相符——您首先使用SMOTE技术增加了少数类的样本点数量，然后使用修订后的数据集训练了机器学习模型。该模型显示出相对较低的性能；然而，两个类别的性能相似，这与上次的情况不同。这一点也从**Yes**类中正确分类点数的增加中得到了体现。

在本次活动中，您执行了对营销分析师极为重要的所有步骤。您首先探索了数据集，并意识到对特征进行缩放的必要性。接下来，您将分类列转换为数值列，以便于处理。一旦数据集准备就绪，您就训练了一个随机森林分类器。少数类的低性能清楚地表明了类别平衡的必要性。在使用SMOTE技术对数据集进行重采样后，您减少了类别不平衡，并再次训练了一个随机森林分类器。最终模型性能显示少数类有显著提升。所有这些步骤通常根据数据集和问题陈述而使用。这标志着本章和本书的结束。

![](img/389bbabc92eedb1411d3fb01f85446d7_628_0.png)

Mirza Rahim Baig

## 嘿！

我们是Mirza Rahim Baig、Gururajan Govindan和Vishwesh Ravi Shrimali，本书的作者。我们真心希望您喜欢阅读我们的书，并发现它对学习数据科学有用。

如果您能在亚马逊上留下评论，分享您对*《营销分析数据科学，第二版》*的看法，那将对我们（以及其他潜在读者！）有很大帮助。

请访问链接 [https://packt.link/r/1800560478](https://packt.link/r/1800560478)。

或者

扫描二维码留下您的评论。

![](img/389bbabc92eedb1411d3fb01f85446d7_628_1.png)

![](img/389bbabc92eedb1411d3fb01f85446d7_628_2.png)

Gururajan Govindan

您的评论将帮助我们了解本书哪些方面做得好，以及未来版本可以改进哪些方面，因此我们非常感激。

此致，

Mirza Rahim Baig, Gururajan Govindan, and Vishwesh Ravi Shrimali

![](img/389bbabc92eedb1411d3fb01f85446d7_628_3.png)

Vishwesh Ravi Shrimali

![](img/389bbabc92eedb1411d3fb01f85446d7_628_4.png)

## 索引

### A

- 聚合器：61, 63
- anaconda：7, 13
- 参数：92, 269-270, 465
- astype：327, 355, 365

### B

- 带宽：183-191, 198, 209
- 条形图：338, 345
- 最佳拟合：267
- 双峰：340
- 二元：163, 192, 306-307, 310, 390, 424, 432-433, 436, 439-440
- bincount：410
- 双变量：336-338, 340, 346, 350, 367
- 布尔：18, 39, 78, 385
- 自助法：394
- 边界：404
- 箱线图：98-101

### C

- 质心：136, 173, 182, 192
- 质心：136, 173, 203
- 聚类：123-124, 130, 136-137, 139-144, 146, 148, 151-156, 159, 161, 164, 168-177, 182-189, 192-193, 195-200, 205-207, 210-211
- 复杂度：253
- corrcoef：240, 259

### D

- deepcopy：29
- 默认：7, 10-12, 14, 24, 30, 35, 44, 84-86, 104, 314, 376, 404, 412, 466

### E

- 电子商务：39, 114, 162, 215, 241, 246, 409
- 实体：115, 126-127, 132-133, 135, 149, 173, 214
- 熵：390-391, 393, 429
- enumerate：410
- 估计器：277, 280, 399, 411, 413
- 估计器：354, 356, 394, 396, 398, 416, 421, 448, 458, 467
- 欧几里得：132-135, 149, 402

### F

- fillna：36-38, 41-42, 324-325
- 流程图：284

### G

- getvalue：386-387
- github：7, 49, 66, 178
- 梯度：216, 399
- 图形：388
- graphviz：385-387
- groupby：48-49, 52, 59-63, 73, 75-77, 84, 87-88, 92, 98, 123, 142, 155, 195, 233-234, 236, 333
- 分组：61-62, 233

### H

- 热力图：330, 334, 422, 456, 462
- 直方图：102, 121-122, 228, 238, 245, 336
- 超参数：412
- 超平面：371-372, 374-375, 378
- 假设：336

### I

- idxmax：324
- imblearn：460-461, 470
- 惯性：173-176, 182, 211
- ipython：385, 387
- isactive：18, 52
- isnull：38, 237, 320, 322-323, 325, 382

### K

- k类：440
- k折交叉：410-411
- kdeplot：337, 342-344
- 核：373, 376, 378-380, 383-384, 398, 405, 413-415
- k近邻：402

### L

- lambda：234
- linearsvc：438-439
- 线宽：291-293, 295-297

### M

- mathdotnet：133
- mathworld：310
- matlab：104
- matplotlib：57-58, 102, 104-106, 110, 117, 165, 178, 221, 247, 258, 290, 312, 318, 329, 337, 357, 447, 451, 465
- 中位数：37, 63, 95, 101, 227-228, 237, 246, 248, 261, 271-272, 324, 333, 364
- 多类：306, 431-440, 442, 446, 470
- 多级索引：10

### N

- 标准化器：405-407

### O

- 有序：466

### P

- 配对图：103, 243-245, 249
- 管道：225, 238, 303, 316-317, 359, 364, 367, 370, 470
- poutcome：466
- pydata：11, 24, 104, 337-338
- pydotplus：386-387
- pyplot：104-106, 117, 165, 221, 247, 258, 290, 312, 318, 329, 337, 451

### Q

- 分位数：183-184, 186, 188, 190, 198, 209

### R

- 仓库：7, 451
- 残差：267-270
- 残差：266-269, 300
- R平方：260

### S

- seaborn：57-58, 101-104, 110, 117, 165, 221, 243-244, 247, 249, 318, 329, 334, 337-338, 447, 451, 465
- Sigmoid：308-309, 364, 376
- 轮廓系数：163, 197-202, 204-205, 208-209, 211
- skiprows：10
- stringio：385-387
- 基于SVM：375

### T

- tolist：291-293, 295-297
- 训练-测试：204, 207, 254, 256, 261, 272, 275, 279, 289, 299
- 转置：374
- 基于树：265-266, 284, 287-288, 294, 298, 300, 354, 358, 365, 367, 369, 384, 429
- 树状：389

### U

- 唯一：3-4, 63-65, 68-70, 90, 107, 124, 186-187, 234, 312-313, 327, 381
- 单变量：336-339, 346, 350, 354, 367
- 大学：336
- unstack：84, 90, 195

### V

- 向量：369, 371, 375, 405, 432
- 向量：374, 405

### X

- xlabel：105, 121, 140, 153, 171, 176, 185, 187, 189, 200, 206, 222-223, 258, 291-293, 295-297, 342-344, 422, 425, 428, 456, 462
- xticks：105, 357

### Y

- ylabel：105, 140, 153, 171, 176, 185, 187, 189, 200, 206, 222-223, 258, 291-293, 295-297, 338-339, 342-344, 422, 425, 428, 456, 462

### Z

- z分数：128