 
 ![](img/cover.jpg)

![image](img/cover.jpg)

# Python

文本挖掘

![](img/line.jpg)

## *执行文本处理、词嵌入、文本分类和机器翻译*

![](img/line.jpg)

# Alexandra George

![](img/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

**2022 年第一版**

**版权所有 © BPB Publications, India**

**ISBN: 978-93-89898-781**

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、分发或传播本出版物的任何部分，也不得将其存储在数据库或检索系统中，但程序清单除外，程序清单可以输入、存储和在计算机系统中执行，但不得通过出版、影印、录音或任何电子和机械手段进行复制。

**责任限制与免责声明**

本书中包含的信息真实、正确，且符合作者和出版商的最佳认知。作者已尽一切努力确保这些出版物的准确性，但出版商不对本书中任何信息引起的任何损失或损害承担责任。

本书中提及的所有商标均承认为其各自所有者的财产，但 BPB Publications 无法保证此信息的准确性。

![](img/logo1.jpg)

[www.bpbonline.com](http://www.bpbonline.com/)

# 献给

*我亲爱的家人和朋友*

# 关于作者

`Alexandra George`是一名 NLP 培训师，在 Salesforce 解决实际 NLP 应用方面拥有丰富经验。他是一名工程师和技术专家，主要从事数据科学、分析、应用开发和构建智能系统方面的工作。Alexandra 的研究重点是数据挖掘、文本挖掘以及机器学习和深度学习应用。

# 关于审校者

`Rima Anekar`是一位经验丰富且敬业的数据科学家，在自然语言处理、机器学习和人工智能领域拥有超过六年的工作经验。她的研究兴趣围绕深度学习、BI 工具展开。她致力于满足业务需求，在提供解决方案和问题解决方面成就卓著。她已获得数据科学、机器学习、深度学习、图像处理和自然语言处理方面的认证。

# 致谢

我要感谢一些人在本书写作期间给予我的支持。首先，我要感谢我的父母不断鼓励我撰写这本书。没有他们的支持，我不可能完成这本书。

我还要感谢 BPB Publications 团队给予的大力支持，为我提供了相当长的时间来完成这本书，也感谢他们给予我们机会并在撰写本书的过程中提供必要的支持。

我们要感谢我们的家人给予的支持，使我们能够在个人时间专注于本书的写作。

# 前言

本书涵盖了`自然语言处理（NLP）`的许多不同方面、特征提取和上下文理解在 NLP 中的重要性。本书还通过项目介绍了这些概念。首先，它展示了如何对文本数据进行预处理。然后，它继续解决与文本数据相关的实时行业问题，如上下文理解或机器翻译等。本书提供了关于 Python 在自然语言处理中实用性的信息。

本书通过 NLP 项目采用实践方法。它还涵盖了一些实时行业示例。它涵盖了 Python 主要用于文本预处理和自然语言处理的信息，这也可用于简单的数据操作和转换。您可以使用本书提供的代码和一点理论作为蓝图来编写不同的自然语言处理任务，并使用相同的方法来解决复杂的自然语言处理任务。

本书分为*10 章*。它们将涵盖预处理的基础知识、将文本转换为数字以及自然语言处理中的模型构建——所有这些都使用项目来完成，以便我们能够深入理解业务和技术方法。详细信息列于以下部分。

**第 1 章：基本文本预处理技术**

文本数据中的预处理是为了将文本转换为可预测和可分析的格式。作为数据科学家，我们 95%的时间用于处理数据，只有 5%的时间用于构建模型。预处理的限度取决于个人的想象力；本章将讨论强制性的基本预处理。尽管有各种方法可以执行本课所述的步骤，但我们将研究一组用于 Python 中 NLP 的库和程序`NLTK`（`Natural Language Toolkit`，自然语言工具包）以及一组称为正则表达式的库和代码。

**第 2 章：文本到数字**

机器学习模型无法理解文本或特殊字符。它只能理解数字。就像我们的计算机使用编译器和解释器将数据从高级语言转换为机器语言一样，我们需要将所有文本转换为数字，以便将数据用于预测和分析目的。这种从文本到数字或向量（用于称呼转换后数字的时髦术语）的数据转换是强制性的，因为模型（包括机器学习和深度学习）无法理解数字以外的任何东西。

**第 3 章：词嵌入**

这些词嵌入不过是词向量，即词的向量表示。它是文档词汇表最流行的表示形式之一。使用词嵌入的优点在于它可以捕捉语义和句法结构以及与此相关的其他词等。词嵌入利用了我们在*第 1 章，基本文本预处理技术*和*第 2 章，文本到数字*中将阅读的各种方法。

**第 4 章：主题建模**

数据挖掘是数据分析的重要任务之一。数据挖掘就是从数据中提取信息。随着非结构化数据数量的增加，数据科学家提取信息变得越来越困难。但多亏了技术，我们有能力处理它们。主题建模是数据挖掘技术之一；使用正则表达式和基于规则的方法的区别在于，主题建模是一种无监督技术，用于从文本中提取一组主题。它们可用于组织大量数据。

**第 5 章：无监督情感分类**

文本通常包含极性，即正面、负面或中性。这种极性提取被称为情感分类。它通常在句子级别进行。情感分类在各种地方都有应用，如观点摘要、市场分析、识别客户声音等。

当文本不包含情感标签时，进行无监督情感分类。在这种情况下，算法的输入将是未标记的数据，以发现隐藏的极性。

**第 6 章：使用 ML 进行文本分类**


 
如果数据不包含情感标签，我们将使用无监督分类。但如果数据包含情感标签，我们所要做的就是构建一个模型，该模型在预处理后的句子级情感标注数据上进行训练，从而识别出有助于极性判断的模式，并利用这些模式来预测测试数据上的情感标签。这是本章将要讨论的一个例子，用以展示像逻辑回归和朴素贝叶斯这样的简单机器学习模型处理文本数据的能力。

### 第七章：使用深度学习的文本分类

当涉及大量数据时，深度学习总能为我们提供许多稳健而有效的算法。然而，不仅仅是大量数据，甚至在准确性方面，深度学习算法最近也一直在超越人类基准。使用`Bert`和`ELMO`等预训练模型进行情感分类就是这种卓越表现的一个例子。我们将首先自己构建深度学习模型，然后学习使用预训练模型并进行比较。

### 第八章：推荐引擎

推荐引擎或推荐系统是当今世界中非常常见的，从 Netflix 到 Amazon，从 Google 到 Goodreads，所有电子商务网站都开始使用这些推荐系统。这些是机器学习的应用之一。我们将在本章中学习构建这些系统背后的数学原理和逻辑。

### 第九章：机器翻译

随着机器学习和深度学习的发展，计算语言学领域中出现了非常强大的算法，即神经机器翻译。Google Translate、Amazon Translate 等巨头都是神经机器翻译的很好例子。全球商业巨头已经在非常有效地利用这一点将数据从一种语言翻译成另一种语言。随着研究的深入，各种版本和类型的算法正在被测试并部署到市场中使用。我们将在本章中以英德翻译为例来学习这一点。

### 第十章：迁移学习

能够利用从一处学到的知识或从一处提取知识并应用到另一处，一直是理解自然语言处理中最重要但最未被充分认识的能力之一。在本章中，我们将学习使用在大型语言语料库上预训练的模型，并将其用于在另一个数据集上执行类似的任务。

# 代码包和彩色图片

请点击以下链接下载本书的`Code Bundle`和`Coloured Images`：

## [`rebrand.ly/3b0b66`](https://rebrand.ly/3b0b66)

本书的代码包也托管在 GitHub 上：[`github.com/bpbpublications/Python-Text-Mining`](https://github.com/bpbpublications/Python-Text-Mining)。如果代码有更新，将会在现有的 GitHub 仓库中进行更新。

我们在[`github.com/bpbpublications`](https://github.com/bpbpublications)上有来自我们丰富书籍和视频目录的代码包。去看看吧！

# 勘误

我们在 BPB Publications 的工作中深感自豪，并遵循最佳实践来确保内容的准确性，为订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思和改进出版过程中可能出现的任何人为错误。为了让我们保持质量，并帮助那些可能因任何不可预见的错误而遇到困难的读者，请写信给我们：

errata@bpbonline.com

您的支持、建议和反馈受到 BPB Publications 大家庭的高度重视。

您知道 BPB 提供每本书的电子书版本吗？PDF 和 ePub 文件均可获取。您可以在[www.bpbonline.com](http://www.bpbonline.com)升级到电子书版本，作为印刷书客户，您有权享受电子书副本的折扣。请通过 business@bpbonline.com 与我们联系以获取更多详情。

在[www.bpbonline.com](http://www.bpbonline.com)，您还可以阅读一系列免费的技术文章，注册各种免费的新闻通讯，并获得 BPB 书籍和电子书的独家折扣和优惠。

# 盗版

如果您在互联网上发现我们作品的任何非法副本，无论以何种形式，如果您能提供位置地址或网站名称，我们将不胜感激。请通过 business@bpbonline.com 与我们联系，并提供指向该材料的链接。

# 如果您有兴趣成为作者

如果您在某个领域有专业知识，并且有兴趣撰写或贡献一本书，请访问[www.bpbonline.com](http://www.bpbonline.com)。我们已经与成千上万的开发者和科技专业人士合作，就像您一样，帮助他们与全球科技社区分享他们的见解。您可以进行一般性申请，申请我们正在招募作者的具体热门话题，或提交您自己的想法。

# 评论

请留下评论。一旦您阅读并使用了这本书，为什么不在您购买它的网站上留下评论呢？潜在读者可以看到并使用您的公正意见来做出购买决策。我们 BPB 可以了解您对我们产品的看法，我们的作者可以看到您对他们书籍的反馈。谢谢！

有关 BPB 的更多信息，请访问[www.bpbonline.com](http://www.bpbonline.com)。

# 第一章

## 基本文本预处理技术

### 简介

数据科学家的市场需求一直在激增，因为他的职责是独自完成数据科学工作流的所有步骤。其中主要的步骤是数据捕获和数据清洗。任何项目的生命周期或工作流程定义在以下步骤中：

![](img/Figure-1.1.jpg)

**图 1.1：** 数据科学工作流

这些步骤将决定我们要处理的数据质量。如果数据质量有任何妥协，最终模型也将是错误的。

### 结构

在本章中，我们将学习：

* 如何从 Twitter 抓取推文？
* 针对文本数据的不同常见预处理技术，例如：
  * HTML 标签移除
  * 重音字符移除
  * 缩略形式展开
  * 词干提取和词形还原
  * 表情符号处理
  * 特殊字符和停用词移除
* 如何将我们学到的预处理技术应用于从 Twitter 抓取的推文数据，作为项目 1
* 如何从 Inshorts 抓取数据，然后应用我们学到的预处理技术，作为项目 2

#### 目标

学习本章后，您应该能够：

* 理解针对文本数据的不同类型常见预处理技术
* 识别数据需要哪种类型的预处理
* 有效地从脏数据中最大化信息提取

### 数据准备

数据准备是数据科学中最重要的步骤之一。作为数据科学家，我们将花费几乎 80%的时间来收集和清洗数据。只有这一步才能决定我们可以期望的结果质量。


 
只有当数据足够干净时，模型才能从中发现有效的模式。因此，选择正确的预处理步骤是非常必要的。我们在数据预处理中需要执行的步骤并不是固定的，完全取决于我们正在处理的数据中的杂质。因此，反过来我们需要对数据集有清晰的理解，以便选择预处理中要执行哪些步骤。

我们将通过一个实际应用来更详细地理解数据预处理。

### 项目 1：Twitter 数据分析

互联网的迅猛发展带来了数据海啸。这些数据被用于各种应用，并且是理解民众声音的关键要素。

为此，我们需要先抓取数据，然后对其进行处理，将其转化为可用的洞察。

#### 数据抓取

如果你拥有开发者账户，从 Twitter 抓取数据是非常简单的！将账户转换为开发者账户以及生成密钥的步骤可以在以下链接找到：

1. 申请开发者账户的步骤：**[`developer.twitter.com/en/docs/basics/developer-portal/faq`](https://developer.twitter.com/en/docs/basics/developer-portal/faq)**

2. 生成消费者密钥和访问密钥的步骤可以在这个链接找到：**[`themepacific.com/how-to-generate-api-key-consumer-token-access-key-for-twitter-oauth/994/`](https://themepacific.com/how-to-generate-api-key-consumer-token-access-key-for-twitter-oauth/994/)**

**必要的库：**

- `Pandas`
- `Tweepy`

`Pandas` 用于将数据转换为数据框。`Tweepy` 也是一个开源库，支持从 Twitter 抓取数据。`TQDM` 在阿拉伯语中表示进度。它用于向进程中插入进度条：

在任何给定的编程语言中，我们都会有很多库，其中当然并非都是必需的。因此，进入实际程序之前的第一步是在我们的工作 Jupyter Notebook 中本地安装必要的包。

### 1. 导入必要的库：

我们在这里定义的 `package` 函数检查可用的包是否已安装；如果已经安装，则导入该包，如果未安装，则安装它。因此，对于你有疑问的包，最好使用函数。如果你认为名称太长或太复杂，可以随时使用 `as` 命令为特定包指定一个替代名称，以便在 stump 程序中进一步使用。

```
import os

def package(package):
    try:
        import package
    except ImportError:
        print("Trying to Install required module")
        cmd = 'python -m pip install '+package
        os.system(cmd)

#making use of the function
package('tweepy')
import pandas as pd
package('tqdm')
from tqdm import tqdm
```

### 2. 定义你的消费者密钥和访问密钥

将 Twitter 账户转换为开发者账户的步骤已在前面提供的链接中说明：

```
#input your credentials here
consumer_key= 'Your Consumer key'
consumer_secret= 'Your Secret Key'
access_token= 'Your Access token'
access_token_secret='Your Secret Access token'
```

### 3. Oauth 认证

`Oauth` 认证是一种为基于网络的应用程序和 API 提供授权消息的协议。由于我们使用的是 `tweepy` Twitter 访问 API，我们需要来自 Twitter 的认证：

```
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)
api = tweepy.API(auth,wait_on_rate_limit=True)
```

### 4. 我们从所需的话题标签获取数据，并将其附加到我们创建的数据框中

我正在从话题标签 `#ClimateChange` 抓取数据，但请随意更改并尝试不同的话题标签：

```
# Open/Create a file to append data
for tweet in tweepy.Cursor(api.search,q="#ClimateChange",count=500,
                           lang="en",
                           since="2019-10-16").items():
    #print(tweet.created_at, tweet.text)
    date = tweet.created_at
    user = tweet.user
    tweet = tweet.text.encode('utf-8')
    twitter_data = twitter_data.append(
        {"Tweet_date":date,"User"
         :user, "Tweets":tweet},
        ignore_index = True)
```

现在我们已经借助 `tweepy` 包抓取到了想要的数据，而且它的功能远不止抓取推文文本和推文日期。所以我敦促大家进一步探索其可能性。

### 数据预处理

数据预处理包含多个子步骤，现在让我们看看所有以函数形式编写的不同步骤，独立理解它们，然后将它们汇总用于我们的数据。

#### 导入必要的包

第一步是安装我们程序中需要的必要包，这通过调用我们在前面步骤中创建的函数来完成：

```
#making use of the package function here
package('re')
from bs4 import BeautifulSoup
package('unicodedata')
package('contractions')
package('spacy')
package('nltk')
import re
import unicodedata
import contractions
import spacy
import nltk
import numpy as np

nlp = spacy.load('en_core_web_sm')
ps = nltk.porter.PorterStemmer()
nltk.download('punkt')
nltk.download('stopwords')
os.system('python -m spacy download en')
```

这里，包 `re` 用于正则表达式，`bs4` 称为 Beautiful Soup，用于解析 XML 和 HTML 文档。`Unicodedata` 用于提供对 **Unicode 字符数据库**（`UCD`）的访问，该数据库用于定义所有 Unicode 属性的字符属性（根据 Python 文档页面 **[`docs.python.org/3/library/unicodedata.html`](https://docs.python.org/3/library/unicodedata.html)**）。

#### HTML 解析

要从任何网页访问文本，我们需要使用一个名为 Beautiful Soup 的特殊包进行抓取。为此，我们将编写一个小函数来使用 `BeautifulSoup` 包，并使用正则表达式（`re`）仅从网页中提取文本：

```
def strip_html_tags(text):
    soup = BeautifulSoup(text, "html.parser")
    stripped_text = soup.get_text()
    stripped_text = re.sub(r'[\r|\n|\r\n]+', '\n', stripped_text)
    return stripped_text
```

这里，我们如前所述使用 `BeautifulSoup` 包，它可以用于 HTML 或 XML 解析。我们将通过将文本拟合到 `BeautifulSoup` 包中来定义包的对象 soup，并定义需要在文本中执行的特征为 `html.parser`。

所以现在我们可以使用 `BeautifulSoup` 对象 soup 从文本中提取所需的部分。`Soup.get_text()` 用于获取文本。同样，还有许多可以执行的操作，我们允许你去探索。然后，我们将使用正则表达式（`re`）执行替换操作，其中像 `\r`、`\n` 和 `\r\n` 这样的模式都在 html 标签 `stripped_text` 中被转换为 `\n`。

![](img/Figure-1.2.jpg)

**图 1.2：** Beautiful Soup 中的可用函数

**输出**：

现在，让我们看看该函数是如何工作的：

![](img/Figure-1.3.jpg)

**图 1.3：** 展示如何移除 HTML 标签，并将文本中的 "\r"、"\n" 和 "\r\n" 等模式替换掉

底层数据只有在我们移除 HTML 标签后才能看到，因为它直接来自网站。这是我们从网站抓取数据时的第一步。

#### 移除重音字符

重音字符和标记是书面和口头语言中非常重要的组成部分。这些字符主要来自欧洲语言，如西班牙语、德语、意大利语、法语和葡萄牙语：

```
def remove_accented_chars(text):
```


 
 ```
`text = unicodedata.normalize('NFKD', text).encode('ascii', 'ignore').decode('utf-8', 'ignore')`

`return text`
```

在这里，我们进行 Unicode 规范化。`NFKD`（规范化形式 KD）中的 KD 代表兼容性和分解。基本上，Unicode 是 ASCII 形式的超集，因此我们将文本转换为 ASCII，然后再解码为 UTF-8 格式。

**输出**：

![](img/Figure-1.5.jpg)

**图 1.4：** 显示移除重音字符函数的输出

重音字符主要是由于文本数据中存在非英语单词。如果处理不当，有时在将数据保存到数据库时可能会导致编码问题。

#### 展开缩略词

为了使代码可复用，我们将代码放入函数中。这样，当我们需要在后续部分使用该代码时，只需调用函数即可。这里我们编写一个函数，将缩略词替换为其完整形式。

```
def expand_contractions(text):

    return contractions.fix(text)
```

这里，该函数使用 contractions 包来展开文本中的缩略词。

**输出**：

![](img/Figure-1.4.jpg)

**图 1.5：** 展开缩略词后的输出

如输出所示，像 didn't 和 wasn't 这样的缩略词被转换为 did not 和 was not。

#### 词形还原和词干提取

词干提取和词形还原是两个将单词从其派生形式转换为其词根形式的过程。例如：

**派生形式**：am, are, is -> **词根形式**：be

**带屈折变化的词**：cycle, cycle's, cycles -> **词根形式**：cycle

但尽管两者执行相同的操作，它们的方法有所不同。词干提取是一个粗略的过程，通过切掉词尾来产生称为词干的词根词，并且在大多数情况下是正确的。词形还原通过使用词典将单词带到其词根词。这种使用适当的词汇或形态学将单词转换为其词根词的方法比词干提取更好，但代价是更高的计算成本。

#### 失败案例

两者都会旨在产生相同的结果，直到我们给它们像 `saw` 这样的词。词干提取器将产生结果 s，但词形还原器可能产生结果 `see` 或 `saw`：

```
def spacy_lemmatize_text(text):

    text = nlp(text)

    text = ' '.join([word.lemma_ if word.lemma_ != '-PRON-' else word.text for word in text])

    return text

def simple_stemming(text, stemmer=ps):

    text = ' '.join([stemmer.stem(word) for word in text.split()])

    return text
```

**输出**：

![](img/Figure-1.6.jpg)

**图 1.6：** 词干提取和词形还原后的输出

我们将使用 spacy 来构建我们的词干提取器和词形还原器。这里我们将使用的词干提取器称为 `Porterstemmer`。输出显示了词干提取和词形还原之间的差异。选择哪一个纯粹取决于用例，因为我们知道词干提取器只是随机移除尾部单词的方式，而词形还原是使用词汇表进行操作的正确方式。不要忘记，由于词形还原涉及词汇表的使用，它在计算成本上也比词干提取器更高。

#### 移除特殊字符

特殊字符会给非结构化数据带来杂质。它们可以通过简单的正则表达式来移除：

```
def remove_special_characters(text, remove_digits=False):

    pattern = r'[^a-zA-Z0-9\s]' if not remove_digits else r'[^a-zA-Z\s]'

    text = re.sub(pattern, '', text)
```

如果 `remove_digits = True`，那么我们也会移除数字。

**输出**：

![](img/Figure-1.7.jpg)

**图 1.7：** 移除特殊字符后的输出

一些特殊字符如 `.` 或 `?` 有时可以为数据增加价值，因此这个列表可以通过在此表达式 `r'[^a-zA-Z0-9.?\s]'` 中添加我们想要保留或移除的内容来进行自定义。

#### 移除停用词

在句子中意义很小或没有意义的词称为停用词。像 a、an、the、and 这样的词就是停用词。它们可以是冠词、连词、介词等：

```
def remove_stopwords(text, is_lower_case=False, stopwords=None):

    if not stopwords:

        stopwords = nltk.corpus.stopwords.words("english")

    tokens = nltk.word_tokenize(text)

    tokens = [token.strip() for token in tokens]

    if is_lower_case:

        filtered_tokens = [token for token in tokens if token not in stopwords]

    else:

        filtered_tokens = [token for token in tokens if token.lower() not in stopwords]

    filtered_text = ' '.join(filtered_tokens)

    return filtered_text
```

首先，我们从 nltk 加载停用词语料库。然后，将句子分词为单词，再检查这些词是否在停用词语料库中，如果不在，则保留。

**输出**：

![](img/Figure-1.8.jpg)

**图 1.8：** 移除停用词后的输出

前面的例子清楚地展示了当我们从数据中移除停用词时会发生什么。输入中的 'there, is, an, to, how' 等词在输出中看不到了。这只是预定义停用词集的情况；可以根据需要向该列表中添加或移除单词。

#### 处理表情符号或颜文字

如果处理得当，表情符号或颜文字在进行情感分析或任何其他文本分析时可以为我们提供很多含义：

```
import emoji

#Converting emojis to words.
def convert_emojis(text):

    return emoji.demojize(text).replace(":"," ").replace(","," ")

#Conversion of Emoticon to Words
def convert_emoticons(text):

    for emot in EMOTICONS:

        text = re.sub(u'('+emot+')',

        "_".join(EMOTICONS[emot].replace(",","").split()), text)

    return text
```

表情符号可以通过使用 emoji 包转换为文本，该包包含一个 demojize 函数。

**输出**：

![](img/Figure-1.9.jpg)

**图 1.9：** 转换表情符号后的输出

转换表情符号是一种选择。我们将表情符号转换以最大化从数据中获取的信息。但还有另一种可用的选择。

#### 表情符号移除

如果不将表情符号转换为文本，它们也是非结构化数据中的杂质，可以被移除：

```
def remove_emoji(string):

    emoji_pattern = re.compile("["

    u"\U0001F600-\U0001F64F" # emoticons

    u"\U0001F300-\U0001F5FF" # symbols & pictographs

    u"\U0001F680-\U0001F6FF" # transport & map symbols

    u"\U0001F1E0-\U0001F1FF" # flags (iOS)

    u"\U00002702-\U000027B0"

    u"\U000024C2-\U0001F251"

    "]+", flags=re.UNICODE)

    return emoji_pattern.sub(r'', string)
```

**输出**：

![](img/Figure-1.10.jpg)

**图 1.10：** 移除表情符号后的输出

当然，这种表情符号移除可能会忽略数据所要传达的一些重要信息。但在某些地方，使用表情符号可能会给数据带来不必要的噪声，因此移除它们也是方便的。

#### 文本缩略语

如今，像 brb、ttyl 等缩略语在社交媒体平台上越来越流行。如果你是社交媒体的活跃用户，你至少应该见过这些缩略语一次：

```
import csv

def translator(user_string):

    user_string = user_string.split(" ")

    j = 0

    for _str in user_string:

        # File path which consists of Abbreviations.

        fileName = "slang.txt"

        # File Access mode [Read Mode]

        accessMode = "r"

        with open(fileName, accessMode) as myCSVfile:

            # Reading file as CSV with delimiter as "=", so that

            # abbreviation are stored in row[0] and phrases in row[1]

            dataFromFile = csv.reader(myCSVfile, delimiter="=")

            # Removing Special Characters.

            _str = re.sub('[^a-zA-Z0-9-_.]', '', _str)

            for row in dataFromFile:

                # Check if selected word matches short forms[LHS] in

                # text file.

                if _str.upper() == row[0]:

                    # If match found replace it with its Abbreviation in

                    # text file.

                    user_string[j] = row[1]

        myCSVfile.close()
```


 
 `j = j + 1`

`# Replacing commas with spaces for final output.`

`return (' '.join(user_string))`

在这里，我们读取文件 `slang.txt`，其中包含首字母缩略词及其缩写。然后，我们执行正则表达式来移除特殊字符，如果输入文本中的缩略词与 `slang.txt` 中的匹配，则替换该词：

![](img/Figure-1.11.jpg)

**图 1.11：** slang.txt 文件内部

**输出**：

如果我们注意到文本中的 `BRB`，它已被转换为 Be Right Back：

![](img/Figure-1.12.jpg)

**图 1.12：** 展开文本缩略词缩写后的输出

通过这种方式，我们使用的所有口语化简写形式都可以转换为其完整缩写形式，从而从中获取最大量的信息。

#### Twitter 数据处理

我们已经了解了将要使用的每个预处理函数的作用。现在让我们将它们应用到一个实际的真实数据集上。这次让我们使用 Twitter 推文来进行下一个项目。第一步始终是导入所需的包：

`#making use of the package function here`

`import pandas as pd`

`package('tweepy')`

`from tqdm import tqdm`

`import tweepy`

`package('re')`

`from bs4 import BeautifulSoup`

`package('unicodedata')`

`package('contractions')`

`package('spacy')`

`package('nltk')`

`import re`

`import unicodedata`

`import contractions`

`import spacy`

`import nltk`

`from nltk.stem import PorterStemmer`

`import numpy as np`

`ps = PorterStemmer()`

`nlp = nlp = spacy.load('en_core_web_sm')`

`ps = nltk.porter.PorterStemmer()`

`nltk.download('punkt')`

`nltk.download('stopwords')`

`os.system('python -m spacy download en')`

回想一下，我们已经抓取了数据：

`# Open/Create a file to append data`

`for tweet in tweepy.Cursor(api.search,q="#ClimateChange",count=500,`

`lang="en",`

`since="2019-10-16").items():`

`#print(tweet.created_at, tweet.text)`

`date = tweet.created_at`

`tweet_id = tweet.id`

`tweet_reply_status_id = tweet.in_reply_to_status_id`

`retweet_count = tweet.retweet_count`

`user_name = tweet.user.name`

`tweet_text = tweet.text.encode('utf-8')`

`tweet_language = tweet.lang`

`twitter_data = twitter_data.append(`

`{"Tweet_id":tweet_id,`

`'tweet_reply_status_id':tweet_reply_status_id,`

`'retweet_count':retweet_count, "Tweet_date":date,"User":user_name,`

`"Tweets":tweet_text,`

`"tweet_language":tweet_language},`

`ignore_index = True)`

`twitter_data` 现在包含三列从 `#ClimateChange` 抓取的数据。我已经从这个话题标签抓取了数据。你可以随意从不同的话题标签抓取数据。

**我们正在处理的数据集是真实数据集，因此它很大并不奇怪，根据你的系统规格可能需要几分钟到十几分钟才能运行。（我只是抓取一天的数据。）**

现在让我们将到目前为止看到的所有函数整合到一个函数中，该函数可以执行我们到目前为止看到的所有预处理功能。

**为我们执行的任何操作构建通用函数总是好的，这样它可以在任何需要的地方重复使用。这称为代码可重用性。**

```python
def text_pre_processor(text, html_strip=True,
                       accented_char_removal=True,
                       contraction_expansion=True, text_lower_case=True,
                       text_stemming=False, text_lemmatization=True,
                       special_char_removal=True, remove_digits=True,
                       stopword_removal=True, stopword_list=None,
                       emoji_remove = True, translator=False,
                       convert_emojis=False):
    # strip HTML
    if html_strip:
        text = strip_html_tags(text)
    # remove extra newlines (often might be present in really noisy text)
    text = text.translate(text.maketrans("\n\t\r", " "))
    # remove accented characters
    if accented_char_removal:
        text = remove_accented_chars(text)
    # expand contractions
    if contraction_expansion:
        text = expand_contractions(text)
    # lemmatize text
    if text_lemmatization:
        text = spacy_lemmatize_text(text)
    # remove special characters and\or digits
    if special_char_removal:
        # insert spaces between special characters to isolate them
        #special_char_pattern = re.compile(r'([{.(-)!}])')
        #text = special_char_pattern.sub(" \\1 ", text)
        text = remove_special_characters(text, remove_digits=remove_digits)
    # stem text
    if text_stemming and not text_lemmatization:
        text = simple_stemming(text)
    # lowercase the text
    if text_lower_case:
        text = text.lower()
    # remove stopwords
    if stopword_removal:
        text = remove_stopwords(text, is_lower_case=text_lower_case,
                                stopwords=stopword_list)
    # remove emoji
    if emoji_remove:
        text = remove_emoji(text)
    #remove_emoticons
    if emoticons_remove:
        text = remove_emoticons(text)
    if translator:
        text = translator(text)
    # remove extra whitespace
    text = re.sub(' +', ' ', text)
    text = text.strip()
    return text
```

我们将希望执行的预处理设置为 true，将不必要的处理设置为 false：

```python
html_strip=True, accented_char_removal=True,
contraction_expansion=True,
text_lower_case=True, text_stemming=False,
text_lemmatization=True,
special_char_removal=True, remove_digits=True,
stopword_removal=True,
stopword_list=None, emoji_remove = True,
translator=False, convert_ emojis=False
```

因此，我们将移除 HTML 标签、重音字符、特殊字符、停用词和表情符号，展开缩略形式，将文本转换为小写，并执行文本词形还原。

#### 提取用户标签和话题标签

现在让我们从推文文本中提取用户标签和话题标签。这些用户标签或话题标签可以作为我们选择在数据上执行的任何操作的附加信息：

```python
def find_usertags(text):
    title_search = re.findall('@\s*([\w-]+)', text, re.IGNORECASE)
    if(title_search):
        title_search = ["@" + s for s in title_search]
        return(title_search)
    else:
        return np.nan

def find_hashtags(text):
    title_search = re.findall('#\s*([\w-]+)', text, re.IGNORECASE)
    if(title_search):
        title_search = ["#" + s for s in title_search]
        return(title_search)
    else:
        return np.nan

twitter_data['User_tags'] = twitter_data['Tweet'].apply(find_usertags)
twitter_data['Hash_tags'] = twitter_data['Tweet'].apply(find_hashtags)

def remove_all_special(text, remove_digits=False):
    pattern = r'[^a-zA-Z0-9\s]' if not remove_digits else r'[^a-zA-Z\s]'
    text = re.sub(pattern, '', text)
    return text

twitter_data['Tweet'] = twitter_data['Tweet'].apply(remove_all_special)
```

我们使用简单的正则表达式提取用户标签和话题标签。如果没有用户标签或话题标签，函数返回 `NaN`（即空值），话题标签也是如此。然后在提取之后，我们也将它们移除：

![](img/Figure-1.13.jpg)

**图 1.13：** 预处理后以及提取用户标签和话题标签后的数据框

**输出**：

现在我们已经清理了文本，并从抓取的推文中提取了用户标签和话题标签，让我们看看数据是什么样的！为了查看，让我们打印存储推文数据的数据框。

`twitter_data[['Tweets','Tweet']]`

![](img/Figure-1.14.jpg)

**图 1.14：** 预处理前后的文本

这里，`Tweet` 是清洗后的列，`Tweets` 是原始列。

### 项目 2：In-shots 数据预处理

In-shots 是一家领先的内容发现和分发公司。他们在应用和网上发布日常新闻。我们将从他们那里抓取数据，然后执行预处理。

#### 导入必要的包

在执行任何预处理之前，我们首先需要导入程序中需要的必要包，如下所示：

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```


 
 `import os`

`%matplotlib inline`

#### 设置用于数据提取的 URL

这次我们将尝试使用多个网站来抓取数据并进行预处理。让我们快速使用这里提到的几个网站。如果你想进行实验，可以选择更多的子类别并尝试预处理它们。

```
seed_urls = ['https://inshorts.com/en/read/technology',
'https://inshorts.com/en/read/sports',
'https://inshorts.com/en/read/world']
```

#### 从 URL 抓取数据的函数

要从 `urls` 抓取数据，我们需要一个名为 `BeautifulSoup` 的包来帮助提取新闻网页中的干净文本、适当的类别、内容等。查看以下代码片段：

```
def build_dataset(seed_urls):
    news_data = []
    for url in seed_urls:
        news_category = url.split('/')[-1]
        data = requests.get(url)
        soup = BeautifulSoup(data.content, 'html.parser')
        news_articles = [{'news_headline': headline.find('span',
                              attrs={"itemprop": "headline"}).string,
                          'news_article': article.find('div',
                              attrs={"itemprop": "articleBody"}).string,
                          'news_category': news_category}
                         for headline, article in
                         zip(soup.find_all('div',
                                           class_=["news-card-title news-right-box"]),
                             soup.find_all('div',
                                           class_=["news-card-content news-right-box"]))
                        ]
        news_data.extend(news_articles)
    df = pd.DataFrame(news_data)
    df = df[['news_headline', 'news_article', 'news_category']]
    return df
```

借助名为 `BeautifulSoup` 的包，我们将从 URL 中提取数据：`Headline`（标题）、`The body`（正文）和 `news_category`（新闻类别）。

```
news_df = build_dataset(seed_urls)
news_df.head(10)
```

**输出**：

现在让我们看看抓取的数据输出是什么样的：

![](img/Figure-1.15.jpg)

**图 1.15：** 抓取的数据框

现在我们有了数据，让我们开始预处理。

#### 导入包

这次让我们使用一个函数来导入程序中需要的包。这个函数可以在你后续程序中需要时随时调用。

```
import os

def package(package):
    try:
        import package
    except ImportError:
        print("Trying to Install required module")
        cmd = 'python -m pip install '+package
        os.system(cmd)
        import package

from bs4 import BeautifulSoup
package('unicodedata')
package('contractions')
package('spacy')
package('nltk')
import re
package('re')
import unicodedata
import contractions
import spacy
import nltk
from nltk.stem import PorterStemmer
import numpy as np
ps = PorterStemmer()
nlp = spacy.load('en_core_web_sm')
ps = nltk.porter.PorterStemmer()
nltk.download('punkt')
nltk.download('stopwords')
os.system('python -m spacy download en')
#nlp = spacy.load('en', parse = True, tag=True, entity=True)
#nlp_vec = spacy.load('en_vecs', parse = True, tag=True, entity=True)
tokenizer = ToktokTokenizer()
stopword_list = nltk.corpus.stopwords.words('english')
stopword_list.remove('no')
stopword_list.remove('not')
!pip install emot --upgrade
!pip install emoji
import emoji
import csv
```

现在，让我们将数据拟合到我们在上一个示例中编写的函数：

```
def strip_html_tags(text):
    soup = BeautifulSoup(text, "html.parser")
    stripped_text = soup.get_text()
    stripped_text = re.sub(r'[\r|\n|\r\n]+', '\n', stripped_text)
    return stripped_text

def remove_accented_chars(text):
    text = unicodedata.normalize('NFKD', text).encode('ascii', 'ignore').decode('utf-8', 'ignore')
    return text

def expand_contractions(text):
    return contractions.fix(text)

def lemmatize_text(text):
    text = nlp(text)
    text = ' '.join([word.lemma_ if word.lemma_ != '-PRON-' else word.text for word in text])
    return text

def simple_stemming(text, stemmer=ps):
    text = ' '.join([stemmer.stem(word) for word in text.split()])
    return text

def remove_special_characters(text, remove_digits=False):
    pattern = r'[^a-zA-Z0-9@#\s]' if not remove_digits else r'[^a-zA-Z@#\s]'
    text = re.sub(pattern, '', text)
    return text

def remove_stopwords(text, is_lower_case=False, stopwords=None):
    if not stopwords:
        stopwords = nltk.corpus.stopwords.words('english')
    tokens = nltk.word_tokenize(text)
    tokens = [token.strip() for token in tokens]
    if is_lower_case:
        filtered_tokens = [token for token in tokens if token not in stopwords]
    else:
        filtered_tokens = [token for token in tokens if token.lower() not in stopwords]
    filtered_text = ' '.join(filtered_tokens)
    return filtered_text

def translator(user_string):
    user_string = user_string.split(" ")
    j = 0
    for _str in user_string:
        # File path which consists of Abbreviations.
        fileName = "slang.txt"
        # File Access mode [Read Mode]
        accessMode = "r"
        with open(fileName, accessMode) as myCSVfile:
            # Reading file as CSV with delimiter as "=", so that
            # abbreviation are stored in row[0] and phrases in row[1]
            dataFromFile = csv.reader(myCSVfile, delimiter="=")
            # Removing Special Characters
            _str = re.sub('[^a-zA-Z0-9-_.#@]', '', _str)
            for row in dataFromFile:
                # Check if selected word matches short forms[LHS] in
                # text file.
                if _str.upper() == row[0]:
                    # If match found replace it with its Abbreviation in
                    # text file.
                    user_string[j] = row[1]
            myCSVfile.close()
        j = j + 1
    # Replacing commas with spaces for final output.
    return (' '.join(user_string))

def corpus_pre_processor(corpus):
    norm_corpus = []
    for doc in tqdm.tqdm(corpus):
        norm_corpus.append(text_pre_processor(doc))
    return norm_corpus
```

对于需要包含的预处理函数设为 true，不需要的设为 false：

```
def normalize_corpus(corpus, html_stripping=True,
                      contraction_expansion=True,
                      accented_char_removal=True, text_lower_case=True,
                      text_lemmatization=True, special_char_removal=True, stopword_removal=True, remove_digits=True):
    normalized_corpus = []
    # normalize each document in the corpus
    for doc in corpus:
        # strip HTML
        if html_stripping:
            doc = strip_html_tags(doc)
        # remove accented characters
        if accented_char_removal:
            doc = remove_accented_chars(doc)
        # expand contractions
        if contraction_expansion:
            doc = expand_contractions(doc)
        # lowercase the text
        if text_lower_case:
            doc = doc.lower()
        # remove extra newlines
        doc = re.sub(r'[\r|\n|\r\n]+', ' ',doc)
        # lemmatize text
        if text_lemmatization:
            doc = lemmatize_text(doc)
        # remove special characters and\or digits
        if special_char_removal:
            # insert spaces between special characters to isolate them
            special_char_pattern = re.compile(r'([{.(-)!}])')
            doc = special_char_pattern.sub(" \\1 ", doc)
            doc = remove_special_characters(doc, remove_digits=remove_digits)
        # remove extra whitespace
        doc = re.sub(' +', ' ', doc)
        # remove stopwords
        if stopword_removal:
            doc = remove_stopwords(doc, is_lower_case=text_lower_case)
        normalized_corpus.append(doc)
    return normalized_corpus

#Taking full text by combining the headline and the body of the article
news_df['full_text'] = news_df["news_headline"].map(str)+ '. ' + news_df["news_article"]
#fitting with the function
news_df['clean_text'] = normalize_corpus(news_df['full_text'])
```

**输出**：

此输出显示了清洗后的文本与预处理前的文本之间的区别：

```
news_df[['clean_text','full_text']]
```

![](img/Figure-1.16.jpg)

**图 1.16：** 预处理前后的文本

例如，看第 6 行，因为我们选择从文本中移除数字和特殊字符，所以可以看到数字和特殊字符的缺失。

### 结论


 
在本章中，我们探讨了为什么预处理是必要的，并了解了需要应用的不同常见文本预处理技术，以最大化数据中的信息提取。我们还学习了如何将其编写为函数，以最大化代码的可重用性。请记住，这些只是常见的预处理技术，仍然有很多技术可以应用。这个列表绝不是完整的。

你现在应该能够理解数据，并识别需要对数据应用哪种类型的预处理。然后有效地，我们编写一个预处理函数并在多个地方使用它。

既然我们已经清理了数据，我们将在下一章中研究将数据转换为数字的不同方法，以便机器也能理解信息并执行我们要求它对数据进行的任何操作。

### 习题

抓取与"COVID-19"相关的推文数据，并对其进行预处理。

### 选择题

1. **NLP 是否专注于计算机与人类（自然）语言之间的交互？**
   1. 是
   2. 否

2. **用于从 HTML 或 XML 文件中抓取数据的包是什么？**
   1. Tweepy
   2. Scrappy
   3. Beautiful Soup
   4. Pandas

3. **用于从 Twitter 抓取数据的包是什么？**
   1. Tweepy
   2. Scrappy
   3. Beautiful Soup
   4. Pandas

4. **_______________ 指的是使用词汇和形态分析来寻找词根。**  
   1. Stemming
   2. Accentend character removal
   3. Lemmetization
   4. preprocessing

5. **NLTK 是什么意思？**
   1. Natural Language processing Tool Kit
   2. Natural Language TalKing
   3. Natural Language Tool Kit
   4. Natural Language ToKen

### 答案

1. **a**
2. **c**
3. **a**
4. **c**
5. **c**

# 第 2 章

## 文本到数字

### 引言

语言是通过多年的进化和人类使用而发展起来的。这使得语言变得如此复杂，以至于我们人类发现很难理解它的一些细微之处。

想象一下，如果我们发现理解自然语言的某些部分很困难，那么任何机器学习模型都只能理解数字，无论它被用于什么目的。因此，有必要将文本转换为数字，以便模型能够理解数据并在其中执行所需的操作。

所以，重要的是以机器能够理解的方式精心设计文本特征。这种将文本转换为数字的过程称为特征编码或特征工程。

### 结构

在本章中，我们将：

* 学习不同类型的编码技术
  * 独热编码
  * 词袋模型
  * N-元组
  * TF-IDF
* 理解这些方法的优缺点
* 将我们所学的知识应用到亚马逊电子评论数据集上

#### 目标

学习本章后，你应该能够：

* 理解 NLP 中不同类型的编码技术
* 识别哪种编码类型可以用于特定的用例
* 理解在使用这些函数时不同的参数，以最大化信息提取

### 特征编码或工程

我们获取数据后首先要做的是数据预处理（当然是在理解数据之后），而编码占据了其中的很大一部分。我们所说的特征是什么意思？我们获得的数据将以行组织，称为观测值，以及按列排列的属性或不同属性，称为`features`（在*第 1 章：基本文本预处理技术*中更详细地讨论了特征）：

![](img/Figure-2.1.jpg)

**图 2.1：** 描述特征提取的图像

我们将某一特定列中的文本转换为特征向量，这些向量的填充方式取决于我们使用的编码类型。在本章中，我们将看到不同类型的传统文本到数字转换技术，这些技术被广泛使用：

* 独热编码
* 词袋模型
* TF-IDF

### 独热编码

如果你不是机器学习的新手，你可能已经遇到过这个叫做`One-hot encoding`的东西。独热编码是将列中的文本或分类数据转换为单独列的过程，或者将文本或分类数据转换为二进制向量的过程。

例如：考虑以下数据：

| **Synod.** | **Document** |
| 1 | I felt happy because I saw the others were happy. |
| 2 | We live for freedom; we love our freedom. |
| 3 | I feel happy enjoying freedom. |

**表 2.1：** 显示样本数据

在这里，我们有样本文本，在将其转换为数字之前，我们需要对其进行一些基本的预处理。

### 语料库

**什么是语料库？**

corpus 一词在拉丁语中字面意思是 body，是文本的集合。这个文本集合通常来自单一语言，如果它包含多种语言的文本，则称为多语言语料库。

#### 代码

我们将首先手动执行独热编码，以详细了解其工作原理。考虑以下样本语料库：

```
docA = " We live for the freedom we love our freedom"
docB = "I feel happy enjoying freedom"
```

独热编码将文本转换为向量，如果单词出现在句子中，则权重被赋值为 1。所以，让我们现在对这组文本进行分词：

```
ohA = docA.split(" ")
ohB = docB.split(" ")
ohB
```

**输出**：

![](img/Figure-2.2.jpg)

**图 2.2：** 显示分词后的文档 B 的输出

现在，我们有了单词列表，向量的形状是所有文档中不同单词的总数。所以，下一步是找到所有文档中所有不同单词的集合：

```
wordSet= set(ohA).union(set(ohB))
#all words in all bags/documents
wordSet
```

然后我们创建一个字典来保存单词的权重，然后对每个单词，如果单词出现在文档中，则赋值为 1：

```
wordDictA = dict.from(wordSet, 0)
wordDictB = dict.from(wordSet, 0)
for word in ohA:
    wordDictA[word]=1
for word in ohB:
    wordDictB[word]=1
wordDictA
```

**输出**：

![](img/Figure-2.3.jpg)

**图 2.3：** WordSet 和单词存在字典的输出：文档 A

最后，让我们将它们转换为矩阵：

```
import pandas as pd
pd.DataFrame([wordDictA, wordDictB],index = ['doc1','doc2'])
```

如前所述，输出将是一个二进制矩阵，其中 1 表示该特定单词在该文档中的存在，0 表示该单词在该文档中的缺失：

![](img/Figure-2.4.jpg)

**图 2.4：** 独热编码输出

我们现在已经手动将句子转换为独热向量。但在我们的程序中，我们通常使用流行的机器学习库`sklearn`将文本转换为独热向量。

### 创建文本语料库

在继续之前，第一步将是导入我们需要的必要包。你可以用不同的方式导入，这在*第 1 章：基本文本预处理技术*中有详细解释（如有需要，请参考）：

```
import pandas as pd
import numpy as np
pd.options.display.max_colwidth = 200
corpus = ['I feel happy because I saw the others were happy.',
          'We live for freedom, we love our freedom.',
          'I feel happy enjoying the freedom.'
         ]
corpus = np.array(corpus)
corpus_df = pd.DataFrame({'Document': corpus})
corpus_df = corpus_df[['Document']]
corpus_df
```

**输出**：

![](img/Figure-2.5.jpg)

**图 2.5：** 样本语料库输出


 
按照顺序，将文本转换为数字是任何项目的最后一步，在此之前我们会执行所有数据清洗技术。

### 一些基本的预处理

在开始实际代码之前，我们总是需要确保导入了必要的包。以下是导入包的方式：

```
import nltk

nltk.download('stopwords')

nltk.download('punkt')

import re

stop_words = nltk.corpus.stopwords.words('english')

ps = nltk.porter.PorterStemmer()

def normalize_document(doc):

    # lower case and remove special characters\whitespaces
    doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)
    doc = doc.lower()
    doc = doc.strip()

    # tokenize document
    tokens = nltk.word_tokenize(doc)

    # filter stopwords out of document
    filtered_tokens = [token for token in tokens if token not in stop_words]

    # re-create document from filtered tokens
    doc = ' '.join(filtered_tokens)
    doc = ' '.join([ps.stem(word) for word in doc.split()])

    return doc

normalize_corpus = np.vectorize(normalize_document)

norm_corpus = normalize_corpus(corpus)

norm_corpus
```

我们从文本中移除特殊字符，然后将文本转换为小写。去除不需要的空格，然后进行分词。分词后，我们去除停用词，然后进行词干提取。

**输出**：

![](img/Figure-2.6.jpg)

**图 2.6：** 预处理后的文档

这里，我们从 `sklearn` 包中导入 `CountVectorizer` 函数，然后设置 `binary = True`，这将把规范化的单词列表转换为独热向量：

```
from sklearn.feature_extraction.text import CountVectorizer

cv = CountVectorizer(min_df=0., max_df=1, binary=True)

cv_matrix = cv.fit_transform(norm_corpus)

cv_matrix = cv = cv_matrix.toarray()

cv_matrix
```

### Min_df

如果给定浮点值，例如 `min_df = 0.1`，那么它会忽略出现在少于 10% 文档中的词项。

如果给定整数值，例如 `min_df = 10`，那么它会忽略出现在少于 10 个文档中的词项。

### Max_df

如果给定浮点值，例如 `max_df = 0.9`，那么它会忽略出现在超过 90% 文档中的词项。

如果给定整数值，例如 `max_df = 50`，那么它会忽略出现在超过 50 个文档中的词项。

**输出**：

让我们看看使用 sklearn 库进行独热转换后的文档输出：

![](img/Figure-2.7.jpg)

**图 2.7：** 独热编码后的文本

这是将文本转换为数字的最简单方法，当单词存在于文档中时赋值为 1，不存在时赋值为 0。最终输出是一个二元向量。随着向量大小的增加，计算能力（即处理所需的时间）呈指数级增长。

### 局限性

尽管我们可以将文本转换为向量，但我们只能知道某个特定单词是否存在。那么单词在文档中出现的顺序和上下文呢？文本向量存在一些缺点，如下所示。

* 缺乏上下文
* 无法确定单词的顺序
* 缺失单词的出现频率

### 词袋模型

词袋模型是从文本数据中提取特征的非常流行的模型。它是将文本数据转换为词项向量的过程。词项向量是用于将文本转换为数字的代数模型。

文档 D 的向量可以用数学方式表示为：

`D[vs] = {W[D1] + W[D2] + W[D3] ,…...., W[DN]}`

其中，

`W[D]` — 代表不同的单词，

每个单词的权重是该单词在该文档中的频率。

#### 代码

我们将首先手动执行词袋模型，以便详细了解其工作原理。

考虑以下示例语料库：

```
docA = "We live for the freedom we love our freedom"

docB = "I feel happy enjoying freedom"
```

词袋模型将文本转换为词向量，权重根据单词在文档中的出现频率分配。所以现在让我们对这组文本进行分词：

```
bowA = docA.split(" ")

bowB = docB.split(" ")

bowB
```

**输出**：

![](img/Figure-2.8.jpg)

**图 2.8：** 文档 A 的分词结果

我们现在拥有的是每个文档中的单词列表。结果向量的总列数将是所有文档中不同单词的长度。所以我们下一步是找出所有不同的文档：

```
wordSet= set(bowA).union(set(bowB))

#all words in all bags/documents

wordSet
```

然后我们将创建一个字典来保存单词的计数，然后统计每个单词的词频：

```
wordDictA = dict.fromkeys(wordSet, 0)

wordDictB = dict.fromkeys(wordSet, 0)

for word in bowA:

    wordDictA[word]+=1

for word in bowB:

    wordDictB[word]+=1

wordDictA
```

**输出**：

![](img/Figure-2.9.jpg)

**图 2.9：** WordSet 的输出和单词计数字典：文档 A

最后，让我们将它们转换为矩阵：

```
import pandas as pd

pd.DataFrame([wordDictA, wordDictB],index = ['doc1','doc2'])
```

**输出**：

![](img/Figure-2.10.jpg)

**图 2.10：** 词袋模型作为矩阵的输出

我们已经手动执行了词袋模型。但在大多数情况下，我们会使用 sklearn 中的 BOW 函数。

### 使用 sklearn 执行词袋模型

我们将使用与独热编码相同的语料库来进行 bow（词袋），这样我们可以区分两种技术的工作方式：

```
from sklearn.feature_extraction.text import CountVectorizer

cv = CountVectorizer(min_df=0., max_df=1.)

cv_matrix = cv.fit_transform(norm_corpus)

cv_matrix = cv_matrix.toarray()

# get all unique words in the corpus
vocab = cv.get_feature_names()

# show document feature vectors
pd.DataFrame(cv_matrix, columns=vocab,index = ['doc1','doc2','doc3'])
```

**输出**：

![](img/Figure-2.11.jpg)

**图 2.11：** 使用 sklearn 的词袋模型作为矩阵的输出及其单词列表

现在让我们看看要比较的文本，以确认计数是否被正确捕获：

![](img/Figure-2.12.jpg)

**图 2.12：** 语料库中的文本

在这里，如果我们查看输出并进行分析，可以清楚地看到 `count_vectorizer` 非常好地捕获了每个单词的计数。

### 独热编码与词袋模型的区别

正如我们可以从上述过程中非常清楚地看到的，独热编码不考虑单词的频率或出现次数。而词袋模型会跟踪单词的计数，这将为我们提供关于文本的额外信息。

例如：

* **句子 1**：This food tastes very good.
* **句子 2**：This food tastes very bad.

如果我们看这两个句子，可以轻易地说句子二比第一句表达了更强烈的厌恶。所以，当我们看句子的极性时，第二句会表达更强烈的极性：

![](img/Figure-2.13.jpg)

**图 2.13：** 独热编码和词袋模型的输出对比

词袋模型（`bow`）可以帮助我们避免信息丢失。

### 局限性

词袋模型不能告诉我们任何关于数据空间排列的信息，比如下一个词是什么，使用的上下文是什么等。所以我们可以使用 N-gram 来甚至从文本中捕获空间信息。

### N-gram 模型

这里，N-gram 是序列中连续单词的组合。二元组（Bi-grams）是取在一起的 2 个单词，其中 N = 2，三元组（tri-grams）是取在一起的 3 个单词，其中 N = 3，依此类推：

```
bv = CountVectorizer(ngram_range=(2,2))
```


 
 ```
`bv_matrix = bv.fit_transform(norm_corpus)`

`bv_matrix = bv_matrix.toarray()`

`vocab = bv.get_feature_names()`

`pd.DataFrame(bv_matrix, columns=vocab, index = ['doc1','doc2','doc3'])`

**输出**：

![](img/Figure-2.14.jpg)

**图 2.14：** 二元语法模型的输出展示

输出显示了每个特征，其中二元语法代表文本中的两个词的序列。

### 局限性

尽管词袋模型捕获了词频，但可能存在一些在所有文档中都出现的词，这些词可能会主导或掩盖其他词的权重。

### TF-IDF

文本数据中的词有两种频率：相对频率和绝对频率。相对频率与词在文档内的计数相关，绝对频率与词在所有文档中的频率相关。词袋模型只关注词的相对频率，而 TF-IDF 同时关注相对频率和绝对频率。这在很多情况下很有帮助，因为有些词在所有文档中出现很多次，可能会掩盖那些出现不那么频繁但很重要的其他特征。

这就是 TF-IDF 的用武之地。其中 `TF` 代表 `词频`（Term Frequency），`IDF` 代表 `逆文档频率`（Inverse Document Frequency）。

数学上：

`TFIDF = TF * IDF`

其中，

`TF` 和 `IDF` 是两个不同的矩阵。

这里，词频矩阵是在词袋模型中生成的。也可以有其他表示形式，因为独热编码的矩阵输出也可以作为词频。

逆文档频率是每个词在所有文档中的文档频率的倒数：

![](img/c02eq-1.jpg)

其中，

`IDF` — 这里代表 `逆文档频率`，`IDF(w)` 代表词 `w` 的 `IDF`。这里是文档总数（`c`）除以包含该词的文档数（`df(w)`）的对数。这个频率可能为零，为避免除以零错误，我们在分母中加 1。然后我们在 log 后的整个项上加 1，以不忽略那些 IDF 可能为 0 的项。

#### 代码

我们将首先手动执行 TF-IDF 模型，以详细了解其工作原理。考虑以下样本语料库：

`docA = " We live for the freedom we love our freedom"`

`docB = "I feel happy enjoying freedom"`

然后，我们执行与词袋模型相同的操作：

`bowA = docA.split(" ")`

`bowB = docB.split(" ")`

`bowB`

**输出**：

![](img/Figure-2. sentence15.jpg)

**图 2.15：** 文档 B 分词后的输出

将文本拆分为词后，我们创建一个词字典，并为每个词添加 0 作为虚拟值来开始：

`wordSet= set(bowA).union(set(bowB))`

`#所有词袋/文档中的所有词`

`wordDictA = dict.fromkeys(wordSet, 0)`

`wordDictB = dict.fromkeys(wordSet, 0)`

然后，我们计算语料库中两个文档的词频矩阵：

```
def computeTF(wordDict, bow):
    tfDict = {}
    bowCount = len(bow)
    for word, count in wordDict.items():
        tfDict[word] = count / float(bowCount)
    return tfDict

tfBowA = computeTF(wordDictA, bowA)
tfBowB = computeTF(wordDictB, bowB)
```

计算完词频后，我们计算语料库中文档的逆文档频率：

```
def computeIDF(docList):
    import math
    idfDict = {}
    N = len(docList)
    #统计包含词 w 的文档数量
    idfDict = dict.fromkeys(docList[0].keys(),0)
    for doc in docList:
        for word, val in doc.items():
            if val > 0:
                idfDict[word] +=1
    #用 N 除以 上面的分母，取对数
    for word, val in idfDict.items():
        idfDict[word]= math.log(N / float(val))
    return idfDict

idfs = computeIDF([wordDictA, wordDictB])
```

现在我们已经计算了 `词频` 矩阵和 `逆文档频率` 矩阵，让我们编写一个函数来计算 TF-IDF：

```
def computeTFIDF(tfBow, idfs):
    tfidf = {}
    for word, val in tfBow.items():
        tfidf[word] = val * idfs[word]
    return tfidf

tfidfBowA = computeTFIDF(tfBowA, idfs)
tfidfBowB = computeTF
```


 
 ```markdown
`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`doc = ' '.join([ps.stem(word) for word in doc.split()])`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

**输出**:

预处理数据的样本输出可以让我们清楚地了解我们所做的所有预处理步骤：

![](img/Figure-2.20.jpg)

**图 2.20：** 预处理文本的输出

现在让我们继续将此文本转换为独热向量。

### 独热编码

我们将使用 `sklearn` 库中的 `CountVectorizer` 将特征转换为向量。我们将使用参数 binary 并将其设置为 `True` 以获得独热向量：

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(min_df=0., max_df=1, binary=True)`

`cv_matrix = cv.fit_transform(norm_corpus)`

`cv_matrix = cv_matrix.toarray()`

`# get all unique words in the corpus`

`vocab = cv.get_feature_names()`

`# show document feature vectors`

`count_vec = pd.DataFrame(cv_matrix, columns=vocab)`

`count_vec.shape`

**输出**:

`(500, 4754)`

### 词袋模型

类似于独热编码的做法，我们将使用 `sklearn` 库将文本转换为词袋模型，但让 binary 为 False，这是默认值：

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(min_df=0., max_df=1.)`

`cv_matrix = cv.fit_transform(norm_corpus)`

`cv_matrix = cv_matrix.toarray()`

`# get all unique words in the corpus`

`vocab = cv.get_feature_names()`

`# show document feature vectors`

`count_vec = pd.DataFrame(cv_matrix, columns=vocab)`

`count_vec.shape`

**输出**:

![](img/Figure-2.21.jpg)

**图 2.21：** Count Vectorizer 的形状

独热编码和词袋矩阵的样本输出如下：

![](img/Figure-2.22.jpg)

**图 2.22：** 独热编码和词袋矩阵的样本输出

当我们将独热向量和词袋向量的输出并排查看时，可以清楚地看到两者之间的区别。

### N-gram 词袋模型

参数 `ngram_range` 可用于从简单的 CBOW 转换为 n-gram 词袋特征。您可以使用 1, 2 来获取一元组，使用 2, 2 来获取二元组，依此类推：

`from sklearn.feature_extraction.text import CountVectorizer`

`bv = CountVectorizer(ngram_range=(2,2))`

`bv_matrix = bv.fit_transform(norm_corpus)`

`bv_matrix = bv_matrix.toarray()`

`vocab = bv.get_feature_names()`

`bi_gram = pd.DataFrame(bv_matrix, columns=vocab)`

`bi_gram.shape`

**输出**:

![](img/Figure-2.23.jpg)

**图 2.23：** 使用 n-gram 特征的 Count Vectorizer 形状

现在让我们看看 2-Gram CBOW 模型的样本输出：

![](img/Figure-2.24.jpg)

**图 2.24：** N-gram 矩阵的样本输出

如前所述，N-gram 输出可以通过 `sklearn` 实现，只需对参数 `ngram_range` 进行更改。

### 项目 -2

我们将用于此项目的数据是从 SMS 收集的数据；该数据已被标记为是否是 `Spam` 消息（`ham`，即非垃圾邮件）。消息为英文（共 5,574 条）。标记由人工完成。数据集的原始链接可在 [`archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection`](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection) 找到。

使用 sklearn 为以下内容生成 TF-IDF 特征向量。

### 加载数据集

第一步是导入我们需要的必要包。还有其他一些导入方法在 *第 1 章：基本文本预处理技术* 中讨论过（如有需要请查阅）：

`import pandas as pd`

`import numpy as np`

`data = pd.read_excel(r'spam.xlsx')`

`data.head()`

**输出**:

![](img/Figure-2.25.jpg)

**图 2.25：** 数据集的前 10 行

由于这个语料库非常大，我们将取 500 行并从此集合中删除不需要的列以供我们使用：

`data = data.iloc[0:500,:2]`

`data.head()`

**输出**:

![](img/Figure-2.26.jpg)

**图 2.26：** 过滤后数据集的前 10 行

与其他数据集相比，这些数据并不太脏，所以让我们对文档执行最少的预处理步骤。

### 一些基本预处理

我们将要执行的预处理步骤完全取决于我们处理的数据。对于这个特定的数据，词干提取、去除特殊字符、转换为小写和停用词去除就足够了，因为文本并不太脏。

`import nltk`

`import re`

`stop_words = nc.corpus.stopwords.words('english')`

`ps = nltk.porter.PorterStemmer()`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in`

`stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`doc = ' '.join([ps.stem(word) for word in doc.split()])`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

**输出:**

![](img/Figure-2.27.jpg)

**图 2.27：** 预处理后的文本

现在我们已经得到了预处理后的文本，让我们继续对其执行 TF-IDF。

### TF-IDF

在上一步中，我们对数据进行了基本预处理。现在让我们创建 TF-IDF 向量——

`from sklearn.feature_extraction.text import TfidfVectorizer`

`tv = TfidfVectorizer(min_df=0., max_df=1., use_idf=True)`

`tv_matrix = tv.fit_transform(norm_corpus)`

`tv_matrix = tv_matrix.toarray()`

`vocab = tv.get_feature_names()`

`tf_idf = pd.DataFrame(np.round(tv_matrix, 2), columns=vocab)`

`tf_idf.shape`

**输出**:

`(500, 1657)`

![](img/Figure-2.28.jpg)

**图 2.28：** TF-IDF 矩阵的输出

正如我们在这里看到的，每个术语都有权重，这是通过将词频和逆文档频率（IDF）相乘得到的。

### 独热编码、词袋模型和 TF-IDF 的比较

|  | **独热编码** | **词袋模型** | **词频-逆文档频率** |

| 工作原理 | 检查单词是否存在于文档中。 | 检查单词是否存在于文档中，如果存在，还会捕获计数以及 N-gram 模型中的特殊排列。 | 检查术语是否存在于文档中，如果存在，则根据 TF 和 DF 的倒数捕获其重要性。 |

| 形状 | 等于所有文档中不同术语的总数。 | 在一元组的情况下等于所有文档中不同术语的数量，在 N-gram 的情况下等于唯一的 n 对配置。 | 等于所有文档中不同术语的总数。 |

| 幅度 | 如果该词出现在特定文档中，则为 1。 | 与词在文档中出现次数相同。 | 是一个归一化值，是词频和 IDF 的乘积结果。 |

**表 2.2：** 比较独热编码、词袋模型和 TF-IDF

### 结论
```


 
在本章中，我们探讨了将文本转换为数字的不同技术。独热编码（One-hot encoding）是根据单词在文档中的存在与否将文本转换为向量的方法。向量的权重仅为 1 或 0。`BOW`（词袋模型）比独热向量略有优势，因为其权重是文档中单词的出现频率。然而，`Bow`并不关心数据的空间排列。因此，我们介绍了 n-gram 模型，它与`BOW`相同，但将单词组合作为序列来处理。随后我们讨论了`TF-IDF`，它考虑了单词在所有文档中的频率，而不仅仅是在单个文档中的频率。

现在你应该能够分析和理解不同类型的文本转数字技术，并知道应该调整哪些参数来生成所需的编码类型，无论是使用`sklearn`还是手动实现。

我们能够通过`Term-Frequency`提供归一化的幅度，并通过`TF-IDF`提供文档频率的倒数，同时通过`N-Gram`模型获得特殊的排列组合。但我们无法获取关于文本数据上下文的信息，而这对于识别潜在模式（文本挖掘）可能非常重要。我们将在下一章中讨论用于捕捉文本上下文的方法。

### 习题

1. 使用我们编写的手动函数，为项目 1 中使用的数据生成所有编码。

2. 使用我们编写的手动函数，为项目 2 中使用的数据生成所有编码。

### 选择题

1. `One–hot encoding captures the frequency of the occurrence of the words in a document.`

    1. Yes

    2. No

2. `What is the package used for performing the text vectorization in Python?`

    1. `Tweepy`

    2. `Scrappy`

    3. `Sklearn`

    4. `Pandas`

3. `What does IDF stand of in TF-IDF?`

    1. Intelligent Document Frequency

    2. Inverse Document Frequency

    3. Inherent Digital Foundation

    4. Internal Document Frequency

4. `What is the formula for calculating IDF?`

5. `The N-Gram model becomes unusable as we go above bi-gram as it will have more zeros.`

    1. True

    2. False

### 答案

1. `b`

2. `c`

3. `b`

4. ![](img/c02eq-2.jpg)

5. `a`

# 第 3 章

## 词嵌入

### 引言

尽管`TF-IDF`仍然可以提取关于词频和文档频率的信息，但我们仍然缺乏一种能够提取单词上下文信息的有效技术。

除了掌握任何语言中的所有单词之外，主要能力在于理解所有这些单词的含义，以及它们在给定上下文中如何构成句子。例如：

`"Tom hugged his wife! So did Hank."`

现在，看看上面的句子。这句话说汤姆拥抱了他的妻子，还说汉克也是！那么，汉克拥抱了汤姆的妻子吗？数据中可能存在这种歧义。因此，有必要清楚地理解数据的上下文。这些词嵌入对于理解文本的上下文非常重要，其中每个单词被转换为一个词向量，这有助于找到相似的单词。

### 结构

在本章中，我们将学习：

* 词向量或词嵌入

* 词向量与`TF-IDF`的区别

* 使用词嵌入进行特征工程

* `Word2Vec`

* `t-SNE`

* `GloVe`模型

* `FastText`

* `t-SNE`可视化

* 使用`FastText`查找异常词

* 比较`Word2Vec`、`GloVe`和`FastText`

* 使用预训练词嵌入

#### 目标

学习本章后，你应该能够：

* 获取任何数据/文本并将其转换为向量。

* 对任何给定文本应用`Word2Vec`、`GloVe`和`FastText`等不同技术。

* 区分词向量、词袋模型和`TF-IDF`。

* 使用任何文本创建和比较`Word2Vec`、`GloVe`和`FastText`。

### 词向量或词嵌入

表示单词含义的简单数字向量称为词向量。在这里，向量中的每个数字表示该向量的含义作为权重。

在*第 1 章：基本文本预处理技术*中，我们讨论了特征工程是创建更好、更高性能模型的关键。如前所述，虽然`CBOW`和`TF-IDF`是从文本数据中提取特征的有效方法，但它们仍然是一袋非结构化的单词。通过使用词嵌入将文本转换为词向量，我们可以提取额外的信息，如结构、语义、序列以及每个文档中周围单词的上下文。

从上述陈述中我们可以观察到，`CBOW`和`TFIDF`模型可能无法捕捉完整的信息。因此，我们将探索更复杂的模型，如`Word Embeddings`（词嵌入）。

### 词嵌入与 TF-IDF 的区别

|  | `Word embeddings` | `TF-IDF matrix` |
| **用途** | 这些是在多维空间中捕捉单词与其他单词相似性的向量。 | 这是一个稀疏矩阵，其中单词带有权重但没有含义。 |
| **训练** | 使用外部大型语料库进行训练。 | 不涉及外部语料库数据。 |
| **内存使用** | 内存使用量非常高。 | 与词嵌入相比，内存使用量较低。 |
| **应用** | 由于它单独应用于每个单词，因此适用于机器翻译等场景。 | 由于它应用于所有文档，因此适用于较大的文件。 |

**表 3.1：** 词嵌入与`TF-IDF`技术的比较

### 使用词嵌入进行特征工程

我们将在本章中介绍以下三种主要的特征工程技术：

* `Word2Vec`

* `Glove`

* `Fast Text`

### Word2Vec

由 Google 于 2013 年创建，基于预定义的两层神经网络训练生成单词的向量表示，通过它可以提取高度上下文和语义相似性。这是一种无监督方法，输入大量文本数据，从中创建词汇表，并为词汇表中的每个单词生成相似的词嵌入。

如前所述，当涉及到`word2vec`嵌入时，每个单词都以向量形式表示。现在让我们看一个实现`word2vec`的示例，用于一个样本语料库：

#### 代码

`准备语料库`：

```python
import pandas as pd
import numpy as np
pd.options.display.max_colwidth = 200
corpus = ['This has been a rainy weather.',
'Tamil Nadu capital only one with bad weather',
'Animals to get tokens under new regulations set by Tamil Nadu Government',
'Food and nutrition are the way that we get fuel',
'Biriyani is one of the most liked food in India',
'Tiger is the national animal of India',
'Sunny weather is when the sun shines',
'Fox is the smartest among animals']
labels = ['weather', 'weather', 'animals', 'food', 'food', 'animals', 'weather', 'animals']
corpus = np.array(corpus)
corpus_df = pd.DataFrame({'Document': corpus, 'Category': labels})
corpus_df = corpus_df[['Document', 'Category']]
corpus_df
```

`输出`：

![](img/Figure-3.1.jpg)

**图 3.1：** 样本语料库及其分类为各类别的输出

`预处理`：

```python
import nltk
import re
stop_words = nltk.corpus.stopwords.words('english')
def normalize_document(doc):
    # lower case and remove special characters\whitespaces
    doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)
    doc = doc.lower()
    doc = doc.strip()
    # tokenize document
    tokens = nltk.word_tokenize(doc)
    # filter stopwords out of document
    filtered_tokens = [token for token in tokens if token not in stop_words]
```


 
 ```markdown
`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

**输出：**

![](img/Figure-3.2.jpg)

**图 3.2：** 文本经过归一化并转换为向量后的输出

### 从 Gensim 导入 Word2Vec 模型

Gensim 是一个开源库，可用于无监督自然语言处理。它已经包含了 `word2vec`、`fastText` 等模型的实现。这使我们能够选择诸如词向量维度、窗口大小（决定给定词前后包含多少个上下文词）以及词在训练数据中出现的最小次数等参数，以获得高质量的结果。

那么，让我们现在来理解这些术语的含义。考虑以下句子：

**This has been a rainy weather.**

假设这里的窗口大小为 3，Skip-gram 为 1。给定一个特定词和窗口大小 3，我们将以该特定词为中心，在窗口内形成词对。

**has** been a rainy weather – (`this`, `has`)

**This** **been** a rainy weather – (`has`, `this`),(`has`, `been`)

This **has** **a** rainy weather – (`been`, `has`),(`been`, `a`)

对于每个词，在窗口大小为 3 的情况下，会在特定词的两侧各选择一个词。

在这里，假设有 (`tamil`, `food`) 和 (`tamil`, `nadu`) 这样的词对，(`tamil`, `nadu`) 这个词对会在很多地方一起出现，而 (`tamil`, `food`) 则不然，所以当我们查找 `tamil` 时，输出为 `nadu` 的概率将大于 `food`，因为 `food` 这个词可以与许多其他实体相关联。

**代码：**

`import nltk`

`from gensim.models import word2vec`

`tokenized_corpus = [nltk.word_tokenize(doc) for doc in norm_corpus]`

`# 设置各种参数的值`

`feature_size = 15 # 词向量维度`

`window_context = 20 # 上下文窗口大小`

`min_word_count = 1 # 最小词频`

`sg = 1 # skip-gram 模型`

`w2v_model = word2vec.Word2Vec(tokenized_corpus, size=feature_size,`

`window=window_context, min_count = min_word_count,`

`sg=sg, iter=5000)`

现在我们已经拟合了模型，让我们检查某个特定词的向量，比如 `weather`：

`w2v_model.wv['weather'], w2v_model.wv['weather'].shape`

**输出：**

![](img/Figure-3.3.jpg)

**图 3.3：** 特定词 "weather" 的输出向量及其形状

向量的形状为 15，这正是我们之前指定的 `feature_size`。

### t-SNE

t-SNE 代表 t-分布随机邻域嵌入。这是一种无监督学习技术，主要用于高维数据的可视化以及数据探索目的。嵌入的可视化如下：

`import matplotlib.pyplot as plt`

`%matplotlib inline`

`# 可视化嵌入`

`from sklearn.manifold import TSNE`

`words = w2v_model.wv.index2word`

`wvs = w2v_model.wv[words]`

`tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)`

`np.set_printoptions(suppress=True)`

`T = tsne.fit_transform(wvs)`

`labels = words`

`plt.figure(figsize=(12, 6))`

`plt.scatter(T[:, 0], T[:, 1], c='orange', edgecolors='r')`

`for label, x, y in zip(labels, T[:, 0], T[:, 1]):`

`plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0), textcoords='offset points')`

![](img/Figure-3.4.jpg)

**图 3.4：** 语料库中词语的可视化表示，两个词越接近，它们的关联性或连接性就越强。

众所周知，Word2Vec 已经用更大的语料库训练过，因此可以轻松识别和区分句子中不同词语的不同上下文。将向量可视化为数据框：

`vec_df = pd.DataFrame(wvs, index=words)`

`vec_df.head(20)`

**输出：**

![](img/Figure-3.5.jpg)

**图 3.5：** 我们样本语料库中的词语作为向量在数据框中的表示

### 词语相似度数据框

第一步是导入必要的包。这是你需要导入包的方式——

`import numpy as np`

`from sklearn.metrics.pairwise import cosine_similarity`

`similarity_matrix = cosine_similarity(vec_df.values)`

`similarity_df = pd.DataFrame(similarity_matrix, index=words,`

`columns=words)`

`similarity_df.head(10)`

**输出：**

![](img/Figure-3.6.jpg)

**图 3.6：** 确定词语之间的相似度，并找到同一方向上最近的词

`feature_names = np.array(words)`

`similarity_df.apply(lambda row: feature_names[np.argsort(-row.values) [1:4]], axis=1)`

![](img/Figure-3.7.jpg)

**图 3.7：** 从我们在上一步获得的数据框中，排序前 3 个词

### 全局向量（GloVe）模型

全局向量模型是一种无监督学习模型，用于发现词语在更大语料库中共同出现的频率。它是一种基于计数的模型。在这种方法中，我们将从共现矩阵中找出词语之间的语义关系。

#### 那么，既然已经有 Word2Vec 了，为什么还要用 GloVe 呢？

GloVe 的主要优势在于，与 Word2Vec 不同，GloVe 不依赖于文档提供的词语局部上下文信息。而是在全局层面获取信息以得到词向量。

*"You will know a word by the company it keeps."*

*– J.R. Firth*

所以在词向量中，我们形成词语元组，然后使用这些元组输入模型，预测词语的上下文。

示例：

如果我们取句子 *The food was the best*。

Word2Vec 无法捕捉诸如句子中的 *The* 这个词对于 food 和 best 来说是否具有特殊上下文，或者它只是一个停用词这样的信息。

#### GloVe 如何克服 Word2Vec 的这一缺点？

GloVe 旨在创建一个词-上下文共现矩阵。对于我们这个例子，窗口大小为 1 的共现矩阵如下：

|  | **the** | **food** | **was** | **best** |
| **the** | 0 | 1 | 1 | 1 |
| **food** | 1 | 0 | 1 | 0 |
| **was** | 1 | 1 | 0 | 0 |
| **best** | 1 | 0 | 0 | 0 |

**表 3.2：** 我们示例中窗口大小 = 1 的共现矩阵

然后我们对这个矩阵进行矩阵分解以进行近似。现在我们已经知道了近似的词-上下文矩阵，我们再从**词-特征**（**WF**）矩阵和**特征-上下文**（**FC**）矩阵中找到相同的 WC 矩阵，并尝试对其进行分解：

**WC = WF x FC.**

我们的主要目标是通过为 WF 和 FC 分配随机权重，然后得到 WC'（WC 的近似值），来重建我们已经拥有的**词-上下文**矩阵。我们将误差定义为它与 WC 接近程度的度量。我们使用**随机梯度下降**（**SGD**）来最小化误差。**词-特征**（**WF**）矩阵就是词语的词嵌入。这里的 F 是这些向量的维度，可以预先设置。

### 使用 Spacy 的 GloVe 模型

让我们使用开源包 `spacy` 来实现 GloVe 模型。如果你已经安装了 Spacy，我们将使用 `en_vectors_web_lg`，其中每个词向量的维度为 300，并且使用 common crawl 配合 GloVe 训练得到。

安装说明：

`# 使用以下命令安装 spaCy`

`>pip install -U spacy`

或

`>conda install -c conda-forge spacy`

下载 Spacy 英语模型和 Spacy 英语词向量模型。Spacy 中模型包的一般命名约定是 `[lang]_[name]`。这里，我们将要下载的是维度为 300 的那个。

`en_vectors_web_lg` – 表示我们将下载用于网络文本的大型英语语言向量。大小可以是 (`sm`、`md` 或 `lg`)：

`!python -m spacy download en`

`!python -m spacy download en_vectors_web_lg`

### 加载下载的向量模型
```


 
在加载特定模型之前，我们需要导入必要的库，以便访问数据——

```
import spacy
import en_vectors_web_lg
nlp = en_vectors_web_lg.load()
total_vectors = len(nlp.vocab.vectors)
print('Total word vectors:', total_vectors)
```

**输出**：

![](img/Figure-3.8.jpg)

**图 3.8：** `en_vectors_web_lg` 中向量总数的输出

### 词向量数据框

在将数据转换为词向量时，第一步是获取整个语料库中出现的唯一词汇——

```
unique_words = list(set([word for sublist in tokenized_corpus for word in sublist]))
word_glove_vectors = np.array([nlp(word).vector for word in unique_words])
vec_df = pd.DataFrame(word_glove_vectors, index=unique_words)
vec_df.head()
```

**输出**：

![](img/Figure-3.9.jpg)

**图 3.9：** 我们根据整个语料库中的唯一词汇创建了数据框（GloVe 模型）

这里，我们使用了维度为 300 的词向量模型，因此得到了 300 列。

### t-SNE 可视化

在以下步骤中，我们将尝试创建 t-SNE 向量，然后对其进行可视化，以便更好地理解——

```
tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=3)
np.set_printoptions(suppress=True)
T = tsne.fit_transform(word_glove_vectors)
labels = unique_words
plt.figure(figsize=(12, 6))
plt.scatter(T[:, 0], T[:, 1], c='red', edgecolors='r')
for label, x, y in zip(labels, T[:, 0], T[:, 1]):
    plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0), textcoords='offset points')
```

**输出**：

![](img/Figure-3.10.jpg)

**图 3.10：** GloVe 向量模型的可视化

### 词相似度数据框

为了创建余弦相似度矩阵，我们需要导入必要的库和函数，以便创建余弦相似度矩阵——

```
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
similarity_matrix = cosine_similarity(vec_df.values)
similarity_df = pd.DataFrame(similarity_matrix, index=unique_words, columns=unique_words)
similarity_df.head(10)
```

**输出：**

![](img/Figure-3.11.jpg)

**图 3.11：** 基于余弦相似度创建数据框

```
feature_names = np.array(unique_words)
similarity_df.apply(lambda row: feature_names[np.argsort(-row.values) [1:4]], axis=1)
```

![](img/Figure-3.12.jpg)

**图 3.12：** 根据余弦相似度排序关联度最高的三个词

利用余弦相似度，我们尝试找出了余弦相似度最高的几个相似词。

### fastText

fastText 于 2016 年推出，本质上是对基础版 Word2Vec 模型的改进。这是一个开源的轻量级模型，允许用户进行文本分类、文本表示，并据称具备以下特点：

*   最新的最先进英语词向量。
*   基于维基百科和 Crawl 训练的 157 种语言的词向量。
*   用于语言识别和各种监督任务的模型。

**为什么选择 Fast-text？**

众所周知，Word2Vec 仅将每个词视为单一实体，忽略了词出现的形态结构。而 fastText 则将这些词视为 n-gram 词袋。

例如：

考虑单词：`Success`，设 `n=3`。

那么，fastText 会将该词表示为 `<su, suc, ucc, cce, ces, ess, ss>`，其中

*   `<` —— 表示词的开头
*   `>` —— 表示词的结尾

而单词 `<Success>` 则作为一个整体。这将非常有助于理解前缀、后缀以及较短单词的含义。一旦获得单词的 n-gram 表示，我们将训练一个 skip-gram 模型来获取嵌入向量。

**但这如何有助于更好地理解较短的单词呢？**

考虑单词 `<here>`。如果我们用 `n=3` 来表示该词，将得到 `<he, her, ere, re>`，而单词 `<her>` 与从 `<here>` 派生出的三元组是不同的。

下一段提到的论文（该模型的官方论文）建议我们提取所有 `n≥ 3` 且 `n≤ 6` 的 n-gram。因此，我们将通过 n-gram 嵌入向量的总和或平均值来表示一个单词。由于单词存在 n-gram，罕见单词的字符级 n-gram 出现在许多其他单词中的概率更高，因此更有可能获得良好的表示。

基于论文：《Enriching Word Vectors with Subword Information》

### 使用 Gensim 实现 fastText

与 Word2Vec 类似，我们可以通过设置参数值来选择每个单词的嵌入维度——

```
from gensim.models.fasttext import FastText
### Set values for various parameters
feature_size = 15 # Word vector dimensionality
window_context = 20 # Context window size
min_word_count = 1 # Minimum word count
sg = 1 # skip-gram model
ft_model = FastText(tokenized_corpus, size=feature_size,
window=window_context, min_count = min_word_count,
sg=sg, iter=5000)
```

### t-SNE 可视化

现在让我们为样本数据创建 t-SNE 向量并进行可视化，以便更好地理解其工作原理——

```
### visualize embeddings
From sklearn.manifold
import TSNE
words = ft_model.wv.index2word
wvs = ft_model.wv[words]
tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)
np.set_printoptions(suppress=True)
T = tsne.fit_transform(wvs)
labels = words
plt.figure(figsize=(12, 6))
plt.scatter(T[:, 0], T[:, 1], c='green', edgecolors='k')
for label, x, y in zip(labels, T[:, 0], T[:, 1]):
    plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0),
    textcoords='offset points')
```

**输出**：

![](img/Figure-3.13.jpg)

**图 3.13：** 基于 t-SNE 模型可视化我们的样本文档语料库

```
ft_model.wv['weather'], ft_model.wv['weather'].shape
```

**输出**：

![](img/Figure-3.14.jpg)

**图 3.14：** t-SNE 中各特征的输出分数

上述输出显示了一个大小为 15 的数组，正如我们之前在 `feature_size` 中设置为 15 的那样。

### 使用 FastText 找出异常词

给定一系列单词，使用 fastText 找出其中异常的一个

```
st1 = "rain sunny hat"
print('Odd one out for [',st1, ']:',
ft_model.wv.doesnt_match(st1.split()))
st2 = "government nation sausages"
print('Odd one out for [',st2, ']:',
ft_model.wv.doesnt_match(st2.split()))
```

**输出**：

![](img/Figure-3.15.jpg)

**图 3.15：** 找出异常词

我们尝试使用 FastText 打印出异常词。

### Word2Vec、GloVe 和 FastText 的区别

Word2Vec 和 GloVe 彼此相似。Word2Vec 以文本作为训练数据，生成嵌入向量，无论这些词是否出现在相似的上下文中。另一方面，GloVe 将整个语料库作为输入，找到与两个词在语料库中共同出现概率相关的嵌入向量。FastText 更进一步，考虑了每个词的部分（n-gram），从而能够对未知词进行泛化：

*   FastText 通过生成更好的词嵌入向量来很好地处理罕见词，而 Word2Vec 和 GloVe 则无法做到这一点。
*   词汇表外单词：FastText 利用 n-gram 为这些词汇表外单词生成词嵌入向量。Word2Vec 和 GloVe 无法实现这一点。
*   超参数在训练 FastText 模型时起着非常重要的作用，尤其是选择 n-gram 级别时。
*   生成 FastText 嵌入向量所需的时间比 Word2Vec 和 GloVe 更长。
*   FastText 的内存需求也更大，因为它们需要将大量 n-gram 放入同一个桶中。

### 使用预训练词嵌入


 
我们将使用在 Google News 语料库上预训练的 word2vec 词向量模型。您可以从以下链接下载该模型：[`drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit`](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit)

下载 `gun` 压缩文件并解压。它的扩展名将是 `.bin`。

#### 导入必要的库

现在让我们导入必要的库，并为我们的样本数据构建 Word2Vec 模型：

```
import pandas as pd
import numpy as np
from matplotlib import pyplot
from nltk.tokenize import word_tokenize
import gensim
import os
import nltk
nltk.download('stopwords')
nltk.download('punkt')
import re
%matplotlib inline
import spacy
nlp = spacy.load('en_core_web_sm')
```

### 加载 Word2Vec 模型

从 Gensim 包中加载特定的向量模型：

```
model = gensim.models.KeyedVectors.load_word2vec_format(
'GoogleNews-vectors-negative300.bin', binary=True)
```

### 样本数据初始化

创建样本数据并从数据构建数据框：

```
import pandas as pd
import numpy as np
pd.options.display.max_colwidth = 200
corpus = ['This has been a rainy weather.',
'Tamil Nadu capital only one with bad weather',
'Animals to get tokens under new regulations set by Tamil Nadu
Government',
'Food and nutrition are the way that we get fuel',
'Biriyani is one of the most liked food in India',
'Tiger is the national animal of India',
'Sunny weather is when the sun shines',
'Fox is the smartest among animals']
labels = ['weather', 'weather', 'animals', 'food', 'food', 'animals', 'weather', 'animals']
corpus = np.array(corpus)
corpus_df = pd.DataFrame({'Document': corpus, 'Category': labels})
corpus_df = corpus_df[['Document', 'Category']]
corpus_df
```

**输出**：

![](img/Figure-3.16.jpg)

**图 3.16：** 一个数据框，包含每个`文档及其所属类别，基于我们的样本输入`

### 预处理和分词

如我们所见，进行适当的预处理并将句子转换为单词，以获得合适的词嵌入，这是非常必要的。我们将逐步将其转换为我们需要的格式：

```
stop_words = nltk.corpus.stopwords.words('english')
def normalize_document(doc):
# lower case and remove special characters\whitespaces
doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)
doc = doc.lower()
doc = doc.strip()
### tokenize document
tokens = nltk.word_tokenize(doc)
### filter stopwords out of document
filtered_tokens = [token for token in tokens if token not in stop_words]
### re-create document from filtered tokens
doc = ' '.join(filtered_tokens)
return doc
normalize_corpus = np.vectorize(normalize_document)
norm_corpus = normalize_corpus(corpus)
norm_corpus
tokenized_corpus = [nltk.word_tokenize(doc) for doc in norm_corpus]
```

现在 `tokenized_corpus` 将包含分词后的文本数据。现在让我们从 `tokenized_corpus` 中提取所有唯一的单词。

### 提取唯一单词列表

从给定数据构建语料库时，只有语料库中存在的唯一单词是我们需要的：

```
words= list(set([j for i in tokenized_corpus for j in i]))
len(words)
```

**输出**：

![](img/Figure-3.17.jpg)

**图 3.17：** 存在的唯一单词数量

### t-SNE 可视化

将 t-SNE 模型拟合到我们的数据并进行可视化，以便更好地理解。

```
### visualize embeddings
from sklearn.manifold import TSNE
#words = w2v_model.wv.index2word
wvs = model.wv[words]
tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)
np.set_printoptions(suppress=True)
T = tsne.fit_transform(wvs)
labels = words
plt.figure(figsize=(12, 6ugn6))
plt.scatter(T[:, 0], T[:, 1], c='orange', edgecolors='r')
for label, x, y in zip(labels, T[:, 0], T[:, 1]):
plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0),
textcoords='offset points')
```

**输出**：

![](img/Figure-3.18.jpg)

**图 3.18：** 基于我们样本文档的嵌入 t-SNE 可视化

在前面的图和后面的图中，我们尝试基于不同的方法可视化我们的嵌入向量。

这两张图比较了来自预训练 Word2Vec 的词向量与纯粹基于我们样本语料库构建的 GloVe 的词向量。预训练 Word2Vec 的词向量与仅使用样本语料库构建的向量之间的比较：

![](img/Figure-3.19.jpg)

**图 3.**


 
 # 预处理与分词

如前所述，为了获得合适的词嵌入，进行适当的预处理并将句子转换为单词是极其必要的：

```
def lemmatize_text(text):
    text = nlp(text)
    text = ' '.join([word.lemma_ if word.lemma_ != '-PRON-' else
    word.text for word in text])
    return text

news_df['news_article'] = news_df['news_article'].
apply(lemmatize_text)

corpus = np.array(news_df['news_article'])
corpus_df = news_df

stop_words = nltk.corpus.stopwords.words('english')

def normalize_document(doc):
    # lower case and remove special characters\whitespaces
    doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)
    doc = doc.lower()
    doc = doc.strip()
    # tokenize document
    tokens = nltk.word_tokenize(doc)
    # filter stopwords out of document
    filtered_tokens = [token for token in tokens if token not in
    stop_words]
    # re-create document from filtered tokens
    doc = ' '.join(filtered_tokens)
    return doc

normalize_corpus = np.vectorize(normalize_document)
norm_corpus = normalize_corpus(corpus)
tokenized_corpus = [nltk.word_tokenize(doc) for doc in norm_corpus]
```

现在，`tokenized_corpus` 将包含分词后的文本数据。现在让我们从 `tokenized_corpus` 中提取所有唯一的单词。

### 提取唯一单词列表

为了创建词汇表，我们需要先从语料库中提取存在的唯一单词：

```
words= list(set([j for i in tokenized_corpus for j in i]))
len(words)
```

**输出**：

![](img/Figure-3.22.jpg)

**图 3.22：** 存在的唯一单词数量

### 移除不在词汇表中的单词

这里，可能有些单词是地名或人名，这些词可能不在 Word2Vec 词汇表中。我们需要从我们的单词中移除这些词，以便获得相应的向量表示：

```
for word in words:
    if word not in model.vocab:
        words.remove(word)

len(words)
```

**输出**：

![](img/Figure-3.23.jpg)

**图 3.23：** 移除 Word2Vec 库中不存在的单词后的单词数量

之前有 138 个单词，在移除了 Word2Vec 词汇表中不存在的单词后，只剩下 125 个单词。

### t-SNE 可视化

一旦数据预处理完成，我们现在就来拟合 t-SNE 模型并可视化输出：

```
### visualize embeddings
from sklearn.manifold import TSNE
#words = w2v_model.wv.index2word
wvs = model.wv[words]
tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)
np.set_printoptions(suppress=True)
T = tsne.fit_transform(wvs)
labels = words
plt.figure(figsize=(12, 6))
plt.scatter(T[:, 0], T[:, 1], c='orange', edgecolors='r')
for label, x, y in zip(labels, T[:, 0], T[:, 1]):
    plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0),
    textcoords='offset points')
```

**输出：**

![](img/Figure-3.24.jpg)

**图 3.24：** 基于 Word2Vec 方法，从 inshorts 抓取的本示例文档的向量表示

### 结论

在本章中，我们学习了词嵌入。我们了解了将文本转换为词向量的不同方法。我们看到了三种类型的词嵌入：Word2Vec、GloVe 和 fastText。前两种使用文本作为输入并创建词嵌入，以查找嵌入中单词共现的概率。此外，我们看到 fastText 将每个单词视为 n-gram 以及单词本身。这保留了较短单词的含义，这些单词可能存在于其他单词的 n-gram 中。这保留了整个文本的上下文，因此具有很好的泛化能力。到目前为止，我们学习了如何将文本转换为词嵌入。在下一章中，我们将了解如何根据其上下文对文本或文档进行分类。

### 项目

从 inshorts 抓取数据，并使用 GloVe 获取其词嵌入。

# 第四章

### 主题建模

### 引言

我们生活在一个信息过载的时代。互联网时代随着社交媒体、网站等的兴起，为我们访问和生成数据带来了新的可能性。这使得我们的决策变得更加困难，因为我们被信息所淹没。我们无法花费全部时间来阅读和分类信息。商业的核心在于快速做出重要决策。从数据中提取信息并做出决策并非易事。为了使工作更轻松并快速做出决策，我们首先需要提取海量数据。通过高效且结构化的信息提取方法，我们可以简化决策过程。这种方法被称为主题建模。为了执行主题建模，我们将学习一些技术，这些技术将在本章中讨论。

### 结构

在本章中，我们将学习：

* 主题建模
* 奇异值分解
* 潜在语义索引
* TF-IDF 向量化
* LSI 的优缺点
* 潜在狄利克雷分配
* 生成二元组（词袋模型）
* 使用 Gensim 进行 LDA 及可视化
* 扩展停用词并构建 n-gram 模型
* 创建词项-文档频率和 LDA 模型
* 主导主题识别
* PyLDAvis
* LDA 的缺点
* 构建 TF-IDF 向量化器
* NMF 建模
* NMF 的缺点

#### 目标

学习本章后，你应该能够：

* 获取任何数据/文本并找出文本/数据的主题。
* 对任何给定文本应用潜在语义索引（LSI）和潜在狄利克雷分配（LDA）等不同技术。
* 为任何文本生成词袋模型，可视化输入文本
* 创建词项-文档频率并构建模型。

### 主题建模

它是使用统计和数学建模技术从文档中提取主题的过程。这里的重点在于语料库，因为主题的数量取决于语料库的性质。语料库越多样化，我们拥有的主题就越多。

在继续之前，让我们先了解许多有助于详细理解主题建模的数学概念。这只是对这些概念的概述，并非详细介绍。

#### 单位矩阵

一个只有对角线存在且值为 1 的矩阵称为单位矩阵，其形状为 m × n，其中 m 为行数，n 为列数。

例如，一个 2×2 维的单位矩阵

![](img/c04eq-1.jpg)

#### 酉矩阵

酉矩阵是一个与其自身的转置相乘后结果为 m × n 维单位矩阵的矩阵。

设 `A` 为一个 m × n 的矩阵，则

`A` × `A`[`T`] `= I[m]Xn`

#### 特征值和特征向量

考虑有一个方阵 `B`。例如

![](img/c04eq-2.jpg)

以及一个标量 `λ`，如果

`B` × `λ` = `λ` × `v`

其中是一个非零向量；在这种情况下，这里是特征值，`v` 是矩阵 `B` 的特征向量。类似地，有两种类型：右特征向量和左特征向量，由于寻找特征向量在计算上是一个广泛的过程，我们将使用 Python 来求解。我们将使用 `SciPy` 的线性代数包。

**代码**：

```
import numpy as np
 jeremy import matplotlib.pyplot as plt
import scipy.linalg as la

A = np.array([[3,2],[3,-2]])
print(A)
```

**输出**：

![](img/Figure-4.1.jpg)

**图 4.1：** 打印二维数组

```
eigvals, eigvecs = la.eig(A)
print(eigvals)
```

**输出**：

![](img/Figure-4.2.jpg)

**图 4.2：** 打印前述数组的特征向量

寻找左特征向量：

```
eigvals_left, eigvecs_left = la.eig(A,left = True,right = False)
print(eigvecs_left)
```

**输出**：

![](img/Figure-4.3.jpg)


 
 **图 4.3：** 查找并打印左特征向量

查找右特征向量——函数 `la.eig()` 在未指定的情况下默认查找右特征向量：

`print(eigvecs)`

**输出**：

![](img/Figure-4.4.jpg)

**图 4.4：** 查找并打印左特征向量

### 奇异值分解

这是一种线性代数技术，其中维度为 m × n（m 行 n 列）的矩阵 `M` 可以用三个不同的矩阵表示：

`M[mXn] = U[mXm] S[mXn] Vn[XnT]`

这里，分解可以应用于实数或复数矩阵。分解如下：

- 这里的 `U` 表示酉矩阵，是 `M` 的左特征向量。`S` 是对角矩阵，其对角元素为正实数，`V[T]` 表示酉矩阵，是 `M` 的右特征向量。

现在让我们对给定矩阵执行 SVD。

**代码**：

```
from numpy import array
from scipy.linalg import svd

### define a matrix
A = array([[1, 2], [3, 4], [5, 6]])
print(A)

### SVD
U, s, VT = svd(A)
```

这个概念将在接下来的主题建模实现中使用。我们将在本章中学习以下 3 种主题建模技术：

- 潜在语义索引
- 潜在狄利克雷分析
- 非负矩阵分解

### 潜在语义索引

这是主题建模最基本、最简单的方法之一。它比其他方法更快，因为它只进行矩阵分解。

我们将拥有的矩阵分解为文档矩阵和主题词项矩阵。现在让我们逐步通过 LSI 实现主题建模：

![](img/Figure-4.5.jpg)

**图 4.5：** 潜在语义索引的基本流程

这里的矩阵 `Ut` 是文档-主题矩阵，`V` 是词项-主题矩阵。

**代码**：

导入必要的库并导入数据集：我们需要一些特殊的库，因此首先导入这些库：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from bs4 import BeautifulSoup
import re
### from nltk.corpus import stopwords
import nltk
from nltk import word_tokenize, pos_tag
nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
nltk.download('wordnet')
from sklearn.feature_extraction import text
pd.set_option("display.max_colwidth", 200)
documents = pd.read_csv("Input/Reviews.csv")
```

**一些预处理：**

```
#removing html tags
def strip_html_tags(text):
    soup = BeautifulSoup(text, "html.parser")
    stripped_text = soup.get_text()
    stripped_text = re.sub(r'[\r|\n|\r\n]+', '\n', stripped_text)
    return stripped_text

### Expand contractions
contractions_dict = {
    'didn\'t': 'did not',
    'don\'t': 'do not',
    "aren\'t": "are not",
    "you\'ve": "you have",
    "couldn\'t": "could not",
    "can't": "cannot",
    "cant": "cannot",
    "can't've": "cannot have",
    "'cause": "because",
    "could've": "could have",
    "couldn't": "could not",
    "couldn't've": "could not have",
    "didn't": "did not",
    "didnt": "did not",
    "doesn't": "does not",
    "doesnt": "does not",
    "don't": "do not",
    "dont" : "do not",
    "hadn't": "had not",
    "hadn't've": "had not have",
    "hasn't": "has not",
    "haven't": "have not",
    "he'd": "he had",
    "he'd've": "he would have",
    "he'll": "he will",
    "he's": "he is",
    "how'd": "how did",
    "how'd'y": "how do you",
    "how'll": "how will",
    "how's": "how is",
    "i'd": "i had",
    "i'd've": "i would have",
    "i'll": "i will",
    "i'm": "i am",
    "i've": "i have",
    "isn't": "is not",
    "it'll": "it will",
    "it's": "it is",
    "let's": "let us",
    "ma'am": "madam",
    "mayn't": "may not",
    "might've": "might have",
    "mightn't": "might not",
    "must've": "must have",
    "mustn't": "must not",
    "mustn't've": "must not have",
    "needn't": "need not",
    "needn't've": "need not have",
    "oughtn't": "ought not",
    "oughtn't've": "ought not have",
    "shan't": "shall not",
    "sha'n't": "shall not",
    "shan't've": "shall not have",
    "she'd": "she had",
    "she'd've": "she would have",
    "she'll": "she will",
    "she's": "she is",
    "should've": "should have",
    "shouldn't": "should not",
    "shouldn't've": "should not have",
    "that's": "that is",
    "there's": "there is",
    "they'd": "they had",
    "they'd've": "they would have",
    "they'll": "they will",
    "they're": "they are",
    "they've": "they have",
    "to've": "to have",
    "wasn't": "was not",
    "we'd": "we had",
    "we'd've": "we would have",
    "we'll": "we will",
    "we'll've": "we will have",
    "we're": "we are",
    "we've": "we have",
    "weren't": "were not",
    "what're": "what are",
    "what's": "what is",
    "what've": "what have",
    "when've": "when have",
    "where'd": "where did",
    "where's": "where is",
    "where've": "where have",
    "who'll": "who will",
    "who's": "who is",
    "will've": "will have",
    "won't": "will not",
    "won't've": "will not have",
    "would've": "would have",
    "wouldn't": "would not",
    "wouldn't've": "would not have",
    "y'all": "you all",
    "you'll": "you will",
    "you're": "you are",
    "you've": "you have"
}

contractions_re = re.compile('(%s)' % '|'.join(contractions_dict.keys()))

def expand_contractions(s, contractions_dict=contractions_dict):
    def replace(match):
        return contractions_dict[match.group(0)]
    return contractions_re.sub(replace, s)

### Removing unwanted characters
import re
def remove_unwanted_char(text):
    text = text.replace('www.', '')
    text = text.replace('.com', '')
    text = re.sub('https://','',text)
    text = re.sub('http://','',text)
    text = text.replace('{', '')
    text = text.replace('}', '')
    text = text.replace('amazon','')
    text = text.replace('Amazon','')
    text = text.replace('food','')
    text = text.replace('Food','')
    return text

### Work with only nouns. Use NLTK to get only nouns in the corpus
def nouns(text):
    is_noun = lambda pos: pos[:2] == 'NN'
    tokenized = word_tokenize(text)
    all_nouns = [word for (word, pos) in pos_tag(tokenized)
                 if is_noun(pos)]
    return ' '.join(all_nouns)

documents['Text'] = documents['Text'].apply(strip_html_tags)
documents['Text'] = documents['Text'].apply(expand_contractions)
documents['Text'] = documents['Text'].apply(remove_unwanted_char)
documents['data_nouns'] = pd.DataFrame(documents.Text.apply(nouns))

### Further cleaning, removing stopwords, lemmatizing
import re
temp =[]
my_stop_words = text.ENGLISH_STOP_WORDS
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()
for sentence in documents['data_nouns']:
    sentence = sentence.lower()
    cleaner = re.compile('<.*?>')
    sentence = re.sub(cleaner, ' ', sentence) # Remove html tags
    sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)
    sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing punctuations
    words = [lemmatizer.lemmatize(word) for word in sentence.split()
             if word not in my_stop_words] # removing stopwords and lemm
    temp.append(words)

final_X = temp
sent = []
for row in final_X:
    sequ = ''
    for word in row:
        sequ = sequ + ' ' + word
    sent.append(sequ)

final_X = sent
documents['cleaned'] = final_X
documents.head(2)
```

**输出**：打印预处理后的数据中前两条记录。

![](img/Figure-4.6.jpg)

**图 4.6：** 预处理后打印前两条记录

现在我们已经有了相对干净的数据，接下来将找出数据中每个词的上下文。这可以通过多种方法实现；让我们逐一查看。

### TF-IDF 向量化


 
TF-IDF 是一种衡量词语在多篇文档中相关性的度量方法。每篇文档中的每个词都有相应的 TF 和 IDF 分数。将这两个分数相乘，即可得到该特定词语在整个文档集合中的权重：

```
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer(stop_words='english',
max_features= 1000, # keep top 1000 terms
max_df = 0.5, smooth_idf=True)

X = vectorizer.fit_transform(documents['cleaned'])

X.shape # check shape of the document-term matrix
```

**输出**：检查 TF-IDF 向量的形状。

![](img/Figure-4.7.jpg)

**图 4.7：** TF-IDF 向量的形状

我们已经了解了 TF-IDF 向量的工作原理；现在让我们看看如何构建一个 SVD 模型。

### 构建 SVD 模型

回顾一下，普通 SVD 是将维度为 `nxn` 的矩阵 `A` 分解为 `U`、`S` 和 `V`，它们都具有 `n` 列，而截断 SVD 则将其分解为用户指定列数的矩阵。这也是一种降维方法，类似于 PCA：

```
from sklearn.decomposition import TruncatedSVD

### SVD represent documents and terms in vectors

svd_model = TruncatedSVD(n_components=5, algorithm='randomized', n_iter=100, random_state=122)

svd_model.fit(X)

len(svd_model.components_)
```

**输出：**

![](img/Figure-4.8.jpg)

**图 4.8：** SVD 模型的组件

进一步了解 SVD 并理解其参数：

![](img/Figure-4.9.jpg)

**图 4.9：** SVD 模型中各参数和组件的说明

### 查看主题以及对主题有贡献的词语

遍历 SVD 模型并打印语句：

```
terms = vectorizer.get_feature_names()

for i, comp in enumerate(svd_model.components_):

    terms_comp = zip(terms, comp)

    sorted_terms = sorted(terms_comp, key= lambda x:x[1],

    reverse=True)[:7]

    print(" ")

    print("Topic "+str(i)+": ")

    for t in sorted_terms:

        print(t[0],end = " ")
```

**输出**：

![](img/Figure-4.10.jpg)

**图 4.10：** 从 SVD 模型中打印部分示例语句

我们已经使用 SVD 提取了一些示例句子；现在让我们尝试使用其他方法。

### LSI 的优点和缺点

查找文档之间相似性的最简单方法是对它们进行聚类。但这里的主要缺点在于匹配具有多重含义的词语以及具有相同含义的多个词语。LSI 克服了这一缺点，因为它利用潜在语义空间，借助 SVD 来匹配术语。

但在这里使用 LSI 的主要缺点是，LSI 缺乏适当的概率基础。这些概率模型被广泛用于从大量数据中识别隐藏结构。

### 潜在狄利克雷分配

### 简介

LDA 是第一个用于文本聚类和主题建模的完整概率模型。LSI 和 LDA 之间的共同点在于词袋假设，即不考虑词语的顺序（更多信息请参阅文档 [`www.jmlr.org/papers/volume3/blei03a/blei03a.pdf`](http://www.jmlr.org/papers/volume3/blei03a/blei03a.pdf)）。

#### 工作原理

在这里，LDA 首先假设主题已经生成；然后它利用主题本身来识别最能描述该主题的词语。

- 我们首先选择一个主题。例如，假设选择 `sports`（按照文档的多项式分布）。
- 现在，我们使用这个主题来生成词语。例如，如果我们有 `sports` 这个主题，我们可能会有 20% 关于足球、40% 关于球员、10% 关于球拍等的文档。

我们将通过 Christine Doig 在 [`chdoig.github.io/pygotham-topic-modeling/#/3/2`](http://chdoig.github.io/pygotham-topic-modeling/#/3/2) 中提供的精彩解释来更好地理解这一点，借用该演示中的一些优秀图示：

![](img/Figure-4.11.jpg)

**图 4.11：** LDA 的示意图

这展示了文档单元如何连接，以及主题如何与文档和术语相连。如该图所示，我们假设有 `M` 篇文档和 `N` 个词语，其中我们希望生成的主题数量为 `K`。

![](img/Figure-4.12.jpg)

**图 4.12：** LDA 的可视化表示

现在我们对 LDA 的工作原理有了基本了解。让我们快速看看如何在 Python 中实现它。

**代码**：

```
!pip install wordcloud

import pandas as pd

from sklearn.feature_extraction.text import CountVectorizer

from sklearn.feature_extraction import text

from sklearn.decomposition import LatentDirichletAllocation

import numpy as np

import pickle

import warnings

warnings.filterwarnings("ignore", category=DeprecationWarning)

warnings.filterwarnings('ignore')

import matplotlib.pyplot as plt

%matplotlib inline

from bs4 import BeautifulSoup

import re

import nltk

### from nltk.corpus import stopwords

from nltk import word_tokenize, pos_tag

### from nltk.stem import PorterStemmer

nltk.download('averaged_perceptron_tagger')

nltk.download('wordnet')
```

### 关于数据

我们这里使用的数据是亚马逊评论数据，包含来自亚马逊的 34,000 多条产品评论。这是完整数据集的一个样本，完整数据集可通过 Datafiniti 获取。

让我们首先读取输入的 csv 文件 -

```
df_orig = pd.read_csv("Input/Reviews.csv")
```

### 一些预处理

由于我们已经了解了预处理，让我们将所有函数写在一个名为 `preprocess.py` 的文件中，并在需要时调用它：

```
from preprocess import strip_html_tags, expand_contractions, remove_unwanted_char,

remove_unwanted_char,

nouns, display_topics, showdocs,

get_top_n_words, get_top_n2_words

### Check how many rows have missing values for consumer_complaint_

### narrative column

df_orig.Text.isnull().values.sum()
```

**输出**：

```
0
```

```
### extract only the relevant column for this project

df_orig = df_orig.loc[:,['Text']]

### Exclude all rows with null

df_orig.dropna(inplace=True)

### removing HTML tags from data

df_orig['Text'] = df_orig['Text'].apply(strip_html_tags)

### Expand contractions

df_orig['Text'] = df_orig['Text'].apply(expand_contractions)

### Create a doc id for merging the results back to the original file

df_orig.insert(0, 'Doc_Id', range(0, 0 + len(df_orig)))

df_orig.head()

df = df_orig.loc[:,['Text','Doc_Id']]

### Get the word count for each document

df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))

### Get the word count for each document

df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))

### Summary statistics

df.word_count.describe()
```

**输出**：

![](img/Figure-4.13.jpg)

**图 4.13：** 提取评论数据，将每个词分离为单个实体，并显示汇总统计信息

提取评论数据后，我们进行了一些基本的预处理，然后将每个词分离为单个实体：

```
### just to get a sizable data to work with in this tutorial

df1= df[(df['word_count']>=191)&(df['word_count']<=255)]

### Removing unwanted characters

df1['Text'] = df1['Text'].apply(remove_unwanted_char)

### Top 20 most frequent words

freq = pd.Series(' '.join(df1['Text']).split()).value_counts()[:20]

### Work with only nouns. Use NLTK to get only nouns in the corpus

df1['data_nouns'] = pd.DataFrame(df1.Text.apply(nouns))

### Further cleaning, removing stopwords, lemmatizing

import re

temp =[]

my_stop_words = text.ENGLISH_STOP_WORDS

from nltk.stem import WordNetLemmatizer
```


 
 ```
lemmatizer = WordNetLemmatizer()

for sentence in df1['data_nouns']:
    sentence = sentence.lower()
    cleaner = re.compile('<.*?>')
    sentence = re.sub(cleaner, ' ', sentence) # Remove html tags
    sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)
    sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing punctuations
    words = [lemmatizer.lemmatize(word) for word in sentence.split()
    if word not in my_stop_words]
    # removing stopwords and lemm
    temp.append(words)

final_X = temp
sent = []
for row in final_X:
    sequ = ''
    for word in row:
        sequ = sequ + ' ' + word
    sent.append(sequ)

final_X = sent
# remove unwanted characters, numbers and symbols
df1['cleaned'] = final_X
df1.head(2)
```

**输出**：在获取原始文本后，借助`re`表达式和词形还原器（lemmatizer），我们能够获得清洗后的数据，以及从文本中提取出的名词（单独一列）：

![](img/Figure-4.14.jpg)

**图 4.14：** 显示原始文本、字数、名词和清洗后的文本

在上一节中，我们了解了如何使用`re`（正则表达式）和词形还原器从原始输入数据中提取有意义的文本、名词等。接下来，我们将探讨使用这些清洗后的数据还可以进行哪些其他操作。

### 查看出现频率最高的 20 个词

在上一步中，我们将原始文本转换成了包含字数、预处理后的文本等信息的 DataFrame。现在，让我们对数据进行一些探索性数据分析：

```
### let us see the top 20 words after cleaning
freq_NN = pd.Series
(' '.join(df1['cleaned']).split()).value_counts()[:20]
freq_NN
```

**输出**：我们将查看数据中出现频率最高的 20 个词：

![](img/Figure-4.15.jpg)

**图 4.15：** 显示数据中出现频率最高的 20 个词

在上一主题中，我们从每篇文档（评论）中提取了清洗后的文本、名词和词数。在接下来的章节中，让我们尝试应用一些其他方法。

### 一些 EDA

如果无法可视化我们所做的工作，那效果会大打折扣。因此，让我们用数据来探索一番：

```
#wordcloud
from wordcloud import WordCloud
wordcloud = WordCloud(width = 800, height=500, random_state=21,
max_font_size = 110).generate(str(df1['cleaned']))
plt.figure(1,figsize=(13, 10))
fig = plt.figure(1)
plt.imshow(wordcloud, interpolation="bilinear")
plt.axis('off')
plt.show( )
fig.savefig('wordcloud')
```

**输出**：我们将尝试绘制数据中所有出现的词。根据词的出现频率，词的大小会有明显差异。

![](img/Figure-4.16.jpg)

**图 4.16：** 可视化数据中出现的词

现在，通过直观地看到高频词后，我们有了初步了解，接下来让我们用数字来绘制并查看它们。

### 生成二元词组（BoW）

为了提高模型的效率，让我们将文本转换为二元词组，并观察常用词的词组模式：

```
#Use CountVectorizer to get bigrams to visualize
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer(max_df = 0.95, min_df = 2, stop_words= 'english',
max_features=10000, ngram_range=(1,3))
X = cv.fit_transform(df1['cleaned'])
```

将最常出现的词转换为 DataFrame 以便可视化：

```
top_words = get_top_n_words(df1['cleaned'], n=20)
top_df = pd.DataFrame(top_words)
top_df.columns = ['Word', 'Freq ']
### barplot of most freq words
import seaborn as sns
sns.set(rc={'figure.figsize':(13,6)})
g = sns.barplot(x='Word', y='Freq', data=top_df)
g.set_xticklabels(g.get_xticklabels(), rotation=45)
fig = g.get_figure()
fig.savefig("sns_output.png")
```

**输出**：使用词袋技术，我们将借助`seaborn`包来绘制高频词：

![](img/Figure-4.17.jpg)

**图 4.17：** 文档中最常使用词的条形图

接下来，让我们查看文档中出现频率最高的共现词，也称为二元词组（Bi-Gram）。将最常共现的词转换为 DataFrame 以便可视化：

```
### Most frequently Co-occurring words
### Convert most freq words to dataframe for visuals
top2_words = get_top_n2_words(df1['data_nouns'], n=20)
top2_df = pd.DataFrame(top2_words)
top2_df.columns = ['Bi-gram', 'Freq']
### for bigram wordcloud
top100_words = get_top_n2_words(df1['data_nouns'], n=100)
top100_df = pd.DataFrame(top100_words)
top100_df.columns = ['Bi-gram', 'Freq']
print(top2_df)
### barplot of most freq words
import seaborn as sns
sns.set(rc={'figure.figsize':(13,6)})
h = sns.barplot(x='Bi-gram', y='Freq', data=top2_df)
h.set_xticklabels(h.get_xticklabels(), rotation=45)
fig = h.get_figure()
fig.savefig("sns_output_bigrams.png")
```

**输出**：列出文档中出现频率最高的 20 个二元词组：

![](img/Figure-4.18.jpg)

**图 4.18：** 打印出现频率最高的二元词组及其计数

在上一步中，我们以表格形式查看了前 20 个二元词组。现在，让我们在柱状图中将其可视化。

![](img/Figure-4.19.jpg)

**图 4.19：** 在条形图中可视化上表

我们可以看到，与其他词相比，少数二元词组的出现频率非常高。这意味着什么？！让我们进一步探索并找出答案。将两个词之间的空格替换为`_`并进行可视化：

```
top100_df['Bi_gram'] = top100_df['Bi-gram'].str.replace(' ','_')
from wordcloud import WordCloud
wordcloud = WordCloud(width=800, height=500, random_state=21, max_font_size=110).generate(str (top100_df['Bi_gram']))
plt.figure(1,figsize=(13, 10))
fig=plt.figure(1)
plt.imshow(wordcloud, interpolation="bilinear")
plt.axis('off')
plt.show()
fig.savefig('wordcloud_bigram')
```

**输出**：与其仅以表格形式查看，不如直观地看看。

![](img/Figure-4.20.jpg)

**图 4.20：** 直观查看

从 Count Vectorizer 中获取特征名称：

```
no_features = 10000
cv_feature_names = cv.get_feature_names()
print('Vocabulary has %d distinct terms' % len(cv_feature_names))
```

**输出**：

`Vocabulary has 10000 distinct terms`

### LDA 模型拟合

下一步是将样本数据拟合到 LDA 模型中。在参数中，我们将指定组件数量。你可以进一步探索`LatentDirichletAllocation()`函数中的更多参数：

```
no_topics = 5
from sklearn.decomposition import LatentDirichletAllocation
LDA = LatentDirichletAllocation(n_components=5, random_state=42).fit(X)
def display_topics(model, feature_names, no_top_words):
    col1 = 'topic'
    col2 = 'top_ten_words'
    dct = {col1: [], col2: []}
    for topic_idx, topic in enumerate(model.components_):
        dct[col1].append(str(topic_idx))
        dct[col2].append(" ".join([feature_names[i]
        for i in topic.argsort() [:-no_top_words - 1:-1]]))
    return pd.DataFrame.from_dict(dct)
```

每个主题的前 10 个词：

```
no_top_words = 10
topic_word = display_topics(LDA, cv_feature_names, no_top_words)
topic_word
```

**输出**：

![](img/Figure-4.21.jpg)

**图 4.21：** 基于 LDA 技术创建 DataFrame 并查看其前几行数据

每个主题的主题：

```
no_top_words = 1
topic_word_3 = display_topics(LDA, cv_feature_names, no_top_words)
topic_word_3['Theme'] = topic_word_3.top_ten_words.str.title()
topic_word_4 = topic_word_3.loc[:,['topic', 'Theme']]
topic_word_4
```

**输出**：

![](img/Figure-4.22.jpg)

**图 4.22：** 对提取的主题进行主题编码

```
### Merge the theme with the top_ten
topic_word = pd.merge(topic_word_4, topic_word, on ='topic')
topic_word
```

**输出**：

![](img/Figure-4.23.jpg)

**图 4.23：** 基于上一步的编码合并清洗后的数据
```


 
为了更好地查看我们的数据，让我们将数据转换为其组成部分并放入数据框中：

```
lda_W = LDA.transform(X)

lda_H = LDA.components_

df2 = pd.DataFrame({'topic': lda_W.argmax(axis=1),

'Doc_Id': df1['Doc_Id'],

'Text': df1['Text']},

columns = ['topic', 'Doc_Id', 'Text'])

numbers = tuple(list(range(0, no_topics)))

final = showdocs(df2, numbers)

final.head(10)
```

**输出**：

![](img/Figure-4.24.jpg)

**图 4.24：** 为每个文本创建单独的 document_id

可视化包含主题和主题的文本：

```
topic_word['topic']=pd.to_numeric(topic_word['topic'])

topic_body_2 =pd.merge(topic_word, final,on='topic')

topic_body_3 = pd.merge(topic_body_2, df_orig, on='Doc_Id')

topic_body_3.head(2)
```

**输出**：

![](img/Figure-4.25.jpg)

**图 4.25：** 创建一个新列，显示每个文本中使用频率最高的词

接下来，我们将尝试使用现有包来可视化这个主题，并查看哪些词被频繁重复。

### 使用 Gensim 进行 LDA 及其可视化

既然我们已经理解了 LDA 的概念，并看到了它如何从 `sklearn` 库中工作，现在让我们借助 Gensim 库来进行实现：

**代码：**

导入必要的库：

```
!pip install wordcloud

import pandas as pd

from sklearn.feature_extraction.text import CountVectorizer

from sklearn.feature_extraction import text

import sys

### !{sys.executable} -m spacy download en

import re, numpy as np, pandas as pd

from pprint import pprint

### Gensim

import gensim, spacy, logging, warnings

import gensim.corpora as corpora

from gensim.utils import lemmatize, simple_preprocess

from gensim.models import CoherenceModel

nltk.download('stopwords')

### NLTK Stop words

from nltk.corpus import stopwords

import numpy as np

import pickle

import warnings

warnings.filterwarnings("ignore", category=DeprecationWarning)

warnings.filterwarnings('ignore')

import matplotlib.pyplot as plt

%matplotlib inline

from bs4 import BeautifulSoup

import re

import nltk

from nltk import word_tokenize, pos_tag

nltk.download('averaged_perceptron_tagger')

nltk.download('wordnet')

from preprocess import strip_html_tags, expand_contractions,

remove_unwanted_char, remove_unwanted_char, nouns
```

### 导入数据

这与我们在前面示例中看到的数据相同：

```
df_orig = pd.read_csv("Input/Reviews.csv")
```

### 一些预处理

让我们首先看看数据中有多少缺失值：

```
### Check how many rows have missing values for consumer_complaint_

### narrative column

df_orig.Text.isnull().values.sum()
```

让我们执行一些预处理，比如删除空值、应用我们的预处理函数：

**输出**：

```
0
```

```
### extract only the relevant column for this project

df_orig = df_orig.loc[:,['Text']]

### Exclude all rows with null

df_orig.dropna(inplace=True)

### removing HTML tags from data

df_orig['Text'] = df_orig['Text'].apply(strip_html_tags)

### Expand contractions

df_orig['Text'] = df_orig['Text'].apply(expand_contractions)

### Create a doc id for merging the results back to the original file

df_orig.insert(0, 'Doc_Id', range(0, 0 + len(df_orig)))

df_orig.head()

df = df_orig.loc[:,['Text','Doc_Id']]

### Get the word count for each document

df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))

### Get the word count for each document

df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))

### Summary statistics

df.word_count.describe()
```

**输出**：

![](img/Figure-4.26.jpg)

**图 4.26：** 检查 word_count 的汇总统计信息

为了简化我们正在处理的数据规模，让我们减少数据量并对数据应用一些基本预处理：

```
### just to get a sizable data to work with in this tutorial

df1= df[(df['word_count']>=191)&(df['word_count']<=255)]

### Removing unwanted characters

import re

df1['Text'] = df1['Text'].apply(remove_unwanted_char)

### Top 20 most frequent words

freq = pd.Series(' '.join(df1['Text']).split()).value_counts()[:20]

### Work with only nouns. Use NLTK to get only nouns in the corpus

df1['data_nouns'] = pd.DataFrame(df1.Text.apply(nouns))

### Further cleaning, removing stopwords, lemmatizing

import re

temp =[]

my_stop_words = text.ENGLISH_STOP_WORDS

from nltk.stem import WordNetLemmatizer

lemmatizer = WordNetLemmatizer()

for sentence in df1['data_nouns']:

sentence = sentence.lower()

cleaner = re.compile('<.*?>')

sentence = re.sub(cleaner, ' ', sentence) # Remove html tags

sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)

sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing

punctuations

words = [lemmatizer.lemmatize(word) for word in sentence.split()

if word not in my_stop_words] # removing stopwords and lemm

temp.append(words)

data_words = temp
```

在前面的函数中，我们可以使用 `re` 正则表达式清理文本中的特殊字符、去除停用词等。

### 扩展停用词并构建 n-gram 模型

在前面的部分中，我们使用了包中提供的默认停用词。现在，让我们向列表中添加更多单词，然后构建一个 n-gram 模型：

```
stop_words = stopwords.words('english')

stop_words.extend(['from', 'subject', 're', 'edu', 'use', 'not',

'would', 'say', 'could', '_', 'be', 'know', 'good',

'go', 'get', 'do', 'done', 'try', 'many', 'some',

'nice', 'thank', 'think', 'see', 'rather', 'easy',

'easily', 'lot', 'lack', 'make', 'want', 'seem',

'run', 'need', 'even', 'right', 'line', 'even',

'also', 'may', 'take', 'come'])

%matplotlib inline

warnings.filterwarnings("ignore",category=DeprecationWarning)

logging.basicConfig(format='%(asctime)s : %(levelname)s : %(message)s',

level=logging.ERROR)

### Build the bigram and trigram models

bigram = gensim.models.Phrases(data_words, min_count=5, threshold=100)

### higher threshold fewer phrases.

trigram = gensim.models.Phrases(bigram[data_words], threshold=100)

bigram_mod = gensim.models.phrases.Phraser(bigram)

trigram_mod = gensim.models.phrases.Phraser(trigram)

def process_words(texts, stop_words=stop_words,

allowed_postags=['NOUN', 'ADJ', 'VERB', 'ADV']):

"""Remove Stopwords, Form Bigrams, Trigrams and Lemmatization"""

texts = [[word for word in simple_preprocess(str(doc))

if word not in stop_words] for doc in texts]

texts = [bigram_mod[doc] for doc in texts]

texts = [trigram_mod[bigram_mod[doc]] for doc in texts]

texts_out = []

nlp = spacy.load('en', disable=['parser', 'ner'])

for sent in texts:

doc = nlp(" ".join(sent))

texts_out.append([token.lemma_ for token in doc if token.pos_ in

allowed_postags])

### remove stopwords once more after lemmatization

texts_out = [[word for word in simple_preprocess(str(doc))

if word not in stop_words]

for doc in texts_out]

return texts_out

data_ready = process_words(data_words) # processed Text Data!
```

在前面的代码中，我们扩展了停用词列表，并构建了双词组（bi-gram）和三词组（tri-gram）模型。

### 创建词项文档频率和 LDA 模型

为了了解文档中频繁出现的词，让我们创建一个词项-文档频率：

```
### Create Dictionary

id2word = corpora.Dictionary(data_ready)

### Create Corpus: Term Document Frequency

corpus = [id2word.doc2bow(text) for text in data_ready]

### Build LDA model

lda_model = gensim.models.ldamodel.LdaModel(corpus=corpus, id2word=id2word,

num_topics=5,

random_state=100,

update_every=1,

chunksize=10,

passes=10,

alpha='symmetric',

iterations=100,

per_word_topics=True)

print(lda_model.print_topics())
```


 
 在对文档应用词袋模型（BoW）后，我们基于前述代码构建了 LDA 模型。

### 主导主题识别

现在让我们识别每个文档中的主要主题，并尝试获取每个文档的百分比贡献和关键词，以及文末的文本：

```python
### 显示设置，以在列中显示更多字符
pd.options.display.max_colwidth = 100

sent_topics_sorteddf_mallet = pd.DataFrame()

sent_topics_outdf_grpd = df_topic_sents_keywords.groupby('Dominant_Topic')

for i, grp in sent_topics_outdf_grpd:
    sent_topics_sorteddf_mallet = pd.concat(
        [sent_topics_sorteddf_mallet, grp.sort_values(
            ['Perc_Contribution'], ascending=False).head(1)],
        axis=0)

### 重置索引
sent_topics_sorteddf_mallet.reset_index(drop=True, inplace=True)

### 格式化
sent_topics_sorteddf_mallet.columns = ['Topic_Num',
    "Topic_Perc_Contrib", "Keywords", "Representative Text"]

### 显示
sent_topics_sorteddf_mallet.head(2)
```

**输出**：

![](img/Figure-4.27.jpg)

**图 4.27：** 查看我们数据的前两行

```python
### 显示设置，以在列中显示更多字符
pd.options.display.max_colwidth = 100

sent_topics_sorteddf_mallet = pd.DataFrame()

sent_topics_outdf_grpd = df_topic_sents_keywords.groupby('Dominant_Topic')

for i, grp in sent_topics_outdf_grpd:
    sent_topics_sorteddf_mallet = pd.concat(
        [sent_topics_sorteddf_mallet, grp.sort_values(['Perc_Contribution'], ascending=False).head(1)], axis=0)

### 重置索引
sent_topics_sorteddf_mallet.reset_index(drop=True, inplace=True)

### 格式化
sent_topics_sorteddf_mallet.columns = ['Topic_Num',
    "Topic_Perc_Contrib", "Keywords",
    "Representative Text"]

### 显示
sent_topics_sorteddf_mallet.head(2)
```

**输出**：我们对数据框稍作调整，以便更深入地了解我们的数据。

![](img/Figure-4.28.jpg)

**图 4.28：** 显示包含关键词和文本的前两行

### PyLDAvis

这是一个 Python 库，用于在 Python 中对主题模型进行有效的可视化，以基于 Web 的可视化形式呈现。该可视化是完全交互式的！

安装：

```bash
!pip install pyLDAvis
```

#### 可视化

导入可视化所需的库并加载模型：

```python
import pyLDAvis.gensim

pyLDAvis.enable_notebook()

vis = pyLDAvis.gensim.prepare(lda_model, corpus,
    dictionary=lda_model.id2word)

vis
```

**输出**：对于每个主题，让我们看看最相关的 30 个术语：

![](img/Figure-4.29.jpg)

**图 4.29：** 条形图显示特定术语频率，相对于单个文档以及整体文档

除了术语频率外，我们还绘制了主题之间的距离：

![](img/Figure-4.30.jpg)

**图 4.30：** 让我们瞥一眼整个文本中使用的频繁词汇

我们敦促大家尝试使用这个工具，并探索其余功能。

### LDA 的缺点

在 LDA 中，主题的数量必须事先已知，并且我们提前分配的主题是静态的，无法演变。此外，句子结构未被保留（词袋模型假设）。

## 非负矩阵分解（NMF）

我们将要实现的最后一种技术是`非负矩阵分解`（`NMF`）。它与 LDA 类似，都涉及分解。假设我们有一个非负矩阵`V`，我们将其分解为两个非负矩阵因子`W`和`H`。这用于多变量数据的情况。数学上表示为：

`V = WH`

其中，如果我们乘以`W`和`H`，就可以近似重构`V`。为了获得这种近似，我们使用 L2 范数或欧几里得距离：

![](img/c04eq-3.jpg)

这可以重写为：

![](img/c04eq-4.jpg)

该实现可在`scikitlearn`中找到。

#### 代码

#### 导入必要的库

导入必要的库，并在读取数据后对文本数据进行一些基本预处理：

```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.feature_extraction import text
from sklearn.decomposition import NMF
import numpy as np
import pickle
import warnings

warnings.filterwarnings("ignore", category=DeprecationWarning)
warnings.filterwarnings('ignore')

import matplotlib.pyplot as plt

%matplotlib inline

import nltk

nltk.download('punkt')

from bs4 import BeautifulSoup
import re

### from nltk.corpus import stopwords
from nltk import word_tokenize, pos_tag

### from nltk.stem import PorterStemmer
### nltk.download('averaged_perceptron_tagger')
### nltk.download('wordnet')

from preprocess import strip_html_tags, expand_contractions, remove_unwanted_char, remove_unwanted_char, nouns, display_topics, showdocs, get_top_n_words, get_top_n2_words, rank_terms
```

导入数据集：

```python
df_orig = pd.read_csv("Input/Reviews.csv")
```

### 一些预处理

检查数据中的空值数量：

```python
### 检查有多少行在 consumer_complaint_
### narrative 列中有缺失值
df_orig.Text.isnull().values.sum()
```

**输出**：

`0`

仅保留我们需要的列，并进行一些预处理：

```python
### 仅提取与此项目相关的列
df_orig = df_orig.loc[:,['Text']]

### 排除所有包含空值的行
df_orig.dropna(inplace=True)

### 从数据中移除 HTML 标签
df_orig['Text'] = df_orig['Text'].apply(strip_html_tags)

### 展开缩略形式
contractions_re = re.compile('(%s)' % '|'.join(
    contractions_dict.keys()))

def expand_contractions(s, contractions_dict=contractions_dict):
    def replace(match):
        return contractions_dict[match.group(0)]
    return contractions_re.sub(replace, s)

df_orig['Text'] = df_orig['Text'].apply(expand_contractions)

### 创建文档 ID，以便将结果合并回原始文件
df_orig.insert(0, 'Doc_Id', range(0, 0 + len(df_orig)))

df_orig.head()

df = df_orig.loc[:,['Text','Doc_Id']]

### 获取每个文档的词数
df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))

### 获取每个文档的词数
df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))

### 汇总统计
df.word_count.describe()
```

**输出**：我们试图找出文本中的总词数：

![](img/Figure-4.31.jpg)

**图 4.31：** 词数的描述性统计

```python
### 只是为了在本教程中获得一个合适规模的数据集
df1= df[(df['word_count']>=191)&(df['word_count']<=255)]

### 移除不需要的字符
df1['Text'] = df1['Text'].apply(remove_unwanted_char)

### 前 20 个最频繁的词
freq = pd.Series(' '.join(df1['Text']).split()).value_counts()[:20]

### 仅使用名词。使用 NLTK 仅获取语料库中的名词
def nouns(text):
    is_noun = lambda pos: pos[:2] == 'NN'
    tokenized = word_tokenize(text)
    all_nouns = [word for (word, pos) in pos_tag(tokenized)
                 if is_noun(pos)]
    return ' '.join(all_nouns)

df1['data_nouns'] = pd.DataFrame(df1.Text.apply(nouns))

### 进一步清洗，移除停用词，进行词形还原
import re

temp =[]
my_stop_words = text.ENGLISH_STOP_WORDS

from nltk.stem import WordNetLemmatizer

lemmatizer = WordNetLemmatizer()

for sentence in df1['data_nouns']:
    sentence = sentence.lower()
    cleaner = re.compile('<.*?>')
    sentence = re.sub(cleaner, ' ', sentence) # 移除 html 标签
    sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)
    sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # 移除标点符号
    words = [lemmatizer.lemmatize(word) for word in sentence.split()
             if word not in my_stop_words] # 移除停用词并进行词形还原
    temp.append(words)

final_X = temp

sent = []

for row in final_X:
    sequ = ''
    for word in row:
        sequ = sequ + ' ' + word
    sent.append(sequ)
```


 
 `final_X = sent`

`# remove unwanted characters, numbers and symbols`

`df1['cleaned'] = final_X`

`df1.head(2)`

**输出**：对应每个文档，让我们查看其 `word_count`、清洗后的数据以及原始数据。

![](img/Figure-4.32.jpg)

**图 4.32：** 显示原始内容、word_count、名词以及预处理后的清洗数据

### 查看最常用的 20 个词

将处理后的数据放入数据框中，并查看词频：

`# let us see the top 20 again after cleaning`

`freq_NN = pd.Series(' '.join(df1['cleaned']).split()).`

`value_counts()[:20]`

`freq_NN`

**输出**：让我们快速浏览一下数据中最常用的 20 个词。

![](img/Figure-4.33.jpg)

**图 4.33：** 显示前 30 个最常用的词及其出现次数

### 一些探索性数据分析（EDA）

让我们绘制上一步的发现并进行可视化：

`#wordcloud`

`from wordcloud import WordCloud`

`wordcloud = WordCloud(width=800, height=500, random_state=21,`

`max_font_size=110).generate(str(df1['cleaned']))`

`plt.figure(1,figsize=(13, 10))`

`fig=plt.figure(1)`

`plt.imshow(wordcloud, interpolation="bilinear")`

`plt.axis('off')`

`plt.show( )`

`fig.savefig('wordcloud')`

**输出**：我们将尝试在图表中可视化上述代码。

![](img/Figure-4.34.jpg)

**图 4.34：** 使用 WordCloud 可视化常用词

### 生成二元词组（BoW）

在上一节中，我们已经看到了最常用的单个词；在此基础上，让我们现在尝试借助 BoW 找到二元词组：

`#Use CountVectorizer to get bigrams to visualize`

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(max_df = 0.95, min_df = 2, stop_words= 'english',`

`max_features=10000, ngram_range=(1,3))`

`X = cv.fit_transform(df1['cleaned'])`

将最频繁出现的词转换为数据框以便可视化：

`top_words = get_top_n_words(df1['cleaned'], n=20)`

`top_df = pd.DataFrame(top_words)`

`top_df.columns = ['Word', 'Freq ']`

`# barplot of most freq words`

`import seaborn as sns`

`sns.set(rc={'figure.figsize':(13,6)})`

`g = sns.barplot(x='Word', y='Freq', data=top_df)`

`g.set_xticklabels(g.get_xticklabels(), rotation=45)`

`fig = g.get_figure()`

`fig.savefig("sns_output.png")`

**输出**：让我们从统计角度查看一下常用词：

![](img/Figure-4.35.jpg)

**图 4.35：** 数据中常用词的条形图表示

将最频繁共现的词转换为数据框以便可视化：

`# Most frequently Co-occurring words`

`# Convert most freq words to dataframe for visuals`

`top2_words = get_top_n2_words(df1['data_nouns'], n=20)`

`top2_df = pd.DataFrame(top2_words)`

`top2_df.columns = ['Bi-gram', 'Freq']`

`# for bigram wordcloud`

`top100_words = get_top_n2_words(df1['data_nouns'], n=100)`

`top100_df = pd.DataFrame(top100_words)`

`top100_df.columns = ['Bi-gram', 'Freq']`

`print(top2_df)`

`# barplot of most freq words`

`import seaborn as sns`

`sns.set(rc={'figure.figsize':(13,6)})`

`h = sns.barplot(x='Bi-gram', y='Freq', data=top2_df)`

`h.set_xticklabels(h.get_xticklabels(), rotation=45)`

`fig = h.get_figure()`

`fig.savefig("sns_output_bigrams.png")`

**输出**：数据中最常出现的二元词组：

![](img/Figure-4.36.jpg)

**图 4.36：** 显示最频繁的二元词组及其出现次数

如果我们能借助图表来可视化同样的内容呢？

![](img/Figure-4.37.jpg)

**图 4.37：** 常用二元词组的条形图及其出现次数

将两个词之间的空格替换为 `_` 并进行可视化：

`top100_df['Bi_gram'] = top100_df['Bi-gram'].str.replace(' ','_')`

`from wordcloud import WordCloud`

`wordcloud = WordCloud(width=800, height=500, random_state=21,`

`max_font_size=110).generate(str(top100_df['Bi_gram']))`

`plt.figure(1,figsize=(13, 10))`

`fig=plt.figure(1)`

`plt.imshow(wordcloud, interpolation="bilinear")`

`plt.axis('off')`

`plt.show()`

`fig.savefig('wordcloud_bigram')`

**输出**：使用 WordCloud 可视化二元词组。

![](img/Figure-4.38.jpg)

**图 4.38：** 二元词组的可视化表示

### 构建 TF-IDF 向量化器

让我们用正在处理的样本数据构建 TF-IDF 矩阵：

`no_features = 10000`

`tfidf_vectorizer = TfidfVectorizer(max_df = 0.95, min_df = 2,`

`stop_words= 'english',`

`max_features=no_features,`

`ngram_range=(1,1),`

`analyzer='word')`

`tfidf = tfidf_vectorizer.fit_transform(df1['cleaned'])`

`# get the feature names`

`tfidf_feature_names = tfidf_vectorizer.get_feature_names()`

`print('Vocabulary has %d distinct terms' % len(tfidf_feature_names))`

**输出**：

`Vocabulary has 10000 distinct terms`

### 用 TF-IDF 权重可视化排名

在上一步中，我们已经计算了 TF-IDF，但尚未进行可视化。现在让我们来做：

`#Ranking all the terms as per the TF-IDF weights`

`ranking = rank_terms(tfidf, tfidf_feature_names)`

`for i, pair in enumerate( ranking[0:20] ):`

`print( "%02d. %s (%.0f)" % ( i+1, pair[0], pair[1] ) )`

**输出**：通过 TF-IDF 技术对最常出现的词进行排名：

![](img/Figure-4.39.jpg)

**图 3.39：** 显示最常出现的词及其出现次数

### NMF 建模

让我们使用样本数据来准备 NMF 模型，并查看每个文档中的前十个词：

`no_topics = 5`

`nmf=NMF(n_components = no_topics, random_state =1, alpha=0.1,`

`l1_ratio = 0.5, init= 'nndsvd').fit(tfidf)`

`#Top 10 words pre topic:`

`no_top_words = 10`

`topic_word = display_topics(nmf, tfidf_feature_names, no_top_words)`

`topic_word`

**输出**：对于每个文档，让我们查看其各自最常出现的词。

![](img/Figure-4.40.jpg)

**图 4.40：** 显示每个文档中出现频率最高的词

每个主题的主题：

`no_top_words = 1`

`topic_word_3 = display_topics(nmf, tfidf_feature_names, no_top_words)`

`topic_word_3['Theme'] = topic_word_3.top_ten_words.str.title()`

`topic_word_4 = topic_word_3.loc[:,['topic', 'Theme']]`

`topic_word_4`

**输出**：现在我们已经看到了每个文档中常用的词，让我们看看每个文档的主题：

![](img/Figure-4.41.jpg)

**图 4.41：** 每个文档的主题

将主题与 `top_ten` 词合并：

`# Merge the theme with the top_ten`

`topic_word['topic'] = topic_word['topic'].astype('int')`

`topic_word_4['topic'] = topic_word_4['topic'].astype('int')`

`topic_word = pd.merge(topic_word_4, topic_word, on ='topic')`

`topic_word`

**输出**：让我们将最后两个输出合并到一个数据框中：

![](img/Figure-4.42.jpg)

**图 4.42：** 合并前两个输出并进行综合查看

用 Tf-idf 向量化文本拟合模型：

`nmf_W = nmf.transform(tfidf)`

`nmf_H = nmf.components_`

创建一个包含所有所需列的数据框，并构建一个按主题分组的功能：

`df2 = pd.DataFrame({'topic': nmf_W.argmax(axis=1),`

`'Doc_Id': df1['Doc_Id'],`

`'Text': df1['Text']},`

`columns = ['topic', 'Doc_Id', 'Text'])`

`numbers = tuple(list(range(0, no_topics)))`

`final = showdocs(df2, numbers)`

`final.head(2)`

**输出**：要应用 NMF 模型，我们只需要某些列。让我们从中创建一个数据框。

![](img/Figure-4.43.jpg)

**图 4.43：** 显示清洗后的文本及其 doc_id

将主题与包含主题和前 10 个词的数据框合并：

`topic_word['topic']=pd.to_numeric(topic_word['topic'])`

`topic_body_2 =pd.merge(topic_word, final,on='topic')`

`topic_body_3 = pd.merge(topic_body_2, df_orig, on='Doc_Id')`

`topic_body_3.head(2)`

**输出**：合并主题、`doc_id`、高频词和文本。

![](img/Figure-4.44.jpg)


 
 **图 4.44：** 准备输入 NMF 模型的数据

### NMF 的缺点

NMF 的一个主要缺点是它未能考虑数据的结构。为了克服这一点，我们可以利用基于图的 NMF 方法，该方法在以下论文中有详细解释。

非负矩阵分解论文 - [`papers.nips.cc/paper/2000/file/f9d1152547c0bde01830b7e8bd60024c-Paper.pdf`](https://papers.nips.cc/paper/2000/file/f9d1152547c0bde01830b7e8bd60024c-Paper.pdf)

### 结论

在本章中，我们了解了如何从给定文本中提取信息并找到主题、文本等。为此，我们学习了几种流行方法，如 LSI、LDA 和 NMF，并使用 WordCloud 进行可视化。潜在语义索引使用词袋模型，生成词-文档矩阵。LSI 和 LDA 之间的根本区别在于，LSI 不假设任何单词/主题的分布，而 LDA 假设它们具有狄利克雷分布。此外，我们尝试找出数据中经常使用的成对词。最后，我们以 NMF 方法作为总结。我们将进一步将此建模主题扩展到情感分类。

### 问题

1. **主题建模的核心是**
   1. 为给定数据创建一个主题。
   2. 发现数据中的模式，并最终找到它所谈论的主题。

2. **WordCloud 是一个用于**
   1. 执行主题建模
   2. 预处理技术
   3. 类似 seaborn 的可视化包

3. **词袋模型和 TF-IDF 是相同的。**
   1. 正确
   2. 错误

4. **LSI 假设单词和主题符合特定分布。**
   1. 正确
   2. 错误

5. **TF-IDF 的公式是**
   1. `tf(t, d) * log(N/(df + 1))`
   2. `tf(t, d) * idf(t,d)`
   3. `tf(t,d) * log(N/df)`

### 答案

1. `b`
2. `c`
3. `b`
4. `b`
5. `c`

### 项目

使用 10 个主题执行 NMF 和 LDA。

# 第 5 章

## 无监督情感分类

### 引言

情感分类是一个阅读文本然后识别该文本中观点为正面或负面的过程。随着自然语言的演变，将句子分类为正面或负面一直是人类与生俱来的技能！

**例如**：考虑以下句子：

*"这部电影很糟糕。"*

这里，该句子是对一部电影的评价。这是一个正面句子还是负面评价？显然是负面的！因为句子说这部电影很糟糕。所以这个句子总共有 4 个词，而整个句子因为这个负面词就变成了负面的。好的，现在让我们尝试将句子中的负面词替换为正面词，看看情感如何受到影响！

*"这部电影太棒了。"*

瞧！整个句子的情感现在变成了正面的。因此我们可以说，语义取向很大程度上取决于句子中负面或正面词或短语的存在。

### 结构

在本章中，我们将学习：

* 基于词典的方法
* 意见词典
* 将文本分词为句子
* 情感分类
* 将 Senti WordNet 词典应用于我们的示例数据集
* 将 TextBlob 应用于我们的示例数据集
* AFINN
* VADER

#### 目标

学习本章后，你应该能够：

* 理解基于词典方法的理论。
* 在将文本用于任何模型之前将其转换为词元。
* 理解如何在我们的数据集上使用 AFINN 和 VADER 技术。

### 基于词典的方法

因此，从引言中的例子所理解的规律来看，这些词被称为形容词（描述主语或名词的词）。利用我们发现的这一规律，我们可以确定，如果我们有一个包含正面和负面词并赋予每个词情感值的词典，那么对大量文本（无论是评论、留言、推文等）进行情感分类就无需手动完成。

因此，最简单的方法是将我们拥有的句子或文本表示为词袋模型，并根据句子或文本中的正面或负面词或短语为这些词分配情感值。

在我们深入探讨不同的基于词典的方法之前，让我们先了解将用于理解基于词典方法的数据。

### 关于数据集

该数据集包含 1996 年 5 月至 2018 年 10 月期间亚马逊评论的产品评论和元数据。

其中，

* `index`：这是赋予每条评论的索引编号。
* `title`：这是评论的标题。
* `review`：这是评论文本。
* `sentiment`：这是 1 或 2。

其中 2 代表正面情感，1 代表负面情感。我们已经获取了标注好的数据集，因此可以方便地将每种词典方法与真实情感进行基准比较。

### 加载必要的库

我们已经看到了将要处理的数据的一瞥；现在，让我们迅速行动起来。在继续之前，让我们首先导入所需的必要库：

```
import scipy.linalg as la
import pandas as pd
import numpy as np
from sklearn.metrics import confusion_matrix, classification_report
np.set_printoptions(precision=2, linewidth=80)
from tqdm import tqdm
tqdm.pandas()
from nltk.tokenize import word_tokenize
from nltk.tokenize import sent_tokenize
import re
import contractions
from statistics import mode
from nltk.corpus import stopwords
stop = stopwords.words('english')
```

这里，`sklearn` 中的指标用于评估分类结果，包括混淆矩阵和 `sklearn` 提供的最佳分类报告。TQDM 用于实现进度条，以查看进程中的进度。

### 导入数据集

尽管有大量产品评论可用，但我们将采用电子产品数据评论：

```
dataset = pd.read_excel(r'Input/Electronics_data.xlsx')
```

### 一些预处理

现在让我们执行一些本书前几章中见过的基本预处理：

```
#删除空值并重置索引
dataset = dataset.dropna()
dataset = dataset.reset_index()
#从数据集中删除不需要的列
dataset = dataset.drop(columns = ['index','Unnamed: 0'])
#从 1,689,188 条评论中取前 1000 行
dataset = dataset.iloc[0:1000,:]
dataset.head()
```

**输出**：打印我们数据的前 5 条记录，如以下截图所示：

![](img/Figure-5.1.jpg)

**图 5.1：** 读取我们数据的前几行。

现在我们已经看到了数据的一小部分样本，让我们看看评论的整体情感计数：

```
dataset['sentiment'].value_counts()
```

**输出**：

![](img/Figure-5.2.jpg)

**图 5.2：** 输出显示 1 和 2 两个不同的计数值，其中 1 = 负面情感，2 = 正面情感

### 定义函数以执行以下操作

我们将应用 第 1 章：基本文本预处理技术 中讨论过的一些预处理步骤。根据我们拥有的数据，我们将只执行：

* 将文本转换为小写并删除特殊字符/空白字符
* 删除停用词
* 展开缩略形式

定义一个函数，用于删除停用词并对文本进行一些基本预处理。

```
def normalize_document(doc):
    words = word_tokenize(doc)
    words = [word for word in words if word not in stop]
    doc = " ".join([word.lower() for word in words if word not in stop])
```


 
 ```markdown
`doc = re.sub(r'[^a-zA-Z0-9\s]', '', doc, re.I|re.A)`

`doc = doc.strip()`

`doc = contractions.fix(doc)`

`return doc`

现在我们已经完成了基本的预处理，接下来让我们了解不同类型的基于词典的情感分类方法。

### 观点词典

情感分析中有几种流行的词典模型，这是一种简单且相当朴素的词典方法，其分类依赖于观点（情感）词；即表达积极或消极情感的词语。该词典包含两个类别（积极/消极）。

### 导入观点词典

这些词典模型基于观点；它们可以广泛应用于执行情感分析和意见挖掘。为了分析我们的数据，让我们首先导入必要的库：

`from nltk.corpus import opinion_lexicon`

`pos_list=set(opinion_lexicon.positive())`

`neg_list=set(opinion_lexicon.negative())`

`from nltk.tokenize import sent_tokenize`

该词典提供了一组积极词汇和一组消极词汇（形容词），基于这些词汇我们将计算情感。`pos_list`包含 2006 个积极词汇，消极列表包含 4783 个消极词汇，其中可以添加或删除词汇。这里，消极词汇多于积极词汇，因为这些评论可以促使产品改进。但是，保持这些评论内容的真实性至关重要。

**`pos_list`示例：**

`{'steadfast', 'comfort', 'pleasant', 'precisely', 'winner', 'preferes', 'youthful', 'cashback', 'saintliness', 'excellent', 'recommendations', 'inspirational', 'mightily', 'fidelity', 'prosperous', 'elate', 'invigorate', 'morality', 'sumptuously', 'infallibly', 'well-mannered', 'proud', 'excitedness', 'encouragement', 'skill', 'chivalry', 'revive', 'ambitiously', 'excels', 'verifiable', 'wow', 'cheaper'……}`

**`neg_list`示例：**

`{'tank', 'sluts', 'immobilized', 'deviousness', 'hurted', 'spoiled', 'tenuously', 'dropouts', 'oddest', 'deteriorate', 'shriek', 'deprave', 'relapse', 'scarce', 'blameworthy', 'unkind', 'oppositions', 'capitulate', 'enflame', 'wack', 'parody', 'beg', 'insular', 'debilitate', 'humming', 'perverted', 'yawn', 'abominably', 'dispirited', 'sagging', 'cranky', 'downturns', 'hardheaded', 'wrip', 'enslave', 'illiterate'………}`

现在，让我们从我们已有的数据中选取一条评论：

`'My lovely Pat has one of the GREAT voices of her generation. I have listened to this CD for YEARS and I still LOVE IT. When I\'m in a good mood it makes me feel better. A bad mood just evaporates like sugar in the rain. This CD just oozes LIFE. Vocals are just STUUNNING and lyrics just kill. One of life\'s hidden gems. This is a desert isle CD in my book. Why she never made it big is just beyond me. Everytime I play this, no matter black, white, young, old, male, female EVERYBODY says one thing "Who was that singing ?"'`

***及其情感：*** *2（积极）*

在这里，数据集中的`sentiment`列定义了整条评论的情感。为了与此进行基准对比，我们将计算每个句子的情感，并取所有这些情感的聚合值来计算评论级别的情感。

### 将评论分词为句子，并形成句子和评论 ID

我们手头有一些评论。现在，我们将借助`sent_tokenize`将其拆分为每个句子，并创建另一个名为`sentence`的列：

`data = dataset[['Reviews', 'index']]`

`data.rename(columns={'index': 'INDEX'}, inplace=True)`

`# 按句子对评论进行分词`

`from nltk.tokenize import sent_tokenize`

`data['split'] = data['Reviews'].apply(sent_tokenize)`

`data_split = data.set_index('INDEX').split.apply(pd.Series).`

`stack().reset_index(level=0).`

`rename(columns={0:'Reviews'})`

`data_split.reset_index(level=0, inplace=True)`

`data_split.rename(columns={'INDEX': 'review_no', 'index': 'sentence'},`

`inplace=True)`

`data_split.head(15)`

**输出**：

![](img/Figure-5.3.jpg)

**图 5.3：** 我们借助`sent_tokenize`将整条评论拆分为每个句子，并将其分类为情感

总共有 4705 行（句子）来自 1000 条评论。有时，每条评论会包含多个句子。借助`sent_tokenize`，我们将把它拆分为每个句子。

### 情感分类

在上一步中，我们只是简单地将句子分为两类，但尚未将其区分为积极和消极。因此这将是我们的下一步：

`def sentiment_opinion_lexicon(sentence):`

`words = [word.lower() for word in tokenizer.tokenize(sentence)]`

`for word in words:`

`if word in pos_list:`

`return "positive"`

`elif word in neg_list:`

`return "negative"`

`#应用预处理`

`data_split['Reviews'] = data_split['Reviews'].apply(normalize_document)`

`#将函数应用于数据框`

`data_split['sentiment'] = data_split['Reviews'].apply(`

`sentiment_opinion_lexicon)`

在这里，有些句子可能包含既不在积极词汇也不在消极词汇中的词语，或者可能存在拼写错误。由于消极情感评论更为重要，我们将把空值分类填充为消极：

`data_split['sentiment'].fillna("negative",inplace = True)`

`data_split['sentiment'].value_counts()`

**输出**：

![](img/Figure-5.4.jpg)

**图 5.4：** 我们的整个数据集根据每个句子中存在的词汇被分类为积极和消极

### 将情感转换为评论级别

我们将编写一个`for`循环（使用`try`和`except`），遍历数据以从中提取评论级别：

`for i in range(0,len(dataset)):`

`sent_list = []`

`sent_list = data_split.loc[data_split['review_no'] == i] ['sentiment'].tolist()`

`#print(sent_list)`

`try:`

`senti = mode(sent_list)`

`dataset.loc[i,'sentiment_pred'] = senti`

`except:`

`senti = sent_list[-1]`

`dataset.loc[i,'sentiment_pred'] = senti`

我们使用`try`和`except`来查找众数（如果存在的话）。如果没有唯一的众数，我们取最后一句的情感，假设结尾的句子才是承载评论实际情感的部分。

### 将数据集中的情感代码转换为情感

在上一步中，我们只给了情感一个数字。现在让我们将其分类为*积极*和*消极*：

`def convert(data):`

`if data == 2:`

`return "positive"`

`if data == 1:`

`return "negative"`

`dataset['sentiment'] = dataset['sentiment'].apply(convert)`

`dataset['sentiment'].value_counts()`

**输出**：

![](img/Figure-5.5.jpg)

**图 5.5：** 积极和消极评论的 distinct 计数

### 评估

现在我们已经找到了样本数据的情感，将将其与这些文本的实际情感进行比较：

`labels = ['negative', 'positive']`

`predicted_sentiments = dataset['sentiment_pred'].tolist()`

`test_sentiments = dataset['sentiment'].tolist()`

`print(classification_report(test_sentiments, predicted_sentiments))`

`pd.DataFrame(confusion_matrix(test_sentiments, predicted_sentiments),`

`index=labels, columns=labels)`

**输出**：

![](img/Figure-5.6.jpg)

**图 5.6：** 我们情感评论的分类报告

这里，

![](img/c05eq-1.jpg)

这意味着下次我们使用观点词典将 100 条评论分类为消极时，实际上会有 68 条评论是正确的；积极评论也是如此：

![](img/c05eq-2.jpg)

这意味着如果我们有 100 条消极评论，那么会有 51 条评论被正确分类，消极评论也是如此：

![](img/c05eq-3.jpg)

这是精确率和召回率的加权平均值。这在存在不平衡类别的情况下使用。

**混淆矩阵：**
```


 
混淆矩阵是一种误差度量指标，用于比较我们的数据被分类为正类和负类的准确程度。它表示有多少被正确分类，有多少被错误分类（实际值与预测值）：

![](img/Figure-5.7.jpg)

**图 5.7：** 混淆矩阵

情感词典模型正确分类（预测）了 382 条正面评论，并将 242 条负面评论错误分类为正面。它还正确分类了 256 条负面评论，并将 120 条正面句子错误分类为负面。

**注意：** 正面评论总数 = 120 + 382 = 502

负面评论总数 = 256 + 242 = 498

现在让我们继续介绍下一个词典模型。

### SentiWordNet 词典

这是另一个公开可用的用于观点挖掘的词汇资源。这是第一个用于提供主观到客观权衡的词典资源。`SentiWordNet` 为每个 WordNet 同义词集（这些是解释概念的词组）关联三个数值分数 `Pos(s)`、`Neg(s)` 和 `Obj(s)`。这是使用电影评论数据集训练的。

**理解同义词集：**

```
from nltk.corpus import wordnet

syn = wordnet.synsets('welcome')[0]

from nltk.tokenize import treebank

tokenizer = treebank.TreebankWordTokenizer()

from nltk.corpus import sentiwordnet as swn

print ("Synset name : ", syn.name())

### Defining the word

print ("\nSynset meaning : ", syn.definition())

### list of phrases that use the word in context

print ("\nSynset example : ", syn.examples())
```

**输出：**

![](img/Figure-5.8.jpg)

**图 5.8：** 打印特定单词及其含义和示例句子

这个 `SentiWordNet` 解释了同义词集的正向程度、负向程度和客观程度。它有助于识别评论具有正面还是负面内涵，也有助于识别其是否属于观点性内容（主观的）或非观点性内容（客观的）。`SentiWordNet` 覆盖了所有 1,15,000+ 个 WordNet 同义词集。

`SentiWordNet` 分数应如何观察的图形表示如下所示：

![](img/Figure-5.9.jpg)

**图 5.9：** SentiWordNet 的图形表示

**来源：** [`github.com/aesuli/SentiWordNet/blob/master/papers/LREC06.pdf`](https://github.com/aesuli/SentiWordNet/blob/master/papers/LREC06.pdf)（官方论文）

### 执行 SentiWordNet 的函数

在上一节中，我们已经看到了 `SentiWordNet` 的表示方式。现在，让我们定义一个函数来执行它。我们将创建各种函数来执行 `SentiWordNet`：

```
def split_line(line):

    cols = line.split("\t")
    
    return cols

def get_words(cols):

    words_ids = cols[4].split(" ")
    
    words = [w.split("#")[0] for w in words_ids]
    
    return words

def get_positive(cols):

    return cols[2]

def get_negative(cols):

    return cols[3]

def get_objective(cols):

    return 1 - (float(cols[2]) + float(cols[3]))

def get_gloss(cols):

    return cols[5]

def get_scores(sentiword, filepath = "Utilities/sentiwordnet-master/

SentiWordNet_3.0.0_20130122.txt"):

    f = open(filepath)
    
    totalobject =0.0
    
    count =0.0
    
    totalpositive =0.0
    
    totalnegative =0.0
    
    for line in f:
    
        if not line.startswith("#"):
        
            cols = split_line(line)
            
            words = get_words(cols)
            
            # print(words)
            
            for word in sentiword:
            
                if word in words:
                
                    if word == "not":
                    
                        totalobject = totalobject + 0
                        
                        totalpositive = totalpositive + 0
                        
                        totalnegative = totalnegative + 16
                        
                        count =count + 1
                        
                    else:
                    
                        #print("For given word {0} - {1}".format(word,
                        
                        get_gloss(cols)))
                        
                        #print("P Score: {0}".format(get_
                        
                        positive(cols)))
                        
                        #print("N Score: {0}".format(get_
                        
                        negative(cols)))
                        
                        #print("O Score: {0}\n".format(get_
                        
                        objective(cols)))
                        
                        totalobject = totalobject + get_objective(cols)
                        
                        totalpositive = totalpositive + float
                        
                        (get_positive(cols))
                        
                        totalnegative = totalnegative + float(
                        
                        get_negative(cols))
                        
                        count =count + 1
                        
    if count >0:
    
        if totalpositive > totalnegative :
        
            return "positive"
            
        else :
        
            return "negative"
```

在这里，每个同义词集术语都被赋予了极性 +ve 或 -ve，哪个分数更高，观点就相应地被打上标签。

### 情感分类

我们的下一步是将文本转换为数据框，应用基本预处理，并为每条数据获取 `SentiWordNet` 分数：

```
df = pd.DataFrame(reviews,columns = ['Reviews'])

df['Review'] = df['Reviews'].apply(lambda x: ' '.join([word for word in

x.split() if word not in (stop)]))

df['Word_tokenized'] = df['Reviews'].apply(lambda x: word_tokenize(x))

df['sentiment'] = df['Word_tokenized'].progress_apply(get_scores)
```

**输出：** 拆分每个单词，将其存储在单独的列中，并为其计算分数：

![](img/Figure-5.10.jpg)

**图 5.10：** 显示进度的进度条

`progress_apply` 是从 `tqdm` 库中实现的：

```
df['sentiment'].fillna(value = 'negative',inplace = True)
```

### 评估

在上一步中，我们已经获得了数据的分数。现在我们将把这些分数转换为两种主要情感——正面和负面，并将其与实际情感进行比较：

```
labels = ['negative', 'positive']

predicted_sentiments = df['sentiment'].tolist()

print(classification_report(sentiments, predicted_sentiments))

pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),

index=labels, columns=labels)
```

**输出：** 查看我们情感评论的分类报告：

![](img/Figure-5.11.jpg)

**图 5.11：** 我们评论数据的分类报告

结果与情感词典的结果大致相当，但观点挖掘（情感分析）的技术要好得多，因为它还提供了主观与客观、正面与负面之间的权衡。

### TextBlob

我们看到了一个词典模型 `SentiWordNet`，它提供了主观到客观的权衡。`TextBlob` 也为英语形容词提供了主观性词典。极性范围为 -1.0（负面）到 1.0（正面），主观性极性为 +0.0（客观）到 +1.0（主观）。这也使用了来自 `WordNet` 的同义词集，版本为 `WordNet3`。

每个形容词都按语义标注，例如：（如 GitHub 原始文档中所示 [`github.com/sloria/TextBlob/blob/dev/textblob/en/en-sentiment.xml`](https://github.com/sloria/TextBlob/blob/dev/textblob/en/en-sentiment.xml)）

Ridiculous（可怜的）= negative

Ridiculous（幽默的）= positive

让我们来看一个例子：

考虑句子："*I love it.*"

根据 textblob，这个句子的极性为：

```
textblob.TextBlob("I love itijs


 
 ```
sentiments = np.array(dataset['sentiment'])

sample_review_ids = [353, 699, 900]

for review, sentiment in zip(reviews[sample_review_ids],
sentiments[sample_review_ids]):
    print('REVIEW:', review)
    print('Actual Sentiment:', sentiment)
    print('Predicted Sentiment polarity:', textblob.TextBlob(review).
    sentiment.polarity)
    print('-'*60)
```

**输出**：显示每条评论及其情感极性：

![](img/Figure-5.12.jpg)

**图 5.12：** 打印每条评论数据及其预测情感极性

### 预测与评估

将`textblob`模型获得的情感与其实际情感进行比较。只有这样，我们才能发现模型在数据中找到模式的准确程度。

```
sentiment_polarity = [textblob.TextBlob(review).sentiment.polarity for
review in reviews]

predicted_sentiments = ['positive' if score >= 0.1 else 'negative' for
score in sentiment_polarity]

labels = ['negative', 'positive']

print(classification_report(sentiments, predicted_sentiments))

pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),
index=labels, columns=labels)
```

**输出**：基于 TextBlob 方法的评论数据分类报告：

![](img/Figure-5.13.jpg)

**图 5.13：** 基于 TextBlob 方法的评论数据分类报告

查看`f1-Score`和混淆矩阵，结果比前两种方法好得多。我们正确找到了 404 条正面评论和近 300 条负面评论，这是一个重大改进。

### AFINN

我们现在将使用的版本是`AFINN-en-165`。它包含超过 3300 个单词，每个单词都带有正面或负面的极性分数。情感标注基于词表方法，即简单地将单词与标注好的词表进行比对。情感值范围在 -5 到 +5 之间。AFINN 还可以从表情符号中提取情感信息；例如，、:D 等。

让我们来看一个例子：考虑以下句子：

"*I love it.*"

根据 AFINN，该句子的极性为：

```
afn.score("I love it")
```

**输出：**

```
3.0
```

他们通过该文件中每个单词的分数得出这一结果：

**[`github.com/fnielsen/afinn/blob/master/afinn/data/AFINN-111.txt#L1474`](https://github.com/fnielsen/afinn/blob/master/afinn/data/AFINN-111.txt#L1474)**

检查一个示例语句的分数：

![](img/Figure-5.14.jpg)

**图 5.14：** 打印示例句子的分数

根据`AFINN-111.txt`，动词`love`的分数为 3.0，这就是代码输出的结果。其他单词如 I 和 it 在该 TXT 文件中没有极性分数。更多详情请参见：Finn Årup Nielsen, "*A new ANEW: evaluation of a word list for sentiment analysis in microblogs*", Proceedings of the ESWC2011 Workshop on *'Making Sense of Microposts*': Big things come in small packages. Volume 718 in CEUR Workshop Proceedings: 93-98. 2011 May. *Matthew Rowe*, *Milan Stankovic*, *Aba-Sah Dadzie*, *Mariann Hardey* (editors).

作者还基于该词表创建了一个名为`afinn`的 Python 封装库，我们将在分析中使用它。

#### 导入必要的库

如果某个包尚未安装，可以通过以下方式安装。导入包完成后，我们将使用 AFINN 方法来预测样本数据的评论分数：

```
!pip install afinn

from afinn import Afinn

afn = Afinn(emoticons=True)
```

#### 情感分类与评估

使用 AFINN 方法，我们将尝试预测评论数据的分数：

```
for review, sentiment in zip(reviews[sample_review_ids],
sentiments[sample_review_ids]):
    print('REVIEW:', review)
    print('Actual Sentiment:', sentiment)
    print('Predicted Sentiment polarity:', afn.score(review))
    print('-'*60)
```

**输出**：打印评论数据的情感分数：

![](img/Figure-5.15.jpg)

**图 5.15：** 使用 AFINN 方法计算评论数据的分数

```
sentiment_polarity = [afn.score(review) for review in reviews]

predicted_sentiments = ['positive' if score >= 1.0 else 'negative' for
score in sentiment_polarity]

labels = ['negative', 'positive']

print(classification_report(sentiments, predicted_sentiments))

pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),
index=labels, columns=labels)
```

**输出**：检查 AFINN 方法的分类报告：

![](img/Figure-5.16.jpg)

**图 5.16：** 显示 AFINN 方法的分类报告和混淆矩阵

这里，结果与`textblob`大致相似，但再次比`SentiWordNet`和`Opinion Lexicon`方法好得多。

### VADER

VADER（Valence Aware Dictionary and Sentiment Reasoner，情感感知词典与情感推理器）是一种基于规则和词典的情感分类工具，专门用于社交媒体文本、产品评论、电影评论和《纽约时报》社论。

基于词语的语义取向，文本被标注为正面和负面。其主要优势在于，它不仅告诉我们文本是正面还是负面的，还告诉我们其正面或负面的程度。

Vader 包含与单词、表情符号和俚语（`wtf`、`lol`、`nah`等）相关联的情感分数。

每个特征的评分范围为 -4（极度负面）到 +4（极度正面），0 为中性。

让我们来看一个例子：考虑以下句子：

"*I love it.*"

根据 VADER，该句子的极性为：

```
analyzer = SentimentIntensityAnalyzer()

scores = analyzer.polarity_scores("i love it")

scores['pos']
```

**输出**：

```
0.808
```

他们通过该文件中每个单词的分数得出这一结果：

**[`github.com/cjhutto/vaderSentiment/blob/master/vaderSentiment/vader_lexicon.txt`](https://github.com/cjhutto/vaderSentiment/blob/master/vaderSentiment/vader_lexicon.txt)**

每个动词的分数基于收到的评分：

![](img/Figure-5.17.jpg)

**图 5.17：** 基于 VADER 分析特定单词的分数

动词`love`根据 10 人的评分进行分类 [3,3,3,3,3,3,


 
 ```python
final_sentiment = 'positive' if agg_score >= threshold \
else 'negative'
if verbose:
### display detailed sentiment statistics
positive = str(round(scores['pos"], 2)*100)+'%'
final = round(agg_score, 2)
negative = str(round(scores["neg"], 2)*100)+'%'
neutral = str(round(scores["neu"], 2)*100)+'%'
sentiment_frame = pd.DataFrame([[final_sentiment, final, positive,
negative, neutral]],
columns=pd.MultiIndex(levels=[["SENTIMENT STATS:"],
"Predicted Sentiment', 'Polarity Score',
'Positive', 'Negative', 'Neutral']],
codes=[[0,0,0,0,0],[0,1,2,3,4]]))
print(sentiment_frame)
return final_sentiment
```

### 样本预测

在上一步中，我们已经预测了情感得分。现在，让我们查看每个文档的情感得分：

```python
for review, sentiment in zip(norm_corpus[sample_review_ids],
sentiments[sample_review_ids]):
    print('REVIEW:', review)
    print('Actual Sentiment:', sentiment)
    pred = analyze_sentiment_vader_lexicon(review, threshold=0.4, verbose=True)
    print('-'*60)
```

**输出**：

![](img/Figure-5.18.jpg)

**图 5.18：** 基于 VADER 方法打印评论数据的样本预测

如样本预测所示，我们的数据集中没有中性分类。因此，接下来我们将退一步，设定一个阈值，高于该阈值则分类为正面，否则为负面情感：

```python
predicted_sentiments = [analyze_sentiment_vader_lexicon(review,
threshold=0.4, verbose=False) for review in reviews]
labels = ['negative', 'positive']
print(classification_report(sentiments, predicted_sentiments))
pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),
index=labels, columns=labels)
```

**输出**：基于 VADER 方法的分类报告和混淆矩阵。

![](img/Figure-5.19.jpg)

**图 5.19：** VADER 方法的分类报告和混淆矩阵

从评估结果来看，正确预测的正面评论和正确预测的负面评论之间有着良好的平衡。结果虽然不比前两种方法好太多，但略优于它们，且远优于最初两种方法。`Vader` 迄今为止是情感分类中最好的词典方法。

### 词典模型总结

|  | `Text-blob` | `AFINN` | `VADER` |
| 单词和字符数量 | 2920（来自 wordnet 同义词集的单词） | 3382 | 7518 |
| 年份 | 2014 | 2011 | 2014 |
| 数据集 | Pang 和 Lee 流行度数据集 v2.0 | 使用联合国气候变化大会（COP15）的推文 + 城市词典 + The Compass DeRose 情感词汇指南 + 维基词典构建 | 结合 LIWC、ANEW 和 GI 等情感词库以及来自微博的众多词汇特征 |
| 评分 | [-1 到 1] | [-5 到 5] 根据 SentiStrength | [-4 到 4] 10 人评分的平均值 |
| 表情符号和 Emoji 支持 | 否 | 仅表情符号 | 表情符号和 Emoji 都支持 |
| 论文或文档链接 | [`pypi.org/project/textblob-de/`](https://pypi.org/project/textblob-de/) | [`www2.imm.dtu.dk/pubdb/views/edoc_download.php/6006/pdf/imm6006.pdf`](http://www2.imm.dtu.dk/pubdb/views/edoc_download.php/6006/pdf/imm6006.pdf) | [`comp.social.gatech.edu/papers/icwsm14.vader.hutto.pdf`](http://comp.social.gatech.edu/papers/icwsm14.vader.hutto.pdf) |

**表 5.1：** 不同情感分类方法的比较

### 基于词典的情感分类的局限性

我们现在处理的数据是亚马逊上的电子产品评论，但我们看到的大多数模型都是使用电影评论数据集或其他数据集构建的（不是电子产品评论）。

考虑以下关于耳机的评论：

*"高降噪！"*

电子产品评论视角：正面

电影评论视角：?????

现在，就耳机而言，降噪是一个理想的功能。但放在电影评论的语境中看，完全讲不通。在某些地方，它甚至可能被分类为负面评论（因为存在"Cancellation"这个词）。这就是我们需要一个专门针对该领域评论进行训练的模型，来分类该领域文本评论的原因。这引出了监督式情感分类。我们将在下一章探讨这个问题。

### 结论

在本章中，我们以评论数据为例，尝试使用 `TextBlob`、`VADER`、`AFINN` 等不同方法来找出其情感倾向。在 `TextBlob` 中，我们尝试量化文本中个人意见和事实信息的数量，称之为主观性。此外，在 `AFINN` 中，我们尝试将文本中的单词与他们提供的标准单词进行比较。`VADER` 试图通过从获得的评分中取平均值来量化情感得分。尽管每种方法可能都很灵活，且各有其局限性，但根据我们的用例，我们需要仔细选择要使用的模型。在下一章中，我们将使用机器学习模型来分类评论中的情感。机器学习算法广泛应用于任何用例。我们将尝试将其应用于我们的情感评论，看看模型在我们的数据上表现如何。在下一章中，我们将把情感分类的研究扩展到机器学习技术。

### 问题

1. **无监督学习包含训练数据。**
   1. 正确
   2. 错误

2. **以下哪个功能在 `textBlob` 中不可用：**
   1. 词性标注
   2. 情感分析
   3. 特征提取

3. **`VADER` 是一种**
   1. 基于统计的情感分析
   2. 基于规则的情感分析

4. **整体情感是通过以下哪种方式获得的**
   1. 命名实体识别
   2. 极性分数的符号

### 答案

1. `b`
2. `c`
3. `b`
4. `b`

# 第 6 章

## 使用机器学习的文本分类

### 引言

在上一章中，我们看到了无监督情感分类技术，这些模型可以在其他数据集上进行训练。

例如：

考虑以下关于耳机的评论：

*"高降噪！"*

电子产品评论视角：正面

电影评论视角：?????

现在，就耳机而言，`noise cancellation` 是一个理想的功能。但放在电影评论的语境中看，完全讲不通。在某些地方，它甚至可能被分类为负面评论（因为存在 "cancellation" 这个词）。这就是我们需要一个专门针对该领域评论进行训练的模型，来分类该领域文本评论的原因。这引出了监督式情感分类。

### 结构

在本章中，我们将学习：

* 监督学习算法
  * 回归
  * 岭回归
  * 套索回归
  * 弹性网络
* 分类
  * k 近邻
  * 决策树
  * 随机森林
  * AdaBoost
  * 梯度提升机
* 网格搜索技术

#### 目标

学习本章后，你应该能够：

* 解释什么是监督学习
* 区分监督学习和无监督学习
* 识别回归和分类问题
* 简要理解各种监督学习算法的基本工作原理

### 监督学习


 
监督学习是一种机器学习算法。顾名思义，它会有一个监督者或教师来教模型该做什么。我们将数据分成两部分，即训练数据集和测试数据集。我们首先借助`training data`来构建模型，模型从中学习训练数据中的模式，并将其应用到测试数据中。模型将它在训练数据中学到的模式应用到测试数据上，从而预测新的或未见过的`test data`。训练数据包含标签以及我们要预测的目标变量。

例如，考虑一个学生正在准备期末考试。他会通过一套问答来练习，学习如何解题，然后参加一系列测试来验证自己的准备情况。之后，他带着整个训练过程中获得的所有经验去参加期末考试。

数据集中的变量类型如下：

*   自变量
*   因变量

让我们通过表格来比较和研究自变量和因变量之间的异同

| `Independent variable` | `Dependent variable` |
| 它们是输入变量。 | 它们是输出变量（也称为目标变量） |
| 它们独立于其他变量的变化。 | 它们依赖于其他变量（自变量）。 |
| 示例：对于房价预测问题，平方英尺、卧室数量、浴室数量、城市、人口等是自变量。 | 示例：对于同一个问题，房屋价格将是因变量。 |

**表 6.1：** 自变量和因变量的异同

### 监督学习算法的类型

监督学习是一种寻找自变量和因变量之间关系的方法。基于这种关系，我们现在可以预测新输入（自变量）的输出（因变量）。关系意味着建立一个可用于预测的数学方程。

根据输出变量（因变量）的类型，我们有两种监督学习：

*   **回归**：回归是一种监督学习，其输出是连续数据。示例：预测员工工资、预测保险保费、预测房价等。
*   **分类**：分类是一种监督学习，其输出是定义好的标签或类别数据。示例：预测性别、预测邮件是否为垃圾邮件、预测客户是否会购买等。分类可以是二分类或多分类。在处理分类类型问题时，我们将关注的不同评估指标与上一章讨论的相同。

### 关于数据集

该数据集包含 1996 年 5 月至 2018 年 10 月期间亚马逊评论的产品评论和元数据。其中，

*   `index`：这是给每条评论的索引编号。
*   `title`：这是评论的标题。
*   `review`：这是评论文本。
*   `sentiment`：这是 1 或 2。

其中 2 代表正面情感，1 代表负面情感。我们已经获取了带标签的数据集，因此可以方便地对每个模型进行相互基准测试。

### 加载必要的库

我们有一个专门的机器学习算法库，需要先导入，同时还需要导入其他库：

```
!pip install xgboost
!pip install textsearch
!pip install contractions
!pip install tqdm
!python -m spacy validate
!python -m spacy download en
!pip install emot --upgrade
!pip install emo_unicode
!pip install emoji
import pandas as pd
import numpy as np
from numpy import sqrt
from numpy import argmax
import seaborn as sns
from matplotlib import pyplot
from sklearn.model_selection import train_test_split
%matplotlib inline

### Models Library
from sklearn.linear_model import LogisticRegression
from sklearn.linear_model import SGDClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB, BernoulliNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.ensemble import AdaBoostClassifier
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from xgboost import XGBClassifier
from sklearn.preprocessing import StandardScaler, MinMaxScaler
from sklearn.metrics import roc_auc_score, confusion_matrix, recall_score, precision_score, accuracy_score
from sklearn.metrics import roc_curve, precision_recall_curve, classification_report, f1_score
from sklearn.feature_extraction.text import TfidfVectorizer

### Model Evaluation
from sklearn.model_selection import cross_val_score
from sklearn.model_selection import GridSearchCV
from sklearn.metrics import confusion_matrix
from sklearn.metrics import roc_curve

### Hyperparameter optimization
from sklearn.model_selection import RandomizedSearchCV, GridSearchCV

### Other
import os
import warnings
from sklearn.utils.testing import ignore_warnings
from sklearn.exceptions import ConvergenceWarning
%matplotlib inline
warnings.filterwarnings("ignore", category=FutureWarning)
warnings.filterwarnings("ignore", category = ConvergenceWarning)
from Preprocess import text_pre_processor
```

在这里，我们将使用`sklearn`为我们提供的混淆矩阵和分类报告来进行评估。TQDM 用于为我们的进程实现进度条。

函数文件`Preprocess.py`包含一个预先写好的函数，封装了所有其他预处理函数。其文档字符串和参数如下：

![](img/Figure-6.1.jpg)

**图 6.1：** `text_pre_processor`中的默认参数

在这里，根据你的需求将参数赋值为`true`或`false`即可使用。此外，如果你需要进度条，请从`Preprocess`文件中导入函数`corpus_pre_processor`并使用它。

### 导入数据集

尽管有大量可用的产品评论，我们将选取电子产品数据评论。第一步是读取数据：

```
dataset = pd.read_excel(r'Input/Electronics_data.xlsx')
```

### 预处理

现在让我们执行一些本书前几章中介绍的基本预处理：

```
#dropping all the null values
dataset = dataset.dropna()
dataset['Reviews'] = dataset['Reviews'].apply(text_pre_processor)

### Spell Correct Algorithm
from symspellpy.symspellpy import SymSpell

### import the module
max_edit_distance_dictionary = 0
prefix_length = 7

### create object
sym_spell = SymSpell(max_edit_distance_dictionary, prefix_length)
dictionary_path = "frequency_dictionary_en_82_765.txt"
term_index = 0 # column of the term in the dictionary text file
count_index = 1 # column of the term frequency in the dictionary text file

if not sym_spell.load_dictionary(dictionary_path, term_index, count_index):
    sym_spell.load_dictionary(dictionary_path, term_index, count_index)

#performing word segmentation and replacing with corrected spelling
dataset['Reviews'] = dataset['Reviews'].apply(sym_spell.word_segmentation)
dataset['Reviews'] = dataset['Reviews'].apply(lambda x: x.corrected_string)

def convert(data):
    if data == 2:
        return 1
    if data == 1:
        return 0

dataset['sentiment'] = dataset['sentiment'].apply(convert)
dataset.head()
```

**输出**：从每条评论中提取情感：

![](img/Figure-6.2.jpg)


 
 **图 6.2：** 经过一些预处理后的情感评论提取，并显示前几条记录

仔细查看数据；这里的情感值为 2 表示积极，1 表示消极。让我们将它们转换为 1 和 0：

```
def convert(data):
    if data == 2:
        return 1
    if data == 1:
        return 0

dataset['sentiment'] = dataset['sentiment'].apply(convert)
```

### 执行 TF-IDF

我们在这里使用 TF-IDF，是因为它提供了排名重要性的分数。任何单词的 tfidf 分数定义为：

`tf(w) * idf(w)`

其中 `tf` 是单词的词频，`idf` 是逆文档频率（详见 *第 2 章：文本到数字*）。

让我们首先开始将数据拆分为训练数据和测试数据，以便让模型从数据中学习。然后，我们将为样本数据构建 TF-IDF 向量

```
#Test Train Split
x = dataset['Reviews']
y = dataset['sentiment']
x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)

def tf(data):
    tfidf = TfidfVectorizer(ngram_range=(1, 2))
    emb = tfidf.fit_transform(data)
    return emb, tfidf

X_train_tfidf, tfidf = tf(x_train)
X_test_tfidf = tfidf.transform(x_test)
```

### 模型构建

由于我们要训练很多模型，让我们编写一个函数来提高可重用性。这样，任何时候我们需要，都可以直接调用该函数。

```
def modelfit(alg, train_X, train_Y,test_X, test_Y, performCV=True,
cv_folds=5):
    #Fit the algorithm on the data
    alg.fit(train_X, train_Y)
    
    #Perform cross-validation: 5 – fold cross validation
    if performCV:
        cv_score = cross_val_score(alg, train_X, train_Y, cv=cv_folds, scoring='f1_macro')
        print("CV Score : Mean - %.7g | Std - %.7g | Min - %.7g |
Max - %.7g" %np.mean(cv_score),np.std(cv_score),
np.min(cv_score),np.max(cv_score)))
    
    #Print model report:
    print("\nModel Report with test")
    pred = alg.predict(test_X)
    print(classification_report(test_Y, pred))
    labels = ['negative', 'positive']
    print(pd.DataFrame(confusion_matrix(test_Y, pred), index=labels, columns=labels))
    yhat = alg.predict_proba(test_X)
    yhat = yhat[:, 1]
    
    # calculate roc curves
    fpr, tpr, thresholds = roc_curve(test_Y, yhat)
    
    # calculate the g-mean for each threshold sensitivity * specificity
    gmeans = sqrt(tpr * (1-fpr))
    
    # locate the index of the largest g-mean
    ix = argmax(gmeans)
    print('Best Threshold=%f, G-Mean=%.3f' % (thresholds[ix], gmeans[ix]))
    
    # plot the roc curve for the model
    pyplot.plot([0,1], [0,1], linestyle='--', label='No Skill')
    pyplot.plot(fpr, tpr, marker='.', label='Logistic')
    pyplot.scatter(fpr[ix], tpr[ix], marker='o', color='black', label='Best')
    
    # axis labels
    pyplot.xlabel('False Positive Rate')
    pyplot.ylabel('True Positive Rate')
    pyplot.legend()
    
    # show the plot
    pyplot.show()
    prediction_threshold= [1 if x > thresholds[ix] else 0 for x in yhat]
    print(pd.DataFrame(confusion_matrix(test_Y, prediction_threshold),index=labels, columns=labels))
```

### 模型拟合

#### 逻辑回归

这是一个预测概率模型，在其基本层面上使用 `sigmoid 函数`（也称为 `logistic 函数`）将线性回归的预测值映射到 0 和 1 之间的概率：

![](img/Figure-6.3.jpg)

**图 6.3：** 基于 sigmoid 曲线的逻辑回归执行二分类

sigmoid 函数的公式：

`f(x) = 1 / (1 + e^(-x))`

让我们从头开始，逐一应用所有分类算法，检查哪种算法从数据中学习得最好。首先，我们将使用逻辑回归。

```
from sklearn.linear_model import LogisticRegression
log_cv = LogisticRegression()
modelfit(log_cv, X_train_tfidf, y_train,X_test_tfidf, y_test, performCV=True,cv_folds=5)
```

**输出**：

检查逻辑回归中交叉验证的最小值、最大值和标准差值：

```
CV Score: Mean - 0.847158 | Std - 0.003634912 | Min - 0.8422632 | Max - 0.8513985

Model Report with test
     precision      recall   f1-score   support
0              0.85    0.84     0.85     4951
1              0.84    0.86     0.85     5049
micro avg  0.85    0.85     0.85     10000
macro avg  0.85    0.85     0.85     10000
weighted avg  0.85    0.85     0.85     10000

negative positive
negative 4144  807
positive 705  4344

Best Threshold=0.522374, G-Mean=0.850
```

![](img/Figure-6.4.jpg)

**图 6.4：** 逻辑回归的 ROC 曲线

```
  negative positive
negative 4240   711
positive 788  4261
```

在这里，输出中的 `CV_Score` 给出了 5 折交叉验证的平均 f1-macro 分数、最小值、最大值和标准差。但这些参数是什么呢？

- **TP（真正例）**：模型预测为正例的正例记录数量。
- **FP（假正例）**：被预测为正例的负例记录数量。
- **FN（假负例）**：被预测为负例的正例记录数量。
- **TN（真负例）**：模型预测为负例的负例记录数量。

评估指标如下：

- **准确率**：这是所有正确预测数与总决策数的比值。![](img/p199.jpg)
- **灵敏度**：这告诉我们模型能正确预测多少正例。这也称为召回率。![](img/p199a.jpg)
- **特异度**：这告诉我们模型能正确预测多少负例。![](img/p199b.jpg)
- **精确率**：这告诉我们正确预测的正例与总正例预测数的比值。![](img/p199c.jpg)
- **F1 分数**：这是精确率和召回率的调和平均数。该指标的最大值为 1。![](img/p200.jpg)
- **G-mean**：这是灵敏度和特异度的几何平均数。

`G-means = Sqrt(Sensitivity * Specificity)`

即使我们有了准确率，为什么还需要 F1 分数和 G-mean？考虑以下混淆矩阵：

![](img/c06eq-1.jpg)

在这里，这个例子中：

![](img/p200a.jpg)

确实非常好的准确率，太棒了！！但仔细看。这是一个不平衡的类别，我们有 950 个正值和只有 50 个负值。所以分类器以准确率为指标，只预测了大部分正值，并夸耀预测得很好。由于准确率只关注真实值，当遇到不平衡类别时就会失败。所以我们需要一个能在真正例、真负例以及假负例和假正例之间取得平衡的指标，因为它们也至关重要。因此，如果我们在现实生活中面对不平衡数据集，我们使用调和平均数即 F1 分数。这也是我们使用灵敏度和特异度的几何平均数来找到分类的最佳阈值的原因：

![](img/Figure-6.5.jpg)

**图 6.5：** 逻辑回归的 ROC 曲线以及最佳阈值

我们有两个混淆矩阵输出：一个是默认阈值 0.5，另一个是使用 g-mean 方法找到最佳阈值后的结果。

**默认阈值：**

```
  negative positive
negative 4144  807
positive 705  4344
```

`Best Threshold=0.522374, G-Mean=0.850`

**使用找到的最佳阈值：**

```
negative positive
negative 4144  807
positive 705  4344
```

逻辑回归分类是最基本的分类方法，它容易过拟合，所以让我们继续看看在逻辑回归中应用正则化的更多衍生方法。

### Lasso 正则化


 
 `Lasso` 代表 `Least Absolute Shrinkage and Selection Operator`，它使用模数惩罚函数。该方法被广泛使用，主要是因为它能同时进行正则化和变量选择。Lasso 从特征集中选取一个高度相关的变量，而忽略其他变量：

```
lasso = LogisticRegression(penalty='l1')
modelfit(lasso,X_train_tfidf, y_train,X_test_tfidf,
y_test ,performCV=True,cv_folds=5)
```

在逻辑回归中，可以通过将参数 `penalty` 设置为 `l1` 来实现 Lasso 正则化。

**输出**：检查 Lasso 正则化（L1 – 惩罚项）中交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.840489 | Std - 0.005524251 | Min - 0.8309865 | Max
- 0.8471447
Model Report  with   test
   precision recall  f1-score support
0   0.84  0.83  0.83  4901
1   0.84  0.85  0.84  5099
micro avg  0.84  0.84  0.84  10000
macro avg  0.84  0.84  0.84  10000
weighted avg  0.84  0.84  0.84  10000
   negative positive
negative 4057  844
positive 762  4337
Best Threshold=0.473930, G-Mean=0.839
```

![](img/Figure-6.6.jpg)

**图 6.6：** Lasso 正则化的 ROC 曲线（逻辑回归上的 L1 惩罚项）

```
   negative positive
negative 3993  908
positive 691  4408
```

观察结果；这些结果与我们在没有任何惩罚项的逻辑回归中看到的结果并没有太大不同。这可能是因为 Lasso 仅从所有特征中选择一个高度相关的变量，而该变量可能也包含了一些信息。让我们继续看看岭回归，观察其生成的指标如何。

### 岭正则化

岭正则化，也称为 `Tikhonov Regularization`，特别适用于数据中存在多重共线性的情况。模型的性能会显著提高，同时模型的偏差会有轻微的补偿。该惩罚项是加到线性回归最小二乘项上的一个平方项：

```
ridge = LogisticRegression(penalty='l2')
modelfit(ridge,X_train_tfidf, y_train,X_test_tfidf, y Mic_test_tfidf, y_test ,
performCV=True,cv_folds=5)
```

在逻辑回归中，可以通过将参数 `penalty` 设置为 `l2` 来实现岭正则化。

**输出**：检查岭正则化（L2 – 惩罚项）中交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.8511983 | Std - 0.005526248 | Min - 0.8447731 | Max
- 0.8592897
Model Report with test
  precision  recall  f1-score support
0  0.85   0.85  0.85  4901
1  0.86   0.86  0.86  5099
micro avg 0.85   0.85  0.85  10000
macro avg 0.85   0.85  0.85  10000
weighted avg 0.85   0.85  0.85  10000
   negative positive
negative 4161  740
positive 723  4376
Best Threshold=0.488950, G-Mean=0.854
```

![](img/Figure-6.7.jpg)

**图 6.7：** 岭回归的 ROC 曲线（逻辑回归上的 L2 惩罚项）

```
   negative positive
negative 4117  784
positive 669  4430
```

结果与后者相比并没有太大差异，但我们多少能看到分数上的一些提升。现在让我们继续看看弹性网络，观察其结果如何。

### 弹性网络分类器

弹性网络在最小二乘项上同时应用岭回归和 Lasso 的惩罚项。它克服了 Lasso 仅选择一个特征而忽略其他特征的局限性，通过在其中加入岭回归的惩罚项，使损失函数凸向一个唯一的局部最小值：

```
elasticnet = SGDClassifier(loss='log')
modelfit(elasticnet,X_train_tfidf, y_train,X_test_tfidf, y_test ,
performCV=True, cv_folds=5)
```

**输出**：检查弹性网络分类器中交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.8371281 | Std - 0.005742721 | Min - 0.8303342 | Max
- 0.8449651
Model Report with test
  precision  recall  f1-score support
0  0.83   0.83  0.83  4901
1  0.84   0.84  0.84  5099
micro avg 0.83   0.83  0.83  10000
macro avg 0.83   0.83  0.83  10000
weighted avg 0.83   0.83  0.83  10000
   negative positive
negative 4081  820
positive 831  4268
Best Threshold=0.503046, G-Mean=0.836
```

![](img/Figure-6.8.jpg)

**图 6.8：** 弹性网络分类器的 ROC 曲线（逻辑回归上的 L1 和 L2 惩罚项）

```
   negative positive
negative 4108  793
positive 848  4251
```

我们可以非常确定，这里获得的结果并非由于过拟合或多重共线性所致。

### 朴素贝叶斯算法

朴素贝叶斯是一种基于贝叶斯定理的分类算法，主要用于文本分类。它被称为"朴素"是因为该算法假设所有特征和样本之间都是相互独立的。该算法由朴素贝叶斯定理演变而来，如下所示：

![](img/p206.jpg)

当给定数据较少时，朴素贝叶斯算法在分类方面非常高效。朴素贝叶斯算法的一种类型是伯努利朴素贝叶斯。我们使用这种方法，因为它在用于分类的数据也是二项分布时非常高效。例如，从 TF-IDF 中取 1 或 0：

```
bnb = BernoulliNB()
modelfit(bnb,X_train_tfidf, y_train,X_test_tfidf, y_test ,
performCV=True,cv_folds=5)
```

**输出**：检查朴素贝叶斯中交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.8236278 | Std - 0.003620258 | Min - 0.8176006 | Max
- 0.8273219
Model Report  with   test
   precision recall  f1-score support
0   0.89  0.72  0.80  4901
1   0.77  0.92  0.84  5099
micro avg  0.82  0.82  0.82  10000
macro avg  0.83  0.82  0.82  10000
weighted avg  0.83  0.82  0.82  10000
   negative positive
negative 3516  1385
positive 422  4677
Best Threshold=0.992299, G-Mean=0.853
```

![](img/Figure-6.9.jpg)

**图 6.9：** 朴素贝叶斯的 ROC 曲线

```
   negative  positive
negative 4321  580
positive 896  4203
```

看到输出我并不惊讶；岭回归和 Lasso 的输出优于朴素贝叶斯，因为朴素贝叶斯分类器比后者具有更高的偏差和更低的方差，而当我们有更高的偏差时，朴素贝叶斯会是更好的分类器。然而，一旦定义了合适的阈值，结果看起来会更好。

### K – 近邻算法

KNN 使用距离作为分类数据的参数；距离该数据点最近的 K 个邻居的性质也将是该数据点的分类结果：

```
knn = KNeighborsClassifier()
modelfit(knn,X_train_tfidf, y_train,X_test_tfidf, y_test ,
performCV=True,cv_folds=5)
```

**输出**：检查 k 近邻中交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.7128013 | Std - 0.004032283 | Min - 0.7071079 | Max
- 0.7196058
Model Report with test
  precision recall  f1-score support
0  0.71  0.67  0.69  4901
1  0.70  0.73  0.71  5099
micro avg 0.70  0.70  0.70  10000
macro avg 0.70  0.70  0.70  10000
weighted avg 0.70  0.70  0.70  10000
   negative positive
negative 3299  1602
positive 1372  3727
Best Threshold=0.600000, G-Mean=0.701
```

![](img/Figure-6.10.jpg)

**图 6.10：** k 近邻的 ROC 曲线

```
   negative positive
negative 4301  600
positive 2663  2436
```


 
函数中的默认邻居值为 5。从结果来看，与其他模型相比，效果并不理想。我们来调整一下参数，看看输出如何变化。KNN 中重要的参数有 `neighbors`、`weights` 和 `leaf_size`。它们的默认值分别为 5、`weights = 'Uniform'`（表示所有邻居在分类时获得均匀投票），但 `distance` 表示权重将根据距离来分配，以及叶大小为 30：

```
knn = KNeighborsClassifier(n_neighbors= 12, weights='distance',
leaf_size = 30)
modelfit(knn, X_train_tfidf, y_train, X_test_tfidf, y_test ,
performCV=True, cv_folds=5)
```

**输出**：检查修改后的 k 近邻交叉验证的最小值、最大值和标准差值：

```
CV Score: Mean - 0.7204189 | Std - 0.004610988 | Min - 0.7132494 | Max
- 0.7272147
Model  Report  with   test
   precision recall  f1-score support
0   0.74  0.67  0.70  4893
1   0.71  0.77  0.74  5107
micro avg  0.72  0.72  0.72  10000
macro avg  0.72  0.72  0.72  10000
weighted avg  0.72  0.72  0.72  10000
   negative positive
negative 3291  1602
positive 1171  3936
```

`Best Threshold=0.501849, G-Mean=0.729`

![](img/Figure-6.11.jpg)

**图 6.11：** 修改后 kNN 的 ROC 曲线

```
   negative positive
negative 3533  1360
positive 1349  3758
```

我们稍微调整了一下参数，结果比默认值有所改善。现在来看看决策树。

### 决策树

在使用决策树回归器或任何基于树的算法时，最重要的参数是树的最大深度。仔细选择这个参数非常重要，因为它们可能导致欠拟合或过拟合。因此，考虑不同的值来查看它们的分数，然后从中选择最佳的进行（超参数调优）：

```
Decision=DecisionTreeClassifier(max_depth = 15)
modelfit(decision, X_train_tfidf, y_train, X_test_tfidf, y_test ,
performCV=True, cv_folds=5)
```

**输出**：检查决策树交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.7021508 | Std - 0.006941328 | Min - 0.6949614 | Max
- 0.7140867
Model Report  with   test
   precision recall  f1-score support
0   0.68  0.79  0.73  5016
1   0.75  0.63  0.68  4984
micro avg  0.71  0.71  0.71  10000
macro avg  0.71  0.71  0.71  10000
weighted avg  0.71  0.71  0.71  10000
   negative positive
negative 3957  1059
positive 1855  3129
```

`Best Threshold=0.436620, G-Mean=0.705`

![](img/Figure-6.12.jpg)

**图 6.12：** 决策树的 ROC 曲线

```
negative positive
negative 3956  1060
positive 1854  3130
```

嗯，我们把深度改为 20，看看性能如何变化：

```
Decision=DecisionTreeClassifier(max_depth = 20)
modelfit(decision, X_train_tfidf, y_train, X_test_tfidf, y_test, performCV=True, cv_folds=5)
```

**输出**：检查修改后决策树交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.7131039 | Std - 0.002151426 | Min - 0.7110336 | Max
- 0.7164291
Model Report with test
   precision recall  f1-score support
0  0.69  0.75  0.72  4893
1  0.74  0.68  0.71  5107
micro avg 0.71  0.71  0.71  10000
macro avg 0.72  0.72  0.71  10000
weighted avg 0.72  0.71  0.71  10000
   negative positive
negative 3691  1202
positive 1650  3457
```

`Best Threshold=0.490196, G-Mean=0.715`

![](img/Figure-6.13.jpg)

**图 6.13：** 修改后决策树的 ROC 曲线

```
negative positive
negative 3691  1202
positive 1642  3465
```

增加 `max_depth` 显然会提高结果，因为模型会随着深度的增加而学习更多。

### 随机森林

现在让我们使用随机森林算法进行预测。决策树只有一个参数，但当涉及到随机森林时，我们将关注 4 个参数：

- `min_samples_split`
- `n_estimators`
- `max_depth`
- `max_leaf_nodes`

但是我们如何找到这些参数的最佳值呢？虽然最佳参数值取决于数据的性质，但我们如何开始呢？让我们首先使用默认参数构建一个随机森林分类模型：

```
random=RandomForestClassifier()
modelfit(random, X_train_tfidf, y_train, X_test_tfidf, y_test ,
performCV=True, cv_folds=5)
```

**输出**：检查随机森林交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.7496576 | Std - 0.005162753 | Min - 0.7409592 | Max
- 0.7549668
Model Report with test
   precision recall   f1-score support
0  0.70  0.81  0.75  4893
1  0.79  0.67  0.72  5107
micro avg 0.74  0.74  0.74  10000
macro avg 0.74  0.74  0.74  10000
weighted avg 0.75  0.74  0.74  10000
negative positive
negative 3966  927
positive 1680  3427
```

`Best Threshold=0.600000, G-Mean=0.738`

![](img/Figure-6.14.jpg)

**图 6.14：** 随机森林的 ROC 曲线

```
   negative positive
negative 4433  460
positive 2571  2536
```

从仅使用默认参数的结果来看，它们在一定程度上比 KNN 或决策树更好，所以让我们也看看其他集成学习技术使用默认参数的表现如何。

### Ada Boost

谈到理解提升，Ada boost 是一个起点。它基本上是为二分类目的而构建的。Ada boost 可用于提高任何机器学习模型的性能：

```
ada=AdaBoostClassifier()
modelfit(ada, X_train_tfidf, y_train, X_test_tfidf, y_test ,
performCV=True, cv_folds=5)
```

**输出**：检查修改后 AdaBoost 分类器交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.7560739 | Std - 0.005459218 | Min - 0.7480712 | Max
- 0.7644373
Model Report with test
   precision recall  f1-score support
0  0.80  0.66  0.72  4901
1  0.72  0.84  0.77  5099
micro avg 0.75  0.75  0.75  10000
macro avg 0.76  0.75  0.75  10000
weighted avg 0.76  0.75  0.75  10000
   negative positive
negative 3257  1644
positive 838  4261
```

`Best Threshold=0.500576, G-Mean=0.765`

![](img/Figure-6.15.jpg)

**图 6.15：** AdaBoost 的 ROC 曲线

```
negative positive
negative 3820  1081
positive 1274  3825
```

### 梯度提升机

AdaBoost 和梯度提升的主要区别在于，Ada boost 使用权重较大的数据点来识别算法的缺陷，而梯度提升则使用梯度技术来找到同样的缺陷：

```
gd=GradientBoostingClassifier()
modelfit(gd, X_train_tfidf, y_train, X_test_tfidf, y_test , performCV=True,
cv_folds=5)
```

**输出**：检查梯度提升机交叉验证的最小值、最大值和标准差值：

```
CV Score : Mean - 0.7723567 | Std - 0.004196055 | Min - 0.7673649 | Max
- 0.778801
Model Report with test
   precision recall  f1-score support
0  0.79  0.71  0.75  4901
1  0.75  0.82  0.78  5099
micro avg 0.77  0.77  0.77  10000
macro avg 0.77  0.77  0.77  10000
weighted avg 0.77  0.77  0.77  10000
   negative positive
negative 3476  1425
positive 900  4199
```

`Best Threshold=0.509350, G-Mean=0.775`

![](img/Figure-6.16.jpg)


 
 **图 6.16：** 梯度提升机的 ROC 曲线

`negative positive`

`negative 3805 1096`

`positive 1154 3945`

### XG-Boost

集成学习家族中的另一种梯度提升算法是极端梯度提升（Xtreme – gradient boosting）。它是一种基于决策树的集成机器学习技术。这是所有提升技术中表现最好的：

```python
xgb=XGBClassifier()

modelfit(xgb, X_train_tfidf, y_train, X_test_tfidf, y_test ,

performCV=True, cv_folds=5)
```

**输出**：检查 XG-Boost 中交叉验证的最小值、最大值和标准差：

`CV Score : Mean - 0.8217265 | Std - 0.004801232 | Min - 0.8142027 | Max - 0.8285369`

`Model Report with test`

`precision recall f1-score support`

`0 0.83 0.79 0.81 4901`

`1 0.81 0.84 0.83 5099`

`micro avg 0.82 0.82 0.82 10000`

`macro avg 0.82 0.82 0.82 10000`

`weighted avg 0.82 0.82 0.82 10000`

`negative positive`

`negative 3890 1011`

`positive 799 4300`

`Best Threshold=0.544441, G-Mean=0.824`

![](img/Figure-6.17.jpg)

**图 6.17：** XGBoost 的 ROC 曲线

`negative positive`

`negative 4120 781`

`positive 983 4116`

正如我们可以清楚看到的，输出没有过拟合，即使在默认参数下也是所有其他提升技术中表现最好的。

### 网格搜索

正如在前面的模型实现中所看到的，如果我们调整模型的参数，模型性能似乎会有所提升。这种调整参数以获得更好结果的过程称为超参数调优。`GridsearchCV` 是一个 Python 库，它使用给定的不同模型参数执行模型评估。我们仅针对随机森林实现了这一点，我们鼓励你使用不同的模型参数进行探索，因为这是一个非常耗时的过程。

我们关注的 4 个参数如下：

* `min_samples_split,`
* `n_estimators,`
* `max_depth,`
* `max_leaf_nodes`

让我们操作不同的值，我们认为这些值可以为所有这些参数带来良好的结果：

```python
from sklearn.ensemble import RandomForestRegressor

from sklearn.model_selection import GridSearchCV

### Create the parameter grid based on the results of random search

param_grid = {

'min_samples_split': [3,5],

'n_estimators': [100,150],

'max_depth': [50,75,100],

'max_leaf_nodes': [15000,20000]

}

### Create a based model

rf = RandomForestRegressor()

### Instantiate the grid search model

grid_search = GridSearchCV(estimator = rf, param_grid = param_grid,

cv = 3, n_jobs = -1, verbose = 1,scoring = 'roc_auc')
```

在这里，我们关注的模型是随机森林，参数是上面给出的那些，使用 3 折交叉验证，评分参数为 `roc_auc`。然后，我们用数据拟合它：

```python
### Fit the model

grid_search.fit(X_train_tfidf, y_train)

grid_search.best_params_
```

由于我们设置了 `verbose = 1`，

**输出**：

![](img/Figure-6.18.jpg)

**图 6.18：** 进度条显示已完成的工作数量和所用时间

`{'max_depth': 100,`

`'max_leaf_nodes': 20000,`

`'min_samples_split': 5,`

`'n_estimators': 150}`

`CV Score : Mean - 0.8108721 | Std - 0.004720006 | Min - 0.8043026 | Max - 0.8188368`

现在让我们在模型拟合中也使用相同的参数：

```python
random=RandomForestClassifier(bootstrap= True, max_depth =100,

max_leaf_nodes= 20000, min_samples_split= 5, n_estimators= 150)

modelfit(random,X_train_tfidf, y_train,X_test_tfidf, y_test ,

performCV=True,cv_folds=5)

grid_search.best_params_
```

**输出**：

`CV Score : Mean - 0.8222671 | Std - 0.001536159 | Min - 0.8194666 | Max - 0.8238692`

`Model Report with test`

`precision recall f1-score support`

`0 0.85 0.77 0.81 4880`

`1 0.80 0.87 0.83 5120`

`micro avg 0.82 0.82 0.82 10000`

`macro avg 0.82 0.82 0.82 10000`

`weighted avg 0.82 0.82 0.82 10000`

`negative positive`

`negative 3780 1100`

`positive 689 4431`

`Best Threshold=0.516493, G-Mean=0.827`

![](img/Figure-6.19.jpg)

**图 6.19：** 随机森林分类器的 ROC 曲线（使用网格搜索）

`negative positive`

`negative 4073 807`

`positive 930 4190`

结果显然比默认参数更好。但这真的是一个非常漫长且耗时的过程。

### 结论

我们从词典模型转向了监督情感分类，因为词典模型虽然方便，但不是针对特定数据的，在某些特殊情况下可能会出现错误。我们尝试了不同的模型。从逻辑回归开始，通过施加惩罚项将其变为 lasso 或 ridge。这些模型的结果非常好。KNN 和基于树的模型需要更多的超参数调优才能提供更好到最佳的结果，或者也可以通过提升模型获得良好的结果。我们还学习了如何使用 Python 中的 `GridSearchCV` 库执行自动化的超参数调优。我们可以借助神经网络进一步利用这一结果，这将在下一章中介绍。

### 问题

1. **监督学习是指：**
   1. 不提供训练数据
   2. 训练数据未标注
   3. 训练数据已标注

2. **在回归模型中，我们假设每个变量相互独立：**
   1. 错误
   2. 正确

3. **以下哪项是惩罚项：**
   1. Lasso
   2. n_neighbors
   3. max_depth
   4. n_estimators

4. **n_neighbors 的默认值是：**
   1. 10
   2. 5
   3. 2

5. **当决策树进行超参数调优时会发生什么？**
   1. 训练数据过拟合到模型
   2. 训练数据欠拟合到模型
   3. 模型捕捉数据中的模式

### 答案

1. **c**
2. **a**
3. **a**
4. **b**
5. **b**

### 项目

1. 执行网格搜索，找到 KNN 分类器的最优参数，并使用相同的参数拟合模型。

# 第 7 章

## 使用深度学习进行文本分类

### 引言

深度学习是机器学习的一个子集，其学习基于类似人脑的模型，即神经网络。大多数生物通过数百万个相互连接的细胞（称为神经元）来接收和处理信息。这些神经元存在于我们的大脑中，而试图复制这种复杂的人脑结构就是所谓的神经网络。`Andrew Ng` 在 2013 年的主题演讲中将深度学习解释为：

*使用大脑模拟，希望：*

*使学习算法更好、更易于使用。*

*在机器学习和人工智能方面取得革命性进展。*

*我相信这是我们朝着真正的人工智能取得进展的最佳途径*

![](img/Figure-7.1.jpg)

**图 7.1：** 不同算法与数据量的性能对比

（**来源：** Why Deep Learning? 幻灯片，作者 Andrew Ng，保留所有权利。）

### 结构

在本章中，我们将学习：

* 神经网络的基础知识
* 用于情感分类的神经网络
* 使用 TF-IDF 的神经网络
* 神经网络的架构
* 激活函数
* 使用 Word2Vec 模型创建神经网络
* 人工神经网络
* 使用 LSTM 进行情感分析
* 比较不同模型的结果

#### 目标

学习本章后，你应该能够：

* 详细了解神经网络的工作原理
* 区分各种神经网络
* 理解 LSTM 的工作原理
* 了解神经网络中广泛使用的不同激活函数


 
 * 将示例数据集扩展到不同的模型，并观察不同模型在相同数据上的表现

但为什么我们要尝试复制神经元的功能呢？

计算机甚至无法理解人脑可以轻松理解的简单事物，比如通过面部识别人类或理解自然语言（语音或文本）。虽然有很多神经网络可用，但最简单的是多层感知机：

![](img/Figure-7.2.jpg)

**图 7.2：** 神经网络的基本结构

这个多层感知机包含三层：输入层、隐藏层和输出层。这些神经元与不同的层相互连接，这些层为输入分配权重和偏置，并借助激活函数处理线性问题。

### 了解神经网络

神经网络最重要的特性之一是，无论输入数据多么杂乱或嘈杂，神经网络都会反复调整权重和偏置，直到预测出正确的类别。这被称为**反向传播**。

在这个训练过程中，带标签的训练集被反复处理，每次都会优化权重：

![](img/Figure-7.3.jpg)

**图 7.3：** 神经网络中的信息流

在这里，每一层从输入中提取信息，直到最终层做出决策。学生们觉得非常难以理解的是这些层到底做了什么。因此，我们不会去深入理解神经网络的数学原理，而只是看看它的高层工作原理。

### 用于情感分类的神经网络

回想一下，正如我们在前一章看到的，逻辑回归是情感分类中表现最好的分类器。如果逻辑回归能表现良好，那么神经网络也同样适用，因为逻辑回归本质上就是没有隐藏层的神经网络：

![](img/Figure-7.4.jpg)

**图 7.4：** 逻辑回归与神经网络的比较

### 使用 TF-IDF 的神经网络

这个 TF-IDF 我们已经见过很多次了。但它在神经网络中的表现如何呢？让我们来找出答案。我们将使用 TensorFlow 的高层封装。我们选择使用 `keras`，原因如下：

* 用户友好
* 易于扩展
* 模块化的代码结构
* 便捷的错误检测和修正

### 安装库

编写一个小函数来安装必要的包。有很多方法可以完成这个任务。让我们从使用函数开始：

```
import os

def package(package):
    try:
        import package
    except ImportError:
        print('Trying to Install required module')
        cmd = 'python -m pip install '+package
        os.system(cmd)

package('textsearch')
package('contractions')
package('tqdm')
!python -m spacy validate
!python -m spacy download en
package('emot')
package('emo_unicode')
package('emoji')
package('spacy')
package('en_core_web_sm')
```

使用与前几章相同的函数来安装包，该函数本质上检查包是否可用，如果不可用则进行安装。

### 导入库

第一步永远是导入包：

```
#General Libraries
import numpy as np
import pandas as pd
from Preprocess import text_pre_processor
import os
import warnings
from sklearn.utils.testing import 印 warnings
from sklearn.exceptions import ConvergenceWarning
%matplotlib inline
warnings.filterwarnings("ignore", category=FutureWarning)
warnings.filterwarnings("ignore", category = ConvergenceWarning)
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import TfidfVectorizer
from tqdm import tqdm_notebook as tqdm
tqdm().pandas()
import multiprocessing
from sklearn import utils

### Model Evaluation
from sklearn.model_selection import cross_val_score
from sklearn.metrics import confusion_matrix
from sklearn.metrics import classification_report

#Deep learning libraries
seed = 6
np.random.seed(seed)
from keras.models import Sequential
from keras.layers import Dense, Dropout
from keras.layers import Flatten
from keras.layers.embeddings import Embedding
from keras.preprocessing import sequence
from keras.preprocessing.text import Tokenizer
from keras.preprocessing.sequence import pad_sequences

#Gensim
package('gensim')
import gensim
from gensim.models.word2vec import Word2Vec
from gensim.models.doc2vec import TaggedDocument
```

### 导入数据集

**关于数据集：**

该数据集包含 1996 年 5 月至 2018 年 10 月期间亚马逊评论的产品评论和元数据。

其中，

* `index`：这是分配给每条评论的索引编号。
* `title`：这是评论的标题。
* `review`：这是评论文本。
* `sentiment`：这是 1 或 2。

其中 2 代表正面情感，1 代表负面情感。我们已经获取了带标签的数据集，因此便于进行基准测试。这与我们前两章使用的数据集相同。

虽然有很多产品评论可用，但我们将选取电子产品数据评论：

```
dataset = pd.read_excel(r'Input/Electronics_data.xlsx')
```

### 预处理

现在让我们进行一些基本的预处理，这些在本书前几章已经介绍过（详见*第 1 章：基本文本预处理技术*）：

```
#dropping all the null values
dataset = dataset.dropna()

#Removing accented characters, special characters, numbers, converting
text to lowercase, removing stop_words and performing text lemmetization
dataset['Reviews'] = dataset['Reviews'].apply(text_pre_processor)

def convert(data):
    if data == 2:
        return 1
    if data == 1:
        return 0

dataset['sentiment'] = dataset['sentiment'].apply(convert)
```

### 训练集、测试集和验证集

我们将数据集分为训练集、测试集和验证集。其中训练集是模型从中学习的数据集，验证集是模型未见过的数据集，但用于调整超参数。例如，过拟合就是可以通过这个验证集发现的问题之一。最终评估将在测试集上进行。

```
Splitting the data to fit accordingly (independent and dependent variables)
Test Train Val Split
x = dataset['Reviews']
y = dataset['sentiment']
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2,
random_state=1)
x_train, x_val, yAU_train, y_val = train_test_split(x_train, y_train,
test_size=0.2, random_state=1)
x_train_tfidf, tfidf = tf(x_train)
x_test_tfidf = tfidf.transform(x_test)
x_val_tfidf = tfidf.transform(x_val)
```

### 执行 TF-IDF

我们在这里使用 TF-IDF，因为它提供了作为分数的排名重要性。任何词的 `tfidf` 分数定义为：

`tf(w) * idf(w)`

其中 `tf` 是词的词频，`idf` 是同一词的逆文档频率（详见*第 2 章：文本到数字*）。

```
def tf(data):
    tfidf = TfidfVectorizer(ngram_range=(1, 2))
    emb = tfidf.fit_transform(data)
    return emb, tfidf

X_train_tfidf, tfidf = tf(x_train)
X_test_tfidf = tfidf.transform(x_test)
```

### 模型构建

现在，让我们构建简单的 ANN 模型并用数据进行拟合。在此之前，让我们先了解神经网络内部的训练是如何工作的。


 
一个简单的神经网络通常由与数据变量数量相等的输入神经元、任意数量的隐藏层神经元，以及根据期望输出（回归/分类问题）确定的输出层神经元组成。

![](img/Figure-7.5.jpg)

**图 7.5：** 整个神经网络的工作模块

在这里，改变一个节点的权重将会改变整个神经网络的输出。因此，逐个改变权重变得完全不可能。于是，我们采用一种朴素的方法，最初从随机权重开始，不断调整权重以获得良好的结果。

### 线性回归

正如我们所看到的逻辑回归与神经网络之间的比较，理解线性回归的输出工作原理对于理解神经网络的输出至关重要。

假设我们有一个因变量 `y` 和一个自变量 `x`。预测的输出，即因变量，将由以下表达式建模：

`F(x) = m.x + b`

其输出图像如下所示：

![](img/Figure-7.6.jpg)

**图 7.6：** x 轴与 y 轴之间连线的图像

其中 `m` 表示直线的斜率，`b` 是 y 轴截距。如果我们要在这里使用优化算法，那就是连续调整斜率和 y 轴截距的值，以找到尽可能接近 `y` 的最佳值。

### 增加维度

当我们处理线性回归时，只有一个维度。但当涉及到神经网络时，我们所处理解决方案的维度会指数级增长，从而产生维度灾难（我们将在稍后解释）：

神经网络中有 2 个主要参数，即权重（Weight）和偏置（Bias）。

![](img/Figure-7.7.jpg)

**图 7.7：** 神经网络中的偏置和权重

不考虑偏置的公式如下：

![](img/c07eq-1.jpg)

那么，神经网络的总体输出将如下图所示：

![](img/Figure-7.8.jpg)

**图 7.8：** 神经网络的完整数学表示

其中，仅在最后一层描绘激活函数（如 sigmoid）的方程中，`W2` 表示输出层之前的权重矩阵。这被称为神经网络中的前向传播。记住，结果仍然是线性的，几乎与逻辑回归一样好。因此，我们添加一些非线性元素，这意味着打破 `y` 和 `x` 变量之间的线性关系。我们通过激活函数来实现这一点。

### 激活函数

激活函数是消除神经网络中线性的函数。我们将了解不同的激活函数及其优缺点：

| **激活函数** | **图像** | **公式** | **说明** |
| **Sigmoid** | ![](img/c07eq-2.jpg) | ![](img/c07eq-3.jpg) | Sigmoid 是一种非零激活函数。这是一种饱和激活函数，对于非常大的正值或负值会饱和。 |
| **Tanh** | ![](img/c07eq-4.jpg) | ![](img/c07eq-5.jpg) | 与 Sigmoid 不同，输出是零中心的。输出在红色区域的高值处仍然会饱和。Tanh 比 Sigmoid 更适合用于非线性。 |
| **ReLu** | ![](img/c07eq-6.jpg) | ![](img/c07eq-7.jpg) | 这是一种非饱和激活函数。该函数的主要缺点是对于负值为零，这在某些情况下可能导致神经元死亡。 |

**表 7.1：** 不同可用激活函数的比较

选择你想要拟合数据的神经网络类型，逐一指定每层中的神经元数量和其他参数。

```
model1 = Sequential()
model1.add(Dense(64, activation='relu', input_dim=753939))
model1.add(Dropout(0.2))
model1.add(Dense(1, activation='sigmoid'))
model1.compile(optimizer='adam',
loss='binary_crossentropy',
metrics=['accuracy'])
model1.summary()
```

这里隐藏层中用于非线性的激活函数是 `relu`，dropout 层用于避免过拟合，它有意关闭 20% 的神经元。输出层的激活函数是 Sigmoid，用于分类。Adam 是一种特别适用于神经网络的自适应优化器（要进一步了解 Adam，请阅读 **Adam: A Method for Stochastic Optimization**），损失函数对于二分类是 `binary_crossentropy`，对于多分类是 `categorical_crossentropy`。由于类别是平衡的，指标使用准确率。

**输出**：

```
_________________________________________________________________
Layer (type)                 Output Shape              Param #
=================================================================
dense_1 (Dense)              (None, 64)                48252160
_________________________________________________________________
dropout_1 (Dropout)          (None, 64)                0
_________________________________________________________________
dense_2 (Dense)              (None, 1)                 65
=================================================================
Total params: 48,252,225
Trainable params: 48,252,225
Non-trainable params: 0
_________________________________________________________________
```

回想一下，这与前面示例中看到的 3 层模型相同。

### 模型拟合

**Epoch、batch size 和 iterations：**

假设我们有 1000 行数据。1 个 epoch 是完整的一轮前向传播和反向传播。如果我们将 `batch_size` 设为 200，那么完成 1 个 epoch 需要 5 次迭代。请记住，`batch_size` 越大，内存占用越多：

```
model1.fit(x_train_tfidf, y_train, validation_data=(x_val_tfidf, y_val),
epochs=5, batch_size=32, verbose=2)
```

**输出**：

```
Train on 31997 samples, validate on 8000 samples
Epoch 1/5
- 600s - loss: 0.4321 - acc: 0.8230 - val_loss: 0.3247 - val_acc: 0.8578
Epoch 2/5
- 186s - loss: 0.0564 - acc: 0.9849 - val_loss: 0.3530 - val_acc: 0.8544
Epoch 3/5
- 186s - loss: 0.0064 - acc: 0.9991 - val_loss: 0.3719 - val_acc: 0.8531
Epoch 4/5
- 186s - loss: 0.0020 - acc: 0.9997 - val_loss: 0.3869 - val_acc: 0.8540
Epoch 5/5
- 187s - loss: 9.5515e-04 - acc: 0.9999 - val_loss: 0.4020 - val_acc: 0.8531
```

请注意，简单的神经网络在第一次尝试时就能在验证中达到 85.3% 的非常好的准确率。

### 交叉验证

你需要使用一种称为交叉验证的技术来交叉检查模型输出，每次都会打乱训练集和测试集，并检查结果是否相同。

```
score, acc = model1.evaluate(x_test_tfidf, y_test, batch_size=32)
#score here is the loss
print('Test score:', score)
print('Test accuracy:', acc)
```

**输出**：

```
10000/10000 [==============================] - 45s 4ms/step
Test score: 0.39069525314569475
Test accuracy: 0.8602
```

```
predictions = model1.predict_classes(x_test_tfidf)
labels = ['negative', 'positive']
print(classification_report(y_test, predictions))
pd.DataFrame(confusion_matrix(y_test, predictions), index=labels,
columns=labels)
```

**输出**：

```
   precision    recall  f1-score   support
           0       0.87      0.85      0.86      4889
           1       0.86      0.88      0.87      5111
    accuracy                           0.86     10000
   macro avg       0.86      0.86      0.86     10000
weighted avg       0.86      0.86      0.86     10000
  negative positive
negative 4143  746
```


 
 `positive 638 4473`

考虑到我们也在测试集上进行了验证，与其他机器学习模型相比，结果相当有前景，准确率达到了 86%。

### 基于 word2vec 的神经网络

由于我们已经完成了数据预处理并准备就绪，让我们沿用之前的方法，将该模型也应用于此。

### 数据拆分

在创建词向量之前，让我们先将文本拆分为单词，然后创建 word2vec 模型，并从中获取词向量：

```
def split_data(data):
    result = []
    for t in data:
        result.append(t.split())
    return result

#concatenating train, val and test data to create a word2vec model
x_total = pd.concat([x_train,x_val,x_test])
total_w2v = split_data(x_total)
```

### 创建 Word2Vec 模型

现在让我们创建一个 skip-gram `word2vec` 模型，并使用它来生成词向量：

```
sg = Word2Vec(sg=1, size=100, negative=5, window=2, min_count=2,
              workers= 8, alpha=0.065, min_alpha=0.065)

#Building dictionary using the set of words that we just split
sg.build_vocab([x for x in tqdm(total_w2v)])
```

在这里，我们将构建一个 100 维的 word2vec skip-gram 模型：

- `window`：我们为特定词的向量受其他词影响而设定的窗口范围。窗口越小，效果越好。
- `Sg`：Sg 代表 skip gram（更多详情请参考第 2 章"文本到数字"）。
- `Workers`：用于多线程训练模型（加快训练速度）。
- `min_count`：忽略总频率低于此值的所有词。
- `alpha`：初始学习率。
- `min_alpha`：训练后学习率可以下降到的最低点。

### Word2Vec 模型拟合

然后我们使用以下代码将数据拟合到模型中：

```
sg.train(utils.shuffle([x for x in tqdm(total_w2v)]),
         total_examples = len(total_w2v), epochs=6)
```

上述代码用于训练 6 个轮次。

### 创建词向量

使用我们创建的 skip-gram 模型，我们可以找到每个词的向量，如下所示：

`sg.wv['read']`

**输出**：

```
array([-0.1937362,   0.3990455,   0.0850077, -0.272696 , -0.07830252,
       -0.23962064, -0.09726249, -0.02105474,  0.1689831, -0.26478764,
        0.11108225,  0.07444373,  0.00601773,  0.20556577, -0.13986683,
        0.2714207,   0.3283642,   0.25141707,  0.48971176, -0.6011156,
        0.01686779, -0.09632193,  0.11754029,  0.42225716,  0.20130464,
        0.02463281,  0.03690429,  0.3936893,   0.16756882,  0.10034031,
       -0.10323804,  0.16661695, -0.10064546,  0.2685299, -1.0251167,
        0.0459257,   0.6711724,  -0.21779144, -0.04114356, -0.3616217,
        0.24996646,  0.1496649,   0.12941362,  0.3587408, -0.07591052,
       -0.12557231, -0.787246 ,  -0.22578818, -0.27236223,  0.08932468,
       -0.10549225, -0.43866402, -0.20253597, -0.1539268,   0.15079021,
       -0.16032937, -0.13345096,  0.29142833,  0.00404773,  0.38294435,
        0.05836251,  0.01285728, -0.13500537, -0.37669122, -0.1151268,
       -0.3247245,  -0.13049076,  0.31171608, -0.591815 ,  -0.27563733,
       -0.43477  ,   0.58140224,  0.00778078, -0.6150938,  -0.31234258,
        0.35757193,  0.11826501, -0.31800795,  0.51072454, -0.3777032,
       -0.23316053, -0.27777487, -0.3462714,  -0.4034308,   0.39627716,
        0.42543477, -0.18727864,  0.35531563, -0.26892292, -0.05950779,
        0.06533433, -0.08285447,  0.19028175, -0.21378762, -0.46301672,
        0.2897615,   0.38549647,  0.30845392,  0.22701745, -0.15376629],
       dtype=float32)
```

让我们看看能从数据中创建多少个词向量。我们将使用一个简单的 `for` 循环来存储我们的完整数据。

```
embeddings_index = {}
for w in sg.wv.vocab.keys():
    embeddings_index[w] = sg.wv[w]
print('Found %s word vectors.' % len(embeddings_index))
```

**输出**：

`Found 32445 word vectors.`

### 填充序列

在将数据输入模型之前，填充是一种预处理步骤，我们通过添加 0 使文本的所有行长度相等。所有行的长度都将等于包含最多词的行：

```
length = []
for x in x_train:
    length.append(len(x.split()))
maxlength = max(length)
print("The max length among the rows are:",maxlength)
```

**输出**：

`The max length among the rows are: 139`

为了执行填充，我们将使用 `keras` 中的 `pad_sequence` 函数：

```
#Padding the train data
x_train_w2v = pad_sequences(sequences, maxlen=maxlength)
print('Shape of data tensor:', x_train_w2v.shape)
```

**输出**：

`Shape of data tensor: (31997, 139)`

填充过程也在验证数据中重复进行，以保持一致性。通过这样做，我们确保训练和测试数据处于相同的数值范围内。

```
#Padding the validation data
sequences_val = tokenizer.texts_to_sequences(x_val)
x_val_w2v = pad_sequences(sequences_val, maxlen=maxlength)
print('Shape of data tensor:', x_val_w2v.shape)
```

**输出**：

`Shape of data tensor: (8000, 139)`

### 构建 ANN 模型

在构建模型之前，让我们开始构建模型的权重。这些权重本质上是训练数据集中所有词的嵌入：

```
#Setting the maximum number of words
num_words = 100000

#creating a dummy matrix with all zeros of dimension 100
embedding_matrix = np.zeros((num_words, 100))

#preparing the weight matrix
for word, i in tokenizer.word_index.items():
    #we take a total of 1,00,000 words in the weights not more than that
    if i >= num_words:
        continue
    #Getting the embeddings from the words from the sg model we built
    embedding_vector = embeddings_index.get(word)
    if embedding_vector is not None:
        embedding_matrix[i] = embedding_vector
```

**模型声明：**

预处理完成后，我们可以创建一个神经网络模型并将其拟合到我们的数据中。我们将要使用的神经网络是一个 Sequential 模型。让我们提供从头开始构建神经网络所需的输入。

```
model_w2v = Sequential()
e = Embedding(100000, 100, weights=[embedding_matrix],
              input_length=maxlength, trainable=True)
model_w2v.add(e)
model_w2v.add(Flatten())
model_w2v.add(Dense(256, activation='relu'))
model_w2v.add(Dense(1, activation='sigmoid'))
model_w2v.compile(loss='binary_crossentropy', optimizer='adam',
                  metrics=['accuracy'])
model_w2v.summary()
```

我们已经为模型初始化了一个嵌入层，其权重来自训练数据集的向量。这个层是一个非常灵活的层，可以以不同的方式使用，具体如下：

- 这个层可以保存为一个独立的层，从而可以在完全不同的模型中使用。
- 它可以像这里这样用于模型中，与模型一起学习。
- 它也可以用于迁移学习目的。

Flatten 用于展平输入。例如，如果将 Flatten 应用于输入形状为 (`batch_size, 2,2`) 的层，那么该层的输出形状将是 (`batch_size, 4`)（如 Keras 官方文档中所述）。

例如：

```
model = Sequential()
model.add(Conv2D(64, (3, 3),
          input_shape=(3, 32, 32), padding='same',))
### now: model.output_shape == (None, 64, 32, 32)
model.add(Flatten())
### now: model.output_shape == (None, 65536) #64*32*32
```

**输出**：

```
_________________________________________________________________
Layer (type)                 Output Shape              Param #
=================================================================
embedding_5 (Embedding)      (None, 139, 100)          10000000
_________________________________________________________________
flatten_3 (Flatten)          (None, 13900)             0
```


 
 ```
_________________________________________________________________
dense_7 (Dense)              (None, 256)               3558656
_________________________________________________________________
dense_8 (Dense)              (None, 1)                 257
=================================================================
Total params: 13,558,913
Trainable params: 13,558,913
Non-trainable params: 0
_________________________________________________________________
```

### 模型拟合

然后，我们用经过填充处理后的数据来拟合已构建的模型：

```python
model_w2v.fit(x_train_w2v, y_train, validation_data=(x_val_w2v, y_val),
epochs=5, batch_size=32, verbose=2)
```

**输出**：

```
Train on 31997 samples, validate on 8000 samples
Epoch 1/5
- 6s - loss: 0.4391 - acc: 0.7915 - val_loss: 0.3925 - val_acc: 0.8204
Epoch 2/5
- 6s - loss: 0.2131 - acc: 0.9156 - val_loss: 0.4662 - val_acc: 0.8131
Epoch 3/5
- 6s - loss: 0.0628 - acc: 0.9788 - val_loss: 0.6633 - val_acc: 0.8071
Epoch 4/5
- 6s - loss: 0.0102 - acc: 0.9978 - val_loss: 1.0037 - val_acc: 0.8073
Epoch 5/5
- 6s - loss: 0.0028 - acc: 0.9995 - val_loss: 1.1432 - val_acc: 0.8033
```

我们在验证集上仍然获得了比其他机器学习模型更好的结果，达到了 81%。这是使用神经网络实现词嵌入的非常简单的实现，我们保持这种方式以便读者理解。

### 交叉验证

一旦我们创建了模型，就需要对模型进行评估。为了确保模型表现出一致的性能，让我们应用交叉验证技术。

```python
score, acc = model_w2v.evaluate(x_test_tfidf, y_test, batch_size=32)
#score here is the loss
print('Test score:', score)
print('Test accuracy:', acc)
```

**输出**：

```
10000/10000 [==============================] - 0s 41us/step
Test score: 1.103556968009472
Test accuracy: 0.806
```

为了验证结果，有许多参数可供参考。但我们将使用混淆矩阵和分类报告来检查结果。这些参数准确地告诉我们有多少被错误预测，有多少被正确预测。

```python
predictions = model_w2v.predict_classes(x_test_w2v)
from sklearn.metrics import confusion_matrix, classification_report
labels = ['negative', 'positive']
print(classification_report(y_test, predictions))
pd.DataFrame(confusion_matrix(y_test, predictions), index=labels,
columns=labels)
```

**输出**：

```
              precision    recall  f1-score   support

   0       0.79      0.82      0.81      4889
   1       0.82      0.79      0.81      5111

   accuracy                           0.81     10000
   macro avg       0.81      0.81      0.81     10000
weighted avg       0.81      0.81      0.81     10000

negative positive
negative 4028  861
positive 1066 4045
```

然而，结果并不比使用 TFIDF 的 ANN 更好，但对于一个非常基础的模型来说仍然不错。始终记住，模型的复杂度越高，你需要调整的超参数就越多。因为这里 ANN 模型的性能还取决于 word2vec+和 ANN 中使用的超参数。

### 使用 LSTM 进行情感分析

考虑以下句子：

*"我出生在印度，我已经学习泰米尔语 23 年了………………………… 我非常精通 ________。"*

在这里，要预测空白处的内容，模型需要理解前面句子的上下文并预测出泰米尔语。普通神经网络所缺乏的是记忆。普通神经网络没有记忆单元，而 LSTM 具有非常可靠的记忆单元，包含 3 个门来实现其正常运作：输入门、遗忘门和输出门：

![](img/Figure-7.9.jpg)

**图 7.9：** 单个 LSTM 层的框图

*T – Tanh 函数， – Sigmoid 函数，+ - 逐点加法，X – 逐点乘法*

这三个门帮助我们保留非常长的记忆，以帮助我们找到上下文。无论如何，我们不会深入探讨 LSTM 的工作原理。遗忘门决定要记住什么和不要记住什么；回想一下，sigmoid 的输出总是 0 或 1。如果 sigmoid 的输出为 0，它就遗忘；如果 sigmoid 的输出为 1，它就记住。

### 导入数据集

第一步是使用`read_excel`读取数据。接下来，我们将对数据应用预处理技术：

```python
dataset = pd.read_excel(r'Input/Electronics_data.xlsx')
```

### 预处理

现在让我们执行一些基本的预处理，这些在本书前面的章节中已经介绍过（在*第 1 章：基本文本预处理技术*中有详细讨论）：

```python
#dropping all the null values
dataset = dataset.dropna()
#Removing accented characters, special characters, numbers, converting #text to lowercase, removing stop_words and performing text lemmetization
dataset['Reviews'] = dataset['Reviews'].apply(text_pre_processor)

def convert(data):
    if data == 2:
        return 1
    if data == 1:
        return 0

dataset['sentiment'] = dataset['sentiment'].apply(convert)
```

### 数据分割和填充

在对数据集进行填充后，我们将数据集分割为训练集、测试集和验证集：

```python
x = dataset
y = dataset['sentiment']
### Use the Keras tokenizer
tokenizer = Tokenizer(num_words=max_features)
tokenizer.fit_on_texts(x['Reviews'].values)
### Pad the data
X = tokenizer.texts_to_sequences(x['Reviews'].values)
X = pad_sequences(X, maxlen=maxlen)
x_train, x_test, y_train, y_test = train_test_split(X, y, test_size=0.2,
random_state=1)
x_train, x_val, y_train, y_val = train_test_split(x_train, y_train,
test_size=0.2, random_state=1)
```

### LSTM 模型构建

现在我们的数据已经准备好了。让我们逐步构建一个 LSTM 神经网络，并给出所有必要的参数。

```python
model = Sequential()
model.add(Embedding(max_features, embedding_size, input_length=maxlen))
model.add(Dropout(0.25))
model.add(LSTM(lstm_output_size))
model.add(Dense(1))
model.add(Activation('sigmoid'))
model.compile(loss='binary_crossentropy',
optimizer='adam',
metrics=['accuracy'])
model.summary()
```

**输出**：

```
_________________________________________________________________
_________________________________________________________________
Layer (type)                 Output Shape              Param #
=================================================================
embedding_1 (Embedding)      (None, 2000, 128)         2560000
_________________________________________________________________
dropout_1 (Dropout)          (None, 2000, 128)         0
_________________________________________________________________
lstm_1 (LSTM)                (None, 70)                55720
_________________________________________________________________
dense_1 (Dense)              (None, 1)                 71
_________________________________________________________________
activation_1 (Activation)    (None, 1)                 0
=================================================================
Total params: 2,615,791
Trainable params: 2,615,791
Non-trainable params: 0
_______________________________________________________
```

这是一个非常基础的 LSTM 模型，输入为嵌入层，dropout 层用于避免过拟合，它会故意关闭 25%的神经元。最后，输出层如下：

```python
print('Train...')
model.fit(x_train, y_train,
batch_size=batch_size,
epochs=epochs,
validation_data=(x_val, y_val))
```

**输出**：

```
Train...
```


 
 `Train on 31997 samples, validate on 8000 samples`

`Epoch 1/5`

`31997/31997 [==============================] - 3618s 113ms/step - loss: 0.4163 - acc: 0.8088 - val_loss: 0.3763 - val_acc: 0.8319`

`Epoch 2/5`

`31997/31997 [==============================] - 3210s 100ms/step - loss: 0.2745 - acc: 0.8875 - val_loss: 0.3913 - val_acc: 0.8307`

`Epoch 3/5`

`31997/31997 [==============================] - 3222s 101ms/step - loss: 0.1966 - acc: 0.9233 - val_loss: 0.4468 - val_acc: 0.8240`

`Epoch 4/5`

`31997/31997 [==============================] - 3218s 101ms/step - loss: 0.1038 - acc: 0.9617 - val_loss: 0.6313 - val_acc: 0.8150`

对于一个非常基础的 LSTM 模型来说，验证准确率达到 82%，结果相当不错。让我们看看在测试集上的准确率。

### 交叉验证

在上一节中，我们构建了一个神经网络。我们已经构建了一个 LSTM 模型，现在让我们应用交叉验证技术并检查模型的结果！

```python
score, acc = model.evaluate(x_test, y_test, batch_size=batch_size)

print('Test score:', score)

print('Test accuracy:', acc)
```

**输出**：

`10000/10000 [==============================] - 272s 27ms/step`

`Test score: 0.6061482572197914`
`Test accuracy: 0.8264`

这里的 score 是测试数据集上的损失。这里的准确率约为 83%。正如我们所见，仅仅一个非常基础的 LSTM 就能给我们带来非常好的结果：

```python
predictions = model.predict_classes(x_test)

from sklearn.metrics import confusion_matrix, classification_report

labels = ['negative', 'positive']

print(classification_report(y_test, predictions))

pd.DataFrame(confusion_matrix(y_test, predictions), index=labels,
columns=labels)
```

**输出**：

```
      precision    recall  f1-score   support

    0       0.84      0.80      0.82      4889
    1       0.82      0.85      0.83      5111

accuracy                                0.83     10000
   macro avg       0.83      0.83      0.83     10000
weighted avg       0.83      0.83      0.83     10000

negative positive
negative 3907  982
positive  754 4357
```

### 结果对比

下表展示了同一数据集上各种模型的结果：

| **模型** | **训练准确率** | **验证准确率** | **测试准确率** |
| ANN + TfIdf | 99.9 | 85.31 | 86.02 |
| ANN + W2V | 99.95 | 80.33 | 80.6 |
| LSTM | 96.17 | 81.53 | 82.64 |

**表 7.2：** 同一数据集上不同模型的结果对比

### 结论

神经网络比大多数机器学习模型给我们带来了更好的结果。神经网络能够利用我们构建的非常基础的模型来提升得分。虽然 ANN 配合 TF-IDF 比其他模型给出了更好的结果，但这是因为其他模型（w2v 和 LSTM）涉及的复杂性，它们需要更好的超参数调优才能给出更好的结果。在下一章中，我们将探讨使用 NLP 技术构建推荐系统。

### 问题

1. **随着数据量的增加，深度学习模型无法很好地执行。**
   1. 错误
   2. 正确

2. **输出层的形状是**
   1. 与输入层相同
   2. 只有一个
   3. 取决于问题

3. **神经网络不断调整权重和偏置以正确预测输出类别，这被称为**
   1. 前馈网络
   2. 反向传播
   3. 欠拟合

4. **哪个不是激活函数？**
   1. ReLU
   2. eLu
   3. Tanh
   4. Adam

5. **神经网络中隐藏层的最优数量是多少？**
   1. 2
   2. 5
   3. 取决于问题

### 答案

1. **a**
2. **c**
3. **b**
4. **d**
5. **c**

# 第 8 章

## 推荐引擎

### 简介

这是另一个描述 NLP 强大功能的例子。推荐系统是 NLP 的高级应用之一，如今整个世界已经迁移到在线销售和服务，它们在在线销售和数字营销中扮演着重要角色。

### 结构

在本章中，我们将讨论以下主题：

* 推荐系统简介
* 推荐系统的应用
* 推荐系统的分类
  * 基于简单规则的
  * 基于内容的
  * 基于协同过滤的
    * 基于用户的过滤
    * 基于物品的过滤
* 提取 TF-IDF 特征
* 计算成对文档相似度
* 构建电影推荐器
* 推荐系统的优势

#### 目标

学习本章后，你应该能够：

* 理解推荐系统的概念
* 了解推荐系统的各种应用
* 对推荐系统的各种类型进行分类
* 从我们的示例数据集中提取 TF-IDF 特征
* 计算成对文档相似度
* 为我们的示例数据集构建推荐系统
* 列出推荐系统的各种优势

推荐系统向最终用户推荐他/她可能喜欢的产品或服务，以便用户无需花费大量时间搜索就能获得喜欢的东西，并通过从海量数据中检索最相关的信息和服务来减少信息过载。推荐系统的关键特征是通过用户在特定网站上的行为或通过类似客户来识别用户/客户的兴趣，并向他们提供更多个性化的建议，从而在供应商和客户之间建立良好的关系纽带：

![](img/Figure-8.1.jpg)

**图 8.1：** 显示热门在线网站推荐内容的屏幕

例如，让我们考虑一个在线购物网站；假设一位客户订购了一部手机，当他准备购买手机时。他们的推荐系统会向客户推荐相关产品，如耳机、移动电源、屏幕保护膜、手机壳等，这减少了客户搜索这些产品的时间，同时也增加了该在线商店的销售额，并使他们能够为客户提供更个性化的服务。

因此，毫无疑问，推荐系统增加了卖家的收入，因为它增加了每笔订单的商品数量。推荐可能基于物品，也可能参考购买过该特定产品的类似客户；不过，我们将在本章中详细讨论这一点。

### 应用

推荐系统几乎用于所有在线服务。其中一些解释如下：

* **在线购物**：几乎所有在线购物网站都在使用推荐系统，以便为业务维护良好的客户关系管理链。他们了解客户行为，并向客户推荐他们感兴趣的类似产品，说服他们购买额外需要的商品，从而增加卖家的利润。
* **在线学习**：在提供在线课程的网站上，它用于根据学生的专业或兴趣向他们推荐类似的课程，减少搜索相关课程的大量时间。
* **社交媒体**：在社交媒体中，我们可能会根据大学、办公室或共同好友获得好友推荐，这有助于更快地与人建立联系，尤其是当有多个同名个人资料时。


 
 *   **在线娱乐**：在线电影和音乐应用通过推荐功能吸引用户使用其应用，从而节省大量搜索电影/音乐的时间，这些推荐很可能符合用户的喜好。推荐可能基于不同的因素，如类型、导演、作曲家、歌手等，使用户能够欣赏属于同一类型的其他电影。

*   **解决方案推荐**：对于某些电子 gadgets，公司正在使用推荐系统为其产品推荐故障排除方法，以便客户能够快速自行解决问题。

除了上述应用之外，推荐系统在电子政务、在线游戏、客户支持服务、银行等领域也发挥着显著作用。

### 推荐系统的分类

推荐系统主要有以下三种分类：

*   基于简单规则的

*   基于内容的

*   基于协同的

这些方法将在以下章节中深入解释。

### 基于简单规则的推荐器

通常，它基于特定的全局指标和阈值，如电影受欢迎程度、全球评分等。无论用户是谁，系统都会根据高于阈值的评分或受欢迎程度来推荐电影。例如，在电影推荐系统中，用户会被推荐新上映或评分最高的电影，而不考虑他的兴趣。这是因为这些电影可能高于系统设定的评分阈值。

### 关于数据集

该数据集包含电影详情，其中：

*   `index`：这是分配给每条评论的索引编号。
*   `title`：包含电影的标题。
*   `vote average`：这是电影获得的平均星级，满分为 10 分。
*   `vote count`：这是电影的总投票数。
*   `popularity`：描述电影的受欢迎程度。
*   共有 4800 行

### 安装和加载必要的库

安装基本和必要的库。有多种导入方法，在第 1 章：基本文本预处理技术中有详细讨论（如有需要请查阅）。

```
import pandas as pd
import numpy as np
```

### 导入数据集

这里，我们将使用电影详情数据集来构建我们的推荐系统：

```
Dataset=pd.read_csv('movies_data.csv')
```

### 构建基于简单规则的推荐系统

让我们首先从给定的电影列表中计算平均电影评分：

```
Avg = dataset['vote_average'].mean()
print(Avg)
```

**输出**：

```
6.092171559442011
```

现在，让我们对投票数设置一个阈值进行过滤，以便只保留投票数最高的前 10%的电影：

```
### 计算提供推荐所需的最少投票数
threshold = dataset['vote_count'].quantile(0.90)
print(threshold)
### 根据阈值过滤记录
qualified_movies = dataset.copy().loc[dataset['vote_count'] >= threshold]
qualified_movies.shape
```

**输出**：

```
1838.4000000000015
(481, 5)
```

这里，`quantile(0.90)`类似于我们在箱线图中看到的，它只允许总投票数的 90%以上参与计算，这意味着投票数大于或等于 1838.4 的电影将被用于推荐；发现共有 481 部电影高于阈值，但我们需要只推荐前 10 部电影。因此，让我们进一步简化以产生更好的推荐。

### 加权评分计算

计算每个文档/电影（在本例中）的权重。这个权重列将使用数据中存在的其他列进行操作。

```
### 计算每部电影加权评分的函数
def weighted_rating(x, m=threshold, C=C):
    a = x['vote_count']
    b = x['vote_average']
    # 基于 IMDB 公式的计算
    return (a/(a+m) * b) + (m/(m+a) * C)
```

这里，对于每条过滤后的记录，我们将使用一个公式计算一些加权评分，该公式被一个著名的电影评分博客所采用。

### 将计算应用于过滤后的记录

让我们定义一个名为"Score"的新列，并使用先前创建的函数计算其权重。

```
### 定义一个新特征'score'，并用
### weighted_rating()计算其值
qualified_movies['score'] = qualified_movies.apply(weighted_rating,
axis=1)
```

现在，让我们根据加权平均值对电影进行排序，并只取前 10 部电影：

```
#基于上述计算的评分对电影进行排序
qualified_movies = qualified_movies.sort_values('score', ascending=False)
#打印前 10 部电影
qualified_movies[['title', 'vote_count', 'vote_average', 'score']].
head(10)
```

**输出**：

![](img/Figure-8.2.jpg)

**图 8.2：** 显示评分最高的前 10 部电影的标题及其投票数、平均投票和评分（基于加权评分）的数据框

因此，这前 10 部电影是根据阈值和加权计算定期计算出来的，这些电影根据评分推荐给所有用户。

这就是许多在线电影应用如何不考虑用户而进行推荐的方式，这是基于一些全局指标如受欢迎程度或评分。

### 基于内容的

为了为每个用户提供个性化推荐，我们可以采用基于内容的方法。顾名思义，这里系统将根据内容提供推荐。这里使用产品的内容元数据来生成推荐：

![](img/Figure-8.3.jpg)

**图 8.3：** 基于内容过滤的流程（推荐系统）

这里，系统将监控用户的行为并根据该元数据提供推荐。例如，让我们考虑一个像 Netflix 或 Amazon prime 这样的在线电影应用。现在，让我们假设一个 20 岁的用户正在搜索像`Avengers`这样的电影。在这种情况下，系统认为该用户更感兴趣并喜欢超级英雄导向的电影。因此，系统推荐基于类似解读的相似电影。所以该用户可能会收到`Iron man`、`Captain America`、`Thor`、`Black Panther`等推荐。

让我们考虑同样的场景，但这次是一个 10 岁的孩子在搜索 Minion，所以他可能会被推荐观看`Toy story`、`Finding Nemo`、`The Lion King`等。你可能会有疑问，当一个 10 岁的孩子搜索`Avengers`时会发生什么，答案是他/她也会得到与 20 岁用户相同的推荐。

所以在这里，无论年龄如何，用户只会根据电影的描述获得推荐。有时，他们可能会跟踪用户历史，在这种情况下可以获得更相关的推荐。

让我们使用 NLP 来实现同样的功能。

### 使用文档相似度

这里，我们将基于描述中的相似度进行推荐，即系统推荐具有相似描述的电影，描述越相似，推荐度越高。

相似度通过余弦相似度来识别。这里，你将构建自己的推荐系统。我们将使用以下流程：

*   文本预处理
*   特征工程
*   文档相似度计算
*   查找最相似的电影
*   构建电影推荐函数

### 关于数据集

该数据集包含电影详情，其中：

*   `index`：这是分配给每条评论的索引编号。
*   `title`：包含电影的标题。
*   `tagline`：为特定电影提供一些简短的标语。
*   `overview`：这是电影的概述。


 
 *   **popularity**：描述电影的受欢迎程度。

*   共有 4800 行

### 安装并加载必要的库

要使用 TF-IDF 向量和余弦相似度，我们需要先从标准库中导入它们。由于我们处理的是语言（文本），因此还需要其他包，如下所列。

```
!pip install textsearch
```

```
!pip install contractions nltk.download('punkt')
```

```
nltk.download('stopwords')
```

```
import nltk
```

```
import pandas as pd
```

```
import re
```

```
import numpy as np
```

```
import contractions
```

```
import nltk
```

```
from sklearn.metrics.pairwise import cosine_similarity
```

```
from sklearn.feature_extraction.text import TfidfVectorizer
```

这里，`sklearn` 中的 `cosine_similarity` 用于识别文档之间的相似性。`TfidfVectorizer` 用于计算文档中每个词的权重。

**余弦相似度**：用于计算一个数值分数，表示两个文本文档之间的相似性。它与大小无关，计算距离相对简单且快速。数学上定义如下：

![](img/Figure-8.4.jpg)

**图 8.4：** 余弦相似度公式

### 导入数据集

这里，我们使用电影详情数据集来构建推荐系统：

```
df = pd.read_csv('movies_data.csv')
```

### 一些预处理

现在，让我们执行一些本书前几章中介绍的基本预处理：

```
df.tagline.fillna('', inplace=True)
```

```
df['description'] = df['tagline'].map(str) + ' ' + df['overview']
```

```
df.dropna(inplace=True)
```

```
df = df.sort_values(by=['popularity'], ascending=False)
```

```
df.head()
```

**输出**：我们将尝试创建一个新列 `description`，它简单地结合了我们的 `tagline` 和 `overview` 列：

![](img/Figure-8.5.jpg)

**图 8.5：** 对数据执行一些基本预处理后查看前几条记录

这里，我们将每条记录的 `tagline` 和 `overview` 列合并，放入一个名为 `description` 的新列中，并根据受欢迎程度对数据集进行排序。

我们将定义一个函数来执行以下操作：

*   将文本转换为小写并移除特殊字符/空白字符

*   移除停用词

*   展开缩略形式

处理语言文本时，我们需要从 nltk 语料库中加载英语停用词词典。此外，我们需要对文本进行一些预处理：

```
stop_words = nltk.corpus.stopwords.words('english')
```

```
def normalize_document(doc):
```

```
### 转为小写并移除特殊字符\空白字符
```

```
doc = re.sub(r'[^a-zA-Z0-9\s]', '', doc, re.I|re.A)
```

```
doc = doc.lower()
```

```
doc = doc.strip()
```

```
doc = contractions.fix(doc)
```

```
### 对文档进行分词
```

```
tokens = nltk.word_tokenize(doc)
```

```
### 从文档中过滤停用词
```

```
filtered_tokens = [token for token in tokens if token not in
```

```
stop_words]
```

```
### 从过滤后的词元重新创建文档
```

```
doc = ' '.join(filtered_tokens)
```

```
return doc
```

```
### 将预处理函数应用于 description 字段
```

```
norm_corpus = normalize_corpus(list(df['description']))
```

### 提取 TF-IDF 特征

现在，让我们计算预处理数据中每个词的权重，以检查每个词在特定文档中出现的频率。注意，这里的文档指的是 description 字段的单条记录。以下是提取 TF-IDF 特征的函数：

```
def tf_idf_extaction(text):
```

```
tf = TfidfVectorizer(ngram_range=(1, 2), min_df=2)
```

```
tfidf_matrix = tf.fit_transform(text)
```

```
return tfidf_matrix
```

### 计算成对文档相似度

以下函数允许我们对使用预处理数据获得的 `tf_idf` 矩阵执行余弦相似度计算：

```
def cosine_similarity(tfidf_matrix):
```

```
doc_similarity= cosine_similarity(tfidf_matrix)
```

```
doc_sim_df = pd.DataFrame(doc_similarity)
```

```
return doc_sim_df
```

### 构建电影推荐器

现在，让我们编写一个函数，使用 TF-IDF 矩阵和余弦相似度来执行推荐。

以下函数将在给定电影标题和执行 `cosine_similarity()` 函数后获得的文档相似度时，提供前 5 个推荐：

```
def movie_recommender(movie_title,doc_similarity):
```

```
### 查找电影 id
```

```
movie_index = np.where(movies_list == movie_title)[0][0]
```

```
### 获取电影相似度
```

```
movie_similarities = doc_similarity.iloc[movie_index].values
```

```
### 获取前 5 个相似电影 ID
```

```
similar_movie_indices = np.argsort(-movie_similarities)[1:6]
```

```
### 获取前 5 部电影
```

```
similar_movies = movies_list[similar_movie_indices]
```

```
### 返回前 5 部电影
```

```
return similar_movies
```

现在，让我们将 TF-IDF 特征提取函数和余弦相似度应用于预处理数据：

```
tfidf_matrix = tf_idf_extaction(norm_corpus)
```

```
doc_sim_df = cosine_similarity(tfidf_matrix)
```

```
doc_sim_df.head()
```

每部电影与其余所有电影（一般意义上的文档）的关联分数度量。这让我们对整个数据（语料库）有一个整体的理解

![](img/Figure-8.6.jpg)

**图 8.6：** 查找记录中每部电影之间的相似度，仅显示前 5 条记录

现在，使用为数据集中每条记录创建的文档相似度数值，将计算文档之间的距离。

现在，让我们应用并检查推荐系统，输入一个电影标题，然后获取文档相似度数据框。因此，当给定一个电影标题时，将计算给定电影描述与描述中所有其他记录之间的距离，并推荐最接近的 5 条记录的电影标题。

让我们用一个例子来验证：

```
movie_recommender('Jurassic World',doc_sim_df)
```

**输出**：

```
array(['Jurassic Park', 'Jurassic Park III', 'The Lost World: Jurassic
```

```
Park', "National Lampoon's Vacation 'Vacation'], dtype=object)
```

在前面的例子中，推荐系统计算从记录 `Jurassic World` 出发的距离，并取最接近的 5 个电影标题。结果发现它们可能具有相似的电影描述（这 6 部电影的描述字段可能包含共同词汇），并且发现它们大多与 `Jurassic World` 相似。

让我们再用另一个例子尝试：

```
movie_recommender('Harry Potter and the Chamber of Secrets',doc_sim_df)
```

**输出**：

```
array(['Harry Potter and the Goblet of Fire', 'Harry Potter and the Prisoner of Azkaban', 'Harry Potter and the Order of the Phoenix', 'Harry Potter and the Half-Blood Prince',
```

```
"Harry Potter and the Philosopher's Stone"], dtype=object)
```

这里，我们可以看到结果与我们的输入非常接近。所有 5 个推荐都是 `Harry Potter` 的不同章节。因此，基于文档相似度的方法并不总是给出精细的结果，因为它基于相似性进行推荐，即使电影相似，但如果描述不同，它们也不会将该电影提供给推荐。

### 使用词嵌入

在前面的例子中，我们使用文档相似度来生成推荐。现在，让我们尝试使用词嵌入技术来做同样的事情。这里，我们将使用 FastText 模型并在我们的语料库上进行训练。

### FastText

FastText 模型由 Facebook 于 2016 年发布，作为对基础 Word2Vec 模型的扩展和改进。FastText 是一个用于学习词表示并执行稳健、快速且准确的文本分类的框架。Word2Vec 模型通常忽略每个词的形态结构，将词视为单一实体。


 
 FastText 模型将每个词视为字符 n-gram 的集合。例如，让我们以单词 `where` 为例。我们将在词的开头和结尾添加特殊边界符号 `<` 和 `>`。这使我们能够区分前缀、后缀与其他字符序列。以单词 where 和 `n=3`（三元组）为例，它将由以下字符 n-gram 表示：`<wh`、`whe`、`her`、`ere`、`re>`，而特殊序列 `<where>` 表示整个词。注意，与单词 `<her>` 对应的序列不同于单词 where 中的三元组 her。

让我们利用 `genism` 来构建我们的嵌入：

```
from gensim.models import FastText

tokenized_docs = [doc.split() for doc in norm_corpus]

ft_model = FastText(tokenized_docs, size=300, window=30,
min_count=2,workers=4, sg=1, iter=50)
```

这里，`min_count` 参数决定了纳入考虑的词的最低频率。在本例中，它将选取在文档中至少重复两次的词；workers 参数指定训练模型时使用的线程数，iter 表示要执行的迭代次数。

### 生成文档级嵌入

词嵌入模型为每个词提供嵌入，为了在我们的模型中使用它们，我们需要将其展平或使用序列模型。一种更简单的方法是对文档中所有词的词嵌入取平均，生成固定长度的文档级嵌入。

以下函数用于为每个词生成向量，并生成固定长度的文档数组：

```
ft_model = FastText(tokenized_docs, size=300, window=30,
min_count=2,workers=4, sg=1, iter=50)

def averaged_word2vec_vectorizer(corpus, model, num_features):
    vocabulary = set(model.wv.index2word)
    def average_word_vectors(words, model, vocabulary, num_features):
        feature_vector = np.zeros((num_features,), dtype="float64")
        nwords = 0.
        for word in words:
            if word in vocabulary:
                nwords = nwords + 1
                feature_vector = np.add(feature_vector, model.wv[word])
        if nwords:
            feature_vector = np.divide(feature_vector, nwords)
        return feature_vector
    features = [average_word_vectors(tokenized_sentence, model,
    vocabulary, num_features) for tokenized_sentence in corpus]
    return np.array(features)
```

将上述函数应用于同一电影数据集：

```
doc_vecs_ft = averaged_word2vec_vectorizer(tokenized_docs, ft_model, 300)
doc_vecs_ft
```

![](img/Figure-8.7.jpg)

**图 8.7：** 为同一数据集创建词嵌入并打印（n 维数组）

现在，生成与之前相同的余弦相似度，但这次使用获得的 FastText 向量：

```
#cosine similarity
doc_sim = cosine_similarity(doc_vecs_ft)
doc_sim_fasttext_df = pd.DataFrame(doc_sim)
doc_sim_fasttext_df.head()
```

**输出**：

![](img/Figure-8.8.jpg)

**图 8.8：** 同一数据集的余弦相似度，仅显示前 5 条记录

应用该函数：

```
movie_recommender('Iron Man', doc_sim_fasttext_df)
```

**输出**：

```
array (['Iron Man 2','Avengers: Age of Ultron','Steel','Batman Begin s 'Iron Man 3'], dtype=object)
```

研究发现，fasttext 方法比文档相似度方法具有更高的效率。

### 基于协同过滤的方法

在这种方法中，推荐是基于相似用户或相似物品的行为来进行的，不需要元数据来生成推荐。这里，用户/物品被划分为不同类别，推荐是基于类别进行的：

![](img/Figure-8.9.jpg)

**图 8.9：** 协同过滤的流程（来源：heartbeat.fritz.ai）

协同方法可以进一步分为 2 种类型，将在以下章节中解释。

#### 基于用户的

在这种模型中，模型向用户推荐物品是基于相似用户的兴趣：

![](img/Figure-8.10.jpg)

**图 8.10：** 基于用户的推荐系统示例

例如，让我们假设一个 20 岁的用户 A。该用户从在线食品配送应用下单，通过分析相似用户的行为。与用户 A 有相似食品兴趣的用户 B 可能会得到与用户 B 之前点过的相同的推荐。因此，这里的系统推荐是基于相似用户的行为。

#### 基于物品的

这里，系统推荐与用户感兴趣的物品相似的物品。也就是说，大多数人可能会同时购买这两种物品：

![](img/Figure-8.11.jpg)

**图 8.11：** 基于物品的推荐系统示例（来源：Medium）

例如，让我们考虑用户 1、用户 2 和用户 3。用户 1 购买了橙子、苹果和香蕉。用户 2 购买了橙子和苹果。因此，当我们看到橙子被两个用户都喜欢，苹果也被两个用户都喜欢，但香蕉只有用户 1 喜欢。

因此，当新用户 3 购买了苹果时，系统向他/她推荐购买橙子，因为橙子的喜好度更高。因此，推荐是基于相似物品以及人们过去对它的评分来进行的。

下图展示了两种分类之间更好的理解：

![](img/Figure-8.12.jpg)

**图 8.12：** 基于用户和基于物品的推荐系统比较（来源：Medium）

让我们构建一个基于物品的协同推荐系统。

### 关于数据集

这里，我们将使用 2 个数据集：一个包含电影标题，另一个包含来自第一个数据集的相应电影的评分。

- `index`：这是给每条评论的索引编号。
- `title`：包含电影的标题。
- `item_id`：为数据集 2 中的每部电影提供唯一 ID。
- `item_id`：为每部电影提供唯一 ID。
- `user_id`：这是对特定电影进行评分的用户。
- `rating`：这是每部电影的评分。

### 安装和加载必要的库

基本的库包已安装。有多种安装方式，在 *第 1 章，基本文本预处理技术* 中有详细讨论。

```
import pandas as pd
import numpy as np
```

### 导入数据集

下一步是使用 `read_csv` 读取数据。之后，我们将立即查看数据的前几行。

```
dataset = pd.read_csv('file.tsv', sep='\t')
movie_titles = pd.read_csv('Movie_Id_Titles.csv')
dataset.head()
movie_titles.head()
```

查看第一步读取的第一个数据集（相应电影的评分）的前 5 行：

![](img/Figure-8.13.jpg)

**图 8.13：** 导入数据集并查看其头部

查看第一步读取的第二个数据集（电影标题）的前 5 行：

![](img/Figure-8.14.jpg)

**图 8.14：** 导入 "movie_titles" 并查看其头部

现在，让我们根据各自的 `item_id` 将这两个数据集合并在一起：

```
merged = pd.merge(df, movie_titles, on='item_id')
merged.head()
```

**输出**：

![](img/Figure-8.15.jpg)

**图 8.15：** 基于 "item_id" 合并前两个数据框

现在，让我们计算每部电影的评分数量和平均评分：

```
ratings = pd.DataFrame(merged.groupby('title')['rating'].mean())
ratings['num of ratings'] = pd.DataFrame(merged.groupby('title')
['rating'].count())
ratings.head()
```

**输出**：

![](img/Figure-8.16.jpg)

**图 8.16：** 计算每部电影的评分数量和平均评分

让我们使用透视表来了解不同用户如何对不同的电影进行评分：

```
movie_matix = merged.pivot_table(index ='user_id', columns ='title',
values ='rating')
movie_matrix.head()
```

**输出**：

![](img/Figure-8.17.jpg)

**图 8.17：** 从之前的数据框形成透视表


 
让我们找出用户感兴趣的电影的相关性；例如，假设它是星球大战：

```
user_movie_ratings = movie_matrix['Star Wars (1977)']
```

```
similar_movies = moviemat.corrwith(user_movie_ratings)
```

```
corr_of_movie = pd.DataFrame(similar_movies, columns =['Correlation']) corr_of_movie.dropna(inplace = True)
```

因此，这里计算了所有其他电影相对于电影`Star Wars (1977)`的相关性；相关性越高的电影将被高度推荐。

现在，是时候测试我们的模型了：

```
corr_of_movie.sort_values('Correlation', ascending = False).head(10)
```

```
corr_of_movie = corr_of_movie.join(ratings['num of ratings'])
```

```
corr_of_movie.head()
```

```
corr_of_movie[corr_of_movie['num of ratings']>100].
```

```
sort_values('Correlation', ascending = False).head()
```

在上述代码中，筛选出评分数量大于 100 的电影，以确保有大量的人喜欢该电影。至少有 100 多人对该电影进行了评分，并根据相关性对记录进行排序，向用户推荐排名前 10 的电影。

**输出**：

![](img/Figure-8.18.jpg)

**图 8.18：** 将评分最高的电影和为该电影评分的人数一起放入数据框中

因此，使用基于协同过滤的方法，我们可以为用户创建更加个性化的推荐。

### 推荐系统的优势

使用推荐系统有诸多优势，具体如下：

*   在在线购物中，推荐通过个性化推荐增加了每笔订单的商品数量。
*   吸引用户与应用程序互动；他们无需反复搜索就能找到自己感兴趣的物品。
*   通过提供相关内容吸引用户。
*   通过提供相关内容，减少了在海量数据中搜索内容带来的巨大数据负载，并缩短了用户搜索相关内容的时间。
*   它为企业建立良好的客户关系管理铺平了道路，将顾客转化为客户。
*   在产品解决方案的情况下，客户可以自己通过推荐的解决方案排除故障，无需支持人员的介入。
*   它减少了需要人工干预或人工干预较少的工作。

### 结论

在本章中，我们了解了什么是推荐系统及其应用。我们看到了如今大多数在线购物、社交媒体等如何广泛使用推荐系统。我们还简要了解了如何使用 TF-IDF 等方法找到不同文档之间的相似性及其缺点。我们将这些知识扩展到一个实际数据集，并找到了两个数据集之间的相似性。我们还学习了基于协同过滤的方法。在接下来的章节中，我们将尝试理解什么是机器翻译以及它是如何工作的。就像我们在所有其他章节中做的那样，我们将借助一个实际的示例数据集来扩展我们的研究。

### 问题

1.  **推荐系统是一个**
    1.  机器学习算法
    2.  深度学习算法
    3.  信息过滤

2.  **以下哪项不是推荐系统的例子？**
    1.  电子学习
    2.  社交媒体
    3.  预测

3.  **基于规则的推荐系统基于**
    1.  大于或小于特定阈值的值
    2.  比较使用同一组产品的不同用户

4.  **TF-IDF 的主要缺点是**
    1.  找到两个文档之间的相似性
    2.  捕捉文本语义中的位置信息

5.  **FastText 是由谁在何时提出的？**
    1.  Google 于 2016 年
    2.  Facebook 于 2015 年
    3.  Google 于 2014 年
    4.  Facebook 于 2016 年

### 答案

1.  **c**
2.  **c**
3.  **a**
4.  **b**
5.  **d**

# 第 9 章

## 机器翻译

### 引言

全世界大约有 6,500 种语言被人们使用。从进化时期起，人类就使用不同的方式来交流、表达情感、想法、观点等。因此，语言已经融入我们的日常生活。

在这种多样性中，我们不可能每个人都掌握多种语言，这可能导致沟通/理解的缺乏；这可以通过人工智能的力量来解决。机器翻译提供了一种显著且更准确的从一种语言到另一种语言的翻译，从而简化了问题，将人们和想法团结在一起。

机器翻译旨在将文本从一种语言转换为另一种语言，而不改变其含义。在这里，一种语言的字符序列被输入到模型中，神经网络将它们转换为目标语言。例如：Google 翻译、微软翻译等。

一个简单的例子是将一种语言的单词转换为另一种语言。这里将一个法语单词转换为英语。

![](img/Figure-9.1.jpg)

**图 9.1：** 同一单词在两种不同语言中的含义

### 结构

在本章中，我们将讨论以下主题：

*   机器翻译简介
*   机器翻译的应用
*   机器翻译器的类型
*   现成的翻译库
*   序列到序列建模
*   使用 LSTM 构建模型

#### 目标

学习本章后，你应该能够：

*   理解机器翻译的概念
*   了解机器翻译的各种应用
*   使用一些现成的库实现机器翻译
*   理解序列到序列建模
*   构建一个使用 LSTM 进行翻译的模型（因为我们在本章中使用了 LSTM）

### 应用

`机器翻译`（`MT`）在我们的日常生活中有着广泛的应用，具体如下：

*   **教育**：机器翻译已经取代了传统的词典书籍来查阅单词的含义。它节省了大量搜索时间，学生可以在几秒钟内获得含义。
*   **医疗保健**：机器翻译为医生和患者之间的沟通铺平了道路，扩展了治疗的边界。
*   **软件行业**：一些 IT 公司或专业人员需要处理多语言数据。在这种情况下，机器翻译使他们能够轻松翻译大量数据。
*   **电子商务**：卖家可以通过在营销中使用机器翻译将业务扩展到不同的国家。
*   **旅行**：在前往没有英语的地方旅行时，机器翻译允许我们点击并翻译路牌、告示、导航等，提供便捷的旅行体验。
*   **文学**：机器翻译使作者能够在短时间内将书籍从一种语言翻译成另一种语言，而手动翻译则需要很多天或几个月。
*   **商业中心**：他们将机器翻译作为客户支持的一部分，为所有客户提供服务，无论他们的语言如何；他们还利用机器翻译来提高生产力。
*   **电子政务**：在像印度这样的多语言国家，机器翻译在提高政府服务和计划的认知度以及为所有公民提供顺畅高效的服务方面发挥着重要作用。

### MT 的类型

机器翻译器被广泛分为 4 种类型，具体如下：


 
 *   **基于规则的翻译器（`RBT`）**：它们内置了每对语言的语言学规则或词典；该模型需要大量的规则。它们使用一套语法规则将文本从源语言转换到目标语言。这种机器翻译允许用户加入自己的词典以提高翻译效率。翻译质量较好，因为它们了解语法规则。另一方面，`RBT`无法处理边缘情况，这会影响整体质量。我们无法理解并手动将例外/边缘情况添加到我们自己的词典中。

*   **基于统计的翻译器（`SBT`）**：与基于规则的翻译器不同，它们不懂语法；它通过不同语言对的一组算法运作，并以最合适的匹配进行翻译。

与基于规则的翻译器相比，它们更快且成本更低，因为我们不需要任何复杂的词典，但翻译质量远低于基于规则的翻译器：

| `RBT` | `SBT` |
| 使用模式和语言学规则。这些规则因语言而异。 | 基于统计的翻译器从文本中归纳语言学规则。因此，只有当文本质量良好时，我们的模型才会良好。 |
| 执行准确的翻译，因为它借助词典 | 翻译准确性较低，因为它们基于最佳匹配进行翻译 |
| 它们跟踪语法 | 它们不涉及语法 |
| 利用列表和同义词词典。 | 使用统计学来归纳同义词词典，并发现相似的词具有相似的语境。 |
| 使用预定义术语来确定文本并分类为正面或负面。 | 使用机器学习，在此基础上进行一些特征工程以获得权重 |
| 能够很好地执行领域外翻译。 | 在领域外翻译中表现不佳。 |

**表 9.1：** 基于规则的翻译器与基于统计的翻译器之比较

上表比较了基于规则的翻译器和基于统计的翻译器。

*   **混合式**：这是基于规则和基于统计两者的结合。它以两种方式工作；要么首先由`RBT`进行翻译，然后`SBT`用最佳匹配进行交叉验证，要么`SBT`首先找到最佳匹配模式，然后`RBT`用其词典进行验证。

*   **基于神经网络的翻译器**：`NBT`使用深度学习神经网络来训练模型以产生更好的翻译文本；它们消耗大量电力，因此会在 CPU 的图形单元上运行。

谷歌翻译器使用`NBT`来翻译文本。让我们看看谷歌翻译器是如何工作的。它首先作为`SBT`执行，并经历以下任一过程：

*   **直接翻译**：当源语言或目标语言是英语，或需要翻译大量数据时使用。它直接从源语言翻译到目标语言

*   **枢轴翻译**：当通过英语从一种语言翻译到另一种语言且数据量较小时使用。

当前的谷歌翻译器与英语之间的翻译准确，但在处理较不熟悉的语言和生僻词时存在困难。然而，在`NBT`中，翻译的准确性得到了相当大的提高。

### 现成可用的库

机器翻译与两个主要方面相关。它们是语言检测和翻译。为此，有一些现成可用的库可以立即用于翻译文本。

一些常用的语言检测库有`TextBlob`、`Fasttext`、`LangDetect`等。

### TextBlob

它由谷歌翻译器提供支持；它们提供非常准确的文本检测和翻译。让我们用一些外语样本来检查一下：

```
from textblob import TextBlob

b = TextBlob(![](img/regional-1.jpg))

print(b.detect_language())

print(b.translate(to='en'))
```

**输出**：

```
ko
```

```
Have a nice day
```

因此，它准确地检测出韩语并提供非常准确的翻译。由于它由谷歌翻译器提供支持，它能够翻译大多数常见的熟悉语言。让我们尝试将上述相同文本翻译成印地语：

```
b = TextBlob(![](img/regional-1.jpg))

print(b.detect_language())

print(b.translate(to='hi'))
```

**输出**：

```
ko
```

```
आपका दिन शुभ हो
```

再次，我们通过 text blob 获得了准确的翻译。让我们看看它如何处理混合文本：

```
b = TextBlob(![](img/regional-1.jpg)- - by author so that he can explain the concept to the user')

print(b.detect_language()) print(b.translate(to='en'))
```

**输出**：

```
ko
```

```
Have a nice day--by author so that he can explain the concept to the user
```

因此，从这一点我们可以说它们正确检测出外语并根据用户指定的特定语言进行翻译。

但翻译存在一定的局限性。上述免费翻译 text blob 将对每次翻译向您收费。

### LangDetect

`LangDetect`仅用于检测语言，与 text blob 不同，您不能使用`langdetect`翻译文本。`langdetect`仅提供不错的语言检测：

```
from langdetect import detect

language = detect(![](img/regional-1.jpg)) language
```

**输出**：

```
'ko'
```

`LangDetect`目前支持 55 种语言，它是开源的。我们可以尽情使用，无需任何计费费用。

让我们看看它如何检测混合文本。

```
language = detect("![](img/p278.jpg) by author -so that he can explain this about readers") language
```

**输出**：

```
'en'
```

结果发现它们仅检测混合文本中的主要语言。为了克服这个问题，我们可以使用`Fasttext`进行翻译。

### Fasttext

为了克服混合文本检测问题，`fasttext`提供基于文本中语言使用比例的多种语言检测。它识别 176 种语言。它由 Facebook 开发，且免费：

```
!pip install fasttext import fasttext

model = fasttext.load_model('lid.176.ftz')

print(model.predict('![](img/p278.jpg) by author -so that he can explain this to the readers', k=2)) # top 2 language
```

**输出**：

```
((' label ta', ' label en'), array([0.96765792, 0.02626797]))
```

在这里，您可以看到它们检测出了泰米尔语，占 96%，英语占 2%；这种语言比例基于特定语言的词语意义和用法。

`lid.176.ftz`是压缩后的模型，大小约为 917 kb，这些模型使用 UTF-8 编码数据进行训练，因此需要 UTF-8 数据作为输入以处理文本。

`k`参数用于指定要显示的语言数量，基于它们在给定文本中的使用频率：

```
print(model.predict(![](img/regional-2.jpg)))

- by author -so that he can explain this to the readers', k=3))
```

**输出：**

```
((' label ta', ' label en', ' label hi'), array([0.9154889, 0.06153797, 0.01221824]))
```

即使文本是 4 种语言的组合，`fastText`也根据使用频率列出了前 3 种语言。

`fastText`需要无 HTML 标签的数据以便检测文本：

| **方法** | **缺陷** | **计费** | **评估** |
| TextBlob | 无法检测混合文本中的多种语言。与其他方法相比计费成本高昂。 | 似乎 Text blob 使用谷歌翻译器进行检测和翻译文本。检测服务每百万字符收费$20，翻译服务每百万字符收费$20。 | 非常准确的语言翻译。 |


 
 | LangDetect | Lang detect 的缺陷在于，如果尝试在过短或过于模糊的文本上运行它，每次运行可能会得到不同的结果。因此，我们可以将其视为非确定性的。即使它们在处理 HTML 标签时表现良好，结果也并不总是准确的；例如，在混合文本测试时，它们将"Chinese"检测为"German"。不提供翻译功能。 | 免费 | 准确度尚可 |

| Fasttext | 当数据包含某些 HTML 标签时，该模型无法检测。除此之外，它能提供预期的准确结果。但主要缺点是没有翻译给定文本的功能。 | 免费 | 在评估中，我们发现 500 条记录中的准确率可达 99%。 |

**表 9.2：** 不同翻译方法的比较，包括缺点、性能和成本

除了这些预构建的库之外，我们还可以使用 LSTM 神经网络构建自己的机器翻译器，方法如下。

### 序列到序列建模

序列到序列建模接收输入句子，将其转换为单词序列，并将序列中的每个单词翻译成目标语言：

下图以可视化形式展示了一个文本如何从一种语言转换为另一种语言的小例子。

![](img/Figure-9.2.jpg)

**图 9.2：** Seq-2-Seq 模型的框图

它们内置了编码器和解码器来执行上述任务。编码器将输入的单词序列转换为数字。

它们本质上就是堆叠的循环单元，接收输入序列的每个单独单元并收集关于该单元的信息。这些信息被封装到一个向量中，并向前传播，这将成为解码器的输入。

解码器也是一个堆叠的循环网络，它接收作为编码器另一输出的向量；因此，编码器的输出将作为解码器的输入。该解码器在每个单元输出处为加载的向量预测相应的单词，并将这些单词组合起来，以提供目标语言中有意义的短语。

下图以简单的方式展示了使用编码器和解码器组件进行语言翻译的内部工作原理。

![](img/Figure-9.3.jpg)

**图 9.3：** 编码器和解码器的框图

让我们尝试使用 NBT（神经机器翻译）通过序列到序列方法将文本从法语翻译成英语。

### 关于数据集

该数据集包含法语文本及其对应的英语翻译。数据集来源：**[`tatoeba.org/eng`](https://tatoeba.org/eng)**

该数据集中约有 65,000 条记录。

### 安装和加载必要的库

在编写任何代码之前，我们需要导入必要的库：

```
import string

import re

from numpy import array, argmax, random,take

import pandas as pd

from keras.models import Sequential

from keras.layers import Dense, LSTM, Embedding, RepeatVector

from keras.preprocessing.text

import Tokenizer

from keras.callbacks import ModelCheckpoint

from keras.preprocessing.sequence import pad_sequences

from keras.models import load_model

from keras import optimizers import matplotlib.pyplot as plt

%matplotlib inline

pd.set_option('display.max_colwidth', 200)
```

### 导入数据集

在这里，我们使用的是法语到英语的转换数据对。让我们编写一个函数来读取文本文件：

```
### function to read raw text file

def read_text(filename):

### open the file

file = open(filename, mode='rt', encoding='utf-8')

### read all text

text = file.read()

file.close()

return text

data = read_text("fra.txt")

data
```

![](img/Figure-9.4.jpg)

**图 9.4：** 从文件中读取数据及其英语含义

这些数据是文本格式的。让我们将这些数据分成单独的行：

```
### split a text into sentences

def to_lines(text):

sentence = text.strip().split('\n')

sentence = [i.split('\t') for i in sentence]

return sentence

fra_eng = to_lines(data)

fra_eng = array(fra_eng)
```

现在，文本被分割成单独的行，并放置在一个数组中。

### 预处理

让我们进行一些预处理，比如去除标点符号、转换为小写等。

```
### Remove punctuation

fra_eng[:,0] = [s.translate(str.maketrans('', '', string.punctuation))

for s in fra_eng[:,0]]

fra_eng[:,1] = [s.translate(str.maketrans('', '', string.punctuation))

for s in fra_eng[:,1]]

### convert text to lowercase

for i in range(len(fra_eng)):

fra_eng[i,0] = fra_eng[i,0].lower()

fra_eng[i,1] = fra_eng[i,1].lower()
```

让我们将这些文本转换为序列：

```
#text to sequence conversion

### empty lists

eng_l = []

fra_l = []

### populate the lists with sentence lengths

for i in fra_eng[:,0]:

eng_l.append(len(i.split()))

for i in fra_eng[:,1]:

fra_l.append(len(i.split()))

length = pd.DataFrame({'eng':eng_l, 'fra':fra_l})
```

让我们通过直方图看看法语和英语的长度分布情况：

```
length.hist(bins = 30)

plt.show()
```

![](img/Figure-9.5.jpg)

**图 9.5：** 两种语言中使用单词的直方图

从直方图中可以看出，英语文本的最大长度为 8，法语为 10。现在，下一步是将这个序列分词为小组件：

```
plt.show()

### function to build a tokenizer

def tokenization(lines):

tokenizer = Tokenizer()

tokenizer.fit_on_texts(lines)

return tokenizer

### prepare english tokenizer

english_tokenizer = tokenization(fra_eng[:, 0])

english_vocab_size = len(english_tokenizer.word_index) + 1

eng_text_length = 8

print('English Vocabulary Size: %d' % english_vocab_siz

### prepare french tokenizer

french_tokenizer = tokenization(fra_eng[:, 1])

french_vocab_size = len(fra_tokenizer.word_index) + 1

fra_text_length = 10

print('French Vocabulary Size: %d' % french_vocab_size)
```

对分词后的序列进行填充更为重要，以使所有序列长度相等：

```
fra_text_length = 10

print('French Vocabulary Size: %d' % french_vocab_size)

### encode and pad sequences

def encode_sequences(tokenizer, length, lines):

### integer encode sequences

seq = tokenizer.texts_to_sequences(lines)

### pad sequences with 0 values

seq = pad_sequences(seq, maxlen=length, padding='post')

return seq
```

让我们应用训练测试分割，并对训练数据和测试数据应用填充技术，以确保数据的形状保持不变。

```
romsklearn.model_selection import train_test_split

### split data into train and test set

train, test = train_test_split(fra_eng, test_size=0.2, random_state = 12)

### prepare training data

train_X = encode_sequences(french_tokenizer, fra_text_length, train[:, 1])

train_Y = encode_sequences(english_tokenizer, eng_text_length, train[:, 0])

### prepare validation data

test_X = encode_sequences(french_tokenizer, fra_text_length, test[:, 1])

test_Y = encode_sequences(english_tokenizer, eng_text_length, test[:, 0])
```

### 模型构建（使用 LSTM）

让我们构建一个 LSTM 网络来训练我们的模型。`LSTM`（`Long Short-Term Memory`，长短期记忆网络）能够记住过去的历史，并能够根据其学习历史提供准确的翻译：

```
### build NMT model

def define_model(input_vocab,output_vocab, input_timesteps,

output_timesteps,units):

model = Sequential()

model.add(Embedding(input_vocab,units,input_length=input_timesteps,

mask_zero=True))

model.add(LSTM(units))

model.add(RepeatVector(output_timesteps))

model.add(LSTM(units, return_sequences=True))

model.add(Dense(output_vocab, activation='softmax'))

return model
```

在这里，嵌入层被构建为网络的第一层。它们使用 3 个参数创建：


 
 *   `Input_dim = Input vocab`：这是输入文本中词汇表的大小。

*   `Input_length = Input_timesteps`：这是输入序列的长度。

嵌入层（embedding layer）的作用是保留输入序列的上下文，类似于传统的词嵌入。嵌入层需要以整数序列作为输入，使得每个词都由一个唯一的整数表示。

嵌入层使用随机权重进行初始化，并将在训练数据集中学习所有词的嵌入。嵌入层的输出将是一个二维向量，其中输入序列中的每个词都有一个对应的嵌入。

第 2^(nd) 层是一个具有指定单元数量的 LSTM 层；它能够充当编码器。第 3^(rd) 层是 `RepeatVector` 层，用于将输入重复 n 次。在我们的代码中，每个输入被重复指定的 `output_timesteps` 次。例如，如果 `RepeatVector(3)` —— 它将每个输入重复 3 次。因此，该层的输出将是一个三维张量，其 `shape (num_samples, n, features)`。

接着，数据被输入到之前创建的相同单元的 LSTM 层中；这里，将返回序列设置为 true，以便为 LSTM 单元的每个步骤提供输出。这些 LSTM 单元将充当解码器，其中每个 LSTM 单元的输出被作为输入传递给前一个单元。

最后，是一个全连接层（dense layer），它通过每个输出词汇量数量的神经元产生一个一维向量输出，并使用 Softmax 激活函数，以便在 avilable 目标上提供概率分布。

现在，让我们将参数传递给我们的模型：

```
### model compilation

model = define_model(french_vocab_size, english_vocab_size,

fra_text_length, eng_text_length, 512)

rms = optimizers.RMSprop(lr=0.001)

model.compile(optimizer=rms, loss='sparse_categorical_crossentropy')
```

这里，我们将使用 RMSprop 优化器，因为在处理 RNN 网络时，它是最佳选择。

稀疏分类交叉熵（Sparse categorical cross entropy）被用作损失函数，因为我们可以直接使用目标，而无需进行独热编码（one hot encoding）；如果对这种巨大的词汇量进行这样的编码，将会消耗大量的系统内存。

现在，是时候训练我们的模型了：

```
filename = 'model.h1.24_jan_19'

checkpoint = ModelCheckpoint(filename, monitor='val_loss', verbose=1,

save_best_only=True, mode='min')

### train model

history = model.fit(trainX, trainY.reshape(trainY.shape[0],

trainY.shape[1],1),

epochs=30, batch_size=512, validation_split = 0.2, callbacks=[checkpoint], verbose=1)
```

这里，我们将使用 `ModelCheckpoint()` 函数来保存验证损失较低的模型。这里，我们将使用 512 的批次大小，训练 30 个轮次（epoch），20% 作为验证集分割，即 80% 用于训练数据，20% 用于验证。

**输出**：

![](img/Figure-9.6.jpg)

**图 9.6：** 显示 LSTM 神经网络每个轮次的准确率、val_loss 的进度条

现在，让我们看看我们的模型如何预测测试数据。首先，我们将加载保存的模型，并找到文本数据的预测结果：

```
#conv sequence back to words

model = load_model('model.h1.24_jan_19')

predicted = model.predict_classes(testX.reshape(

(testX.shape[0],testX.shape[1])))
```

现在，让我们将序列转换回词语，预测输出是整数形式，因此有必要将它们转换回词语：

```
#conv sequence back to words def get_words(n, tokenizer):

for word, index in tokenizer.word_index.items():

if (index == n):

return word

return None
```

将预测结果转换为目标文本（英语）：

```
predicted_text = []

for i in predicted:

dummy = []

for j in range(len(i)):

t = get_words(i[j], english_tokenizer)

if j > 0:

if (t == get_words(i[j-1], english_tokenizer)) or (t == None):

dummy.append('')

else:

dummy.append(t)

else:

if(t == None):

dummy.append('')

else:

dummy.append(t)

predicted_text.append(' '.join(dummy))
```

现在，让我们看看我们的模型如何翻译法语：

```
prediction = pd.DataFrame({'actual' : test[:,0],

'predicted' : predicted_text})

prediction.sample(10)
```

**输出**：现在我们已经使用训练数据训练了我们的神经网络，让我们看看模型在测试数据上的表现：

![](img/Figure-9.7.jpg)

**图 9.7：** 预测新的测试数据

可以发现，序列到序列模型提供了不错的结果；但也有一些不准确的翻译。例如：`we were alone` 被预测为 `we were not happy`。

通过调整超参数可以进一步改善结果。因此，该模型可用于简单的翻译，然而，通过使用更大的数据集以及调整编码器和解码器的超参数，我们能够提供更准确的翻译。

### 结论

机器翻译用于将文本从一种语言转换为另一种语言，同时不改变其含义。机器翻译主要分为基于规则的、基于统计的、混合的和基于神经网络的。基于规则的翻译具有内置词典，而基于统计的翻译则通过不同语言对的设定算法进行操作。混合翻译是是基于规则的翻译和基于统计的翻译的结合。机器翻译涉及语言检测和翻译。TextBlob、Langdetect 和 FastText 是一些预训练模型。TextBlob 由 Google 翻译提供支持，FastText 则由 Facebook 创建。

TextBlob 提供语言检测和翻译两种功能。我们可以使用神经网络通过序列到序列建模来构建自己的机器翻译系统。这里，LSTM 的堆叠将充当编码器，另一组 LSTM 的堆叠将充当解码器。

机器翻译接受固定长度的词语序列作为输入，并在目标语言中输出固定长度的词语序列。编码器将输入的词语序列转换为数字，即为序列中的每个词分配一个唯一的整数。编码器的输出被传递给解码器，解码器预测加载向量在每个单元输出处的相应词语，并将这些词语组合起来以提供有意义的短语。

### 练习

现在，轮到你自己使用深度学习神经网络构建机器翻译模型了。你可以从 [这里](http://www.manythings.org/anki/) 查看不同的翻译语言数据集。

选择你选择的任何数据集，并尝试调整超参数，如批次大小、轮次和 LSTM 单元数量等，以获得更准确的翻译。

### 问题

1.  **机器翻译主要是关于**

    1.  将一种语言翻译成机器语言

    2.  将一种语言翻译成另一种语言

2.  **将输入的词语序列转换为数字的过程由什么完成**

    1.  解码器

    2.  编码器

3.  **LSTM 的全称是**

    1.  Long Short Term Machine

    2.  Latent Semantic Term Machine

    3.  Long Short Term Memory

4.  **TextBlob 包提供**

    1.  仅语言检测

    2.  仅翻译

    3.  语言检测和翻译两者

    4.  以上都不是

5.  **FastText**

    1.  预训练模型

    2.  神经网络

    3.  基于神经网络的预训练模型

    4.  机器学习算法

### 答案

1.  **b**

2.  **b**

3.  **c**

4.  **c**

5.  **c**

# 第 10 章

## 迁移学习

### 引言


 
在前面的章节中，我们详细学习了如何使用机器学习算法和深度学习算法来解决文本分类问题。在继续深入了解迁移学习之前，让我们先讨论一下它们的一些缺点。ML 和 DL 算法已被广泛用于解决几乎所有问题，而不管其方法是否正确。

近年来，神经网络（DL）已被证明在性能上超越 ML 算法方面非常有帮助。虽然神经网络相当强大，但它们也有一些局限性。由于 DL 中的算法使用复杂的网络，它们试图从数据中学习高级特征，并且比传统 ML 算法需要更高的计算能力。为了让神经网络深入学习，大量数据是必需的，而这在大多数情况下并不可得。

将 ML 和 DL 放在更广泛的尺度上进行比较，这完全取决于问题场景。在某些情况下，ML 可能优于 DL，反之亦然。这完全取决于根据需求正确选择算法的能力。在一个场景中，我们只有 50 条数据记录，这绝对不够。在这种情况下，ML 和 DL 算法都无法从训练数据中学习；这就是我们要使用迁移学习的地方。我们更倾向于它而不是前两者，因为迁移学习融合了机器学习和深度学习的特点。迁移学习创建一个在通用任务（基础模型）上训练的模型，并针对次要任务进行重新训练（微调）。该模型根据从已学习的相关任务中转移来的知识，改进第二个任务中的学习。迁移学习利用从其他训练资源中学习到的知识（知识），并为自己训练次要或进一步的任务，这使其在今天最受欢迎。在本章中，我们将介绍几种迁移学习的方法。

### 结构

在本章中，我们将讨论以下主题：

* 将文本转换为向量的必要性是什么？
* 为什么使用通用句子编码器？
* 通用句子编码器
* 为什么我们需要 Transformer？
* Transformer 架构
* 缺点
* 来自 Transformer 的双向编码器表示（BERT）
* BERT 的必要性是什么？
* BERT 背后的主要思想
* 为什么 BERT 如此强大？
* BERT 架构
* 预训练任务
* 微调
* 缺点

#### 目标

学习本章后，你应该能够：

* 理解通用句子编码器的概念
* 讨论 Transformer 架构
* 将通用句子编码器实际应用于问题
* 理解 BERT 模型的工作原理
* 将 BERT 编码实际应用于问题
* 比较这两种方法并欣赏它们

### 通用句子编码器

现在让我们回到本章引言中讨论的问题，大多数 NLP 任务中训练数据的有限可用性对大多数深度学习技术构成了挑战。为训练标注数据涉及非常高的成本。在这种情况下，大多数深度学习模型通过词嵌入（在*第 3 章：词嵌入*中讨论）来利用迁移学习。如果你还记得，这些词嵌入用于利用保留文本数据中词语上下文的优势。但如果有一个模型能够通过句子级编码而不是词级嵌入来进一步提升模型性能呢。

通用句子编码器将文本编码为更高维度的向量，专门针对学习 NLP 任务。这两个模型将文本中的句子转换为嵌入向量。一个模型基于 transformer，另一个由`深度平均网络`（`DAN`）构成。

#### 目标

通用句子编码器的目标是将任何输入句子转换为 512 维的句子嵌入向量。这个向量是通用的，可用于解决广泛的 NLP 任务，文本分类就是其中之一。它还能从错误中学习：

![](img/Figure-10.1.jpg)

**图 10.1：** 编码器的表示

错误也会提供反馈并更新句子嵌入。这消除了数据中的噪声，只保留文本中最重要的特征。论文中提出了两种类型的编码器。一种使用 transformer 架构，另一种使用`DAN`。

#### 什么是 transformer，我们需要它吗？

任何语言中的句子都由许多词组成，每个词都由其周围的词来确立。当循环神经网络应用于长序列时，它很难记住它们。另一方面，LSTM 做得更好。两者都考虑当前词之前的词，而*自注意力层模型*通过查看当前词之前和之后的词来建模文本。

例如：

*他坐在河边的河岸上。*

一般来说，"bank"一词表示金融机构的含义。但在上面的句子中，它并不传达这个意思。为了充分理解一种语言，我们需要处理整个句子，包括其上下文含义，而不仅仅是某个特定的词。这可以通过 transformer 模型（注意力机制）来纠正，因为它查看后续的词（前面和后面）。transformer 中的编码器自注意力是并行化的，而顺序保持不变。

在我们深入技术理解之前，让我们简要了解一下 transformer 模型是如何工作的。作为第一步，编码器以机器理解的方式提取特征，将它们转换为编码。

作为第一步，transformer 为每个词生成初始嵌入/表示。然后，使用自注意力，它结合来自所有其他词的信息，并为文本中的每个词创建新的表示。这一步对每个词并行重复多次，从而最终生成新的图示（表示）：

![](img/Figure-10.2.jpg)

**图 10.2：** Transformer 中的编码器模块

我们可以观察到编码器中的每个子层都有多头注意力层，它通过使用双向自注意力来保护文本在两个方向上的上下文。一个被忽视但模型的主要部分是不同词的位置编码。由于我们不使用可以记住输入序列的`循环神经网络`（`RNNs`），我们需要为序列中的每个词导师给出相对位置，因为它取决于元素的顺序。这些位置被添加到每个词的 n 维向量中。

编码器是一个将语言文本转换为不同组件的层，其中每个组件捕获不同的信息以传递给解码器层。

* **编码器**：编码器由两层组成；自注意力和前馈网络。编码器由 n 个*相同的层*组成，每个层有两个子层。每个子层周围实现了残差连接，然后是层归一化。每个子层的输出如下：

  *每个子层的输出 = LayerNorm (x + Sublayer(x))，其中 Sublayer(x) = 子层本身实现的功能。*

  ![](img/Figure-10.3.jpg)

  **图 10.3：** 编码器模块详解

  编码器块由多头注意力和前馈网络组成。

* **嵌入**：这是第一步。序列中的每个元素（词）被转换为嵌入向量。这些通过神经网络很好理解的数值方式赋予语义含义。


 
 *   **前馈网络（Feed Forward Network）**：该模块中最重要的层之一是前馈网络序列。每个词都拥有其独立且专属的前馈网络。句子中的每个位置（一时点）都被输入到前馈网络中，且独立于句子中的其他位置（其他词）。为了更清晰地理解计算过程，句子中每个词对应一个前馈层，在计算上等价于使用循环神经网络，区别在于这些前馈层彼此独立（可并行计算）。

    输出结果与词嵌入进行逐元素相加后，再除以句子长度的平方根，如下图所示：

    ![](img/Figure-10.4.jpg)

    **图 10.4：** 通用句子编码器中的 Transformer

    我们已经简要了解了 Transformer 在通用句子编码器中的作用。现在，我们将看到如何将其应用于我们的样本数据。

### 深度平均网络（Deep Averaging Network, DAN）

在这里，如果你查看 Transformer 编码器模型，由于其架构的复杂性，它需要更高的内存和计算能力。时间复杂度也会随句子长度显著变化，因此出现了另一种更简单的编码器变体。

输入词被转换为词嵌入，这些嵌入连同双词组（bi-grams）一起作为输入送入 4 层 DAN，输出为 512 维的句子嵌入：

![](img/Figure-10.5.jpg)

**图 10.5：** 句子嵌入流程图

由于我们只进行前馈操作，时间复杂度相对于输入长度呈线性关系，但相比 Transformer 类型的编码器，精度会略有牺牲。

现在让我们实现这个版本的通用句子编码器，因为它能满足我们的运行能力需求。

### 关于数据

我们今天要使用的数据由一家名为 figure-eight 的公司创建，并在其网站上共享：[`appen.com/resources/datasets/`](https://appen.com/resources/datasets/)

我们这里的数据是推文，目标是分类这些推文是否在谈论真实的灾难。预测结果可以通过机器学习和深度学习获得良好效果，但要考虑到有些句子并不总是在宣布灾难，而可能是隐喻。以这句话为例：

*"The guitarist was lit!!!"*

这里，吉他手并没有真的被点燃，但"lit"一词的使用意味着他表现出色。这对我们来说很清楚，但对机器来说就不清楚了。因此，要让机器理解这一点，我们需要大量数据，而本案例中数据并不充足，这就引出了迁移学习。

我们运行此代码使用的 Python 版本是 Python 3.6。

**导入和安装必要的库：**

```
#preprocessing libraries
!pip install contractions
!pip install spacy
!python -m spacy download en_core_web_sm
!pip install emoji
!pip install textblob
!pip install beautifulsoup4 import numpy as np
import pandas as pd
#preprocessing techniques check chapter 2 from preprocess import text_
### pre_processor
from sklearn.model_selection import train_test_split
#Model library
!pip install tensorflow-hub
import tensorflow as tf
import tensorflow_hub as hub
```

让我们检查是否有 GPU 可供后续模型处理使用：

```
tf.test.is_gpu_available()
```

**输出：**

```
True
```

设备名称

```
tf.test.gpu_device_name()
```

**输出：**

```
'/device:GPU:0'
```

**数据读取与预处理：**

```
dataset = pd.read_csv('dataset.csv') dataset.info()
```

**输出：**

```
<class 'pandas.core.frame.DataFrame'> RangeIndex: 7613 entries, 0 to 7612 Data columns (total 2 columns):
### Column Non-Null Count Dtype
text 7613 non-null object
target 7613 non-null int64 dtypes: int64(1), object(1) memory usage: 119.1+ KB
```

### 数据预处理

数据在某种程度上已经比较干净，但我们仍然会继续对文本列应用预处理函数，以防残留一些杂质，它们将被清除：

```
dataset['Text'] = dataset['text'].apply(text_pre_processor)
```

**构建训练集和验证集：**

```
reviews = dataset['Text'].values sentiments = dataset['target'].values
from sklearn.model_selection import train_test_split
train_reviews, val_reviews, train_target,
val_target = train_test_split(reviews, sentiments,
stratify=sentiments, test_size=0.2)
train_reviews.shape, val_reviews.shape
```

**输出：**

```
((6090,), (1523,))
```

**数据摄入函数：**

```
BATCH_SIZE = 256
def data_ingestion_builder(X, y, train = False,
BATCH_SIZE = BATCH_SIZE):
    if train:
        fn = tf.estimator.inputs.numpy_input_fn({'text': X}, y,
        batch_size= BATCH_SIZE, num_epochs=None, shuffle=True)
    else:
        https://corp-datainsight-sagemaker-dev-dz.notebook.eu-west-
        2.sagemaker.aws/notebooks/Test/Universal_Sentence_encoder_Book.
        ipynb#Build-Data- Ingestion-Functions
        fn = tf.estimator.inputs.numpy_input_fn({'text': X}, y,
        shuffle=False)
    return fn
```

这里，批次大小定义了每个批次中要摄入的样本数量。函数 `tf.estimator.inputs.numpy_input_fn` 返回函数作为输出，该函数是基于特征和目标作为 NumPy 数组的字典。

**模型训练与结果返回函数：**

```
MODULE= "https://tfhub.dev/google/universal-sentence-encoder/2"
#this is the universal sentence encoder module from tf-hub
#to monitor error tf.logging.set_verbosity(tf.logging.ERROR)
def convert_and_train(train_reviews, train_target, test_reviews,
test_target, MODULE=MODULE, num_classes = 2,
TOTAL_STEPS = 2000, STEP_SIZE = 500):
    #calling the data ingestion fn
    train_fn = data_ingestion_builder(train_reviews, train_target, train = True)
    train_prediction = data_ingestion_builder(train_reviews, train_target)
    test_prediction = data_ingestion_builder(test_reviews, test_target)
    #Adding the sentence embeddings from universal sentence encoder
    embedding_feature = hub.text_embedding_column(key='text', module_spec=MODULE, trainable=True)
    dnn = tf.estimator.DNNClassifier(hidden_units=[512, 256],
    feature_columns=[embedding_feature],
    #adding the features
    n_classes=num_classes, activation_fn=tf.nn.relu, dropout=0.1,
    optimizer=tf.train.AdagradOptimizer(learning_rate=0.005))
    #Train and Evaluation for each step from 0 to 2000
    for step in range(0, TOTAL_STEPS+1, STEP_SIZE):
        print('_'*100) print('step =', step)
        dnn.train(input_fn=train_fn, steps=STEP_SIZE)
        print('TRAIN_RESULT:', dnn.evaluate(input_fn=train_prediction))
        print('VALIDATION_RESULT:', dnn.evaluate(input_fn=test_prediction))
    return dnn
#calling the function with our train and test data
dnn = convert_and_train(train_reviews, train_target,
val_reviews, val_target)
```

**输出：**

![](img/Figure-10.6.jpg)

**图 10.6：** 模型的详细性能报告

由于这是二分类问题，我们获得了非常详细的模型性能分类报告。如我们所见，无需太多针对数据的预处理，就能直接获得 80% 的良好准确率。让我们继续了解 BERT，看看那里的表现如何。

### 基于 Transformer 的双向编码器表示（Bidirectional Encoder Representation from Transformer, BERT）

BERT 是近期提出的一项技术（论文），在许多 NLP 任务中为我们提供了最先进的结果。由 Google AI 语言的研究人员发表，其主要思路是创建 Transformer 的双向训练。当进行双向训练时，模型对语言中的上下文有更深的理解。

### BERT 的必要性是什么？


 
任何 NLP 问题中最具挑战性的方面是训练数据的不足。尽管总体上存在大量可用的训练数据，但如果我们想要将训练集分类为特定任务的数据集，就需要将它们划分成许多子类别。经过这样的划分后，我们最终只剩下大约几十万个经过人工标注的训练数据集。不幸的是，对于基于深度学习的 NLP 任务而言，它们需要数量大得多的数据，并且只有在用海量数据集进行训练时，才能取得显著的准确率提升或表现出改进。

为了克服这一缺陷，研究人员和学者们提出了一种通用语言表示技术，借助网络上可用的未标注文本进行（预训练）。这些模型随后可以针对较小的特定任务数据集进行微调。与从头开始在小规模特定任务数据集上训练的模型相比，这种方法显著提高了准确率，从而大幅减少了我们通常所需的训练数据。

### BERT 的核心理念

简单来说，它的工作方式类似于一种基于上下文填空的机制。例如，"the girl went to the store and brought a pair of shoes"。大多数时候，模型预测的是 pair，其余时候则预测 carton。在 BERT 模型出现之前，模型的流向被限制为仅从左到右，或从左到右与从右到左相结合。通过这种方式，我们能够预测下一个词，然后将其追加到序列中。相反，由于 BERT 模型是双向训练的，与之前的单向模型相比，该模型能够对文本中词语的上下文用法有更深入的理解。

### 为什么 BERT 如此强大？

BERT 不是预测序列中的下一个词，而是随机遮蔽序列中一定百分比的词，并尝试预测它们。这被称为`Masked LM`（`MLM`）。BERT 模型之所以强大，是因为它不是预测序列中的后续词语，而是考虑序列中的所有词语，从而对上下文形成更深入的理解。说得更清楚一些，任何语言中词语的用法都完全取决于上下文：

![](img/Figure-10.7.jpg)

**图 10.7：** BERT 架构

假设我们有两个句子："he is an avid book reader" 和 "he went to book movie tickets along with his friend"。在这两个句子中，book 这个词根据使用它的上下文而具有不同的含义。BERT 分析并学习这种上下文含义，以区分在不同位置使用的相同词语。

### BERT 架构

BERT 主要有两种变体。两者的主要区别在于层数和参数数量，这使得其中一个比另一个更复杂。

* `BERT` Base——12 层，1.1 亿参数
* `BERT` Large——24 层，3.4 亿参数

![](img/Figure-10.8.jpg)

**图 10.8：** 两种 BERT 变体

随着层数的增加，模型能够学习语言中关于其所在上下文的细微差别。

### 文本处理

作为底层模型，BERT 使用了 transformer 模型。在输入传递给编码器之前，除了输入嵌入和位置嵌入（来自 transformer）之外，还会传递另一种名为段嵌入（segment embedding）的嵌入。

这个段嵌入层只有 2 个向量表示（0 和 1）。假设我们在序列中同时输入了一对句子。在这种情况下，向量 [0] 分配给第一个句子，向量 [1] 分配给第二个句子。

将这三种嵌入组合在一起，输入到编码器模块。这三种嵌入分别是——词嵌入（Word Embedding）、位置嵌入（Positional Embedding）和段嵌入（Segment Embedding）。

这三种嵌入是编码器层的一部分，即——它只是一个携带特定词语信息的向量。

* `Word embeddings`，形状为 (1, n, 768)，表示词向量。
* `Positional embedding`，形状为 (1, n, 768)，表示序列中一个词相对于其他词的位置。
* `Segment embedding`，形状为 (1, n, 768)，用于区分成对的输入序列。

![](img/Figure-10.9.jpg)

**图 10.9：** BERT 中存在的三层嵌入

BERT 能够从文本中学习的原因是它根据上下文来理解词语。为了训练模型，模型默认随机遮蔽词语，让它从上下文中学习。

### 预训练任务

既然我们已经了解了每种嵌入层的工作原理，让我们详细看看 BERT 如何处理句子以进行预测：

* `Masked Language Model (MLM)`：BERT 模型不会预测未被遮蔽的词。为了实现遮蔽，需要一个特殊的 Mask 标记供模型训练和预测被遮蔽的标记。在大多数情况下，序列中的随机词语被遮蔽。总体而言，80% 的时间遮蔽词语，10% 的时间用随机词语替换，10% 的时间保持词语不变。
* `Next Sentence Prediction`：下一句预测的目标是，当给定两个句子 `A` 和 `B` 时，模型学习并判断 `B` 是否是 `A` 的延续，还是只是一个随机句子。在模型训练期间的二分类问题中，50% 的数据包含两个连续的句子，其余的训练输入由从集合中随机选择的两个句子组成。

为了让模型区分这两个句子并从中学习，它们在输入编码器模块之前被嵌入。前面提到的各种嵌入包括词嵌入、位置嵌入和段嵌入。

为了预测第二个句子是否是第一个句子的后续，执行以下步骤。整个序列被输入到 transformer 模型中。`CLS` 输出通过一个简单的分类层被转换为 2 x 1 向量。`IsNextSequence`（下一句预测）的概率通过 softmax 计算。在模型训练期间，遮蔽语言模型和下一句预测一起训练，旨在减少两种方法的联合损失函数。

请注意，所有输入序列都以 `[CLS]` 标记开头，以 `[SEP]` 标记结尾，这是必需的。我们运行此代码使用的 Python 版本是 Python 3.6。

### 导入和安装必要的库

```
### official tokenization script created by the Google team
!wget --quiet https://raw.githubusercontent.com/tensorflow/models/master/official/nlp/bert/tokenization.py
!pip install tensorflow
!pip install sentencepiece
!pip install tensorflow_hub
import numpy as np
import pandas as pd
import tensorflow as tf
from tensorflow.keras.layers import Dense, Input
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.models import Model
import tokenization
```

```
%%time
module_url = https://tfhub.dev/tensorflow/bert_en_uncased_L-24_H-1024_A-16/1
bert_layer = hub.KerasLayer(module_url, trainable=True)
vocab_file = bert_layer.resolved_object.vocab_file.asset_path.numpy()
do_lower_case = bert_layer.resolved_object.do_lower_case.numpy()
tokenizer = tokenization.FullTokenizer(vocab_file, do_lower_case)
```

**输出**：

```
CPU times: user 13.3 s, sys: 1.88 s, total: 15.2 s Wall time: 15.1 s
```

```
#reading the data
dataset = pd.read_csv("dataset.csv")
dataset.head()
```

**输出**：

![](img/Figure-10.10.jpg)

**图 10.10：** 读取数据集并预览


 
为了展示 BERT 的性能，我们不会对数据进行任何预处理，看看 BERT 能从原始输入中挖掘出什么。

### 用于编码和构建模型的函数：

```
def encode_text(data, tokenizer, max_len=512):

    full_tokens = []
    full_masks = []
    full_segments = []

    for text in data:
        text = tokenizer.tokenize(text)
        text = text[:max_len-2]
        input_sequence = ["[CLS]"] + text + ["[SEP]"]
        pad_len = max_len - len(input_sequence)
        tokens = tokenizer.convert_tokens_to_ids(input_sequence)
        tokens += [0] * pad_len
        masks = [1] * len(input_sequence) + [0] * pad_len #annotates real values
        segment_ids = [0] * max_len

        full_tokens.append(tokens)
        full_masks.append(masks)
        full_segments.append(segment_ids)

    return np.array(full_tokens), np.array(full_masks), np.array(full_segments)

encode_text(dataset.text.values, tokenizer, max_len=160)

#tokenizing the data
train_input = encode_text(dataset.text.values, tokenizer, max_len=160)
train_labels = dataset.target.values

...,
[0, 0, 0, ..., 0, 0, 0],
[0, 0, 0, ..., 0, 0, 0],
[0, 0, 0, ..., 0, 0, 0]]))
```

定义逐步处理（即预处理）的过程：

- 该函数接收文本作为输入，并使用 Google 分词器将其转换为 token。
- 添加 `[CLS]` 标记序列的开始，添加 `[SEP]` 标记序列的结束。
- 将句子填充为等长。
- 我们指定掩码，以向模型突出显示真实 token 与填充 token 的区别。
- 进行填充，使文本达到相同长度。

### 模型构建：

```
def build_model(bert_layer, max_len=512):
    input_word_ids = Input(shape=(max_len,), dtype=tf.int32, name="input_word_ids")
    input_mask = Input(shape=(max_len,), dtype=tf.int32, name="input_mask")
    segment_ids = Input(shape=(max_len,), dtype=tf.int32, name="segment_ids"),

    sequence_output = bert_layer([input_word_ids, input_mask, segment_ids]),
    clf_output = sequence_output[:, 0, :]

    out = Dense(1, activation='sigmoid')(clf_output)

    model = Model(inputs=[input_word_ids, input_mask, segment_ids], outputs=out)
    model.compile(Adam(lr=1e-5), loss='binary_crossentropy', metrics=['accuracy'])

    return model
```

在这里，我们获取 `encode_text` 函数的所有返回值，定义并编译模型，然后进行拟合。`Checkpoint` 用于保存最佳模型。

### 输出：

```
Epoch 1/5
381/381 [==============================] - 329s 864ms/step - loss: 0.4236 - accuracy: 0.8217 - val_loss: 0.3676 - val_accuracy: 0.8477
Epoch 2/5
381/381 [==============================] - 214s 562ms/step - loss: 0.2633 - accuracy: 0.8966 - val_loss: 0.3966 - val_accuracy: 0.8424
Epoch 3/5
381/381 [==============================] - 215s 565ms/step - loss: 0.1250 - accuracy: 0.9553 - val_loss: 0.5102 - val_accuracy: 0.8214
Epoch 4/5
381/381 [==============================] - 215s 564ms/step - loss: 0.0700 - accuracy: 0.9713 - val_loss: 0.6716 - val_accuracy: 0.8201
Epoch 5/5
381/381 [==============================] - 215s 564ms/step - loss: 0.0545 - accuracy: 0.9760 - val_loss: 0.7827 - val_accuracy: 0.8227
```

从模型拟合输出可以看出，BERT 在没有任何预处理的情况下，可以轻松达到 82% - 85% 的 `val_accuracy`。

### 微调

BERT 模型在添加最少层数以针对特定任务进行微调后，可用于多种语言任务。

NLP 中涉及的一些关键特性如下：

- 情感分析（参见*第 5 章：非监督情感分类*和*第 6 章：使用机器学习的文本分类*）
- 句子分割（参见*第 3 章：词嵌入*）
- 词嵌入（参见*第 3 章：词嵌入*）
- 词干提取和词形还原（参见*第 1 章，基本文本预处理技术*）
- 自然语言生成（参见*第 10 章：迁移学习*）
- 推荐引擎（参见*第 8 章：推荐引擎*）
- 语言翻译（参见*第 9 章：机器翻译*）

上述所有主题在前面的章节中都有详细介绍。我们在 BERT 中所做的，不是为每组指定任务训练数据，而是使用 BERT 算法对数据进行通用训练，后续任务只需进行微调即可。

情感分析与下一句预测完全类似。BERT 内部也使用下一句预测。这是通过在 transformer 输出之上（即 transformer 的输出作为新分类层的输入）为 `CLS` token 添加分类层来实现的。同样，对于许多特定技术，只需对现有的预训练模型进行轻微修改。成对分类任务、单句标注任务和问答任务的微调程序略有不同。

### 缺点

BERT 及其相关算法能够进行上下文理解，这使其成为许多 NLP 任务的`最先进`技术，其基础是通用任务与特定下游任务之间的迁移学习。然而，在实时商业部署中，它往往产生较差的结果。这主要是因为商业环境是动态的，存在持续的领域偏移。传统的处理方式是持续重新训练和验证，这既耗时又昂贵，因此不切实际。

但随着 AWS Lambda 和 Serverless Framework 的最新发展，任何人都可以在不管理服务器的情况下运行代码，并且只在需要时执行代码，这可以降低费用。它还创建了自己的后端服务，以 AWS 规模运行。即使到今天，实现这种`最先进`技术仍然非常复杂。

### 结论

在本章中，我们看到了迁移学习如何帮助我们。BERT 性能优异的原因是什么，以及为什么我们首先想要利用最先进的技术来解决我们的数据集问题？然后，我们简要了解了 BERT 的架构及其组成部分。进一步，我们尝试将其应用于我们的数据集，看看模型在我们的数据上表现如何。

通用句子编码器将文本编码为高维向量，所学知识用于 NLP 中的各种任务。USE 通过两种方法实现这一点：transformer 方法和 DAN 方法。

transformer 方法以密集的计算资源为代价提供高精度。深度平均网络（DAN）在牺牲一定精度的情况下，降低了计算资源的使用。

BERT 是一种强大的语言表示模型，已成为 NLP 领域的里程碑。它极大地提高了我们处理人类语言的能力。尽管我们在迁移学习的帮助下实现了深度学习的性能，但它有一个巨大的缺点，即需要大量数据才能达到这样的性能，以及需要复杂的计算能力。自 BERT 算法引入以来，许多 NLP 和语言建模任务都得到了显著改善。但与此同时，使用 BERT 的计算成本高昂，这一点不容忽视。

### 多项选择题

1. **BERT 论文由以下机构的研究人员发表**
   1. Google
   2. Amazon
   3. Salesforce

2. **句子嵌入的维度是**
   1. 1024
   2. 512

3. **深度平均网络消耗更多 ____，因此导致架构复杂。**
   1. 时间
   2. 内存

4. **用于神经网络的包是**
   1. TensorFlow
   2. Pandas
   3. Sckitlearn

5. **两种 BERT 变体的区别在于内存空间。**
   1. 是
   2. 否

### 答案


 
 1.  **a**
2.  **b**
3.  **b**
4.  **a**
5.  **b**

### 项目

1. 使用我们在前面章节中定义的预处理函数，尝试提高我们所使用的`BERT`模型的准确率。

# 索引

## A

- Ada boost 191
- AFINN
  - 评估 159
  - 必要库，导入 159
  - 情感分类 159, 160
  - 使用 158, 159
- 应用，机器翻译（MT）
  - 商务中心 253
  - 电子商务 252
  - 教育 252
  - 电子政务 253
  - 医疗保健 252
  - 文学 253
  - 软件产业 252
  - 旅游 253
- 应用，推荐系统
  - 在线学习 229
  - 在线娱乐 229
  - 在线购物 229
  - 社交媒体 229
  - 解决方案推荐器 229

## B

- 词袋模型 36, 37
  - `BOW`函数，使用`sklearn`执行 39
  - 代码 37, 38
  - 局限性 40
  - 与独热编码对比 40
- 基本预处理，独热编码 34, 35
  - `max_df` 36
  - `min_df` 35
- 伯努利朴素贝叶斯 184
- `BERT` 280
  - 架构 281
  - 缺点 288
  - 特性 280, 281
  - 模型构建 286, 287
  - 模型，微调 287
  - 必要库，导入 284
  - 必要库，安装 [284](#c10 shouldn

 
 双词词组，生成 108-112

数据 103

数据，导入 116

缺点 124

主导主题识别 121, 122

探索性数据分析（EDA） 107, 108

常用词 106, 107

使用 Gensim 115

模型拟合 112-115

N-gram 模型，构建 119, 120

预处理 103-119

PyLDAvis 122-124

示意图 101

停用词，扩展 119, 120

词项文档频率，创建 120, 121

可视化表示 102

工作原理 101, 102

### 潜在语义索引（LSI）

优点 100

基本流程 91

缺点 100

必要库，导入 92

预处理 92, 97

SVD 模型，构建 98, 99

SVD 模型，遍历 100

TF-IDF 向量化 98

词形还原 9

失败案例 9

基于词典的方法 142

数据集 142, 143

数据集，导入 143

函数，定义停用词移除 145

必要库，加载 143

预处理 144

### 基于词典的情感分类

AFINN 158

缺点 165

观点词典 145

Senti WordNet 词典 151

TextBlob 155

VADER 161

逻辑函数 175

逻辑回归 175

应用 176-179

## M

### 机器翻译（MT） 251

应用 252

语言检测库 254

### 机器翻译器

混合式 254

基于神经网络的翻译器（NBT） 254

基于规则的翻译器（RBT） 253

基于统计的翻译器（SBT） 253

### 掩码语言模型（MLM） 280, 283

### 矩阵 89

特征值 89

特征向量 89, 90

单位矩阵 89

奇异值分解 90, 91

酉矩阵 89

## N

### 朴素贝叶斯算法 183-185

基于神经网络的翻译器（NBT） 254

### 神经网络

用于情感分类 202

结构 201, 202

### 神经网络，结合 TF-IDF 203

激活函数 209-211

交叉验证 212, 213

数据集，导入 205

数据集，划分 206

维度，增加 208, 209

库，导入 204

库，安装 203

线性回归 207, 208

模型构建 207

模型拟合 211, 212

预处理 205

执行 TF-IDF 206

### 神经网络，结合 Word2vec 213

ANN 模型构建 216, 217

交叉验证 219-224

数据集，导入 221

数据划分 213, 221

LSTM 模型构建 222, 223

模型拟合 218

执行填充 221

预处理 221

结果，比较 225

情感分析，使用 LSTM 220

序列，填充 215, 216

Word2Vec 模型，创建 213, 214

Word2Vec 模型拟合 214

词向量，创建 214, 215

下一句预测 283

NFKD（规范化形式 KD） 7

N-gram 模型 40, 41

局限性 41

### 自然语言处理（NLP）

特征 287

噪声消除 167

### 非负矩阵分解（NMF） 124, 125

双词词组，生成 131-134

缺点 139

探索性数据分析（EDA） 130, 131

常用词 129, 130

建模 136-139

必要库，导入 125, 126

预处理 126-129

使用 TF-IDF 权重可视化排名 135

TF-IDF 向量化器，构建 134, 135

## O

### 独热编码 31

基本预处理 34, 35

代码 31-33

语料库 31

局限性 36

文本语料库，创建 33, 34

与词袋模型对比 40, 54

与 TF-IDF 对比 54

### 观点词典 145

导入 145, 146

评论，分词 146, 147

情感分类 148

情感代码，转换 149-151

情感，转换为评论级别 148, 149

## P

`Pandas` 3

`Porterstemmer` 9

### 预训练词嵌入

必要库，导入 76

预处理 77, 78

样本数据初始化 76, 77

t-SNE 可视化 79, 80

唯一词，提取 78

使用 75

Word2Vec 模型，加载 76

词分词 77, 78

### BERT 预训练任务

掩码语言模型（MLM） 283

下一句预测 283

`PyLDAvis` 122, 123

## R

随机森林算法 190, 191

### 推荐系统 228, 229

优点 248

应用 229

分类 230

词嵌入，使用 239

### 循环神经网络（RNNs） 272


 
回归 监督学习 169

岭正则化 181, 182

基于规则的翻译器（`RBT`）253

与基于统计的翻译器（`SBT`）对比 253, 254

## S

`SciPy` 89

情感分类 141

Senti WordNet 词典 151, 152

评估 155

使用函数执行 152-154

情感分类 154

序列到序列建模 258

框图 258

数据集 259

数据集，导入 260, 261

编码器和解码器组件，使用 259

`LSTM` 模型构建 263-267

必要库，安装 259

必要库，加载 259

预处理 261-263

sigmoid 函数 175

简单基于规则的推荐系统 230

构建 231

计算，应用于过滤后的记录 232, 233

数据集 230

数据集，导入 231

必要库，安装 230

必要库，加载 230

加权评分计算 231, 232

奇异值分解 90

执行 91

`Spacy` 67

基于统计的翻译器（`SBT`）253

词干提取 9

失败案例 9

随机梯度下降（`SGD`）67

监督学习 168

Ada boost 191

分类 169

数据集 170

数据集，导入 172

决策树 187-189

弹性网络分类器 182, 183

梯度提升 192

k 近邻 185-187

Lasso 正则化 179-181

逻辑回归 175-177

朴素贝叶斯算法 183-185

必要库，加载 170, 171

预处理 172, 173

随机森林算法 190, 191

回归 169

岭正则化 181, 182

`TF-IDF`，执行 173, 174

`XG-Boost` 193, 194

监督情感分类 167

同义词集 151

## T

词频 41

测试数据 168

`TextBlob` 155, 156, 255

分类报告 158

评估 157

库，导入 156

预测 157

样本评论情感，预测 156, 157

文本预处理技术 1

数据准备 2, 3

文本到数字转换技术

词袋模型 30, 36

独热编码 30, 31

项目 45, 50

`TF-IDF` 30, 41

`TF-IDF` 41, 42

代码 42-44

使用 `sklearn` 执行 45

`TF-IDF` 特征向量项目

基本预处理 51-53

数据集，加载 50, 51

`TF-IDF` 向量，创建 53

Tikhonov 正则化 181

主题建模 87, 88

潜在狄利克雷分配（`LDA`） 公式 [101

潜在语义索引（`LSI`）91, 92

非负矩阵分解（`NMF`）124, 125

训练数据 168

迁移学习 269

transformer 271

工作原理 272

`t-SNE` 63

`Tweepy` 3

Twitter 数据分析

重音字符，去除 7, 8

缩略形式，展开 8

数据预处理 5

数据处理 14-17

数据抓取 3-5

表情符号去除 12

表情符号或表情符，处理 11

话题标签，提取 17-19

`HTML` 解析 6, 7

词形还原 8, 9

必要包，导入 5, 6

特殊字符，去除 10

词干提取 8, 9

停用词，去除 10, 11

文本首字母缩略词 12-14

用户标签，提取 17-19

## U

Unicode 字符数据库（`UCD`）6

酉矩阵 89

通用句子编码器 271

目标 271

transformer 274

非监督情感分类

基于词典的方法 142

基于用户的协同推荐系统 242, 243

## V

`VADER` 161, 162

分类报告 164

评估 162

必要库，导入 162

样本预测 163

情感分类 162

## W

`Word2Vec` 59

代码 60

语料库，准备 60

从 `Gensim` 导入 61, 62

预处理 61

`t-SNE` 可视化 63, 64

与 `fastText` 对比 75

与 `GloVe` 对比 75

词相似度数据框 65

词-上下文矩阵 67

词嵌入，在推荐系统中

文档级嵌入，生成 240, 241

`fastText` 模型 239, 240

词嵌入 58

特征工程技术 59

与 `TF-IDF` 矩阵对比 59

使用 `Word2Vec` 处理 inshots 数据的词嵌入

数据抓取 82, 83

必要库，导入 81

预处理 83, 84

`t-SNE` 可视化 85

唯一词，提取 84

`Word2Vec` 模型，加载 82

词，去除 85


  translations:


-   [费曼学习法](https://wiki.example.org/feynmans_learning_method)的灵感源于诺贝尔物理奖获得者**理查德·费曼**。

1.  运用费曼技巧，你只需花上`20 min`就能深入理解知识点，而且记忆深刻，*难以遗忘*。

```
if (condVar > someVal) {console.log("xxx")}
```


---

**翻译结果：**


-   [费曼学习法](https://wiki.example.org/feynmans_learning_method)的灵感源于诺贝尔物理奖获得者**理查德·费曼**。

1.  运用费曼技巧，你只需花上`20 min`就能深入理解知识点，而且记忆深刻，*难以遗忘*。

```
if (condVar > someVal) {console.log("xxx")}
```
