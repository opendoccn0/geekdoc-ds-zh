

O'REILLY

第二版

## Python 数据科学手册

数据处理必备工具

![](img/58a4eafa216fc6eb4342ecab236a2d16_0_0.png)

Jake VanderPlas

## Python 数据科学手册

Python 是许多研究人员的首选工具，这主要得益于其用于存储、操作和洞察数据的库。关于这个数据科学栈的各个部分，已有许多资源可供参考，但只有通过新版的 *Python 数据科学手册*，你才能将它们全部掌握——包括 IPython、NumPy、pandas、Matplotlib、Scikit-Learn 以及其他相关工具。

熟悉 Python 代码读写的科研工作者和数据处理人员会发现，这本全面的案头参考书的第二版是解决日常问题的理想之选：操作、转换和清理数据；可视化不同类型的数据；以及使用数据构建统计或机器学习模型。简而言之，这是 Python 科学计算领域不可或缺的参考书。

通过本手册，你将学习如何：

- IPython 和 Jupyter 为使用 Python 的科学家提供计算环境
- NumPy 包含用于高效存储和操作密集数据数组的 ndarray
- Pandas 包含用于高效存储和操作带标签/列式数据的 DataFrame
- Matplotlib 提供灵活多样的数据可视化功能
- Scikit-Learn 帮助你高效、简洁地实现最重要且成熟的机器学习算法

> “这本最新更新的版本提供了清晰、易于遵循的示例，将帮助你成功设置和使用核心的数据科学和机器学习工具。”
—Anne Bonner,
Content Simplicity 创始人兼首席执行官

Jake VanderPlas 是 Google Research 的软件工程师，致力于开发支持数据密集型研究的工具。他创建并开发了用于数据密集型科学的 Python 工具，包括 Scikit-Learn、SciPy、Astropy、Altair、JAX 等众多软件包。

## 对 *Python 数据科学手册* 第二版的赞誉

> 如今市面上有许多数据科学书籍，但我发现 Jake VanderPlas 的书非常出色。他将一个非常广泛和复杂的主题分解开来，通过出色的写作和练习，使其易于理解，并让你能快速运用这些概念。
—Celeste Stinger, 站点可靠性工程师

> Jake VanderPlas 在分享知识方面的专业知识和热情是毋庸置疑的。这本最新更新的版本提供了清晰、易于遵循的示例，将帮助你成功设置和使用核心的数据科学和机器学习工具。如果你准备好深入探索使用基于 Python 的工具从数据中获取真正洞察的核心技术，那么这本书就是为你准备的！
—Anne Bonner, Content Simplicity 创始人兼首席执行官

> *Python 数据科学手册* 多年来一直是我向数据科学学生推荐的最爱。第二版在已经非常出色的书籍基础上进行了改进，包含了引人入胜的 Jupyter notebooks，让你可以在阅读的同时执行你最喜欢的数据科学流程。
—Noah Gift, 杜克大学驻校高管及 Pragmatic AI Labs 创始人

> 这本更新版是介绍那些使 Python 成为数据科学和科学计算首选语言的库的绝佳入门书，以易于理解的风格呈现，并贯穿了大量优秀的示例。
—Allen Downey, 《Think Python》和《Think Bayes》的作者

> *Python 数据科学手册* 是学习 Python 数据科学栈的读者的优秀指南。通过以平易近人的方式编写的完整实践示例，读者无疑将学会如何有效地存储、操作和洞察数据集。

—William Jamir Silva, Adjust GmbH 高级软件工程师

> Jake VanderPlas 一直致力于为学习数据科学的人分解 Python 核心概念和工具，在 *Python 数据科学手册* 的第二版中，他再次做到了这一点。在这本书中，他概述了入门所需的所有工具，并解释了某些设计背后的原因，而且是以一种易于理解的方式。
—Jackie Kazil, Mesa 库创建者及数据科学领导者

第二版

## Python 数据科学手册

数据处理必备工具

Jake VanderPlas

北京 • 波士顿 • 法纳姆 • 塞瓦斯托波尔 • 东京

![](img/58a4eafa216fc6eb4342ecab236a2d16_4_0.png)

## Python 数据科学手册

作者：Jake VanderPlas

版权所有 © 2023 Jake VanderPlas。保留所有权利。

印刷于美国。

由 O'Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本 (http://oreilly.com)。欲了解更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 corporate@oreilly.com。

**策划编辑：** Aaron Black
**开发编辑：** Jill Leonard
**制作编辑：** Katherine Tozer
**文字编辑：** Rachel Head
**校对：** James Fraleigh

**索引编制：** WordCo Indexing Services, Inc.
**内页设计：** David Futato
**封面设计：** Karen Montgomery
**插图：** Kate Dullea

2022年12月：第二版

## 第二版修订历史

2022-12-06：首次发布

发布详情请参见 http://oreilly.com/catalog/errata.csp?isbn=9781098121228。

O'Reilly 标志是 O'Reilly Media, Inc. 的注册商标。*Python Data Science Handbook*、封面图像及相关商业外观是 O'Reilly Media, Inc. 的商标。

本书所表达的观点均为作者个人观点，不代表出版商的观点。虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权的约束，您有责任确保您的使用符合此类许可和/或权利。

*Python Data Science Handbook* 根据知识共享署名-非商业性使用-禁止演绎 4.0 国际公共许可协议提供。作者在 https://github.com/jakevdp/PythonDataScienceHandbook 维护在线版本。

978-1-098-12122-8

[LSI]

## 目录

前言 ........................................................................................................ xix

## 第一部分. Jupyter：超越普通 Python

### 1. IPython 和 Jupyter 入门

- 启动 IPython Shell 3
- 启动 Jupyter Notebook 4
- IPython 中的帮助与文档 4
    - 使用 ? 访问文档 5
    - 使用 ?? 访问源代码 6
    - 使用 Tab 补全探索模块 7
- IPython Shell 中的键盘快捷键 9
    - 导航快捷键 10
    - 文本输入快捷键 10
    - 命令历史快捷键 10
    - 其他快捷键 12

### 2. 增强的交互功能

- IPython 魔术命令 13
    - 运行外部代码：%run 13
    - 计时代码执行：%timeit 14
    - 获取魔术函数帮助：?、%magic 和 %lsmagic 15
- 输入和输出历史 15
    - IPython 的 In 和 Out 对象 15
    - 下划线快捷键和先前输出 16
    - 抑制输出 17
    - 相关魔术命令 17
- IPython 和 Shell 命令 18
    - Shell 快速入门 18
    - IPython 中的 Shell 命令 19
    - 与 Shell 传递值 20
    - 与 Shell 相关的魔术命令 20

### 3. 调试和性能分析

- 错误和调试 22
    - 控制异常：%xmode 22
    - 调试：当阅读回溯信息不够时 24
- 性能分析和计时 26
    - 代码片段计时：%timeit 和 %time 27
    - 完整脚本性能分析：%prun 28
    - 使用 %lprun 进行逐行性能分析 29
    - 内存使用分析：%memit 和 %mprun 30
- 更多 IPython 资源 31
    - 网络资源 31
    - 书籍 32

## 第二部分. NumPy 入门

### 4. 理解 Python 中的数据类型

- Python 整数不仅仅是整数 36
- Python 列表不仅仅是列表 37
- Python 中的固定类型数组 39
    - 从 Python 列表创建数组 39
    - 从头创建数组 40
    - NumPy 标准数据类型 41

### 5. NumPy 数组基础

- NumPy 数组属性 44
- 数组索引：访问单个元素 44
- 数组切片：访问子数组 45
    - 一维子数组 45
    - 多维子数组 46
    - 子数组作为无拷贝视图 47
    - 创建数组副本 47
- 数组重塑 48
- 数组拼接和分割 49
    - 数组拼接 49
    - 数组分割 50

### 6. NumPy 数组上的计算：通用函数

- 循环的缓慢性
- 介绍通用函数
- 探索 NumPy 的通用函数
  - 数组算术
  - 绝对值
  - 三角函数
  - 指数和对数
  - 专用通用函数
- 高级通用函数特性
  - 指定输出
  - 聚合
  - 外积
- 通用函数：了解更多

### 7. 聚合：最小值、最大值及之间的一切

- 数组中值的求和
- 最小值和最大值
  - 多维聚合
  - 其他聚合函数
- 示例：美国总统的平均身高是多少？

### 8. 数组上的计算：广播

- 介绍广播
- 广播规则
  - 广播示例 1
  - 广播示例 2
  - 广播示例 3
- 广播实践
  - 数组居中
  - 绘制二维函数

### 9. 比较、掩码和布尔逻辑

- 示例：统计雨天
- 比较运算符作为通用函数
- 使用布尔数组
  - 统计条目
  - 布尔运算符
- 布尔数组作为掩码
- 使用关键字 `and`/`or` 与运算符 `&`/`|`

### 10. 花式索引

- 探索花式索引
- 组合索引
- 示例：选择随机点
- 使用花式索引修改值
- 示例：数据分箱

### 11. 数组排序

- NumPy 中的快速排序：`np.sort` 和 `np.argsort`
- 沿行或列排序
- 部分排序：分区
- 示例：k-近邻算法

### 12. 结构化数据：NumPy 的结构化数组

- 探索结构化数组的创建
- 更高级的复合类型
- 记录数组：结构化数组的变体
- 迈向 Pandas

## 第三部分：使用 Pandas 进行数据操作

### 13. 介绍 Pandas 对象

- Pandas Series 对象
  - Series 作为通用 NumPy 数组
  - Series 作为专用字典
  - 构造 Series 对象
- Pandas DataFrame 对象
  - DataFrame 作为通用 NumPy 数组
  - DataFrame 作为专用字典
  - 构造 DataFrame 对象
- Pandas Index 对象
  - Index 作为不可变数组
  - Index 作为有序集合

### 14. 数据索引和选择

- Series 中的数据选择
  - Series 作为字典
  - Series 作为一维数组
  - 索引器：`loc` 和 `iloc`
- DataFrame 中的数据选择
  - DataFrame 作为字典
  - DataFrame 作为二维数组
  - 其他索引约定

### 15. 在 Pandas 中操作数据

- 通用函数：索引保留
- 通用函数：索引对齐
  - Series 中的索引对齐
  - DataFrame 中的索引对齐
- 通用函数：DataFrame 和 Series 之间的操作

### 16. 处理缺失数据

- 缺失数据约定的权衡
- Pandas 中的缺失数据
  - `None` 作为哨兵值
  - `NaN`：缺失的数值数据
  - Pandas 中的 `NaN` 和 `None`
- Pandas 可空数据类型
- 操作空值
  - 检测空值
  - 删除空值
  - 填充空值

### 17. 层级索引

- 多重索引的 Series
  - 不好的方式
  - 更好的方式：Pandas MultiIndex
- MultiIndex 作为额外维度
- MultiIndex 的创建方法
  - 显式 MultiIndex 构造器
  - MultiIndex 级别名称
  - 列的 MultiIndex
- 索引和切片 MultiIndex
  - 多重索引的 Series
  - 多重索引的 DataFrame
- 重新排列多级索引
  - 已排序和未排序的索引
  - 堆叠和取消堆叠索引
  - 索引设置和重置

### 18. 组合数据集：`concat` 和 `append`

- 回顾：NumPy 数组的连接
- 使用 `pd.concat` 进行简单连接
  - 重复索引
  - 带连接的连接
- `append` 方法

### 19. 组合数据集：`merge` 和 `join`

- 关系代数
- 连接的类别
  - 一对一连接
  - 多对一连接
  - 多对多连接
- 合并键的指定
  - `on` 关键字
  - `left_on` 和 `right_on` 关键字
  - `left_index` 和 `right_index` 关键字
- 指定连接的集合运算
- 重叠的列名：`suffixes` 关键字
- 示例：美国各州数据

### 20. 聚合和分组

- 行星数据
- Pandas 中的简单聚合
- `groupby`：拆分、应用、合并
  - 拆分、应用、合并
  - GroupBy 对象
  - 聚合、过滤、转换、应用
- 指定拆分键
- 分组示例

### 21. 数据透视表

- 数据透视表的动机
- 手动创建数据透视表
- 数据透视表语法
- 多级数据透视表
- 其他数据透视表选项
- 示例：出生率数据

### 22. 向量化字符串操作

- 介绍 Pandas 字符串操作
- Pandas 字符串方法表
  - 类似 Python 字符串的方法
  - 使用正则表达式的方法
  - 其他方法
- 示例：食谱数据库
  - 简单的食谱推荐器
  - 深入探索食谱

### 23. 处理时间序列

- Python 中的日期和时间
  - 原生 Python 日期和时间：`datetime` 和 `dateutil`
  - 时间的类型化数组：NumPy 的 `datetime64`
  - Pandas 中的日期和时间：两全其美
- Pandas 时间序列：按时间索引
  - Pandas 时间序列数据结构
  - 规则序列：`pd.date_range`
  - 频率和偏移
- 重采样、移位和窗口
  - 重采样和频率转换
  - 时间移位
  - 滚动窗口
- 示例：可视化西雅图自行车流量
  - 可视化数据
  - 深入挖掘数据

### 24. 高性能 Pandas：`eval` 和 `query`

- `query` 和 `eval` 的动机：复合表达式
- `pandas.eval` 用于高效操作
- `DataFrame.eval` 用于按列操作
  - `DataFrame.eval` 中的赋值
  - `DataFrame.eval` 中的局部变量
- `DataFrame.query` 方法
- 性能：何时使用这些函数
- 更多资源

## 第四部分：使用 Matplotlib 进行可视化

### 25. Matplotlib 通用技巧

- 导入 Matplotlib
- 设置样式
- 显示还是不显示？如何显示你的绘图
- 从脚本绘图
- 从 IPython Shell 绘图
- 从 Jupyter Notebook 绘图
- 将图形保存到文件
- 两种接口，一种价格

### 26. 简单线图

- 调整绘图：线条颜色和样式
- 调整绘图：坐标轴限制
- 标记绘图
- Matplotlib 的陷阱

### 27. 简单散点图

- 使用 `plt.plot` 绘制散点图
- 使用 `plt.scatter` 绘制散点图
- `plot` 与 `scatter`：关于效率的说明
- 可视化不确定性
  - 基本误差线
  - 连续误差

### 28. 密度和等高线图

- 可视化三维函数
- 直方图、分箱和密度
- 二维直方图和分箱
  - `plt.hist2d`：二维直方图
  - `plt.hexbin`：六边形分箱
- 核密度估计

### 29. 自定义图例

- 为图例选择元素
- 点大小的图例
- 多个图例

### 30. 自定义颜色条

- 自定义颜色条
  - 选择颜色映射
  - 颜色限制和扩展
  - 离散颜色条
- 示例：手写数字

### 31. 多子图

- `plt.axes`：手动创建子图
- `plt.subplot`：简单网格子图
- `plt.subplots`：一次性创建整个网格
- `plt.GridSpec`：更复杂的排列

### 32. 文本和注释

- 示例：假期对美国出生率的影响
- 变换和文本位置
- 箭头和注释

### 33. 自定义刻度

- 主刻度和次刻度
- 隐藏刻度或标签
- 减少或增加刻度数量
- 花式刻度格式
- 格式化器和定位器总结

### 34. 自定义 Matplotlib：配置和样式表

- 手动绘图自定义
- 更改默认值：`rcParams`
- 样式表
  - 默认样式
  - FiveThirtyEight 样式
  - ggplot 样式
  - Bayesian Methods for Hackers 样式
  - 深色背景样式
  - 灰度样式
  - Seaborn 样式

### 35. Matplotlib 中的三维绘图

- 三维点和线
- 三维等高线图
- 线框图和曲面图
- 曲面三角剖分
- 示例：可视化莫比乌斯带

### 36. 使用 Seaborn 进行可视化

- 探索 Seaborn 绘图
  - 直方图、KDE 和密度
  - 成对图
  - 分面直方图
- 分类图
  - 联合分布
  - 条形图
- 示例：探索马拉松完赛时间
- 更多资源
- 其他 Python 可视化库

## 第五部分 机器学习

37. 什么是机器学习？ 355

- 机器学习的分类 355
- 机器学习应用的定性示例 356
- 分类：预测离散标签 356
- 回归：预测连续标签 359
- 聚类：推断无标签数据的标签 363
- 降维：推断无标签数据的结构 364
- 总结 366

38. Scikit-Learn 简介 367

- Scikit-Learn 中的数据表示 367
- 特征矩阵 368
- 目标数组 368
- 估计器 API 370
- API 基础 371
- 监督学习示例：简单线性回归 372
- 监督学习示例：鸢尾花分类 375
- 无监督学习示例：鸢尾花降维 376
- 无监督学习示例：鸢尾花聚类 377
- 应用：探索手写数字 378
- 加载和可视化数字数据 378
- 无监督学习示例：降维 380
- 数字分类 381
- 总结 383

39. 超参数与模型验证 384

- 思考模型验证 384
- 错误的模型验证方式 385
- 正确的模型验证方式：留出集 385
- 通过交叉验证进行模型验证 386
- 选择最佳模型 388
- 偏差-方差权衡 389
- Scikit-Learn 中的验证曲线 391
- 学习曲线 395
- 实践中的验证：网格搜索 400
- 总结 401

40. 特征工程 402

- 分类特征 402
- 文本特征 404
- 图像特征 405
- 派生特征 405
- 缺失数据的插补 408
- 特征管道 409

### 41. 深入理解：朴素贝叶斯分类

- 贝叶斯分类 410
- 高斯朴素贝叶斯 411
- 多项式朴素贝叶斯 414
  - 示例：文本分类 414
- 何时使用朴素贝叶斯 417

### 42. 深入理解：线性回归

- 简单线性回归 419
- 基函数回归 422
  - 多项式基函数 422
  - 高斯基函数 424
- 正则化 425
  - 岭回归（L2 正则化） 427
  - Lasso 回归（L1 正则化） 428
- 示例：预测自行车流量 429

### 43. 深入理解：支持向量机

- 支持向量机的动机 435
- 支持向量机：最大化间隔 437
  - 拟合支持向量机 438
  - 超越线性边界：核支持向量机 441
  - 调优支持向量机：软化间隔 444
- 示例：人脸识别 445
- 总结 450

### 44. 深入理解：决策树与随机森林

- 随机森林的动机：决策树 451
  - 创建决策树 452
  - 决策树与过拟合 455
- 估计器的集成：随机森林 456
- 随机森林回归 458
- 示例：使用随机森林进行数字分类 459
- 总结 462

45. 深入理解：主成分分析 463

- 主成分分析简介 463
  - 作为降维方法的 PCA 466
  - 用于可视化的 PCA：手写数字 467
  - 成分意味着什么？ 469
  - 选择成分数量 470
- 作为噪声过滤的 PCA 471
- 示例：特征脸 473
- 总结 476

46. 深入理解：流形学习 477

- 流形学习：“HELLO” 478
- 多维缩放 479
  - 作为流形学习的 MDS 482
  - 非线性嵌入：MDS 失效之处 484
- 非线性流形：局部线性嵌入 486
- 关于流形方法的一些思考 488
- 示例：人脸上的 Isomap 489
- 示例：可视化数字中的结构 493

47. 深入理解：k-Means 聚类 496

- k-Means 简介 496
- 期望最大化 498
- 示例 504
  - 示例 1：数字上的 k-Means 504
  - 示例 2：用于颜色压缩的 k-Means 507

48. 深入理解：高斯混合模型 512

- 高斯混合模型的动机：k-Means 的弱点 512
- 推广 E-M：高斯混合模型 516
- 选择协方差类型 520
- 作为密度估计的高斯混合模型 520
- 示例：使用 GMM 生成新数据 524

49. 深入理解：核密度估计 528

- 核密度估计的动机：直方图 528
- 实践中的核密度估计 533
- 通过交叉验证选择带宽 535
- 示例：不那么朴素的贝叶斯 535
  - 自定义估计器剖析 537
  - 使用我们的自定义估计器 539

50. 应用：人脸检测管道 541

- HOG 特征 542
- HOG 实战：一个简单的人脸检测器 543
  1. 获取一组正训练样本 543
  2. 获取一组负训练样本 543
  3. 合并集合并提取 HOG 特征 545
  4. 训练支持向量机 546
  5. 在新图像中查找人脸 546
- 注意事项与改进 548
- 更多机器学习资源 550

索引 551

## 前言

### 什么是数据科学？

这是一本关于使用 Python 进行数据科学的书，这立刻引出了一个问题：什么是*数据科学*？这是一个出奇难以精确定义的术语，尤其是考虑到它已经变得如此普遍。直言不讳的批评者们各执一词，有人认为它是一个多余的标签（毕竟，哪门科学不涉及数据？），也有人认为它只是一个简单的流行语，仅仅是为了给简历增色和吸引过度热情的技术招聘人员的眼球。

在我看来，这些批评忽略了一些重要的东西。数据科学，尽管其表面充斥着炒作，但它或许是我们对这一跨学科技能集合的最佳标签，这些技能在工业和学术界的许多应用中正变得日益重要。这个*跨学科*的部分是关键：在我看来，数据科学现有的最佳定义体现在 Drew Conway 的数据科学维恩图中，该图于 2010 年 9 月首次发表在他的博客上（图 P-1）。

虽然图中的一些交集标签有点戏谑的意味，但这个图捕捉到了我认为人们所说的“数据科学”的本质：它本质上是一门跨学科的学科。数据科学包含三个不同且重叠的领域：*统计学家*的技能，他们知道如何建模和总结数据集（这些数据集正变得越来越大）；*计算机科学家*的技能，他们能够设计和使用算法来高效地存储、处理和可视化这些数据；以及*领域专业知识*——我们可以将其视为某个学科的“经典”训练——这对于提出正确的问题并将答案置于上下文中都是必要的。

考虑到这一点，我鼓励你不要将数据科学视为一个需要学习的新知识领域，而是将其视为一套可以在你当前专业领域内应用的新技能。无论你是在报告选举结果、预测股票回报、优化在线广告点击率、识别显微镜照片中的微生物、寻找新的天体类别，还是在任何其他领域处理数据，本书的目标都是赋予你针对所选主题领域提出和回答新问题的能力。

![](img/58a4eafa216fc6eb4342ecab236a2d16_21_0.png)

图 P-1. Drew Conway 的数据科学维恩图（来源：Drew Conway，经许可使用）

### 本书适合谁？

在我于华盛顿大学以及各种技术会议和聚会上的教学中，我听到的最常见问题之一是：“我应该如何学习 Python？”提问者通常是具有技术背景的学生、开发者或研究人员，他们通常已经具备了编写代码和使用计算与数值工具的扎实基础。这些人大多不是想学习 Python 本身，而是想学习这门语言，目的是将其作为数据密集型和计算科学的工具。虽然网上有大量针对这类受众的视频、博客文章和教程，但我一直对这个问题缺乏一个单一的好答案感到沮丧；正是这一点激发了我写这本书的灵感。

本书并非旨在作为 Python 或通用编程的入门；我假设读者熟悉 Python 语言，包括定义函数、赋值变量、调用对象方法、控制程序流程以及其他基本任务。相反，它旨在帮助 Python 用户学习使用 Python 的数据科学栈——如下一节提到的库及相关工具——来有效地存储、操作和从数据中获取洞察。

### 为什么选择 Python？

在过去的几十年里，Python 已经成为科学计算任务（包括大型数据集的分析和可视化）的一流工具。这或许会让 Python 语言的早期支持者感到意外：该语言本身并非专门为数据分析或科学计算而设计。Python 在数据科学领域的实用性主要源于庞大且活跃的第三方软件包生态系统：用于操作同质数组数据的 *NumPy*，用于操作异构和带标签数据的 *Pandas*，用于常见科学计算任务的 *SciPy*，用于生成出版级质量可视化的 *Matplotlib*，用于交互式执行和共享代码的 *IPython*，用于机器学习的 *Scikit-Learn*，以及许多将在后续页面中提到的其他工具。

如果您正在寻找一本关于 Python 语言本身的指南，我建议您参考本书的姊妹项目 *《Python 快速入门》*。这份简短的报告介绍了 Python 语言的基本特性，面向已经熟悉一种或多种其他编程语言的数据科学家。

### 本书大纲

本书的每个编号部分都专注于一个特定的软件包或工具，它们共同构成了 Python 数据科学故事的基础，并被分解为简短的独立章节，每个章节讨论一个概念：

- 第一部分，“Jupyter：超越普通 Python”介绍了 IPython 和 Jupyter。这些软件包提供了许多使用 Python 的数据科学家工作的计算环境。
- 第二部分，“NumPy 入门”专注于 NumPy 库，它提供了 `ndarray`，用于在 Python 中高效存储和操作密集数据数组。
- 第三部分，“使用 Pandas 进行数据操作”介绍了 Pandas 库，它提供了 `DataFrame`，用于在 Python 中高效存储和操作带标签/列式数据。
- 第四部分，“使用 Matplotlib 进行可视化”专注于 Matplotlib，这是一个在 Python 中提供灵活数据可视化功能的库。
- 第五部分，“机器学习”专注于 Scikit-Learn 库，它提供了最重要且成熟的机器学习算法的高效、简洁的 Python 实现。

PyData 的世界无疑远不止这六个软件包，而且它每天都在增长。考虑到这一点，我在本书中始终尽力提供对其他有趣工作、项目和软件包的参考，这些都在推动 Python 所能实现的边界。尽管如此，我所关注的软件包目前对于 Python 数据科学领域的许多工作至关重要，即使生态系统在其周围持续发展，我预计它们仍将保持重要性。

### 安装注意事项

安装 Python 和支持科学计算的库套件非常简单。本节将概述设置计算机时需要注意的一些事项。

虽然有多种安装 Python 的方法，但我建议在数据科学中使用的是 Anaconda 发行版，无论您使用 Windows、Linux 还是 macOS，其工作方式都类似。Anaconda 发行版有两种形式：

- **Miniconda** 提供 Python 解释器本身，以及一个名为 *conda* 的命令行工具，它作为一个面向 Python 包的跨平台包管理器，其精神类似于 Linux 用户可能熟悉的 apt 或 yum 工具。
- **Anaconda** 包含 Python 和 conda，并且还捆绑了一套其他预装的、面向科学计算的软件包。由于这个捆绑包的大小，预计安装将占用数 GB 的磁盘空间。

Anaconda 中包含的任何软件包也可以手动安装在 Miniconda 之上；因此，我建议从 Miniconda 开始。

要开始，请下载并安装 Miniconda 包——确保选择 Python 3 版本——然后安装本书中使用的核心软件包：

```
[~]$ conda install numpy pandas scikit-learn matplotlib seaborn jupyter
```

在整本书中，我们还将使用 Python 科学生态系统中的其他更专业的工具；安装通常就像输入 **conda install 包名** 一样简单。如果您遇到默认 conda 频道中不可用的软件包，请务必查看 *conda-forge*，这是一个广泛、社区驱动的 conda 软件包仓库。

有关 conda 的更多信息，包括有关创建和使用 conda 环境的信息（我*强烈*推荐），请参阅 [conda 的在线文档](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html)。

### 本书中使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

等宽字体
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**
显示用户应按字面意思输入的命令或其他文本。

*等宽斜体*
显示应替换为用户提供的值或由上下文确定的值的文本。

![](img/58a4eafa216fc6eb4342ecab236a2d16_24_0.png)

此元素表示一般性说明。

### 使用代码示例

补充材料（代码示例、图表等）可从 http://github.com/jakevdp/PythonDataScienceHandbook 下载。

如果您对使用代码示例有技术问题或遇到问题，请发送电子邮件至 bookquestions@oreilly.com。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制代码的大部分，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 书籍中的示例确实需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中的大量示例代码纳入产品文档确实需要许可。

我们感谢但通常不要求署名。署名通常包括标题、作者、出版商和 ISBN。例如：“*Python Data Science Handbook*，第 2 版，作者 Jake VanderPlas (O’Reilly)。版权所有 2023 Jake VanderPlas，978-1-098-12122-8。”

如果您觉得您对代码示例的使用超出了合理使用或上述许可的范围，请随时通过 *permissions@oreilly.com* 联系我们。

### O'Reilly 在线学习

![](img/58a4eafa216fc6eb4342ecab236a2d16_25_0.png)

40 多年来，*O’Reilly Media* 一直提供技术和业务培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频。更多信息，请访问 *https://oreilly.com*。

### 如何联系我们

请将有关本书的意见和问题寄给出版商：

- O’Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-998-9938（美国或加拿大）
707-829-0515（国际或本地）
707-829-0104（传真）

我们为本书设有一个网页，上面列出了勘误、示例和任何其他信息。您可以通过 *https://oreil.ly/python-data-science-handbook* 访问此页面。

发送电子邮件至 *bookquestions@oreilly.com* 评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 *https://oreilly.com*。

在 LinkedIn 上找到我们：*https://linkedin.com/company/oreilly-media*。

在 Twitter 上关注我们：*https://twitter.com/oreillymedia*。

在 YouTube 上观看我们：*https://youtube.com/oreillymedia*。

## 第一部分

### Jupyter：超越普通 Python

Python 的开发环境有很多选择，我经常被问到自己工作中使用哪一个。我的回答有时会让人惊讶：我偏好的环境是 IPython 加上一个文本编辑器（根据我的心情，我使用 Emacs 或 VSCode）。Jupyter 起源于 IPython shell，它由 Fernando Perez 于 2001 年创建，作为一个增强的 Python 解释器，此后发展成为一个旨在提供 Perez 所说的“覆盖研究计算整个生命周期的工具”的项目。如果 Python 是我们数据科学任务的引擎，那么你可以将 Jupyter 视为交互式控制面板。

Jupyter 不仅是 Python 一个有用的交互式接口，还为该语言提供了一些有用的语法补充；我们将在这里介绍其中最有用的补充。Jupyter 项目提供的最熟悉的界面可能是 Jupyter Notebook，一个基于浏览器的环境，对于开发、协作、共享甚至发布数据科学结果都很有用。作为笔记本格式有用性的一个例子，看看你正在阅读的这一页就足够了：本书的整个手稿都是作为一组 Jupyter notebooks 编写的。

本书的这一部分将首先介绍一些对数据科学实践有用的 Jupyter 和 IPython 功能，特别关注它们在 Python 标准功能之外提供的语法。接下来，我们将更深入地探讨一些更有用的*魔法命令*，这些命令可以加速创建和使用数据科学代码的常见任务。最后，我们将介绍笔记本的一些特性，这些特性使其对于理解数据和共享结果非常有用。

## 第一章
在 IPython 和 Jupyter 中入门

在为数据科学编写 Python 代码时，我通常在三种工作模式之间切换：我使用 IPython shell 尝试简短的命令序列，使用 Jupyter Notebook 进行更长的交互式分析以及与他人共享内容，以及使用像 Emacs 或 VSCode 这样的交互式开发环境（IDE）来创建可重用的 Python 包。本章重点介绍前两种模式：IPython shell 和 Jupyter Notebook。使用 IDE 进行软件开发是数据科学家工具箱中的重要第三种工具，但我们这里不会直接讨论它。

### 启动 IPython Shell

本部分的文本，就像本书的大部分内容一样，不是设计来被动吸收的。我建议你在阅读时，跟随并尝试我们介绍的工具和语法：通过这样做建立的肌肉记忆将比仅仅阅读它有用得多。首先通过在命令行输入 `ipython` 来启动 IPython 解释器；或者，如果你安装了像 Anaconda 或 EPD 这样的发行版，可能会有一个特定于你系统的启动器。

一旦你这样做，你应该会看到如下提示符：

```
Python 3.9.2 (v3.9.2:1a79785e3e, Feb 19 2021, 09:06:10)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.21.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```

有了这个，你就可以开始跟随操作了。

### 启动 Jupyter Notebook

Jupyter Notebook 是 IPython shell 的基于浏览器的图形界面，并在其基础上构建了丰富的动态显示功能。除了执行 Python/IPython 语句外，笔记本还允许用户包含格式化文本、静态和动态可视化、数学方程、JavaScript 小部件等等。此外，这些文档可以保存为其他人可以在自己的系统上打开并执行代码的方式。

虽然你将通过网络浏览器窗口查看和编辑 Jupyter notebooks，但它们必须连接到一个正在运行的 Python 进程才能执行代码。你可以通过在系统 shell 中运行以下命令来启动这个过程（称为“内核”）：

```
$ jupyter lab
```

此命令将启动一个本地 Web 服务器，你的浏览器将可以看到它。它会立即输出一个日志，显示它正在做什么；该日志将如下所示：

```
$ jupyter lab
[ServerApp] Serving notebooks from local directory: /Users/jakevdp/PythonDataScienceHandbook
[ServerApp] Jupyter Server 1.4.1 is running at:
[ServerApp] http://localhost:8888/lab?token=dd852649
[ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
```

发出命令后，你的默认浏览器应自动打开并导航到列出的本地 URL；确切的地址将取决于你的系统。如果浏览器没有自动打开，你可以打开一个窗口并手动打开此地址（在此示例中为 http://localhost:8888/lab/）。

### IPython 中的帮助和文档

如果你在本章中没有阅读其他部分，请阅读这一部分：我发现这里讨论的工具是 IPython 对我日常工作流程最具变革性的贡献。

当一个懂技术的人被要求帮助朋友、家人或同事解决计算机问题时，大多数时候这与其说是知道答案，不如说是知道如何快速找到未知的答案。在数据科学中也是如此：可搜索的网络资源，如在线文档、邮件列表讨论和 Stack Overflow 答案，包含大量信息，甚至（尤其是？）关于你之前发现自己搜索过的主题。成为一名有效的数据科学实践者，与其说是记住每种可能情况应该使用的工具或命令，不如说是学会有效地找到你不知道的信息，无论是通过网络搜索引擎还是其他方式。

IPython/Jupyter 最有用的功能之一是缩短用户与能够帮助他们有效工作的文档和搜索之间的差距。虽然网络搜索在回答复杂问题方面仍然发挥作用，但仅通过 IPython 就可以找到大量惊人的信息。IPython 可以在几次按键内帮助回答的一些问题示例包括：

- 我如何调用这个函数？它有哪些参数和选项？
- 这个 Python 对象的源代码是什么样的？
- 我导入的这个包里有什么？
- 这个对象有哪些属性或方法？

在这里，我们将讨论 IPython shell 和 Jupyter Notebook 中提供的快速访问这些信息的工具，即用于探索文档的 `?` 字符，用于探索源代码的 `??` 字符，以及用于自动补全的 Tab 键。

### 使用 ? 访问文档

Python 语言及其数据科学生态系统是以用户为中心构建的，其中很大一部分是文档访问。每个 Python 对象都包含一个对字符串的引用，称为 *docstring*，在大多数情况下，它将包含对象的简要摘要以及如何使用它。Python 有一个内置的 `help` 函数，可以访问此信息并打印结果。例如，要查看内置 `len` 函数的文档，你可以执行以下操作：

```
In [1]: help(len)
Help on built-in function len in module builtins:

len(obj, /)
    Return the number of items in a container.
```

根据你的解释器，此信息可能显示为内联文本或在单独的弹出窗口中。

因为查找对象的帮助如此常见且有用，IPython 和 Jupyter 引入了 `?` 字符作为访问此文档和其他相关信息的简写：

```
In [2]: len?
Signature: len(obj, /)
Docstring: Return the number of items in a container.
Type:      builtin_function_or_method
```

这种表示法几乎适用于任何东西，包括对象方法：

```
In [3]: L = [1, 2, 3]
In [4]: L.insert?
Signature: L.insert(index, object, /)
Docstring: Insert object before index.
Type:      builtin_function_or_method
```

甚至对象本身，带有其类型的文档：

```
In [5]: L?
Type:        list
String form: [1, 2, 3]
Length:      3
Docstring:
Built-in mutable sequence.

If no argument is given, the constructor creates a new empty list.
The argument must be an iterable if specified.
```

重要的是，这甚至适用于你自己创建的函数或其他对象！
这里我们将定义一个带有 docstring 的小函数：

```
In [6]: def square(a):
    ....:     """Return the square of a."""
    ....:     return a ** 2
    ....:
```

请注意，要为我们的函数创建 docstring，我们只需在第一行放置一个字符串字面量。因为 docstring 通常是多行的，按照惯例我们使用 Python 的三引号表示法来表示多行字符串。

现在我们将使用 ? 来查找这个 docstring：

```
In [7]: square?
Signature: square(a)
Docstring: Return the square of a.
File:      <ipython-input-6>
Type:      function
```

通过 docstring 快速访问文档是你应该养成始终在编写的代码中添加此类内联文档习惯的原因之一。

### 使用 ?? 访问源代码

因为 Python 语言非常易于阅读，通常可以通过阅读你好奇的对象的源代码来获得更深层次的见解。IPython 和 Jupyter 使用双问号（??）提供了访问源代码的快捷方式：

```
In [8]: square??
Signature: square(a)
Source:
def square(a):
```

### 使用 Tab 补全探索模块

另一个有用的界面是使用 Tab 键进行自动补全和探索对象、模块及命名空间的内容。在接下来的示例中，我将使用 <TAB> 来表示何时应按下 Tab 键。

#### 对象内容的 Tab 补全

每个 Python 对象都有与之关联的各种属性和方法。就像之前提到的 help 函数一样，Python 有一个内置的 dir 函数可以返回这些属性和方法的列表，但 Tab 补全界面在实际使用中要方便得多。要查看对象所有可用属性的列表，你可以输入对象名称，后跟一个句点（.）字符和 Tab 键：

```
In [10]: L.<TAB>
        append() count    insert   reverse
        clear    extend   pop      sort
        copy     index    remove
```

要缩小列表范围，你可以输入名称的首字符或几个字符，Tab 键会找到匹配的属性和方法：

```
In [10]: L.c<TAB>
        clear() count()
        copy()

In [10]: L.co<TAB>
        copy()   count()
```

如果只有一个选项，按下 Tab 键会为你补全该行。例如，以下内容将立即被替换为 L.count：

```
In [10]: L.cou<TAB>
```

虽然 Python 没有严格强制区分公共/外部属性和私有/内部属性，但按照惯例，前导下划线用于表示后者。为了清晰起见，这些私有方法和特殊方法默认情况下会从列表中省略，但可以通过显式输入下划线来列出它们：

```
In [10]: L._<TAB>
        __add__          __delattr__     __eq__
        __class__        __delitem__     __format__()
        __class_getitem__() __dir__()     __ge__
        __contains__     __doc__         __getattribute__
```

为简洁起见，我只显示了输出的前几列。其中大部分是 Python 的特殊双下划线方法（通常昵称为“dunder”方法）。

#### 导入时的 Tab 补全

Tab 补全在从包导入对象时也很有用。这里我们将用它来查找 itertools 包中所有以 co 开头的可能导入：

```
In [10]: from itertools import co<TAB>
        combinations()          compress()
        combinations_with_replacement() count()
```

同样，你可以使用 Tab 补全来查看你的系统上有哪些可用的导入（这会根据你的 Python 会话可见的第三方脚本和模块而变化）：

```
In [10]: import <TAB>
        abc                 anyio
        activate_this       appdirs
        aifc                appnope
        antigravity         argon2
```

```
In [10]: import h<TAB>
        hashlib html
        heapq   http
        hmac
```

#### 超越 Tab 补全：通配符匹配

如果你知道要查找的对象或属性名称的前几个字符，Tab 补全很有用，但如果你想匹配名称中间或末尾的字符，它就没什么帮助了。对于这种用例，IPython 和 Jupyter 提供了一种使用 * 字符进行名称通配符匹配的方法。

例如，我们可以用它来列出命名空间中每个名称以 Warning 结尾的对象：

```
In [10]: *Warning?
BytesWarning              RuntimeWarning
DeprecationWarning        SyntaxWarning
FutureWarning             UnicodeWarning
ImportWarning             UserWarning
PendingDeprecationWarning Warning
ResourceWarning
```

注意，* 字符匹配任何字符串，包括空字符串。

同样，假设我们正在查找一个名称中包含 find 这个词的字符串方法。我们可以这样搜索：

```
In [11]: str.*find*?
str.find
str.rfind
```

我发现这种灵活的通配符搜索在熟悉新包或重新熟悉一个熟悉的包时，对于查找特定命令很有用。

### IPython Shell 中的键盘快捷键

如果你在电脑上花过任何时间，你可能已经在工作流程中发现了键盘快捷键的用处。最熟悉的可能是 Cmd-c 和 Cmd-v（或 Ctrl-c 和 Ctrl-v），用于在各种程序和系统中复制和粘贴。高级用户往往更进一步：像 Emacs、Vim 等流行的文本编辑器通过复杂的按键组合为用户提供了令人难以置信的各种操作。

IPython shell 没有做到这一步，但它确实提供了一些键盘快捷键，以便在输入命令时快速导航。虽然其中一些快捷键在基于浏览器的 notebook 中也有效，但本节主要讨论 IPython shell 中的快捷键。

一旦你习惯了这些快捷键，它们对于在不将手从“主”键盘位置移开的情况下快速执行某些命令非常有用。如果你是 Emacs 用户或有使用 Linux 风格 shell 的经验，以下内容会非常熟悉。我将把这些快捷键分为几类：*导航快捷键*、*文本输入快捷键*、*命令历史快捷键*和*杂项快捷键*。

#### 导航快捷键

虽然使用左右箭头键在行中前后移动是显而易见的，但还有其他选项不需要将手从“主”键盘位置移开：

| 按键 | 操作 |
|---|---|
| Ctrl-a | 将光标移动到行首 |
| Ctrl-e | 将光标移动到行尾 |
| Ctrl-b 或左箭头键 | 将光标向后移动一个字符 |
| Ctrl-f 或右箭头键 | 将光标向前移动一个字符 |

#### 文本输入快捷键

虽然每个人都熟悉使用 Backspace 键删除前一个字符，但够到该键通常需要一些轻微的手指动作，而且一次只能删除一个字符。在 IPython 中，有几个快捷键可以删除你正在输入的文本的某些部分；其中最直接有用的是删除整行文本的命令。如果你发现自己使用 Ctrl-b 和 Ctrl-d 的组合而不是去按 Backspace 来删除前一个字符，你就知道这些快捷键已经成为你的第二天性了！

| 按键 | 操作 |
|---|---|
| Backspace 键 | 删除行中的前一个字符 |
| Ctrl-d | 删除行中的下一个字符 |
| Ctrl-k | 剪切从光标到行尾的文本 |
| Ctrl-u | 剪切从行首到光标处的文本 |
| Ctrl-y | 拉取（即粘贴）之前剪切的文本 |
| Ctrl-t | 转置（即交换）前两个字符 |

#### 命令历史快捷键

也许这里讨论的最有影响力的快捷键是 IPython 提供的用于导航命令历史的快捷键。这个命令历史超出了你当前的 IPython 会话：你的整个命令历史都存储在你的 IPython 配置目录中的一个 SQLite 数据库中。

访问以前命令的最直接方法是使用上下箭头键逐步浏览历史记录，但也有其他选项：

| 按键 | 操作 |
|---|---|
| Ctrl-p（或上箭头键） | 访问历史记录中的上一个命令 |
| Ctrl-n（或下箭头键） | 访问历史记录中的下一个命令 |
| Ctrl-r | 反向搜索命令历史记录 |

反向搜索选项可能特别有用。回想一下，我们之前定义了一个名为 square 的函数。让我们在一个新的 IPython shell 中反向搜索我们的 Python 历史记录，再次找到这个定义。当你在 IPython 终端中按下 Ctrl-r 时，你会看到以下提示：

```
In [1]:
(reverse-i-search)`'':
```

如果你在此提示符处开始输入字符，IPython 将自动填充最近匹配这些字符的命令（如果有的话）：

```
In [1]:
(reverse-i-search)`sqa': square??
```

在任何时候，你都可以添加更多字符来细化搜索，或者再次按 Ctrl-r 以进一步搜索匹配查询的另一个命令。如果你之前跟着操作了，再按两次 Ctrl-r 会得到：

```
In [1]:
(reverse-i-search)`sqa': def square(a):
    """Return the square of a"""
    return a ** 2
```

一旦找到你要找的命令，按 Return 键，搜索就会结束。然后你可以使用检索到的命令并继续你的会话：

```
In [1]: def square(a):
    """Return the square of a"""
    return a ** 2

In [2]: square(2)
Out[2]: 4
```

请注意，你可以使用 Ctrl-p/Ctrl-n 或上下箭头键以类似的方式搜索你的历史记录，但只能匹配行首的字符。也就是说，如果你输入 **def** 然后按 Ctrl-p，它会找到你的历史记录中以字符 def 开头的最近命令（如果有的话）。

### 杂项快捷键

最后，还有一些杂项快捷键不属于前面任何类别，但了解它们仍然很有用：

| 按键 | 功能 |
| :--- | :--- |
| Ctrl-l | 清除终端屏幕 |
| Ctrl-c | 中断当前 Python 命令 |
| Ctrl-d | 退出 IPython 会话 |

特别是 Ctrl-c 快捷键，在你不慎启动了一个非常耗时的任务时会很有用。

虽然这里讨论的一些快捷键起初可能看起来有点晦涩，但通过练习它们很快就会变得自动化。一旦你形成了肌肉记忆，我敢说你甚至会希望在其他环境中也能使用它们。

## 第 2 章
增强的交互功能

IPython 和 Jupyter 的强大之处很大程度上在于它们提供的额外交互工具。本章将介绍其中一些工具，包括所谓的魔法命令、用于探索输入输出历史的工具，以及与 shell 交互的工具。

### IPython 魔法命令

上一章展示了 IPython 如何让你高效且交互式地使用和探索 Python。这里我们将开始讨论 IPython 在标准 Python 语法之上添加的一些增强功能。这些在 IPython 中被称为 *魔法命令*，并以 % 字符为前缀。这些魔法命令旨在简洁地解决标准数据分析中的各种常见问题。魔法命令有两种类型：*行魔法*，以单个 % 为前缀，作用于单行输入；以及 *单元格魔法*，以双 %% 为前缀，作用于多行输入。我将在这里演示和讨论几个简短的例子，并在后面更详细地讨论几个有用的魔法命令。

### 运行外部代码：%run

当你开始开发更广泛的代码时，你可能会发现自己在 IPython 中进行交互式探索，同时使用文本编辑器存储想要重用的代码。与其在新窗口中运行这些代码，不如在 IPython 会话中运行它会更方便。这可以通过 %run 魔法命令来完成。

例如，假设你创建了一个 *myscript.py* 文件，内容如下：

```
# file: myscript.py

def square(x):
    """square a number"""
    return x ** 2

for N in range(1, 4):
    print(f"{N} squared is {square(N)}")
```

你可以从 IPython 会话中这样执行它：

```
In [1]: %run myscript.py
1 squared is 1
2 squared is 4
3 squared is 9
```

还要注意，在运行此脚本后，其中定义的任何函数都可在你的 IPython 会话中使用：

```
In [2]: square(5)
Out[2]: 25
```

有几个选项可以微调代码的运行方式；你可以通过在 IPython 解释器中输入 **%run?** 来查看文档。

### 计时代码执行：%timeit

另一个有用的魔法函数示例是 %timeit，它将自动确定其后单行 Python 语句的执行时间。例如，我们可能想检查列表推导式的性能：

```
In [3]: %timeit L = [n ** 2 for n in range(1000)]
430 µs ± 3.21 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

%timeit 的好处在于，对于短命令，它会自动执行多次运行以获得更稳健的结果。对于多行语句，添加第二个 % 符号会将其转换为单元格魔法，可以处理多行输入。例如，这是使用 for 循环的等效构造：

```
In [4]: %%timeit
   ...: L = []
   ...: for n in range(1000):
   ...:     L.append(n ** 2)
   ...:
484 µs ± 5.67 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

我们可以立即看到，在这种情况下，列表推导式比等效的 for 循环构造快约 10%。我们将在第 26 页的“分析和计时代码”中探讨 %timeit 和其他计时和分析代码的方法。

### 获取魔法函数的帮助：?、%magic 和 %lsmagic

与普通 Python 函数一样，IPython 魔法函数也有文档字符串，这些有用的文档可以通过标准方式访问。因此，例如，要阅读 %timeit 魔法函数的文档，只需输入：

```
In [5]: %timeit?
```

其他函数的文档可以类似地访问。要获取可用魔法函数的通用描述（包括一些示例），你可以输入：

```
In [6]: %magic
```

要快速简单地列出所有可用的魔法函数，请输入：

```
In [7]: %lsmagic
```

最后，我要提到，如果你愿意，定义自己的魔法函数是相当简单的。我不会在这里讨论，但如果你感兴趣，请参阅第 31 页“更多 IPython 资源”中列出的参考资料。

### 输入和输出历史

之前你看到 IPython shell 允许你使用向上和向下箭头键（或等效的 Ctrl-p/Ctrl-n 快捷键）访问以前的命令。此外，在 shell 和笔记本中，IPython 提供了几种获取以前命令输出以及命令本身字符串版本的方法。我们将在这里探讨这些。

### IPython 的 In 和 Out 对象

到现在，我想你已经熟悉了 IPython 使用的 In [1]:/Out[1]: 风格的提示符。但事实证明，这些不仅仅是漂亮的装饰：它们提供了如何在当前会话中访问以前输入和输出的线索。假设我们启动一个如下所示的会话：

```
In [1]: import math

In [2]: math.sin(2)
Out[2]: 0.9092974268256817

In [3]: math.cos(2)
Out[3]: -0.4161468365471424
```

我们导入了内置的 math 包，然后计算了数字 2 的正弦和余弦。这些输入和输出在 shell 中以 In/Out 标签显示，但不仅如此——IPython 实际上创建了一些名为 In 和 Out 的 Python 变量，这些变量会自动更新以反映此历史记录：

```
In [4]: In
Out[4]: ['', 'import math', 'math.sin(2)', 'math.cos(2)', 'In']
```

```
In [5]: Out
Out[5]:
{2: 0.9092974268256817,
 3: -0.4161468365471424,
 4: ['', 'import math', 'math.sin(2)', 'math.cos(2)', 'In', 'Out']}
```

In 对象是一个列表，按顺序跟踪命令（列表中的第一个项目是占位符，以便 In [1] 可以引用第一个命令）：

```
In [6]: print(In[1])
import math
```

Out 对象不是列表，而是一个将输入编号映射到其输出（如果有）的字典：

```
In [7]: print(Out[2])
.9092974268256817
```

请注意，并非所有操作都有输出：例如，import 语句和 print 语句不会影响输出。后者可能令人惊讶，但如果你考虑到 print 是一个返回 None 的函数，这就说得通了；为简洁起见，任何返回 None 的命令都不会添加到 Out 中。

当你想与过去的结果交互时，这会很有用。例如，让我们使用先前计算的结果检查 sin(2) ** 2 和 cos(2) ** 2 的和：

```
In [8]: Out[2] ** 2 + Out[3] ** 2
Out[8]: 1.0
```

结果是 1.0，正如我们从著名的三角恒等式中所预期的那样。在这种情况下，使用这些先前的结果可能不是必需的，但如果你执行了一个非常昂贵的计算并忘记将结果分配给变量，它会变得非常方便。

### 下划线快捷键和先前输出

标准 Python shell 只包含一个用于访问先前输出的简单快捷键：变量 _（即单个下划线）会用先前的输出更新。这在 IPython 中也适用：

```
In [9]: print(_)
.0
```

但 IPython 更进一步——你可以使用双下划线访问倒数第二个输出，使用三下划线访问倒数第三个输出（跳过任何没有输出的命令）：

```
In [10]: print(__)
-0.4161468365471424

In [11]: print(___)
.9092974268256817
```

IPython 到此为止：超过三个下划线开始变得有点难数，那时按行号引用输出更容易。

然而，我应该提到另一个快捷键——Out[X] 的简写是 _X（即单个下划线后跟行号）：

```
In [12]: Out[2]
Out[12]: 0.9092974268256817

In [13]: _2
Out[13]: 0.9092974268256817
```

### 抑制输出

有时你可能希望抑制语句的输出（这可能最常见于我们将在第四部分探讨的绘图命令）。或者你正在执行的命令产生了一个你不想存储在输出历史中的结果，也许是为了在其他引用被移除时可以释放它。抑制命令输出的最简单方法是在行尾添加分号：

```
In [14]: math.sin(2) + math.cos(2);
```

结果被静默计算，输出既不显示在屏幕上，也不存储在 Out 字典中：

```
In [15]: 14 in Out
Out[15]: False
```

### 相关魔法命令

要一次访问一批先前的输入，%history 魔法命令非常有用。以下是如何打印前四个输入：

```
In [16]: %history -n 1-3
1: import math
2: math.sin(2)
3: math.cos(2)
```

像往常一样，你可以输入 %history? 获取更多信息和可用选项的描述（有关 ? 功能的详细信息，请参见第 1 章）。其他有用的魔法命令包括 `%rerun`（用于重新执行部分命令历史记录）和 `%save`（用于将部分命令历史记录保存到文件）。

### IPython 与 Shell 命令

在使用标准 Python 解释器进行交互式工作时，一个令人沮丧的问题是需要在多个窗口之间切换，以访问 Python 工具和系统命令行工具。IPython 弥补了这一差距，并为你提供了一种语法，可以直接在 IPython 终端内执行 shell 命令。这个魔法发生在感叹号 `!` 上：出现在行中 `!` 之后的任何内容，都不会由 Python 内核执行，而是由系统命令行执行。

以下讨论假设你使用的是类 Unix 系统，例如 Linux 或 macOS。接下来的一些示例在 Windows 上会失败，因为 Windows 默认使用不同类型的 shell，但如果你使用 *Windows Subsystem for Linux*，这里的示例应该能正确运行。如果你不熟悉 shell 命令，我建议你回顾一下由始终出色的 Software Carpentry Foundation 整理的 *Unix shell 教程*。

### Shell 快速入门

全面介绍使用 shell/终端/命令行超出了本章的范围，但为了初学者，我将在这里提供一个快速介绍。Shell 是一种与计算机进行文本交互的方式。自 1980 年代中期以来，当微软和苹果推出了它们如今无处不在的图形操作系统的第一个版本时，大多数计算机用户通过熟悉的菜单选择和拖放操作与操作系统进行交互。但操作系统在这些图形用户界面出现之前就已存在，主要通过文本输入序列进行控制：在提示符下，用户会输入一个命令，计算机就会执行用户告诉它的操作。这些早期的提示符系统是大多数数据科学家今天仍在使用的 shell 和终端的前身。

不熟悉 shell 的人可能会问，既然许多相同的结果可以通过简单地点击图标和菜单来完成，为什么还要费心使用它呢？shell 用户可能会用另一个问题来回答：当你可以通过打字更轻松地完成事情时，为什么要费力去寻找图标和菜单项呢？虽然这听起来像是典型的技术偏好僵局，但当超越基本任务时，很快就会清楚 shell 提供了对高级任务的更多控制——尽管不可否认，学习曲线可能令人生畏。

举个例子，这是一个 Linux/macOS shell 会话的示例，用户在系统上探索、创建和修改目录和文件（`osx:~ $` 是提示符，`$` 之后的所有内容都是输入的命令；以 `#` 开头的文本仅作为描述，而不是你实际会输入的内容）：

```
osx:~ $ echo "hello world"       # echo 类似于 Python 的 print 函数
hello world

osx:~ $ pwd                       # pwd = 打印工作目录
/home/jake                        # 这是我们当前所在的“路径”

osx:~ $ ls                        # ls = 列出工作目录内容
notebooks  projects

osx:~ $ cd projects/              # cd = 更改目录

osx:projects $ pwd
/home/jake/projects

osx:projects $ ls
datasci_book  mpld3  myproject.txt

osx:projects $ mkdir myproject    # mkdir = 创建新目录

osx:projects $ cd myproject/

osx:myproject $ mv ../myproject.txt ./  # mv = 移动文件。这里我们将文件
                                        # myproject.txt 从上一级目录 (../)
                                        # 移动到当前目录 (./)。

osx:myproject $ ls
myproject.txt
```

请注意，所有这些只是通过输入命令而不是点击图标和菜单来执行熟悉操作（导航目录结构、创建目录、移动文件等）的一种紧凑方式。只需几个命令（`pwd`、`ls`、`cd`、`mkdir` 和 `cp`），你就可以完成许多最常见的文件操作，但当你超越这些基础知识时，shell 方法才真正变得强大。

### IPython 中的 Shell 命令

任何标准的 shell 命令都可以通过在前面加上 `!` 字符直接在 IPython 中使用。例如，`ls`、`pwd` 和 `echo` 命令可以如下运行：

```
In [1]: !ls
myproject.txt

In [2]: !pwd
/home/jake/projects/myproject

In [3]: !echo "printing from the shell"
printing from the shell
```

### 与 Shell 传递值

Shell 命令不仅可以从 IPython 中调用，还可以与 IPython 命名空间进行交互。例如，你可以使用赋值运算符 `=` 将任何 shell 命令的输出保存到 Python 列表中：

```
In [4]: contents = !ls

In [5]: print(contents)
['myproject.txt']

In [6]: directory = !pwd

In [7]: print(directory)
['/Users/jakevdp/notebooks/tmp/myproject']
```

这些结果不是作为列表返回的，而是作为 IPython 中定义的一种特殊的 shell 返回类型：

```
In [8]: type(directory)
IPython.utils.text.SList
```

它看起来和行为都很像 Python 列表，但具有额外的功能，例如 `grep` 和 `fields` 方法，以及 `s`、`n` 和 `p` 属性，允许你以方便的方式搜索、过滤和显示结果。有关这些的更多信息，你可以使用 IPython 的内置帮助功能。

另一个方向的通信——将 Python 变量传递到 shell 中——可以使用 `{varname}` 语法实现：

```
In [9]: message = "hello from Python"

In [10]: !echo {message}
hello from Python
```

花括号中包含变量名，该变量名在 shell 命令中会被替换为变量的内容。

### 与 Shell 相关的魔法命令

如果你尝试使用 IPython 的 shell 命令一段时间，你可能会注意到你不能使用 `!cd` 来导航文件系统：

```
In [11]: !pwd
/home/jake/projects/myproject

In [12]: !cd ..

In [13]: !pwd
/home/jake/projects/myproject
```

原因是 notebook 中的 shell 命令是在一个临时子 shell 中执行的，该子 shell 不会在命令之间保持状态。如果你想以更持久的方式更改工作目录，可以使用 `%cd` 魔法命令：

```
In [14]: %cd ..
/home/jake/projects
```

事实上，默认情况下，你甚至可以不使用 `%` 符号来使用它：

```
In [15]: cd myproject
/home/jake/projects/myproject
```

这被称为 *automagic* 函数，无需显式 `%` 即可执行此类命令的能力可以通过 `%automagic` 魔法函数进行切换。

除了 `%cd`，其他可用的类似 shell 的魔法函数包括 `%cat`、`%cp`、`%env`、`%ls`、`%man`、`%mkdir`、`%more`、`%mv`、`%pwd`、`%rm` 和 `%rmdir`，如果 automagic 开启，其中任何一个都可以不使用 `%` 符号。这使得你几乎可以将 IPython 提示符视为普通 shell：

```
In [16]: mkdir tmp
```

```
In [17]: ls
myproject.txt  tmp/
```

```
In [18]: cp myproject.txt tmp/
```

```
In [19]: ls tmp
myproject.txt
```

```
In [20]: rm -r tmp
```

从与你的 Python 会话相同的终端窗口中访问 shell，使你能够更自然地在工作流中结合 Python 和 shell，减少上下文切换。

## 第 3 章
### 调试与性能分析

除了上一章讨论的增强型交互工具外，Jupyter 还提供了多种方式来探索和理解你正在运行的代码，例如追踪逻辑中的错误或意外的缓慢执行。本章将讨论其中一些工具。

#### 错误与调试

代码开发和数据分析总是需要一些试错，IPython 包含简化此过程的工具。本节将简要介绍一些控制 Python 异常报告的选项，然后探讨调试代码错误的工具。

##### 控制异常：%xmode

大多数情况下，当 Python 脚本失败时，它会引发一个异常。当解释器遇到这些异常之一时，可以在回溯中找到有关错误原因的信息，可以从 Python 内部访问。通过 `%xmode` 魔法函数，IPython 允许你控制引发异常时打印的信息量。考虑以下代码：

```
In [1]: def func1(a, b):
            return a / b

        def func2(x):
            a = x
            b = x - 1
            return func1(a, b)

In [2]: func2(1)
ZeroDivisionError                Traceback (most recent call last)
```

### 调试：当阅读回溯信息不足时

调用 `func2` 会导致错误，而阅读打印出的回溯信息可以让我们确切地看到发生了什么。在默认模式下，此回溯信息包含多行，显示了导致错误的每个步骤的上下文。使用 `%xmode` 魔术函数（*异常模式*的缩写），我们可以更改打印的信息。

`%xmode` 接受一个参数，即模式，有三种可能性：`Plain`、`Context` 和 `Verbose`。默认是 `Context`，其输出如上所示。`Plain` 更紧凑，提供的信息更少：

```
In [3]: %xmode Plain
Out[3]: Exception reporting mode: Plain

In [4]: func2(1)
Traceback (most recent call last):

  File "<ipython-input-4-b2e110f6fc8f>", line 1, in <module>
    func2(1)

  File "<ipython-input-1-d849e34d61fb>", line 7, in func2
    return func1(a, b)

  File "<ipython-input-1-d849e34d61fb>", line 2, in func1
    return a / b

ZeroDivisionError: division by zero
```

`Verbose` 模式会添加一些额外信息，包括任何被调用函数的参数：

```
In [5]: %xmode Verbose
Out[5]: Exception reporting mode: Verbose

In [6]: func2(1)
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-6-b2e110f6fc8f> in <module>()
----> 1 func2(1)
        global func2 = <function func2 at 0x103729320>

<ipython-input-1-d849e34d61fb> in func2(x=1)
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)
        global func1 = <function func1 at 0x1037294d0>
        a = 1
        b = 0

<ipython-input-1-d849e34d61fb> in func1(a=1, b=0)
      1 def func1(a, b):
----> 2     return a / b
        a = 1
        b = 0
      3
      4 def func2(x):
      5     a = x

ZeroDivisionError: division by zero
```

这些额外信息可以帮助你缩小异常发生的原因范围。那么，为什么不一直使用 `Verbose` 模式呢？随着代码变得复杂，这种回溯信息可能会变得极其冗长。根据具体情况，有时 `Plain` 或 `Context` 模式的简洁性更容易处理。

标准的 Python 交互式调试工具是 `pdb`，即 Python 调试器。此调试器允许用户逐行执行代码，以查看可能导致更棘手错误的原因。IPython 增强版是 `ipdb`，即 IPython 调试器。

启动和使用这两种调试器的方法有很多；我们在此不会全面介绍。请参阅这两个工具的在线文档以了解更多信息。

在 IPython 中，调试最方便的接口可能是 `%debug` 魔术命令。如果你在遇到异常后调用它，它将自动在异常点打开一个交互式调试提示符。`ipdb` 提示符允许你探索当前的堆栈状态、探索可用的变量，甚至运行 Python 命令！

让我们查看最近的异常，然后执行一些基本任务。我们将打印 `a` 和 `b` 的值，然后输入 `quit` 退出调试会话：

```
In [7]: %debug <ipython-input-1-d849e34d61fb>(2)func1()
      1 def func1(a, b):
----> 2     return a / b
      3
ipdb> print(a)
1
ipdb> print(b)
0
ipdb> quit
```

交互式调试器允许的功能远不止这些——我们甚至可以在堆栈中上下移动，并探索那里的变量值：

```
In [8]: %debug <ipython-input-1-d849e34d61fb>(2)func1()
    1 def func1(a, b):
----> 2     return a / b
      3
ipdb> up <ipython-input-1-d849e34d61fb>(7)func2()
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)
ipdb> print(x)
1
ipdb> up <ipython-input-6-b2e110f6fc8f>(1)<module>()
----> 1 func2(1)
ipdb> down <ipython-input-1-d849e34d61fb>(7)func2()
      5     a = x
      6     b = x - 1
----> 7     return func1(a, b)
ipdb> quit
```

这使我们能够快速找出不仅是什么导致了错误，还有哪些函数调用导致了错误。

如果你希望调试器在每次引发异常时自动启动，可以使用 `%pdb` 魔术函数来开启此自动行为：

```
In [9]: %xmode Plain
        %pdb on
        func2(1)
Exception reporting mode: Plain
Automatic pdb calling has been turned ON
ZeroDivisionError: division by zero <ipython-input-1-d849e34d61fb>(2)func1()
    1 def func1(a, b):
----> 2     return a / b
      3
ipdb> print(b)
0
ipdb> quit
```

最后，如果你有一个脚本希望从头开始以交互模式运行，可以使用命令 `%run -d` 运行它，并使用 `next` 命令逐行交互式地执行代码。

交互式调试的可用命令比我在此展示的要多得多。表 3-1 包含了一些更常用和有用的命令的描述。

*表 3-1. 调试命令部分列表*

| 命令 | 描述 |
| :--- | :--- |
| l(ist) | 显示文件中的当前位置 |
| h(elp) | 显示命令列表，或查找特定命令的帮助 |
| q(uit) | 退出调试器和程序 |
| c(ontinue) | 退出调试器，继续执行程序 |
| n(ext) | 跳到程序的下一步 |
| \<enter\> | 重复上一个命令 |
| p(rint) | 打印变量 |
| s(tep) | 步入子程序 |
| r(eturn) | 从子程序返回 |

如需更多信息，请在调试器中使用 `help` 命令，或查看 `ipdb` 的[在线文档](https://github.com/gotcha/ipdb)。

### 性能分析与计时

在开发代码和创建数据处理管道的过程中，你经常需要在各种实现之间进行权衡。在开发算法的早期阶段，担心这些事情可能适得其反。正如唐纳德·克努特的名言：“我们应该忘记小的效率提升，大约 97% 的时间是这样：过早优化是万恶之源。”

但一旦你的代码可以运行，深入了解其效率会很有用。有时检查给定命令或一组命令的执行时间很有用；其他时候，检查多行过程并确定某个复杂操作序列中的瓶颈所在很有用。IPython 提供了广泛的代码计时和性能分析功能。这里我们将讨论以下 IPython 魔术命令：

```
%time
    计时单条语句的执行

%timeit
    通过重复执行单条语句来计时，以获得更准确的结果

%prun
    使用性能分析器运行代码

%lprun
    使用逐行性能分析器运行代码

%memit
    测量单条语句的内存使用情况

%mprun
    使用逐行内存分析器运行代码
```

最后四个命令并未与 IPython 捆绑；要使用它们，你需要获取 `line_profiler` 和 `memory_profiler` 扩展，我们将在以下部分进行讨论。

#### 计时代码片段：%timeit 和 %time

我们在“IPython 魔术命令”（第 13 页）的魔术函数介绍中看到了 `%timeit` 行魔术和 `%%timeit` 单元格魔术；这些可用于计时代码片段的重复执行：

```
In [1]: %timeit sum(range(100))
1.53 µs ± 47.8 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
```

请注意，由于此操作非常快，`%timeit` 会自动执行大量重复。对于较慢的命令，`%timeit` 会自动调整并执行较少的重复：

```
In [2]: %%timeit
    total = 0
    for i in range(1000):
        for j in range(1000):
            total += i * (-1) ** j
536 ms ± 15.9 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

有时重复操作不是最佳选择。例如，如果我们有一个要排序的列表，重复操作可能会误导我们；对已排序的列表进行排序比对未排序的列表进行排序快得多，因此重复会使结果产生偏差：

```
In [3]: import random
    L = [random.random() for i in range(100000)]
    %timeit L.sort()
Out[3]: 1.71 ms ± 334 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

为此，`%time` 魔术函数可能是一个更好的选择。对于运行时间较长的命令，当短暂的系统相关延迟不太可能影响结果时，它也是一个不错的选择。让我们对一个未排序列表和一个预排序列表的排序进行计时：

```
In [4]: import random
        L = [random.random() for i in range(100000)]
        print("sorting an unsorted list:")
        %time L.sort()
Out[4]: sorting an unsorted list:
        CPU times: user 31.3 ms, sys: 686 µs, total: 32 ms
        Wall time: 33.3 ms

In [5]: print("sorting an already sorted list:")
        %time L.sort()
Out[5]: sorting an already sorted list:
        CPU times: user 5.19 ms, sys: 268 µs, total: 5.46 ms
        Wall time: 14.1 ms
```

注意预排序列表的排序速度要快得多，但也要注意，即使对于预排序列表，`%time` 的计时也比 `%timeit` 长得多！这是因为 `%timeit` 在底层做了一些巧妙的事情，以防止系统调用干扰计时。例如，它防止清理未使用的 Python 对象（称为*垃圾回收*），否则这可能会影响计时。因此，`%timeit` 的结果通常明显快于 `%time` 的结果。

对于 `%time`，与 `%timeit` 一样，使用 `%%` 单元格魔术语法可以对多行脚本进行计时：

```
In [6]: %%time
        total = 0
        for i in range(1000):
            for j in range(1000):
                total += i * (-1) ** j
CPU times: user 655 ms, sys: 5.68 ms, total: 661 ms
Wall time: 710 ms
```

有关 `%time` 和 `%timeit` 以及其可用选项的更多信息，请使用 IPython 帮助功能（例如，在 IPython 提示符下输入 `%time?`）。

### 分析完整脚本：`%prun`

一个程序由许多单个语句组成，有时在上下文中对这些语句进行计时比单独计时更重要。Python 包含一个内置的代码分析器（你可以在 Python 文档中阅读相关内容），但 IPython 提供了一种更方便的方式来使用此分析器，即魔术函数 `%prun`。

举个例子，我们将定义一个进行一些计算的简单函数：

```
In [7]: def sum_of_lists(N):
            total = 0
            for i in range(5):
                L = [j ^ (j >> i) for j in range(N)]
                total += sum(L)
            return total
```

现在我们可以使用函数调用调用 `%prun` 来查看分析结果：

```
In [8]: %prun sum_of_lists(1000000)
14 function calls in 0.932 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        5    0.808    0.162    0.808    0.162 <ipython-input-7-f105717832a2>:4(<listcomp>)
        5    0.066    0.013    0.066    0.013 {built-in method builtins.sum}
        1    0.044    0.044    0.918    0.918 <ipython-input-7-f105717832a2>:1
        > (sum_of_lists)
        1    0.014    0.014    0.932    0.932 <string>:1(<module>)
        1    0.000    0.000    0.932    0.932 {built-in method builtins.exec}
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler'
        > objects}
```

结果是一个表格，按每个函数调用的总时间顺序指示执行花费时间最多的地方。在这种情况下，大部分执行时间花在 `sum_of_lists` 内部的列表推导式中。由此，我们可以开始思考可以进行哪些更改来提高算法的性能。

有关 `%prun` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即，在 IPython 提示符下输入 `%prun?`）。

### 使用 `%lprun` 进行逐行分析

`%prun` 的逐函数分析很有用，但有时逐行分析报告更方便。这并非 Python 或 IPython 内置，但有一个可安装的 `line_profiler` 包可以实现此功能。首先使用 Python 的打包工具 pip 安装 `line_profiler` 包：

```
$ pip install line_profiler
```

接下来，你可以使用 IPython 加载 `line_profiler` IPython 扩展，该扩展作为此包的一部分提供：

```
In [9]: %load_ext line_profiler
```

现在 `%lprun` 命令将对任何函数进行逐行分析。在这种情况下，我们需要明确告诉它我们感兴趣的分析函数：

```
In [10]: %lprun -f sum_of_lists sum_of_lists(5000)
Timer unit: 1e-06 s

Total time: 0.014803 s
File: <ipython-input-7-f105717832a2>

Function: sum_of_lists at line 1

Line #      Hits         Time  Per Hit  % Time  Line Contents
==============================================================
     1                                           def sum_of_lists(N):
     2         1          6.0      6.0     0.0      total = 0
     3         6         13.0      2.2     0.1      for i in range(5):
     4         5      14242.0   2848.4    96.2          L = [j ^ (j >> i) for j
     5         5        541.0    108.2     3.7          total += sum(L)
     6         1          1.0      1.0     0.0      return total
```

顶部的信息为我们提供了阅读结果的关键：时间以微秒为单位报告，我们可以看到程序花费时间最多的地方。此时，我们可以利用这些信息修改脚本的各个方面，使其在我们的预期用例中表现更好。

有关 `%lprun` 以及其可用选项的更多信息，请使用 IPython 帮助功能（即，在 IPython 提示符下输入 `%lprun?`）。

### 分析内存使用：`%memit` 和 `%mprun`

分析的另一个方面是操作使用的内存量。这可以使用另一个 IPython 扩展 `memory_profiler` 来评估。与 `line_profiler` 一样，我们首先使用 pip 安装扩展：

```
$ pip install memory_profiler
```

然后我们可以使用 IPython 加载它：

```
In [11]: %load_ext memory_profiler
```

内存分析器扩展包含两个有用的魔术函数：`%memit`（提供 `%timeit` 的内存测量等效项）和 `%mprun`（提供 `%lprun` 的内存测量等效项）。`%memit` 魔术函数可以相当简单地使用：

```
In [12]: %memit sum_of_lists(1000000)
peak memory: 141.70 MiB, increment: 75.65 MiB
```

我们看到这个函数使用了大约 140 MB 的内存。

要获取内存使用的逐行描述，我们可以使用 `%mprun` 魔术函数。不幸的是，这仅适用于在单独模块中定义的函数，而不是笔记本本身，因此我们将首先使用 `%%file` 单元格魔术创建一个名为 `mprun_demo.py` 的简单模块，其中包含我们的 `sum_of_lists` 函数，并添加一项使我们的内存分析结果更清晰的内容：

```
In [13]: %%file mprun_demo.py
        def sum_of_lists(N):
            total = 0
            for i in range(5):
                L = [j ^ (j >> i) for j in range(N)]
                total += sum(L)
                del L # remove reference to L
            return total
```

Overwriting mprun_demo.py

我们现在可以导入这个函数的新版本并运行内存行分析器：

```
In [14]: from mprun_demo import sum_of_lists
        %mprun -f sum_of_lists sum_of_lists(1000000)
```

Filename: /Users/jakevdp/github/jakevdp/PythonDataScienceHandbook/notebooks_v2/mprun_demo.py

| Line # | Mem usage | Increment | Occurrences | Line Contents |
|---|---|---|---|---|
| 1 | 66.7 MiB | 66.7 MiB | 1 | def sum_of_lists(N): |
| 2 | 66.7 MiB | 0.0 MiB | 1 | total = 0 |
| 3 | 75.1 MiB | 8.4 MiB | 6 | for i in range(5): |
| 4 | 105.9 MiB | 30.8 MiB | 5000015 | L = [j ^ (j >> i) for j in range(N)] |
| 5 | 109.8 MiB | 3.8 MiB | 5 | total += sum(L) |
| 6 | 75.1 MiB | -34.6 MiB | 5 | del L # remove reference to L |
| 7 | 66.9 MiB | -8.2 MiB | 1 | return total |

在这里，Increment 列告诉我们每一行对总内存预算的影响程度：观察当创建和删除列表 `L` 时，我们增加了大约 30 MB 的内存使用量。这是在 Python 解释器本身的背景内存使用量之上的。

有关 `%memit` 和 `%mprun` 以及其可用选项的更多信息，请使用 IPython 帮助功能（例如，在 IPython 提示符下输入 `%memit?`）。

### 更多 IPython 资源

在这一系列章节中，我们只是触及了使用 IPython 来支持数据科学任务的皮毛。印刷品和网络上都有更多信息可用，这里我将列出一些你可能觉得有用的其他资源。

#### 网络资源

IPython 网站提供了指向文档、示例、教程和其他各种资源的链接。

### 书籍

*《利用Python进行数据分析》（O'Reilly出版社）*
韦斯·麦金尼的著作中有一章专门讲解如何让数据科学家使用IPython。尽管其中许多内容与我们在此讨论的有所重叠，但不同的视角总是有益的。

*《面向交互式计算和数据可视化的IPython学习指南》（Packt出版社）*
西里尔·罗桑的这本简短著作，为使用IPython进行数据分析提供了很好的入门介绍。

*《IPython交互式计算与可视化实战手册》（Packt出版社）*
同样由西里尔·罗桑所著，这本书对使用IPython进行数据科学进行了更长、更深入的探讨。尽管书名如此，但它不仅仅关于IPython；它还深入探讨了广泛的数据科学主题。

最后，请记住你可以自行寻找帮助：IPython基于`?`的帮助功能（在第1章中讨论过）如果你能善用并常用，会非常有用。当你学习本书及其他地方的示例时，可以利用它来熟悉IPython提供的所有工具。

## 第二部分

### NumPy入门

本书的这一部分，连同第三部分，概述了在Python中有效加载、存储和操作内存中数据的技术。这个主题非常广泛：数据集可以来自各种来源，采用各种格式，包括文档集合、图像集合、音频片段集合、数值测量集合，或几乎任何其他东西。尽管表面上看起来如此异质，但许多数据集本质上都可以表示为数字数组。

例如，图像——特别是数字图像——可以被看作是简单的二维数字数组，代表整个区域的像素亮度。音频片段可以被看作是一维数组，表示强度随时间的变化。文本可以通过各种方式转换为数值表示，例如用二进制数字表示某些单词或词对的频率。无论数据是什么，使其可分析的第一步都是将其转换为数字数组。（我们将在第40章讨论这个过程的一些具体例子。）

因此，高效地存储和操作数值数组对于数据科学过程至关重要。我们现在来看看Python处理此类数值数组的专用工具：NumPy包和Pandas包（在第三部分讨论）。

本书的这一部分将详细介绍NumPy。NumPy（*Numerical Python*的缩写）提供了一个高效的接口来存储和操作密集数据缓冲区。在某些方面，NumPy数组类似于Python内置的`list`类型，但随着数组规模增大，NumPy数组提供了更高效的存储和数据操作。NumPy数组构成了Python中几乎所有数据科学工具生态系统的核心，因此，花时间学习如何有效使用NumPy，无论你对数据科学的哪个方面感兴趣，都将是有价值的。

如果你遵循了[前言](Preface)中的建议并安装了Anaconda套件，那么你已经安装并准备好使用NumPy了。如果你更喜欢自己动手，可以访问[NumPy.org](NumPy.org)并按照那里的安装说明操作。安装完成后，你可以导入NumPy并检查版本：

```
In [1]: import numpy
        numpy.__version__
Out[1]: '1.21.2'
```

对于本书讨论的部分，我建议使用NumPy 1.8或更高版本。按照惯例，你会发现SciPy/PyData世界中的大多数人会使用`np`作为别名来导入NumPy：

```
In [2]: import numpy as np
```

在本章以及本书的其余部分，你会发现这就是我们导入和使用NumPy的方式。

> ## 关于内置文档的提醒

在阅读本书的这一部分时，不要忘记IPython使你能够快速探索包的内容（使用Tab补全功能）以及各种函数的文档（使用`?`字符）。如需复习，请回顾[第1章](Chapter 1)。

例如，要显示NumPy命名空间的所有内容，你可以输入：

In [3]: np.<TAB>

要显示NumPy的内置文档，你可以使用：

In [4]: np?

[Numpy提供了更详细的文档](Numpy offers more detailed documentation)，以及教程和其他资源。

## 第4章
理解Python中的数据类型

有效的数据驱动科学和计算需要理解数据是如何存储和操作的。本章概述并对比了Python语言本身如何处理数据数组，以及NumPy如何改进这一点。理解这种差异是理解本书其余大部分内容的基础。

Python用户常常因其易用性而被吸引，其中之一就是动态类型。像C或Java这样的静态类型语言要求每个变量都必须显式声明，而像Python这样的动态类型语言则跳过了这个规范。例如，在C中，你可能会这样指定一个特定操作：

```
/* C code */
int result = 0;
for(int i=0; i<100; i++){
    result += i;
}
```

而在Python中，等效的操作可以这样写：

```
# Python code
result = 0
for i in range(100):
    result += i
```

注意一个主要区别：在C中，每个变量的数据类型是显式声明的，而在Python中，类型是动态推断的。这意味着，例如，我们可以将任何类型的数据赋给任何变量：

```
# Python code
x = 4
x = "four"
```

这里我们将x的内容从整数切换到了字符串。在C中做同样的事情会导致（取决于编译器设置）编译错误或其他意外后果：

```
/* C code */
int x = 4;
x = "four";  // FAILS
```

这种灵活性是使Python和其他动态类型语言方便易用的一个要素。理解*如何*运作是学习如何高效有效地使用Python分析数据的重要部分。但这种类型灵活性也指向一个事实：Python变量不仅仅是它们的值；它们还包含关于值*类型*的额外信息。我们将在接下来的章节中进一步探讨这一点。

### Python整数不仅仅是整数

标准的Python实现是用C编写的。这意味着每个Python对象都只是一个巧妙伪装的C结构，它不仅包含其值，还包含其他信息。例如，当我们在Python中定义一个整数，比如x = 10000时，x不仅仅是一个“原始”整数。它实际上是一个指向复合C结构的指针，该结构包含多个值。查看Python 3.10的源代码，我们发现整数（long）类型定义实际上看起来像这样（在展开C宏之后）：

```
struct _longobject {
    long ob_refcnt;
    PyTypeObject *ob_type;
    size_t ob_size;
    long ob_digit[1];
};
```

Python 3.10中的单个整数实际上包含四个部分：

- ob_refcnt，一个引用计数，帮助Python静默处理内存分配和释放
- ob_type，编码变量的类型
- ob_size，指定后续数据成员的大小
- ob_digit，包含我们期望Python变量表示的实际整数值

这意味着，与C等编译语言相比，在Python中存储整数存在一些开销，如图4-1所示。

### Python 列表不仅仅是列表

现在让我们考虑一下，当我们使用一个包含多个 Python 对象的 Python 数据结构时会发生什么。Python 中标准的可变多元素容器是列表。我们可以如下创建一个整数列表：

```
In [1]: L = list(range(10))
      L
Out[1]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

In [2]: type(L[0])
Out[2]: int
```

或者，类似地，一个字符串列表：

```
In [3]: L2 = [str(c) for c in L]
        L2
Out[3]: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']

In [4]: type(L2[0])
Out[4]: str
```

由于 Python 的动态类型，我们甚至可以创建异构列表：

```
In [5]: L3 = [True, "2", 3.0, 4]
        [type(item) for item in L3]
Out[5]: [bool, str, float, int]
```

但这种灵活性是有代价的：为了允许这些灵活的类型，列表中的每个元素都必须包含自己的类型、引用计数和其他信息。也就是说，每个元素都是一个完整的 Python 对象。在所有变量都是相同类型的特殊情况下，这些信息中的大部分是冗余的，因此将数据存储在固定类型的数组中要高效得多。动态类型列表和固定类型（NumPy 风格）数组之间的区别如图 4-2 所示。

在实现层面，数组本质上包含一个指向单个连续数据块的指针。另一方面，Python 列表包含一个指向指针块的指针，每个指针又指向一个完整的 Python 对象，比如我们之前看到的 Python 整数。同样，列表的优势在于灵活性：因为每个列表元素都是一个包含数据和类型信息的完整结构，所以列表可以填充任何所需类型的数据。固定类型的 NumPy 风格数组缺乏这种灵活性，但在存储和操作数据方面要高效得多。

### Python 中的固定类型数组

Python 提供了多种不同的选项来将数据存储在高效的固定类型数据缓冲区中。内置的 `array` 模块（自 Python 3.3 起可用）可用于创建统一类型的密集数组：

```
In [6]: import array
       L = list(range(10))
       A = array.array('i', L)
       A
Out[6]: array('i', [0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

这里，`'i'` 是一个类型代码，表示内容是整数。

然而，更有用的是 NumPy 包的 `ndarray` 对象。虽然 Python 的 `array` 对象提供了基于数组数据的有效存储，但 NumPy 在此基础上增加了对数据的高效*操作*。我们将在后面的章节中探讨这些操作；接下来，我将向你展示几种创建 NumPy 数组的不同方法。

### 从 Python 列表创建数组

我们将从标准的 NumPy 导入开始，使用别名 `np`：

```
In [7]: import numpy as np
```

现在我们可以使用 `np.array` 从 Python 列表创建数组：

```
In [8]: # 整数数组
       np.array([1, 4, 2, 5, 3])
Out[8]: array([1, 4, 2, 5, 3])
```

请记住，与 Python 列表不同，NumPy 数组只能包含相同类型的数据。如果类型不匹配，NumPy 将根据其类型提升规则进行提升；这里，整数被提升为浮点数：

```
In [9]: np.array([3.14, 4, 2, 3])
Out[9]: array([3.14, 4. , 2. , 3. ])
```

如果我们想显式设置结果数组的数据类型，可以使用 `dtype` 关键字：

```
In [10]: np.array([1, 2, 3, 4], dtype=np.float32)
Out[10]: array([1., 2., 3., 4.], dtype=float32)
```

最后，与总是一维序列的 Python 列表不同，NumPy 数组可以是多维的。以下是使用列表的列表初始化多维数组的一种方法：

```
In [11]: # 嵌套列表产生多维数组
        np.array([range(i, i + 3) for i in [2, 4, 6]])
Out[11]: array([[2, 3, 4],
               [4, 5, 6],
               [6, 7, 8]])
```

内部列表被视为结果二维数组的行。

### 从头创建数组

特别是对于较大的数组，使用 NumPy 内置的例程从头创建数组更有效率。以下是几个示例：

```
In [12]: # 创建一个长度为 10 的整数数组，用 0 填充
        np.zeros(10, dtype=int)
Out[12]: array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```

```
In [13]: # 创建一个 3x5 的浮点数数组，用 1 填充
        np.ones((3, 5), dtype=float)
Out[13]: array([[1., 1., 1., 1., 1.],
               [1., 1., 1., 1., 1.],
               [1., 1., 1., 1., 1.]])
```

```
In [14]: # 创建一个 3x5 的数组，用 3.14 填充
        np.full((3, 5), 3.14)
Out[14]: array([[3.14, 3.14, 3.14, 3.14, 3.14],
               [3.14, 3.14, 3.14, 3.14, 3.14],
               [3.14, 3.14, 3.14, 3.14, 3.14]])
```

```
In [15]: # 创建一个线性序列数组
        # 从 0 开始，到 20 结束，步长为 2
        # （这类似于内置的 range 函数）
        np.arange(0, 20, 2)
Out[15]: array([ 0,  2,  4,  6,  8, 10, 12, 14, 16, 18])
```

```
In [16]: # 创建一个包含五个均匀分布在 0 和 1 之间的值的数组
        np.linspace(0, 1, 5)
Out[16]: array([0.  , 0.25, 0.5 , 0.75, 1.  ])
```

```
In [17]: # 创建一个 3x3 的数组，包含均匀分布的
        # 伪随机值，介于 0 和 1 之间
        np.random.random((3, 3))
Out[17]: array([[0.09610171, 0.88193001, 0.70548015],
```

```
In [18]: # 创建一个 3x3 的数组，包含正态分布的伪随机
        # 值，均值为 0，标准差为 1
        np.random.normal(0, 1, (3, 3))
Out[18]: array([[-0.46652655, -0.59158776, -1.05392451],
        [-1.72634268,  0.03194069, -0.51048869],
        [ 1.41240208,  1.77734462, -0.43820037]])
```

```
In [19]: # 创建一个 3x3 的数组，包含区间 [0, 10) 内的伪随机整数
        np.random.randint(0, 10, (3, 3))
Out[19]: array([[4, 3, 8],
        [6, 5, 0],
        [1, 1, 4]])
```

```
In [20]: # 创建一个 3x3 的单位矩阵
        np.eye(3)
Out[20]: array([[1., 0., 0.],
        [0., 1., 0.],
        [0., 0., 1.]])
```

```
In [21]: # 创建一个未初始化的三个整数的数组；值将是
        # 该内存位置已存在的任何值
        np.empty(3)
Out[21]: array([1., 1., 1.])
```

### NumPy 标准数据类型

NumPy 数组包含单一类型的值，因此详细了解这些类型及其限制非常重要。因为 NumPy 是用 C 构建的，所以这些类型对于 C、Fortran 和其他相关语言的用户来说会很熟悉。

标准的 NumPy 数据类型列在表 4-1 中。请注意，在构造数组时，可以使用字符串指定它们：

```
np.zeros(10, dtype='int16')
```

或者使用关联的 NumPy 对象：

```
np.zeros(10, dtype=np.int16)
```

更高级的类型指定是可能的，例如指定大端或小端数字；有关更多信息，请参阅 NumPy 文档。NumPy 还支持复合数据类型，这将在第 12 章中介绍。

#### 表 4-1. 标准 NumPy 数据类型

| 数据类型 | 描述 |
| --- | --- |
| bool_ | 布尔值（True 或 False），存储为一个字节 |
| int_ | 默认整数类型（与 C long 相同；通常是 int64 或 int32） |
| intc | 与 C int 相同（通常是 int32 或 int64） |
| intp | 用于索引的整数（与 C ssize_t 相同；通常是 int32 或 int64） |
| int8 | 字节（-128 到 127） |
| int16 | 整数（-32768 到 32767） |
| int32 | 整数（-2147483648 到 2147483647） |
| int64 | 整数（-9223372036854775808 到 9223372036854775807） |
| uint8 | 无符号整数（0 到 255） |
| uint16 | 无符号整数（0 到 65535） |
| uint32 | 无符号整数（0 到 4294967295） |
| uint64 | 无符号整数（0 到 18446744073709551615） |
| float_ | float64 的简写 |
| float16 | 半精度浮点数：符号位，5 位指数，10 位尾数 |
| float32 | 单精度浮点数：符号位，8 位指数，23 位尾数 |
| float64 | 双精度浮点数：符号位，11 位指数，52 位尾数 |
| complex_ | complex128 的简写 |
| complex64 | 复数，由两个 32 位浮点数表示 |
| complex128 | 复数，由两个 64 位浮点数表示 |

## 第5章

### NumPy 数组基础

Python 中的数据操作几乎等同于 NumPy 数组操作：即使是像 Pandas（第三部分）这样的新工具也是围绕 NumPy 数组构建的。本章将展示几个使用 NumPy 数组操作来访问数据和子数组，以及分割、重塑和连接数组的示例。虽然这里展示的操作类型可能看起来有些枯燥和学究气，但它们构成了本书中许多其他示例的基础。请务必熟练掌握它们！

我们将在这里介绍几类基本的数组操作：

- *数组的属性*：确定数组的大小、形状、内存消耗和数据类型
- *数组的索引*：获取和设置单个数组元素的值
- *数组的切片*：在较大数组中获取和设置较小的子数组
- *数组的重塑*：改变给定数组的形状
- *数组的连接与分割*：将多个数组组合成一个，或将一个数组分割成多个

### NumPy 数组属性

首先，我们来讨论一些有用的数组属性。我们将从定义一维、二维和三维的随机数组开始。我们将使用 NumPy 的随机数生成器，并为其*设置种子*为一个固定值，以确保每次运行此代码时生成相同的随机数组：

```
In [1]: import numpy as np
        rng = np.random.default_rng(seed=1701)  # seed for reproducibility

        x1 = rng.integers(10, size=6)  # one-dimensional array
        x2 = rng.integers(10, size=(3, 4))  # two-dimensional array
        x3 = rng.integers(10, size=(3, 4, 5))  # three-dimensional array
```

每个数组都有属性，包括 `ndim`（维度数）、`shape`（每个维度的大小）、`size`（数组的总大小）和 `dtype`（每个元素的类型）：

```
In [2]: print("x3 ndim: ", x3.ndim)
        print("x3 shape:", x3.shape)
        print("x3 size: ", x3.size)
        print("dtype:    ", x3.dtype)
Out[2]: x3 ndim:  3
        x3 shape: (3, 4, 5)
        x3 size:  60
        dtype:    int64
```

关于数据类型的更多讨论，请参见第4章。

### 数组索引：访问单个元素

如果你熟悉 Python 的标准列表索引，那么 NumPy 中的索引会让你感觉非常熟悉。在一维数组中，可以通过在方括号中指定所需的索引来访问第 $i_{th}$ 个值（从零开始计数），就像使用 Python 列表一样：

```
In [3]: x1
Out[3]: array([9, 4, 0, 3, 8, 6])

In [4]: x1[0]
Out[4]: 9

In [5]: x1[4]
Out[5]: 8
```

要从数组末尾开始索引，可以使用负索引：

```
In [6]: x1[-1]
Out[6]: 6

In [7]: x1[-2]
Out[7]: 8
```

在多维数组中，可以使用逗号分隔的（*行，列*）元组来访问元素：

```
In [8]: x2
Out[8]: array([[3, 1, 3, 7],
               [4, 0, 2, 3],
               [0, 0, 6, 9]])

In [9]: x2[0, 0]
Out[9]: 3

In [10]: x2[2, 0]
Out[10]: 0

In [11]: x2[2, -1]
Out[11]: 9
```

也可以使用任何前述的索引表示法来修改值：

```
In [12]: x2[0, 0] = 12
        x2
Out[12]: array([[12,  1,  3,  7],
               [ 4,  0,  2,  3],
               [ 0,  0,  6,  9]])
```

请记住，与 Python 列表不同，NumPy 数组具有固定类型。这意味着，例如，如果你尝试将一个浮点值插入整数数组，该值将被静默截断。不要被这种行为弄得措手不及！

```
In [13]: x1[0] = 3.14159  # this will be truncated!
        x1
Out[13]: array([3, 4, 0, 3, 8, 6])
```

### 数组切片：访问子数组

正如我们可以使用方括号访问单个数组元素一样，我们也可以使用它们通过*切片*表示法（以冒号（`:`）字符标记）来访问子数组。NumPy 的切片语法遵循标准 Python 列表的语法；要访问数组 `x` 的一个切片，请使用：

```
x[start:stop:step]
```

如果其中任何一个未指定，它们将默认为 `start=0`、`stop=<维度大小>`、`step=1`。让我们看一些在一维和多维中访问子数组的示例。

#### 一维子数组

以下是一些访问一维子数组中元素的示例：

```
In [14]: x1
Out[14]: array([3, 4, 0, 3, 8, 6])

In [15]: x1[:3]  # first three elements
Out[15]: array([3, 4, 0])

In [16]: x1[3:]  # elements after index 3
Out[16]: array([3, 8, 6])

In [17]: x1[1:4]  # middle subarray
Out[17]: array([4, 0, 3])

In [18]: x1[::2]  # every second element
Out[18]: array([3, 0, 8])

In [19]: x1[1::2]  # every second element, starting at index 1
Out[19]: array([4, 3, 6])
```

一个可能令人困惑的情况是当步长值为负数时。在这种情况下，`start` 和 `stop` 的默认值会互换。这成为反转数组的一种便捷方式：

```
In [20]: x1[::-1]  # all elements, reversed
Out[20]: array([6, 8, 3, 0, 4, 3])

In [21]: x1[4::-2]  # every second element from index 4, reversed
Out[21]: array([8, 0, 3])
```

#### 多维子数组

多维切片的工作方式相同，多个切片用逗号分隔。例如：

```
In [22]: x2
Out[22]: array([[12,  1,  3,  7],
               [ 4,  0,  2,  3],
               [ 0,  0,  6,  9]])

In [23]: x2[:2, :3]  # first two rows & three columns
Out[23]: array([[12,  1,  3],
               [ 4,  0,  2]])

In [24]: x2[:3, ::2]  # three rows, every second column
Out[24]: array([[12,  3],
               [ 4,  2],
               [ 0,  6]])

In [25]: x2[::-1, ::-1]  # all rows & columns, reversed
Out[25]: array([[ 9,  6,  0,  0],
               [ 3,  2,  0,  4],
               [ 7,  3,  1, 12]])
```

一个常见的需求是访问数组的单行或单列。这可以通过组合索引和切片来实现，使用一个由单个冒号（:）标记的空切片：

```
In [26]: x2[:, 0]  # first column of x2
Out[26]: array([12,  4,  0])

In [27]: x2[0, :]  # first row of x2
Out[27]: array([12,  1,  3,  7])
```

在行访问的情况下，可以省略空切片以获得更紧凑的语法：

```
In [28]: x2[0]  # equivalent to x2[0, :]
Out[28]: array([12,  1,  3,  7])
```

#### 子数组作为无拷贝视图

与 Python 列表切片不同，NumPy 数组切片作为数组数据的*视图*而不是*副本*返回。考虑我们之前的二维数组：

```
In [29]: print(x2)
Out[29]: [[12  1  3  7]
         [ 4  0  2  3]
         [ 0  0  6  9]]
```

让我们从中提取一个 2 × 2 的子数组：

```
In [30]: x2_sub = x2[:2, :2]
        print(x2_sub)
Out[30]: [[12  1]
         [ 4  0]]
```

现在，如果我们修改这个子数组，我们会看到原始数组也被改变了！观察：

```
In [31]: x2_sub[0, 0] = 99
        print(x2_sub)
Out[31]: [[99  1]
         [ 4  0]]

In [32]: print(x2)
Out[32]: [[99  1  3  7]
         [ 4  0  2  3]
         [ 0  0  6  9]]
```

有些用户可能会对此感到惊讶，但这可能是有利的：例如，在处理大型数据集时，我们可以访问和处理这些数据集的部分数据，而无需复制底层数据缓冲区。

#### 创建数组的副本

尽管数组视图具有这些特性，但有时显式复制数组或子数组中的数据会很有用。使用 `copy` 方法可以最轻松地完成此操作：

```
In [33]: x2_sub_copy = x2[:2, :2].copy()
        print(x2_sub_copy)
Out[33]: [[99  1]
         [ 4  0]]
```

如果我们现在修改这个子数组，原始数组不会受到影响：

```
In [34]: x2_sub_copy[0, 0] = 42
        print(x2_sub_copy)
Out[34]: [[42  1]
         [ 4  0]]

In [35]: print(x2)
Out[35]: [[99  1  3  7]
         [ 4  0  2  3]
         [ 0  0  6  9]]
```

### 数组的重塑

另一种有用的操作类型是数组的重塑，可以通过 `reshape` 方法完成。例如，如果你想将数字 1 到 9 放入一个 3 × 3 的网格中，你可以这样做：

```
In [36]: grid = np.arange(1, 10).reshape(3, 3)
        print(grid)
Out[36]: [[1 2 3]
         [4 5 6]
         [7 8 9]]
```

请注意，要使此操作有效，初始数组的大小必须与重塑后的数组大小匹配，并且在大多数情况下，`reshape` 方法将返回初始数组的无拷贝视图。

一个常见的重塑操作是将一维数组转换为二维行或列矩阵：

```
In [37]: x = np.array([1, 2, 3])
        x.reshape((1, 3))  # row vector via reshape
Out[37]: array([[1, 2, 3]])

In [38]: x.reshape((3, 1))  # column vector via reshape
Out[38]: array([[1],
               [2],
               [3]])
```

一个方便的简写是在切片语法中使用 `np.newaxis`：

```
In [39]: x[np.newaxis, :]  # row vector via newaxis
Out[39]: array([[1, 2, 3]])

In [40]: x[:, np.newaxis]  # column vector via newaxis
Out[40]: array([[1],
               [2],
               [3]])
```

这是我们在本书剩余部分将经常使用的一种模式。

### 数组的拼接与拆分

前面的所有操作都是针对单个数组进行的。NumPy 还提供了将多个数组合并为一个数组的工具，以及将单个数组拆分为多个数组的工具。

### 数组的拼接

在 NumPy 中，拼接或连接两个数组主要通过 `np.concatenate`、`np.vstack` 和 `np.hstack` 例程来完成。`np.concatenate` 接受一个数组的元组或列表作为其第一个参数，如下所示：

```
In [41]: x = np.array([1, 2, 3])
        y = np.array([3, 2, 1])
        np.concatenate([x, y])
Out[41]: array([1, 2, 3, 3, 2, 1])
```

你也可以一次拼接两个以上的数组：

```
In [42]: z = np.array([99, 99, 99])
        print(np.concatenate([x, y, z]))
Out[42]: [ 1  2  3  3  2  1 99 99 99]
```

它也可以用于二维数组：

```
In [43]: grid = np.array([[1, 2, 3],
                       [4, 5, 6]])

In [44]: # 沿第一个轴拼接
        np.concatenate([grid, grid])
Out[44]: array([[1, 2, 3],
               [4, 5, 6],
               [1, 2, 3],
               [4, 5, 6]])

In [45]: # 沿第二个轴拼接（从零开始索引）
        np.concatenate([grid, grid], axis=1)
Out[45]: array([[1, 2, 3, 1, 2, 3],
               [4, 5, 6, 4, 5, 6]])
```

对于处理混合维度的数组，使用 `np.vstack`（垂直堆叠）和 `np.hstack`（水平堆叠）函数可能更清晰：

```
In [46]: # 垂直堆叠数组
        np.vstack([x, grid])
Out[46]: array([[1, 2, 3],
               [1, 2, 3],
               [4, 5, 6]])

In [47]: # 水平堆叠数组
        y = np.array([[99],
                     [99]])
        np.hstack([grid, y])
Out[47]: array([[ 1,  2,  3, 99],
       [ 4,  5,  6, 99]])
```

类似地，对于更高维度的数组，`np.dstack` 将沿第三个轴堆叠数组。

### 数组的拆分

拼接的反向操作是拆分，它由 `np.split`、`np.hsplit` 和 `np.vsplit` 函数实现。对于这些函数中的每一个，我们都可以传递一个索引列表来指定拆分点：

```
In [48]: x = [1, 2, 3, 99, 99, 3, 2, 1]
        x1, x2, x3 = np.split(x, [3, 5])
        print(x1, x2, x3)
Out[48]: [1 2 3] [99 99] [3 2 1]
```

注意，N 个拆分点会导致 N + 1 个子数组。相关的函数 `np.hsplit` 和 `np.vsplit` 类似：

```
In [49]: grid = np.arange(16).reshape((4, 4))
        grid
Out[49]: array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11],
       [12, 13, 14, 15]])
```

```
In [50]: upper, lower = np.vsplit(grid, [2])
        print(upper)
        print(lower)
Out[50]: [[0 1 2 3]
 [4 5 6 7]]
[[ 8  9 10 11]
 [12 13 14 15]]
```

```
In [51]: left, right = np.hsplit(grid, [2])
        print(left)
        print(right)
Out[51]: [[ 0  1]
 [ 4  5]
 [ 8  9]
 [12 13]]
[[ 2  3]
 [ 6  7]
 [10 11]
 [14 15]]
```

类似地，对于更高维度的数组，`np.dsplit` 将沿第三个轴拆分数组。

## 第 6 章

### NumPy 数组上的计算：通用函数

到目前为止，我们已经讨论了 NumPy 的一些基本构件。在接下来的几章中，我们将深入探讨 NumPy 在 Python 数据科学领域如此重要的原因：即它提供了一个简单灵活的接口来优化数据数组的计算。

NumPy 数组上的计算可以非常快，也可以非常慢。使其快速的关键是使用向量化操作，这通常通过 NumPy 的 *通用函数*（ufuncs）来实现。本章阐述了 NumPy ufuncs 的必要性，它们可用于使数组元素上的重复计算更加高效。然后介绍了 NumPy 包中许多最常见和最有用的算术 ufuncs。

### 循环的缓慢

Python 的默认实现（称为 CPython）在某些操作上非常缓慢。这部分是由于该语言的动态、解释型特性；类型是灵活的，因此操作序列无法像 C 和 Fortran 等语言那样被编译成高效的机器代码。最近有各种尝试来解决这个弱点：著名的例子有 [PyPy 项目](https://pypy.org/)，一个即时编译的 Python 实现；[Cython 项目](https://cython.org)，将 Python 代码转换为可编译的 C 代码；以及 [Numba 项目](https://numba.pydata.org/)，将 Python 代码片段转换为快速的 LLVM 字节码。每种方法都有其优缺点，但可以肯定地说，这三种方法都没有超越标准 CPython 引擎的覆盖范围和普及度。

Python 的相对缓慢通常体现在需要重复许多小操作的情况；例如，循环遍历数组以对每个元素进行操作。例如，假设我们有一个值数组，我们想计算每个值的倒数。一个直接的方法可能看起来像这样：

```
In [1]: import numpy as np
        rng = np.random.default_rng(seed=1701)

        def compute_reciprocals(values):
            output = np.empty(len(values))
            for i in range(len(values)):
                output[i] = 1.0 / values[i]
            return output

        values = rng.integers(1, 10, size=5)
        compute_reciprocals(values)
Out[1]: array([0.11111111, 0.25       , 1.         , 0.33333333, 0.125      ])
```

对于来自 C 或 Java 背景的人来说，这种实现可能感觉相当自然。但如果我们测量这段代码在大输入上的执行时间，我们会发现这个操作非常慢——可能慢得令人惊讶！我们将使用 IPython 的 `%timeit` 魔术命令（在第 26 页的“分析和计时代码”中讨论）进行基准测试：

```
In [2]: big_array = rng.integers(1, 100, size=1000000)
        %timeit compute_reciprocals(big_array)
Out[2]: 2.61 s ± 192 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

计算这百万次操作并存储结果需要几秒钟！当即使是手机的处理速度也以每秒数十亿次浮点运算（即每秒数十亿次数值操作）来衡量时，这似乎慢得离谱。事实证明，这里的瓶颈不是操作本身，而是 CPython 在每个循环周期必须进行的类型检查和函数分派。每次计算倒数时，Python 首先检查对象的类型，并动态查找适用于该类型的正确函数。如果我们使用编译代码，这种类型规范将在代码执行前就已知，结果可以更高效地计算。

### 引入 Ufuncs

对于许多类型的操作，NumPy 提供了一个方便的接口来访问这种静态类型、编译过的例程。这被称为 *向量化* 操作。对于像这里逐元素除法这样的简单操作，向量化就像直接在数组对象上使用 Python 算术运算符一样简单。这种向量化方法旨在将循环推送到 NumPy 底层的编译层，从而大大提高执行速度。

比较以下两个操作的结果：

```
In [3]: print(compute_reciprocals(values))
       print(1.0 / values)
Out[3]: [0.11111111 0.25       1.         0.33333333 0.125      ]
        [0.11111111 0.25       1.         0.33333333 0.125      ]
```

查看我们大数组的执行时间，我们看到它比 Python 循环快了几个数量级：

```
In [4]: %timeit (1.0 / big_array)
Out[4]: 2.54 ms ± 383 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

NumPy 中的向量化操作是通过 ufuncs 实现的，其主要目的是快速执行 NumPy 数组中值的重复操作。Ufuncs 非常灵活——我们之前看到了标量和数组之间的操作，但我们也可以在两个数组之间进行操作：

```
In [5]: np.arange(5) / np.arange(1, 6)
Out[5]: array([0.        , 0.5       , 0.66666667, 0.75      , 0.8       ])
```

而且 ufunc 操作不限于一维数组。它们也可以作用于多维数组：

```
In [6]: x = np.arange(9).reshape((3, 3))
        2 ** x
Out[6]: array([[  1,   2,   4],
              [  8,  16,  32],
              [ 64, 128, 256]])
```

使用 ufuncs 进行向量化计算几乎总是比使用 Python 循环实现的对应操作更高效，尤其是当数组规模增大时。任何时候你在 NumPy 脚本中看到这样的循环，都应该考虑是否可以用向量化表达式来替换它。

### 探索 NumPy 的 Ufuncs

Ufuncs 有两种类型：*一元 ufuncs*，对单个输入进行操作；以及 *二元 ufuncs*，对两个输入进行操作。我们将在这里看到这两种类型函数的示例。

### 数组算术

NumPy 的 ufuncs 使用起来非常自然，因为它们利用了 Python 的原生算术运算符。标准的加法、减法、乘法和除法都可以使用：

```
In [7]: x = np.arange(4)
        print("x     =", x)
        print("x + 5 =", x + 5)
        print("x - 5 =", x - 5)
```

### 算术运算

```python
print("x * 2  =", x * 2)
print("x / 2  =", x / 2)
print("x // 2 =", x // 2)  # floor division
```

Out[7]:
```
x      = [0 1 2 3]
x + 5  = [5 6 7 8]
x - 5  = [-5 -4 -3 -2]
x * 2  = [0 2 4 6]
x / 2  = [0.  0.5 1.  1.5]
x // 2 = [0 0 1 1]
```

还有一个用于取负的一元通用函数，一个用于幂运算的 `**` 运算符，以及一个用于取模的 `%` 运算符：

```python
In [8]: print("-x     = ", -x)
        print("x ** 2 = ", x ** 2)
        print("x % 2  = ", x % 2)
```

Out[8]:
```
-x     =  [ 0 -1 -2 -3]
x ** 2 = [0 1 4 9]
x % 2  = [0 1 0 1]
```

此外，这些运算符可以按你希望的任何方式组合使用，并且遵循标准的运算顺序：

```python
In [9]: -(0.5*x + 1) ** 2
```

Out[9]:
```
array([-1.  , -2.25, -4.  , -6.25])
```

所有这些算术运算都只是对 NumPy 内置特定通用函数的便捷封装。例如，`+` 运算符是 `add` 通用函数的封装：

```python
In [10]: np.add(x, 2)
```

Out[10]:
```
array([2, 3, 4, 5])
```

表 6-1 列出了 NumPy 中实现的算术运算符。

**表 6-1. NumPy 中实现的算术运算符**

| 运算符 | 等效的通用函数 | 描述 |
| :--- | :--- | :--- |
| + | np.add | 加法（例如，1 + 1 = 2） |
| - | np.subtract | 减法（例如，3 - 2 = 1） |
| - | np.negative | 一元取负（例如，-2） |
| * | np.multiply | 乘法（例如，2 * 3 = 6） |
| / | np.divide | 除法（例如，3 / 2 = 1.5） |
| // | np.floor_divide | 向下取整除法（例如，3 // 2 = 1） |
| ** | np.power | 幂运算（例如，2 ** 3 = 8） |
| % | np.mod | 取模/求余（例如，9 % 4 = 1） |

此外，还有布尔/位运算符；我们将在第 9 章中探讨这些内容。

### 绝对值

正如 NumPy 理解 Python 内置的算术运算符一样，它也理解 Python 内置的绝对值函数：

```python
In [11]: x = np.array([-2, -1, 0, 1, 2])
        abs(x)
```

Out[11]:
```
array([2, 1, 0, 1, 2])
```

对应的 NumPy 通用函数是 `np.absolute`，它也可以通过别名 `np.abs` 使用：

```python
In [12]: np.absolute(x)
```

Out[12]:
```
array([2, 1, 0, 1, 2])
```

```python
In [13]: np.abs(x)
```

Out[13]:
```
array([2, 1, 0, 1, 2])
```

这个通用函数也可以处理复数数据，在这种情况下，它返回的是模（magnitude）：

```python
In [14]: x = np.array([3 - 4j, 4 - 3j, 2 + 0j, 0 + 1j])
        np.abs(x)
```

Out[14]:
```
array([5., 5., 2., 1.])
```

### 三角函数

NumPy 提供了大量有用的通用函数，其中对数据科学家最有用的一些是三角函数。我们将从定义一个角度数组开始：

```python
In [15]: theta = np.linspace(0, np.pi, 3)
```

现在我们可以对这些值计算一些三角函数：

```python
In [16]: print("theta      = ", theta)
        print("sin(theta) = ", np.sin(theta))
        print("cos(theta) = ", np.cos(theta))
        print("tan(theta) = ", np.tan(theta))
```

Out[16]:
```
theta      =  [0.         1.57079633 3.14159265]
sin(theta) =  [0.00000000e+00 1.00000000e+00 1.22464680e-16]
cos(theta) =  [ 1.00000000e+00  6.12323400e-17 -1.00000000e+00]
tan(theta) =  [ 0.00000000e+00  1.63312394e+16 -1.22464680e-16]
```

这些值是在机器精度内计算的，这就是为什么本应为零的值并不总是精确为零。反三角函数也可用：

```python
In [17]: x = [-1, 0, 1]
        print("x         = ", x)
        print("arcsin(x) = ", np.arcsin(x))
        print("arccos(x) = ", np.arccos(x))
        print("arctan(x) = ", np.arctan(x))
```

Out[17]:
```
x         =  [-1, 0, 1]
arcsin(x) =  [-1.57079633  0.          1.57079633]
arccos(x) =  [3.14159265 1.57079633 0.        ]
arctan(x) =  [-0.78539816  0.         0.78539816]
```

### 指数和对数

NumPy 通用函数中其他常见的操作是指数函数：

```python
In [18]: x = [1, 2, 3]
        print("x   =", x)
        print("e^x =", np.exp(x))
        print("2^x =", np.exp2(x))
        print("3^x =", np.power(3., x))
```

Out[18]:
```
x   = [1, 2, 3]
e^x = [ 2.71828183  7.3890561  20.08553692]
2^x = [2. 4. 8.]
3^x = [ 3.  9. 27.]
```

指数函数的逆运算，即对数，也是可用的。基本的 `np.log` 给出自然对数；如果你更喜欢计算以 2 为底的对数或以 10 为底的对数，这些也是可用的：

```python
In [19]: x = [1, 2, 4, 10]
        print("x       =", x)
        print("ln(x)   =", np.log(x))
        print("log2(x) =", np.log2(x))
        print("log10(x) =", np.log10(x))
```

Out[19]:
```
x       = [1, 2, 4, 10]
ln(x)   = [0.         0.69314718 1.38629436 2.30258509]
log2(x) = [0.         1.         2.         3.32192809]
log10(x) = [0.         0.30103    0.60205999 1.        ]
```

还有一些专门的版本，对于处理非常小的输入以保持精度很有用：

```python
In [20]: x = [0, 0.001, 0.01, 0.1]
        print("exp(x) - 1 =", np.expm1(x))
        print("log(1 + x) =", np.log1p(x))
```

Out[20]:
```
exp(x) - 1 = [0.         0.0010005  0.01005017 0.10517092]
log(1 + x) = [0.         0.0009995  0.00995033 0.09531018]
```

当 `x` 非常小时，这些函数比直接使用 `np.log` 或 `np.exp` 给出更精确的值。

### 专用通用函数

NumPy 还有更多可用的通用函数，包括双曲三角函数、位运算、比较运算、弧度到度的转换、舍入和求余等等。浏览 NumPy 文档会发现许多有趣的功能。

另一个获取更专用通用函数的绝佳来源是子模块 `scipy.special`。如果你想对数据计算一些晦涩的数学函数，很可能它已经在 `scipy.special` 中实现了。函数太多，无法一一列举，但以下代码片段展示了几个可能在统计学上下文中出现的函数：

```python
In [21]: from scipy import special

In [22]: # Gamma 函数（广义阶乘）及相关函数
        x = [1, 5, 10]
        print("gamma(x)      =", special.gamma(x))
        print("ln|gamma(x)|  =", special.gammaln(x))
        print("beta(x, 2)    =", special.beta(x, 2))
```

Out[22]:
```
gamma(x)      = [1.0000e+00 2.4000e+01 3.6288e+05]
ln|gamma(x)|  = [ 0.         3.17805383 12.80182748]
beta(x, 2)    = [0.5        0.03333333 0.00909091]
```

```python
In [23]: # 误差函数（高斯积分），
        # 其补函数，及其反函数
        x = np.array([0, 0.3, 0.7, 1.0])
        print("erf(x)    =", special.erf(x))
        print("erfc(x)   =", special.erfc(x))
        print("erfinv(x) =", special.erfinv(x))
```

Out[23]:
```
erf(x)    = [0.         0.32862676 0.67780119 0.84270079]
erfc(x)   = [1.         0.67137324 0.32219881 0.15729921]
erfinv(x) = [0.         0.27246271 0.73286908        inf]
```

在 NumPy 和 `scipy.special` 中还有更多更多的通用函数可用。由于这些包的文档在线可查，进行类似“gamma function python”的网络搜索通常能找到相关信息。

### 高级通用函数特性

许多 NumPy 用户在使用通用函数时从未学习过它们的全部特性。我将在这里概述一些通用函数的专用特性。

#### 指定输出

对于大型计算，有时能够指定存储计算结果的数组会很有用。对于所有通用函数，这可以通过函数的 `out` 参数来完成：

```python
In [24]: x = np.arange(5)
        y = np.empty(5)
        np.multiply(x, 10, out=y)
        print(y)
```

Out[24]:
```
[ 0. 10. 20. 30. 40.]
```

这甚至可以与数组视图一起使用。例如，我们可以将计算结果写入指定数组的每隔一个元素：

```python
In [25]: y = np.zeros(10)
        np.power(2, x, out=y[::2])
        print(y)
```

Out[25]:
```
[ 1.  0.  2.  0.  4.  0.  8.  0. 16.  0.]
```

如果我们改为写 `y[::2] = 2 ** x`，这将导致创建一个临时数组来保存 `2 ** x` 的结果，然后进行第二次操作将这些值复制到 `y` 数组中。对于如此小的计算来说，这没有太大区别，但对于非常大的数组，谨慎使用 `out` 参数可以节省大量内存。

#### 聚合

对于二元通用函数，可以直接从对象计算聚合。例如，如果我们想用特定操作*归约*一个数组，我们可以使用任何通用函数的 `reduce` 方法。归约会重复地将给定操作应用于数组的元素，直到只剩下一个结果。

例如，在 `add` 通用函数上调用 `reduce` 会返回数组中所有元素的和：

```python
In [26]: x = np.arange(1, 6)
        np.add.reduce(x)
```

Out[26]:
```
15
```

类似地，在 `multiply` 通用函数上调用 `reduce` 会得到所有数组元素的乘积：

```python
In [27]: np.multiply.reduce(x)
```

Out[27]:
```
120
```

如果我们想存储计算的所有中间结果，我们可以改用 `accumulate`：

```python
In [28]: np.add.accumulate(x)
```

Out[28]:
```
array([ 1,  3,  6, 10, 15])
```

```python
In [29]: np.multiply.accumulate(x)
```

Out[29]:
```
array([  1,   2,   6,  24, 120])
```

请注意，对于这些特定情况，有专门的 NumPy 函数来计算结果（`np.sum`、`np.prod`、`np.cumsum`、`np.cumprod`），我们将在第 7 章中探讨这些内容。

### 外积

最后，任何通用函数都可以使用 `outer` 方法计算两个不同输入的所有配对的输出。这让你能够用一行代码完成诸如创建乘法表这样的任务：

```
In [30]: x = np.arange(1, 6)
        np.multiply.outer(x, x)
Out[30]: array([[ 1,  2,  3,  4,  5],
       [ 2,  4,  6,  8, 10],
       [ 3,  6,  9, 12, 15],
       [ 4,  8, 12, 16, 20],
       [ 5, 10, 15, 20, 25]])
```

`ufunc.at` 和 `ufunc.reduceat` 方法也很有用，我们将在第 10 章中探讨它们。

我们还将遇到通用函数在不同形状和大小的数组之间进行操作的能力，这组操作被称为广播。这个主题非常重要，我们将用一整章来介绍它（参见第 8 章）。

### 通用函数：了解更多

关于通用函数的更多信息（包括可用函数的完整列表）可以在 NumPy 和 SciPy 的文档网站上找到。

回想一下，你也可以通过导入包并使用 IPython 的制表符补全和帮助（`?`）功能，直接从 IPython 内部访问信息，如第 1 章所述。

## 第 7 章

### 聚合：最小值、最大值以及中间的一切

探索任何数据集的第一步通常是计算各种汇总统计量。最常见的汇总统计量可能是均值和标准差，它们允许你总结数据集中的“典型”值，但其他聚合也很有用（总和、乘积、中位数、最小值和最大值、分位数等）。

NumPy 有用于处理数组的快速内置聚合函数；我们将在这里讨论并尝试其中一些。

### 数组值求和

作为一个快速示例，考虑计算数组中所有值的总和。Python 本身可以使用内置的 `sum` 函数来完成此操作：

```
In [1]: import numpy as np
        rng = np.random.default_rng()

In [2]: L = rng.random(100)
        sum(L)
Out[2]: 52.76825337322368
```

其语法与 NumPy 的 `sum` 函数非常相似，在最简单的情况下结果相同：

```
In [3]: np.sum(L)
Out[3]: 52.76825337322366
```

然而，由于它在编译后的代码中执行操作，NumPy 版本的操作计算速度要快得多：

```
In [4]: big_array = rng.random(1000000)
        %timeit sum(big_array)
        %timeit np.sum(big_array)
Out[4]: 89.9 ms ± 233 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
        521 µs ± 8.37 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

不过要小心：`sum` 函数和 `np.sum` 函数并不完全相同，这有时会导致混淆！特别是，它们的可选参数具有不同的含义（`sum(x, 1)` 将总和初始化为 1，而 `np.sum(x, 1)` 沿轴 1 求和），并且 `np.sum` 能够感知多个数组维度，我们将在下一节中看到。

### 最小值和最大值

类似地，Python 有内置的 `min` 和 `max` 函数，用于查找任何给定数组的最小值和最大值：

```
In [5]: min(big_array), max(big_array)
Out[5]: (2.0114398036064074e-07, 0.9999997912802653)
```

NumPy 的相应函数具有类似的语法，并且同样运行得更快：

```
In [6]: np.min(big_array), np.max(big_array)
Out[6]: (2.0114398036064074e-07, 0.9999997912802653)

In [7]: %timeit min(big_array)
        %timeit np.min(big_array)
Out[7]: 72 ms ± 177 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
        564 µs ± 3.11 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

对于 `min`、`max`、`sum` 和其他几个 NumPy 聚合函数，一种更简洁的语法是使用数组对象本身的方法：

```
In [8]: print(big_array.min(), big_array.max(), big_array.sum())
Out[8]: 2.0114398036064074e-07 0.9999997912802653 499854.0273321711
```

在操作 NumPy 数组时，只要可能，请确保使用这些聚合的 NumPy 版本！

### 多维聚合

一种常见的聚合操作是沿行或列进行聚合。假设你有一些数据存储在二维数组中：

```
In [9]: M = rng.integers(0, 10, (3, 4))
        print(M)
Out[9]: [[0 3 1 2]
        [1 9 7 0]
        [4 8 3 7]]
```

NumPy 聚合将应用于多维数组的所有元素：

```
In [10]: M.sum()
Out[10]: 45
```

聚合函数接受一个额外的参数，指定聚合计算所沿的 *轴*。例如，我们可以通过指定 `axis=0` 来查找每列的最小值：

```
In [11]: M.min(axis=0)
Out[11]: array([0, 3, 1, 0])
```

该函数返回四个值，对应于四列数字。

类似地，我们可以找到每行的最大值：

```
In [12]: M.max(axis=1)
Out[12]: array([3, 9, 8])
```

这里指定轴的方式对于来自其他语言的用户来说可能令人困惑。*axis* 关键字指定将被 *折叠* 的数组维度，而不是将被返回的维度。因此，指定 `axis=0` 意味着轴 0 将被折叠：对于二维数组，每列内的值将被聚合。

### 其他聚合函数

NumPy 提供了其他几个具有类似 API 的聚合函数，并且大多数还有一个 NaN 安全的对应函数，它在计算结果时忽略缺失值（缺失值由特殊的 IEEE 浮点 NaN 值标记，参见第 16 章）。

表 7-1 提供了 NumPy 中可用的有用聚合函数列表。

表 7-1. NumPy 中可用的聚合函数

| 函数名 | NaN 安全版本 | 描述 |
|---|---|---|
| np.sum | np.nansum | 计算元素的总和 |
| np.prod | np.nanprod | 计算元素的乘积 |
| np.mean | np.nanmean | 计算元素的平均值 |
| np.std | np.nanstd | 计算标准差 |
| np.var | np.nanvar | 计算方差 |
| np.min | np.nanmin | 查找最小值 |
| np.max | np.nanmax | 查找最大值 |
| np.argmin | np.nanargmin | 查找最小值的索引 |
| np.argmax | np.nanargmax | 查找最大值的索引 |
| np.median | np.nanmedian | 计算元素的中位数 |
| np.percentile | np.nanpercentile | 计算元素的基于排名的统计量 |
| np.any | N/A | 评估是否有任何元素为真 |
| np.all | N/A | 评估是否所有元素都为真 |

在本书的其余部分，你将经常看到这些聚合函数。

### 示例：美国总统的平均身高是多少？

NumPy 中可用的聚合可以作为一组值的汇总统计量。作为一个小例子，让我们考虑所有美国总统的身高。这些数据在文件 *president_heights.csv* 中可用，这是一个由标签和值组成的逗号分隔列表：

```
In [13]: !head -4 data/president_heights.csv
Out[13]: order,name,height(cm)
        1,George Washington,189
        2,John Adams,170
        3,Thomas Jefferson,189
```

我们将使用 Pandas 包（我们将在第三部分更全面地探讨它）来读取文件并提取此信息（注意身高以厘米为单位）：

```
In [14]: import pandas as pd
        data = pd.read_csv('data/president_heights.csv')
        heights = np.array(data['height(cm)'])
        print(heights)
Out[14]: [189 170 189 163 183 171 185 168 173 183 173 173 175 178 183 193 178 173
        174 183 183 168 170 178 182 180 183 178 182 188 175 179 183 193 182 183
        177 185 188 188 182 185 191 182]
```

现在我们有了这个数据数组，我们可以计算各种汇总统计量：

```
In [15]: print("平均身高:          ", heights.mean())
        print("标准差:            ", heights.std())
        print("最小身高:          ", heights.min())
        print("最大身高:          ", heights.max())
Out[15]: 平均身高:           180.04545454545453
        标准差:             6.983599441335736
        最小身高:           163
        最大身高:           193
```

请注意，在每种情况下，聚合操作都将整个数组缩减为一个汇总值，这为我们提供了有关值分布的信息。我们可能还希望计算分位数：

```
In [16]: print("25% 分位数:       ", np.percentile(heights, 25))
        print("中位数:            ", np.median(heights))
        print("75% 分位数:       ", np.percentile(heights, 75))
```

## 第8章
数组计算：广播

我们在第6章中看到，NumPy的通用函数可以用来*向量化*操作，从而消除缓慢的Python循环。本章讨论*广播*：一套规则，允许NumPy在不同大小和形状的数组之间应用二元操作（例如，加法、减法、乘法等）。

### 广播简介

回想一下，对于相同大小的数组，二元操作是逐元素执行的：

```
In [1]: import numpy as np

In [2]: a = np.array([0, 1, 2])
        b = np.array([5, 5, 5])
        a + b
Out[2]: array([5, 6, 7])
```

广播允许在不同大小的数组上执行这些类型的二元操作——例如，我们可以同样轻松地将一个标量（可以将其视为零维数组）加到数组上：

```
In [3]: a + 5
Out[3]: array([5, 6, 7])
```

我们可以将此视为一个操作，它将值5拉伸或复制到数组[5, 5, 5]中，然后将结果相加。

我们可以类似地将这个想法扩展到更高维度的数组。观察将一维数组加到二维数组时的结果：

```
In [4]: M = np.ones((3, 3))
       M
Out[4]: array([[1., 1., 1.],
               [1., 1., 1.],
               [1., 1., 1.]])

In [5]: M + a
Out[5]: array([[1., 2., 3.],
               [1., 2., 3.],
               [1., 2., 3.]])
```

这里，一维数组a被拉伸或广播，跨越第二维度以匹配M的形状。

虽然这些例子相对容易理解，但更复杂的情况可能涉及两个数组的广播。考虑以下示例：

```
In [6]: a = np.arange(3)
       b = np.arange(3)[:, np.newaxis]

       print(a)
       print(b)
Out[6]: [0 1 2]
        [[0]
         [1]
         [2]]

In [7]: a + b
Out[7]: array([[0, 1, 2],
               [1, 2, 3],
               [2, 3, 4]])
```

就像之前我们拉伸或广播一个值以匹配另一个的形状一样，这里我们拉伸了*a*和*b*以匹配一个共同的形状，结果是一个二维数组！这些示例的几何可视化如图8-1所示。

浅色方框代表广播后的值。这种思考广播的方式可能会引发关于其内存使用效率的问题，但不用担心：NumPy广播实际上并不会在内存中复制广播后的值。尽管如此，当我们思考广播时，这可以作为一个有用的心智模型。

![](img/58a4eafa216fc6eb4342ecab236a2d16_92_0.png)

图8-1. NumPy广播的可视化（改编自*astroML文档*中发布的一个来源，并经许可使用）¹

### 广播规则

NumPy中的广播遵循一套严格的规则来确定两个数组之间的交互：

*规则1*
如果两个数组的维度数不同，则维度较少的数组的形状在其前导（左侧）用1填充。

*规则2*
如果两个数组在任何维度上的形状不匹配，则在该维度上形状等于1的数组被拉伸以匹配另一个形状。

*规则3*
如果在任何维度上大小不一致且都不等于1，则会引发错误。

为了使这些规则清晰，让我们详细考虑几个例子。

### 广播示例1

假设我们想将一个二维数组加到一个一维数组上：

```
In [8]: M = np.ones((2, 3))
       a = np.arange(3)
```

让我们考虑对这两个数组的操作，它们具有以下形状：

- M.shape是(2, 3)
- a.shape是(3,)

根据规则1，我们看到数组a的维度较少，因此我们在其左侧用1填充：

- M.shape保持(2, 3)
- a.shape变为(1, 3)

根据规则2，我们现在看到第一个维度不匹配，因此我们拉伸这个维度以匹配：

- M.shape保持(2, 3)
- a.shape变为(2, 3)

现在形状匹配了，我们看到最终的形状将是(2, 3)：

```
In [9]: M + a
Out[9]: array([[1., 2., 3.],
       [1., 2., 3.]])
```

### 广播示例2

现在让我们看一个两个数组都需要广播的例子：

```
In [10]: a = np.arange(3).reshape((3, 1))
        b = np.arange(3)
```

同样，我们将从确定数组的形状开始：

- a.shape是(3, 1)
- b.shape是(3,)

规则1说我们必须用1填充b的形状：

- a.shape保持(3, 1)
- b.shape变为(1, 3)

规则2告诉我们，我们必须将这些1中的每一个升级以匹配另一个数组的相应大小：

- a.shape变为(3, 3)
- b.shape变为(3, 3)

因为结果匹配，所以这些形状是兼容的。我们可以在这里看到这一点：

```
In [11]: a + b
Out[11]: array([[0, 1, 2],
               [1, 2, 3],
               [2, 3, 4]])
```

### 广播示例3

接下来，让我们看一个两个数组不兼容的例子：

```
In [12]: M = np.ones((3, 2))
        a = np.arange(3)
```

这与第一个示例的情况略有不同：矩阵M被转置了。这如何影响计算？数组的形状如下：

- M.shape是(3, 2)
- a.shape是(3,)

同样，规则1告诉我们必须用1填充a的形状：

- M.shape保持(3, 2)
- a.shape变为(1, 3)

根据规则2，a的第一个维度随后被拉伸以匹配M的维度：

- M.shape保持(3, 2)
- a.shape变为(3, 3)

现在我们遇到了规则3——最终的形状不匹配，因此这两个数组不兼容，我们可以通过尝试此操作来观察：

```
In [13]: M + a
ValueError: operands could not be broadcast together with shapes (3,2) (3,)
```

注意这里潜在的混淆：你可以想象通过，比如说，在右侧而不是左侧用1填充a的形状来使a和M兼容。但广播规则不是这样工作的！这种灵活性在某些情况下可能有用，但它会导致潜在的歧义区域。如果你想要右侧填充，你可以通过重塑数组来显式地做到这一点（我们将使用第5章中介绍的`np.newaxis`关键字）：

```
In [14]: a[:, np.newaxis].shape
Out[14]: (3, 1)

In [15]: M + a[:, np.newaxis]
Out[15]: array([[1., 1.],
               [2., 2.],
               [3., 3.]])
```

虽然我们这里一直关注+运算符，但这些广播规则适用于*任何*二元通用函数。例如，这里是`logaddexp(a, b)`函数，它比朴素方法更精确地计算`log(exp(a) + exp(b))`：

```
In [16]: np.logaddexp(M, a[:, np.newaxis])
Out[16]: array([[1.31326169, 1.31326169],
               [1.69314718, 1.69314718],
               [2.31326169, 2.31326169]])
```

有关许多可用通用函数的更多信息，请参阅第6章。

### 实践中的广播

广播操作构成了你在本书中看到的许多示例的核心。我们现在来看一些它们可能有用的实例。

### 数组居中

在第6章中，我们看到通用函数允许NumPy用户消除显式编写缓慢Python循环的需要。广播扩展了这种能力。数据科学中一个常见的例子是从数据数组中减去逐行均值。想象我们有一个包含10个观测值的数组，每个观测值由3个值组成。使用标准约定（参见第38章），我们将它存储在一个10 × 3的数组中：

```
In [17]: rng = np.random.default_rng(seed=1701)
        X = rng.random((10, 3))
```

我们可以使用`mean`聚合函数沿第一个维度计算每列的均值：

```
In [18]: Xmean = X.mean(0)
        Xmean
Out[18]: array([0.38503638, 0.36991443, 0.63896043])
```

现在我们可以通过减去均值来使X数组居中（这是一个广播操作）：

```
In [19]: X_centered = X - Xmean
```

为了再次确认我们操作正确，可以检查中心化后的数组均值是否接近零：

```
In [20]: X_centered.mean(0)
Out[20]: array([ 4.99600361e-17, -4.44089210e-17,  0.00000000e+00])
```

在机器精度范围内，均值现在为零。

### 绘制二维函数

广播功能常用于基于二维函数显示图像。若要定义函数 $z = f(x, y)$，可利用广播计算网格上各点的函数值：

```
In [21]: # x和y在0到5之间各有50个步长
        x = np.linspace(0, 5, 50)
        y = np.linspace(0, 5, 50)[:, np.newaxis]
        
        z = np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

我们将使用Matplotlib绘制这个二维数组，如图8-2所示（这些工具将在第28章详细讨论）：

```
In [22]: %matplotlib inline
        import matplotlib.pyplot as plt

In [23]: plt.imshow(z, origin='lower', extent=[0, 5, 0, 5])
        plt.colorbar();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_96_0.png)

结果呈现了该二维函数的直观可视化效果。

## 第9章
比较、掩码与布尔逻辑

本章介绍如何使用布尔掩码来检查和操作NumPy数组中的值。当你需要根据某些条件提取、修改、计数或以其他方式操作数组中的值时，就会用到掩码：例如，你可能希望统计所有大于特定值的数值，或移除所有超过某个阈值的异常值。在NumPy中，布尔掩码通常是完成这类任务最高效的方法。

### 示例：统计降雨天数

假设你有一组数据，表示某城市一年中每天的降水量。例如，这里我们将使用Pandas加载西雅图市2015年的每日降雨统计数据（详见第三部分）：

```
In [1]: import numpy as np
        from vega_datasets import data

        # 使用DataFrame操作提取降雨量为NumPy数组
        rainfall_mm = np.array(
            data.seattle_weather().set_index('date')['precipitation']['2015'])
        len(rainfall_mm)
Out[1]: 365
```

该数组包含365个值，记录了2015年1月1日至12月31日每日的降雨量（单位：毫米）。

作为初步可视化，让我们查看图9-1的降雨天数直方图，该图使用Matplotlib生成（我们将在第四部分更深入地探讨此工具）：

```
In [2]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

```
In [3]: plt.hist(rainfall_mm, 40);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_98_0.png)

这个直方图让我们对数据有了大致了解：尽管西雅图以多雨著称，但2015年该市绝大多数日子的实测降雨量接近零。但这并未很好地传达我们想了解的一些信息：例如，这一年有多少个雨天？这些雨天的平均降水量是多少？有多少天的降雨量超过10毫米？

一种方法是手动回答这些问题：我们可以遍历数据，每当遇到某个期望范围内的值时就增加计数器。但正如本章将讨论的，这种方法在编写代码时间和计算结果时间方面都非常低效。我们在第6章看到，NumPy的通用函数可以替代循环，对数组进行快速的逐元素算术运算；同样，我们可以使用其他通用函数对数组进行逐元素比较，然后处理结果以回答我们的问题。现在我们先搁置数据，讨论NumPy中使用掩码快速回答这类问题的一些通用工具。

### 比较运算符作为通用函数

第6章介绍了通用函数，特别关注了算术运算符。我们看到在数组上使用+、-、*、/和其他运算符会导致逐元素操作。NumPy还将比较运算符（如<（小于）和>（大于））实现为逐元素的通用函数。这些比较运算符的结果始终是布尔数据类型的数组。所有六种标准比较操作都可用：

```
In [4]: x = np.array([1, 2, 3, 4, 5])

In [5]: x < 3  # 小于
Out[5]: array([ True,  True, False, False, False])

In [6]: x > 3  # 大于
Out[6]: array([False, False, False,  True,  True])

In [7]: x <= 3  # 小于等于
Out[7]: array([ True,  True,  True, False, False])

In [8]: x >= 3  # 大于等于
Out[8]: array([False, False,  True,  True,  True])

In [9]: x != 3  # 不等于
Out[9]: array([ True,  True, False,  True,  True])

In [10]: x == 3  # 等于
Out[10]: array([False, False,  True, False, False])
```

也可以对两个数组进行逐元素比较，并包含复合表达式：

```
In [11]: (2 * x) == (x ** 2)
Out[11]: array([False,  True, False, False, False])
```

与算术运算符的情况一样，比较运算符在NumPy中被实现为通用函数；例如，当你写x < 3时，NumPy内部使用np.less(x, 3)。比较运算符及其等效通用函数的总结如下：

| 运算符 | 等效通用函数 | 运算符 | 等效通用函数 |
| :--- | :--- | :--- | :--- |
| == | np.equal | != | np.not_equal |
| < | np.less | <= | np.less_equal |
| > | np.greater | >= | np.greater_equal |

就像算术通用函数一样，这些函数适用于任何大小和形状的数组。这里是一个二维示例：

```
In [12]: rng = np.random.default_rng(seed=1701)
        x = rng.integers(10, size=(3, 4))
        x
Out[12]: array([[9, 4, 0, 3],
               [8, 6, 3, 1],
               [3, 7, 4, 0]])

In [13]: x < 6
Out[13]: array([[False,  True,  True,  True],
               [False, False,  True,  True],
               [ True, False,  True,  True]])
```

在每种情况下，结果都是一个布尔数组，NumPy提供了许多直接的模式来处理这些布尔结果。

### 使用布尔数组

给定一个布尔数组，你可以进行许多有用的操作。我们将使用之前创建的二维数组x：

```
In [14]: print(x)
Out[14]: [[9 4 0 3]
         [8 6 3 1]
         [3 7 4 0]]
```

### 统计条目

要统计布尔数组中True条目的数量，np.count_nonzero很有用：

```
In [15]: # 有多少个值小于6？
        np.count_nonzero(x < 6)
Out[15]: 8
```

我们看到有八个数组条目小于6。获取此信息的另一种方法是使用np.sum；在这种情况下，False被解释为0，True被解释为1：

```
In [16]: np.sum(x < 6)
Out[16]: 8
```

np.sum的好处是，像其他NumPy聚合函数一样，这个求和也可以沿行或列进行：

```
In [17]: # 每行有多少个值小于6？
        np.sum(x < 6, axis=1)
Out[17]: array([3, 2, 3])
```

这统计了矩阵每行中小于6的值的数量。

如果我们想快速检查是否有任何或所有值为True，可以使用（你猜对了）np.any或np.all：

```
In [18]: # 是否有任何值大于8？
        np.any(x > 8)
Out[18]: True

In [19]: # 是否有任何值小于零？
        np.any(x < 0)
Out[19]: False

In [20]: # 是否所有值都小于10？
        np.all(x < 10)
Out[20]: True

In [21]: # 是否所有值都等于6？
        np.all(x == 6)
Out[21]: False
```

np.all和np.any也可以沿特定轴使用。例如：

```
In [22]: # 每行的所有值是否都小于8？
        np.all(x < 8, axis=1)
Out[22]: array([False, False,  True])
```

这里第三行的所有元素都小于8，而其他行则不是这样。

最后，快速提醒一下：如第7章所述，Python有内置的sum、any和all函数。这些函数的语法与NumPy版本不同，并且特别要注意的是，在多维数组上使用时，这些操作可能会失败或产生非预期的结果。请确保在这些示例中使用 `np.sum`、`np.any` 和 `np.all`！

### 布尔运算符

我们已经了解了如何统计，例如，降雨量小于 20 毫米或大于 10 毫米的所有天数。但如果我们想知道降雨量大于 10 毫米且小于 20 毫米的天数有多少呢？我们可以使用 Python 的*位逻辑运算符* `&`、`|`、`^` 和 `~` 来实现这一点。与标准算术运算符类似，NumPy 将这些运算符重载为通用函数（ufuncs），它们可以对（通常是布尔型）数组进行逐元素操作。

例如，我们可以这样处理这类复合问题：

```
In [23]: np.sum((rainfall_mm > 10) & (rainfall_mm < 20))
Out[23]: 16
```

这告诉我们，有 16 天的降雨量在 10 到 20 毫米之间。

这里的括号很重要。由于运算符优先级规则，如果去掉括号，该表达式将按如下方式求值，这会导致错误：

```
rainfall_mm > (10 & rainfall_mm) < 20
```

让我们演示一个更复杂的表达式。利用德摩根定律，我们可以用不同的方式计算出相同的结果：

```
In [24]: np.sum(~( (rainfall_mm <= 10) | (rainfall_mm >= 20) ))
Out[24]: 16
```

在数组上结合使用比较运算符和布尔运算符，可以实现各种高效的逻辑运算。

下表总结了位布尔运算符及其等效的通用函数：

| 运算符 | 等效通用函数 | 运算符 | 等效通用函数 |
| :--- | :--- | :--- | :--- |
| `&` | `np.bitwise_and` | `|` | `np.bitwise_or` |
| `^` | `np.bitwise_xor` | `~` | `np.bitwise_not` |

使用这些工具，我们就可以开始回答关于天气数据的许多问题。以下是一些将布尔运算与聚合操作结合使用时可以计算出的结果示例：

```
In [25]: print("无雨天数: ", np.sum(rainfall_mm == 0))
        print("有雨天数: ", np.sum(rainfall_mm != 0))
        print("降雨量超过 10 毫米的天数: ", np.sum(rainfall_mm > 10))
        print("降雨量小于 5 毫米的雨天: ", np.sum((rainfall_mm > 0) & (rainfall_mm < 5)))
```

```
Out[25]: 无雨天数:  221
        有雨天数:     144
        降雨量超过 10 毫米的天数:  34
        降雨量小于 5 毫米的雨天:     83
```

### 布尔数组作为掩码

在上一节中，我们研究了直接在布尔数组上计算的聚合操作。一种更强大的模式是使用布尔数组作为掩码，来选择数据本身的特定子集。让我们回到之前的 x 数组：

```
In [26]: x
Out[26]: array([[9, 4, 0, 3],
               [8, 6, 3, 1],
               [3, 7, 4, 0]])
```

假设我们想要一个包含数组中所有小于 5 的值的数组。正如我们已经看到的，我们可以很容易地获得这个条件的布尔数组：

```
In [27]: x < 5
Out[27]: array([[False,  True,  True,  True],
               [False, False,  True,  True],
               [ True, False,  True,  True]])
```

现在，要从数组中*选择*这些值，我们只需在这个布尔数组上进行索引；这被称为*掩码*操作：

```
In [28]: x[x < 5]
Out[28]: array([4, 0, 3, 3, 1, 3, 4, 0])
```

返回的是一个一维数组，其中填充了所有满足此条件的值；换句话说，就是掩码数组为 True 的位置上的所有值。

然后我们可以自由地对这些值进行所需的运算。例如，我们可以计算西雅图降雨数据的一些相关统计信息：

```
In [29]: # 构建所有雨天的掩码
        rainy = (rainfall_mm > 0)

        # 构建所有夏季天数的掩码（6月21日是第172天）
        days = np.arange(365)
        summer = (days > 172) & (days < 262)

        print("2015年雨天的中位降水量 (mm): ",
              np.median(rainfall_mm[rainy]))
        print("2015年夏季天数的中位降水量 (mm): ",
              np.median(rainfall_mm[summer]))
        print("2015年夏季天数的最大降水量 (mm): ",
              np.max(rainfall_mm[summer]))
        print("非夏季雨天的中位降水量 (mm):",
              np.median(rainfall_mm[rainy & ~summer]))
```

```
Out[29]: 2015年雨天的中位降水量 (mm): 3.8
        2015年夏季天数的中位降水量 (mm): 0.0
        2015年夏季天数的最大降水量 (mm): 32.5
        非夏季雨天的中位降水量 (mm): 4.1
```

通过结合布尔运算、掩码操作和聚合操作，我们可以非常快速地回答关于数据集的这类问题。

### 使用关键字 and/or 与运算符 &/|

一个常见的困惑点是关键字 `and` 和 `or` 与运算符 `&` 和 `|` 之间的区别。什么时候应该使用其中一个而不是另一个？

区别在于：`and` 和 `or` 对整个对象进行操作，而 `&` 和 `|` 对对象内的元素进行操作。

当你使用 `and` 或 `or` 时，相当于要求 Python 将对象视为一个单一的布尔实体。在 Python 中，所有非零整数都会被评估为 `True`。因此：

```
In [30]: bool(42), bool(0)
Out[30]: (True, False)

In [31]: bool(42 and 0)
Out[31]: False

In [32]: bool(42 or 0)
Out[32]: True
```

当你在整数上使用 `&` 和 `|` 时，表达式会操作元素的位表示，将 `and` 或 `or` 应用于组成数字的各个位：

```
In [33]: bin(42)
Out[33]: '0b101010'

In [34]: bin(59)
Out[34]: '0b111011'

In [35]: bin(42 & 59)
Out[35]: '0b101010'

In [36]: bin(42 | 59)
Out[36]: '0b111011'
```

请注意，二进制表示的对应位是按顺序进行比较以产生结果的。

当你在 NumPy 中有一个布尔值数组时，这可以被视为一个位串，其中 1 = True，0 = False，`&` 和 `|` 的操作方式将与前面的示例类似：

```
In [37]: A = np.array([1, 0, 1, 0, 1, 0], dtype=bool)
        B = np.array([1, 1, 1, 0, 1, 1], dtype=bool)
        A | B
Out[37]: array([ True,  True,  True, False,  True,  True])
```

但如果你在这些数组上使用 `or`，它将尝试评估整个数组对象的真值或假值，这不是一个明确定义的值：

```
In [38]: A or B
ValueError: The truth value of an array with more than one element is
        > ambiguous.
        a.any() or a.all()
```

类似地，在评估给定数组上的布尔表达式时，你应该使用 `|` 或 `&`，而不是 `or` 或 `and`：

```
In [39]: x = np.arange(10)
        (x > 4) & (x < 8)
Out[39]: array([False, False, False, False, False,  True,  True,  True, False,
        False])
```

尝试评估整个数组的真值或假值将导致与我们之前看到的相同的 ValueError：

```
In [40]: (x > 4) and (x < 8)
ValueError: The truth value of an array with more than one element is
        > ambiguous.
        a.any() or a.all()
```

所以，请记住这一点：`and` 和 `or` 对整个对象执行单个布尔评估，而 `&` 和 `|` 对对象的内容（各个位或字节）执行多个布尔评估。对于布尔型 NumPy 数组，后者几乎总是所需的操作。

## 第 10 章
### 花式索引

前面的章节讨论了如何使用简单索引（例如 `arr[0]`）、切片（例如 `arr[:5]`）和布尔掩码（例如 `arr[arr > 0]`）来访问和修改数组的部分内容。在本章中，我们将探讨另一种数组索引风格，称为*花式*或*向量化*索引，其中我们传递索引数组来代替单个标量。这使我们能够非常快速地访问和修改数组值的复杂子集。

### 探索花式索引

花式索引在概念上很简单：它意味着传递一个索引数组来一次访问多个数组元素。例如，考虑以下数组：

```
In [1]: import numpy as np
        rng = np.random.default_rng(seed=1701)

        x = rng.integers(100, size=10)
        print(x)
Out[1]: [90 40  9 30 80 67 39 15 33 79]
```

假设我们想访问三个不同的元素。我们可以这样做：

```
In [2]: [x[3], x[7], x[2]]
Out[2]: [30, 15, 9]
```

或者，我们可以传递一个索引列表或数组来获得相同的结果：

```
In [3]: ind = [3, 7, 4]
        x[ind]
Out[3]: array([30, 15, 80])
```

当使用索引数组时，结果的形状反映的是*索引数组*的形状，而不是*被索引数组*的形状：

### 组合索引

为了实现更强大的操作，花式索引可以与我们已知的其他索引方案结合使用。例如，给定数组 X：

```
In [9]: print(X)
Out[9]: [[ 0  1  2  3]
         [ 4  5  6  7]
         [ 8  9 10 11]]
```

我们可以组合花式索引和简单索引：

```
In [10]: X[2, [2, 0, 1]]
Out[10]: array([10,  8,  9])
```

我们也可以将花式索引与切片结合：

```
In [11]: X[1:, [2, 0, 1]]
Out[11]: array([[ 6,  4,  5],
       [10,  8,  9]])
```

我们还可以将花式索引与掩码结合：

```
In [12]: mask = np.array([True, False, True, False])
        X[row[:, np.newaxis], mask]
Out[12]: array([[ 0,  2],
       [ 4,  6],
       [ 8, 10]])
```

所有这些索引选项的组合，提供了一套非常灵活的操作，用于高效地访问和修改数组值。

### 示例：选择随机点

花式索引的一个常见用途是从矩阵中选择行的子集。例如，我们可能有一个 $N \times D$ 的矩阵，表示 $D$ 维空间中的 $N$ 个点，比如下面这些从二维正态分布中抽取的点：

```
In [13]: mean = [0, 0]
        cov = [[1, 2],
               [2, 5]]
        X = rng.multivariate_normal(mean, cov, 100)
        X.shape
Out[13]: (100, 2)
```

使用我们将在第四部分讨论的绘图工具，我们可以将这些点可视化为散点图（图 10-1）。

```
In [14]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')

        plt.scatter(X[:, 0], X[:, 1]);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_108_0.png)

图 10-1. 正态分布的点

让我们使用花式索引来选择 20 个随机点。我们将首先选择 20 个不重复的随机索引，然后使用这些索引来选择原始数组的一部分：

```
In [15]: indices = np.random.choice(X.shape[0], 20, replace=False)
        indices
Out[15]: array([82, 84, 10, 55, 14, 33,  4, 16, 34, 92, 99, 64,  8, 76, 68, 18, 59,
        80, 87, 90])
```

```
In [16]: selection = X[indices]  # 这里使用了花式索引
        selection.shape
Out[16]: (20, 2)
```

现在，为了查看哪些点被选中，让我们在选中的点位置上叠加绘制大圆圈（见图 10-2）。

```
In [17]: plt.scatter(X[:, 0], X[:, 1], alpha=0.3)
        plt.scatter(selection[:, 0], selection[:, 1],
                   facecolor='none', edgecolor='black', s=200);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_109_0.png)

图 10-2. 点的随机选择

这种策略通常用于快速划分数据集，这在统计模型验证的训练/测试集划分（见第 39 章）以及回答统计问题的抽样方法中经常需要。

### 使用花式索引修改值

正如花式索引可用于访问数组的部分内容，它也可用于修改数组的部分内容。例如，假设我们有一个索引数组，并希望将数组中对应的项设置为某个值：

```
In [18]: x = np.arange(10)
        i = np.array([2, 1, 8, 4])
        x[i] = 99
        print(x)
Out[18]: [ 0 99 99  3 99  5  6  7 99  9]
```

我们可以使用任何赋值类型的运算符来实现这一点。例如：

```
In [19]: x[i] -= 10
        print(x)
Out[19]: [ 0 89 89  3 89  5  6  7 89  9]
```

但是，请注意，使用这些操作时，重复的索引可能会导致一些潜在的意外结果。考虑以下情况：

```
In [20]: x = np.zeros(10)
        x[[0, 0]] = [4, 6]
        print(x)
Out[20]: [6. 0. 0. 0. 0. 0. 0. 0. 0. 0.]
```

4 去哪里了？这个操作首先将 x[0] 赋值为 4，然后将 x[0] 赋值为 6。结果当然是 x[0] 包含值 6。

这很合理，但考虑这个操作：

```
In [21]: i = [2, 3, 3, 4, 4, 4]
        x[i] += 1
        x
Out[21]: array([6., 0., 1., 1., 1., 0., 0., 0., 0., 0.])
```

你可能期望 x[3] 的值为 2，x[4] 的值为 3，因为这是每个索引重复的次数。为什么不是这样呢？从概念上讲，这是因为 x[i] += 1 是 x[i] = x[i] + 1 的简写。x[i] + 1 被计算，然后结果被赋值给 x 中的索引。考虑到这一点，发生多次的不是增量操作，而是赋值操作，这导致了相当不直观的结果。

那么，如果你想要另一种行为，即操作被重复执行呢？为此，你可以使用 ufunc 的 `at` 方法，并执行以下操作：

```
In [22]: x = np.zeros(10)
        np.add.at(x, i, 1)
        print(x)
Out[22]: [0. 0. 1. 2. 3. 0. 0. 0. 0. 0.]
```

`at` 方法在指定的索引（此处为 i）处，使用指定的值（此处为 1）就地应用给定的运算符。另一个精神上类似的方法是 ufunc 的 `reduceat` 方法，你可以在 NumPy 文档中阅读相关内容。

### 示例：数据分箱

你可以利用这些想法来高效地对数据进行自定义分箱计算。例如，假设我们有 100 个值，并希望快速找到它们落在哪个箱（bin）中。我们可以使用 `ufunc.at` 来计算，如下所示：

```
In [23]: rng = np.random.default_rng(seed=1701)
        x = rng.normal(size=100)

        # 手动计算直方图
        bins = np.linspace(-5, 5, 20)
        counts = np.zeros_like(bins)

        # 为每个 x 找到合适的箱
        i = np.searchsorted(bins, x)

        # 将这些箱中的每个都加 1
        np.add.at(counts, i, 1)
```

现在，`counts` 反映了每个箱内的点数——换句话说，就是一个直方图（见图 10-3）。

```
In [24]: # 绘制结果
        plt.plot(bins, counts, drawstyle='steps');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_111_0.png)

当然，每次想绘制直方图时都这样做会很不方便。这就是为什么 Matplotlib 提供了 `plt.hist` 例程，它用一行代码就能完成同样的工作：

```
plt.hist(x, bins, histtype='step');
```

这个函数将创建一个与刚才所示几乎相同的图。为了计算分箱，Matplotlib 使用了 `np.histogram` 函数，它执行的计算与我们之前所做的非常相似。让我们在这里比较一下两者：

```
In [25]: print(f"NumPy histogram ({len(x)} points):")
        %timeit counts, edges = np.histogram(x, bins)

        print(f"Custom histogram ({len(x)} points):")
        %timeit np.add.at(counts, np.searchsorted(bins, x), 1)
Out[25]: NumPy histogram (100 points):
        33.8 µs ± 311 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)
        Custom histogram (100 points):
        17.6 µs ± 113 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

我们自己的一行算法比 NumPy 中的优化算法快两倍！怎么会这样呢？如果你深入研究 `np.histogram` 的源代码（你可以在 IPython 中输入 `np.histogram??` 来查看），你会发现它比我们之前所做的简单搜索与计数；这是因为NumPy的算法更加灵活，特别是当数据点数量变得庞大时，其设计能带来更好的性能：

```
In [26]: x = rng.normal(size=1000000)
        print(f"NumPy histogram ({len(x)} points):")
        %timeit counts, edges = np.histogram(x, bins)

        print(f"Custom histogram ({len(x)} points):")
        %timeit np.add.at(counts, np.searchsorted(bins, x), 1)
Out[26]: NumPy histogram (1000000 points):
         84.4 ms ± 2.82 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
         Custom histogram (1000000 points):
         128 ms ± 2.04 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

这个对比表明，算法效率几乎从来不是一个简单的问题。一个对大数据集高效的算法，对于小数据集并不总是最佳选择，反之亦然（参见第11章）。但是，自己编写这个算法的优势在于，一旦理解了这些基本方法，你的潜力将无可限量：你不再受限于内置例程，而是可以创建自己的方法来探索数据。在数据密集型应用中高效使用Python的关键，不仅在于了解像`np.histogram`这样的通用便捷例程及其适用场景，还在于知道在需要更精确行为时如何利用底层功能。

## 第11章
排序数组

到目前为止，我们主要关注的是使用NumPy访问和操作数组数据的工具。本章涵盖了与NumPy数组中值排序相关的算法。这些算法是计算机科学入门课程中的热门话题：如果你曾经上过这类课程，你可能曾梦到过（或者，根据你的性情，也可能是噩梦）*插入排序*、*选择排序*、*归并排序*、*快速排序*、*冒泡排序*等等。所有这些都是完成类似任务的方法：对列表或数组中的值进行排序。

Python有几个用于排序列表和其他可迭代对象的内置函数和方法。`sorted`函数接受一个列表并返回其排序后的版本：

```
In [1]: L = [3, 1, 4, 1, 5, 9, 2, 6]
        sorted(L)  # returns a sorted copy
Out[1]: [1, 1, 2, 3, 4, 5, 6, 9]
```

相比之下，列表的`sort`方法会原地排序列表：

```
In [2]: L.sort()  # acts in-place and returns None
        print(L)
Out[2]: [1, 1, 2, 3, 4, 5, 6, 9]
```

Python的排序方法非常灵活，可以处理任何可迭代对象。例如，这里我们对一个字符串进行排序：

```
In [3]: sorted('python')
Out[3]: ['h', 'n', 'o', 'p', 't', 'y']
```

这些内置的排序方法很方便，但如前所述，Python值的动态性意味着它们的性能不如专门为数字均匀数组设计的例程。这就是NumPy排序例程的用武之地。

### NumPy中的快速排序：np.sort和np.argsort

`np.sort`函数类似于Python内置的`sorted`函数，它将高效地返回数组的排序副本：

```
In [4]: import numpy as np

        x = np.array([2, 1, 4, 3, 5])
        np.sort(x)
Out[4]: array([1, 2, 3, 4, 5])
```

与Python列表的`sort`方法类似，你也可以使用数组的`sort`方法对数组进行原地排序：

```
In [5]: x.sort()
        print(x)
Out[5]: [1 2 3 4 5]
```

一个相关的函数是`argsort`，它返回的是排序后元素的*索引*：

```
In [6]: x = np.array([2, 1, 4, 3, 5])
        i = np.argsort(x)
        print(i)
Out[6]: [1 0 3 2 4]
```

这个结果的第一个元素给出了最小元素的索引，第二个值给出了第二小元素的索引，依此类推。如果需要，这些索引随后可以（通过花式索引）用于构建排序后的数组：

```
In [7]: x[i]
Out[7]: array([1, 2, 3, 4, 5])
```

你将在本章后面看到`argsort`的一个应用。

### 沿行或列排序

NumPy排序算法的一个有用特性是能够使用`axis`参数沿多维数组的特定行或列进行排序。例如：

```
In [8]: rng = np.random.default_rng(seed=42)
        X = rng.integers(0, 10, (4, 6))
        print(X)
Out[8]: [[0 7 6 4 4 8]
         [0 6 2 0 5 9]
         [7 7 7 7 5 1]
         [8 4 5 3 1 9]]
```

```
In [9]: # sort each column of X
        np.sort(X, axis=0)
Out[9]: array([[0, 4, 2, 0, 1, 1],
               [0, 6, 5, 3, 4, 8],
               [7, 7, 6, 4, 5, 9],
               [8, 7, 7, 7, 5, 9]])
```

```
In [10]: # sort each row of X
        np.sort(X, axis=1)
Out[10]: array([[0, 4, 4, 6, 7, 8],
               [0, 0, 2, 5, 6, 9],
               [1, 5, 7, 7, 7, 7],
               [1, 3, 4, 5, 8, 9]])
```

请记住，这会将每一行或每一列视为一个独立的数组，行或列值之间的任何关系都将丢失！

### 部分排序：分区

有时我们并不关心对整个数组进行排序，而只是想找到数组中最小的$k$个值。NumPy通过`np.partition`函数实现了这一点。`np.partition`接受一个数组和一个数字$k$；结果是一个新数组，其中最小的$k$个值位于分区的左侧，其余值位于右侧：

```
In [11]: x = np.array([7, 2, 3, 1, 6, 5, 4])
        np.partition(x, 3)
Out[11]: array([2, 1, 3, 4, 6, 5, 7])
```

请注意，结果数组中的前三个值是数组中最小的三个，其余数组位置包含剩余值。在两个分区内部，元素的顺序是任意的。

类似于排序，我们可以沿多维数组的任意轴进行分区：

```
In [12]: np.partition(X, 2, axis=1)
Out[12]: array([[0, 4, 4, 7, 6, 8],
               [0, 0, 2, 6, 5, 9],
               [1, 5, 7, 7, 7, 7],
               [1, 3, 4, 5, 8, 9]])
```

结果是一个数组，其中每行的前两个位置包含该行的最小值，其余值填充剩余位置。

最后，正如存在计算排序索引的`np.argsort`函数一样，也存在计算分区索引的`np.argpartition`函数。我们将在下一节中看到这两者的实际应用。

### 示例：k-近邻

让我们快速看看如何使用沿多个轴的`argsort`函数来找到一组点中每个点的最近邻。我们将从在二维平面上创建10个随机点开始。按照标准惯例，我们将这些点排列成一个10 × 2的数组：

```
In [13]: X = rng.random((10, 2))
```

为了了解这些点的样子，让我们快速生成一个散点图（见图11-1）。

```
In [14]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        plt.scatter(X[:, 0], X[:, 1], s=100);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_116_0.png)

现在我们将计算每对点之间的距离。回想一下，两点之间的平方距离是每个维度上差值的平方和；使用NumPy提供的高效广播（第8章）和聚合（第7章）例程，我们可以在一行代码中计算出平方距离矩阵：

```
In [15]: dist_sq = np.sum((X[:, np.newaxis] - X[np.newaxis, :]) ** 2, axis=-1)
```

这个操作包含了很多内容，如果你不熟悉NumPy的广播规则，可能会有点困惑。当你遇到这样的代码时，将其分解为各个步骤会很有帮助：

```
In [16]: # for each pair of points, compute differences in their coordinates
        differences = X[:, np.newaxis] - X[np.newaxis, :]
        differences.shape
Out[16]: (10, 10, 2)
```

```
In [17]: # square the coordinate differences
        sq_differences = differences ** 2
        sq_differences.shape
Out[17]: (10, 10, 2)

In [18]: # sum the coordinate differences to get the squared distance
        dist_sq = sq_differences.sum(-1)
        dist_sq.shape
Out[18]: (10, 10)
```

作为对我们逻辑的快速检查，我们应该看到这个矩阵的对角线（即每个点与其自身之间的距离集合）全为零：

```
In [19]: dist_sq.diagonal()
Out[19]: array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])
```

有了成对的平方距离，我们现在可以使用`np.argsort`沿每一行进行排序。最左边的列将给出最近邻的索引：

```
In [20]: nearest = np.argsort(dist_sq, axis=1)
        print(nearest)
Out[20]: [[0 9 3 5 4 8 1 6 2 7]
         [1 7 2 6 4 8 3 0 9 5]
         [2 7 1 6 4 3 8 0 9 5]
         [3 0 4 5 9 6 1 2 8 7]
         [4 6 3 1 2 7 0 5 9 8]
         [5 9 3 0 4 6 8 1 2 7]
         [6 4 2 1 7 3 0 5 9 8]
         [7 2 1 6 4 3 8 0 9 5]
         [8 0 1 9 3 4 7 2 6 5]
         [9 0 5 3 4 8 6 1 2 7]]
```

请注意，第一列按顺序给出了数字0到9：这是因为每个点的最近邻是其自身，正如我们所预期的那样。

通过在这里使用完整排序，我们实际上做了比需要更多的工作。如果我们只对最近的$k$个邻居感兴趣，我们只需要对每一行进行分区，使得最小的$k + 1$个平方距离排在前面，更大的距离填充数组的剩余位置。我们可以使用`np.argpartition`函数来完成：

```
In [21]: K = 2
        nearest_partition = np.argpartition(dist_sq, K + 1, axis=1)
```

为了可视化这个邻居网络，让我们快速绘制这些点以及从每个点到其两个最近邻的连接线（见图11-2）。

```
In [22]: plt.scatter(X[:, 0], X[:, 1], s=100)

        # draw lines from each point to its two nearest neighbors
        K = 2
```

for i in range(X.shape[0]):
    for j in nearest_partition[i, :K+1]:
        # 从 X[i] 到 X[j] 绘制一条线
        # 使用一些 zip 技巧来实现：
        plt.plot(*zip(X[j], X[i]), color='black')

![](img/58a4eafa216fc6eb4342ecab236a2d16_118_0.png)

图中的每个点都与其两个最近邻点相连。乍一看，有些点似乎有超过两条线从其发出，这可能显得有些奇怪：这是因为，如果点 A 是点 B 的两个最近邻点之一，这并不一定意味着点 B 也是点 A 的两个最近邻点之一。

尽管这种方法的广播和逐行排序可能看起来不如编写一个循环那么直接，但事实证明，这是在 Python 中处理此类数据的一种非常高效的方式。你可能会想通过手动遍历数据并单独对每组邻居进行排序来执行相同类型的操作，但这几乎肯定会比我们使用的向量化版本产生更慢的算法。这种方法的美妙之处在于，它的编写方式与输入数据的大小无关：我们可以同样轻松地计算任意维度中 100 个或 1,000,000 个点之间的邻居关系，而代码看起来是一样的。

最后，我要指出的是，在进行非常大规模的最近邻搜索时，存在基于树和/或近似的算法，其扩展性可以达到 $O[N \log N]$ 或更好，而不是暴力算法的 $O[N^2]$。其中一个例子是 KD-Tree，它在 Scikit-Learn 中实现。

## 第 12 章
结构化数据：NumPy 的结构化数组

虽然我们的数据通常可以很好地用同质值数组来表示，但有时情况并非如此。本章演示了 NumPy 的 *结构化数组* 和 *记录数组* 的使用，它们为复合、异构数据提供了高效的存储。虽然这里展示的模式对于简单操作很有用，但这类场景通常适合使用 Pandas DataFrame，我们将在第三部分中探讨。

```
In [1]: import numpy as np
```

假设我们有关于若干人的几类数据（例如，姓名、年龄和体重），并且我们希望将这些值存储起来以在 Python 程序中使用。可以将它们存储在三个单独的数组中：

```
In [2]: name = ['Alice', 'Bob', 'Cathy', 'Doug']
        age = [25, 45, 37, 19]
        weight = [55.0, 85.5, 68.0, 61.5]
```

但这有点笨拙。这里没有任何东西告诉我们这三个数组是相关的；NumPy 的结构化数组允许我们通过使用单个结构来存储所有这些数据，从而更自然地做到这一点。

回想一下，我们之前使用如下表达式创建了一个简单的数组：

```
In [3]: x = np.zeros(4, dtype=int)
```

我们可以类似地使用复合数据类型规范来创建一个结构化数组：

```
In [4]: # 为结构化数组使用复合数据类型
        data = np.zeros(4, dtype={'names':('name', 'age', 'weight'),
                                'formats':('U10', 'i4', 'f8')})
```

```
print(data.dtype)
Out[4]: [('name', '<U10'), ('age', '<i4'), ('weight', '<f8')]
```

这里 'U10' 转换为“最大长度为 10 的 Unicode 字符串”，'i4' 转换为“4 字节（即 32 位）整数”，'f8' 转换为“8 字节（即 64 位）浮点数”。我们将在下一节讨论这些类型代码的其他选项。

现在我们已经创建了一个空的容器数组，我们可以用我们的值列表来填充这个数组：

```
In [5]: data['name'] = name
        data['age'] = age
        data['weight'] = weight
        print(data)
Out[5]: [('Alice', 25, 55. ) ('Bob', 45, 85.5) ('Cathy', 37, 68. )
        ('Doug', 19, 61.5)]
```

正如我们所希望的，数据现在方便地排列在一个结构化数组中。

结构化数组的便利之处在于，我们现在可以通过索引或名称来引用值：

```
In [6]: # 获取所有姓名
        data['name']
Out[6]: array(['Alice', 'Bob', 'Cathy', 'Doug'], dtype='<U10')
```

```
In [7]: # 获取第一行数据
        data[0]
Out[7]: ('Alice', 25, 55.)
```

```
In [8]: # 从最后一行获取姓名
        data[-1]['name']
Out[8]: 'Doug'
```

使用布尔掩码，我们甚至可以执行一些更复杂的操作，例如按年龄进行过滤：

```
In [9]: # 获取年龄在 30 岁以下的姓名
        data[data['age'] < 30]['name']
Out[9]: array(['Alice', 'Doug'], dtype='<U10')
```

如果你想执行比这些更复杂的操作，你可能应该考虑使用 Pandas 包，这将在第四部分中介绍。正如你将看到的，Pandas 提供了一个 DataFrame 对象，这是一个建立在 NumPy 数组之上的结构，它提供了各种有用的数据操作功能，类似于你在这里看到的，以及更多更多。

### 探索结构化数组的创建

结构化数组的数据类型可以通过多种方式指定。早些时候，我们看到了字典方法：

```
In [10]: np.dtype({'names':('name', 'age', 'weight'),
             'formats':('U10', 'i4', 'f8')})
Out[10]: dtype([('name', '<U10'), ('age', '<i4'), ('weight', '<f8')])
```

为了清晰起见，数值类型可以使用 Python 类型或 NumPy dtypes 来指定：

```
In [11]: np.dtype({'names':('name', 'age', 'weight'),
             'formats':((np.str_, 10), int, np.float32)})
Out[11]: dtype([('name', '<U10'), ('age', '<i8'), ('weight', '<f4')])
```

复合类型也可以指定为元组列表：

```
In [12]: np.dtype([('name', 'S10'), ('age', 'i4'), ('weight', 'f8')])
Out[12]: dtype([('name', 'S10'), ('age', '<i4'), ('weight', '<f8')])
```

如果你不关心类型的名称，你可以只在逗号分隔的字符串中指定类型：

```
In [13]: np.dtype('S10,i4,f8')
Out[13]: dtype([('f0', 'S10'), ('f1', '<i4'), ('f2', '<f8')])
```

缩短的字符串格式代码可能不是立即直观的，但它们建立在简单的原则之上。第一个（可选）字符 < 或 > 分别表示“小端序”或“大端序”，并指定了有效位的排序约定。下一个字符指定数据类型：字符、字节、整数、浮点数等（见表 12-1）。最后一个或多个字符表示对象的大小（以字节为单位）。

表 12-1. NumPy 数据类型

| 字符 | 描述 | 示例 |
| :--- | :--- | :--- |
| 'b' | 字节 | np.dtype('b') |
| 'i' | 有符号整数 | np.dtype('i4') == np.int32 |
| 'u' | 无符号整数 | np.dtype('u1') == np.uint8 |
| 'f' | 浮点数 | np.dtype('f8') == np.float64 |
| 'c' | 复数浮点数 | np.dtype('c16') == np.complex128 |
| 'S', 'a' | 字符串 | np.dtype('S5') |
| 'U' | Unicode 字符串 | np.dtype('U') == np.str_ |
| 'V' | 原始数据（void） | np.dtype('V') == np.void |

### 更高级的复合类型

可以定义更高级的复合类型。例如，你可以创建一个类型，其中每个元素包含一个值数组或矩阵。在这里，我们将创建一个数据类型，其 mat 组件由一个 3 × 3 浮点矩阵组成：

```
In [14]: tp = np.dtype([('id', 'i8'), ('mat', 'f8', (3, 3))])
        X = np.zeros(1, dtype=tp)
        print(X[0])
        print(X['mat'][0])
Out[14]: (0, [[0., 0., 0.], [0., 0., 0.], [0., 0., 0.]])
        [[0. 0. 0.]
         [0. 0. 0.]
         [0. 0. 0.]]
```

现在 X 数组中的每个元素都由一个 id 和一个 3 × 3 矩阵组成。为什么你会使用这个而不是简单的多维数组，或者可能是 Python 字典？一个原因是这个 NumPy dtype 直接映射到 C 结构定义，因此包含数组内容的缓冲区可以在适当编写的 C 程序中直接访问。如果你发现自己正在为处理结构化数据的遗留 C 或 Fortran 库编写 Python 接口，结构化数组可以提供一个强大的接口。

### 记录数组：结构化数组的变体

NumPy 还提供了记录数组（np.recarray 类的实例），它们与刚才描述的结构化数组几乎完全相同，但有一个额外的功能：字段可以作为属性而不是字典键来访问。回想一下，我们之前通过编写以下代码来访问示例数据集中的年龄：

```
In [15]: data['age']
Out[15]: array([25, 45, 37, 19], dtype=int32)
```

如果我们改为将数据视为记录数组，我们可以用更少的按键次数来访问它：

```
In [16]: data_rec = data.view(np.recarray)
        data_rec.age
Out[16]: array([25, 45, 37, 19], dtype=int32)
```

缺点是，对于记录数组，即使使用相同的语法，访问字段也会有一些额外的开销：

```
In [17]: %timeit data['age']
        %timeit data_rec['age']
        %timeit data_rec.age
Out[17]: 121 ns ± 1.4 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
        2.41 µs ± 15.7 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
        3.98 µs ± 20.5 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

更便捷的符号表示是否值得付出这点（轻微的）开销，取决于你自身的应用需求。

### 转向 Pandas

本章关于结构化数组和记录数组的内容特意安排在本书这部分的末尾，因为它能很好地引出我们将要介绍的下一个包：Pand。结构化数组在某些情况下会派上用场，例如当你使用 NumPy 数组映射到 C、Fortran 或其他语言的二进制数据格式时。但对于日常的结构化数据处理，Pandas 包是更好的选择；我们将在后续章节中深入探讨它。

## 第三部分

### 使用 Pandas 进行数据操作

在第二部分中，我们深入探讨了 NumPy 及其 `ndarray` 对象，它使得在 Python 中能够高效地存储和操作密集型类型化数组。在此基础上，我们将深入研究 Pandas 库提供的数据结构。Pandas 是一个构建在 NumPy 之上的较新包，它提供了 `DataFrame` 的高效实现。`DataFrame` 本质上是带有行和列标签的多维数组，通常包含异构类型和/或缺失数据。除了为带标签的数据提供便捷的存储接口外，Pandas 还实现了许多强大的数据操作，这些操作对于数据库框架和电子表格程序的用户来说都很熟悉。

正如我们所看到的，NumPy 的 `ndarray` 数据结构为数值计算任务中常见的那种整洁、组织良好的数据提供了基本特性。虽然它很好地实现了这一目的，但当我们需要更大的灵活性（例如，为数据附加标签、处理缺失数据等）以及尝试那些无法很好地映射到逐元素广播的操作（例如，分组、透视等）时，它的局限性就显现出来了，而这些操作都是分析我们周围世界中以多种形式存在的、结构不那么规整的数据的重要组成部分。Pandas，特别是其 `Series` 和 `DataFrame` 对象，建立在 NumPy 数组结构之上，为这些占据了数据科学家大量时间的“数据整理”任务提供了高效的访问方式。

在本书的这一部分，我们将重点介绍有效使用 `Series`、`DataFrame` 及相关结构的机制。我们将在适当的时候使用来自真实数据集的示例，但这些示例本身不一定是重点。

![](img/58a4eafa216fc6eb4342ecab236a2d16_125_0.png)

在你的系统上安装 Pandas 需要 NumPy，如果你从源代码构建该库，你将需要相应的工具来编译 Pandas 所依赖的 C 和 Cython 源代码。有关安装过程的详细信息，请参阅 [Pandas 文档](https://pandas.pydata.org/docs/)。如果你遵循了[前言](https://example.com/preface)中概述的建议并使用了 Anaconda 堆栈，那么你已经安装了 Pandas。

一旦安装了 Pandas，你就可以导入它并检查版本；以下是本书使用的版本：

```python
In [1]: import pandas
        pandas.__version__
Out[1]: '1.3.5'
```

正如我们通常使用别名 `np` 导入 NumPy 一样，我们将使用别名 `pd` 导入 Pandas：

```python
In [2]: import pandas as pd
```

本书的剩余部分将使用这种导入约定。

### 关于内置文档的提醒

在阅读本书的这一部分时，请不要忘记 IPython 使你能够快速探索包的内容（使用 Tab 补全功能）以及各种函数的文档（使用 `?` 字符）。如果你需要复习，请参考[第 1 章](https://example.com/chapter1)。

例如，要显示 Pandas 命名空间的所有内容，你可以输入：

```python
In [3]: pd.<TAB>
```

要显示内置的 Pandas 文档，你可以使用：

```python
In [4]: pd?
```

有关更详细的文档，请参阅 [Pandas 网站](https://pandas.pydata.org/docs/)，以及教程和其他资源。

## 第 13 章

### 介绍 Pandas 对象

在非常基础的层面上，Pandas 对象可以被视为 NumPy 结构化数组的增强版本，其中行和列是通过标签而不是简单的整数索引来标识的。正如我们将在本章中看到的，Pandas 在基本数据结构之上提供了大量有用的工具、方法和功能，但接下来的几乎所有内容都需要理解这些结构是什么。因此，在我们进一步深入之前，让我们先看看这三个基本的 Pandas 数据结构：`Series`、`DataFrame` 和 `Index`。

我们将以标准的 NumPy 和 Pandas 导入开始我们的代码会话：

```python
In [1]: import numpy as np
       import pandas as pd
```

### Pandas Series 对象

Pandas `Series` 是一个带索引的一维数据数组。它可以如下从列表或数组创建：

```python
In [2]: data = pd.Series([0.25, 0.5, 0.75, 1.0])
       data
Out[2]: 0    0.25
       1    0.50
       2    0.75
       3    1.00
       dtype: float64
```

`Series` 将一系列值与一个显式的索引序列结合起来，我们可以通过 `values` 和 `index` 属性来访问它们。`values` 就是一个熟悉的 NumPy 数组：

```python
In [3]: data.values
Out[3]: array([0.25, 0.5 , 0.75, 1.  ])
```

`index` 是一个类似数组的对象，类型为 `pd.Index`，我们稍后会更详细地讨论它：

```python
In [4]: data.index
Out[4]: RangeIndex(start=0, stop=4, step=1)
```

与 NumPy 数组一样，可以通过熟悉的 Python 方括号表示法通过关联的索引访问数据：

```python
In [5]: data[1]
Out[5]: 0.5
```

```python
In [6]: data[1:3]
Out[6]: 1    0.50
       2    0.75
       dtype: float64
```

然而，正如我们将看到的，Pandas `Series` 比它所模拟的一维 NumPy 数组更加通用和灵活。

### Series 作为通用的 NumPy 数组

从我们目前所看到的，`Series` 对象可能看起来基本上可以与一维 NumPy 数组互换。本质的区别在于，NumPy 数组有一个*隐式定义*的整数索引用于访问值，而 Pandas `Series` 有一个与值相关联的*显式定义*的索引。

这种显式的索引定义赋予了 `Series` 对象额外的能力。例如，索引不必是整数，而可以由任何所需类型的值组成。因此，如果我们愿意，可以使用字符串作为索引：

```python
In [7]: data = pd.Series([0.25, 0.5, 0.75, 1.0],
                       index=['a', 'b', 'c', 'd'])
       data
Out[7]: a    0.25
       b    0.50
       c    0.75
       d    1.00
       dtype: float64
```

项目访问按预期工作：

```python
In [8]: data['b']
Out[8]: 0.5
```

我们甚至可以使用不连续或非顺序的索引：

```python
In [9]: data = pd.Series([0.25, 0.5, 0.75, 1.0],
                       index=[2, 5, 3, 7])
       data
Out[9]: 2    0.25
       5    0.50
       3    0.75
       7    1.00
       dtype: float64
```

```python
In [10]: data[5]
Out[10]: 0.5
```

### Series 作为特化的字典

这样，你可以将 Pandas `Series` 看作是 Python 字典的一种特化。字典是将任意键映射到一组任意值的结构，而 `Series` 是将类型化的键映射到一组类型化的值的结构。这种类型化很重要：正如 NumPy 数组背后的特定类型编译代码使其在某些操作上比 Python 列表更高效一样，Pandas `Series` 的类型信息使其在某些操作上比 Python 字典更高效。

通过直接从 Python 字典构造 `Series` 对象，可以更清楚地理解 Series 与字典的类比，这里是根据 2020 年人口普查得出的美国人口最多的五个州：

```python
In [11]: population_dict = {'California': 39538223, 'Texas': 29145505,
                         'Florida': 21538187, 'New York': 20201249,
                         'Pennsylvania': 13002700}
        population = pd.Series(population_dict)
        population
Out[11]: California    39538223
         Texas         29145505
         Florida       21538187
         New York      20201249
         Pennsylvania  13002700
         dtype: int64
```

从这里，可以执行典型的字典风格的项目访问：

```python
In [12]: population['California']
Out[12]: 39538223
```

然而，与字典不同的是，`Series` 还支持数组风格的操作，例如切片：

```python
In [13]: population['California':'Florida']
Out[13]: California    39538223
         Texas         29145505
         Florida       21538187
         dtype: int64
```

我们将在第 14 章讨论 Pandas 索引和切片的一些特殊之处。

### 构造 Series 对象

我们已经看到了几种从零开始构造 Pandas Series 的方法。它们都是以下形式的某种变体：

```
pd.Series(data, index=index)
```

其中 `index` 是一个可选参数，`data` 可以是多种类型的实体。

例如，`data` 可以是一个列表或 NumPy 数组，在这种情况下，`index` 默认为一个整数序列：

```
In [14]: pd.Series([2, 4, 6])
Out[14]: 0    2
         1    4
         2    6
         dtype: int64
```

或者 `data` 可以是一个标量，它会被重复以填充指定的索引：

```
In [15]: pd.Series(5, index=[100, 200, 300])
Out[15]: 100    5
         200    5
         300    5
         dtype: int64
```

或者它可以是一个字典，在这种情况下，`index` 默认为字典的键：

```
In [16]: pd.Series({2:'a', 1:'b', 3:'c'})
Out[16]: 2    a
         1    b
         3    c
         dtype: object
```

在每种情况下，都可以显式设置 `index` 来控制顺序或使用的键子集：

```
In [17]: pd.Series({2:'a', 1:'b', 3:'c'}, index=[1, 2])
Out[17]: 1    b
         2    a
         dtype: object
```

### Pandas DataFrame 对象

Pandas 中下一个基本结构是 DataFrame。与上一节讨论的 Series 对象类似，DataFrame 可以被视为 NumPy 数组的泛化，或者是 Python 字典的特化。我们现在将从这两个角度来审视它。

### DataFrame 作为泛化的 NumPy 数组

如果 Series 是具有显式索引的一维数组的类比，那么 DataFrame 就是具有显式行和列索引的二维数组的类比。正如你可能将二维数组视为对齐的一维列的有序序列一样，你也可以将 DataFrame 视为一系列对齐的 Series 对象。这里，“对齐”意味着它们共享相同的索引。

为了演示这一点，让我们首先构造一个新的 Series，列出上一节讨论的五个州的面积（单位：平方公里）：

```
In [18]: area_dict = {'California': 423967, 'Texas': 695662, 'Florida': 170312,
            'New York': 141297, 'Pennsylvania': 119280}
        area = pd.Series(area_dict)
        area
Out[18]: California      423967
         Texas            695662
         Florida          170312
         New York         141297
         Pennsylvania     119280
         dtype: int64
```

现在我们有了这个以及之前的人口 Series，我们可以使用字典来构造一个包含这些信息的单一二维对象：

```
In [19]: states = pd.DataFrame({'population': population,
                            'area': area})
        states
Out[19]:              population    area
         California    39538223   423967
         Texas         29145505   695662
         Florida       21538187   170312
         New York      20201249   141297
         Pennsylvania  13002700   119280
```

与 Series 对象一样，DataFrame 有一个 `index` 属性，用于访问索引标签：

```
In [20]: states.index
Out[20]: Index(['California', 'Texas', 'Florida', 'New York', 'Pennsylvania'],
       > dtype='object')
```

此外，DataFrame 有一个 `columns` 属性，它是一个包含列标签的 Index 对象：

```
In [21]: states.columns
Out[21]: Index(['population', 'area'], dtype='object')
```

因此，DataFrame 可以被视为二维 NumPy 数组的泛化，其中行和列都有一个泛化的索引用于访问数据。

### DataFrame 作为特化的字典

类似地，我们也可以将 DataFrame 视为字典的特化。字典将键映射到值，而 DataFrame 将列名映射到列数据的 Series。例如，请求 `'area'` 属性会返回包含我们之前看到的面积的 Series 对象：

```
In [22]: states['area']
Out[22]: California    423967
         Texas          695662
         Florida        170312
         New York       141297
         Pennsylvania   119280
         Name: area, dtype: int64
```

注意这里可能存在的混淆点：在二维 NumPy 数组中，`data[0]` 会返回第一行。对于 DataFrame，`data['col0']` 会返回第一列。因此，将 DataFrame 视为泛化的字典可能比视为泛化的数组更好，尽管这两种视角都有其用处。我们将在第 14 章探讨更灵活的 DataFrame 索引方式。

### 构造 DataFrame 对象

Pandas DataFrame 可以通过多种方式构造。这里我们将探讨几个例子。

#### 从单个 Series 对象构造

DataFrame 是 Series 对象的集合，单列 DataFrame 可以从单个 Series 构造：

```
In [23]: pd.DataFrame(population, columns=['population'])
Out[23]:              population
         California    39538223
         Texas         29145505
         Florida       21538187
         New York      20201249
         Pennsylvania  13002700
```

#### 从字典列表构造

任何字典列表都可以转换为 DataFrame。我们将使用一个简单的列表推导式来创建一些数据：

```
In [24]: data = [{'a': i, 'b': 2 * i}
                 for i in range(3)]
         pd.DataFrame(data)
Out[24]:    a  b
         0  0  0
         1  1  2
         2  2  4
```

即使字典中缺少某些键，Pandas 也会用 NaN 值（即“非数字”；参见第 16 章）填充它们：

```
In [25]: pd.DataFrame([{'a': 1, 'b': 2}, {'b': 3, 'c': 4}])
Out[25]: 
    a  b    c
0  1.0  2  NaN
1  NaN  3  4.0
```

#### 从 Series 对象的字典构造

正如我们之前看到的，DataFrame 也可以从 Series 对象的字典构造：

```
In [26]: pd.DataFrame({'population': population,
                     'area': area})
Out[26]: 
                population    area
California      39538223  423967
Texas           29145505  695662
Florida         21538187  170312
New York        20201249  141297
Pennsylvania    13002700  119280
```

#### 从二维 NumPy 数组构造

给定一个二维数据数组，我们可以创建一个具有任何指定列名和索引名的 DataFrame。如果省略，则每个维度将使用整数索引：

```
In [27]: pd.DataFrame(np.random.rand(3, 2),
                     columns=['foo', 'bar'],
                     index=['a', 'b', 'c'])
Out[27]: 
        foo       bar
a  0.471098  0.317396
b  0.614766  0.305971
c  0.533596  0.512377
```

#### 从 NumPy 结构化数组构造

我们在第 12 章介绍了结构化数组。Pandas DataFrame 的操作方式与结构化数组非常相似，可以直接从结构化数组创建：

```
In [28]: A = np.zeros(3, dtype=[('A', 'i8'), ('B', 'f8')])
        A
Out[28]: array([(0, 0.), (0, 0.), (0, 0.)], dtype=[('A', '<i8'), ('B', '<f8')])
In [29]: pd.DataFrame(A)
Out[29]: 
   A    B
0  0  0.0
1  0  0.0
2  0  0.0
```

### Pandas Index 对象

正如你所看到的，Series 和 DataFrame 对象都包含一个显式的 *index*，让你可以引用和修改数据。这个 Index 对象本身就是一个有趣的结构，它可以被视为一个 *不可变数组* 或一个 *有序集合*（技术上是一个多重集，因为 Index 对象可能包含重复值）。这些视角在 Index 对象可用的操作方面有一些有趣的含义。作为一个简单的例子，让我们从一个整数列表构造一个 Index：

```
In [30]: ind = pd.Index([2, 3, 5, 7, 11])
        ind
Out[30]: Int64Index([2, 3, 5, 7, 11], dtype='int64')
```

#### Index 作为不可变数组

Index 在许多方面的操作类似于数组。例如，我们可以使用标准的 Python 索引表示法来检索值或切片：

```
In [31]: ind[1]
Out[31]: 3

In [32]: ind[::2]
Out[32]: Int64Index([2, 5, 11], dtype='int64')
```

Index 对象还具有许多 NumPy 数组熟悉的属性：

```
In [33]: print(ind.size, ind.shape, ind.ndim, ind.dtype)
Out[33]: 5 (5,) 1 int64
```

Index 对象与 NumPy 数组的一个区别是索引是不可变的——也就是说，它们不能通过常规方式修改：

```
In [34]: ind[1] = 0
TypeError: Index does not support mutable operations
```

这种不可变性使得在多个 DataFrame 和数组之间共享索引更加安全，避免了因无意修改索引而产生副作用的可能性。

#### Index 作为有序集合

Pandas 对象旨在促进跨数据集的操作，例如连接，这些操作依赖于集合算术的许多方面。Index 对象遵循 Python 内置集合数据结构的许多约定，因此并集、交集、差集和其他组合可以以熟悉的方式计算：

## 第14章

### 数据索引与选择

在第二部分中，我们详细探讨了访问、设置和修改NumPy数组中值的方法与工具。这些方法包括索引（例如 `arr[2, 1]`）、切片（例如 `arr[:, 1:5]`）、掩码（例如 `arr[arr > 0]`）、花式索引（例如 `arr[0, [1, 5]]`）以及它们的组合（例如 `arr[:, [1, 5]]`）。现在，我们将探讨在Pandas的Series和DataFrame对象中访问和修改值的类似方法。如果你使用过NumPy的模式，Pandas中对应的模式会让你感觉非常熟悉，尽管有一些需要注意的特殊之处。

我们将从简单的一维Series对象开始，然后转向更复杂的二维DataFrame对象。

### Series中的数据选择

正如你在上一章所看到的，Series对象在许多方面表现得像一维NumPy数组，在许多方面又像标准的Python字典。如果你记住这两个重叠的类比，将有助于你理解这些数组中的数据索引和选择模式。

### Series作为字典

与字典类似，Series对象提供了一组键到一组值的映射：

```
In [1]: import pandas as pd
        data = pd.Series([0.25, 0.5, 0.75, 1.0],
                        index=['a', 'b', 'c', 'd'])
        data
Out[1]: a    0.25
        b    0.50
        c    0.75
        d    1.00
        dtype: float64
```

```
In [2]: data['b']
Out[2]: 0.5
```

我们也可以使用类似字典的Python表达式和方法来检查键/索引和值：

```
In [3]: 'a' in data
Out[3]: True
In [4]: data.keys()
Out[4]: Index(['a', 'b', 'c', 'd'], dtype='object')
In [5]: list(data.items())
Out[5]: [('a', 0.25), ('b', 0.5), ('c', 0.75), ('d', 1.0)]
```

Series对象也可以使用类似字典的语法进行修改。就像你可以通过赋值给新键来扩展字典一样，你也可以通过赋值给新的索引值来扩展Series：

```
In [6]: data['e'] = 1.25
        data
Out[6]: a    0.25
        b    0.50
        c    0.75
        d    1.00
        e    1.25
        dtype: float64
```

这种对象的易变性是一个方便的特性：在底层，Pandas会处理可能需要的内存布局和数据复制决策，用户通常不需要担心这些问题。

### Series作为一维数组

Series建立在这种类似字典的接口之上，并通过与NumPy数组相同的基本机制提供数组风格的项目选择——即切片、掩码和花式索引。示例如下：

```
In [7]: # 通过显式索引切片
        data['a':'c']
Out[7]: a    0.25
        b    0.50
        c    0.75
        dtype: float64
In [8]: # 通过隐式整数索引切片
        data[0:2]
Out[8]: a    0.25
        b    0.50
        dtype: float64
```

```
In [9]: # 掩码
        data[(data > 0.3) & (data < 0.8)]
Out[9]: b    0.50
        c    0.75
        dtype: float64

In [10]: # 花式索引
         data[['a', 'e']]
Out[10]: a    0.25
         e    1.25
         dtype: float64
```

其中，切片可能是最容易引起混淆的地方。请注意，当使用显式索引切片时（例如 `data['a' : 'c']`），最终索引*包含*在切片中；而当使用隐式索引切片时（例如 `data[0:2]`），最终索引*不包含*在切片中。

### 索引器：loc 和 iloc

如果你的Series具有显式整数索引，像 `data[1]` 这样的索引操作将使用显式索引，而像 `data[1:3]` 这样的切片操作将使用隐式的Python风格索引：

```
In [11]: data = pd.Series(['a', 'b', 'c'], index=[1, 3, 5])
         data
Out[11]: 1    a
         3    b
         5    c
         dtype: object

In [12]: # 索引时使用显式索引
         data[1]
Out[12]: 'a'

In [13]: # 切片时使用隐式索引
         data[1:3]
Out[13]: 3    b
         5    c
         dtype: object
```

由于整数索引情况下可能存在这种混淆，Pandas提供了一些特殊的*索引器*属性，它们明确地暴露了某些索引方案。这些不是功能方法，而是向Series中的数据暴露特定切片接口的属性。

首先，`loc` 属性允许始终引用显式索引的索引和切片：

```
In [14]: data.loc[1]
Out[14]: 'a'
```

```
In [15]: data.loc[1:3]
Out[15]: 1    a
         3    b
         dtype: object
```

`iloc` 属性允许始终引用隐式Python风格索引的索引和切片：

```
In [16]: data.iloc[1]
Out[16]: 'b'

In [17]: data.iloc[1:3]
Out[17]: 3    b
         5    c
         dtype: object
```

Python代码的一个指导原则是“显式优于隐式”。`loc` 和 `iloc` 的显式特性使它们有助于保持代码的整洁和可读性；特别是在整数索引的情况下，一致地使用它们可以防止由于混合索引/切片约定而导致的细微错误。

### DataFrame中的数据选择

回想一下，DataFrame在许多方面表现得像二维或结构化数组，在其他方面又像共享相同索引的Series结构的字典。在探索此结构中的数据选择时，记住这些类比会很有帮助。

### DataFrame作为字典

我们将考虑的第一个类比是DataFrame作为相关Series对象的字典。让我们回到关于州面积和人口的示例：

```
In [18]: area = pd.Series({'California': 423967, 'Texas': 695662,
                       'Florida': 170312, 'New York': 141297,
                       'Pennsylvania': 119280})
        pop = pd.Series({'California': 39538223, 'Texas': 29145505,
                       'Florida': 21538187, 'New York': 20201249,
                       'Pennsylvania': 13002700})
        data = pd.DataFrame({'area':area, 'pop':pop})
        data
Out[18]:                area       pop
         California   423967  39538223
         Texas        695662  29145505
         Florida      170312  21538187
         New York     141297  20201249
         Pennsylvania 119280  13002700
```

构成DataFrame列的各个Series可以通过列名的字典风格索引访问：

```
In [19]: data['area']
Out[19]: California     423967
         Texas          695662
         Florida        170312
         New York       141297
         Pennsylvania   119280
         Name: area, dtype: int64
```

同样，我们可以对字符串列名使用属性风格的访问：

```
In [20]: data.area
Out[20]: California     423967
         Texas          695662
         Florida        170312
         New York       141297
         Pennsylvania   119280
         Name: area, dtype: int64
```

虽然这是一个有用的简写，但请记住它并不适用于所有情况！例如，如果列名不是字符串，或者列名与DataFrame的方法冲突，则无法使用这种属性风格的访问。例如，DataFrame有一个 `pop` 方法，所以 `data.pop` 将指向该方法而不是 `pop` 列：

```
In [21]: data.pop is data["pop"]
Out[21]: False
```

特别地，你应该避免尝试通过属性进行列赋值的诱惑（即使用 `data['pop'] = z` 而不是 `data.pop = z`）。

与前面讨论的Series对象类似，这种字典风格的语法也可以用来修改对象，在这种情况下是添加一个新列：

```
In [22]: data['density'] = data['pop'] / data['area']
         data
Out[22]:                area       pop     density
         California   423967  39538223   93.257784
         Texas        695662  29145505   41.896072
         Florida      170312  21538187  126.463121
         New York     141297  20201249  142.970120
         Pennsylvania 119280  13002700  109.009893
```

这展示了Series对象之间逐元素算术运算的直接语法；我们将在第15章进一步深入探讨。

### DataFrame 作为二维数组

如前所述，我们也可以将 DataFrame 视为增强的二维数组。我们可以使用 `values` 属性来查看原始的底层数据数组：

```
In [23]: data.values
Out[23]: array([[4.23967000e+05, 3.95382230e+07, 9.32577842e+01],
               [6.95662000e+05, 2.91455050e+07, 4.18960717e+01],
               [1.70312000e+05, 2.15381870e+07, 1.26463121e+02],
               [1.41297000e+05, 2.02012490e+07, 1.42970120e+02],
               [1.19280000e+05, 1.30027000e+07, 1.09009893e+02]])
```

有了这个概念，许多熟悉的类数组操作都可以直接在 DataFrame 本身上执行。例如，我们可以转置整个 DataFrame 以交换行和列：

```
In [24]: data.T
Out[24]:              California        Texas      Florida    New York  Pennsylvania
area         4.239670e+05  6.956620e+05  1.703120e+05  1.412970e+05  1.192800e+05
pop          3.953822e+07  2.914551e+07  2.153819e+07  2.020125e+07  1.300270e+07
density      9.325778e+01  4.189607e+01  1.264631e+02  1.429701e+02  1.090099e+02
```

然而，当涉及到 DataFrame 对象的索引时，很明显，列的字典式索引方式使得我们无法简单地将其视为 NumPy 数组。特别是，向数组传递单个索引会访问一行：

```
In [25]: data.values[0]
Out[25]: array([4.23967000e+05, 3.95382230e+07, 9.32577842e+01])
```

而向 DataFrame 传递单个“索引”则会访问一列：

```
In [26]: data['area']
Out[26]: California    423967
Texas          695662
Florida        170312
New York       141297
Pennsylvania   119280
Name: area, dtype: int64
```

因此，对于数组风格的索引，我们需要另一种约定。这里 Pandas 再次使用了前面提到的 `loc` 和 `iloc` 索引器。使用 `iloc` 索引器，我们可以像处理简单的 NumPy 数组一样（使用隐式的 Python 风格索引）对底层数组进行索引，但结果中会保留 DataFrame 的索引和列标签：

```
In [27]: data.iloc[:3, :2]
Out[27]:                area       pop
California    423967  39538223
Texas          695662  29145505
Florida        170312  21538187
```

类似地，使用 `loc` 索引器，我们可以以数组风格对底层数据进行索引，但使用的是显式的索引和列名：

```
In [28]: data.loc[:'Florida', :'pop']
Out[28]:
                area       pop
California   423967  39538223
Texas        695662  29145505
Florida      170312  21538187
```

任何熟悉的 NumPy 风格的数据访问模式都可以在这些索引器中使用。例如，在 `loc` 索引器中，我们可以如下组合掩码和花式索引：

```
In [29]: data.loc[data.density > 120, ['pop', 'density']]
Out[29]:
                pop    density
Florida    21538187  126.463121
New York   20201249  142.970120
```

这些索引约定中的任何一种也可以用于设置或修改值；这可以通过你习惯的 NumPy 标准方式来完成：

```
In [30]: data.iloc[0, 2] = 90
        data
Out[30]:
                area       pop    density
California   423967  39538223   90.000000
Texas        695662  29145505   41.896072
Florida      170312  21538187  126.463121
New York     141297  20201249  142.970120
Pennsylvania 119280  13002700  109.009893
```

为了提升你在 Pandas 数据操作方面的熟练度，我建议花些时间在一个简单的 DataFrame 上，探索这些不同索引方法所允许的索引、切片、掩码和花式索引类型。

### 额外的索引约定

有一些额外的索引约定可能与前面的讨论看似矛盾，但在实践中仍然很有用。首先，*索引*指的是列，而*切片*指的是行：

```
In [31]: data['Florida':'New York']
Out[31]:
                area       pop    density
Florida      170312  21538187  126.463121
New York     141297  20201249  142.970120
```

这样的切片也可以通过数字而不是索引来引用行：

```
In [32]: data[1:3]
Out[32]:
                area       pop    density
Texas        695662  29145505   41.896072
Florida      170312  21538187  126.463121
```

类似地，直接的掩码操作是按行解释的，而不是按列：

```
In [33]: data[data.density > 120]
Out[33]: 
                area       pop     density
Florida     170312  21538187  126.463121
New York    141297  20201249  142.970120
```

这两种约定在语法上与 NumPy 数组上的约定相似，虽然它们可能不完全符合 Pandas 约定的模式，但由于其实际效用而被包含在内。

## 第 15 章

### Pandas 中的数据操作

NumPy 的优势之一是它允许我们执行快速的逐元素操作，既包括基本算术运算（加法、减法、乘法等），也包括更复杂的操作（三角函数、指数和对数函数等）。Pandas 从 NumPy 继承了大部分功能，第 6 章介绍的 ufunc 是其中的关键。

然而，Pandas 包含了一些有用的改进：对于一元操作（如取反和三角函数），这些 ufunc 会在输出中*保留索引和列标签*；对于二元操作（如加法和乘法），Pandas 在将对象传递给 ufunc 时会自动*对齐索引*。这意味着，保持数据的上下文以及组合来自不同来源的数据——这两项在使用原始 NumPy 数组时可能容易出错的任务——在使用 Pandas 时基本上变得万无一失。我们还将看到，一维 Series 结构和二维 DataFrame 结构之间存在定义明确的操作。

### Ufunc：索引保留

因为 Pandas 是为与 NumPy 协同工作而设计的，所以任何 NumPy ufunc 都可以应用于 Pandas Series 和 DataFrame 对象。让我们首先定义一个简单的 Series 和 DataFrame 来演示这一点：

```
In [1]: import pandas as pd
       import numpy as np

In [2]: rng = np.random.default_rng(42)
       ser = pd.Series(rng.integers(0, 10, 4))
       ser
Out[2]: 0    0
       1    7
       2    6
       3    4
dtype: int64

In [3]: df = pd.DataFrame(rng.integers(0, 10, (3, 4)),
                        columns=['A', 'B', 'C', 'D'])
df
Out[3]:    A  B  C  D
0  4  8  0  6
1  2  0  5  9
2  7  7  7  7
```

如果我们对这些对象中的任何一个应用 NumPy ufunc，结果将是另一个*保留了索引*的 Pandas 对象：

```
In [4]: np.exp(ser)
Out[4]: 0          1.000000
1       1096.633158
2        403.428793
3         54.598150
dtype: float64
```

对于更复杂的操作序列也是如此：

```
In [5]: np.sin(df * np.pi / 4)
Out[5]:           A         B         C         D
0  1.224647e-16 -2.449294e-16  0.000000 -1.000000
1  1.000000e+00  0.000000e+00 -0.707107  0.707107
2 -7.071068e-01 -7.071068e-01 -0.707107 -0.707107
```

第 6 章讨论的任何 ufunc 都可以类似地使用。

### Ufunc：索引对齐

对于两个 Series 或 DataFrame 对象的二元操作，Pandas 在执行操作的过程中会对齐索引。当处理不完整的数据时，这非常方便，正如我们将在接下来的一些示例中看到的那样。

#### Series 中的索引对齐

例如，假设我们正在组合两个不同的数据源，并且只想找出按*面积*排名前三的美国州和按*人口*排名前三的美国州：

```
In [6]: area = pd.Series({'Alaska': 1723337, 'Texas': 695662,
                       'California': 423967}, name='area')
      population = pd.Series({'California': 39538223, 'Texas': 29145505,
                             'Florida': 21538187}, name='population')
```

让我们看看当我们用人口除以面积来计算人口密度时会发生什么：

```
In [7]: population / area
Out[7]: Alaska              NaN
California    93.257784
Florida             NaN
```

### DataFrame 中的索引对齐

在对 DataFrame 对象执行操作时，*列*和*索引*都会发生类似的对齐：

```
In [11]: A = pd.DataFrame(rng.integers(0, 20, (2, 2)),
                     columns=['a', 'b'])
       A
Out[11]:    a   b
       0  10   2
       1  16   9
```

```
In [12]: B = pd.DataFrame(rng.integers(0, 10, (3, 3)),
                     columns=['b', 'a', 'c'])
       B
Out[12]:    b  a  c
       0  5  3  1
```

```
In [13]: A + B
Out[13]:
          a     b     c
0  13.0   7.0   NaN
1  23.0  18.0   NaN
2   NaN   NaN   NaN
```

请注意，无论两个对象中索引的顺序如何，索引都会正确对齐，并且结果中的索引是排序的。与 Series 的情况一样，我们可以使用关联对象的算术方法，并传入任何所需的 `fill_value` 来替代缺失的条目。这里我们将用 A 中所有值的平均值来填充：

```
In [14]: A.add(B, fill_value=A.values.mean())
Out[14]:
          a      b      c
0  13.00   7.00  10.25
1  23.00  18.00  15.25
2  17.25  13.25  14.25
```

表 15-1 列出了 Python 运算符及其等效的 Pandas 对象方法。

表 15-1. Python 运算符与 Pandas 方法的映射

| Python 运算符 | Pandas 方法 |
| :--- | :--- |
| + | add |
| - | sub, subtract |
| * | mul, multiply |
| / | truediv, div, divide |
| // | floordiv |
| % | mod |
| ** | pow |

### 通用函数：DataFrame 与 Series 之间的操作

在执行 DataFrame 和 Series 之间的操作时，索引和列的对齐方式同样得以保持，其结果类似于二维和一维 NumPy 数组之间的操作。考虑一个常见的操作，即计算一个二维数组与其某一行之间的差值：

```
In [15]: A = rng.integers(10, size=(3, 4))
        A
Out[15]: array([[4, 4, 2, 0],
               [5, 8, 0, 8],
               [8, 2, 6, 1]])
```

```
In [16]: A - A[0]
Out[16]: array([[ 0,  0,  0,  0],
               [ 1,  4, -2,  8],
               [ 4, -2,  4,  1]])
```

根据 NumPy 的广播规则（参见第 8 章），二维数组与其某一行之间的减法是逐行应用的。

在 Pandas 中，默认情况下同样按行进行操作：

```
In [17]: df = pd.DataFrame(A, columns=['Q', 'R', 'S', 'T'])
        df - df.iloc[0]
Out[17]:    Q  R  S  T
        0  0  0  0  0
        1  1  4 -2  8
        2  4 -2  4  1
```

如果你想改为按列操作，可以使用前面提到的对象方法，同时指定 axis 关键字：

```
In [18]: df.subtract(df['R'], axis=0)
Out[18]:    Q  R  S  T
        0  0  0 -2 -4
        1 -3  0 -8  0
        2  6  0  4 -1
```

请注意，这些 DataFrame/Series 操作与前面讨论的操作一样，会自动对齐两个元素之间的索引：

```
In [19]: halfrow = df.iloc[0, ::2]
        halfrow
Out[19]: Q    4
        S    2
        Name: 0, dtype: int64
```

```
In [20]: df - halfrow
Out[20]:    Q   R    S   T
        0  0.0 NaN  0.0 NaN
        1  1.0 NaN -2.0 NaN
        2  4.0 NaN  4.0 NaN
```

这种对索引和列的保留与对齐意味着，Pandas 中的数据操作将始终维护数据上下文，从而防止在使用原始 NumPy 数组处理异构和/或未对齐数据时可能出现的常见错误。

## 第 16 章
处理缺失数据

许多教程中找到的数据与现实世界数据之间的区别在于，现实世界的数据很少是干净且同质的。特别是，许多有趣的数据集都会有一定数量的数据缺失。更复杂的是，不同的数据源可能以不同的方式表示缺失数据。

在本章中，我们将讨论处理缺失数据的一些通用注意事项，了解 Pandas 如何选择表示缺失数据，并探索一些用于在 Python 中处理缺失数据的 Pandas 内置工具。在本章及全书中，我将缺失数据统称为 *null*、*NaN* 或 *NA* 值。

### 缺失数据约定的权衡

已经开发了许多方法来跟踪表或 `DataFrame` 中缺失数据的存在。通常，它们围绕两种策略之一：使用全局指示缺失值的*掩码*，或选择一个指示缺失条目的*哨兵值*。

在掩码方法中，掩码可以是一个完全独立的布尔数组，也可以涉及在数据表示中占用一个位来局部指示值的空状态。

在哨兵方法中，哨兵值可以是某些特定于数据的约定，例如用 –9999 或某种罕见的位模式表示缺失的整数值，也可以是更通用的约定，例如用 NaN（非数字）表示缺失的浮点值，NaN 是 IEEE 浮点规范的一部分的特殊值。

这两种方法都有其权衡。使用单独的掩码数组需要分配额外的布尔数组，这会增加存储和计算的开销。哨兵值减少了可表示的有效值范围，并且可能需要在 CPU 和 GPU 算术中进行额外的（通常是非优化的）逻辑处理，因为像 NaN 这样的常见特殊值并非所有数据类型都可用。

正如大多数情况下不存在普遍最优选择一样，不同的语言和系统使用不同的约定。例如，R 语言在每种数据类型中使用保留的位模式作为表示缺失数据的哨兵值，而 SciDB 系统则在每个单元格附加一个额外的字节来表示 NA 状态。

### Pandas 中的缺失数据

Pandas 处理缺失值的方式受到其依赖 NumPy 包的限制，而 NumPy 对于非浮点数据类型没有内置的 NA 值概念。

也许 Pandas 可以效仿 R，为每种单独的数据类型指定位模式来表示空值，但这种方法结果证明相当笨拙。虽然 R 只有 4 种主要数据类型，但 NumPy 支持的数据类型*远*不止这些：例如，R 只有一种整数类型，而 NumPy 支持 14 种基本整数类型，这需要考虑可用的位宽、符号性和编码的字节序。在所有可用的 NumPy 类型中保留特定的位模式将导致为各种类型的各种操作进行特殊处理的开销变得笨拙，甚至可能需要 NumPy 包的一个新分支。此外，对于较小的数据类型（如 8 位整数），牺牲一个位用作掩码将显著减少其可表示的值范围。

由于这些限制和权衡，Pandas 有两种存储和操作空值的“模式”：

- 默认模式是使用基于哨兵的缺失数据方案，根据数据类型使用哨兵值 NaN 或 None。
- 或者，你可以选择使用 Pandas 提供的可空数据类型（dtypes）（本章稍后讨论），这将创建一个伴随的掩码数组来跟踪缺失条目。这些缺失条目随后以特殊的 pd.NA 值呈现给用户。

无论哪种情况，Pandas API 提供的数据操作和处理都将以可预测的方式处理和传播这些缺失条目。但为了对*为什么*做出这些选择形成一些直觉，让我们快速深入探讨 None、NaN 和 NA 固有的权衡。像往常一样，我们将从导入 NumPy 和 Pandas 开始：

### None 作为哨兵值

对于某些数据类型，Pandas 使用 `None` 作为哨兵值。`None` 是一个 Python 对象，这意味着任何包含 `None` 的数组都必须具有 `dtype=object`——也就是说，它必须是一个 Python 对象的序列。

例如，观察将 `None` 传递给 NumPy 数组时会发生什么：

```python
In [2]: vals1 = np.array([1, None, 2, 3])
        vals1
Out[2]: array([1, None, 2, 3], dtype=object)
```

这种 `dtype=object` 意味着 NumPy 能为数组内容推断出的最佳通用类型表示是它们是 Python 对象。以这种方式使用 `None` 的缺点是，对数据的操作将在 Python 层面进行，开销远大于通常对具有原生类型的数组进行的快速操作：

```python
In [3]: %timeit np.arange(1E6, dtype=int).sum()
Out[3]: 2.73 ms ± 288 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)

In [4]: %timeit np.arange(1E6, dtype=object).sum()
Out[4]: 92.1 ms ± 3.42 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

此外，由于 Python 不支持与 `None` 进行算术运算，像 `sum` 或 `min` 这样的聚合通常会导致错误：

```python
In [5]: vals1.sum()
TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'
```

因此，Pandas 在其数值数组中不使用 `None` 作为哨兵值。

### NaN：缺失的数值数据

另一个缺失数据的哨兵值 `NaN` 则不同；它是一个特殊的浮点值，被所有使用标准 IEEE 浮点表示的系统所识别：

```python
In [6]: vals2 = np.array([1, np.nan, 3, 4])
        vals2
Out[6]: array([ 1., nan, 3., 4.])
```

请注意，NumPy 为此数组选择了一个原生的浮点类型：这意味着与之前的对象数组不同，此数组支持推送到编译代码中的快速操作。请记住，`NaN` 有点像数据病毒——它会感染它接触到的任何其他对象。无论进行何种操作，与 `NaN` 进行算术运算的结果都将是另一个 `NaN`：

```python
In [7]: 1 + np.nan
Out[7]: nan

In [8]: 0 * np.nan
Out[8]: nan
```

这意味着对值的聚合是明确定义的（即，它们不会导致错误），但并不总是有用的：

```python
In [9]: vals2.sum(), vals2.min(), vals2.max()
Out[9]: (nan, nan, nan)
```

话虽如此，NumPy 确实提供了感知 `NaN` 的聚合版本，这些版本会忽略这些缺失值：

```python
In [10]: np.nansum(vals2), np.nanmin(vals2), np.nanmax(vals2)
Out[10]: (8.0, 1.0, 4.0)
```

`NaN` 的主要缺点是它专门是一个浮点值；对于整数、字符串或其他类型，没有等效的 `NaN` 值。

### Pandas 中的 NaN 和 None

`NaN` 和 `None` 各有其用武之地，Pandas 的构建使得它们几乎可以互换处理，并在适当时进行相互转换：

```python
In [11]: pd.Series([1, np.nan, 2, None])
Out[11]: 0    1.0
         1    NaN
         2    2.0
         3    NaN
         dtype: float64
```

对于没有可用哨兵值的类型，当存在 NA 值时，Pandas 会自动进行类型转换。例如，如果我们将整数数组中的一个值设置为 `np.nan`，它将自动向上转换为浮点类型以容纳 NA：

```python
In [12]: x = pd.Series(range(2), dtype=int)
         x
Out[12]: 0    0
         1    1
         dtype: int64

In [13]: x[0] = None
         x
Out[13]: 0    NaN
         1    1.0
         dtype: float64
```

请注意，除了将整数数组转换为浮点数外，Pandas 还会自动将 `None` 转换为 `NaN` 值。

虽然与 R 等领域特定语言中更统一的 NA 值处理方法相比，这种类型的魔法可能感觉有点取巧，但 Pandas 的哨兵/转换方法在实践中效果很好，根据我的经验，很少引起问题。

表 16-1 列出了在引入 NA 值时 Pandas 中的向上转换约定。

表 16-1. Pandas 按类型处理 NA 的方式

| 类型类别 | 存储 NA 时的转换 | NA 哨兵值 |
| :--- | :--- | :--- |
| 浮点型 | 无变化 | np.nan |
| 对象型 | 无变化 | None 或 np.nan |
| 整型 | 转换为 float64 | np.nan |
| 布尔型 | 转换为 object | None 或 np.nan |

请记住，在 Pandas 中，字符串数据始终以 `object` dtype 存储。

### Pandas 可空数据类型

在 Pandas 的早期版本中，`NaN` 和 `None` 作为哨兵值是唯一可用的缺失数据表示。这引入的主要困难在于隐式类型转换：例如，没有办法表示一个带有缺失数据的真正整数数组。

为了解决这个困难，Pandas 后来添加了*可空数据类型*，它们通过名称的大写（例如，`pd.Int32` 与 `np.int32`）与常规数据类型区分开来。为了向后兼容，这些可空数据类型仅在明确请求时才使用。

例如，这是一个带有缺失数据的整数 Series，由一个包含所有三种可用缺失数据标记的列表创建：

```python
In [14]: pd.Series([1, np.nan, 2, None, pd.NA], dtype='Int32')
Out[14]: 0       1
         1    <NA>
         2       2
         3    <NA>
         4    <NA>
         dtype: Int32
```

这种表示可以在本章其余部分探讨的所有操作中与其他表示互换使用。

### 对空值进行操作

正如我们所看到的，Pandas 将 `None`、`NaN` 和 `NA` 视为本质上可互换的，用于表示缺失或空值。为了方便这种约定，Pandas 提供了多种方法来检测、删除和替换 Pandas 数据结构中的空值。它们是：

- **isnull**：生成一个指示缺失值的布尔掩码
- **notnull**：isnull 的反面
- **dropna**：返回数据的过滤版本
- **fillna**：返回数据的副本，其中缺失值被填充或插补

我们将以对这些例程的简要探索和演示来结束本章。

### 检测空值

Pandas 数据结构有两个用于检测空数据的有用方法：`isnull` 和 `notnull`。任何一个都会返回数据上的布尔掩码。例如：

```python
In [15]: data = pd.Series([1, np.nan, 'hello', None])

In [16]: data.isnull()
Out[16]:
0    False
1     True
2    False
3     True
dtype: bool
```

如第 14 章所述，布尔掩码可以直接用作 Series 或 DataFrame 的索引：

```python
In [17]: data[data.notnull()]
Out[17]:
0        1
2    hello
dtype: object
```

`isnull()` 和 `notnull()` 方法为 DataFrame 对象产生类似的布尔结果。

### 删除空值

除了这些掩码方法外，还有便捷方法 `dropna`（删除 NA 值）和 `fillna`（填充 NA 值）。对于 Series，结果很直接：

```python
In [18]: data.dropna()
Out[18]: 0          1
         2    hello
         dtype: object
```

对于 DataFrame，有更多的选项。考虑以下 DataFrame：

```python
In [19]: df = pd.DataFrame([[1,      np.nan, 2],
                           [2,      3,      5],
                           [np.nan, 4,      6]])
        df
Out[19]:      0    1  2
         0  1.0  NaN  2
         1  2.0  3.0  5
         2  NaN  4.0  6
```

我们不能从 DataFrame 中删除单个值；我们只能删除整行或整列。根据应用程序的不同，你可能想要其中一种，因此 `dropna` 包含许多用于 DataFrame 的选项。

默认情况下，`dropna` 将删除其中*任何*空值存在的所有行：

```python
In [20]: df.dropna()
Out[20]:      0    1  2
         1  2.0  3.0  5
```

或者，你可以沿不同的轴删除 NA 值。使用 `axis=1` 或 `axis='columns'` 会删除所有包含空值的列：

```python
In [21]: df.dropna(axis='columns')
Out[21]:      2
         0  2
         1  5
         2  6
```

但这也会删除一些好的数据；你可能更感兴趣的是删除具有*所有* NA 值或大多数 NA 值的行或列。这可以通过 `how` 或 `thresh` 参数来指定，这些参数允许对允许通过的空值数量进行精细控制。

默认情况下，`how='any'`，即任何包含空值的行或列都会被删除。你也可以指定 `how='all'`，这将只删除包含*所有*空值的行/列：

```
In [22]: df[3] = np.nan
        df
Out[22]:
          0    1  2    3
0  1.0  NaN  2  NaN
1  2.0  3.0  5  NaN
2  NaN  4.0  6  NaN

In [23]: df.dropna(axis='columns', how='all')
Out[23]:
          0    1  2
0  1.0  NaN  2
1  2.0  3.0  5
2  NaN  4.0  6
```

为了进行更细粒度的控制，`thresh` 参数允许你指定行/列被保留所需的最小非空值数量：

```
In [24]: df.dropna(axis='rows', thresh=3)
Out[24]:
          0    1  2    3
1  2.0  3.0  5  NaN
```

这里，第一行和最后一行被删除了，因为它们各自只包含两个非空值。

### 填充空值

有时，与其删除 NA 值，你可能希望用一个有效值来替换它们。这个值可以是一个单一的数字，比如零，也可以是某种从有效值中推断或插值得出的值。你可以使用 `isnull` 方法作为掩码来原地执行此操作，但由于这是一个非常常见的操作，Pandas 提供了 `fillna` 方法，它返回一个替换掉空值的数组副本。

考虑以下 Series：

```
In [25]: data = pd.Series([1, np.nan, 2, None, 3], index=list('abcde'),
                       dtype='Int32')
        data
Out[25]: a       1
        b    <NA>
        c       2
        d    <NA>
        e       3
        dtype: Int32
```

我们可以用一个单一的值（例如零）来填充 NA 条目：

```
In [26]: data.fillna(0)
Out[26]: a    1
         b    0
         c    2
         d    0
         e    3
dtype: Int32
```

我们可以指定前向填充，将前一个值向前传播：

```
In [27]: # forward fill
         data.fillna(method='ffill')
Out[27]: a    1
         b    1
         c    2
         d    2
         e    3
dtype: Int32
```

或者我们可以指定后向填充，将后一个值向后传播：

```
In [28]: # back fill
         data.fillna(method='bfill')
Out[28]: a    1
         b    2
         c    2
         d    3
         e    3
dtype: Int32
```

对于 DataFrame，选项类似，但我们还可以指定填充应沿哪个轴进行：

```
In [29]: df
Out[29]:      0    1    2    3
         0  1.0  NaN  2.0  NaN
         1  2.0  3.0  5.0  NaN
         2  NaN  4.0  6.0  NaN

In [30]: df.fillna(method='ffill', axis=1)
Out[30]:      0    1    2    3
         0  1.0  1.0  2.0  2.0
         1  2.0  3.0  5.0  5.0
         2  NaN  4.0  6.0  6.0
```

请注意，如果在前向填充过程中没有可用的前一个值，则 NA 值将保持不变。

## 第 17 章

### 层级索引

到目前为止，我们主要关注存储在 Pandas Series 和 DataFrame 对象中的一维和二维数据。通常，超越这一点并存储更高维度的数据——即由多个键索引的数据——是很有用的。早期的 Pandas 版本提供了 Panel 和 Panel4D 对象，可以将其视为二维 DataFrame 的 3D 或 4D 类比，但它们在实际使用中有些笨拙。处理更高维度数据更常见的模式是利用*层级索引*（也称为*多级索引*）在单个索引中包含多个索引级别。通过这种方式，高维数据可以在熟悉的一维 Series 和二维 DataFrame 对象中紧凑地表示。（如果你对具有 Pandas 风格灵活索引的真正 *N* 维数组感兴趣，可以研究一下优秀的 [Xarray 包](https://xarray.pydata.org/)。）

在本章中，我们将探讨 MultiIndex 对象的直接创建；在多级索引数据上进行索引、切片和计算统计量时的注意事项；以及在简单索引和层级索引数据表示之间转换的实用例程。

我们从标准导入开始：

```
In [1]: import pandas as pd
        import numpy as np
```

### 多级索引的 Series

让我们从考虑如何在一维 Series 中表示二维数据开始。具体来说，我们将考虑一个数据系列，其中每个点都有一个字符键和一个数值键。

#### 不好的方法

假设你想跟踪两个不同年份的州的数据。使用我们已经介绍过的 Pandas 工具，你可能会倾向于简单地使用 Python 元组作为键：

```
In [2]: index = [('California', 2010), ('California', 2020),
             ('New York', 2010), ('New York', 2020),
             ('Texas', 2010), ('Texas', 2020)]
      populations = [37253956, 39538223,
                    19378102, 20201249,
                    25145561, 29145505]
      pop = pd.Series(populations, index=index)
      pop
Out[2]: (California, 2010)    37253956
        (California, 2020)    39538223
        (New York, 2010)      19378102
        (New York, 2020)      20201249
        (Texas, 2010)         25145561
        (Texas, 2020)         29145505
        dtype: int64
```

使用这种索引方案，你可以直接基于这个元组索引来索引或切片 Series：

```
In [3]: pop[('California', 2020):('Texas', 2010)]
Out[3]: (California, 2020)    39538223
        (New York, 2010)      19378102
        (New York, 2020)      20201249
        (Texas, 2010)         25145561
        dtype: int64
```

但便利性仅止于此。例如，如果你需要选择 2010 年的所有值，你需要进行一些混乱（且可能缓慢）的数据处理才能实现：

```
In [4]: pop[[i for i in pop.index if i[1] == 2010]]
Out[4]: (California, 2010)    37253956
        (New York, 2010)      19378102
        (Texas, 2010)         25145561
        dtype: int64
```

这产生了所需的结果，但不如我们在 Pandas 中习惯使用的切片语法那样简洁（或对大型数据集高效）。

#### 更好的方法：Pandas MultiIndex

幸运的是，Pandas 提供了一种更好的方法。我们基于元组的索引本质上是一种初级的多级索引，而 Pandas 的 MultiIndex 类型为我们提供了我们希望拥有的操作类型。我们可以从元组创建一个多级索引，如下所示：

```
In [5]: index = pd.MultiIndex.from_tuples(index)
```

`MultiIndex` 表示多个*级别*的索引——在本例中是州名和年份——以及每个数据点的多个*标签*，这些标签编码了这些级别。

如果我们用这个 `MultiIndex` 重新索引我们的 Series，我们会看到数据的层级表示：

```
In [6]: pop = pop.reindex(index)
      pop
Out[6]: California  2010    37253956
                2020    39538223
        New York    2010    19378102
                2020    20201249
        Texas       2010    25145561
                2020    29145505
dtype: int64
```

这里，Series 表示的前两列显示了多个索引值，而第三列显示了数据。请注意，第一列中缺少一些条目：在这种多级索引表示中，任何空白条目都表示与上面一行相同的值。

现在，要访问第二个索引为 2020 的所有数据，我们可以使用 Pandas 切片表示法：

```
In [7]: pop[:, 2020]
Out[7]: California    39538223
        New York      20201249
        Texas         29145505
dtype: int64
```

结果是一个单级索引的 Series，只包含我们感兴趣的键。这种语法比我们开始时使用的自制元组多级索引解决方案方便得多（而且操作效率也高得多！）。我们现在将进一步讨论在层级索引数据上进行的这种索引操作。

#### MultiIndex 作为额外维度

你可能还注意到另一件事：我们本可以轻松地使用一个带有索引和列标签的简单 `DataFrame` 来存储相同的数据。事实上，Pandas 的构建就考虑到了这种等价性。`unstack` 方法可以快速将多级索引的 Series 转换为常规索引的 `DataFrame`：

```
In [8]: pop_df = pop.unstack()
      pop_df
Out[8]:             2010      2020
        California  37253956  39538223
        New York    19378102  20201249
        Texas       25145561  29145505
```

自然地，`stack` 方法提供了相反的操作：

```
In [9]: pop_df.stack()
Out[9]: California  2010    37253956
                2020    39538223
        New York    2010    19378102
                2020    20201249
        Texas       2010    25145561
                2020    29145505
dtype: int64
```

看到这里，你可能会想，我们为什么还要费心使用层级索引呢？原因很简单：正如我们能够使用多级索引在一维 Series 中操作二维数据一样，我们也可以使用它来操作 Series 或 DataFrame 中三维或更多维的数据。多级索引中的每一级都代表数据的一个额外维度；利用这一特性，我们在表示数据类型时获得了更大的灵活性。具体来说，我们可能想为每个州在每年添加另一列人口统计数据（比如 18 岁以下人口）；使用 MultiIndex，这就像向 DataFrame 添加另一列一样简单：

```
In [10]: pop_df = pd.DataFrame({'total': pop,
                               'under18': [9284094, 8898092,
                                          4318033, 4181528,
                                          6879014, 7432474]})
        pop_df
Out[10]:                  total  under18
California 2010    37253956  9284094
           2020    39538223  8898092
New York   2010    19378102  4318033
           2020    20201249  4181528
Texas      2010    25145561  6879014
           2020    29145505  7432474
```

此外，第 15 章讨论的所有通用函数和其他功能也适用于层级索引。这里我们根据上述数据计算每年 18 岁以下人口的比例：

```
In [11]: f_u18 = pop_df['under18'] / pop_df['total']
        f_u18.unstack()
Out[11]:                  2010      2020
California          0.249211  0.225050
New York            0.222831  0.206994
Texas               0.273568  0.255013
```

这使我们能够轻松快速地操作和探索甚至高维数据。

### MultiIndex 的创建方法

构建多重索引 Series 或 DataFrame 最直接的方法是简单地将两个或更多索引数组的列表传递给构造函数。例如：

```
In [12]: df = pd.DataFrame(np.random.rand(4, 2),
                     index=[['a', 'a', 'b', 'b'], [1, 2, 1, 2]],
                     columns=['data1', 'data2'])
df
Out[12]: 
          data1    data2
a 1  0.748464  0.561409
  2  0.379199  0.622461
b 1  0.701679  0.687932
  2  0.436200  0.950664
```

创建 MultiIndex 的工作在后台完成。

类似地，如果你传递一个以适当元组为键的字典，Pandas 会自动识别这一点并默认使用 MultiIndex：

```
In [13]: data = {('California', 2010): 37253956,
              ('California', 2020): 39538223,
              ('New York', 2010): 19378102,
              ('New York', 2020): 20201249,
              ('Texas', 2010): 25145561,
              ('Texas', 2020): 29145505}
pd.Series(data)
Out[13]: California  2010    37253956
                 2020    39538223
         New York    2010    19378102
                 2020    20201249
         Texas       2010    25145561
                 2020    29145505
dtype: int64
```

尽管如此，有时显式创建 MultiIndex 是有用的；接下来我们将看看几种实现此目的的方法。

### 显式 MultiIndex 构造函数

为了在索引构建方式上获得更大的灵活性，你可以改用 `pd.MultiIndex` 类中可用的构造函数方法。例如，就像我们之前所做的那样，你可以从一个简单的数组列表构建 MultiIndex，该列表给出了每个级别内的索引值：

```
In [14]: pd.MultiIndex.from_arrays([['a', 'a', 'b', 'b'], [1, 2, 1, 2]])
Out[14]: MultiIndex([('a', 1),
                ('a', 2),
                ('b', 1),
                ('b', 2)],
               )
```

或者你可以从一个元组列表构建它，该列表给出了每个点的多个索引值：

```
In [15]: pd.MultiIndex.from_tuples([('a', 1), ('a', 2), ('b', 1), ('b', 2)])
Out[15]: MultiIndex([('a', 1),
                ('a', 2),
                ('b', 1),
                ('b', 2)],
               )
```

你甚至可以从单个索引的笛卡尔积构建它：

```
In [16]: pd.MultiIndex.from_product([['a', 'b'], [1, 2]])
Out[16]: MultiIndex([('a', 1),
                ('a', 2),
                ('b', 1),
                ('b', 2)],
               )
```

类似地，你可以通过传递 `levels`（一个包含每个级别可用索引值的列表的列表）和 `codes`（一个引用这些标签的列表的列表）来直接使用其内部编码构建 MultiIndex：

```
In [17]: pd.MultiIndex(levels=[['a', 'b'], [1, 2]],
                       codes=[[0, 0, 1, 1], [0, 1, 0, 1]])
Out[17]: MultiIndex([('a', 1),
                ('a', 2),
                ('b', 1),
                ('b', 2)],
               )
```

这些对象中的任何一个都可以在创建 Series 或 DataFrame 时作为 `index` 参数传递，或者传递给现有 Series 或 DataFrame 的 `reindex` 方法。

### MultiIndex 级别名称

有时为 MultiIndex 的级别命名会很方便。这可以通过将 `names` 参数传递给前面讨论的任何 MultiIndex 构造函数来实现，或者在事后设置索引的 `names` 属性来实现：

```
In [18]: pop.index.names = ['state', 'year']
        pop
Out[18]: state      year
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

对于更复杂的数据集，这是一种跟踪各种索引值含义的有用方法。

### 用于列的 MultiIndex

在 DataFrame 中，行和列是完全对称的，正如行可以有多个级别的索引一样，列也可以有多个级别。考虑以下内容，这是一些（有些真实的）医疗数据的模拟：

```
In [19]: # 层级索引和列
        index = pd.MultiIndex.from_product([[2013, 2014], [1, 2]],
                                           names=['year', 'visit'])
        columns = pd.MultiIndex.from_product([['Bob', 'Guido', 'Sue'],
                                              ['HR', 'Temp']],
                                             names=['subject', 'type'])

        # 模拟一些数据
        data = np.round(np.random.randn(4, 6), 1)
        data[:, ::2] *= 10
        data += 37

        # 创建 DataFrame
        health_data = pd.DataFrame(data, index=index, columns=columns)
        health_data
```

Out[19]: subject      Bob         Guido         Sue
        type          HR  Temp    HR  Temp    HR  Temp
        year visit
        2013 1        30.0  38.0  56.0  38.3  45.0  35.8
             2        47.0  37.1  27.0  36.0  37.0  36.4
        2014 1        51.0  35.9  24.0  36.7  32.0  36.2
             2        49.0  36.3  48.0  39.2  31.0  35.7

这本质上是四维数据，其中维度是受试者、测量类型、年份和就诊次数。有了这个，我们可以，例如，通过人名索引顶级列，并获得仅包含该人信息的完整 DataFrame：

```
In [20]: health_data['Guido']
Out[20]: type          HR  Temp
        year visit
        2013 1        56.0  38.3
             2        27.0  36.0
        2014 1        24.0  36.7
             2        48.0  39.2
```

### MultiIndex 的索引和切片

MultiIndex 上的索引和切片设计得非常直观，如果你将索引视为附加维度，会更容易理解。我们将首先查看多重索引 Series 的索引，然后是多重索引 DataFrame 对象。

#### 多重索引 Series

考虑我们之前看到的州人口多重索引 Series：

```
In [21]: pop
Out[21]: state      year
        California 2010    37253956
                 2020    39538223
        New York   2010    19378102
                 2020    20201249
        Texas      2010    25145561
                 2020    29145505
dtype: int64
```

我们可以通过使用多个项进行索引来访问单个元素：

```
In [22]: pop['California', 2010]
Out[22]: 37253956
```

MultiIndex 还支持*部分索引*，或仅索引索引中的一个级别。结果是另一个 Series，保留了较低级别的索引：

```
In [23]: pop['California']
Out[23]: year
        2010    37253956
        2020    39538223
dtype: int64
```

只要 MultiIndex 是排序的（参见第 141 页“排序和未排序索引”中的讨论），也可以使用部分切片：

```
In [24]: pop.loc['california':'new york']
Out[24]: state      year
        california 2010    37253956
                 2020    39538223
        new york   2010    19378102
                 2020    20201249
dtype: int64
```

对于排序的索引，可以通过在第一个索引中传递空切片来对较低级别执行部分索引：

```
In [25]: pop[:, 2010]
Out[25]: state
        california    37253956
        new york      19378102
        texas         25145561
dtype: int64
```

其他类型的索引和选择（在第 14 章中讨论）也适用；例如，基于布尔掩码的选择：

```
In [26]: pop[pop > 22000000]
Out[26]: state      year
```

### 多重索引数据框

多重索引数据框的行为方式类似。考虑我们之前使用的示例医疗数据框：

```
In [28]: health_data
Out[28]: subject      Bob       Guido      Sue
         type         HR  Temp   HR  Temp  HR  Temp
         year visit
         2013 1        30.0 38.0  56.0 38.3 45.0 35.8
              2        47.0 37.1  27.0 36.0 37.0 36.4
         2014 1        51.0 35.9  24.0 36.7 32.0 36.2
              2        49.0 36.3  48.0 39.2 31.0 35.7
```

请记住，在数据框中列是主要的，用于多重索引序列的语法同样适用于列。例如，我们可以通过一个简单的操作恢复Guido的心率数据：

```
In [29]: health_data['Guido', 'HR']
Out[29]: year  visit
         2013  1        56.0
               2        27.0
         2014  1        24.0
               2        48.0
         Name: (Guido, HR), dtype: float64
```

此外，与单索引情况一样，我们可以使用第14章介绍的`loc`、`iloc`和`ix`索引器。例如：

```
In [30]: health_data.iloc[:2, :2]
Out[30]: subject      Bob
         type         HR  Temp
         year visit
         2013 1        30.0 38.0
              2        47.0 37.1
```

这些索引器提供了底层二维数据的类数组视图，但`loc`或`iloc`中的每个单独索引都可以传递一个包含多个索引的元组。例如：

```
In [31]: health_data.loc[:, ('Bob', 'HR')]
Out[31]: year  visit
        2013  1      30.0
              2      47.0
        2014  1      51.0
              2      49.0
Name: (Bob, HR), dtype: float64
```

在这些索引元组中使用切片并不特别方便；尝试在元组中创建切片会导致语法错误：

```
In [32]: health_data.loc[(:, 1), (:, 'HR')]
SyntaxError: invalid syntax (3311942670.py, line 1)
```

你可以通过使用Python内置的`slice`函数显式构建所需的切片来绕过这个问题，但在此上下文中更好的方法是使用`IndexSlice`对象，Pandas正是为此情况提供了它。例如：

```
In [33]: idx = pd.IndexSlice
        health_data.loc[idx[:, 1], idx[:, 'HR']]
Out[33]: subject  Bob  Guido  Sue
        type       HR    HR    HR
        year visit
        2013 1      30.0  56.0  45.0
        2014 1      51.0  24.0  32.0
```

如你所见，与多重索引序列和数据框中的数据交互有许多方式，就像本书中的许多工具一样，熟悉它们的最佳方式就是亲自尝试！

### 重新排列多重索引

处理多重索引数据的关键之一是知道如何有效地转换数据。有许多操作可以保留数据集中的所有信息，但为了各种计算目的而重新排列它。我们在`stack`和`unstack`方法中简要看到了一个例子，但还有更多方法可以精细控制层级索引和列之间的数据重新排列，我们将在此进行探讨。

### 排序和未排序的索引

我之前简要提到过一个注意事项，但这里应该更加强调。*如果索引未排序，许多多重索引切片操作将会失败。* 让我们仔细看看。

我们将从创建一些简单的多重索引数据开始，其中的索引*不是按字典顺序排序的*：

```
In [34]: index = pd.MultiIndex.from_product([['a', 'c', 'b'], [1, 2]])
        data = pd.Series(np.random.rand(6), index=index)
        data.index.names = ['char', 'int']
        data
Out[34]: char  int
        a     1    0.280341
              2    0.097290
        c     1    0.206217
              2    0.431771
        b     1    0.100183
              2    0.015851
dtype: float64
```

如果我们尝试获取此索引的部分切片，将会导致错误：

```
In [35]: try:
            data['a':'b']
        except KeyError as e:
            print("KeyError", e)
KeyError 'Key length (1) was greater than MultiIndex lexsort depth (0)'
```

尽管错误信息并不完全清楚，但这是多重索引未排序的结果。由于各种原因，部分切片和其他类似操作要求多重索引中的层级按排序（即字典顺序）排列。Pandas提供了许多便捷例程来执行此类排序，例如数据框的`sort_index`和`sortlevel`方法。我们将在这里使用最简单的`sort_index`：

```
In [36]: data = data.sort_index()
        data
Out[36]: char  int
        a     1    0.280341
              2    0.097290
        b     1    0.100183
              2    0.015851
        c     1    0.206217
              2    0.431771
dtype: float64
```

索引按此方式排序后，部分切片将按预期工作：

```
In [37]: data['a':'b']
Out[37]: char  int
        a     1    0.280341
              2    0.097290
        b     1    0.100183
              2    0.015851
dtype: float64
```

### 堆叠和取消堆叠索引

正如我们之前简要看到的，可以将数据集从堆叠的多重索引转换为简单的二维表示，并可选择指定要使用的层级：

```
In [38]: pop.unstack(level=0)
Out[38]: 
year         2010      2020
state                  
California  37253956  39538223
New York    19378102  20201249
Texas       25145561  29145505

In [39]: pop.unstack(level=1)
Out[39]: 
year         2010      2020
state                  
California  37253956  39538223
New York    19378102  20201249
Texas       25145561  29145505
dtype: int64
```

`unstack`的反向操作是`stack`，这里可以用来恢复原始序列：

```
In [40]: pop.unstack().stack()
Out[40]: 
state       year
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
dtype: int64
```

### 索引设置和重置

重新排列层级数据的另一种方法是将索引标签转换为列；这可以通过`reset_index`方法完成。在人口字典上调用此方法将生成一个数据框，其中包含`state`和`year`列，这些列保存了以前在索引中的信息。为了清晰起见，我们可以选择指定列表示的数据名称：

```
In [41]: pop_flat = pop.reset_index(name='population')
        pop_flat
Out[41]: 
   state  year  population
0  California  2010    37253956
1  California  2020    39538223
2    New York  2010    19378102
3    New York  2020    20201249
4       Texas  2010    25145561
5       Texas  2020    29145505
```

一个常见的模式是从列值构建多重索引。这可以通过数据框的`set_index`方法完成，该方法返回一个多重索引数据框：

```
In [42]: pop_flat.set_index(['state', 'year'])
Out[42]:
                population
state       year
California  2010    37253956
            2020    39538223
New York    2010    19378102
            2020    20201249
Texas       2010    25145561
            2020    29145505
```

在实践中，这种类型的重新索引是探索现实世界数据集时更有用的模式之一。

## 第18章
合并数据集：concat 和 append

一些最有趣的数据研究来自于合并不同的数据源。这些操作可以涉及从两个不同数据集的非常直接的连接到更复杂的数据库风格的连接和合并，这些操作可以正确处理数据集之间的任何重叠。序列和数据框就是基于这种类型的操作构建的，Pandas包含了使这种数据整理快速而直接的函数和方法。

在这里，我们将使用`pd.concat`函数查看序列和数据框的简单连接；稍后我们将深入探讨Pandas中实现的更复杂的内存合并和连接。

我们从标准导入开始：

```
In [1]: import pandas as pd
       import numpy as np
```

为了方便，我们将定义这个函数，它创建一个特定形式的数据框，这在以下示例中将很有用：

```
In [2]: def make_df(cols, ind):
        """快速创建一个数据框"""
        data = {c: [str(c) + str(i) for i in ind]
                for c in cols}
        return pd.DataFrame(data, ind)

### 示例数据框
make_df('ABC', range(3))
```

```
Out[2]:    A   B   C
0  A0  B0  C0
1  A1  B1  C1
2  A2  B2  C2
```

此外，我们将创建一个快速类，用于并排显示多个 DataFrame。该代码利用了特殊的 `_repr_html_` 方法，IPython/Jupyter 使用此方法实现其丰富的对象显示：

```python
In [3]: class display(object):
        """Display HTML representation of multiple objects"""
        template = """<div style="float: left; padding: 10px;">
        <p style='font-family:"Courier New", Courier, monospace'>{0}{1}</p>
        """
        def __init__(self, *args):
            self.args = args
        
        def _repr_html_(self):
            return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                             for a in self.args)
        
        def __repr__(self):
            return '\n\n'.join(a + '\n' + repr(eval(a))
                               for a in self.args)
```

随着我们在下一节继续讨论，其用法将变得更加清晰。

### 回顾：NumPy 数组的连接

Series 和 DataFrame 对象的连接行为类似于 NumPy 数组的连接，可以通过 `np.concatenate` 函数完成，如第 5 章所述。回顾一下，使用该函数，你可以将两个或多个数组的内容组合成一个数组：

```python
In [4]: x = [1, 2, 3]
        y = [4, 5, 6]
        z = [7, 8, 9]
        np.concatenate([x, y, z])
Out[4]: array([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

第一个参数是要连接的数组列表或元组。此外，对于多维数组，它接受一个 `axis` 关键字，允许你指定结果将沿哪个轴进行连接：

```python
In [5]: x = [[1, 2],
        [3, 4]]
        np.concatenate([x, x], axis=1)
Out[5]: array([[1, 2, 1, 2],
        [3, 4, 3, 4]])
```

### 使用 pd.concat 进行简单连接

`pd.concat` 函数提供了与 `np.concatenate` 类似的语法，但包含许多我们稍后将讨论的选项：

```python
# Pandas v1.3.5 中的签名
pd.concat(objs, axis=0, join='outer', ignore_index=False, keys=None,
          levels=None, names=None, verify_integrity=False,
          sort=False, copy=True)
```

`pd.concat` 可用于 Series 或 DataFrame 对象的简单连接，就像 `np.concatenate` 可用于数组的简单连接一样：

```python
In [6]: ser1 = pd.Series(['A', 'B', 'C'], index=[1, 2, 3])
        ser2 = pd.Series(['D', 'E', 'F'], index=[4, 5, 6])
        pd.concat([ser1, ser2])
Out[6]: 1    A
        2    B
        3    C
        4    D
        5    E
        6    F
        dtype: object
```

它也适用于连接更高维度的对象，例如 DataFrame：

```python
In [7]: df1 = make_df('AB', [1, 2])
        df2 = make_df('AB', [3, 4])
        display('df1', 'df2', 'pd.concat([df1, df2])')
Out[7]: df1          df2          pd.concat([df1, df2])
        A   B        A   B        A   B
        1  A1  B1    3  A3  B3    1  A1  B1
        2  A2  B2    4  A4  B4    2  A2  B2
                                   3  A3  B3
                                   4  A4  B4
```

其默认行为是在 DataFrame 内按行连接（即 axis=0）。与 `np.concatenate` 类似，`pd.concat` 允许指定连接将沿哪个轴进行。考虑以下示例：

```python
In [8]: df3 = make_df('AB', [0, 1])
        df4 = make_df('CD', [0, 1])
        display('df3', 'df4', "pd.concat([df3, df4], axis='columns')")
Out[8]: df3          df4          pd.concat([df3, df4], axis='columns')
        A   B        C   D        A   B   C   D
        0  A0  B0    0  C0  D0    0  A0  B0  C0  D0
        1  A1  B1    1  C1  D1    1  A1  B1  C1  D1
```

我们也可以等效地指定 `axis=1`；这里我们使用了更直观的 `axis='columns'`。

### 重复索引

`np.concatenate` 和 `pd.concat` 之间的一个重要区别是，Pandas 连接*会保留索引*，即使结果将具有重复索引！考虑这个简短示例：

```python
In [9]: x = make_df('AB', [0, 1])
       y = make_df('AB', [2, 3])
       y.index = x.index  # 使索引匹配
       display('x', 'y', 'pd.concat([x, y])')
Out[9]: x              y              pd.concat([x, y])
        A    B         A    B         A    B
0  A0  B0    0  A2  B2    0  A0  B0
1  A1  B1    1  A3  B3    1  A1  B1
                                  0  A2  B2
                                  1  A3  B3
```

注意结果中的重复索引。虽然这在 DataFrame 中是有效的，但结果通常不理想。`pd.concat` 提供了几种处理方式。

#### 将重复索引视为错误

如果你想简单地验证 `pd.concat` 结果中的索引没有重叠，可以包含 `verify_integrity` 标志。将其设置为 True 时，如果存在重复索引，连接将引发异常。这是一个示例，为了清晰起见，我们将捕获并打印错误消息：

```python
In [10]: try:
            pd.concat([x, y], verify_integrity=True)
        except ValueError as e:
            print("ValueError:", e)
ValueError: Indexes have overlapping values: Int64Index([0, 1], dtype='int64')
```

#### 忽略索引

有时索引本身并不重要，你宁愿直接忽略它。可以使用 `ignore_index` 标志指定此选项。将其设置为 True 时，连接将为结果 DataFrame 创建一个新的整数索引：

```python
In [11]: display('x', 'y', 'pd.concat([x, y], ignore_index=True)')
Out[11]: x              y              pd.concat([x, y], ignore_index=True)
        A    B         A    B         A    B
0  A0  B0    0  A2  B2    0  A0  B0
1  A1  B1    1  A3  B3    1  A1  B1
                                  2  A2  B2
                                  3  A3  B3
```

#### 添加 MultiIndex 键

另一个选项是使用 `keys` 选项为数据源指定标签；结果将是一个包含数据的层次化索引 Series：

```python
In [12]: display('x', 'y', "pd.concat([x, y], keys=['x', 'y'])")
Out[12]: x              y              pd.concat([x, y], keys=['x', 'y'])
         A  B           A  B           A  B
0  A0  B0  0  A2  B2  x 0  A0  B0
1  A1  B1  1  A3  B3     1  A1  B1
                           y 0  A2  B2
                              1  A3  B3
```

我们可以使用第 17 章讨论的工具，将这个多重索引的 DataFrame 转换为我们感兴趣的表示形式。

### 带连接的连接

在我们刚刚看过的简短示例中，我们主要连接具有共享列名的 DataFrame。在实践中，来自不同来源的数据可能具有不同的列名集合，`pd.concat` 在这种情况下提供了几个选项。考虑以下两个 DataFrame 的连接，它们有一些（但不是全部！）共同的列：

```python
In [13]: df5 = make_df('ABC', [1, 2])
        df6 = make_df('BCD', [3, 4])
        display('df5', 'df6', 'pd.concat([df5, df6])')
Out[13]: df5              df6              pd.concat([df5, df6])
         A  B  C           B  C  D           A  B  C  D
1  A1  B1  C1  3  B3  C3  D3  1  A1  B1  C1  NaN
2  A2  B2  C2  4  B4  C4  D4  2  A2  B2  C2  NaN
                                   3  NaN  B3  C3  D3
                                   4  NaN  B4  C4  D4
```

默认行为是用 NA 值填充没有可用数据的条目。要更改此行为，我们可以调整 `concat` 函数的 `join` 参数。默认情况下，连接是输入列的并集（`join='outer'`），但我们可以使用 `join='inner'` 将其更改为列的交集：

```python
In [14]: display('df5', 'df6',
                "pd.concat([df5, df6], join='inner')")
Out[14]: df5              df6
         A  B  C           B  C  D
1  A1  B1  C1  3  B3  C3  D3
2  A2  B2  C2  4  B4  C4  D4

pd.concat([df5, df6], join='inner')
         B  C
1  B1  C1
2  B2  C2
3  B3  C3
4  B4  C4
```

另一个有用的模式是在连接之前使用 `reindex` 方法，以更精细地控制要删除哪些列：

```python
In [15]: pd.concat([df5, df6.reindex(df5.columns, axis=1)])
Out[15]: 
    A   B   C
1  A1  B1  C1
2  A2  B2  C2
3 NaN  B3  C3
4 NaN  B4  C4
```

### append 方法

由于直接数组连接非常常见，Series 和 DataFrame 对象有一个 `append` 方法，可以用更少的按键完成相同的事情。例如，代替 `pd.concat([df1, df2])`，你可以使用 `df1.append(df2)`：

```python
In [16]: display('df1', 'df2', 'df1.append(df2)')
Out[16]: df1          df2          df1.append(df2)
    A   B          A   B          A   B
1  A1  B1    3  A3  B3    1  A1  B1
2  A2  B2    4  A4  B4    2  A2  B2
                                3  A3  B3
                                4  A4  B4
```

请记住，与 Python 列表的 `append` 和 `extend` 方法不同，Pandas 中的 `append` 方法不会修改原始对象；相反，它创建一个包含组合数据的新对象。它也不是一个非常高效的方法，因为它涉及创建新的索引*和*数据缓冲区。因此，如果你计划进行多次 `append` 操作，通常最好构建一个 DataFrame 对象列表，并将它们一次性传递给 `concat` 函数。

在下一章中，我们将探讨一种更强大的方法来组合来自多个来源的数据：`pd.merge` 中实现的数据库风格的合并/连接。有关 `concat`、`append` 和相关功能的更多信息，请参阅 Pandas 文档中的“Merge, Join, Concatenate and Compare”。

## 第19章
合并数据集：merge与join

Pandas提供的一项重要功能是其高性能的内存连接与合并操作，如果您曾使用过数据库，可能会对此感到熟悉。其主要接口是`pd.merge`函数，我们将通过几个示例来展示其实际应用。

为方便起见，我们将在常规导入后再次定义上一章的显示函数：

```python
In [1]: import pandas as pd
       import numpy as np

       class display(object):
           """Display HTML representation of multiple objects"""
           template = """<div style="float: left; padding: 10px;">
           <p style='font-family:"Courier New", Courier, monospace'>{0}{1}</p>
           """
           def __init__(self, *args):
               self.args = args

           def _repr_html_(self):
               return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                                for a in self.args)

           def __repr__(self):
               return '\n\n'.join(a + '\n' + repr(eval(a))
                                for a in self.args)
```

### 关系代数

`pd.merge`中实现的行为是*关系代数*的一个子集，关系代数是一组用于操作关系数据的形式化规则，构成了大多数数据库中可用操作的概念基础。关系代数方法的优势在于它提出了几种基本操作，这些操作成为对任何数据集进行更复杂操作的构建块。通过在数据库或其他程序中高效实现这套基本操作词汇表，可以执行范围广泛的相当复杂的复合操作。

Pandas在`pd.merge`函数以及Series和DataFrame对象的关联`join`方法中实现了这些基本构建块。正如您将看到的，这些工具使您能够高效地链接来自不同来源的数据。

### 连接类型

`pd.merge`函数实现了多种类型的连接：*一对一*、*多对一*和*多对多*。所有三种连接类型都通过相同的`pd.merge`接口调用；执行的连接类型取决于输入数据的形式。我们将从三种合并类型的简单示例开始，稍后讨论详细选项。

### 一对一连接

也许最简单的合并类型是一对一连接，它在许多方面类似于您在第18章中看到的按列连接。作为一个具体示例，考虑以下两个DataFrame对象，它们包含公司中几位员工的信息：

```python
In [2]: df1 = pd.DataFrame({'employee': ['Bob', 'Jake', 'Lisa', 'Sue'],
                         'group': ['Accounting', 'Engineering',
                                   'Engineering', 'HR']})
        df2 = pd.DataFrame({'employee': ['Lisa', 'Bob', 'Jake', 'Sue'],
                         'hire_date': [2004, 2008, 2012, 2014]})
        display('df1', 'df2')
Out[2]: df1
  employee        group
0      Bob   Accounting
1     Jake  Engineering
2     Lisa  Engineering
3       Sue           HR

df2
  employee  hire_date
0     Lisa       2004
1      Bob       2008
2     Jake       2012
3      Sue       2014
```

要将这些信息合并到单个DataFrame中，我们可以使用`pd.merge`函数：

```python
In [3]: df3 = pd.merge(df1, df2)
        df3
Out[3]: employee        group  hire_date
0      Bob   Accounting       2008
1     Jake  Engineering       2012
2     Lisa  Engineering       2004
3      Sue           HR       2014
```

`pd.merge`函数识别出每个DataFrame都有一个`employee`列，并自动使用此列作为键进行连接。合并的结果是一个新的DataFrame，它组合了来自两个输入的信息。请注意，每个条目在列中的顺序不一定保持不变：在这种情况下，`employee`列在`df1`和`df2`中的顺序不同，而`pd.merge`函数正确地处理了这一点。此外，请记住，合并通常会丢弃索引，除非是按索引合并的特殊情况（请参阅稍后讨论的`left_index`和`right_index`关键字）。

### 多对一连接

多对一连接是指两个键列之一包含重复条目的连接。对于多对一的情况，结果DataFrame将适当地保留这些重复条目。考虑以下多对一连接的示例：

```python
In [4]: df4 = pd.DataFrame({'group': ['Accounting', 'Engineering', 'HR'],
                          'supervisor': ['Carly', 'Guido', 'Steve']})
        display('df3', 'df4', 'pd.merge(df3, df4)')
Out[4]: df3
        employee        group  hire_date
0       Bob      Accounting       2008
1       Jake     Engineering      2012
2       Lisa     Engineering      2004
3       Sue            HR          2014

        df4
        group supervisor
0  Accounting      Carly
1  Engineering    Guido
2          HR      Steve

        pd.merge(df3, df4)
        employee        group  hire_date supervisor
0       Bob      Accounting       2008      Carly
1       Jake     Engineering      2012      Guido
2       Lisa     Engineering      2004      Guido
3       Sue            HR          2014      Steve
```

结果DataFrame增加了一列包含"supervisor"信息，其中信息根据输入的要求在一个或多个位置重复。

### 多对多连接

多对多连接在概念上可能有点令人困惑，但定义明确。如果左右数组中的键列都包含重复项，那么结果就是多对多合并。通过一个具体示例可能会最清楚。考虑以下情况，我们有一个DataFrame显示与特定组相关联的一项或多项技能。

通过执行多对多连接，我们可以恢复与任何个人相关联的技能：

```python
In [5]: df5 = pd.DataFrame({'group': ['Accounting', 'Accounting',
                                    'Engineering', 'Engineering', 'HR', 'HR'],
        'skills': ['math', 'spreadsheets', 'software', 'math',
           'spreadsheets', 'organization'])
        display('df1', 'df5', "pd.merge(df1, df5)")
Out[5]: df1                     df5
    employee      group         group      skills
0      Bob  Accounting  0  Accounting         math
1     Jake  Engineering  1  Accounting  spreadsheets
2     Lisa  Engineering  2  Engineering     software
3      Sue           HR  3  Engineering         math
                              4           HR  spreadsheets
                              5           HR  organization

pd.merge(df1, df5)
    employee      group      skills
0      Bob  Accounting         math
1      Bob  Accounting  spreadsheets
2     Jake  Engineering     software
3     Jake  Engineering         math
4     Lisa  Engineering     software
5     Lisa  Engineering         math
6      Sue           HR  spreadsheets
7      Sue           HR  organization
```

这三种类型的连接可以与其他Pandas工具结合使用，以实现广泛的功能。但在实践中，数据集很少像我们这里处理的这样干净。在下一节中，我们将考虑`pd.merge`提供的一些选项，这些选项使您能够调整连接操作的工作方式。

### 指定合并键

我们已经看到了`pd.merge`的默认行为：它在两个输入之间查找一个或多个匹配的列名，并将其用作键。然而，通常列名不会如此完美地匹配，`pd.merge`提供了多种处理方式。

#### `on`关键字

最简单的方法是使用`on`关键字显式指定键列的名称，该关键字接受一个列名或列名列表：

```python
In [6]: display('df1', 'df2', "pd.merge(df1, df2, on='employee')")
Out[6]: df1                     df2
    employee      group     employee  hire_date
0      Bob  Accounting  0     Lisa       2004
1     Jake  Engineering  1      Bob       2008
2     Lisa  Engineering  2     Jake       2012
3      Sue           HR  3      Sue       2014

pd.merge(df1, df2, on='employee')
    employee      group  hire_date
```

### `left_on` 和 `right_on` 关键字

有时你可能希望合并两个列名不同的数据集；例如，我们可能有一个数据集，其中员工姓名被标记为“name”而不是“employee”。在这种情况下，我们可以使用 `left_on` 和 `right_on` 关键字来指定这两个列名：

```
In [7]: df3 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                  'salary': [70000, 80000, 120000, 90000]})
        display('df1', 'df3', 'pd.merge(df1, df3, left_on="employee",
                right_on="name")')
```

Out[7]: df1 df3
employee group name salary
0 Bob Accounting 0 Bob 70000
1 Jake Engineering 1 Jake 80000
2 Lisa Engineering 2 Lisa 120000
3 Sue HR 3 Sue 90000

pd.merge(df1, df3, left_on="employee", right_on="name")
employee group name salary
0 Bob Accounting Bob 70000
1 Jake Engineering Jake 80000
2 Lisa Engineering Lisa 120000
3 Sue HR Sue 90000

结果中会有一个冗余的列，如果需要，我们可以将其删除——例如，使用 `DataFrame.drop()` 方法：

```
In [8]: pd.merge(df1, df3, left_on="employee", right_on="name").drop('name', axis=1)
Out[8]: employee group salary
0 Bob Accounting 70000
1 Jake Engineering 80000
2 Lisa Engineering 120000
3 Sue HR 90000
```

### `left_index` 和 `right_index` 关键字

有时，你可能不想基于列进行合并，而是希望基于索引进行合并。例如，你的数据可能如下所示：

```
In [9]: df1a = df1.set_index('employee')
        df2a = df2.set_index('employee')
        display('df1a', 'df2a')
```

```
Out[9]: df1a                  df2a
        group              hire_date
        employee          employee
Bob     Accounting        Lisa        2004
Jake    Engineering       Bob         2008
Lisa    Engineering       Jake        2012
Sue     HR                Sue         2014
```

你可以通过在 `pd.merge()` 中指定 `left_index` 和/或 `right_index` 标志来使用索引作为合并的键：

```
In [10]: display('df1a', 'df2a',
                "pd.merge(df1a, df2a, left_index=True, right_index=True)")
Out[10]: df1a                  df2a
        group              hire_date
        employee          employee
Bob     Accounting        Lisa        2004
Jake    Engineering       Bob         2008
Lisa    Engineering       Jake        2012
Sue     HR                Sue         2014

        pd.merge(df1a, df2a, left_index=True, right_index=True)
                group  hire_date
employee
Bob         Accounting        2008
Jake        Engineering       2012
Lisa        Engineering       2004
Sue         HR                2014
```

为了方便，Pandas 提供了 `DataFrame.join()` 方法，它可以在不需要额外关键字的情况下执行基于索引的合并：

```
In [11]: df1a.join(df2a)
Out[11]:                 group  hire_date
employee
Bob         Accounting        2008
Jake        Engineering       2012
Lisa        Engineering       2004
Sue         HR                2014
```

如果你想混合使用索引和列，可以将 `left_index` 与 `right_on` 或 `left_on` 与 `right_index` 结合起来，以获得所需的行为：

```
In [12]: display('df1a', 'df3', "pd.merge(df1a, df3, left_index=True,
                right_on='name')")
Out[12]: df1a                  df3
        group              name  salary
        employee
Bob     Accounting        0     Bob     70000
Jake    Engineering       1     Jake    80000
Lisa    Engineering       2     Lisa    120000
Sue     HR                3     Sue     90000
```

```
pd.merge(df1a, df3, left_index=True, right_on='name')
          group  name  salary
0  Accounting   Bob   70000
1  Engineering  Jake  80000
2  Engineering  Lisa  120000
3           HR   Sue   90000
```

所有这些选项也适用于多个索引和/或多个列；此行为的接口非常直观。有关更多信息，请参阅 Pandas 文档中的“合并、连接和拼接”部分。

### 指定连接的集合运算

在前面的所有示例中，我们忽略了一个执行连接时的重要考虑因素：连接中使用的集合运算类型。当某个值出现在一个键列中但不在另一个键列中时，就会出现这种情况。考虑这个例子：

```
In [13]: df6 = pd.DataFrame({'name': ['Peter', 'Paul', 'Mary'],
                            'food': ['fish', 'beans', 'bread']},
                           columns=['name', 'food'])
        df7 = pd.DataFrame({'name': ['Mary', 'Joseph'],
                            'drink': ['wine', 'beer']},
                           columns=['name', 'drink'])
        display('df6', 'df7', 'pd.merge(df6, df7)')
Out[13]: df6                df7
         name    food        name  drink
0      Peter    fish    0    Mary   wine
1       Paul   beans    1  Joseph   beer
2       Mary   bread

        pd.merge(df6, df7)
         name    food  drink
0       Mary   bread   wine
```

这里我们合并了两个数据集，它们只有一个共同的“name”条目：Mary。默认情况下，结果包含两个输入集合的*交集*；这就是所谓的*内连接*。我们可以使用 `how` 关键字显式指定这一点，其默认值为 "inner"：

```
In [14]: pd.merge(df6, df7, how='inner')
Out[14]:    name    food  drink
0       Mary   bread   wine
```

`how` 关键字的其他选项是 'outer'、'left' 和 'right'。*外连接*返回输入列的并集上的连接，并用 NA 填充缺失值：

```
In [15]: display('df6', 'df7', "pd.merge(df6, df7, how='outer')")
Out[15]: df6                df7
         name    food        name  drink
0      Peter    fish    0    Mary   wine
1       Paul   beans    1  Joseph   beer
2       Mary   bread

pd.merge(df6, df7, how='outer')
    name    food    drink
0   Peter   fish    NaN
1   Paul    beans   NaN
2   Mary    bread   wine
3   Joseph  NaN     beer
```

*左连接*和*右连接*分别返回基于左输入和右输入条目的连接。例如：

```
In [16]: display('df6', 'df7', "pd.merge(df6, df7, how='left')")
Out[16]: df6                     df7
    name    food                name    drink
0   Peter   fish                0   Mary    wine
1   Paul    beans               1   Joseph  beer
2   Mary    bread

pd.merge(df6, df7, how='left')
    name    food    drink
0   Peter   fish    NaN
1   Paul    beans   NaN
2   Mary    bread   wine
```

输出行现在对应于左输入中的条目。使用 `how='right'` 的工作方式类似。

所有这些选项都可以直接应用于前面任何一种连接类型。

### 重叠的列名：`suffixes` 关键字

最后，你可能会遇到两个输入 DataFrame 具有冲突列名的情况。考虑这个例子：

```
In [17]: df8 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                           'rank': [1, 2, 3, 4]})
        df9 = pd.DataFrame({'name': ['Bob', 'Jake', 'Lisa', 'Sue'],
                           'rank': [3, 1, 4, 2]})
        display('df8', 'df9', 'pd.merge(df8, df9, on="name")')
Out[17]: df8                     df9
    name    rank                name    rank
0   Bob     1                   0   Bob     3
1   Jake    2                   1   Jake    1
2   Lisa    3                   2   Lisa    4
3   Sue     4                   3   Sue     2

pd.merge(df8, df9, on="name")
    name    rank_x  rank_y
0   Bob     1       3
1   Jake    2       1
2   Lisa    3       4
3   Sue     4       2
```

因为输出会有两个冲突的列名，合并函数会自动在列名后附加后缀 `_x` 和 `_y`，以使输出列唯一。如果这些默认值不合适，可以使用 `suffixes` 关键字指定自定义后缀：

```
In [18]: pd.merge(df8, df9, on="name", suffixes=["_L", "_R"])
Out[18]:
    name  rank_L  rank_R
0    Bob       1       3
1   Jake       2       1
2   Lisa       3       4
3    Sue       4       2
```

这些后缀适用于任何可能的连接模式，也适用于存在多个重叠列的情况。

在第 20 章中，我们将更深入地探讨关系代数。有关进一步讨论，请参阅 Pandas 文档中的“合并、连接、拼接和比较”部分。

### 示例：美国各州数据

合并和连接操作在组合来自不同来源的数据时最常出现。这里我们将考虑一个关于美国各州及其人口数据的例子：

```
In [19]: # 以下是下载数据的命令
        # repo = "https://raw.githubusercontent.com/jakevdp/data-USstates/master"
        # !cd data && curl -O {repo}/state-population.csv
        # !cd data && curl -O {repo}/state-areas.csv
        # !cd data && curl -O {repo}/state-abbrevs.csv
```

让我们使用 Pandas 的 `read_csv` 函数查看这三个数据集：

```
In [20]: pop = pd.read_csv('data/state-population.csv')
        areas = pd.read_csv('data/state-areas.csv')
        abbrevs = pd.read_csv('data/state-abbrevs.csv')

        display('pop.head()', 'areas.head()', 'abbrevs.head()')
Out[20]: pop.head()
  state/region     ages  year  population
0           AL  under18  2012   1117489.0
1           AL    total  2012   4817528.0
2           AL  under18  2010   1130966.0
3           AL    total  2010   4785570.0
4           AL  under18  2011   1125763.0

areas.head()
  state  area (sq. mi)
```

## 第20章
### 聚合与分组

许多数据分析任务的一个基本环节是高效汇总：计算诸如总和、均值、中位数、最小值和最大值等聚合值，即用一个数字来概括一个可能很大的数据集的某些方面。在本章中，我们将探讨 Pandas 中的聚合操作，从类似于我们在 NumPy 数组上见过的简单操作，到基于 `groupby` 概念的更复杂操作。

为了方便，我们将使用与前几章相同的显示魔法函数：

```python
In [1]: import numpy as np
        import pandas as pd

        class display(object):
            """Display HTML representation of multiple objects"""
            template = """<div style="float: left; padding: 10px;">
            <p style='font-family:"Courier New", Courier, monospace'>{0}{1}</p>
            """
            def __init__(self, *args):
                self.args = args

            def _repr_html_(self):
                return '\n'.join(self.template.format(a, eval(a)._repr_html_())
                                for a in self.args)

            def __repr__(self):
                return '\n\n'.join(a + '\n' + repr(eval(a))
                                for a in self.args)
```

有了这些信息，假设我们想计算一个相对直接的结果：按2010年人口密度对美国各州和地区进行排名。我们显然有数据可以得出这个结果，但我们需要合并数据集才能做到这一点。

我们将从一个多对一的合并开始，这将为我们提供人口数据框中的完整州名。我们希望基于 `pop` 的 `state/region` 列和 `abbrevs` 的 `abbreviation` 列进行合并。我们将使用 `how='outer'` 以确保不会因为标签不匹配而丢弃任何数据：

```python
In [21]: merged = pd.merge(pop, abbrevs, how='outer',
                     left_on='state/region', right_on='abbreviation')
        merged = merged.drop('abbreviation', axis=1) # drop duplicate info
        merged.head()
Out[21]:   state/region    ages  year  population    state
0            AL  under18  2012   1117489.0  Alabama
1            AL    total  2012   4817528.0  Alabama
2            AL  under18  2010   1130966.0  Alabama
3            AL    total  2010   4785570.0  Alabama
4            AL  under18  2011   1125763.0  Alabama
```

让我们仔细检查一下是否有任何不匹配的情况，我们可以通过查找包含空值的行来做到这一点：

```python
In [22]: merged.isnull().any()
Out[22]: state/region    False
ages            False
year            False
population       True
state            True
dtype: bool
```

一些人口值是空值；让我们找出这些是哪些！

```python
In [23]: merged[merged['population'].isnull()].head()
Out[23]:   state/region    ages  year  population state
2448            PR  under18  1990         NaN   NaN
2449            PR    total  1990         NaN   NaN
2450            PR    total  1991         NaN   NaN
```

看起来所有空的人口值都来自2000年之前的波多黎各；这很可能是因为原始数据源中没有这些数据。

更重要的是，我们看到一些新的州条目也是空的，这意味着在 `abbrevs` 键中没有对应的条目！让我们找出哪些地区缺少这种匹配：

```python
In [24]: merged.loc[merged['state'].isnull(), 'state/region'].unique()
Out[24]: array(['PR', 'USA'], dtype=object)
```

我们可以快速推断出问题所在：我们的人口数据包括波多黎各（PR）和整个美国（USA）的条目，而这些条目并未出现在州缩写键中。我们可以通过填入适当的条目来快速修复这些问题：

```python
In [25]: merged.loc[merged['state/region'] == 'PR', 'state'] = 'Puerto Rico'
        merged.loc[merged['state/region'] == 'USA', 'state'] = 'United States'
        merged.isnull().any()
Out[25]: state/region    False
         ages            False
         year            False
         population       True
         state           False
         dtype: bool
```

`state` 列中不再有空值：我们准备就绪了！

现在我们可以使用类似的程序将结果与面积数据合并。检查我们的结果，我们希望基于两个数据框中的 `state` 列进行连接：

```python
In [26]: final = pd.merge(merged, areas, on='state', how='left')
        final.head()
Out[26]:   state/region  ages    year  population    state  area (sq. mi)
         0           AL  under18  2012   1117489.0  Alabama        52423.0
         1           AL  total    2012   4817528.0  Alabama        52423.0
         2           AL  under18  2010   1130966.0  Alabama        52423.0
         3           AL  total    2010   4785570.0  Alabama        52423.0
         4           AL  under18  2011   1125763.0  Alabama        52423.0
```

再次，让我们检查空值，看看是否有任何不匹配：

```python
In [27]: final.isnull().any()
Out[27]: state/region    False
         ages            False
         year            False
         population       True
         state           False
         area (sq. mi)    True
         dtype: bool
```

`area` 列中有空值；我们可以看看哪些地区被忽略了：

```python
In [28]: final['state'][final['area (sq. mi)'].isnull()].unique()
Out[28]: array(['United States'], dtype=object)
```

我们看到我们的面积数据框不包含整个美国的面积。我们可以插入适当的值（例如，使用所有州面积的总和），但在这种情况下，我们将直接删除空值，因为整个美国的人口密度与我们当前的讨论无关：

```python
In [29]: final.dropna(inplace=True)
       final.head()
Out[29]:   state/region  ages  year  population    state  area (sq. mi)
         0           AL  under18  2012  1117489.0  Alabama        52423.0
         1           AL    total  2012  4817528.0  Alabama        52423.0
         2           AL  under18  2010  1130966.0  Alabama        52423.0
         3           AL    total  2010  4785570.0  Alabama        52423.0
         4           AL  under18  2011  1125763.0  Alabama        52423.0
```

现在我们拥有了所有需要的数据。为了回答我们感兴趣的问题，让我们首先选择对应于2010年和总人口的数据部分。我们将使用 `query` 函数来快速完成此操作（这需要安装 NumExpr 包；参见第24章）：

```python
In [30]: data2010 = final.query("year == 2010 & ages == 'total'")
       data2010.head()
Out[30]:   state/region  ages  year  population    state  area (sq. mi)
         3           AL  total  2010  4785570.0  Alabama        52423.0
         91          AK  total  2010   713868.0   Alaska       656425.0
         101         AZ  total  2010  6408790.0  Arizona       114006.0
         189         AR  total  2010  2922280.0  Arkansas       53182.0
         197         CA  total  2010 37333601.0 California      163707.0
```

现在让我们计算人口密度并按顺序显示。我们将首先在 `state` 上重新索引我们的数据，然后计算结果：

```python
In [31]: data2010.set_index('state', inplace=True)
       density = data2010['population'] / data2010['area (sq. mi)']

In [32]: density.sort_values(ascending=False, inplace=True)
       density.head()
Out[32]: state
District of Columbia    8898.897059
Puerto Rico             1058.665149
New Jersey              1009.253268
Rhode Island             681.339159
Connecticut              645.600649
dtype: float64
```

结果是美国各州加上华盛顿特区和波多黎各，按其2010年人口密度（每平方英里居民数）排序的排名。我们可以看到，在这个数据集中，迄今为止人口密度最高的地区是华盛顿特区（即哥伦比亚特区）；在各州中，密度最高的是新泽西州。

我们也可以检查列表的末尾：

```python
In [33]: density.tail()
Out[33]: state
        South Dakota    10.583512
        North Dakota     9.537565
        Montana          6.736171
        Wyoming          5.768079
        Alaska           1.087509
        dtype: float64
```

我们看到，迄今为止人口密度最低的州是阿拉斯加，平均每平方英里略多于一名居民。

当试图使用真实世界的数据源回答问题时，这种类型的数据合并是一项常见任务。我希望这个例子能让你了解一些方法，你可以结合我们涵盖的工具，从数据中获得洞察力！

### 行星数据

这里我们将使用行星数据集，该数据集可通过 Seaborn 包获取（参见第 36 章）。它提供了天文学家在其他恒星周围发现的行星（称为*系外行星*，或简称*外行星*）的信息。可以通过简单的 Seaborn 命令下载：

```
In [2]: import seaborn as sns
        planets = sns.load_dataset('planets')
        planets.shape
Out[2]: (1035, 6)

In [3]: planets.head()
Out[3]:
          method  number  orbital_period   mass  distance  year
0  Radial Velocity       1         269.300   7.10     77.40  2006
1  Radial Velocity       1         874.774   2.21     56.95  2008
2  Radial Velocity       1         763.000   2.60     19.84  2011
3  Radial Velocity       1         326.030  19.40    110.62  2007
4  Radial Velocity       1         516.220  10.50    119.47  2009
```

这包含了截至 2014 年发现的超过一千颗系外行星的一些详细信息。

### Pandas 中的简单聚合

在第 7 章中，我们探讨了 NumPy 数组可用的一些数据聚合方法。与一维 NumPy 数组一样，对于 Pandas Series，聚合会返回单个值：

```
In [4]: rng = np.random.RandomState(42)
        ser = pd.Series(rng.rand(5))
        ser
Out[4]: 0    0.374540
        1    0.950714
        2    0.731994
        3    0.598658
        4    0.156019
        dtype: float64

In [5]: ser.sum()
Out[5]: 2.811925491708157

In [6]: ser.mean()
Out[6]: 0.5623850983416314
```

对于 DataFrame，默认情况下，聚合会返回每列内的结果：

```
In [7]: df = pd.DataFrame({'A': rng.rand(5),
                         'B': rng.rand(5)})
df
Out[7]:
          A         B
0  0.155995  0.020584
1  0.058084  0.969910
2  0.866176  0.832443
3  0.601115  0.212339
4  0.708073  0.181825

In [8]: df.mean()
Out[8]:
A    0.477888
B    0.443420
dtype: float64
```

通过指定 `axis` 参数，你可以改为在每行内进行聚合：

```
In [9]: df.mean(axis='columns')
Out[9]:
0    0.088290
1    0.513997
2    0.849309
3    0.406727
4    0.444949
dtype: float64
```

Pandas Series 和 DataFrame 对象包含了第 7 章提到的所有常见聚合；此外，还有一个便捷方法 `describe`，它为每列计算几个常见的聚合并返回结果。让我们在行星数据上使用它，目前先删除包含缺失值的行：

```
In [10]: planets.dropna().describe()
Out[10]:
              number  orbital_period        mass    distance         year
count     498.000000    4.980000e+02  498.000000  498.000000   498.000000
mean        1.734940    8.357787e+02    2.509320   52.068213  2007.377510
std         1.175720    1.469128e+03    3.636274   46.596041     4.167284
min         1.000000    1.328300e+00    0.003600    1.350000  1989.000000
25%         1.000000    3.827225e+01    0.212500   24.497500  2005.000000
50%         1.000000    3.570000e+02    1.245000   39.940000  2009.000000
75%         2.000000    9.996000e+02    2.867500   59.332500  2011.000000
max         6.000000    1.733750e+04   25.000000  354.000000  2014.000000
```

这个方法帮助我们理解数据集的整体属性。例如，我们在 `year` 列中看到，尽管系外行星早在 1989 年就被发现了，但数据集中一半的行星直到 2010 年或之后才被发现。这在很大程度上要归功于开普勒任务，该任务旨在使用专门设计的太空望远镜寻找其他恒星周围的凌日行星。

表 20-1 总结了其他一些内置的 Pandas 聚合方法。

#### 表 20-1. Pandas 聚合方法列表

| 聚合 | 返回 |
| :--- | :--- |
| count | 项目总数 |
| first, last | 第一个和最后一个项目 |
| mean, median | 均值和中位数 |
| min, max | 最小值和最大值 |
| std, var | 标准差和方差 |
| mad | 平均绝对偏差 |
| prod | 所有项目的乘积 |
| sum | 所有项目的总和 |

这些都是 DataFrame 和 Series 对象的方法。
然而，要更深入地了解数据，简单的聚合通常是不够的。数据摘要的下一级是 `groupby` 操作，它允许你快速高效地对数据子集进行聚合。

### groupby：拆分、应用、合并

简单的聚合可以让你对数据集有个大致了解，但我们通常更倾向于根据某些标签或索引进行条件聚合：这就是所谓的 `groupby` 操作实现的。“group by”这个名字来源于 SQL 数据库语言中的一个命令，但也许用 Rstats 名人 Hadley Wickham 首创的术语来思考它更具启发性：拆分、应用、合并。

#### 拆分、应用、合并

这种拆分-应用-合并操作的一个典型例子，其中“应用”是求和聚合，如图 20-1 所示。
图 20-1 展示了 `groupby` 操作完成的工作：

- 拆分步骤涉及根据指定键的值拆分和分组 DataFrame。
- 应用步骤涉及在每个组内计算某个函数，通常是聚合、转换或过滤。
- 合并步骤将这些操作的结果合并到一个输出数组中。

![](img/58a4eafa216fc6eb4342ecab236a2d16_193_0.png)

图 20-1. groupby 操作的可视化表示¹

虽然这当然可以通过组合前面介绍的掩码、聚合和合并命令手动完成，但一个重要的认识是*中间拆分不需要显式实例化*。相反，`groupby` 可以（通常）在数据上单次遍历中完成此操作，在过程中更新每个组的总和、均值、计数、最小值或其他聚合。`groupby` 的强大之处在于它抽象了这些步骤：用户无需考虑计算在底层*如何*完成，而是可以考虑*整个操作*。

作为一个具体的例子，让我们看看如何使用 Pandas 进行下表所示的计算。我们将从创建输入 DataFrame 开始：

```
In [11]: df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
                  'data': range(6)}, columns=['key', 'data'])
        df
Out[11]:   key  data
0    A     0
1    B     1
2    C     2
3    A     3
4    B     4
5    C     5
```

¹ 生成此图的代码可在在线附录中找到。

最基本的拆分-应用-合并操作可以通过 DataFrame 的 `groupby` 方法计算，传入所需键列的名称：

```
In [12]: df.groupby('key')
Out[12]: <pandas.core.groupby.generic.DataFrameGroupBy object at 0x11d241e20>
```

注意，返回的是一个 `DataFrameGroupBy` 对象，而不是一组 DataFrame 对象。这个对象是魔法所在：你可以将其视为 DataFrame 的一个特殊视图，它准备深入分组，但在应用聚合之前不进行任何实际计算。这种“惰性求值”方法意味着常见的聚合可以以一种对用户几乎透明的方式高效实现。

要产生结果，我们可以将一个聚合应用到这个 `DataFrameGroupBy` 对象上，它将执行适当的 apply/combine 步骤以产生所需的结果：

```
In [13]: df.groupby('key').sum()
Out[13]:
      data
key
A        3
B        5
C        7
```

`sum` 方法只是这里的一种可能性；你可以应用大多数 Pandas 或 NumPy 聚合函数，以及大多数 DataFrame 操作，正如你将在接下来的讨论中看到的。

#### GroupBy 对象

GroupBy 对象是一个灵活的抽象：在许多方面，它可以被简单地视为一组 DataFrame，尽管它在底层做了更复杂的事情。让我们看一些使用行星数据的例子。

GroupBy 提供的最重要的操作可能是 *aggregate*、*filter*、*transform* 和 *apply*。我们将在下一节更详细地讨论每一个，但在那之前，让我们看看一些可以与基本 GroupBy 操作一起使用的其他功能。

#### 列索引

GroupBy 对象支持与 DataFrame 相同的列索引方式，并返回一个修改后的 GroupBy 对象。例如：

```
In [14]: planets.groupby('method')
Out[14]: <pandas.core.groupby.generic.DataFrameGroupBy object at 0x11d1bc820>

In [15]: planets.groupby('method')['orbital_period']
Out[15]: <pandas.core.groupby.generic.SeriesGroupBy object at 0x11d1bcd60>
```

这里我们通过列名从原始DataFrame组中选取了一个特定的Series组。与GroupBy对象一样，在调用聚合操作之前不会进行任何计算：

```
In [16]: planets.groupby('method')['orbital_period'].median()
Out[16]: method
Astrometry                     631.180000
Eclipse Timing Variations     4343.500000
Imaging                      27500.000000
Microlensing                  3300.000000
Orbital Brightness Modulation     0.342887
Pulsar Timing                  66.541900
Pulsation Timing Variations   1170.000000
Radial Velocity               360.200000
Transit                         5.714932
Transit Timing Variations      57.011000
Name: orbital_period, dtype: float64
```

这让我们对每种方法所敏感的轨道周期（以天为单位）的大致范围有了概念。

### 遍历分组

GroupBy对象支持直接遍历各分组，将每个分组作为Series或DataFrame返回：

```
In [17]: for (method, group) in planets.groupby('method'):
            print("{0:30s} shape={1}".format(method, group.shape))
Out[17]: Astrometry                     shape=(2, 6)
Eclipse Timing Variations     shape=(9, 6)
Imaging                      shape=(38, 6)
Microlensing                  shape=(23, 6)
Orbital Brightness Modulation shape=(3, 6)
Pulsar Timing                 shape=(5, 6)
Pulsation Timing Variations   shape=(1, 6)
Radial Velocity               shape=(553, 6)
Transit                       shape=(397, 6)
Transit Timing Variations     shape=(4, 6)
```

这对于手动检查分组以进行调试很有用，但通常使用内置的apply功能要快得多，我们稍后将讨论这一点。

### 分派方法

通过一些Python类魔法，GroupBy对象未显式实现的任何方法都会被传递并调用在分组上，无论它们是DataFrame还是Series对象。例如，使用describe方法等同于在表示每个分组的DataFrame上调用describe：

```
In [18]: planets.groupby('method')['year'].describe().unstack()
Out[18]:
method
Astrometry 2.0
Eclipse Timing Variations 9.0
Imaging 38.0
Microlensing 23.0
Orbital Brightness Modulation 3.0
...
max Pulsar Timing 2011.0
Pulsation Timing Variations 2007.0
Radial Velocity 2014.0
Transit 2014.0
Transit Timing Variations 2014.0
Length: 80, dtype: float64
```

查看此表有助于我们更好地理解数据：例如，直到2014年，绝大多数行星是通过径向速度法和凌日法发现的，尽管后者方法在最近才变得普遍。最新的方法似乎是凌日计时变分法和轨道亮度调制法，它们直到2011年才被用于发现新行星。

请注意，这些分派方法是*应用于每个单独的分组*，然后结果在GroupBy中组合并返回。同样，任何有效的DataFrame/Series方法都可以以类似方式在相应的GroupBy对象上调用。

### 聚合、过滤、转换、应用

前面的讨论集中在用于合并操作的聚合上，但还有更多可用的选项。特别是，GroupBy对象具有aggregate、filter、transform和apply方法，这些方法在组合分组数据之前高效地实现各种有用的操作。

为了以下小节的目的，我们将使用这个DataFrame：

```
In [19]: rng = np.random.RandomState(0)
df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
'data1': range(6),
'data2': rng.randint(0, 10, 6)},
columns = ['key', 'data1', 'data2'])
df
Out[19]:
key data1 data2
0 A 0 5
1 B 1 0
2 C 2 3
3 A 3 3
4 B 4 7
5 C 5 9
```

#### 聚合

你现在熟悉了使用sum、median等的GroupBy聚合，但aggregate方法允许更大的灵活性。它可以接受一个字符串、一个函数或它们的列表，并一次性计算所有聚合。这是一个结合了所有这些的快速示例：

```
In [20]: df.groupby('key').aggregate(['min', np.median, max])
Out[20]: 
        data1          data2
        min median max  min median max
key                                    
A         0    1.5   3    3    4.0   5
B         1    2.5   4    0    3.5   7
C         2    3.5   5    3    6.0   9
```

另一个常见的模式是传递一个字典，将列名映射到要应用于该列的操作：

```
In [21]: df.groupby('key').aggregate({'data1': 'min',
                                    'data2': 'max'})
Out[21]: 
      data1  data2
key              
A         0      5
B         1      7
C         2      9
```

#### 过滤

过滤操作允许你根据分组属性删除数据。例如，我们可能想保留所有标准差大于某个临界值的分组：

```
In [22]: def filter_func(x):
            return x['data2'].std() > 4

        display('df', "df.groupby('key').std()",
                "df.groupby('key').filter(filter_func)")
Out[22]: df 
   key  data1  data2
0   A      0      5
1   B      1      0
2   C      2      3
3   A      3      3
4   B      4      7
5   C      5      9 

        df.groupby('key').std()
          data1    data2
key                     
A      2.12132  1.414214
B      2.12132  4.949747
C      2.12132  4.242641 

        df.groupby('key').filter(filter_func)
   key  data1  data2
1   B      1      0
2   C      2      3
4   B      4      7
5   C      5      9
```

过滤函数应返回一个布尔值，指定该分组是否通过过滤。这里，因为A组的标准差不大于4，所以它从结果中被删除了。

#### 转换

虽然聚合必须返回数据的缩减版本，但转换可以返回完整数据的某种转换版本以重新组合。对于这样的转换，输出与输入具有相同的形状。一个常见的例子是通过减去组均值来使数据居中：

```
In [23]: def center(x):
            return x - x.mean()
        df.groupby('key').transform(center)
Out[23]:    data1  data2
0   -1.5     1.0
1   -1.5    -3.5
2   -1.5    -3.0
3    1.5    -1.0
4    1.5     3.5
5    1.5     3.0
```

#### apply方法

apply方法允许你将任意函数应用于分组结果。该函数应接受一个DataFrame并返回一个Pandas对象（例如，DataFrame、Series）或一个标量；合并步骤的行为将根据返回的输出类型进行调整。

例如，这是一个apply操作，它通过第二列的和来规范化第一列：

```
In [24]: def norm_by_data2(x):
            # x is a DataFrame of group values
            x['data1'] /= x['data2'].sum()
            return x

        df.groupby('key').apply(norm_by_data2)
Out[24]:   key  data1  data2
0    A  0.000000      5
1    B  0.142857      0
2    C  0.166667      3
3    A  0.375000      3
4    B  0.571429      7
5    C  0.416667      9
```

GroupBy中的apply是灵活的：唯一的标准是函数接受一个DataFrame并返回一个Pandas对象或标量。中间做什么由你决定！

### 指定分割键

在前面展示的简单示例中，我们根据单个列名分割DataFrame。这只是定义分组的众多选项之一，我们将在这里介绍一些其他用于指定分组的选项。

#### 提供分组键的列表、数组、Series或索引

键可以是任何长度与DataFrame匹配的Series或列表。例如：

```
In [25]: L = [0, 1, 0, 1, 2, 0]
        df.groupby(L).sum()
Out[25]:    data1  data2
0          7      17
1          4       3
2          4       7
```

当然，这意味着还有另一种更冗长的方式来完成之前的`df.groupby('key')`：

```
In [26]: df.groupby(df['key']).sum()
Out[26]:    data1  data2
key
A          3       8
B          5       7
C          7      12
```

#### 将索引映射到分组的字典或Series

另一种方法是提供一个字典，将索引值映射到分组键：

```
In [27]: df2 = df.set_index('key')
        mapping = {'A': 'vowel', 'B': 'consonant', 'C': 'consonant'}
        display('df2', 'df2.groupby(mapping).sum()')
Out[27]: df2                    df2.groupby(mapping).sum()
        data1  data2           data1  data2
key                                     key
A          0      5      consonant  12      19
B          1      0      vowel       3       8
C          2      3
A          3      3
B          4      7
C          5      9
```

#### 任何Python函数

类似于映射，你可以传递任何Python函数，该函数将输入索引值并输出分组：

### 分组示例

举个例子，只需几行Python代码，我们就能将所有这些操作结合起来，按方法和年代统计已发现的行星数量：

```
In [30]: decade = 10 * (planets['year'] // 10)
        decade = decade.astype(str) + 's'
        decade.name = 'decade'
        planets.groupby(['method', decade])['number'].sum().unstack().fillna(0)
Out[30]:
decade              1980s  1990s  2000s  2010s
method
Astrometry             0.0    0.0    0.0    2.0
Eclipse Timing Variations 0.0    0.0    5.0   10.0
Imaging                0.0    0.0   29.0   21.0
Microlensing           0.0    0.0   12.0   15.0
Orbital Brightness Modulation 0.0    0.0    0.0    5.0
Pulsar Timing          0.0    9.0    1.0    1.0
Pulsation Timing Variations 0.0    0.0    1.0    0.0
Radial Velocity        1.0   52.0  475.0  424.0
Transit                0.0    0.0   64.0  712.0
Transit Timing Variations 0.0    0.0    0.0    9.0
```

这展示了在处理真实数据集时，结合我们迄今为止讨论过的许多操作的强大之处：我们能快速对首次发现之后的系外行星是何时以及如何被探测到的，获得一个粗略的理解。

我建议深入研究这几行代码，并评估每个步骤，以确保你完全理解它们对结果做了什么。这无疑是一个有些复杂的例子，但理解这些部分将为你提供类似探索自己数据的手段。

## 第21章
### 数据透视表

我们已经看到 `groupby` 抽象如何让我们探索数据集中的关系。*数据透视表* 是一种类似的操作，在电子表格和其他处理表格数据的程序中很常见。数据透视表以简单的列式数据作为输入，并将条目分组到一个二维表格中，提供数据的多维汇总。数据透视表和 `groupby` 之间的区别有时会引起混淆；对我来说，将数据透视表视为 `groupby` 聚合的 *多维* 版本会有所帮助。也就是说，你进行拆分-应用-合并，但拆分和合并都发生在二维网格上，而不仅仅是一维索引上。

### 引入数据透视表

对于本节中的示例，我们将使用 *泰坦尼克号* 乘客数据库，该数据库可通过 Seaborn 库获取（参见第36章）：

```
In [1]: import numpy as np
        import pandas as pd
        import seaborn as sns
        titanic = sns.load_dataset('titanic')
```

```
In [2]: titanic.head()
Out[2]:    survived  pclass     sex   age  sibsp  parch     fare embarked  class
0         0       3    male  22.0      1      0   7.2500        S  Third
1         1       1  female  38.0      1      0  71.2833        C  First
2         1       3  female  26.0      0      0   7.9250        S  Third
3         1       1  female  35.0      1      0  53.1000        S  First
4         0       3    male  35.0      0      0   8.0500        S  Third
```

| who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|
| 0 | man | True | NaN | Southampton | no | False |
| 1 | woman | False | C | Cherbourg | yes | False |
| 2 | woman | False | NaN | Southampton | yes | True |
| 3 | woman | False | C | Southampton | yes | False |
| 4 | man | True | NaN | Southampton | no | True |

如输出所示，这包含了关于那次不幸航行中每位乘客的许多数据点，包括性别、年龄、舱位、支付的费用等等。

### 手动构建数据透视表

为了开始更深入地了解这些数据，我们可能会首先根据性别、生存状态或它们的某种组合进行分组。如果你读过上一章，你可能会倾向于应用 `groupby` 操作——例如，让我们看看按性别划分的生存率：

```
In [3]: titanic.groupby('sex')[['survived']].mean()
Out[3]:
        survived
sex
female  0.742038
male    0.188908
```

这给了我们一些初步的见解：总体而言，船上每四位女性中有三位幸存下来，而每五位男性中只有一位幸存！

这很有用，但我们可能想更进一步，同时按性别和，比如说，舱位来查看生存率。使用 `groupby` 的术语，我们可能会这样进行：我们首先按舱位和性别 *分组*，然后 *选择* 生存状态，*应用* 一个均值聚合，*合并* 结果组，最后 *展开* 层次化索引以揭示隐藏的多维性。代码如下：

```
In [4]: titanic.groupby(['sex', 'class'])['survived'].aggregate('mean').unstack()
Out[4]:
class      First    Second     Third
sex
female  0.968085  0.921053  0.500000
male    0.368852  0.157407  0.135447
```

这让我们更好地了解了性别和舱位如何影响生存，但代码开始显得有些杂乱。虽然这个流程的每一步在我们之前讨论过的工具背景下都是合理的，但这一长串代码并不特别易于阅读或使用。这种二维的 `groupby` 非常常见，以至于 Pandas 包含了一个便捷例程 `pivot_table`，它可以简洁地处理这种类型的多维聚合。

### 数据透视表语法

以下是使用 `DataFrame.pivot_table` 方法实现与前面操作等效的代码：

```
In [5]: titanic.pivot_table('survived', index='sex', columns='class', aggfunc='mean')
Out[5]:
class    First    Second     Third
sex
female  0.968085  0.921053  0.500000
male    0.368852  0.157407  0.135447
```

这比手动 `groupby` 方法更具可读性，并且产生相同的结果。正如你对20世纪初跨大西洋邮轮的预期，生存率梯度有利于更高的舱位和数据中记录为女性的人。头等舱女性几乎肯定幸存（嗨，Rose！），而大约每八位三等舱男性中只有一位幸存（抱歉，Jack！）。

### 多级数据透视表

就像在 `groupby` 中一样，数据透视表中的分组可以通过多个级别和多种选项来指定。例如，我们可能对将年龄作为第三个维度感兴趣。我们将使用 `pd.cut` 函数对年龄进行分箱：

```
In [6]: age = pd.cut(titanic['age'], [0, 18, 80])
       titanic.pivot_table('survived', ['sex', age], 'class')
Out[6]:
class              First    Second     Third
sex    age
female (0, 18]   0.909091  1.000000  0.511628
       (18, 80]  0.972973  0.900000  0.423729
male   (0, 18]   0.800000  0.600000  0.215686
       (18, 80]  0.375000  0.071429  0.133663
```

我们也可以在处理列时应用相同的策略；让我们添加关于支付费用的信息，使用 `pd.qcut` 自动计算分位数：

```
In [7]: fare = pd.qcut(titanic['fare'], 2)
       titanic.pivot_table('survived', ['sex', age], [fare, 'class'])
Out[7]:
fare          (-0.001, 14.454]                     (14.454, 512.329]
class              First    Second     Third              First
sex    age
female (0, 18]        NaN  1.000000  0.714286          0.909091
       (18, 80]       NaN  0.880000  0.444444          0.972973
male   (0, 18]        NaN  0.000000  0.260870          0.800000
       (18, 80]       0.0  0.098039  0.125000          0.391304

fare
             Second     Third
sex    age
female (0, 18]  1.000000  0.318182
       (18, 80] 0.914286  0.391304
```

结果是一个具有层次化索引（参见第17章）的四维聚合，以网格形式展示，显示了值之间的关系。

### 其他数据透视表选项

`DataFrame.pivot_table` 方法的完整调用签名如下：

```
# call signature as of Pandas 1.3.5
DataFrame.pivot_table(data, values=None, index=None, columns=None,
                     aggfunc='mean', fill_value=None, margins=False,
                     dropna=True, margins_name='All', observed=False,
                     sort=True)
```

我们已经看到了前三个参数的例子；这里我们将看看其余的一些参数。其中两个选项 `fill_value` 和 `dropna` 与缺失数据有关，并且相当直接；我将不在这里展示它们的例子。

`aggfunc` 关键字控制应用哪种类型的聚合，默认是均值。与 `groupby` 一样，聚合规范可以是一个字符串，代表几种常见选择之一（`'sum'`、`'mean'`、`'count'`、`'min'`、`'max'` 等），或者是一个实现聚合的函数（例如 `np.sum()`、`min()`、`sum()` 等）。此外，它可以被指定为一个字典，将列映射到任何所需的选项：

```
In [8]: titanic.pivot_table(index='sex', columns='class',
                           aggfunc={'survived':sum, 'fare':'mean'})
Out[8]:
fare                          survived
class        First     Second      Third  First Second Third
sex
female  106.125798  21.970121  16.118810     91     70     72
male     67.226127  19.741782  12.661633     45     17     47
```

还要注意，这里我们省略了 `values` 关键字；当为 `aggfunc` 指定映射时，这会自动确定。

有时计算每个分组的总和很有用。这可以通过 `margins` 关键字来完成：

```
In [9]: titanic.pivot_table('survived', index='sex', columns='class', margins=True)
Out[9]:
class     First    Second     Third       All
sex
female  0.968085  0.921053  0.500000  0.742038
male    0.368852  0.157407  0.135447  0.188908
All     0.629630  0.472826  0.242363  0.383838
```

这里，它自动为我们提供了按性别划分的、与舱位无关的生存率，按舱位划分的、与性别无关的生存率，以及38%的总体生存率。边际标签可以通过 `margins_name` 关键字指定；默认为 "All"。

### 示例：出生率数据

作为另一个例子，我们来看一下美国疾病控制与预防中心（CDC）提供的关于美国出生情况的免费数据。（该数据集已被安德鲁·格尔曼及其团队进行了相当广泛的分析；例如，参见关于使用高斯过程进行信号处理的博客文章）：¹

```python
# 下载数据的shell命令：
# !cd data && curl -O \
# https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/births.csv
```

```python
births = pd.read_csv('data/births.csv')
```

查看数据，我们发现它相对简单——它包含了按日期和性别分组的出生数量：

```python
births.head()
```

```
   year  month  day gender  births
0  1969      1  1.0      F    4046
1  1969      1  1.0      M    4440
2  1969      1  2.0      F    4454
3  1969      1  2.0      M    4548
4  1969      1  3.0      F    4548
```

我们可以通过使用数据透视表来进一步理解这些数据。让我们添加一个十年列，并查看男性和女性出生数量随十年的变化：

```python
births['decade'] = 10 * (births['year'] // 10)
births.pivot_table('births', index='decade', columns='gender',
                   aggfunc='sum')
```

```
gender         F         M
decade
1960     1753634   1846572
1970    16263075  17121550
1980    18310351  19243452
1990    19479454  20420553
2000    18229309  19106428
```

我们看到在每个十年中，男性出生数量都超过女性。为了更清楚地看到这一趋势，我们可以使用Pandas内置的绘图工具来可视化每年的总出生人数，如图21-1所示（关于使用Matplotlib进行绘图的讨论，请参见第四部分）：

```python
%matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
births.pivot_table(
    'births', index='year', columns='gender', aggfunc='sum').plot()
plt.ylabel('total births per year');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_206_0.png)

图21-1. 按年份和性别划分的美国总出生人数²

通过一个简单的数据透视表和绘图方法，我们可以立即看到按性别划分的年度出生趋势。从视觉上看，在过去50年里，男性出生人数似乎比女性多约5%。

虽然这不一定与数据透视表直接相关，但利用到目前为止介绍的Pandas工具，我们还可以从这个数据集中提取出一些更有趣的特征。我们必须首先对数据进行一些清理，移除由输入错误的日期（例如，6月31日）或缺失值（例如，6月99日）引起的异常值。一种一次性移除所有这些异常值的简单方法是进行截断；我们将通过一个稳健的sigma-clipping操作来实现：

```python
quartiles = np.percentile(births['births'], [25, 50, 75])
mu = quartiles[1]
sig = 0.74 * (quartiles[2] - quartiles[0])
```

最后一行是对样本标准差的稳健估计，其中的0.74来自高斯分布的四分位距（关于sigma-clipping操作的更多信息，你可以阅读我与Željko Ivezić、Andrew J. Connolly和Alexander Gray合著的《天文学中的统计、数据挖掘与机器学习》（普林斯顿大学出版社））。

有了这个，我们可以使用`query`方法（在第24章进一步讨论）来过滤掉出生数超出这些值的行：

```python
births = births.query('(births > @mu - 5 * @sig) & (births < @mu + 5 * @sig)')
```

接下来，我们将`day`列设置为整数；之前它是一个字符串列，因为数据集中的一些列包含值'null'：

```python
# 将'day'列设置为整数；由于存在null值，它最初是字符串类型
births['day'] = births['day'].astype(int)
```

最后，我们可以将日、月、年组合起来创建一个日期索引（参见第23章）。这使我们能够快速计算出每一行对应的星期几：

```python
# 从年、月、日创建一个日期时间索引
births.index = pd.to_datetime(10000 * births.year +
                             100 * births.month +
                             births.day, format='%Y%m%d')

births['dayofweek'] = births.index.dayofweek
```

利用这一点，我们可以绘制出几十年来按星期几划分的出生情况（见图21-2）。

```python
import matplotlib.pyplot as plt
import matplotlib as mpl

births.pivot_table('births', index='dayofweek',
                  columns='decade', aggfunc='mean').plot()
plt.gca().set(xticks=range(7),
              xticklabels=['Mon', 'Tues', 'Wed', 'Thurs',
                           'Fri', 'Sat', 'Sun'])
plt.ylabel('mean births by day');
```

显然，周末的出生率略低于工作日！请注意，1990年代和2000年代的数据缺失，因为从1989年开始，CDC数据仅包含出生月份。

另一个有趣的视角是绘制按一年中的日期划分的平均出生人数。让我们首先按月份和日期分别对数据进行分组：

```python
births_by_date = births.pivot_table('births',
                                    [births.index.month, births.index.day])
births_by_date.head()
```

```
         births
1 1   4009.225
  2   4247.400
  3   4500.900
  4   4571.350
  5   4603.625
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_208_0.png)

图21-2. 按星期几和十年划分的平均每日出生人数³

结果是一个关于月份和日期的多级索引。为了使其可视化，让我们通过将这些月份和日期与一个虚拟年份变量关联起来，将它们转换为日期（确保选择一个闰年，以便正确处理2月29日！）：

```python
from datetime import datetime
births_by_date.index = [datetime(2012, month, day)
                        for (month, day) in births_by_date.index]
births_by_date.head()
```

```
            births
2012-01-01  4009.225
2012-01-02  4247.400
2012-01-03  4500.900
2012-01-04  4571.350
2012-01-05  4603.625
```

现在，仅关注月份和日期，我们得到了一个反映一年中按日期划分的平均出生人数的时间序列。由此，我们可以使用`plot`方法来绘制数据。它揭示了一些有趣的趋势，如图21-3所示。

```python
# 绘制结果
fig, ax = plt.subplots(figsize=(12, 4))
births_by_date.plot(ax=ax);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_209_0.png)

图21-3. 按日期划分的平均每日出生人数⁴

特别是，这张图的一个显著特征是美国节假日（例如，独立日、劳动节、感恩节、圣诞节、元旦）出生率的下降，尽管这可能反映的是计划/诱导分娩的趋势，而不是对自然分娩的某种深层心理生理影响。关于这一趋势的更多讨论，请参见[安德鲁·格尔曼的博客文章](https://github.com)中的分析和链接。我们将在第32章回到这张图，届时我们将使用Matplotlib的工具来为这张图添加注释。

通过这个简短的例子，你可以看到我们到目前为止见过的许多Python和Pandas工具可以结合起来使用，从而从各种数据集中获得洞见。我们将在未来的章节中看到这些数据操作的一些更复杂的应用！

---

¹ 本节使用的CDC数据集使用的是出生时指定的性别，它称之为“gender”，并将数据限制为男性和女性。虽然性别是一个独立于生物学的谱系，但为了讨论此数据集的一致性和清晰度，我将使用相同的术语。

² 此图的全彩版本可在GitHub上找到。

³ 此图的全彩版本可在GitHub上找到。

⁴ 此图的全尺寸版本可在[GitHub](https://github.com)上找到。

---

## 第22章

### 向量化字符串操作

Python的一个优势在于其处理和操作字符串数据的相对简便性。Pandas在此基础上构建，并提供了一套全面的*向量化字符串操作*，这是处理（即：清理）现实世界数据所需的数据整理工作的重要组成部分。在本章中，我们将介绍一些Pandas字符串操作，然后看看如何使用它们来部分清理一个从互联网收集的非常混乱的食谱数据集。

#### 介绍Pandas字符串操作

我们在前面的章节中看到，像NumPy和Pandas这样的工具如何将算术运算泛化，使我们能够轻松快速地对许多数组元素执行相同的操作。例如：

```python
import numpy as np
x = np.array([2, 3, 5, 7, 11, 13])
x * 2
```

```
array([ 4,  6, 10, 14, 22, 26])
```

这种操作的*向量化*简化了对数据数组进行操作的语法：我们不再需要担心数组的大小或形状，而只需关心我们想要执行什么操作。对于字符串数组，NumPy没有提供如此简单的访问方式，因此你不得不使用更冗长的循环语法：

```python
data = ['peter', 'Paul', 'MARY', 'gUIDO']
[s.capitalize() for s in data]
```

```
['Peter', 'Paul', 'Mary', 'Guido']
```

这或许足以处理一些数据，但如果存在任何缺失值，这种方法就会失效，因此需要额外的检查：

```
In [3]: data = ['peter', 'Paul', None, 'MARY', 'gUIDO']
        [s if s is None else s.capitalize() for s in data]
Out[3]: ['Peter', 'Paul', None, 'Mary', 'Guido']
```

这种手动方法不仅冗长不便，而且容易出错。

Pandas 包含了通过包含字符串的 Pandas Series 和 Index 对象的 `str` 属性来解决向量化字符串操作需求以及正确处理缺失数据需求的功能。因此，例如，如果我们用这些数据创建一个 Pandas Series，我们可以直接调用 `str.capitalize` 方法，该方法内置了缺失值处理：

```
In [4]: import pandas as pd
        names = pd.Series(data)
        names.str.capitalize()
Out[4]: 0    Peter
        1      Paul
        2     None
        3      Mary
        4     Guido
        dtype: object
```

### Pandas 字符串方法表

如果你对 Python 中的字符串操作有很好的理解，大多数 Pandas 字符串语法都足够直观，可能只需列出可用的方法就足够了。我们将从这里开始，然后再深入探讨一些细微之处。本节中的示例使用以下 Series 对象：

```
In [5]: monte = pd.Series(['Graham Chapman', 'John Cleese', 'Terry Gilliam',
                        'Eric Idle', 'Terry Jones', 'Michael Palin'])
```

### 类似于 Python 字符串方法的方法

几乎所有 Python 的内置字符串方法都有对应的 Pandas 向量化字符串方法。以下 Pandas `str` 方法对应 Python 字符串方法：

- len, lower, translate, islower, ljust
- upper, startswith, isupper, rjust, find
- endswith, isnumeric, center, rfind, isalnum
- isdecimal, zfill, index, isalpha, split
- strip, rindex, isdigit, rsplit, rstrip
- capitalize, isspace, partition, lstrip, swapcase

注意这些方法有不同的返回值。有些，比如 lower，返回一个字符串 Series：

```
In [6]: monte.str.lower()
Out[6]: 0    graham chapman
        1       john cleese
        2     terry gilliam
        3         eric idle
        4       terry jones
        5     michael palin
        dtype: object
```

但有些其他方法返回数字：

```
In [7]: monte.str.len()
Out[7]: 0    14
        1    11
        2    13
        3     9
        4    11
        5    13
        dtype: int64
```

或布尔值：

```
In [8]: monte.str.startswith('T')
Out[8]: 0    False
        1    False
        2     True
        3    False
        4     True
        5    False
        dtype: bool
```

还有一些其他方法为每个元素返回列表或其他复合值：

```
In [9]: monte.str.split()
Out[9]: 0    [Graham, Chapman]
        1       [John, Cleese]
        2     [Terry, Gilliam]
        3         [Eric, Idle]
        4       [Terry, Jones]
        5     [Michael, Palin]
        dtype: object
```

随着我们继续讨论，我们将看到对这种列表 Series 对象的进一步操作。

### 使用正则表达式的方法

此外，还有几种方法接受正则表达式（regexps）来检查每个字符串元素的内容，并遵循 Python 内置 `re` 模块的一些 API 约定（见表 22-1）。

表 22-1. Pandas 方法与 Python `re` 模块函数之间的映射

| 方法 | 描述 |
|---|---|
| match | 对每个元素调用 `re.match`，返回布尔值。 |
| extract | 对每个元素调用 `re.match`，将匹配的组作为字符串返回。 |
| findall | 对每个元素调用 `re.findall` |
| replace | 将模式的出现替换为其他字符串 |
| contains | 对每个元素调用 `re.search`，返回布尔值 |
| count | 计算模式的出现次数 |
| split | 等同于 `str.split`，但接受正则表达式 |
| rsplit | 等同于 `str.rsplit`，但接受正则表达式 |

通过这些方法，我们可以执行各种操作。例如，我们可以通过要求每个元素开头的连续字符组来提取名字：

```
In [10]: monte.str.extract('([A-Za-z]+)', expand=False)
Out[10]: 0     Graham
         1       John
         2      Terry
         3       Eric
         4      Terry
         5    Michael
         dtype: object
```

或者我们可以做更复杂的事情，比如找到所有以辅音开头和结尾的名字，利用字符串开头（`^`）和结尾（`$`）的正则表达式字符：

```
In [11]: monte.str.findall(r'^[^AEIOU].*[^aeiou]$')
Out[11]: 0    [Graham Chapman]
         1                  []
         2     [Terry Gilliam]
         3                  []
         4      [Terry Jones]
         5    [Michael Palin]
         dtype: object
```

能够简洁地在 Series 或 DataFrame 条目上应用正则表达式，为数据分析和清理开辟了许多可能性。

### 其他方法

最后，表 22-2 列出了其他方法，这些方法支持其他便捷操作。

表 22-2. 其他 Pandas 字符串方法

| 方法 | 描述 |
|---|---|
| get | 索引每个元素 |
| slice | 切片每个元素 |
| slice_replace | 用传入的值替换每个元素中的切片 |
| cat | 连接字符串 |
| repeat | 重复值 |
| normalize | 返回字符串的 Unicode 形式 |
| pad | 在字符串的左侧、右侧或两侧添加空白 |
| wrap | 将长字符串拆分为长度小于给定宽度的行 |
| join | 使用传入的分隔符连接 Series 中每个元素的字符串 |
| get_dummies | 将虚拟变量提取为 DataFrame |

### 向量化项访问和切片

特别是 `get` 和 `slice` 操作，支持从每个数组进行向量化元素访问。例如，我们可以使用 `str.slice(0, 3)` 获取每个数组的前三个字符的切片。这种行为也可以通过 Python 的正常索引语法获得；例如，`df.str.slice(0, 3)` 等同于 `df.str[0:3]`：

```
In [12]: monte.str[0:3]
Out[12]: 
0    Gra
1    Joh
2    Ter
3    Eri
4    Ter
5    Mic
dtype: object
```

通过 `df.str.get(i)` 和 `df.str[i]` 进行索引也是类似的。

这些索引方法还允许你访问 `split` 返回的数组的元素。例如，要提取每个条目的姓氏，可以将 `split` 与 `str` 索引结合使用：

```
In [13]: monte.str.split().str[-1]
Out[13]: 
0    Chapman
1    Cleese
2    Gilliam
3      Idle
4     Jones
5     Palin
dtype: object
```

### 指示变量

另一个需要额外解释的方法是 `get_dummies` 方法。当你的数据包含某种编码指示符的列时，这很有用。

例如，我们可能有一个数据集，其中包含以代码形式表示的信息，例如 A = “出生在美国”，B = “出生在英国”，C = “喜欢奶酪”，D = “喜欢午餐肉”：

```
In [14]: full_monte = pd.DataFrame({'name': monte,
                                'info': ['B|C|D', 'B|D', 'A|C',
                                         'B|D', 'B|C', 'B|C|D']})

full_monte
Out[14]:                name  info
0   Graham Chapman  B|C|D
1       John Cleese    B|D
2     Terry Gilliam    A|C
3        Eric Idle    B|D
4      Terry Jones    B|C
5    Michael Palin  B|C|D
```

`get_dummies` 例程让我们可以将这些指示变量拆分为一个 DataFrame：

```
In [15]: full_monte['info'].str.get_dummies('|')
Out[15]:    A  B  C  D
0  0  1  1  1
1  0  1  0  1
2  1  0  1  0
3  0  1  0  1
4  0  1  1  0
5  0  1  1  1
```

有了这些操作作为构建块，你可以在清理数据时构建各种字符串处理过程。

我们不会在这里进一步深入这些方法，但我鼓励你阅读 Pandas 在线文档中的“使用文本数据”，或参考第 221 页“进一步资源”中列出的资源。

### 示例：食谱数据库

这些向量化字符串操作在清理混乱的真实世界数据时变得最有用。这里我将通过一个例子来说明，使用一个从网络上各种来源编译的开放食谱数据库。我们的目标是将食谱数据解析成配料列表，这样我们就可以根据手头的配料快速找到食谱。用于编译此数据库的脚本可以在 GitHub 上找到，数据库最新版本的链接也在那里。

这个数据库大约 30 MB，可以使用以下命令下载和解压缩：

```
In [16]: # repo = "https://raw.githubusercontent.com/jakevdp/open-recipe-data/master"
        # !cd data && curl -O {repo}/recipeitems.json.gz
        # !gunzip data/recipeitems.json.gz
```

数据库采用JSON格式，因此我们将使用`pd.read_json`来读取它（此数据集需要设置`lines=True`参数，因为文件的每一行都是一个JSON条目）：

```python
In [17]: recipes = pd.read_json('data/recipeitems.json', lines=True)
         recipes.shape
Out[17]: (173278, 17)
```

我们看到有近175,000条食谱，以及17个列。让我们查看其中一行，看看我们有什么：

```python
In [18]: recipes.iloc[0]
Out[18]: _id          {'$oid': '5160756b96cc62079cc2db15'}
         name          Drop Biscuits and Sausage Gravy
         ingredients   Biscuits\n3 cups All-purpose Flour\n2 Tablespo...
         url           http://thepioneerwoman.com/cooking/2013/03/dro...
         image         http://static.thepioneerwoman.com/cooking/file...
         ts            {'$date': 1365276011104}
         cookTime      PT30M
         source        thepioneerwoman
         recipeYield   12
         datePublished 2013-03-11
         prepTime      PT10M
         description   Late Saturday afternoon, after Marlboro Man ha...
         totalTime     NaN
         creator       NaN
         recipeCategory NaN
         dateModified  NaN
         recipeInstructions NaN
         Name: 0, dtype: object
```

这里有很多信息，但其中大部分形式非常混乱，这是从网络上抓取数据的典型特征。特别是，配料列表是字符串格式；我们需要仔细提取我们感兴趣的信息。让我们首先仔细看看配料：

```python
In [19]: recipes.ingredients.str.len().describe()
Out[19]: count    173278.000000
         mean        244.617926
         std         146.705285
         min           0.000000
         25%         147.000000
         50%         221.000000
         75%         314.000000
         max        9067.000000
         Name: ingredients, dtype: float64
```

配料列表平均长度为250个字符，最短为0，最长接近10,000个字符！

出于好奇，让我们看看哪个食谱的配料列表最长：

```python
In [20]: recipes.name[np.argmax(recipes.ingredients.str.len())]
Out[20]: 'Carrot Pineapple Spice & Brownie Layer Cake with Whipped Cream & Cream Cheese Frosting and Marzipan Carrots'
```

我们可以进行其他聚合探索；例如，我们可以看看有多少食谱是早餐食品（使用正则表达式语法匹配大小写字母）：

```python
In [21]: recipes.description.str.contains('[Bb]reakfast').sum()
Out[21]: 3524
```

或者有多少食谱将肉桂列为配料：

```python
In [22]: recipes.ingredients.str.contains('[Cc]innamon').sum()
Out[22]: 10526
```

我们甚至可以看看是否有任何食谱将配料拼写为"cinamon"：

```python
In [23]: recipes.ingredients.str.contains('[Cc]inamon').sum()
Out[23]: 11
```

这就是使用Pandas字符串工具可以进行的数据探索类型。正是这种数据清洗工作，Python真正擅长。

### 一个简单的食谱推荐器

让我们更进一步，开始构建一个简单的食谱推荐系统：给定一个配料列表，我们想找到使用所有这些配料的任何食谱。虽然概念上很简单，但由于数据的异构性，这个任务变得复杂：例如，没有简单的操作可以从每一行中提取出干净的配料列表。所以，我们将稍微取巧：我们将从一个常见配料列表开始，简单地搜索它们是否出现在每个食谱的配料列表中。为了简单起见，我们暂时只关注草药和香料：

```python
In [24]: spice_list = ['salt', 'pepper', 'oregano', 'sage', 'parsley',
                       'rosemary', 'tarragon', 'thyme', 'paprika', 'cumin']
```

然后我们可以构建一个由True和False值组成的布尔DataFrame，指示每种配料是否出现在列表中：

```python
In [25]: import re
         spice_df = pd.DataFrame({
             spice: recipes.ingredients.str.contains(spice, re.IGNORECASE)
             for spice in spice_list})
         spice_df.head()
Out[25]:    salt  pepper  oregano   sage  parsley  rosemary  tarragon  thyme  paprika  cumin
         0  False   False    False   True    False     False     False  False    False  False
         1  False   False    False  False    False     False     False  False    False  False
         2   True    True    False  False    False     False     False  False    False   True
         3  False   False    False  False    False     False     False  False    False  False
         4  False   False    False  False    False     False     False  False    False  False
```

现在，举个例子，假设我们想找到一个使用欧芹、辣椒粉和龙蒿的食谱。我们可以使用DataFrame的`query`方法非常快速地计算出来，这将在第24章进一步讨论：

```python
In [26]: selection = spice_df.query('parsley & paprika & tarragon')
         len(selection)
Out[26]: 10
```

我们发现只有10个食谱包含这种组合。让我们使用此选择返回的索引来发现这些食谱的名称：

```python
In [27]: recipes.name[selection.index]
Out[27]: 2069      All cremat with a Little Gem, dandelion and wa...
         74964              Lobster with Thermidor butter
         93768    Burton's Southern Fried Chicken with White Gravy
         113926           Mijo's Slow Cooker Shredded Beef
         137686       Asparagus Soup with Poached Eggs
         140530              Fried Oyster Po'boys
         158475       Lamb shank tagine with herb tabbouleh
         158486       Southern fried chicken in buttermilk
         163175    Fried Chicken Sliders with Pickles + Slaw
         165243          Bar Tartine Cauliflower Salad
         Name: name, dtype: object
```

现在我们已经将食谱选择范围从175,000个缩小到10个，我们就可以更明智地决定晚餐想做什么了。

### 深入探索食谱

希望这个例子让你对Pandas字符串方法能够高效执行的数据清洗操作类型有了一点了解（呵呵）。当然，构建一个稳健的食谱推荐系统需要*更多*的工作！从每个食谱中提取完整的配料列表将是这项任务的重要组成部分；不幸的是，使用的格式多种多样，这使得这个过程相对耗时。这指向了一个真理：在数据科学中，现实世界数据的清洗和整理通常占了工作的大部分——而Pandas提供了可以帮助你高效完成这项工作的工具。

## 第23章

### 处理时间序列

Pandas最初是在金融建模的背景下开发的，因此正如你可能预期的那样，它包含了一套用于处理日期、时间和时间索引数据的广泛工具。日期和时间数据有几种形式，我们将在这里讨论：

- *时间戳*：特定的时间点（例如，2021年7月4日上午7:00）。
- *时间间隔和周期*：特定起点和终点之间的一段时间；例如，2021年6月。周期通常指时间间隔的一种特殊情况，其中每个间隔长度均匀且不重叠（例如，由天组成的24小时长的周期）。
- *时间增量或持续时间*：一段精确的时间长度（例如，22.56秒的持续时间）。

本章将介绍如何在Pandas中处理每种类型的日期/时间数据。这绝不是Python或Pandas中可用时间序列工具的完整指南，而是旨在为你作为用户提供如何处理时间序列的广泛概述。我们将首先简要讨论Python中处理日期和时间的工具，然后更具体地讨论Pandas提供的工具。最后，我们将回顾一些在Pandas中处理时间序列数据的简短示例。

### Python 中的日期与时间

Python 生态系统提供了多种表示日期、时间、时间差和时间跨度的方式。虽然 Pandas 提供的时间序列工具在数据科学应用中最为常用，但了解它们与其他 Python 工具的关系也很有帮助。

#### Python 原生日期与时间：datetime 和 dateutil

Python 处理日期和时间的基础对象位于内置的 `datetime` 模块中。结合第三方 `dateutil` 模块，你可以快速执行各种有用的日期和时间操作。例如，你可以使用 `datetime` 类型手动构建一个日期：

```
In [1]: from datetime import datetime
        datetime(year=2021, month=7, day=4)
Out[1]: datetime.datetime(2021, 7, 4, 0, 0)
```

或者，使用 `dateutil` 模块，你可以从各种字符串格式中解析日期：

```
In [2]: from dateutil import parser
        date = parser.parse("4th of July, 2021")
        date
Out[2]: datetime.datetime(2021, 7, 4, 0, 0)
```

一旦你有了一个 `datetime` 对象，你就可以执行诸如打印星期几之类的操作：

```
In [3]: date.strftime('%A')
Out[3]: 'Sunday'
```

这里我们使用了用于打印日期的标准字符串格式代码之一（`'%A'`），你可以在 Python 的 `datetime` 文档的 `strftime` 部分中阅读相关内容。其他有用的日期工具文档可以在 `dateutil` 的在线文档中找到。另一个需要了解的相关包是 `pytz`，它包含了处理时间序列数据中最令人头疼的元素——时区——的工具。

`datetime` 和 `dateutil` 的强大之处在于其灵活性和简洁的语法：你可以使用这些对象及其内置方法轻松执行几乎任何你可能感兴趣的操作。它们的不足之处在于处理大型日期和时间数组时：正如 Python 数值变量的列表与 NumPy 风格的类型化数值数组相比效率较低一样，Python `datetime` 对象的列表与编码日期的类型化数组相比也效率较低。

#### 类型化时间数组：NumPy 的 datetime64

NumPy 的 `datetime64` 数据类型将日期编码为 64 位整数，从而允许日期数组以紧凑的方式表示并进行高效操作。`datetime64` 需要特定的输入格式：

```
In [4]: import numpy as np
        date = np.array('2021-07-04', dtype=np.datetime64)
        date
Out[4]: array('2021-07-04', dtype='datetime64[D]')
```

一旦我们以这种形式获得日期，我们就可以对其进行快速的向量化操作：

```
In [5]: date + np.arange(12)
Out[5]: array(['2021-07-04', '2021-07-05', '2021-07-06', '2021-07-07',
               '2021-07-08', '2021-07-09', '2021-07-10', '2021-07-11',
               '2021-07-12', '2021-07-13', '2021-07-14', '2021-07-15'],
              dtype='datetime64[D]')
```

由于 NumPy `datetime64` 数组中的类型统一，这种操作比直接使用 Python 的 `datetime` 对象要快得多，尤其是在数组变大时（我们在第 6 章介绍了这种向量化操作）。

`datetime64` 和相关的 `timedelta64` 对象的一个细节是，它们建立在*基本时间单位*之上。由于 `datetime64` 对象限于 64 位精度，可编码的时间范围是 $2^{64}$ 乘以这个基本单位。换句话说，`datetime64` 在*时间分辨率*和*最大时间跨度*之间进行了权衡。

例如，如果你想要 1 纳秒的时间分辨率，你只有足够的信息来编码 $2^{64}$ 纳秒的范围，即略低于 600 年。NumPy 会从输入中推断出所需的单位；例如，这是一个基于天的日期时间：

```
In [6]: np.datetime64('2021-07-04')
Out[6]: numpy.datetime64('2021-07-04')
```

这是一个基于分钟的日期时间：

```
In [7]: np.datetime64('2021-07-04 12:00')
Out[7]: numpy.datetime64('2021-07-04T12:00')
```

你可以使用众多格式代码之一来强制指定任何所需的基本单位；例如，这里我们将强制指定一个基于纳秒的时间：

```
In [8]: np.datetime64('2021-07-04 12:59:59.50', 'ns')
Out[8]: numpy.datetime64('2021-07-04T12:59:59.500000000')
```

表 23-1 摘自 NumPy `datetime64` 文档，列出了可用的格式代码及其可以编码的相对和绝对时间跨度。

表 23-1. 日期和时间代码描述

| 代码 | 含义 | 时间跨度（相对） | 时间跨度（绝对） |
| :--- | :--- | :--- | :--- |
| Y | 年 | ± 9.2e18 年 | [公元前 9.2e18 年, 公元后 9.2e18 年] |
| M | 月 | ± 7.6e17 年 | [公元前 7.6e17 年, 公元后 7.6e17 年] |
| W | 周 | ± 1.7e17 年 | [公元前 1.7e17 年, 公元后 1.7e17 年] |
| D | 日 | ± 2.5e16 年 | [公元前 2.5e16 年, 公元后 2.5e16 年] |
| h | 小时 | ± 1.0e15 年 | [公元前 1.0e15 年, 公元后 1.0e15 年] |
| m | 分钟 | ± 1.7e13 年 | [公元前 1.7e13 年, 公元后 1.7e13 年] |
| s | 秒 | ± 2.9e12 年 | [公元前 2.9e9 年, 公元后 2.9e9 年] |
| ms | 毫秒 | ± 2.9e9 年 | [公元前 2.9e6 年, 公元后 2.9e6 年] |
| us | 微秒 | ± 2.9e6 年 | [公元前 290301 年, 公元后 294241 年] |
| ns | 纳秒 | ± 292 年 | [公元 1678 年, 公元 2262 年] |
| ps | 皮秒 | ± 106 天 | [公元 1969 年, 公元 1970 年] |
| fs | 飞秒 | ± 2.6 小时 | [公元 1969 年, 公元 1970 年] |
| as | 阿秒 | ± 9.2 秒 | [公元 1969 年, 公元 1970 年] |

对于我们在现实世界中看到的数据类型，一个有用的默认值是 `datetime64[ns]`，因为它可以以足够精细的精度编码有用的现代日期范围。

最后，请注意，虽然 `datetime64` 数据类型解决了内置 Python `datetime` 类型的一些缺陷，但它缺少 `datetime` 以及特别是 `dateutil` 提供的许多便捷方法和函数。更多信息可以在 NumPy 的 `datetime64` 文档中找到。

#### Pandas 中的日期与时间：两全其美

Pandas 基于刚才讨论的所有工具，提供了一个 `Timestamp` 对象，它结合了 `datetime` 和 `dateutil` 的易用性以及 `numpy.datetime64` 的高效存储和向量化接口。从一组这样的 `Timestamp` 对象中，Pandas 可以构造一个 `DatetimeIndex`，用于索引 `Series` 或 `DataFrame` 中的数据。

例如，我们可以使用 Pandas 工具来重复之前的演示。我们可以解析一个格式灵活的字符串日期，并使用格式代码输出星期几，如下所示：

```
In [9]: import pandas as pd
        date = pd.to_datetime("4th of July, 2021")
        date
Out[9]: Timestamp('2021-07-04 00:00:00')

In [10]: date.strftime('%A')
Out[10]: 'Sunday'
```

此外，我们可以直接在这个对象上执行 NumPy 风格的向量化操作：

```
In [11]: date + pd.to_timedelta(np.arange(12), 'D')
Out[11]: DatetimeIndex(['2021-07-04', '2021-07-05', '2021-07-06', '2021-07-07',
               '2021-07-08', '2021-07-09', '2021-07-10', '2021-07-11',
               '2021-07-12', '2021-07-13', '2021-07-14', '2021-07-15'],
              dtype='datetime64[ns]', freq=None)
```

在下一节中，我们将更仔细地研究如何使用 Pandas 提供的工具来操作时间序列数据。

#### Pandas 时间序列：按时间索引

当你开始按时间戳索引数据时，Pandas 的时间序列工具才真正变得有用。例如，我们可以构造一个具有时间索引数据的 Series 对象：

```
In [12]: index = pd.DatetimeIndex(['2020-07-04', '2020-08-04',
                           '2021-07-04', '2021-08-04'])
        data = pd.Series([0, 1, 2, 3], index=index)
        data
Out[12]: 2020-07-04    0
         2020-08-04    1
         2021-07-04    2
         2021-08-04    3
         dtype: int64
```

现在我们有了这个 Series 中的数据，我们可以利用我们在前面章节中讨论过的任何 Series 索引模式，传递可以强制转换为日期的值：

```
In [13]: data['2020-07-04':'2021-07-04']
Out[13]: 2020-07-04    0
         2020-08-04    1
         2021-07-04    2
         dtype: int64
```

还有一些额外的特殊日期索引操作，例如传递一个年份来获取该年所有数据的切片：

```
In [14]: data['2021']
Out[14]: 2021-07-04    2
         2021-08-04    3
         dtype: int64
```

稍后，我们将看到更多关于日期作为索引的便利性的例子。但首先，让我们更仔细地看看可用的时间序列数据结构。

### Pandas 时间序列数据结构

本节将介绍用于处理时间序列数据的基础 Pandas 数据结构：

- 对于*时间戳*，Pandas 提供了 `Timestamp` 类型。如前所述，这本质上是 Python 原生 `datetime` 的替代品，但它基于更高效的 `numpy.datetime64` 数据类型。相关的索引结构是 `DatetimeIndex`。
- 对于*时间段*，Pandas 提供了 `Period` 类型。这编码了一个基于 `numpy.datetime64` 的固定频率区间。相关的索引结构是 `PeriodIndex`。
- 对于*时间差*或*持续时间*，Pandas 提供了 `Timedelta` 类型。`Timedelta` 是 Python 原生 `datetime.timedelta` 类型的更高效替代品，基于 `numpy.timedelta64`。相关的索引结构是 `TimedeltaIndex`。

这些日期/时间对象中最基本的是 `Timestamp` 和 `DatetimeIndex` 对象。虽然可以直接调用这些类对象，但更常见的是使用 `pd.to_datetime` 函数，它可以解析多种格式。将单个日期传递给 `pd.to_datetime` 会生成一个 `Timestamp`；默认情况下，传递一系列日期会生成一个 `DatetimeIndex`，如下所示：

```
In [15]: dates = pd.to_datetime([datetime(2021, 7, 3), '4th of July, 2021',
       ...:                        '2021-Jul-6', '07-07-2021', '20210708'])
       ...: dates
Out[15]: DatetimeIndex(['2021-07-03', '2021-07-04', '2021-07-06', '2021-07-07',
               '2021-07-08'],
              dtype='datetime64[ns]', freq=None)
```

任何 `DatetimeIndex` 都可以通过 `to_period` 函数转换为 `PeriodIndex`，并添加一个频率代码；这里我们将使用 'D' 表示每日频率：

```
In [16]: dates.to_period('D')
Out[16]: PeriodIndex(['2021-07-03', '2021-07-04', '2021-07-06', '2021-07-07',
             '2021-07-08'],
            dtype='period[D]')
```

`TimedeltaIndex` 是在例如一个日期减去另一个日期时创建的：

```
In [17]: dates - dates[0]
Out[17]: TimedeltaIndex(['0 days', '1 days', '3 days', '4 days', '5 days'],
               dtype='timedelta64[ns]', freq=None)
```

### 规则序列：pd.date_range

为了使创建规则日期序列更加方便，Pandas 提供了几个函数：用于时间戳的 `pd.date_range`，用于时间段的 `pd.period_range`，以及用于时间差的 `pd.timedelta_range`。我们已经看到 Python 的 `range` 和 NumPy 的 `np.arange` 接受一个起点、一个终点和一个可选的步长，并返回一个序列。类似地，`pd.date_range` 接受一个开始日期、一个结束日期和一个可选的频率代码来创建一个规则的日期序列：

```
In [18]: pd.date_range('2015-07-03', '2015-07-10')
Out[18]: DatetimeIndex(['2015-07-03', '2015-07-04', '2015-07-05', '2015-07-06',
               '2015-07-07', '2015-07-08', '2015-07-09', '2015-07-10'],
              dtype='datetime64[ns]', freq='D')
```

或者，日期范围可以不用开始和结束点来指定，而是用一个开始点和时间段数量来指定：

```
In [19]: pd.date_range('2015-07-03', periods=8)
Out[19]: DatetimeIndex(['2015-07-03', '2015-07-04', '2015-07-05', '2015-07-06',
               '2015-07-07', '2015-07-08', '2015-07-09', '2015-07-10'],
              dtype='datetime64[ns]', freq='D')
```

可以通过更改 `freq` 参数来修改间距，该参数默认为 `D`。例如，这里我们构建一个每小时时间戳的范围：

```
In [20]: pd.date_range('2015-07-03', periods=8, freq='H')
Out[20]: DatetimeIndex(['2015-07-03 00:00:00', '2015-07-03 01:00:00',
               '2015-07-03 02:00:00', '2015-07-03 03:00:00',
               '2015-07-03 04:00:00', '2015-07-03 05:00:00',
               '2015-07-03 06:00:00', '2015-07-03 07:00:00'],
              dtype='datetime64[ns]', freq='H')
```

要创建 `Period` 或 `Timedelta` 值的规则序列，类似的 `pd.period_range` 和 `pd.timedelta_range` 函数很有用。以下是一些月度时间段：

```
In [21]: pd.period_range('2015-07', periods=8, freq='M')
Out[21]: PeriodIndex(['2015-07', '2015-08', '2015-09',
               '2015-10', '2015-11', '2015-12',
               '2016-01', '2016-02'],
              dtype='period[M]')
```

以及一个每小时递增的持续时间序列：

```
In [22]: pd.timedelta_range(0, periods=6, freq='H')
Out[22]: TimedeltaIndex(['0 days 00:00:00', '0 days 01:00:00', '0 days 02:00:00',
               '0 days 03:00:00', '0 days 04:00:00', '0 days 05:00:00'],
              dtype='timedelta64[ns]', freq='H')
```

所有这些都需要理解 Pandas 频率代码，这将在下一节中总结。

### 频率和偏移量

这些 Pandas 时间序列工具的基础是*频率*或*日期偏移*的概念。下表总结了可用的主要代码；与前面章节中演示的 `D`（天）和 `H`（小时）代码一样，我们可以使用这些代码来指定任何所需的频率间距。表 23-2 总结了可用的主要代码。

表 23-2. Pandas 频率代码列表

| 代码 | 描述 | 代码 | 描述 |
|---|---|---|---|
| D | 日历日 | B | 工作日 |
| W | 每周 | | |
| M | 月末 | BM | 工作月末 |
| Q | 季末 | BQ | 工作季末 |
| A | 年末 | BA | 工作年末 |
| H | 小时 | BH | 工作小时 |
| T | 分钟 | | |
| S | 秒 | | |
| L | 毫秒 | | |
| U | 微秒 | | |
| N | 纳秒 | | |

月度、季度和年度频率都在指定时间段的末尾标记。在其中任何一个后面添加 `S` 后缀会使其改为在开头标记（见表 23-3）。

表 23-3. 起始索引频率代码列表

| 代码 | 描述 | 代码 | 描述 |
|---|---|---|---|
| MS | 月初 | BMS | 工作月初 |
| QS | 季初 | BQS | 工作季初 |
| AS | 年初 | BAS | 工作年初 |

此外，你可以通过添加一个三字母月份代码作为后缀来更改用于标记任何季度或年度代码的月份：

- Q-JAN, BQ-FEB, QS-MAR, BQS-APR, 等等。
- A-JAN, BA-FEB, AS-MAR, BAS-APR, 等等。

同样，可以通过添加一个三字母星期代码来修改每周频率的分割点：W-SUN, W-MON, W-TUE, W-WED, 等等。

在此基础上，代码可以与数字组合以指定其他频率。例如，对于 2 小时 30 分钟的频率，我们可以将小时（H）和分钟（T）代码组合如下：

```
In [23]: pd.timedelta_range(0, periods=6, freq="2H30T")
Out[23]: TimedeltaIndex(['0 days 00:00:00', '0 days 02:30:00', '0 days 05:00:00',
                       '0 days 07:30:00', '0 days 10:00:00', '0 days 12:30:00'],
                      dtype='timedelta64[ns]', freq='150T')
```

所有这些短代码都引用了 Pandas 时间序列偏移量的特定实例，可以在 `pd.tseries.offsets` 模块中找到。例如，我们可以直接创建一个工作日偏移量，如下所示：

```
In [24]: from pandas.tseries.offsets import BDay
        pd.date_range('2015-07-01', periods=6, freq=BDay())
Out[24]: DatetimeIndex(['2015-07-01', '2015-07-02', '2015-07-03', '2015-07-06',
                       '2015-07-07', '2015-07-08'],
                      dtype='datetime64[ns]', freq='B')
```

有关频率和偏移量使用的更多讨论，请参阅 Pandas 文档中的 DateOffset 部分。

### 重采样、移位和窗口化

能够使用日期和时间作为索引来直观地组织和访问数据是 Pandas 时间序列工具的一个重要方面。索引数据的一般好处（操作期间的自动对齐、直观的数据切片和访问等）仍然适用，并且 Pandas 提供了几个额外的特定于时间序列的操作。

我们将在这里使用一些股票价格数据作为示例来查看其中的一些操作。由于 Pandas 主要在金融环境中开发，它包含一些非常特定于金融数据的工具。例如，附带的 `pandas-datareader` 包（可通过 `pip install pandas-datareader` 安装）知道如何从各种在线源导入数据。这里我们将加载标普 500 价格历史的一部分：

```
In [25]: from pandas_datareader import data

        sp500 = data.DataReader('^GSPC', start='2018', end='2022',
                               data_source='yahoo')
        sp500.head()
Out[25]:                   High         Low        Open       Close      Volume \nDate
2018-01-02  2695.889893  2682.360107  2683.729980  2695.810059  3367250000
2018-01-03  2714.370117  2697.770020  2697.850098  2713.060059  3538660000
2018-01-04  2729.290039  2719.070068  2719.310059  2723.989990  3695260000
2018-01-05  2743.449951  2727.919922  2731.330078  2743.149902  3236620000
2018-01-08  2748.510010  2737.600098  2742.669922  2747.709961  3242650000
```

| 日期 | 调整后收盘价 |
|---|---|
| 2018-01-02 | 2695.810059 |
| 2018-01-03 | 2713.060059 |
| 2018-01-04 | 2723.989990 |
| 2018-01-05 | 2743.149902 |
| 2018-01-08 | 2747.709961 |

为简化起见，我们将仅使用收盘价：

```
In [26]: sp500 = sp500['Close']
```

我们可以使用绘图方法将其可视化，在完成标准的 Matplotlib 设置样板代码之后（参见第四部分）；结果如图 23-1 所示。

```
In [27]: %matplotlib inline
import matplotlib.pyplot as plt
plt.style.use('seaborn-whitegrid')
sp500.plot();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_228_0.png)

图 23-1. 标普500指数收盘价随时间变化

### 重采样与频率转换

处理时间序列数据时，一个常见的需求是以更高或更低的频率进行重采样。这可以使用 `resample` 方法，或者更简单的 `asfreq` 方法来完成。两者之间的主要区别在于，`resample` 本质上是数据聚合，而 `asfreq` 本质上是数据选择。

让我们比较一下，当我们对标普500收盘价数据进行降采样时，两者返回的结果。这里我们将在每个营业年末对数据进行重采样；图 23-2 显示了结果。

```
In [28]: sp500.plot(alpha=0.5, style='-')
        sp500.resample('BA').mean().plot(style=':')
        sp500.asfreq('BA').plot(style='--');
        plt.legend(['input', 'resample', 'asfreq'],
                   loc='upper left');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_229_0.png)

图 23-2. 标普500收盘价的重采样

注意区别：在每个时间点，`resample` 报告的是*前一年的平均值*，而 `asfreq` 报告的是*年末的值*。

对于上采样，`resample` 和 `asfreq` 在很大程度上是等效的，尽管 `resample` 有更多可用的选项。在这种情况下，两种方法的默认行为都是将上采样点留空；即用 NA 值填充。与第 16 章讨论的 `pd.fillna` 函数类似，`asfreq` 接受一个 `method` 参数来指定如何填充值。这里，我们将以每日频率（即包括周末）对营业日数据进行重采样；图 23-3 显示了结果。

```
In [29]: fig, ax = plt.subplots(2, sharex=True)
        data = sp500.iloc[:20]

        data.asfreq('D').plot(ax=ax[0], marker='o')

        data.asfreq('D', method='bfill').plot(ax=ax[1], style='-o')
        data.asfreq('D', method='ffill').plot(ax=ax[1], style='--o')
        ax[1].legend(["back-fill", "forward-fill"]);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_230_0.png)

图 23-3. 前向填充与后向填充插值的比较

由于标普500数据仅存在于营业日，顶部面板存在代表 NA 值的间隙。底部面板显示了两种填充间隙策略之间的差异：前向填充和后向填充。

### 时间偏移

另一个常见的时间序列特定操作是数据在时间上的偏移。为此，Pandas 提供了 `shift` 方法，可用于将数据偏移给定数量的条目。对于以固定频率采样的时间序列数据，这可以为我们提供一种探索随时间变化趋势的方法。

例如，这里我们将数据重采样为每日值，并偏移 364 天，以计算标普500指数随时间的 1 年投资回报率（参见图 23-4）。

```
In [30]: sp500 = sp500.asfreq('D', method='pad')

        ROI = 100 * (sp500.shift(-365) - sp500) / sp500
        ROI.plot()
        plt.ylabel('% Return on Investment after 1 year');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_231_0.png)

图 23-4. 一年后的投资回报率

最差的一年回报率出现在 2019 年 3 月左右，而与冠状病毒相关的市场崩盘恰好在一年后。正如你可能预料的那样，最好的一年回报率出现在 2020 年 3 月，属于那些有足够远见或运气在低位买入的人。

### 滚动窗口

计算滚动统计量是 Pandas 实现的第三种时间序列特定操作。这可以通过 Series 和 DataFrame 对象的 `rolling` 属性来完成，该属性返回一个类似于我们在 `groupby` 操作中看到的视图（参见第 20 章）。这个滚动视图默认提供了许多聚合操作。

例如，我们可以查看股票价格的一年居中滚动均值和标准差（参见图 23-5）。

```
In [31]: rolling = sp500.rolling(365, center=True)

        data = pd.DataFrame({'input': sp500,
                            'one-year rolling_mean': rolling.mean(),
                            'one-year rolling_median': rolling.median()})
        ax = data.plot(style=['-', '--', ':'])
        ax.lines[0].set_alpha(0.3)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_232_0.png)

图 23-5. 标普500指数的滚动统计量

与 `groupby` 操作一样，`aggregate` 和 `apply` 方法可用于自定义滚动计算。

### 进一步学习资源

本章仅简要概述了 Pandas 提供的一些最基本的时间序列工具功能；要进行更全面的讨论，你可以参考 Pandas 在线文档中的“时间序列/日期功能”部分。

另一个极好的资源是 Wes McKinney 所著的《Python for Data Analysis》（O’Reilly 出版）。这是一本关于使用 Pandas 的宝贵参考书。特别是，本书在商业和金融背景下强调了时间序列工具，并更深入地关注了商业日历、时区及相关主题的具体细节。

一如既往，你也可以使用 IPython 的帮助功能来探索和尝试此处讨论的函数和方法的更多选项。我发现这通常是学习新 Python 工具的最佳方式。

### 示例：可视化西雅图自行车流量

作为处理时间序列数据的一个更复杂的例子，让我们看看西雅图弗里蒙特大桥的自行车流量。这些数据来自 2012 年底安装的一个自动自行车计数器，该计数器在大桥东西两侧的人行道上装有感应传感器。每小时的自行车流量可以从 http://data.seattle.gov 下载；弗里蒙特大桥自行车计数器数据集位于交通类别下。

本书使用的 CSV 文件可以按如下方式下载：

```
In [32]: # url = ('https://raw.githubusercontent.com/jakevdp/'
        #        'bicycle-data/main/FremontBridge.csv')
        # !curl -O {url}
```

下载此数据集后，我们可以使用 Pandas 将 CSV 输出读入 DataFrame。我们将指定希望将 Date 列作为索引，并希望自动解析这些日期：

```
In [33]: data = pd.read_csv('FremontBridge.csv', index_col='Date', parse_dates=True)
        data.head()
```

Out[33]:
| 日期 | 弗里蒙特大桥总计 | 弗里蒙特大桥东人行道 | 弗里蒙特大桥西人行道 |
|---|---|---|---|
| 2019-11-01 00:00:00 | 12.0 | 7.0 | 5.0 |
| 2019-11-01 01:00:00 | 7.0 | 0.0 | 7.0 |
| 2019-11-01 02:00:00 | 1.0 | 0.0 | 1.0 |
| 2019-11-01 03:00:00 | 6.0 | 6.0 | 0.0 |
| 2019-11-01 04:00:00 | 6.0 | 5.0 | 1.0 |

为方便起见，我们将缩短列名：

```
In [34]: data.columns = ['Total', 'East', 'West']
```

现在让我们看看这些数据的摘要统计信息：

```
In [35]: data.dropna().describe()
Out[35]:
| | 总计 | 东 | 西 |
|---|---|---|---|
| count | 147255.000000 | 147255.000000 | 147255.000000 |
| mean | 110.341462 | 50.077763 | 60.263699 |
| std | 140.422051 | 64.634038 | 87.252147 |
| min | 0.000000 | 0.000000 | 0.000000 |
| 25% | 14.000000 | 6.000000 | 7.000000 |
| 50% | 60.000000 | 28.000000 | 30.000000 |
| 75% | 145.000000 | 68.000000 | 74.000000 |
| max | 1097.000000 | 698.000000 | 850.000000 |

### 可视化数据

我们可以通过可视化数据来获得一些洞察。让我们从绘制原始数据开始（参见图 23-6）。

```
In [36]: data.plot()
        plt.ylabel('Hourly Bicycle Count');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_234_0.png)

大约 15 万个每小时样本点过于密集，我们难以从中获得太多信息。我们可以通过将数据重采样到更粗的网格上来获得更多洞察。让我们按周进行重采样（参见图 23-7）。

```
In [37]: weekly = data.resample('W').sum()
        weekly.plot(style=['-', ':', '--'])
        plt.ylabel('Weekly bicycle count');
```

这揭示了一些趋势：正如你可能预料的那样，人们在夏天骑自行车比冬天多，即使在特定季节内，自行车使用量每周也有变化（可能取决于天气；参见第 42 章，我们将进一步探讨这一点）。此外，COVID-19 大流行对通勤模式的影响从 2020 年初开始就相当明显。

![](img/58a4eafa216fc6eb4342ecab236a2d16_235_0.png)

图 23-7. 西雅图弗里蒙特大桥每周自行车过桥次数

另一个便于聚合数据的选项是使用滚动均值，利用 `pd.rolling_mean` 函数。这里我们将检查数据的30天滚动均值，并确保窗口居中（见图23-8）。

```python
In [38]: daily = data.resample('D').sum()
         daily.rolling(30, center=True).sum().plot(style=['-', ':', '--'])
         plt.ylabel('mean hourly count');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_235_1.png)

图 23-8. 每周自行车计数的滚动均值

结果的锯齿状是由于窗口的硬性截断造成的。我们可以使用窗口函数获得更平滑的滚动均值版本——例如，高斯窗口，如图23-9所示。以下代码指定了窗口的宽度（此处为50天）和高斯窗口的宽度（此处为10天）：

```python
In [39]: daily.rolling(50, center=True,
                     win_type='gaussian').sum(std=10).plot(style=['-', ':', '--']);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_236_0.png)

### 深入探究数据

虽然这些平滑的数据视图对于了解数据的总体趋势很有用，但它们隐藏了许多结构。例如，我们可能想查看作为一天中时间函数的平均交通量。我们可以使用第20章讨论的 `groupby` 功能来实现这一点（见图23-10）。

```python
In [40]: by_time = data.groupby(data.index.time).mean()
        hourly_ticks = 4 * 60 * 60 * np.arange(6)
        by_time.plot(xticks=hourly_ticks, style=['-', ':', '--']);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_237_0.png)

图 23-10. 平均每小时自行车计数

每小时交通量是一个强烈的双峰序列，峰值出现在上午8点和下午5点左右。这很可能是通勤交通大量过桥的证据。还有一个方向性成分：根据数据，东侧人行道在上午通勤时使用更多，而西侧人行道在下午通勤时使用更多。

我们可能还好奇事情如何根据星期几而变化。同样，我们可以用一个简单的 `groupby` 来实现（见图23-11）。

```python
In [41]: by_weekday = data.groupby(data.index.dayofweek).mean()
        by_weekday.index = ['Mon', 'Tues', 'Wed', 'Thurs', 'Fri', 'Sat', 'Sun']
        by_weekday.plot(style=['-', ':', '--']);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_238_0.png)

图 23-11. 平均每日自行车计数

这显示了工作日和周末总数之间的显著区别，周一至周五的平均过桥骑行者数量大约是周六和周日的两倍。

考虑到这一点，让我们进行一个复合 `groupby`，并查看工作日与周末的每小时趋势。我们将首先按标记周末和一天中时间的标志进行分组：

```python
In [42]: weekend = np.where(data.index.weekday < 5, 'Weekday', 'Weekend')
        by_time = data.groupby([weekend, data.index.time]).mean()
```

现在我们将使用一些将在第31章描述的 Matplotlib 工具，将两个面板并排绘制，如图23-12所示。

```python
In [43]: import matplotlib.pyplot as plt
        fig, ax = plt.subplots(1, 2, figsize=(14, 5))
        by_time.loc['Weekday'].plot(ax=ax[0], title='Weekdays',
                                   xticks=hourly_ticks, style=['-', ':', '--'])
        by_time.loc['Weekend'].plot(ax=ax[1], title='Weekends',
                                   xticks=hourly_ticks, style=['-', ':', '--']);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_239_0.png)

图 23-12. 按工作日和周末划分的平均每小时自行车计数

结果显示了工作周期间的双峰通勤模式，以及周末的单峰休闲模式。更详细地挖掘这些数据，并研究天气、温度、一年中的时间以及其他因素对人们通勤模式的影响，可能会很有趣；进一步的讨论，请参阅我的博客文章“西雅图的骑行量真的在增加吗？”，该文使用了此数据的一个子集。我们还将在第42章的建模背景下重新审视此数据集。

## 第24章
高性能 Pandas：eval 和 query

正如我们在前面章节中已经看到的，PyData 技术栈的强大之处在于 NumPy 和 Pandas 能够通过直观的高级语法将基本操作推送到低级编译代码中：例如 NumPy 中的向量化/广播操作，以及 Pandas 中的分组类型操作。虽然这些抽象对于许多常见用例来说是高效且有效的，但它们通常依赖于创建临时中间对象，这可能导致计算时间和内存使用方面的不必要开销。

为了解决这个问题，Pandas 包含了一些方法，允许你直接访问 C 速度的操作，而无需昂贵的中间数组分配：`eval` 和 `query`，它们依赖于 [NumExpr 包](https://github.com/pydata/numexpr)。在本章中，我将引导你了解它们的用法，并给出一些关于何时可能考虑使用它们的经验法则。

### 动机：query 和 eval：复合表达式

我们之前已经看到 NumPy 和 Pandas 支持快速的向量化操作；例如，当添加两个数组的元素时：

```python
In [1]: import numpy as np
        rng = np.random.default_rng(42)
        x = rng.random(1000000)
        y = rng.random(1000000)
        %timeit x + y
Out[1]: 2.21 ms ± 142 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

正如第6章所讨论的，这比通过 Python 循环或推导式进行加法要快得多：

```python
In [2]: %timeit np.fromiter((xi + yi for xi, yi in zip(x, y)),
                     dtype=x.dtype, count=len(x))
Out[2]: 263 ms ± 43.4 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

但是，当计算复合表达式时，这种抽象可能会变得效率低下。例如，考虑以下表达式：

```python
In [3]: mask = (x > 0.5) & (y < 0.5)
```

因为 NumPy 会计算每个子表达式，所以这大致等同于以下操作：

```python
In [4]: tmp1 = (x > 0.5)
        tmp2 = (y < 0.5)
        mask = tmp1 & tmp2
```

换句话说，*每个中间步骤都在内存中显式分配*。如果 `x` 和 `y` 数组非常大，这可能导致显著的内存和计算开销。NumExpr 库使你能够逐元素计算这种类型的复合表达式，而无需分配完整的中间数组。NumExpr 文档有更多细节，但目前只需说明该库接受一个*字符串*，该字符串给出了你想要计算的 NumPy 风格的表达式：

```python
In [5]: import numexpr
        mask_numexpr = numexpr.evaluate('(x > 0.5) & (y < 0.5)')
        np.all(mask == mask_numexpr)
Out[5]: True
```

这里的好处是 NumExpr 以一种尽可能避免临时数组的方式计算表达式，因此可能比 NumPy 高效得多，尤其是在对大数组进行长序列计算时。我们将在此讨论的 Pandas `eval` 和 `query` 工具在概念上是相似的，本质上是 NumExpr 功能的 Pandas 特定包装器。

### 用于高效操作的 pandas.eval

Pandas 中的 `eval` 函数使用字符串表达式来高效地计算 DataFrame 对象上的操作。例如，考虑以下数据：

```python
In [6]: import pandas as pd
        nrows, ncols = 100000, 100
        df1, df2, df3, df4 = (pd.DataFrame(rng.random((nrows, ncols)))
                              for i in range(4))
```

要使用典型的 Pandas 方法计算所有四个 DataFrame 的总和，我们可以直接写出总和：

```python
In [7]: %timeit df1 + df2 + df3 + df4
Out[7]: 73.2 ms ± 6.72 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

相同的结果可以通过 `pd.eval` 计算，方法是将表达式构建为字符串：

```python
In [8]: %timeit pd.eval('df1 + df2 + df3 + df4')
Out[8]: 34 ms ± 4.2 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

该表达式的 `eval` 版本大约快50%（并且使用更少的内存），同时给出相同的结果：

```python
In [9]: np.allclose(df1 + df2 + df3 + df4,
                pd.eval('df1 + df2 + df3 + df4'))
Out[9]: True
```

`pd.eval` 支持广泛的操作。为了演示这些操作，我们将使用以下整数数据：

```python
In [10]: df1, df2, df3, df4, df5 = (pd.DataFrame(rng.integers(0, 1000, (100, 3)))
                for i in range(5))
```

以下是 `pd.eval` 支持的操作摘要：

#### 算术运算符

`pd.eval` 支持所有算术运算符。例如：

```python
In [11]: result1 = -df1 * df2 / (df3 + df4) - df5
        result2 = pd.eval('-df1 * df2 / (df3 + df4) - df5')
        np.allclose(result1, result2)
Out[11]: True
```

#### 比较运算符

`pd.eval` 支持所有比较运算符，包括链式表达式：

```python
In [12]: result1 = (df1 < df2) & (df2 <= df3) & (df3 != df4)
        result2 = pd.eval('df1 < df2 <= df3 != df4')
        np.allclose(result1, result2)
Out[12]: True
```

#### 位运算符

`pd.eval` 支持 `&` 和 `|` 位运算符：

```python
In [13]: result1 = (df1 < 0.5) & (df2 < 0.5) | (df3 < df4)
        result2 = pd.eval('(df1 < 0.5) & (df2 < 0.5) | (df3 < df4)')
        np.allclose(result1, result2)
Out[13]: True
```

此外，它还支持在布尔表达式中使用字面量 `and` 和 `or`：

```python
In [14]: result3 = pd.eval('(df1 < 0.5) and (df2 < 0.5) or (df3 < df4)')
        np.allclose(result1, result3)
Out[14]: True
```

### 对象属性与索引

`pd.eval` 支持通过 `obj.attr` 语法访问对象属性，以及通过 `obj[index]` 语法访问索引：

```
In [15]: result1 = df2.T[0] + df3.iloc[1]
        result2 = pd.eval('df2.T[0] + df3.iloc[1]')
        np.allclose(result1, result2)
Out[15]: True
```

### 其他操作

其他操作，例如函数调用、条件语句、循环以及其他更复杂的构造，目前在 `pd.eval` 中*尚未*实现。如果你想执行这些更复杂的表达式类型，可以使用 NumExpr 库本身。

### 用于按列操作的 DataFrame.eval

正如 Pandas 有一个顶层的 `pd.eval` 函数，DataFrame 对象也有一个 `eval` 方法，其工作方式类似。`eval` 方法的好处在于可以通过名称引用列。我们将使用这个标记数组作为示例：

```
In [16]: df = pd.DataFrame(rng.random((1000, 3)), columns=['A', 'B', 'C'])
        df.head()
Out[16]:           A         B         C
        0  0.850888  0.966709  0.958690
        1  0.820126  0.385686  0.061402
        2  0.059729  0.831768  0.652259
        3  0.244774  0.140322  0.041711
        4  0.818205  0.753384  0.578851
```

使用上一节中的 `pd.eval`，我们可以这样计算涉及这三列的表达式：

```
In [17]: result1 = (df['A'] + df['B']) / (df['C'] - 1)
        result2 = pd.eval("(df.A + df.B) / (df.C - 1)")
        np.allclose(result1, result2)
Out[17]: True
```

`DataFrame.eval` 方法允许更简洁地计算涉及列的表达式：

```
In [18]: result3 = df.eval('(A + B) / (C - 1)')
        np.allclose(result1, result3)
Out[18]: True
```

注意，这里我们在求值表达式中*将列名视为变量*，结果正是我们所期望的。

### DataFrame.eval 中的赋值

除了刚才讨论的选项外，`DataFrame.eval` 还允许对任何列进行赋值。让我们使用之前那个包含 'A'、'B' 和 'C' 列的 DataFrame：

```
In [19]: df.head()
Out[19]: 
          A         B         C
0  0.850888  0.966709  0.958690
1  0.820126  0.385686  0.061402
2  0.059729  0.831768  0.652259
3  0.244774  0.140322  0.041711
4  0.818205  0.753384  0.578851
```

我们可以使用 `df.eval` 创建一个新列 'D'，并为其赋一个由其他列计算出的值：

```
In [20]: df.eval('D = (A + B) / C', inplace=True)
        df.head()
Out[20]: 
          A         B         C          D
0  0.850888  0.966709  0.958690   1.895916
1  0.820126  0.385686  0.061402  19.638139
2  0.059729  0.831768  0.652259   1.366782
3  0.244774  0.140322  0.041711   9.232370
4  0.818205  0.753384  0.578851   2.715013
```

同样，任何现有列都可以被修改：

```
In [21]: df.eval('D = (A - B) / C', inplace=True)
        df.head()
Out[21]: 
          A         B         C          D
0  0.850888  0.966709  0.958690  -0.120812
1  0.820126  0.385686  0.061402   7.075399
2  0.059729  0.831768  0.652259  -1.183638
3  0.244774  0.140322  0.041711   2.504142
4  0.818205  0.753384  0.578851   0.111982
```

### DataFrame.eval 中的局部变量

`DataFrame.eval` 方法支持一种额外的语法，使其能够与局部 Python 变量一起工作。考虑以下情况：

```
In [22]: column_mean = df.mean(1)
        result1 = df['A'] + column_mean
        result2 = df.eval('A + @column_mean')
        np.allclose(result1, result2)
Out[22]: True
```

这里的 `@` 字符标记一个*变量名*而不是*列名*，它让你能够高效地计算涉及两个“命名空间”的表达式：列的命名空间和 Python 对象的命名空间。请注意，这个 `@` 字符仅由 `DataFrame.eval` *方法*支持，而不被 `pandas.eval` *函数*支持，因为 `pandas.eval` 函数只能访问一个（Python）命名空间。

### DataFrame.query 方法

DataFrame 还有另一个基于求值字符串的方法，称为 `query`。考虑以下情况：

```
In [23]: result1 = df[(df.A < 0.5) & (df.B < 0.5)]
        result2 = pd.eval('df[(df.A < 0.5) & (df.B < 0.5)]')
        np.allclose(result1, result2)
Out[23]: True
```

与我们在讨论 `DataFrame.eval` 时使用的示例一样，这是一个涉及 DataFrame 列的表达式。然而，它无法使用 `DataFrame.eval` 语法来表达！相反，对于这种类型的过滤操作，你可以使用 `query` 方法：

```
In [24]: result2 = df.query('A < 0.5 and B < 0.5')
        np.allclose(result1, result2)
Out[24]: True
```

除了计算效率更高之外，与掩码表达式相比，这种方法更易于阅读和理解。请注意，`query` 方法也接受 `@flag` 来标记局部变量：

```
In [25]: Cmean = df['C'].mean()
        result1 = df[(df.A < Cmean) & (df.B < Cmean)]
        result2 = df.query('A < @Cmean and B < @Cmean')
        np.allclose(result1, result2)
Out[25]: True
```

### 性能：何时使用这些函数

在考虑是否使用 `eval` 和 `query` 时，有两个考虑因素：*计算时间*和*内存使用*。内存使用是最可预测的方面。如前所述，每个涉及 NumPy 数组或 Pandas DataFrame 的复合表达式都会导致临时数组的隐式创建。例如，这个：

```
In [26]: x = df[(df.A < 0.5) & (df.B < 0.5)]
```

大致等同于这个：

```
In [27]: tmp1 = df.A < 0.5
        tmp2 = df.B < 0.5
        tmp3 = tmp1 & tmp2
        x = df[tmp3]
```

如果临时 DataFrame 的大小与你可用的系统内存（通常是几 GB）相比很显著，那么使用 `eval` 或 `query` 表达式是个好主意。你可以使用以下方法检查数组的大致大小（以字节为单位）：

```
In [28]: df.values.nbytes
Out[28]: 32000
```

在性能方面，即使你没有耗尽系统内存，`eval` 也可能更快。问题在于你的临时对象与系统 L1 或 L2 CPU 缓存大小（通常是几 MB）的比较；如果它们大得多，那么 `eval` 可以避免一些可能缓慢的值在不同内存缓存之间的移动。实际上，我发现传统方法和 `eval`/`query` 方法之间的计算时间差异通常并不显著——如果有的话，对于较小的数组，传统方法更快！`eval`/`query` 的主要好处在于节省内存，以及它们有时提供的更简洁的语法。

我们在这里涵盖了 `eval` 和 `query` 的大部分细节；有关更多信息，你可以参考 Pandas 文档。特别是，可以指定不同的解析器和引擎来运行这些查询；有关详细信息，请参阅文档中“增强性能”部分的讨论。

### 进一步资源

在本书的这一部分，我们涵盖了使用 Pandas 进行有效数据分析的许多基础知识。然而，我们的讨论省略了很多内容。要了解更多关于 Pandas 的知识，我推荐以下资源：

*Pandas 在线文档*
这是获取该软件包完整文档的首选来源。虽然文档中的示例通常基于小型生成数据集，但选项的描述是完整的，并且通常对于理解各种函数的使用非常有用。

*Python for Data Analysis*
由 Wes McKinney（Pandas 的原始创建者）撰写，这本书包含了比我们在本章中所能容纳的更多关于 Pandas 包的细节。特别是，McKinney 深入探讨了时间序列工具，这是他作为金融顾问的看家本领。这本书还有许多有趣的例子，展示了如何应用 Pandas 从真实世界的数据集中获取洞察。

### Effective Pandas

这本由 Pandas 开发者 Tom Augspurger 撰写的简短电子书，简明扼要地概述了如何以有效和地道的方式充分利用 Pandas 库的全部功能。

### Pandas on PyVideo

从 PyCon 到 SciPy 再到 PyData，许多会议都设有 Pandas 开发者和高级用户的教程。特别是 PyCon 教程，通常由经过严格审查的演讲者主讲。

利用这些资源，结合这些章节中的讲解，我希望你将能够使用 Pandas 来解决你遇到的任何数据分析问题！

## 第四部分

### 使用 Matplotlib 进行可视化

我们现在将深入探讨用于 Python 可视化的 Matplotlib 包。Matplotlib 是一个基于 NumPy 数组构建的多平台数据可视化库，旨在与更广泛的 SciPy 技术栈协同工作。它由 John Hunter 于 2002 年构想，最初是作为 IPython 的一个补丁，旨在通过 gnuplot 从 IPython 命令行实现交互式的 MATLAB 风格绘图。IPython 的创建者 Fernando Perez 当时正忙于完成他的博士学位，他告诉 John 几个月内都没有时间审查这个补丁。John 将此视为一个契机，决定自己动手，于是 Matplotlib 包诞生了，并于 2003 年发布了 0.1 版本。它早期得到了一个重要的推动，被空间望远镜科学研究所（哈勃望远镜背后的团队）选为首选绘图包，该研究所为 Matplotlib 的开发提供了资金支持，并极大地扩展了其功能。

Matplotlib 最重要的特性之一是其能够与许多操作系统和图形后端良好协作。Matplotlib 支持数十种后端和输出类型，这意味着无论你使用哪种操作系统或需要哪种输出格式，都可以信赖它。这种跨平台、面向所有人的方法一直是 Matplotlib 的巨大优势之一。它带来了庞大的用户群，进而又吸引了活跃的开发者群体，使得 Matplotlib 在科学 Python 世界中拥有了强大的工具和无处不在的地位。

然而，近年来，Matplotlib 的界面和风格开始显得有些过时。R 语言中较新的工具如 ggplot 和 ggvis，以及基于 D3.js 和 HTML5 canvas 的网页可视化工具包，常常让 Matplotlib 显得笨重和过时。尽管如此，我认为我们不能忽视 Matplotlib 作为一个经过充分测试的跨平台图形引擎的优势。最近的 Matplotlib 版本使得设置新的全局绘图样式相对容易（参见第 34 章），并且人们一直在开发新的包，这些包基于其强大的内部机制，通过更简洁、更现代的 API 来驱动 Matplotlib——例如，Seaborn（在第 36 章讨论）、ggpy、HoloViews，甚至 Pandas 本身都可以用作 Matplotlib API 的包装器。即使有了这样的包装器，深入 Matplotlib 的语法来调整最终的绘图输出通常仍然很有用。因此，我相信 Matplotlib 本身将仍然是数据可视化技术栈中的关键部分，即使新的工具意味着社区逐渐不再直接使用 Matplotlib API。

## 第 25 章
Matplotlib 通用技巧

在我们深入探讨使用 Matplotlib 创建可视化的细节之前，有一些关于使用该包的有用事项你需要了解。

#### 导入 Matplotlib

正如我们使用 `np` 作为 NumPy 的缩写，使用 `pd` 作为 Pandas 的缩写一样，我们将使用一些标准的缩写来导入 Matplotlib：

```
In [1]: import matplotlib as mpl
        import matplotlib.pyplot as plt
```

`plt` 接口是我们将最常使用的，正如你将在本书的这一部分中看到的那样。

#### 设置样式

我们将使用 `plt.style` 指令为我们的图形选择合适的美学样式。这里我们将设置 `classic` 样式，这确保我们创建的绘图使用经典的 Matplotlib 样式：

```
In [2]: plt.style.use('classic')
```

在本章中，我们将根据需要调整此样式。有关样式表的更多信息，请参见第 34 章。

#### 显示或不显示？如何显示你的绘图

一个你看不到的可视化不会有太大用处，但你如何查看 Matplotlib 绘图取决于上下文。Matplotlib 的最佳使用方式因你的使用场景而异；大致来说，适用的三种上下文是在脚本中、在 IPython 终端中或在 Jupyter notebook 中使用 Matplotlib。

#### 从脚本绘图

如果你在脚本中使用 Matplotlib，函数 `plt.show` 是你的好帮手。`plt.show` 启动一个事件循环，查找所有当前活动的 `Figure` 对象，并打开一个或多个交互式窗口来显示你的图形。

例如，你可能有一个名为 *myplot.py* 的文件，包含以下内容：

```
# file: myplot.py
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)

plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))

plt.show()
```

然后你可以从命令行提示符运行此脚本，这将打开一个窗口并显示你的图形：

```
$ python myplot.py
```

`plt.show` 命令在底层做了很多工作，因为它必须与你系统的交互式图形后端进行交互。此操作的细节可能因系统甚至安装而异，但 Matplotlib 会尽力为你隐藏所有这些细节。

需要注意的一点是：`plt.show` 命令应*仅在*每个 Python 会话中使用*一次*，并且通常出现在脚本的末尾。多次使用 show 命令可能导致不可预测的、依赖于后端的行为，应尽量避免。

#### 从 IPython Shell 绘图

Matplotlib 也能在 IPython shell（参见第一部分）中无缝工作。如果你指定 Matplotlib 模式，IPython 旨在与 Matplotlib 良好协作。要启用此模式，你可以在启动 ipython 后使用 %matplotlib 魔术命令：

```
In [1]: %matplotlib
Using matplotlib backend: TkAgg

In [2]: import matplotlib.pyplot as plt
```

此时，任何 plt 绘图命令都会导致一个图形窗口打开，并且可以运行进一步的命令来更新绘图。某些更改（例如修改已绘制线条的属性）不会自动绘制：要强制更新，请使用 plt.draw。在 IPython 的 Matplotlib 模式下，不需要使用 plt.show。

#### 从 Jupyter Notebook 绘图

Jupyter notebook 是一个基于浏览器的交互式数据分析工具，可以将叙述、代码、图形、HTML 元素等组合成一个可执行的文档（参见第一部分）。

在 Jupyter notebook 中进行交互式绘图可以通过 %matplotlib 命令完成，其工作方式与 IPython shell 类似。你还可以选择将图形直接嵌入 notebook 中，有两种可能的选项：

- %matplotlib inline 将导致你的绘图以*静态*图像的形式嵌入 notebook。
- %matplotlib notebook 将导致*交互式*绘图嵌入 notebook 中。

对于本书，我们将通常坚持使用默认设置，图形渲染为静态图像（有关此基本绘图示例的结果，请参见图 25-1）：

```
In [3]: %matplotlib inline

In [4]: import numpy as np
        x = np.linspace(0, 10, 100)

        fig = plt.figure()
        plt.plot(x, np.sin(x), '-')
        plt.plot(x, np.cos(x), '--');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_253_0.png)

图 25-1. 基本绘图示例

#### 将图形保存到文件

Matplotlib 的一个很好的特性是能够将图形保存为多种格式。可以使用 savefig 命令保存图形。例如，要将上一个图形保存为 PNG 文件，我们可以运行：

```
In [5]: fig.savefig('my_figure.png')
```

我们现在在当前工作目录中有一个名为 `my_figure.png` 的文件：

```
In [6]: !ls -lh my_figure.png
Out[6]: -rw-r--r--  1 jakevdp  staff  26K Feb  1 06:15 my_figure.png
```

为了确认它包含我们认为它包含的内容，让我们使用 IPython Image 对象来显示此文件的内容（参见图 25-2）。

```
In [7]: from IPython.display import Image
        Image('my_figure.png')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_254_0.png)

图 25-2. 基本绘图的 PNG 渲染

在 savefig 中，文件格式是从给定文件名的扩展名推断出来的。根据你安装的后端，可以使用许多不同的文件格式。你可以使用图形画布对象的以下方法来查找你的系统支持的文件类型列表：

```
In [8]: fig.canvas.get_supported_filetypes()
Out[8]: {'eps': 'Encapsulated Postscript',
         'jpg': 'Joint Photographic Experts Group',
         'jpeg': 'Joint Photographic Experts Group',
         'pdf': 'Portable Document Format',
         'pgf': 'PGF code for LaTeX',
         'png': 'Portable Network Graphics',
         'ps': 'Postscript',
         'raw': 'Raw RGBA bitmap',
         'rgba': 'Raw RGBA bitmap',
         'svg': 'Scalable Vector Graphics',
         'svgz': 'Scalable Vector Graphics',
         'tif': 'Tagged Image File Format',
         'tiff': 'Tagged Image File Format'}
```

请注意，保存图形时，不需要使用 plt.show 或前面讨论的相关命令。

### 一价双享的两种接口

Matplotlib 一个可能令人困惑的特性是其双重接口：一个便捷的、基于状态的 MATLAB 风格接口，以及一个更强大的面向对象接口。我将在此快速强调两者之间的区别。

### MATLAB 风格接口

Matplotlib 最初是为 MATLAB 用户设计的 Python 替代品，其许多语法都反映了这一事实。MATLAB 风格的工具包含在 `pyplot` (`plt`) 接口中。例如，以下代码对 MATLAB 用户来说可能看起来相当熟悉（图 25-3 展示了结果）。

```
In [9]: plt.figure()  # create a plot figure

        # create the first of two panels and set current axis
        plt.subplot(2, 1, 1) # (rows, columns, panel number)
        plt.plot(x, np.sin(x))

        # create the second panel and set current axis
        plt.subplot(2, 1, 2)
        plt.plot(x, np.cos(x));
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_255_0.png)

重要的是要认识到这个接口是*有状态的*：它跟踪“当前”的图形和坐标轴，所有 `plt` 命令都应用于这些对象。你可以使用 `plt.gcf`（获取当前图形）和 `plt.gca`（获取当前坐标轴）例程来获取对这些对象的引用。

虽然这种有状态接口对于简单绘图来说快速且方便，但很容易遇到问题。例如，一旦创建了第二个面板，我们如何返回并添加内容到第一个面板？这在 MATLAB 风格接口中是可能的，但有点笨拙。幸运的是，有一个更好的方法。

### 面向对象接口

面向对象接口适用于这些更复杂的情况，以及当你想要对图形有更多控制时。在面向对象接口中，绘图函数是显式 `Figure` 和 `Axes` 对象的*方法*，而不是依赖于某种“活动”图形或坐标轴的概念。要使用这种绘图风格重新创建之前的绘图，如图 25-4 所示，你可以这样做：

```
In [10]: # First create a grid of plots
        # ax will be an array of two Axes objects
        fig, ax = plt.subplots(2)

        # Call plot() method on the appropriate object
        ax[0].plot(x, np.sin(x))
        ax[1].plot(x, np.cos(x));
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_256_0.png)

图 25-4. 使用面向对象接口的子图

对于更简单的绘图，选择哪种风格在很大程度上取决于个人偏好，但随着绘图变得越来越复杂，面向对象方法可能成为必需。在接下来的章节中，我们将根据最方便的情况，在 MATLAB 风格和面向对象接口之间切换。在大多数情况下，差异很小，就像将 `plt.plot` 切换为 `ax.plot`，但有一些陷阱我会在后续章节中遇到时重点指出。

## 第 26 章
### 简单线图

也许所有绘图中最简单的就是单个函数 $y = f(x)$ 的可视化。在这里，我们将首次了解如何创建这种类型的简单绘图。与所有后续章节一样，我们将从设置绘图环境并导入我们将使用的包开始：

```
In [1]: %matplotlib inline
       import matplotlib.pyplot as plt
       plt.style.use('seaborn-whitegrid')
       import numpy as np
```

对于所有 Matplotlib 绘图，我们首先创建一个图形和坐标轴。最简单的形式可以这样做（参见图 26-1）。

```
In [2]: fig = plt.figure()
       ax = plt.axes()
```

在 Matplotlib 中，*图形*（`plt.Figure` 类的一个实例）可以被视为一个单一的容器，包含所有代表坐标轴、图形、文本和标签的对象。*坐标轴*（`plt.Axes` 类的一个实例）就是我们上面看到的：一个带有刻度、网格和标签的边界框，它最终将包含构成我们可视化的绘图元素。在本书的这一部分，我通常会使用变量名 `fig` 来指代图形实例，使用 `ax` 来指代坐标轴实例或坐标轴实例组。

![](img/58a4eafa216fc6eb4342ecab236a2d16_258_0.png)

图 26-1. 一个空的网格坐标轴

一旦我们创建了坐标轴，我们就可以使用 `ax.plot` 方法来绘制一些数据。让我们从一个简单的正弦波开始，如图 26-2 所示。

```
In [3]: fig = plt.figure()
        ax = plt.axes()

        x = np.linspace(0, 10, 1000)
        ax.plot(x, np.sin(x));
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_258_1.png)

图 26-2. 一个简单的正弦波

请注意，最后一行末尾的分号是有意为之的：它抑制了绘图的文本表示输出。

或者，我们可以使用 PyLab 接口，让图形和坐标轴在后台为我们创建（关于这两种接口的讨论，请参见第四部分）；如图 26-3 所示，结果是相同的。

```
In [4]: plt.plot(x, np.sin(x));
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_259_0.png)

图 26-3. 通过面向对象接口绘制的简单正弦波

如果我们想创建一个包含多条线的单一图形（参见图 26-4），我们可以简单地多次调用绘图函数：

```
In [5]: plt.plot(x, np.sin(x))
        plt.plot(x, np.cos(x));
```

这就是在 Matplotlib 中绘制简单函数的全部内容！我们现在将深入探讨如何控制坐标轴和线条的外观。

![](img/58a4eafa216fc6eb4342ecab236a2d16_260_0.png)

图 26-4. 叠加绘制多条线

### 调整绘图：线条颜色和样式

你可能希望对绘图进行的第一个调整是控制线条的颜色和样式。`plt.plot` 函数接受额外的参数，可用于指定这些属性。要调整颜色，你可以使用 `color` 关键字，它接受一个字符串参数，表示几乎任何可以想象的颜色。颜色可以用多种方式指定；参见图 26-5 了解以下示例的输出：

```
In [6]: plt.plot(x, np.sin(x - 0), color='blue')         # specify color by name
        plt.plot(x, np.sin(x - 1), color='g')           # short color code (rgbcmyk)
        plt.plot(x, np.sin(x - 2), color='0.75')        # grayscale between 0 and 1
        plt.plot(x, np.sin(x - 3), color='#FFDD44')     # hex code (RRGGBB, 00 to FF)
        plt.plot(x, np.sin(x - 4), color=(1.0,0.2,0.3)) # RGB tuple, values 0 to 1
        plt.plot(x, np.sin(x - 5), color='chartreuse'); # HTML color names supported
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_261_0.png)

图 26-5. 控制绘图元素的颜色

如果未指定颜色，Matplotlib 将自动为多条线循环使用一组默认颜色。

类似地，可以使用 `linestyle` 关键字调整线条样式（参见图 26-6）。

```
In [7]: plt.plot(x, x + 0, linestyle='solid')
        plt.plot(x, x + 1, linestyle='dashed')
        plt.plot(x, x + 2, linestyle='dashdot')
        plt.plot(x, x + 3, linestyle='dotted');

        # For short, you can use the following codes:
        plt.plot(x, x + 4, linestyle='-')  # solid
        plt.plot(x, x + 5, linestyle='--') # dashed
        plt.plot(x, x + 6, linestyle='-.') # dashdot
        plt.plot(x, x + 7, linestyle=':'); # dotted
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_262_0.png)

图 26-6. 各种线条样式的示例

虽然对于阅读你代码的人来说可能不太清楚，但你可以通过将这些 `linestyle` 和 `color` 代码组合成 `plt.plot` 函数的单个非关键字参数来节省一些按键；图 26-7 展示了结果。

```
In [8]: plt.plot(x, x + 0, '-g')  # solid green
        plt.plot(x, x + 1, '--c')  # dashed cyan
        plt.plot(x, x + 2, '-.k')  # dashdot black,
        plt.plot(x, x + 3, ':r');  # dotted red
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_262_1.png)

图 26-7. 使用简写语法控制颜色和样式

这些单字符颜色代码反映了 RGB（红/绿/蓝）和 CMYK（青/品红/黄/黑）颜色系统中的标准缩写，这些系统通常用于数字彩色图形。

还有许多其他关键字参数可用于微调绘图的外观；有关详细信息，请使用 IPython 的帮助工具（参见第 1 章）阅读 `plt.plot` 函数的文档字符串。

### 调整绘图：坐标轴范围

Matplotlib 在为你的绘图选择默认坐标轴范围方面做得相当不错，但有时更精细的控制会更好。调整范围最基本的方法是使用 `plt.xlim` 和 `plt.ylim` 函数（参见图 26-8）。

```
In [9]: plt.plot(x, np.sin(x))

        plt.xlim(-1, 11)
        plt.ylim(-1.5, 1.5);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_263_0.png)

如果出于某种原因你希望任一坐标轴反向显示，你只需反转参数的顺序即可（参见图 26-9）。

```
In [10]: plt.plot(x, np.sin(x))

         plt.xlim(10, 0)
         plt.ylim(1.2, -1.2);
```

### 图表标注

作为本章的最后一部分，我们将简要介绍图表的标注：标题、坐标轴标签和简单的图例。标题和坐标轴标签是最简单的标注类型——有现成的方法可以快速设置它们（参见图26-12）。

```
In [13]: plt.plot(x, np.sin(x))
        plt.title("A Sine Curve")
        plt.xlabel("x")
        plt.ylabel("sin(x)");
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_266_0.png)

图26-12. 坐标轴标签和标题示例

这些标签的位置、大小和样式可以通过函数的可选参数进行调整，具体说明见文档字符串。

当单个坐标轴中显示多条线时，创建一个标注每条线类型的图表图例会很有用。同样，Matplotlib 提供了一种内置的快速创建此类图例的方法；它是通过（你猜对了）`plt.legend` 方法实现的。虽然有几种有效的使用方式，但我发现最简单的方法是使用 `plot` 函数的 `label` 关键字来指定每条线的标签（参见图26-13）。

```
In [14]: plt.plot(x, np.sin(x), '-g', label='sin(x)')
        plt.plot(x, np.cos(x), ':b', label='cos(x)')
        plt.axis('equal')

        plt.legend();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_267_0.png)

图26-13. 图表图例示例

如你所见，`plt.legend` 函数会跟踪线型和颜色，并将其与正确的标签匹配。有关指定和格式化图表图例的更多信息，请参阅 `plt.legend` 的文档字符串；此外，我们将在第29章介绍一些更高级的图例选项。

### Matplotlib 注意事项

虽然大多数 `plt` 函数可以直接转换为 `ax` 方法（`plt.plot` → `ax.plot`，`plt.legend` → `ax.legend` 等），但并非所有命令都是如此。特别是，用于设置限制、标签和标题的函数略有修改。在 MATLAB 风格函数和面向对象方法之间切换时，请进行以下更改：

- `plt.xlabel` → `ax.set_xlabel`
- `plt.ylabel` → `ax.set_ylabel`
- `plt.xlim` → `ax.set_xlim`
- `plt.ylim` → `ax.set_ylim`
- `plt.title` → `ax.set_title`

在绘图的面向对象接口中，与其单独调用这些函数，通常更方便的是使用 `ax.set` 方法一次性设置所有这些属性（参见图26-14）。

```
In [15]: ax = plt.axes()
        ax.plot(x, np.sin(x))
        ax.set(xlim=(0, 10), ylim=(-2, 2),
               xlabel='x', ylabel='sin(x)',
               title='A Simple Plot');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_268_0.png)

图26-14. 使用 `ax.set` 一次性设置多个属性的示例

## 第27章
简单散点图

另一种常用的图表类型是简单散点图，它是折线图的近亲。这里的点不是由线段连接，而是用点、圆圈或其他形状单独表示。我们将从设置绘图环境并导入我们将使用的包开始：

```
In [1]: %matplotlib inline
       import matplotlib.pyplot as plt
       plt.style.use('seaborn-whitegrid')
       import numpy as np
```

### 使用 plt.plot 绘制散点图

在上一章中，我们研究了使用 `plt.plot`/`ax.plot` 来生成折线图。事实证明，这个相同的函数也可以生成散点图（参见图27-1）。

```
In [2]: x = np.linspace(0, 10, 30)
       y = np.sin(x)

       plt.plot(x, y, 'o', color='black');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_270_0.png)

图27-1. 散点图示例

函数调用中的第三个参数是一个字符，代表用于绘图的符号类型。正如你可以指定 `-` 或 `--` 等选项来控制线型一样，标记样式也有自己的一组短字符串代码。可用符号的完整列表可以在 `plt.plot` 的文档中或 Matplotlib 的在线文档中查看。大多数可能性都相当直观，这里演示了一些更常见的（参见图27-2）。

```
In [3]: rng = np.random.default_rng(0)
    for marker in ['o', '.', ',', 'x', '+', 'v', '^', '<', '>', 's', 'd']:
        plt.plot(rng.random(2), rng.random(2), marker, color='black',
                 label="marker='{0}'".format(marker))
    plt.legend(numpoints=1, fontsize=13)
    plt.xlim(0, 1.8);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_271_0.png)

图27-2. 点数演示

为了获得更多可能性，这些字符代码可以与线型和颜色代码一起使用，以绘制点并用线连接它们（参见图27-3）。

```
In [4]: plt.plot(x, y, '-ok');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_271_1.png)

图27-3. 组合线和点标记

`plt.plot` 的附加关键字参数指定了线条和标记的广泛属性，如图27-4所示。

```
In [5]: plt.plot(x, y, '-p', color='gray',
            markersize=15, linewidth=4,
            markerfacecolor='white',
            markeredgecolor='gray',
            markeredgewidth=2)
      plt.ylim(-1.2, 1.2);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_272_0.png)

图27-4. 自定义线条和点标记

这些选项使得 `plt.plot` 成为 Matplotlib 中二维绘图的主要工具。有关可用选项的完整描述，请参阅 `plt.plot` 文档。

### 使用 plt.scatter 绘制散点图

第二种更强大的创建散点图的方法是 `plt.scatter` 函数，它的使用方式与 `plt.plot` 函数非常相似（参见图27-5）。

```
In [6]: plt.scatter(x, y, marker='o');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_273_0.png)

图27-5. 一个简单的散点图

`plt.scatter` 与 `plt.plot` 的主要区别在于，它可以用来创建散点图，其中每个点的属性（大小、面颜色、边颜色等）可以单独控制或映射到数据。

让我们通过创建一个具有多种颜色和大小点的随机散点图来展示这一点。为了更好地看到重叠的结果，我们还将使用 `alpha` 关键字来调整透明度级别（参见图27-6）。

```
In [7]: rng = np.random.default_rng(0)
        x = rng.normal(size=100)
        y = rng.normal(size=100)
        colors = rng.random(100)
        sizes = 1000 * rng.random(100)

        plt.scatter(x, y, c=colors, s=sizes, alpha=0.3)
        plt.colorbar();  # 显示颜色条
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_274_0.png)

图27-6. 改变散点图中点的大小和颜色

请注意，颜色参数会自动映射到颜色比例尺（此处由 `colorbar` 命令显示），并且大小参数以像素为单位给出。通过这种方式，点的颜色和大小可以用来在可视化中传达信息，以实现多维数据的可视化。

例如，我们可以使用 Scikit-Learn 中的鸢尾花数据集，其中每个样本是三种花之一，其花瓣和萼片的大小都经过了仔细测量（参见图27-7）。

```
In [8]: from sklearn.datasets import load_iris
    iris = load_iris()
    features = iris.data.T

    plt.scatter(features[0], features[1], alpha=0.4,
                s=100*features[3], c=iris.target, cmap='viridis')
    plt.xlabel(iris.feature_names[0])
    plt.ylabel(iris.feature_names[1]);
```

### plot 与 scatter：效率说明

除了 `plt.plot` 和 `plt.scatter` 提供的不同功能外，为什么你会选择使用其中一个而不是另一个？虽然对于少量数据来说这并不重要，但当数据集增长到超过几千个点时，`plt.plot` 可能会明显比 `plt.scatter` 更高效。原因是 `plt.scatter` 能够为每个点渲染不同的大小和/或颜色，因此渲染器必须执行额外的工作来单独构建每个点。另一方面，使用 `plt.plot` 时，每个点的标记保证是相同的，因此确定点外观的工作只需为整个数据集执行一次。对于大型数据集，这种差异可能导致性能上的巨大差异，因此，对于大型数据集，应优先选择 `plt.plot` 而非 `plt.scatter`。

图 27-7. 使用点属性编码鸢尾花数据的特征¹

我们可以看到，这个散点图使我们能够同时探索数据的四个不同维度：每个点的 (x, y) 位置对应于花萼的长度和宽度，点的大小与花瓣宽度相关，颜色则与特定的花种相关。像这样的多色、多特征散点图对于数据的探索和展示都很有用。

¹ 此图的全彩版本可在 GitHub 上找到。

### 可视化不确定性

对于任何科学测量，准确记录不确定性几乎与准确报告数值本身同样重要，甚至更为重要。例如，假设我正在使用一些天体物理观测来估算哈勃常数，即宇宙膨胀率的局部测量值。我知道当前文献建议的值约为 70 (km/s)/Mpc，而我用我的方法测量到的值是 74 (km/s)/Mpc。这两个值一致吗？根据这些信息，唯一正确的答案是：无法确定。

假设我用报告的不确定性来补充这些信息：当前文献建议的值是 70 ± 2.5 (km/s)/Mpc，而我的方法测量到的值是 74 ± 5 (km/s)/Mpc。现在这两个值一致吗？这是一个可以定量回答的问题。

在数据和结果的可视化中，有效地展示这些误差可以使图表传达更完整的信息。

### 基本误差线

可视化不确定性的一种标准方法是使用误差线。一个基本的误差线可以通过单个 Matplotlib 函数调用来创建，如图 27-8 所示。

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np

In [2]: x = np.linspace(0, 10, 50)
        dy = 0.8
        y = np.sin(x) + dy * np.random.randn(50)

        plt.errorbar(x, y, yerr=dy, fmt='.k');
```

这里的 `fmt` 是一个格式代码，用于控制线条和点的外观，其语法与 `plt.plot` 中使用的简写相同，这在前一章和本章前面已经概述过。

图 27-8. 误差线示例

除了这些基本选项外，`errorbar` 函数还有许多选项可以微调输出。使用这些额外的选项，你可以轻松自定义误差线图的美学效果。我经常发现，特别是在拥挤的图中，使误差线比点本身更浅会很有帮助（见图 27-9）。

```
In [3]: plt.errorbar(x, y, yerr=dy, fmt='o', color='black',
                     ecolor='lightgray', elinewidth=3, capsize=0);
```

图 27-9. 自定义误差线

除了这些选项，你还可以指定水平误差线、单侧误差线以及许多其他变体。有关可用选项的更多信息，请参阅 `plt.errorbar` 的文档字符串。

### 连续误差

在某些情况下，希望在连续量上显示误差线。虽然 Matplotlib 没有为此类应用提供内置的便捷例程，但结合 `plt.plot` 和 `plt.fill_between` 等基本元素相对容易获得有用的结果。

这里我们将执行一个简单的高斯过程回归，使用 Scikit-Learn API（详见第 38 章）。这是一种将非常灵活的非参数函数拟合到数据的方法，并带有连续的不确定性度量。我们在此不会深入探讨高斯过程回归的细节，而是专注于如何可视化这种连续的误差度量：

```
In [4]: from sklearn.gaussian_process import GaussianProcessRegressor

        # 定义模型并生成一些数据
        model = lambda x: x * np.sin(x)
        xdata = np.array([1, 3, 5, 6, 8])
        ydata = model(xdata)

        # 计算高斯过程拟合
        gp = GaussianProcessRegressor()
        gp.fit(xdata[:, np.newaxis], ydata)

        xfit = np.linspace(0, 10, 1000)
        yfit, dyfit = gp.predict(xfit[:, np.newaxis], return_std=True)
```

我们现在有了 `xfit`、`yfit` 和 `dyfit`，它们采样了数据的连续拟合。我们可以像上一节那样将它们传递给 `plt.errorbar` 函数，但我们并不真的想绘制 1,000 个点和 1,000 条误差线。相反，我们可以使用 `plt.fill_between` 函数并配以浅色来可视化这种连续误差（见图 27-10）。

```
In [5]: # 可视化结果
        plt.plot(xdata, ydata, 'or')
        plt.plot(xfit, yfit, '-', color='gray')
        plt.fill_between(xfit, yfit - dyfit, yfit + dyfit,
                         color='gray', alpha=0.2)
        plt.xlim(0, 10);
```

图 27-10. 用填充区域表示连续不确定性

看一下 `fill_between` 的调用签名：我们传入一个 x 值，然后是 y 的下界，再是 y 的上界，结果就是这些区域之间的面积被填充了。

生成的图形直观地展示了高斯过程回归算法的工作原理：在靠近测量数据点的区域，模型受到强烈约束，这反映在较小的模型不确定性上。在远离测量数据点的区域，模型没有受到强烈约束，模型不确定性增加。

有关 `plt.fill_between`（以及密切相关的 `plt.fill` 函数）可用选项的更多信息，请参阅函数文档字符串或 Matplotlib 文档。

最后，如果这对你来说似乎有点过于底层，请参阅第 36 章，我们讨论了 Seaborn 包，它有一个更简化的 API 来可视化这种连续误差线。

## 第 28 章

### 密度图和等高线图

有时使用等高线或颜色编码区域在二维中显示三维数据很有用。有三个 Matplotlib 函数对此任务很有帮助：`plt.contour` 用于等高线图，`plt.contourf` 用于填充等高线图，`plt.imshow` 用于显示图像。本章将介绍使用这些函数的几个示例。我们将首先设置绘图的笔记本并导入我们将使用的函数：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')
        import numpy as np
```

### 可视化三维函数

我们的第一个示例演示了使用函数 $z = f(x, y)$ 的等高线图，使用以下特定的 $f$ 选择（我们在第 8 章中见过这个例子，当时我们用它作为数组广播的动机示例）：

```
In [2]: def f(x, y):
            return np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

可以使用 `plt.contour` 函数创建等高线图。它接受三个参数：一个 $x$ 值的网格，一个 $y$ 值的网格，以及一个 $z$ 值的网格。$x$ 和 $y$ 值代表图上的位置，$z$ 值将由等高线级别表示。准备此类数据最直接的方法可能是使用 `np.meshgrid` 函数，它从一维数组构建二维网格：

```
In [3]: x = np.linspace(0, 5, 50)
        y = np.linspace(0, 5, 40)
```

X, Y = np.meshgrid(x, y)
Z = f(X, Y)

现在，让我们用一个标准的纯线条等高线图来查看这个数据（参见图28-1）。

```
In [4]: plt.contour(X, Y, Z, colors='black');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_281_0.png)

请注意，当使用单一颜色时，负值用虚线表示，正值用实线表示。或者，可以通过 `cmap` 参数指定一个颜色映射表，使线条按颜色编码。这里我们还将指定希望绘制更多线条，即在数据范围内以20个等间距间隔绘制，如图28-2所示。

```
In [5]: plt.contour(X, Y, Z, 20, cmap='RdGy');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_282_0.png)

图28-2. 使用彩色等高线可视化三维数据

我们选择了RdGy（*Red-Gray*的缩写）颜色映射表，这对于发散数据（即围绕零点有正负变化的数据）是一个不错的选择。Matplotlib提供了多种颜色映射表，你可以在IPython中通过 `plt.cm` 模块的制表符补全轻松浏览：

```
plt.cm.<TAB>
```

我们的图表看起来更好了，但线条之间的空白可能有点分散注意力。我们可以通过切换到使用 `plt.contourf` 函数的填充等高线图来改变这一点，其语法与 `plt.contour` 基本相同。

此外，我们将添加一个 `plt.colorbar` 命令，它会为图表创建一个带有标签颜色信息的额外坐标轴（参见图28-3）。

```
In [6]: plt.contourf(X, Y, Z, 20, cmap='RdGy')
        plt.colorbar();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_283_0.png)

图28-3. 使用填充等高线可视化三维数据

颜色条清楚地表明，黑色区域是“山峰”，而红色区域是“山谷”。

这个图表的一个潜在问题是它有点斑驳：颜色步进是离散的而非连续的，这并不总是我们想要的。可以通过将等高线数量设置为一个非常大的数字来解决这个问题，但这会导致图表效率相当低下：Matplotlib必须为每个层级步进渲染一个新的多边形。生成平滑表示的一个更好方法是使用 `plt.imshow` 函数，它提供了 `interpolation` 参数来生成数据的平滑二维表示（参见图28-4）。

```
In [7]: plt.imshow(Z, extent=[0, 5, 0, 5], origin='lower', cmap='RdGy',
            interpolation='gaussian', aspect='equal')
        plt.colorbar();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_284_0.png)

图28-4. 将三维数据表示为图像

然而，使用 `plt.imshow` 有几个潜在的注意事项：

- 它不接受 $x$ 和 $y$ 网格，因此你必须手动指定图像在图表上的 `extent` $[xmin, xmax, ymin, ymax]$。
- 默认情况下，它遵循标准图像数组定义，原点在左上角，而不是像大多数等高线图那样在左下角。在显示网格数据时必须更改这一点。
- 它会自动调整坐标轴的纵横比以匹配输入数据；这可以通过 `aspect` 参数来更改。

最后，有时结合等高线图和图像图会很有用。例如，这里我们将使用一个半透明的背景图像（通过 `alpha` 参数设置透明度），并使用 `plt.clabel` 函数在等高线本身上叠加带有标签的等高线（参见图28-5）。

```
In [8]: contours = plt.contour(X, Y, Z, 3, colors='black')
        plt.clabel(contours, inline=True, fontsize=8)

        plt.imshow(Z, extent=[0, 5, 0, 5], origin='lower',
                   cmap='RdGy', alpha=0.5)
        plt.colorbar();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_285_0.png)

这三种函数——`plt.contour`、`plt.contourf` 和 `plt.imshow`——的结合，为在二维图表中显示这类三维数据提供了几乎无限的可能性。有关这些函数可用选项的更多信息，请参阅它们的文档字符串。如果你对这类数据的三维可视化感兴趣，请参阅第35章。

### 直方图、分箱和密度

一个简单的直方图可以是理解数据集的一个很好的第一步。早些时候，我们看到了Matplotlib直方图函数的预览（在第9章讨论过），一旦完成标准的样板导入，它就能用一行代码创建一个基本的直方图（参见图28-6）。

```
In [1]: %matplotlib inline
    import numpy as np
    import matplotlib.pyplot as plt
    plt.style.use('seaborn-white')

    rng = np.random.default_rng(1701)
    data = rng.normal(size=1000)

In [2]: plt.hist(data);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_286_0.png)

图28-6. 一个简单的直方图

`hist` 函数有许多选项可以调整计算和显示；这里是一个更自定义直方图的示例，如图28-7所示。

```
In [3]: plt.hist(data, bins=30, density=True, alpha=0.5,
             histtype='stepfilled', color='steelblue',
             edgecolor='none');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_286_1.png)

图28-7. 一个自定义的直方图

`plt.hist` 的文档字符串中有更多关于其他可用自定义选项的信息。我发现 `histtype='stepfilled'` 结合一些透明度 `alpha` 在比较多个分布的直方图时很有帮助（参见图28-8）。

```
In [4]: x1 = rng.normal(0, 0.8, 1000)
        x2 = rng.normal(-2, 1, 1000)
        x3 = rng.normal(3, 2, 1000)

        kwargs = dict(histtype='stepfilled', alpha=0.3, density=True, bins=40)

        plt.hist(x1, **kwargs)
        plt.hist(x2, **kwargs)
        plt.hist(x3, **kwargs);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_287_0.png)

图28-8. 叠加多个直方图¹

如果你只对计算直方图（即计算给定分箱中的点数）感兴趣，而不显示它，可以使用 `np.histogram` 函数：

```
In [5]: counts, bin_edges = np.histogram(data, bins=5)
        print(counts)
Out[5]: [ 23 241 491 224  21]
```

¹ 此图的全彩版本可在GitHub上找到。

### 二维直方图和分箱

正如我们通过将数轴划分为分箱来创建一维直方图一样，我们也可以通过将点分配到二维分箱中来创建二维直方图。我们将简要介绍几种实现方法。让我们从定义一些数据开始——从多元高斯分布中抽取的x和y数组：

```
In [6]: mean = [0, 0]
        cov = [[1, 1], [1, 2]]
        x, y = rng.multivariate_normal(mean, cov, 10000).T
```

#### plt.hist2d：二维直方图

绘制二维直方图的一个直接方法是使用Matplotlib的 `plt.hist2d` 函数（参见图28-9）。

```
In [7]: plt.hist2d(x, y, bins=30)
        cb = plt.colorbar()
        cb.set_label('counts in bin')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_288_0.png)

就像 `plt.hist` 一样，`plt.hist2d` 有许多额外的选项来微调图表和分箱，这些在函数文档字符串中有很好的概述。此外，正如 `plt.hist` 在 `np.histogram` 中有对应物一样，`plt.hist2d` 在 `np.histogram2d` 中也有对应物：

```
In [8]: counts, xedges, yedges = np.histogram2d(x, y, bins=30)
        print(counts.shape)
Out[8]: (30, 30)
```

有关当维度超过两个时此直方图分箱的推广，请参阅 `np.histogramdd` 函数。

#### plt.hexbin：六边形分箱

二维直方图在坐标轴上创建了一个正方形的镶嵌。这种镶嵌的另一个自然形状是正六边形。为此，Matplotlib提供了 `plt.hexbin` 例程，它表示在六边形网格内分箱的二维数据集（参见图28-10）。

```
In [9]: plt.hexbin(x, y, gridsize=30)
        cb = plt.colorbar(label='count in bin')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_289_0.png)

`plt.hexbin` 有许多额外的选项，包括为每个点指定权重以及将每个分箱的输出更改为任何NumPy聚合函数（权重的平均值、权重的标准差等）的能力。

#### 核密度估计

另一种在多维中估计和表示密度的常用方法是核密度估计（KDE）。这将在第49章中更详细地讨论，但现在我只提到KDE可以被看作是一种将空间中的点“涂抹”开并将结果相加以获得平滑函数的方法。`scipy.stats` 包中有一个非常快速和简单的KDE实现。这是一个使用KDE的快速示例（参见图28-11）。

## 第29章
自定义绘图图例

绘图图例为可视化赋予意义，为各种绘图元素分配含义。我们之前已经了解了如何创建简单的图例；现在，我们将探讨如何在 Matplotlib 中自定义图例的位置和外观。

最简单的图例可以通过 `plt.legend` 命令创建，该命令会自动为任何带有标签的绘图元素创建图例（参见图 29-1）。

```
In [1]: import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')

In [2]: %matplotlib inline
        import numpy as np

In [3]: x = np.linspace(0, 10, 1000)
        fig, ax = plt.subplots()
        ax.plot(x, np.sin(x), '-b', label='Sine')
        ax.plot(x, np.cos(x), '--r', label='Cosine')
        ax.axis('equal')
        leg = ax.legend()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_293_0.png)

图 29-1. 默认的绘图图例

但是，我们可能希望以多种方式自定义这样的图例。例如，我们可以指定位置并开启边框（参见图 29-2）。

```
In [4]: ax.legend(loc='upper left', frameon=True)
       fig
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_293_1.png)

图 29-2. 自定义的绘图图例

我们可以使用 `ncol` 命令来指定图例中的列数，如图 29-3 所示。

```
In [5]: ax.legend(loc='lower center', ncol=2)
       fig
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_294_0.png)

图 29-3. 两列绘图图例

我们还可以使用圆角框（`fancybox`）或添加阴影、更改边框的透明度（`alpha` 值），或更改文本周围的填充（参见图 29-4）。

```
In [6]: ax.legend(frameon=True, fancybox=True, framealpha=1,
               shadow=True, borderpad=1)
       fig
```

有关可用图例选项的更多信息，请参阅 `plt.legend` 的文档字符串。

![](img/58a4eafa216fc6eb4342ecab236a2d16_295_0.png)

图 29-4. 带圆角框的绘图图例

#### 为图例选择元素

正如我们已经看到的，默认情况下，图例包含绘图中所有带标签的元素。如果这不是我们想要的，我们可以使用绘图命令返回的对象来微调哪些元素和标签出现在图例中。`plt.plot` 能够一次创建多条线，并返回一个创建的线实例列表。将其中任何一个传递给 `plt.legend`，就可以告诉它要标识哪些元素，以及我们想要指定的标签（参见图 29-5）。

```
In [7]: y = np.sin(x[:, np.newaxis] + np.pi * np.arange(0, 2, 0.5))
        lines = plt.plot(x, y)

        # lines 是一个 plt.Line2D 实例的列表
        plt.legend(lines[:2], ['first', 'second'], frameon=True);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_296_0.png)

图 29-5. 图例元素的自定义¹

在实践中，我通常发现使用第一种方法更清晰，即为希望在图例中显示的绘图元素应用标签（参见图 29-6）。

```
In [8]: plt.plot(x, y[:, 0], label='first')
        plt.plot(x, y[:, 1], label='second')
        plt.plot(x, y[:, 2:])
        plt.legend(frameon=True);
```

请注意，图例会忽略所有未设置 `label` 属性的元素。

![](img/58a4eafa216fc6eb4342ecab236a2d16_297_0.png)

图 29-6. 自定义图例元素的另一种方法²

#### 表示点大小的图例

有时，图例的默认设置不足以满足给定的可视化需求。例如，也许你正在使用点的大小来标记数据的某些特征，并希望创建一个反映这一点的图例。下面是一个例子，我们将使用点的大小来表示加利福尼亚州城市的人口。我们希望有一个图例来指定点大小的比例，我们将通过绘制一些没有条目的带标签数据来实现这一点（参见图 29-7）。

```
In [9]: # 取消注释以下载数据
# url = ('https://raw.githubusercontent.com/jakevdp/
#        PythonDataScienceHandbook/master/notebooks/data/
#        california_cities.csv')
# !cd data && curl -O {url}
```

```
In [10]: import pandas as pd
         cities = pd.read_csv('data/california_cities.csv')

         # 提取我们感兴趣的数据
         lat, lon = cities['latd'], cities['longd']
         population, area = cities['population_total'], cities['area_total_km2']

         # 绘制散点图，使用大小和颜色但不使用标签
         plt.scatter(lon, lat, label=None,
                     c=np.log10(population), cmap='viridis',
                     s=area, linewidth=0, alpha=0.5)
```

```
plt.axis('equal')
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.colorbar(label='log$_{10}$(population)')
plt.clim(3, 7)

# 这里我们创建一个图例：
# 我们将绘制具有所需大小和标签的空列表
for area in [100, 300, 500]:
    plt.scatter([], [], c='k', alpha=0.3, s=area,
                label=str(area) + ' km$^2$')
plt.legend(scatterpoints=1, frameon=False, labelspacing=1,
           title='City Area')

plt.title('California Cities: Area and Population');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_298_0.png)

图 29-7. 加利福尼亚州城市的位置、地理面积和人口

图例总是引用绘图上的某个对象，因此如果我们想显示一个特定的形状，就需要绘制它。在这种情况下，我们想要的对象（灰色圆圈）不在绘图上，所以我们通过绘制空列表来模拟它们。回想一下，图例只列出指定了标签的绘图元素。

通过绘制空列表，我们创建了被图例拾取的带标签的绘图对象，现在我们的图例告诉了我们一些有用的信息。这种策略对于创建更复杂的可视化非常有用。

#### 多个图例

有时在设计图表时，你希望在同一坐标轴上添加多个图例。不幸的是，Matplotlib 并没有让这变得容易：通过标准的图例接口，只能为整个绘图创建一个图例。如果你尝试使用 `plt.legend` 或 `ax.legend` 创建第二个图例，它只会覆盖第一个。我们可以通过从头开始创建一个新的图例艺术家（Artist 是 Matplotlib 用于视觉属性的基类）来解决这个问题，然后使用更底层的 `ax.add_artist` 方法将第二个艺术家手动添加到绘图中（参见图 29-8）。

```
In [11]: fig, ax = plt.subplots()

        lines = []
        styles = ['-', '--', '-.', ':']
        x = np.linspace(0, 10, 1000)

        for i in range(4):
            lines += ax.plot(x, np.sin(x - i * np.pi / 2),
                             styles[i], color='black')
        ax.axis('equal')

        # 指定第一个图例的线条和标签
        ax.legend(lines[:2], ['line A', 'line B'], loc='upper right')

        # 创建第二个图例并手动添加艺术家
        from matplotlib.legend import Legend
        leg = Legend(ax, lines[2:], ['line C', 'line D'], loc='lower right')
        ax.add_artist(leg);
```

这是对构成任何 Matplotlib 绘图的底层艺术家对象的一瞥。如果你检查 `ax.legend` 的源代码（回想一下，你可以在 Jupyter notebook 中使用 `ax.legend??` 来做到这一点），你会看到该函数只是由一些逻辑组成，用于创建一个合适的 Legend 艺术家，然后将其保存在 `legend_` 属性中，并在绘制绘图时添加到图形中。

---

In [10]: from scipy.stats import gaussian_kde

# 拟合一个大小为 [Ndim, Nsamples] 的数组
data = np.vstack([x, y])
kde = gaussian_kde(data)

# 在规则网格上评估
xgrid = np.linspace(-3.5, 3.5, 40)
ygrid = np.linspace(-6, 6, 40)
Xgrid, Ygrid = np.meshgrid(xgrid, ygrid)
Z = kde.evaluate(np.vstack([Xgrid.ravel(), Ygrid.ravel()]))

# 将结果绘制为图像
plt.imshow(Z.reshape(Xgrid.shape),
           origin='lower', aspect='auto',
           extent=[-3.5, 3.5, -6, 6])
cb = plt.colorbar()
cb.set_label("density")
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_290_0.png)

图 28-11. 分布的核密度表示

KDE 有一个平滑长度，它有效地在细节和平滑度之间滑动旋钮（这是无处不在的偏差-方差权衡的一个例子）。关于选择合适平滑长度的文献非常丰富；`gaussian_kde` 使用一种经验法则来尝试为输入数据找到一个近乎最优的平滑长度。

SciPy 生态系统中还有其他 KDE 实现，各有优缺点；例如，可以参考 `sklearn.neighbors.KernelDensity` 和 `statsmodels.nonparametric.KDEMultivariate`。

对于基于 KDE 的可视化，使用 Matplotlib 往往过于冗长。第 36 章讨论的 Seaborn 库为创建基于 KDE 的可视化提供了更紧凑的 API。

## 第30章
自定义色条

图例用于标识离散点的离散标签。对于基于点、线或区域颜色的连续标签，带标签的色条是一个非常有用的工具。在 Matplotlib 中，色条被绘制为一个独立的坐标轴，可以为图中颜色的含义提供图例。由于本书是黑白印刷，本章附有一个[在线补充材料](https://example.com)，您可以在其中查看全彩图表。我们将首先设置绘图笔记本并导入我们将使用的函数：

```
In [1]: import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')

In [2]: %matplotlib inline
        import numpy as np
```

正如我们已经多次看到的，最简单的色条可以通过 `plt.colorbar` 函数创建（参见图 30-1）。

```
In [3]: x = np.linspace(0, 10, 1000)
        I = np.sin(x) * np.cos(x[:, np.newaxis])

        plt.imshow(I)
        plt.colorbar();
```

全彩图表可在 [GitHub 上的补充材料](https://github.com) 中查看。

现在我们将讨论一些自定义这些色条并在各种情况下有效使用它们的想法。

### 自定义色条

颜色映射表可以通过创建可视化的绘图函数的 `cmap` 参数来指定（参见图 30-2）。

```
In [4]: plt.imshow(I, cmap='Blues');
```

可用颜色映射表的名称位于 `plt.cm` 命名空间中；使用 IPython 的制表符补全功能将为您提供内置可能性的完整列表：

```
plt.cm.<TAB>
```

但*能够*选择颜色映射表只是第一步：更重要的是如何在可能性中*做出决定*！事实证明，这个选择比您最初预期的要微妙得多。

### 选择颜色映射表

对可视化中颜色选择的全面讨论超出了本书的范围，但有关于此主题和其他主题的有趣阅读，请参阅 Nicholas Rougier、Michael Droettboom 和 Philip Bourne 的文章 "Ten Simple Rules for Better Figures"。Matplotlib 的在线文档也有关于颜色映射表选择的有趣讨论。

广义上，您应该了解三种不同类别的颜色映射表：

- *顺序颜色映射表*
    这些由一个连续的颜色序列组成（例如，binary 或 viridis）。

- *发散颜色映射表*
    这些通常包含两种不同的颜色，显示相对于均值的正负偏差（例如，RdBu 或 PuOr）。

- *定性颜色映射表*
    这些混合了没有特定顺序的颜色（例如，rainbow 或 jet）。

`jet` 颜色映射表在 Matplotlib 2.0 版本之前是默认值，是定性颜色映射表的一个例子。它作为默认值的状态相当不幸，因为定性映射表通常不是表示定量数据的好选择。问题之一是定性映射表通常不会随着比例的增加而显示任何均匀的亮度变化。

我们可以通过将 `jet` 色条转换为黑白来观察这一点（参见图 30-3）。

```
In [5]: from matplotlib.colors import LinearSegmentedColormap

def grayscale_cmap(cmap):
    """Return a grayscale version of the given colormap"""
    cmap = plt.cm.get_cmap(cmap)
    colors = cmap(np.arange(cmap.N))
    
    # Convert RGBA to perceived grayscale luminance
    # cf. http://alienryderflex.com/hsp.html
    RGB_weight = [0.299, 0.587, 0.114]
    luminance = np.sqrt(np.dot(colors[:, :3] ** 2, RGB_weight))
    colors[:, :3] = luminance[:, np.newaxis]

    return LinearSegmentedColormap.from_list(
        cmap.name + "_gray", colors, cmap.N)

def view_colormap(cmap):
    """Plot a colormap with its grayscale equivalent"""
    cmap = plt.cm.get_cmap(cmap)
    colors = cmap(np.arange(cmap.N))

    cmap = grayscale_cmap(cmap)
    grayscale = cmap(np.arange(cmap.N))

    fig, ax = plt.subplots(2, figsize=(6, 2),
                           subplot_kw=dict(xticks=[], yticks=[]))
    ax[0].imshow([colors], extent=[0, 10, 0, 1])
    ax[1].imshow([grayscale], extent=[0, 10, 0, 1])
```

```
In [6]: view_colormap('jet')
```

注意灰度图像中的亮条纹。即使在全彩中，这种不均匀的亮度也意味着眼睛会被吸引到颜色范围的某些部分，这可能会强调数据集中不重要的部分。最好使用像 viridis（从 Matplotlib 2.0 开始是默认值）这样的颜色映射表，它专门构建为在整个范围内具有均匀的亮度变化；因此，它不仅与我们的颜色感知配合良好，而且在灰度打印中也能很好地转换（参见图 30-4）。

```
In [7]: view_colormap('viridis')
```

对于其他情况，例如显示相对于某个均值的正负偏差，双色色条如 RdBu（红-蓝）很有帮助。然而，正如您在图 30-5 中看到的，重要的是要注意，转换为灰度时，正/负信息将会丢失！

```
In [8]: view_colormap('RdBu')
```

我们将在继续讨论时看到使用其中一些颜色映射表的示例。

Matplotlib 中有大量可用的颜色映射表；要查看列表，您可以使用 IPython 探索 `plt.cm` 子模块。对于 Python 中更原则性的颜色方法，您可以参考 Seaborn 库中的工具和文档（参见第 36 章）。

### 颜色限制和扩展

Matplotlib 允许对色条进行大量自定义。色条本身只是 `plt.Axes` 的一个实例，因此我们到目前为止看到的所有坐标轴和刻度格式化技巧都适用。色条具有一些有趣的灵活性：例如，我们可以通过设置 `extend` 属性来缩小颜色限制，并在顶部和底部用三角形箭头指示超出范围的值。例如，如果显示受噪声影响的图像，这可能会派上用场（参见图 30-6）。

```
In [9]: # make noise in 1% of the image pixels
      speckles = (np.random.random(I.shape) < 0.01)
      I[speckles] = np.random.normal(0, 3, np.count_nonzero(speckles))

      plt.figure(figsize=(10, 3.5))

      plt.subplot(1, 2, 1)
      plt.imshow(I, cmap='RdBu')
      plt.colorbar()

      plt.subplot(1, 2, 2)
      plt.imshow(I, cmap='RdBu')
      plt.colorbar(extend='both')
      plt.clim(-1, 1)
```

请注意，在左侧面板中，默认的颜色限制会响应噪声像素，噪声的范围完全淹没了我们感兴趣的模式。在右侧面板中，我们手动设置颜色限制并添加扩展以指示高于或低于这些限制的值。结果是对我们的数据进行了更有用的可视化。

### 离散色条

颜色映射表默认是连续的，但有时您希望表示离散值。最简单的方法是使用 `plt.cm.get_cmap` 函数，并传递合适的颜色映射表名称以及所需的分箱数量（参见图 30-7）。

```
In [10]: plt.imshow(I, cmap=plt.cm.get_cmap('Blues', 6))
         plt.colorbar(extend='both')
         plt.clim(-1, 1);
```

颜色映射表的离散版本可以像任何其他颜色映射表一样使用。

### 示例：手写数字

作为可以应用于此的一个示例，让我们看看来自 Scikit-Learn 中包含的 digits 数据集的一些手写数字的有趣可视化；它包含近 2,000 个 8 × 8 的缩略图，显示各种手写数字。

现在，让我们首先下载 digits 数据集，并使用 `plt.imshow` 可视化几个示例图像（参见图 30-8）。

```
In [11]: # load images of the digits 0 through 5 and visualize several of them
    from sklearn.datasets import load_digits
    digits = load_digits(n_class=6)

    fig, ax = plt.subplots(8, 8, figsize=(6, 6))
    for i, axi in enumerate(ax.flat):
        axi.imshow(digits.images[i], cmap='binary')
        axi.set(xticks=[], yticks=[])
```

## 第31章
多个子图

有时，将数据的不同视图并排比较会很有帮助。为此，Matplotlib 引入了 *子图* 的概念：一组较小的坐标轴，它们可以共存于单个图形中。这些子图可以是嵌入式图形、网格状图表，或其他更复杂的布局。在本章中，我们将探索在 Matplotlib 中创建子图的四种方法。首先，我们导入将要使用的包：

```python
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-white')
        import numpy as np
```

#### plt.axes：手动创建子图

创建坐标轴最基本的方法是使用 `plt.axes` 函数。正如我们之前所见，默认情况下，它会创建一个填充整个图形的标准坐标轴对象。`plt.axes` 还接受一个可选参数，该参数是图形坐标系中的四个数字列表（`[left, bottom, width, height]`），范围从图形左下角的 0 到右上角的 1。

例如，我们可以通过将 *x* 和 *y* 位置设置为 0.65（即从图形宽度和高度的 65% 处开始），并将 *x* 和 *y* 范围设置为 0.2（即坐标轴的大小为图形宽度和高度的 20%），在另一个坐标轴的右上角创建一个嵌入式坐标轴。图 31-1 展示了结果：

```python
In [2]: ax1 = plt.axes()  # 标准坐标轴
        ax2 = plt.axes([0.65, 0.65, 0.2, 0.2])
```

图 31-1. 嵌入式坐标轴示例

在面向对象的接口中，与此命令等效的是 `fig.add_axes`。让我们用它来创建两个垂直堆叠的坐标轴，如图 31-2 所示。

```python
In [3]: fig = plt.figure()
        ax1 = fig.add_axes([0.1, 0.5, 0.8, 0.4],
                           xticklabels=[], ylim=(-1.2, 1.2))
        ax2 = fig.add_axes([0.1, 0.1, 0.8, 0.4],
                           ylim=(-1.2, 1.2))

        x = np.linspace(0, 10)
        ax1.plot(np.sin(x))
        ax2.plot(np.cos(x));
```

我们现在有两个坐标轴（上方的没有刻度标签），它们恰好相接：上面板的底部（位于位置 0.5）与下面板的顶部（位于位置 0.1 + 0.4）对齐。

图 31-2. 垂直堆叠的坐标轴示例

#### plt.subplot：简单的子图网格

对齐的列或行子图是一种常见需求，Matplotlib 提供了几个便捷的例程来简化创建过程。其中最基础的是 `plt.subplot`，它在网格中创建一个子图。如你所见，该命令接受三个整数参数——行数、列数以及在此方案中要创建的绘图的索引，索引从左上角到右下角运行（见图 31-3）。

```python
In [4]: for i in range(1, 7):
            plt.subplot(2, 3, i)
            plt.text(0.5, 0.5, str((2, 3, i)),
                     fontsize=18, ha='center')
```

图 31-3. plt.subplot 示例

命令 `plt.subplots_adjust` 可用于调整这些绘图之间的间距。以下代码使用了等效的面向对象命令 `fig.add_subplot`；图 31-4 展示了结果：

```python
In [5]: fig = plt.figure()
        fig.subplots_adjust(hspace=0.4, wspace=0.4)
        for i in range(1, 7):
            ax = fig.add_subplot(2, 3, i)
            ax.text(0.5, 0.5, str((2, 3, i)),
                    fontsize=18, ha='center')
```

这里我们使用了 `plt.subplots_adjust` 的 `hspace` 和 `wspace` 参数，它们以子图大小为单位（在本例中，间距为子图宽度和高度的 40%）指定沿图形高度和宽度的间距。

图 31-4. 调整了边距的 plt.subplot

#### plt.subplots：一次性创建整个网格

当创建大型子图网格时，刚才描述的方法很快会变得繁琐，特别是如果你想隐藏内部绘图的 x 轴和 y 轴标签。为此，`plt.subplots` 是更易用的工具（注意 `subplots` 末尾的 `s`）。该函数不是创建单个子图，而是在一行代码中创建完整的子图网格，并将它们作为 NumPy 数组返回。参数是行数和列数，以及可选的关键字 `sharex` 和 `sharey`，它们允许你指定不同坐标轴之间的关系。

让我们创建一个 2 × 3 的子图网格，其中同一行的所有坐标轴共享其 y 轴刻度，同一列的所有坐标轴共享其 x 轴刻度（见图 31-5）。

```python
In [6]: fig, ax = plt.subplots(2, 3, sharex='col', sharey='row')
```

图 31-5. plt.subplots 中共享的 x 轴和 y 轴

通过指定 `sharex` 和 `sharey`，我们自动移除了网格内部的标签，使绘图更整洁。生成的坐标轴实例网格在 NumPy 数组中返回，允许使用标准的数组索引表示法方便地指定所需的坐标轴（见图 31-6）。

```python
In [7]: # 坐标轴位于二维数组中，通过 [row, col] 索引
        for i in range(2):
            for j in range(3):
                ax[i, j].text(0.5, 0.5, str((i, j)),
                              fontsize=18, ha='center')
        fig
```

与 `plt.subplot` 相比，`plt.subplots` 更符合 Python 传统的从零开始的索引方式，而 `plt.subplot` 使用的是 MATLAB 风格的从一开始的索引。

图 31-6. 在子图网格中识别绘图

#### plt.GridSpec：更复杂的布局

要超越规则网格，创建跨越多行多列的子图，`plt.GridSpec` 是最佳工具。`plt.GridSpec` 本身不创建绘图；它是一个便捷的接口，可被 `plt.subplot` 命令识别。例如，一个具有指定宽度和高度间距的两行三列网格的 GridSpec 如下所示：

```python
In [8]: grid = plt.GridSpec(2, 3, wspace=0.4, hspace=0.3)
```

由此，我们可以使用熟悉的 Python 切片语法来指定子图的位置和范围（见图 31-7）。

```python
In [9]: plt.subplot(grid[0, 0])
        plt.subplot(grid[0, 1:])
        plt.subplot(grid[1, :2])
        plt.subplot(grid[1, 2]);
```

## 第32章

#### 文本与注释

创建一个优秀的可视化作品，需要引导读者，让图表讲述一个故事。在某些情况下，这个故事可以完全通过视觉方式呈现，无需添加文字；但在另一些情况下，小的文字提示和标签是必要的。你可能会用到的最基本的注释类型可能是坐标轴标签和标题，但选项远不止于此。让我们来看一些数据，以及我们如何可视化和注释它，以传达有趣的信息。我们将从设置绘图环境并导入所需函数开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        import matplotlib as mpl
        plt.style.use('seaborn-whitegrid')
        import numpy as np
        import pandas as pd
```

#### 示例：节假日对美国出生率的影响

让我们回顾一下之前处理过的一些数据，即第180页的“示例：出生率数据”，当时我们生成了一张日历年内平均出生人数的图表。我们将从那里使用的相同的数据清洗过程开始，并绘制结果（见图32-1）。

```
In [2]: # shell command to download the data:
        # !cd data && curl -O \
        #   https://raw.githubusercontent.com/jakevdp/data-CDCbirths/master/
        #   births.csv
```

```
In [3]: from datetime import datetime

        births = pd.read_csv('data/births.csv')

        quartiles = np.percentile(births['births'], [25, 50, 75])
```

```
mu, sig = quartiles[1], 0.74 * (quartiles[2] - quartiles[0])
births = births.query('(births > @mu - 5 * @sig) &
                      (births < @mu + 5 * @sig)')

births['day'] = births['day'].astype(int)

births.index = pd.to_datetime(10000 * births.year +
                              100 * births.month +
                              births.day, format='%Y%m%d')
births_by_date = births.pivot_table('births',
                                    [births.index.month, births.index.day])
births_by_date.index = [datetime(2012, month, day)
                        for (month, day) in births_by_date.index]
```

```
In [4]: fig, ax = plt.subplots(figsize=(12, 4))
       births_by_date.plot(ax=ax);
```

图32-1. 按日期统计的平均每日出生人数¹

当我们像这样可视化数据时，通常需要注释图表的某些特征以吸引读者的注意。这可以通过 `plt.text`/`ax.text` 函数手动完成，这些函数会在特定的 x/y 值处放置文本（见图32-2）。

```
In [5]: fig, ax = plt.subplots(figsize=(12, 4))
       births_by_date.plot(ax=ax)

       # Add labels to the plot
       style = dict(size=10, color='gray')

       ax.text('2012-1-1', 3950, "New Year's Day", **style)
       ax.text('2012-7-4', 4250, "Independence Day", ha='center', **style)
       ax.text('2012-9-4', 4850, "Labor Day", ha='center', **style)
       ax.text('2012-10-31', 4600, "Halloween", ha='right', **style)
       ax.text('2012-11-25', 4450, "Thanksgiving", ha='center', **style)
       ax.text('2012-12-25', 3850, "Christmas ", ha='right', **style)
```

```
# Label the axes
ax.set(title='USA births by day of year (1969-1988)',
       ylabel='average daily births')

# Format the x-axis with centered month labels
ax.xaxis.set_major_locator(mpl.dates.MonthLocator())
ax.xaxis.set_minor_locator(mpl.dates.MonthLocator(bymonthday=15))
ax.xaxis.set_major_formatter(plt.NullFormatter())
ax.xaxis.set_minor_formatter(mpl.dates.DateFormatter('%h'));
```

`ax.text` 方法接受一个 *x* 位置、一个 *y* 位置、一个字符串，然后是可选的关键字参数，用于指定文本的颜色、大小、样式、对齐方式和其他属性。这里我们使用了 `ha='right'` 和 `ha='center'`，其中 `ha` 是 *horizontal alignment*（水平对齐）的缩写。有关可用选项的更多信息，请参阅 `plt.text` 和 `mpl.text.Text` 的文档字符串。

#### 变换与文本位置

在前面的示例中，我们将文本注释锚定到数据位置。有时，将文本锚定到坐标轴或图形上的固定位置（独立于数据）会更可取。在 Matplotlib 中，这是通过修改 *变换* 来实现的。

Matplotlib 使用几种不同的坐标系：一个位于 (*x*, *y*) = (1, 1) 的数据点对应于坐标轴或图形上的某个位置，而该位置又对应于屏幕上的特定像素。从数学上讲，在这些坐标系之间进行转换相对简单，Matplotlib 内部使用了一套完善的工具来执行这些转换（这些工具可以在 `matplotlib.transforms` 子模块中探索）。

普通用户很少需要担心转换的细节，但在考虑文本在图形上的放置时，了解这些知识会很有帮助。在这种情况下，有三种预定义的转换可能有用：

- `ax.transData`：与数据坐标关联的转换
- `ax.transAxes`：与坐标轴关联的转换（以坐标轴尺寸为单位）
- `fig.transFigure`：与图形关联的转换（以图形尺寸为单位）

让我们看一个使用这些转换在不同位置绘制文本的示例（见图32-3）。

```
In [6]: fig, ax = plt.subplots(facecolor='lightgray')
        ax.axis([0, 10, 0, 10])

        # transform=ax.transData is the default, but we'll specify it anyway
        ax.text(1, 5, ". Data: (1, 5)", transform=ax.transData)
        ax.text(0.5, 0.1, ". Axes: (0.5, 0.1)", transform=ax.transAxes)
        ax.text(0.2, 0.2, ". Figure: (0.2, 0.2)", transform=fig.transFigure);
```

图32-3. 比较 Matplotlib 的坐标系

Matplotlib 的默认文本对齐方式使得每个字符串开头的 "." 大致标记指定的坐标位置。

`transData` 坐标给出了与 x 轴和 y 轴标签相关的常用数据坐标。`transAxes` 坐标给出了从坐标轴（白色框）左下角开始的位置，以坐标轴总尺寸的分数表示。`transFigure` 坐标类似，但指定的是从图形（灰色框）左下角开始的位置，以图形总尺寸的分数表示。

现在请注意，如果我们更改坐标轴的范围，只有 `transData` 坐标会受到影响，而其他坐标保持不变（见图32-4）。

```
In [7]: ax.set_xlim(0, 2)
        ax.set_ylim(-6, 6)
        fig
```

图32-4. 比较 Matplotlib 的坐标系

通过交互式更改坐标轴范围可以更清楚地看到这种行为：如果你在笔记本中执行此代码，可以通过将 `%matplotlib inline` 更改为 `%matplotlib notebook` 并使用每个绘图的菜单与绘图进行交互来实现。

#### 箭头与注释

除了刻度线和文本，另一个有用的注释标记是简单的箭头。

虽然有一个 `plt.arrow` 函数可用，但我不建议使用它：它创建的箭头是 SVG 对象，会受到图表不同宽高比的影响，使得正确设置它们变得棘手。相反，我建议使用 `plt.annotate` 函数，它创建一些文本和一个箭头，并允许非常灵活地指定箭头。

以下是使用 `annotate` 及其几个选项的演示（见图32-5）。

---

¹ 此图的完整尺寸版本可在 GitHub 上找到。

In [8]: fig, ax = plt.subplots()

x = np.linspace(0, 20, 1000)
ax.plot(x, np.cos(x))
ax.axis('equal')

ax.annotate('局部最大值', xy=(6.28, 1), xytext=(10, 4),
            arrowprops=dict(facecolor='black', shrink=0.05))

ax.annotate('局部最小值', xy=(5 * np.pi, -1), xytext=(2, -6),
            arrowprops=dict(arrowstyle="->",
                            connectionstyle="angle3,angleA=0,angleB=-90"));

![](img/58a4eafa216fc6eb4342ecab236a2d16_324_0.png)

图 32-5. 标注示例

箭头样式通过 `arrowprops` 字典控制，该字典有众多可用选项。这些选项在 Matplotlib 的在线文档中有详细说明，因此与其在此重复，不如展示一些示例更有用。让我们使用之前的出生率图（见图 32-6）来演示几种可能的选项。

In [9]: fig, ax = plt.subplots(figsize=(12, 4))
        births_by_date.plot(ax=ax)

        # 为图表添加标签
        ax.annotate("元旦", xy=('2012-1-1', 4100),  xycoords='data',
                    xytext=(50, -30), textcoords='offset points',
                    arrowprops=dict(arrowstyle="->",
                                    connectionstyle="arc3,rad=-0.2"))

ax.annotate("独立日", xy=('2012-7-4', 4250),  xycoords='data',
            bbox=dict(boxstyle="round", fc="none", ec="gray"),
            xytext=(10, -40), textcoords='offset points', ha='center',
            arrowprops=dict(arrowstyle="->"))

ax.annotate('劳动节周末', xy=('2012-9-4', 4850), xycoords='data',
            ha='center', xytext=(0, -20), textcoords='offset points')
ax.annotate('', xy=('2012-9-1', 4850), xytext=('2012-9-7', 4850),
            xycoords='data', textcoords='data',
            arrowprops={'arrowstyle': '|-|,widthA=0.2,widthB=0.2', })

ax.annotate('万圣节', xy=('2012-10-31', 4600),  xycoords='data',
            xytext=(-80, -40), textcoords='offset points',
            arrowprops=dict(arrowstyle="fancy",
                            fc="0.6", ec="none",
                            connectionstyle="angle3,angleA=0,angleB=-90"))

ax.annotate('感恩节', xy=('2012-11-25', 4500),  xycoords='data',
            xytext=(-120, -60), textcoords='offset points',
            bbox=dict(boxstyle="round4,pad=.5", fc="0.9"),
            arrowprops=dict(
                arrowstyle="->",
                connectionstyle="angle,angleA=0,angleB=80,rad=20"))

ax.annotate('圣诞节', xy=('2012-12-25', 3850),  xycoords='data',
            xytext=(-30, 0), textcoords='offset points',
            size=13, ha='right', va="center",
            bbox=dict(boxstyle="round", alpha=0.1),
            arrowprops=dict(arrowstyle="wedge,tail_width=0.5", alpha=0.1));

# 标记坐标轴
ax.set(title='美国按年份统计的每日出生人数 (1969-1988)',
       ylabel='平均每日出生人数')

# 使用居中的月份标签格式化 x 轴
ax.xaxis.set_major_locator(mpl.dates.MonthLocator())
ax.xaxis.set_minor_locator(mpl.dates.MonthLocator(bymonthday=15))
ax.xaxis.set_major_formatter(plt.NullFormatter())
ax.xaxis.set_minor_formatter(mpl.dates.DateFormatter('%h'));

ax.set_ylim(3600, 5400);

丰富的选项使得 `annotate` 功能强大且灵活：你可以创建几乎任何你想要的箭头样式。不幸的是，这也意味着这类功能通常需要手动调整，这个过程在制作出版级质量的图形时可能非常耗时！最后，我要指出，前面混合使用的样式绝非展示数据的最佳实践，而只是作为一些可用选项的演示。

更多关于可用箭头和标注样式的讨论和示例可以在 Matplotlib 的 [标注教程](https://matplotlib.org/stable/tutorials/text/annotations.html) 中找到。

![](img/58a4eafa216fc6eb4342ecab236a2d16_326_0.png)

图 32-6. 按日期标注的平均出生率³

³ 此图的完整尺寸版本可在 [GitHub](https://github.com) 上找到。

## 第 33 章
自定义刻度

Matplotlib 的默认刻度定位器和格式化器旨在满足许多常见情况下的基本需求，但绝非适用于每种图表的最优方案。本章将提供几个示例，说明如何为你感兴趣的特定图表类型调整刻度位置和格式。

然而，在进入示例之前，让我们再稍微讨论一下 Matplotlib 图表的对象层次结构。Matplotlib 的目标是让一个 Python 对象代表图表上出现的所有内容：例如，回想一下 Figure 是包含所有绘图元素的边界框。每个 Matplotlib 对象也可以作为子对象的容器：例如，每个 Figure 可以包含一个或多个 Axes 对象，而每个 Axes 对象又包含代表绘图内容的其他对象。

刻度也不例外。每个坐标轴都有 `xaxis` 和 `yaxis` 属性，这些属性又包含构成坐标轴的线条、刻度和标签的所有属性。

#### 主刻度和次刻度

在每个坐标轴内，都有*主*刻度和*次*刻度的概念。顾名思义，主刻度通常更大或更明显，而次刻度通常更小。默认情况下，Matplotlib 很少使用次刻度，但你可以在对数图中看到它们（见图 33-1）。

In [1]: import matplotlib.pyplot as plt
        plt.style.use('classic')
        import numpy as np

        %matplotlib inline

In [2]: ax = plt.axes(xscale='log', yscale='log')
       ax.set(xlim=(1, 1E3), ylim=(1, 1E3))
       ax.grid(True);

![](img/58a4eafa216fc6eb4342ecab236a2d16_328_0.png)

在此图表中，每个主刻度显示一个大的刻度线、标签和网格线，而每个次刻度显示一个较小的刻度线，没有标签或网格线。

这些刻度属性——即位置和标签——可以通过设置每个轴的格式化器和定位器对象来自定义。让我们检查一下刚才所示图表的 x 轴的这些对象：

In [3]: print(ax.xaxis.get_major_locator())
       print(ax.xaxis.get_minor_locator())
Out[3]: <matplotlib.ticker.LogLocator object at 0x1129b9370>
        <matplotlib.ticker.LogLocator object at 0x1129aaf70>

In [4]: print(ax.xaxis.get_major_formatter())
       print(ax.xaxis.get_minor_formatter())
Out[4]: <matplotlib.ticker.LogFormatterSciNotation object at 0x1129aaa00>
        <matplotlib.ticker.LogFormatterSciNotation object at 0x1129aac10>

我们看到主刻度和次刻度标签的位置都由 `LogLocator` 指定（这对于对数图来说是合理的）。然而，次刻度的标签由 `NullFormatter` 格式化：这意味着不会显示任何标签。

我们现在将看几个为各种图表设置这些定位器和格式化器的示例。

#### 隐藏刻度或标签

也许最常见的刻度/标签格式化操作是隐藏刻度或标签。这可以使用 `plt.NullLocator` 和 `plt.NullFormatter` 来完成，如下所示（见图 33-2）。

In [5]: ax = plt.axes()
        rng = np.random.default_rng(1701)
        ax.plot(rng.random(50))
        ax.grid()

        ax.yaxis.set_major_locator(plt.NullLocator())
        ax.xaxis.set_major_formatter(plt.NullFormatter())

![](img/58a4eafa216fc6eb4342ecab236a2d16_329_0.png)

图 33-2. 隐藏了刻度标签（x 轴）和刻度线（y 轴）的图表

我们从 x 轴移除了标签（但保留了刻度线/网格线），从 y 轴移除了刻度线（因此也移除了标签和网格线）。完全没有刻度在许多情况下都很有用——例如，当你想显示一个图像网格时。例如，考虑图 33-3，它包含不同人脸的图像，这是监督机器学习问题中经常使用的示例（例如，参见第 43 章）：

In [6]: fig, ax = plt.subplots(5, 5, figsize=(5, 5))
        fig.subplots_adjust(hspace=0, wspace=0)

        # 从 Scikit-Learn 获取一些人脸数据
        from sklearn.datasets import fetch_olivetti_faces
        faces = fetch_olivetti_faces().images

### 减少或增加刻度数量

默认设置的一个常见问题是，较小的子图可能会出现标签拥挤的情况。我们可以在所示的绘图网格中看到这一点（参见图 33-4）。

```python
In [7]: fig, ax = plt.subplots(4, 4, sharex=True, sharey=True)
```

特别是对于 x 轴刻度，数字几乎重叠，使其难以辨认。一种调整方法是使用 `plt.MaxNLocator`，它允许我们指定将显示的最大刻度数量。给定这个最大数量，Matplotlib 将使用内部逻辑来选择特定的刻度位置（参见图 33-5）。

```python
In [8]: # For every axis, set the x and y major locator
    for axi in ax.flat:
        axi.xaxis.set_major_locator(plt.MaxNLocator(3))
        axi.yaxis.set_major_locator(plt.MaxNLocator(3))
    fig
```

这使得情况更加清晰。如果你想要对等间距刻度的位置进行更多控制，你也可以使用 `plt.MultipleLocator`，我们将在下一节中讨论。

### 花式刻度格式

Matplotlib 的默认刻度格式可能不尽如人意：它作为广泛的默认设置效果良好，但有时你希望做一些不同的事情。考虑这个正弦和余弦曲线的图（参见图 33-6）。

```python
In [9]: # Plot a sine and cosine curve
        fig, ax = plt.subplots()
        x = np.linspace(0, 3 * np.pi, 1000)
        ax.plot(x, np.sin(x), lw=3, label='Sine')
        ax.plot(x, np.cos(x), lw=3, label='Cosine')

        # Set up grid, legend, and limits
        ax.grid(True)
        ax.legend(frameon=False)
        ax.axis('equal')
        ax.set_xlim(0, 3 * np.pi);
```

这里有几个我们可能想要做的更改。首先，对于这些数据，将刻度和网格线以 π 的倍数间隔排列更为自然。我们可以通过设置 `MultipleLocator` 来实现这一点，它将刻度定位在我们提供的数字的倍数处。为了更好地表示，我们将添加以 π/2 和 π/4 为倍数的主刻度和次刻度（参见图 33-7）。

```python
In [10]: ax.xaxis.set_major_locator(plt.MultipleLocator(np.pi / 2))
        ax.xaxis.set_minor_locator(plt.MultipleLocator(np.pi / 4))
        fig
```

但现在这些刻度标签看起来有点傻：我们可以看到它们是 π 的倍数，但十进制表示并不能立即传达这一点。为了解决这个问题，我们可以更改刻度格式化器。没有内置的格式化器可以满足我们的需求，因此我们将使用 `plt.FuncFormatter`，它接受一个用户定义的函数，可以对刻度输出进行精细控制（参见图 33-8）。

```python
In [11]: def format_func(value, tick_number):
            # find number of multiples of pi/2
            N = int(np.round(2 * value / np.pi))
            if N == 0:
                return "0"
            elif N == 1:
                return r"$\pi/2$"
            elif N == 2:
                return r"$\pi$"
            elif N % 2 > 0:
                return rf"${N}\pi/2$"
            else:
                return rf"${N // 2}\pi$"

ax.xaxis.set_major_formatter(plt.FuncFormatter(format_func))
fig
```

这好多了！请注意，我们利用了 Matplotlib 的 LaTeX 支持，通过将字符串括在美元符号中来指定。这对于显示数学符号和公式非常方便：在这种情况下，“$\pi$”被渲染为希腊字符 π。

### 格式化器和定位器总结

我们已经看到了一些可用的格式化器和定位器；我将通过列出所有内置的定位器选项（表 33-1）和格式化器选项（表 33-2）来结束本章。有关这些的更多信息，请参阅文档字符串或 Matplotlib 文档。以下每一项都在 `plt` 命名空间中可用。

表 33-1. Matplotlib 定位器选项

| 定位器类 | 描述 |
|---|---|
| NullLocator | 无刻度 |
| FixedLocator | 刻度位置固定 |
| IndexLocator | 索引图的定位器（例如，x = range(len(y))） |
| LinearLocator | 从最小值到最大值均匀间隔的刻度 |
| LogLocator | 从最小值到最大值对数间隔的刻度 |
| MultipleLocator | 刻度和范围是基数的倍数 |
| MaxNLocator | 在合适的位置找到最多指定数量的刻度 |
| AutoLocator | （默认）具有简单默认值的 MaxNLocator |
| AutoMinorLocator | 次刻度的定位器 |

表 33-2. Matplotlib 格式化器选项

| 格式化器类 | 描述 |
|---|---|
| NullFormatter | 刻度上没有标签 |
| IndexFormatter | 从标签列表设置字符串 |
| FixedFormatter | 手动设置标签的字符串 |
| FuncFormatter | 用户定义的函数设置标签 |
| FormatStrFormatter | 对每个值使用格式字符串 |
| ScalarFormatter | 标量值的默认格式化器 |
| LogFormatter | 对数轴的默认格式化器 |

我们将在本书的剩余部分看到更多这些示例。

## 第 34 章

### 自定义 Matplotlib：配置和样式表

虽然前面章节涵盖的许多主题涉及逐一调整绘图元素的样式，但 Matplotlib 也提供了一次性调整图表整体样式的机制。在本章中，我们将介绍 Matplotlib 的一些运行时配置（rc）选项，并查看 *样式表* 功能，其中包含一些不错的默认配置集。

### 手动自定义绘图

在本书的这一部分中，你已经看到了如何调整单个绘图设置，以获得比默认设置看起来更好一点的效果。也可以为每个单独的绘图进行这些自定义。例如，这是一个相当单调的默认直方图，如图 34-1 所示。

```python
In [1]: import matplotlib.pyplot as plt
        plt.style.use('classic')
        import numpy as np

        %matplotlib inline

In [2]: x = np.random.randn(1000)
        plt.hist(x);
```

我们可以手动调整它，使其成为一个视觉上更令人愉悦的图表，如图 34-2 所示。

```python
# use a gray background
fig = plt.figure(facecolor='white')
ax = plt.axes(facecolor='#E6E6E6')
ax.set_axisbelow(True)

# draw solid white gridlines
plt.grid(color='w', linestyle='solid')

# hide axis spines
for spine in ax.spines.values():
    spine.set_visible(False)

# hide top and right ticks
ax.xaxis.tick_bottom()
ax.yaxis.tick_left()

# lighten ticks and labels
ax.tick_params(colors='gray', direction='out')
for tick in ax.get_xticklabels():
    tick.set_color('gray')
for tick in ax.get_yticklabels():
    tick.set_color('gray')

# control face and edge color of histogram
ax.hist(x, edgecolor='#E6E6E6', color='#EE6666');
```

这看起来更好，你可能认出这种外观是受 R 语言的 ggplot 可视化包的启发。但这花费了大量的精力！我们绝对不想每次创建绘图时都进行所有这些调整。幸运的是，有一种方法可以一次性调整这些默认值，使其适用于所有绘图。

### 更改默认值：rcParams

每次加载 Matplotlib 时，它都会定义一个运行时配置，其中包含你创建的每个绘图元素的默认样式。可以使用 `plt.rc` 便捷例程随时调整此配置。让我们看看如何修改 rc 参数，使我们的默认绘图看起来类似于我们之前所做的。

我们可以使用 `plt.rc` 函数来更改其中一些设置：

```python
In [4]: from matplotlib import cycler
        colors = cycler('color',
                        ['#EE6666', '#3388BB', '#9988DD',
                         '#EECC55', '#88BB44', '#FFBBBB'])
        plt.rc('figure', facecolor='white')
        plt.rc('axes', facecolor='#E6E6E6', edgecolor='none',
               axisbelow=True, grid=True, prop_cycle=colors)
        plt.rc('grid', color='w', linestyle='solid')
        plt.rc('xtick', direction='out', color='gray')
        plt.rc('ytick', direction='out', color='gray')
        plt.rc('patch', edgecolor='#E6E6E6')
        plt.rc('lines', linewidth=2)
```

定义好这些设置后，我们现在可以创建一个图表，并查看我们的设置如何生效（参见图34-3）。

```
In [5]: plt.hist(x);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_340_0.png)

图34-3. 使用rc设置自定义的直方图

让我们看看使用这些rc参数的简单折线图是什么样子（参见图34-4）。

```
In [6]: for i in range(4):
        plt.plot(np.random.rand(10))
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_340_1.png)

图34-4. 使用自定义样式的折线图

对于在屏幕上查看而非打印的图表，我发现这比默认样式在审美上更令人愉悦。如果你不同意我的审美观，好消息是你可以调整rc参数以适应你自己的品味！可选地，这些设置可以保存在`.matplotlibrc`文件中，你可以在[Matplotlib文档](https://matplotlib.org/stable/tutorials/introductory/customizing.html)中了解相关信息。

### 样式表

调整整体图表样式的更新机制是通过Matplotlib的样式模块，它包含许多默认样式表，以及创建和打包你自己样式的能力。这些样式表的格式与前面提到的`.matplotlibrc`文件类似，但必须以`.mplstyle`扩展名命名。

即使你不打算创建自己的样式，你也可能在内置样式表中找到你想要的。`plt.style.available`包含可用样式的列表——为简洁起见，这里我只列出前五个：

```
In [7]: plt.style.available[:5]
Out[7]: ['Solarize_Light2', '_classic_test_patch', 'bmh', 'classic',
        'dark_background']
```

切换到样式表的标准方法是调用`style.use`：

```
plt.style.use('stylename')
```

但请记住，这将改变Python会话剩余部分的样式！或者，你可以使用样式上下文管理器，它会临时设置样式：

```
with plt.style.context('stylename'):
    make_a_plot()
```

为了演示这些样式，让我们创建一个函数，它将生成两种基本类型的图表：

```
In [8]: def hist_and_lines():
            np.random.seed(0)
            fig, ax = plt.subplots(1, 2, figsize=(11, 4))
            ax[0].hist(np.random.randn(1000))
            for i in range(3):
                ax[1].plot(np.random.rand(10))
            ax[1].legend(['a', 'b', 'c'], loc='lower left')
```

我们将使用这个函数来探索使用各种内置样式时这些图表的样子。

![](img/58a4eafa216fc6eb4342ecab236a2d16_341_0.png)

全彩图片可在[GitHub上的补充材料](https://github.com/jakevdp/PythonDataScienceHandbook)中找到。

### 默认样式

Matplotlib的默认样式在2.0版本发布时进行了更新；让我们首先看看这个（参见图34-5）。

```
In [9]: with plt.style.context('default'):
            hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_342_0.png)

图34-5. Matplotlib的默认样式

### FiveThirtyEight样式

fivethirtyeight样式模仿了流行的FiveThirtyEight网站上的图形。如图34-6所示，其特点是粗体颜色、粗线条和透明坐标轴：

```
In [10]: with plt.style.context('fivethirtyeight'):
             hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_342_1.png)

图34-6. fivethirtyeight样式

### ggplot样式

R语言中的ggplot包是数据科学家中流行的可视化工具。Matplotlib的ggplot样式模仿了该包的默认样式（参见图34-7）。

```
In [11]: with plt.style.context('ggplot'):
            hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_343_0.png)

### Bayesian Methods for Hackers样式

有一本很棒的在线短书，名为*Probabilistic Programming and Bayesian Methods for Hackers*，作者是Cameron Davidson-Pilon，其中包含使用Matplotlib创建的图表，并使用了一套很好的rc参数在整个书中创建了一致且视觉上吸引人的样式。这种样式在bmh样式表中得以重现（参见图34-8）。

```
In [12]: with plt.style.context('bmh'):
            hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_343_1.png)

### 深色背景样式

对于在演示文稿中使用的图表，通常使用深色背景而非浅色背景会很有用。dark_background样式提供了这种效果（参见图34-9）。

```
In [13]: with plt.style.context('dark_background'):
            hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_344_0.png)

### 灰度样式

你可能会发现自己正在为不接受彩色图片的印刷出版物准备图表。为此，灰度样式（参见图34-10）会很有用。

```
In [14]: with plt.style.context('grayscale'):
            hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_344_1.png)

### Seaborn样式

Matplotlib还有几个受Seaborn库启发的样式表（在第36章中将更详细地讨论）。我发现这些设置非常好，并倾向于在我自己的数据探索中将它们用作默认值（参见图34-11）。

```
In [15]: with plt.style.context('seaborn-whitegrid'):
            hist_and_lines()
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_345_0.png)

花些时间探索内置选项，找到一个吸引你的！在本书中，我通常会在创建图表时使用一种或多种这些样式约定。

## 第35章
Matplotlib中的三维绘图

Matplotlib最初设计时只考虑了二维绘图。在1.0版本发布前后，一些三维绘图工具被构建在Matplotlib的二维显示之上，其结果是一套方便（尽管有些有限）的三维数据可视化工具。通过导入mplot3d工具包（包含在Matplotlib主安装中）可以启用三维绘图：

```
In [1]: from mpl_toolkits import mplot3d
```

导入此子模块后，可以通过将关键字projection='3d'传递给任何常规的坐标轴创建例程来创建三维坐标轴，如下所示（参见图35-1）。

```
In [2]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
```

```
In [3]: fig = plt.figure()
        ax = plt.axes(projection='3d')
```

启用此三维坐标轴后，我们现在可以绘制各种三维图表类型。三维绘图是那些从在notebook中交互式查看图表而非静态查看中受益匪浅的功能之一；回想一下，要使用交互式图表，你可以在运行此代码时使用`%matplotlib notebook`而不是`%matplotlib inline`。

![](img/58a4eafa216fc6eb4342ecab236a2d16_347_0.png)

图35-1. 一个空的三维坐标轴

### 三维点和线

最基本的三维图表是由(x, y, z)三元组集合创建的线或散点图集合。与前面讨论的更常见的二维图表类似，可以使用`ax.plot3D`和`ax.scatter3D`函数创建它们。这些函数的调用签名与其二维对应函数几乎相同，因此你可以参考第26章和第27章以获取有关控制输出的更多信息。这里我们将绘制一个三角螺旋线，以及在线附近随机绘制的一些点（参见图35-2）。

```
In [4]: ax = plt.axes(projection='3d')

# 三维线的数据
zline = np.linspace(0, 15, 1000)
xline = np.sin(zline)
yline = np.cos(zline)
ax.plot3D(xline, yline, zline, 'gray')

# 三维散点数据
zdata = 15 * np.random.random(100)
xdata = np.sin(zdata) + 0.1 * np.random.randn(100)
ydata = np.cos(zdata) + 0.1 * np.random.randn(100)
ax.scatter3D(xdata, ydata, zdata, c=zdata, cmap='Greens');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_348_0.png)

图35-2. 三维空间中的点和线

请注意，散点的透明度经过调整，以在页面上营造深度感。虽然三维效果有时在静态图像中难以看清，但交互式视图可以让你对点的布局产生一些很好的直觉。

### 三维等高线图

类似于我们在第28章中探索的等高线图，mplot3d包含使用相同输入创建三维地形图的工具。与`ax.contour`类似，`ax.contour3D`要求所有输入数据都采用二维规则网格的形式，其中z数据在每个点处求值。这里我们将展示一个三维正弦函数的三维等高线图（参见图35-3）。

```
In [5]: def f(x, y):
            return np.sin(np.sqrt(x ** 2 + y ** 2))

        x = np.linspace(-6, 6, 30)
        y = np.linspace(-6, 6, 30)

        X, Y = np.meshgrid(x, y)
        Z = f(X, Y)

In [6]: fig = plt.figure()
        ax = plt.axes(projection='3d')
        ax.contour3D(X, Y, Z, 40, cmap='binary')
        ax.set_xlabel('x')
        ax.set_ylabel('y')
        ax.set_zlabel('z');
```

### 三维等高线图

有时默认的观察角度并非最佳，此时我们可以使用 `view_init` 方法来设置仰角和方位角。在下面的例子中（如图35-4所示），我们将使用60度的仰角（即高于x-y平面60度）和35度的方位角（即绕z轴逆时针旋转35度）：

```
In [7]: ax.view_init(60, 35)
        fig
```

同样请注意，使用Matplotlib的交互式后端时，可以通过点击和拖动来交互式地完成这种旋转。

### 线框图和曲面图

另外两种适用于网格数据的三维图是线框图和曲面图。它们将一组数值网格投影到指定的三维表面上，使得生成的三维形态非常易于可视化。以下是使用线框图的示例（见图35-5）。

```
In [8]: fig = plt.figure()
        ax = plt.axes(projection='3d')
        ax.plot_wireframe(X, Y, Z)
        ax.set_title('wireframe');
```

曲面图类似于线框图，但线框的每个面都是一个填充的多边形。为填充的多边形添加颜色映射有助于感知被可视化表面的拓扑结构，如图35-6所示。

```
In [9]: ax = plt.axes(projection='3d')
        ax.plot_surface(X, Y, Z, rstride=1, cstride=1,
                        cmap='viridis', edgecolor='none')
        ax.set_title('surface');
```

虽然曲面图的数值网格需要是二维的，但它不必是直线网格。下面是一个创建部分极坐标网格的例子，当与surface3D图一起使用时，可以让我们窥见所可视化函数的一个切片（见图35-7）。

```
In [10]: r = np.linspace(0, 6, 20)
        theta = np.linspace(-0.9 * np.pi, 0.8 * np.pi, 40)
        r, theta = np.meshgrid(r, theta)

        X = r * np.sin(theta)
        Y = r * np.cos(theta)
        Z = f(X, Y)

        ax = plt.axes(projection='3d')
        ax.plot_surface(X, Y, Z, rstride=1, cstride=1,
                        cmap='viridis', edgecolor='none');
```

### 曲面三角剖分

对于某些应用，前述程序所需的均匀采样网格过于受限。在这些情况下，基于三角剖分的图会派上用场。如果我们不是从笛卡尔或极坐标网格中均匀采样，而是有一组随机采样点呢？

```
In [11]: theta = 2 * np.pi * np.random.random(1000)
        r = 6 * np.random.random(1000)
        x = np.ravel(r * np.sin(theta))
        y = np.ravel(r * np.cos(theta))
        z = f(x, y)
```

我们可以创建这些点的散点图，以了解我们正在采样的表面，如图35-8所示。

```
In [12]: ax = plt.axes(projection='3d')
        ax.scatter(x, y, z, c=z, cmap='viridis', linewidth=0.5);
```

这个点云效果不尽如人意。在这种情况下，`ax.plot_trisurf` 函数将帮助我们，它通过首先找到相邻点之间形成的一组三角形来创建曲面（请记住，这里的x、y和z是一维数组）；图35-9展示了结果：

```
In [13]: ax = plt.axes(projection='3d')
        ax.plot_trisurf(x, y, z,
                        cmap='viridis', edgecolor='none');
```

结果当然不如使用网格绘制时那么整洁，但这种三角剖分的灵活性允许创建一些非常有趣的三维图。例如，实际上可以使用这种方法绘制三维莫比乌斯带，我们接下来将看到。

### 示例：可视化莫比乌斯带

莫比乌斯带类似于将一条纸带粘成一个环并扭转半圈，从而形成一个只有一个面的物体！这里我们将使用Matplotlib的三维工具来可视化这样一个物体。创建莫比乌斯带的关键在于思考其参数化：它是一个二维条带，因此我们需要两个内在维度。我们称它们为 $\theta$（在环上从0到 $2\pi$ 变化）和 $w$（在条带宽度上从-1到1变化）：

```
In [14]: theta = np.linspace(0, 2 * np.pi, 30)
        w = np.linspace(-0.25, 0.25, 8)
        w, theta = np.meshgrid(w, theta)
```

现在，根据这个参数化，我们必须确定嵌入条带的 $(x, y, z)$ 位置。

思考一下，我们可能会意识到这里发生了两种旋转：一种是环绕其中心的位置旋转（我们称之为 $\theta$），另一种是条带绕其轴的扭转（我们称之为 $\varphi$）。对于莫比乌斯带，我们必须让条带在绕环一周的过程中扭转半圈，即 $\Delta\varphi = \Delta\theta/2$：

```
In [15]: phi = 0.5 * theta
```

现在我们利用三角函数知识来推导三维嵌入。我们将定义 $r$（每个点到中心的距离），并用它来找到嵌入的 $(x, y, z)$ 坐标：

```
In [16]: # x-y平面内的半径
        r = 1 + w * np.cos(phi)

        x = np.ravel(r * np.cos(theta))
        y = np.ravel(r * np.sin(theta))
        z = np.ravel(w * np.sin(phi))
```

最后，为了绘制该对象，我们必须确保三角剖分是正确的。最好的方法是在底层参数化中定义三角剖分，然后让Matplotlib将此三角剖分投影到莫比乌斯带的三维空间中。这可以按如下方式完成（见图35-10）。

```
In [17]: # 在底层参数化中进行三角剖分
        from matplotlib.tri import Triangulation
        tri = Triangulation(np.ravel(w), np.ravel(theta))

        ax = plt.axes(projection='3d')
        ax.plot_trisurf(x, y, z, triangles=tri.triangles,
                        cmap='Greys', linewidths=0.2);

        ax.set_xlim(-1, 1); ax.set_ylim(-1, 1); ax.set_zlim(-1, 1)
        ax.axis('off');
```

结合所有这些技术，可以在Matplotlib中创建和显示各种各样的三维对象和图案。

## 第36章

### 使用Seaborn进行可视化

Matplotlib几十年来一直是Python科学可视化的核心，但即使是狂热的用户也会承认它常常不尽如人意。关于Matplotlib的常见抱怨包括：

- 一个常见的早期抱怨（现已过时）：在2.0版本之前，Matplotlib的颜色和样式默认设置有时很差，看起来过时。
- Matplotlib的API相对底层。进行复杂的统计可视化是可能的，但通常需要*大量*样板代码。
- Matplotlib比Pandas早出现十多年，因此并非为与Pandas DataFrame对象一起使用而设计。为了可视化DataFrame中的数据，你必须提取每个Series，并且通常需要将它们连接成正确的格式。如果有一个绘图库能够智能地在绘图中使用DataFrame标签，那会更好。

这些问题的答案是 **Seaborn**。Seaborn在Matplotlib之上提供了一个API，为绘图样式和颜色默认值提供了合理的选择，为常见的统计图类型定义了简单的高级函数，并与Pandas提供的功能集成。

公平地说，Matplotlib团队已经适应了不断变化的环境：它添加了第34章讨论的 `plt.style` 工具，并且Matplotlib开始更无缝地处理Pandas数据。但出于刚才讨论的所有原因，Seaborn仍然是一个有用的附加组件。

按照惯例，Seaborn 通常被导入为 `sns`：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        import seaborn as sns
        import numpy as np
        import pandas as pd

        sns.set()  # seaborn's method to set its chart style
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_358_0.png)

全彩图片可在 [GitHub 上的补充材料](https://github.com) 中获取。

### 探索 Seaborn 图表

Seaborn 的核心思想是提供高级命令来创建多种图表类型，这些图表对于统计数据分析非常有用，甚至可以用于一些统计模型拟合。

让我们看看 Seaborn 中可用的一些数据集和图表类型。请注意，以下所有操作*都可以*使用原始的 Matplotlib 命令完成（事实上，这正是 Seaborn 底层所做的），但 Seaborn API 要方便得多。

### 直方图、KDE 和密度图

在统计可视化中，你通常只想绘制直方图和变量的联合分布。我们已经看到，在 Matplotlib 中这相对简单（参见图 36-1）。

```
In [2]: data = np.random.multivariate_normal([0, 0], [[5, 2], [2, 2]], size=2000)
        data = pd.DataFrame(data, columns=['x', 'y'])

        for col in 'xy':
            plt.hist(data[col], density=True, alpha=0.5)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_359_0.png)

图 36-1. 用于可视化分布的直方图

除了提供直方图作为可视化输出外，我们还可以使用核密度估计（在第 28 章介绍）来获得分布的平滑估计，Seaborn 通过 `sns.kdeplot` 实现这一点（参见图 36-2）。

```
In [3]: sns.kdeplot(data=data, shade=True);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_359_1.png)

图 36-2. 用于可视化分布的核密度估计

如果我们将 `x` 和 `y` 列传递给 `kdeplot`，我们将得到联合密度的二维可视化（参见图 36-3）。

```
In [4]: sns.kdeplot(data=data, x='x', y='y');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_360_0.png)

我们可以使用 `sns.jointplot` 同时查看联合分布和边缘分布，我们将在本章后面进一步探讨。

### 成对图

当你将联合图推广到更高维度的数据集时，就会得到成对图。当你想绘制所有值对之间的关系时，这对于探索多维数据之间的相关性非常有用。

我们将使用著名的鸢尾花数据集来演示这一点，该数据集列出了三种鸢尾花的花瓣和花萼的测量值：

```
In [5]: iris = sns.load_dataset("iris")
       iris.head()
Out[5]:    sepal_length  sepal_width  petal_length  petal_width species
0            5.1          3.5           1.4          0.2  setosa
1            4.9          3.0           1.4          0.2  setosa
2            4.7          3.2           1.3          0.2  setosa
3            4.6          3.1           1.5          0.2  setosa
4            5.0          3.6           1.4          0.2  setosa
```

可视化样本之间的多维关系就像调用 `sns.pairplot` 一样简单（参见图 36-4）。

```
In [6]: sns.pairplot(iris, hue='species', height=2.5);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_361_0.png)

### 分面直方图

有时查看数据的最佳方式是通过子集的直方图，如图 36-5 所示。Seaborn 的 `FacetGrid` 使这变得简单。我们将查看一些数据，这些数据显示了餐厅员工根据各种指标数据获得的小费金额：¹

> 1 本节使用的餐厅员工数据将员工分为两种性别：女性和男性。生物性别不是二元的，但以下讨论和可视化受限于此数据。

```
In [7]: tips = sns.load_dataset('tips')
      tips.head()
Out[7]:    total_bill   tip     sex smoker  day    time  size
0         16.99  1.01  Female     No  Sun  Dinner     2
1         10.34  1.66    Male     No  Sun  Dinner     3
2         21.01  3.50    Male     No  Sun  Dinner     3
3         23.68  3.31    Male     No  Sun  Dinner     2
4         24.59  3.61  Female     No  Sun  Dinner     4
```

```
In [8]: tips['tip_pct'] = 100 * tips['tip'] / tips['total_bill']

      grid = sns.FacetGrid(tips, row="sex", col="time", margin_titles=True)
      grid.map(plt.hist, "tip_pct", bins=np.linspace(0, 40, 15));
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_362_0.png)

分面图让我们对数据集有了一些快速的洞察：例如，我们看到它包含的晚餐时段男性服务员的数据远多于其他类别，典型的小费金额似乎在 10% 到 20% 之间，两端有一些异常值。

### 分类图

分类图对于这种可视化也很有用。它们允许你查看由任何其他参数定义的区间内的参数分布，如图 36-6 所示。

```
In [9]: with sns.axes_style(style='ticks'):
            g = sns.catplot(x="day", y="total_bill", hue="sex",
                           data=tips, kind="box")
            g.set_axis_labels("Day", "Total Bill");
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_363_0.png)

### 联合分布

类似于我们之前看到的成对图，我们可以使用 `sns.jointplot` 来显示不同数据集之间的联合分布，以及相关的边缘分布（参见图 36-7）。

```
In [10]: with sns.axes_style('white'):
            sns.jointplot(x="total_bill", y="tip", data=tips, kind='hex')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_364_0.png)

联合图甚至可以进行一些自动的核密度估计和回归，如图 36-8 所示。

```
In [11]: sns.jointplot(x="total_bill", y="tip", data=tips, kind='reg');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_365_0.png)

图 36-8. 带有回归拟合的联合分布图

### 条形图

时间序列可以使用 `sns.factorplot` 绘制。在下面的例子中，我们将使用我们在第 20 章首次看到的行星数据集；结果参见图 36-9。

```
In [12]: planets = sns.load_dataset('planets')
        planets.head()
Out[12]:
          method  number  orbital_period   mass  distance  year
0  Radial Velocity       1         269.300   7.10     77.40  2006
1  Radial Velocity       1         874.774   2.21     56.95  2008
2  Radial Velocity       1         763.000   2.60     19.84  2011
3  Radial Velocity       1         326.030  19.40    110.62  2007
4  Radial Velocity       1         516.220  10.50    119.47  2009
```

```
In [13]: with sns.axes_style('white'):
            g = sns.catplot(x="year", data=planets, aspect=2,
                            kind="count", color='steelblue')
            g.set_xticklabels(step=5)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_366_0.png)

图 36-9. 作为因子图特例的直方图

我们可以通过查看每颗行星的*发现方法*来了解更多（参见图 36-10）。

```
In [14]: with sns.axes_style('white'):
             g = sns.catplot(x="year", data=planets, aspect=4.0, kind='count',
                             hue='method', order=range(2001, 2015))
             g.set_ylabels('Number of Planets Discovered')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_366_1.png)

图 36-10. 按年份和类型划分的已发现行星数量

有关使用 Seaborn 绘图的更多信息，请参阅 [Seaborn 文档](https://seaborn.pydata.org/)，特别是[示例图库](https://seaborn.pydata.org/examples/index.html)。

### 示例：探索马拉松完赛时间

在这里，我们将看看如何使用 Seaborn 来帮助可视化和理解马拉松的完赛结果。² 我从网络上的来源抓取了数据，进行了汇总并移除了任何识别信息，然后将其放在 GitHub 上，可以下载。³

我们将从下载数据并将其加载到 Pandas 中开始：

```
In [15]: # url = ('https://raw.githubusercontent.com/jakevdp/'
        #       'marathon-data/master/marathon-data.csv')
        # !cd data && curl -O {url}

In [16]: data = pd.read_csv('data/marathon-data.csv')
        data.head()
Out[16]:
   age gender    split    final
0   33      M  01:05:38  02:08:51
1   32      M  01:06:26  02:09:28
2   31      M  01:06:49  02:10:42
3   38      M  01:06:16  02:13:45
4   31      M  01:06:32  02:13:59
```

请注意，Pandas 将时间列加载为 Python 字符串（类型为 object）；我们可以通过查看 DataFrame 的 `dtypes` 属性来确认这一点：

```
In [17]: data.dtypes
Out[17]:
age         int64
gender     object
split      object
final      object
dtype: object
```

让我们通过提供一个时间转换器来修复这个问题：

```
In [18]: import datetime

        def convert_time(s):
            h, m, s = map(int, s.split(':'))
            return datetime.timedelta(hours=h, minutes=m, seconds=s)

        data = pd.read_csv('data/marathon-data.csv',
                           converters={'split':convert_time, 'final':convert_time})
        data.head()
Out[18]:
   age gender    split    final
0   33      M  0 days 01:05:38  0 days 02:08:51
1   32      M  0 days 01:06:26  0 days 02:09:28
```

² 本节使用的马拉松数据将跑步者分为两种性别：男性和女性。虽然性别是一个谱系，但以下讨论和可视化使用这种二元分类，因为它们依赖于数据。

³ 如果你有兴趣使用 Python 进行网络抓取，我推荐 Ryan Mitchell 的 *Web Scraping with Python*，同样来自 O'Reilly。

### 进一步资源

一本书的单一部分永远无法涵盖 Matplotlib 中所有可用的功能和图表类型。与其他我们见过的软件包一样，在探索 Matplotlib 的 API 时，大量使用 IPython 的制表符补全和帮助功能（参见第 1 章）会非常有帮助。此外，Matplotlib 的在线文档可以作为一个有用的参考。特别要提到的是 Matplotlib 画廊，它展示了数百种不同图表类型的缩略图，每张缩略图都链接到一个包含用于生成该图表的 Python 代码片段的页面。这使你能够直观地查看和学习各种不同的绘图风格和可视化技术。

关于 Matplotlib 的书籍级讲解，我推荐 *Interactive Applications Using Matplotlib*（Packt 出版），由 Matplotlib 核心开发者 Ben Root 撰写。

### 其他 Python 可视化库

尽管 Matplotlib 是最著名的 Python 可视化库，但还有其他一些更现代的工具也值得探索。我将在此简要提及其中几个：

- **Bokeh** 是一个 JavaScript 可视化库，具有 Python 前端，能够创建高度交互式的可视化效果，可以处理非常大和/或流式数据集。
- **Plotly** 是 Plotly 公司同名的开源产品，其理念与 Bokeh 类似。它正在积极开发中，并提供广泛的交互式图表类型。
- **HoloViews** 是一个更具声明性、统一的 API，用于在多种后端（包括 Bokeh 和 Matplotlib）生成图表。
- **Vega** 和 **Vega-Lite** 是声明式图形表示，是多年研究如何思考数据可视化和交互的成果。其参考渲染实现是 JavaScript，而 **Altair 包** 提供了生成这些图表的 Python API。

Python 世界的可视化领域在不断演变，我预计到本书出版时，这个列表可能已经过时。此外，由于 Python 在如此多的领域中使用，你会发现许多为更特定用例构建的其他可视化工具。要跟踪所有这些工具可能很困难，但了解这些多样化可视化工具的一个好资源是 **PyViz**，这是一个开放的、社区驱动的网站，包含许多不同可视化工具的教程和示例。

## 第五部分
机器学习

这最后一部分是对机器学习这一非常广泛主题的介绍，主要通过 Python 的 Scikit-Learn 包。你可以将机器学习视为一类算法，允许程序检测数据集中的特定模式，从而“学习”数据并从中推断。这并非旨在成为机器学习领域的全面介绍；这是一个庞大的主题，需要比我们这里采用的更技术性的方法。它也不是 Scikit-Learn 包使用的全面手册（对此，你可以参考第 550 页“进一步的机器学习资源”中列出的资源）。相反，这里的目标是：

- 介绍机器学习的基本词汇和概念
- 介绍 Scikit-Learn API 并展示一些使用示例
- 深入探讨几种更重要的经典机器学习方法的细节，并培养对其工作原理以及何时何地适用的直觉

这些材料大部分来自我在 PyCon、SciPy、PyData 和其他会议上多次举办的 Scikit-Learn 教程和研讨会。以下页面的清晰度很可能归功于多年来许多研讨会参与者和共同讲师对这些材料给予的宝贵反馈！

## 第 37 章
### 什么是机器学习？

在我们深入了解几种机器学习方法的细节之前，让我们先看看什么是机器学习，以及什么不是。机器学习通常被归类为人工智能的一个子领域，但我发现这种分类可能会产生误导。机器学习的研究确实源于这个背景下的研究，但在机器学习方法的数据科学应用中，将机器学习视为一种*构建数据模型*的手段会更有帮助。

在这种背景下，当我们给这些模型*可调参数*，使其能够适应观测数据时，“学习”就进入了这个过程；通过这种方式，程序可以被认为是在从数据中“学习”。一旦这些模型拟合了先前看到的数据，它们就可以用于预测和理解新观测数据的各个方面。我将把关于这种数学的、基于模型的“学习”在多大程度上类似于人脑表现出的“学习”这一更哲学性的讨论留给读者。

理解机器学习中的问题设置对于有效使用这些工具至关重要，因此我们将从对我们将在此讨论的方法类型的一些广泛分类开始。

![](img/58a4eafa216fc6eb4342ecab236a2d16_380_0.png)

本章中的所有图形都是基于实际的机器学习计算生成的；其背后的代码可以在[在线附录](http://example.com)中找到。

#### 机器学习的分类

机器学习可以分为两种主要类型：监督学习和无监督学习。

监督学习涉及以某种方式建模数据的测量特征与与数据相关的某些标签之间的关系；一旦确定了这个模型，就可以将其应用于新的、未知的数据。这有时进一步细分为分类任务和回归任务：在分类中，标签是离散的类别，而在回归中，标签是连续的量。你将在下一节中看到这两种监督学习的示例。

无监督学习涉及在不参考任何标签的情况下建模数据集的特征。这些模型包括聚类和降维等任务。聚类算法识别不同的数据组，而降维算法则寻找数据的更简洁表示。你同样将在下一节中看到这两种无监督学习的示例。

此外，还有所谓的半监督学习方法，它们介于监督学习和无监督学习之间。当只有不完整的标签可用时，半监督学习方法通常很有用。

#### 机器学习应用的定性示例

为了使这些想法更具体，让我们看几个非常简单的机器学习任务示例。这些示例旨在为我们将在本书这一部分中探讨的机器学习任务类型提供一个直观的、非定量的概述。在后面的章节中，我们将更深入地探讨特定的模型及其使用方法。要预览这些更技术性的方面，你可以在在线附录中找到生成这些图形的 Python 源代码。

#### 分类：预测离散标签

我们将首先看一个简单的分类任务，其中我们被给定一组带标签的点，并希望使用这些点来对一些未标记的点进行分类。

想象一下，我们有图 37-1 所示的数据。这些数据是二维的：也就是说，每个点有两个特征，由点在平面上的 (x,y) 位置表示。此外，每个点有两个类别标签之一，这里用点的颜色表示。根据这些特征和标签，我们希望创建一个模型，让我们能够决定一个新点应该被标记为“蓝色”还是“红色”。

![](img/58a4eafa216fc6eb4342ecab236a2d16_382_0.png)

图 37-1. 一个简单的分类数据集

对于这样的分类任务，有许多可能的模型，但我们将从一个非常简单的模型开始。我们将假设这两个组可以通过在它们之间画一条穿过平面的直线来分离，使得直线两侧的点都属于同一组。这里的*模型*是“一条直线分隔了类别”这一陈述的量化版本，而*模型参数*是描述该直线在我们数据中的位置和方向的特定数字。这些模型参数的最优值是从数据中学习的（这就是机器学习中的“学习”），这通常被称为*训练模型*。

图 37-2 显示了该数据训练后模型的可视化表示。

![](img/58a4eafa216fc6eb4342ecab236a2d16_383_0.png)

图 37-2. 一个简单的分类模型

现在这个模型已经训练好了，它可以被推广到新的、未标记的数据。换句话说，我们可以取一组新数据，画出这条线，并根据这个模型为新点分配标签（见图 37-3）。这个阶段通常称为预测。

![](img/58a4eafa216fc6eb4342ecab236a2d16_383_1.png)

图 37-3. 将分类模型应用于新数据

这是机器学习中分类任务的基本思想，其中“分类”意味着数据具有离散的类别标签。乍一看，这似乎很简单：我们很容易查看数据并画出这样一条区分线来完成分类。然而，机器学习方法的一个好处是，它可以在更多维度上泛化到更大的数据集。例如，这类似于电子邮件的自动垃圾邮件检测任务。在这种情况下，我们可能会使用以下特征和标签：

- *特征1，特征2*等 → 重要单词或短语（“Viagra”、“Extended warranty”等）的归一化计数
- *标签* → “垃圾邮件”或“非垃圾邮件”

对于训练集，这些标签可能通过单独检查一小部分有代表性的电子邮件样本来确定；对于其余的电子邮件，标签将使用模型来确定。对于一个经过适当训练的分类算法，只要具有足够多的、构建良好的特征（通常是数千或数百万个单词或短语），这种方法可以非常有效。我们将在第41章看到一个基于文本的分类示例。

我们将更详细讨论的一些重要分类算法包括高斯朴素贝叶斯（见第41章）、支持向量机（见第43章）和随机森林分类（见第44章）。

### 回归：预测连续标签

与分类算法的离散标签相反，接下来我们将看一个简单的回归任务，其中的标签是连续量。

考虑图37-4所示的数据，它由一组点组成，每个点都有一个连续的标签。

![](img/58a4eafa216fc6eb4342ecab236a2d16_385_0.png)

图37-4. 一个简单的回归数据集

与分类示例一样，我们有二维数据：也就是说，有两个特征描述每个数据点。每个点的颜色代表该点的连续标签。

对于这类数据，我们可以使用多种可能的回归模型，但这里我们将使用一个简单的线性回归模型来预测这些点。这个简单的模型假设，如果我们把标签视为第三个空间维度，我们就可以用一个平面来拟合数据。这是将一条线拟合到具有两个坐标的数据这一著名问题的更高层次的概括。

我们可以将这种设置可视化，如图37-5所示。

![](img/58a4eafa216fc6eb4342ecab236a2d16_386_0.png)

图37-5. 回归数据的三维视图

请注意，这里的*特征1–特征2*平面与图37-4中的二维图相同；然而，在这种情况下，我们通过颜色和三维轴位置来表示标签。从这个视角看，通过这个三维数据拟合一个平面来预测任何输入参数集的预期标签似乎是合理的。回到二维投影，当我们拟合这样一个平面时，我们得到图37-6所示的结果。

![](img/58a4eafa216fc6eb4342ecab236a2d16_387_0.png)

图37-6. 回归模型的表示

这个拟合平面为我们提供了预测新点标签所需的信息。直观地看，我们发现结果如图37-7所示。

![](img/58a4eafa216fc6eb4342ecab236a2d16_387_1.png)

图37-7. 将回归模型应用于新数据

与分类示例一样，这个任务在低维度情况下可能看起来很简单。但这些方法的强大之处在于，它们可以直接应用于具有许多、许多特征的数据并进行评估。例如，这类似于计算通过望远镜观测到的星系距离的任务——在这种情况下，我们可能会使用以下特征和标签：

- *特征1*，*特征2*等 → 每个星系在几个波长或颜色之一下的亮度
- *标签* → 星系的距离或红移

其中一小部分星系的距离可能通过一组独立的（通常更昂贵或更复杂的）观测来确定。然后可以使用合适的回归模型来估计其余星系的距离，而无需对整个集合进行更昂贵的观测。在天文学界，这被称为“测光红移”问题。

我们将讨论的一些重要回归算法包括线性回归（见第42章）、支持向量机（见第43章）和随机森林回归（见第44章）。

### 聚类：在无标签数据上推断标签

我们刚刚看到的分类和回归示例是监督学习算法的例子，我们试图构建一个模型来预测新数据的标签。无监督学习涉及描述数据而不参考任何已知标签的模型。

无监督学习的一个常见情况是“聚类”，其中数据被自动分配到一些离散的组中。例如，我们可能有一些二维数据，如图37-8所示。

![](img/58a4eafa216fc6eb4342ecab236a2d16_388_0.png)

*图37-8. 聚类的示例数据*

肉眼观察，很明显这些点中的每一个都是一个不同组的一部分。给定这个输入，聚类模型将使用数据的内在结构来确定哪些点是相关的。使用非常快速和直观的*k*-均值算法（见第47章），我们发现聚类如图37-9所示。

![](img/58a4eafa216fc6eb4342ecab236a2d16_389_0.png)

图37-9. 使用k-means聚类模型标记的数据

k-means拟合一个由k个聚类中心组成的模型；最优中心被假定为最小化每个点到其分配中心的距离的中心。同样，这在二维情况下可能看起来像一个简单的练习，但随着我们的数据变得更大、更复杂，这样的聚类算法可以继续被用来从数据集中提取有用信息。

我们将在第47章更深入地讨论k-means算法。其他重要的聚类算法包括高斯混合模型（见第48章）和谱聚类（见Scikit-Learn的聚类文档）。

### 降维：推断无标签数据的结构

降维是无监督算法的另一个例子，其中标签或其他信息是从数据集本身的结构中推断出来的。降维比我们之前看过的例子更抽象一些，但它通常旨在提取数据的某种低维表示，以某种方式保留完整数据集的相关特性。不同的降维程序以不同的方式衡量这些相关特性，我们将在第46章看到。

作为这方面的例子，考虑图37-10所示的数据。

![](img/58a4eafa216fc6eb4342ecab236a2d16_390_0.png)

图37-10. 降维的示例数据

直观地看，很明显这些数据中存在某种结构：它来自一条一维线，这条线在这个二维空间中呈螺旋状排列。从某种意义上说，你可以说这个数据“本质上”只是一维的，尽管这个一维数据嵌入在二维空间中。在这种情况下，一个合适的降维模型应该对这种非线性嵌入结构敏感，并能够检测到这种低维表示。

图37-11展示了Isomap算法的结果可视化，这是一种流形学习算法，正是做这件事的。

请注意，颜色（代表提取的一维潜在变量）沿着螺旋均匀变化，这表明算法确实检测到了我们肉眼看到的结构。与前面的例子一样，降维算法的强大之处在高维情况下变得更加明显。例如，我们可能希望可视化一个具有100或1,000个特征的数据集中的重要关系。可视化1,000维数据是一个挑战，我们可以让这变得更容易管理的一种方法是使用降维技术将数据减少到2或3维。

我们将讨论的一些重要降维算法包括主成分分析（见第45章）和各种流形学习算法，包括Isomap和局部线性嵌入（见第46章）。

### 总结

我们已经看到了一些机器学习基本方法的简单示例。不用说，我们略过了许多重要的实践细节，但本章旨在让你对机器学习方法能解决的问题类型有一个基本概念。

简而言之，我们看到了以下内容：

- *监督学习*：基于带标签的训练数据预测标签的模型
  - *分类*：将标签预测为两个或多个离散类别的模型
  - *回归*：预测连续标签的模型
- *无监督学习*：识别未标记数据中结构的模型
  - *聚类*：检测并识别数据中不同组的模型
  - *降维*：检测并识别高维数据中低维结构的模型

在接下来的章节中，我们将更深入地探讨这些类别，并看到一些更有趣的例子，展示这些概念可以在哪些地方发挥作用。

## 第38章

### Scikit-Learn 简介

有几个 Python 库为一系列机器学习算法提供了可靠的实现。其中最著名的是 Scikit-Learn，这个包提供了许多常见算法的高效版本。Scikit-Learn 的特点是拥有清晰、统一和简化的 API，以及非常有用且完整的文档。这种统一性的一个好处是，一旦你理解了 Scikit-Learn 对于一种模型的基本用法和语法，切换到新的模型或算法就变得非常直接。

本章概述了 Scikit-Learn API。扎实理解这些 API 元素将为理解后续章节中关于机器学习算法和方法的更深入实践讨论奠定基础。

我们将首先介绍 Scikit-Learn 中的数据表示，然后深入探讨 Estimator API，最后通过一个更有趣的例子来展示如何使用这些工具探索一组手写数字图像。

### Scikit-Learn 中的数据表示

机器学习是从数据中创建模型；因此，我们将首先讨论如何表示数据。在 Scikit-Learn 中思考数据的最佳方式是将其视为*表格*。

一个基本的表格是一个二维的数据网格，其中行代表数据集的单个元素，列代表与每个元素相关的量。例如，考虑著名的鸢尾花数据集，由 Ronald Fisher 在 1936 年分析。我们可以使用 Seaborn 库以 Pandas DataFrame 的形式下载这个数据集，并查看前几项：

```
In [1]: import seaborn as sns
        iris = sns.load_dataset('iris')
        iris.head()
Out[1]:    sepal_length  sepal_width  petal_length  petal_width species
0          5.1          3.5          1.4          0.2  setosa
1          4.9          3.0          1.4          0.2  setosa
2          4.7          3.2          1.3          0.2  setosa
3          4.6          3.1          1.5          0.2  setosa
4          5.0          3.6          1.4          0.2  setosa
```

这里每一行数据指的是一个观察到的花朵，行数是数据集中花朵的总数。通常，我们将矩阵的行称为*样本*，行数称为 *n_samples*。

同样，数据的每一列指的是描述每个样本的特定定量信息。通常，我们将矩阵的列称为*特征*，列数称为 *n_features*。

### 特征矩阵

表格布局清楚地表明，信息可以被视为一个二维的数字数组或矩阵，我们称之为*特征矩阵*。按照惯例，这个矩阵通常存储在名为 *X* 的变量中。特征矩阵被假定为二维的，形状为 [n_samples, n_features]，通常包含在 NumPy 数组或 Pandas DataFrame 中，尽管一些 Scikit-Learn 模型也接受 SciPy 稀疏矩阵。

样本（即行）总是指数据集描述的单个对象。例如，一个样本可能代表一朵花、一个人、一个文档、一张图像、一个声音文件、一个视频、一个天文对象，或者任何你可以用一组定量测量来描述的东西。

特征（即列）总是指以定量方式描述每个样本的不同观察值。特征通常是实数值，但在某些情况下也可能是布尔值或离散值。

### 目标数组

除了特征矩阵 *X*，我们通常还处理一个*标签*或*目标*数组，按照惯例我们通常称之为 *y*。目标数组通常是一维的，长度为 *n_samples*，通常包含在 NumPy 数组或 Pandas Series 中。目标数组可以具有连续的数值，或离散的类别/标签。虽然一些 Scikit-Learn 估计器确实处理二维的 [n_samples, n_targets] 目标数组形式的多个目标值，但我们将主要处理一维目标数组的常见情况。

一个常见的困惑点是目标数组与其他特征列有何不同。目标数组的显著特征是它通常是我们想要*从特征中预测*的量：在统计术语中，它是因变量。例如，给定前面的数据，我们可能希望构建一个模型，能够根据其他测量值预测花朵的物种；在这种情况下，物种列将被视为目标数组。

考虑到这个目标数组，我们可以使用 Seaborn（在第36章讨论）来方便地可视化数据（见图38-1）。

```
In [2]: %matplotlib inline
        import seaborn as sns
        sns.pairplot(iris, hue='species', height=1.5);
```

图38-1. 鸢尾花数据集的可视化¹

¹ 此图的全尺寸、全彩版本可在 GitHub 上找到。

为了在 Scikit-Learn 中使用，我们将从 DataFrame 中提取特征矩阵和目标数组，我们可以使用第三部分中讨论的一些 Pandas DataFrame 操作来完成：

```
In [3]: X_iris = iris.drop('species', axis=1)
        X_iris.shape
Out[3]: (150, 4)

In [4]: y_iris = iris['species']
        y_iris.shape
Out[4]: (150,)
```

总之，特征和目标值的预期布局如图38-2所示。

有了正确格式化的数据，我们可以继续考虑 Scikit-Learn 的 Estimator API。

### Estimator API

Scikit-Learn API 的设计遵循以下指导原则，如 Scikit-Learn API 论文中所述：

*一致性*
所有对象共享一个从有限方法集合中提取的通用接口，并具有一致的文档。

*检查*
所有指定的参数值都作为公共属性公开。

*有限的对象层次结构*
只有算法由 Python 类表示；数据集以标准格式（NumPy 数组、Pandas DataFrame 对象、SciPy 稀疏矩阵）表示，参数名使用标准 Python 字符串。

*组合*
许多机器学习任务可以表示为更基本算法的序列，Scikit-Learn 在可能的地方都利用了这一点。

*合理的默认值*
当模型需要用户指定的参数时，库会定义适当的默认值。

在实践中，一旦理解了基本原则，这些原则使得 Scikit-Learn 非常易于使用。Scikit-Learn 中的每个机器学习算法都通过 Estimator API 实现，该 API 为广泛的机器学习应用提供了一致的接口。

### API 基础

最常见的是，使用 Scikit-Learn Estimator API 的步骤如下：

1. 通过从 Scikit-Learn 导入适当的估计器类来选择模型类。
2. 通过使用所需值实例化此类来选择模型超参数。
3. 如本章前面所述，将数据安排成特征矩阵和目标向量。
4. 通过调用模型实例的 `fit` 方法将模型拟合到你的数据。
5. 将模型应用于新数据：
   - 对于监督学习，我们通常使用 `predict` 方法预测未知数据的标签。
   - 对于无监督学习，我们通常使用 `transform` 或 `predict` 方法转换或推断数据的属性。

我们现在将逐步介绍几个应用监督和无监督学习方法的简单例子。

### 监督学习示例：简单线性回归

作为此过程的一个示例，让我们考虑一个简单的线性回归——即，将一条直线拟合到 (x, y) 数据的常见情况。我们将使用以下简单数据作为回归示例（见图 38-3）。

```python
In [5]: import matplotlib.pyplot as plt
        import numpy as np

        rng = np.random.RandomState(42)
        x = 10 * rng.rand(50)
        y = 2 * x - 1 + rng.randn(50)
        plt.scatter(x, y);
```

![线性回归数据](img/58a4eafa216fc6eb4342ecab236a2d16_397_0.png)

图 38-3. 线性回归数据

有了这些数据，我们就可以使用前面概述的步骤。我们将在以下部分中逐步讲解这个过程。

### 1. 选择模型类

在 Scikit-Learn 中，每个模型类都由一个 Python 类表示。因此，例如，如果我们想计算一个简单的 `LinearRegression` 模型，我们可以导入线性回归类：

```python
In [6]: from sklearn.linear_model import LinearRegression
```

请注意，也存在其他更通用的线性回归模型；你可以在 `sklearn.linear_model` 模块文档中阅读更多相关信息。

### 2. 选择模型超参数

重要的一点是，*模型类与模型实例是不同的*。

一旦我们决定了模型类，仍然有一些选项可供我们选择。根据我们使用的模型类，我们可能需要回答一个或多个类似以下的问题：

- 我们是否想拟合偏移量（即，*y* 轴截距）？
- 我们是否希望模型被归一化？
- 我们是否想预处理特征以增加模型的灵活性？
- 我们想在模型中使用何种程度的正则化？
- 我们想使用多少个模型组件？

这些是在*选定模型类后*必须做出的重要选择的例子。这些选择通常表示为*超参数*，即在模型拟合数据之前必须设置的参数。在 Scikit-Learn 中，超参数通过在模型实例化时传递值来选择。我们将在[第 39 章](https://example.com/chapter39)中探讨如何定量地选择超参数。

对于我们的线性回归示例，我们可以实例化 `LinearRegression` 类，并使用 `fit_intercept` 超参数指定我们希望拟合截距：

```python
In [7]: model = LinearRegression(fit_intercept=True)
        model
Out[7]: LinearRegression()
```

请记住，当模型被实例化时，唯一的操作是存储这些超参数值。特别是，我们尚未将模型应用于任何数据：Scikit-Learn API 非常清楚地区分了*模型选择*和*将模型应用于数据*。

### 3. 将数据整理成特征矩阵和目标向量

之前我们研究了 Scikit-Learn 的数据表示，它需要一个二维特征矩阵和一个一维目标数组。这里我们的目标变量 *y* 已经是正确的形式（一个长度为 n_samples 的数组），但我们需要处理数据 *x*，使其成为一个大小为 [n_samples, n_features] 的矩阵。

在这种情况下，这相当于对一维数组进行简单的重塑：

```python
In [8]: X = x[:, np.newaxis]
        X.shape
Out[8]: (50, 1)
```

### 4. 将模型拟合到数据

现在是时候将我们的模型应用于数据了。这可以通过模型的 `fit` 方法完成：

```python
In [9]: model.fit(X, y)
Out[9]: LinearRegression()
```

这个 `fit` 命令会引发许多依赖于模型的内部计算，这些计算的结果存储在用户可以探索的模型特定属性中。在 Scikit-Learn 中，按照惯例，所有在 `fit` 过程中学习到的模型参数都带有尾随下划线；例如在这个线性模型中，我们有：

```python
In [10]: model.coef_
Out[10]: array([1.9776566])

In [11]: model.intercept_
Out[11]: -0.9033107255311146
```

这两个参数代表了数据简单线性拟合的斜率和截距。将结果与数据定义进行比较，我们看到它们接近用于生成数据的值：斜率为 2，截距为 −1。

一个经常出现的问题是关于这些内部模型参数的不确定性。通常，Scikit-Learn 不提供从内部模型参数本身得出结论的工具：解释模型参数更多是一个*统计建模*问题，而不是一个*机器学习*问题。机器学习更关注模型*预测*什么。如果你想深入了解拟合参数在模型中的含义，可以使用其他工具，包括 `statsmodels` Python 包。

### 5. 为未知数据预测标签

一旦模型训练完成，监督机器学习的主要任务就是根据它对不属于训练集的新数据的预测来评估它。在 Scikit-Learn 中，这可以使用 `predict` 方法完成。为了这个示例，我们的“新数据”将是一个 *x* 值的网格，我们将询问模型预测的 *y* 值是什么：

```python
In [12]: xfit = np.linspace(-1, 11)
```

和之前一样，我们需要将这些 *x* 值强制转换为 `[n_samples, n_features]` 特征矩阵，然后才能将其输入模型：

```python
In [13]: Xfit = xfit[:, np.newaxis]
        yfit = model.predict(Xfit)
```

最后，让我们通过首先绘制原始数据，然后绘制此模型拟合结果来可视化结果（见图 38-4）。

```python
In [14]: plt.scatter(x, y)
        plt.plot(xfit, yfit);
```

![模型拟合结果](img/58a4eafa216fc6eb4342ecab236a2d16_400_0.png)

通常，模型的有效性是通过将其结果与某个已知基线进行比较来评估的，正如我们将在下一个示例中看到的那样。

### 监督学习示例：鸢尾花分类

让我们看看这个过程的另一个示例，使用我们之前讨论过的鸢尾花数据集。我们的问题是：给定一个在部分鸢尾花数据上训练的模型，我们能多好地预测剩余的标签？

对于这个任务，我们将使用一个简单的生成模型，称为*高斯朴素贝叶斯*，它假设每个类别都来自一个轴对齐的高斯分布（更多细节见第 41 章）。由于它速度很快且没有需要选择的超参数，高斯朴素贝叶斯通常是一个很好的基线分类模型，然后我们再探索是否可以通过更复杂的模型找到改进。

我们希望在模型未见过的数据上评估它，因此我们将数据分为*训练集*和*测试集*。这可以手动完成，但使用 `train_test_split` 实用函数更方便：

```python
In [15]: from sklearn.model_selection import train_test_split
        Xtrain, Xtest, ytrain, ytest = train_test_split(X_iris, y_iris,
                                                       random_state=1)
```

数据整理好后，我们可以按照我们的步骤来预测标签：

```python
In [16]: from sklearn.naive_bayes import GaussianNB  # 1. 选择模型类
        model = GaussianNB()                        # 2. 实例化模型
        model.fit(Xtrain, ytrain)                    # 3. 将模型拟合到数据
        y_model = model.predict(Xtest)               # 4. 在新数据上预测
```

最后，我们可以使用 `accuracy_score` 实用程序来查看预测标签与真实值匹配的比例：

```python
In [17]: from sklearn.metrics import accuracy_score
        accuracy_score(ytest, y_model)
Out[17]: 0.9736842105263158
```

准确率超过 97%，我们看到即使是非常简单的分类算法对于这个特定数据集也是有效的！

### 无监督学习示例：鸢尾花降维

作为无监督学习问题的一个示例，让我们看看如何降低鸢尾花数据的维度，以便更容易地可视化它。回想一下，鸢尾花数据是四维的：每个样本记录了四个特征。

降维任务的核心是确定是否存在一个合适的低维表示，能够保留数据的基本特征。降维通常用作数据可视化的辅助手段：毕竟，在二维中绘制数据比在四维或更高维中容易得多！

这里我们将使用*主成分分析*（PCA；见第 45 章），这是一种快速的线性降维技术。我们将要求模型返回两个成分——即，数据的二维表示。

按照前面概述的步骤，我们有：

```python
In [18]: from sklearn.decomposition import PCA  # 1. 选择模型类
        model = PCA(n_components=2)               # 2. 实例化模型
        model.fit(X_iris)                          # 3. 将模型拟合到数据
        X_2D = model.transform(X_iris)             # 4. 转换数据
```

现在让我们绘制结果。一个快速的方法是将结果插入原始的 Iris DataFrame，并使用 Seaborn 的 `lmplot` 来显示结果（见图 38-5）。

```python
In [19]: iris['PCA1'] = X_2D[:, 0]
        iris['PCA2'] = X_2D[:, 1]
        sns.lmplot(x="PCA1", y="PCA2", hue='species', data=iris, fit_reg=False);
```

我们看到，在二维表示中，物种被相当好地分开了，即使 PCA 算法对物种标签一无所知！这向我们表明，一个相对简单的分类可能在这个数据集上是有效的，正如我们之前看到的那样。

### 无监督学习示例：鸢尾花聚类

接下来，我们看看如何将聚类应用于鸢尾花数据。聚类算法试图在不参考任何标签的情况下，找到数据中不同的分组。这里我们将使用一种强大的聚类方法，称为*高斯混合模型*（GMM），第48章将更详细地讨论。GMM试图将数据建模为一组高斯分布的簇。

我们可以按如下方式拟合高斯混合模型：

```
In [20]: from sklearn.mixture import GaussianMixture
        model = GaussianMixture(n_components=3,
                               covariance_type='full')
        model.fit(X_iris)
        y_gmm = model.predict(X_iris)
```

与之前一样，我们将聚类标签添加到鸢尾花DataFrame中，并使用Seaborn绘制结果（见图38-6）。

```
In [21]: iris['cluster'] = y_gmm
        sns.lmplot(x="PCA1", y="PCA2", data=iris, hue='species',
                   col='cluster', fit_reg=False);
```

通过按聚类编号划分数据，我们可以清楚地看到GMM算法恢复底层标签的效果：*山鸢尾*物种在聚类0中被完美分离，而*变色鸢尾*和*维吉尼亚鸢尾*之间仍存在少量混合。这意味着，即使没有专家告诉我们每朵花的物种标签，这些花的测量数据也足够独特，我们可以通过一个简单的聚类算法*自动*识别出这些不同物种群的存在！这类算法甚至可能为该领域的专家提供关于他们所观察样本之间关系的线索。

### 应用：探索手写数字

为了在一个更有趣的问题上展示这些原理，我们考虑光学字符识别问题的一个方面：手写数字的识别。在实际场景中，这个问题涉及在图像中定位和识别字符。这里我们将走个捷径，使用Scikit-Learn内置的一组预格式化数字数据。

### 加载和可视化数字数据

我们可以使用Scikit-Learn的数据访问接口来查看这些数据：

```
In [22]: from sklearn.datasets import load_digits
        digits = load_digits()
        digits.images.shape
Out[22]: (1797, 8, 8)
```

图像数据是一个三维数组：1,797个样本，每个样本由一个8×8的像素网格组成。让我们可视化其中的前一百个（见图38-7）。

```
import matplotlib.pyplot as plt

fig, axes = plt.subplots(10, 10, figsize=(8, 8),
                       subplot_kw={'xticks':[], 'yticks':[]},
                       gridspec_kw=dict(hspace=0.1, wspace=0.1))

for i, ax in enumerate(axes.flat):
    ax.imshow(digits.images[i], cmap='binary', interpolation='nearest')
    ax.text(0.05, 0.05, str(digits.target[i]),
            transform=ax.transAxes, color='green')
```

为了在Scikit-Learn中处理这些数据，我们需要一个二维的、[n_samples, n_features]的表示形式。我们可以通过将图像中的每个像素视为一个特征来实现这一点：即，将像素数组展平，这样每个数字就由一个长度为64的像素值数组表示。此外，我们需要目标数组，它给出了每个数字先前确定的标签。这两个量分别内置在digits数据集的data和target属性中：

```
In [24]: X = digits.data
        X.shape
Out[24]: (1797, 64)

In [25]: y = digits.target
        y.shape
Out[25]: (1797,)
```

我们看到这里有1,797个样本和64个特征。

### 无监督学习示例：降维

我们希望将数据点可视化在64维的参数空间中，但在如此高维的空间中有效可视化点是很困难的。相反，我们将使用一种无监督方法来减少维度。这里，我们将利用一种称为等距映射（Isomap）的流形学习算法（见第46章），并将数据转换为二维：

```
In [26]: from sklearn.manifold import Isomap
        iso = Isomap(n_components=2)
        iso.fit(digits.data)
        data_projected = iso.transform(digits.data)
        print(data_projected.shape)
Out[26]: (1797, 2)
```

我们看到投影后的数据现在是二维的。让我们绘制这些数据，看看能否从其结构中学到些什么（见图38-8）。

```
In [27]: plt.scatter(data_projected[:, 0], data_projected[:, 1], c=digits.target,
                    edgecolor='none', alpha=0.5,
                    cmap=plt.cm.get_cmap('viridis', 10))
        plt.colorbar(label='digit label', ticks=range(10))
        plt.clim(-0.5, 9.5);
```

这个图让我们直观地了解了在更大的64维空间中，不同数字的分离程度。例如，零和一在参数空间中重叠很少。直观上，这是有道理的：零在图像中间是空的，而一通常在中间有墨迹。另一方面，一和四之间似乎存在一个或多或少连续的光谱：我们可以理解为，有些人画的一上面带有“帽子”，这使得它们看起来像四。

然而，总的来说，尽管在边缘处有一些混合，但不同的组在参数空间中似乎定位得相当好：这表明即使是一个非常直接的有监督分类算法，在完整的高维数据集上也应该表现得不错。让我们试一试。

### 数字分类

让我们将分类算法应用于数字数据。就像我们之前对鸢尾花数据所做的那样，我们将数据分为训练集和测试集，并拟合一个高斯朴素贝叶斯模型：

```
In [28]: Xtrain, Xtest, ytrain, ytest = train_test_split(X, y, random_state=0)

In [29]: from sklearn.naive_bayes import GaussianNB
        model = GaussianNB()
        model.fit(Xtrain, ytrain)
        y_model = model.predict(Xtest)
```

现在我们有了模型的预测结果，我们可以通过比较测试集的真实值和预测值来评估其准确性：

```
In [30]: from sklearn.metrics import accuracy_score
        accuracy_score(ytest, y_model)
Out[30]: 0.8333333333333334
```

即使使用这个非常简单的模型，我们也发现数字分类的准确率约为83%！然而，这个单一的数字并不能告诉我们哪里出错了。一个很好的方法是使用混淆矩阵，我们可以用Scikit-Learn计算并用Seaborn绘制（见图38-9）。

```
In [31]: from sklearn.metrics import confusion_matrix

        mat = confusion_matrix(ytest, y_model)

        sns.heatmap(mat, square=True, annot=True, cbar=False, cmap='Blues')
        plt.xlabel('predicted value')
        plt.ylabel('true value');
```

这向我们展示了错误标记的点倾向于出现在哪里：例如，这里的许多二被错误分类为一或八。

另一种获得模型特性直观理解的方法是再次绘制输入数据，并附上它们的预测标签。我们将用绿色表示正确标签，红色表示错误标签；见图38-10。

```
In [32]: fig, axes = plt.subplots(10, 10, figsize=(8, 8),
                                subplot_kw={'xticks':[], 'yticks':[]},
                                gridspec_kw=dict(hspace=0.1, wspace=0.1))

test_images = Xtest.reshape(-1, 8, 8)

for i, ax in enumerate(axes.flat):
    ax.imshow(test_images[i], cmap='binary', interpolation='nearest')
    ax.text(0.05, 0.05, str(y_model[i]),
            transform=ax.transAxes,
            color='green' if (ytest[i] == y_model[i]) else 'red')
```

检查这个数据子集可以让我们深入了解算法可能表现不佳的地方。为了超越我们83%的分类成功率，我们可能会转向更复杂的算法，如支持向量机（见第43章）、随机森林（见第44章）或其他分类方法。

### 总结

本章我们介绍了 Scikit-Learn 数据表示和估计器 API 的核心特性。无论使用何种类型的估计器，相同的导入/实例化/拟合/预测模式都适用。掌握了这些信息，你就可以探索 Scikit-Learn 文档，并在你的数据上尝试各种模型。

在下一章中，我们将探讨机器学习中或许最重要的主题：如何选择和验证你的模型。

## 第 39 章

### 超参数与模型验证

在上一章中，我们看到了应用监督机器学习模型的基本步骤：

1.  选择一个模型类。
2.  选择模型的超参数。
3.  将模型拟合到训练数据上。
4.  使用模型对新数据进行标签预测。

前两步——模型选择和超参数选择——可能是有效使用这些工具和技术的最关键部分。为了做出明智的选择，我们需要一种方法来*验证*我们的模型和超参数是否与数据匹配良好。虽然这听起来很简单，但要有效地做到这一点，必须避免一些陷阱。

### 思考模型验证

原则上，模型验证非常简单：在选择了模型及其超参数后，我们可以通过将其应用于部分训练数据，并将预测结果与已知值进行比较，来估计其有效性。

本节将首先展示一种朴素的模型验证方法及其失败的原因，然后探讨使用留出集和交叉验证进行更稳健的模型评估。

### 错误的模型验证方式

让我们从使用上一章看到的鸢尾花数据集进行朴素验证开始。首先加载数据：

```
In [1]: from sklearn.datasets import load_iris
       iris = load_iris()
       X = iris.data
       y = iris.target
```

接下来，我们选择一个模型和超参数。这里我们将使用一个 *k* 近邻分类器，设置 `n_neighbors=1`。这是一个非常简单直观的模型，它表示“未知点的标签与其最近训练点的标签相同”：

```
In [2]: from sklearn.neighbors import KNeighborsClassifier
       model = KNeighborsClassifier(n_neighbors=1)
```

然后我们训练模型，并用它来预测我们已知标签的数据的标签：

```
In [3]: model.fit(X, y)
       y_model = model.predict(X)
```

最后，我们计算正确标记点的比例：

```
In [4]: from sklearn.metrics import accuracy_score
       accuracy_score(y, y_model)
Out[4]: 1.0
```

我们看到准确度得分为 1.0，这意味着我们的模型正确标记了 100% 的点！但这真的在衡量预期的准确度吗？我们真的找到了一个我们期望 100% 正确的模型吗？

正如你可能已经想到的，答案是否定的。事实上，这种方法存在一个根本缺陷：*它在相同的数据上训练和评估模型*。此外，这个最近邻模型是一个*基于实例*的估计器，它只是存储训练数据，并通过将新数据与这些存储的点进行比较来预测标签：除非在人为构造的情况下，否则它每次都会得到 100% 的准确率！

### 正确的模型验证方式：留出集

那么该怎么办呢？可以通过使用所谓的*留出集*来更好地评估模型的性能：也就是说，我们从模型训练中保留一部分数据子集，然后使用这个留出集来检查模型的性能。这种划分可以使用 Scikit-Learn 中的 `train_test_split` 工具完成：

```
In [5]: from sklearn.model_selection import train_test_split
       # 将数据按 50% 的比例划分到每个集合中
       X1, X2, y1, y2 = train_test_split(X, y, random_state=0,
                                       train_size=0.5)
```

```
# 在一组数据上拟合模型
model.fit(X1, y1)

# 在第二组数据上评估模型
y2_model = model.predict(X2)
accuracy_score(y2, y2_model)
Out[5]: 0.9066666666666666
```

我们在这里看到一个更合理的结果：一近邻分类器在这个留出集上的准确率约为 90%。留出集类似于未知数据，因为模型之前没有“见过”它。

### 通过交叉验证进行模型验证

使用留出集进行模型验证的一个缺点是，我们损失了一部分数据用于模型训练。在前面的例子中，一半的数据集没有参与模型的训练！这不是最优的，特别是当初始训练数据集较小时。

解决这个问题的一种方法是使用*交叉验证*；即进行一系列拟合，其中每个数据子集既用作训练集，又用作验证集。直观上看，它可能类似于图 39-1。

这里我们进行两次验证试验，交替使用每一半数据作为留出集。使用之前划分的数据，我们可以这样实现：

```
In [6]: y2_model = model.fit(X1, y1).predict(X2)
        y1_model = model.fit(X2, y2).predict(X1)
        accuracy_score(y1, y1_model), accuracy_score(y2, y2_model)
Out[6]: (0.96, 0.9066666666666666)
```

得到的是两个准确度得分，我们可以将它们组合起来（例如，取平均值）以获得对全局模型性能的更好度量。这种特定形式的交叉验证是*二折交叉验证*——即我们将数据分成两组，并依次将每组用作验证集。

我们可以扩展这个想法，使用更多的试验和更多的数据折——例如，图 39-2 展示了五折交叉验证的可视化描述。

这里我们将数据分成五组，并依次使用每组来评估在其他五分之四数据上拟合的模型。手动操作会相当繁琐，但我们可以使用 Scikit-Learn 的 `cross_val_score` 便捷程序来简洁地完成：

```
In [7]: from sklearn.model_selection import cross_val_score
        cross_val_score(model, X, y, cv=5)
Out[7]: array([0.96666667, 0.96666667, 0.93333333, 0.93333333, 1.        ])
```

在不同数据子集上重复验证，让我们对算法的性能有了更好的了解。

Scikit-Learn 实现了许多在特定情况下有用的交叉验证方案；这些方案通过 `model_selection` 模块中的迭代器实现。例如，我们可能希望达到折数等于数据点数的极端情况：即每次试验中，我们使用除一个点外的所有点进行训练。这种类型的交叉验证称为留一法交叉验证，可以如下使用：

```
In [8]: from sklearn.model_selection import LeaveOneOut
        scores = cross_val_score(model, X, y, cv=LeaveOneOut())
        scores
Out[8]: array([1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
        1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
        1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
        1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
        1., 1., 0., 1., 0., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 0., 1.,
        1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
        1., 1., 1., 1., 0., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
        0., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 0., 1., 1.,
        1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```

因为我们有 150 个样本，留一法交叉验证产生了 150 次试验的得分，每个得分表示预测成功（1.0）或失败（0.0）。取这些得分的平均值可以估计错误率：

```
In [9]: scores.mean()
Out[9]: 0.96
```

其他交叉验证方案可以类似地使用。要了解 Scikit-Learn 中可用的方案，请使用 IPython 探索 `sklearn.model_selection` 子模块，或查看 Scikit-Learn 的[交叉验证文档](https://scikit-learn.org/stable/modules/cross_validation.html)。

### 选择最佳模型

既然我们已经探讨了验证和交叉验证的基础，我们将更深入地讨论模型选择和超参数选择。这些问题是机器学习实践中最重要的方面之一，但我发现这些信息在入门级机器学习教程中经常被略过。

核心重要的是以下问题：*如果我们的估计器表现不佳，我们应该如何推进？* 有几个可能的答案：

-   使用更复杂/更灵活的模型。
-   使用更简单/更不灵活的模型。
-   收集更多的训练样本。
-   收集更多数据以增加每个样本的特征。

这个问题的答案往往违反直觉。特别是，有时使用更复杂的模型会得到更差的结果，而增加更多的训练样本可能不会改善你的结果！能够确定哪些步骤将改善你的模型，是将成功的机器学习从业者与不成功的区分开来的能力。

### 偏差-方差权衡

从根本上说，寻找“最佳模型”就是要在*偏差*和*方差*的权衡中找到一个平衡点。请看图39-3，它展示了对同一数据集的两种回归拟合。

![](img/58a4eafa216fc6eb4342ecab236a2d16_414_0.png)

很明显，这两个模型都不是对数据的特别好的拟合，但它们失败的方式不同。

左边的模型试图用一条直线来拟合数据。因为在这种情况下，一条直线无法准确地分割数据，所以直线模型永远无法很好地描述这个数据集。这样的模型被称为对数据*欠拟合*：也就是说，它没有足够的灵活性来恰当地解释数据中的所有特征。换一种说法，就是该模型具有高偏差。

右边的模型试图用一个高阶多项式来拟合数据。这里的模型拟合有足够的灵活性，几乎可以完美地解释数据中的细微特征，但即使它非常准确地描述了训练数据，其精确形式似乎更多地反映了数据的特定噪声特性，而不是生成该数据的任何过程的内在特性。这样的模型被称为对数据*过拟合*：也就是说，它的灵活性如此之大，以至于模型最终不仅解释了底层数据分布，还解释了随机误差。换一种说法，就是该模型具有高方差。

换个角度看，考虑一下如果我们用这两个模型来预测一些新数据的*y*值会发生什么。在图39-4的图中，红色/较浅的点表示从训练集中省略的数据。

![](img/58a4eafa216fc6eb4342ecab236a2d16_415_0.png)

图39-4. 高偏差和高方差模型中的训练和验证分数⁴

这里的分数是$R^2$分数，或称决定系数，它衡量模型相对于目标值简单均值的性能。$R^2 = 1$表示完美匹配，$R^2 = 0$表示模型不比简单地取数据的均值更好，负值则意味着模型更差。根据与这两个模型相关的分数，我们可以得出一个更具普遍性的观察：

- 对于高偏差模型，模型在验证集上的性能与在训练集上的性能相似。
- 对于高方差模型，模型在验证集上的性能远差于在训练集上的性能。

如果我们想象我们有能力调整模型复杂度，我们会期望训练分数和验证分数的行为如图39-5所示，这通常被称为验证曲线，我们看到以下特征：

- 训练分数在任何地方都高于验证分数。这通常是这样：模型对它见过的数据的拟合会比对未见过的数据更好。
- 对于非常低的模型复杂度（高偏差模型），训练数据是欠拟合的，这意味着模型对于训练数据和任何先前未见过的数据都是一个较差的预测器。
- 对于非常高的模型复杂度（高方差模型），训练数据是过拟合的，这意味着模型对训练数据预测得非常好，但对任何先前未见过的数据则失败。
- 对于某个中间值，验证曲线有一个最大值。这个复杂度水平表明了偏差和方差之间的一个合适权衡。

调整模型复杂度的方法因模型而异；当我们后续章节深入讨论各个模型时，我们将看到每个模型如何允许这种调整。

![](img/58a4eafa216fc6eb4342ecab236a2d16_416_0.png)

图39-5. 模型复杂度、训练分数和验证分数之间关系的示意图⁵

### Scikit-Learn 中的验证曲线

让我们看一个使用交叉验证来计算一类模型的验证曲线的例子。这里我们将使用一个*多项式回归*模型，这是一种广义线性模型，其中多项式的次数是一个可调参数。例如，一次多项式将一条直线拟合到数据；对于模型参数*a*和*b*：

```
$$y = ax + b$$
```

三次多项式将一条三次曲线拟合到数据；对于模型参数*a*、*b*、*c*、*d*：

```
$$y = ax^3 + bx^2 + cx + d$$
```

我们可以将其推广到任意数量的多项式特征。在Scikit-Learn中，我们可以使用线性回归分类器结合多项式预处理器来实现这一点。我们将使用一个*管道*将这些操作串联起来（我们将在第40章更全面地讨论多项式特征和管道）：

```
In [10]: from sklearn.preprocessing import PolynomialFeatures
        from sklearn.linear_model import LinearRegression
        from sklearn.pipeline import make_pipeline

        def PolynomialRegression(degree=2, **kwargs):
            return make_pipeline(PolynomialFeatures(degree),
                                LinearRegression(**kwargs))
```

现在让我们创建一些数据来拟合我们的模型：

```
In [11]: import numpy as np

        def make_data(N, err=1.0, rseed=1):
            # 随机采样数据
            rng = np.random.RandomState(rseed)
            X = rng.rand(N, 1) ** 2
            y = 10 - 1. / (X.ravel() + 0.1)
            if err > 0:
                y += err * rng.randn(N)
            return X, y

        X, y = make_data(40)
```

我们现在可以可视化我们的数据，以及几个不同次数的多项式拟合（见图39-6）。

```
In [12]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')

        X_test = np.linspace(-0.1, 1.1, 500)[:, None]

        plt.scatter(X.ravel(), y, color='black')
        axis = plt.axis()
        for degree in [1, 3, 5]:
            y_test = PolynomialRegression(degree).fit(X, y).predict(X_test)
            plt.plot(X_test.ravel(), y_test, label='degree={0}'.format(degree))
        plt.xlim(-0.1, 1.0)
        plt.ylim(-2, 12)
        plt.legend(loc='best');
```

在这种情况下，控制模型复杂度的旋钮是多项式的次数，它可以是任何非负整数。一个需要回答的有用问题是：哪个次数的多项式能在偏差（欠拟合）和方差（过拟合）之间提供合适的权衡？

![](img/58a4eafa216fc6eb4342ecab236a2d16_418_0.png)

图39-6. 三种不同的多项式模型拟合到一个数据集⁶

我们可以通过可视化这个特定数据和模型的验证曲线来取得进展；这可以使用Scikit-Learn提供的`validation_curve`便捷例程轻松完成。给定一个模型、数据、参数名称和一个探索范围，该函数将自动计算该范围内的训练分数和验证分数（见图39-7）。

```
In [13]: from sklearn.model_selection import validation_curve
         degree = np.arange(0, 21)
         train_score, val_score = validation_curve(
             PolynomialRegression(), X, y,
             param_name='polynomialfeatures__degree',
             param_range=degree, cv=7)

         plt.plot(degree, np.median(train_score, 1),
                  color='blue', label='training score')
         plt.plot(degree, np.median(val_score, 1),
                  color='red', label='validation score')
         plt.legend(loc='best')
         plt.ylim(0, 1)
         plt.xlabel('degree')
         plt.ylabel('score');
```

6 该图的全彩版本可在GitHub上找到。

![](img/58a4eafa216fc6eb4342ecab236a2d16_419_0.png)

图39-7. 图39-6中数据的验证曲线

这精确地展示了我们预期的定性行为：训练分数在任何地方都高于验证分数，训练分数随着模型复杂度的增加而单调提高，而验证分数在模型变得过拟合之前达到最大值，然后下降。

从验证曲线中，我们可以确定偏差和方差之间的最佳权衡是在三次多项式时找到的。我们可以如下计算并显示这个拟合在原始数据上的情况（见图39-8）。

```
In [14]: plt.scatter(X.ravel(), y)
        lim = plt.axis()
        y_test = PolynomialRegression(3).fit(X, y).predict(X_test)
        plt.plot(X_test.ravel(), y_test);
        plt.axis(lim);
```

请注意，找到这个最优模型实际上并不需要我们计算训练分数，但检查训练分数与验证分数之间的关系可以让我们对模型性能有更深入的理解。

### 学习曲线

模型复杂度的一个重要方面是，最优模型通常取决于训练数据的大小。例如，让我们生成一个包含五倍数据点的新数据集（参见图39-9）。

```
In [15]: X2, y2 = make_data(200)
        plt.scatter(X2.ravel(), y2);
```
图39-9. 用于演示学习曲线的数据

现在，让我们复制前面的代码，为这个更大的数据集绘制验证曲线；作为参考，我们也将之前的结果叠加绘制（参见图39-10）。

```
In [16]: degree = np.arange(21)
    train_score2, val_score2 = validation_curve(
        PolynomialRegression(), X2, y2,
        param_name='polynomialfeatures__degree',
        param_range=degree, cv=7)

plt.plot(degree, np.median(train_score2, 1),
         color='blue', label='training score')
plt.plot(degree, np.median(val_score2, 1),
         color='red', label='validation score')
plt.plot(degree, np.median(train_score, 1),
         color='blue', alpha=0.3, linestyle='dashed')
plt.plot(degree, np.median(val_score, 1),
         color='red', alpha=0.3, linestyle='dashed')
plt.legend(loc='lower center')
plt.ylim(0, 1)
plt.xlabel('degree')
plt.ylabel('score');
```
实线显示的是新结果，而较浅的虚线显示的是之前较小数据集上的结果。从验证曲线可以清楚地看出，更大的数据集可以支持一个复杂得多的模型：这里的峰值可能在6次左右，但即使是20次模型也没有严重过拟合数据——验证分数和训练分数仍然非常接近。

图39-10. 多项式模型拟合*图39-9*中数据的学习曲线

因此，验证曲线的行为不仅取决于一个，而是两个重要输入：模型复杂度和训练点数。我们可以通过探索模型行为随训练点数变化的函数来获得进一步的见解，这可以通过使用越来越大的数据子集来拟合模型来实现。训练/验证分数相对于训练集大小的图有时被称为*学习曲线*。

我们对学习曲线的一般行为预期如下：

- 一个给定复杂度的模型会*过拟合*一个小数据集：这意味着训练分数会相对较高，而验证分数会相对较低。
- 一个给定复杂度的模型会*欠拟合*一个大数据集：这意味着训练分数会下降，但验证分数会上升。
- 除了偶然情况，模型永远不会在验证集上给出比训练集更好的分数：这意味着曲线应该越来越接近，但永远不会相交。

考虑到这些特征，我们预期学习曲线在定性上看起来像*图39-11*所示的那样。

7 该图的全彩版本可在[GitHub](https://github.com)上找到。

图39-11. 显示学习曲线典型解释的示意图⁸

学习曲线的显著特征是，随着训练样本数量的增加，它会收敛到一个特定的分数。特别是，一旦你有足够的点使得某个特定模型已经收敛，*添加更多训练数据将不会对你有所帮助！*在这种情况下，提高模型性能的唯一方法是使用另一个（通常更复杂的）模型。

Scikit-Learn提供了一个方便的工具来从你的模型计算这样的学习曲线；这里我们将为我们的原始数据集计算一个学习曲线，分别使用二阶多项式模型和九阶多项式（参见图39-12）。

```python
from sklearn.model_selection import learning_curve

fig, ax = plt.subplots(1, 2, figsize=(16, 6))
fig.subplots_adjust(left=0.0625, right=0.95, wspace=0.1)

for i, degree in enumerate([2, 9]):
    N, train_lc, val_lc = learning_curve(
        PolynomialRegression(degree), X, y, cv=7,
        train_sizes=np.linspace(0.3, 1, 25))

    ax[i].plot(N, np.mean(train_lc, 1),
               color='blue', label='training score')
    ax[i].plot(N, np.mean(val_lc, 1),
               color='red', label='validation score')
    ax[i].hlines(np.mean([train_lc[-1], val_lc[-1]]), N[0],
                  N[-1], color='gray', linestyle='dashed')

    ax[i].set_ylim(0, 1)
    ax[i].set_xlim(N[0], N[-1])
    ax[i].set_xlabel('training size')
    ax[i].set_ylabel('score')
    ax[i].set_title('degree = {0}'.format(degree), size=14)
    ax[i].legend(loc='best')
```
这是一个有价值的诊断工具，因为它以可视化的方式展示了我们的模型如何响应不断增加的训练数据量。特别是，当学习曲线已经收敛时（即训练曲线和验证曲线已经彼此接近），*添加更多训练数据不会显著改善拟合效果！*这种情况在左侧面板中可以看到，即2次模型的学习曲线。

提高收敛分数的唯一方法是使用不同的（通常更复杂的）模型。我们在右侧面板中看到了这一点：通过转向一个复杂得多的模型，我们提高了收敛分数（由虚线表示），但代价是更高的模型方差（由训练分数和验证分数之间的差异表示）。如果我们添加更多的数据点，更复杂模型的学习曲线最终也会收敛。

为你特定选择的模型和数据集绘制学习曲线，可以帮助你做出关于如何改进分析的这类决策。

实线显示的是新结果，而较浅的虚线显示的是之前较小数据集上的结果。从验证曲线可以清楚地看出，更大的数据集可以支持一个复杂得多的模型：这里的峰值可能在6次左右，但即使是20次模型也没有严重过拟合数据——验证分数和训练分数仍然非常接近。

### 实践中的验证：网格搜索

前面的讨论旨在让你对偏差和方差之间的权衡，以及它对模型复杂度和训练集大小的依赖性有一些直观的理解。在实践中，模型通常有不止一个旋钮可以调整，这意味着验证曲线和学习曲线的图会从线变成多维曲面。在这些情况下，这种可视化很困难，我们宁愿直接找到使验证分数最大化的特定模型。

Scikit-Learn提供了一些工具来使这种搜索更方便：这里我们将考虑使用网格搜索来找到最优的多项式模型。我们将探索一个二维的模型特征网格，即多项式次数和告诉我们是否拟合截距的标志。这可以使用Scikit-Learn的GridSearchCV元估计器来设置：

```
In [18]: from sklearn.model_selection import GridSearchCV

param_grid = {'polynomialfeatures__degree': np.arange(21),
              'linearregression__fit_intercept': [True, False]}

grid = GridSearchCV(PolynomialRegression(), param_grid, cv=7)
```
请注意，与普通估计器一样，这尚未应用于任何数据。调用`fit`方法将在每个网格点拟合模型，并跟踪沿途的分数：

```
In [19]: grid.fit(X, y);
```
现在模型已经拟合，我们可以如下请求最佳参数：

```
In [20]: grid.best_params_
Out[20]: {'linearregression__fit_intercept': False, 'polynomialfeatures__degree': 4}
```
最后，如果我们愿意，我们可以使用最佳模型，并使用之前的代码显示其对数据的拟合（参见图39-13）。

```
In [21]: model = grid.best_estimator_

plt.scatter(X.ravel(), y)
lim = plt.axis()
y_test = model.fit(X, y).predict(X_test)
plt.plot(X_test.ravel(), y_test);
plt.axis(lim);
```

### 总结

本章我们开始探讨模型验证与超参数优化的概念，重点关注偏差-方差权衡的直观方面，以及它在将模型拟合到数据时如何发挥作用。我们特别发现，在调整参数以避免更复杂/灵活模型出现过拟合时，使用验证集或交叉验证方法至关重要。

在后续章节中，我们将讨论特别有用的模型的细节、这些模型有哪些可调整的参数，以及这些自由参数如何影响模型复杂度。在继续阅读并学习这些机器学习方法时，请牢记本章的教训！

## 第40章
### 特征工程

前面的章节概述了机器学习的基本思想，但到目前为止的所有示例都假设你拥有整洁的、[n_samples, n_features]格式的数值数据。在现实世界中，数据很少以这种形式出现。考虑到这一点，在实践中使用机器学习的一个更重要的步骤是*特征工程*：即，利用你拥有的关于问题的任何信息，并将其转换为可用于构建特征矩阵的数字。

在本章中，我们将介绍特征工程任务的一些常见示例：我们将探讨用于表示分类数据、文本和图像的特征。此外，我们将讨论用于增加模型复杂度的派生特征以及缺失数据的填补。这个过程通常被称为向量化，因为它涉及将任意数据转换为行为良好的向量。

### 分类特征

一种常见的非数值数据类型是*分类*数据。例如，假设你正在探索一些关于房价的数据，除了“价格”和“房间数”等数值特征外，你还有“街区”信息。例如，你的数据可能看起来像这样：

```
In [1]: data = [
            {'price': 850000, 'rooms': 4, 'neighborhood': 'Queen Anne'},
            {'price': 700000, 'rooms': 3, 'neighborhood': 'Fremont'},
            {'price': 650000, 'rooms': 3, 'neighborhood': 'Wallingford'},
            {'price': 600000, 'rooms': 2, 'neighborhood': 'Fremont'}
        ]
```

你可能会想用直接的数值映射来编码这些数据：

```
In [2]: {'Queen Anne': 1, 'Fremont': 2, 'Wallingford': 3};
```

但事实证明，在Scikit-Learn中，这通常不是一个有用的方法。该包的模型基于一个基本假设，即数值特征反映代数量，因此这样的映射将意味着，例如，*Queen Anne* < *Fremont* < *Wallingford*，甚至*Wallingford*-*Queen Anne* = *Fremont*，这（抛开小众的人口统计学笑话不谈）没有太大意义。

在这种情况下，一个经过验证的技术是使用*独热编码*，它有效地创建额外的列，用1或0分别表示某个类别的存在或不存在。当你的数据以字典列表的形式呈现时，Scikit-Learn的`DictVectorizer`会为你完成这项工作：

```
In [3]: from sklearn.feature_extraction import DictVectorizer
        vec = DictVectorizer(sparse=False, dtype=int)
        vec.fit_transform(data)
Out[3]: array([[     0,      1,      0, 850000,      4],
               [     1,      0,      0, 700000,      3],
               [     0,      0,      1, 650000,      3],
               [     1,      0,      0, 600000,      2]])
```

请注意，街区列已被扩展为三个独立的列，分别代表三个街区标签，并且每行在与其街区相关的列中都有一个1。通过这种方式对分类特征进行编码后，你就可以像往常一样继续拟合Scikit-Learn模型。

要查看每列的含义，你可以检查特征名称：

```
In [4]: vec.get_feature_names_out()
Out[4]: array(['neighborhood=Fremont', 'neighborhood=Queen Anne',
               'neighborhood=Wallingford', 'price', 'rooms'], dtype=object)
```

这种方法有一个明显的缺点：如果你的类别有许多可能的值，这可能会*极大地*增加数据集的大小。然而，由于编码后的数据主要包含零，稀疏输出可能是一个非常高效的解决方案：

```
In [5]: vec = DictVectorizer(sparse=True, dtype=int)
        vec.fit_transform(data)
Out[5]: <4x5 sparse matrix of type '<class 'numpy.int64'>'
        with 12 stored elements in Compressed Sparse Row format>
```

几乎所有的Scikit-Learn估计器在拟合和评估模型时都接受这种稀疏输入。Scikit-Learn包含的另外两个支持此类编码的工具是`sklearn.preprocessing.OneHotEncoder`和`sklearn.feature_extraction.FeatureHasher`。

### 文本特征

特征工程的另一个常见需求是将文本转换为一组代表性的数值。例如，大多数社交媒体数据的自动挖掘都依赖于某种将文本编码为数字的形式。编码此类数据最简单的方法之一是*词频统计*：你获取每段文本，计算其中每个单词的出现次数，并将结果放入一个表格中。

例如，考虑以下三个短语的集合：

```
In [6]: sample = ['problem of evil',
             'evil queen',
             'horizon problem']
```

对于基于词频的此数据向量化，我们可以构建代表单词“problem”、“of”、“evil”等的单独列。虽然对于这个简单的例子手动完成是可能的，但使用Scikit-Learn的`CountVectorizer`可以避免这种繁琐的工作：

```
In [7]: from sklearn.feature_extraction.text import CountVectorizer

        vec = CountVectorizer()
        X = vec.fit_transform(sample)
        X
Out[7]: <3x5 sparse matrix of type '<class 'numpy.int64'>'
        with 7 stored elements in Compressed Sparse Row format>
```

结果是一个稀疏矩阵，记录了每个单词出现的次数；如果我们将其转换为带有标签列的DataFrame，会更容易检查：

```
In [8]: import pandas as pd
        pd.DataFrame(X.toarray(), columns=vec.get_feature_names_out())
Out[8]:    evil  horizon  of  problem  queen
        0     1        0   1        1      0
        1     1        0   0        0      1
        2     0        1   0        1      0
```

然而，使用简单的原始词频计数存在一些问题：它可能导致特征对出现频率非常高的单词赋予过高的权重，这在某些分类算法中可能不是最优的。解决这个问题的一种方法称为*词频-逆文档频率*（TF-IDF），它根据单词在文档中出现的频率来加权词频。计算这些特征的语法与前面的示例类似：

```
In [9]: from sklearn.feature_extraction.text import TfidfVectorizer
        vec = TfidfVectorizer()
        X = vec.fit_transform(sample)
        pd.DataFrame(X.toarray(), columns=vec.get_feature_names_out())
Out[9]:
          evil   horizon        of   problem     queen
0  0.517856  0.000000  0.680919  0.517856  0.000000
1  0.605349  0.000000  0.000000  0.000000  0.795961
2  0.000000  0.795961  0.000000  0.605349  0.000000
```

关于在分类问题中使用TF-IDF的示例，请参见第41章。

### 图像特征

另一个常见的需求是适当地编码图像以进行机器学习分析。最简单的方法是我们在第38章中用于数字数据的方法：直接使用像素值本身。但根据应用程序的不同，这种方法可能不是最优的。

图像特征提取技术的全面总结远远超出了本章的范围，但你可以在Scikit-Image项目中找到许多标准方法的优秀实现。关于如何结合使用Scikit-Learn和Scikit-Image的一个示例，请参见第50章。

### 派生特征

另一种有用的特征类型是从某些输入特征数学派生出来的特征。我们在第39章中看到了一个例子，当时我们从输入数据中构建了*多项式特征*。我们看到，我们可以通过转换输入而不是改变模型，将线性回归转换为多项式回归！

例如，这些数据显然无法用一条直线很好地描述（见图40-1）：

```
In [10]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt

        x = np.array([1, 2, 3, 4, 5])
        y = np.array([4, 2, 1, 3, 7])
        plt.scatter(x, y);
```

### 特征工程

我们仍然可以使用线性回归来拟合数据并获得最优结果，如图40-2所示：

```python
from sklearn.linear_model import LinearRegression
X = x[:, np.newaxis]
model = LinearRegression().fit(X, y)
yfit = model.predict(X)
plt.scatter(x, y)
plt.plot(x, yfit);
```

图40-2. 一条拟合效果不佳的直线

但很明显，我们需要一个更复杂的模型来描述 $x$ 和 $y$ 之间的关系。

一种方法是转换数据，添加额外的特征列以增加模型的灵活性。例如，我们可以这样添加多项式特征：

```python
from sklearn.preprocessing import PolynomialFeatures
poly = PolynomialFeatures(degree=3, include_bias=False)
X2 = poly.fit_transform(X)
print(X2)
```

```
[[  1.   1.   1.]
 [  2.   4.   8.]
 [  3.   9.  27.]
 [  4.  16.  64.]
 [  5.  25. 125.]]
```

派生的特征矩阵包含一列代表 $x$，第二列代表 $x^2$，第三列代表 $x^3$。在这个扩展的输入上计算线性回归，可以得到更接近数据的拟合，如图40-3所示：

```python
model = LinearRegression().fit(X2, y)
yfit = model.predict(X2)
plt.scatter(x, y)
plt.plot(x, yfit);
```

这种通过转换输入而非改变模型本身来改进模型的思想，是许多更强大的机器学习方法的基础。我们将在第42章讨论*基函数回归*时进一步探讨这个想法。

更一般地说，这是通向强大技术集合——*核方法*——的一条动机路径，我们将在第43章中探讨。

### 缺失数据的插补

特征工程的另一个常见需求是处理缺失数据。我们在第16章讨论了DataFrame对象中缺失数据的处理，并看到NaN常用于标记缺失值。例如，我们可能有一个如下所示的数据集：

```python
from numpy import nan
X = np.array([[ nan, 0,  3 ],
              [  3,  7,  9 ],
              [  3,  5,  2 ],
              [  4, nan, 6 ],
              [  8,  8,  1 ]])
y = np.array([14, 16, -1,  8, -5])
```

当将典型的机器学习模型应用于此类数据时，我们需要首先用一些适当的填充值替换缺失值。这被称为缺失值的*插补*，策略范围从简单（例如，用列的均值替换缺失值）到复杂（例如，使用矩阵补全或稳健模型来处理此类数据）。

复杂的方法往往非常特定于应用，我们在此不深入探讨。对于使用均值、中位数或最频繁值的基线插补方法，Scikit-Learn提供了SimpleImputer类：

```python
from sklearn.impute import SimpleImputer
imp = SimpleImputer(strategy='mean')
X2 = imp.fit_transform(X)
X2
```

```
array([[4.5, 0. , 3. ],
       [3. , 7. , 9. ],
       [3. , 5. , 2. ],
       [4. , 5. , 6. ],
       [8. , 8. , 1. ]])
```

我们看到，在结果数据中，两个缺失值已被替换为该列其余值的均值。然后，这些插补后的数据可以直接输入到例如LinearRegression估计器中：

```python
model = LinearRegression().fit(X2, y)
model.predict(X2)
```

```
array([13.14869292, 14.3784627 , -1.15539732, 10.96606197, -5.33782027])
```

### 特征管道

对于前面的任何示例，手动进行转换很快就会变得繁琐，特别是如果你希望串联多个步骤。例如，我们可能想要一个如下所示的处理管道：

1.  使用均值插补缺失值。
2.  将特征转换为二次项。
3.  拟合线性回归模型。

为了简化这种类型的处理管道，Scikit-Learn提供了一个`Pipeline`对象，可以如下使用：

```python
from sklearn.pipeline import make_pipeline

model = make_pipeline(SimpleImputer(strategy='mean'),
                     PolynomialFeatures(degree=2),
                     LinearRegression())
```

这个管道看起来和表现得像一个标准的Scikit-Learn对象，并将对任何输入数据应用所有指定的步骤：

```python
model.fit(X, y)  # X with missing values, from above
print(y)
print(model.predict(X))
```

```
[14 16 -1  8 -5]
[14. 16. -1.  8. -5.]
```

模型的所有步骤都自动应用。请注意，为了简单起见，在此演示中我们将模型应用于它训练的数据；这就是为什么它能够完美预测结果（进一步讨论请参阅第39章）。

有关Scikit-Learn管道实际应用的一些示例，请参阅下一章关于朴素贝叶斯分类的内容，以及第42章和第43章。

## 第41章

### 深入：朴素贝叶斯分类

前四章概述了机器学习的概念。在第五部分的其余部分，我们将首先仔细研究四种监督学习算法，然后是四种无监督学习算法。我们从这里开始我们的第一个监督方法：朴素贝叶斯分类。

朴素贝叶斯模型是一组极其快速和简单的分类算法，通常适用于非常高维的数据集。由于它们速度很快且可调参数很少，它们最终成为分类问题的快速而粗糙的基线。本章将提供朴素贝叶斯分类器工作原理的直观解释，然后是在一些数据集上应用的几个示例。

### 贝叶斯分类

朴素贝叶斯分类器建立在贝叶斯分类方法之上。这些方法依赖于贝叶斯定理，这是一个描述统计量条件概率关系的方程。在贝叶斯分类中，我们感兴趣的是在给定一些观测特征的情况下找到标签 $L$ 的概率，我们可以写成 $P(L \mid \text{features})$。贝叶斯定理告诉我们如何用我们可以更直接计算的量来表示它：

$$P(L \mid \text{features}) = \frac{P(\text{features} \mid L)P(L)}{P(\text{features})}$$

如果我们试图在两个标签之间做出决定——我们称它们为 $L_1$ 和 $L_2$——那么做出这个决定的一种方法是计算每个标签的后验概率之比：

$$\frac{P(L_1 \mid \text{features})}{P(L_2 \mid \text{features})} = \frac{P(\text{features} \mid L_1) P(L_1)}{P(\text{features} \mid L_2) P(L_2)}$$

我们现在需要的是一些模型，通过它我们可以为每个标签计算 $P(\text{features} \mid L_i)$。这样的模型被称为*生成模型*，因为它指定了生成数据的假设随机过程。为每个标签指定这个生成模型是训练此类贝叶斯分类器的主要部分。这种训练步骤的通用版本是一项非常困难的任务，但我们可以通过对模型形式做出一些简化假设来使其变得简单。

这就是“朴素贝叶斯”中“朴素”的由来：如果我们对每个标签的生成模型做出非常朴素的假设，我们就可以找到每个类的生成模型的粗略近似，然后继续进行贝叶斯分类。不同类型的朴素贝叶斯分类器依赖于对数据的不同朴素假设，我们将在以下几节中研究其中的一些。

我们从标准导入开始：

```python
%matplotlib inline
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
plt.style.use('seaborn-whitegrid')
```

### 高斯朴素贝叶斯

也许最容易理解的朴素贝叶斯分类器是高斯朴素贝叶斯。对于这个分类器，假设是*每个标签的数据来自一个简单的高斯分布*。想象一下我们有以下数据，如图41-1所示：

```python
from sklearn.datasets import make_blobs
X, y = make_blobs(100, 2, centers=2, random_state=2, cluster_std=1.5)
plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='RdBu');
```

### 高斯朴素贝叶斯

最简单的高斯模型假设数据由一个高斯分布描述，且各维度之间没有协方差。该模型可以通过计算每个标签内数据点的均值和标准差来拟合，这正是定义此类分布所需的全部信息。这种朴素高斯假设的结果如图41-2所示。

这里的椭圆代表每个标签的高斯生成模型，越靠近椭圆中心概率越大。为每个类别建立了这样的生成模型后，我们就有了一个简单的方案来计算任意数据点的似然度 $P(\text{features} \mid L_1)$，从而可以快速计算后验概率比，并确定给定数据点最可能的标签。

该过程在Scikit-Learn的 `sklearn.naive_bayes.GaussianNB` 估计器中实现：

```
In [3]: from sklearn.naive_bayes import GaussianNB
        model = GaussianNB()
        model.fit(X, y);
```

让我们生成一些新数据并预测其标签：

```
In [4]: rng = np.random.RandomState(0)
        Xnew = [-6, -14] + [14, 18] * rng.rand(2000, 2)
        ynew = model.predict(Xnew)
```

现在我们可以绘制这些新数据，以了解决策边界的位置（见图41-3）。

```
In [5]: plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='RdBu')
        lim = plt.axis()
        plt.scatter(Xnew[:, 0], Xnew[:, 1], c=ynew, s=20, cmap='RdBu', alpha=0.1)
        plt.axis(lim);
```

我们看到分类边界略有弯曲——通常，高斯朴素贝叶斯模型产生的边界是二次曲线。

这种贝叶斯形式主义的一个优点是它天然支持概率分类，我们可以使用 `predict_proba` 方法进行计算：

```
In [6]: yprob = model.predict_proba(Xnew)
       yprob[-8:].round(2)
Out[6]: array([[0.89, 0.11],
               [1.  , 0.  ],
               [1.  , 0.  ],
               [1.  , 0.  ],
               [1.  , 0.  ],
               [1.  , 0.  ],
               [0.  , 1.  ],
               [0.15, 0.85]])
```

各列分别给出第一个和第二个标签的后验概率。如果你需要评估分类的不确定性，像这样的贝叶斯方法是一个不错的起点。

当然，最终的分类效果取决于导致它的模型假设，这就是为什么高斯朴素贝叶斯通常不会产生非常好的结果。尽管如此，在许多情况下——尤其是当特征数量很大时——这种假设的负面影响不足以阻止高斯朴素贝叶斯成为一个可靠的方法。

### 多项式朴素贝叶斯

刚才描述的高斯假设绝不是唯一可用于指定每个标签生成分布的简单假设。另一个有用的例子是多项式朴素贝叶斯，其中假设特征来自一个简单的多项式分布。多项式分布描述了在多个类别中观察到计数的概率，因此多项式朴素贝叶斯最适合表示计数或计数率的特征。

其思想与之前完全相同，只是我们不再用最佳拟合高斯分布来建模数据分布，而是用最佳拟合多项式分布来建模。

### 示例：文本分类

多项式朴素贝叶斯常用于文本分类，其中特征与待分类文档中的单词计数或频率相关。我们在第40章讨论了从文本中提取此类特征；这里我们将使用Scikit-Learn提供的20 Newsgroups语料库中的稀疏单词计数特征，来展示如何将这些短文档分类到不同类别。

让我们下载数据并查看目标名称：

```
In [7]: from sklearn.datasets import fetch_20newsgroups

data = fetch_20newsgroups()
data.target_names
```

```
Out[7]: ['alt.atheism',
         'comp.graphics',
         'comp.os.ms-windows.misc',
         'comp.sys.ibm.pc.hardware',
         'comp.sys.mac.hardware',
         'comp.windows.x',
         'misc.forsale',
         'rec.autos',
         'rec.motorcycles',
         'rec.sport.baseball',
         'rec.sport.hockey',
         'sci.crypt',
         'sci.electronics',
         'sci.med',
         'sci.space',
         'soc.religion.christian',
         'talk.politics.guns',
         'talk.politics.mideast',
         'talk.politics.misc',
         'talk.religion.misc']
```

为简单起见，我们只选择其中几个类别，并下载训练集和测试集：

```
In [8]: categories = ['talk.religion.misc', 'soc.religion.christian',
                     'sci.space', 'comp.graphics']
train = fetch_20newsgroups(subset='train', categories=categories)
test = fetch_20newsgroups(subset='test', categories=categories)
```

以下是数据中的一个代表性条目：

```
In [9]: print(train.data[5][48:])
```

```
Out[9]: Subject: Federal Hearing
Originator: dmcgee@uluhe
Organization: School of Ocean and Earth Science and Technology
Distribution: usa
Lines: 10

Fact or rumor....? Madalyn Murray O'Hare an atheist who eliminated the use of the bible reading and prayer in public schools 15 years ago is now going to appear before the FCC with a petition to stop the reading of the Gospel on the airways of America. And she is also campaigning to remove Christmas programs, songs, etc from the public schools. If it is true then mail to Federal Communications Commission 1919 H Street Washington DC 20054 expressing your opposition to her request. Reference Petition number 2493.
```

为了将这些数据用于机器学习，我们需要能够将每个字符串的内容转换为数字向量。为此，我们将使用TF-IDF向量化器（在第40章介绍），并创建一个将其与多项式朴素贝叶斯分类器连接的管道：

```
In [10]: from sklearn.feature_extraction.text import TfidfVectorizer
         from sklearn.naive_bayes import MultinomialNB
         from sklearn.pipeline import make_pipeline

         model = make_pipeline(TfidfVectorizer(), MultinomialNB())
```

通过这个管道，我们可以将模型应用于训练数据，并预测测试数据的标签：

```
In [11]: model.fit(train.data, train.target)
         labels = model.predict(test.data)
```

现在我们已经预测了测试数据的标签，可以评估它们以了解估计器的性能。例如，让我们查看测试数据真实标签与预测标签之间的混淆矩阵（见图41-4）。

```
In [12]: from sklearn.metrics import confusion_matrix
         mat = confusion_matrix(test.target, labels)
         sns.heatmap(mat.T, square=True, annot=True, fmt='d', cbar=False,
                     xticklabels=train.target_names, yticklabels=train.target_names,
                     cmap='Blues')
         plt.xlabel('true label')
         plt.ylabel('predicted label');
```

显然，即使这个非常简单的分类器也能成功区分太空讨论和计算机讨论，但它在宗教讨论和基督教讨论之间会感到困惑。这或许在预料之中！

这里很酷的是，我们现在有了工具来确定*任何*字符串的类别，使用这个管道的predict方法。这是一个返回单个字符串预测结果的实用函数：

```
In [13]: def predict_category(s, train=train, model=model):
             pred = model.predict([s])
             return train.target_names[pred[0]]
```

让我们试一试：

```
In [14]: predict_category('sending a payload to the ISS')
Out[14]: 'sci.space'

In [15]: predict_category('discussing the existence of God')
Out[15]: 'soc.religion.christian'

In [16]: predict_category('determining the screen resolution')
Out[16]: 'comp.graphics'
```

### 何时使用朴素贝叶斯

由于朴素贝叶斯分类器对数据做出了如此严格的假设，它们通常不会像更复杂的模型那样表现良好。话虽如此，它们有几个优点：

-   训练和预测速度都很快。
-   提供直接的概率预测。
-   通常易于解释。
-   可调参数很少（如果有的话）。

这些优点意味着朴素贝叶斯分类器通常是一个很好的初始基线分类选择。如果它表现得当，那么恭喜你：你为你的问题找到了一个非常快速、非常易于解释的分类器。如果它表现不佳，那么你可以开始探索更复杂的模型，并对其应有的性能水平有一些基线知识。

朴素贝叶斯分类器在以下情况下往往表现得特别好：

-   当朴素假设确实与数据匹配时（在实践中非常罕见）
-   对于类别区分度非常高的情况，此时模型复杂度不那么重要
-   对于非常高维的数据，此时模型复杂度不那么重要

最后两点看似不同，但实际上相关：随着数据集维度的增长，任何两个点被发现彼此接近的可能性大大降低（毕竟，它们必须在*每一个维度*上都接近，才能整体上接近）。这意味着，假设新维度确实增加了信息，高维中的聚类平均而言比低维中的聚类分离得更开。因此，像这里讨论的简单分类器，随着维度的增长，往往表现得与更复杂的分类器一样好或更好：一旦你有足够的数据，即使是一个简单的模型也可以非常强大。

## 第42章
深入探讨：线性回归

正如朴素贝叶斯（在第41章讨论过）是分类任务的一个良好起点，线性回归模型是回归任务的一个良好起点。这类模型很受欢迎，因为它们可以快速拟合，并且易于解释。你已经熟悉最简单的线性回归模型形式（即，将一条直线拟合到二维数据），但这些模型可以扩展以建模更复杂的数据行为。

在本章中，我们将首先快速回顾这个著名问题背后的数学原理，然后看看如何将线性模型推广以解释数据中更复杂的模式。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

#### 简单线性回归

我们将从最熟悉的线性回归开始，即用一条直线拟合数据。直线拟合是一种形式如下的模型：

$y = ax + b$

其中 $a$ 通常被称为*斜率*，$b$ 通常被称为*截距*。
考虑以下数据，它们分散在一条斜率为2、截距为-5的直线周围（见图42-1）。

```
In [2]: rng = np.random.RandomState(1)
        x = 10 * rng.rand(50)
        y = 2 * x - 5 + rng.randn(50)
        plt.scatter(x, y);
```

我们可以使用Scikit-Learn的LinearRegression估计器来拟合这些数据并构建最佳拟合线，如图42-2所示。

```
In [3]: from sklearn.linear_model import LinearRegression
        model = LinearRegression(fit_intercept=True)

        model.fit(x[:, np.newaxis], y)

        xfit = np.linspace(0, 10, 1000)
        yfit = model.predict(xfit[:, np.newaxis])

        plt.scatter(x, y)
        plt.plot(xfit, yfit);
```

数据的斜率和截距包含在模型的拟合参数中，在Scikit-Learn中，这些参数总是以尾随下划线标记。这里相关的参数是coef_和intercept_：

```
In [4]: print("Model slope:      ", model.coef_[0])
       print("Model intercept:", model.intercept_)
Out[4]: Model slope:      2.0272088103606953
        Model intercept: -4.998577085553204
```

我们看到结果与用于生成数据的值非常接近，正如我们所希望的那样。

然而，LinearRegression估计器的能力远不止于此——除了简单的直线拟合，它还可以处理形式如下的多维线性模型：

$$y = a_0 + a_1x_1 + a_2x_2 + \cdots$$

其中存在多个 $x$ 值。从几何上看，这类似于将一个平面拟合到三维空间中的点，或将一个超平面拟合到更高维空间中的点。

这种回归的多维性质使得它们更难以可视化，但我们可以通过构建一些示例数据，使用NumPy的矩阵乘法运算符来查看其中一个拟合的实际效果：

```
In [5]: rng = np.random.RandomState(1)
        X = 10 * rng.rand(100, 3)
        y = 0.5 + np.dot(X, [1.5, -2., 1.])

model.fit(X, y)
print(model.intercept_)
print(model.coef_)
Out[5]: 0.5000000000000001
       [ 1.5 -2.   1. ]
```

这里的 $y$ 数据是由三个随机 $x$ 值的线性组合构建的，而线性回归恢复了用于构建数据的系数。

通过这种方式，我们可以使用单个 `LinearRegression` 估计器将直线、平面或超平面拟合到我们的数据。这似乎仍然局限于变量之间的严格线性关系，但事实证明我们也可以放宽这一点。

#### 基函数回归

你可以用来将线性回归适应变量之间非线性关系的一个技巧是根据*基函数*转换数据。我们之前在第39章和第40章使用的 `PolynomialRegression` 管道中见过一个版本。其思想是获取我们的多维线性模型：

$$y = a_0 + a_1x_1 + a_2x_2 + a_3x_3 + \cdots$$

并从我们的单维输入 $x$ 构建 $x_1, x_2, x_3$ 等。也就是说，我们让 $x_n = f_n(x)$，其中 $f_n()$ 是转换我们数据的某个函数。

例如，如果 $f_n(x) = x^n$，我们的模型就变成了多项式回归：

$$y = a_0 + a_1x + a_2x^2 + a_3x^3 + \cdots$$

注意这*仍然是一个线性模型*——线性指的是系数 $a_n$ 从不相互相乘或相除。我们实际上做的是将我们的一维 $x$ 值投影到更高的维度，以便线性拟合可以拟合 $x$ 和 $y$ 之间更复杂的关系。

#### 多项式基函数

这种多项式投影非常有用，以至于它被内置在Scikit-Learn中，使用 `PolynomialFeatures` 转换器：

```
In [6]: from sklearn.preprocessing import PolynomialFeatures
        x = np.array([2, 3, 4])
        poly = PolynomialFeatures(3, include_bias=False)
        poly.fit_transform(x[:, None])
Out[6]: array([[ 2.,  4.,  8.],
       [ 3.,  9., 27.],
       [ 4., 16., 64.]])
```

我们在这里看到，转换器已将我们的一维数组转换为三维数组，其中每一列包含指数化的值。然后，这个新的、更高维的数据表示可以被插入到线性回归中。

正如我们在第40章看到的，实现这一点最简洁的方法是使用管道。让我们用这种方式创建一个7次多项式模型：

```
In [7]: from sklearn.pipeline import make_pipeline
        poly_model = make_pipeline(PolynomialFeatures(7),
                                  LinearRegression())
```

有了这个转换，我们可以使用线性模型来拟合 $x$ 和 $y$ 之间更复杂的关系。例如，这是一个带噪声的正弦波（见图42-3）。

```
In [8]: rng = np.random.RandomState(1)
        x = 10 * rng.rand(50)
        y = np.sin(x) + 0.1 * rng.randn(50)

        poly_model.fit(x[:, np.newaxis], y)
        yfit = poly_model.predict(xfit[:, np.newaxis])

        plt.scatter(x, y)
        plt.plot(xfit, yfit);
```

我们的线性模型，通过使用七阶多项式基函数，可以为这些非线性数据提供出色的拟合！

### 高斯基函数

当然，其他基函数也是可能的。例如，一种有用的模式是拟合一个模型，它不是多项式基的和，而是高斯基的和。结果可能看起来像图42-4。

![](img/58a4eafa216fc6eb4342ecab236a2d16_449_0.png)

图中阴影区域是缩放后的基函数，当它们相加时，会重现穿过数据的平滑曲线。这些高斯基函数并非内置于Scikit-Learn中，但我们可以编写一个自定义转换器来创建它们，如这里所示并在图42-5中说明（Scikit-Learn转换器是作为Python类实现的；阅读Scikit-Learn的源代码是了解如何创建它们的好方法）：

```python
from sklearn.base import BaseEstimator, TransformerMixin

class GaussianFeatures(BaseEstimator, TransformerMixin):
    """Uniformly spaced Gaussian features for one-dimensional input"""

    def __init__(self, N, width_factor=2.0):
        self.N = N
        self.width_factor = width_factor

    @staticmethod
    def _gauss_basis(x, y, width, axis=None):
        arg = (x - y) / width
        return np.exp(-0.5 * np.sum(arg ** 2, axis))

    def fit(self, X, y=None):
        # create N centers spread along the data range
        self.centers_ = np.linspace(X.min(), X.max(), self.N)
        self.width_ = self.width_factor*(self.centers_[1]-self.centers_[0])
        return self

    def transform(self, X):
        return self._gauss_basis(X[:, :, np.newaxis], self.centers_,
                                self.width_, axis=1)

gauss_model = make_pipeline(GaussianFeatures(20),
                            LinearRegression())
gauss_model.fit(x[:, np.newaxis], y)
yfit = gauss_model.predict(xfit[:, np.newaxis])

plt.scatter(x, y)
plt.plot(xfit, yfit)
plt.xlim(0, 10);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_450_0.png)

我包含这个例子只是为了说明多项式基函数并没有什么神奇之处：如果你对数据的生成过程有某种直觉，认为某个基函数可能更合适，你就可以使用它。

### 正则化

将基函数引入我们的线性回归使模型更加灵活，但它也可能很快导致过拟合（请回顾第39章的讨论）。例如，图42-6显示了如果我们使用大量高斯基函数会发生什么：

```python
model = make_pipeline(GaussianFeatures(30),
                    LinearRegression())
model.fit(x[:, np.newaxis], y)

plt.scatter(x, y)
plt.plot(xfit, model.predict(xfit[:, np.newaxis]))

plt.xlim(0, 10)
plt.ylim(-1.5, 1.5);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_451_0.png)

图42-6. 一个过于复杂的基函数模型，对数据过拟合

当数据被投影到30维基上时，模型具有过大的灵活性，并在受数据约束的位置之间达到极端值。如果我们绘制高斯基函数系数与其位置的关系图，如图42-7所示，我们就能看出原因。

```python
def basis_plot(model, title=None):
    fig, ax = plt.subplots(2, sharex=True)
    model.fit(x[:, np.newaxis], y)
    ax[0].scatter(x, y)
    ax[0].plot(xfit, model.predict(xfit[:, np.newaxis]))
    ax[0].set(xlabel='x', ylabel='y', ylim=(-1.5, 1.5))

    if title:
        ax[0].set_title(title)

    ax[1].plot(model.steps[0][1].centers_,
               model.steps[1][1].coef_)
    ax[1].set(xlabel='basis location',
              ylabel='coefficient',
              xlim=(0, 10))

model = make_pipeline(GaussianFeatures(30), LinearRegression())
basis_plot(model)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_452_0.png)

图42-7. 过于复杂模型中高斯基函数的系数

该图的下图显示了每个位置基函数的振幅。这是基函数重叠时典型的过拟合行为：相邻基函数的系数激增并相互抵消。我们知道这种行为是有问题的，如果我们能通过惩罚模型参数的大值来明确限制这种尖峰，那就太好了。这种惩罚被称为*正则化*，有多种形式。

### 岭回归（L₂正则化）

最常见的正则化形式是*岭回归*或*L₂正则化*（有时也称为*Tikhonov正则化*）。它通过对模型系数$\theta_n$的平方和（2-范数）进行惩罚来实现。在这种情况下，模型拟合的惩罚项将是：

$$P = \alpha \sum_{n=1}^{N} \theta_n^2$$

其中$\alpha$是一个控制惩罚强度的自由参数。这种惩罚模型在Scikit-Learn中通过Ridge估计器内置（见图42-8）。

```python
from sklearn.linear_model import Ridge
model = make_pipeline(GaussianFeatures(30), Ridge(alpha=0.1))
basis_plot(model, title='Ridge Regression')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_453_0.png)

图42-8. 应用于过于复杂模型的岭（$L_2$）正则化（与图42-7比较）

$\alpha$参数本质上是一个控制最终模型复杂度的旋钮。在极限$\alpha \rightarrow 0$时，我们恢复标准的线性回归结果；在极限$\alpha \rightarrow \infty$时，所有模型响应都将被抑制。岭回归的一个特别优势是它可以非常高效地计算——计算成本几乎不比原始线性回归模型高。

### Lasso回归（L₁正则化）

另一种常见的正则化类型是*Lasso回归*或$L_1$正则化，它涉及对回归系数的绝对值和（1-范数）进行惩罚：

$$P = \alpha \sum_{n=1}^{N} |\theta_n|$$

尽管这在概念上与岭回归非常相似，但结果可能出人意料地不同。例如，由于其构造，Lasso回归倾向于在可能的情况下选择*稀疏模型*：也就是说，它优先将许多模型系数设置为恰好为零。

如果我们使用$L_1$归一化系数重复前面的例子，我们就能看到这种行为（见图42-9）。

```python
from sklearn.linear_model import Lasso
model = make_pipeline(GaussianFeatures(30),
                    Lasso(alpha=0.001, max_iter=2000))
basis_plot(model, title='Lasso Regression')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_454_0.png)

图42-9. 应用于过于复杂模型的Lasso（$L_1$）正则化（与图42-8比较）

使用Lasso回归惩罚，大多数系数恰好为零，函数行为由可用基函数的一小部分子集建模。与岭正则化一样，$\alpha$参数调整惩罚的强度，应通过例如交叉验证来确定（请回顾第39章的讨论）。

### 示例：预测自行车流量

作为一个例子，让我们看看是否可以根据天气、季节和其他因素来预测西雅图弗里蒙特大桥上的自行车出行次数。我们已经在第23章中看到了这些数据，但在这里，我们将自行车数据与另一个数据集结合起来，试图确定天气和季节因素——温度、降水量和日照时间——在多大程度上影响该走廊的自行车交通量。幸运的是，美国国家海洋和大气管理局（NOAA）提供了其每日气象站数据——我使用的是站点ID USW00024233——我们可以轻松地使用Pandas连接这两个数据源。我们将执行一个简单的线性回归，将天气和其他信息与自行车计数联系起来，以估计这些参数中任何一个的变化如何影响给定日期的骑行者数量。

特别地，这是一个展示如何在统计建模框架中使用Scikit-Learn工具的示例，该框架假设模型参数具有可解释的意义。如前所述，这在机器学习中并非标准方法，但某些模型确实可以进行此类解释。

让我们首先加载两个数据集，并按日期索引：

```python
# url = 'https://raw.githubusercontent.com/jakevdp/bicycle-data/main'
# !curl -O {url}/FremontBridge.csv
# !curl -O {url}/SeattleWeather.csv

import pandas as pd
counts = pd.read_csv('FremontBridge.csv',
                    index_col='Date', parse_dates=True)
weather = pd.read_csv('SeattleWeather.csv',
                    index_col='DATE', parse_dates=True)
```

为简化起见，我们只查看2020年之前的数据，以避免COVID-19大流行的影响，该疫情显著改变了西雅图的通勤模式：

```python
counts = counts[counts.index < "2020-01-01"]
weather = weather[weather.index < "2020-01-01"]
```

接下来，我们将计算每日自行车总流量，并将其放入自己的DataFrame中：

```python
daily = counts.resample('d').sum()
daily['Total'] = daily.sum(axis=1)
daily = daily[['Total']] # 移除其他列
```

我们之前看到，使用模式通常因日而异。我们通过添加表示星期几的二进制列来考虑这一点：

```python
days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
for i in range(7):
    daily[days[i]] = (daily.index.dayofweek == i).astype(float)
```

同样，我们可能预期骑行者在节假日的行为会有所不同；我们也添加一个指示符：

```python
from pandas.tseries.holiday import USFederalHolidayCalendar
cal = USFederalHolidayCalendar()
holidays = cal.holidays('2012', '2020')
daily = daily.join(pd.Series(1, index=holidays, name='holiday'))
daily['holiday'].fillna(0, inplace=True)
```

我们还可能怀疑日照时长会影响骑行人数。让我们使用标准的天文计算来添加此信息（参见图42-10）。

```python
def hours_of_daylight(date, axis=23.44, latitude=47.61):
    """计算给定日期的日照时长"""
    days = (date - pd.datetime(2000, 12, 21)).days
    m = (1. - np.tan(np.radians(latitude))
         * np.tan(np.radians(axis)) * np.cos(days * 2 * np.pi / 365.25)))
    return 24. * np.degrees(np.arccos(1 - np.clip(m, 0, 2))) / 180.

daily['daylight_hrs'] = list(map(hours_of_daylight, daily.index))
daily[['daylight_hrs']].plot()
plt.ylim(8, 17)
```

![西雅图日照时长可视化](img/58a4eafa216fc6eb4342ecab236a2d16_456_0.png)

图42-10. 西雅图日照时长可视化

我们还可以将平均温度和总降水量添加到数据中。除了以英寸为单位的降水量，我们还添加一个标志，表示某天是否干燥（降水量为零）：

```python
weather['Temp (F)'] = 0.5 * (weather['TMIN'] + weather['TMAX'])
weather['Rainfall (in)'] = weather['PRCP']
weather['dry day'] = (weather['PRCP'] == 0).astype(int)

daily = daily.join(weather[['Rainfall (in)', 'Temp (F)', 'dry day']])
```

最后，让我们添加一个从第1天开始递增的计数器，以衡量过去了多少年。这将使我们能够衡量每日过桥人数的任何年度增减：

```python
daily['annual'] = (daily.index - daily.index[0]).days / 365.
```

现在数据已整理完毕，我们可以查看一下：

```python
daily.head()
```

| 日期       | 总计  | 周一 | 周二 | 周三 | 周四 | 周五 | 周六 | 周日 | 节假日 | 日照时长 | 降水量 (英寸) | 温度 (华氏度) | 干燥日 | 年度   |
|------------|--------|-----|-----|-----|-----|-----|-----|-----|---------|--------------|---------------|----------|---------|----------|
| 2012-10-03 | 14084.0| 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0     | 11.277359    | 0.0           | 56.0     | 1       | 0.000000 |
| 2012-10-04 | 13900.0| 0.0 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 | 0.0     | 11.219142    | 0.0           | 56.5     | 1       | 0.002740 |
| 2012-10-05 | 12592.0| 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0     | 11.161038    | 0.0           | 59.5     | 1       | 0.005479 |
| 2012-10-06 | 8024.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 0.0 | 0.0     | 11.103056    | 0.0           | 60.5     | 1       | 0.008219 |
| 2012-10-07 | 8568.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 | 0.0     | 11.045208    | 0.0           | 60.5     | 1       | 0.010959 |

有了这些，我们可以选择要使用的列，并将线性回归模型拟合到我们的数据上。我们将设置 `fit_intercept=False`，因为每日标志本质上充当了各自日期的截距：

```python
# 删除任何包含空值的行
daily.dropna(axis=0, how='any', inplace=True)

column_names = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun',
                'holiday', 'daylight_hrs', 'Rainfall (in)',
                'dry day', 'Temp (F)', 'annual']
X = daily[column_names]
y = daily['Total']

model = LinearRegression(fit_intercept=False)
model.fit(X, y)
daily['predicted'] = model.predict(X)
```

最后，我们可以直观地比较总流量和预测流量（参见图42-11）。

```python
daily[['Total', 'predicted']].plot(alpha=0.5);
```

![我们模型对自行车流量的预测](img/58a4eafa216fc6eb4342ecab236a2d16_458_0.png)

图42-11. 我们模型对自行车流量的预测

从数据和模型预测并未完全吻合的事实来看，很明显我们遗漏了一些关键特征。要么我们的特征不完整（即，人们决定是否骑车上班不仅仅基于这些特征），要么存在一些我们未能考虑的非线性关系（例如，也许人们在高温和低温下骑行都较少）。尽管如此，我们的粗略近似足以给我们一些见解，我们可以查看线性模型的系数，以估计每个特征对每日自行车流量的贡献程度：

```python
params = pd.Series(model.coef_, index=X.columns)
params
```

```
Mon          -3309.953439
Tue          -2860.625060
Wed          -2962.889892
Thu          -3480.656444
Fri          -4836.064503
Sat         -10436.802843
Sun         -10795.195718
holiday      -5006.995232
daylight_hrs   409.146368
Rainfall (in) -2789.860745
dry day       2111.069565
Temp (F)       179.026296
annual         324.437749
dtype: float64
```

这些数字在没有不确定性度量的情况下很难解释。我们可以使用数据的自助重采样快速计算这些不确定性：

```python
from sklearn.utils import resample
np.random.seed(1)
err = np.std([model.fit(*resample(X, y)).coef_
             for i in range(1000)], 0)
```

估计了这些误差后，让我们再次查看结果：

```python
print(pd.DataFrame({'effect': params.round(0),
                   'uncertainty': err.round(0)}))
```

|            | 效应 | 不确定性 |
|------------|--------|-------------|
| 周一        | -3310.0| 265.0       |
| 周二        | -2861.0| 274.0       |
| 周三        | -2963.0| 268.0       |
| 周四        | -3481.0| 268.0       |
| 周五        | -4836.0| 261.0       |
| 周六        | -10437.0| 259.0      |
| 周日        | -10795.0| 267.0      |
| 节假日    | -5007.0| 401.0       |
| 日照时长| 409.0 | 26.0        |
| 降水量 (英寸)| -2790.0| 186.0     |
| 干燥日    | 2111.0 | 101.0       |
| 温度 (华氏度)   | 179.0  | 7.0         |
| 年度     | 324.0  | 22.0        |

这里的效应列，大致来说，显示了骑行者数量如何受相关特征变化的影响。例如，在星期几方面存在明显差异：周末的骑行者比工作日少数千人。我们还看到，每增加一小时日照，就有409 ± 26人选择骑行；温度每升高一华氏度，会鼓励179 ± 7人骑上自行车；一个干燥日意味着平均多2,111 ± 101名骑行者，而每英寸降雨会导致2,790 ± 186名骑行者选择其他交通方式。一旦考虑了所有这些效应，我们看到每年有324 ± 22名新的日常骑行者适度增长。

我们这个简单的模型几乎肯定遗漏了一些相关信息。例如，如前所述，非线性效应（例如降水*和*低温的共同影响）以及每个变量内的非线性趋势（例如在极冷和极热温度下不愿骑行）无法在简单的线性模型中体现。此外，我们丢弃了一些更细粒度的信息（例如雨天上午和下午的区别），并且忽略了日期之间的相关性（例如，一个下雨的星期二可能对星期三的数字产生影响，或者连续雨天后一个意外晴天的影响）。这些都是潜在有趣的效应，如果你愿意，现在你有工具可以开始探索它们了！

## 第43章
深入解析：支持向量机

支持向量机（SVM）是一类特别强大且灵活的监督算法，可用于分类和回归任务。本章我们将探讨支持向量机背后的原理及其在分类问题中的应用。

首先进行标准导入：

```
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        from scipy import stats
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_460_0.png)

全尺寸、全彩图表可在 [GitHub 补充材料](https://github.com) 中获取。

### 支持向量机的动机

在讨论贝叶斯分类（参见[第41章](https://example.com)）时，我们了解了一种简单的模型，它描述了每个基础类别的分布，并尝试用它来概率性地确定新数据点的标签。这是*生成式分类*的一个例子；而这里我们将考虑*判别式分类*。也就是说，我们不再对每个类别进行建模，而是直接寻找一条直线或曲线（在二维空间中）或一个流形（在多维空间中）来将不同类别分开。

举个简单的例子，考虑一个分类任务，其中两类点被很好地分隔开（见图43-1）。

```
In [2]: from sklearn.datasets import make_blobs
       X, y = make_blobs(n_samples=50, centers=2,
                         random_state=0, cluster_std=0.60)
       plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_461_0.png)

一个线性判别分类器会尝试画一条直线来分隔这两组数据，从而建立一个分类模型。对于像这里展示的二维数据，我们甚至可以手动完成这个任务。但我们立刻会发现一个问题：存在不止一条可能的分割线，它们都能完美地区分这两个类别！

我们可以画出其中一些线；图43-2展示了结果：

```
In [3]: xfit = np.linspace(-1, 3.5)
       plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
       plt.plot([0.6], [2.1], 'x', color='red', markeredgewidth=2, markersize=10)

       for m, b in [(1, 0.65), (0.5, 1.6), (-0.2, 2.9)]:
           plt.plot(xfit, m * xfit + b, '-k')

       plt.xlim(-1, 3.5);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_462_0.png)

图43-2. 为我们的数据找到的三个完美的线性判别分类器

这是三条*非常*不同的分割线，但它们都能完美地区分这些样本。根据你选择哪一条，一个新的数据点（例如，图中用“X”标记的那个）将被分配不同的标签！显然，我们“在类别之间画一条线”的简单直觉是不够的，我们需要更深入地思考。

### 支持向量机：最大化间隔

支持向量机提供了一种改进方法。其直觉是：与其在类别之间简单地画一条零宽度的线，我们可以在每条线周围画一个具有一定宽度的*间隔*，直到最近的点。图43-3展示了这可能是什么样子。

```
In [4]: xfit = np.linspace(-1, 3.5)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')

        for m, b, d in [(1, 0.65, 0.33), (0.5, 1.6, 0.55), (-0.2, 2.9, 0.2)]:
            yfit = m * xfit + b
            plt.plot(xfit, yfit, '-k')
            plt.fill_between(xfit, yfit - d, yfit + d, edgecolor='none',
                             color='lightgray', alpha=0.5)

        plt.xlim(-1, 3.5);
```

我们将选择最大化这个间隔的线作为最优模型。

![](img/58a4eafa216fc6eb4342ecab236a2d16_463_0.png)

图43-3. 判别分类器中“间隔”的可视化

### 拟合支持向量机

让我们看看对这个数据进行实际拟合的结果：我们将使用 Scikit-Learn 的支持向量分类器（SVC）来训练一个 SVM 模型。目前，我们将使用线性核并将参数 C 设置为一个非常大的数值（我们稍后会更深入地讨论这些参数的含义）：

```
In [5]: from sklearn.svm import SVC # "Support vector classifier"
        model = SVC(kernel='linear', C=1E10)
        model.fit(X, y)
Out[5]: SVC(C=10000000000.0, kernel='linear')
```

为了更好地可视化这里发生的情况，让我们创建一个快速便捷的函数来为我们绘制 SVM 决策边界（图43-4）。

```
In [6]: def plot_svc_decision_function(model, ax=None, plot_support=True):
        """Plot the decision function for a 2D SVC"""
        if ax is None:
            ax = plt.gca()
        xlim = ax.get_xlim()
        ylim = ax.get_ylim()
        
        # create grid to evaluate model
        x = np.linspace(xlim[0], xlim[1], 30)
        y = np.linspace(ylim[0], ylim[1], 30)
        Y, X = np.meshgrid(y, x)
        xy = np.vstack([X.ravel(), Y.ravel()]).T
        P = model.decision_function(xy).reshape(X.shape)
        
        # plot decision boundary and margins
        ax.contour(X, Y, P, colors='k',
                   levels=[-1, 0, 1], alpha=0.5,
                   linestyles=['--', '-', '--'])

        # plot support vectors
        if plot_support:
            ax.scatter(model.support_vectors_[:, 0],
                       model.support_vectors_[:, 1],
                       s=300, linewidth=1, edgecolors='black',
                       facecolors='none');
        ax.set_xlim(xlim)
        ax.set_ylim(ylim)

In [7]: plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
        plot_svc_decision_function(model);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_464_0.png)

图43-4. 拟合到数据的支持向量机分类器，显示了间隔（虚线）和支持向量（圆圈）

这是最大化两组点之间间隔的分割线。注意，有几个训练点刚好接触到间隔：它们在图43-5中被圈出。这些点是这次拟合的关键元素；它们被称为*支持向量*，算法也因此得名。在 Scikit-Learn 中，这些点的标识存储在分类器的 `support_vectors_` 属性中：

```
In [8]: model.support_vectors_
Out[8]: array([[0.44359863, 3.11530945],
               [2.33812285, 3.43116792],
               [2.06156753, 1.96918596]])
```

这个分类器成功的关键在于，对于拟合，只有支持向量的位置是重要的；任何在正确一侧且离间隔更远的点都不会改变拟合结果。从技术上讲，这是因为这些点对用于拟合模型的损失函数没有贡献，所以只要它们不越过间隔，它们的位置和数量就不重要。

例如，如果我们绘制从该数据集的前60个点和前120个点学习到的模型（图43-5），我们就能看到这一点。

```
In [9]: def plot_svm(N=10, ax=None):
            X, y = make_blobs(n_samples=200, centers=2,
                              random_state=0, cluster_std=0.60)
            X = X[:N]
            y = y[:N]
            model = SVC(kernel='linear', C=1E10)
            model.fit(X, y)
            
            ax = ax or plt.gca()
            ax.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
            ax.set_xlim(-1, 4)
            ax.set_ylim(-1, 6)
            plot_svc_decision_function(model, ax)

        fig, ax = plt.subplots(1, 2, figsize=(16, 6))
        fig.subplots_adjust(left=0.0625, right=0.95, wspace=0.1)
        for axi, N in zip(ax, [60, 120]):
            plot_svm(N, axi)
            axi.set_title('N = {0}'.format(N))
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_465_0.png)

在左侧面板中，我们看到了60个训练点的模型和支持向量。在右侧面板中，我们将训练点的数量增加了一倍，但模型没有改变：左侧面板中的三个支持向量与右侧面板中的支持向量相同。这种对远处点具体行为的不敏感性是 SVM 模型的优势之一。

如果你正在实时运行这个笔记本，可以使用 IPython 的交互式小部件来交互式地查看 SVM 模型的这一特性：

```
In [10]: from ipywidgets import interact, fixed
        interact(plot_svm, N=(10, 200), ax=fixed(None));
Out[10]: interactive(children=(IntSlider(value=10, description='N', max=200, min=10),
        > Output()), _dom_classes=('widget-...
```

### 超越线性边界：核 SVM

SVM 变得相当强大的地方在于它与*核*的结合。我们之前在第 42 章的基函数回归中见过核的一个版本。在那里，我们将数据投影到由多项式和高斯基函数定义的更高维空间中，从而能够用线性分类器拟合非线性关系。

在 SVM 模型中，我们可以使用相同思想的一个版本。为了说明核的必要性，让我们看一些线性不可分的数据（图 43-6）。

```
In [11]: from sklearn.datasets import make_circles
        X, y = make_circles(100, factor=.1, noise=.1)

        clf = SVC(kernel='linear').fit(X, y)

        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
        plot_svc_decision_function(clf, plot_support=False);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_466_0.png)

很明显，没有任何线性判别能够*永远*分离这些数据。但我们可以从第 42 章的基函数回归中吸取教训，思考如何将数据投影到更高维度，使得线性分离器*能够*足够。例如，我们可以使用的一个简单投影是计算以中间簇为中心的*径向基函数*（RBF）：

```
In [12]: r = np.exp(-(X ** 2).sum(1))
```

我们可以使用三维图可视化这个额外的数据维度，如图 43-7 所示。

```
In [13]: from mpl_toolkits import mplot3d

ax = plt.subplot(projection='3d')
ax.scatter3D(X[:, 0], X[:, 1], r, c=y, s=50, cmap='autumn')
ax.view_init(elev=20, azim=30)
ax.set_xlabel('x')
ax.set_ylabel('y')
ax.set_zlabel('r');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_467_0.png)

我们可以看到，有了这个额外的维度，数据变得轻而易举地线性可分，只需在，比如说，r=0.7 处画一个分离平面即可。

在这种情况下，我们必须选择并仔细调整我们的投影：如果我们没有将径向基函数正确地居中，我们就不会看到如此清晰、线性可分的结果。一般来说，做出这种选择的需要是一个问题：我们希望能够以某种方式自动找到要使用的最佳基函数。

为此的一种策略是计算以数据集中*每个*点为中心的基函数，并让 SVM 算法筛选结果。这种类型的基函数变换被称为*核变换*，因为它基于每对点之间的相似性关系（或核）。

这种策略的一个潜在问题——将 $N$ 个点投影到 $N$ 维——是随着 $N$ 的增长，计算可能会变得非常密集。然而，由于一个称为*核技巧*的巧妙小过程，对核变换数据的拟合可以隐式完成——也就是说，无需构建核投影的完整 $N$ 维表示。这个核技巧内置于 SVM 中，是该方法如此强大的原因之一。

在 Scikit-Learn 中，我们可以通过简单地将线性核更改为 RBF 核来应用核化 SVM，使用 `kernel` 模型超参数：

```
In [14]: clf = SVC(kernel='rbf', C=1E6)
        clf.fit(X, y)
Out[14]: SVC(C=1000000.0)
```

让我们使用之前定义的函数来可视化拟合并识别支持向量（图 43-8）。

```
In [15]: plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
        plot_svc_decision_function(clf)
        plt.scatter(clf.support_vectors_[:, 0], clf.support_vectors_[:, 1],
                    s=300, lw=1, facecolors='none');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_468_0.png)

使用这个核化支持向量机，我们学习到了一个合适的非线性决策边界。这种核变换策略在机器学习中经常使用，将快速线性方法转变为快速非线性方法，特别是对于可以使用核技巧的模型。

### 调整 SVM：软化间隔

到目前为止，我们的讨论集中在非常干净的数据集上，其中存在完美的决策边界。但如果你的数据有一些重叠呢？例如，你可能有这样的数据（见图 43-9）。

```
In [16]: X, y = make_blobs(n_samples=100, centers=2,
                  random_state=0, cluster_std=1.2)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_469_0.png)

为了处理这种情况，SVM 实现有一个小的调整因子来“软化”间隔：也就是说，它允许一些点渗入间隔，如果这能带来更好的拟合。间隔的硬度由一个调整参数控制，通常称为 C。对于非常大的 C，间隔是硬的，点不能位于其中。对于较小的 C，间隔更软，可以增长以包含一些点。

图 43-10 中显示的图给出了 C 的变化如何通过软化间隔影响最终拟合的视觉图景：

```
In [17]: X, y = make_blobs(n_samples=100, centers=2,
                  random_state=0, cluster_std=0.8)

        fig, ax = plt.subplots(1, 2, figsize=(16, 6))
        fig.subplots_adjust(left=0.0625, right=0.95, wspace=0.1)

        for axi, C in zip(ax, [10.0, 0.1]):
            model = SVC(kernel='linear', C=C).fit(X, y)
            axi.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='autumn')
            plot_svc_decision_function(model, axi)
            axi.scatter(model.support_vectors_[:, 0],
                        model.support_vectors_[:, 1],
                        s=300, lw=1, facecolors='none');
            axi.set_title('C = {0:.1f}'.format(C), size=14)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_470_0.png)

C 的最佳值将取决于你的数据集，你应该使用交叉验证或类似程序来调整此参数（请参阅第 39 章）。

### 示例：人脸识别

作为支持向量机实际应用的一个例子，让我们看看人脸识别问题。我们将使用“野外标记人脸”数据集，该数据集包含数千张整理过的各种公众人物的照片。Scikit-Learn 内置了该数据集的获取器：

```
In [18]: from sklearn.datasets import fetch_lfw_people
         faces = fetch_lfw_people(min_faces_per_person=60)
         print(faces.target_names)
         print(faces.images.shape)
Out[18]: ['Ariel Sharon' 'Colin Powell' 'Donald Rumsfeld' 'George W Bush'
          'Gerhard Schroeder' 'Hugo Chavez' 'Junichiro Koizumi' 'Tony Blair']
         (1348, 62, 47)
```

让我们绘制其中一些人脸，看看我们正在处理什么（见图 43-11）。

```
In [19]: fig, ax = plt.subplots(3, 5, figsize=(8, 6))
         for i, axi in enumerate(ax.flat):
             axi.imshow(faces.images[i], cmap='bone')
             axi.set(xticks=[], yticks=[],
                     xlabel=faces.target_names[faces.target[i]])
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_471_0.png)

图 43-11. 来自“野外标记人脸”数据集的示例

每张图像包含 62 × 47，或大约 3,000 个像素。我们可以通过简单地使用每个像素值作为特征来继续，但通常使用某种预处理器来提取更有意义的特征更有效；在这里，我们将使用主成分分析（见第 45 章）来提取 150 个基本成分，以馈入我们的支持向量机分类器。我们可以通过将预处理器和分类器打包到单个管道中来最直接地做到这一点：

```
In [20]: from sklearn.svm import SVC
        from sklearn.decomposition import PCA
        from sklearn.pipeline import make_pipeline

        pca = PCA(n_components=150, whiten=True,
                  svd_solver='randomized', random_state=42)
        svc = SVC(kernel='rbf', class_weight='balanced')
        model = make_pipeline(pca, svc)
```

为了测试我们的分类器输出，我们将数据划分为训练集和测试集：

```
In [21]: from sklearn.model_selection import train_test_split
        Xtrain, Xtest, ytrain, ytest = train_test_split(faces.data, faces.target,
                                                        random_state=42)
```

最后，我们可以使用网格搜索交叉验证来探索参数组合。这里我们将调整C（控制间隔的硬度）和gamma（控制径向基函数核的大小），并确定最佳模型：

```
In [22]: from sklearn.model_selection import GridSearchCV
        param_grid = {'svc__C': [1, 5, 10, 50],
                     'svc__gamma': [0.0001, 0.0005, 0.001, 0.005]}
        grid = GridSearchCV(model, param_grid)

        %time grid.fit(Xtrain, ytrain)
        print(grid.best_params_)
Out[22]: CPU times: user 1min 19s, sys: 8.56 s, total: 1min 27s
        Wall time: 36.2 s
        {'svc__C': 10, 'svc__gamma': 0.001}
```

最优值落在我们网格的中间区域；如果它们落在边缘，我们会希望扩展网格以确保找到真正的最优解。

现在，使用这个经过交叉验证的模型，我们可以预测测试数据的标签，而模型之前尚未见过这些数据：

```
In [23]: model = grid.best_estimator_
        yfit = model.predict(Xtest)
```

让我们查看一些测试图像及其预测值（见图43-12）。

```
In [24]: fig, ax = plt.subplots(4, 6)
        for i, axi in enumerate(ax.flat):
            axi.imshow(Xtest[i].reshape(62, 47), cmap='bone')
            axi.set(xticks=[], yticks=[])
            axi.set_ylabel(faces.target_names[yfit[i]].split()[-1],
                           color='black' if yfit[i] == ytest[i] else 'red')
        fig.suptitle('Predicted Names; Incorrect Labels in Red', size=14);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_473_0.png)

图43-12. 我们模型预测的标签

在这个小样本中，我们的最优估计器只错误标记了一张人脸（底行的布什被错误标记为布莱尔）。我们可以使用分类报告来更好地了解估计器的性能，该报告逐标签列出了恢复统计信息：

```
In [25]: from sklearn.metrics import classification_report
         print(classification_report(ytest, yfit,
                                    target_names=faces.target_names))
Out[25]:              precision    recall  f1-score   support

      Ariel Sharon       0.65      0.73      0.69        15
      Colin Powell       0.80      0.87      0.83        68
Donald Rumsfeld       0.74      0.84      0.79        31
  George W Bush       0.92      0.83      0.88       126
Gerhard Schroeder       0.86      0.83      0.84        23
      Hugo Chavez       0.93      0.70      0.80        20
  Junichiro Koizumi       0.92      1.00      0.96        12
      Tony Blair       0.85      0.95      0.90        42

          accuracy                           0.85       337
         macro avg       0.83      0.84      0.84       337
      weighted avg       0.86      0.85      0.85       337
```

我们还可以显示这些类别之间的混淆矩阵（见图43-13）。

```
In [26]: from sklearn.metrics import confusion_matrix
        import seaborn as sns
        mat = confusion_matrix(ytest, yfit)
        sns.heatmap(mat.T, square=True, annot=True, fmt='d',
                    cbar=False, cmap='Blues',
                    xticklabels=faces.target_names,
                    yticklabels=faces.target_names)
        plt.xlabel('true label')
        plt.ylabel('predicted label');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_474_0.png)

图43-13. 人脸数据的混淆矩阵

这有助于我们了解哪些标签可能被估计器混淆。
对于真实世界的人脸识别任务，照片并非预先裁剪成整齐的网格，人脸分类方案的唯一区别在于特征选择：你需要使用更复杂的算法来找到人脸，并提取独立于像素化的特征。对于这类应用，一个不错的选择是利用OpenCV，它除了其他功能外，还包含了针对通用图像和特定人脸的最先进特征提取工具的预训练实现。

### 总结

这是对支持向量机背后原理的简要直观介绍。这些模型是一种强大的分类方法，原因如下：

- 它们对相对较少的支持向量的依赖意味着它们紧凑且占用内存很少。
- 一旦模型训练完成，预测阶段非常快。
- 因为它们只受间隔附近点的影响，所以它们在高维数据上表现良好——甚至对于维度多于样本的数据也是如此，这对其他算法来说是一个挑战。
- 它们与核方法的集成使其非常通用，能够适应多种类型的数据。

然而，SVM也有一些缺点：

- 随着样本数量$N$的增加，其计算复杂度最坏情况下为$\mathcal{O}[N^3]$，对于高效实现则为$\mathcal{O}[N^2]$。对于大量的训练样本，这种计算成本可能是难以承受的。
- 结果强烈依赖于软化参数C的合适选择。这必须通过交叉验证仔细选择，随着数据集规模的增长，这可能代价高昂。
- 结果没有直接的概率解释。这可以通过内部交叉验证来估计（参见SVC的概率参数），但这种额外的估计代价高昂。

考虑到这些特点，我通常只在其他更简单、更快、调优需求更少的方法被证明不足以满足我的需求时才转向SVM。然而，如果你有足够的CPU周期来训练和交叉验证数据上的SVM，该方法可以带来出色的结果。

## 第44章

### 深入：决策树与随机森林

之前我们已经深入探讨了一个简单的生成式分类器（朴素贝叶斯；见第41章）和一个强大的判别式分类器（支持向量机；见第43章）。这里我们将看看另一个强大的算法：一种称为*随机森林*的非参数算法。随机森林是*集成*方法的一个例子，这意味着它依赖于聚合一组更简单估计器的结果。这种集成方法的一个有点令人惊讶的结果是，整体可以大于部分之和：也就是说，多个估计器的多数投票的预测准确性最终可能比任何单个进行投票的估计器都要好！我们将在接下来的章节中看到这方面的例子。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

### 随机森林的动机：决策树

随机森林是基于决策树构建的集成学习器的一个例子。因此，我们将首先讨论决策树本身。

决策树是分类或标记对象的极其直观的方式：你只需问一系列旨在确定分类的问题。例如，如果你想构建一个决策树来分类徒步时遇到的动物，你可能会构建如图44-1所示的树。

![](img/58a4eafa216fc6eb4342ecab236a2d16_477_0.png)

图44-1. 二元决策树的一个例子¹

二元分割使其非常高效：在构建良好的树中，每个问题将选项数量大约减半，即使在大量类别中也能快速缩小选项范围。当然，诀窍在于决定在每一步问什么问题。在决策树的机器学习实现中，问题通常采用数据中轴对齐分割的形式：也就是说，树中的每个节点使用一个特征中的截止值将数据分成两组。现在让我们看一个这样的例子。

### 创建决策树

考虑以下二维数据，它具有四个类别标签之一（见图44-2）。

```
python
In [2]: from sklearn.datasets import make_blobs

        X, y = make_blobs(n_samples=300, centers=4,
                          random_state=0, cluster_std=1.0)
        plt.scatter(X[:, 0], X[:, 1], c=y, s=50, cmap='rainbow');
```

### 决策树与过拟合

这种过拟合现象是决策树的一个普遍特性：很容易让树生长得过深，从而去拟合特定数据的细节，而非其来源分布的整体特性。另一种观察这种过拟合的方法是查看在不同数据子集上训练的模型——例如，在图44-5中，我们训练了两个不同的树，每个树使用原始数据的一半。

很明显，在某些地方，两棵树产生了一致的结果（例如，在四个角落），而在其他地方，两棵树给出了非常不同的分类（例如，在任意两个簇之间的区域）。关键的观察是，不一致性往往发生在分类不太确定的地方，因此，通过利用*这两棵*树的信息，我们或许能得到更好的结果！

> 3 生成此图的代码可在在线附录中找到。

如果你正在实时运行此笔记本，以下函数将允许你交互式地显示在数据随机子集上训练的树的拟合情况：

```
In [7]: # helpers_05_08 可在在线附录中找到
        import helpers_05_08
        helpers_05_08.randomized_tree_interactive(X, y)
Out[7]: interactive(children=(Dropdown(description='random_state', options=(0, 100),
        > value=0), Output()), _dom_classes...
```

正如利用两棵树的信息可以改善我们的结果一样，我们或许可以预期，利用许多棵树的信息会进一步改善我们的结果。

### 估计器的集成：随机森林

这种理念——多个过拟合的估计器可以被组合起来以减少这种过拟合的影响——是一种称为*装袋*的集成方法的基础。装袋利用了一个并行估计器的集成（或许可以想象成一个“抓袋”），每个估计器都对数据过拟合，然后对结果取平均以找到更好的分类。一个随机决策树的集成被称为*随机森林*。

这种类型的装袋分类可以使用Scikit-Learn的`BaggingClassifier`元估计器手动完成，如下所示（见图44-6）。

```
In [8]: from sklearn.tree import DecisionTreeClassifier
        from sklearn.ensemble import BaggingClassifier

        tree = DecisionTreeClassifier()
        bag = BaggingClassifier(tree, n_estimators=100, max_samples=0.8,
                                random_state=1)

        bag.fit(X, y)
        visualize_classifier(bag, X, y)
```

在这个例子中，我们通过使用80%训练点的随机子集来拟合每个估计器，从而对数据进行了随机化。在实践中，决策树通过在选择分裂方式时注入一些随机性来更有效地随机化：这样每次拟合都使用了所有数据，但拟合结果仍然具有所需的随机性。例如，在确定按哪个特征进行分裂时，随机化的树可能会从排名前几的特征中选择。你可以在[Scikit-Learn文档](https://scikit-learn.org/stable/modules/ensemble.html)及其参考文献中阅读更多关于这些随机化策略的技术细节。

在Scikit-Learn中，这种优化的随机决策树集成在RandomForestClassifier估计器中实现，它会自动处理所有的随机化。你只需要选择估计器的数量，它就会非常快速地——如果需要，可以并行地——拟合树的集成（见图44-7）。

```
In [9]: from sklearn.ensemble import RandomForestClassifier

        model = RandomForestClassifier(n_estimators=100, random_state=0)
        visualize_classifier(model, X, y);
```

我们看到，通过对一百个随机扰动的模型取平均，我们最终得到一个整体模型，它更接近我们对参数空间应如何划分的直觉。

### 随机森林回归

在上一节中，我们在分类的背景下考虑了随机森林。随机森林也可以用于回归问题（即，处理连续变量而非分类变量）。为此使用的估计器是RandomForestRegressor，其语法与我们之前看到的非常相似。

考虑以下数据，它来自快速和慢速振荡的组合（见图44-8）。

```
In [10]: rng = np.random.RandomState(42)
         x = 10 * rng.rand(200)

         def model(x, sigma=0.3):
             fast_oscillation = np.sin(5 * x)
             slow_oscillation = np.sin(0.5 * x)
             noise = sigma * rng.randn(len(x))

             return slow_oscillation + fast_oscillation + noise

         y = model(x)
         plt.errorbar(x, y, 0.3, fmt='o');
```

使用随机森林回归器，我们可以找到最佳拟合曲线（图44-9）。

### 示例：用于数字分类的随机森林

在第38章中，我们通过一个使用Scikit-Learn内置数字数据集的例子进行了讲解。让我们再次使用它，来看看随机森林分类器在此场景下如何应用：

```python
In [12]: from sklearn.datasets import load_digits
        digits = load_digits()
        digits.keys()
Out[12]: dict_keys(['data', 'target', 'frame', 'feature_names', 'target_names',
        > 'images', 'DESCR'])
```

为了提醒我们正在处理什么，我们将可视化前几个数据点（见图44-10）。

```python
In [13]: # set up the figure
    fig = plt.figure(figsize=(6, 6))  # figure size in inches
    fig.subplots_adjust(left=0, right=1, bottom=0, top=1,
                        hspace=0.05, wspace=0.05)

    # plot the digits: each image is 8x8 pixels
    for i in range(64):
        ax = fig.add_subplot(8, 8, i + 1, xticks=[], yticks=[])
        ax.imshow(digits.images[i], cmap=plt.cm.binary, interpolation='nearest')
        
        # label the image with the target value
        ax.text(0, 7, str(digits.target[i]))
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_485_0.png)

图44-10. 数字数据的表示

我们可以使用随机森林对数字进行分类，如下所示：

```python
In [14]: from sklearn.model_selection import train_test_split

        Xtrain, Xtest, ytrain, ytest = train_test_split(digits.data, digits.target,
                                                        random_state=0)
        model = RandomForestClassifier(n_estimators=1000)
        model.fit(Xtrain, ytrain)
        ypred = model.predict(Xtest)
```

让我们看看这个分类器的分类报告：

```python
In [15]: from sklearn import metrics
        print(metrics.classification_report(ypred, ytest))
```

```
Out[15]:              precision    recall  f1-score   support

           0       1.00      0.97      0.99        38
           1       0.98      0.98      0.98        43
           2       0.95      1.00      0.98        42
           3       0.98      0.96      0.97        46
           4       0.97      1.00      0.99        37
           5       0.98      0.96      0.97        49
           6       1.00      1.00      1.00        52
           7       1.00      0.96      0.98        50
           8       0.94      0.98      0.96        46
           9       0.98      0.98      0.98        47

    accuracy                           0.98       450
   macro avg       0.98      0.98      0.98       450
weighted avg       0.98      0.98      0.98       450
```

为了更全面地展示，我们绘制混淆矩阵（见图44-11）。

```python
In [16]: from sklearn.metrics import confusion_matrix
        import seaborn as sns
        mat = confusion_matrix(ytest, ypred)
        sns.heatmap(mat.T, square=True, annot=True, fmt='d',
                    cbar=False, cmap='Blues')
        plt.xlabel('true label')
        plt.ylabel('predicted label');
```

我们发现，一个简单的、未经调优的随机森林就能对数字数据进行相当准确的分类。

![](img/58a4eafa216fc6eb4342ecab236a2d16_487_0.png)

图44-11. 使用随机森林进行数字分类的混淆矩阵

### 总结

本章简要介绍了集成估计器的概念，特别是随机森林，它是一种由随机化决策树组成的集成方法。随机森林是一种强大的方法，具有以下几个优点：

-   训练和预测都非常快，这得益于底层决策树的简单性。此外，由于各个树是完全独立的实体，这两个任务都可以直接并行化。
-   多棵树允许进行概率分类：估计器之间的多数投票给出了概率估计（在Scikit-Learn中可通过`predict_proba`方法访问）。
-   非参数模型极其灵活，因此可以在其他估计器欠拟合的任务上表现良好。

随机森林的一个主要缺点是结果不易解释：也就是说，如果你想得出关于分类模型*意义*的结论，随机森林可能不是最佳选择。

## 第45章

### 深入：主成分分析

到目前为止，我们一直在深入研究监督学习估计器：那些基于带标签的训练数据预测标签的估计器。现在我们开始研究几种无监督估计器，它们可以在不参考任何已知标签的情况下，突出数据的有趣方面。

在本章中，我们将探讨可能是应用最广泛的无监督算法之一——主成分分析（PCA）。PCA本质上是一种降维算法，但它也可以作为可视化、噪声过滤、特征提取和工程等的有用工具。在对PCA算法进行简要的概念性讨论之后，我们将探索几个此类进一步应用的例子。

我们从标准导入开始：

```python
In [1]: %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
```

### 介绍主成分分析

主成分分析是一种快速灵活的无监督数据降维方法，我们在第38章中曾简要见过。通过观察一个二维数据集，最容易可视化其行为。考虑这200个点（见图45-1）。

```python
In [2]: rng = np.random.RandomState(1)
        X = np.dot(rng.rand(2, 2), rng.randn(2, 200)).T
        plt.scatter(X[:, 0], X[:, 1])
        plt.axis('equal');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_489_0.png)

图45-1. 用于演示PCA的数据

肉眼可见，$x$和$y$变量之间存在近乎线性的关系。这让我们想起在第42章中探索的线性回归数据，但这里的问题设置略有不同：无监督学习问题不是试图从$x$值*预测*$y$值，而是试图学习$x$和$y$值之间的*关系*。

在主成分分析中，这种关系通过找到数据中的*主轴*列表，并使用这些轴来描述数据集来量化。使用Scikit-Learn的PCA估计器，我们可以如下计算：

```python
In [3]: from sklearn.decomposition import PCA
      pca = PCA(n_components=2)
      pca.fit(X)
Out[3]: PCA(n_components=2)
```

拟合从数据中学习了一些量，最重要的是成分和解释方差：

```python
In [4]: print(pca.components_)
Out[4]: [[-0.94446029 -0.32862557]
        [-0.32862557  0.94446029]]

In [5]: print(pca.explained_variance_)
Out[5]: [0.7625315 0.0184779]
```

为了理解这些数字的含义，让我们将它们可视化为输入数据上的向量，使用成分定义向量的方向，使用解释方差定义向量的平方长度（见图45-2）。

```python
In [6]: def draw_vector(v0, v1, ax=None):
        ax = ax or plt.gca()
        arrowprops=dict(arrowstyle='->', linewidth=2,
                        shrinkA=0, shrinkB=0)
        ax.annotate('', v1, v0, arrowprops=arrowprops)

# plot data
plt.scatter(X[:, 0], X[:, 1], alpha=0.2)
for length, vector in zip(pca.explained_variance_, pca.components_):
    v = vector * 3 * np.sqrt(length)
    draw_vector(pca.mean_, pca.mean_ + v)
plt.axis('equal');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_490_0.png)

图45-2. 数据中主轴的可视化

这些向量代表数据的主轴，每个向量的长度表示该轴在描述数据分布时有多“重要”——更准确地说，它是数据投影到该轴上的方差的度量。每个数据点在主轴上的投影就是数据的主成分。

如果我们将这些主成分与原始数据并排绘制，我们会看到图45-3所示的图表。

### PCA 作为降维工具

使用 PCA 进行降维涉及将一个或多个最小的主成分置零，从而得到一个保留最大数据方差的低维数据投影。

以下是使用 PCA 作为降维变换的示例：

```
In [7]: pca = PCA(n_components=1)
        pca.fit(X)
        X_pca = pca.transform(X)
        print("original shape:   ", X.shape)
        print("transformed shape:", X_pca.shape)
Out[7]: original shape:    (200, 2)
        transformed shape: (200, 1)
```

变换后的数据已降至单一维度。为了理解这种降维的效果，我们可以对这个降维后的数据执行逆变换，并将其与原始数据一起绘制出来（见图 45-4）。

```
In [8]: X_new = pca.inverse_transform(X_pca)
        plt.scatter(X[:, 0], X[:, 1], alpha=0.2)
        plt.scatter(X_new[:, 0], X_new[:, 1], alpha=0.8)
        plt.axis('equal');
```

图 45-4. PCA 降维的可视化

浅色点是原始数据，而深色点是投影后的版本。这清楚地说明了 PCA 降维的含义：沿着最不重要的主轴或主轴们的信息被移除，只保留数据中方差最高的成分。被剔除的方差比例（与上图中点围绕直线分布的离散程度成正比）大致衡量了在此次降维中丢弃了多少“信息”。

这个降维后的数据集在某种意义上“足够好”地编码了点之间最重要的关系：尽管数据特征的数量减少了 50%，但数据点之间的整体关系大部分得以保留。

### PCA 用于可视化：手写数字

降维的效用在仅二维时可能不完全明显，但在观察高维数据时就变得清晰了。为了说明这一点，让我们快速看一下 PCA 在第 44 章中处理过的数字数据集上的应用。

我们将从加载数据开始：

```
In [9]: from sklearn.datasets import load_digits
        digits = load_digits()
        digits.data.shape
Out[9]: (1797, 64)
```

回顾一下，数字数据集由 8 × 8 像素的图像组成，这意味着它们是 64 维的。为了直观理解这些点之间的关系，我们可以使用 PCA 将它们投影到更易管理的维度数量上，比如两个维度：

```
In [10]: pca = PCA(2)  # project from 64 to 2 dimensions
        projected = pca.fit_transform(digits.data)
        print(digits.data.shape)
        print(projected.shape)
Out[10]: (1797, 64)
        (1797, 2)
```

我们现在可以绘制每个点的前两个主成分来了解数据，如图 45-5 所示。

```
In [11]: plt.scatter(projected[:, 0], projected[:, 1],
                c=digits.target, edgecolor='none', alpha=0.5,
                cmap=plt.cm.get_cmap('rainbow', 10))
        plt.xlabel('component 1')
        plt.ylabel('component 2')
        plt.colorbar();
```

回顾一下这些成分的含义：完整的数据是一个 64 维的点云，而这些点是每个数据点沿着方差最大方向的投影。本质上，我们找到了 64 维空间中的最佳拉伸和旋转，使我们能够在二维中看到数据的布局，并且我们是以无监督的方式完成的——也就是说，没有参考标签。

### 这些成分意味着什么？

我们可以更进一步，开始探究这些降维后的维度*意味着什么*。这种意义可以从基向量的组合角度来理解。例如，训练集中的每个图像由 64 个像素值的集合定义，我们将其称为向量 $x$：

$x = [x_1, x_2, x_3 \cdots x_{64}]$

一种思考方式是基于像素基。也就是说，为了构建图像，我们将向量的每个元素乘以其描述的像素，然后将结果相加以构建图像：

$\text{image}(x) = x_1 \cdot (\text{pixel 1}) + x_2 \cdot (\text{pixel 2}) + x_3 \cdot (\text{pixel 3}) \cdots x_{64} \cdot (\text{pixel 64})$

我们可能想象的一种降低此数据维度的方法是，将除少数几个基向量之外的所有基向量置零。例如，如果我们只使用前八个像素，我们得到数据的一个八维投影（图 45-6）。然而，它并不能很好地反映整个图像：我们丢弃了近 90% 的像素！

上面一行面板显示了单个像素，下面一行显示了这些像素对构建图像的累积贡献。仅使用八个像素基成分，我们只能构建 64 像素图像的一小部分。如果我们继续这个序列并使用所有 64 个像素，我们将恢复原始图像。

但逐像素表示并不是基的唯一选择。我们也可以使用其他基函数，每个基函数都包含每个像素的一些预定义贡献，并写成类似的形式：

$\text{image}(x) = \text{mean} + x_1 \cdot (\text{basis 1}) + x_2 \cdot (\text{basis 2}) + x_3 \cdot (\text{basis 3}) \cdots$

PCA 可以被视为一个选择最优基函数的过程，使得仅将它们的前几个相加就足以适当地重构数据集中的大部分元素。主成分作为我们数据的低维表示，仅仅是乘以该序列中每个元素的系数。图 45-7 展示了使用均值加上前八个 PCA 基函数重构相同数字的类似描述。

图 45-7. 通过丢弃最不重要的主成分实现的更精细的降维（与图 45-6 比较）

与像素基不同，PCA 基允许我们仅用一个均值加上八个成分就能恢复输入图像的显著特征！每个成分中每个像素的量，对应于我们二维示例中向量的方向。这就是 PCA 提供数据低维表示的意义：它发现了一组比输入数据的原生像素基更高效的基函数。

### 选择成分数量

在实践中使用 PCA 的一个关键部分是能够估计需要多少成分来描述数据。这可以通过查看累积解释方差比作为成分数量的函数来确定（见图 45-8）。

```
In [12]: pca = PCA().fit(digits.data)
        plt.plot(np.cumsum(pca.explained_variance_ratio_))
        plt.xlabel('number of components')
        plt.ylabel('cumulative explained variance');
```

这条曲线量化了前 N 个成分中包含的总 64 维方差的比例。例如，我们看到对于数字数据，前 10 个成分包含大约 75% 的方差，而你需要大约 50 个成分才能描述接近 100% 的方差。

![](img/58a4eafa216fc6eb4342ecab236a2d16_496_0.png)

图 45-8. 累积解释方差，用于衡量PCA保留数据内容的程度

这告诉我们，我们的二维投影丢失了大量信息（以解释方差衡量），并且我们需要大约20个主成分才能保留90%的方差。查看高维数据集的此类图表有助于理解其特征中存在的冗余程度。

### PCA作为噪声过滤器

PCA也可用作噪声数据的过滤方法。其思想是：任何方差远大于噪声影响的成分，受噪声的影响应该相对较小。因此，如果仅使用最大的主成分子集来重构数据，你应该会优先保留信号并丢弃噪声。

让我们看看在数字数据集上的效果。首先，我们将绘制几个无噪声的输入样本（图45-9）。

```python
In [13]: def plot_digits(data):
            fig, axes = plt.subplots(4, 10, figsize=(10, 4),
                                    subplot_kw={'xticks':[], 'yticks':[]},
                                    gridspec_kw=dict(hspace=0.1, wspace=0.1))
            for i, ax in enumerate(axes.flat):
                ax.imshow(data[i].reshape(8, 8),
                          cmap='binary', interpolation='nearest',
                          clim=(0, 16))
        plot_digits(digits.data)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_497_0.png)

图 45-9. 无噪声的数字

现在，让我们添加一些随机噪声来创建一个带噪声的数据集，并重新绘制它（图45-10）。

```python
In [14]: rng = np.random.default_rng(42)
        rng.normal(10, 2)
Out[14]: 10.609434159508863

In [15]: rng = np.random.default_rng(42)
        noisy = rng.normal(digits.data, 4)
        plot_digits(noisy)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_497_1.png)

图 45-10. 添加了高斯随机噪声的数字

可视化清晰地显示了这种随机噪声的存在。让我们在带噪声的数据上训练一个PCA模型，要求投影保留50%的方差：

```python
In [16]: pca = PCA(0.50).fit(noisy)
        pca.n_components_
Out[16]: 12
```

这里，50%的方差对应于12个主成分，而原始特征有64个。现在我们计算这些成分，然后使用逆变换来重构过滤后的数字；图45-11显示了结果。

```python
In [17]: components = pca.transform(noisy)
        filtered = pca.inverse_transform(components)
        plot_digits(filtered)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_498_0.png)

图 45-11. 使用PCA“去噪”后的数字

这种信号保留/噪声过滤的特性使得PCA成为一个非常有用的特征选择程序——例如，与其在非常高维的数据上训练分类器，不如在低维的主成分表示上训练分类器，这将自动过滤掉输入中的随机噪声。

### 示例：特征脸

之前我们探索了一个使用PCA投影作为特征选择器，结合支持向量机进行人脸识别的例子（见第43章）。这里我们将回顾并进一步探讨其中的一些细节。回想一下，我们使用的是通过Scikit-Learn提供的“野外标记人脸”数据集：

```python
In [18]: from sklearn.datasets import fetch_lfw_people
        faces = fetch_lfw_people(min_faces_per_person=60)
        print(faces.target_names)
        print(faces.images.shape)
Out[18]: ['Ariel Sharon' 'Colin Powell' 'Donald Rumsfeld' 'George W Bush'
          'Gerhard Schroeder' 'Hugo Chavez' 'Junichiro Koizumi' 'Tony Blair']
        (1348, 62, 47)
```

让我们看看跨越此数据集的主轴。由于这是一个大型数据集，我们将使用PCA估计器中的“随机”特征求解器：它使用一种随机方法来近似前N个主成分，比标准方法更快，但代价是损失一些精度。这种权衡对于高维数据（此处维度接近3000）很有用。我们将查看前150个成分：

```python
In [19]: pca = PCA(150, svd_solver='randomized', random_state=42)
        pca.fit(faces.data)
Out[19]: PCA(n_components=150, random_state=42, svd_solver='randomized')
```

在这种情况下，可视化与前几个主成分相关的图像会很有趣（这些成分在技术上称为*特征向量*，因此这类图像通常称为*特征脸*；如图45-12所示，它们听起来和看起来一样令人毛骨悚然）：

```python
In [20]: fig, axes = plt.subplots(3, 8, figsize=(9, 4),
                            subplot_kw={'xticks':[], 'yticks':[]},
                            gridspec_kw=dict(hspace=0.1, wspace=0.1))
        for i, ax in enumerate(axes.flat):
            ax.imshow(pca.components_[i].reshape(62, 47), cmap='bone')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_499_0.png)

结果非常有趣，让我们洞察到图像的变化方式：例如，前几个特征脸（从左上角开始）似乎与面部光照角度有关，而后面的主向量似乎捕捉到了某些特征，如眼睛、鼻子和嘴唇。让我们看看这些成分的累积方差，以了解投影保留了多少数据信息（见图45-13）。

```python
In [21]: plt.plot(np.cumsum(pca.explained_variance_ratio_))
        plt.xlabel('number of components')
        plt.ylabel('cumulative explained variance');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_500_0.png)

我们选择的150个成分仅占方差的90%多一点。这让我们相信，使用这150个成分，我们可以恢复数据的大部分本质特征。为了更具体地说明，我们可以将输入图像与从这150个成分重构的图像进行比较（见图45-14）。

```python
# 计算成分和投影后的人脸
pca = pca.fit(faces.data)
components = pca.transform(faces.data)
projected = pca.inverse_transform(components)
```

```python
# 绘制结果
fig, ax = plt.subplots(2, 10, figsize=(10, 2.5),
                      subplot_kw={'xticks':[], 'yticks':[]},
                      gridspec_kw=dict(hspace=0.1, wspace=0.1))
for i in range(10):
    ax[0, i].imshow(faces.data[i].reshape(62, 47), cmap='binary_r')
    ax[1, i].imshow(projected[i].reshape(62, 47), cmap='binary_r')

ax[0, 0].set_ylabel('full-dim\ninput')
ax[1, 0].set_ylabel('150-dim\nreconstruction');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_501_0.png)

图 45-14. LFW数据的150维PCA重构

这里顶行显示的是输入图像，而底行显示的是仅从约3000个初始特征中的150个重构的图像。这个可视化清楚地说明了为什么第43章中使用的PCA特征选择如此成功：尽管它将数据的维度降低了近20倍，但投影后的图像包含了足够的信息，我们可能通过肉眼就能识别出每张图像中的人物。这意味着我们的分类算法只需要在150维的数据上训练，而不是3000维的数据，这根据我们选择的特定算法，可以带来更高效的分类。

### 总结

在本章中，我们探讨了主成分分析在降维、高维数据可视化、噪声过滤以及高维数据特征选择中的应用。由于其多功能性和可解释性，PCA已被证明在各种背景和学科中都非常有效。对于任何高维数据集，我倾向于从PCA开始，以可视化点之间的关系（就像我们对数字数据所做的那样），理解数据中的主要方差（就像我们对特征脸所做的那样），并理解内在维度（通过绘制解释方差比）。当然，PCA并非对所有高维数据集都有用，但它提供了一条直接而有效的途径来洞察高维数据。

PCA的主要弱点是它往往受数据中异常值的影响很大。因此，已经开发了几种PCA的鲁棒变体，其中许多通过迭代丢弃被初始成分描述不佳的数据点来实现。Scikit-Learn在`sklearn.decomposition`子模块中包含了一些有趣的PCA变体；一个例子是`SparsePCA`，它引入了一个正则化项（见第42章），用于强制成分的稀疏性。

在接下来的章节中，我们将探讨其他基于PCA思想的无监督学习方法。

## 第46章

### 深入探讨：流形学习

在上一章中，我们了解了如何使用PCA进行降维，在保持数据点之间基本关系的同时减少数据集的特征数量。虽然PCA灵活、快速且易于解释，但当数据中存在*非线性*关系时，它的表现并不理想，我们稍后会看到一些例子。

为了解决这一缺陷，我们可以转向*流形学习算法*——一类无监督估计器，旨在将数据集描述为嵌入在高维空间中的低维流形。当你想到流形时，我建议想象一张纸：这是一个存在于我们熟悉的三维世界中的二维物体。

用流形学习的术语来说，你可以将这张纸视为嵌入在三维空间中的二维流形。在三维空间中旋转、重新定位或拉伸这张纸并不会改变其平坦的几何形状：此类操作类似于线性嵌入。如果你弯曲、卷曲或揉皱这张纸，它仍然是一个二维流形，但嵌入到三维空间的方式不再是线性的。流形学习算法旨在了解纸张的基本二维特性，即使它被扭曲以填充三维空间。

在这里，我们将研究多种流形方法，并深入探讨其中的一个子集：多维缩放（MDS）、局部线性嵌入（LLE）和等距映射（Isomap）。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

### 流形学习：“HELLO”

为了更清楚地说明这些概念，让我们首先生成一些二维数据，用于定义一个流形。以下是一个函数，用于创建形状为单词“HELLO”的数据：

```
In [2]: def make_hello(N=1000, rseed=42):
        # 创建一个带有“HELLO”文本的图形；保存为PNG
        fig, ax = plt.subplots(figsize=(4, 1))
        fig.subplots_adjust(left=0, right=1, bottom=0, top=1)
        ax.axis('off')
        ax.text(0.5, 0.4, 'HELLO', va='center', ha='center',
                weight='bold', size=85)
        fig.savefig('hello.png')
        plt.close(fig)

        # 打开此PNG并从中绘制随机点
        from matplotlib.image import imread
        data = imread('hello.png')[::-1, :, 0].T
        rng = np.random.RandomState(rseed)
        X = rng.rand(4 * N, 2)
        i, j = (X * data.shape).astype(int).T
        mask = (data[i, j] < 1)
        X = X[mask]
        X[:, 0] *= (data.shape[0] / data.shape[1])
        X = X[:N]
        return X[np.argsort(X[:, 0])]
```

让我们调用该函数并可视化生成的数据（图46-1）。

```
In [3]: X = make_hello(1000)
        colorize = dict(c=X[:, 0], cmap=plt.cm.get_cmap('rainbow', 5))
        plt.scatter(X[:, 0], X[:, 1], **colorize)
        plt.axis('equal');
```

输出是二维的，由以单词“HELLO”形状绘制的点组成。这种数据形式将帮助我们直观地看到这些算法的作用。

![](img/58a4eafa216fc6eb4342ecab236a2d16_504_0.png)

图46-1. 用于流形学习的数据

### 多维缩放

观察这样的数据，我们可以看到数据集中$x$和$y$值的特定选择并不是数据最基本描述：我们可以缩放、缩小或旋转数据，而“HELLO”仍然清晰可见。例如，如果我们使用旋转矩阵旋转数据，$x$和$y$值会改变，但数据本质上仍然是相同的（见图46-2）。

```
In [4]: def rotate(X, angle):
            theta = np.deg2rad(angle)
            R = [[np.cos(theta), np.sin(theta)],
                 [-np.sin(theta), np.cos(theta)]]
            return np.dot(X, R)

        X2 = rotate(X, 20) + 5
        plt.scatter(X2[:, 0], X2[:, 1], **colorize)
        plt.axis('equal');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_505_0.png)

图46-2. 旋转后的数据集

这证实了$x$和$y$值对于数据中的关系并不一定是基本的。在这种情况下，*基本*的是数据集中每个点之间的*距离*。一种常见的表示方法是使用距离矩阵：对于$N$个点，我们构建一个$N \times N$的数组，其中条目$(i, j)$包含点$i$和点$j$之间的距离。让我们使用Scikit-Learn高效的`pairwise_distances`函数为原始数据执行此操作：

```
In [5]: from sklearn.metrics import pairwise_distances
        D = pairwise_distances(X)
        D.shape
Out[5]: (1000, 1000)
```

正如所承诺的，对于我们的$N=1,000$个点，我们得到一个$1,000 \times 1,000$的矩阵，可以如图所示进行可视化（见图46-3）。

```
In [6]: plt.imshow(D, zorder=2, cmap='viridis', interpolation='nearest')
        plt.colorbar();
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_506_0.png)

图46-3. 点之间成对距离的可视化

如果我们类似地为旋转和平移后的数据构建距离矩阵，我们会发现它是相同的：

```
In [7]: D2 = pairwise_distances(X2)
        np.allclose(D, D2)
Out[7]: True
```

这个距离矩阵为我们提供了一种对旋转和平移不变的数据表示，但图46-3中矩阵的可视化并不完全直观。在所示的表示中，我们失去了数据中有趣结构的任何可见迹象：我们之前看到的“HELLO”。

此外，虽然从（x，y）坐标计算这个距离矩阵很简单，但将距离转换回x和y坐标则相当困难。这正是多维缩放算法旨在做的事情：给定点之间的距离矩阵，它恢复数据的D维坐标表示。让我们看看它如何处理我们的距离矩阵，使用预计算的不相似性来指定我们传递的是距离矩阵（图46-4）。

```
In [8]: from sklearn.manifold import MDS
        model = MDS(n_components=2, dissimilarity='precomputed', random_state=1701)
        out = model.fit_transform(D)
        plt.scatter(out[:, 0], out[:, 1], **colorize)
        plt.axis('equal');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_507_0.png)

图46-4. 从成对距离计算的MDS嵌入

MDS算法恢复了我们数据的可能二维坐标表示之一，*仅*使用描述数据点之间关系的$N \times N$距离矩阵。

### MDS作为流形学习

当我们考虑到距离矩阵可以从*任何*维度的数据计算出来时，这一点变得更加明显。因此，例如，我们不是简单地在二维平面中旋转数据，而是可以使用以下函数将其投影到三维空间中（本质上是之前使用的旋转矩阵的三维推广）：

```
In [9]: def random_projection(X, dimension=3, rseed=42):
            assert dimension >= X.shape[1]
            rng = np.random.RandomState(rseed)
            C = rng.randn(dimension, dimension)
            e, V = np.linalg.eigh(np.dot(C, C.T))
            return np.dot(X, V[:X.shape[1]])

        X3 = random_projection(X, 3)
        X3.shape
Out[9]: (1000, 3)
```

让我们可视化这些点，看看我们正在处理什么（图46-5）。

```
In [10]: from mpl_toolkits import mplot3d
         ax = plt.axes(projection='3d')
         ax.scatter3D(X3[:, 0], X3[:, 1], X3[:, 2],
                      **colorize);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_508_0.png)

图46-5. 线性嵌入到三维空间中的数据

我们现在可以要求MDS估计器输入这个三维数据，计算距离矩阵，然后确定该距离矩阵的最佳二维嵌入。结果恢复了原始数据的表示，如图46-6所示。

```
In [11]: model = MDS(n_components=2, random_state=1701)
        out3 = model.fit_transform(X3)
        plt.scatter(out3[:, 0], out3[:, 1], **colorize)
        plt.axis('equal');
```

这本质上是流形学习估计器的目标：给定高维嵌入数据，它寻求数据的低维表示，以保留数据中的某些关系。在MDS的情况下，保留的量是每对点之间的距离。

### 非线性嵌入：MDS 失效之处

到目前为止，我们讨论的都是*线性*嵌入，其本质上是将数据通过旋转、平移和缩放映射到高维空间。MDS 失效的情况发生在嵌入是非线性的时候——也就是说，当它超出了这组简单操作的范畴。考虑以下嵌入，它将输入数据扭曲成三维空间中的“S”形：

```python
In [12]: def make_hello_s_curve(X):
            t = (X[:, 0] - 2) * 0.75 * np.pi
            x = np.sin(t)
            y = X[:, 1]
            z = np.sign(t) * (np.cos(t) - 1)
            return np.vstack((x, y, z)).T

        XS = make_hello_s_curve(X)
```

这同样是三维数据，但正如我们在图 46-7 中看到的，嵌入要复杂得多。

```python
In [13]: from mpl_toolkits import mplot3d
        ax = plt.axes(projection='3d')
        ax.scatter3D(XS[:, 0], XS[:, 1], XS[:, 2],
                    **colorize);
```

图 46-7. 数据被非线性地嵌入到三维空间

数据点之间的基本关系仍然存在，但这次数据是以非线性方式变换的：它被卷曲成了“S”形。

如果我们尝试用简单的 MDS 算法处理这些数据，它无法“解开”这种非线性嵌入，我们就会丢失嵌入流形中的基本关系（见图 46-8）。

```python
In [14]: from sklearn.manifold import MDS
    model = MDS(n_components=2, random_state=2)
    outS = model.fit_transform(XS)
    plt.scatter(outS[:, 0], outS[:, 1], **colorize)
    plt.axis('equal');
```

图 46-8. MDS 算法应用于非线性数据；它未能恢复底层结构

最佳的二维*线性*嵌入并没有解开 S 曲线，而是丢弃了原始的 y 轴。

### 非线性流形：局部线性嵌入

我们该如何推进？退一步看，问题的根源在于 MDS 在构建嵌入时试图保留远距离点之间的距离。但如果我们修改算法，使其只保留近距离点之间的距离呢？由此产生的嵌入将更接近我们的期望。

从视觉上看，我们可以将其理解为图 46-9 所示的那样。

这里每条淡线代表一个应在嵌入中保留的距离。左侧是 MDS 所用模型的表示：它试图保留数据集中每对点之间的距离。右侧是一种称为*局部线性嵌入*的流形学习算法所用模型的表示：它不是保留*所有*距离，而是只试图保留*相邻点*之间的距离（在本例中，是每个点的最近 100 个邻居）。

思考左图，我们可以理解 MDS 为何失败：无法在充分保留每条连线长度的同时展开这些数据。而对于右图，情况看起来则乐观一些。我们可以想象以一种保持连线长度大致不变的方式展开数据。这正是 LLE 所做的，它通过全局优化一个反映此逻辑的代价函数来实现。

图 46-9. MDS 和 LLE 中点之间连接的表示¹

LLE 有多种变体；这里我们将使用*改进的 LLE 算法*来恢复嵌入的二维流形。通常，改进的 LLE 在恢复定义良好且变形极小的流形方面，比其他变体表现更好（见图 46-10）。

```python
In [15]: from sklearn.manifold import LocallyLinearEmbedding
         model = LocallyLinearEmbedding(
             n_neighbors=100, n_components=2,
             method='modified', eigen_solver='dense')
         out = model.fit_transform(XS)

         fig, ax = plt.subplots()
         ax.scatter(out[:, 0], out[:, 1], **colorize)
         ax.set_ylim(0.15, -0.15);
```

与我们原始的流形相比，结果仍然有些扭曲，但它捕捉到了数据中的本质关系！

¹ 生成此图的代码可在在线附录中找到。

图 46-10. 局部线性嵌入可以从非线性嵌入的输入中恢复底层数据

### 关于流形方法的一些思考

尽管这些例子可能很有说服力，但在实践中，流形学习技术往往相当挑剔，很少用于简单定性可视化高维数据以外的任何用途。

以下是流形学习的一些特定挑战，它们与 PCA 相比都表现不佳：

- 在流形学习中，没有好的框架来处理缺失数据。相比之下，PCA 有直接的迭代方法来处理缺失数据。
- 在流形学习中，数据中的噪声可能会“短路”流形并极大地改变嵌入。相比之下，PCA 自然地从最重要的成分中过滤噪声。
- 流形嵌入结果通常高度依赖于所选的邻居数量，并且通常没有可靠的定量方法来选择最佳邻居数。相比之下，PCA 不涉及这种选择。
- 在流形学习中，全局最优的输出维度数很难确定。相比之下，PCA 让你根据解释方差来确定输出维度数。
- 在流形学习中，嵌入维度的含义并不总是清晰的。在 PCA 中，主成分具有非常清晰的含义。
- 在流形学习中，流形方法的计算成本按 $O[N^2]$ 或 $O[N^3]$ 增长。对于 PCA，存在随机化方法，通常快得多（尽管关于流形学习的一些更具可扩展性的实现，请参见 *megaman* 包）。

综上所述，流形学习方法相对于 PCA 唯一明显的优势是它们能够保留数据中的非线性关系；因此，我倾向于在先用 PCA 探索数据之后，再用流形方法进行探索。

Scikit-Learn 实现了几种常见的流形学习变体，除了 LLE 和 Isomap（我们在前面几章中使用过，并将在下一节中介绍）：Scikit-Learn 文档有一个[很好的讨论和比较](https://scikit-learn.org/stable/modules/manifold.html#manifold-learning)。根据我自己的经验，我会给出以下建议：

- 对于像我们之前看到的 S 曲线这样的玩具问题，LLE 及其变体（特别是改进的 LLE）表现非常好。这在 `sklearn.manifold.LocallyLinearEmbedding` 中实现。
- 对于来自真实世界的高维数据，LLE 通常效果不佳，而 Isomap 似乎通常能产生更有意义的嵌入。这在 `sklearn.manifold.Isomap` 中实现。
- 对于高度聚类的数据，*t*-分布随机邻域嵌入（*t*-SNE）似乎效果非常好，尽管与其他方法相比可能非常慢。这在 `sklearn.manifold.TSNE` 中实现。

如果你有兴趣了解这些方法的工作原理，我建议在本节的数据上运行每种方法。

### 示例：在人脸数据上使用 Isomap

流形学习常用于理解高维数据点之间的关系。高维数据的一个常见例子是图像：例如，一组每张有 1,000 像素的图像可以被视为 1,000 维空间中的点集合，每张图像中每个像素的亮度定义了该维度的坐标。

为了说明，让我们在“野外标记人脸”数据集的一些数据上应用 Isomap，我们之前在第 43 章和第 45 章中见过这个数据集。运行此命令将下载数据集并将其缓存在你的主目录中以供后续使用：

```python
In [16]: from sklearn.datasets import fetch_lfw_people
        faces = fetch_lfw_people(min_faces_per_person=30)
        faces.data.shape
Out[16]: (2370, 2914)
```

我们有2,370张图像，每张包含2,914个像素。换句话说，这些图像可以被视为2,914维空间中的数据点！

让我们展示其中几张图像，以回顾我们正在处理的数据（参见图46-11）。

```
In [17]: fig, ax = plt.subplots(4, 8, subplot_kw=dict(xticks=[], yticks=[]))
        for i, axi in enumerate(ax.flat):
            axi.imshow(faces.images[i], cmap='gray')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_515_0.png)

当我们在第45章遇到这些数据时，我们的目标本质上是压缩：利用这些成分从低维表示中重构输入数据。

PCA功能多样，在此场景中同样适用。我们希望绘制2,914维数据的低维嵌入，以探究图像之间的基本关系。让我们再次查看解释方差比，它将帮助我们理解需要多少线性特征来描述数据（参见图46-12）。

```
In [18]: from sklearn.decomposition import PCA
        model = PCA(100, svd_solver='randomized').fit(faces.data)
        plt.plot(np.cumsum(model.explained_variance_ratio_))
        plt.xlabel('n components')
        plt.ylabel('cumulative variance');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_516_0.png)

图46-12. PCA投影的累积方差

我们看到，对于此数据，需要近100个成分才能保留90%的方差。这表明数据本质上是高维的——无法仅用少数几个成分进行线性描述。

在这种情况下，像LLE和Isomap这样的非线性流形嵌入可能有所帮助。我们可以使用与之前相同的模式，对这些人脸计算Isomap嵌入：

```
In [19]: from sklearn.manifold import Isomap
        model = Isomap(n_components=2)
        proj = model.fit_transform(faces.data)
        proj.shape
Out[19]: (2370, 2)
```

输出是所有输入图像的二维投影。为了更好地理解投影所揭示的信息，我们定义一个函数，在投影位置输出图像缩略图：

```
In [20]: from matplotlib import offsetbox

        def plot_components(data, model, images=None, ax=None,
                           thumb_frac=0.05, cmap='gray'):
            ax = ax or plt.gca()
            
            proj = model.fit_transform(data)
            ax.plot(proj[:, 0], proj[:, 1], '.k')
            
            if images is not None:
                min_dist_2 = (thumb_frac * max(proj.max(0) - proj.min(0))) ** 2
                shown_images = np.array([2 * proj.max(0)])
                for i in range(data.shape[0]):
                    dist = np.sum((proj[i] - shown_images) ** 2, 1)
                    if np.min(dist) < min_dist_2:
                        # 不显示过于接近的点
                        continue
                    shown_images = np.vstack([shown_images, proj[i]])
                    imagebox = offsetbox.AnnotationBbox(
                        offsetbox.OffsetImage(images[i], cmap=cmap),
                        proj[i])
                    ax.add_artist(imagebox)
```

现在调用此函数，我们可以在图46-13中看到结果。

```
In [21]: fig, ax = plt.subplots(figsize=(10, 10))
        plot_components(faces.data,
                        model=Isomap(n_components=2),
                        images=faces.images[:, ::2, ::2])
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_517_0.png)

图46-13. LFW数据的Isomap嵌入

结果很有趣。Isomap的前两个维度似乎描述了全局图像特征：图像从左到右的整体亮度，以及人脸从下到上的大致朝向。这为我们提供了数据中一些基本特征的直观视觉指示。

接下来，我们可以像第43章那样，对这些数据进行分类（或许使用流形特征作为分类算法的输入）。

### 示例：可视化数字中的结构

作为使用流形学习进行可视化的另一个例子，让我们看看MNIST手写数字数据集。这与我们在第44章看到的数字数据集类似，但每张图像的像素更多。可以使用Scikit-Learn工具从http://openml.org下载：

```
In [22]: from sklearn.datasets import fetch_openml
        mnist = fetch_openml('mnist_784')
        mnist.data.shape
Out[22]: (70000, 784)
```

该数据集包含70,000张图像，每张有784个像素（即图像尺寸为28×28）。像之前一样，我们可以查看前几张图像（参见图46-14）。

```
In [23]: mnist_data = np.asarray(mnist.data)
        mnist_target = np.asarray(mnist.target, dtype=int)

        fig, ax = plt.subplots(6, 8, subplot_kw=dict(xticks=[], yticks=[]))
        for i, axi in enumerate(ax.flat):
            axi.imshow(mnist_data[1250 * i].reshape(28, 28), cmap='gray_r')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_518_0.png)

这让我们对数据集中书写风格的多样性有了概念。让我们对数据计算流形学习投影。为了加快速度，这里我们只使用1/30的数据，大约2,000个点（由于流形学习的扩展性相对较差，我发现几千个样本是在进行完整计算之前快速探索的一个良好起点）。图46-15显示了结果。

```
In [24]: # 仅使用1/30的数据：完整数据集耗时很长！
        data = mnist_data[::30]
        target = mnist_target[::30]

        model = Isomap(n_components=2)
        proj = model.fit_transform(data)

        plt.scatter(proj[:, 0], proj[:, 1], c=target,
                    cmap=plt.cm.get_cmap('jet', 10))
        plt.colorbar(ticks=range(10))
        plt.clim(-0.5, 9.5);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_519_0.png)

图46-15. MNIST数字数据的Isomap嵌入

生成的散点图显示了数据点之间的部分关系，但有些拥挤。我们可以通过一次只查看一个数字来获得更深入的见解（参见图46-16）。

```
In [25]: # 选择1/4的“1”数字进行投影
        data = mnist_data[mnist_target == 1][::4]

        fig, ax = plt.subplots(figsize=(10, 10))
        model = Isomap(n_neighbors=5, n_components=2, eigen_solver='dense')
        plot_components(data, model, images=data.reshape((-1, 28, 28)),
                        ax=ax, thumb_frac=0.05, cmap='gray_r')
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_520_0.png)

结果让你了解数字1在数据集中可能呈现的多种形式。数据在投影空间中沿着一条宽阔的曲线分布，这似乎勾勒出了数字的朝向。当你在图中向上移动时，你会发现带有帽子和/或底座的1，尽管这些在数据集中非常稀疏。投影使我们能够识别出存在数据问题的异常值：例如，相邻数字的片段混入了提取的图像中。

现在，这本身可能对数字分类任务没有直接用处，但它确实帮助我们理解了数据，并可能为我们提供如何继续前进的思路——例如，在构建分类流程之前，我们可能希望如何预处理数据。

## 第47章
### 深入：k-Means聚类

在前面的章节中，我们探索了用于降维的无监督机器学习模型。现在我们将转向另一类无监督机器学习模型：聚类算法。聚类算法旨在从数据的属性中学习，找到点的最优划分或离散标签。

Scikit-Learn和其他地方提供了许多聚类算法，但也许最容易理解的是一种称为*k*-means聚类的算法，它在`sklearn.cluster.KMeans`中实现。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

### 介绍k-Means

*k*-means算法在一个未标记的多维数据集中搜索预定数量的聚类。它通过一个关于最优聚类是什么样子的简单概念来实现这一点：

- *聚类中心*是属于该聚类的所有点的算术平均值。
- 每个点都比其他聚类中心更接近自己的聚类中心。

这两个假设是*k*-means模型的基础。我们将很快深入探讨算法*如何*达到这个解决方案，但现在让我们看一个简单的数据集，并查看*k*-means的结果。

首先，让我们生成一个包含四个不同簇的二维数据集。为了强调这是一种无监督算法，我们将在可视化中省略标签（参见图47-1）。

```python
In [2]: from sklearn.datasets import make_blobs
       X, y_true = make_blobs(n_samples=300, centers=4,
                             cluster_std=0.60, random_state=0)
       plt.scatter(X[:, 0], X[:, 1], s=50);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_522_0.png)

肉眼观察，相对容易找出这四个簇。*k*-均值算法能自动完成此任务，在Scikit-Learn中使用典型的估计器API：

```python
In [3]: from sklearn.cluster import KMeans
       kmeans = KMeans(n_clusters=4)
       kmeans.fit(X)
       y_kmeans = kmeans.predict(X)
```

让我们通过绘制按这些标签着色的数据来可视化结果（图47-2）。我们还将绘制由*k*-均值估计器确定的簇中心：

```python
In [4]: plt.scatter(X[:, 0], X[:, 1], c=y_kmeans, s=50, cmap='viridis')
       
       centers = kmeans.cluster_centers_
       plt.scatter(centers[:, 0], centers[:, 1], c='black', s=200);
```

好消息是，*k*-均值算法（至少在这个简单案例中）将点分配到簇的方式与我们肉眼观察的结果非常相似。但你可能会好奇，这个算法是如何如此快速地找到这些簇的：毕竟，簇分配的可能组合数量随数据点数量呈指数增长——穷举搜索将非常、非常昂贵。幸运的是，我们不需要进行这种穷举搜索：相反，*k*-均值的典型方法涉及一种称为*期望最大化*的直观迭代方法。

![](img/58a4eafa216fc6eb4342ecab236a2d16_523_0.png)

### 期望最大化

期望最大化（E-M）是一种强大的算法，在数据科学的多种场景中都会出现。*k*-均值是该算法一个特别简单且易于理解的应用；我们将在此简要介绍。简而言之，这里的期望最大化方法包含以下步骤：

1.  猜测一些簇中心。
2.  重复直到收敛：
    a.  *E*步：将点分配到最近的簇中心。
    b.  *M*步：将簇中心设置为其分配点的均值。

这里的*E*步或*期望步*之所以得名，是因为它涉及更新我们对每个点所属簇的预期。*M*步或*最大化步*之所以得名，是因为它涉及最大化某个定义簇中心位置的适应度函数——在这种情况下，该最大化是通过计算每个簇中数据的简单均值来实现的。

关于该算法的文献浩如烟海，但可以总结如下：在典型情况下，每次重复E步和M步都会得到对簇特征更好的估计。

我们可以如图47-3所示来可视化该算法。对于此处显示的特定初始化，簇仅在三次迭代后就收敛了。（有关此图的交互式版本，请参阅在线附录中的代码。）

![](img/58a4eafa216fc6eb4342ecab236a2d16_524_0.png)

图47-3. k-means的E-M算法可视化¹

k-means算法足够简单，我们可以用几行代码来编写它。以下是一个非常基础的实现（参见图47-4）。

```python
from sklearn.metrics import pairwise_distances_argmin

def find_clusters(X, n_clusters, rseed=2):
    # 1. 随机选择簇
    rng = np.random.RandomState(rseed)
    i = rng.permutation(X.shape[0])[:n_clusters]
    centers = X[i]
    
    while True:
        # 2a. 基于最近的中心分配标签
        labels = pairwise_distances_argmin(X, centers)
        
        # 2b. 从点的均值中寻找新的中心
        new_centers = np.array([X[labels == i].mean(0)
                                for i in range(n_clusters)])
        
        # 2c. 检查是否收敛
        if np.all(centers == new_centers):
            break
        centers = new_centers
    
    return centers, labels

centers, labels = find_clusters(X, 4)
```

¹ 生成此图的代码可在在线附录中找到。

```python
plt.scatter(X[:, 0], X[:, 1], c=labels,
            s=50, cmap='viridis');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_525_0.png)

图47-4. 使用k-means标记的数据

大多数经过充分测试的实现会在底层做更多工作，但前面的函数给出了期望最大化方法的要点。在使用期望最大化算法时，有几个注意事项需要了解：

#### 可能无法达到全局最优结果

首先，尽管E-M过程保证在每一步都能改进结果，但并不能保证它会导向*全局*最佳解决方案。例如，如果我们在简单过程中使用不同的随机种子，特定的初始猜测会导致较差的结果（参见图47-5）。

```python
In [6]: centers, labels = find_clusters(X, 4, rseed=0)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_526_0.png)

图47-5. k-means收敛不佳的一个例子

这里E-M方法已经收敛，但并未收敛到全局最优配置。因此，通常会运行该算法多次并使用不同的初始猜测，Scikit-Learn默认就是这样做的（次数由`n_init`参数设置，默认为10）。

#### 必须预先选择簇的数量

*k*-均值的另一个常见挑战是，你必须告诉它期望有多少个簇：它无法从数据中学习簇的数量。例如，如果我们要求算法识别六个簇，它会愉快地进行并找到最佳的六个簇，如图47-6所示：

```python
In [7]: labels = KMeans(6, random_state=0).fit_predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_527_0.png)

图47-6. 簇数量选择不当的一个例子

结果是否有意义是一个难以明确回答的问题；一种相当直观但此处不再深入讨论的方法称为轮廓分析。

或者，你可以使用更复杂的聚类算法，这些算法对每个簇数量有更好的定量适应度度量（例如，高斯混合模型；参见第48章），或者*能够*选择合适数量的簇（例如，DBSCAN、均值漂移或亲和传播，所有这些都可在sklearn.cluster子模块中找到）。

#### *k*-均值仅限于线性簇边界

*k*-均值的基本模型假设（点会更靠近自己的簇中心而不是其他簇中心）意味着，如果簇具有复杂的几何形状，该算法通常会失效。

特别是，*k*-均值簇之间的边界总是线性的，这意味着对于更复杂的边界它会失败。考虑以下数据，以及通过典型*k*-均值方法找到的簇标签（参见图47-7）。

```python
In [8]: from sklearn.datasets import make_moons
        X, y = make_moons(200, noise=.05, random_state=0)

In [9]: labels = KMeans(2, random_state=0).fit_predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels,
                    s=50, cmap='viridis');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_528_0.png)

图47-7. k-means在非线性边界上的失败

这种情况让人想起第43章的讨论，我们使用核变换将数据投影到更高维度，在那里线性分离是可能的。我们可以想象使用相同的技巧来让*k*-均值发现非线性边界。

这种核化的*k*-均值的一个版本在Scikit-Learn的SpectralClustering估计器中实现。它使用最近邻图来计算数据的高维表示，然后使用*k*-均值算法分配标签（参见图47-8）。

```python
In [10]: from sklearn.cluster import SpectralClustering
         model = SpectralClustering(n_clusters=2,
                                   affinity='nearest_neighbors',
                                   assign_labels='kmeans')
         labels = model.fit_predict(X)
         plt.scatter(X[:, 0], X[:, 1], c=labels,
                     s=50, cmap='viridis');
```

### 示例

在充分考虑该算法的这些局限性后，我们可以在多种场景下利用*k*-均值算法的优势。接下来，我们将通过几个示例进行说明。

### 示例 1：在数字数据集上应用 k-Means

首先，让我们看看如何在第 44 和 45 章中见过的简单数字数据集上应用*k*-均值算法。这里，我们将尝试使用*k*-均值算法来识别相似的数字，*而不使用原始的标签信息*；这类似于从一个你没有任何*先验*标签信息的新数据集中提取意义的第一步。

我们将首先加载数据集，然后进行聚类。回顾一下，数字数据集包含 1,797 个样本，每个样本有 64 个特征，其中每个特征代表 8 × 8 图像中一个像素的亮度：

```
In [11]: from sklearn.datasets import load_digits
        digits = load_digits()
        digits.data.shape
Out[11]: (1797, 64)
```

聚类可以像之前那样进行：

```
In [12]: kmeans = KMeans(n_clusters=10, random_state=0)
        clusters = kmeans.fit_predict(digits.data)
        kmeans.cluster_centers_.shape
Out[12]: (10, 64)
```

结果是 10 个 64 维的聚类。请注意，聚类中心本身是 64 维的点，可以被解释为代表该聚类中的“典型”数字。让我们看看这些聚类中心是什么样子（见图 47-9）。

```
In [13]: fig, ax = plt.subplots(2, 5, figsize=(8, 3))
        centers = kmeans.cluster_centers_.reshape(10, 8, 8)
        for axi, center in zip(ax.flat, centers):
            axi.set(xticks=[], yticks=[])
            axi.imshow(center, interpolation='nearest', cmap=plt.cm.binary)
```

我们看到，*即使没有标签*，KMeans 也能找到中心是可识别数字的聚类，可能除了 1 和 8。

因为*k*-均值算法对聚类的身份一无所知，所以 0–9 的标签可能是被置换过的。我们可以通过将每个学习到的聚类标签与聚类中找到的真实标签进行匹配来修正这一点：

```
In [14]: from scipy.stats import mode

        labels = np.zeros_like(clusters)
        for i in range(10):
            mask = (clusters == i)
            labels[mask] = mode(digits.target[mask])[0]
```

现在我们可以检查我们的无监督聚类在数据中寻找相似数字的准确性如何：

```
In [15]: from sklearn.metrics import accuracy_score
        accuracy_score(digits.target, labels)
Out[15]: 0.7935447968836951
```

仅使用一个简单的*k*-均值算法，我们就发现了 80% 输入数字的正确分组！让我们检查一下这个结果的混淆矩阵，可视化如图 47-10 所示。

```
In [16]: from sklearn.metrics import confusion_matrix
        import seaborn as sns
        mat = confusion_matrix(digits.target, labels)
        sns.heatmap(mat.T, square=True, annot=True, fmt='d',
                    cbar=False, cmap='Blues',
                    xticklabels=digits.target_names,
                    yticklabels=digits.target_names)
        plt.xlabel('true label')
        plt.ylabel('predicted label');
```

正如我们从之前可视化的聚类中心所预期的那样，主要的混淆点在于八和一之间。但这仍然表明，使用*k*-均值，我们基本上可以构建一个数字分类器，*而无需参考任何已知标签*！

为了更进一步尝试，我们可以使用 t 分布随机邻域嵌入算法（在第 46 章中提到）在执行*k*-均值之前对数据进行预处理。t-SNE 是一种非线性嵌入算法，特别擅长保留聚类内的点。让我们看看效果如何：

```
In [17]: from sklearn.manifold import TSNE

        # 投影数据：这一步需要几秒钟
        tsne = TSNE(n_components=2, init='random',
                    learning_rate='auto', random_state=0)
        digits_proj = tsne.fit_transform(digits.data)

        # 计算聚类
        kmeans = KMeans(n_clusters=10, random_state=0)
        clusters = kmeans.fit_predict(digits_proj)

        # 置换标签
        labels = np.zeros_like(clusters)
        for i in range(10):
            mask = (clusters == i)
            labels[mask] = mode(digits.target[mask])[0]

        # 计算准确率
        accuracy_score(digits.target, labels)
Out[17]: 0.9415692821368948
```

在*不使用标签*的情况下，分类准确率达到了 94%。这就是谨慎使用无监督学习的力量：它可以提取出数据集中那些可能难以通过手工或肉眼提取的信息。

### 示例 2：用于颜色压缩的 k-Means

聚类的一个有趣应用是图像中的颜色压缩（此示例改编自 Scikit-Learn 的“使用 K-Means 进行颜色量化”）。例如，想象你有一张包含数百万种颜色的图像。在大多数图像中，大量颜色是未使用的，并且图像中的许多像素具有相似甚至相同的颜色。

例如，考虑图 47-11 所示的图像，它来自 Scikit-Learn 的数据集模块（要运行此示例，你需要安装 PIL Python 包）：

² 此图及后续图片的彩色版本，请参见本书的在线版本。

```
In [18]: # 注意：这需要安装 PIL 包
from sklearn.datasets import load_sample_image
china = load_sample_image("china.jpg")
ax = plt.axes(xticks=[], yticks=[])
ax.imshow(china);
```

图像本身存储在一个大小为（高度，宽度，RGB）的三维数组中，包含从 0 到 255 的整数，表示红/蓝/绿分量：

```
In [19]: china.shape
Out[19]: (427, 640, 3)
```

我们可以将这组像素视为三维颜色空间中的一个点云。我们将数据重塑为 [n_samples, n_features] 并重新缩放颜色，使其介于 0 和 1 之间：

```
In [20]: data = china / 255.0  # 使用 0...1 的比例
data = data.reshape(-1, 3)
data.shape
Out[20]: (273280, 3)
```

我们可以在这个颜色空间中可视化这些像素，为了效率，使用 10,000 个像素的子集（见图 47-12）。

```
In [21]: def plot_pixels(data, title, colors=None, N=10000):
            if colors is None:
                colors = data

            # 选择一个随机子集
            rng = np.random.default_rng(0)
            i = rng.permutation(data.shape[0])[:N]
            colors = colors[i]
            R, G, B = data[i].T

            fig, ax = plt.subplots(1, 2, figsize=(16, 6))
            ax[0].scatter(R, G, color=colors, marker='.')
            ax[0].set(xlabel='Red', ylabel='Green', xlim=(0, 1), ylim=(0, 1))

            ax[1].scatter(R, B, color=colors, marker='.')
            ax[1].set(xlabel='Red', ylabel='Blue', xlim=(0, 1), ylim=(0, 1))

            fig.suptitle(title, size=20);
```

```
In [22]: plot_pixels(data, title='输入颜色空间：1600 万种可能的颜色')
```

现在，让我们使用跨像素空间的*k*-均值聚类，将这 1600 万种颜色减少到仅 16 种颜色。由于我们处理的是一个非常大的数据集，我们将使用小批量*k*-均值，它在数据子集上操作以计算结果（如图 47-13 所示），比标准*k*-均值算法快得多：

```
In [23]: from sklearn.cluster import MiniBatchKMeans
        kmeans = MiniBatchKMeans(16)
        kmeans.fit(data)
        new_colors = kmeans.cluster_centers_[kmeans.predict(data)]

        plot_pixels(data, colors=new_colors,
                   title="缩减后的颜色空间：16 种颜色")
```

3 此图的完整尺寸版本可在 GitHub 上找到。

## 第48章

### 深入探讨：高斯混合模型

上一章探讨的$k$-均值聚类模型简单且相对易于理解，但其简单性在实际应用中带来了挑战。特别是，$k$-均值的非概率特性以及仅使用到聚类中心的简单距离来分配聚类成员身份，导致其在许多现实场景中表现不佳。本章我们将探讨高斯混合模型，它可以被视为$k$-均值背后思想的扩展，但也可以成为超越简单聚类的强大估计工具。

我们首先进行标准导入：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

### 动机：高斯混合模型——k-均值的弱点

让我们看看$k$-均值的一些弱点，并思考如何改进聚类模型。正如我们在上一章所看到的，对于简单、分离良好的数据，$k$-均值能找到合适的聚类结果。

例如，如果我们有简单的数据团块，$k$-均值算法可以快速地以一种与我们肉眼观察非常接近的方式标记这些聚类（见图48-1）。

```
In [2]: # 生成一些数据
        from sklearn.datasets import make_blobs
        X, y_true = make_blobs(n_samples=400, centers=4,
                              cluster_std=0.60, random_state=0)
        X = X[:, ::-1] # 翻转坐标轴以便更好地绘图
```

```
In [3]: # 使用k-均值标签绘制数据
        from sklearn.cluster import KMeans
        kmeans = KMeans(4, random_state=0)
        labels = kmeans.fit(X).predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis');
```

图48-1. 简单数据的k-均值标签

从直观的角度来看，我们可能期望某些点的聚类分配比其他点更确定：例如，两个中间聚类之间似乎存在非常轻微的重叠，以至于我们可能对它们之间点的聚类分配没有完全的信心。不幸的是，*k*-均值模型没有内在的概率或聚类分配不确定性的度量（尽管可能可以使用bootstrap方法来估计这种不确定性）。为此，我们必须考虑对模型进行泛化。

思考*k*-均值模型的一种方式是，它在每个聚类的中心放置一个圆（或在更高维度中是一个超球体），其半径由聚类中最远的点定义。这个半径在训练集内充当聚类分配的硬性截止：任何在此圆之外的点都不被视为该聚类的成员。我们可以用以下函数可视化这个聚类模型（见图48-2）。

```
In [4]: from sklearn.cluster import KMeans
        from scipy.spatial.distance import cdist

        def plot_kmeans(kmeans, X, n_clusters=4, rseed=0, ax=None):
            labels = kmeans.fit_predict(X)

            # 绘制输入数据
            ax = ax or plt.gca()
            ax.axis('equal')
            ax.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis', zorder=2)

            # 绘制KMeans模型的表示
            centers = kmeans.cluster_centers_
            radii = [cdist(X[labels == i], [center]).max()
                     for i, center in enumerate(centers)]
            for c, r in zip(centers, radii):
                ax.add_patch(plt.Circle(c, r, ec='black', fc='lightgray',
                                       lw=3, alpha=0.5, zorder=1))
```

```
In [5]: kmeans = KMeans(n_clusters=4, random_state=0)
        plot_kmeans(kmeans, X)
```

对于*k*-均值的一个重要观察是，这些聚类模型*必须是圆形的*：*k*-均值没有内置的方式来处理细长或椭圆形的聚类。因此，例如，如果我们取相同的数据并对其进行变换，聚类分配最终会变得混乱，如图48-3所示。

```
In [6]: rng = np.random.RandomState(13)
        X_stretched = np.dot(X, rng.randn(2, 2))

        kmeans = KMeans(n_clusters=4, random_state=0)
        plot_kmeans(kmeans, X_stretched)
```

图48-3. k-均值对非圆形聚类的糟糕表现

肉眼观察，我们认识到这些变换后的聚类是非圆形的，因此圆形聚类将是一个糟糕的拟合。然而，*k*-均值不够灵活，无法考虑这一点，并试图将数据强行拟合成四个圆形聚类。这导致了聚类分配的混合，其中生成的圆圈重叠：特别注意此图的右下角。人们可能想象通过使用PCA（见第45章）预处理数据来解决这个特定情况，但在实践中，无法保证这种全局操作会使各个组圆形化。

*k*-均值的这两个缺点——其在聚类形状上的缺乏灵活性以及缺乏概率性的聚类分配——意味着对于许多数据集（尤其是低维数据集），它可能无法达到你所期望的性能。

你可能想象通过泛化*k*-均值模型来解决这些弱点：例如，你可以通过比较每个点到*所有*聚类中心的距离来度量聚类分配的不确定性，而不仅仅关注最近的那个。你也可以想象允许聚类边界是椭圆而不是圆，以考虑非圆形聚类。事实证明，这是另一种聚类模型——高斯混合模型的两个基本组成部分。

### 泛化E–M：高斯混合模型

高斯混合模型（GMM）试图找到一个最佳地建模任何输入数据集的多维高斯概率分布的混合。在最简单的情况下，GMM可以用于以与*k*-均值相同的方式寻找聚类（见图48-4）。

```
In [7]: from sklearn.mixture import GaussianMixture
        gmm = GaussianMixture(n_components=4).fit(X)
        labels = gmm.predict(X)
        plt.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis');
```

但由于GMM在底层包含一个概率模型，因此也可以找到概率性的聚类分配——在Scikit-Learn中，这是通过`predict_proba`方法完成的。它返回一个大小为[n_samples, n_clusters]的矩阵，衡量任何点属于给定聚类的概率：

```
In [8]: probs = gmm.predict_proba(X)
        print(probs[:5].round(3))
Out[8]: [[0.    0.531 0.469 0.   ]
         [0.    0.    0.    1.   ]
         [0.    0.    0.    1.   ]
         [0.    1.    0.    0.   ]
         [0.    0.    0.    1.   ]]
```

我们可以通过使每个点的大小与其预测的确定性成正比来可视化这种不确定性；查看图48-5，我们可以看到正是这些位于聚类边界上的点，反映了聚类分配的不确定性：

```python
In [9]: size = 50 * probs.max(1) ** 2  # square emphasizes differences
    plt.scatter(X[:, 0], X[:, 1], c=labels, cmap='viridis', s=size);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_542_0.png)

图 48-5. GMM 概率标签：概率由点的大小表示

在底层，高斯混合模型与 *k*-means 非常相似：它使用一种期望最大化方法，其定性过程如下：

1.  为位置和形状选择初始猜测。
2.  重复直到收敛：
    a. *E步*：对于每个点，找到编码其属于每个聚类概率的权重。
    b. *M步*：对于每个聚类，根据*所有*数据点更新其位置、归一化和形状，并利用这些权重。

这样做的结果是，每个聚类不再与一个边界清晰的球体相关联，而是与一个平滑的高斯模型相关联。正如在 *k*-means 期望最大化方法中一样，该算法有时可能会错过全局最优解，因此在实践中会使用多次随机初始化。

让我们创建一个函数，通过根据 GMM 输出绘制椭圆来帮助我们可视化 GMM 聚类的位置和形状：

```python
In [10]: from matplotlib.patches import Ellipse

def draw_ellipse(position, covariance, ax=None, **kwargs):
    """Draw an ellipse with a given position and covariance"""
    ax = ax or plt.gca()

    # Convert covariance to principal axes
    if covariance.shape == (2, 2):
        U, s, Vt = np.linalg.svd(covariance)
        angle = np.degrees(np.arctan2(U[1, 0], U[0, 0]))
        width, height = 2 * np.sqrt(s)
    else:
        angle = 0
        width, height = 2 * np.sqrt(covariance)

    # Draw the ellipse
    for nsig in range(1, 4):
        ax.add_patch(Ellipse(position, nsig * width, nsig * height,
                             angle, **kwargs))

def plot_gmm(gmm, X, label=True, ax=None):
    ax = ax or plt.gca()
    labels = gmm.fit(X).predict(X)
    if label:
        ax.scatter(X[:, 0], X[:, 1], c=labels, s=40, cmap='viridis',
                   zorder=2)
    else:
        ax.scatter(X[:, 0], X[:, 1], s=40, zorder=2)
    ax.axis('equal')

    w_factor = 0.2 / gmm.weights_.max()
    for pos, covar, w in zip(gmm.means_, gmm.covariances_, gmm.weights_):
        draw_ellipse(pos, covar, alpha=w * w_factor)
```

有了这个函数，我们就可以看看四分量 GMM 为我们的初始数据提供了什么（见图 48-6）。

```python
In [11]: gmm = GaussianMixture(n_components=4, random_state=42)
        plot_gmm(gmm, X)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_544_0.png)

图 48-6. 存在圆形聚类时的四分量 GMM

类似地，我们可以使用 GMM 方法来拟合我们拉伸的数据集；允许使用完整协方差，该模型甚至可以拟合非常细长、拉伸的聚类，如图 48-7 所示。

```python
In [12]: gmm = GaussianMixture(n_components=4, covariance_type='full',
                            random_state=42)
        plot_gmm(gmm, X_stretched)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_544_1.png)

图 48-7. 存在非圆形聚类时的四分量 GMM

这清楚地表明，GMM 解决了之前遇到的 *k*-means 的两个主要实际问题。

### 选择协方差类型

如果你查看前面拟合的细节，你会看到 `covariance_type` 选项在每个拟合中设置都不同。这个超参数控制每个聚类形状的自由度；对于任何给定的问题，仔细设置它至关重要。默认值是 `covariance_type="diag"`，这意味着聚类沿每个维度的大小可以独立设置，生成的椭圆被约束为与坐标轴对齐。`covariance_type="spherical"` 是一个稍微简单且更快的模型，它约束聚类的形状，使得所有维度都相等。生成的聚类将具有与 *k*-means 相似的特征，尽管并不完全等同。一个更复杂且计算成本更高的模型（尤其是随着维度数量的增加）是使用 `covariance_type="full"`，它允许每个聚类被建模为具有任意方向的椭圆。图 48-8 展示了单个聚类的这三种选择。

![](img/58a4eafa216fc6eb4342ecab236a2d16_545_0.png)

*图 48-8. GMM 协方差类型可视化*¹

### 高斯混合模型作为密度估计

尽管 GMM 通常被归类为聚类算法，但从根本上说，它是一种*密度估计算法*。也就是说，GMM 拟合某些数据的结果在技术上不是一个聚类模型，而是一个描述数据分布的生成概率模型。

例如，考虑一些由 Scikit-Learn 的 `make_moons` 函数生成的数据，该函数在第 47 章中介绍（见图 48-9）。

¹ 生成此图的代码可在在线附录中找到。

```python
In [13]: from sklearn.datasets import make_moons
    Xmoon, ymoon = make_moons(200, noise=.05, random_state=0)
    plt.scatter(Xmoon[:, 0], Xmoon[:, 1]);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_546_0.png)

如果我们尝试用一个被视为聚类模型的两分量 GMM 来拟合它，结果并不是特别有用（见图 48-10）。

```python
In [14]: gmm2 = GaussianMixture(n_components=2, covariance_type='full',
                            random_state=0)
    plot_gmm(gmm2, Xmoon)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_546_1.png)

但如果我们改用更多的分量并忽略聚类标签，我们会发现拟合结果更接近输入数据（见图 48-11）。

```python
In [15]: gmm16 = GaussianMixture(n_components=16, covariance_type='full',
                                random_state=0)
        plot_gmm(gmm16, Xmoon, label=False)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_547_0.png)

图 48-11. 使用多个 GMM 聚类来建模点的分布

这里，16 个高斯分量的混合不是为了找到分离的数据聚类，而是为了建模输入数据的整体*分布*。这是分布的生成模型，意味着 GMM 给了我们生成与输入分布相似的新随机数据的配方。例如，以下是从这个拟合到我们原始数据的 16 分量 GMM 中抽取的 400 个新点（见图 48-12）。

```python
In [16]: Xnew, ynew = gmm16.sample(400)
        plt.scatter(Xnew[:, 0], Xnew[:, 1]);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_548_0.png)

图 48-12. 从 16 分量 GMM 中抽取的新数据

GMM 作为建模任意多维数据分布的灵活手段非常方便。

GMM 是生成模型这一事实，为我们提供了一种确定给定数据集最佳分量数的自然方法。生成模型本质上是数据集的概率分布，因此我们可以简单地评估模型下数据的*似然*，并使用交叉验证来避免过拟合。另一种校正过拟合的方法是使用一些分析准则（如 [赤池信息准则 (AIC)](https://en.wikipedia.org/wiki/Akaike_information_criterion) 或 [贝叶斯信息准则 (BIC)](https://en.wikipedia.org/wiki/Bayesian_information_criterion)）来调整模型似然。Scikit-Learn 的 `GaussianMixture` 估计器实际上包含了计算这两者的内置方法，因此使用这种方法操作非常容易。

让我们看看我们的月亮数据集的 AIC 和 BIC 与 GMM 分量数的关系（见图 48-13）。

```python
In [17]: n_components = np.arange(1, 21)
         models = [GaussianMixture(n, covariance_type='full',
                                  random_state=0).fit(Xmoon)
                   for n in n_components]

         plt.plot(n_components, [m.bic(Xmoon) for m in models], label='BIC')
         plt.plot(n_components, [m.aic(Xmoon) for m in models], label='AIC')
         plt.legend(loc='best')
         plt.xlabel('n_components');
```

### 示例：使用高斯混合模型生成新数据

我们刚刚看到了一个简单的例子，即使用高斯混合模型作为生成模型，从输入数据定义的分布中创建新样本。我们将沿着这个思路，从之前使用过的标准手写数字数据集中生成*新的手写数字*。

首先，让我们使用 Scikit-Learn 的数据工具加载数字数据：

```
In [18]: from sklearn.datasets import load_digits
        digits = load_digits()
        digits.data.shape
Out[18]: (1797, 64)
```

接下来，让我们绘制前50个数字，以回顾我们正在处理的内容（参见图48-14）。

```
In [19]: def plot_digits(data):
            fig, ax = plt.subplots(5, 10, figsize=(8, 4),
                                subplot_kw=dict(xticks=[], yticks=[]))
            fig.subplots_adjust(hspace=0.05, wspace=0.05)
            for i, axi in enumerate(ax.flat):
                im = axi.imshow(data[i].reshape(8, 8), cmap='binary')
                im.set_clim(0, 16)
        plot_digits(digits.data)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_550_0.png)

图48-14. 输入的手写数字

我们有近1800个64维的数字，我们可以在此基础上构建一个高斯混合模型来生成更多数字。高斯混合模型在如此高维的空间中可能难以收敛，因此我们将首先对数据使用一个可逆的降维算法。这里我们将使用一个简单的PCA，要求它保留投影数据中99%的方差：

```
In [20]: from sklearn.decomposition import PCA
        pca = PCA(0.99, whiten=True)
        data = pca.fit_transform(digits.data)
        data.shape
Out[20]: (1797, 41)
```

结果是41维，减少了近1/3，几乎没有信息损失。给定这个投影数据，让我们使用AIC来评估我们应该使用多少个高斯混合模型分量（参见图48-15）。

```
In [21]: n_components = np.arange(50, 210, 10)
        models = [GaussianMixture(n, covariance_type='full', random_state=0)
                  for n in n_components]
        aics = [model.fit(data).aic(data) for model in models]
        plt.plot(n_components, aics);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_551_0.png)

看起来大约140个分量能使AIC最小化；我们将使用这个模型。让我们快速将其拟合到数据上，并确认它已经收敛：

```
In [22]: gmm = GaussianMixture(140, covariance_type='full', random_state=0)
        gmm.fit(data)
        print(gmm.converged_)
Out[22]: True
```

现在我们可以使用高斯混合模型作为生成模型，在这个41维的投影空间中抽取100个新点的样本：

```
In [23]: data_new, label_new = gmm.sample(100)
        data_new.shape
Out[23]: (100, 41)
```

最后，我们可以使用PCA对象的逆变换来构建新的数字（参见图48-16）。

```
In [24]: digits_new = pca.inverse_transform(data_new)
        plot_digits(digits_new)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_552_0.png)

图48-16. 从高斯混合模型估计器的底层模型中随机抽取的“新”数字

结果在很大程度上看起来像是数据集中合理的数字！

思考一下我们在这里所做的：给定手写数字的样本，我们对该数据的分布进行了建模，使得我们可以从数据中生成全新的数字样本：这些是“手写数字”，它们在原始数据集中并不单独出现，而是捕捉了由混合模型建模的输入数据的一般特征。这样一个数字的生成模型可以被证明是贝叶斯生成分类器的一个非常有用的组成部分，正如我们将在下一章中看到的那样。

## 第49章

### 深入：核密度估计

在第48章中，我们介绍了高斯混合模型，这是一种介于聚类估计器和密度估计器之间的混合体。回想一下，密度估计器是一种算法，它接受一个D维数据集，并产生该数据所来自的D维概率分布的估计。高斯混合模型算法通过将密度表示为高斯分布的加权和来实现这一点。核密度估计在某种意义上是将高斯混合思想推向其逻辑极限的算法：它使用一个由每个点一个高斯分量组成的混合，从而产生一个本质上非参数的密度估计器。在本章中，我们将探讨核密度估计的动机和用途。

我们从标准导入开始：

```
In [1]: %matplotlib inline
        import matplotlib.pyplot as plt
        plt.style.use('seaborn-whitegrid')
        import numpy as np
```

### 动机：核密度估计与直方图

如前所述，密度估计器是一种旨在建模生成数据集的概率分布的算法。对于一维数据，你可能已经熟悉一种简单的密度估计器：直方图。直方图将数据划分为离散的区间，计算落入每个区间的点数，然后以直观的方式可视化结果。

例如，让我们创建一些来自两个正态分布的数据：

```
In [2]: def make_data(N, f=0.3, rseed=1):
            rand = np.random.RandomState(rseed)
            x = rand.randn(N)
            x[int(f * N):] += 5
            return x

x = make_data(1000)
```

我们之前已经看到，可以使用 `plt.hist` 函数创建基于计数的标准直方图。通过指定直方图的 `density` 参数，我们最终得到一个归一化的直方图，其中区间的高度不再反映计数，而是反映概率密度（参见图49-1）。

```
In [3]: hist = plt.hist(x, bins=30, density=True)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_554_0.png)

图49-1. 来自正态分布组合的数据

请注意，对于等宽分箱，这种归一化只是改变了y轴上的刻度，而相对高度与基于计数构建的直方图基本相同。选择这种归一化是为了使直方图下的总面积等于1，我们可以通过查看直方图函数的输出来确认这一点：

```
In [4]: density, bins, patches = hist
        widths = bins[1:] - bins[:-1]
        (density * widths).sum()
Out[4]: 1.0
```

使用直方图作为密度估计器的问题之一是，区间大小和位置的选择可能导致具有定性不同特征的表示。例如，如果我们查看这个数据的一个只有20个点的版本，绘制区间的方式的选择可能导致对数据的完全不同的解释！考虑这个例子，可视化在图49-2中。

```
In [5]: x = make_data(20)
        bins = np.linspace(-5, 10, 10)

In [6]: fig, ax = plt.subplots(1, 2, figsize=(12, 4),
                           sharex=True, sharey=True,
                           subplot_kw={'xlim':(-4, 9),
                                       'ylim':(-0.02, 0.3)})
        fig.subplots_adjust(wspace=0.05)
        for i, offset in enumerate([0.0, 0.6]):
            ax[i].hist(x, bins=bins + offset, density=True)
            ax[i].plot(x, np.full_like(x, -0.01), '|k',
                       markeredgewidth=1)
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_555_0.png)

在左边，直方图清楚地表明这是一个双峰分布。在右边，我们看到一个单峰分布，带有一个长尾。如果没有看到前面的代码，你可能不会猜到这两个直方图是基于相同的数据构建的。考虑到这一点，你如何信任直方图所传达的直觉？我们又该如何改进这一点？

退一步讲，我们可以将直方图视为一堆方块，我们在数据集中的每个点上方，在每个区间内堆叠一个方块。让我们直接查看这一点（参见图49-3）。

```
In [7]: fig, ax = plt.subplots()
        bins = np.arange(-3, 8)
        ax.plot(x, np.full_like(x, -0.1), '|k',
                markeredgewidth=1)
        for count, edge in zip(*np.histogram(x, bins)):
            for i in range(count):
                ax.add_patch(plt.Rectangle(
```

### 核密度估计实践

核密度估计的自由参数是*核函数*，它指定了在每个点上放置的分布形状，以及*核带宽*，它控制每个点上核的大小。在实践中，有许多核函数可用于核密度估计：特别是，Scikit-Learn 的 KDE 实现支持六种核函数，你可以在文档的“密度估计”部分阅读相关内容。

虽然 Python 中有多个版本的 KDE 实现（特别是在 SciPy 和 statsmodels 包中），但我更喜欢使用 Scikit-Learn 的版本，因为它高效且灵活。它在 `sklearn.neighbors.KernelDensity` 估计器中实现，该估计器使用六种核函数之一和几十种距离度量之一来处理多维 KDE。由于 KDE 的计算可能相当密集，Scikit-Learn 估计器在底层使用基于树的算法，并且可以通过 atol（绝对容差）和 rtol（相对容差）参数在计算时间和精度之间进行权衡。核带宽可以使用 Scikit-Learn 的标准交叉验证工具来确定，我们很快就会看到。

让我们首先展示一个使用 Scikit-Learn KernelDensity 估计器复制先前图表的简单示例（见图 49-6）。

```python
In [10]: from sklearn.neighbors import KernelDensity

        # instantiate and fit the KDE model
        kde = KernelDensity(bandwidth=1.0, kernel='gaussian')
        kde.fit(x[:, None])

        # score_samples returns the log of the probability density
        logprob = kde.score_samples(x_d[:, None])

        plt.fill_between(x_d, np.exp(logprob), alpha=0.5)
        plt.plot(x, np.full_like(x, -0.01), '|k', markeredgewidth=1)
        plt.ylim(-0.02, 0.22);
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_559_0.png)

这里的结果经过归一化，使得曲线下面积等于 1。

### 通过交叉验证选择带宽

KDE 过程产生的最终估计可能对带宽的选择相当敏感，带宽是控制密度估计中偏差-方差权衡的旋钮。带宽过窄会导致高方差估计（即过拟合），单个点的存在与否会产生很大影响。带宽过宽会导致高偏差估计（即欠拟合），数据中的结构会被宽核冲淡。

统计学中有着悠久的历史，基于对数据相当严格的假设来快速估计最佳带宽的方法：例如，如果你查看 SciPy 和 statsmodels 包中的 KDE 实现，你会看到基于其中一些规则的实现。

在机器学习环境中，我们已经看到这种超参数调整通常通过交叉验证方法经验性地完成。考虑到这一点，Scikit-Learn 的 KernelDensity 估计器被设计成可以直接在包的标准网格搜索工具中使用。这里我们将使用 GridSearchCV 来优化前述数据集的带宽。由于我们处理的是如此小的数据集，我们将使用留一法交叉验证，它最小化了每次交叉验证试验中训练集大小的减少：

```python
In [11]: from sklearn.model_selection import GridSearchCV
         from sklearn.model_selection import LeaveOneOut

         bandwidths = 10 ** np.linspace(-1, 1, 100)
         grid = GridSearchCV(KernelDensity(kernel='gaussian'),
                             {'bandwidth': bandwidths},
                             cv=LeaveOneOut())
         grid.fit(x[:, None]);
```

现在我们可以找到使得分最大化的带宽选择（在这种情况下默认为对数似然）：

```python
In [12]: grid.best_params_
Out[12]: {'bandwidth': 1.1233240329780276}
```

最佳带宽恰好非常接近我们在前面示例图中使用的带宽，其中带宽为 1.0（即 `scipy.stats.norm` 的默认宽度）。

### 示例：非朴素贝叶斯

这个示例探讨了使用 KDE 的贝叶斯生成分类，并演示了如何使用 Scikit-Learn 架构创建自定义估计器。

在第 41 章中，我们探讨了朴素贝叶斯分类，其中我们为每个类创建一个简单的生成模型，并使用这些模型构建快速分类器。对于高斯朴素贝叶斯，生成模型是一个简单的轴对齐高斯分布。使用像 KDE 这样的密度估计算法，我们可以移除“朴素”元素，并为每个类使用更复杂的生成模型执行相同的分类。它仍然是贝叶斯分类，但不再是朴素的。

生成分类的一般方法如下：

1.  按标签分割训练数据。
2.  对于每组数据，拟合一个 KDE 以获得数据的生成模型。这允许你对于任何观测值 $x$ 和标签 $y$，计算似然 $P(x \mid y)$。
3.  根据训练集中每个类的样本数量，计算*类先验* $P(y)$。
4.  对于一个未知点 $x$，每个类的后验概率为 $P(y \mid x) \propto P(x \mid y)P(y)$。使该后验最大化的类就是分配给该点的标签。

该算法简单直观；更困难的部分是将其置于 Scikit-Learn 框架内，以便利用网格搜索和交叉验证架构。

这是在 Scikit-Learn 框架内实现该算法的代码；我们将在代码块之后逐步讲解：

```python
In [13]: from sklearn.base import BaseEstimator, ClassifierMixin

class KDEClassifier(BaseEstimator, ClassifierMixin):
    """Bayesian generative classification based on KDE
    
    Parameters
    ----------
    bandwidth : float
        the kernel bandwidth within each class
    kernel : str
        the kernel name, passed to KernelDensity
    """
    def __init__(self, bandwidth=1.0, kernel='gaussian'):
        self.bandwidth = bandwidth
        self.kernel = kernel
        
    def fit(self, X, y):
        self.classes_ = np.sort(np.unique(y))
        training_sets = [X[y == yi] for yi in self.classes_]
        self.models_ = [KernelDensity(bandwidth=self.bandwidth,
                                      kernel=self.kernel).fit(Xi)
                        for Xi in training_sets]
        self.logpriors_ = [np.log(Xi.shape[0] / X.shape[0])
                           for Xi in training_sets]
        return self
```

def predict_proba(self, X):
    logprobs = np.array([model.score_samples(X)
                         for model in self.models_]).T
    result = np.exp(logprobs + self.logpriors_)
    return result / result.sum(axis=1, keepdims=True)

def predict(self, X):
    return self.classes_[np.argmax(self.predict_proba(X), 1)]

### 自定义估计器的剖析

让我们逐步分析这段代码，并讨论其核心特性：

```
from sklearn.base import BaseEstimator, ClassifierMixin

class KDEClassifier(BaseEstimator, ClassifierMixin):
    """Bayesian generative classification based on KDE

    Parameters
    ----------
    bandwidth : float
        the kernel bandwidth within each class
    kernel : str
        the kernel name, passed to KernelDensity
    """
```

Scikit-Learn 中的每个估计器都是一个类，最方便的做法是让这个类继承自 `BaseEstimator` 类以及提供标准功能的相应混入类。例如，这里的 `BaseEstimator` 包含（除其他功能外）克隆/复制估计器以用于交叉验证过程所需的逻辑，而 `ClassifierMixin` 定义了此类程序使用的默认评分方法。我们还提供了一个文档字符串，它将被 IPython 的帮助功能捕获（参见第 1 章）。

接下来是类的初始化方法：

```
def __init__(self, bandwidth=1.0, kernel='gaussian'):
    self.bandwidth = bandwidth
    self.kernel = kernel
```

这是当使用 `KDEClassifier` 实例化对象时实际执行的代码。在 Scikit-Learn 中，初始化除了按名称将传递的值赋给 `self` 外，不应包含任何操作，这一点很重要。这是由于 `BaseEstimator` 中包含的逻辑需要用于克隆和修改估计器以进行交叉验证、网格搜索和其他功能。同样，`__init__` 的所有参数都应该是显式的：即应避免使用 `*args` 或 `**kwargs`，因为它们在交叉验证程序中无法被正确处理。

接下来是 `fit` 方法，我们在此处理训练数据：

```
def fit(self, X, y):
    self.classes_ = np.sort(np.unique(y))
    training_sets = [X[y == yi] for yi in self.classes_]
    self.models_ = [KernelDensity(bandwidth=self.bandwidth,
                                  kernel=self.kernel).fit(Xi)
                    for Xi in training_sets]
    self.logpriors_ = [np.log(Xi.shape[0] / X.shape[0])
                       for Xi in training_sets]
    return self
```

在这里，我们找到训练数据中的唯一类别，为每个类别训练一个 `KernelDensity` 模型，并根据输入样本的数量计算类别先验概率。最后，`fit` 应始终返回 `self`，以便我们可以链式调用命令。例如：

```
label = model.fit(X, y).predict(X)
```

请注意，`fit` 的每个持久化结果都存储在带有尾随下划线的属性中（例如 `self.logpriors_`）。这是 Scikit-Learn 中使用的一种约定，这样你可以快速扫描估计器的成员（使用 IPython 的制表符补全功能），并准确看到哪些成员是根据训练数据拟合的。

最后，我们有了在新数据上预测标签的逻辑：

```
def predict_proba(self, X):
    logprobs = np.vstack([model.score_samples(X)
                          for model in self.models_]).T
    result = np.exp(logprobs + self.logpriors_)
    return result / result.sum(axis=1, keepdims=True)

def predict(self, X):
    return self.classes_[np.argmax(self.predict_proba(X), 1)]
```

因为这是一个概率分类器，我们首先实现 `predict_proba`，它返回一个形状为 `[n_samples, n_classes]` 的类别概率数组。该数组的条目 `[i, j]` 是样本 `i` 属于类别 `j` 的后验概率，通过将似然乘以类别先验并进行归一化计算得出。

`predict` 方法使用这些概率，并简单地返回概率最大的类别。

### 使用我们的自定义估计器

让我们在一个我们之前见过的问题上尝试这个自定义估计器：手写数字的分类。在这里，我们将加载数字数据，并使用 `GridSearchCV` 元估计器计算一系列候选带宽的交叉验证分数（请回顾第 39 章）：

```
In [14]: from sklearn.datasets import load_digits
        from sklearn.model_selection import GridSearchCV

        digits = load_digits()

        grid = GridSearchCV(KDEClassifier(),
                           {'bandwidth': np.logspace(0, 2, 100)})
        grid.fit(digits.data, digits.target);
```

接下来，我们可以绘制交叉验证分数随带宽变化的曲线（见图 49-7）。

```
In [15]: fig, ax = plt.subplots()
        ax.semilogx(np.array(grid.cv_results_['param_bandwidth']),
                    grid.cv_results_['mean_test_score'])
        ax.set(title='KDE Model Performance', ylim=(0, 1),
               xlabel='bandwidth', ylabel='accuracy')
        print(f'best param: {grid.best_params_}')
        print(f'accuracy = {grid.best_score_}')
Out[15]: best param: {'bandwidth': 6.135907273413174}
         accuracy = 0.9677298050139276
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_564_0.png)

图 49-7. 基于 KDE 的贝叶斯分类器的验证曲线

这表明我们的 KDE 分类器达到了超过 96% 的交叉验证准确率，而朴素贝叶斯分类器的准确率约为 80%：

```
In [16]: from sklearn.naive_bayes import GaussianNB
        from sklearn.model_selection import cross_val_score
        cross_val_score(GaussianNB(), digits.data, digits.target).mean()
Out[16]: 0.8069281956050759
```

此类生成分类器的一个好处是结果的可解释性：对于每个未知样本，我们不仅得到概率分类，还得到了我们与之比较的点分布的*完整模型*！如果需要，这为特定分类的原因提供了一个直观的窗口，而像 SVM 和随机森林这样的算法往往会掩盖这些原因。

如果你想进一步深入，这里有一些可以改进我们的 KDE 分类器模型的想法：

- 你可以允许每个类别的带宽独立变化。
- 你可以优化这些带宽，不是基于它们的预测分数，而是基于每个类别内生成模型下训练数据的似然（即使用 `KernelDensity` 本身的分数，而不是全局预测准确率）。

最后，如果你想练习构建自己的估计器，你可以尝试使用高斯混合模型而不是 KDE 来构建一个类似的贝叶斯分类器。

## 第 50 章
应用：人脸检测流水线

本书的这一部分探讨了机器学习的一些核心概念和算法。但将这些概念转化为现实世界的应用可能是一个挑战。现实世界的数据集是嘈杂且异构的；它们可能有缺失特征，并且数据可能难以映射到一个干净的 `[n_samples, n_features]` 矩阵。在应用此处讨论的任何方法之前，你必须首先从数据中提取这些特征：没有适用于所有领域的通用公式，因此这正是你作为数据科学家必须运用自己的直觉和专业知识的地方。

机器学习一个有趣且引人注目的应用是图像，我们已经看到了一些使用像素级特征进行分类的例子。同样，现实世界的数据很少如此均匀，简单的像素并不适用：这导致了大量关于图像数据*特征提取*方法的文献（参见第 40 章）。

在本章中，我们将介绍一种这样的特征提取技术：方向梯度直方图（HOG），它将图像像素转换为一种向量表示，这种表示对广泛信息性的图像特征敏感，而不受照明等混淆因素的影响。我们将使用这些特征来开发一个简单的人脸检测流水线，使用我们在本书这一部分中见过的机器学习算法和概念。

我们从标准导入开始：

```
In [1]: %matplotlib inline
    import matplotlib.pyplot as plt
    plt.style.use('seaborn-whitegrid')
    import numpy as np
```

### HOG 特征

HOG 是一种直观的特征提取方法，最初用于图像中的行人识别。其步骤如下：

1.  可选地对图像进行预归一化。这使得特征对光照变化具有鲁棒性。
2.  使用两个对水平和垂直亮度梯度敏感的滤波器对图像进行卷积。这些滤波器能够捕捉边缘、轮廓和纹理信息。
3.  将图像划分为预定大小的单元格，并计算每个单元格内梯度方向的直方图。
4.  通过与相邻单元格块进行比较，对每个单元格中的直方图进行归一化。这进一步抑制了图像中光照变化的影响。
5.  根据每个单元格中的信息构建一维特征向量。

Scikit-Image 项目内置了一个快速的 HOG 提取器，我们可以相对快速地尝试它，并可视化每个单元格内的方向梯度（参见图 50-1）。

```python
from skimage import data, color, feature
import skimage.data

image = color.rgb2gray(data.chelsea())
hog_vec, hog_vis = feature.hog(image, visualize=True)

fig, ax = plt.subplots(1, 2, figsize=(12, 6),
                       subplot_kw=dict(xticks=[], yticks=[]))
ax[0].imshow(image, cmap='gray')
ax[0].set_title('input image')

ax[1].imshow(hog_vis)
ax[1].set_title('visualization of HOG features');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_567_0.png)

### HOG 实战：一个简单的人脸检测器

利用这些 HOG 特征，我们可以使用任何 Scikit-Learn 估计器构建一个简单的人脸检测算法；这里我们将使用线性支持向量机（如果需要复习，请回顾第 43 章）。步骤如下：

1.  获取一组人脸图像缩略图，构成“正”训练样本。
2.  获取一组非人脸图像缩略图，构成“负”训练样本。
3.  从这些训练样本中提取 HOG 特征。
4.  在这些样本上训练一个线性 SVM 分类器。
5.  对于一张“未知”图像，使用滑动窗口遍历图像，利用模型评估每个窗口是否包含人脸。
6.  如果检测结果重叠，则将它们合并为一个窗口。

让我们逐步进行并尝试一下。

#### 1. 获取一组正训练样本

我们将首先找到一些显示各种人脸的正训练样本。我们有一组易于使用的数据——Labeled Faces in the Wild 数据集，可以通过 Scikit-Learn 下载：

```python
In [3]: from sklearn.datasets import fetch_lfw_people
        faces = fetch_lfw_people()
        positive_patches = faces.images
        positive_patches.shape
Out[3]: (13233, 62, 47)
```

这为我们提供了 13,000 张人脸图像样本用于训练。

#### 2. 获取一组负训练样本

接下来，我们需要一组大小相似但*不*包含人脸的缩略图。一种获取方法是取任意输入图像语料库，并从中以各种比例提取缩略图。这里我们将使用 Scikit-Image 附带的一些图像，以及 Scikit-Learn 的 PatchExtractor：

```python
In [4]: data.camera().shape
Out[4]: (512, 512)

In [5]: from skimage import data, transform

        imgs_to_use = ['camera', 'text', 'coins', 'moon',
                       'page', 'clock', 'immunohistochemistry',
                       'chelsea', 'coffee', 'hubble_deep_field']
        raw_images = (getattr(data, name)() for name in imgs_to_use)
        images = [color.rgb2gray(image) if image.ndim == 3 else image
                  for image in raw_images]
```

```python
In [6]: from sklearn.feature_extraction.image import PatchExtractor

        def extract_patches(img, N, scale=1.0, patch_size=positive_patches[0].shape):
            extracted_patch_size = tuple((scale * np.array(patch_size)).astype(int))
            extractor = PatchExtractor(patch_size=extracted_patch_size,
                                       max_patches=N, random_state=0)
            patches = extractor.transform(img[np.newaxis])
            if scale != 1:
                patches = np.array([transform.resize(patch, patch_size)
                                    for patch in patches])
            return patches

        negative_patches = np.vstack([extract_patches(im, 1000, scale)
                                      for im in images for scale in [0.5, 1.0, 2.0]])
        negative_patches.shape
Out[6]: (30000, 62, 47)
```

我们现在有 30,000 个不包含人脸的合适图像块。让我们可视化其中一些，以了解它们的样子（参见图 50-2）。

```python
In [7]: fig, ax = plt.subplots(6, 10)
        for i, axi in enumerate(ax.flat):
            axi.imshow(negative_patches[500 * i], cmap='gray')
            axi.axis('off')
```

我们希望这些样本能够充分覆盖算法可能遇到的“非人脸”空间。

![](img/58a4eafa216fc6eb4342ecab236a2d16_570_0.png)

图 50-2. 不包含人脸的负图像块

#### 3. 合并集合并提取 HOG 特征

现在我们有了这些正样本和负样本，可以将它们合并并计算 HOG 特征。这一步需要一些时间，因为涉及对每张图像进行非平凡的计算：

```python
In [8]: from itertools import chain
        X_train = np.array([feature.hog(im)
                           for im in chain(positive_patches,
                                           negative_patches)])
        y_train = np.zeros(X_train.shape[0])
        y_train[:positive_patches.shape[0]] = 1

In [9]: X_train.shape
Out[9]: (43233, 1215)
```

我们得到了 43,000 个训练样本，每个样本有 1,215 个维度，现在我们的数据已经可以输入 Scikit-Learn 了！

#### 4. 训练支持向量机

接下来，我们使用这里探索的工具来创建一个缩略图块的分类器。对于这种高维二元分类任务，线性支持向量机是一个不错的选择。我们将使用 Scikit-Learn 的 LinearSVC，因为与 SVC 相比，它在处理大量样本时通常具有更好的扩展性。

不过，首先让我们使用一个简单的高斯朴素贝叶斯估计器来快速获得一个基线：

```python
In [10]: from sklearn.naive_bayes import GaussianNB
         from sklearn.model_selection import cross_val_score

         cross_val_score(GaussianNB(), X_train, y_train)
Out[10]: array([0.94795883, 0.97143518, 0.97224471, 0.97501735, 0.97374508])
```

我们看到，在训练数据上，即使是一个简单的朴素贝叶斯算法也能达到 95% 以上的准确率。让我们尝试支持向量机，并对 C 参数的几个选择进行网格搜索：

```python
In [11]: from sklearn.svm import LinearSVC
         from sklearn.model_selection import GridSearchCV
         grid = GridSearchCV(LinearSVC(), {'C': [1.0, 2.0, 4.0, 8.0]})
         grid.fit(X_train, y_train)
         grid.best_score_
Out[11]: 0.9885272620319941

In [12]: grid.best_params_
Out[12]: {'C': 1.0}
```

这将我们的准确率提升到接近 99%。让我们取最佳估计器，并在完整数据集上重新训练它：

```python
In [13]: model = grid.best_estimator_
         model.fit(X_train, y_train)
Out[13]: LinearSVC()
```

#### 5. 在新图像中查找人脸

现在我们有了这个模型，让我们抓取一张新图像，看看模型表现如何。为简单起见，我们将使用图 50-3 所示宇航员图像的一部分（有关此部分的讨论，请参见下一节），并在其上运行滑动窗口，评估每个图像块：

```python
In [14]: test_image = skimage.data.astronaut()
         test_image = skimage.color.rgb2gray(test_image)
         test_image = skimage.transform.rescale(test_image, 0.5)
         test_image = test_image[:160, 40:180]

         plt.imshow(test_image, cmap='gray')
         plt.axis('off');
```

![](img/58a4eafa216fc6eb4342ecab236a2d16_572_0.png)

图 50-3. 我们将尝试定位人脸的图像

接下来，让我们创建一个遍历此图像块的窗口，并为每个图像块计算 HOG 特征：

```python
In [15]: def sliding_window(img, patch_size=positive_patches[0].shape,
                     istep=2, jstep=2, scale=1.0):
             Ni, Nj = (int(scale * s) for s in patch_size)
             for i in range(0, img.shape[0] - Ni, istep):
                 for j in range(0, img.shape[1] - Ni, jstep):
                     patch = img[i:i + Ni, j:j + Nj]
                     if scale != 1:
                         patch = transform.resize(patch, patch_size)
                     yield (i, j), patch

         indices, patches = zip(*sliding_window(test_image))
         patches_hog = np.array([feature.hog(patch) for patch in patches])
         patches_hog.shape
Out[15]: (1911, 1215)
```

最后，我们可以使用这些具有 HOG 特征的图像块，并利用我们的模型评估每个图像块是否包含人脸：

```python
In [16]: labels = model.predict(patches_hog)
         labels.sum()
Out[16]: 48.0
```

我们看到，在近 2,000 个图像块中，我们找到了 48 个检测结果。让我们利用这些图像块的信息，在测试图像上显示它们的位置，将其绘制为矩形（参见图 50-4）。

```python
In [17]: fig, ax = plt.subplots()
         ax.imshow(test_image, cmap='gray')
         ax.axis('off')
```

### 注意事项与改进

如果你深入研究前面的代码和示例，就会发现我们还有不少工作要做，才能声称拥有一个可用于生产环境的人脸检测器。我们目前的做法存在几个问题，也有几处可以改进的地方。具体来说：

*我们的训练集，尤其是负样本特征，并不十分完整*

核心问题在于，训练集中缺少许多类似人脸的纹理，因此我们当前的模型非常容易产生误报。如果你在*完整*的宇航员图像上尝试该算法，就能看到这一点：当前模型会在图像的其他区域产生许多错误检测。

我们或许可以通过向负样本训练集中添加更多样化的图像来解决这个问题，这可能会带来一些改善。另一个选择是采用更有针对性的方法，例如*难负例挖掘*，即我们取一组分类器未曾见过的新图像，找出所有代表误报的图像块，并在重新训练分类器之前，将它们明确地作为负样本添加到训练集中。

### 我们当前的流程只在单一尺度上进行搜索

按照目前的写法，我们的算法会遗漏那些尺寸不接近 62 × 47 像素的人脸。这个问题可以通过使用不同尺寸的滑动窗口，并在将每个图像块输入模型之前使用 `skimage.transform.resize` 调整其大小来直接解决。事实上，这里使用的 `sliding_window` 工具在设计时已经考虑到了这一点。

### 我们应该合并重叠的检测块

对于一个可用于生产环境的流程，我们不希望对同一张脸产生 30 个检测结果，而是需要通过某种方式将重叠的检测组缩减为单个检测。这可以通过无监督聚类方法（例如均值漂移聚类就是一个很好的候选方案）或通过程序化方法（如*非极大值抑制*，这是机器视觉中常用的一种算法）来实现。

### 流程应该精简

一旦解决了上述问题，最好还能创建一个更精简的流程，用于处理训练图像和预测滑动窗口输出。这正是 Python 作为数据科学工具大放异彩的地方：只需稍加努力，我们就能将原型代码封装成一个设计良好的面向对象 API，让用户能够轻松使用。我将此留作一个所谓的“读者练习”。

### 更近期的进展：深度学习

最后，我应该补充一点，在机器学习领域，HOG 和其他程序化特征提取方法并非总是被使用。相反，许多现代目标检测流程使用的是深度神经网络的变体（通常被称为*深度学习*）：一种理解神经网络的方式是，将其视为从数据中确定最优特征提取策略的估计器，而不是依赖用户的直觉。

尽管该领域近年来取得了惊人的成果，但深度学习在概念上与前面章节探讨的机器学习模型并无太大不同。主要的进步在于能够利用现代计算硬件（通常是强大的机器集群）在更大的训练数据集上训练更灵活的模型。但尽管规模不同，最终目标却非常相似：从数据中构建模型。

如果你有兴趣进一步探索，下一节的参考文献列表应该能提供一个有用的起点！

### 更多机器学习资源

本书的这一部分是对 Python 中机器学习的快速概览，主要使用 Scikit-Learn 库中的工具。尽管这些章节篇幅不短，但仍不足以涵盖许多有趣且重要的算法、方法和讨论。在这里，我想为那些有兴趣的人推荐一些资源，以了解更多关于 Python 中机器学习的知识：

*Scikit-Learn 网站*
Scikit-Learn 网站拥有令人印象深刻的文档和示例广度，涵盖了此处讨论的一些模型以及更多内容。如果你想对最重要且常用的机器学习算法有一个简要的了解，这是一个很好的起点。

*SciPy、PyCon 和 PyData 教程视频*
Scikit-Learn 和其他机器学习主题是许多以 Python 为重点的会议系列教程环节的常年热门，特别是 PyCon、SciPy 和 PyData 会议。这些会议大多免费在线发布其主题演讲、演讲和教程的视频，你应该能够通过合适的网络搜索（例如“PyCon 2022 videos”）轻松找到它们。

*《Python 机器学习入门》（Introduction to Machine Learning with Python），作者：Andreas C. Müller 和 Sarah Guido（O’Reilly）*
本书涵盖了这些章节中讨论的许多机器学习基础知识，但其特别相关之处在于涵盖了 Scikit-Learn 的更高级功能，包括额外的估计器、模型验证方法和流水线。

*《PyTorch 和 Scikit-Learn 机器学习》（Machine Learning with PyTorch and Scikit-Learn），作者：Sebastian Raschka（Packt）*
Sebastian Raschka 的最新著作从这些章节涵盖的一些基础主题开始，但更深入地展示了这些概念如何应用于使用著名的 PyTorch 库的更复杂、计算密集型的深度学习和强化学习模型。

## 索引

符号
& (与号), 78
* (星号), 8
: (冒号), 45
? (问号), 5
?? (双问号), 6
_ (下划线) 快捷方式, 16
| (运算符), 78

A
绝对值函数, 55
aggregate() 方法, 172
聚合
直接从对象计算, 58
多维, 61
用聚合总结一组值, 63
聚合 (NumPy), 60-64
最小值和最大值, 61
多维聚合, 61
总统平均身高示例, 63
对数组中的值求和, 60
各种函数, 62
聚合 (Pandas), 164-175
groupby() 操作, 167-175
用于聚合的行星数据集, 165
简单聚合, 165-175
赤池信息量准则 (AIC), 523-524
算法效率，数据集大小与, 87
Altair, 351
与号 (&), 78
Anaconda, xxii
and 关键字, 78
图表注释, 294-301
箭头, 298-301
节假日/美国出生示例, 294-296
变换与文本位置, 296-298
API (参见 Estimator API)
append() 方法，Pandas 与 Python 对比, 150
apply() 方法, 173
算术运算符, 53
数组
访问单行/列, 46
算术运算符, 53
属性, 44
基础, 43-50
布尔型, 74-78
广播, 65-71
居中, 70
数组上的计算, 51-59
连接, 49-50, 146
创建副本, 47
从 Python 列表创建, 39
从头创建, 40
数据作为, 33
DataFrame 对象作为, 105
由数组构建的 DataFrame 对象, 107
固定类型, 39
Index 对象作为不可变数组, 108
Index 对象与数组对比, 108
索引：访问单个元素, 44
重塑, 48
Series 对象与数组对比, 102
切片, 45-48
切片多维子数组, 46
切片一维子数组, 45
指定输出到, 57
分割, 50
标准数据类型, 41
结构化, 94-98
子数组作为无拷贝视图, 47
对数组中的值求和, 60
通用函数, 51-59
箭头, 298-301
asfreq() 方法, 203-205
星号 (*), 8
%automagic, 21
automagic 函数, 21
坐标轴限制, 238-240

B
袋装法, 456
带宽 (参见核带宽)
条 (|) 运算符, 78
条形图, 340
基函数回归, 407, 422-425
高斯基函数, 424-425
多项式基函数, 422
贝叶斯定理, 410
贝叶斯分类, 410, 535-540
贝叶斯信息量准则 (BIC), 523
Bayesian Methods for Hackers 样式表, 318
偏差-方差权衡
核带宽与, 535
模型选择与, 389-391
自行车流量预测
线性回归, 429-434
时间序列, 208-214
二元通用函数, 53
分箱, 264
位逻辑运算符, 76
Bokeh, 351
布尔数组
布尔运算符与, 76
计算布尔数组中的条目数, 75
布尔掩码, 72-79
布尔数组作为, 77
降雨量统计, 72
使用布尔数组, 77
布尔运算符, 76
广播, 65-71
将二维数组加到一维数组, 68
基础, 65-66
居中数组, 70
定义, 59, 65
绘制二维函数, 71
实践中, 70

C
分类数据, 402
分类图, 338
类别标签 (用于数据点), 356
分类任务
定义, 356
机器学习, 356-359
聚类, 356
基础, 363-364
高斯混合模型, 377, 512-527
k-均值, 363, 496-511
代码
用于确定执行时间的魔术命令, 14
用于运行外部代码的魔术命令, 13
性能分析与计时, 26-31
代码片段计时, 27
决定系数, 390
冒号 (:), 45
颜色压缩, 507-511
色标
颜色限制与扩展, 280
颜色映射选择, 277-282
自定义, 276-284
离散, 281
手写数字示例, 282-284
颜色映射, 277-282
列
访问单列, 46
索引, 169
用于列的 MultiIndex, 138
沿列排序数组, 89
后缀关键字与重叠名称, 158
按列操作, 218-220
命令历史快捷方式, 10
比较运算符, 73-74
连接
数组, 49-50, 146
使用 pd.concat(), 147-150
混淆矩阵, 381
等高线图, 255-266
密度与, 255-266
三维函数, 255-260
三维图, 323-324

### D

Conway, Drew, xix
交叉验证, 386-401

深色背景样式表, 319

数据
- 作为数组, 33
- 缺失值 (参见 缺失数据)

数据表示 (Scikit-Learn 包), 367-370
- 数据作为表格, 367
- 特征矩阵, 368
- 目标数组, 368-370

数据科学, 定义, xix

数据类型, 35-41
- 固定类型数组, 39
- 整数, 36
- 列表, 37-39
- NumPy, 41

DataFrame 对象 (Pandas), 104-107
- 构造, 106
- 数据选择, 113
- 定义, 99
- 作为字典, 113
- 作为广义 NumPy 数组, 105
- 索引对齐, 120
- 掩码, 117
- 多重索引, 140
- 与 Series 对象之间的操作, 121
- 切片, 116
- 作为专用字典, 106
- 作为二维数组, 115-116

DataFrame.eval() 方法, 218-220
- 赋值, 219
- 局部变量, 219

DataFrame.query() 方法, 220

数据集
- 追加, 150
- 合并, 145-150
- 合并/连接, 151-163

datetime 模块, 195

datetime64 数据类型, 196-197

dateutil 模块, 195

%debug, 24

调试, 22-26

决策树, 451-456
- 创建, 452-455
- 过拟合, 455

深度学习, 549

密度估计器
- 高斯混合模型, 520-527
- 直方图作为, 528
- KDE (参见 核密度估计)

describe() 方法, 170

开发, IPython
- 性能分析与计时, 26-31
- 分析完整脚本, 28
- 代码片段计时, 27

字典
- DataFrame 作为其特化, 106
- 由字典列表构造的 DataFrame 对象, 106
- Pandas Series 对象与之对比, 103

数字, 识别 (参见 光学字符识别)

降维, 283
- 机器学习, 364-365
- 主成分分析, 466

判别分类, 435-437

文档, 访问
- IPython, 4, 100
- Pandas, 100

双问号 (??), 6

dropna() 方法, 129

动态类型, 35

### E

特征脸, 473-476

集成估计器/方法, 451

集成学习器, 451

误差线, 251

误差 (参见 不确定性, 可视化)

Estimator API, 370-378
- 基础, 371
- 鸢尾花分类示例, 375
- 鸢尾花聚类示例, 377
- 鸢尾花降维示例, 376
- 简单线性回归示例, 372-375

eval() 函数, 216-220
- DataFrame.eval() 方法与, 218-220
- pd.eval() 函数与, 217-220
- 何时使用, 220

异常, 控制, 22

期望最大化 (E-M) 算法
- 高斯混合模型作为其推广, 516-520
- k-means 聚类与, 498-504
- 局限性, 500-504

解释方差比, 470

指数, 56

外部代码, 用于运行的魔术命令, 13

get_dummies() 方法, 189

ggplot 样式表, 318

GMMs (参见 高斯混合模型)

GPR (高斯过程回归), 253

灰度样式表, 319

GroupBy 聚合, 176

GroupBy 对象, 169-171
- aggregate() 方法, 172
- apply() 方法, 173
- 列索引, 169
- 分派方法, 170
- filter() 方法, 172
- 遍历分组, 170
- transform() 方法, 173

groupby() 操作 (Pandas), 167-175
- GroupBy 对象与, 169-171
- 分组示例, 175
- 数据透视表与之对比, 176
- 分割键规范, 174
- 分割-应用-合并示例, 167-169

### F

人脸识别
- 方向梯度直方图, 541-549
- Isomap, 489-493
- 主成分分析, 473-476
- 支持向量机, 445-450

分面直方图, 336

花式索引, 80-87
- 基础, 80
- 数据分箱, 85
- 与其他索引方案结合, 81
- 修改值, 84
- 选择随机点, 82

特征工程, 402-409
- 类别特征, 402
- 派生特征, 405-408
- 图像特征, 405
- 缺失数据填充, 408
- 处理管道, 409
- 文本特征, 404-405

特征, 数据点, 356

特征矩阵, 368

fillna() 方法, 129, 130

filter() 方法, 172

FiveThirtyEight 样式表, 317

固定类型数组, 39

### G

高斯基函数, 424-425

高斯混合模型 (GMMs), 512-527
- 选择协方差类型, 520
- 用于聚类, 377
- 纠正过拟合, 523
- 密度估计算法, 520-524
- E-M 推广, 516-520
- 手写数据生成示例, 524-527
- 解决 k-means 弱点, 512-515
- 核密度估计与, 528

高斯朴素贝叶斯分类, 375, 381, 411-414, 546

高斯过程回归 (GPR), 253

生成模型, 411

get() 操作, 189

### H

手写数字, 识别 (参见 光学字符识别)

困难负样本挖掘, 548

帮助
- IPython, 4
- 魔术函数, 15

help() 函数, 5

六边形分箱, 264

层次索引, 132-144
- (另见 MultiIndex 类型)
- 在一维 Series 中, 132-135
- 使用 Python 元组作为键, 133
- 重新排列多重索引, 141-144
- unstack() 方法, 134

方向梯度直方图 (HOG)
- 注意事项与改进, 548-549
- 用于人脸检测管道, 541-549
- 特征, 542
- 简单人脸检测器, 543-548

直方图, 260-266
- 数据分箱创建, 85
- 分面, 336
- 核密度估计与, 264, 528-533
- 手动自定义, 312-314
- plt.hexbin() 函数, 264
- plt.hist2d() 函数, 263
- Seaborn, 333-335
- 简单, 260-262
- 二维, 263-266

%history, 17

HOG (参见 方向梯度直方图)

留出集, 385

Holo Views, 351

Hunter, John, 223

超参数, 373
- (另见 模型验证)

帮助与文档, 4
输入/输出历史, 15-18
Shell 中的键盘快捷键, 9-12
启动 Jupyter notebook, 4
启动 shell, 3
学习资源, 31
魔术命令, 13-15
notebook (参见 Jupyter notebook)
从 shell 绘图, 227
性能分析与计时, 26-31
Shell 命令, 18-21
与 Shell 相关的魔术命令, 20
网络资源, 31
通配符匹配, 8

### I

iloc 属性 (Pandas), 112

图像, 为机器学习分析编码, 405

不可变数组, Index 对象作为, 108

导入, 制表符补全, 8

In 对象, IPython, 15

索引对齐
- 在 DataFrame 中, 120
- 在 Series 中, 119

Index 对象 (Pandas), 108
- 作为不可变数组, 108
- 作为有序集合, 108

索引
- 花式 (参见 花式索引)
- 层次 (参见 层次索引)
- NumPy 数组: 访问单个元素, 44
- Pandas, 110-117

IndexSlice 对象, 141

指示变量, 189

内连接, 157

输入/输出历史, IPython, 15-18
- In 和 Out 对象, 15
- 与 Shell 相关的魔术命令, 20
- 抑制输出, 17
- 下划线快捷方式与先前输出, 16

安装, Python, xxii

整数, Python, 36

IPython
- 使用 ? 访问文档, 5
- 使用 ?? 访问源代码, 6
- Shell 中的命令行命令, 18
- 控制异常, 22
- 调试, 24-26
- 文档, 4
- 增强的交互功能, 13-21
- 错误处理, 22-26
- 使用制表符补全探索模块, 7-9

鸢尾花数据集
- 分类, 375
- 聚类, 377
- 降维, 376
- 成对图, 335
- 散点图, 249
- 作为表格, 367
- 可视化, 369

isnull() 方法, 128

Isomap
- 降维, 365, 380
- 人脸数据, 489-493

### J

jet 颜色映射, 278

连接, 149
- (另见 合并)
- 类别, 152-154
- 数据集, 151-163
- 多对一, 153
- 一对一, 152
- 集合运算, 157

联合分布, 339

Jupyter notebook, 1
- 调试, 24-26
- 启动, 4
- 从 notebook 绘图, 227

### K

k-means 聚类, 363, 496-511
- 基础, 496-498
- 颜色压缩示例, 507-511
- 期望最大化算法, 498-504
- 高斯混合模型作为解决其弱点的方法, 512-515
- 简单数字数据应用, 504-507

k-近邻分类器, 90-93

核 (定义), 533

核带宽
- 定义, 533
- 通过交叉验证选择, 535

核密度估计 (KDE), 528-540
- 通过交叉验证选择带宽, 535
- 贝叶斯生成分类, 535-540
- 自定义估计器, 537-540
- 直方图与, 528-533
- Matplotlib, 264
- 实践中, 533-534
- Seaborn, 334

核 SVM, 441-443

核变换, 442

核技巧, 443

键盘快捷键, IPython shell, 9-12
- 命令历史, 10
- 导航, 10
- 文本输入, 10

Knuth, Donald, 26

标签, 240

线条颜色与样式, 235-238

Matplotlib, 232-242

逐行性能分析, 29

线性回归 (在机器学习中), 419-434
- 基函数回归, 422-425
- 正则化, 425-429
- 西雅图自行车流量预测示例, 429-434
- 简单, 419-422

列表, Python
- 关于, 37-39
- 从列表创建数组, 39

loc 属性 (Pandas), 112

局部线性嵌入 (LLE), 486-487

对数, 56

%lprun, 29

%lsmagic, 15

### L

标签/标记
- 分类任务, 356-359
- 聚类, 363-364
- 降维与, 364-365
- 隐藏刻度或标签, 304-305
- 回归任务, 359-363
- 简单线图, 240

Lasso 正则化 (L1 正则化), 428

学习曲线
- 计算, 395-399
- Scikit-Learn, 398

左连接, 158

left_index 关键字, 155-157

图例, 绘图
- 选择元素, 270
- 自定义, 267-274
- 同一坐标轴上的多个图例, 274
- 点大小, 272

级别, 命名, 137

线图
- 坐标轴限制, 238-240

### M

机器学习, 353
- 基础, 355-366
- 类别, 355
- 分类任务, 356-359
- 聚类, 363-364
- 决策树与随机森林, 451-462
- 定义, 355
- 降维, 364-365
- 教育资源, 550
- 人脸检测管道, 541-549
- 特征工程, 402-409
- 高斯混合模型, 512-527
- 超参数与模型验证, 384-401
- k-means 聚类, 496-511
- 核密度估计, 528-540
- 线性回归, 419-434
- 流形学习, 477-495
- 朴素贝叶斯分类, 410-418
- 主成分分析, 463-476
- 定性示例, 356-365
- 回归任务, 359-363
- Scikit-Learn 基础, 367-383
- 监督学习, 356
- 支持向量机, 435-450
- 无监督学习, 356

%magic, 15

魔术命令, 13-15

代码执行计时，14
帮助命令，15
IPython 输入/输出历史，15-18
运行外部代码，13
与 shell 相关，20

样式表，316-320
文本和注释，294-301
三维函数可视化，255-260
三维绘图，321-331
刻度自定义，302-311
不确定性可视化，251-254
使用 Seaborn 进行可视化，332-351

流形学习，477-495
    优点/缺点，488
    在人脸数据上应用 Isomap，489-493
    定义，477
    HELLO 函数，478
    k-means 聚类（参见 k-means 聚类）
    多维缩放，479-486
    可视化数字中的结构，493-495

%matplotlib，227
max() 函数，61
MDS（参见多维缩放）
%memit，30
内存使用，性能分析，30

多对一连接，153

最大化边距，437-445

掩码，117
    （另请参阅布尔掩码）
    布尔数组，77
    布尔掩码，72-79

合并键
    on 关键字，154
    规范，154-157

合并，151-163
    （另请参阅连接）
    键规范，154-157
    关系代数与，151
    美国各州人口数据示例，159-163

MATLAB 风格接口，230

Matplotlib，223
    折线图的坐标轴限制，238-240
    通过 rcParams 更改默认值，314
    颜色条自定义，276-284
    配置和样式表，312-320
    密度图和等高线图，255-266
    通用技巧，225-231
    注意事项，242
    直方图、分箱和密度，260-266
    导入，225
    接口，230-231
    为简单折线图添加标签，240
    线条颜色和样式，235-238
    MATLAB 风格接口，230
    多子图，285-293
    绘图的对象层次结构，302
    面向对象接口，231
    绘图自定义，312-314
    绘图显示上下文，226-231
    绘图图例自定义，267-274
    从脚本绘图，226
    从 IPython notebook 绘图，227
    从 IPython shell 绘图，227
    资源和文档，350
    将图形保存到文件，228
    Seaborn 与，332-351
    设置样式，225
    简单折线图，232-242
    简单散点图，244-254

min() 函数，61
Miniconda，xxii

缺失数据
    特征工程与，409
    处理，123-131
    NaN，125
    None，125
    在 Pandas 中对空值进行操作，128-131
    约定中的权衡，123

莫比乌斯带，330

%mode，22

模型（定义），357

模型参数（定义），357

模型选择，388-395
    偏差-方差权衡，389-391
    Scikit-Learn 中的验证曲线，391-395

模型验证，384-401
    偏差-方差权衡，389-391
    交叉验证，386-388
    网格搜索示例，400-401
    留出集，385
    学习曲线，395-399
    模型选择，388-395
    朴素方法，385
    验证曲线，391-395

模块，IPython，7-9

%mprun，30

多索引（参见层次化索引）

多维缩放（MDS），479-486
    基础，479-482
    局部线性嵌入与，486-487
    作为流形学习，482
    非线性嵌入，484-486

MultiIndex 类型，132-135
    用于列，138
    创建方法，136-138
    显式构造函数，136
    数据的额外维度，134
    索引设置/重置，143
    索引和切片，138-141
    keys 选项，149
    级别名称，137
    多重索引 DataFrame，140
    多重索引 Series，139
    重新排列，141-144
    有序/无序索引，141
    堆叠/拆堆索引，143

多项式朴素贝叶斯分类，414-417

### N

朴素贝叶斯分类，410-418
    优点/缺点，417
    贝叶斯分类与，410
    高斯，411-414
    多项式，414-417
    文本分类示例，414-417

NaN（非数字）值，107，120，125

导航快捷键，10

神经网络，549

噪声过滤，PCA 作为，471-473

None 对象，125

非线性嵌入，MDS 与，484-486

notnull() 方法，128

np.argsort() 函数，89

np.concatenate() 函数，49，146

np.sort() 函数，89

空值，128-131
    检测，128
    删除，129-130
    填充，130

可空数据类型，127

NumPy，33
    聚合，60-64
    数组属性，44
    数组基础，43-50
    数组索引：访问单个元素，44
    数组切片：访问子数组，45
    布尔掩码，72-79
    广播，65-71
    比较运算符作为 ufunc，73-74
    数组上的计算，51-59
    Python 中的数据类型，35-41
    datetime64 数据类型，196-197
    文档，34
    花式索引，80-87
    关键字 and/or 与运算符 &/|，78
    数组排序，88-93
    标准数据类型，41
    结构化数组，94-98
    通用函数，51-59

### O

面向对象接口，231

偏移量，时间序列，201-202

on 关键字，154

独热编码，403

一对一连接，152

光学字符识别
    数字分类，381-382
    高斯混合模型，524-526
    k-means 聚类，504-507
    加载/可视化数字数据，378-380
    主成分分析作为噪声过滤，471-473
    主成分分析用于可视化，467-473
    用于分类数字的随机森林，459-461
    Scikit-Learn 应用，378-382
    可视化数字中的结构，493-495

or 关键字，78

有序集合，Index 对象作为，108

Out 对象，IPython，15

外连接，157

外积，59

异常值，PCA 与，476

输出，抑制，17

过拟合，397，455

### P

配对图，335

Pandas，100
    （另请参阅通用函数）
    聚合和分组，164-175
    追加数据集，150
    内置文档，100
    组合数据集，145-150
    复合表达式，215
    数据索引和选择，110-117
    DataFrame 中的数据选择，113-117
    Series 中的数据选择，110-113
    DataFrame 对象，104-107
    eval() 和 query()，215-221
    处理缺失数据，123-131
    层次化索引，132-144
    Index 对象，108
    安装，100
    合并/连接数据集，151-163
    Pandas 中的 NaN 和 None，126
    空值，128-131
    可空数据类型，127
    对象，101-108
    对数据进行操作，118-122
    数据透视表，176-184
    Series 对象，101-104
    时间序列，194-214
    向量化字符串操作，185-193
    泰坦尼克号乘客示例，176
    美国出生率数据示例，180-184

行星数据集
    聚合和分组，165
    条形图，340

绘图图例
    选择元素，270
    自定义，267-274
    同一坐标轴上的多个图例，274
    点大小，272

Plotly，351

绘图
    简单折线图的坐标轴限制，238-240
    条形图，340
    分类图，338
    通过 rcParams 更改默认值，314
    颜色条，276-284
    密度图和等高线图，255-266
    显示上下文，226-231
    直方图、分箱和密度，260-266
    IPython notebook，227
    从 IPython shell，227
    联合分布，339
    为简单折线图添加标签，240
    线条颜色和样式，235-238
    手动自定义，312-314
    Matplotlib，223
    多子图，285-293
    不确定性，251-254
    配对图，335
    绘图图例，267-274
    从脚本，226
    Seaborn，333-350
    简单 Matplotlib 折线图，232-242
    简单散点图，242
    样式表，316-320
    文本和注释，294-301
    三维，321-331
    三维函数，255-260
    刻度，302-311
    二维函数，71
    各种 Python 图形库，351

pandas.eval() 函数，216-220
部分切片，139
分区（部分排序），90
PCA（参见主成分分析）
pd.concat() 函数
    将重复项捕获为错误，148
    使用其进行连接，147-150
    使用连接进行连接，149
    重复索引，148
    忽略索引，148
    MultiIndex 键，149
pd.date_range() 函数，200
pd.eval() 函数，217-218
pd.merge() 函数，151-163
    连接类别，152-154
    关键字，154-157
    left_index/right_index 关键字，155-157
    合并键规范，154-157
    关系代数与，151
    指定连接的集合运算，157
pdb（Python 调试器），24
Perez, Fernando，1，223
Period 类型，199
管道，392，409
数据透视表，176-184
    groupby() 操作与，176
    多级，178
    语法，178-179

plt.axes() 函数，285-286
plt.contour() 函数，255-260
plt.GridSpec() 函数，291-293
plt.hist2d() 函数，263
plt.imshow() 函数，258-260
plt.legend() 命令，272-274
plt.plot() 函数

### Q

query() 方法
DataFrame.query() 方法，220
使用时机，220

问号 (?)，用于访问 IPython 文档，5

### R

径向基函数 (RBF)，442

降雨量统计，72

随机森林，456-462
- 优点/缺点，462
- 基础，456-458
- 用于数字分类，459-461
- 定义，456
- 估计器的集成，456-462
- 以决策树为动机，451-456
- 回归，458-459

RBF (径向基函数)，442

rcParams 字典，通过其更改默认值，314

RdBu 颜色映射，280

记录数组，97

reduce() 方法，58

回归，458-459
（另见具体形式，例如线性回归）

回归任务
- 定义，356
- 机器学习，359-363

正则表达式，187

正则化，425-429
- lasso 正则化，428
- 岭回归，427

关系代数，151

resample() 方法，203-205

reset_index() 方法，143

重塑，48

岭回归 (L2 正则化)，427

右连接，158

right_index 关键字，155-157

滚动统计，206

行，沿行排序数组，89

%run，13

运行时配置 (rc)，314

### S

散点图（见简单散点图）

Scikit-Learn 包，353, 367-383
- 基础，367-383
- 数据作为表格，367
- 数据表示，367-370
- 估计器 API，370-378
- 特征矩阵，368
- 手写数字应用，378-382
- 学习曲线，398
- 支持向量分类器，438-441
- 目标数组，368-370

scipy.special 子模块，57

脚本
- 从脚本绘图，226
- 性能分析，28

Seaborn，332-351
- 条形图，340
- 分类图，338
- 数据集和绘图类型，333-350
- 分面直方图，336
- 直方图、核密度估计和密度，333-335
- 联合分布，339
- 马拉松完赛时间示例，342-350
- Matplotlib 与 Seaborn，333-350
- 成对图，335
- 样式表，320
- 使用 Seaborn 进行可视化，332-351

- 标签，240
- 线条颜色和样式，235-238
- Matplotlib，232-242
- 简单线性回归，419-422
- 简单散点图，244-254
  - 加州城市人口，272-274
  - Matplotlib，242
  - plt.plot，244-247
  - plt.plot 与 plt.scatter，248, 250
  - plt.scatter，242

- 西雅图，自行车交通预测
  - 线性回归，429-434
  - 时间序列，208-214
- 西雅图，降雨量统计，72
- 半监督学习，356
- 哨兵值，123, 125
- Series 对象 (Pandas)，101-104
  - 构造，104
  - 数据索引/选择，110-113
  - DataFrame 作为 Series 的字典，113
  - 由 Series 构造的 DataFrame 对象，106
  - 由 Series 字典构造的 DataFrame 对象，107
  - 作为字典，103, 110
  - 广义 NumPy 数组，102
  - 层级索引，132-144
  - 索引对齐，119
  - 索引器属性，112
  - 多重索引，139
  - 一维数组，111
  - DataFrame 与 Series 之间的操作，121

- slice() 操作，189
- 切片
  - 使用已排序/未排序索引的 MultiIndex，141
  - 多重索引的 DataFrame，141
  - NumPy 数组，45-48
  - NumPy 数组：多维子数组，46
  - NumPy 数组：一维子数组，45
  - NumPy 与 Python，47
  - Pandas 约定，116
  - 向量化项访问和切片，189
- 数组排序，88-93
  - 沿行或列，89
  - 基础，88
  - 使用 np.sort 和 np.argsort 进行快速排序，89
  - k-近邻示例，90-93
  - 分区，90
- 源代码，访问，6
- 数组分割，50
- 字符串操作（见向量化字符串操作）
- 结构化数组，94-98
  - 高级复合类型，97
  - 创建，96
  - 记录数组，97

- shell，IPython
  - 基础，18
  - 命令行命令，18
  - 命令，18-21
  - 键盘快捷键，9-12
  - 启动，3
  - 魔法命令，21
  - 向 shell 传递值和从 shell 获取值，20
- shift() 函数，205
- 快捷键
  - 访问上一个输出，16
  - 命令历史，10
  - IPython shell，9-12
  - 导航，10
  - 文本输入，10
- 简单直方图，260-262
- 简单线图
  - 坐标轴限制，238-240

- 样式表
  - Bayesian Methods for Hackers，318
  - 深色背景，319
  - 默认样式，317
  - FiveThirtyEight 样式，317
  - ggplot，318
  - 灰度，319
  - Matplotlib，316-320
  - Seaborn，320
- 子数组
  - 创建副本，47
  - 无拷贝视图，47
  - 切片多维子数组，46
  - 切片一维子数组，45
- 子图
  - 手动自定义，285-286
  - 多个子图，285-293
  - 使用 plt.axes()，285-286
  - 使用 plt.GridSpec()，291-293
  - 使用 plt.subplot()，287-288
  - 使用 plt.subplots()，289-290
- suffixes 关键字，158
- 监督学习，356
  - 分类任务，356-359
  - 回归任务，359-363
- 支持向量（定义），439
- 支持向量分类器，438-441
- 支持向量机 (SVMs)，435-450
  - 优点/缺点，450
  - 人脸识别示例，445-450
  - 拟合，438-441
  - 核函数，441-443
  - 最大化间隔，437
  - 动机，435-445
  - 简单人脸检测器，543
  - 软化间隔，444-445
- 曲面图，三维，325-327
- 线框图，325-329
- 刻度（刻度线）
  - 自定义，302-311
  - 花式格式，307-309
  - 格式化器/定位器选项，310
  - 隐藏刻度或标签，304-305
  - 主刻度和次刻度，302
  - 减少/增加刻度数量，306
- Tikhonov 正则化，427
- %time，27
- 时间序列
  - 条形图，340
  - Pandas 中的日期和时间，197
  - datetime64，196-197
  - 频率代码，201-202
  - 按时间戳索引数据，198
  - 原生 Python 日期和时间，195
  - 偏移量，201-202
  - Pandas，194-214
  - Pandas 时间序列数据结构，199
  - pd.date_range()，200
  - Python 与 Pandas，195-198
  - 重采样和转换频率，203-205
  - 滚动统计，206
  - 西雅图自行车计数示例，208-214
  - 时间偏移，205
  - 类型化数组，196-197
- Timedelta 类型，199
- %timeit，14, 27
- Timestamp 类型，199
- 时间戳，按时间戳索引数据，198
- 计时，代码，14, 26-28
- transform() 方法，173
- 变换
  - 修改，296-298
  - 文本位置和变换，296-298
- 三角化曲面图，328
- 三角函数，55
- 二折交叉验证，386

### T

- t-分布随机邻域嵌入 (t-SNE)，489, 507
- 制表符补全
  - 使用制表符补全探索 IPython 模块，7-9
  - 对象内容的补全，7
  - 导入时，8
- 表格，数据作为表格，367
- 目标数组，368-370
- 词频-逆文档频率 (TF-IDF)，404
- 文本，294-301
  - （另见图表注释）
  - 特征工程，404-405
  - 变换和文本位置，296-298
- 文本输入快捷键，10
- 三维绘图
  - 等高线图，323-324
  - 使用 Matplotlib，321-331
  - 莫比乌斯带可视化，330
  - 点和线，322
  - 曲面图，325-327
  - 曲面三角化，328

### U

- ufuncs（见通用函数）
- 一元 ufuncs，53
- 不确定性，可视化
  - 基本误差线，251
  - 连续误差，253
  - Matplotlib，251-254
- 欠拟合，389, 397
- 下划线 (_) 快捷键，16
- 通用函数 (ufuncs)，51-59
  - 绝对值，55
  - 高级特性，57-59
  - 聚合，58
  - 数组算术，53
  - 基础，52-57
  - 比较运算符作为通用函数，73-74
  - 指数，56
  - 索引对齐，119-121
  - 索引保留，118
  - 对数，56
  - 在 Pandas 数据上操作，118-122
  - DataFrame 和 Series 之间的操作，121
  - 外积，59
  - Python 循环的缓慢，51
  - 特化的 ufuncs，56
  - 指定输出，57
  - 三角函数，55
- unstack() 方法，134
- 无监督学习
  - 聚类，363-364, 377
  - 定义，356
  - 降维，283, 364-365, 376, 380
  - PCA（见主成分分析）

### V

- 验证（见模型验证）
- 验证曲线，391-395
- 变量
  - 动态类型，35
  - 向 shell 传递值和从 shell 获取值，20
- 方差，在偏差-方差权衡中，389-391
- 向量化字符串操作，185-193
  - 基础，185
  - 指示变量，189
  - 类似于 Python 字符串方法的方法，186
  - 使用正则表达式的方法，187
  - 食谱数据库示例，190-193
  - 方法表，186-190
  - 向量化项访问和切片，189
- Vega/Vega-Lite，351
- 小提琴图，347
- viridis 颜色映射，279
- 可视化软件（见 Matplotlib；Seaborn）

### W

- Wickham, Hadley，167
- 通配符匹配，8
- 线框图，325-329
- 词频统计，404

## 关于作者

**杰克·范德普拉斯**是谷歌研究院的一名软件工程师，致力于开发支持数据密集型研究的工具。杰克创建并开发了用于数据密集型科学的Python工具，包括Scikit-Learn、SciPy、AstroPy、Altair、JAX等众多软件包。他积极参与更广泛的数据科学社区，在数据科学领域的各种会议上就科学计算主题进行演讲和教程分享。

## 版权页

*Python数据科学手册*封面上的动物是墨西哥毒蜥（*Heloderma horridum*），一种生活在墨西哥和危地马拉部分地区的爬行动物。希腊语*heloderma*意为“有凸起的皮肤”，指的是这种蜥蜴皮肤上独特的珠状纹理。这些凸起是*皮内成骨*，每一块都包含一小块骨头，起到保护性盔甲的作用。

墨西哥毒蜥通体黑色，带有黄色斑块和条纹。它头部宽阔，尾巴粗壮，储存脂肪以帮助其在炎热的夏季休眠期生存。这些蜥蜴平均体长22-36英寸，体重约1.8磅。与大多数蛇和蜥蜴一样，墨西哥毒蜥的舌头是其主要的感觉器官。它会反复伸出舌头，从环境中收集气味分子，并探测猎物（或在交配季节探测潜在的配偶）。

它和吉拉毒蜥（一种近亲）是世界上仅有的有毒蜥蜴。当受到威胁时，墨西哥毒蜥会咬住并紧紧钳住猎物，不断咀嚼，因为它无法一次性释放大量毒液。这种咬伤和毒液的后效极其痛苦，但对人类很少致命。毒蜥的毒液中含有已被合成用于帮助治疗糖尿病的酶，进一步的药理学研究正在进行中。它因栖息地丧失、为宠物贸易而偷猎以及当地人因恐惧而捕杀而濒临灭绝。这种动物在其栖息的两个国家都受到法律保护。奥莱利封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由凯伦·蒙哥马利绘制，基于伍德的《有生命的创造》中的一幅黑白版画。封面字体为Gilroy Semibold和Guardian Sans。正文字体为Adobe Minion Pro；标题字体为Adobe Myriad Condensed；代码字体为Dalton Maag的Ubuntu Mono。

### O'REILLY®

### 向专家学习。
成为专家。

- 图书 | 在线直播课程
- 即时解答 | 虚拟活动
- 视频 | 互动学习

访问 oreilly.com 开始学习。