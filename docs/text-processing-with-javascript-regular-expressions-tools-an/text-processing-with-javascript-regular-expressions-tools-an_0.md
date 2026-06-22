
![](img/cover.jpg)

![Pragmatic Bookshelf](img/cover.jpg "Pragmatic Bookshelf")

# 使用 JavaScript 进行文本处理

## 实现最佳性能的正则表达式、工具与技巧

### 作者：Faraz K. Kelhini

版本：P1.0（2023 年 12 月）

版权所有 © 2024 The Pragmatic Programmers, LLC。本书授权给购买者个人使用。我们未对本书进行版权保护，因为这会限制您将其用于自身目的的能力。请不要辜负这份信任——您可以在所有设备上使用本书，但请不要将此副本与团队其他成员、朋友共享，或通过文件共享服务传播。谢谢。

制造商和销售商用于区分其产品的许多名称已被声明为商标。当这些名称出现在本书中，并且 The Pragmatic Programmers, LLC 已知存在商标声明时，这些名称已以首字母大写或全大写形式印刷。The Pragmatic Starter Kit、The Pragmatic Programmer、Pragmatic Programming、Pragmatic Bookshelf 以及链接 *g* 设备是 The Pragmatic Programmers, LLC 的商标。

在本书的编写过程中，我们已采取一切预防措施。但是，对于因使用本书所含信息（包括程序清单）而可能产生的任何错误、遗漏或损害，出版商不承担任何责任。

## 关于 Pragmatic Bookshelf

Pragmatic Bookshelf 是一家敏捷出版公司。我们存在的目的是为了改善开发者的生活。我们通过创作及时、实用的书籍来实现这一目标，这些书籍由程序员为程序员而写。

我们的 Pragmatic 课程、研讨会和其他产品可以帮助您和您的团队创建更好的软件，并获得更多乐趣。欲了解更多信息以及最新的 Pragmatic 书籍，请访问我们的网站 [`pragprog.com`](http://pragprog.com)。

我们的电子书不包含任何数字版权管理（DRM），并且始终是无 DRM 的。我们开创了 Beta 书的概念，您可以在书籍仍在撰写时购买和阅读，并向作者提供反馈，以帮助为所有人创作更好的书籍。所有购买者均可获得的免费资源包括源代码下载（如适用）、勘误表和讨论论坛，所有这些都可在书籍主页 pragprog.com 上找到。我们致力于让您的生活更轻松。

### 新书公告

想了解我们的最新书籍、公告以及偶尔的特别优惠吗？只需在 [pragprog.com](https://pragprog.com) 上创建一个账户（只需一个电子邮件地址和密码），并选择复选框以接收新闻通讯。您也可以在 Twitter 上关注我们，账号为 @pragprog。

### 关于电子书格式

如果您直接从 [pragprog.com](https://pragprog.com) 购买，您将获得所有可用格式的电子书，且只需支付一次费用。您可以通过 Dropbox 在所有设备（包括 iPhone/iPad、Android、笔记本电脑等）之间同步您的电子书。在版本有效期内，您可以免费获得更新。当然，您也可以随时返回并重新下载您的书籍。从 Amazon Kindle 商店购买的电子书需遵守 Amazon 的政策。Amazon 文件格式的限制可能导致电子书在不同设备上显示不同。更多信息，请参阅我们的常见问题解答 [pragprog.com/#about-ebooks](https://pragprog.com/support/#about-ebooks)。要了解有关本书的更多信息并获取免费资源，请访问本书主页 [`pragprog.com/book/fkjavascript`](https://pragprog.com/book/fkjavascript)。

感谢您持续的支持，

Pragmatic Bookshelf

本书的制作团队包括：Dave Thomas（出版人）Janet Furlow（首席运营官）Tammy Coron（执行编辑）Margaret Eldridge（开发编辑）Vanya Wryter（文字编辑）Potomac Indexing, LLC（索引）Gilson Graphics（版式设计）

如需客户支持，请联系 support@pragprog.com。

如需国际版权事宜，请联系 rights@pragprog.com。

版权所有 © 2024, The Pragmatic Bookshelf。

## 《使用 JavaScript 进行文本处理》早期赞誉

处理正则表达式绝非“常规”之事。运用本书中的技巧和方法，将处理文本数据这项平凡而繁琐的任务，转变为一种可控甚至有趣的体验。

| → | Venkat Subramaniam 博士 |
| --- | --- |
|  | 获奖作家，Agile Developer, Inc. 创始人 |

像《使用 JavaScript 进行文本处理》这样的书很容易将全部篇幅都花在正则表达式上，但在这里，您还会发现大量关于 JavaScript 中那些朴素、常被忽视且计算成本较低的字符串方法的讨论和实用示例。无论您的文本处理任务是什么，本书都将为您指出合适的 API。即使对于那些可能不进行繁重文本处理的读者，本书对多字节字符集以及各种非西文字母（包括表情符号）的介绍也将大有裨益，其本身就是一个极其有用的资源。

| → | Karl Stolley |
| --- | --- |
|  | Web 开发者，《Programming WebRTC》作者 |

《使用 JavaScript 进行文本处理》充满了 JavaScript 的技巧、窍门和工具，涵盖了从密码验证、国际化到简单处理格式化数字等各种实用方法。Faraz 向您展示了可用于解决 JS 问题的内置函数，然后扩展到正则表达式，以应对您可能遇到的任何复杂情况。

| → | Michael Fazio |
| --- | --- |
|  | Albert 工程经理，《Kotlin and Android Development featuring Jetpack》作者 |

存在少数特定领域的语言，掌握它们能为软件开发者带来丰厚回报。对于 DevOps 工程师，关键的 DSL 是 bash；对于后端工程师，是 SQL；而对于前端和全栈工程师，则是正则表达式。精通其中任何一种语言都是一种超能力。《使用 JavaScript 进行文本处理》展示了如何驾驭 JavaScript 字符串类型的力量，深入探讨其各个方面。即使是拥有多年 JavaScript 经验的开发者，也会在本书中发现新知识。本书详细介绍了各种原生文本处理 API，细致展示了正则表达式技巧，并提供了富有洞察力的代码解释，值得每位前端开发者的书架上占有一席之地。

| → | Matt Frisbie |
| --- | --- |
|  | 《Professional JavaScript for Web Developers》作者 |

本书通过其全面的知识、丰富的实际示例和详细的解释，帮助读者掌握文本处理。我向任何想要学习并深入钻研《使用 JavaScript 进行文本处理》的人推荐此书。

| → | Bowen |
| --- | --- |
|  | Regex Vis 的创建者 |

## 致谢

编写一本编程书籍是一项协作努力，没有许多人的支持和专业知识，这是不可能完成的。

我衷心感谢 The Pragmatic Programmers 团队，他们相信本书的潜力，并提供了宝贵的指导和资源。他们的编辑团队和设计专业人士在塑造本书内容方面发挥了关键作用。特别感谢我的编辑 Margaret Eldridge，她对细节的细致关注对于识别和修正我写作中的疏漏至关重要。

非常感谢在出版前审阅本书的专家们，包括 Michael Fazio、Karl Stolley、Andy Lester、Trevor Burnham 和 Jason Montojo。这些优秀的开发者提供了非常有用的见解，确保本书达到了最高的准确性和清晰度标准。

同时，感谢 Venkat Subramaniam 博士、Matt Frisbie 和 Bowen，他们慷慨地为本书提供了鼓励和赞誉之词。

最后，感谢我的读者，感谢你们选择本书作为学习伙伴。你们对学习的热情和好奇心激励着我继续探索和分享知识。




感谢所有直接或间接为本项目做出贡献的人，感谢你们成为这个项目的一部分。你们的支持和贡献使这项工作真正变得有价值。

Faraz K. Kelhini

版权所有 © 2024, The Pragmatic Bookshelf.

# 前言

大多数流行的编程语言都支持正则表达式，这背后有一个很好的理由：正则表达式在文本处理方面功能极其强大。借助正则表达式，你可以大大减少原本需要数十行代码才能完成的复杂字符串解析任务所需的时间和精力。

但是，作为一名 JavaScript 开发者，你可能并不需要在每次处理文本时都立即编写正则表达式模式。JavaScript 已经提供了出色的内置工具，可以满足你许多文本处理需求。

在本书中，你将通过实际场景来探索何时以及如何使用每种工具。你将通过针对各种文本处理任务的食谱式示例，详细了解 JavaScript 正则表达式的工作原理。

请务必在阅读本书时实际输入并执行代码示例。有些示例可能看起来很简单，但阅读代码和自己能够编写代码之间存在着巨大的差异。

## 本书适合谁？

本书面向客户端和服务端程序员的需求。无论你是初学者还是高级程序员，本指南在处理文本数据时都将为你节省大量时间。我们将专注于使用 JavaScript 进行文本处理的实用方面——即每种技术旨在完成什么以及如何在你的程序中使用它。

有正则表达式经验的读者仍然会从本书中受益，因为它包含了关于 JavaScript 正则表达式风格以及最近引入的功能的丰富细节。读完本书，你将能够快速高效地解决许多复杂的验证、修改和搜索替换问题。

## 你应该知道什么

要使用本书，你应该已经了解基本的 JavaScript、HTML 和 CSS 语法。HTML 和 CSS 的使用将很少且相当基础，我将详细解释每个 JavaScript 示例。因此，即使你的知识有些生疏，你也能理解代码是如何工作的。

要运行示例，你需要一个支持最新版本 ECMAScript 标准（ECMAScript 是定义 JavaScript 规范的官方标准）的 JavaScript 环境。因此，无论你是在浏览器的控制台还是 Node.js 环境中运行示例，请确保你已安装最新版本的软件。

某些食谱使用仅在浏览器环境中可用的 API，例如 `fetch()`。因此，你只能在浏览器中运行这些食谱。我们会在必要时提醒你注意浏览器/环境支持的缺乏。

## 本书内容是什么？

我们将本书组织成一本食谱，以便你可以快速跳转到不同的食谱。但如果你从头到尾阅读本书，你将成为文本处理的大师。本书主要有三个部分：

*   第 1 部分包含使用 JavaScript 内置方法解决各种文本处理问题的食谱。

*   第 2 部分介绍了 JavaScript 的正则表达式风格，深入讨论了语法，并给出了各种使用示例。

*   第 3 部分提供了广泛的检索和修改任务的解决方案。这些食谱将为你成为正则表达式专家提供所需的帮助。

## 在线资源

要下载本书中使用的示例代码，请访问 Pragmatic Bookshelf 网站。^([[1]](#f_0009.xhtml_FOOTNOTE-1)) 你可以提交反馈和勘误条目，获取最新信息，并在本书的论坛页面上参与讨论。如果你正在阅读 PDF 格式的本书，你可以通过点击代码上方的小灰框来查看或下载特定示例。

#### 脚注

[[1]](#f_0009.xhtml_FNPTR-1)

[`pragprog.com/titles/fkjavascript/text-processing-with-javascript/#resources`](https://pragprog.com/titles/fkjavascript/text-processing-with-javascript/#resources)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 1 章

第一部分：使用 JavaScript 内置方法进行文本处理

许多人将正则表达式视为文本处理的圣杯——一种可以简化众多编程任务并为各种文本处理问题提供紧凑、有效解决方案的工具。但是，你是否应该将正则表达式强行应用到已经存在标准内置解决方案的情况中呢？

当然不应该。正则表达式可能很难正确掌握，而且很容易最终得到一个接受比预期更多输入的模式。代码协作也可能成为一个问题，因为正则表达式的晦涩性质可能会阻碍你的同事审查或调试你的代码。毕竟，没有人愿意花一周时间试图理解由神秘符号组成的二十行神秘字符串。

在本书的第一部分，我们将深入探讨一系列展示 JavaScript 内置字符串操作方法的小程序。你将发现每种方法旨在解决什么问题，并在此过程中了解在哪些情况下它们比正则表达式更可取。

| 食谱 1 | 使用 `typeof` 运算符确定值是否为字符串 |

### 任务

在 Javascript 中，你经常需要验证一个值是否为字符串。例如，在下一个食谱中，我们将构建一个在字符串中搜索多个单词的函数。在将值传递给函数之前，你需要检查它是否是字符串。任何其他数据类型，如数字或布尔值，都会导致你的函数抛出错误。

在本书中，你会反复看到这类函数，所以这是一个很好的起点。

### 解决方案

使用 `typeof` 运算符：

[part_1/determining_valid_strings/typeof_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_valid_strings/typeof_ex1.js)

```javascript
function isString(value) {
  return typeof value === "string";
}

isString(123); // → false
isString("abc"); // → true
```

`typeof` 运算符返回一个表示值类型的字符串。

### 讨论

在 JavaScript 中，你可以使用单引号、双引号或反引号创建字符串字面量：

[part_1/determining_valid_strings/typeof_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_valid_strings/typeof_ex2.js)

```javascript
let str1 = "string";
let str2 = 'string';
let str3 = `string`;
```

因此，用引号或反引号括起来的数字不再是数字，而是字符串。你也可以通过不带 `new` 关键字调用 `String()` 构造函数来创建字符串：

[part_1/determining_valid_strings/typeof_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_valid_strings/typeof_ex3.js)

```javascript
String(123); // → "123"
```

在字符串中，每个字符占据一个位置。索引 0 对应第一个字符，索引 1 对应第二个字符，依此类推。因此，要获取字符串中的第二个字符，你可以输入 `str[1]`：

[part_1/determining_valid_strings/typeof_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_valid_strings/typeof_ex4.js)

```javascript
let str = "string";

console.log(str[1]); // → t
```

接下来，我们将通过构建一个检查字符串是否包含单词列表的函数，开始我们进入 JavaScript 文本处理方法领域的旅程。

| 食谱 2 | 使用 `includes()` 检查字符串中的特定单词 |

### 任务




假设你正在构建一个在线烘焙店，并希望过滤消息，以便将它们路由到正确的面包师。你需要检查传入电子邮件中的字符串，以处理像“doughnut”和“donut”这样不同的拼写。你不能单独使用 `includes()` 方法，因为它只允许你查找单个单词。

### 解决方案

将要搜索的单词放入一个数组中。然后创建一个函数，该函数接受两个参数：要搜索的字符串和单词数组。在函数内部，搜索字符串中的每个单词，如果至少有一次搜索成功，则返回 true：

[part_1/checking_specific_words/includes_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/checking_specific_words/includes_ex1.js)

```javascript
const msg = "I'd like to order two donuts";
const words = ["doughnut", "donut"];

function hasSomeWords(str, arr) {
  return arr.some(el => str.includes(el));
}

hasSomeWords(msg, words); // → true
```

`some()` 方法在数组中至少有一个元素通过给定函数实现的测试时返回 true。在这种情况下，这意味着 `includes()` 首先搜索“doughnut”。由于字符串中没有这个词，该方法返回 false。第二次 `includes()` 搜索“donut”，这次它返回 true。因此，`some()` 的返回值将为 true。

### 讨论

ECMAScript 在 ES2015 中向语言添加了 `includes()`，使开发人员能够轻松确定一个字符串是否包含另一个字符串。`includes()` 的第二个参数是可选的，允许你指定开始搜索的位置。例如：

[part_1/checking_specific_words/includes_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/checking_specific_words/includes_ex2.js)

```javascript
const quote = "Sachertorte is a torte of Austrian origin.";

quote.includes("Sachertorte", 15); // → false
```

此代码从索引 15 开始搜索。因为从索引 15 开始没有单词与“Sachertorte”匹配，所以返回值为 false。

请记住，`includes()` 区分大小写。如果你在包含“SacherTorte”的字符串中搜索“Sachertorte”，结果为 false：

[part_1/checking_specific_words/includes_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/checking_specific_words/includes_ex3.js)

```javascript
const quote = "I'd like to order a SacherTorte.";
const word = "Sachertorte";

quote.includes(word); // → false
```

一些甜点可能有内部大写，因为它们由两个单词组成，例如 Dobostorta/DobosTorta、Leibnizkeks/LeibnizKeks 和 SacherTorte/Sachertorte。因此，在大多数情况下，你需要通过将字符串和关键字都转换为小写来执行不区分大小写的搜索，如下所示：

[part_1/checking_specific_words/includes_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/checking_specific_words/includes_ex4.js)

```javascript
const quote = "I'd like to order a SacherTorte.".toLowerCase();
const word = "Sachertorte".toLowerCase();

quote.includes(word); // → true
```

但是，如果你想检查一个字符串是否同时包含多个单词呢？在这种情况下，你应该使用 `every()` 方法。`every()` 与 `some()` 类似，因为它为数组的每个元素执行一个函数。但只有当数组中的每个项目都通过测试时，它才返回 true。以下是一个示例：

[part_1/checking_specific_words/includes_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/checking_specific_words/includes_ex5.js)

```javascript
const msg = "1 sachertorte, 3 pretzels, and 2 donuts please.";
const wordsArr1 = ["sachertorte", "donut"];
const wordsArr2 = ["sachertorte", "sourdough"];

function hasEveryWord(str, arr) {
  return arr.every(el => str.includes(el));
}

hasEveryWord(msg, wordsArr1); // → true
hasEveryWord(msg, wordsArr2); // → false
```

在这里，“sachertorte”和“donut”通过了测试，因为它们都存在于字符串中，但“sachertorte”和“sourdough”则不是这样。

尽管 `includes()` 旨在仅搜索单个单词，但稍加努力，你就可以利用它来搜索更多单词。但在查找也具有复合形式的单词时要小心。

如果你在“I’d like to order two pancakes”中搜索“cake”，`includes()` 会返回 true。如果你不希望发生这种情况，你应该使用一个称为单词边界的正则表达式标记。参见配方 25，使用单词边界 (\b) 仅查找整个单词。

| 配方 3 | 使用 `startsWith()` 和 `endsWith()` 匹配字符串的开头或结尾 |

### 任务

假设你有一个关于宠物护理的文章数据库，你的任务是汇编一份文章中回答的问题列表。假设文章以 Markdown 语言格式化，并且问题都在二级标题标签中（以 `##` 开头）。

你将如何编写代码来区分标题和普通句子？如果你想过滤那些是问题的标题，你会使用什么？你需要一个解决方案，让你可以检查字符串开头和结尾的字符。

### 解决方案

首先，我们将使用 `startsWith()` 方法来确定字符串是否以 `##` 开头：

[part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex1.js)

```javascript
const str1 = "## Why is chocolate bad for your dog?";
const str2 = "# 10 Amazing Dog Facts";
const searchStr = "##";

str1.startsWith(searchStr); // → true
str2.startsWith(searchStr); // → false
```

然后我们将使用 `endsWith()` 方法来检查字符串是否以问号结尾：

[part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex2.js)

```javascript
const str1 = "## Why is chocolate bad for your dog?";
const str2 = "## Best way to trim your dog's nails";
const searchStr = "?";

str1.endsWith(searchStr); // → true
str2.endsWith(searchStr); // → false
```

现在我们知道 `startsWith()` 和 `endsWith()` 产生了我们想要的结果，让我们创建一个同时执行这两个操作的函数：

[part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex3.js)

```javascript
function startsWithEndsWith(str, start, end) {
  if ((str.startsWith(start) === true) && (str.endsWith(end) === true)) {
    return true;
  } else {
    return false;
  }
}
```

我们也可以通过移除 `if` 语句来简化该函数。逻辑与 (`&&`) 运算符在 `startsWith()` 和 `endsWith()` 都返回 true 时返回 true，因此我们可以在单个语句中获得相同的结果：

[part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex4.js)

```javascript
function startsWithEndsWith(str, start, end) {
  return str.startsWith(start) && str.endsWith(end);
}
```



这段代码在测试包含单个句子的字符串时运行良好，但我们希望从文章中提取二级 Markdown 标题。因此，我们需要一种方法将文章的每一行传递给我们的函数。通过调用 `split("\n")` 在换行符处分割字符串，然后使用 `forEach()` 循环遍历生成的数组，并将每一行传递给 `startsWithEndsWith()`：

[part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex5.js)

```javascript
const str = `## Why is chocolate bad for your dog?
Some text ...
## Best way to trim your dog's nails
More text ...
## Are there human foods that are safe for dogs?
...`;

function startsWithEndsWith(str, start, end) {
  return str.startsWith(start) && str.endsWith(end);
}

str.split("\n").forEach(str => {
  if (startsWithEndsWith(str, "##", "?")) {
    console.log(str);
  };
});

// logs:
// → ## Why is chocolate bad for your dog?
// → ## Are there human foods that are safe for dogs?
```

成功！

| 浏览器兼容性 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 2022 年 3 月 15 日发布的 Safari 15.4 加入这场盛宴的时间比其他主流浏览器稍晚，因为它在其主要竞争对手已经采用 `at()` 之后才将其整合进来。为了与旧版浏览器保持向后兼容，你需要使用一个 polyfill。^([[2]](#f_0032.xhtml_FOOTNOTE-2)) 在 Node 环境中，你需要至少 16.6.0 版本的 Node。^([[3]](#f_0032.xhtml_FOOTNOTE-3)) |

### 讨论

在 JavaScript 中，完成一项任务通常有多种方法。作为程序员，你通常应该力求使用最高效的工具来完成工作。但你也应该考虑代码的可靠性和可读性，这在大多数项目中更为重要。

获取字符串最后一个字符的另一种方法是使用 `at()` 方法。它简洁且快速！但浏览器支持尚未完全到位，因此你可能会发现你的代码在旧版浏览器中无法运行。

使用 `at()`，你可以像这样检索字符串中某个位置的单个字符：

[part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex6.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/matching_with_startsWith_endsWith/startsWith_endsWith_ex6.js)

```javascript
const str = "Do dogs dream?";

str.at(-1); // → "?"
str.at(-2); // → "m"
```

当使用负数调用 `at()` 时，该方法从字符串末尾开始计数。因此，-1 获取最后一个字符，-2 获取倒数第二个字符，依此类推。

| 在数组上调用 at() |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 你也可以将 `at()` 与 JavaScript 数组一起使用。查看我在 Medium 上的文章以了解更多。^([[4]](#f_0032.xhtml_FOOTNOTE-4)) |

虽然 `startsWith()` 让你检查字符串开头的字符，但 `endsWith()` 让你确定字符串是否以特定字符结尾。如果你只想获取单个字符的值，那么 `at()` 是一个你可以使用的简洁替代方案，但请务必检查浏览器支持情况。

## 食谱 4 | 使用 slice() 从文本中提取列表

### 任务

假设你经营一家在线商店，销售数千种不同的服装。你的任务是让产品可以通过颜色进行搜索。问题在于，每种产品的可用颜色在产品描述中是以句子形式列出的。你需要一种方法来以编程方式查找并提取这些颜色，以构建一个可搜索的数据库。

因此，如果你有如下产品描述：

```
Feel confident in even the most unforeseen weather conditions with these
waterproof trail-running shoes helping you stay dry. Available in four new
colors: Velvet Brown, Black, Golden Moss, Medium Blue.
```

你想要提取颜色并将它们存储在一个数组中，如下所示：

```javascript
["Velvet Brown", "Black", "Golden Moss", "Medium Blue"]
```

你想要提取的列表也可能有不同的变体。项目之间可能使用正斜杠（`/`）而不是逗号。或者可能包含额外的词语，如“and”、“or”、“etc.”，而你不希望这些词出现在你的数组中。

在这个食谱中，我们首先构建一个函数来提取简单的列表，然后增强该函数以处理更复杂的列表。

### 解决方案

这个食谱涉及两个步骤：首先，找到包含颜色列表的句子；其次，提取每种颜色并将其存储在数组中。你可以使用 `indexOf()` 方法执行第一步。颜色列表在冒号（`:`）之后。使用 `indexOf()` 定位它，并将结果索引存储在一个常量中。接下来，定位冒号后面的第一个句点，并将索引存储在另一个常量中：

```javascript
const str = `Feel confident in even the most unforeseen weather conditions
 with these waterproof trail-running shoes helping you stay dry. Available
 in four new colors: Velvet Brown, Black, Golden Moss, Medium Blue.`;

const start = str.indexOf(":");
const end = str.indexOf(".", start);
```

现在，你有两个索引，标记了字符串中列表的开始和结束。将它们传递给 `slice()` 方法以提取列表：

```javascript
const list = str.slice(start + 2, end);
// "Velvet Brown, Black, Golden Moss, Medium Blue"
```

你传递给 `slice()` 的参数指定了要返回的字符串的起始和结束索引。为了偏移冒号和字符串开头的空格，将起始索引增加 2。结束索引告诉 `slice()` 提取到但不包括该索引处的字符，因此无需从中减去。

现在是第二步，你需要将逗号分隔的列表转换为数组。在 JavaScript 中有几种方法可以做到这一点。冗长的方法是在循环中查找逗号并将每个项目添加到数组中。更直接的方法是使用 `split()` 方法。使用 `split()`，你可以定义字符串中每个分割应该发生的位置，并快速获得一个项目数组：

```javascript
const colors = list.split(", ");

console.log(colors);
// → [ "Velvet Brown", "Black", "Golden Moss", "Medium Blue" ]
```

在这段代码中，你告诉 `split()` 使用逗号后跟一个空格作为分隔符。结果是一个颜色数组，没有额外的空格或逗号需要担心。

以下是最终代码，将其组合在一个函数中以便你可以重用：

[part_1/extracting_lists/slice_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/extracting_lists/slice_ex1.js)

```javascript
const str = `Feel confident in even the most unforeseen weather conditions
 with these waterproof trail-running shoes helping you stay dry. Available
 in four new colors: Velvet Brown, Black, Golden Moss, Medium Blue.`;

function extractList(str) {
  const start = str.indexOf(":");
  const end = str.indexOf(".", start);
  const list = str.slice(start + 2, end);

  return list.split(", ");
}

extractList(str);
// → [ "Velvet Brown", "Black", "Golden Moss", "Medium Blue" ]
```

### 讨论



如果你要提取的列表包含额外的词语，例如“and”、“or”、“etc.”，或者使用正斜杠（`/`）而非逗号，那么你需要一个更高级的函数。你可能不会在产品的可用颜色选项列表中找到“etc.”，但我们在此包含它，以便你在需要时能从其他类型的列表中将其移除。

考虑这个示例：

[part_1/extracting_lists/slice_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/extracting_lists/slice_ex2.js)

```javascript
function extractList(str) {
  const start = str.indexOf(":");
  const end = str.indexOf(".", start);
  const list = str.slice(start + 2, end);

  return list.split(", ");
}

extractList("Available in three colors: red, black, and blue.");
// → [ "red", "black", "and blue" ]

extractList("Available colors: Red/Black/Blue.");
// → "Red/Black/Blue"

extractList("Available colors: Red, Black, Blue, etc.");
// → [ "Red", "Black", "Blue", "etc" ]
```

这个函数无法正确处理此类列表。让我们来修改它！你首先需要检查列表是使用逗号还是正斜杠：

```javascript
list.includes(",") ? list.split(", ") : list.split('/');
```

`includes()` 方法检查列表是否包含逗号。如果包含，它返回 `true`，三元运算符执行 `list.split(", ")`。如果不包含，运算符执行 `list.split("/")`。

接下来，从结果数组中移除“etc”：

```javascript
arr.at(-1) === "etc" ? arr.pop() : null;
```

`at(-1)` 获取数组的最后一项。如果其值为“etc”，`pop()` 将其移除。你也可以在这里使用 `filter()`，但由于“etc”通常是数组的最后一项，只检查最后一项的值效率更高。

> **浏览器兼容性**
>
> 较旧的浏览器不支持 `at()` 方法。为确保你的应用能被使用较旧浏览器的用户访问，你应该使用一个 polyfill。^([[5]](#f_0032.xhtml_FOOTNOTE-5)) 在 Node 环境中，你需要至少 16.6.0 版本的 Node。^([[6]](#f_0032.xhtml_FOOTNOTE-6))

要移除“and”/“or”，你可以使用 `map()`，如下所示：

```javascript
return arr.map(word => {
  if (word.startsWith("and ")) {
    return word.slice(4);
  } else if (word.startsWith("or ")) {
    return word.slice(3);
  } else {
    return word;
  }
});
```

当你调用 `map()` 时，它会对数组中的每个元素执行一个函数。使用 `startsWith()` 方法检查某项开头是否有额外的“and”或“or”，并用 `slice()` 将其移除。

你修改后的函数应该如下所示：

[part_1/extracting_lists/slice_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/extracting_lists/slice_ex3.js)

```javascript
function extractList(str) {
  const start = str.indexOf(":");
  const end = str.indexOf(".", start);
  const list = str.slice(start + 2, end);

  // 按逗号或正斜杠分割字符串
  const arr = list.includes(",") ? list.split(", ") : list.split("/");

  // 移除 "etc"
  arr.at(-1) === "etc" ? arr.pop() : null;

  // 移除 and/or
  return arr.map(word => {
    if (word.startsWith("and ")) {
      return word.slice(4);
    } else if (word.startsWith("or ")) {
      return word.slice(3);
    } else {
      return word;
    }
  });
}

extractList("Available in three colors: red, black, and blue.");
// → [ "Red", "Black", "Blue" ]

extractList("Available colors: Red/Black/Blue.");
// → [ "Red", "Black", "Blue" ]

extractList("Available colors: Red, Black, Blue, etc.");
// → [ "Red", "Black", "Blue" ]
```

你可能想知道为什么不使用 `replaceAll()` 在将文本分割成数组之前移除任何“and”、“or”、“etc.”。这是因为可能存在包含这些字母的颜色名称，例如“Macaroni and Cheese”（是的，这是一个颜色名称）。

利用 `slice()` 方法提取字符串或数组的一部分。第二个参数是可选的：省略它以获取字符串的其余部分。当你需要将字符串分割成子字符串数组时使用 `split()`，最后，使用 `map()` 过滤掉结果数组中任何不需要的部分。

## 食谱 5：使用 Canvas 元素将颜色名称转换为十六进制值

### 任务

假设你正在开发一个使用十六进制（hex）颜色代码的绘图应用。你想提供一个字段，让用户输入颜色名称，然后自动将其转换为对应的十六进制值。

你需要一个将颜色转换为其十六进制表示的解决方案。

### 解决方案

创建一个临时的 HTML canvas 元素，获取其 2D 上下文，并使用 `fillStyle` 属性来转换颜色：

[part_1/converting_color_to_hex/color_to_hex_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/converting_color_to_hex/color_to_hex_ex1.js)

```javascript
function convertColorToHex(color) {
  const canvas = document.createElement("canvas");
  const ctx = canvas.getContext("2d");
  ctx.fillStyle = color;
  return ctx.fillStyle.toUpperCase();
}

convertColorToHex("Khaki"); // → "#F0E68C"
```

这个函数接受一个包含网页颜色名称的字符串，并将其转换为对应的十六进制值。

### 讨论

十六进制表示法在程序和网页开发中常用于指定颜色，因为它提供了一种紧凑高效的方式来表示广泛的色彩范围。

在十六进制表示法中，颜色由红、绿、蓝（RGB）值的组合构成，每个值由一个两位数的十六进制数（00 到 FF）表示，前两位数字代表红色的强度，接下来的两位代表绿色的强度，最后两位代表蓝色的强度。例如，颜色白色由十六进制代码 `#FFFFFF` 表示，其所有三种颜色的值均为最大值。

在这个解决方案中，我们定义了一个函数，它接受一个名为 `color` 的参数，该参数应该是一个表示颜色的字符串。在函数内部，我们使用 `document.createElement()` 方法创建一个新的 HTML canvas 元素。此方法根据作为参数提供的标签名创建一个 HTML 元素。在这种情况下，我们使用标签名“canvas”来创建一个 canvas 元素。

接下来，我们使用 `getContext()` 方法为 canvas 创建一个上下文对象。我们通过传递“2d”作为参数来指定上下文对象应为二维 canvas。然后，我们将上下文对象的 `fillStyle` 属性设置为传递给函数的参数。这设置了用于填充 canvas 上绘制的任何形状的颜色。

现在我们可以读取上下文对象的 `fillStyle` 属性来获取颜色的十六进制值。当我们用参数 `Khaki` 调用该函数时，它将创建一个 canvas 元素，将 `fillStyle` 设置为 `Khaki`，并返回颜色的十六进制值 `#F0E68C`。请注意，此函数实际上并未在 canvas 上绘制任何内容——它只是创建了 canvas 元素并设置了 `fillStyle`。



在从函数返回十六进制值之前，我们使用了 `toUpperCase()` 方法将十六进制字母转换为大写。在 JavaScript 和 CSS 中，十六进制颜色可以使用大写或小写字母书写。大写和小写十六进制字母代表相同的值。

但是，通常的做法是使用大写字母表示十六进制颜色，因为这样可以使代码更易于阅读，并与代码中的其他文本区分开来。最终，选择哪种样式取决于个人偏好或风格指南。

通过将颜色名称转换为十六进制表示法，我们可以以一种可以在不同软件平台和设备上使用的方式来指定颜色。维基百科上提供了网络颜色及其十六进制等效值的列表。^([[7]](#f_0032.xhtml_FOOTNOTE-7))

| 配方 6 | 为十六进制颜色添加透明度 |

### 任务

假设你想为应用程序的某些元素添加一个半透明的覆盖层。例如，你可能有一个提示，要求读者在继续之前登录，并且你可能想在提示周围包含一个半透明的白色，以模糊页面的其余部分。

如果你使用普通的十六进制颜色，覆盖层将完全遮挡其下方的内容。如果你使用 CSS `opacity`，它将设置整个元素的不透明度，包括其内容。

你需要一个解决方案，让你能够为十六进制颜色添加透明度。

### 解决方案

编写一个函数，该函数接受一个十六进制值和一个百分比作为输入参数。该函数应将百分比转换为十六进制值，然后将其添加到原始十六进制值中：

[part_1/adding_transparency_to_hex/adding_transparency_to_hex_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/adding_transparency_to_hex/adding_transparency_to_hex_ex1.js)

```javascript
function addAlphaToHex(hex, percent) {
  const decimal = percent / 100;
  const rgb = Math.round(decimal * 255);
  const alpha = rgb.toString(16).toUpperCase();

  if (alpha.length === 1) {
    alpha = "0" + alpha;
  }

  return hex + alpha;
}

addAlphaToHex("#FFFFFF", 70); // → "#FFFFFFB3"
```

此函数返回一个包含 alpha 级别的八字符十六进制值。在这种情况下，返回值是一个具有 70% 不透明度的白色十六进制颜色（`#FFFFFFB3`）。

### 讨论

以前，开发人员必须将十六进制颜色转换为 RGBA 或 HSLA 颜色值来设置不透明度。这种转换是必要的，因为 RGBA 或 HSLA 值中的 alpha 通道可用于确定不透明度级别。然而，随着 CSS 颜色模块第 4 级的引入，通过添加新的四字符（`#rgba`）和八字符（`#rrggbbaa`）十六进制表示法（包含 alpha 级别），这个问题已经得到解决。因此，开发人员不再需要将十六进制颜色转换为其他格式来设置不透明度。

表示法中的 `rr`、`gg`、`bb` 和 `aa` 分别代表红色、绿色、蓝色和 alpha 分量的十六进制值，范围从 `00` 到 `FF`。alpha 值决定颜色的不透明度，`00` 代表完全透明的颜色，`FF` 代表完全不透明的颜色。例如，颜色 `#FF0000FF` 是完全不透明的红色，而颜色 `#FF000000` 是完全透明的红色。

我们的函数 `addAlphaToHex()` 接受两个参数：`hex` 和 `percent`。该函数的目的是将百分比值转换为其对应的十六进制表示，并将其作为 alpha 值附加到给定的十六进制值后。在函数内部，我们首先通过将百分比除以 100 来计算其小数值。然后我们将得到的小数乘以 255，并使用 `Math.round()` 对结果进行四舍五入，以获得一个 RGB 值。

接下来，我们使用基数为 16（即十六进制）的 `toString()` 方法将 RGB 值转换为十六进制字符串。然后我们使用 `toUpperCase()` 方法将字符串转换为大写。之后，我们检查十六进制字符串是否只有一个字符长。如果是，我们使用字符串连接运算符（`+`）添加一个前导零，使其长度为两个字符。最后，我们返回原始值参数与 alpha 十六进制值连接后的结果。

如果你想让你的 JavaScript 代码尽可能紧凑，可以使用以下版本：

[part_1/adding_transparency_to_hex/adding_transparency_to_hex_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/adding_transparency_to_hex/adding_transparency_to_hex_ex2.js)

```javascript
function addAlphaToHex(hex, percent) {
  const alpha = Math.round(percent / 100 * 255).toString(16)
    .toUpperCase().padStart(2, "0");
  return hex + alpha;
}

addAlphaToHex("#FFFFFF", 70); // → "#FFFFFFB3"
```

此版本将 `rgb` 和 `alpha` 常量合并为一行，并使用 `padStart()` 在必要时添加前导零。`padStart()` 的第一个参数定义了给定字符串填充后的结果字符串长度，因此 `padStart(2, "0")` 确保十六进制字符串始终为两个字符长。

如果你想以不同格式查看颜色，可以使用 Chrome/Edge 开发者工具。打开开发者工具面板，导航到样式部分，找到你要检查的颜色。然后，点击颜色左侧的方框直接调整其值：

![images/src/adding_transparency_to_hex/hex.png](img/hex.png)

你也可以按住 Shift 键并点击方框，在不同格式选项之间切换，值会自动转换。

| 配方 7 | 使用 `DOMParser()` 从文本中移除 HTML 标签 |

### 任务

假设你编写了一个网络爬虫来从网络上收集新闻。你抓取的文本可能包含不需要的 HTML 元素，如 `<span>`、`<img>`、`<a>` 等。

更糟糕的是，它可能包含注入的 JavaScript 代码，一旦你将其放到你的网站上，这些代码就会自动执行。你需要的是一个函数，可以安全地从文本中移除所有不需要的元素。

### 解决方案

使用 `DOMParser()` 接口的 `parseFromString()` 方法来解析字符串。一旦你解析了字符串，你就可以使用 `textContent` 属性来获取不含任何额外 HTML 标签的文本：

[part_1/removing_html_tags/DOMParser_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/removing_html_tags/DOMParser_ex1.js)

```javascript
function stripHTML(html){
  const doc = new DOMParser().parseFromString(html, "text/html");
  return doc.body.textContent || "";
}

const rawText = '<a href="">Fed</a> Signals<img src="n.png"> Smaller Rises';

stripHTML(rawText); // → "Fed Signals Smaller Rises"
```

`DOMParser` 接口允许你将字符串中的 XML 或 HTML 代码解析为 DOM 文档。在这种情况下，你想解析 HTML，因此你将 `text/html` 作为第二个参数传递。结果是一个 `HTMLDocument`，你可以使用 `textContent` 提取其文本。

| Node 中的 `DOMParser()` |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | `DOMParser()` 接口在 Node 环境中不可用。 |

### 讨论

`textContent` 属性在所有文本和元素节点上都可用。那么，为什么要在页面上创建一个临时元素并获取其 `textContent` 时解析 HTML 呢？考虑这个例子：

[part_1/removing_html_tags/DOMParser_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/removing_html_tags/DOMParser_ex2.js)

```javascript
// 不要使用这个
function stripHTML(html) {
  const tmp = document.createElement("DIV");
  tmp.innerHTML = html;
  return tmp.textContent || "";
}

const rawText = '<a href="">Fed</a> Signals<img src="n.png"> Smaller Rises';
```




### 任务

假设你想在网站上发布包含 HTML 标记的编程教程。但你遇到了一个问题：网页浏览器会解释你示例中的 HTML 标签，而不是将它们显示出来。这是因为浏览器假定你使用这些标签来构建网页结构。

你需要以一种能防止浏览器解释这些标记的方式来表示它们。

### 解决方案

使用 `replaceAll()` 方法将 HTML 标签的组成部分替换为实体：

```javascript
function escapeHTML(str) {
  return str
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&apos;');
}

escapeHTML('<a href="test.htm">foo</a>');
// → "&lt;a href=&quot;test.htm&quot;&gt;foo&lt;/a&gt;"
```

`replaceAll()` 允许你替换字符串中所有匹配的模式。每次调用它都会返回一个新字符串，因此你可以链式调用多个 `replaceAll()` 方法，在单条语句中替换多个模式。

### 讨论

通过使用 HTML 实体，我们可以显示某些字符，否则这些字符会被网页浏览器解释为 HTML 代码。下表列出了这些字符及其对应的 HTML 实体：

| 字符 | 实体 |
| --- | --- |
| & | &amp; |
| < | &lt; |
| > | &gt; |
| " | &quot; |
| ' | &apos; |

请记住，HTML 实体是区分大小写的，因此 `&amp;` 和 `&AMP;` 不是同一个实体。

HTML 实体有两种类型：命名实体和数字实体。命名实体由一个用和号 (`&`) 和分号 (`;`) 括起来的字母字符串表示。另一方面，数字实体由一个和号 (`&`)、一个井号 (`#`)、一个十进制或十六进制代码，最后以分号 (`;`) 结尾。

下表将上表中的命名实体转换为对应的数字实体：

| 字符 | 实体 |
| --- | --- |
| & | &#38; |
| < | &#60; |
| > | &#62; |
| " | &#34; |
| ' | &#39; |

你可以在 HTML 文档中使用命名实体和数字实体来显示特殊字符。但通常更倾向于使用命名实体，因为它们更具可读性且更容易记忆。

除了显示具有特殊含义的字符外，HTML 实体对于显示使用标准键盘难以输入的字符也很有用，例如外语字符、数学符号或表情符号。通过使用 HTML 实体，我们可以确保这些字符在网页上正确显示。

### 任务

假设你有一个显示统计数据和比分的体育应用。你有两个对象，并希望找到同时存在于两个对象中的属性。你的第一个对象包含赢得过 FIFA 世界杯的国家队列表以及总获胜次数。你的第二个对象包含关于 UEFA 欧洲足球锦标赛的类似信息。

你想创建一个 HTML 表格，列出两个对象的交集，即在两项赛事中都至少赢得过一次冠军的球队表格。

### 解决方案

第一步是创建一个 HTML 表格。你可以将此任务委托给 JavaScript，但为了简单起见，我们先有一个 HTML 结构，然后使用 JavaScript 将信息插入表格：

```html
<table id="national_teams">
  <thead>
    <tr>
      <th>Country</th>
      <th>UEFA Wins</th>
      <th>FIFA Wins</th>
    </tr>
  </thead>
  <tbody></tbody>
</table>
```

现在创建两个对象：一个用于 FIFA 冠军，一个用于 UEFA 冠军，如下所示：

```javascript
const FIFAChamps = {
  "Brazil": 5,
  "Germany": 4,
  "Italy": 4,
  "Argentina": 2,
  "France": 2,
  "Uruguay": 2,
  "Spain": 1,
  "England": 1
};

const UEFAChamps = {
  "Germany": 3,
  "Spain": 3,
  "Italy": 2,
  "France": 2,
  "Russia": 1,
  "Czech Republic": 1,
  "Portugal": 1,
  "Netherlands": 1,
  "Denmark": 1,
  "Greece": 1
};
```

要执行交集操作，首先使用 `Object.keys()` 获取第一个对象的键，然后使用 `filter()` 检查哪些键存在于第二个对象中：

```javascript
function getIntersection(obj1, obj2) {
  return Object.keys(obj1).filter(key => {
    return key in obj2;
  });
}

// 此常量将包含交集键的数组
const intersection = getIntersection(FIFAChamps, UEFAChamps);

// 获取表格主体的引用
const tbody = document.querySelector("#national_teams tbody");

intersection.forEach(elem => {
  const row = tbody.insertRow();
  const cell1 = row.insertCell(0);
  const cell2 = row.insertCell(1);
  const cell3 = row.insertCell(2);
  cell1.textContent = elem;
  cell2.textContent = UEFAChamps[elem];
  cell3.textContent = FIFAChamps[elem];
});
```

一旦你获得了两个对象的交集，就遍历这些属性，并在每次循环中，分别将球队、UEFA 胜场和 FIFA 胜场插入到第一、第二和第三个单元格中。这里我们使用了 JavaScript 的内置方法，包括 `insertRow()` 和 `insertCell()`，来创建表格行和单元格，但你也可以使用字符串字面量。应用一些基本 CSS 样式后的结果如下：

![images/filter_ex1.png](img/filter_ex1.png)

该表格仅列出了同时存在于两个对象中的国家。

### 讨论




`filter()` 方法接受一个函数作为参数，并为数组的每个元素执行该函数——类似于 `forEach()` 和 `map()`。你提供的函数应该是一个谓词（一个返回 `true` 或 `false` 的函数）。只有当你的谓词返回值为 `true` 时，`filter()` 才会将该元素添加到结果数组中。

在 JavaScript 中使用 `filter()` 方法时，重要的是要记住它会跳过数组中的任何缺失元素。例如，如果你有一个存在空隙的数组，如 `[0, 1, , , 4, , 6]`，你可以利用 `filter()` 来移除缺失的元素，如下所示：

```javascript
const sparseArr = [0, 1, , , 4, , 6];
sparseArr.filter(() => true); // → [ 0, 1, 4, 6 ]
```

这里我们使用了一个始终返回 `true` 的箭头函数。由于 `filter()` 会跳过空隙，新数组将不再是稀疏的。

如果你的数组还包含 `undefined` 和 `null` 元素，你也可以用 `filter()` 移除它们：

```javascript
const sparseArr = [0, 1, , null, 4, undefined, 6];
sparseArr.filter(x => x !== undefined && x !== null); // → [ 0, 1, 4, 6 ]
```

在这段代码中，我们使用严格不等运算符 (`!==`)，仅当元素不是 `null` 或 `undefined` 时才返回 `true`。

在考虑性能优化时，你应该考虑对象的大小以及需要获取它们交集的次数。如果你的第一个对象有 1000 个属性，第二个对象有 50 个属性，那么如果你获取属性较少的对象的键，然后应用过滤器，而不是反过来，你的代码运行速度会更快。

考虑到这一点，让我们重写我们的交集函数：

```javascript
function getIntersection(obj1, obj2) {
  const k1 = Object.keys(obj1);
  const k2 = Object.keys(obj2);
  const [first, next] = k1.length > k2.length ? [k2, obj1] : [k1, obj2];
  return first.filter(key => key in next);
}
```

注意我们如何在解构赋值的右侧使用三元运算符来比较对象的长度，并将属性较少的对象赋值给 `first`（第 4 行）。解构使我们能够使用类似于数组字面量的语法提取值并将其赋值给变量。赋值的右侧是要被解构的数据。左侧是将接收数据的变量。

我们的函数现在在处理大数组时运行得更快。但是，请记住，这种微优化仅对性能关键型应用程序有帮助。在大多数情况下，使用本配方中的原始解决方案就足够了。

## 配方 10：从数组的数组生成 HTML 表格

### 任务

假设你的任务是生成存储在数组的数组中的数据的报告或摘要。例如，你可能需要从如下数组中创建公司多个财务季度的业绩指标摘要：

```javascript
const data = [
  ["Quarter", "Revenue", "Eps"],
  ["Q1 FY22", 45962, 2.71],
  ["Q2 FY22", 44845, 2.71],
  ["Q3 FY22", 46151, 2.03],
  ["Q4 FY22", 46822, 2.11],
  ["Q1 FY23", 45215, 2.64]
];
```

你的目标是将数组转换为 HTML 表格，以便以结构化和有组织的格式呈现数据。

### 解决方案

使用以下函数：

```javascript
const data = [
  ["Quarter", "Revenue", "Eps"],
  ["Q1 FY22", 45962, 2.71],
  ["Q2 FY22", 44845, 2.71],
  ["Q3 FY22", 46151, 2.03],
  ["Q4 FY22", 46822, 2.11],
  ["Q1 FY23", 45215, 2.64]
];

function createTable(data) {
  const table = document.createElement("table");
  const thead = table.createTHead();
  const tbody = table.createTBody();
  const headerRow = thead.insertRow();

  // 创建表头
  data[0].forEach(item => {
    const th = document.createElement("th");
    th.innerText = item;
    headerRow.appendChild(th);
  });

  // 创建表体
  data.slice(1).forEach(rowData => {
    const row = tbody.insertRow();
    rowData.forEach(item => {
      const cell = row.insertCell();
      cell.innerText = item;
    });
  });

  document.body.appendChild(table);
}

createTable(data);
```

`createTable()` 函数接受一个数组的数组作为参数，并使用数据创建一个 HTML 表格。以下是应用一些基本样式后的输出：

![images/generating_html_table_v1.png](img/generating_html_table_v1.png)

### 讨论

我们首先使用 `createElement()` 方法创建一个 HTML 表格元素。然后我们再创建三个元素：一个 `thead` 元素（用于容纳表头行）、一个 `tbody` 元素（用于容纳表体行）和一个行元素（用于容纳 `thead` 数据）。

在这个配方中，我们假设表格的列标题包含在 `data` 数组的第一个子数组中。因此，我们遍历第一个子数组中的每个项目，使用 `createElement()` 方法创建一个新的 `th` 元素，将 `th` 元素的 `innerText` 属性设置为当前项目，并将 `th` 元素附加到先前创建的表头行。

创建表头行后，我们接着遍历 `data` 数组的每个子数组，除了第一个（换句话说，除了表头行之外的所有数据行）。我们使用 `slice()` 方法将第一个子数组单独放置。对于每一行，我们在 `tbody` 元素内创建一个新的 `tr` 元素，并遍历 `rowData` 中的每个项目，为每个项目创建一个新的 `td` 元素，并将其 `innerText` 属性设置为当前项目。

最后，我们使用 `appendChild()` 方法将整个表格元素（包括表头和表体行）附加到 HTML 文档的 body 中。请确保修改这一行，将数据附加到你想要的元素。

如果你有一个数组中的数据想要在网页上以表格格式显示，将其转换为 HTML 表格可以使用户更容易阅读和理解。

## 配方 11：从对象的数组生成 HTML 表格

### 任务

假设你的任务是生成存储在如下对象数组中的数据的报告：

```javascript
const data = [
  {quarter: "Q1 FY22", revenue: 45962, netIncome: 20820, eps: 2.71},
  {quarter: "Q2 FY22", revenue: 44845, netIncome: 20610, eps: 2.71},
  {quarter: "Q3 FY22", revenue: 46151, netIncome: 16027, eps: 2.03},
  {quarter: "Q4 FY22", revenue: 46822, netIncome: 16244, eps: 2.11},
  {quarter: "Q1 FY23", revenue: 45215, netIncome: 20256, eps: 2.64}
];
```

在上一个配方中，你使用数组的数组创建了一个表格。但是，对于这个配方，数据存储在对象的数组中。这意味着你需要使用略有不同的方法来生成表格。

### 解决方案

使用以下函数：

```javascript
const data = [
  {quarter: "Q1 FY22", revenue: 45962, netIncome: 20820, eps: 2.71},
  {quarter: "Q2 FY22", revenue: 44845, netIncome: 20610, eps: 2.71},
  {quarter: "Q3 FY22", revenue: 46151, netIncome: 16027, eps: 2.03},
  {quarter: "Q4 FY22", revenue: 46822, netIncome: 16244, eps: 2.11},
```




### 生成 HTML 表格

```javascript
const data = [
  {quarter: "Q1 FY23", revenue: 45215, netIncome: 20256, eps: 2.64}
];

const headers = [
  "Quarter",
  "Revenue (in millions of US dollars)",
  "Net Income (in millions of US dollars)",
  "Earnings per Share (EPS)"
];

function createTable(data, headers) {
  const table = document.createElement("table");
  const thead = table.createTHead();
  const tbody = table.createTBody();
  const headerRow = thead.insertRow();

  // Create table head
  headers.forEach(header => {
    const th = document.createElement("th");
    th.innerText = header;
    headerRow.appendChild(th);
  });

  // Create table body
  data.forEach(data => {
    const row = tbody.insertRow();
    Object.values(data).forEach(value => {
      const cell = row.insertCell();
      cell.innerText = value;
    });
  });

  document.body.appendChild(table);
}

createTable(data, headers);
```

当我们使用 `data` 数组作为参数调用此函数时，它会生成一个显示公司财务业绩数据的 HTML 表格。应用一些基本样式后，输出将类似于此表格。

![images/generating_html_table_v2.png](img/generating_html_table_v2.png)

### 讨论

这个示例与前一个类似，不同之处在于数组项是对象，每个对象都具有 `revenue`、`netIncome` 和 `eps` 等属性。在这个示例中，我们还定义了一个单独的数组，其中包含我们将要创建的表格的列标题。

首先，我们为表格创建一个表头 (`thead`) 和一个表体 (`tbody`)。然后，我们在表头中创建一个标题行 (`headerRow`)，并用 `headers` 数组中的标题填充它。

对于数组中的每个标题，我们使用 `createElement()` 方法创建一个 `th` 元素，使用 `innerText` 属性将其内容设置为标题字符串，并使用 `appendChild()` 方法将其附加到标题行。

创建标题行后，我们遍历 `data` 数组中的每个对象，并在表体中为每个对象创建一个新行。在每一行中，我们遍历对象的每个属性，并为每个属性值在行中创建一个新单元格。

最后，我们将表格元素附加到 HTML body 元素。你应该修改这一行，将数据附加到你想要的元素。

### 食谱 12：使用 `console.table()` 在控制台中显示表格数据

### 任务

假设你一直在对一个数组进行加减运算，但遇到了一些问题。你想检查脚本中特定行的数组内容，以便找出问题所在。

你需要一种快速将数组内容打印到控制台的方法。

### 解决方案

使用 `console.table()` 方法：

[part_1/displaying_tabular_data/displaying_tabular_data_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/displaying_tabular_data/displaying_tabular_data_ex1.js)

```javascript
const data = [
  {quarter: "Q1 FY22", revenue: 45962, netIncome: 20820, eps: 2.71},
  {quarter: "Q2 FY22", revenue: 44845, netIncome: 20610, eps: 2.71},
  {quarter: "Q3 FY22", revenue: 46151, netIncome: 16027, eps: 2.03},
  {quarter: "Q4 FY22", revenue: 46822, netIncome: 16244, eps: 2.11},
  {quarter: "Q1 FY23", revenue: 45215, netIncome: 20256, eps: 2.64}
];

console.table(data);
```

`console.table()` 方法以人类可读的格式在控制台输出数组：

![images/tabular_data_ex1.png](img/tabular_data_ex1.png)

### 讨论

`console.table()` 方法值得 JavaScript 开发者更多关注。虽然许多开发者使用 `for` 循环将数组项记录到控制台，但 JavaScript 已经提供了 `console.table()` 方法，它提供了一种更直接的方法来实现相同的结果。

表格的初始列将被指定为 `(index)`。如果数据是数组形式，其值将对应于数组索引。另一方面，如果数据是对象形式，其值将与属性名称对齐，如此表格所示。

[part_1/displaying_tabular_data/displaying_tabular_data_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/displaying_tabular_data/displaying_tabular_data_ex2.js)

```javascript
const data = {
  "Q1 FY22": {revenue: 45962, netIncome: 20820, eps: 2.71},
  "Q2 FY22": {revenue: 44845, netIncome: 20610, eps: 2.71},
  "Q3 FY22": {revenue: 46151, netIncome: 16027, eps: 2.03},
  "Q4 FY22": {revenue: 46822, netIncome: 16244, eps: 2.11},
  "Q1 FY23": {revenue: 45215, netIncome: 20256, eps: 2.64}
};

console.table(data);
```

![images/tabular_data_ex2.png](img/tabular_data_ex2.png)

这里，`quarter` 值用作表格标题，而具有 `revenue`、`netIncome` 和 `eps` 属性的对象用作行值。

`console.table()` 方法还接受一个额外的可选参数，允许你限制显示的列。例如，如果你只想显示 `netIncome` 列，可以使用以下代码：

[part_1/displaying_tabular_data/displaying_tabular_data_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/displaying_tabular_data/displaying_tabular_data_ex3.js)

```javascript
const data = {
  "Q1 FY22": {revenue: 45962, netIncome: 20820, eps: 2.71},
  "Q2 FY22": {revenue: 44845, netIncome: 20610, eps: 2.71},
  "Q3 FY22": {revenue: 46151, netIncome: 16027, eps: 2.03},
  "Q4 FY22": {revenue: 46822, netIncome: 16244, eps: 2.11},
  "Q1 FY23": {revenue: 45215, netIncome: 20256, eps: 2.64}
};

console.table(data, "netIncome");
```

![images/tabular_data_ex3.png](img/tabular_data_ex3.png)

`console.table()` 方法使你能够生成清晰简洁的表格数据纯文本表示。在处理多维数组（即包含其他数组的数组）时，使用 `console.table()` 的好处尤为明显。在调试数组和对象时，请记得利用它。

### 食谱 13：使用 `Intl.DateTimeFormat()` 格式化日期

### 任务

假设你是一家在线商店的程序员，该商店在购买日期后两天交付产品。你的任务是创建一个 JavaScript 代码，通知用户他们可以期望收到订购商品的具体星期几。

例如，如果客户在星期六购买产品，你的代码应告知他们交付将在接下来的星期一进行。

### 解决方案

此任务涉及三个步骤：

*   获取当前日期

*   在当前日期上加两天

*   将该日期转换为星期几

我们可以使用如下函数执行前两个步骤：

```javascript
function addDaysToToday(days) {
  const d = new Date();
  d.setDate(d.getDate() + days);
  return d;
}

const dayAfterTomorrow = addDaysToToday(2);

console.log(dayAfterTomorrow);
// → Wed Apr 12 2023 11:41:09 GMT+0400
```




首先，使用 `Date()` 构造函数获取当前日期。接着，通过调用日期对象的 `getDate()` 方法获取今天的日期。将此值加二，即可得到后天的日期。然后，使用 `setDate()` 方法更新日期，日期对象会自动调整月份和年份（如果需要的话）。

完成上述步骤后，你将得到一个包含后天日期、时间戳和时区的字符串。但你只需要日期和月份，不希望包含时间戳或时区。因此，使用 `Intl.DateTimeFormat()` 构造函数来格式化日期：

```javascript
function getFormattedDate(locale, date) {
  const formatter = new Intl.DateTimeFormat(locale, {dateStyle: "full"});
  return formatter.format(date);
}

const formattedDate = getFormattedDate("en-US", dayAfterTomorrow);

console.log(formattedDate);
// → Wednesday, April 12, 2023
```

`Intl.DateTimeFormat()` 接受一个对象作为其第二个参数，用于指定日期的格式。在这个例子中，你希望日期中包含星期几，因此将 `dateStyle` 设置为 `full`。

最终代码应如下所示：

[part_1/formatting_dates/adding_days_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/formatting_dates/adding_days_ex1.js)

```javascript
function addDaysToToday(days) {
  const d = new Date();
  d.setDate(d.getDate() + days);
  return d;
}

function getFormattedDate(locale, date) {
  const formatter = new Intl.DateTimeFormat(locale, {dateStyle: "full"});
  return formatter.format(date);
}

const dayAfterTomorrow = addDaysToToday(2);
const msg = "We'll deliver your purchase on ";

console.log(msg + getFormattedDate("en-US", dayAfterTomorrow));
// → We'll deliver your purchase on Wednesday, April 12, 2023
```

此代码会生成一条消息，其中包含基于当前日期和指定区域设置的预计交付日期。

### 讨论

为确保应用程序中的日期格式适合产品运往的国家，你应该向 `Intl.DateTimeFormat()` 传递一个合适的 BCP 47 语言标签^([[10]](#f_0032.xhtml_FOOTNOTE-10))

语言标签由一个或多个子标签组成，用于标识语言、文字、区域和其他与语言相关的信息。例如，“en-GB”是一个代表英式英语的语言标签，其中“en”表示语言，“GB”表示区域。BCP-47 标准在软件开发中被广泛使用，以确保不同平台之间一致的语言支持。

在此解决方案中，我们使用了“en-US”语言来表示美式英语。但是，例如，如果你要向法国交付产品，则应使用“fr-FR”标签来表示法语：

[part_1/formatting_dates/adding_days_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/formatting_dates/adding_days_ex2.js)

```javascript
function addDaysToToday(days) {
  const d = new Date();
  d.setDate(d.getDate() + days);
  return d;
}

function getFormattedDate(locale, date) {
  const formatter = new Intl.DateTimeFormat(locale, {dateStyle: "full"});
  return formatter.format(date);
}

const dayAfterTomorrow = addDaysToToday(2);
const msg = "Nous livrerons votre achat ";

console.log(msg + getFormattedDate("fr-FR", dayAfterTomorrow));
// → Nous livrerons votre achat mercredi 12 avril 2023
```

| 将字符串转换为日期对象 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 如果你想从文本中提取日期并将其转换为 `Date` 对象，可以使用 `Date()` 构造函数。^([[11]](#f_0032.xhtml_FOOTNOTE-11)) |

在处理日期和时间时，请考虑使用 `Intl.DateTimeFormat()` 构造函数。`Intl.DateTimeFormat()` 允许你获取不同语言的日期格式、设置日期和时间的样式、为泰语和阿拉伯语等语言定义数字系统等等。有关可用选项的完整列表，请访问 MDN Web Docs。^([[12]](#f_0032.xhtml_FOOTNOTE-12))

| 配方 14 | 使用 `Intl.NumberFormat()` 格式化货币 |

### 任务

假设你经营一家向多个国家配送产品的在线商店。你希望以用户所在位置的货币显示商品价格。因此，例如，如果一位来自加拿大的访客选择查看一台标价为 499 美元的显示器，你希望自动 1) 将价格从美元转换为加元，以及 2) 按照加元格式化货币。

### 解决方案

首先，你需要获取美元 (USD) 和加元 (CAD) 之间的汇率。由于汇率会不断变化，你应该使用一个在线 API 来获取你想要转换的货币的实时数据。这些服务通常需要付费订阅。

在此配方中，我们将使用 `exchangerate.host` 提供的免费服务，该服务每天只更新一次汇率。你可以通过指定要转换的货币作为参数，向 API 发送 `fetch` 请求。

一旦 `fetch` 成功，使用 `json()` 方法读取并解析数据，如下所示：

```javascript
async function getExchangeRate(from, to) {
  const api = `https://api.exchangerate.host/convert?from=${from}&to=${to}`;
  let response = await fetch(api);
  response = await response.json();
  return response.info.rate;
}

const exchangeRate = getExchangeRate("USD", "CAD");
```

现在你有了目标货币的汇率，你需要一种格式化它的方法。将你要转换的货币的 ISO 代码作为选项传递给 `Intl.NumberFormat()` 构造函数。这将返回一个具有 `format()` 方法的对象，你可以使用该方法格式化任何金额：

```javascript
function getFormattedCurrency(currency, amount) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: currency,
  }).format(amount);
}

getFormattedCurrency("CAD", exchangeRate * 499);
```

经过一些清理后，你的最终代码应如下所示：

[part_1/formatting_currencies/NumberFormat_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/formatting_currencies/NumberFormat_ex1.js)

```javascript
const USDprice = 499;

async function getExchangeRate(from, to) {
  const api = `https://api.exchangerate.host/convert?from=${from}&to=${to}`;
  let response = await fetch(api);
  response = await response.json();
  return response.info.rate;
}

function getFormattedCurrency(currency, amount) {
  return new Intl.NumberFormat("en-CA", {
    style: "currency",
    currency: currency,
  }).format(amount);
}

getExchangeRate("USD", "CAD").then(exchangeRate => {
  console.log(getFormattedCurrency("CAD", exchangeRate * USDprice));
});

// Logs something like:
// → CA$679.31
```

| TypeError |
| --- |




| ![images/aside-icons/error.png](img/error.png) | 如果你遇到类似“TypeError: Failed to fetch”的错误，很可能是因为你在浏览器的控制台中运行代码。除非你在 `https://exchangerate.host/` 上，否则浏览器的安全机制会阻止该请求。请尝试在 HTML 文档或 Node 环境（需要 Node v18）中执行代码。 |

### 讨论

与国际化 API 中的其他方法一样，`Intl.NumberFormat()` 将 BCP 47 语言标签作为其第一个参数。^([[13]](#f_0032.xhtml_FOOTNOTE-13)) 这里，语言标签告诉该方法在格式化货币时使用哪个区域设置，这在你希望网站提供多语言支持时非常有用。

例如，如果你传入“ar”作为语言标签，生成的数字将使用阿拉伯字母：

[part_1/formatting_currencies/NumberFormat_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/formatting_currencies/NumberFormat_ex2.js)

```javascript
function getFormattedCurrency(currency, amount) {
  return new Intl.NumberFormat("ar", {
    style: "currency",
    currency: currency,
  }).format(amount);
}
```

![images/NumberFormat_ex2.png](img/NumberFormat_ex2.png)

你可以通过在第二个参数中设置选项来进一步调整货币的显示方式。一个有用的选项是 `signDisplay`，它允许你设置何时显示数字的符号。

默认情况下，该函数仅为负数显示符号（包括负零，这是一个被四舍五入为零的负数）。如果你想始终显示符号，例如在指示余额变化时，你应该使用“always”：

[part_1/formatting_currencies/NumberFormat_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/formatting_currencies/NumberFormat_ex3.js)

```javascript
function getFormattedCurrency(currency, amount) {
  return new Intl.NumberFormat("en", {
    style: "currency",
    currency: currency,
    signDisplay: "always"
  }).format(amount);
}

getFormattedCurrency("USD", 499); // → "+$499.00"
```

`Intl.NumberFormat()` 构造函数使得在 JavaScript 中处理数字变得简单。记住在需要格式化货币时充分利用它。

| 方案 15 | 使用 `Intl.NumberFormat()` 为数字添加千位分隔符 |

### 任务

假设你的目标是为由四位或更多位数字组成的数字添加千位分隔符。也许你正在从数据库中检索财务数据，用于一篇面向多语言发布的金融出版物的文章。

千位分隔符在许多不同的语言和国家中使用，以使大数字更易于阅读。然而，用作千位分隔符的字符可能因语言和文化而异。

例如，假设你有以下字符串：

```
1000000000
```

你希望将其格式化为：

```
1,000,000,000
```

你需要编写代码以编程方式为数字添加千位分隔符。

### 解决方案

使用 `Intl.NumberFormat()` 构造函数：

[part_1/adding_thousand_separators/adding_thousand_separators_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/adding_thousand_separators/adding_thousand_separators_ex1.js)

```javascript
function addThousandSeparator(num, locale) {
  const numFormat = new Intl.NumberFormat(locale);
  return numFormat.format(num);
}

addThousandSeparator(1000000000, "en");
// → "1,000,000,000"
```

在此代码中，`new Intl.NumberFormat()` 创建一个 `NumberFormat` 对象。然后，对该对象调用 `format()` 方法，并传入“en”参数以指定英语。该函数返回一个根据区域设置添加了千位分隔符的格式化字符串。

### 讨论

在数值中包含千位分隔符是增强数据清晰度和视觉吸引力的简单方法。但是，在继续之前验证内容的类型至关重要。

逗号（`,`）在英语国家和许多其他国家中通常用作千位分隔符。例如，`10,000,000` 代表一千万。然而，在许多欧洲国家，如德国、希腊和意大利，句点（`.`）用作千位分隔符，而逗号（`,`）用作小数分隔符。因此，要表示一千万，他们使用 `10.000.000`。

在一些国家，使用其他符号或字符作为千位分隔符。例如，印度数字系统使用一种称为“分隔符”的类逗号符号来分隔数字组。而中文和日文数字系统使用不同的字符来表示千、百万和其他大数字。

通常，小于 1000 的数字不需要分隔符。此外，科学记数法中的数字、邮政编码和电话号码为了清晰起见不需要分隔符。因此，包含此类数字的文档和数据可能不适合自动添加逗号。

本方案中的解决方案可以调整以适应各种数字系统中的数字添加千位分隔符。例如，要遵循德语惯例添加千位分隔符，你可以将“de-DE”（一个 BCP-47 语言标签）传递给 `NumberFormat()` 构造函数，如下所示：

[part_1/adding_thousand_separators/adding_thousand_separators_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/adding_thousand_separators/adding_thousand_separators_ex2.js)

```javascript
function addThousandSeparator(num, locale) {
  const numFormat = new Intl.NumberFormat(locale);
  return numFormat.format(num);
}

addThousandSeparator(1000000000, "de-DE");
// → "1.000.000.000"
```

请记住，千位分隔符字符并非通用，可能因国家和书面语言而异。此外，具体的格式化惯例可能因上下文而异，例如在科学记数法中，通常不使用逗号。要从字符串中提取带有千位分隔符的数字，请参见方案 69，匹配带有千位分隔符的格式化数字。

| 方案 16 | 使用 `Intl.ListFormat()` 创建语言敏感的列表 |

### 任务

假设你有一个游戏应用，并希望根据分数显示本周的前三名玩家。因为你的应用支持多种语言，你需要一个函数，该函数可以根据用户的语言偏好自动格式化列表。将一系列项目存储在数组中，并需要将其格式化为不同语言的句子，这种情况相当常见。

### 解决方案

使用 `Intl.ListFormat()` 构造函数：

[part_1/creating_lists/ListFormat_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/creating_lists/ListFormat_ex1.js)

```javascript
const topPlayers = ["Kraken", "Boss99", "Ninja"];
const msg = "Congratulations to this week's winners: ";

function getFormattedList(lang, arr) {
  const formatter = new Intl.ListFormat(lang, {type: "conjunction"});
  return formatter.format(arr);
}

console.log(msg + getFormattedList("en", topPlayers));

// logs:
// → Congratulations to this week's winners: Kraken, Boss99, and Ninja
```

此函数根据指定的语言返回数组项目的格式化字符串表示。

| 浏览器兼容性 |

| --- |





| ![images/aside-icons/important.png](img/important.png) | Safari 14.1 (macOS) 和 Safari 14.5 (iOS) 开始支持 `ListFormat`。^([[14]](#f_0032.xhtml_FOOTNOTE-14)) 因此，尽管所有现代浏览器都支持 `ListFormat`，但一段时间未更新浏览器的用户将无法运行你的应用。为获得最大兼容性，请配合 polyfill 使用此 API，^([[15]](#f_0032.xhtml_FOOTNOTE-15)) 或在服务端使用（自 Node 13.0.0 版本起可用）。 |

### 讨论

ECMAScript 国际化 API 使我们能够开发可适应不同语言的应用程序。要访问此 API，我们使用 `Intl` 命名空间。在示例中，我们使用了该 API 的 `Intl.ListFormat()` 构造函数，它提供了一种直接的方式来以文化上恰当的方式格式化列表。

我们首先创建一个名为 `getFormattedList()` 的函数，它接受两个参数：`lang` 和 `arr`。`lang` 是一个 BCP 47 语言标签，代表用于格式化列表的区域设置的语言代码，`arr` 是要格式化的项目数组。^([[16]](#f_0032.xhtml_FOOTNOTE-16))

在函数内部，我们创建一个 `Intl.ListFormat` 实例，它接受两个参数：`lang` 和一个选项对象。在本例中，我们希望为英语格式化列表，因此我们传递 `"en"` 作为语言标签。选项对象指定了用于连接列表中项目的连词类型。我们通过设置 `{type: "conjunction"}` 来指定应使用连词 `"and"` 来连接列表中的项目。

最后，我们使用传入的 `arr` 参数在 `Intl.ListFormat` 对象上调用 `formatter.format(arr)` 方法。此方法根据我们之前设置的语言和连词类型，返回数组项目的格式化字符串表示。

要以不同的语言格式化列表，我们只需将相关的语言标签传递给函数即可。例如，如果我们想用西班牙语格式化列表，我们可以用参数 `"es"` 调用该函数。

以下是当语言参数设置为 `"es"` 时函数的输出示例：

[part_1/creating_lists/ListFormat_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/creating_lists/ListFormat_ex2.js)

```javascript
const topPlayers = ["Kraken", "Boss99", "Ninja"];

const msg = "Felicidades a los ganadores de esta semana: ";

function getFormattedList(lang, arr) {
  const formatter = new Intl.ListFormat(lang, {type: "conjunction"});
  return formatter.format(arr);
}

console.log(msg + getFormattedList("es", topPlayers));

// logs:
// → Felicidades a los ganadores de esta semana: Kraken, Boss99 y Ninja
```

即使我们只想用英语格式化列表，`Intl.ListFormat()` 构造函数也很方便，因为它消除了可能的语法错误。例如，如果数组中只有两个项目，它不会在 `"and"` 前添加逗号：

[part_1/creating_lists/ListFormat_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/creating_lists/ListFormat_ex3.js)

```javascript
const topPlayers = ["Kraken", "Boss99"];
const msg = "Congratulations to this week's winners: ";
function getFormattedList(lang, arr) {
  const formatter = new Intl.ListFormat(lang, {type: "conjunction"});
  return formatter.format(arr);
}

console.log(msg + getFormattedList("en", topPlayers));

// logs:
// → Congratulations to this week's winners: Kraken and Boss99
```

`ListFormat` 方法的第二个参数是可选的，它允许我们设置诸如样式和分组类型等选项。`type` 的默认值是 `conjunction`，但如果我们想对列表项目进行基于 `"or"` 的分组，可以使用 `disjunction`。

例如，也许我们想询问玩家他们更喜欢哪个荣誉称号：传奇、强大还是勇敢。然后应用会将该称号附加到他们的名字后面，比如“强大的法拉兹”：

[part_1/creating_lists/ListFormat_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/creating_lists/ListFormat_ex4.js)

```javascript
const titles = ["Legendary", "Mighty", "Bold"];
const formatter = new Intl.ListFormat("en", {type: "disjunction"});

console.log("Which honorary title do you prefer? " +
formatter.format(titles));

// logs:
// → Which honorary title do you prefer? Legendary, Mighty, or Bold
```

还有一个选项可以让我们将列表项目作为一个整体进行分组：

[part_1/creating_lists/ListFormat_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/creating_lists/ListFormat_ex5.js)

```javascript
const titles = ["Legendary", "Mighty", "Bold"];
const formatter = new Intl.ListFormat("en", {type: "unit"});

console.log(formatter.format(titles));

// logs:
// → Legendary, Mighty, Bold
```

此示例将 `type` 的值设置为 `unit`，因此它格式化列表时不使用 `"and"` 或 `"or"`。

每当你想在句子中列出一系列项目时，考虑使用 `ListFormat` 构造函数，因为它能妥善处理英语或其他语言中的标点符号。

| 方案 17 | 使用 `charAt()` 确定字母大小写 |

### 任务

考虑一个场景，你有一个表单要求用户输入他们的昵称。有些用户可能更喜欢用小写字母输入昵称，因此你的应用不应自动将昵称首字母大写。但也许有些用户输入比较随意，本意是希望他们的名字首字母大写。

在这种情况下，你想通知用户，他们的昵称将按输入原样存储和显示。因此，你的应用需要能够识别昵称第一个字符的大小写。

### 解决方案

使用严格不等运算符 (`!==`) 将字符串的第一个字符（索引 0）与其小写版本进行比较。如果它们不相等，则意味着字符串以大写字母开头：

[part_1/determining_letter_case/charAt_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_letter_case/charAt_ex1.js)

```javascript
function isCapital(str) {
  return str.charAt(0) !== str.charAt(0).toLowerCase();
}

isCapital("Dave"); // → true
isCapital("dave"); // → false
```

成功！你现在能够确定单词第一个字符的大小写了。

### 讨论

本方案中的函数在输入字符串的第一个字符为大写时返回 `true`，否则返回 `false`。要获取输入字符串的第一个字母，我们使用 `charAt()` 方法。此方法接受一个索引号作为参数，并返回字符串中给定位置的字符。例如，`"Hello".charAt(1)` 返回 “Hello” 的第二个字符，即 “e。”

你可能想知道为什么不使用严格相等运算符 (`===`) 将字符与其大写版本进行比较。

要理解原因，让我们用 `===` 重写示例：

[part_1/determining_letter_case/charAt_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_letter_case/charAt_ex2.js)

```javascript
// Don’t use this code
```

![images/charAt_ex2.png](img/charAt_ex2.png)

此版本的函数即使输入字符串以数字开头（例如 `"1990Dave"`）也会返回 `true`。`toUpperCase()` 对输入字符串中没有大写版本的字符没有影响。因此，在本例中，我们是在比较 `"1"` 与其转换为大写后的相同字符串 `"1"` 的相等性。结果，比较返回 `true`。




对于希伯来语和阿拉伯语等没有大小写字母的语言，该函数同样会返回 `true`。

在使用 `charAt()` 处理包含增补字符的特定语言（如中文）时，需要注意一个事项。为了表示这些字符，JavaScript 必须在字符串中分配更多的“空间”，这会导致 `charAt()` 失败：

[part_1/determining_letter_case/charAt_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/determining_letter_case/charAt_ex3.js)

| ​ | ​*// 注意 charAt() 的返回值在索引 0 和索引 1 处*​ |
| --- | --- |
| ​ | ​*// 无法被识别*​ |

![images/charAt_ex3.png](img/charAt_ex3.png)

JavaScript 使用 UTF-16 码点来表示字符，大多数字符需要一个码点。例如，字符“F”被分配的码点是 `U+0046`。

然而，有时一个字符由多个码点组成。在这种情况下，汉字由两个 Unicode 码点组成。第一个码点的值是 `U+d846`，第二个码点的值是 `U+df10`。你可以通过在每个码点前加上 `\u` 并将两对码点放入一个字符串中来确认这一点：

![images/charAt_ex4.png](img/charAt_ex4.png)

单独来看，这两对码点都不对应一个可打印字符，因此 `charAt()` 方法无法在索引 0 或索引 1 处返回有效字符。第四个 `console.log()` 方法尝试获取索引 2 处的字符，但由于该位置没有字符，它返回一个空字符串。

当你需要获取特定索引处的字符时，请使用 `charAt()` 方法，但要警惕包含增补字符的语言，因为它们可能会破坏你的代码。幸运的是，JavaScript 提供了另一种方法来帮助你处理增补字符，你将在下一个食谱中学习到。要了解更多关于 Unicode 的信息，请参阅附录 1，​*什么是 Unicode？*​。

| 食谱 18 | 使用 `Intl.Segmenter()` 计算 Unicode 字符 |
| --- | --- |

### 任务

假设你有一个需要用户注册的应用程序，其中包含一个用于用户简介的文本输入框。简介可以是任何语言，并且可能包含表情符号。你想将简介的长度精确限制为 120 个字符。因此，你需要计算字符串的长度。很简单！使用 `length()` 方法来获取字符数：

![images/char_segmenter_ex1.png](img/char_segmenter_ex1.png)

这可能不是你预期的结果。JavaScript 中的字符串基于 UTF-16，它使用一个或两个 16 位整数来表示字符。一些字符，例如表示“口才”的汉字和猫表情符号，需要两个 16 位单元（代理对）来编码。`length()` 方法返回的是字符串中 UTF-16 编码单元的数量，而不是字符的数量。

| 增补字符 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 由一对 16 位代理编码单元组成的字符称为增补字符。 |

### 解决方案

使用 `Intl.Segmenter()` 构造函数：

[part_1/counting_characters/char_segmenter_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_characters/char_segmenter_ex2.js)

| ​ | ​**function**​ `getLength(str)` { |
| --- | --- |
| ​ | ​**return**​ [...​**new**​ `Intl.Segmenter().segment(str)`].length; |
| ​ | } |

![images/char_segmenter_ex2.png](img/char_segmenter_ex2.png)

此函数返回输入字符串中的 Unicode 分段数量。换句话说，它根据 Unicode 字符的数量（而不是编码单元的数量）来确定给定字符串的长度。

| 浏览器兼容性 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | `Segmenter()` 是国际化 API 的一部分。虽然大多数浏览器多年来一直支持国际化 API 的功能，但 `Segmenter()` 是一个相对较新的功能，在撰写本文时 Firefox 仍不支持。^([[17]](#f_0032.xhtml_FOOTNOTE-17))存在一些支持 Unicode 的库，如 Graphemer，可以让你将 JavaScript 字符串拆分为单独的字母，^([[18]](#f_0032.xhtml_FOOTNOTE-18))但它们的结果与 `Segmenter` 的结果并不完全一致。没有完美的方法来模拟浏览器中 `Segmenter()` 的行为，因为这样做需要大量的特定语言规则。在浏览器支持更加稳固之前，你可以在服务器端运行 `Intl.Segmenter()`（自 Node 16 起支持）。 |

### 讨论

`Intl.Segmenter()` 构造函数允许我们根据指定的区域设置和粒度对字符串进行分段。在这种情况下，我们使用的是默认实现，因此我们调用该方法时不带任何参数。因为 `Intl.Segmenter()` 是一个构造函数，我们需要使用 `new` 关键字来调用它。

返回的对象有一个 `segment()` 方法，它接受一个字符串参数。顾名思义，该方法对字符串进行分段，这意味着它将字符串拆分为用户感知的字符边界。因为返回值是一个迭代器，我们可以使用展开语法（`...`）将对象展开为其元素。展开语法由三个连续的点组成，让我们可以快速从迭代器创建一个数组。

最后，我们计算数组的长度以获取字符串中的 Unicode 字符数。如果你觉得代码太晦涩，可以使用这个版本：

[part_1/counting_characters/char_segmenter_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_characters/char_segmenter_ex3.js)

| ​ | ​**function**​ `getLength(str)` { |
| --- | --- |
| ​ | ​*// 创建一个 segmenter 实例*​ |
| ​ | ​**const**​ `Segmenter` = ​**new**​ `Intl.Segmenter()`; |
| ​ |  |
| ​ | ​*// 对字符串进行分段*​ |
| ​ | ​**const**​ `segment` = `Segmenter.segment(str)`; |
| ​ |  |
| ​ | ​*// 将其转换为数组*​ |
| ​ | ​**const**​ `arr` = `Array.from(segment)`; |
| ​ |  |
| ​ | ​*// 返回字符数*​ |
| ​ | ​**return**​ `arr.length`; |
| ​ | } |

![images/char_segmenter_ex3.png](img/char_segmenter_ex3.png)

这个版本的代码执行的操作与第一个版本完全相同。你可能会遇到使用其他技术来计算字符串中字符数的代码。一种技术是将字符串转换为字符数组，然后计算数组中的元素数量：

![images/char_segmenter_ex4.png](img/char_segmenter_ex4.png)

这个技巧之所以有效，是因为自 ES2015 以来，字符串具有内置的迭代器，这些迭代器支持 Unicode 并自动将增补字符视为单个值。然而，计算字符串中的字符数并不总是那么简单。在某些情况下，这种技术可能会给你不准确的结果。例如：

![images/char_segmenter_ex5.png](img/char_segmenter_ex5.png)

上面的家庭表情符号被称为 Emoji ZWJ 序列，它由三个独立的表情符号组成：

![images/char_segmenter_ex6.png](img/char_segmenter_ex6.png)

当零宽连接符（ZWJ）放置在它们之间时，这些表情符号会以连接的形式显示。ZWJ 是一个非打印字符，它会导致字符或表情符号在支持的平台上以连接的形式显示。

在上面的例子中，表情符号的长度是 5，因为我们也计算了每个 ZWJ。以下代码片段应该能让这一点更清楚：

![images/char_segmenter_ex7.png](img/char_segmenter_ex7.png)

结果中的空字符串代表 ZWJ 字符。由于 ZWJ 是不可打印的，它们显示为空字符串。

另一个问题是，一些字符看起来相同但具有不同的码点，因此不相等。考虑以下代码：

![images/char_segmenter_ex8.png](img/char_segmenter_ex8.png)



分配给 `str1` 的字符可能看起来与分配给 `str2` 的字符完全相同，但实际上它们是不同的字符。第一个字符串中的字符的码位是 `U+00E9`（拉丁小写字母 E 加尖音符），而第二个字符由两个独立的码位组成，包括 `U+0065`（拉丁小写字母 E）和 `U+0301`（组合尖音符）：

| ​ | `console.log("\u00E9"); // → é` |
| --- | --- |
| ​ | `console.log("\u0065\u0301"); // → é` |

这解释了为什么第二个字符串的长度是二。幸运的是，国际化 API 足够智能，能将此类字符计为单个字符。比较一下：

![images/char_segmenter_ex9.png](img/char_segmenter_ex9.png)

回顾上一个技巧，`charAt()` 无法处理增补字符。让我们利用 `Intl.Segmenter()` 来编写一个弥补此缺陷的函数：

[part_1/counting_characters/char_segmenter_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_characters/char_segmenter_ex4.js)

| ​ | `// charAt() 替代方案` |
| --- | --- |

![images/char_segmenter_ex10.png](img/char_segmenter_ex10.png)

这个函数与本技巧中的第一个函数非常相似，不同之处在于它使用 `[index]["segment"]` 而不是 `.length`。表达式 `[index]` 获取包装在对象中的字符，而 `["segment"]` 指的是持有该字符的对象属性。

每当您想要获取包含 Unicode 字符的字符串长度时，请使用 `Intl.Segmenter()` 构造函数。但计算字符数并不是 `Intl.Segmenter()` 唯一能做的事情。在下一个技巧中，我们将探讨如何使用该 API 来计算字符串中的单词数。

| 技巧 19 | 使用 `Intl.Segmenter()` 计算字符串中的单词数 |
| --- | --- |

### 任务

假设您有一个允许用户提交文章的博客。您有一个要求，即每篇文章应至少有 500 个单词。您想创建一个函数，向用户提供关于其文章单词数的反馈。为此，您的应用程序需要确定给定文本字符串中的单词数。

解决此问题的一个粗略方案是按空格分割文本字符串并计算生成的片段数。然而，当单词之间存在多个连续空格，或者文章是用不使用空格分隔单词的语言（如韩语或日语）编写时，这种方法可能无法正确工作。

您需要一个解决方案，无论使用何种语言，都能准确计算文本中的单词数。

### 解决方案

调用 `Intl.Segmenter()` 构造函数，并将 `granularity` 选项设置为 `word`：

[part_1/counting_words/word_segmenter_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_words/word_segmenter_ex1.js)

| ​ | `const str = "White, red, and blue.";` |
| --- | --- |
| ​ |  |
| ​ | `function countWords(str, lang) {` |
| ​ | `  const segments = [...new Intl.Segmenter(lang, {granularity: "word"})` |
| ​ | `    .segment(str)];` |
| ​ | `  return segments.filter(item => item.isWordLike === true).length;` |
| ​ | `}` |
| ​ |  |
| ​ | `countWords(str, "en"); // → 4` |

成功！`countWords()` 函数根据指定的语言（`lang`）计算 `str` 中的单词数。

| 浏览器兼容性 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | 在撰写本文时，Firefox 尚未实现 `Intl.Segmenter()`。在浏览器支持更加稳固之前，您可以在 Node 16 或更高版本的服务器端运行 `Intl.Segmenter()`。 |

### 讨论

在上一个技巧中，我们使用了 `Intl.Segmenter()` 的默认实现，它在字素簇（用户感知的字符）边界处分割字符串。这一次，我们将 `granularity` 设置为 `word`，以便在单词边界处分割。

`Intl.Segmenter()` 的第一个参数确定区域设置，它必须是 BCP 47 语言标签。在这种情况下，我们想要分割英语单词，因此我们传递 `"en"`。一旦我们获得字符串的片段，我们应该过滤掉那些不是单词的片段。幸运的是，该 API 通过提供 `isWordLike` 属性使这变得容易。过滤器有效地移除了任何非单词片段（如标点符号或数字）。

最后，我们返回过滤后的片段数组的长度，它代表原始字符串中单词片段的总数。现在，如果我们想计算另一种语言的单词数，我们只需要将相应的语言标签传递给 `countWords()` 函数。例如，以下示例计算日语中的单词数：

[part_1/counting_words/word_segmenter_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_words/word_segmenter_ex2.js)

| ​ | `const str = "アジア・東アジアの中でも東方にあります";` |
| --- | --- |
| ​ |  |
| ​ | `function countWords(str, lang) {` |
| ​ | `  const segments = [...new Intl.Segmenter(lang, {granularity: "word"})` |
| ​ | `    .segment(str)];` |
| ​ | `  return segments.filter(item => item.isWordLike === true).length;` |
| ​ | `}` |
| ​ |  |
| ​ | `countWords(str, "jp"); // → 8` |

尽管日语单词之间没有空格，但该函数能够区分单词边界。

如果您在网上搜索 JavaScript 的单词计数解决方案，您肯定会遇到这样的代码：

| ​ | `return str.split(" ").length;` |
| --- | --- |

此代码返回按单个空格字符分割的单词数组，并计算其长度。但如果您的字符串有双空格或尾随空格，结果将是错误的：

| ​ | `const str = "White, red, and blue. ";` |
| --- | --- |
| ​ | `str.split(" ").length; // → 5` |

当然，您可以通过像这样过滤数组来修复此问题：

| ​ | `const str = "White, red, and blue. ";` |
| --- | --- |
| ​ |  |
| ​ | `function countWords(str) {` |
| ​ | `  return str` |
| ​ | `    .split(" ")` |
| ​ | `    .filter(a => {return a != ""})` |
| ​ | `    .length;` |
| ​ | `}` |
| ​ |  |
| ​ | `countWords(str); // → 4` |

但此解决方案仅适用于在单词之间使用空格的语言。使用 `Intl.Segmenter()` 的美妙之处在于它能够检测不同语言中的单词边界。

| 技巧 20 | 使用 `split()` 计算特定单词的出现次数 |
| --- | --- |

### 任务

假设您想为应用程序添加搜索功能，该功能提供有关单词在文本中出现次数的信息。您可以使用 `includes()` 方法来确定单词是否存在于字符串中。但它不会告诉您单词出现的频率。

您想创建一个函数来计算指定单词（在本例中为 `"cougar"`）的出现次数，并返回找到的总数。

### 解决方案

使用 `split()` 方法将字符串分割成子字符串数组，通过读取其 `length` 属性计算数组中的项目数，并返回结果：

[part_1/counting_a_specific_word/split_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_a_specific_word/split_ex1.js)

| ​ | `const str = \`Cougar is an adaptable, generalist species, occurring in most` |
| --- | --- |
| ​ | `American habitat types. Secretive and largely solitary by nature, the cougar` |
| ​ | `is properly considered both nocturnal and crepuscular. Primary food sources` |
| ​ | `are ungulates, particularly deer, but cougars also hunt smaller prey such as` |
| ​ | `rodents.\`;` |
| ​ |  |
| ​ | `function countWord(str, word, caseSensitivity) {` |
| ​ | `  if (caseSensitivity) {` |
| ​ | `    return str.split(word).length - 1;` |
| ​ | `  } else {` |
| ​ | `    return str.toLowerCase().split(word).length - 1;` |
| ​ | `  }` |
| ​ | `}` |
| ​ |  |




| ​  | `console.log(countWord(str, "cougar", true)); // → 2` |

| ​  | `console.log(countWord(str, "cougar", false)); // → 3` |

`countWord()` 函数返回单词在 `str` 字符串中出现的总次数。

### 讨论

`countWord()` 函数接受三个参数：

*   `str`：包含要搜索文本的字符串

*   `word`：表示要在文本中计数的单词的字符串

*   `caseSensitivity`：一个布尔值，指示搜索是否应区分大小写

在函数内部，我们检查 `caseSensitivity` 的值。如果其值为 `false`，我们首先使用 `toLowerCase()` 方法将字符串转换为小写。然后，我们在 `word` 的每次出现处分割 `str` 输入字符串，并返回生成的子字符串数量，该数量等于 `word` 在 `str` 中出现的次数。

注意语句末尾的减法。如果我们将一个包含一个 "cougar" 实例的字符串传递给 `split()`，它会返回一个包含两个项目的数组。减法是必要的，以抵消一个项目并获得正确的计数：

[part_1/counting_a_specific_word/split_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/counting_a_specific_word/split_ex2.js)

| ​  | `const str = "The word cougar is borrowed from the Portuguese çuçuarana.";` |

| ​  | `const word = "cougar";` |

| ​  |  |

| ​  | `str.split(word);` |

| ​  | `// → ["The word ", " is borrowed from the Portuguese çuçuarana."]` |

`split()` 是那些多功能的 JavaScript 工具之一，在许多不同情况下都能派上用场。在这个方法中，我们将 `split()` 整合到一个函数中，以计算特定单词的出现次数。但正如你在方法 3 使用 `startsWith()` 和 `endsWith()` 匹配字符串的开头或结尾 和方法 4 使用 `slice()` 从文本中提取列表 等方法中看到的，你也可以利用 `split()` 来解决其他文本处理问题。

| 方法 21 | 使用 `normalize()` 平等化不兼容的字符 |

### 任务

想象一下，你有一个烹饪应用程序，你想添加一个功能，根据烹饪方法对食谱进行排序。你开发的代码在对蒸和烤等方法的食谱进行排序时表现良好。然而，当涉及到炒时，代码无法识别某些食谱。

在调查问题后，你意识到代码有时无法匹配 "sautéing" 这个词，即使字符看起来相同：

[part_1/equalizing_characters/normalize_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/equalizing_characters/normalize_ex1.js)

| ​  | `// 注意字符串的长度` |

![images/normalize_ex1.png](img/normalize_ex1.png)

`method` 中的 "é" 的码位是 U+00E9，而 `keyword` 中的 "é" 由两个码位组成：U+0065 和 U+0301。因此，严格相等运算符 (`===`) 认为它们不相等。

码位数量的差异并不是你的代码可能失败的唯一原因。某些字符具有相同的长度，但使用两个不同的码位进行编码，这也可能导致你的代码出现问题。

例如，字符 "Å" 可以编码为 U+212B ANGSTROM SIGN 或 U+00C5 LATIN CAPITAL LETTER A WITH RING ABOVE。除非你对它们进行规范化，否则这两个字符在 JavaScript 中不相等。

### 解决方案

在比较字符串之前，使用 `normalize()` 方法将字符串转换为规范化形式：

[part_1/equalizing_characters/normalize_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/equalizing_characters/normalize_ex2.js)

| ​  | `// 解决方案` |

![images/normalize_ex2.png](img/normalize_ex2.png)

此函数使我们能够确定两个字符串是否相等，同时考虑它们 Unicode 表示中的任何差异。

### 讨论

可以用多种方式表示的字符使文本处理变得更加困难。幸运的是，Unicode 标准提供了一个文本规范化过程，将字符串转换为可以直接比较是否相同的形式。

在 `areEqual()` 函数内部，我们使用 `normalize()` 方法，使用规范组合 (NFC) 算法将两个字符串转换为规范化形式。此算法确保任何具有多个码位的 Unicode 字符都以其组合形式表示。

我们可以向 `normalize()` 传递三个其他参数，我们稍后会看到。使用哪种形式取决于你的程序要求，但 NFC 通常是通用文本的更好选择，因为它与从旧编码转换的字符更兼容。

除非你是那些必须支持 IE11 的可怜人之一，否则你不需要在这里使用 polyfill。令人高兴的是，所有现代浏览器都支持 `normalize()`。^([[21]](#f_0032.xhtml_FOOTNOTE-21)) 规范化后，我们使用 `===` 运算符比较两个字符串，如果它们相等则返回 `true`。

我们可以基于规范等价性或兼容性来规范化字符串。我们传递给 `normalize()` 的参数决定了 Unicode 规范化的形式：

*   规范分解形式 (NFD)：规范分解

*   规范组合形式 (NFC)：规范分解，后跟规范组合

*   兼容分解形式 (NFKD)：兼容分解

*   兼容组合形式 (NFKC)：兼容分解，后跟规范组合

当两个字符具有不同的码位但以相同的方式呈现时，它们是规范等价的，就像我们示例中的 "é"。当我们说 NFC 执行规范组合时，这意味着它将字符的码位合并为一个码位，因此由 U+0065 和 U+0301 组成的 "é" 变成了由 U+00E9 组成的 "é"。规范分解是相反的过程。

现在，如果两个字符具有不同的外观和码位但具有相同的含义，它们被分类为兼容等价。查看下表了解两种等价序列形式：

![images/Compatibly_table.png](img/Compatibly_table.png)

当我们规范化字符串时，我们是在告诉程序选择这些等价编码之一，以便字符要么全部组合，要么全部分解。注意某些单元格上的箭头仅指向右侧。这意味着我们可以将字符转换为其兼容分解形式，但不能反向转换。因此，我们在使用这种类型的转换时应该小心：如果我们失去了对源文本的访问，字符的原始形式将永远丢失，因为没有函数可以将你的文本恢复为其组合形式。

考虑以下代码：

[part_1/equalizing_characters/normalize_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/equalizing_characters/normalize_ex3.js)

| ​  | `const str1 = "\u00E9"; // é` |

| ​  | `const str2 = "\u0065\u0301"; // é` |

| ​  |  |

| ​  | `console.log(str1 === str2); // → false` |

| ​  |  |

| ​  | `// 规范化 str1` |

| ​  | `const str1norm = str1.normalize("NFD"); // \u0065\u0301` |

| ​  |  |

| ​  | `console.log(str1norm === str2); // → true` |

在此代码中，我们将 `str1` 中的任何规范组合替换为其分解形式。如果我们将 `"NFC"` 传递给 `normalize()`，该方法则执行相反的操作：

[part_1/equalizing_characters/normalize_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_1/equalizing_characters/normalize_ex4.js)

| ​  | `const str1 = "\u00E9"; // é` |

| ​  | `const str2 = "\u0065\u0301"; // é` |

| ​  |  |

| ​  | `// 规范化 str2` |

| ​  | `const str2norm = str2.normalize("NFC"); // \u00E9` |

| ​  |  |

| ​  | `console.log(str2norm === str1); // → true` |

| 默认参数 |

| --- |





| ![images/aside-icons/tip.png](img/tip.png) | 如果你没有向 `normalize()` 传递任何参数，它将使用 NFC。 |

兼容性规范化有两种形式：NFKD 和 NFKC。转换为 NFKD 的工作方式与 NFD 类似。它将字符串中的规范组合替换为其分解形式。此外，它还会将任何兼容性组合替换为其分解形式：

如果字形只是另一个字形的兼容性组合，那么使用 NFD 或 NFC 对其进行规范化不会改变它。另一方面，NFKD 和 NFKC 都会将该字形替换为其兼容性分解形式：

[`part_1/equalizing_characters/normalize_ex6.js`](http://media.pragprog.com/titles/fkjavascript/code/part_1/equalizing_characters/normalize_ex6.js)

```javascript
const str1 = "⑥"; // \u2465

console.log(str1.normalize("NFD")); // → ⑥ (\u2465)
console.log(str1.normalize("NFC")); // → ⑥ (\u2465)
console.log(str1.normalize("NFKD")); // → 6 (\u0036)
console.log(str1.normalize("NFKC")); // → 6 (\u0036)

const str2 = "⁶"; // \u2076

console.log(str2.normalize("NFD")); // → ⁶ (\u2076)
console.log(str2.normalize("NFC")); // → ⁶ (\u2076)
console.log(str2.normalize("NFKD")); // → 6 (\u0036)
console.log(str2.normalize("NFKC")); // → 6 (\u0036)
```

在此代码中，转换为 NFD 或 NFC 不会影响 `str1` 和 `str2`，因为这些字符串是兼容性组合，而不是规范组合。有趣的是，转换为 NFKD 和 NFKC 会产生相同的结果，因为 NFKC 使用兼容性分解作为规范组合的基础。在这种情况下，该字符没有规范组合形式，因此它只是被转换为兼容性分解。

当字形是与另一个字形兼容的字形的规范组合时，NFKC 和 NFKD 之间的差异变得更加明显。考虑以下代码：

[`part_1/equalizing_characters/normalize_ex7.js`](http://media.pragprog.com/titles/fkjavascript/code/part_1/equalizing_characters/normalize_ex7.js)

```javascript
const str = "ẛ"; // \u1E9B

console.log(str.normalize("NFD")); // → ẛ (\u017F\u0307)
console.log(str.normalize("NFC")); // → ẛ (\u1E9B)

console.log(str.normalize("NFKD")); // → ṡ (\u0073\u0307)
console.log(str.normalize("NFKC")); // → ṡ (\u1E61)
```

正如我们所说，NFKC 使用兼容性分解作为规范组合的基础。`\u1E9B` 的兼容性分解是 `\u0073\u0307`，而 `\u0073\u0307` 的规范组合是 `\u1E61`。

请记住，在存储或处理文本之前执行文本规范化，以避免可能的陷阱。但在使用规范化形式 KD 和 KC 时要小心，因为它们会丢弃可能对文本语义至关重要的格式区分。因此，你不应该盲目地将它们应用于任意文本。对于一般文本，NFC 通常是更好的选择。

| 配方 22 | 使用剪贴板 API 将文本复制到剪贴板 |

### 任务

假设你有一个提供不同餐食食谱的烹饪网站，并且你想为读者提供将食谱成分复制到剪贴板的选项，以便他们可以创建购物清单。为此，你需要创建一个按钮，当点击时，将成分列表复制到剪贴板。

### 解决方案

首先，设置你的 HTML 元素。你需要一个触发 JavaScript 代码的按钮。请记住，你的程序不应在未经许可的情况下尝试读取或写入用户的剪贴板。因此，创建一个明确说明它将数据复制到剪贴板的按钮是第一步：

[`part_1/copying_to_clipboard/clipboard_ex1.xhtml`](http://media.pragprog.com/titles/fkjavascript/code/part_1/copying_to_clipboard/clipboard_ex1.xhtml)

```html
<!doctype html>
<html lang="en-us">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<script src="clipboard_ex1.js" defer></script>
</head>

<body>
<ul id="ingredients">
<li>1 cup olive oil</li>
<li>4 garlic cloves</li>
<li>1 tablespoon ground cumin</li>
<li>1 tablespoon chili powder</li>
<li>2 cans beans</li>
<li>1 can crushed tomatoes</li>
</ul>
<button id="copyBtn" type="button">Copy Ingredients to Cliboard</button>
</body>

</html>
```

接下来，使用 `getElementById()` 或 `querySelector()` 定位按钮，并为其添加事件监听器。一旦按钮被点击，你希望获取成分列表并提取其文本：

[`part_1/copying_to_clipboard/clipboard_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_1/copying_to_clipboard/clipboard_ex1.js)

```javascript
document.querySelector("#copyBtn").addEventListener("click", () => {

// Select the list elements
const nodeList = document.querySelectorAll("#ingredients li");

// Create a variable that will hold the text to be sent to clipboard
let textList = "";

// Append the text of each li element to textList
nodeList.forEach(li => {
textList += `${li.textContent}\n`;
});

// Append the current URL to textList
textList += "View recipe at " + window.location.href;
writeToClipboard(textList);
});
```

现在，定义负责将列表写入剪贴板的函数：

[`part_1/copying_to_clipboard/clipboard_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_1/copying_to_clipboard/clipboard_ex1.js)

```javascript
function writeToClipboard(text){
navigator.clipboard.writeText(text).then(() => {
console.log("Copying to clipboard was successful!");
}, (err) => {
console.error("Unable to copy text: ", err);
});
}
```

该函数的主要部分是 `Clipboard` 接口的 `writeText()` 属性。此属性返回一个 promise，因此你需要使用 `then()` 来处理其结果（或者，你可以使用 `await`）。

如果你的代码成功将字符串写入剪贴板，你将得到一个已实现的 promise，并且代码会向控制台记录一条消息。如果没有，你将得到一个错误。

### 讨论

除了 `readText()` 和 `writeText()` 之外，剪贴板 API 还提供了另外两个方法，用于读取和写入非文本数据（如图像）到用户剪贴板：`read()` 和 `write()`。虽然 `readText()` 和 `writeText()` 在所有浏览器上都有效，但对 `read()` 和 `write()` 的支持参差不齐。因此，在项目中使用它们之前，请务必检查浏览器支持。^([[22]](#f_0032.xhtml_FOOTNOTE-22))

使用剪贴板 API 时，你可能会遇到如下错误：

```
DOMException: Clipboard write was blocked due to lack of user activation.
```

此错误来自 Firefox 控制台，表示你正尝试以编程方式写入剪贴板，但页面尚未与用户进行任何交互，例如点击按钮。此类错误对于控制开发人员对剪贴板的访问至关重要。

使用剪贴板 API 时需要考虑的其他重要因素如下：

*   你可以在没有权限的情况下将文本写入剪贴板，但要从中读取，你始终需要获得用户许可（浏览器通常会自动弹出权限对话框）
*   你只能在页面是活动浏览器标签页时访问剪贴板
*   剪贴板 API 仅在安全上下文（HTTPS）中可用




此前，访问剪贴板的唯一方式是通过 Web API 的 `document.execCommand()` 方法。但由于该方法是同步的，在读写大量数据时会阻塞浏览器，因此浏览器厂商已弃用它，转而推荐使用剪贴板 API。

使用 `Clipboard` 接口，可以在用户需要复制代码片段、激活密钥、令牌、验证码等时，提供更流畅的体验，但务必明确告知用户何时以及将什么内容存储到他们的剪贴板中。

## 总结

任何你想用文本完成的任务，JavaScript 都能胜任。在本书的第一部分，你学习了如何使用 JavaScript 的内置方法处理复杂的文本。这包括筛选数据、提取相关信息、格式化不同的数据类型、处理 Unicode 字符等等。

在第二部分，你将专注于 JavaScript 对正则表达式的实现。你将详细探索其语法，并通过几个示例来理解它们的应用。

#### 脚注

[[2]](#f_0013.xhtml_FNPTR-2)

[`github.com/tc39/proposal-relative-indexing-method#polyfill`](https://github.com/tc39/proposal-relative-indexing-method#polyfill)

[[3]](#f_0013.xhtml_FNPTR-3)

[`mzl.la/3FKyJMr`](https://mzl.la/3FKyJMr)

[[4]](#f_0013.xhtml_FNPTR-4)

[`medium.com/pragmatic-programmers/at-method-in-javascript-54544ec93ccc`](https://medium.com/pragmatic-programmers/at-method-in-javascript-54544ec93ccc)

[[5]](#f_0014.xhtml_FNPTR-5)

[`github.com/tc39/proposal-relative-indexing-method#polyfill`](https://github.com/tc39/proposal-relative-indexing-method#polyfill)

[[6]](#f_0014.xhtml_FNPTR-6)

[`mzl.la/3FKyJMr`](https://mzl.la/3FKyJMr)

[[7]](#f_0015.xhtml_FNPTR-7)

[`en.wikipedia.org/wiki/Web_colors`](https://en.wikipedia.org/wiki/Web_colors)

[[8]](#f_0019.xhtml_FNPTR-8)

[`developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)

[[9]](#f_0019.xhtml_FNPTR-9)

[`developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

[[10]](#f_0023.xhtml_FNPTR-10)

[`www.iana.org/assignments/language-subtag-registry/language-subtag-registry`](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

[[11]](#f_0023.xhtml_FNPTR-11)

[`developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date)

[[12]](#f_0023.xhtml_FNPTR-12)

[`developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat)

[[13]](#f_0024.xhtml_FNPTR-13)

[`www.iana.org/assignments/language-subtag-registry/language-subtag-registry`](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

[[14]](#f_0026.xhtml_FNPTR-14)

[`caniuse.com/mdn-javascript_builtins_intl_listformat_format`](https://caniuse.com/mdn-javascript_builtins_intl_listformat_format)

[[15]](#f_0026.xhtml_FNPTR-15)

[`github.com/wessberg/intl-list-format`](https://github.com/wessberg/intl-list-format)

[[16]](#f_0026.xhtml_FNPTR-16)

[`www.iana.org/assignments/language-subtag-registry/language-subtag-registry`](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

[[17]](#f_0028.xhtml_FNPTR-17)

[`caniuse.com/mdn-javascript_builtins_intl_segmenter_segment`](https://caniuse.com/mdn-javascript_builtins_intl_segmenter_segment)

[[18]](#f_0028.xhtml_FNPTR-18)

[`github.com/flmnt/graphemer`](https://github.com/flmnt/graphemer)

[[19]](#f_0029.xhtml_FNPTR-19)

[`developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter#browser_compatibility`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter#browser_compatibility)

[[20]](#f_0029.xhtml_FNPTR-20)

[`www.iana.org/assignments/language-subtag-registry/language-subtag-registry`](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

[[21]](#f_0031.xhtml_FNPTR-21)

[`caniuse.com/mdn-javascript_builtins_string_normalize`](https://caniuse.com/mdn-javascript_builtins_string_normalize)

[[22]](#f_0032.xhtml_FNPTR-22)

[`caniuse.com/?search=Clipboard`](https://caniuse.com/?search=Clipboard)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 2 章

第二部分：使用正则表达式处理文本

JavaScript 的内置字符串方法非常适合基本的文本操作任务。但当你需要更高级的功能时，例如验证用户输入，它们可能就不够用了。这就是正则表达式（通常简称为 regex）成为你 JavaScript 编程工具包中不可或缺工具的原因。正则表达式提供了复杂的模式匹配能力，可用于复杂的文本验证。

正则表达式有几种流行的实现，每种都有其独特的匹配算法。特定实现的行为被称为其“风格”。不同的正则表达式风格具有不同的语法和功能集，并且彼此之间的兼容程度也各不相同。

在第二部分，你将通过不同的实践来掌握 JavaScript 的正则表达式风格。如果你是 JavaScript 正则表达式的新手，请通读介绍部分，以熟悉如何在代码中实现这些模式；否则，你可以直接跳到实践部分。

此外，你需要使用一个现代工具来测试你的模式，我们将在附录 3 中讨论。因此，如果你还没有合适的工具，请花点时间阅读附录 3，​*使用专用工具测试正则表达式*​，然后选择并设置一个正则表达式工具。你会很高兴拥有这个工具，尤其是在构建复杂的正则表达式时，它能帮助你避免错误。

| 实践 23 | 创建你的第一个正则表达式 |

在使用第 2 和第 3 部分的实践之前，你需要知道如何在代码中实现正则表达式。在 JavaScript 中，你有两种创建正则表达式的选项：可以使用 `RegExp()` 构造函数，也可以使用正则表达式字面量。使用字面量形式时，你需要将模式放在一对正斜杠（`/`）字符中，像这样：

[part_2/first_regex/first_regex_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/first_regex/first_regex_ex1.js)

```javascript
const re = /Hello/;
```

这个正则表达式模式由五个字符组成，告诉正则表达式引擎在字符串中查找与“Hello”直接匹配的内容。模式可以像单个字面字符（如“i”）一样简单。如果字符串中有多个“i”，它会匹配第一个。

例如，在字符串“If opportunity doesn’t knock, build a door,”中，正则表达式匹配的是“opportunity”中的“i”，而不是“build”中的。它也不匹配“If”中的“I”，因为那个单词使用了大写字母。正如你将在本部分后面学到的，你可以使用标志来配置你的正则表达式，使其在第一次匹配后继续搜索或忽略大小写。

让我们看另一个例子：

[part_2/first_regex/first_regex_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/first_regex/first_regex_ex2.js)

```javascript
const re = /123/;

const str1 = "123";
const str2 = "321";

console.log(re.test(str1)); // → true
console.log(re.test(str2)); // → false
```



运行此代码时，正则表达式引擎会尝试查找“1”后紧跟“2”，再紧跟“3”的模式。该模式存在于第一个字符串中，因此 `test()` 返回 `true`；但尽管第二个字符串包含相同的字符，由于顺序不正确，它们不被视为匹配项。

JavaScript 提供了多种方法来确定字符串中是否存在某种模式。`test()` 方法是最简单的一种。如果给定字符串中存在匹配项，它返回 `true`，否则返回 `false`。

我们也可以使用 `RegExp()` 构造函数获得相同的结果：

```javascript
const re = new RegExp("123");

const str1 = "123";
const str2 = "321";

console.log(re.test(str1)); // → true
console.log(re.test(str2)); // → false
```

与字面量形式不同，`RegExp()` 构造函数允许我们动态构建模式。例如，我们可以用它根据数组中的元素构建一个模式：

```javascript
const str = "Debuggers don't remove bugs. They show them in slow motion.";
const arr = ["bug", "flea", "mite", "midge"];
const re = new RegExp(arr.join("|"));

console.log(re.test(str)); // → true
```

正则表达式模式中的管道符号（`|`）的作用类似于 JavaScript 中的逻辑或（`||`）运算符。它匹配符号左侧或右侧的所有内容。在这个例子中，数组中有四个元素，我们用管道符将它们连接起来，这就像编写字面量形式 `/bug|flea|mite|midge/` 一样。主要区别在于 `RegExp()` 允许我们动态构建模式。

| 何时使用构造函数 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 请记住，字面量形式总是比构造函数形式更快。因此，仅在需要动态构建模式时才使用构造函数。 |

这两种形式的另一个区别是，使用 `RegExp` 构造函数时，需要对反斜杠和引号使用转义字符。比较一下：

```javascript
// 一个正则表达式模式
const re1 = new RegExp("\"\\d");

// 上述模式的字面量版本
const re2 = /"\d/;

console.log(re1.test('"3')); // → true
console.log(re2.test('"3')); // → true
```

要在已经用引号括起来的正则表达式模式中匹配引号字符，我们需要使用转义字符来表明该引号字符是字符串的一部分，而不是字符串的分隔符。编写相同模式的另一种方式是使用单引号作为模式字符串：`new RegExp('"\\d')`。

`\d` 是正则表达式中的一个元字符，用于匹配数字。如果我们不转义 `\d`，`RegExp()` 将会按字面意思匹配一个反斜杠后跟一个“d”：

```javascript
const re1 = new RegExp("\d");

console.log(re1.test("\d")); // → true
console.log(re1.test("3")); // → false
```

在字面量表示法中，模式被包含在正斜杠内，我们必须使用反斜杠来转义模式中出现的任何正斜杠。这是必要的，因为在字面量表示法中，正斜杠标记模式的结束，如果不转义，它将被解释为模式的结束。比较一下：

```javascript
// 一个正则表达式模式
const re1 = new RegExp("/");

// 上述模式的字面量版本
const re2 = /\//;

console.log(re1.test("/")); // → true
console.log(re2.test("/")); // → true
```

| 大小写敏感性 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | 默认情况下，正则表达式是区分大小写的。模式 `/abc/` 不会匹配 `Abc`，除非你使用一个名为 `ignoreCase` 的特殊标志来指示引擎忽略字母大小写的任何差异。你将在本部分稍后了解标志。 |

但找到直接匹配并不是正则表达式最大的优势。JavaScript 已经有 `indexOf()` 方法可以很好地完成这项工作。正则表达式旨在查找更复杂的模式，例如 `/\b(\w+)\s+\1\b/gi`，它可以查找重复的单词。

既然你已经了解了如何在 JavaScript 中实现正则表达式，你就准备好处理第 2 部分和第 3 部分中的食谱了。

| 食谱 24 | 使用 `^` 和 `$` 断言字符串的开头或结尾 |
| --- | --- |

### 任务

假设你的应用中有一个输入字段，允许客户输入订单号并跟踪他们的包裹。你想在将用户输入搜索到数据库之前，确保它是一个数字。如果你对正则表达式有点了解，你知道要匹配一个数字，可以使用 `\d`。要匹配一个或多个数字，可以在它后面加上一个加号，像这样：

```javascript
const input = "8751409";

function verifyDigits(input) {
  const re = /\d+/;
  return re.test(input);
}

verifyDigits(input); // → true
```

这个正则表达式如你所愿匹配了“8751409”。但它也会匹配像“123abc”或“abc123abc”这样的字符串：

```javascript
const input = "abc123abc";

function verifyDigits(input) {
  const re = /\d+/;
  return re.test(input);
}

verifyDigits(input); // → true
```

那么这里发生了什么？你的模式告诉正则表达式引擎匹配一个或多个数字，但没有告诉它在哪里匹配。因此，它成功匹配了字符串中间的数字并返回 `true`，即使字符串中还有其他不匹配的字符。

你需要的是一种在正则表达式中指定字符串开头和结尾的方法，这样它就不会匹配其他字符。

### 解决方案

在模式的开头放置一个脱字符（`^`），在结尾放置一个美元符号（`$`），像这样：

```javascript
const digits = "8757409";
const digits_and_letters = "875abc";

function verifyDigits(input) {
  const re = /^\d+$/;
  return re.test(input);
}

console.log(verifyDigits(digits)); // → true
console.log(verifyDigits(digits_and_letters)); // → false
```

现在正则表达式精确匹配了你要查找的短语！脱字符（`^`）断言字符串开头的位置，美元符号（`$`）断言字符串结尾的位置。

### 讨论



不要将 `^` 和 `$` 与 `startsWith()` 和 `endsWith()` 混淆。`^` 和 `$` 被称为零宽断言，这意味着它们不匹配实际字符，而是匹配文本中的位置。因此，在 `/^Hello$/` 中，脱字符 `^` 并不匹配输入中的“H”。相反，它断言在字面字符“Hello”之前没有其他字符。

同样，美元符号 `$` 也不匹配任何字符，它只是确保该位置是字符串的末尾。如果你想匹配字符串开头或结尾的特定字符，你应该使用 JavaScript 的 `startsWith()` 和 `endsWith()` 方法（参见配方 3，使用 `startsWith()` 和 `endsWith()` 匹配字符串的开头或结尾）。

| 多行标志会改变规则 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | 如果你使用多行标志，`$` 也会匹配换行符之前的位置，`^` 也会匹配换行符之后的位置。我们将在配方 41 中介绍多行标志，使用 `m` 标志强制 `^` 和 `$` 匹配行的开头和结尾。 |

使用 `^` 和 `$` 来断言字符串开头或结尾的位置，但使用多行标志时要小心，因为它会改变这些符号的工作方式。

正则表达式还提供了一种仅匹配整个单词的语法：`\b`。这种语法与 `^` 和 `$` 一起被称为边界。下一个配方将详细介绍单词边界（`\b`）。

| 配方 25 | 使用单词边界（`\b`）仅查找整个单词 |
| --- | --- |

### 任务

假设你想在文档中查找单词“green”。你尝试使用 `includes()` 方法，但它也匹配了其他包含“green”的单词，比如“greenhouse”和“evergreen”：

[part_2/word_boundary/word_boundary_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex1.js)

```javascript
const str1 = "We must reduce the emissions of greenhouse gases.";
const str2 = "An evergreen plant has leaves for the whole year.";

str1.includes("green"); // → true
str2.includes("green"); // → true
```

在“green”周围添加空格也不太行，因为单词后面可能跟着逗号，出现在换行符之前/之后，或者位于句子的开头/结尾等等：

[part_2/word_boundary/word_boundary_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex2.js)

```javascript
const str = "Blend together yellow and blue paint to make green.";

str.includes(" green "); // → false
```

你需要一个解决方案，仅在“green”是一个独立单词时才匹配它。

### 解决方案

在正则表达式模式中的“green”前后放置一个 `\b`，以排除其他单词：

[part_2/word_boundary/word_boundary_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex3.js)

```javascript
const re = /\bgreen\b/;
const str1 = "We must reduce the emissions of greenhouse gases.";
const str2 = "An evergreen plant has leaves for the whole year.";
const str3 = "Blend together yellow and blue paint to make green.";

re.test(str1); // → false
re.test(str2); // → false
re.test(str3); // → true
```

成功了！你只在“green”是一个独立单词而不是另一个单词的一部分时匹配了它。尽管单词周围有标点符号，你仍然能够找到“green”。让我们看看 `\b` 是如何找到整个单词的。

### 讨论

元字符 `\b` 匹配一个称为单词边界的位置。简单地说，这个元字符允许你只查找“整个单词”。一个位置只有在单词字符之前或之后不是另一个单词字符时，才符合单词边界的条件。

因此，`\b` 匹配单词第一个字符之前或最后一个字符之后的位置。单词字符包括 `a-z`、`A-Z`、`0-9` 和下划线。所以像空格（green beans）、引号（"green"）、逗号（green,）和句点（green.）这样的东西都被视为单词边界。

| 什么是元字符？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 当某些字符在正则表达式中使用时，它们会赋予搜索语法特殊的含义。这些字符被称为元字符（或特殊字符），允许你执行比仅仅搜索一段文本更高级的匹配。元字符可以表示诸如位置、数量或字符类型等概念。 |

仅匹配整个单词（比如 black，而不是 blacksmith）的需求很常见，`\b` 非常适合这种用途，但单词边界的用法可能比你想象的要多。让我们深入探讨一下如何使用 `\b`。

`\bgreen\b` 不会匹配“_green”或“green4”中的“green”，因为下划线和数字都是单词字符，而单词字符与另一个单词字符之间没有边界：

[part_2/word_boundary/word_boundary_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex4.js)

```javascript
const re = /\bgreen\b/;

re.test("_green"); // → false
re.test("green4"); // → false
```

然而，连字符确实符合单词分隔符的条件。所以，在我们的例子中，green-eyed 会匹配。我们人类可能将 green-eyed 视为一个单词，但正则表达式不这么认为：

[part_2/word_boundary/word_boundary_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex5.js)

```javascript
const re = /\bgreen\b/;

re.test("green-eyed"); // → true
```

撇号也是如此：`/\bcan\b/` 会匹配“I can't do it”，即使“can't”是一个缩写词，并且从英语意义上说是一个单词：

[part_2/word_boundary/word_boundary_ex6.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex6.js)

```javascript
const re = /\bcan\b/;

re.test("I can't do it"); // → true
```

带重音的字符也被视为单词分隔符（关于解决方法，请参见配方 53，使用 Unicode 属性转义匹配 Unicode 单词边界）：

[part_2/word_boundary/word_boundary_ex7.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex7.js)

```javascript
const re = /\bFianc\b/;

re.test("Fiancée"); // → true
re.test("Fiancee"); // → false
```

你不必在单词周围放一对 `\b`。你可以使用单个 `\b` 来只匹配一个边界：

[part_2/word_boundary/word_boundary_ex8.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex8.js)

```javascript
const re1 = /\bgreen/;
const re2 = /green\b/;

re1.test("evergreen"); // → false
re1.test("greenhouse"); // → true

re2.test("evergreen"); // → true
re2.test("greenhouse"); // → false
```

注意，当你将 `\b` 放在搜索字符串的开头（`/\bgreen/`）时，它只找到以“green”开头的单词；当放在末尾（`/green\b/`）时，只找到以“green”结尾的单词。

#### 使用 `\B` 表示非单词边界

`\B` 匹配 `\b` 不匹配的任何位置（任何非单词边界），因此我们说 `\B` 是 `\b` 的否定形式。在正则表达式中，这是一个常规约定：同一字母的小写和大写版本互为相反/否定形式。

`\B` 匹配一个字符之后或之前是相同类型字符的位置，例如在两个空格字符或两个字母之间。这里有一个例子：




[part_2/word_boundary/word_boundary_ex9.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex9.js)

```javascript
const re = /green\B/;
re.test("greenhouse"); // → true
re.test("green bay"); // → false
```

在 "greenhouse" 中，"green" 后面跟着相同类型的字符：一个单词字符。因此，测试返回 true。然而，在 "green bay" 中，"green" 后面跟着一个空格（不同类型），所以结果是 false。

| 在 RegExp 构造函数中使用 \b |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 当使用 RegExp 构造函数时，你必须用反斜杠转义 `\b` 元字符，因为你在普通字符串中编写模式，而不是在斜杠括起来的字面量中。代码标签不应出现在这里。 |

#### 使用 `Intl.Segmenter()` 代替

还记得配方 19 中的 `Intl.Segmenter()` 吗，使用 `Intl.Segmenter()` 计算字符串中的单词？如果你正在寻找一个纯 JavaScript 解决方案，你可以使用 `Intl.Segmenter()` 实现相同的结果：

[part_2/word_boundary/word_boundary_ex10.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/word_boundary/word_boundary_ex10.js)

```javascript
function includesWord(str, word) {
  let s = [...new Intl.Segmenter("en", {granularity: "word"}).segment(str)];
  return s.some(value => {
    return value.segment === word;
  });
}

includesWord("Her flashing green eyes.", "green");
// → true

includesWord("We must reduce the emissions of greenhouse gases.", "green");
// → false

includesWord("The green-eyed monster", "green");
// → true

includesWord("I can't do it", "can");
// → false
```

当你将粒度设置为单词时，`Intl.Segmenter()` 会在单词边界处分割字符串。然后你可以使用 `some()` 检查结果数组中的项目是否包含你要查找的单词，如果数组中至少有一个元素匹配该单词，`some()` 就会返回 true。这种方法与我们的正则表达式解决方案之间的一个区别在于它如何处理撇号：`\b` 将撇号视为单词分隔符，而 `Intl.Segmenter()` 则不会。

另一个区别是 `Intl.Segmenter()` 方法比正则表达式慢，特别是当你测试一大段文本时。因此，除非你想避免匹配带有撇号的单词，否则你应该坚持使用正则表达式。

在字符串中查找“完整单词”时使用单词边界（`\b`），但要小心重音字符、连字符和撇号，因为它们符合单词分隔符的条件。并使用单词边界的否定版本（非单词边界 `\B`）来匹配 `\b` 不匹配的位置。

| 配方 26 | 使用竖线（&#124;）匹配多个备选项之一 |
| --- | --- |

### 任务

假设你想匹配单词 "week" 的特定变体，包括 "weekend" 和 "weekly"，但不包括 "weekday"。你希望匹配发生在单词边界处，这样像 "Newsweek" 这样的其他单词就不会被算作匹配。你需要一种在正则表达式中定义备选模式的方法。

### 解决方案

使用竖线（`|`）形成一个交替。竖线字符会告诉正则表达式引擎匹配一系列模式中的任何一个：

[part_2/vertical_bar/vertical_bar_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/vertical_bar/vertical_bar_ex1.js)

```javascript
const re = /\bweek\b|\bweekend\b|\bweekly\b/;
re.test("How much do you earn per week?"); // → true
re.test("Employees are paid weekly."); // → true
re.test("The office is closed on the weekend."); // → true
re.test("Your story could be featured on Newsweek!"); // → false
```

正则表达式引擎匹配竖线左侧的所有内容或右侧的所有内容。此示例中的模式有三个备选项，每个都包含在一对单词边界中。因此，它只会匹配 "week"、"weekend" 或 "weekly"。

### 讨论

如果你想向模式添加其他符号，但又不想让它们成为交替的一部分，你可以使用括号。使用括号将限制交替的范围。

记住，竖线匹配左侧的所有内容或右侧的所有内容。因此，如果你想匹配 "this week" 或 "this weekend"，你可以写 `/\bthis (week|weekend)\b/`：

[part_2/vertical_bar/vertical_bar_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/vertical_bar/vertical_bar_ex2.js)

```javascript
const re = /\bthis (week|weekend)\b/;
re.test("Are you free this weekend?"); // → true
re.test("Are you free this week?"); // → true
re.test("weekend"); // → false
```

这个模式告诉正则表达式引擎找到一个单词边界，然后是 "this" 后跟一个空格，然后是 "week" 或 "weekend"，最后是另一个单词边界。

你也可以使用括号以更紧凑的形式重写本配方中的解决方案：

[part_2/vertical_bar/vertical_bar_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/vertical_bar/vertical_bar_ex3.js)

```javascript
const re = /\b(week|weekend|weekly)\b/;
re.test("How much do you earn per week?"); // → true
re.test("Employees are paid weekly."); // → true
re.test("The office is closed on the weekend."); // → true
re.test("Your story could be featured on Newsweek!"); // → false
```

结果是相同的，但模式更具可读性。由于此示例中的所有三个备选项都以相同的单词开头，我们可以通过如下方式重新表述正则表达式来进一步优化正则表达式引擎：

[part_2/vertical_bar/vertical_bar_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/vertical_bar/vertical_bar_ex4.js)

```javascript
const re = /\bweek(end|ly|)\b/;
re.test("How much do you earn per week?"); // → true
re.test("Employees are paid weekly."); // → true
re.test("The office is closed on the weekend."); // → true
re.test("Your story could be featured on Newsweek!"); // → false
```

括号中的选项告诉正则表达式引擎匹配 "end"、"ly" 或 nothing。括号末尾的空选项对于能够匹配 "week" 是必要的。或者，你可以使用量词使括号中的模式可选，像这样：`/\bweek(end|ly)?\b/`，这更符合惯例（参见配方 29，使用量词重复正则表达式的一部分）。

正则表达式引擎通常从左到右匹配列表中的单词。因此，将文本中出现概率最高的单词安排在列表的开头可能会略微提高引擎的性能。

记住，当你想匹配多个正则表达式选项之一时，利用交替，并添加括号来限制交替的范围。

| 配方 27 | 使用字符类匹配多个字符之一 |
| --- | --- |

### 任务

假设你想在文档中查找一个单词，即使它拼写错误。例如，单词 "license" 是英语中拼写错误最多的单词之一。你想编写一个模式来匹配文档中的 "license"、"licence"、"lisence" 或 "lisense"。

### 解决方案

使用字符类：

[part_2/character_class/character_class_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class/character_class_ex1.js)





| ​  | `const re = /li[sc]en[sc]e/;` |
| --- | --- |
| ​  |  |
| ​  | `re.test("A driver's license");` // → true |
| ​  | `re.test("A driver's lisense");` // → true |
| ​  | `re.test("A driver's licence");` // → true |
| ​  | `re.test("A shopping list");` // → false |

字符类仅匹配指定字符中的一个。在此代码中，指定字符是“s”和“c”，因此正则表达式匹配“license”、“licence”、“lisense”或“lisence”，但不匹配“liscense”。请记住，字符类只匹配一个字符。

### 讨论

某些字符会改变字符类的行为。如果在左方括号后放置一个脱字符（`^`），它会否定整个字符类。这意味着字符类将匹配任何不是指定字符的字符。

因此，`/[^license]/` 将匹配任何不是“l”、“i”、“c”、“n”、“s”和“e”的字符：

[part_2/character_class/character_class_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class/character_class_ex2.js)

| ​  | `const re = /[^license]/;` |
| --- | --- |
| ​  |  |
| ​  | `re.test("lie");` // → false |
| ​  | `re.test("list");` // → true |

此模式匹配“list”中的“t”，因此 `test()` 返回 true。你可能已经注意到，脱字符（`^`）与匹配字符串开头的那个字符相同（配方 24，使用 ^ 和 $ 断言字符串的开头或结尾）。虽然字符相同，但其含义完全不同。

这就像英文单词“arm”根据使用语境可以表示不同的意思（有时指身体的一部分，有时指提供武器）。

另外，请记住，脱字符只有在字符类的左括号后立即使用时才具有特殊含义。因此，`/[a^bc]/` 不会否定字符类，因为“^”将被视为普通字符。

与普通类一样，否定类必须匹配一个字符才能成功。例如，模式 `/Number[⁵]/` 匹配“Number6”但不匹配“Number”，因为该类期望一个字符：

[part_2/character_class/character_class_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class/character_class_ex3.js)

| ​  | `const re = /Number[⁵]/;` |
| --- | --- |
| ​  |  |
| ​  | `re.test("Number6");` // → true |
| ​  | `re.test("Number");` // → false |

使用字符类从多个字符中匹配一个字符，例如当你想考虑拼写错误或美式英语和英式英语之间的拼写差异时。

使用否定字符类来列出你不想出现在字符串中的字符。字符类的一个令人兴奋的方面是它能够匹配一系列字符，你将在下一个配方中了解这一点。

| 配方 28 | 使用字符类匹配字符范围 |
| --- | --- |

### 任务

假设你负责搜索扫描文档并筛选年龄在 20 到 40 岁之间的申请人。你需要提取的信息以“age:”开头。因此，你的正则表达式模式应匹配单词“age”，后跟一个冒号，后跟一个空格，然后是 20 到 40 之间的一系列数字。

根据你目前所学，你可以使用括号中的竖线来指定可能的匹配项，如下所示：

[part_2/character_class_range/range_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex1.js)

| ​  | `/Age: (2(0|1|2|3|4|5|6|7|8|9)|3(0|1|2|3|4|5|6|7|8|9)|40)/` |
| --- | --- |

但如果你想查找更大范围的数字怎么办？你需要一种更好的方法来定义正则表达式中的字符范围。

### 解决方案

使用字符类，并在你要查找的数字范围之间放置一个连字符：

[part_2/character_class_range/range_ex2_v1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex2_v1.js)

| ​  | `const re = /Age: (2[0-9]|3[0-9]|40)/;` |
| --- | --- |
| ​  |  |
| ​  | `re.test("Name: John | Age: 23");` // → true |
| ​  | `re.test("Name: Ana | Age: 54");` // → false |

当连字符出现在字符类中时，它被视为元字符。但有一个例外：如果它是类中的第一个或最后一个字符，它就不可能定义一个范围，因此它失去了特殊含义，被视为普通字符。

你甚至可以进一步简化模式，如下所示：

[part_2/character_class_range/range_ex2_v2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex2_v2.js)

| ​  | `const re = /Age: ([23][0-9]|40)/;` |
| --- | --- |
| ​  |  |
| ​  | `re.test("Name: John | Age: 23");` // → true |
| ​  | `re.test("Name: Ana | Age: 54");` // → false |

这里，`[23]` 匹配 2 或 3，`[0-9]` 匹配 0 到 9 范围内的单个数字。它们一起匹配 20 到 39 之间的数字。末尾的竖线告诉引擎匹配 20-39 或 40。

### 讨论

如果你的正则表达式仅涉及验证数字范围，你可以使用 JavaScript 的内置方法达到相同的效果。考虑以下示例：

[part_2/character_class_range/range_pure_js.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_pure_js.js)

```javascript
const str1 = "Name: John | Age: 23";
const str2 = "Name: Ana | Age: 54";

function verifyAge(str) {
  const index = str.indexOf("Age: ");
  const endIndex = index + 5;
  const age = str.slice(endIndex, endIndex + 2);
  if (age >= 20 && age <= 40) {
    return true;
  } else {
    return false;
  }
}

console.log(verifyAge(str1)); // → true
console.log(verifyAge(str2)); // → false
```

此代码执行以下步骤：

*   它在输入字符串中找到 `Age:` 的索引

*   它将子字符串 `Age:` 的长度加到索引上，以获取数字的位置

*   它使用 `slice()` 方法提取数字

*   然后它使用小于等于（`<=`）和大于等于（`>=`）运算符检查提取的年龄是否在有效范围内

让 JavaScript 判断数字是否在范围内通常更不容易出错。正则表达式学习者的一个常见错误是使用单个字符类定义双位数范围。模式 `[12-24]` 不匹配 12 到 24 之间的数字。相反，它匹配“1”、“2”或“4”（等同于 `[124]`）。

以下是正则表达式引擎解释 `[12-24]` 的方式：

*   `1` 匹配字符“1”

*   `2-2` 匹配“2”到“2”范围内的单个字符

*   `4` 匹配字符“4”

要定义匹配双位数范围的模式，我们需要使用两个字符类和一个竖线：

[part_2/character_class_range/range_ex3_v1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex3_v1.js)

| ​  | `const re = /1[2-9]|2[0-4]/;` |
| --- | --- |
| ​  |  |
| ​  | `re.test("10");` // → false |
| ​  | `re.test("15");` // → true |
| ​  | `re.test("24");` // → true |
| ​  | `re.test("25");` // → false |
| ​  | `re.test("015");` // → true |
| ​  | `re.test("240");` // → true |

这个模式缺少什么吗？是的，一对单词边界（`\b`）。没有单词边界，该模式也会匹配“015”和“150”。因此，要匹配 12 到 24 之间的双位数范围，我们的模式应该如下所示：





[part_2/character_class_range/range_ex3_v2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex3_v2.js)

```javascript
const re = /\b1[2-9]|2[0-4]\b/;
```

```javascript
re.test("10"); // → false
re.test("15"); // → true
re.test("24"); // → true
re.test("25"); // → false
re.test("015"); // → false
re.test("240"); // → false
```

我们用连字符定义的范围不仅限于数字。我们也可以定义字母的范围。例如，`[a-z]` 匹配任何小写字母，而 `[A-Z]` 匹配任何大写字母：

[part_2/character_class_range/range_ex4_v1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex4_v1.js)

```javascript
const re = /Group [A-Z]/;
```

```javascript
re.test("Group B"); // → true
re.test("Group 2"); // → false
```

我们甚至可以列出多个范围，像这样：

[part_2/character_class_range/range_ex4_v2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex4_v2.js)

```javascript
const re = /Group [A-Z0-9]/;
```

```javascript
re.test("Group B"); // → true
re.test("Group 2"); // → true
```

我们指定范围的顺序无关紧要。因此，`[A-Z0-9]` 与 `[0-9A-Z]` 是相同的。要列出我们不想包含的字符范围，我们可以使用脱字符（`^`）。如果我们使用 `/Group [^A-C]/`，该字符类将匹配“Group”后跟一个空格，再跟一个不是“A”、“B”或“C”的字符：

[part_2/character_class_range/range_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex5.js)

```javascript
const re = /Group [^A-C]/;
```

```javascript
re.test("Group A"); // → false
re.test("Group B"); // → false
re.test("Group C"); // → false
re.test("Group D"); // → true
re.test("Group 5"); // → true
```

### 使用预定义范围

匹配字符范围是正则表达式中最常见的任务之一。因此，正则表达式引擎提供了特殊字符作为匹配字符范围的简写。大多数简写由一个反斜杠和一个字符组成，例如 `\d`，它匹配一个数字字符。句点（`.`）是个例外。它是唯一一个前面没有反斜杠的简写字符类。

请将以下简写字符类列表收藏起来——它们迟早会派上用场。

#### 数字字符（`\d`）

`\d` 匹配任何 ASCII 数字字符，等同于 `[0-9]`。例如：

[part_2/character_class_range/range_ex6.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex6.js)

```javascript
const re = /\d/;
```

```javascript
re.test("5"); // → true
re.test("a"); // → false
```

#### 单词字符（`\w`）

`\w` 匹配任何 ASCII 单词字符，等同于 `[A-Za-z0-9_]`。请记住，在正则表达式中，下划线是一个单词字符：

[part_2/character_class_range/range_ex7.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex7.js)

```javascript
const re = /\w/;
```

```javascript
re.test("5"); // → true
re.test("a"); // → true
re.test("_"); // → true
re.test("*"); // → false
```

#### 空白字符（`\s`）

`\s` 匹配任何 Unicode 空白字符。例如：

[part_2/character_class_range/range_ex8.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex8.js)

```javascript
const re = /\s/;
```

```javascript
re.test("5"); // → false
re.test(" "); // → true
```

正如你将在本书后面看到的，`\s` 的一个有趣用途是从字符串中删除重复的空白字符（参见配方 62，删除重复的空白字符）。

#### 非数字字符（`\D`）

`\D` 匹配任何非数字字符，等同于 `[^\d]` 或 `[⁰-9]`：

[part_2/character_class_range/range_ex9.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex9.js)

```javascript
const re = /\D/;
```

```javascript
re.test("5"); // → false
re.test("a"); // → true
re.test(" "); // → true
```

| 否定简写 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | `\D`、`\W` 和 `\S` 分别是 `\d`、`\w` 和 `\s` 的否定形式。这意味着它们匹配与普通简写字符类相反的内容。 |

#### 非单词字符（`\W`）

`\W` 匹配任何非单词字符。是 `[^\w]` 和 `[^A-Za-z0-9_]` 的简写：

[part_2/character_class_range/range_ex10.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex10.js)

```javascript
const re = /\W/;
```

```javascript
re.test("5"); // → false
re.test("a"); // → false
re.test(" "); // → true
re.test("*"); // → true
```

#### 非空白字符（`\S`）

`\S` 匹配任何非空白字符。是 `[^\s]` 的简写：

[part_2/character_class_range/range_ex11.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex11.js)

```javascript
const re = /\S/;
```

```javascript
re.test("5"); // → true
re.test("a"); // → true
re.test(" "); // → false
re.test("*"); // → true
```

| 在哪里可以使用简写？ |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 简写可以出现在方括号的内部和外部。例如，`\s\d` 匹配一个空白字符后跟一个数字字符，而 `[\s\d]` 匹配单个空白字符或单个数字字符。 |

#### 单个字符（`.`）

句点（`.`）匹配除换行符之外的任何单个字符。例如：

[part_2/character_class_range/range_ex12.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/character_class_range/range_ex12.js)

```javascript
const re = /.*/;
```

```javascript
re.test("5"); // → true
re.test(" "); // → true
re.test("*"); // → true
re.test("abc"); // → true
```

注意最后一个测试对“abc”返回 true。这里，句点匹配的是“abc”中的“a”，而不是整个字符串。要匹配三个连续的字符，你可以使用正则表达式 `/.../`。或者，你可以使用 `/.{3}/`，它利用量词来指定要匹配的标记数量。你将在配方 29，使用量词重复正则表达式的一部分中学习量词。

在匹配跨越多行的字符时要小心。除非你使用特殊标志（参见配方 42，使用 s 标志强制 . 匹配换行符），否则句点不会匹配换行符。

你可以使用字符类来定义要匹配的字符范围。范围可以使用连字符（`-`）指定，并且不限于数字。要匹配不在特定范围内的字符，请在左方括号后立即使用脱字符（`^`）。要使用更紧凑的语法指定范围，你可以利用预定义的字符类。

| 配方 29 | 使用量词重复正则表达式的一部分 |

### 任务




假设你想为你的程序添加一个选项，允许用户使用 PIN 码登录。使用 PIN 码而非密码的主要好处是登录更快。我倾向于在离开时让电脑进入睡眠状态，即使只是短暂离开。方便的是，我的操作系统允许我仅用 PIN 码就能快速登录。

假设你想为你的应用程序实现类似的功能。你需要编写一个正则表达式模式，该模式需要 1) 验证输入是否为数字，并且 2) 确保数字位数在 4 到 6 位之间。

### 解决方案

在 `\d` 字符类后放置一对花括号，以指定数字应出现的次数：

[part_2/quantifiers/quantifiers_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex1.js)

```javascript
const re = /^\d{4,6}$/;

re.test("107"); // → false
re.test("1077"); // → true
re.test("107781"); // → true
re.test("1077815"); // → false
```

模式 `{n,m}` 允许我们匹配前面的项目至少 `n` 次，最多 `m` 次（`n` 和 `m` 必须是正整数）。

此代码中的正则表达式以脱字符（`^`）开头，以美元符号（`$`）结尾。我们不想匹配除 4-6 位数字输入之外的任何内容，因此我们用 `^` 和 `$` 来界定模式（关于脱字符和美元符号如何工作的进一步解释，请参阅配方 24，使用 ^ 和 $ 断言字符串的开头或结尾）。

如果没有 `$`，此模式将匹配像 "107781pass" 这样的字符串：

[part_2/quantifiers/quantifiers_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex2.js)

```javascript
/\d{4,6}/.test("107781pass"); // → true
```

### 讨论

我们可以使用量词来重复匹配一个标记或组。`{4}` 是一个量词，它告诉正则表达式引擎精确匹配其前面的项目四次。因此，模式 `[0-5]{4}` 等同于 `[0-5][0-5][0-5][0-5]`，但更易于阅读和编写。

如果我们使用量词来重复一个字符类，那么整个字符类将被重复，而不仅仅是它匹配的字符。例如，模式 `[car]{3}` 匹配由 "c"、"a" 和 "r" 组成的三个连续字符：

[part_2/quantifiers/quantifiers_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex3.js)

```javascript
const re = /[car]{3}/;

re.test("car"); // → true
re.test("arc"); // → true
re.test("carbon"); // → true (匹配前三个字符)
```

要重复字符类匹配的相同字符，我们可以使用反向引用（稍后在配方 46，使用反向引用引用匹配的字符串 中讨论）。

字符类是正则表达式中唯一一个量词没有特殊含义的地方。例如，`/[c{3}]/` 匹配单个字符 "c"、"{"、"3" 或 "}"。要在字符类之外消除量词的特殊含义，我们必须用反斜杠对其进行转义。例如：

[part_2/quantifiers/quantifiers_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex4.js)

```javascript
const re = /\{7\}/;

re.test("{7}"); // → true
re.test("7"); // → false
re.test("abc"); // → false
```

在此模式中，`\{` 按字面意思匹配字符 `{`。如果没有反斜杠，`{` 将表示量词的开始。

尽管花括号是正则表达式中常用的量词类型，但还有其他可用的量词。下一节将提供有关这些额外量词的信息。

### 量词的类型

量词指定要匹配的字符、组或字符类的出现次数。正则表达式中有六种形式的量词：零次或多次（`*`）、一次或多次（`+`）、零次或一次（`?`）、恰好 `n` 次 `{n}`、至少 `n` 次 `{n,}` 以及从 `n` 到 `m` 次 `{n,m}`。让我们逐一查看它们以及你可能如何使用它们。

#### 零次或多次（`*`）

星号匹配前面的项目零次或多次。假设我们想匹配单词 "play" 的所有动词形式，包括 "played"、"plays" 和 "playing"。通过在字符类（`\w`）后使用量词，我们可以告诉正则表达式匹配 "play" 以及其后可能出现的任何字符，只要它是单词字符：

[part_2/quantifiers/quantifiers_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex5.js)

```javascript
const re = /\bplay\w*\b/;

re.test("He plays for Cleveland"); // → true
re.test("France is playing England tomorrow."); // → true
re.test("Evans played very well."); // → true
re.test("Let's play a different game"); // → true
```

请注意，此模式也匹配像 "playful" 和 "playground" 这样的单词。要将匹配限制在一组特定的单词，我们可以使用竖线（参见配方 26，使用竖线 (|) 匹配多个备选项之一）。

#### 一次或多次（`+`）

加号匹配前面的项目一次或多次。例如，正则表达式 `/Go+al/` 尝试匹配字母 `G`，后跟一个或多个字母 `o`，然后是字母 `a` 和 `l`：

[part_2/quantifiers/quantifiers_ex6.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex6.js)

```javascript
const re = /Go+al!/;

re.test("Gooooooooal!"); // → true
re.test("Goal!"); // → true
re.test("Gal!"); // → false (期望至少一个 o)
```

#### 零次或一次（`?`）

问号匹配前面的项目零次或一次。例如，如果我们想匹配单词 "apple" 或其复数形式 "apples"，我们会写 `\apples?\`。此模式告诉正则表达式引擎匹配单词 "apple"，后跟零个或一个字母 "s"：

[part_2/quantifiers/quantifiers_ex7.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex7.js)

```javascript
const re = /apples?/;

re.test("An apple a day keeps the doctor away"); // → true
re.test("Peel and core the apples"); // → true
```

#### 恰好 `n` 次 `{n}`

指定前面的项目可以重复多少次。`n` 必须是正整数。例如，我们可以使用 `/\b\w{3}\b/` 来匹配字符串中的任何三个字母的单词：

[part_2/quantifiers/quantifiers_ex8.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex8.js)

```javascript
const re = /\b\w{3}\b/;

re.test("A car accident."); // → true
re.test("A driver's license"); // → false
```

#### 从 `n` 到 `m` 次 `{n,m}`

匹配前面的项目至少 `n` 次，最多 `m` 次。`n` 和 `m` 必须是正整数。我们已经看到这个模式在实际应用中。但是，让我们看另一个例子，以更好地理解它的工作原理：

[part_2/quantifiers/quantifiers_ex10.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex10.js)

```javascript
const re = /\bim{1,2}\w*?/;

re.test("immaculate"); // → true
re.test("impact"); // → true
re.test("insane"); // → false
```

这里，该模式尝试匹配一个单词边界，后跟字母 "i"，然后是一个或两个字母 "m"。因此，它匹配任何以 "im" 或 "imm" 开头的单词。

#### 至少 `n` 次 `{n,}`



{n,} 与 {n,m} 类似，都表示匹配前面的元素至少 n 次，但它没有第二个参数。例如，正则表达式 `/\d{2,}/` 匹配两个或更多数字：

[part_2/quantifiers/quantifiers_ex9.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/quantifiers/quantifiers_ex9.js)

```javascript
const re = /\d{2,}/;

re.test("1"); // → false
re.test("12"); // → true
re.test("123"); // → true
```

| 类似量词 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 模式 `{1,}` 等价于量词 `+`，`{0,}` 等价于 `*`，而 `{0,1}` 等价于 `?`。 |

使用量词来指定要匹配的字符或表达式的数量。不同类型的量词让你能够精确设置前面的元素应该被匹配多少次。

| 配方 30 | 使用捕获组将多个字符视为单个单元 |
| --- | --- |

### 任务

假设你想搜索一个文档档案，并检索出那些提到八月份日期的文档。你唯一的线索是日期有四种不同的格式。例如：“August 16,” “August 16th,” “Aug 16,” 或 “Aug 16th.”

要用正则表达式匹配这样的日期，你需要一种方法让 “August” 中的 “ust” 和 “16th” 中的 “th” 变为可选。

### 解决方案

要使某些字母可选，可以将它们用括号括起来进行分组，并在该组后面放置一个问号：

[part_2/capturing_group_p1/capturing_group_p1_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/capturing_group_p1/capturing_group_p1_ex1.js)

```javascript
const re = /\bAug(ust)?\s\d{1,2}(st|nd|rd|th)?\b/;

// 分组允许多种备选方案匹配
re.test("Aug 16"); // → true
re.test("August 16"); // → true
re.test("Aug 16th"); // → true
re.test("August 16th"); // → true
```

此正则表达式匹配 “Aug 1st,” “August 15th,” “Aug 22nd,” “August 31st” 等格式的日期。请注意，如果日期包含拼写错误，如 “August 16nd” 或 “Aug 1rd”，该模式仍然会匹配它们。

### 讨论

让我们逐步分析这个模式：

```
/\bAug(ust)?\s\d{1,2}(st|nd|rd|th)?\b/

● \b 断言一个单词边界
● Aug 逐字匹配字符 Aug
● (ust)? 第 1 个捕获组
  ○ ust 逐字匹配字符 ust
  ○ ? 匹配前面的标记零次或一次
● \s 匹配任何空白字符
● \d 匹配一个数字
  ○ {1,2} 匹配前面的标记一次或两次
● (st|nd|rd|th)?
  ○ 第 1 个备选方案 st：逐字匹配字符 st
  ○ 第 2 个备选方案 nd：逐字匹配字符 nd
  ○ 第 3 个备选方案 rd：逐字匹配字符 rd
  ○ 第 4 个备选方案 th：逐字匹配字符 th
  ○ ? 匹配前面的标记零次或一次
● \b 断言一个单词边界
```

正则表达式以单词边界 (`\b`) 开头，这允许我们匹配单词的开头。然后我们使用 `Aug(ust)?` 来匹配字符串 “Aug” 后跟一个可选的 “ust”，这告诉正则表达式匹配月份的 “Aug” 和 “August” 两种格式。之后，我们使用 `\s` 来匹配月份后的空白字符（空格、制表符等）。

对于日期，我们使用 `\d{1,2}` 来匹配一个或两个数字。带有范围 `1,2` 的花括号确保只匹配一个或两个数字。接下来，我们使用 `(st|nd|rd|th)?` 来匹配日期的后缀，包括 “st,” “nd,” “rd” 或 “th”。在所有元字符中，竖线的优先级最低：它匹配竖线左侧或右侧的所有内容。在这种情况下，我们需要通过将字符包裹在一对括号中来限制交替的范围。

然后我们使用问号使后缀变为可选。最后，我们以单词边界 (`\b`) 结束正则表达式，以匹配单词的结尾。

| 不要在字符类中使用捕获组 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | 无法在字符类中使用捕获组，因为字符类中的括号被视为字面字符。例如，`[x(y)]` 匹配 `x`、`(`、`y` 和 `)` 中的单个字符。 |

有时，将正则表达式的某一部分分组并将其视为单个单元很有用。你可以通过将字符封装在括号中来实现这一点。分组使你能够对整个组使用量词，将交替限制在模式的一部分，或者提取匹配的值以进行进一步处理（这是我们下一个配方的主题）。

| 配方 31 | 使用捕获组提取匹配的值 |
| --- | --- |

### 任务

假设你需要搜索一个具有 `.pdf` 扩展名的文件，并仅提取不带扩展名的文件名。通常，正则表达式返回整个匹配的字符串，但你希望有一个解决方案，使你能够识别并提取匹配字符串的特定部分以进行进一步处理。

### 解决方案

在你想要提取的模式特定部分周围放置一对括号：

[part_2/capturing_group_p2/capturing_group_p2_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/capturing_group_p2/capturing_group_p2_ex1.js)

```javascript
const re = /\b(\w+)\.pdf\b/;
const str = "Please download data_p2x53.pdf";

const result = str.match(re);

if (result) {
  console.log(result[1]);
} else {
  console.error("No match found.");
}

// 输出：
// → data_p2x53
```

你现在可以通过引用结果数组的第二项来访问文件名。

### 讨论

在这个例子中，我们使用了 `match()` 方法而不是 `test()`。与 `test()` 不同，后者给出一个是/否的答案（一个布尔值）表示是否找到匹配，`match()` 以数组的形式提供更详细的信息。我们可以使用结果数组的第二个元素 (`result[1]`) 来访问正则表达式中捕获组捕获的子字符串。由于 JavaScript 数组是零索引的，第二个元素位于索引 1。

注意调用 `match()` 的值的类型。与 `test()` 不同，后者是 `RegEx` 对象的属性，`match()` 是 `String` 对象的属性，因此必须在字符串上调用。

现在，让我们检查正则表达式：

```
/\b(\w+)\.pdf\b/

● \b 断言单词边界的位置
● (\w+) 第 1 个捕获组
  ○ \w 匹配任何单词字符
  ○ + 匹配前面的标记一次或多次
● \. 逐字匹配句点字符 .
● pdf 逐字匹配字符 pdf
● \b 断言一个单词边界
```

正则表达式模式以单词边界 (`\b`) 开头，这意味着匹配必须发生在单词的开头。接下来，我们使用 `(\w+)` 来匹配一个或多个单词字符。围绕 `\w+` 的括号表示该组应该被捕获并可供进一步使用。

之后，我们使用 `.pdf` 来匹配字面字符 “.pdf”，并再次使用 `\b` 来匹配单词边界，确保 “.pdf” 位于单词的末尾。将所有内容放在一起，这个正则表达式匹配任何以 “.pdf” 字符结尾的单词。

括号是正则表达式中的多功能工具。它们不仅让我们能够对标记进行分组并对其应用量词，还使我们能够提取匹配的值以进行进一步处理。但是，如果我们在左括号后放置特殊字符，括号的含义可能会改变。下一个配方将对此进行更多解释。




## 食谱 32：使用非捕获组从结果中排除分组

### 任务

假设你需要根据从体育博客上抓取的某位高尔夫球员个人资料中的信息，来跟踪该球员的排名。排名信息在一个字符串中，带有序数指示符，如“3rd”或“4th”。你只关心数字本身，不关心其后缀，并希望使用捕获组来提取它以进行进一步处理。

如果你使用 `/(\d{1,2})(st|nd|rd|th)/`，第二个括号也会捕获后缀，这是多余的。你需要一种方法来告诉正则表达式引擎不要捕获这些字母。

### 解决方案

在左括号后立即添加一个问号（`?`）和一个冒号（`:`）来创建一个非捕获组：

[part_2/non_capturing_group/non_capturing_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/non_capturing_group/non_capturing_ex1.js)

```javascript
const re = /(\d{1,3})(?:st|nd|rd|th)/;
const str = "Tiger Woods sits 16th in the latest World Golf Ranking.";

const match = str.match(re);

if (match) {
  console.log("Player Rank: " + match[1]); // → Player Rank: 16
}
```

你的正则表达式现在能够匹配序数“16th”，并且你可以通过结果数组的第二个元素来访问该数字。

### 讨论

本食谱中的模式匹配一个序数，但只记住第一个捕获组：数字。第二个组是非捕获的，因为在左括号后有一个问号和一个冒号。

因此，与捕获组不同，它不会从匹配的子字符串中捕获任何内容。在这里，“16th”是我们想要匹配的字符串，“16”是我们想要捕获的子字符串，而“th”是我们想要排除的子字符串。

让我们仔细看看这个模式：

```
/(\d{1,3})(?:st|nd|rd|th)/

● (\d{1,3}) 第 1 个捕获组
  ○ \d 匹配一个数字（等同于 [0-9]）
  ○ {1,3} 匹配前一个标记 1 到 3 次
● (?:st|nd|rd|th) 非捕获组
  ○ 第 1 个备选项：st 匹配字符 st
  ○ 第 2 个备选项：nd 匹配字符 nd
  ○ 第 3 个备选项：rd 匹配字符 rd
  ○ 第 4 个备选项：th 匹配字符 th
```

`match()` 方法返回关于结果的大量信息。在这个例子中，我们只对数组的第二个元素感兴趣，即不带序数指示符的排名数字，因此我们使用 `str.match(re)[1]`。

非捕获组可以像普通组一样拥有量词。在下面的例子中，最后的问号使该组成为可选的，因此该模式也能匹配非序数数字：

[part_2/non_capturing_group/non_capturing_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/non_capturing_group/non_capturing_ex2.js)

```javascript
const re = /(\d{1,3})(?:st|nd|rd|th)?/;
const str = "Tiger Woods sits 16 in the latest World Golf Ranking.";

const match = str.match(re);

if (match) {
  console.log("Player Rank: " + match[1]); // → Player Rank: 16
}
```

这个正则表达式末尾的问号与组内的问号无关。它只是告诉正则表达式引擎匹配该组零次或一次。

记住，要避免捕获匹配的子字符串，请使用非捕获组而不是普通组。当向现有模式添加更多分组时，你的代码也可能受益于使用非捕获组。这样，在修改模式时，你就不必进行重大更改。在某些引擎中，由于 JavaScript 不必将组添加到结果中，因此也有轻微的性能提升。

## 食谱 33：使用命名捕获组轻松读取分组

### 任务

假设你需要通过搜索日志文件来查找错误发生的确切时间。你知道时间格式为小时、分钟、秒和上午/下午指示符（HH:MM:SS XM）。为了提取每个时间片段，你创建了一个可以识别并分别捕获每个片段的模式。然而，随着模式中分组数量的增加，原本就晦涩的正则表达式语法变得更加难以阅读。考虑这个例子：

[part_2/named_capturing_group/ncg_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/named_capturing_group/ncg_ex1.js)

```javascript
const re = /(\d{2}):(\d{2}):(\d{2})\s(\w{2})/;
const match = "09:30:00 AM".match(re);

console.log(match[1]);
console.log(match[2]);
console.log(match[3]);
console.log(match[4]);
```

这些匹配项中哪一个代表分钟？哪一个代表秒？使用更具表达力的语法来分组这些片段可以大大减少代码中出现问题的可能性。

### 解决方案

使用命名捕获组：

[part_2/named_capturing_group/ncg_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/named_capturing_group/ncg_ex2.js)

```javascript
const re = /(?<hour>\d{2}):(?<min>\d{2}):(?<sec>\d{2})\s(?<period>\w{2})/;
const match = "09:30:00 AM".match(re);

console.log(match.groups.hour); // → 09
console.log(match.groups.min); // → 30
console.log(match.groups.sec); // → 00
console.log(match.groups.period); // → AM
```

命名捕获组使用更扩展的语法，形式为 `(?<name>...)`。因此，具有多个捕获组的模式可以更轻松地阅读和编辑。

### 讨论

命名捕获组是 ES2018 中引入的一种语法。有效的捕获组名称必须是以字母开头的字母数字序列。为了避免与现有属性名发生名称冲突，JavaScript 将所有命名组分配给一个单独的对象，称为 `groups`。

如果一个模式有一个可选的命名捕获组且该组未参与匹配，它仍会在 `groups` 对象上为该组创建一个属性。让我们通过在最后一个捕获组后放置一个问号使其成为可选的，看看会发生什么：

[part_2/named_capturing_group/ncg_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/named_capturing_group/ncg_ex3.js)

```javascript
const re = /(?<hour>\d{2}):(?<min>\d{2}):(?<sec>\d{2})\s?(?<period>\w{2})?/;

// 一个没有上午/下午的时间戳
const str = "09:30:00";

const match = str.match(re);

console.log(match.groups);
// → {hour: "09", min: "30", sec: "00", period: undefined}
```

在这个例子中，`period` 没有参与匹配，但它仍然包含在 `groups` 对象中。即使正则表达式中没有命名组，`groups` 对象在结果中也是可用的：

[part_2/named_capturing_group/ncg_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/named_capturing_group/ncg_ex4.js)

```javascript
const re = /\w+/;
const match = "abc".match(re);

console.log("groups" in match); // → true
```

也可以使用编号引用来访问命名组。当然，使用编号引用会违背我们本食谱的目的（轻松读取分组的值）。但是，当你只想提高代码中正则表达式部分的可读性时，可能会发现编号引用很有用：





[part_2/named_capturing_group/ncg_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/named_capturing_group/ncg_ex5.js)

```javascript
const re = /(?<hour>\d{2}):(?<minute>\d{2}):(?<second>\d{2})/;
const match = "09:30:00".match(re);

console.log(match[0]); // → 09:30:00
console.log(match[1]); // → 09
console.log(match[2]); // → 30
console.log(match[3]); // → 00
```

在编写包含多个捕获组的模式时，利用命名捕获组语法可以方便地编辑模式并读取结果。

## 配方 34：使用特殊替换模式

### 任务

假设你有一个私有群组网页，成员们同意与其他成员分享他们的联系方式。你不想对网站接受的电话号码格式施加任何限制，只要求它由十位数字组成。因此，用户可能会输入 `123-456-7890`、`123 456 7890` 或 `(123)4567890`。

但你希望将这些数字转换为格式化的电话号码，以便在整个网站中统一显示，例如 `(123) 456-7890`。为此，你首先需要移除号码中现有的任何格式，然后按照你想要的方式进行格式化。

### 解决方案

通过将非数字字符替换为空字符串来移除所有格式：

[part_2/replacement_patterns/replacement_ex1_p1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex1_p1.js)

```javascript
const phoneNum = "123-456-7890";
const re = /\D/g;

phoneNum.replace(re, ""); // → "1234567890"
```

要格式化号码，可以使用捕获组来匹配电话号码的不同部分，并使用替换模式引用每个部分：

[part_2/replacement_patterns/replacement_ex1_p2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex1_p2.js)

```javascript
const phoneNum = "1234567890";
const re = /(\d{3})(\d{3})(\d{4})/;

phoneNum.replace(re, "($1) $2-$3"); // → "(123) 456-7890"
```

你的最终代码应该如下所示：

[part_2/replacement_patterns/replacement_ex1_final.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex1_final.js)

```javascript
const phoneNum = "123-456-7890";

function formatPhoneNumber(num) {

  // 移除非数字字符
  num = num.replace(/\D/g, "");

  // 格式化号码
  num = num.replace(/(\d{3})(\d{3})(\d{4})/,
    "($1) $2-$3");

  return num;
}

formatPhoneNumber(phoneNum); // → "(123) 456-7890"
```

成功：现在，无论用户输入何种格式，你都得到了一个格式统一、可显示的电话号码。

### 讨论

在这个配方中，我们使用 `replace()` 方法来执行正则表达式模式。`replace()` 接受一个正则表达式作为其第一个参数，尝试在给定字符串中查找匹配项，并将其替换为第二个参数。第一个正则表达式只包含一个元字符：`\D`，它匹配任何非数字字符。当我们将其与全局标志 (`g`) 一起使用时，就得到了一个移除了所有非数字字符的字符串。

第二个正则表达式用于格式化号码。当我们使用捕获组时，匹配的输入字符串会被存储在内存中，以便后续调用。在这个例子中，我们通过使用特殊替换模式 `$1`、`$2` 和 `$3` 分别调用第一、第二和第三个捕获组。

特殊替换模式以美元符号开头，在 `replace()` 方法的第二个参数中使用时具有特殊含义。最终结果是一个格式化好的电话号码，可以呈现给最终用户。

### 探索其他特殊替换字符

除了 `$n`，还有其他特殊字符允许重用匹配文本的部分。这些字符是替换字符串中唯一接受的特殊构造，因此像 `\w` 这样的元字符是无效的。同样，特殊替换字符仅在替换字符串中有效，在正则表达式模式中没有特殊含义。

#### `$<Name>`

包含一个命名捕获组。以下是如果使用命名捕获组编写本配方解决方案的示例：

[part_2/replacement_patterns/replacement_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex3.js)

```javascript
const phoneNum = "123-456-7890";

function formatPhoneNumber(num) {

  // 移除非数字字符
  num = num.replace(/\D/g, "");

  // 格式化号码
  num = num.replace(/(?<area>\d{3})(?<exchange>\d{3})(?<line>\d{4})/,
    "($<area>) $<exchange>-$<line>");

  return num;
}

formatPhoneNumber(phoneNum); // → "(123) 456-7890"
```

关于命名捕获组的进一步解释，请参阅配方 33，使用命名捕获组轻松读取组。

#### `$n`

包含第 n 个捕获组，其中 `n` 是一个正整数。你已经见过这个特殊字符的实际应用，但这里我们将其列出以供比较：

[part_2/replacement_patterns/replacement_ex7.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex7.js)

```javascript
const str = "cold & hot";
const re = /(cold)\s*&\s(hot)/;

str.replace(re, "$2 & $1"); // → "hot & cold"
```

> **仅在正则表达式中可用**
>
> `$n` 和 `$<Name>` 构造仅在模式是正则表达式时才具有特殊含义。在字符串中，它们被视为字面量。

#### `$&`

包含匹配子字符串的副本。例如：

[part_2/replacement_patterns/replacement_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex4.js)

```javascript
const str = "FAT is a computer file system architecture";
const re = /FAT/;

str.replace(re, "$& (File Allocation Table)");
// → "FAT (File Allocation Table) is a computer file system architecture"
```

#### `$'`

美元符号后跟一个撇号，包含匹配子字符串之后的输入部分。例如：

[part_2/replacement_patterns/replacement_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex5.js)

```javascript
const str = "#3";
const re = /#/;

str.replace(re, "#$'"); // → "#33"
```

#### `` $` ``

美元符号后跟一个反引号，包含匹配子字符串之前的输入部分：

[part_2/replacement_patterns/replacement_ex6.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex6.js)

```javascript
const str = "1000 liter";
const re = /liter/;

str.replace(re, "liter = $`kg"); // → "1000 Liter = 1000 kg"
```

有时撇号和反引号之间的区别可能难以看清。记住区别的一个方法是，反引号指向后方，因此它给你的是匹配之前的字符串。

#### `$$`

包含一个美元符号 (`$`)：

[part_2/replacement_patterns/replacement_ex8.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_patterns/replacement_ex8.js)

```javascript
const str = "€700";
```





### 任务

假设你的任务是为网站的博客添加不同服务的定价。更具体地说，你需要添加汽车服务中心更换轮胎的费用。在你的第一次尝试中，你提出了这样一个解决方案：

[part_2/neutralizing_replacement/nrp_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/neutralizing_replacement/nrp_ex1.js)

```javascript
const str = "In our shops, tire change takes about 15 minutes.";
const re = /\b(tire change)\b/;

str.replace(re, "$1 (which cost $10 for each tire)");
// → "In our shops, tire change (which cost tire change0 for each tire)
// takes about 15 minutes."
```

这个正则表达式试图在字符串中找到短语“tire change”并在括号中添加费用。它使用了`$1`形式的特殊替换模式，但由于正则表达式将`$10`视为一个特殊替换模式，导致结果无法使用。

你需要一个解决方案来消除`$10`中`$1`的特殊含义（该`$1`在模式中有对应的捕获组），并按字面意思使用这些字符。

### 解决方案

用另一个美元符号转义美元符号：

[part_2/neutralizing_replacement/nrp_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/neutralizing_replacement/nrp_ex2.js)

```javascript
const str = "In our shops, tire change takes about 15 minutes.";
const re = /\b(tire change)\b/;

str.replace(re, "$1 (which cost $$10 for each tire)");
// → "In our shops, tire change (which cost $10 for each tire) takes
// about 15 minutes."
```

成功了！美元符号消除了`$1`的特殊含义，因此正则表达式引擎将其识别为字面字符。

### 讨论

在这个示例中，正则表达式只有一个捕获组。但是，如果你尝试引用一个实际不存在的组会发生什么？如果你在替换文本中输入`$2`，它将不对应任何内容。例如：

[part_2/neutralizing_replacement/nrp_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/neutralizing_replacement/nrp_ex3.js)

```javascript
const str = "In our shops, tire change takes about 15 minutes.";
const re = /\b(tire change)\b/;

str.replace(re, "$1 (which cost $20 for each tire)");
// → "In our shops, tire change (which cost $20 for each tire) takes
// about 15 minutes."
```

如果你在替换字符串中使用两位数的引用，结果将取决于模式中捕获组的数量。如果你有十个捕获组并使用`$10`，它指的是第十个捕获组。如果你的捕获组较少，`$10`只会使用第一个数字（指代第一个捕获组），并将`0`作为字面替换字符串。这就是本示例第一个例子中发生的情况：“cost $10”中的“$1”引用了“tire change”，而“0”被视为字面字符。

本示例的要点是使用`$$`来消除替换模式的特殊含义。

## 食谱 36：使用函数作为替换模式

### 任务

假设你的任务是改进一个在线房地产市场，该市场以平方英尺为单位列出房产规格。你需要编写一段代码，找到平方英尺的值，并在括号中提供平方米版本，以便国际买家能够轻松理解。

### 解决方案

首先创建一个将平方英尺值转换为平方米（`m2`）的函数：

```javascript
function convertToM2(sqft) {
  // remove non-digit characters
  sqft = sqft.replace(/\D/g, "");

  // convert sqft to m2
  const m2 = sqft * 0.0929;

  // round to two decimal places and return it
  return m2.toFixed(2);
}
```

现在，你需要一个函数，它接收一个字符串作为输入，并扫描其中数字后跟单位（如“sqft”、“sq. ft”或“sq ft”）的部分。一旦找到匹配项，你希望调用`convertToM2()`函数将该值转换为平方米，然后将转换结果附加到原始匹配值后面。

这就是使用函数作为替换参数的用武之地：

```javascript
function appendM2ToSqft(str) {
  return str.replace(/\d+,?\d+\s(sqft|sq\.?\sft)/ig, (match) => {
    return `${match} (${convertToM2(match)} m2)`;
  });
}
```

最终代码如下所示：

[part_2/replacement_fn/replacement_fn_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_fn/replacement_fn_ex1.js)

```javascript
const str = "3 Beds, 2.5 baths, 1,850 Sq. Ft";

// Convert sqft to m2
function convertToM2(sqft) {
  // Remove non-digit characters
  sqft = sqft.replace(/\D/g, "");

  // Convert sqft to m2
  const m2 = sqft * 0.0929;

  // Round to two decimal places and return it
  return m2.toFixed(2);
}

// Match sqft in the string, have it converted to m2,
// wrap parentheses around the result, and append it to sqft
function appendM2ToSqft(str) {
  return str.replace(/\d+,?\d+\s(sqft|sq\.?\sft)/ig, (match) => {
    return `${match} (${convertToM2(match)} m2)`;
  });
}

appendM2ToSqft(str);
// → "3 Beds, 2.5 baths, 1,850 Sq. Ft (171.86 m2)"
```

使用这段代码，你可以同时以平方英尺和平方米列出房产的面积。

### 讨论

让我们从检查正则表达式模式开始：

```
/\d+,?\d+\s(sqft|sq\.?\sft)/ig
```

*   `\d` 匹配一个数字
    *   `+` 匹配前一个标记一到无限次
*   `,` 按字面意思匹配字符“,”
    *   `?` 匹配前一个标记零次或一次
*   `\d` 匹配一个数字
    *   `+` 匹配前一个标记一到无限次
*   `\s` 匹配任何空白字符
*   `(sqft|sq.? ft)` 第 1 个捕获组
    *   `sqft` 第 1 个备选项
        *   `sqft` 按字面意思匹配字符“sqft”
    *   `sq\.?\sft` 第 2 个备选项
        *   `sq` 按字面意思匹配字符“sq”
        *   `\.` 按字面意思匹配一个句点
        *   `?` 匹配前一个标记零次或一次
        *   `\s` 匹配任何空白字符
        *   `ft` 按字面意思匹配字符“ft”
*   标志
    *   `i` 启用不区分大小写的匹配
    *   `g` 启用全局匹配，表示我们希望查找所有匹配项，而不是在第一个匹配项后停止

`replace()` 方法接受字符串或函数作为替换参数。如果你使用一个函数，它将为每个匹配项执行，其输出将成为替换文本。




替换函数具有以下语法：

[part_2/replacement_fn/replacement_fn_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/replacement_fn/replacement_fn_ex2.js)

```javascript
function replacer(match, p1, p2, /* …, */ pN, offset, string, groups) {
  return replacement;
}
```

第一个参数包含匹配的字符串（类似于 `$&`）。如果存在捕获组，它们将紧随第一个参数之后可用（`p1`、`p2`、`/* …, */ pN`）。

下一个参数提供匹配字符串的偏移量。因此，如果你有一个字符串 "Hello" 和一个搜索模式 "ll"，偏移量将是 3。还有一个 `string` 参数包含整个提供的字符串。

最后，如果你的模式中至少有一个命名捕获组，`groups` 参数将可用。在这个示例中，我们只使用第一个参数，因此省略了其他参数。

在 `replacer` 函数内部，我们使用模板字面量获取 `match` 的值，并将其传递给 `convertToM2()` 函数。`convertToM2()` 首先通过将非数字字符替换为空字符串来去除字符串中的非数字字符。然后执行转换并返回结果。结果是一个包含括号内平方米值的字符串，该字符串被附加到原始匹配字符串之后。

当你需要在替换字符串中执行计算或处理匹配值时，请利用替换函数。

## 配方 37：使用反斜杠转义元字符

### 任务

假设你有一个引语数组，其中使用方括号来包含引语中不属于原始引语的词语：

```javascript
const quotes = [
  "The children [Hansel and Gretel] found a house made of candy.",
  "Fortune favors the bold.",
  "They [France] are playing against England tomorrow.",
  "Everything you’ve ever wanted is on the other side of fear.",
  // ...
];
```

你想要找到那些包含方括号的实例，以便将它们添加到一个新的集合中用于搜索目的：

```javascript
const quotesWithMod = [
  "The children [Hansel and Gretel] found a house made of candy.",
  "They [France] are playing against England tomorrow.",
];
```

由于方括号在正则表达式中具有特殊含义，你需要一种方法来转义方括号字符以匹配实际的方括号。

### 解决方案

在方括号前加上反斜杠（`\`）以匹配实际的方括号：

[part_2/backslash/backslash_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/backslash/backslash_ex1.js)

```javascript
const quotes = [
  "The children [Hansel and Gretel] found a house made of candy.",
  "Fortune favors the bold.",
  "They [France] are playing against England tomorrow.",
  "Everything you’ve ever wanted is on the other side of fear.",
  // ...
];

const quotesWithMod = [];
const re = /\[\w+(?:\s\w+)*\]/;

quotes.forEach(quote => {
  if (re.test(quote)) {
    quotesWithMod.push(quote);
  }
});

console.log(quotesWithMod);

// log:
// [
// "The children [Hansel and Gretel] found a house made of candy.",
// "They [France] are playing against England tomorrow."
// ]
```

现在你有了一个单独的数组，其中包含引语中不属于原始引语的词语。

### 讨论

我们示例中的正则表达式匹配任何包含在方括号中的文本，这些文本可能包含一个或多个由空格分隔的单词。注意 `[` 和 `]` 前面的反斜杠字符。如果没有反斜杠，这些方括号将被视为字符类。`\w` 和 `\s` 是不同的：它们前面的反斜杠是表达式的一部分，并创建了简写字符类（参见配方 28，使用字符类匹配字符范围）。

当反斜杠后跟某些字符时，它在正则表达式中具有特殊含义。例如，`\n` 将表示换行符，`\s` 将匹配空白字符。但我们也可以使用反斜杠来转义元字符。当我们想消除元字符的特殊含义并将其用作字面字符时，我们需要在它前面加上一个反斜杠。例如，要匹配一个反斜杠后跟字母 "s"，我们写 `\\s`。

让我们逐步查看正则表达式模式：

```
/\[\w+(?:\s\w+)*\]/

● \[ 匹配字符 "["
● \w 匹配一个单词字符（ASCII 字母、数字或下划线）
  ○ + 匹配前一个标记一到无限次
● (?:\s\w+)* 非捕获组
  ○ (?: 表示非捕获组的开始
  ○ \s 匹配一个空白字符
  ○ \w 匹配单个单词字符（ASCII 字母、数字或下划线）
  ○ + 匹配前一个标记一到无限次
  ○ ) 关闭非捕获组
  ○ * 匹配前一个标记零到无限次
● \] 匹配字符 "]"
```

在第 12 行，我们尝试使用 `forEach()` 方法遍历 `quotes` 数组中的每个引语。在循环内部，我们在正则表达式上调用 `test()` 方法，以检查当前引语是否包含一个包含在方括号中的单词。如果测试返回 `true`，我们使用 `push()` 方法将当前引语添加到 `quotesWithMod` 数组中。

最终，`quotesWithMod` 数组将包含 `quotes` 数组中所有包含方括号内单词的引语。

> **转义普通字符**
>
> ![images/aside-icons/tip.png](img/tip.png) 如果你尝试转义一个不是元字符的字符，该字符将被视为字面字符，不会对其产生任何影响。换句话说，转义非元字符不会对引擎解释该字符产生任何影响。这里有一个例子：代码标签不应该在这里。但这个规则有一个例外：如果你设置了 `u` 标志，引擎将对不必要地使用反斜杠执行更严格的规则并抛出错误。有关 `u` 标志的更多信息，请参见配方 43，使用 u 标志启用 Unicode 功能。

记住，当你想消除元字符的特殊含义并将其用作正则表达式模式中的字面字符时，可以使用反斜杠。

## 配方 38：使用问号创建懒惰量词

### 任务

假设你的任务是编写一个脚本，通过删除所有注释来减小 HTML 文件的大小。HTML 注释的语法是 `<!-- Comment -->`。因此，要完成此任务，你可能认为只需要删除注释语法的开始和结束括号以及它们之间的任何字符：

[part_2/lazy_quantifiers/lazy_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/lazy_quantifiers/lazy_ex1.js)

```javascript
const re = /<!--.*-->/;
const str = "HTML comment: <!-- I'm a comment -->";

str.replace(re, ""); // → "HTML comment: "
```

这里，句点（`.`）匹配任何字符（换行符除外），量词 `*` 告诉引擎执行零次或多次。此模式适用于单行注释。那么跨越多行的注释呢？

由于句点（`.`）不匹配换行符，正则表达式将失败。一个常见的解决方法是使用字符类，如 `[\d\D]`，来代替句点。`\d` 匹配任何数字字符，`\D` 匹配其他所有字符。结合使用，它们可以让你匹配任何字符：




[part_2/lazy_quantifiers/lazy_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/lazy_quantifiers/lazy_ex2.js)

```javascript
const re = /<!--[\d\D]*-->/;
const str = `HTML comment: <!-- I'm a comment -->`;
str.replace(re, ""); // → "HTML comment: "
```

但你的代码应该能够移除所有注释，而不仅仅是一个。因此，在正则表达式末尾添加一个 `g` 标志：

[part_2/lazy_quantifiers/lazy_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/lazy_quantifiers/lazy_ex3.js)

```javascript
const re = /<!--[\d\D]*-->/g;
const str = `HTML comment: <!-- I'm a comment --> Another comment: <!-- I'm a comment -->`;
str.replace(re, ""); // → "HTML comment: "
```

`g` 标志告诉正则表达式引擎在整个字符串中搜索模式的所有匹配项，而不是在找到第一个匹配项后就停止。

现在你又遇到了一个问题！该模式匹配了第一个注释的开始括号以及之后的所有内容，直到最后一个注释的结束括号。原因是量词——在这个例子中是 `*`——是贪婪的！它们会尝试匹配尽可能多的前导标记，而这并不是你完成此任务所期望的。

你需要一种方法来改变量词的行为。

### 解决方案

通过在 `*` 量词后放置一个问号，使其变为惰性量词：

[part_2/lazy_quantifiers/lazy_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/lazy_quantifiers/lazy_ex4.js)

```javascript
const re = /<!--[\d\D]*?-->/g;
const str = `HTML comment: <!-- I'm a comment --> Another comment: <!-- I'm a comment -->`;
str.replace(re, "");
// → "HTML comment: "
// Another comment: "
```

你的正则表达式现在能够精确地匹配每个注释了。

### 讨论

正如你在配方 29 使用量词重复正则表达式的一部分 中所学，`+` 量词允许你匹配前导标记一次或多次。因此，模式 `\w+` 匹配字符串中的一个或多个单词字符。

但在像 "str" 这样的字符串中，`\w+` 应该匹配 "s" 还是 "str"？正则表达式引擎如何在匹配 "一个" 或 "多个" 字符之间做出决定？量词默认是贪婪的，会尽可能多次地匹配前一个标记。问号强制量词采取相反的方法（非贪婪），并尽可能少地匹配。比较一下：

[part_2/lazy_quantifiers/lazy_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/lazy_quantifiers/lazy_ex5.js)

```javascript
const str = "str";
str.match(/\w+?/)[0]; // → "s"
str.match(/\w+/)[0]; // → "str"
```

本配方中的模式 `[\d\D]*?` 匹配零个或多个任何字符（包括数字和非数字），同时尝试匹配尽可能少的字符。结果是匹配第一个出现的 `-->`，而不是最后一个。

| 惰性的别名 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 惰性量词也被称为非贪婪或不情愿的。 |

| 占有量词 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | JavaScript 不支持占有量词。占有量词类似于贪婪量词，但在某些情况下提供更好的性能。 |

请记住，在量词（包括 `*`、`+`、`?` 或 `{}`）之后立即使用问号会使该量词变为惰性。

| 配方 39 | 使用 g 和 i 标志进行全局和不区分大小写的匹配 |
| --- | --- |

### 任务

假设你的任务是为现有公司网站创建一个美国版本。你需要搜索网页内容，找到单词 "tyre" 的所有实例，包括其复数形式 "tyres"，并将其替换为美式拼写 "tire"。搜索必须忽略字母大小写，因此它也能匹配句首的 "Tyre"。

另一个要求是在字符串中找到所有可能的匹配项。因此，引擎不会在找到第一个匹配项后就停止搜索，而是必须继续在字符串的其余部分中寻找更多匹配项。手动完成所有这些工作需要大量时间。幸运的是，正则表达式标志可以拯救局面。

| 再看一次？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 你已经在前面的配方中看到过 `i` 和 `g` 标志的实际应用。本配方再次审视它们，以巩固你对它们的理解。 |

### 解决方案

在模式末尾放置 `i` 和 `g`：

[part_2/flag_global_insensitive/gi_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_global_insensitive/gi_ex1.js)

```javascript
const str = `Tyre pressure is expressed as pounds per square inch (PSI). Proper tyre pressure is necessary for optimal handling. It's important to inspect your tyres every month for wear.`;
const re = /\b(t)yre(s)?\b/gi;
str.replace(re, "$1ire$2");
// → "Tire pressure is expressed as pounds per square inch (PSI).
// Proper tire pressure is necessary for optimal handling. It's important
// to inspect your tires every month for wear."
```

任务完成！字符串中所有 "tyre" 的实例都被替换为 "tire"。

### 讨论

在正则表达式字面量中，可以通过在终止模式的正斜杠后添加单字母标志（也称为修饰符）来指定选项。通常，`replace()` 方法只替换字符串中指定模式的第一个匹配项。但在这里，我们使用了全局搜索标志 (`g`)，它指示引擎继续搜索其他模式匹配项。

`i` 标志补充了 `g` 标志，要求引擎以不区分大小写的方式执行匹配。以下是此正则表达式中每个标记的工作方式：

| 标记 | 描述 |
| --- | --- |
| `\b` | 断言在单词边界的位置 |
| `(t)` | 第 1 个捕获组 |
| `t` | 字面匹配字符 "t" |
| `yre` | 字面匹配字符 "yre" |
| `(s)?` | 第 2 个捕获组 |
| `s` | 字面匹配字符 "s" |
| `?` | 匹配前一个标记零次或一次（贪婪） |
| `\b` | 断言在单词边界的位置 |
| **标志** | |
| `g` | 全局匹配 |
| `i` | 不区分大小写匹配 |

注意 `replace()` 第二个参数中的特殊字符 `$1` 和 `$2`。这些字符在替换字符串中具有特殊含义。模式 `$n` 包含第 n 个捕获组匹配的值。

这里，`$1` 指的是第一个捕获组匹配的字符，`$2` 指的是第二个捕获组匹配的字符。因此，如果模式匹配到首字母大写的单词 "Tyre"，该特定单词将被替换为 "Tire"。

类似地，如果模式匹配到单词 "tyres" 中可选的 "s"，该单词将被替换为 "tires"。要了解更多关于特殊替换模式的信息，请参阅配方 34 使用特殊替换模式。

JavaScript 的正则表达式风格支持七个可选标志，包括 `d`、`g`、`i`、`m`、`s`、`u` 和 `y`。与 `g` 类似，这些标志放在字面量形式的闭合分隔符之后，或作为第二个参数传递给 `RegExp()` 构造函数。我们将在后续的配方中逐一介绍这些标志。

| 配方 40 | 使用 d 标志生成匹配的索引 |
| --- | --- |

### 任务




假设你正在构建一个用于检测 JavaScript 代码中错误和潜在问题的工具。你需要该工具能够检测变量和函数名中保留字的使用，并向用户发出警告。

理想情况下，你希望程序能精确指出代码中误用保留字的具体位置，而不仅仅是输出行号。因此，如果代码中有一个使用了保留字的变量赋值，如下所示：

| ​ | `let` `default` = 7; |

你希望这样指示错误：

| ​ | `let` `default` = 7; |

| ​ | `↑`------ 无效的变量名 |

为了实现这个任务，你需要一个正则表达式，它能提供匹配项的起始和结束索引。

### 解决方案

将提供的代码逐行发送到一个函数中，该函数用于查找无效的变量/函数名。使用 `d` 标志来获取名称的起始和结束索引：

[part_2/flag_indices/indices_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_indices/indices_ex1.js)

```javascript
// 你想要检查的 JavaScript 代码。
// 在生产环境中，你可能会使用 FileReader API
// 或 textarea 来获取代码。
const code = `
let a = 123;
let b = 456;
let default = 7;
`;

// 一个简短的 JavaScript 保留字列表。
// 完整列表可在此处查看：
// https://mzl.la/3XG92DO
const reserved = ["class", "default", "this", "case", "if"];
// 使用保留字构建正则表达式模式
const re = new RegExp(`(?:var|let|const|function)\\s+(${reserved.join("|")})`,
"d");

// 查找并显示保留字的位置
function locateReservedWord(line) {
const match = line.match(re);

// 如果未找到匹配项，则返回
if (match === null) {return;}

// 使用解构赋值分配起始和结束索引。
// indices[0] 保存匹配字符串的索引。
// indices[1] 保存第一个捕获组的索引。
const [start, end] = match.indices[1];

// 构建错误消息
const error =
" ".repeat(start) + // 在箭头前添加空格
"↑" +
"-".repeat(end - start - 1) +
" 无效的名称（保留字）";

console.log(line);
console.log(error);
}

// 将代码拆分为单独的行，
// 然后将每一行发送给 locateReservedWord()
code.split(/\n|\r|\r\n/).forEach(line => {
locateReservedWord(line);
});

// 输出：
// → let default = 7;
// → ↑------ 无效的名称（保留字）
```

你的代码现在可以指出变量或函数名中保留字的精确位置。

| 浏览器兼容性 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 尽管 `d` 标志是正则表达式家族的新成员，但它得到了所有现代浏览器的支持。^([[23]](#f_0064.xhtml_FOOTNOTE-23)) 在 Node 环境中，你需要至少 16.0.0 版本（2021-04-20 发布）。为了支持旧版浏览器，你可以使用 NPM 上 `regexp-match-indices` 包中提供的 polyfill。^([[24]](#f_0064.xhtml_FOOTNOTE-24)) |

### 讨论

`hasIndices` 标志（`d`）表示匹配结果应提供关于每个匹配子字符串起始和结束位置的附加信息。这些信息将存储在一个名为 `indices` 的属性中。考虑这个例子：

[part_2/flag_indices/indices_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_indices/indices_ex2.js)

```javascript
const str = "word1 word2";
const re = /word/dg;

console.log(re.exec(str).indices[0]); // → [ 0, 4 ]
console.log(re.exec(str).indices[0]); // → [ 6, 10 ]
```

当我们在正则表达式中设置 `d` 标志时，`exec()`、`match()` 和 `matchAll()` 的结果中将有一个 `indices` 属性可用。这里我们使用的是 `exec()` 方法，它与 `match()` 类似，不同之处在于它在全局模式下也提供索引（参见附录 2，在 JavaScript 中实现正则表达式）。

本节中的正则表达式需要使用 `RegExp()` 构造函数，因为我们正在使用保留字数组动态构建模式。`RegExp()` 中的任何反斜杠都必须用另一个反斜杠转义。因此，我们编写匹配空白字符的简写字符类时，形式是 `\\s` 而不是 `\s`。请记住，如果你的动态创建的列表包含反斜杠，你也必须转义它。

另外，请注意 `RegExp()` 的第二个参数。`RegExp()` 构造函数使用不同的方法来设置标志：它接受一个可选的第二个参数，其中包含要设置的标志字母。这里，我们想设置 `hasIndices` 标志，所以我们传递 `d`。与第一个参数一样，第二个参数必须是一个字符串。不要用斜杠将其包裹。

让我们更详细地分析这个正则表达式：

| ​ | `(?:var\|let\|const\|function)\\s+(${reserved.join("\|")})` |
| ​ | |
| ​ | ● `(?:var\|let\|const\|function)` 非捕获组 |
| ​ | ○ 第 1 个备选项：逐字匹配字符 "var" |
| ​ | ○ 第 2 个备选项：逐字匹配字符 "let" |
| ​ | ○ 第 3 个备选项：逐字匹配字符 "const" |
| ​ | ○ 第 4 个备选项：逐字匹配字符 "function" |
| ​ | ● `\\s` 匹配任何空白字符 |
| ​ | ○ `+` 匹配前一个标记一到无限次 |
| ​ | ● `(${reserved.join("\|")})` 第 1 个捕获组 |
| ​ | ○ `${reserved.join("\|")}` 检索保留字数组并用竖线连接其项，结果为 `class\|default\|this\|case\|if` |
| ​ | ● 标志 |
| ​ | ○ `d` 提供关于起始和结束索引的信息 |

利用 `hasIndices` 标志来获取关于匹配项起始和结束位置的信息。请记住，当使用 `RegExp()` 构造函数时，你不能像通常使用正则表达式字面量那样将标志附加到正则表达式模式后面。相反，你应该将包含标志的字符串作为构造函数的第二个参数传递。

| 第 41 节 | 使用 `m` 标志强制 `^` 和 `$` 匹配行的开头和结尾 |

### 任务

假设你有一个电影字幕数据库，并希望提供一种搜索机制，返回包含特定单词的完整行。你已经在第 24 节 使用 `^` 和 `$` 断言字符串的开头或结尾 中看到了如何断言字符串的开头和结尾。

但这次，你想断言一行的开头和结尾。因此，如果搜索词是 "McClaren"，而字幕文件包含以下行：

| ​ | ... |
| ​ | |
| ​ | 491 |
| ​ | 00:39:21,396 --> 00:39:23,481 |
| ​ | 尽快准备好那架飞机。 |
| ​ | |
| ​ | 492 |
| ​ | 00:39:23,565 --> 00:39:27,485 |
| ​ | McClaren 医生可能会失去他的腿 |
| ​ | 如果没有适当的医疗护理。 |
| ​ | |
| ​ | ... |

你只想检索包含 "McClaren" 的那一行：

| ​ | McClaren 医生可能会失去他的腿 |

### 解决方案

要检索完整的行，请在正则表达式模式的开头放置一个脱字符（`^`），在结尾放置一个美元符号（`$`）。然后通过设置 `m` 标志启用多行模式：

[part_2/flag_multiline/multiline_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_multiline/multiline_ex1.js)




### 正则表达式中的 `m` 标志

```javascript
const re = /^.*\bMcClaren\b.*$/m;
const str = `491
00:39:21,396 --> 00:39:23,481
Soon as you can, get that plane ready.

492
00:39:23,565 --> 00:39:27,485
Dr. McClaren could lose his leg
without proper medical attention.`;

str.match(re)[0];
// → "Dr. McClaren could lose his leg"
```

使用 `m` 标志后，你的正则表达式能够匹配包含单词“McClaren”的那一行文本。

| 从服务器读取文件 |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 理想情况下，你会希望从服务器读取字幕，而完成这项任务的一个有用工具是 `fetch()` 方法。^([[25]](#f_0064.xhtml_FOOTNOTE-25)) |

### 讨论

多行标志允许正则表达式引擎处理由多行组成的字符串。默认情况下，脱字符（`^`）和美元符号（`$`）断言字符串的开始和结束，但在多行模式下，它们匹配一行的开始和结束（由不可打印字符如 `\n` 和 `\r` 分隔）。比较一下：

[part_2/flag_multiline/multiline_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_multiline/multiline_ex2.js)

```javascript
const str = `Anderson
Miller
McClaren`;

const re1 = /^McClaren$/;
const re2 = /^McClaren$/m;

re1.test(str); // → false
re2.test(str); // → true
```

在这个字符串中，每个单词末尾都有一个不可打印的换行符，它表示一行文本的结束和新一行的开始。你可以通过在字符串中搜索转义序列（`\n`）来确认这一点：

[part_2/flag_multiline/multiline_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_multiline/multiline_ex3.js)

```javascript
const str = `Anderson
Miller
McClaren`;

const re = /Anderson\n/;

re.test(str); // → true
```

| 什么是不可打印字符？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 不可打印字符（也称为控制字符）不代表书面符号。相反，它告诉某些应用程序（如 Web 浏览器）文档应该如何显示。不可打印字符旨在指示格式化操作，如水平制表符、换行符、回车符等。 |

让我们更深入地研究一下这个正则表达式模式：

```
/^.*\bMcClaren\b.*$/m;

● ^ 断言行首的位置
● . 匹配任意字符
  ○ * 匹配前一个标记零次或无限次
● \b 断言单词边界的位置
● McClaren 字面匹配字符 "McClaren"
● \b 断言单词边界的位置
● . 匹配任意字符
  ○ * 匹配前一个标记零次或无限次
● $ 断言行尾的位置
● 标志
  ○ m 启用多行模式
```

从这个配方中要记住的最重要的事情是，当你想改变脱字符（`^`）和美元符号（`$`）匹配行首和行尾的默认行为时，使用多行标志（`m`）。

### 配方 42：使用 `s` 标志强制 `.` 匹配换行符

### 任务

假设你想编写一个脚本，从 JavaScript 文件中删除所有注释以减小文件大小。删除单行注释很容易：只需找到以双正斜杠开头的行并删除整行。

但是，删除可能跨越多行的 `/* */` 语法的块注释就有点棘手了。你可能期望像 `/\/\*.*\*\//` 这样的模式能工作，因为它找到一个 `/*` 后跟任何字符，直到它到达 `*/`。

但是，这个模式中的全角标记（`.`）不会匹配换行符，所以正则表达式可能会失败：

[part_2/flag_dotall/dotall_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_dotall/dotall_ex1.js)

```javascript
const re = /\/\*.*?\*\//;

const comment = `/* this
is a multiline
comment */`;

re.test(comment); // → false
```

一个旧的解决方法是使用两个相反的简写字符类，例如 `[\w\W]`。由于所有字符要么是单词字符，要么是非单词字符，所以这个字符类将匹配任何字符，包括 `\r` 和 `\n`。

幸运的是，ES2018 引入了 `dotAll` 模式，更优雅地解决了这个问题。

### 解决方案

在你的模式末尾附加 `s` 标志，如下所示：

[part_2/flag_dotall/dotall_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_dotall/dotall_ex2.js)

```javascript
const re = /\/\*.*?\*\//s;

const comment = `/* this
is a multiline
comment */`;

re.test(comment); // → true
```

你的正则表达式现在可以匹配跨越多行文本的块注释。现在，让我们利用这个特性来构建一个函数，该函数接受一个字符串并从中删除所有 JavaScript 注释：

[part_2/flag_dotall/dotall_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_dotall/dotall_ex3.js)

```javascript
// Remove js comments
function removeComments(str) {

  // Match block comments (/*...*/)
  const re1 = /\/\*.*?\*\//sg;

  // Match single line comments (//...)
  const re2 = /\/\/\s*.+/g;

  // Remove comments
  let code = str.replace(re1, "");
  code = code.replace(re2, "");

  return code;
}

const jsCode =
`// a variable
let abc = 123;
/* another
variable */
let def = 456;`;

console.log(removeComments(jsCode));
//
// let abc = 123;
//
// let def = 456;
```

请注意，在某些情况下，此解决方案可能无法准确删除 JavaScript 注释。例如，字符串中包含的双正斜杠（`//`）不再是注释，但正则表达式看不到这一点并会删除它们。或者，块注释中间的 `*/` 在 JavaScript 解释器眼中不会结束注释，但正则表达式的情况并非如此。要更准确地从 JavaScript 中剥离注释，你可以利用 AST 解析器，例如 `acorn`。^([[26]](#f_0064.xhtml_FOOTNOTE-26))

### 讨论

使用标志来改变全角标记工作方式的美妙之处在于，它允许我们按每个正则表达式激活该模式。这样，依赖于全角标记旧行为的现有正则表达式模式将不会受到影响。

在这个配方中，我们创建了一个函数，从给定字符串中删除单行和块 JavaScript 注释。为了避免使正则表达式过于复杂，我们使用了两个不同的模式来分别匹配每种类型的注释。找到所有匹配项后，我们用空字符串替换它们，并返回修改后的字符串。

第一个模式匹配以 `/*` 开头并以 `*/` 结尾的多行注释。由于正斜杠也用于在 JavaScript 中分隔正则表达式，我们需要用反斜杠转义它以匹配字面正斜杠。同样，我们需要用反斜杠转义星号以匹配字面星号：

```
/\/\*.*?\*\//sg

● \/ 字面匹配字符 /
● \* 字面匹配字符 *
```




| ​  | ● . 匹配任意字符 |

| ​  | ○ *? 将前一个标记匹配零次到无限次，尽可能少的次数（懒惰模式） |

| ​  | ● \* 匹配字面量字符 * |

| ​  | ● \/ 匹配字面量字符 / |

| ​  | ● 标志 |

| ​  | ○ s: 启用匹配换行符 |

| ​  | ○ g: 启用搜索所有匹配项 |

我们使用 `.*?` 来匹配任意字符序列，包括换行符，但尽可能少地匹配。`?` 使 `*` 变为懒惰模式。这很重要，因为我们只想匹配注释的内容，而不是任何后续的注释。

接下来，我们使用 `\*\/` 来匹配字面量星号后跟一个正斜杠。模式末尾的 `s` 标志启用了“点匹配所有”模式。没有这个标志，`.` 将无法匹配换行符，正则表达式也就无法匹配多行注释。

第二个正则表达式匹配以两个正斜杠（“//”）开头，后跟一个空白字符，然后跟一个或多个除换行符以外的任意字符的字符序列。我们需要通过在每个正斜杠前添加反斜杠来转义它：

| ​  | /\/\/\s.+/g |

| ​  |  |

| ​  | ● \/ 匹配字面量字符 / |

| ​  | ● \/ 匹配字面量字符 / |

| ​  | ● \s 匹配任意空白字符 |

| ​  | ● . 匹配任意字符 |

| ​  | ○ + 将前一个标记匹配一次到无限次，尽可能多次（贪婪模式） |

| ​  | ● 标志 |

| ​  | ○ g: 启用搜索所有匹配项 |

我们使用 `.+` 来匹配直到行尾的所有内容。不需要添加任何额外的表达式来使匹配在行尾停止。只需确保此正则表达式未设置 `s` 标志。

句点可能是正则表达式中最常用的元字符。默认情况下，它匹配除换行符以外的任何单个字符。但更多时候，我们也想匹配换行符。`dotAll` 模式通过 `s` 标志激活，为这个问题提供了一个简单的解决方案。

| 配方 43 | 使用 u 标志启用 Unicode 功能 |

### 任务

假设你有一个在线论坛，并希望将用户帖子中的字符限制为单词、数字、下划线、连字符和表情符号。你可以使用像 `[-\w]+` 这样的字符类来实施前四条规则。回顾配方 27，​*使用字符类匹配多个字符中的一个*​，`\w` 等同于 `[a-zA-Z0-9_]`，所以你只需要添加连字符和表情符号。

匹配表情符号有点复杂。在 Unicode 中，表情符号是一个包含 80 个 Unicode 表情符号的代码点块。但将所有这些代码点添加到你的字符类中将是一件非常麻烦的事。

你需要一个解决方案，使你能够在字符类中定义一个表情符号范围，就像定义字符范围一样。

### 解决方案

在字符类中列出表情符号 Unicode 块的第一个和最后一个表情符号，并在它们之间放置一个连字符来定义一个范围。^([[27]](#f_0064.xhtml_FOOTNOTE-27)) 然后，在模式后附加 `u` 标志以启用匹配表情符号范围：

[part_2/flag_unicode/unicode_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_unicode/unicode_ex1.js)

| ​  | ​*// 匹配单词、数字、下划线、连字符和表情符号*​ |

![images/flags_u_ex1.png](img/flags_u_ex1.png)

你的模式现在能够成功匹配一系列表情符号！

### 讨论

尽管本配方中的正则表达式包含两个连字符，但每个连字符都有不同的用途。第一个连字符匹配字面量连字符，因为它位于字符类的开头，不可能定义范围。然而，第二个连字符位于两个表情符号之间，这告诉正则表达式引擎匹配一个范围：

![images/flags_u_ex4.png](img/flags_u_ex4.png)

如果没有 `u` 标志，此代码将抛出 `SyntaxError`：

[part_2/flag_unicode/unicode_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_unicode/unicode_ex2.js)

| ​  | ​*// 没有 unicode 标志的相同模式*​ |

![images/flags_u_ex2.png](img/flags_u_ex2.png)

Unicode 标志的另一个用途是告诉引擎将模式视为 Unicode 代码点序列，从而能够将代理对解释为完整的字符，而不是两个单独的字符。例如：

[part_2/flag_unicode/unicode_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_unicode/unicode_ex3.js)

| ​  | ​**const**​ str = ​*"*​​**\**​​*ud846"*​; |

![images/flags_u_ex3.png](img/flags_u_ex3.png)

此示例中的汉字由两个代码点组成：`\ud846\udf10`。如果不设置 `u` 标志，正则表达式引擎会错误地将第一对解释为匹配。有关 Unicode 的更多详细信息，请参见附录 1，​*什么是 Unicode？*​。

关于 `u` 标志需要记住的一件重要事情是，它对不必要地使用反斜杠更为严格。如果你转义了一个在正则表达式中没有特殊含义的字符，并且 Unicode 模式已开启，你将得到一个错误：

[part_2/flag_unicode/unicode_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_unicode/unicode_ex4.js)

| ​  | ​**const**​ str = ​*"cab"*​; |

| ​  |  |

| ​  | ​*/*​​*\c*​​*/*​.test(str); |

| ​  | ​*// → false*​ |

| ​  |  |

| ​  | ​*/*​​*\c*​​*/*​u.test(str); |

| ​  | ​*// → SyntaxError: Invalid regular expression: /\c/: Invalid Unicode escape*​ |

此代码中的第二个正则表达式试图转义“c”，这不是一个保留字符。结果是一个 `SyntaxError`。

| Unicode 属性转义 |

| --- |

| ![images/aside-icons/note.png](img/note.png) | Unicode 标志的一个极其有用的功能是启用 Unicode 属性转义，你将在配方 51 中学习到，​*使用 Unicode 属性转义匹配非 ASCII 数字*​。 |

| 细节详情 |

| --- |

| ![images/aside-icons/info.png](img/info.png) | 关于 `u` 标志还有更多细节，如果你正在处理非 BMP 字符，了解这些可能会很有用。请查看 Mathias Bynens 关于 Unicode 感知正则表达式的详尽文章以了解更多。^([[28]](#f_0064.xhtml_FOOTNOTE-28)) |

Unicode 标志启用了各种 ES2015 Unicode 功能。你可以使用它来定义星体（非 BMP）符号（如表情符号）的范围，将代理对解释为完整的字符，解释 Unicode 属性转义等等。

| 配方 44 | 使用 y 标志从特定索引开始搜索 |

### 任务

假设你的任务是获取会议记录并将其组织成可以像文章一样阅读的形式。假设记录如下：

| ​  | <p>下午 2:05：我们还提高了耐用性，这是我们产品的另一个基本方面。</p> |

| ​  |  |

| ​  | <p>下午 2:10：它拥有我们最抗裂的前水晶，这要归功于更强大、更坚固的几何结构。</p> |

| ​  |  |

| ​  | <p>下午 2:15：它也是我们第一款获得 IP6X 认证的产品，所以你不必担心在多尘环境中佩戴它。</p> |

你想要移除时间戳和额外的 `<p></p>` 标签，并将句子连接成这样：

| ​  | <p>我们还提高了耐用性，这是我们产品的另一个基本方面。它拥有我们最抗裂的前水晶，这要归功于更强大、更坚固的几何结构。它也是我们第一款获得 IP6X 认证的产品，所以你不必担心在多尘环境中佩戴它。</p> |

你要提取的数据具有固定的结构：一对 HTML 标签中的字符串和一个总是八个字符长的时间戳。所以，你只需要从索引 9 开始检索字符。

### 解决方案

使用粘性标志（`y`）仅从你通过 `lastIndex` 属性指定的索引开始匹配目标字符串：




[part_2/flag_sticky/sticky_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_sticky/sticky_ex1.js)

```javascript
const re = /.+/ys;

re.lastIndex = 9;

const str = `2:05 pm: We also improved durability, which is another essential aspect of our products.`;

console.log(str.match(re)[0]);
// → We also improved durability, which is another essential aspect of our products.
```

现在你知道你的正则表达式有效了，可以使用它从实际的 HTML 文档中提取文本：

[part_2/flag_sticky/sticky.xhtml](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_sticky/sticky.xhtml)

```html
<!doctype html>
<html lang="en-us">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<script src="sticky_ex2.js" defer></script>
</head>
<body>
<p>2:05 pm: We also improved durability, which is another essential aspect
of our products.</p>
<p>2:10 pm: It has our most crack resistant front crystal, thanks to a
stronger and more robust geometry.</p>
<p>2:15 pm: It’s also our first product to have IP6X certification, so you
don’t have to worry about wearing it in dusty environments.</p>
</body>
</html>
```

调用 `querySelectorAll()` 方法来检索所有段落元素，并将每个元素传递给一个应用正则表达式的函数，如下所示：

[part_2/flag_sticky/sticky_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_sticky/sticky_ex2.js)

```javascript
let result = "";

// Extract info from each element and append it to result
function extractData(str) {
  const re = /.+/ys;
  re.lastIndex = 9;
  const match = str.match(re);
  if (match) {
    result = result + match[0] + " ";
  } else {
    throw new Error("No match found.");
  }
}

// Execute extractData() for the content of each <p> element
document.querySelectorAll("p").forEach(el => {
  extractData(el.textContent);
});

// Remove newline characters from the resulting string,
// remove whitespace from both ends of the string,
// and enclose it in a pair of <p> tags.
console.log(`<p>${result.trim().replaceAll("\n", "")}</p>`);
```

现在你得到了连续的句子，可以像读故事一样阅读它们。

### 讨论

粘性标志仅在 `lastIndex` 属性指定的位置执行搜索。考虑这段代码：

[part_2/flag_sticky/sticky_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/flag_sticky/sticky_ex3.js)

```javascript
const str = "crack resistant";
const re = /resistant/y;

re.lastIndex = 0;
console.log(str.match(re));
// → null (no match at index 0)

re.lastIndex = 2;
console.log(str.match(re));
// → null (no match at index 2)

re.lastIndex = 6;
console.log(str.match(re));
// → ["resistant", index: 6, input: "crack resistant", groups: undefined]

console.log(re.lastIndex);
// → 15
```

粘性搜索不会匹配 `lastIndex` 属性指定位置以外的任何索引处的字符。另外，请注意当操作成功时，该标志如何更新 `lastIndex` 属性（第 16 行）。

| 标志的顺序 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | JavaScript 标志可以按任何顺序或组合指定。正则表达式 `/abc/img` 的行为与 `/abc/mgi` 相同。 |

当我们想要匹配的字符串具有固定结构时，粘性标志非常有用。在这个方法中，我们事先知道输入字符串的结构：一个时间戳后跟一个句子。因此，我们通过告诉引擎只在我们想要的数据所在的位置进行搜索来简化模式。如果没有粘性标志，模式可能会变得不必要地更复杂。

| 方法 45 | 修改现有的正则表达式字面量 |
| --- | --- |

### 任务

假设你想获取队友的正则表达式字面量，并修改它以在代码的另一部分使用。你不想修改原始的正则表达式，因为它已经通过了其预期工作的所有测试。

你需要一个解决方案，使你能够修改现有正则表达式字面量的副本。

### 解决方案

使用 `source` 和 `flags` 属性来检索原始的正则表达式部分。并使用这些部分构造一个新的 `RegExp` 对象：

[part_2/modifying_regex/modifying_regex_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/modifying_regex/modifying_regex_ex1.js)

```javascript
// Pattern to match a filename with .png extension
const origRegex = /\b(\w+)\.png\b/;

// Pattern to match a filename with .png or .PNG extension
const newRegex = new RegExp(origRegex.source, origRegex.flags + "i");
```

太好了！你已成功地将 `i` 标志添加到正则表达式模式中。

### 讨论

JavaScript 提供了 `flags` 属性来读取正则表达式中使用的所有标志：

[part_2/modifying_regex/modifying_regex_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/modifying_regex/modifying_regex_ex2.js)

```javascript
const re1 = /\b(\w+)\.png\b/igu;
const re2 = /\b(\w+)\.png\b/;

console.log(re1.flags); // → giu
console.log(re2.flags); // → ""
```

注意读取时标志的顺序如何变化。`flags` 属性始终忽略原始模式的顺序，并按固定顺序列出它们：“gimuy”。如果模式没有标志，返回值将是一个空字符串。

类似地，`source` 属性获取斜杠之间的模式：

[part_2/modifying_regex/modifying_regex_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/modifying_regex/modifying_regex_ex3.js)

```javascript
const re = /\b(\w+)\.png\b/igu;

console.log(re.source); // → \b(\w+)\.png\b
```

我们还可以检查是否将特定标志应用于正则表达式。例如，要查看是否设置了全局标志 `g`，我们可以读取 `global` 属性：

[part_2/modifying_regex/modifying_regex_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/modifying_regex/modifying_regex_ex4.js)

```javascript
const re1 = /\b(\w+)\.png\b/ig;
const re2 = /\b(\w+)\.png\b/u;

console.log(re1.global); // → true
console.log(re2.global); // → false
```

下表列出了所有支持的标志及其对应的属性。请注意，所有这些属性都是只读的：

| 标志 | 对应的属性 |
| --- | --- |
| `d` | `hasIndices` |
| `g` | `global` |
| `i` | `ignoreCase` |
| `m` | `multiline` |
| `s` | `dotAll` |
| `u` | `unicode` |
| `y` | `sticky` |

使用 `flags` 属性来检索正则表达式对象的标志。使用 `source` 属性来检索正则表达式对象的源文本。请记住，`source` 返回的值不包含两侧的两个斜杠或标志。当你想从现有的模式构造新模式时，这些属性主要很有帮助。

| 方法 46 | 使用反向引用引用匹配的字符串 |
| --- | --- |

### 任务





假设你的任务是检查文档中的重复单词，例如“the the book”，这是在经过大量编辑的文本中常见的排版错误。该任务需要查找重复的单词，即使它们的大小写不同，如“This this”。它还需要查找单词之间存在不同数量空格（包括制表符和换行符）的情况。

你需要提出一个解决方案，以找到所有重复的单词并自动修复它们。

### 解决方案

使用捕获组捕获单词，并使用反向引用来匹配捕获组匹配到的相同文本：

[part_2/backreference/backreference_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/backreference/backreference_ex1.js)

```javascript
function dupWordRemover(str) {
  const re = /\b([-'*\w]*+*)\s*+*\1\b/ig;
  return str.replace(re, "$1");
}

const str = "No no man has a a good enough memory to be a successful liar.";

dupWordRemover(str)
// → "No man has a good enough memory to be a successful liar."
```

问题解决了！你的文本现在已消除了大部分重复单词。

| 在消除前评估重复单词的重要性 |
| --- |
| ![images/aside-icons/important.png](img/important.png) | 请记住，重复单词的使用并不总是错误，未经评估就消除它们可能是有风险的。例如，“had had”是“have”的过去完成时形式，有时像“ha ha”这样的词和其他结构会产生有意重复的单词。因此，在消除它们之前检查每个匹配项是有意义的。还要注意，此方法仅检测由 ASCII 单词字符组成的重复单词。如果你想包含重音字母和来自不同书写系统的字母，你应该使用 Unicode 字母类别（参见配方 53，使用 Unicode 属性转义匹配 Unicode 单词边界）。 |

### 讨论

当模式中存在捕获组时，括号内的内容会被标记。反向引用提供了一种方便的方式来重用此内容，形式为`\1`、`\2`等，其中`\1`指第一个捕获组，`\2`指第二个捕获组，依此类推。

这种方法与仅使用量词重复令牌或组不同。为了说明这一点，让我们比较两个简单的正则表达式：`\d{2}`和`(\d)\1`。第一个使用量词匹配任意两个数字，而第二个使用捕获组和反向引用匹配相同的数字两次。

现在，让我们逐步查看正则表达式：

```
/\b([-'\w]+)\s+\1\b/ig

● \b 断言单词边界的位置
● ([-'\w]+) 第 1 个捕获组
  ○ [-'\w] 匹配下面列表中的单个字符
    ○ - 匹配字面上的 - 字符
    ○ ' 匹配字面上的 ' 字符
    ○ \w 匹配任何单词字符
  ○ + 匹配前一个令牌一次或多次
● \s 匹配任何空白字符
  ○ + 匹配前一个令牌一次或多次
● \1 匹配第 1 个捕获组匹配到的相同文本
● \b 断言单词边界的位置
● 标志
  ○ i: 启用不区分大小写的匹配
  ○ g: 启用全局匹配，返回所有匹配项
```

本配方中的正则表达式首先匹配单词边界（`\b`）。这确保我们只匹配完整的单词。然后，我们使用捕获组`([-’\w]+)`来匹配字母、数字、下划线、连字符和撇号的任意组合的一次或多次出现。匹配连字符和撇号很重要，因为我们希望能够检测到像“check-in check-in”和“can’t can’t”这样的重复单词。

捕获第一个单词后，我们使用`\s+`来匹配捕获组第一次和第二次出现之间的一个或多个空白字符（如空格和制表符）。接下来，我们使用反向引用`\1`来确保第二次出现与第一次相同。正则表达式以另一个单词边界（`\b`）结束。

要执行正则表达式，我们使用`replace()`方法。`replace()`接受正则表达式作为其第一个参数，尝试在给定字符串中查找匹配项，并将其替换为第二个参数。在这种情况下，替换值是`$1`，这是一个用于引用第一个捕获组的特殊替换模式。结果是，匹配的子字符串（即“No no”）被替换为“No”。有关特殊替换模式的更多信息，请参见配方 34，使用特殊替换模式。

我们也可以将反向引用与命名捕获组一起使用——可以使用常规的编号反向引用，也可以使用`\k<name>`语法。让我们看一个例子：

[part_2/backreference/backreference_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/backreference/backreference_ex2.js)

```javascript
function dupWordRemover(str) {
  const re = /\b(?<dup>[-'*\w]*+*)\s*+*\k<dup>\b/ig;
  return str.replace(re, "$1");
}

const str = "No no man has a a good enough memory to be a successful liar.";

dupWordRemover(str)
// → "No man has a good enough memory to be a successful liar."
```

此代码实现了与本配方解决方案相同的结果，不同之处在于它使用了命名捕获组`(?<dup>[-’\w]+)`并使用`\k<dup>`引用该组。有关命名捕获组的更多信息，请参见配方 33，使用命名捕获组轻松读取组。

JavaScript 的正则表达式风格与其他风格的一个区别在于它处理反向引用的方式。与大多数风格不同，JavaScript 不区分对未匹配任何内容的捕获组的反向引用和对未参与匹配的捕获组的反向引用。

让我用一个简单的例子来说明：正则表达式`/(-?)cat\1/`匹配字符串“cat”、“-cat”或“-cat-”。在 JavaScript 中，此模式等同于`/(-)?cat\1/`。但这与其他大多数正则表达式风格不同。

以下是 JavaScript 中的正则表达式引擎在应用于字符串“cat”时处理`/(-?)cat\1/`的方式。首先，正则表达式引擎尝试匹配字面上的连字符（`-`），并且它成功匹配了零个（回想一下`?`是匹配前一个字符零次或一次的元字符）。

字符串中的下一个字符是字母`c`，引擎成功匹配它。引擎还匹配接下来的两个字符：`a`和`t`。最后，`\1`成功匹配捕获组中相同零次出现的`-`。

现在让我们看看第二个模式：`/(-)?cat\1/`。在这里，引擎无法匹配`-`，但由于捕获组后面有一个问号，它变成了可选的，引擎继续匹配字面字符。正则表达式`\1`引用了未能匹配任何内容的捕获组，导致反向引用也未能匹配。

反向引用后面没有问号使其可选，因此在大多数风格中整体匹配失败。但 JavaScript 不同。在 JavaScript 中，对未参与匹配的捕获组的反向引用成功匹配零个内容，导致整体匹配成功。

一方面，这可能是有利的，因为你不需要担心特定的捕获组是否参与了匹配。另一方面，这种缺乏区分可能导致你的模式在其他正则表达式风格中失败。

| 重用反向引用 |
| --- |





| ![images/aside-icons/info.png](img/info.png) | 反向引用可以被多次重用。例如，`(ha)\1\1` 会匹配 `hahaha`。 |

| 前向引用 |

| --- |

| ![images/aside-icons/warning.png](img/warning.png) | JavaScript 不支持前向引用。前向引用允许你引用正则表达式中后面出现的捕获组。 |

利用反向引用可以引用捕获组匹配到的精确文本。当你使用普通的捕获组时，可以以 `\1`、`\2` 等形式重用其内容。如果你使用的是命名捕获组，也可以使用 `\k<name>` 语法。

## 配方 47：使用正向先行断言测试模式

### 任务

假设你的任务是修正几个文档中的一个错误，这些文档错误地将公司的收入列为了美元，而实际上是欧元。你需要找到所有“$90.3 million”的实例，并将“$”替换为“€”。

因此，你需要一个正则表达式模式，在类似下面的句子中找到“$90.3 million”：

| ​ | "The Company posted a September quarter record revenue of $90.3 million, |

| ​ | up 8 percent year over year." |

但你只想匹配和替换货币符号，而不是整个字符串。你需要一种方法将“90.3 million”从匹配结果中排除。

### 解决方案

使用正向先行断言 `(?= ... )` 来匹配你不想包含在结果中的字符串部分：

[part_2/positive_lookahead/positive_lookahead_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/positive_lookahead/positive_lookahead_ex1.js)

```javascript
const str = `The Company posted a September quarter record revenue of $90.3 million, up 8 percent year over year.`;

const re = /\$(?=90\.3\smillion)/ig;

// 只替换 $ 为 €
str.replace(re, "€");
// → "The Company posted a September quarter record revenue \n of €90.3 million, up 8 percent year over year."
```

使用 `(?= ... )` 语法，你要求一个模式出现在正则表达式匹配之后，但不将其包含在匹配中。

### 讨论

先行断言是非捕获组，允许我们根据模式之后的子字符串来匹配模式。对于正向先行断言匹配成功，它必须匹配一个模式，且该模式后面紧跟着子表达式中的模式。

注意以下代码中 `match()` 的输出，它只是“$”。

[part_2/positive_lookahead/positive_lookahead_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/positive_lookahead/positive_lookahead_ex2.js)

```javascript
const str = "$90.3 million";
const re = /\$(?=90\.3\smillion)/;

str.match(re)[0]; // → "$"
```

使用先行断言时，子表达式不包含在结果中。它也不能通过反向引用来引用。

不过，有一个变通方法。如果你在先行断言中的表达式周围放置捕获括号，如 `(?=(regex))`，你也可以在先行断言中捕获匹配。将整个先行断言用括号包裹起来是无效的，因为当捕获组想要存储匹配时，先行断言已经将其丢弃了。

不要混淆捕获和匹配。正向先行断言 `(?= ... )` 和非捕获组 `(?: ... )` 有不同的用途。虽然两者都不捕获它们匹配的子字符串，但非捕获组将子字符串包含在整体匹配中，而正向先行断言则不包含。

例如，如果我们重写本配方中的解决方案，用非捕获组替代先行断言，那么整个匹配都会被替换：

[part_2/positive_lookahead/positive_lookahead_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/positive_lookahead/positive_lookahead_ex3.js)

```javascript
const str = `The Company posted a September quarter record revenue of $90.3 million, up 8 percent year over year.`;

const re = /\$(?:90\.3\smillion)/ig;

str.replace(re, "€");
// → "The Company posted a September quarter record revenue \n of €, up 8 percent year over year."
```

关于非捕获组的更多信息，请参阅配方 31，使用捕获组提取匹配值。

现在，让我们更深入地研究一下这个正则表达式模式：

```
/\$(?=90\.3\smillion)/ig

● \$ 字面匹配字符 "$"
● (?=90.3\smillion) 正向先行断言
    ○ 90 字面匹配字符 "90"
    ○ \. 字面匹配字符 "."
    ○ 3 字面匹配字符 "3"
    ○ \s 匹配任何空白字符
    ○ million 字面匹配字符 "million"
    标志
    ● i 不区分大小写匹配
    ● g 全局匹配
```

使用先行断言来检查是否可能匹配特定字符串，而无需实际匹配它。你有两种类型的先行断言可用：正向先行断言和负向先行断言。正向先行断言由 `(?= ... )` 语法表示，它确保一个模式后面跟着另一个模式。另一方面，负向先行断言（我们将在下一个配方中重点介绍）由 `(?! ... )` 表示，它保证一个模式后面不跟着另一个模式。

## 配方 48：使用负向先行断言测试模式

### 任务

假设你想匹配任何两位数，除了 41、66 和 77，因为这些是退役的球衣号码，所以你想确保它们不会被重新分配给新球员。

你可以使用多个字符类来匹配 00 到 40、42 到 65、67 到 76 以及 78 到 99 之间的范围。但最终你会得到一个非常长且复杂的模式。幸运的是，有一种更紧凑的方法可以使用先行断言获得相同的结果。

### 解决方案

使用负向先行断言 `(?! ... )`：

[part_2/negative_lookahead/negative_lookahead_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/negative_lookahead/negative_lookahead_ex1.js)

```javascript
const re = /#(?!41|66|77)\d{2}/;

re.test("#00"); // → true
re.test("#39"); // → true
re.test("#41"); // → false
re.test("#66"); // → false
re.test("#77"); // → false
re.test("#98"); // → true
```

负向先行断言匹配一个模式，其后不跟着另一个模式。在这段代码中，负向先行断言确保“#”后面的字符串不是“41”、“66”或“77”。

### 讨论

负向先行断言是一种非捕获组，由语法 `(?! ... )` 表示，其中的 ... 代表不应出现在字符串中当前位置之后的模式。

让我们看看当正则表达式 `/#(?!(41|66|77))\d{2}/` 应用于字符串“#39”时，引擎是如何解释的：

```
#39
│
# 字面匹配井号。

#39
│
(?!41|66|77) 成功匹配一个不是 41、66 或 77 的字符串。
指针停留在 # 上。

#39
│
\d 匹配一个数字。

#39
│
\d 匹配一个数字。
```

先行断言让你检查是否可以匹配特定字符串，而无需实际匹配它。当你想确保一个模式不跟在另一个模式之后时，使用负向先行断言。

## 配方 49：使用正向后行断言测试模式

### 任务




假设你的任务是从标准化测试中提取题目并将其存储在数据库中。你所需的信息总是出现在类似“Question #5:”这样的编号系统之后，但你希望提取题目文本而不包含其编号。

在这种情况下，粘性标志（sticky flag）不会有效，因为编号系统中的字符长度在不同题目之间会变化。例如，一个题目可能以“Question #9,”开头，而另一个题目可能以“Question #10”开头（关于粘性标志的更多信息，请参阅第 44 个技巧，使用 y 标志从特定索引开始搜索）。

你需要一个解决方案，允许你匹配以“Question #n”开头的题目，同时不将编号包含在结果中。

### 解决方案

将模式置于由 `(?<= ... )` 表示的正向后行断言中：

[part_2/positive_lookbehind/positive_lookbehind_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/positive_lookbehind/positive_lookbehind_ex1.js)

```javascript
const re = /(?<=Question\s#\d{1,3}:\s).+?\./igs;

const str = `
Question #9: The Peloponnesian Wars were fought between __________.
Question #10: A ziggurat is __________.
`;

const questions = str.match(re);

console.log(questions);
// → [
// "The Peloponnesian Wars were fought between __________.",
// "A ziggurat is __________."
// ]
```

成功！匹配到的项目不包含编号系统。

| 浏览器兼容性 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | 尽管现代浏览器的最新版本支持后行断言，^([[29]](#f_0064.xhtml_FOOTNOTE-29)) 但你的用户可能并非都已更新浏览器。为确保最大兼容性，你可以在服务器端使用后行断言，自 Node 10.3 起就已支持。 |

### 讨论

在 ES2018 之前，JavaScript 的正则表达式仅支持先行断言。但随着 ES2018 的引入，后行断言被添加以增强 JavaScript 的能力。与先行断言类似，后行断言也有两种版本：正向和负向。

在这个技巧中，`.+\. ` 匹配一个或多个字符，直到遇到句点。但在那之前，有一个正向后行断言，确保模式前面是单词“Question”，后跟一个空白字符、一个 `#`、1 到 3 位数字、一个 `:` 和另一个空白字符。

让我们逐步检查这个正则表达式模式：

| 模式 | 解释 |
| --- | --- |
| `(?<=Question\s#\d{1,3}:\s)` | 正向后行断言 |
| `Question` | 字面匹配字符 "Question" |
| `\s` | 匹配任何空白字符 |
| `#` | 字面匹配字符 "#" |
| `\d` | 匹配一个数字 |
| `{1,3}` | 匹配前一个标记 1 到 3 次 |
| `:` | 字面匹配字符 ":" |
| `\s` | 匹配任何空白字符 |
| `.` | 匹配任何字符 |
| `+?` | 匹配前一个标记 1 到无限次（非贪婪） |
| `\.` | 字面匹配字符 "." |
| **标志** | |
| `i` | 执行不区分大小写的匹配 |
| `g` | 查找所有匹配项 |
| `s` | 点号匹配换行符 |

| 什么是环视？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | 先行断言和后行断言统称为环视（lookarounds）。 |

| 多个环视 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 多个环视（无论是负向还是正向）可以连续出现，以创建更复杂的模式。 |

关于环视，重要的是要记住，尽管它们检查匹配是否可能，但它们并不实际消耗字符串中的字符。后行断言类似于先行断言，只是它们向后工作。它们指示正则表达式引擎在字符串中短暂向后移动，以查看其子表达式是否可以匹配。

## 技巧 50：使用负向后行断言测试模式

### 任务

假设你正在医院记录中搜索一位名叫 Smith 的病人，但你从搜索结果中获得的大部分数据都是关于 Dr. Smith 的。你需要一个正则表达式，匹配“Smith”但排除“Dr. Smith”。

### 解决方案

使用由 `(?<! ... )` 表示的负向后行断言：

[part_2/negative_lookbehind/negative_lookbehind_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/negative_lookbehind/negative_lookbehind_ex1.js)

```javascript
const re = /(?<!Dr\.\s)Smith/;

console.log(re.test("Dr. Smith")); // → false
console.log(re.test("Mr. Smith")); // → true
console.log(re.test("John Smith")); // → true
```

你的正则表达式现在能找到所有包含“Smith”的记录，除了“Dr. Smith”。

### 讨论

后行断言的负向版本断言后行断言中的模式不位于某个模式之前。在这种情况下，我们使用它来确保单词“Smith”前面不是大写 D、小写 r、句点（`.`）和空白字符（`\s`）。你必须使用反斜杠转义句点；否则，正则表达式引擎会将其解释为元字符。

| 不仅仅在开头 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 后行断言可以在正则表达式中的任何位置使用，而不仅仅是在开头。 |

![images/aside-icons/info.png](img/info.png)

除了环视之外，正则表达式还提供了几种类型的组，这些组使用一对括号构造，左括号后紧跟一个问号。为了便于比较，我们在下表中总结了这些组的语法。将此表收藏起来——它一定会派上用场：

| 元字符 | 含义 |
| --- | --- |
| `( ... )` | 捕获组 |
| `(?: ... )` | 非捕获组 |
| `(?= ... )` | 正向先行断言 |
| `(?! ... )` | 负向先行断言 |
| `(?<= ... )` | 正向后行断言 |
| `(?<! ... )` | 负向后行断言 |

本技巧的要点是，当你想匹配一个不位于特定模式之后的模式时，使用负向后行断言。

## 技巧 51：使用 Unicode 属性转义匹配非 ASCII 数字

### 任务

假设你想匹配一种具有不同数字系统的语言中的数字，例如波斯语或越南语。还记得第 29 个技巧，使用量词重复正则表达式的一部分，你用正则表达式验证 PIN 码吗？

这次你想允许用户使用他们自己语言的数字来创建 PIN。但问题在于，匹配数字的字符类（`\d`）只匹配 ASCII 数字：

[part_2/unicode_property_escapes_p1/upe_p1_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p1/upe_p1_ex1.js)

```javascript
const re = /^\d{4,6}$/;
```

![images/upe_p1_ex1.png](img/upe_p1_ex1.png)

即使设置 Unicode 标志也无济于事：

[part_2/unicode_property_escapes_p1/upe_p1_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p1/upe_p1_ex2.js)

```javascript
const re = /^\d{4,6}$/u;
```

![images/upe_p1_ex2.png](img/upe_p1_ex2.png)

你需要一个解决方案，让你能够验证任何语言的数字。

### 解决方案

使用形式为 `\p{Number}` 的 Unicode 属性转义：

[part_2/unicode_property_escapes_p1/upe_p1_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p1/upe_p1_ex3.js)

```javascript
const re = /^\p{Number}{4,6}$/u;
```

![images/upe_p1_ex3.png](img/upe_p1_ex3.png)

成功！你已经匹配了三种不同语言的数字。

### 讨论




## Unicode 属性转义

Unicode 标准中的符号具有各种属性和属性值。通过 Unicode 属性转义，正则表达式可以根据字符的 Unicode 属性进行匹配。

在本节中，我们使用 `\p{Number}` 来匹配 Number 类别中的每个符号，包括罗马数字和被分类为兼容等价的数字：

[`part_2/unicode_property_escapes_p1/upe_p1_ex4.js`](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p1/upe_p1_ex4.js)

```javascript
const re = /^\p{Number}{4,6}$/u;
```

![images/upe_p1_ex4.png](img/upe_p1_ex4.png)

如果你想排除非十进制数字，可以使用 `\p{Decimal_Number}` 代替：

[`part_2/unicode_property_escapes_p1/upe_p1_ex5.js`](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p1/upe_p1_ex5.js)

```javascript
const re = /\p{Decimal_Number}/u;
```

![images/upe_p1_ex5.png](img/upe_p1_ex5.png)

请记住，只有在设置了 `u` 标志时才能使用 Unicode 属性转义。如果没有 `u` 标志，那么模式 `\p` 就是字母 `p` 的冗余转义序列。这是设计如此，以便现有的可能使用 `\p{ ... }` 的模式不会因为语言中引入 Unicode 属性转义而中断。

> **注意**
> Unicode 属性转义还有一个否定版本，用 `\P{ ... }` 表示，它允许你匹配与通常匹配相反的内容。例如，如果你想匹配一个不包含数字的字符串，你可以写：`/^\P{Number}+$/u`

在本节中，我们使用了 `\p{Number}` 来匹配 Number 类别中的符号，但你也可以匹配其他类型的符号。下一节将向你展示如何利用 Unicode 属性转义来匹配单词字符。

## 配方 52：使用 Unicode 属性转义匹配非 ASCII 单词

### 任务

假设你想搜索一个具有特定扩展名的文件并提取文件名。这个任务类似于配方 31，使用捕获组提取匹配值，其中你匹配了一个具有 `.pdf` 扩展名的文件。

现在你想匹配一个包含非 ASCII 字符的文件名。人们用自己的语言保存文件并不少见，但你当前的脚本无法匹配非 ASCII 字母：

[`part_2/unicode_property_escapes_p2/upe_p2_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p2/upe_p2_ex1.js)

```javascript
const re = /\b(\w+)\.pdf\b/;
```

![images/upe_p2_ex1.png](img/upe_p2_ex1.png)

你需要一个允许你匹配非 ASCII 单词的解决方案。

### 解决方案

使用 Unicode 属性转义的组合来匹配 Unicode 单词字符，其方式与 `\w` 匹配 ASCII 单词字符相同：

[`part_2/unicode_property_escapes_p2/upe_p2_ex2.js`](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p2/upe_p2_ex2.js)

```javascript
const re = /([\p{Alpha}\p{Pc}\p{Mark}\p{Nd}\p{Join_Control}]+)\.pdf\b/u;
```

![images/upe_p2_ex2.png](img/upe_p2_ex2.png)

现在你可以匹配任何语言的文件名了！

### 讨论

`\w` 字符类匹配基本拉丁字母表中的任何字母数字字符，包括下划线。为了匹配类似的字符范围但在 Unicode 中，我们需要使用多个属性转义：

*   `\p{Alpha}` 是 Alphabetic 的缩写，匹配任何具有 Alphabetic 属性的字符
*   `\p{Pc}` 是 Connector_Punctuation 的缩写，匹配连接标点符号，如下划线
*   `\p{Mark}` 匹配组合标记
*   `\p{Nd}` 是 Decimal_Number 的缩写，匹配十进制数字
*   `\p{Join_Control}` 匹配具有控制草书连接和连字功能的格式控制字符

在 Unicode 标准中，每个字符都被分配了一组属性和属性值。Unicode 属性转义使我们能够根据特定属性匹配字符。例如，字母“A”具有值为 Yes 的 Alphabetic 属性，这意味着我们可以用 `\p{Alpha}` 或 `\p{Alphabetic}` 来匹配它。

要查看特定字符的属性，请访问 Unicode 字符数据库并在搜索栏中输入该字符。^([[30]](#f_0064.xhtml_FOOTNOTE-30)) 有关支持的属性转义列表，请参阅 Unicode 规范。^([[31]](#f_0064.xhtml_FOOTNOTE-31))

## 配方 53：使用 Unicode 属性转义匹配 Unicode 单词边界

### 任务

假设你想在文档中搜索葡萄牙语单词“vã”（意思是“走”），而不匹配其他包含“vã”的单词，如“vão”。为了实现这一点，你尝试使用单词边界将单词“vã”与其他包含类似字符的单词隔离开来：

[`part_2/unicode_property_escapes_p3/upe_p3_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p3/upe_p3_ex1.js)

```javascript
const re = /\bvã\b/;

"vão".match(re);
// → ["vã", index: 0, input: "vão bem", groups: undefined]

"vã bem".match(re);
// → null
```

但是，你的正则表达式匹配的结果与你的预期相反。问题在于单词边界（`\b`）将重音字符（如“ã”）视为非单词字符。你需要一个不具有相同限制的替代解决方案。

### 解决方案

使用 Unicode 属性转义的组合来匹配 Unicode 字符中的单词边界：

[`part_2/unicode_property_escapes_p3/upe_p3_ex2.js`](http://media.pragprog.com/titles/fkjavascript/code/part_2/unicode_property_escapes_p3/upe_p3_ex2.js)

```javascript
let re = /(?<=[^\p{L}\p{M}\p{Nd}\p{Pc}]|^)vã(?=[^\p{L}\p{M}\p{Nd}\p{Pc}]|$)/u;

"vão".match(re);
// → null

"vã bem".match(re);
// → ["vã", index: 0, input: 'vã bem', groups: undefined]
```

成功了！正则表达式现在能够正确匹配葡萄牙语和其他语言中的单词边界。

### 讨论

在 JavaScript 中处理非英语文本时，一个缺点是正则表达式引擎中的单词边界仅识别 ASCII 表中存在的字符。因此，当在包含重音字符或非拉丁文字书写的文本中执行搜索时，`\b` 无法匹配“完整单词”。

在本节中，问题的出现是因为字符“ã”被归类为非单词字符，导致在字母“ã”和“o”之间检测到单词边界。相反，“ã”后面跟着一个空格字符会创建一个连续的非单词字符字符串，因此不会检测到单词边界。

为了解决这个问题，我们可以在环视中使用一组 Unicode 属性转义：

*   `\p{L}` 字母类别：匹配任何类型的字母，无论语言如何
*   `\p{M}` 标记类别：匹配组合字符，该字符旨在与另一个字符连接，例如重音符号、分音符、封闭框等
*   `\p{Nd}` 十进制数字：匹配任何书写系统中 0 到 9 之间的任何数字，不包括表意文字书写系统
*   `\p{Pc}` 连接标点：匹配标点字符，如下划线

在 JavaScript 中处理非英语文本需要特别注意，以确保准确搜索和匹配单词。使用标准单词边界可能导致对重音或非拉丁文字单词的不完整匹配。幸运的是，通过使用 Unicode 属性转义，我们可以解决这个问题，并实现对非英语文本更可靠的搜索。

## 总结




文本处理是任何现代应用程序不可或缺的一部分。无论你是在开发内容丰富的网站，还是构建复杂的数据分析工具，使用正则表达式都能显著增强你的开发能力。

在本书的这一部分，你学习了如何在 JavaScript 中使用正则表达式，并利用各种正则表达式方法。你了解了正则表达式的构建模块，如字符类、量词和元字符，以及如何将它们组合成更复杂的模式。

接下来，你将通过解决一系列需要使用本部分讨论的标记的文本处理问题，来巩固你对正则表达式的理解。正则表达式起初可能看起来令人生畏，但通过练习和耐心，掌握这个工具可以显著提升你的文本处理能力。

#### 脚注

[[23]](#f_0051.xhtml_FNPTR-23)

[`mzl.la/3u78Y6w`](https://mzl.la/3u78Y6w)

[[24]](#f_0051.xhtml_FNPTR-24)

[`www.npmjs.com/package/regexp-match-indices`](https://www.npmjs.com/package/regexp-match-indices)

[[25]](#f_0052.xhtml_FNPTR-25)

[`developer.mozilla.org/en-US/docs/Web/API/fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch)

[[26]](#f_0053.xhtml_FNPTR-26)

[`github.com/acornjs/acorn`](https://github.com/acornjs/acorn)

[[27]](#f_0054.xhtml_FNPTR-27)

[`en.wikipedia.org/wiki/Emoticons_(Unicode_block)`](https://en.wikipedia.org/wiki/Emoticons_(Unicode_block))

[[28]](#f_0054.xhtml_FNPTR-28)

[`mathiasbynens.be/notes/es6-unicode-regex`](https://mathiasbynens.be/notes/es6-unicode-regex)

[[29]](#f_0060.xhtml_FNPTR-29)

[`caniuse.com/?search=lookbehind`](https://caniuse.com/?search=lookbehind)

[[30]](#f_0063.xhtml_FNPTR-30)

[`util.unicode.org/UnicodeJsps/character.jsp?a=A&B1=Show`](https://util.unicode.org/UnicodeJsps/character.jsp?a=A&B1=Show)

[[31]](#f_0063.xhtml_FNPTR-31)

[`unicode.org/reports/tr18/`](https://unicode.org/reports/tr18/)

版权所有 © 2024, The Pragmatic Bookshelf.

# 第 3 章

第三部分：掌握 JavaScript 中的文本处理

欢迎来到本书的最后一部分！在这一部分，准备好迎接一些引人入胜的文本处理挑战吧。你将有机会运用在前面章节中学到的语法和技术，来处理各种检索和修改任务。例如，你将：

*   从大型数据集中提取特定信息

*   清理和格式化数据以便于分析

*   自动化那些原本耗时的重复性任务

通过完成这些实践方案，你将增强在 JavaScript 语言中的问题解决能力。随着你变得更加熟练，你将能够以更有效的方式应用新学到的知识。解决棘手的文本处理挑战将成为第二天性，你将能够轻松应对此类任务。那么，让我们开始吧！

| 方案 54 | 验证电子邮件地址 |

### 任务

假设你的网站或应用程序上有一个表单，要求用户输入电子邮件地址。无论是用于发送通讯、定期沟通、密码恢复还是任何其他目的，在继续操作之前，确保你拥有正确的电子邮件地址至关重要——以最大限度地减少因无法投递而退回的邮件数量。

你需要一种机制来检查输入的文本是否符合有效的电子邮件地址格式。

### 解决方案

如果你的表单在网站上，你可以从设置内置的 HTML5 表单功能开始。首先，确保你的 `input` 元素有一个 `type` 属性，其值为 "email"：

[part_3/validating_email/email_ex1.xhtml](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_email/email_ex1.xhtml)

```html
<form>
<label for="Email">Email:</label>
<input type="email" id="Email">
<input type="submit">
</form>
```

电子邮件输入通常能捕获用户在输入电子邮件时犯的最明显的错误。要强制要求输入，最简单的验证工具是 `required` 属性。要实现它，只需在 `input` 标签的闭合标签前包含该属性：

[part_3/validating_email/email_ex2.xhtml](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_email/email_ex2.xhtml)

```html
<form>
<label for="Email">Email:</label>
<input type="email" id="Email" required>
<input type="submit">
</form>
```

在服务器端，验证输入是否包含一个 `@` 符号，并且该符号前后都有非空白字符：

[part_3/validating_email/email_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_email/email_ex2.js)

```javascript
function isValidEmail(str) {
  const re = /^\S+@\S+$/;
  return re.test(str);
}

isValidEmail("faraz@"); // → false
isValidEmail("@abcd"); // → false
isValidEmail("faraz@somewhere.com"); // → true
```

这个模式执行的检查类似于 HTML 机制用于验证电子邮件的方式。

### 讨论

设计 Web 表单对程序员来说一直是个挑战。尽管编写表单本身很简单，但验证每个输入是否具有逻辑上可接受的值则更为困难，而将任何问题传达给用户也可能令人头疼。客户端表单验证有助于用户更快地识别和纠正其表单提交中的错误。

但是，重要的是要明白，仅依赖客户端验证可能无法提供全面的安全性。为了确保最大安全性，你的应用程序必须在服务器端和客户端对表单数据执行安全检查。而正则表达式通常是程序员执行此任务的首选工具。

在大多数情况下，你在互联网上遇到的用于电子邮件地址验证的正则表达式模式过于严格。一些开发者建议检查输入是否符合 RFC 5322 标准。RFC 5322 定义了电子邮件消息的结构和语法，其中包括电子邮件地址。^([[32]](#f_0087.xhtml_FOOTNOTE-32))

为此，你需要一个像这样的正则表达式：

```javascript
const re = /(?:[a-z0-9!#$%&'*+/=?^_`{&#124;}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{&#124;}~-]+)*&#124;"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]&#124;\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:a-z0-9?\.)+a-z0-9?&#124;\[(?:(?:(2(5[0-5]&#124;[0-4][0-9])&#124;1[0-9][0-9]&#124;[1-9]?[0-9]))\.){3}(?:(2(5[0-5]&#124;[0-4][0-9])&#124;1[0-9][0-9]&#124;[1-9]?[0-9])&#124;[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]&#124;\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])/;
```

这个正则表达式对于不熟悉正则表达式的开发者和精通正则表达式的开发者来说同样令人生畏！但是，即使根据 RFC 标准验证电子邮件地址，也无法提供关于该地址在给定域名下是否存在或该地址真实所有权的任何信息。

根据 RFC 5322，`qwerty@qwerty.qwerty` 是一个有效的电子邮件地址。然而，如果有效电子邮件地址的定义要求它必须能够接收电子邮件，那么它就不被认为是有效的。这是因为没有名为 `qwerty` 的顶级域名。^([[33]](#f_0087.xhtml_FOOTNOTE-33))

以前，将顶级域名限制为用于国家代码的两个字母组合，并对通用顶级域名（如 `com|net|org|mil|edu`）进行完整枚举是合乎逻辑的。但随着新的顶级域名频繁添加，这些曾经有效的模式很快就会过时。



基本上，除非你发送一封邮件并观察其是否成功送达，否则无法确定 `david@somewhere.com` 是否真的能收到邮件。即便如此，也无法确定未收到回复是因为域名 `somewhere.com` 静默丢弃了发送至不存在邮箱的邮件，还是大卫本人删除了邮件，亦或是他的垃圾邮件过滤器拦截了邮件。

可靠的电子邮件验证工具不仅会检查邮箱地址的语法或向邮件服务器发送 ping 请求。该过程涉及向输入的邮箱地址发送一条包含确认令牌的消息。确认令牌是验证输入邮箱地址是否正确的唯一方式。

这就是为什么大多数邮件列表依赖此机制来验证注册。因为任何人都可以输入 `ceo@microsoft.com`，这在技术上可能是有效的，但接收方不太可能是真正的首席执行官。

由于你需要发送确认邮件来验证地址是否存在，因此可以选择使用不那么严格的正则表达式。让一些无效地址通过，可能比因屏蔽有效地址而给用户带来不便要好。尽管本方案中的正则表达式允许使用 `%#$` 等通常不在邮箱地址中出现的字符，但它高效且简单。此外，它不会阻止合法邮箱地址被接受。

如果你想增加正则表达式的复杂性，我的建议是通知用户邮箱地址可能存在问题，而不是直接禁止它。

## 方案 55：验证密码强度

### 任务

假设你的任务是检查用户在网站注册用户账户时输入的密码是否能抵抗猜测或暴力破解攻击。通常，公司会制定密码策略，概述创建和使用密码的标准，其中规定的要求包括：

*   最少 8 个字符
*   同时包含大写和小写字母
*   包含一个或多个数字
*   包含特殊字符，如 `@`、`#`、`$` 等
*   禁止使用密码黑名单中的单词
*   禁止使用与用户个人信息相关的单词
*   禁止使用公司名称或其缩写
*   禁止使用与出生日期、车牌号、电话号码或其他常用数字匹配的密码

具体的使用指南可能因业务和系统而异。因此，本方案提供了多种正则表达式，你可以将它们作为构建块，根据需要创建自定义的验证规则。

要匹配非英语字符/数字，请使用由 `\p{…}` 表示的 Unicode 变体，并配合 `u` 标志。

### 解决方案

包含至少一个 ASCII 大写字母（回顾一下，`(?= ...)` 是一个正向先行断言）：

| | `(?=.*[A-Z])` |

包含至少一个 Unicode 大写字母：

| | `(?=.*\p{Uppercase})` |

| `\p{...}` 需要标志 |
| --- |
| ![images/aside-icons/warning.png](img/warning.png) | 匹配 Unicode 字符时，不要忘记使用 `u` 标志。 |

包含至少一个小写 ASCII 字母：

| | `(?=.*[a-z])` |

包含至少一个小写 Unicode 字母：

| | `(?=.*\p{Lowercase})` |

包含至少一个 Unicode 字母：

| | `(?=.*\p{Alphabetic})` |

包含至少一个数字：

| | `(?=.*\d)` |

包含至少一个 Unicode 数字：

| | `(?=.*\p{Number})` |

仅包含 ASCII 可打印字符：

| | `(?=.*[ -~])` |

| 什么是 ASCII 可打印字符？ |
| --- |
| ![images/aside-icons/info.png](img/info.png) | ASCII 可打印字符由 95 个字符组成，你可以在 QWERTY 键盘上找到它们。^([[34]](#f_0087.xhtml_FOOTNOTE-34)) `(?=.*[ -~])` 将匹配从空格到波浪号的所有 ASCII 可打印字符，不包括删除字符。 |

包含一个或多个 ASCII 标点符号或空格：

| | `(?=.*[ !"#$%&'()*+,\-./:;<=>?@[\\\]^_`{&#124;}~])` |

包含除 ASCII 字母和数字以外的任何字符：

| | `(?=.*[^A-Za-z0-9])` |

要求长度至少为 8 个字符：

| | `(?=.{8,})` |

要求长度至少为 8 个字符，最多为 32 个字符：

| | `(?=.{8,32})` |

包含两个或更多数字/字母：

| | `(?=(.*[a-z]){2,})` // 至少 2 个小写 ASCII 字母 |
| | `(?=(.*[A-Z]){2,})` // 至少 2 个大写 ASCII 字母 |
| | `(?=(.*[0-9]){2,})` // 至少 2 个 ASCII 数字 |

你也可以使用此技术来要求多个标点符号、Unicode 字符等。

#### 示例：至少八个字符，一个 ASCII 字母和一个特殊字符：

[part_3/validating_passwords/pass_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_passwords/pass_ex1.js)

```javascript
let re = /^ (?=.*[A-Za-z])(?=.*[ !"#$%&'()*+,\-./:;<=>?@[\\\]^_`{&#124;}~]).{8,}$/;

re.test("abcdefgh"); // → false
re.test("A7#cdefgh"); // → true
```

#### 示例：至少八个字符，两个 Unicode 数字和两个 Unicode 字母：

[part_3/validating_passwords/pass_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_passwords/pass_ex2.js)

```javascript
let re = /^(?=.*\p{Alphabetic}){2,})(?=.*\p{Number}){2,}).{8,}$/u;

re.test("a7bcdefgh"); // → false
re.test("a77bcdefg"); // → true
```

#### 示例：禁止使用密码黑名单中的单词：

虽然你可以使用正则表达式来完成此任务，但 JavaScript 已经提供了一种内置方法来简化此过程：

[part_3/validating_passwords/pass_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_passwords/pass_ex3.js)

```javascript
let blocklist = ["asdasd", "qwerty", "password", "abc123", "qwerty123",
"iloveyou", "football", "princess", "superman", "computer"];

let pass = "superman";

blocklist.includes(pass); // → true
```

| 允许多行密码 |
| --- |
| ![images/aside-icons/tip.png](img/tip.png) | 为确保你的正则表达式能正确处理包含换行符的复杂密码，请使用 `s` 标志（参见方案 42，使用 `s` 标志强制 `.` 匹配换行符）。 |

### 讨论

用户倾向于选择简单或常用的密码，这些密码容易记忆。令人惊讶的是，有些人仍然使用“123456”和“password”作为密码，这意味着它们很容易被破解。因此，通常需要通过实施最低密码复杂性要求来保护用户免受选择易被猜测密码的影响。

我们将本方案中的每个验证规则都构建为自己的先行断言组。如果没有先行断言，你需要使用多个正则表达式模式或多次遍历字符串来检查所有必需的条件，这可能效率较低且更难维护。

先行断言允许你在不实际推进正则表达式引擎在字符串中的位置的情况下检查条件，因此每个测试都从字符串的开头开始。一旦一个先行断言成功，正则表达式引擎就会从同一位置继续测试下一个先行断言。如果一个先行断言未能找到匹配项，则整个匹配失败。

为了搜索模式，每个先行断言都有一个 `".*"`，这意味着所寻求的字符类型可以出现在字符串中的任何位置，而不仅仅是在开头。通过此处说明的技术，你可以在单个正则表达式中包含多个密码测试。




请记住，使用客户端和服务端脚本对表单输入进行验证非常重要。客户端验证可以为用户提供即时反馈，并能防止错误被提交到服务器。但是，这种验证可能被用户有意或无意地绕过或篡改，因此不能作为唯一的验证形式。

## 配方 56：验证社会安全号码

### 任务

假设你有一个贷款申请表（或背景调查表），并希望执行检查以确保用户提供的社会安全号码（SSN）符合 SSN 的标准格式。

SSN 是一个九位数，分为三个部分，用连字符分隔：AAA-GG-SSSS。前三位数字称为地区编号，因为它曾根据地理区域分配。但它不能是 000、666 或 900 到 999 之间的数字。

组号由第四位和第五位数字组成，范围从 01 到 99。最后四位数字称为序列号，从 0001 到 9999 分配。你需要一个遵循所有这些规则并让你能快速识别无效 SSN 的解决方案。

### 解决方案

使用以下函数：

[part_3/validating_ssn/ssn_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_ssn/ssn_ex1.js)

```javascript
function isValidSSN(ssn) {
  const re = /^(?!666|000)[0-8]\d{2}-(?!00)\d{2}-(?!0000)\d{4}$/;
  return re.test(ssn);
}

isValidSSN("123-45-6789"); // → true
isValidSSN("123-456-789"); // → false
isValidSSN("123-00-6789"); // → false
isValidSSN("666-45-6789"); // → false
```

此函数确保 SSN 的格式正确且包含正确数量的数字，从而最大限度地减少数据输入错误。

### 讨论

本配方中的正则表达式匹配格式为 XXX-XX-XXXX 的有效 SSN，其中前三位数字不是 666 或 000，第四位和第五位数字不是 00，最后四位数字不是 0000。

模式开头的 `(?!000|666)` 是一个负向先行断言，用于防止匹配以 666 或 000 开头的无效 SSN。该模式匹配其第二组和第三组数字中的任何两位或四位数字。但是，它在前面包含一个负向先行断言以避免匹配零。

以下是带有每个部分说明的正则表达式模式：

```
/^(?!666|000)[0-8]\d{2}-(?!00)\d{2}-(?!0000)\d{4}$/

● ^ 断言字符串开始的位置
● (?!666|000) 负向先行断言：断言下面的正则表达式不匹配。
  ○ 第一个备选方案
  ○ 666 字面匹配字符 666
  ○ 第二个备选方案
  ○ 000 字面匹配字符 000
● [0-8] 匹配 0 到 8 范围内的单个字符
● \d 匹配一个数字
  ○ {2} 精确匹配前一个标记 2 次
● - 匹配连字符
● (?!00) 负向先行断言：断言正则表达式不匹配 00
● \d 匹配一个数字
  ○ {2} 精确匹配前一个标记 2 次
● - 匹配连字符
● (?!0000) 负向先行断言：断言正则表达式不匹配 0000
● \d 匹配一个数字
  ○ {4} 精确匹配前一个标记 4 次
● $ 断言字符串结束的位置
```

在确认提供的值符合社会安全号码的标准格式后，你可能考虑采用更严格的方法，即通过社会安全局验证该号码是否对应一个现有个人。^([[35]](#f_0087.xhtml_FOOTNOTE-35))

请记住验证社会安全号码的重要性，以避免在处理重要文件（如官方记录）时出现行政错误。

## 配方 57：验证邮政编码

### 任务

假设你经营一家致力于尽快向客户递送包裹的在线商店。因此，你希望确保用户输入的邮政编码（美国使用的邮政编码）符合标准格式，以防止邮件投递错误。邮政编码的基本格式由五位数字组成。但是，有一个扩展的 ZIP+4 编码，它包含邮政编码的五位数字，后跟一个连字符和四位数字，用于定义更精确的位置。

你的目标是创建一个能够匹配 12345、12345-6789 和 12345 6789 等输入格式的正则表达式，同时排除 1234、123456、123456789 或 1234-56789。

### 解决方案

使用以下函数：

[part_3/validating_zipcode/zipcode_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_zipcode/zipcode_ex1.js)

```javascript
function isValidZipCode(zipcode) {
  const re = /^\d{5}(?:[-\s]\d{4})?$/;
  return re.test(zipcode);
}

isValidZipCode("12345-6789"); // → true
isValidZipCode("12345 6789"); // → true
isValidZipCode("12345"); // → true
isValidZipCode("123456789"); // → false
isValidZipCode("1234-56789"); // → false
isValidZipCode("123456"); // → false
isValidZipCode("1234"); // → false
```

使用此代码，你可以验证给定的邮政编码是否符合美国邮政服务（USPS）使用的标准格式。

### 讨论

本配方中的函数以邮政编码作为输入，如果它是有效的美国邮政编码（5 位数字或 5 位数字后跟空格/连字符和 4 位数字），则返回 `true`，否则返回 `false`。正则表达式的详细解释如下：

```
/^\d{5}(?:[-\s]\d{4})?$/

● ^ 断言字符串开始的位置
● \d 匹配一个数字
  ○ {5} 精确匹配前一个标记 5 次
● (?:[-\s]\d{4}) 非捕获组
  ○ [-\s] 匹配列表中的单个字符
  ○ - 字面匹配字符 -
  ○ \s 匹配任何空白字符
  ○ \d 匹配一个数字
  ○ {4} 精确匹配前一个标记 4 次
● ? 匹配前一个标记 0 次或 1 次
● $ 断言字符串结束的位置
```

此正则表达式假设提供的字符串仅包含邮政编码。但是，如果你打算在更大的文档或输入字符串中查找邮政编码，你应该用单词边界替换 `^` 和 `$`，如下所示：`/\b\d{5}(?:[-\s]\d{4})?\b/`。

在表单中检查邮政编码的有效性至关重要，因为它有助于避免地址数据中的错误，确保货物或服务交付给正确的收件人，并防止不必要的延迟或费用。

## 配方 58：验证加拿大邮政编码

### 任务

假设你有一家专门服务于加拿大客户的商店，并且你希望确保用户输入的邮政编码是有效的加拿大邮政编码。

在加拿大，邮政编码是六个字符的组合，包括字母和数字。代码的格式遵循 A1A 1A1，其中字母 A 代表字母表中的任何字母，数字 1 代表任何数字。第三个和第四个字符之间用单个空格分隔。

例如，多伦多 CN 塔的邮政编码是 M5V 1J2。你想创建一个匹配该邮政编码格式的正则表达式，但不匹配无效模式，如 A1A 1A1A、111 111、A1A1A1、A1A-A1A 或 12A 1B1。

### 解决方案

使用以下函数：

[part_3/validating_ca_postal/ca_postal_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/validating_ca_postal/ca_postal_ex1.js)





### 验证加拿大邮政编码

```javascript
function isValidPostalCode(postalCode) {
  const re = /^(?!.*[DFIOQU])[A-VXY][0-9][A-Z]\s[0-9][A-Z][0-9]$/;
  return re.test(postalCode);
}

isValidPostalCode("A1A 1A1A"); // → false
isValidPostalCode("111 111"); // → false
isValidPostalCode("A1A1A1"); // → false
isValidPostalCode("A1A-A1A"); // → false
isValidPostalCode("12A 1B1"); // → false
isValidPostalCode("M5V 1J2"); // → true
```

此代码使您能够确认提供的输入是否符合加拿大邮政编码格式。

### 讨论

此配方中的正则表达式以负向前瞻开头，禁止在字符串中的任何位置出现 D、F、I、O、Q 或 U。由于与其他字符相似，字母 D、F、I、O、Q 和 U 被排除在加拿大邮政编码之外。这是因为 D、I 和 O 可能与 0、1 和 0 混淆，而 F、Q 和 U 可能被误认为 E、0 和 V。

负向前瞻中的模式 `.*` 告诉正则表达式引擎，所寻找的字符类型可以出现在字符串中的任何位置，而不仅仅是开头。

加拿大邮政编码不能以字母 W 或 Z 开头。为确保字符串的第一个字符不是 W 或 Z，我们使用字符类 `[A-VXY]`。这告诉正则表达式引擎，该字符必须是 A 到 V 或 X 或 Y 中的任何字母，但不能是 W 或 Z。

除了上述两种情况外，加拿大邮政编码遵循一个简单的模式：六个交替的字母数字字符，中间可选一个空格。

让我们更深入地研究这个模式：

```
/^(?!.*[DFIOQU])[A-VXY][0-9][A-Z]\s[0-9][A-Z][0-9]$/
```

- `^` 断言在字符串开始的位置
- `(?!.*[DFIOQU])` 负向前瞻：断言下面的正则表达式不匹配
  - `.` 匹配任何字符（行终止符除外）
  - `*` 将前面的标记匹配零次到无限次，尽可能多次
  - `[DFIOQU]` 匹配列表 `DFIOQU` 中的单个字符
- `[A-VXY]` 匹配下面列表中存在的单个字符
  - `A-V` 匹配 A 到 V 范围内的单个字符
  - `XY` 匹配列表 `XY` 中的单个字符
- `[0-9]` 匹配 0 到 9 范围内的单个字符
- `[A-Z]` 匹配 A 到 Z 范围内的单个字符
- `\s` 匹配任何空白字符
- `[0-9]` 匹配 0 到 9 范围内的单个字符
- `[A-Z]` 匹配 A 到 Z 范围内的单个字符
- `[0-9]` 匹配 0 到 9 范围内的单个字符
- `$` 断言在字符串结束的位置

要在字符串中查找加拿大邮政编码，请将 `^` 和 `$` 替换为单词边界 (`\b`)：`/\b(?!.*[DFIOQU])[A-VXY][0-9][A-Z]\s[0-9][A-Z][0-9]\b/`。

通过验证邮政编码，您可以避免地址数据中的错误，从而更高效、更可靠地将商品或服务交付给预期的收件人。

### 移除重复行

### 任务

假设您需要在网站上显示球队排名，但您的数据是从另一个来源导入的，并且在导入过程中出现了错误。因此，现在您的新文档包含连续的重复行。

例如，假设您导入的数据包含以下行：

```
Team Power Rankings
#1 Cleveland Cavaliers 45-28
#2 Philadelphia 76ers 48-22
#2 Philadelphia 76ers 48-22
#3 Memphis Grizzlies 43-27
#4 Boston Celtics 49-23
#4 Boston Celtics 49-23
#4 Boston Celtics 49-23
```

在显示排名之前，您需要删除重复项，使其显示如下：

```
Team Power Rankings
#1 Cleveland Cavaliers 45-28
#2 Philadelphia 76ers 48-22
#3 Memphis Grizzlies 43-27
#4 Boston Celtics 49-23
```

您需要一个正则表达式来检测两个相同的行并删除其中一个。

### 解决方案

使用以下函数：

```javascript
function removeDuplicateLines(str) {
  const re = /^(.*)(?:\r?\n\1)+$/mg;
  return str.replace(re, "$1");
}

const str =
  `Team Power Rankings
#1 Cleveland Cavaliers 45-28
#2 Philadelphia 76ers 48-22
#2 Philadelphia 76ers 48-22
#3 Memphis Grizzlies 43-27
#4 Boston Celtics 49-23
#4 Boston Celtics 49-23
#4 Boston Celtics 49-23`;

const result = removeDuplicateLines(str);

console.log(result);
// Team Power Rankings
// #1 Cleveland Cavaliers 45-28
// #2 Philadelphia 76ers 48-22
// #3 Memphis Grizzlies 43-27
// #4 Boston Celtics 49-23
```

这将输出删除了任何重复行的字符串。

### 讨论

要使用正则表达式匹配行的开头，我们在开头使用符号 `^`。通常，`^` 只匹配字符串的开头，因此启用多行标志 (`m`) 以确保 `^` 和 `$` 在换行符处匹配非常重要。另外，请确保不要使用允许点匹配换行符的 dotAll 标志 (`s`)，因为这会导致正则表达式匹配整个字符串。

我们使用一对包含 `.*` 的括号来匹配一行的完整内容，包括空行。由于括号是一个捕获组，我们稍后可以使用反向引用来引用匹配的值。

在非捕获组 `(?: ... )` 中，我们使用了模式 `\r?\n\1` 来识别在 Unix 和类 Unix 系统 (`\n`) 或 Windows/DOS (`\r\n`) 文本文件中找到的行分隔符。接下来，我们尝试匹配先前用反向引用 `\1` 匹配的行。

如果该位置的行不匹配，则匹配过程失败，正则表达式引擎继续进行下一次匹配尝试。相反，如果找到匹配项，我们使用 `+` 量词重复该组（该组由换行符和反向引用组成），以匹配任何后续的相同行。

以下是正则表达式模式的细分：

```
/^(.*)(?:\r?\n\1)+$/mg;
```

- `^` 断言行的开始
- `(.*)` 第 1 个捕获组
  - `.` 匹配除行终止符外的任何字符
  - `*` 将前面的标记匹配零次或多次
- `(?:\r?\n\1)` 非捕获组
  - `\r` 匹配回车符
  - `?` 将前面的标记匹配零次或一次
  - `\n` 匹配换行符
  - `\1` 匹配与第 1 个捕获组匹配的相同文本
- `+` 将前面的标记匹配一次或多次
- `$` 断言行的结束
- 标志
  - `m`：启用多行，允许 `^` 和 `$` 匹配行的开始和结束
  - `g`：启用全局匹配，返回所有匹配项

由于我们正在执行搜索和替换操作，因此完整匹配（包括原始行和任何换行符）将从字符串中删除。要恢复初始行，我们在 `replace()` 的第二个参数中使用特殊替换模式 `$1`。

使用此技术删除重复行速度很快，但它不会删除被其他行分隔的重复行。下一个配方向您展示如何使用 JavaScript 的内置方法来完成此操作。

### 移除被其他行分隔的重复行

### 任务





假设你想消除像上一个示例中那样不相邻的重复行。例如，假设你有如下文本：

| ​ | 球队实力排名 |
| --- | --- |
| ​ | #1 克利夫兰骑士队 45-28 |
| ​ | #2 费城 76 人队 48-22 |
| ​ | #1 克利夫兰骑士队 45-28 |
| ​ | #3 孟菲斯灰熊队 43-27 |
| ​ | #2 费城 76 人队 48-22 |
| ​ | #4 波士顿凯尔特人队 49-23 |

你需要编写一个代码，输出如下结果：

| ​ | 球队实力排名 |
| --- | --- |
| ​ | #1 克利夫兰骑士队 45-28 |
| ​ | #2 费城 76 人队 48-22 |
| ​ | #3 孟菲斯灰熊队 43-27 |
| ​ | #4 波士顿凯尔特人队 49-23 |

你的代码应该能够移除重复的条目，即使它们与其他行交错排列。

### 解决方案

将字符串转换为数组，然后将数组传递给 `Set` 构造函数以移除重复项，最后将得到的 `Set` 转换回字符串：

[part_3/removing_dup_lines_v2/removing_dup_lines_v2_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_lines_v2/removing_dup_lines_v2_ex1.js)

```javascript
function removeDuplicateLines(str) {
  const arr = str.split(/\r?\n/);
  const set = [...new Set(arr)];
  const newStr = set.join("\n");
  return newStr;
}

const str =
  `Team Power Rankings
#1 Cleveland Cavaliers 45-28
#2 Philadelphia 76ers 48-22
#1 Cleveland Cavaliers 45-28
#3 Memphis Grizzlies 43-27
#2 Philadelphia 76ers 48-22
#4 Boston Celtics 49-23`;

const result = removeDuplicateLines(str);

console.log(result);
// Team Power Rankings
// #1 Cleveland Cavaliers 45-28
// #2 Philadelphia 76ers 48-22
// #3 Memphis Grizzlies 43-27
// #4 Boston Celtics 49-23
```

结果是一个移除了所有重复行的字符串。

### 讨论

首先，我们使用 `split(/\r?\n/)` 在换行符处分割字符串并创建一个数组。这样，我们就可以识别数组中的任何重复元素并将其消除。我们可以通过遍历数组项来实现这一点，或者更方便地，利用 `Set` 构造函数。

因此，我们将数组传递给 `Set()`：它会自动移除重复项，并返回一个包含唯一值的 `Set` 对象。之后，我们在数组内应用展开（`...`）语法，将 `Set` 再次转换回数组。最后，我们使用 `join("\n")` 将数组中的所有元素连接起来，每个元素之间用换行符分隔。

这种方法也可以用来移除彼此相邻的重复行；然而，上一个示例中解释的正则表达式解决方案会快得多。另一方面，本示例中描述的非正则表达式方法在移除被其他行隔开的重复项时，比正则表达式更快。

## 示例 61：移除重复空格

### 任务

假设你有一个网站，其博客部分允许发布访客文章。作为审稿人，你注意到提交的文章中有一个常见错误：单词之间有双空格。为了解决这个问题，你想创建一个函数，通过将双空格替换为单空格来自动识别并纠正这个错误。

一个快速但粗糙的将双空格转换为单空格的方法是使用 `replaceAll()` 方法，如下所示：

[part_3/removing_dup_spaces/removing_dup_spaces_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_spaces/removing_dup_spaces_ex1.js)

```javascript
const str = "A day without sunshine is like, you know, night.";

str.replaceAll("  ", " ");
// → "A day without sunshine is like, you know, night."
```

你传递给 `replaceAll()` 的第一个参数是要被第二个参数替换的模式。虽然 `replaceAll()` 在将双空格转换为单空格方面很有效，但在单词之间有超过两个空格的情况下它会失败：

[part_3/removing_dup_spaces/removing_dup_spaces_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_spaces/removing_dup_spaces_ex2.js)

```javascript
const str = "A day without sunshine is like, you know, night.";

str.replaceAll("  ", " ");
// → "A day without sunshine is like, you know, night."
```

你需要一个可以替换重复空格（而不仅仅是双空格）的解决方案。

### 解决方案

按空格分割输入字符串，将生成的子字符串存储在数组中，移除任何空的数组项，然后使用单个空格组合剩余的元素：

[part_3/removing_dup_spaces/removing_dup_spaces_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_spaces/removing_dup_spaces_ex3.js)

```javascript
function replaceRepeatedSpaces(str) {
  return str.split(" ").filter(i=>i).join(" ");
}

const str = "A day without sunshine is like, you know, night.";

replaceRepeatedSpaces(str);
// → "A day without sunshine is like, you know, night."
```

这段代码接受一个字符串，移除任何连续的空格实例，然后返回修改后的字符串，其中每个单词之间用单个空格字符分隔。

### 讨论

在这个函数中，我们接受一个字符串，并使用 `split(" ")` 方法将其分割成单个单词的数组。然后我们使用 `filter(i => i)` 方法从结果数组中移除任何空值或假值。`filter()` 方法创建一个新数组，包含原数组中所有通过回调函数定义的特定条件的元素。

请记住，回调函数需要返回 `true` 或 `false`。在这种情况下，我们使用箭头函数直接返回数组本身的值。因为空字符串是假值，它会被隐式转换为 `false` 并从数组中移除。

> **什么是真值和假值？**
>
> 真值是那些在作为布尔值求值时被视为真的值，而假值则被视为假。以下是 JavaScript 中被视为假值的值：
>
> *   `0` - 数字零
> *   `0n` - BigInt 零
> *   `""` - 空字符串
> *   `null` - 表示没有任何值
> *   `undefined` - 表示未定义的值
> *   `NaN` - 代表“非数字”，表示无效或无法表示的值
>
> 所有其他值，包括非空字符串、非零数字、数组、对象和函数，都被视为真值。

过滤后，我们得到一个单词数组，我们可以用单个空格将它们连接起来。如果你需要处理大量文本，使用正则表达式可能比使用 JavaScript 的方法稍快一些。然而，对于大多数其他情况，性能差异很小。

以下是使用正则表达式实现该解决方案的示例：

[part_3/removing_dup_spaces/removing_dup_spaces_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_spaces/removing_dup_spaces_ex4.js)

```javascript
function replaceRepeatedSpaces(str) {
  return str.replace(/ +/g," ");
}

const str = "A day without sunshine is like, you know, night.";

replaceRepeatedSpaces(str);
// → "A day without sunshine is like, you know, night."
```




需要记住的是，此方法仅替换空格字符，而非所有空白字符。空格字符是按下键盘空格键时产生的字符，而空白字符可以代表空格、制表符、换行符、换页符、回车符或其他类似字符。因此，虽然空格字符是空白字符的一种，但空白字符还有其他多种类型。

在替换空白字符时，使用正则表达式可能是更好的选择，因为它更简洁。你将在下一个方法中了解更多关于空白字符的知识。

| 方法 62 | 移除重复的空白字符 |

### 任务

假设你发现博客网站上的客座文章不仅包含多余的空格字符，还包含其他空白字符，如制表符。因此，这次你希望替换所有空白字符，包括空格、制表符（`\t`）、换行符（`\n`）、回车符（`\r`）、垂直制表符（`\v`）、换页符（`\f`）等。

例如，考虑以下字符串，其中“My”和“life”之间的空格由两个制表符组成。你可以通过在字符串中搜索`\t`来确认制表符的存在：

[part_3/removing_dup_whitespaces/removing_dup_whitespaces_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_whitespaces/removing_dup_whitespaces_ex1.js)

```javascript
const str = " My life needs editing.";

/My\t\t/.test(str); // → true
```

你需要一个解决方案，允许你找到重复的制表符或其他空白字符，并将其替换为单个空格。

### 解决方案

使用`\s`字符类匹配一个空白字符，然后再次使用`\s`匹配第一个空白字符之后的任何额外空白字符：

[part_3/removing_dup_whitespaces/removing_dup_whitespaces_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_whitespaces/removing_dup_whitespaces_ex2.js)

```javascript
const str = " My life needs editing.";

function removeExtraWhitespaces(str) {
  const re = /\s\s+/g;
  return str.replace(re, " ");
}

removeExtraWhitespaces(str);
// → " My life needs editing."
```

此函数的目的是将所有重复的空白字符（两个或更多）替换为单个空格字符。注意输出开头的单个空白字符。为确保函数也移除任何额外的前导/尾随空白字符，你应该在返回输出字符串之前应用`trim()`：

[part_3/removing_dup_whitespaces/removing_dup_whitespaces_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_whitespaces/removing_dup_whitespaces_ex3.js)

```javascript
const str = " My life needs editing.";

function removeExtraWhitespaces(str) {
  const re = /\s\s+/g;
  str = str.replace(re, " ");
  str = str.trim();
  return str;
}

removeExtraWhitespaces(str);
// → "My life needs editing."
```

任务完成！

### 讨论

在 JavaScript 中，“空格”和“空白字符”并非同一概念。空格字符是按下键盘空格键时产生的字符。但空白字符是一个更广泛的术语，包括任何表示文本中空白区域的字符。理解这两种字符之间的区别很重要，因为它们可能对你的代码产生不同的影响。

本方法中的解决方案会替换任何类型的空白字符，因此如果换行符（`\n`）跟在制表符（`\t`）之后，它们都会被替换为空格。如果你只想替换特定类型的空白字符，那么以下替代方法可能更适合你的需求。

| `\s` 的否定形式 |

| --- |

| ![images/aside-icons/tip.png](img/tip.png) | 请记住，当使用大写字母`\S`时，它的功能与小写字母`\s`相反或是否定。`\S`使你能够匹配任何非空白字符。 |

### 方法 63 | 用相同类型替换重复的空白字符

### 任务

想象一下，你的空白字符移除脚本对段落和标题有效，但你遇到某些列表项前有多余制表符的帖子，如下所示：

```
My list:
1. Item one
2. Item two
3. Item three
```

如果你实现前一个方法中的解决方案，重复的制表符将被替换为单个空格字符，导致列表项的外观不一致：

```
My list:
1. Item one
2. Item two
3. Item three
```

你需要一个解决方案，将重复的空白字符替换为相同类型的空白字符。

### 解决方案

使用捕获组捕获重复的空白字符，并使用`$1`引用它：

[part_3/removing_dup_whitespaces_same_type/removing_dup_whitespaces_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/removing_dup_whitespaces_same_type/removing_dup_whitespaces_ex1.js)

```javascript
const str = `My list:
 1. Item one
 2. Item two
 3. Item three`;

function removeExtraWhitespaces(str) {
  const re = /(\s)\1+/g;
  return str.replace(re, "$1");
}

removeExtraWhitespaces(str);
//"My list:
// 1. Item one
// 2. Item two
// 3. Item three"
```

此函数将重复的空白字符替换为相同类型的单个空白字符。

### 讨论

在此方法中，`str` 包含一个项目列表，其中每个项目都用制表符（`\t`）缩进。然而，第一个项目有一个我们想要移除的额外制表符。在函数内部，我们使用 `(\s)\1+` 来匹配任何空白字符，后跟一个或多个相同空白字符的出现。

因为我们希望将所有这些制表符替换为单个制表符，所以我们使用反向引用来匹配捕获组 `(\s)` 匹配的相同字符。

然后，我们使用特殊的替换模式 `$1` 将匹配的字符替换为相同类型的空白字符。正则表达式末尾的 `g` 标志表示全局匹配，这意味着它将在输入字符串中搜索模式的所有出现。

### 方法 64 | 提取双引号中的文本

### 任务

假设你有一个电影评论网站，并希望在页面中加入一个小游戏组件。该游戏提示读者根据给定的昵称猜测名人的名字。

你的数据源包含一个字符串，其中包含名人姓名及其对应昵称的列表，所有内容都用双引号括起来，如下所示：

```
1. Dwayne Johnson, also known as "The Rock"
2. Scarlett Johansson, also known as "Scarjo"
3. Bradley Cooper, also known as "Coop"
4. Jennifer Lawrence, also known as "Nitro"
5. Hugh Jackman, also known as "Sticks"
6. Tom Hardy, also known as "Weasel"
```

你的初始任务是从字符串中提取带引号的文本，以便构建一个昵称数组：

```
["The Rock", "Scarjo", "Coop", "Nitro", "Sticks", "Weasel"]
```

你需要一种方法来检测一对引号并提取其中的文本。

### 解决方案

在正则表达式模式的开头和结尾添加双引号，并使用否定字符类来匹配非双引号的字符：

[part_3/extracting_text_in_double_quotes/double_quoted_text_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/extracting_text_in_double_quotes/double_quoted_text_ex1.js)

```javascript
const str =
```




| ​  | ​*`1\. 道恩·强森，又名“巨石”`*​ |

| ​  | ​*`2\. 斯嘉丽·约翰逊，又名“斯嘉丽”`*​ |

| ​  | ​*`3\. 布莱德利·库珀，又名“库珀”`*​ |

| ​  | ​*`4\. 詹妮弗·劳伦斯，又名“氮”`*​ |

| ​  | ​*`5\. 休·杰克曼，又名“棍子”`*​ |

| ​  | ​*`6\. 汤姆·哈迪，又名“黄鼠狼”``*​; |

| ​  | `function` extractQuotes(str) { |

| ​  | `const` re = `/"/g`; |

| ​  | `const` quotes = [...str.matchAll(re)].map(value => value[1]); |

| ​  |  |

| ​  | `return` quotes; |

| ​  | } |

| ​  |  |

| ​  | extractQuotes(str); |

| ​  | `// → ["The Rock", "Scarjo", "Coop", "Nitro", "Sticks", "Weasel"]` |

此函数返回一个包含引号内文本的数组，结果中不包含引号本身。

### 讨论

双引号在正则表达式中没有特殊含义，因此我们只需将其添加到模式中。接下来，我们使用 `[^"]` 来匹配任何非双引号的字符，并附加一个 `*` 以使该字符类重复零次或多次。该模式以 `"` 结尾，用于匹配闭合的双引号。

为了检索所有匹配项的捕获组，我们使用 `matchAll()` 方法。由于 `matchAll()` 返回一个迭代器，我们可以使用展开语法（`…`）来解包该对象，并从结果中生成一个数组。这样我们就可以对其使用数组方法。

由于正则表达式模式中有一个捕获组，每个匹配结果都包含一个有两个元素的数组：整个匹配的子字符串和引号内的内容。通过使用 `value[1]`，我们访问数组的第二个元素，它对应于引号内的内容。然后我们将它们存储在 `quotes` 数组中。

匹配用单引号括起来的字符串可能更具挑战性，因为引号内的文本可能包含撇号，例如 ‘I can’t.’。下一个配方提供了一个提取用单引号括起来的文本的解决方案。

| 配方 65 | 提取用单引号括起来的文本 |

### 任务

假设你的迷你游戏小部件的数据源将昵称用单引号而不是双引号列出。与双引号相比，提取单引号内的文本可能更具挑战性，因为昵称本身可能包含撇号。

例如：

| ​  | Michael Eugene Archer, also known as 'D'Angelo' |

你需要一个能够准确识别一对单引号，同时将其与撇号区分开来的解决方案。

### 解决方案

利用环视断言：

[part_3/extracting_text_in_single_quotes/single_quoted_text_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/extracting_text_in_single_quotes/single_quoted_text_ex1.js)

| ​  | `const` str = |

| ​  | `1\. Michael Eugene Archer, also known as 'D'Angelo'` |

| ​  | `2\. Scarlett Johansson, also known as 'Scarjo'` |

| ​  | `3\. Bradley Cooper, also known as 'Coop'` |

| ​  | `4\. Jennifer Lawrence, also known as 'Nitro'` |

| ​  | `5\. Hugh Jackman, also known as 'Sticks'` |

| ​  | `6\. Tom Hardy, also known as 'Weasel'`; |

| ​  |  |

| ​  | `function` extractQuotes(str) { |

| ​  | `const` re = `/ (?<!\w) ' (.+?) ' (?!\w) /g`; |

| ​  | `const` quotes = [...str.matchAll(re)].map(value => value[1]); |

| ​  |  |

| ​  | `return` quotes; |

| ​  | } |

| ​  |  |

| ​  | extractQuotes(str); |

| ​  | `// → ["D'Angelo", "Scarjo", "Coop", "Nitro", "Sticks", "Weasel"]` |

此解决方案允许你捕获不是更大单词一部分或未被其他单词字符包围的单引号字符串。

### 讨论

让我们逐步分析这个正则表达式：

| ​  | `/(?<!\w)'(.+?)'(?!\w)/` |

| ​  |  |

| ​  | ● `(?<!\w)` 负向后行断言：断言内部的正则表达式不匹配 |

| ​  | ○ `\w` 匹配任何单词字符 |

| ​  | ● `'` 字面匹配字符 `'` |

| ​  | ● `(.+?)` 第 1 个捕获组 |

| ​  | ○ `.` 匹配任何字符（行终止符除外） |

| ​  | ○ `+?` 匹配前一个标记一到无限次，尽可能少地匹配（懒惰模式） |

| ​  | ● `'` 字面匹配字符 `'` |

| ​  | ● `(?!\w)` 负向先行断言：断言内部的正则表达式不匹配 |

| ​  | ○ `\w` 匹配任何单词字符 |

该正则表达式以负向后行断言开始，匹配一个前面没有单词字符（字母、数字或下划线）的开头单引号。因此，它不会匹配像 “What’s” 这样的单词。接下来，`(.+?)` 匹配一个或多个任意字符。问号使匹配变为非贪婪模式，这意味着量词会尝试尽可能少地匹配其前面的项目（参见配方 38，使用问号创建懒惰量符）。如果没有问号，该模式将匹配字符串中最后一个闭合的引号。

最后，`'(?!\w)` 匹配一个后面不跟单词字符的单引号——这要归功于负向先行断言。

| 配方 66 | 转义字符串以在正则表达式中使用 |

### 任务

想象一个场景，你正在为一个在线书店设计搜索功能。在应用的搜索功能中，有一个字段，用户可以输入部分书名或作者姓名来查找他们想要的特定书籍。

你的代码涉及使用用户提供的字符串作为正则表达式的一部分来搜索数据库。为了保护你的应用免受潜在攻击，你应该实现一个函数，在将用户提供的字符串用作搜索模式的一部分之前，转义其中所有的正则表达式元字符。

转义可确保字符串中的特殊字符得到妥善处理，不会无意中影响正则表达式的行为。

### 解决方案

为了确保模式中具有特殊含义的字符被视为普通字符，不进行任何特殊解释，你可以创建一个函数，在这些字符前添加一个反斜杠：

[part_3/escaping_metacharacters/escaping_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/escaping_metacharacters/escaping_ex1.js)

| ​  | `function` escapeRegex(str) { |

| ​  | `const` re = `/[*\-\\^$+?.()|[\]{}]/g`; |

| ​  | `return` str.replace(re, `"$&"`); |

| ​  | } |

| ​  |  |

| ​  | `const` str = `These should be escaped: - \ ^ $ * + ? . ( ) | [ ] { }`; |

| ​  | `const` escaped = escapeRegex(str); |

| ​  |  |

| ​  | console.log(escaped); |

| ​  | `// → "These should be escaped: \- \\ \^ \$ \* \+ \? \. \( \) \| \[ \] \{ \}"` |

该字符串现在可以安全地用作正则表达式的一部分。

### 讨论

本配方的正则表达式将所有正则表达式元字符封装在一个字符类中。方括号 `[]` 表示一个字符类，这意味着类中的任何字符都将被匹配。然后，`replace()` 方法将所有出现的元字符替换为其转义版本。

替换字符串中的 `$&` 代表匹配到的子字符串本身。注意它前面的双反斜杠：由于反斜杠用作转义字符，如果你想在字符串中添加一个字面反斜杠，就不能直接使用它。相反，你需要连续输入两个反斜杠。这是因为第一个反斜杠充当第二个反斜杠的转义字符，告诉 JavaScript 将第二个反斜杠视为字面字符，而不是转义序列。

以下是转义字符类中每个字符的原因：

*   `-` 连字符在字符类中定义一个字符范围。为了防止在字符类中包含文本时意外创建范围，有必要对其进行转义。

*   `\` 反斜杠可用于使某些字面字符具有特殊含义。例如，`\n` 创建一个换行符（而不是一个反斜杠后跟字母 n）。





# 正则表达式基础

*   `^` 符号匹配行/字符串的开头。它也可以创建否定字符类。

*   `$` 符号匹配行/字符串的结尾。

*   `*` 量词匹配其前面的项零次或多次。

*   `+` 量词匹配其前面的项一次或多次。

*   `?` 量词匹配其前面的项零次或一次。

*   `.` 符号匹配任何字符。

*   `|` 竖线匹配两个或多个选项中的任何一个。

*   `()` 圆括号用于捕获、分组和其他构造。

*   `[]` 方括号创建一个字符类。

*   `{}` 花括号创建一个量词。

在使用本配方中的模式时，请确保使用 `g` 标志来替换所有匹配项，而不仅仅是第一个。

在正则表达式中使用用户提供的输入时，务必小心。如果不这样做，可能会使你的程序容易受到一种称为 ReDoS（正则表达式拒绝服务）的攻击。攻击者可能通过提供一个极其复杂、需要大量时间处理的正则表达式来利用你的程序。

在浏览器中评估用户输入时，ReDoS 攻击通常会导致浏览器挂起。但是，当输入在服务器上评估时，后果可能更严重，并可能导致拒绝服务攻击。在这种攻击中，攻击者用大量高处理密集型请求淹没服务器，从而有效地阻止服务器为合法请求提供服务。

在这种情况下，保护你的程序免受 ReDoS 攻击并不太困难：转义所有可能改变表达式模式的元字符。这可以通过在元字符前放置一个反斜杠来实现，这告诉正则表达式引擎将其视为字面字符。

| 在其他语言中转义元字符 |

| --- |

| ![images/aside-icons/tip.png](img/tip.png) | 几种编程语言中存在自动转义正则表达式元字符的内置函数。例如，Java 有 `Pattern.quote(str)`，Python 提供了 `e.escape(str)`。如果你使用 Lodash 库，你也可以利用其 `_.escapeRegExp()` 方法来转义元字符。 |

| 配方 67 | 从文件名中剥离无效字符 |

### 任务

假设你运营一个文件托管服务。为确保下载过程顺利，你应该避免在提供下载的文件的文件名中使用某些字符。在 iOS 和 macOS 中，文件名不能包含冒号 (`:`)，而 Android 和 Windows 操作系统有更严格的限制，不允许在文件名中使用 `<`、`>`、`:`、`"`、`/`、`\`、`|`、`?` 和 `*`。

原因是操作系统使用这些字符来将路径括在引号中、分隔驱动器和目录、指示通配符和命令行重定向等。此外，Windows 保留某些单词作为内部用途，因此它们不能用作文件名。

这些保留名称如下：

| ​ | LPT1, LPT2, LPT3, LPT4, LPT5, LPT6, LPT7, LPT8, LPT9, |

| ​ | COM1, COM2, COM3, COM4, COM5, COM6, COM7, COM8, COM9, |

| ​ | CON, PRN, AUX, NUL |

当尝试下载文件名中包含无效字符的文件时，Windows 会自动将这些字符替换为下划线，而不会向用户发出任何警告。为避免此类问题，你可能需要创建一个脚本，该脚本可以检测文件名中的问题字符，并在继续下载之前通知用户解决它们。

### 解决方案

为了提高可读性和可维护性，分别测试每个字符和单词列表比将它们合并并使用单个正则表达式更容易。创建一个函数，该函数接受文件名作为输入，对每个正则表达式进行测试，如果测试通过则返回 `true`：

[part_3/striping_invalid_characters/striping_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/striping_invalid_characters/striping_ex1.js)

```javascript
let reservedNames =
`LPT1, LPT2, LPT3, LPT4, LPT5, LPT6, LPT7, LPT8, LPT9,
COM1, COM2, COM3, COM4, COM5, COM6, COM7, COM8, COM9,
CON, PRN, AUX, NUL`;

// Create an array from the reservedNames string
reservedNames = reservedNames.split(/,\s*/);

function isValidFilename(name) {
  const re1 = new RegExp(`^(${reservedNames.join("|")})$`, "i");
  const re2 = /[<>:"/\\|?*]/;
  return !(re1.test(name) || re2.test(name));
}

isValidFilename("COM1"); // → false
isValidFilename("com1"); // → false
isValidFilename("com1_"); // → true
isValidFilename("@com1"); // → true
isValidFilename("]-:"); // → false
isValidFilename("<myfile>"); // → false
```

成功！

### 讨论

首先，准备一个包含无效字符/名称的数组。如果你像我一样不想通过输入来创建数组，你可以使用 `split()` 方法来分隔保留名称并将它们存储在数组中。结果将如下所示：

```javascript
let reservedNames =
`LPT1, LPT2, LPT3, LPT4, LPT5, LPT6, LPT7, LPT8, LPT9,
COM1, COM2, COM3, COM4, COM5, COM6, COM7, COM8, COM9,
CON, PRN, AUX, NUL`;

reservedNames.split(/,\s/);
// → ["LPT1", "LPT2", "LPT3", "LPT4", "LPT5", "LPT6", "LPT7", "LPT8", "LPT9",
// "COM1", "COM2", "COM3", "COM4", "COM5", "COM6", "COM7", "COM8", "COM9",
// "CON", "PRN", "AUX", "NUL"]
```

在 `isValidFilename()` 函数内部，我们使用 `RegExp` 构造函数将结果数组的项与管道符号连接起来，形成交替，如：`LPT1|LPT2|LPT3...`

如果你想避免动态创建模式，你不必单独输入每个名称。相反，可以利用字符类来定义范围：

```regex
/^(LPT[1-9]|COM[1-9]|CON|PRN|AUX|NUL)$/i
```

只有当文件名不包含其他字符时，包含这些单词的文件名才是无效的。例如，“LPT1”是无效的文件名，但“LPT1z”或“ALPT1”不是。模式开头的脱字符 (`^`) 断言字符串的开头，并确保没有其他字符出现在所需字符串匹配之前。同样，美元符号 (`$`) 断言字符串的结尾。

第二个模式列出了保留字符，仅包含九个字符。因此，只需将它们包含在使用方括号 `[]` 的字符类中就足够了。字符类匹配出现在括号之间的任何单个字符，因此我们可以检查给定字符串中是否存在这些字符中的任何一个。

在字符类内部，反斜杠被视为元字符，因此需要用另一个反斜杠转义。但是，所有其他字符都被视为字面字符。

文件名可能包含操作系统或文件系统不允许的字符。通过使用正则表达式模式，我们可以检测这些字符并提供无问题的下载过程。

| 配方 68 | 匹配浮点数 |

### 任务

假设你打算编写一个正则表达式来匹配浮点值，因为你想从字符串中提取股票价格。或者也许你想检索具有浮点表示的其他值，例如利率、传感器读数、温度或坐标（纬度和经度）。

你希望能够指定符号、整数和小数部分的存在是强制性的还是可选的。要使用的正则表达式取决于浮点数的可选组件。因此，本配方提供了不同的模式作为潜在解决方案。

### 解决方案

匹配具有符号、整数和小数部分的浮点值：




| ​ | `[+-]\d+\.\d+` |

匹配一个可能带有可选符号，但必须包含整数部分和小数部分的浮点值：

| ​ | `[+-]?\d+\.\d+` |

匹配一个符号和整数部分可选，但小数部分必须存在的浮点值：

| ​ | `[+-]?\d*\.\d+` |

#### 示例：

让我们提取字符串中出现的第一个浮点数。该值可能有一个可选的符号，但必须包含整数部分和小数部分：

[`part_3/matching_floating_points/fp_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_3/matching_floating_points/fp_ex1.js)

```javascript
function extractFloatingPoint(str) {
  const re = /[+-]?\d+\.\d+/;
  return str.match(re)[0];
}

extractFloatingPoint("It's -4.19 today.");
// → "-4.19"
```

任务完成！

### 讨论

在第一个模式中，我们使用方括号创建了一个字符类，用于匹配加号（`+`）或减号（`-`），后跟一个或多个数字（`\d+`），再后跟一个字面量的句点（`.`），最后再跟一个或多个数字（`\d+`）。这匹配一个浮点数。在字符类后添加问号使符号变为可选。类似地，在整数数字重复部分将加号替换为星号，允许匹配零个或多个数字，而不是一个或多个。

在示例中，我们验证的是一个浮点数是否存在于更大的文本主体中。但是，如果你想验证整个输入是否是一个浮点数，你应该使用 `^` 和 `$` 边界。

| 配方 69 | 匹配带千位分隔符的格式化数字 |

### 任务

假设你正在开发一个价格比较应用，以帮助用户比较各种在线零售商的产品或服务价格。由于价格通常包含千位分隔符，你需要一个能够准确检测带千位分隔符的数字的正则表达式模式。

因此，如果一个网站这样列出产品：

| ​ | 超值优惠！$7,499 降价 20% |

你的正则表达式应该能够提取出 `7,499`。

### 解决方案

要提取带千位分隔符的数字，你可以使用这个函数：

[`part_3/matching_thousand_separators/matching_thousand_separators_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_3/matching_thousand_separators/matching_thousand_separators_ex1.js)

```javascript
function extractNumbers(str) {
  const re = /\d{1,3}(?:,\d{3})*(?:\.\d+)?/g;
  return str.match(re)[0];
}

extractNumbers("Great deal! $7,499 %20 Price drop");
// → "7,499"
```

此代码中的正则表达式模式匹配使用逗号作为千位分隔符、点作为小数分隔符的数字。匹配小数部分是可选的，但如果小数部分不存在，则不应包含小数点。

### 讨论

位数较多的数字通常使用逗号或句点等分隔符分组——以便于阅读。通常，英语国家使用逗号作为分隔符，例如 `20,000`，而欧洲国家使用句点或空格，如 `20.000` 或 `20 000`。

本配方中的模式首先匹配 1 到 3 位数字的序列，后跟一个匹配零个或多个逗号后跟三位数字的组。这两个模式的组合匹配任何包含一个或多个由逗号分隔的三位数字组的数字。为了使小数部分可选，我们只需在组后添加一个问号。

让我们逐步检查正则表达式模式：

```
/\d{1,3}(?:,\d{3})*(?:\.\d+)?/

● \d 匹配一个数字
○ {1,3} 匹配前一个标记 1 到 3 次
● (?:,\d{3}) 非捕获组
○ , 匹配逗号字符
○ \d 匹配一个数字
○ {3} 精确匹配前一个标记 3 次
● * 匹配前一个标记零次或多次
● (?:\.\d+)? 非捕获组
○ \. 匹配句点字符
○ \d 匹配一个数字
○ + 匹配前一个标记一次或多次
● ? 匹配前一个标记零次或一次
```

以下是一些匹配此模式的数字示例：

| ​ | 1 |
| ​ | 100 |
| ​ | 1,000 |
| ​ | 10,000 |
| ​ | 100,000 |
| ​ | 1,000,000 |
| ​ | 1,000,000.00（小数点在千位分隔符之后） |

以下是一些无法正确匹配的数字示例：

| ​ | 1.000.000（使用句点代替逗号） |
| ​ | 1,00（数字分组不正确） |
| ​ | 10,0（数字分组不正确） |

要匹配使用句点而非逗号作为千位分隔符的数字，我们需要稍微调整模式。将第二组中的逗号替换为句点，将第三组中的句点替换为逗号：

[`part_3/matching_thousand_separators/matching_thousand_separators_ex2.js`](http://media.pragprog.com/titles/fkjavascript/code/part_3/matching_thousand_separators/matching_thousand_separators_ex2.js)

```javascript
function extractNumbers(str) {
  const re = /\d{1,3}(?:\.\d{3})*(?:,\d+)?/g;
  return str.match(re)[0];
}

extractNumbers("For sale €1.499.000 3 beds 4 baths");
// → "1.499.000"
```

此函数允许我们匹配德国、希腊和意大利等国家使用的千位分隔符。如果你想为数字添加千位分隔符，可以利用配方 15 中讨论的 `Intl.NumberFormat()` 构造函数，使用 `Intl.NumberFormat()` 为数字添加千位分隔符。

| 配方 70 | 匹配邻近的单词 |

### 任务

假设你想在教程数据库中搜索“客户端”这个术语，因为你被要求评估客户端问题是否对新员工有足够的覆盖。如果你编写一个只匹配精确单词的正则表达式，它将无法检索到包含“客户端”和“端”但彼此不相邻的实例。例如，包含“客户端和服务端”或“客户端和服务端”等短语的教程将不会包含在搜索结果中。

但是，如果你指定对单词进行邻近搜索，即它们出现在彼此的一定字符数范围内，这将帮助你找到更多相关结果。因此，你需要创建一个模式，只要单词出现在彼此的特定距离内，就能定位它们。

### 解决方案

要查找彼此邻近的单词，请使用以下函数：

[`part_3/proximity_search/proximity_search_ex1.js`](http://media.pragprog.com/titles/fkjavascript/code/part_3/proximity_search/proximity_search_ex1.js)

```javascript
function findNearbyWords(text, word1, word2, maxDistance) {
  const regex = new RegExp(`${word1}.{0,${maxDistance}}${word2}`, "gi");
  const matches = text.match(regex);
  return matches;
}

const text = "Both client- and server-side scripts must validate form data.";
const word1 = "client";
const word2 = "side";
const maxDistance = 20;

findNearbyWords(text, word1, word2, maxDistance);
// → ["client- and server-side"]
```

此函数在 20 个字符范围内对“客户端”和“端”执行邻近搜索，并检索包含它们的字符串部分。

### 讨论



我们通过使用一个模板字面量来构建模式，该字面量包含 `word1` 和 `word2` 变量，以及 `maxDistance` 变量作为量词 `{0,${maxDistance}}`，用于匹配 `word1` 和 `word2` 之间的内容。请注意，`${word1}`、`${maxDistance}` 和 `${word2}` 是用于执行替换的 JavaScript 占位符，它们与正则表达式语法完全不同。让我们仔细看看：

| ​ | `${word1}.{0,${maxDistance}}${word2}` |
| --- | --- |
| ​ | ● `${word1}` 被替换为 "client" |
| ​ | ● `.` 匹配任何非换行符的字符 |
| ​ | ○ `{0,${maxDistance}}` 被替换为 `{0,20}`，因此它匹配前一个标记 0 到 20 次 |
| ​ | ● `${word2}` 被替换为 "side" |

此外，我们为正则表达式添加了 `g` 和 `i` 标志，使其成为全局匹配且不区分大小写。然后，我们使用正则表达式对象作为参数，在文本上调用 `match()` 方法。输出将是一个匹配项数组，其中包含在 `maxDistance` 字符内彼此相邻的 `word1` 和 `word2`。

邻近搜索技术在搜索复杂或技术性信息时尤其有用。通过指定我们希望看到某些单词或短语彼此靠近出现的结果，我们可以更准确地找到所需的文本。

| 配方 71 | 突出显示包含特定单词的句子 |
| --- | --- |

### 任务

假设你打算为你的程序添加一个搜索功能，该功能可以突出显示文本中包含特定单词的所有句子。例如，你正在将一本翻译书籍与原文进行比较，原文使用了一个具有多种含义的单词。你不仅需要看到这个单词，还需要看到它使用的上下文，以帮助检查是否使用了正确的翻译。

虽然使用正则表达式找到这个单词相对简单，但识别它所在的句子则更具挑战性。要突出显示文本中找到的指定单词所在的句子，你应该编写一个能够区分一个句子和另一个句子的模式。

### 解决方案

首先编写 JavaScript 组件，它包含两个主要函数：`highlight()` 和 `unhighlight()`。`highlight()` 函数检索在 HTML 输入中输入的搜索值，并应用一个正则表达式来识别包含搜索词的句子。通过将匹配的句子用 `<mark></mark>` 标签包裹起来，你可以实现你的目标：

[part_3/highlighting_sentences/highlight_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/highlighting_sentences/highlight_ex1.js)

```javascript
const el = document.querySelector("#string");

function highlight() {
  // Get the value of #input
  const keyword = document.querySelector("#input").value;

  // If the input is empty don't execute the rest of the function
  if(keyword === "") {
    return;
  }

  // Remove any existing highlights from the text
  unhighlight();

  // Construct a regular expression
  const re = new RegExp(`([^.!?]*\\b${keyword}\\b[^.!?]*.?)`, "gi");

  // Wrap each sentence in a pair of <mark></mark> tags
  el.innerHTML = el.innerHTML.replace(re,"<mark>$1</mark>");
}

function unhighlight() {
  // Construct a regex that matches <mark> and </mark> tags
  const re = /<\/?mark>/g;

  // Remove tags by replacing each tag with an empty string
  el.innerHTML = el.innerHTML.replace(re, "");
}

document.querySelector("#highlight").addEventListener("click", highlight);
document.querySelector("#unhighlight").addEventListener("click", unhighlight);
```

现在，创建两个 HTML 按钮：一个用于启动突出显示，另一个用于撤销该效果。你还需要一个输入框来输入搜索关键词：

```html
<button id="highlight">Highlight All</button>
<button id="unhighlight">Unhighlight</button>
<input id="input" type="text" value="crocodiles">
```

输入元素有一个默认值 "crocodiles"。如果你不希望页面加载时输入框中显示任何文本，可以移除 `value` 属性。为了简单起见，让我们将要搜索的文本限制为几个句子：

[part_3/highlighting_sentences/highlight_ex1.xhtml](http://media.pragprog.com/titles/fkjavascript/code/part_3/highlighting_sentences/highlight_ex1.xhtml)

```html
<!doctype html>
<html lang="en-us">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <script src="highlight_ex1.js" defer></script>
</head>
<body>
  <p id="string">
    Crocodiles are like giant lizards with a serious attitude problem. They're
    like the grumpy old men of the animal kingdom, constantly scowling and
    grunting like they've got a bad case of indigestion. But despite their
    intimidating demeanor, crocodiles do have a soft side. Just try playing
    them some smooth jazz or offering them a plate of freshly baked cookies
    —they'll be putty in your hands. All in all, crocodiles are just
    misunderstood creatures in need of a little love and a good chiropractor.
  </p>

  <button id="highlight">Highlight All</button>
  <button id="unhighlight">Unhighlight</button>
  <input id="input" type="text" value="crocodiles">
</body>

</html>
```

太棒了！现在代码会突出显示文本中包含特定术语的每个句子。

### 讨论

在 JavaScript 代码中，我们定义了两个函数和两个事件监听器。第一个函数 `highlight()` 在用户点击 "highlight" 按钮时执行。在函数内部，我们首先检索用户的输入值并将其存储在一个名为 `keyword` 的变量中。如果输入为空，我们不做任何操作就终止函数。如果输入不为空，我们调用 `unhighlight()` 来移除 HTML 元素中任何现有的突出显示。

接下来，我们创建一个正则表达式模式来匹配任何包含 `keyword` 的句子。我们使用否定字符类 `[^.!?]` 来匹配一个不是点、感叹号或问号的单个字符。这使我们能够区分一个句子和另一个句子。如果你想让模式识别以其他标点符号（如冒号）结尾的句子，可以将它们包含在字符类中。

注意第 17 行，我们创建了一个 `RegExp` 对象的实例，而不是正则表达式字面量。这是必要的，因为我们想将 HTML 输入中的文本动态插入到正则表达式模式中。我们还需要使用反引号来分隔模式，而不是双引号或单引号。没有反引号，`${keyword}` 占位符将无法按预期工作。

注意单词边界 (`\b`) 前面的反斜杠。因为我们在 `RegExp` 对象中使用单词边界，所以需要用反斜杠对其进行转义。

以下是正则表达式引擎感知该模式的方式：

| ​ | `([^.!?]*\\b${keyword}\\b[^.!?]*.?)` |
| --- | --- |
| ​ | ● `([^.!?]*\\b${keyword}\\b[^.!?]*.?)` 第 1 个捕获组 |
| ​ | ○ `[^.!?]` 匹配任何不是 `.`、`!` 或 `?` 的字符 |
| ​ | ○ `*` 匹配前一个项的零次或多次序列 |
| ​ | ○ `\\b` 断言一个单词边界 |
| ​ | ○ `${keyword}` 将 `keyword` 常量的值插入到模式中 |
| ​ | ○ `\\b` 断言一个单词边界 |
| ​ | ○ `[^.!?]` 匹配任何不是 `.`、`!` 或 `?` 的字符 |



| ​  | ○ `*` 匹配前一个项目的零个或多个序列 |

| ​  | ○ `.` 匹配任何非换行符的字符 |

| ​  | ○ `?` 匹配前一个项目的零个或一个出现 |

| ​  | ● 标志 |

| ​  | ○ `g` 告诉正则表达式引擎匹配所有出现，而不是在第一次匹配后停止 |

| ​  | ○ `i` 使搜索不区分大小写 |

在函数末尾，我们使用 `replace()` 方法将模式的所有匹配项替换为被 `<mark></mark>` 包围的匹配字符串。在 HTML 中，有多种方式可以表示具有重要意义的文本。在这种情况下，我们选择了 `<mark>` 元素，它指示网页浏览器通过将包含的文本高亮显示为黄色来强调它。

第二个函数 `unhighlight()` 在用户点击“取消高亮”按钮时被调用。它只是创建一个正则表达式模式，匹配 HTML 中的任何 `<mark>` 或 `</mark>` 标签，然后使用 `replace()` 方法移除这些标签。最后两行代码分别为“高亮”和“取消高亮”按钮添加相应的事件监听器。当每个按钮被点击时，相应的函数就会执行。

在正则表达式中使用用户提交的输入时务必谨慎。如果你不验证输入，你的程序可能会容易受到一种称为 ReDoS 的潜在攻击。要了解如何保护你的应用程序免受此类攻击，请参阅配方 66，为在正则表达式中使用而转义字符串。

| 配方 72 | 实时高亮显示文本 |

### 任务

假设你想为你的应用程序添加一个搜索功能，其行为类似于 Google Chrome 的“页面内查找”工具。有了这个功能，当用户在搜索字段中输入他们的搜索查询时，Chrome 会实时高亮显示页面上相应的文本。这使用户能够快速找到他们正在搜索的信息，而无需手动扫描整个页面。

### 解决方案

定义一个包含一个输入元素和一个包含一些文本的 div 元素的 HTML 页面。输入元素应具有 ID “search-input”，div 元素应具有 ID “search-results”：

[part_3/highlighting_in_realtime/highlighting_in_realtime_ex1.xhtml](http://media.pragprog.com/titles/fkjavascript/code/part_3/highlighting_in_realtime/highlighting_in_realtime_ex1.xhtml)

```html
<!DOCTYPE html>
<html>
<head>
<script src="highlighting_in_realtime_ex1.js" defer></script>
</head>
<body>
<input type="text" id="search-input" placeholder="Search...">
<div id="search-results">Snakes are quite the characters. Have you seen
their fashion sense? It's all stripes and scales, like they're trying to
be both a zebra and a dragon at the same time. But don't let their smooth
moves fool you—snakes can be quite hiss-terical when they want to be.
</div>
</body>
</html>
```

现在，创建 JavaScript 代码来获取输入并高亮显示文本：

[part_3/highlighting_in_realtime/highlighting_in_realtime_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/highlighting_in_realtime/highlighting_in_realtime_ex1.js)

```javascript
const searchInput = document.querySelector("#search-input");
const searchResults = document.querySelector("#search-results");
const content = searchResults.innerHTML;

function highlightText() {
  const searchText = searchInput.value.trim().toLowerCase();

  if (searchText.length > 0) {
    const searchRegex = new RegExp(searchText, "gi");
    const highlightedText = content.replace(searchRegex, "<mark>$&</mark>");

    searchResults.innerHTML = highlightedText;
  } else {
    searchResults.innerHTML = content;
  }
}

searchInput.addEventListener("input", highlightText);
```

这段代码创建了一个实时搜索功能，当用户在输入字段中输入时，它会高亮显示“search-results” div 元素中搜索词的所有出现。

### 讨论

JavaScript 代码首先创建对输入、div 和 div 元素内容的引用。我们使用 `addEventListener()` 方法为输入元素添加一个事件监听器。该事件监听器监听输入值的变化，并在输入发生变化时触发 `highlightText()` 函数。

在 `highlightText()` 内部，我们检索输入到 `searchInput` 元素中的值，移除任何前导或尾随空白字符，将剩余的字符串值转换为小写，并将结果存储在 `searchText` 变量中。

接下来，我们检查 `searchText` 的长度是否大于零。如果是，我们使用给定的输入创建一个正则表达式对象。我们还将 `g` 和 `i` 标志作为第二个参数传递，以指示正则表达式应全局匹配所有出现且不区分大小写。

通过对 `content` 变量使用 `replace()` 方法，我们将搜索文本的所有出现替换为被 HTML `<mark>` 标签包裹的相同文本。最后，我们更新 `searchResults` 元素的 `innerHTML` 属性以显示高亮显示的文本。

如果 `searchText` 的长度为零，我们将 `innerHTML` 属性设置为原始的 `content` 变量，这会显示文本的初始状态。这一步至关重要，因为如果用户删除了整个搜索词，文本就不应该再有高亮显示了。

用户越来越期望能够实时响应其操作的交互式和动态界面。一个已经流行起来的功能就是实时文本高亮显示。利用它来让你的用户更容易找到他们需要的信息。

| 保护你的应用程序免受 ReDoS 攻击 |

| --- |

| ![images/aside-icons/warning.png](img/warning.png) | 在正则表达式模式中重用用户提供的文本时要小心。如果你未能正确清理文本，你的应用程序可能会容易受到 ReDoS 攻击。要了解更多信息，请参阅配方 66，为在正则表达式中使用而转义字符串。 |

| 配方 73 | 将纯文本转换为 HTML 就绪的标记 |

### 任务

想象一下，你打算在网页上显示用户输入的文本。Web 编程中一个令人沮丧的方面是 HTML 和纯文本之间缺乏兼容性，尽管它们经常可以互换使用。虽然人们可能在表单的文本区域中以纯文本格式输入信息，但你很可能希望以 HTML 格式显示相同的信息。为了说明这一点，请考虑这个例子，其中用户在论坛页面上输入了一个问题：

```
Hey guys,

I need your help with something urgent. My cat, Mr. Whiskers, has been acting
super weird lately. He won't stop meowing, he keeps knocking down my plants,
and to top it off, he's been stealing my socks.

Do you know of any good cat therapists that you can recommend?

Thanks
```

如果你不包含 `<br>` 或 `<p>` 标签来指示标记中的换行，加载到网页浏览器中时的最终外观将如下所示：

```
Hey guys, I need your help with something urgent. My cat, Mr. Whiskers,
has been acting super weird lately. He won't stop meowing, he keeps knocking
down my plants, and to top it off, he's been stealing my socks. Do you know
of any good cat therapists that you can recommend? Thanks
```

你需要的是一个为段落添加相关 HTML 标签的解决方案。

### 解决方案

在提供的文本中搜索换行符，并将其替换为 HTML 标签：




[part_3/converting_text_to_html/text_to_html_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/part_3/converting_text_to_html/text_to_html_ex1.js)

```javascript
function convertTextToHTML(str) {
    // Replace newline characters with <br>
    str = str.replace(/\r\n|\n/g, "<br>");

    // Replace two consecutive <br> with </p><p>
    str = str.replace(/<br>\s*<br>/g, "</p><p>");

    // Enclose the entire string in <p></p>
    str = `<p>${str}</p>`;
    return str;
}

const str = `Hey guys,

I need your help with something urgent. My cat, Mr. Whiskers, has been acting
super weird lately. He won't stop meowing, he keeps knocking down my plants,
and to top it off, he's been stealing my socks.

Do you know of any good cat therapists that you can recommend?

Thanks`;

convertTextToHTML(str);
// → <p>Hey guys, </p><p>I need your help with something urgent. My cat, Mr.
// Whiskers, has been acting <br>super weird lately. He won't stop meowing,
// he keeps knocking down my plants, <br>and to top it off, he's been
// stealing my socks. </p><p>Do you know of any good cat therapists that you
// can recommend?</p><p>Thanks<br></p>"
```

现在，添加了 HTML 标签后，文本就能在浏览器中正确显示了。

### 讨论

直接复用用户提供的文本而不进行清理是不明智的，因为这会使系统容易受到 XSS 攻击。但是，对于本食谱，我们暂且忽略这个顾虑，并假设输入是安全可用的（如果你想了解如何防范 XSS 攻击，请查看脚注中的链接。^([[36]](#f_0087.xhtml_FOOTNOTE-36))）

我们首先使用正则表达式 `/\r\n|\n/g` 来查找在 Microsoft Windows/DOS (`\r\n`) 或 Unix 及类 Unix 系统 (`\n`) 中使用的换行符。然后将它们替换为 `<br>`。

为了在 HTML 中格式化段落，有必要将它们包裹在 `<p></p>` 标签内。实现这一点的一种方法是识别任何连续两个换行符的实例，并将它们替换为 `</p><p>`（第 7 行）。

最后，我们用 `<p></p>` 标签包裹整个字符串，然后返回结果字符串。在使用此函数将文本转换为 HTML 之前，你可能需要将 `&`、`<`、`>`、`"` 和 `'` 字符替换为 HTML 实体，以防止浏览器解释用户输入的 HTML 标签（参见食谱 8，使用 `replaceAll()` 将 HTML 标记转换为 HTML 实体）。

## 总结

在使用正则表达式时，遇到模式无法按预期工作的情况并不少见。跟踪和修复正则表达式中的错误可以是一个系统化的过程。让我们快速回顾一些策略，以帮助你在模式无法按预期工作时进行故障排除和解决问题：

*   理解正则表达式风格：你在互联网上遇到的正则表达式模式可能是为特定的正则表达式引擎量身定制的。在将其集成到你的代码中之前，确保它适用于 JavaScript 正则表达式风格，或者使用转换工具。

*   分解模式：如果你的模式很复杂，尝试将其分解为更小的部分，并分别测试每个部分。这使你能够隔离有问题的部分并确定问题所在。

*   注意特殊字符和转义：确保特殊字符在需要时被正确转义。特殊字符如点 (`.`)、星号 (`*`)、加号 (`+`)、问号 (`?`)、方括号 (`[]`) 等具有特殊含义，需要用反斜杠转义才能匹配它们的字面值。

*   验证捕获组的位置：使用捕获组时，检查它们是否正确定义并捕获了预期的内容。不正确的分组可能导致意外结果或匹配失败。

*   测试数据：评估你应用正则表达式模式的数据。验证它是否符合你期望的格式和内容。

*   使用正则表达式测试工具：一个好的正则表达式工具允许你实时测试你的正则表达式模式，提供详细的错误信息，突出显示模式中的问题，并为匹配失败提供解释。有关工具选择，请参见附录 3，使用专用工具测试正则表达式。

在决定是使用正则表达式还是替代解决方案时，两个主要因素需要考虑：性能和可维护性。正则表达式可能计算成本很高，尤其是在处理大型输入或复杂模式时。如果性能是你的任务的关键因素，并且正则表达式导致了性能问题，你可能需要考虑替代解决方案，例如字符串操作函数或专门的解析库。

要确定正则表达式是否导致你的应用程序出现性能问题，请测量代码的执行时间。你可以使用内置的计时函数或性能分析工具。比较使用和不使用正则表达式时的执行时间，看看是否有显著差异。

如果你已经确定正则表达式是罪魁祸首，请考虑在寻找替代解决方案之前对其进行优化。寻找简化或重构正则表达式模式的机会。例如，尝试消除不必要的捕获组，并尽可能使用更具体的表达式。

另一个考虑因素是你的代码是否将由其他人维护。正则表达式可能变得复杂且难以理解，特别是对于复杂的模式。因此，选择更明确的解决方案可能更可取。权衡利弊，并根据项目的具体要求选择最合适的解决方案至关重要。

文本处理是现代计算的一个基本方面，在许多应用中扮演着至关重要的角色，例如自然语言处理、机器学习、信息检索和数据分析。在本书中，我们探讨了 JavaScript 中传统和最先进的文本处理方法。

随着技术的不断发展，对有效文本处理技术的需求只会增长。我希望本书为你提供了满足这一需求所需的基础知识和实用技能。

## 能否请你帮个忙？

感谢你花时间阅读本书。能否请你帮个忙？你能否花一分钟时间在 Amazon 或 Goodreads 上为本书写一条简短的评论？你的反馈非常有价值，不仅对我作为作者如此，对潜在读者也是如此。我会阅读所有评论，并非常感谢真诚的反馈。对我来说，我努力的真正回报是知道我对 JavaScript 社区产生了积极影响。

再次感谢，我非常期待阅读你的反馈！

#### 脚注

[[32]](#f_0066.xhtml_FNPTR-32)

[`www.rfc-editor.org/rfc/rfc5322`](https://www.rfc-editor.org/rfc/rfc5322)

[[33]](#f_0066.xhtml_FNPTR-33)

[`en.wikipedia.org/wiki/List_of_Internet_top-level_domains`](https://en.wikipedia.org/wiki/List_of_Internet_top-level_domains)

[[34]](#f_0067.xhtml_FNPTR-34)

[`www.ascii-code.com/`](https://www.ascii-code.com/)

[[35]](#f_0068.xhtml_FNPTR-35)

[`www.ssa.gov/employer/ssnv.htm`](https://www.ssa.gov/employer/ssnv.htm)

[[36]](#f_0085.xhtml_FNPTR-36)

[`www.acunetix.com/websitesecurity/cross-site-scripting/#:~:text=In%20a%20Cross%2Dsite%20Scripting,vulnerable%20to%20Cross%2Dsite%20scripting.`](https://www.acunetix.com/websitesecurity/cross-site-scripting/#:~:text=In%20a%20Cross%2Dsite%20Scripting,vulnerable%20to%20Cross%2Dsite%20scripting.)

版权所有 © 2024, The Pragmatic Bookshelf.




# 附录 1

## 什么是 Unicode？

在本书中，你会在多个章节中遇到“Unicode”这个词。那么，Unicode 到底是什么？

Unicode 是一种字符编码系统，它为文本的编码、处理和显示提供了一致的方式。简单来说，编码系统为字符分配数字，然后这些数字可以被转换为计算机使用的二进制语言。

Unicode 在所有现代操作系统和编程语言中都有实现。它在 JavaScript 语言中扮演着越来越重要的角色。在 Unicode 发明之前，存在数百种不同的字符编码系统，其中大多数在大小和范围上都受到严重限制，并且彼此不兼容。

除了 Unicode 之外，使用最广泛的字符编码系统是 ASCII。美国信息交换标准代码（ASCII）于 1963 年发布，作为电子通信的标准。ASCII 基于七位字节，每个字节代表一个字符，能够编码 128 个字符，包括小写字母 a-z、大写字母 A-Z、数字 0-9 和标点符号。

此外，还为电传打字机保留了 33 个非打印控制信号，其中大部分现已过时。由于 ASCII 是为传输英文字符而设计的美国标准，它无法表示其他语言的字符。随着计算机在世界其他地区变得越来越普及，人们发明了其他编码系统来表示其他语言的字符。

随着时间的推移，支持新语言的需求导致了数百种相互冲突的字符编码方式的产生。这些编码系统不仅不一致，而且不完整：两个编码可能使用不同的代码来编码同一个字符，并且它们只能编码少量的字符。

Unicode 旨在通过统一所有现有的字符编码系统，并用一个支持世界上每种书写系统和语言中每个字符的通用字符编码标准来取代它们，从而解决这个问题。通过提供编码多语言文本的标准，Unicode 为开发全球化软件奠定了基础。

在引入 Unicode 标准之前，大多数程序只支持一小部分编码。由于为较小市场开发特定版本程序的成本和复杂性，它们主要是为较大的市场设计的。此外，在不同程序之间转换文本存在损坏的风险。Unicode 能够轻松地在国际间交换文本数据，这使得程序可以在世界任何地方运行。

为了实现这一点，Unicode 使用更多的位来编码每个字符，从而为编码提供了更多的空间。目前，最新的 Unicode 标准版本 Unicode 15.0 包含了来自许多现代和历史书写系统的 149,186 个字符集合。

除了包含来自世界各地的许多语言的现代和古典形式外，该标准还包含重要的符号集，包括标点符号、数学符号、货币符号、技术符号、表情符号、装饰符号和几何形状。

Unicode 的容量超过一百万个字符，足以编码大多数书写系统表达的文本。但是，字体的容量限制意味着没有一种字体集支持所有 Unicode 字符。因此，即使 Unicode 提供了显示字符的方式，如果它们不属于正在使用的字体，它们仍然无法正确显示。

其背后的原因是，字体只能有 16 位的字形标识符，这对应于 65,536 个字形（请注意，字形与字符不同^([[37]](#f_0088.xhtml_FOOTNOTE-37))）。因此，从技术上讲，用单个字体表示 Unicode 的所有 +149,186 个字符是不可能的。

Unicode 中的字符以三种编码形式表示：

*   8 位形式（`UTF-8`）

*   16 位形式（`UTF-16`）

*   32 位形式（`UTF-32`）

`UTF` 是 Unicode 转换格式的缩写，其后的数字表示用于编码每个字符的位数。Unicode 的 8 位形式是网络上最常见的字符编码。它不仅旨在表示标准 Unicode 字符，还旨在向后兼容 ASCII。ASCII 字符是 Unicode 中的前 128 个码点（`UTF-8`）。

因此，ASCII 文本也被认为是 Unicode 文本。事实上，Unicode 是当今所有常用字符的超集，因为它包含了来自各种国际标准的字符，以及重要的行业字符集。`UTF-16` 使用一个或两个 16 位整数来表示字符。大多数主要语言中的字符都可以用一个 16 位代码单元表示。

这些字符被称为基本多语言平面（BMP），编码在前 65,536 个码点中，每个字符需要 2 个字节。任何超出 BMP 的字符都称为补充字符，无法仅用 16 位表示。补充字符需要一对 16 位代理代码单元，并编码为 4 个字节。Unicode 为 `UTF-16` 形式分配了 2,048 个码点作为代理码点。

对于 `UTF-8`，ASCII 字符使用 1 个字节表示，BMP 中的其余字符使用 3 个字节，补充字符使用 4 个字节。`UTF-32` 是一种固定宽度编码，所有字符都使用 4 个字节——这与 `UTF-8` 和 `UTF-16` 不同，后者使用可变数量的代码值来表示每个码点。

Unicode 码点通常以十六进制表示法表示，并以 `U+` 为前缀。`U+0000` 和 `U+FFFF` 之间的范围表示 BMP 中的码点。对于补充字符，使用五位或六位十六进制数字表示码点，范围在 `U+10000` 和 `U+10FFFF` 之间。

你在计算机上看到的字符实际上是由一系列 1 和 0 组成的二进制数据。字符编码将这些二进制数据解释为真实的字符。为了实现这一点，编码将每个字符与一个数字（称为码点）相关联。例如，字符“F”被分配的码点是 `U+0046`。

被分配到特定码点的字符称为编码字符。在 JavaScript 中，你可以通过在码点前加上 `\u` 来直接使用字符的码点，如下例所示：

```javascript
console.log("\u0046"); // → F
```

字符编码有两个组成部分：编码器和解码器。当你输入文本时，编码器将字符转换为表示这些字符的数字值（字节）序列。为了显示字符，解码器将字节序列转换回字符。

自 ES2015 起，你可以将大多数 Unicode 字符用作标识符。例如：

[appendix/unicode/unicode_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/unicode/unicode_ex1.js)

```javascript
// 一个波斯语标识符
let سلام = "hi";
console.log(سلام); // → hi

// 一个日语标识符
let こんにちは = "Hello";
console.log(こんにちは); // → Hello
```

Unicode 的目标是让世界上的每个人都能在计算机上使用他们的语言。因此，难怪 Unicode 是世界上使用最广泛的字符集编码。

如果你想了解更多关于 Unicode 的信息，请访问 unicode.org。^([[38]](#f_0088.xhtml_FOOTNOTE-38))

#### 脚注

[[37]](#f_0088.xhtml_FNPTR-37)

[`help.fontlab.com/fontlab/7/manual/About-Glyphs/`](https://help.fontlab.com/fontlab/7/manual/About-Glyphs/)

[[38]](#f_0088.xhtml_FNPTR-38)

[`home.unicode.org/`](https://home.unicode.org/)

版权所有 © 2024, The Pragmatic Bookshelf.

# 附录 2

## 在 JavaScript 中实现正则表达式



在 JavaScript 中实现正则表达式有多种方式。本书中，我们主要使用了 `test()`、`match()` 和 `replace()` 方法。但 JavaScript 还提供了 `exec()`、`search()`、`matchAll()`、`replaceAll()` 和 `split()` 等方法，你也应该了解。

虽然其中一些方法属于 `RegExp` 对象，但另一些是 `String` 对象的属性。了解这些工具之间的区别以及何时使用每种方法，能让你编写出更简洁、更高效的程序。

## `test()`

`test()` 方法返回一个布尔值，指示给定字符串中是否存在匹配的模式。例如，以下模式检查字符串是否包含子串 "day"：

[appendix/methods/methods_ex8.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex8.js)

```javascript
const str = "12 days";
const re = /day/;
console.log(re.test(str)); // → true
```

一些正则表达式方法，如 `test()` 和 `exec()`，使用 `lastIndex` 的值作为开始搜索字符串的起始位置。如果匹配成功，`test()` 返回 `true` 并更新正则表达式对象的 `lastIndex` 属性。以下是一个示例：

[appendix/methods/methods_ex9.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex9.js)

```javascript
const str = "10, 20, 30";
const re = /\d\d/g; // Match two consecutive digits
console.log(re.test(str)); // → true
console.log(re.lastIndex); // → 2
console.log(re.test(str)); // → true
console.log(re.lastIndex); // → 6
// lastIndex is writable
// so you can set it manually
re.lastIndex = 11;
console.log(re.test(str)); // → false
console.log(re.lastIndex); // → 0
```

注意第 13 行，当 `test()` 在索引 11 处找不到匹配时，它返回 `false`。发生这种情况时，该方法会将 `lastIndex` 重置为 0。请记住，必须设置全局标志（`g`）才能实现此功能。

## `exec()`

`exec()` 方法在字符串上执行搜索。如果找到匹配项，它返回一个包含搜索结果的数组。如果没有找到，则返回 `null`。以下是一个示例：

[appendix/methods/methods_ex1.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex1.js)

```javascript
const str = "About 100ft";
const re = /(\d+)ft/;
console.log(re.exec(str));
// → ["100ft", "100", index: 6, input: "About 100ft", groups: undefined]
```

结果数组将匹配的字符串作为第一项。如果匹配中有任何捕获组，它们将从索引 1 开始列出。该数组还带有三个属性：

*   `index` 提供匹配的索引

*   `input` 获取原始字符串

*   `groups` 列出命名捕获组（如果有的话）

如果使用全局标志，`exec()` 将使用 `lastIndex` 的值作为开始搜索字符串的起始位置。每次调用 `exec()` 时，`lastIndex` 属性都会更改为匹配项最后一个字符之后的位置。让我们看一个示例：

[appendix/methods/methods_ex2.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex2.js)

```javascript
const str = "8, 9, 10, 11";
const re = /\d\d/g;
console.log(re.lastIndex);
// → 0
console.log(re.exec(str));
// → ["10", index: 6, input: "8, 9, 10, 11", groups: undefined]
console.log(re.lastIndex);
// → 8
console.log(re.exec(str));
// → ["11", index: 10, input: "8, 9, 10, 11", groups: undefined]
console.log(re.lastIndex);
// → 12
console.log(re.exec(str));
// → null
console.log(re.lastIndex);
// → 0
```

在这段代码中，我们多次调用 `exec()` 以在同一字符串中查找连续的匹配项。当该方法找不到更多匹配项时，它返回 `null` 并将 `lastIndex` 的值重置为 0。

我们也可以手动修改 `lastIndex` 的值来改变 `exec()` 的起始位置。例如，假设我们有一个如下所示的编号列表：

```
1. 123
2. 4355
3. 764989
```

我们想编写一个正则表达式来检索每个项目的值。通过 `lastIndex`，我们可以在所需数据所在的位置执行搜索，从而大大简化正则表达式模式：

[appendix/methods/methods_ex3.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex3.js)

```javascript
const str =
`1. 123
2. 4355
3. 764989`;
const re = /\d+/g;
// Split the string into lines
const arr = str.split("\n");
// Loop over the lines and apply regex
arr.forEach(line => {
  re.lastIndex = 2;
  console.log(re.exec(line)[0]);
});
// → 123
// → 4355
// → 764989
```

> **两个独立的家族**
> `test()` 和 `exec()` 是 `RegExp` 对象的属性，因此你应该将它们作为正则表达式的方法来调用。相反，`match()`、`matchAll()`、`replace()`、`replaceAll()`、`split()` 和 `search()` 是 `String` 对象的属性，你应该在字符串上调用它们。

## `match()`

`match()` 方法返回一个类似于 `exec()` 的数组。你可能已经注意到这两个方法之间的相似之处。考虑这个示例：

[appendix/methods/methods_ex4.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex4.js)

```javascript
const str = "About 100ft";
const re = /(\d+)ft/;
console.log(str.match(re));
// → ["100ft", "100", index: 6, input: "About 100ft", groups: undefined]
console.log(re.exec(str));
// → ["100ft", "100", index: 6, input: "About 100ft", groups: undefined]
```

`exec()` 和 `match()` 返回相同的结果。只有当你设置全局标志（`g`）时，输出才会有所不同：

[appendix/methods/methods_ex5.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex5.js)

```javascript
const str = "9ft, 10ft, 11ft";
const re = /(\d\d)ft/g;
console.log(str.match(re));
// → ["10ft", "11ft"]
console.log(re.exec(str));
// → ["10ft", "10", index: 5, input: "9ft, 10ft, 11ft", groups: undefined]
```

使用全局标志时，`match()` 返回一个仅包含匹配子串的数组，不会包含捕获组、索引和其他属性。

请记住，默认情况下，`match()` 会忽略你为 `lastIndex` 设置的值。要能够指定搜索的起始位置，你必须使用粘性标志（参见配方 44，使用 `y` 标志从特定索引开始搜索）。

## `matchAll()`

`matchAll()` 方法与 `match()` 类似，不同之处在于当你设置全局标志（`g`）时，该方法会提供有关匹配项的附加信息，例如捕获组和索引位置：

[appendix/methods/methods_ex6.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex6.js)

```javascript
const str = "9ft, 10ft, 11ft";
const re = /(\d\d)ft/g;
console.log(str.match(re));
// → ["10ft", "11ft"]
console.log(...str.matchAll(re));
```



## matchAll()

与其他在本附录中介绍的方法相比，`matchAll()` 是 ECMAScript 中相对较新的补充。Edge 79（发布于 2020-01-15）是最后一个实现 `matchAll()` 的浏览器。[[39]](#f_0098.xhtml_FOOTNOTE-39) 如果你需要支持旧版浏览器，可以使用 polyfill。[[40]](#f_0098.xhtml_FOOTNOTE-40) 以前，开发者不得不在循环中调用 `exec()` 来获得类似的结果，这效率不高。以下是一个示例，以防你在互联网上遇到它：

[appendix/methods/methods_ex7.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex7.js)

```javascript
const str = "9ft, 10ft, 11ft";
const re = /(\d\d)ft/g;

let matches;

while ((matches = re.exec(str)) !== null) {
  console.log(matches);
}

// Logs:
// → ["10ft", "10", index: 5, input: "9ft, 10ft, 11ft", groups: undefined]
// → ["11ft", "11", index: 11, input: "9ft, 10ft, 11ft", groups: undefined]
```

## search()

`search()` 方法在字符串上执行搜索，并返回一个整数，表示第一个匹配项的索引。如果未找到匹配项，则返回值为 -1：

[appendix/methods/methods_ex10.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex10.js)

```javascript
const str = "Eat well, stay fit, die anyway.";

// Using a string as the pattern
console.log(str.search("fit")); // → 15

// Using a regular expression as the pattern
console.log(str.search(/fit/)); // → 15
```

与 `exec()` 或 `test()` 不同，`search()` 方法不支持全局标志，并且忽略 `lastIndex` 属性。这意味着它总是从字符串的开头执行搜索，并返回第一个匹配项的索引。

## replace()

`replace()` 方法用给定的字符串替换匹配项。模式可以是字符串或正则表达式：

[appendix/methods/methods_ex11.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex11.js)

```javascript
const str = "fish and chips";

// Using a string as the argument
console.log(str.replace("and", "&")); // → fish & chips

// Using a regex as the argument
console.log(str.replace(/and/, "&")); // → fish & chips
```

如果设置了全局标志，该方法会替换字符串中找到的每一个匹配项：

[appendix/methods/methods_ex12.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex12.js)

```javascript
const str = "$5, $10, $20";
const re = /\$/g;

console.log(str.replace(re, "€")); // → €5, €10, €20
```

## replaceAll()

当设置了全局标志时，`replaceAll()` 方法的输出结果与 `replace()` 相同。比较一下：

[appendix/methods/methods_ex13.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex13.js)

```javascript
const str = "$5, $10, $20";
const re = /\$/g;

console.log(str.replace(re, "€")); // → €5, €10, €20
console.log(str.replaceAll(re, "€")); // → €5, €10, €20
```

因此，调用 `replaceAll()` 似乎并不比调用 `replace()` 带来太多好处。这两个方法的主要区别在于，当模式是字符串（而不是正则表达式）时，`replaceAll()` 如何处理替换：

[appendix/methods/methods_ex14.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex14.js)

```javascript
const str = "$5, $10, $20";
const searchStr = "$";

console.log(str.replace(searchStr, "€")); // → €5, $10, $20
console.log(str.replaceAll(searchStr, "€")); // → €5, €10, €20
```

`replaceAll()` 会替换子字符串的所有实例，而 `replace()` 在替换第一个子字符串后就会停止搜索。请记住，`replaceAll()` 总是期望正则表达式模式中存在全局标志；否则，它会抛出错误：

[appendix/methods/methods_ex15.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex15.js)

```javascript
const str = "$5, $10, $20";
const re = /\$/;

str.replaceAll(re, "€");
// → TypeError: String.prototype.replaceAll called with a non-global RegExp
// argument
```

> **特殊替换模式**
>
> `replace()` 和 `replaceAll()` 的第二个参数支持一组特殊模式，允许你引用匹配子字符串的不同部分。参见配方 34，使用特殊替换模式。

## split()

`split()` 方法将字符串分割成子字符串，并将它们作为数组返回。第一个参数（可以是字符串或正则表达式）指定分割应发生的位置。第二个参数限制数组中返回的元素数量。以下是一个示例：

[appendix/methods/methods_ex16.js](http://media.pragprog.com/titles/fkjavascript/code/appendix/methods/methods_ex16.js)

```javascript
const str = "a b c";

console.log(str.split(" ")); // → ["a", "b", "c"]
console.log(str.split(/\s/, 2)); // → ["a", "b"]
```

> **索引**
>
> 如果你在正则表达式中设置 `d` 标志，你将能够在 `exec()`、`match()` 和 `matchAll()` 的结果中访问 `indices` 属性。有关索引的更多信息，请参见配方 40，使用 d 标志为匹配项生成索引。

## 结论

总之，使用……

*   当你想检查字符串中是否存在某个模式时，使用 `test()`
*   当你想获取匹配项的索引时，使用 `search()`
*   当你想获取关于匹配项的所有信息时，使用 `match()` 或 `exec()`
*   当你想使用 `lastIndex` 作为开始搜索的起始位置时，使用 `exec()`
*   当你想获取所有匹配项但不关心其他属性时，使用带有全局标志的 `match()`
*   当你想获取所有匹配项的所有信息时，使用 `matchAll()`
*   当你想替换字符串/正则表达式模式的一个或所有实例时，使用 `replace()`
*   当你想替换字符串/正则表达式模式的所有实例时，使用 `replaceAll()`
*   当你想将字符串分割成子字符串数组时，使用 `split()`

#### 脚注

[[39]](#f_0093.xhtml_FNPTR-39) [`caniuse.com/mdn-javascript_builtins_string_matchall`](https://caniuse.com/mdn-javascript_builtins_string_matchall)

[[40]](#f_0093.xhtml_FNPTR-40) [`www.npmjs.com/package/string.prototype.matchall`](https://www.npmjs.com/package/string.prototype.matchall)

版权所有 © 2024, The Pragmatic Bookshelf.

# 附录 3

## 使用专用工具测试正则表达式

即使对于经验丰富的开发者来说，解读复杂的正则表达式模式也可能很困难。因此，出现了许多正则表达式工具（免费和商业的），它们具有不同的功能集，使构建正则表达式模式变得更容易。

虽然在编程环境中试验正则表达式是完全可行的，但你会错过一些有用的辅助工具，例如语法检查、调试和其他反馈。



一个优秀的工具能提供一个界面来测试模式在样本字符串上的匹配效果，它能帮助你更轻松地理解其他开发者编写的复杂正则表达式，并允许你在不同的正则表达式“方言”之间进行转换。

在构建复杂的正则表达式时，使用下面描述的这类专用工具将使你的代码更不容易出错。

## RegexPal

`RegexPal` 是一个简单的、基于网页的正则表达式测试工具，完全用 JavaScript 编写。

![images/src/regex_tools/regexpal.png](img/regexpal.png)

要使用 `RegexPal` 测试正则表达式，请在浏览器中打开 `regexpal.com`，并在顶部的框中输入模式。在底部的框中，输入你想要匹配的目标文本。

你会看到 `RegexPal` 会自动高亮显示与你的正则表达式匹配的文本部分。该程序还会指出模式中的任何语法错误。`RegexPal` 的一个很棒的功能是，它能在你输入时提供信息，无需点击按钮即可看到结果，使用起来非常方便。

[`regexpal.com`](https://regexpal.com)

## RegExr

`RegExr` 是一个功能丰富的工具，用于构建正则表达式，并在你输入时提供实时更新。

![images/src/regex_tools/regexr.png](img/regexr.png)

`RegExr` 的“解释”工具会为你提供正则表达式的详细分解。你可以将鼠标悬停在正则表达式标记上，查看每个标记的功能描述。`RegExr` 的一个有趣功能是能够将正则表达式保存为短链接，让你可以轻松地与他人分享模式。

其他功能包括语法高亮、上下文帮助、速查表、参考文档、可搜索的社区模式等。`RegExr` 支持 JavaScript 和 PHP/PCRE 方言。

[`regexr.com`](https://regexr.com)

## Regex101

`Regex101` 是一个流行的、基于网页的正则表达式测试工具，支持多种方言，包括 JavaScript、Python、PCRE、Java、.NET(C#) 和 Golang。

![images/src/regex_tools/regex101.png](img/regex101.png)

`Regex101` 提供了一个带有实时解释的调试器，可以显示引擎执行的每一步。它可以检测错误、高亮语法、显示捕获组、允许替换，并提供每个标记的详细解释。

与 `RegExr` 类似，`Regex101` 也能够将正则表达式永久保存为短链接，并与他人分享你的模式。

[`regex101.com`](https://regex101.com)

## RegexBuddy

`RegexBuddy` 是一个强大的 Windows 操作系统工具，提供了一个用于创建、测试和调试正则表达式的界面。

![images/src/regex_tools/regex_buddy.png](img/regex_buddy.png)

`RegexBuddy` 提供正则表达式分析功能，可以快速理解一个模式，并在你编辑时自动高亮语法。`RegexBuddy` 的一个实用功能是能够比较多个方言之间的正则表达式，以确保它在不同平台和编程语言中都能按预期工作。

它还包含一个用于在不同方言之间转换正则表达式的工具。此外，`RegexBuddy` 附带了一个模式库，可以快速解决各种文本匹配问题。例如，有现成的模式用于匹配日期、域名、不同国家的身份证号等。

`RegexBuddy` 支持所有流行的正则表达式方言，包括 JavaScript。

[`www.regexbuddy.com`](https://www.regexbuddy.com)

## Regex Vis

`Regex Vis` 是一个图表应用程序，可以让你创建正则表达式结构的简洁可视化表示：

![images/regex-vis.png](img/regex-vis.png)

铁路图可以帮助理解复杂的正则表达式模式。在提供的框中输入你的模式，应用程序将立即生成相应的图表。例如，如果你输入来自配方 30 的正则表达式 `/\bAug(ust)?\s\d{1,2}(st|nd|rd|th)?\b/`，`Regex Vis` 将创建以下图表：

![images/capturing_group_diagram.png](img/capturing_group_diagram.png)

[`regex-vis.com/`](https://regex-vis.com/)

版权所有 © 2024, The Pragmatic Bookshelf.

# 附录 4

正则表达式速查表

正则表达式可能很复杂且难以记忆。这就是速查表派上用场的地方。这份快速参考指南总结了 JavaScript 中的正则表达式语法及其含义，让你可以轻松找到并使用适合你需求的模式。

## 字符类

| 语法 | 描述 |
| --- | --- |
| `.` | 匹配除换行符以外的任何字符。 |
| `\w` | 匹配任何单词字符（字母、数字或下划线）。 |
| `\W` | 匹配任何非单词字符。 |
| `\d` | 匹配任何数字字符。 |
| `\D` | 匹配任何非数字字符。 |
| `\s` | 匹配任何空白字符。 |
| `\S` | 匹配任何非空白字符。 |
| `[abc]` | 匹配方括号内的任何字符。 |
| `[^abc]` | 匹配不在方括号内的任何字符。 |
| `[a-z]` | 匹配 a 到 z 之间的任何字符（包括 a 和 z）。 |

## 量词

| 语法 | 描述 |
| --- | --- |
| `x*` | 匹配零个或多个前面的字符。 |
| `x+` | 匹配一个或多个前面的字符。 |
| `x?` | 匹配零个或一个前面的字符。 |
| `x{n}` | 恰好匹配 n 个前面的字符。 |
| `x{n,}` | 匹配至少 n 个前面的字符。 |
| `x{n,m}` | 匹配 n 到 m 个前面的字符（包括 n 和 m）。 |
| `x*? x+? x?? x{n}? x{n,}? x{n,m}?` | 惰性量词：匹配字符串中满足给定模式的最短可能字符序列。 |

## 边界断言

| 语法 | 描述 |
| --- | --- |
| `^` | 匹配字符串的开头。 |
| `$` | 匹配字符串的结尾。 |
| `\b` | 匹配单词边界。 |
| `\B` | 匹配非单词边界。 |

## 环视断言

| 语法 | 环视类型 | 描述 |
| --- | --- | --- |
| `x(?=y)` | 正向先行断言 | 仅当 "x" 后面跟着 "y" 时匹配 "x"。 |
| `x(?!y)` | 负向先行断言 | 仅当 "x" 后面不跟着 "y" 时匹配 "x"。 |
| `(?<=y)x` | 正向后行断言 | 仅当 "x" 前面是 "y" 时匹配 "x"。 |
| `(?<!y)x` | 负向后行断言 | 仅当 "x" 前面不是 "y" 时匹配 "x"。 |

## 分组和反向引用

| 语法 | 分组类型 | 描述 |
| --- | --- | --- |
| `(x)` | 捕获组 | 捕获匹配的子字符串并为其分配一个组号。 |
| `(?<Name>x)` | 命名捕获组 | 按名称捕获匹配的子字符串并为其分配一个组号。 |
| `(?:x)` | 非捕获组 | 匹配 "x" 但不将其捕获为组。 |
| `\n` | 反向引用 | 匹配与第 n 个捕获组相同的文本。 |
| `k<Name>` | 对命名捕获组的反向引用 | 匹配与第 n 个命名捕获组相同的文本。 |

## 标志

| 语法 | 标志类型 | 描述 |
| --- | --- | --- |
| `g` | global | 查找所有匹配项，而不仅仅是第一个。 |
| `i` | ignoreCase | 匹配大写和小写字符。 |
| `s` | dotAll | 允许点 (`.`) 匹配换行符。 |
| `u` | unicode | 启用各种 Unicode 功能。 |
| `y` | sticky | 仅在目标字符串的当前位置匹配。 |
| `d` | hasIndices | 使匹配结果包含子字符串的起始和结束索引。 |
| `m` | multiline | 匹配字符串中每一行的开头或结尾，而不仅仅是字符串本身的开头或结尾。 |

## Unicode 属性转义

| 语法 | 类型 | 描述 |
| --- | --- | --- |
| `\p{UnicodePropertyValue}` | 正向 Unicode 属性转义 | 根据字符的 Unicode 属性进行匹配。 |
| `\P{UnicodePropertyValue}` | 负向 Unicode 属性转义 | 匹配任何不具有指定 Unicode 属性值的字符。 |

版权所有 © 2024, The Pragmatic Bookshelf.



我们希望您喜欢这本书，并且已经开始思考接下来想学习什么。为了让您更容易做出决定，我们为您准备了这份礼物。

请立即访问 [`pragprog.com`](https://pragprog.com)，并使用优惠券代码 `BUYANOTHER2024`，在您购买下一本电子书时享受 30% 的折扣。此优惠在禁止或限制地区无效。此优惠不适用于《The Pragmatic Programmer》电子书的任何版本。

如果您希望与世界分享您的专业知识，何不向我们提出一个写作创意？毕竟，我们许多优秀的作者最初都是像您一样的读者。凭借高达 50% 的版税、世界级的编辑服务以及值得信赖的品牌，您没有任何损失。请访问 [`pragprog.com/become-an-author/`](https://pragprog.com/become-an-author/) 了解更多信息并开始行动。

我们感谢您一如既往的支持，并期待很快再次收到您的来信！

The Pragmatic Bookshelf

![images/Coupon.png](img/Coupon.png)

## 您可能感兴趣的图书…

*选择封面了解更多信息*

### Python 数据结构与算法通俗指南，第 1 卷

![](http://pragmaticprogrammer.com/titles/jwpython)

如果您认为数据结构和算法只是理论，那么您就错过了它们能为您的 Python 代码带来的好处。学习使用大 O 表示法，让您的代码运行速度提升数个数量级。从哈希表、树和图等数据结构中选择，以指数级提高代码效率。本书语言简洁、图表清晰，无论您的背景如何，都能轻松理解这个复杂主题。每章都包含实践练习，为您提供掌握数据结构和算法以应用于日常工作所需的实操知识。

Jay Wengrow

(502 页) ISBN: 9798888650356 $57.95

### Ruby 文本处理

![](http://pragmaticprogrammer.com/titles/rmtpruby)

无论您想对文本做什么，Ruby 都能胜任。无论来源是网页、数据库还是文件内容，学习如何获取文本并将其导入您的程序。探索处理文本的技术，然后输出转换或提取后的文本。将最复杂的基于文本的任务化繁为简，学习如何掌握正则表达式、从网页抓取信息、开发可复用的实用程序以在管道中处理文本等等。

Rob Miller

(272 页) ISBN: 9781680500707 $36

### 从零开始设计数据治理

![](http://pragmaticprogrammer.com/titles/lmmlops)

企业拥有的数据比以往任何时候都多，但如果您不知道如何使用它们，这些数据就毫无价值。数据治理管理着将数据项目部署到生产环境所需人员、流程和策略。但做好这件事绝非易事：只有不到四分之一的企业领导者表示他们的组织是数据驱动的。在《从零开始设计数据治理》中，您将构建一个跨职能战略，为数据驱动项目创建路线图和管理机制，将数据治理嵌入您的工程实践，并建立流程以在部署后监控数据。

Lauren Maffeo

(100 页) ISBN: 9781680509809 $29.95

### 从对象到函数

![](http://pragmaticprogrammer.com/titles/uboop)

使用函数式编程和 Kotlin 更快、更省力地构建应用程序。通过构建一个完整的应用程序来学习，从收集需求到遵循函数式编程原则交付微服务架构。学习如何以函数式方式实现 CQRS 和事件溯源，以便更好地将领域映射到代码，并在整个应用程序生命周期中保持较低的变更成本。如果您对函数式编程感到好奇，或者正在努力将其付诸实践，本指南将帮助您通过组合小函数而非创建臃肿对象来提高生产力。

Uberto Barbini

(468 页) ISBN: 9781680508451 $47.95

* * *
