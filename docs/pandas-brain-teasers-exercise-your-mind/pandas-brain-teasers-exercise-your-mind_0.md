
![](img/cover.jpg)

![Pragmatic Bookshelf](img/cover.jpg "Pragmatic Bookshelf")

# Pandas 脑筋急转弯

### 锻炼你的思维

### 作者：Miki Tebeka

版本：P1.0（2021 年 9 月）

版权所有 © 2021 The Pragmatic Programmers, LLC。本书授权给购买者个人使用。我们未对本书进行版权保护，因为这会限制您将其用于自身目的的能力。请不要辜负这份信任——您可以在所有设备上使用本书，但请不要与团队其他成员、朋友或通过文件共享服务分享此副本。谢谢。

制造商和销售商用于区分其产品的许多名称已被声明为商标。当这些名称出现在本书中，并且 The Pragmatic Programmers, LLC 已知存在商标声明时，这些名称已以首字母大写或全大写形式印刷。The Pragmatic Starter Kit、The Pragmatic Programmer、Pragmatic Programming、Pragmatic Bookshelf 以及链接 `g` 设备是 The Pragmatic Programmers, LLC 的商标。

本书的编写已采取一切预防措施。但是，对于因使用本书所含信息（包括程序清单）而可能产生的任何错误、遗漏或损害，出版商不承担任何责任。

## 关于 Pragmatic Bookshelf

Pragmatic Bookshelf 是一家敏捷出版公司。我们在此是因为我们希望改善开发者的生活。我们通过创建及时、实用的书籍来实现这一目标，这些书籍由程序员为程序员编写。

