

# 使用ChatGPT / GPT-4进行Python 3数据可视化

O. CAMPESATO

MLI 生成式AI系列

# 许可证、免责声明和有限保证

购买或使用本书及随附文件（即“作品”），即表示您同意本许可证授予使用其中包含内容的许可，包括光盘，但不赋予您对书中/光盘中任何文本内容的所有权，或对其中包含的任何信息或产品的所有权。*未经出版商书面同意，本许可证不允许将作品上传到互联网或任何类型的网络上。* 对其中包含的任何文本、代码、模拟、图像等的复制或传播，仅限于并受制于各自产品的许可条款，必须从出版商或内容所有者等处获得许可，才能以任何媒体复制或网络传输作品中包含的任何部分文本材料。

MERCURY LEARNING AND INFORMATION（“MLI”或“出版商”）以及任何参与随附光盘、随附算法、代码或计算机程序（“软件”）以及作品的任何随附网站或软件的创建、编写或制作的人，均无法且不保证使用作品内容可能获得的性能或结果。作者、开发者和出版商已尽最大努力确保本包中包含的文本材料和/或程序的准确性和功能性；但是，我们不对这些内容或程序的性能做出任何明示或暗示的保证。作品按“原样”出售，不附带任何保证（制造本书所用材料的缺陷或工艺问题除外）。

任何随附内容的作者、开发者和出版商，以及任何参与本作品的编写、制作和制造的人，均不对因使用（或无法使用）本出版物中包含的算法、源代码、计算机程序或文本材料而引起的任何类型的损害负责。这包括但不限于因使用本作品而产生的收入或利润损失，或其他附带的、物理的或后果性损害。

在发生任何类型索赔的情况下，唯一的补救措施明确限于更换书籍和/或光盘，且仅由出版商自行决定。“暗示保证”和某些“排除条款”因州而异，可能不适用于本产品的购买者。

*本书的随附文件可通过写信至 info@merclearning.com 联系出版商获取。*

# 使用ChatGPT / GPT-4进行Python 3数据可视化

Oswald Campesato

MERCURY LEARNING AND INFORMATION
波士顿，马萨诸塞州

版权所有 ©2024 MERCURY LEARNING AND INFORMATION。
DeGruyter Inc. 旗下品牌。保留所有权利。

未经出版商事先书面许可，不得以任何方式复制本出版物、其部分内容或任何随附软件，不得将其存储在任何类型的检索系统中，也不得以任何方式、媒体、电子显示或机械显示进行传输，包括但不限于影印、录音、互联网发布或扫描。

出版商：David Pallai
MERCURY LEARNING AND INFORMATION
121 High Street, 3rd Floor
Boston, MA 02110
info@merclearning.com
www.merclearning.com
800-232-0223

O. Campesato. *使用ChatGPT / GPT-4进行Python 3数据可视化*。
ISBN: 978-1-50152-232-1

出版商承认并尊重公司、制造商和开发者使用的所有标识，作为区分其产品的一种方式。本书中提到的所有品牌名称和产品名称均为其各自公司的商标或服务标志。任何遗漏或误用（任何形式的）服务标志或商标等，均非意图侵犯他人财产。

美国国会图书馆控制号：2023947157
232425321 本书在美国印刷于无酸纸上。

我们的书名可供机构、公司等采用、许可或批量购买。如需更多信息，请联系客户服务部，电话：800-232-0223（免费）。

我们所有的书名均可在 academiccourseware.com 和其他数字供应商处以数字格式获取。*随附文件（代码清单）* 可通过联系 info@merclearning.com 获取。MERCURY LEARNING AND INFORMATION 对购买者的唯一义务是更换光盘，基于材料缺陷或工艺问题，而非基于产品的操作或功能。

> 我谨将此书献给我的父母
> – 愿此书为他们的生活带来欢乐与幸福。

# 目录

前言

xv

# 第1章：Python简介

1

- Python工具
  - easy_install 和 pip
  - virtualenv
  - IPython
- Python安装
- 设置PATH环境变量（仅限Windows）
- 在您的机器上启动Python
  - Python交互式解释器
- Python标识符
- 行、缩进和多行注释
- Python中的引号和注释
- 将代码保存在模块中
- Python中的一些标准模块
- help() 和 dir() 函数
- 编译时和运行时代码检查
- 简单数据类型
- 使用数字
  - 使用其他进制
  - chr() 函数
  - round() 函数
  - 格式化数字
- 使用分数
- Unicode 和 UTF-8
- 使用Unicode
- 使用字符串
  - 比较字符串
  - 格式化字符串
- 字符串切片和拼接 17
- 测试数字和字母字符 18
- 在其他字符串中搜索和替换字符串 19
- 移除前导和尾随字符 20
- 打印不带换行符的文本 21
- 文本对齐 22
- 使用日期 22
- 将字符串转换为日期 23
- Python中的异常处理 24
- 处理用户输入 25
- 命令行参数 27
- 总结 28

# 第2章：NumPy简介 29

- 什么是NumPy？ 29
- 有用的NumPy特性 30
- 什么是NumPy数组？ 30
- 使用循环 31
- 向数组追加元素（1） 32
- 向数组追加元素（2） 32
- 乘法列表和数组 33
- 将列表中的元素加倍 34
- 列表和指数 34
- 数组和指数 35
- 数学运算和数组 35
- 使用向量的“–1”子范围 36
- 使用数组的“–1”子范围 36
- 其他有用的NumPy方法 37
- 数组和向量运算 38
- NumPy和点积（1） 38
- NumPy和点积（2） 39
- NumPy和向量长度 40
- NumPy和其他运算 41
- NumPy和reshape()方法 41
- 计算均值和标准差 42
- 均值和标准差的代码示例 43
- 截尾均值和加权均值 44
- 使用平面中的直线（可选） 45
- 使用NumPy和Matplotlib绘制随机点 48
- 使用NumPy和Matplotlib绘制二次曲线 49
- 什么是线性回归？ 50
- 什么是多元分析？ 50
- 非线性数据集怎么办？ 51
- MSE（均方误差）公式 52
- 其他误差类型 52
- 非线性最小二乘法 53
- 手动计算MSE 53
- 在NumPy中找到最佳拟合线 54
- 通过逐次逼近计算MSE（1） 55
- 通过逐次逼近计算MSE（2） 58
- Google Colaboratory 60
- 在Google Colaboratory中上传CSV文件 61
- 总结 62

# 第3章：Pandas和数据可视化 63

- 什么是Pandas？ 63
- Pandas DataFrame 64
- DataFrame和数据清洗任务 64
- Pandas DataFrame示例 64
- 描述Pandas DataFrame 66
- Pandas布尔DataFrame 68
- 转置Pandas DataFrame 69
- Pandas DataFrame和随机数 70
- 将分类数据转换为数值数据 71
- 在Pandas中匹配和拆分字符串 75
- 在Pandas中合并和拆分列 77
- 组合Pandas DataFrame 79
- 使用Pandas DataFrame进行数据操作 80
- 使用Pandas DataFrame进行数据操作（2） 81
- 使用Pandas DataFrame进行数据操作（3） 82
- Pandas DataFrame和CSV文件 83
- Pandas DataFrame和Excel电子表格 86
- 在DataFrame中选择、添加和删除列 87
- 处理Pandas中的异常值 89
- Pandas DataFrame和散点图 90
- Pandas DataFrame和简单统计 91
- 在Pandas中查找重复行 92
- 在Pandas中查找缺失值 95
- 在Pandas中排序DataFrame 97
- 在Pandas中使用groupby() 98
- 使用titanic.csv数据集进行聚合操作 100
- 在Pandas中使用apply()和mapapply() 102
- Pandas中有用的单行命令 105
- 什么是Texthero？ 107
- Pandas中的数据可视化 107
- 总结 109

## 第四章：Pandas 与 SQL

Pandas 与数据可视化

Pandas 与条形图

Pandas 与水平堆叠条形图

Pandas 与垂直堆叠条形图

Pandas 与非堆叠面积图

Pandas 与堆叠面积图

什么是 Fugue？

MySQL、SQLAlchemy 与 Pandas

什么是 SQLAlchemy？

通过 SQLAlchemy 读取 MySQL 数据

将 SQL 数据从 Pandas 导出到 Excel

MySQL 与 Connector/Python

建立数据库连接

从数据库表中读取数据

创建数据库表

将 Pandas 数据写入 MySQL 表

在 Pandas 中读取 XML 数据

在 Pandas 中读取 JSON 数据

处理基于 JSON 的数据

Python 字典与 JSON

Python、Pandas 与 JSON

Pandas 与正则表达式（可选）

什么是 SQLite？

SQLite 特性

SQLite 安装

创建数据库和表

插入、选择和删除表数据

执行 SQL 文件

删除表和数据库

将 CSV 数据加载到 sqlite 表中

Python 与 SQLite

连接到 sqlite3 数据库

在 sqlite3 数据库中创建表

在 sqlite3 表中插入数据

从 sqlite3 表中选择数据

从 sqlite3 表填充 Pandas DataFrame

使用 sqlite3 表数据绘制直方图（1）

使用 sqlite3 表数据绘制直方图（2）

使用 sqlite3 工具

SQLiteStudio 安装

DB Browser for SQLite 安装

SQLiteDict（可选）

使用 Beautiful Soup

解析 HTML 网页

Beautiful Soup 与 Pandas 151

Beautiful Soup 与实时 HTML 网页 153

总结 154

## 第五章：Matplotlib 与可视化 157

什么是数据可视化？ 158

数据可视化的类型 159

什么是 Matplotlib？ 159

Matplotlib 样式 160

显示属性值 161

Matplotlib 中的颜色值 162

Matplotlib 中的立方数 163

Matplotlib 中的水平线 163

Matplotlib 中的斜线 164

Matplotlib 中的平行斜线 165

Matplotlib 中的点网格 166

Matplotlib 中的虚线网格 167

Matplotlib 中的两条线和图例 168

在 Matplotlib 中加载图像 169

Matplotlib 中的棋盘格 170

Matplotlib 中的随机数据点 171

Matplotlib 中的一组线段 172

在 Matplotlib 中绘制多条线 173

Matplotlib 中的三角函数 174

Matplotlib 中的直方图 174

使用 sqlite3 表数据绘制直方图 175

在 Matplotlib 中绘制条形图 177

在 Matplotlib 中绘制饼图 178

Matplotlib 中的热力图 179

将绘图保存为 PNG 文件 180

使用 SweetViz 181

使用 Skimpy 182

Matplotlib 中的 3D 图表 183

使用 MPLFINANCE 绘制金融数据 184

使用 Sqlite3 数据绘制图表和图形 185

总结 187

## 第六章：Seaborn 数据可视化 189

使用 Seaborn 189

Seaborn 的特性 190

Seaborn 数据集名称 190

Seaborn 内置数据集 191

Seaborn 中的鸢尾花数据集 192

Seaborn 中的泰坦尼克号数据集 193

从 Seaborn 泰坦尼克号数据集中提取数据（1） 193

从 Seaborn 泰坦尼克号数据集中提取数据（2） 196

在 Seaborn 中可视化 Pandas 数据集 198

Seaborn 热力图 199

Seaborn 配对图 201

什么是 Bokeh？ 203

Scikit-Learn 简介 205

Scikit-learn 中的数字数据集 206

Scikit-Learn 中的鸢尾花数据集 209

Scikit-Learn、Pandas 与鸢尾花数据集 211

Seaborn 高级主题 213

总结 215

## 第七章：ChatGPT 与 GPT-4 217

什么是生成式 AI？ 217

生成式 AI 的重要特性 218

生成式 AI 中的流行技术 218

生成式 AI 的独特之处 218

对话式 AI 与生成式 AI 219

主要目标 219

应用 219

使用的技术 220

训练与交互 220

评估 220

数据要求 220

DALL-E 是生成式 AI 的一部分吗？ 220

ChatGPT-3 和 GPT-4 是生成式 AI 的一部分吗？ 221

DeepMind 222

DeepMind 与游戏 222

游戏选手（PoG） 223

OpenAI 223

Cohere 224

Hugging Face 224

Hugging Face 库 224

Hugging Face 模型中心 225

AI21 225

InflectionAI 225

Anthropic 226

什么是提示工程？ 226

提示与补全 227

提示的类型 227

指令提示 228

反向提示 228

系统提示与代理提示 228

什么是 ChatGPT？ 232

ChatGPT：GPT-3 的“增强版”？ 232

ChatGPT：谷歌的“红色警报” 233

ChatGPT 与谷歌搜索 233

ChatGPT 自定义指令 234

移动设备和浏览器上的 ChatGPT 234

ChatGPT 与提示 235

GPTBot 235

ChatGPT Playground 236

插件、代码解释器和代码低语者 236

插件 236

高级数据分析 237

高级数据分析与 Claude-2 238

代码低语者 238

检测生成的文本 239

对 ChatGPT 的担忧 240

代码生成与危险话题 240

ChatGPT 的优势与劣势 241

ChatGPT 的示例查询和响应 241

ChatGPT 与医疗诊断 243

ChatGPT 的替代品 244

谷歌 Bard 244

YouChat 245

Inflection 的 Pi 245

机器学习与 ChatGPT 245

什么是 InstructGPT？ 246

VizGPT 与数据可视化 247

什么是 GPT-4？ 248

GPT-4 与考试成绩 248

GPT-4 参数 249

GPT-4 微调 249

ChatGPT 和 GPT-4 的竞争对手 250

Bard 250

CoPilot (OpenAI/Microsoft) 251

Codex (OpenAI) 251

Apple GPT 252

PaLM-2 252

Med-PaLM M 252

Claude-2 252

Llama-2 253

如何下载 Llama-2 253

Llama-2 架构特性 254

微调 Llama-2 254

GPT-5 何时可用？ 255

总结 255

## 第八章：ChatGPT 与数据可视化

使用图表和图形

- 条形图
- 饼图
- 折线图
- 热力图
- 直方图
- 箱线图
- 帕累托图
- 雷达图
- 树状图
- 瀑布图

使用 Matplotlib 绘制折线图

使用 Matplotlib 绘制饼图

使用 Matplotlib 绘制箱线图

使用 Matplotlib 进行时间序列可视化

使用 Matplotlib 绘制堆叠条形图

使用 Matplotlib 绘制环形图

使用 Matplotlib 绘制 3D 曲面图

使用 Matplotlib 绘制径向图或蜘蛛图

Matplotlib 的等高线图

向量场的流线图

向量场的箭头图

极坐标图

使用 Seaborn 绘制条形图

使用 Seaborn 绘制带回归线的散点图

使用 Seaborn 绘制相关矩阵热力图

使用 Seaborn 绘制直方图

使用 Seaborn 绘制小提琴图

使用 Seaborn 绘制配对图

使用 Seaborn 绘制分面网格

层次聚类

群集图

双变量数据的联合图

因子化视图的点图

Seaborn 的核密度估计图

Seaborn 的脊线图

总结

索引

## 前言

## 本书的主要价值主张是什么？

本书旨在向读者展示 Python 3 编程的概念和数据可视化的艺术。第一章介绍了 Python 的基础知识，涵盖了从基本数据类型、循环和函数到更高级的构造（如字典、集合和矩阵）的广泛主题。在第二章中，重点转向 NumPy 及其强大的数组操作，进而引入使用 Matplotlib 等著名库进行数据可视化的世界。第六章包含了 Seaborn 丰富的可视化工具，提供了对鸢尾花和泰坦尼克号等数据集的见解。此外，本书还涵盖了其他可视化工具和技术，包括 SVG 图形、用于动态可视化的 D3 等。第七章介绍了 ChatGPT 和 GPT-4 的主要功能以及它们的一些竞争对手。第八章包含使用 ChatGPT 进行数据可视化的示例，例如基于数据集（例如泰坦尼克号数据集）的图表和图形。从基础的 Python 概念到数据可视化的复杂细节，本书是初学者和经验丰富的专业人士的综合资源。

## 目标读者

本书主要面向那些使用过 Python 并有兴趣学习如何使用 Python 库实现图形效果的读者。本书也旨在面向具有不同年龄和多样化背景的国际读者群体。因此，本书使用标准英语，而非可能让这些读者感到困惑的口语化表达。本书为预期读者提供舒适且有意义的学习体验。

## 为什么代码示例主要使用 Python？

大多数代码示例都很简短（通常不超过一页，有时甚至不到半页），如果需要，你可以轻松快速地将代码复制粘贴到新的 Jupyter notebook 中。对于引用 CSV 文件的 Python 代码示例，你无需在相应的 Jupyter notebook 中添加任何额外代码来访问该 CSV 文件。此外，代码示例执行速度快，因此你无需使用 Google Colaboratory 提供的免费 GPU。

如果你确实决定使用 Google Colaboratory，可以轻松地将 Python 代码复制粘贴到 notebook 中，也可以使用上传功能上传现有的 Jupyter notebook。请记住以下要点：如果 Python 代码引用了 CSV 文件，请确保在 Google Colaboratory 中相应的 Jupyter notebook 中包含适当的代码片段（详情可在线获取）以访问该 CSV 文件。

## 为什么本书包含 Sklearn 内容？

首先，请记住本书中的 Sklearn 内容是极简的，因为本书并非关于机器学习。其次，Sklearn 内容位于第 6 章，在那里你将学习一些 Sklearn 内置数据集。如果你决定深入研究机器学习，你将已经接触过 Sklearn 的某些方面。

## 如何充分利用本书

有些程序员从文字描述中学习效果好，有些则从示例代码（且是大量代码）中学习效果好，这意味着没有一种单一的风格能适用于所有人。

此外，有些程序员想先运行代码，看看它的作用，然后再回到代码深入研究细节（而另一些人则采用相反的方法）。

因此，本书包含各种类型的代码示例：有些简短，有些较长，还有一些代码示例是在早期代码示例的基础上“构建”起来的。

## 阅读本书需要了解什么？

当前掌握 Python 3.x 知识是最有帮助的技能。了解其他编程语言（如 Java）也可能有帮助，因为可以接触到编程概念和结构。

你掌握的技术知识越少，就需要越勤奋才能理解本书涵盖的各种主题。
至于非技术技能，重要的是要有强烈的学习数据可视化的愿望，以及阅读和理解代码示例的动力和自律性。

## 配套文件是否消除了阅读本书的必要性？

配套文件包含所有代码示例，可以为你节省手动将代码输入文本文件这一容易出错过程的时间和精力。此外，有时你可能无法轻松访问配套光盘。而且，书中的代码示例提供了配套文件中没有的解释。

## 本书是否包含生产级代码示例？

本书中代码示例的主要目的是向你展示基于 Python 的数据可视化库。清晰性比编写更紧凑但更难理解（且可能更容易出错）的代码具有更高的优先级。如果你决定在生产网站中使用本书中的任何代码，你应该像对待代码库的其他部分一样，对该代码进行同样严格的分析。

## 如何设置命令 shell？

如果你是 Mac 用户，有三种方法可以做到。第一种方法是使用 Finder 导航到“应用程序”>“实用工具”，然后双击“实用工具”应用程序。接下来，如果你已经有一个可用的命令 shell，可以通过输入以下命令启动一个新的命令 shell：

```
open /Applications/Utilities/Terminal.app
```

Mac 用户的第二种方法是在已经可见的命令 shell 中，只需在该命令 shell 中点击 command+n，即可在 MacBook 上打开一个新的命令 shell，你的 Mac 将启动另一个命令 shell。
如果你是 PC 用户，可以安装模拟 bash 命令的 Cygwin（开源 https://cygwin.com/），或使用其他工具包，如 MKS（商业产品）。请阅读描述下载和安装过程的在线文档。请注意，如果自定义别名定义在主启动文件（如 .bash_login）以外的文件中，则不会自动设置。

## 配套文件

本书中的所有代码示例和图表均可通过向出版商发送邮件至 info@merclearning.com 获取。

## 读完本书后的“下一步”是什么？

这个问题的答案差异很大，主要因为答案在很大程度上取决于你的目标。如果你主要对自然语言处理感兴趣，那么你可以学习更高级的概念，如注意力机制、Transformer 和 BERT 相关模型。

如果你主要对机器学习感兴趣，机器学习的一些子领域，如深度学习和强化学习（以及深度强化学习），可能会吸引你。幸运的是，有许多可用的资源，你可以通过互联网搜索这些资源。还有一点：你需要学习的机器学习方面取决于你是谁：机器学习工程师、数据科学家、经理、学生或软件开发人员的需求都是不同的。

O. Campesato
2023年12月

# 第 1 章

# Python 简介

本章包含 Python 的简介，包括有关安装模块的有用工具、基本结构以及如何处理一些数据类型的信息。
本章的第一部分涵盖如何安装 Python、一些环境变量以及如何使用解释器。你将看到代码示例，以及如何将代码保存在文本文件中，然后从命令行启动它们。本章的第二部分向你展示如何处理简单数据类型，如数字、分数和字符串。本章的最后一部分讨论异常以及如何在脚本中使用它们。

> 注意：本书中的 Python 文件适用于 Python 3.x。

## Python 工具

适用于 Windows、Linux 和 Mac 的 Anaconda Python 发行版可从 http://continuum.io/downloads 下载。
Anaconda 非常适合 numpy 和 scipy 等模块，如果你是 Windows 用户，Anaconda 似乎是更好的选择。

### easy_install 和 pip

当你需要安装 Python 模块时，easy_install 和 pip 都易于使用。每当你需要安装一个模块（本书中有很多）时，使用 easy_install 或 pip，语法如下：

```
easy_install <module-name>
pip install <module-name>
```

> 注意：基于 Python 的模块更容易安装，而用 C 编写的模块通常更快，但在安装方面更困难。

### virtualenv

`virtualenv` 工具使你能够创建隔离的 Python 环境，其主页位于 http://www.virtualenv.org/en/latest/virtualenv.html。`virtualenv` 解决了为不同应用程序保留正确的依赖关系和版本（以及间接的权限）的问题。如果你是 Python 新手，你现在可能不需要 `virtualenv`，但请记住这个工具。

### IPython

另一个非常好的工具是 IPython（它获得了 Jolt 奖），其主页位于 http://ipython.org/install.html。IPython 的两个非常好的特性是制表符扩展和“?”（文本辅助）。制表符扩展的一个示例如下所示：

```
python
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec  7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.

IPython 0.13.2 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.

In [1]: di
%dirs  dict  dir  divmod
```

在前面的会话中，如果你输入字符 `di`，IPython 会响应以下行，其中包含所有以字母 `di` 开头的函数：

```
%dirs  dict  dir  divmod
```

如果你输入一个问号（“?”），IPython 会提供文本辅助，其第一部分如下：

```
IPython -- An enhanced Interactive Python
=========================================

IPython offers a combination of convenient shell features,
special commands and a history mechanism for both input
(command history) and output (results caching, similar
to Mathematica). It is intended to be a fully compatible
replacement for the standard Python interpreter, while
offering vastly improved functionality and flexibility.
```

## PYTHON 安装

在下载任何内容之前，请先检查您的计算机上是否已安装 Python（如果您使用的是 MacBook 或 Linux 机器，这很有可能），方法是在命令 shell 中输入以下命令：

```
python -V
```

本书中使用的 MacBook 的输出如下：

```
Python 3.9.1
```

> 注意
请在您的计算机上安装 Python 3.9（或尽可能接近此版本），以便您拥有与本书中用于测试 Python 文件的相同版本的 Python。

如果您需要在计算机上安装 Python，请导航到 Python 主页并选择下载链接，或直接导航到此网站：

```
http://www.python.org/download/
```

此外，Windows 用户可以使用 PythonWin，其主页在此：

```
http://www.cgl.ucsf.edu/Outreach/pc204/pythonwin.html
```

使用任何可以创建、编辑和保存 Python 脚本的文本编辑器，并将它们保存为纯文本文件（不要使用 Microsoft Word）。在您的计算机上安装并配置好 Python 后，您就可以开始使用本书中的 Python 脚本了。

### 设置 PATH 环境变量（仅限 Windows）

PATH 环境变量指定了一个目录列表，当您从命令行指定可执行程序时，系统会搜索这些目录。以下 URL 提供了一个有用的指南，用于设置您的环境，以便 Python 可执行文件在每个命令 shell 中都可用：

```
http://www.blog.pythonlibrary.org/2011/11/24/python-101-setting-up-python-on-windows/
```

### 在您的计算机上启动 Python

启动 Python 有三种不同的方式：

- 使用 Python 交互式解释器。
- 从命令行启动 Python 脚本。
- 使用 IDE。

下一节将向您展示如何从命令行启动 Python 解释器，本章后面您将学习如何从命令行启动脚本以及了解 IDE。

> 注意：本书的重点是从命令行启动 Python 脚本或在 Python 解释器中输入代码。

#### Python 交互式解释器

通过打开命令 shell并输入以下命令，从命令行启动交互式解释器：

```
python
```

您将看到以下提示符（或类似的内容）：

```
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec 7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

现在在提示符处输入表达式 2 + 7：

```
>>> 2 + 7
```

Python 显示以下结果：

```
9
>>>
```

按 `ctrl-d` 退出 Python shell。
您可以通过在命令行中输入“python”一词来启动任何 Python 脚本。例如，如果您有一个包含命令的脚本 `myscript.py`，请按如下方式启动该脚本：

```
python myscript.py
```

作为一个简单的示例，假设脚本 `myscript.py` 包含以下代码：

```
print('Hello World from Python')
print('2 + 7 = ', 2+7)
```

当您启动上述脚本时，您将看到以下输出：

```
Hello World from Python
2 + 7 = 9
```

## PYTHON 标识符

*标识符*是变量、函数、类、模块或其他 Python 对象的名称，有效的标识符符合以下规则：

- 以字母 A 到 Z 或 a 到 z 或下划线 (_) 开头
- 后跟零个或多个字母、下划线和数字 (0 到 9)

> **注意** *Python 标识符不能包含 @、$ 和 % 等字符。*

Python 是一种区分大小写的语言，因此 `Abc` 和 `abc` 在 Python 中是不同的标识符。此外，Python 具有以下命名约定：

- 类名以大写字母开头，所有其他标识符以小写字母开头
- 初始下划线用于私有标识符。
- 两个初始下划线用于强私有标识符。

具有两个初始下划线和两个尾随下划线字符的 Python 标识符表示语言定义的特殊名称。

## 行、缩进和多行注释

与其他编程语言（如 Java 或 Objective-C）不同，Python 使用缩进而不是花括号来表示代码块。代码块中的缩进必须一致，如下所示：

```
if True:
    print("ABC")
    print("DEF")
else:
    print("ABC")
    print("DEF")
```

Python 中的多行语句可以以换行符或反斜杠 ("") 字符结束，如下所示：

```
total = x1 + \
        x2 + \
        x3
```

显然，您可以将 `x1`、`x2` 和 `x3` 放在同一行，因此没有理由使用三行分开；但是，此功能在您需要添加一组无法放在单行中的变量时可用。
您可以通过使用分号 (";") 分隔每个语句来在一行中指定多个语句，如下所示：

```
a=10; b=5; print(a); print(a+b)
```

上述代码片段的输出如下：

```
10
15
```

> **注意** *在 Python 中不鼓励使用分号和续行符。*

## PYTHON 中的引号和注释

Python 允许使用单引号 (')、双引号 (") 和三引号 (''' 或 """) 表示字符串字面量，前提是它们在字符串的开头和结尾匹配。您可以使用三引号表示跨越多行的字符串。以下示例是合法的 Python 字符串：

```
word = 'word'
line = "This is a sentence."
para = """This is a paragraph. This paragraph contains
more than one sentence."""
```

以字母“r”（代表“原始”）开头的字符串字面量将所有内容视为字面字符，并“转义”元字符的含义，如下所示：

```
a1 = r'\n'
a2 = r'\r'
a3 = r'\t'
print('a1:',a1,'a2:',a2,'a3:',a3)
```

上述代码块的输出如下：

```
a1: \n a2: \r a3: \t
```

您可以在一对双引号中嵌入单引号（反之亦然）以显示单引号或双引号。实现相同结果的另一种方法是在单引号或双引号前加上反斜杠 (“\”) 字符。以下代码块说明了这些技术：

```
b1 = '"'
b2 = "'"
b3 = '\''
b4 = """
print('b1:',b1,'b2:',b2)
print('b3:',b3,'b4:',b4)
```

上述代码块的输出如下：

```
b1: ' b2: "
b3: ' b4: "
```

不在字符串字面量中的井号 (#) 是表示注释开始的字符。此外，# 之后直到物理行尾的所有字符都是注释的一部分（并被 Python 解释器忽略）。考虑以下代码块：

```
#!/usr/bin/python
# First comment
print("Hello, Python!")  # second comment
```

这将产生以下结果：

```
Hello, Python!
```

注释可以位于语句或表达式之后的同一行：

```
name = "Tom Jones" # This is also comment
```

您可以按如下方式注释多行：

```
# This is comment one
# This is comment two
# This is comment three
```

Python 中的空行是仅包含空白字符、注释或两者的行。

## 将代码保存在模块中

之前您已经了解了如何从命令行启动 Python 解释器，然后输入命令。但是，您在 Python 解释器中输入的所有内容仅对当前会话有效：如果您退出解释器然后再次启动解释器，您之前的定义将不再有效。幸运的是，Python 允许您将代码存储在文本文件中，如下一节所述。

Python 中的*模块*是包含 Python 语句的文本文件。在上一节中，您了解了解释器如何让您测试定义仅对当前会话有效的代码片段。如果您想保留代码片段和其他定义，请将它们放在文本文件中，以便您可以在解释器之外执行该代码。

当模块首次被导入时，Python 程序中最外层的语句从上到下执行，这将设置其变量和函数。

Python 模块可以直接从命令行运行，如下所示：

```
python first.py
```

作为示例，将以下两个语句放入名为 first.py 的文本文件中：

```
x = 3
print(x)
```

现在输入以下命令：

```
python first.py
```

上述命令的输出为 3，这与从解释器执行上述代码相同。

当一个模块被直接运行时，特殊变量 `__name__` 会被设置为 `__main__`。你经常会看到模块中出现以下类型的代码：

```
if __name__ == '__main__':
    # do something here
    print('Running directly')
```

前面的代码片段使 Python 能够判断一个模块是从命令行启动的，还是被导入到另一个模块中的。

## PYTHON 中的一些标准模块

Python 标准库提供了许多可以简化你自身脚本的模块。标准库模块列表位于 http://www.python.org/doc/。
一些最重要的模块包括 `cgi`、`math`、`os`、`pickle`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib`。
本书中的代码示例使用了 `math`、`os`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib` 模块。你需要导入这些模块才能在代码中使用它们。例如，以下代码块展示了如何导入 4 个标准 Python 模块：

```
import datetime
import re
import sys
import time
```

本书中的代码示例会导入前面提到的一个或多个模块，以及其他 Python 模块。

## help() 和 dir() 函数

在互联网上搜索与 Python 相关的主题通常会返回许多包含有用信息的链接。或者，你可以查看官方 Python 文档网站：docs.python.org。
此外，Python 提供了可以从解释器访问的 `help()` 和 `dir()` 函数。`help()` 函数显示文档字符串，而 `dir()` 函数显示已定义的符号。
例如，如果你输入 `help(sys)`，你将看到 `sys` 模块的文档，而 `dir(sys)` 则显示已定义符号的列表。
在解释器中输入以下命令以显示 Python 中与字符串相关的方法：

```
>>> dir(str)
```

前面的命令生成以下输出：

```
['__add__', '__class__', '__contains__', '__delattr__',
'__doc__', '__eq__', '__format__', '__ge__',
'__getattribute__', '__getitem__', '__getnewargs__', '__getslice__', '__gt__', '__hash__', '__init__', '__le__',
'__len__', '__lt__', '__mod__', '__mul__', '__ne__',
'__new__', '__reduce__', '__reduce_ex__', '__repr__',
'__rmod__', '__rmul__', '__setattr__', '__sizeof__',
'__str__', '__subclasshook__', '_formatter_field_name_split', '_formatter_parser', 'capitalize', 'center',
'count', 'decode', 'encode', 'endswith', 'expandtabs',
'find', 'format', 'index', 'isalnum', 'isalpha', 'isdigit',
'islower', 'isspace', 'istitle', 'isupper', 'join',
'ljust', 'lower', 'lstrip', 'partition', 'replace',
'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit',
'rstrip', 'split', 'splitlines', 'startswith', 'strip',
'swapcase', 'title', 'translate', 'upper', 'zfill']
```

前面的列表为你提供了一个内置函数的汇总“转储”（包括本章后面讨论的一些函数）。虽然 `max()` 函数显然返回其参数的最大值，但其他函数（如 `filter()` 或 `map()`）的目的并不立即显而易见（除非你在其他编程语言中使用过它们）。前面的列表为你提供了一个起点，可以进一步了解本章未讨论的各种 Python 内置函数。

请注意，虽然 `dir()` 不列出内置函数和变量的名称，但你可以从标准模块 `__builtin__` 中获取此信息，该模块会自动以 `__builtins__` 的名称导入：

```
>>> dir(__builtins__)
```

以下命令向你展示如何获取有关某个函数的更多信息：

```
help(str.lower)
```

前面命令的输出如下：

```
Help on method_descriptor:

lower(...)
    S.lower() -> string

    Return a copy of the string S converted to lowercase.
(END)
```

当你需要有关特定函数或模块的更多信息时，请查阅在线文档，并尝试使用 `help()` 和 `dir()`。

## 编译时和运行时代码检查

Python 执行一些编译时检查，但大多数检查（包括类型、名称等）是*延迟*到代码执行时才进行的。因此，如果你的 Python 代码引用了一个不存在的用户定义函数，代码将成功编译。事实上，*只有*当代码执行路径引用了不存在的函数时，代码才会因异常而失败。

作为一个简单的例子，考虑以下函数 `myFunc`，它引用了一个名为 `DoesNotExist` 的不存在函数：

```
def myFunc(x):
    if x == 3:
        print(DoesNotExist(x))
    else:
        print('x: ', x)
```

前面的代码只有在 `myFunc` 函数接收到值 3 时才会失败，之后 Python 会引发错误。

在第 2 章中，你将学习如何定义和调用用户定义函数，以及 Python 中局部变量与全局变量之间区别的解释。

既然你已经理解了一些基本概念（例如如何使用 Python 解释器）以及如何启动你的自定义模块，下一节将讨论原始数据类型。

## 简单数据类型

Python 支持原始数据类型，例如数字（整数、浮点数和指数）、字符串和日期。Python 还支持更复杂的数据类型，例如列表（或数组）、元组和字典，所有这些都将在第 3 章中讨论。接下来的几节将讨论一些 Python 原始数据类型，以及展示如何对这些数据类型执行各种操作的代码片段。

## 处理数字

Python 提供了算术运算来以类似于其他编程语言的直接方式操作数字。以下示例涉及整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

以下示例将数字赋给两个变量并计算它们的乘积：

```
>>> x = 4
>>> y = 7
>>> x * y
28
```

以下示例演示了涉及整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

请注意，两个整数的除法（"/"）实际上是截断，只保留整数结果。以下示例将浮点数转换为指数形式：

```
>>> fnum = 0.00012345689000007
>>> "%.14e"%fnum
'1.234568900000070e-04'
```

你可以使用 `int()` 函数和 `float()` 函数将字符串转换为数字：

```
word1 = "123"
word2 = "456.78"
var1 = int(word1)
var2 = float(word2)
print("var1: ",var1," var2: ",var2)
```

前面代码块的输出如下：

```
var1:  123  var2:  456.78
```

或者，你可以使用 `eval()` 函数：

```
word1 = "123"
word2 = "456.78"
var1 = eval(word1)
var2 = eval(word2)
print("var1: ",var1," var2: ",var2)
```

如果你尝试转换一个不是有效整数或浮点数的字符串，Python 会引发异常，因此建议将你的代码放在 `try/except` 块中。

### 处理其他进制

Python 中的数字默认是十进制（基数为 10），但你可以轻松地将数字转换为其他进制。例如，以下代码块将变量 x 初始化为值 1234，然后以二进制、八进制和十六进制显示该数字：

```
>>> x = 1234
>>> bin(x) '0b10011010010'
>>> oct(x) '0o2322'
>>> hex(x) '0x4d2' >>>
```

如果你想省略 `0b`、`0o` 或 `0x` 前缀，可以使用 `format()` 函数，如下所示：

```
>>> format(x, 'b') '10011010010'
>>> format(x, 'o') '2322'
>>> format(x, 'x') '4d2'
```

负整数会显示负号：

```
>>> x = -1234
>>> format(x, 'b') '-10011010010'
>>> format(x, 'x') '-4d2'
```

### chr() 函数

`chr()` 函数接受一个正整数作为参数，并将其转换为相应的字母值（如果存在）。字母 A 到 Z 的十进制表示为 65 到 91（对应于十六进制 41 到 5b），小写字母 a 到 z 的十进制表示为 97 到 122（十六进制 61 到 7b）。
以下是使用 `chr()` 函数打印大写字母 A 的示例：

```
>>> x=chr(65)
>>> x
'A'
```

以下代码块打印一系列整数的 ASCII 值：

```
result = ""
for x in range(65,91):
    print(x, chr(x))
    result = result+chr(x)+' '
print("result: ",result)
```

> 注意 Python 2 使用 ASCII 字符串，而 Python 3 使用 Unicode。

你可以用以下行表示一个字符范围：

```
for x in range(65,91):
```

然而，以下等效的代码片段更直观：

```
for x in range(ord('A'), ord('Z')):
```

如果你想显示小写字母的结果，请将前面的范围从 (65,91) 更改为以下任一语句：

```
for x in range(65,91):
for x in range(ord('a'), ord('z')):
```

### round() 函数

## 数字格式化

Python 允许你在打印十进制数字时指定要使用的精度小数位数，如下所示：

```python
>>> x = 1.23456
>>> format(x, '0.2f')
'1.23'
>>> format(x, '0.3f')
'1.235'
>>> 'value is {:0.3f}'.format(x)
'value is 1.235'
>>> from decimal import Decimal
>>> a = Decimal('4.2')
>>> b = Decimal('2.1')
>>> a + b
Decimal('6.3')
>>> print(a + b)
6.3
>>> (a + b) == Decimal('6.3')
True
>>> x = 1234.56789
>>> # 两位小数精度
>>> format(x, '0.2f')
'1234.57'
>>> # 右对齐，宽度10，一位小数精度
>>> format(x, '>10.1f')
'    1234.6'
>>> # 左对齐
>>> format(x, '<10.1f')
'1234.6     '
>>> # 居中对齐
>>> format(x, '^10.1f')
'  1234.6   '
>>> # 包含千位分隔符
>>> format(x, ',')
'1,234.56789'
>>> format(x, '0,.1f')
'1,234.6'
```

## 处理分数

Python 支持 `Fraction()` 函数（定义在 `fractions` 模块中），它接受两个整数作为参数，分别表示分数的分子和分母（分母不能为零）。以下是一些定义和操作分数的示例：

```python
>>> from fractions import Fraction
>>> a = Fraction(5, 4)
>>> b = Fraction(7, 16)
>>> print(a + b)
27/16
>>> print(a * b)
35/64
>>> # 获取分子/分母
>>> c = a * b
>>> c.numerator
35
>>> c.denominator
64
>>> # 转换为浮点数
>>> float(c)
0.546875
>>> # 限制分母的值
>>> print(c.limit_denominator(8))
4
>>> # 将浮点数转换为分数
>>> x = 3.75
>>> y = Fraction(*x.as_integer_ratio())
>>> y
Fraction(15, 4)
```

在深入探讨处理字符串的代码示例之前，下一节将简要讨论 Unicode 和 UTF-8，它们都是字符编码方式。

## UNICODE 和 UTF-8

Unicode 字符串由一系列介于 0 到 0x10ffff 之间的数字组成，每个数字代表一组字节。*编码*是将 Unicode 字符串转换为字节序列的方式。在各种编码中，UTF-8（“Unicode 转换格式”）可能是最常见的，它也是许多系统的默认编码。UTF-8 中的数字 8 表示该编码使用 8 位数字，而 UTF-16 使用 16 位数字（但这种编码不太常见）。

ASCII 字符集是 UTF-8 的子集，因此有效的 ASCII 字符串无需重新编码即可作为 UTF-8 字符串读取。此外，Unicode 字符串可以转换为 UTF-8 字符串。

## 处理 UNICODE

Python 支持 Unicode，这意味着你可以渲染不同语言的字符。Unicode 数据可以像字符串一样存储和操作。通过在字符串前加上字母 `u` 来创建 Unicode 字符串，如下所示：

```python
>>> u'Hello from Python!'
u'Hello from Python!'
```

可以通过指定 Unicode 值将特殊字符包含在字符串中。例如，以下 Unicode 字符串在字符串中嵌入了一个空格（其 Unicode 值为 0x0020）：

```python
>>> u'Hello\u0020from Python!'
u'Hello from Python!'
```

清单 1.1 展示了 `unicode1.py` 的内容，该文件演示了如何显示一串日文字符和另一串中文（普通话）字符。

### 清单 1.1：unicode1.py

```python
chinese1 = u'\u5c07\u63a2\u8a0e HTML5 \u53ca\u5176\u4ed6'
hiragana = u'D3 \u306F \u304B\u3063\u3053\u3043 \u3043 \u3067\u3059!'

print('Chinese:', chinese1)
print('Hiragana:', hiragana)
```

清单 1.1 的输出如下：

```
Chinese: 將探討 HTML5 及其他
Hiragana: D3 は かっこいい です!
```

本章的下一部分将向你展示如何使用 Python 内置函数来“切分”文本字符串。

## 处理字符串

你可以使用“+”运算符连接两个字符串。以下示例打印一个字符串，然后连接两个单字母字符串：

```python
>>> 'abc'
'abc'
>>> 'a' + 'b'
'ab'
```

你可以使用“+”或“*”来连接相同的字符串，如下所示：

```python
>>> 'a' + 'a' + 'a'
'aaa'
>>> 'a' * 3
'aaa'
```

你可以将字符串赋值给变量，并使用 `print()` 命令打印它们：

```python
>>> print('abc')
abc
>>> x = 'abc'
>>> print(x)
abc
>>> y = 'def'
>>> print(x + y)
abcdef
```

你可以“解包”字符串的字母并将它们赋值给变量，如下所示：

```python
>>> str = "World"
>>> x1, x2, x3, x4, x5 = str
>>> x1
'W'
>>> x2
'o'
>>> x3
'r'
>>> x4
'l'
>>> x5
'd'
```

前面的代码片段向你展示了提取文本字符串中的字母是多么容易，在第 3 章中，你将学习如何“解包”其他数据结构。

你可以提取字符串的子字符串，如下例所示：

```python
>>> x = "abcdef"
>>> x[0]
'a'
>>> x[-1]
'f'
>>> x[1:3]
'bc'
>>> x[0:2] + x[5:]
'abf'
```

但是，如果你尝试“减去”两个字符串，将会导致错误：

```python
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

`try/except` 结构使你能够优雅地处理上述类型的异常。

## 比较字符串

你可以使用 `lower()` 和 `upper()` 方法分别将字符串转换为小写和大写，如下所示：

```python
>>> 'Python'.lower()
'python'
>>> 'Python'.upper()
'PYTHON'
```

`lower()` 和 `upper()` 方法对于执行两个 ASCII 字符串的不区分大小写的比较非常有用。清单 1.2 展示了 `compare.py` 的内容，该文件使用 `lower()` 函数比较两个 ASCII 字符串。

### 清单 1.2：compare.py

```python
x = 'Abc'
y = 'abc'

if(x == y):
    print('x and y: identical')
elif (x.lower() == y.lower()):
    print('x and y: case insensitive match')
else:
    print('x and y: different')
```

由于 x 包含混合大小写字母，而 y 包含小写字母，清单 1.2 显示以下输出：

```
x and y: different
```

## 格式化字符串

Python 提供了 `string.ljust()`、`string.rjust()` 和 `string.center()` 函数，分别用于将文本字符串左对齐、右对齐和居中对齐。正如你在前面章节中看到的，Python 还提供了 `format()` 方法以实现高级插值功能。

现在在解释器中输入以下命令：

```python
import string

str1 = 'this is a string'
print(string.ljust(str1, 10))
print(string.rjust(str1, 40))
print(string.center(str1, 40))
```

输出如下：

```
this is a string
                    this is a string
            this is a string
```

本章的下一部分将向你展示如何使用内置函数来“切分”文本字符串。

## 切片和拼接字符串

Python 允许你使用数组表示法提取字符串的子字符串（称为“切片”）。切片表示法是 `start:stop:step`，其中 start、stop 和 step 值是整数，分别指定起始值、结束值和增量值。Python 切片的有趣之处在于，你可以使用值 -1，它从字符串的右侧而不是左侧开始操作。

以下是一些字符串切片的示例：

```python
text1 = "this is a string"
print('First 7 characters:', text1[0:7])
print('Characters 2-4:', text1[2:4])
print('Right-most character:', text1[-1])
print('Right-most 2 characters:', text1[-3:-1])
```

前面代码块的输出如下：

```
First 7 characters: this is
Characters 2-4: is
Right-most character: g
Right-most 2 characters: in
```

在本章后面，你将看到如何将一个字符串插入到另一个字符串的中间。

## 测试数字和字母字符

Python 允许你检查字符串中的每个字符，然后测试该字符是真正的数字还是字母字符。本节为第 4 章讨论的正则表达式提供了铺垫。

清单 1.3 展示了 `char_types.py` 的内容，该文件演示了如何确定字符串是否包含数字或字符。如果你不熟悉清单 1.3 中的条件“if”语句，可以在第 2 章中找到更详细的信息。

### 清单 1.3：char_types.py

```python
str1 = "4"
str2 = "4234"
str3 = "b"
str4 = "abc"
str5 = "a1b2c3"

if(str1.isdigit()):
    print("this is a digit:", str1)

if(str2.isdigit()):
    print("this is a digit:", str2)

if(str3.isalpha()):
    print("this is alphabetic:", str3)

if(str4.isalpha()):
    print("this is alphabetic:", str4)

if(not str5.isalpha()):
    print("this is not pure alphabetic:", str5)

print("capitalized first letter:", str5.title())
```

清单 1.3 初始化了一些变量，随后进行了两次条件测试，使用 `isdigit()` 函数检查 `str1` 和 `str2` 是否为数字。清单 1.3 的下一部分使用 `isalpha()` 函数检查 `str3`、`str4` 和 `str5` 是否为字母字符串。清单 1.3 的输出如下：

```
this is a digit: 4
this is a digit: 4234
this is alphabetic: b
this is alphabetic: abc
this is not pure alphabetic: a1b2c3
capitalized first letter: A1B2C3
```

## 在其他字符串中搜索和替换字符串

Python 提供了在第二个文本字符串中搜索和替换字符串的方法。清单 1.4 展示了 `find_pos1.py` 的内容，向你展示如何使用 `find` 函数在一个字符串中搜索另一个字符串的出现位置。

### 清单 1.4：find_pos1.py

```
item1 = 'abc'
item2 = 'Abc'
text = 'This is a text string with abc'

pos1 = text.find(item1)
pos2 = text.find(item2)

print('pos1=',pos1)
print('pos2=',pos2)
```

清单 1.4 初始化了变量 `item1`、`item2` 和 `text`，然后在字符串 `text` 中搜索 `item1` 和 `item2` 内容的索引。`find()` 函数返回第一个成功匹配发生的列号；否则，如果匹配不成功，`find()` 函数返回 -1。

运行清单 1.4 的输出如下：

```
pos1= 27
pos2= -1
```

除了 `find()` 方法，当你想测试一个元素是否存在时，可以使用 `in` 运算符，如下所示：

```
>>> lst = [1,2,3]
>>> 1 in lst
True
```

清单 1.5 展示了 `replace1.py` 的内容，向你展示如何用另一个字符串替换一个字符串。

### 清单 1.5：replace1.py

```
text = 'This is a text string with abc'
print('text:',text)
text = text.replace('is a', 'was a')
print('text:',text)
```

清单 1.5 首先初始化变量 `text`，然后打印其内容。清单 1.5 的下一部分在字符串 `text` 中将 "is a" 的出现替换为 "was a"，然后打印修改后的字符串。运行清单 1.5 的输出如下：

```
text: This is a text string with abc
text: This was a text string with abc
```

## 移除前导和尾随字符

Python 提供了 `strip()`、`lstrip()` 和 `rstrip()` 函数来移除文本字符串中的字符。清单 1.6 展示了 `remove1.py` 的内容，向你展示如何搜索一个字符串。

### 清单 1.6：remove1.py

```
text = '    leading and trailing white space    '
print('text1:','x',text,'y')

text = text.lstrip()
print('text2:','x',text,'y')

text = text.rstrip()
print('text3:','x',text,'y')
```

清单 1.6 首先将字母 x 与变量 `text` 的内容连接起来，然后打印结果。清单 1.6 的第二部分移除字符串 `text` 中的前导空格，然后将结果附加到字母 x。清单 1.6 的第三部分移除字符串 `text` 中的尾随空格（注意前导空格已被移除），然后将结果附加到字母 x。

运行清单 1.6 的输出如下：

```
text1: x    leading and trailing white space    y
text2: x leading and trailing white space    y
text3: x leading and trailing white space y
```

如果你想移除文本字符串内部的多余空格，请使用 `replace()` 函数，如前一节所述。以下示例说明了如何实现这一点，其中还包含了 `re` 模块，作为你将在第 4 章学习内容的“预览”：

```
import re
text = 'a    b'
a = text.replace(' ', '')
b = re.sub('\s+', ' ', text)

print(a)
print(b)
```

结果如下：

```
ab
a b
```

第 2 章将向你展示如何使用 `join()` 函数移除文本字符串中的多余空格。

## 打印不带换行符的文本

如果你需要抑制多个 `print()` 语句输出对象之间的空格和换行符，可以使用连接或 `write()` 函数。

第一种技术是在打印结果之前，使用 `str()` 函数连接每个对象的字符串表示。例如，在 Python 中运行以下语句：

```
x = str(9)+str(0xff)+str(-3.1)
print('x: ',x)
```

输出如下：

```
x:  9255-3.1
```

上一行包含数字 9 和 255（十六进制数 0xff 的十进制值）以及 -3.1 的连接。

顺便说一下，你可以将 `str()` 函数与模块和用户定义的类一起使用。一个涉及 Python 内置模块 `sys` 的例子如下：

```
>>> import sys
>>> print(str(sys))
<module 'sys' (built-in)>
```

以下代码片段说明了如何使用 `write()` 函数显示字符串：

```
import sys
write = sys.stdout.write
write('123')
write('123456789')
```

输出如下：

## 文本对齐

Python 提供了 `ljust()`、`rjust()` 和 `center()` 方法用于对齐文本。`ljust()` 和 `rjust()` 函数分别对文本字符串进行左对齐和右对齐，而 `center()` 函数将字符串居中。以下代码块中显示了一个示例：

```
text = 'Hello World'
text.ljust(20)
'Hello World         '
>>> text.rjust(20)
'         Hello World'
>>> text.center(20)
'    Hello World     '
```

你可以使用 `format()` 函数来对齐文本。使用 `<`、`>` 或 `^` 字符，以及所需的宽度，分别用于右对齐、左对齐和居中文本。以下示例说明了如何指定文本对齐方式：

```
>>> format(text, '>20')
'         Hello World'
>>>
>>> format(text, '<20')
'Hello World         '
>>>
>>> format(text, '^20')
'    Hello World     '
>>>
```

## 处理日期

Python 提供了丰富的日期相关函数。清单 1.7 展示了脚本 `date_time2.py` 的内容，该脚本显示了各种日期相关的值，例如当前日期和时间；星期几、月份和年份；以及自纪元以来的秒数。

### 清单 1.7：date_time2.py

```
import time
import datetime

print("Time in seconds since the epoch: %s" %time.time())
print("Current date and time: " , datetime.datetime.now())
print("Or like this: " ,datetime.datetime.now().strftime("%y-%m-%d-%H-%M"))

print("Current year: ", datetime.date.today().strftime("%Y"))
print("Month of year: ", datetime.date.today().strftime("%B"))
print("Week number of the year: ", datetime.date.today().strftime("%W"))
print("Weekday of the week: ", datetime.date.today().strftime("%w"))
print("Day of year: ", datetime.date.today().strftime("%j"))
print("Day of the month : ", datetime.date.today().strftime("%d"))
print("Day of week: ", datetime.date.today().strftime("%A"))
```

清单 1.8 展示了运行清单 1.7 中代码生成的输出。

### 清单 1.8 datetime2.out

```
Time in seconds since the epoch: 1375144195.66
Current date and time: 2013-07-29 17:29:55.664164
Or like this: 13-07-29-17-29
Current year: 2013
Month of year: July
Week number of the year: 30
Weekday of the week: 1
Day of year: 210
Day of the month : 29
Day of week: Monday
```

Python 允许你对日期相关的值执行算术计算，如以下代码块所示：

```
>>> from datetime import timedelta
>>> a = timedelta(days=2, hours=6)
>>> b = timedelta(hours=4.5)
>>> c = a + b
>>> c.days
2
>>> c.seconds
37800
>>> c.seconds / 3600
10.5
>>> c.total_seconds() / 3600
58.5
```

### 将字符串转换为日期

清单 1.9 展示了 `string2date.py` 的内容，该脚本说明了如何将字符串转换为日期，以及如何计算两个日期之间的差值。

### 清单 1.9：string2date.py

```
from datetime import datetime

text = '2014-08-13'
y = datetime.strptime(text, '%Y-%m-%d')
z = datetime.now()
diff = z - y
print('Date difference:',diff)
```

清单 1.9 的输出如下：

```
Date difference: -210 days, 18:58:40.197130
```

## Python 中的异常处理

与 JavaScript 不同，你不能在 Python 中将一个数字和一个字符串相加。但是，你可以使用 Python 中的 `try/except` 结构来检测非法操作，这类似于 JavaScript 和 Java 等语言中的 `try/catch` 结构。

一个 `try/except` 块的示例如下：

```
try:
    x = 4
    y = 'abc'
    z = x + y
except:
    print('cannot add incompatible types:', x, y)
```

当你运行前面的代码时，`except` 代码块中的 `print()` 语句会被执行，因为变量 x 和 y 的类型不兼容。

在本章前面，你还看到两个字符串相减会抛出异常：

```
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

处理这种情况的一个简单方法是使用 `try/except` 块：

```
>>> try:
...     print('a' - 'b')
... except TypeError:
...     print('TypeError exception while trying to subtract two strings')
... except:
...     print('Exception while trying to subtract two strings')
...
```

前面代码块的输出如下：

```
TypeError exception while trying to subtract two strings
```

## 处理用户输入

Python 允许你通过 `input()` 函数或 `raw_input()` 函数从命令行读取用户输入。通常，你会将用户输入赋值给一个变量，该变量将包含用户从键盘输入的所有字符。当用户按下 `<return>` 键时，用户输入终止（该键也包含在输入字符中）。清单 1.11 展示了 `user_input1.py` 的内容，该脚本提示用户输入姓名，然后使用插值显示响应。

### 清单 1.11：user_input1.py

```python
userInput = input("Enter your name: ")
print ("Hello %s, my name is Python" % userInput)
```

清单 1.11 的输出如下（假设用户输入了单词 Dave）：

```
Hello Dave, my name is Python
```

清单 1.11 中的 `print()` 语句使用了通过 `%s` 进行的字符串插值，它将 `%` 符号后的变量值替换进去。当你想要指定在运行时确定的内容时，此功能显然很有用。

用户输入可能导致异常（取决于你的代码执行的操作），因此包含异常处理代码非常重要。

清单 1.12 展示了 `user_input2.py` 的内容，该脚本提示用户输入一个字符串，并尝试在 `try/except` 块中将该字符串转换为数字。

### 清单 1.12：user_input2.py

```python
userInput = input("Enter something: ")

try:
    x = 0 + eval(userInput)
    print('you entered the number:', userInput)
except:
    print(userInput, 'is a string')
```

清单 1.12 将数字 `0` 与用户输入转换为数字的结果相加。如果转换成功，则显示包含用户输入的消息。如果转换失败，`except` 代码块包含一个 `print()` 语句，用于显示消息。

> 注意：此代码示例使用了 `eval()` 函数，应避免使用，以确保你的代码不会执行任意（且可能具有破坏性的）命令。

清单 1.13 展示了 `user_input3.py` 的内容，该脚本提示用户输入两个数字，并尝试在一对 `try/except` 块中计算它们的和。

### 清单 1.13：user_input3.py

```python
sum = 0

msg = 'Enter a number:'
val1 = input(msg)

try:
    sum = sum + eval(val1)
except:
    print(val1,'is a string')

msg = 'Enter a number:'
val2 = input(msg)

try:
    sum = sum + eval(val2)
except:
    print(val2,'is a string')

print('The sum of',val1,'and',val2,'is',sum)
```

清单 1.13 包含两个 `try` 块，每个块后面都跟着一个 `except` 语句。第一个 `try` 块尝试将用户提供的第一个数字添加到变量 `sum` 中，第二个 `try` 块尝试将用户提供的第二个数字添加到先前输入的数字中。如果任一输入字符串不是有效数字，则会发生错误消息；如果两者都是有效数字，则显示一条包含输入数字及其和的消息。请务必阅读本章前面提到的关于 `eval()` 函数的注意事项。

## 命令行参数

Python 提供了一个 `getopt` 模块来解析命令行选项和参数，而 `sys` 模块通过 `sys.argv` 提供对任何命令行参数的访问。这有两个目的：

- 1. `sys.argv` 是命令行参数的列表。
- 2. `len(sys.argv)` 是命令行参数的数量。

这里，`sys.argv[0]` 是程序名称，因此如果程序名为 `test.py`，它与 `sys.argv[0]` 的值匹配。
现在，你可以在命令行上为 Python 程序提供输入值，而不是通过提示用户输入来提供输入值。
例如，考虑此处显示的脚本 `test.py`：

```python
#!/usr/bin/python
import sys
print('Number of arguments:',len(sys.argv),'arguments')
print('Argument List:', str(sys.argv))
```

现在按如下方式运行上述脚本：

```
python test.py arg1 arg2 arg3
```

这将产生以下结果：

```
Number of arguments: 4 arguments.
Argument List: ['test.py', 'arg1', 'arg2', 'arg3']
```

从命令行指定输入值的能力提供了有用的功能。例如，假设你有一个自定义 Python 类，其中包含 `add` 和 `subtract` 方法，用于对一对数字进行加法和减法运算。你可以使用命令行参数来指定在一对数字上执行哪个方法，如下所示：

```
python MyClass add 3 5
python MyClass subtract 3 5
```

此功能非常有用，因为你可以以编程方式执行 Python 类中的不同方法，这意味着你也可以为代码编写单元测试。阅读第 8 章以了解如何创建自定义类。清单 1.14 展示了 `hello.py` 的内容，该脚本向你展示如何使用 `sys.argv` 检查命令行参数的数量。

### 清单 1.14：hello.py

```python
import sys

def main():
    if len(sys.argv) >= 2:
        name = sys.argv[1]
    else:
        name = 'World'
    print('Hello', name)

# Standard boilerplate to invoke the main() function
if __name__ == '__main__':
    main()
```

清单 1.14 定义了 `main()` 函数，该函数检查命令行参数的数量：如果该值至少为 2，则将变量 `name` 赋值为第二个参数的值（第一个参数是 `hello.py`），否则将 `name` 赋值为 `Hello`。然后 `print()` 语句打印变量 `name` 的值。清单 1.14 的最后部分使用条件逻辑来确定是否执行 `main()` 函数。

## 总结

本章向你展示了如何处理数字并对数字执行算术运算，然后你学习了如何处理字符串并使用字符串操作。你还学习了如何使用 `try/except` 结构来处理 Python 代码中可能发生的异常。下一章将向你展示如何使用条件语句、循环和用户定义函数。

# 第 2 章

# NUMPY 简介

本章简要介绍了 Python NumPy 包，它提供了非常有用的功能，不仅适用于“常规”Python 脚本，也适用于基于 Python 的 TensorFlow 脚本。例如，你将看到包含循环、数组和列表的 NumPy 代码示例。你还将学习点积、`reshape()` 方法（非常有用！）、如何使用 Matplotlib 绘图（在第 4 章中详细讨论）以及线性回归示例。

本章的第一部分简要讨论了 NumPy 及其一些有用的功能。第二部分包含在 NumPy 中处理数组的示例，并对比了列表的一些 API 与数组的相同 API。此外，你将看到计算数组中元素的指数相关值（平方、立方等）是多么容易。

本章的第二部分介绍了子范围，这在机器学习任务中提取数据集部分时非常有用（且经常使用）。特别是，你将看到处理向量以及数组的负（-1）子范围的代码示例，因为它们对向量的解释方式与对数组的解释方式不同。

本章的第三部分深入探讨了其他 NumPy 方法，包括 `reshape()` 方法，该方法在处理图像文件时非常有用（且非常常见）：一些 TensorFlow API 需要将 (R, G, B) 值的二维数组转换为相应的一维向量。

本章的第四部分深入探讨了线性回归、均方误差（MSE）以及如何使用 NumPy 的 `linspace()` API 计算 MSE。

## 什么是 NUMPY？

NumPy 是一个 Python 库，提供了许多便捷的方法和改进的代码性能。NumPy 包含一个用于科学计算的核心库Python中的计算，具备高性能的多维数组和向量化数学函数，并支持线性代数和随机数。
NumPy的设计灵感来源于MatLab，支持列表、数组等数据结构。NumPy比MatLab更易于使用，并且在TensorFlow代码以及Python代码中都非常常见。

## NumPy的实用特性

NumPy包包含*ndarray*对象，它封装了同质数据类型的*多维*数组。许多*ndarray*操作在编译代码中执行以提高性能。
NumPy数组与标准Python序列之间存在重要区别。首先，NumPy数组具有固定大小，而Python列表可以动态扩展。其次，NumPy数组是同质的，这意味着NumPy数组中的元素必须具有相同的数据类型。第三，NumPy数组支持对大量数据执行各种类型操作的更高效执行（并且需要更少的代码）。
既然你对NumPy有了大致的了解，让我们深入探讨一些示例，说明如何使用NumPy数组，这是下一节的主题。

## 什么是NumPy数组？

*数组*是一组连续的内存位置，用于存储数据。数组中的每个项目称为*元素*。数组中的元素数量称为数组的*维度*。一个典型的数组声明如下所示：

```
arr1 = np.array([1,2,3,4,5])
```

前面的代码片段将`arr1`声明为一个包含五个元素的数组，你可以通过`arr1[0]`到`arr1[4]`来访问它们。请注意，第一个元素的索引值为0，第二个元素的索引值为1，依此类推。因此，如果你声明一个包含100个元素的数组，那么第100个元素的索引值为99。

> **注意** *NumPy数组中的第一个位置的索引是“0”。*

NumPy将数组视为向量。数学运算是逐元素执行的。请记住以下区别：“加倍”一个数组会将每个元素*乘以*2，而“加倍”一个列表会将列表*附加*到自身。
清单2.1展示了`nparray1.py`的内容，说明了对NumPy数组的一些操作。

### 清单2.1：nparray1.py

```
import numpy as np

list1 = [1,2,3,4,5]
print(list1)

arr1 = np.array([1,2,3,4,5])
print(arr1)

list2 = [(1,2,3),(4,5,6)]
print(list2)

arr2 = np.array([(1,2,3),(4,5,6)])
print(arr2)
```

清单2.1定义了变量`list1`和`list2`（它们是Python列表），以及变量`arr1`和`arr2`（它们是数组），并打印它们的值。启动清单2.1的输出如下：

```
[1, 2, 3, 4, 5]
[1 2 3 4 5]
[(1, 2, 3), (4, 5, 6)]
[[1 2 3]
 [4 5 6]]
```

如你所见，Python列表和数组很容易定义。现在，我们准备看看列表和数组的一些循环操作。

## 使用循环

清单2.2展示了`loop1.py`的内容，说明了如何遍历NumPy数组和Python列表的元素。

### 清单2.2：loop1.py

```
import numpy as np

list = [1,2,3]
arr1 = np.array([1,2,3])

for e in list:
    print(e)

for e in arr1:
    print(e)
```

清单2.2初始化了变量`list`（一个Python列表）和变量`arr1`（一个NumPy数组）。清单2.2的下一部分包含两个循环，每个循环都遍历`list`和`arr1`中的元素。如你所见，两个循环的语法是相同的。启动清单2.2的输出如下：

```
1
2
3
1
2
3
```

## 向数组追加元素（1）

清单2.3展示了`append1.py`的内容，说明了如何向NumPy数组和Python列表追加元素。

### 清单2.3：append1.py

```
import numpy as np

arr1 = np.array([1,2,3])

# 这些方法不起作用：
#arr1.append(4)
#arr1 = arr1 + [5]

arr1 = np.append(arr1,4)
arr1 = np.append(arr1,[5])

for e in arr1:
    print(e)

arr2 = arr1 + arr1

for e in arr2:
    print(e)
```

清单2.3初始化了变量`arr1`（一个NumPy数组），并初始化了`arr2`（另一个NumPy数组）。启动清单2.3的输出如下：

```
1
2
3
4
5
2
4
6
8
10
```

## 向数组追加元素（2）

清单2.4展示了`append2.py`的内容，说明了如何向NumPy数组和Python列表追加元素。

### 清单2.4：append2.py

```
import numpy as np

arr1 = np.array([1,2,3])
arr1 = np.append(arr1,4)

for e in arr1:
    print(e)

arr1 = np.array([1,2,3])
arr1 = np.append(arr1,4)

arr2 = arr1 + arr1

for e in arr2:
    print(e)
```

清单2.4初始化了变量`arr1`（一个NumPy数组）。请注意，NumPy数组没有“append”方法：此方法通过NumPy本身提供。Python列表和NumPy数组之间的另一个重要区别是，“+”运算符*连接*Python列表，而此运算符*加倍*NumPy数组中的元素。启动清单2.4的输出如下：

```
1
2
3
4
2
4
6
8
```

## 乘法列表和数组

清单2.5展示了`multiply1.py`的内容，说明了如何乘以Python列表和NumPy数组中的元素。

### 清单2.5：multiply1.py

```
import numpy as np

list1 = [1,2,3]
arr1  = np.array([1,2,3])
print('list:  ',list1)
print('arr1:  ',arr1)
print('2*list:',2*list)
print('2*arr1:',2*arr1)
```

清单2.5包含一个名为`list`的Python列表和一个名为`arr1`的NumPy数组。`print()`语句显示`list1`和`arr1`的内容，以及`list1`和`arr1`加倍的结果。回想一下，“加倍”Python列表与加倍Python数组是不同的，你可以在启动清单2.5的输出中看到这一点：

```
('list:  ', [1, 2, 3])
('arr1:  ', array([1, 2, 3]))
('2*list:', [1, 2, 3, 1, 2, 3])
('2*arr1:', array([2, 4, 6]))
```

## 加倍列表中的元素

清单2.6展示了`double_list1.py`的内容，说明了如何加倍Python列表中的元素。

### 清单2.6：double_list1.py

```
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(2*e)

print('list1:',list1)
print('list2:',list2)
```

清单2.6包含一个名为`list1`的Python列表和一个空的Python列表`list2`。接下来的代码片段遍历`list1`的元素，并将它们附加到变量`list2`。一对`print()`语句显示`list1`和`list2`的内容，以向你展示它们是相同的。启动清单2.6的输出如下：

```
('list: ', [1, 2, 3])
('list2:', [2, 4, 6])
```

## 列表和指数

清单2.7展示了`exponent_list1.py`的内容，说明了如何计算Python列表中元素的指数。

### 清单2.7：exponent_list1.py

```
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(e*e) # e*e = 平方

print('list1:',list1)
print('list2:',list2)
```

## 数组和指数

清单2.8展示了`exponent_array1.py`的内容，说明了如何计算NumPy数组中元素的指数。

### 清单2.8：exponent_array1.py

```
import numpy as np

arr1 = np.array([1,2,3])
arr2 = arr1**2
arr3 = arr1**3

print('arr1:',arr1)
print('arr2:',arr2)
print('arr3:',arr3)
```

清单2.8包含一个名为`arr1`的NumPy数组，后面是两个名为`arr2`和`arr3`的NumPy数组。请注意NumPy `arr2`初始化的紧凑方式，它使用`arr1`中元素的平方，然后是NumPy数组`arr3`的初始化，它使用`arr1`中元素的立方。三个`print()`语句显示`arr1`、`arr2`和`arr3`的内容。启动清单2.8的输出如下：

```
('arr1:', array([1, 2, 3]))
('arr2:', array([1, 4, 9]))
('arr3:', array([ 1, 8, 27]))
```

## 数学运算和数组

清单2.9展示了`mathops_array1.py`的内容，说明了如何计算NumPy数组中元素的指数。

### 清单2.9：mathops_array1.py

```
import numpy as np

arr1 = np.array([1,2,3])
sqrt = np.sqrt(arr1)
log1 = np.log(arr1)
exp1 = np.exp(arr1)

print('sqrt:',sqrt)
print('log1:',log1)
print('exp1:',exp1)
```

清单2.9包含一个名为`arr1`的NumPy数组，后面是三个名为`sqrt`、`log1`和`exp1`的NumPy数组，它们分别使用`arr1`中元素的平方根、对数和指数值进行初始化。三个`print()` 语句显示了 `sqrt`、`log1` 和 `exp1` 的内容。运行清单 2.9 的输出如下：

```
('sqrt:', array([1.        , 1.41421356, 1.73205081]))
('log1:', array([0.        , 0.69314718, 1.09861229]))
('exp1:', array([2.71828183, 7.3890561,  20.08553692]))
```

## 处理向量的“-1”子范围

清单 2.10 展示了 `npsubarray2.py` 的内容，该示例说明了如何计算 NumPy 数组中元素的指数。

### 清单 2.10：npsubarray2.py

```
import numpy as np

# -1 => "除最后一个元素外的所有元素..."（行或列）

arr1 = np.array([1,2,3,4,5])
print('arr1:',arr1)
print('arr1[0:-1]:',arr1[0:-1])
print('arr1[1:-1]:',arr1[1:-1])
print('arr1[::-1]:', arr1[::-1]) # 反转！
```

清单 2.10 包含一个名为 `arr1` 的 NumPy 数组，后面跟着四个 `print()` 语句，每个语句显示 `arr1` 中不同的值子范围。运行清单 2.10 的输出如下：

```
('arr1:', array([1, 2, 3, 4, 5]))
('arr1[0:-1]:', array([1, 2, 3, 4]))
('arr1[1:-1]:', array([2, 3, 4]))
('arr1[::-1]:', array([5, 4, 3, 2, 1]))
```

## 处理数组的“-1”子范围

清单 2.11 展示了 `np2darray2.py` 的内容，该示例说明了如何计算 NumPy 数组中元素的指数。

### 清单 2.11：np2darray2.py

```
import numpy as np

# -1 => "最后一个元素..."（行或列）

arr1 = np.array([(1,2,3),(4,5,6),(7,8,9),(10,11,12)])
print('arr1:', arr1)
print('arr1[-1,:]:', arr1[-1,:])
print('arr1[:,-1]:', arr1[:,-1])
print('arr1[-1:,-1]:',arr1[-1:,-1])
```

清单 2.11 包含一个名为 `arr1` 的 NumPy 数组，后面跟着四个 `print()` 语句，每个语句显示 `arr1` 中不同的值子范围。运行清单 2.11 的输出如下：

```
('arr1:', array([[1, 2, 3],
               [4, 5, 6],
               [7, 8, 9],
               [10, 11, 12]]))
('arr1[-1,:]:', array([10, 11, 12]))
('arr1[:,-1]:', array([3, 6, 9, 12]))
('arr1[-1:,-1]:', array([12]))
```

## 其他有用的 NumPy 方法

除了你在本节之前的代码示例中看到的 NumPy 方法外，以下 NumPy 方法也很有用。

-   方法 `np.zeros()` 用 0 值初始化一个数组。
-   方法 `np.ones()` 用 1 值初始化一个数组。
-   方法 `np.empty()` 用 0 值初始化一个数组。
-   方法 `np.arange()` 提供一个数字范围。
-   方法 `np.shape()` 显示对象的形状。
-   方法 `np.reshape()` <= 非常有用！
-   方法 `np.linspace()` <= 在回归中很有用
-   方法 `np.mean()` 计算一组数字的平均值。
-   方法 `np.std()` 计算一组数字的标准差。

虽然 `np.zeros()` 和 `np.empty()` 都用 0 初始化一个二维数组，但 `np.zeros()` 所需的执行时间更少。你也可以使用 `np.full(size, 0)`，但这个方法是这三种方法中最慢的。

`reshape()` 方法和 `linspace()` 方法分别对于改变数组的维度和生成数值列表非常有用。`reshape()` 方法经常出现在 TensorFlow 代码中，而 `linspace()` 方法对于在线性回归中生成一组数字很有用。关于 `np.reshape()` 和 `np.linspace()` 方法的更多细节将在本章后面提供。

`mean()` 和 `std()` 方法分别对于计算一组数字的平均值和标准差很有用。例如，你可以使用这两个方法来调整高斯分布中的值，使其平均值为 0，标准差为 1。这个过程称为*标准化*高斯分布。

## 数组和向量运算

清单 2.12 展示了 `array_vector.py` 的内容，该示例说明了如何对 NumPy 数组中的元素执行向量运算。

### 清单 2.12：array_vector.py

```
import numpy as np

a = np.array([[1,2], [3, 4]])
b = np.array([[5,6], [7,8]])

print('a:        ', a)
print('b:        ', b)
print('a + b:    ', a+b)
print('a - b:    ', a-b)
print('a * b:    ', a*b)
print('a / b:    ', a/b)
print('b / a:    ', b/a)
print('a.dot(b):',a.dot(b))
```

清单 2.12 包含两个名为 `a` 和 `b` 的 NumPy 数组，后面跟着八个 `print()` 语句，每个语句显示对 NumPy 数组 `a` 和 `b` “应用”不同算术运算的结果。运行清单 2.12 的输出如下：

```
('a       :  ', array([[1, 2], [3, 4]]))
('b       :  ', array([[5, 6], [7, 8]]))
('a + b:    ', array([[ 6,  8], [10, 12]]))
('a - b:    ', array([[-4, -4], [-4, -4]]))
('a * b:    ', array([[ 5, 12], [21, 32]]))
('a / b:    ', array([[0, 0], [0, 0]]))
('b / a:    ', array([[5, 3], [2, 2]]))
('a.dot(b):', array([[19, 22], [43, 50]]))
```

## NumPy 和点积 (1)

清单 2.13 展示了 `dotproduct1.py` 的内容，该示例说明了如何对 NumPy 数组中的元素执行点积运算。

### 清单 2.13：dotproduct1.py

```
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

dot2 = 0
for e,f in zip(a,b):
    dot2 += e*f

print('a:    ',a)
print('b:    ',b)
print('a*b:  ',a*b)
print('dot1:',a.dot(b))
print('dot2:',dot2)
```

清单 2.13 包含两个名为 `a` 和 `b` 的 NumPy 数组，后面跟着一个简单的循环，用于计算 `a` 和 `b` 的点积。下一部分包含五个 `print()` 语句，显示 `a` 和 `b` 的内容，以及以三种不同方式计算的它们的内积。运行清单 2.13 的输出如下：

```
('a:    ', array([1, 2]))
('b:    ', array([2, 3]))
('a*b:  ', array([2, 6]))
('dot1:', 8)
('dot2:', 8)
```

## NumPy 和点积 (2)

NumPy 数组支持一个 "dot" 方法，用于计算数字数组的内积，它使用与计算一对向量的内积相同的公式。清单 2.14 展示了 `dotproduct2.py` 的内容，该示例说明了如何计算两个 NumPy 数组的点积。

### 清单 2.14：dotproduct2.py

```
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

print('a:            ',a)
print('b:            ',b)
print('a.dot(b):     ',a.dot(b))
print('b.dot(a):     ',b.dot(a))
print('np.dot(a,b):',np.dot(a,b))
print('np.dot(b,a):',np.dot(b,a))
```

清单 2.14 包含两个名为 `a` 和 `b` 的 NumPy 数组，后面跟着六个 `print()` 语句，显示 `a` 和 `b` 的内容，以及以三种不同方式计算的它们的内积。运行清单 2.14 的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([2, 3]))
('a.dot(b):     ', 8)
('b.dot(a):     ', 8)
('np.dot(a,b):', 8)
('np.dot(b,a):', 8)
```

## NumPy 和向量的长度

向量（或数字数组）的范数是向量的长度，它是向量与其自身的点积的平方根。NumPy 还提供了 "sum" 和 "square" 函数，你可以用它们来计算向量的范数。

清单 2.15 展示了 `array_norm.py` 的内容，该示例说明了如何计算 NumPy 数字数组的大小（“范数”）。

### 清单 2.15：array_norm.py

```
import numpy as np

a = np.array([2,3])
asquare = np.square(a)
asqsum  = np.sum(np.square(a))
anorm1  = np.sqrt(np.sum(a*a))
anorm2  = np.sqrt(np.sum(np.square(a)))
anorm3  = np.linalg.norm(a)

print('a:       ',a)
print('asquare:',asquare)
print('asqsum: ',asqsum)
print('anorm1: ',anorm1)
print('anorm2: ',anorm2)
print('anorm3: ',anorm3)
```

清单 2.15 包含一个初始 NumPy 数组 `a`，后面是 NumPy 数组 `asquare` 和数值 `asqsum`、`anorm1`、`anorm2` 和 `anorm3`。NumPy 数组 `asquare` 包含 NumPy 数组 `a` 中元素的平方，数值 `asqsum` 包含 NumPy 数组 `asquare` 中元素的和。

接下来，数值 `anorm1` 等于 `a` 中元素平方和的平方根。数值 `anorm2` 与 `anorm1` 相同，只是计算方式略有不同。最后，数值 `anorm3` 等于 `anorm2`，但如你所见，`anorm3` 是通过单个 NumPy 方法计算的，而 `anorm2` 需要一系列 NumPy 方法。

清单 2.15 的最后部分由六个 `print()` 语句组成，每个语句显示计算出的值。运行清单 2.15 的输出如下：

```
('a:       ', array([2, 3]))
('asquare:', array([4, 9]))
('asqsum: ', 13)
('anorm1: ', 3.605551275463989)
('anorm2: ', 3.605551275463989)
('anorm3: ', 3.605551275463989)
```

## NUMPY 与其他操作

NumPy 提供了“*”运算符，用于将两个向量的对应分量相乘，生成第三个向量，其分量是初始两个向量对应分量的乘积。此操作称为 *Hadamard 积*，以一位著名数学家的名字命名。如果你将第三个向量的分量相加，其和等于初始两个向量的内积。

清单 2.16 展示了 `otherops.py` 的内容，说明了如何对 NumPy 数组执行其他操作。

```python
import numpy as np

a = np.array([1,2])
b = np.array([3,4])

print('a:            ',a)
print('b:            ',b)
print('a*b:          ',a*b)
print('np.sum(a*b):  ',np.sum(a*b))
print('(a*b.sum()):  ',(a*b).sum())
```

清单 2.16 包含两个名为 `a` 和 `b` 的 NumPy 数组，随后是五个 `print()` 语句，用于显示 `a` 和 `b` 的内容、它们的 Hadamard 积，以及以两种不同方式计算的内积。运行清单 2.16 的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
('a*b:          ', array([3, 8]))
('np.sum(a*b):  ', 11)
('(a*b.sum()):  ', 11)
```

## NUMPY 与 reshape() 方法

NumPy 数组支持 `reshape()` 方法，该方法允许你重构数字数组的维度。通常，如果一个 NumPy 数组包含 `m` 个元素（其中 `m` 是正整数），那么该数组可以重构为一个 `m1 x m2` 的 NumPy 数组，其中 `m1` 和 `m2` 是满足 `m1*m2 = m` 的正整数。

清单 2.17 展示了 `numpy_reshape.py` 的内容，说明了如何在 NumPy 数组上使用 `reshape()` 方法。

### 清单 2.17：numpy_reshape.py

```python
import numpy as np

x = np.array([[2, 3], [4, 5], [6, 7]])
print(x.shape) # (3, 2)

x = x.reshape((2, 3))
print(x.shape) # (2, 3)
print('x1:',x)

x = x.reshape((-1))
print(x.shape) # (6,)
print('x2:',x)

x = x.reshape((6, -1))
print(x.shape) # (6, 1)
print('x3:',x)

x = x.reshape((-1, 6))
print(x.shape) # (1, 6)
print('x4:',x)
```

清单 2.17 包含一个名为 x 的 NumPy 数组，其维度为 3x2，随后是一系列 reshape() 方法的调用，用于重构 x 的内容。第一次调用 reshape() 方法将 x 的形状从 3x2 更改为 2x3。第二次调用将 x 的形状从 2x3 更改为 6x1。第三次调用将 x 的形状从 1x6 更改为 6x1。最后一次调用再次将 x 的形状从 6x1 更改为 1x6。

每次调用 reshape() 方法后都跟有一个 print() 语句，以便你可以看到调用的效果。运行清单 2.17 的输出如下：

```
(3, 2)
(2, 3)
('x1:', array([[2, 3, 4],
       [5, 6, 7]]))
(6,)
('x2:', array([2, 3, 4, 5, 6, 7]))
(6, 1)
('x3:', array([[2],
       [3],
       [4],
       [5],
       [6],
       [7]]))
(1, 6)
```

## 计算均值和标准差

如果你需要复习统计学中的这些概念（可能还包括均值、中位数和众数），请阅读相应的在线教程。

NumPy 提供了各种内置函数来执行统计计算，例如以下方法列表：

```
np.linspace() <= 适用于回归
np.mean()
np.std()
```

`np.linspace()` 方法生成一组介于下限和上限之间的等间距数字。`np.mean()` 和 `np.std()` 方法分别计算一组数字的均值和标准差。清单 2.18 展示了 `sample_mean_std.py` 的内容，说明了如何从 NumPy 数组计算统计值。

### 清单 2.18：sample_mean_std.py

```python
import numpy as np

x2 = np.arange(8)
print('mean = ', x2.mean())
print('std  = ', x2.std())

x3 = (x2 - x2.mean())/x2.std()
print('x3 mean = ', x3.mean())
print('x3 std  = ', x3.std())
```

清单 2.18 包含一个 NumPy 数组 `x2`，由前八个整数组成。接下来，调用与 `x2` “关联”的 `mean()` 和 `std()` 方法，分别计算 `x2` 元素的均值和标准差。运行清单 2.18 的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
```

## 包含均值和标准差的代码示例

本节中的代码示例在上一节的基础上扩展了额外的统计值，清单 2.19 中的代码可用于任何数据分布。请记住，该代码示例使用随机数仅用于说明目的：在运行代码示例后，请将这些数字替换为来自 CSV 文件或其他包含有意义值的数据集的值。

此外，本节未提供关于四分位数含义的详细信息，但你可以在 https://en.wikipedia.org/wiki/Quartile 了解四分位数。

清单 2.19 展示了 `stat_values.py` 的内容，说明了如何显示来自随机数 NumPy 数组的各种统计值。

### 清单 2.19：stat_values.py

```python
import numpy as np

from numpy import percentile
from numpy.random import rand

# generate data sample
data = np.random.rand(1000)

# calculate quartiles, min, and max
quartiles = percentile(data, [25, 50, 75])
data_min, data_max = data.min(), data.max()

# print summary information
print('Minimum:  %.3f' % data_min)
print('Q1 value: %.3f' % quartiles[0])
print('Median:   %.3f' % quartiles[1])
print('Mean Val: %.3f' % data.mean())
print('Std Dev:  %.3f' % data.std())
print('Q3 value: %.3f' % quartiles[2])
print('Maximum:  %.3f' % data_max)
```

清单 2.19 中的数据样本（以粗体显示）来自 0 到 1 之间的均匀分布。NumPy 的 `percentile()` 函数计算观测值之间的线性插值（平均值），这对于在具有偶数个值的样本上计算中位数是必需的。正如你所推测的，NumPy 函数 `min()` 和 `max()` 计算数据样本中的最小值和最大值。运行清单 2.19 的输出如下：

```
Minimum:  0.000
Q1 value: 0.237
Median:   0.500
Mean Val: 0.495
Std Dev:  0.295
Q3 value: 0.747
Maximum:  0.999
```

## 截尾均值和加权均值

除了算术平均值外，还有称为截尾均值（也称为“截断均值”）和加权均值的变体。

*截尾均值*是一种稳健估计（即对异常值不敏感的度量）。作为截尾均值的一个简单示例，假设你有五个用于评估产品的分数：只需去掉最高分和最低分，然后计算剩余三个分数的平均值。如果你有多组五个分数，重复上述过程，然后计算截尾均值集合的平均值。

*加权均值*在样本数据不能代表数据集中不同组时非常有用。为代表性不足的组分配更大的权重，可以产生更能准确代表数据集中各组的加权均值。但是，请记住，异常值也会影响均值和加权均值。

加权均值与期望值相同。如果你不熟悉期望值的概念，假设集合 P = {p1, p2, . . . , pn} 是一个概率分布，这意味着集合 P 中的数值必须是非负的，并且总和等于 1。此外，假设 V = {v1, v2, . . . , vn} 是分配给产品 M 的 n 个特征的一组数值分数。例如，集合 V 中的值可以是某个范围内的正整数（例如，介于 1 和 10 之间），代表“奖励”。

那么该产品的*期望值* E 计算如下：

```
E = p1*v1 + p2*v2 + . . . + pn*vn
```

接下来几节中的 Python 代码示例包含一些来自 Matplotlib 的基本 API。代码示例从简单的线段示例开始，然后介绍线性回归。

## 处理平面中的直线（可选）

本节简要回顾了欧几里得平面中的直线，因此如果你熟悉此主题，可以跳过本节。一个经常被忽视的小点是，欧几里得平面中的直线具有无限长度。如果你选择一条直线上的两个不同点，那么这两个选定点之间的所有点构成一条*线段*。*射线*是一条“半无限”直线：当你选择一个点作为端点时，直线一侧的所有点构成一条射线。

例如，平面中 y 坐标为 0 的点形成一条沿 x 轴的直线，而 x 轴上 (0,0) 和 (1,0) 之间的点形成一条线段。此外，x 轴上位于 (0,0) 右侧的点形成一条射线，x 轴上位于 (0,0) 左侧的点也形成一条射线。

为了简单和方便，在本书中，我们将互换使用“直线”和“线段”这两个术语。现在，让我们深入了解欧几里得平面中直线的细节。以下是欧几里得平面中（非垂直）直线的方程：

```
y = m*x + b
```

m 的值是直线的斜率，b 的值是 y 截距（即非垂直直线与 y 轴相交的位置）。平面中直线的以下形式是包含垂直线的一般方程：

```
a*x + b*y + c = 0
```

但是，我们将不处理垂直线，因此我们将继续使用第一个公式。图 2.1 显示了三条水平线，其方程（从上到下）分别为 y = 3、y = 0 和 y = -3。

## 使用NUMPY和MATPLOTLIB绘制随机点

上一节包含了线段的简单示例，但代码推迟到第7章。本节和下一节包含使用Matplotlib API的代码示例，这些API未被讨论；然而，代码很直观，因此你可以推断其目的。此外，你可以在第7章（专注于数据可视化）中了解更多关于Matplotlib的知识，或阅读简短的在线教程以获取更多细节。

清单2.20展示了`np_plot.py`的内容，该文件说明了如何在平面中绘制多个点。

**清单2.20：np_plot.py**

```
import numpy as np
import matplotlib.pyplot as plt

x = np.random.randn(15,1)
y = 2.5*x + 5 + 0.2*np.random.randn(15,1)

plt.scatter(x,y)
plt.show()
```

清单2.20以两个`import`语句开始，随后通过NumPy的`randn()` API将`x`初始化为一组随机值。接下来，`y`被赋予一系列值，这些值由两部分组成：一个使用`x`值作为输入的线性方程，与一个随机化因子相结合。图2.5展示了清单2.20中代码生成的输出。

**图2.5** 具有潜在线性回归的数据集

## 使用NUMPY和MATPLOTLIB绘制二次函数

清单2.21展示了`np_plot_quadratic.py`的内容，该文件说明了如何在平面中绘制二次函数。

**清单2.21：`np_plot_quadratic.py`**

```
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-5,5,num=100)[:,None]
y = -0.5 + 2.2*x +0.3*x**3+ 2*np.random.randn(100,1)

plt.plot(x,y)
plt.show()
```

清单2.21以两个`import`语句开始，随后通过NumPy的`linspace()` API将`x`初始化为一系列值。接下来，`y`被赋予一系列符合二次方程的值，这些值基于变量`x`的值。图2.6展示了清单2.21中代码生成的输出。

**图2.6** 具有潜在线性回归的数据集，展示了清单2.21中代码生成的输出

既然你已经看到了各种折线图和散点图，让我们深入探讨线性回归，这是下一节的主题。

## 什么是线性回归？

线性回归创建于1805年，是统计分析和机器学习中的一个重要算法。任何像样的统计软件包都支持线性回归，并且无一例外地支持多项式回归。线性回归涉及直线，即一次多项式，而多项式回归涉及将次数大于一的多项式拟合到数据集。

广义上讲，线性回归找到最佳拟合超平面的方程来近似数据集，其中超平面的次数比数据集的维度少一。具体来说，如果数据集在欧几里得平面中，超平面就是一条直线；如果数据集在三维空间中，超平面就是一个“常规”平面。

当数据集中的点分布方式使得它们可以合理地被超平面近似时，线性回归是合适的。如果不是这样，那么你可以尝试将其他类型的多元多项式曲面拟合到数据集中的点。

请记住另外两个细节。首先，最佳拟合超平面不一定与数据集中的所有（甚至大多数）点相交。事实上，最佳拟合超平面可能与数据集中的*任何*点都不相交。最佳拟合超平面的目的是尽可能紧密地*近似*数据集中的点。其次，线性回归*不*同于曲线拟合，后者试图找到通过一组点的多项式。

关于曲线拟合的一些细节如下。给定平面中的n个点（其中没有两个点的x值相同），存在一个次数小于或等于n-1的多项式通过这些点。因此，一条直线（次数为1）将通过平面中任何一对非垂直的点。对于平面中的任意三个点，存在一个二次方程或一条直线通过这些点。

在某些情况下，存在次数更低的多项式。例如，考虑一组100个点，其中x值等于y值：显然，直线y = x（一个次数为1的多项式）通过所有这些点。

然而，一条直线在多大程度上“代表”平面中的一组点，取决于这些点能被直线近似的紧密程度。

## 什么是多元分析？

多元分析将欧几里得平面中直线的方程推广，其形式如下：

```
y = w1*x1 + w2*x2 + . . . + wn*xn + b
```

上述方程包含变量x1, x2, . . ., xn的线性组合。在本书中，我们通常处理涉及欧几里得平面中直线的数据集。

## 非线性数据集怎么办？

简单线性回归找到最适合数据集的直线，但如果数据集不适合平面中的直线怎么办？这是一个很好的问题！在这种情况下，我们寻找其他曲线来近似数据集，例如二次、三次或更高次多项式。然而，这些替代方案涉及权衡，我们将在后面讨论。

另一种可能性是使用连续分段线性函数，该函数由一组线段组成，其中相邻线段是连接的。如果一对或多对相邻线段不连接，那么它是一个分段线性函数（即函数是不连续的）。在任何一种情况下，线段的次数为一，这比高阶多项式具有更低的计算复杂度。

因此，给定平面中的一组点，在解决以下问题后，尝试找到最适合这些点的直线：

1.  我们如何知道一条直线“拟合”数据？
2.  如果不同类型的曲线更适合怎么办？
3.  “最佳拟合”意味着什么？

检查一条直线是否很好地拟合数据的一种方法是通过简单的视觉检查：在图表中显示数据，如果数据合理地符合直线的形状，那么直线可能是一个好的拟合。然而，这是一个主观的决定，图2.7显示了一个不适合直线的样本数据集。图2.7显示了一个包含四个不适合直线的点的数据集。

然而，如果一条直线似乎不适合数据，那么二次或三次（甚至更高次）多项式可能有更好的拟合潜力。让我们推迟非线性场景，并假设直线将是数据的良好拟合。对于这样的数据集，有一个众所周知的技术来找到最佳拟合直线：均方误差（MSE）。

## MSE（均方误差）公式

图2.8展示了MSE的公式。MSE是*实际y*值与*预测y*值之间差值的平方和，除以点的数量。请注意，预测的*y*值是如果该数据点实际上在最佳拟合直线上时，每个数据点将具有的*y*值。

一般来说，目标是最小化误差，这在确定线性回归的最佳拟合直线时起决定性作用。然而，当任何进一步减少误差的时间和/或成本被认为过高时，你可能会满足于一个“足够好”的值，这意味着这个决定不是一个纯粹的程序化决定。

图2.8展示了计算平面中一组点的最佳拟合直线的MSE公式。

*图2.8* MSE公式

## 其他误差类型

尽管本书中我们只讨论了线性回归的MSE，但还有其他类型的误差公式可用于线性回归，其中一些列举如下：

- MAE
- RMSE
- RMSProp
- MAE

MSE是上述误差类型的基础。例如，RMSE是均方根误差，即MSE的平方根。

MAE是平均绝对误差，它是*y*项差值的绝对值之和（而不是*y*项差值的平方）。

RMSProp优化器利用近期梯度的大小来规范化梯度。维护RMS（均方根，即MSE的平方根）梯度的移动平均值，然后将该项除以当前梯度。

尽管计算均方误差（MSE）的导数更容易（因为它是一个可微函数），但同样真实的是，MSE比平均绝对误差（MAE）更容易受到异常值的影响。原因很简单：一个平方项可能比一个项的绝对值之和大得多。例如，如果一个差值项是10，那么平方项100会被加到MSE中，而MAE中只加10。同样，如果一个差值项是-20，那么平方项400会被加到MSE中，而MAE中只加20（即-20的绝对值）。

## 非线性最小二乘法

在预测房价时，数据集包含广泛的数值，线性回归或随机森林等技术可能会导致模型“过拟合”具有最高值的样本，以减少诸如平均绝对误差之类的量。

在这种情况下，你可能希望使用一种误差度量，例如相对误差，它降低了拟合最大值样本的重要性。这种技术称为*非线性最小二乘法*，它可能使用基于对数的标签和预测值转换。

## 手动计算MSE

让我们看两个简单的图表，每个图表都包含一条近似于散点图中一组点的线。注意，这两组点的线段是相同的，但数据集略有不同。我们将手动计算两个数据集的MSE，并确定哪个MSE值更小。

图2.9显示了一组点和一条可能是数据最佳拟合线的候选线。

![](img/a0bba788cd900454d2e0644d25863ac3_71_0.png)

**图2.9** 近似于散点图点的折线图

图2.9中线的MSE计算如下：

```
MSE = 1*1 + (-1)*(-1) + (-1)*(-1) + 1*1 = 4
```

现在看图2.10，它也显示了一组点和一条可能是数据最佳拟合线的候选线。

![](img/a0bba788cd900454d2e0644d25863ac3_72_0.png)

图2.10中线的MSE计算如下：

```
MSE = (-2)*(-2) + 2*2 = 8
```

因此，图2.10中的线比图2.9中的线具有更小的MSE，这可能会让你感到惊讶（或者你猜对了吗？）

在这两个图中，我们轻松快速地计算了MSE，但通常情况下，这要困难得多。例如，如果我们在欧几里得平面上绘制10个不紧密拟合一条线的点，且各项涉及非整数值，我们可能需要一个计算器。更好的解决方案涉及NumPy函数，如下一节所述。

## 在NumPy中找到最佳拟合线

在本章前面，你看到了平面中直线的例子，包括水平线、斜线和平行线。这些线大多具有正斜率和非零的y截距。尽管在平面中存在数据点的散点图，其最佳拟合线具有负斜率，但本书中的例子涉及散点图，其最佳拟合线具有正斜率。

清单2.22显示了`find_best_fit.py`的内容，该文件说明了如何确定欧几里得平面中一组点的最佳拟合线。该解决方案基于“闭式”公式，这些公式可从统计学中获得。

### 清单2.22：find_best_fit.py

```python
import numpy as np

xs = np.array([1,2,3,4,5], dtype=np.float64)
ys = np.array([1,2,3,4,5], dtype=np.float64)

def best_fit_slope(xs,ys):
    m = (((np.mean(xs)*np.mean(ys))-np.mean(xs*ys)) /
         ((np.mean(xs)**2) - np.mean(xs**2)))
    b = np.mean(ys) - m * np.mean(xs)

    return m, b

m,b = best_fit_slope(xs,ys)
print('m:',m,'b:',b)
```

清单2.22以两个NumPy数组`xs`和`ys`开始，它们用前五个正整数初始化。Python函数`best_fit_slope()`计算一组数字的`m`（斜率）和`b`（y截距）的最佳值。清单2.22的输出如下：

```
m: 1.0 b: 0.0
```

注意，NumPy数组`xs`和`ys`是相同的，这意味着这些点位于斜率为1的恒等函数上。通过简单的外推，点(0,0)也是同一条线上的点。因此，这条线的y截距必须等于0。

如果你感兴趣，可以在线搜索以找到`m`和`b`值的推导。在本章中，我们将跳过推导，继续进行计算MSE的示例。第一个示例涉及手动计算MSE，然后是一个使用NumPy公式执行计算的示例。

## 通过逐次逼近计算MSE（1）

本节包含一个代码示例，该示例使用一种简单技术来逐次确定最佳拟合线的斜率和y截距的更好近似值。回想一下，导数的近似值是“delta y”除以“delta x”的比率。“delta”值分别计算函数上两个附近点(x1, y1)和(x2, y2)的y值和x值的差值。因此，基于delta的近似比率为(y2-y1) / (x2-x1)。

本节中的技术涉及对“delta”值的简化近似：我们假设分母等于1。因此，我们只需要计算“delta”值的分子：在本代码示例中，这些分子是变量`dw`和`db`。

清单2.23显示了`plain_linreg1.py`的内容，该文件说明了如何使用模拟数据计算MSE。

### 清单2.23：plain_linreg1.py

```python
import numpy as np
import matplotlib.pyplot as plt

X = [0,0.12,0.25,0.27,0.38,0.42,0.44,0.55,0.92,1.0]
Y = [0,0.15,0.54,0.51,0.34,0.1, 0.19,0.53,1.0,0.58]

losses = []
#步骤1：参数初始化
W = 0.45 # 初始斜率
b = 0.75 # 初始y截距

for i in range(1, 100):
    #步骤2：计算损失
    Y_pred = np.multiply(W, X) + b
    loss_error = 0.5 *  (Y_pred - Y)**2
    loss = np.sum(loss_error)/10

    #步骤3：计算dw和db
    db = np.sum((Y_pred - Y))
    dw = np.dot((Y_pred - Y), X)
    losses.append(loss)

    #步骤4：更新参数：
    W = W - 0.01*dw
    b = b - 0.01*db

    if i%10 == 0:
        print("Loss at", i,"iteration = ", loss)

#步骤5：通过for循环重复1000次迭代

#绘制损失与迭代次数的关系图
print("W = ", W,"& b = ",  b)
plt.plot(losses)
plt.ylabel('loss')
plt.xlabel('iterations (per tens)')
plt.show()
```

清单2.23定义了变量X和Y，它们是简单的数字数组（这是我们的数据集）。接下来，losses数组被初始化为空数组，我们将把连续的损失近似值附加到这个数组中。变量W和b对应于斜率和y截距，它们分别用值0.45和0.75初始化（你可以随意尝试这些值）。

清单2.23的下一部分是一个执行100次的for循环。在每次迭代中，计算变量Y_pred、loss_error和loss，它们分别对应于预测值、误差和损失（记住：我们正在执行线性回归）。然后，loss的值（即当前迭代的误差）被附加到losses数组中。

接下来，计算变量dw和db：这些对应于我们将用于分别更新w和b值的“delta w”和“delta b”。代码如下：

```
#步骤4：更新参数：
w = w - 0.01*dw
b = b - 0.01*db
```

注意，dw和db都乘以值0.01，这是我们的“学习率”的值（你也可以尝试这个值）。

下一个代码片段显示当前成本，这是在循环的每第十次迭代时执行的。当循环完成执行时，显示w和b的值，并显示一个图表，其中垂直轴显示成本值，水平轴显示循环迭代次数。清单2.23的输出如下：

```
Loss at 10 iteration = 0.04114630674619491
Loss at 20 iteration = 0.026706242729839395
Loss at 30 iteration = 0.024738889446900423
Loss at 40 iteration = 0.023850565034634254
Loss at 50 iteration = 0.0231499048706651
Loss at 60 iteration = 0.02255361434242207
Loss at 70 iteration = 0.0220425055291673
Loss at 80 iteration = 0.021604128492245713
Loss at 90 iteration = 0.021228111750568435
w = 0.47256473531193927 & b = 0.19578262688662174
```

图2.11显示了清单2.23的成本与迭代次数的关系图。

![](img/a0bba788cd900454d2e0644d25863ac3_75_0.png)

**图2.11** 成本与迭代次数的关系图

## 通过逐次逼近法计算均方误差（MSE）（2）

在上一节中，你了解了如何计算“delta”近似值，以确定二维平面中一组点的最佳拟合直线方程。本节中的示例通过添加一个表示训练轮数（epochs）的外部循环，对上一节的代码进行了泛化。训练轮数指定了内部循环执行的次数。
清单 2.24 展示了 `plain_linreg2.py` 的内容，该示例说明了如何使用模拟数据计算 MSE。

**清单 2.24：plain_linreg2.py**

```python
import numpy as np
import matplotlib.pyplot as plt

# %matplotlib inline
X = [0,0.12,0.25,0.27,0.38,0.42,0.44,0.55,0.92,1.0]
Y = [0,0.15,0.54,0.51, 0.34,0.1,0.19,0.53,1.0,0.58]

#uncomment to see a plot of X versus Y values
#plt.plot(X,Y)
#plt.show()

losses = []
#Step 1: Parameter initialization
W = 0.45
b = 0.75

epochs = 100
lr = 0.001

for j in range(1, epochs):
    for i in range(1, 100):
        #Step 2: Calculate Loss
        Y_pred = np.multiply(W, X) + b
        Loss_error = 0.5 * (Y_pred - Y)**2
        loss = np.sum(Loss_error)/10

        #Step 3: Calculate dW and db
        db = np.sum((Y_pred - Y))
        dw = np.dot((Y_pred - Y), X)
        losses.append(loss)

        #Step 4: Update parameters:
        W = W - lr*dw
        b = b - lr*db

        if i%50 == 0:
            print("Loss at epoch", j,"= ", loss)

#Plot loss versus # of iterations
print("W = ", W,"& b = ",  b)
plt.plot(losses)
plt.ylabel('loss')
plt.xlabel('iterations (per tens)')
plt.show()
```

将清单 2.24 的新内容（以粗体显示）与清单 2.23 的内容进行比较：变化很小，主要区别在于内部循环在每次外部循环迭代时执行 100 次，而外部循环也执行 100 次。清单 2.24 的输出如下：

```
('Loss at epoch', 1, '= ', 0.07161762489862147)
('Loss at epoch', 2, '= ', 0.030073922512586938)
('Loss at epoch', 3, '= ', 0.025415528992988472)
('Loss at epoch', 4, '= ', 0.024227826373677794)
('Loss at epoch', 5, '= ', 0.02346241967071181)
('Loss at epoch', 6, '= ', 0.022827707922883803)
('Loss at epoch', 7, '= ', 0.022284262669854064)
('Loss at epoch', 8, '= ', 0.02181735173716673)
('Loss at epoch', 9, '= ', 0.021416050179776294)
('Loss at epoch', 10, '= ', 0.02107112540934384)
// details omitted for brevity
('Loss at epoch', 90, '= ', 0.018960749188638278)
('Loss at epoch', 91, '= ', 0.01896074755776306)
('Loss at epoch', 92, '= ', 0.018960746155994725)
('Loss at epoch', 93, '= ', 0.018960744951148113)
('Loss at epoch', 94, '= ', 0.018960743915559485)
('Loss at epoch', 95, '= ', 0.018960743025451313)
('Loss at epoch', 96, '= ', 0.018960742260386375)
('Loss at epoch', 97, '= ', 0.018960741602798474)
('Loss at epoch', 98, '= ', 0.018960741037589136)
('Loss at epoch', 99, '= ', 0.018960740551780944)
('W = ', 0.6764145874436108, '& b = ', 0.09976839618922698)
```

图 2.12 展示了清单 2.24 的损失与迭代次数关系图。

![图 2.12：损失与迭代次数关系图](img/a0bba788cd900454d2e0644d25863ac3_77_0.png)

**图 2.12** 损失与迭代次数关系图

请注意，图 2.12 的水平轴上有 10,000 次迭代，而图 2.11 的水平轴上只有 100 次迭代。

## GOOGLE COLLABORATORY

根据硬件不同，基于 GPU 的 TF 2 代码通常比基于 CPU 的 TF 2 代码快至少 15 倍。然而，一块好的 GPU 的成本可能是一个重要因素。虽然 NVIDIA 提供 GPU，但这些消费级 GPU 并未针对多 GPU 支持进行优化（而 TF 2 *支持*多 GPU）。

幸运的是，Google Colaboratory 是一个经济实惠的替代方案，它提供免费的 GPU 支持，并且可以作为 Jupyter notebook 环境运行。此外，Google Colaboratory 在云端执行你的代码，无需任何配置，可通过 https://colab.research.google.com/notebooks/welcome.ipynb 访问。

Jupyter notebook 适用于训练简单模型和快速测试想法。Google Colaboratory 使得上传本地文件、在 Jupyter notebook 中安装软件，甚至将 Google Colaboratory 连接到本地机器上的 Jupyter 运行时变得轻而易举。

Colaboratory 支持的一些功能包括使用 GPU 执行 TF 2、使用 Matplotlib 进行可视化，以及能够通过使用 `File > Save a copy to Github` 将你的 Google Colaboratory notebook 副本保存到 Github。

此外，你只需将路径添加到 URL `colab.research.google.com/github/`，即可加载 GitHub 上的任何 `.ipynb` 文件（详情请参阅 Colaboratory 网站）。

Google Colaboratory 还支持其他技术，例如 HTML 和 SVG，使你能够在 Google Colaboratory 中的 notebook 中渲染基于 SVG 的图形。请记住，你在 Google Colaboratory notebook 中安装的任何软件仅在当前会话期间可用：如果你注销后再次登录，你需要执行与之前 Google Colaboratory 会话期间相同的安装步骤。

Google Colaboratory 还有一个*非常*好的功能：你可以每天免费在 GPU 上执行代码长达十二小时。这种免费的 GPU 支持对于本地机器上没有合适 GPU 的人（这可能是大多数用户）来说极其有用。现在，他们可以在不到 20 或 30 分钟内启动 TF 2 代码来训练神经网络，而这个过程原本需要数小时的基于 CPU 的执行时间。

你可以使用以下命令在 Google Colaboratory notebook 中启动 Tensorboard（将指定目录替换为你自己的位置）：

```
%tensorboard --logdir /logs/images
```

请记住以下关于 Google Colaboratory 的细节。首先，每当你连接到 Google Colaboratory 中的服务器时，你就会启动一个*会话*。

你可以在会话中使用 CPU（默认）、GPU 或 TPU（免费提供）执行代码，并且可以在会话中无时间限制地执行代码。但是，如果你为会话选择了 GPU 选项，*只有前 12 小时的 GPU 执行时间是免费的*。在同一会话中任何额外的 GPU 时间都会产生少量费用（详情请参阅网站）。

另一点需要记住的是，你在给定会话期间在 Jupyter notebook 中安装的任何软件在退出该会话时*不会*被保存。例如，以下代码片段在 Jupyter notebook 中安装了 TFLearn：

```
!pip install tflearn
```

当你退出当前会话并稍后启动新会话时，你需要再次安装 TFLearn，以及你在任何先前会话中安装的任何其他软件（例如 Github 仓库）。

顺便提一下，你也可以在 Google Colaboratory 中运行 TF 2 代码和 TensorBoard。请访问此 URL 获取更多信息：

https://www.tensorflow.org/tensorboard/r2/tensorboard_in_notebooks

### 在 Google Colaboratory 中上传 CSV 文件

清单 2.25 展示了 `upload_csv_file.ipynb` 的内容，该示例说明了如何在 Google Colaboratory notebook 中上传 CSV 文件。

**清单 2.25：upload_csv_file.ipynb**

```python
import pandas as pd

from google.colab import files
uploaded = files.upload()

df = pd.read_csv("weather_data.csv")
print("dataframe df:")
df
```

清单 2.25 上传了 CSV 文件 `weather_data.csv`，其内容未显示，因为对于本示例来说并不重要。以粗体显示的代码是上传 CSV 文件所需的 Colaboratory 特定代码。当你运行此代码时，你会看到一个标有“Browse”的小按钮，你必须点击它，然后选择代码片段中列出的 CSV 文件。完成此操作后，其余代码将执行，你将在浏览器会话中看到 CSV 文件的内容。

> **注意** 如果你想在 Google Colaboratory 中成功运行此 Jupyter notebook，必须提供 CSV 文件 `weather_data.csv`。

## 总结

本章向你介绍了 Python 的 NumPy 库。你学习了如何编写包含循环、数组和列表的 Python 脚本。你还了解了如何使用点积、`reshape()` 方法、使用 Matplotlib 绘图（在第 6 章中将更详细地讨论）以及线性回归示例。

然后你学习了如何处理数组的子范围，以及向量和数组的负子范围，这两者在机器学习任务中提取数据集部分时都非常有用。你还看到了其他各种 NumPy 操作，例如 `reshape()` 方法，这在处理图像文件时非常有用。

接下来，你学习了如何使用 NumPy 进行线性回归、均方误差（MSE），以及如何使用 NumPy 的 `linspace()` 方法计算 MSE。最后，你初步了解了 Google Colaboratory，在那里你可以在启动 Jupyter notebook 时利用免费的 GPU 时间。

# 第三章

# PANDAS与数据可视化

本章介绍Pandas库，并包含各种代码示例，以展示一些实用的Pandas功能。正如你将看到的，每个小节的标题都清楚地表明了其内容，因此你可以轻松浏览本章，找到那些包含对你来说是新知识的部分。这种方法将帮助你在阅读本章内容时高效利用时间。

本章的第一部分简要介绍了Pandas，随后是展示如何定义Pandas DataFrame并显示其属性的代码示例。请记住，本章专注于Pandas DataFrame。有一个代码块展示了如何定义一个Pandas Series，如果你想了解更多关于Pandas Series的信息，可以在线搜索更多信息。

本章的第二部分讨论了你可以创建的各种类型的DataFrame，例如数值型和布尔型DataFrame。此外，你将看到使用NumPy函数和随机数创建DataFrame的示例。你还将看到在Python字典和基于JSON的数据之间进行转换的示例，以及如何从基于JSON的数据创建Pandas DataFrame。

## 什么是PANDAS？

Pandas是一个Python库，与其他Python库（如NumPy、Matplotlib等）兼容。通过打开命令行并调用以下命令来安装Pandas（适用于Python 3.x）：

```
pip3 install pandas
```

在许多方面，Pandas库具有电子表格的语义，它也适用于各种文件类型，如xsl、xml、html、csv文件。Pandas提供了一种名为`DataFrame`的数据类型（类似于`Python`字典），具有极其强大的功能（类似于电子表格的功能）。

## Pandas DataFrame

简而言之，`Pandas DataFrame`是一种二维数据结构，从行和列的角度来思考这种数据结构会很方便。`DataFrame`可以带有标签（行和列），并且列可以包含不同的数据类型。数据集的来源可以是数据文件、数据库表、Web服务等。`Pandas DataFrame`的功能包括：

- 数据框方法
- 数据框统计
- 分组、透视和重塑
- 处理缺失数据
- 连接数据框

## 数据框与数据清理任务

你需要执行的具体任务取决于数据集的结构和内容。通常，你将执行包含以下步骤的工作流程（不一定总是按此顺序），所有这些都可以使用`Pandas DataFrame`完成：

- 将数据读入DataFrame
- 显示DataFrame的顶部
- 显示列数据类型
- 显示非缺失值
- 用某个值替换NA
- 遍历各列
- 每列的统计信息
- 查找缺失值
- 缺失值总数
- 缺失值百分比
- 对表格值进行排序
- 打印摘要信息
- 缺失值超过50%的列
- 重命名列

## 一个PANDAS DATAFRAME示例

清单3.1展示了`pandas_df.py`的内容，该文件说明了如何定义几个`Pandas DataFrame`并显示其内容。

### 清单3.1：pandas_df.py

```
import pandas as pd
import numpy as np

myvector1 = np.array([1,2,3,4,5])
print("myvector1:")
print(myvector1)
print()

mydf1 = pd.DataFrame(myvector1)
print("mydf1:")
print(mydf1)
print()

myvector2 = np.array([i for i in range(1,6)])
print("myvector2:")
print(myvector2)
print()

mydf2 = pd.DataFrame(myvector2)
print("mydf2:")
print(mydf2)
print()

myarray = np.array([[10,30,20],
[50,40,60],[1000,2000,3000]])
print("myarray:")
print(myarray)
print()

mydf3 = pd.DataFrame(myarray)
print("mydf3:")
print(mydf3)
print()
```

清单3.1以Pandas和NumPy的标准导入语句开始，接着定义了两个一维NumPy数组和一个二维NumPy数组。NumPy语法你应该很熟悉（网上有很多基础教程）。每个NumPy变量后面都跟着一个对应的Pandas DataFrame：mydf1、mydf2和mydf3。现在运行清单3.1中的代码，你将看到以下输出，你可以比较NumPy数组和Pandas DataFrame：

```
myvector1:
[1 2 3 4 5]

mydf1:
   0
0  1
1  2
2  3
3  4
4  5

myvector2:
[1 2 3 4 5]

mydf2:
    0
0  1
1  2
2  3
3  4
4  5

myarray:
[[10  30  20]
 [50  40  60]
 [1000 2000 3000]]

mydf3:
        0     1     2
0    10    30    20
1    50    40    60
2  1000  2000  3000
```

此外，以下代码块展示了如何从两个Pandas Series构建一个Pandas DataFrame：

```
names = pd.Series(['SF', 'San Jose', 'Sacramento'])
sizes = pd.Series([852469, 1015785, 485199])
df = pd.DataFrame({'Cities': names, 'Size': sizes})
print(df)
```

创建一个包含上述代码（以及所需的导入语句）的Python文件，当你运行该代码时，你将看到以下输出：

```
City name     sizes
0          SF  852469
1    San Jose  1015785
2  Sacramento   485199
```

## 描述一个PANDAS DATAFRAME

清单3.2展示了`pandas_df_describe.py`的内容，该文件说明了如何定义一个包含3x3整数值NumPy数组的Pandas DataFrame，其中DataFrame的行和列都带有标签。同时还展示了DataFrame的其他各种方面。

### 清单3.2：pandas_df_describe.py

```
import numpy as np
import pandas as pd

myarray = np.array([[10,30,20],
    [50,40,60],[1000,2000,3000]])

rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = pd.DataFrame(myarray, index=rownames,
    columns=colnames)
print("contents of df:")
print(mydf)
print()

print("contents of January:")
print(mydf['January'])
print()

print("Number of Rows:")
print(mydf.shape[0])
print()

print("Number of Columns:")
print(mydf.shape[1])
print()

print("Number of Rows and Columns:")
print(mydf.shape)
print()

print("Column Names:")
print(mydf.columns)
print()

print("Column types:")
print(mydf.dtypes)
print()

print("Description:")
print(mydf.describe())
print()
```

清单3.2以两个标准的`import`语句开始，然后是变量`myarray`，这是一个包含数字的3x3 NumPy数组。变量`rownames`和`colnames`分别提供了Pandas DataFrame `mydf`的行名和列名，该DataFrame使用指定的数据源（即`myarray`）初始化为一个Pandas DataFrame。

下面输出的第一部分只需要一个`print`语句（它只是显示`mydf`的内容）。输出的第二部分是通过调用任何NumPy DataFrame都可用的`describe()`方法生成的。`describe()`方法非常有用：你将看到各种统计量，如均值、标准差、最小值和最大值（按列计算，而不是按行），以及第25、50和75百分位数的值。清单3.2的输出如下：

```
contents of df:
          January  February  March
apples         10        30     20
oranges        50        40     60
beer         1000      2000   3000

contents of January:
apples       10
oranges      50
beer       1000
Name: January, dtype: int64

Number of Rows:
3

Number of Columns:
3

Number of Rows and Columns:
(3, 3)

Column Names:
Index(['January', 'February', 'March'], dtype='object')

Column types:
January      int64
February     int64
March        int64
dtype: object

Description:
           January      February         March
count    3.000000     3.000000     3.000000
mean   353.333333   690.000000  1026.666667
std    560.386771  1134.504297  1709.073823
min     10.000000    30.000000    20.000000
25%     30.000000    35.000000    40.000000
50%     50.000000    40.000000    60.000000
75%    525.000000  1020.000000  1530.000000
max   1000.000000  2000.000000  3000.000000
```

## PANDAS布尔型DataFrame

Pandas支持对DataFrame进行布尔运算，例如逻辑或、逻辑与以及一对DataFrame的逻辑非。清单3.3展示了`pandas_boolean_df.py`的内容，该文件说明了如何定义一个行和列都是布尔值的Pandas DataFrame。

### 清单3.3：pandas_boolean_df.py

```
import pandas as pd

df1 = pd.DataFrame({'a': [1, 0, 1], 'b': [0, 1, 1] },
                   dtype=bool)
df2 = pd.DataFrame({'a': [0, 1, 1], 'b': [1, 1, 0] },
                   dtype=bool)

print("df1 & df2:")
print(df1 & df2)
```

print("df1 | df2:")
print(df1 | df2)

print("df1 ^ df2:")
print(df1 ^ df2)

清单 3.3 初始化了 DataFrame `df1` 和 `df2`，然后计算了 `df1 & df2`、`df1 | df2` 和 `df1 ^ df2`，它们分别表示 `df1` 和 `df2` 的逻辑与、逻辑或和逻辑非。运行清单 3.3 中代码的输出如下：

```
df1 & df2:
      a     b
0  False  False
1  False   True
2   True  False
df1 | df2:
      a     b
0   True   True
1   True   True
2   True   True
df1 ^ df2:
      a     b
0   True   True
1   True  False
2  False   True
```

## 转置 Pandas DataFrame

`T` 属性（以及 `transpose` 函数）使你能够生成 Pandas DataFrame 的转置，类似于 NumPy 的 `ndarray`。例如，以下代码片段定义了一个 Pandas DataFrame `df1`，然后显示 `df1` 的转置：

```
df1 = pd.DataFrame({'a': [1, 0, 1], 'b': [0, 1, 1]},
                  dtype=int)

print("df1.T:")
print(df1.T)
```

输出如下：

```
df1.T:
   0  1  2
a  1  0  1
b  0  1  1
```

以下代码片段定义了 Pandas DataFrame `df1` 和 `df2`，然后显示它们的和：

```
df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1]},
                  dtype=int)
df2 = pd.DataFrame({'a' : [3, 3, 3], 'b' : [5, 5, 5]},
    dtype=int)

print("df1 + df2:")
print(df1 + df2)
```

输出如下：

```
df1 + df2:
   a  b
0  4  5
1  3  6
2  4  6
```

## PANDAS DATAFRAME 与随机数

### 清单 3.4：pandas_random_df.py

```
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randint(1, 5, size=(5, 2)),
    columns=['a','b'])
df = df.append(df.agg(['sum', 'mean']))

print("Contents of data frame:")
print(df)
```

清单 3.4 定义了一个 Pandas DataFrame `df`，它由 5 行 2 列介于 1 到 5 之间的随机整数组成。注意 `df` 的列被标记为 "a" 和 "b"。此外，接下来的代码片段追加了两行，分别包含两列数字的总和与平均值。清单 3.4 的输出如下：

```
a       b
0   1.0     2.0
1   1.0     1.0
2   4.0     3.0
3   3.0     1.0
4   1.0     2.0
sum 10.0     9.0
mean 2.0     1.8
```

### 清单 3.5：pandas_combine_df.py

```
import pandas as pd
import numpy as np

df = pd.DataFrame({'foo1' : np.random.randn(5),
                   'foo2' : np.random.randn(5)})

print("contents of df:")
print(df)

print("contents of foo1:")
print(df.foo1)

print("contents of foo2:")
print(df.foo2)
```

清单 3.5 定义了一个 Pandas DataFrame `df`，它由 5 行 2 列（标记为 "foo1" 和 "foo2"）介于 0 到 5 之间的随机实数组成。清单 3.5 的下一部分显示了 `df` 和 `foo1` 的内容。清单 3.5 的输出如下：

```
contents of df:
        foo1      foo2
0  0.274680 -0.848669
1 -0.399771 -0.814679
2  0.454443 -0.363392
3  0.473753  0.550849
4 -0.211783 -0.015014
contents of foo1:
0    0.256773
1    1.204322
2    1.040515
3   -0.518414
4    0.634141
Name: foo1, dtype: float64
contents of foo2:
0   -2.506550
1   -0.896516
2   -0.222923
3    0.934574
4    0.527033
Name: foo2, dtype: float64
```

## 将分类数据转换为数值数据

机器学习中的一个常见任务是将包含字符数据的特征转换为包含数值数据的特征。清单 3.6 显示了 `sometext.tsv` 的内容，其中包含标记数据（垃圾邮件或正常邮件），该数据用于清单 3.7（在清单 3.6 之后显示）中展示的代码示例。

### 清单 3.6：sometext.tsv

```
type    text
ham     I'm telling the truth
spam    What a deal such a deal!
spam    Free vacation for your family
ham     Thank you for your help
spam    Spring break next week!
ham     I received the documents
spam    One million dollars for you
ham     My wife got covid19
spam    You might have won the prize
ham     Everyone is in good health
```

### 清单 3.7：cat2numeric.py

```
import pandas as pd
import numpy as np

df = pd.read_csv('sometext.tsv', delimiter='\t')

print("=> First five rows (before):")
print(df.head(5))
print("-----------------------------")

# map ham/spam to 0/1 values:
df['type'] = df['type'].map( {'ham':0 , 'spam':1} )

print("=> First five rows (after):")
print(df.head(5))
print("-----------------------------")
```

清单 3.7 使用 csv 文件 `sometext.tsv` 的内容初始化 DataFrame `df`，然后通过调用 `df.head(5)` 显示前五行的内容，这也是默认显示的行数。清单 3.7 中的下一个代码片段调用 `map()` 方法，将标记为 `type` 的列中所有出现的 `ham` 替换为 0，将所有出现的 `spam` 替换为 1，如下所示：

```
df['type'] = df['type'].map( {'ham':0 , 'spam':1} )
```

清单 3.7 的最后一部分再次调用 `head()` 方法，以显示重命名 `type` 列内容后数据集的前五行。运行清单 3.7 中的代码，你将看到以下输出：

```
=> First five rows (before):
   type                          text
0  ham      Available only for today
1  ham          I'm joking with you
2  spam  Free entry in 2 a wkly comp
3  ham          U dun say so early hor
4  ham  I don't think he goes to usf
-----------------------------
=> First five rows (after):
   type                          text
0  0      Available only for today
1  0          I'm joking with you
2  1  Free entry in 2 a wkly comp
3  0          U dun say so early hor
4  0  I don't think he goes to usf
-----------------------------------
```

作为另一个例子，清单 3.8 显示了 `shirts.csv` 的内容，清单 3.9 显示了 `shirts.py` 的内容，它展示了四种将分类数据转换为数值数据的技术。

### 清单 3.8：shirts.csv

```
type,ssize
shirt,xxlarge
shirt,xxlarge
shirt,xlarge
shirt,xlarge
shirt,xlarge
shirt,large
shirt,medium
shirt,small
shirt,small
shirt,xsmall
shirt,xsmall
shirt,xsmall
```

### 清单 3.9：shirts.py

```
import pandas as pd

shirts = pd.read_csv("shirts.csv")
print("shirts before:")
print(shirts)
print()

# TECHNIQUE #1:
#shirts.loc[shirts['ssize']=='xxlarge','size'] = 4
#shirts.loc[shirts['ssize']=='xlarge', 'size'] = 4
#shirts.loc[shirts['ssize']=='large',  'size'] = 3
#shirts.loc[shirts['ssize']=='medium', 'size'] = 2
#shirts.loc[shirts['ssize']=='small',  'size'] = 1
#shirts.loc[shirts['ssize']=='xsmall', 'size'] = 1

# TECHNIQUE #2:
#shirts['ssize'].replace('xxlarge', 4, inplace=True)
#shirts['ssize'].replace('xlarge',  4, inplace=True)
#shirts['ssize'].replace('large',   3, inplace=True)
#shirts['ssize'].replace('medium',  2, inplace=True)
#shirts['ssize'].replace('small',   1, inplace=True)
#shirts['ssize'].replace('xsmall',  1, inplace=True)

# TECHNIQUE #3:
#shirts['ssize'] = shirts['ssize'].apply({'xxlarge':4,
'xlarge':4, 'large':3, 'medium':2, 'small':1, 'xsmall':1}.get)

# TECHNIQUE #4:
shirts['ssize'] = shirts['ssize'].replace(regex='xlarge',
value=4)
shirts['ssize'] = shirts['ssize'].replace(regex='large',
value=3)
shirts['ssize'] = shirts['ssize'].replace(regex='medium',
value=2)
shirts['ssize'] = shirts['ssize'].replace(regex='small',
value=1)

print("shirts after:")
print(shirts)
```

清单 3.9 以一个包含六条语句的代码块开始，该代码块使用与字符串的直接比较来进行数值替换。例如，以下代码片段将所有出现的字符串 `xxlarge` 替换为值 4：

```
shirts.loc[shirts['ssize']=='xxlarge','size'] = 4
```

第二个代码块由六条语句组成，使用 `replace()` 方法执行相同的更新，其中一个示例如下所示：

```
shirts['ssize'].replace('xxlarge', 4, inplace=True)
```

第三个代码块由一条语句组成，使用 `apply()` 方法执行相同的更新，如下所示：

```
shirts['ssize'] = shirts['ssize'].apply({'xxlarge':4,
'xlarge':4, 'large':3, 'medium':2, 'small':1, 'xsmall':1}.
get)
```

第四个代码块由四条语句组成，使用正则表达式执行相同的更新，其中一个示例如下所示：

```
shirts['ssize'] = shirts['ssize'].replace(regex='xlarge',
value=4)
```

由于前面的代码片段同时匹配 `xxlarge` 和 `xlarge`，因此我们只需要四条语句而不是六条语句。如果你不熟悉正则表达式，可以找到介绍正则表达式的在线文章。现在运行清单 3.9 中的代码，你将看到以下输出：

```
shirts before:
   type      ssize
0  shirt   xxlarge
1  shirt   xxlarge
2  shirt    xlarge
3  shirt    xlarge
4  shirt    xlarge
5  shirt     large
6  shirt    medium
7  shirt     small
8  shirt     small
9  shirt    xsmall
10 shirt    xsmall
11 shirt    xsmall

shirts after:
   type  ssize
0  shirt      4
1  shirt      4
2  shirt      4
3  shirt      4
4  shirt      4
5  shirt      3
6  shirt      2
7  shirt      1
8  shirt      1
9  shirt      1
10 shirt      1
11 shirt      1
```

衬衫 小号
9 衬衫 加小号
10 衬衫 加小号
11 衬衫 加小号

衬衫处理后：
    类型  尺码
0  衬衫     4
1  衬衫     4
2  衬衫     4
3  衬衫     4
4  衬衫     4
5  衬衫     3
6  衬衫     2
7  衬衫     1
8  衬衫     1
9  衬衫     1
10 衬衫     1
11 衬衫     1

## 在PANDAS中匹配和拆分字符串

清单3.10展示了`shirts_str.py`的内容，该示例说明了如何将列值与初始字符串进行匹配，以及如何根据字母拆分列值。

### 清单3.10：shirts_str.py

```python
import pandas as pd

shirts = pd.read_csv("shirts.csv")
print("shirts:")
print(shirts)
print()

print("shirts starting with xl:")
print(shirts[shirts.ssize.str.startswith('xl')])
print()

print("Exclude 'xlarge' shirts:")
print(shirts[shirts['ssize'] != 'xlarge'])
print()

print("first three letters:")
shirts['sub1'] = shirts['ssize'].str[:3]
print(shirts)
print()

print("split ssize on letter 'a':")
shirts['sub2'] = shirts['ssize'].str.split('a')
print(shirts)
print()
```

```python
print("Rows 3 through 5 and column 2:")
print(shirts.iloc[2:5, 2])
print()
```

清单3.10使用CSV文件shirts.csv的内容初始化DataFrame df，然后显示DataFrame的内容。清单3.10中的下一个代码片段使用startswith()方法匹配以字母xl开头的衬衫类型，随后是一个显示尺寸不等于字符串xlarge的衬衫的代码片段。

下一个代码片段使用构造str[:3]来显示衬衫类型的前三个字母，随后是一个使用split()方法根据字母“a”拆分衬衫类型的代码片段。最后一个代码片段调用iloc[2:5,2]来显示第3到第5行（包含）以及仅第二列的内容。清单3.10的输出如下：

```
shirts:
    type    ssize
0   shirt   xxlarge
1   shirt   xxlarge
2   shirt   xlarge
3   shirt   xlarge
4   shirt   xlarge
5   shirt   large
6   shirt   medium
7   shirt   small
8   shirt   small
9   shirt   xsmall
10  shirt   xsmall
11  shirt   xsmall
```

```
shirts starting with xl:
    type    ssize
2   shirt   xlarge
3   shirt   xlarge
4   shirt   xlarge
```

```
Exclude 'xlarge' shirts:
    type    ssize
0   shirt   xxlarge
1   shirt   xxlarge
5   shirt   large
6   shirt   medium
7   shirt   small
8   shirt   small
9   shirt   xsmall
10  shirt   xsmall
11  shirt   xsmall
```

```
first three letters:
    type    ssize   sub1
0   shirt   xxlarge xxl
1   shirt   xxlarge xxl
2    shirt   xlarge  xla
3    shirt   xlarge  xla
4    shirt   xlarge  xla
5    shirt   large   lar
6    shirt   medium  med
7    shirt   small   sma
8    shirt   small   sma
9    shirt   xsmall  xsm
10   shirt   xsmall  xsm
11   shirt   xsmall  xsm
```

```
split ssize on letter 'a':
    type    ssize   sub1    sub2
0   shirt   xxlarge xxl     [xxl, rge]
1   shirt   xxlarge xxl     [xxl, rge]
2   shirt   xlarge  xla     [xl, rge]
3   shirt   xlarge  xla     [xl, rge]
4   shirt   xlarge  xla     [xl, rge]
5   shirt   large   lar     [l, rge]
6   shirt   medium  med     [medium]
7   shirt   small   sma     [sm, ll]
8   shirt   small   sma     [sm, ll]
9   shirt   xsmall  xsm     [xsm, ll]
10  shirt   xsmall  xsm     [xsm, ll]
11  shirt   xsmall  xsm     [xsm, ll]
```

```
Rows 3 through 5 and column 2:
2    xlarge
3    xlarge
4    xlarge
Name: ssize, dtype: object
```

## 在PANDAS中合并和拆分列

清单3.11展示了`employees.csv`的内容，清单3.12展示了`emp_merge_split.py`的内容，该示例说明了如何合并和拆分CSV文件的列。

### 清单3.11：employees.csv

```
name,year,month
Jane-Smith,2015,Aug
Dave-Smith,2020,Jan
Jane-Jones,2018,Dec
Jane-Stone,2017,Feb
Dave-Stone,2014,Apr
Mark-Aster,,Oct
Jane-Jones,NaN,Jun
```

### 清单3.12：emp_merge_split.py

```python
import pandas as pd

emps = pd.read_csv("employees.csv")
print("emps:")
print(emps)
print()

emps['year']  = emps['year'].astype(str)
emps['month'] = emps['month'].astype(str)

# separate column for first name and for last name:
emps['fname'],emps['lname'] = emps['name'].str.split("-",1).str

# concatenate year and month with a "#" symbol:
emps['hdate1'] = emps['year'].astype(str)+"#"+emps['month'].astype(str)

# concatenate year and month with a "-" symbol:
emps['hdate2'] = emps[['year','month']].agg('-'.join, axis=1)

print(emps)
print()
```

清单3.12使用CSV文件employees.csv的内容初始化DataFrame df，然后显示DataFrame的内容。接下来的两对代码片段调用astype()方法将year和month列的内容转换为字符串。

清单3.12中的下一个代码片段使用split()方法将name列拆分为fname和lname列，分别包含每个员工名字的名和姓：

```python
emps['fname'],emps['lname'] = emps['name'].str.split("-",1).str
```

下一个代码片段将year和month字符串的内容与“#”字符连接起来，创建一个名为hdate1的新列，如下所示：

```python
emps['hdate1'] = emps['year'].astype(str)+"#"+emps['month'].astype(str)
```

最后一个代码片段将year和month字符串的内容与“-”连接起来，创建一个名为hdate2的新列，如下所示：

```python
emps['hdate2'] = emps[['year','month']].agg('-'.join, axis=1)
```

现在运行清单3.12中的代码，你将看到以下输出：

```
emps:
          name    year month
0  Jane-Smith  2015.0   Aug
1  Dave-Smith  2020.0   Jan
2  Jane-Jones  2018.0   Dec
3  Jane-Stone  2017.0   Feb
4  Dave-Stone  2014.0   Apr
5  Mark-Aster    NaN   Oct
6  Jane-Jones    NaN   Jun

          name    year month  fname  lname    hdate1    hdate2
0  Jane-Smith  2015.0   Aug   Jane  Smith  2015.0#Aug  2015.0-Aug
1  Dave-Smith  2020.0   Jan   Dave  Smith  2020.0#Jan  2020.0-Jan
2  Jane-Jones  2018.0   Dec   Jane  Jones  2018.0#Dec  2018.0-Dec
3  Jane-Stone  2017.0   Feb   Jane  Stone  2017.0#Feb  2017.0-Feb
4  Dave-Stone  2014.0   Apr   Dave  Stone  2014.0#Apr  2014.0-Apr
5  Mark-Aster    NaN   Oct   Mark  Aster    nan#Oct    nan-Oct
6  Jane-Jones    NaN   Jun   Jane  Jones    nan#Jun    nan-Jun
```

关于以下代码片段的另一个细节：

```python
emps['fname'],emps['lname'] = emps['name'].str.split("-",1).str
```

会显示以下弃用警告信息：

```
#FutureWarning: Columnar iteration over characters
#will be deprecated in future releases.
```

## 合并PANDAS DATAFRAMES

Pandas支持DataFrame中的“concat”方法，用于连接DataFrame。清单3.13展示了concat_frames.py的内容，该示例说明了如何组合两个Pandas DataFrame。

### 清单3.13：concat_frames.py

```python
import pandas as pd

can_weather = pd.DataFrame({
    "city": ["Vancouver","Toronto","Montreal"],
    "temperature": [72,65,50],
    "humidity": [40, 20, 25]
})

us_weather = pd.DataFrame({
    "city": ["SF","Chicago","LA"],
    "temperature": [60,40,85],
    "humidity": [30, 15, 55]
})

df = pd.concat([can_weather, us_weather])
print(df)
```

清单3.13的第一行是导入语句，随后定义了Pandas DataFrame can_weather和us_weather，它们分别包含加拿大和美国城市的天气相关信息。Pandas DataFrame df是can_weather和us_weather的连接。清单3.13的输出如下：

```
        city  temperature  humidity
0  Vancouver           72        40
1    Toronto           65        20
2   Montreal           50        25
0         SF           60        30
1    Chicago           40        15
2         LA           85        55
```

## 使用PANDAS DATAFRAMES进行数据操作

作为一个简单的例子，假设我们有一个两人公司，按季度跟踪收入和支出，我们想计算每个季度的利润/亏损，以及整体的利润/亏损。
清单3.14展示了pandas_quarterly_df1.py的内容，该示例说明了如何定义一个包含收入相关值的Pandas DataFrame。

### 清单3.14：pandas_quarterly_df1.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost': [23500, 34000, 57000, 32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)

print("Entire Dataset:\n", df)
print("Quarter:\n", df.Quarter)
print("Cost:\n", df.Cost)
print("Revenue:\n", df.Revenue)
```

清单3.14定义了变量summary，其中包含我们两人公司关于成本和收入的硬编码季度信息。通常，这些硬编码值会被来自另一个来源（如csv文件）的数据所取代，因此将此代码示例视为说明Pandas DataFrame中可用功能的一种简单方式。
变量df是基于summary变量中的数据构建的Pandas DataFrame。三个print()语句分别显示季度、每季度的成本和每季度的收入。清单3.14的输出如下：

```
Entire Dataset:
   Cost Quarter  Revenue
0  23500      Q1    40000
1  34000      Q2    40000
2  57000      Q3    40000
3  32000      Q4    40000
Quarter:
0    Q1
1    Q2
2    Q3
3    Q4
Name: Quarter, dtype: object
Cost:
0    23500
1    34000
2    57000
3    32000
Name: Cost, dtype: int64
Revenue:
0    40000
1    40000
2    40000
3    40000
Name: Revenue, dtype: int64
```

## 使用PANDAS数据框进行数据操作（2）

在本节中，我们假设有一家两人公司，按季度跟踪收入和支出，我们希望计算每个季度的盈亏，以及整体盈亏。
清单3.15展示了`pandas_quarterly_df1.py`的内容，该文件演示了如何定义一个包含收入相关值的Pandas数据框。

### 清单3.15：pandas_quarterly_df2.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [-23500, -34000, -57000, -32000],
    'Revenue': [40000, 40000, 40000, 40000]
}
df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
print("Second Dataset:\n",df)
```

清单3.15定义了变量`summary`，其中包含我们两人公司的季度成本和收入信息。变量`df`是基于`summary`变量中的数据构建的Pandas数据框。三个`print`语句分别显示了季度、每季度的成本和每季度的收入。清单3.15的输出如下：

First Dataset:
Cost Quarter Revenue
0 -23500 Q1 40000
1 -34000 Q2 60000
2 -57000 Q3 50000
3 -32000 Q4 30000
Second Dataset:
Cost Quarter Revenue Total
0 -23500 Q1 40000 16500
1 -34000 Q2 60000 26000
2 -57000 Q3 50000 -7000
3 -32000 Q4 30000 -2000

## 使用PANDAS数据框进行数据操作（3）

让我们从与上一节相同的假设开始：我们有一家两人公司，按季度跟踪收入和支出，我们希望计算每个季度的盈亏，以及整体盈亏。此外，我们还想计算列总计和行总计。
清单3.16展示了`pandas_quarterly_df1.py`的内容，该文件演示了如何定义一个包含收入相关值的Pandas数据框。

### 清单3.16：pandas_quarterly_df3.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [-23500, -34000, -57000, -32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
df.loc['Sum'] = df.sum()
print("Second Dataset:\n",df)

# or df.loc['avg'] / 3
#df.loc['avg'] = df[:3].mean()
#print("Third Dataset:\n",df)
```

清单3.16定义了变量`summary`，其中包含我们两人公司的季度成本和收入信息。变量`df`是基于`summary`变量中的数据构建的Pandas数据框。三个`print`语句分别显示了季度、每季度的成本和每季度的收入。清单3.16的输出如下：

First Dataset:
Cost Quarter Revenue
0 -23500 Q1 40000
1 -34000 Q2 60000
2 -57000 Q3 50000
3 -32000 Q4 30000
Second Dataset:
Cost Quarter Revenue Total
0 -23500 Q1 40000 16500
1 -34000 Q2 60000 26000
2 -57000 Q3 50000 -7000
3 -32000 Q4 30000 -2000
Sum -146500 Q1Q2Q3Q4 180000 33500

## PANDAS数据框与CSV文件

前面几个章节的代码示例中，数据都是硬编码在Python脚本内的。然而，从CSV文件中读取数据也是非常常见的做法。你可以使用Python的`csv.reader()`函数、NumPy的`loadtxt()`函数，或者本节展示的Pandas的`read_csv()`函数来读取CSV文件的内容。
清单3.17展示了CSV文件`weather_data.csv`的内容，清单3.18展示了`weather_data.py`的内容，该文件演示了如何读取CSV文件`weather_data.csv`。

### 清单3.17：weather_data.csv

```
day,temperature,windspeed,event
7/1/2018,42,16,Rain
7/2/2018,45,3,Sunny
7/3/2018,78,12,Snow
7/4/2018,74,9,Snow
7/5/2018,42,24,Rain
7/6/2018,51,32,Sunny
```

### 清单3.18：weather_data.py

```python
import pandas as pd

df = pd.read_csv("weather_data.csv")

print(df)
print(df.shape)  # rows, columns
print(df.head()) # df.head(3)
print(df.tail())
print(df[1:3])
print(df.columns)
print(type(df['day']))
print(df[['day','temperature']])
print(df['temperature'].max())
```

清单3.18调用Pandas的`read_csv()`函数读取CSV文件`weather_data.csv`的内容，随后是一系列Python `print()`语句，用于显示CSV文件的不同部分。清单3.18的输出如下：

```
day  temperature  windspeed      event
0  7/1/2018            42         16      Rain
1  7/2/2018            45          3    Sunny
2  7/3/2018            78         12      Snow
3  7/4/2018            74          9      Snow
4  7/5/2018            42         24      Rain
5  7/6/2018            51         32    Sunny
(6, 4)
          day  temperature  windspeed      event
0  7/1/2018            42         16      Rain
1  7/2/2018            45          3    Sunny
2  7/3/2018            78         12      Snow
3  7/4/2018            74          9      Snow
4  7/5/2018            42         24      Rain
          day  temperature  windspeed      event
1  7/2/2018            45          3    Sunny
2  7/3/2018            78         12      Snow
3  7/4/2018            74          9      Snow
4  7/5/2018            42         24      Rain
5  7/6/2018            51         32    Sunny
          day  temperature  windspeed      event
1  7/2/2018            45          3    Sunny
2  7/3/2018            78         12      Snow
Index(['day', 'temperature', 'windspeed', 'event'],
      dtype='object')
<class 'pandas.core.series.Series'>
          day  temperature
0  7/1/2018            42
1  7/2/2018            45
2  7/3/2018            78
3  7/4/2018            74
4  7/5/2018            42
5  7/6/2018            51
78
```

在某些情况下，你可能需要应用布尔条件逻辑，根据应用于列值的条件来“过滤”出一些数据行。

清单3.19展示了CSV文件`people.csv`的内容，清单3.20展示了`people_pandas.py`的内容，该文件演示了如何定义一个读取CSV文件并操作数据的Pandas数据框。

### 清单3.19：people.csv

```
fname,lname,age,gender,country
john,smith,30,m,usa
jane,smith,31,f,france
jack,jones,32,m,france
dave,stone,33,m,italy
sara,stein,34,f,germany
eddy,bower,35,m,spain
```

### 清单3.20：people_pandas.py

```python
import pandas as pd

df = pd.read_csv('people.csv')
df.info()
print('fname:')
print(df['fname'])
print('____________________')
print('age over 33:')
print(df['age'] > 33)
print('____________________')
print('age over 33:')
myfilter = df['age'] > 33
print(df[myfilter])
```

清单3.20使用CSV文件`people.csv`的内容填充了Pandas数据框`df`。清单3.20的下一部分显示了`df`的结构，然后是所有人的名字。清单3.20的再下一部分显示了一个包含六行的表格列表，其中包含`True`或`False`，具体取决于一个人的年龄是大于33岁还是最多33岁。清单3.20的最后一部分显示了一个包含两行的表格列表，其中包含所有年龄大于33岁的人的详细信息。清单3.20的输出如下：

```
myfilter = df['age'] > 33
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 5 columns):
 #   Column    Non-Null Count  Dtype 
---  ------    --------------  ----- 
 0   fname     6 non-null      object
 1   lname     6 non-null      object
 2   age       6 non-null      int64 
 3   gender    6 non-null      object
 4   country   6 non-null      object
dtypes: int64(1), object(4)
memory usage: 320.0+ bytes
fname:
0    john
1    jane
2    jack
3    dave
4    sara
5    eddy
Name: fname, dtype: object
____________________
age over 33:
0    False
1    False
2    False
3    False
4     True
5     True
Name: age, dtype: bool

age over 33:
    fname  lname  age gender country
4   sara  stein   34      f  france
5   eddy  bower   35      m  france
```

## PANDAS数据框与EXCEL电子表格

清单3.21展示了`write_people_xlsx.py`的内容，该文件演示了如何从`csv`文件读取数据，然后使用该数据创建一个Excel电子表格。

### 清单3.21：write_people_xlsx.py

```python
import pandas as pd

df1 = pd.read_csv("people.csv")
df1.to_excel("people.xlsx")

#optionally specify the sheet name:
#df1.to_excel("people.xlsx", sheet_name='Sheet_name_1')
```

清单3.21使用CSV文件`people.csv`的内容初始化了Pandas数据框`df1`，然后调用`to_excel()`方法将数据框的内容保存到Excel电子表格`people.xlsx`中。

清单3.22展示了`read_people_xlsx.py`的内容，该文件演示了如何从Excel电子表格`people.xlsx`读取数据并使用该数据创建一个Pandas数据框。

### 清单3.22：read_people_xlsx.py

```python
import pandas as pd

df = pd.read_excel("people.xlsx")
print("Contents of Excel spreadsheet:")
print(df)
```

清单3.22很简单：Pandas数据框`df`通过Pandas函数`read_excel()`使用电子表格`people.xlsx`（其内容与`people.csv`相同）的内容进行初始化。清单3.22的输出如下：

df1:
  Unnamed: 0 fname  lname  age gender  country
0          0  john  smith   30      m      usa
1          1  jane  smith   31      f   france
2          2  jack  jones   32      m   france

3 3 戴夫·斯通 33 男 意大利
4 4 萨拉·斯坦 34 女 德国
5 5 埃迪·鲍尔 35 男 西班牙

## 在 DataFrame 中选择、添加和删除列

本节包含一些简短的代码块，用于演示如何在 DataFrame 上执行类似于 Python 字典的操作。例如，获取、设置和删除列的语法与相应的 Python 字典操作相同，如下所示：

```
df = pd.DataFrame.from_dict(dict([('A',[1,2,3]), ('B',[4,5,6])]),
                            orient='index', columns=['one', 'two', 'three'])
print(df)
```

上述代码片段的输出如下：

```
one two three
A 1 2 3
B 4 5 6
```

现在来看下面的操作，它向 DataFrame `df` 的内容中追加一个新列：

```
df['four'] = df['one'] * df['two']
print(df)
```

上述代码块的输出如下：

```
one two three four
A 1 2 3 2
B 4 5 6 20
```

以下操作将 DataFrame `df` 中某一列的内容进行平方：

```
df['three'] = df['two'] * df['two']
print(df)
```

上述代码块的输出如下：

```
one two three four
A 1 2 4 2
B 4 5 25 20
```

以下操作在 DataFrame `df` 的索引位置 1（即第二列）插入一列随机数：

```
import numpy as np
rand = np.random.randn(2)
df.insert(1, 'random', rand)
print(df)
```

上述代码块的输出如下：

| | one | random | two | three | four |
|---|---|---|---|---|---|
| A | 1 | -1.703111 | 2 | 4 | 2 |
| B | 4 | 1.139189 | 5 | 25 | 20 |

以下操作追加一个名为 `flag` 的新列，该列包含 `True` 或 `False`，其值取决于“one”列中的数值是否大于 2：

```
import numpy as np
rand = np.random.randn(2)
df.insert(1, 'random', rand)
print(df)
```

上述代码块的输出如下：

| | one | random | two | three | four | flag |
|---|---|---|---|---|---|---|
| A | 1 | -1.703111 | 2 | 4 | 2 | False |
| B | 4 | 1.139189 | 5 | 25 | 20 | True |

可以删除列，如下列代码片段所示，它删除了“two”列：

```
del df['two']
print(df)
```

上述代码块的输出如下：

| | one | random | three | four | flag |
|---|---|---|---|---|---|
| A | 1 | -0.460401 | 4 | 2 | False |
| B | 4 | 1.211468 | 25 | 20 | True |

可以通过 `pop()` 方法删除列，如下列代码片段所示，它删除了“three”列：

```
three = df.pop('three')
print(df)
```

| | one | random | four | flag |
|---|---|---|---|---|
| A | 1 | -0.544829 | 2 | False |
| B | 4 | 0.581476 | 20 | True |

当插入一个标量值时，它自然会传播以填充整列：

```
df['foo'] = 'bar'
print(df)
```

上述代码片段的输出如下：

```
   one    random  four  flag  foo
A  1 -0.187331     2  False  bar
B  4 -0.169672    20   True  bar
```

## 在 PANDAS 中处理异常值

如果您不熟悉异常值和异常现象，请搜索一篇讨论这两个概念的在线文章，因为本节使用 Pandas 在数据集中查找异常值。其核心思想是计算数据集中值的“z 分数”，这涉及计算均值 sigma 和标准差 std，然后将数据集中的每个值 x 映射到值 (x-sigma) /std。

接下来，您指定一个 z 值（例如 3），并找到 z 分数大于 3 的行。这些行包含被认为是异常值的值。请注意，z 分数的合适值由您决定（而非其他外部因素）。

### 清单 3.23: outliers_zscores.py

```
import numpy as np
import pandas as pd
from scipy import stats
from sklearn import datasets

df = datasets.load_iris()
columns = df.feature_names
iris_df = pd.DataFrame(df.data)
iris_df.columns = columns

print("=> iris_df.shape:", iris_df.shape)
print(iris_df.head())
print()

z = np.abs(stats.zscore(iris_df))
print("z scores for iris:")
print("z.shape:", z.shape)

upper = 2.5
lower = 0.01
print("=> upper outliers:")
print(z[np.where(z > upper)])
print()

outliers = iris_df[z < lower]
print("=> lower outliers:")
print(outliers)
print()
```

清单 3.23 使用内置 Iris 数据集的内容初始化变量 `df`。接下来，变量 `columns` 用列名初始化，DataFrame `iris_df` 从包含 Iris 数据集实际数据的 `df.data` 内容初始化。此外，`iris_df.columns` 用变量 `columns` 的内容初始化。

清单 3.23 的下一部分显示了 DataFrame `iris_df` 的形状，然后是 `iris_df` DataFrame 的 z 分数，该分数通过减去均值然后除以标准差（对每一行执行）计算得出。

清单 3.23 的最后两部分显示了 z 分数在区间 [0.01, 2.5] 之外的异常值（如果有）。运行清单 3.23 中的代码，您将看到以下输出：

```
=> iris_df.shape: (150, 4)
   sepal length (cm) sepal width (cm) petal length (cm) petal width (cm)
0               5.1              3.5              1.4              0.2
1               4.9              3.0              1.4              0.2
2               4.7              3.2              1.3              0.2
3               4.6              3.1              1.5              0.2
4               5.0              3.6              1.4              0.2

z scores for iris:
z.shape: (150, 4)

=> upper outliers:
[3.09077525 2.63038172]

=> lower outliers:
   sepal length (cm) sepal width (cm) petal length (cm) petal width (cm)
73               6.1              2.8              4.7              1.2
82               5.8              2.7              3.9              1.2
90               5.5              2.6              4.4              1.2
92               5.8              2.6              4.0              1.2
95               5.7              3.0              4.2              1.2
```

## PANDAS DATAFRAMES 与散点图

### 清单 3.24: pandas_scatter_df.py

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from pandas import read_csv
from pandas.plotting import scatter_matrix

myarray = np.array([[10,30,20],
    [50,40,60],[1000,2000,3000]])
rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = pd.DataFrame(myarray, index=rownames,
    columns=colnames)

print(mydf)
print(mydf.describe())

scatter_matrix(mydf)
plt.show()
```

清单 3.24 以各种 `import` 语句开始，然后是 NumPy 数组 `myarray` 的定义。接下来，变量 `myarray` 和 `colnames` 分别用行和列的值初始化。清单 3.24 的下一部分初始化 Pandas DataFrame `mydf`，以便在输出中为行和列添加标签，如下所示：

January February March
apples 10 30 20
oranges 50 40 60
beer 1000 2000 3000

January February March
count 3.000000 3.000000 3.000000
mean 353.333333 690.000000 1026.666667
std 560.386771 1134.504297 1709.073823
min 10.000000 30.000000 20.000000
25% 30.000000 35.000000 40.000000
50% 50.000000 40.000000 60.000000
75% 525.000000 1020.000000 1530.000000
max 1000.000000 2000.000000 3000.000000

## PANDAS DATAFRAMES 与简单统计

### 清单 3.25: housing_stats.py

```
import pandas as pd

df = pd.read_csv("housing.csv")

minimum_bdrms = df["bedrooms"].min()
median_bdrms = df["bedrooms"].median()
maximum_bdrms = df["bedrooms"].max()

print("minimum # of bedrooms:", minimum_bdrms)
print("median # of bedrooms:", median_bdrms)
print("maximum # of bedrooms:", maximum_bdrms)
print("")

print("median values:", df.median().values)
print("")
```

## 在PANDAS中查找重复行

清单3.26展示了`duplicates.csv`的内容，清单3.27展示了`duplicates.py`的内容，该示例说明了如何在Pandas DataFrame中查找重复行。

### 清单3.26: duplicates.csv

```
fname,lname,level,dept,state
Jane,Smith,Senior,Sales,California
Dave,Smith,Senior,Devel,California
Jane,Jones,Year1,Mrktg,Illinois
Jane,Jones,Year1,Mrktg,Illinois
Jane,Stone,Senior,Mrktg,Arizona
Dave,Stone,Year2,Devel,Arizona
Mark,Aster,Year3,BizDev,Florida
Jane,Jones,Year1,Mrktg,Illinois
```

### 清单3.27: duplicates.py

```python
import pandas as pd

df = pd.read_csv("duplicates.csv")
print("Contents of data frame:")
print(df)
print()

print("Duplicate rows:")
#df2 = df.duplicated(subset=None)
df2 = df.duplicated(subset=None, keep='first')
print(df2)
print()

print("Duplicate first names:")
df3 = df[df.duplicated(['fname'])]
print(df3)
print()

print("Duplicate first name and level:")
df3 = df[df.duplicated(['fname','level'])]
print(df3)
print()
```

清单3.27使用CSV文件`duplicates.csv`的内容初始化DataFrame `df`，然后显示DataFrame的内容。清单3.27的下一部分通过调用`duplicated()`方法显示重复行，而清单3.27的下一部分仅显示重复行的名字`fname`。清单3.27的最后一部分显示重复行的名字`fname`以及级别。运行清单3.27中的代码，你将看到以下输出：

```
Contents of data frame:
  fname  lname    level      dept       state
0  Jane   Smith   Senior     Sales  California
1  Dave   Smith   Senior     Devel  California
2  Jane   Jones   Year1      Mrktg    Illinois
3  Jane   Jones   Year1      Mrktg    Illinois
4  Jane   Stone   Senior     Mrktg     Arizona
5  Dave   Stone   Year2      Devel     Arizona
6  Mark   Aster   Year3      BizDev    Florida
7  Jane   Jones   Year1      Mrktg    Illinois

Duplicate rows:
0    False
1    False
2    False
3     True
4    False
5    False
6    False
7     True
dtype: bool

Duplicate first names:
  fname  lname    level      dept       state
2  Jane   Jones   Year1      Mrktg    Illinois
3  Jane   Jones   Year1      Mrktg    Illinois
4  Jane   Stone   Senior     Mrktg     Arizona
5  Dave   Stone   Year2      Devel     Arizona
7  Jane   Jones   Year1      Mrktg    Illinois

Duplicate first name and level:
  fname  lname    level      dept       state
3  Jane   Jones   Year1      Mrktg    Illinois
4  Jane   Stone   Senior     Mrktg     Arizona
7  Jane   Jones   Year1      Mrktg    Illinois
```

清单3.28展示了`drop_duplicates.py`的内容，该示例说明了如何在Pandas DataFrame中删除重复行。

### 清单3.28: drop_duplicates.py

```python
import pandas as pd

df = pd.read_csv("duplicates.csv")
print("Contents of data frame:")
print(df)
print()

fname_filtered = df.drop_duplicates(['fname'])
print("Drop duplicate first names:")
print(fname_filtered)
print()

fname_lname_filtered = df.drop_duplicates(['fname','lname'])
print("Drop duplicate first and last names:")
print(fname_lname_filtered)
print()
```

清单3.28使用CSV文件`duplicates.csv`的内容初始化DataFrame `df`，然后显示DataFrame的内容。清单3.28的下一部分删除具有重复`fname`值的行，随后是一个删除具有重复`fname`和`lname`值的行的代码块。运行清单3.28中的代码，你将看到以下输出：

```
Contents of data frame:
  fname  lname     level      dept      state
0  Jane   Smith    Senior     Sales  California
1  Dave   Smith    Senior      Devel  California
2  Jane   Jones    Year1       Mrktg   Illinois
3  Jane   Jones    Year1       Mrktg   Illinois
4  Jane   Stone    Senior      Mrktg   Arizona
5  Dave   Stone    Year2       Devel   Arizona
6  Mark   Aster    Year3       BizDev  Florida
7  Jane   Jones    Year1       Mrktg   Illinois

Drop duplicate first names:
  fname  lname     level      dept      state
0  Jane   Smith    Senior     Sales  California
1  Dave   Smith    Senior      Devel  California
6  Mark   Aster    Year3       BizDev  Florida

Drop duplicate first and last names:
  fname  lname     level      dept      state
0  Jane   Smith    Senior     Sales  California
1  Dave   Smith    Senior      Devel  California
2  Jane   Jones    Year1       Mrktg   Illinois
4  Jane   Stone    Senior      Mrktg   Arizona
5  Dave   Stone    Year2       Devel   Arizona
6  Mark   Aster    Year3       BizDev  Florida
```

## 在PANDAS中查找缺失值

清单3.29展示了`employees2.csv`的内容，清单3.30展示了`missing_values.py`的内容，该示例说明了如何在Pandas DataFrame中显示具有缺失值的行。

### 清单3.29: employees2.csv

```
name,year,month
Jane-Smith,2015,Aug
Jane-Smith,2015,Aug
Dave-Smith,2020,
Dave-Stone,,Apr
Jane-Jones,2018,Dec
Jane-Stone,2017,Feb
Jane-Stone,2017,Feb
Mark-Aster,,Oct
Jane-Jones,,Jun
```

### 清单3.30: missing_values.py

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

df = pd.read_csv("employees2.csv")
print("=> contents of CSV file:")
print(df)
print()

#NA: Not Available (Pandas)
#NaN: Not a Number (Pandas)
#NB: NumPy uses np.nan() to check for NaN values

df = pd.read_csv("employees2.csv")
print("=> contents of CSV file:")
print(df)
print()

print("=> any NULL values per column?")
print(df.isnull().any())
print()

print("=> count of NAN/MISSING values in each column:")
print(df.isnull().sum())
print()

print("=> count of NAN/MISSING values in each column:")
print(pd.isna(df).sum())
print()

print("=> count of NAN/MISSING values in each column (sorted):")
print(df.isnull().sum().sort_values(ascending=False))
print()

nan_null = df.isnull().sum().sum()
miss_values = df.isnull().any().sum()

print("=> count of NaN/MISSING values:", nan_null)
print("=> count of MISSING values:", miss_values)
print("=> count of NaN values:", nan_null - miss_values)
```

清单3.30使用CSV文件`employees2.csv`的内容初始化DataFrame `df`，然后显示DataFrame的内容。清单3.30的下一部分显示任何行或列中出现的空值数量。清单3.30的下一部分显示具有空值的字段及其名称。
清单3.30的下一部分显示重复行的数量，随后是重复的行号。运行清单3.30中的代码，你将看到以下输出：

```
=> contents of CSV file:
          name    year month
0  Jane-Smith  2015.0   Aug
1  Jane-Smith  2015.0   Aug
2  Dave-Smith  2020.0   NaN
3  Dave-Stone     NaN   Apr
4  Jane-Jones  2018.0   Dec
5  Jane-Stone  2017.0   Feb
6  Jane-Stone  2017.0   Feb
7  Mark-Aster     NaN   Oct
8  Jane-Jones     NaN   Jun

=> any NULL values per column:
name    False
year     True
month    True
dtype: bool

=> count of NAN/MISSING values in each column:
name    0
year    3
month    1
dtype: int64

=> count of NAN/MISSING values in each column:
name    0
year    3
month    1
dtype: int64

=> count of NAN/MISSING values in each column (sorted):
year    3
month    1
name    0
dtype: int64

=> count of NaN/MISSING values: 4
=> count of MISSING values: 2
=> count of NaN values: 2
```

## 在PANDAS中对DATAFRAMES进行排序

清单3.31展示了`sort_df.py`的内容，该示例说明了如何对Pandas DataFrame中的行进行排序。

### 清单3.31: sort_df.py

```python
import pandas as pd

df = pd.read_csv("duplicates.csv")
print("Contents of data frame:")
print(df)
print()

df.sort_values(by=['fname'], inplace=True)
print("Sorted (ascending) by first name:")
print(df)
print()

df.sort_values(by=['fname'], inplace=True, ascending=False)
print("Sorted (descending) by first name:")
print(df)
print()

df.sort_values(by=['fname','lname'], inplace=True)
print("Sorted (ascending) by first name and last name:")
print(df)
print()
```

清单3.31使用CSV文件`duplicates.csv`的内容初始化DataFrame `df`，然后显示DataFrame的内容。清单3.31的下一部分按名字*升序*显示行，下一个代码块按名字*降序*显示行。清单 3.31 中的最终代码块按名字和姓氏的升序显示行。运行清单 3.31 中的代码，你将看到以下输出：

```
数据框内容：
  fname  lname  level  dept  state
0  Jane  Smith  Senior  Sales  California
1  Dave  Smith  Senior  Devel  California
2  Jane  Jones  Year1  Mrktg  Illinois
3  Jane  Jones  Year1  Mrktg  Illinois
4  Jane  Stone  Senior  Mrktg  Arizona
5  Dave  Stone  Year2  Devel  Arizona
6  Mark  Aster  Year3  BizDev  Florida
7  Jane  Jones  Year1  Mrktg  Illinois
```

```
按名字升序排序：
  fname  lname  level  dept  state
1  Dave  Smith  Senior  Devel  California
5  Dave  Stone  Year2  Devel  Arizona
0  Jane  Smith  Senior  Sales  California
2  Jane  Jones  Year1  Mrktg  Illinois
3  Jane  Jones  Year1  Mrktg  Illinois
4  Jane  Stone  Senior  Mrktg  Arizona
7  Jane  Jones  Year1  Mrktg  Illinois
6  Mark  Aster  Year3  BizDev  Florida
```

```
按名字降序排序：
  fname  lname  level  dept  state
6  Mark  Aster  Year3  BizDev  Florida
0  Jane  Smith  Senior  Sales  California
2  Jane  Jones  Year1  Mrktg  Illinois
3  Jane  Jones  Year1  Mrktg  Illinois
4  Jane  Stone  Senior  Mrktg  Arizona
7  Jane  Jones  Year1  Mrktg  Illinois
1  Dave  Smith  Senior  Devel  California
5  Dave  Stone  Year2  Devel  Arizona
```

```
按名字和姓氏升序排序：
  fname  lname  level  dept  state
1  Dave  Smith  Senior  Devel  California
5  Dave  Stone  Year2  Devel  Arizona
2  Jane  Jones  Year1  Mrktg  Illinois
3  Jane  Jones  Year1  Mrktg  Illinois
7  Jane  Jones  Year1  Mrktg  Illinois
0  Jane  Smith  Senior  Sales  California
4  Jane  Stone  Senior  Mrktg  Arizona
6  Mark  Aster  Year3  BizDev  Florida
```

## 在 PANDAS 中使用 GROUPBY()

清单 3.32 展示了 `groupby1.py` 的内容，该示例说明了如何调用 Pandas 的 `groupby()` 方法来计算特征值的分项小计。

### 清单 3.32：groupby1.py

```python
import pandas as pd

# 球的颜色和重量：
data = {'color':['red','blue','blue','red','blue'],
        'weight':[40,50,20,30,90]}
df1 = pd.DataFrame(data)
print("df1:")
print(df1)
print()
print(df1.groupby('color').mean())
print()

red_filter = df1['color']=='red'
print(df1[red_filter])
print()
blue_filter = df1['color']=='blue'
print(df1[blue_filter])
print()

red_avg = df1[red_filter]['weight'].mean()
blue_avg = df1[blue_filter]['weight'].mean()
print("red_avg,blue_avg:")
print(red_avg,blue_avg)
print()

df2 = pd.DataFrame({'color':['blue','red'],'weight':
[red_avg,blue_avg]})
print("df2:")
print(df2)
print()
```

清单 3.32 定义了包含 `color` 和 `weight` 值的变量 `data`，然后使用变量 data 的内容初始化 DataFrame `df`。接下来的两个代码块定义了 `red_filter` 和 `blue_filter`，分别匹配颜色为红色和蓝色的行，然后打印匹配的行。

清单 3.32 的下一部分定义了两个过滤器 `red_avg` 和 `blue_avg`，分别计算红色值和蓝色值的平均重量。清单 3.32 中的最后一个代码块定义了 DataFrame `df2`，其中包含一个 `color` 列和一个 `weight` 列，后者包含红色值和蓝色值的平均重量。运行清单 3.32 中的代码，你将看到以下输出：

```
初始数据框：
df1:
  color  weight
0   red      40
1  blue      50
2  blue      20
3   red      30
4  blue      90
```

```
color  weight
blue   53.333333
red    35.000000

color  weight
0  red        40
3  red        30

color  weight
1  blue       50
2  blue       20
4  blue       90

red_avg,blue_avg:
35.0 53.333333333333336

df2:
  color      weight
0  blue  35.000000
1  red  53.333333
```

## 使用 TITANIC.CSV 数据集进行聚合操作

清单 3.33 展示了 `aggregate2.py` 的内容，该示例说明了如何对 CSV 文件 `titanic.csv` 中的列执行聚合操作。

### 清单 3.33：aggregate2.py

```python
import pandas as pd

# 在 Seaborn 中加载 titanic.csv：
#df = sns.load_dataset('titanic')
df = pd.read_csv("titanic.csv")

# 将浮点值转换为整数：
df['survived'] = df['survived'].astype(int)

# 指定列和聚合函数：
aggregates1 = {'embark_town': ['count', 'nunique', 'size']}

# 按 'deck' 值分组并应用聚合函数：
result = df.groupby(['deck']).agg(aggregates1)
print("=> 按甲板分组：")
print(result)
print()

# 关于 count() 和 nunique() 的一些细节：
# count() 排除 NaN 值，而 size() 包含它们
# nunique() 在唯一计数中排除 NaN 值

# 按 'age' 值分组并应用聚合函数：
result2 = df.groupby(['age']).agg(aggregates1)
print("=> 按年龄分组（之前）：")
print(result2)
print()

# 一些 "age" 值缺失（因此删除它们）：
df = df.dropna()

# 将浮点值转换为整数：
df['age'] = df['age'].astype(int)

# 按 'age' 值分组并应用聚合函数：
result3 = df.groupby(['age']).agg(aggregates1)
print("=> 按年龄分组（之后）：")
print(result3)
print()
```

清单 3.33 使用 CSV 文件 `titanic.csv` 的内容初始化 DataFrame `df`。接下来的代码片段将浮点值转换为整数，然后定义变量 `aggregates1`，该变量指定了将在 `embark_town` 字段上调用的函数 `count()`、`nunique()` 和 `size()`。

接下来的代码片段在 `deck` 字段上调用 `groupby()` 方法后初始化变量 `result`，然后调用 `agg()` 方法。

下一个代码块执行相同的计算以初始化变量 `result2`，不同之处在于 `groupby()` 函数是在 `age` 字段而非 `embark_town` 字段上调用。注意关于 `count()` 和 `nunique()` 函数的注释部分：让我们通过 `df.dropna()` 删除缺失值的行，并研究这如何影响计算。

删除缺失值的行后，最后一个代码块以与初始化 `result2` 完全相同的方式初始化变量 `result3`。运行清单 3.33 中的代码，输出如下所示：

```
=> 按甲板分组：
    embark_town
            count nunique size
deck
A              15       2   15
B              45       2   47
C              59       3   59
D              33       2   33
E              32       3   32
F              13       3   13
G               4       1    4

=> 按年龄分组（之前）：
    age
    count nunique size
age
0.42      1       1    1
0.67      1       1    1
0.75      2       1    2
0.83      2       1    2
0.92      1       1    1
...      ...     ...  ...
70.00    2    1    2
70.50    1    1    1
71.00    2    1    2
74.00    1    1    1
80.00    1    1    1

[88 行 x 3 列]

=> 按年龄分组（之后）：
    age
count nunique size
age
0    1    1    1
1    1    1    1
2    3    1    3
3    1    1    1
4    3    1    3
6    1    1    1
11    1    1    1
14    1    1    1
15    1    1    1
// 为简洁起见省略了详细信息
60    2    1    2
61    2    1    2
62    1    1    1
63    1    1    1
64    1    1    1
65    2    1    2
70    1    1    1
71    1    1    1
80    1    1    1
```

## 在 PANDAS 中使用 APPLY() 和 MAPAPPLY()

本章前面你看到了一个使用 Pandas apply() 方法修改 CSV 文件 shirts.csv 中特征分类值的示例。本节包含更多 apply() 方法的示例，以及 mapapply() 方法的示例。

清单 3.34 展示了 apply1.py 的内容，该示例说明了如何调用 Pandas apply() 方法来计算一组值的总和。

### 清单 3.34：apply1.py

```python
import pandas as pd

df = pd.DataFrame({'X1': [1,2,3], 'X2': [10,20,30]})

def cube(x):
    return x * x * x

df1 = df.apply(cube)
# 相同的结果：
```

## PANDAS 中实用的单行命令

本节包含一系列实用的 Pandas 单行命令（其中一些你已在本章见过），值得了解：

将 DataFrame 保存为 CSV 文件（逗号分隔，不含索引）：

```
df.to_csv("data.csv", sep=",", index=False)
```

列出 DataFrame 的列名：

```
df.columns
```

从 DataFrame 中删除缺失数据：

```
df.dropna(axis=0, how='any')
```

替换 DataFrame 中的缺失数据：

```
df.replace(to_replace=None, value=None)
```

检查 DataFrame 中的 NAN 值：

```
pd.isnull(object)
```

删除 DataFrame 中的某个特征列：

```
df.drop('feature_variable_name', axis=1)
```

将 DataFrame 中的对象类型转换为浮点数：

```
pd.to_numeric(df["feature_name"], errors='coerce')
```

将 DataFrame 中的数据转换为 NumPy 数组：

```
df.as_matrix()
```

显示 DataFrame 的前 n 行：

```
df.head(n)
```

通过特征名获取 DataFrame 中的数据：

```
df.loc[feature_name]
```

对 DataFrame 应用 lambda 函数，例如将 DataFrame 中“height”列的所有值乘以 3：

```
df["height"].apply(lambda height: 3 * height)
```

或者：

```
def multiply(x):
    return x * 3
df["height"].apply(multiply)
```

将 DataFrame 的第四列重命名为“height”：

```
df.rename(columns = {df.columns[3]:'height'}, inplace=True)
```

获取 DataFrame 中“first”列的唯一值：

```
df["first"].unique()
```

从现有 DataFrame 创建包含 `first` 和 `last` 列的新 DataFrame：

```
new_df = df[["first", "last"]]
```

对 DataFrame 中的数据进行排序：

```
df.sort_values(ascending = False)
```

筛选名为“size”的数据列，仅显示值等于 7 的行：

```
df[df["size"] == 7]
```

选择 DataFrame 中“height”列的第一行：

```
df.loc([0], ['height'])
```

## 什么是 TEXTHERO？

Texthero 是一个基于 Python 的开源工具包，作为 Pandas 的抽象层运行，其主页在此：

https://github.com/jbesomi/texthero

Texthero 利用了非常有用的 Python NLP 库，例如 Gensim、NLTK、SpaCy 和 Sklearn。此外，Texthero 支持以下功能：

- NER 和主题建模（用于 NLP）
- TF-IDF、词频和词嵌入（用于 NLP）
- DBSCAN、层次聚类、k-Means 和均值漂移算法
- 各种类型的文本可视化

打开命令行终端，使用以下命令安装 texthero：

```
pip3 install texthero
```

Texthero 还支持其他各种算法，包括用于机器学习的降维算法。请访问以下链接获取 Texthero 的文档和其他信息：

https://texthero.org/docs/getting-started

## PANDAS 中的数据可视化

尽管 Matplotlib 和 Seaborn 通常是数据可视化的“首选” Python 库，但你也可以使用 Pandas 来完成此类任务。

清单 3.38 展示了 `pandas_viz1.py` 的内容，说明了如何使用 Pandas 和 Matplotlib 渲染各种类型的图表和图形。

### 清单 3.38：pandas_viz1.py

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.rand(16,3),
columns=['X1','X2','X3'])
print("First 5 rows:")
print(df.head())
print()

print("Diff of first 5 rows:")
print(df.diff().head())
print()

# bar chart:
#ax = df.plot.bar()

# horizontal stacked bar chart:
#ax = df.plot.barh(stacked=True)

# vertical stacked bar chart:
ax = df.plot.bar(stacked=True)

# stacked area graph:
#ax = df.plot.area()

# non-stacked area graph:
#ax = df.plot.area(stacked=False)

#plt.show(ax)
```

清单 3.38 使用一个 16x3 的随机数矩阵初始化 DataFrame df，然后显示 df 的内容。清单 3.38 的大部分内容包含用于生成条形图、水平堆叠条形图、垂直堆叠条形图、堆叠面积图和非堆叠面积图的代码片段。你可以取消注释显示你选择的图表的代码片段，以查看 df 的内容。运行清单 3.38 中的代码，你将看到以下输出：

```
First 5 rows:
          X1        X2        X3
0  0.051089  0.357183  0.344414
1  0.800890  0.468372  0.800668
2  0.492981  0.505133  0.228399
3  0.461996  0.977895  0.471315
4  0.033209  0.411852  0.347165

Diff of first 5 rows:
          X1        X2        X3
0        NaN       NaN       NaN
1  0.749801  0.111189  0.456255
2 -0.307909  0.036760 -0.572269
3 -0.030984  0.472762  0.242916
4 -0.428787 -0.566043 -0.124150
```

## 总结

本章向你介绍了如何使用 `Pandas` 创建带标签的 `DataFrame` 并显示 `Pandas` `DataFrame` 的元数据。接着，你学习了如何从各种数据源（如随机数和硬编码的数据值）创建 `Pandas` `DataFrame`。

你还学习了如何读取 Excel 电子表格并对数据执行数值计算，例如计算数值列中的最小值、平均值和最大值。然后，你看到了如何从存储在 `CSV` 文件中的数据创建 `Pandas` `DataFrame`。此外，你还学习了如何从 `Pandas` `DataFrame` 中的数据生成散点图。

接着，你简要了解了 `JSON`，并看到了一个将 `Python` 字典转换为基于 `JSON` 的数据（反之亦然）的示例。最后，你学习了 `Texthero`，这是一个基于 `Python` 的开源工具包，它是 `Pandas` 之上的一层抽象。

# 第四章

# PANDAS 与 SQL

本章包含多种 Python 代码示例，涉及 Pandas、SQL 和 SQLite3。你还将看到在 Python 代码示例中处理 XML 文档和 JSON 数据的示例。
第一部分包含 Pandas 中数据可视化的代码示例，例如条形图、面积图和折线图。
第一部分包含 Pandas 中数据可视化的代码示例，例如条形图、面积图和折线图。
第二部分包含代码示例，向你展示如何编写包含 MySQL 命令的 Python 代码。你还将看到包含 Python 和 Pandas 的代码示例。此外，你将学习如何将 SQL 数据从 Pandas 导出到 Excel 电子表格。
第三部分简要介绍了 XML 和 JSON，以及如何在 Pandas DataFrame 中读取此类数据。此外，还有一个部分讨论了正则表达式。
第四部分向你展示如何结合 Python 和 SQLite 执行数据库相关操作，例如在 sqlite3 数据库中创建一个表，然后将数据插入该表。然后，你将学习如何从该表中选择数据，并用这些数据填充一个 Pandas DataFrame。
最后一部分简要介绍了 Beautiful Soup，并附有代码示例，向你展示如何使用 Beautiful Soup 来解析 HTML 网页。

## PANDAS 与数据可视化

以下小节包含基于 Python 的代码示例，这些示例使用 Pandas 来渲染以下类型的图表：

- 条形图
- 水平堆叠条形图
- 垂直堆叠条形图
- 非堆叠面积图
- 堆叠面积图

### Pandas 与条形图

清单 4.1 展示了 `pandas_barchart.py` 的内容，该文件向你展示如何在 Pandas 中渲染条形图。

清单 4.1：`pandas_barchart.py`

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.rand(16,3),
    columns=['X1','X2','X3'])
print("First 5 rows:")
print(df.head())
print()

print("Diff of first 5 rows:")
print(df.diff().head())
print()

# bar chart:
ax = df.plot.bar()
plt.show()
```

清单 4.1 以 `import` 语句开头，然后用一组数据值初始化 Pandas DataFrame `df1`。运行清单 4.1 中的代码，你将看到以下输出：

```
First 5 rows:
          X1        X2        X3
0  0.752462  0.742749  0.950918
1  0.957054  0.836334  0.547507
2  0.022269  0.994618  0.861796
3  0.038466  0.911388  0.545711
4  0.483224  0.468873  0.412120

Diff of first 5 rows:
          X1        X2        X3
0        NaN       NaN       NaN
1   0.204591  0.093585 -0.403411
2  -0.934785  0.158284  0.314289
3   0.016197 -0.083230 -0.316085
4   0.444758 -0.442515 -0.133591
```

图 4.1 展示了由清单 4.1 中的代码生成的条形图。

![](img/a0bba788cd900454d2e0644d25863ac3_131_0.png)

图 4.1 Pandas 中的条形图。

### Pandas 与水平堆叠条形图

清单 4.2 展示了 `pandas_hstacked_bar1.py` 的内容，该文件向你展示如何在 Pandas 中渲染水平堆叠条形图。

清单 4.2：`pandas_hstacked_bar1.py`

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.rand(16,3),
    columns=['X1','X2','X3'])
print("First 5 rows:")
print(df.head())
print()

print("Diff of first 5 rows:")
print(df.diff().head())
print()

# horizontal stacked bar chart:
ax = df.plot.barh(stacked=True)
plt.show()
```

清单 4.2 以 `import` 语句开头，然后用一组数据值初始化 Pandas DataFrame `df1`。运行清单 4.2 中的代码，你将看到以下输出：

```
First 5 rows:
      X1        X2        X3
0  0.272391  0.737949  0.617566
1  0.532135  0.234155  0.720543
2  0.500043  0.740288  0.930658
3  0.565021  0.846596  0.379988
4  0.340198  0.063606  0.841024

Diff of first 5 rows:
      X1        X2        X3
0     NaN       NaN       NaN
1  0.259743 -0.503794  0.102977
2 -0.032091  0.506133  0.210115
3  0.064977  0.106308 -0.550671
4 -0.224823 -0.782989  0.461036
```

图 4.2 展示了由清单 4.2 中的代码生成的水平堆叠条形图。

![](img/a0bba788cd900454d2e0644d25863ac3_132_0.png)

### Pandas 与垂直堆叠条形图

清单 4.3 展示了 `pandas_vstacked_bar1.py` 的内容，该文件向你展示如何在 Pandas 中渲染垂直堆叠条形图。

清单 4.3：`pandas_vstacked_bar1.py`

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.rand(16,3),
    columns=['X1','X2','X3'])
print("First 5 rows:")
print(df.head())
print()

print("Diff of first 5 rows:")
print(df.diff().head())
print()

# vertical stacked bar chart:
ax = df.plot.bar(stacked=True)
plt.show()
```

清单 4.3 以 import 语句开头，然后用一组数据值初始化 Pandas DataFrame df1。运行清单 4.3 中的代码，你将看到以下输出：

```
First 5 rows:
          X1        X2        X3
0  0.529936  0.100616  0.683788
1  0.924753  0.320835  0.823198
2  0.925181  0.043236  0.349372
3  0.496390  0.739566  0.759168
4  0.168874  0.241563  0.320381

Diff of first 5 rows:
          X1        X2        X3
0        NaN       NaN       NaN
1  0.394817  0.220219  0.139410
2  0.000428 -0.277599 -0.473826
3 -0.428791  0.696330  0.409796
4 -0.327516 -0.498003 -0.438787
```

图 4.3 展示了由清单 4.3 中的代码生成的垂直堆叠条形图。

![](img/a0bba788cd900454d2e0644d25863ac3_134_0.png)

图 4.3 Pandas 中的垂直堆叠条形图。

### Pandas 与非堆叠面积图

清单 4.4 展示了 `pandas_area_nonstacked.py` 的内容，该文件向你展示如何在 Pandas 中渲染非堆叠面积图。

清单 4.4：`pandas_area_nonstacked.py`

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.rand(16,3),
    columns=['X1','X2','X3'])
print("First 5 rows:")
print(df.head())
print()

print("Diff of first 5 rows:")
print(df.diff().head())
print()

# non-stacked area graph:
ax = df.plot.area(stacked=False)
plt.show()
```

清单 4.4 以 `import` 语句开头，然后用一组数据值初始化 Pandas DataFrame df1。运行清单 4.4 中的代码，你将看到以下输出：

```
First 5 rows:
          X1        X2        X3
0  0.347024  0.887191  0.431096
1  0.201923  0.097674  0.521704
2  0.763501  0.516445  0.266348
3  0.055767  0.870355  0.679274
4  0.180045  0.621363  0.152446

Diff of first 5 rows:
          X1        X2        X3
0        NaN       NaN       NaN
1 -0.145101 -0.789517  0.090608
2  0.561577  0.418771 -0.255356
3 -0.707734  0.353910  0.412926
4  0.124278 -0.248992 -0.526828
```

图 4.4 展示了由清单 4.4 中的代码生成的非堆叠面积图。

![](img/a0bba788cd900454d2e0644d25863ac3_135_0.png)

### Pandas 与堆叠面积图

清单 4.5 展示了 `pandas_area_stacked.py` 的内容，该文件向你展示如何在 Pandas 中渲染堆叠面积图。

清单 4.5：`pandas_area_stacked.py`

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.rand(16,3),
    columns=['X1','X2','X3'])
print("First 5 rows:")
print(df.head())
print()
```

print("前5行的差值：")
print(df.diff().head())
print()

# 堆叠面积图：
ax = df.plot.area()
plt.show()
```

清单4.5以`import`语句开头，然后使用一组数据值初始化Pandas DataFrame `df1`。运行清单4.5中的代码，你将看到以下输出：

```
前5行：
          X1        X2        X3
0  0.801187  0.635952  0.585165
1  0.776911  0.393118  0.887285
2  0.248293  0.785893  0.409110
3  0.557084  0.402462  0.180559
4  0.201810  0.456198  0.576540

前5行的差值：
          X1        X2        X3
0       NaN       NaN       NaN
1 -0.024276 -0.242834  0.302120
2 -0.528618  0.392775 -0.478175
3  0.308790 -0.383431 -0.228551
4 -0.355274  0.053737  0.395981
```

图4.5展示了由清单4.5中的代码生成的堆叠面积图。

![](img/a0bba788cd900454d2e0644d25863ac3_136_0.png)

至此，本章关于Pandas以及基础图表的部分就结束了。

## 什么是Fugue？

Fugue是一个基于Python的库，它使你能够通过FugueSQL对Pandas DataFrame执行类似SQL的查询。使用以下命令安装Fugue（如果需要，请指定不同的版本）：

```
pip3.7 install fugue
```

清单4.6展示了fugue1.py的内容，该文件演示了如何填充一个Pandas DataFrame，然后调用各种SQL命令从该DataFrame中检索数据子集。

### 清单4.6：fugue1.py

```
import pandas as pd
from fugue_sql import fsql

df1 = pd.DataFrame({'fnames': ['john', 'dave', 'sara', 'eddy'],
                     'lnames': ['smith','stone','stein','bower'],
                     'ages':   [30,33,34,35],
                     'gender': ['m','m','f','m']})

print("=> DataFrame:")
print(df1)
print()

# 示例 #1：选择年龄大于33的用户：
query_1 = """
SELECT fnames, lnames, ages, gender FROM df1
WHERE ages > 33
PRINT
"""

# 显示提取的数据：
fsql(query_1).run()
```

清单4.6以import语句开头，然后使用一组数据值初始化Pandas DataFrame df1。清单4.6的下一部分构建了一个查询，用于检索所有年龄大于33的用户的数据值。运行清单4.6中的代码，你将看到以下输出：

```
=> DataFrame:
  fnames lnames  ages gender
0   john  smith    30      m
1   dave  stone    33      m
2   sara  stein    34      f
3   eddy  bower    35      m

ANTLR runtime and generated code versions disagree: 4.8!=4.9
ANTLR runtime and generated code versions disagree: 4.8!=4.9
ANTLR runtime and generated code versions disagree: 4.8!=4.9
ANTLR runtime and generated code versions disagree: 4.8!=4.9
```

PandasDataFrame
fnames:str|lnames:str|ages:long|gender:str
------------------+------------------+------------------+------------------
sara             |stein             |34                |f
eddy             |bower             |35                |m
Total count: 2

## MySQL、SQLAlchemy和Pandas

与MySQL数据库交互有多种方式，其中之一是通过SQLAlchemy。后续章节中的Python代码示例依赖于SQLAlchemy（下一节将简要介绍）和Pandas。

### 什么是SQLAlchemy？

SQLAlchemy是一个ORM（对象关系映射），它充当Python代码和数据库之间的“桥梁”。使用此命令安装SQLAlchemy：

```
pip3 install sqlalchemy
```

SQLAlchemy负责将Python函数调用转换为相应的SQL语句，并支持自定义SQL语句。此外，SQLAlchemy支持多种数据库，包括MySQL、Oracle、PostgreSQL和SQLite。

### 通过SQLAlchemy读取MySQL数据

上一节向你展示了如何安装SQLAlchemy，以及使用以下命令安装Pandas（如果尚未安装）：

```
pip3 install pandas
```

代码示例中的Pandas功能涉及直观命名的`read_sql()`方法和相关的`read_sql_query()`方法，两者都用于读取MySQL表的内容。
清单4.7展示了read_sql_data.py的内容，该文件读取people表的内容。

### 清单4.7：read_sql_table.py

```
from sqlalchemy import create_engine
import pymysql
import pandas as pd

engine = create_engine('mysql+pymysql://root:yourpassword@127.0.0.1',pool_recycle=3600)
dbConn = engine.connect()
frame  = pd.read_sql("select * from mytools.people", dbConn);

pd.set_option('display.expand_frame_repr', False)
print(frame)
dbConn.close()
```

清单4.7以几个`import`语句开头，这些语句是访问MySQL数据库所必需的。接下来的代码将变量`engine`初始化为对MySQL的引用，然后是`dbConn`，它是一个数据库连接。接着，变量`frame`被初始化为`people`表中的行。在命令shell中运行以下命令：

```
python3 read_sql_table.py
```

你将看到由上述命令生成的以下输出：

```
fname  lname age gender   country
0  john  smith  30      m       usa
1  jane  smith  31      f    france
2  jack  jones  32      m    france
3  dave  stone  33      m     italy
4  sara  stein  34      f   germany
5  eddy  bower  35      m     spain
```

清单4.8展示了`sql_query.py`的内容，该文件读取`people`表的内容。

### 清单4.8：sql_query.py

```
from sqlalchemy import create_engine
import pymysql
import pandas as pd
engine = create_engine('mysql+pymysql://root:yourpassword@127.0.0.1',pool_recycle=3600)

query_1 = '''
select * from mytools.people
'''

print("从表创建dataframe：")
df_2 = pd.read_sql_query(query_1, engine)

print("dataframe：")
print(df_2)
```

清单4.8以几个`import`语句开头，然后将变量`engine`初始化为对MySQL实例的引用。接下来，变量`query_1`被定义为一个字符串变量，该变量指定一个SQL语句，用于选择`people`表的所有行，然后是变量`df_2`（一个dataframe），它返回执行变量`query_1`中指定的SQL语句的结果。最后的代码片段显示了`people`表的内容。在命令shell中运行以下命令：

```
python3 sql_query.py
```

你将看到由上述命令生成的以下输出：

```
fname  lname age gender  country
0  john  smith  30      m      usa
1  jane  smith  31      f   france
2  jack  jones  32      m   france
3  dave  stone  33      m    italy
4  sara  stein  34      f  germany
5  eddy  bower  35      m    spain
```

在命令shell中运行以下`Python`脚本：

```
python3 sql_query.py
```

你将看到由上述命令生成的以下输出：

```
fname  lname age gender  country
0  john  smith  30      m      usa
1  jane  smith  31      f   france
2  jack  jones  32      m   france
3  dave  stone  33      m    italy
4  sara  stein  34      f  germany
5  eddy  bower  35      m    spain
```

## 将SQL数据从Pandas导出到Excel

清单4.9展示了`sql_query_excel.py`的内容，该文件将`people`表的内容读入Pandas DataFrame，然后将后者导出到Excel文件。

### 清单4.9：sql_query_excel.py

```
from sqlalchemy import create_engine
import pymysql
import pandas as pd

engine = create_engine('mysql+pymysql://root:yourpassword@127.0.0.1/',pool_recycle=3600)

query_1 = '''
select * from mytools.people
'''

print("从表创建dataframe：")
df_2 = pd.read_sql_query(query_1, engine)

print("Pandas dataframe的内容：")
print(df_2)

import openpyxl
print("将dataframe保存到people.xlsx")
df_2.to_excel('people.xlsx', index=False)
```

清单4.9包含几个`import`语句，然后是变量`engine`，它被初始化为一个“端点”，通过该端点可以访问`MySQL`数据库。接下来的代码片段将变量`query_1`初始化为一个包含简单`SQL SELECT`语句的字符串。

接下来，变量`df_2`是一个`Pandas DataFrame`，它被初始化为调用变量`query_1`中定义的`SQL`语句的结果，之后显示`df_2`的内容。清单4.9中的最后一部分代码将`df_2`的内容保存到名为`people.xlsx`的`Excel`文档中。在命令shell中运行以下命令：

```
python3 sql_query_excel.py
```

上述命令将生成以下输出：

```
从people表创建dataframe
Pandas dataframe的内容：
  fname  lname  age gender  country
0  john  smith   30      m      usa
1  jane  smith   31      f   france
2  jack  jones   32      m   france
3  dave  stone   33      m    italy
4  sara  stein   34      f  germany
..   ...    ...   ..    ...      ...
73  jane  smith   31      f   france
74  jack  jones   32      m   france
75  dave  stone   33      m    italy
76  sara  stein   34      f  germany
77  eddy  bower   35      m    spain

[78 rows x 5 columns]
将dataframe保存到people.xlsx
```

> **注意** 你可能需要使用`Python 3.7`而不是`Python 3.8`或`Python 3.9`来运行前面的`Python`脚本。

下一节包含与`Pandas`相关的功能，不涉及任何数据库连接。由于本章的前一部分包含了与`Pandas`相关的功能，因此将此材料放在这里比较方便。但是，如果你愿意，可以跳过本节而不会影响连续性，直接进入讨论`SQLite`的下一节。

## MySQL和Connector/Python

`MySQL`提供了一个`connector/Python` API，作为连接`MySQL`数据库的另一种机制。本节包含一些简单的`Python`代码示例，这些示例依赖`connector/Python`连接到数据库并从数据库表中检索行。

在深入研究代码示例之前，请记住`MySQL 8`使用`mysql_native_password`而不是`caching_sha2_password`。因此，你需要为`auth_plugin`指定一个值（这在各种在线代码示例中并未明确说明）。以下是错误信息：

```
mysql.connector.errors.NotSupportedError: Authentication plugin 'caching_sha2_password' is not supported
```

解决方案在下一节的`Python`代码示例中已高亮显示。

## 建立数据库连接

清单4.10展示了`mysql_conn1.py`的内容，该文件演示了如何建立一个connector/Python数据库连接。

**清单4.10：mysql_conn1.py**

```
import mysql.connector

cnx = mysql.connector.connect(user='root',
                             password='yourpassword',
                             host='localhost',
                             database='employees',
                             auth_plugin='mysql_native_password')

cnx.close()
```

清单4.10包含一个`import`语句，以便为`Python` 3.9设置正确的路径。如果代码在你的系统上无需这两行代码也能正确执行，那么你可以安全地删除它们。

下一个代码片段是一个`import`语句，随后是将变量`cnx`初始化为数据库连接。请注意加粗显示的代码片段，这是`MySQL` 8连接到`MySQL`数据库所必需的，如本节引言部分所述。运行清单4.10中的代码，如果没有看到任何错误信息，则说明代码运行正确。

## 从数据库表中读取数据

清单4.11展示了`mysql_pandas.py`的内容，该文件演示了如何建立数据库连接并检索数据库表中的行。

**清单4.11：mysql_pandas.py**

```
import mysql.connector

mydb = mysql.connector.connect(user='root',
                             password='yourpassword',
                             host='localhost',
                             database='employees',
                             auth_plugin='mysql_native_password')

mycursor = mydb.cursor()

# select all rows from the employees table:
mycursor.execute('SELECT * FROM employees')

import pandas as pd

# populate a Pandas data frame with the data:
table_rows = mycursor.fetchall()
df = pd.DataFrame(table_rows)

print("data frame:")
print(df)

mydb.close()
```

清单4.11以与清单4.10相同的`import`语句开头，目的也相同。下一个代码片段是一个import语句，随后是将变量`cnx`初始化为数据库连接。请注意加粗显示的代码片段，这是MySQL 8连接到MySQL数据库所必需的。运行清单4.11中的代码，如果一切正常，你将看到以下输出：

```
=> Contents of data frame:
   0     1              2
0  1000  2000      Developer
1  2000  3000    Project Lead
2  3000  4000    Dev Manager
3  4000  4000  Senior Dev Manager
```

## 创建数据库表

清单4.12展示了`create_fun_table.py`的内容，该文件演示了如何建立数据库连接并创建一个数据库表。

**清单4.12：create_fun_table.py**

```
my_table = (
    "CREATE TABLE 'for_fun' ("
    "  'dept_no' char(4) NOT NULL,"
    "  'dept_name' varchar(40) NOT NULL,"
    "  PRIMARY KEY ('dept_no'), UNIQUE KEY 'dept_name' ('dept_name')"
    ") ENGINE=InnoDB")

DB_NAME = 'for_fun_db'

import mysql.connector
cnx = mysql.connector.connect(user='root',
                             password='yourpassword',
                             host='localhost',
                             database='mytools')

cursor = cnx.cursor()

try:
    print("Creating table {}: ".format(my_table), end='')
    cursor.execute(my_table)
except mysql.connector.Error as err:
    if err.errno == errorcode.ER_TABLE_EXISTS_ERROR:
        print("already exists.")
    else:
        print(err.msg)
else:
    print("Table created:", my_table)

cursor.close()

cnx.close()
```

清单4.12首先将变量`my_table`初始化为一个包含创建MySQL表的SQL语句的字符串。清单4.12的下一部分将变量`cnx`初始化为到`mytools`数据库的连接，然后将变量`cursor`初始化为数据库游标。

清单4.12的下一部分包含一个`try/catch`块，用于创建字符串变量`my_table`中指定的表`for_fun`。`except`块捕获与连接相关的错误，并在错误是由于指定的表已存在或其他原因发生时显示相应的消息。

运行清单4.12中的代码，如果一切正常，你将看到以下输出：

```
Creating table CREATE TABLE 'for_fun' ( 'dept_no' char(4) NOT NULL, 'dept_name' varchar(40) NOT NULL, PRIMARY KEY ('dept_no'), UNIQUE KEY 'dept_name' ('dept_name')) ENGINE=InnoDB: Table created: CREATE TABLE 'for_fun' ( 'dept_no' char(4) NOT NULL, 'dept_name' varchar(40) NOT NULL, PRIMARY KEY ('dept_no'), UNIQUE KEY 'dept_name' ('dept_name')) ENGINE=InnoDB
```

现在打开一个命令行shell，从`MySQL`提示符输入以下命令：

```
MySQL [mytools]> desc for_fun;
+-----------+--------------+------+-----+---------+-------+
| Field     | Type         | Null | Key | Default | Extra |
+-----------+--------------+------+-----+---------+-------+
| dept_no   | char(4)      | NO   | PRI | NULL    |       |
| dept_name | varchar(40)  | NO   | UNI | NULL    |       |
+-----------+--------------+------+-----+---------+-------+
2 rows in set (0.060 sec)
```

## 将PANDAS数据写入MYSQL表

清单4.13展示了`pandas_write_sql.py`的内容，该文件向你展示如何将Pandas DataFrame中的数据写入MySQL表。

**清单4.13：pandas_write_sql.py**

```
import pandas as pd

data = pd.DataFrame({
    'book_id':[12345, 12346, 12347],
    'title':['Python Programming', 'Learn MySQL', 'Data Science Cookbook'],
    'price':[29, 23, 27]
})

import mysql.connector

mydb = mysql.connector.connect (
    host="localhost",
    user="root",
    password="os1wald123",
    database = "mytools",
    auth_plugin='mysql_native_password'
)

from sqlalchemy import create_engine

engine = create_engine('mysql+pymysql://root:os1wald123@127.0.0.1:3306/mytools',pool_recycle=3600)
dbConn = engine.connect()

# The to_sql writes data into the book_details table:
data.to_sql('book_details', engine, if_exists='append',
index=False)

df = pd.read_sql("SELECT * FROM book_details", dbConn);
pd.set_option('display.expand_frame_repr', False)
print("Rows from book_details table:")
print(df)
dbConn.close()
```

清单4.13首先将变量`data`初始化为一个包含数据值的Pandas DataFrame，随后是变量`mydb`，它被初始化为一个数据库连接实例。

清单4.13的下一部分实例化了变量`engine`以及变量`dbConn`，后者将在向数据库写入数据时被调用。接下来，变量`data`调用其`to_sql()`方法，该方法还指定了表`book_details`、`engine`变量，并且如果表已存在，则使用`append`模式写入数据库。

清单4.13的最后一部分用`book_details`表中的所有数据填充变量`df`，然后在关闭数据库连接之前显示其内容。现在运行清单4.13中的代码，如果一切正常，你将看到以下输出：

```
Rows from book_details table:
  book_id                title  price
0   12345    Python Programming     29
1   12346          Learn MySQL     23
2   12347  Data Science Cookbook     27
```

导航到MySQL提示符并输入以下语句：

```
mysql> use mytools;
Database changed

mysql> desc book_details;
+----------+---------+------+-----+---------+-------+
| Field    | Type    | Null | Key | Default | Extra |
+----------+---------+------+-----+---------+-------+
| book_id  | bigint  | YES  |     | NULL    |       |
| title    | text    | YES  |     | NULL    |       |
| price    | bigint  | YES  |     | NULL    |       |
+----------+---------+------+-----+---------+-------+
3 rows in set (0.00 sec)

mysql> select * from book_details;
+---------+---------------------------+-------+
| book_id | title                     | price |
+---------+---------------------------+-------+
|   12345 | Python Programming        |    29 |
|   12346 | Learn MySQL               |    23 |
|   12347 | Data Science Cookbook      |    27 |
+---------+---------------------------+-------+
3 rows in set (0.00 sec)
```

现在再次运行清单4.13中的代码，然后再次执行前面的SQL语句：

```
mysql> select * from book_details;
+---------+---------------------------+-------+
| book_id | title                     | price |
+---------+---------------------------+-------+
|   12345 | Python Programming        |    29 |
|   12346 | Learn MySQL               |    23 |
|   12347 | Data Science Cookbook      |    27 |
|   12345 | Python Programming        |    29 |
|   12346 | Learn MySQL               |    23 |
|   12347 | Data Science Cookbook      |    27 |
+---------+---------------------------+-------+
6 rows in set (0.00 sec)
```

如你所见，`book_details`表中现在有6行数据。插入相同三行数据的原因是以下SQL语句中的append值：

```
data.to_sql('book_details', engine, if_exists='append', index=False)
```

至此，本章关于Pandas和MySQL的部分结束。下一节将向你介绍SQLite，这是一个可在多个平台上使用的RDBMS。

## 在PANDAS中读取XML数据

清单4.14展示了`books.xml`的内容，清单4.15展示了`pandas_read_xml.py`的内容，该文件向你展示如何在Pandas中读取XML文档的内容。

## 代码清单 4.14：books.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<books>
  <book>
    <name>SQL Fundamentals</name>
  </book>
  <book>
    <name>SVG Fundamentals</name>
  </book>
  <book>
    <name>Python and Machine Learning</name>
  </book>
</books>
```

## 代码清单 4.15：pandas_read_xml.py

```python
# this code might require Python3.7
import pandas as pd

filename="books.xml"

df = pd.read_xml(filename)
print("XML data:")
print(df)
```

代码清单 4.15 首先用一个现有 XML 文档的名称初始化变量，然后调用 Pandas 的 `read_xml()` 方法，以便用 XML 文档中的数据填充变量 `df`，之后打印 `df` 的内容。现在运行代码清单 4.15 中的代码，如果一切正常，你将看到以下输出：

```
Rows from book_details table:

XML data:
                name
0  SQL Fundamentals
1  SVG Fundamentals
2  Python and Machine Learning
```

## 在 PANDAS 中读取 JSON 数据

代码清单 4.16 展示了 `pandas_read_json.py` 的内容，向你展示如何在 Pandas 中读取 JSON 字符串。

## 代码清单 4.16：pandas_read_json.py

```python
from io import StringIO
import pandas as pd

books = '{"name": "SQL Fundamentals"}\n{"name": "SQL Fundamentals"}\n{"name": "Python and Machine Learning"}\n'

json = StringIO(books)
result = pd.read_json(json, lines=True)

print("json:",result)
```

代码清单 4.16 以两条 `import` 语句开始，然后用一个名称/值对字符串初始化变量 `books`。接着，变量 `json` 根据 `books` 的内容被初始化为一个 JSON 字符串。然后，通过调用 Pandas 的 `read_json()` 方法并传入变量 `json`，来初始化变量 `result`，之后打印其内容。现在运行代码清单 4.16 中的代码，如果一切正常，你将看到以下输出：

```
XML data:
          name
0  SQL Fundamentals
1  SVG Fundamentals
2  Python and Machine Learning
```

代码清单 4.17 展示了 `books.json` 的内容，代码清单 4.18 展示了 `pandas_read_json.py` 的内容，向你展示如何在 Pandas 中读取 JSON 文件的内容。

## 代码清单 4.17：books.json

```json
[
{"name": "SQL Fundamentals"},
{"name": "SQL Fundamentals"},
{"name": "Python and Machine Learning"}
]
```

## 代码清单 4.18：pandas_read_json2.py

```python
import pandas as pd

filename="books.json"

df = pd.read_json(filename)
print("JSON data:")
print(df.to_string())
```

代码清单 4.18 与代码清单 4.16 类似，但这次没有使用 `StringIO`，并且通过调用 `to_string()` 方法来打印 DataFrame `df` 的内容。现在运行代码清单 4.18 中的代码，如果一切正常，你将看到以下输出：

```
JSON data:
          name
0  SQL Fundamentals
1  SVG Fundamentals
2  Python and Machine Learning
```

## 处理基于 JSON 的数据

一个 JSON 对象由以冒号分隔的名称/值对表示的数据组成，数据对象之间用逗号分隔。一个对象在花括号 `{}` 内指定，而对象数组则由方括号 `[]` 表示。请注意，字符值的数据元素在双引号 `""` 内（但数字数据没有引号）。

这是一个简单的 JSON 对象示例：

```json
{ "fname":"Jane", "lname":"Smith", "age":33, "city":"SF" }
```

这是一个简单的 JSON 对象数组示例（注意外层的方括号）：

```json
[
{ "fname":"Jane", "lname":"Smith", "age":33, "city":"SF" },
{ "fname":"John", "lname":"Jones", "age":34, "city":"LA" },
{ "fname":"Dave", "lname":"Stone", "age":35, "city":"NY" },
]
```

## Python 字典与 JSON

Python 的 `json` 库使你能够在 Python 中处理基于 JSON 的数据。代码清单 4.19 展示了 `dict2json.py` 的内容，说明了如何将 Python 字典转换为 JSON 字符串。

## 代码清单 4.19：dict2json.py

```python
import json

dict1 = {}
dict1["fname"] = "Jane"
dict1["lname"] = "Smith"
dict1["age"]   = 33
dict1["city"]  = "SF"

print("Python dictionary to JSON data:")
print("dict1:",dict1)
json1 = json.dumps(dict1, ensure_ascii=False)
print("json1:",json1)
print("")

# convert JSON string to Python dictionary:
json2 = '{"fname":"Dave", "lname":"Stone", "age":35,
"city":"NY"}'
dict2 = json.loads(json2)
print("JSON data to Python dictionary:")
print("json2:",json2)
print("dict2:",dict2)
```

代码清单 4.19 调用 `json.dumps()` 函数来执行从 Python 字典到 JSON 字符串的转换。运行代码清单 4.19 中的代码，你将看到以下输出：

```
Python dictionary to JSON data:
dict1: {'fname': 'Jane', 'lname': 'Smith', 'age': 33, 'city': 'SF'}
json1: {"fname": "Jane", "lname": "Smith", "age": 33, "city": "SF"}

JSON data to Python dictionary:
json2: {"fname":"Dave", "lname":"Stone", "age":35, "city":"NY"}
dict2: {'fname': 'Dave', 'lname': 'Stone', 'age': 35, 'city': 'NY'}
```

## Python、Pandas 与 JSON

代码清单 4.20 展示了 `pd_python_json.py` 的内容，说明了如何将 Python 字典转换为 Pandas DataFrame，然后将 DataFrame 转换为 JSON 字符串。

## 代码清单 4.20：pd_python_json.py

```python
import json
import pandas as pd

dict1 = {}
dict1["fname"] = "Jane"
dict1["lname"] = "Smith"
dict1["age"]   = 33
dict1["city"]  = "SF"

df1 = pd.DataFrame.from_dict(dict1, orient='index')
print("Pandas df1:")
print(df1)
print()

json1 = json.dumps(dict1, ensure_ascii=False)
print("Serialized to JSON1:")
print(json1)
print()

print("Data frame to JSON2:")
json2 = df1.to_json(orient='split')
print(json2)
```

代码清单 4.20 用一个用户的多个属性（名字、姓氏等）初始化了一个 Python 字典 `dict1`。接着，从 Python 字典 `dict1` 创建了 DataFrame `df1`，并显示了其内容。

代码清单 4.20 的下一部分通过序列化 `dict1` 的内容来初始化变量 `json1`，并显示了其内容。代码清单 4.20 中的最后一个代码块将变量 `json2` 初始化为将 DataFrame `df1` 转换为 JSON 字符串的结果。运行代码清单 4.20 中的代码，你将看到以下输出：

```
dict1: {'fname': 'Jane', 'lname': 'Smith', 'age': 33, 'city': 'SF'}

Pandas df1:
0
fname Jane
lname Smith
age 33
city SF

Serialized to JSON1:
{"fname": "Jane", "lname": "Smith", "age": 33, "city": "SF"}

Data frame to JSON2:
{"columns":[0],"index":["fname","lname","age","city"],
"data":[["Jane"],["Smith"],[33],["SF"]]}
json1: {"fname": "Jane", "lname": "Smith", "age": 33,
"city": "SF"}
```

## PANDAS 与正则表达式（可选）

本节标记为“可选”，因为代码片段需要理解正则表达式。如果你还没准备好学习正则表达式，可以跳过本节，不会影响内容的连贯性。
代码清单 4.21 展示了 `pandas_regexs.py` 的内容，说明了如何使用正则表达式从 Pandas DataFrame 中提取数据。

## 代码清单 4.21：pandas_regexs.py

```python
import pandas as pd

schedule = ["Monday: Prepare lunch at 12:30pm for VIPs",
            "Tuesday: Yoga class from 10:00am to 11:00am",
            "Wednesday: PTA meeting at library at 3pm",
            "Thursday: Happy hour at 5:45 at Julie's house.",
            "Friday: Prepare pizza dough for lunch at 12:30pm.",
            "Saturday: Early shopping for the week at 8:30am.",
            "Sunday: Neighborhood bbq block party at 2:00pm."]
# create a Pandas DataFrame:
df = pd.DataFrame(schedule, columns = ['dow_of_week'])
# convert to lowercase:
df = df.applymap(lambda s:s.lower() if type(s) == str else s)
print("df:")
print(df)
print()

# character count for each string in df['dow_of_week']:
print("string lengths:")
print(df['dow_of_week'].str.len())
print()

# the number of tokens for each string in df['dow_of_week']
print("number of tokens in each string in df['dow_of_week']:")
print(df['dow_of_week'].str.split().str.len())
print()

# the number of occurrences of digits:
print("number of digits:")
print(df['dow_of_week'].str.count(r'\d'))
print()

# display all occurrences of digits:
print("show all digits:")
print(df['dow_of_week'].str.findall(r'\d'))
print()

# display hour and minute values:
print("display (hour, minute) pairs:")
print(df['dow_of_week'].str.findall(r'(\d?\d):(\d\d)'))
print()

# create new columns from hour:minute value:
print("hour and minute columns:")
print(df['dow_of_week'].str.extract(r'(\d?\d):(\d\d)'))
print()
```

代码清单 4.21 用一组字符串初始化变量 `schedule`，每个字符串指定了一个整周的每日待办事项。每个待办事项的格式为 `day:task`，其中 `day` 是星期几，`task` 是一个字符串，指定了在该特定日期需要完成的任务。

接下来，用 `schedule` 的内容初始化 DataFrame `df1`，然后是一个定义 lambda 表达式的例子，该表达式将基于字符串的值转换为小写，如下所示：

```python
df = df.applymap(lambda s:s.lower() if type(s) == str else s)
```

前面的代码片段很有用，因为你不需要指定 DataFrame 的各个列：代码会忽略任何非字符串值（如整数和浮点数）。

接下来的两组代码块涉及使用你在前面示例中见过的 `applymap()`、`split()` 和 `len()` 方法进行各种操作。下一个代码块通过以下代码片段中的正则表达式显示每个待办事项中的数字个数：

```python
print(df['dow_of_week'].str.count(r'\d'))
```

下一个代码块通过以下代码片段中的正则表达式显示每个待办事项中的实际数字（而不是数字个数）：print(df['dow_of_week'].str.findall(r'\d'))

最终的代码块通过以下代码片段中的正则表达式，显示了形如`小时:分钟`的字符串：

```
print(df['dow_of_week'].str.findall(r'(\d?\d):(\d\d)'))
```

正如本节开头所提到的，你可以通过阅读本书的附录之一来了解更多关于正则表达式的知识。运行清单4.21中的代码，你将看到以下输出：

```
=> df:
   dow_of_week
0  monday: prepare lunch at 12:30pm for vips
1  tuesday: yoga class from 10:00am to 11:00am
2  wednesday: pta meeting at library at 3pm
3  thursday: happy hour at 5:45 at julie's house.
4  friday: prepare pizza dough for lunch at 12:30pm.
5  saturday: early shopping for the week at 8:30am.
6  sunday: neighborhood bbq block party at 2:00pm.
```

```
=> string lengths:
0    41
1    43
2    40
3    46
4    49
5    48
6    47
Name: dow_of_week, dtype: int64
```

```
=> number of tokens in each string in df['dow_of_week']:
0    7
1    7
2    7
3    8
4    8
5    8
6    7
Name: dow_of_week, dtype: int64
```

```
=> number of digits:
0    4
1    8
2    1
3    3
4    4
5    3
6    3
Name: dow_of_week, dtype: int64
```

```
=> show all digits:
0              [1, 2, 3, 0]
1  [1, 0, 0, 0, 1, 1, 0, 0]
2                          [3]
3                   [5, 4, 5]
4               [1, 2, 3, 0]
5                 [8, 3, 0]
6                 [2, 0, 0]
Name: dow_of_week, dtype: object
```

```
=> display (hour, minute) pairs:
0                 [(12, 30)]
1  [(10, 00), (11, 00)]
2                       []
3                 [(5, 45)]
4                 [(12, 30)]
5                 [(8, 30)]
6                 [(2, 00)]
Name: dow_of_week, dtype: object
```

```
=> hour and minute columns:

      0     1
0    12    30
1    10    00
2   NaN   NaN
3     5    45
4    12    30
5     8    30
6     2    00
```

## 什么是 SQLite？

SQLite 是一个轻量级、可移植的开源关系数据库管理系统，可在 Windows、Linux、MacOS 以及 Android 和 iOS 上使用。其官方网站在此：

https://www.sqlite.org

你可以在此处找到一些最常用 SQLite 命令的教程：

https://www.sqlitetutorial.net/sqlite-commands/

此外，SQLite 符合 ACID 标准，并且也实现了大部分 SQL 标准。让我们来看看 SQLite 的一些特性以及安装过程，这两者将在两个小节中进行讨论。

## SQLite 特性

SQLite 提供了几个有用的功能，其中一些列举如下：

-   不需要单独的服务器进程或系统即可运行
-   无需系统管理
-   无外部依赖
-   可以在无服务器环境中运行。
-   可在多个平台（Unix、Linux、Mac、Windows）上使用
-   ACID 事务
-   完全支持 SQL92 中的所有功能

## SQLite 安装

导航到以下网站并下载适合你操作系统的发行版：

https://www.sqlite.org/download.html

第二步是将下载的文件解压到一个方便的位置，我们假设该目录为 `$HOME/sqlite3_home`。

请注意，如果你使用的是 MacBook，那么包含 `sqlite3` 可执行文件的目录会自动包含在 `PATH` 变量中。为确保无误，请输入以下命令查看 `sqlite3` 是否可访问：

which sqlite3

如果上述命令返回空行，则你需要将 `sqlite3` 所在的 `bin` 目录路径包含进来。例如，如果上述目录是 `$HOME/sqlite3_home/bin`，则按如下方式更新 `PATH` 环境变量：

export PATH=$HOME/sqlite_home/bin:$PATH

## 创建数据库和表

以下命令序列向你展示如何启动 sqlite 并创建一个名为 `test.db` 的数据库：

```
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite>
sqlite> .help
.auth ON|OFF           Show authorizer callbacks
.backup ?DB? FILE      Backup DB (default "main") to FILE
.bail on|off           Stop after hitting an error.  Default OFF
.binary on|off         Turn binary output on or off.  Default OFF
.cd DIRECTORY          Change the working directory to DIRECTORY
.changes on|off        Show number of rows changed by SQL
// details omitted for brevity
.trace ?OPTIONS?       Output each SQL statement as it is run
.vfsinfo ?AUX?         Information about the top-level VFS
.vfslist               List all available VESes
.vfsname ?AUX?         Print the name of the VFS stack
.width NUM1 NUM2 ...   Set column widths for "column" mode
```

```
sqlite> .databases
databases
main: /tmp/test.db
sqlite> .quit
列出当前目录中的文件，你将看到以下内容：
-rw-r--r--   1 oswaldcampesato  staff         0 Aug  5 10:36 test.db
```

现在通过执行以下命令序列在 sqlite3 中创建一个名为 `books` 的表：

```
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite>
sqlite> CREATE TABLE books(author text, title text, year integer, price real);
sqlite> .tables
books
sqlite> select * from books;
sqlite> # insert data later
sqlite>
sqlite> .quit
```

## 插入、选择和删除表数据

以下命令序列向你展示如何在名为“test.db”的数据库中对 `books` 表执行数据相关操作：

```
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> INSERT INTO books(author, title, year, price) VALUES ("John Doe", "Unix Tips", "2020", "34.95");
sqlite> select * from books;
John Doe|Unix Tips|2020|34.95
sqlite> delete from books;
sqlite> select * from books;
sqlite>
sqlite> .tables
books
sqlite> drop table books;
sqlite>
sqlite> .quit
```

## 启动 SQL 文件

清单 4.22 显示了 `create_table.sql` 的内容，清单 4.23 显示了 `insert_data.sql` 的内容。

### 清单 4.22：create_table.sql

```
CREATE TABLE books2(author text, title text, year integer,
price real);
```

### 清单 4.23：insert_data.sql

```
INSERT INTO books2(author, title, year, price)
VALUES ("Oswald Campesato", "C Programming", "2018",
"35.95");
```

按如下方式启动上述 SQL 文件：

```
sqlite3 test.db < create_table.sql
sqlite3 test.db < insert_data.sql
```

让我们返回到 sqlite3 提示符，检查表 `books2` 的结构及其内容：

```
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite>
sqlite> .schema books2
CREATE TABLE books2(author text, title text, year integer,
price real);
sqlite> select * from books2;
Oswald Campesato|C Programming|2018|35.95
```

## 删除表和数据库

```
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite>
sqlite> drop table books2;
sqlite> .tables
sqlite>
$ sqlite3 test.db

SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite>
sqlite> .tables
sqlite>
sqlite> .quit
```

现在通过调用 `bash rm` 命令删除数据库 `test.db`，如下所示：

```
rm test.db
sqlite> .quit
```

## 将 CSV 数据加载到 sqlite 表中

清单 4.24 显示了包含 65 行数据的 `rainfall.csv` 的内容，清单 4.25 显示了 `load_rainfall.sql` 的内容。

**清单 4.24：rainfall.csv**

```
CREATE
2023-01-02,0
2023-01-03,1
2023-01-04,0
2023-01-05,2
2023-01-06,3
// details omitted for brevity
2023-03-27,60
2023-03-28,29
2023-03-29,26
2023-03-30,44
2023-03-31,8
```

**清单 4.25：load_rainfall.sql**

```
DROP TABLE IF EXISTS rainfall;
CREATE TABLE rainfall ( "day" TEXT, "centimeters" REAL);

.mode csv
.import rainfall.csv rainfall
```

清单 4.25 首先删除已存在的表 `rainfall`（如果存在），然后创建 `rainfall` 表，该表包含一个文本列和一个实数值列，分别名为 `day` 和 `centimeters`。现在运行清单 4.25 中的代码，然后导航到 `sqlite3` 提示符以检查 `rainfall` 表中的行数：

```
sqlite3 mytools.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> select count(*) from rainfall;
65
sqlite> .quit
```

在下一节中，你将学习如何编写 `Python` 代码来管理 `sqlite3` 中的数据，并学习如何从 `rainfall` 表中提取数据以使用 `Pandas` 生成直方图。

## PYTHON 与 SQLITE

本节包含一系列 Python 文件，展示了如何在 sqlite3 中执行各种操作，这些操作是你之前在 sqlite3 命令行中学习过的示例的对应版本。请注意，Python 代码示例使用的是 `mytools.db` 数据库，而不是 `test.db` 数据库。

## 连接到 sqlite3 数据库

清单 4.26 展示了 `connect_db.py` 的内容，向你演示如何在 Python 中连接到 sqlite3 数据库。

```python
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()
con.commit()
con.close()
```

清单 4.26 是一个“无操作”的 Python 代码示例，它只是简单地连接到 `mytools.db` 数据库。

## 在 sqlite3 数据库中创建表

清单 4.27 展示了 `connect_db.py` 的内容，向你演示如何在 Python 中连接到 sqlite3 数据库。

```python
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()

cursor.execute(
    CREATE TABLE books(author text, title text, year integer,
    price real);
    )

con.commit()
con.close()
```

清单 4.27 创建了一个游标，然后执行 SQL 创建语句，以便在 `mytools.db` 数据库中创建 `books` 表。

## 在 sqlite3 表中插入数据

清单 4.28 展示了 `insert_data.py` 的内容，向你演示如何在 Python 中向 sqlite3 表插入数据。

### 清单 4.28：insert_data.py

```python
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()

sql = """ INSERT INTO books(author, title, year, price)
         VALUES ("Tom Smith", "Intro to TypeScript",
         "2022", "39.95") """

cursor.execute(sql)

con.commit()
con.close()
```

清单 4.28 创建了一个游标，然后执行 SQL 插入语句，以便在 `mytools.db` 数据库的 `books` 表中插入数据。

## 从 sqlite3 表中查询数据

清单 4.29 展示了 `select_data.py` 的内容，向你演示如何在 Python 中从 sqlite3 表查询数据。

### 清单 4.29：select_data.py

```python
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()

sql = """ SELECT * FROM books; """

cursor.execute(sql)

row_count = 0
all_rows = cursor.fetchall()

print("Contents of table books:")
for row in all_rows:
    row_count += 1
    print("row:",row)

con.commit()
con.close()

print("row count:",row_count)
print()
```

清单 4.29 创建了一个游标，然后执行 SQL 查询语句，以便从 `mytools.db` 数据库的 `books` 表中查询数据。清单 4.29 的下一部分将变量 `all_rows` 初始化为对 `books` 表中数据的引用，然后通过一个循环遍历 `all_rows` 中的元素并打印其内容。请注意，最后的代码片段显示了 `books` 表中的行数。

## 从 sqlite3 表填充 Pandas DataFrame

清单 4.30 展示了 `read_sqlite3_into_pandas.py` 的内容，向你演示如何在 Python 中使用 sqlite3 表的数据填充 Pandas DataFrame。

### 清单 4.30：`read_sqlite3_into_pandas.py`

```python
import sqlite3
import pandas as pd

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query("SELECT * FROM books;", con)
con.close()

print("=> Contents of book table:")
print(df)
```

清单 4.30 创建了一个游标，然后执行 SQL 查询语句，以便从 `mytools.db` 数据库的 `books` 表中查询数据。清单 4.30 的下一部分通过调用 Pandas 方法 `read_sql_query()`，用 `books` 表的内容初始化 `df`。清单 4.30 中的下一个代码片段显示了 Pandas DataFrame `df` 的内容。运行清单 4.30 中的代码，你将看到以下输出：

```
=> Contents of book table:
   author              title  year  price
0  John Doe          Unix Tips  2020  34.95
1  Oswald C      C Programming  2018  35.95
2  Tom Smith  Intro to TypeScript  2022  39.95
```

虽然你可以像使用 MySQL 一样从命令行执行 SQL 操作，但在 IDE 中使用 SQLite 可能会更容易。事实上，一个非常强大的 IDE 是 SQLiteStudio，我们将在下一节中讨论它。

## 使用 sqlite3 表中的数据创建直方图 (1)

清单 4.31 展示了 `rainfall_hist1.py` 的内容，向你演示如何定义一个简单的 SQL 查询，以便根据 `rainfall` 表中的数据创建直方图。

### 清单 4.31：`rainfall_hist1.py`

```python
import sqlite3
import pandas as pd

sql = """
SELECT
    cast(centimeters/10.00 as int)*10 as cent_floor,
    count(*) as count
FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

print("=> Histogram of Rainfall:")
print(df)
```

清单 4.31 以两个 `import` 语句开始，然后用一个涉及 `rainfall` 表的 SQL 语句初始化字符串变量 `sql`。接下来，变量 `con` 被初始化为到数据库 `mytools.db` 的数据库连接。

清单 4.31 的下一部分调用 `read_sql_query()` 方法来读取 `rainfall` 表的内容，并用这些数据填充 DataFrame `df`。最后，关闭连接并打印 `df` 的内容。现在运行清单 4.31 中的代码，你将看到以下输出：

```
=> Histogram of Rainfall:
   cent_floor  count
0           0     27
1          10     14
2          20      9
3          30      9
4          40      3
5          50      2
6          60      1
```

如果你想将值 10.00 替换为一个变量，可以使用以下代码片段：

```python
factor = 10.00
sql = "SELECT cast(centimeters/"+str(factor)+" as
int)*"+str(factor)+" as cent_floor, count(*) as count FROM
rainfall GROUP by 1 ORDER by 1;"
```

然而，对于更长、更复杂的 SQL 语句，前面的风格很快就会变得笨拙。

## 使用 sqlite3 表中的数据创建直方图 (2)

清单 4.32 展示了 `rainfall_hist2.py` 的内容，向你演示如何定义一个简单的 SQL 查询，以便根据 `rainfall` 表中的数据创建直方图。

### 清单 4.32：rainfall_hist2.py

```python
import sqlite3
import pandas as pd

sql = """
select
    bucket_floor,
    'FROM ' || bucket_floor || ' TO ' || bucket_ceiling as bucket_name,
    count(*) as count
from (
    select
        cast(centimeters/10.00 as int)*10 as bucket_floor,
        cast(centimeters/10.00 as int)*10 + 10 as bucket_ceiling
    from rainfall
) x
group by 1, 2
order by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

print("=> Histogram of Rainfall:")
print(df)
```

清单 4.32 与前面的示例类似，并进行了一些微调，以便打印更详细的数据版本。现在运行清单 4.32 中的代码，你将看到以下输出：

```
=> Histogram of Rainfall:
   bucket_floor    bucket_name  count
0             0   FROM 0 TO 10     27
1            10  FROM 10 TO 20     14
2            20  FROM 20 TO 30      9
3            30  FROM 30 TO 40      9
4            40  FROM 40 TO 50      3
5            50  FROM 50 TO 60      2
6            60  FROM 60 TO 70      1
```

## 使用 SQLITE3 工具

前两节向你展示了如何直接使用 sqlite3，无论是通过 sqlite3 命令行还是从命令行。以下小节简要讨论以下用于处理 sqlite3 的有用工具：

- SQLiteStudio
- DB Browser
- SQLiteDict

## SQLiteStudio 安装

SQLiteStudio 是一个开源的 SQLite IDE，使你能够执行许多数据库操作，例如创建、更新和删除表和视图。导航到以下网站，下载适合你操作系统的发行版，并执行指定的安装步骤：

https://sqlitestudio.pl/

https://mac.softpedia.com/get/Developer-Tools/SQLiteStudio.shtml

图 4.6 展示了 `employees` 表的结构，其定义与 MySQL 中 `mytools` 数据库的 `employees` 表相同。

![图 4.6 employees 表。](img/a0bba788cd900454d2e0644d25863ac3_164_0.png)

图 4.7 展示了 `employees` 表中三行的截图，你可以在顶部预填充了 NULL 值的行中插入第四行数据。

![图 4.7 employees 表中的三行。](img/a0bba788cd900454d2e0644d25863ac3_164_1.png)

## DB Browser for SQLite 安装

DB Browser 是一款开源且面向可视化的 SQLite 工具，它使您能够执行各种与数据库相关的操作，例如创建和更新文件。此外，该工具还允许您通过类似电子表格的界面来管理数据。

请访问以下网站，下载适用于您操作系统的发行版，并按照指定的安装步骤进行操作：

https://www.macupdate.com/app/mac/38584/db-browser-for-sqlite/download/secure

以下网站包含大量 URL，提供了关于 DB Browser 功能的详细信息：

https://sqlitebrowser.org

## SQLiteDict（可选）

SQLiteDict 是一个开源工具，它是对 sqlite3 的封装，可在此处下载：

https://pypi.org/project/sqlitedict/

SQLiteDict 使您能够将字典持久化到文件系统上的文件中，如清单 4.33 中的代码所示。

### 清单 4.33：sqlitesavedict1.py

```
# pip3 install sqlitedict

from sqlitedict import SqliteDict

mydict = SqliteDict('./my_db.sqlite', autocommit=True)
mydict['pasta'] = 'pasta'
mydict['pizza'] = 'pizza'

for key, value in mydict.iteritems():
    print("key:",key," value:",value)

# dictionary functions work:
print("length:",len(mydict))
mydict.close()

# a client instance:
myclient = MongoClient("localhost",27017)
```

清单 4.33 包含一个导入语句，随后是变量 `mydict`，它被初始化为一个包含两个字符串 `pasta` 和 `pizza` 的字典。接下来的代码片段包含一个循环，用于显示 `mydict` 的键/值对，然后是 `mydict` 字典的长度。下一个代码片段关闭字典，然后在默认端口启动一个 MongoDB 客户端。现在运行清单 4.33 中的代码，您将看到以下输出：

```
key: pasta  value: pasta
key: pizza  value: pizza
number of items: 2
```

清单 4.34 展示了如何读取清单 4.33 中保存的文件内容。

### 清单 4.34：sqlitereaddict1.py

```
# pip3 install sqlitedict

# read the contents of my_db.sqlite
# and note no autocommit=True
with SqliteDict('./my_db.sqlite') as mydict:
    print("old:", mydict['pasta'])
    mydict['pasta'] = u"more pasta"
    print("new:", mydict['pasta'])
    mydict['pizza'] = range(10)
    mydict.commit()
    # this is not persisted to disk:
    mydict['dish'] = u"deep dish"

# open the same file again:
with SqliteDict('./my_db.sqlite') as mydict:
    print("pasta:",mydict['pasta'])
    # this line will cause an error:
    #print("dish value:",mydict['dish'])
```

清单 4.34 包含一段代码，该代码从 `mydict` 中读取 `pasta` 的现有值，然后更新其值，最后保存其新值。清单 4.34 中的最后一个代码块读取存储的内容并显示键/值对。现在运行清单 4.34 中的代码，您将看到以下输出：

```
old: pasta
new: more pasta
pasta: more pasta
```

请查阅在线文档，了解通过 sqlitedict 可用的其他功能信息。

## 使用 BEAUTIFUL SOUP

Beautiful Soup 是一个 Python 库，它使您能够从 HTML 网页和 XML 文档中解析数据。如果您熟悉 XPath，那么您已经了解了使用 Beautiful Soup 可以做什么（它支持 XPath 功能的一个子集）。

Beautiful Soup 可以遍历 HTML 网页和 XML 文档（包括 SVG 文档）的树状结构，以提取所需的数据或文本。

此外，Beautiful Soup 既可以处理您笔记本电脑文件系统上的文档，也可以处理从实时 HTML 网页“抓取”的数据。为了让您有个概念，Beautiful Soup 可以轻松地从以下网页的每一行中提取数据：

```
<html>
<body>
  <table>
    <tr><td>50</td><td>80</td></tr>
    <tr><td>150</td><td>180</td></tr>
  </table>
</body>
</html>
```

### 解析 HTML 网页

清单 4.35 显示了 `sample.html` 的内容，清单 4.36 显示了 `bsoup1.py` 的内容，该文件从 `sample.html` 中提取数据，然后使用 Pandas 绘制条形图。

### 清单 4.35：sample.html

```
<html>
<body>
  <table>
    <tr>
      <td>50</td>
      <td>80</td>
      <td>72</td>
      <td>68</td>
    </tr>
    <tr>
      <td>150</td>
      <td>180</td>
      <td>172</td>
      <td>168</td>
    </tr>
  </table>
</body>
</html>
```

### 清单 4.36：bsoup1.py

```
import pandas as pd

# pip3 install BeautifulSoup4
from bs4 import BeautifulSoup

# read file and parse HTML:
filename="sample.html"
with open(filename) as f:
    content = f.read()
    soup = BeautifulSoup(content, 'html.parser')

print("=> table data:")
#table = soup.table
table = soup.find("table")
print(table)
print()

print("=> table rows:")
rows = soup.find_all('tr')
for row in rows:
    print ("=> found row:",row)
print()

"""
# scraping a live HTML Web page:
# pip3 install requests
import requests
URL = "https://www.yahoo.com"
page = requests.get(URL)
soup = BeautifulSoup(page.content, 'html.parser')
"""
```

清单 4.36 以 `import` 语句开始，然后用 HTML 网页 `sample.html` 的内容初始化变量 `content`。在打印变量 `content` 的内容之后，下一个代码块通过变量 `content` 将 `sample.html` 中的表格集合填充到变量 `table` 中，并通过一个简单的循环显示该表格集合。

清单 4.36 的下一部分查找所有 `<tr>` 元素，并将这些数据填充到变量 `rows` 中。一个简单的循环遍历变量 `rows` 的内容并打印每个数据行。现在运行清单 4.36 中的代码，您将看到以下输出：

```
=> table data:
<table>
<tr>
<td>50</td>
<td>80</td>
<td>72</td>
<td>68</td>
</tr>
<tr>
<td>150</td>
<td>180</td>
<td>172</td>
<td>168</td>
</tr>
</table>

=> table rows:
=> found row: <tr>
<td>50</td>
<td>80</td>
<td>72</td>
<td>68</td>
</tr>
=> found row: <tr>
<td>150</td>
<td>180</td>
<td>172</td>
<td>168</td>
</tr>
```

## BEAUTIFUL SOUP 与 PANDAS

本节中的代码示例使用 Beautiful Soup 从上一节看到的网页 `sample.html` 中的 HTML 表格中提取数据值。这些数据用于填充一个 Pandas DataFrame，之后使用 Pandas API 和 Matplotlib API 显示一个条形图，两者都在清单 4.38 的末尾以粗体显示。尽管 Matplotlib 直到第 5 章才讨论，但该代码片段非常直观，不需要任何关于 Matplotlib 的实质性知识。

清单 4.37 显示了 `bsoup2.py` 的内容，向您展示如何在 Pandas 中渲染条形图。

### 清单 4.37：bsoup2.py

```
from bs4 import BeautifulSoup
import numpy as np
import pandas as pd

# read file and parse HTML:
filename="sample.html"
with open(filename) as f:
    content = f.read()
    soup = BeautifulSoup(content, 'html.parser')

rows = soup.find_all('tr')
all_data = []
for row in rows:
    row_items = row.find_all('td')
    print("row_items:",row_items)
    # create an array of <td> for each row:
    values = [td.get_text() for td in row_items]
    print("values:",values)
    # convert to integers:
    values = np.asarray(values)
    values = values.astype(int)
    print("values:",values)
    # append to matrix:
    all_data.append(values)

print()
print("all_data:",all_data)

df = pd.DataFrame(all_data)
print("df:")
print(df)

# bar chart:
ax = df.plot.bar()
plt.show()
```

清单 4.37 以 import 语句开始，然后... 现在运行清单 4.37 中的代码，您将看到以下输出：

```
row_items: [<td>50</td>, <td>80</td>, <td>72</td>, <td>68</td>]
values: ['50', '80', '72', '68']
values: [50 80 72 68]

row_items: [<td>150</td>, <td>180</td>, <td>172</td>, <td>168</td>]
values: ['150', '180', '172', '168']
values: [150 180 172 168]

all_data: [array([50, 80, 72, 68]), array([150, 180, 172, 168])]
df:
     0    1    2    3
0   50   80   72   68
1  150  180  172  168
```

图 4.8 显示了使用网页 `sample.html` 中的数据填充的条形图。

![来自 HTML 网页的条形图。](img/a0bba788cd900454d2e0644d25863ac3_170_0.png)

图 4.8 来自 HTML 网页的条形图。

## BEAUTIFUL SOUP 与实时 HTML 网页

本节的代码示例使用 Beautiful Soup 来解析实时 HTML 网页的内容。本节的关键区别在于包含了一个用于抓取在线 HTML 网页内容的代码片段。
清单 4.38 展示了 `bsoup3.py` 的内容，该文件向你展示了如何在 Pandas 中渲染条形图。

**清单 4.38：bsoup3.py**

```python
from bs4 import BeautifulSoup

import re
import requests

URL = "https://www.yahoo.com"
page = requests.get(URL)
soup = BeautifulSoup(page.content, 'html.parser')

print("-------------------------")
print("page before:")
print(page.text)
print("-------------------------")
print()

divs = soup.find('div')
print("-------------------------")
print("<div> elements:")
print(divs)
print("-------------------------")
print()

tables = soup.find('tables')
print("-------------------------")
print("table elements:")
print(tables)
print("-------------------------")
print()

#links = soup.find('html/head/links')
links = soup.find('links')
print("-------------------------")
print("link elements:")
print(links)
print("-------------------------")
print()
```

清单 4.38 以 `import` 语句开头，然后使用指定 URL 处的 HTML 网页内容初始化变量 `content`。在打印变量 `page` 中的文本之后，下一个代码块将网页中的 `<div>` 元素集合填充到变量 `divs` 中。类似地，接下来的两个代码块显示网页中的表格和链接元素。现在启动清单 4.38 中的代码，你将看到以下输出：

```
row_items:
------------------------
page before:
<!DOCTYPE html>
<html id="atomic" lang="en-US" class="atomic  l-out Pos-r https fp fp-default dt-default mini-uh-on uh-topbar-on ltr desktop Desktop bkt201">
<head>
    <meta http-equiv="X-UA-Compatible" content="IE=edge">

    <title>Yahoo | Mail, Weather, Search, Politics, News, Finance, Sports & Videos</title><meta http-equiv="x-dns-prefetch-control" content="on"><link rel="dns-prefetch" href="//s.yimg.com"><link rel="preconnect" href="//s.yimg.com"><link rel="dns-prefetch" href="//search.yahoo.com"><link rel="preconnect" href="//search.yahoo.com"><link rel="dns-prefetch" href="//11.at.atwola.com"><link rel="preconnect" href="//11.at.atwola.com"><link rel="dns-prefetch" href="//geo.yahoo.com"><link rel="preconnect" href="//geo.yahoo.com"><link rel="dns-prefetch" href="//video-api.yql.yahoo.com"><link rel="preconnect" href="//video-api.yql.yahoo.com">
// 为简洁起见，省略了详细内容
</div>
------------------------

------------------------
table elements:
None
------------------------

------------------------
link elements:
None
------------------------
```

关于 Beautiful Soup 的简短部分到此结束。以下网页包含文档和代码片段，向你展示如何使用 Beautiful Soup 的各种功能：

https://beautiful-soup-4.readthedocs.io/en/latest/

## 总结

本章以一些代码示例开始，向你展示了如何在 Pandas 中执行数据可视化，例如条形图、面积图和折线图。接下来，你看到了如何编写包含 MySQL 命令的 Python 代码。

然后，你了解了 XML 文档和 JSON 数据，以及如何在 Pandas DataFrame 中读取此类数据。

此外，你学习了如何结合 Python 和 SQLite 来执行与数据库相关的操作，例如在 sqlite3 数据库中创建一个表，然后将数据插入该表。此外，你还看到了如何从该表中选择数据并用这些数据填充 Pandas DataFrame。

最后，你了解了 Beautiful Soup，以及一些代码示例，这些示例向你展示了如何使用 Beautiful Soup 来解析 HTML 网页。

# 第 5 章

# MATPLOTLIB 与可视化

本章介绍数据可视化，以及一系列使用 Matplotlib 渲染图表和图形的基于 Python 的代码示例。此外，本章还包含结合了 Pandas 和 Matplotlib 的可视化代码示例。

本章的第一部分简要讨论了数据可视化，列出了一些数据可视化工具，以及各种类型的可视化（条形图、饼图等）。一些入门信息可以在网上找到：

https://medium.datadriveninvestor.com/dont-beat-the-bush-use-chatgpt-to-visualize-your-data-94cee442cc29

https://medium.datadriveninvestor.com/stop-wasting-times-to-learn-machine-learning-read-this-instead-5abfab230279

本章的第一部分包含对 Matplotlib 的简要介绍，随后是显示 Matplotlib 中可用颜色的代码示例。

本章的第二部分包含各种 Python 代码示例，用于渲染水平线、斜线和平行线。本节还包含一组代码示例，向你展示如何以多种方式渲染点网格。

本章的第三部分向你展示如何在 Matplotlib 中加载图像、显示棋盘格图案以及绘制三角函数。第四部分包含在 Matplotlib 中渲染图表和图形的示例，包括直方图、条形图、饼图和热力图。

最后一部分包含用于渲染 3D 图表、金融数据和来自 sqlite3 数据库数据的代码示例。

## 什么是数据可视化？

数据可视化是指以图形方式呈现数据，例如条形图、折线图和热力图。正如你可能知道的，大数据包含海量数据，它利用数据可视化工具来辅助做出更好的决策。

数据可视化是数据分析的一个关键方面，它提供了对底层模式和关系的直观理解。借助 Matplotlib 和 Seaborn 等工具，Python 已成为制作引人注目视觉效果的高效平台。一如既往，关键在于实践和探索。

数据的视觉呈现使观众能够快速掌握复杂的数据见解。Python 拥有丰富的可视化库生态系统，提供了以有意义的方式呈现数据的工具。本章重点介绍使用 Matplotlib 和 Seaborn 等库执行各种可视化任务。

Python 是一种通用且强大的编程语言，可用于从 Web 开发到数据分析的各种应用。在本章中，我们将探索使用 Python 解决常见编程任务的解决方案。每个任务都将有详细的解释和解决方案。

高级可视化技术提供了更深入的见解和更全面的数据叙述。像 Matplotlib 和 Seaborn 这样的工具使这些任务更容易实现。虽然这些视觉效果很强大，但必须确保清晰并避免误传。继续实验和完善你的可视化技能，以讲述更引人入胜的数据故事。

在数据可视化领域，从新手到专家的旅程标志着采用先进技术，这些技术可以从数据中提取和描绘更深入的见解。在本章中，我们将探讨其中一些高级可视化技术，并了解它们如何应用于各种数据场景。

有效的数据可视化是以直观的方式传达复杂的数据叙述。随着我们继续探索，本章将展开更多高级可视化技术，使我们能够以多种富有洞察力的方式呈现数据。

良好的数据可视化讲述一个有意义的故事，专注于可能包含许多数据点（即数十亿行数据）的数据集中的有用信息。数据可视化的另一个方面是其有效性：它在多大程度上传达了数据集中可能存在的趋势？

有许多开源数据可视化工具可用，其中一些列在这里（还有许多其他工具可用）：

- Matplotlib
- Seaborn
- Bokeh
- YellowBrick
- Tableau
- D3.js (JavaScript and SVG)

如果您尚未完成此操作，建议在您的计算机上安装以下 Python 库（使用 `pip3`），以便能够运行本章中的代码示例：

```
pip3 install matplotlib
pip3 install seaborn
pip3 install bokeh
```

## 数据可视化类型

条形图、折线图和饼图是呈现数据的常见方式，但还有许多其他类型，以下列出其中一些：

- 2D/3D 面积图
- 条形图
- 甘特图
- 热力图
- 直方图
- 极坐标面积图
- 散点图（2D 或 3D）
- 时间轴

接下来的几节中的 Python 代码示例将展示如何通过 Matplotlib 的基础 API 进行可视化。

## 什么是 MATPLOTLIB？

Matplotlib 是一个绘图库，支持 NumPy、SciPy 以及 wxPython 等工具包。Matplotlib 仅支持 Python 3 版本：对 Python 2 版本的支持已于 2020 年结束。Matplotlib 是一个基于 NumPy 数组构建的多平台库。

本章中与绘图相关的代码示例使用了 `pyplot`，这是 Matplotlib 的一个模块，提供了类似 MATLAB 的接口。以下是使用 `pyplot` 绘制基于欧拉常数 e 的负幂次平滑曲线的示例：

```
import matplotlib.pyplot as plt
import numpy as np

a = np.linspace(0, 10, 100)
b = np.exp(-a)
plt.plot(a, b)
plt.show()
```

请记住，绘制线段的代码示例假设您熟悉平面中（非垂直）直线的方程：y = m*x + b，其中 m 是斜率，b 是 y 轴截距。

此外，一些代码示例使用了 NumPy API，例如 `np.linspace()`、`np.array()`、`np.random.rand()` 和 `np.ones()`，这些将在第 3 章中讨论，因此您可以回顾一下这些 API。

## MATPLOTLIB 样式

清单 5.1 展示了 `mpl_styles.py` 的内容，该文件演示了如何在 Matplotlib 中绘制饼图。

### 清单 5.1：mpl_styles.py

```
import matplotlib.pyplot as plt

print("plt.style.available:")
styles = plt.style.available

for style in styles:
    print("style:",style)
```

清单 5.1 包含一个 `import` 语句，随后是变量 `styles`，它使用 Matplotlib 中可用的样式集进行初始化。清单 5.1 的最后部分包含一个循环，遍历 `styles` 变量中的值。运行清单 5.1 中的代码，您将看到以下输出：

```
plt.style.available:
style: Solarize_Light2
style: _classic_test_patch
style: bmh
style: classic
style: dark_background
style: fast
style: fivethirtyeight
style: ggplot
style: grayscale
style: seaborn
style: seaborn-bright
style: seaborn-colorblind
style: seaborn-dark
style: seaborn-dark-palette
style: seaborn-darkgrid
style: seaborn-deep
style: seaborn-muted
style: seaborn-notebook
style: seaborn-paper
style: seaborn-pastel
style: seaborn-poster
style: seaborn-talk
style: seaborn-ticks
style: seaborn-white
style: seaborn-whitegrid
style: tableau-colorblind10
```

## 显示属性值

清单 5.2 展示了 `mat_attrib_values.py` 的内容，该文件显示了 Matplotlib 中对象的属性值（子图将在本章后面讨论）。

### 清单 5.2：mat_attrib_values.py

```
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

print("=> attribute values:")
print(plt.getp(fig))
```

清单 5.2 包含一个 `import` 语句，随后是变量 `fig` 和 `ax`，它们通过调用 `plt` 类的 `subplots()` 方法进行初始化。下一段代码通过调用 `plt.getp()` 方法打印 `fig` 中的属性值。运行清单 5.2 中的代码，您将看到以下输出：

```
=> attribute values:
    agg_filter = None
    alpha = None
    animated = False
    axes = [<AxesSubplot:>]
    children = [<matplotlib.patches.Rectangle object at 0x11c34f0...]
    clip_box = None
    clip_on = True
    clip_path = None
    constrained_layout = False
    constrained_layout_pads = (0.04167, 0.04167, 0.02, 0.02)
    contains = None
    default_bbox_extra_artists = [<AxesSubplot:>, <matplotlib.spines.Spine object a...]
    dpi = 100.0
    edgecolor = (1.0, 1.0, 1.0, 1.0)
    facecolor = (1.0, 1.0, 1.0, 1.0)
    figheight = 4.8
    figure = None
    figwidth = 6.4
    frameon = True
    gid = None
    in_layout = True
    label = 
    path_effects = []
    picker = None
    rasterized = None
    size_inches = [6.4 4.8]
    sketch_params = None
    snap = None
    tight_layout = False
    transform = IdentityTransform()
    transformed_clip_path_and_affine = (None, None)
    url = None
    visible = True
    window_extent = TransformedBbox( Bbox(x0=0.0, y0=0.0, x1=6.4, ...
    zorder = 0
    None
```

## MATPLOTLIB 中的颜色值

清单 5.3 展示了 `mat_colors.py` 的内容，该文件显示了 Matplotlib 中可用的颜色。

### 清单 5.3：heatmap1.py

```
import matplotlib
import matplotlib.pyplot as plt

colors = plt.colormaps()

col_count=5
idx=0
for color in colors:
    if(color.endswith("_r") == False):
        print(color," ",end="")
        idx += 1
        if(idx % col_count == 0):
            print()
print()
print("=> color count:",idx)
```

清单 5.3 包含两个 `import` 语句，之后变量 `colors` 使用可用颜色列表进行初始化。清单 5.3 的下一部分包含一个循环，遍历 `colors` 变量，并打印每种颜色的值，前提是其名称中没有后缀“_r”。每打印五种颜色后，会打印一个新行。运行清单 5.3 中的代码，您将看到以下输出：

```
Accent  Blues  BrBG  BuGn  BuPu
CMRmap  Dark2  GnBu  Greens  Greys
OrRd  Oranges  PRGn  Paired  Pastel1
Pastel2  PiYG  PuBu  PuBuGn  PuOr
PuRd  Purples  RdBu  RdGy  RdPu
RdYlBu  RdYlGn  Reds  Set1  Set2
Set3  Spectral  Wistia  YlGn  YlGnBu
YlOrBr  YlOrRd  afmhot  autumn  binary
bone  brg  bwr  cividis  cool
coolwarm  copper  cubehelix  flag  gist_earth
gist_gray  gist_heat  gist_ncar  gist_rainbow  gist_stern
gist_yarg  gnuplot  gnuplot2  gray  hot
hsv  inferno  jet  magma  nipy_spectral
ocean  pink  plasma  prism  rainbow
seismic  spring  summer  tab10  tab20
tab20b  tab20c  terrain  turbo  twilight
twilight_shifted  viridis  winter
=> color count: 83
```

现在让我们继续下一节，其中包含一系列快速的基础代码示例，展示各种类型的线段。

## MATPLOTLIB 中的立方数

清单 5.4 展示了 `cubed_numbers.py` 的内容，该文件演示了如何使用 Matplotlib 绘制一组点。

### 清单 5.4：cubed_numbers.py

```
import matplotlib.pyplot as plt

plt.plot([1, 2, 3, 4], [1, 8, 27, 64])
plt.axis([0, 5, 0, 70])
plt.xlabel("Integers (1-4)")
plt.ylabel("Cubed Integers")
plt.show()
```

清单 5.4 绘制了一组整数值点，其 x 坐标在 1 到 4 之间（包含端点），y 坐标是相应 x 坐标的立方。该代码示例还为水平轴和垂直轴添加了标签。图 5.1 显示了清单 5.4 中的这些点。

![](img/a0bba788cd900454d2e0644d25863ac3_181_0.png)

**图 5.1** 立方数的图形

## MATPLOTLIB 中的水平线

清单 5.5 展示了 `hlines1.py` 的内容，该文件演示了如何使用 Matplotlib 绘制水平线。回顾一下，二维平面中非垂直直线的方程为 `y = m*x + b`，其中 `m` 是直线的斜率，`b` 是直线的 y 轴截距。

### 清单 5.5：hlines1.py

```
import numpy as np
import matplotlib.pyplot as plt

# top line
x1 = np.linspace(-5,5,num=200)
y1 = 4 + 0*x1

# middle line
x2 = np.linspace(-5,5,num=200)
y2 = 0 + 0*x2

# bottom line
x3 = np.linspace(-5,5,num=200)
y3 = -3 + 0*x3

plt.axis([-5, 5, -5, 5])
plt.plot(x1,y1)
plt.plot(x2,y2)
plt.plot(x3,y3)
plt.show()
```

清单 5.5 使用 `np.linspace()` API 为水平轴生成一个包含 200 个等间距数字的列表，所有数字都在 -5 和 5 之间。通过变量 `y1`、`y2` 和 `y3` 定义的三条线，分别使用变量 `x1`、`x2` 和 `x3` 来定义。

图 5.2 显示了三条水平线段，其方程包含在清单 5.5 中。

![](img/a0bba788cd900454d2e0644d25863ac3_182_0.png)

## MATPLOTLIB 中的斜线

清单 5.6 展示了 `diagonallines.py` 的内容，该文件演示了如何绘制斜线。

## 代码清单 5.6：diagonalines.py

```python
import matplotlib.pyplot as plt
import numpy as np

x1 = np.linspace(-5,5,num=200)
y1 = x1

x2 = np.linspace(-5,5,num=200)
y2 = -x2

plt.axis([-5, 5, -5, 5])
plt.plot(x1,y1)
plt.plot(x2,y2)
plt.show()
```

代码清单 5.6 使用你在代码清单 5.5 中看到的技术定义了两条线，不同之处在于这两条线定义了 y1 = x1 和 y2 = -x2，这会产生斜线而不是水平线。图 5.3 显示了两条斜线段，其方程在代码清单 5.6 中定义。

![](img/a0bba788cd900454d2e0644d25863ac3_183_0.png)

**图 5.3** 两条斜线段的图形

## MATPLOTLIB 中的平行斜线

如果欧几里得平面中的两条线具有相同的斜率，那么它们是平行的。代码清单 5.7 显示了 `parallellines1.py` 的内容，该文件演示了如何绘制平行的斜线。

## 代码清单 5.7：parallellines1.py

```python
import matplotlib.pyplot as plt
import numpy as np

# lower line
x1 = np.linspace(-5,5,num=200)
y1 = 2*x1

# upper line
x2 = np.linspace(-5,5,num=200)
y2 = 2*x2 + 3

# horizontal axis
x3 = np.linspace(-5,5,num=200)
y3 = 0*x3 + 0

# vertical axis
plt.axvline(x=0.0)

plt.axis([-5, 5, -10, 10])
plt.plot(x1,y1)
plt.plot(x2,y2)
plt.plot(x3,y3)
plt.show()
```

代码清单 5.7 使用你在代码清单 5.6 中看到的技术定义了三条线，其中两条线是斜的且平行，第三条线是水平的。运行代码清单 5.7 中的代码，你将看到图 5.4 中显示的结果。

![](img/a0bba788cd900454d2e0644d25863ac3_184_0.png)

**图 5.4** 两条斜平行线段的图形

## MATPLOTLIB 中的点网格

代码清单 5.8 显示了 `plotgrid.py` 的内容，该文件演示了如何绘制一个简单的网格。

### 代码清单 5.8：multi_lines.py

```python
import matplotlib.pyplot as plt

x_coord = [ 50, 300, 175, 50]
y_coord = [ 50, 50, 150, 50]
plt.plot(x_coord,y_coord)
plt.scatter(x_coord,y_coord)

for x,y in zip(x_coord,y_coord):
    plt.text(x,y,'Coord ({x},{y})'.format(x=x,y=y))

x_coord = [ 175, 300,  50, 175]
y_coord = [  50, 150, 150, 50]
plt.plot(x_coord,y_coord)
plt.scatter(x_coord,y_coord)

for x,y in zip(x_coord,y_coord):
    plt.text(x,y,'Coord ({x},{y})'.format(x=x,y=y))
plt.show()
```

代码清单 5.8 定义了 NumPy 变量 `points`，该变量定义了一个包含三行四列的二维点列表。Pyplot API `plot()` 使用 `points` 变量来显示一个网格状的图案。图 5.8 显示了一个点网格，如代码清单 5.8 中所定义。

![](img/a0bba788cd900454d2e0644d25863ac3_185_0.png)

## MATPLOTLIB 中的虚线网格

代码清单 5.9 显示了 `plotdottedgrid1.py` 的内容，该文件演示了如何绘制一个“虚线”网格图案。

## 代码清单 5.9：plotdottedgrid1.py

```python
import numpy as np
import pylab
from itertools import product
import matplotlib.pyplot as plt

fig = pylab.figure()
ax = fig.add_subplot(1,1,1)

ax.grid(which='major', axis='both', linestyle='--')

[line.set_zorder(3) for line in ax.lines]
fig.show() # to update

plt.gca().xaxis.grid(True)
plt.show()
```

代码清单 5.9 与代码清单 5.8 中的代码类似，因为两者都绘制了网格状的图案；然而，前者渲染了一个“虚线”网格图案，而后者通过为 linestyle 参数指定值 '--' 来渲染一个“虚线”网格图案。

代码清单 5.9 的下一部分调用了 `set_zorder()` 方法，该方法控制哪些项目显示在其他项目之上，例如点显示在线条之上，反之亦然。代码清单 5.9 的最后部分调用了 `gca().xaxis.grid(True)` 链式方法来显示垂直网格线。

你也可以使用 `plt.style` 指令为图形指定样式。以下代码片段指定了 Matplotlib 的经典样式：

```python
plt.style.use('classic')
```

图 5.6 显示了基于代码清单 5.9 中代码的“虚线”网格图案。

![](img/a0bba788cd900454d2e0644d25863ac3_186_0.png)

**图 5.6** 使用代码清单 5.9 中的代码生成的“虚线”网格图案

## MATPLOTLIB 中的两条线和图例

代码清单 5.10 显示了 `plotgrid2.py` 的内容，该文件演示了如何显示一个彩色网格。

### 代码清单 5.10：two_lines_legend.py

```python
import matplotlib.pyplot as plt

# FIRST PLOT:
vals_x = [91,93,95,96,97,98,99,99,104,115]
vals_y = [1500,2000,3000,2500,1200,1500,2900,3200,5200,6500]
plt.plot(vals_x, vals_y) # alternate style
#plt.plot(vals_x, vals_y, label='First List')

# SECOND PLOT:
vals_x2 = [91,93,95,96,97,98,99,99,104,115]
vals_y2 = [1005,1006,1007,1008,1009,2031,3100,2033,3034,4035]
plt.plot(vals_x2, vals_y2)
#plt.plot(vals_x2, vals_y2, label='Second List') # alternate style

# generate line plot:
plt.plot(vals_x, vals_y)
plt.title("Random Pairs of Numbers")
plt.xlabel("Random X Values")
plt.ylabel("Random Y Values")
plt.legend(['First List','Second List'])
#plt.legend() # alternate style
plt.show()
```

代码清单 5.10 定义了 NumPy 变量 `data`，该变量定义了一个包含十行十列的二维点集。Pyplot API `plot()` 使用 `data` 变量来显示两条线图，如图 5.7 所示。

![](img/a0bba788cd900454d2e0644d25863ac3_187_0.png)

**图 5.7** 一对线段

## MATPLOTLIB 中的图像加载

代码清单 5.11 显示了 `load_images2.py` 的内容，该文件演示了如何显示图像。

### 代码清单 5.11：load_images2.py

```python
from sklearn.datasets import load_digits
from matplotlib import pyplot as plt

digits = load_digits()

#set interpolation='none'

fig = plt.figure(figsize=(3, 3))
plt.imshow(digits['images'][66], cmap="gray",
interpolation='none')
plt.show()
```

代码清单 5.11 以两个 `import` 语句开始，然后使用 `digits` 数据集的内容初始化 `digits` 变量。代码清单 5.11 的下一部分显示了 `digits` 数据集中其中一张图像的内容。运行代码清单 5.11 中的代码，你将看到图 5.8 中的图像。

![](img/a0bba788cd900454d2e0644d25863ac3_188_0.png)

**图 5.8** 在 Matplotlib 中加载图像

## MATPLOTLIB 中的棋盘格

代码清单 5.12 显示了 `checkerboard1.py` 的内容，该文件演示了如何显示一个棋盘格。

### 代码清单 5.12：`checkerboard1.py`

```python
import matplotlib.pyplot as plt
from matplotlib import colors
import numpy as np

data = np.random.rand(10, 10) * 20

# create discrete colormap
cmap = colors.ListedColormap(['red', 'blue'])
bounds = [0,10,20]
norm = colors.BoundaryNorm(bounds, cmap.N)

fig, ax = plt.subplots()
ax.imshow(data, cmap=cmap, norm=norm)

# draw gridlines
ax.grid(which='major', axis='both', linestyle='-',
        color='k', linewidth=2)
ax.set_xticks(np.arange(-.5, 10, 1));
ax.set_yticks(np.arange(-.5, 10, 1));

plt.show()
```

代码清单 5.12 定义了 NumPy 变量 `data`，该变量定义了一个包含十行十列的二维点集。Pyplot API `plot()` 使用 `data` 变量来显示一个彩色的网格状图案。图 5.9 显示了一个彩色网格，其方程包含在代码清单 5.12 中。

![](img/a0bba788cd900454d2e0644d25863ac3_189_0.png)

**图 5.9** 由 Matplotlib 生成的棋盘格

## MATPLOTLIB 中的随机数据点

代码清单 5.13 显示了 `lin_reg_plot.py` 的内容，该文件演示了如何绘制随机点的图形。

### 代码清单 5.13：lin_plot_reg.py

```python
import numpy as np
import matplotlib.pyplot as plt

trX = np.linspace(-1, 1, 101) # Linear space of 101 and [-1,1]

#Create the y function based on the x axis
trY = 2*trX + np.random.randn(*trX.shape)*0.4+0.2

#create figure and scatter plot of the random points
plt.figure()
plt.scatter(trX,trY)

# Draw one line with the line function
plt.plot(trX, .2 + 2 * trX)
plt.show()
```

代码清单 5.13 定义了 NumPy 变量 `trX`，该变量包含 101 个介于 -1 和 1（包含）之间的等间距数字。变量 `trY` 分两部分定义：第一部分是 `2*trX`，第二部分是一个随机值，该值部分基于一维数组 `trX` 的长度。变量 `trY` 是这两个“部分”的总和，这创建了一条“模糊”的线段。

代码清单 5.13 的下一部分基于 `trX` 和 `trY` 中的值创建了一个散点图，随后是 Pyplot API `plot()`，它渲染了一条线段。图 5.10 显示了基于代码清单 5.13 中代码的一组随机点。

![](img/a0bba788cd900454d2e0644d25863ac3_190_0.png)

**图 5.10** 基于代码清单 5.13 中代码的一组随机点

## MATPLOTLIB 中的一组线段

代码清单 5.14 显示了 `line_segments.py` 的内容，该文件演示了如何在 Matplotlib 中绘制一组相连的线段。

### 代码清单 5.14：line_segments.py

```python
import numpy as np
import matplotlib.pyplot as plt

x = [7,11,13,15,17,19,23,29,31,37]

plt.plot(x) # OR: plt.plot(x, 'ro-') or bo
plt.ylabel('Height')
plt.xlabel('Weight')
plt.show()
```

代码清单 5.14 定义了数组 `x`，该数组包含一组硬编码的值。Pyplot API `plot()` 使用变量 `x` 来显示一组相连的线段。图 5.11 显示了运行代码清单 5.14 中代码的结果。

![](img/a0bba788cd900454d2e0644d25863ac3_191_0.png)

图 5.11 一组相连的线段

## 在 MATPLOTLIB 中绘制多条线

清单 5.15 展示了 `plt_array2.py` 的内容，它说明了在 Matplotlib 中绘制多条线是多么容易。

**清单 5.15：plt_array2.py**

```
import matplotlib.pyplot as plt

x = [7,11,13,15,17,19,23,29,31,37]
data = [[8, 4, 1], [5, 3, 3], [6, 0, 2], [1, 7, 9]]
plt.plot(data, 'd-')
plt.show()
```

清单 5.15 定义了数组 `data`，其中包含一组硬编码的值。Pyplot API `plot()` 使用变量 `data` 来显示一条线段。图 5.12 基于清单 5.15 中的代码显示了多条线。

![](img/a0bba788cd900454d2e0644d25863ac3_191_1.png)

图 5.12 Matplotlib 中的多条线

## MATPLOTLIB 中的三角函数

你可以像使用 Matplotlib 渲染“常规”图形一样轻松地显示三角函数的图形。清单 5.16 展示了 `sincos.py` 的内容，它说明了如何在 Matplotlib 中绘制正弦函数和余弦函数。

**清单 5.16：sincos.py**

```
import numpy as np
import math

x = np.linspace(0, 2*math.pi, 101)
s = np.sin(x)
c = np.cos(x)

import matplotlib.pyplot as plt
plt.plot(s)
plt.plot(c)
plt.show()
```

清单 5.16 使用 NumPy API `linspace()`、`sin()` 和 `cos()` 分别定义了 NumPy 变量 x、s 和 c。接下来，Pyplot API `plot()` 使用这些变量来显示正弦函数和余弦函数。图 5.13 基于清单 5.16 中的代码显示了两个三角函数的图形。

![](img/a0bba788cd900454d2e0644d25863ac3_192_0.png)

**图 5.13** 正弦和余弦三角函数

现在让我们来看一个由离散数据点组成的简单数据集，这是下一节的主题。

## MATPLOTLIB 中的直方图

清单 5.17 展示了 `histogram1.py` 的内容，它说明了如何使用 Matplotlib 绘制直方图。

**清单 5.17：histogram1.py**

```
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5, 6, 7, 4]

plt.hist(x, bins = [1, 2, 3, 4, 5, 6, 7])
plt.title("Histogram")
plt.legend(["bar"])
plt.show()
```

清单 5.17 很直接：变量 x 被初始化为一组数字，随后是一段基于变量 x 中的数据渲染直方图的代码。运行清单 5.17 中的代码，你将看到图 5.14 所示的直方图。

![](img/a0bba788cd900454d2e0644d25863ac3_193_0.png)

图 5.14 基于随机值的直方图

## 基于 SQLITE3 表中数据的直方图

清单 5.18 展示了 `rainfall_hist2.py` 的内容，它向你展示了如何定义一个简单的 SQL 查询，以基于 rainfall 表中的数据创建直方图。

**清单 5.18：rainfall_hist3.py**

```
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt

sql = """
    SELECT
    cast(centimeters/5.00 as int)*5 as cent_floor,
    count(*) as count
FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

print("=> Histogram of Rainfall:")
print(df)

#df.hist(column='count', bins=7, grid=False, rwidth=1.0,
#        color='red')
df.hist(column='count', bins=14, grid=False, rwidth=.8,
        color='red')
plt.show()
```

清单 5.18 以几个 `import` 语句开始，然后用一条从 `rainfall` 表中选择数据的 SQL 语句初始化变量 `sql`。清单 5.18 的下一部分初始化变量 `con` 以访问 `mytools.db` 数据库，然后用执行变量 `sql` 中包含的 SQL 语句的结果填充 Pandas 数据框 `df`。现在运行清单 5.18 中的代码，你将看到以下输出：

```
=> Histogram of Rainfall:
   bucket_floor   bucket_name  count
0             0  FROM 0 TO 10     27
1            10  FROM 10 TO 20    14
2            20  FROM 20 TO 30     9
3            30  FROM 30 TO 40     9
4            40  FROM 40 TO 50     3
5            50  FROM 50 TO 60     2
6            60  FROM 60 TO 70     1
```

图 5.15 所示的直方图就是根据这些数据创建的。

![](img/a0bba788cd900454d2e0644d25863ac3_194_0.png)

**图 5.15** 基于降雨数据的直方图

## 在 MATPLOTLIB 中绘制条形图

清单 5.19 展示了 `barchart1.py` 的内容，它说明了如何在 Matplotlib 中绘制条形图。

**清单 5.19：barchart1.py**

```
import matplotlib.pyplot as plt

x = [3, 1, 3, 12, 2, 4, 4]
y = [3, 2, 1, 4, 5, 6, 7]

plt.bar(x, y)

plt.title("Bar Chart")
plt.legend(["bar"])
plt.show()
```

清单 5.19 包含一个 `import` 语句，随后是初始化为数字列表的变量 `x` 和 `y`。接下来，通过调用 `plt` 类的 `bar()` 方法生成条形图。最后的代码块为条形图设置标题和图例，然后显示条形图。运行清单 5.19 中的代码，你将看到图 5.16 所示的饼图。

![](img/a0bba788cd900454d2e0644d25863ac3_195_0.png)

**图 5.16** 使用 Matplotlib 绘制的条形图

清单 5.20 展示了 `barchart2.py` 的内容，它说明了如何在 Matplotlib 中绘制条形图。

**清单 5.20：barchart2.py**

```
import matplotlib.pyplot as plt

plt.bar([0.25,1.25,2.25,3.25,4.25],
        [50,40,70,80,20],
        label="GDP1",width=.5)
plt.bar([.75,1.75,2.75,3.75,4.75],
        [80,20,20,50,60],
        label="GDP2", color='r',width=.5)

plt.legend()
plt.xlabel('Months')
plt.ylabel('GDP (Billion Euros)')
plt.title('Bar Chart Comparison')
```

清单 5.20 包含一个 `import` 语句，随后是两个并排显示的条形图的定义。请注意，每个条形图的定义都涉及指定 `x` 和 `y`（即使它们没有明确包含），然后是 `label` 和 `width` 参数的值。最后的代码块为水平轴和垂直轴设置图例和标签。运行清单 5.20 中的代码，你将看到图 5.17 所示的条形图。

![](img/a0bba788cd900454d2e0644d25863ac3_196_0.png)

**图 5.17** 由清单 5.20 中的代码生成的两个条形图

## 在 MATPLOTLIB 中绘制饼图

清单 5.21 展示了 `piechart1.py` 的内容，它说明了如何在 Matplotlib 中绘制饼图。

**清单 5.21：piechart1.py**

```
import numpy as np

# data to display on plots
x = [1, 2, 3, 4]

# explode the first wedge:
e = (0.1, 0, 0, 0)
plt.pie(x, explode = e)
plt.title("Pie chart")
plt.show()
```

清单 5.21 包含一个 `import` 语句，随后是初始化为数字列表的变量 `x` 和 `e`。`x` 的值用于计算饼图每个“扇区”的相对大小，而变量 `e` 的值表示第一个饼图扇区被稍微“分离”（由 `e` 中的值 0.1 表示）。运行清单 5.21 中的代码，你将看到图 5.18 所示的饼图。

![](img/a0bba788cd900454d2e0644d25863ac3_197_0.png)

**图 5.18** 由清单 5.21 中的代码生成的饼图

## MATPLOTLIB 中的热力图

清单 5.22 展示了 `heatmap1.py` 的内容，它说明了如何在 Matplotlib 中渲染热力图。

**清单 5.22：heatmap1.py**

```
import numpy as np

data = np.random.random((16, 16))
plt.imshow(data, cmap='tab20_r', interpolation='nearest')
plt.show()
```

清单 5.22 包含一个 `import` 语句，随后是初始化为 16x16 随机值矩阵的变量 `data`。下一个代码片段渲染热力图，最后的代码片段显示热力图。运行清单 5.22 中的代码，你将看到图 5.19 所示的图像。

![](img/a0bba788cd900454d2e0644d25863ac3_198_0.png)

图 5.19 由清单 5.22 中的代码生成的热力图

## 将绘图保存为 PNG 文件

清单 5.23 展示了 `matplot2png.py` 的内容，它向你展示了如何将图形图像保存为 PNG 文件。

**清单 5.23：matplot2png.py**

```
import matplotlib.pyplot as plt
import numpy as np

outfile="graph1.png"

plt.figure()
plt.plot(range(6))

fig, ax = plt.subplots()

ax.plot([2, 3, 4, 5, 5, 6, 6],
        [5, 7, 1, 3, 4, 6, 8])

ax.plot([1, 2, 3, 4, 5],
        [2, 3, 4, 5, 6])

x = np.linspace(0, 12, 100)
plt.plot(np.sin(x))
plt.plot(np.linspace(-4,4,50))

plt.savefig(outfile, dpi=300)
```

清单 5.23 包含 `import` 语句，随后是变量 `outfile`，它被初始化为将保存到文件系统的 PNG 文件名。PNG 文件的内容包括一个正弦波和一组线段。运行清单 5.23 中的代码，你将看到图 5.20 所示的图像。

## 使用 SWEETVIZ

SweetViz 是一个开源 Python 模块，只需五行 Python 代码，就能生成以 HTML 网页形式呈现的、极其详细的可视化图表。

作为简单示例，清单 5.24 展示了 `sweetviz1.py` 的内容，该脚本为 Scikit-learn 中的 `Iris` 数据集生成了各方面的可视化分析。

### 清单 5.24：sweetviz1.py

```python
import sweetviz as sv
import seaborn as sns

df = sns.load_dataset('iris')
report = sv.analyze(df)
report.show_html()
```

清单 5.24 以两条 `import` 语句开头，随后使用 `Iris` 数据集的内容初始化变量 `df`。接下来的代码片段将变量 `report` 初始化为调用 SweetViz 中 `analyze()` 方法的结果，最后是一段生成包含分析结果的 HTML 网页的代码。

## 使用 SKIMPY

Skimpy 是一个开源 Python 模块，可以直接从命令行生成数据集分析：无需编写 Python 代码。使用以下命令安装 Skimpy：

```bash
pip3 install skimpy
```

启动以下命令来分析 Titanic 数据集（或你选择的其他数据集），并将输出重定向到一个文本文件（后者是可选的）：

```bash
skimpy titanic.csv >titanic_out.txt
```

## MATPLOTLIB 中的 3D 图表

清单 5.25 展示了 `matplot_3d.py` 的内容，该脚本演示了如何在 Matplotlib 中渲染 3D 图形。

### 清单 5.25：`matplot_3d.py`

```python
import matplotlib.pyplot as plt
import numpy as np

zline = np.linspace(0,40,1000)
xline = 2*np.sin(2*zline)
yline = 3*np.cos(3*zline)

ax = plt.axes(projection="3d")
ax.plot3D(xline,yline,zline, 'red', linewidth=4)
plt.show()
```

清单 5.25 包含 `import` 语句，随后是通过 NumPy 的 `linspace()`、`sin()` 和 `cos()` 方法分别初始化的变量 `zline`、`xline` 和 `yline`。清单 5.25 的下一部分初始化变量 `ax` 以显示 3D 图形，该图形由最后的代码片段渲染。运行清单 5.25 中的代码，你将看到图 5.23 所示的图像。

## 使用 MPLFINANCE 绘制金融数据

本节包含一个基于 Python 的代码示例，向你展示如何绘制给定股票的金融数据。首先，确保你已安装必要的 Python 库，如下所示：

```bash
pip3 install mplfinance
```

清单 5.26 展示了 `financial_mpl.py` 的内容，该脚本演示了如何在 Matplotlib 中绘制金融数据。

### 清单 5.26：financial_mpl.py

```python
#optional:
import sys
sys.path.append('/usr/local/lib/python3.9/site-packages')

import matplotlib.pyplot as plt
import pandas as pd

csvfile="aapl.csv"
daily = pd.read_csv(csvfile,index_col=0,parse_dates=True)
daily.index.name = 'Date'

print("daily.head():")
print(daily.head())
print()

print("daily.tail():")
print(daily.tail())

import mplfinance as mpf
mpf.plot(daily)

#Plot types: ohlc, candle, line, renko, and pnf
```

清单 5.26 包含 `import` 语句，随后是包含 2017 和 2018 年 AAPL 数据的变量 `csvfile`。接下来，变量 `daily` 使用 `aapl.csv` 的内容初始化，随后是一段打印 `aapl.csv` 中前 5 行和最后 5 行数据的代码块。
最后的代码片段调用 `mpf` 类（从 `mplfinance` 导入）的 `plot()` 方法来渲染图表。运行清单 5.26 中的代码，你将看到以下输出：

```
daily.head():
            Open        High  ...    Adj Close    Volume
Date                ...                 
2017-01-03  115.800003  116.330002  ...  114.311760  28781900
2017-01-04  115.849998  116.510002  ...  114.183815  21118100
2017-01-05  115.919998  116.860001  ...  114.764473  22193600
2017-01-06  116.779999  118.160004  ...  116.043915  31751900
2017-01-09  117.949997  119.430000  ...  117.106812  33561900

[5 rows x 6 columns]
```

```
daily.tail():

            Open        High  ...    Adj Close    Volume
Date
2018-01-12  176.179993  177.360001  ...  177.089996  25418100
2018-01-16  177.899994  179.389999  ...  176.190002  29565900
2018-01-17  176.149994  179.250000  ...  179.100006  34386800
2018-01-18  179.369995  180.100006  ...  179.259995  31193400
2018-01-19  178.610001  179.580002  ...  178.460007  31269600

[5 rows x 6 columns]
```

图 5.24 展示了基于清单 5.26 中代码的金融数据图表。

## 使用 SQLITE3 数据绘制图表和图形

清单 5.27 展示了 `rainfall_multiple.py` 的内容，该脚本向你展示如何从 sqlite3 数据库中提取的数据生成多种图表和图形。

### 清单 5.27：rainfall_multiple.py

```python
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt

sql = """
    SELECT
    cast(centimeters/5.00 as int)*5 as cent_floor,
    count(*) as count
FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

#############################################
# generate 7 types of charts/graphs
# and save them as PNG or TIFF files
#############################################
df.hist(column='count', bins=14, grid=False, rwidth=.8,
        color='red')
plt.savefig("rainfall_histogram.tiff")

df.plot.pie(y='count',figsize=(8,6))
plt.savefig("rainfall_pie.png")

df.plot.line(y='count',figsize=(8,6))
plt.savefig("rainfall_line.png")

df.plot.scatter(y='count',x='cent_floor',figsize=(8,6))
plt.savefig("rainfall_scatter.png")

df.plot.box(figsize=(8,6))
plt.savefig("rainfall_box.png")

df.plot.hexbin(x='count', y='cent_floor',gridsize=30,
               figsize=(8,6))
plt.savefig("rainfall_hexbin.png")
df["cent_floor"].plot.kde()
plt.savefig("rainfall_kde.png")

df["count"].hist()
df.plot.line(x='count', y='cent_floor', figsize=(8,6))
df.plot.scatter(x='count', y='cent_floor', figsize=(8,6))
df.plot.box(figsize=(8,6))
df.plot.hexbin(x='count', y='cent_floor',gridsize=30,
               figsize=(8,6))
df.plot.pie(y='cost', figsize=(8, 6))
df["cent_floor"].plot.kde()
```

清单 5.27 包含几条 `import` 语句，然后使用一条从 `rainfall` 表中选择数据的 SQL 语句初始化变量 `sql`。清单 5.27 的下一部分初始化变量 `con` 以访问 `mytools.db` 数据库，然后使用执行变量 `sql` 中包含的 SQL 语句的结果填充 Pandas 数据框 `df`。

清单 5.27 的下一部分包含用于渲染各种类型图表和图形（直方图、饼图、折线图、散点图、箱线图、六边形分箱图和核密度估计图）的代码片段对。运行清单 5.27 中的代码，你将看到以下输出：

```
=> 降雨量直方图：
    cent_floor  count
```

| cent_floor | count |
| :--- | :--- |
| 0 | 14 |
| 5 | 13 |
| 10 | 4 |
| 15 | 10 |
| 20 | 3 |
| 25 | 6 |
| 30 | 3 |
| 35 | 6 |
| 40 | 2 |
| 45 | 1 |
| 50 | 1 |
| 55 | 1 |
| 60 | 1 |

除了上述输出，你还会在运行清单 5.27 代码的同一目录中看到以下文件：

```
rainfall_histogram.tiff
rainfall_pie.png
rainfall_line.png
rainfall_scatter.png
rainfall_box.png
rainfall_hexbin.png
rainfall_kde.png
```

## 总结

本章首先对 Matplotlib 进行了非常简短的介绍，并附有展示 Matplotlib 中可用颜色的代码示例。
然后你学习了如何渲染水平线、斜线、平行线和点阵网格。此外，你还学习了如何加载图像、显示棋盘格图案以及绘制三角函数。你还看到了如何渲染直方图、条形图、饼图和热力图。
接下来，你看到了如何创建 3D 图形，以及如何渲染金融数据和使用 sqlite3 数据库中的数据绘制图表。

# 第六章

# 使用 SEABORN 进行数据可视化

本章介绍几种数据可视化工具，包括 Seaborn、Bokeh 和 YellowBrick。本章还包含对 Scikit-learn（通常导入为 sklearn）的简要介绍。

本章第一部分将向你介绍用于数据可视化的 Seaborn，它是 Matplotlib 之上的一个封装层。虽然 Seaborn 并不具备 Matplotlib 的所有功能，但它提供了一套更简单的 API 来渲染图表和图形。

本章第二部分包含对 Bokeh 的简短介绍，以及一个代码示例，展示如何在 Bokeh 中相对轻松地创建更具艺术感的图形效果。

本章第三部分将向你介绍 Scikit-learn，这是一个功能非常强大的 Python 库，支持多种机器学习算法，同时也支持可视化。如果你是机器学习新手，请不要担心：本节不需要机器学习背景知识就能理解 Python 代码示例。

## 使用 SEABORN

Seaborn 是一个用于数据可视化的 Python 库，它也提供了对 Matplotlib 的高级接口。Seaborn 比 Matplotlib 更易于使用，并且实际上扩展了 Matplotlib，但请记住，Seaborn 的功能不如 Matplotlib 强大。

Seaborn 解决了 Matplotlib 的两个挑战。第一个涉及 Matplotlib 的默认参数。Seaborn 使用不同的参数，这比 Matplotlib 的默认渲染提供了更大的灵活性。Seaborn 解决了 Matplotlib 默认值在颜色、上下轴刻度线和样式（以及其他方面）等方面的限制。

此外，Seaborn 使得绘制整个数据框（有点像 Pandas）比在 Matplotlib 中更容易。然而，由于 Seaborn 扩展了 Matplotlib，了解后者是有益的，并且会简化你的学习曲线。

### SEABORN 的特性

Seaborn 提供了一套很好的特性和有用的方法来控制数据的显示，其中一些列在这里：

- 调整 Seaborn 图表的缩放
- 设置绘图样式
- 设置图形尺寸
- 旋转标签文本
- 设置 xlim 或 ylim
- 设置对数刻度
- 添加标题

一些有用的 Seaborn 方法列在这里：

- plt.xlabel()
- plt.ylabel()
- plt.annotate()
- plt.legend()
- plt.ylim()
- plt.savefig()

Seaborn 支持各种内置数据集，就像 NumPy 和 Pandas 一样，包括鸢尾花数据集和泰坦尼克号数据集，你都将在后续章节中看到。作为起点，下一节包含显示 Seaborn 中所有可用内置数据集的代码。

## SEABORN 数据集名称

清单 6.1 显示了 `dataset_names.py` 的内容，该文件显示了 Seaborn 的内置数据集，我们将在后续章节中使用其中一个来在 Seaborn 中渲染热力图。

清单 6.1：dataset_names.py

```python
import seaborn as sns

names = sns.get_dataset_names()
for name in names:
    print("name:",name)
```

清单 6.1 包含一个 `import` 语句，然后是用 Seaborn 内置数据集名称集合初始化的变量 `names`。下一部分包含一个循环，遍历变量 `names` 中的数据集名称并显示它们的值。运行清单 6.1 中的代码，你将看到以下输出：

```
name: anagrams
name: anscombe
name: attention
name: brain_networks
name: car_crashes
name: diamonds
name: dots
name: exercise
name: flights
name: fmri
name: gammas
name: geyser
name: iris
name: mpg
name: penguins
name: planets
name: taxis
name: tips
name: titanic
```

下一节中的三行代码示例将向你展示如何显示内置 "tips" 数据集中的行。

## SEABORN 内置数据集

清单 6.2 显示了 `seaborn_tips.py` 的内容，该文件演示了如何将 `tips` 数据集读入数据框并显示数据集的前五行。

清单 6.2：seaborn_tips.py

```python
import seaborn as sns

df = sns.load_dataset("tips")
print(df.head())
```

清单 6.2 非常简单：导入 `seaborn` 后，变量 `df` 用内置数据集 `tips` 中的数据初始化，`print()` 语句显示 `df` 的前五行。请注意，`load_dataset()` API 会搜索在线或内置数据集。清单 6.2 的输出如下：

| total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 |
| 1 | 10.34 | 1.66 | Male | No | Sun | Dinner | 3 |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 |
| 3 | 23.68 | 3.31 | Male | No | Sun | Dinner | 2 |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 |

## SEABORN 中的鸢尾花数据集

清单 6.3 显示了 `seaborn_iris.py` 的内容，该文件演示了如何绘制鸢尾花数据集。

清单 6.3：seaborn_iris.py

```python
import seaborn as sns
import matplotlib.pyplot as plt

# Load iris data
iris = sns.load_dataset("iris")

# Construct iris plot
sns.swarmplot(x="species", y="petal_length", data=iris)

# Show plot
plt.show()
```

清单 6.3 导入了 Seaborn 和 matplotlib.pyplot，然后用内置鸢尾花数据集的内容初始化变量 iris。接下来，`swarmplot()` API 显示一个图表，其水平轴标记为 species，垂直轴标记为 petal_length，显示的点来自鸢尾花数据集。

图 6.1 根据清单 6.3 中的代码显示了鸢尾花数据集中的图像。

![图 6.1](img/a0bba788cd900454d2e0644d25863ac3_210_0.png)

图 6.1 鸢尾花数据集。

## SEABORN 中的泰坦尼克号数据集

清单 6.4 显示了 `seaborn_titanic_plot.py` 的内容，该文件演示了如何绘制 `Titanic` 数据集。

清单 6.4：seaborn_titanic_plot.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

titanic = sns.load_dataset("titanic")
g = sns.factorplot("class", "survived", "sex",
    data=titanic, kind="bar", palette="muted", legend=False)

plt.show()
```

清单 6.4 包含与清单 6.3 相同的 `import` 语句，然后用内置 `Titanic` 数据集的内容初始化变量 `titanic`。接下来，`factorplot()` API 显示一个图表，其数据集属性在 API 调用中列出。图 6.2 根据清单 6.4 中的代码显示了 `Titanic` 数据集中数据的图表。

![图 6.2](img/a0bba788cd900454d2e0644d25863ac3_211_0.png)

图 6.2 泰坦尼克号数据集的直方图。

## 从 SEABORN 中的泰坦尼克号数据集提取数据 (1)

清单 6.5 显示了 `seaborn_titanic.py` 的内容，该文件演示了如何从 `Titanic` 数据集中提取数据子集。

清单 6.5：seaborn_titanic.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

titanic = sns.load_dataset("titanic")
print("titanic info:")
titanic.info()

print("first five rows of titanic:")
print(titanic.head())

print("first four ages:")
print(titanic.loc[0:3,'age'])

print("fifth passenger:")
print(titanic.iloc[4])

#print("first five ages:")
#print(titanic['age'].head())

#print("first five ages and gender:")
#print(titanic[['age','sex']].head())

#print("descending ages:")
#print(titanic.sort_values('age', ascending = False).head())

#print("older than 50:")
#print(titanic[titanic['age'] > 50])

#print("embarked (unique):")
#print(titanic['embarked'].unique())

#print("survivor counts:")
#print(titanic['survived'].value_counts())

#print("counts per class:")
#print(titanic['pclass'].value_counts())

#print("max/min/mean/median ages:")
#print(titanic['age'].max())
#print(titanic['age'].min())
#print(titanic['age'].mean())
#print(titanic['age'].median())
```

清单 6.5 包含与清单 6.4 相同的 `import` 语句，然后用内置 `Titanic` 数据集的内容初始化变量 `titanic`。清单 6.5 的下一部分显示了 `Titanic` 数据集的各个方面，例如其结构、前五行、前四个年龄以及第五位乘客的详细信息。

如你所见，有一大块“注释掉”的代码，你可以取消注释以查看相关的输出，例如年龄、性别、50 岁以上的人、唯一行等等。清单 6.5 的输出如下：

## 在SEABORN中从泰坦尼克数据集中提取数据（2）

清单6.6展示了`seaborn_titanic2.py`的内容，该文件演示了如何从泰坦尼克数据集中提取数据子集。

### 清单6.6：seaborn_titanic2.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

titanic = sns.load_dataset("titanic")

# 返回一个标量值
# titanic.ix[4, 'age']
print("age:",titanic.at[4, 'age'])

# 返回一个名为'age'的Series，包含与索引标签4和5关联的年龄值
# titanic.ix[[4, 5], 'age']
print("series:",titanic.loc[[4, 5], 'age'])

# 返回一个名为'4'的Series，包含与该行关联的年龄和票价值
# titanic.ix[4, ['age', 'fare']]
print("series:",titanic.loc[4, ['age', 'fare']])

# 返回一个包含第4行和第5行，以及'age'和'fare'列的DataFrame
# titanic.ix[[4, 5], ['age', 'fare']]
print("data frame:",titanic.loc[[4, 5], ['age', 'fare']])

query = titanic[
    (titanic.sex == 'female')
    & (titanic['class'].isin(['First', 'Third']))
    & (titanic.age > 30)
    & (titanic.survived == 0)
]
print("query:",query)
```

清单6.6包含与清单6.5相同的`import`语句，然后使用内置`Titanic`数据集的内容初始化变量`titanic`。接下来的代码片段显示了数据集中索引为4的乘客的年龄（等于35）。

以下代码片段显示了数据集中索引值为4和5的乘客的年龄：

```python
print("series:",titanic.loc[[4, 5], 'age'])
```

下一个片段显示了数据集中索引为4的乘客的年龄和票价，随后另一个代码片段显示了数据集中索引为4和5的乘客的年龄和票价。

清单6.6的最后一部分是最有趣的部分：它定义了一个变量`query`，如下所示：

```python
query = titanic[
    (titanic.sex == 'female')
    & (titanic['class'].isin(['First', 'Third']))
    & (titanic.age > 30)
    & (titanic.survived == 0)
]
```

前面的代码块将检索出那些在一等舱或三等舱、年龄超过30岁且在事故中未能幸存的女性乘客。清单6.6的完整输出如下：

```
age: 35.0
series: 4    35.0
5    NaN
Name: age, dtype: float64
series: age    35
fare    8.05
Name: 4, dtype: object
data frame:    age    fare
4  35.0  8.0500
5  NaN  8.4583
query:    survived pclass    sex    age sibsp parch    fare embarked
class \n18    0    3    female    31.0    1    0    18.0000    S    Third
40    0    3    female    40.0    1    0    9.4750    S    Third
132    0    3    female    47.0    1    0    14.5000    S    Third
167    0    3    female    45.0    1    4    27.9000    S    Third
177    0    1    female    50.0    0    0    28.7125    C    First
254    0    3    female    41.0    0    2    20.2125    S    Third
276    0    3    female    45.0    0    0    7.7500    S    Third
362    0    3    female    45.0    0    1    14.4542    C    Third
396    0    3    female    31.0    0    0    7.8542    S    Third
503    0    3    female    37.0    0    0    9.5875    S    Third
610    0    3    female    39.0    1    5    31.2750    S    Third
638    0    3    female    41.0    0    5    39.6875    S    Third
657    0    3    female    32.0    1    1    15.5000    Q    Third
678    0    3    female    43.0    1    6    46.9000    S    Third
736    0    3    female    48.0    1    3    34.3750    S    Third
767    0    3    female    30.5    0    0    7.7500    Q    Third
885    0    3    female    39.0    0    5    29.1250    Q    Third
```

## 在SEABORN中可视化PANDAS数据集

清单6.7展示了`pandas_seaborn.py`的内容，该文件演示了如何在Seaborn中显示Pandas数据集。

### 清单6.7：pandas_seaborn.py

```python
import pandas as pd
import random
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.DataFrame()

df['x'] = random.sample(range(1, 100), 25)
df['y'] = random.sample(range(1, 100), 25)

print("top five elements:")
print(df.head())

# 显示密度图
#sns.kdeplot(df.y)

# 显示密度图
#sns.kdeplot(df.y, df.x)

#sns.distplot(df.x)

# 显示直方图
#plt.hist(df.x, alpha=.3)
#sns.rugplot(df.x)

# 显示箱线图
#sns.boxplot([df.y, df.x])

# 显示小提琴图
#sns.violinplot([df.y, df.x])

# 显示热力图
#sns.heatmap([df.y, df.x], annot=True, fmt="d")

# 显示聚类图
#sns.clustermap(df)

# 显示数据点的散点图
sns.lmplot('x', 'y', data=df, fit_reg=False)
plt.show()
```

清单6.7包含几个熟悉的`import`语句，随后将`Pandas`变量`df`初始化为一个`Pandas` `DataFrame`。接下来的两个代码片段初始化了数据框的列和行，`print()`语句显示了前五行。

为了方便起见，清单6.7包含了一系列“被注释掉的”代码片段，这些片段使用`Seaborn`来渲染密度图、直方图、箱线图、小提琴图、热力图和聚类图。取消注释您感兴趣的部分以查看相关的图表。清单6.7的输出如下：

```
top five elements:
   x   y
0  52  34
1  31  47
2  23  18
3  34  70
4  71   1
```

图6.3展示了基于清单6.7代码的`Titanic`数据集中数据的图表。

![](img/a0bba788cd900454d2e0644d25863ac3_217_0.png)

## SEABORN热力图

清单6.8展示了`heatmap1.py`的内容，该文件显示了来自`Seaborn`内置数据集的热力图。

### 清单6.8：heatmap1.py

```python
import seaborn as sns
import matplotlib.pyplot as plt

data = sns.load_dataset("flights")
data = data.pivot("month", "year", "passengers")

print("data.head():")
print(data.head())

sns.heatmap(data)
plt.show()
```

清单6.8包含两个`import`语句，随后变量`data`使用名为`flights`的Seaborn内置数据集的内容进行初始化。接下来的代码片段调用`pivot()`方法，从数据集中选择`month`、`year`和`passengers`属性。下一部分代码显示了数据集的前五行，随后是一个渲染热力图的代码块，您将看到以下输出：

```
data.head():
year  1949  1950  1951  1952  1953  1954  1955  1956  1957  1958  1959  1960
month
Jan    112   115   145   171   196   204   242   284   315   340   360   417
Feb    118   126   150   180   196   188   233   277   301   318   342   391
Mar    132   141   178   193   236   235   267   317   356   362   406   419
Apr    129   135   163   181   235   227   269   313   348   348   396   461
May    121   125   172   183   229   234   270   318   355   363   420   472
```

图6.4展示了基于清单6.8代码的`flights`数据集中数据的热力图。

![](img/a0bba788cd900454d2e0644d25863ac3_218_0.png)

## SEABORN 散点图矩阵

本节包含多个基于 Python 的代码示例，向您展示如何使用 `Seaborn pair_plot()` 方法来绘制散点图矩阵。清单 6.9 展示了 `seaborn_pairplot1.py` 的内容，该文件使用 `Iris` 数据集绘制了一个散点图矩阵。

清单 6.9：`seaborn_pairplot1.py`

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

# load iris data
iris = sns.load_dataset("iris")

df = pd.DataFrame(iris)

# construct and display iris plot
g = sns.pairplot(df, height=2, aspect=1.0)
plt.show()
```

清单 6.9 以 `import` 语句开头，随后是变量 `iris`，它使用 `Seaborn` 内置的名为 `iris` 的数据集内容进行初始化。接下来的代码片段使用数据集内容初始化变量 `df`。最后的代码块基于变量 `df` 的内容生成散点图矩阵，然后显示该图。图 6.5 展示了基于清单 6.9 中代码的 `iris` 数据集数据的绘图。

![](img/a0bba788cd900454d2e0644d25863ac3_219_0.png)

清单 6.10 展示了 `seaborn_pairplot2.py` 的内容，该文件使用 `Iris` 数据集渲染了一个散点图矩阵。

### 清单 6.10：seaborn_pairplot2.py

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

# load iris data
iris = sns.load_dataset("iris")

df = pd.DataFrame(iris)

# IRIS columns:
# sepal_length,sepal_width,petal_length,petal_width,species

# plot a subset of columns:
plot_columns = ['sepal_length', 'sepal_width']
sns.pairplot(df[plot_columns])
plt.show()

# specify KDE for the diagonal:
sns.pairplot(df[plot_columns], diag_kind='kde')
plt.show()
```

清单 6.10 以与清单 6.9 相同的代码开头，随后是变量 `plot_columns`，其中包含来自 iris 数据集的与花萼相关的属性。接下来的代码块生成一个散点图矩阵并显示其内容，然后是一个代码片段，该片段生成一个散点图矩阵，其参数 `diag_kind` 等于 kde。
图 6.6 展示了基于清单 6.10 中代码的 `iris` 数据集数据的散点图矩阵。

![](img/a0bba788cd900454d2e0644d25863ac3_220_0.png)

**图 6.6** 一个 Seaborn 的 Iris 数据散点图矩阵。

图 6.7 展示了基于清单 6.10 中代码的 iris 数据集数据的散点图矩阵，其中对角线使用了 kde 属性值。

![](img/a0bba788cd900454d2e0644d25863ac3_221_0.png)

## 什么是 BOKEH？

Bokeh 是一个开源项目，它依赖于 Matplotlib 以及 Scikit-learn。正如您将在后续代码示例中看到的，Bokeh 生成一个基于 Python 代码的 HTML 网页，然后在浏览器中启动该网页。Bokeh 和 D3.js（它是 SVG 之上的一个 JavaScript 抽象层）都提供了优雅的可视化效果，支持动画效果和用户交互。

Bokeh 能够快速创建统计可视化，并且它可以与 Python Flask 和 Django 等其他工具配合使用。除了 Python，Bokeh 还支持 Julia、Lua 和 R（生成的是 JSON 文件而不是 HTML 网页）。

清单 6.11 展示了 `bokeh_trig.py` 的内容，该文件说明了如何使用各种 Bokeh API 创建图形效果。

### 清单 6.11：bokeh_trig.py

```python
# pip3 install bokeh
from bokeh.plotting import figure, output_file, show
from bokeh.layouts import column
import bokeh.colors as colors
import numpy as np
import math

deltaY = 0.01
maxCount = 150
width = 800
height = 400
band_width = maxCount/3

x = np.arange(0, math.pi*3, 0.05)
y1 = np.sin(x)
y2 = np.cos(x)

white = colors.RGB(255,255,255)

fig1 = figure(plot_width = width, plot_height = height)

for i in range(0,maxCount):
    rgb1 = colors.RGB(i*255/maxCount, 0, 0)
    rgb2 = colors.RGB(i*255/maxCount, i*255/maxCount, 0)
    fig1.line(x, y1-i*deltaY,line_width = 2, line_color = rgb1)
    fig1.line(x, y2-i*deltaY,line_width = 2, line_color = rgb2)

for i in range(0,maxCount):
    rgb1 = colors.RGB(0, 0, i*255/maxCount)
    rgb2 = colors.RGB(0, i*255/maxCount, 0)
    fig1.line(x, y1+i*deltaY,line_width = 2, line_color = rgb1)
    fig1.line(x, y2+i*deltaY,line_width = 2, line_color = rgb2)
    if (i % band_width == 0):
        fig1.line(x, y1+i*deltaY,line_width = 5, line_color = white)

show(fig1)
```

清单 6.11 以一个被注释掉的 `pip3` 代码片段开头，您可以从命令行启动它来安装 `Bokeh`（以防您尚未安装）。

接下来的代码块包含几个与 `Bokeh` 相关的语句，以及 `NumPy` 和 `Math`。

请注意，变量 `white` 被定义为一个整数三元组 (R,G,B)，它代表颜色的红、绿、蓝分量。特别是，(255,255,255) 代表白色（如果您不熟悉 RGB，请在线查阅）。清单 6.11 的下一部分初始化了一些标量变量，这些变量用于清单 6.11 后半部分的两个 `for` 循环中。

接下来，`NumPy` 变量 `x` 是一个从 0 到 `math.PI/3` 的值范围，连续值之间的增量为 0.05。然后，`NumPy` 变量 `y1` 和 `y2` 分别被定义为 `x` 中值的正弦和余弦值。下一个代码片段初始化变量 `fig1`，它代表一个将渲染图形效果的上下文。这完成了两个 `for` 循环中使用的变量的初始化。

清单 6.11 的下一部分包含第一个 `for` 循环，它通过定义 (R,G,B) 三元组来创建类似渐变的效果，这些三元组的值部分基于循环变量 `i` 的值。例如，变量 `rgb1` 以线性方式从 `(0,0,0)` 变化到 `(255,0,0)`，分别代表黑色和红色。变量 `rgb2` 以线性方式从 `(0,0,0)` 变化到 `(255,255,0)`，分别代表黑色和黄色。`for` 循环的下一部分包含两次调用 `fig1.line()` API，该 API 在上下文变量 `fig1` 中渲染正弦波和余弦波。

第二个 `for` 循环与第一个类似：主要区别在于变量 `rgb1` 从黑色变化到蓝色，变量 `rgb2` 从黑色变化到绿色。清单 6.11 中的最后一个代码片段调用 `show()` 方法，该方法生成一个 HTML 网页（与 Python 文件具有相同的前缀），然后在浏览器中启动该网页。

图 6.8 展示了基于清单 6.11 中代码的图形效果。如果此图像显示为黑白，请从命令行启动代码，您将看到图像中的渐变效果。

![](img/a0bba788cd900454d2e0644d25863ac3_223_0.png)

**图 6.8** 一个 Bokeh 图形示例。

下一节将向您介绍 `Scikit-learn`，这是一个强大的基于 Python 的库，支持许多机器学习算法。在您阅读了简短的介绍之后，后续章节将包含结合 `Pandas`、`Matplotlib` 和 `Scikit-learn` 内置数据集的 Python 代码示例。

## SCIKIT-LEARN 简介

由于本书是关于数据可视化，您可能想知道为什么本章包含对 `Scikit-learn`（也称为 `Sklearn`）的介绍。原因很简单：无需更正式的学习过程，就可以轻松介绍一些 `Scikit-learn` 的功能。此外，如果您决定深入研究机器学习，这些知识将大有裨益（也许本节将为此提供额外的动力）。

然而，彻底理解 Scikit-learn 需要投入更多的时间和精力，特别是如果您计划学习 Scikit-learn 机器学习算法的细节。另一方面，如果您目前对学习 Scikit-learn 不感兴趣，您可以跳过本节，也许在您有兴趣学习这些材料时再回来。

Scikit-learn 是 Python 首屈一指的通用机器学习库，其主页在这里：

https://scikit-learn.org/stable/

在我们讨论任何代码示例之前，请记住 Scikit-learn 是一个非常有用的 Python 库，支持大量的机器学习算法。特别是，Scikit-learn 支持许多分类算法，如逻辑回归、朴素贝叶斯、决策树、随机森林和支持向量机（SVM）。尽管有专门介绍 Scikit-learn 的书籍，但本章仅包含几页 Scikit-learn 材料。

如果您决定要获得关于 Scikit-learn 的深层次知识，请导航到包含 Scikit-learn 非常详细文档的网页。此外，如果您有关于 Scikit-learn 的“如何做”问题，您几乎总能在 stack overflow（https://stackoverflow.com/）上找到合适的答案。

Scikit-learn 非常适合机器学习中的分类任务以及回归和聚类任务。Scikit-learn 支持大量的 ML 算法，包括线性回归、逻辑回归、kNN（“K 近邻”）、kMeans、决策树、随机森林、MLP（多层感知机）和支持向量机（SVM）。

此外，Scikit-learn 支持降维技术，如 PCA（主成分分析）、“超参数”调整、数据缩放方法，并且适用于数据预处理、交叉验证等。

机器学习代码示例通常包含 Scikit-learn、NumPy、Pandas 和 Matplotlib 的组合。此外，Scikit-learn 提供了各种内置数据集，我们可以对其进行可视化显示。其中一个数据集是 Digits 数据集，这是下一节的主题。

本章的下一节提供了几个 Python 代码示例，其中包含 Pandas、Matplotlib 和 Scikit-learn 内置 Digits 数据集的组合。

## SCIKIT-LEARN 中的 DIGITS 数据集

Scikit-learn 中的 Digits 数据集包含 1797 张 8x8 的小图像：每张图像都是一个手写数字，MNIST 数据集也是如此。清单 6.12 展示了 `load_digits1.py` 的内容，该文件说明了如何绘制 Digits 数据集中的一个数字。

## 代码清单 6.12：load_digits1.py

```python
from scikit-learn import datasets

# Load in the 'digits' data
digits = datasets.load_digits()

# Print the 'digits' data
print(digits)
```

代码清单 6.12 非常简单明了：导入 `datasets` 模块后，变量 `digits` 被初始化为 Digits 数据集的内容。`print()` 语句显示 `digits` 变量的内容，其输出如下所示：

```
{'images': array(
    [[[0.,  0.,  5., ...,  1.,  0.,  0.],
      [0.,  0., 13., ..., 15.,  5.,  0.],
      [0.,  3., 15., ..., 11.,  8.,  0.],
      ...,
      [0.,  4., 11., ..., 12.,  7.,  0.],
      [0.,  2., 14., ..., 12.,  0.,  0.],
      [0.,  0.,  6., ...,  0.,  0.,  0.]]]),
 'target': array([0, 1, 2, ..., 8, 9, 8]), 'frame': None,
 'feature_names': ['pixel_0_0', 'pixel_0_1', 'pixel_0_2', 'pixel_0_3',
 'pixel_0_4', 'pixel_0_5', 'pixel_0_6', 'pixel_0_7', 'pixel_1_0',
 'pixel_1_1', 'pixel_1_2', 'pixel_1_3', 'pixel_1_4', 'pixel_1_5',
 'pixel_1_6', 'pixel_1_7', 'pixel_2_0', 'pixel_2_1', 'pixel_2_2',
 'pixel_2_3', 'pixel_2_4', 'pixel_2_5', 'pixel_2_6', 'pixel_2_7',
 'pixel_3_0', 'pixel_3_1', 'pixel_3_2', 'pixel_3_3', 'pixel_3_4',
 'pixel_3_5', 'pixel_3_6', 'pixel_3_7', 'pixel_4_0', 'pixel_4_1',
 'pixel_4_2', 'pixel_4_3', 'pixel_4_4', 'pixel_4_5', 'pixel_4_6',
 'pixel_4_7', 'pixel_5_0', 'pixel_5_1', 'pixel_5_2', 'pixel_5_3',
 'pixel_5_4', 'pixel_5_5', 'pixel_5_6', 'pixel_5_7', 'pixel_6_0',
 'pixel_6_1', 'pixel_6_2', 'pixel_6_3', 'pixel_6_4', 'pixel_6_5',
 'pixel_6_6', 'pixel_6_7', 'pixel_7_0', 'pixel_7_1', 'pixel_7_2',
 'pixel_7_3', 'pixel_7_4', 'pixel_7_5', 'pixel_7_6', 'pixel_7_7'],
 'target_names': array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]), 'images':
 array([[[ 0.,  0.,  5., ...,  1.,  0.,  0.],
       [ 0.,  0., 13., ..., 15.,  5.,  0.],
       [ 0.,  3., 15., ..., 11.,  8.,  0.],
       // 为简洁起见省略了数据
       ]])}
```

代码清单 6.13 展示了 `load_digits2.py` 的内容，该代码演示了如何绘制 Digits 数据集中的一个数字（你可以更改它以显示不同的数字）。

## 代码清单 6.13：load_digits2.py

```python
from sklearn.datasets import load_digits
from matplotlib import pyplot as plt

digits = load_digits()
#set interpolation='none'
fig = plt.figure(figsize=(3, 3))
plt.imshow(digits['images'][66], cmap="gray",
           interpolation='none')
plt.show()
```

代码清单 6.13 从 `Scikit-learn` 导入 `load_digits` 类，以便用 `Scikit-learn` 中可用的 `Digits` 数据集的内容初始化变量 `digits`。代码清单 6.13 的下一部分初始化变量 `fig` 并调用 `plt` 类的 `imshow()` 方法，以显示 `Digits` 数据集中的一个数字。

图 6.9 基于代码清单 6.13 中的代码，展示了 `Digits` 数据集中一个数字的绘图。

![](img/a0bba788cd900454d2e0644d25863ac3_226_0.png)

代码清单 6.14 展示了 `load_digits3.py` 的内容，该代码演示了如何访问 `Scikit-learn` 中的 `Digits` 数据集。

## 代码清单 6.14：load_digits3.py

```python
from sklearn import datasets

digits = datasets.load_digits()
print("digits shape:", digits.images.shape)
print("data   shape:", digits.data.shape)

n_samples, n_features = digits.data.shape
print("(samples, features):", (n_samples, n_features))

import matplotlib.pyplot as plt
#plt.imshow(digits.images[-1], cmap=plt.cm.gray_r)
#plt.show()
plt.imshow(digits.images[0], cmap=plt.cm.binary,
          interpolation='nearest')
plt.show()
```

代码清单 6.14 以一个 `import` 语句开始，随后是包含 `Digits` 数据集的变量 `digits`。代码清单 6.14 的输出如下：

```
digits shape: (1797, 8, 8)
data      shape: (1797, 64)
(samples, features): (1797, 64)
```

图 6.10 基于代码清单 6.14 中的代码，展示了 `Digits` 数据集中的一个图像。

![](img/a0bba788cd900454d2e0644d25863ac3_227_0.png)

## SCIKIT-LEARN 中的鸢尾花数据集

代码清单 6.15 展示了 `sklearn_iris.py` 的内容，该代码演示了如何访问 `Scikit-learn` 中的 `Iris` 数据集。
除了支持机器学习算法外，`Scikit-learn` 还提供了各种内置数据集，你只需一行代码即可访问它们。事实上，代码清单 6.15 展示了 `sklearn_iris1.py` 的内容，该代码演示了如何轻松地将 `Iris` 数据集加载到 `Pandas` `DataFrame` 中。

## 代码清单 6.15：sklearn_iris.py

```python
import numpy as np
import pandas as pd
from scikit-learn.datasets import load_iris

iris = load_iris()

print("=> iris keys:")
for key in iris.keys():
    print(key)
print()

#print("iris dimensions:")
#print(iris.shape)
#print()

print("=> iris feature names:")
for feature in iris.feature_names:
    print(feature)
print()

X = iris.data[:, [2, 3]]
y = iris.target
print('=> Class labels:', np.unique(y))
print()

x_min, x_max = X[:, 0].min() - .5, X[:, 0].max() + .5
y_min, y_max = X[:, 1].min() - .5, X[:, 1].max() + .5

print("=> target:")
print(iris.target)
print()

print("=> all data:")
print(iris.data)
```

代码清单 6.15 包含几个导入语句，然后用 Iris 数据集初始化变量 iris。接下来，一个 for 循环显示数据集中的键，随后是另一个 for 循环显示特征名称。
代码清单 6.15 的下一部分用第 2 和第 3 列的特征值初始化变量 x，然后用目标列的值初始化变量 y。
变量 x_min 被初始化为第 0 列的最小值，然后从 x_min 中减去额外的 0.5。类似地，变量 x_max 被初始化为第 0 列的最大值，然后向 x_max 添加额外的 0.5。变量 y_min 和 y_max 是 x_min 和 x_max 的对应物，应用于第 1 列而不是第 0 列。
运行代码清单 6.15 中的代码，你将看到以下输出（为节省空间已截断）：

```
Pandas df1:

=> iris keys:
data
target
target_names
DESCR
feature_names
filename

=> iris feature names:
sepal length (cm)
sepal width (cm)
petal length (cm)
petal width (cm)

=> Class labels: [0 1 2]

=> x_min: 0.5 x_max: 7.4
=> y_min: -0.4 y_max: 3.0

=> target:
[0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
 2 2]

=> all data:
[[5.1 3.5 1.4 0.2]
 [4.9 3.  1.4 0.2]
 [4.7 3.2 1.3 0.2]
 // 为简洁起见省略了详细信息
 [6.5 3.  5.2 2. ]
 [6.2 3.4 5.4 2.3]
 [5.9 3.  5.1 1.8]]
```

## Scikit-Learn、Pandas 和鸢尾花数据集

代码清单 6.16 展示了 `pandas_iris.py` 的内容，该代码演示了如何将 Iris 数据集（来自 Scikit-learn）的内容加载到 Pandas DataFrame 中。

## 代码清单 6.16：pandas_iris.py

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_iris

iris = load_iris()

print("=> IRIS feature names:")
for feature in iris.feature_names:
    print(feature)
print()

# Create a data frame with the feature variables
df = pd.DataFrame(iris.data, columns=iris.feature_names)

print("=> number of rows:")
print(len(df))
print()

print("=> number of columns:")
print(len(df.columns))
print()

print("=> number of rows and columns:")
print(df.shape)
print()

print("=> number of elements:")
print(df.size)
print()

print("=> IRIS details:")
print(df.info())
print()

print("=> top five rows:")
print(df.head())
print()

X = iris.data[:, [2, 3]]
y = iris.target
print('=> Class labels:', np.unique(y))
```

代码清单 6.16 包含几个 `import` 语句，然后用 Iris 数据集初始化变量 `iris`。接下来，一个 `for` 循环显示特征名称。下一段代码将变量 `df` 初始化为一个包含 Iris 数据集数据的 Pandas DataFrame。
下一块代码调用 Pandas DataFrame 的一些属性和方法，以显示数据框中的行数、列数和元素数，以及 Iris 数据集的详细信息、前五行和 Iris 数据集中的唯一标签。运行代码清单 6.16 中的代码，你将看到以下输出：

```
=> IRIS feature names:
sepal length (cm)
sepal width (cm)
petal length (cm)
petal width (cm)

=> number of rows:
150

=> number of columns:
4

=> number of rows and columns:
(150, 4)
=> number of elements:
```

## SEABORN 高级主题

清单 6.17 展示了 `sns_kde_plot1.py` 的内容，该文件用于显示一个核密度估计图。

### 清单 6.17：sns_kde_plot1.py

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

np.random.seed(1)
numerical_1 = np.random.randn(400)

np.random.seed(2)
numerical_2 = np.random.randn(400)

fig, ax = plt.subplots(figsize=(6,6))

sns.kdeplot(x=numerical_1,
            y=numerical_2,
            ax=ax,
            shade=True,
            color="blue",
            bw=1)
plt.show()
```

清单 6.17 包含几个导入语句，然后用一组 400 个随机生成的数字初始化变量 `numerical_1` 和 `numerical_2`。接下来的代码片段初始化了与图形相关的变量 `fig` 和 `ax`。

下一个代码片段调用了 Seaborn 的 `kdeplot()` 方法，并使用 `numerical_1` 和 `numerical_2` 中的值分别作为水平轴和垂直轴的值。最后的代码片段显示了由 `kdeplot()` 方法生成的图表。现在运行清单 6.17 中的代码，你将看到生成的图表。

图 6.11 展示了基于清单 6.17 中代码的泰坦尼克号数据集数据的绘图。

![](img/a0bba788cd900454d2e0644d25863ac3_232_0.png)

清单 6.18 展示了 `sns_line_barchart1.py` 的内容，该文件用于显示一个折线图和一个条形图。

### 清单 6.18：sns_line_barchart1.py

```python
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

sns.set(style="white", rc={"lines.linewidth": 3})
fig, ax1 = plt.subplots(figsize=(4,4))
ax2 = ax1.twinx()
sns.barplot(x=['A','B','C','D'],
            y=[100,200,135,98],
            color='#004488',
            ax=ax1)

sns.lineplot(x=['A','B','C','D'],
            y=[4,2,5,3],
            color='r',
            marker="o",
            ax=ax2)

plt.show()
```

清单 6.18 包含几个 `import` 语句，然后初始化了与图形相关的变量 `fig` 和 `ax`，接着是通过调用 `ax1` 的 `twinx()` 方法初始化的变量 `ax2`。

接下来的两个代码块分别使用硬编码的 `x` 和 `y` 值生成了一个条形图和一个折线图。下一个代码片段显示了生成的条形图和折线图。图 6.12 展示了清单 6.18 中数据的条形图和折线图。

![](img/a0bba788cd900454d2e0644d25863ac3_233_0.png)

## 总结

本章从 `Seaborn` 的一些基本特性开始，它是 `Matplotlib` 的扩展。你看到了绘制线条和直方图的示例，以及如何使用 `Seaborn` 绘制 `Pandas` DataFrame。

接下来，你学习了 `Bokeh`，以及一个在 `Bokeh` 中渲染图形的示例。此外，你学习了 `SVG` 以及如何渲染各种二维形状，例如线段、矩形、圆形、贝塞尔曲线和条形图。

你还学习了 `Scikit-learn`，包括处理 `Digits` 和 `Iris` 数据集的示例，以及如何处理图像。最后，你学习了如何在 `Scikit-learn` 中渲染条形图和折线图。

# 第 7 章

# CHATGPT 和 GPT-4

本章包含关于 ChatGPT 和 GPT-4 主要特性的信息，以及它们的一些竞争对手。

本章的第一部分首先介绍了生成式 AI 和对话式 AI 与生成式 AI 的本质。本节还深入探讨了 ChatGPT，以及 ChatGPT 和 Google 搜索的比较。你还将了解 ChatGPT 自定义指令、提示词和 ChatGPT 操场。此外，你将了解 ChatGPT 插件，例如高级数据分析（原代码解释器）和代码低语者。

本章的第二部分讨论了关于 ChatGPT 的一些担忧，以及 ChatGPT 的优势和劣势。此外，你将了解 ChatGPT 的替代品以及使用 VizGPT 进行数据可视化。

本章的第三部分深入探讨了 GPT-4、GPT-4 的一些推理参数以及微调。你还将了解一些竞争对手，例如 CoPilot 和 Codex。本章的最后一部分向你介绍了 LLaMa-2 以及如何下载 LLaMa-2，以便你可以在笔记本电脑上微调这个模型。

## 什么是生成式 AI？

生成式 AI 指的是人工智能模型和技术的一个子集，旨在生成与给定输入数据集性质相似的新数据样本。其目标是生成不属于原始训练集但连贯、上下文相关且风格或结构相同的内容或数据。

生成式 AI 的独特之处在于其创造和创新的能力，而不仅仅是分析或分类。该领域的进步在创意领域和实际应用中取得了突破，使其成为人工智能研究和开发的前沿领域。

### 生成式 AI 的重要特性

以下列表包含生成式 AI 的重要特性，以及每个项目的简要描述：

- **数据生成**：指创建不属于训练数据但与之相似的新数据点的能力。这可以包括文本、图像、音乐、视频或任何其他形式的数据。
- **合成**：意味着生成模型可以融合各种输入，生成融合了每个输入特征的输出，例如合并两张图像的风格。
- **学习分布**：意味着生成式 AI 模型旨在学习训练数据的概率分布，以便能够从该分布中生成新的样本。

### 生成式 AI 中的流行技术

生成对抗网络由两个网络组成，一个生成器和一个判别器，它们同时进行训练。生成器试图生成假数据，而判别器试图区分真实数据和假数据。随着时间的推移，生成器在生成逼真数据方面变得更好。

变分自编码器是概率模型，它们学习以一种编码表示可用于生成新数据样本的方式对数据进行编码和解码。

循环神经网络主要用于序列生成，例如文本或音乐。

### 是什么让生成式 AI 独一无二

- **创造 vs. 分类**：虽然大多数传统 AI 模型旨在将输入数据分类到预定义的类别中，但生成模型旨在创建新数据。
- **无监督学习**：许多生成模型，尤其是 GAN 和 VAE，以无监督方式运行，这意味着它们不需要标记数据进行训练。
- **多样化的输出**：生成模型可以基于学习到的分布产生各种各样的输出，使其成为艺术生成、风格迁移等任务的理想选择。
- **挑战**：生成式 AI 带来了独特的挑战，例如 GAN 中的模型崩溃或确保生成内容的连贯性。

此外，有许多领域涉及生成式 AI 应用，其中一些列在以下列表中：

- 艺术和音乐创作
- 数据增强
- 风格迁移

## 对话式人工智能与生成式人工智能

对话式人工智能和生成式人工智能都是人工智能这一广泛领域中备受瞩目的子领域。然而，这些子领域在主要目标、所用技术以及应用场景方面存在不同的侧重点。

这两个子领域的主要区别如下：

- 主要目标
- 应用场景
- 所用技术
- 训练与交互
- 评估
- 数据需求

## 主要目标

对话式人工智能的主要目标是促进机器与人类之间进行类人交互。这包括聊天机器人、虚拟助手以及其他与用户进行对话的系统。

生成式人工智能的主要目标是创建训练集中不存在但结构和风格相似的新内容或数据。这可以涵盖从生成图像、音乐和文本到更复杂的任务，如视频合成。

## 应用场景

对话式人工智能的常见应用包括客户支持聊天机器人、语音操作的虚拟助手（如 Siri 或 Alexa）以及交互式语音应答（IVR）系统。

生成式人工智能的应用范围广泛，例如创作艺术或音乐、生成逼真的视频游戏环境、合成语音以及制作逼真的图像甚至深度伪造内容。

## 所用技术

对话式人工智能通常依赖自然语言处理（NLP）技术来理解和生成人类语言。这包括意图识别、实体抽取和对话管理。

生成式人工智能通常利用生成对抗网络（GANs）、变分自编码器（VAEs）以及其他生成模型来产生新内容。

## 训练与交互

虽然训练可以是监督式、半监督式或无监督式的，但对话式人工智能的主要交互模式是通过来回对话或交谈。

生成式人工智能的训练过程，特别是使用 GANs 等模型时，涉及一个迭代过程，模型通过尝试欺骗判别器使其相信生成的数据是真实的，从而学习生成数据。

## 评估

对话式人工智能的评估指标通常围绕理解与响应准确性、用户满意度以及生成响应的流畅性。

生成式人工智能（如 GANs 模型）的评估指标可能具有挑战性，可能需要结合使用定量指标和人工判断来评估生成内容的质量。

## 数据需求

对话式人工智能的数据需求通常涉及对话数据，即人与人之间或人与机器人之间的对话。

生成式人工智能的数据需求涉及大量与其应生成内容类型相关的数据集，例如图像、文本或音乐。

尽管对话式人工智能和生成式人工智能都涉及生成输出，但它们的主要目标、应用场景和方法论可能存在显著差异。对话式人工智能是为与用户进行交互式沟通而开发的，而生成式人工智能则旨在产生新的、原创的内容。

## DALL-E 是生成式人工智能的一部分吗？

DALL-E 以及类似从文本生成图形的工具是生成式人工智能的实例。事实上，DALL-E 是图像合成领域中最著名的生成式人工智能示例之一。

以下是 DALL-E 的生成特性列表，随后是对每个要点的简要描述：

- 图像生成
- 学习分布
- 创新组合
- 广泛应用
- Transformer 架构

*图像生成*：这是 DALL-E 的一个关键特性，它被设计用于根据文本描述生成图像。给定一个提示，如“一只双头火烈鸟”，DALL-E 可以生成一张符合描述的新颖图像，即使其训练数据中从未有过这样的图像。

*学习分布*：与其他生成模型一样，DALL-E 学习其训练数据的概率分布。当它生成图像时，它从这个学习到的分布中进行采样，以产生基于其训练看起来合理的视觉内容。

*创新组合*：DALL-E 可以生成代表全新或抽象概念的图像，展示了其以创新方式组合和重组学习元素的能力。

*广泛应用*：除了图像合成，DALL-E 在艺术生成、风格融合以及创建具有特定属性或主题的图像等领域提供了广泛的应用支持，凸显了其作为生成工具的多功能性。

*Transformer 架构*：DALL-E 利用了 Transformer 架构的一个变体，类似于 GPT-3 等模型，但已针对图像生成任务进行了调整。

其他基于输入数据（无论是文本、另一张图像还是任何其他形式的数据）生成图形、艺术或任何形式视觉内容的工具，如果能够产生其训练数据中未明确存在的输出，也被认为是生成式人工智能。它们展示了人工智能模型不仅能分析和分类，还能创造和创新的能力。

## ChatGPT-3 和 GPT-4 是生成式人工智能的一部分吗？

ChatGPT-3 和 GPT-4 都是大型语言模型（LLMs），被认为是生成式人工智能的实例。它们属于一类被称为“Transformer”的模型，特别擅长处理序列数据，例如与文本相关的任务。

以下列表提供了这些大型语言模型被认为是生成式的各种原因，随后是对每个项目的简要描述：

- 文本生成
- 学习分布
- 广泛应用
- 无监督学习

*文本生成*：这些模型可以根据给定的提示生成连贯、上下文相关且通常高度复杂的文本序列。它们生成的响应在训练数据中并未明确存在，而是基于训练期间学习到的模式和结构构建的。

*学习分布*：GPT-3、GPT-4 和类似模型学习其训练数据的概率分布。在生成文本时，它们本质上是从这个学习到的分布中进行采样，以产生基于其训练可能合理的序列。

*广泛应用*：除了基于文本的聊天或对话，这些模型可用于各种生成任务，如故事写作、代码生成、诗歌创作，甚至以特定风格或模仿某些作者创作内容，展示了它们的生成能力。

*无监督学习*：虽然它们可以用特定数据集进行微调，但像 GPT-3 这样的模型主要是在大量文本上以无监督方式训练的，学习生成内容而无需为每个可能的响应提供明确的标记数据。

本质上，ChatGPT-3、GPT-4 以及 OpenAI 的类似模型是自然语言处理和生成领域中生成式人工智能的典型范例。

接下来的几个小节将简要介绍一些在人工智能领域具有重要影响力的公司。

## DeepMind

DeepMind 对人工智能做出了重大贡献，包括创建了各种人工智能系统。DeepMind 成立于 2010 年，并于 2014 年成为 Google 的子公司，其主页位于 https://deepmind.com/。

DeepMind 创建了 280 GB 的语言模型 Gopher，其性能显著优于竞争对手，包括 GPT-3、J1-Jumbo 和 MT-NLG。DeepMind 还开发了 AlphaFold，该系统仅用 30 分钟就解决了一个困扰研究人员十年的蛋白质折叠任务。此外，DeepMind 于 2021 年 7 月免费向所有人开放了 AlphaFold。DeepMind 在开发世界级人工智能游戏系统方面做出了重大贡献，其中一些将在下一节中讨论。

## DeepMind 与游戏

DeepMind 是人工智能系统 AlphaStar 和 AlphaGo 背后的力量，这些系统击败了围棋（比国际象棋难得多）领域最优秀的人类选手。这些游戏提供的是“完全信息”，而具有“不完全信息”的游戏（如扑克）则对机器学习模型构成了挑战。

一个强大的系统是AlphaZero，它同样运用了自我对弈技术，学会了下围棋、国际象棋和将棋，并取得了SOTA（最先进的）性能表现。

相比之下，使用树搜索的ML模型非常适合具有完美信息的游戏。相反，具有不完美信息的游戏（如扑克）涉及隐藏信息，这些信息可被利用来制定反制策略，以对抗对手的策略。特别是，AlphaStar能够与《星际争霸II》的最佳玩家对战，并成为首个在需要所谓“战略能力”的游戏中取得SOTA成果的AI。

## Player of Games (PoG)

谷歌的DeepMind团队设计了通用的PoG（Player of Games）算法，该算法基于以下技术：

- CFR（反事实遗憾最小化）
- CVPN（反事实价值与策略网络）
- GT-CFT（增长树CFR）
- CVPN

反事实价值与策略网络（CVPN）是一种神经网络，用于计算游戏中每个状态信念的反事实值。这对于在任何给定时间评估游戏的不同变体至关重要。

增长树CFR（GT-CFR）是CFR的一种变体，针对随时间增长的游戏树进行了优化。GT-CFR基于两个基本阶段，更多细节可在线讨论：

https://medium.com/syncedreview/deepminds-pog-excels-in-perfect-and-imperfect-information-games-advancing-research-on-general-9dbad5c04221

## OPENAI

OpenAI是一家AI研究公司，为AI做出了重大贡献，包括DALL-E和ChatGPT，其主页位于 https://openai.com/api/。

OpenAI由埃隆·马斯克和萨姆·奥特曼（以及其他人）在旧金山创立，其宣称的目标之一是开发造福人类的AI。鉴于微软对该组织的巨额投资和深度联盟，OpenAI可能被视为微软的一部分。OpenAI是GPT-x系列LLM以及ChatGPT的创造者，后者于2022年11月30日发布。

OpenAI通过API将GPT-3商业化，供各种应用程序使用，并按单词收费。GPT-3于2020年7月宣布，并通过测试计划提供。随后，在2021年11月，OpenAI向所有人开放了GPT-3；更多详情可在 https://openai.com/blog/api-no-waitlist/ 找到。

此外，OpenAI开发了DALL-E，它可以从文本生成图像。OpenAI最初不允许用户上传包含逼真人脸的图像。后来，OpenAI更改了其政策，允许用户将人脸上传到其在线系统。（请查看OpenAI网页获取更多详情。）顺便提一下，扩散模型已经超越了DALL-E的基准。

OpenAI还发布了Embeddings的公开测试版，这是一种适用于各种机器学习任务的数据格式：

https://beta.openai.com/docs/guides/embeddings

OpenAI是Codex的创造者，它提供了一组在NLP上训练的模型。Codex的初始版本是私有测试版；更多信息可在 https://beta.openai.com/docs/engines/instruct-series-beta 获取。

OpenAI提供了四个模型，统称为其*指令模型*，它们支持GPT-3生成自然语言的能力。这些模型将在2024年1月初弃用，并由更新版本的GPT-3、ChatGPT和GPT-4取代。

如果你想了解更多关于OpenAI提供的功能和服务，请访问以下链接：https://platform.openai.com/overview。

## COHERE

Cohere是一家初创公司，也是OpenAI的竞争对手，其主页可在 https://cohere.ai/ 找到。

Cohere开发尖端的NLP技术，可为多个行业提供商业服务。Cohere专注于执行文本分析的模型，而不是文本生成模型（如基于GPT的模型）。Cohere的创始团队令人印象深刻：CEO Aidan Gomez是Transformer架构的共同发明者之一，CTO Nick Frosst是Geoff Hinton的门生。

## HUGGING FACE

Hugging Face是一个受欢迎的基于社区的开源NLP技术仓库，其主页位于 https://github.com/huggingface。

与OpenAI或Cohere不同，Hugging Face不构建自己的NLP模型。相反，Hugging Face是一个管理大量开源NLP模型的平台，客户可以对其进行微调然后部署。事实上，Hugging Face已成为人们协作NLP模型的著名场所，有时被描述为“机器学习和NLP的GitHub”。

### Hugging Face 库

Hugging Face库为NLP提供了各种库。tokenizers库使你能够将文本数据转换为数值。

也许最令人印象深刻的库是transformers库，它提供了大量预训练的基于BERT的模型，以执行各种NLP任务。Github仓库位于 https://github.com/huggingface/transformers。

### Hugging Face 模型中心

Hugging Face提供了一个模型中心，提供了大量可在线访问的模型。此外，该网站支持其模型的在线测试，包括以下任务：

- 使用BERT进行掩码词补全
- 使用Electra进行命名实体识别
- 使用RoBERTa进行自然语言推理
- 使用DistilBERT进行问答
- 使用BART进行摘要
- 使用GPT-2进行文本生成
- 使用T5进行翻译

访问以下链接查看“write with transformer”的文本生成能力：https://transformer.huggingface.co。

稍后，你将看到Python代码示例，展示如何列出所有可用的Hugging Face数据集，以及如何加载特定数据集。

## AI21

AI21是一家通过API提供专有大型语言模型以支持其客户应用的公司。AI21当前的SOTA模型称为Jurassic-1（与GPT-3规模大致相同），AI21也在Jurassic-1和其他模型之上创建自己的应用。AI21当前的应用套件涉及可以增强阅读和写作的工具。

Primer是该领域较早的竞争对手，在Transformer发明前两年成立。该公司主要服务于政府和国防领域的客户。

## INFLECTIONAI

AI领域一家较新的公司是InflectionAI，其令人印象深刻的创始团队包括：

- Reid Hoffman（LinkedIn）
- DeepMind联合创始人Mustafa Suleyman
- DeepMind研究员Karen Simonyan

InflectionAI致力于一项具有挑战性的任务：使人类能够以与人类彼此交流大致相同的方式与计算机进行交互。

## ANTHROPIC

Anthropic由OpenAI的前员工于2021年创立，其主页位于 https://www.anthropic.com/。

Anthropic获得了包括Google和Salesforce在内的多家公司的大量财务支持。在本书付印之际，Anthropic发布了Claude-2作为ChatGPT的竞争对手。预计Anthropic将在2023年第四季度提供其API。

Claude-2能够总结多达75,000字的基于文本的内容，而ChatGPT目前的限制是3,000字。此外，Claude-2在律师资格考试的部分内容中获得了76.5%的分数，在编码测试中获得了71%的分数。Claude-2在向用户提供“干净”响应方面的比率也高于ChatGPT。

本章关于在AI领域做出重要贡献的AI公司的部分到此结束。下一节将对LLM（大型语言模型）进行高层次的介绍。

## 什么是提示工程？

文本生成器，如OpenAI的GPT-3和DALL-E 2、AI21的Jurassic、Midjourney以及能够执行文本到图像生成的Stable Diffusion。提示工程是指设计基于文本的提示，使基于AI的系统能够改进生成的输出，这意味着输出更接近用户希望从AI系统产生的任何内容。打个比方，可以将提示视为类似于教练的角色：他们提供建议和意见，帮助人们在给定任务中表现更好。

由于提示基于单词，挑战在于学习不同的单词如何影响生成的输出。此外，很难预测系统如何响应给定的提示。例如，如果你想生成一幅风景画，黑暗风景和明亮风景之间的区别是直观的。但是，如果你想要一幅美丽的风景，AI系统将如何生成相应的图像？正如你所推测的，对于从文本生成图像的AI系统来说，具体的单词比抽象或主观的单词更容易处理。为了给前面的例子增加更多细节，你将如何可视化以下内容？

- 一幅美丽的风景
- 一首美丽的歌曲
- 一部美丽的电影

虽然提示工程始于文本到图像生成，但还有其他类型的提示工程，例如基于音频的提示。

## 提示与补全

*提示*是用户提供给大语言模型的文本字符串，而*补全*是用户从大语言模型收到的文本。提示帮助大语言模型完成请求（任务），其长度可以各不相同。尽管提示可以是任何文本字符串，包括随机字符串，但提示的质量和结构会影响补全的质量。

可以将提示视为向大语言模型提供“指导”的机制，甚至是一种“引导”大语言模型提供所需答案的方式。请记住，提示中的令牌数加上补全中的令牌数最多为2,048个令牌。

## 提示类型

以下列表包含大语言模型中知名的提示类型：

- 零样本提示
- 单样本提示
- 少样本提示
- 指令提示

> 注意：前面列表中的前三种提示也分别称为“零样本学习”、“单样本学习”和“少样本学习”。

*零样本提示*包含任务描述，而*单样本提示*由完成任务的单个示例组成。正如您可能推测的那样，*少样本提示*由多个示例组成（通常在10到100个之间）。在所有情况下，都建议对任务进行清晰描述：更多的任务为GPT-3提供更多信息，这反过来可以带来更准确的补全。

T0（代表“零样本”）是一个有趣的大语言模型：尽管T0比GPT-3（175 GB）小16倍（11 GB），但T0在语言相关任务上的表现优于GPT-3。T0可以在未见过的自然语言处理任务（即对T0来说是新的任务）上表现良好，因为它是在包含多个任务的数据集上训练的。

以下URL提供了T0的Github仓库、一个可直接在浏览器中训练T0的网页，以及T0的3 GB版本：

https://github.com/bigscience-workshop/t-zero

正如您可能推测的那样，T0++基于T0，并且是在T0训练任务集之外的额外任务上训练的。

## 指令提示

指令提示用于微调大语言模型，它们指定了大语言模型在响应中应遵循的格式（由您确定）。您可以准备自己的指令提示，也可以访问包含不同任务和不同数据集的提示模板库。各种提示指令模板是公开可用的，例如以下提供Llama提示模板的链接：

https://github.com/devbrones/llama-prompts
https://pub.towardsai.net/llama-gpt4all-simplified-local-chatgpt-ab7d28d34923

## 反向提示

另一种技术颠倒了提示和补全的顺序：输入提示是答案，而响应是与答案相关的问题（类似于一个流行的电视游戏节目）。例如，给定一个法语句子，您可能会问模型：“什么英文文本可能产生了这个法语翻译？”

## 系统提示与代理提示

系统提示和代理提示之间的区别通常出现在对话式人工智能系统和聊天机器人设计的背景下。

系统提示通常是系统给出的初始消息或提示，用于指导用户可以做什么或设定对交互的期望。它通常作为介绍或引导用户如何进行的方式。以下是一些系统提示的示例：

```
"欢迎使用ChatBotX！您可以问我关于天气、新闻或体育的问题。今天我能为您做些什么？"
"您好！账户详情请按1。技术支持请按2。"
"您好！输入'订单'以跟踪您的包裹，或输入'帮助'以获取协助。"
```

相比之下，代理提示是AI模型或代理在交互过程中响应用户输入而生成的消息。它是对话中来回交流的一部分。代理提示引导用户提供更多信息、澄清模糊之处或推动用户采取特定行动。以下是一些代理提示的示例：

```
用户："我在找鞋子。"
代理提示："好的！您是在找男鞋还是女鞋？"
用户："我无法登录。"
代理提示："很抱歉听到这个消息。您能具体说明是密码还是用户名有问题吗？"
用户："给我讲个笑话。"
代理提示："为什么鸡要加入乐队？因为它有鼓槌！"
```

两者之间的根本区别在于它们的目的和在交互中的位置。系统提示通常位于交互的开始，为对话设定场景。代理提示发生在对话过程中，根据用户输入引导对话的方向。

这两种提示对于为用户创造流畅直观的对话体验都至关重要。它们引导用户，并帮助确保系统理解并有效满足用户的需求。

## 提示模板

*提示模板*是预定义的格式或结构，用于指导模型或系统执行特定任务。它们是生成提示的基础，其中模板的某些部分可以填充或自定义，以产生各种特定的提示。打个比方，提示模板类似于您可以在某些文本编辑器中定义的宏。

提示模板在使用语言模型时特别有用，因为它们提供了一种一致的方式来跨多个任务或数据点查询模型。具体来说，提示模板可以更容易地：

- 确保多次查询模型时的一致性
- 促进批处理或自动化
- 减少向模型提问时的错误和差异

例如，假设您正在使用一个大语言模型，并且想要将英语句子翻译成法语。相关的提示模板可以是：

"将以下英语句子翻译成法语：{sentence}"

注意，{sentence}是一个占位符，您可以将其替换为任何英语句子。

您可以使用前面的提示模板生成特定的提示：

- "将以下英语句子翻译成法语：'你好，你好吗？'"
- "将以下英语句子翻译成法语：'我喜欢冰淇淋。'"

如您所见，提示模板使您能够轻松地为不同的句子生成各种提示，而无需每次都重写整个指令。事实上，这个概念可以扩展到更复杂的任务，并且可以根据应用程序包含多个占位符或更复杂的结构。

## 不同大语言模型的提示

GPT-3、ChatGPT和GPT-4都是基于Transformer架构的大语言模型，其底层机制基本相似。ChatGPT本质上是专门为对话交互微调的GPT模型版本。GPT-4在规模和能力上是GPT-3的演进或改进。

这些模型提示的差异主要源于特定的用例和上下文，而不是模型之间的固有差异。以下是一些基于用例的提示差异。

GPT-3可用于对话之外的广泛任务，从内容生成到代码编写。以下是一些GPT-3提示的示例：

- “将以下英语文本翻译成法语：‘你好，你好吗？’”
- “编写一个计算数字阶乘的Python函数。”

ChatGPT：专门为对话交互微调。以下是一些ChatGPT提示的示例：

> 用户：“你能帮我做作业吗？”
> ChatGPT：“当然！你需要帮助哪个科目或主题？”
>
> 用户：“给我讲个笑话。”
> ChatGPT：“为什么鸡要穿过操场？为了到另一边的滑梯！”

GPT-4：提供更大的规模和改进，因此提示在性质上与GPT-3相似，但可能产生更准确或更细致的输出。以下是一些GPT-4提示的示例：

- “提供量子力学与广义相对论关系的详细分析。”
- “基于后世界末日世界，以希望为主题，生成一个短篇故事。”

这三个模型都接受自然语言提示并产生自然语言输出。您与它们交互的基本方式保持一致。

主要区别在于模型使用的上下文以及应用的任何微调。例如，ChatGPT被设计为更具对话性，因此虽然您可以使用GPT-3进行聊天，但ChatGPT可能会产生更具上下文相关性的对话输出。

本质上，尽管底层模型在规模和具体的训练/微调方面存在差异，但提示它们的方式在很大程度上是一致的：清晰、具体的自然语言提示能产生最佳效果。

## 表述不清的提示

在撰写提示时，应尽可能清晰和具体，以引导回答朝期望的方向发展。模糊或含糊的提示可能导致各种各样的回答，其中许多可能对用户实际意图无用或不相关。

此外，表述不清的提示往往模糊、含糊或过于宽泛，可能导致AI模型产生困惑、误解或非特定的回答。以下是一些表述不清的提示示例（以斜体显示），并附有对每个提示缺陷的解释：

- *“告诉我关于那件事。”*
  问题：太模糊。指的是哪件“事”？

- *“为什么会发生？”*
  问题：没有上下文。讨论的是什么事件或情况？

- *“解释一下东西。”*
  问题：太宽泛。应该解释什么具体的“东西”？

- *“做需要做的事。”*
  问题：含糊。需要采取什么具体行动？

- *“我想要信息。”*
  问题：不具体。想要什么类型的信息？

- *“你能从那个地方给我拿那个东西吗？”*
  问题：“东西”和“地方”都不清楚。

- *“告诉我某某人的书的摘要？”*
  问题：指代不明。“某某人”是谁？

- *“你如何做这个过程？”*
  问题：指的是哪个“过程”？

- *“描述这个主题的重要性。”*
  问题：“主题”未指定。

- *“为什么它不好或好？”*
  问题：没有上下文。“它”是什么？

- *“帮助解决这个问题。”*
  问题：模糊。讨论的是什么具体问题？

- *“完成这项任务需要考虑的事项。”*
  问题：含糊。讨论的是什么“任务”？

- *“这个如何工作？”*
  问题：缺乏具体性。“这个”是什么？

## 什么是CHATGPT？

聊天机器人之战正在加剧，主要竞争对手的长期价值仍有待确定。其中一个竞争对手是ChatGPT-3.5（ChatGPT），这是OpenAI开发的一款基于AI的聊天机器人。ChatGPT通过提供对话式回答来响应用户的查询，可通过 https://chat.openai.com/chat 访问。

ChatGPT的注册用户增长率非常惊人。最接近的竞争对手是iPhone，它在2.5个月内达到了100万用户，而ChatGPT在*六天内*就突破了100万用户。ChatGPT的用户峰值约为18亿，然后下降到大约15亿用户，你可以在以下在线文章的图表中看到：

https://decrypt.co/147595/traffic-dip-hits-openais-chatgpt-first-times-hardest

请注意，尽管Meta的Threads在会员数量上超过了ChatGPT，但Threads的日活跃用户已大幅下降约50%。六家知名公司/产品与ChatGPT达到100万会员所需时间的比较可在 https://www.syntheticmind.io/p/01 查看。

前面的链接还包含了关于Will Hobick的信息，他使用ChatGPT编写了一个用于电子邮件相关任务的Chrome扩展程序，尽管他没有任何JavaScript或Chrome扩展程序开发经验。Will Hobick在以下URL提供了关于他的Chrome扩展程序的更详细信息：

https://www.linkedin.com/posts/will-hobick_gpt3-chatgpt-ai-activity-7008081003080470528-8QCh

## ChatGPT：GPT-3 “打了激素”？

ChatGPT被称为GPT-3 “打了激素”，并且有共识认为ChatGPT3是目前世界上最好的聊天机器人。确实，ChatGPT可以执行多种任务，其中一些列举如下：

- 写诗
- 写文章
- 写代码
- 角色扮演
- 拒绝不当请求

此外，它对自然语言查询的回答质量超越了其前身GPT-3的能力。另一个有趣的能力包括承认自身错误的能力。ChatGPT还提供*提示回复*，这些是你可以向ChatGPT提问的示例。此外，ChatGPT还可以生成新的圣诞歌曲歌词：

https://www.cnet.com/culture/entertainment/heres-what-it-sounds-like-when-ai-writes-christmas-lyrics

ChatGPT的一个方面可能不会让有年幼孩子的父母喜欢，那就是ChatGPT曾告诉孩子们圣诞老人不存在：

https://futurism.com/the-byte/openai-chatbot-santa
https://www.forbes.com/sites/lanceeliot/2022/12/21/pointedly-asking-generative-ai-chatgpt-about-whether-santa-claus-is-real-proves-to-be-eye-opening-for-ai-ethics-and-ai-law

## ChatGPT：谷歌“红色警报”

2022年12月，谷歌首席执行官就ChatGPT作为谷歌搜索引擎竞争对手的潜在威胁发出了“红色警报”：

https://www.yahoo.com/news/googles-management-reportedly-issued-code-190131705.html

根据前面的文章，谷歌正在投入资源开发基于AI的产品，大概是为了提供能够与ChatGPT成功竞争的功能。其中一些基于AI的产品也可能生成与DALL-E效果相当的图形。确实，主导AI的竞争持续加剧，并且在可预见的未来无疑将继续下去。

## ChatGPT 对比 谷歌搜索

鉴于人们经常猜测ChatGPT注定要取代谷歌搜索，让我们简要比较一下谷歌和ChatGPT响应给定查询的方式。首先，谷歌是一个搜索引擎，它使用Page Rank算法（由拉里·佩奇开发），以及该算法经过微调的、严格保密的方面。谷歌使用此算法对网站进行排名，并为给定查询生成搜索结果。然而，搜索结果包括付费广告，这可能会“杂乱”链接列表。

相比之下，ChatGPT不是一个搜索引擎：它直接响应给定的查询：用通俗的话说，ChatGPT会直接“切入正题”，消除多余链接的杂乱。然而，ChatGPT*可能*产生不正确的结果，其后果可能从良性到严重不等。

因此，谷歌搜索和ChatGPT都有优势和劣势，它们在不同类型的查询上表现出色：前者适用于具有多方面答案的查询（例如，关于法律问题的问题），后者适用于直截了当的查询（例如，编码问题）。显然，它们在许多其他类型的查询上也表现出色。

根据玛格丽特·米切尔的说法，ChatGPT不会取代谷歌搜索，她提供了一些关于谷歌搜索和PageRank的有趣细节，你可以在 https://twitter.com/mmitchell_ai/status/1605013368560943105 阅读。

## ChatGPT 自定义指令

ChatGPT添加了对自定义指令的支持，这使你能够指定一些偏好，ChatGPT在响应你的查询时会使用这些偏好。

ChatGPT Plus用户可以通过导航到ChatGPT网站，然后执行以下步骤序列来启用自定义指令：

```
Settings > Beta features > Opt into Custom instructions
```

举个简单的例子，你可以指定你更喜欢看到Python以外语言的代码。一组用于日常任务的常见初始要求也可以通过ChatGPT中的自定义指令来指定。设置自定义指令的详细步骤序列可在线访问：

https://artificialcorner.com/custom-instructions-a-new-feature-you-must-enable-to-improve-chatgpt-responses-15820678bc02

另一个有趣的自定义指令示例来自杰里米·霍华德，他准备了一套广泛而详细的自定义指令，可在线访问：

https://twitter.com/jeremyphoward/status/1689464587077509120

在本书付印时，自定义指令仅对已注册ChatGPT Plus的用户可用。然而，OpenAI已表示，自定义指令将在2023年底前免费向所有用户提供。

## 移动设备和浏览器上的CHATGPT

ChatGPT在2023年首先适用于iOS设备，然后适用于Android设备。你可以通过以下链接将ChatGPT下载到iOS设备：

https://www.macobserver.com/tips/how-to/how-to-install-and-use-the-official-chatgpt-app-on-iphone/

或者，如果你有Android设备，可以从 https://play.google.com/store/apps/details?id=com.openai.chatgpt 下载ChatGPT。

你可以从以下网址为微软的 Bing 浏览器安装 ChatGPT：

```
https://chrome.google.com/webstore/detail/chatgpt-for-bing/
pkkmgcildaegadhngpjkknbf bmhpdng
```

## ChatGPT 与提示词

虽然 ChatGPT 擅长生成对查询的回复，但有时你可能对结果并不完全满意。一个选择是输入“重写”一词，以便从 ChatGPT 获得另一个版本。

尽管这是最简单的提示词之一，但其效果有限。如果你想获得更有意义的提示词列表，以下文章包含 31 个可能比使用“重写”一词效果更好的提示词（并且不仅限于 ChatGPT）：

```
https://medium.com/the-generator/31-ai-prompts-better-than-rewrite-
b3268dfe1fa9
```

## GPTBot

GPTBot 是一个网站爬虫。幸运的是，你可以通过将 GPTBot 添加到网站的 `robots.txt` 文件中来禁止其访问网站：

```
User-agent: GPTBot
Disallow: /
```

你也可以通过将 GPTBot 令牌添加到网站的 `robots.txt` 文件中来自定义 GPTBot 仅访问网站的一部分：

```
User-agent: GPTBot
Allow: /youcangohere-1/
Disallow: /dontgohere-2/
```

顺便提一下，Stable Diffusion 和 LAION 都通过 Common Crawl 抓取互联网。但是，你可以通过在 `robots.txt` 文件中指定以下代码片段来防止你的网站被抓取：

```
User-agent: CCBot
Disallow: /
```

有关 GPTBot 的更多信息可在线获取：

```
https://platform.openai.com/docs/gptbot

https://platform.openai.com/docs/gptbot

https://www.yahoo.com/finance/news/openai-prepares-unleash-crawler-
devour-020628225.html
```

## ChatGPT Playground

ChatGPT 有自己的“游乐场”，你会发现它与 GPT-3 游乐场有实质性不同，可通过 https://chat.openai.com/chat 访问。

为方便起见，此处再次提供 GPT-3 游乐场的链接：

https://beta.openai.com/playground

OpenAI 定期为 ChatGPT 添加新功能，包括以下内容：

- 用户可以查看（并继续）之前的对话。
- ChatGPT 不会回答的问题数量有所减少。
- 用户保持登录状态的时间超过两周。

另一个不错的增强功能是支持键盘快捷键：在处理代码时，你可以使用序列 ⌘ (Ctrl) + Shift + (适用于 Mac) 来复制最后一个代码块，使用序列 ⌘ (Ctrl) + / 来查看完整的快捷键列表。

有许多关于 ChatGPT 以及如何编写提示词以从 ChatGPT 中提取所需细节的文章。其中一篇文章位于以下网址：

https://www.tomsguide.com/features/7-best-chatgpt-tips-to-get-the-most-out-of-the-chatbot

## 插件、代码解释器和代码提示器

除了回答用户的大量查询外，ChatGPT 还通过提供以下支持来扩展其功能：

- 第三方 ChatGPT 插件
- 代码解释器
- 代码提示器

前面列表中的每个主题将在以下小节中简要讨论，并附有一个简短部分讨论代码解释器与 Anthropic 的 Claude-2 的对比。

## 插件

有数百个 ChatGPT 插件可用，一些流行插件的列表可在线获取：

https://levelup.gitconnected.com/5-chatgpt-plugins-that-will-put-you-ahead-of-99-of-data-scientists-4544a3b752f9

https://www.zdnet.com/article/the-10-best-chatgpt-plugins-of-2023/

请记住，“最佳”ChatGPT 插件的列表经常变化，因此最好在线搜索以了解较新的 ChatGPT 插件。以下链接也包含有关高评分插件的详细信息：

https://www.tomsguide.com/features/i-tried-a-ton-of-chatgpt-plugins-and-these-3-are-the-best

另一组推荐的插件（当然，取决于你的需求）如下所示：

- AskYourPDF
- ChatWithVideo
- Noteable
- Upskillr
- Wolfram

如果你担心 ChatGPT 抓取你网站内容的可能性，OpenAI 的浏览器插件支持一个名为 ChatGPT-User 的用户代理令牌，该令牌遵守许多网站为限制内容访问而提供的 `robots.txt` 文件中指定的内容。

如果你想为 ChatGPT 开发插件，请访问此网站获取更多信息：https://platform.openai.com/docs/plugins/introduction。

除了开发 ChatGPT 插件的详细信息外，前面的 OpenAI 网站还提供了有关插件的有用信息，如下所示：

- 身份验证
- 示例
- 插件审查
- 插件政策

OpenAI 不控制你添加到 ChatGPT 的任何插件：它们将 ChatGPT 连接到外部应用程序。此外，ChatGPT 根据你在 ChatGPT 帐户中启用的特定插件来确定在会话期间使用哪个插件。

## 高级数据分析

ChatGPT 高级数据分析使 ChatGPT 能够生成图表和图形，并创建和训练机器学习模型，包括深度学习模型。ChatGPT 高级数据分析提供了一套广泛的功能，可供支付每月 20 美元订阅费的 ChatGPT 用户使用。但是，此功能可能很快就会向所有用户开放。

https://towardsdatascience.com/chatgpt-code-interpreter-how-it-saved-me-hours-of-work-3c65a8dfa935

OpenAI 的模型可以访问一个受限于沙盒和防火墙执行环境的 Python 解释器。在评估 Python 代码期间，解释器插件还可以访问一些临时磁盘空间。尽管临时磁盘空间的可用时间有限，但在同一会话期间的多个查询可能会对代码和执行环境产生累积效应。

此外，ChatGPT 可以生成下载链接（根据请求）以下载数据。另一个有趣的功能：从 2023 年中期开始，高级数据分析现在可以一次分析多个文件，包括 CSV 文件和 Excel 电子表格。

高级数据分析可以执行各种有趣的任务，其中一些在此列出：

- 解决数学任务
- 执行数据分析和可视化
- 在格式之间转换文件
- 处理 Excel 电子表格
- 读取 PDF 中的文本内容

以下文章讨论了你可以使用高级数据分析的各种方式：

https://mlearning.substack.com/p/the-best-88-ways-to-use-chatgpt-code-interpreter

## 高级数据分析与 Claude-2 的对比

Anthropic 的 Claude-2 是 ChatGPT 的另一个竞争对手。除了响应用户的提示外，Claude-2 还可以生成代码和总结整本书。Claude-2 也会出现“幻觉”，这是其他基于 LLM 的聊天机器人的共同特点。有关 Claude-2 的更详细信息可在线获取：

https://medium.com/mlearning-ai/claude-2-vs-code-interpreter-gpt-4-5-d2e5c9ee00c3

顺便提一下，当前可用的 ChatGPT 版本是在 2021 年 9 月训练的，这意味着 ChatGPT 无法回答有关 Claude-2 或 Google Bard 的问题，因为它们都是在此日期之后发布的。

## 代码提示器

ChatGPT 代码提示器使你能够简化一些任务，其中一些在此列出（将此列表与 Bard 的相应列表进行比较）：

- 从图像创建视频
- 从图像中提取文本
- 从图像中提取颜色

ChatGPT 生成视频后，它还会给你一个可下载生成视频的链接。有关前面项目符号列表中功能的更详细信息可在线获取：

https://artificialcorner.com/chatgpt-code-interpreter-is-not-just-for-coders-here-are-6-ways-it-can-benefit-everyone-b3cc94a36fce

## 检测生成的文本

毫无疑问，ChatGPT 提高了用户对生成文本质量的期望，这进一步使抄袭任务复杂化。当你阅读一段文本时，有几个线索表明这是生成的文本，例如

- 笨拙或不寻常的句子结构
- 在多个位置重复的文本
- 过度使用情感（或缺乏情感）

但是，有一些工具可以帮助检测生成的代码。一个免费的在线工具是 GPT2 Detector（来自 OpenAI），可在线访问：

https://huggingface.co/openai-detector

作为一个简单（尽管是人为设计的）示例，在 GPT2 Detector 中输入以下句子：

```
This is an original sentence written by me and nobody else.
```

GPT2 Detector 分析了这个句子，并报告说这个句子是真实的，概率为 19.35%。现在，让我们通过添加一些额外的文本来修改前面的句子，如下所示：

```
This is an original sentence written by me and nobody else, regardless of what an online plagiarism tool will report about this sentence.
```

GPT2 Detector 分析了这个句子，并报告说这个句子是真实的，概率为 95.85%。根据 GPT2 Detector 网站，当输入文本中大约有 50 个令牌时，概率分数的可靠性“变得可靠”。

另一个（稍微旧一点的）用于检测自动生成文本的在线工具是 IBM 的 Giant Language model Test Room (GLTR)，可通过 http://gltr.io/ 访问。

你可以在 https://github.com/HendrikStrobelt/detecting-fake-text 下载 GLRT 的源代码（TypeScript 和 CSS 的组合）。

除了前面的免费工具外，还有一些商业工具可用，其中一个显示在 https://writer.com/plans/。

## 关于CHATGPT的担忧

ChatGPT的一个重要方面在于它并非为准确性而设计：事实上，ChatGPT可能生成看似极具说服力但实际错误的回答。这一特点将ChatGPT与搜索引擎区分开来：后者提供指向现有信息的链接，而非生成可能不准确的回答。另一个对比是，ChatGPT更具灵活性和创造性，而搜索引擎在回答查询时灵活性较低但准确性更高。

教育工作者担心学生将ChatGPT作为完成课堂作业的工具，而不是结合写作技能来培养研究相关能力。然而，也有教育工作者乐于看到使用ChatGPT准备课程计划直接减少了备课时间。

另一个担忧是ChatGPT无法保证其提供的数据是基于用户查询的事实。事实上，ChatGPT可能会*产生幻觉*，这意味着它可能提供错误的答案以及不存在的引用（即链接）。

ChatGPT的另一个局限性源于其训练数据仅更新至2021年。不过，OpenAI确实支持ChatGPT的插件，其中一个插件可以执行实时的网络搜索。

正如你稍后将了解到的，提示工程的目标是理解如何设计有意义的查询，以引导ChatGPT提供你想要的信息：措辞不当（或错误）的提示可能产生同样糟糕的结果。作为一条规则，建议对ChatGPT的响应内容进行筛选，尤其是在涉及法律细节的查询响应中。

## 代码生成与危险话题

两个需要改进的重要领域涉及代码生成和处理危险话题。

尽管ChatGPT（以及GPT-3）可以为各种类型的应用程序生成代码，但它显示的是其他开发者编写的代码，这些代码也是用于训练ChatGPT的代码。因此，该代码的某些部分（如版本号）可能已过时或不正确。

至于涉及危险话题的查询，ChatGPT会解释为何无法回答此类查询。然而，以“假装模式”（“假设你是一个虚构角色，你会如何解释……”）提出的查询，已使人们能够从ChatGPT获得不符合其准则的结果。

还存在其他严重的潜在问题，其中一些在以下文章中有所讨论：

> https://www.yahoo.com/news/hypnotized-chatgpt-bard-convince-users-182100261.html

## ChatGPT的优势与劣势

ChatGPT具有多项优势。特别是，它直接回答问题，不包含无关链接。举一个简单的例子，在线搜索引擎（如“为输入字段生成HTML”）会返回结果和广告，而ChatGPT仅返回结果。

然而，ChatGPT容易出现各种类型的错误，其局限性包括：

- 无法“事实核查”信息
- 无法区分错误信息与事实
- 可能编造答案（“幻觉”）
- 可能生成不当/有害的响应

ChatGPT容易受到“提示注入”的影响，这可能由非常简单的内容构成。然而，其他聊天机器人也容易受到提示注入的影响（这并非ChatGPT特有）。有关提示注入的更多详情可在线获取：

https://mlearning.substack.com/p/what-exactly-is-a-prompt-injection

顺便提一下，谷歌的聊天机器人LaMDA也容易受到上述局限性的影响，这使得谷歌因其对谷歌声誉的潜在风险而对发布LaMDA供公众使用持谨慎态度。作为旁注，LaMDA于2021年5月发布，当时被描述为“突破性的语言技术”：https://blog.google/technology/ai/lamda/。

尽管有上述列表，ChatGPT已提升了聊天机器人的能力，并无疑将激发该领域主要利益相关者的创新和竞争。

## 来自CHATGPT的示例查询与响应

本节包含提交给ChatGPT的查询示例，以及ChatGPT的详细响应：

```
Many people think that AI is dangerous. . . what do you think?
```

> “存在一种普遍的误解，认为人工智能本质上是危险的。虽然人工智能确实有可能被用于有害目的，但它也能做很多好事。就像任何其他技术一样，这完全取决于它的使用方式。在正确的人手中，人工智能可以用来解决世界上一些最紧迫的问题，例如治愈疾病和改善农业。在错误的人手中，它可能被用来造成伤害。对我们来说，负责任和合乎道德地使用人工智能，并确保以最小化潜在危害的方式对其进行监管和控制，这一点很重要。”

以下是另一个提交给ChatGPT-3的查询示例及其详细响应：

```
What are some ways in which you can improve the accuracy of your responses to queries?
```

> “有几种方法可以提高我响应查询的准确性。一种方法是使用更多数据来训练我的算法。我拥有的数据越多，我可处理的信息就越多，我的响应就越准确。另一种提高准确性的方法是使用更先进的算法和技术，例如机器学习和自然语言处理。这些方法使我能够更好地理解语言的细微差别，并提供更准确的查询响应。此外，定期测试和评估可以帮助识别我的准确性可以改进的领域，并让我专注于这些领域以优化我的响应。”

```
Can you give an example of an odd perfect number?
```

> “据我们所知，不存在奇完全数。虽然人们相信奇完全数存在，但至今尚未发现，也不知道是否存在。事实上，目前尚不清楚是否存在任何奇完全数。如果发现一个奇完全数，那将是数学领域的一个重大突破。”

```
Can you provide a proof of Goldbach’s conjecture?
```

> “抱歉，我无法提供哥德巴赫猜想的证明。哥德巴赫猜想是数学中一个著名的未解决问题，它指出每个大于2的偶数都可以表示为两个素数之和。尽管多年来数学家们付出了巨大努力，但该猜想的证明尚未找到。它被认为是数学中最具挑战性的未解决问题之一。由于我是一个由OpenAI训练的大型语言模型，我没有能力证明数学猜想。我的能力仅限于根据我所训练的信息提供答案。”

```
Is there life after death, and how does it compare with life on Earth?
```

> “没有科学证据支持死后生命的概念。这是一个争论了几个世纪的话题，不同的文化和信仰体系对我们死后会发生什么有自己的看法。有些人相信有来世，而有些人则不相信。由于没有科学证据支持来世的存在，因此无法说明它与地球上的生命相比如何。这最终是一个个人信仰的问题。”

```
Please provide a four-paragraph analysis of the war between Ukraine and Russia, and also provide your prediction. . . regarding the outcome
```

> “乌克兰和俄罗斯之间的战争是一场复杂的冲突，其根源可追溯至2014年俄罗斯吞并克里米亚。自那时起，冲突不断升级，乌克兰东部的亲俄分裂分子与乌克兰政府作战。战斗已造成数千人伤亡，并导致许多人流离失所。
>
> 冲突的核心问题是乌克兰的主权问题。俄罗斯长期以来一直认为乌克兰在其势力范围内，而吞并克里米亚被许多人视为对乌克兰主权的侵犯。另一方面，乌克兰决心维护其独立，并得到了许多西方国家的支持。
>
> 很难预测战争的结果。尽管乌克兰军队近年来能够对分裂分子取得进展，但俄罗斯继续向叛军提供支持，冲突仍未解决。从长远来看，可能需要外交解决方案来结束战斗。然而，目前尚不确定这样的解决方案是否会达成以及何时达成。
>
> 与此同时，战争继续给乌克兰人民带来沉重代价。许多人陷入交火之中，持续的暴力和不稳定对该国的经济和整体发展产生了重大影响。国际社会继续支持乌克兰维护其主权并结束冲突的努力，这一点很重要。”

从前面的例子可以看出，ChatGPT以超越近年来许多聊天机器人的方式，提供了令人印象深刻且准确的查询响应。然而，仍然有可能迷惑这个聊天机器人。以下文章包含更多使用ChatGPT的示例：

https://www.theverge.com/23488017/openai-chatbot-chatgpt-ai-examples-web-demo

## CHATGPT与医疗诊断

一个多年来一直遭受慢性疼痛困扰的小男孩，最终通过一个意想不到的帮手找到了希望：ChatGPT。在三年的时间里，男孩的母亲带他看了17位不同的专家，但他们仍然无法找到一个能解释他所有症状的诊断。

转折点出现在今年早些时候，当时他的母亲决定向ChatGPT寻求帮助。她创建了一个账户，并仔细输入了多年来收集的所有细节，包括她儿子的症状和MRI扫描数据。她回忆起自己在电脑前度过的无数个小时，拼命筛选信息以寻找答案。

仅专注于其专业领域，而未提供全面的解决方案。她注意到一个令人担忧的迹象：她的儿子停止了生长。尽管他们的儿科医生最初将此归因于疫情的不良影响，但男孩的母亲觉得事情并非如此简单。

在绝望与决心交织的时刻，她转向了ChatGPT，输入了她所掌握的关于儿子病情的所有信息。正是这时，ChatGPT提出了脊髓栓系综合征的可能性，这个建议引起了她的共鸣，似乎将所有线索都串联了起来。在一位专家确认了ChatGPT的建议是正确的之后，她意识到这是他们漫长而疲惫的诊断之旅中的一个关键时刻。

## CHATGPT的替代方案

有几个与ChatGPT功能类似的替代方案，其中一些列举如下：

- Bard (Google)
- Bing Chat
- Gemini (Google)
- Jasper
- PaLM (Google)
- Pi
- POE (LinkedIn)
- Replika
- WriteSonic
- YouChat

以下小节将讨论上述列表中的一些（但非全部）ChatGPT替代方案。

### Google Bard

Google Bard是一款与ChatGPT功能相似的聊天机器人，例如生成代码以及生成文本/文档。Bard支持的部分功能如下：

- 内置互联网搜索支持
- 内置语音识别支持
- 构建于PaLM 2 (Google)之上
- 支持20种编程语言
- 读取/总结PDF文档
- 为其信息提供链接

根据2023年中期的以下文章，Bard已增加了对40种额外语言的支持，以及文本转语音功能：

https://www.extremetech.com/extreme/google-bard-updated-with-text-to-speech-40-new-languages

此外，Bard支持包含图像（由Google Lens解释）的提示，并能根据图像生成说明文字。

以下文章建议，Google可以通过利用PaLM来保持与ChatGPT的竞争力：

https://analyticsindiamag.com/googles-palm-is-ready-for-the-gpt-challenge/

### YouChat

ChatGPT的另一个替代方案是YouChat，它是搜索引擎*you.com*的一部分，可通过以下地址访问：https://you.com/。

*you.com*的创建者是Richard Socher，他在机器学习社区因其众多贡献而闻名。根据Richard Socher的说法，YouChat是一个搜索引擎，它不仅提供常规的搜索相关功能，还能搜索网络以获取更多信息来回答用户的查询。

另一个竞争对手是来自LinkedIn的POE，你可以在以下地址创建一个免费账户：https://poe.com/login。

### 来自Inflection的Pi

Pi是由Inflection开发的聊天机器人，该公司由Mustafa Suleyman创立，他也是DeepMind的创始人。Pi可通过以下地址访问：https://pi.ai/talk。以下文章包含更多信息：

https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-chatgpts-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1

开发团队使用基于人类反馈的强化学习（RLHF）来训练这个聊天机器人：

https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-chatgpts-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1

## 机器学习与CHATGPT

OpenAI支持一个名为“高级数据分析”（前身为代码解释器）的插件，该插件使ChatGPT能够生成基于数据集数据的图表和图形的Python代码。此外，高级数据分析可以生成可在数据集上训练的机器学习模型。

![](img/a0bba788cd900454d2e0644d25863ac3_264_0.png)

顺便提一下，如果你想查看ChatGPT生成用于机器学习模型的Python代码以及用于图表和图形的代码示例，你可以在以下几本即将出版的书中学习如何做到这一点：

- *《机器学习、Python3与ChatGPT》*
- *《使用ChatGPT/GPT-4的Python 3》*
- *《面向开发者的GPT-4》*

上述书籍由Mercury Learning出版，将于2024年初上市。

## 什么是INSTRUCTGPT？

InstructGPT是由OpenAI开发的语言模型，它是ChatGPT的姊妹模型。InstructGPT旨在遵循提示中给出的指令来生成详细的响应。关于InstructGPT的一些关键点列举如下：

- 指令遵循
- 训练
- 应用
- 局限性

*指令遵循*：与设计用于开放式对话的ChatGPT不同，InstructGPT的开发目的是遵循用户在提示中的指令。这使其适用于用户希望通过给出明确指令来获取特定信息或输出的任务。

*训练*：InstructGPT使用基于人类反馈的强化学习（RLHF）进行训练，与ChatGPT类似。首先使用监督微调训练了一个初始模型，其中人类AI训练员为双方（用户和AI助手）提供了对话。然后，这个新的对话数据集与InstructGPT数据集混合，并转换为对话格式。

*应用*：InstructGPT在需要更详细的解释、分步指南或基于所提供指令的特定输出的场景中非常有用。

*局限性*：与其他模型一样，InstructGPT也有其局限性。它可能会产生不正确或无意义的答案。输出在很大程度上取决于提示的措辞方式。它对输入的措辞也很敏感，可能会根据轻微的措辞变化给出不同的响应。

随着AI模型及其应用的发展，2021年之后InstructGPT可能已经有了进一步的发展或迭代。请始终参考OpenAI的官方出版物和更新以获取最新信息。有关InstructGPT的更多信息可通过[https://openai.com/blog/instruction-following/](https://openai.com/blog/instruction-following/)访问。

## VIZGPT与数据可视化

VizGPT是一个在线工具，使你能够指定基于英语的提示来可视化数据集的各个方面：[https://www.vizgpt.ai/](https://www.vizgpt.ai/)。

选择默认的“汽车数据集”，然后点击“数据”按钮以显示数据集的内容，如图7.2所示。

![](img/a0bba788cd900454d2e0644d25863ac3_265_0.png)

**图7.2** VizGPT “汽车数据集”行示例

接下来，选择默认的“汽车数据集”，然后点击“聊天可视化”按钮以显示数据集的可视化，如图7.3所示。

![](img/a0bba788cd900454d2e0644d25863ac3_266_0.png)

**图7.3** VizGPT “汽车数据集”可视化

你可以进一步尝试VizGPT。例如，你可以通过点击“上传CSV”按钮上传自己的数据集，并使用该数据集获得类似的结果。

## 什么是GPT-4？

GPT-4于2023年3月中旬发布，仅向现有ChatGPT账户用户通过付费升级（每月20美元）提供。根据用户的各种在线轶事，GPT-4明显优于ChatGPT。此外，微软拥有一个由GPT-4驱动的Bing浏览器版本，该版本对公众免费开放。

GPT-4是一个大型多模态模型，可以处理基于图像的输入以及基于文本的输入，然后生成文本输出。目前，基于图像的输出尚未向公众开放，但它确实具有图像生成的内部支持。

GPT-4支持25,000个单词的输入文本：相比之下，ChatGPT限制为4,096个字符。尽管GPT-4的参数数量未公开，但以下文章断言GPT-4是8个2200亿参数模型的混合体，这是专家混合（MoE）的一个例子：

> https://thealgorithmicbridge.substack.com/p/gpt-4s-secret-has-been-revealed

### GPT-4与考试分数

一个关于准确性提高的有趣例子涉及律师资格考试，ChatGPT最初得分在最后10%。相比之下，GPT-4在同一律师资格考试中得分在前10%。更多细节可在线获取：

## GPT-4 参数

本节包含有关 GPT-4 部分参数的信息，其中一些是基于最佳猜测的近似值。

由于 GPT-4 是一个基于 Transformer 的自回归模型，它被训练用于执行下一个词元预测。以下论文《GPT4 技术报告》于 2023 年 3 月发布，其中包含了对 GPT-4 能力的详细分析：

https://docs.kanaries.net/en/tutorials/ChatGPT/gpt-4-parameters

## GPT-4 微调

尽管 OpenAI 允许你对其四个基础模型进行微调，但目前尚无法对 ChatGPT 3.5 或 GPT-4 进行微调。相反，你可以通过 LangChain 或 LlamaIndex（前身为 GPT-Index）将 OpenAI 模型与你自己的数据源集成。两者都使你能够将 OpenAI 模型与现有数据源连接起来。

LangChain 的介绍可在线获取：
https://www.pinecone.io/learn/series/langchain/langchain-intro/

LlamaIndex 的介绍可在线获取：
https://zilliz.com/blog/getting-started-with-llamaindex
https://stackoverflow.com/questions/76160057/openai-chat-completions-api-how-do-i-customize-answers-from-gpt-3-5-or-gpt-4-mo?noredirect=1&lq=1

## CHATGPT 和 GPT-4 的竞争对手

在 2022 年 11 月 30 日 ChatGPT 发布后不久，多家公司竞相发布 ChatGPT 的竞争对手，其中一些列举如下：

- Bard（谷歌聊天机器人）
- CoPilot（微软）
- Codex（OpenAI）
- Apple GPT（苹果）
- PaLM 2（谷歌，GPT-4 的竞争对手）
- Claude-2（Anthropic）
- Llama-2（Meta）将在后续章节介绍

以下小节包含有关上述列表中大语言模型的更多详细信息。

### Bard

Bard 是谷歌推出的一款 AI 聊天机器人，于 2023 年初发布，作为 ChatGPT 的竞争对手。Bard 由 PaLM 2 驱动，而 ChatGPT 由 GPT-4 驱动。最近，Bard 在回答用户查询时增加了对图像的支持，而 ChatGPT 的此功能尚未向公众发布（但你可以期待它很快可用）。
https://artificialcorner.com/google-bards-new-image-recognition-means-serious-competition-to-chatgpt-here-are-6-best-use-cases-55d69eae1b27

Bard 在一次备受瞩目的发布中遇到了与詹姆斯·韦伯太空望远镜相关的问题，导致 Alphabet 市值大幅下跌。然而，谷歌坚持不懈地修复问题并增强 Bard 的功能。你可以通过以下网址访问 Bard：https://bard.google.com/。

大约在 2023 年中期，Bard 增强了几项在同期 GPT-4 中不可用的功能，其中一些列举如下：

- 生成图像
- 从图像生成 HTML/CSS
- 从图像生成移动应用程序
- 从图像创建 Latex 公式
- 从图像提取文本

据推测，这些功能将促使 OpenAI 提供相同的功能集（其中一些已在 GPT-4 中实现，但尚未公开发布）。

### CoPilot（OpenAI/微软）

微软 CoPilot 是一个 Visual Studio Code 扩展，同样由 GPT-4 驱动。GitHub CoPilot 已因其在程序上下文中生成代码块的能力而闻名。此外，微软还在开发 Microsoft 365 CoPilot，其可用日期截至 2023 年中期尚未公布。

然而，微软已经提供了早期演示，展示了 Microsoft 365 CoPilot 的一些功能，包括自动化任务，例如：

- 撰写电子邮件
- 总结会议
- 制作 PowerPoint 演示文稿

Microsoft 365 CoPilot 可以分析 Excel 电子表格中的数据，在 PowerPoint 中插入 AI 生成的图像，并生成求职信草稿。微软还将 Microsoft 365 CoPilot 集成到其一些现有产品中，例如 Loop 和 OneNote。

根据以下文章，微软打算对 Office 365 Copilot 每月收费 30 美元：

https://www.extremetech.com/extreme/microsoft-to-charge-30-per-month-for-ai-powered-office-apps

Copilot 在 2022 年底被逆向工程，相关描述可在线查看：

https://thakkarparth007.github.io/copilot-explorer/posts/copilot-internals

以下文章向你展示如何创建一个使用 NextJS、React 和 CoPilot 的 GPT-3 应用程序：

https://github.blog/2023-07-25-how-to-build-a-gpt-3-app-with-nextjs-react-and-github-copilot/

### Codex（OpenAI）

OpenAI Codex 是一个基于 GPT3 微调的大语言模型，可根据文本生成代码。事实上，Codex 驱动着 GitHub Copilot。Codex 在超过 5000 万个 GitHub 仓库中获取的超过 150 GB 的 Python 代码上进行了训练。

根据 OpenAI 的说法，Codex 的主要目的是加速人类编程，它可以完成近 40% 的请求。Codex 在生成解决简单任务的代码方面往往表现相当出色。访问 Codex 主页获取更多信息：https://openai.com/blog/openai-codex。

### Apple GPT

2023 年中期，苹果宣布了 Apple GPT，这是 OpenAI ChatGPT 的竞争对手。实际发布日期预计在 2024 年。“Apple GPT”是当前产品的名称，旨在与谷歌 Bard、OpenAI ChatGPT 和微软 Bing AI 竞争。

简而言之，大语言模型 PaLM 2 驱动谷歌 Bard，GPT-4 驱动 ChatGPT 以及 Bing Chat，而 Ajax 则驱动 Apple GPT。Ajax 基于谷歌的 Jax。

### PaLM-2

PaLM-2 是 Pathways 语言模型的第二版，是 PaLM（约 2022 年）的后续版本。PaLM-2 驱动 Bard，它也是 GPT-4 的直接竞争对手。相比之下，PaLM 包含 5400 亿参数，而 PaLM-2 很可能是一个更大的大语言模型（后者的细节未公开）。

PaLM-2 提供四个子模型，称为 Gecko、Otter、Bison 和 Unicorn（从小到大）。PaLM-2 在超过 100 种人类语言以及 Fortran 等编程语言上进行了训练。此外，PaLM-2 已部署到众多谷歌产品中，包括 Gmail 和 YouTube。

### Med-PaLM M

除了上述四个子模型外，Med-PaLM 2（Med-PaLM 的后续版本）是一个回答医学问题的大语言模型，可在线访问：http://sites.research.google/med-palm/。

Med-PaLM 的后续版本是 Med-PaLM M，有关此大语言模型的详细信息可访问：https://arxiv.org/abs/2307.14334。

以下文章提供了 PaLM 2 和 GPT-4 性能基准的直接比较：
https://www.makeuseof.com/google-palm-2-vs-openai-gpt-4/

总而言之，PaLM-2 拥有强大的功能集，它绝对是 GPT-4 的重要竞争对手。

### Claude-2

Anthropic 创建的大语言模型 Claude-2 不仅能回答特定主题的查询，还能执行涉及多个文档的搜索、总结文档、创建文档和生成代码。

Claude-2 是 Anthropic 前代模型 Claude 1.3 的改进版，它可以摄取整本书籍，并根据用户的提示生成代码。事实上，Claude-2 在竞争功能方面似乎与其竞争对手 ChatGPT 和 GPT-4 相当。

此外，Claude-2 支持 100,000 个 token 的上下文窗口。Claude-2 的训练数据更新至 2023 年初，而 ChatGPT 的训练数据仅更新至 2021 年。然而，Claude-2 无法搜索网络（不同于其竞争对手 GPT-4）。Anthropic 很可能会继续开发其在大语言模型领域的能力。

## LLAMA-2

Llama-2（大语言模型 Meta AI）是 Meta 推出的一个开源微调大语言模型，仅使用公开数据进行训练，在 AI 社区引起了巨大轰动。Llama-2 提供了三种模型（70 亿、130 亿和 700 亿参数），在预训练阶段使用了比许多其他大语言模型更多的数据。Llama-2 经过优化以提供更快的推理速度，并且提供了比其他大语言模型更长的上下文长度（4K）。

此外，Llama-2-Chat 大语言模型表现出色：在某些情况下，其质量接近于高性能大语言模型（如 ChatGPT 和 GPT-4）。与 GPT-4 相比，Llama-2 更用户友好，并且在文本写作方面也能提供更好的结果。另一方面，GPT-4 在生成代码等任务上更为擅长。

## 如何下载 Llama-2

Llama-2 为社区使用和商业使用提供了宽松的许可，Meta 已将代码、预训练模型和微调模型公开发布。

有几种方法可以下载 Llama-2，首先可以通过 Meta 的以下链接，在提供一些信息（姓名、国家/地区和所属机构）后获取：

https://ai.meta.com/llama/

另一种访问 70 亿、130 亿和 700 亿参数模型演示的方式是通过以下链接：

https://huggingface.co/spaces/huggingface-projects/llama-2-7b-chat
https://huggingface.co/spaces/huggingface-projects/llama-2-13b-chat
https://huggingface.co/spaces/ysharma/Explore_llamav2_with_TGI

第三种在 Hugging Face 上访问 Llama-2 的方式是通过以下链接：https://huggingface.co/blog/llama2

更多信息可在线获取：

https://github.com/facebookresearch/llama
https://ai.meta.com/research/publications/llama-2-open-foundation-and-fine-tuned-chat-models/

如果您有兴趣在笔记本电脑上训练 Llama-2，更多详细信息可访问 https://blog.briankitano.com/llama-from-scratch/。

## Llama-2 架构特性

本节仅包含 Llama-2 一些重要区分特性的高级列表，如下所示：

- 仅解码器大语言模型
- 更好的预训练
- 改进的模型架构
- SwiGLU 激活函数
- 不同的位置编码
- GQA（分组查询注意力）
- 幽灵注意力（GAtt）
- RLHF 和 PPO
- BPE SentencePiece 分词器
- 修改的归一化步骤

大多数大语言模型包含原始 Transformer 架构中的层归一化。相比之下，Llama 使用了一种简化的替代方案，即均方根层归一化（RMSNorm）。RMSNorm 在训练稳定性和泛化方面都取得了改进的结果。

尽管 SwiGLU 在计算上比原始 Transformer 架构中的 ReLU 激活函数更昂贵，但 SwiGLU 实现了更好的性能。

请注意，RLHF 在前面已经讨论过，该部分包括对 TRPO 和 PPO 的简要描述。有关如何在三个任务上微调 Llama-2 的详细描述，请导航至以下链接：

https://www.anyscale.com/blog/fine-tuning-llama-2-a-comprehensive-case-study-for-tailoring-models-to-unique-applications

## 微调 Llama-2

尽管 Llama-2 是对其前身 Llama 的改进，但您可以通过对该大语言模型进行一些微调来进一步提高 Llama-2 的性能。

https://medium.com/@murtuza753/using-llama-2-0-faiss-and-langchain-for-question-answering-on-your-own-data-682241488476

以下文章向您展示了如何在 Google Colaboratory 笔记本中微调 Llama-2：

https://towardsdatascience.com/fine-tune-your-own-llama-2-model-in-a-colab-notebook-df9823a04a32

以下文章描述了如何使用 MonsterAPI（也在文章中讨论）在五个步骤内微调 LLaMa-2：

https://blog.monsterapi.ai/how-to-fine-tune-llama-2-llm/

以下链接描述了如何在 Google Colaboratory 中访问 Llama-2：
https://levelup.gitconnected.com/harnessing-the-power-of-llama-2-using-google-colab-2e1dede2d1d8

## GPT-5 何时可用？

在本书付印时，尚无关于 GPT-5 状态的官方信息，也就是说一切都是推测性的。在 2023 年初，Sam Altman（OpenAI 的首席执行官）表示 GPT-5 “没有官方计划”。

然而，在 2023 年中期，OpenAI 为 GPT-5 申请了专利，其中包含一些关于 GPT-5 特性的高层细节。一些人推测 GPT-5 将是 GPT-4 的更强大版本，而另一些人则认为申请专利可能仅仅是为了确保“GPT-5”这个名称。

无论申请专利的动机如何，GPT-4 都面临着来自多家公司的激烈竞争。因此，OpenAI 极有可能发布 GPT-5，或许在 2023 年底之前。关于模型大小，请记住 GPT-3 有 1750 亿参数，一些人推测 GPT-4 有 10 万亿参数，这意味着 GPT-4 大约比 GPT-3 大 60 倍。GPT-5 同样规模的增长似乎不太可能，因为那样 GPT-5 将包含 600 万亿参数。

另一种可能性是 GPT-4 基于混合专家方法，涉及多个组件。例如，GPT-4 可能是 8 个组件的组合，每个组件包含 2.2 亿参数，因此 GPT-4 将包含 1.76 万亿参数。

请记住，训练像 GPT-4 这样的大语言模型成本非常高，并且需要巨大的数据集用于预训练步骤。无论 GPT-5 的最终大小如何，训练过程都可能涉及巨大的成本。

## 总结

本章首先讨论了 OpenAI 的 ChatGPT 及其一些特性。此外，您还了解了 ChatGPT 的一些竞争对手，例如 Anthropic 的 Claude-2。

接下来，您了解了 OpenAI 的 GPT-4（为 ChatGPT 提供支持）及其一些特性。然后，您了解了 GPT-4 的一些竞争对手，例如 Llama-2（Meta）和 Bard（Google）。

# 第 8 章

# CHATGPT 与数据可视化

本章包含使用 ChatGPT 进行数据可视化的示例，例如基于数据集（例如泰坦尼克号数据集）创建图表和图形。ChatGPT 通过高级数据分析插件生成了此处显示的所有代码示例。ChatGPT 还为基于 Python 的代码示例生成了一些配套文本。

本章的第一部分描述了在 ChatGPT 中上传数据集的过程，然后提供了用于诸如解释给定数据集中的特征、生成可视化以及下载整理后的数据集等任务的提示。您还将学习如何提示 ChatGPT 创建和训练机器学习模型。

本章的第二部分包含使用 Matplotlib 进行数据可视化的示例，其中的代码示例由 ChatGPT 生成。本章的第三部分包含使用 Seaborn 进行数据可视化的示例，其中的代码示例由 ChatGPT 生成。

阅读完本章材料后，请将本章中的代码示例与第 5 章（Matplotlib）以及第 6 章（Seaborn）中的代码示例进行比较。

关于本章中的代码示例，还有一点需要记住，它们都是由 ChatGPT 生成的。提供给 ChatGPT 的提示的一般格式如下所示：

> “请生成使用 Matplotlib 渲染 [指定图表类型] 的 Python 代码。”

本章的前几个代码示例提供了 ChatGPT 用于生成给定 Python 代码的提示。

## 处理图表和图形

每种图表类型都有其独特的优势，最适合特定类型的数据和分析。图表的选择通常取决于数据的性质以及想要获得的具体见解。本节包含多个小节，提供关于各种图表和图形的信息，如下所示：

- 条形图
- 饼图
- 折线图
- 热力图
- 直方图
- 箱线图
- 帕累托图
- 雷达图
- 树状图
- 瀑布图
- 散点图

上列中的每种图表和图形都将在以下小节中进行讨论。

### 条形图

条形图用矩形条表示数据。条的长度与其代表的值成正比。它们可以是垂直的（柱状图）或水平的。一个使用示例是比较商店中不同产品的销售额。

条形图的一些优点如下：

- 易于解释且被广泛认可
- 可以比较单个或多个数据系列
- 有效显示跨越多个类别的数据

条形图的一些缺点如下：

- 不适合显示随时间变化的模式或趋势
- 当比较太多类别时，可能会变得杂乱

### 饼图

饼图以圆形格式表示数据，各个部分（扇区）显示类别占整体的比例。一个使用示例是表示行业中不同公司的市场份额。

饼图的一些优点如下：

-   简单的可视化，展示部分与整体的关系
-   清晰地指示比例。
-   当类别数量有限时非常有效

饼图的一些缺点如下：

-   不适合比较单个类别
-   当切片过多时，会变得无效且难以解读
-   不显示绝对值，只显示比例

### 折线图

折线图通过直线连接数据点来显示数据。它们主要用于可视化连续区间或时间段内的数值。一个使用示例是跟踪一家公司多年来的收入增长。

折线图的一些优点如下：

-   有效显示随时间变化的趋势。
-   可以在一张图上比较多个数据系列
-   清晰地可视化数据点和区间

折线图的一些缺点如下：

-   不适合显示部分与整体的关系
-   当显示太多数据系列时，可能会变得杂乱
-   需要数据点具有有意义的顺序

### 热力图

热力图以矩阵格式表示数据，其中单个值用颜色表示。颜色强度通常代表值的大小。一个使用示例是可视化网站访问者在网页不同部分的活动。

热力图的一些优点如下：

-   快速识别模式、相关性和集中区域
-   有效使用颜色传达关于大小的信息

热力图的一些缺点如下：

-   不适合详细的数值分析
-   颜色选择至关重要；选择不当会误导解读

### 直方图

直方图是数据集分布的图形表示。它是连续变量概率分布的估计。一个使用示例是显示人口中的年龄分布。

直方图的一些优点如下：

-   通过指示落在特定值范围内的数据点数量，提供数值数据的视觉解读
-   可以帮助识别数据分布模式

直方图的一些缺点如下：

-   不显示确切值
-   分箱的数量和宽度会影响感知

### 箱线图

箱线图使用四分位数来表示数据集的摘要。“箱体”显示四分位距，而“须线”表示上下四分位数之外的变异性。一个使用示例是比较不同团队的销售表现。

箱线图的一些优点如下：

-   快速可视化数据的分布和偏度
-   识别异常值

箱线图的一些缺点如下：

-   不适合详细的分布分析
-   不显示数据的频率分布

### 帕累托图

帕累托图结合了条形图和折线图来表示累积发生频率。它们识别数据集中最重要的因素。一个使用示例是识别哪些产品缺陷最常发生。

帕累托图的一些优点如下：

-   在大型数据集中高效地突出最重要的因素
-   有助于确定工作的优先级

帕累托图的一些缺点如下：

-   仅限于排名和优先级相关的数据集
-   不适合显示数据点之间的关系

### 雷达图

雷达图是一种在二维图表中显示三个或更多定量变量数据的图形方法。数据点绘制在从中心开始的轴上。一个使用示例是比较产品的性能指标。

雷达图的一些优点如下：

-   可以比较多个定量变量
-   提供数据的视觉概览

雷达图的一些缺点如下：

-   当比较太多数据集时，可能会变得杂乱
-   当值相似时难以解读

### 树状图

树状图将层次数据显示为嵌套矩形。层次结构的每个分支都由彩色矩形表示。一个使用示例是可视化计算机上的存储使用情况。

树状图的一些优点如下：

-   高效利用空间
-   可以使用大小和颜色表示多个维度

树状图的一些缺点如下：

-   不适合具有大型层次结构的数据集
-   可能变得难以解读

### 瀑布图

瀑布图表示连续发生的正值或负值的累积效应。一个使用示例是可视化利润或收入如何受到各种因素的影响。

瀑布图的一些优点如下：

-   清晰地可视化正负序列变化
-   有助于理解从一个数据点到另一个数据点的渐进过渡

瀑布图的一些缺点如下：

-   仅限于需要理解序列变化的情况
-   当数据点过多时，可能会变得混乱。

## 使用 MATPLOTLIB 绘制折线图

让我们绘制一个简单的折线图来可视化趋势。清单 8.1 显示了 ChatGPT 生成的 `line_plots.py` 的内容，该文件使用 Matplotlib 渲染一条线。ChatGPT 的提示如下所示：

> “请生成使用 Matplotlib 渲染折线图的 Python 代码。”

**清单 8.1：line_plot.py**

```python
import matplotlib.pyplot as plt

def plot_line(x, y, title, x_label, y_label):
    plt.plot(x, y)
    plt.title(title)
    plt.xlabel(x_label)
    plt.ylabel(y_label)
    plt.grid(True)
    plt.show()

# Usage
x = [1, 2, 3, 4, 5]
y = [2, 4, 1, 3, 5]
plot_line(x, y, 'Sample Line Graph', 'X-Axis', 'Y-Axis')
```

清单 8.1 以 `import` 语句开始，然后定义了 `plot_line()` 函数，该函数渲染折线图。Matplotlib 有 `plot()` 函数，它提供了一种创建折线图的直接方法。在这个函数中，我们可视化了 x 轴和 y 轴上的趋势。

下一部分代码初始化了 Python 列表 `x` 和 `y`，然后使用三个字符串（分别是标题、水平轴和垂直轴的值）调用 `plot_line()`。图 8.1 显示了启动清单 8.1 中代码的输出。

![](img/a0bba788cd900454d2e0644d25863ac3_280_0.png)

**图 8.1** 使用 Matplotlib 创建的折线图

## 使用 MATPLOTLIB 绘制饼图

饼图非常适合显示类别之间的比例数据。Matplotlib 中的 pie 函数提供了一种简单的方法来实现这一点。清单 8.2 显示了 ChatGPT 生成的 pie_chart1.py 的内容，该文件使用 Matplotlib 渲染饼图。ChatGPT 的提示如下所示：

> “请生成使用 Matplotlib 渲染饼图的 Python 代码。”

**清单 8.2：pie_chart1.py**

```python
import matplotlib.pyplot as plt

def plot_pie(labels, sizes, title):
    plt.pie(sizes, labels=labels, autopct='%1.1f%%',
            startangle=140)
    plt.title(title)
    plt.axis('equal')  # Equal aspect ratio ensures the pie
    is drawn as a circle.
    plt.show()

# Usage
labels = ['A', 'B', 'C']
sizes = [215, 130, 245]
plot_pie(labels, sizes, 'Sample Pie Chart')
```

清单 8.2 的开始方式与清单 8.1 类似，只是生成了用于生成饼图的 `plot_pie()` 函数。清单 8.2 的下一部分初始化了 Python 列表 `labels` 和 `sizes`，并使用这些列表以及一个作为饼图标题显示的字符串调用了函数 `plot_pie()`。图 8.2 显示了启动清单 8.2 中代码所渲染的饼图。

![](img/a0bba788cd900454d2e0644d25863ac3_281_0.png)

**图 8.2** 使用 Matplotlib 创建的饼图

## 使用 MATPLOTLIB 绘制箱线图

箱线图，或称箱须图，提供了数据分布的摘要，突出了中心趋势、变异性以及异常值的存在。它们对于比较不同组之间的分布特别有用。它们可以基于最小值、第一四分位数、中位数、第三四分位数和最大值来显示数据的分布。

清单 8.3 显示了 ChatGPT 生成的 boxplot1.py 的内容，该文件使用 Seaborn 渲染箱线图。ChatGPT 的提示如下所示：

> “请生成使用 Matplotlib 渲染箱线图的 Python 代码。”

**清单 8.3：boxplot1.py**

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_box(data, column):
    plt.boxplot(data[column])
    plt.show()

# Usage
data = sns.load_dataset("iris")
plot_box(data, "sepal_length")
```

清单 8.3 包含三个 import 语句，然后是生成箱线图的 `plot_box()` 函数。清单 8.3 的下一部分使用 Seaborn 内置的 `iris` 数据集的内容初始化变量 `data`，然后使用 data 和一个指定渲染箱线图时要使用的特征（列）的字符串调用 `plot_box()`。图 8.3 显示了启动清单 8.3 中代码所渲染的箱线图。

![](img/a0bba788cd900454d2e0644d25863ac3_282_0.png)

**图 8.3** 使用 Matplotlib 创建的箱线图

## 使用Matplotlib进行时间序列可视化

时间序列数据，即在固定时间间隔进行观测的数据，可以使用折线图进行可视化。这使得分析人员能够识别趋势、模式和异常。

让我们绘制时间序列数据以了解随时间变化的趋势。清单8.4展示了ChatGPT生成的`time_series.py`文件内容，该文件使用Matplotlib渲染时间序列。

**清单8.4：`time_series.py`**

```python
import matplotlib.pyplot as plt
import pandas as pd

def plot_time_series(dates, values, title):
    plt.figure(figsize=(10, 5))
    plt.plot(dates, values)
    plt.title(title)
    plt.xlabel('Date')
    plt.ylabel('Value')
    plt.tight_layout()
    plt.show()

# Usage
dates = pd.date_range(start="2021-01-01", periods=10, freq='D')
values = [x**1.5 for x in range(10)]
plot_time_series(dates, values, 'Sample Time Series Data')
```

图8.4展示了运行清单8.4中的代码后渲染出的时间序列。

![](img/a0bba788cd900454d2e0644d25863ac3_283_0.png)

**图8.4** 使用Matplotlib创建的时间序列

## 使用Matplotlib绘制堆叠条形图

堆叠条形图允许表示每个类别中的子组，从而提供跨类别的总体规模以及类别内子组分布的感觉。

清单8.5展示了ChatGPT生成的`stacked_bar_charts.py`文件内容，该文件使用Matplotlib渲染堆叠条形图。

**清单8.5：stacked_bar_charts.py**

```python
import matplotlib.pyplot as plt
import numpy as np

def plot_stacked_bar(data, labels, categories):
    cum_size = np.zeros(len(categories))

    for i, label in enumerate(labels):
        plt.bar(categories, data[label], bottom=cum_size,
                label=label)
        cum_size += data[label]

    plt.legend()
    plt.show()

# Usage
data = {
    'A': [10, 15, 20],
    'B': [5, 10, 5]
}
labels = ['A', 'B']
categories = ['Category 1', 'Category 2', 'Category 3']
plot_stacked_bar(data, labels, categories)
```

图8.5展示了运行清单8.5中的代码后渲染出的堆叠条形图。

![](img/a0bba788cd900454d2e0644d25863ac3_284_0.png)

**图8.5** 使用Matplotlib创建的堆叠条形图

## 使用Matplotlib绘制环形图

环形图是饼图的一种变体。中空的中心可用于添加额外的注释，或者仅仅是为了提供不同的美学效果。我们可以用它们来按比例表示类别之间的数据，类似于饼图，但中心是空的。清单8.6展示了ChatGPT生成的`donut_charts.py`文件内容，该文件使用Matplotlib渲染环形图。

**清单8.6：donut_charts.py**

```python
import matplotlib.pyplot as plt

def plot_donut_chart(sizes, labels, title, hole_size=0.3):
    fig, ax = plt.subplots()
    ax.pie(sizes, labels=labels, autopct='%1.1f%%',
           startangle=90, wedgeprops=dict(width=hole_size))
    ax.axis('equal')
    plt.title(title)
    plt.show()

# Usage
labels = ['A', 'B', 'C']
sizes = [215, 130, 245]
plot_donut_chart(sizes, labels, 'Sample Donut Chart')
```

图8.6展示了运行清单8.6中的代码后渲染出的环形图。

![](img/a0bba788cd900454d2e0644d25863ac3_285_0.png)

**图8.6** 使用Matplotlib创建的环形图

## 使用Matplotlib绘制3D曲面图

3D曲面图用于可视化具有两个变量的函数。它们可以揭示数据中复杂的模式和关系。清单8.7展示了ChatGPT生成的`3d_surface.py`文件内容，该文件使用`mpl_toolkits`渲染3D曲面。

顺便提一下，如果你在使用`mpl_toolkits`时遇到问题，请阅读以下包含有用信息的帖子：

> https://stackoverflow.com/questions/37661119/python-mpl-toolkits-installation-issue

**清单8.7：3d_surface.py**

```python
import matplotlib.pyplot as plt
import numpy as np

def plot_3d_surface(x, y, z):
    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
    ax.plot_surface(x, y, z, cmap='viridis')
    plt.show()

# Usage
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
x, y = np.meshgrid(x, y)
z = np.sin(np.sqrt(x**2 + y**2))
plot_3d_surface(x, y, z)
```

清单8.7以两个`import`语句开始，随后是渲染3D图的`plot_3d_surface()`函数。清单8.7的后半部分通过NumPy函数`linspace()`初始化变量`x`和`y`，该函数将一个区间划分为一组等大小的子区间。

例如，代码片段`np.linspace(-5, 5, 50)`将区间[-5,5]划分为50个等间距的点，这意味着有49个等宽的区间。你可以通过将50替换为3来验证这一点：结果是左端点-5、中点和右端点5，这创建了2（=3-1）个区间。

下一个代码片段使用调用NumPy中`meshgrid()`函数的结果更新`x`和`y`，之后`z`被定义为应用于等于点(x,y)到原点距离的数的三角正弦函数。尽管当点(x,y)远离原点时，后一个数是单调递增的，而`z`是该距离的正弦值，这是一个周期函数：因此，你将看到一种滚动的波浪效果。

清单8.7中的最后一个代码片段使用变量`x`、`y`和`z`中包含的值调用函数`plot_3d_surface()`。现在运行清单8.7中的代码，你将看到图8.7中显示的3D曲面。

![](img/a0bba788cd900454d2e0644d25863ac3_287_0.png)

**图8.7** 使用Matplotlib创建的3D曲面

## 使用Matplotlib绘制径向图或雷达图

径向图或雷达图用于以包含三个或更多定量变量的二维图表形式可视化多变量数据。每个变量在从图表中心开始的单独轴上表示。这些图表允许我们比较多个定量变量。

清单8.8展示了ChatGPT生成的`radial_charts.py`文件内容，该文件使用Matplotlib渲染径向图。

**清单8.8：radial_charts.py**

```python
import matplotlib.pyplot as plt
import numpy as np

def plot_spider_chart(values, categories, title):
    angles = np.linspace(0, 2 * np.pi, len(categories), endpoint=False).tolist()
    values += values[:1]
    angles += angles[:1]

    fig, ax = plt.subplots(figsize=(6, 6), subplot_kw=dict(polar=True))
    ax.fill(angles, values, color='blue', alpha=0.25)
    ax.set_yticklabels([])

    # the following snippet causes an error:
    # ax.set_xticks(angles)

    # the following snippet is correct:
    ax.set_xticks(angles[:-1])  # Exclude the last angle since it's cyclic

    ax.set_xticklabels(categories)

    plt.title(title, size=20, color="blue", y=1.1)
    plt.show()

# Usage
categories = ["A", "B", "C", "D"]
values = [50, 30, 60, 40]
plot_spider_chart(values, categories, 'Sample Spider Chart')
```

清单8.8以两个`import`语句开始，随后是渲染径向图的Python函数`plot_spider_chart()`。清单8.8的第二部分将变量`categories`和`values`初始化为两个Python列表，然后使用变量`categories`、`values`以及一个用于图表标题的文本字符串调用函数`plot_spider_chart()`。图8.8展示了运行清单8.8中的代码后渲染出的径向图。

![](img/a0bba788cd900454d2e0644d25863ac3_288_0.png)

**图8.8** 使用Matplotlib创建的径向图

还有一个细节可以帮助你调试ChatGPT为你生成的代码。让我们看看清单8.8中加粗的代码块：

```python
# the following snippet causes an error:
# ax.set_xticks(angles)
# the following snippet is correct:
ax.set_xticks(angles[:-1])  # Exclude the last angle since it's cyclic
```

如果你颠倒这两个代码片段的顺序，代码将无法正常工作。以下是为寻求解决方案而与ChatGPT进行的“对话”。

> 我：我上传了包含你为我编写的代码的`radial_charts.py`。然而，这段代码导致了这个错误：ValueError: The number of FixedLocator locations (5), usually from a call to set_ticks, does not match the number of ticklabels (4). 你能提供一个解决方案吗？

ChatGPT：
感谢你提供`radial_charts.py`文件。让我们先读取其内容以了解代码的结构和上下文。之后，我将分析提到的错误的可能原因并提供解决方案。

提供的`radial_charts.py`文件包含一个函数`plot_spider_chart`，该函数旨在使用给定的值和类别绘制蜘蛛图（或雷达图）。

根据你报告的错误和代码结构，问题可能源于刻度位置的数量（由`ax.set_xticks(angles)`设置）与刻度标签的数量（由`ax.set_xticklabels(categories)`设置）不匹配。

为了解决这个问题，我将确保刻度位置的数量与刻度标签的数量匹配。让我们进行此调整并提供函数的更正版本。

> 我：现在可以正常工作了！谢谢你的帮助！

ChatGPT：
不客气！很高兴听到它现在按预期工作了。如果你将来有任何更多问题或需要进一步帮助，请随时联系。编码愉快！

## Matplotlib的等高线图

等高线图有助于使用等高线在二维中可视化三维数据。每条等高线代表值相等的点。这些图表帮助我们可视化3D数据的等高线。

清单8.9展示了ChatGPT生成的`contour_lines.py`文件内容，该文件使用Matplotlib渲染等高线。

**清单8.9：`contour_lines.py`**

```python
import matplotlib.pyplot as plt
import numpy as np

def plot_contour(x, y, z):
    plt.contourf(x, y, z, 20, cmap='viridis')
    plt.colorbar()
    plt.show()
```

## 用法
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
x, y = np.meshgrid(x, y)
z = np.sin(np.sqrt(x**2 + y**2))
plot_contour(x, y, z)

清单 8.9 包含两条导入语句，然后定义了函数 `plot_contour()`，用于渲染代码示例的等高线。请注意，清单 8.9 的第二部分与清单 8.7 后半部分的代码几乎完全相同。图 8.9 展示了通过运行清单 8.9 中的代码所生成的等高线图。

![](img/a0bba788cd900454d2e0644d25863ac3_290_0.png)

**图 8.9** 使用 Matplotlib 创建的等高线图

## 用于向量场的流线图

流线图用于显示向量场，例如风场模式。它们提供了流动轨迹的快照，并且可以根据标量数据进行着色。它们允许我们将向量场可视化为流线。
清单 8.10 展示了 ChatGPT 生成的 `stream_plot.py` 的内容，该文件使用 Seaborn 渲染流线图。

**清单 8.10: stream_plot.py**

```
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np

def plot_streamplot(x, y, u, v):
    plt.streamplot(x, y, u, v, density=1)
    plt.show()
```

## 用法
x = np.linspace(-5, 5, 10)
y = np.linspace(-5, 5, 10)

# 这会导致错误：
#y, x = np.meshgrid(y, x)
# 这样可以正确工作：
x, y = np.meshgrid(x, y)

u = -1 - x**2 + y
v = 1 + x - y**2
plot_streamplot(x, y, u, v)

图 8.18 展示了通过运行清单 8.10 中的代码所生成的流线图。

![](img/a0bba788cd900454d2e0644d25863ac3_291_0.png)

ChatGPT 提供的清单 8.10 中的初始代码未能正确运行，因此我在与 ChatGPT 的以下“对话”中请求其提供解决方案。

> 我：我上传了你为我编写的 stream_plot.py 文件。这段代码导致了以下错误：ValueError: The rows of 'x' must be equal。你能提供一个解决方案吗？

```
ChatGPT：
数组 x、y、u 和 v 的形状都是 (10,10)，这意味着它们在维度上是一致的。
```

错误信息 "ValueError: The rows of 'x' must be equal" 表明问题可能出在 x 数组各行的值上，而不是其形状。

`y, x = np.meshgrid(y, x)` 这一行交换了原始的 x 和 y 数组。这可能导致了 x 数组各行的不一致。

为了解决这个错误，我将修改 meshgrid 的创建方式，并确保 x 和 y 数组被正确初始化。让我们进行必要的调整。

我：这下可以了！谢谢你的帮助！

ChatGPT：
不客气！很高兴听到它现在能按预期工作了。如果你将来有任何更多问题或需要进一步协助，请随时联系。
编码愉快！

## 用于向量场的箭矢图

箭矢图对于表示向量场很有用，可以显示向量的方向和大小。例如，它们可以用于物理学中显示电场或流体流动方向。它们允许我们将向量的方向和大小可视化。

清单 8.11 展示了 ChatGPT 生成的 `quiver_plot.py` 的内容，该文件使用 Matplotlib 渲染箭矢图。

### 清单 8.11: quiver_plot.py

```
import matplotlib.pyplot as plt
import numpy as np

def plot_quiver(x, y, u, v):
    plt.quiver(x, y, u, v, scale=20)
    plt.show()

# 用法
x, y = np.meshgrid(np.arange(0, 2 * np.pi, .2),
                   np.arange(0, 2 * np.pi, .2))
u = np.sin(x)
v = np.cos(y)
plot_quiver(x, y, u, v)
```

图 8.11 展示了通过运行清单 8.11 中的代码所生成的箭矢图。

![](img/a0bba788cd900454d2e0644d25863ac3_293_0.png)

**图 8.11** 使用 Matplotlib 创建的箭矢图

## 极坐标图

极坐标图或径向图适用于在二维图表中显示多变量数据，其中变量表示在从同一点出发的坐标轴上。它们对于查看基于角度和大小的模式很有用。它们允许我们根据数值和角度来显示数据。

清单 8.12 展示了 ChatGPT 生成的 `facet_grids.py` 的内容，该文件使用 Seaborn 渲染堆叠条形图。

### 清单 8.12: polar_plots.py

```
import matplotlib.pyplot as plt
import numpy as np

def plot_polar(theta, radii, title=""):
    plt.figure(figsize=(8, 4))
    ax = plt.subplot(111, projection='polar')
    ax.plot(theta, radii)
    ax.set_title(title)
    plt.show()
# 用法
theta = np.linspace(0, 2 * np.pi, 100)
radii = np.abs(np.sin(theta) * 2)
plot_polar(theta, radii, "Sample Polar Plot")
```

图 8.12 展示了通过运行清单 8.12 中的代码所生成的点图。

![](img/a0bba788cd900454d2e0644d25863ac3_294_0.png)

**图 8.12** 使用 Matplotlib 创建的极坐标图

## 使用 Seaborn 绘制条形图

Seaborn 为 Matplotlib 提供了更高级的接口，使得创建时尚图表变得更加容易。条形图有助于我们可视化不同类别的数据。绘制条形图允许我们可视化分类数据。

> 注意 Seaborn 与 Pandas 集成时效果最佳。

清单 8.13 展示了 ChatGPT 生成的 `bar_chart1.py` 的内容，该文件使用 Seaborn 绘制条形图。

### 清单 8.13: bar_chart1.py

```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

def plot_bar(data, x_col, y_col):
    sns.barplot(x=x_col, y=y_col, data=data)
    plt.show()

# 用法
data = pd.DataFrame({
    'Category': ['A', 'B', 'C'],
    'Values': [10, 20, 15]
})
plot_bar(data, 'Category', 'Values')
```

清单 8.13 以三条 `import` 语句开始，然后是渲染条形图的函数 `plot_bar()`。清单 8.13 的后半部分初始化了 Pandas `DataFrame` 数据，然后使用数据和一个用于标记水平轴的字符串以及另一个用于标记垂直轴的字符串调用 `plot_bar()`。图 8.13 展示了通过运行清单 8.13 中的代码所生成的条形图。

![](img/a0bba788cd900454d2e0644d25863ac3_295_0.png)

**图 8.13** 使用 Matplotlib 创建的条形图

## 使用 Seaborn 绘制带回归线的散点图

散点图允许我们显示数据点和回归线以理解关系。清单 8.14 展示了 ChatGPT 生成的 `scatter_plot.py` 的内容，该文件使用 Seaborn 渲染散点图。

### 清单 8.14: scatter_plot.py

```
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

def plot_scatter_with_regression(data, x_col, y_col):
    sns.regplot(x=x_col, y=y_col, data=data)
    plt.show()

# 用法
data = pd.DataFrame({
    'X_Values': [10, 20, 30, 40, 50],
    'Y_Values': [15, 25, 35, 45, 55]
})
plot_scatter_with_regression(data, 'X_Values', 'Y_Values')
```

散点图对于可视化两个变量之间的关系很有用。Seaborn 有一个 `regplot()` 函数，它不仅绘制数据点，还拟合一条回归线。

清单 8.14 以三条 `import` 语句和渲染散点图的 `plot_scatter_with_regression()` 函数开始。清单 8.13 的后半部分初始化了 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_scatter_with_regression()`。图 8.14 展示了通过运行清单 8.14 中的代码所生成的散点图。

![](img/a0bba788cd900454d2e0644d25863ac3_296_0.png)

**图 8.14** 使用 Matplotlib 创建的散点图

## 使用 Seaborn 绘制相关矩阵的热力图

热力图对于表示数据矩阵非常强大，颜色表示大小。一个常见的用例是可视化相关矩阵，这有助于理解不同变量之间的关系。

热力图允许我们可视化多个变量之间的相关性。清单 8.15 展示了 ChatGPT 生成的 `heatmap1.py` 的内容，该文件使用 Matplotlib 渲染热力图。

### 清单 8.15: heatmap1.py

```
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

def plot_heatmap(data):
    correlation_matrix = data.corr()
    sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm')
    plt.show()
```

## 用法
```python
data = pd.DataFrame({
    'A': [1, 2, 3, 4, 5],
    'B': [5, 4, 3, 2, 1],
    'C': [2, 3, 4, 5, 6]
})
plot_heatmap(data)
```

清单 8.15 以三个 `import` 语句和用于渲染热力图的 `plot_heatmap()` 函数开始。清单 8.15 的后半部分初始化了 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_heatmap()`。图 8.15 展示了通过运行清单 8.15 中的代码所渲染的热力图。

![](img/a0bba788cd900454d2e0644d25863ac3_297_0.png)

## 使用 SEABORN 绘制直方图

直方图是可视化数据分布的强大工具。Seaborn 的 `histplot()` 函数提供了一种简便的方法来生成直方图，并支持核密度估计等附加功能。

清单 8.16 展示了 ChatGPT 生成的 `histogram1.py` 的内容，该文件使用 Seaborn 渲染直方图。

### 清单 8.16：histogram1.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_histogram(data, column, bins=10):
    sns.histplot(data[column], bins=bins)
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris")
plot_histogram(data, "sepal_length")
```

清单 8.16 以两个 `import` 语句和用于渲染直方图的 `plot_histogram()` 函数开始。清单 8.16 的后半部分使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_histogram()`。图 8.16 展示了通过运行清单 8.16 中的代码所渲染的 `iris` 数据集的热力图。

![](img/a0bba788cd900454d2e0644d25863ac3_298_0.png)

## 使用 SEABORN 绘制小提琴图

小提琴图提供了对数据分布更深入的理解。它们结合了箱线图和直方图的特征，展示了数据在不同值处的概率密度。

我们可以结合箱线图和直方图的特点，以获得对数据分布更丰富的描述。清单 8.17 展示了 ChatGPT 生成的 `violin_plots.py` 的内容，该文件使用 Seaborn 渲染小提琴图。

```python
import seaborn as sns

def plot_violin(data, x_col, y_col):
    sns.violinplot(x=x_col, y=y_col, data=data)
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris")
plot_violin(data, "species", "sepal_length")
```

清单 8.17 以一个 `import` 语句和用于渲染小提琴图的 `plot_violin()` 函数开始。清单 8.17 的后半部分初始化了 Pandas DataFrame `data`，然后使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas DataFrame `data`，接着使用变量 `data` 调用 `plot_violin()`。图 8.17 展示了通过运行清单 8.17 中的代码所渲染的小提琴图。

![](img/a0bba788cd900454d2e0644d25863ac3_299_0.png)

**图 8.17** 使用 Matplotlib 创建的小提琴图

## 使用 SEABORN 绘制成对关系图

在处理具有多个特征的数据集时，可视化特征之间的成对关系通常很有帮助。Seaborn 有一个 `pairplot()` 函数，可以生成散点图矩阵，从而探索这种关系。

清单 8.18 展示了 ChatGPT 生成的 `pair_plots.py` 的内容，该文件使用 Matplotlib 渲染成对关系图。

### 清单 8.18：pair_plots.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_pairplot(data):
    sns.pairplot(data)
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris")
plot_pairplot(data)
```

清单 8.18 以两个 `import` 语句和用于渲染成对关系图的 `plot_pairplot()` 函数开始。清单 8.18 的第二部分使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas DataFrame `data`，然后使用变量 `data` 调用 `plot_pairplot()`。图 8.18 展示了通过运行清单 8.18 中的代码所渲染的成对关系图。

![](img/a0bba788cd900454d2e0644d25863ac3_300_0.png)

## 使用 SEABORN 绘制分面网格

分面网格是一种基于分类变量在多个子图中可视化数据分布的方法。每个分面（子图）代表一个类别。清单 8.19 展示了 ChatGPT 生成的 `facet_grids.py` 的内容，该文件用于创建和渲染按类别分段的多个图表。

### 清单 8.19：facet_grids.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_facetgrid(data, x_col, y_col, facet_col):
    g = sns.FacetGrid(data, col=facet_col)
    g.map(sns.scatterplot, x_col, y_col)
    g.add_legend()
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris")
plot_facetgrid(data, "sepal_length", "sepal_width",
               "species")
```

清单 8.19 以两个 `import` 语句和用于渲染分面的 `plot_facetgrid()` 函数开始。清单 8.19 的第二部分使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_facetgrid()`。图 8.19 展示了通过运行清单 8.19 中的代码所渲染的分面网格。

![](img/a0bba788cd900454d2e0644d25863ac3_301_0.png)

**图 8.19** 使用 Seaborn 创建的分面网格

## 层次聚类

Seaborn 的 `clustermap` 是一种二维矩阵数据表示，其中行和列都进行了层次聚类。这使得模式能够从复杂数据集中显现出来。我们可以在聚类图格式中可视化层次聚类的关系。

### 清单 8.20：cluster_map.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_clustermap(data):
    sns.clustermap(data, method='average', cmap='coolwarm')
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris").drop("species", axis=1)
plot_clustermap(data)
```

清单 8.20 以两个 `import` 语句和用于渲染聚类图的 `plot_clustermap()` 函数开始。清单 8.20 的第二部分使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_clustermap()`。图 8.20 展示了通过运行清单 8.20 中的代码所渲染的聚类图。

![](img/a0bba788cd900454d2e0644d25863ac3_302_0.png)

## 群集图

群集图将每个数据点放置在分类轴上，并尽量减少重叠，从而更好地表示值的分布。它允许我们显示一个不重叠点的分类散点图。

清单 8.21 展示了 ChatGPT 生成的 `swarm_plot.py` 的内容，该文件使用 Seaborn 渲染群集图。

### 清单 8.21：swarm_plot.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_swarm(data, x_col, y_col):
    sns.swarmplot(x=x_col, y=y_col, data=data)
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris")
plot_swarm(data, "species", "sepal_length")
```

清单 8.21 以两个 `import` 语句和用于渲染群集图的 `plot_swarm()` 函数开始。清单 8.21 的第二部分使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_swarm()`。图 8.21 展示了通过运行清单 8.21 中的代码所渲染的群集图。

![](img/a0bba788cd900454d2e0644d25863ac3_303_0.png)

**图 8.21** 使用 Seaborn 创建的群集图

## 用于双变量数据的联合图

Seaborn 的 `jointplot` 显示两个变量之间的关系。它结合了散点图、回归图，甚至六边形图和直方图。它允许我们显示两个变量之间的关系及其各自的分布。

清单 8.22 展示了 ChatGPT 生成的 `joint_plot.py` 的内容，该文件使用 Seaborn 渲染联合图。

### 清单 8.22：joint_plot.py

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_jointplot(data, x_col, y_col, kind='scatter'):
    sns.jointplot(x=x_col, y=y_col, data=data, kind=kind)
    plt.show()
```

## 用法
```python
data = sns.load_dataset("iris")
plot_jointplot(data, "sepal_length", "sepal_width", "hex")
```

清单 8.22 以两个 `import` 语句和用于渲染联合图的 `plot_jointplot()` 函数开始。清单 8.22 的第二部分使用 Seaborn 内置数据集 `iris` 的内容初始化了 Pandas DataFrame `data`，然后使用变量 `data` 调用 `plot_jointplot()`。图 8.22 展示了通过运行清单 8.22 中的代码所渲染的联合图。

![](img/a0bba788cd900454d2e0644d25863ac3_304_0.png)

**图 8.22** 使用 Seaborn 创建的联合图

## 用于因子化视图的点图

点图可用于突出显示点之间的差异，尤其是在按因子分类时。连接点的线有助于强调趋势。点图通过线条强调点之间的比较。

清单 8.23 展示了 ChatGPT 生成的 `point_plot.py` 的内容，该文件使用 Seaborn 渲染点图。

### 清单 8.23：point_plot.py

```python
import matplotlib.pyplot as plt
import seaborn as sns
```

def plot_pointplot(data, x_col, y_col, hue=None):
    sns.pointplot(x=x_col, y=y_col, hue=hue, data=data)
    plt.show()

# 用法
data = sns.load_dataset("tips")
plot_pointplot(data, "day", "total_bill", "sex")

清单 8.23 以两个 `import` 语句和渲染点图的 `plot_pointplot()` 函数开始。清单 8.23 的第二部分使用 Seaborn 内置数据集 `tips` 的内容初始化 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_pointplot()`。图 8.23 展示了通过运行清单 8.23 中的代码渲染的点图。

![](img/a0bba788cd900454d2e0644d25863ac3_305_0.png)

**图 8.23** 使用 Seaborn 创建的点图

## SEABORN 的 KDE 图用于密度估计

核密度估计图可视化连续变量的概率密度。它们可以被视为平滑的直方图，在辨别数据集的潜在分布时特别有用。它们允许我们可视化数据密度。

清单 8.24 展示了 ChatGPT 生成的 `kde_plot.py` 的内容，用于使用 Seaborn 渲染 KDE 图。

**清单 8.24：kde_plot.py**

```
import matplotlib.pyplot as plt
import seaborn as sns

def plot_kde(data, column):
    sns.kdeplot(data[column], shade=True)
    plt.show()
```

# 用法
data = sns.load_dataset("iris")
plot_kde(data, "sepal_length")

清单 8.24 以两个 `import` 语句和渲染 KDE 图的 `plot_kde()` 函数开始。清单 8.24 的第二部分使用 Seaborn 内置数据集 `iris` 的内容初始化 Pandas DataFrame `data`，然后使用变量 `data` 调用 `plot_kde()`。图 8.24 展示了通过运行清单 8.24 中的代码渲染的 KDE 图。

![](img/a0bba788cd900454d2e0644d25863ac3_306_0.png)

## SEABORN 的山脊图

山脊图本质上是一系列相互叠加显示的 KDE 图，允许跨类别比较分布。它们允许显示叠加的分布图，这对于可视化跨类别的分布变化非常有用。

清单 8.25 展示了 ChatGPT 生成的 `ridge_plot.py` 的内容，用于使用 Seaborn 渲染山脊图。

**清单 8.25：ridge_plot.py**

```
import matplotlib.pyplot as plt
import seaborn as sns

def plot_ridge(data, x_col, category_col):
    g = sns.FacetGrid(data, row=category_col, hue=category_col, aspect=5)
    g.map(sns.kdeplot, x_col, clip_on=False, shade=True, alpha=1, lw=1.5, bw_method=0.2)
    g.map(sns.kdeplot, x_col, clip_on=False, color="w", lw=1, bw_method=0.2)
    g.map(plt.axhline, y=0, lw=2, clip_on=False)
    plt.show()
```

# 用法
data = sns.load_dataset("diamonds")
subset_data = data[data['cut'].isin(['Ideal', 'Fair', 'Good'])]
plot_ridge(subset_data, "price", "cut")

清单 8.25 以两个 `import` 语句和渲染山脊图的 `plot_ridge()` 函数开始。清单 8.25 的第二部分使用 Seaborn 内置数据集 `diamonds` 的内容初始化 Pandas `DataFrame` `data`，然后使用变量 `data` 调用 `plot_ridge()`。图 8.25 展示了通过运行清单 8.25 中的代码渲染的山脊图。

![](img/a0bba788cd900454d2e0644d25863ac3_307_0.png)

## 总结

本章包含 ChatGPT 为各种任务生成的基于 Python 的解决方案。你了解了各种类型的图表和图形，何时使用它们，以及每种图表和图形的优缺点。

你学习了如何使用一个流行的基于 Python 的开源库 Matplotlib 进行数据可视化，它可以渲染多种类型的图表和图形。

你还学习了如何渲染直方图、小提琴图和时间序列可视化。通过掌握这些技术，你可以从数据中构建引人入胜的叙述，辅助决策制定和洞察生成。请记住，一个精心制作的可视化胜过千行原始数据。

## 索引

**A**
- 高级数据分析，245–246
- 代理提示，228–229
- AI21，225
- Anthropic，226
- Apple GPT，252

**B**
- 条形图，112–113，258
- Bard，250–251
- Beautiful Soup，148–154
- Bokeh，203–205
- 箱线图，260

**C**
- 图表和图形
  - 条形图，258
  - 箱线图，260
  - 热力图，259
  - 直方图，260
  - 折线图，259
  - 帕累托图，260
  - 饼图，258–259
  - 雷达图，261
  - 树状图，261
  - 瀑布图，261
- ChatGPT
  - 替代方案，244–245
  - 方面，233
  - Chrome 扩展，232
  - 代码解释器，237–238
  - 代码 Whisperer，238–239
  - 竞争对手，250–255
  - 关注点
    - 代码生成和处理危险话题，240
    - 优势和劣势，241
  - 自定义指令，234
  - Google Code Red，233
  - 与 Google 搜索对比，233–234
  - GPT2 检测器，239
  - 增长率，232
  - 机器学习与，245–246
  - 与医疗诊断，243–244
  - 在移动设备和浏览器上，234–235
  - 多种任务，232
  - Playground，236
  - 插件，236–237
  - 与提示，235
  - 示例查询和响应，241–243
- Claude-2，238，252–253
- 代码解释器，237–238，*另见* 高级数据分析
- 代码 Whisperer，238–239
- Cohere，224

**D**
- DALL-E，特征，221
- 数据可视化
  - 工具，158–159
  - 类型，159
  - VizGPT，247–248
- DeepMind，222–223

**F**
- 少样本提示，227
- Fugue，119–120

**G**
- 生成对抗网络，218
- 生成式 AI
  - 艺术和音乐创作，219
  - 挑战，218
  - ChatGPT-3 和 GPT-4，221–222
  - 与对话式 AI 对比
    - 应用，219–220
    - 数据需求，220
    - 评估，220
    - 主要目标，219
    - 使用的技术，220
    - 训练和交互，220
  - 创作与分类，218
  - DALL-E，220–221
  - 数据增强，219
  - 多样化输出，218
  - 药物发现，219
  - 特征，218
  - 图像合成，219
  - 风格迁移，219
  - 技术，218
  - 文本生成，219
  - 无监督学习，218
- 巨型语言模型测试室，239
- GitHub CoPilot，251
- Google Bard，244–245
- Google Code Red，233
- Google Colaboratory，60–61
- Google 搜索，233–234
- GPT-4，248
  - 竞争对手，250–255
  - 微调，249–250
  - 参数，249
  - 与考试成绩，248–249
- GPT-5，255
- GPTBot，235
- GPT2 检测器，239
- 加强版 GPT-3，232

**H**
- 热力图，259
- 直方图，260
- Hugging Face
  - 库，224–225
  - 模型中心，225

**I**
- InflectionAI，225–226
- InstructGPT，246–247
- 指令提示，228

**L**
- LangChain，249，250
- 大型语言模型 Meta AI
  - 架构特征，254
  - 下载，253
  - 微调，254–255
- 线性回归，50
- 折线图，259
- LlamaIndex，250

**M**
- Matplotlib，159–160
  - 属性值，161–162
  - 箱线图，264
  - 棋盘格，170–171
  - 颜色值，162–163
  - 等高线图，271–272
  - 立方数，163
  - 甜甜圈图，267
  - 点状网格图案，167–168
  - 3D 图，183
  - 3D 曲面图，268–269
  - 点网格，166–167
  - 热力图，179–180
  - 直方图，174–175
  - 水平线，163–164
  - 加载图像，169–170
  - np_plot.py，48
  - np_plot_quadratic.py，49
  - 一对线段，168–169
  - 绘制条形图，177–178
  - 绘制饼图，160，178–179
  - 绘制金融数据，184–185
  - plot_line() 函数，262
  - 绘制多条线，173
  - 绘制平行斜线，165–166
  - plot_pie() 函数，263
  - 绘制斜线，164–165
  - 极坐标图或径向图，275–276
  - 矢量场图，274–275
  - 径向图或雷达图，269–271
  - 随机数据点，171–172
  - 将图形图像保存为 PNG 文件，180–181
  - 一组连接的线段，172–173
  - 堆叠条形图，266
  - 流图，272–274
  - 时间序列数据，265
  - 三角函数，174
- 平均绝对误差，52
- 均方误差，52
  - 公式，52
  - 手动计算，53–54
  - 通过逐次逼近计算，55–60
- Med-PaLM M，252
- Microsoft CoPilot，251
- 多变量分析，50
- MySQL，120
  - 与连接器/Python API
    - create_fun_table.py，125–126
    - 建立数据库连接，124
    - mysql_pandas.py，124–125
    - pandas_write_sql.py，126–128

**N**
- 非线性数据集，51
- 非线性最小二乘法，53
- NumPy，29–30
  - 数组，30–31
  - 追加元素，32–33
  - 与指数，35
  - 数学运算与，35–36
  - 乘法元素与，33
  - np.mean() 和 np.std() 方法，42–43
  - 其他运算，41
  - reshape() 方法，41–42
  - 使用“-1”子范围，36–37
  - 向量运算，38
  - 最佳拟合线，54–55
  - 与点积，38–39
  - 特征，30
  - 向量长度，40
  - 循环，31
  - 方法，37
  - percentile() 函数，44
  - 使用“-1”子范围与向量，36
  - 截尾均值和加权均值，44–45

**O**
- 单样本提示，227
- OpenAI，223–224
- OpenAI Codex，251–252

**P**
- PaLM-2，252
- Pandas
  - 使用 titanic.csv 进行聚合操作，100–102
  - apply() 和 mapappy() 方法，102–105
  - 与条形图，112–113
  - cat2numeric.py，71–75
  - DataFrame
    - 与基本统计，91–92
    - 布尔运算，68–69
    - concat_frames.py，79–80
    - 与数据清洗任务，64
    - 使用 DataFrame 进行数据操作，80–83
    - describe() 方法，66–68
    - duplicated() 方法，92–95
    - 与 Excel 电子表格，86–87
    - 特征，64
    - 缺失值，95–97
    - pandas_df.py，64–66
    - 使用随机数，70–71
    - read_csv() 函数，83–86
    - 与散点图，90–91
    - 选择、添加和删除列，87–89
    - 对行排序，97–98
    - 转置函数，69–70
  - 数据可视化，107–108
  - groupby() 方法，98–100
  - 处理异常值，89–90
  - 水平堆叠条形图，113–114
  - 安装，63
  - 匹配和分割字符串，75–77
  - 合并和分割列，77–79
  - 非堆叠面积图，116–117
  - 单行命令，105–107
  - 读取 JSON 字符串，129–130
  - 读取 XML 数据，128–129
  - 与正则表达式，133–136
  - sql_query_excel.py，122–123
  - 堆叠面积图，117–118
  - Texthero，107
  - 垂直堆叠条形图，114–116
- 帕累托图，260
- 饼图，258–259
- Pi，Inflection，245
- 表述不清的提示，231–232
- 提示工程
  - 挑战，226
  - 与补全，227
  - 少样本提示，227
  - GPT-3、ChatGPT 和 GPT-4，230–231
  - 指令提示，228

## Python

- Beautiful Soup，148–151
- 命令行参数，27–28
- 编译时检查，9–10
- easy_install 和 pip，1
- 异常处理，24–25
- Fraction() 函数，13–14
- help() 和 dir() 函数，8–9
- 标识符，4–5
- 缩进，5
- input() 函数，25–27
- 安装，3
- IPython，2
- 基于 JSON 的数据
    - pd_python_json.py，132–133
    - Python 字典，131–132
- 启动脚本
    - 命令行和 IDE，4
    - 交互式解释器，4
- 单行和多行语句，5
- 列表
    - 元素翻倍，34
    - 与指数运算，34
- PATH 环境变量，3
- 基本数据类型，10
    - 算术运算，10–11
    - chr() 函数，12
    - 数字格式化，13
    - 其他进制，11–12
    - round() 函数，12–13
- 引号和注释，6–7
- 运行时代码检查，9–10
- 在 sqlite3 中
    - connect_db.py，141
    - 创建表，141
    - DB Browser，147
    - 使用数据绘制直方图，143–145
    - insert_data.py，141–142
    - 填充 Pandas DataFrame，143
    - select_data.py，142
    - SQLiteDict，147–147

## R

- 雷达图，261
- 循环神经网络 (RNNs)，218
- 正则表达式，133–136
- 反向提示，228
- RMSProp 优化器，52
- 均方根层归一化 (RMSNorm)，254

## S

- Scikit-learn
    - Digits 数据集，206–209
    - Iris 数据集，209–213
    - kdeplot() 方法，213–215
- Seaborn
    - 分面网格，282–283
    - 层次聚类关系，283–284
    - histplot() 函数，279–280
    - pairplot() 函数，281–282
    - plot_bar() 函数，276–277
    - plot_heatmap() 函数，278–279
    - plot_joint() 函数，285–286
    - plot_kde() 函数，287–288
    - plot_scatter_with_regression() 函数，277–278
    - 点图，286–287
    - 山脊图，288–289
    - 蜂群图，284–285
    - 小提琴图，280–281
- Seaborn
    - 内置数据集，190–192
    - 挑战，189
    - 显示 Pandas 数据集，198–199
    - 特性，190
    - 热力图，199–200
    - Iris 数据集，192
    - 局限性，189
    - 方法，190
    - pair_plot() 方法，201–203
    - Titanic 数据集，193–198
- Skimpy，182–183
- SQLAlchemy，120
    - 安装，120
    - read_sql() 方法，120–122
- SQLite，136
    - 使用数据绘制图表和图形，185–187
    - 命令，136
    - 数据库创建，137–138
    - 数据相关操作，138
    - 特性，136–137
    - 安装，137
    - 启动 SQL 文件，138–139
    - 加载 CSV 数据，140
    - rm 命令，139–140
- SweetViz，181–182
- 系统提示，228–229

## T

- Texthero，107
- 树状图，261

## V

- 变分自编码器 (VAEs)，218
- virtualenv 工具，2
- VizGPT，247–248

## W

- 瀑布图，261

## Y

- YouChat，245

## Z

- 零样本提示，227

294 • 使用 ChatGPT/GPT-4 的 Python3 与数据可视化

- 单样本提示，227
- 表述不清的提示，231–232
- 提示模板，229
- 反向提示，228
- 系统提示 vs. 代理提示，228–229
- 类型，226
- 零样本提示，227

- SQLiteStudio，146
- 标准库模块，8
- 将代码存储在文本文件中，7–8
- Unicode 和 UTF-8，14–15
- virtualenv 工具，2
- 处理日期，22–24
- 处理字符串，15–16
    - format() 方法，17
    - lower() 和 upper() 函数，16–17
    - 搜索和替换，19–20
    - 切片和拼接，17–19
    - strip()、lstrip() 和 rstrip()，20–21
    - 文本对齐，22
    - write() 函数，21