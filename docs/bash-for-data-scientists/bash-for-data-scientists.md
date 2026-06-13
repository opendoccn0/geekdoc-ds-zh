

# 面向数据科学家的BASH

Oswald Campesato

# 许可证、免责声明和有限保证

购买或使用本书及其配套文件（即“作品”），即表示您同意本许可证授予使用其中所含内容的许可，但并不赋予您对书中任何文本内容的所有权，也不赋予您对其中包含的任何信息、文件或产品的所有权。*未经出版商书面同意，本许可证不允许将作品上传到互联网或任何类型的网络上。* 对其中包含的任何文本、代码、模拟、图像等的复制或传播，均受限于并须遵守相应产品的许可条款，必须从出版商或内容所有者等处获得许可，才能以任何媒体形式复制或网络传输作品中包含的任何部分文本材料。

MERCURY LEARNING AND INFORMATION（“MLI”或“出版商”）以及任何参与作品创作、写作、制作、配套算法、代码或计算机程序（“软件”）以及任何配套网站或软件的人员，均无法且不保证使用作品内容可能获得的性能或结果。作者、开发者和出版商已尽最大努力确保本软件包中包含的文本材料和/或程序的准确性和功能性；但是，我们不对这些内容或程序的性能做出任何明示或暗示的保证。作品按“原样”出售，不附带任何保证（制造本书所用材料存在缺陷或工艺问题的情况除外）。

作者、开发者、任何配套内容的出版商以及任何参与本作品的编写、制作和制造的人员，均不对因使用（或无法使用）本出版物中包含的算法、源代码、计算机程序或文本材料而引起的任何类型的损害承担责任。这包括但不限于因使用本作品而产生的收入或利润损失，或其他附带的、物理的或后果性的损害。

对于任何类型的索赔，唯一的补救措施明确限于更换书籍，且仅由出版商自行决定。“暗示保证”和某些“免责条款”因州而异，可能不适用于本产品的购买者。

*配套文件也可从出版商处下载，邮箱：info@merclearning.com。*

# 面向数据科学家的BASH

Oswald Campesato

MERCURY LEARNING AND INFORMATION
弗吉尼亚州杜勒斯
马萨诸塞州波士顿
新德里

版权所有 ©2023 MERCURY LEARNING AND INFORMATION LLC。保留所有权利。

未经出版商事先书面许可，不得以任何方式复制本出版物、其部分内容或任何配套软件，不得将其存储在任何类型的检索系统中，也不得以任何方式、媒体、电子显示或机械显示进行传输，包括但不限于影印、录音、互联网发布或扫描。

出版商：David Pallai
MERCURY LEARNING AND INFORMATION
22841 Quicksilver Drive
Dulles, VA 20166
info@merclearning.com
www.merclearning.com
1-800-232-0223

O. Campesato. *面向数据科学家的Bash*。
ISBN: 978-1-68392-973-4

出版商承认并尊重公司、制造商和开发者使用的所有标识，以此作为区分其产品的方式。本书中提及的所有品牌名称和产品名称均为其各自公司的商标或服务标志。任何遗漏或误用（任何形式的）服务标志或商标等，均非意图侵犯他人财产。

美国国会图书馆控制号：2022948076

222324321 印刷于美国无酸纸上。

我们的书名可供机构、公司等采用、许可或批量购买。如需更多信息，请联系客户服务部，电话：800-232-0223（免费）。

我们所有的书名均可在 *academiccourseware.com* 及其他数字供应商处以数字格式获取。*本标题的配套文件可通过写信至出版商获取，邮箱：info@merclearning.com*。MERCURY LEARNING AND INFORMATION 对购买者的唯一义务是更换书籍，基于材料缺陷或工艺问题，而非基于产品的操作或功能。

我谨将本书献给我的父母——
愿此书为他们的生活带来欢乐与幸福。

# 目录

前言

xv

## 第1章：简介

1

- 什么是Unix？
  - 可用的Shell类型
- 什么是Bash？
  - 获取Bash命令帮助
  - 在目录间导航
  - history命令
- 使用ls命令列出文件名
- 显示文件内容
  - `cat`命令
  - head和tail命令
  - 管道符号
  - fold命令
- 文件所有权：所有者、组和其他用户
- 隐藏文件
- 处理有问题的文件名
- 使用环境变量
  - env命令
  - 有用的环境变量
  - 设置PATH环境变量
  - 指定别名和环境变量
- 查找可执行文件
- printf命令和echo命令
- cut命令
- echo命令和空白字符
- 命令替换（“反引号”）
- 管道符号和多个命令
- 使用分号分隔命令
- paste命令
  - 使用paste命令插入空行
  - paste命令的简单用例
  - cut和paste命令的简单用例
- 使用元字符
- 使用字符类
- 那zsh呢？
  - 在bash和zsh之间切换
  - 配置zsh
- 总结

## 第2章：文件和目录

- 创建、复制、删除和移动文件
  - 创建文件
  - 复制文件
  - 使用命令替换复制文件
  - 删除文件
  - 移动文件
- basename、dirname和file命令
- wc命令
- more命令和less命令
- head命令
- tail命令
- 文件比较命令
- 文件名的组成部分
- 使用文件权限
  - chmod命令
  - chown命令
  - chgrp命令
  - umask和ulimit命令
- 使用目录
  - 绝对目录和相对目录
  - 绝对路径名和相对路径名
  - 创建目录
  - 删除目录
  - 更改目录
  - 重命名目录
- 使用引号字符
- 流和重定向命令
- 元字符和字符类
  - 数字和字符
  - 使用“^”、“\”和“!”
- 文件名和元字符
- 总结

## 第3章：常用命令

- join命令
- fold命令
- split命令
- sort命令
- uniq命令
- 如何比较文件
- od命令
- tr命令
- 一个简单用例
- find命令
- tee命令
- 文件压缩命令
  - tar命令
  - cpio命令
  - gzip和gunzip命令
  - bunzip2命令
  - zip命令
- 用于zip文件和bz文件的命令
- 内部字段分隔符（IFS）
- 从数据集中的一系列列获取数据
- 处理数据集中不均匀的行
- alias命令
- 总结

## 第4章：条件逻辑和循环

- 算术运算和运算符
- 使用数组
- 数组和文本文件
- 使用变量
  - 为变量赋值
- 使用字符串和数字的运算符
- 用于用户输入的read命令
- 用于变量、文件和目录的test命令
  - 关系运算符
  - 布尔运算符
  - 字符串运算符
  - 文件测试运算符
- 使用if/else语句的条件逻辑
- case/esac语句
- 算术运算符和比较
- 在Shell脚本中使用字符串
  - 使用字符串
- 使用循环
  - 使用for循环

## 第五章：使用 grep 和 sed 处理数据集

- 什么是 grep 命令？
- 元字符与 grep 命令
- 使用 grep 命令转义元字符
- grep 命令的实用选项
  - 字符类与 grep 命令
- 在 grep 中使用 –c 选项
- 匹配行范围
- 在 grep 命令中使用反向引用
- 查找数据集中的空行
- 使用键搜索数据集
- 反斜杠字符与 grep 命令
- grep 命令中的多重匹配
- grep 命令与 xargs 命令
  - 在 zip 文件中搜索字符串
- 检查唯一键值
  - 重定向错误消息
- egrep 命令和 fgrep 命令
  - 使用 egrep 在数据集中显示“纯”单词
  - fgrep 命令
- 删除缺失值的行
- 一个简单用例
- 什么是 sed 命令？
  - sed 执行周期
- 使用 sed 匹配字符串模式
- 使用 sed 替换字符串模式
  - 替换字符串或文件中的元音字母
  - 从字符串中删除多个数字和字母
- 使用 sed 进行搜索和替换
- 具有多个分隔符的数据集
- sed 中的实用开关
- 处理数据集
  - 打印行
  - 字符类与 sed
  - 移除控制字符
- 统计数据集中的单词数
- sed 中的反向引用
- 单行 sed 命令
- 使用 sed 命令填充缺失值
- 一个包含 1,000,000 行的数据集
- 数值比较
- 统计相邻数字
- 平均支持率
- 总结

## 第六章：使用 awk 处理数据集

- awk 命令
- 控制 awk 的内置变量
- awk 命令是如何工作的？
- 使用 printf 命令对齐文本
- 条件逻辑和控制语句
- while 语句
- awk 中的 for 循环
- 带 break 语句的 for 循环
- next 和 continue 语句
- 删除数据集中的交替行
- 合并数据集中的行
- 将文件内容打印为单行
- 合并文本文件中的行组
- 合并文本文件中的交替行
- 使用元字符和字符集进行匹配
- 使用条件逻辑打印行
- 使用 awk 拆分文件名
- 使用后缀算术运算符
- awk 中的数值函数
- 单行 awk 命令
- 实用的简短 awk 脚本
- 在 awk 中打印文本字符串中的单词
- 统计特定行中字符串的出现次数
- 在固定列数中打印字符串
- 在固定列数中打印数据集
- 对齐数据集中的列
- 对齐数据集中的列和多行
- 显示文本文件中的列子集
- 数据集中列对齐行的子集
- 统计数据集中的单词频率
- 仅在数据集中显示“纯”单词
- 删除缺失值的行
- 在 awk 中处理多行记录
- 一个简单用例
- 另一个用例
- 一个包含 1,000,000 行的数据集
- 数值比较
- 统计相邻数字
- 平均支持率
- 总结

## 第七章：处理数据集（Pandas）

- 本章的先决条件
- 分析缺失数据
- 缺失数据的原因
- Pandas、CSV 文件和缺失数据
- 单列 CSV 文件
- 两列 CSV 文件
- 缺失数据和插补
- 统计缺失数据值
- 删除冗余列
- 移除重复行
- 显示重复行
- 数据值的一致性
- 过多的缺失数据值
- 分类数据
- 数据不一致性
- 均值插补
- 随机值插补
- 多重插补
- 匹配和热卡插补
- 零值是有效还是无效？
- 偏斜数据集
- 具有多行记录的 CSV 文件
- 泰坦尼克号 CSV 文件的列子集和行子范围
- 数据规范化
- 为数据分配类别
- 其他数据清洗任务
- DeepChecks 和数据验证
- 处理分类数据
- 处理不一致的分类数据
- 将分类数据映射为数值
- 将分类数据映射为独热编码值
- 处理货币
- 处理日期
- 查找缺失日期
- 查找唯一日期
- 切换日期格式
- 处理不平衡数据集
- 数据采样技术
- 移除噪声数据
- 成本敏感学习
- 检测不平衡数据
- 重新平衡数据集
- 在数据分割中指定分层
- 什么是 SMOTE？
- 数据整理
- 数据转换：这是什么意思？
- 一个包含 1,000,000 行的数据集
- 数据集详情
- 数值比较
- 统计相邻数字
- 将 CSV 数据保存为 XML、JSON 和 HTML 文件
- 总结

## 第八章：NoSQL、SQLite 和 Python

- 非关系型数据库系统
- 非关系型数据库的优势
- 什么是 NoSQL？
- 什么是 NewSQL？
- 关系型数据库管理系统与 NoSQL：该使用哪个？
- 适合 NoSQL 的良好数据类型
- 选择数据库的一些指南
- NoSQL 数据库
- 什么是 MongoDB？
- MongoDB 的特性
- 安装 MongoDB
- 启动 MongoDB
- 实用的 Mongo API
- Mongo 查询中的元字符
- MongoDB 集合和文档
- MongoDB 中的文档格式
- 创建 MongoDB 集合
- 处理 MongoDB 集合
- 查找所有 Android 手机
- 查找 2018 年的所有 Android 手机
- 插入新项目（文档）
- 更新现有项目（文档）
- 计算每个品牌的平均价格
- 计算 2019 年每个品牌的平均价格
- 使用 mongoimport 导入数据
- 什么是 Fugue？
- 什么是 Compass？
- 什么是 PyMongo？
- MySQL、SQLAlchemy 和 Pandas
- 什么是 SQLAlchemy？
- 通过 SQLAlchemy 读取 MySQL 数据
- 将 SQL 数据从 Pandas 导出到 Excel
- MySQL 和 Connector/Python
- 建立数据库连接
- 创建数据库表
- 从数据库表中读取数据
- 什么是 SQLite？
- SQLite 特性
- SQLite 安装
- SQLiteStudio 安装
- DB Browser for SQLite 安装
- SQLiteDict（可选）
- 什么是 Timescaledb？
- 安装 Timescaledb（Macbook）
- 设置 TimescaleDB 扩展
- rides 表
- 并行复制命令
- 数据分析
- 大规模数据插补
- 总结

## 索引

## 前言

### 目标是什么？

本书的目标是向读者介绍一系列强大的命令行实用程序，这些程序可以组合起来创建简单而强大的 shell 脚本，用于处理数据集。代码示例和脚本使用 bash shell，通常涉及小型数据集，以便您可以专注于理解 `grep`、`sed` 和 `awk` 的功能。本书面向在 bash 环境中工作相对较新的读者，内容全面，足以成为一本很好的参考书，并为那些已经有一些创建 shell 脚本经验的人教授一些新技巧。

这本简短的书包含各种代码片段和 shell 脚本，适用于数据科学家、数据分析师以及其他希望获得基于 shell 的解决方案来“清洗”各种类型数据集的人。此外，本书中的概念和代码示例对于希望简化日常任务的人也很有用。

本书介绍了 bash 中的基本概念和命令，然后在简单而强大的 shell 脚本中演示了它们的用法。本书不涵盖 Unix 或 Linux 的“纯”系统管理功能。

### 这本书适合我吗？我将学到什么？

本书适用于普通用户、数据科学家、数据分析师以及其他从命令行执行各种任务并具备一定 shell 编程知识的人。

您将了解如何使用各种 bash 命令，通常在后面的章节中作为简短 shell 脚本的一部分。各章还包含简单的用例，说明如何执行涉及数据集的各种任务，例如切换两列数据集的顺序（第 1 章）、移除文本文件中的控制字符（第 2 章）、查找特定行并合并它们（第 3 章）、重新格式化数据集中的日期字段（第 5 章）以及移除嵌套引号（第 6 章）。

本书为你节省了搜索相关代码示例并将其调整以适应特定需求所需的时间，这是一个可能非常耗时的过程。

## 代码示例是如何创建的？

本书中的代码示例是在一台运行 OS X 10.15.7 (macOS Catalina) 的 MacBook Pro 上使用 bash 创建和测试的。关于其内容：代码示例主要源自作者编写的脚本，在某些情况下，也包含了一些从在线论坛讨论中摘录的简短代码片段。需要记住的关键点是，这些代码示例遵循“四C”原则：它们必须尽可能做到清晰、简洁、完整和正确，考虑到本书的篇幅限制。

## 阅读本书需要了解什么？

你需要对在类 Unix 环境中使用命令行有一些基本的了解。然而，也有一些主观前提条件，比如学习 shell 编程的意愿，以及阅读和理解代码示例的动力和自律性。无论如何，如果你不确定自己是否能吸收本书的内容，可以浏览一下代码示例，感受一下其复杂程度。

## 哪些 Bash 命令被排除在外？

不符合上一节所列任何标准的命令均未包含在本书中。因此，本书不涉及系统管理命令（例如，关闭机器、安排备份等）。本书各章节内容的目的是说明如何使用 bash 命令在 Pandas 等工具中处理数据集之前，处理常见的数据清洗任务，之后你可以通过进一步阅读来加深知识。

## 如何设置命令 Shell？

如果你是 Mac 用户，有三种方法可以做到。第一种方法是使用 Finder 导航到“应用程序” > “实用工具”，然后双击“实用工具”应用程序。接下来，如果你已经有一个可用的命令 shell，可以通过输入以下命令来启动一个新的命令 shell：

```
open /Applications/Utilities/Terminal.app
```

Mac 用户的第二种方法是在已经打开的命令 shell 中，只需按下 `command+n`，你的 Mac 就会启动另一个命令 shell。

如果你是 PC 用户，可以安装模拟 bash 命令的 Cygwin（开源 [https://cygwin.com/](https://cygwin.com/)），或者使用其他工具包，如 MKS（商业产品）。请阅读描述下载和安装过程的在线文档。

如果你使用 RStudio，可以通过导航到“工具” > “命令行”在 RStudio 内部启动一个命令 shell，然后就可以运行 bash 命令。请注意，如果自定义别名定义在主启动文件（如 `.bash_login`）之外的文件中，则不会自动设置。

## 读完本书后的“下一步”是什么？

这个问题的答案差异很大，主要因为答案在很大程度上取决于你的目标。最好的答案是尝试将书中的新工具或技术应用到你关心的专业或个人问题或任务上。具体是什么取决于你是谁，因为数据科学家、经理、学生或开发人员的需求各不相同。此外，在应对新的数据清洗或处理挑战时，请牢记你所学到的知识。有时，知道某种技术是可行的，即使你必须重读该部分以回忆语法的具体工作方式，也能让你更容易找到解决方案。

如果你已经达到了这里所学内容的极限，并希望对这些命令有更深入的技术了解，有大量已出版的文献和在线资源描述了 `bash` shell、Unix 编程以及 `grep`、`sed` 和 `awk` 命令。

# 第 1 章

## 简介

本章向你介绍 Bash 中的基本命令，例如在文件系统中导航、列出文件以及显示文件内容。本章内容密集，包含非常多样化的主题，旨在为你快速学习后续章节做好准备。如果你已经具备一些 shell 编程知识，你可能可以快速浏览本章简介部分，然后直接进入第 2 章。

本章的第一部分首先简要介绍了一些 Unix shell，然后讨论了文件、文件权限和目录。你还将学习如何创建文件和目录以及如何更改它们的访问权限。

本章的第二部分介绍了简单的 shell 脚本，以及使其可执行的说明。正如你将看到的，shell 脚本包含 Bash 命令（并且可以选择性地包含用户定义的函数），因此在创建 shell 脚本（包括 Bash 脚本）之前，先学习 Bash 命令是一个好主意。

本章的第三部分讨论了两个有用的 Bash 命令：`cut` 命令（用于从数据集中剪切或提取列和/或字段）和 `paste` 命令（用于将文本或数据集垂直“粘贴”在一起）。

此外，本章的最后一部分包含一个涉及 `cut` 命令和 `paste` 命令的用例，说明了如何交换数据集中两列的顺序。你也可以使用 `awk` 命令（在第 5 章讨论）来执行此任务。

在深入探讨 shell 脚本的细节之前，有几点需要记住。首先，shell 脚本可以在为包含 shell 命令的文本文件添加“执行”权限后从命令行执行。其次，你可以使用 `crontab` 实用程序来安排 shell 脚本的执行。`crontab` 实用程序允许你指定 shell 脚本按小时、天、周或月执行。通常通过 `crontab` 安排的任务包括执行备份和删除不需要的文件。如果你是 Unix 新手，只需记住有一种方法可以从命令行运行脚本，也可以“按计划”运行脚本。设置文件权限以从命令行运行脚本将在后面讨论。

第三，任何 shell 脚本的内容可以简单到只有一条命令，也可以包含数百行 Bash 命令。通常，更有趣的 shell 脚本涉及多个 Bash 命令的组合。一个学习技巧：由于通常有多种方法可以产生所需的结果，阅读他人的 shell 脚本以学习如何以有用的方式组合命令会很有帮助。

## 什么是 Unix？

Unix 是 Ken Thompson 在 1970 年代初创建的操作系统，如今有多种变体可用，例如用于 HP 机器的 HP/UX 和用于 IBM 机器的 AIX。Linus Torvalds 在 1990 年代开发了 Linux 操作系统，许多 Linux 命令与其 Bash 对应命令相同（但也存在差异，通常在系统管理员使用的命令中）。Mac OS X 操作系统基于 AT&T Unix。

Unix 拥有丰富而传奇的历史，如果你真的有兴趣了解它的过去，可以阅读在线文章和维基百科。本书省略了这些细节，专注于帮助你快速学习如何高效使用各种命令。

### 可用的 Shell 类型

最初的 Unix shell 是 Bourne shell，由 Stephen R. Bourne 在 1970 年代中期编写。此外，Bourne shell 是第一个出现在 Bash 系统上的 shell，你有时会听到“the shell”指代 Bourne shell。Bourne shell 是一个 POSIX 标准 shell，通常在大多数版本的 Unix 上安装为 /bin/sh，其默认提示符是 $ 字符。因此，Bourne shell 脚本几乎可以在每个版本的 Unix 上执行。本质上，AT&T 分支的 Unix 支持 Bourne shell (sh)、bash、Korn shell (ksh)、tsh 和 zsh。

然而，还有使用“C” shell (csh) 的 BSD 分支 Unix，其默认提示符是 % 字符。通常，为 csh 编写的 shell 脚本不会在 AT&T 分支的 Unix 上执行，除非这些机器上也安装了 csh shell（反之亦然）。

Bourne shell 是最“朴素”的，因为它缺少其他 shell 中可用的一些命令，例如 history 和 noclobber。Bourne Shell 的各种子类别如下：

- Bourne shell (sh)
- Korn shell (ksh)
- Bourne Again shell (bash)
- POSIX shell (sh)
- zsh（“Zee” shell）

不同的 C 类型 shell 如下：

- C shell (csh)
- TENEX/TOPS C shell (tcsh)

虽然本书中的命令和Shell脚本基于Bash shell，但许多命令也适用于其他shell（如果不适用，其他shell通常有类似命令来实现相同目标）。通过互联网搜索“如何在<shell名称>中执行<Bash命令>”通常能找到答案。有时命令本质上相同，只是语法略有不同，在命令shell中输入“man <command>”可以获取有用信息。

## 什么是Bash？

Bash是“Bourne Again Shell”的首字母缩写，其根源可追溯至Stephen R. Bourne创建的Bourne shell。基于Bourne shell的脚本可以在Bash中执行，但反之则不成立。Bash shell提供了Bourne shell不具备的额外功能，例如对数组的支持（本章稍后讨论）。

在Mac OS X系统中，`/bin`目录包含以下可执行shell：

```
-rwxr-xr-x  1 root  wheel   31440 Sep 21  2020 sh
-rwxr-xr-x  1 root  wheel  110848 Sep 21  2020 dash
-r-xr-xr-x  1 root  wheel  623472 Sep 21  2020 bash
-rwxr-xr-x  1 root  wheel  529424 Sep 21  2020 tcsh
-r-xr-xr-x  1 root  wheel 1300256 Sep 21  2020 ksh
-rwxr-xr-x  1 root  wheel  529424 Sep 21  2020 csh
-rwxr-xr-x  1 root  wheel  637840 Sep 21  2020 zsh
```

关于上述shell对各种功能支持的详细对比矩阵可在线查阅：

https://stackoverflow.com/questions/5725296/difference-between-sh-and-bash

在某些环境中，Bourne shell `sh`就是Bash shell，您可以通过输入以下命令进行验证：

```
sh --version
GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin16)
Copyright (C) 2007 Free Software Foundation, Inc.
```

如果您是命令行新手（无论是Mac、Linux还是PC系统），请阅读本书前言，其中提供了访问命令shell的实用指南。

## 获取Bash命令帮助

若要查看特定Bash命令的选项，请调用`man`命令查看该命令及其选项的说明，示例如下：

```
man cat
```

`man`命令提供的解释较为简略，若说明不够清晰，可搜索在线代码示例获取更详细信息。

## 目录导航

在命令shell中，您常需执行基本操作，如显示（或切换）当前目录、列出目录内容、显示文件内容等。以下命令集将演示如何执行这些操作，您可根据需要按相关顺序执行部分命令。本节中某些命令（如`ls`命令）的选项将在本章后续部分详细说明。

常用的Bash命令`pwd`（“打印工作目录”）用于显示当前目录，示例如下：

```
pwd
```

上述命令的输出可能类似：

```
/Users/jsmith
```

使用`cd`（“切换目录”）命令可进入特定目录。例如，输入命令`cd /Users/jsmith/Mail`可导航至该目录。若*当前*位于`/Users/jsmith`目录，输入`cd Mail`即可。

可通过以下任一命令返回主目录：

```
$ cd $HOME
$ cd
```

返回上一目录的便捷方式是使用`cd -`命令。Windows系统中的`cd`命令仅显示当前目录而不切换目录（与Unix的`cd`命令不同）。

## history命令

`history`命令显示当前命令shell中已执行命令的列表（即历史记录）：

```
history
```

以下是该命令的简短输出示例（最大行数为500）：

```
1202  cat longfile.txt > longfile2.txt
1203  vi longfile2.txt
1204  cat longfile2.txt |fold -40
1205  cat longfile2.txt |fold -30
1206  cat longfile2.txt |fold -50
1207  cat longfile2.txt |fold -45
1208  vi longfile2.txt
1209  history
1210  cd /Library/Developer/CommandLineTools/usr/include/c++/
1211  cd /tmp
1212  cd $HOME/Desktop
1213  history
```

若要导航至第1210行显示的目录，只需输入以下命令：

```
!1210
```

上述代码片段将执行与示例输出中第1210行相同的命令。但`!cd`会*反向*搜索命令历史，查找与`cd`命令匹配的*第一个*命令：本例中第1212行是首个匹配项。若当前命令与第1210行命令之间没有其他`cd`命令，则`!1210`和`!cd`效果相同。

> **注意** 使用Bash命令的“!”选项时需谨慎，因为匹配“!”的命令可能并非您预期的命令，特别是类似!rm的形式会删除一个或多个文件。因此更安全的做法是先使用history命令，再通过“!”操作符明确指定正确的命令编号。

## 使用LS命令列出文件名

ls命令用于列出文件名，本节将介绍其多种可用选项。例如，ls *txt命令在我的Mac上显示以下文件名（实际显示取决于字体大小和命令shell宽度）：

```
ReservedWords.txt    data2.txt    input-info.txt    longfile2.txt
abc.txt    good-info.txt    longfile.txt    names.txt
```

命令ls -lt（字母“l”）按时间顺序显示文件名的详细列表：

```
-rw-r--r--  1 oswaldcampesato  staff 2101  Jun  16  13:07  input-info.txt
-rw-r--r--  1 oswaldcampesato  staff 29    Jun  16  13:07  data2.txt
-rw-r--r--  1 oswaldcampesato  staff 407   Jun  16  13:07  longfile2.txt
-rw-r--r--  1 oswaldcampesato  staff 408   Jun  16  13:07  longfile.txt
-rw-r--r--  1 oswaldcampesato  staff 2267  Jun  16  13:07  ReservedWords.txt
-rw-r--r--  1 oswaldcampesato  staff 1638  Jun  16  13:07  good-info.txt
-rw-r--r--  1 oswaldcampesato  staff 45    Jun  16  13:07  abc.txt
-rw-r--r--  1 oswaldcampesato  staff 35    Jun  16  13:07  names.txt
```

命令ls -ltr（字母“l”、“t”和“r”）按时间倒序显示文件名的详细列表：

```
-rw-r--r--  1 oswaldcampesato  staff 35    Jun  16  13:07  names.txt
-rw-r--r--  1 oswaldcampesato  staff 45    Jun  16  13:07  abc.txt
-rw-r--r--  1 oswaldcampesato  staff 1638  Jun  16  13:07  good-info.txt
-rw-r--r--  1 oswaldcampesato  staff 2267  Jun  16  13:07  ReservedWords.txt
-rw-r--r--  1 oswaldcampesato  staff 408   Jun  16  13:07  longfile.txt
-rw-r--r--  1 oswaldcampesato  staff 407   Jun  16  13:07  longfile2.txt
-rw-r--r--  1 oswaldcampesato  staff 29    Jun  16  13:07  data2.txt
-rw-r--r--  1 oswaldcampesato  staff 2101  Jun  16  13:07  input-info.txt
```

以下是上述输出中所有列的说明：

- 第1列：表示文件类型及文件权限（详见下文）
- 第2列：文件或目录占用的内存块数量
- 第3列：文件的（Bash用户）所有者
- 第4列：所有者所属的用户组
- 第5列：文件大小（以字节为单位）
- 第6列：文件创建或最后修改的日期时间
- 第7列：文件或目录名称

在`ls -l`列表示例中，每个文件行以d、-或l开头。这些字符表示所列文件的类型。这些（及其他）首字符含义如下：

- `-` 普通文件（ASCII文本文件、二进制可执行文件或硬链接）
- `b` 块特殊文件（如物理硬盘）
- `c` 字符特殊文件（如物理硬盘）
- `d` 目录文件，包含其他文件和目录的列表
- `l` 符号链接文件
- `p` 命名管道（进程间通信机制）
- `s` 套接字（用于进程间通信）

更多关于`ls`命令的详细信息请查阅在线文档。

## 显示文件内容

本节将介绍几个用于显示文本文件不同行内容的命令。在此之前，让我们先调用`wc`（字数统计）命令来显示文本文件的行数、单词数和字符数，示例如下：

```
wc longfile.txt
37      80     408 longfile.txt
```

上述输出显示文件`longfile.txt`包含37行、80个单词和408个字符，这意味着文件实际大小相当小（尽管其名称如此）。

## cat命令

调用`cat`命令可显示`longfile.txt`的完整内容：

```
cat longfile.txt
```

上述命令显示以下文本：

```
the contents
```

这个
长文件
的内容
太长了
无法在
单个屏幕上
完整显示
而且每一行
都包含
一个或
多个单词
如果你
使用 `cat`
命令
（其余行已省略）

前面的命令显示了文件的全部内容；然而，有几个命令只显示文件的一部分，例如 `less`、`more`、`page`、`head` 和 `tail`（所有这些命令稍后都会讨论）。

再举一个例子，假设文件 `temp1` 包含以下内容：

```
this is line1 of temp1
this is line2 of temp1
this is line3 of temp1
```

再假设文件 `temp2` 包含以下内容：

```
this is line1 of temp2
this is line2 of temp2
```

输入以下包含 `?` 元字符（本章稍后将详细讨论）的命令：

```
cat temp?
```

前面命令的输出如下所示：

```
this is line1 of temp1
this is line2 of temp1
this is line3 of temp1
this is line1 of temp2
this is line2 of temp2
```

## head 和 tail 命令

`head` 命令默认显示文本文件的前 10 行，示例如下：

```
head longfile.txt
```

前面的命令显示以下文本：

```
the contents
of this
long file
are too long
to see in a
single screen
and each line
contains
one or
more words
```

`head` 命令还提供了一个选项来指定要显示的不同行数，如下所示：
`head -4 longfile.txt`

前面的命令显示以下文本：
`the contents`
`of this`
`long file`
`are too long`

`tail` 命令默认显示文本文件的最后 10 行：
`tail longfile.txt`

前面的命令显示以下文本：
`is available`
`in every shell`
`including the`
`bash shell`
`csh`
`zsh`
`ksh`
`and Bourne shell`

**注意** *前面输出中的最后两行是空行（不是本页的排版错误）。*

同样，`tail` 命令允许你指定要显示的不同行数：
`tail -4 longfile.txt` 显示 `longfile.txt` 的最后 4 行。

使用 `more` 命令可以显示一屏数据，如下所示：
`more longfile.txt`

按 `<空格键>` 查看下一屏数据，按 `<回车键>` 查看文件中的下一行文本。顺便说一下，有些人更喜欢 `less` 命令，它产生的输出与 `more` 命令基本相同。（一个极客笑话：“什么是 less？它就是 more。”）

## 管道符号

Bash 的一个非常有用的功能是它支持管道符号（“|”），这使你能够将一个命令的输出“管道”或重定向为另一个命令的输入。当你想要执行一系列涉及各种 Bash 命令的操作时，管道命令非常有用。

例如，以下代码片段将 `head` 命令与 `cat` 命令和管道（“|”）符号结合使用：
`cat longfile.txt | head -2`

一个技术要点：前面的命令创建了两个 Bash 进程（稍后会更多地讨论进程），而命令 `head -2 longfile.txt` 只创建一个 Bash 进程。

你可以以更有趣的方式使用 `head` 和 `tail` 命令。例如，以下命令序列显示 `longfile.txt` 的第 11 到 15 行：
`head -15 longfile.txt | tail -5`

前面的命令显示以下文本：

```
and if you
use the cat
command the
file contents
scroll
```

要显示前面输出的行号，请使用以下命令：
`cat -n longfile.txt | head -15 | tail -5`

前面的命令显示以下文本：

```
11    and if you
12    use the cat
13    command the
14    file contents
15    scroll
```

你不会在输出中看到“制表符”字符，但如果你将前面的命令序列重定向到一个文件，然后使用 `cat` 命令的 `-t` 选项，它就会显示出来：
`cat -n longfile.txt | head -15 | tail -5 > 1`
`cat -t 1`

```
11^Iand if you
12^Iuse the cat
13^Icommand the
14^Ifile contents
15^Iscroll
```

## fold 命令

`fold` 命令使你能够“折叠”文本文件中的行，这对于包含长行文本的文本文件非常有用，你可以将其拆分为较短的行。例如，以下是 `longfile2.txt` 的内容：

```
the contents of this long file are too long to see in a single
screen and each line contains one or more words and if you use
the cat command the file contents scroll off the screen so you can
use other commands such as the head or tail or more commands in
conjunction with the pipe command that is very useful in Bash and
is available in every shell including the bash shell csh zsh ksh and Bourne shell
```

你可以使用以下命令将 `longfile2.txt` 的内容“折叠”成长度为 45 的行（仅作为示例）：
`cat longfile2.txt |fold -45`

前面命令的输出如下：

```
the contents of this long file are too long t
o see in a single screen and each line contai
ns one or more words and if you use the cat c
ommand the file contents scroll off the scree
n so you can use other commands such as the h
ead or tail or more commands in conjunction w
ith the pipe command that is very useful in U
nix and is available in every shell including
the bash shell csh zsh ksh and Bourne shell
```

请注意，前面输出中的一些单词是根据行宽拆分的，而不是“报纸风格”。

在第 5 章中，你将学习如何显示文本文件中与字符串或模式匹配的行，以及如何在文本文件中用另一个字符串替换一个字符串。

## 文件所有权：所有者、组和其他用户

Bash 文件可以拥有部分或全部 `rwx` 权限，其中 `r` = 读权限，`w` = 写权限，`x` = 文件可以从命令行执行，只需输入文件名（如果文件不在当前目录中，则输入文件的完整路径）。从命令行调用可执行文件将导致操作系统尝试执行文本文件中的命令。

使用 `chmod` 命令设置文件的权限。例如，如果你需要为文件设置权限 `rwx rw- r--`，请使用以下命令：
`chmod u=rwx g=rw o=r filename`

在前面的命令中，选项 `u`、`g` 和 `o` 分别代表用户权限、组权限和其他用户的权限。

要在当前文件上添加额外的权限，请使用 `+` 为用户、组或其他用户添加权限，使用 `-` 移除权限。例如，给定一个权限为 `rwx rw- r--` 的文件，添加可执行权限如下：
`chmod o+x filename`

此命令为 `others` 添加了 `x` 权限。为所有权限类别（即用户、组和其他用户）添加可执行权限，如下所示：
`chmod a+x filename`

在前面的命令中，字母 `a` 表示“所有组”。相反，指定 `-` 从所有组中移除权限，如下所示：
`chmod a-x filename`

## 隐藏文件

“不可见”文件是指其第一个字符是点或句点字符（.）的文件。Bash 程序（包括 shell）使用大多数这些文件来存储配置信息。一些常见的隐藏文件示例包括以下文件：

- .profile：Bourne shell (sh) 初始化脚本
- .bash_profile：Bash shell (bash) 初始化脚本
- .kshrc：Korn shell (ksh) 初始化脚本
- .cshrc：C shell (csh) 初始化脚本
- .rhosts：远程 shell 配置文件

要列出不可见文件，请为 `ls` 指定 `-a` 选项：

```
ls -a
.          .profile    docs        lib         test_results
..         .rhosts     hosts       pub         users
.emacs     bin         hw1         res.01      work
.exrc      ch07        hw2         res.02
.kshrc     ch07.bak    hw3         res.03
```

单点 `.`：这代表当前目录。
双点 `..`：这代表父目录。

## 处理有问题的文件名

有问题的文件名包含一个或多个空格、隐藏（非打印）字符，或以破折号（-）字符开头。
你可以使用双引号来列出包含空格的文件名，或者你可以在每个空格前加上反斜杠（\）字符。
例如，如果你有一个名为 `One Space.txt` 的文件，你可以使用 `ls` 命令如下：

```
ls -l "One Space.txt"
ls -l One\ Space.txt
```

以破折号（-）字符开头的文件名很难处理，因为破折号字符是指定 Bash 命令选项的前缀。因此，如果你有一个名为 `-abc` 的文件，那么命令 `ls -abz` 将无法正常工作，因为 `-z` 被解释为 `ls` 命令的开关，而由于没有“z”选项，你将看到以下类型的输出：

```
ls: illegal option -- z
usage: ls [-@ABCFGHLOPRSTUWabcefghiklmnopqrstuwx1%] [file ...]
```

在大多数情况下，处理此类文件的最佳解决方案是重命名文件。如果你的客户端不是 Unix shell，可以在操作系统中完成此操作，或者你可以使用 `mv`（“移动”）命令的以下特殊语法来重命名文件。前面的两个破折号告诉 `mv` 忽略文件名中的破折号。示例如下：

```
mv -- -abc.txt renamed-abc.txt
```

## 使用环境变量

系统提供了许多内置环境变量，以下小节将讨论 `env` 命令以及一些更常用的变量。

## env 命令

`env`（“environment”）命令用于显示 Bash 环境中的变量。以下是 `env` 命令输出的一个示例：

```
SHELL=/bin/bash
TERM=xterm-256color
TMPDIR=/var/folders/73/39lngcln4dj_scmgvsv53g_w0000gn/T/
OLDPWD=/tmp
TERM_SESSION_ID=63101060-9DF0-405E-84E1-EC56282F4803
USER=ocampesato
COMMAND_MODE=bash2003PATH=/opt/local/bin:/Users/ocampesato/android-sdk-mac_86/platform-tools:/Users/ocampesato/android-sdk-mac_86/tools:/usr/local/bin:
PWD=/Users/ocampesato
JAVA_HOME=/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home
LANG=en_US.UTF-8
NODE_PATH=/usr/local/lib/node_modules
HOME=/Users/ocampesato
LOGNAME=ocampesato
DISPLAY=/tmp/launch-xnTgkE/org.macosforge.xquartz:0
SECURITYSESSIONID=186a4
_=/usr/bin/env
```

关于设置环境变量并同时执行命令的一些有趣示例，可在线查看：
https://stackoverflow.com/questions/13998075/setting-environment-variable-for-one-program-call-in-bash-using-env

## 常用环境变量

本节讨论一些重要的环境变量，其中大部分您可能无需修改，但了解这些变量的存在及其用途会很有帮助。

- `HOME` 变量包含用户主目录的绝对路径。
- `HOSTNAME` 变量指定主机的互联网名称。
- `LOGNAME` 变量指定用户的登录名。
- `PATH` 变量指定搜索路径（见下一小节）。
- `SHELL` 变量指定当前 shell 的绝对路径。
- `USER` 指定用户当前的用户名。如果超级用户执行 `su` 命令以模拟其他用户的权限，此值可能与登录名不同。

## 设置 PATH 环境变量

程序和其他可执行文件可能位于多个目录中，因此操作系统提供了一个搜索路径，列出了操作系统搜索可执行文件的目录。将目录添加到您的路径中，这样您就可以仅通过指定文件名来调用可执行文件：无需指定可执行文件的完整路径。

搜索路径存储在一个环境变量中，这是由操作系统维护的命名字符串。这些变量包含命令 shell 和其他程序可用的信息。

路径变量在 Bash 中命名为 `PATH`，在 Windows 中命名为 `Path`（Bash 区分大小写；Windows 不区分）。

在 Bash/Linux 中设置路径：

```
export PATH=$HOME/anaconda:$PATH
```

要在 Bash 的特定会话中将 Python 目录添加到路径，请使用以下命令：

```
export PATH="$PATH:/usr/local/bin/python"
```

在 Bourne shell 或 ksh shell 中，输入此命令：

```
PATH="$PATH:/usr/local/bin/python"
```

> 注意 /usr/local/bin/python 是 Python 目录的路径。

## 指定别名和环境变量

以下命令定义了一个名为 h1 的环境变量：

```
h1=$HOME/test
```

现在，如果您输入以下命令，

```
echo $h1
```

您将在 OS X 上看到以下输出：

```
/Users/jsmith/test
```

下一个代码片段向您展示如何设置别名 ll，使其显示目录的详细列表：

```
alias ll="ls -l"
```

以下三个别名定义涉及 ls 命令及其各种选项：

```
alias ll="ls -l"
alias lt="ls -lt"
alias ltr="ls -ltr"
```

例如，您可以将本章前面看到的命令 `ls -ltr`（字母“l”、“t”和“r”）替换为别名 `ltr`，您将看到相同的基于时间倒序排列的文件名详细列表（此处重现）：

```
total 56
-rwx------  1 ocampesato  staff  176 Jan 06 19:21 ssl-instructions.txt
-rw-r--r--  1 ocampesato  staff   12 Jan 06 19:21 output.txt
-rw-r--r--  1 ocampesato  staff   11 Jan 06 19:21 outfile.txt
-rwx------  1 ocampesato  staff   12 Jan 06 19:21 kyrgyzstan.txt
-rwx------  1 ocampesato  staff  478 Jan 06 19:21 iphonemeetup.txt
-rwx------  1 ocampesato  staff  146 Jan 06 19:21 checkin-commands.txt
-rwx------  1 ocampesato  staff   25 Jan 06 19:21 apple-care.txt
```

您还可以定义一个包含 Bash 管道（|）符号的别名：
alias ltrm="ls -ltr|more"

类似地，您可以为目录相关命令定义别名：
alias ltd='ls -lt | grep '^d''
alias ltdm="ls -lt | grep '^d'|more"

## 查找可执行文件

有几个命令可用于通过 `which`、`whence`、`whereis` 和 `whatis` 命令搜索 `PATH` 环境变量中的目录来查找可执行文件（二进制文件或 shell 脚本）。
上述命令产生的结果与 `which` 命令类似。`which` 命令会给出您指定的任何可执行文件的完整路径，如果该可执行文件不在 `PATH` 环境变量指定的任何目录中，则返回空行。这对于查明特定命令或实用程序是否安装在系统上很有用。
which rm
上述命令的输出如下：
/bin/rm
`whereis` 命令提供的信息与 `where` 命令类似：
$ whereis rm
/bin/rm
`whatis` 命令在 `whatis` 数据库中查找指定的命令，这对于识别系统命令和重要配置文件很有用：
git-rm(1) - Remove files from the working tree and from the index
grm(1), rm(1) - remove files or directories
rm(1), unlink(1) - remove directory entries
可以将其视为 `man` 命令的简化版本，后者显示关于 Bash 命令的详细信息（例如，输入 `man ls`，您将看到关于 `ls` 命令的几页解释）。

## printf 命令和 echo 命令

简而言之，如果您需要控制输出格式，请使用 `printf` 命令而不是 `echo` 命令。一个关键区别是 `echo` 命令会打印换行符，而 `printf` 语句不会打印换行符。在第 6 章的 awk 代码示例中看到 `printf` 语句时，请记住这一点。

作为一个简单的例子，将以下代码片段放在 shell 脚本中：

```
printf "%-5s %-10s %-4s\n" ABC DEF GHI
printf "%-5s %-10s %-4.2f\n" ABC DEF 12.3456
```

使 shell 脚本可执行，然后启动该 shell 脚本，之后您将看到以下输出：

```
ABC     DEF       GHI
ABC     DEF       12.35
```

但是，如果您输入以下一对命令：

```
echo "ABC DEF GHI"
echo "ABC DEF 12.3456"
```

您将看到以下输出：

```
ABC DEF GHI
ABC DEF 12.3456
```

关于 `printf` 语句和 `echo` 命令的详细（且非常冗长）讨论在此：

https://unix.stackexchange.com/questions/65803/why-is-printf-better-than-echo

## cut 命令

`cut` 命令使您能够使用指定的分隔符（另一个常用于 IFS 的词，特别是当它是命令语法的一部分时，而不是作为外部变量设置）以及从输入流中提取列范围。以下是一些示例：

```
x="abc def ghi"
echo $x | cut -d" " -f2
```

以下代码片段显示第 3 字段的内容，后跟第 1 字段：

```
x="abc def ghi"
echo $x | cut -d" " -f3,2
```

上述代码片段的输出（使用空格 " " 作为 IFS，`-f2` 表示第二列）如下：

```
def
```

考虑此代码片段：

```
x="abc def ghi"
echo $x | cut -c2-5
```

上述代码片段的输出（`-c2-5` 表示“从变量中提取第 2 到第 5 列的字符”）如下：

```
bc d
```

清单 1.1 显示了 `SplitName1.sh` 的内容，该脚本演示了如何拆分以 "." 字符作为分隔符/IFS 的文件名。

## 清单 1.1：SplitName1.sh

```
fileName="06.22.04p.vp.0.tgz"

f1='echo $fileName | cut -d"." -f1'
f2='echo $fileName | cut -d"." -f2'
f3='echo $fileName | cut -d"." -f3'
f4='echo $fileName | cut -d"." -f4'
f5='echo $fileName | cut -d"." -f5'

f5='expr $f5 + 12'

newFileName="${f1}.${f2}.${f3}.${f4}.${f5}"
echo "newFileName: $newFileName"
```

清单 1.1 使用 `echo` 命令和 `cut` 命令初始化变量 f1、f2、f3、f4 和 f5，然后构建一个新的文件名。上述 shell 脚本的输出如下：
`newFileName: 06.22.04p.vp.12`

## echo 命令和空白字符

`echo` 命令会保留变量中的空白字符，但在某些情况下，结果可能与您的预期不同。
清单 1.2 显示了 `EchoCut.sh` 的内容，该脚本演示了当 `echo` 命令与 `cut` 命令一起使用时可能出现的差异。

## 清单 1.2：EchoCut.sh

```
x1="123   456   789"
x2="123 456 789"
echo "x1 = $x1"
echo "x2 = $x2"

x3='echo $x1   | cut -c1-7'
x4='echo "$x1" | cut -c1-7'
x5='echo $x2   | cut -c1-7'
echo "x3 = $x3"
echo "x4 = $x4"
echo "x5 = $x5"
```

启动清单 1.1 中的代码，您将看到以下输出：
`x1 = 123   456   789`
`x2 = 123 456 789`
`x3 = 123 456`
`x4 = 123   4`
`x5 = 123 456`

x3 的值可能与你预期的不同：在 123 和 456 之间只有一个空格，而不是变量 x1 定义中出现的三个空格。

这个看似微小的细节在你编写检查文本文件特定列（例如工资单文件和其他包含财务数据的文件）中值的 shell 脚本时很重要。解决方案涉及使用双引号（有时是第 2 章讨论的 IFS 变量），你可以在 x4 的定义中看到这一点。

## 命令替换（“反引号”）

Bourne shell 的反引号或命令替换功能非常强大，使你能够组合多个 Bash 命令。你也可以使用命令替换编写非常紧凑且强大（且复杂）的 shell 脚本。语法很简单，只需在命令前后加上“`”（反引号）字符。在下面的清单 1.3 中，反引号之间的命令是 `ls *py`。

清单 1.3 显示了 CommandSubst.sh 的内容，它显示了目录中的一个文件子集。

### 清单 1.3：CommandSubst.sh

```
for f in `ls *py`
do
    echo "file is: $f"
done
```

清单 1.2 包含一个 for 循环，显示当前目录中具有 py 后缀的文件名。清单 1.2 在我的 Macbook 上的输出如下：

```
file is: CapitalizeList.py
file is: CompareStrings.py
file is: FixedColumnCount1.py
file is: FixedColumnWidth1.py
file is: LongestShortest1.py
file is: My2DMatrix.py
file is: PythonBash.py
file is: PythonBash2.py
file is: StringChars1.py
file is: Triangular1.py
file is: Triangular2.py
file is: Zip1.py
```

> 注意 输出取决于你在执行 CommandSubst.sh 的目录中是否有任何具有 .py 后缀的文件。

## 管道符号和多个命令

到目前为止，你已经看到了各种用“|”符号连接的 Bash 命令组合。此外，你可以将输出重定向到文件。一般形式如下所示：

```
cmd1 | cmd2 | cmd3 ... >mylist
```

如果出现中间错误会发生什么？你可以将错误消息重定向到 /dev/null，如果你想查看它们，也可以将错误消息重定向到文本文件。另一个选项是将 stderr（“标准错误”）重定向到 stdout（“标准输出”），这超出了本章的范围。例如，以下命令向你展示如何将 ls 命令的错误重定向到 /dev/null：

```
ls /tmp2 2>/dev/null
```

中间错误可能导致整个“管道”失败。不幸的是，调试涉及多个管道符号的长而复杂的命令通常是一个试错过程。

现在考虑你需要将多个命令的输出重定向到同一位置的情况。例如，以下命令在屏幕上显示输出：

```
ls | sort; echo "the contents of /tmp: "; ls /tmp
```

你可以使用以下命令轻松地将输出重定向到文件 myfile1.txt：

```
(ls | sort; echo "the contents of /tmp:"; ls /tmp) > myfile1.txt
```

但是，括号中的每个前述命令都会生成一个子 shell（这是一个额外的进程，会消耗内存并增加 CPU 使用率，这两者有时可能都很显著）。你可以通过使用 { } 而不是 () 来避免生成子 shell，如下所示（{ 之后和 } 之前的空格是必需的）：

```
{ ls | sort; echo "the contents of /tmp:"; ls /tmp } > myfile1.txt
```

假设你想设置一个变量，执行一个命令，并通过管道调用第二个命令，如下所示：

```
name=SMITH cmd1 | cmd2
```

尽管前面代码片段中的 cmd2 不识别 name 的值，但有一个简单的解决方案，如下所示：

```
(name=SMITH cmd1) | cmd2
```

如果你想仅在先前命令成功时才执行命令，请使用双与号（&&）符号。例如，在以下代码片段中，cd 命令仅在 mkdir 命令成功时才有效：

```
mkdir /tmp2/abc && cd /tmp2/abc
```

前面的命令将失败，因为（默认情况下）/tmp2 不存在。但是，以下命令成功，因为 -p 选项确保创建中间目录：

```
mkdir -p /tmp/abc/def && cd /tmp/abc && ls -l
```

## 使用分号分隔命令

你可以用分号（“;”）组合多个命令，如下所示：

```
cd /tmp; pwd; cd ~; pwd
```

前面的代码片段导航到 /tmp 目录，打印当前目录的完整路径，返回到上一个目录，并再次打印当前目录的完整路径。前面命令的输出如下：

```
/tmp
/Users/jsmith
```

你可以使用命令替换（在下一节中讨论）将输出分配给变量，如下所示：

```
x=`cd /tmp; pwd; cd ~; pwd`
echo $x
```

前面代码片段的输出如下：

```
/tmp /Users/jsmith
```

## paste 命令

当你需要以成对方式组合两个文件时，paste 命令很有用。例如，清单 1.4 和清单 1.5 分别显示了文本文件 list1 和 list2 的内容。你可以将 paste 视为将第二个文件的内容作为第一个文件的附加列。在我们的第一个示例中，第一个文件包含要复制的文件列表，第二个文件包含 cp 命令的目标文件列表。然后 paste 将两个文件合并到输出中，然后可以运行该输出以顺序执行所有 cp 命令。

### 清单 1.4：list1

```
cp abc.sh
cp abc2.sh
cp abc3.sh
```

### 清单 1.5：list2

```
def.sh
def2.sh
def3.sh
```

清单 1.6 显示了调用以下命令的结果：

```
paste list1 list2 >list1.sh
```

### 清单 1.6：list1.sh

```
cp abc.sh    def.sh
cp abc2.sh   def2.sh
cp abc3.sh   def3.sh
```

清单 1.6 包含三个 cp 命令，它们是调用 paste 命令的结果。如果你想执行清单 1.6 中的命令，请使此 shell 脚本可执行，然后启动脚本，如下所示：

```
chmod +x list1.sh
./list1.sh
```

## 使用 paste 命令插入空行

`paste` 不仅可以合并两个等长的文件，还可以用于向文件的每一行添加相同的内容。
假设文本文件 `names.txt` 包含以下行：
Jane Smith
John Jones
Dave Edwards

以下命令在 `names.txt` 的每一行后插入一个空行：
`paste -d'\n' - /dev/null < names.txt`
前面命令的输出如下：
Jane Smith

John Jones

Dave Edwards

使用此命令在 `names.txt` 的每隔一行后插入一个空行：
`paste -d'\n' - - /dev/null < names.txt`
输出如下：
Jane Smith
John Jones
Dave Edwards

使用此命令在 `names.txt` 的每三行后插入一个空行：
`paste -d'\n' - - - /dev/null < names.txt`
输出如下：
Jane Smith
John Jones
Dave Edwards

> 注意 前面输出中的第三行之后有一个空行。本章后面的 shell 脚本 `joinlines.sh` 也包含用于连接数据集或文本文件连续行的单行 paste 命令示例。

## paste 命令的一个简单用例

本节中的代码示例向你展示如何使用 `paste` 命令连接数据集中的连续行。清单 1.7 显示了 `linepairs.csv` 的内容，其中包含字母和数字对，清单 1.8 包含 `reversecolumns.sh`，它说明了如何匹配这些对，即使数字和字母之间的换行符位置不同。

### 清单 1.7：linepairs.csv

```
a,b,c,d,e,f,g
h,i,j,k,l
1,2,3,4,5,6,7,8,9
10,11,12
```

### 清单 1.8：linepairs.sh

```
inputfile="linepairs.csv"
outputfile="linepairsjoined.csv"

# 连接连续两行：
paste -d " " - - < $inputfile > $outputfile

# 连接连续三行：
#paste -d " " - - - < $inputfile > $outputfile

# 连接连续四行：
#paste -d " " - - - - < $inputfile > $outputfile
```

输出文件的内容如下所示（请注意，该脚本只是连接成对的行，三行和四行的命令示例已被注释掉）：

```
a,b,c,d,e,f,g h,i,j,k,l
1,2,3,4,5,6,7,8,9 10,11,12
```

请注意，前面的输出并不完全正确：每当连接一对行时（在“g”和“h”之间以及“9”和“10”之间），都有一个空格“ ”而不是逗号“,”。我们可以使用 `sed` 命令（在第 4 章中讨论）进行必要的修改：

```
cat $outputfile | sed "s/ /,/g" > $outputfile2
```

检查 `$outputfile` 的内容以查看前面代码片段的结果。

## cut 和 paste 命令的一个简单用例

本节中的代码示例向你展示如何使用 `cut` 和 `paste` 命令来反转数据集中两列的顺序。清单 1.10 中 shell 脚本的目的是帮助你练习编写 Bash 脚本。更好的解决方案涉及单行代码（在本节末尾显示）。

清单 1.9 显示了 `namepairs.csv` 的内容，其中包含一组人的名字和姓氏，清单 1.10 包含 `reversecolumns.sh`，它说明了如何反转这两列。

## 清单 1.9：namepairs.csv

```
Jane,Smith
Dave,Jones
Sara,Edwards
```

## 清单 1.10：reversecolumns.sh

```
inputfile="namepairs.csv"
outputfile="reversenames.csv"
fnames="fnames"
lnames="lnames"

cat $inputfile|cut -d"," -f1 > $fnames
cat $inputfile|cut -d"," -f2 > $lnames

paste -d"," $lnames $fnames > $outputfile
```

输出文件 `$outputfile` 的内容如下所示：

```
Smith,Jane
Jones,Dave
Edwards,Sara
```

清单 1.10 中的代码（在移除空行后）由七行代码组成，涉及创建两个额外的中间文件。除非你需要这些文件，否则最好删除这两个文件（你可以用一条 `rm` 命令完成）。

尽管清单 1.10 很直观，但执行此任务有一个更简单的方法：使用 `cat` 命令和 `awk` 命令（稍后讨论）。具体来说，将 `reversecolumns.sh` 的内容与以下结合 `cat` 命令和 `awk` 命令以生成相同输出的单行代码进行比较：

```
cat namepairs.txt |awk -F"," '{print $2 "," $1}'
```

上述代码片段的输出如下：

```
Smith,Jane
Jones,Dave
Edwards,Sara
```

如你所见，这两种解决方案有很大差异。如果你不熟悉 `awk` 命令，那么显然你不会想到第二种解决方案。然而，你对 Bash 命令及其组合方式了解得越多，你就越擅长编写更好的 shell 脚本来解决数据清理任务。另一个重要点：随着命令变得越来越复杂，请为它们添加文档，因为它们可能很难被其他人（甚至你自己，如果时间过去很久）理解。像下面这样的注释对于解释代码非常有帮助：

```
# 此命令反转 namepairs.txt 中的名字和姓氏
cat namepairs.txt |awk -F"," '{print $2 "," $1}'
```

## 处理元字符

元字符可以看作是一组复杂的通配符。正则表达式是一种“搜索模式”，是普通文本和元字符的组合。在概念上，它很像“查找”工具（在搜索引擎中按 `ctrl-f`），但 Bash（以及整个 Unix 系统）由于其丰富的元字符集，允许进行更复杂的模式匹配。有专门的书籍致力于讲解正则表达式，但本节包含足够的信息来入门，以及数据操作和清理所需的关键概念。

以下元字符在正则表达式中很有用：

- `?` 元字符表示某物出现 0 次或 1 次。
- `+` 元字符表示某物出现 1 次或多次。
- `*` 元字符表示某物出现 0 次或多次。

> 上述描述中的“某物”可以指数字、字母、单词或更复杂的组合。

这里展示了一些涉及元字符的例子：
表达式 `a?` 匹配字符串 `a`，也匹配字符串 `a` 后跟一个字符，例如 `a1`、`a2`、...、`aa`、`ab`、`ac` 等。但是，`abc` 和 `a12` 不匹配表达式 `a?`。

表达式 `a+` 匹配字符串 `a` 后跟一个或多个字符，例如 `a1`、`a2`、...、`aa`、`ab`、`ac` 等（但 `abc` 和 `a12` 不匹配）。

表达式 `a*` 匹配字符串 `a` 后跟零个或多个字符，例如 `a`、`a1`、`a2`、...、`aa`、`ab`、`ac` 等。

管道符“`|`”元字符（其上下文与命令行中的管道符号不同：正则表达式有自己的语法，在很多情况下与操作系统的语法不匹配）提供选项选择。例如，表达式 `a|b` 表示 `a` 或 `b`，表达式 `a|b|c` 表示 `a` 或 `b` 或 `c`。

“`$`”元字符指文本行的末尾，在 `vi` 编辑器内的正则表达式中，“`$`”元字符指文件的最后一行。

“`^`”元字符指字符串或文本行的开头。例如：
`*a$` 匹配 "Mary Anna" 但不匹配 "Anna Mary"
`^A*` 匹配 "Anna Mary" 但不匹配 "Mary Anna"

在正则表达式的情况下，“`^`”元字符也可以表示“不匹配”。
下一节包含一些使用“`^`”元字符的例子。

## 处理字符类

字符类使你能够表示一系列数字、字母或两者的组合。例如，字符类 `[0-9]` 匹配任何单个数字；`[a-z]` 匹配任何小写字母；`[A-Z]` 匹配任何大写字母。你也可以指定数字或字母的子范围，例如 `[3-7]`、`[g-p]` 和 `[F-X]`，以及其他组合：

- `[0-9][0-9]` 匹配一对连续的数字
- `[0-9][0-9][0-9]` 匹配三个连续的数字
- `\d{3}` 也匹配三个连续的数字

上一节向你介绍了“^”元字符，这里是一些将“^”与字符类一起使用的例子：

1. `^[a-z]` 匹配文本行开头的任何小写字母
2. `^[^a-z]` 匹配任何*不*以小写字母开头的文本行

根据你目前所学，你可以理解以下正则表达式的目的：

1. `([a-z]|[A-Z])`：小写字母或大写字母
2. `(^a-z][a-z])`：一个小写字母后跟另一个小写字母
3. `(^a-z][A-Z])`：任何非小写字母后跟一个大写字母

第 4 章包含一节讨论正则表达式，它结合字符类和元字符来创建复杂的表达式，以匹配复杂的字符串模式（如电子邮件地址）。

## 那么 ZSH 呢？

最新版本的 OS X 提供 `zsh` 作为默认 shell，而不是 Bash shell。你可以通过输入以下命令找到包含 `zsh` 的目录：

```
which zsh
```

结果将是

```
/bin/zsh
```

Bash 和 `zsh` 有一些共同特征，如下所示：

- z 命令
- 自动补全
- 自动更正
- 颜色自定义

与 `zsh` 不同，Bash shell 没有内联通配符扩展。因此，Bash 中的 Tab 补全就像命令输出一样。然而，`zsh` 中的 Tab 补全类似于一个“下拉”列表，在你输入额外字符后消失。

此外，Bash shell 不支持前缀或后缀命令别名。Bash shell 和 `zsh` 的比较可在网上找到：

https://sunlightmedia.org/bash-vs-zsh

## 在 bash 和 zsh 之间切换

输入以下命令在命令 shell 中设置默认 shell：

```
chsh -s /bin/zsh
```

使用此命令从 `zsh` 切换回 `bash`：

```
chsh -s /bin/bash
```

> 注意：上述两个命令仅影响你启动命令的命令 shell。

## 配置 zsh

Bash 将用户相关的配置设置存储在隐藏文件（在你的主目录中）`.bashrc` 中，而 `zsh` 使用文件 `.zshrc`。但是，请记住你需要创建后者文件，因为它不会为你自动创建。

Bash 使用与登录相关的文件 `.bash_profile`，而 `zsh` 使用文件 `.zprofile`（也在你的主目录中），该文件在你登录系统时被调用。考虑使用配置管理器（如 Prezto 或 Antigen）来帮助你设置变量值。在线搜索更多关于 `zsh` 的详细信息。

## 总结

本章首先介绍了一些 Unix shell，然后简要讨论了文件、文件权限和目录。你还学习了如何创建文件和目录以及如何更改它们的权限。

接下来你学习了环境变量、如何设置它们以及如何使用别名。你还学习了“source”（也称为“点”）一个 shell 脚本，以及这与以正常方式调用 shell 脚本相比如何改变变量行为。此外，你还学习了可用于正则表达式的元字符。

接下来你学习了 `cut` 命令（用于切割列和/或字段）和 `paste` 命令（用于垂直“粘贴”文本）。最后，你看到了两个用例，第一个涉及使用 `cut` 命令和 `paste` 命令来切换数据集中两列的顺序，第二个向你展示了使用后面章节的概念执行相同任务的另一种方法。

## 第2章

## 文件与目录

本章讨论文件和目录，以及用于管理它们的各种实用Unix命令。你将学习如何使用能简化任务的简单命令。

本章第一部分介绍文件权限以及如何根据需求设置它们。第二部分讲解与文件相关的命令，如`touch`、`mv`、`cp`和`rm`。第三部分包含用于管理目录的shell命令。第四部分讨论在处理文件和shell脚本时可以使用的元字符和变量。

## 创建、复制、删除和移动文件

Unix支持与文件相关的命令，例如`touch`、`cp`和`rm`，它们分别用于创建、复制和删除文件。以下小节将说明如何使用这些便捷命令。

### 创建文件

`touch`命令使你能够创建一个空文件。例如，以下命令演示了如何创建一个名为`abc`的空文件：

```
touch abc
```

如果你执行命令`ls -l abc`，你会看到类似这样的输出：

```
-rw-r--r--  1 owner staff 0 Jul 2 16:39 abc
```

### 复制文件

你可以使用以下命令将文件`abc`（或任何其他文件）复制为`abc2`：

```
cp abc abc2
```

`cp`命令提供了几个选项，包括：

- `-a` 归档标志（用于复制整个目录树）
- `-u` 更新标志（防止覆盖同名的较新文件）
- `-r` 和 `-R` 递归标志

`-r`选项对于将目录中的文件和所有子目录复制到另一个目录很有用。例如，以下命令将`$HOME/abc`中的文件和子目录（如果有的话）复制到目录`$HOME/def`：

```
cd $HOME/abc
cp -r . ../def
```

### 使用命令替换复制文件

清单2.1展示了`CommandSubstCopy.sh`的内容，说明了如何使用一对反引号（`` ` ``）将一组文件复制到目录中。

#### 清单2.1 CommandSubst.sh

```
mkdir textfiles
cp `ls *txt` textfiles
```

前面的这对命令在当前目录中创建一个名为`textfiles`的目录，然后将所有（位于当前目录中）后缀为`txt`的文件复制到`textfiles`子目录中。

`cp`命令不会复制任何后缀为`txt`的子目录。如果你想复制后缀为`.txt`的文件，请使用此命令：

```
cp `ls *txt` textfiles
```

另一个注意事项：如果你有一个名为`abc.txt`的目录，或其他带有`.txt`后缀的目录，那么该目录的内容将不会被复制（你会看到一条错误消息）。以下命令也无法将`abc.txt`的内容复制到子目录`textfiles`中：

```
cp `ls -R *.txt` textfiles
```

```
cp -r `ls -R *.txt` textfiles
```

你需要使用以下命令来确保子目录`abc.txt`被复制到`textfiles`中：

```
cp -r abc.txt textfiles
```

如果你想将`abc.txt`的子目录（而不是`abc.txt`目录本身）复制到`textfiles`中，请使用此命令：

```
cp -r abc.txt/* textfiles
```

### 删除文件

`rm`命令用于删除文件和目录（当使用`-r`选项调用时）。例如，使用`rm`命令删除文件`abc`：

```
rm abc
```

`rm`命令有一些有用的选项，如`-r`、`-f`和`-i`，它们分别代表递归、强制和交互式。

你可以使用以下命令删除当前目录及其所有子目录的内容：

```
rm -rf *
```

> **注意** 使用`rm -rf *`时要格外小心，以免无意中删除了机器上错误的文件树。

`-i`选项在你希望在删除文件前得到提示时很有用。在删除一组文件之前，使用`ls`命令预览你打算用`rm`命令删除的文件。例如，运行此命令：

```
ls *.sh
```

前面的命令会显示你将要删除的文件，当你运行此命令时：

```
rm *.sh
```

稍后，你将使用命令替换，它将一个命令的输出重定向为另一个命令的输入。作为一个简单的预览，以下命令删除在文件`remove_list.txt`中列出的文件：

```
rm `cat remove_list.txt`
```

如果你有可能需要一些你打算删除的文件，你可以创建一个目录并将这些文件移动到该目录中，如下所示：

```
mkdir $HOME/backup-shell-scripts
mkdir *sh $HOME/backup-shell-scripts
```

### 移动文件

`mv`命令相当于`cp`和`rm`的组合。你可以使用此命令将多个文件移动到一个目录，甚至重命名一个目录。在非交互式脚本中使用时，`mv`支持`-f`（强制）选项以绕过用户输入。当一个目录被移动到一个已存在的目录时，它将成为目标目录的子目录。

## BASENAME、DIRNAME 和 FILE 命令

以下代码片段分别向你展示如何提取文件名的基本部分、目录部分和文件类型。

```
$ x="/tmp/a.b.c"
$ basename $x
a.b.c

$ a="/tmp/a.b"
$ basename $a
a.b

$ dirname $x
/tmp

$ file /bin/ls
/bin/ls: Mach-O 64-bit executable x86_64
```

## WC 命令

在第1章中，你学习了如何使用`ls`命令获取给定目录中文件的信息。你可以使用`wc`命令查看一组文件中的行数、单词数和字符数。例如，如果你在命令shell中执行命令`wc *o*.txt`，你会看到目录中所有包含字母o的文本文件的信息，类似于以下输出：

```
-rw-r--r--  1 oswaldcampesato  staff    89 Jun 18 16:50 columns4.txt
-rw-r--r--  1 oswaldcampesato  staff    89 Jun 18 16:50 columns3.txt
-rw-r--r--  1 oswaldcampesato  staff    77 Jun 18 16:50 columns2.txt
-rw-r--r--  1 oswaldcampesato  staff    64 Jun 18 16:50 columns.txt
-rw-r--r--  1 oswaldcampesato  staff   407 Jun 18 16:44 longfile2.txt
-rw-r--r--  1 oswaldcampesato  staff   408 Jun 18 16:44 longfile.txt
-rw-r--r--  1 oswaldcampesato  staff  2101 Jun 18 16:44 input-info.txt
-rw-r--r--  1 oswaldcampesato  staff  1638 Jun 18 16:44 good-info.txt
-rw-r--r--  1 oswaldcampesato  staff  2267 Jun 18 16:44 ReservedWords.txt
```

如果你运行命令`wc long*`，你会看到以字符串`long`开头的文件的信息，如下所示：

```
37      80     408 longfile.txt
3       80     407 longfile2.txt
40     160     815 total
```

你可以使用`ls -1 | wc`来统计目录中的文件数量，如下所示：

```
20      173     1420
```

shell命令`cat`、`more`、`less`、`head`和`tail`显示文件的不同部分。对于短文件，这些命令的输出可能会重叠。接下来的几个小节将提供更多关于其中一些命令的详细信息以及一些示例。

## MORE 命令和 LESS 命令

`more`命令使你能够查看文本文件内容的“页面”。按空格键前进到下一页，按回车键前进一行。`less`命令类似于`more`命令。`more`命令的一个示例如下：

```
more abc.txt
```

或者，你可以使用这种形式，但请记住它效率较低，因为涉及两个进程：

```
cat abc.txt |more
```

## HEAD 命令

`head`命令使你能够显示一组初始行，默认行数为10。例如，以下命令显示`test.txt`的前三行：

```
cat test.txt |head -3
```

以下命令也显示`test.txt`的前三行：

```
head -3 test.txt
```

你可以显示多个文件的前三行。以下命令显示文本文件`columns2.txt`、`columns3.txt`和`columns4.txt`的前三行：

```
head -3 columns[2-4].txt
```

前面命令的输出如下：

```
==> columns2.txt <==
one two
three four
one two three four

==> columns3.txt <==
123 one two
456 three four
one two three four

==> columns4.txt <==
123 ONE TWO
456 three four
ONE TWO THREE FOUR
```

以下代码片段检查`test.txt`的第一行是否包含字符串`aa`：

```
x=`cat test.txt |head -1|grep aa`
if [ "$x" != "" ]
    echo "found aa in the first line"
fi
```

`head` 命令显示文件的前 10 行，而 `tail` 命令显示文件的最后 10 行。与其向你展示输出结果（你可以从前面的列表中看到），不如让我们将 `head` 和 `tail` 命令与 `wc` 命令结合起来使用。

以下命令结合了 `head` 和 `wc` 命令：

```
head longfile.txt |wc
```

上述命令显示以下输出：

```
10       22      112
```

你也可以显示文件内容，并在每行前加上行号。例如，以下命令结合了 `cat` 和 `head` 命令：

```
cat -n longfile.txt |head -4
```

上述命令显示以下输出，以 5 个空格字符开头，为强调起见，显示了嵌入的 `^I` 字符：

```
     1^Ithe contents
     2^Iof this
     3^Ilong file
     4^Iare too long
```

## THE tail 命令

`tail` 命令使你能够显示文件末尾的一组行，默认数量为 10。例如，以下命令显示 `test.txt` 的最后三行：

```
cat test.txt |tail -3
```

以下命令也显示 `test.txt` 的最后三行：

```
tail -3 test.txt
```

你可以显示多个文件的最后三行。以下命令显示文本文件 `columns2.txt`、`columns3.txt` 和 `columns4.txt` 的最后三行：

```
tail -3 columns[2-4].txt
```

上述命令的输出如下：

```
==> columns2.txt <==
five six
one two three
four five

==> columns3.txt <==
five 123 six
one two three
four five

==> columns4.txt <==
five 123 six
one two three
four five
```

以下代码片段检查 `test.txt` 的*最后*一行是否包含字符串 `aa`：

```
x=`cat test.txt |tail -1|grep aa`
if [ "$x" != "" ]
    echo "found aa in the last line"
fi
```

以下命令显示三个值：

```
tail longfile.txt |wc
10       15       84
```

两个输出列表中的第一个数字都是 10，这确认了只显示前 10 行或最后 10 行。请注意，如果一个文件包含 10 行或更少，那么 `head`、`tail`、`cat` 和 `more` 的输出是相同的。

你可以更改在 `head` 命令或 `tail` 命令输出中想要查看的行数。例如，此命令显示三行：

```
$ head -3 longfile.txt
the contents
of this
long file
```

下一个命令显示最后三行：

```
$ tail -3 longfile.txt
and Bourne shell
```

请注意，前面的一对空行是 `longfile.txt` 的最后两行。

带有 `-f` 选项的 `tail` 命令在你有一个长时间运行的进程将输出重定向到文件时非常有用。例如，假设你从主目录调用此命令：

```
find . -print |xargs grep -I abc >/tmp/abc &
```

调用以下命令以在文件 `/tmp/abc` 更新时查看其内容：

```
tail -f /tmp/abc
```

## 文件比较命令

有几个命令用于比较文本文件，例如 `cmp` 命令和 `diff` 命令。

`cmp` 命令是 `diff` 命令的简化版本：`diff` 报告两个文件之间的差异，而 `cmp` 只显示它们在何处不同。

> 注意：如果比较的文件相同，`diff` 和 `cmp` 都返回退出状态 0，如果文件不同则返回 1，因此你可以在 shell 脚本中的测试结构中使用这两个命令。

`comm` 命令对于比较已排序的文件很有用：
`comm -options first-file second-file`

命令 `comm file-1 file-2` 输出三列：

- 第 1 列 = `file-1` 独有的行
- 第 2 列 = `file-2` 独有的行
- 第 3 列 = 两者共有的行

以下选项允许你抑制一列或多列的输出：

- `-1` 抑制第 1 列
- `-2` 抑制第 2 列
- `-3` 抑制第 3 列
- `-12` 同时抑制第 1 列和第 2 列，依此类推。

`comm` 命令对于比较“字典”或包含每行一个单词的已排序文本文件的单词列表很有用。

## 文件名的组成部分

`basename` 命令从文件名中“剥离”路径信息，仅打印文件名。构造 `basename $0` 是当前正在执行的脚本的名称。此功能可用于“用法”消息，例如，如果脚本在缺少参数的情况下被调用：
`echo "Usage: 'basename $0' arg1 arg2 ... argn"`

`dirname` 命令从文件名中剥离 `basename`，仅打印路径信息。

> 注意：`basename` 和 `dirname` 可以对任何任意字符串进行操作。参数不需要引用现有文件，甚至不需要是文件名。

`strings` 命令显示二进制或数据文件中的可打印字符串（如果有）。一个示例调用如下：
`strings /bin/ls`

上述命令输出的前几行如下：

```
$FreeBSD: src/bin/ls/cmp.c,v 1.12 2002/06/30 05:13:54 obrien Exp $
@(#) Copyright (c) 1989, 1993, 1994
The Regents of the University of California. All rights reserved.
$FreeBSD: src/bin/ls/ls.c,v 1.66 2002/09/21 01:28:36 wollman Exp $
$FreeBSD: src/bin/ls/print.c,v 1.57 2002/08/29 14:29:09 keramida Exp $
$FreeBSD: src/bin/ls/util.c,v 1.38 2005/06/03 11:05:58 dd Exp $ \n@(#)PROGRAM:ls  PROJECT:file_cmds-264.50.1
COLUMNS
1@ABCFGHLOPRSTUWabcdefghiklmnopqrstuvwx
bin/ls
Unix2003
```

## 处理文件权限

在前面的部分中，你使用了 `touch` 命令创建了一个空文件 `abc`，然后看到了它的长列表：
`-rw-r--r--  1 owner  staff  0 Nov  2 17:12 abc`

Unix 中的每个文件都包含三个不同用户组的权限集：所有者、组和其他用户。权限集是读、写和执行，它们在八进制（基数 8）中的值分别为 4、2 和 1。因此，每个组中文件的权限可以具有以下值：

- 0（无）
- 1（执行）
- 2（写）
- 4（读）
- 5（读和执行）
- 6（读和写）
- 7（读、写和执行）。

例如，权限为 `755` 的文件表示：

- 所有者具有读/写/执行权限
- 组具有写/执行权限
- 其他用户具有写/执行权限

你可以使用 `chmod` 命令的各种选项来更改文件的权限。

### chmod 命令

`chmod` 命令使你能够更改文件和目录的权限。八进制表示 `777` 对应于权限 `rwxrwxrwx`，它为所有三个组启用读、写和执行。八进制表示 `644` 对应于权限 `rw-r--r--`。

以下命令使“filename”对所有用户可执行：
`chmod +x filename`

请注意，以下命令仅使文件对文件的所有者可执行：
`chmod +x filename`

以下命令在“filename”权限上设置 SUID 位。（你可能不需要此选项，因此不作讨论，但你可以在网上找到详细信息）：
`chmod u+s filename`
`# 普通用户可以使用与文件所有者相同的权限执行“filename”。`
`# （这不适用于 shell 脚本。）`
`chmod 644 filename`

以下命令使“filename”对所有者可读/可写，对其他用户可读：
`chmod 444 filename`

第 4 章讨论了如何使用条件逻辑通过 shell 脚本检查（以及修改）文件权限。

### chown 命令

`chown` 命令使你能够更改文件的所有者。例如，以下命令将当前目录中后缀为“txt”的文件的所有者分配给 `dsmith`：
`chown dsmith *txt`

### chgrp 命令

`chgrp` 命令更改文件和目录的组，如下所示：
`chgrp internal *.txt`

`chown` 和 `chgrp` 命令通过 `-R` 选项支持递归。

### umask 和 ulimit 命令

每当你在 Unix 中创建一个文件时，环境变量 `umask` 包含分配给该文件的默认权限的补码（基数 8）。你可以通过在命令行键入此命令来查看 `umask` 的值，其典型值为 0022。如果你执行此值的（基数 8）补码，结果是 755。

`ulimit` 命令指定你可以在机器上创建的文件的最大大小。你将看到一个数字值或单词 `unlimited`。

## 处理目录

*目录*是一个充当容器的文件，用于存储文件名和相关信息。所有文件，无论是普通文件、特殊文件还是目录，都包含在目录中。

UNIX 使用分层结构来组织文件和目录。这种结构通常被称为*目录树*。该树有一个根节点和斜杠字符 (/)，所有其他目录都包含在其下方。任何

## 绝对目录与相对目录

你可以使用以下任意命令导航到你的主目录：

```
cd $HOME
cd ~
cd
```

请注意，在 Windows 系统中，`cd` 命令会显示当前目录（它不会导航到主目录）。

波浪号（~）始终表示主目录。如果你想进入其他用户的主目录，请使用以下命令：

```
cd ~username
```

你可以使用以下命令返回到导航到当前目录之前的位置：

```
cd -
```

## 绝对路径名与相对路径名

目录以层级结构排列，根目录（/）位于顶层。任何文件在层级结构中的位置由其完整路径名描述。路径名的元素由斜杠（/）分隔。

如果路径名是相对于根目录描述的，则它是*绝对*路径名，因此绝对路径名总是以 / 开头。以下是一些绝对路径的示例：

- /etc/passwd
- /users/oac/ml/class
- /dev/rdsk/Os5

路径名也可以相对于你当前的工作目录，即*相对*路径名。相对路径名以 ./ 开头（例如 ./myscript.sh）。

要确定你当前的目录，请使用 `pwd` 命令：

```
$ pwd
```

输出将类似于：

```
/Users/owner/Downloads
```

使用 `ls` 命令显示目录的内容：

```
$ ls /usr/bin
```

以下是上述命令的部分输出：

```
// files omitted for brevity
fg
fgrep
file
filebyproc.d
fileproviderctl
calltree
find
find2perl
find2perl5.18
findrule
findrule5.18
findrule5.28
finger
fixproc
flex
flex++
fmt
fold
fontrestore
footprint
// files omitted for brevity
```

## 创建目录

如果你在命令行上指定多个目录，`mkdir` 会创建每个目录。例如，以下命令在当前目录下创建 `docs` 和 `pub` 两个同级目录：

```
mkdir docs pub
```

将上述命令与以下命令进行比较，后者在当前目录下创建 `test` 目录及其子目录 `data`：

```
mkdir -p test/data
```

`-p` 选项会强制创建缺失的中间目录（如果存在）。

有时你需要创建一个目录，但其父目录或中间目录可能不存在。在这种情况下，`mkdir` 会发出如下错误消息：

```
$ mkdir /tmp/accounting/test
mkdir: Failed to make directory "/tmp/accounting/test";
No such file or directory
```

你可以使用 `-p` 选项来创建指定为目标目录父目录的中间目录：

```
mkdir -p $HOME/a/b/c/new-directory
```

上述命令在创建最右侧目录之前，会创建所有中间目录：

- $HOME/a
- $HOME/a/b
- $HOME/a/b/c
- $HOME/a/b/c/new-directory

## 删除目录

使用 `rm` 命令删除非空目录，使用 `rmdir` 命令删除空目录：

```
rmdir dirname1
```

你可以一次删除多个空目录，如下所示：

```
rmdir dirname1 dirname2 dirname3
```

上述命令会删除 `dirname1`、`dirname2` 和 `dirname3` 目录（如果它们是空的）。如果 `rmdir` 命令成功执行，则不会产生任何输出。

由于此目录为空，你可以使用以下命令将其删除：

```
rmdir test
```

但是，如果 `test` 目录中有文件，你可以使用以下任一命令：

```
rm -r test
```

或者你可以先删除文件，然后删除目录：

```
cd test
rm -rf *
cd ../
rmdir test
```

## 更改目录

你可以使用 `cd` 命令通过指定有效的绝对或相对路径来更改为任何目录。语法如下：

```
cd dirname
```

`dirname` 的值是目标目录的名称。例如，命令

```
cd /usr/local/bin
```

将更改为 `/usr/local/bin` 目录。

你可以使用绝对路径（如上例所示）或相对路径来更改目录。例如，你可以通过以下相对路径从当前目录切换到 `/usr/home/jsmith` 目录：

```
cd ../../home/jsmith
```

文件系统是一个分层的树状系统；因此，你可以通过双点（"../"）语法导航到父目录。你也可以导航到当前目录的父目录的父目录（如果还有更多祖先目录，甚至可以更高），如上例所示。

## 重命名目录

`mv`（移动）命令也可用于重命名目录。语法如下：

```
mv olddir newdir
```

## 使用引号字符

有三种类型的引号字符：单引号（`'`）、双引号（`"`）和反引号（`` ` ``）；所有这些引号都成对出现（`'`、`"` 或 `` ` ``），并且不能混合使用（例如，`` `abc" `` 会导致错误）。

单引号阻止 shell 对参数进行“通配”或用 shell 变量的值替换参数。一对*单引号*内的字符按字面意思解释，这意味着它们的元字符含义（如果有的话）会被忽略。同样，shell 不会将对 shell 或环境变量的引用替换为被引用变量的值。

一对*双引号*内的字符按字面意思解释：它们的元字符含义（如果有的话）会被忽略。但是，shell 会将对 shell 或环境变量的引用替换为被引用变量的值。

一对*反引号*内的文本被解释为一个命令，shell 在执行命令行的其余部分之前会先执行该命令。该命令的输出会替换原始的反引号文本。

此外，当元字符前面有反斜杠（\）字符时，它将被视为字面字符。

以下示例说明了使用不同引号字符时的差异。

```
echo $PATH
```

`echo` 命令将打印 `PATH` shell 变量的值。但是，通过将参数括在单引号中，你可以获得所需的结果：

```
echo '$PATH'
```

双引号具有类似的效果。它们阻止 shell 对文件名进行通配，但允许 shell 变量的扩展。

反引号允许你执行一个命令并将其输出作为另一个命令的参数。例如，以下命令显示用户主目录中的文件数量：

```
echo My home directory contains `ls ~ | wc -l` files.
```

该命令的工作原理是首先执行包含在反引号中的命令：

```
ls ~ | wc -l
```

此命令显示用户目录中的文件数量。由于该命令包含在反引号中，其输出会替换原始的反引号文本，如下所示：

```
echo My home directory contains 22 files.
```

执行时，此命令打印输出：

```
My home directory contains 22 files.
```

## 流与重定向命令

当数字 0 前面有 "<" 符号，以及数字 1 和 2 后面有 ">" 符号时，数字 0、1 和 2 具有特殊意义。

在这种情况下，0 指标准输入，1 指标准输出，2 指标准错误。模式 `1>file1` 和 `2>file2` 允许你重定向可执行文件的输出。

此外，“目录” `/dev/null` 指空位桶，你重定向到此目录的任何内容基本上都会被丢弃。当你想要重定向可以安全忽略的错误消息时，此构造非常有用。以下是一些示例：

```
find . -print | grep "\.py$" 1>std1 2>std2
```

此外，你可以将标准错误重定向到标准输出，然后将后者重定向到单个文件，如下所示：

```
find . -print | grep "\.py$" 2>&1 1>both.txt
```

你可以通过多种方式重定向 Unix 命令的输出，如下一节所示。

## 元字符与字符类

Unix 支持元字符以及正则表达式。如果你使用过 Perl 等脚本语言，或者 JavaScript 和 Java 等语言，你肯定遇到过元字符。

Unix 支持以下元字符列表：

- `?`（匹配 0 或 1 个）：`a?` 匹配字符串 a（但不匹配 ab）
- `*`（匹配 0 个或多个）：`a*` 匹配字符串 aaa（但不匹配 baa）
- `+`（匹配 1 个或多个）：`a+` 匹配 aaa（但不匹配 baa）
- `^`（行首）：`^[a]` 匹配字符串 abc（但不匹配 bc）
- `$`（行尾）：`[c]$` 匹配字符串 abc（但不匹配 cab）
- `.`（单个点）：匹配任何字符（换行符除外）

上述元字符可用于 Unix 命令（如 `ls` 和 `sed`）、shell 脚本以及编辑器（如 `vi`）中（存在细微差别）。

### 数字与字符

以下代码片段说明了如何指定数字序列和字符串序列：

- `[0-9]` 匹配单个数字
- `[0-9][0-9]` 匹配 2 个连续数字
- `^[0-9]+$` 匹配仅由数字组成的字符串

你可以使用大写或小写字母定义类似的模式：

- `[a-z]` 匹配单个小写字母
- `[A-Z]` 匹配单个大写字母

• [a-z][A-Z] 匹配一个后跟1个大写字母的小写字母
• [a-zA-Z] 匹配任意大小写字母

## 使用“^”、“\”和“!”

“^”字符的含义取决于其在正则表达式中的上下文。例如，以下表达式匹配以数字开头的文本字符串：
^[0-9]
然而，以下表达式匹配不*以*数字开头的文本字符串：
^[^0-9]
因此，一对匹配的方括号（[]）内的“^”字符会对其右侧同样位于方括号内的表达式进行取反。
反斜杠（\）允许你“转义”元字符的含义。进一步澄清一下：点号“.”匹配单个字符，而序列“\.”则匹配点号“.”字符。其他示例如下：

- \.H.* 匹配字符串 .Hello
- H.* 匹配字符串 Hello
- H.*\. 匹配字符串 Hello.
- .ell. 匹配字符串 Hello
- .* 匹配字符串 Hello
- \..* 匹配字符串 .Hello

“!”表示取反，如下所示：
[! abc ...] 匹配除指定字符外的任何字符
[!a-z] 匹配不在指定范围内的任何字符

## 文件名与元字符

在shell将参数传递给外部命令或解释内置命令之前，它会扫描命令行中的某些特殊字符，并执行一种称为文件名“通配”的操作。你已经在前面的章节中看到了一些元字符，本节将向你展示如何将它们与 `ls` 命令一起使用。
`ls -l file1 file2 file3 file04`
然而，以下命令报告相同的信息，且输入起来快得多：
`ls -l file*`
假设你执行了以下命令：
`ls -l file?`
? 文件名元字符只能匹配单个字符。因此，`file04` 不会出现在命令的输出中。类似地，该命令只显示 `file2` 和 `file3`：
`$ ls -l file[2-3]`

文件 `file2` 和 `file3` 是唯一名称匹配指定模式的文件，该模式要求文件名的最后一个字符在2-3的范围内。

你可以在单个参数中使用多个元字符。例如，考虑以下命令：

```
ls -l file??
```

大多数命令允许你指定多个参数。如果没有文件匹配给定的参数，命令会忽略该参数。以下是另一个报告所有四个文件的命令：

```
ls -l file0* file[1-3]
```

假设一个命令有一个或多个包含一个或多个元字符的参数。如果没有任何参数匹配任何文件名，shell会将元字符原封不动地传递给程序。当程序期望一个有效的文件名时，可能会导致意外的错误。

另一个元字符可以让你轻松引用你的主目录。例如，以下命令列出用户主目录中的文件：

```
ls ~
```

## 总结

本章向你介绍了Unix操作系统以及一些Unix命令。你学习了如何使用 `cp` 命令复制文件，使用 `rm` 命令删除文件，以及使用 `mv` 命令移动文件。

接下来，你学习了如何使用 `wc` 命令统计文本文件中的行数，以及一系列Unix命令，如 `cat`、`more`、`head` 和 `tail`。此外，你还看到了如何创建和重命名目录，以及如何使用相对路径。

# 第3章

# 实用命令

本章讨论了在处理数据集时可以使用的各种Bash命令，例如分割、排序和比较数据集。你将看到在目录中查找文件的示例，然后使用Bash管道命令在这些文件中搜索字符串，该命令将一个Bash命令的输出重定向为第二个Bash命令的输入。

本章的第一部分向你展示如何合并、折叠和分割数据集。本节还向你展示如何使用 `sort` 和 `uniq` 命令分别对文件进行排序和查找文件中的唯一行。最后一部分解释了如何比较文本文件和二进制文件。

第二部分向你介绍 `find` 命令，这是一个功能强大的命令，支持许多选项。例如，你可以在当前目录或子目录中搜索文件；你可以根据文件的创建日期和最后修改日期搜索文件。一个方便的组合是将 `find` 命令的输出“管道”传输到 `xargs` 命令，以在文件中搜索特定模式。

接下来你将看到如何使用 `tr` 命令，这是一个处理许多常用文本转换的可执行文件，例如大写化或删除空白字符。此外，你将看到一个使用 `tr` 命令从数据集中删除 `^M` 控制字符的用例。

第三部分包含与压缩相关的命令，如 `cpio`、`tar` 和用于管理已压缩文件的 `bash` 命令（如 `zdiff`、`zcmp` 和 `zmore`）。

第四部分向你介绍 `IFS` 选项，该选项对于从数据集的列范围中提取数据非常有用。你还将看到如何使用 `xargs` 命令“对齐”数据集的列，使所有行具有相同数量的列。

第五部分向你展示如何创建包含按顺序执行的Bash命令的shell脚本。

## join 命令

`join` 命令允许你以有意义的方式合并两个文件，这本质上创建了一个简单的关系数据库版本。`join` 命令恰好对两个文件进行操作，但只粘贴那些具有公共标记字段（通常是数字标签）的行，并将结果写入 `stdout`。
要合并的文件应根据标记字段进行排序，以便匹配正常工作。清单3.1和清单3.2分别显示了 `1.data` 和 `2.data` 的内容。

**清单3.1：1.data**

```
100 Shoes
200 Laces
300 Socks
```

**清单3.2：2.data**

```
100 $40.00
200 $1.00
300 $2.00
```

现在启动以下命令：

```
join 1.data 2.data
File: 1.data 2.data
100 Shoes $40.00
200 Laces $1.00
300 Socks $2.00
```

## fold 命令

正如你在第1章中所知，`fold` 命令使你能够以固定的列宽显示一组行，本节包含更多示例。请注意，此命令不考虑单词之间的空格：输出以类似“报纸”风格的列显示。
以下命令显示一组每行十个字符的行：

```
x="aa bb cc d e f g h i j kk ll mm nn"
echo $x |fold -10
```

上述代码片段的输出如下：

```
aa bb cc d
e f g h i
j kk ll m
m nn
```

再举一个例子，考虑以下代码片段：

```
x="The quick brown fox jumps over the fat lazy dog. "
echo $x |fold -10
```

上述代码片段的输出如下：

```
The quick
brown fox
jumps over
the fat l
azy dog.
```

## split 命令

当你想要创建给定文件的一组子文件时，`split` 命令非常有用。默认情况下，子文件被命名为xaa、xab、...、xaz、xba、xbb、...、xbz、...、xza、xzb、...、xzz。因此，`split` 命令最多创建676个文件（=26x26）。每个文件的默认大小为1,000行。

以下代码片段说明了如何调用 `split` 命令将文件 `abc.txt` 分割成每个包含500行的文件：

```
split -l 500 one-dl-course-outline.txt
```

例如，如果文件 `abc.txt` 包含501到1,000行，那么前面的命令将创建以下一对文件：

```
xaa
xab
```

你还可以为创建的文件指定文件前缀，如下所示：

```
split -l 500 one-dl-course-outline.txt shorter
```

前面的命令创建以下一对文件：

```
shorterxaa
shorterxab
```

## sort 命令

`sort` 命令对文本文件中的行进行排序。例如，假设文本文件 `test2.txt` 包含以下行：

```
aa
cc
bb
```

以下简单示例对 `test2.txt` 中的行进行排序：

```
cat test2.txt |sort
```

上述代码片段的输出如下：

```
aa
bb
cc
```

`sort` 命令默认按字母顺序排列文本行。`sort` 命令的一些选项如下：

| 选项 | 描述 |
| :--- | :--- |
| -n | 数值排序（例如：10 排在 2 之后），忽略空格和制表符 |
| -r | 反转排序顺序 |
| -f | 将大写和小写字母一起排序 |
| +x | 排序时忽略前 x 个字段 |

`sort -r` 命令按时间倒序排列文件列表。`sort -n` 命令对数值数据进行排序，而 `sort -k` 命令则按字段排序。例如，以下命令显示目录中文件的长列表，并按文件大小升序排列：
`ls -l | sort -k 5`

输出如下：

```
total 120
-rw-r--r--  1 oswaldcampesato  staff     12 Aug 15 13:55 test.txt
-rw-r--r--  1 oswaldcampesato  staff     29 Aug 15 13:55 data2.txt
-rw-r--r--  1 oswaldcampesato  staff     35 Aug 15 13:55 names.txt
-rwxr-xr-x  1 oswaldcampesato  staff     40 Aug 15 13:55 CommandSubst.sh
-rw-r--r--  1 oswaldcampesato  staff     45 Aug 15 13:55 abc.txt
-rw-r--r--  1 oswaldcampesato  staff     64 Aug 15 13:55 columns.txt
-rw-r--r--  1 oswaldcampesato  staff     77 Aug 15 13:55 columns2.txt
-rw-r--r--  1 oswaldcampesato  staff     89 Aug 15 13:55 columns3.txt
-rw-r--r--  1 oswaldcampesato  staff     89 Aug 15 13:55 columns4.txt
-rw-r--r--  1 oswaldcampesato  staff    125 Aug 15 13:55 abc2.txt
-rw-r--r--  1 oswaldcampesato  staff    407 Aug 15 13:55 longfile2.txt
-rw-r--r--  1 oswaldcampesato  staff    408 Aug 15 13:55 longfile.txt
-rw-r--r--  1 oswaldcampesato  staff   1638 Aug 15 13:55 good-info.txt
-rw-r--r--  1 oswaldcampesato  staff   2101 Aug 15 13:55 input-info.txt
-rw-r--r--  1 oswaldcampesato  staff   2267 Aug 15 13:55 ReservedWords.txt
```

请注意，文件列表是根据第五列（显示每个文件的文件大小）进行排序的。除了对文件列表进行排序外，你还可以使用 `sort` 命令对文件内容进行排序。例如，假设文件 `abc2.txt` 包含以下内容：

```
This is line one
This is line two
This is line one
This is line three
Fourth line
Fifth line
The sixth line
The seventh line
```

以下命令对 `abc2.txt` 的内容进行排序：

```
sort abc2.txt
```

你可以对多个文件的内容进行排序，并将输出重定向到另一个文件：

```
sort outfile.txt output.txt > sortedfile.txt
```

这里展示了一个结合使用 `sort` 和 `tail` 命令的示例：

```
cat abc2.txt |sort |tail -5
```

上述命令对文件 `abc2.txt` 的内容进行排序，然后显示最后五行：

```
The sixth line
This is line one
This is line one
This is line three
This is line two
```

如你所见，上述输出包含两个重复的行。下一节将向你展示如何使用 `uniq` 命令删除重复行。

## THE uniq 命令

`uniq` 命令仅打印已排序文本文件中的唯一行，并省略重复项。举一个简单的例子，假设文件 `test3.txt` 包含以下行：

```
abc
def
abc
abc
```

以下命令显示唯一行：

```
cat test3.txt |sort | uniq
```

上述代码片段的输出如下：

```
abc
def
```

## 如何比较文件

`diff` 命令使你能够比较两个文本文件，而 `cmp` 命令则比较两个二进制文件。例如，假设文件 `output.txt` 包含以下两行：
Hello
World

假设文件 `outfile.txt` 包含以下两行：
goodbye
world

那么此命令的输出
diff output.txt outfile.txt
如下所示：
1,2c1,2
< Hello
< World
---
> goodbye
> world

请注意，`diff` 命令执行区分大小写的基于文本的比较，这意味着字符串 `Hello` 和 `hello` 是不同的。

## THE od 命令

`od` 命令显示文件的八进制转储，当你想查看通常在屏幕上不可见的嵌入式控制字符（如制表符）时，这非常有用。此命令包含许多开关，你可以通过输入 `man od` 来查看。

举一个简单的例子，假设文件 `abc.txt` 包含一行文本，其中包含以下三个字母，每对字母之间由一个 `tab` 字符（这些 `tab` 字符在此处不可见）分隔：
a	b	c

以下命令显示文件 `abc.txt` 中的 `tab` 和换行符：
cat control1.txt | od -tc

上述命令生成以下输出：
0000000	a	\t	b	\t	c	\n
0000006

在制表符的特殊情况下，另一种查看它们的方法是使用以下 `cat` 命令：
cat -t abc.txt

上述命令的输出如下：
a^Ib^Ic

在第 1 章中，你了解到 `echo` 命令会打印换行符，而 `printf` 语句则不会打印换行符（除非明确包含）。你可以用以下代码片段自行验证这一事实：

```
echo abcde | od -c
0000000   a   b   c   d   e  \n
0000006
printf abcde | od -c
0000000   a   b   c   d   e
0000005
```

## THE tr 命令

`tr` 命令是一个功能非常强大的命令，支持多种操作。例如，`tr` 命令使你能够删除数据集中多余的空白、插入空行、将单词打印在单独的行上，以及将字符从一个字符集转换为另一个字符集（即从大写转换为小写，反之亦然）。以下命令将变量 x 中的字母大写：

```
x="abc def ghi"
echo $x | tr [a-z] [A-Z]
ABC DEF GHI
```

另一种从小写转换为大写的方法：

```
cat columns4.txt | tr '[:lower:]' '[:upper:]'
```

除了大写和小写之外，你还可以在 `tr` 命令中使用以下 POSIX 字符类（其目的不言自明）：

- `alnum`：字母数字字符
- `alpha`：字母字符
- `cntrl`：控制（非打印）字符
- `digit`：数字字符
- `graph`：图形字符
- `lower`：小写字母字符
- `print`：可打印字符
- `punct`：标点字符
- `space`：空白字符
- `upper`：大写字符
- `xdigit`：十六进制字符 0-9 A-F

以下示例删除变量 x（上面已初始化）中的空格：

```
echo $x |tr -ds " " ""
abcdefghi
```

以下命令将每个单词打印在单独的行上：

```
echo "a b c" | tr -s " " "\012"
a
b
c
```

以下命令将逗号 "," 替换为换行符：

```
echo "a,b,c" | tr -s "," "\n"
a
b
c
```

以下示例将每行中的换行符替换为空格，从而产生单行输出：

```
cat test4.txt |tr '\n' ' '
```

上述命令的输出如下：

```
abc  def  abc  abc
```

以下示例删除文本文件中每行末尾的换行符。作为说明，清单 3.3 显示了 abc2.txt 的内容。

### 清单 3.3：abc2.txt

```
This is line one
This is line two
This is line three
Fourth line
Fifth line
The sixth line
The seventh line
```

以下代码片段删除文本文件 abc2.txt 中的换行符：

```
tr -d '\n' < abc2.txt
```

上述 tr 代码片段的输出如下：

```
This is line oneThis is line twoThis is line threeFourth lineFifth lineThe sixth lineThe seventh line
```

如你所见，输出中连续行之间缺少空格，我们可以用以下命令插入空格：

```
tr -s '\n' ' ' < abc2.txt
```

修改后的 tr 代码片段的输出如下：

```
This is line one This is line two This is line three Fourth line Fifth line The sixth line The seventh line
```

你可以使用此版本的 `tr` 命令将换行符替换为句点 "."：

```
tr -s '\n' '.' < abc2.txt
```

上述版本的 `tr` 代码片段的输出如下：

```
This is line one.This is line two.This is line three.Fourth line.Fifth line.The sixth line.The seventh line.
```

带有 `-s` 选项的 `tr` 命令按一对一的方式工作，这意味着序列 `.` 与序列 `.` 具有相同的效果。作为一种“预览”，我们可以通过将 `tr` 命令与 `sed` 命令（在第 5 章讨论）结合使用，在每个句点 `.` 后添加一个空格，如下所示：

```
tr -s '\n' '.' < abc2.txt | sed 's/\.\./\. /g'
```

上述命令的输出如下：

```
This is line one. This is line two. This is line three. Fourth line. Fifth line. The sixth line. The seventh line.
```

可以这样理解上述 `sed` 代码片段：“每当遇到一个‘点’，就将其替换为一个‘点’后跟一个空格，并对每个这样的出现都执行此操作。”

你还可以使用 Bash 管道符号组合多个命令。例如，以下命令对清单 3.3 的内容进行排序，检索文本的“底部”五行，检索唯一的文本行，然后将文本转换为大写字母。

```
cat abc2.txt |sort |tail -5 | uniq | tr [a-z] [A-Z]
```

以下是上述命令的输出：

```
THE SEVENTH LINE
THE SIXTH LINE
THIS IS LINE ONE
THIS IS LINE THREE
THIS IS LINE TWO
```

你还可以使用 `tr` 命令将单词的首字母转换为大写（或小写），如下所示：

```
x="pizza"
x=`echo ${x:0:1} | tr '[a-z]' '[A-Z]'`${x:1}
echo $x
```

将首字母转换为大写的稍长方法（多一行代码）如下所示：

```
x="pizza"
first=`echo $x|cut -c1|tr [a-z] [A-Z]`
second=`echo $x|cut -c2-`
echo $first$second
```

然而，上述两个代码块都有些晦涩（至少对新手而言），因此最好使用其他工具，例如 Pandas 或 RStudio 中的数据框。

如你所见，可以使用 Bash 管道符号 "|" 组合多个命令来产生所需的输出。

## 一个简单的用例

本节中的代码示例向你展示如何使用 `tr` 命令将控制字符 `^M` 替换为换行符。清单 3.4 显示了数据集 `controlm.csv` 的内容，其中包含嵌入的控制字符。

### 清单 3.4 controlm.csv

```
IDN,TEST,WEEK_MINUS1,WEEK0,WEEK1,WEEK2,WEEK3,WEEK4,
    WEEK10,WEEK12,WEEK14,WEEK15,WEEK17,WEEK18,WEEK19,
    WEEK21^M1,BASO,,1.4,,0.8,,1.2,,1.1,,2.2,,1.4^M1,BASOAB,,
    0.05,,0.04,,0.05,,0.04,,0.07,,0.05^M1,EOS,,6.1,,6.2,,7.5,,
    6.6,,7.0,,6.2^M1,EOSAB,,0.22,,0.30,,0.27,,0.25,,0.22,,
    0.21^M1,HCT,,35.0,,34.2,,34.6,,34.3,,36.2,,34.1^M1,HGB,,
    11.8,,11.1,,11.6,,11.5,,12.1,,11.3^M1,LYM,,36.7
```

清单 3.5 显示了文件 `controlm.sh` 的内容，该文件演示了如何从 `controlm.csv` 中移除控制字符。

### 清单 3.5 controlm.sh

```
inputfile="controlm.csv"
removectrlmfile="removectrlmfile"
tr -s '\r' '\n' < $inputfile > $removectrlmfile
```

为方便起见，清单 3.5 中包含一个用于输入文件的变量和一个用于输出文件的变量，但你可以通过为文件名使用硬编码值来简化清单 3.5 中的 `tr` 命令。

启动清单 3.5 中的 shell 脚本的输出如下：

```
IDN,TEST,WEEK_MINUS1,WEEK0,WEEK1,WEEK2,WEEK3,WEEK4,WEEK10,WEEK12,
WEEK14,WEEK15,WEEK17,WEEK18,WEEK19,WEEK21
1,BASO,,1.4,,0.8,,1.2,,1.1,,2.2,,1.4
1,BASOAB,,0.05,,0.04,,0.05,,0.04,,0.07,,0.05
1,EOS,,6.1,,6.2,,7.5,,6.6,,7.0,,6.2
1,EOSAB,,0.22,,0.30,,0.27,,0.25,,0.22,,0.21
```

如你所见，当前任务通过 `tr` 命令轻松解决。请注意，需要额外的数据清理来处理输出中的空字段。

你也可以使用以下命令将当前分隔符 "," 替换为不同的分隔符，例如 "|" 符号：

```
cat removectrlmfile |tr -s ',' '|' > pipedfile
```

生成的输出如下所示：

```
IDN|TEST|WEEK_MINUS1|WEEK0|WEEK1|WEEK2|WEEK3|WEEK4|WEEK10|
    WEEK12|WEEK14|WEEK15|WEEK17|WEEK18|WEEK19|WEEK21
1|BASO|1.4|0.8|1.2|1.1|2.2|1.4
1|BASOAB|0.05|0.04|0.05|0.04|0.07|0.05
1|EOS|6.1|6.2|7.5|6.6|7.0|6.2
1|EOSAB|0.22|0.30|0.27|0.25|0.22|0.21
```

如果你有一个数据集，其中多个文件包含任意顺序的多个分隔符，你可以通过 `sed` 命令将这些分隔符替换为单个分隔符，这将在第 5 章中讨论。

## find 命令

`find` 命令支持许多选项，包括一个用于打印（显示）`find` 命令返回的文件的选项，以及另一个用于删除 `find` 命令返回的文件的选项。

此外，你可以在 `find` 命令中指定逻辑运算符，如 `AND` 以及 `OR`。你还可以指定开关来查找在特定日期之前（或之后）创建、访问或修改的文件（如果有的话）。

以下是几个示例：

```
find . -print 显示所有文件（包括子目录）
find . -print |grep "abc" 显示所有名称包含字符串 abc 的文件
find . -print |grep "sh$" 显示所有名称后缀为 sh 的文件
find . -depth 2 -print 显示深度最多为 2 的所有文件（包括子目录）
```

你还可以指定与文件相关的访问时间。例如，`atime`、`ctime` 和 `mtime` 分别指文件的访问时间、创建时间和修改时间。

再举一个例子，以下命令查找所有在不到 2 天内修改过的文件并打印每个文件的记录数：

```
$ find . -mtime -2 -exec wc -l {} ;
```

你可以使用 `find` 命令删除一组文件。例如，你可以按如下方式删除当前目录树中所有后缀为 "m" 的文件：

```
find . -name "*m$" -print -exec rm {}
```

> **注意** 删除文件时要小心：运行前面的命令时不要带 `exec rm {}`，以便在删除文件之前查看文件列表。

`wget` 命令从互联网下载任何文件，这里显示了一个示例：

```
wget https://raw.githubusercontent.com/uiuc-cse/data-fa14/gh-pages/data/iris.csv
```

使用 `find` 命令查找文件和目录。此外，`-exec` 使你能够对 `find` 命令检索到的文件或目录列表执行其他 Linux 命令。这里有一个简单的例子：

```
find . -name "*.txt" -type f
```

下一个示例向你展示如何使用 `-exec` 选项从 `find` 命令复制一组文件，后面是使用 `xargs` 命令的示例：

```
mkdir /tmp/abc
find . -name "*.txt" -type f --exec cp /tmp/abc
find . -name "*.txt" -type f |xargs cp cp /tmp/abc
```

## tee 命令

`tee` 命令使你能够将输出显示到屏幕，同时将输出重定向到文件。`-a` 选项会将后续输出追加到指定文件，而不是覆盖该文件。以下是一些示例：

```
find . -print |xargs grep "sh$" | tee /tmp/blue
```

前面的代码片段将当前目录（及其任何子目录）中所有文件的列表重定向到 `xargs` 命令，然后搜索并打印所有以字符串 `sh` 结尾的行。结果显示在屏幕上，同时也被重定向到文件 `/tmp/blue`。

```
find . -print |xargs grep "^abc$" | tee -a /tmp/blue
```

前面的代码片段也将当前目录（及其任何子目录）中所有文件的列表重定向到 `xargs` 命令，然后搜索并打印所有仅包含字符串 `abc` 的行。结果显示在屏幕上，同时也被*追加*到文件 `/tmp/blue`。

## 文件压缩命令

Bash 支持各种用于压缩文件集的命令，包括 `tar`、`cpio`、`gzip` 和 `gunzip` 命令。以下小节包含如何使用这些命令的简单示例。

### tar 命令

`tar` 命令使你能够压缩目录中的一组文件、解压缩 `tar` 文件以及显示 `tar` 文件的内容。"c" 选项指定 "创建"，"f" 选项指定 "文件"，"v" 选项指定 "详细"。

例如，以下命令创建一个名为 `testing.tar` 的压缩文件，并在创建此文件时显示包含在 `testing.tar` 中的文件：

```
tar cvf testing.tar *.txt
```

压缩文件 `testing.tar` 包含当前目录中后缀为 `txt` 的文件，你将看到以下输出：

```
a apple-care.txt
a checkin-commands.txt
a iphonemeetup.txt
a kyrgyzstan.txt
a outfile.txt
a output.txt
a ssl-instructions.txt
```

以下命令提取 `tar` 文件 `testing.tar` 中的文件：

```
tar xvf testing.tar
```

以下命令在不解压缩其内容的情况下显示 `tar` 文件的内容：

```
tar tvf testing.tar
```

前面的命令显示的输出与显示长列表的 `ls -l` 命令相同。

"z" 选项使用 `gzip` 压缩。例如，以下命令创建一个名为 `testing.tar.gz` 的压缩文件：

```
tar czvf testing.tar.gz *.txt
```

### cpio 命令

`cpio` 命令在你创建 `tar` 文件后提供进一步的压缩。例如，以下命令创建文件 `archive.cpio`：

```
ls file1 file2 file3 | cpio -ov > archive.cpio
```

"-o" 选项指定输出文件，"-v" 选项指定详细模式，这意味着文件在放入归档文件时会显示出来。"-i" 选项指定输入，"-d" 选项指定 "显示"。

你可以将其他命令（如 `find` 命令）与 `cpio` 命令结合使用，这里有一个例子：

```
find . -name ".sh" | cpio -ov > shell-scripts.cpio
```

你可以使用以下命令显示文件 `archive.cpio` 的内容：

```
cpio -id < archive.cpio
```

前面命令的输出如下：

```
file1
file2
file3
1 block
```

### gzip 和 gunzip 命令

`gzip` 命令创建一个压缩文件。例如，以下命令创建压缩文件 `filename.gz`：

```
gzip filename
```

使用 `gunzip` 命令解压 `filename.gz` 压缩文件的内容：
`gunzip filename.gz`

你可以使用以下方法创建 *gzip 压缩包*（即通过 gzip 技术压缩的归档文件）：
*方法一：*
`tar -czvf archive.tar.gz [FILES]`
*方法二：*
`tar -cavf archive.tar.gz [FILES]`

`-a` 选项指定应根据文件扩展名自动检测压缩格式。

## bunzip2 命令

`bunzip2` 工具使用的压缩技术类似于 `gunzip2`，但 `bunzip2` 通常比 `gzip` 生成更小（压缩率更高）的文件。它包含在所有 Linux 发行版中。要使用 `bzip2` 进行压缩，请使用以下命令：
`bzip2 filename`
`ls`
`filename.bz2`

## zip 命令

`zip` 命令是另一个用于创建 zip 文件的工具。第一个参数是 zip 文件的名称，后面跟着一个或多个文件名。

例如，如果你有名为 `file1`、`file2` 和 `file3` 的文件，那么以下命令将创建包含这三个文件的 `file.zip` 文件：
`zip file.zip file1 file2 file3`

此命令创建一个 zip 文件，其中包含当前目录中的所有 `txt` 文件：
`zip sample2.zip *.txt`

或者，你可以使用 Java `jar` 命令：
`jar cvf sample3.zip *.txt`

`unzip` 命令将解压 zip 文件的内容，如下所示：
`unzip sample1.zip`

或者，你可以使用 Java `jar` 命令解压 zip 文件：
`jar xvf sample3.zip`

`zip` 命令具有有用的选项（例如 `-x` 用于排除文件），你可以在在线教程中找到更多信息。

## 处理 zip 文件和 bz 文件的命令

有各种命令用于处理 zip 文件，包括 `zdiff`、`zcmp`、`zmore`、`zless`、`zcat`、`zipgrep`、`zipsplit`、`zipinfo`、`zgrep`、`zfgrep` 和 `zegrep`。

从这些命令中移除开头的 z 或 zip，即可获得对应的“常规”Bash 命令。

例如，`zcat` 命令是 `cat` 命令的对应命令，因此你可以显示 .gz 文件中的文件内容，而无需手动提取该文件，也无需修改 .gz 文件的内容。以下是一个名为 test.gz 的文件示例，其中包含两行文本：

```
zcat test.gz
```

上述命令的输出如下：

```
A test file
# file test contains a line “A test file”
```

另一组用于处理 bz 文件的工具包括 `bzcat`、`bzcmp`、`bzdiff`、`bzegrep`、`bzfgrep`、`bzgrep`、`bzless` 和 `bzmore`。请阅读在线文档以了解有关这些命令的更多信息。

## 内部字段分隔符 (IFS)

内部字段分隔符是 shell 脚本中的一个重要概念，在处理文本数据时非常有用。内部字段分隔符 (IFS) 是一个存储分隔符的环境变量。IFS 是运行中的 shell 环境使用的默认分隔符字符串。

考虑我们需要遍历字符串中的单词或逗号分隔值 (CSV) 的情况。在第一种情况下，我们将使用 `IFS=" "`，在第二种情况下，我们将使用 `IFS=","`。假设 shell 变量 `data` 定义如下：

```
data="name,sex,rollno,location"
```

要将 `data` 的每个元素读入变量，我们可以使用 IFS，如下所示：

```
oldIFS=$IFS
IFS=, now,
for item in $data;
do
  echo Item: $item
done
IFS=$oldIFS
```

下一节包含一个代码示例，该示例依赖于 IFS 的值从数据集中正确提取数据。

## 从数据集中提取指定列范围的数据

清单 3.6 显示了数据集 `datacolumns1.txt` 的内容，清单 3.7 显示了 shell 脚本 `datacolumns1.sh` 的内容，该脚本演示了如何从清单 3.6 的数据集中提取指定列范围的数据。

### 清单 3.6 datacolumns1.txt

```
#23456789012345678901234567890
 1000     Jane      Edwards
 2000     Tom       Smith
 3000     Dave      Del Ray
```

### 清单 3.7 datacolumns1.sh

```
# empid: 03-09
# fname: 11-20
# lname: 21-30
IFS=' '
inputfile="datacolumns1.txt"

while read line
do
    pound="`echo $line |grep '^# '`"

    if [ x"$pound" == x"" ]
    then
        echo "line: $line"
        empid=`echo "$line" |cut -c3-9`
        echo "empid: $empid"

        fname=`echo "$line" |cut -c11-19`
        echo "fname: $fname"

        lname=`echo "$line" |cut -c21-29`
        echo "lname: $lname"
        echo "----------------"
    fi
done < $inputfile
```

清单 3.7 将 IFS 的值设置为空字符串，这是此 shell 脚本正常工作所必需的（尝试在不设置 IFS 的情况下运行此脚本，看看会发生什么）。此脚本的主体包含一个循环，该循环从名为 datacolumns1.txt 的输入文件中读取每一行，并在行不以 "#" 字符开头时将 pound 变量设置为 ""，或者在行以 "#" 字符开头时将 pound 变量设置为整行。这是一种基于行首字符进行“过滤”的简单技术。

if 语句对不以 "#" 字符开头的行执行，并且变量 empid、fname 和 lname 分别初始化为第 3 至 9 列、第 11 至 19 列和第 21 至 29 列的字符。每次初始化这三个变量时，都会打印它们的值。如你所见，这些变量是通过 echo 命令和 cut 命令的组合初始化的，并且需要 IFS 的值来确保 echo 命令不会删除空格。清单 3.7 的输出如下：

```
line:   1000    Jane        Edwards
empid: 1000
fname: Jane
lname: Edwards
------------------
line:   2000    Tom         Smith
empid: 2000
fname: Tom
lname: Smith
------------------
line:   3000    Dave        Del Ray
empid: 3000
fname: Dave
lname: Del Ray
------------------
```

## 处理数据集中不均匀的行

清单 3.8 显示了数据集 uneven.txt 的内容，该数据集包含具有不同列数的行。清单 3.9 显示了 Bash 脚本 uneven.sh 的内容，该脚本演示了如何生成行具有相同列数的数据集。

**清单 3.8: uneven.txt**

```
abc1 abc2 abc3 abc4
abc5 abc6
abc1 abc2 abc3 abc4
abc5 abc6
```

**清单 3.9: uneven.sh**

```
inputfile="uneven.txt"
outputfile="even2.txt"

# ==> four fields per line

#method #1: four fields per line
cat $inputfile | xargs -n 4 >$outputfile

#method #2: two equal rows
#xargs -L 2 <$inputfile > $outputfile

echo "input file:"
cat $inputfile

echo "output file:"
cat $outputfile
```

清单 3.9 包含两种重新对齐输入文件的技术，使输出的每一行都显示四列。这两种技术都涉及 `xargs` 命令（这是 `xargs` 命令的一个有趣用法）。运行清单 3.9 中的代码，你将看到以下输出：

```
abc1 abc2 abc3 abc4
abc5 abc6 abc1 abc2
abc3 abc4 abc5 abc6
```

## alias 命令

`alias` 命令使你能够定义快捷命令，如下所示：

```
alias lt='ls -lt'
alias ltr='ls -ltr'
alias ltrl='ls -ltrl'
alias ltm='ls -lt|more'
alias ltrm='ls -ltr|more'
alias latr='ls -latr'
alias ltr8='ls -ltr|tail -8'
alias ltd='ls -lt|grep "^d"'
alias ltdr='ls -ltr|grep "^d"'
alias mtd='ls -lt|grep "^d"'
alias ltdm='ls -lt|grep "^d"|more'
```

前面的别名列表只是你可以定义的别名类型的一个示例，以便从命令行执行自定义命令。

## 总结

本章向你展示了如何使用一些有用且通用的 Bash 命令的示例。首先，你了解了 Bash 命令 `join`、`fold`、`split`、`sort` 和 `uniq`。接下来，你了解了 `find` 命令和 `xargs` 命令。你还了解了使用 `tr` 命令的各种方法，这是本章“用例”的一部分。

然后你看到了一些与压缩相关的命令，例如 `cpio` 和 `tar`，它们帮助你创建新的压缩文件，也帮助你检查压缩文件的内容。此外，你还了解了提取列范围数据的方法，以及 `IFS` 选项的实用性。

## 第四章

## 条件逻辑与循环

本章将向你介绍 Bash 中的数组、用户输入、关系与字符串运算符、条件逻辑以及各种类型的循环。此外，本章还通过多种代码示例来说明所介绍的 Bash 特性。

本章第一部分介绍算术运算和运算符，以及数组和变量的使用。你还将学习如何在 Bash 中处理字符串。

本章第二部分解释如何提示用户输入，以及用于测试变量、文件和目录的运算符。本节将向你介绍使用 `if/elif` 语句的条件逻辑。

第三部分讨论 `case/esac` 语句、算术运算符和比较运算，以及如何在 shell 脚本中处理字符串。第四部分介绍 `for` 循环、`while` 循环和 `until` 循环。你还将学习如何创建用户自定义函数，以及如何创建选项菜单。

## 算术运算和运算符

POSIX shell 中的算术运算使用 `$` 和双括号执行，如下所示：
`echo "$(($num1+$num2))"`

你可以使用命令替换将结果赋值给变量：
`num1=3`
`num2=5`
`x='echo "$(($num1+$num2))"'`

另一种选择是使用 `expr` 命令，如下所示：
`expr $num1 + $num2`

`expr` 命令支持算术运算，如下例所示，该示例将两个数字相加：

```sh
#!/bin/sh
sum=`expr 2 + 2`
echo "The sum: $sum"
```

上面的代码块生成以下结果：
The sum: 4

运算符和表达式之间需要空格（因此 2+2 是错误的），并且表达式必须位于反引号字符内（也称为“倒引号”）。

Bash shell 还通过运算符 +、-、* 和 / 分别支持加法、减法、乘法和除法算术运算。以下示例说明了这些运算。

```sh
x=15
y=3

sum=`expr $x + $y`
diff=`expr $x - $y`
prod=`expr $x \* $y`
div=`expr $x / $y`

echo "sum = $sum"
echo "difference = $diff"
echo "product = $prod"
echo "quotient = $div"
```

其他运算符包括取模 (%)、相等 (==) 和不相等 (!=)。以下是一些示例（假设 x 和 y 具有数值）：

- `expr $x % $y` 等于 0。
- [ $x == $y ] 返回 false。
- [ $x != $y ] 返回 true。

请注意上述表达式中必需的空格。所有算术计算都使用长整数完成。另一点需要记住：在脚本中，$(()) 可以避免使用 `expr` 命令时发生的 fork/execute 操作。

## 数组操作

数组在许多编程语言中可用，在 Bash 中也可用。请注意，一维数组在数学中称为向量，二维数组称为矩阵；然而，几乎所有在线代码示例在 shell 脚本中都使用术语“数组”。Bash 中的语法与其他编程语言差异很大，因此值得使用几个示例来探索其行为。

### 清单 4.1：Array1.sh

```sh
# 初始化 names 数组
names[0]="john"
names[1]="nancy"
names[2]="jane"
names[3]="steve"
names[4]="bob"

# 显示第一个和第二个条目
echo "First Index: ${names[0]}"
echo "Second Index: ${names[1]}"
```

清单 4.1 定义了 names 数组，该数组用五个字符串初始化，从索引 0 到索引 4。两个 echo 语句显示 names 数组中的第一个和第二个元素，分别位于索引 0 和 1。清单 4.1 的输出如下：
First Index: john
Second Index: nancy

如果你需要访问数组中的所有项目，可以使用以下任一代码片段：
`${array_name[*]}`
`${array_name[@]}`

### 清单 4.2：loadarray.sh

```sh
#!/bin/bash
numbers="1 2 3 4 5 6 7 8 9 10"
array1=( `echo "$numbers"` )
total1=0
total2=0

for num in "${array1[@]}"
do
  #echo "array item: $num"
  total1+=$num
  let total2+=$num
done

echo "Total1: $total1"
echo "Total2: $total2"
```

清单 4.2 定义了一个字符串变量 `numbers`，其中包含从 1 到 10 的数字。`array1` 变量通过一对反引号内的 `echo` 语句用 numbers 数组的所有值初始化。

接下来，两个数值变量 `total1` 和 `total2` 被初始化为 0，然后是一个循环，用于计算 `array1` 变量中所有数字的总和。最后一对 `echo` 语句显示结果。启动清单 4.2 中的 shell 脚本，输出如下：

```
Total1: 012345678910
Total2: 55
```

如你所见，`total1` 是将 numbers 数组的元素追加成单个字符串的结果，而 `total2` 是 numbers 数组元素的数值总和。这种差异是由于循环中的 `let` 关键字造成的。

### 清单 4.3：updated-array.sh

```sh
array=("I" "love" "deep" "dish" "pizza")

#第一个数组元素：
echo ${array[0]}

#所有数组元素：
echo ${array[@]}

#所有数组索引：
echo ${!array[@]}

#删除索引 3 处的数组元素：
unset array[3]

#添加索引为 1234 的新数组元素：
array[1234]="in Chicago"

#所有数组元素：
echo ${array[@]}
```

启动清单 4.3 中的代码，你将看到以下输出：

```
I
I love deep dish pizza
0 1 2 3 4
I love deep pizza in Chicago
```

数组使你能够将相关的数据元素“分组”为行，然后每行包含逻辑相关的数据值。作为一个简单的例子，以下数组为客户定义了三个字段（显然不是完整的字段集）：

```
cust[0] = name
cust[1] = Address
cust[2] = phone number
```

### 清单 4.4：fruits-array1.sh

```sh
#!/bin/bash

# 方法 #1：
fruits[0]="apple"
fruits[1]="banana"
fruits[2]="cherry"
fruits[3]="orange"
fruits[4]="pear"
echo "first fruit: ${fruits[0]}"

# 方法 #2：
declare -a fruits2=(apple banana cherry orange pear)
echo "first fruit: ${fruits2[0]}"

# 元素范围：
echo "last two: ${fruits[@]:3:2}"

# 元素的子字符串：
echo "substring: ${fruits[1]:0:3}"

arrlength=${#fruits[@]}
echo "length: ${#fruits[@]}"
```

启动清单 4.4 中的代码，你将看到以下输出：

```
first fruit: apple
first fruit: apple
last two: orange pear
substring: ban
length: 5
```

## 数组与文本文件

文本文件可以包含不同的分隔符，例如 CSV（逗号分隔值）文件和 TSV（制表符分隔值）文件。其他分隔符包括冒号“:”、管道“|”符号等。分隔符称为 IFS（内部字段分隔符）。

在 Bash 中，你可以使用外部文件（如文本文件和 CSV 文件）中的数据填充数组。清单 4.5 显示了 names.txt 的内容，清单 4.6 显示了 array-from-file.sh 的内容，其中包含一个 for 循环，用于遍历一个数组的元素，该数组的初始值基于 names.txt 的内容。

### 清单 4.5：names.txt

```
Jane Smith
John Jones
Dave Edwards
```

### 清单 4.6：array-from-file.sh

```sh
#!/bin/bash

names="names.txt"
contents1=( `echo "$names"` )

echo "First loop:"
for w in "${contents1[@]}"
do
    echo "$w"
done

IFS=""
names="names.txt"
contents1=( `echo "$names"` )

echo "Second loop:"
for w in "${contents1[@]}"
do
    echo "$w"
done
```

清单 4.6 使用 cat 命令的命令替换初始化数组变量 contents1，然后是一个循环，显示数组 contents1 的元素。第二个循环与第一个循环的代码相同，但这次 IFS 的值等于“”，其效果是使用换行符作为分隔符，每行一个数据元素。启动清单 4.6 中的代码，你将看到以下输出：
First loop:
JaneSmith
John
Jones
Dave
Edwards
第二轮循环：
Jane Smith
John Jones
Dave Edwards

清单 4.7 展示了 `array-function.sh` 的内容，该脚本演示了如何初始化一个数组，然后在一个用户自定义函数中显示其内容。

## 清单 4.7：array-function.sh

```bash
#!/bin/bash

# 本脚本后续代码的紧凑版本：
#items() { for line in "${@}" ; do printf "%s\n" "${line}" ; done ; }
#aa=( 7 -4 -e ) ; items "${aa[@]}"

items() {
  for line in "${@}"
  do
    printf "%s\n" "${line}"
  done
}

arr=( 123 -abc 'my data' )
items "${arr[@]}"
```

清单 4.7 包含 `items()` 函数，该函数显示在调用此函数之前初始化的 `arr` 数组的内容。输出如下：
123
-abc
my data

清单 4.8 展示了 `array-loops1.sh` 的内容，该脚本演示了如何确定已初始化数组的长度，然后通过循环显示其内容。

## 清单 4.8：array-loops1.sh

```bash
#!/bin/bash

fruits[0]="apple"
fruits[1]="banana"
fruits[2]="cherry"
fruits[3]="orange"
fruits[4]="pear"

# 数组长度：
arrlength=${#fruits[@]}
echo "length: ${#fruits[@]}"

# 通过循环打印每个元素：
for (( i=1; i<${arrlength}+1; i++ ));
do
    echo "element $i of ${arrlength} : " ${fruits[$i-1]}
done
```

清单 4.8 包含用于初始化数组并显示其值的简单代码。运行清单 4.8 中的代码，你将看到以下输出：

```
length: 5
element 1 of 5 :  apple
element 2 of 5 :  banana
element 3 of 5 :  cherry
element 4 of 5 :  orange
element 5 of 5 :  pear
```

# 使用变量

前面的代码示例包含了 Bash 中变量的例子，本节将向你展示如何为变量赋值。请始终记住，Bash 变量*不*包含任何类型相关信息，这意味着在将数字或字符串赋值给变量时不作区分（类似于 JavaScript）。

## 为变量赋值

本节包含一些使用双引号和单引号为变量赋值的简单示例：

```bash
x="abc"
y="123"
echo "x = $x and y = ${y}"
echo "xy = $x$y"
echo "double and single quotes: $x" '$x'
```

前面的代码块产生以下输出：

```
x = abc and y = 123
xy = abc123
double and single quotes: abc $x
```

确保不要在变量及其值之间插入任何空格。例如，如果你输入以下命令：
`z = "abc"`

你将看到以下输出：
`-bash: z: command not found`

但是，你*可以*在 `echo` 命令中的文本字符串和变量之间插入空格，正如你在前面的代码块中看到的那样。

清单 4.10 展示了 `variable-operations.sh` 的内容，该脚本演示了如何用不同的值更新变量。

## 清单 4.10：variable-operations.sh

```bash
#myvar 的长度：
myvar=123456789101112
echo ${#myvar}

#打印 myvar 的最后 5 个字符：
echo ${myvar: -5}

#如果 myvar 未被赋值，则为 10
echo ${myvar:-10}

#myvar 的最后 10 个符号
echo ${myvar: -10}

#用 echo 替换部分字符串：
echo ${myvar//123/999}

#将整数 a 加到 b 并赋值给 c：
a=5
b=7
c=$((a+b))
echo "a: $a b: $b c: $c"

#错误：
#c='expr $a + $b'
#错误：
#c='echo "$a+$b"|bc'
```

运行清单 4.10 中的代码，你将看到以下输出：
`15`
`01112`
`123456789101112`
`6789101112`
`999456789101112`
`a: 5 b: 7 c: 12`

# 使用字符串和数字的运算符

Bash 提供了一组用于比较字符串值和数值的运算符，本节将使用简单的代码片段讨论其中一些。

在表达式中使用 `==` 进行字符串比较，使用 `=` 为变量赋值：
`[ $a == $b ]`

使用 `-eq` 进行数值比较：
`[ $a -eq $b ]`

使用 `-gt`（大于）进行数值比较：
`[ $a -gt 12 ]`

使用 `-lt`（小于）进行数值比较：
`[ $b -le 12 ]`

使用 `==` 和元字符测试字符串是否以 abc 开头：
`[[ $string == abc* ]]`

使用 `==`、元字符和引号测试是否完全匹配：
`[[ $string == "abc*" ]]`

使用 `^` 和 `|` 符号查找以 ab 或 xy 开头的用户名列表：
`egrep "^ab|^xy" /etc/passwd|cut -d: -f1`

以下代码块将两个整数相加：
```bash
x1=1
x2=2
let x3=$x1+$x2
echo $x3
```

前面代码块的输出如下：
`3`

如果你在前面的代码块中省略 `let` 这个词，输出将是 `1=2` 而不是 `3`。
以下代码片段为变量赋值，然后引用其值：
`name=John && echo "My name is $name"`
`My name is John`

显示给定字符串变量的子字符串，如下所示：
```bash
myvar="Hello everyone I am machine learning engineer"
echo ${myvar:8:6}
```
`eryone`

注意，`8` 指定起始位置，`6` 指定子字符串的长度。
这里有一组有趣的表达式：

```bash
myvar="code:555:777:/usr/bin":
echo "expression1:"
echo ${myvar#*:*:*:}
echo
echo "expression2:"
echo ${myvar#*:*:}
echo
echo "expression3:"
echo ${myvar%*:*:*:}
```

前面代码块的输出如下：

```
expression1:
/usr/bin:

expression2:
777:/usr/bin:

expression3:
code
```

# 用于用户输入的 read 命令

以下语句将从标准输入读取 "n" 个字符到变量 variable_name 中：

```bash
read -n number_of_chars variable_name
```

以下代码块从命令行的用户输入中读取指定字符数的字符串：

```bash
read -n 1 var
echo "result1: $var"

read -n 2 var
echo "result2: $var"

read -n 3 var
echo "result3: $var"
```

前面代码块的示例输出如下：

```
aresult1: a
abresult2: ab
abcresult3: abc
```

# 用于变量、文件和目录的 test 命令

`test` 命令支持许多用于测试文件、字符串和数字的选项，如下所示：

- `-d file` 指定的文件存在且是一个目录。
- `-e file` 指定的文件存在。
- `-r file` 指定的文件存在且可读。
- `-s file` 指定的文件存在且大小非零。
- `-w file` 指定的文件存在且可写。
- `-x file` 指定的文件存在且可执行。
- `-L file` 指定的文件存在且是一个符号链接。
- `f1 -nt f2`：文件 `f1` 比文件 `f2` 新。
- `f1 -ot f2`：文件 `f1` 比文件 `f2` 旧。
- `-n s1`：字符串 `s1` 的长度非零。
- `-z s1`：字符串 `s1` 的长度为零。
- `s1 = s2`：字符串 `s1` 与字符串 `s2` 相同。
- `s1 != s2`：字符串 `s1` 与字符串 `s2` 不同。
- `n1 -eq n2`：整数 `n1` 等于整数 `n2`。
- `n1 -ge n2`：整数 `n1` 大于或等于整数 `n2`。
- `n1 -gt n2`：整数 `n1` 大于整数 `n2`。
- `n1 -le n2`：整数 `n1` 小于整数 `n2`。
- `n1 -lt n2`：整数 `n1` 小于或等于整数 `n2`。
- `n1 -ne n2`：整数 `n1` 不等于整数 `n2`。
- `!` 非运算符，它反转后续条件的值。
- `-a` 与运算符，它连接两个条件。两个条件都必须为真，整体结果才为真。
- `-o` 或运算符，它连接两个条件。如果任一条件为真，整体结果就为真。
- `\( ... \)` 你可以通过将表达式括在 `\(` 和 `\)` 内，在 test 命令中对它们进行分组。

Bash 支持以下类型的运算符：

- 算术运算符
- 关系运算符
- 布尔运算符
- 字符串运算符
- 文件测试运算符

以下小节包含说明上述每种运算符类型的示例。

## 关系运算符

Bash 支持特定于数值的关系运算符：除非其值是数字，否则它们对字符串值无法正确工作。例如，以下运算符确定一个量是否在 5 和 15 之间，以及在 "5" 和 "15" 之间，但不在 "five" 和 "fifteen" 之间。假设在以下示例中，变量 a 等于 5，变量 b 等于 15：

- `$a -eq $b` 确定 `$a` 和 `$b` 是否相等。
- `$a -ne $b` 确定 `$a` 和 `$b` 是否不相等。
- `$a -gt $b` 确定 `$a` 是否大于 `$b`。
- `$a -lt $b` 确定 `$a` 是否小于 `$b`。
- `$a -ge $b` 确定 `$a` 是否大于或等于 `$b`。
- `$a -le $b` 确定 `$a` 是否小于或等于 `$b`。

注意，前面的表达式写在一对方括号内，两边都有空格，例如 `[ $a -eq $b ]`。

## 布尔运算符

Bash 支持几种布尔运算符。假设在以下示例中，变量 a 等于 5，变量 b 等于 15。

`[ ! false ]` 为真。

`-o` 标志用于逻辑或，如果至少一个操作数为真，则结果为真：

`[ $a -lt 20 -o $b -gt 100 ]` 如果任一操作数为真，则为真。

`-a` 标志是逻辑与，仅当所有操作数都为真时才为真：

`[ $a -lt 20 -a $b -gt 100 ]` 仅当两个操作数都为真时才为真。

## 字符串运算符

Bash shell 支持各种与字符串相关的运算符。例如，假设变量 a 等于 "abc"，变量 b 等于 "efg"。那么，

- `[ $a = $b ]` 为假。
- `[ $a != $b ]` 为真。
- `[ -z $a ]` 为假，因为 `$a` 的长度非零。
- `[ -n $a ]` 为真，因为 `$a` 的长度非零。
- `[ $a ]` 为假，因为 `$a` 是一个非空字符串。

## 文件测试运算符

Bash 支持用于测试文件各种属性的运算符。例如，假设变量 file 等于 "test"，它匹配一个现有文件名，其大小为 100 字节，并具有读、写和执行权限：

- `if [ -b file ]` 检查文件是否是块特殊文件。
- `if [ -c file ]` 检查文件是否是字符特殊文件。

## 使用 if/else 语句进行条件逻辑

以下示例向您展示如何在 `if/else/elif` 语句中使用 `-lt`：

```
x=25
if [ $x -lt 30 ]
then
    echo "x is less than 30"
else
    echo "x is at least 30"
fi
```

前面的代码块演示了如何使用 `if/else` 条件逻辑，其输出完全符合您的预期。清单 4.11 显示了 shell 脚本 `testvars.sh` 的内容，该脚本检查变量 `x` 是否已定义。

### 清单 4.11：testvars.sh

```
x="abc"

if [ -n "$x" ]
then
    echo "x is defined: $x"
else
    echo "x is not defined"
fi
```

清单 4.11 将 `x` 初始化为值 `abc`，然后使用 `-n` 选项执行 `if/else` 逻辑，以确定 `x` 是否包含值。清单 4.11 的输出如下所示：

```
x is defined: abc
```

清单 4.12 显示了 shell 脚本 `testvars2.sh` 的内容，该脚本检查变量 `y` 是否未定义。

### 清单 4.12：testvars2.sh

```
x="abc"

if [ -z "$y" ]
then
    y="def"
    echo "y is defined: $y"
else
    echo "y is defined: $y"
fi
```

清单 4.12 将 `x` 初始化为值 `abc`，然后使用 `-z` 选项执行 `if/else` 逻辑，以确定 `y` 是否未初始化：如果是，则将 `y` 初始化为值 `def` 并打印其值。否则，打印 `y` 的现有值。清单 4.12 的输出如下所示：

```
y is defined: def
```

## case/esac 语句

case 语句允许您测试各种条件，这些条件可以包含元字符。一个常见的场景涉及测试用户输入：您可以检查用户输入的字符串是否以大写或小写的 "n"（表示否）以及 "y"（表示是）开头。

清单 4.13 显示了 `case1.sh` 的内容，该脚本在 case/esac 语句中检查各种条件。

### 清单 4.13：case1.sh

```
x="abc"

case $x in
    a) echo "x is an a" ;;
    c) echo "x is a c" ;;
    a*) echo "x starts with a" ;;
    *) echo "no matches occurred" ;;
esac
```

清单 4.13 将 `x` 初始化为值 `abc`，然后使用 case 语句将 `x` 的值与 `a` 和 `c` 进行比较，两者都不为真。接下来，case 语句将 `x` 的值与以字母 `a` 开头的正则表达式进行比较，这确实与变量 `x` 的内容匹配。清单 4.13 的输出如下所示：

```
x starts with a
```

清单 4.14 向您展示如何提示用户输入字符串，然后通过 case/esac 语句处理该输入。

### 清单 4.14：UserInfo.sh

```
echo -n "Please enter your first name: "
read fname
echo -n "Please enter your last name: "
read lname
echo -n "Please enter your city: "
read city

fullname="$fname $lname"
echo "$fullname lives in $city"

case $city in
  San*) echo "$fullname lives in California " ;;
  Chicago) echo "$fullname lives in the Windy City " ;;
  *) echo "$fname lives in la-la land " ;;
esac
```

清单 4.14 提示用户输入 `fname`、`lname` 和 `city` 的值，将变量 `fullname` 初始化为 `$fname` 和 `$lname` 的连接，然后打印结果。

清单 4.14 中的最后一个代码块检查 `$city` 的值是否以字符串 `San` 或 `Chicago` 开头，然后打印相应的消息。

清单 4.15 显示了 `StartChar.sh` 的内容，该脚本检查用户提供的字符串的第一个字符的类型。

### 清单 4.15：StartChar.sh

```
while (true)
do
  echo -n "Enter a string (x to exit): "
  read var

  case ${var:0:1} in
    x) echo "Exiting program..."; break;;
    [0-9]*) echo "$var starts with a digit" ;;
    [A-Z]*) echo "$var starts with an uppercase letter" ;;
    [a-z]*) echo "$var starts with a lowercase letter" ;;
    *) echo "$var starts with another symbol" ;;
  esac
done
```

清单 4.15 包含一个 `while` 循环，提示用户输入字符串，以及一个 `case` 语句，将变量 `var` 中的输入字符串与各种正则表达式进行比较。如果第一个字符是数字、大写字母或小写字母，则打印相应的消息。如果前三个正则表达式都不匹配变量 `var` 的第一个字符，则执行默认情况。

清单 4.16 显示了 `StartChar2.sh` 的内容，该脚本检查用户提供的字符串的第一对字符的类型。

### 清单 4.16：StartChar2.sh

```
while (true)
do
    echo -n "Enter a string (x to exit): "
    read var

    case ${var:0:2} in
        x) echo "Exiting program..."; break;;
        [0-9][0-9]) echo "$var starts with two digits" ;;
        [A-Z][A-Z]) echo "$var starts with two uppercase letters" ;;
        [a-z][a-z]) echo "$var starts with two lowercase letters" ;;
        *) echo "$var starts with another pattern" ;;
    esac
done
```

清单 4.16 扩展了清单 4.15 中的代码，因为清单 4.16 中的 case 语句检查两个连续出现的相同数据类型：两个数字、两个大写字母或两个小写字母。

清单 4.17 显示了 `StartChar3.sh` 的内容，该脚本检查用户提供的字符串的第一个字符的类型。

### 清单 4.17：StartChar3.sh

```
while (true)
do
    echo -n "Enter a string (x to exit): "
    read var

    case ${var:0:1} in
        x) echo "Exiting program..."; break;;
        [0-9]*) echo "$var starts with a digit" ;;
        [[:upper:]]) echo "$var starts with an uppercase letter" ;;
        [[:lower:]]) echo "$var starts with a lowercase letter" ;;
        *)          echo "$var starts with another symbol" ;;
    esac
done
```

清单 4.17 本质上是表达清单 4.16 中正则表达式的另一种方式，结果将是相同的。

## 算术运算符和比较

条件通常包含在方括号 `[ ]` 中。`[` 或 `]` 与操作数之间有一个*空格*：如果没有提供空格，则会发生错误。因此，以下术语是正确的：

```
[ $var -eq 0 ]
```

以下术语会导致错误：

```
[$var -eq 0 ]
```

对变量或值执行算术条件可以如下进行：

- `[ $var -eq 0 ]` # 如果 `$var` 等于 0 则为真
- `[ $var -ne 0 ]` # 如果 `$var` 不等于 0 则为真

以下是其他重要的比较运算符，供您了解：

- `-gt`：大于
- `-lt`：小于
- `-ge`：大于或等于
- `-le`：小于或等于

多个测试条件可以如下组合：

```
[ $var1 -ne 0 -a $var2 -gt 2 ] # 使用 AND -a
[ $var -ne 0 -o var2 -gt 2 ] # OR -o
```

我们还可以测试文件和目录的各种属性，如以下示例所示。如果变量是常规文件路径或文件名，则为真：

```
[ -f $var ]
```

如果变量是可执行的文件路径或文件名，则为真：

```
[ -x $var ]
```

如果变量是目录路径或目录名，则为真：

```
[ -d $var ]
```

如果变量是现有文件，则为真：

```
[ -e $var ]
```

如果变量是字符设备文件的路径，则为真：

```
[ -c $var ]
```

如果变量是块设备文件的路径，则为真：

```
[ -b $var ]
```

如果变量是可写文件的路径，则为真：

```
[ -w $var ]
```

如果变量是可读文件的路径，则为真：

```
[ -r $var ]
```

如果变量是符号链接的路径，则为真：

```
[ -L $var ]
```

`-e` 开关的示例如下：

```
fpath="/etc/passwd"
if [ -e $fpath ]; then
    echo File exists;
else
    echo Does not exist;
fi
```

对于字符串比较，请使用双方括号，因为单方括号可能导致错误。

如以下示例所示执行字符串比较。`=` 前后的空格表示比较，而没有空格则表示赋值语句。

当 `str1` 等于 `str2` 时为真：

```
[[ $str1 = $str2 ]]
```

检查字符串相等性的另一种方式：

```
[[ $str1 == $str2 ]]
```

当 `str1` 和 `str2` 不同时为真：

```
[[ $str1 != $str2 ]]
```

当 `str1` 在字母顺序上大于 `str2` 时为真：

```
[[ $str1 > $str2 ]]
```

当 `str1` 在字母顺序上小于 `str2` 时为真：

```
[[ $str1 < $str2 ]]
```

如果 `str1` 是空字符串，则为真：

```
[[ -z $str1 ]]
```

如果 `str1` 是非空字符串，则为真：

```
[[ -n $str1 ]]
```

使用逻辑运算符 `&&` 和 `||` 分别表示 AND 和 OR 来组合多个条件，使用以下语法：

```
if [[ -n $str1 ]] && [[ -z $str2 ]] ;
then
    commands;
fi
```

```
if [[ -n $str1 ]] || [[ -z $str2 ]] ;
then
    commands;
fi
```

这里展示了一个使用 `&&` 语法的示例：

```
str1="Not empty "
str2=""
if [[ -n $str1 ]] && [[ -z $str2 ]];
then
    echo str1 is non-empty and str2 is empty string.
fi
```

运行上述代码块后的输出如下：

```
str1 is non-empty and str2 is empty string.
```

`test` 命令可用于执行条件检查。它有助于避免使用大量花括号。`test` 命令可以使用与 `[]` 内相同的一组测试条件。例如：

```
if  [ $var -eq 0 ]; then echo "True"; fi
```

可以写成

```
if  test $var -eq 0 ; then echo "True"; fi
```

## 在 Shell 脚本中处理字符串

Bash 提供了 `expr` 命令，用于查找字符串的长度以及使用花括号查找字符串的子串，本节将讨论这两者。

`expr` 命令使你能够查找字符串的长度。这里有一些示例：

```
x="abc"
expr "$x" : '.*'
3
echo ${#x}
3
echo `expr "$x" : '.*'`
3
```

## 处理字符串

清单 4.18 展示了 `substrings.sh` 的内容，该脚本演示了如何使用花括号查找给定字符串的子串。

### 清单 4.18: substrings.sh

```
x="abcdefghij"
echo ${x:0}
echo ${x:1}
echo ${x:5}
echo ${x:7:3}

echo ${x:-4}
echo ${x: (-4)}
echo ${x: -4}
```

清单 4.18 将变量 x 初始化为字母表的前十个字母，然后使用 echo 命令显示 x 的各种子串。运行清单 4.18 中的代码，你将看到以下输出：

```
abcdefghij
bcdefghij
fghij
hij
abcdefghij
ghij
ghij
```

本章的下一部分讨论了你可以在 shell 脚本中使用的其他类型的循环。

## 使用循环

Bash 支持 `for` 循环结构和 `while` 循环结构。以下小节将说明如何使用这些结构。

### 使用 for 循环

`for` 循环语法与其他语言（如 JavaScript 和 Java）略有不同。以下代码块展示了如何使用 `for` 循环遍历当前目录中的一组文件。

```
for f in `ls *txt`
do
    echo "file: $f"
done
```

清单 4.19 展示了 `renamefiles.sh2` 的内容，该脚本演示了如何重命名目录中的一组文件。

### 清单 4.19: renamefiles.sh2

```
newsuffix="txt"

for f in `ls *sh`
do
    base=`echo $f |cut -d"." -f1`
    suffix=`echo $f |cut -d"." -f2`

    newfile="${base}.${newsuffix}"
    echo "file: $f new: $newfile"
    #either 'cp' or 'mv' the file
    #mv $f $newfile
    #cp $f $newfile
done
```

清单 4.19 将变量 `suffix` 初始化为值 `txt`，然后是一个 `for` 循环，该循环处理当前目录中所有后缀为 `sh` 的文件。在每次迭代中，变量 `base` 和 `suffix` 分别被初始化为当前文件的初始部分和后缀，然后变量 `newfile` 被初始化为相同的初始部分，但带有新的后缀 `txt`。例如，文件名 `abc.txt` 是由现有文件名 `abc.sh` 生成的。

取消清单 4.17 中 `mv` 命令或 `cp` 命令的注释，再次运行代码，并比较结果。

## 使用嵌套循环

本节主要是为了趣味：你将看到如何使用嵌套循环来显示“三角形”输出。清单 4.9 展示了 `nestedloops.sh` 的内容，该脚本演示了如何以三角形方式显示一组交替的符号。

### 清单 4.9: nestedloops2.sh

```
#!/bin/bash

outermax=10
symbols[0]="#"
symbols[1]="@"

for (( i=1; i<${outermax}; i++ ));
do
  for (( j=1; j<${i}; j++ ));
  do
    printf "%-2s" ${symbols[($i+$j)%2]}
  done
  printf "\n"
done

for (( i=1; i<${outermax}; i++ ));
do
  for (( j=${i}+1; j<${outermax}; j++ ));
  do
    printf "%-2s" ${symbols[($i+$j)%2]}
  done
  printf "\n"
done
```

清单 4.9 初始化了一些变量，然后是一个嵌套循环。外层循环由循环变量 i “控制”，而内层循环（取决于 i 的值）由循环变量 j “控制”。

需要注意的关键点是以下代码片段如何根据 $i + $j 的值是偶数还是奇数，在 symbols 数组中打印交替的符号：

```
printf "%-2s" ${symbols[($i+$j)%2]}
```

你可以轻松地将此代码通用化：如果 symbols 数组包含 arrlength 个元素，则将前面的代码片段替换为以下内容：

```
printf "%-2s" ${symbols[($i+$j)% $arrlength]}
```

运行清单 4.9 中的代码，你将看到以下输出：

```
@
# @
@ # @
# @ # @
@ # @ # @
# @ # @ # @
@ # @ # @ # @
# @ # @ # @ # @
@ # @ # @ # @ #
# @ # @ # @ #
@ # @ # @ #
# @ # @ #
@ # @ #
# @ #
@ #
#
```

### 使用 while 循环

清单 4.20 展示了 while1.sh 的内容，该脚本演示了如何使用 while 循环遍历一组数字。

### 清单 4.20: while1.sh

```
x=0
x=`expr $x + 1`
echo "new x: $x"

while (true)
do
    echo "x = $x"
    x=`expr $x + 1`
    if [ $x > 4 ]
    then
        break
    fi
done
```

清单 4.20 将变量 x 初始化为值 0，然后是一个 while 循环，该循环递增并打印 x 的值，直到它大于 4。

清单 4.21 展示了 `wordfile.txt` 的内容。清单 4.22 展示了如何使用 while 循环遍历文本文件，并将单词数为偶数的行转换为大写，将单词数为奇数的行转换为小写。

### 清单 4.21: wordfile.txt

```
abc def
def
abc ghi
abc
```

### 清单 4.22: upperlowercase.sh

```
infile="wordfile.txt"
outfile="converted.txt"
rm -f $outfile 2>/dev/null

while read line
do
    # word count of current line
    wordcount=`echo "$line" |wc -w`

    modvalue=`expr $wordcount % 2`
    if [ $modvalue = 0 ]
    then
        # even: convert to uppercase
        echo "$line" | tr '[a-z]' '[A-Z]' >> $outfile
    else
        # odd: convert to lowercase
        echo "$line" | tr '[A-Z]' '[a-z]' >> $outfile
    fi
done < $infile
```

清单 4.22 初始化了变量 `infile` 和 `outfile`，然后无条件地删除了 `outfile`。接下来，一个 while 循环将文件 `wordfile.txt` 中偶数行的内容转换为大写字符，并将奇数行的内容转换为小写字符。在这两种情况下，转换后的文本都被重定向到 `outfile`。注意 `>>` 的使用，它用于追加到文件，而单个 `>` 会截断输出文件中的任何现有文本。运行清单 4.22 中的代码。输出创建了文件 `converted.txt`，其内容如下所示：

```
ABC DEF
def
ABC GHI
abc
```

## while、case 和 if/elif/fi 语句

清单 4.23 展示了 `yesno.sh` 的内容，该脚本演示了如何在同一个 shell 脚本中组合 `while`、`case` 和 `if/elif/fi` 语句。

### 清单 4.23: yesno.sh

```
while(true)
do
    echo -n "Proceed with backup (Y/y/N/n): "
    read response

    case $response in
        n*|N*) proceed="false" ;;
        y*|Y*) proceed="true" ;;
        *) proceed="unknown" ;;
    esac

    if [ "$proceed" = "true" ]
    then
        echo "proceeding with backup"
        break
    elif [ "$proceed" = "false" ]
    then
        echo "cancelling backup"
    else
        echo "Invalid response"
    fi
done
```

清单 4.23 包含一个 `while` 循环，该循环提示用户输入一个字符串，该字符串由 `case` 语句处理。如果输入字符串以小写 n 或大写 N 开头，则变量 proceed 被初始化为值 `false`。如果输入字符串以小写 y 或大写 Y 开头，则变量 proceed 被初始化为值 `true`。在所有其他情况下，变量 proceed 被初始化为值 `unknown`。

```
Proceed with backup (Y/y/N/n): abc
Invalid response
Proceed with backup (Y/y/N/n): 
Invalid response
Proceed with backup (Y/y/N/n): YES
proceeding with backup
```

## 使用 until 循环

`until` 命令允许你在条件测试为假时执行一系列命令：

```
until command
do
    commands
done
```

清单 4.24 演示了如何使用 `until` 循环遍历一组参数。

### 清单 4.24 until1.sh

```
x=5
until [ $x -gt 10 ];
do
    echo "x = $x"
    x=`expr $x + 1`
done
```

清单 4.24 包含一个 `until` 循环，该循环递增 x 的值（初始值为 5），直到它超过值 10。每次在 until 循环内递增其值时，x 的值都会递增。

## 用户自定义函数

Bash 提供了内置函数，并允许你定义自己的函数。你可以定义函数来提供所需的功能。以下是在 shell 脚本中定义函数的简单规则：

1. 函数块以关键字 `function` 开头，后跟函数名和圆括号 ( )。
2. 每个函数内的代码块以左花括号 { 开始，以另一个右花括号 } 结束。

这里定义了一个非常简单的自定义函数 `Hello()`：

```
function Hello()
{
    echo "Hello World"
}

#invoke the preceding function:
Hello
```

## 从 Shell 命令创建简单菜单

下一个示例演示了如何向函数传递参数：

```
Hello()
{
  echo "Hello $1"
}
```

```
#调用前面的函数
Hello Bob
```

下一个示例使用条件逻辑来检查参数是否存在，然后打印相应的消息：

```
function Hello()
{
  if [ "$1" != "" ]
  then
    echo "Hello $1"
  else
    echo "Please specify a name"
  fi
}
```

```
#调用前面的函数
Hello $1
```

将前面的代码块放入文件 `hello.sh` 中，使其可执行（`chmod +x hello.sh`），然后启动代码。你将看到以下输出：

```
Please specify a name
```

按如下方式启动前面的代码：

```
./hello.sh pizza
```

前面调用的输出如下所示：

```
Hello pizza
```

清单 4.25 展示了 `AppendRow.sh` 的内容，该脚本演示了如何更新一组用户。

**清单 4.25: AppendRow.sh**

```
dataFile="users.txt"

while (true)
do
  echo "List of Users"
  echo "=================="
  cat users.txt 2>/dev/null

  echo "----------------------------------"
  echo "Enter 'x' to exit this menu"
  echo "Enter 'd' to delete all users"
  echo "----------------------------------"
  echo

  echo -n "First Name: "
  read fname

  if [ -n $fname -a $fname == "x" ]
  then
      break
  elif [ -n $fname -a $fname == "d" ]
  then
      rm $dataFile; touch $dataFile
      continue
  fi

  echo -n "Last Name: "
  read lname

  if [ -n $fname -a -n $lname ]
  then
      # 将新行追加到文件
      echo "$fname $lname" >> $dataFile
  else
      echo "Please enter non-empty values"
  fi
done
```

清单 4.25 将变量 `dataFile` 初始化为一个文本文件的名称。随后是一个 `while` 循环，该循环显示一个选项菜单，然后提示用户输入。循环体包含几个 if/else 条件代码块，用于检查变量 `fname` 和 `lname` 是否已被用户指定的值初始化。

如果 `fname` 被设置为 x，则程序终止；而如果 `fname` 被设置为 d，则程序删除 $dataFile。如果 `fname` 和 `lname` 被设置为其他值，则一个包含其值的新“记录”将被追加到 $dataFile 中。

清单 4.25 的一个示例调用如下，它演示了插入两个用户的过程。随后是退出程序。

```
List of Users
=============
----------------------------------
Enter 'x' to exit this menu
Enter 'd' to delete all users
----------------------------------

First Name: John
Last Name: Smith
List of Users
=============
John Smith
----------------------------------
Enter 'x' to exit this menu
Enter 'd' to delete all users
----------------------------------

First Name: Jane
Last Name: Edwards
List of Users
=============
John Smith
Jane Edwards
----------------------------------
Enter 'x' to exit this menu
Enter 'd' to delete all users
----------------------------------

First Name: x
```

## 总结

本章首先介绍了数组以及算术运算和运算符。然后你学习了在 Bash 中处理字符串。接下来，你学习了如何提示用户输入，然后测试变量的文件类型和目录类型。

此外，你学习了条件逻辑，从 `if/elif` 语句和 `case/esac` 语句开始。你学习了如何使用 `for` 循环、`while` 循环和 `until` 循环。

最后，你了解了如何创建用户自定义函数，以及如何显示选项菜单，然后处理用户选择的选项。

# 第 5 章

## 使用 GREP 和 SED 处理数据集

本章向你介绍了功能强大的 `grep` 命令和 `sed` 命令，它们可以处理输入文本流以生成所需的输出文本流。这两个命令都能与其他 Unix 命令很好地配合使用。本章包含许多简短的代码示例，演示了 `grep` 命令的各种选项。一些代码示例演示了如何将 `grep` 命令和 `sed` 命令与前面章节中的命令结合使用。

本章的第一部分介绍了单独使用的 `grep` 命令，结合了正则表达式元字符（来自第 1 章）以及演示如何使用 `grep` 命令某些选项的代码片段。接下来，你将学习如何匹配行范围、如何在 `grep` 中使用所谓的“反向引用”，以及如何在 `grep` 中“转义”元字符。

本章的第二部分向你展示如何使用 `grep` 命令在数据集中查找空行和公共行，以及使用键来匹配数据集中的行。接下来，你将学习如何将字符类与 `grep` 命令一起使用，以及反斜杠 (\) 字符，还有如何指定多个匹配模式。你将学习如何将 `grep` 命令与 `find` 命令和 `xargs` 命令结合使用，这对于匹配位于不同目录中的文件中的模式非常有用。本节还包含一些人们在使用 `grep` 命令时常犯的错误示例。

第三部分简要讨论了 `egrep` 命令和 `fgrep` 命令，它们是相关命令，提供了标准 `grep` 工具中不可用的额外功能。第四部分包含一个用例，演示了如何使用 `grep` 命令查找匹配的行，然后将这些行合并以创建新的数据集。

本章的第五部分包含 `sed` 命令的基本示例，例如替换和删除字符串、数字和字母。本章的第六部分讨论了 `sed` 命令可用的各种开关，以及一个在数据集中用单个分隔符替换多个分隔符的示例。

## 什么是 grep 命令？

`grep`（“全局正则表达式打印”）命令对于在一个或多个文件中查找子字符串非常有用。这里有几个示例：

```
grep abc *sh 显示后缀为 sh 的文件中包含 abc 的所有行
grep -i abc *sh 与前面的查询相同，但不区分大小写
grep -l abc *sh 显示所有包含 abc 且后缀为 sh 的文件名
grep -n abc *sh 显示后缀为 sh 的文件中字符串 abc 出现的所有行号
```

你可以使用此语法执行逻辑与和逻辑或操作：

```
grep abc *sh | grep def 匹配同时包含 abc 和 def 的行
grep "abc\|def" *sh 匹配包含 abc 或 def 的行
```

你也可以组合开关：以下命令显示包含字符串 `abc`（不区分大小写）的文件名：

```
grep -il abc *sh
```

换句话说，前面的命令匹配包含 `abc`、`Abc`、`ABc`、`ABC`、`aBc` 等的文件名。

另一种（效率较低）显示包含 `abc`（不区分大小写）的行的方法如下：

```
cat file1 |grep -i abc
```

前面的命令涉及两个进程，而“使用 -l 开关代替 cat 来输入要搜索的文件”的方法只涉及一个进程。对于小型文本文件，执行时间大致相同，但如果你处理多个大型文本文件，执行时间可能会变得更加显著。

你可以组合 `sort` 命令、管道符号和 `grep` 命令。例如，以下命令按大小递增顺序显示日期为一月的文件：

```
ls -l |grep " Jan " | sort -n
```

前面命令的示例输出如下：

```
-rw-r--r-- 1 oswaldcampesato2 staff 3 Sep 27 2022 abc.txt
-rw-r--r-- 1 oswaldcampesato2 staff 6 Sep 21 2022 controll.txt
-rw-r--r-- 1 oswaldcampesato2 staff 27 Sep 28 2022 fiblist.txt
-rw-r--r-- 1 oswaldcampesato2 staff 28 Sep 14 2022 dest
-rw-r--r-- 1 oswaldcampesato2 staff 36 Sep 14 2022 source
-rw-r--r-- 1 oswaldcampesato2 staff 195 Sep 28 2022 Divisors.py
-rw-r--r-- 1 oswaldcampesato2 staff 267 Sep 28 2022 Divisors2.py
```

## 元字符与 grep 命令

基本构建块是匹配单个字符的正则表达式。大多数字符，包括所有字母和数字，都是匹配自身的正则表达式。任何具有特殊含义的元字符都可以通过在其前面加上反斜杠来引用。

正则表达式后面可以跟几个重复运算符之一：

- "." 匹配任何单个字符。
- "?" 表示前面的项是可选的，最多匹配一次：Z? 匹配 Z 或 ZZ。
- "*" 表示前面的项将匹配零次或多次：Z* 匹配 Z、ZZ、ZZZ 等。
- "+" 表示前面的项将匹配一次或多次：Z+ 匹配 ZZ、ZZZ 等。
- "{n}" 表示前面的项恰好匹配 n 次：Z{3} 匹配 ZZZ。
- "{n,}" 表示前面的项匹配 n 次或更多次：Z{3} 匹配 ZZZ、ZZZZ 等。
- "{,m}" 表示前面的项最多匹配 m 次：Z{,3} 匹配 Z、ZZ 和 ZZZ。
- "{n,m}" 表示前面的项至少匹配 n 次，但不超过 m 次：Z{2,4} 匹配 ZZ、ZZZ 和 ZZZZ。

空正则表达式匹配空字符串（即输入流中没有数据的行）。两个正则表达式可以通过中缀运算符 "|" 连接。以这种方式使用时，中缀运算符的行为完全像逻辑“或”语句，它指示 grep 命令返回匹配任一正则表达式的任何行。

## 使用 grep 命令转义元字符

清单 5.1 展示了 lines.txt 的内容，其中包含带有单词和元字符的行。

**清单 5.1: lines.txt**

```
abcd
ab
abc
cd
defg
.*.
..
```

以下 grep 命令列出 lines.txt 中长度为 2 的行（使用 ^ 开头和 $ 结尾运算符来限制长度）：

```
grep '^..$' lines.txt
```

## grep 命令的实用选项

`grep` 命令有多种模式匹配的可能性，本节包含了一系列处理常见场景的精选命令示例。

在以下示例中，我们有一个目录，其中包含四个文本文件（两个 `.sh` 和两个 `.txt`）以及两个 Word 文档。字符串 `abc` 在 `abc1.txt` 的一行中出现，在 `abc3.sh` 的三行中出现。字符串 `ABC` 在 `ABC2.txt` 的两行中出现，在 `ABC4.sh` 的四行中出现。请注意，`abc` 在 `ABC` 文件中未找到，而 `ABC` 在 `abc` 文件中也未找到。

```
ls *
```

```
ABC.doc        ABC4.sh        abc1.txt       ABC2.txt
abc.doc        abc3.sh
```

以下代码片段在当前目录中所有以 `sh` 为后缀的文件中搜索字符串 `abc` 的出现：

```
grep abc *sh
```

```
abc3.sh:abc at start
abc3.sh:ends with -abc
abc3.sh:the abc is in the middle
```

`-c` 选项用于计算字符串出现的次数：即使 `ABC4.sh` 没有匹配项，它仍然会计算并返回零：

```
grep -c abc *sh
```

上述命令的输出如下：

```
ABC4.sh:0
abc3.sh:3
```

`-e` 选项允许你匹配那些否则会导致语法问题的模式（`-` 字符通常被解释为 grep 的参数）：

```
grep -e "-abc" *sh
abc3.sh:ends with -abc
```

`-e` 选项还允许你匹配多个模式。

```
grep -e "-abc" -e "comment" *sh
```

```
ABC4.sh:# ABC in a comment
abc3.sh:ends with -abc
```

`-i` 选项执行不区分大小写的匹配：

```
grep -i abc *sh
```

```
ABC4.sh:ABC at start
ABC4.sh:ends with ABC
ABC4.sh:the ABC is in the middle
ABC4.sh:# ABC in a comment
abc3.sh:abc at start
abc3.sh:ends with -abc
abc3.sh:the abc is in the middle
```

`-v` 选项“反转”匹配的字符串，这意味着输出由不包含指定字符串的行组成（由于未使用 `-i`，`ABC` 不匹配，并且 `ABC4.sh` 有一行完全为空）：

```
grep -v abc *sh
```

使用 `-iv` 选项，通过不区分大小写的匹配来显示不包含指定字符串的行：

```
grep -iv abc *sh
```

```
ABC4.sh:
abc3.sh:this line won't match
```

`-l` 选项仅列出包含成功匹配的文件名（请注意，这匹配的是文件内容，而不是文件名）。Word 文档匹配是因为 grep 仍然可以看到实际文本；它只是被专有的格式化乱码包围。你可以对其他包含文本的格式（如 XML、HTML 和 .csv）执行类似操作：

```
grep -l abc *
```

```
abc1.txt
abc3.sh
abc.doc
```

`-l` 选项仅列出包含成功匹配的文件名：

```
grep -l abc *sh
```

使用 `-il` 选项，通过不区分大小写的匹配来显示包含指定字符串的文件名：

```
grep -il abc *doc
```

上述命令在你想要检查 Word 文档中字符串的出现时非常有用。

`-n` 选项指定任何匹配文件的行号：

```
grep -n abc *sh
```

```
abc3.sh:1:abc at start
abc3.sh:2:ends with -abc
abc3.sh:3:the abc is in the middle
```

`-h` 选项在成功匹配时抑制文件名的显示：

```
grep -h abc *sh
```

```
abc at start
ends with -abc
the abc is in the middle
```

在接下来的一系列示例中，我们将使用 `columns4.txt`，如清单 5.2 所示。

### 清单 5.2: columns4.txt

```
123 ONE TWO
456 three four
ONE TWO THREE FOUR
five 123 six
one two three
four five
```

`-o` 选项仅显示匹配的字符串（这是避免返回整个匹配行的方法）：

```
grep -o one columns4.txt
```

`-o` 选项后跟 `-b` 选项显示匹配字符串的位置（它返回字符位置，而不是行号。“one”中的“o”是文件的第 59 个字符）：

```
grep -o -b one columns4.txt
```

你还可以指定递归搜索（输出未显示，因为它在每个客户端或帐户上都会不同。这不仅搜索目录 `/etc` 中的每个文件，还搜索 etc 的每个子目录中的每个文件）：

```
grep -r abc /etc
```

上述命令匹配指定字符串是文件中较长字符串子串的行。例如，上述命令将匹配 `abc` 以及 `abcd`、`dabc` 和 `abcde` 的出现。

```
grep ABC *txt
```

```
ABC2.txt:ABC at start or ABC in middle or end in ABC
ABC2.txt:ABCD DABC
```

如果你想排除所有内容，只保留精确匹配，可以使用 `-w` 选项，如下所示：

```
grep -w ABC *txt
```

```
ABC2.txt:ABC at start or ABC in middle or end in ABC
```

`--color` 开关以彩色显示匹配的字符串：

```
grep --color abc *sh
```

```
abc3.sh:abc at start
abc3.sh:ends with -abc
abc3.sh:the abc is in the middle
```

你可以使用元字符对 `(.*)` 来查找被任意数量中间字符分隔的两个单词的出现。

以下命令查找所有包含字符串 `one` 和 `three` 且中间有任意数量字符的行：

```
grep "one.*three" columns4.txt
```

```
one two three
```

你可以使用 `-v` 开关“反转”上述结果，如下所示：

```
grep -v "one.*three" columns4.txt
```

```
123 ONE TWO
456 three four
ONE TWO THREE FOUR
five 123 six
four five
```

以下命令查找所有包含字符串 `one` 和 `three` 且中间有任意数量字符的行，其中匹配涉及不区分大小写的比较：

```
grep -i "one.*three" columns4.txt
```

```
ONE TWO THREE FOUR
one two three
```

你可以使用 `-v` 开关“反转”上述结果，如下所示：

```
grep -iv "one.*three" columns4.txt
```

```
123 ONE TWO
456 three four
five 123 six
four five
```

有时你需要搜索文件中是否存在两个字符串中的任何一个。例如，以下命令查找包含 `start` 或 `end` 的文件：

```
grep -l 'start\|end' *
```

```
ABC2.txt
ABC4.sh
abc3.sh
```

在本章后面，你将看到如何通过 `grep` 和 `xargs` 命令查找包含一对字符串的文件。

## 字符类与 grep 命令

本节包含一些简单的一行命令，将 grep 命令与字符类结合使用。

```
echo "abc" | grep '[:alpha:]'
abc
echo "123" | grep '[:alpha:]'
(returns nothing, no match)
echo "abc123" | grep '[:alpha:]'
abc123
echo "abc" | grep '[:alnum:]'
abc
echo "123" | grep '[:alnum:]'
(returns nothing, no match)
echo "abc123" | grep '[:alnum:]'
abc123
echo "123" | grep '[:alnum:]'
(returns nothing, no match)
echo "abc123" | grep '[:alnum:]'
abc123
echo "abc" | grep '[0-9]'
(returns nothing, no match)
echo "123" | grep '[0-9]'
123
echo "abc123" | grep '[0-9]'
abc123
echo "abc123" | grep -w '[0-9]'
(returns nothing, no match)
```

## 在 grep 中使用 -C 选项

考虑这样一种场景：一个目录（例如日志目录）包含由外部程序创建的文件。你的任务是编写一个 shell 脚本，确定哪些文件（如果有）包含字符串的两次出现，然后对匹配的文件执行额外的处理（例如，使用电子邮件将包含两个或更多错误消息的日志文件发送给系统管理员进行调查）。

一种解决方案涉及使用 grep 的 `-c` 选项，然后调用额外的 grep 命令。

本节中的命令片段假定存在以下数据文件，其内容如下。

文件 `hello1.txt` 包含以下内容：

hello world1

文件 `hello2.txt` 包含以下内容：

hello world2
hello world2 second time

文件 `hello3.txt` 包含以下内容：

hello world3
hello world3 two
hello world3 three

执行以下命令，其中警告和错误被重定向到 `2>/dev/null`，因此你不会看到它们：

```
grep -c hello hello*txt 2>/dev/null
hello1.txt:1
hello2.txt:2
hello3.txt:3
grep -l hello hello*txt 2>/dev/null
hello1.txt
hello2.txt
hello3.txt
grep -c hello hello*txt 2>/dev/null |grep ":2$"
hello2.txt:2
```

注意我们如何使用“以...结尾”的 `$` 元字符来仅获取恰好有两个匹配项的文件。我们还使用冒号 `:2$` 而不仅仅是 `2$`，以防止获取有 12、32 或 142 个匹配项的文件（这些文件的结尾会是 :12、:32 和 :142）。

如果我们想显示“两个或更多”（就像“日志中有 2 个或更多错误”）呢？在这种情况下，你会使用取反（`-v`）命令来排除恰好为 0 或恰好为 1 的计数。

```
grep -c hello hello*txt 2>/dev/null |grep -v ':[0-1]$'
hello2.txt:2
hello3.txt:3
```

在实际应用中，你可能希望去除冒号之后的所有内容，只返回文件名。有多种方法可以做到这一点，但我们将使用在第 1 章学到的 `cut` 命令，该命令涉及使用 `-d":"` 将 `:` 定义为分隔符，并使用 `-f1` 返回第一列（即返回文本中冒号之前的部分）：

```
grep -c hello hello*txt 2>/dev/null | grep -v ':[0-1]$' | cut -d":" -f1
hello2.txt
hello3.txt
```

## 匹配一系列行

在第 1 章中，你看到了如何使用 `head` 和 `tail` 命令来显示文本文件中的一系列行。现在假设你想在一系列行中搜索一个字符串。例如，以下命令显示 `longfile.txt` 的第 9 到 15 行：
`cat -n longfile.txt |head -15|tail -9`

输出如下：

```
7    and each line
8    contains
9    one or
10   more words
11   and if you
12   use the cat
13   command the
14   file contents
15   scroll
```

此命令显示 `longfile.txt` 第 9 到 15 行中包含字符串 `and` 的子集：
`cat -n longfile.txt |head -15|tail -9 | grep and`

输出如下：

```
7    and each line
11   and if you
13   command the
```

此命令在单词 `and` 后包含一个空格，从而排除了包含单词 `command` 的行：
`cat -n longfile.txt |head -15|tail -9 | grep "and "`

输出如下：

```
7    and each line
11   and if you
```

请注意，前面的命令排除了以“and”结尾的行，因为它们在行尾的“and”之后没有空格。你可以使用包含两种情况的“或”运算符来解决这种情况：
`cat -n longfile.txt |head -15|tail -9 | grep " and\|and "`

```
7    and each line
11   and if you
13   command the
```

然而，前面的命令又允许 `command` 回到了结果中。因此，如果你真的想匹配一个特定的单词，最好使用 `-w` 标志，它足够智能，可以处理各种变体：
`cat -n longfile.txt |head -15|tail -9 | grep -w "and"`

7 and each line
11 and if you

如果你正在查找行首或行尾的内容，使用空格更安全。这是读取日志文件或其他结构化文本内容时的常用方法，其中第一个单词通常很重要（如 ERROR 或 Warning 这样的标签、数字代码或日期）。此命令显示以单词 and 开头的行：

```
cat longfile.txt |head -15|tail -9 | grep "^and "
```

输出如下（没有行号，因为我们没有使用 cat -n）：

```
and each line
and if you
```

回想一下，“在命令中使用文件名，而不是先使用 cat 显示文件”的方式效率更高：

```
head -15 longfile.txt |tail -9 | grep "^and "
```

```
and each line
and if you
```

但是，head 命令不显示文本文件的行号，因此在前面的示例中，当你想查看行号时，使用了“先 cat”（cat -n 添加行号）的方式，即使这种方式效率较低。因此，如果添加额外的命令能增加价值，就将其添加到管道中；否则，就从直接调用你想用管道中第一个命令处理的文件开始（假设该命令语法能够读取文件名）。

## 在 grep 命令中使用反向引用

grep 命令允许你引用一组与放在一对圆括号内的正则表达式匹配的字符。为了让 grep 正确解析圆括号，每个圆括号前都必须加上转义字符（\）。例如，grep 'a\(.\)' 使用正则表达式“.”来匹配 ab 或 a3，但不匹配 3a 或 ba。

反向引用 \n（其中 n 是一个数字）匹配正则表达式中第 n 个带括号的子表达式先前匹配的子字符串。例如，grep '\(a\)\1' 匹配 aa，而 grep '\(a\)\2' 匹配 aaa。

当与交替（alternation）一起使用时，如果该组没有参与匹配，则反向引用会导致整个匹配失败。例如，grep 'a\(.\)|b\1' 不匹配 ba、ab 或 bb（或其他任何内容）。

如果你在一对圆括号内有多个正则表达式，它们（从左到右）通过 \1、\2、...、\9 来引用：

```
grep -e '\([a-z]\)\([0-9]\)\1' 等同于这个命令：
grep -e '\([a-z]\)\([0-9]\)\([a-z]\)'
grep -e '\([a-z]\)\([0-9]\)\2' 等同于这个命令：
grep -e '\([a-z]\)\([0-9]\)\([0-9]\)'
```

最简单的理解方式是，数字（例如 \2）是一个占位符或变量，可以让你免于输入它所引用的更长的正则表达式。由于正则表达式可能变得极其复杂，这通常有助于提高代码清晰度。

你可以使用模式 \([0-9]\)\1 来匹配连续的数字或字符。例如，以下命令匹配成功，因为字符串 1223 包含一对连续的相同数字：

```
echo "1223" | grep -e '\([0-9]\)\1'
```

类似地，以下命令匹配成功，因为字符串 12223 包含三个连续的数字 2：

```
echo "12223" | grep -e '\([0-9]\)\1\1'
```

你可以使用此表达式检查两个相同的数字之间是否隔着任意字符：

```
echo "12z23" | grep -e '\([0-9]\).\1'
```

以类似的方式，你可以测试是否存在重复的字母，如下所示：

```
echo "abbc" | grep -e '\([a-z]\)\1'
```

以下示例匹配一个 IP 地址，不使用反向引用，只使用“\d”和“\.”正则表达式来匹配数字和句点：

```
echo "192.168.125.103" | grep -e '\(\d\d\d\)\.\(\d\d\d\)\.\(\d\d\d\)\.\(\d\d\d\)'
```

如果你想允许少于三个数字，可以使用表达式 {1, 3}，它在第三块匹配 1、2 或 3 个数字。在四个块中任何一个都可能少于三个字符的情况下，你必须在所有四个块中使用以下类型的语法：

```
echo "192.168.5.103" | grep -e '\(\d\d\d\)\.\(\d\d\d\)\.\(\d\)\{1,3\}\.\(\d\d\d\)'
```

你可以使用反向引用执行更复杂的匹配。清单 5.3 显示了 `columns5.txt` 的内容，其中包含几行回文（从左到右和从右到左拼写相同）。注意第三行是一个空行。

### 清单 5.3: columns5.txt

```
one eno
ONE ENO

ONE TWO OWT ENO
four five
```

以下命令查找所有是回文的行：

```
grep -w -e '\(.\)\(.\).*\2\1' columns5.txt
```

前面命令的输出如下：

```
one eno
ONE ENO
ONE TWO OWT ENO
```

其思路如下：第一个 \(.\) 匹配一组字母，后跟第二个 \(.\) 匹配另一组字母，再后跟任意数量的中间字符。序列 \2\1 反转了由两个连续出现的 \(.\) 指定的匹配字母组的顺序。

## 在数据集中查找空行

回想一下，元字符“^”指代行的开头，元字符“$”指代行的结尾。因此，一个空行由序列 ^$ 组成。你可以使用以下命令在 `columns5.txt` 中找到单个空行：

```
grep -n "^$" columns5.txt
```

前面 `grep` 命令的输出如下（使用 `-n` 开关显示行号，否则空行不会在输出中显示）：

```
3:
```

更常见的情况是，目标是从文件中去除空行。我们可以通过反转前面的查询（并且不显示行号）来做到这一点：

```
grep -v "^$" columns5.txt
```

```
one eno
ONE ENO
ONE TWO OWT ENO
four five
```

如你所见，前面的输出显示了四行非空行，并且正如我们在前面的 `grep` 命令中看到的，第 #3 行是一个空行。

## 使用键搜索数据集

数据通常围绕唯一值（通常是数字）来组织，以区分原本相似的事物：例如，在员工数据集中，*经理*约翰·史密斯不能与*程序员*约翰·史密斯混淆。因此，每条记录都被分配一个唯一编号，该编号将用于所有与员工相关的查询。此外，他们的名字仅仅是给定记录的数据元素，而不是识别包含特定人员的记录的手段。

考虑到以上几点，假设你有一个文本文件，其中每行包含一个键值。此外，另一个文本文件由一行或多行组成，每行包含一个键值后跟一个数量值。

作为说明，清单 5.4 显示了 `skuvalues.txt` 的内容，清单 5.5 显示了 `skusold.txt` 的内容。请注意，SKU 是一个常用于指代单个产品配置的术语，包括其包装、标签等。

### 清单 5.4: skuvalues.txt

```
4520
5530
```

## 清单 5.5：skusold.txt

4520 12
4520 15
5530 5
5530 12
6550 0
6550 8
7200 50
7200 10
7200 30
8000 25
8000 45
8000 90

## 反斜杠字符与 `grep` 命令

反斜杠（\）字符在后跟以下字符时具有特殊含义：

- \b = 匹配单词边缘的空字符串。
- \B = 匹配非单词边缘的空字符串，因此：
  - '\brat\b' 匹配独立的单词 "rat"，但不匹配 "crate"，而
  - '\Brat\B' 匹配 "crate"，但不匹配 "furry rat"。
- \< = 匹配单词开头的空字符串。
- \> = 匹配单词结尾的空字符串。
- \w = 匹配单词构成字符；它是 '[_[:alnum:]]' 的同义词。
- \W = 匹配非单词构成字符；它是 '[^_[:alnum:]]' 的同义词。
- \s = 匹配空白字符；它是 '[[:space:]]' 的同义词。
- \S = 匹配非空白字符；它是 '[^[:space:]]' 的同义词。

## `grep` 命令中的多次匹配

在前面的示例中，你看到了如何使用 `-i` 选项执行不区分大小写的匹配。但是，你也可以使用管道符号 "|" 来指定多个正则表达式序列。
例如，以下 `grep` 表达式匹配任何包含 "one" 的行以及任何包含 "ONE TWO" 的行：

```
grep "one\|ONE TWO" columns5.txt
```

上述 `grep` 命令的输出如下：
`one eno`
`ONE TWO OWT ENO`

虽然前面的 `grep` 命令指定了两个字符串，但你可以指定任意数量的字符序列或正则表达式，只要在每个要匹配的项之间放置 `"\|"` 即可。

## `grep` 命令与 `xargs` 命令

`xargs` 命令通常与 Bash 中的 `find` 命令结合使用。例如，你可以搜索当前目录（包括子目录）下具有 `sh` 后缀的文件，然后检查这些文件中哪个包含字符串 `abc`，如下所示：

```
find . -print |grep "sh$" | xargs grep -l abc
```

`find` 和 `xargs` 命令的一个更有用的组合如下所示：

```
find . -mtime -7 -name "*.sh" -print | xargs grep -l abc
```

上述命令搜索所有（包括子目录中）后缀为 `sh` 且至少七天未修改的文件，并将该列表通过管道传递给 `xargs` 命令，后者显示包含字符串 `abc`（不区分大小写）的文件。

`find` 命令支持许多选项，可以通过 AND 以及 OR 组合，以创建非常复杂的表达式。

请注意，`grep -R hello .` 也会在所有文件（包括子目录）中搜索字符串 `hello`，并遵循“单进程”建议。然而，`find . -print` 命令搜索所有子目录中的所有文件，你可以将输出通过管道传递给 `xargs grep hello` 以在所有文件中查找单词 `hello` 的出现（这涉及两个进程而不是一个进程）。

你可以使用前面代码片段的输出将匹配的文件复制到另一个目录，如下所示：

```
cp `find . -print |grep "sh$" | xargs grep -l abc` /tmp
```

或者，你可以使用 `grep` 命令将当前目录中的匹配文件（不包括任何子目录中的匹配文件）复制到另一个目录：

```
cp `grep -l abc *sh` /tmp
```

另一种方法是使用反引号，以便你可以获取更多信息：

```
for file in `find . -print`
do
    echo "Processing the file: $file"
    # 现在在这里做一些事情
done
```

如果你传递给 `xargs` 命令的文件名太多，你会看到“too many files”错误消息。在这种情况下，尝试在 `xargs` 命令之前插入额外的 `grep` 命令，以减少通过管道传递给 `xargs` 命令的文件数量。

如果你使用 NodeJS，你知道 `node_modules` 目录包含大量文件。在大多数情况下，你可能希望在搜索字符串时排除该目录中的文件，而 `-v` 选项非常适合这种情况。以下命令在搜索包含字符串 `src` 的 HTML 文件名时排除了 `node_modules` 目录中的文件，并将文件名列表重定向到文件 `src_list.txt`（同时将错误消息重定向到 `/dev/null`）：

```
find . -print |grep -v node |xargs grep -il src >src_list.txt 2>/dev/null
```

你可以扩展前面的命令，以使用以下命令搜索同时包含字符串 `src` 和字符串 `angular` 的 HTML 文件：

```
find . -print |grep -v node |xargs grep -il src |xargs grep -il angular >angular_list.txt 2>/dev/null
```

你可以使用以下 `grep` 和 `xargs` 的组合来查找同时包含 `xml` 和 `defs` 的文件：

```
grep -l xml *svg |xargs grep -l def
```

前面命令的一个变体将错误消息重定向到 `/dev/null`，如下所示：

```
grep -l hello *txt 2>/dev/null | xargs grep -c hello
```

## 在 zip 文件中搜索字符串

至少有三种方法可以在一个或多个 zip 文件中搜索字符串。例如，假设你想确定哪些 zip 文件包含 SVG 文档。第一种方法如下所示：

```
for f in `ls *zip`
do
    echo "Searching $f"
    jar tvf $f |grep "svg$"
done
```

当目录中有许多 zip 文件时，前面循环的输出可能很冗长，在这种情况下，你需要向后滚动，并可能将实际包含 SVG 文档的文件名复制/粘贴到单独的文件中。一个更好的解决方案是将前面的循环放在一个 shell 中并重定向其输出。例如，创建文件 `findsvg.sh`，其内容是前面的循环，然后调用此命令：

```
./findsvg.sh 1>11 2>22
```

请注意，前面的命令将错误消息（`2>`）重定向到文件 `22`，将 `jar`/`grep` 命令的结果（`1>`）重定向到文件 `11`（显然你可以指定不同的文件名）。

## 检查唯一键值

有时你需要检查文本文件中是否存在某个字符串（例如键），然后根据其存在执行额外处理。但是，不要假设字符串的存在意味着该字符串只出现一次。举一个简单的例子，假设文件 `mykeys.txt` 具有以下内容：

```
2000
22000
10000
3000
```

假设你搜索字符串 `2000`，你可以使用 `findkey.sh` 来完成，其内容显示在清单 5.6 中。

## 清单 5.6：findkey.sh

```
key="2000"

if [ "`grep $key mykeys.txt`" != "" ]
then
    foundkey=true
else
    foundkey=false
fi

echo "current key = $key"
echo "found key   = $foundkey"
```

清单 5.6 包含 `if/else` 条件逻辑，用于确定文件 `mykeys.txt` 是否包含 `$key` 的值（初始化为 `2000`）。启动清单 5.6 中的代码，你将看到以下输出：

```
current key = 2000
found key   = true
linecount   = 2
```

虽然键值 `2000` 确实存在于 `mykeys.txt` 中，但你可以看到它在 `mykeys.txt` 中匹配了*两*行。然而，如果 `mykeys.txt` 是一个包含 100,000 行（或更多）的文件的一部分，那么值 `2000` 匹配多行就不那么明显了。在此数据集中，`2000` 和 `22000` 都匹配，你可以使用此代码片段防止额外的匹配行：

```
grep -w $key
```

因此，在具有重复行的文件中，你可以通过前面的代码片段计算与键匹配的行数。另一种方法涉及使用 `wc -l`，它显示行数。

110 • 面向数据科学家的 Bash

## 重定向错误消息

另一种情况涉及将 `xargs` 命令与 `grep` 命令一起使用，这可能导致“no such …”错误消息：

```
find . -print |xargs grep -il abc
```

确保使用以下变体重定向错误：

```
find . -print |xargs grep -il abc 2>/dev/null
```

## `egrep` 命令和 `fgrep` 命令

`egrep` 命令是扩展的 `grep`，支持额外的 `grep` 功能，如“+”（前一个字符出现 1 次或多次）、“?”（前一个字符出现 0 次或 1 次）和“|”（交替匹配）。`egrep` 命令与 `grep -E` 几乎相同，但有一些注意事项，这些注意事项在以下在线文章中进行了描述：

https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_04_02.html

使用 `egrep` 命令的一个优点是，与 `grep` 中的相应表达式（当与反向引用结合使用时）相比，正则表达式更容易理解。

`egrep`（“扩展 grep”）命令支持扩展正则表达式，以及管道“|”来在搜索模式中指定多个单词。如果搜索模式中的*任何*单词出现，则匹配成功。例如，模式 `abc|def` 匹配包含 `abc` 或 `def`（或两者）的行。

例如，以下代码片段使你能够在所有后缀为 `sh` 的文件中搜索字符串 `abc` 的出现以及字符串 `def` 的出现：

```
egrep -w 'abc|def' *sh
```

前面的 `egrep` 命令是一个“或”操作：如果一行包含 `abc` 或 `def`，则该行匹配。

你也可以在 `egrep` 表达式中使用元字符。例如，以下代码片段匹配以 `abc` 开头或以四个字符和一个空格结尾的行：

```
egrep '^123|four $' columns3.txt
```

关于 `grep`、`egrep`、`fgrep` 的更详细解释可在线获取：

https://superuser.com/questions/508881/what-is-the-difference-between-grep-pgrep-egrep-fgrep

## 使用 egrep 在数据集中显示“纯”单词

为简单起见，让我们处理一个文本字符串，这样我们就可以在寻找解决方案的过程中看到中间结果。让我们按如下方式初始化变量 `x`：

```
x="ghi abc Ghi 123 #def5 123z"
```

第一步是将 `x` 拆分为单词：

```
echo $x |tr -s ' ' '\n'
```

输出结果如下：

```
ghi
abc
Ghi
123
#def5
123z
```

第二步是使用正则表达式 `^[a-zA-Z]+` 调用 `egrep`，该表达式匹配任何由一个或多个大写和/或小写字母（且不含其他字符）组成的字符串：

```
echo $x |tr -s ' ' '\n' |egrep "^[a-zA-Z]+$"
```

输出结果如下：

```
ghi
abc
Ghi
```

如果你还想对输出进行排序并仅打印唯一的单词，请使用此命令：

```
echo $x |tr -s ' ' '\n' |egrep "^[a-zA-Z]+$" |sort | uniq
```

输出结果如下：

```
123
123z
Ghi
abc
ghi
```

如果你想从变量 x 中仅提取整数，请使用此命令：

```
echo $x |tr -s ' ' '\n' |egrep "^[0-9]+$" |sort | uniq
```

输出结果如下：

```
123
```

如果你想从变量 x 中提取字母数字单词，请使用此命令：

```
echo $x |tr -s ' ' '\n' |egrep "^[a-zA-Z0-9]+$" |sort | uniq
```

输出结果如下：

```
123
123z
Ghi
abc
ghi
```

请注意，ASCII 排序序列将数字放在大写字母之前，而大写字母又放在小写字母之前，原因如下：0 到 9 的十六进制值是 0x30 到 0x39，A–Z 中的大写字母是十六进制 0x41 到 0x5a，a–z 中的小写字母是十六进制 0x61 到 0x7a。

你可以将 `echo $x` 替换为一个数据集，以仅从该数据集中检索字母字符串。

## fgrep 命令

`fgrep`（“快速 grep”）与 `grep -F` 相同，尽管 `fgrep` 已被弃用，但为了允许依赖它们的历史应用程序无需修改即可运行，它仍然受到支持。此外，一些较旧的系统可能不支持 `grep` 命令的 `-F` 选项，因此它们使用 `fgrep` 命令。如果你确实想了解更多关于 `fgrep` 命令的信息，请在互联网上搜索教程。

## 删除包含缺失值的行

本节中的代码示例向你展示如何使用 `awk` 命令来分割数据集中行中的逗号分隔字段，其中字段可以包含任意深度的嵌套引号。

清单 5.7 显示了 `titanic.csv` 中的一些行，清单 5.8 显示了文件 `delete-empty-cols-grep.sh` 的内容，该文件向你展示如何创建一个仅包含完全填充了数据值的行的新数据集。

### 清单 5.7：titanic.csv

```
survived,pclass,sex,age,sibsp,parch,fare,embarked,class,who,adult_male,deck,embark_town,alive,alone
0,3,male,22.0,1,0,7.25,S,Third,man,True,,Southampton,no,False
1,1,female,38.0,1,0,71.2833,C,First,woman,False,C,Cherbourg,yes,False
1,3,female,26.0,0,0,7.925,S,Third,woman,False,,Southampton,yes,True
1,1,female,35.0,1,0,53.1,S,First,woman,False,C,Southampton,yes,False
0,3,male,35.0,0,0,8.05,S,Third,man,True,,Southampton,no,True
0,3,male,,0,0,8.4583,Q,Third,man,True,,Queenstown,no,True
// 为简洁起见省略了行
0,3,male,25.0,0,0,7.05,S,Third,man,True,,Southampton,no,True
0,3,female,39.0,0,5,29.125,Q,Third,woman,False,,Queenstown,no,False
0,2,male,27.0,0,0,13.0,S,Second,man,True,,Southampton,no,True
1,1,female,19.0,0,0,30.0,S,First,woman,False,B,Southampton,yes,True
0,3,female,,1,2,23.45,S,Third,woman,False,,Southampton,no,False
1,1,male,26.0,0,0,30.0,C,First,man,True,C,Cherbourg,yes,True
0,3,male,32.0,0,0,7.75,Q,Third,man,True,,Queenstown,no,True
```

### 清单 5.8：delete-empty-cols-grep.sh

```
#field5,field4,field3, "field2,foo,bar",field1,field6,field7,"fieldZ"
input="titanic.csv"
output="titanic_clean.csv"

row_count1=`wc $input | awk '{print $1}'`
echo "Number of input rows: $row_count1"

# 将此代码与第6章中的awk示例进行比较：
cat $input |grep -v ",," > $output

row_count2=`wc $output | awk '{print $1}'`
echo "Number of output rows: $row_count2"

echo
echo "=> $input 中的前五行："
cat $input |head -6 |tail -5
echo "-------------------------"
echo
echo "=> $output 中的前五行："
cat $output |head -6 |tail -5
echo ""
```

清单 5.8 首先使用值 titanic.csv 和 titanic_clean.csv 分别初始化变量 input 和 output。接下来，变量 row_count1 使用输入文件的行数进行初始化，然后打印其值。

下一个代码片段使用 cat 命令和 grep 命令的组合来查找所有不包含两个连续逗号（代表缺失值）的行，并将该行列表重定向到输出文件。与变量 row_count1 类似，变量 row_count2 被初始化并打印其值。

清单 5.8 中的下一个代码块使用 cat、head 和 tail 命令的组合来提取输入文件的前六行，然后提取前面输出的最后五行，这提取的是第 2 到 6 行，而不是第 1 到 5 行。

类似地，清单 5.8 中的最后一个代码块使用 cat、head 和 tail 命令的组合来提取输出文件的前六行，然后提取前面输出的最后五行，这提取的是第 2 到 6 行，而不是第 1 到 5 行。运行清单 5.8 中的代码，你将看到以下输出：

```
Number of input rows: 892
Number of output rows: 183

=> titanic.csv 中的前五行：
0,3,male,22.0,1,0,7.25,S,Third,man,True,,Southampton,no,False
1,1,female,38.0,1,0,71.2833,C,First,woman,False,C,Cherbourg,yes,False
1,3,female,26.0,0,0,7.925,S,Third,woman,False,,Southampton,yes,True
1,1,female,35.0,1,0,53.1,S,First,woman,False,C,Southampton,yes,False
0,3,male,35.0,0,0,8.05,S,Third,man,True,,Southampton,no,True
-----------------------------------
=> titanic_clean.csv 中的前五行：
1,1,female,38.0,1,0,71.2833,C,First,woman,False,C,Cherbourg,yes,False
1,1,female,35.0,1,0,53.1,S,First,woman,False,C,Southampton,yes,False
0,1,male,54.0,0,0,51.8625,S,First,man,True,E,Southampton,no,True
1,3,female,4.0,1,1,16.7,S,Third,child,False,G,Southampton,yes,False
1,1,female,58.0,0,0,26.55,S,First,woman,False,C,Southampton,yes,True
```

在第 6 章中，你将看到如何使用 `awk` 命令执行相同的任务，你可能会惊讶地发现，对于这个任务，使用 `grep` 命令的解决方案实际上比使用 `awk` 命令更简单。

## 一个简单的用例

本节中的代码示例向你展示如何使用 `grep` 命令在数据集中查找特定行，然后“合并”行对以创建一个新数据集。这非常类似于关系数据库中的“连接”命令所做的工作。清单 5.9 显示了包含初始数据集的文件 `test1.csv` 的内容。

### 清单 5.9：test1.csv

```
F1,F2,F3,M0,M1,M2,M3,M4,M5,M6,M7,M8,M9,M10,M11,M12
1,KLM,,1.4,,0.8,,1.2,,1.1,,,2.2,,,1.4
1,KLMAB,,0.05,,0.04,,0.05,,0.04,,,0.07,,,0.05
1,TP,,7.4,,7.7,,7.6,,7.6,,8.0,,,7.3
1,XYZ,,4.03,3.96,,3.99,,3.84,4.12,,,,4.04,,
2,KLM,,0.9,0.7,,0.6,,0.8,0.5,,,,0.5,,
2,KLMAB,,0.04,0.04,,0.03,,0.04,0.03,,,,0.03,,
2,EGFR,,99,99,,99,,99,99,,,,99,,
2,TP,,6.6,6.7,,6.9,,6.6,7.1,,,,7.0,,
3,KLM,,0.9,0.1,,0.5,,0.7,,0.7,,,0.9,,
3,KLMAB,,0.04,0.01,,0.02,,0.03,,0.03,,,0.03,,
3,PLT,,224,248,,228,,251,,273,,,206,,
3,XYZ,,4.36,4.28,,4.58,,4.39,,4.85,,,4.47,,
3,RDW,,13.6,13.7,,13.8,,14.1,,14.0,,,13.4,,
3,WBC,,3.9,6.5,,5.0,,4.7,,3.7,,,3.9,,
3,A1C,,5.5,5.6,,5.7,,5.6,,5.5,,,5.3,,
4,KLM,,1.2,,0.6,,0.8,0.7,,,0.9,,,1.0,
4,TP,,7.6,,7.8,,7.6,7.3,,,7.7,,,7.7,
5,KLM,,0.7,,0.8,,1.0,0.8,,0.5,,,1.1,,
5,KLM,,0.03,,0.03,,0.04,0.04,,0.02,,,0.04,,
5,TP,,7.0,,7.4,,7.3,7.6,,7.3,,,7.5,,
5,XYZ,,4.73,,4.48,,4.49,4.40,,,4.59,,,4.63,
```

清单 5.10 显示了文件 joinlines.sh 的内容，该文件说明了如何合并 joinlines.csv 中的匹配行对。

### 清单 5.10：joinlines.sh

```
inputfile="test1.csv"
outputfile="joinedlines.csv"
tmpfile2="tmpfile2"

# 要匹配的模式：
klm1="1,KLM,"
klm5="5,KLM,"
xyz1="1,XYZ,"
xyz5="5,XYZ,"

#输出：
#klm1,xyz1
#klm5,xyz5

# 步骤1：使用CSV文件匹配模式：
klm1line="`grep $klm1 $inputfile`"
klm5line="`grep $klm5 $inputfile`"
xyz1line="`grep $xyz1 $inputfile`"
# $xyz5 匹配2行（我们想要第一行）：
grep $xyz5 $inputfile > $tmpfile2
xyz5line="`head -1 $tmpfile2`"
echo "klm1line: $klm1line"
echo "klm5line: $klm5line"
echo "xyz1line: $xyz1line"
echo "xyz5line: $xyz5line"
```

## 步骤3：创建汇总文件：
```bash
echo "$klm1line" | tr -d '\n' > $outputfile
echo "$xyz1line" >> $outputfile
echo "$klm5line" | tr -d '\n' >> $outputfile
echo "$xyz5line" >> $outputfile
echo; echo
```

运行清单5.10中的shell脚本后，输出如下：
```
1,KLM,,1.4,,0.8,,1.2,,1.1,,2.2,,,1.41,
XYZ,,4.03,3.96,,3.99,,3.84,4.12,,,,4.04,,
5,KLM,,0.7,,0.8,,1.0,0.8,,0.5,,,1.1,,5,K
LM,,0.03,,0.03,,0.04,0.04,,0.02,,,0.04,,5,
XYZ,,4.73,,4.48,,4.49,4.40,,,4.59,,,4.63,
```

如你所见，本节的任务通过`grep`命令即可轻松解决。请注意，处理输出中的空字段需要进行额外的数据清理。

至此，本章关于`grep`命令的部分就结束了。下一部分将讨论`sed`命令，并通过各种示例展示其部分功能。

## 什么是 sed 命令？

`sed`（“流编辑器”）是一个实用工具，其许多命令源自`ed`行编辑器（`ed`是第一个Unix文本编辑器）。`sed`命令是一个“非交互式”的面向流的编辑器，可用于通过shell脚本自动化编辑。这种能够修改整个数据流（可以是多个文件的内容，方式类似于`grep`的行为）的能力，就像你在编辑器内部操作一样，在现代编程语言中并不常见。这种行为提供了一些在其他地方不易复制的功能，同时在如何接受数据、输出数据以及使用正则表达式进行模式匹配方面，其行为与其他任何命令（如`grep`、`cat`、`ls`和`find`）完全相同。

`sed`的一些更常见用途包括打印匹配行、删除匹配行以及查找/替换匹配的字符串或正则表达式。

### sed 执行周期

每当你调用`sed`命令时，一个执行周期指的是指定并执行各种选项，直到到达文件/输入的末尾。具体来说，一个执行周期执行以下步骤：

-   从`stdin/file`读取一整行。
-   移除任何尾随的换行符。
-   将该行放入其模式缓冲区。
-   根据提供的命令修改模式缓冲区。
-   将模式缓冲区打印到`stdout`。

## 使用 sed 匹配字符串模式

`sed`命令要求你指定一个字符串来匹配文件中的行。例如，假设文件`numbers.txt`包含以下行：

```
1
2
123
3
five
4
```

以下`sed`命令打印所有包含字符串3的行：

```bash
cat numbers.txt |sed -n "/3/p"
```

产生相同结果的另一种方式：

```bash
sed -n "/3/p" numbers.txt
```

在两种情况下，上述命令的输出如下：

```
123
3
```

正如我们之前在其他命令中看到的，直接使用`sed`命令读取文件总是比通过不同命令管道传输更高效。如果另一个命令能增加价值（例如添加行号、删除空行或其他类似的有用操作），你可以从另一个命令“喂”数据给它。

`-n`选项抑制所有输出，而`p`选项打印匹配的行。如果你省略`-n`选项，那么每一行都会被打印，并且`p`选项会导致匹配的行再次被打印。因此，如果你执行以下命令：

```bash
sed "/3/p" numbers.txt
```

输出（冒号右侧的数据）如下。请注意，冒号左侧的标签显示了数据的来源，以说明`sed`的“一次一行”行为。

```
Basic stream output :1
Basic stream output :2
Basic stream output :123
Pattern Matched text:123
Basic stream output :3
Pattern Matched text:3
Basic stream output :five
Basic stream output :4
```

也可以匹配两个模式并打印匹配行之间的所有内容：

```bash
sed -n "/123/,/five/p" numbers.txt
```

上述命令的输出（123和five之间的所有行，包括它们）如下：
```
123
3
five
```

## 使用 sed 替换字符串模式

本节中的示例说明了如何使用sed用新文本替换现有的文本模式。

```bash
x="abc"
echo $x |sed "s/abc/def/"
```

上述代码片段的输出如下：
```
def
```

在前面的命令中，你指示sed将第一个文本模式（/abc）替换为第二个模式（/def），并且没有进一步的指令（/g"）。

删除文本模式只需将第二个模式留空即可：

```bash
echo "abcdefabc" |sed "s/abc//"
```

结果如下：
```
defabc
```

如你所见，这只会删除模式的第一次出现。你可以通过添加“全局”终端指令（/g"）来删除模式的所有出现：

```bash
echo "abcdefabc" |sed "s/abc//g"
```

上述命令的结果如下：
```
def
```

请注意，我们使用此命令直接操作主数据流，因为我们没有使用-n标签。你也可以使用-n抑制主数据流并打印替换结果，如果使用终端p（打印）指令，可以达到相同的输出：

```bash
echo "abcdefabc" |sed -n "s/abc//gp"
```
```
def
```

对于替换，两种语法都可以，但对于其他命令来说，情况并非总是如此。

你也可以通过使用数字元字符作为正则表达式匹配模式（来自第1章）来删除数字而不是字母：

```bash
ls svcc1234.txt |sed "s/[0-9]//g"
ls svcc1234.txt |sed -n "s/[0-9]//gp"
```

上述两个命令中任一个的结果如下：
```
svcc.txt
```

回想一下，文件`columns4.txt`包含以下文本：

```
123 ONE TWO
456 three four
ONE TWO THREE FOUR
five 123 six
one two three
four five
```

以下`sed`命令被指示识别从第1行到第3行（包括）的行（"1,3"），并从输出中删除（"d"）它们：

```bash
cat columns4.txt | sed "1,3d"
```

输出如下：

```
five 123 six
one two three
four five
```

以下`sed`命令删除一系列行，从匹配123的行开始，一直持续到文件中匹配字符串five的行（并删除所有中间行）。语法应该从前面的匹配示例中熟悉：

```bash
sed "/123/,/five/d" columns4.txt
```

输出如下：

```
one two three
four five
```

## 从字符串或文件中替换元音

以下代码片段向你展示了使用`sed`命令替换字符串中的多个元音是多么简单：

```bash
echo "hello" | sed "s/[aeio]/u/g"
```

上述代码片段的输出如下：

```
hullu
```

## 从字符串中删除多个数字和字母

假设我们有一个变量x，定义如下：

```bash
x="a123zAB 10x b 20 c 300 d 40w00"
```

回想一下，一个整数由一个或多个数字组成，因此它匹配正则表达式`[0-9]+`，该表达式匹配一个或多个数字。然而，你需要指定正则表达式`[0-9]*`来从变量x中删除每个数字：

```bash
echo $x | sed "s/[0-9]//g"
```

上述命令的输出如下：

```
azAB x b c d w
```

以下命令从变量x中删除所有小写字母：
```bash
echo $x | sed "s/[a-z]*//g"
```
上述命令的输出如下：
```
123AB 10 20 300 4000
```
以下命令从变量x中删除所有小写和大写字母：
```bash
echo $x | sed "s/[a-z][A-Z]*//g"
```
上述命令的输出如下：
```
123 10 20 300 4000
```

## 使用 sed 进行搜索和替换

上一节向你展示了如何使用数字范围或一对字符串，根据起始行和结束行删除文本文件的一系列行。由于删除只是用空结果替换你匹配的内容，现在应该清楚，替换活动涉及用能实现你期望结果的内容填充命令的该部分。本节包含各种示例，说明如何获得你想要的确切替换。

以下示例说明了如何在sed中将小写`abc`转换为大写`ABC`：
```bash
echo "abc" | sed "s/abc/ABC/"
```
上述命令的输出如下（仅对`abc`的一个实例有效）：
```
ABC
```
```bash
echo "abcdeabc" | sed "s/abc/ABC/g"
```
上述命令的输出如下（`/g`表示它对`abc`的每个实例都有效）：
```
ABCdefABC
```
以下`sed`表达式执行三个连续的替换，使用`-e`将它们串联起来。它恰好将一个（第一个）a改为A，一个b改为B，一个c改为C：
```bash
echo "abcde" | sed -e "s/a/A/" -e "s/b/B/" -e "s/c/C/"
```
上述命令的输出如下：
```
ABCde
```
显然，你可以使用以下`sed`表达式，将三个替换合并为一个替换：
```bash
echo "abcde" | sed "s/abc/ABC/"
```
然而，当你需要执行无法合并为单个替换的更复杂替换时，`-e`开关就很有用。

"/"字符并不是`sed`支持的唯一分隔符，当字符串包含"/"字符时，这很有用。例如，你可以使用此命令反转`/aa/bb/cc/`的顺序：
```bash
echo "/aa/bb/cc" | sed -n "s#/aa/bb/cc#/cc/bb/aa/#p"
```

## 包含多个分隔符的数据集

清单 5.14 展示了数据集 `delimiter1.txt` 的内容，该文件包含多个分隔符：`|`、`.` 和 `^`。清单 5.15 展示了 `delimiter1.sh` 的内容，说明了如何将 `delimiter1.txt` 中的各种分隔符替换为单个逗号分隔符（`,`）。

**清单 5.14：delimiter1.txt**

```
1000|Jane:Edwards^Sales
2000|Tom:Smith^Development
3000|Dave:Del Ray^Marketing
```

**清单 5.15：delimiter1.sh**

```
inputfile="delimiter1.txt"
cat $inputfile | sed -e 's/:/,/' -e 's/|/,/' -e 's/\^/,/'
```

如你所见，清单 5.15 中的第二行虽然简单却功能强大：你可以根据需要扩展 `sed` 命令，添加任意多个分隔符，从而创建一个值之间只有单一逗号分隔符的数据集。清单 5.15 的输出如下所示：

```
1000,Jane,Edwards,Sales
2000,Tom,Smith,Development
3000,Dave,Del Ray,Marketing
```

请务必记住，除非你已确认新的分隔符*未被使用*，否则这种转换可能不太安全。为此，`grep` 命令很有用（你希望结果为零）：

```
grep -c ',' $inputfile
0
```

## sed 中有用的开关

当你将 `-n`、`-e` 和 `-i` 这三个命令行开关与 `sed` 命令一起指定时，它们非常有用。当你想抑制基本流输出的打印时，指定 `-n`：

```
sed -n 's/foo/bar/'
```

当你只想匹配结果时，指定 `-n` 并以 `/p` 结尾：

```
sed -n 's/foo/bar/p'
```

我们之前简要介绍了使用 `-e` 进行多次替换，但它也可以用于组合其他命令。这种语法让我们在上一个示例中分隔命令：

```
sed -n -e 's/foo/bar/' -e 'p'
```

一个更高级的示例展示了 `sed` 的灵活性，涉及在固定位置数后插入一个字符。例如，考虑以下代码片段：

```
echo "ABCDEFGHIJKLMNOPQRSTUVWXYZ" | sed "s/.\{3\}/&\n/g"
```

上述命令的输出如下：

```
ABCnDEFnGHInJKLnMNOnPQRnSTUnVWXnYZ
```

虽然上面的示例看起来不是特别有用，但考虑一个没有换行符的大型文本流（所有内容都在一行上）。你可以使用类似这样的方法插入换行符或其他内容，将数据分解成更易于处理的块。即使你不知道语法，也可以通过查看命令的每个元素并与输出进行比较，来准确理解 `sed` 的工作原理。（有时你会遇到非常复杂的 `sed` 指令，代码中没有任何文档说明。）

输出每三个字符后发生变化，我们知道点（`.`）匹配任何单个字符，所以 `.{3}` 一定是在告诉它这样做（使用转义斜杠 `\`，因为方括号是 `sed` 的特殊字符，如果我们直接写 `.{3}`，它将无法正确解释）。替换列中的 `n` 很清楚，所以 `&\` 一定是在以某种方式告诉它插入一个字符而不是替换它。当然，末尾的 `g` 命令表示重复。为了澄清并确认这些猜测，你可以根据推断进行互联网搜索。

## 处理数据集

`sed` 工具对于操作文本文件的内容非常有用。例如，你可以打印行范围、匹配正则表达式的行子集。你还可以对文本文件中的行执行搜索和替换。本节包含说明如何执行此类功能的示例。

### 打印行

清单 5.16 展示了 `test4.txt`（双倍行距）的内容，本节中的几个示例将使用该文件。

**清单 5.16：test4.txt**

```
abc

def

abc

abc
```

以下代码片段打印 `test4.txt` 中的前 3 行（我们在删除行时使用过这种语法，它对于打印同样有用）：

```
cat test4.txt | sed -n "1,3p"
```

上述代码片段的输出如下（第二行是空行）：

```
abc

def
```

以下代码片段打印 `test4.txt` 中的第 3 到第 5 行：

```
cat test4.txt | sed -n "3,5p"
```

上述代码片段的输出如下：

```
def

abc
```

以下代码片段利用基本输出流和第二个匹配流来复制 `test4.txt` 中的每一行（包括空行）：

```
cat test4.txt | sed "p"
```

上述代码片段的输出如下：

```
abc
abc

def
def

abc
abc

abc
abc
```

以下代码片段打印前三行，然后将字符串 abc 大写，在最终输出中复制 ABC，因为我们没有使用 -n 并且在第二个 `sed` 命令中没有以 `/p` 结尾。请记住，`/p` 只打印与 `sed` 命令匹配的文本，而基本输出打印整个文件，这就是为什么 def 没有被复制：

```
cat test4.txt | sed -n "1,3p" | sed "s/abc/ABC/p"
```

```
ABC
ABC

def
```

### 字符类与 sed

你也可以将正则表达式与 `sed` 一起使用。作为提醒，以下是 `columns4.txt` 的内容：

```
123 ONE TWO
456 three four
ONE TWO THREE FOUR
five 123 six
one two three
four five
```

作为涉及 `sed` 和字符类的第一个示例，以下代码片段说明了如何匹配包含小写字母的行：

```
cat columns4.txt | sed -n '/[0-9]/p'
```

上述代码片段的输出如下：

```
123 ONE TWO
456 three four
five 123 six
```

以下代码片段说明了如何匹配包含小写字母的行：

```
cat columns4.txt | sed -n '/[a-z]/p'
```

上述代码片段的输出如下：

```
456 three four
five 123 six
one two three
four five
```

以下代码片段说明了如何匹配包含数字 4、5 或 6 的行：

```
cat columns4.txt | sed -n '/[4-6]/p'
```

上述代码片段的输出如下：

```
456 three four
```

以下代码片段说明了如何匹配以任意两个字符开头后跟 EE 的行：

```
cat columns4.txt | sed -n '/^.\{2\}EE*/p'
```

上述代码片段的输出如下：

```
ONE TWO THREE FOUR
```

## 移除控制字符

清单 5.17 展示了 `controlchars.txt` 的内容，该文件包含 `^M` 控制字符。本节中的代码示例向你展示如何通过 `sed` 移除控制字符，就像移除任何其他字符一样。

**清单 5.17：controlchars.txt**

```
1 carriage return^M
2 carriage return^M
1 tab character^I
```

以下命令从文本文件 `controlchars.txt` 中移除回车符和制表符：

```
cat controlchars.txt | sed "s/^M//" | sed "s/\t//"
```

在上面的代码片段中，你看不到第二个 `sed` 命令中的制表符；但是，如果你将输出重定向到文件 `nocontrol1.txt`，你可以通过输入以下命令查看这个新文件中没有嵌入的控制字符：

```
cat -t nocontrol1.txt
```

## 在数据集中统计单词

清单 5.18 展示了 `WordCountInFile.sh` 的内容，该脚本演示了如何组合各种 Bash 命令来统计文件中的单词（及其出现次数）。

**清单 5.18: wordcountinfile.sh**

```
# 文件内容通过 "tr" 命令转换为小写
# sed 移除逗号和句点，然后将空格转换为换行符
# uniq 需要每个单词单独一行才能正确统计单词
# uniq 过滤出唯一的单词及其出现次数
# 最后的 sort 按单词计数排序数据。

cat "$1" | xargs -n1 | tr A-Z a-z | \
sed -e 's/\./ /g' -e 's/,/ /g' -e 's/ / /g' | \
sort | uniq -c | sort -nr
```

前面的多行命令执行以下操作：

- 列出文件中每一行的每个单词
- 将字符转换为小写
- 过滤掉句点和逗号
- 将单词之间的空格更改为换行符
- 移除重复项并按数值排序

## sed 中的反向引用

在本章描述 `grep` 的第一部分中，你了解了反向引用，`sed` 命令也具有类似的功能。主要区别在于，反向引用也可以在命令的替换部分使用。

以下 `sed` 命令匹配连续的 "a" 字母并打印四个：

```
echo "aa" |sed -n "s#\([a-z]\)\1#\1\1\1\1#p"
```

前面代码片段的输出如下：

```
aaaa
```

以下 `sed` 命令将所有重复的字母对替换为字母 aa：

```
echo "aa/bb/cc" |sed -n "s#\(aa\)/\(bb\)/\(cc\)#\1/\1/\1/#p"
```

前面 `sed` 命令的输出如下（注意末尾的 "/" 字符）：

```
aa/aa/aa/
```

以下命令在四位数中插入逗号：

```
echo "1234" |sed -n "s@\([0-9]\)\([0-9]\)\([0-9]\)\([0-9]\)@\1,\2\3\4@p"
```

前面的 `sed` 命令使用 `@` 字符作为分隔符。字符类 `[0-9]` 匹配单个数字。由于输入字符串 `1234` 中有四个数字，字符类 `[0-9]` 重复了 4 次，每个数字的值存储在 `\1`、`\2`、`\3` 和 `\4` 中。前面 `sed` 命令的输出如下：

```
1,234
```

一个更通用的 `sed` 表达式，可以在五位数中插入逗号：

```
echo "12345" | sed 's/\([0-9]\{3\}\)$/,\1/g;s/^,//'
```

前面命令的输出如下：

```
12,345
```

## 单行 sed 命令

本节旨在展示更多可以用单行 `sed` 解决的有用问题，并让你接触更多可以混合搭配以解决相关任务的开关和参数。此外，`sed` 支持其他选项（超出本书范围）来执行许多其他任务，其中一些任务很复杂，相应地也很复杂。如果你遇到本章示例中未涉及但看起来像是 `sed` 可能处理的事情，那么它很可能确实可以处理：在网上搜索“如何在 sed 中执行 <xxx>”可能会为你指明正确的方向，或者找到一个有用的替代 Bash 命令。

清单 5.19 展示了本节中一些 `sed` 命令引用的 `data4.txt` 的内容。请注意，一些示例包含本章前面未讨论的选项：它们被包含在内，以防你需要所需的功能（你可以通过阅读在线教程找到更多细节）。

**清单 5.19: data4.txt**

```
hello world4
    hello world5 two
hello world6 three
    hello world4 four
line five
line six
line seven
```

使用此命令打印 `data4.txt` 的第一行：

```
sed q < data4.txt
```

输出如下：

```
hello world4
```

使用此命令打印 `data4.txt` 的前三行：

```
sed 3q < data4.txt
```

输出如下：

```
hello world4
  hello world5 two
hello world6 three
```

使用此命令打印 `data4.txt` 的最后一行：

```
sed '$!d' < data4.txt
```

输出如下：

```
line seven
```

你也可以使用此代码片段打印最后一行：

```
sed -n '$p' < data4.txt
```

使用此命令打印 `data4.txt` 的最后两行：

```
sed '$!N;$!D' <data4.txt
```

输出如下：

```
line six
line seven
```

使用此命令打印 `data4.txt` 中不包含 `world` 的行：

```
sed '/world/d' < data4.txt
```

输出如下：

```
line five
line six
line seven
```

使用此命令打印 `data4.txt` 中包含单词 `world` 的行的重复项：

```
sed '/world/p' < data4.txt
```

前面代码片段的输出如下：

```
hello world4
hello world4
  hello world5 two
  hello world5 two
hello world6 three
hello world6 three
    hello world4 four
    hello world4 four
line five
line six
line seven
```

使用此命令打印 `data4.txt` 的第五行：

```
sed -n '5p' < data4.txt
```

前面代码片段的输出如下：

```
line five
```

使用此命令打印 `data4.txt` 的内容并复制第五行：

```
sed '5p' < data4.txt
```

前面代码片段的输出如下：

```
hello world4
    hello world5 two
hello world6 three
        hello world4 four
line five
line five
line six
line seven
```

使用此命令打印 `data4.txt` 的第四行到第六行：

```
sed -n '4,6p' < data4.txt
```

前面代码片段的输出如下：

```
        hello world4 four
line five
line six
```

使用此命令删除 `data4.txt` 的第四行到第六行：

```
sed '4,6d' < data4.txt
```

前面代码片段的输出如下：

```
hello world4
    hello world5 two
hello world6 three
line seven
```

使用此命令删除 `data4.txt` 中 `world6` 和 `six` 之间的行段：

```
sed '/world6/,/six/d' < data4.txt
```

前面代码片段的输出如下：

```
hello world4
    hello world5 two
line seven
```

使用此命令打印 `data4.txt` 中 `world6` 和 `six` 之间的行段：

```
sed -n '/world6/,/six/p' < data4.txt
```

前面代码片段的输出如下：

```
hello world6 three
    hello world4 four
line five
line six
```

使用此命令打印 `data4.txt` 的内容 *并* 复制 `world6` 和 `six` 之间的行段：

```
sed '/world6/,/six/p' < data4.txt
```

前面代码片段的输出如下：

```
hello world4
    hello world5 two
hello world6 three
hello world6 three
    hello world4 four
    hello world4 four
line five
line five
line six
line six
line seven
```

使用此命令删除 `data4.txt` 中的偶数行：

```
sed 'n;d;' <data4.txt
```

前面代码片段的输出如下：

```
hello world4
hello world6 three
line five
line seven
```

使用此命令将字母 a 到 m 替换为 ","：

```
sed "s/[a-m]/,/g" <data4.txt
```

前面代码片段的输出如下：

```
,,,,o wor,,4
    ,,,,o wor,,5 two
,,,,o wor,,6 t,r,,
    ,,,,o wor,,4 ,our
,,n, ,,v,
,,n, s,x
,,n, s,v,n
```

使用此命令将字母 a 到 m 替换为字符 ",@#"：

```
sed "s/[a-m]/,@#/g" <data4.txt
```

前面代码片段的输出如下：

```
,@#,@#,@#,@#o wor,@#,@#4
,@#,@#,@#,@#o wor,@#,@#5 two
,@#,@#,@#,@#o wor,@#,@#6 t,@#r,@#,@#
,@#,@#,@#,@#o wor,@#,@#4 ,@#our
,@#,@n,@# ,@#,@v,@#
,@#,@n,@# s,@#x
,@#,@n,@# s,@#v,@#n
```

`sed` 命令不识别转义序列，如 `\t`，这意味着你必须在控制台上实际插入一个制表符。在 Bash shell 的情况下，输入控制字符 `^V`，然后按 `<TAB>` 键以插入 `<TAB>` 字符。

使用此命令删除 `data4.txt` 中的制表符：

```
sed 's/ \t//g' <data4.txt
```

前面代码片段的输出如下：

```
hello world4
hello world5 two
hello world6 three
hello world4 four
line five
line six
line seven
```

使用此命令删除 `data4.txt` 中的制表符和空格：

```
sed 's/ \t//g' <data4.txt
```

前面代码片段的输出如下：

```
helloworld4
helloworld5two
helloworld6three
helloworld4four
linefive
linesix
lineseven
```

使用此命令将 `data4.txt` 的每一行替换为单词 `pasta`：

```
sed 's/.*/\pasta/' < data4.txt
```

前面代码片段的输出如下：

```
pasta
pasta
pasta
pasta
pasta
pasta
pasta
```

使用以下命令在 `data4.txt` 的第三行后插入两个空行，在第五行后插入一个空行：

```
sed '3G;3G;5G' < data4.txt
```

上述代码片段的输出如下：

```
hello world4
    hello world5 two
hello world6 three


        hello world4 four
line five

line six
line seven
```

使用以下命令在 `data4.txt` 的每一行后插入一个空行：

```
sed G < data4.txt
```

上述代码片段的输出如下：

```
hello world4

    hello world5 two

hello world6 three

        hello world4 four

line five

line six

line seven
```

使用以下命令在 `data4.txt` 的每隔一行后插入一个空行：

```
sed n\;G < data4.txt
```

上述代码片段的输出如下：

```
hello world4
    hello world5 two

hello world6 three
        hello world4 four

line five
```

line six

line seven

使用以下命令反转 `data4.txt` 中的行顺序：
`sed '1! G; h;$!d' < data4.txt`

上述 `sed` 命令的输出如下：

```
line seven
line six
line five
    hello world4 four
hello world6 three
    hello world5 two
    hello world4
```

## 使用 sed 命令填充缺失值

本节中的示例向您展示如何在不使用 Python 或 Pandas 的情况下更新数据集中的值。虽然这种方法在某些情况下很有用，但 Pandas 确实提供了显著的功能，通常比基于 Bash 的对应方法更简单。

清单 5.20 向您展示了 `missing-titanic-ages.sh` 的内容，该脚本展示了如何将 `titanic.csv` 数据集中的缺失值替换为字符串 `MISSING`，然后统计 `age` 值缺失的行数。

**清单 5.20：missing-titanic-ages.sh**

```
newfile="titanic-sed.csv"

# this command replaces missing values with MISSING:
cat titanic.csv |sed "s/,/,MISSING,/g" > $newfile

cat $newfile | awk -F"," '
BEGIN { count = 0 }
{
    if ($4 ~ /MISSING/) { count += 1 }
}
END { print "number of missing age values:",count }
'
```

清单 5.20 将变量 `newfile` 初始化为缺失值已替换为字符串 `MISSING` 的 CSV 文件名，后者由以 `cat` 命令开头的后续代码片段执行。

清单 5.20 的下一部分是一个 `awk` 脚本，它将变量 `count` 初始化为值 0，然后每当遇到 `age` 列缺失值的行时，就递增此值。运行清单 5.20 中的代码，您将看到以下输出：
number of missing age values: 177

## 包含 1,000,000 行的数据集

本节中的代码示例向您展示如何使用 `grep` 对包含 1,000,000 行的数据集执行各种比较。

## 数值比较
清单 5.21 向您展示如何检查特定数字（例如 58）以及每行第一个字段中一个、两个或三个相邻数字的出现情况。

**清单 5.21：numeric_comparisons.sh**

```
filename="1000000_HRA_Records_short.csv"
echo "first loop:"
rownum=0
matches=0

while read line
do
field1=`echo $line | cut -d"," -f1`
  if [ rownum > 0 ]
  then
    if [ $field1 > 50 ]
    then
      matches=`expr $matches + 1`
    fi
  fi
  rownum=`expr $rownum + 1`
done < $filename
echo "matching records: $matches"

echo "second loop:"
rownum=0
matches=0
while read line
do
field1=`echo $line | cut -d"," -f1`
field4=`echo $line | cut -d"," -f4`
field5=`echo $line | cut -d"," -f5`

  if [ rownum > 0 ]
  then
    if [ $field1 > 50 -a "$field5" == "Support" ]
    then
        matches=`expr $matches + 1`
    fi
  fi
  rownum=`expr $rownum + 1`
done < $filename
echo "matching records: $matches"
```

清单 5.21 将变量 `newfile` 初始化为 CSV 文件名，然后初始化一些标量值。接下来，一个 `while` 循环处理 CSV 文件中的每一行（第一行除外），并将变量 `field1` 的值初始化为逗号分隔的 CSV 文件第一个字段的内容。如果 `field1` 大于 50，则变量 `matches` 递增。

清单 5.21 的下一部分是另一个 `while` 循环，它处理 CSV 文件中的每一行（第一行除外），然后使用以下代码块提取第一个、第四个和第五个字段：

```
field1=`echo $line | cut -d"," -f1`
field4=`echo $line | cut -d"," -f4`
field5=`echo $line | cut -d"," -f5`
```

接下来，一个条件语句检查 `field1` 的值是否大于 40 且 `field5` 的值是否等于字符串 Support，如下所示：

```
if [ $field1 > 40 -a "$field5" == "Support" ]
```

如果上述语句为真，则变量 `matches` 递增。`while` 循环中的最后一个代码片段更新变量 `rownum` 的值，然后处理 CSV 文件中的下一行。运行清单 5.21 中的代码，您将看到以下输出：

```
first loop:
matching records: 1001
second loop:
matching records: 153
```

## 统计相邻数字

清单 5.22 向您展示如何查找特定数字（例如 58）以及每行第一个字段中一个、两个或三个相邻数字的出现情况。

**清单 5.22：adjacent_digits.sh**

```
filename="1000000_HRA_Records.csv"

echo "first:"
grep 58 $filename |wc
echo

echo "second:"
grep "[0-9]" $filename |wc
echo

echo "third:"
grep "[0-9][0-9]" $filename |wc
echo

echo "fourth:"
grep "[0-9][0-9][0-9]" $filename |wc
```

清单 5.22 将变量 filename 初始化为 CSV 文件名，后跟四个包含 grep 命令和 wc 命令组合的代码块。第一个块确定包含字符串 58 的行数，而第二个代码块确定 CSV 文件中包含数字的行数。第三个块确定包含两个连续数字的行数，而第四个代码块确定 CSV 文件中包含三个连续数字的行数。运行清单 5.22 中的代码，您将看到以下输出：

```
first:
 161740  453166 25044202

second:
 1000001 2799978 154857624

third:
 1000001 2799978 154857624

fourth:
 1000000 2799977 154857110
```

## 平均支持率

清单 5.23 使用 Bash 命令 echo、cut 和 expr 来计算年龄超过 50 岁且在支持部门的人员的平均费率。

**清单 5.23：average_rate.sh**

```
filename="1000000_HRA_Records.csv"

rownum=0
matches=0
total=0
num_records=0
min_rate=99999
max_rate=0

while read line
do
    if [ $rownum -gt 0 ]
    then
        field1=`echo $line | cut -d"," -f1`
        field4=`echo $line | cut -d"," -f4`
        field5=`echo $line | cut -d"," -f5`

        if [ $field1 > 40 -a "$field5" == "Support" ]
        then
            total=`expr $total + $field4`
            num_records=`expr $num_records + 1`

            if [ $min_rate -gt $field4 ]
            then
                min_rate=$field4
            fi

            if [ $max_rate -lt $field4 ]
            then
                max_rate=$field4
            fi
        fi
    fi
    rownum=`expr $rownum + 1`
done < $filename

avg_rate=`expr $total / $num_records`
echo "Number of Records:    $num_records"
echo "Minimum Rate:         $min_rate"
echo "Maximum Rate:         $max_rate"
echo "Sum of All Rates:     $total"
echo "Average Support Rate: $avg_rate"
```

清单 5.23 将变量 `filename` 初始化为 CSV 文件名，后跟初始化一组标量变量。清单 5.23 的主要部分由一个 `while` 循环组成，该循环处理 CSV 文件中第一行之后的每一行，然后使用以下代码块提取第一个、第四个和第五个字段：

```
field1=`echo $line | cut -d"," -f1`
field4=`echo $line | cut -d"," -f4`
field5=`echo $line | cut -d"," -f5`
```

接下来，一个条件语句检查 `field1` 的值是否大于 40 且 `field5` 的值是否等于字符串 Support，如下所示：

```
if [ $field1 > 40 -a "$field5" == "Support" ]
```

如果前面的语句为真，则变量 `total` 和 `num_records` 会相应地更新。另一对简单的 `if` 语句用于判断变量 `min_rate` 和 `max_rate` 的值是否也需要更新。`while` 循环中的最后一个代码片段更新变量 `rownum` 的值，然后处理 CSV 文件中的下一行。

最后的代码块显示了在本代码示例第一部分中初始化的标量变量的值：

```
avg_rate='expr $total / $num_records'
echo "Number of Records:    $num_records"
echo "Minimum Rate:          $min_rate"
echo "Maximum Rate:          $max_rate"
echo "Sum of All Rates:      $total"
echo "Average Support Rate:  $avg_rate"
```

运行清单 5.23 中的代码，你将看到以下输出：

```
Number of Records:    153
Minimum Rate:         107
Maximum Rate:         1489
Sum of All Rates:     118610
Average Support Rate: 775
```

## 总结

本章向你展示了如何使用 `grep` 工具，这是一个功能强大的 Unix 命令，用于在文本字段中搜索字符串。你了解了 `grep` 命令的各种选项，以及如何使用这些选项在文本文件中查找字符串模式的示例。

接下来你学习了 `egrep`，它是 `grep` 命令的一个变体，可以简化和扩展 `grep` 的基本功能，并指出了何时可能选择一个选项而不是另一个。

最后，你学习了如何使用一个文本文件中的键值来搜索另一个文件中匹配的文本行，并使用 `grep` 命令执行了类似连接的操作。

## 第 6 章

### 使用 AWK 处理数据集

本章向你介绍 `awk` 命令，这是一个功能极其强大的工具，用于操作数据和重构数据集。事实上，这个工具功能如此强大，以至于有专门的书籍来介绍 `awk` 工具。`awk` 本质上是一个单命令编程语言，它接受标准输入，给出标准输出，并以与其他 Unix 命令相同的方式使用正则表达式和元字符。这种功能使你能够将 `awk` 与其他命令行工具结合使用。在 `awk` 脚本中包含注释，因为它的多功能性可能使得仅凭快速浏览就难以理解一个 `awk` 脚本。

本章的第一部分对 `awk` 命令进行了非常简要的介绍。你将了解 `awk` 的一些内置变量，以及如何使用 `awk` 操作字符串变量。请注意，其中一些与字符串相关的示例也可以使用其他 Bash 命令来处理。

本章的第二部分向你展示了 `awk` 中的条件逻辑、`while` 循环和 `for` 循环，用于操作数据集中的行和列。本节还向你展示了如何删除数据集中的行和合并行，以及如何将文件内容打印为单行文本。你将看到如何“连接”数据集中的行和行组。

第三部分包含涉及元字符（在第 1 章中介绍）和 `awk` 命令中字符集的代码示例。你还将看到如何在 `awk` 命令中使用条件逻辑来决定是否打印一行文本。

第四部分说明了如何“分割”包含多个以“.”字符作为分隔符的文本字符串，随后是 `awk` 在包含数字数据的文件中执行数值计算（如加法、减法、乘法和除法）的示例。本节还向你展示了 `awk` 中可用的各种数值函数，以及如何在固定列集中打印文本。

第五部分解释了如何对齐数据集中的列，以及如何对齐和合并数据集中的列。你将看到如何删除列、从数据集中选择列的子集，以及处理数据集中的多行记录。本节包含一些单行 awk 命令，这些命令对于操作数据集内容非常有用。

本章的最后一部分包含两个用例，涉及结构化数据集中的嵌套引号和日期格式。

在阅读本章之前，请记住以下几点。首先，本章中的数据集非常短，以便你可以专注于学习 awk 命令丰富的功能集。完成本章后，你可以根据需要组合使用 awk、grep 和 sed 命令来处理你自己的数据集。

包含 25 TB 数据的数据集已通过 awk 成功处理。如果你处理多 TB 的数据集，很可能你会在基于云的环境中处理它们。此外，awk 命令对于涉及几乎任何大小数据集的数据清理任务非常有用，其中一些此类任务的示例在第 7 章中讨论。

### awk 命令

awk（Aho, Weinberger, and Kernighan）命令具有类似 C 的语法，你可以使用此工具对数字和文本字符串执行非常复杂的操作。

顺便提一下，还有 gawk 命令，即 GNU awk，以及 nawk 命令，即“新”awk（本书不讨论这两个命令）。nawk 的一个优点是它允许你从外部设置内部变量的值。

### 控制 awk 的内置变量

awk 命令提供了变量，你可以将其从默认值更改为控制 awk 执行操作的方式。此类变量（及其默认值）的示例包括：FS（" "）、RS（"\n"）、OFS（" "）、ORS（"\n"）、SUBSEP 和 IGNORECASE。变量 FS 和 RS 分别指定字段分隔符和记录分隔符，而变量 OFS 和 ORS 分别指定输出字段分隔符和输出记录分隔符。

你可以将字段分隔符视为我们之前在其他命令中使用的分隔符/IFS。记录分隔符的行为方式类似于 sed 处理单行的方式；例如，sed 可以匹配或删除一系列行，而不是匹配或删除与正则表达式匹配的内容（默认的 awk 记录分隔符是换行符，因此默认情况下 awk 和 sed 在操作和引用文本文件中的行方面具有相似的能力）。

一个简单的例子是，你可以通过将 ORS 从默认的一个换行符更改为两个换行符，在文件的每一行后打印一个空行，如下所示：

```
cat columns.txt | awk 'BEGIN { ORS ="\n\n" } ; { print $0 }'
```

或者，你可以在 awk 脚本的主体中包含一个或多个 print（或 printf）语句，具体取决于你希望在每个输入行后输出中出现的空行数量。事实上，你可以使用条件逻辑在给定的输入行后打印不同数量的空行。

其他内置变量包括 FILENAME（awk 当前正在读取的文件名）、FNR（当前文件中的当前记录号）、NF（当前输入记录中的字段数）和 NR（自程序开始执行以来 awk 已处理的输入记录数）。

有关 `awk` 命令的这些（和其他）参数的更多信息，请查阅在线文档。

### awk 命令是如何工作的？

`awk` 命令一次读取一个记录的输入文件（默认情况下，一个记录是一行）。如果记录与你指定的模式匹配，则执行关联的操作（否则不执行操作）。如果未给出搜索模式，则 `awk` 对输入的每个记录执行给定的操作。如果未给出操作，默认行为是打印所有与给定模式匹配的记录。最后，不带任何操作的空花括号将导致什么也不做；即程序将不会执行默认的打印操作。请注意，操作中的每个语句应以分号分隔。

为了使前一段更容易理解，这里有一些涉及文本字符串和 `awk` 命令的简单示例（结果显示在每个代码片段之后）。`-F` 开关将字段分隔符设置为其后的内容，在本例中是一个空格。开关通常提供对通常需要在 `BEGIN{}` 块内的命令的操作的快捷方式：

```
x="a b c d e"
echo $x |awk -F" " '{print $1}'
a
echo $x |awk -F" " '{print NF}'
5
echo $x |awk -F" " '{print $0}'
a b c d e
echo $x |awk -F" " '{print $3, $1}'
c a
```

让我们将 FS（记录分隔符）更改为空字符串以计算字符串的长度，这次使用 `BEGIN{}` 语法：

```
echo "abcde" | awk 'BEGIN { FS = "" } ; { print NF }'
5
```

以下示例说明了几种将 `test.txt` 指定为 `awk` 命令输入文件的等效方式：

- `awk < test.txt '{ print $1 }'`
- `awk '{ print $1 }' < test.txt`
- `awk '{ print $1 }' test.txt`

这里展示了另一种方式（但正如我们之前讨论的，这可能效率低下，因此仅在 `cat` 命令以某种方式增加价值时才这样做）：

```
cat test.txt | awk '{ print $1 }'
```

前面四种执行相同任务的方式说明了为什么在 `awk` 脚本中包含注释通常是个好主意。下一个查看你代码的人可能不知道/不记得你使用的语法（那个人可能就是你自己）。

## 使用 printf 命令对齐文本

由于 `awk` 是一个包含在单个命令中的编程语言，它也有自己的方式通过 `printf` 命令生成格式化输出。
清单 6.1 显示了 `columns2.txt` 的内容，清单 6.2 显示了 shell 脚本 `AlignColumns1.sh` 的内容，该脚本向你展示了如何对齐文本文件中的列。

**清单 6.1: columns2.txt**

```
one two
three four
one two three four
five six
one two three
four five
```

**清单 6.2: AlignColumns1.sh**

```
awk '
{
    # left-align  $1 on a 10-char column
    # right-align $2 on a 10-char column
    # right-align $3 on a 10-char column
    # right-align $4 on a 10-char column
    printf("%-10s*%10s*%10s*%10s*\n", $1, $2, $3, $4)
}
' columns2.txt
```

清单 6.2 包含一个 `printf()` 语句，用于显示文件 `columns2.txt` 中每一行的前四个字段，每个字段宽度为 10 个字符。
运行清单 6.2 中的代码，输出如下：

```
one        *       two*           *           *
three      *      four*           *           *
one        *       two*      three*      four*
five       *       six*           *           *
one        *       two*      three*           *
four       *      five*           *           *
```

请记住，`printf` 功能相当强大，因此它有自己的语法，这超出了本章的范围。在线搜索可以找到手册页以及关于“如何使用 `printf()` 做 X”的讨论。

## 条件逻辑和控制语句

与其他编程语言一样，`awk` 提供了对条件逻辑（if/else）和控制语句（for/while 循环）的支持。`awk` 是在管道命令流中放入条件逻辑的唯一方法，无需创建、安装自定义可执行 shell 脚本并将其添加到路径中。以下代码块向你展示了如何使用 if/else 逻辑：

```
echo "" | awk '
BEGIN { x = 10 }
{
    if (x % 2 == 0) {
        print "x is even"
    }
    else {
        print "x is odd"
    }
}
'
```

前面的代码块将变量 x 初始化为 10，如果 x 能被 2 整除，则打印 "x is even"，否则打印 "x is odd"。

### while 语句

以下代码块演示了如何在 awk 中使用 while 循环：

```
echo "" | awk '
{
    x = 0
    while(x < 4) {
        print "x:",x
        x = x + 1
    }
}
'
```

前面的代码块生成以下输出：

```
x:0
x:1
x:2
x:3
```

以下代码块演示了如何在 awk 中使用 do while 循环：

```
echo "" | awk '
{
    x = 0

    do {
        print "x:",x
        x = x + 1
    } while(x < 4)
}
'
```

前面的代码块生成以下输出：

```
x: 0
x: 1
x: 2
x: 3
```

### awk 中的 for 循环

清单 6.3 显示了 Loop.sh 的内容，该脚本演示了如何在循环中打印数字列表。请注意，i++ 是在 awk（以及大多数 C 派生语言）中编写 i=i+1 的另一种方式。

**清单 6.3: Loop.sh**

```
awk '
BEGIN {}
{
    for(i=0; i<5; i++) {
        printf("%3d", i)
    }
}
END { print "\n" }
'
```

清单 6.3 包含一个 for 循环，通过 printf() 语句在同一行打印数字。请注意，换行符仅在代码的 END 块中打印。清单 6.3 的输出如下：

```
0 1 2 3 4
```

### 带有 break 语句的 for 循环

以下代码块演示了如何在 awk 的 for 循环中使用 break 语句：

```
echo "" | awk '
{
    for(x=1; x<4; x++) {
        print "x:",x
        if(x == 2) {
            break;
        }
    }
}
'
```

前面的代码块仅在变量 x 的值为 2 之前打印输出，之后循环退出（因为条件逻辑内部的 break）。显示以下输出：

```
x: 1
```

### next 和 continue 语句

以下代码片段演示了如何在 `awk` 的 `for` 循环中使用 `next` 和 `continue`：

```
awk '
{
    /expression1/ { var1 = 5; next }
    /expression2/ { var2 = 7; next }
    /expression3/ { continue }
    // some other code block here
}' somefile
```

当当前行匹配 `expression1` 时，则 `var1` 被赋值为 5，并且 `awk` 读取下一个输入行：因此，`expression2` 和 `expression3` 将不会被测试。如果 `expression1` 不匹配而 `expression2` *确实*匹配，则 `var2` 被赋值为 7，然后 `awk` 将读取下一个输入行。如果只有 `expression3` 产生正匹配，则 `awk` 跳过剩余的代码块并处理下一个输入行。

## 删除数据集中的交替行

清单 6.4 显示了 `linepairs.csv` 的内容，清单 6.5 显示了 `deletelines.sh` 的内容，该脚本演示了如何从数据集 `linepairs.csv` 中打印恰好有两列的交替行。

**清单 6.4: linepairs.csv**

```
a,b,c,d
e,f,g,h
1,2,3,4
5,6,7,8
```

**清单 6.5: deletelines.sh**

```
inputfile="linepairs.csv"
outputfile="linepairsdeleted.csv"
awk ' NR%2 {printf "%s", $0; print ""; next}' < $inputfile > $outputfile
```

清单 6.5 指定 `NR%2` 来确定当前记录号 `NR` 是否能被 2 整除，如果是，则打印当前行，然后指定 `next` 跳过数据集中的下一行。输出被重定向到指定的输出文件，其内容如下：

```
a,b,c,d
1,2,3,4
```

一个稍微更常见的任务涉及合并连续的行，这是下一节的主题。

## 合并数据集中的行

清单 6.6 显示了 `columns.txt` 的内容，清单 6.7 显示了 `ColumnCount1.sh` 的内容，该脚本演示了如何打印文本文件 `columns.txt` 中恰好有两列的行。

**清单 6.6: columns.txt**

```
one two three
one two
one two three four
one
one three
one four
```

**清单 6.7: ColumnCount1.sh**

```
awk '
{
    if( NF == 2 ) { print $0 }
}
' columns.txt
```

清单 6.7 很直接：如果当前记录包含偶数个字段，则打印当前行（即跳过奇数行）。运行清单 6.7 中的代码，输出如下：

```
one two
one three
one four
```

如果你想显示*不*包含 2 列的行，请使用以下代码片段：

```
if( NF != 2 ) { print $0 }
```

**将文件内容打印为单行**

`test4.txt` 的内容如下（注意空行）：

```
abc

def

abc

abc
```

以下代码片段演示了如何将 `test4.txt` 的内容打印为单行：

```
awk '{printf("%s", $0)}' test4.txt
```

前面代码片段的输出如下。在阅读下一段的解释之前，看看你是否能明白发生了什么：

```
Abcdefabcabc
```

解释：这里的 %s 是 printf() 的记录分隔符语法；其后的结束引号意味着记录分隔符是空字段“”。我们 awk 的默认记录分隔符是 /n（换行符）；printf 去除了所有的换行符。空行将完全消失，因为它们只有换行符，所以结果是任何实际文本都将合并在一起，中间没有任何内容。如果我们在 %s 和结束引号之间添加一个空格，那么每个字符块之间都会有一个空格，并且每个换行符都会增加一个额外的空格。

注意以下注释如何帮助理解代码片段：

```
# 通过删除换行符将所有文本合并为单行
awk '{printf("%s", $0)}' test4.txt
```

### 连接文本文件中的行组

清单 6.8 显示了 digits.txt 的内容，清单 6.9 显示了 digits.sh 的内容，该脚本“连接”了文件 digits.txt 中的三个连续文本行。

**清单 6.8: digits.txt**

```
1
2
3
4
5
6
7
8
9
```

**清单 6.9: digits.sh**

```
awk -F" " '{
    printf("%d",$0)
    if(NR % 3 == 0) { printf("\n") }
}' digits.txt
```

清单 6.9 将三个连续的文本行打印在同一行，之后打印一个换行符。这具有“连接”每三个连续文本行的效果。运行 digits.sh 的输出如下：

```
123
456
789
```

### 连接文本文件中的交替行

清单 6.10 显示了 columns2.txt 的内容，清单 6.11 显示了 JoinLines.sh 的内容，该脚本“连接”了文件 columns2.txt 中的两个连续文本行。

## 使用元字符和字符集进行匹配

如果我们能匹配一个简单的模式，我们也能匹配一个正则表达式，就像我们在 `grep` 和 `sed` 中所做的那样。清单 6.14 展示了 `Patterns1.sh` 的内容，该脚本使用元字符来匹配文件 `columns2.txt` 中文本行的开头和结尾。

**清单 6.14: Patterns1.sh**

```
awk '
/^f/    { print $1 }
/two $/ { print $1 }
' columns2.txt
```

运行清单 6.14 的输出如下：

```
one
five
four
```

清单 6.15 展示了 `RemoveColumns.txt` 的内容，其中包含不同列数的行。

**清单 6.15: columns3.txt**

```
123 one two
456 three four
one two three four
five 123 six
one two three
four five
```

清单 6.16 展示了 `MatchAlpha1.sh` 的内容，该脚本匹配以字母字符开头的文本行，以及第二列包含数字字符串的行。

**清单 6.16: MatchAlpha1.sh**

```
awk '
{
    if( $0 ~ /^[0-9]/) { print $0 }
    if( $0 ~ /^[a-z]+ [0-9]/) { print $0 }
}
' columns3.txt
```

清单 6.16 的输出如下：

```
123 one two
456 three four
five 123 six
```

## 使用条件逻辑打印行

清单 6.17 展示了 `products.txt` 的内容，其中包含三列信息。

**清单 6.17: products.txt**

```
MobilePhone 400 new
Tablet 300 new
Tablet 300 used
MobilePhone 200 used
MobilePhone 100 used
```

以下代码片段打印 `products.txt` 中第二列大于 300 的文本行：

```
awk '$2 > 300' products.txt
```

上述代码片段的输出如下：

```
MobilePhone 400 new
```

以下代码片段打印 `products.txt` 中产品为新的文本行：

```
awk '($3 == "new")' products.txt
```

上述代码片段的输出如下：

```
MobilePhone 400 new
Tablet 300 new
```

以下代码片段打印 `products.txt` 中成本等于 300 的文本行的第一列和第三列：

```
awk ' $2 == 300 { print $1, $3 }' products.txt
```

上述代码片段的输出如下：

```
Tablet new
Tablet used
```

以下代码片段打印 `products.txt` 中以字符串 Tablet 开头的文本行的第一列和第三列：

```
awk '/^Tablet/ { print $1, $3 }' products.txt
```

上述代码片段的输出如下：

```
Tablet new
Tablet used
```

## 使用 awk 分割文件名

清单 6.18 展示了 `SplitFilename2.sh` 的内容，该脚本演示了如何分割包含“.”字符的文件名，以增加文件名其中一个组成部分的数值。请注意，此代码仅适用于具有完全符合预期语法的文件名。可以编写更复杂的代码来计算段数，或者，另一种方式是说“更改 .zip 之前的字段”，这只需要文件名格式匹配最后两个部分（<任意结构>.数字.zip）。

**清单 6.18: SplitFilename2.sh**

```
echo "05.20.144q.az.1.zip" | awk -F"." '
{
    f5=$5 + 1
    printf("%s.%s.%s.%s.%s.%s",$1,$2,$3,$4,f5,$6)
}'
```

清单 6.18 的输出如下：

```
05.20.144q.az.2.zip
```

## 使用后缀算术运算符

清单 6.19 展示了 `mixednumbers.txt` 的内容，其中包含后缀运算符，这意味着负号（和/或正号）出现在列值的末尾而不是数字的开头。

**清单 6.19: mixednumbers.txt**

```
324.000-|10|983.000-
453.000-|30|298.000-
783.000-|20|347.000-
```

清单 6.20 展示了 `AddSubtract1.sh` 的内容，该脚本演示了如何对清单 6.19 中的数字行进行求和。

**清单 6.20: AddSubtract1.sh**

```
myFile="mixednumbers.txt"

awk -F"|" '
BEGIN { line = 0; total = 0 }
{
    split($1, arr, "-")
    f1 = arr[1]
    if($1 ~ /-/) { f1 = -f1 }
    line += f1

    split($2, arr, "-")
    f2 = arr[1]
    if($2 ~ /-/) { f2 = -f2 }
    line += f2

    split($3, arr, "-")
    f3 = arr[1]
    if($3 ~ /-/) { f3 = -f3 }
    line += f3

    printf("f1: %d f2: %d f3: %d line: %d\n",f1,f2,f3, line)
    total += line
    line = 0
}
END { print "Total: ",total }
' $myfile
```

清单 6.20 的输出如下。在阅读后面的解释之前，看看你是否能弄清楚代码在做什么：

```
f1: -324 f2: 10 f3: -983 line: -1297
f1: -453 f2: 30 f3: -298 line: -721
f1: -783 f2: 20 f3: -347 line: -1110
Total:  -3128
```

该代码假设我们知道文件的格式。`split()` 函数将每个字段记录转换为一个长度为二的向量（第一个位置是一个数字，第二个位置要么是空值，要么是一个破折号），然后将第一个位置的数字捕获到一个变量中。`if` 语句确定原始字段中是否包含破折号。如果字段包含破折号，则将数字变量设为负数；否则，保持不变。然后，它将行中的值相加。

## awk 中的数值函数

`int(x)` 函数返回一个数字的整数部分。如果该数字本身不是整数，它介于两个整数之间。在两个可能的整数中，该函数将返回最接近零的那个。这与舍入函数不同，舍入函数会选择更接近的整数。

例如，`int(3)` 是 3，`int(3.9)` 是 3，`int(-3.9)` 是 -3，`int(-3)` 也是 -3。`awk` 命令中 `int(x)` 函数的一个示例如下：

```
awk 'BEGIN {
    print int(3.534);
    print int(4);
    print int(-5.223);
    print int(-5);
}'
```

输出如下：

```
3
4
-5
-5
```

`exp(x)` 函数给出 x 的指数，或者如果 x 超出范围则报告错误。x 可以取的值的范围取决于你机器的浮点表示。

```
awk 'BEGIN{
    print exp(123434346);
    print exp(0);
    print exp(-12);
}'
```

输出如下：

```
inf
1
6.14421e-06
```

`log(x)` 函数给出 x 的自然对数，如果 x 是正数；否则，它报告错误（输出中的 inf 表示“无穷大”，nan 表示“非数字”）。

```
awk 'BEGIN{
    print log(12);
    print log(0);
    print log(1);
    print log(-1);
}'
```

输出如下：

```
2.48491
-inf
0
Nan
```

`sin(x)` 函数给出 x 的正弦值，`cos(x)` 给出 x 的余弦值，其中 x 以弧度为单位：

```
awk 'BEGIN {
    print cos(90);
    print cos(45);
}'
```

输出如下：

```
-0.448074
0.525322
```

`rand()` 函数给出一个随机数。`rand()` 的值在 0 和 1 之间均匀分布：该值永远不会是 0，也永远不会是 1。通常，你想要的是随机整数。这里有一个用户定义的函数，你可以用来获取一个小于 n 的随机非负整数：

```
function randint(n) {
    return int(n * rand())
}
```

该产品生成一个大于0且小于n的随机实数。然后我们将其转换为0到n-1之间的整数（使用int）。

以下是一个使用类似函数生成1到n之间随机整数的示例：

```
awk '
# 模拟掷骰子的函数。
function roll(n) { return 1 + int(rand() * n) }
# 掷三个六面骰子并打印总点数。
{
    printf("%d points\n", roll(6)+roll(6)+roll(6))
}'
```

请注意，`rand()`每次调用`awk`时都从相同的起点（或“种子”）开始生成数字。因此，程序每次启动都会产生相同的结果。如果你希望程序每次使用时执行不同的操作，你必须将种子更改为每次运行时都不同的值。

使用`srand(x)`函数将生成随机数的起点或种子设置为值x。每个种子值都会导致一个特定的“随机”数字序列。因此，如果你第二次将种子设置为相同的值，你将再次得到相同的“随机”数字序列。如果你省略参数x，如`srand()`，则使用当前日期和时间作为种子。

这就是获取不可预测的随机数的方法。`srand()`的返回值是之前的种子。这使得跟踪种子变得容易，以便始终如一地重现随机数序列。

`time()`函数（并非所有版本的`awk`都有）返回自1970年1月1日以来的当前时间（以秒为单位）。`ctime`函数（并非所有版本的`awk`都有）接受一个以秒为单位的数字参数，并返回一个表示相应日期的字符串，适合打印或进一步处理。

`sqrt(x)`函数给出x的正平方根。如果x为负数，它会报告错误。因此，`sqrt(4)`是2。

```
awk 'BEGIN{
    print sqrt(16);
    print sqrt(0);
    print sqrt(-12);
}'
```

输出如下：

```
4
0
Nan
```

## 单行awk命令

本节中的代码片段引用了文本文件`short1.txt`，你可以用任何你选择的数据填充它。

这些代码片段执行以下操作：
在每行前打印该行的字段数：

```
awk '{print NF ":" $0}' short1.txt
```

打印每行的最右字段：

```
awk '{print $NF}' short1.txt
```

打印包含超过2个字段的行：

```
awk '{if (NF > 2) print }' short1.txt
```

如果当前行包含超过2个字段，则打印最右字段的值：

```
awk '{if (NF > 2) print $NF }' short1.txt
```

移除前导和尾随空格：

```
echo " a b c " | awk '{gsub(/^[ \t]+|[ \t]+$/, "");print}'
```

对于至少包含3个字段的行，按相反顺序打印第一和第三个字段：

```
awk '{if (NF > 2) print $3, $1}' short1.txt
```

打印包含字符串one的行：

```
awk '{if(/one/) print }' *txt
```

从前面的代码片段可以看出，使用awk命令中的简单条件逻辑和内置变量，可以轻松地从文本文件中提取信息或行和列的子集。

## 有用的短awk脚本

本节包含一组基于短awk的脚本，用于执行各种操作。其中一些脚本也可以在其他shell脚本中使用，以执行更复杂的操作。清单6.21显示了本节各种代码示例中使用的文件data.txt的内容。

清单6.21：data.txt

```
this is line one that contains more than 40 characters
this is line two
this is line three that also contains more than 40 characters
four

this is line six and the preceding line is empty

line eight and the preceding line is also empty
```

以下代码片段打印长度超过40个字符的每一行：

```
awk 'length($0) > 40' data.txt
```

现在打印data.txt中最长行的长度：

```
awk '{ if (x < length()) x = length() }
END { print "maximum line length is " x }' < data.txt
```

输入由expand工具处理，将制表符转换为空格，因此比较的宽度实际上是右边距列。此片段打印至少有一个字段的每一行：

```
awk 'NF > 0' data.txt
```

前面代码片段的输出向你展示了如何创建一个内容不包含空行的文件。

此片段打印从0到100（包含）的七个随机数：

```
awk 'BEGIN { for (i = 1; i <= 7; i++)
print int(101 * rand()) }'
```

此片段计算文件中的行数：

```
awk 'END { print NR }' < data.txt
```

此片段打印数据文件中的偶数行：

```
awk 'NR % 2 == 0' data.txt
```

如果你在前面的代码片段中使用表达式'NR % 2 == 1'，程序将打印奇数行。

此片段在文本文件中插入每一行的副本：

```
awk '{print $0, '\n', $0}' < data.txt
```

此片段在文本文件中插入每一行的副本，并移除空行：

```
awk '{print $0, "\n", $0}' < data.txt | awk 'NF > 0'
```

此片段在文本文件的每一行后插入一个空行：

```
awk '{print $0, "\n"}' < data.txt
```

## 在awk中打印文本字符串中的单词

清单6.22显示了Fields2.sh的内容，该脚本演示了如何使用awk命令打印文本字符串中的单词。

清单6.22：Fields2.sh

```
echo "a b c d e"| awk '
{
  for(i=1; i<=NF; i++) {
    print "Field ",i,":",$i
  }
}'
```

清单6.22的输出如下：

```
Field 1 : a
Field 2 : b
Field 3 : c
Field 4 : d
Field 5 : e
```

## 在特定行中计算字符串的出现次数

清单6.23和清单6.24分别显示了data1.csv和data2.csv的内容。清单6.25显示了checkrows.sh的内容，该脚本演示了如何计算字符串past在第2、5和7行的第3列中出现的次数。

清单6.23：data1.csv

```
in,the,past,or,the,present
for,the,past,or,the,present
in,the,past,or,the,present
for,the,paste,or,the,future
in,the,past,or,the,present
completely,unrelated,line1
in,the,past,or,the,present
completely,unrelated,line2
```

清单6.24：data2.csv

```
in,the,past,or,the,present
completely,unrelated,line1
for,the,past,or,the,present
completely,unrelated,line2
for,the,paste,or,the,future
in,the,past,or,the,present
in,the,past,or,the,present
completely,unrelated,line3
```

清单6.25：checkrows.sh

```
files="'ls data*.csv| tr '\n' ' '" 
echo "List of files: $files"

awk -F"," '
( FNR==2 || FNR==5 || FNR==7 ) {
    if ( $3 ~ "past" ) { count++ }
}
END {
    printf "past: matched %d times (INEXACT) ", count
    printf "in field 3 in lines 2/5/7\n"
}' data*.csv
```

清单6.25在第2、5和7行的第3列中查找字符串`past`的出现，原因如下代码片段：

```
( FNR==2 || FNR==5 || FNR==7 ) {
    if ( $3 ~ "past" ) { count++ }
}
```

如果发生匹配，则`count`的值会递增。`END`块报告字符串`past`在第2、5和7行的第3列中被找到的次数。请注意，像`paste`和`pasted`这样的字符串将与字符串`past`匹配。清单6.25的输出如下：

```
List of files: data1.csv data2.csv
past: matched 5 times (INEXACT) in field 3 in lines 2/5/7
```

shell脚本`checkrows2.sh`将`checkrows.sh`中的术语`$3 ~ "past"`替换为`$3 == "past"`以检查精确匹配，产生以下输出：

```
List of files: data1.csv data2.csv
past: matched 4 times (EXACT) in field 3 in lines 2/5/7
```

## 在固定列数中打印字符串

清单6.26显示了`FixedFieldCount1.sh`的内容，该脚本演示了如何使用`awk`命令打印文本字符串中的单词。

清单6.26：FixedFieldCount1.sh

```
echo 'aa bb cc dd ee ff gg hh' | awk '
BEGIN { colCount = 3 }
{
    for(i=1; i<=NF; i++) {
        printf("%s ", $i)
        if(i % colCount == 0) {
            print " "
        }
    }
}
'
```

清单6.26的输出如下：

```
aa bb cc
dd ee ff
gg hh
```

## 以固定列数打印数据集

清单 6.27 展示了 `VariableColumns.txt` 的内容，其中包含不同列数的文本行。

**清单 6.27：VariableColumns.txt**

```
this is line one
this is line number one
this is the third and final line
```

清单 6.28 展示了 `Fields3.sh` 的内容，该脚本演示了如何使用 awk 命令打印文本字符串中的单词。

**清单 6.28：Fields3.sh**

```
awk '{printf("%s ", $0)}' | awk '
BEGIN { columnCount = 3 }
{
    for(i=1; i<=NF; i++) {
        printf("%s ", $i)
        if( i % columnCount == 0 )
            print " "
    }
}
' VariableColumns.txt
```

清单 6.28 的输出如下：

```
this is line
one this is
line number one
this is the
third and final
line
```

## 对齐数据集中的列

如果你已经阅读了前面的两个示例，那么本节的代码示例就很容易理解了：你将看到如何重新对齐那些内容正确但被放置在不同行（因此未对齐）的数据列。清单 6.29 展示了 `mixed-data.csv` 的内容，其中包含未对齐的数据值。此外，清单 6.28 中的第一行和最后一行是空行，本节的 shell 脚本将移除它们。

**清单 6.29：mixed-data.csv**

```
Sara, Jones, 1000, CA, Sally, Smith, 2000, IL,
Dave, Jones, 3000, FL, John, Jones,
4000, CA,
Dave, Jones, 5000, NY, Mike,
Jones, 6000, NY, Tony, Jones, 7000, WA
```

清单 6.30 展示了 `mixed-data.sh` 的内容，该脚本演示了如何重新对齐清单 6.29 中的数据集。

**清单 6.30：mixed-data.sh**

```
#--------------------------------------------------
# 1) 移除空行
# 2) 移除换行符
# 3) 每四个字段后打印一个换行符
# 4) 移除每行末尾的逗号
#--------------------------------------------------

inputfile="mixed-data.csv"

grep -v "^$" $inputfile |awk -F"," '{printf("%s", $0)}' | awk '
BEGIN { columnCount = 4 }
{
    for(i=1; i<=NF; i++) {
        printf("%s ", $i)
        if( i % columnCount  == 0) { print "" }
    }
}' > temp-columns

# 4) 移除输出中的末尾逗号：
cat temp-columns | sed 's/, $//' | sed 's/ $//' > $outputfile
```

清单 6.30 以一个 `grep` 命令开始，该命令移除空行，随后是一个 `awk` 命令，该命令将数据集的行打印为单行文本。第二个 `awk` 命令在 `BEGIN` 块中将 `columnCount` 变量初始化为 4，然后是一个 `for` 循环，该循环遍历输入字段。

在四个字段被打印到同一输出行后，会打印一个换行符，其效果是将输入数据集重新对齐为一个由包含四个字段的行组成的输出数据集。清单 6.30 的输出如下：

```
Sara, Jones, 1000, CA
Sally, Smith, 2000, IL
Dave, Jones, 3000, FL
John, Jones, 4000, CA
Dave, Jones, 5000, NY
Mike, Jones, 6000, NY
Tony, Jones, 7000, WA
```

## 对齐数据集中的列和多行

上一节向你展示了如何重新对齐数据集，使每一行包含相同数量的列并代表一条单独的数据记录。本节的代码示例演示了如何重新对齐那些内容正确的数据列，并在新数据集的每一行中放置两条记录。

清单 6.31 展示了 `mixed-data2.csv` 的内容，其中包含未对齐的数据值，随后是清单 6.32，展示了格式正确的数据集 `aligned-data2.csv` 的内容。

**清单 6.31：mixed-data2.csv**

```
Sara, Jones, 1000, CA, Sally, Smith, 2000, IL,
Dave, Jones, 3000, FL, John, Jones,
4000, CA,
Dave, Jones, 5000, NY, Mike,
Jones, 6000, NY, Tony, Jones, 7000, WA
```

**清单 6.32：aligned-data2.csv**

```
Sara, Jones, 1000, CA, Sally, Smith, 2000, IL
Dave, Jones, 3000, FL, John, Jones, 4000, CA
Dave, Jones, 5000, NY, Mike, Jones, 6000, NY
Tony, Jones, 7000, WA
```

清单 6.33 展示了 `mixed-data2.sh` 的内容，该脚本演示了如何重新对齐清单 6.31 中的数据集。

**清单 6.33：mixed-data2.sh**

```
#-----------------------------------------------
# 1) 移除空行
# 2) 移除换行符
# 3) 每八个字段后打印一个换行符
# 4) 移除每行末尾的逗号
#-----------------------------------------------
inputfile="mixed-data2.txt"
outputfile="aligned-data2.txt"

grep -v "^$" $inputfile |awk -F"," '{printf("%s",$0)}' | awk '
BEGIN { columnCount = 4; rowCount = 2; currRow = 0 }
{
    for(i=1; i<=NF; i++) {
        printf("%s ", $i)
        if( i % columnCount == 0) { ++currRow }
        if(currRow > 0 && currRow % rowCount == 0) {currRow = 0;
        print ""}
    }
}' > temp-columns

# 4) 移除输出中的末尾逗号：
cat temp-columns | sed 's/, $//' | sed 's/ $//' > $outputfile
```

清单 6.33 与清单 6.30 类似。代码的主要思想是在处理了一对“常规”记录后打印一个换行符，这通过清单 6.33 中以粗体显示的代码实现。

你可以通过将 `rowCount` 变量的初始值更改为任何其他正整数来轻松地推广清单 6.33，代码无需任何进一步修改即可正确工作。例如，如果你将 `rowCount` 初始化为 5，那么新数据集中的每一行（最后一行输出可能除外）都将包含 5 条“常规”数据记录。

## 显示文本文件中的列子集

清单 6.34 展示了 `VariableColumns.txt` 的内容，其中包含不同列数的文本行。

**清单 6.34：products.txt**

```
MobilePhone 400  new
Tablet       300  new
Tablet        300  used
MobilePhone 200  used
MobilePhone 100  used
```

清单 6.35 展示了 `RemoveColumn.sh` 的内容，该脚本从文本文件中移除第一列。

**清单 6.35：RemoveColumn.sh**

```
awk '{ for (i=2; i<=NF; i++) printf "%s ", $i; printf "\n"; }'
    products.txt
```

循环范围是从 2 到 NF，它遍历除第一个字段外的所有字段。此外，`printf` 显式添加换行符。上述代码片段的输出如下：

```
400 new
300 new
300 used
200 used
100 used
```

清单 6.36 展示了 `RemoveColumns.sh` 的内容，其中包含一个 `awk` 语句，该语句打印文本文件中除第三列外的所有列，随后是一个 `awk` 语句，该语句打印文本文件中除第三列和第七列外的所有列。

**清单 6.36：RemoveColumns.sh**

```
filename="aligned-data2.csv"
echo "=> contents of $filename:"
cat $filename
echo ""

# 打印除第三列外的所有列：
echo "Skipping field 3:"
awk '
{
  for (i=1; i<=NF; i++) {
    if( i != 3 ) {
      printf("%s ", $i)
    }
  }
  print ""
}' $filename
echo ""

# 打印除第三列和第七列外的所有列：
echo "Skipping field 3 and field 7:"
awk '
{
  for (i=1; i<=NF; i++) {
    if( (i != 3) && (i != 7) ) {
      printf("%s ", $i)
    }
  }
  print ""
}' $filename
```

清单 6.36 是清单 6.35 的增强版，它首先将变量 filename 初始化为一个 CSV 文件的名称。接下来，第一个 awk 语句中的循环打印 CSV 文件中每一行的每一列，除非它是第三列。第二个 awk 语句中的循环打印 CSV 文件中每一行的每一列，除非它是第三列或第七列。运行清单 6.36 中的代码，你将看到以下输出：

```
=> contents of aligned-data2.csv:
Sara, Jones, 1000, CA, Sally, Smith, 2000, IL
Dave, Jones, 3000, FL, John, Jones, 4000, CA
Dave, Jones, 5000, NY, Mike, Jones, 6000, NY
Tony, Jones, 7000, WA

Skipping field 3:
Sara, Jones, CA, Sally, Smith, 2000, IL
Dave, Jones, FL, John, Jones, 4000, CA
Dave, Jones, NY, Mike, Jones, 6000, NY
Tony, Jones, WA

Skipping field 3 and field 7:
Sara, Jones, CA, Sally, Smith, IL
Dave, Jones, FL, John, Jones, CA
Dave, Jones, NY, Mike, Jones, NY
Tony, Jones, WA
```

## 数据集中列对齐行的子集

本节的代码示例演示了如何提取现有列的子集和行的子集。清单 6.37 展示了 `sub-rows-cols.txt` 的内容，这是所需数据集，它包含文件 `aligned-data.txt` 中每个偶数行的两列。

**清单 6.37：sub-rows-cols.txt**

```
Sara, 1000
Dave, 3000
Dave, 5000
Tony, 7000
```

清单 6.38 展示了 `sub-rows-cols.sh` 的内容，该脚本演示了如何生成清单 6.37 中的数据集。大部分代码与清单 6.33 相同，新代码以粗体显示。

**清单 6.38：sub-rows-cols.sh**

```
#-----------------------------------------------
# 1) 移除空行
# 2) 移除换行符
# 3) 每四个字段后打印一个换行符
# 4) 移除每行末尾的逗号
#-----------------------------------------------

inputfile="mixed-data.txt"

grep -v "^$" $inputfile |awk -F", " '{printf("%s", $0)}' | awk '
BEGIN { columnCount = 4 }
{
    for(i=1; i<=NF; i++) {
        printf("%s ", $i)
```

## 4) 从输出中移除末尾的逗号：
cat temp-columns | sed 's/, $//' | sed 's/$//' > temp-columns2

cat temp-columns2 | awk '
BEGIN { rowCount = 2; currRow = 0 }
{
    if(currRow % rowCount == 0) { print $1, $3 }
    ++currRow
}' > temp-columns3

cat temp-columns3 | sed 's/,$//' | sed 's/ $//' > $outputfile

清单 6.38 包含一段新代码，它将第 4 步的输出重定向到一个临时文件 `temp-columns2`，其内容由清单 6.38 最后部分的另一个 `awk` 命令处理。请注意，该 `awk` 命令包含一个 `BEGIN` 块，它将变量 `rowCount` 和 `currRow` 分别初始化为 2 和 0。

主块在当前行号为偶数时打印当前行的第 1 列和第 3 列，然后 `currRow` 的值递增。此 `awk` 命令的输出被重定向到另一个临时文件，该文件是最终代码片段的输入，该片段使用 `cat` 命令和两次 `sed` 命令来移除末尾的逗号和空格，如下所示：

cat temp-columns3 | sed 's/,$//' | sed 's/ $//' > $outputfile

还有其他方法可以实现清单 6.38 中的功能，其主要目的是向你展示组合各种 Bash 命令的不同技术。

## 在数据集中统计词频

清单 6.39 展示了 `WordCounts1.sh` 的内容，它演示了如何统计文件中单词的出现频率。

### 清单 6.39: WordCounts1.sh

awk '
# 打印词频列表
{
    for (i = 1; i <= NF; i++)
        freq[$i]++
}
END {
    for (word in freq)
        printf "%s\t%d\n", word, freq[word]
}
' columns2.txt

清单 6.39 包含一段处理 `columns2.txt` 中各行的代码。每当遇到一个单词（来自一行），代码就在哈希表 `freq` 中递增该单词的出现次数。`END` 块包含一个 `for` 循环，用于显示 `columns2.txt` 中每个单词的出现次数。

清单 6.39 的输出如下：

```
two     3
one     3
three   3
six     1
four    3
five    2
```

清单 6.40 展示了 `columns4.txt` 的内容，清单 6.41 展示了 `WordCounts2.sh` 的内容，它执行不区分大小写的词频统计。

### 清单 6.40: columns4.txt

```
123 ONE TWO
456 three four
ONE TWO THREE FOUR
five 123 six
one two three
four five
```

### 清单 6.41: WordCounts2.sh

awk '
{
    # 将所有内容转换为小写
    $0 = tolower($0)

    # 移除标点符号
    #gsub(/[^[:alnum:]_[:blank:]]/, "", $0)

    for(i=1; i<=NF; i++) {
        freq[$i]++
    }
}
END {
    for(word in freq) {
        printf "%s\t%d\n", word, freq[word]
    }
}
' columns4.txt

清单 6.41 包含以下代码片段，它将每个输入行中的文本转换为小写字母：
$0 = tolower($0)

使用 `columns4.txt` 启动清单 6.41 的输出如下：

```
456     1
two     3
one     3
three   3
six     1
123     2
four    3
five    2
```

## 在数据集中仅显示“纯”单词

为简单起见，我们使用一个文本字符串，这样我们就可以在寻找解决方案的过程中看到中间结果。这个例子在之前的章节中很熟悉，但现在我们看看 `awk` 是如何实现的。
清单 6.42 展示了 `onlywords.sh` 的内容，它包含三个 `awk` 命令，分别用于显示文本字符串中的单词、整数和字母数字字符串。

### 清单 6.42: onlywords.sh

x="ghi abc Ghi 123 #def5 123z"

echo "Only words:"
echo $x |tr -s ' ' '\n' | awk -F" " '{
    if($0 ~ /^[a-zA-Z]+$/) { print $0 }
}' | sort | uniq
echo

echo "Only integers:"
echo $x |tr -s ' ' '\n' | awk -F" " '{
    if($0 ~ /^[0-9]+$/) { print $0 }
}' | sort | uniq
echo

echo "Only alphanumeric words:"
echo $x |tr -s ' ' '\n' | awk -F" " '
{
    if($0 ~ /^[0-9a-zA-Z]+$/) { print $0 }
}
' | sort | uniq
echo

清单 6.42 首先将变量 `x` 初始化为一个以空格分隔的标记集：

x="ghi abc Ghi 123 #def5 123z"

下一步是将 `x` 拆分为单词：

echo $x |tr -s ' ' '\n'

输出如下：

```
ghi
abc
Ghi
123
#def5
123z
```

第三步是调用 `awk` 并检查匹配正则表达式 `^[a-zA-Z]+` 的单词，该表达式匹配任何由一个或多个大写和/或小写字母（且不含其他字符）组成的字符串：

if($0 ~ /^[a-zA-Z]+$/) { print $0 }

输出如下：

```
ghi
abc
Ghi
```

最后，如果你还想对输出进行排序并仅打印唯一的单词，请将 `awk` 命令的输出重定向到 `sort` 命令和 `uniq` 命令。

第二个 `awk` 命令使用正则表达式 `^[0-9]+` 来检查整数，第三个 `awk` 命令使用正则表达式 `^[0-9a-zA-Z]+` 来检查字母数字字符串。启动清单 6.42 的输出如下：

```
Only words:
Ghi
abc
ghi

Only integers:
123

Only alphanumeric words:
123
123z
Ghi
abc
ghi
```

现在你可以将变量 `x` 替换为一个数据集，以仅从该数据集中检索字母字符串。

## 删除包含缺失值的行

本节中的代码示例向你展示如何使用 `awk` 命令拆分数据集中行的逗号分隔字段，其中字段可以包含任意深度的嵌套引号。

清单 6.43 展示了 `titanic.csv` 中的一些行，清单 6.44 展示了文件 `delete-empty-cols-awk.sh` 的内容，它向你展示如何创建一个新数据集，其行完全由数据值填充。

### 清单 6.43: titanic.csv

```
survived,pclass,sex,age,sibsp,parch,fare,embarked,class,who,
    adult_male,deck,embark_town,alive,alone
0,3,male,22.0,1,0,7.25,S,Third,man,True,,Southampton,no,False
1,1,female,38.0,1,0,71.2833,C,First,woman,False,C,Cherbourg,yes,
    False
1,3,female,26.0,0,0,7.925,S,Third,woman,False,,Southampton,yes,
    True
1,1,female,35.0,1,0,53.1,S,First,woman,False,C,Southampton,yes,
    False
0,3,male,35.0,0,0,8.05,S,Third,man,True,,Southampton,no,True
0,3,male,,,0,0,8.4583,Q,Third,man,True,,Queenstown,no,True
// 为简洁起见省略了部分行
0,3,male,25.0,0,0,7.05,S,Third,man,True,,Southampton,no,True
0,3,female,39.0,0,5,29.125,Q,Third,woman,False,,Queenstown,no,
    False
0,2,male,27.0,0,0,13.0,S,Second,man,True,,Southampton,no,True
1,1,female,19.0,0,0,30.0,S,First,woman,False,B,Southampton,yes,
    True
0,3,female,,1,2,23.45,S,Third,woman,False,,Southampton,no,
    False
1,1,male,26.0,0,0,30.0,C,First,man,True,C,Cherbourg,yes,True
0,3,male,32.0,0,0,7.75,Q,Third,man,True,,Queenstown,no,True
```

### 清单 6.44: delete-empty-cols-awk.sh

input="titanic.csv"
output="titanic_clean.csv"

row_count1=`wc $input | awk '{print $1}'`
echo "Number of input rows:  $row_count1"

# 将 awk 代码与第 5 章中的 grep 示例进行比较：
awk -F"," '
{
  if ($0 !~ /,,/) { print $0 }
}' < $input > $output

row_count2=`wc $output | awk  '{print $1}'`
echo "Number of output rows: $row_count2"

echo
echo "=> $input 中的前五行："
cat $input |head -6 |tail -5
echo "-------------------------"
echo

echo "=> $output 中的前五行："
cat $output |head -6 |tail -5
echo ""

清单 6.44 首先将变量 `input` 和 `output` 分别初始化为 `titanic.csv` 和 `titanic_clean.csv`。下一个代码片段是一个 `awk` 命令，它从 CSV 文件中提取不包含两个连续逗号（表示缺失字段值）的行，并将这些行重定向到输出文件。

下一个代码片段将变量 `row_count2` 初始化为输入文件的第 2 到第 6 行，并显示其内容，随后是一个使用输入文件执行相同操作的代码片段。启动清单 6.44 中的代码，你将看到以下输出：

```
Number of input rows:  892
Number of output rows: 183

=> titanic.csv 中的前五行：
0,3,male,22.0,1,0,7.25,S,Third,man,True,,Southampton,no,False
1,1,female,38.0,1,0,71.2833,C,First,woman,False,C,Cherbourg,yes
,False
1,3,female,26.0,0,0,7.925,S,Third,woman,False,,Southampton,yes,
    True
```

## 在 AWK 中处理多行记录

清单 6.45 展示了 `employee.txt` 的内容，清单 6.46 展示了 `Employees.sh` 的内容，该脚本演示了如何在文件中连接文本行。

### 清单 6.45: employees.txt

```
Name: Jane Edwards
EmpId: 12345
Address: 123 Main Street Chicago Illinois

Name: John Smith
EmpId: 23456
Address: 432 Lombard Avenue SF California
```

### 清单 6.46: employees.sh

```
inputfile="employees.txt"
outputfile="employees2.txt"

awk '
{
  if($0 ~ /^Name:/) {
    x = substr($0,8) ","
    next
  }

  if( $0 ~ /^Empid:/) {
    #skip the Empid data row
    #x = x substr($0,7) ","
    next
  }

  if($0 ~ /^Address:/) {
    x = x substr($0,9)
    print x
  }
}
' < $inputfile > $outputfile
```

运行清单 6.46 中的代码，输出如下：
Jane Edwards, 123 Main Street Chicago Illinois
John Smith, 432 Lombard Avenue SF California

现在你已经看到了大量的 awk 代码片段和包含 awk 命令的 shell 脚本，它们展示了你可以对文件和数据集执行的各种类型的任务，你已经准备好了解一些用例了。下一节（第一个用例）将向你展示如何用单个分隔符替换多个字段分隔符，第二个用例则展示如何操作日期字符串。

## 一个简单的用例

本节中的代码示例向你展示如何使用 awk 命令来分割数据集行中以逗号分隔的字段，其中字段可以包含任意深度的嵌套引号。
清单 6.47 展示了文件 `quotes3.csv` 的内容，该文件包含一个 "," 分隔符和多个带引号的字段。

### 清单 6.47: quotes3.csv

```
field5,field4,field3,"field2,foo,bar",field1,field6,field7,"fieldZ"
fname1,"fname2,other,stuff",fname3,"fname4,foo,bar",fname5
"lname1,a,b","lname2,c,d","lname3,e,f","lname4,foo,bar",lname5
```

清单 6.48 展示了文件 `delim1.sh` 的内容，该脚本演示了如何将 `quotes3.csv` 中的分隔符替换为 "," 字符。

### 清单 6.48: delim1.sh

```
#inputfile="quotes1.csv"
#inputfile="quotes2.csv"
inputfile="quotes3.csv"

grep -v "^$" $inputfile | awk '
{
    print "LINE #" NR ": " $0
    printf ("-------------------------\n")
    for (i = 0; ++i <= NF;)
        printf "field #%d : %s\n", i, $i
    printf ("\n")
}' FPAT='([^,]+)|("[^"]+")' < $inputfile
```

运行清单 6.48 中的 shell 脚本，输出如下：

```
LINE #1: field5,field4,field3,"field2,foo,bar",field1,field6,field7,
    "fieldZ"
-------------------------
field #1 : field5
field #2 : field4
field #3 : field3
field #4 : "field2,foo,bar"
field #5 : field1
field #6 : field6
field #7 : field7
field #8 : "fieldZ"

LINE #2: fname1,"fname2,other,stuff",fname3,"fname4,foo,bar",
    fname5
-------------------------
field #1 : fname1
field #2 : "fname2,other,stuff"
field #3 : fname3
field #4 : "fname4,foo,bar"
field #5 : fname5

LINE #3: "lname1,a,b","lname2,c,d","lname3,e,f","lname4,foo,bar",
lname5
------------------------
field #1 : "lname1,a,b"
field #2 : "lname2,c,d"
field #3 : "lname3,e,f"
field #4 : "lname4,foo,bar"
field #5 : lname5

LINE #4: "Outer1 "Inner "Inner "Inner C" B" A" Outer1",'XYZ1,c,
d',"XYZ2lname3,e,f"
------------------------
field #1 : "Outer1 "Inner "Inner "Inner C" B" A" Outer1"
field #2 : "XYZ1,c,d"
field #3 : "XYZ2lname3,e,f"

LINE #5:
------------------------
```

如你所见，本节中的任务通过 `awk` 命令可以非常轻松地解决。

## 另一个用例

本节中的代码示例向你展示如何使用 `awk` 命令重新格式化数据集中的日期字段，并更改新数据集中字段的顺序。例如，给定原始数据集中的以下输入行，
Jane,Smith,20140805234658
输出数据集中重新格式化的行具有以下格式：
2014-08-05 23:46:58,Jane,Smith
清单 6.49 展示了文件 `dates2.csv` 的内容，该文件包含一个 "," 分隔符和三个字段。

### 清单 6.49: dates2.csv

```
Jane,Smith,20140805234658
Jack,Jones,20170805234652
Dave,Stone,20160805234655
John,Smith,20130805234646
Jean,Davis,20140805234649
Thad,Smith,20150805234637
Jack,Pruit,20160805234638
```

清单 6.50 展示了 `string2date2.sh` 的内容，该脚本将日期字段转换为新格式，并将新日期移到第一个字段。

### 清单 6.50: string2date2.sh

```
inputfile="dates2.csv"
outputfile="formatteddates2.csv"

rm -f $outputfile; touch $outputfile

for line in `cat $inputfile`
do
    fname=`echo $line | cut -d"," -f1`
    lname=`echo $line | cut -d"," -f2`
    date1=`echo $line | cut -d"," -f3`

    # convert to new date format
    newdate=`echo $date1 | awk '{ print substr($0,1,4)"-"substr($0,5,2)"-"substr($0,7,2)" "substr($0,9,2)":"substr($0,11,2)":"substr($0,13,2) }'`

    # append newly formatted row to output file
    echo "${newdate},${fname},${lname}" >> $outputfile
done
```

清单 6.50 用两个 CSV 文件的名称初始化了 `inputfile` 和 `outputfile` 变量。接下来的代码片段删除了这些文件，从而确保它们是空的。清单 6.50 的下一部分包含一个 `for` 循环，该循环遍历输入文件中的行，并用每行输入的第一、第二和第三个字段的内容分别初始化变量 `fname`、`lname` 和 `date1`。

下一个代码块通过一个 `awk` 语句构造变量 `newdate`，该语句使用 `substr()` 函数提取每个输入行的相应内容。清单 6.50 的最后部分将一个新字符串附加到 `outputfile`，该字符串由 `newdate`、`fname` 和 `lname` 的逗号分隔值组成。运行清单 6.50，你将看到以下输出：

```
2014-08-05 23:46:58,Jane,Smith
2017-08-05 23:46:52,Jack,Jones
2016-08-05 23:46:55,Dave,Stone
2013-08-05 23:46:46,John,Smith
2014-08-05 23:46:49,Jean,Davis
2015-08-05 23:46:37,Thad,Smith
2016-08-05 23:46:38,Jack,Pruit
```

## 一个包含 1,000,000 行的数据集

本节中的代码示例向你展示如何使用 awk 对包含 1,000,000 行的数据集执行各种比较。

## 数值比较

本节中的代码片段演示了如何检查特定数字（例如 58）以及每行第一个字段中一个、两个或三个相邻数字的出现情况。

清单 6.51 展示了 `numeric_comparisons.sh` 的内容，该脚本向你展示如何处理包含 1,000,000 行的数据集。

### 清单 6.51: numeric_comparisons.sh

```
filename="1000000_HRA_Records.csv"

echo "first:"
awk -F"," '{ if($1 > 50) { print $1 } }' < $filename | wc
echo

echo "second:"
awk -F"," '{ if($1 > 50 && $5 > 70) { print $4 } }' < $filename |
    wc
```

清单 6.51 用一个 CSV 文件名初始化变量 filename，后面跟着一个 awk 语句，该语句计算第一个字段大于 50 的行数。

第二个也是最后一个 awk 语句计算第一个字段大于 50 且第五个字段大于 70 的行数。运行清单 6.48 中的代码，你将看到以下输出：

```
first:
    232161  232161  696484

second:
    232161  232161  696484

third:
    232161  232161 1011843
```

### 计数相邻数字

本节中的代码片段演示了如何检查特定数字（例如 58）以及每行第一个字段中一个、两个或三个相邻数字的出现情况。

### 清单 6.52: adjacent_digits.sh

```
filename="1000000_HRA_Records.csv"

echo "first:"
awk -F"," '{ if($1 ~ /58/) { print $1} }'    < $filename   |wc
```

## 平均支持率

本节中的代码片段演示了如何检查特定数字（例如58）以及每行第一字段中出现一个、两个或三个相邻数字的情况。

## 清单 6.53: average_rate.sh

```
filename="1000000_HRA_Records.csv"

awk -F"," '
BEGIN { total = 0; num_records = 0 }
{
  if($1 > 40 && $5 == "Support") {
    total += $4
    num_records += 1
  }
}
END {
    avg_rate = total/num_records
    print "Number of Records:    ",num_records
    print "Average Support Rate:",avg_rate
}
' < $filename
```

清单 6.53 将变量 `filename` 初始化为一个 CSV 文件名，随后是一个 `awk` 语句，该语句计算第一字段大于 40 且第五字段等于字符串 `Support` 的行的第四字段总值。

清单 6.53 的最后部分计算 `avg_rate`，即总值除以匹配行数。接下来，显示 `avg_rate` 和 `num_records`。运行清单 6.53 中的代码，你将看到以下输出：

```
Number of Records:           77482
Minimum Rate:                100
Maximum Rate:                1500
Average Support Rate:        798.935
```

## 总结

本章介绍了 `awk` 命令，它本质上是一个完整的编程语言，被封装在一个单一的 Unix 命令中。

我们探索了它的一些内置变量，以及 `awk` 中的条件逻辑、`while` 循环和 `for` 循环，用于操作数据集中的行和列。然后，你看到了如何删除数据集中的行、合并行，以及如何将文件内容打印为单行文本。

接下来，你学习了如何在 `awk` 命令中使用元字符和字符集。你学习了如何在包含数值数据的文件中执行数值计算（如加、减、乘、除），以及一些数值函数。

此外，你还看到了如何对齐数据集中的列、删除列、从数据集中选择列子集，以及处理数据集中的多行记录。最后，你看到了一些涉及结构化数据集中嵌套引号和日期格式的简单用例。

至此，你已拥有进行复杂数据清洗和处理所需的所有工具。你应该尝试将它们应用于一些感兴趣的任务或问题。学习过程的最后一步是使用这些工具解决实际问题。

# 第 7 章

## 处理数据集（PANDAS）

本章向你展示如何清洗数据，包括缺失数据、错误数据和重复数据。
本章第一部分包含几个 Pandas 代码示例，这些示例使用 Pandas 读取 CSV 文件，然后计算统计值，如均值、中位数、众数和标准差。
本章第二部分使用 Pandas 处理 CSV 文件中的缺失值，从包含单列的 CSV 文件开始，然后是两列的 CSV 文件。这些代码示例将为你处理多列 CSV 文件做好准备，例如自定义的 `bmi.csv` 文件和泰坦尼克号 `titanic.csv` 文件。
完成本章后，你将准备好学习如何将 CSV 文件“分割”成子区域，然后通过分类算法（如 kNN、决策树和随机森林）进行处理。

## 本章先决条件

本章包含基于 Python 的代码示例和基于 awk 的 shell 脚本的混合。所有代码示例都很直接，如果你能理解第 1 章中的 Pandas 和基于 awk 的代码示例，那么你很可能也能理解本章中的代码示例。
本章需要 Python 和 Pandas 的基础知识，例如创建 Pandas 数据框，以及读写 CSV 文件。如果你决定阅读那些代码示例，则需要了解 awk 编程语言，因为有三个调用 `awk` 命令的 shell 脚本。
此外，以下列表包含了你在本章 Python 代码示例中将遇到的所有 `import` 语句：

- `from imblearn.over_sampling import SMOTE`
- `from scipy import stats`
- `from sklearn.covariance import EllipticEnvelope`
- `from sklearn.linear_model import LogisticRegression`
- `from sklearn.metrics import confusion_matrix`
- `from sklearn.metrics import classification_report`
- `from sklearn.model_selection import train_test_split`
- `import numpy as np`
- `import pandas as pd`
- `import random`

## 分析缺失数据

本节包含几个小节，描述了缺失数据的类型、缺失数据的常见原因以及为缺失数据输入值的各种方法。请记住，异常值检测、欺诈检测和异常检测涉及的是*已存在*的有问题的数据，其严重程度各不相同。

相比之下，缺失数据提出了一个不同类型的问题，引发以下思考：对于缺失值，你能做些什么？是丢弃包含缺失值的数据点（例如 CSV 文件中的行）更好，还是估计合理的值来替代缺失值更好？缺失数据会对数据集的彻底分析产生不利影响，而错误数据则会增加偏差和不确定性。

至此，你无疑已经意识到，对于每个数据集并不存在单一的解决方案：在学习了一些可能帮助你有效处理缺失数据值的技术后，你需要根据具体情况进行分析。

### 缺失数据的原因

数据集中缺失值有多种原因，其中一些列举如下：

- 值不可用
- 值收集不当
- 数据录入不准确

尽管你可能倾向于*总是*用一个具体的值来替换缺失值，但在某些情况下，你无法确定一个值。举个简单的例子，一份包含针对30岁以下人群问题的调查，对于30岁以上的受访者将会有缺失值，在这种情况下，为缺失值指定一个值是不正确的。考虑到这些细节，有多种填充缺失值的方法，其中一些列举如下：

- 删除缺失值比例较高的行（50%或更高）
- 对分类数据进行独热编码
- 处理数据不一致性
- 使用 scikit-learn 库中的 Imputer 类
- 用相邻行的值填充缺失值
- 用均值/中位数/众数值替换缺失数据
- 推断（“插补”）缺失数据的值
- 删除包含缺失数据的行

再次强调，你选择的填充缺失值的技术受到多种因素的影响，例如

- 你希望如何处理数据
- 涉及的数据类型
- 缺失值的原因（见上文）

尽管最常见的技术涉及数值特征的均值，但需要有人来确定哪种技术适用于给定的特征。

然而，如果你不确定能否插补出一个合理的值，可以考虑删除包含缺失值的行，然后用插补值和删除行来训练模型。

删除包含缺失值的行后可能出现的一个问题是，生成的数据集太小。在这种情况下，可以考虑使用 SMOTE（合成少数类过采样技术），本章稍后将讨论该技术以生成合成数据。

## PANDAS、CSV 文件和缺失数据

本节包含几个小节，其中包含基于 Python 的代码示例，这些示例创建 Pandas 数据框，然后替换数据框中的缺失值。首先，我们将查看包含一列的小型 CSV 文件，然后查看包含两列的小型 CSV 文件。稍后，我们将查看偏斜的 CSV 文件以及多行 CSV 文件。

### 单列 CSV 文件

清单 7.1 显示了 CSV 文件 `one_char_column1.csv` 的内容，清单 7.2 显示了 `one_char_column1.py` 的内容，该文件填充了 CSV 文件中的缺失值。

#### 清单 7.1: one_char_column1.csv

```
gender
Male
Male
NaN
Female
Male
```

#### 清单 7.2: one_char_column1.py

```
import pandas as pd

df1 = pd.read_csv('one_char_column1.csv')

print("=> initial dataframe contents:")
print(df1)
print()

df = df1.fillna("FEMALE")
```

## 代码清单 7.2：one_char_column1.py

```python
import pandas as pd

df1 = pd.read_csv('one_char_column1.csv')
print("=> initial dataframe contents:")
print(df1)
print()

df = df1.fillna("FEMALE")
print("dataframe after fillna():")
print(df)
print()
```

代码清单 7.2 以两条 `import` 语句开头，然后使用 `one_char_column1.csv` 的内容初始化 Pandas 数据框 `df1`，之后显示其内容。接下来的代码块调用 `fillna()` 方法，将缺失值替换为字符串 `FEMALE`。运行代码清单 7.2 中的代码，你将看到以下输出：

```
=> initial dataframe contents:
   gender
0    Male
1    Male
2     NaN
3  Female
4    Male

dataframe after fillna():
   gender
0    Male
1    Male
2  FEMALE
3  Female
4    Male
```

代码清单 7.3 显示了 CSV 文件 `one_char_column2.csv` 的内容，代码清单 7.4 显示了 `one_char_column2.py` 的内容，该文件用于填充 CSV 文件中的缺失值。

## 代码清单 7.3：one_char_column2.csv

```
gender
Male
Male
Null
Female
Male
```

## 代码清单 7.4：one_char_column2.py

```python
import pandas as pd

df1 = pd.read_csv('one_char_column1.csv')
print("=> initial dataframe contents:")
print(df1)
print()

df = df1.fillna("FEMALE")
print("dataframe after fillna():")
print(df)
print()
```

代码清单 7.4 以两条 `import` 语句开头，然后使用 `one_char_column1.csv` 的内容初始化 Pandas 数据框 `df1`，之后显示其内容。接下来的代码块调用 `fillna()` 方法，将缺失值替换为字符串 `FEMALE`。运行代码清单 7.4 中的代码，你将看到以下输出：

```
=> initial dataframe contents:
   gender
0    Male
1    Male
2     Null
3  Female
4    Male

df after fillna():
   gender
0    Male
1    Male
2     Null
3  Female
4    Male

gender mode: Male

=> first mapped dataframe:
   gender
0    Male
1    Male
2  Female
3     NaN
4    Male

=> second mapped dataframe:
   gender
0    Male
1    Male
2  Female
3  Female
4    Male
```

代码清单 7.5 显示了 CSV 文件 `one_numeric_column.csv` 的内容，代码清单 7.6 显示了 `one_numeric_column.py` 的内容，该文件用于填充 CSV 文件中的缺失值。

## 代码清单 7.5：one_numeric_column.csv

```
age
19
np.nan
16
NaN
17
```

## 代码清单 7.6：one_numeric_column.py

```python
import pandas as pd
import numpy as np

df1 = pd.read_csv('one_numeric_column.csv')
df2 = df1.copy()
print("=> initial dataframe contents:")
print(df1)
print()

maxval = 12345
df1['age'] = df1['age'].map({'np.nan': maxval})
print("=> dataframe after map():")
print(df1)
print()

# refresh contents of df1:
df1 = df2
df1['age'] = df1['age'].fillna(maxval)
print("=> refreshed dataframe after fillna():")
print(df1)
print()

df1 = df1.fillna(777)
print("dataframe after second fillna():")
print(df1)
print()

# print(df1.describe())
# error due to np.nan value:
# df1['age'].astype(int)

cols = df1.select_dtypes(np.number).columns
df1[cols] = df1[cols].fillna(9876)
print("df1 after third fillna():")
print(df1)
print()

# => this code block works:
# df1 = df1.replace('np.nan', 9876)
df1 = df1.replace({'np.nan': 9876})
print("df1 after replace():")
print(df1)
print()
```

代码清单 7.6 以两条 `import` 语句开头，然后使用 `one_numeric_column.csv` 的内容初始化 Pandas 数据框 `df1`，之后显示其内容。接下来的代码块调用 `fillna()` 方法，将缺失值替换为字符串 `FEMALE`。运行代码清单 7.6 中的代码，你将看到以下输出：

```
=> initial dataframe contents:
    age
0    19
1  np.nan
2    16
3    NaN
4    17

=> dataframe after map():
    age
0    NaN
1  12345.0
2    NaN
3    NaN
4    NaN

=> refreshed dataframe after fillna():
    age
0    19
1  np.nan
2    16
3  12345
4    17

dataframe after second fillna():
    age
0       19
1  np.nan
2       16
3    12345
4       17

df1 after third fillna():
       age
0       19
1  np.nan
2       16
3    12345
4       17

df1 after replace():
       age
0       19
1     9876
2       16
3    12345
4       17
```

## 两列 CSV 文件

代码清单 7.7 显示了 CSV 文件 `two_columns.csv` 的内容，代码清单 7.8 显示了 `two_columns.py` 的内容，该文件用于填充 CSV 文件中的缺失值。

## 代码清单 7.7：two_columns.csv

```
gender,age
Male,19
Male,np.nan
NaN,16
Female,NaN
Male,17
```

## 代码清单 7.8：two_columns.py

```python
import pandas as pd

df1 = pd.read_csv('two_columns.csv')

print("=> initial dataframe contents:")
print(df1)
print()

df1 = df1.fillna("MISSING")
print("dataframe after fillna():")
print(df1)
print()

df1 = df1.replace({'np.nan': 99})
print("dataframe after replace():")
print(df1)
print()
```

代码清单 7.8 以两条 `import` 语句开头，然后使用 `two_columns.csv` 的内容初始化 Pandas 数据框 `df1`，之后显示其内容。接下来的代码块调用 `fillna()` 方法，将缺失值替换为字符串 `FEMALE`。运行代码清单 7.8 中的代码，你将看到以下输出：

```
=> initial dataframe contents:
   gender       age
0    Male        19
1    Male    np.nan
2     NaN        16
3   Female       NaN
4    Male        17

dataframe after fillna():
   gender       age
0    Male        19
1    Male    np.nan
2  MISSING       16
3   Female  MISSING
4    Male        17

dataframe after replace():
   gender       age
0    Male        19
1    Male        99
2  MISSING       16
3   Female  MISSING
4    Male        17
```

代码清单 7.9 显示了 CSV 文件 `two_columns2.csv` 的内容，代码清单 7.10 显示了 `two_columns2.py` 的内容，该文件用于填充 CSV 文件中的缺失值。

## 代码清单 7.9：two_columns2.csv

```
gender,age
Male,19
Male,NaN
NaN,16
Female,18
Male,17
```

## 代码清单 7.10：two_columns2.py

```python
import pandas as pd

df1 = pd.read_csv('two_columns2.csv')
df2 = df1.copy()

print('=> initial dataframe contents:')
print(df1)
print()

# calculates the mean value on the
# 'age' column and skips NaN values:
full_avg = df1.mean()
print("full_avg:")
print(full_avg)
print()

avg = df1['age'].mean()
print("average age:", avg)
print()

# WRONG: *all* values are updated:
df1['age'] = df1['age'].mean()
print("updated all with same avg:")
print(df1)
print()

# refresh contents of df1:
df1 = df2

# fillna() replaces NaN with avg:
df1['age'] = df1['age'].fillna(avg)
print("updated age NaN with avg:")
print(df1)
print()

# this does not replace NaN with avg:
# df1 = df1.replace({'NaN': avg})

mode = df1['gender'].mode()[0]
print("mode:", mode)

df1['gender'] = df1['gender'].fillna(mode)
print("updated gender NaN with mode:")
print(df1)
print()
```

代码清单 7.10 以两条 `import` 语句开头，然后使用 `two_columns2.csv` 的内容初始化 Pandas 数据框 `df1`，之后显示其内容。接下来的代码块调用 `fillna()` 方法，将缺失值替换为字符串 `FEMALE`。运行代码清单 7.10 中的代码，你将看到以下输出：

```
=> initial dataframe contents:
   gender  age
0    Male  19.0
1    Male   NaN
2     NaN  16.0
3  Female  18.0
4    Male  17.0

full_avg:
age    17.5
dtype: float64

average age: 17.5

updated all with same avg:
   gender   age
0    Male  17.5
1    Male  17.5
2     NaN  17.5
3  Female  17.5
4    Male  17.5

updated age NaN with avg:
   gender   age
0    Male  19.0
1    Male  17.5
2     NaN  16.0
3  Female  18.0
4    Male  17.0

mode: Male
updated gender NaN with mode:
  gender  age
0    Male  19.0
1    Male  17.5
2    Male  16.0
3  Female  18.0
4    Male  17.0
```

## 缺失数据与插补

通常，数据清洗涉及以下一项或多项任务，这些任务因数据集而异：

-   统计缺失数据值
-   删除/丢弃冗余列
-   为缺失数据赋值
-   删除重复值
-   检查不正确的值
-   确保数据一致性
-   使用 Imputer 类（用均值、中位数和 most_frequent 填充）

此外，你可以使用以下技术为缺失值分配前一个/后一个值：

-   随机值插补
-   多重插补
-   匹配和 Hot Deck 插补

在线搜索包含上述任何技术详细信息的文章。

### 统计缺失数据值

代码清单 7.11 显示了 `missing_values2.py` 的内容，该文件演示了如何统计 Pandas 数据框中的缺失数据值。

## 代码清单 7.11：missing_values2.py

```python
import pandas as pd
import numpy as np

"""
Count NaN values in one column:
df['column name'].isna().sum()

Count NaN values in an entire data frame:
df.isna().sum().sum()
"""
```

统计一行中的 NaN 值：
df.loc[[index value]].isna().sum().sum()
"""

data = {'column1': [100,250,300,450,500,np.nan,650,700,np.nan],
        'column2': ['X','Y',np.nan,np.nan,'Z','A','B',np.nan,np.nan],
        'column3':['XX',np.nan,'YY','ZZ',np.nan,np.nan,'AA',np.nan,np.nan]
        }

df = pd.DataFrame(data,columns=['column1','column2','column3'])
print("dataframe:")
print(df)

print("Missing values in 'column1':")
print(df['column1'].isna().sum())

print("Total number of missing values:")
print(df.isna().sum().sum())

print("Number of missing values for row index 7 (= row #8):")
print(df.loc[[7]].isna().sum().sum())
```

清单 7.11 以两条导入语句和一个注释块开始，该注释块解释了几个与值求和以及用于在数据集中查找 NaN 值的 `isna()` 方法相关的 Pandas 方法的用途。

清单 7.11 的下一部分初始化了一个字典，其中包含三个用于初始化 Pandas 数据框 `df` 的值数组。接下来，显示第 1 列中的缺失值，然后是 `df` 每一列的缺失值数量。最后的代码块显示索引为 7 的行（即第 8 行）的缺失值数量。运行清单 7.11 中的代码，你将看到以下输出：

```
dataframe:
   column1 column2 column3
0    100.0       X      XX
1    250.0       Y     NaN
2    300.0     NaN      YY
3    450.0     NaN      ZZ
4    500.0       Z     NaN
5      NaN       A     NaN
6    650.0       B      AA
7    700.0     NaN     NaN
8      NaN     NaN     NaN
```

Missing values in 'column1':
2
Total number of missing values:
11
Number of missing values for row index 7 (= row #8):
2

以下网站提供了更多用于数据清洗的 Python 代码示例：
https://tengd.com/blog/data-cleaning-with-python-pandas/

## 删除冗余列

清单 7.12 展示了 `drop_columns.py` 的内容，该文件演示了如何从 Pandas 数据框中删除冗余列。

### 清单 7.12：drop_columns.py

```
import pandas as pd

# 在此处指定一个有效的 CSV 文件：
df1 = pd.read_csv("my_csv_file.csv") # <= 指定你自己的 CSV 文件

# 删除冗余列：
df2 = df1.drop(['url'],axis=1)

# 删除缺失值超过 50% 的列
df3 = df2.dropna(thresh=half_count,axis=1)
```

清单 7.12 使用 CSV 文件 `my_csv_file.csv` 的内容初始化 Pandas 数据框 `df1`，然后使用 `df1` 的内容初始化 Pandas 数据框 `df2`，接着删除 `url` 列或你的 CSV 文件中存在的其他列。最后，使用 Pandas 数据框 `df2` 的内容初始化 Pandas 数据框 `df3`，之后删除缺失值超过 50% 的列。

## 删除重复行

*数据去重*指的是删除行级重复数据值的任务。清单 7.13 展示了 `duplicates.csv` 的内容，清单 7.14 展示了 `duplicates.sh` 的内容，该脚本删除重复行并创建包含唯一行的 CSV 文件 `no_duplicates.csv`。

### 清单 7.13：duplicates.csv

```
Male,19,190,0
Male,19,190,0
Male,15,180,0
Male,15,180,0
Female,16,150,0
Female,16,150,0
Female,17,170,0
Female,17,170,0
Male,19,160,0
Male,19,160,0
```

### 清单 7.14：remove-duplicates.sh

```
filename1="duplicates.csv"
filename2="no_duplicates.csv"

cat $filename1 | sort |uniq > $filename2
```

清单 7.14 很简单：在将变量 `filename1` 和 `filename2` 分别初始化为输入和输出文件的名称后，剩余的唯一代码片段包含一个带有命令序列的 Unix 管道（“|”）。最左边的命令显示输入文件的内容，该内容被重定向到 `sort` 命令，该命令对输入行进行排序。`sort` 命令的结果被重定向到 `uniq` 命令，该命令删除重复行，此结果集被重定向到变量 `filename2` 中指定的文件。

`sort` 命令后面必须跟着 `uniq` 命令：这是 `uniq` 命令能够删除相邻重复行的方式。运行清单 7.14 中的代码，你将看到清单 7.15 中显示的输出。

### 清单 7.15：no_duplicates.csv

```
Male,19,190,0
Female,16,150,0
Female,17,170,0
Male,15,180,0
Male,19,160,0
Male,19,190,0
Male,19,190,0
```

## 显示重复行

前面的示例向你展示了如何查找唯一行，而本节中清单 7.16 中的代码示例向你展示了如何查找重复行。

### 清单 7.16：find-duplicates.sh

```
filename1="duplicates.csv"
sorted="sorted.csv"
unique="unique.csv"
multiple="multiple.csv"

# 排序后的行：
cat $filename1 | sort > $sorted

# 唯一行：
cat $sorted | uniq > $unique

# 重复行：
diff -u $sorted $unique |sed -e '1,3d' -e 's/^ //' -e 's/-//' > $multiple
```

清单 7.16 首先初始化几个标量变量作为文件名，这些文件将包含基于 CSV 的数据。清单 7.16 的其余部分由两个带有 `cat` 命令的语句和另一个带有 `diff` 命令的语句组成，这些语句将以下三个 CSV 文件填充数据：
sorted.csv
unique.csv
multiple.csv

第一个 `cat` 命令将 `duplicates.csv` 的内容通过管道传递给 `sort` 命令，后者又将 `duplicates.csv` 中排序后的行集填充到 CSV 文件 `sorted.csv` 中。此外，`sorted.csv` 中的重复行（如果有的话）将作为连续行出现在 `sorted.csv` 中。
第二个 `cat` 命令将 `sorted.csv` 的内容通过管道传递给 `uniq` 命令，后者又将 `sorted.csv` 中的唯一行填充到 `unique.csv` 中，使得文件 `unique.csv` 中的行是唯一的。
最后，`diff` 命令突出显示 `sorted.csv` 和 `unique.csv` 内容之间的差异。`diff` 命令的输出是 `sed` 命令的输入，该命令执行三件事：

- 从其输入中删除前三行文本
- 从其输入中删除开头的空格字符
- 从其输入中删除开头的连字符（-）字符

`sed` 命令完成后，输出被重定向到文件 `$multiple`，该文件包含重复行。运行清单 7.17 中的代码以查看 `multiple.csv` 的内容：

```
Female,16,150,0
Female,16,150,0
Female,17,170,0
Female,17,170,0
Male,15,180,0
Male,15,180,0
Male,19,160,0
Male,19,160,0
Male,19,190,0
Male,19,190,0
```

## 数据值的一致性

数据一致性的一个例子是验证给定特征中的数据是否包含相同的度量单位。例如，以下三个项目具有不同度量单位的数值，因此需要更新它们以具有相同的度量单位（无论是 kph、mph 还是你指定的其他度量单位）：

- 50mph
- 50kph
- 100mph
- 20kph

清单 7.18 展示了 `same_units.sh` 的内容，该脚本演示了如何确保一组字符串中的值具有相同的度量单位。

### 清单 7.18：same_units.sh

```
strings="120kph 100mph 50kph"
new_unit="fps"

for x in `echo $strings`
do
    number=`echo $x | tr -d [a-z][A-Z]`
    unit=`echo $x | tr -d [0-9][0-9]`
    echo "initial: $x"
    new_num="${number}${new_unit}"
    echo "new_num: $new_num"
    echo
done
```

清单 7.18 首先初始化变量 `strings` 和 `new_unit`，然后是一个 `for` 循环，该循环遍历 `strings` 变量中的每个字符串。在每次迭代中，变量 `number` 和 `unit` 分别用当前字符串（由循环变量 `x` 表示）中的字符和数字初始化。

接下来，变量 `new_num` 被初始化为 `number` 和 `new_unit` 内容的连接。运行清单 7.18 中的代码，你将看到以下输出：

```
initial: 120kph
new_num: 120fps

initial: 100mph
new_num: 100fps

initial: 50kph
new_num: 50fps
```

## 缺失数据值过多

主要包含 N/A 值的数据集，也就是说，80% 或更多是 N/A 或 NaN 值，总是令人望而生畏，但并非没有希望。作为简单的第一步，你可以删除包含 N/A 值的行，这可能导致 99% 的数据丢失。处理大多数为 N/A 值的数据集的前述“全有或全无”步骤的一个变体如下：

- 使用 kNN 填充器填充高价值列中的缺失值
- 删除缺失值超过 50% 的低优先级列
- 再次使用 KNN 填充器填充剩余的缺失值
- 尝试使用 3 或 5 作为最近邻的数量

前面的序列试图修剪不重要的数据，以便集中精力通过数据填充重建更高优先级的列。当然，没有保证的方法来挽救这样的数据集，因此在处理包含高度有限数据值的数据集时，你需要一些独创性。如果数据集高度不平衡，请考虑在删除列和/或行之前进行过采样。

## 分类数据

分类值通常是离散的，可以通过为每个类别指定一个数字来轻松编码。如果一个类别有 n 个不同的值，那么可视化 nxn 单位矩阵：每一行代表一个不同的值。

这种技术称为独热编码，你可以使用 scikit-learn 中的 `OneHotEncoder` 类，通过指定数据集 X 以及列索引来执行独热编码：

```
from scikit-learn.preprocessing import OneHotEncoder
ohc = OneHotEncoder(categorical_features = [0])
X = onehotencoder.fit_transform(X).toarray()
```

由于每个独热编码行包含一个 1 和 (n-1) 个零值，因此当 n 很大时，这种技术效率低下。另一种技术涉及 Pandas `map()` 函数，该函数用包含数值的单列替换字符串值。例如，以下代码块将 Male 和 Female 分别替换为 0 和 1：

```
values = {'Male' : 0, 'Female' : 1}
df['gender'] = df['gender'].map(values)
```

前述代码的一个变体是以下代码块：

```
data['gender'].replace(0, 'Female', inplace=True)
data['gender'].replace(1, 'Male', inplace=True)
```

前述代码的另一个变体是此代码块：

```
data['gender'].replace([0,1], ['Male', 'Female'], inplace=True)
```

请记住，Pandas `map()` 函数会将无效条目转换为 NaN。

## 数据不一致

当不同的值本应是相同的值时，就会发生数据不一致，例如 “smith” 和 “SMITH” 而不是 “Smith”。另一个例子可能是 “YES”、“Yes”、“YS”，以及用“ys”代替“yes”。除了“ys”之外，在所有情况下，你都可以将所有其他字符串转换为小写，从而分别将所有字符串替换为“smith”或“yes”。

或者，如果有太多不同的值需要手动指定，你可以使用基于Python的Fuzzy Wuzzy模块。该模块通过比较两个字符串并生成一个数值来识别可能相同的字符串，其中数值越接近100，表示两个字符串相同的概率越高。

## 均值填充

清单7.19展示了`mean_imputation.py`的内容，向你展示如何用每个特征的均值替换缺失值。

### 清单7.19：mean_imputation.py

```python
import numpy as np
import pandas as pd
import random

filename="titanic.csv"
df = pd.read_csv(filename)

# display null values:
print("=> Initial df.isnull().sum():")
print(df.isnull().sum())
print()

# replace missing ages with mean value:
df['age'] = df['age'].fillna(df['age'].mean())

"""
Or use median(), min(), or max():
df['age'] = df['age'].fillna(df['age'].median())
df['age'] = df['age'].fillna(df['age'].min())
df['age'] = df['age'].fillna(df['age'].max())
"""

# FILL MISSING DECK VALUES WITH THE mode():
mode = df['deck'].mode()[0]
#df['deck'] = df['deck'].fillna(mode)

print("=> new age and deck values:")
print(df[['deck','age']])
```

清单7.19以几个`import`语句开始，然后用CSV文件`titanic.csv`的内容填充Pandas数据框`df`。清单7.19的下一部分显示了具有空值的行数，接着将缺失的年龄值设置为现有年龄值的均值。接下来的注释块向你展示了如何用年龄的中位数、最小值和最大值来初始化缺失的年龄值。

下一个代码片段用`deck`值的`mode`（众数）初始化变量`mode`，这些值是章节字符串（这意味着我们不能使用`mode`值的均值）。运行清单7.19中的代码，你将看到以下输出：

```
=> Initial df.isnull().sum():
survived          0
pclass            0
sex               0
age             177
sibsp             0
parch             0
fare              0
embarked          2
class             0
who               0
adult_male        0
deck            688
embark_town       2
alive             0
alone             0
dtype:            int64
```

```
=> new age and deck values:
[    deck       age
0      C  22.000000
1      C  38.000000
2      C  26.000000
3      C  35.000000
4      C  35.000000
..    ...       ...
886    C  27.000000
887    B  19.000000
888    C  29.699118
889    C  26.000000
890    C  32.000000

[891 rows x 2 columns]]
```

## 随机值填充

*随机值填充*涉及生成随机值并用它们来替换空值。清单7.20展示了`random_imputation.py`的内容，向你展示如何用从给定特征中选择的随机值来替换缺失值。

### 清单7.20：random_imputation.py

```python
import numpy as np
import pandas as pd
import random

filename="titanic.csv"
df = pd.read_csv(filename)

# display null values:
print("=> Initial df.isnull().sum():")
print(df.isnull().sum())
print()

# replace missing ages with mean value:
df['age'] = df['age'].fillna(df['age'].mean())

#Randomise missing column data
def randomize_deck(df2):
    df = df2.copy()
    data = df["deck"]
    mask = data.isnull()
    samples = random.choices( data[~mask].values , k = mask.sum() )
    data[mask] = samples
    return df

# FILL MISSING DECK VALUES WITH RANDOM non-null values:
df = randomize_deck(df)

print("=> new age and deck values:")
print(df[['deck','age']])
```

清单7.20包含与清单7.19类似的代码，以及用户定义的Python函数`randomize_deck()`，该函数调用`choices()`方法（存在于Python的`random`类中）来生成一组随机数，然后用这些随机值替换`deck`特征中的`null`值。

下一个代码片段调用`randomize_deck()`函数，用非空值更新数据框`df`，接着是一个代码片段，显示数据框`df`中`deck`和`age`特征的内容。运行清单7.20中的代码，你将看到以下输出：

```
=> Initial df.isnull().sum():
survived           0
pclass             0
sex                0
age              177
sibsp              0
parch              0
fare               0
embarked           2
class              0
who                0
adult_male         0
deck             688
embark_town        2
alive              0
alone              0
dtype: int64
```

```
=> new age and deck values:
[    deck    age
0     D  22.000000
1     C  38.000000
2     C  26.000000
3     C  35.000000
4     B  35.000000
..   ...       ...
886   E  27.000000
887   B  19.000000
888   D  29.699118
889   C  26.000000
890   E  32.000000

[891 rows x 2 columns]]
=> see warning message when this code is launched
```

## 多重填充

除了使用相同的填充值替换数据集中的每个缺失值外，另一种选择是用多个填充值替换缺失值。

举一个简单的例子，多重填充可以为数据集中的每个缺失值生成四个填充值。这些值通常彼此略有不同，以代表一定程度的抽样变异性。

接下来，用一组填充值替换缺失值，以生成一个完整的数据集。最后一步涉及对每个数据集进行分析，之后可以合并每个数据集的推断结果。这种技术类似于随机森林，其中预测是通过组合多棵树的结果来做出的。

## 匹配与热卡填充

热卡填充是通过随机选择另一行在其他变量上具有相似值的行，并使用其值来填充包含缺失值的行来执行的。

你也可以通过使用出现在相似数据点中的现有值来填充值，这是推荐系统中使用的一种技术。

例如，假设为一个数据集收集的数据涉及估计每个数据点的风险因素，其中风险是从相关文档中得出的信息。然而，信息可能不足以计算出准确的风险值。一个潜在的解决方案是找到新数据点的最近邻，然后计算最近邻中风险值的平均值。

## 零值是有效还是无效？

通常，用零替换缺失的数值是一个有风险的选择：如果特征的值是1,000到5,000之间的正数（或其他正数范围），这个值显然是不正确的。对于具有数值的特征，用现有值的均值替换缺失值可能比零值更好（除非平均值等于零）；也可以考虑使用中位数。对于分类数据，考虑使用众数来替换缺失值。

有些情况下，你可以用现有值的均值来填充缺失值，但不能用零值，反之亦然。第一个例子，假设一个属性包含一组人的身高（以厘米为单位）。在这种情况下，均值可能是一个合理的填充值，而0则存在以下问题：
- 1. 是一个无效值（没有人身高为0）
- 2. 会扭曲统计量，如均值和方差

当最小允许值是正数时，你可能倾向于使用均值而不是0，但在处理高度不平衡的数据集时要小心。第二个例子，考虑一个由50名居民组成的小社区，其中：
- 1. 45人的年平均收入为50,000美元
- 2. 另外4名居民的年收入为10,000,000美元
- 3. 1名居民的年收入未知

尽管前面的例子可能看起来有些牵强，但中位数收入很可能比平均收入更可取，当然也比填充0值要好。

第三个例子，假设一家公司为多个办公室分部生成每周销售报告，而一个新办公室已经开业但尚未产生任何销售。在这种情况下，使用均值来填充该分部的缺失值会产生虚假结果。因此，对于所有与销售相关的数量，使用0值是有意义的，这将准确反映新分部的销售相关状况。

## 偏斜数据集

本节包含三个文件：一个偏斜的CSV文件、一个生成单行输出的shell脚本，以及另一个将前述“单行”拆分为包含四列的行的shell脚本。

清单7.21展示了CSV文件`skewed_four_columns.csv`的内容，清单7.22展示了`gen_one_line.sh`的内容，清单7.23展示了生成由列数相等的行组成的输出的`skewed_four_columns.sh`的内容。

**清单7.21: skewed_four_columns.csv**

```
survived,pclass,sex,age
0,3,male,22.0,
1,1,female,38.0,1,3,
female,26.0,1,1,female,35.0,
0,3,male,35.0,0,3,
male,23.0,0,1,male,54.0,0,3,male,2.0,1,3,female,27.0
1,2,
female,14.0,
1,3,female,4.0,
1,1,female,
58.0,
0,3,male,20.0,
0,3,
male,39.0,
0,3,female,14.0,
1,2,female,55.0,0,3,male,2.0,1,2,male,23.0,
0,3,female,31.0,
```

**清单7.22: gen_one_line.sh**

```
filename="skewed_four_columns.csv"
cat $filename |sed "1d" | awk -F"," '{ printf("%s",$0) }'
```

清单7.22使用`sed`命令删除其输入（即CSV文件的内容）的第一行。`sed`命令的输出被发送到`awk`命令，该命令在打印每个输入行时不添加换行符，从而生成CSV文件内容的单行字符串。运行清单7.22中的代码，你将看到以下输出：

```
0,3,male,22.0,1,1,female,38.0,1,3,female,26.0,1,1,female,35.0,0
,3,male,35.0,0,3,male,23.0,0,1,male,54.0,0,3,male,2.0,1,3,fe
male,27.01,2,female,14.0,1,3,female,4.0,1,1,female,58.0,0,3,
male,20.0,0,3,male,39.0,0,3,female,14.0,1,2,female,55.0,0,3,
male,2.0,1,2,male,23.0,0,3,female,31.0,
```

请注意，shell脚本`gen_one_line.sh`与清单7.23中以粗体显示的初始部分相匹配，并且该shell脚本实际上并未在此任务的解决方案中使用。向你展示`gen_one_line.sh`的输出是为了确保你理解其输出是清单7.22中第二个`awk`命令的输入，该命令包含将输入文本拆分为包含四个字段的文本行的代码。

### 清单7.23: skewed_four_columns2.sh

```
filename="skewed_four_columns.csv"
cat $filename |sed "1d" | awk -F"," '{ printf("%s", $0) }'
    | awk -F"," '
BEGIN { colCount = 4 }
{
    for(i=1; i<=NF; i++) {
        printf("%s,", $i)
        #if(i < colCount) { printf(",")}
        if(i % colCount == 0) { printf("\n") }
    }
}
' | sed -e 's/,$//' -e 's/,$//'
```

清单7.23以`cat`命令开始，该命令输出变量`filename`中指定文件的内容，这成为`sed`命令的输入，该命令仅删除第一行（即标题行）。

`sed`命令的输出是*第一个*`awk`命令的输入，该命令通过调用`printf()`语句（该语句在每个输入行后抑制换行符）生成单行字符串。第一个`awk`命令的输出成为*第二个*`awk`命令的输入，该命令首先将变量`colCount`初始化为4，这是我们希望在每个输出行中出现的字段数。

第二个`awk`命令的主体依次打印一个字段和一个逗号。当打印了四个字段后，还会打印一个换行符，这就是我们为每个输出行生成四个字段的方式。

最后，`awk`命令的输出生成一组行，每行末尾有一个逗号，并且在最终输出中有两个连续的逗号。这些额外的逗号通过以下代码片段移除：

```
sed -e 's/,$//' -e 's/,$//'
```

运行清单7.23中的代码，你将看到以下输出：

```
0,3,male,22.0
1,1,female,38.0
1,3,female,26.0
1,1,female,35.0
0,3,male,35.0
0,3,male,23.0
0,1,male,54.0
0,3,male,2.0
1,3,female,27.0
1,2,female,14.0
1,3,female,4.0
1,1,female,58.0
0,3,male,20.0
0,3,male,39.0
0,3,female,14.0
1,2,female,55.0
0,3,male,2.0
1,2,male,23.0
0,3,female,31.0
```

## 包含多行记录的CSV文件

本节包含一个具有多行记录的CSV文件，其中每个字段位于单独的行上（例如，`survived:0`），而不是每个记录的逗号分隔字段值。
当我们使用`awk`时，解决方案出奇地简单：将`RS`设置为分隔记录的字符串模式。在我们的例子中，我们需要将`RS`设置为`\n\n`，之后`$0`将包含每个多行记录的内容。此外，指定`FS='\n'`，以便将每一行视为一个字段（即`$1`、`$2`等）。
清单7.24展示了CSV文件`multi_line_rows.csv`的内容，清单7.25展示了`multi_line_rows.sh`的内容。

**清单7.24: multi_line_rows.csv**

```
survived:0
pclass:3
sex:male
age:22.0

survived:1
pclass:1
sex:female
age:38.0

survived:0
pclass:3
sex:male
age:35.0

survived:1
pclass:3
sex:female
age:27.0
```

### 清单7.25: multi_line_rows.sh

```
filename="multi_line_rows.csv"

cat $filename | awk '
BEGIN { RS="\n\n"; FS="\n" }
{
    # name/value pairs have this format:
    # survived:0 pclass:3 sex:male age:22.0
    split($1,arr,":"); printf("%s,",arr[2]);
    split($2,arr,":"); printf("%s,",arr[2]);
    split($3,arr,":"); printf("%s,",arr[2]);
    split($4,arr,":"); printf("%s\n",arr[2]);
}'
```

清单7.25中的主要思想以粗体显示，它将RS（记录分隔符）的值指定为两个连续的换行符，然后将FS（字段分隔符）指定为换行符。主体代码块基于冒号（":"）分隔符拆分字段$1、$2、$3和$4，然后打印第二个字段，即实际的数据值。

请注意，arr[1]包含字段的名称，如survived、pclass、sex或age，而arr[2]包含字段的值。运行清单7.25中的代码，你将看到以下输出：

```
0,3,male,22.0
1,1,female,38.0
0,3,male,35.0
1,3,female,27.0
```

还有一个细节：清单7.25没有显示包含字段名称的标题行。清单7.26向你展示如何修改清单7.25以生成标题行。

### 清单7.26: multi_line_rows2.sh

```
filename="multi_line_rows.csv"

cat $filename | awk '
BEGIN { RS="\n\n"; FS="\n"; count=0}
{
    if(count == 0) {
        count += 1
        split($1,arr,":"); header = arr[1]
        split($2,arr,":"); header = header "," arr[1]
        split($3,arr,":"); header = header "," arr[1]
        split($4,arr,":"); header = header "," arr[1]
        print header
    }

    # name/value pairs have this format:
    # survived:0 pclass:3 sex:male age:22.0
    split($1,arr,":"); printf("%s,",arr[2]);
    split($2,arr,":"); printf("%s,",arr[2]);
    split($3,arr,":"); printf("%s,",arr[2]);
    split($4,arr,":"); printf("%s\n",arr[2]);
}'
```

清单7.26将变量`count`初始化为0，然后是一个条件代码块，该代码块通过依次连接字段名来构建变量`header`（将包含字段名称）的内容。打印`header`的内容，并且由于`count`的值已递增，此代码块仅执行一次，从而防止`header`行被重复显示。运行清单7.26中的代码，你将看到以下输出：

```
survived,pclass,sex,age
0,3,male,22.0
1,1,female,38.0
0,3,male,35.0
1,3,female,27.0
```

前述代码的其他变体也是可能的，例如更改字段的显示顺序。清单7.27以相反顺序显示字段：`age`、`sex`、`pclass`和`survived`。

### 清单7.27: multi_line_rows3.sh

```
filename="multi_line_rows.csv"

cat $filename | awk '
BEGIN { RS="\n\n"; FS="\n"; count=0}
{
    # fields displayed in reverse order:
    if(count == 0) {
        count += 1
        split($4,arr,":"); header = arr[1]
        split($3,arr,":"); header = header "," arr[1]
        split($2,arr,":"); header = header "," arr[1]
        split($1,arr,":"); header = header "," arr[1]
        print header
    }

    # name/value pairs have this format:
    # survived:0 pclass:3 sex:male age:22.0
    split($1,arr,":"); survived = arr[2];
```

## 泰坦尼克号CSV文件的列子集与行子范围

在本章的这个阶段，你已经掌握了足够的知识，可以根据字段显示的顺序创建自己的变体。请注意，CSV文件仅包含泰坦尼克号CSV文件中字段的一个子集。作为本节的最后一个示例，清单7.28展示了泰坦尼克号数据集中由幸存乘客组成的列子集和行子范围。

**清单7.28：titanic-subrange.sh**

```bash
filename="titanic.csv"

cat $filename | awk -F", " '
BEGIN { start_row = 10; end_row=25; survived_count = 0
    print "=> The row range is from",start_row,"to",end_row,"\n"
}
{
    if(count == 0) {
        count += 1
        header = $3 "," $4 "," $7
        print header
    }
    if(count >= start_row && count <= end_row) {
        if($1 ~ /1/) {
            survived_count += 1
            print $3 "," $4 "," $7
        }
    }
    count += 1
}
END { print "\n=> Number of survivors:",survived_count}
'
```

清单7.28首先初始化一些标量变量，将起始行号指定为10，结束行号指定为25，并希望打印titanic.csv数据集中第10行到第25行之间的行。主体代码的第一部分一次性显示了第三、第四和第七列的列标题。

下一部分代码在计数器`count`介于先前初始化的起始值和结束值之间时执行。此外，如果第一个字段等于1，代码会递增变量`survived_count`。接下来，变量`count`递增1，以便初始代码块不会再次执行。运行清单7.28中的代码，你将看到以下输出：

```
=> The row range is from 10 to 25

sex,age,fare
female,27.0,11.1333
female,14.0,30.0708
female,4.0,16.7
female,58.0,26.55
female,55.0,16.0
male,,13.0
female,,7.225
male,34.0,13.0
female,15.0,8.0292
male,28.0,35.5

=> Number of survivors: 10
```

解决此任务的另一种方法是结合使用`head`和`tail`命令来提取从第10行到第25行的行范围，如下所示：

```bash
cat $filename | head -26 | tail -15
```

但是，前面的代码片段没有保留标题行，因此你需要进行一些进一步的调整。

## 数据归一化

归一化是缩放数据集中数值列的过程，使其具有共同的尺度。此外，缩放按如下方式执行：

1.  将值缩放到范围 [0,1]
2.  不丢失信息
3.  不扭曲值范围中存在的任何差异。

你可以通过Scikit-Learn库中的函数`MinMaxScaler()`执行数据归一化。

## 为数据分配类别

清单7.29展示了`product_prices.csv`的内容，清单7.30展示了`assign_classes.py`的内容，该脚本说明了如何为数据集中的每一行分配一个类别值。

### 清单7.29：product_prices.csv

```
item,price
product1,100
product2,200
product3,250
product4,300
product5,400
```

### 清单7.30：assign_classes.py

```python
import pandas as pd

df = pd.read_csv("product_prices.csv")
print("contents of df:")
print(df)
print()

# define class ranges:
def class_value2(y):
    if y<=100:
        return '(1) 0 - 100'
    elif y<=200:
        return '(2) 100 - 200'
    elif y<=250:
        return '(3) 200 - 250'
    else:
        return '(4) 250+'

def class_value(y):
    if y<=100:
        return '1'
    elif y<=200:
        return '2'
    elif y<=250:
        return '3'
    else:
        return '4'

df['class1'] = df['price'].apply(class_value)
df['class2'] = df['price'].apply(class_value2)

print('contents of df:')
print(df)
```

清单7.30使用CSV文件product_prices.csv（如清单7.29所示）的内容初始化Pandas数据框`df`，并显示其内容。
清单7.30的下一部分是Python函数`class_value2`，它返回一个字符串，其内容是基于参数`y`的值范围。例如，如果`y`小于或等于100，该函数返回字符串`(1) 0 - 100`，对于更大的`y`值则返回类似的字符串。
清单7.30的下一部分是Python函数`class_value`，它根据参数`y`返回字符串`1`、`2`、`3`或`4`。清单7.30的最后一部分通过调用`apply()`方法并传入Python函数`class_value`和`class_value2`，分别初始化`df`中的列`class1`和`class2`。运行清单7.30中的代码，你将看到以下输出：

```
contents of df:

   item  price
0  product1    100
1  product2    200
2  product3    250
3  product4    300
4  product5    400
```

```
contents of df:

   item  price  class1         class2
0  product1    100       1  (1) 0 - 100
1  product2    200       2  (2) 100 - 200
2  product3    250       3  (3) 200 - 250
3  product4    300       4  (4) 250+
4  product5    400       4  (4) 250+
```

## 其他数据清洗任务

作为快速回顾，以下是属于数据清洗的其他任务，可能与给定数据集相关：

-   检测异常值/异常数据
-   处理缺失数据
-   处理不正确的数据
-   处理重复数据
-   移除隐藏的控制字符（例如：\t, ^L, ^M）
-   移除HTML标签（如 `<div>` 和 `<a>`）
-   处理变音符号
-   检查数据序列中的间隙
-   检查异常分布
-   检查实际数据，而不是依赖文档

## DeepChecks与数据验证

DeepChecks是一个Python模块，允许你指定一组规则来验证数据集中的数据：
https://deepchecks.com/
一个DeepChecks套件包含一个或多个检查，其中每个检查根据检查的结果显示通过/失败输出。此外，可以向检查添加、修改或删除条件，套件中的每个检查也是如此。如果你编写过Java单元测试，那么DeepChecks可能会让你想起JUnit，JUnit是由“极限编程”方法论的创建者Kent Beck编写的。

## 处理分类数据

具有分类数据的特征可能会遇到各种问题，例如缺失数据、无效数据或格式不一致的数据。以下部分讨论了不一致分类数据的示例，随后讨论了如何将分类数据映射到数值。

### 处理不一致的分类数据

本节包含处理不一致数据值的示例。对于基数非常低的特征，考虑删除这些特征，同样对于零方差或非常低方差的数值列也是如此。
接下来，检查分类列的内容是否存在拼写不一致或错误。例如，假设一个特征包含值M和F（代表男性和女性），以及混合的性别相关字符串，其中一些如下所列：

-   male
-   Male
-   female
-   Female
-   m
-   f
-   M
-   F

前面的性别分类值可以替换为两个分类值（除非你有充分的理由保留其他一些值）。此外，如果你正在训练一个分析涉及单一性别的模型，那么你需要确定数据集中的哪些行（如果有）必须被排除。还要检查分类数据列中是否存在多余或缺失的空格。

检查具有多种数据类型的数据值，例如一个数值列中数字以数字形式存在，而某些数字以字符串或对象形式存在。确保数据格式一致（例如整数或浮点数），并且日期具有相同的格式（例如，不要将`mm/dd/yyyy`日期格式与其他日期格式（如`dd/mm/yyyy`）混合使用）。

### 将分类数据映射到数值

字符数据通常称为*分类数据*，其示例包括人名、家庭或工作地址以及电子邮件地址。许多类型的分类数据涉及短值列表。例如，一周中的天数和一年中的月份分别涉及七个和十二个不同的值。注意一周中的天数之间存在关系：每一天都有前一天和后一天，一年中的月份也类似。

汽车的颜色彼此独立：红色并不比蓝色“更好”或“更差”。然而，某种颜色的汽车可能在统计上具有更高的事故率，这对保险公司来说很有趣，但我们在此不讨论这种情况。

有几种众所周知的技术可以将分类值映射到一组数值。一个需要执行此转换的简单示例涉及泰坦尼克号数据集中的性别特征。此特征是训练机器学习模型的相关特征之一。性别特征的值集为`{M, F}`。正如你将在本章后面看到的，Pandas使得将值对`{M, F}`转换为值对`{0, 1}`变得非常容易。

另一种映射技术涉及将一组分类值映射到一组连续的整数值。例如，集合`{Red, Green, Blue}`可以映射到整数集`{0, 1, 2}`。集合`{Male, Female}`可以映射到整数集`{0, 1}`。一周中的天数可以映射到`{0, 1, 2, 3, 4, 5, 6}`。注意一周的第一天取决于国家：在某些情况下是星期日，在其他情况下是星期一。

另一种技术称为*独热编码*，它将每个值转换为一个*向量*（如果需要复习向量，请查看维基百科）。因此，`{Male, Female}`可以由向量`[1, 0]`和`[0, 1]`表示，颜色`{Red, Green, Blue}`可以由向量`[1, 0, 0]`、`[0, 1, 0]`和`[0, 0, 1]`表示。

如果你将两个性别的向量垂直“对齐”，它们会形成一个2x2的单位矩阵，对颜色{R, G, B}做同样的操作则会形成一个3x3的单位矩阵，如下所示：

```
[1, 0, 0]
[0, 1, 0]
[0, 0, 1]
```

如果你熟悉矩阵，你可能已经注意到前面的向量组看起来像一个3x3的单位矩阵。事实上，这种技术可以以一种直接的方式进行推广。具体来说，如果你有n个不同的分类值，你可以将每个值映射到一个n x n单位矩阵中的一个向量。

再举一个例子，职位头衔集合{"Intern", "Junior", "Mid-Range", "Senior", "Project Leader", "Dev Manager"}在薪资方面存在层级关系（薪资也可能重叠，但我们暂时忽略这个细节）。

另一组分类数据涉及一年中的季节：{ "Spring", "Summer", "Autumn", "Winter" }。虽然这些值通常是相互独立的，但在某些情况下季节很重要。例如，月降雨量、平均温度、犯罪率和止赎率的值可能取决于季节、月份、周甚至一年中的某一天。

如果一个特征具有大量的分类值，那么独热编码将为每个数据点生成许多额外的列。由于新列中的大多数值等于0，这会增加数据集的稀疏性，可能导致更多的过拟合，并对你在训练过程中采用的机器学习算法的准确性产生不利影响。

一种解决方案是使用基于序列的方案，将N个类别映射到整数1, 2, . . . , N。另一种解决方案涉及检查每个分类值的行频率。例如，假设N等于20，并且对于某个给定特征，95%的值有3个分类值。你可以尝试以下方法：

1.  将值1、2和3分配给这三个分类值。
2.  分配反映这些分类值相对频率的数值。
3.  将类别“OTHER”分配给其余的分类值。
4.  删除其分类值属于那5%的行。

## 将分类数据映射为独热编码值

清单7.31展示了`one_hot_encode.py`的内容，该文件说明了如何对CSV文件执行独热编码。

### 清单7.31: one_hot_encode.py

```python
import pandas as pd
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

filename="titanic.csv"
df = pd.read_csv(filename)

sns.countplot(x='class',data=df)
#plt.show()

print("=> class values:")
print(df['class'])
print()

# create ohe values:
ohe = pd.get_dummies(df['class'])
print("=> ohe:")
print(ohe)
```

清单7.31以几个`import`语句开始，然后是一段代码片段，该片段用CSV文件`titanic.csv`的内容初始化Pandas数据框`df`。下一个代码片段生成一个图表，显示`class`特征中每个标签（共有三个这样的标签）的相对频率。

清单7.31的下一部分显示了整个CSV文件中`class`特征的值集合。清单7.31的最后一部分调用了`get_dummies()`方法，该方法生成三个新列，分别代表分类值`First`、`Second`和`Third`的独热编码。运行清单7.31中的代码，你将看到以下输出：

```
=> class values:
0      Third
1      First
2      Third
3      First
4      Third
...
886    Second
887    First
888    Third
889    First
890    Third
Name: class, Length: 891, dtype: object
```

```
=> ohe:
   First  Second  Third
0      0       0      1
1      1       0      0
2      0       0      1
3      1       0      0
4      0       0      1
..      ...     ...     ...
886     0       1       0
887     1       0       0
888     0       0       1
889     1       0       0
890     0       0       1

[891 rows x 3 columns]
```

## 处理货币

货币的格式取决于国家，这包括对货币（以及通常的小数值）中“,”和“.”的不同解释。例如，1,124.78在美国等于“一千一百二十四点七八”，而在欧洲，1.124,78具有相同的含义（即“,”符号和“.”符号互换）。

如果你需要合并包含不同货币格式的数据集中的数据，那么你可能需要将所有不同的货币格式转换为单一的通用货币格式。还有一个细节需要考虑：货币汇率可能每天波动，这会影响税款、滞纳金等的计算。虽然你可能很幸运不必处理这些问题，但了解它们仍然值得。

下一个代码示例向你展示如何计算一对货币之间的价值，以及如何计算比特币的美元价值。作为初始步骤，从命令行运行以下命令：
pip3 install forex-python

清单7.32展示了`convert_currency.py`的内容，该文件说明了如何确定一些货币价值。

### 清单7.32: convert_currency.py

```python
import pandas as pd

from forex_python.converter import CurrencyRates

curr = CurrencyRates()
usd = curr.get_rates('USD')
print("USD currency:", usd)
print()

#convert USD to EURO:
usd2eur = curr.get_rate('USD', 'EUR')
print("usd2eur:", usd2eur)

#rounded = print(round(usd2eur, 3))
#print("rounded:", rounded)

from forex_python.bitcoin import BtcConverter
# Bitcoin in USD:
btc = BtcConverter()
bcoin = btc.get_latest_price('USD')
print("bcoin:  ", bcoin)
```

清单7.32以一个import语句开始，然后初始化变量curr为CurrencyRates类的一个实例，接着用一组美元货币汇率初始化变量usd。

下一个代码片段初始化从美元到欧元的货币汇率。最后一个代码块初始化变量btc为BtcConverter类的一个实例，然后显示最新的比特币美元价格。运行清单7.32中的代码，你将看到以下输出：

```
USD currency: {'EUR': 0.8880994671403198, 'JPY':
    114.6714031971581, 'BGN': 1.7369449378330375, 'CZK':
    21.611900532859682, 'DKK': 6.608081705150977, 'GBP':
    0.7415452930728242, 'HUF': 316.50088809946715, 'PLN':
    4.067850799289521, 'RON': 4.392984014209592, 'SEK':
    9.275133214920071, 'CHF': 0.9213143872113678, 'ISK':
    127.708703374778, 'NOK': 8.84884547069272, 'HRK':
    6.685168738898757, 'RUB': 76.66412078152754, 'TRY':
    13.378685612788633, 'AUD': 1.4092362344582594, 'BRL':
    5.290586145648313, 'CAD': 1.2698934280639433, 'CNY':
    6.36101243339254, 'HKD': 7.795648312611013, 'IDR':
    14321.74955595027, 'INR': 74.77531083481351, 'KRW':
    1202.1403197158081, 'MXN': 20.541385435168742, 'MYR':
    4.185523978685613, 'NZD': 1.5126110124333927, 'PHP':
    51.079928952042636, 'SGD': 1.349822380106572, 'THB':
    33.195381882770874, 'ZAR': 15.242717584369451}

usd2eur: 0.8880994671403198
bcoin:   38515.2783
```

清单7.33展示了`convert_currency2.py`的内容，该文件说明了如何并排显示国家及其货币转换率。

### 清单7.33: convert_currency2.py

```python
import pandas as pd

df = pd.DataFrame(data=['1000USD', '2000EUR', '3000EUR'], columns=['price'])
print("Dataset:")
print(df)
print()

cc = pd.DataFrame({'from': ['EUR', 'USD'], 'to': ['USD', 'EUR'], 'rate': [1.33, 0.75]})
print("Conversion Table:")
print(cc)
print()
```

清单7.33以一个import语句开始，用三个列标题初始化Pandas数据框df，然后是包含货币转换率的变量cc。下一个代码片段以表格格式显示cc的内容。运行清单7.33中的代码，你将看到以下输出：

```
Dataset:
    price
0  1000USD
1  2000EUR
2  3000EUR

Conversion Table:
  from   to  rate
0  EUR  USD  1.33
1  USD  EUR  0.75
```

清单7.34展示了`mixed_currency.csv`的内容，清单7.35展示了`convert_currency3.sh`的内容，该文件说明了在必要时如何将“,”替换为“.”以及反向替换，以便字符串具有有效的美元货币格式。该代码不会检查字符串的无效日期格式。

### 清单7.34: mixed_currency.csv

```
product1|1129.95
product2|2110,99
product3|2.110,99
product4|2.110.678,99
product5|1,130.95
```

## 清单 7.35：convert_currency3.sh

```
filename="mixed_currency.csv"

echo "=> CSV 文件的初始内容："
cat $filename
echo

echo "=> CSV 文件的更新内容："
awk -F"|" '
BEGIN { modified=0 }
{
    comma  = index($2,",")
    period = index($2,".")
    OLD2=$2

    if(comma > 0 && period == 0) {
        gsub(/,/,".",$2)
        modified += 1
        #print "comma(s) but no period:", $2
    }
    else if( comma > period ) {
        # replace right-most "," with "Z"
        gsub(/,/,"Z",$2)
        # replace "." with ","
        gsub(/\./,",",$2)
        # replace "Z" with "."
        gsub(/Z/,".",$2)
        modified += 1
        #print "comma(s) before period:", $2
    }
    NEW2=$2

    printf("OLD: %18s NEW: %15s\n",OLD2, NEW2)
}
END { print "=> Modified lines:",modified }
' < mixed_currency.csv
```

清单 7.35 首先将变量 `filename` 初始化为 `mixed_currency.csv`，然后显示其内容。清单 7.35 的下一部分是一个 `awk` 脚本，它为文件 `mixed_currency.csv` 中的每一行输入初始化变量 `comma` 和 `period`，分别代表逗号（`,`）和句点（`.`）的位置索引。与其他编程语言不同，代码中没有显式的循环关键字：相反，这是 `awk` 编程语言的一个隐式特性（可能需要一些时间来适应这种风格）。

接下来的条件代码块检查是否存在逗号且不存在句点：如果满足条件，则 `gsub()` 函数会将第二字段（即清单 7.35 中每行的数字部分）中的逗号（`,`）替换为句点（`.`），并且变量 `modified` 会递增。例如，输入行 `product3|2110,99` 会被条件块处理，并将 `$2`（即第二字段）的内容替换为值 `2110.99`。

下一段代码检查是否存在逗号和句点，并且逗号位于句点的*右侧*：如果满足条件，则执行三次替换。首先，最右边的逗号被替换为字母 `z`，然后句点被替换为逗号，接着 `z` 被替换为句点。使用以下代码片段启动清单 7.35 中的代码：
`./convert-currency3.sh`

你将看到以下输出：

```
=> CSV 文件的初始内容：
product1|1129.95
product2|2110,99
product3|2.110,99
product4|2.110.678,99
product5|1,130.95
```

```
=> CSV 文件的更新内容：
OLD:            1129.95     NEW:            1129.95
OLD:            2110,99     NEW:            2110.99
OLD:            2.110,99    NEW:            2,110.99
OLD:            2.110.678,99 NEW:           2,110,678.99
OLD:            1,130.95    NEW:            1,130.95
=> Modified lines: 3
```

## 处理日期

日历日期的格式在不同国家之间有所不同，这属于数据的*本地化*范畴（不要与 `i18n`（数据国际化）混淆）。这里展示了一些日期格式的示例（前四种可能是最常见的）：

- MM/DD/YY
- MM/DD/YYYY
- DD/MM/YY
- DD/MM/YYYY
- YY/MM/DD
- M/D/YY
- D/M/YY
- YY/M/D
- MMDDYY
- DDMMYY
- YYMMDD

如果你需要合并来自包含不同日期格式的数据集的数据，那么将不同的日期格式转换为单一的通用日期格式将确保一致性。

## 查找缺失日期

清单 7.36 展示了 `pandas_missing_dates.py` 的内容，该脚本演示了如何显示日期范围内的缺失日期。

### 清单 7.36：pandas_missing_dates.py

```
import pandas as pd

# A dataframe from a dictionary of lists
data = {'Date': ['2022-01-18', '2022-01-20', '2022-01-21', '2022-01-24'],
        'Name': ['Joe', 'John', 'Jane', 'Jim']}
df = pd.DataFrame(data)

# Setting the Date values as index:
df = df.set_index('Date')

# to_datetime() converts string format to a DateTime object:
df.index = pd.to_datetime(df.index)

start_d="2022-01-18"
end_d="2022-01-25"

# display dates that are not in the sequence:
print("MISSING DATES BETWEEN", start_d, "and", end_d, ":")
dates = pd.date_range(start=start_d, end=end_d).difference(df.index)

for date in dates:
    print("date:", date)
print()
```

清单 7.36 以一个 `import` 语句开始，然后将变量 `data` 初始化为一个列表字典，用于初始化 Pandas 数据框 `df`。接下来的代码片段将字段 `Date` 设置为索引，然后将 `df` 中的字符串转换为 `DateTime` 对象，如下所示：
`df.index = pd.to_datetime(df.index)`

然后，变量 `start_d` 和 `end_d` 被初始化为表示日期范围的字符串日期，之后变量 `dates` 被初始化为一组缺失的日期。

最后的循环显示缺失的日期。启动清单 7.36 中的代码，你将看到以下输出：

```
MISSING DATES BETWEEN 2022-01-18 and 2022-01-25 :
date: 2022-01-19 00:00:00
date: 2022-01-22 00:00:00
date: 2022-01-23 00:00:00
date: 2022-01-25 00:00:00
```

## 查找唯一日期

清单 7.37 展示了 `multiple_dates.csv` 的内容，清单 7.38 展示了 `pandas_misc1.py` 的内容，该脚本用于确定清单 7.37 中的唯一年份。

### 清单 7.37：multiple_dates.csv

```
"dates","values"
2021-01-31,40
2021-02-28,45
2021-03-31,56
2021-04-30,NaN
2022-05-31,NaN
2022-06-30,140
2022-07-31,95
2022-08-31,40
2023-09-30,55
2023-10-31,NaN
2023-11-15,65
```

### 清单 7.38：pandas_misc1.py

```
import pandas as pd

df = pd.read_csv('multiple_dates.csv', parse_dates=['dates'])
print("df:")
print(df)
print()

the_years = df['dates']
year_list = set(the_years)

arr1 = np.array([])
for long_year in year_list:
    year = str(long_year)
    short_year = year[0:4]
    arr1 = np.append(arr1,short_year)

unique_years = set(arr1)
print("unique_years:")
print(unique_years)
print()

unique_arr = np.array(pd.DataFrame.from_dict(unique_years))
print("unique_arr:")
print(unique_arr)
print()
```

清单 7.38 以一个 `import` 语句开始，然后使用 CSV 文件 `multiple_dates.csv` 的内容初始化 Pandas 数据框 `df`。在将变量 `the_years` 初始化为 `df` 中的 `dates` 特征，并将 `year_list` 初始化为变量 `the_years` 中的唯一值之后，一个循环提取每个日期的年份值，并将该值附加到 NumPy 数组 `arr1` 中。

接下来，`unique_years` 被填充为变量 `arr1` 中的唯一值，然后打印结果。最后的代码片段使用字典 `unique_years` 中的唯一年份初始化变量 `unique_arr`，并显示结果。启动清单 7.38 中的代码，你将看到以下输出：

```
MISSING DATES BETWEEN 2022-01-18 and 2022-01-25
df:
          dates  values
0  2021-01-31     40.0
1  2021-02-28     45.0
2  2021-03-31     56.0
3  2021-04-30      NaN
4  2022-05-31      NaN
5  2022-06-30    140.0
6  2022-07-31     95.0
7  2022-08-31     40.0
8  2023-09-30     55.0
9  2023-10-31      NaN
10 2023-11-15     65.0

unique_years:
{'2022', '2023', '2021'}

unique_arr:
[['2022']
 ['2023']
 ['2021']]
```

## 切换日期格式

清单 7.39 展示了 `standard_formats.csv` 的内容，清单 7.40 展示了 `switching_date_formats.sh` 的内容，该脚本演示了如何显示日期范围内的缺失日期。

### 清单 7.39：standard_dates.csv

```
2021-01-31
2021-02-28
2022-04-30
2022-05-31
2023-10-31
2023-11-15
```

### 清单 7.40：switching_date_formats.sh

```
file="standard_dates.csv"

echo "first output:"
cat $file | awk -F"-" '{ print $3 $2 $1 }'
echo

echo "second output:"
cat $file | awk -F"-" '{ print $3,$2,$1 }'
echo

echo "third output:"
cat $file | awk -F"-" '{ print $3 "-" $2 "-" $1 }'
```

清单 7.40 首先将变量 `file` 初始化为 `standard_dates.csv`，其内容如清单 7.39 所示。清单 7.40 的剩余部分由三个简短的代码块组成，每个代码块包含一个 `awk` 命令，该命令指定连字符（`-`）作为日期的分隔符。`$1`、`$2` 和 `$3` 的值是每行输入中由连字符分隔的三个值。例如，对于第一行输入 `2021-01-31`，`$1`、`$2` 和 `$3` 分别等于 2021、01 和 31。

第一个 `awk` 命令按 `$3`、`$2` 和 `$1` 的顺序显示日期字段。第二个 `awk` 命令也按 `$3`、`$2` 和 `$1` 的顺序显示日期字段，并带有逗号分隔符。第三个 `awk` 命令也按 `$3`、`$2` 和 `$1` 的顺序显示日期字段，并带有连字符（`-`）分隔符。请注意，如果你想按月、日、年的顺序显示日期字段，请使用以下语句：`print $2,$3,$1`。启动清单 7.40 中的代码，你将看到以下输出：

```
first output:
31012021
28022021
30042022
31052022
```

## 处理不平衡数据集

*不平衡数据集*是指数据集中至少有一个类别的数据量显著多于另一个类别。例如，如果类别A占数据的99%，类别B占1%，你会选择哪种分类算法？不幸的是，分类算法在处理此类不平衡数据集时效果不佳。

然而，你可以使用多种技术来减少数据集的不平衡。无论你决定使用哪种技术，请记住以下细节：*重采样技术仅应用于训练数据*（而非验证数据或测试数据）。

此外，如果你对训练集执行k折交叉验证，那么在训练步骤中，每次折叠都会执行过采样。为避免数据泄露，请确保*不要*在k折交叉验证之前执行过采样。

## 数据采样技术

数据采样技术可以减少不平衡数据集中的不平衡性，一些知名技术如下：

- 随机重采样：重新平衡类别分布
- 随机欠采样：从多数类中删除样本
- 随机过采样：复制少数类中的数据
- SMOTE（合成少数类过采样技术）

*随机重采样*通过重新采样数据空间来重新平衡类别分布，以减少多数类和少数类之间行数的差异。*随机欠采样*技术从数据集中移除属于多数类的样本，涉及以下步骤：

- 从多数类中随机移除样本
- 可以有放回或无放回地执行
- 缓解数据集中的不平衡
- 可能增加分类器的方差
- 可能丢弃有用或重要的样本

然而，随机欠采样在处理极度不平衡的数据集（例如99%和1%的两类划分）时效果不佳。此外，欠采样可能导致丢失对模型有用的信息。

*随机过采样*从少数类生成新样本：该技术复制少数类中的样本。

另一个值得考虑的选项是`scikit-learn-contrib`项目中的Python包`imbalanced-learn`。该项目为显示类别不平衡的数据集提供了各种重采样技术。更多详情请访问：
https://github.com/scikit-learn-contrib/imbalanced-learn

另一种知名技术称为SMOTE，它涉及数据增强（即合成新的数据样本）。SMOTE最初是通过kNN算法开发的（也有其他选项），它可以成为处理不平衡类别的有效技术。SMOTE将在后续章节中更详细地讨论。

## 移除噪声数据

有几种技术试图移除所谓的噪声数据，以减少剩余数据分类中的模糊性。以下列出了一些技术：

- 近邻缺失（Near Miss）
- 压缩最近邻（CNN）
- Tomek链接
- ENN（编辑最近邻）
- OSS（单侧选择）
- 邻域清洗规则（NCR）

CNN的一个潜在缺点是其随机选择样本点。Tomek链接是一种欠采样技术，它通过两种方式改进了CNN。一种改进涉及找到成对的数据点(x,y)，它们是跨类最近邻，也就是说，x和y属于不同的类别，并且x和y之间的欧几里得距离最小。找到所有这样的对后，移除属于多数类的值。然而，Tomek链接的效果确实有所不同，它通常与其他欠采样技术（包括CNN）结合使用。

ENN（编辑最近邻）移除多数类中被错误分类为属于少数类的数据点。ENN使用“配对”技术在多数类中找到一个匹配的最近邻，该最近邻与位于类别边界上的“噪声”或模糊点配对，然后移除多数类中的该点。

以下ENN代码片段展示了如何从`imblearn`导入相应的类：

226 • Bash for Data Scientists

```python
from imblearn.under_sampling import EditedNearestNeighbours
# details omitted
undersampled = EditedNearestNeighbours(n_neighbors=5)
```

`n_neighbors`的默认值为3，而前面的代码片段中指定的值为5。

## 代价敏感学习

本节讨论混淆矩阵，本书未涵盖此内容。如果你不熟悉此矩阵，请通过互联网搜索描述混淆矩阵细节的文章。

*代价敏感学习*是指为数据点的错误分类分配不同的代价，这通常与不平衡数据集相关。例如，对于涉及欺诈检测、医疗诊断（如癌症）等的数据集，II类错误（假阴性）的后果比I类错误（假阳性）严重得多。

具体来说，代价敏感学习中的*代价*是指分配给错误预测的惩罚。因此，目标是在训练步骤中最小化给定模型的总体代价。

另一个重要概念是二元分类任务的*混淆矩阵*，它有四种可能性：

- 真阳性
- 假阳性
- 真阴性
- 假阴性

这里显示了一个混淆矩阵的示例，随后是对混淆矩阵中值的解释：

```
[[60  4]
 [16 20]]
```

前面2x2矩阵中的四个值代表以下数量：

```
真阳性：  60
假阳性：  4
真阴性：  20
假阴性： 16
```

因此，主对角线由正确预测组成，而“非对角线”由错误预测组成。代价敏感学习涉及根据混淆矩阵中的值定义代价矩阵。这里显示了一个代价矩阵的示例：

```
[[0  5]
 [50 0]]
```

*值50远大于值5，因为50是与假阴性相关的代价，而5与假阳性相关，正确预测的代价为零。*

在此示例中，我们希望最小化的相关代价函数如下所示：
代价 = 50*FN + 5*FP

有关混淆矩阵及相关指标（准确率、精确率、召回率、敏感度和F1分数）的更多信息，可通过在线搜索获取。

## 检测不平衡数据

此步骤涉及计算与每个类别相关的行数。首先，将数据集读入Pandas数据框（我们称之为`df`），然后调用以下代码片段：
`df['your-target-column'].value_counts()`

前面代码片段的输出示例如下：

```
1       21000
0        6000
```

如输出所示，类别1是类别0的3倍多，因此数据集中的此列是不平衡的。

基于Python的开源库`Scikit-Learn`包含大量机器学习算法，其中一些支持`class_weight`参数，如下所列：

- LogisticRegression
- Perceptron
- RandomForest
- SVM

在训练所选模型之前，将`class_weight`参数的值设置为`balanced`。顺便说一句，使用`class_weight`参数的默认值训练所选模型也可能是值得的。

## 重新平衡数据集

让我们回到类别A占数据99%、类别B占1%的数据集示例。你会选择哪种分类算法？以下列表包含几种处理不平衡数据集的知名技术（无特定顺序）：

- 随机重采样（重新平衡类别分布）
- 随机过采样（复制少数类中的数据）
- 随机欠采样（从多数类中删除样本）
- 算法选择
- 不平衡数据的交叉验证
- 生成合成数据（例如：SMOTE）
- 性能指标选择

前面列表中的几种技术将在以下小节中讨论。

## 在数据划分中指定分层

这一步也很直接，因为 Scikit-Learn 支持一个 `stratify` 参数，该参数确保数据被划分时，训练数据和测试数据包含相同比例的类别值。例如，如果一个数据集在某一列中分别包含 60% 的 A 类和 40% 的 B 类，那么训练数据和测试数据中 A 类和 B 类的比例也将相同。

以下代码块演示了如何划分数据集（其中 X 和 y 已初始化），以实现数据分层：

```python
from scikit-learn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X,
                                                    y,
                                                    test_size=0.25,
                                                    random_state=42,
                                                    stratify=y)
```

## 什么是 SMOTE？

SMOTE（合成少数类过采样技术）是一种为数据集合成新样本的技术。该技术基于线性插值：
第一步：在特征空间中选择相近的样本。
第二步：在特征空间中在这些样本之间画一条线。
第三步：沿着该线在某个点上绘制一个新样本。
关于 SMOTE 算法的更详细解释如下：

- 从少数类中随机选择一个样本 "a"。
- 为该样本找到 k 个最近邻。
- 从最近邻中随机选择一个邻居 "b"。
- 创建一条连接 "a" 和 "b" 的线 L。
- 在线 L 上随机选择一个或多个点 "c"。

如果需要，你可以对其他 (k-1) 个最近邻重复此过程，以便将合成值更均匀地分布在最近邻中。
SMOTE 的一个缺点是，创建新数据点时没有考虑多数类，如果少数类和多数类之间存在重叠，这可能会导致一些模糊性。然而，SMOTE 的变体在生成合成样本时更具选择性，这是下一节的主题。

## 数据整理

数据整理对不同的人意味着不同的事情，除非人们在谈论数据整理时澄清他们的意思，否则可能会引起一些混淆。*数据整理*涉及多个步骤，可能包括转换一个或多个文件。以下是数据整理的一些解释：

- 它是一系列步骤的一部分。
- 数据整理转换数据集。
- 它本质上与数据清洗相同。

本书采用第一和第二点的方法，但不采用第三点。请导航到以下链接，其中将数据整理列为六步流程的一部分：
https://en.wikipedia.org/wiki/Data_wrangling

除了前面网页中概述的步骤外，数据整理还可能涉及以下任务：

- 将数据集从一种格式转换为另一种格式（转换）
- 从现有数据集的列子集中创建新数据集（提取）

如你所见，前面的步骤区分了将数据转换为不同格式与从多个数据集中提取数据以创建新数据集。如果仅执行第一步，即没有提取步骤，则转换过程可以被视为数据清洗任务。

另外一点说明：本章中对数据整理的解释是方便的，但它并非普遍接受的标准定义。因此，如果你找到更适合你需求的解释，你可以自由采用自己对数据整理（相对于数据清洗）的解释。你可能想阅读更多关于数据整理的内容：
https://pub.towardsai.net/tutorial-on-data-wrangling-college-towns-dataset-a0e8f8dfb6ae

## 数据转换：这是什么意思？

通常，数据清洗涉及单个数据源（不一定是 CSV 格式），对数据源的内容进行某种类型的修改（例如，填充缺失值、更改日期格式等），而不创建第二个数据源。

例如，假设数据源是一个名为 `employees` 的 MySQL 表，其中包含员工相关信息。在对 `employees` 表执行数据清洗任务后，结果仍将命名为 `employees` 表。在数据库术语中，数据清洗在某种程度上类似于执行涉及对单个表进行 SELECT 的 SQL 语句。

但是，如果两个 CSV 文件包含不同的日期格式，并且你需要创建一个基于日期列的单个 CSV 文件，那么将涉及某种类型的转换过程，可能是以下之一：

- 将第一种日期格式转换为第二种日期格式。
- 将第二种日期格式转换为第一种日期格式。
- 将两种日期格式都转换为第三种日期格式。

在金融数据的情况下，你可能还会遇到不同的货币，这涉及一对货币之间的汇率。由于货币汇率波动，你需要决定用于数据的汇率，可以是

- CSV 文件生成时的汇率
- 当前的货币汇率
- 其他某种机制

此外，你可能还需要将 CSV 文件转换为 XML 文档，后者可能需要符合 XML Schema，并且可能还需要符合 XBRL，这是商业报告的要求：
https://en.wikipedia.org/wiki/XBRL

如前所述，数据转换可能涉及两个或更多数据源，以创建另一个数据源，其属性采用所需的格式。以下是仅涉及两个数据源 A 和 B 的四种数据转换场景，其中来自 A 和 B 的数据被组合以创建数据源 C，其中 A、B 和 C 可以具有不同的文件格式：

- A 中的所有属性和 B 中的所有属性
- A 中的所有属性和 B 中的部分属性
- A 中的部分属性和 B 中的所有属性
- A 中的部分属性和 B 中的部分属性

在数据库术语中，数据转换在某种程度上类似于执行涉及对两个或更多数据库表进行 SELECT 语句并带有 JOIN 子句的 SQL 语句。此类 SQL 语句通常涉及每个数据库表的列子集，这对应于选择数据源中的特征子集。

还有一种涉及连接两个或更多数据源的场景。如果所有数据源具有相同的属性，那么它们的连接很简单，但你可能需要检查重复值。例如，如果你想将多个 CSV 文件加载到不允许重复的数据库表中，那么一种解决方案涉及从命令行连接 CSV 文件，然后排除重复的行。

## 一个包含 1,000,000 行的数据集

本节中的代码示例向你展示如何使用 Pandas 对包含 1,000,000 行的数据集执行各种比较。清单 7.41 显示了 numeric_comparisons.sh 的内容，向你展示如何处理包含 1,000,000 行的数据集。

**数据集详情**
清单 7.41 显示了 read_1000000.py 的内容，向你展示如何显示包含 1,000,000 行的数据集的详细信息。

**清单 7.41：read_1000000.py**

```python
import pandas as pd

filename="1000000_HRA_Records.csv"
df = pd.read_csv(filename)

print("df.describe():")
print(df.describe())
print()

print("df.info():")
print(df.info())
print()
```

清单 7.41 将包含一百万条记录的 CSV 文件内容读入 Pandas 数据框 df；随后是一个显示 CSV 文件一些统计信息的代码块，接着是第二个描述 CSV 文件内容的代码块。运行清单 7.41 中的代码，你将看到以下输出：

```
df.describe():
           Age  ...  YearsWithCurrManager
count  1000000.000000  ...          1000000.000000
mean        38.976191  ...                5.878886
std         12.403615  ...                6.016144
min         18.000000  ...                1.000000
25%         28.000000  ...                2.000000
50%         39.000000  ...                4.000000
75%         50.000000  ...                8.000000
max         60.000000  ...               40.000000

[8 rows x 26 columns]
```

```
df.info():
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1000000 entries, 0 to 999999
Data columns (total 35 columns):
 #   Column                    Non-Null Count  Dtype 
---  ------                    --------------  ----- 
 0   Age                       1000000 non-null  int64 
 1   Attrition                 1000000 non-null  object
 2   BusinessTravel            1000000 non-null  object
 3   DailyRate                 1000000 non-null  int64 
 4   Department                1000000 non-null  object
 5   DistanceFromHome          1000000 non-null  int64 
 6   Education                 1000000 non-null  int64 
 7   EducationField            1000000 non-null  object
 8   EmployeeCount             1000000 non-null  int64 
 9   EmployeeNumber            1000000 non-null  int64 
 10  EnvironmentSatisfaction   1000000 non-null  int64 
 11  Gender                    1000000 non-null  object
 12  HourlyRate                1000000 non-null  int64 
 13  JobInvolvement            1000000 non-null  int64 
 14  JobLevel                  1000000 non-null  int64 
 15  JobRole                   1000000 non-null  object
```

## 数值比较

本节中的代码片段展示了如何检查特定数字（例如 58）以及每行第一个字段中出现一个、两个或三个相邻数字的情况。清单 7.42 显示了 `numeric_comparisons.sh` 的内容，向你展示如何处理包含 1,000,000 行的数据集。

### 清单 7.42: numeric_comparisons.py

```python
import pandas as pd

filename="1000000_HRA_Records.csv"
filename="1000000_HRA_Records_short.csv"

df = pd.read_csv(filename)
age_filter = df['Age'] > 50
age = df[age_filter]
print('1') => Age Count:      ', age['Age'].sum())

Support = df['Department'] == "Support"
print('2') => Support count:  ', Support.sum())

AgeSupport = (df['Age'] > 58) & (df['Department'] == "Support")
print("3) => Age and Support:", AgeSupport.sum())
```

清单 7.42 将变量 `filename` 初始化为仅包含 1,000 行的文件，因为该文件的处理时间远短于包含一百万行的数据集的处理时间。不过，你可以随意使用完整的 CSV 文件来运行此代码示例。

接下来，初始化 Pandas 数据框 `df`，随后是一个代码块，该代码块根据 `Age` 值大于 50 的行来过滤 `df` 中的行。统计此类行的数量，然后显示该数字。

下一块代码将变量 `Support` 初始化为 `df` 中 `Department` 值等于 "Support" 的行集，然后打印变量 `Support` 中的行数。最后一块代码将变量 `AgeSupport` 初始化为 `df` 中 `Age` 特征大于 58 且 `Department` 特征等于 "Support" 的行，然后打印变量 `AgeSupport` 中的行数。运行清单 7.42 中的代码，你将看到以下输出：

```
1) => Age Count:        12534
2) => Support count:    153
3) => Age and Support:  7
```

## 统计相邻数字

清单 7.43 中的代码示例向你展示如何检查特定数字（例如 58）以及每行第一个字段中出现一个、两个或三个相邻数字的情况。

### 清单 7.43: adjacent_digits.py

```python
import pandas as pd

#filename="1000000_HRA_Records.csv"
filename="1000000_HRA_Records_short.csv"

df = pd.read_csv(filename)
age_filter = df['Age'] == 58

df_age = df[age_filter]
df_age_count = df_age['Age'].count()
print("1) => df_age_count = ", df_age_count)
print()

df['DailyRate'] = df['DailyRate'].astype(str)
three_digits = df['DailyRate'].str.extract(pat = '(\d{3})')
print("Three digits:",three_digits)
print()

df['DailyRate'] = df['DailyRate'].astype(str)
four_digits = df['DailyRate'].str.extract(pat = '(\d{4})')
print("Four digits: ",four_digits)
print()
```

清单 7.43 首先将变量 filename 初始化为一个 CSV 文件，该文件是与本 Python 文件位于同一目录下的包含 1,000,000 条记录的 CSV 文件的“短”版本。

清单 7.43 的下一部分将变量 `df` 初始化为 CSV 文件的内容，然后将变量 `age_filter` 初始化为“过滤”`Age` 值等于 58 的记录，从数据框 `df` 中提取该数据集，然后打印结果。

清单 7.43 的下一部分将 `DailyRate` 特征转换为字符串类型，然后将变量 `three_digits` 初始化为 `DailyRate` 特征中包含三个连续数字的数据集，之后打印结果。清单 7.43 的最后一部分包含一个代码块，该代码块在 `DailyRate` 特征中搜索四个连续数字，然后打印结果。运行清单 7.43 中的代码，你将看到以下输出：

```
1) => df_age_count =  22
```

```
Three digits:
         0
0      200
1      720
2      140
3      131
4      711
..     ...
995    395
996    116
997    322
998    129
999    119

[1000 rows x 1 columns]
```

```
Four digits:
         0
0      NaN
1      NaN
2     1406
3     1316
4      NaN
..     ...
995    NaN
996    1162
997    NaN
998    1292
999    1190

[1000 rows x 1 columns]
```

请注意，前面的输出包含不匹配四个连续数字序列的行，因此输出为 NaN。

### 清单 7.44: average_rate.py

```python
import pandas as pd

filename="1000000_HRA_Records.csv"
filename="1000000_HRA_Records_short.csv"

df = pd.read_csv(filename)

age_filter     = df['Age'] > 40
support_filter = df['Department'] == 'Support'

print("1) => Values for 'Support':")
df_support = df[support_filter]
total_rate = df_support['DailyRate'].sum()
row_count  = df_support['DailyRate'].count()
average_rate = total_rate/row_count
print("total_rate:", total_rate)
print("average:    ", average_rate)
print()

print("2) => Values for 'Age':")
df_age = df[age_filter]
total_rate = df_age['DailyRate'].sum()
row_count  = df_age['DailyRate'].count()
average_rate = total_rate/row_count
print("total_rate:", total_rate)
print("average:    ", average_rate)
print()

print("3) => Values for 'Age' and 'Support':")
df_age_support = df[age_filter & support_filter]
total_rate = df_age_support['DailyRate'].sum()
row_count  = df_age_support['DailyRate'].count()
average_rate = total_rate/row_count
print("total_rate:", total_rate)
print("average:    ", average_rate)
```

清单 7.44 包含的代码逻辑与清单 7.43 中的代码非常相似。此外，清单 7.44 包含最后一个代码块，该代码块计算所有 DailyRate 值的总和，统计此类行的数量，并执行除法运算以计算平均 DailyRate 值。运行清单 7.44 中的代码，你将看到以下输出：

```
1) => Values for 'Support':
total_rate: 118610
average:    775.2287581699346

2) => Values for 'Age':
total_rate: 374756
average:    805.9268817204301

3) => Values for 'Age' and 'Support':
total_rate: 56175
average:    838.4328358208955
```

## 将 CSV 数据保存为 XML、JSON 和 HTML 文件

清单 7.45 向你展示如何将 CSV 文件的内容读入 Pandas 数据框，然后将数据框保存为 JSON、HTML 和 XML 文件。

### 清单 7.45: adjacent_digits.py

```python
import pandas as pd

csvfile="short.csv"
xmlfile="short.xml"
jsonfile="short.json"
htmlfile="short.html"

df = pd.read_csv(csvfile)

df.to_html(htmlfile)
df.to_json(jsonfile)

#requires Pandas v1.3 (or higher):
df.to_xml(xmlfile)

# code samples for saving data frames to XML if you do not have v1.3:
# https://stackoverflow.com/questions/18574108/how-do-convert-a-pandas-dataframe-to-xml
```

清单 7.45 将四个变量分别初始化为 CSV 文件、XML 文件、JSON 文件和 HTML 文件的名称。接下来，变量 df 初始化为 CSV 文件的内容，之后其内容被保存为 HTML 文件和 JSON 文件。

变量 df 的内容也被保存为 XML 文件：请注意注释，它指出执行此代码片段需要 Pandas v1.3 或更高版本。运行清单 7.45 中的代码，你将在与清单 7.45 相同的目录中看到以下文件。新创建的文件以粗体显示：

- **short.xml**
- **short.json**
- **short.html**
- short.csv

## 总结

本章以几个使用 Pandas 读取 CSV 文件的 Pandas 代码示例开始。然后我们分析了包含单列的 CSV 文件中的缺失数据，接着是两列 CSV 文件。此外，你还看到了如何处理多列 CSV 文件，例如自定义的 bmi.csv 文件和泰坦尼克号 titanic.csv CSV 文件。

接下来，你学习了缺失数据和插补、如何统计缺失数据值、删除冗余列以及通过 Bash 脚本删除重复行。此外，你还学习了数据一致性，这涉及验证列中的数据值是否具有相同的度量单位（即所有值以米为单位，或所有值以厘米为单位，等等）。

此外，你还了解了当用户提供的数据（例如文本字段的输入）允许不一致的值时可能出现的数据不一致问题，例如 Y、ys 和 Yes 作为单个值 YES 的变体。你还看到值 0 可以是合法值，尽管在许多情况下值 0 是无效的。

接下来，你看到了一个 Bash 脚本，用于处理每行包含可变数量字段的数据集，并将其替换为每行具有固定列数的数据集。此外，你还看到了如何使用 Bash 脚本处理包含跨多行记录的 CSV 文件。

此外，你还学习了数据规范化，这是缩放数据集中数值列的过程，使其具有共同的尺度。然后，你看到了如何使用独热编码将分类数据映射到数值，以及如何使用 Pandas map() 函数。接下来，你学习了如何处理数据集中的货币，以及对日期字段执行各种任务，例如查找缺失日期、查找重复日期以及更改日期格式。

你学习了不平衡数据集和采样技术，并简要介绍了用于生成合成数据的 SMOTE。最后，你学习了如何使用 Pandas 处理包含 1,000,000 行的数据集。

## 第8章

## NOSQL、SQLITE与PYTHON

本章介绍非关系型数据库，其功能集非常适合某些类型的应用程序。具体来说，你将了解NoSQL以及流行的NoSQL数据库MongoDB。然后，你将看到SQLite和SQLAlchemy的一些特性，以及如何通过Python脚本访问它们。之后是访问MySQL的Python代码。

第一部分（大约占本章一半篇幅）介绍NoSQL，以及用于管理MongoDB集合中数据的Python代码示例。在某种程度上，本节向你展示如何在MongoDB中执行与SQL命令对应的操作。你将学习如何在MongoDB中创建数据库、如何创建集合，以及如何用文档填充集合。

第二部分向你展示用于从NoSQL集合查询数据以及从集合中删除文档的NoSQL命令。你还将了解Compass（一个用于MongoDB的GUI工具）和PyMongo（一个用于处理MongoDB的Python发行版）。

第三部分回到MySQL，你将看到如何将MySQL数据读入Pandas数据框，然后将数据框保存为Excel电子表格。虽然我们不会讨论Pandas及其丰富功能的细节，但相关的Pandas代码非常简单。如果需要，你也可以找到许多讨论Pandas各种功能的在线教程。

第四部分简要介绍了SQLite，这是一个可在移动设备（如Android和iOS）上使用的数据库。你可能从它的名字就能推断出，SQLite支持SQL的一个子集。你可以在SQLite中以各种方式（例如SQLiteStudio）调用SQL命令，本节将对此进行讨论。

最后一部分概述了SQLite，这是一个用于管理数据库的命令行工具，可在移动设备上使用。本节还介绍了相关工具，例如SQLiteStudio（一个用于SQLite的IDE）、DB Browser和SQLiteDict。

## 非关系型数据库系统

有几种类型的非关系型数据存储，其中一些列举如下：

- 键值存储
- 文档存储
- 宽列存储
- 图数据库

以下段落对上述列表中的数据存储进行了高层次的描述。请注意，NoSQL的详细信息将推迟到本章后面的章节中介绍。

*键值存储*类似于Python字典或Java中的哈希表（哈希映射）。从抽象概念上讲，*键*可以解锁一扇门，让你访问门另一侧的内容。对于键值存储中的键值对，*值*就是内容。值可以是任何东西，包括标量、数据结构或类的具体实例。尽管键值存储提供的功能有限，但它们确实提供了高性能，并且作为内存缓存非常方便。

*文档存储*侧重于管理文档的存储，这可能涉及XML、JSON或二进制格式。你也可以将文档存储视为键值存储的泛化，其中这些对中的值是文档。通常，文档存储还提供API来执行各种操作，例如保存、删除、更新和查找文档。

*宽列存储*提供基于列的名称/值对存储，其中包括文档。请记住，单个列可以由*多个*列组成，有点类似于表。行键提供对单个列的访问，具有相同行键的列属于存储中的同一行。宽列存储的示例包括Bigtable（Google）和Cassandra（Facebook）。

*图数据库*非常适合更复杂的数据模型，例如社交网络中存在的模型。图数据库中的每个节点是一条记录，两个节点之间的每条边是这两个节点之间的关系。图数据库经过优化，可以表示具有许多外键或许多对多关系的复杂关系。毫不奇怪，其结构的复杂性使得以直接方式访问其内容相应地更加困难。

## 非关系型数据库的优势

NoSQL数据库旨在提供对可能存储在多个位置（节点）的数据的快速访问。重要的考虑因素包括

- 良好的可扩展性
- 支持结构化和非结构化数据
- 更简单的模式更新
- 无共享架构

由于前面列表中的最后一点，分布式数据库（DDB）是一个松散耦合的系统，其中每个节点在自己的物理资源上运行。

在某些情况下，DDB将提供强大的查询能力，而其他DDB则侧重于键值数据表示。同构DDB涉及具有相同底层DBMS的多个数据库，而异构DDB涉及具有*不同*底层DBMS的多个数据库。

虽然分布式数据库提供了多种优势，但它们也可能比集中式DBMS更复杂。

## 什么是NOSQL？

让我们先澄清一下：在早期，NoSQL通常意味着“非SQL”。最近，NoSQL已演变为“不仅仅是SQL”。此外，像Oracle这样的关系型数据库管理系统（RDBMS）已经调整了它们的数据库，以支持非结构化数据以及半结构化数据。尽管如此，RDBMS主要处理结构化数据，而NoSQL数据库是为结构化程度较低的数据类型设计的（稍后会详细介绍）。事实上，一些RDBMS，如Oracle，已经在Oracle数据库中添加了对NoSQL的支持。

NoSQL包括上一节讨论的数据存储和图数据库。回想一下，RDBMS包括数据库表的规范化，而NoSQL数据是非规范化的，并且JOIN操作通常在应用程序代码中执行。NoSQL数据库使你能够存储和检索可变长度的文档（通常基于JSON），并且你可以在不定义模式甚至表结构的情况下执行此操作。通常，NoSQL数据库不支持ACID（它们倾向于最终一致性），因此它们往往具有高速事务。

如你所知，SQL以带有标签行和列的表格形式存储数据。相比之下，NoSQL数据库具有“集合”的概念，类似于RDBMS表。一个集合可以包含多个文档，其中文档类似于RDBMS表中的一行。

集合不需要符合模式，这意味着一个集合可以包含不相关的文档。尽管你可能会用逻辑相关的文档填充每个集合，但在做此决定时你有很大的灵活性。

此外，向集合中的一个或多个文档添加新字段非常容易，无需更新正式模式。当然，如果集合中的文档具有高度相似（或相同）的结构，那么插入、更新、选择或删除此类文档会更容易。

## 什么是NewSQL？

*NewSQL*是指提供NoSQL数据库的可扩展性和关系型数据库的事务支持的数据库。此类数据库可以提供去中心化的SQL支持，并且通常会提供对动态JSON的支持。NewSQL数据库的几个例子包括Snowflake、CockroachDB和Spark SQL。有关NewSQL和更多数据库的详细信息可在线获取：

https://en.wikipedia.org/wiki/NewSQL

## RDBMS与NOSQL：使用哪一个？

尽管RDBMS和NoSQL数据库可以支持相同类型的数据（而且类型很多），但它们有不同的优势：RDBMS适合结构化数据，而NoSQL数据库在支持非结构化数据方面表现出色。NoSQL和键值存储的一个重要优势是它们无限的水平可扩展性，而RDBMS则进行垂直扩展。

正如你在前面章节中学到的，RDBMS非常适合可以以表格形式存储的数据。此外，表的结构（即它们的属性及其类型）必须预先定义。此外，数据通过SQL查询访问，其中许多查询在第2章和第4章中讨论过。

“合适数据”的一些简单示例包括客户和采购订单的详细信息（一对多关系），以及采购订单和行项目（也是一对多关系）。

另一个例子涉及`students`和`classes`，它们的多对多关系被一个“连接”表取代，该表的键是1）`students`表主键的属性和2）`classes`表主键的并集。因此，`students`表和`classes`表都与连接表具有一对多关系。

## 适合NOSQL的数据类型

NoSQL数据库非常适合文档、图像、音频和视频，所有这些都具有可变长度（和不同格式），并且可以作为单个实体存储，而无需遵循你将在第6章中看到的规范化过程。虽然RDBMS当然可以管理这些类型的实体，但写入和读取操作可能需要从多个表访问实体的不同部分。回想一下，规范化要求在从多个表检索数据的SQL子句中使用`JOIN`关键字，这反过来可能对性能产生不利影响。

此外，NoSQL的文档模型允许字段在文档之间有所不同，所有这些文档都可以属于同一个集合。此外，较新版本的MongoDB提供ACID兼容性，并结合事务支持，此功能可以使MongoDB具有RDBMS的外观和感觉。

> 重要的是（尽可能）选择最适合你应用程序需求的系统。

## 选择数据库的一些指南

在以下条件下，MongoDB可能是比RDBMS更好的选择：

- 你需要高数据可用性以及快速、自动和即时的数据恢复
- 你处理不稳定的模式
- 你的服务主要是基于云的，MongoDB自带的原生横向扩展架构将适合你的业务
- 架构提供分片，这与云计算提供的水平扩展一致。

在以下条件下，MySQL可能是更好的选择：

- 你正在创业，数据库不会扩展
- 模式是固定的，其数据结构不会随时间变化
- 你希望在低预算下获得高性能
- 你需要高事务率
- 数据安全是首要任务

当然，前面列出的要点仅提供指导原则，而非明确的标准清单。在做出决策之前，请确保根据优先级需求列表对两种类型的数据库进行彻底评估。

## NoSQL 数据库

以下列表包含几个可免费使用的 NoSQL 数据库：

- CockroachDB
- FaunaDB
- HarperDB
- RethinkDB

在决定采用上述数据库之一之前，请将您的需求列表与每个数据库进行比较（您可能会决定采用 MySQL）。如果其中两个是可行的候选方案，请查找包含详细比较的博客文章。如果您决定使用基于这两个数据库之一的应用程序，请注意，性能相关问题通常在数据量大和/或并发事务多时出现。

现在您已经了解了关系型数据库管理系统（RDBMS）和 NoSQL 数据库之间的一些差异，让我们更深入地了解 MongoDB，这是下一节的主题。

## 什么是 MongoDB？

MongoDB 是一个流行的 NoSQL 数据库，支持对数据进行 NoSQL 操作。RDBMS 允许您创建数据库和表，然后将数据插入这些表中。相比之下，MongoDB 支持创建数据库和集合，之后您可以将文档插入集合中（稍后将详细讨论）。

## MongoDB 的特性

除了支持多种标准查询类型外，MongoDB 还提供以下特性：

- 分片
- 负载均衡
- 可扩展性
- 模式可选
- 支持索引

## 安装 MongoDB

您可以在机器上安装两个版本的 MongoDB。MongoDB 社区版可从以下网站下载：
https://docs.mongodb.com/manual/installation/#mongodb-community-edition-installation-tutorials

请注意，在 MacOS 上，您可以使用 `brew` 安装 MongoDB。MongoDB 企业版也可下载：
https://docs.mongodb.com/manual/administration/install-enterprise/

此外，您可以将 MongoDB 与 Docker 一起使用（在线搜索教程和说明）。

## 启动 MongoDB

使用不带参数的命令 `mongo`，这将启动一个命令 shell 并连接到 URL `mongodb://127.0.0.1:27017`。

上述 URL 是默认的本地服务器，您通过端口 27017 连接到本地主机。输入以下命令以查找 `mongo` 可执行文件的位置：

```
$ which mongo
/usr/local/bin/mongo
```

现在从命令 shell 输入 `mongo` 以进入 `mongo` shell：

```
$ mongo
```

如果一切设置正确，您将看到以下内容（或类似内容）：

```
MongoDB shell version v4.4.3
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("2c254ca6-adf4-466f-8a87-a182d801ee0e") }
MongoDB server version: 4.4.3
// other details omitted for brevity
>
```

`mongo` shell 连接到 `test` 数据库，您可以通过在 MongoDB 命令 shell 中输入以下命令来验证：

```
> db
Test
```

使用此命令显示现有的 MongoDB 数据库：

```
> show databases
admin   0.000GB
config  0.000GB
local   0.000GB
```

您也可以在前面的命令中将 `databases` 替换为 `dbs`。请注意，`admin` 和 `local` 是每个 MongoDB 集群都包含的数据库。

## 有用的 Mongo API

使用 MongoDB，您可以创建一个或多个数据库，每个数据库可以包含一个或多个集合，每个集合可以包含一个或多个基于 JSON 的文档。

MongoDB 支持 CRUD 操作（见下文），包括 `find()`、`insert()`、`update()` 和 `delete()`，这些关键字可以后缀为 “One” 或 “Many”（例如 `findOne()` 和 `findMany()`）。

您可以使用以下 API 在 Mongo 数据库中查找数据：

- `db.collection.find()` 列出集合中的所有文档。
- `db.collection.findOne()` 仅列出集合中的第一个文档。

使用这些 MongoDB API 插入数据：

- `db.collection.insert()` 在集合中创建一个新文档。
- `db.collection.insertOne()` 在集合中插入一个新文档。
- `db.collection.insertMany()` 在集合中插入多个新文档。

使用这些 MongoDB API 更新数据：

- `db.collection.update()` 修改集合中的一个文档。
- `db.collection.updateOne()` 修改集合中的单个文档。
- `db.collection.updateMany()` 修改集合中的多个文档。
- `db.collection.replaceOne()` 修改集合中的单个文档。

使用这些 MongoDB API 删除数据：

- `db.collection.remove()`：删除单个文档或所有匹配指定过滤器的文档。
- `db.collection.deleteOne()`：最多删除一个匹配指定过滤器的文档，即使多个文档可能匹配指定过滤器。
- `db.collection.deleteMany()`：删除所有匹配指定过滤器的文档。

## Mongo 查询中的元字符

MongoDB 支持两个元字符和一个小写开关，当您想要查找文本字符串的子字符串时可以使用：

- `$` 匹配行尾
- `^` 匹配行首
- `i` 表示“忽略大小写”

考虑以下名称列表，我们将与前面的要点一起使用：
Smith1
Smith2
Smith3
Smith4
Smith5

以下表达式不匹配列表中的任何内容（它以小写 s 开头，而不是大写 S）：
`/smith1/`

以下表达式匹配列表中的 Smith1，因为 i 开关：
`/smith1/i`

以下表达式匹配 Smith1 到 Smith5，因为 ^S 匹配任何以大写 S 开头的字符串：
`/^S/`

以下表达式匹配 `Smith5`，因为 `/^5/` 匹配任何以数字 5 结尾的字符串：
`/5$/`

## MongoDB 集合和文档

简单来说，将 *集合* 视为一个类似容器的实体，使您能够存储文档。此外，您可以将 *文档* 视为一组名称/值对，其中值可以是简单数据类型（例如数字或字符串）以及数组。因此，MongoDB 具有面向文档的数据模型，而不是面向表的数据模型。

MongoDB 的面向文档模型意味着文档可以整体管理，而不是将它们拆分成存储在不同表中的组件，这些表的关系必须定义，例如涉及外键的一对多关系。

相反，您创建一个集合，然后简单地将文档插入该集合。MongoDB 提供 API 来管理给定集合中的文档。MongoDB 执行数据库和集合的延迟创建，这意味着数据库和集合是在您插入第一个文档后创建的。

## MongoDB 中的文档格式

MongoDB 中的文档由字段和值对组成，具有以下结构：

```
{
    field1 → value1,
    field2 → value2,
    field3 → value3,
    ...
    fieldN → valueN
}
```

字段的值可以是任何 `JSON` 数据类型，包括其他文档、数组和文档数组。实际上，您将使用 `JSON` 格式指定文档。

## 创建 MongoDB 集合

与 RDBMS 不同，MongoDB 没有 `CREATE` 命令。相反，您需要调用 `use` 命令创建数据库，然后使用 `INSERT` 命令插入文档，之后数据库将被创建：

```
use temp
Insert a document in temp
```

具体来说，从命令行输入以下命令：

```
> use temp
switched to db temp
> db.temp.insertOne({"fname": "John", "lname": "Smith"})
```

```
json
{
    "acknowledged" : true,
    "insertedId" : ObjectId("603dad30876da25aabd36d5f")
}
```

您也可以插入多个文档，如下所示：

```
javascript
> doc1 = {"fname": "John", "lname": "Smith"}
{ "fname" : "John", "lname" : "Smith" }

> doc2 = {"fname": "Jane", "lname": "Jones"}
{ "fname" : "Jane", "lname" : "Jones" }

> doc3 = {"fname": "Dave", "lname": "Stone"}
{ "fname" : "Dave", "lname" : "Stone" }

> db.temp.insertMany([doc1,doc2,doc3])
{
    "acknowledged" : true,
    "insertedIds" : [
        ObjectId("603daee5876da25aabd36d60"),
        ObjectId("603daee5876da25aabd36d61"),
        ObjectId("603daee5876da25aabd36d62")
    ]
}
>
> db.temp.find()
{ "_id" : ObjectId("603dad30876da25aabd36d5f"), "fname" : "John", "lname" : "Smith" }
{ "_id" : ObjectId("603daee5876da25aabd36d60"), "fname" : "John", "lname" : "Smith" }
{ "_id" : ObjectId("603daee5876da25aabd36d61"), "fname" : "Jane", "lname" : "Jones" }
{ "_id" : ObjectId("603daee5876da25aabd36d62"), "fname" : "Dave", "lname" : "Stone" }
>
> db.temp.find({fname : "Jane"})
{ "_id" : ObjectId("603daee5876da25aabd36d61"), "fname" : "Jane", "lname" : "Jones" }
>
```

现在让我们创建一个名为 `cellphones` 的 MongoDB *集合*，其文档包含属性 `year`、`os`、`model`、`color` 和 `price`。与要求您定义数据库表属性的 RDBMS 不同，您只需在该集合中插入文档即可创建集合。以下是在 `cellphones` 中插入一行的示例集合，如果 `cellphones` 集合尚不存在，此操作将创建它：

```
> use cellphones
switched to cellphones
> db
cellphones
> db.cellphones.insert({"year":"2017","os":"android","model":"pixel2","color":"black","price":320})
```

以下文档包含 `cellphones` 集合中特定手机的数据：

```
{
  "_id" : ObjectId("600c626932e0e6419cee81a7"),
  "year" : "2017",
  "os"   : "android",
  "model" : "pixel2",
  "color" : "black",
  "price" : 320
}
```

如果你想删除 `cellphones` 集合，请调用以下命令：

```
> db.cellphones.drop()
```

## 使用 MongoDB 集合

本节包含一系列示例，说明如何使用各种 MongoDB API 来管理上一节中创建的 `cellphones` 集合中的数据。以下各节包含代码块，演示如何使用以下 API：

- find()
- insertOne()
- insertMany()
- aggregate()

## 查找所有安卓手机

NoSQL（和 MongoDB）提供 `find()` 函数来查询集合中的文档。以下查询在 `cellphones` 集合中查找安卓手机：

```
> db.cellphones.find( {os: "android"} ).limit(1).pretty(){
  "_id" : ObjectId("600c63cf32e0e6419cee81ab"),
  "year" : "2017",
  "os"   : "android",
  "model" : "pixel2",
  "color" : "black",
  "price" : 28000
}
```

除了 `find()` 函数外，前面的查询还包含两个额外的函数。首先，调用 `limit()` 函数来限制查询返回的行数。其次，调用 `pretty()` 函数以更美观的方式显示输出。
如果你决定在前面的查询中省略 `pretty()` 函数，输出将如下所示：

```
> db.cellphones.find( {os: "android"} ).limit(1){ "_id" : ObjectId("600c63cf32e0e6419cee81ab"), "year" : "2017", "os" : "android", "model" : "pixel2", "color" : "black", "price" : 320 }
```

## 查找 2018 年的所有安卓手机

NoSQL 和 MongoDB 允许你列出多个以逗号分隔的条件，以指定对指定条件的布尔 AND 逻辑，此处显示了一个示例：

```
> db.cellphones.find( {os: "android", year: "2018"} ).pretty(){
"_id" : ObjectId("600c63cf32e0e6419cee81af"),
"year" : "2018",
"os" : "android",
"model" : "pixel3",
"color" : "white",
"price" : 700
}
```

## 插入新项目（文档）

MongoDB 提供 `insertOne()` 函数，用于在集合中插入单个文档。插入（创建）新文档的示例如下：

```
> db.cellphones.insertOne(
... {year: "2017", os: "bmw", color: "silver",
... km: 28000, price: 39000}
... ){
"acknowledged" : true,
"insertedId" : ObjectId("600c6bc79445b834692e3b91")
}
```

## 更新现有项目（文档）

MongoDB 提供 `update()` 函数，用于更新集合中的现有文档。例如，以下查询指定了要更新的文档的条件，然后传递更新后的值以及 `set` 关键字：

```
> db.cellphones.update(
... { os: "bmw" },
... { $set: { os: "ios" }},
... { multi: true }
... )WriteResult({ "nMatched" : 5, "nUpserted" : 0, "nModified" : 5 })
```

我们需要使用 `multi` 参数来更新所有满足给定条件的文档。否则，将只更新一个文档。

## 计算每个品牌的平均价格

MongoDB 提供 `aggregate()` 函数，用于将文档分组到相似的组中。后续查询执行以下操作：

1.  通过选择 `$os` 作为 id，按品牌对文档进行分组
2.  指定聚合函数为 `$avg`
3.  指定要聚合的字段
4.  在集合中插入单个文档

以下是执行上述步骤的查询：

```
> db.cellphones.aggregate([
... { $group: { _id: "$make", avg_price: { $avg: "$price" }}}
... ]){ "_id" : "hyundai", "avg_price" : 36333.333333333336 }
{ "_id" : "ios", "avg_price" : 47400 }
{ "_id" : "android", "avg_price" : 35333.333333333336 }
```

如果你熟悉 Pandas，其语法类似于 `groupby` 函数。

## 计算 2019 年每个品牌的平均价格

这个任务很简单：从上一节的查询开始，只需添加另一个条件，指定 `year` 的值为 2019，如以下代码中粗体所示：

```
> db.cellphones.aggregate([
... { $match: { year: "2019" }},
... { $group: { _id: "$os", avg_price: { $avg: "$price" }}}
... ]){ "_id" : "ios", "avg_price" : 53000 }
{ "_id" : "android", "avg_price" : 42000 }
{ "_id" : "ios", "avg_price" : 41000 }
```

## 使用 mongoimport 导入数据

`mongoimport` 实用程序是一个命令行工具，允许你将 JSON、CSV 或 TSV 文件导入 MongoDB 数据库。例如，你可以使用以下命令将 CSV 文件 `data.csv` 导入 `mytools` 数据库：

```
mongoimport -db mytools -file /tmp/data.csv
```

## 什么是 FUGUE？

Fugue 是一个基于 Python 的库，允许你通过 FugueSQL 对 Pandas 数据帧调用类似 SQL 的查询。使用以下命令安装 Fugue（如果需要，请指定不同的版本）：

```
pip3.7 install fugue
```

清单 8.1 显示了 fugue1.py 的内容，该示例说明了如何填充 Pandas 数据帧，然后调用各种 SQL 命令从 Pandas 数据帧中检索数据子集。

### 清单 8.1：fugue1.py

```
import pandas as pd
from fugue_sql import fsql

df1 = pd.DataFrame({'fnames': ['john', 'dave', 'sara', 'eddy'],
                    'lnames': ['smith', 'stone', 'stein', 'bower'],
                    'ages': [30, 33, 34, 35],
                    'gender': ['m', 'm', 'f', 'm']})

print("=> data frame:")
print(df1)
print()

# 示例 #1：选择年龄大于 33 的用户：
query_1 = """
SELECT fnames, lnames, ages, gender FROM df1
WHERE ages > 33
PRINT
"""

# 显示提取的数据：
fsql(query_1).run()
```

清单 8.1 以导入语句开始，然后用一组数据值初始化 Pandas 数据帧 df1。清单 8.1 的下一部分构建了一个查询，用于检索所有年龄大于 33 的用户的数据值。启动清单 8.1 中的代码，你将看到以下输出：

```
collection:
=> data frame:
  fnames lnames  ages gender
0   john  smith    30      m
1   dave  stone    33      m
2   sara  stein    34      f
3   eddy  bower    35      m

ANTLR runtime and generated code versions disagree: 4.8!=4.9
ANTLR runtime and generated code versions disagree: 4.8!=4.9
ANTLR runtime and generated code versions disagree: 4.8!=4.9
ANTLR runtime and generated code versions disagree: 4.8!=4.9
PandasDataFrame
```

fnames:str|lnames:str|ages:long|gender:str
------------------+------------------+------------------+------------------
sara             |stein             |34                |f
eddy             |bower             |35                |m
Total count: 2

## 什么是 COMPASS？

MongoDB Compass 是一个免费的 MongoDB GUI 工具，允许你管理 MongoDB 数据库中的数据。Compass 提供了一个用于访问 MongoDB 数据库内容的 GUI。此外，你可以使用此 GUI 可视化地探索数据并执行临时查询。Compass 可用于多个平台，例如 Mac、Linux 和 Windows。请导航到以下 URL，其中包含下载 Compass 的说明：
https://docs.mongodb.com/compass/master/install/
完成安装后，启动 Compass，在“连接到主机”页面中，输入以下信息：
主机名：localhost
端口：27107
收藏名称：由你决定
如果你有兴趣将 Compass 与 MongoDB 一起使用，请在线搜索更多信息。

## 什么是 PYMONGO？

PyMongo 是一个用于通过 Python 使用 MongoDB 的 Python 发行版。使用以下命令在你的机器上安装 PyMongo：
pip3 install pymongo==3.11.2
以下网站包含有关学习如何使用 PyMongo 的详细文档：
https://pymongo.readthedocs.io/en/stable/index.html
清单 8.2 显示了 pymongo1.py 的内容，该文件连接到 mytools MongoDB 数据库。

### 清单 8.2：pymongo1.py

```
import pymongo

# 一个客户端实例：
myclient = MongoClient("localhost",27017)

# 连接到 mytools：
db = myclient['mytools']

coll = db['weather']
print("collection:")
print(coll)
```

清单 8.2 以一个 `import` 语句开头，然后将变量 `myclient` 初始化为 `MongoClient` 类的一个实例。接下来，变量 `db` 被初始化为与 `mytools` 数据库的连接。剩余的代码涉及变量 `coll`，它是对 `weather` 集合的引用，随后会显示其内容。运行清单 8.2 中的代码，你将看到以下输出：

```
collection:
Collection(Database(MongoClient(host=['localhost:27017'],
    document_class=dict, tz_aware=False, connect=True),
    'mytools'), 'weather')
```

此外，`PyMongoArrow` 使你能够以多种方式加载 MongoDB 结果集：作为 NumPy 数组、Pandas 数据帧或 Apache Arrow 表。使用以下命令安装 `PyMongoArrow`：

```
pip3 install pymongoarrow
```

至此，本章关于 MongoDB 的部分就结束了。下一节将回到 MySQL，并讨论如何通过 SQLAlchemy 和 Pandas 访问 MySQL 数据库。

## MYSQL、SQLALCHEMY 和 PANDAS

与 MySQL 数据库交互有多种方式，其中之一是通过 SQLAlchemy。后续章节中的 Python 代码示例依赖于 SQLAlchemy（下一节将简要介绍）和 Pandas。

### 什么是 SQLAlchemy？
SQLAlchemy 是一种 ORM（对象关系映射），它充当 Python 代码和数据库之间的“桥梁”。使用以下命令安装 SQLAlchemy：

```
pip3 install sqlalchemy
```

SQLAlchemy 负责将 Python 函数调用转换为相应的 SQL 语句，并支持自定义 SQL 语句。此外，SQLAlchemy 支持多种数据库，包括 MySQL、Oracle、PostgreSQL 和 SQLite。

### 通过 SQLAlchemy 读取 MySQL 数据
上一节向你展示了如何安装 SQLAlchemy。使用以下命令安装 Pandas（如果尚未安装）：

```
pip3 install pandas
```

代码示例中的 Pandas 功能涉及直观命名的 `read_sql()` 方法和相关的 `read_sql_query()` 方法，两者都用于读取 MySQL 表的内容。
清单 8.3 显示了 `read_sql_data.py` 的内容，该文件读取 `people` 表的内容。

### 清单 8.3：read_sql_table.py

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

清单 8.3 以几个访问 MySQL 数据库所需的 `import` 语句开头。接下来的代码将变量 `engine` 初始化为对 MySQL 的引用，随后是 `dbConn`，这是一个数据库连接。然后，变量 `frame` 被初始化为 `people` 表中的行。在命令 shell 中运行以下命令：

```
python3 read_sql_table.py
```

你将看到以下输出：

```
fname  lname age gender  country
0  john  smith  30      m      usa
1  jane  smith  31      f   france
2  jack  jones  32      m   france
3  dave  stone  33      m    italy
4  sara  stein  34      f  germany
5  eddy  bower  35      m    spain
```

清单 8.4 显示了 `sql_query.py` 的内容，该文件读取 `people` 表的内容。

### 清单 8.4：sql_query.py

```
from sqlalchemy import create_engine
import pymysql
import pandas as pd
engine = create_engine('mysql+pymysql://root:yourpassword@127.0.0.1',pool_recycle=3600)

query_1 = '''
select * from mytools.people
'''

print("create dataframe from table:")
df_2 = pd.read_sql_query(query_1, engine)

print("dataframe:")
print(df_2)
```

清单 8.4 以几个 `import` 语句开头，然后将变量 `engine` 初始化为对 MySQL 实例的引用。接下来，变量 `query_1` 被定义为一个字符串变量，该变量指定了一条选择 `people` 表所有行的 SQL 语句，随后是变量 `df_2`（一个数据帧），它返回执行变量 `query_1` 中指定的 SQL 语句的结果。最后的代码片段显示了 `people` 表的内容。在命令 shell 中运行以下命令：
`python3 sql_query.py`

你将看到以下输出：

```
fname  lname age gender  country
0  john  smith  30      m      usa
1  jane  smith  31      f   france
2  jack  jones  32      m   france
3  dave  stone  33      m    italy
4  sara  stein  34      f  germany
5  eddy  bower  35      m    spain
```

在命令 shell 中运行以下 Python 脚本：
`python3 sql_query.py`

你将看到以下输出：

```
fname  lname age gender  country
0  john  smith  30      m      usa
1  jane  smith  31      f   france
2  jack  jones  32      m   france
3  dave  stone  33      m    italy
4  sara  stein  34      f  germany
5  eddy  bower  35      m    spain
```

## 从 PANDAS 导出 SQL 数据到 EXCEL

清单 8.5 显示了 `sql_query_excel.py` 的内容，该文件将 `people` 表的内容读入 Pandas 数据帧，然后将后者导出为 Excel 文件。

### 清单 8.5：sql_query_excel.py

```
from sqlalchemy import create_engine
import pymysql
import pandas as pd
engine = create_engine('mysql+pymysql://root:yourpassword@127.0.0.1',pool_recycle=3600)

query_1 = '''
select * from mytools.people
'''

print("create dataframe from table:")
df_2 = pd.read_sql_query(query_1, engine)

print("Contents of Pandas dataframe:")
print(df_2)

import openpyxl
print("saving dataframe to people.xlsx")
df_2.to_excel('people.xlsx', index=False)
```

清单 8.5 包含几个 import 语句，然后是变量 engine，它被初始化为一个“端点”，通过该端点可以访问 MySQL 数据库。接下来的代码片段将变量 query_1 初始化为一个包含简单 SQL SELECT 语句的字符串。

接下来，变量 df_2 是一个 Pandas 数据帧，它被初始化为调用变量 query_1 中定义的 SQL 语句的结果。然后，显示 df_2 的内容。清单 8.5 中的最后部分代码将 df_2 的内容保存到名为 people.xlsx 的 Excel 文档中。在命令 shell 中运行以下命令：
`python3 sql_query_excel.py`

上述命令将生成以下输出：
从表 people 创建数据帧
Pandas 数据帧的内容：

```
   fname  lname age gender  country
0   john  smith  30      m      usa
1   jane  smith  31      f   france
2   jack  jones  32      m   france
3   dave  stone  33      m    italy
4   sara  stein  34      f  germany
..   ...    ...  ..     ...      ...
73  jane  smith  31      f   france
74  jack  jones  32      m   france
75  dave  stone  33      m    italy
76  sara  stein  34      f  germany
77  eddy  bower  35      m    spain

[78 rows x 5 columns]
saving dataframe to people.xlsx
```

> **注意** 你可能需要使用 Python 3.7 而不是 Python 3.8 或 Python 3.9 来运行前面的 Python 脚本。

下一节包含与 Pandas 相关的功能，不涉及任何数据库连接。由于本章前面的部分包含了与 Pandas 相关的功能，因此将这部分内容放在这里比较方便。但是，如果你愿意，可以跳过本节而不会损失连续性，并继续下一节讨论 SQLite。

## MYSQL 和 CONNECTOR/PYTHON

MySQL 提供了一个连接器，作为连接到 MySQL 数据库的另一种机制。本节包含一些简单的 Python 代码示例，这些示例依赖于连接器来连接数据库并从数据库表中检索行。

在深入研究代码示例之前，请记住 MySQL8 使用 `mysql_native_password` 而不是 `caching_sha2_password`。因此，你需要为 `auth_plugin` 指定一个值（这在各种在线代码示例中并未指定）。以下是错误消息：
`mysql.connector.errors.NotSupportedError: Authentication plugin 'caching_sha2_password' is not supported`

解决方案在下一节的 Python 代码示例中突出显示。

### 建立数据库连接

清单 8.6 显示了 `mysql_conn1.py` 的内容，该文件演示了如何建立 connector/Python 数据库连接。

### 清单 8.6：mysql_conn1.py

```
import mysql.connector

cnx = mysql.connector.connect(user='root',
                             password='yourpassword',
                             host='localhost',
                             database='employees',
                             auth_plugin='mysql_native_password')

cnx.close()
```

清单 8.6 包含一个 `import` 语句，用于为 Python 3.9 设置适当的路径。如果代码在你的系统上无需这两行代码即可正确执行，那么你可以安全地删除它们。

接下来的代码片段是一个 `import` 语句，然后将变量 `cnx` 初始化为数据库连接。注意以粗体显示的代码片段，这是 MySQL 8 连接到 MySQL 数据库所必需的，如本节引言部分所述。运行清单 8.6 中的代码，如果没有看到任何错误消息，则说明代码已正确执行。

## 创建数据库表

清单 8.7 展示了 `create_fun_table.py` 的内容，该文件演示了如何建立数据库连接并创建数据库表。

### 清单 8.7: create_fun_table.py

```python
my_table = (
    "CREATE TABLE 'for_fun' ("
    "  'dept_no' char(4) NOT NULL,"
    "  'dept_name' varchar(40) NOT NULL,"
    "  PRIMARY KEY ('dept_no'), UNIQUE KEY 'dept_name' ('dept_name')"
    ") ENGINE=InnoDB"
)

cnx = mysql.connector.connect(user='root',
                              password='yourpassword',
                              host='localhost',
                              database='mytools',
                              auth_plugin='mysql_native_password')
cursor = cnx.cursor()

try:
    print("Creating table:", my_table)
    cursor.execute(my_table)
    print("Table created:", my_table)
except mysql.connector.Error as err:
    if err.errno == errorcode.ER_TABLE_EXISTS_ERROR:
        print("already exists.")
    else:
        print(err.msg)
else:
    print("OK")

cursor.close()
cnx.close()
```

清单 8.7 首先将变量 `my_table` 初始化为一个包含用于创建 MySQL 表的 SQL 语句的字符串。清单 8.7 的下一部分将变量 `cnx` 初始化为到 `mytools` 数据库的连接，然后将变量 `cursor` 初始化为数据库游标。

清单 8.7 的下一部分包含一个 `try/catch` 块，用于创建在字符串变量 `my_table` 中指定的 `for_fun` 表。`except` 块捕获与连接相关的错误，并在错误是由于指定的表已存在（或出于其他原因）时显示相应的消息。

现在运行清单 8.7 中的代码，如果一切正常，你将看到以下输出：

```
Creating table CREATE TABLE 'for_fun' ( 'dept_no' char(4) NOT NULL, 'dept_name' varchar(40) NOT NULL, PRIMARY KEY ('dept_no'), UNIQUE KEY 'dept_name' ('dept_name')) ENGINE=InnoDB: Table created: CREATE TABLE 'for_fun' ( 'dept_no' char(4) NOT NULL, 'dept_name' varchar(40) NOT NULL, PRIMARY KEY ('dept_no'), UNIQUE KEY 'dept_name' ('dept_name')) ENGINE=InnoDB
```

打开一个命令 shell，并在 MySQL 提示符下，输入以下命令：

```
MySQL [mytools]> desc for_fun;
```

上述语句的输出如下所示：

```
+-----------+--------------+------+-----+---------+-------+
| Field     | Type         | Null | Key | Default | Extra |
+-----------+--------------+------+-----+---------+-------+
| dept_no   | char(4)      | NO   | PRI | NULL    |       |
| dept_name | varchar(40)  | NO   | UNI | NULL    |       |
+-----------+--------------+------+-----+---------+-------+
2 rows in set (0.060 sec)
```

## 从数据库表中读取数据

清单 8.8 展示了 `mysql_pandas.py` 的内容，该文件演示了如何建立数据库连接并检索数据库表中的行。

### 清单 8.8: mysql_pandas.py

```python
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

清单 8.8 以与清单 8.7 相同的 `import` 语句开始，目的也相同。下一个代码片段是一个 `import` 语句，随后是将变量 cnx 初始化为数据库连接。请注意以粗体显示的代码片段，这是 MySQL 8 连接到 MySQL 数据库所必需的。运行清单 8.8 中的代码，如果一切正常，你将看到以下输出：

```
=> Contents of data frame:
   0     1              2
0  1000  2000      Developer
1  2000  3000    Project Lead
2  3000  4000    Dev Manager
3  4000  4000  Senior Dev Manager
```

## 什么是 SQLITE？

SQLite 是一个轻量级、可移植的开源关系数据库管理系统，可在 Windows、Linux、MacOS 以及 Android 和 iOS 上使用。以下网站提供了更多信息：

https://www.sqlite.org
https://www.sqlitetutorial.net/sqlite-commands/

此外，SQLite 符合 ACID 标准，并实现了大部分 SQL 标准。让我们来看一下 SQLite 的一些特性和安装过程，这两者将在两个小节中讨论。

### SQLite 特性

SQLite 提供了几个有用的功能，其中一些列举如下：

-   不需要单独的服务器进程或系统即可运行
-   无需系统管理
-   无外部依赖
-   可以在无服务器环境中运行。
-   可在多个平台（Unix、Linux、Mac 和 Windows）上使用
-   ACID 事务
-   完全支持 SQL92 的所有功能

### SQLite 安装

导航到以下网站并下载适用于你操作系统的发行版：
https://www.sqlite.org/download.html
第二步是将下载的文件解压到一个方便的位置，我们假设该目录是 $HOME/sqlite3_home。

请注意，如果你使用的是 MacBook，那么包含 sqlite3 可执行文件的目录会自动包含在 PATH 变量中。为确保无误，请输入以下命令查看 sqlite3 是否可访问：
which sqlite3

如果上述命令返回一个空行，那么你需要将 sqlite3 所在的 bin 目录的路径包含进来。例如，如果上述目录是 $HOME/sqlite3_home/bin，那么请按如下方式更新 PATH 环境变量：
export PATH=/$HOME/sqlite_home/bin:$PATH

以下命令序列向你展示如何启动 sqlite、打开数据库并显示 employees 表的内容（该表在下一节中创建）。现在输入所有以粗体显示的文本：

```
sqlite3
sqlite> use sqlite3_mytools
sqlite> .open /Users/oswaldcampesato/sqlite3_mytools
sqlite> .tables
employees
sqlite> select * from employees;
1200|10000|BizDev
1100|10000|Sales
1000|10000|Developer
sqlite> .quit
```

.open 命令用于打开现有数据库并创建新数据库，如上所示。employees 表已在 IDE 中创建，你将在下一节中看到如何创建该表（以及任何你想要的其他表）。

虽然你可以像使用 MySQL 一样从命令行执行 SQL 操作，但在 IDE 中使用 SQLite 可能更容易。事实上，一个非常强大的 IDE 是 SQLiteStudio，这将在下一节中讨论。

### SQLiteStudio 安装

SQLiteStudio 是一个用于 SQLite 的开源 IDE，它使你能够执行许多数据库操作，例如创建、更新和删除表和视图。导航到以下网站，下载适用于你操作系统的发行版，并执行指定的安装步骤：
https://sqlitestudio.pl/
https://mac.softpedia.com/get/Developer-Tools/SQLiteStudio.shtml

图 8.1 展示了 employees 表的结构，其定义与 MySQL 中 mytools 数据库的 employees 表相同。

![图 8.1](img/ae6237c3de3dd38c9174bfce902389e4_280_0.png)

*图 8.1* `employees` 表。

图 8.2 展示了 `employees` 表中三行数据的截图，你可以在顶部预填充了 NULL 值的行中插入第四行数据。

![图 8.2](img/ae6237c3de3dd38c9174bfce902389e4_280_1.png)

*图 8.2* `employees` 表中的三行数据。

### DB Browser for SQLite 安装

DB Browser 是一个开源且面向可视化的 SQLite 工具，它使你能够执行各种与数据库相关的操作，例如创建和更新文件。此外，该工具使你能够通过一个类似于电子表格的界面来管理数据。

导航到以下网站，下载适用于你操作系统的发行版，并执行指定的安装步骤：
https://www.macupdate.com/app/mac/38584/db-browser-for-sqlite/download/secure

以下网站包含大量 URL，提供了关于 DB Browser 功能的详细信息：
https://sqlitebrowser.org

### SQLiteDict（可选）

SQLiteDict 是一个开源工具，它是 sqlite3 的一个封装，可在此处下载：
https://pypi.org/project/sqlitedict/

SQLiteDict 使你能够将字典持久化到文件系统上的文件中，如清单 8.9 中的代码所示。

### 清单 8.9: sqlitesavedict1.py

```python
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

清单 8.9 包含一个 import 语句，随后是变量 mydict，它被初始化为一个包含字符串 pasta 和 pizza 的字典。下一个代码片段显示 mydict 的键/值对，然后是 mydict 字典的长度。下一个 close 代码片段关闭字典，然后在默认端口启动一个 MongoDB 客户端。运行清单 8.9 中的代码，你将看到以下输出：
key: pasta value: pasta
key: pizza value: pizza
number of items: 2

清单 8.9 向你展示了如何保存键/值对，而清单 8.10 则说明了如何读取清单 8.9 中保存的文件内容。

## 清单 8.10：sqlitereaddict1.py

```python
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
    print("pasta:", mydict['pasta'])
    # this line will cause an error:
    #print("dish value:", mydict['dish'])
```

清单 8.10 包含一段代码，它从 `mydict` 中读取 `pasta` 的现有值，更新其值，然后保存新值。清单 8.10 中的最后一个代码块读取存储的内容并显示键/值对。运行清单 8.10 中的代码，你将看到以下输出：

```
old: pasta
new: more pasta
pasta: more pasta
```

请查阅在线文档，了解通过 `sqlitedict` 可用的其他功能信息。

## 什么是 TIMESCALEDB？

Timescaledb 是一个支持物联网数据集的关系型数据库，其主页在这里：https://www.timescale.com
使用 `timescaledb` 有两种方式：你可以使用在线实例，或者在本地系统上安装 `timescaledb`，这将在下一节中描述。https://docs.timescale.com/timescaledb/latest/tutorials/nyc-taxi-cab/#introduction-to-iot-new-york-city-taxicabs

## 安装 Timescaledb (Macbook)

导航到以下 URL 并下载适合你笔记本电脑的发行版：https://docs.timescale.com/install/latest/self-hosted/installation-macos/#install-self-hosted-timescaledb-on-macos-systems

下载并解压 timescaledb 的发行版后，通过 homebrew 命令行工具在 MacBook 上安装它，执行以下步骤（注意粗体显示的版本号 2.7.0）：

```bash
brew tap timescale/tap
brew install timescaledb
```

```bash
# for Catalina:
timescaledb-tune -conf-path /usr/local/var/postgres/postgresql.conf --yes
cd /usr/local/Cellar/timescaledb/2.7.0/bin
./timescaledb_move.sh
```

如果需要，请将硬编码的版本号（上面粗体显示）替换为与你的 timescaledb 安装相关的正确版本号。

## 设置 TimescaleDB 扩展

在你的笔记本电脑上，以 postgres 超级用户身份连接到 PostgreSQL 实例：

```bash
psql -U postgres -h localhost
```

如果你的连接成功，你将看到类似这样的消息，后面跟着 psql 提示符：

```
psql (14.4)
Type "help" for help.
```

在 psql 提示符下，创建一个名为 tsdb 的空数据库：

```sql
CREATE database tsdb;
```

连接到你创建的 tsdb 数据库：

```sql
\c tsdb
```

添加 TimescaleDB 扩展：

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;
```

现在，通过在 psql 提示符下使用 \dx 命令来验证 TimescaleDB 扩展是否已安装，这将生成以下类型的输出：

```
tsdb-# \dx
List of installed extensions
Name          | Version | Schema  | Description
--------------+---------+---------+-----------------------------------
plpgsql       | 1.0     | pg_catalog | PL/pgSQL procedural language
timescaledb   | 2.7.0   | public  | Enables scalable inserts and complex queries for time-series data
(2 rows)
```

创建扩展和数据库后，使用此命令直接连接到你的数据库：
`psql -U postgres -h localhost -d tsdb`

## rides 表

第一步涉及通过导航到以下链接并点击第一部分中显示的圆形按钮（蓝色显示）来下载 CSV 文件 `nyc_data_rides.csv`（一个 400M 的数据集）：
https://docs.timescale.com/timescaledb/latest/tutorials/nyc-taxi-cab/

第二步涉及通过调用以下命令，用 CSV 文件 `nyc_data_rides.csv` 中的数据填充 `rides` 表：
`\COPY rides FROM nyc_data_rides.csv CSV;`

虽然你可以使用前面的命令快速上传中小型 CSV 文件，但也可以并行上传 CSV 文件，这将在下一节中描述。

## 并行复制命令

将 CSV 文件上传到数据库表的一个更快的替代方法是 `parallel-copy` 命令，它创建多个线程以 5,000 行为一个块导入 CSV 文件，与单线程相比，这减少了执行时间。

设置 `--workers <= CPUs`（或 `CPUs x 2`），如果它们支持超线程。在以下命令中替换与你的系统相关的连接字符串、数据库名称和文件位置的值：
`timescaledb-parallel-copy --connection {CONNECTION STRING} --db-name {DATABASE NAME} --table rides --file {PATH TO nyc_data_rides.csv} --workers 4 --truncate --reporting-period 30s`

现在 `rides` 表已填充数据，执行以下 SQL 查询，从 `rides` 表中选择 5 行：
`SELECT * FROM rides LIMIT 5;`

## 数据分析

以下 SQL 查询返回前 5 天的行程次数：
`SELECT date_trunc('day', pickup_datetime) as day, COUNT(*) FROM rides GROUP BY day ORDER BY day;`

以下代码块显示了 `average_fare.sql` 的内容：
```sql
-- Calculate the daily average fare for rides
-- with only one passenger for first 7 days:
SELECT date_trunc('day', pickup_datetime) AS day, avg(fare_amount)
FROM rides
WHERE passenger_count = 1
AND pickup_datetime < '2016-01-08'
GROUP BY day ORDER BY day;
```

## 大规模数据填充

Scikit-learn 提供了 SimpleImputer 类，你可以将其与 Pandas 结合使用来处理数据集，这里有一个示例：

```python
from scikit-learn.impute import SimpleImputer
from scikit-learn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=.2, random_state=1066)

imp = SimpleImputer(missing_values=np.NaN, strategy='mean')

X_train = imp.fit_transform(X_train)
X_test = imp.transform(X_test)
```

此外，SimpleImputer 可以通过将参数 add_indicator 设置为 True 来更新缺失值，如下所示：

```python
imp = SimpleImputer(missing_values=np.NaN, strategy='mean', add_indicator=True)
```

尽管前面的代码片段很有用，但 Pandas 和 SimpleImputer 并非为大型数据集（即多太字节及以上的数据集）设计的。虽然有一些 Python 包（如 Dask 和 Vaex）可以处理此类数据集，但将数据从其源传输到其预期目的地可能需要相当长的传输时间。

一个经济高效的解决方案涉及将数据集上传到基于云的存储，该存储管理太字节级的数据，并支持类似 Linux 的执行环境。

## 总结

本章向你介绍了非关系型数据库及其一些优势。然后你了解了 NoSQL 和一个名为 MongoDB 的 NoSQL 数据库。你看到了如何在 MongoDB 中创建数据库和集合，以及如何用文档填充集合。你还看到了如何从 MongoDB 集合中查询数据以及如何从集合中删除文档。

接下来，你了解了 Compass（一个用于 MongoDB 的 GUI 工具）和 PyMongo，这是一个用于处理 MongoDB 的 Python 发行版。你还了解了 DynamoDB，这是亚马逊的一个 NoSQL 数据库。然后你看到了如何将 MySQL 数据读入 Pandas 数据框，然后将数据框保存为 Excel 电子表格。

此外，你了解了 `SQLite`，这是一个用于管理数据库的命令行工具，可在移动设备上使用。然后你了解了相关工具，例如 `SQLiteStudio`（一个用于 `sqlite` 的 IDE）、`DB Browser` 和 `SQLiteDict`。

至此，还有一件事要说：恭喜！你已经完成了一本节奏快但内容密集的书，如果你是 `Bash` 新手，这些材料可能会让你忙上很多小时。综合效果表明，可能性的宇宙比本书中的例子要大得多，最终，它们会激发你的灵感。祝你好运！

## 索引

### A
- 相邻数字，176–177，233–235
- aggregate() 函数，250
- alias 命令，62
- AND IF 语句，87–88
- 算术运算符，80–82
- 数组，64–68
  - 与文本文件，68–70
- 平均支持率，177–178，235–236
- awk 命令，112，139，140–141
  - 其中的多行记录，171–172
  - 其中的文本字符串，156–157

### B
- 反引号 (`)，40
- 反斜杠 (\) 字符，11，106
- basename 命令，34–35
- Bash，3–5
- bash 命令，45
- 布尔运算符，75
- Bourne Again shell，2
- Bourne shell，2
- break 语句，144
- bunzip2 命令，58

### C
- case/esac 语句，77–79
- case 语句，87–88
- cat 命令，6，9，22，50，59，68，113，133，141，165，194
- 分类数据，211–215
  - 不一致的，211–212
  - 转换为数值，212–213
  - 转换为独热编码值，213
- 分类值，196
- cd 命令，37
- “^” 和 “\” 和 “!” 字符，42
- 字符类，23–24
- chgrp 命令，36
- chmod 命令，10，35–36
- chown 命令，36
- cmp 命令，33–34
- CNN。*参见* 精简最近邻
- 命令替换（“反引号”），17–18，28
- 逗号分隔值 (CSV)，59，68
- 精简最近邻 (CNN)，225
- 条件逻辑
  - 与控制语句，142–145
  - 使用其打印行，150
  - 与 if/else 语句，76–79
- 混淆矩阵，226
- continue 语句，145
- controlm.sh 字符，54
- –c 选项，100–101
- 代价敏感学习，226–227
- cp 命令，27–28
- cpio 命令，45，57
- “G” shell，2
- CSV。*参见* 逗号分隔值
- CSV 数据，236–237
- CSV 文件，181–190；包含多行记录的，204–207
- 货币，215–219
- cut 命令，15–16，60–61

### D
- 数据分析，266
- 短横线 (-) 字符，11
- 数据清洗任务，211
- datacolumns1.txt，60
- 数据去重，192–194
- 数据不一致性，196–197
- 数据归一化，209–211
- 数据采样技术，224–225
- 数据集，123–125
  - 对齐其中的列，159–160
  - 其中的交替行，145
  - 其中的列和多行，161–162
  - 计算其中的单词数，126
  - 其中的空行，105–106
  - 具有固定列数的，159
  - 合并其中的行，146–148
  - 其中的“纯”单词，167–169
  - 重新平衡，227
  - 搜索，105
  - 包含 1,000,000 行的，134–138，176–178，230–236
  - 其中的词频，165–167
- 数据转换，229–230
- 数据验证，211
- 数据值
  - 缺失的，190–192，196
  - 一致性，195
- 数据整理，228–230
- 日期，219–224
- dates2.csv，174
- DB Browser，263
- DeepChecks，211
- delim1.sh，173–174
- diff 命令，33–34，50，194
- 目录，36
  - 绝对目录和相对目录，37
  - 绝对路径名和相对路径名，37–38
  - 更改，39–40
  - 创建，38–39
  - 删除，39
  - 重命名，40
- 目录树，36–37
- dirname 命令，34–35
- 文档存储，240
- 双与号 (&&) 符号，18
- 双引号 (“)，40
- 删除冗余列，192

### E
- echo 命令，40，60
  - 与空白字符，16–17
- 编辑最近邻 (ENN)，225
- egrep 命令，93，110–112
- employees 表，229，259，261–262
- end_d 变量，220
- ENN。*参见* 编辑最近邻
- env (“环境”) 命令，12–14
- –e 开关，81，120
- 可执行文件，14
- expr 命令，63–64，82
- exp(x) 函数，153

### F
- fgrep 命令，93，110–112
- ? 文件名元字符，42–43
- 文件测试运算符，75–76
- fillna () 方法，182–183，185，187，189
- find 命令，55–59，107
- find () 函数，248–249
- fold 命令，9–10，46–47
- for 循环，144
- Fugue，250–252

### G
- 通配，42
- 图数据库，240
- grep 命令，93，94
  - 其中的反向引用，103–105
  - 字符类与，100
  - 使用其转义元字符，95–96
  - 元字符与，95
  - 其中的多个匹配，106
  - 有用的选项，96–100
  - 与 xargs 命令，107–108
- gsub() 函数，219
- gunzip 命令，57–58
- gzip 命令，57–58

### H
- head 命令，7–8，31–32，102–103，113，208
- history 命令，4–5
- HOME 变量，12
- HOSTNAME 变量，12
- 热卡插补，201

### I
- if/elif/fi 语句，87–88
- if/else 语句，76–77
- IFS。*参见* 内部字段分隔符
- 不平衡数据，227
- 不平衡数据集，224–228
- import 语句，179，182–183，185，187，189，191，197，214，216–217，220，222，251，253–257，260，263
- insertOne() 函数，249
- 内部字段分隔符 (IFS)，59，68
- int(x) 函数，152
- 引号，64
- “隐藏”文件，11

### J
- jar/grep 命令，108
- join 命令，46

### K
- 键/值存储，240

### L
- 大规模数据插补，267
- less 命令，31
- limit () 函数，249
- 数据本地化，219
- LOGNAME 变量，12
- log(x) 函数，153
- 循环，83–84
- ls 命令，5–6

### M
- 矩阵，64
- 均值插补，197–198
- 元字符，23
  - 与字符集，149
- 缺失数据，180–190
  - 与插补，190–201
- 缺失数据值，190–192
- 缺失日期，220–221
- MONGO APIS，244–246
- MongoDB，243–244
  - 所有安卓手机，248–249
  - 集合，246–250
  - 其中的文档格式，246
- MongoDB Compass，252
- mongoimport 工具，250
- more 命令，31
- 多个分隔符，121–122
- 多重插补，200
- mv 命令，29，40
- MYSQL，253–255
  - 与 Connector/Python，257–260

### N
- 嵌套循环，84–85
- $newfile，121
- new_num 变量，195
- NewSQL，241
- new_unit 变量，195
- next 语句，145
- 噪声数据，225–226
- 非关系型数据库系统，240–241
- NOSQL，241
  - 数据库，243
  - 适合其的良好数据类型，242
  - RDBMS 与，241–243
- 数值比较，176，232–233

### O
- 对象关系映射 (ORM)，253
- od 命令，50–51
- 独热编码，196，212–214，237
- 单行 awk 命令，154–155
- 单行 sed 命令，127–133
- .open 命令，261
- 运算符，72–73
- ORM。*参见* 对象关系映射

### P
- Pandas，181–190，253–255
- 并行复制命令，266
- paste 命令，19–20
  - 使用其处理空行，20
  - 简单用例，20–21
  - 与 cut 结合的简单用例，21–22
- 路径名，36–37
- PATH 变量，12，13
- people.xlsx，256
- 管道符号，8–9，18
- POSIX 字符类，51
- POSIX shell，2
- 后缀算术运算符，151–152
- pretty() 函数，249
- printf 命令，142
- printf 语句，15，203
- PyMongo，252–253

### Q
- quotes3.csv，172–173

### R
- rand() 函数，153–154
- randomize_deck() 函数，199
- 随机过采样，225
- 随机重采样，224
- 随机欠采样，224–225
- 随机值插补，198–200
- RDBMS，241–243
- read 命令，73
- 关系运算符，75
- rides 表，266
- rm 命令，27–29，39
- rmdir 命令，39

### S
- sed 命令，116，194
  - 其中的反向引用，126–127
  - 字符类与，124–125
  - 控制字符，125
  - 使用其处理缺失值，133–134
  - 使用其进行搜索和替换，120–121
  - 使用其进行字符串模式匹配，117–120
  - 其中的开关，122–123
- 用于分隔命令的分号，18–19
- SHELL 变量，12
- 短 awk 脚本，155–156
- 单引号 (')，40
- sin(x) 函数，153
- 偏斜数据集，202–204
- SMOTE。*参见* 合成少数类过采样技术
- sort 命令，47–49
- split 命令，47
- split() 函数，152
- SQLAlchemy，253–255
- SQL 数据，255–257
- SQLite，260–264
- SQLiteDict，263–264
- SQLiteStudio，261–262
- sqrt(x) 函数，154
- srand(x) 函数，154
- stratify 参数，228
- 流和重定向命令，41
- string2date2.sh，175
- 字符串运算符，75
- 字符串，82–83
  - 计算出现次数，157–158
  - 具有固定列数的，158
- strings 命令，34–35
- strings 变量，195
- 子集，162–164；列对齐行的子集，164–165
- 切换日期格式，223–224
- 合成少数类过采样技术 (SMOTE)，225，228

### T
- 制表符分隔值 (TSV)，68
- tail 命令，7–8，32–33，102，113，208
- tar 命令，45，56–57
- tee 命令，56
- TENEX/TOPS C shell，2
- test 命令，74–76
- time() 函数，154
- timescaledb，264–267
- titanic.csv，112–113，133，169–170，197，207–208，214
- titanic-subrange.sh，207–208
- touch 命令，27，35
- tr 命令，45，51，53
- TSV。*参见* 制表符分隔值

### U
- ulimit 命令，36
- 不均匀行，数据集，61–62
- uniq 命令，49，168，193–194
- unique_arr，222
- 唯一日期，221–222
- 唯一键值，109–110
- unique_years，222
- Unix，2，36
  - 可用的 shell 类型，2–3
- unmask 命令，36
- until 循环，88
- update() 函数，249
- USER，12
- 用户定义函数，88–89

### V
- 变量，70–72
- 向量，64

### W
- wc 命令，30
- wget 命令，55
- whatis 命令，14
- where 命令，14
- whereis 命令，14
- which 命令，14
- while 循环/语句，85–88，143–144
- 宽文档存储，240

### X
- xargs 命令，45，56，107–108

### Z
- 零值，201
- zip 命令，58
- zsh (“Zee” shell)，2，24–25
  - bash 与，24–25
  - 配置，25