我们的 Pragmatic 课程、研讨会和其他产品可以帮助您和您的团队创建更好的软件并获得更多乐趣。有关更多信息以及最新的 Pragmatic 书籍，请访问 [`pragprog.com`](http://pragprog.com)。

我们的电子书不包含任何数字版权管理，并且始终是无 DRM 的。我们开创了 beta 书的概念，您可以在书籍仍在编写时购买和阅读，并向作者提供反馈，以帮助为每个人制作更好的书籍。所有购买者均可获得的免费资源包括源代码下载（如适用）、勘误和讨论论坛，所有这些都可在书籍主页 pragprog.com 上找到。我们在此是为了让您的生活更轻松。

### 新书公告

想了解我们的最新书籍和公告，以及偶尔的特别优惠吗？只需在 [pragprog.com](https://pragprog.com) 上创建一个帐户（只需一个电子邮件地址和密码），然后选择复选框以接收新闻通讯。您也可以在 Twitter 上关注我们，账号为 @pragprog。

### 关于电子书格式

如果您直接从 [pragprog.com](https://pragprog.com) 购买，您将获得所有可用格式的电子书，价格统一。您可以通过 Dropbox 在所有设备（包括 iPhone/iPad、Android、笔记本电脑等）之间同步您的电子书。您可以在版本有效期内获得免费更新。当然，您也可以随时返回并重新下载您的书籍。从 Amazon Kindle 商店购买的电子书受 Amazon 政策的约束。Amazon 文件格式的限制可能导致电子书在不同设备上显示不同。有关更多信息，请参阅我们的常见问题解答 [pragprog.com/#about-ebooks](https://pragprog.com/support/#about-ebooks)。要了解有关本书的更多信息并访问免费资源，请访问本书主页 [`pragprog.com/book/d-pandas`](https://pragprog.com/book/d-pandas)。

感谢您持续的支持，

Andy Hunt

The Pragmatic Programmers

本书的制作团队包括：Dave Rankin（CEO）Janet Furlow（COO）Tammy Coron（执行编辑）Margaret Eldridge（开发编辑）Jennifer Whipple（文字编辑）Potomac Indexing, LLC（索引）Gilson Graphics（排版）Andy Hunt 和 Dave Thomas（创始人）

如需客户支持，请联系 support@pragprog.com。

如需国际版权事宜，请联系 rights@pragprog.com。

献给所有数据极客们，你们太棒了！

版权所有 © 2021, The Pragmatic Bookshelf。

# 对 Pandas 脑筋急转弯的早期赞誉

Miki 是世界级的 Python 和 Go 专家，也是一位实践型专业人士。这份出版物再次证明他来自实践领域，他不仅能够阐述实际益处及其实践，还能阐述其背后的思考和元思考。

| → | Shlomo Yona |

|  | mathematic.ai 创始人兼首席科学家 |

即使在使用 pandas 多年，并自认为已经遇到过所有问题之后，《Pandas 脑筋急转弯》仍然成功地让我感到惊讶，并教会了我关于 pandas 的新知识。

| → | Uri Goren |

|  | argmax 推荐系统专家/自然语言处理 |

对于希望深入了解 Python Pandas 包的程序员来说，这本书是一个有趣且能激发智力的资源。强烈推荐，特别是对于数据科学家和数据分析师，但无疑对任何处理数据的程序员都将大有裨益。

| → | Iddo Berger |

|  | Superfly Insights CTO |

真正的精华！

| → | Luis Voloch |

|  | Immunai CTO、联合创始人 |

# 致谢

我感谢所有帮助我撰写本书的人。每一份贡献，从发现错误到修正语法，再到让我能安静工作，都超级有帮助。

以下是提供帮助的人员名单。对于任何我遗漏的人，我深表歉意：

*   Iddo Berger

*   Luis Voloch

*   Shlomo Yona

*   Uri Goren

版权所有 © 2021, The Pragmatic Bookshelf。

# 前言

Pandas 是一个很棒的库。我在许多项目中使用过它，它总是表现出色。像任何大型项目一样，Pandas 开发者不得不做出一些设计决策，这些决策有时看起来令人惊讶。本书将这些怪癖作为教学机会。通过理解您知识中的差距，您将变得更擅长您所做的事情。

大量研究表明，在学习过程中犯错的人比不犯错的人学得更好。如果您在修复 bug 时采用这种方法，您会发现您更享受寻找 bug 的过程，并且在修复每个 bug 后都会成为更好的开发者。

这些脑筋急转弯将帮助您避免错误。其中一些脑筋急转弯来自我自己将 bug 发布到生产环境的经验，另一些则来自其他人犯的同样错误。

脑筋急转弯很有趣！我们这些极客喜欢解决谜题。您也可以使用这些脑筋急转弯给同事留下深刻印象，进行知识竞赛，并共同进步。

许多这些脑筋急转弯来自我在会议和聚会上进行的测验。我发现人们非常喜欢它们，它们往往能活跃气氛。

在每章的开头，我将向您展示一个包含 Pandas 代码的简短 Python 程序，并要求您猜测输出。以下是可能的答案：

*   语法错误

*   异常

*   某些输出（例如，`[1 2 3]`）

| 版本 |

| --- |

| ![images/aside-icons/note.png](img/note.png) | 我使用的是 Python 版本 3.8.3 和 Pandas 版本 1.0.5。输出在未来版本中可能会改变。 |

在继续查看答案和解释之前，请先猜测输出。猜测之后，我鼓励您运行代码并亲自查看输出；然后再继续阅读解决方案和解释。我教授编程多年，发现这种做法非常有效。

## 关于作者

Miki Tebeka 拥有本·古里安大学计算机科学学士学位。他还在该校攻读计算语言学硕士学位。

Miki 对教学和指导充满热情。他在世界各地教授许多关于各种技术主题的研讨会，并指导了许多年轻开发者走向成功。Miki 参与开源项目，拥有自己的几个项目，并为包括 Python 项目在内的多个项目做出了贡献。他使用 Python 已超过二十三年。



Miki 撰写了《Python Brain Teasers》、《Go Brain Teasers》和《Forging Python》，是 LinkedIn Learning 的作者，也是 Go Israel Meetup、GopherCon Israel 和 PyData Israel Conference 的组织者。

## 关于代码

你可以在 [`pragprog.com/titles/d-pandas/pandas-brain-teasers/`](https://pragprog.com/titles/d-pandas/pandas-brain-teasers/) 找到脑筋急转弯的代码。

我已尽力让代码尽可能简短，并移除了所有与谜题无关的内容。这不是你通常编写代码的方式。

一些代码示例显示在 IPython 交互式提示符中。你应该在你的 IPython 会话中写入以下两个导入语句来跟随示例：

```
In [1]: import pandas as pd
```

```
In [2]: import numpy as np
```

当提到一个脑筋急转弯时，我假设你已经使用 `%run` 魔术命令运行了代码。例如

```
In [3]: %run sanchez.py
```

这将把文件中定义的所有变量加载到你的 IPython 中，即使发生了异常。

## 关于你

我假设你对 Pandas 有一定的了解，并且有使用它编程的经验。这本书不是用来学习如何使用 Pandas 的。如果你不了解 Pandas，我建议你先学习它（它很有趣）。网上有很多资源。我推荐官方文档以及 Pandas 初始开发者 Wes McKinney 所著的《Python for Data Analysis》一书。

## 还有一件事

当你在本书中解决这些谜题时，将自己想象成南茜·朱尔、夏洛克·福尔摩斯，或者任何你喜欢的侦探，试图解决一桩谋杀案，而你就是凶手，这可能会有所帮助。可以这样想：

> 调试就像在犯罪电影中扮演侦探，而你同时也是凶手。

> — Filipe Fortes

带着这种心态，我发现事情更容易理解，工作也更愉快。所以，记住这一点，享受猜测本书中脑筋急转弯的乐趣吧——也许你甚至能学到一两个新技巧。

如果你想了解更多，请发送电子邮件至 mailto:info@353solutions.com，我们将为你量身定制一个实践研讨会。在 [`www.353solutions.com`](https://www.353solutions.com) 也有全面的实践研讨会。

保持好奇，继续探索！

Miki Tebeka，2020 年 3 月

版权所有 © 2021, The Pragmatic Bookshelf.

# 第一部分

Pandas 脑筋急转弯

## 谜题 1：修正

[relu.py](http://media.pragprog.com/titles/d-pandas/code/relu.py)

```python
import pandas as pd


def relu(n):
    if n < 0:
        return 0
    return n


arr = pd.Series([-1, 0, 1])
print(relu(arr))
```

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜测一下输出是什么。

![images/hline.png](img/hline.png)

这段代码将引发一个 `ValueError`。

![images/hline.png](img/hline.png)

有问题的行是 `if n < 0:`。`n` 是 `arr < 0` 的结果，它是一个 `pandas.Series`。

```
In [1]: import pandas as pd
In [2]: arr = pd.Series([-1, 0, 1])
In [3]: arr < 0
Out[3]:
0     True
1    False
2    False
dtype: bool
```

一旦计算出 `arr < 0`，你就在一个 `if` 语句中使用它，这就引出了 Python 中布尔值的工作原理。

每个 Python 对象，不仅仅是 `True` 和 `False`，都有一个布尔值。文档陈述了规则：

除了以下情况，其他一切都是 True：

*   数字 0：`0`、`0.0`、`0+0j`，……​

*   空集合：`[]`、`{}`、`""`，……​

*   `None`

*   `False`

你可以使用内置的 `bool` 函数来测试 Python 对象的真值。

除了这些规则，任何对象都可以使用 `__bool__` 特殊方法来声明自己的布尔值。`pandas.Series` 的布尔逻辑与列表或元组的不同；它会引发异常。

```
In [4]: bool(arr < 0)
...
ValueError: The truth value of a Series is ambiguous.
Use a.empty, a.bool(), a.item(), a.any() or a.all().
```

这个异常告诉你原因。它遵循“Python 之禅”，其中指出：

> 面对歧义，拒绝猜测的诱惑。

那么你有哪些选择呢？你可以使用 `all` 或 `any`，但那样你就需要检查 `n` 的类型，看看它是一个普通数字还是一个 `pandas.Series`。

一个既能处理标量又能处理 `pandas.Series`（或 `numpy` 数组）的函数被称为 ufunc，即通用函数的缩写。`numpy` 或 Pandas 中的大多数函数，如 `min` 或 `to_datetime`，都是 ufunc。

`numpy` 有一个 `vectorize` 装饰器用于这些情况。

[relu_vec.py](http://media.pragprog.com/titles/d-pandas/code/relu_vec.py)

```python
import numpy as np
import pandas as pd


@np.vectorize
def relu(n):
    if n < 0:
        return 0
    return n


arr = pd.Series([-1, 0, 1])
print(relu(arr))
```

现在，`relu` 既能处理标量（例如 `7`、`2.18`，……），也能处理向量（例如 `numpy` 数组、`pandas.Series`，……）。

### 注意你的类型

![images/aside-icons/warning.png](img/warning.png) 现在 `relu` 的输出是 `numpy.ndarray`，而不是 `pandas.Series`。

### 延伸阅读

*   Python 文档中的真值测试：[`docs.python.org/3/library/stdtypes.html#truth-value-testing`](http://docs.python.org/3/library/stdtypes.html#truth-value-testing)
*   PEP 285：[`python.org/dev/peps/pep-0285/`](http://python.org/dev/peps/pep-0285/)
*   `bool` 类型文档：[`docs.python.org/3/reference/datamodel.html#object.__bool__`](http://docs.python.org/3/reference/datamodel.html#object.__bool__)
*   `numpy` 文档中的通用函数：[`numpy.org/doc/stable/reference/ufuncs.html?highlight=ufunc`](http://numpy.org/doc/stable/reference/ufuncs.html?highlight=ufunc)
*   “Python 之禅”：[`python.org/dev/peps/pep-0020/#the-zen-of-python`](http://python.org/dev/peps/pep-0020/#the-zen-of-python)
*   `numpy.vectorize`：[`numpy.org/doc/stable/reference/generated/numpy.vectorize.html#numpy.vectorize`](http://numpy.org/doc/stable/reference/generated/numpy.vectorize.html#numpy.vectorize)
*   `numba.vectorize`：[`numba.pydata.org/numba-doc/latest/user/vectorize.html`](http://numba.pydata.org/numba-doc/latest/user/vectorize.html)

## 谜题 2：在或不在？

[simpsons.py](http://media.pragprog.com/titles/d-pandas/code/simpsons.py)

```python
import pandas as pd

simpsons = pd.Series(
    ['Homer', 'Marge', 'Bart', 'Lisa', 'Maggie'])
print('Bart' in simpsons)
```

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜测一下输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：`False`

![images/hline.png](img/hline.png)

`pandas.Series` 是一种序列类型。大多数 Python 序列是通过一个范围来索引的，这意味着第一项在索引 `0`，第二项在索引 `1`，依此类推。

### 0 与 1

![images/aside-icons/info.png](img/info.png) Python 是一种基于 0 的语言。有些语言，比如 MATLAB，是基于 1 的。使用 ½ 作为第一个索引的折中方案效果不佳。:)

`pandas.Series`（和 `pandas.DataFrame`）的索引更加灵活。默认是基于范围的索引，但还有其他类型的索引。

```
In [1]: import pandas as pd
In [2]: pd.Series([1,2,3,4], index=['a', 'b', 'b', 'c'])
Out[2]:
a    1
b    2
b    3
c    4
dtype: int64
```



前面的示例索引使用字符串作为标签。请注意，标签不必是唯一的。

| ​ | In [3]: `pd.Series([1,2,3,4], index=pd.date_range('2020', periods=4))` |
| --- | --- |
| ​ | Out[3]: |
| ​ | 2020-01-01 1 |
| ​ | 2020-01-02 2 |
| ​ | 2020-01-03 3 |
| ​ | 2020-01-04 4 |
| ​ | Freq: D, dtype: int64 |

这个序列拥有一个 `pandas.DatetimeIndex` 索引。使用 `pandas.DatetimeIndex` 进行索引可以实现许多时间序列操作，例如上采样、下采样等。

这类索引使得 `pandas.Series` 的行为也类似于字典。

| ​ | In [4]: `s = pd.Series([1,2,3], index=['a', 'b', 'c'])` |
| --- | --- |
| ​ | In [5]: `s['c']` |
| ​ | Out[5]: 3 |

这为 `in` 运算符提供了两种选择：要么像序列（例如列表、元组）一样工作，要么像字典一样工作。设计选择是让 `in` 像字典一样工作，并在作为索引标签的键中进行检查。

| "in" 性能 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | `pandas.Series` 的 `in` 运算符与内置的 `dict` 相比非常慢。在我的机器上，它大约慢了十五倍。 |

如何检查一个 `pandas.Series` 是否包含某个值？这里有一个选项：

| ​ | In [6]: `'Bart'` **in** `simpsons.values` |
| --- | --- |
| ​ | Out[6]: True |

`.values` 返回底层的 `numpy` 数组，其中的 `in` 运算符按预期工作。

### 延伸阅读

Python 文档中的序列类型

[`docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range`](http://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range)

Pandas 文档中的索引和选择数据

[`pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html)

`__contains__` 特殊方法

[`docs.python.org/3/reference/datamodel.html#object.__contains__`](http://docs.python.org/3/reference/datamodel.html#object.__contains__)

| 谜题 3 | 逐月统计 |
| --- | --- |
| [monthly.py](http://media.pragprog.com/titles/d-pandas/code/monthly.py) | |
| ​ | `from io import StringIO` |
| ​ | `import pandas as pd` |
| ​ | |
| ​ | `csv_data = '''` |
| ​ | `day,hits` |
| ​ | `2020-01-01,400` |
| ​ | `2020-02-02,800` |
| ​ | `2020-02-03,600` |
| ​ | `'''` |
| ​ | |
| ​ | `df = pd.read_csv(StringIO(csv_data))` |
| ​ | `print(df['day'].dt.month.unique())` |

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将引发一个 `AttributeError`。

![images/hline.png](img/hline.png)

逗号分隔值（CSV）格式没有模式。你从中读取的所有内容都是字符串。Pandas 在“猜测”CSV 内部数据类型方面做得很好，但有时它需要帮助。

你可以使用 `.dtypes` 来查看 `DataFrame` 具有哪些类型：

| ​ | In [3]: `df.dtypes` |
| --- | --- |
| ​ | Out[3]: |
| ​ | day object |
| ​ | hits int64 |
| ​ | dtype: object |

`object` 数据类型通常表示 `str`（Python 的字符串）。`read_csv` 函数有许多参数，包括 `parse_dates`。

[monthly_parse.py](http://media.pragprog.com/titles/d-pandas/code/monthly_parse.py)

| ​ | `from io import StringIO` |
| --- | --- |
| ​ | `import pandas as pd` |
| ​ | |
| ​ | `csv_data = '''` |
| ​ | `day,hits` |
| ​ | `2020-01-01,400` |
| ​ | `2020-02-02,800` |
| ​ | `2020-02-03,600` |
| ​ | `'''` |
| ​ | |
| ​ | `df = pd.read_csv(StringIO(csv_data), parse_dates=['day'])` |
| ​ | `print(df['day'].dt.month.unique())` |

`parse_dates` 使用 `dateutil` 解析器，它可以处理多种格式。但有时它需要帮助：`1/5/2020` 是 1 月 5 日（美国格式）还是 5 月 1 日（欧盟格式）？你可以使用 `read_csv` 的 `day_first` 参数，或者更好的做法是，选择一种明确的时间格式，如 RFC 3339（例如，`2020-01-05T10:20:30`）。

我倾向于不使用 CSV，并尽可能使用其他格式（例如 SQL、HDF5 等）。

### 延伸阅读

`read_csv` 文档

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)

Pandas 文档中的 IO 工具

[`pandas.pydata.org/pandas-docs/stable/user_guide/io.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/io.html)

维基百科上的逗号分隔值

[`en.wikipedia.org/wiki/Comma-separated_values`](http://en.wikipedia.org/wiki/Comma-separated_values)

`dateutil.parser` 文档

[`dateutil.readthedocs.io/en/stable/parser.html`](http://dateutil.readthedocs.io/en/stable/parser.html)

RFC 3339

[`www.ietf.org/rfc/rfc3339.txt`](https://www.ietf.org/rfc/rfc3339.txt)

| 谜题 4 | 四舍五入 |
| --- | --- |
| [round.py](http://media.pragprog.com/titles/d-pandas/code/round.py) | |
| ​ | `import pandas as pd` |
| ​ | |
| ​ | `s = pd.Series([-2.5, -1.5, -0.5, 0.5, 1.5, 2.5])` |
| ​ | `print(s.round())` |

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将打印以下内容：

| ​ | 0 -2.0 |
| --- | --- |
| ​ | 1 -2.0 |
| ​ | 2 -0.0 |
| ​ | 3 0.0 |
| ​ | 4 2.0 |
| ​ | 5 2.0 |
| ​ | dtype: float64 |

![images/hline.png](img/hline.png)

四舍五入似乎很简单。`round(1.1)` 的结果是 1，`round(1.8)` 的结果是 2。问题是，如何对 `.5` 进行舍入？应该向上舍入？还是向下舍入？事实证明，有很多方法可以做到这一点。

Python 3 使用银行家舍入法。奇数向上舍入，偶数向下舍入。这种方法背后的原理是，如果你对一组数字进行舍入，假设奇数和偶数的数量大致相同，误差（舍入）会相互抵消。

### 延伸阅读

维基百科上的舍入

[`en.wikipedia.org/wiki/Rounding`](http://en.wikipedia.org/wiki/Rounding)

`round` 文档

[`docs.python.org/3/library/functions.html#round`](https://docs.python.org/3/library/functions.html#round)

Python 教程中的浮点数算术：问题和限制

[`docs.python.org/3/tutorial/floatingpoint.html#tut-fp-issues`](http://docs.python.org/3/tutorial/floatingpoint.html#tut-fp-issues)

| 谜题 5 | 让我们变得时髦点 |
| --- | --- |
| [sanchez.py](http://media.pragprog.com/titles/d-pandas/code/sanchez.py) | |
| ​ | `import pandas as pd` |
| ​ | |
| ​ | `s = pd.Series(['Rick', 'Morty', 'Summer', 'Beth', 'Jerry'])` |
| ​ | `print(s.lower())` |

| 猜猜输出 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将引发一个 `AttributeError`。

![images/hline.png](img/hline.png)

`pandas.Series` 有很多方法：

| ​ | In [1]: `import pandas as pd` |
| --- | --- |
| ​ | In [2]: `sum(1 for attr in dir(pd.Series) if attr[0] != '_')` |
| ​ | Out[2]: 207 |

但 `lower` 不是其中之一：

| ​ | In [3]: `hasattr(pd.Series, 'lower')` |
| --- | --- |
| ​ | Out[3]: False |

大多数时候，人们将 Pandas 与数值数据一起使用。Pandas 开发者决定将非数值方法移出（已经很大的）`pandas.Series` 顶级 API。要使示例代码工作，请使用 `.str` 属性：

[sanchez_str.py](http://media.pragprog.com/titles/d-pandas/code/sanchez_str.py)

| ​ | `import pandas as pd` |
| --- | --- |
| ​ | |
| ​ | `s = pd.Series(['Rick', 'Morty', 'Summer', 'Beth', 'Jerry'])` |
| ​ | `print(s.str.lower())` |



pandas.Series（以及 pandas.DataFrame）拥有多个这样的特殊属性访问器：

*   `.str` 用于字符串方法，如 `lower`、`match` 等。

*   `.dt` 用于处理日期时间/时间戳数据（例如，`s.dt.year`）

*   `.cat` 用于处理分类数据

*   `.sparse` 用于处理稀疏数据

### 延伸阅读

pandas.Series 文档

[`pandas.pydata.org/pandas-docs/stable/reference/series.html`](http://pandas.pydata.org/pandas-docs/stable/reference/series.html)

`str.lower` 文档

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.str.lower.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.str.lower.html)

Pandas 文档中的文本数据处理

[`pandas.pydata.org/docs/user_guide/text.html`](http://pandas.pydata.org/docs/user_guide/text.html)

Pandas 文档中的时间序列/日期功能

[`pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)

Pandas 文档中的分类数据

[`pandas.pydata.org/pandas-docs/stable/user_guide/categorical.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/categorical.html)

Pandas 文档中的稀疏数据

[`pandas.pydata.org/docs/user_guide/sparse.html`](http://pandas.pydata.org/docs/user_guide/sparse.html)

| 谜题 6 | 满是“真” |

[empty.py](http://media.pragprog.com/titles/d-pandas/code/empty.py)

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `s = pd.Series([], dtype='float64')` |

| ​  | `print('full' if s.all() else 'empty')` |

| 猜猜输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将打印：full

![images/hline.png](img/hline.png)

`pandas.Series.all` 文档说明如下：

> 返回所有元素是否为 True，可能沿某个轴进行。

> 

> 除非序列中或沿 DataFrame 轴存在至少一个元素为 False 或等效值（例如，零或空），否则返回 True。

第二段解释了我们所看到的现象。空序列中没有 False 元素。内置的 `all` 函数行为相同：

| ​  | In [1]: `all([])` |

| ​  | Out[1]: `True` |

`all` 类似于数学中的 ∀（全称量词）符号。以下是维基百科的说明：

> 按照惯例，公式 ∀x∈∅,P(x) 总是为真，无论公式 P(x) 是什么……

`any` 函数具有相同的逻辑，只是相反。它意味着“至少存在一个元素”，对于空序列来说，这总是 False：

| ​  | In [1]: `import pandas as pd` |

| ​  | In [2]: `import numpy as np` |

| ​  | In [3]: `any([])` |

| ​  | Out[3]: `False` |

| ​  | In [5]: `pd.Series([], dtype=np.float64).any()` |

| ​  | Out[5]: `False` |

### 延伸阅读

`pandas.Series.all` 文档

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.all.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.all.html)

`pandas.Series.any` 文档

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.any.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.any.html)

维基百科上的空集

[`en.wikipedia.org/wiki/Universal_quantification#The_empty_set`](http://en.wikipedia.org/wiki/Universal_quantification#The_empty_set)

维基百科上的全称量化

[`en.wikipedia.org/wiki/Universal_quantification`](http://en.wikipedia.org/wiki/Universal_quantification)

维基百科上的存在量化

[`en.wikipedia.org/wiki/Existential_quantification`](http://en.wikipedia.org/wiki/Existential_quantification)

| 谜题 7 | 美妙的除法和 |

[divsum.py](http://media.pragprog.com/titles/d-pandas/code/divsum.py)

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `v1 = pd.Series([0, 2, 4])` |

| ​  | `v2 = pd.Series([0, 1, 2])` |

| ​  | `out = v1 // v2` |

| ​  | `print(out.sum())` |

| 猜猜输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将打印：4.0

![images/hline.png](img/hline.png)

这个谜题中有几个值得注意的地方。首先是 `out = v1 // v2` 中的 `//` 运算符。这是 Python 中的 `floordiv`（地板除）运算符。与普通除法不同，它返回一个整数。

| ​  | In [1]: `7/2` |

| ​  | Out[1]: `3.5` |

| ​  | In [2]: `7//2` |

| ​  | Out[2]: `3` |

当你想计算索引时（例如，在二分查找中），`//` 运算符非常有用。

下一个奇怪之处是我们成功地除以了 0。如果你在 Python shell 中尝试除以 0，它会失败：

| ​  | In [3]: `1/0` |

| ​  | ... |

| ​  | `ZeroDivisionError: division by zero` |

Pandas 以及底层的 numpy 数组使用的是与 Python 不同的数字类型。原因是 Python 数字是 Python 对象，与机器数字相比占用更多空间。Python 数字可以无限增长，而 Pandas/numpy 数字则受限于其位数大小。

| ​  | In [4]: `2<<100` |

| ​  | Out[4]: `2535301200456458802993406410752` |

| ​  | In [4]: `np.int64(2)<<100` |

| ​  | Out[4]: `0` |

`<<` 是左移运算符。

你可以看到 `v1` 和 `v2` 的类型是 `int64`：

| ​  | In [5]: `v1.dtype` |

| ​  | Out[5]: `dtype('int64')` |

这为你提供了除以 0 为何能成功的线索：

| ​  | In [6]: `np.int64(0)/np.int64(0)` |

| ​  | <ipython-input-62-76db10acbf60>:1: RuntimeWarning: invalid value encountered |

| ​  | `in` long_scalars `np.int64(0)/np.int64(0)` |

| ​  | Out[6]: `nan` |

有一个警告，但我们得到了一个 `nan`。`nan` 是一个特殊的浮点值，表示“非数字”。它通常用于表示缺失值。由于整数没有特殊的空值，Pandas 将 `out` 的数据类型更改为 `float64`。

| ​  | In [7]: `out.dtype` |

| ​  | Out[7]: `dtype('float64')` |

| 警惕 Bug |

| --- |

| ![images/aside-icons/warning.png](img/warning.png) | 这种数据类型的变化可能导致一些有趣的 bug。要小心！ |

在较新版本的 Pandas 中，有一个新的 `IntegerArray` 类型，可以包含缺失值。Pandas 还有更多缺失类型。例如，有 `NaT` 表示缺失的时间。你可以使用 `pandas.isnull` 函数来检查缺失值。

议程上的最后一项是求和一个包含 `nan` 值的序列。如果你来自 numpy，你会期望结果是一个 `nan`。

| ​  | In [8]: `out.values` |

| ​  | Out[8]: `array([nan, 2., 2.])` |

| ​  | In [9]: `out.values.sum()` |

| ​  | Out[9]: `nan` |

在 numpy 中，你需要使用 `nansum` 来忽略 `nan` 值。

| ​  | In [10]: `np.nansum(out.values)` |

| ​  | Out[10]: `4.0` |

Pandas 采取了不同的方法。它更多地将 `nan` 视为缺失值而非非数字，并且在大多数操作中倾向于忽略它。

| ​  | In [11]: `out.sum()` |

| ​  | Out[11]: `4.0` |

### 延伸阅读

`floordiv` 运算符

[`docs.python.org/3/library/operator.html#operator.floordiv`](http://docs.python.org/3/library/operator.html#operator.floordiv)

PEP 238: 除法运算符

[`python.org/dev/peps/pep-0238/`](http://python.org/dev/peps/pep-0238/)

numpy 文档中的数据类型

[`numpy.org/devdocs/user/basics.types.html`](http://numpy.org/devdocs/user/basics.types.html)

Pandas 文档中的 `IntegerArray`

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.arrays.IntegerArray.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.arrays.IntegerArray.html)

Pandas 文档中的缺失数据处理

[`pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html)

Python Wiki 上的位运算符




[`wiki.python.org/moin/BitwiseOperators`](http://wiki.python.org/moin/BitwiseOperators)

## 谜题 8：时光倒流

[`times.py`](http://media.pragprog.com/titles/d-pandas/code/times.py)

```python
import pandas as pd

s1 = pd.to_datetime([
    '2020-01-01T00:00:00+00:00',
    '2020-02-02T00:00:00+00:00',
    '2020-03-03T00:00:00+00:00',
])
s2 = pd.Series([
    pd.Timestamp(2020, 1, 1),
    pd.Timestamp(2020, 2, 2),
    pd.Timestamp(2020, 3, 3),
])
print(s1 == s2)
```

### 猜猜输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码会引发一个 `TypeError`。

![images/hline.png](img/hline.png)

在 Pandas（以及 Python）中，存在一种 `Timestamp`（或 `datetime`）类型。然而，它被分为两个子类型：朴素（naive）和时区感知（tz-aware）。朴素类型没有与之关联的时区信息，而时区感知类型则有。

你不能比较朴素值和时区感知值：

```python
In [1]: t = pd.Timestamp(2020, 5, 23)
In [2]: t
Out[2]: Timestamp('2020-05-23 00:00:00')
In [3]: ut = t.tz_localize('UTC')
In [4]: ut
Out[4]: Timestamp('2020-05-23 00:00:00+0000', tz='UTC')
In [5]: ut == t
...
TypeError: Cannot compare tz-naive and tz-aware timestamps
```

这就是这个谜题中异常的原因。

如果你想从一个时区转换到另一个时区，必须使用时区感知的时间戳。

```python
In [6]: t.tz_convert('US/Pacific')
...
TypeError: Cannot convert tz-naive Timestamp, use tz_localize to localize
In [7]: ut.tz_convert('US/Pacific')
Out[7]: Timestamp('2020-05-22 17:00:00-0700', tz='US/Pacific')
```

### 时区数据库

![images/aside-icons/note.png](img/note.png) 截至 Python 3.8，Python 本身并不自带时区数据库。Pandas 依赖于附带时区数据库并定期更新的 "pytz" 包。从 Python 3.9 开始，有一个新的内置 "zoneinfo" 模块。

### 延伸阅读

- [Pandas 文档中的时区处理](http://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#time-zone-handling)
- [pandas.Timestamp 文档](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timestamp.html)
- [pytz 包](http://pythonhosted.org/pytz/)
- [PEP 615: 标准库中的 IANA 时区数据库](http://python.org/dev/peps/pep-0615/)
- [维基百科上的时区](http://en.wikipedia.org/wiki/Time_zone)
- [程序员关于时间的错误认知](http://infiniteundo.com/post/25326999628/falsehoods-programmers-believe-about-time)

## 谜题 9：丰厚奖金

[`grades.py`](http://media.pragprog.com/titles/d-pandas/code/grades.py)

```python
import pandas as pd

grades = pd.Series([61, 82, 57])
bonuses = pd.Series([10, 5, 10, 10])
out = grades + bonuses
print(out)
```

### 猜猜输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：

```
0    71.0
1    87.0
2    67.0
3     NaN
dtype: float64
```

![images/hline.png](img/hline.png)

`pandas.Series` 和 `numpy.ndarray` 与 Python 列表不同。Python 列表上的 `+` 运算符执行连接操作：

```python
In [1]: [1, 2, 3] + [4, 5]
Out[1]: [1, 2, 3, 4, 5]
```

`numpy.ndarray` 以及构建于其上的 `pandas.Series` 具有不同的行为。它们将执行逐元素操作，并尽可能匹配维度（称为广播）。

```python
In [2]: np.array([1,2,3]) + np.array([4,5,6])
Out[2]: array([5, 7, 9])
In [3]: np.array([1,2,3]) + 3
Out[3]: array([4, 5, 6])
```

如果 numpy 无法广播，它将引发错误。

```python
In [4]: np.array([1,2,3]) + np.array([4,5,6,7])
...
ValueError: operands could not be broadcast together with shapes (3,) (4,)
```

这就是 Pandas 与 numpy 分道扬镳的地方。`pandas.Series`（和 `pandas.DataFrame`）使用标签来匹配元素（有点像 SQL 连接）。

```python
In [5]: s1 = pd.Series([1,2,3], index=['a', 'b', 'c'])
In [6]: s2 = pd.Series([10,20,30], index=['c', 'b', 'a'])
In [7]: s1 + s2
Out[7]:
a    31
b    22
c    13
dtype: int64
```

当 Pandas 找不到匹配的标签时，它将使用 `nan` 作为值。这就是这个谜题中发生的情况。

### 延伸阅读

- [Pandas 文档中的匹配/广播行为](http://pandas.pydata.org/pandas-docs/stable/getting_started/basics.html#matching-broadcasting-behavior)
- [numpy 文档中的广播](http://numpy.org/doc/stable/user/basics.broadcasting.html)
- ["释放循环"（关于广播能做什么的视频演示）](http://youtube.com/watch?v=EEUXKG97YRw)
- [维基百科上的 SQL 连接](http://en.wikipedia.org/wiki/Join_(SQL))
- [Python 文档中的模拟容器类型](http://docs.python.org/3/reference/datamodel.html#emulating-container-types)

## 谜题 10：自由范围

[`in_range.py`](http://media.pragprog.com/titles/d-pandas/code/in_range.py)

```python
import pandas as pd

nums = pd.Series([1, 2, 3, 4, 5, 6])
print(nums[(nums > 2) and (nums < 5)])
```

### 猜猜输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码会引发一个 `ValueError`。

![images/hline.png](img/hline.png)

`nums>2` 的结果是一个布尔值序列：

```python
In [1]: nums>2
Out[1]:
0    False
1    False
2     True
3     True
4     True
5     True
dtype: bool
```

我们可以使用这个布尔序列来选择相同大小的序列的一部分，当然也包括 `nums` 本身。

```python
In [2]: nums[nums>2]
Out[2]:
2    3
3    4
4    5
5    6
dtype: int64
```

这被称为布尔索引。

在某些情况下，你可能希望组合两个或多个这样的布尔序列以创建更复杂的条件。来自 Python 的你熟悉 `and`、`or` 和 `not` 逻辑运算符。这就是我们在谜题中 `(nums > 2) and (nums < 5)` 所做的。然而，这些 Python 逻辑运算符会对 `nums > 2` 和 `nums<5` 调用内置的 `bool` 函数。

正如你在谜题 1 修正 中看到的，这将引发错误。为了解决这个问题，Pandas 和 numpy 使用位运算符：

- `&` 代替 `and`
- `|` 代替 `or`
- `~` 代替 `not`

例如，以下代码将选择序列中所有非 nan 的值：

```python
In [3]: s = pd.Series([1, np.nan, 2])
```





| ​  | `In [4]: s[~pd.isnull(s)]` |

| ​  | `Out[4444]:` |

| ​  | `0 1.0` |

| ​  | `2 2.0` |

| ​  | `dtype: float64` |

要修复我们的示例，请将 `and` 替换为 `&`：

`in_range_bitwise.py`

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `nums = pd.Series([1, 2, 3, 4, 5, 6])` |

| ​  | `print(nums[(nums > 2) & (nums < 5)])` |

### 延伸阅读

Python Wiki 上的位运算符

[`wiki.python.org/moin/BitwiseOperators`](http://wiki.python.org/moin/BitwiseOperators)

Pandas 文档中的布尔索引

[`pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#boolean-indexing`](http://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#boolean-indexing)

numpy 文档中的布尔数组索引

[`numpy.org/devdocs/reference/arrays.indexing.html`](http://numpy.org/devdocs/reference/arrays.indexing.html)

| 谜题 11 | 菲尔？不！？ |

`fillna.py`

| ​  | `import numpy as np` |

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `s = pd.Series([1, 2, np.nan, 4, 5])` |

| ​  | `s.fillna(3)` |

| ​  | `print(s.sum())` |

| 猜猜输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将打印：`12.0`

![images/hline.png](img/hline.png)

`pandas.Series.fillna` 文档说明如下：

> 返回：Series 或 None

>     填充了缺失值的对象，如果 `inplace=True` 则返回 None。

不改变（修改）传递给函数的对象总是一个好习惯。另一方面，Pandas 试图提高效率，避免大量复制数据。

`fillna` 的设计决策，无论是在 `pandas.Series` 还是 `pandas.DataFrame` 中，都是不改变原始对象并返回一个副本。但用户可以选择传递 `inplace=True`，这样原始对象就会被修改。

当一个方法修改一个对象时，Python 中的常见做法是返回 `None`。其他语言，如 JavaScript，则倾向于返回对象本身，以支持方法链式调用。

如果你将第 5 行改为 `s.fillna(3, inplace=True)`，你将看到输出为 `15.0`。

`fillna` 会处理任何被视为缺失值的内容：`numpy.nan`、`pandas.NA`、`pandas.NaT`、`None` ……

空字符串或空集合不被视为缺失值。

### 延伸阅读

`pandas.Series.fillna` 文档

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.fillna.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.fillna.html)

Pandas 文档中处理缺失数据

[`pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html)

维基百科上的方法链

[`en.wikipedia.org/wiki/Method_chaining`](http://en.wikipedia.org/wiki/Method_chaining)

| 谜题 12 | 乘法 |

`mul.py`

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `v = pd.Series([.1, 1., 1.1])` |

| ​  | `out = v * v` |

| ​  | `expected = pd.Series([.01, 1., 1.21])` |

| ​  | `if (out == expected).all():` |

| ​  | `print('Math rocks!')` |

| ​  | `else:` |

| ​  | `print('Please reinstall universe & reboot.')` |

| 猜猜输出 |

| --- |

| ![images/aside-icons/important.png](img/important.png) | 在翻到下一页之前，试着猜猜输出是什么。 |

![images/hline.png](img/hline.png)

这段代码将打印：`Please reinstall universe & reboot.`

![images/hline.png](img/hline.png)

`out == expected` 返回一个布尔型的 `pandas.Series`。`all` 方法在所有元素都为 `True` 时返回 `True`。

当你查看 `out` 和 `expected` 时，它们看起来是一样的：

| ​  | `In [1]: out` |

| ​  | `Out[1]:` |

| ​  | `0 0.01` |

| ​  | `1 1.00` |

| ​  | `2 1.21` |

| ​  | `dtype: float64` |

| ​  | `In [2]: expected` |

| ​  | `Out[2]:` |

| ​  | `0 0.01` |

| ​  | `1 1.00` |

| ​  | `2 1.21` |

| ​  | `dtype: float64` |

但当我们进行比较时，会看到一些奇怪的现象：

| ​  | `In [2]: out == expected` |

| ​  | `Out[2]:` |

| ​  | `0 False` |

| ​  | `1 True` |

| ​  | `2 False` |

| ​  | `dtype: bool` |

只有中间的值（`1.0`）是相等的。

深入观察，我们发现了问题所在：

| ​  | `In [3]: print(out[2])` |

| ​  | `1.2100000000000002` |

Pandas 显示值的方式与 `print` 函数显示的方式存在差异。

| 字符串表示 |

| --- |

| ![images/aside-icons/tip.png](img/tip.png) | 永远记住，对象的字符串表示形式并非对象本身。这在《形象的叛逆》这幅画中得到了完美的诠释。 |

一些新开发者在看到这个问题或类似问题时，会到论坛上说：“我们在 Pandas 中发现了一个 bug！”通常的回答是：“请仔细阅读手册”（RTFM）。

> 浮点数有点像量子物理学：你观察得越仔细，情况就越混乱。

> 

> —— 格兰特·爱德华兹

这个问题背后的基本思想是，浮点数为了速度而牺牲了精度（即作弊）。别太惊讶。这是我们在计算机科学中经常做的权衡。

你看到的结果符合浮点数规范。如果你在 Go、Rust、C、Java 等语言中运行相同的代码，你会看到相同的输出。

如果你想了解更多关于浮点数的知识，请参阅下一节中的链接。你需要记住的主要一点是，它们并不精确，而且随着数字变大，精度会下降。

你将经常处理浮点数，并且需要比较 `pandas.Series` 或 `pandas.DataFrame`。不要期望一切都完全相等；考虑一个可接受的阈值，并使用 `numpy.allclose` 函数。

| ​  | `In [4]: import numpy as np` |

| ​  | `In [5]: np.allclose(out, expected)` |

| ​  | `Out[5]: True` |

`numpy.allclose` 有许多可以调整的选项。请参阅文档。

`mul_ac.py`

| ​  | `import numpy as np` |

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `v = pd.Series([.1, 1., 1.1])` |

| ​  | `out = v * v` |

| ​  | `expected = pd.Series([.01, 1., 1.21])` |

| ​  | `if np.allclose(out, expected):` |

| ​  | `print('Math rocks!')` |

| ​  | `else:` |

| ​  | `print('Please reinstall universe & reboot.')` |

如果你需要更好的精度，请研究 `decimal` 模块，它提供了正确舍入的十进制浮点运算。

### 延伸阅读

Python 文档中的浮点运算：问题与限制

[`docs.python.org/3/tutorial/floatingpoint.html`](http://docs.python.org/3/tutorial/floatingpoint.html)

Julia Evans 的浮点数小册子

[`twitter.com/b0rk/status/986424989648936960`](http://twitter.com/b0rk/status/986424989648936960)

每个计算机科学家都应该知道的浮点数算术知识

[`docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html`](http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)

`numpy.allclose` 文档

[`docs.scipy.org/doc/numpy/reference/generated/numpy.allclose.html`](http://docs.scipy.org/doc/numpy/reference/generated/numpy.allclose.html)

内置 `decimal` 模块

[`docs.python.org/3/library/decimal.html`](http://docs.python.org/3/library/decimal.html)

| 谜题 13 | 打九折 |

`discount.py`

| ​  | `import pandas as pd` |

| ​  |  |

| ​  | `df = pd.DataFrame([` |

| ​  | `['Bugs', True, 72.3],` |

| ​  | `['Daffy', False, 30.7],` |

| ​  | `['Tweety', True, 23.5],` |

| ​  | `['Elmer', False, 103.9],` |

| ​  | `], columns=['Customer', 'Member', 'Amount'])` |





## 谜题 13：一个警告标志

```python
df[df['Member']]['Amount'] *= 0.9
print(df)
```

**猜测输出**

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码会打印一个警告，然后输出：

| Customer | Member | Amount |
| --- | --- | --- |
| Bugs | True | 72.3 |
| Daffy | False | 30.7 |
| Tweety | True | 23.5 |
| Elmer | False | 103.9 |

![images/hline.png](img/hline.png)

这个更改没有反映在 `df` 中。原因是 Pandas 在底层做了大量工作以避免复制数据。然而，在某些情况下它无法避免，这时你就会得到数据的副本。

这个警告非常有用；遗憾的是，很多开发者都忽略了它。

```
discount.py:11: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs...
```

你既得到了解决方案，也得到了更多信息的链接——必须为 Pandas 开发者点赞。这也很好地表明许多开发者都遇到了这个问题。

让我们将警告的建议应用到我们的代码中：

[discount_loc.py](http://media.pragprog.com/titles/d-pandas/code/discount_loc.py)

```python
import pandas as pd

df = pd.DataFrame([
    ['Bugs', True, 72.3],
    ['Daffy', False, 30.7],
    ['Tweety', True, 23.5],
    ['Elmer', False, 103.9],
], columns=['Customer', 'Member', 'Amount'])

df.loc[df['Member'], 'Amount'] *= 0.9
print(df)
```

这将打印出预期的输出，且没有警告：

| Customer | Member | Amount |
| --- | --- | --- |
| Bugs | True | 65.07 |
| Daffy | False | 30.70 |
| Tweety | True | 21.15 |
| Elmer | False | 103.90 |

### 延伸阅读

- Pandas 文档中关于“返回视图与副本”的内容：[`pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy`](http://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy)
- `DataFrame.loc` 文档：[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.loc.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.loc.html)

## 谜题 14：一个城市的故事

[population.py](http://media.pragprog.com/titles/d-pandas/code/population.py)

```python
import pandas as pd

cities = pd.DataFrame([
    ('Vienna', 'Austria', 1_899_055),
    ('Sofia', 'Bulgaria', 1_238_438),
    ('Tekirdağ', 'Turkey', 1_055_412),
], columns=['City', 'Country', 'Population'])


def population_of(city):
    return cities[cities['City'] == city]['Population']


city = 'Tekirdağ'
print(population_of(city))
```

**猜测输出**

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：`Series([], Name: Population, dtype: int64)`

![images/hline.png](img/hline.png)

这个输出意味着我们在 `cities` DataFrame 中找不到 `Tekirdağ`。但是……它明明就在那里！

让我们来调查一下：

```
In [1]: city
Out[1]: 'Tekirdağ'
In [2]: city2 = cities.loc[2]['City']
In [3]: city2
Out[3]: 'Tekirdağ'
In [4]: city2 == city
Out[4]: False
```

嗯……

```
In [5]: len(city)
Out[5]: 9
In [6]: len(city2)
Out[6]: 8
```

你好，Unicode，我的老朋友……

| Unicode |
| --- |
| ![images/aside-icons/info.png](img/info.png) | Unicode 问题在书中可能无法很好地渲染。请查看源代码以了解具体发生了什么。 |

起初，计算机是在英语国家（英国和美国）发展起来的。当早期的开发者想要以计算机能理解的方式编码文本时，他们提出了以下方案：使用一个字节（8 位）来表示一个字符。例如，`a` 是 97（`01100001`），`b` 是 98，以此类推。一个字节足以表示英文字母表，包含二十六个小写字母、二十六个大写字母和十个数字。甚至还有一些空间留给其他特殊字符（例如，9 代表制表符）。这被称为 ASCII 编码。

过了一段时间，其他国家开始使用计算机，并希望支持他们的母语。ASCII 不够好了。一个字节无法容纳表示不同语言字母所需的所有数字。这导致了几种不同的编码方案。最常见的是 UTF-8。

UTF-8 中的一些字符是控制字符。在 `city` 中，位置 7 是字符 `g`，其后是一个控制字符，表示“在前一个字符上添加一个短音符”。这就是为什么 `city` 的长度是 9。而来自 `cities` DataFrame 的 `city2` 在位置 7 是 `ğ`。

这些被称为 Unicode 规范化形式。你可以使用 `unicodedata` 模块将字符串规范化为相同的格式。

除此之外，人们可能还想对城市进行不区分大小写的搜索。在某些情况下，使用 Unicode 时，`str.lower` 或 `str.upper` 方法可能无法完成你预期的工作。你应该使用 `str.casefold` 方法。

以下是结合了所有这些方法的解决方案：

[population_norm.py](http://media.pragprog.com/titles/d-pandas/code/population_norm.py)

```python
import unicodedata

import pandas as pd

cities = pd.DataFrame([
    ('Vienna', 'Austria', 1_899_055),
    ('Sofia', 'Bulgaria', 1_238_438),
    ('Tekirdağ', 'Turkey', 1_055_412),
], columns=['City', 'Country', 'Population'])


def population_of(city):
    city = normalize(city)
    return cities[cities['city_norm'] == city]['Population']


def normalize(name):
    return unicodedata.normalize('NFKC', name).casefold()


cities['city_norm'] = cities['City'].apply(normalize)


city = 'Tekirdağ'
print(population_of(city))
```

### 延伸阅读

- 维基百科上的 ASCII：[`en.wikipedia.org/wiki/ASCII`](http://en.wikipedia.org/wiki/ASCII)
- 维基百科上的 UTF-8：[`en.wikipedia.org/wiki/UTF-8`](http://en.wikipedia.org/wiki/UTF-8)
- Unicode 入门指南：[`docs.python.org/3/howto/unicode.html`](http://docs.python.org/3/howto/unicode.html)
- Unicode 与你：[`betterexplained.com/articles/unicode/`](http://betterexplained.com/articles/unicode/)
- 维基百科上的 Unicode：[`en.wikipedia.org/wiki/Unicode`](http://en.wikipedia.org/wiki/Unicode)
- 维基百科上的 Unicode 规范化：[`en.wikipedia.org/wiki/Unicode_equivalence#Normalization`](http://en.wikipedia.org/wiki/Unicode_equivalence#Normalization)
- “Unicode 指南”：[`youtube.com/watch?v=olhKTHFYNxA`](http://youtube.com/watch?v=olhKTHFYNxA)
- `str.casefold` 文档：[`docs.python.org/3/library/stdtypes.html#str.casefold`](http://docs.python.org/3/library/stdtypes.html#str.casefold)
- `unicodedata` 模块：[`docs.python.org/3/library/unicodedata.html`](http://docs.python.org/3/library/unicodedata.html)

## 谜题 15：自由范围

[loc.py](http://media.pragprog.com/titles/d-pandas/code/loc.py)

```python
import pandas as pd

df = pd.DataFrame([
    [1, 1, 1],
    [2, 2, 2],
    [3, 3, 3],
])
```




# Python 数据处理与 Pandas 库

## 切片与索引

### 切片操作

Python 中的切片是半开区间。你获取从第一个索引开始，到但不包括最后一个索引的值：

```python
chars = ['a', 'b', 'c', 'd', 'e']
chars[1:3]  # 输出: ['b', 'c']
```

大多数情况下，Pandas 的工作方式相同：

```python
s = pd.Series(chars)
s[1:3]
# 输出:
# 1    b
# 2    c
# dtype: object
```

有三种方式可以切片 `pandas.Series` 或 `pandas.DataFrame`：

*   使用 `loc`，它按标签工作
*   使用 `iloc`，它按偏移量工作
*   使用切片表示法（例如 `s[1:3]`），它的工作方式类似于 `iloc`

### `loc` 与 `iloc`

`loc` 按标签工作，它在闭区间上切片，包括最后一个索引：

```python
df[1:3]
# 输出:
#    0  1  2
# 1  2  2  2
# 2  3  3  3

df.iloc[1:3]
# 输出:
#    0  1  2
# 1  2  2  2
# 2  3  3  3

df.loc[1:3]
# 输出:
#    0  1  2
# 1  2  2  2
# 2  3  3  3
# 3  4  4  4
```

> **注意**：使用 `.loc` 时要小心这种差一错误。

### 进一步阅读

*   [Pandas 文档中的 `loc`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.loc.html)
*   [Pandas 文档中的 `iloc`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.iloc.html)
*   [Pandas 文档中的索引和选择数据](http://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html)
*   [维基百科上的差一错误](http://en.wikipedia.org/wiki/Off-by-one_error)

## 时间处理

### 时间戳限制

计算机和时间有着复杂的关系。有夏令时、闰年、时区以及更多需要解决的细节。

计算机将时间存储为自 1970 年 1 月 1 日 GMT 以来的秒数。

> **警告**：这意味着在 2038 年，32 位机器上的时间将会溢出。哎呀！

Python 的 `datetime` 和基于它的 `pandas.Timestamp` 主要用 C 编写，并且有固定的空间来存储时间信息。这意味着 `datetime` 有一个最大值和最小值。

```python
pd.Timestamp.min
# 输出: Timestamp('1677-09-21 00:12:43.145225')

pd.Timestamp.max
# 输出: Timestamp('2262-04-11 23:47:16.854775807')
```

在这个谜题中给出的日期超过了 `pandas.Timestamp` 的最大值。这在 Pandas 文档的“时间戳限制”部分有记录。

### 进一步阅读

*   [pandas.Timestamp 文档](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timestamp.html)
*   [Pandas 文档中的“时间序列限制”](http://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#timestamp-limitations)
*   [程序员关于时间的错误假设](http://infiniteundo.com/post/25326999628/falsehoods-programmers-believe-about-time)
*   [维基百科上的 Unix 时间](http://en.wikipedia.org/wiki/Unix_time)
*   [维基百科上的 2038 年问题](http://en.wikipedia.org/wiki/Year_2038_problem)
*   [Jake VanderPlas 的《Python 数据科学手册》中的时间序列处理](http://jakevdp.github.io/PythonDataScienceHandbook/0.11-working-with-time-series.html)

## 数据合并与类型

### 数据类型转换

```python
import pandas as pd

df1 = pd.DataFrame([[1, 2], [3, 4]], columns=['a', 'b'])
df2 = pd.DataFrame([[5, 6], [7, 8]], columns=['b', 'c'])
df = pd.concat([df1, df2])
print(df.dtypes)
```

这段代码将打印：

```
a    float64
b      int64
c    float64
dtype: object
```

如果你查看 `df1` 和 `df2` 的 `dtypes`，你会看到它们是 `int64`：

```python
df1.dtypes
# 输出:
# a    int64
# b    int64
# dtype: object

df2.dtypes
# 输出:
# b    int64
# c    int64
# dtype: object
```

为什么谜题输出显示 `a` 和 `c` 列是 `float64`？

`pandas.concat` 可以处理具有不同列的数据框。默认情况下，它会假设特定列的缺失标签中存在 `nan` 值。正如我们在谜题 7 美味的除法和 中看到的，Pandas 会更改序列的 `dtype` 以允许缺失值。这就是这里发生的情况。

### 进一步阅读

*   [Pandas 文档中的 `pandas.concat`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.concat.html)
*   [Pandas 文档中的合并、连接和连接](http://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html)
*   [Pandas 文档中的处理缺失数据](http://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html)

## 缺失值处理

### NaN 值

```python
import numpy as np
import pandas as pd

s = pd.Series([1, np.nan, 3])
print(s[~(s == np.nan)])
```

这段代码将打印：

```
0    1.0
1    NaN
2    3.0
dtype: float64
```

我们在谜题 12 乘法 中介绍了一些浮点数的怪异之处。`NaN`（或 `np.nan`）是另一个怪异之处。`NaN` 代表非数字。它有两个目的：非法计算和缺失值。

这是一个错误计算的例子：



你看到的是一个警告而非异常，且返回值为 `nan`。

`nan` 不等于任何数字，包括它自身。

要检查一个值是否为 `nan`，你需要使用特殊函数，例如 `pandas.isnull`：

你可以使用 `pandas.isnull` 来修复这个谜题。

`not_nan_fixed.py`

```python
import numpy as np
import pandas as pd

s = pd.Series([1, np.nan, 3])
print(s[~pd.isnull(s)])
```

`pandas.isnull` 适用于所有 Pandas 的“缺失”值：`None`、`pandas.NaT`（非时间）以及新的 `pandas.NA`。

浮点数还有其他几种特殊的“数字”，例如 `inf`（无穷大）、`-inf`、`-0`、`+0` 等。你可以在以下链接中了解更多相关信息。

### 延伸阅读

Pandas 文档中的 `pandas.isnull`

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.isnull.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.isnull.html)

Pandas 文档中的实验性 NA 标量以表示缺失值

[`pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html#missing-data-na`](http://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html#missing-data-na)

Python 文档中的浮点算术：问题与限制

[`docs.python.org/3/tutorial/floatingpoint.html`](http://docs.python.org/3/tutorial/floatingpoint.html)

Julia Evans 的浮点数小册子

[`twitter.com/b0rk/status/986424989648936960`](http://twitter.com/b0rk/status/986424989648936960)

每个计算机科学家都应该了解的浮点算术

[`docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html`](http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)

## 谜题 19：为英雄而坚守

`heros.py`

```python
import pandas as pd

heros = pd.Series(['Batman', 'Wonder Woman', 'Superman'])
if heros.str.find('Iron Man').any():
    print('Wrong universe')
else:
    print('DC')
```

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

这段代码将打印：`Wrong universe`

`str.find` 文档说明如下：

> 返回子字符串 `sub` 在切片 `s[start:end]` 中首次出现的最低索引。可选参数 `start` 和 `end` 的解释与切片表示法相同。如果未找到 `sub`，则返回 -1。

在谜题 1 *修正* 谜题中，我们看到除了零以外，所有数字的布尔值都是 `True`。

当你运行

```python
heros.str.find('Iron Man')
```

`pandas.Series.any` 方法会在序列中至少有一个值为 `True` 时返回 `True`。由于我们的值是 `-1`，`any` 将返回 `True`。

一种解决方法是使用 `==` 运算符：

```python
(heros == 'Iron Man').any()
```

### 延伸阅读

Python 文档中的 `str.find`

[`docs.python.org/3/library/stdtypes.html#str.find`](http://docs.python.org/3/library/stdtypes.html#str.find)

Pandas 文档中的 `pandas.Series.any`

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.any.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.any.html)

Python 文档中的真值测试

[`docs.python.org/3/library/stdtypes.html#truth-value-testing`](http://docs.python.org/3/library/stdtypes.html#truth-value-testing)

## 谜题 20：这是个日期！

`date_range.py`

```python
import pandas as pd

start = pd.Timestamp.fromtimestamp(0).strftime('%Y-%m-%d')
times = pd.date_range(start=start, freq='M', periods=2)
print(times)
```

> **猜测输出**
>
> 在翻到下一页之前，试着猜猜输出是什么。

这段代码将打印：

```
DatetimeIndex(['1970-01-31', '1970-02-28'], dtype='datetime64[ns]', freq='M')
```

这里有两点令人困惑：

*   `M` 是月频率。

*   第一个日期是 1 月 31 日，而不是 1 月 1 日。

让我们从 `M` 是月频率开始。你可能已经使用过臭名昭著的 `strftime` 或其表亲 `strptime` 来在日期时间和字符串之间进行转换。在那里，`M` 代表分钟：

```python
t = pd.Timestamp(2020, 5, 10, 14, 21, 30)
t.strftime('%H:%M')
```

我喜欢 Pandas 的一点是，它是目前文档最完善的开源包之一。但 Pandas 是一个庞大的库，有时很难找到你想要的东西。

如果你查看 `pandas.date_range` 文档，你会看到以下内容：

> freqstr 或 DateOffset，默认为 ‘D’
>
>     频率字符串可以有倍数，例如 ‘5H’。点击此处查看频率别名列表。

当你在网页上点击“此处”时，你会看到完整的 `DateOffset` 列表，并且会看到 `M` 代表月末频率。分钟频率是 `T` 或 `min`。

这解决了一个谜题，也给了我们一个提示，说明为什么我们看到的是 1 月 31 日而不是 1 月 1 日。记住在谜题 16 *Y3K* 中，我们看到时间 0，或纪元时间，是 1970 年 1 月 1 日。

```python
pd.Timestamp(0)
```

如果你跟踪 `pandas.date_range` 的代码，你会看到它将 `freq` 从 `str` 转换为 `pandas.DateOffset`。然后 `date_range` 将在 `start` 上使用 `pandas.DataOffset.apply`。从那里，它将为每个时间段添加偏移量。

让我们模拟一下：

```python
from pandas.tseries.frequencies import to_offset
start = pd.Timestamp(0)
offset = to_offset('M')
offset
t0 = offset.apply(start)
t0
t0 + offset
```

这就是我们在这个谜题输出中看到的内容。

请注意，频率不必是整数单位。以下代码将生成一个以五分钟为间隔的日期范围。

```python
pd.date_range(start=pd.Timestamp(0), periods=3, freq='5T')
```

### 延伸阅读

Python 文档中的 `strftime()` 和 `strptime()` 行为

[`docs.python.org/3/library/datetime.html#strftime-strptime-behavior`](http://docs.python.org/3/library/datetime.html#strftime-strptime-behavior)

Pandas 文档中的偏移别名

[`pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#timeseries-offset-aliases`](http://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#timeseries-offset-aliases)

Pandas 文档中的 `DateOffset`

[`pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#timeseries-offset-aliases`](http://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html#timeseries-offset-aliases)




# Pandas 文档中的时间序列/日期功能

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html)

[`pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)

## 谜题 21：分值是多少？

[`points.py`](http://media.pragprog.com/titles/d-pandas/code/points.py)

```python
import pandas as pd

df = pd.DataFrame([[1, 2], [3, 4]], columns=['x', 'y'])
print(df.to_csv())
```

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：

```
,x,y
0,1,2
1,3,4
```

![images/hline.png](img/hline.png)

那个包含 0 和 1 值的无名列是怎么回事？

`pandas.DataFrame` 文档说明：

> 数据结构还包含带标签的轴（行和列）。算术运算在行和列标签上对齐。可以将其视为 Series 对象的类字典容器。主要的 pandas 数据结构。

行的带标签轴称为索引。

当你将 `pandas.DataFrame` 转换为另一种格式（例如 CSV、SQL 等）时，默认情况下会添加索引。

使用 `index=False` 可以省略索引。

```python
In [1]: print(df.to_csv(index=False))
x,y
1,2
3,4
```

### 延伸阅读

Pandas 文档中的 `pandas.DataFrame.to_csv`

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_csv.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_csv.html)

Pandas 用户指南中的 IO 工具

[`pandas.pydata.org/pandas-docs/stable/user_guide/io.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/io.html)

维基百科上的逗号分隔值

[`en.wikipedia.org/wiki/Comma-separated_values`](http://en.wikipedia.org/wiki/Comma-separated_values)

## 谜题 22：给我找个电话亭

[`identities.py`](http://media.pragprog.com/titles/d-pandas/code/identities.py)

```python
import pandas as pd

df1 = pd.DataFrame({
    'id': [1, 2, 3],
    'name': ['Clark Kent', 'Diana Prince', 'Bruce Wayne'],
})

df2 = pd.DataFrame({
    'id': [2, 1, 4],
    'hero': ['Wonder Woman', 'Superman', 'Aquaman'],
})

df = pd.merge(df1, df2, on='id')
print(df)
```

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：

```
id name hero
0 1 Clark Kent Superman
1 2 Diana Prince Wonder Woman
```

![images/hline.png](img/hline.png)

`pandas.merge`^([[1]](#f_0036.xhtml_FOOTNOTE-1)) 接收一系列要合并的 `pandas.DataFrame` 和一个可选的用于合并的列。如果未提供该列，Pandas 将使用每个 DataFrame 的索引进行合并。

问题是，当一个合并列的值在另一个列中不存在时会发生什么？这个问题由来已久，根植于关系数据库及其连接^([[2]](#f_0036.xhtml_FOOTNOTE-2))操作符。有几种类型的连接。每种类型定义了不同的行为。Pandas 的 `merge` 函数也模拟了这些操作符。

查看 `pandas.merge` 文档，你会看到一个 `how` 参数：

> `how` {‘left’, ‘right’, ‘outer’, ‘inner’}, 默认 ‘inner’
>
> 要执行的合并类型。
>
> *   `left`：仅使用左框的键，类似于 SQL 左外连接；保留键的顺序。
> *   `right`：仅使用右框的键，类似于 SQL 右外连接；保留键的顺序。
> *   `outer`：使用两个框的键的并集，类似于 SQL 全外连接；按键的词典顺序排序。
> *   `inner`：使用两个框的键的交集，类似于 SQL 内连接；保留左键的顺序。

默认的合并类型是 `inner`，这意味着结果中只包含在左右两边都有键的行。

`merge` 按左框中键的顺序对行进行排序。谜题的输出展示了上述行为。

在输出中，你只看到超人和神奇女侠，它们在两个框中都有键。输出根据第一个框的顺序进行排序。

如果你交换传递给 `merge` 的框的顺序，你会看到不同的排序：

```python
In [1]: pd.merge(df2, df1)
Out[1]:
id hero name
0 2 Wonder Woman Diana Prince
1 1 Superman Clark Kent
```

如果你想包含所有行，请使用外连接。Pandas 将用 `NaN` 填充缺失值：

```python
In [2]: pd.merge(df1, df2, on='id', how='outer')
Out[2]:
id name hero
0 1 Clark Kent Superman
1 2 Diana Prince Wonder Woman
2 3 Bruce Wayne NaN
3 4 NaN Aquaman
```

`pandas.merge` 功能非常强大，可以让你连接不同的框。

数据集市中的一个常见情况是星型模式，其中你有一个包含数据的主框（称为事实表）和许多提供辅助数据的其他框。

例如，主框将包含带有客户 ID 的销售事件。如果你想按客户年龄分组，你需要首先将主框与一个包含每个客户 ID 对应年龄的客户框合并。在这种情况下，你将使用左连接。

### 延伸阅读

Pandas 文档中的合并、连接和串联

[`pandas.pydata.org/pandas-docs/stable/user_guide/merging.html`](http://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html)

维基百科上的连接 (SQL)

[`en.wikipedia.org/wiki/Join_(SQL)`](http://en.wikipedia.org/wiki/Join_(SQL))

维基百科上的数据集市

[`en.wikipedia.org/wiki/Data_mart`](http://en.wikipedia.org/wiki/Data_mart)

维基百科上的星型模式

[`en.wikipedia.org/wiki/Star_schema`](http://en.wikipedia.org/wiki/Star_schema)

## 谜题 23：命令链

[`by_ip.py`](http://media.pragprog.com/titles/d-pandas/code/by_ip.py)

```python
import pandas as pd

df = pd.DataFrame([
    ['133.43.96.45', pd.Timedelta('3s')],
    ['133.68.18.180', pd.Timedelta('2s')],
    ['133.43.96.45', pd.NaT],
    ['133.43.96.45', pd.Timedelta('4s')],
    ['133.43.96.45', pd.Timedelta('2s')],
], columns=['ip', 'duration'])

by_ip = (
    df['duration']
    .fillna(pd.Timedelta(seconds=1))
    .groupby(df['ip'])
    .sum()
)
print(by_ip)
```

### 猜测输出

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：

```
ip
133.43.96.45 00:00:10
133.68.18.180 00:00:02
Name: duration, dtype: timedelta64[ns]
```

![images/hline.png](img/hline.png)

这里令人惊讶的事实是，它是有效的 Python 代码。

Python 对空白的使用在编程语言中相当独特。有些人不喜欢它。我发现它使代码更具可读性。

Python 文档说

> 逻辑行是通过遵循显式或隐式的行连接规则，由一个或多个物理行构成的。

稍后又说

> 括号、方括号或花括号中的表达式可以跨多个物理行拆分，而无需使用反斜杠。




这意味着

*   `'a' 'b'` 是无效的。

*   `('a', 'b')` 是一个元组（`a, b` 也是一个元组）。

*   `('a' 'b')` 是字符串 `'ab'`。

你可以利用这种隐式行连接使代码更清晰，并对复杂操作进行方法链式调用。这就是我们在本示例中所做的。

`pandas.DataFrame` 有一个 `pipe` 方法，可用于链式调用。

在多行构造列表或元组时，你应该添加一个悬挂逗号（也称为尾随逗号或末尾逗号）。

```python
colors = [
    'red',
    'green',
    'blue',  # ← A dangling comma
]
```

这不仅能帮你避免错误，而且在代码审查时，如果你添加另一种颜色，也只会有一行代码变更。遗憾的是，并非所有语言或格式都允许使用悬挂逗号。我指的是你，JSON 和 SQL。

### 延伸阅读

*   Python 文档中的词法分析：[`docs.python.org/3/reference/lexical_analysis.html`](http://docs.python.org/3/reference/lexical_analysis.html)
*   Tom Augspurger 的《Modern Pandas》中的方法链式调用：[`tomaugspurger.github.io/method-chaining`](http://tomaugspurger.github.io/method-chaining)
*   Python 参考手册中的行结构：[`docs.python.org/3/reference/lexical_analysis.html#line-structure`](http://docs.python.org/3/reference/lexical_analysis.html#line-structure)
*   Python 风格指南（即 PEP 8）中何时使用尾随逗号：[`python.org/dev/peps/pep-0008/#when-to-use-trailing-commas`](http://python.org/dev/peps/pep-0008/#when-to-use-trailing-commas)
*   Python Wiki 上的元组语法：[`wiki.python.org/moin/TupleSyntax`](http://wiki.python.org/moin/TupleSyntax)
*   Dave Cheney 的“那个尾随逗号”：[`dave.cheney.net/2014/10/04/that-trailing-comma`](http://dave.cheney.net/2014/10/04/that-trailing-comma)

## 谜题 24：迟到的添加

[archer.py](http://media.pragprog.com/titles/d-pandas/code/archer.py)

```python
import pandas as pd

df = pd.DataFrame([
    ['Sterling', 83.4],
    ['Cheryl', 97.2],
    ['Lana', 13.2],
], columns=['name', 'sum'])
df.late_fee = 3.5
print(df)
```

**猜测输出**

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将打印：

```
   name   sum
0  Sterling  83.4
1  Cheryl    97.2
2  Lana      13.2
```

![images/hline.png](img/hline.png)

`late_fee` 列去哪儿了？

Python 的对象非常动态。你可以随心所欲地为大多数对象添加属性。

```python
In [1]: class Point:
   ...:     def __init__(self, x, y):
   ...:         self.x, self.y = x, y

In [2]: p = Point(1, 2)

In [3]: p.x, p.y
Out[3]: (1, 2)

In [4]: p.z = 3

In [5]: p.z
Out[5]: 3
```

Pandas 允许你通过方括号（例如 `df[name]`）和属性（例如 `df.name`）两种方式访问列。我建议始终使用方括号。原因之一是，正如我们所见，当你向 DataFrame 添加属性时，它不会被注册为新列。另一个原因是，CSV、JSON 和其他格式中的列名可能包含空格或其他不是有效 Python 标识符的字符，这意味着你无法通过属性访问来访问它们。`df.product id` 会失败，而 `df['product id']` 则可以工作。

最后一个原因是它会令人困惑：

```python
In [6]: df.sum
Out[6]:
<bound method DataFrame.sum of    name   sum
0  Sterling  83.4
1  Cheryl    97.2
2  Lana      13.2>
```

你得到的是 DataFrame 的 `sum` 方法，而不是 `sum` 列。此外：

```python
In [7]: df.late_fee
Out[7]: 3.5
```

你可能期望 `late_fee` 像其他列一样是一个 Series。

有时你想向 DataFrame 添加元数据，比如数据读取自哪个文件。

与其添加一个新属性，例如 `df.originating_file = '/path/to/sales.db'`，不如使用一个名为 `attrs` 的实验性属性来存储 DataFrame 中的元数据。

```python
In [8]: df.attrs['originating_file'] = '/path/to/sales.db'

In [9]: df.attrs
Out[9]: {'originating_file': '/path/to/sales.db'}
```

### 延伸阅读

*   Pandas 文档中的索引基础：[`pandas.pydata.org/docs/user_guide/indexing.html#basics`](http://pandas.pydata.org/docs/user_guide/indexing.html#basics)
*   Python 文档中的标识符和关键字：[`docs.python.org/3/reference/lexical_analysis.html#identifiers`](http://docs.python.org/3/reference/lexical_analysis.html#identifiers)
*   Pandas 文档中的 `DataFrame.attrs`：[`pandas.pydata.org/docs/reference/api/pandas.DataFrame.attrs.html#pandas.DataFrame.attrs`](http://pandas.pydata.org/docs/reference/api/pandas.DataFrame.attrs.html#pandas.DataFrame.attrs)

## 谜题 25：肇事逃逸

[hits.py](http://media.pragprog.com/titles/d-pandas/code/hits.py)

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect(':memory:')
conn.executescript('''
CREATE TABLE visits (day DATE, hits INTEGER);
INSERT INTO visits VALUES
    ('2020-07-01', 300),
    ('2020-07-02', 500),
    ('2020-07-03', 900);
''')

df = pd.read_sql('SELECT * FROM visits', conn)
print('time span:', df['day'].max() - df['day'].min())
```

**猜测输出**

![images/aside-icons/important.png](img/important.png) 在翻到下一页之前，试着猜猜输出是什么。

![images/hline.png](img/hline.png)

这段代码将引发一个 `TypeError`。

![images/hline.png](img/hline.png)

我喜欢 SQLite3。它是一个很棒的单文件数据库，我曾多次用它来传输数据。它被广泛使用且经过充分测试，能够处理海量数据（目前约 140 TB）。

然而，你需要知道如何使用它。

在示例代码中，我们创建了一个包含两列的 `visits` 表：

*   `day`，SQL `DATE` 类型
*   `hits`，SQL `INTEGER` 类型

从 SQL 类型到 Python（和 Pandas）类型的映射由用于访问数据库的 SQL 驱动程序定义。SQLite 与其他数据库有些不同。原生情况下，SQLite 只有数字和字符串作为类型，但它确实支持将列声明为 `DATE`、`TIME` 或 `TIMESTAMP` 类型。

如果你查看 `.dtypes`，就能看到这一点：

```python
In [1]: df.dtypes
Out[1]:
day     object
hits     int64
dtype: object
```

`day` 列的 `dtype` 是 `object`，在大多数情况下这意味着它是一个 `str`。当你执行 `df['day'].max() - df['day'].min()` 时，你是在减去两个字符串，这在 Python 中不是一个合法的操作。

你可以通过使用 `pandas.to_datetime` 函数，或者在 `read_sql` 的 `parse_dates` 参数中传递要转换的列名，将列转换为 Pandas 的 `Timestamp`。然而，你无论如何都需要知道哪些列是时间列。

更好的选择（在我看来）是使用 `sqlite3.connect` 中的 `detect_types` 参数。当你向 `sqlite3.connect` 传递 `PARSE_DECLTYPES` 时，它会将 `DATE`、`TIME` 和 `TIMESTAMP` 列转换为 Python 的 `datetime` 类型。`read_sql` 会将这些转换为 `pandas.Timestamp` 列。

以下是解决方案：

[hits_detect.py](http://media.pragprog.com/titles/d-pandas/code/hits_detect.py)

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect(
    ':memory:',
    detect_types=sqlite3.PARSE_DECLTYPES,
)
conn.executescript('''
CREATE TABLE visits (day DATE, hits INTEGER);
INSERT INTO visits VALUES
    ('2020-07-01', 300),
    ('2020-07-02', 500),
    ('2020-07-03', 900);
''')

df = pd.read_sql('SELECT * FROM visits', conn)
print('time span:', df['day'].max() - df['day'].min())
```



| ​  | ​ `('2020-07-03', 900);`​ |

| ​  | ​`'''`​) |

| ​  |  |

| ​  | `df = pd.read_sql('SELECT * FROM visits', conn)` |

| ​  | `print('time span:', df['day'].max() - df['day'].min())` |

### 延伸阅读

Pandas 文档中的 SQL 查询

[`pandas.pydata.org/pandas-docs/stable/user_guide/io.html#sql-queries`](http://pandas.pydata.org/pandas-docs/stable/user_guide/io.html#sql-queries)

Python 文档中的 SQLite 与 Python 类型

[`docs.python.org/3.8/library/sqlite3.html#sqlite-and-python-types`](http://docs.python.org/3.8/library/sqlite3.html#sqlite-and-python-types)

SQLite 的测试方式

[`sqlite.org/testing.html`](http://sqlite.org/testing.html)

Pandas 文档中的 `pandas.to_datetime`

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html`](http://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html)

Python 文档中的 `sqlite3.connect`

[`docs.python.org/3.8/library/sqlite3.html#sqlite3.connect`](http://docs.python.org/3.8/library/sqlite3.html#sqlite3.connect)

#### 脚注

[[1]](#f_0033.xhtml_FNPTR-1)

[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.merge.html#pandas.merge`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.merge.html#pandas.merge)

[[2]](#f_0033.xhtml_FNPTR-2)

[`en.wikipedia.org/wiki/Join_(SQL)`](https://en.wikipedia.org/wiki/Join_(SQL))

谢谢！

您喜欢这本书吗？请告诉我们。请花点时间通过 support@pragprog.com 给我们发送电子邮件，提供您的反馈。告诉我们您的故事，您就有机会赢得免费电子书。请使用主题行“Book Feedback”。

准备好阅读下一本精彩的 Pragmatic Bookshelf 书籍了吗？请访问 [`pragprog.com`](https://pragprog.com)，并使用优惠券代码 BUYANOTHER2021 在购买下一本电子书时节省 30%。

在禁止、限制或不受欢迎的地方无效。请勿在水边使用电子书。如果出现皮疹，请咨询医生。不适用于《The Pragmatic Programmer》电子书，因为它比 Pragmatic Bookshelf 本身还要古老。副作用可能包括知识和技能的提升、市场竞争力的增强以及深深的满足感。请定期增加剂量。

感谢您一如既往的支持，

The Pragmatic Bookshelf

![images/Coupon.png](img/Coupon.png)

## 您可能感兴趣的书籍…

*选择封面以获取更多信息*

### Python Brain Teasers

![](http://pragmaticprogrammer.com/titles/d-pybrain)

我们极客热爱谜题并乐于解决它们。Python 编程语言很简单，但像所有其他语言一样，它也有其独特之处。本书通过 30 个简单的 Python 程序，将这些独特之处作为教学机会，挑战您对 Python 的理解。这些谜题将帮助您避免错误，发现知识盲区，并提升您的技能。用这些谜题给您的同事留下深刻印象，或者只是在无聊的会议上消磨时间。谜题很有趣！

Miki Tebeka

(116 页) ISBN: 9781680509007 $18.95

### Go Brain Teasers

![](http://pragmaticprogrammer.com/titles/d-gobrain)

本书包含 25 个简短的程序，将挑战您对 Go 的理解。像任何大型项目一样，Go 开发者不得不做出一些有时看似令人惊讶的设计决策。本书将这些独特之处作为教学机会。通过理解您知识中的空白，您将提升自己的技能。其中一些谜题来自作者将 bug 发布到生产环境的经验，另一些则来自其他人犯的类似错误。谜题和谜语很有趣，学习如何解决它们可以教会您避免编程错误，甚至可能给您的同事和未来的雇主留下深刻印象。

Miki Tebeka

(110 页) ISBN: 9781680508994 $18.95

### Complex Network Analysis in Python

![](http://pragmaticprogrammer.com/titles/dzcnapy)

使用 Python 语言模块 networkx 构建、分析和可视化网络。网络分析是一个强大的工具，可以应用于各种数据集和场景。探索如何处理各种网络，包括社交网络、产品网络、时间网络、空间网络和语义网络。将几乎任何现实世界的数据转换为复杂网络——例如化妆品共同使用的推荐、复杂的对冲基金联系和在线友谊。分析和可视化网络，并根据您的分析做出商业决策。如果您是一位好奇的 Python 程序员、数据科学家，或者对自动化日常任务感兴趣的 CNA 专家，您的生产力将呈指数级增长。

Dmitry Zinoviev

(260 页) ISBN: 9781680502695 $35.95

### Intuitive Python

![](http://pragmaticprogrammer.com/titles/dmpython)

开发者使用 Python 来驱动他们的项目，因为它强调可读性、易用性，并且可以访问一套精心维护的包和工具。该语言本身在每次发布时都在不断改进：用 Python 编写代码充满了可能性。但要维护一个成功的 Python 项目，您需要的不仅仅是语言本身。您需要工具和直觉来帮助您充分利用可用的资源。将本书作为您的指南，帮助您磨练技能，打造一个经得起时间考验的 Python 项目。

David Muller

(140 页) ISBN: 9781680508239 $26.95

### Genetic Algorithms and Machine Learning for Programmers

![](http://pragmaticprogrammer.com/titles/fbmach)

自动驾驶汽车、自然语言识别和在线推荐引擎都得益于机器学习。现在您可以创建自己的遗传算法、受自然启发的群体、蒙特卡洛模拟、元胞自动机和聚类。学习如何测试您的 ML 代码，并深入探讨更高级的主题。如果您是一位渴望理解机器学习的初级到中级程序员，这本书适合您。

Frances Buontempo

(234 页) ISBN: 9781680506204 $45.95

### Programming Machine Learning

![](http://pragmaticprogrammer.com/titles/pplearn)

您已经决定学习机器学习——因为您正在找工作、开始一个新项目，或者只是觉得自动驾驶汽车很酷。但该从哪里开始呢？即使作为软件开发者，也容易感到畏惧。好消息是，它不必那么难。通过一行一行地编写代码来掌握机器学习，从简单的学习程序一直到真正的深度学习系统。通过分解来攻克难题，使其更容易理解，并通过实践来建立信心。

Paolo Perrotta

(340 页) ISBN: 9781680506600 $47.95

### Hands-on Rust

![](http://pragmaticprogrammer.com/titles/hwrust)

Rust 是一门令人兴奋的新编程语言，它结合了 C 的强大功能、内存安全、无畏并发和生产力提升——而学习它的最好方式莫过于制作游戏。本书的每一章都提供了从“Hello, World”到构建完整地牢探索游戏的实践项目。通过本书，您将学习到适用于其他引擎（包括 Unity 和 Unreal）的游戏开发技能。

Herbert Wolverson

(342 页) ISBN: 9781680508161 $47.95

### Python Testing with pytest, Second Edition

![](http://pragmaticprogrammer.com/titles/bopytest2)



使用 `pytest`——Python 最强大的测试框架，来测试各种规模的应用程序、包和库。`pytest` 能帮助你快速编写测试，并保持其可读性和可维护性。在这本全面修订的版本中，你将探索 `pytest` 的强大功能——简单的断言、fixtures、参数化、标记和插件——同时针对一个小型数据库应用程序创建简单的测试和测试套件。借助一个健壮而简单的 fixture 模型，使用 `pytest` 编写小型测试与扩展到复杂的功能测试一样简单。本书将向你展示如何做到这一点。

Brian Okken

(250 页) ISBN: 9781680508604 $45.95

### Kotlin 与 Android 开发：Jetpack 实战

![](http://pragmaticprogrammer.com/titles/mfjetpack)

使用 Kotlin 和 Jetpack 提供的丰富工具、库和最佳实践，以现代方式开始构建原生 Android 应用。学习如何使用 `Fragments` 创建高效、健壮的视图，并通过 `ViewModels` 在视图之间共享数据。使用 `Room` 快速持久化重要数据，并利用 Kotlin 避免 `NullPointerExceptions` 和 Java 冗长的表达式。你甚至可以使用 Kotlin 协程优雅地处理异步 Web 服务调用。遵循详细、分步的说明，在构建两个功能齐全的应用程序的过程中，实现所有这些以及更多功能。

Michael Fazio

(444 页) ISBN: 9781680508154 $49.95

### 学习编程（第三版）

![](http://pragmaticprogrammer.com/titles/ltp3)

学习如何为计算机编程比以往任何时候都更加容易。现在每个人都可以学习为自己编写程序——无需任何先前经验。Chris Pine 采用了一种全面但轻松愉快的方法，在最少的繁琐和麻烦中教你计算机编程的基础知识。无论你是对新的爱好还是新的职业感兴趣，这本书都是你通往编程世界的门户。

Chris Pine

(230 页) ISBN: 9781680508178 $45.95

### 实用编程（第三版）

![](http://pragmaticprogrammer.com/titles/gwpy3)

这本畅销编程入门书籍的新版经过数万名学生的课堂检验，适合任何想要理解计算机科学的人。学习设计、算法、测试和调试。通过 `Python 3.6`——一种在数百万设备中使用的语言——发现编程的基础知识。编写程序来解决现实世界的问题，并掌握生产高质量代码所需的一切。本版已更新，以使用 `Python 3.6` 中的新语言特性。

Paul Gries, Jennifer Campbell, Jason Montojo

(410 页) ISBN: 9781680502688 $49.95

### 现代 CSS：Tailwind 实战

![](http://pragmaticprogrammer.com/titles/tailwind)

`Tailwind CSS` 是一个令人兴奋的新 CSS 框架，它允许你通过组合简单的实用程序类来设计你的网站，从而创建复杂的效果。使用 `Tailwind`，你可以设置文本样式、在页面上移动元素、设计复杂的页面布局，并使你的设计适应从手机到宽屏显示器的各种设备。通过本书，你将学习如何利用 `Tailwind` 的灵活性和一致性，从排版的最小细节到网站的整体设计。

Noel Rappin

(90 页) ISBN: 9781680508185 $26.95

* * *
