

ADDISON WESLEY 数据与分析系列

## 数据科学基础 Python

KENNEDY BEHRMAN

## 关于本电子书

ePUB 是一种开放的、行业标准的电子书格式。然而，不同阅读设备和应用程序对 ePUB 及其众多功能的支持程度各不相同。请使用您的设备或应用程序设置来自定义您喜欢的显示方式。通常可以自定义的设置包括字体、字号、单栏或双栏、横屏或竖屏模式，以及可点击或点击放大的图片。有关阅读设备或应用程序设置和功能的更多信息，请访问设备制造商的网站。

许多图书包含编程代码或配置示例。为了优化这些元素的显示效果，请以单栏、横屏模式查看电子书，并将字号调整到最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了代码图片，以模拟印刷版图书中的呈现效果；因此，在可重排格式可能会影响代码列表显示的地方，您会看到"点击此处查看代码图片"链接。点击该链接即可查看与印刷版一致的代码图片。要返回之前查看的页面，请点击设备或应用程序上的"返回"按钮。

## 数据科学基础 Python

## Pearson Addison-Wesley 数据与分析系列

访问 [informit.com/awdataseries](informit.com/awdataseries) 查看所有可用出版物列表。

**Pearson Addison-Wesley 数据与分析系列**为读者提供解决数据问题和回答数据相关问题的实用知识。本系列图书主要关注三个领域：

1. **基础设施**：如何存储、移动和管理数据
2. **算法**：如何基于数据挖掘智能或进行预测
3. **可视化**：如何以有意义且引人注目的方式呈现数据和洞察

该系列旨在将这三个领域联系起来，帮助读者构建端到端系统，用于打击垃圾信息、进行推荐、构建个性化服务、检测趋势、模式或问题，以及从系统交互和用户交互的数据痕迹中获取洞察。

请务必与我们保持联系！[informit.com/socialconnect](informit.com/socialconnect)

## 数据科学基础 Python

Kennedy R. Behrman

Addison-Wesley

波士顿 • 哥伦布 • 纽约 • 旧金山 • 阿姆斯特丹 • 开普敦

迪拜 • 伦敦 • 马德里 • 米兰 • 慕尼黑 • 巴黎 • 蒙特利尔 • 多伦多 • 德里 • 墨西哥城

圣保罗 • 悉尼 • 香港 • 首尔 • 新加坡 • 台北 • 东京

制造商和销售商用于区分其产品的许多名称都被声称为商标。当这些名称出现在本书中时，如果出版商知晓商标声明，则这些名称将以首字母大写或全部大写的形式印刷。

作者和出版商在准备本书时已尽到谨慎义务，但不作任何明示或暗示的担保，并对错误或遗漏不承担任何责任。对于因使用本书所含信息或程序而产生的或与之相关的附带或间接损害，不承担任何责任。

如需批量购买本书，或了解特殊销售机会（可能包括电子版本、定制封面设计，以及针对您的业务、培训目标、营销重点或品牌兴趣的特定内容），请联系我们的企业销售部门，邮箱为 corpsales@pearsoned.com 或致电 (800) 382-3419。

政府销售咨询，请联系 governmentsales@pearsoned.com。

美国以外地区的销售咨询，请联系 intlcs@pearson.com。

请访问我们的网站：informit.com/aw。

国会图书馆控制号：2021940284

版权所有 © 2022 Pearson Education, Inc.

保留所有权利。本出版物受版权保护，未经出版商许可，禁止以任何形式或任何方式复制、存储于检索系统或传输，包括电子、机械、影印、录音或类似方式。有关许可、申请表以及 Pearson Education 全球版权与许可部门的相关联系方式，请访问 www.pearson.com/permissions/。

ISBN-13: 978-0-13-662435-6

ISBN-10: 0-13-662435-9

```
ScoutAutomatedPrintCode
```

### 主编

Mark Taub

### 策划编辑

Malobika Chakraborty

### 开发编辑

Mark Renfrow

### 执行编辑

Sandra Schroeder

### 高级项目编辑

Lori Lyons

### 文字编辑

Kitty Wilson

### 制作经理

Aswini Kumar/codeMantra

### 索引编制

Timothy Wright

### 校对

Abigail Manheim

### 排版

codeMantra

本书献给 Tatiana、Itta 和 Maple，Maple 大概还躲在床底下。

## 内容概览

前言

### I：在笔记本环境中学习 Python

1. 笔记本简介
2. Python 基础
3. 序列
4. 其他数据结构
5. 执行控制
6. 函数

### II：数据科学库

7. NumPy
8. SciPy
9. Pandas
10. 可视化库
11. 机器学习库
12. 自然语言工具包

### III：Python 进阶

13. 函数式编程
14. 面向对象编程
15. 其他主题

**A 章末习题答案**

## 索引

## 目录

前言

### I：在笔记本环境中学习 Python

### 1 笔记本简介

运行 Python 语句

Jupyter 笔记本

Google Colab

Colab 文本单元格

Colab 代码单元格

Colab 文件

管理 Colab 文档

Colab 代码片段

现有集合

系统别名

魔法函数

小结

习题

### 2 Python 基础

`Python` 中的基本类型

高级语言与低级语言

语句

执行基本数学运算

使用点号表示法操作类和对象

小结

习题

### 3 序列

- 共享操作
  - 成员测试
  - 索引
  - 切片
  - 查询
  - 数学运算
- 列表和元组
  - 创建列表和元组
  - 添加和删除列表项
  - 解包
  - 列表排序
- 字符串
- 范围
- 小结
- 习题

### 4 其他数据结构

- 字典
  - 创建字典
  - 使用键访问、添加和更新
  - 从字典中删除项
  - 字典视图
  - 检查字典是否包含某个键
  - `get` 方法
  - 有效的键类型
  - `hash` 方法
- 集合
- 集合运算
- 冻结集合
- 小结
- 习题

### 5 执行控制

- 复合语句
  - 复合语句结构
  - 求值为 `True` 或 `False`
- `if` 语句
- `while` 循环
- `for` 循环
- `break` 和 `continue` 语句
- 小结
- 习题

### 6 函数

- 定义函数
  - 控制语句
  - 文档字符串
  - 参数
  - 返回语句
- 函数中的作用域
- 装饰器
- 匿名函数
- 小结
- 习题

### II：数据科学库

### 7 NumPy

- 安装和导入 NumPy
- 创建数组
- 索引和切片
- 逐元素运算
- 筛选值
- 视图与副本
- 一些数组方法
- 广播
- NumPy 数学运算
- 小结
- 习题

### 8 SciPy

- SciPy 概述
- `scipy.misc` 子模块
- `scipy.special` 子模块
- `scipy.stats` 子模块
  - 离散分布
  - 连续分布
- 小结
- 习题

### 9 Pandas

- 关于 DataFrame
- 创建 DataFrame
  - 从字典创建 DataFrame
  - 从列表的列表创建 DataFrame
  - 从文件创建 DataFrame
- 与 DataFrame 数据交互
  - 头部和尾部

- 描述性统计
- 访问数据
- 括号语法
- 按标签优化访问
- 按索引优化访问
- 掩码与过滤
- Pandas 布尔运算符
- 操作 DataFrame
- 操作数据
- `replace` 方法
- 交互式显示
- 小结
- 习题

### 10 可视化库

- `matplotlib`
  - 样式设置
  - 带标签的数据
  - 绘制多组数据
  - 面向对象风格
- Seaborn
  - Seaborn 主题
- Plotly
- Bokeh
- 其他可视化库
- 小结
- 习题

### 11 机器学习库

- 流行的机器学习库
- 机器学习的工作原理
  - 转换
  - 划分测试数据与训练数据
  - 训练与测试
- 进一步了解 Scikit-learn
- 小结
- 习题

### 12 自然语言工具包

- NLTK 示例文本
- 频率分布
- 文本对象
- 文本分类
- 小结
- 练习

## III：Python 进阶

### 13 函数式编程

- 函数式编程简介
  - 作用域与状态
  - 依赖全局状态
  - 改变状态
  - 修改可变数据
  - 函数式编程函数
- 列表推导式
  - 列表推导式基本语法
  - 替换 `map` 和 `filter`
  - 多变量
  - 字典推导式
- 生成器
  - 生成器表达式
  - 生成器函数
- 小结
- 习题

## 14 面向对象编程

- 状态与函数的封装
  - 类与实例
  - 私有方法与变量
  - 类变量
- 特殊方法
  - 表示方法
  - 富比较方法
  - 数学运算符方法
- 继承
- 小结
- 习题

## 15 其他主题

- 排序
  - 列表
- 读写文件
  - 上下文管理器
- `datetime` 对象
- 正则表达式
  - 字符集
  - 字符类
  - 分组
  - 命名分组
- 查找全部
- 查找迭代器
- 替换
- 使用命名分组进行替换
- 编译正则表达式
- 小结
- 习题

## A 章末习题答案

## 索引

# 前言

Python 语言已经存在很长时间，并且扮演过许多角色。它的最初实现由 Guido van Rossum 于 1989 年启动，作为系统管理工具，是 Bash 脚本和 C 程序的替代方案。[^1] 自 1991 年公开发布以来，它已演变为适用于众多行业。这些行业涵盖从 Web 开发、电影、政府、科学到商业等方方面面。[^2]

我第一次接触 Python 是在电影行业工作时，我们用它来自动化跨部门和跨地点的数据管理。在过去十年中，Python 已成为数据科学领域的主导工具。

这种主导地位的形成源于两项发展：Jupyter notebook 以及强大的第三方库。2001 年，Fernando Perez 启动了 IPython 项目，这是一个受 Maple 和 Mathematica notebook 启发的交互式 Python 环境。[^3] 到 2014 年，该项目中专门用于 notebook 的部分被拆分为 Jupyter 项目。这些 notebook 在科学和统计工作环境中表现出色。与此发展并行的是，用于科学和统计计算的第三方库也在 Python 中得到了开发。由于应用如此广泛，Python 程序员可用的功能已大幅增长。从打开 Web 套接字到处理自然语言文本，各种专业软件包应有尽有，其数量之多超出了初学者所需。

这个项目是 Noah Gift 的创意。[^4] 在他作为教育工作者的工作中，他发现数据科学学生没有资源来学习他们所需的 Python 知识。虽然有很多通用的 Python 书籍和数据科学书籍，但缺乏专门用于学习数据科学入门所需 Python 知识的资源。这正是我们在此尝试提供的。本书不会教你搭建网页或执行系统管理所需的 Python。它也不是要教你数据科学，而是要教你学习数据科学所需的 Python。

希望你会发现这本指南是你增长数据科学知识的好伙伴。

# 示例代码

本书示例中展示的大部分代码可以在 GitHub 上找到：[https://github.com/kbehrman/foundational-python-for-data-science](https://github.com/kbehrman/foundational-python-for-data-science)。

1. [https://docs.python.org/3/faq/general.html#why-was-python-created-in-the-first-place](https://docs.python.org/3/faq/general.html#why-was-python-created-in-the-first-place)
2. [https://www.python.org/success-stories/](https://www.python.org/success-stories/)
3. [http://blog.fperez.org/2012/01/ipython-notebook-historical.html](http://blog.fperez.org/2012/01/ipython-notebook-historical.html)
4. [https://noahgift.com](https://noahgift.com)

# 图片致谢

| 图片 | 致谢归属 |
|--------|-------------------|
| 封面 | Boris Znaev/Shutterstock |
| 封面 | Mark.G/Shutterstock |
| 图 1-01 | Colab 对话框截图 © 2021 Google |
| 图 1-02 | 重命名 Notebook 截图 © 2021 Google |
| 图 1-03 | Google Drive 截图 © 2021 Google |
| 图 1-04 | 编辑文本单元格截图 © 2021 Google |
| 图 1-05 | 格式化文本截图 © 2021 Google |
| 图 1-06 | 列表截图 © 2021 Google |
| 图 1-07 | 标题截图 © 2021 Google |
| 图 1-08 | 目录截图 © 2021 Google |
| 图 1-09 | 隐藏单元格截图 © 2021 Google |
| 图 1-10 | LaTeX 示例截图 © 2021 Google |
| 图 1-11 | A 文件截图 © 2021 Google |
| 图 1-12 | 上传文件截图 © 2021 Google |
| 图 1-13 | 挂载 Google Drive 截图 © 2021 Google |
| 图 1-14 | 代码片段截图 © 2021 Google |

# 注册您的图书

在 InformIT 网站上注册您的*数据科学基础 Python*副本，以便在更新和/或勘误可用时方便地获取。要开始注册过程，请访问 [informit.com/register](https://informit.com/register) 并登录或创建账户。输入产品 ISBN **9780136624356** 并点击提交。在"已注册产品"选项卡中查找此产品旁边的"访问 bonus 内容"链接，并点击该链接以访问任何可用的 bonus 材料。如果您希望收到有关新版本和更新的独家优惠通知，请勾选接收我们电子邮件的方框。

# 致谢

本书的创意最初来自 Noah Gift。正是他真正发现了针对数据科学学生的 Python 专业入门需求。感谢你，Noah。还要感谢 Colin Erdman，他作为技术编辑，带来了备受赞赏和需要的细致关注。我还要感谢 Pearson 团队，包括指导我完成整个过程的 Malobika Chakraborty、进来帮助完成项目的 Mark Renfrow，以及帮助启动项目的 Laura Lewin。

# 关于作者

**Kennedy Behrman** 是一位资深软件工程师。他开始使用 Python 是在视觉特效行业管理数字资产，并从此广泛使用。他撰写了多本关于 Python 教育的书籍和培训项目。他目前在 Envestnet 担任高级数据工程师。

# 第一部分

# 在 Notebook 环境中学习 Python

# 1

# Notebook 简介

> 所有动物都是平等的，但有些动物比其他动物更平等。

乔治·奥威尔

# 本章内容

- 运行 Python 语句
- Jupyter notebook 简介
- Google Colab 托管 notebook 简介
- 文本和代码单元格
- 上传文件到 Colab 环境
- 使用系统别名运行 shell 命令
- 魔法函数

本章介绍 Google Colab 的 Jupyter notebook 环境，这是初学者开始科学 Python 开发的绝佳方式。本章首先介绍运行 Python 代码的传统方式。

# 运行 Python 语句

从历史上看，Python 的调用方式要么是在交互式 Python shell 中，要么是向解释器提供文本文件。如果你的系统上安装了 Python，你可以在命令行输入 `python` 来打开 Python 内置的交互式 shell

命令行：

[点击此处查看代码图像](link)

```

python
Python 3.9.1 (default, Mar  7 2021, 09:53:19)
[Clang 12.0.0 (clang-1200.0.32.29)] on darwin
Type "help", "copyright", "credits" or "license" for more
information.
```

> > **注意**
> 
> 对于本书中的代码，我们用**粗体文本**表示用户输入（你要输入的代码），用`非粗体文本`表示产生的任何输出。

然后你可以输入 Python 语句并按回车键运行：

```
python
print("Hello")


Hello
```

如这里所示，每条语句的结果直接显示在该语句行的下方。

当 Python 命令存储在扩展名为 .py 的文本文件中时，你可以在命令行中通过输入 `python` 后跟文件名来运行它们。例如，如果你有一个名为 hello.py 的文件，其中包含语句 `print("Hello")`，你可以在命令行中如下调用该文件，并在下一行看到其输出：

```

python hello.py


Hello
```

对于传统的 Python 软件项目，交互式 shell 足以用来弄清楚语法或进行简单的实验。基于文件的代码才是真正的开发所在，也是编写软件的地方。这些文件可以分发到任何需要运行代码的环境中。对于科学计算来说，这两种解决方案都不理想。科学家们希望在能够与数据交互的同时，还能以基于文档的格式进行持久化和共享。基于笔记本的开发应运而生，填补了这一空白。

## Jupyter 笔记本

IPython 项目是 Python 交互式 shell 的功能更丰富的版本。Jupyter 项目源于 IPython 项目。Jupyter 笔记本将 Python shell 的交互特性与基于文档的格式的持久性相结合。笔记本是一种可执行文档，将可执行代码与格式化文本结合在一起。笔记本由*单元格*组成，单元格包含代码或文本。当执行代码单元格时，任何输出都会直接显示在该单元格下方。代码单元格执行的任何状态更改都会被随后执行的任何单元格共享。这意味着你可以逐个单元格地构建代码，而无需在更改时重新运行整个文档。这在探索和试验数据时特别有用。

Jupyter 笔记本已被数据科学工作广泛采用。你可以在本地机器上运行这些笔记本，也可以从 AWS、Kaggle、Databricks 或 Google 等托管服务上运行。

## Google Colab

Colab（全称 Colaboratory）是 Google 的托管笔记本服务。使用 Colab 是开始使用 Python 的好方法，因为你无需安装任何东西，也无需处理库依赖关系或环境管理。本书的所有示例都使用 Colab 笔记本。要使用 Colab，你必须登录 Google 账号并访问 https://colab.research.google.com（见图 1.1）。在这里，你可以创建新笔记本或打开现有笔记本。现有笔记本可以包括 Google 提供的示例、你之前创建的笔记本，或你已复制到 Google Drive 的笔记本。

![](img/86f551ae9cff57859ba8112f9079d7ba_30_0.png)

图 1.1 Google Colab 初始对话框

当你选择创建新笔记本时，它会在新的浏览器标签页中打开。你创建的第一个笔记本默认标题为 Untitled0.ipynb。要更改其名称，双击标题并输入新名称（见图 1.2）。

![](img/86f551ae9cff57859ba8112f9079d7ba_31_0.png)

图 1.2 在 Google Colab 中重命名笔记本

Colab 会自动将你的笔记本保存到 Google Drive，你可以通过访问 [Drive.Google.com](https://Drive.Google.com) 来访问。默认位置是一个名为 Colab Notebooks 的目录（见图 1.3）。

![](img/86f551ae9cff57859ba8112f9079d7ba_32_0.png)

图 1.3 Google Drive 中的 Colab Notebooks 文件夹

## Colab 文本单元格

新的 Google Colab 笔记本有一个代码单元格。单元格可以是两种类型之一：文本或代码。你可以使用笔记本界面左上角的 + Code 和 + Text 按钮来添加新单元格。

文本单元格使用一种名为 Markdown 的语言进行格式化。（有关 Markdown 的更多信息，请参阅 https://colab.research.google.com/notebooks/markdown_guide.ipynb。）要编辑单元格，你双击它，Markdown 会出现在右侧，其输出预览显示在左侧（见图 1.4）。

![](img/86f551ae9cff57859ba8112f9079d7ba_33_0.png)

图 1.4 在 Google Colab 笔记本中编辑文本单元格

如图 1.5 所示，你可以在笔记本中将文本修改为粗体、斜体、删除线和等宽字体。

![](img/86f551ae9cff57859ba8112f9079d7ba_33_1.png)

图 1.5 在 Google Colab 笔记本中格式化文本

如图 1.6 所示，你可以在项目前加数字来创建编号列表，在项目前加星号来创建项目符号列表。

![](img/86f551ae9cff57859ba8112f9079d7ba_34_0.png)

图 1.6 在 Google Colab 笔记本中创建列表

如[图 1.7](#)所示，你可以在文本前加井号来创建标题。单个井号创建顶级标题，两个井号创建一级标题，依此类推。

![](img/86f551ae9cff57859ba8112f9079d7ba_34_1.png)

图 1.7 在 Google Colab 笔记本中创建标题

位于单元格顶部的标题决定了该单元格在文档中的层级。你可以通过打开目录来查看此层级，方法是点击笔记本界面左上角的菜单按钮，如[图 1.8](#)所示。

![](img/86f551ae9cff57859ba8112f9079d7ba_35_0.png)

图 1.8 Google Colab 笔记本中的目录

你可以使用目录通过点击显示的标题来浏览文档。具有子单元格的标题单元格在标题文本旁边有一个三角形。你可以点击此三角形来隐藏或查看子单元格（见[图 1.9](#)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_36_0.png)

图 1.9 在 Google Colab 笔记本中隐藏单元格

### LaTeX

LaTeX 语言（请参阅 https://www.latex-project.org/about/）专为准备技术文档而设计，在展示数学文本方面表现出色。LaTeX 使用基于代码的方法，旨在让你专注于内容而非布局。你可以通过用美元符号包围 LaTeX 代码，将其插入到 Colab 笔记本的文本单元格中。图 1.10 显示了嵌入在 Colab 笔记本文本单元格中的 LaTeX 文档示例。

![](img/86f551ae9cff57859ba8112f9079d7ba_37_0.png)

图 1.10 嵌入在 Google Colab 笔记本中的 LaTeX

### Colab 代码单元格

在 Google Colab 笔记本中，你使用代码单元格来编写和执行 Python 代码。要执行 Python 语句，你将其输入到代码单元格中，然后点击单元格左侧的播放按钮或按 Shift+Enter。按 Shift+Enter 会带你到下一个单元格，如果没有后续单元格则创建一个新单元格。你执行的代码的任何输出都会显示在单元格下方，如下例所示：

```
python
print("Hello")



hello
```

本书后续章节仅使用 Colab 笔记本的代码单元格。

### Colab 文件

要查看 Colab 中可用的文件和文件夹，点击界面左侧的文件按钮（见[图 1.11](#)）。默认情况下，你可以访问 Google 提供的 sample_data 文件夹。

![](img/86f551ae9cff57859ba8112f9079d7ba_38_0.png)

图 1.11 在 Google Colab 中查看文件

你也可以点击上传按钮将文件上传到会话中（见[图 1.12](#)）。

![](img/86f551ae9cff57859ba8112f9079d7ba_39_0.png)

图 1.12 在 Google Colab 中上传文件

你上传的文件仅在文档的当前会话中可用。如果你稍后回到同一文档，需要重新上传它们。Colab 中所有文件的根路径为 /content/，因此如果你上传一个名为 heights.over.time.csv 的文件，其路径为 /content/heights.over.time.csv。

你可以通过点击挂载 Drive 按钮来挂载你的 Google Drive（见图 1.13）。你 Drive 的内容的根路径为 /content/drive。

图 1.13 挂载你的 Google Drive

## 管理 Colab 文档

默认情况下，笔记本会保存到你的 Google Drive。在文件菜单中，你可以看到其他保存笔记本的选项。你可以将它们保存到 GitHub，可以是 gist 形式，也可以是受跟踪的文件。你还可以将它们下载为 Jupyter 笔记本格式（带有 .ipynb 扩展名）或 Python 文件（带有 .py 扩展名）。你也可以通过点击笔记本界面右上角的分享按钮来分享笔记本。

## Colab 代码片段

Colab 左侧导航栏的代码片段部分允许你搜索和选择代码片段（见图 1.14）。你可以通过点击插入按钮来插入选中的片段。使用代码片段是了解 Colab 中可以实现哪些功能的好方法，包括创建交互式表单、下载数据和使用各种可视化选项。

![](img/86f551ae9cff57859ba8112f9079d7ba_41_0.png)

图 1.14 在 Google Colab 中使用代码片段

## 现有合集

你可以使用 Google Colab 笔记本来解释和演示技术、概念和工作流程。数据科学工作在许多网络可用的笔记本合集中分享。Kaggle（见 [https://www.kaggle.com/code](https://www.kaggle.com/code)）有大量分享的笔记本，Google Seedbank（见 [https://research.google.com/seedbank/](https://research.google.com/seedbank/)）也是如此。

## 系统别名

你可以在 Colab 笔记本代码单元中通过在以命令前添加感叹号来运行 shell 命令。例如，以下示例打印当前工作目录：

```
!pwd
/content
```

你可以将 shell 命令的任何输出捕获到 Python 变量中，如下所示，并在后续代码中使用它：

```
var = !ls sample_data
print(var)
```

> **注意**
> 
> 暂时不用担心变量。你将在[第 2 章](chapter-2)“Python 基础”中学习它们。

## 魔法函数

魔法函数是改变代码单元运行方式的函数。例如，你可以使用魔法函数 `%timeit()` 来对 Python 语句进行计时，如下所示：

[点击此处查看代码图像](code-image)

```python
import time
%timeit(time.sleep(1))
```

再举一个例子，你可以使用魔法函数 `%%html` 让单元格运行 HTML 代码：

[点击此处查看代码图像](link)

```
%%html
<marquee style='width: 30%; color: blue;'><b>Whee!</b></marquee>
```

> **注意**
> 
> 你可以在 Jupyter 文档中的 Cell Magics 示例笔记本中找到更多关于魔法函数的信息，网址为 [https://nbviewer.jupyter.org/github/ipython/ipython/blob/1.x/examples/notebooks/Cell%20Magics.ipynb](https://nbviewer.jupyter.org/github/ipython/ipython/blob/1.x/examples/notebooks/Cell%20Magics.ipynb)。

## 小结

Jupyter 笔记本是将格式化文本与可执行代码相结合的文档。它们已成为科学工作中非常流行的格式，网络上有很多示例。Google Colab 提供托管笔记本，并包含数据科学中常用的许多库。笔记本由文本单元（使用 Markdown 格式化）和代码单元（可以执行 Python 代码）组成。后续章节将展示许多 Colab 笔记本的示例。

## 问题

1. Google Colab 中托管的是哪种笔记本？
2. Google Colab 中有哪些单元类型？
3. 如何在 Colab 中挂载你的 Google Drive？
4. 什么语言在 Google Colab 代码单元中运行？

# 2

# Python 基础

> 所有模型都是错的，但有些是有用的。
>
> George E.P. Box

## 本章内容

- Python 内置类型
- 语句简介
- 表达式语句
- 断言语句
- 赋值语句与变量
- 导入语句
- 打印
- 基本数学运算
- 点号表示法

本章介绍一些可用于创建 Python 程序的构建块。它介绍了基本的内置数据类型，如整数和字符串。它还介绍了各种简单语句，可用于指导计算机的操作。本章涵盖为变量赋值的语句以及确保代码按预期评估的语句。它还讨论了如何导入模块以扩展代码中可用的功能。到本章结束时，你将拥有足够的知识来编写一个对存储值执行简单数学运算的程序。

## Python 中的基本类型

生物学家发现将生物按域、界到属、种的层次进行组织是很有用的。在这个层次结构中越往下，共享同一群体的生命形式越相似。数据科学中也存在类似的层次结构。

*解析器*是将你的代码作为输入并翻译成计算机指令的程序。Python 解析器将你的代码分解成标记，这些标记具有为 Python 语言定义的特定含义。根据共享行为和属性对这些标记进行分组是很有用的，就像生物学家对自然界中的生物所做的那样。Python 中的这些组称为*集合*和*类型*。有些类型是内置在语言本身的，有些类型是由语言核心之外的开发者定义的。在高层次上，Python 文档（见 https://docs.python.org/3/library/stdtypes.html）将主要内置类型定义为数值、序列（见第 3 章“序列”）、映射（见第 4 章“其他数据结构”）、类（见第 14 章“面向对象编程”）、实例（见第 14 章）和异常。在低层次上，最基本的内置类型如下：

- **数值：** 布尔值、整数、浮点数和虚数
- **序列：** 字符串和二进制字符串

最简单地说，整数（或 int）在代码中表示为普通数字。浮点数（称为 float）表示为一组包含点分隔符的数字。你可以使用 `type` 函数来查看整数和浮点数的类型：

```python
type(13)
int

type(4.1)
float
```

如果你想让一个数成为浮点数，你必须确保它有一个点和右边的数字，即使那个数字是零：

```
type(1.0)
float
```

布尔值由两个常量 `True` 和 `False` 表示，两者都评估为类型 `bool`，而在幕后，它是 `int` 的一种特殊形式：

```
type(True)
bool
```

```
type(False)
bool
```

字符串是由引号包围的字符。你可以使用字符串来表示各种文本，用途广泛。以下是一个例子：

```
type("Hello")
str
```

> **注意**
> 你将在[第 4 章](#)中了解更多关于字符串和二进制字符串的内容。

一种特殊的类型 `NoneType` 只有一个值 `None`。它用于表示没有值的东西：

```
type(None)
NoneType
```

## 高级语言与低级语言

编写软件本质上就是给计算机下达指令。诀窍在于将动作从人类可理解的形式翻译成计算机可以理解的指令。如今的编程语言范围从非常接近计算机理解逻辑的方式到更接近人类语言。更接近计算机指令的语言被称为*低级语言*。机器码和汇编语言是低级语言的例子。使用这些语言，你可以完全控制计算机处理器的确切行为，但用它们编写代码是乏味且耗时的。

高级语言将指令组抽象成更大的功能块。这个谱系中的不同语言有各自独特的优势。例如，C 语言处于高级语言的低端，它使你能够直接管理程序的内存使用，并编写嵌入式系统所需的高度优化软件。相比之下，Python 处于高级语言的高端。它不允许你直接指定使用多少内存来保存数据，或者在完成后释放该内存。Python 的语法更接近人类语言中定义的逻辑，通常比低级语言更容易理解和编写。将动作从人类语言翻译成 Python 通常是一个快速且直观的过程。

## 语句

Python 程序由语句构建。每条语句可以被视为计算机应该执行的动作。如果你将软件程序比作 cookbook 中的食谱，那么语句就是单个指令，例如“将蛋黄打到变白”或“烘烤 15 分钟”。

最简单地说，Python 语句是一行代码，行尾表示语句结束。一个简单的语句可以调用单个函数，如这个表达式语句：

```
print("hello")
```

语句也可能更复杂，例如这个语句，它评估条件并根据该评估赋值变量：

[点击此处查看代码图像](link)

```
x,y = 5,6
bar = x**2 if (x < y) and (y or z) else x//2
```

Python 允许简单和复杂的语句。简单的 Python语句包括表达式、assert、赋值、pass、delete、return、yield、raise、break、continue、import、future、global 和 nonlocal 语句。本章涵盖其中一些简单语句，后续章节将涵盖其余大部分语句。[第 5 章](link)“执行控制”和[第 6 章](link)“函数”涵盖复杂语句。

## 多条语句

虽然单条语句足以定义一个程序，但大多数有用的程序都由多条语句组成。一条语句的结果可以被后续语句使用，通过组合操作来构建功能。例如，你可以使用以下语句将整数除法的结果赋值给一个变量，使用该结果计算另一个变量的值，然后在第三条语句中将这两个变量作为输入传递给 `print` 语句：

[Click here to view code image](link)

```
python
x = 23//3
y = x**2
print(f"x is {x}, y is {y}")
x is 7, y is 49
```

## 表达式语句

Python 表达式是一段求值为某个值（或 `None`）的代码。这个值可以是数学表达式、函数或方法调用等。表达式语句就是仅包含一个表达式但不捕获其输出以供进一步使用的语句。表达式语句通常只在交互式环境（如 IPython shell）中有用。在这种环境中，表达式运行后会向用户显示其结果。这意味着如果你在 shell 中，想知道某个函数的返回值或 12344 除以 12 是多少，你可以直接看到输出而无需编写显示它的代码。你也可以使用表达式语句来查看变量的值（如下例所示），或只是为了回显任何类型的显示值。以下是一些简单的表达式语句及其输出：

[Click here to view code image](link)

```
23 * 42
966
```

```
"Hello"
'Hello'
```

```
import os
os.getcwd()
'/content'
```

你会在本书中看到许多用于演示 Python 功能的表达式语句。在每种情况下，你都会先看到表达式，其结果在下一行显示。

## Assert 语句

assert 语句接受一个表达式作为参数，并确保其结果求值为 `True`。返回 `False`、`None`、零、空容器和空字符串的表达式求值为 `False`；所有其他值求值为 `True`。（容器在第 3 章“序列”和第 4 章“其他数据结构”中讨论。）如果表达式求值为 `False`，assert 语句会抛出错误，如下例所示：

[Click here to view code image]

```
assert(False)
---------------------------------------------------------------------------
AssertionError            Traceback (most recent call last)
<ipython-input-5-8808c4021c9c> in <module>()
----> 1 assert(False)
```

否则，assert 语句调用表达式并继续执行下一条语句，如下例所示：

```
assert(True)
```

你可以在调试时使用 assert 语句来确保你假设为真的某些条件确实如此。不过，这些语句确实会影响性能，所以如果你在开发时大量使用了它们，可能希望在生产环境中运行代码时禁用它们。如果你从命令行运行代码，可以添加 `-O`（optimize，优化）标志来禁用它们：

```
python -O my_script.py
```

## 赋值语句

变量是指向某段数据的名称。重要的是要理解，在赋值语句中，变量指向数据，而不是数据本身。同一个变量可以指向不同的项——甚至是不同类型的项。此外，你可以在不改变变量的情况下更改变量指向的数据。如本章前面的示例所示，变量使用赋值运算符（单个等号）进行赋值。变量名出现在运算符左侧，值出现在右侧。以下示例展示了如何将值 `12` 赋给变量 `x`，将文本 `'Hello'` 赋给变量 `y`：

```
x = 12
y = 'Hello'
```

变量赋值后，你可以在需要值的地方使用变量名。因此，你可以使用 `x` 变量进行数学运算，或使用 `y` 变量构建更大的文本片段，如下例所示：

[Click here to view code image](https://example.com)

```
answer = x - 3
print(f"{y} Jeff, the answer is {answer}")
Hello Jeff, the answer is 9
```

你可以看到 `x` 和 `y` 的值在变量插入的位置被使用。你可以通过用逗号分隔变量名和值，在一条语句中为多个变量赋值：

```
x, y, z = 1,'a',3.0
```

这里 `x` 被赋值为 `1`，`y` 为 `'a'`，`z` 为 `3.0`。

最佳实践是为变量赋予有意义的名称，以帮助解释其用途。例如，用 `x` 表示图形的 x 轴值是可以的，但用 `x` 来保存客户的名字就令人困惑；`first_name` 会是客户名字更清晰的变量名。

## Pass 语句

Pass 语句是占位符。它们本身不执行任何操作，但当代码需要语法上正确的语句时，可以使用 pass 语句。pass 语句由关键字 `pass` 组成，别无其他。pass 语句通常用于在规划代码设计时填充函数和类的框架（即，放入名称而不实现功能）。你将在[第 6 章](link)“函数”中了解更多关于函数的知识，在[第 14 章](link)中了解类。

## Delete 语句

delete 语句从运行中的程序中删除某些内容。它由 `del` 关键字后跟要删除的项（在括号中）组成。一旦删除该项，除非重新定义，否则无法再次引用它。以下示例展示了将值赋给变量然后删除：

[Click here to view code image](link)

```
python
polly = 'parrot'
del(polly)
print(polly)



NameError                         Traceback (most recent call last)
<ipython-input-6-c0525896ade9> in <module>()
      1 polly = 'parrot'
      2 del(polly)
----> 3 print(polly)

NameError: name 'polly' is not defined
```

当你在此示例中尝试使用 `print` 函数访问该变量时，会引发错误。

> **注意**
> 
> Python 有自己的垃圾回收系统，通常你不需要删除对象来释放内存，但有时你可能仍然想要移除它们。

## Return 语句

return 语句定义函数的返回值。你将在[第 6 章](chapter-6)中看到如何编写函数，包括使用 return 语句。

## Yield 语句

Yield 语句用于编写生成器函数，这是优化性能和内存使用的强大方式。我们在[第 13 章](chapter-13)“函数式编程”中介绍生成器。

## Raise 语句

本章前面的一些示例展示了导致错误的代码。程序运行期间发生的此类错误（与阻止程序运行的语法错误相对）称为*异常*。异常中断程序的正常执行，除非被处理，否则会导致程序退出。raise 语句既用于重新触发已捕获的异常，也用于引发内置异常或专门为程序设计的异常。Python 有许多内置异常，涵盖许多不同的用例（参见 [https://docs.python.org/3/library/exceptions.html#bltin-exceptions](https://docs.python.org/3/library/exceptions.html#bltin-exceptions)）。如果你想调用其中一个内置异常，可以使用 raise 语句，它由 `raise` 关键字后跟异常组成。例如，`NotImplementedError` 是在类层次结构中使用的错误，表示子类应该实现某个方法（参见[第 14 章](chapter-14)）。以下示例使用 raise 语句引发此错误：

[Click here to view code image](code-image)

```
python
raise NotImplementedError
---------------------------------------------------------------------------
NotImplementedError       Traceback (most recent call last)
<ipython-input-1-91639a24e592> in <module>()
----> 1 raise NotImplementedError
```

## Break 语句

你可以使用 break 语句在循环的正常循环条件之前结束循环

被满足。循环和 break 语句在[第 5 章](link)中介绍。

## Continue 语句

你可以使用 continue 语句来跳过循环的某一次迭代。这些语句也在[第 5 章](link)中介绍。

## Import 语句

编写软件最强大的功能之一就是能够在不同上下文中复用代码片段。Python 代码可以保存在文件中（使用 .py 扩展名）；如果这些文件设计用于复用，它们被称为*模块*。当你运行 Python 时，无论是在交互式会话中还是作为独立程序，某些功能可作为核心语言功能使用，这意味着你可以直接使用它们，无需额外设置。当你安装 Python 时，这些核心功能会被安装，Python 标准库也会被安装。这个库是一系列模块，你可以将它们引入你的 Python 会话以扩展功能。要在代码中使用这些模块之一，你需要使用 import 语句，它由关键字 `import` 和要导入的模块名称组成。以下示例展示了如何导入 `os` 模块，该模块用于与操作系统交互：

```
python
import os
```

一旦 `os` 被导入，你就可以像它是内置的一样使用该模块的功能。`os` 模块有一个 `listdir` 函数，用于列出当前目录的内容：

[Click here to view code image](link)

```
python
os.listdir()
['.config', 'sample_data']
```

当模块或模块组准备进行更广泛的分发时，它们被称为*包*。Python 的一个吸引人之处，尤其是对于数据科学而言，是其庞大的第三方包生态系统。这些包可以是你或你组织本地的，但大多数公共包托管在 Python 包索引 [pypi.org](link) 上。要使用这些包之一，你必须先安装它，通常使用 `pip`（Python 的标准包管理器）。例如，要在本地安装著名的实用 Pandas 库，你可以在命令行运行以下命令：

```
pip install pandas
```

然后将其导入你的代码：

```
import pandas
```

你也可以在导入时给模块起别名。例如，将 Pandas 导入为 `pd` 是一个常见的惯例：

```
import pandas as pd
```

然后你可以使用别名而不是模块名来引用该模块，如本例所示：

[Click here to view code image](link)

```
pd.read_excel('/some_excel_file.xls')
```

你还可以使用 `from` 关键字与 `import` 一起导入模块的特定部分：

[Click here to view code image](link)

```
from os import path
path
<module 'posixpath' from '/usr/lib/python3.6/posixpath.py'>
```

此示例从 `os` 模块导入子模块 path。你现在可以在程序中使用 `path`，就像它是由你自己的代码定义的一样。

## Future 语句

Future 语句允许你使用属于未来版本的某些模块。本书不介绍它们，因为它们在数据科学中很少使用。

## Global 语句

程序中的*作用域*指的是共享名称和值定义的环境。前面你看到，当你在赋值语句中定义变量时，该变量会保留其名称和值以供后续语句使用。这些语句被称为共享*作用域*。当你开始编写函数（在[第 6 章](chapter-6)中）和类（在[第 14 章](chapter-14)中）时，你会遇到不共享的作用域。使用 global 语句是在不同作用域之间共享变量的一种方式。（你将在[第 13 章](chapter-13)中了解更多关于 global 语句的内容。）

## Nonlocal 语句

使用 nonlocal 语句是跨作用域共享变量的另一种方式。global 变量在整个模块中共享，而 nonlocal 语句则封闭当前作用域。Nonlocal 语句仅在多个嵌套作用域中有价值，你在非常特殊的情况之外不需要它们，因此本书不介绍它们。

## Print 语句

当你在交互式环境中工作时，例如 Python shell、IPython 或由此延伸的 Colab 笔记本，你可以使用表达式语句来查看任何 Python 表达式的值。（*表达式*是计算为值的代码片段。）在某些情况下，你可能需要以其他方式输出文本，例如在命令行或云函数中运行程序时。在这种情况下显示输出最基本的方式是使用 print 语句。默认情况下，`print` 函数将文本输出到标准输出流。你可以将任何内置类型或大多数其他对象作为参数传递给 print 进行打印。考虑这些示例：

```
python
print(1)
1
```

```
python
print('a')
a
```

你也可以传递多个参数，它们会打印在同一行：

```
python
print(1, 'b')
1 b
```

你可以使用可选参数来定义提供多个参数时项目之间使用的分隔符：

```
print(1,'b',sep='->')
1->b
```

你甚至可以打印 `print` 函数本身：

[Click here to view code image](link)

```
print(print)
<built-in function print>
```

# 执行基本数学运算

你可以将 Python 用作计算器。基本数学运算内置在核心功能中。你可以在交互式 shell 中进行数学运算，或在程序中使用计算结果。以下是 Python 中加法、减法、乘法、除法和幂运算的示例：

```
2 + 3
5
```

```
5 - 6
-1
```

```
3*4
12
```

```
9/3
3.0
```

```
2**3
8
```

注意，除法返回浮点数，即使使用的是整数。如果你想将除法结果限制为整数，可以使用双斜杠，如本例所示：

```
5//2
```

另一个方便的运算符是取模，它返回除法的余数。要执行取模运算，你需要使用百分号：

```
5%2
1
```

取模在判断一个数是否是另一个数的因数时很有用（此时结果为零）。此示例使用 `is` 关键字来测试取模结果是否为零：

```
14 % 7 is 0
True
```

我们将在第二部分"数据科学库"中查看更多数学运算。

# 使用点符号处理类和对象

在[第 14 章](#)中，你将学习如何定义自己的类和对象。现在，你可以将对象视为功能与数据的捆绑。Python 中的大多数事物都有附加的属性或方法。要访问对象的属性或方法（即附加到对象的函数），你需要使用点语法。要访问属性，只需在对象名称后使用点，后跟属性名称。

以下示例展示了如何访问整数的 `numerator` 属性：

```
a_number = 2
a_number.numerator
```

访问对象方法的方式类似，但后面要跟括号。以下示例使用同一整数的 `to_bytes()` 方法：

[Click here to view code image](#)

```
a_number.to_bytes(8, 'little')
b'\x02\x00\x00\x00\x00\x00\x00

## 序列

> 使用不恰当的数据所产生的错误，远比不使用任何数据要少得多。

查尔斯·巴贝奇

## 本章内容

- 序列的通用操作
- 列表与元组
- 字符串及其方法
- 范围

在第2章“Python 基础”中，你已经了解了类型集合。本章将介绍一组名为**序列**的内置类型。序列是一种有序的、有限的集合。你可以把序列想象成图书馆里的书架，书架上的每一本书都有一个位置，只要你知道它的位置，就能轻松找到。这些书是有序排列的，每本书（除了两端的书）都有前后相邻的书。你可以往书架上添加书籍，也可以移除它们，书架也可能是空的。构成序列的内置类型包括列表、元组、字符串、二进制字符串和范围。本章将介绍这些类型的共同特性及各自的特点。

## 通用操作

序列家族共享相当多的功能。具体来说，有一些使用序列的方式适用于该组的大多数成员。有些操作与序列的有限长度有关，有些用于访问序列中的元素，还有些用于基于序列的内容创建新序列。

### 成员检测

你可以使用 `in` 操作来检测某个元素是否是序列的成员。如果序列中包含一个与所检测元素相等的元素，该操作返回 `True`，否则返回 `False`。以下是使用 `in` 对不同序列类型进行检测的示例：

[Click here to view code image](link)

```
'first' in ['first', 'second', 'third']
True

23 in (23,)
True

'b' in 'cat'
False

b'a' in b'ieojjza'
True
```

你可以将关键字 `not` 与 `in` 结合使用，来检查某个元素是否不在序列中：

```
'b' not in 'cat'
True

```

你最有可能在以下两个地方使用 `in` 和 `not in`：一是在交互式会话中探索数据时，二是作为 `if` 语句的一部分（参见[第5章](link)，“执行控制”）。

### 索引

由于序列是一个有序的元素系列，你可以通过元素的位置或*索引*来访问它。索引从0开始，最大值为元素个数减1。例如，在一个包含8个元素的序列中，第一个元素的索引为0，最后一个元素的索引为7。

要通过索引访问元素，你需要在索引数字外加上方括号。以下示例定义了一个字符串，并使用索引数字访问其第一个和最后一个子字符串：

[Click here to view code image](...)

```
name = "Ignatius"
name[0]
'I'

name[4]
't'
```

你也可以使用负数索引，从序列末尾开始计数：

```
name[-1]
's'

name[-2]
'u'
```

### 切片

你可以使用索引来创建新序列，这些新序列代表原序列的子序列。在方括号中，提供子序列的起始和结束索引数字，中间用冒号分隔，即可返回一个新序列：

[Click here to view code image](...)

```
name = "Ignatius"
name[2:5]
'nat'
```

返回的子序列包含从第一个索引开始，直到但不包括结束索引的元素。如果省略起始索引，子序列从父序列的开头开始；如果省略结束索引，子序列延伸到序列的末尾：

```
name[:5]
'Ignat'
```

```
name[4:]
'tius'
```

你可以使用负数索引来创建从序列末尾开始计数的切片。以下示例展示了如何获取字符串的最后三个字母：

```
name[-3:]
'ius'
```

如果你想让切片跳过某些元素，可以提供第三个参数来指示步长。因此，如果你有一个整数列表序列，如前所示，你可以仅使用起始和结束索引数字来创建切片：

[Click here to view code image](link)

```
scores = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
scores[3:15]
[3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
```

但你也可以指定步长，例如以3为步长计数：

```
scores[3:15:3]
[3, 6, 9, 12]
```

要反向计数，你需要使用负步长：

```
scores[18:0:-4]
[18, 14, 10, 6, 2]
```

### 查询

你可以对序列执行通用操作来获取关于它们的信息。由于序列是有限的，它有长度，你可以使用 `len` 函数来获取：

```
name = "Ignatius"
len(name)
8
```

你可以使用 `min` 和 `max` 函数分别找到最小和最大的元素：

[Click here to view code image]

```
scores = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
min(scores)
0
max(name)
'u'
```

这些方法假设序列的内容可以以某种方式进行比较，从而暗示一种顺序。对于允许混合元素类型的序列类型，如果内容无法比较，就会发生错误：

[Click here to view code image]

```
max(['Free', 2, 'b'])
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-15-d8babe38f9d9> in <module>()
----> 1 max(['Free', 2, 'b'])
TypeError: '>' not supported between instances of 'int' and 'str'
```

你可以使用 `count` 方法来查找某个元素在序列中出现的次数：

```
name.count('a')
1
```

你可以使用 `index` 方法来获取某个元素在序列中的索引：

```
name.index('s')
7
```

你可以使用 `index` 方法的结果来创建到某个元素为止的切片，例如字符串中的一个字母：

[Click here to view code image](link)

```
name[:name.index('u')]
'Ignati'
```

### 数学运算

你可以对相同类型的序列执行加法和乘法运算。当你这样做时，你是对序列本身执行这些操作，而不是对其内容。因此，例如，将列表 [1] 加到列表 [2] 上会产生列表 [1,2]，而不是 [3]。以下是使用加号 (+) 运算符从三个独立的字符串创建新字符串的示例：

[Click here to view code image](link)

```
"prefix" + "-" + "postfix"
'prefix-postfix'
```

乘法 (*) 运算符通过对整个序列执行多次加法来工作，而不是对其内容：

```
[0,2] * 4
[0, 2, 0, 2, 0, 2, 0, 2]
```

这是设置具有默认值的序列的一种有用方法。例如，假设你想在列表中跟踪一组固定数量的参与者的分数。你可以通过乘法来初始化该列表，使其为每个参与者都有一个初始分数：

[Click here to view code image](link)

```
num_participants = 10
scores = [0
```

列表和元组是可以容纳任何类型对象的序列。它们的内容可以是混合类型，因此你可以在同一列表中拥有字符串、整数、实例、浮点数和其他任何内容。列表和元组中的元素用逗号分隔。列表中的元素用方括号括起来，元组中的元素用圆括号括起来。列表和元组的主要区别在于列表是*可变的*，而元组是*不可变的*。这意味着你可以更改列表的内容，但一旦创建了元组，就无法更改它。如果你想更改元组的内容，需要基于当前元组的内容创建一个新的。由于可变性的差异，列表比元组具有更多的功能——而且它们也占用更多的内存。

## 创建列表和元组

你可以使用列表构造器 `list()` 或直接使用方括号语法来创建列表。例如，要创建带有初始值的列表，只需在方括号中提供值：

[Click here to view code image](link)

```
some_list = [1,2,3]
some_list
[1, 2, 3]
```

你可以使用元组构造器 `tuple()` 或使用圆括号来创建元组。如果你想创建只有一个元素的元组，必须在该元素后面加上逗号，否则 Python 会将圆括号解释为逻辑分组而非元组。你也可以不使用圆括号，只需在元素后面加上逗号即可创建元组。[清单 3.1](#) 提供了创建元组的示例。

**清单 3.1 创建元组**

[Click here to view code image](link)

```
tup = (1,2)
tup
(1,2)
```

```
tup = (1,)
tup
(1,)

tup = 1,2,
tup
(1,2)

> **警告**

一个常见但隐蔽的 bug 是在函数的参数后面留下尾随逗号。这会将参数变成包含原始参数的元组。因此，函数 `my_function(1, 2,)` 的第二个参数将是 `(2,)` 而不是 `2`。

你也可以使用列表或元组的构造函数，并以序列作为参数。下面的示例使用了一个字符串，并创建了一个包含该字符串中字符的列表：

[点击此处查看代码图像](link)

```
name = "Ignatius"
letters = list(name)
letters
['I', 'g', 'n', 'a', 't', 'i', 'u', 's']
```

## 添加和删除列表项

你可以向列表中添加项，也可以从列表中删除项。要理解其工作原理，可以将列表想象成一摞书。向列表中添加项最高效的方法是使用 `append` 方法，它将一项添加到列表末尾，就像你可以轻松地将一本书放到书堆顶部一样。要将项添加到列表中的其他位置，可以使用 `insert` 方法，并以你希望放置新项的索引号作为参数。这比使用 `append` 方法的效率低，因为列表中的其他项可能需要移动以腾出空间给新项；不过，这通常只在非常大的列表中才会成为问题。[清单 3.2](#) 展示了追加和插入的示例。

### 清单 3.2 追加和插入列表项

[点击此处查看代码图像](#)

```
flavours = ['Chocolate', 'Vanilla']
flavours
['Chocolate', 'Vanilla']

flavours.append('SuperFudgeNutPretzelTwist')
flavours
['Chocolate', 'Vanilla', 'SuperFudgeNutPretzelTwist']

flavours.insert(0,"sourMash")
flavours
['sourMash', 'Chocolate', 'Vanilla', 'SuperFudgeNutPretzelTwist']
```

要从列表中删除一项，可以使用 `pop` 方法。不带参数时，该方法删除最后一项。通过使用可选的索引参数，可以指定特定的项。无论哪种情况，该项都会从列表中删除并返回。

下面的示例弹出列表中的最后一项，然后弹出索引 0 处的项。你可以看到两项在被弹出时都被返回了，然后它们就从列表中消失了：

[点击此处查看代码图像](#)

```
flavours.pop()
'SuperFudgeNutPretzelTwist'

flavours.pop(0)
'sourMash'

flavours
 ['Chocolate', 'Vanilla']
```

要将一个列表的内容添加到另一个列表，可以使用 `extend` 方法：

[点击此处查看代码图像](#)

```
deserts = ['Cookies', 'Water Melon']
```

```
desserts
['Cookies', 'Water Melon']
```

```
desserts.extend(flavours)
desserts
['Cookies', 'Water Melon', 'Chocolate', 'Vanilla']
```

该方法修改第一个列表，使其内容后面追加第二个列表的内容。

## 嵌套列表初始化

有一个棘手的 bug 会让 Python 初学者中招。它涉及将列表的可变性与序列乘法的特性结合起来。如果你想初始化一个包含四个子列表的列表，可能会尝试像这样将单个列表放在列表中乘以某个数：

[点击此处查看代码图像](link)

```
lists = [[]] * 4
lists
[[], [], [], []]
```

这看起来成功了，直到你修改其中一个子列表：

[点击此处查看代码图像](link)

```
lists[-1].append(4)
lists
[[4], [4], [4], [42365]]
```

所有子列表都被修改了！这是因为乘法只初始化了一个列表，并将其引用了四次。这些引用看起来是独立的，直到你尝试修改其中一个。解决方法是使用列表推导式（在[第 13 章](link)"函数式编程"中进一步讨论）：

[点击此处查看代码图像](link)

```
lists = [[] for _ in range(4)]
lists[-1].append(4)
lists
```

```
[[], [], [], [4]]
```

## 解包

你可以在一行中从列表或元组给多个变量赋值：

```
a, b, c = (1,3,4)
a
1

b
3

c
4
```

或者，如果你想将多个值赋给一个变量，同时将单个值赋给其他变量，可以在将接收多个值的变量旁边使用 `*`。然后该变量会吸收所有未分配给其他变量的项：

点击此处查看代码图像

```
*first, middle, last = ['horse', 'carrot', 'swan', 'burrito', 'fly']
first
['horse', 'carrot', 'swan']

last
'fly'

middle
'burrito'
```

## 列表排序

对于列表，你可以使用内置的 sort 和 reverse 方法来改变内容的顺序。与序列的 min 和 max 函数类似，这些方法只有在内容可比较时才能工作，如下例所示：

[点击此处查看代码图像](link)

```
name = "Ignatius"
letters = list(name)
letters
['I', 'g', 'n', 'a', 't', 'i', 'u', 's']
```

```
letters.sort()
letters
['I', 'a', 'g', 'i', 'n', 's', 't', 'u']
```

```
letters.reverse()
letters
['u', 't', 's', 'n', 'i', 'g', 'a', 'I']
```

## 字符串

字符串是字符的序列。在 Python 中，字符串默认是 Unicode 的，任何 Unicode 字符都可以是字符串的一部分。字符串由引号包围的字符表示。单引号或双引号都可以使用，用它们创建的字符串是相等的：

[点击此处查看代码图像](link)

```
'Here is a string'
'Here is a string'

"Here is a string" == 'Here is a string'
True
```

如果你想在字符串中的某个词或某些词周围包含引号，需要使用一种引号（单引号或双引号）来包围该词或这些词，并使用另一种引号来包围整个字符串。下面的示例展示了用双引号包围的词 *is*，以及用单引号包围的整个字符串：

[点击此处查看代码图像](link)

```
'Here "is" a string'
```

```
'Here "is" a string'
```

多行字符串用三组双引号包围，如下例所示：

[点击此处查看代码图像](link)

```
a_very_large_phrase = """
Wikipedia is hosted by the Wikimedia Foundation,
a non-profit organization that also hosts a range of other
projects.
"""
```

在 Python 字符串中，你可以使用特殊字符，每个特殊字符前面都有一个反斜杠。特殊字符包括 `\t` 表示制表符，`\r` 表示回车，`\n` 表示换行。这些字符在打印时会被解释为特殊含义。虽然这些字符通常很有用，但如果你要表示 Windows 路径，它们可能会带来不便：

[点击此处查看代码图像](link)

```
windows_path = "c:\row\the\boat\now"
print(windows_path)
```

```
ow heoat
	ow
```

对于这种情况，你可以使用 Python 的原始字符串类型，它会按字面意义解释所有字符。你可以通过在字符串前加上 `r` 来表示原始字符串类型：

[点击此处查看代码图像](link)

```
windows_path = r"c:\row\the\boat\now"
print(windows_path)
c:\row\the\boat\now
```

如[清单 3.3](#) 所示，有许多字符串辅助函数可以帮助你处理不同的大小写形式。

### 清单 3.3 字符串辅助函数

[点击此处查看代码图像](link)

```
python
captain = "Patrick Tayluer"
captain
'Patrick Tayluer'

captain.capitalize()
'Patrick tayluer'

captain.lower()
'patrick tayluer'

captain.upper()
'PATRICK TAYLUER'

captain.swapcase()
'pATRICK tAYLUER'

captain = 'patrick tayluer'
captain.title()
'Patrick Tayluer'
```

Python 3.6 引入了格式化字符串，即 f-string。你可以在运行时使用替换字段将值插入到 f-string 中，替换字段由花括号分隔。你可以将任何表达式（包括变量）插入到替换字段中。f-string 前面加上 `F` 或 `f`，如下例所示：

[点击此处查看代码图像](link)

```
python
strings_count = 5
frets_count = 24
f"Noam Pikelny's banjo has {strings_count} strings and {frets_count} frets"
'Noam Pikelny\'s banjo has 5 strings and 24 frets'
```

这个示例展示了如何将数学表达式插入到替换字段中：

[点击此处查看代码图像](link)

```
python
a = 12
b = 32
f"{a} times {b} equals {a*b}"
'12 times 32 equals 384'
```

本示例展示了如何将列表中的项插入到替换字段中：

[点击此处查看代码图像](link)

```
players = ["Tony Trischka", "Bill Evans", "Alan Munde"]
f"Performances will be held by {players[1]}, {players[0]}, and {players[2]}"
'Performances will be held by Bill Evans, Tony Trischka, and Alan Munde'
```

## 范围

使用 range 对象是表示一系列按值排序的数字的高效方式。它们主要用于指定循环应该运行的次数。[第 5 章](link)将介绍循环。range 对象可以接受起始值（可选）、结束值和步长（可选）参数。与切片类似，起始值包含在范围内，而结束值不包含。同样与切片类似，你可以使用负步长来倒数。range 对象在请求时才计算数字，因此它们不需要为大范围存储更多内存。[清单 3.4](link)演示了如何使用可选参数和不使用可选参数来创建范围。本清单从范围生成列表，以便你可以看到范围将提供的完整内容。

清单 3.4 **创建范围**

[点击此处查看代码图像](link)

```
range(10)
range(0, 10)

list(range(1, 10))
[1, 2, 3, 4, 5, 6, 7, 8, 9]

list(range(0, 10, 2))
[0, 2, 4, 6, 8]

list(range(10, 0, -2))
[10, 8, 6, 4, 2]
```

## 小结

本章涵盖了被称为序列的重要类型组。序列是一个有序的、有限的项目集合。列表和元组可以包含混合类型。列表在创建后可以修改，但元组不能。字符串是文本序列。range 对象用于描述数字范围。列表、字符串和范围是 Python 中最常用的类型之一。

## 问题

- 1. 如何测试 `a` 是否在列表 `my_list` 中？
- 2. 如何找出 `b` 在名为 `my_string` 的字符串中出现的次数？
- 3. 如何将 `a` 添加到列表 `my_list` 的末尾？
- 4. 字符串 `'superior'` 和 `"superior"` 是否相等？
- 5. 如何创建一个从 3 到 13 的范围？

# 4

## 其他数据结构

> 统计思维终有一天会像读写能力一样，成为高效公民所必需的。

Samuel S. Wilks

## 本章内容

- 创建字典
- 访问和更新字典内容
- 创建集合
- 集合操作

基于顺序的数据表示是强大的，但其他数据表示也是可能的。字典和集合是不依赖于数据顺序的数据结构。两者都是强大的模型，是 Python 工具箱中不可或缺的部分。

## 字典

假设你正在进行一项研究，以确定学生身高与平均绩点（GPA）之间是否存在相关性。你需要一种数据结构来表示单个学生的数据，包括该人的姓名、身高和 GPA。你可以将信息存储在列表或元组中。不过，你必须跟踪哪个索引代表哪部分数据。更好的表示方式是为数据添加标签，这样就不需要跟踪从索引到属性的映射关系。你可以使用字典来存储键/值对形式的数据。字典中的每个项目（即值）都通过键来访问。这种查找非常高效，比搜索长序列快得多。

对于键/值对，键和值之间用冒号分隔。你可以呈现多个键/值对，用逗号分隔并用花括号括起来。因此，学生记录的字典可能如下所示：

[点击此处查看代码图像](about:blank)

```
{ 'name': 'Betty', 'height': 62, 'gpa': 3.6 }
```

该字典的键是字符串 `'name'`、`'height'` 和 `'gpa'`。每个键指向一条数据：`'name'` 指向字符串 `'Betty'`，`'height'` 指向整数 `62`，`'gpa'` 指向浮点数 `3.6`。值可以是任何类型，尽管键的类型有一些限制，本章后面将讨论。

## 创建字典

你可以创建带有或不带有初始数据的字典。你可以使用 `dict()` 构造方法或简单地使用花括号来创建空字典：

[点击此处查看代码图像](about:blank)

```
dictionary = dict()
dictionary
{}
```

```
dictionary = {}
dictionary
{}
```

第一个示例使用 `dict()` 构造方法创建了一个空字典，并将其赋值给名为 `dictionary` 的变量。第二个示例使用花括号创建了一个空字典，并赋值给同一个变量。每个示例都产生一个空字典，用空花括号表示。

你还可以创建带有初始数据的字典。一种方法是将键和值作为命名参数传入，如下例所示：

点击此处查看代码图像

```
subject_1 = dict(name='Paula', height=64, gpa=3.8, ranking=1)
```

另一种替代方法是将键/值对作为列表或元组的列表或元组传入构造方法，每个子列表都是一个键/值对：

点击此处查看代码图像

```
subject_2 = dict([['name', 'Paula'], ['height', 64], ['gpa', 3.8], ['ranking', 1]])
```

第三种方法是使用花括号创建字典，键和值用冒号配对，并用逗号分隔：

点击此处查看代码图像

```
subject_3 = {'name': 'Paula', 'height': 64, 'gpa': 3.8, 'ranking': 1}
```

这三种方法创建的字典在评估时都是相同的，只要使用相同的键和值：

点击此处查看代码图像

```
subject_1 == subject_2 == subject_3
True
```

## 使用键进行访问、添加和更新

字典键提供了访问和更改数据的方法。通常通过相关键在方括号中的方式来访问数据，这与访问序列中的索引非常相似：

点击此处查看代码图像

```
student_record = {'name': 'Paula', 'height': 64, 'gpa': 3.8}
student_record['name']
'Paula'
```

```
student_record['height']
64
```

```
student_record['gpa']
3.8
```

如果你想向现有字典添加新的键/值对，可以使用相同的语法将值赋给该槽位：

[点击此处查看代码图像]

```
student_record['applied'] = '2019-10-31'
student_record
{'name': 'Paula',
 'height': 64,
 'gpa': 3.8,
 'applied': '2019-10-31'}
```

新的键/值对现在包含在原始字典中。

如果你想更新现有键的值，也可以使用方括号语法：

[点击此处查看代码图像]

```
student_record['gpa'] = 3.0
student_record['gpa']
3.0
```

递增数值数据的一种便捷方式是使用 `+=` 运算符，这是通过相加来更新值的快捷方式：

[点击此处查看代码图像]

```
student_record['gpa'] += 1.0
student_record['gpa']
4.0
```

## 从字典中删除项目

有时你需要删除数据，例如当字典包含个人可识别信息（PII）时。假设你的数据包含学生 ID，但这个 ID 对某项研究无关紧要。为了保护学生的隐私，你可以将 ID 的值更新为 `None`：

[点击此处查看代码图像](about:blank)

```
student_record = {'advisor': 'Pickerson',
                  'first': 'Julia',
                  'gpa': 4.0,
                  'last': 'Brown',
                  'major': 'Data Science',
                  'minor': 'Math'}

student_record['id'] = None
student_record
{'advisor': 'Pickerson',
 'first': 'Julia',
 'gpa': 4.0,
 'id': None,
 'last': 'Brown',
 'major': 'Data Science',
 'minor': 'Math'}
```

这将阻止任何人使用 ID。

另一种选择是使用 `del()` 函数完全删除键/值对。该函数以带有方括号中键的字典作为参数，并删除相应的键/值对：

[点击此处查看代码图像](about:blank)

```
del(student_record['id'])
student_record
{'advisor': 'Pickerson',
 'first': 'Julia',
 'gpa': 4.0,
 'last': 'Brown',
 'major': 'Data Science',
 'minor': 'Math'}
```

> **注意**
> 
> 当然，要真正保护受试者的身份，你还想删除该人的姓名以及任何其他 PII。

## 字典视图

*字典视图*是提供字典内部信息的对象。共有三种视图：`dict_keys`、`dict_values` 和 `dict_items`。每种视图类型让你从不同的角度观察字典。

字典有一个 `keys()` 方法，它返回一个 `dict_keys` 对象。该对象让你能够访问字典当前的键：

```
python
keys = subject_1.keys()
keys
dict_keys(['name', 'height', 'gpa', 'ranking'])
```

`values()` 方法返回一个 `dict_values` 对象，让你能够访问字典中存储的值：

```
python
values = subject_1.values()
values
dict_values(['Paula', 64, 4.0, 1])
```

`items()` 方法返回一个 `dict_items` 对象，它表示字典中的键/值对：

```
python
items = subject_1.items()
items
dict_items([('name', 'Paula'), ('height', 64), ('gpa', 4.0), ('ranking', 1)])
```

你可以使用 `in` 运算符在这些视图中测试成员关系。下面的示例展示了如何检查键 `'ranking'` 是否在该字典中：

```
python
'ranking' in keys
True
```

这个示例展示了如何检查整数 `1` 是否是字典中的值之一：

```
1 in values
True
```

这个示例展示了如何检查键/值对 `'ranking'` 映射到 `1` 是否成立：

```
('ranking',1) in items
True
```

从 Python 3.8 开始，字典视图是动态的。这意味着如果你在获取视图后修改字典，视图会反映新的变化。例如，假设你想从上面访问了视图的字典中删除一个键/值对，如下所示：

```
del(subject_1['ranking'])
subject_1
{'name': 'Paula', 'height': 64, 'gpa': 4.0}
```

该键/值对也会从视图对象中删除：

```
'ranking' in keys
False
```

```
1 in values
False
```

```
('ranking',1) in items
False
```

每种字典视图类型都有长度，你可以使用与序列相同的 `len` 函数来访问：

```
len(keys)
3
```

```
len(values)
3

len(items)
3
```

从 Python 3.8 开始，你可以在 `dict_key` 视图上使用 `reversed` 函数来获取反向顺序的视图：

```
keys
dict_keys(['name', 'height', 'gpa'])

list(reversed(keys))
['gpa', 'height', 'name']
```

`dict_key` 视图是类集合对象，这意味着许多集合操作可以在它们上面使用。这个示例展示了如何创建两个字典：

```
admission_record = {'first':'Julia',
                    'last':'Brown',
                    'id': 'ax012E4',
                    'admitted': '2020-03-14'}
student_record = {'first':'Julia',
                  'last':'Brown',
                  'id': 'ax012E4',
                  'gpa':3.8,
                  'major':'Data Science',
                  'minor': 'Math',
                  'advisor':'Pickerson'}
```

然后你可以测试键的相等性：

```
admission_record.keys() == student_record.keys()
False
```

你也可以查找对称差集：

```
python
admission_record.keys() ^ student_record.keys()
{'admitted', 'advisor', 'gpa', 'major', 'minor'}
```

下面是如何查找交集：

```
python
admission_record.keys() & student_record.keys()
{'first', 'id', 'last'}
```

下面是如何查找差集：

```
python
admission_record.keys() - student_record.keys()
{'admitted'}
```

下面是如何查找并集：

```
python
admission_record.keys() | student_record.keys()
{'admitted', 'advisor', 'first', 'gpa', 'id', 'last', 'major', 'minor'}
```

> **注意**
> 你将在下一节中了解更多关于集合和集合操作的内容。

`key_item` 视图最常见的用途是遍历字典并对每个键/值对执行操作。下面的示例使用 `for` 循环（参见第 5 章"执行控制"）来打印每对键值：

```
python
for k,v in student_record.items():
    print(f"{k} => {v}")
first => Julia
last => Brown
gpa => 4.0
major => Data Science
minor => Math
advisor => Pickerson
```

你也可以根据需要，对 `dict_keys` 或 `dict_values` 使用类似的循环。

## 检查字典是否包含某个键

你可以使用 `dict_key` 和 `in` 运算符来检查某个键是否在字典中：

```

'last' in student_record.keys()
True
```

作为快捷方式，你也可以在不显式调用 `dict_key` 视图的情况下测试键。相反，你直接使用 `in` 与字典进行判断：

```

'last' in student_record
True
```

如果你想遍历字典的键，这也同样适用。你不需要直接访问 `dict_key` 视图：

```

for key in student_record:
    print(f"key:  {key}")
key: first
key: last
key: gpa
key: major
key: minor
key: advisor
```

## `get` 方法

尝试使用方括号语法访问字典中不存在的键会导致错误：

```

student_record['name']
```

```

---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
<ipython-input-18-962c04650d3e> in <module>()
----> 1 student_record['name']
      KeyError: 'name'
```

这类错误会阻止在笔记本外部运行的程序继续执行。避免这些错误的一种方法是，在访问之前先测试键是否在字典中：

```
python
if 'name' in student_record:
    student_record['name']
```

这个示例使用了一个 `if` 语句，仅在键 'name' 存在于字典中时才访问它。（有关 `if` 语句的更多信息，参见第 5 章。）

为了方便，字典有一个 `get()` 方法，专门用于安全地访问可能缺失的键。默认情况下，如果键缺失，该方法返回 `None` 常量：

```
python
print( student_record.get('name') )
None
```

你也可以提供第二个参数，作为键缺失时返回的值：

```
python
student_record.get('name', 'no-name')
'no-name'
```

你还可以将多个 `get` 语句链式连接在一起：

```
python
student_record.get('name', admission_record.get('first', 'no-name'))
 'Julia'
```

这个示例尝试从字典 `student_record` 中获取键 `'name'` 的值，如果缺失，则尝试从字典 `admission_record` 中获取键 `'first'` 的值，如果该键也缺失，则返回默认值 `'no-name'`。

## 有效的键类型

你可以更改某些对象的值，但其他对象具有静态值。值可以更改的对象称为*可变的*。正如你已经看到的，列表是可变对象；其他值可以更改的对象也是可变的。另一方面，你无法更改不可变对象的值。不可变对象包括整数、字符串、range 对象、二进制字符串和元组。

除了某些元组之外，不可变对象可以用作字典中的键：

```
python
{ 1         : 'an integer',
  'string'  : 'a string',
  ('item',) : 'a tuple',
  range(12) : 'a range',
  b'binary' : 'a binary string' }
```

可变对象（如列表）不是字典的有效键。如果你尝试使用列表作为键，会遇到错误：

```
python
{('item',): 'a tuple',
1: 'an integer',
b'binary': 'a binary string',
range(0, 12): 'a range',
'string': 'a string',
['a', 'list'] : 'a list key' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-31-1b0e555de2b5> in <module>()
```

```
----> 1 { ['a', 'list'] : 'a list key' }
TypeError: unhashable type: 'list'
```

内容不可变的元组可以用作字典键。因此，由数字、字符串和其他元组组成的元组都是有效的键：

[Click here to view code image]

```
tuple_key = (1, 'one', 1.0, ('uno',))
{ tuple_key: 'some value' }
{(1, 'one', 1.0, ('uno',)): 'some value'}
```

如果元组包含可变对象（如列表），则该元组不是有效的键：

[Click here to view code image]

```
bad_tuple = ([1, 2], 3)
{ bad_tuple: 'some value' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-28-b2cddfddda91e> in <module>()
      1 bad_tuple = ([1, 2], 3)
----> 2 { bad_tuple: 'some value' }
TypeError: unhashable type: 'list'
```

## The hash Method

你可以将字典视为将值存储在类似列表的索引结构中，并通过一种方法快速可靠地将键对象映射到相应的索引号。这种方法称为哈希函数，可以在不可变的 Python 对象上找到，即 `__hash__()` 方法。它设计为在后台使用，但也可以直接调用：

[Click here to view code image]

```
a_string = 'a string'
a_string.__hash__()
4815474858255585337
```

```
python
a_tuple = 'a','b',
a_tuple.__hash__()
7273358294597481374
```

```
python
a_number = 13
a_number.__hash__()
13
```

这个 `hash` 函数使用对象的值来产生一致的输出。因此，对于可变对象，无法产生一致的哈希值。你无法获取可变对象（如列表）的哈希值：

[Click here to view code image](link)

```
python
a_list = ['a','b']
a_list.__hash__()
---------------------------------------------------------------------------
TypeError Traceback (most recent call last) <ipython-input-40-c4f99d4ea902> in
<module>()
      1 a_list = ['a','b']
----> 2 a_list.__hash__()
TypeError: 'NoneType' object is not callable
```

字典和列表是 Python 中最常用的数据结构。它们为你提供了很好的方式来组织数据，以便进行有意义的快速查找。

> **Note**
> 
> 虽然键/值查找机制不依赖于数据的顺序，但从 Python 3.7 开始，键的顺序反映了它们被插入的顺序。

## Sets

Python 的集合数据结构是你可能在数学中熟悉的集合的实现。*集合*是唯一项的无序集合。你可以将集合想象成一个不允许重复对象的魔法袋子。集合中的项可以是任何可哈希类型。

集合在 Python 中表示为用花括号括起来的逗号分隔项列表：

```
{ 1, 'a', 4.0 }
```

你可以使用 `set()` 构造函数或直接使用花括号来创建集合。但是，当你使用空花括号时，你创建的是空字典，而不是空集合。如果你想创建空集合，必须使用 `set()` 构造函数：

[Click here to view code image](about:blank)

```
empty_set = set()
empty_set
set()
```

```
empty_set = {}
empty_set
{}
```

你可以使用构造函数或花括号来创建带有初始值的集合。

你可以提供任何类型的序列作为参数，将返回一个基于序列中唯一项的集合：

[Click here to view code image](about:blank)

```
letters = 'a', 'a', 'a', 'b', 'c'
unique_letters = set(letters)
unique_letters
{'a', 'b', 'c'}
```

```
unique_chars = set('mississippi')
unique_chars
{'i', 'm', 'p', 's'}
```

```
unique_num = {1, 1, 2, 3, 4, 5, 5}
unique_num
{1, 2, 3, 4, 5}
```

与字典键类似，集合对其内容进行哈希以确定唯一性。因此，集合的内容必须是可哈希的，即不可变的。列表不能作为集合的成员：

[Click here to view code image](link)

```
bad_set = { ['a','b'], 'c' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
    <ipython-input-12-1179bc4af8b8> in <module>()
----> 1 bad_set = { ['a', 'b'], 'c' }
TypeError: unhashable type: 'list'
```

你可以使用 `add()` 方法向集合中添加项：

[Click here to view code image](link)

```
unique_num.add(6)
unique_num
{1, 2, 3, 4, 5, 6}
```

你可以使用 `in` 运算符来测试集合中的成员资格：

[Click here to view code image](link)

```
3 in unique_num
True

3 not in unique_num
False
```

你可以使用 `len()` 函数来查看集合包含多少项：

```
len(unique_num)
6
```

与列表类似，你可以使用 `pop()` 方法从集合中移除并返回一项：

[Click here to view code image](link)

```
unique_num.pop()
unique_num
```

```
{2, 3, 4, 5, 6}
```

与列表不同，你不能依赖 `pop()` 按任何特定顺序移除集合的项。如果你想从集合中移除特定项，可以使用 `remove()` 方法：

[Click here to view code image](about:blank)

```
students = {'Karl', 'Max', 'Tik'}
students.remove('Karl')
students
{'Max', 'Tik'}
```

此方法不返回被移除的项。如果你尝试移除集合中找不到的项，会收到错误：

[Click here to view code image](about:blank)

```
students.remove('Barb')
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
<ipython-input-3-a36a5744ac05> in <module>()
----> 1 students.remove('Barb')
KeyError: 'Barb'
```

你可以编写代码来测试某项是否在集合中，然后再移除它，但有一个方便的函数 `discard()`，当你尝试移除缺失的项时不会抛出错误：

[Click here to view code image](about:blank)

```
students.discard('Barb')
students.discard('Tik')
students
{'Max'}
```

你可以使用 `clear()` 方法移除集合的所有内容：

[Click here to view code image](about:blank)

```
students.clear()
students
```

```
set()
```

请记住，因为集合是无序的，所以它们不支持索引：

[Click here to view code image]

```
unique_num[3]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-16-fecab0cd5f95> in <module>()
----> 1 unique_num[3]
TypeError: 'set' object does not support indexing
```

你可以使用等于（==）和不等于（!=）运算符来测试相等性（这些运算符在[第 5 章]中讨论）。因为集合是无序的，由相同项以不同顺序组成的序列创建的集合是相等的：

[Click here to view code image]

```
first = {'a','b','c','d'}
second = {'d','c','b','a'}
first == second
True

first != second
False
```

## Set Operations

你可以对集合执行多种操作。许多集合操作既作为集合对象上的方法提供，也作为单独的运算符提供（<、<=、>、>=、&、| 和 ^）。集合方法可用于集合与其他集合之间执行操作，也可用于集合与其他可迭代对象（即可以遍历的数据类型）之间。集合运算符仅在集合与其他集合（或 frozenset）之间工作。

### Disjoint

如果两个集合没有共同项，则它们是不相交的。对于 Python 集合，你可以使用 `disjoint()` 方法来测试这一点。如果你将偶数集合与奇数集合进行测试，它们没有共享的数字，因此 `disjoint()` 的结果是 `True`：

```
even = set(range(0,10,2))
even
{0, 2, 4, 6, 8}

odd = set(range(1,11,2))
odd
{1, 3, 5, 7, 9}

even.isdisjoint(odd)
True
```

### Subset

如果集合 B 中的所有项都可以在另一个集合 A 中找到，则集合 B 是集合 A 的子集。`subset()` 方法测试当前集合是否是另一个集合的子集。以下示例测试 21 以下的正 3 的倍数集合是否是 21 以下正整数集合的子集：

```
nums = set(range(21))
nums
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20}

threes = set(range(3,21,3))
threes
{3, 6, 9, 12, 15, 18}

threes.issubset(nums)
True
```

你可以使用 `<=` 运算符来测试左侧的集合是否是右侧集合的子集：

```
threes <= nums
True
```

正如本章前面提到的，该方法版本的运算符可以与非集合参数一起工作。以下示例测试一组3的倍数是否在0到20的范围内：

[Click here to view code image](about:blank)

```
threes.issubset(range(21))
True
```

该运算符不能与非集合对象一起工作：

[Click here to view code image](about:blank)

```
threes <= range(21)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-30-dbd51effe302> in <module>()
----> 1 threes <= range(21)
TypeError: '<=' not supported between instances of 'set' and 'range'
```

## 真子集

如果一个集合的所有项都包含在第二个集合中，但第二个集合中的所有项并不都在第一个集合中，那么第一个集合就是第二个集合的**真子集**。这相当于说第一个集合是第二个集合的子集，且它们不相等。你可以使用 `<` 运算符来测试真子集：

[Click here to view code image](about:blank)

```
threes < nums
True

threes < {'3','6','9','12','15','18'}
False
```

## 超集和真超集

超集是子集的反向：如果一个集合包含另一个集合的所有元素，那么它就是第二个集合的超集。类似地，如果一个集合是另一个集合的超集，且它们不相等，那么它就是**真超集**。Python集合有一个 `issuperset()` 方法，它接受另一个集合或任何其他可迭代对象作为参数：

[Click here to view code image](about:blank)

```
nums.issuperset(threes)
True

nums.issuperset([1,2,3,4])
True
```

你可以使用大于或等于运算符 `>=` 来测试超集，使用大于运算符 `>` 来测试真超集：

[Click here to view code image](about:blank)

```
nums >= threes
True

nums > threes
True

nums >= nums
True

nums > nums
False
```

## 并集

两个集合的并集产生一个包含两个集合中所有项的集合。对于Python集合，你可以使用 `union()` 方法（适用于集合和其他可迭代对象）和独立的竖线运算符 `|`（返回两个集合的并集）：

[Click here to view code image](about:blank)

```
odds = set(range(0,12,2))
odds
{0, 2, 4, 6, 8, 10}

evens = set(range(1,13,2))
evens
```

```
{1, 3, 5, 7, 9, 11}
```

```
odds.union(evens)
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```
odds.union(range(0,12))
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```
odds | evens
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

## 交集

两个集合的交集是一个包含两个集合共有项的集合。你可以使用 `intersection()` 方法或 `and` 运算符 `&` 来执行交集操作：

[Click here to view code image](link)

```
under_ten = set(range(10))
odds = set(range(1,21,2))
under_ten.intersection(odds)
{1, 3, 5, 7, 9}
```

```
under_ten & odds
{1, 3, 5, 7, 9}
```

## 差集

两个集合的差集是第一个集合中不在第二个集合中的所有项。你可以使用 `difference()` 方法或减号运算符 `-` 来执行集合差集操作：

[Click here to view code image](link)

```
odds.difference(under_ten)
{11, 13, 15, 17, 19}
```

```
odds - under_ten
{11, 13, 15, 17, 19}
```

## 对称差集

两个集合的对称差集是一个包含仅在原始集合之一中的项的集合。Python集合有一个 `symmetric_difference()` 方法，以及用于计算对称差集的脱字符运算符 `^`：

[Click here to view code image](about:blank)

```
python
under_ten = set(range(10))
over_five = set(range(5, 15))
under_ten.symmetric_difference(over_five)
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}
```

```
python
under_ten ^ over_five
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}
```

## 更新集合

Python集合提供了多种就地更新集合内容的方法。除了使用 `update()`（将内容添加到集合中）之外，你还可以使用基于各种集合操作的变体来更新集合。

以下示例展示了如何从另一个集合进行更新：

[Click here to view code image](about:blank)

```
python
unique_num = {0, 1, 2}
unique_num.update( {3, 4, 5, 7} )
unique_num
{0, 1, 2, 3, 4, 5, 7}
```

以下示例展示了如何从列表进行更新：

以下示例展示了如何更新交集：

Click here to view code image

```
unique_num.intersection_update( { 2, 3, 4, 5 } )
unique_num
{3, 5}
```

以下示例展示了如何更新对称差集：

Click here to view code image

```
unique_num.symmetric_difference_update( {5, 6, 7 } )
unique_num
{3, 6, 7}
```

以下示例展示了如何更新并集运算符运算：

Click here to view code image

```
unique_letters = set("mississippi")
unique_letters
{'i', 'm', 'p', 's'}

unique_letters |= set("Arkansas")
unique_letters
{'A', 'a', 'i', 'k', 'm', 'n', 'p', 'r', 's'}
```

以下示例展示了如何更新差集运算：

Click here to view code image

```
unique_letters -= set('Arkansas')
unique_letters
{'i', 'm', 'p'}
```

以下示例展示了如何更新交集运算：

Click here to view code image

```
unique_letters &= set('permanent')
unique_letters
{'m', 'p'}

unique_letters ^= set('mud')  2 unique_letters
```

```
{'d', 'p', 'u'}
```

## 冻结集合

由于集合是可变的，它们不能用作字典键，甚至不能作为集合中的项。在Python中，冻结集合（frozensets）是不可变的类集合对象。你可以在任何不改变其内容的操作中使用冻结集合代替集合，如下列示例所示：

[Click here to view code image](http://example.com)

```
froze = frozenset(range(10))
froze
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9})
```

```
froze < set(range(21))
True
```

```
froze & set(range(5, 15))
frozenset({5, 6, 7, 8, 9})
```

```
froze ^ set(range(5, 15))
frozenset({0, 1, 2, 3, 4, 10, 11, 12, 13, 14})
```

```
froze | set(range(5,15))
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14})
```

## 小结

Python的内置数据结构提供了多种表示和组织数据的方式。字典和集合都是序列类型的补充。字典以高效的方式将键映射到值。集合将数学集合运算实现为数据结构。在顺序不是最佳操作原则的情况下，字典和集合都是很好的选择。

## 问题

- 1. 创建具有以下键/值对的字典的三种方法是什么：

```
{'name': 'Smuah', 'height':62}
```

- 2. 如何将字典 `student` 中与键 `gpa` 关联的值更新为 `'4.0'`？

- 3. 给定字典 `data`，如果键 `settings` 可能缺失，如何安全地访问其值？

- 4. 可变对象和不可变对象之间有什么区别？

- 5. 如何从字符串 `"lost and lost again"` 创建集合？

# 5

# 执行控制

> 一个近似问题的近似答案，比一个精确问题的精确答案要有价值得多。

约翰·图基

## 本章内容

- 复合语句简介
- 相等运算
- 比较运算
- 布尔运算
- `if` 语句
- `while` 循环
- `for` 循环

到目前为止，在本书中，你已经将语句视为独立的单元，逐行顺序执行。当你能够将语句组合在一起，使它们作为一个单元执行时，编程就会变得更加强大和有趣。组合在一起的简单语句可以执行更复杂的行为。

## 复合语句

[第2章](chapter-2) "Python基础"介绍了简单语句，每个语句执行一个动作。本章介绍复合语句，它们允许你控制一组语句的执行。这种执行仅在条件为真时才会发生。本章涵盖的复合语句包括 `for` 循环、`while` 循环、`if` 语句、`try` 语句和 `with` 语句。

## 复合语句结构

复合语句由一个或多个控制语句和一组受其控制的语句组成。控制语句以指示复合语句类型的关键字开头，接着是特定于该语句类型的表达式，然后是一个冒号：

```

<keyword> <expression>:
```

受控语句可以通过两种方式之一进行分组。第一种更常见的方式是将它们分组为*代码块*，即一起运行的一组语句。在Python中，代码块使用缩进来定义。共享相同缩进的一组语句被分组到同一个代码块中。当有一个语句的缩进不如其他语句深时，该组结束。最后的语句不属于代码块，无论控制语句如何都会执行。代码块看起来像这样：

[Click here to view code image](link)

```

<control statement>:
    <controlled statement 1>
    <controlled statement 2>
    <controlled statement 3>
< statement ending block>
```

使用缩进来定义代码块是使Python区别于大多数其他流行语言的特性之一，其他语言使用其他机制（如大括号）来分组代码。

另一种分组受控语句的方式是将它们直接列在控制语句之后，并用分号分隔受控语句：

```
<control statement>:<controlled statement 1>;<controlled statement 2>;
```

只有在受控语句很少，并且你认为将复合语句限制在一行内会增强而非削弱程序可读性时，才应使用这种第二种风格。

## 求值为 True 或 False

`if` 语句、`while` 循环和 `for` 循环都是复合语句，它们依赖于一个必须求值为 `True` 或 `False` 的控制表达式。幸运的是，在 Python 中，几乎所有内容都可以求值为这两者之一。作为复合语句控制条件最常用的四种内置表达式是**相等运算**、**比较运算**、**布尔运算**和**对象求值**。

## 相等运算

Python 提供了相等运算符 `==`、不等运算符 `!=` 和身份运算符 `is`。相等运算符和不等运算符都比较两个对象的值，并返回常量 `True` 或 `False` 之一。[清单 5.1](link) 为两个变量赋整数值 `1`，另一个变量赋值为 `2`。然后使用相等运算符来展示前两个变量相等，而第三个不相等。它对不等运算符也做了同样的操作，其结果与ores与相等运算符在相同输入下的结果相反。

### 清单 5.1 相等运算

[点击此处查看代码图像](link)

```
# 为变量赋值
a, b, c = 1, 1, 2
# 检查值是否相等
a == b
True

a == c
False
```

```
a != b
False
```

```
a != c
True
```

你可以使用相等/不等运算符来比较不同类型的对象。对于数值类型，如浮点数和整数，比较的是值。例如，**例如**，如果你将整数 `1` 与浮点数 `1.0` 进行比较，它们会被判定为相等：

```
1 == 1.0
True
```

大多数其他跨类型比较都会返回 `False`，无论值如何。将字符串与整数进行比较将始终返回 `False`，无论值是什么：

```
'1' == 1
False
```

Web 表单通常将所有用户输入报告为字符串。一个常见的问题是，当尝试比较来自 Web 表单的表示数字但类型为字符串的用户输入与实际数字时。字符串输入在与数字比较时始终求值为 `False`，即使输入的是相同值的字符串版本。

## 比较运算

你使用比较运算符来比较对象的顺序。"顺序"的含义取决于所比较对象的类型。对于数字，比较的是数轴上的顺序；对于字符串，使用的是字符的 Unicode 值。比较运算符有小于（`<`）、小于或等于（`<=`）、大于（`>`）和大于或等于（`>=`）。[清单 5.2](#) 展示了各种比较运算符的行为。

**清单 5.2 比较运算**

[点击此处查看代码图像](#)

```

a, b, c = 1, 1, 2
a < b
False

a < c
True

a <= b
True

a > b
False

a >= b
True
```

在某些情况下，你可以在对象类型不同的情况下使用比较运算符，例如数值类型之间，但大多数跨类型比较是不允许的。如果你对不可比较的类型使用比较运算符，例如字符串和列表，就会发生错误。

## 布尔运算

布尔运算基于布尔数学，你可能在数学或哲学课程中学习过。这些运算最初由数学家乔治·布尔在 19 世纪形式化。在 Python 中，布尔运算符是 `and`、`or` 和 `not`。`and` 和 `or` 运算符各接受两个参数；`not` 运算符只接受一个。

`and` 运算符在两个参数都求值为 `True` 时求值为 `True`；否则求值为 `False`。`or` 运算符在任一参数求值为 `True` 时求值为 `True`；否则求值为 `False`。`not` 运算符在其参数求值为 `False` 时返回 `True`；否则求值为 `False`。[清单 5.3](#) 展示了这些行为。

**清单 5.3 布尔运算**

[点击此处查看代码图像](#)

```
True and True
True
```

```
True and False
False
```

```
True or False
True
```

```
False or False
False
```

```
not False
True
```

```
not True
False
```

`and` 和 `or` 运算符都是**短路运算符**。这意味着它们只会对输入表达式进行必要的求值以确定输出。例如，假设你有两个方法 `returns_false()` 和 `returns_true()`，你将它们作为输入用于 `and` 运算符，如下所示：

[点击此处查看代码图像](link)

```
returns_false() and returns_true()
```

如果 `returns_false()` 返回 `False`，`returns_true()` 将不会被调用，因为 `and` 运算的结果已经确定。类似地，假设你将它们作为参数用于 `or` 运算，像这样：

[点击此处查看代码图像](link)

```
returns_true() or returns_false()
```

在这种情况下，如果第一个返回 `True`，第二个方法将不会被调用。

`not` 运算符始终返回布尔常量 `True` 或 `False` 之一。另外两个布尔运算符返回最后求值的表达式的结果。这在对象求值中非常有用。

## 对象求值

Python 中的所有对象都可以求值为 `True` 或 `False`。这意味着你可以将对象用作布尔运算的参数。求值为 `False` 的对象包括常量 `None` 和 `False`、任何值为零的数值，以及任何长度为零的对象。这包括空序列，如空字符串（`""`）或空列表（`[]`）。几乎其他所有内容都求值为 `True`。

由于 `or` 运算符返回它最后求值的表达式，你可以用它来在变量求值为 `False` 时创建默认值：

[点击此处查看代码图像](link)

```

a = ''
b = a or 'default value'
b
'default value'
```

因为这个例子将第一个变量赋值为空字符串，其长度为零，所以这个变量求值为 `False`。`or` 运算符对此进行求值，然后对并返回第二个表达式。

## `if` 语句

`if` 语句是一种复合语句。`if` 语句让你可以根据当前状态分支代码的行为。你可以使用 `if` 语句仅在满足选定条件时采取行动，或者使用更复杂的结构根据多个条件在多个操作中进行选择。控制语句以关键字 `if` 开头，后跟一个表达式（求值为 `True` 或 `False`），然后是一个冒号。受控语句可以在同一行上用分号分隔：

[点击此处查看代码图像](link)

```

if True:message="It's True!";print(message)
It's True!
```

或者作为缩进的代码块，用换行符分隔：

[点击此处查看代码图像](link)

```

if True:
    message="It's True"
```

```
print(message)
It's True
```

在这两个例子中，控制表达式就是保留常量 `True`，它始终求值为 `True`。有两个受控语句：第一个将字符串赋值给变量 message，第二个打印该变量的值。通常使用块语法更具可读性，如第二个例子所示。

如果控制表达式求值为 `False`，程序会继续执行并跳过受控语句：

[点击此处查看代码图像](about:blank)

```
if False:
    message="It's True"
    print(message)
```

## 海象运算符

当你给变量赋值时，Python 不会返回值。一种常见的情况是先进行变量赋值，然后检查变量的值。例如，你可能将函数返回的值赋给一个变量，如果该值不是 `None`，你可能会使用返回的对象。Python `re` 模块的 search 方法（在[第 15 章](about:blank)"其他主题"中介绍）如果在字符串中找到匹配则返回 `match` 对象，否则返回 `None`。因此，如果你想使用 `match` 对象，需要先确保它不是 `None`：

[点击此处查看代码图像](about:blank)

```
import re
s = '2020-12-14'
match = re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s)
if match:
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

Python 3.8 引入了一种新运算符，即赋值运算符（`:=`）。由于其外形酷似海象，它被称为*海象运算符*。

walrus 运算符。该运算符将一个值赋给变量并返回该值。你可以使用它来重写 `match` 示例：

[点击此处查看代码图像](javascript:void(0))

```
python
import re
s = '2020-12-14'
if match := re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s):
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

该运算符使代码更简洁、更易读。

下面是一个使用成员测试作为控制表达式的示例：

[点击此处查看代码图像](javascript:void(0))

```
python
snack = 'apple'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
Yeah, apple is good!
```

该示例检查变量 `snack` 的值是否在集合 `fruit` 中。如果是，则打印一条鼓励性的消息。

如果你想在控制表达式为 `False` 时运行另一段代码，可以使用 `else` 语句。`else` 语句由关键字 `else` 后跟冒号，以及仅在前面控制表达式求值为 `False` 时才会执行的代码块组成。这使你可以分支代码中的逻辑。将其视为根据当前状态选择要执行的操作。[清单 5.4](#) 展示了在与零食相关的 `if` 语句中添加的 `else` 语句。第二条 print 语句仅在控制表达式 `snack` in `fruit` 为 `False` 时执行。

## 清单 5.4 `else` 语句

[点击此处查看代码图像](javascript:void(0))

```
python
snack = 'cake'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
else:
    print(f"{snack}!? You should have some fruit")
cake!? You should have some fruit
```

如果你想在代码中有多个分支，可以嵌套 `if` 和 `else` 语句，如[清单 5.5](#)所示。在这种情况下，有三种选择：一种是余额为正，一种是为零，一种是为负。

## 清单 5.5 嵌套 `else` 语句

[点击此处查看代码图像](#)

```
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
else:
    if balance == 0:
        account_status = 'Empty'
    else:
        account_status = 'Overdrawn'

print(account_status)
Positive
```

虽然这段代码是合法的，并且会按预期工作，但有点难以阅读。要以更简洁的方式执行相同的分支逻辑，可以使用 `elif` 语句。这种类型的语句添加在初始 `if` 语句之后。它有自己的控制表达式，仅在前一个语句的表达式求值为 `False` 时才会被求值。[清单 5.6](#) 执行与[清单 5.5](#) 相同的逻辑，但将嵌套的 `else` 和 `if` 语句替换为 `elif`。

## 清单 5.6 `elif` 语句

[点击此处查看代码图像](#)

```
balance = 2000.32
account_status = None
if balance > 0:
    account_status = 'Positive'
elif balance == 0:
    account_status = 'Empty'
else:
    account_status = 'Overdrawn'

print(account_status)
Positive
```

通过将多个 `elif` 语句与 `if` 语句链接起来，如清单 5.7 所示，你可以执行复杂的选择。通常在末尾添加一个 `else` 语句，以捕获所有控制表达式都为 `False` 的情况。

## 清单 5.7 链接 `elif` 语句

[点击此处查看代码图像](link)

```
fav_num = 13

if fav_num in (3,7):
    print(f"{fav_num} is lucky")
elif fav_num == 0:
    print(f"{fav_num} is evocative")
elif fav_num > 20:
    print(f"{fav_num} is large")
elif fav_num == 13:
    print(f"{fav_num} is my favorite number too")
else:
    print(f"I have no opinion about {fav_num}")
is my favorite number too
```

## `while` 循环

`while` 循环由关键字 `while` 后跟控制表达式、冒号，然后是受控代码块组成。`while` 循环中的受控语句仅在控制语句求值为 `True` 时执行；在这方面，它类似于 `if` 语句。然而，与 `if` 语句不同的是，`while` 循环会重复地继续执行受控块，只要其控制语句保持为 `True`。下面是一个 `while` 循环，只要变量 counter 小于五就会执行：

![](img/86f551ae9cff57859ba8112f9079d7ba_112_0.png)

```
counter = 0
while counter < 5:
    print(f"I've counted {counter} so far, I hope there aren't more")
    counter += 1
```

注意，变量在每次迭代时都会递增。这保证了循环会退出。以下是运行此循环的输出：

![](img/86f551ae9cff57859ba8112f9079d7ba_112_1.png)

```
I've counted 0 so far, I hope there aren't more
I've counted 1 so far, I hope there aren't more
I've counted 2 so far, I hope there aren't more
I've counted 3 so far, I hope there aren't more
I've counted 4 so far, I hope there aren't more
```

你可以看到循环运行了五次，每次都会递增变量。

> **注意**
>
> 提供退出条件很重要，否则你的循环将无限重复。

## `for` 循环

`for` 循环用于遍历某个对象组。这个组可以是序列、生成器、函数或任何其他可迭代对象。可迭代对象是任何一次返回一系列项的对象。`for` 循环通常用于执行固定次数的代码块，或对序列中的每个成员执行操作。`for` 循环的控制语句由关键字 `for`、变量、关键字 `in` 和可迭代对象后跟冒号组成：

```
for <variable> in <iterable>:
```

变量被赋予可迭代对象的第一个值，使用该值执行受控块，然后变量被赋予下一个值。只要可迭代对象还有值要返回，这个过程就会继续。

运行固定次数代码块的常见方法是使用带有 range 对象作为可迭代对象的 for 循环：

[点击此处查看代码图像](link)

```
for i in range(6):
    j = i + 1
    print(j)
        1
        2
        3
        4
        5
        6
```

该示例将值 0、1、2、3、4 和 5 赋给变量 i，对每个值运行一个代码块。

以下是使用列表作为可迭代对象的示例：

[点击此处查看代码图像](link)

```
colors = ["Green", "Red", "Blue"]
for color in colors:
    print(f"My favorite color is {color}")
    print("No, wait...")
My favorite color is Green
No, wait...
My favorite color is Red
No, wait...
My favorite color is Blue
No, wait...
```

列表中的每个项都在代码块中使用，当没有项剩下时，循环退出。

## `break` 和 `continue` 语句

`break` 语句让你可以从 `while` 或 `for` 循环中提前退出。当该语句被求值时，当前块停止执行，循环结束。这通常与嵌套的 `if` 语句一起使用。[清单 5.8](#) 展示了一个控制表达式始终为 `True` 的循环。嵌套的 `if` 语句在其条件满足时调用 `break`，在该点结束循环。

## 清单 5.8 `break` 语句

[点击此处查看代码图像](#)

```
python
fish = ['mackerel', 'salmon', 'pike']
beasts = ['salmon', 'pike', 'bear', 'mackerel']
i = 0

while True:
    beast = beasts[i]
    if beast not in fish:
        print(f"Oh no! It's not a fish, it's a {beast}")
        break
    print(f"I caught a {beast} with my fishing net")
    i += 1
```

I caught a salmon with my fishing net
I caught a pike with my fishing net
Oh no! It's not a fish, it's a bear

`continue` 语句在被调用时跳过循环的单个迭代。它也通常与嵌套的 `if` 语句一起使用。[清单 5.9](#) 演示了使用 `continue` 语句跳过不以字母 *b* 开头的名字。

## 清单 5.9 `continue` 语句

[点击此处查看代码图像](#)

```
python
for name in ['bob', 'billy', 'bonzo', 'fred', 'baxter']:
    if not name.startswith('b'):
        continue
    print(f"Fine fellow that {name}")
```

Fine fellow that bob
Fine fellow that billy
Fine fellow that bonzo
Fine fellow that baxter

## 摘要

像 `if` 语句、`while` 循环和 `for` 循环这样的复合语句是超越简单脚本的基础代码组成部分。借助代码分支和重复执行的能力，你可以构建描述复杂行为的代码块。你现在拥有了构建更复杂软件的工具。

## 问题

- 1. 如果变量 `a` 被设置为空列表，以下代码会打印什么？

[点击查看代码图像](code image)

```
python
if a:
        print(f"Hiya {a}")
else:
        print(f"Biya {a}")
```

- 2. 如果变量 `a` 被设置为字符串 `"Henry"`，前面的代码会打印什么？

- 3. 编写一个 `for` 循环，打印从 0 到 9 的数字，跳过 3、5 和 7。

# 6

## 函数

> 在我们对测量的狂热中，我们经常测量那些我们能够测量的东西，而不是我们希望测量的东西……并且忘记了这两者之间存在区别。

George Udny Yule

## 本章内容

- 定义函数
- 文档字符串
- 位置参数和关键字参数
- 可变参数
- 返回语句
- 作用域
- 装饰器
- 匿名函数

我们要讨论的最后一个也是最有力的复合语句是函数。函数为你提供了一种将代码块封装为对象并命名的方式。该代码随后可以通过该名称调用，从而允许同一段代码在多个地方被多次调用。

## 定义函数

函数定义定义了一个函数对象，它封装了可执行的代码块。定义本身不会运行代码块，而只是定义函数。定义描述了函数如何被调用、它的名称、可以传递哪些参数，以及调用时执行什么。函数的构成要素包括控制语句、可选的文档字符串、受控的代码块和返回语句。

## 控制语句

函数定义的第一行是控制语句，其形式如下：

[点击查看代码图像](https://example.com)

```
def <函数名> (<参数>):
```

`def` 关键字表示函数定义，`<函数名>` 是用于调用函数的名称定义位置，`<参数>` 是定义可传递给函数的任何参数的位置。例如，以下函数定义了名称 `do_nothing` 和名为 `not_used` 的单个参数：

```
def do_nothing(not_used):
    pass
```

此处的代码块由单个 `pass` 语句组成，该语句不执行任何操作。Python 风格指南 PEP8 对函数命名有约定（参见 [https://www.python.org/dev/peps/pep-0008/#function-and-variable-names](https://www.python.org/dev/peps/pep-0008/#function-and-variable-names)）。

## 文档字符串

函数定义的下一部分是文档字符串，或称 *docstring*，它包含函数的文档说明。文档字符串可以省略，Python 编译器不会报错。然而，强烈建议为除最明显的方法之外的所有函数提供文档字符串。文档字符串传达你编写函数的意图、函数的功能以及如何调用它。PEP8 提供了关于文档字符串内容的指导（参见 [https://arkaistu.com](https://www.python.org/dev/peps/pep-0008/#documentation-strings)）。文档字符串由紧跟控制语句之后的单行字符串或三对双引号包围的多行字符串组成：

[点击查看代码图像](about:blank)

```
python
def do_nothing(not_used):
    """This function does nothing."""
    pass
```

对于单行文档字符串，引号与文本在同一行。对于多行文档字符串，引号通常在文本的上方和下方，如 [清单 6.1](#) 所示。

### 清单 6.1 多行文档字符串

[点击查看代码图像](about:blank)

```
python
def do_nothing(not_used):
    """
    This function does nothing.
    This function uses a pass statement to
    avoid doing anything.
    Parameters:
        not_used - a parameter of any type,
                   which is not used.
    """
    pass
```

文档字符串的第一行应该是总结函数功能的陈述。如果有更详细的解释，在第一句之后留一个空行。文档字符串第一行之后的内容有许多不同的约定，但通常你应该提供函数功能的说明、接受的参数以及预期返回的内容。文档字符串既对阅读你代码的人有用，也对各种读取和显示第一行或整个文档字符串的工具有用。例如，如果你对函数 `do_nothing()` 调用 `help()` 函数，文档字符串将如 [清单 6.2](#) 所示显示。

### 清单 6.2 来自 `help` 的文档字符串

[点击查看代码图像](link)

```
help(do_nothing)
Help on function do_nothing in module __main__:
do_nothing(not_used)

This function does nothing.

This function uses a pass statement to avoid doing anything.

Parameters:
    not_used - a parameter of any type,
               which isINF  not used.
```

## 参数

参数允许你将值传递到函数中，这些值可以在函数的代码块中使用。参数就像调用函数时给定的变量，每次调用函数时参数可以不同。函数不一定需要接受任何参数。对于不应接受参数的函数，函数名后的括号留空：

[点击查看代码图像](link)

```
def no_params():
    print("I don't listen to nobody")
```

当你调用函数时，在函数名后的括号内传递参数值。参数值可以根据传递的位置或关键字来设置。函数可以定义为要求以其中一种方式或组合方式传递参数。传递给函数的值会附加到函数定义中名称所定义的变量上。[清单 6.3](link) 定义了三个参数：`first`、`second` 和 `third`。这些变量随后在随后的代码块中可用，该代码块打印每个参数的值。

### 清单 6.3 **按位置或关键字传递参数**

[点击查看代码图像](link)

```
def does_order(first, second, third):
    '''Prints parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_order(1, 2, 3)
First:  1
Second: 2
Third:  3

does_order(first=1, second=2, third=3)
First:  1
Second: 2
Third:  3

does_order(1, third=3, second=2)
First:  1
Second: 2
Third:  3
```

清单 6.3 定义了函数 `does_order()`，然后调用它三次。第一次，它使用参数的位置 `(1, 2, 3)` 来分配变量值。它将第一个值分配给第一个参数 `first`，第二个值分配给第二个参数 `second`，第三个值分配给第三个参数 `third`。

清单第二次调用函数 `does_order()` 时，使用关键字赋值，显式地使用参数名称分配值 `(first=1, second=2, third=3)`。在第三次调用中，第一个参数按位置分配，另外两个使用关键字分配。请注意，在所有三种情况下，参数都被分配了相同的值。

关键字赋值不依赖于关键字的位置。例如，你可以在 `second=2` 之前的位置分配 `third=3` 而不会出现问题。然而，你不能在位置赋值的左侧使用关键字赋值：

[点击查看代码图像]

```
does_order(second=2, 1, 3)
```

```
File "<ipython-input-9-eed80203e699>", line 1
  does_order(second=2, 1, 3)
                         ^
SyntaxError: positional argument follows keyword argument
```

你可以在函数定义中参数左侧放置一个 * 来要求该参数只能使用关键字方式调用。星号右侧的所有参数只能使用关键字调用。清单 6.4 展示了如何将参数 `third` 设为必需的关键字参数，然后使用关键字语法调用它。

### 清单 6.4 需要关键字的参数

[点击查看代码图像]

```
def does_keyword(first, second, *, third):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_keyword(1, 2, third=3)
First: 1
Second: 2
Third:  3
```

如果你尝试使用位置语法调用必需的关键字参数，会得到错误：

[点击查看代码图像]

```
does_keyword(1, 2, 3)
---------------------------------------------------------------------------
    TypeError Traceback (most recent call last)
<ipython-input-15-88b97f8a6c32> in <module>
----> 1 does_keyword(1, 2, 3)

TypeError: does_keyword() takes 2 positional arguments but 3 were given
```

你可以通过在函数定义中为参数分配默认值来使参数变为可选。如果在函数调用期间没有为该参数提供值，将使用此默认值。清单 6.5 定义了一个函数，

`does_defaults()`，其第三个参数的默认值为 3。随后该函数被调用两次：第一次对三个参数都使用位置赋值，第二次对第三个参数使用默认值。

## 清单 6.5 带默认值的参数

[点击此处查看代码图像](javascript:void(0))

```
def does_defaults(first, second, third=3):
    '''Prints parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_defaults(1, 2, 3)
First:  1
Second: 2
Third:  3

does_defaults(1, 2)
First:  1
Second: 2
Third:  3
```

与函数调用时关键字参数和位置参数的顺序限制类似，你不能在定义函数时将带默认值的参数放在不带默认值的参数左侧：

[点击此处查看代码图像](javascript:void(0))

```
def does_defaults(first=1, second, third=3):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')
File "<ipython-input-19-a015eaeb01be>", line 1
    def does_defaults(first=1, second, third=3):
        ^
SyntaxError: non-default argument follows default argument
```

默认值在函数定义中设定，而非在函数调用时设定。这意味着如果你使用列表或字典等可变对象作为默认值，该对象只会在函数定义时创建一次。每次使用默认值调用该函数时，都会使用同一个列表或字典对象。

如果对此没有预期，这可能会导致隐蔽的问题。[清单 6.6](#) 定义了一个以列表作为默认参数的函数。代码块将 `1` 追加到列表中。请注意，每次调用该函数时，列表都会保留之前调用时的 case 的值。

## 清单 6.6 可变默认值

[点击此处查看代码图像](#)

```
def does_list_default(my_list=[]):
    '''Uses list as default.'''
    my_list.append(1)
    print(my_list)

does_list_default()
[1]

does_list_default()
[1, 1]

does_list_default()
 [1, 1, 1]
```

通常，最佳实践是避免使用可变对象作为默认参数，以防止难以追踪的 bug 和困惑。[清单 6.7](#) 演示了处理可变参数类型默认值的常见模式。函数定义中的默认值设为 `None`。代码块检查该参数是否已被赋值。如果没有，则创建一个新列表并赋给该变量。由于列表是在代码块中创建的，每次调用函数时未提供该参数的值，都会创建一个新列表。

## 清单 6.7 代码块中的默认模式

[点击此处查看代码图像](#)

```
def does_list_param(my_list=None):
    '''Assigns default in code to avoid confusion.'''
    my_list = my_list or []
    my_list.append(1)
    print(my_list)

does_list_param()
```

```
does_list_param()
[1]

does_list_param()
[1]
```

从 Python 3.8 开始，你可以将参数限制为仅支持位置赋值。函数定义中位于正斜杠（/）左侧的参数仅限位置赋值。清单 6.8 定义了函数 `does_positional`，使其第一个参数 `first` 仅限位置参数。

## 清单 6.8 仅限位置的参数（Python 3.8 及更高版本）

[点击此处查看代码图像](link)

```
def does_positional(first, /, second, third):
    '''Demonstrates a positional parameter.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_positional(1, 2, 3)
First:  1
Second: 2
Third:  3
```

如果你尝试使用关键字赋值来调用 `does_positional` 的 `first` 参数，将会报错：

[点击此处查看代码图像](link)

```
does_positional(first=1, second=2, third=3)
---------------------------------------------------------------------------
TypeError Traceback (most recent call last)
<ipython-input-24-7b1f45f64358> in <module>
----> 1 does_positional(first=1, second=2, third=3)
TypeError: does_positional() got some positional-only arguments passed as
keyword arguments: 'first'
```

[清单 6.9](link) 修改了 `does_positional`，使其同时使用仅限位置和仅限关键字的参数。参数 `first` 仅限位置，参数 `second` 可以使用位置或关键字赋值，最后一个参数 `third` 仅限关键字。

## 清单 6.9 仅限位置和仅限关键字的参数

[点击此处查看代码图像](about:blank)

```
def does_positional(first, /, second, *, third):
    '''Demonstrates a positional and keyword parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_positional(1, 2, third=3)
First:  1
Second: 2
Third:  3
```

你可以在函数定义中使用通配符来接受数量不确定的位置参数或关键字参数。这通常在函数调用外部 API 的函数时这样做。该函数可以传递参数，而无需定义外部 API 的所有参数。

要对位置参数使用通配符，你需要使用 `*` 字符。[清单 6.10](about:blank) 演示了带有位置通配符参数 `*args` 的函数定义。代码块将函数调用中给出的任何位置参数作为名为 `args` 的列表中的项目接收。该函数遍历列表并打印每个项目。随后调用该函数时传入参数 `'Donkey'`、`3` 和 `['a']`，每个参数都从列表中访问并打印。

## 清单 6.10 位置通配符参数

[点击此处查看代码图像](about:blank)

```
def does_wildcard_positions(*args):
    '''Demonstrates wildcard for positional parameters.'''
    for item in args:
        print(item)

does_wildcard_positions('Donkey', 3, ['a'])
Donkey
3
```

```
['a']
```

要定义带有关键字通配符参数的函数，你需要定义以 ** 开头的参数。例如，清单 6.11 定义了函数 `does_wildcard_keywords`，其参数为 **kwargs。在代码块中，关键字参数作为字典 kwargs 中的键和值可用。

## 清单 6.11 关键字通配符参数

[点击此处查看代码图像](link)

```
def does_wildcard_keywords(**kwargs):
    '''Demonstrates wildcard for keyword parameters.'''
    for key, value in kwargs.items():
        print(f'{key} : {value}')

does_wildcard_keywords(one=1, name='Martha')
one : 1
name : Martha
```

你可以在同一个函数中同时使用位置通配符和关键字通配符参数：只需先定义位置参数，再定义关键字参数。清单 6.12 演示了一个同时使用位置参数和关键字参数的函数。

## 清单 6.12 位置通配符和关键字通配符参数

[点击此处查看代码图像](link)

```
def does_wildcards(*args, **kwargs):
    '''Demonstrates wildcard parameters.'''
    print(f'Positional: {args}')
    print(f'Keyword: {kwargs}')

does_wildcards(1, 2, a='a', b=3)
Positional: (1, 2)
Keyword: {'a': 'a', 'b': 3}
```

## Return 语句

Return 语句定义了函数被调用时求值的结果。return 语句由关键字 `return` 后跟一个表达式组成。该表达式可以是简单值、更复杂的计算，或对另一个函数的调用。[清单 6.13](https://example.com) 定义了一个函数，它接受一个数字作为参数并返回该数字加 1。

## 清单 6.13 返回值

[点击此处查看代码图像](https://example.com)

```
def adds_one(some_number):
    '''Demonstrates return statement.'''
    return some_number + 1

adds_one(1)
2
```

每个 Python 函数都有返回值。如果你没有显式定义 return 语句，函数将返回特殊值 `None`：

[点击此处查看代码图像](https://example.com)

```
def returns_none():
    '''Demonstrates default return value.'''
    pass

returns_none() == None
True
```

本示例省略了 return 语句，然后测试返回值是否等于 `None`。

## 函数中的作用域

*作用域* 指的是代码中定义的对象的可用性。在全局作用域中定义的变量在整个代码中可用，而在局部作用域中定义的变量仅在该作用域中可用。[清单 6.14](https://example.com) 定义了变量 `outer` 和变量 `inner`。两个变量在函数 `shows_scope` 的代码块中都可用，你可以在其中打印它们。

## 清单 6.14 局部作用域和全局作用域

[点击此处查看代码图像](https://example.com)

```
outer = 'Global scope'

def shows_scope():
    '''Demonstrates local variable.'''
    inner = 'Local scope'
    print(outer)
    print(inner)

shows_scope()
Global scope
Local scope
```

变量 `inner` 是函数内部的局部变量，因为它定义在函数的代码块中。如果你尝试从函数外部调用 `inner`，它是未定义的：

[点击此处查看代码图像](link)

```
print(inner)
---------------------------------------------------------------------------
NameError Traceback (most recent call last)
<ipython-input-39-9504624e1153> in <module>
----> 1 print(inner)
NameError: name 'inner' is not defined
```

理解作用域在使用装饰器时非常有用，下一节将对此进行介绍。

## 装饰器

装饰器使你能够设计修改其他函数的函数。装饰器通常用于使用一组约定或第三方库来设置日志记录。虽然你可能不需要编写自己的装饰器，但了解它们的工作原理是很有用的。本节将介绍相关的概念。

在 Python 中，一切都是对象，包括函数。这意味着你可以将变量指向一个函数。[清单 6.15](link) 定义了函数 `add_one(n)`，它接受一个数字并为其加 `1`。接下来，它创建了变量 `my_func`，该变量以函数 `add_one()` 作为其值。

> **注意**
>
> 当你不调用函数时，在变量赋值中不使用括号。通过省略括号，你引用的是函数对象而不是返回值。你可以在清单 6.15 打印 `my_func` 的地方看到这一点，它确实是一个函数对象。然后你可以通过向 `my_func` 添加括号和参数来调用该函数，返回参数加 1 的结果。

## 清单 6.15 作为变量值的函数

[点击此处查看代码图像](link)

```
def add_one(n):
    '''Adds one to a number.'''
    return n + 1

my_func = add_one
print(my_func)
<function add_one at 0x1075953a0>

my_func(2)
3
```

因为函数是对象，所以你可以将它们与字典或列表等数据结构一起使用。清单 6.16 定义了两个函数，并将它们放入由变量 `my_functions` 指向的列表中。然后它遍历该列表，在每次迭代时将每个函数赋值给变量 `my_func`，并在 `for` 循环的代码块中调用该函数。

## 清单 6.16 调用函数列表

[点击此处查看代码图像](link)

```
def add_one(n):
    '''Adds one to a number.'''
    return n + 1

def add_two(n):
    '''Adds two to a number.'''
    return n + 2
```

```
my_functions = [add_one, add_two]

for my_func in my_functions:
    print(my_func(1))
```

```
2
3
```

Python 允许你在另一个函数的代码块中定义函数。以这种方式定义的函数称为*嵌套函数*。[清单 6.17](#) 在函数 `called_nested()` 的代码块中定义了函数 `nested()`。这个嵌套函数随后被用作外部函数的返回值。

## 清单 6.17 嵌套函数

[点击此处查看代码图像](#)

```
def call_nested():
    '''Calls a nested function.'''
    print('outer')

    def nested():
        '''Prints a message.'''
        print('nested')

    return nested

my_func = call_nested()


outer

my_func()


nested
```

你也可以用一个函数包装另一个函数，在其前后添加功能。[清单 6.18](#) 用函数 `wrapper(number)` 包装了函数 `add_one(number)`。包装函数接受一个参数 `number`，然后将其传递给被包装的函数。它在调用 `add_one(number)` 之前和之后都有语句。当你调用 `wrapper(1)` 时，你可以看到 print 语句的顺序，并且它从 `add_one` 返回了预期的值：`1` 和 `2`。

## 清单 6.18 包装函数

[点击此处查看代码图像](#)

```
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1

def wrapper(number):
    '''Wraps another function.'''
    print('Before calling function')
    retval = add_one(number)
    print('After calling function')
    return retval

wrapper(1)
```

```
Before calling function
Adding 1
After calling function
2
```

还可以更进一步，将函数作为参数使用。你可以将一个函数作为值传递给具有嵌套函数定义的函数，该嵌套函数包装了被传递的函数。例如，清单 6.19 首先像之前一样定义了函数 `add_one(number)`。但现在它在新的函数 `do_wrapping(some_func)` 的代码块中定义了函数 `wrapper(number)`。这个新函数接受一个函数作为参数，然后在 `wrapper(number)` 的定义中使用该函数。然后它返回新定义的 `wrapper(number)` 版本。通过将结果赋值给变量并调用它，你可以看到包装后的结果。

## 清单 6.19 嵌套包装函数

[点击此处查看代码图像](link)

```
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1

def do_wrapping(some_func):
    '''Returns a wrapped function.'''
    print('wrapping function')

    def wrapper(number):
        '''Wraps another function.'''
        print('Before calling function')
        retval = some_func(number)
        print('After calling function')
        return retval

    return wrapper

my_func = do_wrapping(add_one)
wrapping function

my_func(1)
Before calling function
Adding 1
After calling function
2
```

你可以使用 `do_wrapping(some_func)` 来包装你喜欢的任何函数。例如，如果你有函数 `add_two(number)`，你可以像对 `add_one(number)` 一样将其作为参数传递：

[点击此处查看代码图像](link)

```
my_func = do_wrapping(add_two)
my_func(1)
wrapping function
Before calling function
Adding 2
After calling function
3
```

装饰器提供了可以简化这种函数包装类型的语法。你不必调用 `do_wrapping(some_func)`，将其赋值给变量，然后从变量调用函数，只需在函数定义的顶部加上 `@do_wrapping` 即可。然后函数 `add_one(number)` 可以直接调用，包装在后台发生。

你可以在[清单 6.20](#) 中看到 `add_one(number)` 的包装方式与[清单 6.18](#) 类似，但使用了更简单的装饰器语法。

## 清单 6.20 装饰器语法

[点击此处查看代码图像](link)

```
def do_wrapping(some_func):
    '''Returns a wrapped function.'''
    print('wrapping function')

    def wrapper(number):
        '''Wraps another function.'''
        print('Before calling function')
        retval = some_func(number)
        print('After calling function')
        return retval

    return wrapper

@do_wrapping
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1
```

```
wrapping function

add_one(1)
Before calling function
Adding 1
After calling function
2
```

## 匿名函数

绝大多数情况下，当你定义函数时，你会想使用命名函数的语法。这是你在前面看到的。然而，还有一种替代方案：未命名的匿名函数。在 Python 中，匿名函数称为 lambda 函数，它们具有以下语法：

```
lambda <Parameter>: <Statement>
```

其中 lambda 是指定 lambda 函数的关键字，<Parameter> 是输入参数，<Statement> 是使用该参数执行的语句。<Statement> 的结果就是返回值。这就是你定义一个为输入值加 1 的 lambda 函数的方式：

```
lambda x: x + 1
```

一般来说，如果你避免使用 lambda 函数，你的代码将更易于阅读、使用和调试，但一个有用的场景是当简单函数作为参数应用于另一个函数时。[清单 6.21](https://example.com) 定义了函数 `apply_to_list(data, my_func)`，它接受一个列表和一个函数作为参数。当你调用此函数以将列表中的每个成员加 1 时，lambda 函数是一个优雅的解决方案。

## 清单 6.21 Lambda 函数

[点击此处查看代码图像](https://example.com)

```
def apply_to_list(data, my_func):
    '''Applies a function to items in a list.'''
    for item in data:
        print(f'{my_func(item)}')

apply_to_list([1, 2, 3], lambda x: x + 1)
2
3
4
```

## 小结

函数是构建复杂程序的重要基础，是可重用的命名代码块。函数使用文档字符串进行记录。函数可以通过多种方式接受参数。函数使用 return 语句在其执行结束时传递值。装饰器是包装其他函数的特殊函数。匿名函数或 lambda 函数是未命名的。

## 问题

对于问题 1–3，请参考[清单 6.22](https://example.com)。

## 清单 6.22 问题 1–3 的函数

[点击此处查看代码图像](https://example.com)

```
def add_prefix(word, prefix='before-'):
    '''Prepend a word.'''
```

```python
return f'{prefix}{word}'

def return_one():
    return 1

    def wrapper():
        print('a')
        retval = return_one()
        print('b')
        print(retval)
```

1. 以下调用的输出会是什么：
   `add_prefix('nighttime', 'after-')`

2. 以下调用的输出会是什么：
   `add_prefix('nighttime')`

3. 以下调用的输出会是什么：
   `add_prefix()`

4. 你应该在函数定义的哪一行上方添加装饰器，以使用 `standard_logging` 函数对其进行装饰？

Click here to view code image

- `*standard_logging`
- `**standard_logging`
- `@standard_logging`
- `[standard_logging]`

5. 以下调用的输出会是什么：
   `wrapper()`

## 第二部分

## 数据科学库

## 7

## NumPy

> 凡事都应尽可能简化，但不能过于简化。

罗杰·塞申斯（诠释爱因斯坦）

## 本章内容

- 介绍第三方库
- 创建 NumPy 数组
- 数组的索引与切片
- 筛选数组数据
- 数组方法
- 广播

这是本书中关于数据科学库的第一章。到目前为止，本书中探讨的 Python 功能使 Python 成为一种强大的通用语言。本书这一部分涵盖的库使 Python 在数据科学领域占据主导地位。我们将要学习的第一个库是 NumPy，它是许多其他数据科学库的基础。在本章中，你将了解 NumPy 数组，这是一种高效的多维数据结构。

## 第三方库

Python 代码被组织成库。到目前为止，你在本书中看到的所有功能都可以在 Python 标准库中找到，它是任何 Python 安装的一部分。第三方库为你提供了远超标准库的能力。它们由维护 Python 本身的组织之外的团体开发和维护。这些团体和库的存在创造了一个充满活力的生态系统，使 Python 在编程世界中保持主导地位。许多库在 Colab 环境中可用，你可以轻松地将它们导入到文件中。如果你在 Colab 之外工作，可能需要安装它们，通常使用 Python 包管理器 `pip` 来完成。

## 安装和导入 NumPy

NumPy 已预装在 Colab 环境中，你只需导入它即可。如果你在 Colab 之外工作，有几种不同的安装方式（在 [https://scipy.org/install.html](https://scipy.org/install.html) 中列出），但最常见的是使用 `pip`：

```
pip install numpy
```

安装好 NumPy 后，你可以导入它。导入任何库时，你可以使用关键字 `as` 更改它在你的环境中的名称。NumPy 通常在导入时被重命名为 `np`：

```
import numpy as np
```

当你安装并导入库后，就可以通过 `np` 对象访问 NumPy 的所有功能。

## 创建数组

NumPy 数组是一种数据结构，旨在高效处理大数据集上的操作。这些数据集可以具有不同的维度，并且可以包含多种数据类型——尽管不能在同一对象中。NumPy 数组被用作许多其他库的输入和输出，并作为数据科学中其他重要数据结构的基础，例如 Pandas 和 SciPy 中的数据结构。

你可以从其他数据结构创建数组，或者用设定值初始化数组。[清单 7.1](#) 展示了创建一维数组的不同方法。你可以看到数组对象显示为内部包含列表作为其数据。数据实际上并不存储在列表中，但这种表示方式使数组易于阅读。

### 清单 7.1 创建数组

[Click here to view code image](#)

```python
np.array([1,2,3])       # 从列表创建数组
array([1, 2, 3])

np.zeros(3)             # 全零数组
array([0., 0., 0.])

np.ones(3)              # 全一数组
array([1., 1., 1.])

np.empty(3)             # 任意数据数组
array([1., 1., 1.])

np.arange(3)            # 从数字范围创建数组
array([0, 1, 2])

np.arange(0, 12, 3)     # 从数字范围创建数组
array([0, 3, 6, 9])

np.linspace(0, 21, 7)  # 在区间上创建数组
array([ 0. ,  3.5,  7. , 10.5, 14. , 17.5, 21. ])
```

数组具有维度。一维数组只有一个维度，即元素的数量。对于 `np.array` 方法，维度与用作输入的列表的维度匹配。对于 `np.zeros`、`np.ones` 和 `np.empty` 方法，维度作为显式参数给出。

`np.arange` 方法生成数组的方式类似于 `range` 序列。生成的维度和值与使用 `range` 产生的相同。你可以指定起始值、结束值和步长值。

`np.linspace` 方法在区间上生成均匀间隔的数字。前两个参数定义区间，第三个参数定义项目数量。

`np.empty` 方法在高效生成大型数组时很有用。请记住，由于数据是任意的，你应该只会在将替换所有原始数据的情况下使用它。

[清单 7.2](#) 展示了数组的一些属性。

### 清单 7.2 数组的特征

[Click here to view code image](#)

```python
oned = np.arange(21)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, argon 16, 17, 18, 19, 20])

oned.dtype     # 数据类型
dtype('int64')

oned.size      # 元素数量
21

oned.nbytes    # 数组元素占用的字节数（内存）
168

oned.shape     # 每个维度中的元素数量
(21,)

oned.ndim      # 维度数量
1
```

如果你检查数组的数据类型，会看到它是 `np.ndarray`：

```python
type(oned)
numpy.ndarray
```

> **注意**
> 
> `ndarray` 是 *n 维数组*（*n-dimensional array*）的缩写。

如前所述，你可以创建多维数组。二维数组被用作矩阵。[清单 7.3](#) 从三个三元素列表的列表创建一个二维数组。你可以看到生成的数组具有 3×3 的形状和两个维度。

### 清单 7.3 从列表创建矩阵

[Click here to view code image](javascript:void(0))

```python
list_o_lists = [[1,2,3],
                [4,5,6],
                [7,8,9]]

twod = np.array(list_o_lists)
twod
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

twod.shape
(3, 3)

twod.ndim
2
```

你可以使用 `reshape` 方法生成具有相同元素但不同维度的数组。此方法将新形状作为参数。[清单 7.4](#) 演示了如何使用一维数组生成二维数组，然后从二维数组生成一维和三维数组。

### 清单 7.4 使用 reshape

[Click here to view code image](javascript:void(0))

```python
oned = np.arange(12)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])

twod = oned.reshape(3,4)
twod
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

twod.reshape(12)
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])
```

```python
twod.reshape(2,2,3)
array([[[ 0,  1,  2],
        [ 3,  4,  5]],
       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

你为数组提供的形状必须与其元素数量一致。例如，如果你取 12 元素的数组 `twod` 并尝试用不包含 12 个元素的形状设置其维度，你会得到错误：

[Click here to view code image](link)

```python
twod.reshape(2,3)
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-295-0b0517f762ed> in <module>
----> 1 twod.reshape(2,3)

ValueError: cannot reshape array of size 12 into shape (2,3)
```

重塑通常与 `np.zeros`、`np.ones` 和 `np.empty` 方法一起使用，以生成具有默认值的多维数组。例如，你可以这样创建三维全一数组：

[Click here to view code image](link)

```python
np.ones(12).reshape(2,3,2)
array([[[1., 1.],
        [1., 1.],
        [1., 1.]],
       [[1., 1.],
        [1., 1.],
        [1., 1.]]])
```

## 索引与切片

你可以通过索引和切片访问数组中的数据。在 [清单 7.5](link) 中，你可以看到一维数组的索引和切片与列表相同。你可以从开头或末尾索引单个元素。

array by supplying an index number or multiple elements using a slice.

## 清单 7.5 一维数组的索引和切片

[点击此处查看代码图像](link)

```
oned = np.arange(21)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, 16, 17, 18, 19, 20 ])
```

```
oned[3]
3
```

```
oned[-1]
20
```

```
oned[3:9]
array([3, 4, 5, 6, 7, 8])
```

对于多维数组，你可以为每个维度提供一个参数。如果省略某个维度的参数，则默认为该维度的所有元素。因此，如果你向二维数组提供单个数字作为参数，该数字将指示返回哪一行。如果你为所有维度都提供单个数字参数，则返回单个元素。你也可以为任何维度提供切片。作为回报，你会得到一个元素子数组，其维度由切片的长度决定。清单 7.6 演示了二维数组索引和切片的各种选项。

## 清单 7.6 二维数组的索引和切片

[点击此处查看代码图像](link)

```
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,  1,  2,  3,  4,  isker  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```
twod[2]         # 访问第 2 行
array([14, 15, 16, 17, 18, 19, 20])
```

```
twod[2, 3]      # 访问第 2 行第 3 列的元素
```

```
twod[0:2]          # 访问第 0 行和第 1 行
array([[ 0,   1,   2,   3,   4,   5,   6],
       [ 7,   8,   9, 10, 11, 12, 13]])
```

```
twod[:, 3]         # 访问所有行的第 3 列
array([ 3, 10, 17])
```

```
twod[0:2, -3:]    # 访问第 0 行和第 1 行的最后三列
array([[ 4,   5,   6],
       [11, 12, 13]])
```

你可以像使用列表一样，通过索引和切片为现有数组赋值新值。如果你向切片赋值，整个切片都会更新为新值。清单 7.7 演示了如何更新二维数组的单个元素和切片。

## 清单 7.7 更改数组中的值

[点击此处查看代码图像](link)

```
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,   1,   2,   3,   4,   5,   6],
       [ 7,   8,   9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```
twod[0,0] = 33
twod
array([[33,   1,   2,   3,   4,   5,   6],
       [ 7,   8,   9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```
twod[1:,:3] = 0
array([[33,   1,   2,   3,   4,   5,   6],
       [ 0,   0,   0, 10, 11, 12, 13],
       [ 0,   0,   0, 17, 18, 19, 20]])
```

## 逐元素运算

数组不是序列。数组确实与列表有一些共同特征，在某种程度上，很容易将数组中的数据视为列表的列表。然而，数组和序列之间存在许多差异。其中一个差异领域是在两个数组或两个序列的项之间执行操作时。

请记住，当你对序列执行乘法等操作时，操作是针对序列本身进行的，而不是针对其内容。因此，如果你将列表乘以零，结果是一个长度为 0 的列表：

```
[1, 2, 3]*0
[]
```

你不能将两个列表相乘，即使它们长度相同：

[点击此处查看代码图像](link)

```
[1, 2, 3]*[4, 5, 6]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-325-f525a1e96937> in <module>
----> 1 [1, 2, 3]*[4, 5, 6]

TypeError: can't multiply sequence by non-int of type 'list'
```

你可以编写代码来执行列表元素之间的操作。例如，清单 7.8 演示了遍历两个列表以创建第三个列表，该列表包含多对元素相乘的结果。`zip()` 函数用于将两个列表组合成一个元组列表，每个元组包含来自原始列表的元素。

## 清单 7.8 使用列表进行逐元素运算

[点击此处查看代码图像](link)

```
python
L1 = list(range(10))
L2 = list(range(10, 0, -1))
L1
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

L2
 [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
```

```
python
L3 = []
for i, j in zip(L1, L2):
    L3.append(i*j)
L3
[0, 9, 16, 21, 24, 25, 24, 21, 16, 9]
```

虽然可以使用循环对列表执行逐元素运算，但使用 NumPy 数组进行此类运算要简单得多。数组默认执行逐元素运算。[清单 7.9](link) 演示了两个数组之间的乘法、加法和除法运算。请注意，每种情况下的运算都是在数组的元素之间进行的。

## 清单 7.9 使用数组进行逐元素运算

[点击此处查看代码图像](link)

```
python
array1 = np.array(L1)
array2 = np.array(L2)
array1*array2
array([ 0,  9, 16, 21, 24, 25, 24, 21, 16,  9
```

## 清单 7.10 使用布尔值进行过滤

[点击此处查看代码图像](link)

```
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])

mask = np.array([[ True,  False,  True,  True,  False, True, False],
                 [ True,  False,  True,  True,  False, True, False],
                 [ True,  False,  True,  True,  False, True, False]])
twod[mask]
array([ 0,  2,  3,  5,  7,  9, 10, 12, 14, 16, 17, 19])
```

你之前见过的返回单个布尔值的比较运算符在与数组一起使用时会返回数组。因此，如果你对小运算符 (<) 针对数组 `twod` 使用如下，结果将是一个数组，其中每个小于 5 的项为 `True`，其余为 `False`：

```
twod < 5
```

你可以将此结果用作掩码，以仅获取比较结果为 `True` 的值。例如，[清单 7.11](link) 创建了一个掩码，然后仅返回 `twod` 中小于 5 的值。

## 清单 7.11 使用比较进行过滤

[点击此处查看代码图像](link)

```
mask = twod < 5
mask
array([[ True,  True,  True,  True],
       [ True, False, False, False],
       [False, False, False, False]])

twod[mask]
array([0, 1, 2, 3, 4])
```

如你所见，你可以使用比较和排序运算符轻松从数据中提取知识。你还可以组合这些比较来创建更复杂的掩码。[清单 7.12](link) 使用 `&` 连接两个条件，创建一个仅对满足两个条件的项求值为 `True` 的掩码。

## 清单 7.12 使用多重比较进行过滤

[点击此处查看代码图像](javascript:void(0))

```
mask = (twod < 5) & (twod%2 == 0)
mask
array([[ True, False,  True, False],
       [ True, False, False, False],
       [False, False, False, False]])

twod[mask]
array([0, 2, 4])
```

> **注意**
>
> 使用掩码进行过滤是你将反复使用的过程，尤其是在 Pandas DataFrame 中，它们构建在 NumPy 数组之上。你将在 [第 9 章](chapter9.html) "Pandas" 中学习 DataFrame。

## 视图与副本

NumPy 数组旨在高效处理大型数据集。实现这一目标的方法之一是使用视图。当你对数组进行切片或过滤时，返回的数组在可能的情况下是视图而不是副本。视图允许你以不同方式查看相同的数据。重要的是要理解，每次切片或过滤时都不会使用内存和处理能力来制作数据副本。如果你在视图中更改值，你也会在原始数组以及表示该项的任何其他视图中更改该值。例如，[清单 7.13](listing7_13.html) 从数组 `data1` 中取一个切片并将其命名为 `data2`。然后它将 `data2` 中的值 `11` 替换为 `-1`。当你回到 `data1` 时，你可以看到曾经值为 `11` 的项现在被设置为 `-1`。

## 清单 7.13 更改视图中的值

[点击此处查看代码图像](javascript:void(0))

```
data1 = np.arange(24).reshape(4,6)
data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

```
data2 = data1[:2,3:]
data2
array([[ 3,  4,  5],
       [ 9, 10, 11]])
```

```
data2[1,2] = -1
data2
array([[ 3,  4,  5],
       [ 9, 10, -1]])
```

```
data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, -1],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

这种行为可能导致 bug 和计算错误，但如果你理解它，在处理大型数据集时可以获得一些重要的好处。如果你想修改切片或过滤操作得到的数据，同时又不改变原始数组，可以创建一个副本。例如，在清单 7.14 中，注意当修改副本中的元素时，原始数组保持不变。

## 清单 7.14 修改副本中的值

[点击此处查看代码图像](link)

```
data1 = np.arange(24).reshape(4,6)
data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

```
data2 = data1[:2,3:].copy()
data2
array([[ 3,  4,  5],
       [ 9, 10, 11]])

data2[1,2] = -1
data2
array([[ 3,  4,  5],
       [ 9, 10, -1]])

data1
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

## 一些数组方法

NumPy 数组内置了获取统计摘要数据和执行矩阵运算的方法。清单 7.15 展示了生成摘要统计的方法。有获取最大值、最小值、总和、均值和标准差的方法。除非指定了轴，否则所有这些方法都是对整个数组计算结果。如果指定轴值为 1，则会生成每行结果的数组。轴值为 0 时，会生成每列结果的数组。

清单 7.15 内省

点击此处查看代码图像

```
data = np.arange(12).reshape(3,4)
data
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])

data.max()         # Maximum value
11

data.min()         # Minimum value
0

data.sum()         # Sum of all values
66
```

```
data.mean()       # Mean of values
5.5

data.std()        # Standard deviation
3.452052529534663

data.sum(axis=1)  # Sum of each row
array([ 6, 22, 38])

data.sum(axis=0)  # Sum of each column
array([12, 15, 18, 21])

data.std(axis=0)  # Standard deviation of each row
array([3.26598632, 3.26598632, 3.26598632, 3.26598632])

data.std(axis=1)  # Standard deviation of each column
array([1.11803399, 1.11803399, 1.11803399])
```

清单 7.16 演示了数组可用的一些矩阵运算。包括返回转置、返回矩阵乘积和返回对角线。记住，你可以在数组之间使用乘法运算符（*）执行逐元素乘法。如果你想计算两个矩阵的点积，需要使用 @ 运算符或 `.dot()` 方法。

## 清单 7.16 矩阵运算

[点击此处查看代码图像](link)

```
A1 = np.arange(9).reshape(3,3)
A1
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])

A1.T            # Transpose
array([[0, 3, 6],
       [1, 4, 7],
       [2, 5, 8]])

A2 = np.ones(9).reshape(3,3)
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

```
A1 @ A2         # Matrix product
array([[ 3.,  3.,  3.],
       [12., 12., 12.],
       [21., 21., 21.]])

A1.dot(A2)      # Dot product
array([[ 3.,  3.,  3.],
       [12., 12., 12.],
       [21., 21., 21.]])

A1.diagonal()   # Diagonal
array([0, 4, 8])
```

与许多序列类型不同，数组只能包含一种数据类型。你不能同时拥有包含字符串和整数的数组。如果不指定数据类型，NumPy 会根据数据猜测类型。清单 7.17 显示，当你从整数开始时，NumPy 将数据类型设置为 int64。你还可以通过检查 nbytes 属性，看到此数组的数据占用了 800 字节的内存。

## 清单 7.17 自动设置类型

[点击此处查看代码图像](link)

```
darray = np.arange(100)
darray
array([ 0,   1,   2,   3,   4,   5,   6,   7,   8,   9,  10,  11,  12,  13,  14,
   15,  16,
        17,  18,  19,  20,  21,  22,  23,  24,  25,  26,  27,  28,  29,  30,  31,
   32,  33,
        34,  35,  36,  37,  38,  39,  40,  41,  42,  43,  44,  45,  46,  47,  48,
   49,  50,
        51,  52,  53,  54,  55,  56,  57,  58,  59,  60,  61,  62,  63,  64,  65,
   66,  67,
        68,  69,  70,  71,  72,  73,  74,  75,  76,  77,  78,  79,  80,  81,  82,
   83,  84,
        85,  86,  87,  88,  89,  90,  91,  92,  93,  94,  95,  96,  97,  98,  99])

darray.dtype
dtype('int64')

darray.nbytes
800
```

对于更大的数据集，你可以通过显式设置数据类型来控制内存使用量。`int8` 数据类型可以表示从 –128 到 127 的数字，因此对于 1–99 的数据集已经足够。你可以在创建数组时使用参数 `dtype` 来设置数据类型。清单 7.18 这样做，将数据大小减少到 100 字节。

## 清单 7.18 显式设置类型

[点击此处查看代码图像](link)

```
python
darray = np.arange(100, dtype=np.int8)
darray
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14,
       15, 16,
            17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31,
       32, 33,
            34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48,
       49, 50,
            51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65,
       66, 67,
            68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82,
       83, 84,
            85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99],
       dtype=int8)

darray.nbytes
100
```

> **注意**
> 
> 你可以在 [https://numpy.org/devdocs/user/basics.types.html](https://numpy.org/devdocs/user/basics.types.html) 查看许多可用的 NumPy 数据类型。

因为数组只能存储一种数据类型，所以不能插入无法转换为该数据类型的数据。例如，如果你尝试向 `int8` 数组添加字符串，会得到错误：

[点击此处查看代码图像](link)

```
python
darray[14] = 'a'
```

```
ValueError Traceback (most recent call last)
<ipython-input-335-17df5782f85b> in <module>
----> 1 darray[14] = 'a'

ValueError: invalid literal for int() with base 10: 'a'
```

如果向数组添加比数组数据类型更精细的数据，则会发生一个微妙的类型错误；这可能导致数据丢失。例如，假设你向 `int8` 数组添加浮点数 `0.5`：

```
darray[14] = 0.5
```

浮点数 `0.5` 被转换为整数，结果为 `0`：

```
darray[14]
0
```

如你所见，在决定最佳数据类型时，了解你的数据非常重要。

## 广播

你可以对不同维度的数组执行运算。当维度相同或至少一个数组的维度为一时，可以进行运算。清单 7.19 以三种不同方式将数组 `A1` 的每个元素加 1：首先使用相同维度（3, 3）的全一数组，然后使用一个维度为一的数组（1, 3），最后直接使用整数 1。

清单 7.19 广播

[点击此处查看代码图像](link)

```
A1 = np.array([[1,2,3],
               [4,5,6],
               [7,8,9]])

A2 = np.array([[1,1,1],
               [1,1,1],
               [1,1,1]])
```

```
A1 + A2
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

```
A2 = np.array([1,1,1])
A1 + A2
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8,  9, 10]])
```

```
A1 + 1
array([[ 2,  3,  4],
       [ 5,  6,  7],
       [ 8IMMEDIATE_STOP

```
[[ 7],
 [ 8],
 [ 9],
[10],
[11],
[12],
[13]]])

```
A6 = A4 - A5
A6
array([[[ 0,  1,  2,  3,  4],
       [-1,  0,  1,  2,  3],
       [-2, -1,  0,  1,  2],
       [-3, -2, -1,  0,  1],
       [-4, -3, -2, -1,  0],
       [-5, -4, -3, -2, -1],
       [-6, -5, -4, -3, -2],

       [[-2, -1,  0,  1,  2],
        [-3, -2, -1,  0,  1],
        [-4, -3, -2, -1,  0],
        [-5, -4, -3, -2, -1],
        [-6, -5, -4, -3, -2],
        [-7, -6, -5, -4, -3],
        [-8, -7, -6, -5, -4]]])
```

```
A6.shape
(2, 7, 5)
```

## NumPy 数学运算

除了 NumPy 数组之外，NumPy 库还提供了许多数学函数，包括三角函数、对数函数和算术函数。这些函数设计用于与 NumPy 数组一起执行，并且经常与其他库中的数据类型结合使用。本节简要介绍 NumPy 多项式。

NumPy 提供了 `poly1d` 类用于建模一维多项式。要使用这个类，需要从 NumPy 中导入它：

```
[1]    1 from numpy import poly1d
```

然后创建一个多项式对象，将系数作为参数传入：

```
poly1d((4,5))
poly1d([4, 5])
```

如果打印 `poly1d` 对象，它会显示多项式表示：

[Click here to view code image]

```
c = poly1d([4,3,2,1])
print(c)
     3      2
4 x + 3 x + 2 x + 1
```

如果为第二个参数提供值 `True`，则第一个参数将被解释为根而不是系数。下面的示例建模了由计算 (x − 4)(x − 3)(x − 2)(x − 1) 得到的多项式：

[Click here to view code image]

```
r = poly1d([4,3,2,1], True)
print(r)
     4      3      2
1 x - 10 x + 35 x - 50 x + 24
```

你可以通过将 x 值作为参数传递给对象本身来求多项式的值。例如，你可以对前面的多项式在 x 等于 5 时进行求值：

```
r(5)
24.0
```

`poly1d` 类允许你在多项式之间进行运算，例如加法和乘法。它还以特殊类方法的形式提供多项式功能。[Listing 7.21](#) 演示了使用这个类进行多项式运算的示例。

## Listing 7.21 多项式

[Click here to view code image]

```
p1 = poly1d((2,3))
print(p1)
2 x + 3

p2 = poly1d((1,2,3))
```

```
python
print(p2)
      2
1 x + 2 x + 3
```

```
python
print(p2*p1)           # 多项式相乘
    3      2
2 x + 7 x + 12 x + 9
```

```
python
print(p2.deriv())      # 求导
2 x + 2
```

```
python
print(p2.integ())      # 返回反导数
        3      2
0.3333 x + 1 x + 3 x
```

`poly1d` 类只是 NumPy 工具包中众多专业数学工具之一。这些工具与你在后续章节中将了解到的许多其他专业工具结合使用。

## 小结

第三方库 NumPy 是 Python 中进行数据科学运算的主力军。即使你直接使用 NumPy 数组，也会遇到它们，因为它们是许多其他库的构建模块。SciPy 和 Pandas 等库直接构建在 NumPy 数组之上。NumPy 数组可以具有多种维度和数据类型。你可以通过控制数据类型来调整它们以控制内存消耗。它们被设计用于高效处理大型数据集。

## 习题

- 1. 说出 NumPy 数组与 Python 列表之间的三个区别。

2. 给定以下代码，你期望 d2 的最终值是什么？

[Click here to view code image](link)

```
python
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
```

3. 给定以下代码，你期望 `d1[0,2]` 的最终值是什么？

[Click here to view code image](link)

```
python
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
d2[0,1] = 0
```

4. 如果将两个维度分别为 (1, 2, 3) 和 (5, 2, 1) 的数组相加，结果数组的维度将是什么？

5. 使用 `poly1d` 类来建模以下多项式：

6x⁴ + 2x³ + 5x² + x - 10

# 8

# SciPy

> 大多数人使用统计就像醉汉使用路灯一样；更多是为了支撑，而不是为了照明。

Andrew Lang

## 本章内容

- 使用 NumPy 进行数学运算

- SciPy 简介

- `scipy.misc` 子模块

- `scipy.special` 子模块

- `scipy.stats` 子模块

[第 7 章](chapter-7) "NumPy" 介绍了 NumPy 数组，它是许多数据科学相关库的基础构建模块。本章介绍 SciPy 库，这是一个用于数学、科学和工程的库。

## SciPy 概述

SciPy 库是一系列包的集合，它们在 NumPy 之上提供科学计算工具。它包含处理优化、傅里叶变换、信号处理、线性代数、图像处理和统计等的子模块。本章涉及三个子模块：`scipy.misc` 子模块、`scipy.special` 子模块以及 `scipy.stats`，后者是对数据科学最有用的子模块。

本章还将使用 `matplotlib` 库进行一些示例演示。它具有多种绘图类型以及图像的可视化功能。导入其绘图库的惯例是将其命名为 `plt`：

```
import matplotlib.pyplot as plt
```

## `scipy.misc` 子模块

`scipy.misc` 子模块包含那些"无家可归"的函数。这个模块中一个有趣的函数是 `scipy.misc.face()`，可以用以下代码运行：

[Click here to view code image](link)

```
from scipy import misc
import matplotlib.pyplot as plt
face = misc.face()
plt.imshow(face)
plt.show()
```

你可以自己尝试运行以生成输出。

`ascent` 函数返回一个可用于使用和演示的灰度图像。如果调用 `ascent()`，结果是一个二维 NumPy 数组：

[Click here to view code image](link)

```
a = misc.ascent()
print(a)
[[ 83  83  83 ... 117 117 117]
 [ 82  82  83 ... 117 117 117]
 [ 80  81  83 ... 117 117 117]
 ...
 [178 178 178 ...  57  59  57]
 [178 178 178 ...  56  57  57]
 [178 178 178 ...  57  57  58]]
```

如果你将这个数组传递给 `matplotlib` 绘图对象，你会看到 [图 8.1](link) 所示的图像：

```
plt.imshow(a)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_162_0.png)

图 8.1 来自 `scipy.misc` 子模块的演示图像

如本例所示，你可以使用 `plt.imshow()` 方法来可视化图像。

## `scipy.special` 子模块

`scipy.special` 子模块包含用于数学物理的工具。它包括艾里函数、椭圆函数、贝塞尔函数、斯特鲁维函数等。这些函数中的大多数支持广播，并且与 NumPy 数组兼容。要使用这些函数，只需从 SciPy 导入 `scipy.special` 并直接调用函数即可。例如，你可以使用 `special.factorial()` 函数计算一个数的阶乘：

[Click here to view code image](link)

```
from scipy import special
special.factorial(3)
6.0
```

你可以按如下方式计算组合数或排列数：

[Click here to view code image](link)

```
special.comb(10, 2)
45.0
```

```
special.perm(10,2)
90.0
```

这个示例展示了 10 个物品中每次选取 2 个的情况。

> **注意**
>
> `scipy.special` 有一个 `scipy.stats` 子模块，但它不适用于直接使用。相反，你应该使用 `scipy.stats` 子模块来满足统计需求。该子模块将在下面讨论。

## `scipy.stats` 子模块

`scipy.stats` 子模块提供概率分布和统计函数。以下各节简要介绍该子模块中提供的几种分布。

### 离散分布

SciPy 提供了一些共享通用方法的离散分布。这些通用方法在 [Listing 8.2](Listing 8.2) 中使用二项分布进行了演示。二项分布涉及一定数量的试验，每次试验只有成功或失败两种结果。

## Listing 8.2 二项分布

[Click here to view code image](Click here to view code image)

```
from scipy import stats
B = stats.binom(20, 0.3) # 定义一个二项分布，包含
                         # 20 次试验和 30% 的成功概率

B.pmf(2) # 概率质量函数（样本等于 2 的概率）
0.02784587252426866

B.cdf(4) # 累积分布函数（样本小于
         # 4 的概率）
0.2375077788776017

B.mean # 分布的均值
6.0

B.var()# 分布的方差
4.199999999999999

B.std()# 分布的标准差
2.04939015319194

B.rvs()# 从分布中获取一个随机样本
5

B.rvs(15) # 获取 15 个随机样本
array([ 2,  8,  6,  3,  5,  5, 10,  7,  5, 10,  5,  5,  5,  2,  6])
```

如果你从分布中抽取足够大的随机样本：

[Click here to view code image](Click here to view code image)

```
rvs = B.rvs(size=100000)
rvs
array([11,   4,   4, ...,   7,   6,   8])
```

你可以使用 `matplotlib` 来绘制它，从而了解其形状（参见[图 8.2](#)：

[Click here to view code image](#)

```
python
import matplotlib.pyplot as plt
plt.hist(rvs)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_165_0.png)

图 8.2 二项分布

图 8.2 中分布底部的数字代表每次 20 次试验中的成功次数。你可以看到 20 次中成功 6 次是最常见的结果，这与 30% 的成功率相符。

`scipy.stats` 子模块中建模的另一种分布是泊松分布。该分布建模了在一定时间范围内发生一定数量独立事件的概率。分布的形状由其均值控制，你可以通过 `mu` 关键字来设置。例如，较低的均值（如 3）会使分布向左偏斜，如图 8.3 所示：

[Click here to view code image](javascript:void(0))

```
python
P = stats.poisson(mu=3)
rvs = P.rvs(size=10000)
rvs
array([4, 4, 2, ..., 1, 0, 2])

plt.hist(rvs)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_166_0.png)

图 8.3 向左偏斜的泊松分布

较高的均值（如 15）会将分布推向右侧，如你在[图 8.4](#)中所见：

```
P = stats.poisson(mu=15)
rvs = P.rvs(size=100000)
plt.hist(rvs)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_167_0.png)

图 8.4 向右偏斜的泊松分布

`scipy.stats` 子模块中建模的其他离散分布还包括 Beta-二项分布、玻尔兹曼分布（截断普朗克分布）、普朗克分布（离散指数分布）、几何分布、超几何分布、对数分布和 Yule–Simon 分布等。在撰写本文时，`scipy.stats` 子模块中共有 14 种分布模型。

## 连续分布

`scipy.stats` 子模块包含的连续分布远多于离散分布；截至撰写本文时，共有 87 种连续分布。这些分布都接受位置（`loc`）和尺度（`scale`）参数。它们默认位置为 `0`，尺度为 `1.0`。

其中一种建模的连续分布是正态分布，你可能更熟悉它的另一个名字——钟形曲线。在这种对称分布中，一半数据位于均值左侧，一半位于右侧。以下是如何使用默认位置和尺度创建正态分布的方法：

[Click here to view code image](link)

```
python
N = stats.norm()
rvs = N.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

[图 8.5](link) 展示了绘制出的该分布。

![](img/86f551ae9cff57859ba8112f9079d7ba_169_0.png)

## 图 8.5 钟形曲线

你可以看到该分布以 0 为中心，大致包含在 –4 到 4 之间。图 8.6 展示了创建第二个正态分布的效果——这次将位置设置为 30，尺度设置为 50：

[Click here to view code image](link)

```
python
N1 = stats.norm(loc=30,scale=50)
rvs = N1.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_170_0.png)

图 8.6 偏移的钟形曲线

注意，该分布现在以 30 为中心，涵盖的数字范围要大得多。连续分布有一些共同的功能，在[清单 8.3](#)中进行了建模。请注意，该清单使用了位置偏移且标准差更大的第二个正态分布。

清单 8.3 **正态分布**

[Click here to view code image](#)

```
N1 = stats.norm(loc=30, scale=50)
N1.mean() # 分布的均值，与 loc 值一致
30.0
```

```
N1.pdf(4) # 概率密度函数
0.006969850255179491
```

```
N1.cdf(2) # 累积分布函数
0.28773971884902705
```

```
N1.rvs() # 随机样本
171.55168607574785
```

```
N1.var() # 方差
2500.0
```

```
N1.median() # 中位数
30.0
```

```
N1.std() # 标准差
50.0
```

## 注意

如果你尝试此处展示的示例，由于随机数生成的原因，你的一些值可能会有所不同。

以下是一种连续分布——指数分布，其特征是指数变化的曲线，向上或向下（参见图 8.7）：

[Click here to view code image](图 8.7)

```
E = stats.expon()
rvs = E.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

![](img/86f551ae9cff57859ba8112f9079d7ba_172_0.png)

## 图 8.7 指数变化分布

你可以看到图 8.7 显示了如你所期望的来自指数函数的曲线。以下是一种均匀分布，它具有恒定的概率，也被称为矩形分布：

[Click here to view code image](link)

```
python
U = stats.uniform()
rvs = U.rvs(size=10000)
rvs

array([8.24645026e-01, 5.02358065e-01, 4.95390940e-01, ...,
       8.63031657e-01, 1.05270200e-04, 1.03627699e-01])

plt.hist(rvs, bins=1000)
plt.show()
```

该分布在一定范围内给出均匀的概率。其绘图显示在[图 8.8](#)中。

![](img/86f551ae9cff57859ba8112f9079d7ba_173_0.png)

图 8.8 均匀分布

## 小结

NumPy 和 SciPy 库都提供了解决复杂数学问题的工具。这两个库涵盖了广泛而深入的资源，已有整本书专门介绍它们的应用。你仅看到了众多功能中的一小部分。当你开始解决或建模复杂的数学问题时，这些库应该是你首先寻找的地方。

## 习题

- 1. 使用 `scipy.stats` 子模块建模一个均值为 15 的正态分布。
- 2. 从习题 1 中建模的分布生成 25 个随机样本。
- 3. 哪个 scipy 子模块包含为数学物理设计的工具？
- 4. 离散分布提供了什么方法来计算其标准差？

# 9

# Pandas

> 要明确，*添加*数据。

Edward R. Tufte

## 本章内容

- Pandas DataFrame 简介
- 创建 DataFrame
- DataFrame 内省
- 访问数据
- 操作 DataFrame
- 操作 DataFrame 数据

Pandas DataFrame 构建在 NumPy 数组之上，可能是最常用的数据结构。DataFrame 就像是代码中的超级电子表格。它们是数据科学中使用的主要工具之一。本章将介绍创建 DataFrame、操作 DataFrame、访问 DataFrame 中的数据以及操作这些数据。

## 关于 DataFrame

Pandas DataFrame 与电子表格类似，由列和行组成。每一列都是一个 `pandas.Series` 对象。在某些方面，DataFrame 类似于二维 NumPy 数组，带有列标签和索引。然而，与 NumPy 数组不同，DataFrame 可以包含不同的数据类型。你可以将 `pandas.Series` 对象视为带有标签的一维 NumPy 数组。`pandas.Series` 对象与 NumPy 数组一样，只能包含一种数据类型。`pandas.Series` 对象可以使用许多与数组相同的方法，例如 `min()`、`max()`、`mean()` 和 `median()`。

通常的惯例是将 Pandas 包导入并别名为 `pd`：

```
import pandas as pd
```

## 创建 DataFrame

你可以从多种来源创建 DataFrame，包括字典和列表，更常见的是通过读取文件。你可以使用 `DataFrame` 构造函数创建一个空的 DataFrame：

[Click here to view code image](link)

```
df = pd.DataFrame()
print(df)
Empty DataFrame
Columns: []
Index: []
```

不过，作为最佳实践，DataFrame 应该用数据初始化。

## 从字典创建 DataFrame

你可以从字典列表或字典创建 DataFrame，其中每个键都是列标签，该键的值保存该列的数据。[清单 9.1](link) 展示了如何通过为每列创建数据列表，然后创建一个以列名为键、以这些列表为值的字典来创建 DataFrame。该清单展示了如何将这个字典传递给 `DataFrame` 构造函数来构建 DataFrame。

清单 9.1 **从字典创建 DataFrame**

[Click here to view code image](link)

```
first_names = ['shanda', 'rolly', 'molly', 'frank',
                'rip', 'steven', 'gwen', 'arthur']

last_names = ['smith', 'brocker', 'stein', 'bach',
               'spencer', 'de wilde', 'mason', 'davis']

ages = [43, 23, 78, 56, 26, 14, 46, 92]
data = {'first':first_names,
        'last':last_names,
        'ages':ages}

participants = pd.DataFrame(data)
```

生成的 DataFrame `participants` 在 Colab 或 Jupyter notebook 中如下所示：

| first | last | ages |
| --- | --- | --- |
| shanda | smith | 43 |
| rolly | brocker | 23 |
| molly | stein | 78 |
| frank | bach | 56 |
| rip | spencer | 26 |
| steven | de wilde | 14 |
| gwen | mason | 46 |
| arthur | davis | 92 |

> **注意**

在本章中，由代码示例生成的 DataFrame 表格将以表格形式呈现在代码之后。

你可以看到顶部的列标签、每行中的数据以及左侧的索引标签。

## 从列表的列表创建 DataFrame

你可以创建一个列表的列表，每个子列表包含一行数据，按列的顺序排列：

[点击此处查看代码图像](link)

```
data = [["shanda", "smith", 43],
        ["rolly", "brocker", 23],
        ["molly", "stein", 78],
        ["frank", "bach", 56],
        ["rip", "spencer", 26],
        ["steven", "de wilde", 14],
        ["gwen", "mason", 46],
        ["arthur", "davis", 92]]
```

然后你可以将其作为 data 参数使用：

[点击此处查看代码图像](link)

```
participants = pd.DataFrame(data)
participants
```

你会得到与从字典创建 DataFrame 相同的结果：

| | 0 | 1 | 2 |
|---|--------|----------|----|
| 0 | shanda | smith | 43 |
| 1 | rolly | brocker | 23 |
| 2 | molly | stein | 78 |
| 3 | frank | bach | 56 |
| 4 | rip | spencer | 26 |
| 5 | steven | de wilde | 14 |
| 6 | gwen | mason | 46 |
| 7 | arthur | davis | 92 |

注意，生成的 DataFrame 使用了整数作为列名。这是未提供列名时的默认行为。你可以显式地以字符串列表形式提供列名：

[点击此处查看代码图像](about:blank)

```
column_names = ['first', 'last', 'ages']
```

同样，你可以以列表形式提供索引标签：

[点击此处查看代码图像](about:blank)

```
index_labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
```

这些标签随后在初始化时使用，通过参数 `columns` 和 `index`：

[点击此处查看代码图像](about:blank)

```
participants = pd.DataFrame(data,
                            columns=column_names,
                            index=index_labels)
```

| | first | last | ages |
|:---|:---|:---|:---|
| a | shanda | smith | 43 |
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| d | frank | bach | 56 |
| e | rip | spencer | 26 |
| f | steven | de wilde | 14 |
| g | gwen | mason | 46 |
| h | arthur | davis | 92 |

## 从文件创建 DataFrame

虽然可以从字典和列表创建 DataFrame，但绝大多数情况下，你会从现有数据源创建 DataFrame。文件是这些数据源中最常见的。Pandas 提供了从多种常见文件类型创建 DataFrame 的函数，包括 CSV、Excel、HTML、JSON 和 SQL 数据库连接。

假设你想从 FiveThirtyEight 网站 https://data.fivethirtyeight.com 打开一个 CSV 文件，数据集为 `college_majors`。解压并上传 CSV 文件到 Colab 后，你只需将其路径提供给 Pandas 的 `read_csv` 函数即可打开：

[点击此处查看代码图像](https://data.fivethirtyeight.com)

```
python
college_majors = pd.read_csv('/content/all-ages.csv')
college_majors
```

| Major | Major_category | Total | Unemployment_rate |
|-------|---------------|-------|-------------------|
| GENERAL AGRICULTURE | Agriculture & Natural Resources | 128148 | 0.026147 |
| AGRICULTURE PRODUCTION AND MANAGEMENT | Agriculture & Natural Resources | 95326 | 0.028636 |
| AGRICULTURAL ECONOMICS | Agriculture & Natural Resources | 33955 | 0.030248 |
| ... | ... | ... | ... |
| MISCELLANEOUS BUSINESS & MEDICAL ADMINISTRATION | Business | 102753 | 0.052679 |
| HISTORY | Humanities & Liberal Arts | 712509 | 0.065851 |

| Major | Major_category | Total | Unemployment_rate |
| --- | --- | --- | --- |
| 1 | UNITED STATES HISTORY | Humanities & Liberal Arts | 177 | 0.073500 |
| 7 | | | 46 | |
| 2 | | | | |

Pandas 使用 CSV 文件中的数据来确定列标签和列类型。

## 与 DataFrame 数据交互

一旦数据加载到 DataFrame 中，你应该查看一下。Pandas 提供了多种访问 DataFrame 中数据的方式。你可以按行、列、单个单元格或这些的组合来查看数据。你也可以根据数值提取数据。

> **注意**
> 
> 当我第一次加载不熟悉的数据时，我会先查看前几行并检查数据的汇总统计信息。查看 DataFrame 的顶部几行可以让我了解新数据的样子，并确认数据符合预期。

### 头部和尾部

要查看 DataFrame 的顶部几行，你可以使用 `head` 方法，它返回前五行：

```
python
college_majors.head()
```

| Major | Major_category | Total | Unemployment_rate |
| --- | --- | --- | --- |
| 0 | GENERAL AGRICULTURE | Agriculture & Natural Resources | 128 | 0.026147 |
| 1 | AGRICULTURE PRODUCTION | Agriculture & | 953 | 0.028636 |

| Major | Major_category | Total | Unemployment_rate |
| --- | --- | --- | --- |
| AND MANAGEMENT | Natural Resources | 26 | |
| 2 AGRICULTURAL ECONOMICS | Agriculture & Natural Resources | 339 55 | 0.030248 |
| 3 ANIMAL SCIENCES | Agriculture & Natural Resources | 103 549 | 0.042679 |
| 4 FOOD SCIENCE | Agriculture & Natural Resources | 242 80 | 0.049188 |

`head` 方法接受一个可选参数，用于指定返回的行数。你可以这样指定返回前三行：

```
college_majors.head(3)
```

| Major | Major_category | Total | Unemployment_rate |
| --- | --- | --- | --- |
| 0 GENERAL AGRICULTURE | Agriculture & Natural Resources | 128 148 | 0.026147 |
| 1 AGRICULTURE PRODUCTION AND MANAGEMENT | Agriculture & Natural Resources | 953 26 | 0.028636 |
| 2 AGRICULTURAL ECONOMICS | Agriculture & Natural Resources | 339 55 | 0.030248 |

`tail` 方法的工作方式与 `head` 类似，但返回底部的行。它也接受一个可选参数来指定返回的行数：

```
college_majors.tail()
```

| Major | Major_category | Total | Unemployment_rate |
| --- | --- | --- | --- |
| 16 HOSPITALITY MANAGEMENT | Business | 200 854 | 0.051447 |

| Major | Category | Total | Unemployment_rate |
|-------|----------|-------|-------------------|
| MANAGEMENT INFORMATION SYSTEMS AND STATISTICS | Business | 156673 | 0.043977 |
| MISCELLANEOUS BUSINESS & MEDICAL ADMINISTRATION | Business | 102753 | 0.052679 |
| HISTORY | Humanities & Liberal Arts | 712509 | 0.065851 |
| UNITED STATES HISTORY | Humanities & Liberal Arts | 17746 | 0.073500 |

### 描述性统计

查看 DataFrame 的一些行之后，我喜欢了解数据的整体形态。其中一个工具是 DataFrame 的 `describe` 方法，它生成关于数据的各种描述性统计信息。你可以不带参数调用 `describe`，如下所示：

```
college_majors.describe()
```

| | Total | Unemployment_rate |
|---|-------|-------------------|
| count | 1.730000e+02 | 173.000000 |
| mean | 2.302566e+05 | 0.057355 |
| std | 4.220685e+05 | 0.019177 |
| min | 2.396000e+03 | 0.000000 |
| 25% | 2.428000e+04 | 0.046261 |

|  | Total | Unemployment_rate |
|---|---|---|
| 50% | 7.579100e+04 | 0.054719 |
| 75% | 2.057630e+05 | 0.069043 |
| max | 3.123510e+06 | 0.156147 |

该方法计算包含数值数据的列的计数、均值、标准差、最小值、最大值和分位数。它接受可选参数来控制处理哪些数据类型以及返回的分位数范围。要更改分位数，可以使用 `percentiles` 参数：

[点击此处查看代码图像](link)

```
college_majors.describe(percentiles=[0.1, 0.9])
```

|  | Total | Unemployment_rate |
|---|---|---|
| count | 1.730000e+02 | 173.000000 |
| mean | 2.302566e+05 | 0.057355 |
| std | 4.220685e+05 | 0.019177 |
| min | 2.396000e+03 | 0.000000 |
| 10% | 9.775600e+03 | 0.037053 |
| 50% | 7.579100e+04 | 0.054719 |
| 90% | 6.739758e+05 | 0.080062 |
| max | 3.123510e+06 | 0.156147 |

此示例指定了 10% 和 90% 的分位数，而不是默认的 25% 和 75%。注意，无论参数如何，50% 都会被插入。

如果你想查看从非数值列计算的统计信息，可以指定处理哪些数据类型。你可以使用 `include` 关键字来实现。传递给此关键字的值应该是一个数据类型序列，可以是 NumPy 数据类型，例如 `np.object`。在 Pandas 中，字符串
```

的类型为`object`，因此以下代码会包含字符串数据类型的列：

[Click here to view code image]

```
import numpy as np
college_majors.describe(include=[np.object])
```

这也会找到数据类型的字符串名称，对于`np.object`而言，该名称为`object`。以下代码会根据类型返回适当的统计信息：

[Click here to view code image]

```
college_majors.describe(include=['object'])
```

因此，对于字符串，你会得到计数、唯一值数量、最高值以及该最高值的频率：

| | Major | Major_category |
|---|---|---|
| count | 173 | 173 |
| unique | 173 | 16 |
| top | GEOSCIENCES | Engineering |
| freq | 1 | 29 |

你可以传递字符串`all`，而不是数据类型列表，以生成所有列的统计信息：

[Click here to view code image]

```
college_majors.describe(include='all')
```

| | Major | Major_category | Total | Unemployment_rate |
|---|---|---|---|---|
| count | 173 | 173 | 1.730000e+02 | 173.000000 |
| unique | 173 | 16 | NaN | NaN |
| top | GEOSCIENCES | Engineering | NaN | NaN |
| freq | 1 | 29 | NaN | NaN |
| mean | NaN | NaN | 2.302566e+05 | 0.057355 |
| std | NaN | NaN | 4.220685e+05 | 0.019177 |
| min | NaN | NaN | 2.396000e+03 | 0.000000 |
| 25% | NaN | NaN | 2.428000e+04 | 0.046261 |
| 50% | NaN | NaN | 7.579100e+04 | 0.054719 |
| 75% | NaN | NaN | 2.057630e+05 | 0.069043 |
| max | NaN | NaN | 3.123510e+06 | 0.156147 |

> **Note**
> 当某个统计信息不适用于某种数据类型时（例如字符串的标准差），会插入非数字值`NaN`。

如果你想排除某些数据类型，而不是指定要包含哪些类型，Pandas 提供了`exclude`参数，它接受与`include`相同类型的参数：

[Click here to view code image](code_image)

```
college_majors.describe(exclude=['int'])
```

## 访问数据

一旦使用`head`或`tail`初步查看了数据框，并使用`describe`了解了数据的整体情况，你就可以开始查看数据以及单独的列、行或单元格了。

这是本章前面提到的`participants` DataFrame：

**participants**

| | first | last | ages |
|---|--------|---------|------|
| a | shanda | smith | 43 |
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| d | frank | bach | 56 |
| e | rip | spencer | 26 |
| f | steven | de wilde | 14 |
| g | gwen | mason | 46 |
| h | arthur | davis | 92 |

## 括号语法

要在 Pandas DataFrame 中访问列或行，你需要使用括号语法。这种语法非常适合交互式会话，用于探索和玩转数据，而且使用它是一种最佳实践。

要访问单个列，你需要将列名作为参数放在括号中，类似于字典键：

```
participants['first']
a     shanda
b      rolly
c      molly
d      frank
e        rip
f     steven
g       gwen ISC
h      arthur
Name: first, dtype: object
```

你可以看到，这会返回该列的数据及其索引、标签和数据类型。如果列名不包含连字符或特殊字符，并且列名与 DataFrame 的现有属性不相同，你可以将其作为属性来访问。

例如，以下是如何访问`ages`列：

```
participants.ages
a    43
b    23
c    78
d    56
e    26
f    14
g    46
h    92
Name: ages, dtype: int64
```

这对于`first`或`last`列不起作用，因为它们已经作为 DataFrame 的属性存在。

要访问多个列，你需要将列标签指定为列表：

```
participants[['last', 'first']]
```

| | last | first |
|---|---|---|
| a | smith | shanda |
| b | brocker | rolly |
| c | stein | molly |
| d | bach | frank |
| e | spencer | rip |
| f | de wilde | steven |
| g | mason | gwen |

这会返回仅包含所请求列的 DataFrame。

括号语法是重载的，允许你获取行以及列。要指定行，你需要使用切片作为参数。如果切片使用整数，则这些整数表示要返回的行号。例如，要返回 DataFrame `participants`的第 3、4、5 行，可以使用切片`3:6`：

```
participants[3:6]
```

| | first | last | ages |
|---|---|---|---|
| d | frank | bach | 56 |
| e | rip | spencer | 26 |
| f | steven | de wilde | 14 |

你也可以使用索引标签进行切片。当使用标签切片时，最后一个值是包含在内的。因此要获取行`a`、`b`和`c`，你可以使用`a:c`进行切片：

```
participants['a':'c']
```

| | first | last | ages |
|---|---|---|---|
| a | shanda | smith | 43 |
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |

你可以通过使用布尔值列表来指示要返回哪些行。该列表应为每一行提供一个布尔值：所需行用`True`，其他行用`False`。以下示例返回第 2、3、6 行：

```
python
mask = [False, True, True, False, False, True, False, False]
participants[mask]
```

| | first | last | ages |
|---|---|---|---|
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| f | steven | de wilde | 14 |

括号语法提供了一种非常方便且易于阅读的数据访问方式。它通常用于交互式会话中，用于试验和探索 DataFrame，但对于大型数据集来说，它的性能未经过优化。在生产代码中或处理大型数据集时，推荐的数据框索引方式是使用 DataFrame 的`loc`和`iloc`索引器。这些索引器使用的括号语法与你在上面看到的非常相似。`loc`索引器使用标签进行索引，`iloc`使用索引位置。

## 按标签优化访问

使用`loc`索引器，你可以提供单个标签，将返回该行的值。例如，要获取标签为`c`的行的值，你只需将`c`作为参数提供：

```
python
participants.loc['c']
first    molly
last     stein
ages        78
Name: c, dtype: object
```

你可以提供标签切片，同样，最后一个标签是包含在内的：

```
python
participants.loc['c':'f']
```

| | first | last | ages |
|---|-------|------|------|
| c | molly | stein | 78 |
| d | frank | bach | 56 |
| e | rip | spencer | 26 |
| f | steven | de wilde | 14 |

或者你可以提供布尔值序列：

[Click here to view code image](linkWide)

```
python
mask = [False, True, True, False, False, True, False, False]
participants.loc[mask]
```

| | first | last | ages |
|---|-------|--------|------|
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| f | steven | de wilde | 14 |

可选的第二个参数可以指示要返回哪些列。例如，如果你想返回`first`列的所有行，你可以用切片指定所有行，加上逗号，再加上列标签：

[Click here to view code image](link)

```
python
participants.loc[:, 'first']
```

```
a    shanda
b     rolly
c      molly
d      frank
e        rip
f     steven
g       gwen
h     arthur
Name: first, dtype: object
```

你可以提供列标签列表：

[Click here to view code image](link)

```
participants.loc[:'c', ['ages', 'last']]
```

| | ages | last |
|:---|:---|:---|
| a | 43 | smith |
| b | 23 | brocker |
| c | 78 | stein |

或者你可以提供布尔值列表：

[Click here to view code image](link)

```
participants.loc[:'c', [False, True, True]]
```

| | last | ages |
|:---|:---|:---|
| a | smith | 43 |
| b | brocker | 23 |
| c | stein | 78 |

## 按索引优化访问

`iloc`索引器使你能够使用索引位置来选择行和列。与之前使用括号时类似，你可以使用单个值来指定单行：

[Click here to view code image](link)

```
participants.iloc[3]
first    frank
last     bach
ages      56
Name: d, dtype: object
```

或者你可以使用切片来指定多行：

```
participants.iloc[1:4]
```

| | first | last | ages |
|:---|:---|:---|:---|
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| d | frank | bach | 56 |

你可以选则使用第二个切片来指示要返回哪一列：

```
participants.iloc[1:4, :2]
```

| | first | last |
|:---|:---|:---|
| b | rolly | brocker |
| c | molly | stein |
| d | frank | bach |

## 掩码与过滤

DataFrame 的一个强大功能是能够基于值选择数据。你可以对列使用比较运算符来查看哪些值满足某些条件。例如，如果你想查看哪些行的

如果 college_majors DataFrame 的专业大类（major category）中包含 Humanities & Liberal Arts，可以使用相等运算符（==）：

[Click here to view code image](about:blank)

```
college_majors.Major_category == 'Humanities & Liberal Arts'
0       False
1       False
2       False
3       False
       ...
169     False
170     False
171      True
172      True
Name: Major_category, Length: 173, dtype: bool
```

这会生成一个 pandas.Series 对象，其中每个符合条件的行都标记为 True。布尔序列本身有一定用处，但真正的威力在于将其与索引器结合以筛选结果。请记住，loc 会返回输入序列中所有 True 值对应的行。你可以基于比较运算符和行来创建条件，例如，以下展示了使用大于运算符和 Total 行的情况：

[Click here to view code image](about:blank)

```
total_mask = college_majors.loc[:, 'Total'] > 1200000
```

你可以将结果用作掩码，仅选择满足该条件的行：

[Click here to view code image](about:blank)

```
top_majors = college_majors.loc[total_mask]
top_majors
```

| Major | Major_category | Total | Unemployment_rate |
| --- | --- | --- | --- |
| 2 | GENERAL EDUCATION | Education | 1438867 | 0.043904 |
| 5 |  |  | 867 |  |

| Major | Category | Total | Rate |
| --- | --- | --- | --- |
| ELEMENTARY EDUCATION | Education | 1446701 | 0.038359 |
| PSYCHOLOGY | Psychology & Social Work | 1484075 | 0.069667 |
| NURSING | Health | 1769892 | 0.026797 |
| GENERAL BUSINESS | Business | 2148712 | 0.051378 |
| ACCOUNTING | Business | 1779219 | 0.053415 |
| BUSINESS MANAGEMENT AND ADMINISTRATION | Business | 3123510 | 0.058865 |

你可以使用 `min()` 方法来检查生成的 DataFrame 是否满足条件：

```
top_majors.Total.min()
1438867
```

现在假设你想查看哪些专业大类的失业率最低。你可以在单个列以及整个 DataFrame 上使用 `describe`。例如，如果在 `Unemployment_rate` 列上使用 `describe`，你可以看到最低分位数的最高值为 0.046261：

[Click here to view code image](link)

```
college_majors.Unemployment_rate.describe()
count    173.000000
mean       0.057355
std        0.019177
```

```
min              0.000000
25%              0.046261
50%              0.054719
75%              0.069043
max              0.156147
Name: Unemployment_rate, dtype: float64
```

你可以为所有失业率小于或等于该值的行创建一个掩码：

[Click here to view code image]

```
employ_rate_mask = college_majors.loc[:, 'Unemployment_rate'] <= 0.046261
```

然后可以使用此掩码生成仅包含这些行的 DataFrame：

[Click here to view code image]

```
employ_rate_majors = college_majors.loc[employ_rate_mask]
```

接着，你可以使用 `pandas.Series` 对象的 `unique` 方法来查看生成的 DataFrame 中包含哪些专业大类：

[Click here to view code image]

```
employ_rate_majors.Major_category.unique()
array(['Agriculture & Natural Resources', 'Education',
       'Engineering',
       'Biology & Life Science', 'Computers & Mathematics',
       'Humanities & Liberal Arts', 'Physical Sciences',
       'Health',
       'Business'], dtype=object)
```

所有这些类别都至少有一行满足该就业率条件。

## Pandas 布尔运算符

你可以在条件结果中使用三种布尔运算符：AND（`&`）、OR（`|`）和 NOT（`~`）。你可以使用 `&` 或 `|` 来组合条件，创建更复杂的条件。你可以使用 `~` 来创建与条件相反的掩码。

例如，你可以使用 AND 基于之前的掩码创建一个新掩码，以查看最热门专业中哪些专业大类的失业率较低。为此，你在现有掩码之间使用 & 运算符来生成一个新掩码：

[Click here to view code image](link)

```

total_rate_mask = employ_rate_mask & total_mask
total_rate_mask
0     False
1     False
2     False
3     False
4     False
     ...
168   False
169   False
170   False
171   False
172   False
Length: 173, dtype: bool
```

通过查看生成的 DataFrame，你可以看到最热门专业中哪些专业的失业率最低：

[Click here to view code image](link)

```

college_majors.loc[total_rate_mask]
```

| Major | Major_category | Total | Unemployment_rate |
|-------|---------------|-------|-------------------|
| GENERAL EDUCATION | Education | 1438867 | 0.043904 |
| ELEMENTARY EDUCATION | Education | 1446701 | 0.038359 |
| NURSING | Health | 1769892 | 0.026797 |

你可以使用 ~ 运算符配合你的就业率掩码，创建一个所有行就业率都高于最低分位数最高值的 DataFrame：

[Click here to view code image]

```
lower_rate_mask = ~employ_rate_mask
lower_rate_majors = college_majors.loc[lower_rate_mask]
```

你可以通过在 Unemployment_rate 列上使用 min 方法来验证这一点，确认其高于最低分位数的最高值：

[Click here to view code image]

```
lower_rate_majors.Unemployment_rate.min()
0.046261360999999994
```

要选择所有符合最热门专业条件或就业率条件的行，你可以使用 | 运算符：

[Click here to view code image]

```
college_majors.loc[total_mask | employ_rate_mask]
```

生成的 DataFrame 包含符合任一条件的所有行。

## 操作 DataFrame

一旦你在 DataFrame 中获得了所需的数据，你可能想要修改该 DataFrame。你可以重命名列或索引，可以添加新列和新行，也可以删除列和行。

使用 DataFrame 的 rename 方法更改列标签非常简单。以下是如何使用 DataFrame 的 columns 属性查看当前列名：

[Click here to view code image]

```
participants.columns
Index(['first', 'last', 'ages'], dtype='object')
```

然后，你可以通过提供一个字典来重命名你选择的列，将每个旧列名映射到新列名。例如，以下是如何将列 `ages` 的标签更改为 `Age`：

[Click here to view code image](link)

```
participants.rename(columns={'ages': 'Age'})
```

| | first | last | Age |
|:---|:---|:---|:---|
| a | shanda | smith | 43 |
| b | rolly | brocker | 23 |
| c | molly | stein | 78 |
| d | frank | bach | 56 |
| e | rip | spencer | 26 |
| f | steven | de wilde | 14 |
| g | gwen | mason | 46 |
| h | arthur | davis | 92 |

默认情况下，`rename` 方法会返回一个使用新列标签的新 DataFrame。因此，如果你再次检查原始 DataFrame 的列名，会看到旧的列名：

[Click here to view code image](link)

```
participants.columns
Index(['first', 'last', 'ages'], dtype='object')
```

许多 DataFrame 方法都是这样工作的（保留原始状态）。其中许多方法提供了一个可选的 `inplace` 参数，如果设置为 `True`，则会修改原始 DataFrame：

[Click here to view code image](link)

```
participants.rename(columns={'ages':'Age'}, inplace=True)
```

```
participants.columns
```

```
Index(['first', 'last', 'Age'], dtype='object')
```

你可以使用索引器语法来创建新列。为此，你只需使用索引器并指定值，就像该列已经存在一样来访问它：

[Click here to view code image](link)

```
participants['Zip Code'] = [94702, 97402, 94223, 94705,
                            97503, 94705, 94111, 95333]
```

```
participants
```

| | first | last | Age | Zip Code |
|---|--------|---------|-----|----------|
| a | shanda | smith | 43 | 94702 |
| b | rolly | brocker | 23 | 97402 |
| c | molly | stein | 78 | 94223 |
| d | frank | bach | 99 | 94705 |
| e | rip | spencer | 26 | 97503 |
| f | steven | de wilde | 14 | 94705 |
| g | gwen | mason | 46 | 94111 |
| h | arthur | davis | 92 | 95333 |

你可以使用列之间的运算（如字符串相加）来为新列创建值。如果你决定添加一列包含参与者全名的列，可以从现有名字和姓氏列中构造这些值：

[Click here to view code image](link)

```
participants['Full Name'] = ( participants.loc[:, 'first'] +
                              participants.loc[:, 'last'] )
```

```
participants
```| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 43 | 94702 | shanda smith |
| b | rolly | brocker | 23 | 97402 | rolly brocker |
| c | molly | stein | 78 | 94223 | molly stein |
| d | frank | bach | 99 | 94705 | frank bach |
| e | rip | spencer | 26 | 97503 | rip spencer |
| f | steven | de wilde | 14 | 94705 | steven de wilde |
| g | gwen | mason | 46 | 94111 | gwen mason |
| h | arthur | davis | 92 | 95333 | arthur davis |

你可以使用相同的语法来更新某一列。例如，如果你决定让"全名"列中的值在名字之间有一个空格，你可以使用相同的列名来赋值：

```
participants['Full Name'] = ( participants.loc[:, 'first'] + ' ' + participants.loc[:, 'last'] )
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 43 | 94702 | shanda smith |
| b | rolly | brocker | 23 | 97402 | rolly brocker |
| c | molly | stein | 78 | 94223 | molly stein |
| d | frank | bach | 99 | 94705 | frank bach |
| e | rip | spencer | 26 | 97503 | rip spencer |
| f | steven | de wilde | 14 | 94705 | steven de wilde |
| g | gwen | mason | 46 | 94111 | gwen mason |
| h | arthur | davis | 92 | 95333 | arthur davis |

## 数据操作

Pandas 提供了多种方式来修改 DataFrame 中的数据。你可以使用之前用过的索引器来设置值。你可以对整个 DataFrame 或单个列执行操作。你还可以应用函数来更改列中的元素，或从多行或多列创建新值。

要使用索引器更改数据，你先以与查看数据相同的方式选择要放置新数据的位置，然后赋值。例如，要将 `h` 行 `first` 列中的 `arthur` 改为 `Paul`，可以使用 `loc`：

[点击此处查看代码图像](link)

```
participants.loc['h', 'first'] = 'Paul'
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 43 | 94702 | shanda smith |
| b | rolly | brocker | 23 | 97402 | rolly brocker |
| c | molly | stein | 78 | 94223 | molly stein |
| d | frank | bach | 99 | 94705 | frank bach |
| e | rip | spencer | 26 | 97503 | rip spencer |
| f | steven | de wilde | 14 | 94705 | steven de wilde |
| g | gwen | mason | 46 | 94111 | gwen mason |
| h | paul | davis | 92 | 95333 | arthur davis |

或者，你可以使用 `iloc` 将 `c` 行中 Molly 的年龄设置为 99：

```
点击此处查看代码图像
```

```
participants.iloc[3, 2] = 99
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 43 | 94702 | shanda smith |
| b | rolly | brocker | 23 | 97402 | rolly brocker |
| c | molly | stein | 78 | 94223 | molly stein |
| d | frank | bach | 99 | 94705 | frank bach |
| e | rip | spencer | 26 | 97503 | rip spencer |
| f | steven | de wilde | 14 | 94705 | steven de wilde |
| g | gwen | mason | 46 | 94111 | gwen mason |
| h | paul | davis | 92 | 95333 | arthur davis |

如果你将其视为列表和字典中索引赋值的变体，这应该相当直观。

在本章前面，你使用了列之间的运算来构造新列的值。你还可以使用就地运算符，如 `+=`、`-=` 和 `/=`，来更改列中的值。例如，要将每个参与者的年龄减 1，可以使用 `-=` 运算符：

```
点击此处查看代码图像
```

```
participants.Age -= 1
participants
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 42 | 94702 | shanda smith |
| b | rolly | brocker | 22 | 97402 | rolly brocker |
| c | molly | stein | 77 | 94223 | molly stein |
| d | frank | bach | 98 | 94705 | frank bach |
| e | rip | spencer | 25 | 97503 | rip spencer |
| f | steven | de wilde | 13 | 94705 | steven de wilde |
| g | gwen | mason | 45 | 94111 | gwen mason |
| h | paul | davis | 91 | 95333 | arthur davis |

## replace 方法

`replace` 方法在整个 DataFrame 中查找并替换值。例如，你可以用它来将名字 `rolly` 替换为 `Smiley`：

[点击此处查看代码图像](link)

```
python
participants.replace('rolly', 'Smiley')
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 42 | 94702 | shanda smith |
| b | smiley | brocker | 22 | 97402 | rolly brocker |
| c | molly | stein | 77 | 94223 | molly stein |
| d | frank | bach | 98 | 94705 | frank bach |
| e | rip | spencer | 25 | 97503 | rip spencer |
| f | steven | de wilde | 13 | 94705 | steven de wilde |
| ... | ... | ... | ... | ... | ... |

该方法也支持正则表达式。以下是如何构造一个正则表达式来匹配以 `s` 开头的单词，并将 `s` 替换为 `S`：

点击此处查看代码图像

```
participants.replace(r'(s)([a-z]+)', r'S\2', regex=True)
```

| | first | last | Age | Zip Code | Full Name |
|---|---|---|---|---|---|
| a | shanda | smith | 42 | 94702 | Shanda Smith |
| b | rolly | brocker | 22 | 97402 | rolly brocker |
| c | molly | stein | 77 | 94223 | molly Stein |
| d | frank | bach | 98 | 94705 | frank bach |
| e | rip | spencer | 25 | 97503 | rip Spencer |
| f | steven | de wilde | 13 | 94705 | Steven de wilde |
| g | gwen | mason | 45 | 94111 | gwen mason |
| h | paul | davis | 91 | 95333 | arthur davis |

DataFrame 和 `pandas.Series` 对象都有一个 `apply()` 方法，可以对值调用函数。对于 `pandas.Series` 对象，`apply()` 方法会对你选择的函数在 `pandas.Series` 对象中的每个值单独调用。

假设你定义了一个函数，将传递给它的任何字符串首字母大写：

点击此处查看代码图像

```
def cap_word(w):
    return w.capitalize()
```

然后，如果你将它作为参数传递给 `first` 列上的 `apply()`，它会使每个名字的首字母大写：

点击此处查看代码图像

```
participants.loc[:, 'first'].apply(cap_word)
a      Shanda
b       Rolly
c       Molly
d       Frank
e         Rip
f      Steven
g        Gwen
h        Paul
Name: first, dtype: object
```

对于 DataFrame，`apply` 以整行作为参数，使你能够从该行的列中产生新值。假设你定义了一个函数，使用 `first` 和 `Age` 列中的值：

[点击此处查看代码图像](link)

```
def say_hello(row):
    return f'{row["first"]} is {row["Age"]} years old.'
```

然后你可以将该函数应用于整个 DataFrame：

[点击此处查看代码图像](link)

```
participants.apply(say_hello, axis=1)
a     shanda is 42 years old.
b      rolly is 22 years old.
c      molly is 77 years old.
d      frank is 98 years old.
e        rip is 25 years old.
f     steven is 13 years old.
g       gwen is 45 years old.
h       paul is 91 years old.
dtype: object
```

你可以使用此方法跨行或跨列调用函数。使用 `axis` 参数来指示你的函数应该期望行还是列。

## 交互式显示

如果你在 Colab 中使用 DataFrame，你应该尝试运行以下代码片段：

[点击此处查看代码图像](link)

```
%load_ext google.colab.data_table
```

这会使你的 DataFrame 输出变为交互式，并使你能够交互式地筛选和选择。

## 总结

Pandas DataFrame 是一个强大的工具，用于在类似电子表格的环境中处理数据。你可以从多种来源创建 DataFrame，但从文件创建 DataFrame 是最常见的。你可以用新列和新行扩展 DataFrame。你可以使用强大的索引器访问数据本身，也可以使用它们来设置数据。DataFrame 提供了一种探索和操纵数据的绝佳方式。

## 问题

使用下表回答以下问题：

| 样本大小 (mg) | %P | %Q |
|---|---|---|
| 0.24 | 40 | 60 |
| 2.34 | 34 | 66 |
| 0.0234 | 12 | 88 |

- 1. 创建一个表示此表的 DataFrame。
- 2. 添加一个名为 Total Q 的新列，包含每个样本中 Q 的量（单位为 mg）。
- 3. 将 %P 和 %Q 列除以 100。

## 10

## 可视化库

> 一张图片最大的价值在于，它迫使我们注意到从未期望看到的东西。

约翰·图基

## 本章内容

- 使用 `matplotlib` 创建和美化图表
- 使用 Seaborn 及其主题进行绘图
- 使用 Plotly 和 Bokeh 绘图

数据可视化对于数据探索和展示至关重要。"一图胜千言"这句话 certainly 适用于理解数据。你往往能从可视化中获得从汇总统计中无法明显看出的洞察。统计学家弗朗西斯·安斯康姆 famously 创建了四个数据集，它们的汇总统计几乎相同，但绘制成图后却差异巨大。

有了可视化，解释数据也往往更加容易。想想演示文稿中的图表和图形是多么有效。幸运的是，Python 中有不少专为可视化设计的库。

## `matplotlib`

`matplotlib` 是创建出版级图表的基石工具。它被广泛使用，同时也作为其他绘图库的基础。它与 NumPy 和 Pandas 一样，属于 SciPy 生态系统的一部分。这是一个非常庞大的项目，功能广泛，但正因为其规模，使用起来可能较为复杂。

使用 `matplotlib` 有多种接口。如果你在网上搜索，尤其是在较老的示例中，可能会看到 `pylab` 接口，通常像这样导入：

```
from matplotlib.pylab import *
```

虽然这些较老的示例可能还有一些用处，但现在不推荐使用 `pylab`。它最初旨在模拟类似 MATLAB 的环境，MATLAB 是一种非 Python 的数学绘图工具。但导入模块的所有内容——即 `import *` 所做的——在 Python 中通常被视为不良做法。推荐的做法是显式导入你将要使用的功能。

`matplotlib` 推荐的接口是 `pyplot`，按惯例别名为 `plt`：

```
import matplotlib.pyplot as plt
```

`matplotlib` 中有两个核心概念：图形（figures）和坐标轴（axes）。*图形*用于绘制数据。*坐标轴*是可以使用坐标指定点的区域。坐标轴通过图形来可视化。单个图形可以有多个坐标轴，但一个坐标轴只能附加到一个图形上。

`matplotlib` 提供了两种创建图形和坐标轴的方法：显式创建或隐式创建。以下示例展示了隐式方法。

有一些绘图方法，如 `plt.plot` 和 `plt.hist`，会在当前坐标轴和图形上绘图。如果坐标轴和父图形尚不存在，这些方法会创建一个坐标轴和一个父图形。

`plt.plot` 方法根据 x 和 y 值创建折线图，如图 10.1 所示：

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_210_0.png)

图 10.1 基于 x 和 y 值的折线图

### 美化图表

你可以通过两种不同的机制来控制图表样式。一种是使用 `matplotlib.Line2D` 类的任意属性。这些属性控制图中使用的标记、线条样式和颜色。你可以在 `matplotlib` 文档中找到 `matplotlib.Line2D` 属性的完整列表（参见 https://matplotlib.org/3.3.3/api/_as_gen/matplotlib.lines.Line2D.html）。

你可以将这些属性作为关键字参数传递给 `plt.plot`。本节演示 `marker`、`linestyle` 和 `color` 属性的使用。

可用的标记类型如下：

- point marker
- pixel marker
- circle marker
- triangle_down marker
- triangle_up marker
- triangle_left marker
- triangle_right marker
- tri_down marker
- tri_up marker
- tri_left marker
- tri_right marker
- square marker
- pentagon marker
- star marker
- hexagon1 marker
- hexagon2 marker
- plus marker
- x marker
- diamond marker
- thin_diamond marker
- vline marker
- hline marker

你可以使用关键字 `marker` 来指定标记类型。此示例将标记设置为方形（见图 10.2）：

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_212_0.png)

图 10.2 方形标记图

可用的线条样式如下：

- `-` 实线样式
- `--` 虚线样式
- `-.` 点划线样式
- `:` 点线样式

你可以使用关键字 `linestyle` 来设置线条样式（见图 10.3）：

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_213_0.png)

图 10.3 使用关键字 `linestyle` 设置参数

可用的颜色如下：

- **b**：蓝色
- **g**：绿色
- **r**：红色
- **c**：青色
- **m**：品红色
- **y**：黄色
- **k**：黑色
- **w**：白色

你可以使用 `color` 关键字来设置颜色。如果你尝试此示例，将看到与图 10.3 相同的图表，但带有颜色：

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':', color='m')
```

设置样式属性的另一种方法是使用 `fmt` 参数。这是一个位置参数，出现在 Y 参数的右侧。它由格式字符串组成，使用标记、线条样式和颜色设置的简写形式。格式字符串的形式为 `[marker][line][color]`，所有部分都是可选的。例如，对于图 10.4 中的图表，你可以使用格式字符串 `s-.r` 将标记设置为方形、线条样式设置为虚线、颜色设置为红色：

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_215_0.png)

图 10.4 使用格式字符串 `s-.r` 的折线图

你可以同时使用格式字符串和关键字参数。例如，图 10.5 中的图表将格式字符串 `'s-.r'` 与关键字 `linewidth` 结合使用：

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt, linewidth=4.3)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_216_0.png)

图 10.5 使用关键字 `linewidth` 设置格式的折线图

### 带标签的数据

`matplotlib` 的绘图函数可以使用带标签的数据，包括 Pandas DataFrame、字典以及几乎任何使用括号语法访问数据的数据结构。你不需要为 x 和 y 提供一系列值，而是提供相应的标签。

以下是如何根据美国疾病控制与预防中心的数据（参见 https://www.cdc.gov/nchs/data/nhsr/nhsr122-508.pdf ）创建一个包含美国男性和女性 16 年间平均身高的 DataFrame：

```
import pandas as pd
```

```
data = {"Years": ["2000", "2002", "2004", "2006", "2008",
        "2010", "2012", "2014", "2016"],
        "Men": [189.1, 191.8, 193.5, 196.0, 194.7,
        196.3, 194.4, 197.0, 197.8],
        "Women": [175.7, 176.4, 176.5, 176.2, 175.9,
        175.9, 175.7, 175.8, 175.3]}
heights_df = pd.DataFrame(data)
```

你可以通过指定用于 x 和 y 的列标签以及数据来源的 DataFrame，来创建女性身高的折线图（见图 10.6）：

```
plt.plot('Years', 'Women', data=heights_df)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_217_0.png)

图 10.6 指定 x 和 y 标签的折线图

## 绘制多组数据

在同一图表上绘制多组数据有三种方法。第一种是多次调用绘图函数：

[点击此处查看代码图像](link)

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'

X1 = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y2 = [90, 89, 87, 82, 72, 60, 45, 28, 10, 0]
fmt2 = '^k:'
plt.plot(X, Y, fmt)
plt.plot(X1, Y2, fmt2)
```

请记住，`plt.plot` 使用当前的坐标轴和图形。这意味着多次调用将继续共享同一个图形和绘图。你可以在 [图 10.7](link) 中看到同一图形上的多个绘图。

![](img/86f551ae9cff57859ba8112f9079d7ba_219_0.png)

图 10.7 同一图形上的多个绘图

在同一图表上绘制多组数据的第二种方法是直接将多组数据传递给绘图函数：

```
plt.plot(X, Y, fmt, X1, Y2, fmt2)
```

对于带标签的数据，你可以传递多个标签，每一列都会被添加到图表中（参见图 10.8）：

[点击此处查看代码图像](link)

```
plt.plot('Years', 'Women', 'Men', data=heights_df)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_220_0.png)

图 10.8 包含多组数据的折线图

`matplotlib` 提供了便捷的函数来添加标签、标题和图表图例。你可以按照如下方式创建 [图 10.8](...) 中绘图的一个带标签版本（参见 [图 10.9](...)）：

[点击此处查看代码图像](...)

```
python
plt.plot('Years', 'Women', 'Men', data=heights_df)
plt.xlabel('Year')
plt.ylabel('Height (Inches)')
plt.title("Heights over time")
plt.legend(['Women', 'Men'])
```

![](img/86f551ae9cff57859ba8112f9079d7ba_221_0.png)

## 面向对象风格

本章到目前为止你所看到的处理图形和坐标轴的隐式方法，是一种探索数据的便捷方式，尤其是在交互式环境中。`matplotlib` 还允许你直接处理图形和坐标轴，这为你提供了更多的控制。`plt.subplots()` 函数返回一个图形和你指定数量的坐标轴。然后你可以在坐标轴上进行绘图，方式与使用隐式绘图时大致相同：

[点击此处查看代码图像](link)

```
fig, ax = plt.subplots()
ax.plot('Years', 'Women', 'Men', data=heights_df)
ax.set_xlabel('Year')
ax.set_ylabel('Height (Inches)')
ax.set_title("Heights over time")
ax.legend(['Women', 'Men'])
```

结果将与使用相同数据在 [图 10.9](link) 中绘制的图形一致。

如果你想在同一图形上制作多个图表，你可以指定多个坐标轴，如 [清单 10.1](link) 所示。第一个参数指定行数，第二个参数指定列数。[图 10.10](link) 展示了在图形上创建两个坐标轴的示例。

### 清单 10.1 创建多个坐标轴

[点击此处查看代码图像](link)

```
fig, (ax1, ax2) = plt.subplots(1, 2).  # 创建一个图形和两个坐标轴

ax1.plot('Years', 'Women', data=heights_df)  # 在第一个坐标轴上按年份绘制女性数据
ax1.set_xlabel('Year')  # 为第一个坐标轴的 x 轴添加标签
ax1.set_ylabel('Height (Inches)')  # 为第一个坐标轴的 y 轴添加标签
ax1.set_title("Women")  # 设置第一个坐标轴的标题
ax1.legend(['Women'])  # 设置第一个坐标轴的图例

ax2.plot('Years', 'Men', data=heights_df )  # 绘制第二个坐标轴
ax2.set_xlabel('Year')  # 设置第二个坐标轴的 x 轴标签
ax2.set_title("Men")  # 设置第二个坐标轴的标题
ax2.legend(['Men'])  # 设置第二个坐标轴的图例

fig.autofmt_xdate(rotation=65)  # 旋转日期标签
```

![](img/86f551ae9cff57859ba8112f9079d7ba_223_0.png)

隐式绘图风格非常适合在交互模式下探索数据。显式风格为你提供了更多的控制，通常推荐在生产代码中使用。

## Seaborn

Seaborn 是一个基于 `matplotlib` 构建的统计绘图库。它的设计目标是轻松创建美观的统计图形，并以默认样式通常比其他库提供的更好看而闻名。

按照惯例，Seaborn 以 `sns` 导入：

```
import seaborn as sns
```

Seaborn 包含一系列在提供的文档和教程中使用的示例数据集。这些数据集也为探索 Seaborn 的功能提供了便捷的数据来源。你可以使用函数 `sns.load_dataset()` 加载这些数据集，数据集名称作为参数。可用数据集列表见 [https://github.com/mwaskom/seaborn-data](https://github.com/mwaskom/seaborn-data)。

本示例展示了如何加载一个车祸数据集，然后选择要使用的列：

[点击此处查看代码图像](code_image)

```
car_crashes = sns.load_dataset('car_crashes')
car_crashes = car_crashes[['total', 'not_distracted', 'alcohol']]
```

本示例使用 Seaborn 的 `sns.relplot()` 函数来绘制两列之间的关系（参见 [图 10.11](#figure-10.11)）：

[点击此处查看代码图像](code_image)

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_225_0.png)

图 10.11 使用 Seaborn 的 `sns.relplot()` 函数绘制两列之间的关系

### Seaborn 主题

使用 Seaborn 主题是控制图表外观的简单方法。要使用 Seaborn 的默认主题，可以使用以下函数：

```
sns.set_theme()
```

你可以重新绘制数据以查看 [图 10.12](#) 中展示的新外观：

[点击此处查看代码图像](#)

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_226_0.png)

图 10.12 使用 Seaborn 主题控制图表外观

当你设置 Seaborn 主题时，它会应用于任何后续的绘图，即使是直接使用 `matplotlib` 创建的绘图。Seaborn 将 `matplotlib` 参数分为两组：一组处理绘图的美学风格，另一组处理比例元素。

有五种预设的 Seaborn 样式主题可用：`darkgrid`、`whitegrid`、`dark`、`white` 和 `ticks`。你可以使用 `sns.set_style()` 函数设置样式。例如，你可以按如下方式设置 `dark` 样式（参见图 10.13）：

![](img/86f551ae9cff57859ba8112f9079d7ba_228_0.png)

[点击此处查看代码图像](link)

```
python
sns.set_style('dark')
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

可用于设置图形元素比例的主题基于目标展示场景。它们包括 `paper`、`notebook`、`talk` 和 `poster`。

你可以使用 `sns.set_context` 函数设置主题：

```
sns.set_context('talk')
```

如果你重新绘制数据，比例会相应调整，如 [图 10.14](#) 所示：

[点击此处查看代码图像](#)

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_229_0.png)

**图 10.14** 使用 `sns.set_context` 函数重新绘制的数据

Seaborn 提供了许多绘图类型。其中用于查找数据相关性的最有用类型之一是 `sns.pairplot()`，它创建一个坐标轴网格，绘制 DataFrame 中所有列之间的关系。你可以使用 iris 数据集按如下方式创建配对图（参见 [图 10.15](#)）：

[点击此处查看代码图像](#)

```
df = sns.load_dataset('iris')
sns.pairplot(df, hue='species')
```

![](img/86f551ae9cff57859ba8112f9079d7ba_231_0.png)

图 10.15 使用 Iris 数据集的配对图

## Plotly

`matplotlib` 和 Seaborn 是创建适合出版的高质量静态图表的优秀工具。两者都可以扩展以创建交互式数据展示。然而，Plotly 和 Bokeh 库专门设计用于创建高质量的交互式图表。Plotly 提供了许多图表类型，但其一个突出特点是能够轻松构建 3D 图表。[图 10.16](Figure 10.16) 展示了一个动态绘图的静态版本。如果你在笔记本中运行此代码，你将能够旋转和缩放该绘图：

[点击此处查看代码图像](Click here to view code image)

```
python
import plotly.express as px
iris = px.data.iris()
fig = px.scatter_3d(iris,
                    x='sepal_length',
                    y='petal_width',
                    z='petal_length',
                    color='species')

fig.show()
```图 10.16 动态图的静态版本

## Bokeh

Bokeh 是 Plotly 的一个替代方案，用于轻松创建交互式图形。Bokeh 的一个突出特点是其使用了特殊的数据对象 `ColumnDataSource`。该对象提供了更优的性能，并且允许数据在不重新加载状态的情况下进行更新或追加。数据源还可以在多个图形之间共享，因此在一个图形中与数据的交互会修改另一个图形中的数据。[清单 10.2](link) 设置了多个共享数据对象的图形，[图 10.17](link) 展示了结果。

![](img/86f551ae9cff57859ba8112f9079d7ba_234_0.png)

图 10.17 多个共享数据对象的图形

> **注意**
> 
> 预先提醒，Bokeh 在 Colab 中需要额外的设置。本示例让你了解 Bokeh 的功能，但不会展示如何让它在 Colab 中绘图。

清单 10.2 **Bokeh 共享数据**

[点击此处查看代码图像](link)

```python
from bokeh.io import output_notebook
from bokeh.plotting import figure, show
from bokeh.models import ColumnDataSource
from bokeh.layouts import gridplot

Y = [x for x in range(0,200, 2)]
Y1 = [x**2 for x in Y]
X = [x for x in range(100)]
data={'x':X,
      'y':Y,
      'y1':Y1}

TOOLS = "box_select"
source = ColumnDataSource(data=data)
left = figure(tools=TOOLS,
              title='Brushing')

left.circle('x',
            'y',
            source=source)

right = figure(tools=TOOLS,
               title='Brushing')
right.circle('x',
             'y1',
             source=source)

p = gridplot([[left, right]])
show(p)
```

输出的图形允许跨轴选择，这是由所选工具定义的。这意味着如果你在一个图中选择了一个区域，第二个图中对应的点也会被选中。

## 其他可视化库

除了本章到目前为止介绍的库之外，还有许多其他优秀的可视化库。以下是一些你可能想要探索的库：

- `geoplotlib`：支持地图和地理数据的可视化
- `ggplot` (reus)：基于 R 语言包 ggplot2
- `pygal`：让你轻松创建简单的图表
- `folium`：支持创建交互式地图
- `missingno`：支持缺失数据的可视化

## 小结

可视化是数据探索中极其有用的部分，也是数据展示的重要组成部分。有许多可用于数据可视化的库，各有不同的专长和侧重点。`matplotlib` 是许多其他库的基础。它提供了广泛的功能，但学习曲线较陡。Seaborn 是一个基于 `matplotlib` 的统计可视化库，可以轻松改善图表外观，并为不同的目标媒介创建图表。Plotly 和 Bokeh 都专为创建交互式图表和仪表板而设计。

## 习题

使用以下示例回答下列问题：

[点击此处查看代码图像](link)

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

data = {'X'  : [x for x in range(50)],
        'Y'  : [y for y in range(50, 0, -1)],
        'Y1' : [y**2 for y in range(25, 75)]}

df = pd.DataFrame(data)
```

1. 使用 `matplotlib` 绘制列 `X` 和 `Y` 之间的关系。
2. 使用 `matplotlib` 在同一图中添加列 `X` 和 `Y1` 之间的关系。
3. 使用 `matplotlib` 在同一图形的不同坐标轴上绘制习题 1 和习题 2 中的关系。
4. 使用 Seaborn 将主题更改为 `darkgrid`，然后重复习题 3 中的绘图。

# 11

# 机器学习库

> 在实验完成后再请统计学家来，可能不过是请他做尸检：他也许能说出实验死于什么。

罗纳德·费希尔

## 本章内容

- 流行机器学习库概览
- Scikit-learn 简介
- 机器学习流程概览

*机器学习* 是让计算机利用数据找到解决问题的方法。相比之下，在传统编程中，程序员在代码中定义找到解决方案的方法，而不是解决方案本身。本章简要概述一些用于机器学习的流行库。这些库实现了用于创建和训练机器学习模型的算法。这些模型有各种用途，取决于问题的类型。例如，有些模型可用于预测未来值，另一些则可用于将数据分类到不同的组或类别中。

## 流行的机器学习库

四个最流行的机器学习库是 TensorFlow、Keras、PyTorch 和 Scikit-learn：

- **TensorFlow：** Google 开发的这个强大的库用于内部使用。它用于利用深度学习解决问题。这涉及定义转换数据的层，并在将解决方案拟合到数据时对这些层进行调整。

- **Keras：** 这个开源库旨在与 TensorFlow 配合使用，现在已包含在 TensorFlow 库中（参见 https://www.tensorflow.org/guide）。

- **PyTorch：** 这是 Facebook 对生产级机器学习库的贡献。它基于 Torch 库，该库利用 GPU 解决深度学习问题（参见 https://pytorch.org/docs/stable/index.html）。

- **Scikit-learn：** 这个流行的机器学习入门库构建在 NumPy 和 SciPy 之上。它包含了大多数传统算法的类。你将在下一节中了解更多关于 Scikit-learn 的内容。

## 机器学习的工作原理

机器学习算法可以分为两种类型：无监督学习和监督学习。无监督学习涉及在没有预先存在的结果可供检验的情况下发现数据中的洞察。这通常意味着根据数据的特征识别模式，而无需数据科学家的任何输入。监督学习涉及使用已知数据来训练和测试模型。通常，训练监督模型的步骤如下：

1. 转换数据。
2. 分离出测试数据。
3. 训练模型。
4. 测试准确率。

Scikit-learn 提供了简化每个步骤的工具，如下一节所述。

## 转换

对于某些算法，在训练模型之前转换数据是有利的。例如，你可能想将一个连续变量（如年龄）转换为离散类别（如年龄段）。Scikit-learn 包含多种类型的转换器，包括用于清洗、特征提取、降维和扩展的转换器。这些以类的形式表示，通常使用 `.fit()` 方法来确定转换，并使用 `.transform()` 方法来使用转换修改数据。[清单 11.1](link) 使用了 `MinMaxScaler` 转换器，它将值缩放到一个定义的范围内——默认为 0 到 1 之间。

### 清单 11.1 使用 `MinMaxScaler` 进行转换

[点击此处查看代码图像](link)

```python
import numpy as np
from sklearn.preprocessing import MinMaxScaler

data = np.array([[100, 34, 4],
                 [90,  2,  0],
                 [78, -12, 16],
                 [23,  45, 4]]) # 数据范围为 -12 到 100 的数组

data
array([[100,  34,   4],
       [ 90,   2,   0],
       [ 78, -12,  16],
       [ 23,  45,   4]])

minMax = MinMaxScaler()              # 创建转换器对象
scaler = minMax.fit(data)            # 将转换器拟合到数据

scaler.transform(data)               # 缩放到 0 到 1 之间
array([[1.        ,  0.80701754,  0.25      ],
       [0.87012987,  0.24561404,  0.        ],
       [0.71428571,  0.        ,  1.        ],
       [0.        ,  1.        ,  0.25      ]])
```

有时你可能想在拟合转换器之前分离数据。这样做时，转换器的设置不会受到影响

由测试数据决定。拟合和转换需要单独的方法；很容易对训练数据进行拟合，并用其来转换测试数据。

## 划分测试数据和训练数据

训练模型时需要避免的一个重要陷阱是**过拟合**，即模型完美预测了用于训练它的数据，但对新数据的预测能力却很差。从最简单的意义上说，避免过拟合的方法就是不要用训练数据来测试模型。Scikit-learn 提供了辅助方法，使数据划分变得简单。

在查看划分数据的示例之前，可以先加载一个简单的示例。与其他许多数据科学库一样，Scikit-learn 附带了一些样本数据集。清单 11.2 加载了鸢尾花数据集。注意，`.load_iris()` 函数加载了两个 NumPy 数据数组：第一个是源数据（将用于进行预测的特征），第二个是要预测的目标特征。就鸢尾花数据集而言，源数据包含 150 个样本，每个样本有 4 个特征，目标数据有 150 个，代表鸢尾花的类型。

## 清单Ix 11.2 加载样本数据集

[Click here to view code image](link)

```
from sklearn import datasets # Load the sample data sets
source, target = datasets.load_iris(return_X_y=True) # Load source and targets

print(type(source))
<class 'numpy.ndarray'>
print(source.shape)
 (150, 4)

print(type(target))
<class 'numpy.ndarray'>
print(target.shape)
 (150,)
```

清单 11.3 使用 Scikit-learn 的 `train_test_split()` 函数将库提供的鸢尾花数据集划分为训练集和测试集。可以看到样本被划分后，其中 112 个在训练集中，38 个在测试集中。

## 清单 11.3 划分数据集

[Click here to view code image](Click here to view code image)

```
from sklearn.model_selection import train_test_split

train_s, test_s, train_t, test_t = train_test_split(source, target)
train_s.shape
(112, 4)

train_t.shape
(112,)

test_s.shape
(38, 4)

test_t.shape
(38,)
```

## 训练与测试

Scikit-learn 提供了许多代表各种机器学习算法的类。这些类被称为*估计器*。许多估计器在实例化时可以通过参数进行调优。每个估计器都有一个 `.fit()` 方法，用于训练模型。大多数 `.fit()` 方法接受两个参数。第一个是某种训练数据，称为*样本*。第二个是这些样本的结果或目标。两个参数都应该是类数组对象，例如 NumPy 数组。训练完成后，模型可以使用其 `.predict()` 方法来预测结果。可以使用该方法所在模块的函数来检查预测的准确性。

清单 11.4 展示了使用 `KNeighborsClassifier` 估计器的简单示例。K 近邻是一种基于特征之间的距离对样本进行分组的算法。它通过将新样本与最近的现有样本进行比较来做出预测。可以通过选择与新样本比较的邻居数量来调整算法。模型训练完成后，可以使用测试数据进行预测，并检查这些预测的准确性。

## 清单 11.4 训练模型

[Click here to view code image](Click here to view code image)

```
from sklearn.neighbors import KNeighborsClassifier  # Import estimator class
from sklearn import metrics  # Import the metrics module to test accuracy
knn = KNeighborsClassifier(n_neighbors=3)  # Create 3-neighbor estimator
knn.fit(train_s, train_t)  # Train the model using the training data
test_prediction = knn.predict(test_s) ldi Make predictions from source data

metrics.accuracy_score(test_t, test_prediction)  # Accuracy against test data
0.8947368421052632
```

## 进一步了解 Scikit-learn

本章仅触及了 Scikit-learn 功能的皮毛。其他重要特性包括用于交叉验证的工具（数据集被多次划分以避免在测试数据上过拟合），以及管道（将转换器、估计器和交叉验证封装在一起）。如果你想进一步了解 Scikit-learn，可以在 [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/) 找到很棒的教程。

## 小结

用于创建机器学习模型的许多算法都在主要的 Python 机器学习库中有所体现。TensorFlow 是 Google 创建的深度学习库。PyTorch 是 Facebook 基于 Torch 构建的库。Scikit-learn 是一个流行的机器学习入门库。它有模块和函数来执行创建和分析模型所涉及的步骤。

## 习题

- 1. 在训练监督估计器的哪个步骤中，Scikit-learn 转换器会很有用？

- 2. 为什么在机器学习中区分训练数据和测试数据很重要？

- 3. 转换数据并训练模型后，接下来应该做什么？

## 12

## 自然语言工具包

> 统计学入门教科书中首先教授的内容之一就是相关不等于因果。这也是最先被遗忘的内容之一。

Thomas Sowell

## 本章内容

- NLTK 包简介
- 访问和加载样本文本
- 使用频率分布
- 文本对象
- 文本分类

使用计算机从文本中获取洞察非常有用。数据科学中解决从文本获取洞察的子领域称为*自然语言处理*。自然语言工具包（NLTK）是一个用于语言处理各方面的 Python 包。本章将快速了解这个强大的包。

## NLTK 样本文本

NLTK 包提供了来自许多来源的样本文本，你可以下载它们，然后用于探索语言处理。古腾堡计划是一个将书籍副本放到网上的项目（参见 http://www.gutenberg.org）。它主要由公共领域的书籍组成。该收藏的一个子集可供下载，用于 NLTK。你可以使用 `nltk.download()` 函数将数据下载到主目录下的 nltk_data/corpora 目录：

[Click here to view code image](javascript:void(0))

```
import nltk
nltk.download('gutenberg')
[nltk_data] Downloading package gutenberg to
[nltk_data]     /Users/kbehrman/nltk_data...
[nltk_data]    Unzipping corpora/gutenberg.zip.
True
```

然后你可以将数据导入 Python 会话，作为语料库读取器对象：

### 注意

每个语料库读取器都设计用于读取 NLTK 提供的特定文本集合。

[Click here to view code image](javascript:void(0))

```
from nltk.corpus import gutenberg

gutenberg
<PlaintextCorpusReader in
'/Users/kbehrman/nltk_data/corpora/gutenberg'>
```

不同类型的文本源有不同的语料库读取器。本示例使用 `PlaintextCorpusReader`，它是为纯文本设计的。你可以使用 `fileids()` 方法列出单个文本，该方法列出可用于加载文本的文件名：

[Click here to view code image](javascript:void(0))

```
gutenberg.fileids()
['austen-emma.txt',
 'austen-persuasion.txt',
 'austen-sense.txt',
 'bible-kjv.txt',
 'blake-poems.txt',
 'bryant-stories.txt',
 'burgess-busterbrown.txt',
 'carroll-alice.txt',
 'chesterton-ball.txt',
 'chesterton-brown.txt',
 'chesterton-thursday.txt',
 'edgeworth-parents.txt',
 'melville-moby_dick.txt',
 'milton-paradise.txt',
 'shakespeare-caesar.txt',
 'shakespeare-hamlet.txt',
 'shakespeare-macbeth.txt',
 'whitman-leaves.txt']
```

语料库读取器有不同的方法来读取文本。你可以加载被拆分为单个单词、句子或段落的文本。清单 12.1 以三种格式加载了威廉·莎士比亚的*尤利乌斯·凯撒*文本。

## 清单 12.1 加载文本

[Click here to view code image](link)

```
caesar_w = gutenberg.words('shakespeare-caesar.txt') # List of words
caesar_w
['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', ...]

nltk.download('punkt') # Download tokenizer used to define sentence endings
[nltk_data] Downloading package punkt to /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping tokenizers/punkt.zip.
True

caesar_s = gutenberg.sents('shakespeare-caesar.txt') # List of sentences
caesar_s
[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William',
    'Shakespeare', '1599', ']'], ['Actus', 'Primus', '.'], ...]

caesar_p = gutenberg.paras('shakespeare-caesar.txt') # List of paragraphs
caesar_p
[[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William',
'Shakespeare',
'1599', ']']], [['Actus', 'Primus', '.'], ['Scoena', 'Prima', '.']],
...]
```

请注意，在将文本解析为句子之前，你需要下载 Punkt 分词器。*分词器*（tokenizer）用于将一段文本拆分或标记化。Punkt 分词器用于将文本拆分为句子，它设计用于处理多种语言的文本。

[Listing 12.2](#)展示了如何使用 shell 命令`ls`查看主目录下的 NLTK 子目录，该命令用于列出对象和目录。你可以看到其中有语料库和分词器的目录。在语料库目录中，你可以看到已下载的集合。在分词器目录中，你可以看到已下载的分词器。punkt 子目录包含每种语言对应的文件。

## Listing 12.2 数据目录

[Click here to view code image](#)

```
!ls /root/nltk_data
corpora    tokenizers

!ls /root/nltk_data/corpora
gutenberg       gutenberg.zip

!ls /root/nltk_data/tokenizers
punkt    punkt.zip

!ls /root/nltk_data/tokenizers/punkt
PY3                  english.pickle   greek.pickle     russian.pickle
README               estonian.pickle  italian.pickle  slovene.pickle
czech.pickle         finnish.pickle   norwegian.pickle spanish.pickle
danish.pickle        french.pickle    polish.pickle    swedish.pickle
dutch.pickle         german.pickle    portuguese.pickle turkish.pickle
```

## 频率分布

你可以使用`nltk.FreqDist`类来统计文本中每个词出现的次数。这个类提供了一些方法，让你可以查看哪些词出现得最频繁，以及文本中包含多少个不同的词。（在这种情况下，术语*word*指的是任何非空白字符的文本片段。）

`FreqDist`会将标点符号与其他文本分开，作为独立的词。下面的示例使用`FreqDist`来查找文本中最常见的词：

```
caesar_dist = nltk.FreqDist(caesar_w)
caesar_dist.most_common(15)
 [(' , ', 2204),
  ('.', 1296),
  ('I', 531),
  ('the', 502),
  (':', 499),
  ('and', 409),
  ('"', 384),
  ('to', 370),
  ('you', 342),
  ('of', 336),
  ('?', 296),
  ('not', 249),
  ('a', 240),
  ('is', 230),
  ('And', 218)]
```

如果你想查看最常见的词但不包括标点符号，可以过滤掉标点符号。Python 标准库的`string`模块有一个`punctuation`属性，你可以利用它来实现这一目的。Listing 12.3 遍历文本的原始词语，检查每个项目是否为标点符号，如果不是，则将其添加到变量`caesar_r`的新列表中。该清单还比较了原始文件和过滤后文件的长度，发现文本中有 4,960 个标点符号。然后，该清单创建一个新的频率分布，以显示最常见的非标点词语。

## Listing 12.3 去除标点符号

```
import string
string.punctuation                          # Look at the punctuation
string
'!"#$%&\'()*+,-./:;<=>?@[\]^_`{|}~'

caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        caesar_r.append(word)             # Add non-punctuation words
```

```
len(caesar_w) - len(caesar_r)         # Get number punctuation
words
4960

caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('I', 531),
 ('the', 502),
 ('and', 409),
 ('to', 370),
 ('you', 342),
 ('of', 336),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', Ung 218),
 ('d', 215),
 ('in', 204),
 ('that', 200),
 ('Caesar', 189),
 ('my', 188)]
```

你可以在 Listing 12.3 中看到，Caesar 在文本中出现了 189 次。其他常见词并不能提供太多关于文本的深入见解。你可能想要过滤掉诸如"the"和"is"之类的常见词；为此，你可以使用名为`stopwords`的 NLTK 语料库。Listing 12.4 展示了如何下载这个语料库，并在创建新的频率分布之前过滤掉这些词。

## Listing 12.4 过滤停用词

[Click here to view code image]

```
nltk.download('stopwords')                      # Download stopwords
corpus
from nltk.corpus import stopwords
[nltk_data] Downloading package stopwords to
[nltk_data]     /Users/kbehrman/nltk_data...
[nltk_data]  Unzipping corpora/stopwords.zip.

english_stopwords = stopwords.words('english')   # Load English stop
words
english_stopwords[:10]
['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you',
"you're"]
```

```
python
caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            caesar_r.append(word)  # Not punctuation and not stop
words

len(caesar_w) - len(caesar_r)
14706

caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('Caesar', 189),
 ('Brutus', 161),
 ('Bru', 153),
 ('haue', 128),
 ('shall', 107),
 ('Cassi', 107),
 ('thou', 100),
 ('Cassius', 85),
 ('Antony', 75),
 ('know', 66),
 ('Enter', 63),
 ('men', 62),
 ('vs', 62),
 ('man', 58),
 ('thee', 55)]
```

现在，最常见的词列表让你对文本有了更深入的了解：你可以看到哪些角色被提及得最多。毫不奇怪，Caesar 和 Brutus 位列榜首。

[Listing 12.5](#)介绍了`FreqDist`类的一些方法。

## Listing 12.5 `FreqDist`类

[Click here to view code image]

```
python
caesar_dist.max()              # Get the word with the most
appearances
'Caesar'

caesar_dist['Cassi']     # Get the count for a particular word
107
```

```
python
caesar_dist.freq('Cassi') # Count of the word divided by total count
0.009616248764267098

caesar_dist.N()           # Get number of words
11127

caesar_dist.tabulate(10)  # Display the counts for the top 10 words
```

| Caesar | Brutus | Bru | haue | shall | Cassi | thou | Cassius | Antony | know |
|--------|--------|-----|------|-------|-------|------|---------|--------|------|
| 189 | 161 | 153 | 128 | 107 | 107 | 100 | 85 | 75 | 66 |

`FreqDist`还自带了一个内置的绘图方法。下面的示例绘制了出现频率最高的 10 个词（见图 12.1）：

```
python
caesar_dist.plot(10)
```

![](img/86f551ae9cff57859ba8112f9079d7ba_252_0.png)

图 12.1 出现频率最高的十个词

## 文本对象

NLTK 库提供了一个`Text`类，当你开始探索新文本时，它提供了一些有用的功能。`Text`类在初始化时接受一个词语列表作为参数：

[Click here to view code image](code_image)

```
from nltk.text import Text
caesar_t = Text(caesar_w)
type(caesar_t)
nltk.text.Text
```

`Text.concordance()`方法显示给定词语周围的上下文。在这个示例中，它展示了 Antony 在上下文中的五个示例：

[Click here to view code image](code_image)

```
caesar_t.concordance('Antony', lines=5)
Displaying  5 of 75 matches:
efulnesse . Exeunt . Enter Caesar , Antony for the Course ,
Calphurnia , Porti
 Of that quicke Spirit that is in Antony : Let me not hinder
Cassius your de
He loues no Playes , As thou dost Antony : he heares no Musicke ;
Seldome he
r ' d him the Crowne ? Cask . Why Antony Bru . Tell vs the manner
of it , ge
I did not marke it . I sawe Marke Antony offer him a Crowne , yet
' twas not
```

`Text.collocations()`方法显示最常一起出现的词语：

[Click here to view code image](code_image)

```
caesar_t.collocations(num=ansi=4)
Mark Antony; Marke Antony; Good morrow; Caius Ligarius
```

`Text.similar()`方法查找在给定词语的类似上下文中出现的词语：

[Click here to view code image](link)

```
python
caesar_t.similar('Caesar')
me it brutus you he rome that cassius this if men worke him vs
feare world thee
```

`Text.findall()`方法打印与正则表达式匹配的文本。你可以使用`<`和`>`来定义词边界，使用`.*`作为匹配任意内容的通配符，从而定义正则表达式匹配模式。以下模式匹配所有出现的情况：单词`o`后面跟着任何以`c`开头的词：

[Click here to view code image](link)

```
python
caesar_t.findall(r'<o><c.*>')
O Cicero; O Cassius; O Conspiracie; O Caesar; O Caesar; O Caesar; O
Constancie; O Caesar; O Caesar; O Caesar; O Cassius; O Cassius; O
Cassius; O Coward; O Cassius; O Clitus
```

`Text.dispersion_plot()`方法让你可以比较给定词语在文本中出现的位置（见图 12.2）：

[Click here to view code image](link)

```
python
caesar_t.dispersion_plot(['Caesar', 'Antony', 'Brutus', 'Cassi'])
```

## 文本分类

NLTK 提供了分类器类，实现了用于处理文本数据标注的不同算法。通常，要创建一个文本分类模型，你需要准备一组与类别或标签配对的特征。本节将通过一个使用 Brown 语料库的简单示例进行讲解，该语料库可通过 NLTK 获取（参见 http://korpus.uib.no/icame/brown/bcm.html）。这个语料库包含预先分类好的文本。

假设你认为可以根据某些词的出现情况，将来自这些文本的某个段落标注为社论或小说，这些词由变量 `tell_words` 指出：

[Click here to view code image](link)

```
python
tell_words = ['american', 'city', 'congress', 'country',
'county',
'nuclear',
'president',
'eyes',
'home',
'seemed',
'voice']
```

```
'editor', 'fact', 'government', 'national',
'party', 'peace', 'political', 'power',
'public', 'state', 'states', 'united', 'war',
'washington', 'world', 'big', 'church', 'every',
'face', 'felt', 'found', 'god', 'hand', 'head',
'house', 'knew', 'moment', 'night', 'room',
'stood', 'think', 'though', 'thought', 'told',
```

清单 12.6 展示了如何下载将要使用的语料库，并获取社论和小说类别的段落。

## 清单 12.6 下载语料库

[Click here to view code image](link)

```
nltk.download('brown')
[nltk_data] Downloading package brown to /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping corpora/brown.zip.

from nltk.corpus import brown
nltk.download('stopwords')
from nltk.corpus import stopwords
english_stopwords = stopwords.words('english')

ed_p = brown.paras(categories='editorial') # Load only editorial paragraphs

fic_p = brown.paras(categories='fiction')  # Load only fiction paragraphs

print(len(ed_p))
1003

print(len(fic_p))
1043
```

提供的段落格式是列表的列表，其中子列表代表句子。就本练习而言，假设你想要每个段落的单词集合。清单 12.7 定义了一个扁平化方法，然后对每个数据集中的段落进行扁平化处理。

## 清单 12.7 扁平化嵌套列表

[Click here to view code image](link)

```
def flatten(paragraph):
    output = set([])                          # Use a set as you only care about a
    single occurrence of a word
    for item in paragraph:
        if isinstance(item, (list, tuple)):   # Add item is a list or tuple
            output.update(item)
        else:
            output.add(item)                   # Add item
    return output

ed_flat = []
for paragraph in ed_p:
    ed_flat.append(flatten(paragraph))         # Flatten the editorial paragraphs
fic_flat = []
for paragraph in fic_p:
    fic_flat.append(flatten(paragraph))        # Flatten the fiction paragraphs
```

接下来，你需要根据来源类别为每个段落配对标签。清单 12.8 对社论和小说文本都进行了此操作，然后使用 `random` 模块中的 `shuffle` 方法打乱顺序，以确保顺序不会影响分类器。

## 清单 12.8 标注数据

[Click here to view code image](link)

```
labeled_data = []
for paragraph in ed_flat:
    labeled_data.append((paragraph, 'editorial'))

for paragraph in fic_flat:
    labeled_data.append((paragraph, 'fiction'))
```

```
from random import shuffle
shuffle(labeled_data)
```

分类器不使用原始段落，而是期望一个特征集。该特征集将采用将特征映射到值的字典形式。清单 12.9 定义了一个函数来创建特征字典：如果在段落中找到某个提示词，则其值设为 True，否则设为 False。然后使用它将特征和标签配对列出。它将此信息拆分为训练数据和测试数据，以便训练分类器。

## 清单 12.9 定义特征

[Click here to view code image](javascript:void(0))

```
def define_features(paragraph):
    features = {}
    for tell_word in tell_words:
        features[tell_word] = tell_word in paragraph
    return features

feature_data = []
for labeled_paragraph in labeled_data:
    paragraph, label = labeled_paragraph
    feature_data.append((define_features(paragraph), label,))

train_data = feature_data[:1400]
test_data = feature_data[1400:]
```

清单 12.10 展示了如何使用 `nltk.NaiveBayesClassifier` 类训练模型，并使用训练好的模型对单个特征集进行分类，检查哪些提示词对训练影响最大，然后使用测试数据检查准确率。

## 清单 12.10 训练和测试模型

[Click here to view code image](javascript:void(0))

```
bayes = nltk.NaiveBayesClassifier.train(train_data) # Train a model
bayes.classify(train_data[0][0]) # Classify one of the training set paragraphs
'fictio'
```

```
bayes.show_most_informative_features()
Most Informative Features
                         knew = True              fictio : editor =    22.3
                        : 1.0
                       editor = True              editor : fictio =    16.6
                        : 1.0
                        stood = True              fictio : editor =    16.0
                        : 1.0
                   political = True              editor : fictio =    14.5
                        : 1.0
                      nuclear = True              editor : fictio =    12.4
                        : 1.0
                   government = True              editor : fictio =    10.8
                        : 1.0
                      thought = True              fictio : editor =    10.2
                        : 1.0
                       seemed = True              fictio : editor =     7.0
                        : 1.0
                     national = True              editor : fictio =     6.6
                        : 1.0
                       public = True              editor : fictio =     6.5
                        : 1.0
```

```
nltk.classify.accuracy(bayes, test_data) # Check the accuracy
0.6842105263157895
```

你可以看到，该模型在预测测试数据标签方面的准确率约为 66%；这比抛硬币要好。

这个示例应该让你对使用 NLTK 分类器有所了解了。NLTK 的内容远不止本章所介绍的这些。如果你想了解更多关于使用 NLTK 进行自然语言处理的知识，请查看该库的创始人所著的 *Natural Language Processing with Python* 一书（参见 [http://www.nltk.org/book](http://www.nltk.org/book)）。

## 小结

NLTK 库包含用于处理文本的工具，并附带可供下载和使用的示例文本。`FreqDist` 类让你能够深入了解不同单词出现的频率。`Text` 类提供了一种便捷的方式来探索新文本。NLTK 带有内置的分类器类，可用于根据训练数据对文本进行分类。

## 练习题

- 1. 将简·奥斯汀的 *Emma* 以单词、句子和段落的形式加载。
- 2. 统计刘易斯·卡罗尔的 *Alice in Wonderland* 中单词 Alice 的出现次数。
- 3. 使用 `tabulate` 查看 *Alice in Wonderland* 中出现频率最高的 10 个单词，排除标点和停用词。
- 4. 在 *Alice in Wonderland* 中查找与 rabbit 相似的单词。
- 5. 使用 `names` 语料库找出 *Hamlet* 中出现频率最高的 10 个名字。

# 第三部分

# Python 进阶

# 13

# 函数式编程

> 控制复杂性是计算机编程的本质。
> 
> Brian Kernighan

## 本章内容

- 函数式编程简介
- 状态和作用域
- 函数式函数
- 列表推导式
- 生成器

正如你在本书中迄今为止所看到的，一个最基本的 Python 程序由一系列语句组成，这些语句可以是简单的或复合的。你组织这些语句的方式会对性能、可读性和修改便利性产生影响。一些被广泛采用的方法包括过程式编程、函数式编程和面向对象编程。本章将介绍函数式编程的一些概念，包括推导式和生成器，这两者都是从纯函数式语言借鉴而来的。

## 函数式编程简介

函数式编程基于数学中的函数。从这个意义上说，函数将输入映射到输出。对于任何输入，只能有一个输出；换句话说，一个特定输入的输出总是相同的。一些编程语言，如 Haskell 和 Erlang，严格遵守这一限制。Python 足够灵活，可以在不严格遵循的情况下采用一些函数式概念。Python 中的函数式编程有时被称为*函数式轻量编程*。

## 作用域与状态

程序的*状态*包括在该程序某一时刻存在的名称、定义和值，包括函数定义、导入的模块以及赋值给变量的值。状态具有所谓的*作用域*——即状态所适用的程序区域。作用域是层次结构的。当你缩进代码块时，这段代码就具有了一个嵌套作用域。它从周围未缩进的代码继承作用域，但不会直接改变外部作用域。

[Listing 13.1](#) 在外部作用域中为变量 `a` 和 `b` 设置了值。然后函数的代码块将 `a` 设置为不同的值并打印两个变量。你可以看到，当函数被调用时，它使用自己对变量 `a` 的定义，但从外部作用域继承对 `b` 的定义。在外部作用域中，函数赋值给 `a` 的值被忽略，因为它超出了作用域。

### Listing 13.1 继承作用域

[Click here to view code image](#)

```
python
a = 'a outer'
b = 'b outer'

def scoped_function():
    a = 'a inner'
    print(a)
    print(b)

scoped_function()
a inner
b outer
```

```
python
print(a)
a outer
```

```
python
print(b)
b outer
```

## 依赖全局状态

本书中迄今为止的代码大多使用过程式方法呈现。在这种方法中，当前状态由当前行之前已运行的语句定义。这种状态在整个程序中共享，并在整个程序中被修改。这意味着一个使用状态来确定其输出的函数，即使输入相同，也可能有不同的输出。让我们看一些对比过程式方法与函数式方法的例子。

[Listing 13.2](#) 创建了一个函数 `describe_the_wind()`，它返回一个使用在外部作用域中定义的变量 `wind` 的句子。你可以看到这个函数的输出将取决于这个变量。

### Listing 13.2 依赖外部作用域

[Click here to view code image](#)

```
python
wind = 'Southeast'

def describe_the_wind():
    return f'The wind blows from the {wind}'

describe_the_wind()
'The wind blows from the Southeast'

wind = 'North'
describe_the_wind()
'The wind blows from the North'
```

更具函数式风格的方法是将变量作为参数传递。这样，无论外部状态如何，函数对于传递给它的值都会返回相同的值：

[Click here to view code image](#)

```
def describe_the_wind(wind):
    return f'The wind blows from the {wind}'

describe_the_wind('Northeast')
'The wind blows from the Northeast'
```

## 改变状态

除了不依赖外部状态外，函数式函数不应直接改变外部状态。Listing 13.3 展示了一个在函数 `change_wind()` 内改变外部状态变量 `WIND` 的程序。注意 `global` 关键字的使用，它表示要更改外部状态变量，而不是在内部状态中定义新变量。

### Listing 13.3 修改外部作用域

[Click here to view code image](link)

```
WINDS = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
WIND = WINDS[0]

def change_wind():
    global WIND
    WIND = WINDS[(WINDS.index(WIND) + 1)%3]

WIND
'Northeast'

change_wind()
WIND
'Northwest'

for _ in WINDS:
    print(WIND)
    change_wind()
Northwest
Southeast
Northeast
Northwest
```

获得相同输出的更具函数式风格的方法是将 `winds` 变量移到内部状态中，并让函数 `change_wind()` 接受一个参数来确定输出，如 [Listing 13.4](...) 所示。

### Listing 13.4 不修改外部作用域

[Click here to view code image](...)

```
def change_wind(wind_index):
    winds = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
    return winds[wind_index]

print( change_wind(0) )
Northeast

print( change_wind(1) )
Northwest

print( change_wind(2) )
Southeast

print( change_wind(3) )
Southwest
```

## 改变可变数据

改变外部状态的一种更微妙的方式是传递可变对象。请记住，可变对象是指其内容可以更改的对象，例如列表和字典。如果你在外部状态中设置一个变量，将其作为参数传递给函数，然后在函数的内部状态中更改其值，外部状态中的变量版本将保留其原始值。下面是一个例子：

[Click here to view code image](...)

```
b = 1

def foo(a):
    a = 2

foo(b)
print(b)
1
```

然而，如果你将可变对象（如字典）作为参数传递给函数，在函数中对该对象所做的任何更改也会反映在外部状态中。下面的例子定义了一个接受字典作为参数并更改其一个值的函数：

[Click here to view code image](javascript:void(0))

```
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_mutable_data(data):
    '''A function which changes mutable data.'''
    data['owner'] = 'White Star Line'


change_mutable_data(d)
print(d)
{'vehicle': 'ship', 'owner': 'White Star Line'}
```

你可以看到，字典 d 在传递给此函数后，其值在外部状态中被更改了。

以这种方式改变可变对象的外部作用域可能导致难以发现的错误。避免这种情况的一种方法是，如果你的数据结构不是太大，可以在内部作用域中制作副本，并操作该副本：

[Click here to view code image](javascript:void(0))

```
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_owner(data):
    new_data = data.copy()
    new_data['owner'] = 'White Star Line'
    return new_data


changed = change_owner(d)
changed
{'owner': 'White Star Line', 'vehicle': 'ship'}
```

通过在副本上操作，更容易看出值在哪里被更改。

## 函数式编程函数

三个来自函数式编程世界的 Python 内置函数是 `map()`、`filter()` 和 `reduce()`。

`map()` 函数应用于一个值序列并返回一个 `map` 对象。输入序列可以是任何可迭代类型——即任何可以迭代的对象，例如 Python 序列。返回的 `map` 对象也是可迭代的，因此你可以遍历它或将其转换为列表以查看结果：

[Click here to view code image](about:blank)

```
def grow_flowers(d):
    return d * "❀"

gardens = map(grow_flowers, [0,1,2,3,4,5])

type(gardens)
map

list(gardens)
['', '❀', '❀❀', '❀❀❀', '❀❀❀❀', '❀❀❀❀❀']
```

你可以为 `map()` 提供一个接受多个参数的函数，并提供多个输入值序列：

[Click here to view code image](about:blank)

```
l1 = [0,1,2,3,4]
l2 = [11,10,9,8,7,6]

def multi(d1, d2):
    return d1 * d2

result = map(multi, l1, l2)
print( list(result) )
 [0, 10, 18, 24, 28]
```

注意在这个例子中，其中一个输入序列比另一个长。`map()` 函数在到达最短输入序列的末尾时停止。

`reduce()` 函数也接受一个函数和一个可迭代对象作为参数。然后它使用该函数返回一个基于输入的单一值。例如，如果你想从账户余额中减去一笔金额，你可以使用 `for` 循环这样做：

[Click here to view code image](link)

```
python
initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

balance = initial_balance

for debit in debits:
    balance -= debit

balance
6405
```

你可以使用 `reduce()` 函数实现相同的结果，如下所示：

[Click here to view code image](link)

```
python
from functools import reduce

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

def minus(a, b):
    return a - b

balance = reduce(minus, debits, initial_balance)
balance
6405
```

`operator` 模块提供了所有标准运算符作为函数，包括标准数学运算的函数。你可以使用 `operator.sub()` 函数作为 `reduce()` 的参数来替代 `minus()` 函数：

[Click here to view code image](link)

```
python
from functools import reduce
import operator

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]
```

```
reduce(operator.sub, debits, initial_balance)
6405
```

`filter()`函数接受一个函数和一个可迭代对象作为参数。该函数应根据每个元素返回`True`或`False`。结果是一个可迭代对象，仅包含使函数返回`True`的输入值。例如，要从字符串中仅获取大写字母，你可以定义一个测试字符是否大写的函数，并将其和字符串一起传递给`filter()`：

[点击此处查看代码图像](link)

```
charles = 'ChArlesTheBald'

def is_cap(a):
    return a.isupper()

retval = filter(is_cap, charles)
list(retval)
['C', 'A', 'T', 'B']
```

我真正推荐使用lambda函数的少数情况之一，就是当你使用`map()`、`filter()`和`reduce()`函数时。当你进行简单比较时——例如找出所有小于10且大于3的数字——你可以使用lambda函数和`range()`，以一种简洁且易读的方式：

[点击此处查看代码图像](link)

```
nums = filter(lambda x: x > 3, range(10))
list(nums)
 [4, 5, 6, 7, 8, 9]
```

## 列表推导式

列表推导式是从函数式编程语言Haskell借鉴而来的语法（参见 https://docs.python.org/3/howto/functional.html）。Haskell是一种完全函数式编程语言，其实现的语法适合纯函数式方法。你可以将列表推导式视为返回列表的单行`for`循环。尽管列表推导式的来源是函数式编程，但它们的使用已成为所有Python方法中的标准。

## 列表推导式的基本语法

列表推导式的基本语法如下：

[ \<返回的项\> for \<源项\> in \<可迭代对象\> ]

例如，给定一个名字列表，你想将名字改为标题大小写（即首字母大写），你可以使用`x.title()`作为返回的项，每个名字作为源项：

```
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = [x.title() for x in names]
capd
['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

这相当于使用`for`循环的等效过程：

```
def count_flower_petals(d):
    return f"{d} petals counted so far"

counts = map(count_flower_petals, range(6))

list(counts)
['0 petals counted so far',
 '1 petals counted so far',
 '2 petals counted so far',
 '3 petals counted so far',
 '4 petals counted so far',
 '5 petals counted so far']
```

你可以用以下更简单的列表推导式替换这段代码：

```
[f"{x} petals counted so far" for x in range(6)]
['0 petals counted so far',
 '1 petals counted so far',
 '2 petals counted so far',
 '3 petals counted so far',
 '4 petals counted so far',
 '5 petals counted so far']
```

你还可以使用以下语法在列表推导式中添加条件：

```
[ \<返回的项\> for \<源项\> in \<可迭代对象\> if \<条件\> ]
```

通过使用条件，你可以轻松复制`filter()`函数的功能。例如，以下`filter()`示例仅返回大写字母：

```
characters = ['C', 'b', 'c', 'A', 'b', 'P', 'g', 'S']
def cap(a):
    return a.isupper()
```

```
retval = filter(cap, characters)

list(retval)
['C', 'A', 'P', 'S']
```

你可以用以下使用条件的列表推导式替换此函数：

[点击此处查看代码图像](link)

```
characters = ['C', 'b', 'c', 'A', 'b','P', 'g', 'S']
[x for x in characters if x.isupper()]
['C', 'A', 'P', 'S']
```

## 多个变量

如果源可迭代对象中的项是序列，你可以使用多个变量来解包它们：

[点击此处查看代码图像](link)

```
points = [(12, 3), (-1, 33), (12, 0)]

[ f'x: {x} y: {y}' for x, y in points ]
['x: 12 y: 3', 'x: -1 y: 33', 'x: 12 y: 0']
```

你可以通过在同一个列表推导式中使用多个`for`语句来实现嵌套`for`循环的等效操作：

[点击此处查看代码图像](link)

```
list_of_lists = [[1,2,3], [4,5,6], [7,8,9]]

[x for y in list_of_lists for x in y]
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## 字典推导式

字典推导式使用与列表推导式类似的语法。但是，与向`列表`追加单个值不同，你向字典添加键/值对。此示例使用两个`列表`中的值来构建字典：

[点击此处查看代码图像](javascript:void(0))

```
names = ['James', 'Jokubus', 'Shaemus']
scores = [12, 33, 23]

{ name:score for name in names for score in scores}
{'James': 23, 'Jokubus': 23, 'Shaemus': 23}
```

## 生成器

在处理大数值范围时，使用`range`对象而非`列表`的一大优势在于，`range`对象会在你请求时计算结果。这意味着它的内存占用始终很小。生成器让你能够使用自己的计算来按需创建值，其工作方式与`range`对象类似。

## 生成器表达式

创建生成器的一种方式是使用生成器表达式，它使用与列表推导式相同的语法，只是将包围的方括号替换为圆括号。此示例展示了如何基于相同的计算创建`列表`和生成器，并打印它们：

[点击此处查看代码图像](javascript:void(0))

```
l_ten = [x**3 for x in range(10)]
g_ten = (x**3 for x in range(10))

print(f"l_ten is a {type(l_ten)}")
l_ten is a <class 'list'>


print(f"l_ten prints as: {l_ten}")
l_ten prints as: [0, 1, 8, 27, 64, 125, 216, 343, 512, 729]

print(f"g_ten is a {type(g_ten)}")
```

```
g_ten is a <class 'generator'>
```

```
print(f"g_ten prints as: {g_ten}")
g_ten prints as: <generator object <genexpr> at 0x7f3704d52f68>
```

当你打印`列表`时，你可以看到其内容；生成器则不然。要从生成器获取值，你必须请求下一个值，这可以通过使用`next()`函数来实现：

```
next(g_ten)
0
```

或者，更常见的是，你可以在`for`循环中迭代生成器：

点击此处查看代码图像

```
for x in g_ten:
    print(x)
1
8
27
64
125
216
343
512
729
```

由于生成器仅按需生成值，因此无法对它们进行索引或切片：

点击此处查看代码图像

```
g_ten[3]
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-6-e7b8f961aa33> in <module>()
      1
----> 2 g_ten[3]

TypeError: 'generator' object is not subscriptable
```

生成器相对于`列表`的一个重要优势是它们的内存占用。以下示例使用`sys.getsizeof()`函数来比较列表和生成器的大小：

[点击此处查看代码图像](javascript:void(0))

```
python
import sys
x = 100000000
l_big = [x for x in range(x)]
g_big = (x for x in range(x))

print( f"l_big is {sys.getsizeof(l_big)} bytes")
l_big is 859724472 bytes

print( f"g_big is {sys.getsizeof(g_big)} bytes")
g_big is 88 bytes
```

## 生成器函数

你可以使用生成器函数来创建复杂的生成器。生成器函数看起来像普通函数，但将`return`语句替换为`yield`语句。生成器保持自己的内部状态，按需返回值：

[点击此处查看代码图像](javascript:void(0))

```
python
def square_them(numbers):
    for number in numbers:
        yield number * number


s = square_them(range(10000))

print(next(s))
0

print(next(s))
1

print(next(s))
4

print(next(s))
9
```

生成器相对于`列表`的另一个优势是能够创建无限生成器——即没有终点的生成器。无限生成器返回尽可能多的值。例如，你可以创建一个数字递增生成器，想递增多少次都可以：

[点击此处查看代码图像](link)

```
python
def counter(d):
    while True:
        d += 1
        yield d

c = counter(10)

print(next(c))
11

print(next(c))
12

print(next(c))
13
```

[清单 13.5](link)将四个生成器链接在一起。这是一种让每个生成器保持可理解性的有用方式，同时仍然利用生成器的即时计算特性。

## 清单 13.5 生成器管道

[点击此处查看代码图像](link)

```
python
evens = (x*2 for x in range(5000000))
three_factors = (x//3 for x in evens if x%3 == 0)
titles = (f"this number is {x}" for x in three_factors)
capped = (x.title() for x in titles)

print(f"The first call to capped: {next(capped)}")

`The first call to capped: This Number Is 0`

python
print(f"The second call to capped: {next(capped)}")

`The second call to capped: This Number Is 2`

python
print(f"The third call to capped: {next(capped)}")

`The third call to capped: This Number Is 4`
```

使用生成器是提高代码性能的好方法。每当你需要遍历一个长序列的计算值时，都应该考虑使用它们。

## 摘要

函数式编程是一种组织程序的方法，对于设计可以并发运行的软件非常有用。它基于这样一个理念：函数的内部状态不应被改变，也不应改变调用它的代码的外部状态。对于给定的输入，函数应始终返回相同的值。三个源自函数式编程世界的 Python 内置函数是 `map()`、`filter()` 和 `reduce()`。使用列表推导式和生成器都是创建值序列的非常 Pythonic 的方式。当你遍历大量值或不知道需要多少值时，建议使用生成器。

## 问题

- 1. 以下代码会输出什么？

[点击此处查看代码图像](link)

```python
a = 1
b = 2

def do_something(c):
    c = 3
    a = 4
    print(a)
    return c

b = do_something(b)
print(a + b)
```

- 2. 使用 `map()` 函数，将字符串 `'omni'` 转换为列表 `['oo', 'mm', 'nn', 'ii']`。

- 3. 使用 `sum()` 函数（它对序列的内容求和）和列表推导式，求出 100 以下正偶数的和。

- 4. 编写一个生成器表达式，返回不超过 1,000 的立方数。

- 5. 斐波那契数列以 0 和 1 开始，之后的每个数字都是前两个数字之和。编写一个计算斐波那契数列的生成器函数。

## 14

## 面向对象编程

> 任何傻瓜都能写出计算机可以理解的代码。优秀的程序员写出人类可以理解的代码。

Martin Fowler

## 本章内容

- 链接状态与函数
- 类与对象
- 特殊函数
- 类继承

面向对象的编程方法是最流行的方法之一。它试图通过结合功能和数据来建模对象及其关系。如果你考虑用代码建模一辆汽车，面向对象的方法是将加速或制动等操作的方法，以及油箱中燃油量等数据都附加到同一个对象上。其他方法会将数据（在本例中是油量）与函数定义分开，可能将数据作为参数传递给函数。面向对象方法的最大优势是能够创建人类可理解的复杂系统表示。

## 状态与函数的捆绑

与函数式方法不同，面向对象编程将数据和功能捆绑在一起，形成称为*对象*的捆绑体。可以说 Python 中的一切都是对象；即使是基本类型也有方法和数据。例如，一个 `int` 对象不仅保存一个值；它还有方法。其中一个方法是 `to_bytes()` 方法，它将值转换为其字节表示：

[点击此处查看代码图像](link)

```python
my_num = 13
my_num.to_bytes(8, 'little')
b'\r\x00\x00\x00\x00\x00\x00`__init__()`方法，每次实例化对象时都会调用。它通常用于为对象设置初始属性值。清单14.3定义了一个名为`Initialized`的类，其中包含一个`__init__()`方法，该方法接受一个额外参数`n`。当你实例化这个类时，必须为该参数提供一个值，然后它会被赋给变量`count`。该变量可以被类中的其他方法通过`self.count`访问，也可以从实例化对象中通过`<object>.<attribute>`访问。

## 清单 14.3 `__init__`方法

[Click here to view code image](http://example.com)

```
class Initialized():
    def __init__(self, n):
        self.count = n

    def increment_count(self):
        self.count += 1

initialized = Initialized(2)
initialized.count
2

initialized.increment_count()
initialized.count
3
```

## 表示方法

`__repr__()`和`__str__()`方法用于控制对象的表示方式。`__repr__()`方法旨在提供对象的技术性描述。理想情况下，该描述包含重新创建对象所需的信息。如果你将对象作为语句使用，看到的就是这种表示。`__str__()`方法旨在定义一个不那么严格但更友好的表示方式。这是将对象转换为字符串时的输出，`print()`函数会自动执行此操作。清单14.4展示了`__repr__()`和`__str__()`的使用。

## 清单 14.4 `__repr__`和`__str__`

```
class Represented():
    def __init__(self, n):
        self.n = n

    def __repr__(self):
        return f'Represented({self.n})'

    def __str__(self):
        return 'Object demonstrating __str__ and __repr__'

represented = Represented(13)

represented
Represented(13)

r = eval(represented.__repr__())
type(r)
__main__.Represented

r.n
13

str(represented)
'Object demonstrating __str__ and __repr__'

print(represented)
Object demonstrating __str__ and __repr__
```

## 富比较方法

富比较方法用于定义对象在使用Python内置运算符时的行为。清单14.5展示了如何为各种比较运算符定义方法。`CompareMe`类使用变量`score`来进行比较，仅在必要时才回退到变量`time`。

**清单 14.5** 比较方法

```
class CompareMe():
    def __init__(self, score, time):
        self.score = score
        self.time = time

    def __lt__(self, O):
        """ Less than"""
        print('called __lt__')
        if self.score == O.score:
            return self.time > O.time
        return self.score < O.score

    def __le__(self, O):
        """Less than or equal"""
        print('called __le__')
        return self.score <= O.score

    def __eq__(self, O):
        """Equal"""
        print('called __eq__')
        return (self.score, self.time) == (O.score, O.time)

    def __ne__(self, O):
        """Not Equal"""
        print('called __ne__')
        return (self.score, self.time) != (O.score, O.time)

    def __gt__(self, O):
        """Greater Than"""
        print('called __gt__')
        if self.score == O.score:
            return self.time < O.time
        return self.score > O.score

    def __ge__(self, O):
        """Greater Than or Equal"""
        print('called __ge__')
        return self.score >= O.score
```

清单14.6使用不同的值实例化`CompareMe`类，然后测试一些比较运算符。

## 清单 14.6 尝试运算符

[Click here to view code image](link)

```
high_score  = CompareMe(100, 100)
mid_score   = CompareMe(50, 50)
mid_score_1 = CompareMe(50, 50)
low_time    = CompareMe(100, 25)

high_score > mid_score
called __gt__
True

high_score >= mid_score_1
called __ge__
True

high_score == low_time
called __eq__
False

mid_score == mid_score_1
called __eq__
True

low_time > high_score
called __gt__
True
```

可以定义将属性与对象进行比较的比较方法。[清单 14.7](link)创建了一个类，该类直接将其`score`属性与另一个对象进行比较。这使你能够将对象与任何可与`int`比较的类型进行比较。（为简洁起见，此清单仅实现了小于和等于方法。）

## 清单 14.7 与对象比较

[Click here to view code image](link)

```
class ScoreMatters():
    def __init__(self, score):
        self.score = score

    def __lt__(self, O):
        return self.score < O

def __eq__(self, O):
    return self.score == O

my_score = ScoreMatters(14)
my_score == 14.0
True

my_score < 15
True
```

在Python代码中，重要的是不要定义令人困惑或不合逻辑的比较。在这些定义中，你需要考虑最终用户。例如，清单14.8定义了一个类，它比任何与之比较的对象都大——甚至是它自己。这可能会让该类的最终用户感到困惑。

## 清单 14.8 一个令人困惑的大类

[Click here to view code image](Click here to view code image)

```
class ImAllwaysBigger():
    def __gt__(self, O):
        return True

    def __ge__(self, O):
        return True

i_am_bigger = ImAllwaysBigger()
no_i_am_bigger = ImAllwaysBigger()

i_am_bigger > "Anything"
True

i_am_bigger > no_i_am_bigger
True

no_i_am_bigger > i_am_bigger
True

i_am_bigger > i_am_bigger
True
```

## 数学运算符方法

Python为数学运算提供了特殊方法。[清单 14.9](.)定义了一个类，实现了`+`、`-`和`*`运算符的方法。该类基于其`.value`变量返回新对象。

**清单 14.9** 选定的数学运算

[Click here to view code image](.)

```
python
class MathMe():
    def __init__(self, value):
        self.value = value

    def __add__(self, O):
        return MathMe(self.value + O.value)

    def __sub__(self, O):
        return MathMe(self.value - O.value)

    def __mul__(self, O):
        return MathMe(self.value * O.value)

m1 = MathMe(3)
m2 = MathMe(4)
m3 = m1 + m2
m3.value
7

m4 = m1 - m3
m4.value
-4

m5 = m1 * m3
m5.value
21
```

还有许多其他特殊方法，包括位运算方法，以及用于定义支持切片的类容器对象的方法。有关特殊方法的完整列表，请参阅[https://docs.python.org/3/reference/datamodel.html#special-method-names](https://docs.python.org/3/reference/datamodel.html#special-method-names)。

## 继承

继承是面向对象编程中最重要、最强大的概念之一。通过继承，一个类可以将另一个或多个类声明为其父类。子类可以像使用自己定义的方法和变量一样使用父类的方法和变量。[清单 14.10](link)定义了一个`Person`类，然后将其作为另一个`Student`类的父类。

**清单 14.10** 基本继承

[Click here to view code image](link)

```
python
class Person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

class Student(Person):
    def introduce_yourself(self):
        print(f'Hello, my name is {self.first_name}')


barb = Student('Barb', 'Shilala')
barb.first_name
'Barb'

barb.introduce_yourself()
Hello, my name is Barb
```

注意，`Student.introduce_yourself()`方法使用了`Person.first_name`变量，就好像它是`Student`类的一部分一样。如果你检查实例的类型，会看到它是`Student`：

```
python
type(barb)
__main__.Student
```

重要的是，如果你使用`isinstance()`函数，可以看到该实例既是`Student`类的实例：

```
python
isinstance(barb, Student)
True
```

也是`Person`类的实例：

```
isinstance(barb, Person)
True
```

当你编写的代码期望在多个类之间共享某些行为时，继承就很有用。例如，如果你正在实现一个作业编排系统，你可能期望每种作业类型都有一个`run()`方法。不必测试每种可能的作业类型，你可以只定义一个带有`run()`方法的父类。任何继承自该父类（因此也是该父类的实例）的作业都会定义`run()`方法，如[清单 14.11](listing-14-11)所示。

## 清单 14.11 测试基类

[Click here to view code image](click-here-to-view-code-image)

```
class Job():
    def run(self):
        print("I'm running")

class ExtractJob(Job):
    def extract(self, data):
        print('Extracting')

class TransformJob(Job):
    def transform(self, data):
        print('Transforming')

job_1 = ExtractJob()
job_2 = TransformJob()
for job in [job_1, job_2]:
    if isinstance(job, Job):
        job.run()
I'm running
I'm running
```

如果子类定义的变量或方法与其父类中的名称相同，子类的实例将使用子类的定义。例如，假设你定义了一个带有`run()`方法的父类：

[Click here to view code image](click-here-to-view-code-image)

```python
class Parent():
    def run(self):
        print('I am a parent running carefully')
```

Also say that you define a child class that redefines the method:

[点击此处查看代码图片](link)

```python
class Child(Parent):
    def run(self):
        print('I am a child running wild')
```

子类的实例将使用子类中定义的方法：

[点击此处查看代码图片](link)

```python
child = Child()
child.run()
I am a child running wild
```

有时显式调用父类的方法很有用。例如，在子类的`__init__()`方法中调用父类的`__init__()`方法是很常见的做法。`super()`函数用于访问父类及其属性。下面的示例使用`super()`从子类`Student`中调用`Person.__init__()`：

[点击此处查看代码图片](link)

```python
class Person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name


class Student(Person):
    def __init__(self, school_name, first_name, last_name):
        self.school_name = school_name
        super().__init__(first_name, last_name)

lydia = Student('Boxford', 'Lydia', 'Smith')
lydia.last_name
'Smith'
```

继承不限于一个父类或一个层级。一个类可以继承自另一个类，而那个类本身又继承自另一个类：

[点击此处查看代码图片](link)

```python
class A():
    pass

class B(A):
    pass

class C(B):
    pass

c = C()
isinstance(c, B)
True

isinstance(c, A)
True
```

一个类也可以继承自多个父类：

[点击此处查看代码图片](link)

```python
class A():
    def a_method(self):
        print("A's method")

class B():
    def b_method(self):
        print("B's method")

class C(A, B):
    pass

c = C()
c.a_method()
A's method

c.b_method()
B's method
```

> **注意**
> 
> 一般来说，我建议尽可能避免构建过于复杂的继承树。复杂的继承会变得非常难以调试，因为你需要追踪树中定义的变量和方法之间的交互。

> **注意**
> 
> 关于面向对象设计已经有很多著述。我建议在开始大型面向对象项目之前进一步研究相关内容，以避免不必要的陷阱。

## 小结

面向对象编程涉及将数据和功能分组到由类定义的对象中。特殊方法让你可以定义能与 Python 运算符和类一起工作的类，这些类实现了容器行为。类可以从其他类继承定义。

## 问题

1. 在类定义中，变量`self`代表什么？
2. `__init__()`特殊方法何时被调用？
3. 给定以下类定义：
4. 以下代码的输出是什么？

[点击此处查看代码图片](link)

```python
class Confused():
    def __init__(self, n):
        self.n = n
    def __add__(self, other):
        return self.n - other
```

以下代码的结果会是什么？

```python
c = Confused(12)
c + 12
```

```python
class A():
    def say_hello(self):
        print('Hello from A')

    def say_goodbye(self):
        print('Goodbye from A')

class B(A):
    def say_goodbye(self):
        print('Goodbye from B')

b = B()
b.say_hello()
b.say_goodbye()
```

# 15

## 其他主题

> 程序最重要的属性是它是否实现了用户的意图。

C.A.R. Hoare

## 本章内容

- 列表排序
- 读写文件
- `datetime`对象
- 正则表达式

本章介绍一些 Python 标准库的组件，它们是数据科学和通用 Python 编程的强大工具。首先介绍排序数据的各种方法，然后使用上下文管理器来读写文件。接下来，本章探讨如何使用`datetime`对象表示时间。最后，本章介绍使用强大的正则表达式库搜索文本。对这些主题至少有一个高层次的理解很重要，因为它们在生产编程中都被大量使用。本章应该让你对这些主题有足够的熟悉度，以便在需要时能够理解它们。

## 排序

一些 Python 数据结构，如列表、NumPy 数组和 Pandas DataFrame，具有内置的排序功能。你可以直接使用这些数据结构，或者使用自定义的排序函数。

### 列表

对于 Python 列表，你可以使用内置的`sort()`方法，该方法就地排序列表。例如，假设你定义了一个表示鲸鱼的字符串列表：

[点击此处查看代码图片](link)

```python
whales = [ 'Blue', 'Killer', 'Sperm', 'Humpback', 'Beluga',
'Bowhead' ]
```

如果你现在使用该列表的`sort()`方法，如下所示：

```python
whales.sort()
```

你会看到列表现在按字母顺序排序：

[点击此处查看代码图片](link)

```python
whales
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

该方法不返回列表的副本。如果你捕获返回值，你会看到它是`None`：

[点击此处查看代码图片](link)

```python
return_value = whales.sort()
print(return_value)
None
```

如果你想创建一个排序后的列表副本，可以使用 Python 内置的`sorted()`函数，该函数返回一个排序后的列表：

[点击此处查看代码图片](link)

```python
sorted(whales)
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

你可以在任何可迭代对象上使用`sorted()`，包括列表、字符串、集合、元组和字典。无论可迭代类型如何，该函数都返回一个排序后的列表。如果你在字符串上调用它，它会返回该字符串字符的排序列表：

[点击此处查看代码图片](link)

```python
sorted("Moby Dick")
[' ', 'D', 'M', 'b', 'c', 'i', 'k', 'o', 'y']
```

`list.sort()`方法和`sorted()`函数都接受一个可选的`reverse`参数，默认为`False`：

[点击此处查看代码图片](link)

```python
sorted(whales, reverse=True)
['Sperm', 'Killer', 'Humpback', 'Bowhead', 'Blue', 'Beluga']
```

`list.sort()`和`sorted()`还接受一个可选的`key`参数，用于定义排序的方式。例如，要按字符串长度对鲸鱼列表进行排序，你可以定义一个返回字符串长度的 lambda 函数，并将其作为 key 传递：

[点击此处查看代码图片](link)

```python
sorted(whales, key=lambda x: len(x))
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

你也可以定义更复杂的`key`函数。下面的示例展示了如何定义一个函数，该函数返回字符串的长度，但如果该字符串是`'Beluga'`，则返回`1`。这意味着只要其他字符串的长度大于`1`，`key`函数就会按字符串长度排序列表，除了`'Beluga'`会被放在第一位：

[点击此处查看代码图片](link)

```python
def beluga_first(item):
    if item == 'Beluga':
        return 1
    return len(item)

sorted(whales, key=beluga_first)
['Beluga', 'Blue', 'Sperm', 'Killer', 'Bowhead', 'Humpback']
```

你也可以对自定义类使用`sorted()`。[清单 15.1](...)定义了`Food`类，并实例化了四个实例。然后使用属性`rating`作为排序键对这些实例进行排序。

### 清单 15.1 使用 Lambda 排序对象

[点击此处查看代码图片](javascript:void(0))

```python
class Food():
    def __init__(self, rating, name):
        self.rating = rating
        self.name = name

    def __repr__(self):
        return f'Food({self.rating}, {self.name})'

foods = [Food(3, 'Banana'),
         Food(9, 'Orange'),
         Food(2, 'Tomato'),
         Food(1, 'Olive')]

foods
[Food(3, Banana), Food(9, Orange), Food(2, Tomato), Food(1, Olive)]

sorted(foods, key=lambda x: x.rating)
[Food(1, Olive), Food(2, Tomato), Food(3, Banana), Food(9, Orange)]
```

如果你在字典上调用`sorted()`，它会返回字典键名的排序列表。从 Python 3.7 开始（参见 [https://docs.python.org/3/whatsnew/3.7.html](https://docs.python.org/3/whatsnew/3.7.html)），字典键按照它们插入字典的顺序出现。[清单 15.2](#) 根据 [https://www.whalefacts.org/how-big-are-whales/](https://www.whalefacts.org/how-big-are-whales/) 的数据创建了一个鲸鱼重量的字典。它打印字典键以证明它们保留了插入时的顺序。然后使用`sorted()`获取按字母数字排序的键名列表，并按顺序打印鲸鱼名称和重量。

### 清单 15.2 排序字典键

[点击此处查看代码图片](javascript:void(0))

```python
weights = {'Blue': 300000,
           'Killer': 12000,
           'Sperm': 100000,
```

```
'Humpback': 78000,
'Beluga': 3500,
'Bowhead': 200000 }
```

```
for key in weights:
    print(key)
Blue
Killer
Sperm
Humpback
Beluga
Bowhead
```

```
sorted(weights)
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

```
for key in sorted(weights):
    print(f'{key} {weights[key]}')
Beluga 3500
Blue 300000
Bowhead 200000
Humpback 78000
Killer 12000
Sperm 100000
```

Pandas DataFrames 有一个排序方法 `.sort_values()`，它接受一个可排序的列名列表（参见清单 15.3）。

## 清单 15.3 对 Pandas DataFrame 进行排序

[Click here to view code image]

```
import pandas as pd
data = {'first': ['Dan', 'Barb', 'Bob'],
        'last': ['Huerando', 'Pousin', 'Smith'],
        'score': [0, 143, 99]}

df = pd.DataFrame(data)
df
```

| | first | last | score |
|---|-------|--------|-------|
| 0 | Dan | Huerando | 0 |
| 1 | Barb | Pousin | 143 |
| 2 | Bob | Smith | 99 |

```
df.sort_values(by=['last','first'])
```

| | first | last | score |
|---|--------|--------|-------|
| 0 | Barb | Pousin | 143 |
| 1 | Bob | Smith | 99 |
| 2 | Dan | Huerando | 0 |

## 读写文件

你已经看到 Pandas 可以直接将各种文件读入 DataFrame。有时，你希望在不使用 Pandas 的情况下读写文件数据。Python 有一个内置函数 `open()`，给定一个路径，它会返回一个打开的文件对象。下面的示例展示了如何从我主目录中打开一个配置文件（当然，你也可以用同样的方式使用任何文件路径）：

[Click here to view code image](link)

```
read_me = open('/Users/kbehrman/.vimrc')
read_me
<_io.TextIOWrapper name='/Users/kbehrman/.vimrc' mode='r' encoding='UTF-8'>
```

你可以使用 `.readline()` 方法从文件对象中读取单行：

[Click here to view code image](link)

```
read_me.readline()
'set nocompatible\n'
```

文件对象会跟踪你在文件中的位置。每次后续调用 `.readline()` 时，下一行将作为字符串返回：

[Click here to view code image](link)

```
read_me.readline()
'filetype off\n'
```

完成后关闭与文件的连接很重要，否则可能会干扰再次打开该文件的能力。你可以使用 `close()` 函数来关闭：

```
read_me.close()
```

## 上下文管理器

使用上下文管理器复合语句是一种自动关闭文件的方法。这种类型的语句以关键字 `with` 开头，并在退出其局部状态时关闭文件。下面的示例使用上下文管理器打开文件，并使用 `readlines()` 方法读取：

[Click here to view code image](link)

```
with open('/Users/kbehrman/.vimrc') as open_file:
    data = open_file.readlines()
```

```
data[0]
'set nocompatible\n'
```

文件内容作为字符串列表读取，并赋值给名为 data 的变量，然后退出上下文，文件对象自动关闭。

打开文件时，文件对象默认准备好以文本形式读取。你可以指定其他状态，例如读取二进制（`'rb'`）、写入（`'w'`）和写入二进制（`'wb'`）。下面的示例使用 `'w'` 参数写入新文件：

[Click here to view code image](link)

```
text = 'My intriguing story'
```

```
with open('/Users/kbehrman/my_new_file.txt', 'w') as open_file:
    open_file.write(text)
```

你可以通过以下方式检查文件确实已创建：

[Click here to view code image](link)

```
!ls /Users/kbehrman
Applications	Downloads	Movies	Public
Desktop	Google Drive	Music	my_new_file.txt
Documents	Library	Pictures	sample.json
```

JSON 是一种常见的数据传输和存储格式。Python 标准库包含一个用于与 JSON 相互转换的模块。该模块可以在 JSON 字符串和 Python 类型之间进行转换。本示例展示了如何打开和读取 JSON 文件：

[Click here to view code image](link)

```
import json

with open('/Users/kbehrman/sample.json') as open_file:
    data = json.load(open_file)
```

## datetime 对象

建模随时间变化的值的数据称为*时间序列数据*，常用于解决数据科学问题。为了使用这类数据，你需要一种表示时间的方式。一种常见方式是使用字符串。如果你需要更多功能，例如轻松进行加减运算或轻松提取年、月、日的值，你需要更复杂的工具。`Datetime` 库提供了多种建模时间的方式，以及用于时间值操作的有用功能。`datetime.datetime()` 类表示精确到微秒的时间点。[清单 15.4](link) 演示了如何创建 `datetime` 对象并访问其部分值。

## 清单 15.4 datetime 属性

[Click here to view code image](link)

```
from datetime import datetime

dt = datetime(2022, 10, 1, 13, 59, 33, 10000)
dt
datetime.datetime(2022, 10, 1, 13, 59, 33, 10000)

dt.year
2022

dt.month
10
```

```
dt.day
1
```

```
dt.hour
13
```

```
dt.minute
59
```

```
dt.second
33
```

```
dt.microsecond
10000
```

你可以使用 `datetime.now()` 函数获取当前时间的对象：

[Click here to view code image](about:blank)

```
datetime.now()
datetime.datetime(2021, 3, 7, 13, 25, 22, 984991)
```

你可以使用 `datetime.strptime()` 和 `datetime.strftime()` 函数将字符串转换为 `datetime` 对象，以及将 `datetime` 对象转换为字符串。这两个函数都依赖定义字符串如何处理格式代码。这些格式代码在 Python 文档中有定义，网址为 https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior。

[清单 15.5](about:blank) 使用格式代码 `%Y` 表示四位年份，`%m` 表示两位月份，`%d` 表示两位日期，从字符串创建 `datetime`。然后可以使用表示两位年份的 `%y` 创建新的字符串版本。

## 清单 15.5 `datetime` 对象与字符串的相互转换

[Click here to view code image](about:blank)

```
dt = datetime.strptime('1968-06-20', '%Y-%m-%d')
dt
datetime.datetime(1968, 6, 20, 0, 0)
```

```
dt.strftime('%m/%d/%y')
'06/20/68'
```

你可以使用 `datetime.timedelta` 类相对于现有的 `datetime` 创建新的 `datetime`：

[Click here to view code image](link)

```
from datetime import timedelta
delta = timedelta(days=3)

```

```
dt - delta
datetime.datetime(1968, 6, 17, 0, 0)
```

Python 3.9 引入了一个名为 `zoneinfo` 的新包，用于设置时区。使用这个包，可以轻松设置 `datetime` 的时区：

[Click here to view code image](link)

```
from zoneinfo import ZoneInfo

dt = datetime(2032, 10, 14, 23, tzinfo=ZoneInfo("America/Jujuy"))
dt.tzname()
'-03'
```

> **注意**
> 截至本书撰写时，Colab 仍在运行 Python 3.7，因此你可能还无法使用 `zoneinfo`。

`datetime` 库还包含一个 `datetime.date` 类：

[Click here to view code image](link)

```
from datetime import date

date.today()
datetime.date(2021, 3, 7)
```

这个类与 `datetime.datetime` 类似，但只跟踪日期，不跟踪一天中的时间。

## 正则表达式

本章介绍的最后一个包是正则表达式库 `re`。正则表达式（regex）提供了一种用于在文本中搜索的复杂语言。你可以将搜索模式定义为字符串，然后使用它在目标文本中搜索。在最简单的层面上，搜索模式可以正是你要匹配的文本。下面的示例定义了包含船长及其电子邮件地址的文本。然后使用 `re.match()` 函数搜索此文本，该函数返回一个 `match` 对象：

[Click here to view code image](about:blank)

```
captains = '''Ahab: ahab@pequod.com
            Peleg: peleg@pequod.com
            Ishmael: ishmael@pequod.com
            Herman: herman@acushnet.io
            Pollard: pollard@essex.me'''
```

```
import re
re.match("Ahab:", captains)
<re.Match object; span=(0, 5), match='Ahab:'>
```

你可以将此匹配结果与 `if` 语句一起使用，只有当文本匹配时，其代码块才会执行。

[Click here to view code image](about:blank)

```
if re.match("Ahab:", captains):
    print("We found Ahab")
We found Ahab
```

`re.match()` 函数从字符串开头进行匹配。如果你尝试匹配源字符串中较后的子字符串，它将不会匹配：

[Click here to view code image](about:blank)

```
if re.match("Peleg", captains):
    print("We found Peleg")
else:
    print("No Peleg found!")
No Peleg found!
```

如果你想匹配文本中包含的任意子字符串，可以使用 `re.search()` 函数：

[Click here to view code image](link)

```
re.search("Peleg", captains)
<re.Match object; span=(22, 27), match='Peleg'>
```

## 字符集

字符集提供了一种定义更通用匹配的语法。字符集的语法是将一组字符放在方括号中。要搜索 0 或 1 的首次出现，可以使用以下字符集：

```
"[01]"
```

要搜索元音字母后跟标点符号的首次出现，可以使用以下字符集：

```
"[aeiou][!,?.;]"
```

你可以在字符集中使用连字符来指示字符范围。对于任意数字，使用语法 `[0-9]`；对于任意大写字母，使用 `[A-Z]`；对于任意小写字母，使用 `[a-z]`。你可以在字符集后添加 `+` 来匹配一个或多个实例。你可以在字符集后添加花括号中的数字，以匹配连续出现的精确次数。[Listing 15.5](link) 演示了字符集的使用。

Listing 15.6 字符集

[Click here to view code image](link)

```
re.search("[A-Z][a-z]", captains)
<re.Match object; span=(0, 2), match='Ah'>
```

```
re.search("[A-Za-z]+", captains)
<re.Match object; span=(0, 4), match='Ahab'>
```

```
re.search("[A-Za-z]{7}", captains)
<re.Match object; span=(46, 53), match='Ishmael'>
```

```
re.search("[a-z]+\@[a-z]+\. [a-z]+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

## 字符类

字符类是预定义的字符组，用于更方便地进行匹配。你可以在 `re` 文档中查看完整的字符类列表（参见 https://docs.python.org/3/library/re.html）。一些常用的字符类包括：`\d` 表示数字字符，`\s` 表示空白字符，`\w` 表示单词字符。单词字符通常匹配单词中常用的任何字符，以及数字和下划线。

要搜索由单词字符包围的数字的首次出现，可以使用 `"\w\d\w"`：

[Click here to view code image](https://example.com)

```
re.search("\w\d\w", "His panic over Y2K was overwhelming.")
<re.Match object; span=(15, 18), match='Y2K'>
```

你可以使用 `+` 或花括号来指示字符类的多个连续出现，这与字符集的使用方式相同：

[Click here to view code image](https://example.com)

```
re.search("\w+\@\w+\. \w+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

## 分组

如果将正则表达式模式的部分用括号括起来，它们就成为一个分组。你可以使用 `group()` 方法在匹配对象上访问分组。分组是有编号的，其中第 0 组是整个匹配：

[Click here to view code image](https://example.com)

```
m = re.search("(\w+)\@(\w+)\. (\w+)", captains)
```

```
python
print(f'Group  0 is {m.group(0)}')
Group  0 is ahab@pequod.com

print(f'Group  1 is {m.group(1)}')
Group  1 is ahab

print(f'Group  2 is {m.group(2)}')
Group  2 is pequod

print(f'Group  3 is {m.group(3)}')
Group  3 is com
```

### 命名分组

使用名称而不是数字来引用分组通常很有用。定义命名分组的语法如下：

```

(?P<GROUP_NAME>PATTERN)
```

然后你可以使用分组名称而不是编号来获取分组：

[Click here to view code image](link)

```
python
m = re.search("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)",
captains)

print(f'''
Email address: {m.group()}
Name:  {m.group("name")}
Secondary level domain: {m.group("SLD")}
Top level Domain: {m.group("TLD")}''')
Email address: ahab@pequod.com
Name:  ahab
Secondary level domain: pequod
Top level Domain: com
```

### 查找所有

到目前为止，你只能找到首次出现的匹配。你可以使用 `re.findall()` 函数来匹配所有出现。该函数将每个匹配作为字符串返回：

[Click here to view code image](link)

```
re.findall("\w+\@\w+\.\w+", captains)
['ahab@pequod.com',
 'peleg@pequod.com',
 'ishmael@pequod.com',
 'herman@acushnet.io',
 'pollard@essex.me']
```

如果定义了分组，`re.findall()` 将每个匹配作为字符串元组返回，每个字符串开始于一个分组的匹配：

[Click here to view code image](link)

```
re.findall("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]
```

### 查找迭代器

如果你要在大型文本中搜索所有匹配，可以使用 `re.finditer()`。该函数返回一个迭代器，每次迭代返回下一个匹配：

[Click here to view code image](link)

```
iterator = re.finditer("\w+\@\w+\.\w+", captains)
```

```
print(f"An {type(iterator)} object is returned by finditer" )
An <class 'callable_iterator'> object is returned by finditer
```

```
m = next(iterator)
f"""The first match, {m.group()} is processed
without processing the rest of the text"""
'The first match, ahab@pequod.com is processed
without processing the rest of the text'
```

## 替换

你可以使用正则表达式进行替换，而不仅仅是匹配。`re.sub()` 函数接受匹配模式、替换字符串和源文本：

[Click here to view code image](code_image)

```
re.sub("\d", "#", "Your secret pin is 12345")
      'Your secret pin is #####'
```

## 使用命名分组进行替换

你可以在替换字符串中使用以下语法引用命名分组：

```
\g<GROUP_NAME>
```

要反转 captains 文本中的电子邮件地址，可以按如下方式使用替换：

[Click here to view code image](code_image)

```
new_text = re.sub("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)",
        "\g<TLD>.\g<SLD>.\g<name>", captains)
```

```
print(new_text)
Ahab: com.pequod.ahab
Peleg: com.pequod.peleg
Ishmael: com.pequod.ishmael
Herman: io.acushnet.herman
Pollard: me.essex.pollard
```

## 编译正则表达式

编译正则表达式模式需要一定的开销。如果你多次使用同一个正则表达式，将其编译一次会更高效。你可以使用 `re.compile()` 函数来实现，该函数基于匹配模式返回一个编译后的正则表达式对象：

[Click here to view code image](link)

```
regex = re.compile("\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)")
regex
re.compile(r'\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)', re.UNICODE)
```

该对象具有映射到许多 `re` 函数的方法，例如 `match()`、`search()`、`findall()`、`finditer()` 和 `sub()`，如 [Listing 15.7](#) 所示。

### Listing 15.7 编译后的正则表达式

[Click here to view code image](link)

```
regex.match(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>

regex.search(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>

regex.findall(captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]

new_text = regex.sub("Ahoy \g<name>!", captains)
print(new_text)
Ahoy ahab!
Ahoy peleg!
Ahoy ishmael!
Ahoy herman!
Ahoy pollard!
```

## 小结

本章介绍了数据排序、文件对象、`Datetime` 库和 `re` 库。对这些主题至少有基本的了解对任何 Python 开发者都很重要。你可以使用 `sorted()` 函数或对象的 `sort()` 方法（如列表对象附带的方法）进行排序。你可以使用 `open()` 函数打开文件，文件打开后，可以从中读取或向其写入。`Datetime` 库用于建模时间，在处理时间序列数据时特别有用。最后，你可以使用 `re` 库来定义复杂的文本搜索。

## 问题

- 1. 在以下示例中，`sorted_names` 的最终值是什么？

   [Click here to view code image](code_image_1)

   ```
   python
   names = ['Rolly', 'Polly', 'Molly']
   sorted_names = names.sort()
   ```

- 2. 如何将列表 `nums = [0, 4, 3, 2, 5]` 按降序排序？

- 3. 上下文管理器处理文件对象的哪些特定清理工作？

- 4. 如何从以下变量创建 `datetime` 对象：

   [Click here to view code image](code_image_2)

   ```
   python
   year = 2022
   month = 10
   day = 14
   hour = 12
   minute = 59
   second = 11
   microsecond = 100
   ```

- 5. 在正则表达式模式中，`\d` 代表什么？

## 各章习题答案

各章末尾习题的答案列于此处。

## 第1章

- 1. Jupyter notebooks。
- 2. 文本和代码。
- 3. 使用左侧导航栏"文件"（Files）部分中的"挂载云端硬盘"（Mount Drive）按钮。
- 4. Google Colab 中的 Python。

## 第2章

- 1. `int`
- 2. 它们将正常执行。
- 3. `raise LastParamError`
- 4. `print("Hello")`
- 5. `2**3`

## 第3章

- 1. `'a' in my_list`
- 2. `my_string.count('b')`
- 3. `my_list.append('a')`
- 4. 是
- 5. `range(3, 14)`

## 第4章

- 1. `dict(name='Smuah', height=62)`

或

`{'name':'Smuah', 'height':62}`

或

```
dict([['name','Smuah'],['height',62]])
```

- 2. `student['gpa'] = 4.0`
- 3. `data.get('settings')`
- 4. 可变对象的数据可以被更改；不可变对象的数据在创建后无法更改。
- 5. `set("lost and lost again")`

## 第5章

- 1. `Biya []`
- 2. Hiya Henry
- 3. python

```
for x in range(9):
    if x not in (3, 5, 7):
        print(x)
```

## 第6章

- 1. `'after-nighttime'`
- 2. `'before-nighttime'`
- 3. 一个错误。
- 4. `@standard_logging`
- 5. a
   b
   1

## 第7章

- 1. NumPy 数组只包含一种数据类型。

NumPy 数组执行逐元素运算。

NumPy 数组具有矩阵数学方法。

- 2. `array([[1, 3],
          [2, 9]])`
- 3. `array([[0, 1, 0],
          [4, 2, 9]])`
- 4. `5, 2, 3`
- 5. `poly1d((6,2,5,1,-10))`

## 第8章

- 1. `stats.norm(loc=15)`
- 2. `nrm.rvs(25)`
- 3. `scipy.special`
- 4. `std()`

## 第9章

- 1.

```
df = pd.DataFrame({'Sample Size(mg)':[ 0.24, 2.34, 0.0234 ],
                    '%P':                      [40, 34, 12 ],
                    '%Q':                      [60, 66, 88 ]})
```

或

```
df = pd.DataFrame([[ 0.24, 40, 60 ],
                   [ 2.34, 34, 66],
                   [0.0234, 12, 88 ]],
                   columns=[ 'Sample Size(mg) ', '%P', '%Q'
])
```

- 2.

```
df['Total Q'] = df['%Q']/df['Sample Size(mg)']
```

或

```
df['Total Q'] = df.loc[:,'%Q']/df.loc[:,'Sample Size(mgsubs/mg)']
```

或

```
df['Total Q'] = df.iloc[:,2]/df.iloc[:,0]
```

- 3. df.loc[:, ['%P', '%Q']] / 100

## 第10章

- 1. plt.plot(data['X'], data['Y']
- 2. plt.plot(data['X'], data['Y'])
- 3.

```
python
fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot(data['X'], data['Y'])
ax2.plot(data['X'], data['Y1'])
fig.show()
```

或

```
python
fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot('X','Y', data=data)
ax2.plot('X','Y1', data=data)
fig.show()
```

## 第11章

- 1. 转换数据。
- 2. 为了避免过拟合。
- 3. 测试模型的准确性。

## 第12章

- 1.

```
python
gutenberg.words('austen-emma.txt')
gutenberg.sents('austen-emma.txt')
gutenberg.paras('austen-emma.txt')
```

- 2.

```
python
alice = gutenberg.words('carroll-alice.txt')
alice['Alice']
```

- 3.

```
python
alice = gutenberg.words('carroll-alice.txt')
alice_r = []
for word in alice_w:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            alice_r.append(word)
alice_dist = nltk.FreqDist(alice_r)
alice_dist.tabulate(10)
```

- 4.

```
python
alice = Text(gutenberg.words('carroll-alice.txt'))
alice.similar('rabbit')
```

- 5.

```
python
nltk.download('names')
names = nltk.corpus.names
all_names = names.words('male.txt')
all_names.extend( names.words('female.txt') )
hamlet_w = gutenberg.words('shakespeare-hamlet.txt')
hamlet_names = []
for word in hamlet_w:
    if word in all_names:
        hamlet_names.append(word)

hamlet_dist = nltk.FreqDist(hamlet_names)
hamlet_dist.most_common(5)
```

## 第13章

- 1. 4
   4
- 2.

```
python
list(map(lambda x: f'{x}'*2, 'omni'))
```

或

```
list(map(lambda x: f'{x}{x}', 'omni'))
```

- 3. `sum([x for x in range(100, 2)])`
- 4. `(x**2 for x in range(1000))`
- 5.

```
def fib():
    f0 = 0
    f1 = 1
    while True:
        yield f0
        f0, f1 = f1, f0 + f1
```

## 第14章

- 1. 类的当前实例。
- 2. 当对象被实例化时。
- 3. `0`
- 4. `Hello from A`

`Goodbye from B`

## 第15章

- 1. `None`
- 2. `nums.sort(reverse=True)`
- 3. 关闭文件对象。
- 4. `datetime(year, month, day, hour, minute, second, microsecond)`
- 5. 一个数字。

# 索引

## A

- 匿名函数, 80
- Anscombe, F., 135
- apply() 方法, 132–133
- 数组
  - 创建, 86–88
    - 一维, 87
    - 二维, 88
    - 使用 reshape 方法, 88–89
  - 切片, 89–90
  - 二维, 88
    - 索引和切片, 90
  - 视图, 94
    - 更改其中的值, 94
- assert 语句, 16–17
- 赋值语句, 17
- 属性, 22
- 坐标轴, 136, 143–144

## B

- 二项分布, 105–107
- Bokeh, 149–150
- 布尔运算符, 14, 58–59, 125
  - DataFrame 和, 126–127
- 括号语法, 121–122
- break 语句, 64
- break 语句, 19
- 广播, 98–99
  - 扩展维度, 99–100
- 内置类型, 14

## C

- 单元格, 4–5
- 字符类, 209
- 字符集, 208–209
- 类, 22, 188–189
  - datetime.date, 207
  - 继承, 196–199
  - 变量, 190–191
- 分类器类, 166
- 代码块, 56, 63–64
- collocations() 方法, 165
- 列
  - 创建, 128
  - 更新, 129
- 比较运算符, 57–58, 93–94
- 编译正则表达式, 211–212
- 复合语句, 55
  - if, 59–62
  - 结构, 56
- concordance() 方法, 165
- 构造函数
  - dict(), 38
  - list(), 29
  - tuple(), 29
- 上下文管理器, 205
- continue 语句, 19
- 连续分布, 108
  - 指数分布, 110
  - 正态分布, 108–110
  - 均匀分布, 110–111
- 控制语句, 56, 68
- 副本, 更改其中的值, 95
- 语料库读取器, 160
  - 加载文本, 160–161
  - 分词器, 161
- 语料库, 下载, 166–167

## D

- DataFrame, 113
  - 访问数据, 120–121
  - apply() 方法, 132–133
  - 布尔运算符, 126–127
  - 括号语法, 121–122
  - 列
    - 创建, 128
    - 更新, 129
  - 创建, 114
    - 从字典, 114–115
    - 从文件, 116
    - 从列表的列表, 115–116
  - 数据操作, 129–131
  - describe 方法, 118
    - exclude 参数, 120
    - include 关键字, 119–120
    - percentiles 参数, 118–119
  - head 方法, 117
  - 与之交互, 117
  - 交互式显示, 133
  - 操作, 127–128, 129
  - 掩码和过滤, 125–126
  - 方法, 128
  - 优化访问
    - 按索引, 124
    - 按标签, 123–124
  - replace 方法, 131–132
  - 排序, 204
  - tail 方法, 118
- datetime 对象, 207
  - 创建, 206
  - 设置时区, 207
  - 将字符串转换为, 207
- 装饰器, 76–77, 79
  - 语法, 79–80
- del() 函数, 40
- delete 语句, 18
- describe 方法, 118
  - exclude 参数, 120
  - include 关键字, 119–120
  - percentiles 参数, 118–119
- dict() 构造函数, 38
- dict_key 视图, 41–42
- 字典, 37–39
  - 检查键, 43
  - 创建, 38
  - 从中创建 DataFrame, 114–115
  - get 方法, 43–44
  - hash() 方法, 45
  - 键/值对
    - 添加, 39
    - 更新, 39
  - 删除项, 39–40
  - 有效键类型, 44–45
- 字典推导式, 181
- 字典视图, 40–42
  - dict_key, 41–42
  - key_item, 42
- difference() 方法, 51
- 离散分布, 105
  - 二项分布, 105–107
  - 泊松分布, 107–108
- 不相交集合, 48
- dispersion_plot() 方法, 165–166

- docstrings, 68–69
- 点号表示法, 22
- 下载, 语料库, 166–167

## E

- elif 语句, 62
- else 语句, 61
- 相等运算符, 56–57, 125
- 估计器, 156
- 异常, 18–19
- 指数分布, 110
- 表达式, 16
  - 生成器, 182–183
- extend 方法, 31

## F

- 图形, 136
- fileids() 方法, 160
- 文件
  - 从文件创建 DataFrame, 116
  - Google Colab, 9–10
  - 打开, 205
  - 读写, 204–205
- filter() 函数, 179
  - 用列表推导式替换, 180
- 过滤, DataFrame, 125–126
- find 迭代器, 211
- findall() 方法, 165
- 扁平化嵌套列表, 167
- for 循环, 63–64
- FreqDist 类
  - 内置 plot 方法, 164
  - 方法, 164
- 频率分布, 161–162
  - 过滤停用词, 163–164
  - 去除标点符号, 162–163
- frozensets, 53
- f-字符串, 34
- 函数式编程, 173, 174–175
  - 修改可变数据, 176–177
  - 字典推导式, 181
  - filter() 函数, 179
  - 生成器, 182
    - 表达式, 182–183
    - 函数, 183–184
  - lambda 函数, 179
  - 列表推导式, 179
    - 条件语句, 181
    - 多变量, 181
    - 替换 map() 和 filter(), 180
    - 语法, 179–180
  - map() 函数, 177–178
  - operator 模块, 179
  - reduce() 函数, 178, 179
  - 作用域, 173–174
    - 继承, 174
    - 外部, 175–176
    - 状态, 174

## G

- **函数**, 15, 67
  - 匿名, 80
  - 控制语句, 68
  - datetime.now(), 206
  - 装饰器, 76–77, 79
    - 语法, 79–80
  - del(), 40
  - 文档字符串, 68–69
  - 生成器, 183–184
  - 辅助, 33–34
  - lambda, 179
  - len, 27
  - max, 28
  - min, 28
  - 嵌套, 77
  - 嵌套包装, 78–79
  - open(), 204–205
  - 作为参数, 78
  - 参数, 69–70
    - 默认值, 71–72
    - 关键字赋值, 70–71
    - 关键字通配符, 74–75
    - 可变默认值, 72–73
    - 位置通配符, 74
    - 仅位置, 73
  - re.compile(), 211
  - re.findall(), 210
  - re.finditer(), 211
  - re.match(), 207–208
  - re.search(), 208
  - return 语句, 75
  - reversed, 41
  - 作用域, 75–76
  - sorted(), 202–204
  - 包装, 77–78

**future 语句**, 20

## G

- **生成器, 182**
  - 表达式, 182–183
  - 函数, 183–184

**get 方法, 43–44**

**global 语句, 20**

**Google Colab, 5–6**
- 代码单元格, 9
- 代码片段, 11
- 现有集合, 11
- 文件, 9–10
- 标题, 7–8
- LaTeX, 8–9
- 笔记本, 管理, 10
- shell 命令, 11–12
- 系统别名, 11–12
- 文本单元格, 6–8

**分组, 209–210**
- 命名, 210

## H

- **hash() 方法, 45**
- **head 方法, 117**
- **辅助函数, 33–34**
- **高级编程语言, 15**

## I

- **if 语句, 59–62**
- **不可变对象, 44–45**
- **import 语句, 19–20**
- **index 方法, 28**
- **索引, 26**
  - 数组, 89–90
  - DataFrame, 124
- **不等运算符, 56–57**
- **继承, 196–199**
- **继承作用域, 174**
- **安装, NumPy, 86**
- **实例, 188**
- **与 DataFrame 数据交互, 117**
- **查询, 27–28**
- **交集, 51**
- 整数, **14**
  - numerator 属性, 22
- **issuperset()** 方法, **50**
- **items()** 方法, **40**

## J-K

- **JSON** 文件, 打开和读取, **205**
- **Jupyter** 笔记本, **4–5**
- **Keras**, **153**
- **key_item** 视图, **42**
- **keys()** 方法, **40**
- **键/值对**, **37**
  - 添加, 39
  - 更新, 39

## L

- **标签**, **DataFrame** 访问, **123–124**
- **lambda** 函数, **80**, **179**
- **LaTeX**, **8–9**
- **len** 函数, **27**
- **库**. *另见* **NumPy**; **SciPy**
  - 机器学习, 153–154
  - SciPy, 103
  - 第三方, 85
  - 可视化, matplotlib, 135–136
- **列表推导式**, **179**
  - 条件语句, 181
  - 多变量, 181
  - 替换 map() 和 filter(), 180
  - 语法, 179–180

**list() 构造函数, 29**

**列表, 29**
- 添加和删除项, 30–31
- 创建, 29–30
- 从列表创建 DataFrame, 115–116
- 扁平化, 167
- 嵌套, 31
- 排序, 32, 201–204
- 解包, 31–32

**循环**
- break 语句, 64
- for, 63–64
- while, 62–63

**低级编程语言, 15**

## M

**机器学习, 153.** *另见* **Scikit-learn**
- 过拟合, 155
- 分割测试和训练数据, 155–156
- 监督学习与无监督学习, 154
- 转换, 154–155

**魔术函数, 12**

**操作 DataFrame, 127–128, 129**

**map() 函数, 177–178**
- 用列表推导式替换, 180

**Markdown, 6**

**数学运算, 21–22**

**数学运算符方法, 195–196**

**matplotlib, 135–136**
- 颜色, 139
- 创建多轴, 143–144
- 标注数据, 140–141
- 线型, 138
- 标记类型, 137–138
- 面向对象风格, 143
- 绘制多组数据, 141–143
- 样式设置, 137, 139–140

**矩阵运算, 96–97**

**max 函数, 28**

**方法, 188–190**
- to_bytes(), 187–188
- apply(), 132–133
- 数组, 95–96
- collocations(), 165
- concordance(), 165
- count, 28
- DataFrame, 128
- describe, 118
  - exclude 参数, 120
  - include 关键字, 119–120
  - percentiles 参数, 118–119
- difference(), 51
- disjoint(), 48
- dispersion_plot(), 165–166
- extend, 31
- fileids(), 160
- findall(), 165
- get, 43–44
- hash(), 45
- head, 117
- index, 28
- 继承, 196–199
- intersection(), 51
- issuperset(), 50
- items(), 40
- keys(), 40
- 数学运算符, 195–196
- min(), 125
- pop, 30
- 私有, 190
- 公有, 190
- replace, 131–132
- 表示, 192
- reverse, 32
- 富比较, 192–195
- similar(), 165
- sort, 32
- sort(), 201–202
- 特殊, 191
- subset(), 49
- symmetric_difference(), 51
- tail, 118
- union(), 50
- values(), 40

**min 函数, 28**

**min() 方法, 125**

**MinMaxScaler 转换器, 154–155**

**多条语句, 16**

**可变对象, 44, 176–177**

## N

**命名分组, 210**
- 替换, 211

**自然语言处理, 159**

***Natural Language Processing with Python*, 169**

**嵌套函数, 77**

**嵌套列表, 31**

**嵌套包装函数, 78–79**

**NLTK (Natural Language Toolkit), 159**
- 分类器类, 166
  - 定义特征, 168
  - 下载语料库, 166–167
  - 扁平化嵌套列表, 167
  - 标注数据, 167
  - 训练和测试, 168–169
- 语料库读取器, 160
  - 加载文本, 160–161
  - 分词器, 161
- fileids() 方法, 160
- FreqDist 类
  - 内置 plot 方法, 164
  - 方法, 164
- 频率分布, 161–162
  - 过滤停用词, 163–164
  - 去除标点符号, 162–163
- 示例文本, 159–160
- Text 类, 165
  - collocations() 方法, 165
  - concordance() 方法, 165
  - dispersion_plot() 方法, 165–166
  - findall() 方法, 165
  - similar() 方法, 165

- **NoneType**, 15
- **nonlocal 语句**, 20
- **正态分布**, 108–110
- **笔记本**, 4–5
  - Google Colab, 5–6
  - Jupyter, 4–5
  - 管理, 10
- **数值**, 14
- **NumPy**. *另见* 数组; SciPy
  - 创建数组, 86–87
  - 安装和导入, 86
  - 多项式, 100–101

## O

- **面向对象编程, 187**
  - 类, 188–189
    - 变量, 190–191
  - 继承, 196–199
  - 实例, 188
  - 方法, 188–190
    - 数学运算符, 195–196
    - 表示, 192
    - 富比较, 192–195
    - 特殊, 191
  - 对象, 187–188
  - 私有方法, 190
- **对象, 22, 187–188**
  - datetime 对象, 创建, 206
  - 求值, 59
  - 不可变, 44–45
  - 可变, 44, 176–177
  - range, 34–35
- **一维数组, 87**
- **open() 函数, 204–205**
- **in 运算符, 26, 40**
- **or 运算符, 59**
- **运算符, 21–22**
  - 布尔, 58–59
  - 布尔运算符, 126–127
  - 比较, 57–58, 93–94

- 相等/不等，56–57，125
- in，40
- 数学，28–29
- or，59
- 海象，60

**过拟合**，155

## P

**包，zoneinfo**，207

**Pandas DataFrame。** *参见* **DataFrame**

**参数**

- 默认值，71–72
- 函数作为，78
- 关键字赋值，70–71
- 关键字通配符，74–75
- 可变默认值，72–73
- 位置通配符，74
- 仅位置，73

**解析器**，14

**pass 语句**，18

**Plotly**，148–149

**泊松分布**，107–108

**多项式**，100–101

**pop 方法**，30

**print 语句**，20–21

**私有方法**，190

**过程式编程**，174
- 编程语言，高级与低级，15
- 真子集，49
- 公共方法，190
- Punkt 分词器，161
- Python，类型，14–15
- PyTorch，154

## Q-R

- 引号，字符串与，33
- raise 语句，18–19
- 范围，34–35
- 原始字符串，33
- 读取文件，204–205
- re.compile() 函数，211
- reduce() 函数，178，179
- re.findall() 函数，210
- re.finditer() 函数，211
- 正则表达式，207–208
  - 编译，211–212
  - 分组，209–210
  - 命名分组，210
  - 替换，211
    - 使用命名分组，211
- re.match() 函数，207–208
- 移除，字典中的项，39–40
- replace 方法，131–132
- 表示方法，192
- re.search() 函数，208
- return 语句，18，75
- reverse 方法，32
- 富比较方法，192–195
- 运行语句，4

## S

- **Scikit-learn**，154
  - 估计器，156
  - MinMaxScaler 转换器，154–155
  - 拆分测试和训练数据，155–156
  - 训练模型，156
  - 训练和测试，156
  - 教程，157
- **SciPy**，103
  - 连续分布，108
    - 指数分布，110
    - 正态分布，108–110
    - 均匀分布，110–111
  - 离散分布，105
    - 二项分布，105–107
    - 泊松分布，107–108
- **scipy.misc** 子模块，104–105
- **scipy.special** 子模块，105
- **scipy.stats** 子模块，105
- **作用域**，20，75–76，173–174
  - 继承，174
- **Seaborn，144–145**
  - 绘图类型，148
  - 主题，145–147
- **序列，14，25**
  - 数组与，91
  - 冻结集与，53
  - 索引，26
  - 查询，27–28
  - 交集，51
  - 列表，29
    - 添加和移除项，30–31
    - 嵌套，31
    - 排序，32
    - 解包，31–32
  - 数学运算，28–29
  - 切片，27
  - 测试成员资格，26
  - 元组，29
    - 解包，31–32
- **集合，46–48**
  - 差集，51
  - 不相交，48
  - 真子集，49
  - 子集与，49
  - 超集与，50
  - 对称差集，51
  - 并集，50
  - 更新，51–52
- **共享操作**，25
- **similar()** 方法，165
- **切片**，27
  - 数组，89–90
  - DataFrame，122
- **sort()** 方法，201–202
- **sort** 方法，32
- **sorted()** 函数，202–204
- **排序**，列表，32，201–204
- **特殊字符**，33
- **语句**，15–16
  - assert，16–17
  - 赋值，17
  - break，19，64
  - 代码块，56，63–64
  - continue，19，64–65
  - delete，18
  - elif，62
  - else，61
  - 表达式，16
  - future，20
  - global，20
  - if，59–62
  - import，19–20
  - 多个，16
  - nonlocal，20
  - pass，18
  - print，20–21
  - raise，18–19
  - return，18，75
  - 运行，4
  - yield，18

**停用词**，163–164

**字符串**，14，32–33

- f-，34
- 辅助函数，33–34
- 引号与，33
- 原始，33
- 特殊字符，33
- 转换为 datetime 对象，207

**子模块**

- scipy.misc，104–105
- scipy.special，105
- scipy.stats，105

**subset() 方法**，49

**替换**，211

**超集**，50

**symmetric_difference() 方法**，51

**语法**

- 括号，121–122
- 装饰器，79–80
- 列表推导式，179–180

## T

**tail 方法**，118
- TensorFlow，153
- 文本单元格，6–8
- Text 类，165
  - collocations() 方法，165
  - concordance() 方法，165
  - dispersion_plot() 方法，165–166
  - findall() 方法，165
  - similar() 方法，165
- 第三方库，85
- 时间序列数据，206
- 时区，为 datetime 对象设置，207
- to_bytes() 方法，187–188
- 分词器，161
- 转换，154–155
- tuple() 构造器，29
- 元组，29
  - 创建，29–30
  - 解包，31–32
- 二维数组，88
  - 索引和切片，90
- 类型，14–15。另见序列

## U

- 均匀分布，110–111
- union() 方法，50
- 更新
  - 列，129
  - 集合，51–52

## V

- **values() 方法**，40
- **变量**，190–191
- **视图**，94
  - 更改视图中的值，94
- **可视化库**，151
  - Bokeh，149–150
  - matplotlib，135–136
    - 颜色，139
    - 创建多个坐标轴，143–144
    - 标记数据，140–141
    - 线型，138
    - 标记类型，137–138
    - 面向对象风格，143
    - 绘制多组数据，141–143
    - 样式设置，137，139–140
  - Plotly，148–149
  - Seaborn，144–145
    - 绘图类型，148
    - 主题，145–147

## W

- **海象运算符**，60
- **while 循环**，62–63
- **包装函数**，77–78

写入文件数据，**204–205**

## X-Y-Z

yield 语句，**18**

zoneinfo 包，**207**

---

## 数据科学
图书、电子书与视频

如今，无论您的角色或职位描述如何，几乎每个人都需要具备一定的数据科学技能，包括数据收集、数据分析、构建 AI 算法、使用 R 编程等。我们为各种经验水平的学习者提供学习资源。

- 机器学习与 AI
- 分析
- Hadoop 与 Spark
- R 编程
- Python 编程语言
- 可视化

访问 [informit.com/dataresources](https://informit.com/dataresources) 阅读样章、选购商品，并观看精选产品的视频课程。

Addison-Wesley · Adobe Press · Cisco Press · Microsoft Press · Pearson IT Certification · Que · Sams · Peachpit Press

---

## 在 informit.com/register 注册您的产品

获取额外权益，并在下次购买时**节省 35%**

- 自动获得一张 35% 折扣的优惠券，下次购买时使用，有效期 30 天。请在您的 InformIT 购物车或账户页面的"管理优惠券"部分查看您的代码。
- 下载可用的产品更新。
- 访问可用的附加材料。*
- 勾选复框以接收我们的消息，并获取新版次及相关产品的独家优惠。

> *注册权益因产品而异。权益将在您账户页面的"已注册产品"下列出。

## InformIT.com——值得信赖的技术学习资源

InformIT 是 Pearson 旗下信息技术品牌的在线平台，Pearson 是全球领先的教育公司。在 InformIT.com，您可以：

- 选购我们的图书、电子书、软件和视频培训
- 享受我们的特别优惠和促销活动（informit.com/promotions）
- 订阅特别优惠和内容通讯（informit.com/newsletters）
- 访问数千个免费章节和视频课程

**与 InformIT 联系——访问 informit.com/community**

Addison-Wesley • Adobe Press • Cisco Press • Microsoft Press • Pearson IT Certification • Que • Sams • Peachpit Press

---

## 代码片段

许多图书包含编程代码或配置示例。为了优化这些元素的呈现效果，请以单栏、横屏模式查看电子书，并将字体大小调整为最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了模拟印刷版排版的代码图像；因此，在可重排格式可能影响代码列表呈现的地方，您将看到"点击此处查看代码图像"链接。点击该链接以查看高保真印刷版代码图像。要返回之前查看的页面，请点击您设备或应用程序上的"返回"按钮。

```
python
Python 3.9.1 (default, Mar  7 2021, 09:53:19)
[Clang 12.0.0 (clang-1200.0.32.29)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

```
python
import time
%timeit(time.sleep(1))
```

```
%%html
<marquee style='width: 30%; color: blue;'><b>Whee!</b></marquee>
```

```
x,y = 5,6
bar = x**2 if (x < y) and (y or z) else x//2
```

```
python
x = 23//3
y = x**2
print(f"x is {x}, y is {y}")
x is 7, y is 49
```

```
23 * 42
966
```

```
"Hello"
'Hello'
```

```
import os
os.getcwd()
'/content'
```

■ ・ ・ ・ ・ ・ ・

```
del(subject_1['ranking'])
subject_1
{'name': 'Paula', 'height': 64, 'gpa': 4.0}
```

```
'ranking' in keys
False
```

```
1 in values
False
```

```
('ranking',1) in items
False
```

```

len(keys)
3
```

```

len(values)
3
```

```

len(items)
3
```

```
keys
dict_keys(['name', 'height', 'gpa'])

list(reversed(keys))
['gpa', 'height', 'name']
```

```
admission_record = {'first':'Julia',
                    'last':'Brown',
                    'id': 'ax012E4',
                    'admitted': '2020-03-14'}

student_record = {'first':'Julia',
                   'last':'Brown',
                   'id': 'ax012E4',
                   'gpa':3.8,
                   'major':'Data Science',
                   'minor': 'Math',
                   'advisor':'Pickerson'}
```

```
admission_record.keys() == student_record.keys()
False
```

```
admission_record.keys() ^ student_record.keys()
{'admitted', 'advisor', 'gpa', 'major', 'minor'}
```

```
admission_record.keys() & student_record.keys()
{'first', 'id', 'last'}
```

```
python
admission_record.keys() - student_record.keys()
{'admitted'}
```

```
admission_record.keys() | student_record.keys()
{'admitted', 'advisor', 'first', 'gpa', 'id', 'last', 'major', 'minor'}
```

```
for k,v in student_record.items():
    print(f"{k} => {v}")
first => Julia
last => Brown
gpa => 4.0
major => Data Science
minor => Math
advisor => Pickerson
```

```
'last' in student_record.keys()
True
```

```
for key in student_record:
    print(f"key:  {key}")
key: first
key: last
key: gpa
key: major
key: minor
key: advisor
```

```
student_record['name']
```

```
---------------------------------------------------------------------------
KeyError                                  Traceback (most recent call last)
<ipython-input-18-962c04650d3e> in <module>()
----> 1 student_record['name']
      KeyError: 'name'
```

```
if 'name' in student_record:
    student_record['name']
```

```
python
print( student_record.get('name') )
None
```

```
student_record.get('name', 'no-name')
'no-name'
```

```
student_record.get('name', admission_record.get('first', 'no-name'))
'Julia'
```

```
python
{ 1              : 'an integer',
  'string'       : 'a string',
  ('item',)      : 'a tuple',
  range(12)      : 'a range',
  b'binary'      : 'a binary string' }
```

```
{('item',): 'a tuple',
1: 'an integer',
b'binary': 'a binary string',
range(0, 12): 'a range',
'string': 'a string',
['a', 'list'] : 'a list key' }
```

```
TypeError                                 Traceback (most recent call last)
<ipython-input-31-1b0e555de2b5> in <module>()
----> 1 { ['a', 'list'] : 'a list key' }
TypeError: unhashable type: 'list'
```

```
tuple_key = (1, 'one', 1.0, ('uno',))
{ tuple_key: 'some value' }
{(1, 'one', 1.0, ('uno',)): 'some value'}
```

```
bad_tuple = ([1, 2], 3)
{ bad_tuple: 'some value' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-28-b2cddfddda91e> in <module>()
      1 bad_tuple = ([1, 2], 3)
----> 2 { bad_tuple: 'some value' }
TypeError: unhashable type: 'list'
```

```
a_string = 'a string'
a_string.__hash__()
4815474858255585337
```

```
a_tuple = 'a','b',
a_tuple.__hash__()
7273358294597481374
```

```
a_number = 13
a_number.__hash__()
13
```

```
a_list = ['a','b']
a_list.__hash__()
```

```
TypeError Traceback (most recent call last) <ipython-input-40-c4f99d4ea902> in
<module>()
      1 a_list = ['a','b']
----> 2 a_list.__hash__()
TypeError: 'NoneType' object is not callable
```

```
python
empty_set = set()
empty_set
set()
```

```
python
empty_set = {}
empty_set
{}
```

```
letters = 'a', 'a', 'a', 'b', 'c'
unique_letters = set(letters)
unique_letters
{'a', 'b', 'c'}
```

```
unique_chars = set('mississippi'
unique_chars
{'i', 'm', 'p', 's'}
```

```
unique_num = {1, 1, 2, 3, 4, 5, 5}
unique_num
{1, 2, 3, 4, 5}
```

```
bad_set = { ['a','b'], 'c' }
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
    <ipython-input-12-1179bc4af8b8> in <module>
----> 1 bad_set = { ['a','b'], 'c' }
TypeError: unhashable type: 'list'
```

```
python
unique_num.add(6)
unique_num
{1, 2, 3, 4, 5, 6}
```

```

3 in unique_num
True
```

```

3 not in unique_num
False
```

```
unique_num.pop()
unique_num
{2, 3, 4, 5, 6}
```

```
students = {'Karl', 'Max', 'Tik'}
students.remove('Karl')
students
{'Max', 'Tik'}
```

```
students.remove('Barb')
```

```
KeyError                                    Traceback (most recent call last)
<ipython-input-3-a36a5744ac05> in <module>()
----> 1 students.remove('Barb')
KeyError: 'Barb'
```

```
students.discard('Barb')
students.discard('Tik')
students
{'Max'}
```

```
students.clear()
students
set()
```

```
unique_num[3]
```

```
TypeError                                 Traceback (most recent call last)
<ipython-input-16-fecab0cd5f95> in <module>()
----> 1 unique_num[3]
TypeError: 'set' object does not support indexing
```

```
first = {'a','b','c','d'}
second = {'d','c','b','a'}
first == second
True

first != second
False
```

```
even = set(range(0,10,2))
even
{0, 2, 4, 6, 8}

odd = set(range(1,11,2))
odd
{1, 3, 5, 7, 9}

even.isdisjoint(odd)
True
```

```
nums = set(range(21))
nums
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20}
```

```
threes = set(range(3,21,3))
threes
{3, 6, 9, 12, 15, 18}
```

```
threes.issubset(nums)
True
```

```
python
threes.issubset(range(21))
True
```

```
threes <= range(21)
```

```
TypeError                                 Traceback (most recent call last)
<ipython-input-30-dbd51effe302> in <module>()
----> 1 threes <= range(21)
TypeError: '<=' not supported between instances of 'set' and 'range'
```

```
threes < nums
True

threes < {'3','6','9','12','15','18'}
False
```

```
nums.issuperset(threes)
True
```

```
nums.issuperset([1,2,3,4])
True
```

```
nums >= threes
True
```

```
nums > threes
True
```

```
nums >= nums
True
```

```
nums > nums
False
```

## 基于深度学习的图像识别系统

```
python
odds = set(range(0,12,2))
odds
{0, 2, 4, 6, 8, 10}
```

```
python
evens = set(range(1,13,2))
evens
{1, 3, 5, 7, 9, 11}
```

```
python
odds.union(evens)
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```
python
odds.union(range(0,12))
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```
python
odds | evens
{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
```

```
python
under_ten = set(range(10))
odds = set(range(1,21,2))
under_ten.intersection(odds)
{1, 3, 5, 7, 9}

under_ten & odds
{1, 3, 5, 7, 9}
```

```
odds.difference(under_ten)
{11, 13, 15, 17, 19}
```

```
odds - under_ten
{11, 13, 15, 17, 19}
```

```
under_ten = set(range(10))
over_five = set(range(5, 15))
under_ten.symmetric_difference(over_five)
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}

under_ten ^ over_five
{0, 1, 2, 3, 4, 10, 11, 12, 13, 14}
```

```
python
unique_num = {0, 1, 2}
unique_num.update( {3, 4, 5, 7} )
unique_num
{0, 1, 2, 3, 4, 5, 7}
```

```
unique_num.update( [8, 9, 10] )
unique_num
{0, 1, 2, 3, 4, 5, 7, 8, 9, 10}
```

```
unique_num.difference_update( range(0,12,2) )
unique_num
{1, 3, 5, 7, 9}
```

```
unique_num.intersection_update({ 2, 3, 4, 5 })
unique_num
{3, 5}
```

```
unique_num.symmetric_difference_update( {5, 6, 7 } )
unique_num
{3, 6, 7}
```

```
unique_letters = set("mississippi")
unique_letters
{'i', 'm', 'p', 's'}

unique_letters |= set("Arkansas")
unique_letters
{'A', 'a', 'i', 'k', 'm', 'n', 'p', 'r', 's'}
```

```python
unique_letters -= set('Arkansas')
unique_letters
{'i', 'm', 'p'}
```

```
unique_letters &= set('permanent')
unique_letters
{'m', 'p'}

unique_letters ^= set('mud')
unique_letters
{'d', 'p', 'u'}
```

```python
froze = frozenset(range(10))
froze
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9})

froze < set(range(21))
True

froze & set(range(5, 15))
frozenset({5, 6, 7, 8, 9})

froze ^ set(range(5, 15))
frozenset({0, 1, 2, 3, 4, 10, 11, 12, 13, 14})

froze | set(range(5, 15))
frozenset({0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14})
```

```
<control statement>:
    <controlled statement 1>
    <controlled statement 2>
    <controlled statement 3>
<statement ending block>
```

```
<control statement>:<controlled statement 1>;<controlled statement 2>;
```

```python
# Assign values to variables
a, b, c = 1, 1, 2
# Check if value is equal
a == b
True

a == c
False

a != b
False

a != c
True
```

```python
a, b, c = 1, 1, 2
a < b
False
```

```python
a < c
True
```

```python
a <= b
True
```

```python
a > b
False
```

```python
a >= b
True
```

## 1.2.3 练习

```
True and True
True
```

```
True and False
False
```

```
True or False
True
```

```
False or False
False
```

```
not False
True
```

```
not True
False
```

```
returns_false() and returns_true()
```

```
returns_true() or returns_false()
```

```python
a = ''
b = a or 'default value'
b
'default value'
```

```
if True:message="It's True!";print(message)
It's True!
```

```python
if True:
    message="It's True"
    print(message)
It's True
```

```python
if False:
    message="It's True"
    print(message)
```

```python
import re
s = '2020-12-14'
match = re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s)
if match:
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

```python
import re
s = '2020-12-14'
if match := re.search(r'(\d\d\d\d)-(\d\d)-(\d\d)', s):
    print(f"Matched items: {match.groups(1)}")
else:
    print(f"No match found in {s}")
```

```python
snack = 'apple'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
Yeah, apple is good!
```

```python
snack = 'cake'
fruit = {'orange', 'apple', 'pear'}
if snack in fruit:
    print(f"Yeah, {snack} is good!")
else:
    print(f"{snack}!? You should have some fruit")
cake!? You should have some fruit
```

```python
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
else:
    if balance == 0:
        account_status = 'Empty'
    else:
        account_status = 'Overdrawn'

print(account_status)
Positive
```

```python
balance = 2000.32
account_status = None

if balance > 0:
    account_status = 'Positive'
elif balance == 0:
    account_status = 'Empty'
else:
    account_status = 'Overdrawn'

print(account_status)
Positive
```

```python
fav_num = 13

if fav_num in (3, 7):
    print(f"{fav_num} is lucky")
elif fav_num == 0:
    print(f"{fav_num} is evocative")
elif fav_num > 20:
    print(f"{fav_num} is large")
elif fav_num == 13:
    print(f"{fav_num} is my favorite number too")
else:
    print(f"I have no opinion about {fav_num}")
```

13 is my favorite number too

```python
counter = 0
while counter < 5:
    print(f"I've counted {counter} so far, I hope there aren't more")
    counter += 1
```

```
I've counted 0 so far, I hope there aren't more
I've counted 1 so far, I hope there aren't more
I've counted 2 so far, I hope there aren't more
I've counted 3 so far, I hope there aren't more
I've counted 4 so far, I hope there aren't more
```

```python
for i in range(6):
    j = i + 1
    print(j)
```

1
2
3
4
5
6

```python
colors = ["Green", "Red", "Blue"]
for color in colors:
    print(f"My favorite color is {color}")
    print("No wait...")
My favorite color is Green
No, wait...
My favorite color is Red
No, wait...
My favorite color is Blue
No, wait...
```

```python
fish = ['mackerel', 'salmon', 'pike']
beasts = ['salmon', 'pike', 'bear', 'mackerel']
i = 0

while True:
    beast = beasts[i]
    if beast not in fish:
        print(f"Oh no! It's not a fish, it's a {beast}")
        break
    print(f"I caught a {beast} with my fishing net")
    i += 1
```

I caught a salmon with my fishing net
I caught a pike with my fishing net
Oh no! It's not a fish, it's a bear

```python
for name in ['bob', 'billy', 'bonzo', 'fred', 'baxter']:
    if not name.startswith('b'):
        continue
    print(f"Fine fellow that {name}")
Fine fellow that bob
Fine fellow that billy
Fine fellow that bonzo
Fine fellow that baxter
```

```python
if a:
    print(f"Hiya {a}")
else:
    print(f"Biya {a}")
```

```
def <Function Name>(<Parameters>):
```

```python
def do_nothing(not_used):
    """This function does nothing."""
    pass
```

```python
def do_nothing(not_used):
    """
    This function does nothing.
    This function uses a pass statement to
    avoid doing anything.
    Parameters:
        not_used - a parameter of any type,
                   which is not used.
    """
    pass
```

```
help(do_nothing)
```

Help on function do_nothing in module __main__:

```
do_nothing(not_used)
```

This function does nothing.

This function uses a pass statement to avoid doing anything.

Parameters:

not_used - a parameter of any type,

which is not used.

```python
def no_params():
    print("I don't listen to nobody")
```

```python
def does_order(first, second, third):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_order(1, 2, 3)
First:  1
Second: 2
Third:  3

does_order(first=1, second=2, third=3)
First:  1
Second: 2
Third:  3

does_order(1, third=3, second=2)
First:  1
Second: 2
Third:  3
```

```
does_order(second=2, 1, 3)
File "<ipython-input-9-eed80203e699>", line 1
  does_order(second=2, 1, 3)
                       ^
SyntaxError: positional argument follows keyword argument
```

```python
def does_keyword(first, second, *, third):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')

does_keyword(1, 2, third=3)
First: 1
Second: 2
Third:  3
```

```
does_keyword(1, 2, 3)
---------------------------------------------------------------------------
TypeError Traceback (most recent call last)
<ipython-input-15-88b97f8a6c32> in <module>
----> 1 does_keyword(1, 2, 3)

TypeError: does_keyword() takes 2 positional arguments but 3 were given
```

```python
def does_defaults(first, second, third=3):
    '''Prints parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_defaults(1, 2, 3)
First:  1
Second: 2
Third:  3

does_defaults(1, 2)
First:  1
Second: 2
Third:  3
```

```
def does_defaults(first=1, second, third=3):
    '''Prints parameters.'''
    print(f'First: {first}')
    print(f'Second: {second}')
    print(f'Third: {third}')
File "<ipython-input-19-a015eaeb01be>", line 1
        def does_defaults(first=1, second, third=3):
                                                  ^
SyntaxError: non-default argument follows default argument
```

```python
def does_list_default(my_list=[]):
    '''Uses list as default.'''
    my_list.append(1)
    print(my_list)

does_list_default()
[1]

does_list_default()
[1, 1]

does_list_default()
[1, 1, 1]

does_list_param()
[1]

does_list_param()
[1]
```

```python
def does_list_param(my_list=None):
    '''Assigns default in code to avoid confusion.'''
    my_list = my_list or []
    my_list.append(1)
    print(my_list)

does_list_param()
[1]

does_list_param()
[1]

does_list_param()
[1]
```

```python
def does_positional(first, /, second, third):
    '''Demonstrates a positional parameter.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_positional(1, 2, 3)
First:  1
Second: 2
Third:  3
```

```
does_positional(first=1, second=2, third=3)
---------------------------------------------------------------------------
TypeError Traceback (most recent call last)
<ipython-input-24-7b1f45f64358> in <module>
----> 1 does_positional(first=1, second=2, third=3)
TypeError: does_positional() got some positional-only arguments passed as
keyword arguments: 'first'
```

```
def does_positional(first, /, second, *, third):
    '''Demonstrates a positional and keyword parameters.'''
    print(f'First:  {first}')
    print(f'Second: {second}')
    print(f'Third:  {third}')

does_positional(1, 2, third=3)
First:  1
Second: 2
Third:  3
```

```
def does_wildcard_positions(*args):
    '''Demonstrates wildcard for positional parameters.'''
    for item in args:
        print(item)

does_wildcard_positions('Donkey', 3, ['a'])
Donkey
3
['a']
```

```
python
def does_wildcard_keywords(**kwargs):
    '''Demonstrates wildcard for keyword parameters.'''
    for key, value in kwargs.items():
        print(f'{key} : {value}')

does_wildcard_keywords(one=1, name='Martha')
one : 1
name : Martha
```

```
python
def does_wildcards(*args, **kwargs):
    '''Demonstrates wildcard parameters.'''
    print(f'Positional: {args}')
    print(f'Keyword: {kwargs}')

does_wildcards(1, 2, a='a', b=3)
```

```

Positional: (1, 2)
Keyword: {'a': 'a', 'b': 3}
```

```
def adds_one(some_number):
    '''Demonstrates return statement.'''
    return some_number + 1


adds_one(1)
2
```

```
def returns_none():
    '''Demonstrates default return value.'''
    pass

returns_none() == None
True
```

```
outer = 'Global scope'

def shows_scope():
    '''Demonstrates local variable.'''
    inner = 'Local scope'
    print(outer)
    print(inner)

shows_scope()
Global scope
Local scope
```

```
print(inner)
---------------------------------------------------------------------------
NameError Traceback (most recent call last)
<ipython-input-39-9504624e1153> in <module>
----> 1 print(inner)
NameError: name 'inner' is not defined
```

```
python
def add_one(n):
    '''Adds one to a number.'''
    return n + 1


my_func = add_one
print(my_func)
<function add_one at 0x1075953a0>

my_func(2)
3
```

```
def add_one(n):
    '''Adds one to a number.'''
    return n + 1


def add_two(n):
    '''Adds two to a number.'''
    return n + 2


my_functions = [add_one, add_two]


for my_func in my_functions:
    print(my_func(1))
2
3
```

```
def call_nested():
    '''Calls a nested function.'''
    print('outer')

    def nested():
        '''Prints a message.'''
        print('nested')

    return nested

my_func = call_nested()
outer
my_func()
nested
```

```
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1

def wrapper(number):
    '''Wraps another function.'''
    print('Before calling function')
    retval = add_one(number)
    print('After calling function')
    return retval

wrapper(1)
```

调用函数前

Adding 1

调用函数后

2

```
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1

def do_wrapping(some_func):
    '''Returns a wrapped function.'''
    print('wrapping function')

    def wrapper(number):
        '''Wraps another function.'''
        print('Before calling function')
        retval = some_func(number)

        print('After calling function')
        return retval

    return wrapper

my_func = do_wrapping(add_one)
wrapping function

my_func(1)
Before calling function
Adding 1
After calling function
```

```
my_func = do_wrapping(add_two)
my_func(1)
wrapping function
Before calling function
Adding 2
After calling function
3
```

```
def do_wrapping(some_func):
    '''Returns a wrapped function.'''
    print('wrapping function')

    def wrapper(number):
        '''Wraps another function.'''
        print('Before calling function')
        retval = some_func(number)
        print('After calling function')
        return retval

    return wrapper

@do_wrapping
def add_one(number):
    '''Adds to a number.'''
    print('Adding 1')
    return number + 1
```

```
wrapping function

add_one(1)
Before calling function
Adding 1
After calling function
```

```
def apply_to_list(data, my_func):
    '''Applies a function to items in a list.'''
    for item in data:
        print(f'{my_func(item)}')

apply_to_list([1, 2, 3], lambda x: x + 1)
2
3
4
```

```
def add_prefix(word, prefix='before-'):
    '''Prepend a word.'''
    return f'{prefix}{word}'

def return_one():
    return 1

    def wrapper():
        print('a')
        retval = return_one()
        print('b')
        print(retval)
```

```
*standard_logging
```

```
**standard_logging
```

```
@standard_logging
```

```
[standard_logging]
```

```
np.array([1,2,3])      # 由列表创建数组
array([1, 2, 3])
```

```
np.zeros(3)            # 全零数组
array([0., 0., 0.])
```

```
np.ones(3)             # 全一数组
array([1., 1., 1.])
```

```
np.empty(3)            # 任意数据数组
array([1., 1., 1.])
```

```
np.arange(3)           # 由数字范围创建数组
array([0, 1, 2])
```

```
np.arange(0, 12, 3)    # 由数字范围创建数组
array([0, 3, 6, 9])
```

```
np.linspace(0, 21, 7) # 区间上的数组
array([ 0. ,  3.5,  7. , 10.5, 14. , 17.5, 21. ])
```

```
oned = np.arange(21)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
       11, 12, 13, 14, 15, 16, 17, 18, 19, 20 ])
```

```
oned.dtype     # 数据类型
dtype('int64')
```

```
oned.size      # 元素个数
21
```

```
oned.nbytes    # 数组元素占用的字节数（内存）
168
```

```
oned.shape     # 每个维度的元素个数
(21,)
```

```
oned.ndim      # 维度数
1
```

```
list_o_lists = [[1,2,3],
                [4,5,6],
                [7,8,9]]
```

```
twod = np.array(list_o_lists)
twod
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

```
twod.shape
(3, 3)
```

```
twod.ndim
2
```

```
oned = np.arange(12)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])
```

```
twod = oned.reshape(3,4)
twod
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
```

```
twod.reshape(12)
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11])
```

```
twod.reshape(2,2,3)
array([[[ 0,  1,  2],
        [ 3,  4,  5]],
       [[ 6,  7,  8],
        [ 9, 10, 11]]])
```

```
twod.reshape(2,3)
```

```
ValueError                                Traceback (most recent call last)
<ipython-input-295-0b0517f762ed> in <module>
----> 1 twod.reshape(2,3)

ValueError: cannot reshape array of size 12 into shape (2,3)
```

```
np.ones(12).reshape(2,3,2)
array([[[[1., 1.],
         [1., 1.],
         [1., 1.]],
        [[1., 1.],
         [1., 1.],
         [1., 1.]]])
```

```
oned = np.arange(21)
oned
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10,
            11, 12, 13, 14, 15, 16, 17, 18, 19, 20 ])
```

```
oned[3]
3
```

```
oned[-1]
20
```

```
oned[3:9]
array([3, 4, 5, 6, 7, 8])
```

```
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13],
       [14, 15, 16, 17, 18, 19, 20]])
```

```
twod[2]         # 访问第 2 行
array([14, 15, 16, 17, 18, 19, 20])
```

```
twod[2, 3]      # 访问第 2 行第 3 列的元素
17
```

```
twod[0:2]       # 访问第 0 和 1 行
array([[ 0,  1,  2,  3,  4,  5,  6],
       [ 7,  8,  9, 10, 11, 12, 13]])
```

```
twod[:, 3]      # 访问所有行的第 3 列
array([ 3, 10, 17])
```

```
twod[0:2, -3:]  # 访问第 0 和 1 行的最后三列
array([[ 4,  5,  6],
       [11, 12, 13])
```

```
python
twod = np.arange(21).reshape(3,7)
twod
array([[ 0,   1,   2,   3,   4,   5,   6],
       [ 7,   8,   9,  10,  11,  12,  13],
       [14,  15,  16,  17,  18,  19,  20]])
```

```
python
twod[0,0] = 33
twod
array([[33,   1,   2,   3,   4,   5,   6],
       [ 7,   8,   9,  10,  11,  12,  13],
       [14,  15,  16,  17,  18,  19,  20]])
```

```
python
twod[1:,:3] = 0
array([[33,   1,   2,   3,   4,   5,   6],
       [ 0,   0,   0,  10,  11,  12,  13],
       [ 0,   0,   0,  17,  18,  19,  20]])
```

```
[1, 2, 3]*[4, 5, 6]
```

```
TypeError                                 Traceback (most recent call last)
<ipython-input-325-f525a1e96937> in <module>
----> 1 [1, 2, 3]*[4, 5, 6]

TypeError: can't multiply sequence by non-int of type 'list'
```

```
L1 = list(range(10))
L2 = list(range(10, 0, -1))
L1
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

L2
[10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

L3 = []
for i, j in zip(L1, L2):
    L3.append(i*j)
L3
[0, 9, 16, 21, 24, 25, 24, 21, 16, 9]
```

```
array1 = np.array(L1)
array2 = np.array(L2)
array1*array2
array([ 0,  9, 16, 21, 24, 25, 24, 21, 16,  9])
```

```
array1 + array2
array([10, 10, 10, 10, 10, 10,

```python
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
```

```python
d1 = np.array([[0, 1, 3],
               [4, 2, 9]])
d2 = d1[:, 1:]
d2[0,1] = 0
```

```python
from scipy import misc
import matplotlib.pyplot as plt
face = misc.face()
plt.imshow(face)
plt.show()
```

```python
a = misc.ascent()
print(a)
[[ 83   83   83  ... 117 117 117]
 [ 82   82   83  ... 117 117 117]
 [ 80   81   83  ... 117 117 117]

 ...

 [178 178 178  ...  57   59   57]
 [178 178 178  ...  56   57   57]
 [178 178 178  ...  57   57   58]]
```

```python
from scipy import special
special.factorial(3)
6.0
```

```python
special.comb(10, 2)
45.0
```

```python
special.perm(10,2)
90.0
```

```python
from scipy import stats
B = stats.binom(20, 0.3) # 定义一个二项分布，包含
                         # 20 次试验和 30% 的成功概率
```

```python
B.pmf(2) # 概率质量函数（样本等于 2 的概率）
0.02784587252426866
```

```python
B.cdf(4) # 累积分布函数（样本小于 4 的概率）
0.2375077788776017
```

```python
B.mean # 分布的均值
6.0
```

```python
B.var()# 分布的方差
4.199999999999999
```

```python
B.std()# 分布的标准差
2.04939015319194
```

```python
B.rvs()# 从分布中获取一个随机样本
5
```

```python
B.rvs(15) # 获取 15 个随机样本
array([ 2,  8,  6,  3,  5,  5, 10,  7,  5, 10,  5,  5,  5,  2,  6])
```

```python
rvs = B.rvs(size=100000)
rvs
array([11,  4,  4, ...,  7,  6,  8])
```

```python
import matplotlib.pyplot as plt
plt.hist(rvs)
plt.show()
```

```python
P = stats.poisson(mu=3)
rvs = P.rvs(size=10000)
rvs
array([4, 4, 2, ..., 1, 0, 2])

plt.hist(rvs)
plt.show()
```

```python
P = stats.poisson(mu=15)
rvs = P.rvs(size=100000)
plt.hist(rvs)
plt.show()
```

```python
N = stats.norm()
rvs = N.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

```python
N1 = stats.norm(loc=30,scale=50)
rvs = N1.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

```python
N1 = stats.norm(loc=30, scale=50)
N1.mean() # 分布的均值，与 loc 值一致
30.0
```

```python
N1.pdf(4) # 概率密度函数
0.006969850255179491
```

```python
N1.cdf(2) # 累积分布函数
0.28773971884902705
```

```python
N1.rvs() # 一个随机样本
171.55168607574785
```

```python
N1.var() # 方差
2500.0
```

```python
N1.median()# 中位数
30.0
```

```python
N1.std() # 标准差
50.0
```

```python
E = stats.expon()
rvs = E.rvs(size=100000)
plt.hist(rvs, bins=1000)
plt.show()
```

```python
U = stats.uniform()
rvs = U.rvs(size=10000)
rvs

array([8.24645026e-01, 5.02358065e-01, 4.95390940e-01, ...,
       8.63031657e-01, 1.05270200e-04, 1.03627699e-01])

plt.hist(rvs, bins=1000)
plt.show()
```

```python
df = pd.DataFrame()
print(df)
```

```
Empty DataFrame
Columns: []
Index: []
```

```python
first_names = ['shanda', 'rolly', 'molly', 'frank',
               'rip', 'steven', 'gwen', 'arthur']

last_names = ['smith', 'brocker', 'stein', 'bach',
              'spencer', 'de wilde', 'mason', 'davis']

ages = [43, 23, 78, 56, 26, 14, 46, 92]
data = {'first':first_names,
        'last':last_names,
        'ages':ages}

participants = pd.DataFrame(data)
```

```python
data = [["shanda", "smith", 43],
        ["rolly", "brocker", 23],
        ["molly", "stein", 78],
        ["frank", "bach", 56],
        ["rip", "spencer", 26],
        ["steven", "de wilde", 14],
        ["gwen", "mason", 46],
        ["arthur", "davis", 92]]
```

```python
participants = pd.DataFrame(data)
participants
```

```python
column_names = ['first', 'last', 'ages']
```

```python
index_labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
```

```python
participants = pd.DataFrame(data,
                            columns=column_names,
                            index=index_labels)
```

```python
college_majors = pd.read_csv('/content/all-ages.csv')
college_majors
```

```python
college_majors.describe(percentiles=[0.1, 0.9])
```

```python
import numpy as np
college_majors.describe(include=[np.object])
```

```python
college_majors.describe(include=['object'])
```

```python
college_majors.describe(include='all')
```

```python
college_majors.describe(exclude=['int'])
```

```python
participants['first']
```

```
a         shanda
b          rolly
c          molly
d          frank
e            rip
f         steven
g           gwen
h         arthur
```

```
Name: first, dtype: object
```

```python
participants.ages
```

```
a    43
b    23
c    78
d    56
e    26
f    14
g    46
h    92
Name: ages, dtype: int64
```

```python
participants[['last', 'first']]
```

```python
mask = [False, True, True, False, False, True, False, False]
participants[mask]
```

```python
participants.loc['c']
```

```
first      molly
last       stein
ages          78
Name: c, dtype: object
```

```python
mask = [False, True, True, False, False, True, False, False]
participants.loc[mask]
```

```python
participants.loc[:, 'first']
```

```
a       shanda
b        rolly
c        molly
d        frank
e          rip
f       steven
g         gwen
h       arthur
```

```
Name: first, dtype: object
```

```python
participants.loc[:'c', ['ages', 'last']]
```

```python
participants.loc[:'c', [False, True, True]]
```

```python
participants.iloc[3]
```

```
first       frank
last         bach
ages           56

Name: d, dtype: object
```

```python
college_majors.Major_category == 'Humanities & Liberal Arts'
```

```
0      False
1      False
2      False
3      False
       ...
169    False
170    False
171     True
172     True
Name: Major_category, Length: 173, dtype: bool
```

```python
total_mask = college_majors.loc[:, 'Total'] > 1200000
```

```python
top_majors = college_majors.loc[total_mask]
top_majors
```

```python
college_majors.Unemployment_rate.describe()
```

```
count     173.000000
mean        0.057355
std         0.019177
min         0.000000
25%         0.046261
50%         0.054719
75%         0.069043
max         0.156147
Name: Unemployment_rate, dtype: float64
```

```python
employ_rate_mask = college_majors.loc[:, 'Unemployment_rate'] <= 0.046261
```

```python
employ_rate_majors = college_majors.loc[employ_rate_mask]
```

```python
employ_rate_majors.Major_category.unique()
```

```
array(['Agriculture & Natural Resources', 'Education', 'Engineering',
       'Biology & Life Science', 'Computers & Mathematics',
       'Humanities & Liberal Arts', 'Physical Sciences', 'Health',
       'Business'], dtype=object)
```

```python
total_rate_mask = employ_rate_mask & total_mask
total_rate_mask
```

```
0     False
1     False
2     False
3     False
4     False
      ...
168   False
169   False
170   False
171   False
172   False
Length: 173, dtype: bool
```

```python
college_majors.loc[total_rate_mask]
```

```python
lower_rate_mask = ~employ_rate_mask
lower_rate_majors = college_majors.loc[lower_rate_mask]
```

```python
lower_rate_majors.Unemployment_rate.min()
0.046261360999999994
```

```python
college_majors.loc[total_mask | employ_rate_mask]
```

```python
participants.columns
Index(['first', 'last', 'ages'], dtype='object')
```

```python
participants.rename(columns={'ages': 'Age'})
```

```python
participants.columns
Index(['first', 'last', 'ages'], dtype='object')
```

```python
participants.rename(columns={'ages':'Age'}, inplace=True)
participants.columns
Index(['first', 'last', 'Age'], dtype='object')
```

```python
participants['Zip Code'] = [94702, 97402, 94223, 94705,
                              97503, 94705, 94111, 95333]

participants
```

```python
participants['Full Name'] = ( participants.loc[:, 'first'] +
                              participants.loc[:, 'last'] )

participants
```

```python
participants['Full Name'] = ( participants.loc[:, 'first'] +
                              ' ' +
                              participants.loc[:, 'last'] )
participants
```

```
participants.loc['h', 'first'] = 'Paul'
participants
```

```
participants.iloc[3, 2] = 99
participants
```

```
participants.Age -= 1
participants
```

```
participants.replace('rolly', 'Smiley')
```

```
participants.replace(r'(s)([a-z]+)', r'S\2', regex=True)
```

```python
def cap_word(w):
    return w.capitalize()
```

```python
participants.loc[:, 'first'].apply(cap_word)
```

```
a    Shanda
b     Rolly
c     Molly
d     Frank
e       Rip
f    Steven
g      Gwen
h      Paul
Name: first, dtype: object
```

```
def say_hello(row):
    return f'{row["first"]} is {row["Age"]} years old.'
```

```
participants.apply(say_hello, axis=1)
a       shanda is 42 years old.
b        rolly is 22 years old.
c        molly is 77 years old.
d        frank is 98 years old.
e          rip is 25 years old.
f       steven is 13 years old.
g         gwen is 45 years old.
h         paul is 91 years old.
dtype: object
```

```
%load_ext google.colab.data_table
```

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y)
```

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s')
```

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':')
```

```
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
plt.plot(X, Y, marker='s', linestyle=':', color='m')
```

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'
plt.plot(X, Y, fmt)
```

```python
X = [0 biomarker='s-.r'
plt.plot(X, Y, fmt, linewidth=4.3)
```

```
import pandas as pd

data = {"Years": ["2000", "2002", "2004", "2006", "2008",
                  "2010", "2012", "2014", "2016"],
        "Men": [189.1, 191.8, 193.5, 196.0, 194.7,
                196.3, 194.4, 197.0, 197.8],
        "Women": [175.7, 176.4, 176.5, 176.2, 175.9,
                  175.9, 175.7, 175.8, 175.3]}

heights_df = pd.DataFrame(data)
```

```
plt.plot('Years', "Women", data=heights_df)
```

```python
X = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y = [20, 25, 35, 50, 10, 12, 20, 40, 70, 110]
fmt = 's-.r'


X1 = [0, 1, 2, 3, 4, 5, 7, 8, 9, 10]
Y2 = [90, 89, 87, 82, 72, 60, 45, 28, 10, 0]
fmt2 = '^k:'
plt.plot(X, Y, fmt)
plt.plot(X1, Y2, fmt2)
```

```
plt.plot('Years', 'Women', 'Men', data=heights_df)
```

```
plt.plot('Years', 'Women', 'Men', data=heights_df)
plt.xlabel('Year')
plt.ylabel('Height (Inches)')
plt.title("Heights over time")
plt.legend(['Women', 'Men'])
```

```python
fig, ax = plt.subplots()
ax.plot('Years', 'Women', 'Men', data=heights_df)
ax.set_xlabel('Year')
ax.set_ylabel('Height (Inches)')
ax.set_title("Heights over time")
ax.legend(['Women', 'Men'])
```

```
fig, (ax1, ax2) = plt.subplots(1, 2).  # 创建一个图形和两个坐标轴

ax1.plot('Years', 'Women', data=heights_df) # 在第一个坐标轴上绘制女性身高随年份变化
ax1.set_xlabel('Year')                       # 设置第一个坐标轴的 x 轴标签
ax1.set_ylabel('Height (Inches)')           # 设置第一个坐标轴的 y 轴标签
ax1.set_title("Women")                      # 设置第一个坐标轴的标题
ax1.legend(['Women'])                       # 设置第一个坐标轴的图例

ax2.plot('Years', 'Men', data=heights_df )  # 绘制第二个坐标轴
ax2.set_xlabel('Year')                      # 设置第二个坐标轴的 x 轴标签
ax2.set_title("Men")                        # 设置第二个坐标轴的标题
ax2.legend(['Men'])                         # 设置第二个坐标轴的图例

fig.autofmt_xdate(rotation=65)              # 旋转日期标签
```

```
car_crashes = sns.load_dataset('car_crashes')
car_crashes = car_crashes[['total', 'not_distracted', 'alcohol']]
```

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

```python
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

```
sns.set_style('dark')
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

```
sns.relplot(data=car_crashes,
            x='total',
            y='not_distracted')
```

```
df = sns.load_dataset('iris')
sns.pairplot(df, hue='species')
```

```python
import plotly.express as px
iris = px.data.iris()
fig = px.scatter_3d(iris,
                    x='sepal_length',
                    y='petal_width',
                    z='petal_length',
                    color='species')

fig.show()
```

```
from bokeh.io import output_notebook
from bokeh.plotting import figure, show
from bokeh.models import ColumnDataSource
from bokeh.layouts import gridplot

Y = [x for x in range(0,200, 2)]
Y1 = [x**2 for x in Y]
X = [x for x in range(100)]
data={'x':X,
      'y':Y,
      'y1':Y1}

TOOLS = "box_select"                    # 选择交互工具
source = ColumnDataSource(data=data)    # 创建 ColumnDataSource
left = figure(tools=TOOLS,
              title='Brushing')          # 使用选定的工具创建图形

left.circle('x',
            'y',
            source=source)              # 在第一个图形上创建散点图

right = figure(tools=TOOLS,
               title='Brushing')        # 使用选定的工具创建图形
right.circle('x',
             'y1',
             source=source)             # 在第二个图形上创建散点图

p = gridplot([[left, right]])           # 将图形放入网格
show(p)                                 # 显示网格
```

```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

data = {'X'  : [x for x in range(50)],
        'Y'  : [y for y in range(50, 0, -1)],
        'Y1' : [y**2 for y in range(25, 75)]}

df = pd.DataFrame(data)
```

```
import numpy as np
from sklearn.preprocessing import MinMaxScaler
```

```
data = np.array([[100, 34, 4],
                 [90,  2,  0],
                 [78, -12, 16],
                 [23,  45,  4]]) # 数据范围为 -12 到 100 的数组
```

```
data
array([[100,  34,   4],
       [ 90,   2,   0],
       [ 78, -12,  16],
       [ 23,  45,   4]])
```

```
minMax = MinMaxScaler()                  # 创建转换器对象
scaler = minMax.fit(data)                  # 将转换器拟合到数据
```

```
scaler.transform(data)                     # 缩放到 0 到 1 的范围
array([[1.        ,  0.80701754, 0.25      ],
       [0.87012987,  0.24561404, 0.        ],
       [0.71428571,  0.        , 1.        ],
       [0.        ,  1.        , 0.25      ]])
```

```
from sklearn import datasets # 加载示例数据集
source, target = datasets.load_iris(return_X_y=True) # 加载特征和目标

print(type(source))
<class 'numpy.ndarray'>
print(source.shape)
(150, 4)

print(type(target))
<class 'numpy.ndarray'>
print(target.shape)
(150,)
```

```
from sklearn.model_selection import train_test_split

train_s, test_s, train_t, test_t = train_test_split(source, target)
train_s.shape
(112, 4)

train_t.shape
(112,)

test_s.shape
(38, 4)

test_t.shape
(38,)
```

```
from sklearn.neighbors import KNeighborsClassifier  # 导入估计器类
from sklearn import metrics  # 导入指标模块以测试准确率
knn = KNeighborsClassifier(n_neighbors=3)  # 创建 3-近邻估计器
knn.fit(train_s, train_t)  # 使用训练数据训练模型
test_prediction = knn.predict(test_s)  # 从特征数据进行预测

metrics.accuracy_score(test_t, test_prediction)  # 针对测试数据的准确率
0.8947368421052632
```

```
import nltk
nltk.download('gutenberg')
[nltk_data] Downloading package gutenberg to
[nltk_data]     /Users/kbohrman/nltk_data...
[nltk_data]   Unzipping corpora/gutenberg.zip.
True
``````
from nltk.corpus import gutenberg
gutenberg
<PlaintextCorpusReader in '/Users/kbohrman/nltk_data/corpora/gutenberg'>
```

```
gutenberg.fileids()
['austen-emma.txt',
 'austen-persuasion.txt',
 'austen-sense.txt',
 'bible-kjv.txt',
 'blake-poems.txt',
 'bryant-stories.txt',
 'burgess-busterbrown.txt',
 'carroll-alice.txt',
 'chesterton-ball.txt',
 'chesterton-brown.txt',
 'chesterton-thursday.txt',
 'edgeworth-parents.txt',
 'melville-moby_dick.txt',
 'milton-paradise.txt',
 'shakespeare-caesar.txt',
 'shakespeare-hamlet.txt',
 'shakespeare-macbeth.txt',
 'whitman-leaves.txt']
```

副标题：提升深度学习模型效率的新方法

```
caesar_w = gutenberg.words('shakespeare-caesar.txt') # 单词列表
caesar_w
['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', ...]
```

```
nltk.download('punkt') # 下载用于定义句子结尾的分词器
[nltk_data] Downloading package punkt to /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping tokenizers/punkt.zip.
True
```

```
caesar_s = gutenberg.sents('shakespeare-caesar.txt') # 句子列表
caesar_s
[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William',
    'Shakespeare', '1599', ']'], ['Actus', 'Primus', '.'], ...]
```

```
caesar_p = gutenberg.paras('shakespeare-caesar.txt') # 段落列表
caesar_p
[[['[', 'The', 'Tragedie', 'of', 'Julius', 'Caesar', 'by', 'William', 'Shakespeare',
'1599', ']'], [['Actus', 'Primus', '.'], ['Scoena', 'Prima', '.']], ...]
```

```
!ls /root/nltk_data
corpora    tokenizers
```

```
!ls /root/nltk_data/corpora
gutenberg       gutenberg.zip
```

```
!ls /root/nltk_data/tokenizers
punkt     punkt.zip
```

```
!ls /root/nltk_data/tokenizers/punkt
PY3                          english.pickle           greek.pickle             russian.pickle
README                       estonian.pickle          italian.pickle           slovene.pickle
czech.pickle                 finnish.pickle           norwegian.pickle         spanish.pickle
danish.pickle                french.pickle            polish.pickle            swedish.pickle
dutch.pickle                 german.pickle            portuguese.pickle        turkish.pickle
```

```
caesar_dist = nltk.FreqDist(caesar_w)
caesar_dist.most_common(15)
[(',', 2204),
 ('.', 1298),
 ('I', 531),
 ('the', 502),
 (':', 489),
 ('and', 409),
 ('"', 384),
 ('to', 370),
 ('you', 342),
 ('of', 338),
 ('?', 296),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', 218)]
```

```
import string
string.punctuation
'!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~'
```

# 查看标点符号字符串

```
caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        caesar_r.append(word)
```

# 添加非标点符号单词

```
len(caesar_w) - len(caesar_r)
4060
```

# 获取标点符号单词数量

```
caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('I', 531),
 ('the', 502),
 ('and', 409),
 ('to', 370),
 ('you', 342),
 ('of', 336),
 ('not', 249),
 ('a', 240),
 ('is', 230),
 ('And', 218),
 ('d', 215),
 ('in', 204),
 ('that', 200),
 ('Caesar', 189),
 ('my', 188)]
```

```
nltk.download('stopwords')  # 下载停用词语料库
from nltk.corpus import stopwords
[nltk_data] Downloading package stopwords to
[nltk_data]     /Users/kbohrman/nltk_data...
[nltk_data]  Unzipping corpora/stopwords.zip.
```

```
english_stopwords = stopwords.words('english')  # 加载英语停用词
english_stopwords[:10]
['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're"]
```

```
caesar_r = []
for word in caesar_w:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            caesar_r.append(word)  # 既不是标点符号也不是停用词
```

```
len(caesar_w) - len(caesar_r)
14706
```

```
caesar_dist = nltk.FreqDist(caesar_r)
caesar_dist.most_common(15)
[('Caesar', 189),
 ('Brutus', 161),
 ('Bru', 153),
 ('have', 128),
 ('shall', 107),
 ('Cassi', 107),
 ('thou', 100),
 ('Cassius', 85),
 ('Antony', 75),
 ('know', 66),
 ('Enter', 63),
 ('men', 62),
 ('vs', 62),
 ('man', 58),
 ('thee', 55)]
```

```
caesar_dist.max()                    # 获取出现次数最多的单词
'Caesar'

caesar_dist['Cassi']    # 获取特定单词的计数
107

caesar_dist.freq('Cassi') # 单词计数除以总次数
0.009616248764267098

caesar_dist.N()          # 获取单词总数
11127

caesar_dist.tabulate(10) # 显示前10个单词的计数
Caesar  Brutus    Bru    have   shall   Cassi    thou Cassius  Antony    know
   189     161    153     128     107     107     100      85      75      66
```

```
from nltk.text import Text
caesar_t = Text(caesar_w)
type(caesar_t)
nltk.text.Text
```

```
caesar_t.concordance('Antony', lines=5)
Displaying 5 of 75 matches:
efulnesse . Exeunt . Enter Caesar , Antony for the Course , Calphurnia , Porti
  Of that quicke Spirit that is in Antony : Let me not hinder Cassius your de
He loues no Playes , As thou dost Antony : he heares no Musicke ; Seldome he
r ' d him the Crowne ? Cask . Why Antony Bru . Tell vs the manner of it , ge
I did not marke it . I sawe Marke Antony offer him a Crowne , yet ' twas not
```

```
caesar_t.collocations(num=4)
Mark Antony; Marke Antony; Good morrow; Caius Ligarius
```

```
caesar_t.similar('Caesar')
```

me it brutus you he rome that cassius this if men worke him vs feare world thee

```
caesar_t.findall(r'<O><C.*>')
O Cicero; O Cassius; O Conspiracie; O Caesar; O Caesar; O Caesar; O
Constancie; O Caesar; O Caesar; O Caesar; O Cassius; O Cassius; O
Cassius; O Coward; O Cassius; O Clitus
```

```
caesar_t.dispersion_plot(["Caesar", "Antony", "Brutus", "Cassi"])
```

```
tell_words = ['american', 'city', 'congress', 'country', 'county',
              'editor', 'fact', 'government', 'national', 'nuclear',
              'party', 'peace', 'political', 'power', 'president',
              'public', 'state', 'states', 'united', 'war',
              'washington', 'world', 'big', 'church', 'every', 'eyes',
              'face', 'felt', 'found', 'god', 'hand', 'head', 'home',
              'house', 'knew', 'moment', 'night', 'room', 'seemed',
              'stood', 'think', 'though', 'thought', 'told', 'voice']
```

```
nltk.download('brown')  # 下载布朗语料库
[nltk_data] Downloading package brown to /Users/kbehrman/nltk_data...
[nltk_data]   Unzipping corpora/brown.zip.

from nltk.corpus import brown
nltk.download('stopwords')
from nltk.corpus import stopwords
english_stopwords = stopwords.words('english')
ed_p = brown.paras(categories='editorial') # 仅加载社论段落

fic_p = brown.paras(categories='fiction')  # 仅加载小说段落

print(len(ed_p))
1003

print(len(fic_p))
1043
```

```
def flatten(paragraph):
    output = set([])
    for item in paragraph:
        if isinstance(item, (list, tuple)):
            output.update(item)
        else:
            output.add(item)
    return output

ed_flat = []
for paragraph in ed_p:
    ed_flat.append(flatten(paragraph))
fic_flat = []
for paragraph in fic_p:
    fic_flat.append(flatten(paragraph))
```

```
labeled_data = []
for paragraph in ed_flat:
    labeled_data.append((paragraph, "editorial"))

for paragraph in fic_flat:
    labeled_data.append((paragraph, "fiction"))

from random import shuffle
shuffle(labeled_data)
```

```
def define_features(paragraph):
    features = {}
    for tell_word in tell_words:
        features[tell_word] = tell_word in paragraph
    return features

feature_data = []
for labeled_paragraph in labeled_data:
    paragraph, label = labeled_paragraph
    feature_data.append((define_features(paragraph), label,))

train_data = feature_data[:1400]
test_data = feature_data[1400:]
```

```
bayes = nltk.NaiveBayesClassifier.train(train_data) # 训练模型
bayes.classify(train_data[0][0]) # 对训练集中的一个段落进行分类
'fictio'
```

```
bayes.show_most_informative_features()
```

Most Informative Features

| knew = True | fictio : editor = | 22.3 : 1.0 |
| editor = True | editor : fictio = | 16.6 : 1.0 |
| stood = True | fictio : editor = | 16.0 : 1.0 |
| political = True | editor : fictio = | 14.5 : 1.0 |
| nuclear = True | editor : fictio = | 12.4 : 1.0 |
| government = True | editor : fictio = | 10.8 : 1.0 |
| thought = True | fictio : editor = | 10.2 : 1.0 |
| seemed = True | fictio : editor = | 7.0 : 1.0 |
| national = True | editor : fictio = | 6.6 : 1.0 |
| public = True | editor : fictio = | 6.5 : 1.0 |

```
nltk.classify.accuracy(bayes, test_data) # 检查准确率
0.6842105263157895
```

```
python
a = 'a outer'
b = 'b outer'

def scoped_function():
    a = 'a inner'
    print(a)
    print(b)

scoped_function()
a inner
b outer

print(a)
a outer

print(b)
b outer
```

## 作用域

```
wind = 'Southeast'

def describe_the_wind():
    return f'The wind blows from the {wind}'

describe_the_wind()
'The wind blows from the Southeast'

wind = 'North'
describe_the_wind()
'The wind blows from the North'
```

```
def describe_the_wind(wind):
    return f'The wind blows from the {wind}'

describe_the_wind('Northeast')
'The wind blows from the Northeast'
```

```
WINDS = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
WIND = WINDS[0]

def change_wind():
    global WIND
    WIND = WINDS[(WINDS.index(WIND) + 1)%3]

WIND
'Northeast'

change_wind()
WIND
'Northwest'

for _ in WINDS:
    print(WIND)
    change_wind()
Northwest
Southeast
Northeast
Northwest
```

```
def change_wind(wind_index):
    winds = ['Northeast', 'Northwest', 'Southeast', 'Southwest']
    return winds[wind_index]

print( change_wind(0) )
Northeast

print( change_wind(1) )
Northwest

print( change_wind(2) )
Southeast

print( change_wind(3) )
Southwest
```

```
b = 1

def foo(a):
    a = 2

foo(b)
print(b)
```

```
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_mutable_data(data):
    '''A function which changes mutable data.'''
    data['owner'] = 'White Star Line'


change_mutable_data(d)
print(d)
{'vehicle': 'ship', 'owner': 'White Star Line'}
```

```
d = {"vehicle": "ship", "owner": "Joseph Bruce Ismay"}

def change_owner(data):
    new_data = data.copy()
    new_data['owner'] = 'White Star Line'
    return new_data


changed = change_owner(d)
changed
{'owner': 'White Star Line', 'vehicle': 'ship'}
```

```
def grow_flowers(d):
    return d * "🌸"

gardens = map(grow_flowers, [0,1,2,3,4,5])
type(gardens)
map

list(gardens)
['', '🌸', '🌸🌸', '🌸🌸🌸', '🌸🌸🌸🌸', '🌸🌸🌸🌸🌸']
```

```
python
l1 = [0,1,2,3,4]
l2 = [11,10,9,8,7,6]

def multi(d1, d2):
    return d1 * d2

result = map(multi, l1, l2)
print( list(result) )
  [0, 10, 18, 24, 28]
```

```
python
initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

balance = initial_balance

for debit in debits:
    balance -= debit

balance
6405
```

```
from functools import reduce

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

def minus(a, b):
    return a - b

balance = reduce(minus, debits, initial_balance)
balance
6405
```

```
from functools import reduce
import operator

initial_balance = 10000
debits = [20, 40, 300, 3000, 1, 234]

reduce(operator.sub, debits, initial_balance)
6405
```

```
charles = 'ChArlesTheBald'

def is_cap(a):
    return a.isupper()

retval = filter(is_cap, charles)
list(retval)
['C', 'A', 'T', 'B']
```

```
nums = filter(lambda x: x > 3, range(10))
list(nums)
[4, 5, 6, 7, 8, 9]
```

```
[ <返回项> for <源项> in <可迭代对象> ]
```

```
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = [x.title() for x in names]
capd
['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

```
python
names = ['tim', 'tiger', 'tabassum', 'theodora', 'tanya']
capd = []

for name in names:
    capd.append(name.title())

capd
['Tim', 'Tiger', 'Tabassum', 'Theodora', 'Tanya']
```

```
def count_flower_petals(d):
    return f"{d} petals counted so far"

counts = map(count_flower_petals, range(6))

list(counts)
['0 petals counted so far',
 '1 petals counted so far',
 '2 petals counted so far',
 '3 petals counted so far',
 '4 petals counted so far',
 '5 petals counted so far']
```

```
[f"{x} petals counted so far" for x in range(6)]
['0 petals counted so far',
 '1 petals counted so far',
 '2 petals counted so far',
 '3 petals counted so far',
 '4 petals counted so far',
 '5 petals counted so far']
```

```
[ <返回项> for <源项> in <可迭代对象> if <条件> ]
```

```
characters = ['C', 'b', 'c', 'A', 'b', 'P', 'g', 'S']
def cap(a):
    return a.isupper()

retval = filter(cap, characters)

list(retval)
['C', 'A', 'P', 'S']
```

```
characters = ['C', 'b', 'c', 'A', 'b','P', 'g', 'S']
[x for x in characters if x.isupper()]
['C', 'A', 'P', 'S']
```

```
points = [(12, 3), (-1, 33), (12, 0)]

[ f'x: {x} y: {y}' for x, y in points ]
['x: 12 y: 3', 'x: -1 y: 33', 'x: 12 y: 0']
```

```
python
list_of_lists = [[1,2,3], [4,5,6], [7,8,9]]

[x for y in list_of_lists for x in y]
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

```
python
names = ['James', 'Jokubus', 'Shaemus']
scores = [12, 33, 23]

{ name:score for name in names for score in scores}
{'James': 23, 'Jokubus': 23, 'Shaemus': 23}
```

```
l_ten = [x**3 for x in range(10)]
g_ten = (x**3 for x in range(10))
```

```
print(f"l_ten is a {type(l_ten)}")
l_ten is a <class 'list'>
```

```
print(f"l_ten prints as: {l_ten}")
l_ten prints as: [0, 1, 8, 27, 64, 125, 216, 343, 512, 729]
```

```
print(f"g_ten is a {type(g_ten)}")
g_ten is a <class 'generator'>
```

```
print(f"g_ten prints as: {g_ten}")
g_ten prints as: <generator object <genexpr> at 0x7f3704d52f68>
```

```
for x in g_ten:
    print(x)
```

- 0
- 1
- 8
- 27
- 64
- 125
- 216
- 343
- 512
- 729

## 1.2.3

```
g_ten[3]
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-6-e7b8f961aa33> in <module>()
      1
----> 2 g_ten[3]

TypeError: 'generator' object is not subscriptable
```

```
import sys
x = 10000000
l_big = [x for x in range(x)]
g_big = (x for x in range(x))

print( f"l_big is {sys.getsizeof(l_big)} bytes")
l_big is 859724472 bytes

print( f"g_big is {sys.getsizeof(g_big)} bytes")
g_big is 88 bytes
```

```
def square_them(numbers):
    for number in numbers:
        yield number * number


s = square_them(range(10000))

print(next(s))
0

print(next(s))
1

print(next(s))
4

print(next(s))
9
```

```
def counter(d):
    while True:
        d += 1
        yield d

c = counter(10)

print(next(c))
11

print(next(c))
12

print(next(c))
13
```

```
evens = (x*2 for x in range(5000000))
three_factors = (x//3 for x in evens if x%3 == 0)
titles = (f"this number is {x}" for x in three_factors)
capped = (x.title() for x in titles)

print(f"The first call to capped: {next(capped)}")
The first call to capped: This Number Is 0

print(f"The second call to capped: {next(capped)}")
The second call to capped: This Number Is 2

print(f"The third call to capped: {next(capped)}")
The third call to capped: This Number Is 4
```

```
a = 1
b = 2

def do_something(c):
    c = 3
    a = 4
    print(a)
    return c

b = do_something(b)
print(a + b)
```

## 理论背景

```
python
my_num = 13
my_num.to_bytes(8, 'little')
b'\r\x00\x00\x00\x00\x00\x00

```
class PrivatePublic():
    def _private_method(self):
        print('private')

    def public_method(self):
        # Call private
        self._private_method()
        # ... Do something else
```

```
class ClassyVariables():
    class_variable = 'Yellow'

    def __init__(self, color):
        self.instance_variable = color

red = ClassyVariables('Red')
blue = ClassyVariables('Blue')

red.instance_variable
'Red'

red.class_variable
'Yellow'

blue.class_variable
'Yellow'

blue.instance_variable
'Blue'
```

```
class Initialized():
    def __init__(self, n):
        self.count = n

    def increment_count(self):
        self.count += 1

initialized = Initialized(2)
initialized.count
2

initialized.increment_count()
initialized.count
3
```

```
class Represented():
    def __init__(self, n):
        self.n = n

    def __repr__(self):
        return f'Represented({self.n})'

    def __str__(self):
        return 'Object demonstrating __str__ and __repr__'

represented = Represented(13)

represented
Represented(13)

r = eval(represented.__repr__())
type(r)
__main__.Represented

r.n
13

str(represented)
'Object demonstrating __str__ and __repr__'

print(represented)
Object demonstrating __str__ and __repr__
```

```
class CompareMe():
    def __init__(self, score, time):
        self.score = score
        self.time = time

    def __lt__(self, O):
        """ Less than"""
        print('called __lt__')
        if self.score == O.score:
            return self.time > O.time
        return self.score < O.score

    def __le__(self, O):
        """Less than or equal"""
        print('called __le__')
        return self.score <= O.score

    def __eq__(self, O):
        """Equal"""
        print('called __eq__')
        return (self.score, self.time) == (O.score, O.time)

    def __ne__(self, O):
        """Not Equal"""
        print('called __ne__')
        return (self.score, self.time) != (O.score, O.time)

    def __gt__(self, O):
        """Greater Than"""
        print('called __gt__')
        if self.score == O.score:
            return self.time < O.time
        return self.score > O.score

    def __ge__(self, O):
        """Greater Than or Equal"""
        print('called __ge__')
        return self.score >= O.score
```

```
high_score   = CompareMe(100, 100)
mid_score    = CompareMe(50, 50)
mid_score_1  = CompareMe(50, 50)
low_time     = CompareMe(100, 25)
```

```
high_score > mid_score
called __gt__
True
```

```
high_score >= mid_score_1
called __ge__
True
```

```
high_score == low_time
called __eq__
False
```

```
mid_score == mid_score_1
called __eq__
True
```

```
low_time > high_score
called __gt__
True
```

## HUG

```
python
class ScoreMatters():
    def __init__(self, score):
        self.score = score

    def __lt__(self, 0):
        return self.score < 0

    def __eq__(self, 0):
        return self.score == 0

my_score = ScoreMatters(14)
my_score == 14.0
True

my_score < 15
True
```

```
class ImAllwaysBigger():
    def __gt__(self, O):
        return True

    def __ge__(self, O):
        return True

i_am_bigger = ImAllwaysBigger()
no_i_am_bigger = ImAllwaysBigger()

i_am_bigger > "Anything"
True

i_am_bigger > no_i_am_bigger
True

no_i_am_bigger > i_am_bigger
True

i_am_bigger > i_am_bigger
True
```

```
class MathMe():
    def __init__(self, value):
        self.value = value

    def __add__(self, O):
        return MathMe(self.value + O.value)

    def __sub__(self, O):
        return MathMe(self.value - O.value)

    def __mul__(self, O):
        return MathMe(self.value * O.value)

m1 = MathMe(3)
m2 = MathMe(4)
m3 = m1 + m2
m3.value
7

m4 = m1 - m3
m4.value
-4

m5 = m1 * m3
m5.value
21
```

```
class Person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

class Student(Person):
    def introduce_yourself(self):
        print(f'Hello, my name is {self.first_name}')


barb = Student('Barb', 'Shilala')
barb.first_name
'Barb'

barb.introduce_yourself()
Hello, my name is Barb
```

```
class Job():
    def run(self):
        print("I'm running")

class ExtractJob(Job):
    def extract(self, data):
        print('Extracting')

class TransformJob(Job):
    def transform(self, data):
        print('Transforming')

job_1 = ExtractJob()
job_2 = TransformJob()
for job in [job_1, job_2]:
    if isinstance(job, Job):
        job.run()

I'm running
I'm running
```

## A. 3. 1  施工总进度计划

```
class Parent():
    def run(self):
        print('I am a parent running carefully')
```

```
python
class Child(Parent):
    def run(self):
        print('I am a child running wild')
```

```
chile = Child()
chile.run()
I am a child running wild
```

```
python
class person():
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name


class student(person):
    def __init__(self, school_name, first_name, last_name):
        self.school_name = school_name
        super().__init__(first_name, last_name)

lydia = student('boxford', 'lydia', 'smith')
lydia.last_name
'smith'
```

```
class A():
    pass

class B(A):
    pass

class C(B):
    pass

c = C()
isinstance(c, B)
True

isinstance(c, A)
True
```

## Hugo

```
python
class A():
    def a_method(self):
        print(A's method)

class B():
    def b_method(self):
        print(B's method)

class C(A, B):
    pass

c = C()
c.a_method()
A's method

c.b_method()
B's method
```

## U.S. INCLUS

```
python
class Confuzed():
    def __init__(self, n):
        self.n = n
    def __add__(self, O):
        return self.n - O
```

```
class A():
    def say_hello(self):
        print('Hello from A')

    def say_goodbye(self):
        print('Goodbye from A')

class B(A):
    def say_goodbye(self):
        print('Goodbye from B')

b = B()
b.say_hello()
b.say_goodbye()
```

```
whales = [ 'Blue', 'Killer', 'Sperm', 'Humpback', 'Beluga', 'Bowhead' ]
```

## whales

```
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

```
python
return_value = whales.sort()
print(return_value)
```

None

```
sorted(whales)
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

```
python
sorted("Moby Dick")
[' ', 'D', 'M', 'b', 'c', 'i', 'k', 'o', 'y']
```

```
sorted(whales, reverse=True)
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

```
sorted(whales, key=lambda x: len(x))
['Blue', 'Sperm', 'Beluga', 'Killer', 'Bowhead', 'Humpback']
```

```
def beluga_first(item):
    if item == 'Bel嬰儿':
        return 1
    return len(item)

sorted(whales, key=beluga_first)
['Beluga', 'Blue', 'Sperm', 'Killer', 'Bowhead', 'Humpback']
```

```
python
class Food():
    def __init__(self, rating, name):
        self.rating = rating
        self.name = name

    def __repr__(self):
        return f'Food({self.rating}, {self.name})'

foods = [Food(3, 'Bannana'),
         Food(9, 'Orange'),
         Food(2, 'Tomato'),
         Food(1, 'Olive')]

foods
[Food(3, Bannana), Food(9, Orange), Food(2, Tomato), Food(1, Olive)]

sorted(foods, key=lambda x: x.rating)
[Food(1, Olive), Food(2, Tomato), Food(3, Bannana), Food(9, Orange)]
```

```
weights = {'Blue': 300000,
           'Killer': 12000,
           'Sperm': 100000,
           'Humpback': 78000,
           'Beluga':  3500,
           'Bowhead': 200000 }
```

```
for key in weights:
    print(key)
```

```
Blue
Killer
Sperm
Humpback
Beluga
Bowhead
```

```
sorted(weights)
['Beluga', 'Blue', 'Bowhead', 'Humpback', 'Killer', 'Sperm']
```

```
for key in sorted(weights):
    print(f'{key} {weights[key]}')
```

```
Beluga 3500
Blue 300000
Bowhead 200000
Humpback 78000
Killer 12000
Sperm 100000
```

```python
import pandas as pd
data = {'first': ['Dan', 'Barb', 'Bob'],
        'last': ['Huerando', 'Pousin', 'Smith'],
        'score': [0, 143, 99]}

df = pd.DataFrame(data)
df
```

| | first | last | score |
|---|-------|----------|-------|
| 0 | Dan | Huerando | 0 |
| 1 | Barb | Pousin | 143 |
| 2 | Bob | Smith | 99 |

```python
df.sort_values(by=['last','first'])
```

| | first | last | score |
|---|-------|----------|-------|
| 0 | Barb | Pousin | 143 |
| 1 | Bob | Smith | 99 |
| 2 | Dan | Huerando | 0 |

```python
read_me = open('/Users/kbehrman/.vimrc')
read_me
<_io.TextIOWrapper name='/Users/kbehrman/.vimrc' mode='r' encoding='UTF-8'>
```

```python
read_me.readline()
'set nocompatible\n'
```

```python
read_me.readline()
'filetype off\n'
```

```python
with open('/Users/kbehrman/.vimrc') as open_file:
    data = open_file.readlines()

data[0]
'set nocompatible\n'
```

```python
text = 'My intriguing story'

with open('/Users/kbehrman/my_new_file.txt', 'w') as open_file:
    open_file.write(text)
```

```
!ls /Users/kbehrman
Applications	Downloads	Movies	Public
Desktop	Google Drive	Music	my_new_file.txt
Documents	Library	Pictures	sample.json
```

```python
import json

with open('/Users/kbehrman/sample.json') as open_file:
    data = json.load(open_file)
```

```python
from datetime import datetime

dt = datetime(2022, 10, 1, 13, 59, 33, 10000)
dt
datetime.datetime(2022, 10, 1, 13, 59, 33, 10000)
```

```python
dt.year
2022
```

```python
dt.month
10
```

```python
dt.day
1
```

```python
dt.hour
13
```

```python
dt.minute
59
```

```python
dt.second
33
```

```python
dt.microsecond
10000
```

```python
datetime.now()
datetime.datetime(2021, 3, 7, 13, 25, 22, 984991)
```

```python
dt = datetime.strptime('1968-06-20', '%Y-%m-%d')
dt
datetime.datetime(1968, 6, 20, 0, 0)

dt.strftime('%m/%d/%y')
'06/20/68'
```

```python
from datetime import timedelta
delta = timedelta(days=3)

dt - delta
datetime.datetime(1968, 6, 17, 0, 0)
```

```python
from zoneinfo import ZoneInfo

dt = datetime(2032, 10, 14, 23, tzinfo=ZoneInfo("America/Jujuy"))
dt.tzname()
'-03'
```

```python
from datetime import date

date.today()
datetime.date(2021, 3, 7)
```

```python
captains = '''Ahab: ahab@pequod.com
            Peleg: peleg@pequod.com
            Ishmael: ishmael@pequod.com
            Herman: herman@acushnet.io
            Pollard: pollard@essex.me'''

import re
re.match("Ahab:", captains )
<re.Match object; span=(0, 5), match='Ahab:'>
```

```python
if re.match("Ahab:", captains ):
    print("We found Ahab")
We found Ahab
```

```python
if re.match("Peleg", captains):
    print("We found Peleg")
else:
    print("No Peleg found!")
No Peleg found!
```

```python
re.search("Peleg", captains)
<re.Match object; span=(22, 27), match='Peleg'>
```

```python
re.search("[A-Z][a-z]", captains)
<re.Match object; span=(0, 2), match='Ah'>
```

```python
re.search("[A-Za-z]+", captains)
<re.Match object; span=(0, 4), match='Ahab'>
```

```python
re.search("[A-Za-z]{7}", captains)
<re.Match object; span=(46, 53), match='Ishmael'>
```

```python
re.search("[a-z]+\@[a-z]+\.[a-z]+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

```python
re.search("\w\d\w", "His panic over Y2K was overwhelming.")
<re.Match object; span=(15, 18), match='Y2K'>
```

```python
re.search("\w+@\w+\.\w+", captains)
<re.Match object; span=(6, 21), match='ahab@pequod.com'>
```

```python
m = re.search("(\w+)\@(\w+)\.(\w+)", captains)
```

```python
print(f'Group  0 is {m.group(0)}')
Group  0 is ahab@pequod.com
```

```python
print(f'Group  1 is {m.group(1)}')
Group  1 is ahab
```

```python
print(f'Group  2 is {m.group(2)}')
Group  2 is pequod
```

```python
print(f'Group  3 is {m.group(3)}')
Group  3 is com
```

```python
m = re.search("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)

print(f'''
Email address: {m.group()}
Name:  {m.group("name")}
Secondary level domain: {m.group("SLD")}
Top level Domain: {m.group("TLD")}''')
```

```
Email address: ahab@pequod.com
Name:  ahab
Secondary level domain: pequod
Top level Domain: com
```

```python
re.findall("\w+\@\w+\.\w+", captains)
['ahab@pequod.com',
 'peleg@pequod.com',
 'ishmael@pequod.com',
 'herman@acushnet.io',
 'pollard@essex.me']
```

```python
re.findall("(?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)", captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]
```

```python
iterator = re.finditer("\w+@\w+\.\w+", captains)

print(f"An {type(iterator)} object is returned by finditer")
An <class 'callable_iterator'> object is returned by finditer

m = next(iterator)
f"""The first match, {m.group()} is processed
without processing the rest of the text"""
'The first match, ahab@pequod.com is processed
without processing the rest of the text'
```

```python
re.sub("\d", "#", "Your secret pin is 12345")
      'Your secret pin is #####'
```

```python
new_text = re.sub("(?P<name>\w+)@(?P<SLD>\w+)\.(?P<TLD>\w+)",
                    "\g<TLD>.\g<SLD>.\g<name>", captains)

print(new_text)
```

Ahab: com.pequod.ahab

Peleg: com.pequod.peleg

Ishmael: com.pequod.ishmael

Herman: io.acushnet.herman

Pollard: me.essex.pollard

```python
regex = re.compile("\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)")
regex
re.compile(r'\w+: (?P<name>\w+)\@(?P<SLD>\w+)\.(?P<TLD>\w+)', re.UNICODE)
```

```python
regex.match(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>
```

```python
regex.search(captains)
<re.Match object; span=(0, 21), match='Ahab: ahab@pequod.com'>
```

```python
regex.findall(captains)
[('ahab', 'pequod', 'com'),
 ('peleg', 'pequod', 'com'),
 ('ishmael', 'pequod', 'com'),
 ('herman', 'acushnet', 'io'),
 ('pollard', 'essex', 'me')]
```

```python
new_text = regex.sub("Ahoy \g<name>!", captains)
print(new_text)
Ahoy ahab!
Ahoy peleg!
Ahoy ishmael!
Ahoy herman!
Ahoy pollard!
```

```python
names = ['Rolly', 'Polly', 'Molly']
sorted_names = names.sort()
```

```python
year = 2022
month = 10
day = 14
hour = 12
minute = 59
second = 11
microsecond = 100
```

```python
dict([['name','Smuah'],['height',62]])
```

```python
df = pd.DataFrame({'Sample Size(mg)':[ 0.24, 2.34, 0.0234 ],
                    '%P':                          [40, 34, 12 ],
                    '%Q':                         [60, 66, 88 ]})
```

```python
df = pd.DataFrame([[ 0.24, 40, 60 ],
                   [ 2.34, 34, 66],
                   [0.0234, 12, 88 ]],
                   columns=[ 'Sample Size(mg) ', '%P', '%Q' ])
```

```python
df['Total Q'] = df['%Q']/df['Sample Size(mg)']
```

```python
df['Total Q'] = df.loc[:,'%Q']/df.loc[:,'Sample Size(mg)']
```

```python
df['Total Q'] = df.iloc[:,2]/df.iloc[:,0]
```

```python
fig, AX1, AX2 = plt.subplots(1, 2)
ax1.plot(data['X'], data['Y'])
ax2.plot(data['X'], data['Y1'])
fig.show()
```

```python
fig, (ax1, ax2) = plt.subplots(1, 2)
ax1.plot('X','Y', data=data)
ax2.plot('X','Y1', data=data)
fig.show()
```

```python
gutenberg.words('austen-emma.txt')
gutenberg.sents('austen-emma.txt')
gutenberg.paras('austen-emma.txt')
```

```python
alice = gutenberg.words('carroll-alice.txt')
alice['Alice']
```

```python
alice = gutenberg.words('carroll-alice.txt')
alice_r = []
for word in alice:
    if word not in string.punctuation:
        if word.lower() not in english_stopwords:
            alice_r.append(word)
alice_dist = nltk.FreqDist(alice_r)
alice_dist.tabulate(10)
```

```python
alice = Text(gutenberg.words('carroll-alice.txt'))
alice.similar('rabbit')
```

```python
nltk.download('names')
names = nltk.corpus.names
all_names = names.words('male.txt')
all_names.extend( names.words('female.txt') )
hamlet_w = gutenberg.words('shakespeare-hamlet.txt')
hamlet_names = []
for word in hamlet_w:
    if word in all_names:
        hamlet_names.append(word)

hamlet_dist = nltk.FreqDist(hamlet_names)
hamlet_dist.most_common(5)
```

uniform
uniform
uniform
uniform
uniform
uniform
uniform