# Python GUI 机器学习实战：亚马逊股价可视化、预测与预测


![](img/cover.jpg)

# 亚马逊股票价格：基于 Python GUI 的机器学习可视化、预测与建模

亚马逊股票价格：基于 Python GUI 的机器学习可视化、预测与建模

第二版

VIVIAN SIAHAAN

RISMON HASIHOLAN SIANIPAR

版权所有 © 2023 BALIGE Publishing

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或评论中嵌入简短引文的情况。在本书的编写过程中，已尽一切努力确保所呈现信息的准确性。然而，本书所含信息的销售不附带任何明示或暗示的保证。作者、BALIGE Publishing 或其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害承担责任。BALIGE Publishing 已尽力通过适当使用大写字母提供本书中提及的所有公司和产品的商标信息。然而，BALIGE Publishing 无法保证此信息的准确性。

版权所有 © 2023 BALIGE Publishing

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或评论中嵌入简短引文的情况。在本书的编写过程中，已尽一切努力确保所呈现信息的准确性。然而，本书所含信息的销售不附带任何明示或暗示的保证。作者、BALIGE Publishing 或其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害承担责任。BALIGE Publishing 已尽力通过适当使用大写字母提供本书中提及的所有公司和产品的商标信息。然而，BALIGE Publishing 无法保证此信息的准确性。

出版日期：2023 年 6 月

生产参考号：06060223

由 BALIGE Publishing Ltd. 出版

BALIGE，北苏门答腊

## 关于作者

| ![D:\vivi2.jpg](img/image.jpeg) **Vivian Siahaan** 是一位喜欢尝试新事物的快速学习者。她出生于巴厘岛托巴湖畔的 Hinalang Bagasan，并在那里长大，完成了巴厘岛第一高中的学业。她开始自学 Java、Android、JavaScript、CSS、C++、Python、R、Visual Basic、Visual C#、MATLAB、Mathematica、PHP、JSP、MySQL、SQL Server、Oracle、Access 等编程语言。她从零开始学习编程，从最基本的语法和逻辑入手，构建了几个简单且实用的 GUI 应用程序。动画和游戏是她一直希望发展的编程兴趣领域。除了学习数学逻辑和编程，作者还喜欢阅读小说。Vivian Siahaan 已撰写了数十本电子书，并在 Sparta Publisher 出版：《Java 数据结构》；《Java 编程：食谱》；《C++编程：食谱》；《面向高中生/职业学校和学生的 C 编程》；《面向高中生/职业学校的 Java 编程》；《Java 教程：GUI、图形与动画》；《Visual Basic 编程：从 A 到 Z》；《面向动画和游戏的 Java 编程》；《面向高中生/职业学校和学生的 C#编程》；《面向学生和研究人员的 MATLAB》；《JavaScript 图形：快速学习系列》；《JavaScript 图像处理方法：从 A 到 Z》；《Java GUI 案例研究：AWT & Swing》；《基础 CSS 和 JavaScript》；《PHP/MySQL 编程：食谱》；《Visual Basic：食谱》；《面向高中生/职业学校和学生的 C++编程》；《C++概念与实践》；《面向学生的 PHP/MySQL》；《C#编程：从 A 到 Z》；《面向高中生/职业学校和学生的 Visual Basic》；《面向高中生/职业学校和学生的 C# .NET 和 SQL Server》。在 ANDI Yogyakarta 出版社，Vivian Siahaan 也撰写了一些书籍，包括：《Python 编程理论与实践》；《Python GUI 编程》；《Python GUI 与数据库》；《从零开始构建学校数据库管理系统（Python/MySQL）》；《Python/MySQL 数据库管理系统》；《用于犯罪记录数据库管理系统的 Python/MySQL》；《用于犯罪记录数据库管理系统的 Java/MySQL》；《使用 Java/MySQL 的数据库与密码学》；《从零开始构建学校数据库管理系统（Java/MySQL）》。 |

| ![D:\ALL PUBLISHED BOOKS\Photo\rismon.jpg](img/image-1.jpeg) Rismon Hasiholan Sianipar 于 1994 年出生于北马鲁古省的 Pematang Siantar。从 Pematang Siantar 第三高中毕业后，作者前往日惹市。1998 年和 2001 年，作者在 Gadjah Mada 大学电气工程系完成了工程学士（S.T）和工程硕士（M.T）学位，师从 Prof. Dr. Adhi Soesanto 和 Prof. Dr. Thomas Sri Widodo，研究重点是通过使用时频图分析非平稳信号的能量。由于其非平稳特性，信号能量在时频图上的分布变得非常动态。通过使用离散小波变换在时频域中映射能量分布，可以设计非线性滤波器，从而分析其中包含的数据模式。2003 年，作者获得了日本政府的文部科学省奖学金。2005 年和 2008 年，他在山口大学完成了工程硕士（M.Eng）和工程博士（Dr.Eng）学位，师从 Prof. Dr. Hidetoshi Miike。在他的硕士论文和博士论文中，R.H. Sianipar 将 SR-FHN（随机共振 Fitzhugh-Nagumo）滤波器强度与 4096 位 ECC（椭圆曲线密码学）密码系统相结合，既用于抑制数字图像和数字视频中的噪声，又保持其真实性。这项研究的结果已在国际科学期刊上发表，并在日本获得正式专利。其中一项专利在日本公布，注册号为 2008-009549。他积极参与与日本多所大学和研究机构的合作，特别是在密码学、密码分析和音频/图像/视频数字取证领域。R.H. Sianipar 还具有对日本研究对象的多项情报数据进行密码破解方法（密码分析）的经验。R.H. Sianipar 拥有多项日本专利，撰写了多篇国家/国际科学论文和数十本国内书籍。R.H. Sianipar 还参加了多个与密码学、密码分析、数字水印和数字取证相关的研讨会。在一些研讨会上，R.H. Sianipar 协助 Hidetoshi Miike 教授创建与数字图像/视频处理、隐写术、密码学、水印、非线性筛选、基于智能描述符的计算机视觉等相关的应用程序，这些应用程序被用作培训材料。R.H. Sianipar 的研究兴趣领域是多媒体安全、信号处理/数字图像/视频、密码学、数字通信、数字取证和数据压缩/编码。迄今为止，R.H. Sianipar 继续开发与信号、图像和数字视频分析相关的应用程序，既用于研究目的，也用于基于 Python 编程语言、MATLAB、C++、C、VB.NET、C# .NET、R 和 Java 的商业目的。 |



## 关于本书

亚马逊是一家美国跨国科技公司，以其电子商务、云计算、数字流媒体和人工智能服务而闻名。它由杰夫·贝索斯于 1994 年创立，总部位于华盛顿州西雅图。亚马逊的主要业务是其在线市场，提供包括图书、电子产品、家居用品等在内的广泛产品。该公司已将业务扩展到多个国家，是全球最大的在线零售商之一。

除了电子商务业务，亚马逊还涉足其他领域。它通过亚马逊网络服务提供云计算服务，该服务为个人、企业和政府提供按需计算能力、存储和其他服务。AWS 已成为亚马逊的重要收入来源。亚马逊也对娱乐业产生了重大影响。它运营着 Amazon Prime Video，这是一个提供大量电影、电视节目和原创内容的流媒体平台。

至于亚马逊的股价，自公司于 1997 年上市以来，经历了大幅增长。由于亚马逊持续的收入增长、市场主导地位和创新，其股票一直受到投资者的高度青睐。多年来，股价有起有落，反映了市场趋势和投资者情绪。

本项目使用的数据集起始于 1997 年 5 月 14 日，更新至 2021 年 10 月 27 日。它包含 6155 行和 7 列。数据集中的列包括`Date`、`Open`、`High`、`Low`、`Close`、`Adj Close`和`Volume`。在本项目中，你将涉及技术指标，如每日回报率、移动平均收敛-发散指标、相对强弱指数、简单移动平均线、下轨和上轨以及标准差。

为了基于亚马逊股票`Adj Close`价格进行回归预测，你将使用：线性回归、随机森林回归、决策树回归、支持向量机回归、朴素贝叶斯回归、K 近邻回归、Adaboost 回归、梯度提升回归、极端梯度提升回归、轻量梯度提升回归、Catboost 回归、MLP 回归、Lasso 回归和 Ridge 回归。

用于预测亚马逊股票每日回报率（作为目标变量）的机器学习模型包括：K 近邻分类器、随机森林分类器、朴素贝叶斯分类器、逻辑回归分类器、决策树分类器、支持向量机分类器、LGBM 分类器、梯度提升分类器、XGB 分类器、MLP 分类器和额外树分类器。最后，你将开发一个图形用户界面来绘制决策边界、特征分布、特征重要性、预测值与真实值对比、混淆矩阵、学习曲线、模型性能和模型可扩展性。

## 特征与技术指标分析

### 描述

亚马逊公司从事在线零售购物服务。它通过以下业务部门运营：北美、国际和亚马逊网络服务。北美部门包括通过专注于北美的网站（如`www.amazon.com`和`www.amazon.ca`）进行的消费品零售销售和订阅服务。国际部门通过国际网站提供消费品零售销售和订阅服务。亚马逊网络服务部门涉及向初创企业、企业、政府机构和学术机构全球销售计算、存储、数据库和 AWS 服务产品。该公司由杰弗里·P·贝索斯于 1994 年 7 月创立，总部位于华盛顿州西雅图。

数据起始于 1997 年 5 月 14 日，更新至 2021 年 10 月 27 日。它包含 6155 行和 7 列。数据集中的列包括`Date`、`Open`、`High`、`Low`、`Close`、`Adj Close`和`Volume`。

### 读取数据集并检查空值

步骤 1：从[`viviansiahaan.blogspot.com/2023/06/amazon-stock-price-visualization.html`](https://viviansiahaan.blogspot.com/2023/06/amazon-stock-price-visualization.html)下载数据集并保存到你的工作目录。解压文件`Amazon.csv`，并将其放入工作目录。

### 检查相关性

### 提取时间相关特征

### 可视化时间相关特征

### 可视化散点分布

### 可视化分组数据框

### 统计描述与分类特征直方图

## 分析年度数据

## 分析月度数据

### 计算技术指标

### 源代码

## 使用机器学习进行回归

### 使用机器学习对调整后收盘价进行预测

### 使用线性回归进行预测

### 使用随机森林回归进行预测

### 使用决策树回归进行预测

### 使用 K 近邻回归进行预测

#### 使用 Adaboost 回归进行预测

### 使用梯度提升回归进行预测

### 使用极端梯度提升回归进行预测

#### 使用轻量梯度提升机回归进行预测

#### 使用 Catboost 回归进行预测

### 使用支持向量回归进行预测

### 使用多层感知器回归进行预测

#### 使用 Lasso 回归进行预测

#### 使用 Ridge 回归进行预测

## 使用机器学习预测股票每日回报率

### 描述

### 数据分割与归一化

### 定义辅助函数

#### 使用支持向量机预测每日回报率

#### 使用逻辑回归预测每日回报率

#### 使用 K 近邻预测每日回报率

#### 使用决策树预测每日回报率

#### 使用随机森林预测每日回报率

#### 使用梯度提升预测每日回报率

#### 使用极端梯度提升预测每日回报率

#### 使用多层感知器预测每日回报率

#### 使用轻量梯度提升机预测每日回报率

### 使用高斯混合模型预测每日回报率

#### 使用额外树预测每日回报率

### 源代码

## 使用 PyQt5 创建图形用户界面

### 描述

### 设计 GUI

### 定义辅助函数

### 填充组合框并读取数据集

### 绘制案例分布

### 绘制特征分布

### 绘制分组分布

### 绘制月度和年度分布

### 绘制技术指标

### 创建基于回归预测的 GUI

#### 为回归分割数据

### 使用线性回归进行预测

### 使用随机森林回归进行预测

### 使用决策树回归进行预测

### 使用 K 近邻回归进行预测

#### 使用 Adaboost 回归进行预测

### 使用梯度提升回归进行预测

### 使用极端梯度提升回归进行预测

#### 使用轻量梯度提升机回归进行预测

#### 使用 Catboost 回归进行预测

### 使用支持向量回归进行预测

### 使用多层感知器回归进行预测

#### 使用 Lasso 回归进行预测

#### 使用 Ridge 回归进行预测

### 创建每日回报率预测的 GUI

#### 实现特征缩放与数据分割

### 定义辅助函数

#### 使用逻辑回归预测每日回报率

#### 使用支持向量机预测每日回报率

#### 使用决策树预测每日回报率

#### 使用 K 近邻预测每日回报率

#### 使用随机森林预测每日回报率

#### 使用梯度提升预测每日回报率

#### 使用朴素贝叶斯预测每日回报率

#### 使用 Adaboost 预测每日回报率

#### 使用极端梯度提升预测每日回报率

#### 使用轻量梯度提升机预测每日回报率

#### 使用多层感知器预测每日回报率

#### 使用额外树预测每日回报率

### 源代码




| 步骤 2 | 打开一个新的 Python 脚本并将其保存为 `amazon.py`。 |

| 步骤 3 | 导入用于数据分析和机器学习任务的各种库和模块。你提供的代码片段导入了广泛的库和模块，包括 `numpy`、`pandas`、`matplotlib`、`seaborn`、`sklearn`、`statsmodels`、`plotly`、`joblib`、`itertools` 以及多种机器学习算法，如逻辑回归、决策树、支持向量机、随机森林等。

&#124; 12345678910111213141516171819202122232425262728293031323334353637383940414243444546474849505152535455565758596061626364656667 &#124; #Amazon.pyimport  numpy  as  npimport  pandas  as  pdimport  matplotlibimport  matplotlib.pyplot  as  pltimport  seaborn  as  snsimport  datetime  as  dtsns.set_style('darkgrid')from  sklearn.preprocessing  import LabelEncoderimport  warningswarnings.filterwarnings('ignore')import  osimport  plotly.graph_objs  as  goimport  joblibimport  itertoolsfrom  sklearn.metrics  import roc_auc_score,roc_curve, explained_variance_scorefrom  sklearn.model_selection  import cross_val_scorefrom  statsmodels.tsa.seasonal  import seasonal_decompose as seasonfrom  sklearn.metrics  import mean_squared_error, mean_absolute_errorfrom  sklearn.metrics  import accuracy_score, balanced_accuracy_scorefrom  sklearn.model_selection  import train_test_split, RandomizedSearchCV, GridSearchCV,StratifiedKFoldfrom  sklearn.preprocessing  import StandardScaler, MinMaxScaler, RobustScalerfrom  sklearn.linear_model  import LogisticRegressionfrom  sklearn.naive_bayes  import GaussianNBfrom  sklearn.tree  import DecisionTreeClassifierfrom  sklearn.svm  import SVCfrom  sklearn.ensemble  import RandomForestClassifier, ExtraTreesClassifierfrom  sklearn.neighbors  import KNeighborsClassifierfrom  sklearn.ensemble  import AdaBoostClassifier, GradientBoostingClassifierfrom  xgboost  import XGBClassifierfrom  sklearn.neural_network  import MLPClassifierfrom  sklearn.linear_model  import SGDClassifierfrom  sklearn.preprocessing  import StandardScaler, \LabelEncoder, OneHotEncoderfrom  sklearn.metrics  import confusion_matrix, accuracy_score, recall_score, precision_scorefrom  sklearn.metrics  import classification_report, f1_score, plot_confusion_matrixfrom  catboost  import CatBoostClassifierfrom  lightgbm  import LGBMClassifierfrom  imblearn.over_sampling  import SMOTEfrom  sklearn.model_selection  import learning_curvefrom  mlxtend.plotting  import plot_decision_regionsfrom  sklearn.decomposition  import PCAfrom  sklearn.linear_model  import LinearRegressionfrom  sklearn.ensemble  import RandomForestRegressorfrom  sklearn.tree  import DecisionTreeRegressorfrom  sklearn.svm  import SVRfrom  sklearn.pipeline  import make_pipelinefrom  sklearn.naive_bayes  import GaussianNBfrom  sklearn.neighbors  import KNeighborsRegressorfrom  sklearn.ensemble  import AdaBoostRegressorfrom  sklearn.ensemble  import GradientBoostingRegressorfrom  xgboost  import XGBRegressorfrom  lightgbm  import LGBMRegressorfrom  catboost  import CatBoostRegressorfrom  sklearn.neural_network  import MLPRegressorfrom  statsmodels.tsa.holtwinters  import ExponentialSmoothingfrom  statsmodels.tsa.stattools  import adfuller, acf, pacffrom  statsmodels.tsa.arima_model  import ARIMAfrom  pmdarima.utils  import decomposed_plotfrom  pmdarima.arima  import decomposefrom  pmdarima  import auto_arimafrom  sklearn.linear_model  import LassoCVfrom  sklearn.linear_model  import RidgeCVfrom  sklearn.mixture  import GaussianMixture &#124;

 |

| 步骤 4 | 读取并检查数据集的形状。让我们逐步分解代码：

1.  步骤 1：`curr_path = os.getcwd()`

    这行代码使用 `os` 模块的 `os.getcwd()` 函数，将当前工作目录（即 Python 脚本所在的目录）赋值给变量 `curr_path`。这将用于构建读取 CSV 文件的文件路径。

1.  步骤 2：`df = pd.read_csv(curr_path+"/Amazon.csv")`

    这行代码读取位于当前工作目录中名为 "Amazon.csv" 的 CSV 文件。它使用 `pandas` 库（`pd`）的 `pd.read_csv()` 函数来读取 CSV 文件，并将生成的 DataFrame 赋值给变量 `df`。

1.  步骤 3：`print(df.shape)`

    这行代码打印 DataFrame `df` 的形状。`DataFrame` 的 `shape` 属性返回一个表示 `DataFrame` 维度的元组，首先是行数，然后是列数。通过打印 `df.shape`，你可以看到 DataFrame 中的行数和列数，从而了解数据集的大小。

    总之，该代码使用 `pandas` 读取位于当前工作目录中名为 "Amazon.csv" 的 CSV 文件，将数据赋值给 DataFrame `df`，然后打印 DataFrame 的形状以显示数据集中的行数和列数。

&#124; 12345 &#124; curr_path = os.getcwd()df = pd.read_csv(curr_path+"/Amazon.csv")#Checks shapeprint(df.shape) &#124;

输出：`(4317, 7)` 数据集包含 4317 行和 7 列。 |

| 步骤 5 | 读取数据集中的每一列。这行代码打印 DataFrame `df` 的列名。让我们分解代码：

*   `print("Data Columns --> ", list(df.columns))`

*   `print()` 是一个内置的 Python 函数，用于向控制台显示输出。

*   "Data Columns --> " 是一个字符串，用作打印输出的标签或前缀。

*   `list(df.columns)` 将 `DataFrame` `df` 的列名转换为一个列表。`DataFrame` 的 `columns` 属性返回一个包含列名的 `Index` 对象。

*   生成的列名列表随后与标签一起打印。

    总的来说，这段代码提供了一种便捷的方式来快速查看 DataFrame 的列名。输出将是一个以标签 "Data Columns --> " 为前缀的列名列表。

&#124; 12 &#124; #Reads columnsprint("Data Columns --> ",list(df.columns)) &#124;

**输出**：`Data Columns --> ['Date', 'Open', 'High', 'Low', 'Close', 'Adj Close', 'Volume']` |

| 步骤 6 | 检查数据集的信息。这段代码打印 DataFrame `df` 的信息，包括每列的数据类型、非空值的数量以及内存使用情况。让我们分解代码：

1.  步骤 1：`print(df.info())`

    *   这行代码使用 `DataFrame` `df` 的 `info()` 方法来检索并打印有关数据集的信息。`info()` 方法提供了 `DataFrame` 的简明摘要，包括列名、数据类型和内存使用情况。

    *   `df.info()` 的输出通常包括以下信息：

        *   `DataFrame` 中的行数和列数

        *   列名及其对应的数据类型

        *   每列的非空值计数

        *   `DataFrame` 的内存使用情况

    总的来说，这段代码对于快速了解数据集的结构、识别每列的数据类型以及检查缺失值非常有用。

&#124; 12 &#124; #Checks dataset informationprint(df.info()) &#124;

**输出**：
```
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 6155 entries, 1997-05-15 to 2021-10-27
Data columns (total 11 columns):
 #   Column     Non-Null Count  Dtype
---  ------     --------------  -----
 0   Open       6155 non-null   float64
 1   High       6155 non-null   float64
 2   Low        6155 non-null   float64
 3   Close      6155 non-null   float64
 4   Adj Close  6155 non-null   float64
 5   Volume     6155 non-null   int64
 6   Day        6155 non-null   int64
 7   Month      6155 non-null   int64
 8   Year       6155 non-null   int64
 9   Week       6155 non-null   int64
 10  Quarter    6155 non-null   int64
dtypes: float64(5), int64(6)
memory usage: 577.0 KB
None
``` |

| 步骤 7 | 检查空值并绘制它们。这段代码执行以下步骤：

1.  步骤 1：`print(df.isnull().sum())`




这行代码使用 `isnull()` 函数计算 `DataFrame` `df` 每列中空值的总和。`isnull()` 函数返回一个与 `df` 形状相同的 `DataFrame`，其中包含布尔值，指示每个元素是否为空值。然后，将 `sum()` 函数应用于此 `DataFrame`，以计算每列的空值总和。打印出计算结果，以显示每列的空值数量。

1.  步骤 2：`print('Total number of null values: ', df.isnull().sum().sum())`

这行代码通过两次应用 `sum()` 函数来计算整个 `DataFrame` 中空值的总数。第一个 `sum()` 计算每列的空值总和，第二个 `sum()` 计算这些列总和的总和。然后打印出空值的总数。

1.  步骤 3：`missing = df.isna().sum().reset_index()`

这行代码使用 `isna()` 函数计算 `DataFrame` `df` 每列中空值的总和。`isna()` 函数与 `isnull()` 类似，也返回一个包含布尔值的 `DataFrame`，指示每个元素是否为空值。然后，将 `sum()` 函数应用于此 `DataFrame`，并将结果存储在 `missing` `DataFrame` 中。`reset_index()` 函数用于重置 `missing` `DataFrame` 的索引。

1.  步骤 4：`missing.columns = ['features', 'total_missing']`

这行代码将 `missing` `DataFrame` 的列重命名为 `'features'` 和 `'total_missing'`，分别代表列名和对应的缺失值总数。

1.  步骤 5：`missing['percent'] = (missing['total_missing'] / len(df)) * 100`

这行代码通过将每列的缺失值总数（`missing['total_missing']`）除以 `DataFrame` 的总行数（`len(df)`），然后乘以 100，来计算每列缺失值的百分比。结果存储在 `missing` `DataFrame` 中一个名为 `'percent'` 的新列中。

1.  步骤 6：`missing.index = missing['features']`

这行代码将 `missing` `DataFrame` 的索引设置为 `'features'` 列，该列包含列名。

1.  步骤 7：`del missing['features']`

这行代码从 `missing` `DataFrame` 中删除 `'features'` 列，因为它现在与索引重复。

1.  步骤 8：`plt.figure(figsize=(15,8))`

这行代码创建一个用于绘图的新图形，并指定图形大小为 15 英寸乘以 8 英寸。

1.  步骤 9：`missing['total_missing'].plot(kind='bar')`

这行代码使用 `missing` `DataFrame` 中的 `'total_missing'` 列绘制条形图。该列包含每个特征/列的缺失值总数。

1.  步骤 10：`plt.title('Missing Values Count', fontsize=25)`

这行代码将绘图标题设置为 "Missing Values Count"，字体大小为 25。总体而言，这段代码通过打印每列的空值数量并绘制条形图来显示每个特征的缺失值总数，从而提供了 `DataFrame` `df` 中缺失值的摘要。

```
#Checks null values
print(df.isnull().sum())
print('Total number of null values: ', df.isnull().sum().sum())
#Plots null values
missing = df.isna().sum().reset_index()
missing.columns = ['features', 'total_missing']
missing['percent'] = (missing['total_missing'] / len(df)) * 100
missing.index = missing['features']
del missing['features']
plt.figure(figsize=(15,8))
missing['total_missing'].plot(kind = 'bar')
plt.title('Missing Values Count', fontsize = 25)
```

**输出**：
```
Date         0
High         0
Low          0
Open         0
Close        0
Volume       0
Adj Close    0
dtype: int64
Total number of null values: 0
```

![Image](img/image3.png)
**图 1.1** 每列中的空值

### 检查相关性

#### 步骤 1
打印每列与 `Adj Close` 列的相关系数。此代码计算 `DataFrame` `df` 中每列与 `'Adj Close'` 列的相关系数，并按降序打印相关值。让我们分解一下代码：

1.  步骤 1：`all_corr = df.corr().abs()['Adj Close'].sort_values(ascending=False)`

这行代码使用 `corr()` 函数计算 `DataFrame` `df` 中每列与 `'Adj Close'` 列之间的相关性。`corr()` 函数计算列之间的成对相关性，`abs()` 用于取相关系数的绝对值。然后，使用 `['Adj Close']` 访问结果相关值中 `'Adj Close'` 列的值。最后，`sort_values(ascending=False)` 将相关值按降序排序，并将结果赋值给 `all_corr` 变量。

1.  步骤 2：`print(all_corr.to_string())`

这行代码打印 `all_corr` 变量，其中包含每列与 `'Adj Close'` 列的相关值。`to_string()` 函数用于在打印前将 `all_corr` 变量转换为字符串表示形式。总体而言，这段代码提供了 `DataFrame` `df` 中每列与 `'Adj Close'` 列之间相关系数的摘要。相关值按降序打印，显示与 `'Adj Close'` 列具有最高绝对相关性的列位于顶部。

```
#Prints coefficient correlation of every column with Adj Close column
all_corr = df.corr().abs()['Adj Close'].sort_values(ascending = False)
print(all_corr.to_string())
```

**输出**：
```
Adj Close    1.000000
Close        1.000000
Low          0.999928
High         0.999924
Open         0.999842
Volume       0.240122
```

#### 步骤 2
绘制所有特征的成对相关性图。此代码使用 seaborn 库创建 `DataFrame` `df` 中所有特征之间相关性的成对图。让我们分解一下代码：

1.  步骤 1：`sns.pairplot(df)`

这行代码使用 seaborn 库（`sns`）中的 `pairplot()` 函数创建 `DataFrame` `df` 中所有特征的成对图。成对图可视化所有特征对之间的成对关系，为数值变量显示散点图，为分类变量显示条形图。

1.  步骤 2：`plt.tight_layout()`

这行代码调整绘图布局，以确保所有元素都适当地包含在图形区域内。它有助于防止标签重叠或被截断，并确保绘图更具视觉吸引力。总体而言，此代码片段生成一个成对图，允许您可视化 `DataFrame` `df` 中所有特征之间的相关性。它提供了变量之间关系的全面概述，有助于识别数据中的模式、趋势或依赖关系。

```
#Plots pair correlation of all features
sns.pairplot(df)
plt.tight_layout()
```

![Image](img/image4.png)
**图 1.2** 所有特征的成对相关性

#### 步骤 3
使用热力图绘制每个特征之间的相关性。此代码创建一个热力图来可视化 `DataFrame` `df` 中每个特征之间的相关性。让我们分解一下代码：

1.  步骤 1：`fig, ax = plt.subplots(figsize=(20,10))`

这行代码创建一个图形和一个坐标轴对象，用于绘制热力图。`figsize` 参数指定图形的大小，其中 `(20, 10)` 表示图形的宽度和高度（以英寸为单位）。

1.  步骤 2：`mask = np.triu(np.ones_like(df.corr(), dtype=np.bool))`

这行代码使用 `np.triu()` 创建一个掩码数组，以确保热力图中仅显示相关矩阵的下三角部分。`np.ones_like()` 函数创建一个与相关矩阵形状相同的全 1 数组，`dtype=np.bool` 将掩码数组的数据类型设置为布尔型。



#### 步骤 3：`sns.heatmap(df.corr(), annot=True, cmap="Reds", mask=mask, linewidth=0.5)`

这行代码使用 seaborn 库（`sns`）的 `heatmap()` 函数生成热力图。`df.corr()` 计算 `DataFrame df` 的相关矩阵，并将结果矩阵传递给 `heatmap()` 函数。指定了其他参数：

*   `annot=True` 在热力图单元格上添加数值注释，显示相关性值。
*   `cmap="Reds"` 设置热力图的颜色映射。此处使用了 "Reds" 颜色映射。
*   `mask=mask` 将掩码应用于热力图，隐藏相关矩阵的上三角部分。
*   `linewidth=0.5` 设置分隔热力图中每个单元格的线条宽度。

总体而言，此代码片段生成了一个热力图，可视化了 `DataFrame df` 中每个特征之间的相关性。颜色强度和数值注释提供了对相关性强弱和方向的洞察。热力图显示了下三角部分，而上三角部分被掩码遮盖。生成的图表有助于识别特征之间的模式、关系和潜在的多重共线性。

| 12345 | #使用热力图绘制每个特征之间的相关性 fig, ax = plt.subplots(figsize=(20,10))mask = np.triu(np.ones_like(df.corr(), dtype=np.bool))sns.heatmap(df.corr(), annot=True, cmap="Reds", \mask=mask, linewidth=0.5) |

![Image](img/image5.png) **图 1.3** 相关矩阵 |

### 提取时间相关特征

#### 步骤 1：提取日、月、周、季度和年份。然后，将 `Date` 列设置为索引。

此代码从 `DataFrame df` 的 'Date' 列中提取额外的时间相关特征。它添加了星期几、月份、年份、周数和季度的列。然后，将 'Date' 列设置为 DataFrame 的索引。让我们分解代码：

1.  步骤 1：`df['Date'] = pd.to_datetime(df['Date'])`
    这行代码使用 pandas 库的 `pd.to_datetime()` 函数将 `DataFrame df` 中的 'Date' 列转换为 datetime 数据类型。此步骤对于执行各种时间相关操作是必要的。

2.  步骤 2：`df['Day'] = df['Date'].dt.weekday`
    这行代码使用 datetime 对象的 `dt.weekday` 属性从 'Date' 列中提取星期几。它将结果日期值（0 代表星期一，1 代表星期二，依此类推）分配给 `DataFrame df` 中名为 'Day' 的新列。

3.  步骤 3：`df['Month'] = df['Date'].dt.month`
    这行代码使用 `dt.month` 属性从 'Date' 列中提取月份，并将月份值（1 到 12）分配给 `DataFrame df` 中名为 'Month' 的新列。

4.  步骤 4：`df['Year'] = df['Date'].dt.year`
    这行代码使用 `dt.year` 属性从 'Date' 列中提取年份，并将年份值分配给 `DataFrame df` 中名为 'Year' 的新列。

5.  步骤 5：`df['Week'] = df['Date'].dt.week`
    这行代码使用 `dt.week` 属性从 'Date' 列中提取周数，并将周数值分配给 `DataFrame df` 中名为 'Week' 的新列。

6.  步骤 6：`df['Quarter'] = df['Date'].dt.quarter`
    这行代码使用 `dt.quarter` 属性从 'Date' 列中提取季度，并将季度值（1 到 4）分配给 `DataFrame df` 中名为 'Quarter' 的新列。

7.  步骤 7：`df = df.set_index("Date")`
    这行代码使用 `set_index()` 方法将 'Date' 列设置为 `DataFrame df` 的索引。此步骤在处理时间序列数据时很有用，因为它允许基于日期进行轻松索引和切片。

8.  步骤 8：`print(df.head(10).to_string())`
    这行代码打印修改后的 `DataFrame df` 的前 10 行，包括新添加的时间相关列 `('Day', 'Month', 'Year', 'Week', 'Quarter')` 及其各自的值。使用 `to_string()` 方法确保整个 `DataFrame` 被打印而不被截断。

总体而言，此代码片段向 `DataFrame df` 添加了多个时间相关列，并将 'Date' 列设置为索引。它提供了额外的粒度，并允许在数据集中进行基于时间的分析和筛选。

| 123456789101112 | #提取日、月、周、季度和年份 df['Date'] = pd.to_datetime(df['Date'])df['Day'] = df['Date'].dt.weekdaydf['Month'] = df['Date'].dt.monthdf['Year'] = df['Date'].dt.yeardf['Week']= df['Date'].dt.weekdf['Quarter']= df['Date'].dt.quarter#将 Date 列设置为索引 df = df.set_index("Date")print(df.head(10).to_string()) |

**输出**：
```
Open High Low Close Adj Close Volume Day Month Year Week Quarter
Date
1997-05-15 2.437500 2.500000 1.927083 1.958333 1.958333 72156000 3 5 1997 20 2
1997-05-16 1.968750 1.979167 1.708333 1.729167 1.729167 14700000 4 5 1997 20 2
1997-05-19 1.760417 1.770833 1.625000 1.708333 1.708333 6106800 0 5 1997 21 2
1997-05-20 1.729167 1.750000 1.635417 1.635417 1.635417 5467200 1 5 1997 21 2
1997-05-21 1.635417 1.645833 1.375000 1.427083 1.427083 18853200 2 5 1997 21 2
1997-05-22 1.437500 1.447917 1.312500 1.395833 1.395833 11776800 3 5 1997 21 2
1997-05-23 1.406250 1.520833 1.333333 1.500000 1.500000 15937200 4 5 1997 21 2
1997-05-27 1.510417 1.645833 1.458333 1.583333 1.583333 8697600 1 5 1997 22 2
1997-05-28 1.625000 1.635417 1.531250 1.531250 1.531250 4574400 2 5 1997 22 2
1997-05-29 1.541667 1.541667 1.479167 1.505208 1.505208 3472800 3 5 1997 22 2
```

#### 步骤 2：创建用于可视化的虚拟数据框，并将日和月从数字转换为有意义的字符串。

此代码基于 DataFrame `df` 创建一个用于可视化的虚拟 DataFrame `df_dummy`。它还将 'Day'、'Month' 和 'Quarter' 列中的数值转换为有意义的字符串表示。让我们分解代码：

1.  步骤 1：`df_dummy = df.copy()`
    这行代码创建 DataFrame `df` 的副本并将其分配给新的 DataFrame `df_dummy`。创建副本可确保在可视化过程中不会修改原始 DataFrame `df`。

2.  步骤 2：`days = {0:'Sunday',1:'Monday',2:'Tuesday',3:'Wednesday',4:'Thursday',5: 'Friday',6:'Saturday'}`
    这行代码定义了一个字典 `days`，将表示星期几的数值（0 到 6）映射到其对应的字符串名称。

3.  步骤 3：`df_dummy['Day'] = df_dummy['Day'].map(days)`
    这行代码使用 `map()` 函数将 DataFrame `df_dummy` 中 'Day' 列的值映射到其对应的字符串名称。它用 `days` 字典中对应的星期名称替换数值。

4.  步骤 4：`months = {1:'January', 2:'February', 3:'March', 4:'April', 5:'May', 6:'June',7:'July',8:'August',9:'September',10:'October',11:'November',12:'December'}`
    这行代码定义了一个字典 `months`，将表示月份的数值（1 到 12）映射到其对应的字符串名称。

5.  步骤 5：`df_dummy['Month'] = df_dummy['Month'].map(months)`
    这行代码使用 `map()` 函数将 DataFrame `df_dummy` 中 'Month' 列的值映射到其对应的字符串名称。它用 `months` 字典中对应的月份名称替换数值。

6.  步骤 6：`quarters = {1:'Jan-March', 2:'April-June',3:'July-Sept',4:'Oct-Dec'}`
    这行代码定义了一个字典 `quarters`，将表示季度的数值（1 到 4）映射到其对应的字符串名称。

7.  步骤 7：`df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)`



这行代码使用 `map()` 函数，将 DataFrame `df_dummy` 中 'Quarter' 列的值映射到其对应的字符串名称。它用 `quarters` 字典中对应的季度名称替换了数值。总体而言，这段代码片段创建了一个基于 `df` 的虚拟 DataFrame `df_dummy`，并将 'Day'、'Month' 和 'Quarter' 列中的数值转换为有意义的字符串表示。这种转换提高了数据的可解释性，并允许对时间相关特征进行更直观的可视化。

```
#创建用于可视化的虚拟数据框
df_dummy=df.copy()

#将天和月从数值转换为有意义的字符串
days = {0:'Sunday',1:'Monday',2:'Tuesday',3:'Wednesday',4:'Thursday',5: 'Friday',6:'Saturday'}
df_dummy['Day'] = df_dummy['Day'].map(days)

months={1:'January',2:'February',3:'March',4:'April', 5:'May',6:'June',7:'July',8:'August',9:'September', 10:'October',11:'November',12:'December'}
df_dummy['Month']= df_dummy['Month'].map(months)

quarters = {1:'Jan-March', 2:'April-June',3:'July-Sept', 4:'Oct-Dec'}
df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)

print(df_dummy.head(10).to_string())
```

**输出**：

### 可视化时间相关特征

#### 步骤 1
定义 `plot_pie_bar_chart()` 方法，用于绘制变量的案例分布饼图和条形图作为子图。它创建一个饼图和一个水平条形图作为子图。该函数接受以下参数：

*   `df`：包含数据的 `DataFrame`。
*   `var`：DataFrame 中将为其创建饼图和条形图的变量/列。
*   `title`（可选）：图表的标题。

让我们分解代码：

1.  **步骤 1**：`plt.figure(figsize=(20,10))`
    这行代码使用 matplotlib 库的 `plt.figure()` 函数创建一个具有指定大小的新图形。`figsize` 参数以英寸为单位设置图形的宽度和高度。

2.  **步骤 2**：`plt.subplot(121)`
    这行代码创建一个包含 1 行 2 列的子图网格，并选择第一个子图作为当前绘图子图。(121) 参数表示有 1 行、2 列，当前子图是第一个。

3.  **步骤 3**：`label_list = list(df[var].value_counts().index)`
    这行代码创建一个列表，包含 DataFrame `df` 中指定列 `var` 的唯一值。`value_counts()` 函数计算每个唯一值的出现次数，`index` 属性以索引对象的形式检索唯一值，然后将其转换为列表。

4.  **步骤 4**：`df[var].value_counts().plot.pie(...)`
    这行代码使用 pandas Series 的 `plot.pie()` 函数绘制饼图。`value_counts()` 函数计算指定列 `var` 中每个唯一值的出现次数。指定了其他参数来自定义饼图外观，例如颜色、起始角度、标签、楔形属性、阴影和文本属性。

5.  **步骤 5**：`plt.title("Case distribution of "+ var +" variable "+title, fontsize=25)`
    这行代码使用 matplotlib 的 `title()` 函数设置饼图的标题。标题包含变量名 (`var`) 和可选的自定义标题 (`title` 参数)。

6.  **步骤 6**：`plt.subplot(122)`
    这行代码创建第二个子图并将其选为当前绘图子图。(122) 参数表示有 1 行、2 列，当前子图是第二个。

7.  **步骤 7**：`ax = df[var].value_counts().plot(kind="barh")`
    这行代码使用 pandas Series 的 `plot()` 函数，设置 `kind="barh"`，绘制水平条形图。`value_counts()` 函数计算指定列 `var` 中每个唯一值的出现次数。生成的水平条形图被赋值给 `ax` 变量。

8.  **步骤 8**：`ax.text(.7,i,j,weight = "bold",fontsize=30)`
    这行代码向水平条形图添加文本注释。它在条形上显示计数值 (`j`)，具有特定的位置（x 坐标 0.7）、字体粗细和字体大小。

9.  **步骤 9**：`plt.title("Count of "+ var +" cases " +title, fontsize=30)`
    这行代码设置水平条形图的标题，类似于步骤 5。

10. **步骤 10**：`plt.show()`
    这行代码显示包含两个子图的整体图形。

总体而言，该函数提供了一种便捷的方式来并排创建饼图和水平条形图，展示 `DataFrame` 中特定变量的案例分布和计数。该函数允许自定义图表外观，并提供包含自定义标题的选项。

```
#定义函数以创建饼图和条形图作为子图
def  plot_pie_bar_chart(df,var, title=""):
    plt.figure(figsize=(20,10))
    plt.subplot(121)
    label_list = list(df[var].value_counts().index)
    df[var].value_counts().plot.pie(autopct = "%1.1f%%",
                                    colors = sns.color_palette("prism",7),
                                    startangle = 60,
                                    labels=label_list,
                                    wedgeprops={"linewidth":2,"edgecolor":"k"},
                                    shadow =True, 
                                    textprops={'fontsize': 25})
    plt.title("Case distribution of "+ var +" variable "+title, fontsize=25)
    plt.subplot(122)
    ax = df[var].value_counts().plot(kind="barh")
    for i,j in  enumerate(df[var].value_counts().values):
        ax.text(.7,i,j,weight = "bold",fontsize=30)
    plt.title("Count of "+ var +" cases " +title, fontsize=30)
    plt.show()
```

#### 步骤 2
绘制 `Year` 的案例分布。该代码用于创建饼图和水平条形图，以可视化 `df_dummy` DataFrame 中 `"Year"` 变量的案例分布。结果如图 1.4 所示。

```
#绘制 Year 的案例分布
plot_pie_bar_chart(df_dummy, "Year")
```

![Image](img/image7.png)
**图 1.4** `Year` 列的案例分布

![Image](img/image8.png)
**图 1.5** `Day` 列的案例分布

#### 步骤 2
绘制 `Day` 的案例分布。该代码用于创建饼图和水平条形图，以可视化 `df_dummy` DataFrame 中 `"Day"` 变量的案例分布。

```
#绘制 Day 的案例分布
plot_pie_bar_chart(df_dummy, "Day")
```

结果如图 1.5 所示。

#### 步骤 3
绘制 `Month` 的案例分布。该代码将生成饼图和水平条形图，显示 `df_dummy` DataFrame 中每个月的案例分布和计数。饼图代表每个月的案例比例，而水平条形图显示每个月的案例计数。

```
#绘制 Month 的案例分布
plot_pie_bar_chart(df_dummy, "Month")
```

结果如图 1.6 所示。

![Image](img/image9.png)
**图 1.6** `Month` 列的案例分布

![Image](img/image10.png)
**图 1.7** `Quarter` 列的案例分布

#### 步骤 4
绘制 `Quarter` 的案例分布。该代码将生成饼图和水平条形图，显示 `df_dummy` DataFrame 中每个季度的案例分布和计数。饼图代表每个季度的案例比例，而水平条形图显示每个季度的案例计数。

```
#绘制 Quarter 的案例分布
plot_pie_bar_chart(df_dummy, "Quarter")
```

结果如图 1.7 所示。

### 可视化散点分布




#### 步骤 1

绘制“Open”与“Volume”变量的散点分布图，点的颜色根据`df_dummy DataFrame`中的“Year”变量设置。此代码使用`matplotlib`的`subplots()`函数创建一个指定大小的图形。然后，使用`seaborn`的`scatterplot()`函数绘制散点图。`x`参数设置为“Open”，`y`参数设置为“Volume”，分别定义 x 轴和 y 轴的变量。`hue`参数设置为“Year”，根据年份为点着色。`palette`参数设置为“deep”，为不同年份使用深色调色板。生成的散点图显示在图形上。

```
#Plots the scatter distribution of Open versus Volume versus Year
fig, ax1 = plt.subplots(figsize=(15,10))
sns.scatterplot(data=df_dummy, x="Open", y="Volume", hue="Year", palette="deep", ax=ax1)
```

让我们逐步分解代码：

1.  **步骤 1**: `fig, ax1 = plt.subplots(figsize=(15,10))`
    这行代码使用`matplotlib`的`subplots()`函数创建一个新的图形和坐标轴对象。`figsize`参数以英寸为单位设置图形的大小，宽度为 15，高度为 10。`subplots()`函数返回图形（`fig`）和坐标轴对象（`ax1`）。

2.  **步骤 2**: `sns.scatterplot(data=df_dummy, x="Open", y="Volume", hue="Year", palette="deep", ax=ax1)`
    这行代码使用`seaborn`（`sns`）的`scatterplot()`函数绘制散点图。`data`参数指定要绘制数据的 DataFrame（`df_dummy`）。`x`参数设置为“Open”，代表 x 轴的值。`y`参数设置为“Volume”，代表 y 轴的值。`hue`参数设置为“Year”，表示点将根据“Year”列的值着色。`palette`参数设置为“deep”，为不同年份使用深色调色板。最后，`ax`参数设置为`ax1`，表示绘制散点图的坐标轴对象。

3.  **步骤 3**: 生成的散点图显示在图形上。

总之，该代码生成一个散点图，可视化“Open”和“Volume”变量之间的关系，点的颜色基于“Year”变量。这有助于探索这些变量之间任何潜在的模式或趋势。结果如图 1.8 所示。

![Image](img/image11.png)
**图 1.8** “Open”与“Volume”与“Year”的散点分布

#### 步骤 2

绘制`Low`与`Volume`与`Month`的散点分布图。

```
#Plots the scatter distribution of Low versus Volume versus Month
fig, ax1 = plt.subplots(figsize=(15,10))
sns.scatterplot(data=df_dummy, x="Low", y="Month", hue="Month", palette="deep", ax=ax1)
```

以下是对您提供代码的逐步解释：

1.  `fig, ax1 = plt.subplots(figsize=(15,10))`：第一行代码使用`matplotlib.pyplot`模块中的`subplots`函数创建用于绘图的图形和坐标轴对象。它将图形大小设置为宽度 15 单位，高度 10 单位。返回的对象被分配给`fig`和`ax1`变量。

2.  `sns.scatterplot(data=df_dummy, x="Low", y="Month", hue="Month", palette="deep", ax=ax1)`：第二行代码使用`seaborn`库的`scatterplot()`函数创建散点图。`data`参数指定包含要绘制数据的 DataFrame（`df_dummy`）。`x`参数设置为“Low”，代表将绘制在 x 轴上的变量。`y`参数设置为“Month”，代表将绘制在 y 轴上的变量。`hue`参数设置为“Month”，这意味着散点图中每个数据点的颜色将由 DataFrame 中“Month”列的相应值决定。这将允许您直观地区分不同的月份。`palette`参数设置为“deep”，指定将用于不同月份的调色板。“deep”调色板提供了一组适合分类数据的不同颜色。`ax`参数设置为`ax1`，指定绘制散点图的坐标轴对象。这是必要的，因为我们之前使用`subplots`创建了坐标轴对象`ax1`。

总之，此代码将创建一个散点图，x 轴为“Low”值，y 轴为“Month”值，不同颜色代表不同的月份。图形的大小为宽度 15 单位，高度 10 单位。结果如图 1.9 所示。

![Image](img/image12.png)
**图 1.9** “Low”与“Volume”与“Month”的散点分布

#### 步骤 3

绘制`Adj Close`与`Volume`与`Quarter`的散点分布图。以下是代码的逐步解释：

1.  第一行代码使用`matplotlib.pyplot`模块中的`subplots`函数创建用于绘图的图形和坐标轴对象。它将图形大小设置为宽度 15 单位，高度 10 单位。返回的对象被分配给`fig`和`ax1`变量。

2.  第二行代码使用`seaborn`库的`scatterplot()`函数创建散点图。`data`参数指定包含要绘制数据的 DataFrame（`df_dummy`）。`x`参数设置为“Adj Close”，代表将绘制在 x 轴上的变量。`y`参数设置为“Volume”，代表将绘制在 y 轴上的变量。

3.  `hue`参数设置为“Quarter”，这意味着散点图中每个数据点的颜色将由 DataFrame 中“Quarter”列的相应值决定。这将允许您直观地区分不同的季度。

4.  `palette`参数设置为“deep”，指定将用于不同季度的调色板。“deep”调色板提供了一组适合分类数据的不同颜色。

5.  `ax`参数设置为`ax1`，指定绘制散点图的坐标轴对象。这是必要的，因为我们之前使用`subplots`创建了坐标轴对象`ax1`。

总之，此代码将创建一个散点图，x 轴为“Adj Close”值，y 轴为“Volume”值，不同颜色代表不同的季度。图形的大小为宽度 15 单位，高度 10 单位。

```
#Plots the scatter distribution of Adj Close versus Volume versus Quarter
fig, ax1 = plt.subplots(figsize=(15,10))
sns.scatterplot(data=df_dummy, x="Adj Close", y="Volume", hue="Quarter", palette="deep", ax=ax1)
```

结果如图 1.10 所示。

![Image](img/image13.png)
**图 1.10** `Adj Close`与`Volume`与`Month`的散点分布

#### 步骤 4

绘制`High`与`Volume`与`Day`的散点分布图：

```
#Plots the scatter distribution of high versus volume versus Day
fig, ax1 = plt.subplots(figsize=(15,10))
sns.scatterplot(data=df_dummy, x="High", y="Volume", hue="Day", palette="deep", ax=ax1)
```

结果如图 1.11 所示。

![Image](img/image14.png)
**图 1.11** “High”与“Volume”与“Day”的散点分布

### 可视化分组数据框

### 可视化分组数据框

#### 步骤 1

定义`plot_group()`以绘制分组 DataFrame 的分布图。用于绘制分组 DataFrame 的分布。以下是代码的逐步解释：

1.  该函数使用语法`def plot_group(df, title=""):`定义。它接受两个参数：`df`，代表要绘制的分组 DataFrame；以及`title`，一个可选参数，用于指定绘图的标题。`title`的默认值为空字符串。




#### 2. 绘制分组数据分布

`plt.figure(figsize=(20,10))` 代码创建一个指定大小为宽度 20 单位、高度 10 单位的新图形。这设置了绘图的整体大小。

`plt.subplot(121)` 代码创建一个包含 1 行 2 列的子图网格，并将当前子图设置为第一个位置（即左侧子图）。

`label_list = list(df.index)` 代码提取数据框的索引值并将其赋值给 `label_list` 变量。这些值将用作饼图的标签。

`df.plot.pie(...)` 代码从分组数据框 (`df`) 创建一个饼图。`autopct` 参数格式化饼图上显示的百分比，`colors` 指定要使用的调色板，`startangle` 设置第一个扇形开始的角度，`labels` 将 `label_list` 分配为每个扇形的标签，`wedgeprops` 自定义扇形的外观，`shadow` 为饼图添加阴影效果，`textprops` 指定饼图上标签的字体大小。

`plt.title(title, fontsize=25)` 代码使用指定的 `title` 参数为左侧子图添加标题，并将字体大小设置为 25。

`plt.subplot(122)` 代码在绘图的右侧创建第二个子图。

`ax = df.plot(kind="barh", color={"salmon"})` 代码从分组数据框 (`df`) 创建一个水平条形图。`kind` 参数设置为 `"barh"` 以创建水平条形图，`color` 参数将条形的颜色设置为 `"salmon"`。

`for i, j in enumerate(df.values):` 循环遍历分组数据框的值。`i` 变量表示值的索引，`j` 表示值本身。

`ax.text(.7, i, j, weight="bold", fontsize=15)` 代码在指定位置（x 轴上的 .7，y 轴上的 i）为每个条形添加文本标签。`weight` 参数将字体粗细设置为 `"bold"`，`fontsize` 参数将字体大小设置为 15。

`plt.title(title, fontsize=25)` 代码使用指定的 `title` 参数为右侧子图添加标题，并将字体大小设置为 25。

`plt.show()` 代码显示绘图。

总体而言，此函数创建一个包含两个子图的图形：左侧的饼图表示分组数据框的分布，右侧的水平条形图显示分组数据框的值。`title` 参数可用于为绘图指定标题。

```python
#Defines function to plot distribution of a grouped dataframe
def plot_group(df, title=""):
    plt.figure(figsize=(20,10))
    plt.subplot(121)
    label_list = list(df.index)
    df.plot.pie(autopct = "%1.1f%%",
                colors = sns.color_palette("prism",7),
                startangle = 60,
                labels=label_list,
                wedgeprops={"linewidth":2,"edgecolor":"k"},
                shadow =True, textprops={'fontsize': 16})
    plt.title(title, fontsize=25)
    plt.subplot(122)
    ax = df.plot(kind="barh",color={"salmon"})
    for i,j in enumerate(df.values):
        ax.text(.7,i,j, weight = "bold", fontsize=15)
    plt.title(title, fontsize=25)
    plt.show()
```

#### 步骤 2：按年份绘制总量分布

按年份绘制总量分布。其工作原理如下：

1.  `df_dummy.groupby('Year')['Volume'].sum()` 按 `'Year'` 列对数据框 `df_dummy` 进行分组，并计算每年 `'Volume'` 列的总和。这创建了一个显示每年总量的新数据框。

2.  生成的分组数据框作为第一个参数传递给 `plot_group()` 函数：`plot_group(df_dummy.groupby('Year')['Volume'].sum(), "The distribution of Volume by Year")`。这将是函数的 `df` 参数。

3.  传递给 `plot_group()` 的第二个参数是绘图的标题：`"The distribution of Volume by Year"`。这将是函数的 `title` 参数。

4.  在 `plot_group()` 函数内部，使用 `plt.figure(figsize=(20,10))` 创建一个大小为宽度 20 单位、高度 10 单位的图形。

5.  然后，函数使用 `plt.subplot(121)` 创建一个包含 1 行 2 列的子图网格，表示将使用左侧子图。

6.  使用 `df.plot.pie(...)` 以分组数据框作为数据创建一个饼图。饼图显示按年份划分的总量分布。`autopct` 参数格式化饼图上显示的百分比，`colors` 指定要使用的调色板，`startangle` 设置第一个扇形开始的角度，`labels` 将分组数据框的索引值分配为每个扇形的标签，`wedgeprops` 自定义扇形的外观，`shadow` 为饼图添加阴影效果，`textprops` 指定饼图上标签的字体大小。

7.  `plt.title(title, fontsize=25)` 代码为左侧子图添加指定的标题。

8.  然后，函数使用 `plt.subplot(122)` 创建右侧子图。

9.  使用 `df.plot(kind="barh", color={"salmon"})` 以分组数据框作为数据创建一个水平条形图。`kind` 参数设置为 `"barh"` 以创建水平条形图，`color` 参数将条形的颜色设置为 `"salmon"`。

10. 使用 `ax.text(.7, i, j, weight="bold", fontsize=15)` 为每个条形添加文本标签，其中 `i` 表示条形的索引，`j` 表示值。标签显示在每个条形的右侧，并自定义了字体粗细和大小。

11. `plt.title(title, fontsize=25)` 代码为右侧子图添加指定的标题。

12. 最后，调用 `plt.show()` 以显示绘图。

总之，该代码使用 `plot_group()` 函数绘制按年份划分的总量分布。该函数创建一个包含两个子图的图形：左侧的饼图显示按年份划分的总量分布，右侧的水平条形图显示每年的总量。绘图的标题为 "The distribution of Volume by Year"。

```python
#Plots which year have most volumes
plot_group(df_dummy.groupby('Year')['Volume'].sum(), "The distribution of Volume by Year")
```

结果如图 1.12 所示。
![Image](img/image15.png)
**图 1.12** 显示哪一年拥有最多的交易量。

#### 步骤 3：按星期几绘制总量分布

同样地，按星期几绘制总量分布。

```python
#Plots which days of the have most volumes
plot_group(df_dummy.groupby('Day')['Volume'].sum(), "The distribution of Volume by Day")
```

结果如图 1.13 所示。
![Image](img/image16.png)
**图 1.13** 显示一周中哪几天拥有最多的交易量。

#### 步骤 4：按月份绘制总量分布

同样地，按月份绘制总量分布。

```python
#Plots which month have most volumes
plot_group(df_dummy.groupby('Month')['Volume'].sum(), "The distribution of volume by Month")
```

结果如图 1.14 所示。
![Image](img/image17.png)
**图 1.14** 显示哪个月份拥有最多的交易量。

#### 步骤 5：按季度绘制总量分布

同样地，按季度绘制总量分布。

```python
#Plots which quarter have most volumes
plot_group(df_dummy.groupby('Quarter')['Volume'].sum(), "The distribution of volume by Quarter")
```

结果如图 1.15 所示。
![Image](img/image18.png)
**图 1.15** 显示哪个季度拥有最多的交易量。

### 统计描述与分类特征直方图

#### 步骤 1：打印数据集的统计描述

打印数据集的统计描述。该代码使用 `describe()` 函数打印数据框 `df` 的统计描述。其工作原理如下：

`df.describe()` 计算数据框 `df` 的摘要统计信息。它计算数据框每一列的各种统计信息，例如计数、均值、标准差、最小值、四分位数和最大值。



2. `.T` 用于转置生成的汇总统计数据框，交换行和列。这样做是为了使输出更易于阅读。

3. `.to_string()` 将转置后的汇总统计数据框转换为字符串表示形式。

4. 最后，使用 `print()` 来显示转置后的汇总统计数据框的字符串表示形式。

`describe()` 函数提供了数据集分布的集中趋势、离散程度和形状的快速概览。生成的输出将显示数据框每一列的统计摘要，包括计数（非空值的数量）、均值、标准差、最小值、四分位数（25%、50% 和 75%）以及最大值。通过使用 `.T` 和 `.to_string()`，输出被格式化为表格结构，其中列代表统计度量，每行对应于原始数据框中的特定列。总体而言，此代码以可读的表格格式打印数据框 `df` 的统计描述。

```
#打印统计描述
print(df.describe().T.to_string())
```

**输出**：

| 步骤 2 | 定义 `hist_dist()` 方法以绘制特征的直方图分布。它绘制数据框中某个特征的直方图分布。以下是代码的逐步解释： |

1. 函数 `hist_dist()` 接受多个参数：`df` 代表数据框，`feat` 代表要绘制的特征，`num_bin` 指定直方图的分箱数量，`lower` 和 `upper` 代表用于突出显示特定条形的下限和上限，`ax1` 是将绘制直方图的坐标轴对象。

2. `plt.subplots_adjust(wspace=0.25, hspace=0.25)` 代码调整子图之间的水平（`wspace`）和垂直（`hspace`）间距。这样做是为了在创建多个图表时，在子图之间留出一些空间。

3. `sns.histplot(...)` 代码使用 `seaborn` 库中的 `histplot()` 函数创建直方图。`data` 参数指定数据框（`df`），`x` 参数指定要绘制的特征（`feat`）。`ax` 参数设置为 `ax1`，以指定绘制直方图的坐标轴对象。

4. `kde=True` 参数向直方图添加核密度估计曲线，提供底层分布的平滑表示。

5. `bins=num_bin` 参数设置直方图的分箱数量，决定分布表示的粒度。

6. `line_kws={'lw': 5}` 参数将直方图条形的线宽设置为 5，使其在视觉上更突出。

7. `ax1.set_title(...)` 代码为直方图添加标题，将字符串 `"Histogram Distribution of"` 与指定的特征（`feat`）组合起来。

8. `ax1.set_xlabel(...)` 和 `ax1.set_ylabel(...)` 代码分别设置直方图的 x 轴和 y 轴标签。

9. `for p in ax1.patches:` 循环遍历代表直方图条形的每个矩形补丁。

10. `color = '#75bbfd' if (lower<=p.get_height()<=upper) else '#ff796c'` 这行代码根据条形的高度是否在指定的下限和上限范围内来设置其颜色。如果在范围内，颜色设置为 `'#75bbfd'`，否则设置为 `'#ff796c'`。

11. `p.set_facecolor(color)` 代码将矩形补丁的填充颜色设置为指定的颜色。

12. `ax1.annotate(...)` 代码为每个直方图条形添加文本注释。它使用 `format(p.get_height(), '.0f')` 显示条形的高度，将文本定位在条形的中心，并在条形上方添加 10 点的偏移量。字体粗细、大小和颜色都经过自定义。

总体而言，此函数为数据框中的指定特征创建带有核密度估计曲线的直方图。直方图条形根据其高度是否在指定范围内而被着以不同颜色。该函数还为直方图添加了标题、x 轴和 y 轴标签以及条形上的文本注释。

```
#绘制特征的直方图分布
def hist_dist(df, feat, num_bin, lower, upper, ax1):
    plt.subplots_adjust(wspace=0.25, hspace=0.25)
    sns.histplot(data=df, x=feat, ax=ax1, kde=True, bins=num_bin, line_kws={'lw': 5})
    ax1.set_title('Histogram Distribution of ' + feat, fontsize=25)
    ax1.set_xlabel(feat, fontsize=20)
    ax1.set_ylabel('Count', fontsize=20)
    for p in ax1.patches:
        color = '#75bbfd' if (lower <= p.get_height() <= upper) else '#ff796c'
        p.set_facecolor(color)
        ax1.annotate(format(p.get_height(), '.0f'),
                     (p.get_x() + p.get_width() / 2., p.get_height()),
                     ha='center', va='center', xytext=(0, 10),
                     weight="bold", fontsize=20,
                     textcoords='offset points')
```

| 步骤 3 | 定义两个新函数：`put_label_stacked_bar()` 和 `dist_one_vs_another_plot()`。以下是每个函数的解释： |

1. `put_label_stacked_bar(ax, fontsize)`：此函数在条形图的每个堆叠条形内添加标签。其工作原理如下：

* 该函数接受两个参数：`ax` 是代表条形图的坐标轴对象，`fontsize` 指定标签的字体大小。

* 循环 `for rect in ax.patches:` 遍历条形图中的每个矩形补丁。

* 在循环内部，函数检索每个条形的信息，例如其高度、宽度、x 坐标和 y 坐标。

* 条形的高度用作其标签，`f'{height:.0f}'` 将高度格式化为无小数位的字符串。

* `label_x` 和 `label_y` 变量计算标签将放置的坐标，即每个条形的中心。

* `if height > 0:` 条件确保仅向高度为正的条形添加标签。

* 最后，`ax.text(...)` 代码在指定的坐标（`label_x` 和 `label_y`）处添加标签文本，使用指定的参数，如水平对齐（`ha='center'`）、垂直对齐（`va='center'`）、字体粗细（`weight='bold'`）和字体大小（`fontsize`）。

2. `dist_one_vs_another_plot(df, cat1, cat2, ax1, title="")`：此函数使用堆叠条形图绘制一个变量（`cat1`）相对于另一个变量（`cat2`）的分布。其工作原理如下：

* 该函数接受多个参数：`df` 代表数据框，`cat1` 代表绘制在 x 轴上的变量，`cat2` 代表堆叠在 y 轴上的变量，`ax1` 是将绘制堆叠条形图的坐标轴对象，`title` 是用于图表标题的可选参数。

* `group_by_stat = df.groupby([cat1, cat2]).size()` 这行代码按 `cat1` 和 `cat2` 对数据框 `df` 进行分组，并计算每组内的案例数量。

* `group_by_stat.unstack().plot(kind='bar', stacked=True, ax=ax1, grid=True)` 代码使用 plot 函数创建堆叠条形图。`unstack()` 方法将分组数据重塑为以 `cat1` 为 x 轴，`cat2` 的每个唯一值为堆叠条形。条形是堆叠的（`stacked=True`），图表绘制在指定的 `ax1` 坐标轴对象上。`grid=True` 参数为图表添加网格线。

* `ax1.set_title(...)`、`ax1.set_ylabel(...)` 和 `ax1.set_xlabel(...)` 代码分别设置图表标题、y 轴标签和 x 轴标签。

* `put_label_stacked_bar(ax1, 17)` 代码调用 `put_label_stacked_bar()` 函数，以 17 的字体大小在每个堆叠条形内添加标签。

* 最后，调用 `plt.show()` 来显示堆叠条形图。



总体而言，`put_label_stacked_bar()` 函数在条形图的堆叠条形内部添加标签，而 `dist_one_vs_another_plot()` 函数则创建一个堆叠条形图，展示一个变量相对于另一个变量的分布情况。

```python
#Puts label inside stacked bar
def put_label_stacked_bar(ax, fontsize):
    #patches is everything inside of the chart
    for rect in ax.patches:
        # Find where everything is located
        height = rect.get_height()
        width = rect.get_width()
        x = rect.get_x()
        y = rect.get_y()
        # The height of the bar is the data value and can be used as the label
        label_text = f'{height:.0f}'
        # ax.text(x, y, text)
        label_x = x + width / 2
        label_y = y + height / 2
        # plots only when height is greater than specified value
        if height > 0:
            ax.text(label_x, label_y, label_text, \
                    ha='center', va='center', \
                    weight = "bold", fontsize=fontsize)

#Plots the distribution of one variable against another variable
def dist_one_vs_another_plot(df, cat1, cat2, ax1, title=""):
    cmap=plt.cm.Blues
    cmap1=plt.cm.coolwarm_r
    group_by_stat = df.groupby([cat1, cat2]).size()
    group_by_stat.unstack().plot(kind='bar', \
                                 stacked=True, ax=ax1, grid=True)
    ax1.set_title('Stacked Bar Plot of '+ \
                  cat1 +' (number of cases) '+title, fontsize=20)
    ax1.set_ylabel('Number of Cases', fontsize=20)
    ax1.set_xlabel(cat1, fontsize=20)
    put_label_stacked_bar(ax1, 17)
    plt.show()
```

#### 步骤 4：特征分类

对 `High`、`Low`、`Open`、`Close`、`Adj Close` 和 `Volume` 特征进行分类。代码通过将数据框 `df_dummy` 中的多个特征划分为预定义的范围来进行分类。以下是每个步骤的解释：

1.  **对 "High" 特征进行分类：**

    *   使用 `pd.cut()` 函数为数据框 `df_dummy` 的 "High" 特征创建分类区间。

    *   使用指定的区间 `[0, 200, 500, 750, 1000, 3000]` 将特征值划分为特定范围。

    *   `labels` 参数为每个区间范围分配标签：`['0-200', '200-500', '500-750', '750-1000', '1000-3000']`。

    *   生成的分类值存储在 `df_dummy` 中一个名为 "Cat_High" 的新列中。

2.  **对 "Low" 特征进行分类：**

    *   与上一步类似，使用相同的区间和标签对 "Low" 特征进行分类。

    *   生成的分类值存储在 `df_dummy` 中一个名为 "Cat_Low" 的新列中。

3.  **对 "Open" 特征进行分类：**

    *   使用与前几步相同的区间和标签对 "Open" 特征进行分类。

    *   生成的分类值存储在 `df_dummy` 中一个名为 "Cat_Open" 的新列中。

4.  **对 "Close" 特征进行分类：**

    *   使用与前几步相同的区间和标签对 "Close" 特征进行分类。

    *   生成的分类值存储在 `df_dummy` 中一个名为 "Cat_Close" 的新列中。

5.  **对 "Adj Close" 特征进行分类：**

    *   使用与前几步相同的区间和标签对 "Adj Close" 特征进行分类。

    *   生成的分类值存储在 `df_dummy` 中一个名为 "Cat_Adj_Close" 的新列中。

6.  **对 "Volume" 特征进行分类：**

    *   使用自定义区间 `[400000, 2000000, 10000000, 50000000, 100000000, 200000000]` 对 "Volume" 特征进行分类。

    *   `labels` 参数为每个区间范围分配标签：`['400k-2M', '2M-10M', '10M-50M', '50M-100M', '100M-200M']`。

    *   生成的分类值存储在 `df_dummy` 中一个名为 "Cat_Volume" 的新列中。

总体而言，此代码对 `df_dummy` 数据框中的多个数值特征应用了分箱或分类处理，并创建了新列来存储相应的分类值。每个特征的特定区间范围和标签都是定制的。

```python
#Categorizes High feature
labels = ['0-200', '200-500', '500-750','750-1000', '1000-3000']
df_dummy["Cat_High"] = pd.cut(df_dummy["High"], \
[0, 200, 500, 750, 1000, 3000], labels=labels)

#Categorizes Low feature
labels = ['0-200', '200-500', '500-750','750-1000', '1000-3000']
df_dummy["Cat_Low"] = pd.cut(df_dummy["Low"], \
[0, 200, 500, 750, 1000, 3000], labels=labels)

#Categorizes Open feature
labels = ['0-200', '200-500', '500-750','750-1000', '1000-3000']
df_dummy["Cat_Open"] = pd.cut(df_dummy["Open"], \
[0, 200, 500, 750, 1000, 3000], labels=labels)

#Categorizes Close feature
labels = ['0-200', '200-500', '500-750','750-1000', '1000-3000']
df_dummy["Cat_Close"] = pd.cut(df_dummy["Close"], \
[0, 200, 500, 750, 1000, 3000], labels=labels)

#Categorizes Adj Close feature
labels = ['0-200', '200-500', '500-750','750-1000', '1000-3000']
df_dummy["Cat_Adj_Close"] = pd.cut(df_dummy["Adj Close"], \
[0, 200, 500, 750, 1000, 3000], labels=labels)

#Categorizes Volume feature
labels = ['400k-2M', '2M-10M', '10M-50M','50M-100M', '100M-200M']
df_dummy["Cat_Volume"] = pd.cut(df_dummy["Volume"], \
[400000, 2000000, 10000000, 50000000, 100000000, 200000000], labels=labels)
```

#### 步骤 5：绘制直方图和堆叠条形图

绘制 `High` 特征的直方图分布，以及分类后的 `High` 变量相对于分类后的 `Volume` 变量在堆叠条形图中的案例分布。以下是每个步骤的解释：

1.  **创建图形和子图：**

    *   `plt.subplots(2, figsize=(25, 20), facecolor='#fbe7dd')` 代码创建一个包含两个子图的图形，子图以 2x1 网格排列。

    *   参数 `2` 指定了网格中的行数（2 行）。

    *   参数 `figsize=(25, 20)` 将图形大小设置为 (25, 20) 英寸。

    *   参数 `facecolor='#fbe7dd'` 将图形的背景颜色设置为浅色调。

2.  **绘制 "High" 特征的直方图：**

    *   `hist_dist(df, 'High', 50, 400, 750, axs[0])` 代码调用 `hist_dist()` 函数来绘制直方图。

    *   该直方图基于数据框 `df` 的 "High" 特征。

    *   直方图使用 50 个区间创建（`num_bin=50`）。

    *   x 轴的范围限制在区间 [400, 750] 内（`lower=400`，`upper=750`）。

    *   直方图绘制在第一个子图上（`axs[0]`）。

3.  **绘制堆叠条形图：**

    *   `dist_one_vs_another_plot(df_dummy, 'Cat_Volume', 'Cat_High', axs[1])` 代码调用 `dist_one_vs_another_plot()` 函数来绘制堆叠条形图。

    *   该堆叠条形图展示了 "Cat_High" 变量相对于 "Cat_Volume" 变量的分布情况。

    *   该图使用 `df_dummy` 数据框创建。

    *   堆叠条形基于两个变量中每个类别组合的计数。

    *   堆叠条形图绘制在第二个子图上（`axs[1]`）。

总体而言，该代码生成了一个包含两个子图的图形。第一个子图显示了 "High" 特征的直方图，而第二个子图则展示了分类后的 "Cat_High" 变量相对于分类后的 "Cat_Volume" 变量的堆叠条形图。

```python
fig, axs = plt.subplots(2, figsize=(25, 20), facecolor='#fbe7dd')

#Plots histogram distribution of High feature
hist_dist(df, 'High', 50, 400, 750, axs[0])

#Plots case distribution of categorized High variable against categorized Volume variable in stacked bar plots
dist_one_vs_another_plot(df_dummy, 'Cat_Volume', 'Cat_High', \
                         axs[1])
```

结果如图 1.16 所示。

![Image](img/image20.png)

**图 1.16** 展示 High 特征的直方图分布以及分类后的 High 变量相对于分类后的 Volume 变量的案例分布

#### 步骤 6：绘制 Adj Close 特征的图表

以同样的方式，绘制 `Adj Close` 特征的直方图分布，以及分类后的 `Adj Close` 变量相对于分类后的 `Volume` 变量在堆叠条形图中的案例分布。



## 分析年度数据

#### 步骤 1：绘制 2007 年的 **Open** 和 **Close** 特征

以下是每个步骤的解释：

1.  创建图形并设置属性：

    *   `plt.subplots(figsize=(20, 10), facecolor='#fbe7dd')` 代码创建一个具有特定尺寸和背景色的图形。
    *   `figsize=(20, 10)` 参数将图形尺寸设置为 (20, 10) 英寸。
    *   `facecolor='#fbe7dd'` 参数将图形的背景色设置为浅色调。

2.  设置 x 轴标签和标题：

    *   `plt.xlabel('Date', fontsize=15)` 代码将 x 轴的标签设置为 "Date"，字体大小为 15。
    *   `plt.title("The Open and Close over year 2007", fontsize=20)` 代码将绘图的标题设置为 "The Open and Close over year 2007"，字体大小为 20。

3.  绘制 "Open" 和 "Close" 特征的线条：

    *   `sns.lineplot(data=df_dummy[df_dummy["Year"]==2007]["Open"], color='red', marker='d', linewidth=5)` 代码绘制 "Open" 特征的线条。
    *   `df_dummy[df_dummy["Year"]==2007]["Open"]` 从数据框 `df_dummy` 中选择 2007 年的 "Open" 特征值。
    *   线条颜色为红色 (`color='red'`)，使用菱形标记 (`marker='d'`)，线宽为 5。
    *   `sns.lineplot(data=df_dummy[df_dummy["Year"]==2007]["Close"], color='blue', marker='d', linewidth=5)` 代码绘制 "Close" 特征的线条。
    *   `df_dummy[df_dummy["Year"]==2007]["Close"]` 从数据框 `df_dummy` 中选择 2007 年的 "Close" 特征值。
    *   线条颜色为蓝色 (`color='blue'`)，使用菱形标记 (`marker='d'`)，线宽为 5。

4.  添加图例并显示绘图：

    *   `plt.legend(["Open", "Close"], fontsize=20)` 代码向绘图添加图例，将线条标记为 "Open" 和 "Close"，字体大小为 20。
    *   `plt.show()` 代码显示绘图。

总体而言，该代码生成一个折线图，显示 2007 年的 "Open" 和 "Close" 特征。线条通过颜色和标记进行区分，并添加了图例以识别线条。

```python
#Plots Open and Close feature over year 2007
plt.subplots(figsize=(20,10),facecolor='#fbe7dd')
plt.xlabel('Date', fontsize=15)
plt.title("The Open and Close over year 2007", fontsize=20)
sns.lineplot(data=df_dummy[df_dummy["Year"]==2007]["Open"], color='red', marker='d', linewidth=5)
sns.lineplot(data=df_dummy[df_dummy["Year"]==2007]["Close"], color='blue', marker='d', linewidth=5)
plt.legend(["Open", "Close"], fontsize=20)
plt.show()
```

结果如图 1.18 所示。

![Image](img/image22.png)
**图 1.18** 2007 年的 **Open** 和 **Close** 特征折线图

![Image](img/image23.png)
**图 1.19** 2021 年 1-3 月的 Low 和 High 特征

#### 步骤 2：以类似方式绘制 2021 年 1-3 月的 **Low** 和 **High** 特征

```python
#Plots Low and High features over Jan-March year 2021
plt.subplots(figsize=(20,10),facecolor='#fbe7dd')
plt.xlabel('Date', fontsize=15)
plt.title("The Low and High over January-March year 2021", fontsize=20)
sns.lineplot(data=df_dummy[(df_dummy["Year"]==2021)&(df_dummy["Quarter"]=="Jan-March")]["Low"], color='red', marker='d', linewidth=5)
sns.lineplot(data=df_dummy[(df_dummy["Year"]==2021)&(df_dummy["Quarter"]=="Jan-March")]["High"], color='blue', marker='d', linewidth=5)
plt.legend(["Low", "high"], fontsize=20)
plt.show()
```

结果如图 1.19 所示。

#### 步骤 3：使用均值和指数加权移动平均 (EWMA) 绘制按年份的平均 "Adj Close"

以下是每个步骤的解释：

1.  创建图形并设置属性：

    *   `fig=plt.figure(figsize=(20,10))` 代码创建一个具有特定尺寸的图形。
    *   `plt.rcParams.update({'figure.dpi':120})` 代码更新图形的 dpi（每英寸点数）设置以控制图像分辨率。

2.  计算按年份的平均 "Adj Close"：

    *   `year_data = df_dummy.resample('y').mean()` 代码使用 `resample` 方法按年份聚合数据并计算每年的平均值。
    *   结果存储在 `year_data` 数据框中。

3.  绘制均值和 EWMA 的线条：

    *   `year_data["Adj Close"].plot(linewidth=5)` 代码绘制 "Adj Close" 特征均值的线条。
    *   该线条代表每年的平均 "Adj Close" 值。
    *   线条的线宽为 5。
    *   `year_data_ewm=year_data["Adj Close"].ewm(span=5).mean()` 代码计算 "Adj Close" 特征的指数加权移动平均 (EWMA)，跨度为 5。
    *   EWMA 代表数据的平滑版本，对近期观测值赋予更高的权重。
    *   EWMA 值存储在 `year_data_ewm` 序列中。
    *   `year_data_ewm.plot(linewidth=5)` 代码绘制 "Adj Close" 特征 EWMA 的线条。
    *   该线条代表每年平均 "Adj Close" 值的平滑版本。
    *   线条的线宽为 5。

4.  添加标题、x 轴标签和图例：

    *   `plt.title(' Average Adj Close by year', fontsize=30)` 代码将绘图的标题设置为 "Average Adj Close by year"，字体大小为 30。
    *   `plt.xlabel('Year', fontsize=20)` 代码将 x 轴的标签设置为 "Year"，字体大小为 20。
    *   `plt.legend(["Mean", "EWM"], fontsize=20)` 代码向绘图添加图例，将线条标记为 "Mean" 和 "EWM"，字体大小为 20。

总体而言，该代码生成一个绘图，显示使用均值和 EWMA 的按年份平均 "Adj Close"。线条代表每年平均 "Adj Close" 的均值和平滑值，提供了对整体趋势和数据平滑度的洞察。

```python
#Plots average Adj Close by year with mean and ewm
fig=plt.figure(figsize=(20,10))
plt.rcParams.update({'figure.dpi':120})
year_data = df_dummy.resample('y').mean()
year_data["Adj Close"].plot(linewidth=5)
year_data_ewm=year_data["Adj Close"].ewm(span=5).mean()
year_data_ewm.plot(linewidth=5)
plt.title(' Average Adj Close by year', fontsize=30)
plt.xlabel('Year', fontsize=20)
plt.legend(["Mean", "EWM"], fontsize=20)
```

结果如图 1.20 所示。

![Image](img/image24.png)
**图 1.20** 使用均值和 ewm 的按年份平均收盘价

#### 步骤 4：标准化年度数据并绘制所有年度数据的折线图表示

该代码标准化所选列的年度数据，然后绘制折线图以表示标准化数据。以下是每个步骤的解释：

1.  选择要标准化的列：

    *   `cols = ["Volume", "High", "Low", "Open", "Close", "Adj Close"]` 代码创建一个要标准化的列名列表。

2.  标准化年度数据：

    *   `(year_data[cols] - year_data[cols].min()) / (year_data[cols].max() - year_data[cols].min())` 代码标准化 `year_data` 数据框中的所选列。
    *   `year_data[cols].min()` 计算每列的最小值。
    *   `year_data[cols].max()` 计算每列的最大值。
    *   减去最小值并除以范围（最大值 - 最小值）将数据标准化到 [0, 1] 范围。



## 分析年度数据

处理后的归一化数据存储在 `norm_data` 数据框中。

### 绘制归一化数据的折线图

*   `plt.figure(figsize=(20,10))` 代码创建一个具有特定尺寸的图形。
*   `plt.xlabel('YEAR')` 代码将 x 轴的标签设置为 "YEAR"。
*   `plt.title('Normalized Year-Wise Data', fontsize=25)` 代码将图表的标题设置为 "Normalized Year-Wise Data"，字体大小为 25。
*   `sns.lineplot(data=norm_data, marker='s', linewidth=5)` 代码绘制归一化数据的折线图。
    *   `data=norm_data` 参数指定要绘制的数据。
    *   `marker='s'` 参数将标记样式设置为方形标记。
    *   `linewidth=5` 参数将线条的宽度设置为 5。

### 显示图表

*   `plt.show()` 代码显示图表。

总体而言，该代码对年度数据的选定列进行归一化处理，然后绘制折线图以可视化归一化后的值。归一化过程将数据缩放到 0 和 1 之间，从而更容易比较和分析数据中的相对趋势和模式。

```
#Normalizes year-wise data
cols = ["Volume", "High", "Low", "Open", "Close", "Adj Close"]
norm_data = (year_data[cols] - year_data[cols].min()) / (year_data[cols].max() - year_data[cols].min())

#line graph representation of all the year-wise data
plt.figure(figsize=(20,10))
plt.xlabel('YEAR')
plt.title('Normalized Year-Wise Data', fontsize=25)
sns.lineplot(data=norm_data, marker='s',linewidth=5)
plt.show()
```

结果如图 1.21 所示。
![Image](img/image25.png)
**图 1.21** 所有年度数据的折线图表示

### 步骤 5：定义 `plot_norm_year_wise_data()` 方法

定义 `plot_norm_year_wise_data()` 方法，用于绘制归一化年度数据的箱线图、小提琴图、条形图和热力图。它以归一化年度数据作为输入，并绘制箱线图、小提琴图、条形图和热力图来可视化数据。以下是每个步骤的解释：

#### 1. 创建子图

*   `_, ax = plt.subplots(2, 2, figsize=(50, 30), facecolor='#fbe7dd')` 代码创建一个包含四个子图的图形，这些子图以 2x2 网格排列。
*   `ax` 变量保存对每个子图的引用。

#### 2. 绘制箱线图

*   `sns.boxplot(data=norm_data, ax=ax[0, 0])` 代码绘制归一化年度数据的箱线图。
*   `ax[0, 0]` 参数指定箱线图在网格第一行第一列的位置。

#### 3. 绘制小提琴图

*   `sns.violinplot(data=norm_data, ax=ax[0, 1])` 代码绘制归一化年度数据的小提琴图。
*   `ax[0, 1]` 参数指定小提琴图在网格第一行第二列的位置。

#### 4. 绘制条形图

*   `sns.stripplot(data=norm_data, jitter=True, s=18, alpha=0.3, ax=ax[1, 0])` 代码绘制归一化年度数据的条形图。
    *   `jitter=True` 参数为数据点添加抖动，以提高可见性。
    *   `s=18` 参数将标记的大小设置为 18。
    *   `alpha=0.3` 参数将标记的透明度设置为 0.3。
    *   `ax[1, 0]` 参数指定条形图在网格第二行第一列的位置。

#### 5. 绘制热力图

*   `sns.heatmap(norm_data, annot=True, cmap='Greens', yticklabels=norm_data.index.year, ax=ax[1, 1])` 代码绘制归一化年度数据的热力图。
    *   `annot=True` 参数在热力图的每个单元格中显示数据值。
    *   `cmap='Greens'` 参数设置热力图使用的颜色映射。
    *   `yticklabels=norm_data.index.year` 参数将 y 轴刻度标签设置为 `norm_data` 数据框索引中的年份。
    *   `ax[1, 1]` 参数指定热力图在网格第二行第二列的位置。

#### 6. 调整布局并显示图表

*   `plt.tight_layout()` 代码调整子图之间的间距以防止重叠。
*   `plt.show()` 代码显示图表。

总体而言，`plot_norm_year_wise_data()` 函数使用箱线图、小提琴图、条形图和热力图对归一化年度数据提供了全面的可视化。这些图表从不同角度展示了数据的分布和模式，有助于更好地理解数据的特征。

```
#Plots boxplot, violinplot, stripplot, and heatmap of normalized year-wise data
def  plot_norm_year_wise_data(norm_data):
    _,ax = plt.subplots(2,2,figsize=(50,30),facecolor='#fbe7dd')
    g=sns.boxplot(data=norm_data,ax = ax[0,0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The box plot of normalized year-wise data", \
                fontsize=35)
    g=sns.violinplot(data=norm_data,ax = ax[0,1])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The violin plot of normalized year-wise data", \
                fontsize=35)
    g=sns.stripplot(data=norm_data, jitter=True, s=18, \
                    alpha=0.3, ax = ax[1,0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The strip plot of normalized year-wise data", \
                fontsize=35)
    g=sns.heatmap(norm_data, annot=True, cmap='Greens',\
                  yticklabels=norm_data.index.year, ax = ax[1,1])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The heat map of normalized year-wise data", \
                fontsize=35)
    plt.tight_layout()
    plt.show()

plot_norm_year_wise_data(norm_data)
```

结果如图 1.22 所示。
![Image](img/image26.png)
**图 1.22** 归一化年度数据的箱线图、小提琴图、条形图和热力图

## 分析月度数据

### 步骤 1：重采样数据

按均值和 EWM 对数据进行月度重采样。让我们逐步分解代码：

1.  `monthly_data = df_dummy[cols].resample('m').mean()`
    *   `df_dummy[cols]`：这从数据框 `df_dummy` 中选择特定的列（`cols`）。
    *   `.resample('m')`：这基于月度频率（'m'）对数据进行重采样。它将数据分组为月度间隔。
    *   `.mean()`：这计算每个时间间隔的平均值，得出每个月的平均值。
    *   总体而言，此步骤按月重采样数据并计算每个月的平均值。

2.  `monthly_data_ewm = monthly_data.ewm(span=5).mean()`
    *   `monthly_data`：这是从前一步骤获得的数据框。
    *   `.ewm(span=5)`：这应用指数加权移动平均（EWMA）到数据。`span` 参数决定了 EWMA 计算的衰减因子或窗口大小。较小的 span 为最近的值赋予更大的权重，而较大的 span 则包含更多的历史数据。
    *   `.mean()`：这计算 EWMA 序列中每个窗口的平均值。
    *   总体而言，此步骤将 EWMA 应用于月度数据，平滑数值并提供每个月的指数加权平均值。

因此，该代码首先按月重采样原始数据并计算每个月的平均值。然后，它对重采样后的数据应用指数加权移动平均（EWMA），创建一个平滑的月度数值序列。

```
#Resamples the data month-wise by mean
monthly_data = df_dummy[cols].resample('m').mean()
#Resamples the data month-wise by EWM
monthly_data_ewm=monthly_data.ewm(span=5).mean()
```

### 步骤 2：按月绘制平均最低价

然后，使用均值和 EWM 按月绘制平均 `Low`（最低价）。该代码用于创建一个图表，显示按月的平均最低值，比较均值和指数加权移动平均（EWM）值。让我们逐步分析代码：

1.  `fig = plt.figure(figsize=(30, 15))`：这创建一个新的图形对象，指定宽度为 30 英寸，高度为 15 英寸。这将是绘图的画布。



2.  `plt.rcParams.update({'figure.dpi':120})`：此命令更新图表的 DPI（每英寸点数）设置。提高 DPI 可以改善生成图表的分辨率和清晰度。

3.  `monthly_data["Low"].plot(linewidth=5)`：此行代码绘制`monthly_data`数据框中的“Low”列。`linewidth`参数设置图中线条的粗细。此线条代表基于均值计算的按月平均最低值。

4.  `month_data_ewm = monthly_data_ewm["Low"].plot(linewidth=5)`：此行代码绘制`monthly_data_ewm`数据框中的“Low”列，该数据框包含指数加权移动平均值。`linewidth`参数设置图中线条的粗细。

5.  `plt.title('Average Low by month', fontsize=30)`：此命令将图表标题设置为“按月平均最低值”，字体大小为 30。

6.  `plt.xlabel('Year', fontsize=25)`：此命令将 x 轴标签设置为“年份”，字体大小为 25。

7.  `plt.legend(["Mean", "EWM"], fontsize=25)`：此命令为图表创建图例，将标签“均值”和“EWM”与相应的线条关联起来。`fontsize`参数设置图例的字体大小。

总体而言，此代码生成一个图表，显示按月平均最低值，并将均值与指数加权移动平均值进行比较。

```
#Plots average Low by month with mean and EWM
fig=plt.figure(figsize=(30,15))
plt.rcParams.update({'figure.dpi':120})
monthly_data["Low"].plot(linewidth=5)
month_data_ewm=monthly_data_ewm["Low"].plot(linewidth=5)
plt.title('Average Low by month', fontsize=30)
plt.xlabel('Year', fontsize=25)
plt.legend(["Mean", "EWM"], fontsize=25)
```

结果如图 1.23 所示。
![Image](img/image27.png)
**图 1.23** 按月平均`Low`值，包含均值和 EWM

| 步骤 3 | 类似地，绘制按月平均`Adj Close`值，包含均值和 EWM。

```
#Plots average Adj Close by month with mean and EWM
fig=plt.figure(figsize=(30,15))
plt.rcParams.update({'figure.dpi':120})
monthly_data["Adj Close"].plot(linewidth=5)
month_data_ewm=monthly_data_ewm["Adj Close"].plot(linewidth=5)
plt.title('Average Adj Close by month', fontsize=30)
plt.xlabel('Year', fontsize=25)
plt.legend(["Mean", "EWM"], fontsize=25)
```

结果如图 1.24 所示。
![Image](img/image28.png)
**图 1.24** 按月平均`Adj Close`值，包含均值和 EWM

| 步骤 3 | 定义`color_month()`、`line_plot_month()`、`sns_plot_month()`函数，用于绘制全年每月某特征的折线图。这三个函数可用于使用 seaborn 库为一年中的不同月份创建折线图。让我们逐一了解每个函数：

1.  `color_month(month)`：此函数接受一个月份作为输入，并返回一个包含月份名称和对应颜色的元组。它使用一系列 if-elif 语句将每个月映射到特定颜色。例如，如果输入月份是 1，则返回元组('January', 'blue')。

2.  `line_plot_month(month, data)`：此函数使用 seaborn 库为特定月份创建折线图。它接受两个参数：`month`指定要绘制的月份，`data`是要绘制的数据。在函数内部，它调用`color_month(month)`获取折线图的标签和颜色。然后，它使用`data[data.index.month == month]`筛选特定月份的数据。最后，它使用 seaborn 的`sns.lineplot()`创建折线图，指定标签、颜色、标记样式和线宽。

3.  `sns_plot_month(title, feat)`：此函数使用 seaborn 库为一年中的每个月创建包含折线图的图表。它接受两个参数：`title`指定图表标题，`feat`指定要在 y 轴上绘制的特征。在函数内部，它设置图表大小、标题和轴标签。然后，它遍历 1 到 12 的范围（代表月份），并为每个月调用`line_plot_month()`，传递来自`monthly_data`的相应特征数据。最后，它使用`plt.show()`显示图表。

通过使用适当的参数调用`sns_plot_month()`，你可以为一年中的每个月创建不同特征的折线图，例如平均最低值、平均最高值等。

```
def  color_month(month):
    if month == 1:
        return  'January','blue'
    elif month == 2:
        return  'February','green'
    elif month == 3:
        return  'March','orange'
    elif month == 4:
        return  'April','yellow'
    elif month == 5:
        return  'May','red'
    elif month == 6:
        return  'June','violet'
    elif month == 7:
        return  'July','purple'
    elif month == 8:
        return  'August','black'
    elif month == 9:
        return  'September','brown'
    elif month == 10:
        return  'October','darkblue'
    elif month == 11:
        return  'November','grey'
    else:
        return  'December','pink'

def  line_plot_month(month, data):
    label, color = color_month(month)
    mdata = data[data.index.month == month]
    sns.lineplot(data=mdata,
                 label=label,
                 color=color,
                 marker='o',
                 linewidth=5)

def  sns_plot_month(title, feat):
    plt.figure(figsize=(25,10))
    plt.title(title, fontsize=40)
    plt.xlabel('YEAR', fontsize=30)
    plt.ylabel(feat, fontsize=30)
    for i in  range(1,13):
        line_plot_month(i,monthly_data[feat])
    plt.show()
```

| 步骤 4 | 绘制全年每月`Adj Close`特征的折线图。它绘制了“Adj Close”特征在一年中每个月的折线图。以下是涉及步骤的分解：

1.  `plt.figure(figsize=(25,10))`：此命令设置图表的图形，并指定图形大小为宽度 25 英寸，高度 10 英寸。

2.  `title = "The line plot of Adj Close"`：此命令将图表标题赋值给变量`title`。

3.  `sns_plot_month(title, "Adj Close")`：此命令调用`sns_plot_month()`函数，传递`title`变量作为图表标题，字符串“Adj Close”作为要绘制的特征。

4.  在`sns_plot_month()`函数内部，发生以下步骤：

    *   `plt.title(title, fontsize=40)`：此命令使用作为参数传递的`title`变量设置图表标题。`fontsize`参数将字体大小设置为 40。

    *   `plt.xlabel('YEAR', fontsize=30)`：此命令将 x 轴标签设置为“YEAR”，并指定字体大小为 30。

    *   `plt.ylabel(feat, fontsize=30)`：此命令将 y 轴标签设置为作为`feat`变量传递的特征，并将字体大小设置为 30。

    *   for 循环遍历 1 到 12 的范围（代表月份）。

    *   在每次迭代中，使用当前月份（来自 for 循环）和特征“Adj Close”调用`line_plot_month()`函数。这会为指定的月份和特征绘制折线图。

    *   最后，调用`plt.show()`显示包含所有代表每个月数据的线条的图表。

总之，该代码生成一个折线图，显示“Adj Close”特征的月度数据，展示了一年中数值的变化。图表将有标题、x 轴标签和 y 轴标签，每个月将由一条单独的线条表示。

```
#Plots line graph of month-wise Adj Close feature each month all year
plt.figure(figsize=(25,10))
title= "The line plot of Adj Close"
sns_plot_month(title, "Adj Close")
```

结果如图 1.25 所示。
![Image](img/image29.png)
**图 1.25** 全年每月`Adj Close`特征的折线图

| 步骤 5 | 类似地，绘制全年每月`Volume`特征的折线图。

```
#Plots line graph of month-wise Volume feature each month all year
plt.figure(figsize=(25,10))
title= "The line plot of Volume"
sns_plot_month(title, "Volume")
```

结果如图 1.26 所示。
![Image](img/image30.png)
**图 1.26** 全年每月`Volume`特征的折线图



#### 第 6 步：对月度数据进行归一化处理，并绘制所有月度数据的折线图。

```python
#对月度数据进行归一化处理
norm_data_monthly = (monthly_data - monthly_data.min()) / (monthly_data.max() - monthly_data.min())
print(norm_data_monthly.head().to_string())

#绘制所有月度数据的折线图
plt.figure(figsize=(30,15))
plt.xlabel('YEAR', fontsize=25)
plt.title('LINE PLOT OF NORMALIZED MONTH-WISE DATA', fontsize=35)
sns.lineplot(data=norm_data_monthly, marker='s',linewidth=5)
plt.show()
```

该代码对月度数据进行归一化处理，然后绘制归一化数据的折线图。让我们分解一下步骤：

1.  `norm_data_monthly = (monthly_data - monthly_data.min()) / (monthly_data.max() - monthly_data.min())`：这一行通过减去最小值并除以范围（最大值减去最小值）来计算 `monthly_data` 的归一化值。生成的归一化数据存储在 `norm_data_monthly` 变量中。

2.  `print(norm_data_monthly.head().to_string())`：这使用 `head()` 函数和 `to_string()` 方法打印归一化数据的前几行，以字符串形式显示输出。

3.  `plt.figure(figsize=(30,15))`：这为绘图设置图形，并指定图形的大小为宽 30 英寸，高 15 英寸。

4.  `plt.xlabel('YEAR', fontsize=25)`：这将 x 轴标签设置为“YEAR”，并指定字体大小为 25。

5.  `plt.title('LINE PLOT OF NORMALIZED MONTH-WISE DATA', fontsize=35)`：这将绘图标题设置为“LINE PLOT OF NORMALIZED MONTH-WISE DATA”，并指定字体大小为 35。

6.  `sns.lineplot(data=norm_data_monthly, marker='s', linewidth=5)`：这使用 Seaborn 库的 `lineplot` 函数绘制折线图。`data` 参数设置为 `norm_data_monthly`，其中包含归一化数据。`marker` 参数设置为 's' 以表示方形标记，`linewidth` 参数设置为 5 以指定线条宽度。

7.  `plt.show()`：这显示包含归一化月度数据折线图的绘图。

总之，该代码通过使用数据的最小值和最大值计算归一化值，对月度数据进行归一化处理。然后，它打印归一化数据的前几行，并绘制归一化数据的折线图，显示数值随年份的变化。该图包含 x 轴标签、标题和代表归一化数据的线条。结果如图 1.27 所示。

![Image](img/image31.png)
**图 1.27** 显示所有月度数据的折线图

#### 第 7 步：定义 `plot_norm_month_wise_data()` 函数，以绘制归一化月度数据的箱线图、小提琴图、散点图和折线图：

```python
#绘制归一化月度数据的箱线图、小提琴图、散点图和折线图
def  plot_norm_month_wise_data(norm_data, month, title):
    label = color_month(month)[0]
    data = norm_data[norm_data.index.month == month]
    _,ax = plt.subplots(2,2,figsize=(40,20),facecolor='#fbe7dd')
    g=sns.boxplot(data=data,ax = ax[0,0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The box plot of normalized month-wise data in " \
                + label, fontsize=35)
    g=sns.violinplot(data=data,ax = ax[0,1])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The violin plot of normalized month-wise data in " + label, fontsize=35)
    g=sns.stripplot(data=data, jitter=True, s=18, alpha=0.3, \
                    ax = ax[1,0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The strip plot of normalized month-wise data in " + label, fontsize=35)
    g=sns.lineplot(data=data, marker='s', \
                   ax = ax[1,1],linewidth=5)
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The line plot of normalized month-wise data in " + label, fontsize=35)
    g.set_xlabel("YEAR")
    plt.suptitle(title + " in " + label, fontsize=45)
    plt.subplots_adjust(top=0.9)
    plt.show()
```

该代码为归一化月度数据绘制多种类型的图表。以下是涉及步骤的分解：

1.  `def plot_norm_month_wise_data(norm_data, month, title)`：此函数接受三个参数：`norm_data`（归一化月度数据）、`month`（要绘制的特定月份）和 `title`（图表的标题）。

2.  `label = color_month(month)[0]`：这一行使用 `color_month()` 函数为特定月份分配标签。它从 `color_month()` 返回的元组中提取第一个元素，该元素代表月份的名称。

3.  `data = norm_data[norm_data.index.month == month]`：这一行根据指定的月份过滤 `norm_data`，仅提取该月份的数据。

4.  `_, ax = plt.subplots(2, 2, figsize=(40, 20), facecolor='#fbe7dd')`：这一行创建一个包含四个子图的图形，排列成 2x2 网格。`figsize` 参数设置图形的大小，`facecolor` 参数设置图形的背景颜色。

5.  `g = sns.boxplot(data=data, ax=ax[0, 0])`：这一行使用 Seaborn 库的 `boxplot` 函数创建箱线图。`data` 参数设置为特定月份的过滤数据，`ax` 参数指定箱线图将绘制在哪个子图上。返回的对象 `g` 代表箱线图。

6.  `g.xaxis.get_label().set_fontsize(30)`：这一行设置箱线图 x 轴标签的字体大小。

7.  `g.set_title("The box plot of normalized month-wise data in " + label, fontsize=35)`：这一行设置箱线图的标题，包括从 `label` 获取的月份名称。

8.  类似于步骤 5-7，该函数创建并自定义以下图表：小提琴图（`sns.violinplot`）、散点图（`sns.stripplot`）和折线图（`sns.lineplot`）。

9.  `plt.suptitle(title + " in " + label, fontsize=45)`：这一行设置整个图表的总标题，组合 `title` 和 `label` 变量。

10. `plt.subplots_adjust(top=0.9)`：这一行调整子图之间的间距以避免重叠。

11. `plt.show()`：这显示包含所有子图的绘图，展示特定月份归一化月度数据的箱线图、小提琴图、散点图和折线图。

总之，`plot_norm_month_wise_data()` 函数接受归一化月度数据、特定月份和标题作为输入。它为指定月份的归一化数据绘制四种不同类型的图表（箱线图、小提琴图、散点图和折线图）。每个图表显示在单独的子图中，每个子图的标题包含月份的名称。整个图表有一个组合输入标题和月份名称的总标题。

#### 第 8 步：绘制三月份归一化月度数据的箱线图、小提琴图、散点图和折线图：

```python
#绘制三月份归一化月度数据的箱线图、小提琴图、散点图和折线图
title="The boxplot, violinplot, stripplot, and line plot of all normalized month-wise data in March"
plot_norm_month_wise_data(norm_data_monthly,3, title)
```

结果如图 1.28 所示。

![Image](img/image32.png)
**图 1.28** 三月份归一化月度数据的箱线图、小提琴图、散点图和折线图

#### 第 9 步：绘制一月份归一化月度收盘价、最高价和成交量的箱线图、小提琴图、散点图和折线图：

```python
#绘制一月份归一化月度收盘价、最高价和成交量的箱线图、小提琴图、散点图和折线图
title="The boxplot, violinplot, stripplot, and line plot of normalized month-wise close high and volume in January"
plot_norm_month_wise_data(norm_data_monthly[["Close","High", "Volume"]], 1, title)
```

结果如图 1.29 所示。

![Image](img/image33.png)
**图 1.29** 一月份归一化月度收盘价、最高价和成交量的箱线图、小提琴图、散点图和折线图

### 计算技术指标



#### 步骤 1：定义 `compute_daily_returns()` 函数以计算每日收益率值

```python
def compute_daily_returns(df):
    """Compute and return the daily return values."""
    # TODO: Your code here
    # Note: Returned DataFrame must have the same number of rows
    daily_return = (df / df.shift(1)) - 1
    daily_return[0] = 0
    return daily_return

df["daily_returns"] = compute_daily_returns(df["Adj Close"])
```

它计算名为 `df` 的 DataFrame 中 "Adj Close" 列的每日收益率。让我们分解一下涉及的步骤：

1.  `def compute_daily_returns(df)`：这定义了一个名为 `compute_daily_returns()` 的函数，该函数接受一个 DataFrame (`df`) 作为输入参数。

2.  `daily_return = (df / df.shift(1)) - 1`：这一行通过将 DataFrame (`df`) 中的每个值除以其前一个值（偏移 1）并减去 1 来计算每日收益率。此计算对 DataFrame 中的所有值逐元素执行。

3.  `daily_return[0] = 0`：这一行将 `daily_return` DataFrame 中第一个元素的值设置为 `0`。这样做是为了处理第一个元素没有前一个值来计算收益率的情况。

4.  `return daily_return`：这一行返回计算出的每日收益率 DataFrame。

5.  `df["daily_returns"] = compute_daily_returns(df["Adj Close"])`：这一行将 `compute_daily_returns()` 函数应用于 `df` DataFrame 的 "Adj Close" 列，并将结果每日收益率分配给同一 DataFrame 中名为 "daily_returns" 的新列。

总之，`compute_daily_returns()` 函数通过将每个值除以其前一个值并减去 1 来计算给定 DataFrame 的每日收益率。然后，它将计算出的每日收益率分配给原始 DataFrame (`df`) 中名为 "daily_returns" 的新列。

#### 步骤 2：绘制 "Adj Close" 与 `daily_returns` 与 `Year` 的散点分布图

```python
# Plots the scatter distribution of close versus daily_returns versus Year
fig, ax1 = plt.subplots(figsize=(15,10))
sns.scatterplot(data=df, x="Adj Close", y="daily_returns", hue="Year", palette="deep", ax=ax1)
```

![Image](img/image34.png)
**图 1.30** `Adj Close` 与 `daily_returns` 与 `Year` 的散点分布图

该代码绘制了 "Adj Close" 值与 "daily_returns" 值的散点分布图，每个数据点根据相应的年份着色。以下是涉及步骤的分解：

1.  `fig, ax1 = plt.subplots(figsize=(15,10))`：这一行创建一个新的图形和坐标轴对象。`figsize` 参数设置图形的大小，生成的图形和坐标轴对象分别分配给变量 `fig` 和 `ax1`。

2.  `sns.scatterplot(data=df, x="Adj Close", y="daily_returns", hue="Year", palette="deep", ax=ax1)`：这一行使用 Seaborn 库的 `scatterplot` 函数创建散点图。`data` 参数设置为 DataFrame (`df`)，`x` 参数设置为 "Adj Close"（代表 x 轴值），`y` 参数设置为 "daily_returns"（代表 y 轴值），`hue` 参数设置为 "Year"（代表每个数据点基于年份的颜色）。`palette` 参数设置为 "deep" 以使用深色调色板，`ax` 参数指定散点图将绘制的坐标轴对象 (`ax1`)。

生成的图将显示点的散点分布，其中 x 轴代表 "Adj Close" 值，y 轴代表 "daily_returns" 值，每个数据点根据相应的年份着色。`figsize` 参数决定了图的大小。结果如图 1.30 所示。

#### 步骤 2：以类似方式，绘制 `Volume` 与 `daily_returns` 与 `Year` 的散点分布图

```python
# Plots the scatter distribution of Volume versus daily_returns versus Year
fig, ax1 = plt.subplots(figsize=(15,10))
sns.scatterplot(data=df, x="Volume", y="daily_returns", hue="Year", palette="deep", ax=ax1)
```

结果如图 1.31 所示。

![Image](img/image35.png)
**图 1.31** `Volume` 与 `daily_returns` 与 `Year` 的散点分布图

#### 步骤 3：计算移动平均收敛-发散指标 (MACD)

它是技术分析中最强大和最知名的指标之一。该指标由两个指数移动平均线组成，有助于衡量证券的动量。MACD 简单来说就是这两个移动平均线之间的差值，绘制在中心线周围，其中中心线是两个移动平均线相等的点。

移动平均收敛-发散指标 (MACD) 是金融市场（尤其是股票交易）中流行的技术分析指标。它用于识别潜在的买卖信号，并衡量资产价格的整体趋势和动量。

MACD 指标由三个组成部分构成：MACD 线、信号线和柱状图。

1.  **MACD 线**：MACD 线通过取两个指数移动平均线 (EMA) 的差值来计算，通常使用不同的时间周期。最常用的时间周期是 26 和 12。MACD 线代表这两个移动平均线之间的关系，并有助于识别潜在的基本趋势变化。

2.  **信号线**：信号线是 MACD 线本身的移动平均线（通常是 EMA）。它通常使用 9 的时间周期计算。信号线用于生成交易信号，指示潜在的入场和出场点。

3.  **柱状图**：柱状图源自 MACD 线和信号线。它代表两条线之间的差值，并提供关于当前趋势强度的视觉提示。正的柱状图值表示看涨动量，而负值表示看跌动量。

MACD 指标的目的是为交易者提供关于资产价格走势趋势方向、动量和潜在反转的见解。通过分析 MACD 线、信号线和柱状图，交易者可以生成诸如看涨或看跌交叉、背离模式以及超买或超卖条件等信号。这些信号可以帮助交易者做出关于买卖资产的明智决策。

```python
def calculate_MACD(df, nslow=26, nfast=12):
    emaslow = df.ewm(span=nslow, min_periods=nslow, adjust=True, ignore_na=False).mean()
    emafast = df.ewm(span=nfast, min_periods=nfast, adjust=True, ignore_na=False).mean()
    dif = emafast - emaslow
    MACD = dif.ewm(span=9, min_periods=9, adjust=True, ignore_na=False).mean()
    return dif, MACD
```

让我们分解一下涉及的步骤：

1.  `def calculate_MACD(df, nslow=26, nfast=12)`：这定义了一个名为 `calculate_MACD()` 的函数，该函数接受一个 DataFrame (`df`) 和两个可选参数 `nslow` 和 `nfast`（默认值分别为 26 和 12）作为输入。

2.  `emaslow = df.ewm(span=nslow, min_periods=nslow, adjust=True, ignore_na=False).mean()`：这一行计算 DataFrame `df` 的指数移动平均线 (EMA)，其跨度为 `nslow`。`ewm` 函数用于计算 EMA，`mean()` 计算 EMA 值的平均值。

3.  `emafast = df.ewm(span=nfast, min_periods=nfast, adjust=True, ignore_na=False).mean()`：这一行计算 DataFrame `df` 的指数移动平均线 (EMA)，其跨度为 `nfast`。`ewm` 函数用于计算 EMA，`mean()` 计算 EMA 值的平均值。

4.  `dif = emafast - emaslow`：这一行计算 `emafast` 和 `emaslow` 值之间的差值，这代表 MACD 线。



##### 5. `MACD = dif.ewm(span=9, min_periods=9, adjust=True, ignore_na=False).mean()`
此行代码计算前一步骤中计算出的 `dif` 值的指数移动平均线（EMA），跨度为 9。`ewm()` 函数用于计算 EMA，而 `mean()` 则计算 EMA 值的平均值。这代表了 MACD 的信号线。

##### 6. `return dif, MACD`
此行代码返回两个值：`dif`，代表 MACD 线；以及 `MACD`，代表信号线。

总而言之，`calculate_MACD()` 函数接收一个 DataFrame `df`，并根据输入参数 `nslow` 和 `nfast` 计算 MACD 和信号线的值。它返回两个 DataFrame：`dif`，代表 MACD 线；以及 `MACD`，代表信号线。

#### 步骤 4：计算相对强弱指数（RSI）
它是一种广泛使用的技术分析指标，用于衡量金融工具价格变动的速度和变化。RSI 的主要目的是识别市场中的超买和超卖状况，指示潜在的趋势反转或价格修正性波动。RSI 以振荡器的形式显示，范围在 0 到 100 之间。通常，高于 70 的值被认为是超买的，表明价格可能即将向下修正或反转。相反，低于 30 的值被认为是超卖的，表明价格可能即将向上修正或反转。

以下是 RSI 的一些关键目的和应用：

1.  **超买和超卖状况**：RSI 帮助交易者和分析师识别资产何时可能处于超买或超卖状态。这些信息可用于做出进入或退出交易的决策，因为超买状况可能预示着卖出或获利了结的好时机，而超卖状况可能预示着买入的好时机。
2.  **趋势反转**：RSI 可以提供潜在趋势反转的早期迹象。价格与 RSI 之间的背离可能预示着趋势减弱或即将到来的反转。当价格创出更低的低点而 RSI 创出更高的低点时，出现看涨背离，表明可能出现向上反转。当价格创出更高的高点而 RSI 创出更低的高点时，出现看跌背离，表明可能出现向下反转。
3.  **确认价格走势**：RSI 可用于确认价格走势和趋势。例如，如果资产处于上升趋势中，而 RSI 保持在超买区域，这可能表明上升趋势强劲且可能持续。同样，如果资产处于下降趋势中，而 RSI 保持在超卖区域，这可能表明下降趋势强劲且可能持续。
4.  **交易信号**：RSI 可以根据超买和超卖状况生成交易信号。当 RSI 向上穿越超买阈值（例如 70）时，可能是卖出或获利了结的信号。相反，当 RSI 向下穿越超卖阈值（例如 30）时，可能是买入或建立多头头寸的信号。

需要注意的是，RSI 在与其他技术指标和分析技术结合使用时最为有效。交易者通常将 RSI 与趋势线、移动平均线和其他振荡器结合使用，以更全面地了解市场状况并做出明智的交易决策。

```python
def calculate_RSI(df, periods=14):
    # wilder's RSI
    delta = df.diff()
    up, down = delta.copy(), delta.copy()
    up[up < 0] = 0
    down[down > 0] = 0
    rUp = up.ewm(com=periods, adjust=False).mean()
    rDown = down.ewm(com=periods, adjust=False).mean().abs()
    rsi = 100 - 100 / (1 + rUp / rDown)
    return rsi
```

让我们分解一下涉及的步骤：

1.  `delta = df.diff()`：此行代码计算 DataFrame `df` 中连续值之间的差值，并将其赋值给一个名为 `delta` 的新 DataFrame。这代表了每个周期之间的价格变化。
2.  `up, down = delta.copy(), delta.copy()`：此行代码创建 `delta` DataFrame 的两个副本，一个赋值给 `up`，另一个赋值给 `down`。这些将用于分离正向和负向的价格变化。
3.  `up[up < 0] = 0` 和 `down[down > 0] = 0`：这些行将 `up` DataFrame 中的任何负值设置为 0，并将 `down` DataFrame 中的任何正值设置为 0。这确保了在计算 RSI 时只考虑正向的价格变化。
4.  `rUp = up.ewm(com=periods, adjust=False).mean()`：此行代码计算正向价格变化（`up`）的指数移动平均线（EMA），平滑因子为 `periods`。`ewm()` 函数用于计算 EMA，而 `mean()` 计算 EMA 值的平均值。
5.  `rDown = down.ewm(com=periods, adjust=False).mean().abs()`：此行代码计算负向价格变化（`down`）绝对值的指数移动平均线（EMA），平滑因子为 `periods`。`ewm()` 函数用于计算 EMA，`mean()` 计算 EMA 值的平均值，而 `abs()` 取绝对值。
6.  `rsi = 100 - 100 / (1 + rUp / rDown)`：此行代码使用公式计算 RSI 值：RSI = 100 - (100 / (1 + RS))，其中 RS（相对强度）计算为平均收益（`rUp`）与平均损失（`rDown`）的比率。
7.  `return rsi`：此行代码将计算出的 RSI 值作为 DataFrame 返回。

总而言之，`calculate_RSI()` 函数接收一个 DataFrame `df`，并根据输入参数 `periods` 计算 RSI 值。它返回一个包含给定数据 RSI 值的 DataFrame。RSI 是一种流行的指标，用于识别市场中的超买和超卖状况，帮助交易者确定价格趋势中的潜在反转点。

#### 步骤 5：计算简单移动平均线（SMA）
它简单地将一段时间内所有过去的收盘价相加，然后将结果除以计算中使用的总价格数。例如，10 日简单移动平均线取最近十个收盘价并除以十。

简单移动平均线（SMA）的目的是帮助识别趋势并平滑金融数据中的短期价格波动。以下是 SMA 的主要目的和应用：

1.  **趋势识别**：SMA 通常用于确定趋势的方向。通过计算特定周期数的平均收盘价，SMA 提供了一条平滑的线，有助于识别价格是处于上升趋势、下降趋势还是横盘整理。交易者和分析师经常使用不同时间框架（例如 20 日、50 日或 200 日）的多个 SMA 来捕捉短期、中期和长期趋势。
2.  **支撑和阻力位**：SMA 可以作为价格的支撑或阻力位。在上升趋势中，SMA 可以提供支撑，当价格下跌接近或触及 SMA 时，表明存在潜在的买入机会。相反，在下降趋势中，SMA 可以充当阻力，当价格接近或从 SMA 反弹时，表明存在潜在的卖出机会。
3.  **入场和出场点**：交易者经常使用 SMA 来生成交易信号。例如，一个常见的策略是当价格向上穿越 SMA 时买入，表明潜在的上升趋势；当价格向下穿越 SMA 时卖出，表明潜在的下降趋势。这些交叉点可以作为交易的入场和出场点。
4.  **确认价格走势**：SMA 可用于确认其他技术指标或价格形态。当价格处于上升趋势且 SMA 向上倾斜时，它确认了看涨情绪。同样，当价格处于下降趋势且 SMA 向下倾斜时，它确认了看跌情绪。



5. **波动性分析**：SMA 可以帮助识别高波动或低波动的时期。当 SMA 线平滑稳定时，表明波动性较低，价格走势更为平稳。相反，当 SMA 线波动显著时，则表明波动性较高，价格走势更为剧烈。

需要注意的是，SMA 是一个滞后指标，这意味着它反映的是过去的价格数据。因此，它可能无法总是捕捉到快速的价格变化或提供及时的信号。交易者通常将 SMA 与其他技术指标（如相对强弱指数（RSI）或移动平均收敛发散指标（MACD））结合使用，以获得更全面的市场分析，并做出明智的交易决策。

```python
def calculate_SMA(df, peroids=15):
    SMA = df.rolling(window=peroids, min_periods=peroids, center=False).mean()
    return SMA
```

该函数计算给定 DataFrame `df` 的简单移动平均线（SMA）。让我们分解一下涉及的步骤：

1.  `SMA = df.rolling(window=peroids, min_periods=peroids, center=False).mean()`：此行通过使用 DataFrame `df` 上的滚动函数来计算简单移动平均线（SMA）。`window` 参数指定每次平均计算中包含的周期数（或观测值）。`min_periods` 参数指定获得有效平均值所需的最小周期数。`center` 参数设置为 `False`，表示窗口是右对齐的（滞后窗口）。`mean()` 函数计算每个滚动窗口上的平均值。

2.  `return SMA`：此行将计算出的 `SMA` 值作为 DataFrame 返回。

总而言之，`calculate_SMA()` 函数接受一个 DataFrame `df`，并根据输入参数 `periods` 计算简单移动平均线（SMA）值。SMA 是一种广泛使用的技术指标，它提供了特定周期数内收盘价的平均值。它有助于平滑价格波动，并识别潜在的趋势以及支撑/阻力位。

#### 步骤 6：计算下轨和上轨。然后，计算标准差。

布林带（BB）和标准差在金融分析中常用于不同的目的。让我们探讨一下各自的目的：

##### 1. 布林带（BB）

布林带是由约翰·布林格开发的一种技术分析工具。布林带的目的是提供价格波动性和潜在价格反转点的可视化表示。它们由绘制在价格图表上的三条线组成：

*   **中轨（SMA）**：中轨通常是价格的简单移动平均线（SMA）。它代表特定时期内的平均价格，并作为基准或参考点。

*   **上轨**：上轨是通过将标准差的某个倍数（通常为 2）加到中轨上计算得出的。它代表预期价格波动的上限，并被视为潜在的阻力位。

*   **下轨**：下轨是通过从中轨减去标准差的某个倍数（通常为 2）计算得出的。它代表预期价格波动的下限，并被视为潜在的支撑位。

布林带的目的是识别高波动或低波动的时期以及潜在的价格反转点。当价格接近或突破上轨时，表明市场可能超买，并可能面临向下修正。相反，当价格接近或跌破下轨时，表明市场可能超卖，并可能面临向上修正。交易者和分析师使用布林带来生成交易信号、确定止损水平并评估潜在的价格目标。

##### 2. 标准差

标准差是一种统计度量，用于量化一组数据点的离散程度或波动性。在金融分析中，标准差通常用于评估投资或市场的风险或波动性。以下是其使用方式：

*   **波动性度量**：标准差提供了价格变动可变性的度量。较高的标准差值表示较大的价格波动和较高的波动性，而较低的标准差值表示较低的波动性。它帮助投资者和交易者衡量与投资或市场相关的潜在风险。

*   **风险评估**：标准差通常用作风险指标。在投资组合中，标准差用于衡量单个资产或整个投资组合的风险或波动性。较低的标准差意味着较低的风险，而较高的标准差则意味着较高的风险。

*   **绩效评估**：标准差也用于评估投资或交易策略的绩效。它有助于评估给定时期内回报的一致性和稳定性。较低的标准差表示更稳定的回报，而较高的标准差则表示更不稳定的回报。

通过考虑标准差，投资者和分析师可以更好地理解和管理风险，做出明智的投资决策，并评估投资或策略的绩效。总而言之，布林带有助于识别波动性和潜在的价格反转点，而标准差则提供了波动性的统计度量，并有助于在金融分析中评估风险和绩效。这两种工具都被交易者、投资者和分析师广泛用于在金融市场中做出明智的决策。

```python
def calculate_BB(df, peroids=15):
    STD = df.rolling(window=peroids, min_periods=peroids, center=False).std()
    SMA = calculate_SMA(df)
    upper_band = SMA + (2 * STD)
    lower_band = SMA - (2 * STD)
    return upper_band, lower_band

def calculate_stdev(df, periods=5):
    STDEV = df.rolling(periods).std()
    return STDEV
```

让我们分解每个函数及其目的：

1.  `calculate_BB(df, periods=15)`：此函数计算给定 DataFrame `df` 的布林带（BB）。布林带是一种流行的技术分析工具，用于识别波动性和潜在的价格反转点。以下是该函数的工作原理：

    *   `STD = df.rolling(window=periods, min_periods=periods, center=False).std()`：此行使用滚动窗口函数计算 DataFrame `df` 的标准差（STD）。`window` 参数指定每次计算中包含的周期数，`min_periods` 参数设置获得有效标准差所需的最小周期数。

    *   `SMA = calculate_SMA(df)`：此行调用 `calculate_SMA` 函数来计算 DataFrame `df` 的简单移动平均线（SMA）。SMA 通常用作布林带的中轨。

    *   `upper_band = SMA + (2 * STD)`：此行通过将两倍的标准差加到 SMA 上来计算布林带的上轨。

    *   `lower_band = SMA - (2 * STD)`：此行通过从 SMA 中减去两倍的标准差来计算布林带的下轨。

    *   然后，该函数将上轨和下轨作为单独的 DataFrame 返回。

    布林带通常用于识别市场中的超买和超卖状况。当价格触及或突破上轨时，可能表明市场超买并可能出现价格反转。相反，当价格触及或跌破下轨时，可能表明市场超卖并可能出现价格反转。

2.  `calculate_stdev(df, periods=5)`：此函数使用指定的周期数计算给定 DataFrame `df` 的标准差（STDEV）。标准差是数据点离散程度或波动性的度量。以下是该函数的工作原理：



#### 计算滚动标准差

`STDEV = df.rolling(periods).std()`: 此行使用 `rolling` 函数和指定的周期数，计算 DataFrame `df` 的滚动标准差。

该函数随后将计算出的标准差作为 DataFrame 返回。

标准差通常用作波动性的度量。较高的标准差值表示较大的价格波动和较高的波动性，而较低的标准差值表示较低的波动性。交易员和分析师经常将标准差与其他指标结合使用，以评估市场波动性并相应地调整他们的交易策略。总的来说，这些函数提供了与技术分析指标相关的计算。布林带有助于根据波动性识别潜在的价格反转点，而标准差则衡量数据点的离散度或波动性。

#### 步骤 7：绘制 MACD、SMA、RSI、上下轨以及 **Adj Close** 列的标准差

```python
#Plots MACD, SMA, RSI, upper and lower bands, and standard deviation of Adj Close column
fig, axes = plt.subplots(nrows=1, ncols=4, figsize=(16, 4))
stock_close=df["Adj Close"]
#Calculates Simple Moving Average for Adj Close
SMA_CLOSE = calculate_SMA(stock_close)
stock_close[:365].plot(title='GLD Moving Average',label='GLD', ax=axes[0])
SMA_CLOSE[:365].plot(label="SMA",ax=axes[0])
#Calculates Bollinger Bands for Adj Close
upper_band, lower_band = calculate_BB(stock_close)
upper_band[:365].plot(label='upper band', ax=axes[0])
lower_band[:365].plot(label='lower band', ax=axes[0])
#Calculates MACD for Adj Close
DIF, MACD = calculate_MACD(stock_close)
DIF[:365].plot(title='DIF and MACD',label='DIF', ax=axes[1])
MACD[:365].plot(label='MACD', ax=axes[1])
#Calculates RSI for Adj Close
RSI = calculate_RSI(stock_close)
RSI[:365].plot(title='RSI',label='RSI', ax=axes[2])
#Calculates Standard deviation for Adj Close
STDEV= calculate_stdev(stock_close)
STDEV[:365].plot(title='STDEV',label='STDEV', ax=axes[3])
axes[0].set_ylabel('Price')
axes[1].set_ylabel('Price')
axes[2].set_ylabel('Price')
axes[3].set_ylabel('Price')
axes[0].legend(loc='lower left')
axes[1].legend(loc='lower left')
axes[2].legend(loc='lower left')
axes[3].legend(loc='lower left')
```

以下是代码的逐步解释：

1.  **定义图形和坐标轴：**
    *   代码首先使用 `plt.subplots()` 创建一个图形和四个子图，其中 `nrows=1` 和 `ncols=4`，将子图排列为一行四列。
    *   `figsize` 参数设置了图形的大小。

2.  **检索 "Adj Close" 数据：**
    代码将股票数据的 "Adj Close" 列赋值给变量 `stock_close`。

3.  **计算简单移动平均线 (SMA) 并与布林带一起绘制：**
    *   代码调用 `calculate_SMA()` 函数来计算 `stock_close` 数据的 SMA。
    *   它使用第一个子图 (`axes[0]`) 上的 `plot()` 函数绘制前 365 天的 `stock_close` 数据，并设置标题和标签。
    *   它还在同一个子图上绘制了前 365 天的 SMA 数据 (`SMA_CLOSE`)。
    *   代码使用 `calculate_BB()` 计算上轨和下轨布林带，并将它们绘制在同一个子图上。

4.  **计算并绘制 MACD：**
    *   代码调用 `calculate_MACD()` 函数来计算 `stock_close` 数据的 DIF（MACD 线）和 MACD（信号线）。
    *   它在第二个子图 (`axes[1]`) 上绘制前 365 天的 DIF 数据，并设置标题和标签。
    *   它还在同一个子图上绘制了 MACD 数据。

5.  **计算并绘制 RSI：**
    *   代码调用 `calculate_RSI()` 函数来计算 `stock_close` 数据的 RSI。
    *   它在第三个子图 (`axes[2]`) 上绘制前 365 天的 RSI 数据，并设置标题和标签。

6.  **计算并绘制标准差：**
    *   代码调用 `calculate_stdev()` 函数来计算 `stock_close` 数据的标准差。
    *   它在第四个子图 (`axes[3]`) 上绘制前 365 天的标准差数据，并设置标题和标签。

7.  **设置 Y 轴标签和图例：**
    *   代码使用 `set_ylabel()` 为每个子图设置 Y 轴标签。
    *   它还使用 `legend()` 为子图添加图例，以指示绘制的线条。

结果如图 1.32 所示。
![Image](img/image36.png)
**图 1.32** `Adj Close` 列的 MACD、SMA、RSI、上下轨以及标准差

#### 步骤 8：绘制 **Open** 和 **Adj Close** 的差值以及 **High** 和 **Low** 的差值

```python
#Plots the difference of Open and Close and the difference of High and Low
fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(16, 4))
Open_Close=df.Open - df["Adj Close"]
Open_Close[:365].plot(title='open-close',label='open_close', ax=axes[0])
High_Low=df.High-df.Low
High_Low[:365].plot(title='high_Low',label='high_Low', ax=axes[1])
axes[0].set_ylabel('Price')
axes[1].set_ylabel('Price')
axes[0].legend(loc='lower left')
axes[1].legend(loc='lower left')
```

以下是代码的逐步解释：

1.  **定义图形和坐标轴：**
    *   代码使用 `plt.subplots()` 创建一个图形和两个子图，其中 `nrows=1` 和 `ncols=2`，将子图排列为一行两列。
    *   `figsize` 参数设置了图形的大小。

2.  **计算并绘制开盘价和收盘价的差值：**
    *   代码通过从股票数据的 "Open" 列中减去 "Adj Close" 列来计算开盘价和收盘价之间的差值。
    *   它在第一个子图 (`axes[0]`) 上绘制前 365 天的计算差值，并设置标题和标签。

3.  **计算并绘制最高价和最低价的差值：**
    *   代码通过从股票数据的 "High" 列中减去 "Low" 列来计算最高价和最低价之间的差值。
    *   它在第二个子图 (`axes[1]`) 上绘制前 365 天的计算差值，并设置标题和标签。

4.  **设置 Y 轴标签和图例：**
    *   代码使用 `set_ylabel()` 为每个子图设置 Y 轴标签。
    *   它还使用 `legend()` 为子图添加图例，以指示绘制的线条。

生成的图表显示了股票在特定时期内开盘价与收盘价的差值以及最高价与最低价的差值。这些图表可以提供对股票价格动态和波动性的见解。结果如图 1.33 所示。
![Image](img/image37.png)
**图 1.33** 开盘价与调整后收盘价的差值以及最高价与最低价的差值

这是 **amazon.py** 到目前为止的完整版本：



## 亚马逊数据分析脚本

### 导入库

```python
import numpy as np
import pandas as pd
import matplotlib
import matplotlib.pyplot as plt
import seaborn as sns
import datetime as dt
sns.set_style('darkgrid')
from sklearn.preprocessing import LabelEncoder
import warnings
warnings.filterwarnings('ignore')
import os
import plotly.graph_objs as go
import joblib
import itertools
from sklearn.metrics import roc_auc_score, roc_curve, explained_variance_score
from sklearn.model_selection import cross_val_score
from statsmodels.tsa.seasonal import seasonal_decompose as season
from sklearn.metrics import mean_squared_error, mean_absolute_error
from sklearn.metrics import accuracy_score, balanced_accuracy_score
from sklearn.model_selection import train_test_split, RandomizedSearchCV, GridSearchCV, StratifiedKFold
from sklearn.preprocessing import StandardScaler, MinMaxScaler, RobustScaler
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier, ExtraTreesClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.ensemble import AdaBoostClassifier, GradientBoostingClassifier
from xgboost import XGBClassifier
from sklearn.neural_network import MLPClassifier
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler, LabelEncoder, OneHotEncoder
from sklearn.metrics import confusion_matrix, accuracy_score, recall_score, precision_score
from sklearn.metrics import classification_report, f1_score, plot_confusion_matrix
from catboost import CatBoostClassifier
from lightgbm import LGBMClassifier
from imblearn.over_sampling import SMOTE
from sklearn.model_selection import learning_curve
from mlxtend.plotting import plot_decision_regions
from sklearn.decomposition import PCA
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor
from sklearn.tree import DecisionTreeRegressor
from sklearn.svm import SVR
from sklearn.pipeline import make_pipeline
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsRegressor
from sklearn.ensemble import AdaBoostRegressor
from sklearn.ensemble import GradientBoostingRegressor
from xgboost import XGBRegressor
from lightgbm import LGBMRegressor
from catboost import CatBoostRegressor
from sklearn.neural_network import MLPRegressor
from statsmodels.tsa.holtwinters import ExponentialSmoothing
from statsmodels.tsa.stattools import adfuller, acf, pacf
from statsmodels.tsa.arima_model import ARIMA
from pmdarima.utils import decomposed_plot
from pmdarima.arima import decompose
from pmdarima import auto_arima
from sklearn.linear_model import LassoCV
from sklearn.linear_model import RidgeCV
from sklearn.mixture import GaussianMixture
```

### 数据加载与初步检查

```python
curr_path = os.getcwd()
df = pd.read_csv(curr_path + "/Amazon.csv")
```

#### 检查数据形状

```python
print(df.shape)
```

#### 读取列名

```python
print("Data Columns --> ", list(df.columns))
```

#### 检查空值

```python
print(df.isnull().sum())
print('Total number of null values: ', df.isnull().sum().sum())
```

#### 绘制空值分布

```python
missing = df.isna().sum().reset_index()
missing.columns = ['features', 'total_missing']
missing['percent'] = (missing['total_missing'] / len(df)) * 100
missing.index = missing['features']
del missing['features']
plt.figure(figsize=(15, 8))
missing['total_missing'].plot(kind='bar')
plt.title('Missing Values Count', fontsize=25)
```

#### 打印与 `Adj Close` 列的相关系数

```python
all_corr = df.corr().abs()['Adj Close'].sort_values(ascending=False)
print(all_corr.to_string())
```

#### 绘制所有特征的配对相关图

```python
sns.pairplot(df)
plt.tight_layout()
```

### 特征工程

#### 提取日期特征

```python
df['Date'] = pd.to_datetime(df['Date'])
df['Day'] = df['Date'].dt.weekday
df['Month'] = df['Date'].dt.month
df['Year'] = df['Date'].dt.year
df['Week'] = df['Date'].dt.week
df['Quarter'] = df['Date'].dt.quarter
```

#### 设置 `Date` 列为索引

```python
df = df.set_index("Date")
print(df.head(10).to_string())
```

#### 检查数据集信息

```python
print(df.info())
```

#### 使用热力图绘制特征间相关性

```python
fig, ax = plt.subplots(figsize=(20, 10))
mask = np.triu(np.ones_like(df.corr(), dtype=np.bool))
sns.heatmap(df.corr(), annot=True, cmap="Reds", mask=mask, linewidth=0.5)
```

#### 创建用于可视化的虚拟数据框

```python
df_dummy = df.copy()
```

#### 将数字转换为有意义的字符串

```python
days = {0: 'Sunday', 1: 'Monday', 2: 'Tuesday', 3: 'Wednesday',
        4: 'Thursday', 5: 'Friday', 6: 'Saturday'}
df_dummy['Day'] = df_dummy['Day'].map(days)

months = {1: 'January', 2: 'February', 3: 'March', 4: 'April',
          5: 'May', 6: 'June', 7: 'July', 8: 'August', 9: 'September',
          10: 'October', 11: 'November', 12: 'December'}
df_dummy['Month'] = df_dummy['Month'].map(months)

quarters = {1: 'Jan-March', 2: 'April-June', 3: 'July-Sept',
            4: 'Oct-Dec'}
df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)

print(df_dummy.head(10).to_string())
```

### 可视化函数定义

#### 定义绘制饼图和条形图的函数

```python
def plot_pie_bar_chart(df, var, title=""):
    plt.figure(figsize=(20, 10))
    plt.subplot(121)
    label_list = list(df[var].value_counts().index)
    df[var].value_counts().plot.pie(autopct="%1.1f%%",
                                    colors=sns.color_palette("prism", 7),
                                    startangle=60, labels=label_list,
                                    wedgeprops={"linewidth": 2, "edgecolor": "k"},
                                    shadow=True, textprops={'fontsize': 25})
    plt.title("Case distribution of " + var + " variable " + title, fontsize=25)
    plt.subplot(122)
    ax = df[var].value_counts().plot(kind="barh", color={"salmon"})
    for i, j in enumerate(df[var].value_counts().values):
        ax.text(.7, i, j, weight="bold", fontsize=30)
    plt.title("Count of " + var + " cases " + title, fontsize=30)
    plt.show()
```

#### 绘制 `Year` 的分布

```python
plot_pie_bar_chart(df_dummy, "Year")
```

#### 绘制 `Day` 的分布

```python
plot_pie_bar_chart(df_dummy, "Day")
```

#### 绘制 `Month` 的分布

```python
plot_pie_bar_chart(df_dummy, "Month")
```

#### 绘制 `Quarter` 的分布

```python
plot_pie_bar_chart(df_dummy, "Quarter")
```

#### 绘制 `Open` 与 `Volume` 与 `Year` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="Open", y="Volume",
                hue="Year", palette="deep", ax=ax1)
```

#### 绘制 `Low` 与 `Volume` 与 `Month` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="Low", y="Volume",
                hue="Month", palette="deep", ax=ax1)
```

#### 绘制 `Adj Close` 与 `Volume` 与 `Quarter` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="Adj Close", y="Volume",
                hue="Quarter", palette="deep", ax=ax1)
```

#### 绘制 `High` 与 `Volume` 与 `Day` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="High", y="Volume",
                hue="Day", palette="deep", ax=ax1)
```

#### 定义绘制分组数据分布的函数

```python
def plot_group(df, title=""):
    plt.figure(figsize=(20, 10))
    plt.subplot(121)
    label_list = list(df.index)
    df.plot.pie(autopct="%1.1f%%",
                colors=sns.color_palette("prism", 7),
                startangle=60, labels=label_list,
                wedgeprops={"linewidth": 2, "edgecolor": "k"},
                shadow=True, textprops={'fontsize': 16})
    plt.title(title, fontsize=25)
    plt.subplot(122)
    ax = df.plot(kind="barh", color={"salmon"})
    for i, j in enumerate(df.values):
        ax.text(.7, i, j, weight="bold", fontsize=15)
    plt.title(title, fontsize=25)
    plt.show()
```

#### 绘制按年份的成交量分布

```python
plot_group(df_dummy.groupby('Year')['Volume'].sum(), "The distribution of Volume by Year")
```

#### 绘制按星期几的成交量分布

```python
plot_group(df_dummy.groupby('Day')['Volume'].sum(), "The distribution of Volume by Day")
```

#### 绘制按月份的成交量分布

```python
plot_group(df_dummy.groupby('Month')['Volume'].sum(), "The distribution of volume by Month")
```

#### 绘制按季度的成交量分布

```python
plot_group(df_dummy.groupby('Quarter')['Volume'].sum(), "The distribution of volume by Quarter")
```

#### 定义在堆叠条形图中放置标签的函数

```python
def put_label_stacked_bar(ax, fontsize):
    for rect in ax.patches:
        height = rect.get_height()
        width = rect.get_width()
        x = rect.get_x()
        y = rect.get_y()
        label_text = f'{height:.0f}'
        label_x = x + width / 2
        label_y = y + height / 2
        if height > 0:
            ax.text(label_x, label_y, label_text,
                    ha='center', va='center',
                    weight="bold", fontsize=fontsize)
```

#### 定义绘制一个变量相对于另一个变量分布的函数

```python
def dist_one_vs_another_plot(df, cat1, cat2, ax1, title=""):
    cmap = plt.cm.Blues
    cmap1 = plt.cm.coolwarm_r
    group_by_stat = df.groupby([cat1, cat2]).size()
    group_by_stat.unstack().plot(kind='bar',
                                 stacked=True, ax=ax1, grid=True)
    ax1.set_title('Stacked Bar Plot of ' +
                  cat1 + ' (number of cases) ' + title, fontsize=20)
    ax1.set_ylabel('Number of Cases', fontsize=20)
    ax1.set_xlabel(cat1, fontsize=20)
    put_label_stacked_bar(ax1, 17)
    plt.show()
```

#### 打印统计描述

```python
print(df.describe().T.to_string())
```

#### 定义绘制特征直方图分布的函数

```python
def hist_dist(df, feat, num_bin, lower, upper, ax1):
    plt.subplots_adjust(wspace=0.25, hspace=0.25)
    sns.histplot(data=df, x=feat,
                 ax=ax1, kde=True, bins=num_bin,
                 line_kws={'lw': 5})
    ax1.set_title('Histogram Distribution of ' + feat,
                  fontsize=25)
    ax1.set_xlabel(feat, fontsize=20)
    ax1.set_ylabel('Count', fontsize=20)
    for p in ax1.patches:
        color = '#75bbfd' if (lower <= p.get_height() <= upper) else '#ff796c'
        p.set_facecolor(color)
        ax1.annotate(format(p.get_height(), '.0f'),
                     (p.get_x() + p.get_width() / 2., p.get_height()),
                     ha='center', va='center', xytext=(0, 10),
                     weight="bold", fontsize=20,
                     textcoords='offset points')
```

### 特征分类与可视化

#### 对 `High` 特征进行分类

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_High"] = pd.cut(df_dummy["High"],
                               [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 对 `Low` 特征进行分类

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Low"] = pd.cut(df_dummy["Low"],
                              [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 对 `Open` 特征进行分类

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Open"] = pd.cut(df_dummy["Open"],
                               [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 对 `Close` 特征进行分类

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Close"] = pd.cut(df_dummy["Close"],
                                [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 对 `Adj Close` 特征进行分类

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Adj_Close"] = pd.cut(df_dummy["Adj Close"],
                                    [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 对 `Volume` 特征进行分类

```python
labels = ['400k-2M', '2M-10M', '10M-50M', '50M-100M', '100M-200M']
df_dummy["Cat_Volume"] = pd.cut(df_dummy["Volume"],
                                 [400000, 2000000, 10000000, 50000000, 100000000, 200000000], labels=labels)
```

#### 绘制 `High` 特征的直方图分布及其与 `Volume` 的堆叠条形图

```python
fig, axs = plt.subplots(2, figsize=(25, 20), facecolor='#fbe7dd')
hist_dist(df, 'High', 50, 400, 750, axs[0])
dist_one_vs_another_plot(df_dummy, 'Cat_Volume', 'Cat_High', axs[1])
```

#### 绘制 `Adj Close` 特征的直方图分布及其与 `Volume` 的堆叠条形图

```python
fig, axs = plt.subplots(2, figsize=(25, 20), facecolor='#fbe7dd')
hist_dist(df, 'Adj Close', 50, 400, 750, axs[0])
dist_one_vs_another_plot(df_dummy, 'Cat_Volume', 'Cat_Adj_Close', axs[1])
```

### 年度与月度分析

#### 绘制 2007 年的 `Open` 和 `Close` 特征

```python
plt.subplots(figsize=(20, 10), facecolor='#fbe7dd')
plt.xlabel('Date', fontsize=15)
plt.title("The Open and Close over year 2007", fontsize=20)
sns.lineplot(data=df_dummy[df_dummy["Year"] == 2007]["Open"], color='red', marker='d', linewidth=5)
sns.lineplot(data=df_dummy[df_dummy["Year"] == 2007]["Close"], color='blue', marker='d', linewidth=5)
plt.legend(["Open", "Close"], fontsize=20)
plt.show()
```

#### 绘制 2021 年 1-3 月的 `Low` 和 `High` 特征

```python
plt.subplots(figsize=(20, 10), facecolor='#fbe7dd')
plt.xlabel('Date', fontsize=15)
plt.title("The Low and High over January-March year 2021", fontsize=20)
sns.lineplot(data=df_dummy[(df_dummy["Year"] == 2021) &
                           (df_dummy["Quarter"] == "Jan-March")]["Low"], color='red',
             marker='d', linewidth=5)
sns.lineplot(data=df_dummy[(df_dummy["Year"] == 2021) &
                           (df_dummy["Quarter"] == "Jan-March")]["High"], color='blue',
             marker='d', linewidth=5)
plt.legend(["Low", "high"], fontsize=20)
plt.show()
```

#### 绘制按年份的平均 `Adj Close`（均值与指数加权移动平均）

```python
fig = plt.figure(figsize=(20, 10))
plt.rcParams.update({'figure.dpi': 120})
year_data = df_dummy.resample('y').mean()
year_data["Adj Close"].plot(linewidth=5)
year_data_ewm = year_data["Adj Close"].ewm(span=5).mean()
year_data_ewm.plot(linewidth=5)
plt.title('Average Adj Close by year', fontsize=30)
plt.xlabel('Year', fontsize=20)
plt.legend(["Mean", "EWM"], fontsize=20)
```

#### 归一化年度数据

```python
cols = ["Volume", "High", "Low", "Open", "Close", "Adj Close"]
norm_data = (year_data[cols] - year_data[cols].min()) / (year_data[cols].max() - year_data[cols].min())
```

#### 绘制所有年度数据的折线图

```python
plt.figure(figsize=(20, 10))
plt.xlabel('YEAR')
plt.title('Normalized Year-Wise Data', fontsize=25)
sns.lineplot(data=norm_data, marker='s', linewidth=5)
plt.show()
```

#### 定义绘制归一化年度数据的箱线图、小提琴图、条形图和热力图的函数

```python
def plot_norm_year_wise_data(norm_data):
    _, ax = plt.subplots(2, 2, figsize=(50, 30), facecolor='#fbe7dd')
    g = sns.boxplot(data=norm_data, ax=ax[0, 0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The box plot of normalized year-wise data",
                fontsize=35)
    g = sns.violinplot(data=norm_data, ax=ax[0, 1])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The violin plot of normalized year-wise data",
                fontsize=35)
    g = sns.stripplot(data=norm_data, jitter=True, s=18,
                      alpha=0.3, ax=ax[1, 0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The strip plot of normalized year-wise data",
                fontsize=35)
    g = sns.heatmap(norm_data, annot=True, cmap='Greens',
                    yticklabels=norm_data.index.year, ax=ax[1, 1])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The heat map of normalized year-wise data",
                fontsize=35)
    plt.tight_layout()
    plt.show()
```

#### 调用函数绘制归一化年度数据图表

```python
plot_norm_year_wise_data(norm_data)
```

#### 按月重采样数据（均值）

```python
monthly_data = df_dummy[cols].resample('m').mean()
```

#### 按月重采样数据（指数加权移动平均）

```python
monthly_data_ewm = monthly_data.ewm(span=5).mean()
```

#### 绘制按月的平均 `Low`（均值与指数加权移动平均）

```python
fig = plt.figure(figsize=(30, 15))
plt.rcParams.update({'figure.dpi': 120})
monthly_data["Low"].plot(linewidth=5)
month_data_ewm = monthly_data_ewm["Low"].plot(linewidth=5)
plt.title('Average Low by month', fontsize=30)
plt.xlabel('Year', fontsize=25)
plt.legend(["Mean", "EWM"], fontsize=25)
```

#### 绘制按月的平均 `Adj Close`（均值与指数加权移动平均）

```python
fig = plt.figure(figsize=(30, 15))
plt.rcParams.update({'figure.dpi': 120})
monthly_data["Adj Close"].plot(linewidth=5)
month_data_ewm = monthly_data_ewm["Adj Close"].plot(linewidth=5)
plt.title('Average Adj Close by month', fontsize=30)
plt.xlabel('Year', fontsize=25)
plt.legend(["Mean", "EWM"], fontsize=25)
```

#### 定义根据月份返回颜色的函数

```python
def color_month(month):
    if month == 1:
        # ... (代码片段在此处截断)
```




#### 月度颜色映射与绘图函数

```python
return 'January', 'blue'
elif month == 2:
    return 'February', 'green'
elif month == 3:
    return 'March', 'orange'
elif month == 4:
    return 'April', 'yellow'
elif month == 5:
    return 'May', 'red'
elif month == 6:
    return 'June', 'violet'
elif month == 7:
    return 'July', 'purple'
elif month == 8:
    return 'August', 'black'
elif month == 9:
    return 'September', 'brown'
elif month == 10:
    return 'October', 'darkblue'
elif month == 11:
    return 'November', 'grey'
else:
    return 'December', 'pink'
```

```python
def line_plot_month(month, data):
    label, color = color_month(month)
    mdata = data[data.index.month == month]
    sns.lineplot(data=mdata, label=label, color=color, marker='o', linewidth=5)
```

```python
def sns_plot_month(title, feat):
    plt.figure(figsize=(25, 10))
    plt.title(title, fontsize=40)
    plt.xlabel('YEAR', fontsize=30)
    plt.ylabel(feat, fontsize=30)
    for i in range(1, 13):
        line_plot_month(i, monthly_data[feat])
    plt.show()
```

#### 月度数据可视化

```python
# 绘制全年每月调整后收盘价特征的折线图
plt.figure(figsize=(25, 10))
title = "The line plot of Adj Close"
sns_plot_month(title, "Adj Close")
```

```python
# 绘制全年每月成交量特征的折线图
plt.figure(figsize=(25, 10))
title = "The line plot of Volume"
sns_plot_month(title, "Volume")
```

#### 月度数据归一化与可视化

```python
# 对月度数据进行归一化处理
norm_data_monthly = (monthly_data - monthly_data.min()) / (monthly_data.max() - monthly_data.min())
print(norm_data_monthly.head().to_string())
```

```python
# 所有月度数据的折线图表示
plt.figure(figsize=(30, 15))
plt.xlabel('YEAR', fontsize=25)
plt.title('LINE PLOT OF NORMALIZED MONTH-WISE DATA', fontsize=35)
sns.lineplot(data=norm_data_monthly, marker='s', linewidth=5)
plt.show()
```

#### 归一化月度数据的多图可视化

```python
# 绘制归一化月度数据的箱线图、小提琴图、散点图和折线图
def plot_norm_month_wise_data(norm_data, month, title):
    label = color_month(month)[0]
    data = norm_data[norm_data.index.month == month]
    _, ax = plt.subplots(2, 2, figsize=(40, 20), facecolor='#fbe7dd')
    g = sns.boxplot(data=data, ax=ax[0, 0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The box plot of normalized month-wise data in " + label, fontsize=35)
    g = sns.violinplot(data=data, ax=ax[0, 1])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The violin plot of normalized month-wise data in " + label, fontsize=35)
    g = sns.stripplot(data=data, jitter=True, s=18, alpha=0.3, ax=ax[1, 0])
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The strip plot of normalized month-wise data in " + label, fontsize=35)
    g = sns.lineplot(data=data, marker='s', ax=ax[1, 1], linewidth=5)
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The line plot of normalized month-wise data in " + label, fontsize=35)
    g.set_xlabel("YEAR")
    plt.suptitle(title + " in " + label, fontsize=45)
    plt.subplots_adjust(top=0.9)
    plt.show()
```

```python
# 绘制三月份归一化月度数据的箱线图、小提琴图、散点图和折线图
title = "The boxplot, violinplot, stripplot, and line plot of all normalized month-wise data in March"
plot_norm_month_wise_data(norm_data_monthly, 3, title)
```

```python
# 绘制一月份归一化月度收盘价、最高价和成交量的箱线图、小提琴图、散点图和折线图
title = "The boxplot, violinplot, stripplot, and line plot of normalized month-wise close high and volume in January"
plot_norm_month_wise_data(norm_data_monthly[["Close", "High", "Volume"]], 1, title)
```

### 技术指标计算

```python
def compute_daily_returns(df):
    """计算并返回每日收益率值。"""
    # TODO: 在此处编写你的代码
    # 注意：返回的 DataFrame 必须具有相同的行数
    daily_return = (df / df.shift(1)) - 1
    daily_return[0] = 0
    return daily_return
```

```python
df["daily_returns"] = compute_daily_returns(df["Adj Close"])
```

### 散点图可视化

```python
# 绘制收盘价、每日收益率与年份的散点分布图
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df, x="Adj Close", y="daily_returns", hue="Year", palette="deep", ax=ax1)
```

```python
# 绘制成交量、每日收益率与年份的散点分布图
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df, x="Volume", y="daily_returns", hue="Year", palette="deep", ax=ax1)
```

### 技术指标函数定义

```python
def calculate_MACD(df, nslow=26, nfast=12):
    emaslow = df.ewm(span=nslow, min_periods=nslow, adjust=True, ignore_na=False).mean()
    emafast = df.ewm(span=nfast, min_periods=nfast, adjust=True, ignore_na=False).mean()
    dif = emafast - emaslow
    MACD = dif.ewm(span=9, min_periods=9, adjust=True, ignore_na=False).mean()
    return dif, MACD
```

```python
def calculate_RSI(df, periods=14):
    # wilder's RSI
    delta = df.diff()
    up, down = delta.copy(), delta.copy()
    up[up < 0] = 0
    down[down > 0] = 0
    rUp = up.ewm(com=periods, adjust=False).mean()
    rDown = down.ewm(com=periods, adjust=False).mean().abs()
    rsi = 100 - 100 / (1 + rUp / rDown)
    return rsi
```

```python
def calculate_SMA(df, peroids=15):
    SMA = df.rolling(window=peroids, min_periods=peroids, center=False).mean()
    return SMA
```

```python
def calculate_BB(df, peroids=15):
    STD = df.rolling(window=peroids, min_periods=peroids, center=False).std()
    SMA = calculate_SMA(df)
    upper_band = SMA + (2 * STD)
    lower_band = SMA - (2 * STD)
    return upper_band, lower_band
```

```python
def calculate_stdev(df, periods=5):
    STDEV = df.rolling(periods).std()
    return STDEV
```

### 技术指标绘图

```python
# 绘制调整后收盘价列的 MACD、SMA、RSI、上下轨和标准差
fig, axes = plt.subplots(nrows=1, ncols=4, figsize=(16, 4))
stock_close = df["Adj Close"]
```

```python
# 计算调整后收盘价的简单移动平均线
SMA_CLOSE = calculate_SMA(stock_close)
stock_close[:365].plot(title='GLD Moving Average', label='GLD', ax=axes[0])
SMA_CLOSE[:365].plot(label="SMA", ax=axes[0])
```

```python
# 计算调整后收盘价的布林带
upper_band, lower_band = calculate_BB(stock_close)
upper_band[:365].plot(label='upper band', ax=axes[0])
lower_band[:365].plot(label='lower band', ax=axes[0])
```

```python
# 计算调整后收盘价的 MACD
DIF, MACD = calculate_MACD(stock_close)
DIF[:365].plot(title='DIF and MACD', label='DIF', ax=axes[1])
MACD[:365].plot(label='MACD', ax=axes[1])
```

```python
# 计算调整后收盘价的 RSI
RSI = calculate_RSI(stock_close)
RSI[:365].plot(title='RSI', label='RSI', ax=axes[2])
```

```python
# 计算调整后收盘价的标准差
STDEV = calculate_stdev(stock_close)
STDEV[:365].plot(title='STDEV', label='STDEV', ax=axes[3])
```

```python
axes[0].set_ylabel('Price')
axes[1].set_ylabel('Price')
axes[2].set_ylabel('Price')
axes[3].set_ylabel('Price')
axes[0].legend(loc='lower left')
axes[1].legend(loc='lower left')
axes[2].legend(loc='lower left')
axes[3].legend(loc='lower left')
```

### 价格差异可视化

```python
# 绘制开盘价与收盘价的差值以及最高价与最低价的差值
fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(16, 4))
Open_Close = df.Open - df["Adj Close"]
Open_Close[:365].plot(title='open-close', label='open_close', ax=axes[0])
High_Low = df.High - df.Low
High_Low[:365].plot(title='high_Low', label='high_Low', ax=axes[1])
axes[0].set_ylabel('Price')
axes[1].set_ylabel('Price')
axes[0].legend(loc='lower left')
axes[1].legend(loc='lower left')
```

## 使用机器学习进行回归分析

### 使用机器学习预测调整后收盘价

**步骤 1**：分离目标变量和预测变量，检查因技术指标产生的空值，用每列的平均值填充每个空值，将数据归一化以将所有值转换到统一尺度，移动目标数组以预测第 n + 1 天的值，取最后 90 行数据作为验证集，并将数据按 90% 和 10% 的比例分别划分为训练数据和测试数据。

以下是所提供代码的逐步解释：

1.  **复制 DataFrame**：

    创建原始 DataFrame `df` 的副本，并将其赋值给变量 `X`。

2.  **添加额外列**：

    向 `X` DataFrame 添加新列，用于存放计算出的技术指标，例如简单移动平均线 (`SMA`)、布林带上轨、布林带下轨、`DIF`、`MACD`、`RSI`、`STDEV`、`Open_Close` 和 `High_Low`。

3.  **设置目标列**：

    *   创建一个新的 DataFrame `y_final`，并将其赋值为 `X` 中 "Adj Close" 列的值。

    *   使用 `drop()` 从 `X` 中移除 "Adj Close" 列，并将修改后的 DataFrame 重新赋值给 `X`。

4.  **检查空值**：





### 数据预处理与特征工程

*   使用 `isnull().sum()` 统计 `X` 中每一列的空值数量并打印结果。

*   通过累加上一步的值来计算空值总数。

1.  用均值填充空值：

*   使用 `for` 循环遍历 `X` 中的每一列。

*   使用 `fillna()` 将该列中的每个空值填充为该列的均值。

1.  再次检查空值：

*   重复检查 `X` 中空值的步骤并打印结果。

*   计算用均值填充后的空值总数。

1.  数据归一化：

*   创建一个名为 `scaler` 的 `MinMaxScaler` 对象。

*   对 `X` 使用 `fit_transform()` 来缩放和转换数据。

*   使用缩放后的数据、列名和 `X` 的索引创建一个新的 DataFrame `X_final`。

1.  打印特征和目标的形状：

*   使用 `shape` 属性打印 `X_final` 的形状，以获取 DataFrame 的维度（行数和列数）。

*   打印 `y_final` 的形状，以获取目标 DataFrame 的维度。

1.  移动目标数组：

*   使用 `shift()` 将 `y_final` 中的值移动 -1，以预测下一天的值。

*   将移动后的值赋回 `y_final`。

*   创建一个新的 DataFrame `y_val`，包含 `y_final` 的最后 `n-1` 个值。

*   从 `y_final` 中移除最后 `n-1` 个值。

1.  取验证集：

*   创建一个新的 DataFrame `X_val`，包含 `X_final` 的最后 `n-1` 行。

*   从 `X_final` 中移除最后 `n-1` 行。

1.  打印处理后特征和目标的形状：

打印 `X_final` 和 `y_final` 的更新后形状，以验证移除验证集后的维度。

1.  将目标转换为浮点数：

使用 `astype()` 将 `y_final` 中的值转换为 `float64` 数据类型。

1.  将数据分割为训练集和测试集：

*   将分割索引计算为 `X_final` 长度的 90%。

*   通过选择分割索引之前的行来创建 `X_train` 和 `y_train`。

*   通过选择分割索引之后的行来创建 `X_test` 和 `y_test`。

该代码通过添加技术指标的额外列、处理空值、归一化数据、移动目标数组以进行未来预测，并将数据分割为训练集和测试集，为训练机器学习模型准备数据。

```
X = df.copy()
X['SMA'] = SMA_CLOSE
X['Upper_band'] = upper_band
X['Lower_band'] = lower_band
X['DIF'] = DIF
X['MACD'] = MACD
X['RSI'] = RSI
X['STDEV'] = STDEV
X['Open_Close']=Open_Close
X['High_Low']=High_Low

#Sets target column
y_final = pd.DataFrame(X["Adj Close"])
X = X.drop(["Adj Close"], axis =1)

#Checks null values because of technical indicators
print(X.isnull().sum().to_string())
print('Total number of null values: ', X.isnull().sum().sum())

#Fills each null value in every column with mean value
cols = list(X.columns)
for n in cols:
    X[n].fillna(X[n].mean(),inplace = True)

#Checks again null values
print(X.isnull().sum().to_string())
print('Total number of null values: ', X.isnull().sum().sum())

#Normalizes data
scaler = MinMaxScaler()
X_minmax_data = scaler.fit_transform(X)
X_final = pd.DataFrame(columns=X.columns, data=X_minmax_data, index=X.index)

print('Shape of features : ', X_final.shape)
print('Shape of target : ', y_final.shape)

#Shifts target array to predict the n + 1 samples
n=90
y_final = y_final.shift(-1)
y_val = y_final[-n:-1]
y_final = y_final[:-n]

#Takes last n rows of data to be validation set
X_val = X_final[-n:-1]
X_final = X_final[:-n]

print("\n -----After process------ \n")
print('Shape of features : ', X_final.shape)
print('Shape of target : ', y_final.shape)
print(y_final.tail().to_string())

y_final=y_final.astype('float64')

#Splits data into training and test data at 90% and 10% respectively
split_idx=round(0.9*len(X))
print("split_idx=",split_idx)
X_train = X_final[:split_idx]
y_train = y_final[:split_idx]
X_test = X_final[split_idx:]
y_test = y_final[split_idx:]
```

**输出：**
```
Open 0
High 0
Low 0
Close 0
Volume 0
Day 0
Month 0
Year 0
Week 0
Quarter 0
daily_returns 0
SMA 14
Upper_band 14
Lower_band 14
DIF 25
MACD 33
RSI 1
STDEV 4
Open_Close 0
High_Low 0
Total number of null values: 105
Open 0
High 0
Low 0
Close 0
Volume 0
Day 0
Month 0
Year 0
Week 0
Quarter 0
daily_returns 0
SMA 0
Upper_band 0
Lower_band 0
DIF 0
MACD 0
RSI 0
STDEV 0
Open_Close 0
High_Low 0
Total number of null values: 0
Shape of features : (6155, 20)
Shape of target : (6155, 1)
-----After process------
Shape of features : (6065, 20)
Shape of target : (6065, 1)
Adj Close
split_idx= 5540
```

#### 步骤 2

定义 `perform_regression()` 方法，用于训练并获取特定回归模型的预测结果，在散点图中可视化训练集、测试集和验证集的结果，可视化训练、测试和验证的误差密度，在训练和测试数据上绘制回归的直方图分布，并在训练集、测试集和整个数据集上评估回归。




### 回归分析代码说明

该代码使用给定的模型执行回归分析。以下是代码的逐步解释：

1.  函数接受多个输入参数：`model`（要使用的回归模型）、`X`（特征数据集）、`y`（目标变量）、`xtrain`、`ytrain`（训练集）、`xtest`、`ytest`（测试集）、`xval`、`yval`（验证集）、`label`（表示模型标签的字符串）以及 `feat`（表示目标变量标签的字符串）。

2.  定义了两个空列表 `Trr` 和 `Tss`，用于存储训练和测试误差。

3.  通过使用 `xtrain` 和 `ytrain` 作为参数在模型对象上调用 `fit` 方法，使用训练集训练模型。

4.  使用模型对象的 `predict` 方法对测试集、训练集和验证集进行预测。

5.  使用 `mean_squared_error()` 函数（来自 scikit-learn）计算测试集预测的均方根误差（RMSE）。RMSE 与其他评估指标（如均方误差和方差（r-squared））一起打印。

6.  打印测试集和整个数据集的目标变量的实际值和预测值的平均值和中位数。

7.  通过预测 `X` 中所有样本的目标变量，在整个数据集上评估模型。

```python
def perform_regression(model, X, y, xtrain, ytrain, xtest, ytest, xval, yval, label, feat):
    Trr = []
    Tss = []
    model.fit(xtrain, ytrain)
    predictions_test = model.predict(xtest)
    predictions_train = model.predict(xtrain)
    predictions_val = model.predict(xval)
    str_label = 'RMSE using ' + label
    print(str_label + f': {np.sqrt(mean_squared_error(ytest, predictions_test))}')
    print("mean square error: ", mean_squared_error(ytest, predictions_test))
    print("variance or r-squared: ", explained_variance_score(ytest, predictions_test))
    print('ACTUAL: Avg. ' + feat + f': {df[feat].mean()}')
    print('ACTUAL: Median ' + feat + f': {df[feat].median()}')
    print('PREDICTED: Avg. ' + feat + f': {predictions_test.mean()}')
    print('PREDICTED: Median ' + feat + f': {np.median(predictions_test)}')
    # Evaluation of regression on all dataset
    all_pred = model.predict(X)
    print("mean square error (whole dataset): ", mean_squared_error(y, all_pred))
    print("variance or r-squared (whole dataset): ", explained_variance_score(y, all_pred))
    # Visualizes the training set results in a scatter plot
    fig, axs = plt.subplots(3, figsize=(25, 20), facecolor='#fbe7dd')
    axs[0].scatter(x=ytrain, y=predictions_train, color='blue')
    axs[0].set_title('The scatter of actual versus predicted Concrete compressive strength (Training set): ' + label, fontweight='bold', fontsize=20)
    axs[0].set_xlabel('Actual Train Set', fontsize=20)
    axs[0].set_ylabel('Predicted Train Set', fontsize=20)
    axs[0].plot([ytrain.min(), ytrain.max()], [ytrain.min(), ytrain.max()], 'r--', linewidth=3)
    # Visualizes the test set results in a scatter plot
    axs[1].scatter(x=ytest, y=predictions_test, color='red')
    axs[1].set_title('The scatter of actual versus predicted Concrete compressive strength (Test set): ' + label, fontweight='bold', fontsize=20)
    axs[1].plot([ytest.min(), ytest.max()], [ytest.min(), ytest.max()], 'b--', linewidth=3)
    axs[1].set_xlabel('Actual Test Set', fontsize=20)
    axs[1].set_ylabel('Predicted Test Set', fontsize=20)
    # Visualizes the validation set results in a scatter plot
    axs[2].scatter(x=yval, y=predictions_val, color='red')
    axs[2].set_title('The scatter of actual versus predicted Concrete compressive strength (Validation set): ' + label, fontweight='bold', fontsize=20)
    axs[2].plot([yval.min(), yval.max()], [yval.min(), yval.max()], 'b--', linewidth=3)
    axs[2].set_xlabel('Actual Validation Set', fontsize=20)
    axs[2].set_ylabel('Predicted Validation Set', fontsize=20)
    plt.show()
    # Visualizes the density of error of training and testing
    fig, axs = plt.subplots(figsize=(25, 10), facecolor='#fbe7dd')
    sns.distplot(np.array(ytrain - predictions_train.reshape(len(ytrain), 1)), ax=axs, color='red', kde_kws=dict(linewidth=5))
    sns.distplot(np.array(ytest - predictions_test.reshape(len(ytest), 1)), ax=axs, color='blue', kde_kws=dict(linewidth=5))
    sns.distplot(np.array(yval - predictions_val.reshape(len(yval), 1)), ax=axs, color='green', kde_kws=dict(linewidth=5))
    axs.set_title('The density of training, testing, and validation errors: ' + label, fontsize=20, fontweight='bold')
    axs.set_xlabel('Error', fontsize=20)
    axs.legend(["Training Error", "Testing Error", "Validation Error"], prop={'size': 15})
    # Histogram distribution of regression on train data
    fig, axs = plt.subplots(2, figsize=(30, 15), facecolor='#fbe7dd')
    sns.histplot(predictions_train, ax=axs[0], kde=True, bins=50, color='red', line_kws={'lw': 7})
    sns.histplot(ytrain, ax=axs[0], kde=True, bins=50, color='blue', line_kws={'lw': 7})
    axs[0].set_title("Histogram Distribution of " + label + ' on ' + feat + ' feature on train data', fontsize=20, fontweight='bold')
    axs[0].set_xlabel(feat, fontsize=15)
    axs[0].set_ylabel("Count", fontsize=15)
    axs[0].legend(["Prediction", "Actual"], prop={'size': 15})
    for p in axs[0].patches:
        axs[0].annotate(format(p.get_height(), '.0f'), (p.get_x() + p.get_width() / 2., p.get_height()), ha='center', va='center', xytext=(0, 10), weight="bold", fontsize=20, textcoords='offset points')
    # Histogram distribution of regression on test data
    sns.histplot(predictions_test, ax=axs[1], kde=True, bins=50, color='red', line_kws={'lw': 7})
    sns.histplot(ytest, ax=axs[1], kde=True, bins=50, color='blue', line_kws={'lw': 7})
    axs[1].set_title("Histogram Distribution of " + label + ' on ' + feat + ' feature on test data', fontsize=20, fontweight='bold')
    axs[1].set_xlabel(feat, fontsize=15)
    axs[1].set_ylabel("Count", fontsize=15)
    axs[1].legend(["Prediction", "Actual"])
    for p in axs[1].patches:
        axs[1].annotate(format(p.get_height(), '.0f'), (p.get_x() + p.get_width() / 2., p.get_height()), ha='center', va='center', xytext=(0, 10), weight="bold", fontsize=20, textcoords='offset points')
    fig, axs = plt.subplots(4, figsize=(30, 30), facecolor='#fbe7dd')
    axs[0].plot(X.index[:split_idx], ytrain, color="blue", linewidth=3, linestyle="-", label='Actual')
    axs[0].plot(X.index[:split_idx], predictions_train, color="red", linewidth=3, linestyle="-", label='Predicted')
    axs[0].set_title('Actual and Predicted Training Set: ' + label, fontsize=35)
    axs[0].set_xlabel('Date', fontsize=20)
    axs[0].set_ylabel(feat, fontsize=16)
    axs[0].legend(prop={'size': 20})
    axs[1].plot(X.index[split_idx:], ytest, color="blue", linewidth=3, linestyle="-", label='Actual')
    axs[1].plot(X.index[split_idx:], predictions_test, color="red", linewidth=3, linestyle="-", label='Predicted')
    axs[1].set_title('Actual and Predicted Test Set: ' + label, fontsize=35)
    axs[1].set_xlabel('Date', fontsize=20)
    axs[1].set_ylabel(feat, fontsize=16)
    axs[1].legend(prop={'size': 20})
    axs[2].plot(yval.index, yval, color="blue", linewidth=3, linestyle="-", label='Actual')
    axs[2].plot(yval.index, predictions_val, color="red", linewidth=3, linestyle="-", label='Predicted')
    axs[2].set_title('Actual and Predicted Validation Set (90 days forecasting): ' + label, fontsize=35)
    axs[2].set_xlabel('Date', fontsize=20)
    axs[2].set_ylabel(feat, fontsize=16)
    axs[2].legend(prop={'size': 20})
    axs[3].plot(X_final.index, y, color="blue", linewidth=3, linestyle="-", label='Actual')
    axs[3].plot(X_final.index, all_pred, color="red", linewidth=3, linestyle="-", label='Predicted')
    axs[3].set_title('Actual and Predicted Whole Dataset: ' + label, fontsize=35)
    axs[3].set_xlabel('Date', fontsize=20)
    axs[3].set_ylabel(feat, fontsize=16)
    axs[3].legend(prop={'size': 20})
```



### 使用线性回归进行预测

#### 步骤 1：对 `Adj Close` 列执行线性回归

```python
#Linear Regression
lin_reg = LinearRegression()
perform_regression(lin_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "Linear Regression", "Adj Close")
```

结果如图 2.1 – 2.4 所示。使用 scikit-learn 中的 `LinearRegression` 类创建了一个线性回归模型 (`lin_reg`)。然后，使用该线性回归模型和其他必要参数调用 `perform_regression` 函数，以执行回归分析并评估模型性能。

![Image](img/image38.png)
**图 2.1** 使用线性回归对训练集、测试集和验证集的实际值与预测值绘制的散点图

`perform_regression()` 函数将使用 `fit` 方法在训练集 (`X_train` 和 `y_train`) 上拟合线性回归模型。然后，它将使用 `predict` 方法在测试集 (`X_test`) 和验证集 (`X_val`) 上进行预测。实际值和预测值用于计算各种评估指标，如 RMSE、均方误差和方差。

此外，该函数将可视化训练集、测试集和验证集的实际值与预测值的散点图。它还将绘制训练集、测试集和验证集的误差密度图，并创建直方图以显示训练集和测试集的预测目标变量值和实际目标变量值的分布。最后，将创建四个子图来显示训练集、测试集、验证集和整个数据集的实际目标变量值和预测目标变量值。

标签 "Linear Regression" 作为字符串参数传递以标识所使用的模型，"Adj Close" 作为字符串参数传递以表示目标变量标签（"Adj Close"）。此代码本质上执行线性回归分析，训练线性回归模型，评估其性能，并可视化结果。

![Image](img/image39.png)
**图 2.2** 使用线性回归的训练集、测试集和验证集误差的密度图

**输出：**
```
RMSE using Linear Regression: 50.76210719910236
mean square error: 2576.7915272931596
variance or r-squared: 0.9938731963893759
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 2551.349930267354
PREDICTED: Median Adj Close: 2500.805072060445
mean square error (whole dataset): 314.89519843901303
variance or r-squared (whole dataset): 0.9994911887731613
```

线性回归分析的输出提供了关于线性回归模型性能以及预测值与实际值比较的信息。

1.  **RMSE（均方根误差）：** 它是预测值与实际值之间平均偏差的度量。在这种情况下，RMSE 为 50.762，表明平均而言，预测值存在约 50.762 个目标变量单位的误差。
2.  **均方误差（MSE）：** 它是预测值与实际值之间差值的平方的平均值。MSE 为 2576.7915，代表预测值相对于实际值的平均平方偏差。
3.  **方差或 R-squared：** 它表示目标变量中可由独立变量预测的方差比例。R-squared 值为 0.9939，表明目标变量中约 99.39% 的方差可由线性回归模型解释。
4.  **实际值：平均 Adj Close：** 它显示数据集中实际 "Adj Close" 值的平均值，为 520.4298。
5.  **实际值：中位数 Adj Close：** 它显示数据集中实际 "Adj Close" 值的中位数，为 92.639999。
6.  **预测值：平均 Adj Close：** 它显示线性回归模型预测的 "Adj Close" 值的平均值，为 2551.3499。
7.  **预测值：中位数 Adj Close：** 它显示线性回归模型预测的 "Adj Close" 值的中位数，为 2500.8051。
8.  **均方误差（整个数据集）：** 它表示将线性回归模型应用于整个数据集（包括训练集和测试集）时的均方误差。整个数据集的 MSE 为 314.8952。
9.  **方差或 R-squared（整个数据集）：** 它表示将线性回归模型应用于整个数据集时所解释的方差。整个数据集的 R-squared 值为 0.9995，表明当考虑整个数据集时，该模型可以解释目标变量中约 99.95% 的方差。

![Image](img/image40.png)
**图 2.3** 使用线性回归对训练集、测试集、验证集和整个数据集的实际值与预测值

总体而言，输出提供了关于线性回归模型在预测 "Adj Close" 值方面的准确性和性能的见解。这些指标和值可用于评估模型的有效性，并将其与其他模型进行比较或评估其在不同时期的性能。

![Image](img/image41.png)
**图 2.4** 使用线性回归对训练集和测试集的实际值与预测值的直方图分布

### 使用随机森林回归进行预测

#### 步骤 1：对 `Adj Close` 列执行随机森林（RF）回归

```python
#Random Forest Regression
rf_reg = RandomForestRegressor()
perform_regression(rf_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "RF Regression", "Adj Close")
```

以下是代码的逐步解释：

1.  使用 `RandomForestRegressor()` 函数初始化一个随机森林回归模型，并将其赋值给变量 `rf_reg`。
2.  使用以下参数调用 `perform_regression()` 函数：
    *   `rf_reg`：随机森林回归模型。
    *   `X_final`：用于预测的特征数据。
    *   `y_final`：目标变量。
    *   `X_train`：训练集特征。
    *   `y_train`：训练集目标变量。
    *   `X_test`：测试集特征。
    *   `y_test`：测试集目标变量。
    *   `X_val`：验证集特征。
    *   `y_val`：验证集目标变量。
    *   `"RF Regression"`：用于报告结果的标签。
    *   `"Adj Close"`：被预测特征的名称。
3.  `perform_regression()` 函数执行以下步骤：
    1.  使用训练集特征 (`X_train`) 和目标变量 (`y_train`) 训练随机森林回归模型。
    2.  使用训练好的模型在测试集上进行预测，并将预测结果赋值给 `predictions_test` 变量。类似地，在训练集 (`predictions_train`) 和验证集 (`predictions_val`) 上进行预测。
    3.  计算并打印测试集预测的各种评估指标，如 RMSE（均方根误差）、均方误差以及方差或 R-squared 分数。



### 随机森林回归模型输出与评估

4.  打印测试集上实际目标变量（`Adj Close`）的平均值和中位数，以及预测目标变量对应的平均值和中位数。

5.  通过使用特征数据（`X`）进行预测（`all_pred`）并计算均方误差和方差或 R 平方分数，评估回归模型在整个数据集上的性能。

6.  生成散点图，以可视化训练集、测试集和验证集上的实际值与预测值。

7.  绘制训练集、测试集和验证集的误差密度图。

8.  生成直方图，以比较训练集和测试集上预测值与实际值的分布。

9.  绘制训练集、测试集、验证集和整个数据集上目标变量（`Adj Close`）的实际值和预测值。

总之，该代码执行随机森林回归，使用给定的特征数据预测`Adj Close`值。它使用各种指标评估模型性能，可视化结果，并生成直方图和图表以比较实际值和预测值。

**输出**：
```
RMSE using RF Regression: 856.1528099896324
mean square error: 732997.6340531436
variance or r-squared: 0.19318142183575182
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 1925.2341942370283
PREDICTED: Median Adj Close: 1978.3408959500002
mean square error (whole dataset): 63465.47908399328
variance or r-squared (whole dataset): 0.9022134760028393
```

随机森林回归模型的输出如下：

1.  **使用 RF 回归的 RMSE：856.1528099896324**
    此值表示随机森林回归模型在测试集上预测的均方根误差（RMSE）。它表示预测值与实际值之间的平均偏差。较低的 RMSE 值表示更好的模型性能。

2.  **均方误差：732997.6340531436**
    此值表示随机森林回归模型在测试集上预测的均方误差。它衡量预测值与实际值之间的平均平方差。较低的均方误差表示更好的模型性能。

3.  **方差或 R 平方：0.19318142183575182**
    此值表示随机森林回归模型在测试集上预测的方差或 R 平方分数。它表示目标变量中可由特征预测的方差比例。较高的 R 平方值（接近 1）表示更好的模型性能。

4.  **实际值：平均 Adj Close：520.4298320160857**
    这是测试集中实际`Adj Close`特征的平均值。

5.  **实际值：中位数 Adj Close：92.639999**
    这是测试集中实际`Adj Close`特征的中位数。

6.  **预测值：平均 Adj Close：1925.2341942370283**
    这是随机森林回归模型在测试集上预测的`Adj Close`特征的平均值。

7.  **预测值：中位数 Adj Close：1978.3408959500002**
    这是随机森林回归模型在测试集上预测的`Adj Close`特征的中位数。

8.  **均方误差（整个数据集）：63465.47908399328**
    此值表示随机森林回归模型在整个数据集上预测的均方误差。它衡量整个数据集上预测值与实际值之间的平均平方差。

9.  **方差或 R 平方（整个数据集）：0.9022134760028393**
    此值表示随机森林回归模型在整个数据集上预测的方差或 R 平方分数。它表示整个数据集中目标变量可由特征预测的方差比例。

总之，随机森林回归模型在测试集上的性能由 RMSE、均方误差和方差或 R 平方值表示。模型对`Adj Close`特征的预测显示了平均值和中位数，并与实际平均值和中位数进行了比较。模型在整个数据集上的性能也使用均方误差和方差或 R 平方值进行了评估。

结果如图 2.5 – 2.8 所示。

![Image](img/image42.png)
**图 2.5** 使用 RF 回归的训练、测试和验证集实际值与预测值的散点图

![Image](img/image43.png)
**图 2.6** 使用 RF 回归的训练集和测试集实际值与预测值的直方图分布

![Image](img/image44.png)
**图 2.7** 使用 RF 回归的训练、测试和验证集误差的密度图

![Image](img/image45.png)
**图 41** 使用 RF 回归的训练、测试、验证数据和整个数据集的实际值与预测值

### 使用决策树回归进行预测

#### 步骤 1：对`Adj Close`列执行决策树（DT）回归

```python
# Decision Tree (DT) regression
dt_reg = DecisionTreeRegressor(random_state=100)
perform_regression(dt_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "DT Regression", "Adj Close")
```

决策树回归过程的逐步解释如下：

1.  **创建决策树回归模型**：
    *   使用`DecisionTreeRegressor`函数创建决策树回归模型。
    *   `random_state`参数设置为 100，以确保结果的可重复性。

2.  **执行回归分析**：
    *   调用`perform_regression()`函数，使用决策树回归模型执行回归分析。
    *   该函数接受各种输入参数，包括决策树回归模型（`dt_reg`）、特征矩阵（`X_final`）、目标变量（`y_final`）、训练集（`X_train`和`y_train`）、测试集（`X_test`和`y_test`）、验证集（`X_val`和`y_val`）、模型名称（"DT Regression"）和目标变量名称（"Adj Close"）。

3.  **模型评估**：
    该函数评估决策树回归模型在测试集上的性能，并提供以下指标：
    *   **RMSE（均方根误差）**：此指标衡量预测值与实际值之间的平均偏差。它表示模型的准确性，值越低表示性能越好。
    *   **均方误差**：此指标衡量预测值与实际值之间的平均平方差。它量化了模型的预测误差，值越低表示性能越好。
    *   **方差或 R 平方**：此指标表示目标变量中可由特征预测的方差比例。它代表模型的拟合优度，值越接近 1 表示性能越好。

4.  **实际值和预测值**：
    *   该函数显示测试集中`Adj Close`特征的实际平均值和中位数。
    *   它还显示决策树回归模型生成的`Adj Close`特征的预测平均值和中位数。

5.  **整个数据集上的模型评估**：
    *   该函数评估决策树回归模型在整个数据集上的性能，并提供均方误差和方差或 R 平方值。
    *   这些指标评估模型在整个数据集上的性能，为其准确性和预测能力提供额外的见解。



总而言之，决策树回归过程包括创建决策树回归模型、执行回归分析、评估模型在测试集上的性能、比较实际值与预测值，以及评估模型在整个数据集上的性能。

### 输出

使用决策树回归的 RMSE：846.1222740634504
均方误差：715922.9026663047
方差或 R 平方：0.20679327392011826
实际值：平均调整后收盘价：520.4298320160857
实际值：中位数调整后收盘价：92.639999
预测值：平均调整后收盘价：1934.345719822857
预测值：中位数调整后收盘价：1994.819946
均方误差（整个数据集）：61971.89182189778
方差或 R 平方（整个数据集）：0.9044922167186846

决策树回归的输出如下：

*   **使用决策树回归的 RMSE：846.1222740634504**

    此值代表模型在测试集上的均方根误差。它表示预测值与实际值之间的平均偏差。在此案例中，RMSE 为 846.12，表明平均而言，预测值与实际值相差约 846.12 个单位。

*   **均方误差：715922.9026663047**

    此指标衡量预测值与实际值之间平方差的平均值。较低的值表示模型性能更好，因为它意味着预测误差更小。在此案例中，均方误差为 715,922.90。

*   **方差或 R 平方：0.20679327392011826**

    方差或 R 平方值代表目标变量（在此案例中为“调整后收盘价”）的方差中可由模型使用的特征解释的比例。其范围从 0 到 1，较高的值表示拟合优度更好。此处，方差或 R 平方值为 0.2067，表明“调整后收盘价”中约 20.67%的变异性可由模型解释。

*   **实际值：平均调整后收盘价：520.4298320160857，中位数调整后收盘价：92.639999**

    这些值代表测试集中实际的平均和中位数“调整后收盘价”。

*   **预测值：平均调整后收盘价：1934.345719822857，中位数调整后收盘价：1994.819946**

    这些值代表决策树回归模型生成的预测平均和中位数“调整后收盘价”。

*   **均方误差（整个数据集）：61971.89182189778**

    此指标代表模型在整个数据集（包括训练集和测试集）上的均方误差。它提供了模型在完整数据上性能的总体评估。在此案例中，整个数据集的均方误差为 61,971.89。

*   **方差或 R 平方（整个数据集）：0.9044922167186846**

    此值代表模型在整个数据集上的方差或 R 平方。它表示目标变量的方差中可由模型使用的特征解释的比例。较高的值表示拟合更好。此处，整个数据集的方差或 R 平方为 0.9045，表明“调整后收盘价”中约 90.45%的变异性可由模型解释。

总而言之，该输出提供了决策树回归模型在测试集上的性能评估，包括 RMSE、均方误差以及方差或 R 平方等指标。它还比较了“调整后收盘价”特征的实际值和预测值，并提供了模型在整个数据集上的性能评估。

结果如图 2.9 – 2.12 所示。

![Image](img/image46.png)
**图 2.9** 使用决策树回归的实际值与预测值散点图（训练集、测试集和验证集）

![Image](img/image47.png)
**图 2.10** 使用随机森林回归的训练集、测试集和验证集误差密度图

![Image](img/image48.png)
**图 2.11** 使用决策树回归的训练集、测试集、验证集及整个数据集的实际值与预测值对比图

![Image](img/image49.png)
**图 2.12** 使用决策树回归的实际值与预测值直方图分布（训练集和测试集）

### 使用 K 近邻（KNN）回归进行预测

| 步骤 1 | 对**调整后收盘价**列执行 K 近邻（KNN）回归： |
| :--- | :--- |
| 1234 | #KNN 回归<br>knn_reg = KNeighborsRegressor(n_neighbors=3)<br>perform_regression(knn_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "KNN 回归", "调整后收盘价") |

K 近邻（KNN）回归涉及的步骤如下：

1.  初始化 KNN 回归模型：在此步骤中，使用期望的邻居数量初始化 KNN 回归模型。在此案例中，`n_neighbors`设置为 3。

2.  训练模型：使用训练集（`X_train`和`y_train`）训练 KNN 回归模型。在训练过程中，模型学习找到给定数据点的 k 个最近邻居，并根据它们的值预测目标变量。

3.  在验证集上进行预测：使用训练好的 KNN 回归模型在验证集（`X_val`）上进行预测。对于验证集中的每个数据点，模型从训练集中找到 k 个最近邻居，并计算它们目标变量值的平均值或加权平均值，以预测该数据点的目标值。

4.  评估模型在验证集上的性能：使用各种指标在验证集上评估 KNN 回归模型的性能。这些指标包括 RMSE（均方根误差）、均方误差以及方差或 R 平方。RMSE 衡量预测值与实际值之间的平均偏差，而均方误差代表它们之间平方差的平均值。方差或 R 平方表示目标变量的方差中可由模型解释的比例。

5.  在测试集上进行预测：然后使用训练好的 KNN 回归模型在测试集（`X_test`）上进行预测。过程与验证集类似，模型从训练集中找到 k 个最近邻居，并预测测试集中相应数据点的目标值。

6.  评估模型在测试集上的性能：使用与步骤 4 相同的指标在测试集上评估 KNN 回归模型的性能。此评估提供了模型对未见数据泛化能力的见解。

7.  计算整个数据集上的指标：最后，在整个数据集（包括训练集和测试集）上评估 KNN 回归模型的性能。在整个数据集上计算的指标包括均方误差以及方差或 R 平方。

KNN 回归的输出包括验证集和测试集的计算指标（RMSE、均方误差以及方差或 R 平方）的值。它还显示了测试集的实际和预测平均及中位数“调整后收盘价”值。此外，还提供了整个数据集上的指标，以便全面评估模型的性能。

结果如图 2.13 – 2.16 所示。

### 输出

使用 KNN 回归的 RMSE：931.0163227481979
均方误差：866791.3932235767
方差或 R 平方：0.170920886567551
实际值：平均调整后收盘价：520.4298320160857
实际值：中位数调整后收盘价：92.639999
预测值：平均调整后收盘价：1832.8997365061225
预测值：中位数调整后收盘价：1873.9771555714287
均方误差（整个数据集）：75698.1916015723
方差或 R 平方（整个数据集）：0.8844010959265525

KNN 回归的输出如下：

*   **RMSE（均方根误差）：** RMSE 值为 931.0163227481979。它代表目标变量（在此案例中为“调整后收盘价”）的预测值与实际值之间的平均偏差。较低的 RMSE 表示模型性能更好。



### 使用 AdaBoost 回归进行预测

## KNN 回归模型评估

*   均方误差：均方误差为`866791.3932235767`。它代表预测值与实际值之间平方差的平均值。它衡量预测的整体质量，值越低表示性能越好。

*   方差或 R 平方：方差或 R 平方值为`0.170920886567551`。它表示目标变量中可由 KNN 回归模型解释的方差比例。一个更接近 1 的较高值表示模型对数据的拟合度更好。

*   实际值：平均调整收盘价和中位数调整收盘价：这些是测试集中“调整收盘价”变量的实际平均值和中位数值。

*   预测值：平均调整收盘价和中位数调整收盘价：这些是 KNN 回归模型对测试集“调整收盘价”变量的预测平均值和中位数值。

*   均方误差（整个数据集）：在整个数据集上计算的均方误差为`75698.1916015723`。它代表整个数据集预测值与实际值之间平方差的平均值。

*   方差或 R 平方（整个数据集）：在整个数据集上计算的方差或 R 平方为`0.8844010959265525`。它表示整个数据集中目标变量中可由 KNN 回归模型解释的方差比例。

这些指标和数值提供了对 KNN 回归模型在预测“调整收盘价”值方面性能的评估。RMSE、均方误差以及方差或 R 平方值表明了模型的准确性和拟合优度。实际值与预测值之间的比较让我们了解模型在多大程度上捕捉到了数据中的潜在模式。

![Image](img/image50.png)
**图 2.13** 使用 KNN 回归的训练集、测试集和验证集实际值与预测值的散点图

![Image](img/image51.png)
**图 2.14** 使用 KNN 回归的训练集和测试集实际值与预测值的直方图分布

![Image](img/image52.png)
**图 2.15** 使用 KNN 回归的训练、测试、验证数据以及整个数据集的实际值与预测值

![Image](img/image53.png)
**图 2.16** 使用 KNN 回归的训练、测试和验证误差的密度分布

### AdaBoost 回归

#### 步骤 1：执行 AdaBoost 回归

对`Adj Close`列执行 AdaBoost 回归。

```python
#Adaboost regression
ada_reg = AdaBoostRegressor(random_state=100, n_estimators=200)
perform_regression(ada_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "Adaboost Regression", "Adj Close")
```

AdaBoost 回归，也称为自适应提升回归，是一种用于回归任务的机器学习算法。它是 AdaBoost 算法的一个变体，后者主要用于分类问题。AdaBoost 回归结合多个弱回归模型（通常是决策树）来创建一个强回归模型。

AdaBoost 回归背后的主要思想是在数据上迭代地训练一系列弱回归模型。在每次迭代中，算法会为那些被先前模型预测较差的实例分配更高的权重，从而强调更难预测的样本。随后的模型则被训练来专注于这些困难的实例。

以下是使用提供的代码对 AdaBoost 回归的逐步解释：

1.  初始化`AdaBoostRegressor`：使用指定的参数实例化`AdaBoostRegressor`类，包括`random_state`（用于可重复性）和`n_estimators`（要训练的弱回归模型数量）。

2.  训练弱回归模型：AdaBoost 首先在给定的训练数据（`X_train`, `y_train`）上训练一个弱回归模型。在这种情况下，训练了 200 个弱回归模型。这些弱模型通常是深度有限的决策树。

3.  调整实例权重：在每个弱模型训练完成后，根据其性能调整实例权重。被先前模型预测较差的实例被赋予更高的权重，而正确预测的实例则获得较低的权重。这种调整强调了更难预测的实例。

4.  组合弱模型：通过根据其性能为弱回归模型分配权重来组合它们。误差较低的模型在最终集成中被赋予更高的权重。这种加权确保了更准确的模型对最终预测贡献更大。

5.  进行预测：最终预测是通过聚合所有弱模型的预测，并根据它们各自的重要性进行加权得到的。每个实例的预测计算为弱模型预测的加权平均值。

6.  评估性能：使用各种指标评估 AdaBoost 回归模型的性能，包括 RMSE（均方根误差）、均方误差和方差（或 R 平方）。这些指标提供了对模型准确性和拟合优度的见解。

7.  打印结果：代码打印计算出的指标，以及平均和中位数调整收盘价的实际值和预测值。这允许对实际值和预测值进行直观比较。

输出提供了关于 AdaBoost 回归模型性能的信息，包括 RMSE、均方误差、方差（或 R 平方）以及实际值和预测值。整个数据集的均方误差和方差也被计算出来，表明了整体模型性能。

结果如图 2.17 – 2.20 所示。

### 输出

```
RMSE using Adaboost Regression: 889.6147213215022
mean square error: 791414.352391934
variance or r-squared: 0.1519024519973221
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 1893.3279763364358
PREDICTED: Median Adj Close: 1938.4212921943001
mean square error (whole dataset): 69195.61633125856
variance or r-squared (whole dataset): 0.8913807136244352
```

以下是 AdaBoost 回归输出的详细说明：

*   使用 AdaBoost 回归的 RMSE：均方根误差（RMSE）是衡量模型平均预测误差的指标。在这种情况下，RMSE 值为`889.6147213215022`。较低的 RMSE 表示更好的准确性，因为它代表了预测值与实际值之间的平均差异。

*   均方误差：均方误差（MSE）量化了预测值与实际值之间平方差的平均值。这种情况下的 MSE 值为`791414.352391934`。较低的 MSE 表示更好的准确性以及预测值与实际值之间更接近的拟合。

*   方差或 R 平方：方差或 R 平方值衡量了因变量（`Adj Close`）中可由自变量解释的方差比例。较高的 R 平方值表示模型对数据的拟合度更好。在这种情况下，方差或 R 平方值为`0.1519024519973221`，表明`Adj Close`中大约 15.19%的方差可以由自变量解释。

*   实际值：平均调整收盘价和中位数调整收盘价：这些行显示了数据集中实际的平均和中位数调整收盘价。

*   预测值：平均调整收盘价和中位数调整收盘价：这些行显示了由 AdaBoost 回归模型生成的预测平均和中位数调整收盘价。

*   均方误差（整个数据集）：此行显示了在整个数据集（包括训练、验证和测试数据）上计算的均方误差。该值`69195.61633125856`提供了模型在整个数据集上准确性的整体度量。



### 使用梯度提升回归进行预测

#### 步骤 1
对 `Adj Close` 列执行梯度提升（GB）回归。

```python
#Gradient Boosting regression
gb_reg = GradientBoostingRegressor(random_state=100)
perform_regression(gb_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "GB Regression", "Adj Close")
```

梯度提升回归，也称为梯度提升回归树（GBRT）或简称梯度提升机（GBM），是一种结合了决策树和梯度提升的强大功能来执行回归任务的机器学习算法。它是一种集成方法，其中多个决策树按顺序训练，每个后续树都试图纠正前一个树所犯的错误。

以下是梯度提升回归的逐步解释：

1.  初始化模型：梯度提升回归模型使用默认参数初始化，包括用于可重复性的 `random_state`。
2.  划分数据：数据集被划分为训练集、测试集和验证集。这允许在独立的数据上进行模型训练、评估和验证。
3.  拟合模型：梯度提升回归模型使用 `fit()` 函数在训练集上进行训练。在训练过程中，模型构建了一个由弱学习器（决策树）组成的集成，这些学习器协同工作以做出准确的预测。
4.  进行预测：使用训练好的模型，通过 `predict()` 函数对训练集、测试集和验证集进行预测。预测值代表了模型基于输入特征对目标变量（在本例中为“Adj Close”）的估计。
5.  评估模型：计算多个指标来评估梯度提升回归模型的性能。这些指标包括：
    *   RMSE（均方根误差）：它衡量残差的平均大小，提供对模型预测准确性的总体评估。值越低表示性能越好。
    *   均方误差（MSE）：它计算预测值与实际值之间平方差的平均值。它给出了预测误差大小的概念。
    *   方差或 R 平方：它衡量目标变量中可从输入特征预测的方差比例。其范围从 0 到 1，值越高表示拟合度越好。
6.  打印结果：打印计算出的指标，以及“Adj Close”平均值和中位数的实际值和预测值，以提供模型性能的摘要。
7.  在整个数据集上计算指标：模型的性能指标也在整个数据集（包括训练集、测试集和验证集的组合）上进行计算。这提供了模型在整个数据集上性能的全面评估。

输出提供了关于梯度提升回归模型性能的见解，包括 RMSE、MSE、方差或 R 平方值，以及“Adj Close”平均价格和中位数价格的实际值和预测值。

结果如图 2.21 – 2.24 所示。

**输出：**
```
RMSE using GB Regression: 860.8389547487394
mean square error: 741043.7060129022
variance or r-squared: 0.19324510870764222
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 1918.8362142166443
PREDICTED: Median Adj Close: 1962.7525460664588
mean square error (whole dataset): 64187.96346290361
variance or r-squared (whole dataset): 0.9011464894601773
```

输出提供了关于梯度提升回归模型性能的信息。让我们分解一下结果：

*   **RMSE（均方根误差）：** RMSE 值为 `860.8389547487394`。它代表预测值与实际值之间残差（预测误差）的平均大小。较低的 RMSE 值表示模型预测的准确性更高。
*   **均方误差（MSE）：** MSE 为 `741043.7060129022`。它计算预测值与实际值之间平方差的平均值。MSE 提供了预测误差大小的概念。
*   **方差或 R 平方：** 方差或 R 平方值为 `0.19324510870764222`。它衡量目标变量（在本例中为“Adj Close”）中可从输入特征预测的方差比例。较高的 R 平方值表示模型对数据的拟合度更好。
*   **实际值和预测值：** 输出还显示了“Adj Close”平均价格和中位数价格的实际值和预测值。实际值为 `520.4298320160857`（平均 Adj Close）和 `92.639999`（中位数 Adj Close）。预测值为 `1918.8362142166443`（平均 Adj Close）和 `1962.7525460664588`（中位数 Adj Close）。
*   **均方误差（整个数据集）：** 在整个数据集（包括训练集、测试集和验证集）上计算的 MSE 为 `64187.96346290361`。该指标提供了模型在整个数据集上性能的评估。
*   **方差或 R 平方（整个数据集）：** 在整个数据集上计算的方差或 R 平方值为 `0.9011464894601773`。该指标衡量模型在整个数据集上的拟合优度，表示目标变量中可由输入特征解释的方差比例。

总体而言，梯度提升回归模型的 RMSE 为 `860.83`，表明预测准确性相对较好。然而，MSE 和 R 平方值表明，在捕捉目标变量的方差方面仍有改进空间。

![Image](img/image58.png)
**图 2.21** 使用 GB 回归的实际值与预测值在训练集、测试集和验证集上的散点图

![Image](img/image59.png)
**图 2.22** 使用 GB 回归的实际值与预测值在训练集和测试集上的直方图分布

![Image](img/image60.png)
**图 2.23** 使用 GB 回归的训练集、测试集和验证集误差的密度图

![Image](img/image61.png)
**图 2.24** 使用 GB 回归的训练集、测试集、验证集数据以及整个数据集的实际值与预测值

### 使用极端梯度提升回归进行预测

#### 步骤 1
对 `Adj Close` 列执行极端梯度提升（XGB）回归：

```python
#Extreme Gradient Boosting (XGB)
xgb_reg = XGBRegressor(random_state=100)
perform_regression(xgb_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "XGB Regression", "Adj Close")
```

该代码使用极端梯度提升（XGB）算法执行回归分析。以下是代码的逐步解释：

1.  创建 `XGBRegressor` 类的一个实例，其中 `random_state` 参数设置为 `100`。这设置了用于可重复性的随机种子。



## 2. `perform_regression()` 函数使用以下参数进行调用：

*   `xgb_reg`：上一步创建的 `XGBRegressor` 模型实例。
*   `X_final`：用于回归的输入数据。
*   `y_final`：用于回归的目标变量。
*   `X_train`, `y_train`：模型的训练数据。
*   `X_test`, `y_test`：用于评估模型的测试数据。
*   `X_val`, `y_val`：用于评估模型的验证数据。
*   `"XGB Regression"`：用于打印和绘图的标签。
*   `"Adj Close"`：用于打印和绘图的特征。

## 1. `perform_regression()` 函数使用 `XGBRegressor` 模型执行回归分析并评估结果。它执行以下步骤（如前文所述）：

*   使用训练数据拟合 `XGBRegressor` 模型。
*   为训练集、测试集和验证集预测目标变量。
*   计算并打印各种评估指标，如 RMSE、MSE 和解释方差分数。
*   打印实际和预测目标变量的平均值和中位数。
*   计算并打印整个数据集的评估指标（MSE 和解释方差分数）。
*   创建散点图以可视化训练集、测试集和验证集的实际值与预测值。
*   创建密度图以可视化训练集、测试集和验证集的误差分布。
*   创建直方图以比较训练集和测试集的实际值与预测值的分布。
*   创建折线图以可视化训练集、测试集、验证集和整个数据集随时间变化的实际值和预测值。

## 1. 函数执行完成，并显示绘图。

通过使用 `XGBRegressor` 模型和提供的数据调用 `perform_regression()` 函数，您将获得回归分析结果和用于评估的各种可视化图表。结果如图 2.25 – 2.28 所示。

输出：
```
RMSE using XGB Regression: 874.9220145046507
mean square error: 765488.5314648763
variance or r-squared: 0.16173469272243735
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 1910.0614013671875
PREDICTED: Median Adj Close: 1938.2484130859375
mean square error (whole dataset): 66265.86455287854
variance or r-squared (whole dataset): 0.8979246331574632
```

代码的输出提供了关于 XGB 回归模型性能以及实际值与预测值的信息。让我们逐步分解输出：

*   `RMSE using XGB Regression`：此行显示测试集预测值与实际值之间的均方根误差（RMSE）。在本例中，RMSE 为 874.9220145046507。
*   `Mean square error`：此行显示测试集预测值与实际值之间的均方误差（MSE）。MSE 是预测值与实际值之间平均平方差的度量。在本例中，MSE 为 765488.5314648763。
*   `Variance or R-squared`：此行显示测试集预测值与实际值之间的解释方差分数或 R 平方值。R 平方值表示目标变量中可由输入特征预测的方差比例。在本例中，R 平方值为 0.16173469272243735，表明模型解释了目标变量中约 16.17% 的方差。
*   `ACTUAL: Avg. Adj Close`：此行显示数据集中 "Adj Close" 特征的平均值。
*   `ACTUAL: Median Adj Close`：此行显示数据集中 "Adj Close" 特征的中位数。
*   `PREDICTED: Avg. Adj Close`：此行显示测试集 "Adj Close" 特征的平均预测值。
*   `PREDICTED: Median Adj Close`：此行显示测试集 "Adj Close" 特征的中位数预测值。
*   `Mean square error (whole dataset)`：此行显示整个数据集预测值与实际值之间的均方误差（MSE）。这提供了模型在整个数据集上性能的总体度量。在本例中，MSE 为 66265.86455287854。
*   `Variance or R-squared (whole dataset)`：此行显示整个数据集预测值与实际值之间的解释方差分数或 R 平方值。这提供了模型捕获目标变量方差程度的总体度量。在本例中，R 平方值为 0.8979246331574632，表明模型解释了整个数据集中目标变量约 89.79% 的方差。

输出提供了对模型性能的洞察，包括测试集和整个数据集的误差度量（RMSE 和 MSE）以及解释方差（R 平方）。此外，它还比较了实际和预测目标变量的平均值和中位数，让我们了解模型在多大程度上捕获了数据的中心趋势。

![Image](img/image62.png)
**图 2.25** 使用 XGB 回归的训练集、测试集和验证集的实际值与预测值散点图

![Image](img/image63.png)
**图 2.26** 使用 XGB 回归的训练集、测试集和验证集误差的密度图

![Image](img/image64.png)
**图 2.27** 使用 XGB 回归的训练集、测试集、验证集数据和整个数据集的实际值与预测值

![Image](img/image65.png)
**图 2.28** 使用 XGB 回归的训练集和测试集实际值与预测值的直方图分布

### 使用轻量级梯度提升机回归进行预测

#### 步骤 1：对 `Adj Close` 列执行轻量级梯度提升机（LGBM）回归：

```python
#Light Gradient Boosting Machine (LGBM)
lgbm_reg = LGBMRegressor(random_state=100)
perform_regression(lgbm_reg, X_final, y_final, X_train, y_train,
                   X_test, y_test, X_val, y_val, "LGBM Regression", "Adj Close")
```

以下是代码的逐步解释：

1.  创建一个 `random_state` 为 100 的 `LGBMRegressor` 模型实例：

    ```python
    lgbm_reg = LGBMRegressor(random_state=100)
    ```

2.  调用 `perform_regression()` 函数，并传入 `LGBMRegressor` 模型、特征矩阵（`X_final`）、目标变量（`y_final`）、训练数据（`X_train`, `y_train`）、测试数据（`X_test`, `y_test`）、验证数据（`X_val`, `y_val`）、标签（`"LGBM Regression"`）和特征名称（`"Adj Close"`）：

    ```python
    perform_regression(lgbm_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "LGBM Regression", "Adj Close")
    ```

3.  在 `perform_regression()` 函数内部：

    1.  将 `LGBMRegressor` 模型拟合到训练数据：

        ```python
        model.fit(xtrain, ytrain)
        ```

    2.  为测试集、训练集和验证集生成预测：

        ```python
        predictions_test = model.predict(xtest)
        predictions_train = model.predict(xtrain)
        predictions_val = model.predict(xval)
        ```

    3.  使用标签 `"LGBM Regression"` 打印 RMSE：

        ```python
        str_label = 'RMSE using ' + label
        print(str_label + f': {np.sqrt(mean_squared_error(ytest, predictions_test))}')
        ```

    4.  打印测试集的均方误差（MSE）、方差或 R 平方：

        ```python
        print("mean square error: ", mean_squared_error(ytest, predictions_test))
        print("variance or r-squared: ", explained_variance_score(ytest, predictions_test))
        ```

    5.  打印实际和预测的 `"Adj Close"` 特征的平均值和中位数：

        ```python
        print('ACTUAL: Avg. ' + feat + f': {df[feat].mean()}')
        print('ACTUAL: Median ' + feat + f': {df[feat].median()}')
        print('PREDICTED: Avg. ' + feat + f': {predictions_test.mean()}')
        print('PREDICTED: Median ' + feat + f': {np.median(predictions_test)}')
        ```

    6.  在整个数据集上评估回归并打印 MSE 和方差或 R 平方：



all_pred = model.predict(X)
print("mean square error (whole dataset): ", mean_squared_error(y, all_pred))
print("variance or r-squared (whole dataset): ", explained_variance_score(y, all_pred))

1.  生成可视化图表：

    *   训练集、测试集和验证集的实际值与预测值的散点图。
    *   训练集、测试集和验证集误差的密度图。
    *   训练集和测试集的预测值与实际值的直方图分布。
    *   训练集、测试集、验证集和整个数据集的实际值与预测值的折线图。

结果如图 2.29 – 2.32 所示。

**输出**：
使用 LGBM 回归的 RMSE：447.3642121279353
均方误差：200134.73829284828
方差或 R 平方：0.2116898383745266
实际值：平均调整后收盘价：633.8523566135798
实际值：调整后收盘价中位数：398.5610961914063
预测值：平均调整后收盘价：1365.8111333735721
预测值：调整后收盘价中位数：1380.818913212334
均方误差（整个数据集）：16219.40307363688
方差或 R 平方（整个数据集）：0.9306120992221565

以下是输出结果的解释：

*   **使用 LGBM 回归的 RMSE：447.3642121279353**
    这是 `LGBMRegressor` 模型在测试集上的均方根误差。它衡量了预测值与实际值之间的平均偏差，值越低表示性能越好。

*   **均方误差：200134.73829284828**
    这是 `LGBMRegressor` 模型在测试集上的均方误差。它衡量了预测值与实际值之间平方差的平均值，值越低表示性能越好。

*   **方差或 R 平方：0.2116898383745266**
    这是 `LGBMRegressor` 模型在测试集上的方差或 R 平方分数。它表示目标变量中可由模型解释的方差比例。值越接近 1 表示拟合越好，值越接近 0 表示拟合越差。

*   **实际值：平均调整后收盘价：633.8523566135798**
    这是数据集中“调整后收盘价”特征的平均值。

*   **实际值：调整后收盘价中位数：398.5610961914063**
    这是数据集中“调整后收盘价”特征的中位数。

*   **预测值：平均调整后收盘价：1365.8111333735721**
    这是 `LGBMRegressor` 模型预测的“调整后收盘价”特征的平均值。

*   **预测值：调整后收盘价中位数：1380.818913212334**
    这是 `LGBMRegressor` 模型预测的“调整后收盘价”特征的中位数。

*   **均方误差（整个数据集）：16219.40307363688**
    这是 `LGBMRegressor` 模型在整个数据集（包括训练和测试数据）上的均方误差。

*   **方差或 R 平方（整个数据集）：0.9306120992221565**
    这是 `LGBMRegressor` 模型在整个数据集（包括训练和测试数据）上的方差或 R 平方分数。它表示目标变量中可由模型解释的方差比例。值越接近 1 表示拟合越好，值越接近 0 表示拟合越差。

![Image](img/image66.png)
**图 2.29** 使用 LGBM 回归的训练、测试和验证误差的密度分布

![Image](img/image67.png)
**图 2.30** 使用 LGBM 回归的训练、测试和验证集的实际值与预测值散点图

![Image](img/image68.png)
**图 2.31** 使用 LGBM 回归的训练和测试集的实际值与预测值直方图分布

![Image](img/image69.png)
**图 2.32** 使用 LGBM 回归的训练、测试、验证数据和整个数据集的实际值与预测值

### 使用 CATBOOST 回归进行预测

#### 步骤 1：对 `Adj Close` 列执行 catboost 回归：

```python
#Catboost regression
cb_reg = CatBoostRegressor(random_state=100)
perform_regression(cb_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "Catboost Regression", "Adj Close")
```

让我们逐步解析这段代码：

1.  首先，初始化一个 `CatBoostRegressor` 模型，设置 `random_state=100`。这设置了随机种子以确保结果可复现。

2.  调用 `perform_regression()` 函数，传入以下参数：
    *   `cb_reg`：初始化的 `CatBoostRegressor` 模型。
    *   `X_final` 和 `y_final`：用于训练和评估的整个数据集（特征和目标变量）。
    *   `X_train` 和 `y_train`：用于拟合模型的训练数据集。
    *   `X_test` 和 `y_test`：用于评估的测试数据集。
    *   `X_val` 和 `y_val`：用于评估的验证数据集。
    *   `"Catboost Regression"`：用于显示结果的标签。
    *   `"Adj Close"`：用于显示结果的特征名称。

3.  在 `perform_regression()` 函数内部，执行以下步骤：
    1.  使用训练数据集（`X_train` 和 `y_train`）通过 `fit` 方法训练模型。
    2.  使用 `predict` 方法对测试数据集（`X_test`）进行预测。预测值存储在 `predictions_test` 变量中。
    3.  与步骤 b 类似，也对训练数据集（`X_train`）和验证数据集（`X_val`）进行预测，以评估模型在这些数据集上的性能。预测值分别存储在 `predictions_train` 和 `predictions_val` 变量中。
    4.  打印多个指标以评估模型在测试数据集（`y_test`）上的性能：
        *   使用 Catboost 回归的 RMSE（均方根误差）：这是实际值（`y_test`）和预测值（`predictions_test`）之间的 RMSE 值。
        *   均方误差：这是实际值和预测值之间的均方误差。
        *   方差或 R 平方：这是解释方差分数，表示目标变量中可由模型解释的方差比例。

4.  打印实际值和预测值的平均值和中位数以供参考。

5.  然后，使用模型对整个数据集（`X_final`）进行预测，以评估其在整个数据集上的性能。预测值存储在 `all_pred` 变量中。

6.  与步骤 d 类似，计算整个数据集的均方误差和方差（或 R 平方）。

7.  创建多个图表以可视化结果：
    *   训练、测试和验证数据集的实际值与预测值的散点图。
    *   显示训练、测试和验证数据集误差分布的密度图。
    *   显示训练和测试数据集的预测值和实际值分布的直方图。
    *   最后，使用 `plt.show()` 显示图表。

这个过程允许你评估 `CatBoostRegressor` 模型在提供的数据集上的性能，并通过各种图表和指标可视化结果。

结果如图 2.33 – 2.36 所示。

**输出**：
使用 Catboost 回归的 RMSE：933.0099725669692
均方误差：870507.6089094166
方差或 R 平方：0.10295416163307791
实际值：平均调整后收盘价：520.4298320160857
实际值：调整后收盘价中位数：92.639999
预测值：平均调整后收盘价：1850.3619509274424
预测值：调整后收盘价中位数：1846.2331332026426
均方误差（整个数据集）：75373.16452607258
方差或 R 平方（整个数据集）：0.8841804295068345

以下是输出结果的解释：

*   **使用 Catboost 回归的 RMSE：933.0099725669692**
    这是 `CatBoostRegressor` 模型获得的实际值与预测值之间的均方根误差。它衡量了预测值与实际值之间的平均差异，值越低表示性能越好。在这种情况下，RMSE 为 933.0099725669692。



### CatBoost 回归模型评估

*   **均方误差**：这是实际值与 **CatBoostRegressor** 模型预测值之间的均方误差。它衡量了预测值与实际值之间的平均平方差。较低的值表示更好的性能。本例中的均方误差为 870507.6089094166。

*   **方差或 R-squared**：这是解释方差分数，也称为 R-squared，它表示目标变量中可由 **CatBoostRegressor** 模型解释的方差比例。较高的值（接近 1）表示模型对数据的拟合度更好。本例中，R-squared 值为 0.10295416163307791，表明模型仅解释了数据中很小一部分的方差。

*   **实际值：平均 Adj Close**：这是测试数据集中实际 Adj Close 值的平均值。

*   **实际值：中位数 Adj Close**：这是测试数据集中实际 Adj Close 值的中位数。

*   **预测值：平均 Adj Close**：这是从 **CatBoostRegressor** 模型获得的预测 Adj Close 值的平均值。

*   **预测值：中位数 Adj Close**：这是从 **CatBoostRegressor** 模型获得的预测 Adj Close 值的中位数。

*   **均方误差（整个数据集）**：这是整个数据集上实际值与 **CatBoostRegressor** 模型预测值之间的均方误差。它衡量了整个数据集上预测值与实际值之间的平均平方差。本例中，整个数据集的均方误差为 75373.16452607258。

*   **方差或 R-squared（整个数据集）**：这是整个数据集的解释方差分数（R-squared）。它表示整个数据集中目标变量可由 **CatBoostRegressor** 模型解释的方差比例。本例中，整个数据集的 R-squared 值为 0.8841804295068345，表明模型对数据的拟合度相对较好。

这些指标和数值提供了 **CatBoostRegressor** 模型在测试数据集以及整个数据集上的性能评估。实际值与预测值之间的比较有助于评估模型预测的准确性，而均方误差和 R-squared 值则提供了模型整体性能和解释能力的见解。

![Image](img/image70.png)
**图 2.33** 使用 catboost 回归的训练、测试和验证集的实际值与预测值散点图

![Image](img/image71.png)
**图 2.34** 使用 catboost 回归的训练、测试和验证误差的密度图

![Image](img/image72.png)
**图 2.35** 使用 catboost 回归的训练、测试、验证数据和整个数据集的实际值与预测值

![Image](img/image73.png)
**图 2.35** 使用 catboost 回归的训练和测试集实际值与预测值的直方图分布

### 使用支持向量回归进行预测

#### 步骤 1：对 **Adj Close** 列执行支持向量回归（SVR）

```python
# SVR regression
svm_reg = SVR()
perform_regression(svm_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "SVR Regression", "Adj Close")
```

以下是 SVR（支持向量回归）过程的逐步解释：

1.  **创建 SVR 模型**：在此步骤中，通过实例化 scikit-learn 中的 `SVR` 类来创建一个 SVR 模型。`SVR` 类是一个使用支持向量机进行回归任务的回归模型。

2.  **执行回归**：使用 SVR 模型和输入数据调用 `perform_regression` 函数。该函数负责训练模型、进行预测并评估模型性能。

3.  **训练模型**：使用训练数据（`X_train` 和 `y_train`）训练 SVR 模型。在训练过程中，SVR 模型学习输入特征（`X_train`）和目标变量（`y_train`）之间的潜在模式和关系。

4.  **进行预测**：模型训练完成后，用于对测试数据（`X_test`）进行预测。SVR 模型根据 `X_test` 中的输入特征预测目标变量值。

5.  **评估性能**：将预测值与实际值（`y_test`）进行比较，以评估 SVR 模型的性能。计算以下指标：

6.  **RMSE（均方根误差）**：它是预测值与实际值之间平均差异的度量。通过取均方差的平方根计算得出。

7.  **均方误差**：它是预测值与实际值之间的平均平方差。

8.  **方差或 R-squared**：它表示目标变量中可由 SVR 模型解释的方差比例。值越接近 1 表示拟合度越好。

9.  **打印结果**：打印计算出的指标，以及目标变量平均值和中位数的实际值和预测值。此外，还计算整个数据集的均方误差和方差（R-squared）。

这些步骤允许你训练一个 SVR 模型，进行预测，并根据 RMSE、均方误差和方差（R-squared）评估其性能。

结果如图 2.37 – 2.40 所示。

**输出**：
```
RMSE using SVR Regression: 2165.4695180558647
mean square error: 4689258.233629099
variance or r-squared: -0.3457869021612605
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 522.2111295810771
PREDICTED: Median Adj Close: 536.605862954199
mean square error (whole dataset): 481703.0722559676
variance or r-squared (whole dataset): 0.3340849849698294
```

以下是 SVR 回归输出的解释：

*   **使用 SVR 回归的 RMSE**：2165.4695180558647
    此值表示 SVR 模型预测的均方根误差（RMSE）。它表示目标变量（Adj Close）的预测值与实际值之间的平均差异。较低的 RMSE 表示模型准确性更高。

*   **均方误差**：4689258.233629099
    此值表示 SVR 模型预测的均方误差（MSE）。它是预测值与实际值之间的平均平方差。较低的 MSE 表示模型性能更好。

*   **方差或 R-squared**：-0.3457869021612605
    此值表示 SVR 模型预测的方差或 R-squared。它表示目标变量（Adj Close）中可由 SVR 模型解释的方差比例。负的 R-squared 表示模型的性能比水平线更差。这表明模型未能有效捕捉数据中的模式。

*   **实际值：平均 Adj Close**：520.4298320160857
    这是数据集中目标变量（Adj Close）的实际平均值。

*   **实际值：中位数 Adj Close**：92.639999
    这是数据集中目标变量（Adj Close）的实际中位数。

*   **预测值：平均 Adj Close**：522.2111295810771
    这是 SVR 模型预测的目标变量（Adj Close）的平均值。

*   **预测值：中位数 Adj Close**：536.605862954199
    这是 SVR 模型预测的目标变量（Adj Close）的中位数。

*   **均方误差（整个数据集）**：481703.0722559676
    此值表示在对整个数据集（包括训练和测试数据）评估 SVR 模型预测时的均方误差（MSE）。

*   **方差或 R-squared（整个数据集）**：0.3340849849698294



此值表示在 SVR 模型的预测在整个数据集上进行评估时的方差或 R 平方。它表明目标变量（`Adj Close`）中可以被 SVR 模型解释的方差比例。

总体而言，本例中的 SVR 模型似乎具有较高的误差（高 RMSE 和 MSE）和负的 R 平方，表明模型的预测与目标变量的实际值不太吻合。在整个数据集上计算的均方误差和方差（R 平方）也表明模型的性能不尽如人意。

![Image](img/image74.png)
**图 2.37** 使用 SVR 回归的训练、测试和验证误差的密度分布

![Image](img/image75.png)
**图 2.38** 使用 SVR 回归的训练、测试和验证集实际值与预测值的散点图

![Image](img/image76.png)
**图 2.39** 使用 SVR 回归的训练和测试集实际值与预测值的直方图分布

![Image](img/image77.png)
**图 2.40** 使用 SVR 回归的训练、测试、验证数据及整个数据集的实际值与预测值

### 使用多层感知器回归进行预测

#### 步骤 1
对 `Adj Close` 列执行多层感知器（MLP）回归：

```python
# MLP regression
mlp_reg = MLPRegressor(random_state=100, max_iter=1000)
perform_regression(mlp_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "MLP Regression", "Adj Close")
```

以下是 MLP 回归的逐步解释：

1.  **MLP 回归：**

    MLP 代表多层感知器，是一种常用于回归任务的人工神经网络。它由多层相互连接的节点（神经元）组成，能够学习数据中的复杂模式。

2.  `mlp_reg = MLPRegressor(random_state=100, max_iter=1000)`：

    在此步骤中，创建了一个指定参数的 `MLPRegressor` 对象。`random_state` 参数设置为 100 以确保可重复性，`max_iter` 设置为 1000，这决定了 `MLPRegressor` 在训练期间将执行的最大迭代次数。

3.  `perform_regression(mlp_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "MLP Regression", "Adj Close")`：

    使用 `MLPRegressor` 对象（`mlp_reg`）以及划分为训练、测试和验证集的数据调用 `perform_regression` 函数。该函数评估 `MLPRegressor` 模型的性能并打印结果。

4.  **使用 MLP 回归的 RMSE：**（RMSE 值）

    此值表示 MLP 回归模型预测的均方根误差（RMSE）。它表明目标变量（`Adj Close`）的预测值与实际值之间的平均差异。较低的 RMSE 表示模型的准确性更高。

5.  **均方误差：**（MSE 值）

    此值表示 MLP 回归模型预测的均方误差（MSE）。它是预测值与实际值之间平方差的平均值。较低的 MSE 表示模型的性能更好。

6.  **方差或 R 平方：**（R 平方值）

    此值表示 MLP 回归模型预测的方差或 R 平方。它表明目标变量（`Adj Close`）中可以被 MLP 回归模型解释的方差比例。较高的 R 平方值表示模型能很好地捕捉数据中的模式。

7.  **实际值：平均 Adj Close：**（`Adj Close`的实际平均值）

    这是数据集中目标变量（`Adj Close`）的实际平均值。

8.  **实际值：中位数 Adj Close：**（`Adj Close`的实际中位数）

    这是数据集中目标变量（`Adj Close`）的实际中位数。

9.  **预测值：平均 Adj Close：**（`Adj Close`的预测平均值）

    这是 MLP 回归模型预测的目标变量（`Adj Close`）的平均值。

10. **预测值：中位数 Adj Close：**（`Adj Close`的预测中位数）

    这是 MLP 回归模型预测的目标变量（`Adj Close`）的中位数。

11. **均方误差（整个数据集）：**（整个数据集上的 MSE 值）

    此值表示当 MLP 回归模型的预测在整个数据集（包括训练和测试数据）上进行评估时的均方误差（MSE）。

12. **方差或 R 平方（整个数据集）：**（整个数据集上的 R 平方值）

    此值表示当 MLP 回归模型的预测在整个数据集上进行评估时的方差或 R 平方。它表明目标变量（`Adj Close`）中可以被 MLP 回归模型解释的方差比例。

这些输出值提供了对 MLP 回归模型性能的评估，包括其准确性、误差指标以及目标变量预测值与实际值之间的关系。结果如图 2.41 – 2.44 所示。

**输出：**
```
RMSE using MLP Regression: 272.63441469519324
mean square error: 74329.52407619059
variance or r-squared: 0.8906257516334353
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 2384.4799327531423
PREDICTED: Median Adj Close: 2437.541456761096
mean square error (whole dataset): 6540.1852081809475
variance or r-squared (whole dataset): 0.9897782305169576
```

以下是对 MLP 回归模型性能的分析：

*   **使用 MLP 回归的 RMSE：** 272.63441469519324

    均方根误差（RMSE）衡量目标变量（`Adj Close`）的预测值与实际值之间的平均差异。在此情况下，RMSE 值表明，平均而言，MLP 回归模型的预测误差约为 272.63。

*   **均方误差：** 74329.52407619059

    均方误差（MSE）代表预测值与实际值之间平方差的平均值。较低的 MSE 表示更好的性能。在此情况下，MSE 值为 74329.52，表明 MLP 回归模型存在一些预测误差。

*   **方差或 R 平方：** 0.8906257516334353

    方差或 R 平方值衡量目标变量（`Adj Close`）中可以被 MLP 回归模型解释的方差比例。较高的值表示对数据的拟合度更好。此处，R 平方值为 0.8906，表明目标变量中约 89.06%的方差可以由 MLP 回归模型解释。

*   **实际值：平均 Adj Close：** 520.4298320160857

    这是数据集中目标变量（`Adj Close`）的实际平均值。

*   **实际值：中位数 Adj Close：** 92.639999

    这是数据集中目标变量（`Adj Close`）的实际中位数。

*   **预测值：平均 Adj Close：** 2384.4799327531423

    这是 MLP 回归模型预测的目标变量（`Adj Close`）的平均值。该模型预测平均 `Adj Close` 将约为 2384.48。

*   **预测值：中位数 Adj Close：** 2437.541456761096

    这是 MLP 回归模型预测的目标变量（`Adj Close`）的中位数。该模型预测中位数 `Adj Close` 将约为 2437.54。

*   **均方误差（整个数据集）：** 6540.1852081809475

    这是当 MLP 回归模型的预测在整个数据集（包括训练和测试数据）上进行评估时的均方误差（MSE）。整个数据集上的 MSE 低于测试集上的 MSE，表明模型在训练数据上的表现优于在未见数据上的表现。

*   **方差或 R 平方（整个数据集）：** 0.9897782305169576



这是在 MLP 回归模型的预测在整个数据集上进行评估时的方差或 R 平方值。高达 0.9898 的 R 平方值表明，MLP 回归模型能够很好地捕捉数据中的模式，并且可以解释目标变量中很大一部分的方差。总体而言，MLP 回归模型表现出相对较好的性能，具有较低的 RMSE 和较高的 R 平方值。然而，值得注意的是，该模型似乎高估了平均和中位数的 Adj Close 值，因为预测值明显高于实际值。这表明模型的预测存在一些偏差。此外，整个数据集上的 MSE 高于测试集，这表明可能存在过拟合，即模型在训练数据上的表现优于在未见过的数据上的表现。

### 使用 LASSO 回归进行预测

#### 步骤 1：对`Adj Close`列执行 Lasso 回归

```python
# Lasso regression
lasso_reg = LassoCV(n_alphas=1000, max_iter=3000, random_state=0)
perform_regression(lasso_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "Lasso Regression", "Adj Close")
```

以下是 Lasso 回归过程的逐步解释：

1.  Lasso 回归是一种线性回归技术，通过在损失函数中添加一个惩罚项来进行正则化。惩罚项是系数向量的 L1 范数，乘以一个超参数 alpha。

2.  在代码中，我们首先创建一个名为`lasso_reg`的`LassoCV`对象，它使用交叉验证来确定 alpha 的最优值。

3.  然后，使用`lasso_reg`对象和其他输入数据调用`perform_regression()`函数。该函数执行回归任务并评估模型的性能。

4.  使用 Lasso 回归的 RMSE：该值表示目标变量（`Adj Close`）的预测值与实际值之间的均方根误差（RMSE）。它衡量预测值与实际值之间的平均差异，值越低表示性能越好。

5.  均方误差：该值表示预测值与实际值之间的均方误差（MSE）。它衡量预测值与实际值之间的平均平方差，值越低表示性能越好。

6.  方差或 R 平方：该值表示决定系数（R 平方），它衡量 Lasso 回归模型可以解释的目标变量（`Adj Close`）方差的比例。值越高表示对数据的拟合越好。

7.  实际值：平均 Adj Close：这是数据集中目标变量（`Adj Close`）的实际平均值。

8.  实际值：中位数 Adj Close：这是数据集中目标变量（`Adj Close`）的实际中位数。

9.  预测值：平均 Adj Close：这是 Lasso 回归模型预测的目标变量（`Adj Close`）的平均值。

10.  预测值：中位数 Adj Close：这是 Lasso 回归模型预测的目标变量（`Adj Close`）的中位数。

11.  均方误差（整个数据集）：该值表示当 Lasso 回归模型的预测在整个数据集（包括训练和测试数据）上进行评估时的均方误差（MSE）。

12.  方差或 R 平方（整个数据集）：该值表示当 Lasso 回归模型的预测在整个数据集上进行评估时的决定系数（R 平方）。

输出提供了这些值，使您能够从预测准确性和拟合优度方面评估 Lasso 回归模型的性能。结果如图 2.45 – 2.48 所示。

**输出：**
```
RMSE using Lasso Regression: 54.303112665786266
mean square error: 2948.828045193077
variance or r-squared: 0.9930616359089443
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 2547.1346443046236
PREDICTED: Median Adj Close: 2484.110173143274
mean square error (whole dataset): 360.6987661612364
variance or r-squared (whole dataset): 0.9994175503335508
```

以下是 Lasso 回归输出的逐步解释和分析：

*   使用 Lasso 回归的 RMSE：均方根误差（RMSE）衡量目标变量（`Adj Close`）的预测值与实际值之间的平均差异。在这种情况下，RMSE 为 54.303，这意味着平均而言，Lasso 回归模型的预测与实际值相差约 54.303。RMSE 值越低表示性能越好。

*   均方误差：均方误差（MSE）是衡量预测值与实际值之间平均平方差的另一个指标。在这种情况下，MSE 为 2948.828，代表目标变量预测值与实际值之间的平均平方差。MSE 值越小表示模型性能越好。

*   方差或 R 平方：决定系数，也称为 R 平方，衡量 Lasso 回归模型可以解释的目标变量（`Adj Close`）方差的比例。在这种情况下，R 平方值为 0.993，表明目标变量中约 99.3%的方差可由 Lasso 回归模型解释。R 平方值越高表示对数据的拟合越好。

*   实际值：平均 Adj Close：这是数据集中目标变量（`Adj Close`）的实际平均值。

*   实际值：中位数 Adj Close：这是数据集中目标变量（`Adj Close`）的实际中位数。

*   预测值：平均 Adj Close：这是 Lasso 回归模型预测的目标变量（`Adj Close`）的平均值。

*   预测值：中位数 Adj Close：这是 Lasso 回归模型预测的目标变量（`Adj Close`）的中位数。

*   均方误差（整个数据集）：该值表示当 Lasso 回归模型的预测在整个数据集（包括训练和测试数据）上进行评估时的均方误差（MSE）。

*   方差或 R 平方（整个数据集）：该值表示当 Lasso 回归模型的预测在整个数据集上进行评估时的决定系数（R 平方）。

总体而言，Lasso 回归模型似乎表现良好。RMSE 和 MSE 值相对较低，表明预测准确性良好。较高的 R 平方值表明模型解释了目标变量中很大一部分的方差。平均和中位数 Adj Close 的预测值似乎也与实际值相当接近。此外，当在整个数据集上进行评估时，该模型继续表现出良好的性能，具有较低的 MSE 和较高的 R 平方值。

![Image](img/image78.png)
**图 2.45** 使用 Lasso 回归的训练集、测试集和验证集的实际值与预测值散点图

![Image](img/image79.png)
**图 2.46** 使用 Lasso 回归的训练集、测试集和验证集误差的密度图

![Image](img/image80.png)
**图 2.47** 使用 Lasso 回归的训练、测试、验证数据以及整个数据集的实际值与预测值

![Image](img/image81.png)
**图 2.48** 使用 Lasso 回归的训练集和测试集实际值与预测值的直方图分布

### 使用 RIDGE 回归进行预测

#### 步骤 1：对`Adj Close`列执行 Ridge 回归

```python
# Ridge regression
ridge_reg = RidgeCV(gcv_mode='auto')
perform_regression(ridge_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val, "Ridge Regression", "Adj Close")
```

以下是 Ridge 回归过程及其相应输出的逐步解释：



### 岭回归模型评估

1.  岭回归是一种带有正则化项的线性回归模型，有助于防止过拟合。此处使用了`RidgeCV`，它执行岭回归并内置交叉验证，以确定最优的正则化参数。

2.  调用`perform_regression`函数时，传入了`ridge_reg`模型、`X_final`（特征数据集）、`y_final`（目标变量）、`X_train`、`y_train`（训练数据）、`X_test`、`y_test`（测试数据）、`X_val`、`y_val`（验证数据）、`"Ridge Regression"`（模型名称）以及`"Adj Close"`（目标变量名称）。

3.  输出包含多个指标和值：

    *   **使用岭回归的 RMSE：** 均方根误差（RMSE）衡量目标变量（`Adj Close`）的预测值与实际值之间的平均差异。此处报告的 RMSE 为一个单一数值。
    *   **均方误差：** 均方误差（MSE）代表目标变量预测值与实际值之间平方差的平均值。该值表示模型的整体性能，值越低表示拟合效果越好。
    *   **方差或 R 平方：** 决定系数，也称为 R 平方，衡量岭回归模型能够解释的目标变量（`Adj Close`）方差的比例。值越高表示对数据的拟合效果越好。
    *   **实际值：平均调整收盘价：** 这是数据集中目标变量（`Adj Close`）的实际平均值。
    *   **实际值：中位数调整收盘价：** 这是数据集中目标变量（`Adj Close`）的实际中位数。
    *   **预测值：平均调整收盘价：** 这是岭回归模型预测的目标变量（`Adj Close`）的平均值。
    *   **预测值：中位数调整收盘价：** 这是岭回归模型预测的目标变量（`Adj Close`）的中位数。
    *   **均方误差（整个数据集）：** 该值表示在对整个数据集（包括训练和测试数据）评估岭回归模型预测时的均方误差（MSE）。
    *   **方差或 R 平方（整个数据集）：** 该值表示在对整个数据集评估岭回归模型预测时的决定系数（R 平方）。

4.  输出提供了对岭回归模型性能的评估，包括预测的准确性（RMSE）、拟合优度（MSE 和 R 平方）以及实际值与预测值之间的比较。整个数据集的均方误差和方差或 R 平方值表明了模型对未见数据的泛化能力。

总体而言，输出评估了岭回归模型基于给定特征预测目标变量的能力。它允许对模型的准确性、拟合度和泛化性能进行评估。结果如图 2.49 – 2.52 所示。

**输出：**
```
RMSE using Ridge Regression: 50.40933792667383
mean square error: 2541.1013502055966
variance or r-squared: 0.9939721690558871
ACTUAL: Avg. Adj Close: 520.4298320160857
ACTUAL: Median Adj Close: 92.639999
PREDICTED: Avg. Adj Close: 2550.0304993100813
PREDICTED: Median Adj Close: 2492.8376834695405
mean square error (whole dataset): 315.7283609167274
variance or r-squared (whole dataset): 0.9994899138419426
```

以下是逐步分析：

*   **使用岭回归的 RMSE：** 均方根误差（RMSE）衡量目标变量（`Adj Close`）的预测值与实际值之间的平均差异。此处报告的 RMSE 为`50.40933792667383`，表明平均而言，预测值与实际值的偏差约为 50.41。
*   **均方误差：** 均方误差（MSE）代表目标变量预测值与实际值之间平方差的平均值。报告的值为`2541.1013502055966`，这表示模型的整体性能。较低的 MSE 表明模型对数据的拟合效果更好。
*   **方差或 R 平方：** 决定系数，也称为 R 平方，衡量岭回归模型能够解释的目标变量（`Adj Close`）方差的比例。报告的值为`0.9939721690558871`，表明目标变量中约 99.4%的变异性可以由该模型解释。较高的 R 平方值表示对数据的拟合效果更好。
*   **实际值：平均调整收盘价：** 这是数据集中目标变量（`Adj Close`）的实际平均值。报告的值为`520.4298320160857`。
*   **实际值：中位数调整收盘价：** 这是数据集中目标变量（`Adj Close`）的实际中位数。报告的值为`92.639999`。
*   **预测值：平均调整收盘价：** 这是岭回归模型预测的目标变量（`Adj Close`）的平均值。报告的值为`2550.0304993100813`。
*   **预测值：中位数调整收盘价：** 这是岭回归模型预测的目标变量（`Adj Close`）的中位数。报告的值为`2492.8376834695405`。
*   **均方误差（整个数据集）：** 该值表示在对整个数据集（包括训练和测试数据）评估岭回归模型预测时的均方误差（MSE）。报告的值为`315.7283609167274`。
*   **方差或 R 平方（整个数据集）：** 该值表示在对整个数据集评估岭回归模型预测时的决定系数（R 平方）。报告的值为`0.9994899138419426`。

总体而言，输出表明岭回归模型在预测目标变量（`Adj Close`）方面表现良好。RMSE 和 MSE 值相对较低，表明模型对数据的拟合效果良好。较高的 R 平方值表明模型解释了目标变量中很大一部分的变异性。实际值与预测值之间的比较进一步证实了模型的准确性。

![Image](img/image82.png)
**图 2.49** 使用岭回归的训练集、测试集和验证集实际值与预测值的散点图

![Image](img/image83.png)
**图 2.50** 使用岭回归的训练集、测试集和验证集误差的密度图

![Image](img/image84.png)
**图 2.51** 使用岭回归的训练集、测试集、验证数据以及整个数据集的实际值与预测值

![Image](img/image85.png)
**图 2.52** 使用岭回归的训练集和测试集实际值与预测值的直方图分布

## 使用机器学习预测股票日收益率

### 描述

日收益率是指资产或投资的价值从一个交易日到下一个交易日的百分比变化。它是衡量资产在单个交易日内的表现的指标，并提供了投资者在该期间内所经历的收益或损失的信息。

要计算资产的日收益率，可以使用以下公式：
```
Daily Return = (Current Price - Previous Price) / Previous Price * 100
```
其中，“Current Price”指资产在当前交易日的收盘价，“Previous Price”指资产在前一个交易日的收盘价。

结果通常以百分比表示，代表资产价值相对于前一天的百分比变化。正的日收益率表示资产价值增加，而负的日收益率表示资产价值减少。

日收益率是金融和投资分析中常用的衡量标准，因为它允许投资者跟踪和评估其投资的日常表现。它提供了有关资产波动性和潜在风险的信息，以及对市场整体趋势和方向的见解。

### 数据拆分与归一化



# 数据拆分与标准化

| 步骤 1 | 计算每日收益率，设置目标列，检查因技术指标产生的空值，用均值填充每列中的每个空值，使用 SMOTE 对数据进行重采样，并将数据拆分为训练集和测试集。 |

```python
X = pd.read_csv(curr_path+"/Amazon.csv")
X['Date'] = pd.to_datetime(X['Date'])
#Sets date column as index
X = X.set_index("Date")
X['SMA'] = SMA_CLOSE
X['Upper_band'] = upper_band
X['Lower_band'] = lower_band
X['DIF'] = DIF
X['MACD'] = MACD
X['RSI'] = RSI
X['STDEV'] = STDEV
X['Open_Close']=Open_Close
X['High_Low']=High_Low
#Computes daily returns
X["daily_returns"] = compute_daily_returns(X["Adj Close"])
#Checks null values because of technical indicators
print(X.isnull().sum().to_string())
print('Total number of null values: ', X.isnull().sum().sum())
#Fills each null value in every column with mean value
cols = list(X.columns)
for n in cols:
    X[n].fillna(X[n].mean(),inplace = True)
#Checks again null values
print(X.isnull().sum().to_string())
#Reads columns
print("Data Columns --> ", list(X.columns))
print(X.head(10).to_string())
#Sets target column
y=X["daily_returns"]
y = np.array([1  if i>0  else  0  for i in y])
#Drops irrelevant column
X = X.drop(["daily_returns"], axis =1)
#print(y.head(10).to_string())
#Resamples data using SMOTE
sm = SMOTE(random_state=2022)
X,y = sm.fit_resample(X, y)
#Splits the data into train and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 2021, stratify=y)
print(X_train.shape)
print(y_train.shape)
print(X_test.shape)
print(y_test.shape)
```

以下是每个步骤的详细解释：

1.  使用 Pandas 从"Amazon.csv"文件读取数据并赋值给变量`X`：

    ```python
    X = pd.read_csv(curr_path+"/Amazon.csv")
    ```

    此步骤使用`pd.read_csv()`函数从 CSV 文件读取数据，并将其存储在名为`X`的 DataFrame 中。

2.  使用`pd.to_datetime`将`X`的"Date"列转换为日期时间格式：

    ```python
    X['Date'] = pd.to_datetime(X['Date'])
    ```

    此步骤将 DataFrame `X`的"Date"列转换为日期时间格式，这对于基于时间的分析非常有用。

3.  使用`set_index`将"Date"列设置为 DataFrame 的索引：

    ```python
    X = X.set_index("Date")
    ```

    此步骤将"Date"列设置为 DataFrame `X`的索引，从而便于基于时间的索引和分析。

4.  将各种技术指标（`SMA_CLOSE`、`upper_band`、`lower_band`、`DIF`、`MACD`、`RSI`、`STDEV`、`Open_Close`、`High_Low`）作为新列添加到`X`中：

    ```python
    X['SMA'] = SMA_CLOSE
    X['Upper_band'] = upper_band
    X['Lower_band'] = lower_band
    X['DIF'] = DIF
    X['MACD'] = MACD
    X['RSI'] = RSI
    X['STDEV'] = STDEV
    X['Open_Close'] = Open_Close
    X['High_Low'] = High_Low
    ```

    此步骤将包含各种技术指标值的列添加到 DataFrame `X`中，例如简单移动平均线（SMA）、上轨（Upper Band）、下轨（Lower Band）、差值（DIF）、移动平均收敛发散指标（MACD）、相对强弱指数（RSI）、标准差（STDEV）、开盘-收盘价差（`Open_Close`）和最高-最低价差（`High_Low`）。

5.  计算"Adj Close"列的每日收益率，并将其作为名为"daily_returns"的新列添加到`X`中：

    ```python
    X["daily_returns"] = compute_daily_returns(X["Adj Close"])
    ```

    此步骤调用一个名为`compute_daily_returns()`的函数（在第 1 章中定义）来计算"Adj Close"列的每日收益率，并将结果作为名为"daily_returns"的新列添加到 DataFrame `X`中。

6.  检查`X`中的空值并打印每列的空值计数：

    ```python
    print(X.isnull().sum().to_string())
    ```

    此步骤使用`X.isnull().sum()`检查 DataFrame `X`每列中的空值，并打印每列的空值计数。

7.  打印`X`中的空值总数：

    ```python
    print('Total number of null values: ', X.isnull().sum().sum())
    ```

    此步骤通过对上一步的空值计数求和来计算 DataFrame `X`中的空值总数，并打印结果。

8.  使用 for 循环用每列的均值填充`X`中每列的每个空值：

    ```python
    cols = list(X.columns)
    for n in cols:
        X[n].fillna(X[n].mean(), inplace=True)
    ```

    此步骤创建一个名为`cols`的列名列表，并遍历每一列。对于每一列，它使用`fillna()`函数用该列的均值填充空值。

9.  再次检查`X`中的空值并打印每列的空值计数：

    ```python
    print(X.isnull().sum().to_string())
    ```

    此步骤在空值被填充后，再次检查 DataFrame `X`每列中的空值，并打印每列的空值计数。

10. 打印`X`的列名：

    ```python
    print("Data Columns --> ", list(X.columns))
    ```

    此步骤使用`X.columns`获取 DataFrame `X`的列名，并以列表形式打印它们。

11. 打印`X`的前 10 行：

    ```python
    print(X.head(10).to_string())
    ```

    此步骤使用`X.head(10)`获取 DataFrame `X`的前 10 行，并以格式化字符串形式打印它们。

12. 将目标列设置为`X`中的"daily_returns"列，并将值转换为二元标签：如果值大于 0 则为 1，否则为 0。将修改后的值赋给变量`y`：

    ```python
    y = X["daily_returns"]
    y = np.array([1 if i > 0 else 0 for i in y])
    ```

    此步骤将`X`中"daily_returns"列的值赋给变量`y`。然后，它使用列表推导式创建一个新的 NumPy 数组`y`，其中每个值都被转换为二元标签：如果值大于 0（表示正收益）则为 1，否则为 0。

13. 从`X`中删除"daily_returns"列，因为它不再需要：

    ```python
    X = X.drop(["daily_returns"], axis=1)
    ```

    此步骤使用`drop()`函数并指定列名和轴，从 DataFrame `X`中移除"daily_returns"列。

14. 使用 SMOTE（合成少数类过采样技术）对数据进行重采样，以解决类别不平衡问题。该技术为少数类（在本例中为正的日收益率）创建合成样本以平衡数据。将重采样后的数据赋回`X`和`y`：

    ```python
    sm = SMOTE(random_state=2022)
    X, y = sm.fit_resample(X, y)
    ```

    此步骤初始化一个随机状态为 2022 的`SMOTE`类实例。然后，它对数据应用 SMOTE 重采样技术，从而得到平衡的类别。重采样后的数据被赋回`X`和`y`。

15. 使用`train_test_split`将数据拆分为训练集和测试集。训练集将包含 80%的数据，而测试集将包含剩余的 20%。`stratify`参数确保类别分布在训练集和测试集中得以保留：

    ```python
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=2021, stratify=y)
    ```

    此步骤使用`train_test_split()`函数将重采样后的数据`X`和`y`拆分为训练集和测试集。测试集将占数据的 20%（`test_size=0.2`），随机状态设置为 2021 以确保可重复性。`stratify`参数确保`y`中的类别分布在训练-测试拆分中得以保留。

16. 打印训练集和测试集的形状以检查维度：

    ```python
    print(X_train.shape)
    print(y_train.shape)
    print(X_test.shape)
    ```

| 步骤 2 | 使用鲁棒缩放器、最小最大缩放器和标准缩放器对数据进行标准化： |



# 数据标准化与辅助函数定义

### 数据标准化

该代码使用三种不同的缩放器执行数据标准化：`RobustScaler`、`MinMaxScaler` 和 `StandardScaler`。以下是每个步骤的解释：

#### 1. 使用 RobustScaler 标准化数据

```python
rob_scaler = RobustScaler()
X_train_rob = X_train.copy()
X_test_rob = X_test.copy()
y_train_rob = y_train.copy()
y_test_rob = y_test.copy()
X_train_rob = rob_scaler.fit_transform(X_train_rob)
X_test_rob = rob_scaler.transform(X_test_rob)
```

*   创建 `RobustScaler` 类的实例。
*   创建原始训练集和测试集（`X_train`、`X_test`、`y_train`、`y_test`）的副本。
*   对训练集（`X_train_rob`）应用 `RobustScaler` 的 `fit_transform()` 方法，以计算缩放参数并转换数据。
*   对测试集（`X_test_rob`）应用 `RobustScaler` 的 `transform` 方法，使用从训练集学习到的参数来缩放测试数据。

`RobustScaler` 是一种使用对异常值具有鲁棒性的统计量来缩放特征的缩放器。它通过减去中位数来中心化数据，并通过除以四分位距（IQR）来缩放数据。

#### 2. 使用 MinMaxScaler 标准化数据

```python
X_train_norm = X_train.copy()
X_test_norm = X_test.copy()
y_train_norm = y_train.copy()
y_test_norm = y_test.copy()
norm = MinMaxScaler()
X_train_norm = norm.fit_transform(X_train_norm)
X_test_norm = norm.transform(X_test_norm)
```

*   创建原始训练集和测试集（`X_train`、`X_test`、`y_train`、`y_test`）的副本。
*   创建 `MinMaxScaler` 类的实例。
*   对训练集（`X_train_norm`）应用 `MinMaxScaler` 的 `fit_transform()` 方法，以计算缩放参数并转换数据。
*   对测试集（`X_test_norm`）应用 `MinMaxScaler` 的 `transform` 方法，使用从训练集学习到的参数来缩放测试数据。

`MinMaxScaler` 通过减去最小值并除以范围（最大值减最小值）将数据缩放到固定范围，通常在 0 和 1 之间。

#### 3. 使用 StandardScaler 标准化数据

```python
X_train_stand = X_train.copy()
X_test_stand = X_test.copy()
y_train_stand = y_train.copy()
y_test_stand = y_test.copy()
std_scaler = StandardScaler()
X_train_stand = std_scaler.fit_transform(X_train_stand)
X_test_stand = std_scaler.transform(X_test_stand)
```

*   创建原始训练集和测试集（`X_train`、`X_test`、`y_train`、`y_test`）的副本。
*   创建 `StandardScaler` 类的实例。
*   对训练集（`X_train_stand`）应用 `StandardScaler` 的 `fit_transform()` 方法，以计算缩放参数并转换数据。
*   对测试集（`X_test_stand`）应用 `StandardScaler` 的 `transform` 方法，使用从训练集学习到的参数来缩放测试数据。

`StandardScaler` 通过减去均值并除以标准差，将数据缩放为零均值和单位方差。

完成这些步骤后，你将得到三组标准化数据（`X_train_rob`、`X_test_rob` 用于 `RobustScaler`，`X_train_norm`、`X_test_norm` 用于 `MinMaxScaler`，以及 `X_train_stand`、`X_test_stand` 用于 `StandardScaler`）。

### 定义辅助函数

#### 步骤 1：定义 `plot_learning_curve()` 方法

定义 `plot_learning_curve()` 方法，用于绘制某个分类器的学习曲线、可扩展性和性能。

```python
def plot_learning_curve(estimator, name, X, y, axes=None, ylim=None, cv=None, n_jobs=None, train_sizes=np.linspace(.1, 1.0, 5), fc=""):
    if axes is None:
        _, axes = plt.subplots(1, 3, figsize=(20, 5))
    axes[0].set_title(name + " with " + fc)
    if ylim is not None:
        axes[0].set_ylim(*ylim)
    axes[0].set_xlabel("Training examples")
    axes[0].set_ylabel("Score")
    train_sizes, train_scores, test_scores, fit_times, _ = learning_curve(estimator, X, y, cv=cv, n_jobs=n_jobs,
                                                                           train_sizes=train_sizes,
                                                                           return_times=True)
    train_scores_mean = np.mean(train_scores, axis=1)
    train_scores_std = np.std(train_scores, axis=1)
    test_scores_mean = np.mean(test_scores, axis=1)
    test_scores_std = np.std(test_scores, axis=1)
    fit_times_mean = np.mean(fit_times, axis=1)
    fit_times_std = np.std(fit_times, axis=1)
    # Plot learning curve
    axes[0].grid()
    axes[0].fill_between(train_sizes,
                         train_scores_mean - train_scores_std,
                         train_scores_mean + train_scores_std,
                         alpha=0.1, color="r")
    axes[0].fill_between(train_sizes,
                         test_scores_mean - test_scores_std,
                         test_scores_mean + test_scores_std,
                         alpha=0.1, color="g")
    axes[0].plot(train_sizes, train_scores_mean, 'o-',
                 color="r", label="Training score")
    axes[0].plot(train_sizes, test_scores_mean, 'o-',
                 color="g", label="Cross-validation score")
    axes[0].legend(loc="best")
    # Plot n_samples vs fit_times
    axes[1].grid()
    axes[1].plot(train_sizes, fit_times_mean, 'o-')
    axes[1].fill_between(train_sizes,
                         fit_times_mean - fit_times_std,
                         fit_times_mean + fit_times_std,
                         alpha=0.1)
    axes[1].set_xlabel("Training examples")
    axes[1].set_ylabel("fit_times")
    axes[1].set_title("Scalability of the model :" + name + " with " + fc)
    # Plot fit_time vs score
    axes[2].grid()
    axes[2].plot(fit_times_mean, test_scores_mean, 'o-')
    axes[2].fill_between(fit_times_mean,
                         test_scores_mean - test_scores_std,
                         test_scores_mean + test_scores_std,
                         alpha=0.1)
    axes[2].set_xlabel("fit_times")
    axes[2].set_ylabel("Score")
    axes[2].set_title("Performance of the model: " + name + " with " + fc)
    return plt
```

该函数用于可视化机器学习模型的学习曲线、可扩展性和性能。以下是函数的详细说明：

##### 参数

*   `estimator`：要评估的机器学习模型。
*   `name`：模型的名称。
*   `X`：输入特征。
*   `y`：目标变量。
*   `axes`：可选参数，用于指定绘图的子图坐标轴。
*   `ylim`：可选参数，用于设置分数图的 y 轴限制。
*   `cv`：可选参数，用于交叉验证策略。
*   `n_jobs`：可选参数，用于并行运行的任务数。
*   `train_sizes`：可选参数，用于指定绘制学习曲线的训练集大小。
*   `fc`：可选参数，用于指定关于模型的附加信息（例如，特征配置）。

##### 创建子图

如果 `axes` 为 `None`，函数将使用 `plt.subplots(1, 3, figsize=(20, 5))` 创建三个子图，并将其赋值给变量 `axes`。子图的图形尺寸为宽度 20 单位，高度 5 单位。

##### 设置标题和标签

*   函数将第一个子图（学习曲线图）的标题设置为 `name + " with " + fc`。
*   如果 `ylim` 不为 `None`，函数将使用 `axes[0].set_ylim(*ylim)` 设置第一个子图的 y 轴限制。
*   函数将第一个子图的 x 标签设置为 `"Training examples"`，y 标签设置为 `"Score"`。

##### 计算学习曲线指标

*   函数使用 `learning_curve()` 函数计算学习曲线指标，包括不同训练集大小（`train_sizes`）下的训练分数、测试分数、拟合时间等。
*   计算出的指标存储在 `train_sizes`、`train_scores`、`test_scores`、`fit_times` 等变量中。




#### 1. 绘制学习曲线

*   该函数通过使用 `fill_between()` 填充平均训练分数加减标准差与平均测试分数加减标准差之间的区域来绘制学习曲线。

*   它使用 `plot` 绘制平均训练分数和平均测试分数作为训练集大小的函数。

*   使用 `legend(loc="best")` 将图例添加到图中。

#### 2. 绘制可扩展性

*   该函数使用 `plot` 绘制训练集大小与模型拟合时间的关系图。

*   它使用 `fill_between()` 填充平均拟合时间加减标准差之间的区域。

*   x 轴标签设置为“训练样本数”，y 轴标签设置为“拟合时间”。

#### 3. 绘制性能

*   该函数使用 `plot` 绘制平均拟合时间与平均测试分数的关系图。

*   它使用 `fill_between` 填充平均测试分数加减标准差之间的区域。

*   x 轴标签设置为“拟合时间”，y 轴标签设置为“分数”。

#### 4. 返回绘图

该函数使用 `plt` 返回生成的绘图。总体而言，此函数提供了一种便捷的方式来可视化机器学习模型在不同训练集大小下的学习曲线、可扩展性和性能，以及关于模型的附加信息。

#### 步骤 2：定义 `plot_real_pred_val()` 和 `plot_cm()`

定义 `plot_real_pred_val()` 以绘制真实值与预测值的关系图，定义 `plot_cm()` 方法以绘制混淆矩阵：

```python
def plot_real_pred_val(Y_test, ypred, name, fc, ax):
    acc = accuracy_score(Y_test, ypred)
    ax.scatter(range(len(ypred)), ypred, color="blue", lw=5, label="Predicted")
    ax.scatter(range(len(Y_test)), Y_test, color="red", label="Actual")
    ax.set_title("Predicted Values vs True Values of " + name + " with " + fc, fontsize=30)
    ax.set_xlabel("Accuracy: " + str(round((acc*100), 3)) + "%", fontsize=20)
    ax.set_ylabel("Daily Returns", fontsize=20)
    ax.legend(fontsize=20)
    ax.grid(True, alpha=0.75, lw=1, ls='-.')
    ax.yaxis.set_ticklabels(["", "Negative Daily Returns", "", "", "", "", "Positive Daily Returns"])
    #plt.show()

def plot_cm(Y_test, ypred, name, fc, ax):
    cm = confusion_matrix(Y_test, ypred)
    sns.heatmap(cm, annot=True, linewidth=0.7, linecolor='red', fmt='g', cmap="Greens", ax=ax)
    ax.set_title(name + ' Confusion Matrix ' + "with " + fc)
    ax.set_xlabel('Y predict')
    ax.set_ylabel('Y test')
    ax.xaxis.set_ticklabels(["Negative Daily Returns", "Positive Daily Returns"])
    ax.yaxis.set_ticklabels(["Negative Daily Returns", "Positive Daily Returns"])
    #plt.show()
    return cm
```

以下是每个函数的说明：

##### `plot_real_pred_val()` 函数

参数：

*   `Y_test`：测试集中目标变量的真实值。
*   `ypred`：目标变量的预测值。
*   `name`：模型的名称。
*   `fc`：关于模型的附加信息（例如，特征配置）。
*   `ax`：绘图的子图坐标轴。

1.  该函数通过使用 `accuracy_score()` 比较真实值（`Y_test`）和预测值（`ypred`）来计算准确率分数。
2.  它创建一个散点图，在子图（`ax`）上将预测值（`ypred`）可视化为蓝色点，将真实值（`Y_test`）可视化为红色点。
3.  图的标题设置为“Predicted Values vs True Values of ” + `name` + “ with ” + `fc`。
4.  x 轴标签设置为“Accuracy: ” + 四舍五入后的准确率百分比形式。
5.  y 轴标签设置为“Daily Returns”。
6.  图例被添加到图中。
7.  网格线显示在图上。
8.  y 轴刻度标签被设置为显示负日收益和正日收益的描述性标签。

##### `plot_cm()` 函数

参数：

*   `Y_test`：测试集中目标变量的真实值。
*   `ypred`：目标变量的预测值。
*   `name`：模型的名称。
*   `fc`：关于模型的附加信息（例如，特征配置）。
*   `ax`：绘图的子图坐标轴。

1.  该函数通过使用 `confusion_matrix()` 比较真实值（`Y_test`）和预测值（`ypred`）来计算混淆矩阵。
2.  它使用 `sns.heatmap` 创建一个热力图，在子图（`ax`）上可视化混淆矩阵（`cm`）。
3.  热力图将混淆矩阵的值显示为注释。
4.  图的标题设置为 `name` + ' Confusion Matrix ' + “with ” + `fc`。
5.  x 轴标签设置为“Y predict”，代表预测值。
6.  y 轴标签设置为“Y test”，代表真实值。
7.  x 轴和 y 轴的刻度标签被设置为显示负日收益和正日收益的描述性标签。

两个函数都返回在 `plot_cm()` 函数中计算的混淆矩阵（`cm`）。这些函数提供了一种便捷的方式来可视化模型的预测值和真实值，以及混淆矩阵，以评估模型的性能。

#### 步骤 3：定义 `plot_decision_boundary()` 和 `plot_roc()`

定义 `plot_decision_boundary()` 方法以绘制两个选定特征的决策边界，定义 `plot_roc()` 方法以绘制模型的 ROC 曲线：

```python
def plot_decision_boundary(model, xtest, ytest, name, fc, ax):
    #Trains model with two features
    model.fit(xtest, ytest)
    plot_decision_regions(np.array(xtest), np.array(ytest), clf=model, legend=2, ax=ax)
    ax.set_title("Decision boundary for " + name + " (Test) " + "with " + fc)
    ax.set_xlabel('Open_Close')
    ax.set_ylabel('High_Low')
    plt.show()

#Plots ROC
def plot_roc(model, X_test, y_test, name, fc, ax):
    Y_pred_prob = model.predict_proba(X_test)
    Y_pred_prob = Y_pred_prob[:, 1]
    fpr, tpr, thresholds = roc_curve(y_test, Y_pred_prob)
    ax.plot([0,1], [0,1], color='navy', lw=5, linestyle='--')
    ax.plot(fpr, tpr, label='ANN')
    ax.set_xlabel('False Positive Rate')
    ax.set_ylabel('True Positive Rate')
    ax.set_title('ROC Curve of ' + name + " with " + fc)
    plt.grid(True)
    #plt.show()

#Chooses two features for decision boundary
X_feature = X.iloc[:, 13:14]
X_train_feat, X_test_feat, y_train_feat, y_test_feat = train_test_split(X_feature, y, test_size=0.3, random_state=2021, stratify=y)
```

以下是每个函数的说明：

##### `plot_decision_boundary()` 函数

参数：

*   `model`：要可视化决策边界的机器学习模型。
*   `xtest`：测试集的特征。
*   `ytest`：测试集中目标变量的真实值。
*   `name`：模型的名称。
*   `fc`：关于模型的附加信息（例如，特征配置）。
*   `ax`：绘图的子图坐标轴。

1.  该函数使用测试集的特征（`xtest`）和真实值（`ytest`）训练模型。
2.  它使用 `mlxtend.plotting` 模块中的 `plot_decision_regions()` 绘制决策边界。决策边界分隔由特征和标签表示的两个类别。
3.  图的标题设置为“Decision boundary for ” + `name` + “ (Test) ” + “with ” + `fc`。
4.  x 轴标签设置为“Open_Close”。
5.  y 轴标签设置为“High_Low”。
6.  使用 `plt.show()` 显示绘图。

##### `plot_roc()` 函数

参数：

*   `model`：用于计算和绘制 ROC 曲线的机器学习模型。
*   `X_test`：测试集的特征。
*   `y_test`：测试集中目标变量的真实值。
*   `name`：模型的名称。
*   `fc`：关于模型的附加信息（例如，特征配置）。
*   `ax`：绘图的子图坐标轴。

1.  该函数使用 `predict_proba()` 预测测试集的类别概率，并选择正类的概率。
2.  它使用 `sklearn.metrics` 模块中的 `roc_curve()` 计算假正率（`fpr`）、真正率（`tpr`）和阈值。




3.  它使用`matplotlib.pyplot`模块中的`plot`函数绘制 ROC 曲线。ROC 曲线表示在不同分类阈值下，真正例率与假正例率之间的权衡关系。

4.  x 轴标签设置为“假正例率”。

5.  y 轴标签设置为“真正例率”。

6.  图表的标题设置为“'ROC Curve of ' + name + " with " + fc”。

7.  图表上显示网格线。

在定义了两个函数之后，代码选择了“Open_Close”特征并将其赋值给`X_feature`。然后，它使用所选特征和目标变量（`y`）将数据划分为训练集和测试集（`X_train_feat`、`X_test_feat`、`y_train_feat`、`y_test_feat`）。这一步的目的是选择两个特征来可视化决策边界。

| 步骤 4 | 定义`train_model()`方法用于训练模型，`predict_model()`方法用于获取预测值，以及`run_model()`方法用于执行模型训练、预测结果、绘制混淆矩阵、绘制真实值与预测值对比图、绘制决策边界、绘制学习曲线和 ROC 曲线：

&#124; 12345678910111213141516171819202122232425262728293031323334353637383940414243444546474849 &#124; def  train_model(model, X, y):model.fit(X, y)return modeldef  predict_model(model, X, proba=False):if ~proba:y_pred = model.predict(X)else:y_pred_proba = model.predict_proba(X)y_pred = np.argmax(y_pred_proba, axis=1)return y_predlist_scores = []def  run_model(name, model, X_train, X_test, y_train, y_test, fc, proba=False):print(name)print(fc)model = train_model(model, X_train, y_train)y_pred = predict_model(model, X_test, proba)accuracy = accuracy_score(y_test, y_pred)recall = recall_score(y_test, y_pred, average='weighted')precision = precision_score(y_test, y_pred, \average='weighted')f1 = f1_score(y_test, y_pred, average='weighted')print('accuracy: ', accuracy)print('recall: ',recall)print('precision: ', precision)print('f1: ', f1)print(classification_report(y_test, y_pred))fig, axes = plt.subplots(2,2,figsize=(30,20), facecolor='#fbe7dd')plot_cm(y_test, y_pred, name,fc,axes[0, 0])plot_real_pred_val(y_test, y_pred, name,fc,axes[0, 1])plot_roc(model, X_test, y_test, name,fc,axes[1, 0])plot_decision_boundary(model,X_test_feat, y_test_feat, name,fc,axes[1, 1])plot_learning_curve(model, name, X_train, y_train, cv=3,fc=fc);plt.show()list_scores.append({'Model Name': name, 'Feature Scaling':fc, 'Accuracy': accuracy, 'Recall': recall, 'Precision': precision, 'F1':f1})feature_scaling = {'Robust Scaler':(X_train_rob, X_test_rob, y_train_rob, y_test_rob),'MinMax Scaler':(X_train_norm, X_test_norm, y_train_norm, y_test_norm),'Standard Scaler':(X_train_stand, X_test_stand, y_train_stand, y_test_stand),} &#124;

让我们详细解析每个函数：

1.  `train_model(model, X, y)` 函数：

    1.  此函数使用提供的特征（`X`）和目标变量（`y`）训练一个机器学习模型。

    2.  参数：

        *   `model`：要训练的机器学习模型。

        *   `X`：特征数据。

        *   `y`：目标变量数据。

    3.  该函数通过调用模型对象的`fit()`方法，将模型拟合到提供的数据上。

    4.  最后，它返回训练好的模型。

1.  `predict_model(model, X, proba=False)` 函数：

    1.  此函数使用训练好的模型对提供的特征数据（`X`）进行预测。

    2.  参数：

        *   `model`：训练好的机器学习模型。

        *   `X`：要进行预测的特征数据。

        *   `proba`：一个布尔标志，指示是否返回类别概率（默认值：`False`）。

    3.  如果`proba`为`False`，该函数调用模型的`predict()`方法获取预测的类别标签。

    4.  如果`proba`为`True`，该函数调用模型的`predict_proba()`方法获取预测的类别概率，并使用`np.argmax()`选择概率最高的类别标签。

    5.  该函数返回预测的类别标签或概率。

1.  `run_model(name, model, X_train, X_test, y_train, y_test, fc, proba=False)` 函数：

    1.  此函数使用提供的训练和测试数据，对机器学习模型进行训练、评估和性能可视化。

    2.  参数：

        *   `name`：模型的名称。

        *   `model`：要训练和评估的机器学习模型。

        *   `X_train`：训练用的特征数据。

        *   `X_test`：测试用的特征数据。

        *   `y_train`：训练用的目标变量数据。

        *   `y_test`：测试用的目标变量数据。

        *   `fc`：关于模型特征缩放方法的附加信息。

        *   `proba`：一个布尔标志，指示在预测时是否返回类别概率（默认值：`False`）。

    3.  该函数通过调用`train_model()`函数并传入训练数据（`X_train`和`y_train`）来训练模型。

    4.  然后，它使用`predict_model()`函数对测试数据（`X_test`）进行预测。

    5.  该函数使用`sklearn.metrics`模块中的函数计算各种评估指标，包括准确率、召回率、精确率和 F1 分数。

    6.  它使用各种绘图函数（`plot_cm`、`plot_real_pred_val`、`plot_roc`、`plot_decision_boundary`和`plot_learning_curve`）显示评估指标、分类报告、混淆矩阵、预测值与真实值对比图、ROC 曲线和决策边界图。

    7.  最后，该函数将评估指标存储在`list_scores`列表中。

`feature_scaling`字典包含不同的特征缩放方法（Robust Scaler、MinMax Scaler 和 Standard Scaler）作为键，以及它们对应的数据划分（`X_train_rob, X_test_rob, y_train_rob, y_test_rob`等）作为值。这些数据划分是在代码前面使用不同的特征缩放技术创建的。这个字典的目的是遍历不同的特征缩放方法，并将相应的数据划分传递给`run_model()`函数进行训练、评估和可视化。

### 使用支持向量机预测日收益率

| 步骤 1 | 在三种特征缩放方法上运行支持向量机（SVM）：

&#124; 1234 &#124; model_svc = SVC(random_state=2021,probability=True)for fc_name, value in feature_scaling.items():X_train, X_test, y_train, y_test = valuerun_model('SVC', model_svc, X_train, X_test, y_train, y_test, fc_name) &#124;

让我们逐步解析代码：

1.  定义支持向量分类器（SVC）模型：

    *   `model_svc = SVC(random_state=2021, probability=True)` 创建一个 SVC 模型实例。

    *   `random_state=2021` 设置随机种子以确保结果可复现。

    *   `probability=True` 为 SVC 模型启用概率估计。

1.  遍历特征缩放方法，并为每种方法训练/评估模型：

    *   `for fc_name, value in feature_scaling.items():` 遍历`feature_scaling`字典，其中`fc_name`代表特征缩放方法的名称，`value`包含相应的数据划分。

    *   `X_train, X_test, y_train, y_test = value` 将`value`中的数据划分解包到单独的变量中。

1.  调用`run_model()`函数，为每种特征缩放方法训练、评估和可视化模型：

    *   `run_model('SVC', model_svc, X_train, X_test, y_train, y_test, fc_name)` 使用以下参数调用`run_model()`函数：

        *   `'SVC'`：模型的名称。

        *   `model_svc`：SVC 模型实例。

        *   `X_train`：训练特征数据。

        *   `X_test`：测试特征数据。

        *   `y_train`：训练目标变量数据。

        *   `y_test`：测试目标变量数据。

        *   `fc_name`：特征缩放方法的名称。

1.  在`run_model()`函数内部：




模型使用`train_model()`函数进行训练。

预测通过`predict_model()`函数进行。

计算评估指标，如准确率、召回率、精确率和 F1 分数。

显示各种图表，包括混淆矩阵、预测值与真实值对比图、ROC 曲线和决策边界。

评估指标存储在`list_scores`列表中，以供后续分析。

通过遍历特征缩放方法并调用`run_model()`函数，代码为每种特征缩放方法训练和评估 SVC 模型，从而深入了解不同的缩放技术如何影响模型的性能。使用 Robust Scaler 的结果如图 3.1-3.2 所示。

**使用 Robust Scaler 的输出**：
```
SVC
Robust Scaler
accuracy: 0.8334661354581673
recall: 0.8334661354581673
precision: 0.8341737969143771
f1: 0.83337409418943
              precision    recall  f1-score   support

           0       0.82      0.86      0.84       628
           1       0.85      0.81      0.83       627

    accuracy                           0.83      1255
   macro avg       0.83      0.83      0.83      1255
weighted avg       0.83      0.83      0.83      1255
```

让我们分解输出：

1.  模型信息：
    *   模型名称：`SVC`
    *   特征缩放：`Robust Scaler`

2.  评估指标：
    *   准确率：`0.8334661354581673`
        准确率分数表示正确预测占总预测数的比例。在这种情况下，模型达到了约 83.35%的准确率，表明它正确分类了 83.35%的样本。
    *   召回率：`0.8334661354581673`
        召回率，也称为真阳性率或灵敏度，衡量实际阳性样本被正确预测为阳性的比例。它是真阳性与真阳性和假阴性之和的比率。这里，模型达到了约 83.35%的召回率。
    *   精确率：`0.8341737969143771`
        精确率分数衡量预测为阳性的样本中实际为阳性的比例。它是真阳性与真阳性和假阳性之和的比率。模型达到了约 83.42%的精确率。
    *   F1 分数：`0.83337409418943`
        F1 分数是精确率和召回率的调和平均值。它提供了一个同时考虑精确率和召回率的平衡度量。该模型的 F1 分数约为 83.34%。

3.  分类报告：
    *   分类报告为每个类别（0 和 1）以及整体平均值（宏平均和加权平均）提供了详细的指标。
    *   报告了每个类别的精确率、召回率和 F1 分数，以及每个类别的支持数（样本数量）。
    *   宏平均代表所有类别的平均指标，对每个类别赋予相同的权重。
    *   加权平均代表按每个类别样本数量加权的平均指标。

4.  输出提供了模型性能的全面总结，包括准确率、精确率、召回率和 F1 分数。它还呈现了一个分类报告，深入了解模型在每个类别上的单独性能。这些指标有助于评估使用 Robust Scaler 特征缩放的 SVC 模型在分类目标变量方面的有效性。

基于使用 Robust Scaler 特征缩放的 SVC 模型的输出，我们可以进行以下观察：

*   准确率：模型达到了约 83.35%的准确率。这意味着测试集中约 83.35%的样本被模型正确分类。它表明模型在预测目标变量方面表现良好。
*   精确率：类别 0（负类）的精确率为 0.82，而类别 1（正类）为 0.85。这表明模型具有良好的正确识别负样本和正样本的能力，正类的精确率略高。
*   召回率：类别 0 的召回率为 0.86，而类别 1 为 0.81。这表明模型在识别负样本方面略优于正样本。它正确识别了 86%的实际负样本和 81%的实际正样本。
*   F1 分数：F1 分数是一个同时考虑精确率和召回率的平衡度量。类别 0 的 F1 分数为 0.84，类别 1 为 0.83。这些分数表明两个类别在精确率和召回率之间取得了良好的平衡。
*   分类报告：分类报告提供了模型在每个类别上性能的详细分解。它显示了每个类别的精确率、召回率、F1 分数和支持数（样本数量）。还提供了考虑类别不平衡的加权平均指标。加权平均 F1 分数约为 83.34%，表明模型整体性能良好。

总之，使用 Robust Scaler 特征缩放的 SVC 模型在分类目标变量方面表现出不错的性能。它实现了高准确率，并且两个类别的精确率和召回率分数都相当平衡。然而，为了全面评估模型性能，进一步分析和与其他模型或特征缩放技术进行比较将是有益的。

![Image](img/image86.png)
**图 3.1** 使用 Robust Scaler 的 SVM 分类器的混淆矩阵、真实值与预测值对比图、ROC 和决策边界。

![Image](img/image87.png)
**图 3.2** 使用 Robust Scaler 的 SVM 分类器的学习曲线、可扩展性和性能。

**使用 MinMax Scaler 的输出**：
```
SVC
MinMax Scaler
accuracy: 0.7243027888446215
recall: 0.7243027888446215
precision: 0.7262154056357538
f1: 0.7237024646687958
              precision    recall  f1-score   support

           0       0.71      0.77      0.74       628
           1       0.75      0.68      0.71       627

    accuracy                           0.72      1255
   macro avg       0.73      0.72      0.72      1255
weighted avg       0.73      0.72      0.72      1255
```

使用 MinMax Scaler 的结果如图 3.3-3.4 所示。

分析使用 MinMax Scaler 特征缩放的 SVC 模型的输出后，可以进行以下观察：

*   准确率：模型达到了约 72.43%的准确率。这表明测试集中约 72.43%的样本被模型正确分类。它表明模型在预测目标变量方面的性能中等。
*   精确率：类别 0（负类）的精确率为 0.71，而类别 1（正类）为 0.75。这意味着模型具有一定的正确识别负样本和正样本的能力，正类的精确率略高。
*   召回率：类别 0 的召回率为 0.77，而类别 1 为 0.68。这表明模型在识别负样本方面优于正样本。它正确识别了 77%的实际负样本和 68%的实际正样本。
*   F1 分数：F1 分数是一个同时考虑精确率和召回率的平衡度量。类别 0 的 F1 分数为 0.74，类别 1 为 0.71。这些分数表明两个类别在精确率和召回率之间取得了合理的平衡。
*   分类报告：分类报告提供了模型在每个类别上性能的详细分解。它包括每个类别的精确率、召回率、F1 分数和支持数（样本数量）。还提供了考虑类别不平衡的加权平均指标。加权平均 F1 分数约为 72.37%，表明模型的整体性能。




总而言之，采用 MinMax Scaler 特征缩放的 SVC 模型在分类目标变量时表现出中等性能。它达到了中等的准确率，并且两个类别的精确率和召回率分数显示出轻微的不平衡。该模型的性能可以进一步分析，并与其他模型或特征缩放技术进行比较，以全面了解其有效性。

![Image](img/image88.png)
**图 3.3** 使用 MinMax 缩放器的 SVM 分类器的学习曲线、可扩展性和性能

![Image](img/image89.png)
**图 3.4** 使用 MinMax 缩放器的 SVM 分类器的混淆矩阵、真实值与预测值图、ROC 曲线和决策边界

**使用 Standard Scaler 的输出**：
```
SVC
Standard Scaler
accuracy: 0.8119521912350598
recall: 0.8119521912350598
precision: 0.813626797426809
f1: 0.8116936998650903
              precision    recall  f1-score   support
           0       0.79      0.85      0.82       628
           1       0.84      0.78      0.80       627
    accuracy                           0.81      1255
   macro avg       0.81      0.81      0.81      1255
weighted avg       0.81      0.81      0.81      1255
```

使用 Standard Scaler 的结果如图 3.5 – 3.6 所示。

分析使用 Standard Scaler 特征缩放的 SVC 模型的输出，可以得出以下观察结果：

*   **准确率**：模型达到了约 81.20%的准确率。这表明测试集中约 81.20%的样本被模型正确分类。这表明模型在预测目标变量方面的性能相当不错。

*   **精确率**：类别 0（负类）的精确率分数为 0.79，而类别 1（正类）为 0.84。这意味着模型能够正确识别负样本和正样本，且对正类的精确率略高。

*   **召回率**：类别 0 的召回率分数为 0.85，而类别 1 为 0.78。这表明模型在识别负样本方面比识别正样本表现更好。它正确识别了 85%的实际负样本和 78%的实际正样本。

*   **F1 分数**：F1 分数是一个平衡精确率和召回率的指标。类别 0 的 F1 分数为 0.82，类别 1 为 0.80。这些分数表明两个类别的精确率和召回率之间取得了良好的平衡。

*   **分类报告**：分类报告详细分解了模型在每个类别上的性能。它包括每个类别的精确率、召回率、F1 分数和支持数（样本数量）。还提供了考虑类别不平衡的加权平均指标。约 81.17%的加权平均 F1 分数表明了模型的整体性能。

总而言之，采用 Standard Scaler 特征缩放的 SVC 模型在分类目标变量时表现出良好的性能。它达到了合理的准确率，并且两个类别的精确率和召回率分数保持平衡。该模型的性能可以进一步分析，并与其他模型或特征缩放技术进行比较，以全面了解其有效性。

为了将使用 Standard Scaler 特征缩放的 SVC 模型的输出与使用 MinMax Scaler 和 Robust Scaler 的输出进行比较，我们可以观察到以下几点：

1.  **准确率**：
    *   MinMax Scaler：准确率约为 72.43%
    *   Robust Scaler：准确率约为 83.35%
    *   Standard Scaler：准确率约为 81.20%
    Robust Scaler 产生了最高的准确率，其次是 Standard Scaler，而 MinMax Scaler 的准确率最低。

2.  **精确率**：
    *   MinMax Scaler：类别 0 的精确率为 0.71，类别 1 为 0.75。
    *   Robust Scaler：类别 0 的精确率为 0.82，类别 1 为 0.85。
    *   Standard Scaler：类别 0 的精确率为 0.79，类别 1 为 0.84。
    三个缩放器在类别 0 上的精确率分数相对相似。然而，类别 1 的精确率分数在 Robust Scaler 下最高，其次是 Standard Scaler 和 MinMax Scaler。

3.  **召回率**：
    *   MinMax Scaler：类别 0 的召回率为 0.77，类别 1 为 0.68。
    *   Robust Scaler：类别 0 的召回率为 0.86，类别 1 为 0.81。
    *   Standard Scaler：类别 0 的召回率为 0.85，类别 1 为 0.78。
    Robust Scaler 在两个类别上都取得了最高的召回率分数，其次是 Standard Scaler，而 MinMax Scaler 的召回率分数最低。

4.  **F1 分数**：
    *   MinMax Scaler：类别 0 的 F1 分数为 0.74，类别 1 为 0.71。
    *   Robust Scaler：类别 0 的 F1 分数为 0.84，类别 1 为 0.83。
    *   Standard Scaler：类别 0 的 F1 分数为 0.82，类别 1 为 0.80。
    Robust Scaler 在两个类别上都产生了最高的 F1 分数，其次是 Standard Scaler，而 MinMax Scaler 的 F1 分数最低。

![Image](img/image90.png)
**图 3.5** 使用 Standard 缩放器的 SVM 分类器的混淆矩阵、真实值与预测值图、ROC 曲线和决策边界

![Image](img/image91.png)
**图 3.6** 使用 Standard 缩放器的 SVM 分类器的学习曲线、可扩展性和性能

总而言之，SVC 模型的性能随不同的特征缩放技术而变化。Robust Scaler 在准确率、精确率、召回率和 F1 分数方面通常产生了最佳结果。Standard Scaler 也表现良好，略逊于 Robust Scaler。MinMax Scaler 在三个缩放器中性能最低。这些差异表明，特征缩放技术的选择会显著影响模型的性能，在建模过程中应仔细考虑。

### 使用逻辑回归预测日收益率

#### 步骤 1：在三种特征缩放上运行逻辑回归（LR）

```python
logreg = LogisticRegression(solver='lbfgs', max_iter=5000, random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('Logistic Regression', logreg, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

让我们逐步解释这段代码：

**步骤 1：模型初始化**

```python
logreg = LogisticRegression(solver='lbfgs', max_iter=5000, random_state=2021)
```

在此步骤中，你使用 scikit-learn 中的`LogisticRegression`类初始化一个逻辑回归模型。你将求解器指定为`'lbfgs'`，这是一种用于优化问题的求解器。`max_iter`参数设置为 5000，定义了求解器收敛的最大迭代次数。`random_state`参数设置为 2021，以确保结果的可重现性。

**步骤 2：遍历特征缩放技术**

```python
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('Logistic Regression', logreg, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

*   在此步骤中，你使用 for 循环遍历`feature_scaling`字典。`feature_scaling`字典包含特征缩放技术的名称作为键，以及相应的训练和测试数据作为值。

*   在每次迭代中，你使用`value`变量提取特征缩放技术名称（`fc_name`）和训练及测试数据（`X_train`, `X_test`, `y_train`, `y_test`）。

*   然后，你调用`run_model`函数来训练和评估使用指定特征缩放技术的逻辑回归模型。你传递模型（`logreg`）、训练和测试数据、特征缩放技术名称以及`proba=True`，表示你希望获得预测概率而不是离散预测。

**步骤 3：`run_model`函数**

```python
def run_model(name, model, X_train, X_test, y_train, y_test, fc, proba=False):
    ...
```

定义了`run_model`函数来训练和评估模型，并生成各种评估指标和可视化图表。

该函数接受以下参数：




#### 步骤 4：训练模型

`model = train_model(model, X_train, y_train)`

*   在 `run_model()` 函数内部，会调用 `train_model()` 函数来训练模型。
*   `train_model()` 函数接收模型对象（`model`）、特征训练数据（`X_train`）和目标训练数据（`y_train`）。
*   它使用 `fit()` 方法将模型拟合到训练数据上。

#### 步骤 5：进行预测

`y_pred = predict_model(model, X_test, proba)`

*   模型训练完成后，会调用 `predict_model()` 函数对测试数据进行预测。
*   `predict_model()` 函数接收模型对象（`model`）、特征测试数据（`X_test`）和 `proba` 标志。
*   如果 `proba` 为 `False`，则使用模型的 `predict()` 方法获取离散预测结果。
*   如果 `proba` 为 `True`，则使用模型的 `predict_proba()` 方法获取预测概率。
*   在此例中，由于传入了 `proba=True`，函数返回的是预测概率（`y_pred_proba`）而非离散预测结果。

#### 步骤 6：评估指标与可视化

```
accuracy = accuracy_score(y_test, y_pred)
recall = recall_score(y_test, y_pred, average='weighted')
precision = precision_score(y_test, y_pred, average='weighted')
f1 = f1_score(y_test, y_pred, average='weighted')
...
```

*   该函数使用预测概率（`y_pred_proba`）或离散预测结果（`y_pred`）以及实际目标值（`y_test`）来计算各种评估指标，如准确率、召回率、精确率和 F1 分数。
*   评估指标使用来自 scikit-learn 的函数（如 `accuracy_score`、`recall_score`、`precision_score` 和 `f1_score`）进行计算。
*   然后，评估指标会被打印到控制台。
*   此外，该函数使用您提供的绘图函数生成多个可视化图表，包括混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界图。
*   最后，该函数将评估指标追加到 `list_scores` 列表中，该列表存储了所有模型的指标。

#### 步骤 7：对每种特征缩放技术重复上述过程

*   对 `feature_scaling` 字典中指定的每种特征缩放技术，都会重复整个过程。
*   循环遍历每种特征缩放技术，训练并评估模型，并生成相应的评估指标和可视化图表。

使用鲁棒缩放器的结果如图 3.7 – 3.8 所示。

##### 使用鲁棒缩放器的输出

```
Logistic Regression
Robust Scaler
accuracy: 0.7832669322709164
recall: 0.7832669322709164
precision: 0.7846545533946871
f1: 0.7829941214164322
              precision    recall  f1-score   support

           0       0.76      0.82      0.79       628
           1       0.80      0.75      0.78       627

    accuracy                           0.78      1255
   macro avg       0.78      0.78      0.78      1255
weighted avg       0.78      0.78      0.78      1255
```

分析使用鲁棒缩放器特征缩放的逻辑回归模型的输出：

*   **准确率**：准确率分数为 0.783，表明模型在测试集中正确预测了约 78.3% 实例的类别标签。
*   **召回率**：召回率分数为 0.783，表明模型能够正确识别测试集中约 78.3% 的正类实例。
*   **精确率**：精确率分数为 0.785，意味着当模型预测为正类标签时，其正确率约为 78.5%。
*   **F1 分数**：F1 分数为 0.783，是精确率和召回率的调和平均数，提供了模型性能的平衡度量。
*   **分类报告**：分类报告提供了模型在每个类别（0 和 1）上性能的更详细分解。对于类别 0，精确率为 0.76，召回率为 0.82，F1 分数为 0.79。这表明模型在正确识别类别 0 的实例方面表现良好。对于类别 1，精确率为 0.80，召回率为 0.75，F1 分数为 0.78。这表明模型在识别类别 1 的实例方面也表现良好。这些指标的加权平均值考虑了类别不平衡，并提供了模型性能的整体评估。

总体而言，使用鲁棒缩放器特征缩放技术时，模型表现出相对较好的性能。准确率、召回率和精确率分数均高于 0.78，表明具有不错的预测能力。F1 分数也表明精确率和召回率之间取得了平衡。然而，考虑问题的具体背景和要求以确定模型性能是否满足给定任务的需求非常重要。

![Image](img/image92.png)
**图 3.7** 使用鲁棒缩放器的 LR 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

![Image](img/image93.png)
**图 3.8** 使用鲁棒缩放器的 LR 分类器的学习曲线、可扩展性和性能

##### 使用 MinMax 缩放器的输出

```
Logistic Regression
MinMax Scaler
accuracy: 0.6868525896414343
recall: 0.6868525896414343
precision: 0.6870948146053237
f1: 0.686742800521229
              precision    recall  f1-score   support

           0       0.68      0.71      0.69       628
           1       0.69      0.67      0.68       627

    accuracy                           0.69      1255
   macro avg       0.69      0.69      0.69      1255
weighted avg       0.69      0.69      0.69      1255
```

使用 MinMax 缩放器的结果如图 3.9 – 3.10 所示。

分析使用 MinMax 缩放器特征缩放的逻辑回归模型的输出：

*   **准确率**：准确率分数为 0.687，表明模型在测试集中正确预测了约 68.7% 实例的类别标签。
*   **召回率**：召回率分数为 0.687，表明模型能够正确识别测试集中约 68.7% 的正类实例。
*   **精确率**：精确率分数为 0.687，意味着当模型预测为正类标签时，其正确率约为 68.7%。
*   **F1 分数**：F1 分数为 0.687，是精确率和召回率的调和平均数，提供了模型性能的平衡度量。
*   **分类报告**：分类报告提供了模型在每个类别（0 和 1）上性能的更详细分解。对于类别 0，精确率为 0.68，召回率为 0.71，F1 分数为 0.69。这表明模型在正确识别类别 0 的实例方面表现尚可。对于类别 1，精确率为 0.69，召回率为 0.67，F1 分数为 0.68。这表明模型在识别类别 1 的实例方面也表现尚可。这些指标的加权平均值考虑了类别不平衡，并提供了模型性能的整体评估。




### 使用 MinMax 缩放器的整体性能

总体而言，模型在使用 MinMax 缩放器特征缩放技术时表现出中等性能。准确率、召回率和精确率得分均在 0.68-0.69 左右，表明其预测能力处于中等水平。F1 分数也表明精确率和召回率之间取得了平衡的权衡。然而，必须考虑问题的具体背景和要求，以确定模型的性能对于给定任务是否令人满意。

![Image](img/image94.png)
**图 3.9** 使用 minmax 缩放器的 LR 分类器的学习曲线、可扩展性和性能

![Image](img/image95.png)
**图 3.10** 使用 minmax 缩放器的 LR 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

### 使用标准缩放器的输出

Logistic Regression
Standard Scaler
accuracy: 0.7784860557768924
recall: 0.7784860557768924
precision: 0.7801117814665854
f1: 0.7781547618396177
precision recall f1-score support
0 0.76 0.82 0.79 628
1 0.80 0.74 0.77 627
accuracy 0.78 1255
macro avg 0.78 0.78 0.78 1255
weighted avg 0.78 0.78 0.78 1255

使用标准缩放器的结果如图 3.11 – 3.12 所示。

分析使用标准缩放器特征缩放的逻辑回归模型的输出：

*   **准确率**：0.778 的准确率得分表明，模型正确预测了测试集中约 77.8% 实例的类别标签。
*   **召回率**：0.778 的召回率得分表明，模型能够正确识别测试集中约 77.8% 的正类实例。
*   **精确率**：0.780 的精确率得分意味着，当模型预测为正类标签时，其正确率约为 78.0%。
*   **F1 分数**：0.778 的 F1 分数是精确率和召回率的调和平均值，提供了模型性能的平衡度量。
*   **分类报告**：分类报告提供了模型在每个类别（0 和 1）上性能的更详细细分。对于类别 0，精确率为 0.76，召回率为 0.82，F1 分数为 0.79。这表明模型在正确识别类别 0 的实例方面表现良好。对于类别 1，精确率为 0.80，召回率为 0.74，F1 分数为 0.77。这表明模型在识别类别 1 的实例方面也表现良好。这些指标的加权平均值考虑了类别不平衡，并提供了模型性能的整体评估。

总体而言，模型在使用标准缩放器特征缩放技术时表现出良好的性能。准确率、召回率和精确率得分均在 0.77-0.78 左右，表明其预测能力良好。F1 分数也表明精确率和召回率之间取得了平衡的权衡。

### 比较三种特征缩放技术的逻辑回归输出

1.  **鲁棒缩放器**：
    *   准确率：0.783
    *   召回率：0.783
    *   精确率：0.785
    *   F1 分数：0.783

    模型达到 0.783 的准确率，表明它正确预测了测试集中约 78.3% 实例的类别标签。召回率和精确率得分也都在 0.783-0.785 左右，表明模型在识别正类和负类实例方面表现良好。0.783 的 F1 分数提供了模型性能的平衡度量。

2.  **MinMax 缩放器**：
    *   准确率：0.687
    *   召回率：0.687
    *   精确率：0.687
    *   F1 分数：0.687

    模型达到 0.687 的准确率，表明它正确预测了测试集中约 68.7% 实例的类别标签。召回率和精确率得分也都在 0.687 左右，表明在识别正类和负类实例方面性能相似。0.687 的 F1 分数提供了模型性能的平衡度量。

3.  **标准缩放器**：
    *   准确率：0.778
    *   召回率：0.778
    *   精确率：0.780
    *   F1 分数：0.778

    模型达到 0.778 的准确率，表明它正确预测了测试集中约 77.8% 实例的类别标签。召回率和精确率得分也都在 0.778-0.780 左右，表明在识别正类和负类实例方面表现良好。0.778 的 F1 分数提供了模型性能的平衡度量。

总体而言，我们观察到鲁棒缩放器和标准缩放器在准确率、召回率、精确率和 F1 分数方面取得了相似的性能，得分在 0.78 左右。然而，MinMax 缩放器的性能略低，得分在 0.687 左右。

必须考虑问题的具体背景和要求，以确定哪种特征缩放技术更合适。在这种情况下，鲁棒缩放器和标准缩放器似乎都比 MinMax 缩放器提供了更好的结果。

![Image](img/image96.png)
**图 3.11** 使用标准缩放器的 LR 分类器的学习曲线、可扩展性和性能

![Image](img/image97.png)
**图 3.12** 使用标准缩放器的 LR 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

### 使用 K-近邻预测每日回报

#### 步骤 1：在三种特征缩放上运行 K-近邻 (KNN)

```python
for fc_name, value in feature_scaling.items():
    scores_1 = []
    X_train, X_test, y_train, y_test = value
    for i in range(2,10):
        knn = KNeighborsClassifier(n_neighbors = i)
        knn.fit(X_train, y_train)
        scores_1.append(accuracy_score(y_test, knn.predict(X_test)))
    max_val = max(scores_1)
    max_index = np.argmax(scores_1) + 2
    knn = KNeighborsClassifier(n_neighbors = max_index)
    knn.fit(X_train, y_train)
    run_model(f'KNeighbors Classifier n_neighbors = {max_index}', knn, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

让我们逐步分解这段代码：

1.  代码使用 `items()` 方法遍历 `feature_scaling` 字典，该方法将每个键值对分别作为 `fc_name` 和 `value` 返回。
2.  在循环内部，创建了一个名为 `scores_1` 的空列表，用于存储 `KNeighborsClassifier` 中不同 `n_neighbors` 值的准确率得分。
3.  从 `value` 元组中解包值并分配给 `X_train`、`X_test`、`y_train` 和 `y_test`，分别代表训练和测试数据集。
4.  使用 `range()` 函数启动另一个从 2 到 10（不包括 10）的循环。此循环将遍历 `KNeighborsClassifier` 中不同的 `n_neighbors` 值。
5.  在循环内部，创建一个 `KNeighborsClassifier` 模型，其中 `n_neighbors` 设置为当前迭代值。然后使用 `fit()` 方法在训练数据上拟合模型。
6.  通过比较预测标签 (`knn.predict(X_test)`) 和实际标签 `y_test` 来计算模型的准确率得分。然后将准确率得分附加到 `scores_1` 列表中。
7.  循环结束后，使用 `NumPy` 的 `max()` 和 `argmax()` 函数分别确定 `scores_1` 列表中的最大准确率得分 (`max_val`) 及其对应的索引 (`max_index`)。`max_index` 增加了 2，因为循环是从 2 开始的。
8.  创建另一个 `KNeighborsClassifier` 模型，其中 `n_neighbors` 设置为 `max_index`。此模型将用于进一步评估。
9.  最后，使用 `KNeighborsClassifier` 模型、特征缩放名称 (`fc_name`) 以及其他必要数据 (`X_train`、`X_test`、`y_train`、`y_test`) 调用 `run_model()` 函数来训练和评估模型。`proba=True` 参数表示将计算概率得分用于评估。



此代码执行网格搜索，以使用不同的特征缩放技术为`KNeighborsClassifier`找到`n_neighbors`的最优值。它使用每种特征缩放技术的最佳`n_neighbors`值来训练和评估模型，并打印结果。

### 使用 Robust Scaler 的输出

使用 robust scaler 的结果如图 3.13 – 3.14 所示。

```
KNeighbors Classifier n_neighbors = 9
Robust Scaler
accuracy: 0.8406374501992032
recall: 0.8406374501992032
precision: 0.8408558282955239
f1: 0.8406099239258812
              precision    recall  f1-score   support

           0       0.83      0.85      0.84       628
           1       0.85      0.83      0.84       627

    accuracy                           0.84      1255
   macro avg       0.84      0.84      0.84      1255
weighted avg       0.84      0.84      0.84      1255
```

让我们逐步分析输出：

1.  **模型**：`KNeighborsClassifier`，`n_neighbors = 9`
2.  **特征缩放**：Robust Scaler
3.  **准确率**：模型的准确率为 0.8406，这意味着它正确预测了大约 84.06% 测试样本的标签。
4.  **召回率**：召回率分数也是 0.8406，表明模型正确识别正样本 (1) 和负样本 (0) 的能力良好。
5.  **精确率**：精确率分数为 0.8409，表明当模型将样本预测为正类 (1) 时，其正确率约为 84.09%。
6.  **F1 分数**：F1 分数为 0.8406，是精确率和召回率的调和平均值。它提供了模型性能的平衡度量。
7.  **支持数**：支持数值表示每个类别中的样本数量。在这种情况下，类别 0 有 628 个样本，类别 1 有 627 个样本。

分类报告提供了模型在每个类别（0 和 1）上的性能摘要以及平均值。

对于类别 0：
*   精确率：0.83
*   召回率：0.85
*   F1 分数：0.84

对于类别 1：
*   精确率：0.85
*   召回率：0.83
*   F1 分数：0.84

宏平均计算跨类别的平均性能，对每个类别给予相等的权重。在这种情况下，它等于加权平均。加权平均计算跨类别的平均性能，考虑每个类别的支持数（样本数量）。它对样本数量较大的类别给予更大的权重。

总之，使用 `n_neighbors = 9` 和 Robust Scaler 的 `KNeighborsClassifier` 在数据集上取得了良好的性能，两个类别都具有高准确率、召回率、精确率和 F1 分数。该模型在预测正负样本方面表现出平衡的性能。

![Image](img/image98.png)
**图 3.13** 使用 robust scaler 的 KNN 分类器的学习曲线、可扩展性和性能

![Image](img/image99.png)
**图 3.14** 使用 robust scaler 的 KNN 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

### 使用 MinMax Scaler 的输出

```
KNeighbors Classifier n_neighbors = 7
MinMax Scaler
accuracy: 0.6804780876494024
recall: 0.6804780876494024
precision: 0.6805291020135866
f1: 0.680451306646628
              precision    recall  f1-score   support

           0       0.68      0.69      0.68       628
           1       0.68      0.67      0.68       627

    accuracy                           0.68      1255
   macro avg       0.68      0.68      0.68      1255
weighted avg       0.68      0.68      0.68      1255
```

使用 minmax scaler 的结果如图 3.15 – 3.16 所示。

让我们详细分析使用 `n_neighbors = 7` 和 MinMax Scaler 的 `KNeighborsClassifier` 的输出：

*   **准确率**：模型的准确率为 0.6805，这意味着它正确预测了大约 68.05% 测试样本的标签。这表明模型的整体性能中等。
*   **召回率**：类别 0 的召回率为 0.69，这意味着模型正确识别了 69% 的实际类别 0 样本。对于类别 1，召回率为 0.67，表明模型正确识别了 67% 的实际类别 1 样本。召回率分数衡量模型正确找出所有正样本的能力。
*   **精确率**：类别 0 的精确率为 0.68，表明当模型将样本预测为类别 0 时，其正确率约为 68%。对于类别 1，精确率也是 0.68，表明当模型将样本预测为类别 1 时，其正确率约为 68%。精确率分数衡量模型正确识别正向预测的能力。
*   **F1 分数**：F1 分数为 0.6804，是精确率和召回率的调和平均值。它通过同时考虑精确率和召回率，提供了模型性能的平衡度量。F1 分数将精确率和召回率结合成一个单一指标，分数越高表示整体性能越好。
*   **支持数**：支持数值表示每个类别中的样本数量。在这种情况下，类别 0 有 628 个样本，类别 1 有 627 个样本。支持数值对于计算加权平均和理解数据集中样本的分布很重要。

分类报告提供了模型在每个类别（0 和 1）上的性能详细摘要以及平均值。它包括每个类别的精确率、召回率和 F1 分数，允许您按类别评估模型的性能。

总之，使用 `n_neighbors = 7` 和 MinMax Scaler 的 `KNeighborsClassifier` 在数据集上取得了中等性能。虽然准确率约为 68%，表明模型对相当一部分测试样本做出了正确预测。

![Image](img/image100.png)
**图 3.15** 使用 minmax scaler 的 KNN 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

![Image](img/image101.png)
**图 3.16** 使用 minmax scaler 的 KNN 分类器的学习曲线、可扩展性和性能

### 使用 Standard Scaler 的输出

```
KNeighbors Classifier n_neighbors = 9
Standard Scaler
accuracy: 0.7737051792828685
recall: 0.7737051792828685
precision: 0.7737718357300944
f1: 0.7736893736018372
              precision    recall  f1-score   support

           0       0.77      0.78      0.78       628
           1       0.78      0.77      0.77       627

    accuracy                           0.77      1255
   macro avg       0.77      0.77      0.77      1255
weighted avg       0.77      0.77      0.77      1255
```

使用 standard scaler 缩放的结果如图 3.17 – 3.18 所示。

让我们详细分析使用 `n_neighbors = 9` 和 Standard Scaler 的 `KNeighborsClassifier` 的输出：

*   **准确率**：模型的准确率为 0.7737，表明它正确预测了大约 77.37% 测试样本的标签。这表明模型的整体性能良好。
*   **召回率**：类别 0 的召回率为 0.78，这意味着模型正确识别了 78% 的实际类别 0 样本。对于类别 1，召回率为 0.77，表明模型正确识别了 77% 的实际类别 1 样本。召回率分数衡量模型正确找出所有正样本的能力。
*   **精确率**：类别 0 的精确率为 0.77，表明当模型将样本预测为类别 0 时，其正确率约为 77%。对于类别 1，精确率为 0.78，表明当模型将样本预测为类别 1 时，其正确率约为 78%。精确率分数衡量模型正确识别正向预测的能力。
*   **F1 分数**：F1 分数为 0.7737，是精确率和召回率的调和平均值。它通过同时考虑精确率和召回率，提供了模型性能的平衡度量。F1 分数将精确率和召回率结合成一个单一指标，分数越高表示整体性能越好。
*   **支持数**：支持数值表示每个类别中的样本数量。在这种情况下，类别 0 有 628 个样本，类别 1 有 627 个样本。支持数值对于计算加权平均和理解数据集中样本的分布很重要。



### KNeighbors 分类器性能分析

分类报告提供了模型在每个类别（0 和 1）以及平均值上的性能详细摘要。它包括每个类别的精确率、召回率和 F1 分数，允许您评估模型在每个类别上的性能。

总而言之，使用 `n_neighbors = 9` 和 Standard Scaler 的 KNeighbors 分类器在数据集上取得了不错的性能。约 77.37% 的准确率表明模型对大部分测试样本做出了正确预测。让我们比较和分析不同特征缩放下的 KNeighbors 分类器的输出：

1.  使用 `n_neighbors = 9` 和 Robust Scaler 的 KNeighbors 分类器：

    *   准确率：0.8406
    *   召回率：0.8406
    *   精确率：0.8409
    *   F1 分数：0.8406

    模型达到了约 84.06% 的准确率，表明它正确预测了大部分测试样本的标签。召回率和精确率分数也很高，表明模型在识别正样本和负样本方面表现良好。结合精确率和召回率的 F1 分数也很高，表明两个指标之间取得了平衡。总体而言，这个使用 Robust Scaler 的模型显示出良好的预测能力。

1.  使用 `n_neighbors = 7` 和 MinMax Scaler 的 KNeighbors 分类器：

    *   准确率：0.6805
    *   召回率：0.6805
    *   精确率：0.6805
    *   F1 分数：0.6805

    模型达到了约 68.05% 的准确率，表明其性能水平低于前一个模型。召回率、精确率和 F1 分数都在 0.68 左右，表明模型正确预测正样本和负样本的能力相对平衡但不高。这个使用 MinMax Scaler 的模型似乎具有中等的预测能力。

1.  使用 `n_neighbors = 9` 和 Standard Scaler 的 KNeighbors 分类器：

    *   准确率：0.7737
    *   召回率：0.7737
    *   精确率：0.7738
    *   F1 分数：0.7737

    模型达到了约 77.37% 的准确率，高于使用 MinMax Scaler 的前一个模型，但低于使用 Robust Scaler 的模型。召回率、精确率和 F1 分数也相当高，表明模型在识别正样本和负样本方面表现良好。这个使用 Standard Scaler 的模型展示了良好的预测能力，与 Robust Scaler 模型相似。

总而言之，使用 `n_neighbors = 9` 和 Robust Scaler 的 KNeighbors 分类器在三个模型中表现出最高的性能，具有最高的准确率、召回率、精确率和 F1 分数。使用 Standard Scaler 的模型也表现良好，而使用 MinMax Scaler 的模型表现出相对较低的性能。需要注意的是，特征缩放的选择对 KNN 模型的性能有显著影响，为数据集选择最合适的缩放技术对于获得最佳结果至关重要。

![Image](img/image102.png)
**图 3.17** 使用标准缩放器的 KNN 分类器的学习曲线、可扩展性和性能

![Image](img/image103.png)
**图 3.18** 使用标准缩放器的 KNN 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

### 使用决策树预测每日收益

#### 步骤 1：在三种特征缩放上运行决策树

```python
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    dt_cla = DecisionTreeClassifier()
    parameters = { 'max_depth':np.arange(1,51,1), 'random_state':[2021]}
    searcher = GridSearchCV(dt_cla, parameters)
    run_model('DecisionTree Classifier', searcher, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

以下是代码的逐步解释：

1.  使用 `items()` 方法遍历 `feature_scaling` 字典，该方法返回每个条目的键（`fc_name`）和值（`value`）。
2.  从 `value` 变量中提取当前特征缩放方法的训练和测试数据。该值预期按顺序包含 `X_train`, `X_test`, `y_train`, `y_test`。
3.  创建一个名为 `dt_cla` 的 `DecisionTreeClassifier` 对象。该分类器是一种流行的算法，用于构建决策树，这是一种强大的机器学习模型，可以执行分类和回归任务。
4.  定义一个名为 `parameters` 的字典，指定要在决策树分类器中调整的超参数。在这种情况下，要调整的超参数是 `max_depth`，它代表决策树的最大深度。`max_depth` 的值范围定义为 `np.arange(1,51,1)`，意味着它将以 1 为步长从 1 变化到 50（包含）。此外，`random_state` 设置为 2021 以确保结果的可重现性。
5.  创建一个名为 `searcher` 的 `GridSearchCV` 对象。该对象对估计器（在这种情况下是 `dt_cla` 决策树分类器）的指定参数值执行穷举搜索。它将使用交叉验证评估分类器的性能，并根据提供的评分指标选择最佳超参数。
6.  调用 `run_model()` 函数，传递以下参数：
    *   模型名称：'DecisionTree Classifier'
    *   模型实例：`searcher`（GridSearchCV 对象）
    *   训练和测试数据：`X_train`, `X_test`, `y_train`, `y_test`
    *   特征缩放名称：`fc_name`
    *   `proba=True` 表示模型应返回类别的概率估计。
7.  `run_model()` 函数将把 `searcher` 模型拟合到训练数据，在测试数据上进行预测，并打印评估指标和分类报告。

通过对 `max_depth` 超参数进行网格搜索，该代码旨在为每种特征缩放方法找到决策树分类器的最佳最大深度值。目标是识别在给定数据集上产生最高性能的最佳超参数设置。

使用 Robust Scaler 的结果如图 3.19 – 3.20 所示。

**使用 Robust Scaler 的输出**：
```
DecisionTree Classifier
Robust Scaler
accuracy: 0.8685258964143426
recall: 0.8685258964143426
precision: 0.8695425057209386
f1: 0.8684321694623388
              precision    recall  f1-score   support

           0       0.85      0.89      0.87       628
           1       0.89      0.84      0.86       627

    accuracy                           0.87      1255
   macro avg       0.87      0.87      0.87      1255
weighted avg       0.87      0.87      0.87      1255
```

以下是输出分析：

*   **准确率**：模型的准确率为 0.8685，表明它正确预测了测试集中约 86.85% 样本的类别标签。
*   **召回率**：召回率为 0.8685，意味着模型正确识别了约 86.85% 的正样本（类别 1）。这表明模型具有良好的识别正例的能力。
*   **精确率**：精确率为 0.8695，表明在所有预测为正的样本中，约 86.95% 确实是正样本。这表明假阳性率较低。
*   **F1 分数**：F1 分数为 0.8684，是精确率和召回率的调和平均值。它提供了模型性能的平衡度量，同时考虑了精确率和召回率。
*   **支持度**：支持度表示测试集中每个类别的样本数量。对于类别 0，支持度为 628；对于类别 1，支持度为 627。
*   **分类报告**：分类报告提供了模型在每个类别上性能的全面摘要。它包括两个类别（0 和 1）的精确率、召回率和 F1 分数，以及各自的平均值（宏平均和加权平均）。



### 使用鲁棒缩放器的决策树分类器

总体而言，使用`Robust Scaler`的`DecisionTree Classifier`表现出良好的性能，达到了较高的准确率、召回率、精确率和 F1 分数。该模型在两个类别上表现出均衡的性能，精确率、召回率和 F1 分数相似。

![Image](img/image104.png)
**图 3.19** 使用鲁棒缩放器的 DT 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

![Image](img/image105.png)
**图 3.20** 使用鲁棒缩放器的 DT 分类器的学习曲线、可扩展性和性能

### 使用最小最大缩放器的决策树分类器

**使用最小最大缩放器的输出**：
```
DecisionTree Classifier
MinMax Scaler
accuracy: 0.8669322709163346
recall: 0.8669322709163346
precision: 0.8680715521997453
f1: 0.8668257307568502
              precision    recall  f1-score   support

           0       0.85      0.89      0.87       628
           1       0.89      0.84      0.86       627

    accuracy                           0.87      1255
   macro avg       0.87      0.87      0.87      1255
weighted avg       0.87      0.87      0.87      1255
```

使用最小最大缩放器的结果如图 3.21 – 3.22 所示。以下是输出分析：

*   **准确率**：模型的准确率为 0.8669，表明它正确预测了测试集中约 86.69%样本的类别标签。
*   **召回率**：召回率为 0.8669，意味着模型正确识别了约 86.69%的正样本（类别 1）。这表明模型具有良好的识别正例的能力。
*   **精确率**：精确率为 0.8681，表明在所有预测为正的样本中，约 86.81%确实是正样本。这表明假阳性率较低。
*   **F1 分数**：F1 分数为 0.8668，是精确率和召回率的调和平均值。它综合考虑了精确率和召回率，提供了模型性能的平衡度量。
*   **支持数**：支持数代表测试集中每个类别的样本数量。类别 0 的支持数为 628，类别 1 的支持数为 627。
*   **分类报告**：分类报告提供了模型在每个类别上性能的全面总结。它包括两个类别（0 和 1）的精确率、召回率和 F1 分数，以及各自的平均值（`macro avg`和`weighted avg`）。

总体而言，使用`MinMax Scaler`的`DecisionTree Classifier`表现出良好的性能，达到了较高的准确率、召回率、精确率和 F1 分数。该模型在两个类别上表现出均衡的性能，精确率、召回率和 F1 分数相似。其结果与使用`Robust Scaler`的`DecisionTree Classifier`相当。

![Image](img/image106.png)
**图 3.21** 使用最小最大缩放器的 DT 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

![Image](img/image107.png)
**图 3.22** 使用最小最大缩放器的 DT 分类器的学习曲线、可扩展性和性能

### 使用标准缩放器的决策树分类器

**使用标准缩放器的输出**：
```
DecisionTree Classifier
Standard Scaler
accuracy: 0.8685258964143426
recall: 0.8685258964143426
precision: 0.8695425057209386
f1: 0.8684321694623388
              precision    recall  f1-score   support

           0       0.85      0.89      0.87       628
           1       0.89      0.84      0.86       627

    accuracy                           0.87      1255
   macro avg       0.87      0.87      0.87      1255
weighted avg       0.87      0.87      0.87      1255
```

使用标准缩放器缩放的结果如图 3.23 – 3.24 所示。以下是输出分析：

*   **准确率**：模型的准确率为 0.8685，表明它正确预测了测试集中约 86.85%样本的类别标签。
*   **召回率**：召回率为 0.8685，意味着模型正确识别了约 86.85%的正样本（类别 1）。这表明模型具有良好的识别正例的能力。
*   **精确率**：精确率为 0.8695，表明在所有预测为正的样本中，约 86.95%确实是正样本。这表明假阳性率较低。
*   **F1 分数**：F1 分数为 0.8684，是精确率和召回率的调和平均值。它综合考虑了精确率和召回率，提供了模型性能的平衡度量。
*   **支持数**：支持数代表测试集中每个类别的样本数量。类别 0 的支持数为 628，类别 1 的支持数为 627。
*   **分类报告**：分类报告提供了模型在每个类别上性能的全面总结。它包括两个类别（0 和 1）的精确率、召回率和 F1 分数，以及各自的平均值（`macro avg`和`weighted avg`）。

总体而言，使用`Standard Scaler`的`DecisionTree Classifier`表现出良好的性能，达到了较高的准确率、召回率、精确率和 F1 分数。该模型在两个类别上表现出均衡的性能，精确率、召回率和 F1 分数相似。其结果与使用`Robust Scaler`和`MinMax Scaler`的`DecisionTree Classifier`相当。

### 不同特征缩放器的决策树分类器比较

比较使用不同特征缩放器的`DecisionTree Classifier`的输出，我们得到：

1.  **使用鲁棒缩放器的决策树分类器**：
    *   准确率：0.8685
    *   召回率：0.8685
    *   精确率：0.8695
    *   F1 分数：0.8684

2.  **使用最小最大缩放器的决策树分类器**：
    *   准确率：0.8669
    *   召回率：0.8669
    *   精确率：0.8681
    *   F1 分数：0.8668

3.  **使用标准缩放器的决策树分类器**：
    *   准确率：0.8685
    *   召回率：0.8685
    *   精确率：0.8695
    *   F1 分数：0.8684

4.  **分析**：
    *   **准确率**：三个模型都达到了相似的准确率分数，范围在 0.8669 到 0.8685 之间。这表明它们正确预测了测试集中约 86.69%到 86.85%样本的类别标签。
    *   **召回率**：三个模型的召回率分数也非常接近，范围在 0.8669 到 0.8685 之间。这意味着它们识别正样本（类别 1）的能力相似，正确捕捉了约 86.69%到 86.85%的正样本。
    *   **精确率**：各模型的精确率分数一致，数值在 0.8681 到 0.8695 之间。这表明在所有预测为正的样本中，约 86.81%到 86.95%确实是正样本。
    *   **F1 分数**：F1 分数也非常相似，范围在 0.8668 到 0.8684 之间。这些分数代表了精确率和召回率的调和平均值，提供了模型性能的平衡度量。

总体而言，使用不同特征缩放器（`Robust Scaler`、`MinMax Scaler`和`Standard Scaler`）的三个模型在准确率、召回率、精确率和 F1 分数方面表现出相当的性能。它们性能指标的差异很小，表明在这种情况下，特征缩放器的选择对模型性能没有显著影响。

### 使用随机森林预测日收益率

#### 步骤 1：在三种特征缩放上运行随机森林（RF）

```python
rf = RandomForestClassifier(n_estimators=200, max_depth=50, random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('RandomForest Classifier', rf, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

### 逐步解释：

1.  使用指定参数初始化随机森林分类器`rf`：
    *   `n_estimators=200`：随机森林集成中的决策树数量设置为 200。
    *   `max_depth=50`：每棵决策树的最大深度限制为 50 层。
    *   `random_state=2021`：设置随机状态以确保结果的可重复性。

2.  使用 for 循环遍历`feature_scaling`字典，该字典包含不同的特征缩放器作为键值对。

3.  在每次迭代中，提取训练和测试数据划分：
    *   `X_train`, `X_test`：训练和测试的特征向量。
    *   `y_train`, `y_test`：训练和测试对应的目标值。

4.  调用`run_model()`函数，在给定数据上训练和评估随机森林分类器：
    *   `'RandomForest Classifier'`：指定模型名称为“RandomForest Classifier”。
    *   `rf`：传入随机森林分类器对象。



*   `X_train`, `X_test`, `y_train`, `y_test`：提供训练和测试数据。

*   `fc_name`：传递所使用的特征缩放器的名称。

*   `proba=True`：将 `proba` 参数设置为 `True` 以计算类别概率。

1.  `run_model()` 函数将在训练数据上拟合随机森林分类器，在测试数据上进行预测，并计算各种评估指标，如准确率、召回率、精确率和 F1 分数。

2.  每次迭代的结果将被打印出来，显示使用特定特征缩放器的随机森林分类器的性能。

通过对 `feature_scaling` 字典中的每个特征缩放器执行此过程，代码评估并比较了随机森林分类器在不同缩放版本的输入特征上的性能。使用 Robust Scaler 的结果如图 3.23 – 3.24 所示。

**使用 Robust Scaler 的输出**：
```
RandomForest Classifier
Robust Scaler
accuracy: 0.8581673306772908
recall: 0.8581673306772908
precision: 0.8582565163154559
f1: 0.8581574242997432
              precision    recall  f1-score   support

           0       0.85      0.87      0.86       628
           1       0.86      0.85      0.86       627

    accuracy                           0.86      1255
   macro avg       0.86      0.86      0.86      1255
weighted avg       0.86      0.86      0.86      1255
```

以下是输出的详细分析：

*   **准确率**：模型的准确率为 `0.8581673306772908`，表明模型在测试集中正确预测了大约 85.8% 的实例的目标变量。

*   **召回率**：召回率，也称为真阳性率或灵敏度，为 `0.8581673306772908`。它衡量了模型正确识别的实际阳性实例（类别 1）的比例。

*   **精确率**：精确率为 `0.8582565163154559`，代表预测为阳性的实例中实际为阳性的比例。它表明模型在最小化假阳性方面的表现。

*   **F1 分数**：F1 分数为 `0.8581574242997432`，是精确率和召回率的调和平均值。它提供了一个平衡的模型性能度量，同时考虑了精确率和召回率。

*   **支持度**：支持度指的是测试集中每个类别的实例数量。在这种情况下，有 628 个类别 0 的实例和 627 个类别 1 的实例。

*   **每个类别的精确率、召回率和 F1 分数**：对于类别 0，精确率为 0.85，召回率为 0.87，F1 分数为 0.86。对于类别 1，精确率为 0.86，召回率为 0.85，F1 分数为 0.86。这些指标表明了模型在每个类别上的单独性能。

*   **加权平均**：精确率、召回率和 F1 分数的加权平均值是根据每个类别的支持度计算的。它提供了一个整体性能度量，同时考虑了数据集中的类别不平衡。

总而言之，使用 Robust Scaler 的随机森林分类器取得了良好的性能，准确率为 85.8%。它显示了两个类别相对平衡的精确率和召回率，表明分类性能可靠。

![Image](img/image108.png)
**图 3.23** 使用 Robust Scaler 的 RF 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界。

![Image](img/image109.png)
**图 3.24** 使用 Robust Scaler 的 RF 分类器的学习曲线、可扩展性和性能。

**使用 MinMax Scaler 的输出**：
```
RandomForest Classifier
MinMax Scaler
accuracy: 0.8597609561752988
recall: 0.8597609561752988
precision: 0.8598505668925382
f1: 0.859751161105364
              precision    recall  f1-score   support

           0       0.85      0.87      0.86       628
           1       0.87      0.85      0.86       627

    accuracy                           0.86      1255
   macro avg       0.86      0.86      0.86      1255
weighted avg       0.86      0.86      0.86      1255
```

使用 MinMax Scaler 的结果如图 3.25 – 3.26 所示。

以下是输出的详细分析：

*   **准确率**：模型的准确率为 `0.8597609561752988`，表明模型在测试集中正确预测了大约 85.98% 的实例的目标变量。

*   **召回率**：召回率，也称为真阳性率或灵敏度，为 `0.8597609561752988`。它衡量了模型正确识别的实际阳性实例（类别 1）的比例。

*   **精确率**：精确率为 `0.8598505668925382`，代表预测为阳性的实例中实际为阳性的比例。它表明模型在最小化假阳性方面的表现。

*   **F1 分数**：F1 分数为 `0.859751161105364`，是精确率和召回率的调和平均值。它提供了一个平衡的模型性能度量，同时考虑了精确率和召回率。

*   **支持度**：支持度指的是测试集中每个类别的实例数量。在这种情况下，有 628 个类别 0 的实例和 627 个类别 1 的实例。

*   **每个类别的精确率、召回率和 F1 分数**：对于类别 0，精确率为 0.85，召回率为 0.87，F1 分数为 0.86。对于类别 1，精确率为 0.87，召回率为 0.85，F1 分数为 0.86。这些指标表明了模型在每个类别上的单独性能。

*   **加权平均**：精确率、召回率和 F1 分数的加权平均值是根据每个类别的支持度计算的。它提供了一个整体性能度量，同时考虑了数据集中的类别不平衡。

总而言之，使用 MinMax Scaler 的随机森林分类器取得了良好的性能，准确率为 85.98%。它显示了两个类别相对平衡的精确率和召回率，表明分类性能可靠。其性能与使用 Robust Scaler 的随机森林分类器相当。

![Image](img/image110.png)
**图 3.25** 使用 MinMax Scaler 的 RF 分类器的学习曲线、可扩展性和性能。

![Image](img/image111.png)
**图 3.26** 使用 MinMax Scaler 的 RF 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界。

**使用 Standard Scaler 的输出**：
```
RandomForest Classifier
Standard Scaler
accuracy: 0.8565737051792829
recall: 0.8565737051792829
precision: 0.8567487405300459
f1: 0.8565545792446166
              precision    recall  f1-score   support

           0       0.85      0.87      0.86       628
           1       0.86      0.85      0.85       627

    accuracy                           0.86      1255
   macro avg       0.86      0.86      0.86      1255
weighted avg       0.86      0.86      0.86      1255
```

使用 Standard Scaler 缩放的结果如图 3.27 – 3.28 所示。

让我们详细分析输出：

*   **准确率**：模型的准确率为 `0.8565737051792829`，表明模型在测试集中正确预测了大约 85.66% 的实例的目标变量。

*   **召回率**：召回率，也称为真阳性率或灵敏度，为 `0.8565737051792829`。它衡量了模型正确识别的实际阳性实例（类别 1）的比例。

*   **精确率**：精确率为 `0.8567487405300459`，代表预测为阳性的实例中实际为阳性的比例。它表明模型在最小化假阳性方面的表现。

*   **F1 分数**：F1 分数为 `0.8565545792446166`，是精确率和召回率的调和平均值。它提供了一个平衡的模型性能度量，同时考虑了精确率和召回率。

*   **支持度**：支持度指的是测试集中每个类别的实例数量。在这种情况下，有 628 个类别 0 的实例和 627 个类别 1 的实例。

*   **每个类别的精确率、召回率和 F1 分数**：对于类别 0，精确率为 0.85，召回率为 0.87，F1 分数为 0.86。对于类别 1，精确率为 0.86，召回率为 0.85，F1 分数为 0.85。这些指标表明了模型在每个类别上的单独性能。

*   **加权平均**：精确率、召回率和 F1 分数的加权平均值是根据每个类别的支持度计算的。它提供了一个整体性能度量，同时考虑了数据集中的类别不平衡。



总而言之，使用标准缩放器的随机森林分类器取得了良好的性能，准确率为 85.66%。它在两个类别上显示出相对平衡的精确率和召回率，表明其分类性能可靠。其性能与使用鲁棒缩放器和最小最大缩放器的随机森林分类器相当。

让我们分析和比较使用不同特征缩放方法的随机森林分类器的三个输出结果：

1.  使用鲁棒缩放器的随机森林分类器：
    *   准确率：0.8581673306772908
    *   召回率：0.8581673306772908
    *   精确率：0.8582565163154559
    *   F1 分数：0.8581574242997432

2.  使用最小最大缩放器的随机森林分类器：
    *   准确率：0.8597609561752988
    *   召回率：0.8597609561752988
    *   精确率：0.8598505668925382
    *   F1 分数：0.859751161105364

3.  使用标准缩放器的随机森林分类器：
    *   准确率：0.8565737051792829
    *   召回率：0.8565737051792829
    *   精确率：0.8567487405300459
    *   F1 分数：0.8565545792446166

4.  以下是三个输出结果的比较：
    *   准确率：使用最小最大缩放器的随机森林分类器取得了最高的准确率 0.8597609561752988，其次是鲁棒缩放器（0.8581673306772908）和标准缩放器（0.8565737051792829）。
    *   召回率：三种特征缩放方法的召回率值相似，只有轻微差异。最小最大缩放器和鲁棒缩放器具有最高的召回率值 0.8597609561752988，而标准缩放器的召回率略低，为 0.8565737051792829。
    *   精确率：同样，三种特征缩放方法的精确率值也相当接近。最小最大缩放器具有最高的精确率 0.8598505668925382，其次是鲁棒缩放器（0.8582565163154559）和标准缩放器（0.8567487405300459）。
    *   F1 分数：F1 分数也显示出特征缩放方法之间的差异极小。最小最大缩放器具有最高的 F1 分数 0.859751161105364，其次是鲁棒缩放器（0.8581574242997432）和标准缩放器（0.8565545792446166）。

总体而言，所有三种特征缩放方法在准确率、召回率、精确率和 F1 分数方面都产生了相似的性能。最小最大缩放器在准确率、精确率和 F1 分数方面略优于其他方法，但差异相对较小。需要注意的是，随机森林分类器的性能可能因数据集和具体问题而异，因此建议尝试不同的特征缩放方法，以找到最适合特定任务的方法。

![Image](img/image112.png)
**图 3.27** 使用标准缩放器的决策树分类器的学习曲线、可扩展性和性能

![Image](img/image113.png)
**图 3.28** 使用标准缩放器的随机森林分类器的混淆矩阵、真实值与预测值图、ROC 曲线和决策边界

### 使用梯度提升预测每日收益率

#### 步骤 1：在三种特征缩放方法上运行梯度提升（GB）

```python
gbt = GradientBoostingClassifier(n_estimators = 200, max_depth=20, subsample=0.8, max_features=0.2, random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = valuerun_model('GradientBoosting Classifier', gbt, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

以下是代码的逐步解释：

1.  初始化 `GradientBoostingClassifier`：
    使用特定的超参数初始化 `GradientBoostingClassifier`，包括估计器数量（200）、每棵树的最大深度（20）、子采样比例（0.8）、要考虑的最大特征数（0.2）以及用于可重复性的随机状态（2021）。

2.  遍历 `feature_scaling` 字典：
    对于每种特征缩放方法（存储在 `fc_name` 中）及其对应的数据划分（`X_train`, `X_test`, `y_train`, `y_test`），执行以下步骤：

3.  运行梯度提升分类器：
    *   调用 `run_model()` 函数，使用当前的特征缩放方法训练和评估 `GradientBoosting` 分类器。
    *   向 `run_model()` 函数传递以下参数：
        *   模型名称：'GradientBoosting Classifier'
        *   分类器对象：`gbt`（`GradientBoostingClassifier` 实例）
        *   训练和测试数据：`X_train`, `X_test`, `y_train`, `y_test`
        *   特征缩放方法名称：`fc_name`
        *   设置 `proba=True` 以获取类别概率作为输出。

4.  对 `feature_scaling` 字典中的每种特征缩放方法重复上述步骤。

每次运行的输出将提供 `GradientBoosting` 分类器在每种特征缩放方法下的性能指标，包括准确率、召回率、精确率和 F1 分数。此代码的目的是使用提供的数据划分，比较 `GradientBoosting` 分类器在不同特征缩放方法下的性能。通过遍历 `feature_scaling` 字典，它确保模型针对每种特征缩放方法进行训练和评估，从而可以全面比较其结果。

使用鲁棒缩放器的结果如图 3.29 – 3.30 所示。

**使用鲁棒缩放器的输出**：
```
GradientBoosting Classifier
Robust Scaler
accuracy: 0.8573705179282869
recall: 0.8573705179282869
precision: 0.8573716066361643
f1: 0.8573705179282869
              precision    recall  f1-score   support

           0       0.86      0.86      0.86       628
           1       0.86      0.86      0.86       627

    accuracy                           0.86      1255
   macro avg       0.86      0.86      0.86      1255
weighted avg       0.86      0.86      0.86      1255
```

让我们分析结果：
*   准确率：模型的准确率为 0.857，这意味着它正确预测了测试集中约 85.7%样本的类别标签。
*   召回率：召回率分数，也称为真阳性率或灵敏度，为 0.857。这表明模型能够正确识别约 85.7%的正类样本。
*   精确率：精确率分数为 0.857，表明当模型预测一个样本为正类时，其正确率约为 85.7%。
*   F1 分数：F1 分数是精确率和召回率的调和平均值。在这种情况下，F1 分数也是 0.857，表明精确率和召回率之间取得了平衡的性能。

观察精确率、召回率和 F1 分数，我们可以看到它们在正类和负类上具有一致的值，表明模型在预测两个类别时都表现良好。

关于混淆矩阵分析：
*   对于正类（1）：精确率、召回率和 F1 分数均为 0.86，表明模型在预测和正确识别正类样本方面具有相似的性能。
*   对于负类（0）：精确率、召回率和 F1 分数也为 0.86，表明模型在预测和正确识别负类样本方面具有相似的性能。

总体而言，模型的性能非常平衡，在两个类别上都实现了相似的准确率、精确率、召回率和 F1 分数。这表明使用鲁棒缩放器特征缩放方法，模型在预测目标变量方面是有效的。

![Image](img/image114.png)
**图 3.29** 使用鲁棒缩放器的梯度提升分类器的混淆矩阵、真实值与预测值图、ROC 曲线和决策边界

![Image](img/image115.png)
**图 3.30** 使用鲁棒缩放器的梯度提升分类器的学习曲线、可扩展性和性能

**使用最小最大缩放器的输出**：
```
GradientBoosting Classifier
MinMax Scaler
accuracy: 0.8605577689243028
recall: 0.8605577689243028
precision: 0.8607612668285174
f1: 0.860536517467449
              precision    recall  f1-score   support

           0       0.85      0.87      0.86       628
           1       0.87      0.85      0.86       627

    accuracy                           0.86      1255
   macro avg       0.86      0.86      0.86      1255
weighted avg       0.86      0.86      0.86      1255
```

使用最小最大缩放器的结果如图 3.31 – 3.32 所示。

让我们分析结果：




### 准确率、召回率、精确率与 F1 分数分析

*   **准确率**：模型的准确率为 0.861，表明它在测试集中正确预测了约 86.1%样本的类别标签。

*   **召回率**：召回率分数（衡量真阳性率或灵敏度）为 0.861。这意味着模型能够正确识别约 86.1%的正类样本。

*   **精确率**：精确率分数为 0.861，表明当模型预测一个样本为正类时，其正确率约为 86.1%。

*   **F1 分数**：F1 分数是精确率和召回率的调和平均数，为 0.861。这表明精确率和召回率之间取得了平衡。

精确率、召回率和 F1 分数值在正类和负类中保持一致，表明模型在预测两个类别时表现均衡。

#### 逐类分析

分析每个类别的精确率、召回率和 F1 分数：

*   **正类 (1)**：精确率、召回率和 F1 分数均为 0.87，表明模型在预测和正确识别正类样本方面表现相似。

*   **负类 (0)**：精确率、召回率和 F1 分数也均为 0.87，表明模型在预测和正确识别负类样本方面表现相似。

总体而言，模型表现出均衡的性能，在两个类别上实现了相似的准确率、精确率、召回率和 F1 分数。这表明使用 MinMax Scaler 特征缩放方法，模型能有效预测目标变量。

![Image](img/image116.png)
**图 3.31** 使用 MinMax Scaler 的 GB 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

![Image](img/image117.png)
**图 3.32** 使用 MinMax Scaler 的 GB 分类器的学习曲线、可扩展性和性能

### 使用标准缩放器的输出

```
GradientBoosting Classifier
Standard Scaler
accuracy: 0.850996015936255
recall: 0.850996015936255
precision: 0.8509967181361665
f1: 0.8509958267273694
              precision    recall  f1-score   support
           0       0.85      0.85      0.85       628
           1       0.85      0.85      0.85       627
    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

使用标准缩放器缩放的结果如图 3.33 – 3.34 所示。让我们分析结果：

*   **准确率**：模型的准确率为 0.851，表明它在测试集中正确预测了约 85.1%样本的类别标签。

*   **召回率**：召回率分数（衡量真阳性率或灵敏度）为 0.851。这意味着模型能够正确识别约 85.1%的正类样本。

*   **精确率**：精确率分数为 0.851，表明当模型预测一个样本为正类时，其正确率约为 85.1%。

*   **F1 分数**：F1 分数是精确率和召回率的调和平均数，为 0.851。这表明精确率和召回率之间取得了平衡。

精确率、召回率和 F1 分数值在正类和负类中保持一致，表明模型在预测两个类别时表现均衡。

#### 逐类分析

分析每个类别的精确率、召回率和 F1 分数：

*   **正类 (1)**：精确率、召回率和 F1 分数均为 0.85，表明模型在预测和正确识别正类样本方面表现相似。

*   **负类 (0)**：精确率、召回率和 F1 分数也均为 0.85，表明模型在预测和正确识别负类样本方面表现相似。

总体而言，模型表现出均衡的性能，在两个类别上实现了相似的准确率、精确率、召回率和 F1 分数。这表明使用 Standard Scaler 特征缩放方法，模型能有效预测目标变量。

### 缩放方法比较

基于这些结果，我们可以得出以下观察：

*   **准确率**：MinMax Scaler 取得了最高的准确率（0.861），Robust Scaler 紧随其后（0.857）。Standard Scaler 的准确率略低，为 0.851。

*   **精确率、召回率和 F1 分数**：所有三种缩放方法产生的精确率、召回率和 F1 分数值相似，只有轻微差异。MinMax Scaler 在这些指标上取得了最高值，表明其在预测两个类别方面性能更好。Robust Scaler 和 Standard Scaler 的性能略低，但仍具有可比性。

总体而言，MinMax Scaler 在三种缩放方法中产生了最佳结果，实现了最高的准确率以及相似的精确率、召回率和 F1 分数值。Robust Scaler 表现出相似的性能，而 Standard Scaler 性能略低，但仍展示了合理的准确率和均衡的精确率与召回率。

需要注意的是，不同缩放方法的有效性可能因数据集和具体问题而异。因此，建议尝试多种缩放技术，以确定最适合特定任务的方法。

![Image](img/image118.png)
**图 3.33** 使用 Standard Scaler 的 GB 分类器的学习曲线、可扩展性和性能

![Image](img/image119.png)
**图 3.34** 使用 Standard Scaler 的 GB 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

### 使用极端梯度提升预测日收益率

#### 步骤 1：在三种特征缩放上运行极端梯度提升 (XGB)

```python
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    xgb = XGBClassifier(n_estimators=200, max_depth=20, random_state=2021, use_label_encoder=False, eval_metric='mlogloss')
    run_model('XGBoost Classifier', xgb, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

以下是每次迭代中发生情况的逐步解释：

1.  循环遍历 `feature_scaling` 字典中的每个项，将键赋值给变量 `fc_name`，将值赋值给变量 `value`。

2.  与当前键关联的值 (`value`) 被解包为四个变量：`X_train`、`X_test`、`y_train` 和 `y_test`。这些变量分别代表训练和测试特征数据集 (`X_train` 和 `X_test`) 以及训练和测试标签数据集 (`y_train` 和 `y_test`)。

3.  创建一个 `XGBoost` 分类器 (`XGBClassifier`) 实例并赋值给变量 `xgb`。该分类器配置了特定参数：
    *   `n_estimators`：集成中的树的数量（此处为 200）。
    *   `max_depth`：集成中每棵树的最大深度（此处为 20）。
    *   `random_state`：用于可重复性的随机种子（此处为 2021）。
    *   `use_label_encoder`：是否对目标变量使用标签编码（设置为 `False` 以避免警告）。
    *   `eval_metric`：训练期间要优化的评估指标（此处为多类对数损失）。

4.  使用以下参数调用 `run_model()` 函数：
    *   `'XGBoost Classifier'`：模型的名称。
    *   `xgb`：`XGBoost` 分类器实例。
    *   `X_train`、`X_test`、`y_train`、`y_test`：训练和测试数据集。
    *   `fc_name`：特征缩放名称。
    *   `proba=True`：指示是否使用概率进行预测的标志。

5.  此函数调用训练 `XGBoost` 分类器，进行预测，评估其性能，并使用指定的特征缩放技术生成可视化和评估指标。

6.  循环进入下一次迭代，对 `feature_scaling` 字典中的每个特征缩放技术重复上述步骤。




总而言之，这段代码片段遍历了不同的特征缩放技术，并使用指定参数为每种技术训练和评估一个`XGBoost`分类器。`run_model()`函数被调用并传入相应参数，以执行每次迭代的训练、评估和可视化任务。

使用鲁棒缩放器的结果如图 3.35 – 3.36 所示。

**使用鲁棒缩放器的输出**：
```
XGBoost Classifier
Robust Scaler
accuracy: 0.846215139442231
recall: 0.846215139442231
precision: 0.8462236387782204
f1: 0.8462145536029545
              precision    recall  f1-score   support

           0       0.85      0.84      0.85       628
           1       0.84      0.85      0.85       627

    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

使用鲁棒缩放器的`XGBoost`分类器达到了约 0.8462 的准确率，这意味着它在测试数据集中正确预测了约 84.62%样本的类别。

查看精确率值，我们看到分类器对类别 0 的精确率为 0.85，对类别 1 的精确率为 0.84。精确率代表模型正确识别正例的能力，因此这些值表明分类器在预测两个类别方面都表现得相对较好。

召回率值表示模型从实际正例中正确识别正例的能力。类别 0 的召回率为 0.84，而类别 1 为 0.85。这些值表明模型在识别两个类别方面的表现相似。

F1 分数将精确率和召回率结合成一个单一指标，对于两个类别也相当相似，值为 0.85。这表明模型在两个类别上的精确率和召回率之间取得了平衡。

总体而言，该模型表现出相对较好的性能，两个类别的精确率、召回率和 F1 分数都相似。0.8462 的准确率表明模型在对测试样本进行分类时表现良好。

![Image](img/image120.png)
**图 3.35** 使用鲁棒缩放器的 XGB 分类器的混淆矩阵、真实值与预测值图、ROC 曲线和决策边界

![Image](img/image121.png)
**图 3.36** 使用鲁棒缩放器的 GB 分类器的学习曲线、可扩展性和性能

**使用最小最大缩放器的输出**：
```
XGBoost Classifier
MinMax Scaler
accuracy: 0.853386454183267
recall: 0.853386454183267
precision: 0.853386454183267
f1: 0.853386454183267
              precision    recall  f1-score   support

           0       0.85      0.85      0.85       628
           1       0.85      0.85      0.85       627

    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

使用最小最大缩放器的结果如图 3.37 – 3.38 所示。

使用最小最大缩放器的`XGBoost`分类器达到了约 0.8534 的准确率，表明它在测试数据集中正确预测了约 85.34%样本的类别。

两个类别均为 0.85 的精确率值表明，模型在正确识别两个类别的正例方面表现相似。

同样，两个类别均为 0.85 的召回率值表明，模型在从实际正例中正确识别两个类别的正例方面同样有效。

两个类别均为 0.85 的 F1 分数表明模型在两个类别上的精确率和召回率之间取得了平衡。

总体指标，如准确率和宏平均/加权平均 F1 分数，也与特定类别的指标一致，突显了模型在两个类别上的平衡性能。

总而言之，使用`MinMax`缩放器的`XGBoost`分类器表现出良好的性能，在两个类别上实现了相似的精确率、召回率和 F1 分数。0.8534 的准确率表明模型在对测试样本进行分类时表现良好。

![Image](img/image122.png)
**图 3.37** 使用最小最大缩放器的 XGB 分类器的混淆矩阵、真实值与预测值图、ROC 曲线和决策边界

![Image](img/image123.png)
**图 3.38** 使用最小最大缩放器的 GB 分类器的学习曲线、可扩展性和性能

**使用标准缩放器的输出**：
```
XGBoost Classifier
Standard Scaler
accuracy: 0.8494023904382471
recall: 0.8494023904382471
precision: 0.8494034690280213
f1: 0.8494023904382471
              precision    recall  f1-score   support

           0       0.85      0.85      0.85       628
           1       0.85      0.85      0.85       627

    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

使用标准缩放器缩放的结果如图 3.39 – 3.40 所示。

让我们来分解分析：

*   **准确率**：准确率指标衡量模型预测的整体正确性。在这种情况下，报告的准确率为 0.8494023904382471，这意味着模型在评估数据集中正确预测了约 84.94%样本的类别标签。

*   **召回率**：召回率，也称为灵敏度或真阳性率，代表模型正确识别正例的能力。此处报告的召回率值为 0.8494023904382471，表明模型正确识别了约 84.94%的正例。

*   **精确率**：精确率衡量的是被预测为正例的实例中有多少是真正的正例。提供的精确率值为 0.8494034690280213，表明在所有被预测为正例的实例中，约有 84.94%实际上是真正的正例。

*   **F1 分数**：F1 分数是精确率和召回率的调和平均数，提供了两者之间的平衡度量。这里的 F1 分数报告为 0.8494023904382471，表明精确率和召回率之间取得了平衡。

接下来，分类报告提供了每个类别的这些指标细分：

*   **类别 0**：类别 0 的精确率、召回率和 F1 分数均报告为约 0.85。这意味着模型在正确预测类别 0 实例方面达到了相似的性能水平。

*   **类别 1**：同样，类别 1 的精确率、召回率和 F1 分数也均约为 0.85。这表明模型在识别类别 1 实例方面表现同样出色。

支持列表示每个类别中的样本数量，类别 0 为 628，类别 1 为 627。

此外，还提供了宏平均和加权平均：

*   **宏平均**：宏平均计算所有类别指标的平均值，对每个类别赋予相同的权重。在这种情况下，精确率、召回率和 F1 分数的宏平均约为 0.85，与各个类别的值一致。

*   **加权平均**：加权平均通过考虑每个类别的支持度（样本数量）来计算指标的平均值。它在考虑类别不平衡的同时提供了整体度量。在这种情况下，精确率、召回率和 F1 分数的加权平均约为 0.85，同样与各个类别的值一致。

总体而言，使用标准缩放器预处理的`XGBoost`分类器达到了良好的性能水平，两个类别的准确率、精确率、召回率和 F1 分数均约为 0.85。

**比较**：

*   **准确率**：最小最大缩放器产生了最高的准确率 0.8534，其次是标准缩放器，准确率为 0.8494。鲁棒缩放器达到了最低的准确率 0.8462。

*   **召回率**：所有三个模型都达到了相似的召回率值，表明它们在正确识别正例方面表现同样出色。

*   **精确率**：所有三个模型的精确率值几乎相同，约为 0.85。这意味着模型产生的真阳性预测与总阳性预测的比率相似。

*   **F1 分数**：同样，所有三个模型的 F1 分数非常接近，表明精确率和召回率之间取得了平衡。




### 类别 0 指标
三个模型在类别 0 上的精确率、召回率和 F1 分数保持一致，均约为 0.85。这表明模型在正确识别类别 0 的实例时表现出相似的性能。

### 类别 1 指标
三个模型在类别 1 上的精确率、召回率和 F1 分数也相似，均在 0.85 左右。这表明模型在正确识别类别 1 的实例时表现同样出色。

总体而言，三种缩放技术（Robust Scaler、MinMax Scaler 和 Standard Scaler）产生的模型性能相当。MinMax Scaler 的准确率略高于其他两种技术，而 Robust Scaler 的准确率最低。然而，准确率的差异相对较小。三个模型的精确率、召回率和 F1 分数相似，表明在不同缩放技术下性能保持一致。

![Image](img/image124.png)
**图 3.39** 使用标准缩放器的 XGB 分类器的学习曲线、可扩展性和性能

![Image](img/image125.png)
**图 3.40** 使用标准缩放器的 XGB 分类器的混淆矩阵、真实值与预测值对比图、ROC 和决策边界

### 使用多层感知机预测每日收益率

#### 步骤 1：在三种特征缩放上运行多层感知机（MLP）

```python
mlp = MLPClassifier(random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('MLP Classifier', mlp, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

让我们分解一下步骤：

1.  **定义 MLPClassifier：**
    代码首先创建一个 `MLPClassifier` 模型的实例，并将 `random_state` 参数初始化为 2021。`random_state` 确保了结果的可复现性。

2.  **遍历 `feature_scaling` 字典：**
    代码使用 for 循环遍历 `feature_scaling` 字典中的项。它假设该字典包含以特征缩放技术为键、对应的训练-测试数据划分为值的条目。

3.  **提取训练-测试数据：**
    在循环内部，代码提取当前特征缩放技术的训练-测试数据划分。它将值分配给变量 `X_train`、`X_test`、`y_train` 和 `y_test`。

4.  **调用 `run_model()` 函数：**
    然后代码调用 `run_model` 函数，并传递以下参数：
    *   `'MLP Classifier'`：一个字符串，指示所使用的分类器名称。
    *   `mlp`：之前创建的 `MLPClassifier` 实例。
    *   `X_train`、`X_test`、`y_train`、`y_test`：当前特征缩放技术的训练-测试数据划分。
    *   `fc_name`：当前特征缩放技术的名称。
    *   `proba=True`：此参数表示 `run_model()` 函数除了返回类别标签外，还应返回预测概率。

5.  **对每种特征缩放技术重复操作：**
    循环继续遍历剩余的特征缩放技术，对每种技术重复步骤 3 和 4。

此代码的目的是评估使用不同特征缩放技术的 `MLPClassifier` 模型。看起来 `run_model()` 函数负责拟合模型、进行预测并评估其性能。通过遍历 `feature_scaling` 字典并为每种技术调用 `run_model` 函数，代码使得比较模型在不同特征缩放条件下的性能成为可能。

使用 Robust Scaler 的结果如图 3.41 – 3.42 所示。

### 使用 Robust Scaler 的输出

```
MLP Classifier
Robust Scaler
accuracy: 0.8629482071713147
recall: 0.8629482071713147
precision: 0.8636674767601689
f1: 0.8628775127316705
              precision    recall  f1-score   support

           0       0.85      0.89      0.87       628
           1       0.88      0.84      0.86       627

    accuracy                           0.86      1255
   macro avg       0.86      0.86      0.86      1255
weighted avg       0.86      0.86      0.86      1255
```

输出分析如下：

*   **准确率：** 使用 Robust Scaler 的 `MLP Classifier` 模型达到了 0.8629 的准确率。这表明模型在评估数据集中正确预测了大约 86.29% 的实例类别。
*   **召回率：** 召回率衡量模型正确识别特定类别实例的能力。在这种情况下，模型对类别 0 和类别 1 都达到了 0.8629 的召回率。这意味着模型正确识别了属于每个类别的大约 86.29% 的实例。
*   **精确率：** 精确率量化了模型将实例正确分类为正类的能力。`MLP Classifier` 模型达到了 0.8637 的精确率，表明被分类为正类的实例中约有 86.37% 是正确的。
*   **F1 分数：** F1 分数是精确率和召回率的调和平均值，提供了模型性能的整体度量。`MLP Classifier` 模型达到了 0.8629 的 F1 分数，表明精确率和召回率之间取得了平衡。
*   **按类别指标：** 查看每个类别的精确率、召回率和 F1 分数，模型在分类类别 1 的实例时表现略优于类别 0。类别 0 的精确率、召回率和 F1 分数分别为 0.85、0.89 和 0.87。对于类别 1，相应的值分别为 0.88、0.84 和 0.86。
*   **宏平均和加权平均：** 宏平均是精确率、召回率和 F1 分数的未加权平均值，独立计算每个类别。在这种情况下，宏平均精确率、召回率和 F1 分数均约为 0.86。加权平均考虑了每个类别的支持度（实例数量）。由于类别 0 和类别 1 的支持度相同（分别为 628 和 627），因此在这种情况下加权平均等同于宏平均。

总体而言，使用 Robust Scaler 的 `MLP Classifier` 模型达到了相对较高的准确率、召回率、精确率和 F1 分数，表明其在预测评估数据集的正确类别标签方面是有效的。模型在分类类别 1 的实例时表现略优于类别 0，这从精确率、召回率和 F1 分数值中可以看出。

![Image](img/image126.png)
**图 3.41** 使用鲁棒缩放器的 MLP 分类器的混淆矩阵、真实值与预测值对比图、ROC 和决策边界

![Image](img/image127.png)
**图 3.42** 使用鲁棒缩放器的 MLP 分类器的学习曲线、可扩展性和性能

### 使用 MinMax Scaler 的输出

```
MLP Classifier
MinMax Scaler
accuracy: 0.7227091633466135
recall: 0.7227091633466135
precision: 0.7231436321573107
f1: 0.722566130410589
              precision    recall  f1-score   support

           0       0.71      0.75      0.73       628
           1       0.73      0.70      0.72       627

    accuracy                           0.72      1255
   macro avg       0.72      0.72      0.72      1255
weighted avg       0.72      0.72      0.72      1255
```

使用 MinMax Scaler 的结果如图 3.43 – 3.44 所示。

输出分析如下：

*   **准确率：** 使用 MinMax Scaler 的 `MLP Classifier` 模型达到了 0.7227 的准确率。这表明模型在评估数据集中正确预测了大约 72.27% 的实例类别。
*   **召回率：** 召回率衡量模型正确识别特定类别实例的能力。在这种情况下，模型对类别 0 和类别 1 都达到了 0.7227 的召回率。这意味着模型正确识别了属于每个类别的大约 72.27% 的实例。
*   **精确率：** 精确率量化了模型将实例正确分类为正类的能力。`MLP Classifier` 模型达到了 0.7231 的精确率，表明被分类为正类的实例中约有 72.31% 是正确的。
*   **F1 分数：** F1 分数是精确率和召回率的调和平均值，提供了模型性能的整体度量。`MLP Classifier` 模型达到了 0.7226 的 F1 分数，表明精确率和召回率之间取得了平衡。





### 各类别指标
类别 0 的精确率、召回率和 F1 分数分别为 0.71、0.75 和 0.73。类别 1 的相应值为 0.73、0.70 和 0.72。从类别 0 更高的精确率和召回率值可以看出，模型在分类类别 0 的实例时表现略优于类别 1。

### 宏平均与加权平均
宏平均精确率、召回率和 F1 分数均约为 0.72。考虑每个类别的支持度（实例数量）的加权平均值也约为 0.72。

总体而言，使用`MinMax Scaler`的`MLP Classifier`模型在准确率、召回率、精确率和 F1 分数方面达到了中等水平。模型在分类类别 0 的实例时表现略优于类别 1。值得注意的是，使用`MinMax Scaler`的模型性能低于之前使用`Robust Scaler`的模型，这表明特征缩放技术的选择可能会影响模型的性能。

![Image](img/image128.png)
**图 3.43** 使用 MinMax 缩放器的 MLP 分类器的学习曲线、可扩展性和性能

![Image](img/image129.png)
**图 3.44** 使用 MinMax 缩放器的 MLP 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

### 使用 Standard Scaler 的输出
`MLP Classifier`
`Standard Scaler`
accuracy: 0.848605577689243
recall: 0.848605577689243
precision: 0.848605577689243
f1: 0.848605577689243
```
precision recall f1-score support
0 0.85 0.85 0.85 628
1 0.85 0.85 0.85 627
accuracy 0.85 1255
macro avg 0.85 0.85 0.85 1255
weighted avg 0.85 0.85 0.85 1255
```
使用 Standard Scaler 缩放的结果如图 3.45 – 3.46 所示。输出分析如下：

*   **准确率：** 使用`Standard Scaler`的`MLP Classifier`模型达到了 0.8486 的准确率。这表明模型在评估数据集中对大约 84.86%的实例预测了正确的类别。
*   **召回率：** 召回率衡量模型正确识别特定类别实例的能力。在这种情况下，模型对类别 0 和类别 1 都达到了 0.8486 的召回率。这意味着模型正确识别了属于每个类别的大约 84.86%的实例。
*   **精确率：** 精确率量化了模型将实例正确分类为正类的能力。`MLP Classifier`模型达到了 0.8486 的精确率，表明被分类为正类的实例中大约有 84.86%是正确的。
*   **F1 分数：** F1 分数是精确率和召回率的调和平均值，提供了模型性能的整体度量。`MLP Classifier`模型达到了 0.8486 的 F1 分数，表明精确率和召回率之间取得了平衡。
*   **各类别指标：** 类别 0 和类别 1 的精确率、召回率和 F1 分数均约为 0.85。这表明模型在分类两个类别的实例时表现相似。
*   **宏平均与加权平均：** 宏平均精确率、召回率和 F1 分数均约为 0.85。考虑每个类别的支持度（实例数量）的加权平均值也约为 0.85。

总体而言，使用`Standard Scaler`的`MLP Classifier`模型在准确率、召回率、精确率和 F1 分数方面达到了相对较高的水平。模型在分类两个类别的实例时表现一致，表明其在进行预测时是有效的。使用`Standard Scaler`的此模型性能与之前使用`Robust Scaler`和`MinMax Scaler`的模型相当。

让我们比较你提供的三个`MLP Classifier`输出，每个输出使用不同的特征缩放技术：`Robust Scaler`、`MinMax Scaler`和`Standard Scaler`。以下是输出的详细分析：

1.  **使用 Robust Scaler 的 MLP 分类器：**
    *   准确率：0.8629
    *   召回率：0.8629
    *   精确率：0.8637
    *   F1 分数：0.8629

2.  **使用 MinMax Scaler 的 MLP 分类器：**
    *   准确率：0.7227
    *   召回率：0.7227
    *   精确率：0.7231
    *   F1 分数：0.7226

3.  **使用 Standard Scaler 的 MLP 分类器：**
    *   准确率：0.8486
    *   召回率：0.8486
    *   精确率：0.8486
    *   F1 分数：0.8486

4.  **比较：**
    *   **准确率：** 使用`Robust Scaler`的`MLP Classifier`达到了最高的准确率（0.8629），其次是`Standard Scaler`（0.8486）和`MinMax Scaler`（0.7227）。这表明使用`Robust Scaler`的模型在预测正确类别标签方面总体表现更好。
    *   **召回率：** 三个模型的召回率值相对相似，`Robust Scaler`达到了 0.8629 的召回率，其次是`MinMax Scaler`（0.7227）和`Standard Scaler`（0.8486）。召回率衡量正确识别特定类别实例的能力。
    *   **精确率：** 同样，三个模型的精确率值也相对相似。使用`Robust Scaler`和`Standard Scaler`的模型达到了相同的精确率（0.8486），而使用`MinMax Scaler`的模型精确率略低（0.7231）。精确率量化了将实例正确分类为正类的能力。
    *   **F1 分数：** 模型之间的 F1 分数也相似，`Robust Scaler`和`Standard Scaler`达到了相同的 F1 分数 0.8486，而`MinMax Scaler`的 F1 分数略低，为 0.7226。F1 分数是精确率和召回率的调和平均值，提供了模型性能的整体度量。

总体而言，使用`Robust Scaler`的`MLP Classifier`表现最佳，在三个模型中达到了最高的准确率、精确率和 F1 分数。`Standard Scaler`的表现也相对较好，而`MinMax Scaler`在所有评估指标上的性能都较低。这表明特征缩放技术的选择可能对模型的性能产生显著影响，在这种情况下，`Robust Scaler`产生了最佳结果。

![Image](img/image130.png)
**图 3.45** 使用 Standard 缩放器的 MLP 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

![Image](img/image131.png)
**图 3.46** 使用 Standard 缩放器的 MLP 分类器的学习曲线、可扩展性和性能

## 使用轻量级梯度提升机预测日收益率

### 步骤 1：在三种特征缩放上运行轻量级梯度提升机（LGBM）

```python
lgbm = LGBMClassifier(max_depth = 20, n_estimators=500, subsample=0.8, random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = valuerun_model('Lightgbm Classifier', lgbm, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

提供的代码正在执行以下步骤：

1.  **初始化 LightGBM 分类器模型：**
    使用特定参数（如`max_depth`、`n_estimators`、`subsample`和`random_state`）实例化`LGBMClassifier`类。这些参数决定了`LightGBM`模型的行为。例如，`max_depth`设置树的最大深度，`n_estimators`设置提升迭代次数，`subsample`设置用于训练每棵树的样本比例，`random_state`设置用于可重复性的随机种子。

2.  **循环遍历特征缩放技术：**
    代码使用 for 循环遍历`feature_scaling`字典中的项目。每个项目代表一种特征缩放技术（`fc_name`）及其相关的训练和测试数据（`value`）。

3.  **提取训练和测试数据：**
    在循环的每次迭代中，从`value`变量中提取训练和测试数据。数据包括特征的`X_train`和`X_test`，以及相应标签的`y_train`和`y_test`。

4.  **运行 LightGBM 分类器模型：**
    使用以下参数调用`run_model`函数：
    *   模型名称：'Lightgbm Classifier'
    *   模型实例：`lgbm`（初始化的`LightGBM Classifier`模型）





### 1. 评估与输出

*   `run_model()` 函数使用提供的训练数据对 `LightGBM` 模型进行训练，对测试数据进行预测或计算类别概率，并评估模型的性能。
*   评估的输出，包括准确率、召回率、精确率和 F1 分数等指标，会为每个特征缩放技术（`fc_name`）显示。

通过迭代不同的特征缩放技术并在每种技术上运行 `LightGBM` 分类器模型，此代码允许比较模型在不同特征缩放设置下的性能。

#### 1.1 使用 Robust Scaler 的输出

使用 Robust Scaler 的结果如图 3.47 – 3.48 所示。

```
Lightgbm Classifier
Robust Scaler
accuracy: 0.8494023904382471
recall: 0.8494023904382471
precision: 0.8494030865672658
f1: 0.849402199205737
              precision    recall  f1-score   support

           0       0.85      0.85      0.85       628
           1       0.85      0.85      0.85       627

    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

模型的准确率为 0.8494，这意味着它正确预测了大约 84.94% 实例的日收益率。召回率（衡量模型正确识别正例的能力）也是 0.8494。这表明模型在精确率和召回率之间取得了良好的平衡。

精确率 0.8494 意味着在所有被预测为正例的实例中，大约 84.94% 实际上是正的日收益率。F1 分数（同时考虑精确率和召回率）也是 0.8494。这表明模型在精确率和召回率之间具有良好的平衡。

**分类报告：**

*   对于类别 0（负日收益率），精确率、召回率和 F1 分数均为 0.85。这表明模型在预测负日收益率方面表现良好。
*   对于类别 1（正日收益率），精确率、召回率和 F1 分数也均为 0.85。这表明模型在预测正日收益率方面表现良好。

宏平均和加权平均指标提供了模型在两个类别上性能的总体摘要。在这种情况下，宏平均和加权平均的精确率、召回率和 F1 分数均为 0.85。

总体而言，使用 Robust Scaler 特征缩放技术的 `LightGBM` 分类器在预测日收益率方面取得了稳定且平衡的性能。该模型在正负日收益率上都表现出良好的准确率、精确率、召回率和 F1 分数，表明其在预测股票市场趋势方面的有效性。

![Image](img/image132.png)
**图 3.47** 使用 Robust Scaler 的 LGBM 分类器的学习曲线、可扩展性和性能

![Image](img/image133.png)
**图 3.48** 使用 Robust Scaler 的 LGBM 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

#### 1.2 使用 MinMax Scaler 的输出

使用 MinMax Scaler 的结果如图 3.49 – 3.50 所示。

```
Lightgbm Classifier
MinMax Scaler
accuracy: 0.850996015936255
recall: 0.850996015936255
precision: 0.8510192482806648
f1: 0.8509941238329837
              precision    recall  f1-score   support

           0       0.85      0.85      0.85       628
           1       0.85      0.85      0.85       627

    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

模型的准确率为 0.8510，表明它正确预测了大约 85.10% 实例的日收益率。召回率（衡量模型正确识别正例的能力）也是 0.8510。这表明模型在捕捉正日收益率方面表现良好。

精确率 0.8510 表明在所有被预测为正例的实例中，大约 85.10% 实际上是正的日收益率。F1 分数（同时考虑精确率和召回率）也是 0.8510。这表明模型在精确率和召回率之间具有良好的平衡。

**分类报告：**

*   对于类别 0（负日收益率），精确率、召回率和 F1 分数均为 0.85。这表明模型在预测负日收益率方面表现良好。
*   对于类别 1（正日收益率），精确率、召回率和 F1 分数也均为 0.85。这表明模型在预测正日收益率方面表现良好。

宏平均和加权平均指标提供了模型在两个类别上性能的总体摘要。在这种情况下，宏平均和加权平均的精确率、召回率和 F1 分数均为 0.85。

![Image](img/image134.png)
**图 3.49** 使用 MinMax Scaler 的 LGBM 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

![Image](img/image135.png)
**图 3.50** 使用 MinMax Scaler 的 LGBM 分类器的学习曲线、可扩展性和性能

总体而言，使用 MinMax Scaler 特征缩放技术的 `LightGBM` 分类器在预测日收益率方面取得了稳定且平衡的性能。该模型在正负日收益率上都表现出良好的准确率、精确率、召回率和 F1 分数，表明其在预测股票市场趋势方面的有效性。

#### 1.3 使用 Standard Scaler 的输出

使用 Standard Scaler 缩放的结果如图 3.51 – 3.52 所示。

```
Lightgbm Classifier
Standard Scaler
accuracy: 0.851792828685259
recall: 0.851792828685259
precision: 0.851792828685259
f1: 0.851792828685259
              precision    recall  f1-score   support

           0       0.85      0.85      0.85       628
           1       0.85      0.85      0.85       627

    accuracy                           0.85      1255
   macro avg       0.85      0.85      0.85      1255
weighted avg       0.85      0.85      0.85      1255
```

模型的准确率为 0.8518，表明它正确预测了大约 85.18% 实例的日收益率。召回率（衡量模型正确识别正例的能力）也是 0.8518。这表明模型在捕捉正日收益率方面表现良好。

精确率 0.8518 表明在所有被预测为正例的实例中，大约 85.18% 实际上是正的日收益率。F1 分数（同时考虑精确率和召回率）也是 0.8518。这表明模型在精确率和召回率之间具有良好的平衡。

**分类报告：**

*   对于类别 0（负日收益率），精确率、召回率和 F1 分数均为 0.85。这表明模型在预测负日收益率方面表现良好。
*   对于类别 1（正日收益率），精确率、召回率和 F1 分数也均为 0.85。这表明模型在预测正日收益率方面表现良好。




宏平均和加权平均指标提供了模型在两个类别上性能的总体概要。在这种情况下，宏平均和加权平均的精确率、召回率和 F1 分数均为 0.85。

总体而言，采用标准缩放器特征缩放技术的 LightGBM 分类器在预测日收益率方面取得了稳定且均衡的性能。该模型在正负日收益率上均表现出良好的准确率、精确率、召回率和 F1 分数，表明其在预测股市趋势方面是有效的。

![Image](img/image136.png)
**图 3.51** 使用标准缩放器的 LGBM 分类器的学习曲线、可扩展性和性能

![Image](img/image137.png)
**图 3.52** 使用标准缩放器的 LGBM 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

观察准确率指标，三个模型取得了相似的结果，数值在 0.8494 到 0.8518 之间。这表明它们正确预测了大约 84.94%到 85.18%实例的日收益率。

对于召回率、精确率和 F1 分数，三个模型都取得了大约 0.85 的相同值。这表明它们在捕捉正负日收益率方面表现一致。

比较缩放技术，我们可以看到所有三种技术（鲁棒缩放器、最小最大缩放器和标准缩放器）在 LightGBM 分类器上产生了相似的性能。模型在准确率、召回率、精确率和 F1 分数方面的差异很小。

因此，根据这些指标，在这种情况下，特征缩放技术的选择似乎对模型性能没有显著影响。值得注意的是，这些结果是针对当前数据集和问题的。在其他情况下，特征缩放技术的选择可能会产生更明显的影响。

总体而言，LightGBM 分类器在所有三种缩放技术上都表现出稳定且均衡的性能，表明其在预测股市趋势方面是有效的。

### 使用高斯混合模型预测日收益率

#### 步骤 1：在三种特征缩放上运行高斯混合模型 (GMM)

```python
gm = GaussianMixture(n_components=2, random_state=100)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('Gaussian Mixture Classifier', gm, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

以下是该过程的逐步解释，不包括代码：

1.  它创建了一个具有两个分量和指定随机状态的高斯混合分类器 (`GaussianMixture`)。该分类器用于使用高斯混合模型对数据分布进行建模。

2.  它有一个名为 `feature_scaling` 的字典，其中包含不同的特征缩放技术及其对应的训练-测试数据划分。每种技术在字典中都与一个键值对相关联。

3.  它遍历 `feature_scaling` 字典中的每种特征缩放技术。

4.  在每次迭代中，提取相应的训练-测试数据划分。这些划分用于训练和评估高斯混合分类器。

5.  使用训练数据训练高斯混合分类器。它学习高斯混合模型的参数以拟合数据分布。

6.  然后使用训练好的模型预测测试数据的标签或概率。

7.  使用各种指标（如准确率、精确率、召回率和 F1 分数）评估高斯混合分类器的性能。这些指标衡量分类器预测的标签或概率与测试数据中真实值的匹配程度。

8.  获得每种特征缩放技术的结果，包括准确率、精确率、召回率和 F1 分数，并可能存储或显示以供进一步分析。

通过比较每种特征缩放技术获得的结果，您可以评估不同缩放方法对高斯混合分类器性能的影响。这种比较有助于理解特征缩放在提高模型准确率和其他评估指标方面的有效性。

使用鲁棒缩放器的结果如图 3.53 – 3.54 所示。

**使用鲁棒缩放器的输出**：

```
Gaussian Mixture Classifier
Robust Scaler
accuracy: 0.5139442231075697
recall: 0.5139442231075697
precision: 0.5170229554574302
f1: 0.48951825085944084
              precision    recall  f1-score   support

           0       0.51      0.73      0.60       628
           1       0.52      0.30      0.38       627

    accuracy                           0.51      1255
   macro avg       0.52      0.51      0.49      1255
weighted avg       0.52      0.51      0.49      1255
```

根据输出：

*   使用的模型是高斯混合分类器，它采用高斯混合模型来捕捉底层数据分布。

*   应用的特征缩放技术是鲁棒缩放器。鲁棒缩放是一种通过移除中位数并根据四分位距缩放数据来缩放特征的方法，使其对异常值更具抵抗力。

*   分类器的性能指标如下：
    1.  准确率：0.5139（或 51.39%）
    2.  召回率：0.5139（或 51.39%）
    3.  精确率：0.5170（或 51.70%）
    4.  F1 分数：0.4895（或 48.95%）

*   分类报告提供了每个类别（0 和 1）的精确率、召回率和 F1 分数的细分，以及每个类别的支持数（实例数量）。

*   对于类别 0，精确率为 0.51，表示 51% 的预测实例是正确的，而召回率为 0.73，表示 73% 的类别 0 的实际实例被正确识别。类别 0 的 F1 分数（精确率和召回率的调和平均值）为 0.60。

*   对于类别 1，精确率为 0.52，表示 52% 的预测实例是正确的，而召回率为 0.30，表示只有 30% 的类别 1 的实际实例被正确识别。类别 1 的 F1 分数为 0.38。

*   模型的整体准确率为 0.5139，表明模型做出的预测中大约有 51.39% 是正确的。

*   精确率、召回率和 F1 分数的宏平均是通过计算所有类别的这些指标的平均值得出的。在这种情况下，宏平均 F1 分数为 0.49，表示分类器的整体性能。

*   精确率、召回率和 F1 分数的加权平均通过考虑每个类别的实例数量来考虑类别不平衡。加权平均 F1 分数为 0.49。

总体而言，使用鲁棒缩放器的高斯混合分类器的性能似乎相对较低。模型在两个类别上取得了相似的精确率和召回率，但分数不是很高。F1 分数也相对较低，表明模型在两个类别上难以在精确率和召回率之间找到良好的平衡。值得注意的是，进一步分析和与其他模型或缩放技术进行比较将有助于确定给定数据集的最佳方法。

![Image](img/image138.png)
**图 3.53** 使用鲁棒缩放器的 GMM 分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

![Image](img/image139.png)
**图 3.54** 使用鲁棒缩放器的 GMM 分类器的学习曲线、可扩展性和性能

**使用最小最大缩放器的输出**：

```
Gaussian Mixture Classifier
MinMax Scaler
accuracy: 0.5171314741035856
recall: 0.5171314741035856
precision: 0.5211064708445798
f1: 0.49211634663389753
              precision    recall  f1-score   support

           0       0.51      0.74      0.60       628
           1       0.53      0.30      0.38       627

    accuracy                           0.52      1255
   macro avg       0.52      0.52      0.49      1255
weighted avg       0.52      0.52      0.49      1255
```

使用最小最大缩放器的结果如图 3.55 – 3.56 所示。

根据输出：

*   使用的模型是高斯混合分类器，它采用高斯混合模型来捕捉底层数据分布。




### 特征缩放与模型性能

*   应用的特征缩放技术是 `MinMax Scaler`。`MinMax scaling` 是一种将特征缩放到固定范围（通常在 0 和 1 之间）的方法，通过减去最小值并除以特征的范围来实现。

*   分类器的性能指标如下：

1.  准确率：0.5171（或 51.71%）
2.  召回率：0.5171（或 51.71%）
3.  精确率：0.5211（或 52.11%）
4.  F1 分数：0.4921（或 49.21%）

*   分类报告提供了每个类别（0 和 1）的精确率、召回率和 F1 分数的细分，以及每个类别的支持数（实例数量）。

*   对于类别 0，精确率为 0.51，表示 51% 的预测实例是正确的，而召回率为 0.74，表示 74% 的类别 0 的实际实例被正确识别。F1 分数是精确率和召回率的调和平均值，类别 0 的 F1 分数为 0.60。

*   对于类别 1，精确率为 0.53，表示 53% 的预测实例是正确的，而召回率为 0.30，表示只有 30% 的类别 1 的实际实例被正确识别。类别 1 的 F1 分数为 0.38。

*   模型的整体准确率为 0.5171，表示模型做出的预测中约有 51.71% 是正确的。

*   精确率、召回率和 F1 分数的宏平均值是通过计算所有类别的这些指标的平均值得出的。在这种情况下，宏平均 F1 分数为 0.49，表示分类器的整体性能。

*   精确率、召回率和 F1 分数的加权平均值通过考虑每个类别的实例数量来考虑类别不平衡。加权平均 F1 分数为 0.49。

与之前使用 `Robust Scaler` 的输出相比，使用 `MinMax Scaler` 的高斯混合分类器的性能相似。该模型在类别 1 上实现了略高的精确率和召回率，但整体 F1 分数仍然较低。准确率和宏平均 F1 分数也相似。需要注意的是，进一步分析和与其他模型或缩放技术的比较将有助于确定给定数据集的最佳方法。

![Image](img/image140.png)
**图 3.55** 使用 `MinMax Scaler` 的 GMM 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界。

![Image](img/image141.png)
**图 3.56** 使用 `MinMax Scaler` 的 GMM 分类器的学习曲线、可扩展性和性能。

### 使用标准缩放器的输出

**使用标准缩放器的输出**：
```
Gaussian Mixture Classifier
Standard Scaler
accuracy: 0.5147410358565737
recall: 0.5147410358565737
precision: 0.5180383394439959
f1: 0.4901680766201956
              precision    recall  f1-score   support
           0       0.51      0.73      0.60       628
           1       0.53      0.30      0.38       627
    accuracy                           0.51      1255
   macro avg       0.52      0.51      0.49      1255
weighted avg       0.52      0.51      0.49      1255
```

使用标准缩放器缩放的结果如图 3.57 – 3.58 所示。

基于输出：

*   使用的模型是高斯混合分类器，它采用高斯混合模型来捕获底层数据分布。

*   应用的特征缩放技术是 `Standard Scaler`。标准缩放通过减去均值并除以特征的标准差，将特征转换为具有零均值和单位方差。

*   分类器的性能指标如下：

1.  准确率：0.5147（或 51.47%）
2.  召回率：0.5147（或 51.47%）
3.  精确率：0.5180（或 51.80%）
4.  F1 分数：0.4902（或 49.02%）

*   分类报告提供了每个类别（0 和 1）的精确率、召回率和 F1 分数的细分，以及每个类别的支持数（实例数量）。

*   对于类别 0，精确率为 0.51，表示 51% 的预测实例是正确的，而召回率为 0.73，表示 73% 的类别 0 的实际实例被正确识别。F1 分数是精确率和召回率的调和平均值，类别 0 的 F1 分数为 0.60。

*   对于类别 1，精确率为 0.53，表示 53% 的预测实例是正确的，而召回率为 0.30，表示只有 30% 的类别 1 的实际实例被正确识别。类别 1 的 F1 分数为 0.38。

*   模型的整体准确率为 0.5147，表示模型做出的预测中约有 51.47% 是正确的。

*   精确率、召回率和 F1 分数的宏平均值是通过计算所有类别的这些指标的平均值得出的。在这种情况下，宏平均 F1 分数为 0.49，表示分类器的整体性能。

*   精确率、召回率和 F1 分数的加权平均值通过考虑每个类别的实例数量来考虑类别不平衡。加权平均 F1 分数为 0.49。

![Image](img/image142.png)
**图 3.57** 使用 `Standard Scaler` 的 GMM 分类器的学习曲线、可扩展性和性能。

与之前使用 `Robust Scaler` 和 `MinMax Scaler` 的输出相比，使用 `Standard Scaler` 的高斯混合分类器的性能相似。该模型在类别 0 上实现了略高的精确率和召回率，但整体 F1 分数仍然较低。准确率和宏平均 F1 分数也相似。需要注意的是，进一步分析和与其他模型或缩放技术的比较将有助于确定给定数据集的最佳方法。

![Image](img/image143.png)
**图 3.58** 使用 `Standard Scaler` 的 GMM 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界。

### 使用额外树预测日收益

#### 步骤 1：在三种特征缩放上运行额外树（ET）分类器

```python
extra = ExtraTreesClassifier(n_estimators=200, random_state=100)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('Extra Trees Classifier', extra, X_train, X_test, y_train, y_test, fc_name, proba=True)
```

以下是对您提供的代码的逐步解释：

1.  `extra = ExtraTreesClassifier(n_estimators=200, random_state=100)`：在此行中，实例化了一个具有 200 个估计器和随机状态 100 的额外树分类器模型。额外树分类器是一种集成学习方法，它在数据集的不同子样本上拟合多个决策树，并平均预测以提高准确性。

2.  代码然后使用 `for fc_name, value in feature_scaling.items():` 进入循环。此循环遍历 `feature_scaling` 字典中的每个项目。

3.  在循环内部，`X_train, X_test, y_train, y_test = value` 用于将当前字典项目的值解包到单独的变量中。这些值表示应用特定特征缩放技术后的训练和测试数据。

4.  调用 `run_model('Extra Trees Classifier', extra, X_train, X_test, y_train, y_test, fc_name, proba=True)` 来执行名为 `run_model` 的函数或方法。此函数在提供的数据上运行额外树分类器模型并计算各种评估指标。传递给此函数的参数包括模型（`extra`）、训练和测试数据（`X_train`, `X_test`, `y_train`, `y_test`）、特征缩放技术的名称（`fc_name`）以及 `proba=True`，表示应返回概率预测。

5.  `run_model()` 函数可能在训练数据上拟合额外树分类器模型，在测试数据上进行预测，并计算准确率、召回率、精确率和 F1 分数等评估指标。它还可能生成一个分类报告，提供每个类别和整体性能的这些指标的细分。

6.  循环继续到下一次迭代，并为 `feature_scaling` 字典中存在的每个特征缩放技术重复该过程。




运行此代码，你将获得 `Extra Trees Classifier` 模型在提供的训练和测试数据上使用不同特征缩放技术的评估结果。

### 使用 Robust Scaler 的输出

使用 robust scaler 的结果如图 3.59 – 3.60 所示。

```
Extra Trees Classifier
Robust Scaler
accuracy: 0.8406374501992032
recall: 0.8406374501992032
precision: 0.8406912073918082
f1: 0.8406301647950328
              precision    recall  f1-score   support

           0       0.84      0.85      0.84       628
           1       0.84      0.83      0.84       627

    accuracy                           0.84      1255
   macro avg       0.84      0.84      0.84      1255
weighted avg       0.84      0.84      0.84      1255
```

输出是 `Extra Trees Classifier` 模型在数据集上使用 `Robust Scaler` 特征缩放技术的评估结果。让我们分析一下输出：

*   **准确率**：模型的准确率为 0.8406，表明它正确预测了测试集中约 84.06% 样本的类别标签。
*   **召回率**：两个类别（0 和 1）的召回率（也称为灵敏度或真正例率）均为 0.8406。这意味着模型正确识别了 84.06% 属于类别 0 的样本和 84.06% 属于类别 1 的样本。
*   **精确率**：两个类别的精确率均为 0.8407，这意味着在模型预测为属于特定类别的所有样本中，有 84.07% 实际上是真正例。
*   **F1 分数**：两个类别的 F1 分数均为 0.8406。F1 分数是精确率和召回率的调和平均数，提供了这两个指标之间的平衡。它表明了模型在精确率和召回率方面的整体性能。
*   **分类报告**：分类报告提供了每个类别精确率、召回率和 F1 分数的更详细细分。对于类别 0，精确率、召回率和 F1 分数均为 0.84，表明性能均衡。同样，对于类别 1，精确率、召回率和 F1 分数也均为 0.84。
*   **支持数**：分类报告中的支持列表示每个类别中的样本数量。在这种情况下，有 628 个样本属于类别 0，627 个样本属于类别 1。
*   **宏平均**：宏平均计算两个类别的平均精确率、召回率和 F1 分数。在这种情况下，宏平均精确率、召回率和 F1 分数均为 0.84。
*   **加权平均**：加权平均计算平均精确率、召回率和 F1 分数，同时考虑每个类别中的样本数量。在这种情况下，加权平均精确率、召回率和 F1 分数均为 0.84。

总体而言，使用 `Robust Scaler` 特征缩放技术的 `Extra Trees Classifier` 模型取得了均衡的性能，两个类别的精确率、召回率和 F1 分数相似。0.8406 的准确率表明模型的预测相当准确。

![Image](img/image144.png)
**图 3.59** 使用 robust scaler 的 ET 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

![Image](img/image145.png)
**图 3.60** 使用 robust scaler 的 ET 分类器的学习曲线、可扩展性和性能

### 使用 MinMax Scaler 的输出

使用 minmax scaler 的结果如图 3.61 – 3.62 所示。

```
Extra Trees Classifier
MinMax Scaler
accuracy: 0.8398406374501992
recall: 0.8398406374501992
precision: 0.8398477952143638
f1: 0.8398394171953623
              precision    recall  f1-score   support

           0       0.84      0.84      0.84       628
           1       0.84      0.84      0.84       627

    accuracy                           0.84      1255
   macro avg       0.84      0.84      0.84      1255
weighted avg       0.84      0.84      0.84      1255
```

输出是 `Extra Trees Classifier` 模型在数据集上使用 `MinMax Scaler` 特征缩放技术的评估结果。让我们分析一下输出：

*   **准确率**：模型的准确率为 0.8398，表明它正确预测了测试集中约 83.98% 样本的类别标签。
*   **召回率**：两个类别（0 和 1）的召回率（也称为灵敏度或真正例率）均为 0.8398。这意味着模型正确识别了 83.98% 属于类别 0 的样本和 83.98% 属于类别 1 的样本。
*   **精确率**：两个类别的精确率均为 0.8398，这意味着在模型预测为属于特定类别的所有样本中，有 83.98% 实际上是真正例。
*   **F1 分数**：两个类别的 F1 分数均为 0.8398。F1 分数是精确率和召回率的调和平均数，提供了这两个指标之间的平衡。它表明了模型在精确率和召回率方面的整体性能。
*   **分类报告**：分类报告提供了每个类别精确率、召回率和 F1 分数的更详细细分。对于类别 0，精确率、召回率和 F1 分数均为 0.84，表明性能均衡。同样，对于类别 1，精确率、召回率和 F1 分数也均为 0.84。
*   **支持数**：分类报告中的支持列表示每个类别中的样本数量。在这种情况下，有 628 个样本属于类别 0，627 个样本属于类别 1。
*   **宏平均**：宏平均计算两个类别的平均精确率、召回率和 F1 分数。在这种情况下，宏平均精确率、召回率和 F1 分数均为 0.84。
*   **加权平均**：加权平均计算平均精确率、召回率和 F1 分数，同时考虑每个类别中的样本数量。在这种情况下，加权平均精确率、召回率和 F1 分数均为 0.84。

总体而言，使用 `MinMax Scaler` 特征缩放技术的 `Extra Trees Classifier` 模型取得了均衡的性能，两个类别的精确率、召回率和 F1 分数相似。0.8398 的准确率表明模型的预测相当准确。

![Image](img/image146.png)
**图 3.61** 使用 minmax scaler 的 ET 分类器的学习曲线、可扩展性和性能

![Image](img/image147.png)
**图 3.62** 使用 minmax scaler 的 ET 分类器的混淆矩阵、真实值与预测值图、ROC 和决策边界

### 使用 Standard Scaler 的输出

使用 standard scaler 缩放的结果如图 3.63 – 3.64 所示。

```
Extra Trees Classifier
Standard Scaler
accuracy: 0.8398406374501992
recall: 0.8398406374501992
precision: 0.8398477952143638
f1: 0.8398394171953623
              precision    recall  f1-score   support

           0       0.84      0.84      0.84       628
           1       0.84      0.84      0.84       627

    accuracy                           0.84      1255
   macro avg       0.84      0.84      0.84      1255
weighted avg       0.84      0.84      0.84      1255
```

输出是 `Extra Trees Classifier` 模型在数据集上使用 `Standard Scaler` 特征缩放技术的评估结果。让我们分析一下输出：

*   **准确率**：模型的准确率为 0.8398，表明它正确预测了测试集中约 83.98% 样本的类别标签。
*   **召回率**：两个类别（0 和 1）的召回率（也称为灵敏度或真正例率）均为 0.8398。这意味着模型正确识别了 83.98% 属于类别 0 的样本和 83.98% 属于类别 1 的样本。
*   **精确率**：两个类别的精确率均为 0.8398，这意味着在模型预测为属于特定类别的所有样本中，有 83.98% 实际上是真正例。
*   **F1 分数**：两个类别的 F1 分数均为 0.8398。F1 分数是精确率和召回率的调和平均数，提供了这两个指标之间的平衡。它表明了模型在精确率和召回率方面的整体性能。
*   **分类报告**：分类报告提供了每个类别精确率、召回率和 F1 分数的更详细细分。对于类别 0，精确率、召回率和 F1 分数均为 0.84，表明性能均衡。同样，对于类别 1，精确率、召回率和 F1 分数也均为 0.84。




*   支持度：分类报告中的支持度列表示每个类别的样本数量。在此案例中，有 628 个样本属于类别 0，627 个样本属于类别 1。

*   宏平均：宏平均计算了两个类别的精确率、召回率和 F1 分数的平均值。在此案例中，宏平均的精确率、召回率和 F1 分数均为 0.84。

*   加权平均：加权平均在计算精确率、召回率和 F1 分数的平均值时，考虑了每个类别的样本数量。在此案例中，加权平均的精确率、召回率和 F1 分数均为 0.84。

总体而言，采用标准缩放器特征缩放技术的极端随机树分类器模型取得了平衡的性能，两个类别的精确率、召回率和 F1 分数相似。0.8398 的准确率表明模型在预测方面具有相当高的准确性。

![Image](img/image148.png)
**图 3.63** 采用标准缩放器的极端随机树分类器的学习曲线、可扩展性和性能

![Image](img/image149.png)
**图 3.64** 采用标准缩放器的极端随机树分类器的混淆矩阵、真实值与预测值对比图、ROC 曲线和决策边界

让我们比较和分析采用不同特征缩放技术的极端随机树分类器的三个输出结果：

*   稳健缩放器：
    *   准确率：0.8406
    *   召回率：0.8406
    *   精确率：0.8407
    *   F1 分数：0.8406

*   最小最大缩放器：
    *   准确率：0.8398
    *   召回率：0.8398
    *   精确率：0.8398
    *   F1 分数：0.8398

*   标准缩放器：
    *   准确率：0.8398
    *   召回率：0.8398
    *   精确率：0.8398
    *   F1 分数：0.8398

从以上分析中，我们可以观察到以下几点：

1.  准确率：三种特征缩放技术的准确率值相似，范围在 0.8398 到 0.8406 之间。这表明模型在预测类别标签时达到了相似的整体准确率水平。

2.  召回率：三种特征缩放技术的召回率值也相似，范围在 0.8398 到 0.8406 之间。这表明模型在正确识别正实例（类别 1）和负实例（类别 0）方面具有相似的能力。

3.  精确率：三种特征缩放技术的精确率值同样相似，范围在 0.8398 到 0.8407 之间。这表明模型在预测正实例时表现出一致的精确率水平。

4.  F1 分数：三种特征缩放技术的 F1 分数也相似，范围在 0.8398 到 0.8406 之间。F1 分数同时考虑了精确率和召回率，提供了模型性能的平衡度量。

总而言之，采用稳健缩放器、最小最大缩放器和标准缩放器的极端随机树分类器模型在准确率、召回率、精确率和 F1 分数方面产生了可比的结果。对于这个特定的分类器，这些特征缩放技术在性能上没有显著差异。

这是 `amazon.py` 的最终版本：




## 亚马逊数据分析脚本

### 导入库

```python
import numpy as np
import pandas as pd
import matplotlib
import matplotlib.pyplot as plt
import seaborn as sns
import datetime as dt
sns.set_style('darkgrid')
from sklearn.preprocessing import LabelEncoder
import warnings
warnings.filterwarnings('ignore')
import os
import plotly.graph_objs as go
import joblib
import itertools
from sklearn.metrics import roc_auc_score, roc_curve, explained_variance_score
from sklearn.model_selection import cross_val_score
from statsmodels.tsa.seasonal import seasonal_decompose as season
from sklearn.metrics import mean_squared_error, mean_absolute_error
from sklearn.metrics import accuracy_score, balanced_accuracy_score
from sklearn.model_selection import train_test_split, RandomizedSearchCV, GridSearchCV, StratifiedKFold
from sklearn.preprocessing import StandardScaler, MinMaxScaler, RobustScaler
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier, ExtraTreesClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.ensemble import AdaBoostClassifier, GradientBoostingClassifier
from xgboost import XGBClassifier
from sklearn.neural_network import MLPClassifier
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler, LabelEncoder, OneHotEncoder
from sklearn.metrics import confusion_matrix, accuracy_score, recall_score, precision_score
from sklearn.metrics import classification_report, f1_score, plot_confusion_matrix
from catboost import CatBoostClassifier
from lightgbm import LGBMClassifier
from imblearn.over_sampling import SMOTE
from sklearn.model_selection import learning_curve
from mlxtend.plotting import plot_decision_regions
from sklearn.decomposition import PCA
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor
from sklearn.tree import DecisionTreeRegressor
from sklearn.svm import SVR
from sklearn.pipeline import make_pipeline
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsRegressor
from sklearn.ensemble import AdaBoostRegressor
from sklearn.ensemble import GradientBoostingRegressor
from xgboost import XGBRegressor
from lightgbm import LGBMRegressor
from catboost import CatBoostRegressor
from sklearn.neural_network import MLPRegressor
from statsmodels.tsa.holtwinters import ExponentialSmoothing
from statsmodels.tsa.stattools import adfuller, acf, pacf
from statsmodels.tsa.arima_model import ARIMA
from pmdarima.utils import decomposed_plot
from pmdarima.arima import decompose
from pmdarima import auto_arima
from sklearn.linear_model import LassoCV
from sklearn.linear_model import RidgeCV
from sklearn.mixture import GaussianMixture
```

### 数据加载与初步检查

```python
curr_path = os.getcwd()
df = pd.read_csv(curr_path + "/Amazon.csv")
```

#### 检查数据形状

```python
print(df.shape)
```

#### 读取列名

```python
print("Data Columns --> ", list(df.columns))
```

#### 检查空值

```python
print(df.isnull().sum())
print('Total number of null values: ', df.isnull().sum().sum())
```

#### 绘制空值分布

```python
missing = df.isna().sum().reset_index()
missing.columns = ['features', 'total_missing']
missing['percent'] = (missing['total_missing'] / len(df)) * 100
missing.index = missing['features']
del missing['features']
plt.figure(figsize=(15, 8))
missing['total_missing'].plot(kind='bar')
plt.title('Missing Values Count', fontsize=25)
```

#### 打印与 `Adj Close` 列的相关系数

```python
all_corr = df.corr().abs()['Adj Close'].sort_values(ascending=False)
print(all_corr.to_string())
```

#### 绘制所有特征的配对相关图

```python
sns.pairplot(df)
plt.tight_layout()
```

### 特征工程

#### 提取日期特征

```python
df['Date'] = pd.to_datetime(df['Date'])
df['Day'] = df['Date'].dt.weekday
df['Month'] = df['Date'].dt.month
df['Year'] = df['Date'].dt.year
df['Week'] = df['Date'].dt.week
df['Quarter'] = df['Date'].dt.quarter
```

#### 设置 `Date` 列为索引

```python
df = df.set_index("Date")
print(df.head(10).to_string())
```

#### 检查数据集信息

```python
print(df.info())
```

#### 使用热力图绘制特征间相关性

```python
fig, ax = plt.subplots(figsize=(20, 10))
mask = np.triu(np.ones_like(df.corr(), dtype=np.bool))
sns.heatmap(df.corr(), annot=True, cmap="Reds", mask=mask, linewidth=0.5)
```

### 数据可视化

#### 创建用于可视化的虚拟数据框

```python
df_dummy = df.copy()
```

#### 将数字转换为有意义的字符串

```python
days = {0: 'Sunday', 1: 'Monday', 2: 'Tuesday', 3: 'Wednesday',
        4: 'Thursday', 5: 'Friday', 6: 'Saturday'}
df_dummy['Day'] = df_dummy['Day'].map(days)

months = {1: 'January', 2: 'February', 3: 'March', 4: 'April',
          5: 'May', 6: 'June', 7: 'July', 8: 'August', 9: 'September',
          10: 'October', 11: 'November', 12: 'December'}
df_dummy['Month'] = df_dummy['Month'].map(months)

quarters = {1: 'Jan-March', 2: 'April-June', 3: 'July-Sept',
            4: 'Oct-Dec'}
df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)

print(df_dummy.head(10).to_string())
```

#### 定义绘制饼图和条形图的函数

```python
def plot_pie_bar_chart(df, var, title=""):
    plt.figure(figsize=(20, 10))
    plt.subplot(121)
    label_list = list(df[var].value_counts().index)
    df[var].value_counts().plot.pie(autopct="%1.1f%%",
                                    colors=sns.color_palette("prism", 7),
                                    startangle=60, labels=label_list,
                                    wedgeprops={"linewidth": 2, "edgecolor": "k"},
                                    shadow=True, textprops={'fontsize': 25})
    plt.title("Case distribution of " + var + " variable " + title, fontsize=25)
    plt.subplot(122)
    ax = df[var].value_counts().plot(kind="barh", color={"salmon"})
    for i, j in enumerate(df[var].value_counts().values):
        ax.text(.7, i, j, weight="bold", fontsize=30)
    plt.title("Count of " + var + " cases " + title, fontsize=30)
    plt.show()
```

#### 绘制 `Year` 的案例分布

```python
plot_pie_bar_chart(df_dummy, "Year")
```

#### 绘制 `Day` 的案例分布

```python
plot_pie_bar_chart(df_dummy, "Day")
```

#### 绘制 `Month` 的案例分布

```python
plot_pie_bar_chart(df_dummy, "Month")
```

#### 绘制 `Quarter` 的案例分布

```python
plot_pie_bar_chart(df_dummy, "Quarter")
```

#### 绘制 `Open` 与 `Volume` 与 `Year` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="Open", y="Volume", hue="Year", palette="deep", ax=ax1)
```

#### 绘制 `Low` 与 `Volume` 与 `Month` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="Low", y="Volume", hue="Month", palette="deep", ax=ax1)
```

#### 绘制 `Adj Close` 与 `Volume` 与 `Quarter` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="Adj Close", y="Volume", hue="Quarter", palette="deep", ax=ax1)
```

#### 绘制 `High` 与 `Volume` 与 `Day` 的散点分布

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df_dummy, x="High", y="Volume", hue="Day", palette="deep", ax=ax1)
```

#### 定义绘制分组数据分布的函数

```python
def plot_group(df, title=""):
    plt.figure(figsize=(20, 10))
    plt.subplot(121)
    label_list = list(df.index)
    df.plot.pie(autopct="%1.1f%%",
                colors=sns.color_palette("prism", 7),
                startangle=60, labels=label_list,
                wedgeprops={"linewidth": 2, "edgecolor": "k"},
                shadow=True, textprops={'fontsize': 16})
    plt.title(title, fontsize=25)
    plt.subplot(122)
    ax = df.plot(kind="barh", color={"salmon"})
    for i, j in enumerate(df.values):
        ax.text(.7, i, j, weight="bold", fontsize=15)
    plt.title(title, fontsize=25)
    plt.show()
```

#### 绘制哪一年交易量最大

```python
plot_group(df_dummy.groupby('Year')['Volume'].sum(), "The distribution of Volume by Year")
```

#### 绘制一周中哪几天交易量最大

```python
plot_group(df_dummy.groupby('Day')['Volume'].sum(), "The distribution of Volume by Day")
```

#### 绘制哪个月交易量最大

```python
plot_group(df_dummy.groupby('Month')['Volume'].sum(), "The distribution of volume by Month")
```

#### 绘制哪个季度交易量最大

```python
plot_group(df_dummy.groupby('Quarter')['Volume'].sum(), "The distribution of volume by Quarter")
```

#### 在堆叠条形图中添加标签

```python
def put_label_stacked_bar(ax, fontsize):
    # patches 是图表内的所有元素
    for rect in ax.patches:
        # 查找所有元素的位置
        height = rect.get_height()
        width = rect.get_width()
        x = rect.get_x()
        y = rect.get_y()
        # 条形的高度是数据值，可用作标签
        label_text = f'{height:.0f}'
        # ax.text(x, y, text)
        label_x = x + width / 2
        label_y = y + height / 2
        # 仅在高度大于指定值时绘制
        if height > 0:
            ax.text(label_x, label_y, label_text,
                    ha='center', va='center',
                    weight="bold", fontsize=fontsize)
```



## 数据分析与可视化

### 数据分布与统计描述

#### 变量分布绘图函数

`dist_one_vs_another_plot(df, cat1, cat2, ax1, title="")` 函数用于绘制一个变量相对于另一个变量的分布图。

```python
cmap = plt.cm.Blues
cmap1 = plt.cm.coolwarm_r
group_by_stat = df.groupby([cat1, cat2]).size()
group_by_stat.unstack().plot(kind='bar', stacked=True, ax=ax1, grid=True)
ax1.set_title('Stacked Bar Plot of ' + cat1 + ' (number of cases) ' + title, fontsize=20)
ax1.set_ylabel('Number of Cases', fontsize=20)
ax1.set_xlabel(cat1, fontsize=20)
put_label_stacked_bar(ax1, 17)
plt.show()
```

#### 统计描述

打印数据的统计描述。

```python
print(df.describe().T.to_string())
```

#### 直方图分布函数

`hist_dist(df, feat, num_bin, lower, upper, ax1)` 函数用于绘制特征的直方图分布。

```python
plt.subplots_adjust(wspace=0.25, hspace=0.25)
sns.histplot(data=df, x=feat, ax=ax1, kde=True, bins=num_bin, line_kws={'lw': 5})
ax1.set_title('Histogram Distribution of ' + feat, fontsize=25)
ax1.set_xlabel(feat, fontsize=20)
ax1.set_ylabel('Count', fontsize=20)
for p in ax1.patches:
    color = '#75bbfd' if (lower <= p.get_height() <= upper) else '#ff796c'
    p.set_facecolor(color)
    ax1.annotate(format(p.get_height(), '.0f'),
                 (p.get_x() + p.get_width() / 2., p.get_height()),
                 ha='center', va='center', xytext=(0, 10),
                 weight="bold", fontsize=20,
                 textcoords='offset points')
```

### 特征分类

#### 分类 High 特征

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_High"] = pd.cut(df_dummy["High"],
                              [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 分类 Low 特征

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Low"] = pd.cut(df_dummy["Low"],
                             [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 分类 Open 特征

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Open"] = pd.cut(df_dummy["Open"],
                              [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 分类 Close 特征

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Close"] = pd.cut(df_dummy["Close"],
                               [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 分类 Adj Close 特征

```python
labels = ['0-200', '200-500', '500-750', '750-1000', '1000-3000']
df_dummy["Cat_Adj_Close"] = pd.cut(df_dummy["Adj Close"],
                                   [0, 200, 500, 750, 1000, 3000], labels=labels)
```

#### 分类 Volume 特征

```python
labels = ['400k-2M', '2M-10M', '10M-50M', '50M-100M', '100M-200M']
df_dummy["Cat_Volume"] = pd.cut(df_dummy["Volume"],
                                [400000, 2000000, 10000000, 50000000, 100000000, 200000000],
                                labels=labels)
```

### 特征分布可视化

#### High 特征直方图与分类分布

```python
fig, axs = plt.subplots(2, figsize=(25, 20), facecolor='#fbe7dd')
# 绘制 High 特征的直方图分布
hist_dist(df, 'High', 50, 400, 750, axs[0])
# 绘制分类后的 High 变量与分类后的 Volume 变量的堆叠条形图
dist_one_vs_another_plot(df_dummy, 'Cat_Volume', 'Cat_High', axs[1])
```

#### Adj Close 特征直方图与分类分布

```python
fig, axs = plt.subplots(2, figsize=(25, 20), facecolor='#fbe7dd')
# 绘制 Adj Close 特征的直方图分布
hist_dist(df, 'Adj Close', 50, 400, 750, axs[0])
# 绘制分类后的 Adj Close 变量与分类后的 Volume 变量的堆叠条形图
dist_one_vs_another_plot(df_dummy, 'Cat_Volume', 'Cat_Adj_Close', axs[1])
```

### 年度与月度分析

#### 2007 年 Open 和 Close 特征

```python
plt.subplots(figsize=(20, 10), facecolor='#fbe7dd')
plt.xlabel('Date', fontsize=15)
plt.title("The Open and Close over year 2007", fontsize=20)
sns.lineplot(data=df_dummy[df_dummy["Year"] == 2007]["Open"], color='red', marker='d', linewidth=5)
sns.lineplot(data=df_dummy[df_dummy["Year"] == 2007]["Close"], color='blue', marker='d', linewidth=5)
plt.legend(["Open", "Close"], fontsize=20)
plt.show()
```

#### 2021 年 1-3 月 Low 和 High 特征

```python
plt.subplots(figsize=(20, 10), facecolor='#fbe7dd')
plt.xlabel('Date', fontsize=15)
plt.title("The Low and High over January-March year 2021", fontsize=20)
sns.lineplot(data=df_dummy[(df_dummy["Year"] == 2021) & (df_dummy["Quarter"] == "Jan-March")]["Low"],
             color='red', marker='d', linewidth=5)
sns.lineplot(data=df_dummy[(df_dummy["Year"] == 2021) & (df_dummy["Quarter"] == "Jan-March")]["High"],
             color='blue', marker='d', linewidth=5)
plt.legend(["Low", "high"], fontsize=20)
plt.show()
```

#### 年度平均 Adj Close

```python
fig = plt.figure(figsize=(20, 10))
plt.rcParams.update({'figure.dpi': 120})
year_data = df_dummy.resample('y').mean()
year_data["Adj Close"].plot(linewidth=5)
year_data_ewm = year_data["Adj Close"].ewm(span=5).mean()
year_data_ewm.plot(linewidth=5)
plt.title('Average Adj Close by year', fontsize=30)
plt.xlabel('Year', fontsize=20)
plt.legend(["Mean", "EWM"], fontsize=20)
```

#### 年度数据归一化

```python
cols = ["Volume", "High", "Low", "Open", "Close", "Adj Close"]
norm_data = (year_data[cols] - year_data[cols].min()) / (year_data[cols].max() - year_data[cols].min())
```

#### 归一化年度数据折线图

```python
plt.figure(figsize=(20, 10))
plt.xlabel('YEAR')
plt.title('Normalized Year-Wise Data', fontsize=25)
sns.lineplot(data=norm_data, marker='s', linewidth=5)
plt.show()
```

#### 归一化年度数据可视化函数

`plot_norm_year_wise_data(norm_data)` 函数用于绘制归一化年度数据的箱线图、小提琴图、散点图和热力图。

```python
_, ax = plt.subplots(2, 2, figsize=(50, 30), facecolor='#fbe7dd')
g = sns.boxplot(data=norm_data, ax=ax[0, 0])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The box plot of normalized year-wise data", fontsize=35)
g = sns.violinplot(data=norm_data, ax=ax[0, 1])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The violin plot of normalized year-wise data", fontsize=35)
g = sns.stripplot(data=norm_data, jitter=True, s=18, alpha=0.3, ax=ax[1, 0])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The strip plot of normalized year-wise data", fontsize=35)
g = sns.heatmap(norm_data, annot=True, cmap='Greens',
                yticklabels=norm_data.index.year, ax=ax[1, 1])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The heat map of normalized year-wise data", fontsize=35)
plt.tight_layout()
plt.show()
plot_norm_year_wise_data(norm_data)
```

#### 月度数据重采样

```python
monthly_data = df_dummy[cols].resample('m').mean()
monthly_data_ewm = monthly_data.ewm(span=5).mean()
```

#### 月度平均 Low

```python
fig = plt.figure(figsize=(30, 15))
plt.rcParams.update({'figure.dpi': 120})
monthly_data["Low"].plot(linewidth=5)
month_data_ewm = monthly_data_ewm["Low"].plot(linewidth=5)
plt.title('Average Low by month', fontsize=30)
plt.xlabel('Year', fontsize=25)
plt.legend(["Mean", "EWM"], fontsize=25)
```

#### 月度平均 Adj Close

```python
fig = plt.figure(figsize=(30, 15))
plt.rcParams.update({'figure.dpi': 120})
monthly_data["Adj Close"].plot(linewidth=5)
month_data_ewm = monthly_data_ewm["Adj Close"].plot(linewidth=5)
plt.title('Average Adj Close by month', fontsize=30)
plt.xlabel('Year', fontsize=25)
plt.legend(["Mean", "EWM"], fontsize=25)
```

#### 月份颜色映射函数

`color_month(month)` 函数根据月份返回名称和颜色。

```python
if month == 1:
    return 'January', 'blue'
elif month == 2:
    return 'February', 'green'
elif month == 3:
    return 'March', 'orange'
elif month == 4:
    return 'April', 'yellow'
elif month == 5:
    return 'May', 'red'
elif month == 6:
    return 'June', 'violet'
elif month == 7:
    return 'July', 'purple'
elif month == 8:
    return 'August', 'black'
elif month == 9:
    return 'September', 'brown'
elif month == 10:
    return 'October', 'darkblue'
elif month == 11:
    return 'November', 'grey'
else:
    return 'December', 'pink'
```

#### 月份折线图函数

`line_plot_month(month, data)` 函数绘制指定月份的折线图。

```python
label, color = color_month(month)
mdata = data[data.index.month == month]
sns.lineplot(data=mdata, label=label, color=color, marker='o', linewidth=5)
```

#### 月度特征绘图函数

`sns_plot_month(title, feat)` 函数绘制指定特征的月度折线图。

```python
plt.figure(figsize=(25, 10))
plt.title(title, fontsize=40)
plt.xlabel('YEAR', fontsize=30)
plt.ylabel(feat, fontsize=30)
for i in range(1, 13):
    line_plot_month(i, monthly_data[feat])
plt.show()
```

#### 月度 Adj Close 折线图

```python
plt.figure(figsize=(25, 10))
title = "The line plot of Adj Close"
sns_plot_month(title, "Adj Close")
```

#### 月度 Volume 折线图

```python
plt.figure(figsize=(25, 10))
title = "The line plot of Volume"
sns_plot_month(title, "Volume")
```

#### 月度数据归一化

```python
norm_data_monthly = (monthly_data - monthly_data.min()) / (monthly_data.max() - monthly_data.min())
print(norm_data_monthly.head().to_string())
```

#### 归一化月度数据折线图

```python
plt.figure(figsize=(30, 15))
plt.xlabel('YEAR', fontsize=25)
plt.title('LINE PLOT OF NORMALIZED MONTH-WISE DATA', fontsize=35)
sns.lineplot(data=norm_data_monthly, marker='s', linewidth=5)
plt.show()
```

#### 归一化月度数据可视化函数

`plot_norm_month_wise_data(norm_data, month, title)` 函数用于绘制指定月份的归一化数据的箱线图、小提琴图、散点图和折线图。

```python
label = color_month(month)[0]
data = norm_data[norm_data.index.month == month]
_, ax = plt.subplots(2, 2, figsize=(40, 20), facecolor='#fbe7dd')
g = sns.boxplot(data=data, ax=ax[0, 0])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The box plot of normalized month-wise data in " + label, fontsize=35)
g = sns.violinplot(data=data, ax=ax[0, 1])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The violin plot of normalized month-wise data in " + label, fontsize=35)
g = sns.stripplot(data=data, jitter=True, s=18, alpha=0.3, ax=ax[1, 0])
g.xaxis.get_label().set_fontsize(30)
g.set_title("The strip plot of normalized month-wise data in " + label, fontsize=35)
g = sns.lineplot(data=data, marker='s', ax=ax[1, 1], linewidth=5)
g.xaxis.get_label().set_fontsize(30)
g.set_title("The line plot of normalized month-wise data in " + label, fontsize=35)
g.set_xlabel("YEAR")
plt.suptitle(title + " in " + label, fontsize=45)
plt.subplots_adjust(top=0.9)
plt.show()
```

#### 三月归一化月度数据可视化

```python
title = "The boxplot, violinplot, stripplot, and line plot of all normalized month-wise data in March"
plot_norm_month_wise_data(norm_data_monthly, 3, title)
```

#### 一月归一化月度数据可视化（Close, High, Volume）

```python
title = "The boxplot, violinplot, stripplot, and line plot of normalized month-wise close high and volume in January"
plot_norm_month_wise_data(norm_data_monthly[["Close", "High", "Volume"]], 1, title)
```

### 技术指标

#### 计算日收益率

`compute_daily_returns(df)` 函数计算并返回日收益率值。

```python
daily_return = (df / df.shift(1)) - 1
daily_return[0] = 0
return daily_return
```

```python
df["daily_returns"] = compute_daily_returns(df["Adj Close"])
```

#### 收盘价与日收益率散点图

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df, x="Adj Close", y="daily_returns",
                hue="Year", palette="deep", ax=ax1)
```

#### 成交量与日收益率散点图

```python
fig, ax1 = plt.subplots(figsize=(15, 10))
sns.scatterplot(data=df, x="Volume", y="daily_returns",
                hue="Year", palette="deep", ax=ax1)
```

#### 计算 MACD

`calculate_MACD(df, nslow=26, nfast=12)` 函数计算 MACD。

```python
emaslow = df.ewm(span=nslow, min_periods=nslow, adjust=True, ignore_na=False).mean()
emafast = df.ewm(span=nfast, min_periods=nfast, adjust=True, ignore_na=False).mean()
dif = emafast - emaslow
MACD = dif.ewm(span=9, min_periods=9, adjust=True, ignore_na=False).mean()
return dif, MACD
```

#### 计算 RSI

`calculate_RSI(df, periods=14)` 函数计算 RSI。

```python
delta = df.diff()
up, down = delta.copy(), delta.copy()
up[up < 0] = 0
down[down > 0] = 0
rUp = up.ewm(com=periods, adjust=False).mean()
rDown = down.ewm(com=periods, adjust=False).mean().abs()
rsi = 100 - 100 / (1 + rUp / rDown)
return rsi
```

#### 计算 SMA

`calculate_SMA(df, peroids=15)` 函数计算简单移动平均线。

```python
SMA = df.rolling(window=peroids, min_periods=peroids, center=False).mean()
return SMA
```

#### 计算布林带

`calculate_BB(df, peroids=15)` 函数计算布林带。

```python
STD = df.rolling(window=peroids, min_periods=peroids, center=False).std()
SMA = calculate_SMA(df)
upper_band = SMA + (2 * STD)
lower_band = SMA - (2 * STD)
return upper_band, lower_band
```

#### 计算标准差

`calculate_stdev(df, periods=5)` 函数计算标准差。

```python
STDEV = df.rolling(periods).std()
return STDEV
```

#### 技术指标可视化

```python
fig, axes = plt.subplots(nrows=1, ncols=4, figsize=(16, 4))
stock_close = df["Adj Close"]
# 计算 Adj Close 的简单移动平均线
SMA_CLOSE = calculate_SMA(stock_close)
stock_close[:365].plot(title='GLD Moving Average', label='GLD', ax=axes[0])
SMA_CLOSE[:365].plot(label="SMA", ax=axes[0])
# 计算 Adj Close 的布林带
upper_band, lower_band = calculate_BB(stock_close)
upper_band[:365].plot(label='upper band', ax=axes[0])
lower_band[:365].plot(label='lower band', ax=axes[0])
# 计算 Adj Close 的 MACD
DIF, MACD = calculate_MACD(stock_close)
DIF[:365].plot(title='DIF and MACD', label='DIF', ax=axes[1])
MACD[:365].plot(label='MACD', ax=axes[1])
# 计算 Adj Close 的 RSI
RSI = calculate_RSI(stock_close)
RSI[:365].plot(title='RSI', label='RSI', ax=axes[2])
# 计算 Adj Close 的标准差
STDEV = calculate_stdev(stock_close)
STDEV[:365].plot(title='STDEV', label='STDEV', ax=axes[3])
axes[0].set_ylabel('Price')
axes[1].set_ylabel('Price')
axes[2].set_ylabel('Price')
axes[3].set_ylabel('Price')
axes[0].legend(loc='lower left')
axes[1].legend(loc='lower left')
axes[2].legend(loc='lower left')
axes[3].legend(loc='lower left')
```

### Open-Close 和 High-Low 差值

```python
fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(16, 4))
Open_Close = df.Open - df["Adj Close"]
Open_Close[:365].plot(title='open-close', label='open_close', ax=axes[0])
High_Low = df.High - df.Low
High_Low[:365].plot(title='high_Low', label='high_Low', ax=axes[1])
axes[0].set_ylabel('Price')
axes[1].set_ylabel('Price')
axes[0].legend(loc='lower left')
axes[1].legend(loc='lower left')
```

## 回归分析

### 准备特征和目标

```python
X = df.copy()
X['SMA'] = SMA_CLOSE
X['Upper_band'] = upper_band
X['Lower_band'] = lower_band
X['DIF'] = DIF
X['MACD'] = MACD
X['RSI'] = RSI
X['STDEV'] = STDEV
X['Open_Close'] = Open_Close
X['High_Low'] = High_Low
### 设置目标列
y_final = pd.DataFrame(X["Adj Close"])
X = X.drop(["Adj Close"], axis=1)
```

### 处理空值

```python
print(X.isnull().sum().to_string())
print('Total number of null values: ', X.isnull().sum().sum())
# 用每列的平均值填充空值
cols = list(X.columns)
for n in cols:
    X[n].fillna(X[n].mean(), inplace=True)
print(X.isnull().sum().to_string())
print('Total number of null values: ', X.isnull().sum().sum())
```

### 数据归一化

```python
scaler = MinMaxScaler()
X_minmax_data = scaler.fit_transform(X)
X_final = pd.DataFrame(columns=X.columns, data=X_minmax_data, index=X.index)
print('Shape of features : ', X_final.shape)
print('Shape of target : ', y_final.shape)
```

### 数据分割

```python
n = 90
y_final = y_final.shift(-1)
y_val = y_final[-n:-1]
y_final = y_final[:-n]
X_val = X_final[-n:-1]
X_final = X_final[:-n]
print("\n -----After process------ \n")
print('Shape of features : ', X_final.shape)
print('Shape of target : ', y_final.shape)
print(y_final.tail().to_string())
y_final = y_final.astype('float64')
split_idx = round(0.9 * len(X))
print("split_idx=", split_idx)
X_train = X_final[:split_idx]
y_train = y_final[:split_idx]
X_test = X_final[split_idx:]
y_test = y_final[split_idx:]
```

### 回归性能评估函数

`perform_regression(model, X, y, xtrain, ytrain, xtest, ytest, xval, yval, label, feat)` 函数用于评估回归模型的性能。

```python
Trr = []
Tss = []
model.fit(xtrain, ytrain)
predictions_test = model.predict(xtest)
predictions_train = model.predict(xtrain)
predictions_val = model.predict(xval)
str_label = 'RMSE using ' + label
print(str_label + f': {np.sqrt(mean_squared_error(ytest, predictions_test))}')
print("mean square error: ", mean_squared_error(ytest, predictions_test))
print("variance or r-squared: ", explained_variance_score(ytest, predictions_test))
print('ACTUAL: Avg. ' + feat + f': {df[feat].mean()}')
print('ACTUAL: Median ' + feat + f': {df[feat].median()}')
print('PREDICTED: Avg. ' + feat + f': {predictions_test.mean()}')
print('PREDICTED: Median ' + feat + f': {np.median(predictions_test)}')
# 在整个数据集上评估回归
all_pred = model.predict(X)
print("mean square error (whole dataset): ", mean_squared_error(y, all_pred))
print("variance or r-squared (whole dataset): ", explained_variance_score(y, all_pred))
# 可视化训练集结果
fig, axs = plt.subplots(3, figsize=(25, 20), facecolor='#fbe7dd')
axs[0].scatter(x=ytrain, y=predictions_train, color='blue')
axs[0].set_title('The scatter of actual versus predicted (Training set): ' + label,
                 fontweight='bold', fontsize=20)
axs[0].set_xlabel('Actual Train Set', fontsize=20)
axs[0].set_ylabel('Predicted Train Set', fontsize=20)
axs[0].plot([ytrain.min(), ytrain.max()], [ytrain.min(), ytrain.max()], 'r--', linewidth=3)
# 可视化测试集结果
axs[1].scatter(x=ytest, y=predictions_test, color='red')
axs[1].set_title('The scatter of actual versus predicted (Test set): ' + label,
                 fontweight='bold', fontsize=20)
axs[1].plot([ytest.min(), ytest.max()], [ytest.min(), ytest.max()], 'b--', linewidth=3)
axs[1].set_xlabel('Actual Test Set', fontsize=20)
axs[1].set_ylabel('Predicted Test Set', fontsize=20)
# 可视化验证集结果
axs[2].scatter(x=yval, y=predictions_val, color='red')
axs[2].set_title('The scatter of actual versus predicted (Validation set): ' + label,
                 fontweight='bold', fontsize=20)
axs[2].plot([yval.min(), yval.max()], [yval.min(), yval.max()], 'b--', linewidth=3)
axs[2].set_xlabel('Actual Validation Set', fontsize=20)
axs[2].set_ylabel('Predicted Validation Set', fontsize=20)
plt.show()
# 可视化误差密度
fig, axs = plt.subplots(figsize=(25, 10), facecolor='#fbe7dd')
sns.distplot(np.array(ytrain - predictions_train.reshape(len(ytrain), 1)),
             ax=axs, color='red', kde_kws=dict(linewidth=5))
axs.set_xlabel('Error', fontsize=20)
sns.distplot(np.array(ytest - predictions_test.reshape(len(ytest), 1)),
             ax=axs, color='blue', kde_kws=dict(linewidth=5))
sns.distplot(np.array(yval - predictions_val.reshape(len(yval), 1)),
             ax=axs, color='green', kde_kws=dict(linewidth=5))
axs.set_title('The density of training, testing, and validation errors: ' + label,
              fontsize=20, fontweight='bold')
axs.set_xlabel('Error', fontsize=20)
axs.legend(["Training Error", "Testing Error", "Validation Error"], prop={'size': 15})
# 训练数据回归直方图分布
fig, axs = plt.subplots(2, figsize=(30, 15), facecolor='#fbe7dd')
sns.histplot(predictions_train, ax=axs[0], kde=True, bins=50, color='red', line_kws={'lw': 7})
sns.histplot(ytrain, ax=axs[0], kde=True, bins=50, color='blue', line_kws={'lw': 7})
axs[0].set_title("Histogram Distribution of " + label + ' on ' + feat + ' feature on train data',
                 fontsize=20, fontweight='bold')
axs[0].set_xlabel(feat, fontsize=15)
axs[0].set_ylabel("Count", fontsize=15)
axs[0].legend(["Prediction", "Actual"], prop={'size': 15})
for p in axs[0].patches:
    axs[0].annotate(format(p.get_height(), '.0f'),
                    (p.get_x() + p.get_width() / 2., p.get_height()),
                    ha='center', va='center', xytext=(0, 10),
                    weight="bold", fontsize=20,
                    textcoords='offset points')
# 测试数据回归直方图分布
sns.histplot(predictions_test, ax=axs[1], kde=True, bins=50, color='red', line_kws={'lw': 7})
sns.histplot(ytest, ax=axs[1], kde=True, bins=50, color='blue', line_kws={'lw': 7})
axs[1].set_title("Histogram Distribution of " + label + ' on ' + feat + ' feature on test data',
                 fontsize=20, fontweight='bold')
axs[1].set_xlabel(feat, fontsize=15)
axs[1].set_ylabel("Count", fontsize=15)
axs[1].legend(["Prediction", "Actual"])
for p in axs[1].patches:
    axs[1].annotate(format(p.get_height(), '.0f'),
                    (p.get_x() + p.get_width() / 2., p.get_height()),
                    ha='center', va='center', xytext=(0, 10),
                    weight="bold", fontsize=20,
                    textcoords='offset points')
fig, axs = plt.subplots(4, figsize=(30, 30), facecolor='#fbe7dd')
axs[0].plot(X.index[:split_idx], ytrain, color="blue", linewidth=3, linestyle="-", label='Actual')
axs[0].plot(X.index[:split_idx], predictions_train, color="red", linewidth=3, linestyle="-",
            label='Predicted')
axs[0].set_title('Actual and Predicted Training Set: ' + label, fontsize=35)
axs[0].set_xlabel('Date', fontsize=20)
axs[0].set_ylabel(feat, fontsize=16)
axs[0].legend(prop={'size': 20})
axs[1].plot(X.index[split_idx:], ytest, color="blue", linewidth=3, linestyle="-", label='Actual')
axs[1].plot(X.index[split_idx:], predictions_test, color="red", linewidth=3, linestyle="-",
            label='Predicted')
axs[1].set_title('Actual and Predicted Test Set: ' + label, fontsize=35)
axs[1].set_xlabel('Date', fontsize=20)
axs[1].set_ylabel(feat, fontsize=16)
axs[1].legend(prop={'size': 20})
axs[2].plot(yval.index, yval, color="blue", linewidth=3, linestyle="-", label='Actual')
axs[2].plot(yval.index, predictions_val, color="red", linewidth=3, linestyle="-", label='Predicted')
axs[2].set_title('Actual and Predicted Validation Set (90 days forecasting): ' + label, fontsize=35)
axs[2].set_xlabel('Date', fontsize=20)
axs[2].set_ylabel(feat, fontsize=16)
axs[2].legend(prop={'size': 20})
axs[3].plot(X_final.index, y, color="blue", linewidth=3, linestyle="-", label='Actual')
axs[3].plot(X_final.index, all_pred, color="red", linewidth=3, linestyle="-", label='Predicted')
axs[3].set_title('Actual and Predicted Whole Dataset: ' + label, fontsize=35)
axs[3].set_xlabel('Date', fontsize=20)
axs[3].set_ylabel(feat, fontsize=16)
axs[3].legend(prop={'size': 20})
```

### 线性回归

```python
lin_reg = LinearRegression()
perform_regression(lin_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "Linear Regression", "Adj Close")
```

### 随机森林回归

```python
rf_reg = RandomForestRegressor(max_depth=20, random_state=0)
perform_regression(rf_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "RF Regression", "Adj Close")
```

### 决策树回归

```python
dt_reg = DecisionTreeRegressor(random_state=100)
perform_regression(dt_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "DT Regression", "Adj Close")
```

### KNN 回归

```python
knn_reg = KNeighborsRegressor(n_neighbors=7)
perform_regression(knn_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "KNN Regression", "Adj Close")
```

### Adaboost 回归

```python
ada_reg = AdaBoostRegressor(random_state=100, n_estimators=200)
perform_regression(ada_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "Adaboost Regression", "Adj Close")
```

### 梯度提升回归

```python
gb_reg = GradientBoostingRegressor(random_state=100)
perform_regression(gb_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "GB Regression", "Adj Close")
```

### 极端梯度提升回归

```python
xgb_reg = XGBRegressor(random_state=100)
perform_regression(xgb_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "XGB Regression", "Adj Close")
```

### 轻量梯度提升机回归

```python
lgbm_reg = LGBMRegressor(random_state=100)
perform_regression(lgbm_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "LGBM Regression", "Adj Close")
```

### Catboost 回归

```python
cb_reg = CatBoostRegressor(random_state=100)
perform_regression(cb_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "Catboost Regression", "Adj Close")
```

### SVR 回归

```python
svm_reg = SVR()
perform_regression(svm_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "SVR Regression", "Adj Close")
```

### MLP 回归

```python
mlp_reg = MLPRegressor(random_state=100, max_iter=1000)
perform_regression(mlp_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "MLP Regression", "Adj Close")
```

### Lasso 回归

```python
lasso_reg = LassoCV(n_alphas=1000, max_iter=3000, random_state=0)
perform_regression(lasso_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "Lasso Regression", "Adj Close")
```

### Ridge 回归

```python
ridge_reg = RidgeCV(gcv_mode='auto')
perform_regression(ridge_reg, X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val,
                   "Ridge Regression", "Adj Close")
```

## 机器学习预测日收益率

### 准备数据

```python
X = pd.read_csv(curr_path + "/Amazon.csv")
X['Date'] = pd.to_datetime(X['Date'])
X = X.set_index("Date")
X['SMA'] = SMA_CLOSE
X['Upper_band'] = upper_band
X['Lower_band'] = lower_band
X['DIF'] = DIF
X['MACD'] = MACD
X['RSI'] = RSI
X['STDEV'] = STDEV
X['Open_Close'] = Open_Close
X['High_Low'] = High_Low
#### 计算日收益率
X["daily_returns"] = compute_daily_returns(X["Adj Close"])
```

### 处理空值

```python
print(X.isnull().sum().to_string())
print('Total number of null values: ', X.isnull().sum().sum())
cols = list(X.columns)
for n in cols:
    X[n].fillna(X[n].mean(), inplace=True)
print(X.isnull().sum().to_string())
print("Data Columns --> ", list(X.columns))
print(X.head(10).to_string())
```

### 设置目标列

```python
y = X["daily_returns"]
y = np.array([1 if i > 0 else 0 for i in y])
X = X.drop(["daily_returns"], axis=1)
```

### 使用 SMOTE 重采样

```python
sm = SMOTE(random_state=2022)
X, y = sm.fit_resample(X, y)
```

### 数据分割

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2,
                                                    random_state=2021, stratify=y)
print(X_train.shape)
print(y_train.shape)
print(X_test.shape)
print(y_test.shape)
```

### 数据归一化

```python
# Robust Scaler
rob_scaler = RobustScaler()
X_train_rob = X_train.copy()
X_test_rob = X_test.copy()
y_train_rob = y_train.copy()
y_test_rob = y_test.copy()
X_train_rob = rob_scaler.fit_transform(X_train_rob)
X_test_rob = rob_scaler.transform(X_test_rob)
# MinMax Scaler
X_train_norm = X_train.copy()
X_test_norm = X_test.copy()
y_train_norm = y_train.copy()
y_test_norm = y_test.copy()
norm = MinMaxScaler()
X_train_norm = norm.fit_transform(X_train_norm)
X_test_norm = norm.transform(X_test_norm)
# Standard Scaler
X_train_stand = X_train.copy()
X_test_stand = X_test.copy()
y_train_stand = y_train.copy()
y_test_stand = y_test.copy()
std_scaler = StandardScaler()
X_train_stand = std_scaler.fit_transform(X_train_stand)
X_test_stand = std_scaler.transform(X_test_stand)
```

### 学习曲线绘制函数

`plot_learning_curve(estimator, name, X, y, axes=None, ylim=None, cv=None, n_jobs=None, train_sizes=np.linspace(.1, 1.0, 5), fc="")` 函数用于绘制学习曲线。

```python
if axes is None:
    _, axes = plt.subplots(1, 3, figsize=(20, 5))
axes[0].set_title(name + " with " + fc)
if ylim is not None:
    axes[0].set_ylim(*ylim)
axes[0].set_xlabel("Training examples")
axes[0].set_ylabel("Score")
train_sizes, train_scores, test_scores, fit_times, _ = \
    learning_curve(estimator, X, y, cv=cv, n_jobs=n_jobs,
                   train_sizes=train_sizes,
                   return_times=True)
train_scores_mean = np.mean(train_scores, axis=1)
train_scores_std = np.std(train_scores, axis=1)
test_scores_mean = np.mean(test_scores, axis=1)
test_scores_std = np.std(test_scores, axis=1)
fit_times_mean = np.mean(fit_times, axis=1)
fit_times_std = np.std(fit_times, axis=1)
# 绘制学习曲线
axes[0].grid()
axes[0].fill_between(train_sizes,
                     train_scores_mean - train_scores_std,
                     train_scores_mean + train_scores_std,
                     alpha=0.1, color="r")
axes[0].fill_between(train_sizes,
                     test_scores_mean - test_scores_std,
                     test_scores_mean + test_scores_std,
                     alpha=0.1, color="g")
axes[0].plot(train_sizes, train_scores_mean, 'o-',
             color="r", label="Training score")
axes[0].plot(train_sizes, test_scores_mean, 'o-',
             color="g", label="Cross-validation score")
axes[0].legend(loc="best")
# 绘制 n_samples vs fit_times
axes[1].grid()
axes[1].plot(train_sizes, fit_times_mean, 'o-')
axes[1].fill_between(train_sizes,
                     fit_times_mean - fit_times_std,
                     fit_times_mean + fit_times_std, alpha=0.1)
axes[1].set_xlabel("Training examples")
axes[1].set_ylabel("fit_times")
axes[1].set_title("Scalability of the model :" + name + " with " + fc)
# 绘制 fit_time vs score
axes[2].grid()
axes[2].plot(fit_times_mean, test_scores_mean, 'o-')
axes[2].fill_between(fit_times_mean,
                     test_scores_mean - test_scores_std,
                     test_scores_mean + test_scores_std, alpha=0.1)
axes[2].set_xlabel("fit_times")
axes[2].set_ylabel("Score")
axes[2].set_title("Performance of the model: " + name + " with " + fc)
return plt
```

### 真实值与预测值散点图函数

`plot_real_pred_val(Y_test, ypred, name, fc, ax)` 函数用于绘制真实值与预测值的散点图。

```python
acc = accuracy_score(Y_test, ypred)
ax.scatter(range(len(ypred)), ypred, color="blue", lw=5, label="Predicted")
ax.scatter(range(len(Y_test)), Y_test, color="red", label="Actual")
ax.set_title("Predicted Values vs True Values of " + name + " with " + fc, fontsize=30)
ax.set_xlabel("Accuracy: " + str(round((acc * 100), 3)) + "%", fontsize=20)
ax.set_ylabel("Daily Returns", fontsize=20)
ax.legend(fontsize=20)
ax.grid(True, alpha=0.75, lw=1, ls='-.')
ax.yaxis.set_ticklabels(["", "Negative Daily Returns", "", "", "", "", "Positive Daily Returns"])
```

### 混淆矩阵绘制函数

`plot_cm(Y_test, ypred, name, fc, ax)` 函数用于绘制混淆矩阵。

```python
cm = confusion_matrix(Y_test, ypred)
sns.heatmap(cm, annot=True, linewidth=0.7,
            linecolor='red', fmt='g', cmap="Greens", ax=ax)
ax.set_title(name + ' Confusion Matrix ' + "with " + fc)
ax.set_xlabel('Y predict')
ax.set_ylabel('Y test')
ax.xaxis.set_ticklabels(["Negative Daily Returns", "Positive Daily Returns"])
ax.yaxis.set_ticklabels(["Negative Daily Returns", "Positive Daily Returns"])
return cm
```

### 决策边界绘制函数

`plot_decision_boundary(model, xtest, ytest, name, fc, ax)` 函数用于绘制决策边界。

```python
model.fit(xtest, ytest)
plot_decision_regions(np.array(xtest), np.array(ytest), clf=model, legend=2, ax=ax)
ax.set_title("Decision boundary for " + name + " (Test) " + "with " + fc)
ax.set_xlabel('Open_Close')
ax.set_ylabel('High_Low')
plt.show()
```

### ROC 曲线绘制函数

`plot_roc(model, X_test, y_test, name, fc, ax)` 函数用于绘制 ROC 曲线。

```python
Y_pred_prob = model.predict_proba(X_test)
Y_pred_prob = Y_pred_prob[:, 1]
fpr, tpr, thresholds = roc_curve(y_test, Y_pred_prob)
ax.plot([0, 1], [0, 1], color='navy', lw=5, linestyle='--')
ax.plot(fpr, tpr, label='ANN')
ax.set_xlabel('False Positive Rate')
ax.set_ylabel('True Positive Rate')
ax.set_title('ROC Curve of ' + name + " with " + fc)
plt.grid(True)
```

### 选择两个特征用于决策边界

```python
X_feature = X.iloc[:, 13:14]
X_train_feat, X_test_feat, y_train_feat, y_test_feat = train_test_split(X_feature, y,
                                                                        test_size=0.3,
                                                                        random_state=2021,
                                                                        stratify=y)
```

### 模型训练与预测函数

`train_model(model, X, y)` 函数用于训练模型。

```python
model.fit(X, y)
return model
```

`predict_model(model, X, proba=False)` 函数用于预测。

```python
if ~proba:
    y_pred = model.predict(X)
else:
    y_pred_proba = model.predict_proba(X)
    y_pred = np.argmax(y_pred_proba, axis=1)
return y_pred
```

### 模型运行函数

`run_model(name, model, X_train, X_test, y_train, y_test, fc, proba=False)` 函数用于运行模型并评估性能。

```python
print(name)
print(fc)
model = train_model(model, X_train, y_train)
y_pred = predict_model(model, X_test, proba)
accuracy = accuracy_score(y_test, y_pred)
recall = recall_score(y_test, y_pred, average='weighted')
precision = precision_score(y_test, y_pred, average='weighted')
f1 = f1_score(y_test, y_pred, average='weighted')
print('accuracy: ', accuracy)
print('recall: ', recall)
print('precision: ', precision)
print('f1: ', f1)
print(classification_report(y_test, y_pred))
fig, axes = plt.subplots(2, 2, figsize=(30, 20), facecolor='#fbe7dd')
plot_cm(y_test, y_pred, name, fc, axes[0, 0])
plot_real_pred_val(y_test, y_pred, name, fc, axes[0, 1])
plot_roc(model, X_test, y_test, name, fc, axes[1, 0])
plot_decision_boundary(model, X_test_feat, y_test_feat, name, fc, axes[1, 1])
plot_learning_curve(model, name, X_train, y_train, cv=3, fc=fc)
plt.show()
list_scores.append({'Model Name': name, 'Feature Scaling': fc,
                    'Accuracy': accuracy, 'Recall': recall,
                    'Precision': precision, 'F1': f1})
```

### 特征缩放方法

```python
feature_scaling = {
    'Robust Scaler': (X_train_rob, X_test_rob, y_train_rob, y_test_rob),
    'MinMax Scaler': (X_train_norm, X_test_norm, y_train_norm, y_test_norm),
    'Standard Scaler': (X_train_stand, X_test_stand, y_train_stand, y_test_stand),
}
```

### SVC 模型

```python
model_svc = SVC(random_state=2021, probability=True)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('SVC', model_svc, X_train, X_test, y_train, y_test, fc_name)
```

### 逻辑回归模型

```python
logreg = LogisticRegression(solver='lbfgs', max_iter=5000, random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('Logistic Regression', logreg, X_train,
              X_test, y_train, y_test, fc_name, proba=True)
```

### KNN 分类器模型

```python
for fc_name, value in feature_scaling.items():
    scores_1 = []
    X_train, X_test, y_train, y_test = value
    for i in range(2, 10):
        knn = KNeighborsClassifier(n_neighbors=i)
        knn.fit(X_train, y_train)
        scores_1.append(accuracy_score(y_test, knn.predict(X_test)))
    max_val = max(scores_1)
    max_index = np.argmax(scores_1) + 2
    knn = KNeighborsClassifier(n_neighbors=max_index)
    knn.fit(X_train, y_train)
    run_model(f'KNeighbors Classifier n_neighbors = {max_index}',
              knn, X_train, X_test, y_train, y_test,
              fc_name, proba=True)
```

### 决策树分类器模型

```python
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    dt_cla = DecisionTreeClassifier()
    parameters = {'max_depth': np.arange(1, 51, 1),
                  'random_state': [2021]}
    searcher = GridSearchCV(dt_cla, parameters)
    run_model('DecisionTree Classifier', searcher, X_train,
              X_test, y_train, y_test, fc_name, proba=True)
```

### 随机森林分类器模型

```python
rf = RandomForestClassifier(n_estimators=200,
                            max_depth=50, random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('RandomForest Classifier', rf, X_train,
              X_test, y_train, y_test, fc_name, proba=True)
```

### 梯度提升分类器模型

```python
gbt = GradientBoostingClassifier(n_estimators=200, max_depth=20,
                                 subsample=0.8, max_features=0.2,
                                 random_state=2021)
for fc_name, value in feature_scaling.items():
    X_train, X_test, y_train, y_test = value
    run_model('GradientBoosting Classifier', gbt, X_train, X_test,
              y_train, y_test, fc_name, proba=True)
```



## 使用 PYQT5 创建图形用户界面

### 描述

PyQt5 是一个强大的 Python 库，用于创建图形用户界面（GUI）。它提供了一套全面的工具和功能，用于开发交互性强且视觉吸引力高的桌面应用程序。以下是五个段落，描述了使用 PyQt5 创建 Python GUI 的过程。

1.  **PyQt5 集成**：PyQt5 允许将流行的跨平台应用程序框架 Qt 与 Python 无缝集成。它提供了一个符合 Python 风格的 API，用于访问 Qt 丰富的 GUI 组件，包括按钮、标签、文本框、表格等。开发者可以利用 Qt 强大的全部功能，同时享受 Python 编程的简洁性和灵活性。

2.  **拖放式设计**：PyQt5 提供了一个名为 Qt Designer 的可视化设计工具，使开发者能够通过拖放界面创建 GUI 布局。Qt Designer 允许你设计 UI 组件、设置其属性，并在画布上排列它们。它会生成一个 XML 文件（UI 文件），可以使用 PyQt5 库加载到 Python 代码中。这种 UI 设计与逻辑实现的分离促进了清晰的代码架构，并增强了设计师与开发者之间的协作。

3.  **事件驱动编程**：PyQt5 遵循事件驱动编程范式，用户操作或系统事件会触发应用程序中的特定动作或行为。开发者可以定义事件处理器或回调函数来响应按钮点击、鼠标移动、键盘输入等事件。这使得创建动态且响应迅速的用户界面成为可能，应用程序能够实时响应用户交互。

4.  **自定义与主题化**：PyQt5 提供了广泛的自定义选项，以调整 GUI 组件的外观和行为。它提供了一套丰富的样式表，允许开发者定义自定义颜色、字体、大小和其他视觉属性。这使得创建视觉一致且具有品牌特色的界面成为可能。此外，PyQt5 支持主题化，允许开发者为其应用程序应用预定义或自定义主题，使其具有精致和专业的外观。

5.  **跨平台兼容性**：PyQt5 的一个关键优势是其跨平台兼容性。底层框架 Qt 旨在多个平台上无缝运行，包括 Windows、macOS、Linux，甚至 Android 和 iOS 等移动平台。这使得开发者可以使用 PyQt5 编写一次 GUI 应用程序，并在不同操作系统上部署，而无需进行重大修改。这种跨平台能力简化了开发过程，减少了时间和精力，并扩展了应用程序的覆盖范围。

总之，PyQt5 是一个功能多样且功能丰富的库，用于创建 Python GUI 应用程序。凭借其与 Qt 的集成、拖放式设计能力、事件驱动编程模型、自定义选项和跨平台兼容性，它提供了一个强大的框架，可以轻松构建交互性强且视觉吸引力高的桌面应用程序。无论你是在开发简单的实用程序还是复杂的企业级软件，PyQt5 都能让你创建复杂且用户友好的图形界面。

### 设计 GUI

| 步骤 1 | 现在，你将创建一个 GUI，以实现如何使用一些机器学习算法进行亚马逊股票价格预测。打开`Qt Designer`并选择`MainWindow`模板。将表单保存为`gui_amazon.ui`。 |
| --- | --- |
| 步骤 2 | 在表单上放置两个`PushButton`控件。将它们的`text`属性设置为`LOAD DATA`和`TRAIN ML MODEL`。将它们的`objectName`属性设置为`pbLoad`和`pbTrainML`。 |
| 步骤 3 | 在表单上放置两个`TableWidget`。将它们的`objectName`属性设置为`twData1`和`twData2`。 |
| 步骤 4 | 在表单上添加两个`Label`控件。将它们的`text`属性设置为`Label 1`和`Label 2`，并将它们的`objectName`属性设置为`label1`和`label2`。 |
| 步骤 5 | 从`Containers`面板中将三个`Widget`放到表单上，并将它们的`ObjectName`属性设置为`widgetPlot1`、`widgetPlot2`和`widgetPlot3`。 |
| 步骤 6 | 右键单击这三个`Widget`，选择`Promote to …`。将`Promoted class name`设置为`plot_class`。点击`Add`和`Promote`按钮。在`Object Inspector`窗口中，你可以看到`widgetPlot1`、`widgetPlot2`和`widgetPlot3`现在是`plot_class`的对象，如图 4.1 所示。**图 4.1** `widgetPlot1`、`widgetPlot2`和`widgetPlot3`现在是`plot_class`的对象 |
| 步骤 7 | 编写`plot_class`的定义，并将其保存为`plot_class.py`，如下所示： |

```python
#plot_class.py
from PyQt5.QtWidgets import *
from matplotlib.backends.backend_qt5agg import FigureCanvas
from matplotlib.figure import Figure

class plot_class(QWidget):
    def __init__(self, parent = None):
        QWidget.__init__(self, parent)
        self.canvas = FigureCanvas(Figure())
        vertical_layout = QVBoxLayout()
        vertical_layout.addWidget(self.canvas)
        self.canvas.axis1 = self.canvas.figure.add_subplot(111)
        self.canvas.axis1 = self.canvas.figure.subplots_adjust(top=0.936,bottom=0.104,left=0.047,right=0.981,hspace=0.2,wspace=0.2)
        self.canvas.figure.set_facecolor("xkcd:dark cream")
        self.setLayout(vertical_layout)
```

以下是代码的逐步解释：

1.  导入必要的模块：

    *   `PyQt5.QtWidgets`：此模块提供了使用 PyQt5 创建图形用户界面所需的类。

    *   `matplotlib.backends.backend_qt5agg.FigureCanvas`：此模块提供了一个画布控件，可用于在 PyQt5 应用程序中显示 matplotlib 图形。

    *   `matplotlib.figure.Figure`：此模块表示 matplotlib 中的一个图形，可以包含一个或多个子图。

2.  定义`plot_class`类：

    `plot_class`类被定义为`QWidget`的子类，`QWidget`是 PyQt5 中所有 GUI 对象的基类。

3.  初始化`plot_class`：

    *   当创建类的实例时，会调用`__init__()`方法。

    *   在`__init__()`方法内部，使用`QWidget.__init__(self, parent)`初始化超类`QWidget`。

    *   使用一个空的`Figure`创建一个名为`canvas`的`FigureCanvas`对象。

    *   创建一个名为`vertical_layout`的`QVBoxLayout`对象。

    *   使用`vertical_layout.addWidget(self.canvas)`将画布控件添加到`vertical_layout`中。

4.  向画布控件添加一个子图：




*   访问 `canvas` 对象的 `axis1` 属性，并使用 `self.canvas.axis1 = self.canvas.figure.add_subplot(111)` 为其分配一个子图。

*   使用 `self.canvas.figure.subplots_adjust()` 调整子图参数，以设置子图的间距和边距。

1.  自定义绘图的外观：

使用 `self.canvas.figure.set_facecolor("xkcd:dark cream")` 将图形的 `facecolor` 设置为 "xkcd:dark cream"。

1.  设置 `plot_class` 控件的布局：

使用 `self.setLayout(vertical_layout)` 将 `plot_class` 控件的布局设置为 `vertical_layout`。这些步骤定义了一个 PyQt5 控件 (`plot_class`)，其中包含一个使用 `FigureCanvas` 显示的 matplotlib 绘图。该控件可以添加到 PyQt5 应用程序中以显示绘图。

| 步骤 8 | 添加两个 `Combo Box` 控件，并将其 `objectName` 属性分别设置为 `cbData` 和 `cbForecasting`。保持它们为空。你将从代码中填充它们。 |

| 步骤 9 | 添加另一个 `Combo Box` 控件，并将其 `objectName` 属性设置为 `cbClassifier`。如图 4.2 所示，用十三个项目填充此控件。**图 4.2** 用十三个项目填充 `cbClassifier` 控件 |

| 步骤 10 | 添加三个单选按钮，并将其 `objectName` 属性分别设置为 `rbRobust`、`rbMinMax` 和 `rbStandard`。将其 `text` 属性分别设置为 `Robust Scaler`、`MinMax Scaler` 和 `Standard Scaler`。 |

| 步骤 11 | 编写此 Python 脚本并将其保存为 `gui_amazon.py`：

```
#gui_amazon.py
from PyQt5.QtWidgets import *
from PyQt5.uic import loadUi
from matplotlib.backends.backend_qt5agg import (NavigationToolbar2QT as NavigationToolbar)
from matplotlib.colors import ListedColormap

class DemoGUI_Amazon(QMainWindow):
    def __init__(self):
        QMainWindow.__init__(self)
        loadUi("gui_amazon.ui",self)
        self.setWindowTitle("GUI Demo of Forecasting Amazon Stock Price with Machine Learning")
        self.addToolBar(NavigationToolbar(self.widgetPlot1.canvas, self))

if __name__ == '__main__':
    import sys
    app = QApplication(sys.argv)
    ex = DemoGUI_Amazon()
    ex.show()
    sys.exit(app.exec_())
```

以下是代码的逐步解释：

1.  导入必要的模块：

*   `PyQt5.QtWidgets`：此模块提供了使用 PyQt5 创建图形用户界面所需的类。

*   `PyQt5.uic.loadUi`：此函数用于加载使用 Qt Designer 创建的 UI 文件。

*   `matplotlib.backends.backend_qt5agg.NavigationToolbar2QT`：此模块为 PyQt5 应用程序中的 matplotlib 图形提供导航工具栏。

*   `matplotlib.colors.ListedColormap`：此模块提供了创建颜色映射的功能。

1.  定义 `DemoGUI_Amazon` 类：

`DemoGUI_Amazon` 类被定义为 `QMainWindow` 的子类，`QMainWindow` 是 PyQt5 中的主应用程序窗口。

1.  初始化 `DemoGUI_Amazon`：

*   当创建类的实例时，会调用 `__init__()` 方法。

*   在 `__init__()` 方法内部，使用 `QMainWindow.__init__(self)` 初始化超类 `QMainWindow`。

*   使用 `loadUi("gui_amazon.ui", self)` 加载 UI 文件 "gui_amazon.ui"。这会加载使用 Qt Designer 创建的 UI 并设置用户界面。

*   使用 `self.setWindowTitle("GUI Demo of Forecasting Amazon Stock Price with Machine Learning")` 设置窗口标题。

*   使用 `self.addToolBar(NavigationToolbar(self.widgetPlot1.canvas, self))` 向应用程序添加导航工具栏。这会向主窗口添加一个工具栏，允许与绘图进行交互。

1.  运行应用程序：

*   `if __name__ == '__main__':` 代码块确保仅在脚本直接运行时（而不是作为模块导入时）才执行代码。

*   使用 `app = QApplication(sys.argv)` 创建 `QApplication` 类的实例。这会创建 PyQt5 应用程序。

*   使用 `ex = DemoGUI_Amazon()` 创建 `DemoGUI_Amazon` 类的实例。这会创建应用程序的主窗口。

*   使用 `ex.show()` 显示主窗口。

*   使用 `sys.exit(app.exec_())` 启动应用程序的事件循环。这会启动 PyQt5 事件循环，并允许应用程序响应用户交互。

这些步骤定义了一个 PyQt5 应用程序，该程序创建一个主窗口 (`DemoGUI_Amazon`) 并加载使用 Qt Designer 创建的 UI 文件。该应用程序向主窗口添加一个导航工具栏，允许与绘图进行交互。运行脚本会启动应用程序并显示主窗口。 |

| 步骤 12 | 运行 `gui_amazon.py`。你将看到如图 4.3 所示的表单布局。 ![Image](img/image152.png) **图 4.3** 表单首次运行时的样子 |

| 步骤 13 | 导入所有必要的模块：

```
import numpy as np
import pandas as pd
import matplotlib
import matplotlib.pyplot as plt
import seaborn as sns
import datetime as dt
sns.set_style('darkgrid')
from sklearn.preprocessing import LabelEncoder
import warnings
warnings.filterwarnings('ignore')
import os
import plotly.graph_objs as go
import joblib
import itertools
from sklearn.metrics import roc_auc_score,roc_curve, explained_variance_score, r2_score
from sklearn.model_selection import cross_val_score
from statsmodels.tsa.seasonal import seasonal_decompose as season
from sklearn.metrics import mean_squared_error, mean_absolute_error
from sklearn.metrics import accuracy_score, balanced_accuracy_score
from sklearn.model_selection import train_test_split, RandomizedSearchCV, GridSearchCV,StratifiedKFold
from sklearn.preprocessing import StandardScaler, MinMaxScaler, RobustScaler
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier, ExtraTreesClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.ensemble import AdaBoostClassifier, GradientBoostingClassifier
from xgboost import XGBClassifier
from sklearn.neural_network import MLPClassifier
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler, LabelEncoder, OneHotEncoder
from sklearn.metrics import confusion_matrix, accuracy_score, recall_score, precision_score
from sklearn.metrics import classification_report, f1_score, plot_confusion_matrix
from catboost import CatBoostClassifier
from lightgbm import LGBMClassifier
from imblearn.over_sampling import SMOTE
from sklearn.model_selection import learning_curve
from mlxtend.plotting import plot_decision_regions
from sklearn.decomposition import PCA
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor
from sklearn.tree import DecisionTreeRegressor
from sklearn.svm import SVR
from sklearn.pipeline import make_pipeline
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsRegressor
from sklearn.ensemble import AdaBoostRegressor
from sklearn.ensemble import GradientBoostingRegressor
from xgboost import XGBRegressor
from lightgbm import LGBMRegressor
from catboost import CatBoostRegressor
from sklearn.neural_network import MLPRegressor
from statsmodels.tsa.holtwinters import ExponentialSmoothing
from statsmodels.tsa.stattools import adfuller, acf, pacf
from statsmodels.tsa.arima_model import ARIMA
from pmdarima.utils import decomposed_plot
from pmdarima.arima import decompose
from pmdarima import auto_arima
from sklearn.linear_model import LassoCV
from sklearn.linear_model import RidgeCV
from sklearn.mixture import GaussianMixture
```

|

定义辅助函数

定义辅助函数

| 步骤 1 | 定义 `write_df_to_qtable()` 和 `populate_table()` 方法，以用一些数据填充任何表格控件： |




### 数据处理与界面交互函数详解

#### `write_df_to_qtable(df, table)` 函数

这是一个静态方法，用于将 `DataFrame` 写入 `QTableWidget`。

```python
@staticmethod
def write_df_to_qtable(df, table):
    headers = list(df)
    table.setRowCount(df.shape[0])
    table.setColumnCount(df.shape[1])
    table.setHorizontalHeaderLabels(headers)
    # getting data from df is computationally costly so convert it to array first
    df_array = df.values
    for row in range(df.shape[0]):
        for col in range(df.shape[1]):
            table.setItem(row, col, QTableWidgetItem(str(df_array[row, col])))
```

**步骤说明：**

1.  使用 `list(df)` 获取 `DataFrame` 的列名，并存储在 `headers` 变量中。
2.  使用 `table.setRowCount(df.shape[0])` 将 `QTableWidget` 的行数设置为 `DataFrame` 的行数。
3.  使用 `table.setColumnCount(df.shape[1])` 将 `QTableWidget` 的列数设置为 `DataFrame` 的列数。
4.  使用 `table.setHorizontalHeaderLabels(headers)` 将 `QTableWidget` 的水平表头标签设置为 `DataFrame` 的列名。
5.  使用 `df.values` 将 `DataFrame` 转换为 NumPy 数组，并存储在 `df_array` 变量中。
6.  使用嵌套的 `for` 循环遍历 `DataFrame` 的每一行和每一列。
7.  使用 `QTableWidgetItem(str(df_array[row, col]))` 创建一个 `QTableWidgetItem`。
8.  使用 `table.setItem(row, col, QTableWidgetItem)` 将创建的 `QTableWidgetItem` 设置为 `QTableWidget` 中对应行和列的项目。

#### `populate_table(self, data, table)` 函数

此方法是一个类的成员函数，用于填充表格并设置样式。

```python
def populate_table(self, data, table):
    # Populates two tables
    self.write_df_to_qtable(data, table)
    table.setAlternatingRowColors(True)
    table.setStyleSheet("alternate-background-color: #ffb07c;background-color: #e6daa6;")
```

**步骤说明：**

1.  调用 `write_df_to_qtable()` 方法，使用 `data` 和 `table` 作为参数，将 `DataFrame` 数据填充到表格中。
2.  使用 `table.setAlternatingRowColors(True)` 将 `QTableWidget` 的 `alternatingRowColors` 属性设置为 `True`。
3.  使用 `table.setStyleSheet("alternate-background-color: #ffb07c;background-color: #e6daa6;")` 设置 `QTableWidget` 的样式表，以定义交替的背景颜色。

这些函数用于在 PyQt5 中将 `DataFrame` 的数据写入 `QTableWidget`。`write_df_to_qtable()` 函数设置表格结构并填充数据，而 `populate_table()` 函数调用 `write_df_to_qtable()` 并应用额外的样式。

#### `initial_state(self, state)` 方法

此方法用于在表单初始运行时禁用或启用一些控件。

```python
def initial_state(self, state):
    self.pbTrainML.setEnabled(state)
    self.cbData.setEnabled(state)
    self.cbForecasting.setEnabled(state)
    self.cbClassifier.setEnabled(state)
    self.rbRobust.setEnabled(state)
    self.rbMinMax.setEnabled(state)
    self.rbStandard.setEnabled(state)
```

**步骤说明：**

1.  `self.pbTrainML.setEnabled(state)`: `self.pbTrainML` 是一个 `QPushButton` 控件。`setEnabled()` 方法根据 `state` 的值启用或禁用该控件。如果 `state` 为 `True`，控件将被启用；如果为 `False`，则被禁用。
2.  `self.cbData.setEnabled(state)`: `self.cbData` 是一个 `QComboBox` 控件。根据 `state` 的值启用或禁用该下拉框。
3.  `self.cbForecasting.setEnabled(state)`: `self.cbForecasting` 是一个 `QComboBox` 控件。根据 `state` 的值启用或禁用该下拉框。
4.  `self.cbClassifier.setEnabled(state)`: `self.cbClassifier` 是一个 `QComboBox` 控件。根据 `state` 的值启用或禁用该下拉框。
5.  `self.rbRobust.setEnabled(state)`: `self.rbRobust` 是一个 `QRadioButton` 控件。根据 `state` 的值启用或禁用该单选按钮。
6.  `self.rbMinMax.setEnabled(state)`: `self.rbMinMax` 是一个 `QRadioButton` 控件。根据 `state` 的值启用或禁用该单选按钮。
7.  `self.rbStandard.setEnabled(state)`: `self.rbStandard` 是一个 `QRadioButton` 控件。根据 `state` 的值启用或禁用该单选按钮。

`initial_state` 方法的目的是根据 `state` 的值控制各种控件的启用/禁用状态。通过启用或禁用这些控件，可以控制它们的交互性，从而允许或限制用户输入。

#### `compute_year_month_wise(self, df)` 方法

此方法用于计算按年和按月汇总的数据。

```python
def compute_year_month_wise(self, df):
    cols = list(df.columns)
    cols.remove("Month")
    cols.remove("Day")
    cols.remove("Week")
    cols.remove("Year")
    cols.remove("Quarter")
    # Resamples the data year-wise by mean
    year_data_mean = df[cols].resample('y').mean()
    # Resamples the data year-wise by ewm
    year_data_ewm = year_data_mean.ewm(span=5).mean()
    # Resamples the data month-wise by mean
    monthly_data_mean = df[cols].resample('m').mean()
    # Resamples the data month-wise by EWM
    monthly_data_ewm = monthly_data_mean.ewm(span=5).mean()
    return year_data_mean, year_data_ewm, monthly_data_mean, monthly_data_ewm
```

**步骤说明：**

1.  此方法接受 `self`（类的实例）和一个 `DataFrame df` 作为输入。
2.  `cols = list(df.columns)`: 获取 `DataFrame df` 的列名，并存储在 `cols` 列表中。
3.  从 `cols` 列表中移除特定的列：`"Month"`, `"Day"`, `"Week"`, `"Year"`, 和 `"Quarter"`。




这是通过使用列表的`remove`方法来完成的，该方法会移除指定的元素。

1.  `year_data_mean = df[cols].resample('y').mean()`：
    通过对原始`DataFrame` `df`的选定列按年进行重采样，并计算每年的平均值，创建一个新的`DataFrame` `year_data_mean`。`resample`中的`'y'`参数表示数据按年进行重采样。

2.  `year_data_ewm = year_data_mean.ewm(span=5).mean()`：
    使用跨度为 5，计算`year_data_mean` `DataFrame`的指数加权移动平均（EWMA）。
    `ewm`函数计算 EWMA，而`mean`计算 EWMA 值的平均值。

3.  `monthly_data_mean = df[cols].resample('m').mean()`：
    通过对原始`DataFrame` `df`的选定列按月进行重采样，并计算每月的平均值，创建一个新的`DataFrame` `monthly_data_mean`。
    `resample`中的`'m'`参数表示数据按月进行重采样。

4.  `monthly_data_ewm = monthly_data_mean.ewm(span=5).mean()`：
    使用跨度为 5，计算`monthly_data_mean` `DataFrame`的 EWMA，与上一步类似。

5.  返回计算后的数据：
    该函数返回四个值：`year_data_mean`、`year_data_ewm`、`monthly_data_mean`和`monthly_data_ewm`。
    它们分别代表按年（平均值和 EWMA）和按月（平均值和 EWMA）重采样后的数据。

`compute_year_month_wise()`方法的目的是对输入的`DataFrame` `df`执行重采样和计算，以获得按年和按月的数据表示。它返回这些计算值以供进一步分析或处理。

| 步骤 4 | 定义`create_new_dfs()`方法，用于提取日、月、周、季度和年份，将日期列设置为索引，创建用于可视化的虚拟数据框，计算按年和按月的数据，并将数字形式的日、月、季度转换为有意义的字符串： |
| :--- | :--- |
| 12345678910111213141516171819202122232425262728293031 | ```python
def create_new_dfs(self, df):
    # 提取日、月、周、季度和年份
    df['Date'] = pd.to_datetime(df['Date'])
    df['Day'] = df['Date'].dt.weekday
    df['Month'] = df['Date'].dt.month
    df['Year'] = df['Date'].dt.year
    df['Week'] = df['Date'].dt.week
    df['Quarter'] = df['Date'].dt.quarter

    # 将日期列设置为索引
    df = df.set_index("Date")

    # 创建用于可视化的虚拟数据框
    df_dummy = df.copy()

    # 计算按年和按月的数据
    self.year_data_mean, self.year_data_ewm,
    self.monthly_data_mean, self.monthly_data_ewm =
    self.compute_year_month_wise(df_dummy)

    # 将数字形式的日、月、季度转换为有意义的字符串
    days = {0:'Sunday', 1:'Monday', 2:'Tuesday', 3:'Wednesday', 4:'Thursday', 5:'Friday', 6:'Saturday'}
    df_dummy['Day'] = df_dummy['Day'].map(days)

    months = {1:'January', 2:'February', 3:'March', 4:'April', 5:'May', 6:'June', 7:'July', 8:'August', 9:'September', 10:'October', 11:'November', 12:'December'}
    df_dummy['Month'] = df_dummy['Month'].map(months)

    quarters = {1:'Jan-March', 2:'April-June', 3:'July-Sept', 4:'Oct-Dec'}
    df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)

    return df, df_dummy
``` |

以下是该函数的逐步解释：

1.  `create_new_dfs(self, df)`：
    此方法接受`self`（类的实例）和一个`DataFrame` `df`作为输入。

2.  提取与日期相关的组件：
    *   `df['Date'] = pd.to_datetime(df['Date'])` 将`DataFrame` `df`的`'Date'`列转换为日期时间格式。
    *   `df['Day'] = df['Date'].dt.weekday` 从`'Date'`列中提取星期几（0-6，其中 0 代表星期一，6 代表星期日）。
    *   `df['Month'] = df['Date'].dt.month` 从`'Date'`列中提取月份（1-12）。
    *   `df['Year'] = df['Date'].dt.year` 从`'Date'`列中提取年份。
    *   `df['Week'] = df['Date'].dt.week` 从`'Date'`列中提取周数（1-53）。
    *   `df['Quarter'] = df['Date'].dt.quarter` 从`'Date'`列中提取季度（1-4）。

3.  将'Date'列设置为索引：
    `df = df.set_index("Date")` 将`DataFrame` `df`的`'Date'`列设置为索引。

4.  创建用于可视化的虚拟数据框：
    `df_dummy = df.copy()` 创建`DataFrame` `df`的一个副本，并将其赋值给`df_dummy`。

5.  计算按年和按月的数据：
    `self.year_data_mean, self.year_data_ewm, self.monthly_data_mean, self.monthly_data_ewm = self.compute_year_month_wise(df_dummy)` 使用`df_dummy` `DataFrame`调用`compute_year_month_wise()`方法，并将计算结果赋值给相应的变量。

6.  将数字值转换为有意义的字符串：
    *   `days`、`months`和`quarters`是将数字值映射到相应字符串表示的字典。
    *   `df_dummy['Day'] = df_dummy['Day'].map(days)` 将数字形式的星期值映射到其对应的字符串名称。
    *   `df_dummy['Month'] = df_dummy['Month'].map(months)` 将数字形式的月份值映射到其对应的字符串名称。
    *   `df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)` 将数字形式的季度值映射到其对应的字符串名称。

7.  返回原始数据框和虚拟数据框：
    该函数返回两个`DataFrame`：`df`和`df_dummy`。
    `df`代表添加了日期相关列并将`'Date'`列设置为索引的原始`DataFrame`。
    `df_dummy`是`df`的一个副本，其中额外的列被转换为有意义的字符串表示，用于可视化目的。

`create_new_dfs`方法的目的是执行数据转换并创建两个`DataFrame`：一个用于分析（`df`），另一个用于可视化（`df_dummy`）。该方法添加日期相关列、设置索引、计算按年和按月的数据，并将数字值转换为有意义的字符串以用于可视化目的。

| 步骤 5 | 计算技术指标：日收益率、移动平均收敛发散（MACD）、相对强弱指数（RSI）、简单移动平均（SMA）、下轨和上轨、标准差。每个函数之前都已解释过。 |
| :--- | :--- |




### 填充组合框与读取数据集

#### 步骤 1：定义 `populate_cbData()` 和 `populate_cbForecasting()` 方法

定义 `populate_cbData()` 和 `populate_cbForecasting()` 方法，用于填充 `cbData` 和 `cbForecasting` 控件：

```python
def  populate_cbForecasting(self):
    self.cbForecasting.addItems(["Linear Regression","Random Forest Regression"])
    self.cbForecasting.addItems(["Decision Tree Regression","KNN Regression"])
    self.cbForecasting.addItems(["Adaboost Regression","Gradient Boosting Regression"])
    self.cbForecasting.addItems(["XGB Regression","LGBM Regression"])
    self.cbForecasting.addItems(["Catboost Regression","SVR Regression"])
    self.cbForecasting.addItems(["MLP Regression","Lasso Regression", "Ridge Regression"])

def  populate_cbData(self):
    self.cbData.addItems(["Case Distribution"])
    self.cbData.addItems(["High", "Low", "Open", "Close"])
    self.cbData.addItems(["Adj Close", "Volume", "Technical Indicators"])
    self.cbData.addItems(["Year-Wise", "Month-Wise"])
```

`populate_cbForecasting()` 和 `populate_cbData()` 方法用于填充 `QComboBox` 控件中的项目。以下是每个方法的逐步解释：

1.  `populate_cbForecasting(self)` 函数：
    *   此方法填充 `cbForecasting` 组合框中的项目。
    *   向 `cbForecasting` 添加项目：
        1.  `self.cbForecasting.addItems(["Linear Regression", "Random Forest Regression"])` 将 "Linear Regression" 和 "Random Forest Regression" 项目添加到组合框。
        2.  类似地，多个 `self.cbForecasting.addItems()` 调用向组合框添加额外的项目，每次调用添加一个项目列表。
    *   项目被分组到不同的调用中：
        1.  项目被分组到单独的 `self.cbForecasting.addItems()` 调用中，以提高可读性。
        2.  每次调用添加一组相关项目，例如不同的回归算法。

2.  `populate_cbData(self)` 函数：
    *   此方法填充 `cbData` 组合框中的项目。
    *   向 `cbData` 添加项目：
        1.  `self.cbData.addItems(["Case Distribution"])` 将 "Case Distribution" 项目添加到组合框。
        2.  类似地，多个 `self.cbData.addItems()` 调用向组合框添加额外的项目，每次调用添加一个项目列表。
    *   项目被分组到不同的调用中：
        1.  项目被分组到单独的 `self.cbData.addItems()` 调用中，以提高可读性。
        2.  每次调用添加一组相关项目，例如不同的数据选项。

这些方法的目的是用相关的项目填充组合框，供用户选择。`populate_cbForecasting()` 方法添加与不同回归算法相关的项目，而 `populate_cbData()` 方法添加与不同数据选项相关的项目。这允许用户从图形用户界面（GUI）中的相应组合框中选择所需的回归算法和数据选项。

#### 步骤 2：定义 `read_dataset()` 方法

定义 `read_dataset()` 方法，用于读取数据集、创建两个数据框并计算技术指标：

```python
def  read_dataset(self, dir):
    #Reads dataset
    df = pd.read_csv(dir)
    #Creates new Dataframes
    self.df, self.df_dummy=self.create_new_dfs(df)
    #Computes technical indicators
    self.compute_technical_indicators(self.df)
```

以下是该函数的逐步解释：

1.  `read_dataset(self, dir)` 函数：
    此方法接受 `self`（类的实例）和目录 `dir` 作为输入。

    1.  读取数据集：
        *   `df = pd.read_csv(dir)` 使用 `pd.read_csv()` 从指定目录读取数据集。
        *   数据集存储在 `DataFrame` `df` 中。

    2.  创建新的数据框：
        *   `self.df, self.df_dummy = self.create_new_dfs(df)` 使用 `df` `DataFrame` 作为输入调用 `create_new_dfs()` 方法。
        *   此方法基于原始 `df` 创建具有额外列和索引设置的新数据框 `df` 和 `df_dummy`。

    3.  计算技术指标：
        *   `self.compute_technical_indicators(self.df)` 使用 `df` `DataFrame` 作为输入调用 `compute_technical_indicators()` 方法。
        *   此方法执行计算，根据输入的 `DataFrame` `df` 派生技术指标。

`read_dataset()` 方法的目的是从指定目录读取数据集，创建具有额外列和索引设置的新数据框，并根据数据集计算技术指标。这些步骤为类或应用程序内的进一步分析或可视化准备数据。

#### 步骤 3：定义 `import_dataset()` 方法

定义 `import_dataset()` 方法，用于导入数据集并填充两个表格控件：

```python
def  import_dataset(self):
    curr_path = os.getcwd()
    dataset_dir = curr_path + "/Amazon.csv"
    self.read_dataset(dataset_dir)
    print("Dataframe has been read...")
    #Populates cbData and cbForecasting
    self.populate_cbData()
    self.populate_cbForecasting()
    #Populates tables with data
    self.populate_table(self.df, self.twData1)
    self.label1.setText('Data for Forecasting')
    self.populate_table(self.df_dummy, self.twData2)
    self.label2.setText('Data for Visualization')
    #Turns off pbLoad
    self.pbLoad.setEnabled(False)
    #Turns on cbForecasting and cbData
    self.cbForecasting.setEnabled(True)
    self.cbData.setEnabled(True)
```

以下是该函数的逐步解释：

1.  `import_dataset(self)`：



此方法以 `self`（类的实例）作为输入。

1.  获取当前路径和数据集目录：

    *   `curr_path = os.getcwd()` 使用 `os.getcwd()` 函数获取当前工作目录。

    *   `dataset_dir = curr_path + "/Amazon.csv"` 通过将 `"/Amazon.csv"` 附加到当前路径来构建数据集文件的完整路径。

1.  读取数据集并打印消息：

    *   `self.read_dataset(dataset_dir)` 调用 `read_dataset()` 方法，以 `dataset_dir` 作为要读取的数据集目录。

    *   数据集被读取和处理，生成的数据框存储在 `self.df` 和 `self.df_dummy` 中。

    *   `print("Dataframe has been read...")` 将消息 `"Dataframe has been read..."` 打印到控制台。

1.  填充组合框：

    *   `self.populate_cbData()` 调用 `populate_cbData()` 方法，用相关项目填充 `cbData` 组合框。

    *   `self.populate_cbForecasting()` 调用 `populate_cbForecasting()` 方法，用相关项目填充 `cbForecasting` 组合框。

1.  用数据填充表格：

    *   `self.populate_table(self.df, self.twData1)` 调用 `populate_table()` 方法，用 `self.df` 数据框中的数据填充第一个表格 (`twData1`)。

    *   `self.label1.setText('Data for Forecasting')` 将 `label1` 的文本设置为 `"Data for Forecasting"`。

    *   `self.populate_table(self.df_dummy, self.twData2)` 调用 `populate_table()` 方法，用 `self.df_dummy` 数据框中的数据填充第二个表格 (`twData2`)。

    *   `self.label2.setText('Data for Visualization')` 将 `label2` 的文本设置为 `"Data for Visualization"`。

1.  启用和禁用 GUI 元素：

    *   `self.pbLoad.setEnabled(False)` 禁用 "Load" 按钮 (`pbLoad`)。

    *   `self.cbForecasting.setEnabled(True)` 启用 `cbForecasting` 组合框。

    *   `self.cbData.setEnabled(True)` 启用 `cbData` 组合框。

`import_dataset()` 方法的目的是导入数据集，读取并处理成数据框，用相关项目填充组合框，用数据填充表格，并启用/禁用 GUI 元素以控制用户界面流程。

| 步骤 4 | 将 `cbData` 控件的 `currentIndexChanged()` 事件与 `import_dataset()` 方法连接，并将其放入 `initial_state()` 方法中，如第 9 行所示： |
| :--- | :--- |
| 123456789 | `def initial_state(self, state):self.pbTrainML.setEnabled(state)self.cbData.setEnabled(state)self.cbForecasting.setEnabled(state)self.cbClassifier.setEnabled(state)self.rbRobust.setEnabled(state)self.rbMinMax.setEnabled(state)self.rbStandard.setEnabled(state)self.pbLoad.clicked.connect(self.import_dataset)` |

| 步骤 5 | 运行 `gui_amazon.py` 并点击 **LOAD DATA** 按钮。您将看到两个表格已填充数据。您将看到如图 4.4 所示的结果。 |
| :--- | :--- |
|  | ![Image](img/image153.png) **图 4.4** 两个表格已填充 |

### 绘制案例分布

| 步骤 1 | 定义 `plot_barchart()` 和 `plot_piechart()` 方法，以饼图和条形图绘制分类特征的案例分布： |
| :--- | :--- |
| 1234567891011 | |
| 121314151617181920212223 | `#Defines function to plot case distribution of a categorical feature bar plotdef plot_barchart(self,df,var, widget):ax = df[var].value_counts().plot(kind="barh", ax = widget.canvas.axis1)for i,j in enumerate(df[var].value_counts().values):ax.text(.7,i,j,weight = "bold", fontsize=10)widget.canvas.axis1.set_title("Case distribution "+ " of " + var +" variable", fontsize=14)widget.canvas.figure.tight_layout()widget.canvas.draw()#Defines function to plot case distribution of a categorical feature in pie chartdef plot_piechart(self, df,var, widget):label_list = list(df[var].value_counts().index)df[var].value_counts().plot.pie(ax = widget.canvas.axis1, autopct = "%1.1f%%",colors = sns.color_palette("prism",7),startangle = 60,labels=label_list,wedgeprops={"linewidth":2,"edgecolor":"k"},shadow =True, textprops={'fontsize': 10})widget.canvas.axis1.set_title("Case distribution "+" of " + var +" variable", fontsize=14)widget.canvas.figure.tight_layout()widget.canvas.draw()` |

这是两个定义的函数，用于使用不同类型的图表（条形图和饼图）绘制分类特征的案例分布。让我们逐步了解每个方法：

#### `plot_barchart()` 函数：

1.  该函数接受四个参数：`self`、`df`、`var` 和 `widget`。`self` 参数表明此函数定义在类内部，但没有额外上下文，很难确定其用途。

    *   `df` 是包含数据的数据框。

    *   `var` 是我们想要可视化的分类特征/列的名称。

    *   `widget` 代表图表将显示的控件或画布。

1.  函数首先使用 pandas 的 `plot()` 函数创建一个水平条形图。它使用 `df[var].value_counts()` 获取指定变量中每个类别的计数，然后将其绘制为条形图，`kind="barh"`（水平条形图），绘制在 `widget.canvas.axis1` 上。

2.  for 循环用于向图表中的每个条形添加文本标签。它遍历 `df[var].value_counts().values`（每个类别的计数）的值，并将文本放置在图表上的位置 (0.7, i)，其中 i 代表类别的索引。

3.  `widget.canvas.axis1.set_title()` 函数用于设置图表的标题，其中包含变量名。

4.  `widget.canvas.figure.tight_layout()` 函数确保绘图在画布内布局得当。

5.  最后，调用 `widget.canvas.draw()` 来更新和显示图表。

#### `plot_piechart()` 函数：

1.  与前一个函数类似，此函数接受四个参数：`self`、`df`、`var` 和 `widget`。

2.  它首先通过使用 `df[var].value_counts().index` 提取指定变量的值计数的索引（类别）来创建标签列表 (`label_list`)。

3.  饼图使用 pandas 的 `plot.pie()` 函数创建。它使用变量 `df[var]` 的 `value_counts()` 来确定饼图中每个扇区的大小。

4.  为饼图设置了各种参数，包括 `ax`（图表将显示的画布）、`autopct`（扇区上显示百分比值的格式）、`colors`（扇区的调色板）、`startangle`（第一个扇区开始的角度）、`labels`（每个扇区的标签）、`wedgeprops`（扇区楔形的属性）、`shadow`（是否显示阴影效果）和 `textprops`（扇区上文本的属性）。

5.  使用 `widget.canvas.axis1.set_title()` 设置图表的标题，其中包含变量名。

6.  调用 `widget.canvas.figure.tight_layout()` 以确保布局正确。

7.  最后，使用 `widget.canvas.draw()` 来更新和显示饼图。

这两个函数都提供了分类特征案例分布的可视化表示，使用条形图或饼图。两种方法之间的选择取决于所需的视觉呈现和数据的性质。

| 步骤 2 | 定义 `color_month()`、`line_plot_month()` 和 `sns_plot_month()` 方法，以绘制按月份的数据，如前所述： |
| :--- | :--- |



#### 步骤 3
定义 `choose_plot()` 方法，用于读取 `cbData` 控件的 `currentText` 属性并相应执行操作：

```python
def choose_plot(self):
    strCB = self.cbData.currentText()
    if strCB == 'Case Distribution':
        self.widgetPlot1.canvas.figure.clf()
        self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(121, facecolor = '#ffd1df')
        self.plot_barchart(self.df_dummy, "Year", self.widgetPlot1)
        self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(122, facecolor = '#ffd1df')
        self.plot_piechart(self.df_dummy, "Year", self.widgetPlot1)
        self.widgetPlot2.canvas.figure.clf()
        self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(121, facecolor = '#ffd1df')
        self.plot_barchart(self.df_dummy, "Month", self.widgetPlot2)
        self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(122, facecolor = '#ffd1df')
        self.plot_piechart(self.df_dummy, "Month", self.widgetPlot2)
        self.widgetPlot3.canvas.figure.clf()
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor = '#ffd1df')
        self.plot_barchart(self.df_dummy, "Day", self.widgetPlot3)
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor = '#ffd1df')
        self.plot_piechart(self.df_dummy, "Day", self.widgetPlot3)
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor = '#ffd1df')
        self.plot_barchart(self.df_dummy, "Quarter", self.widgetPlot3)
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor = '#ffd1df')
        self.plot_piechart(self.df_dummy, "Quarter", self.widgetPlot3)
```

让我们分解这个函数的步骤：

1.  `strCB = self.cbData.currentText()`：此行从组合框（`cbData`）中检索当前选中的文本，并将其赋值给变量 `strCB`。
2.  `if strCB == 'Case Distribution':`：此 `if` 语句检查 `strCB` 的值是否等于字符串 `'Case Distribution'`。如果是，则执行以下代码块。
3.  `self.widgetPlot1.canvas.figure.clf()`：此行清除 `widgetPlot1` 画布的当前图形。
4.  `self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(121, facecolor = '#ffd1df')`：此处，向 `widgetPlot1` 画布添加一个新的子图，子图编号为 121（表示一个 1x2 的子图网格，此子图为第一个）。`facecolor` 参数设置子图的背景颜色。
5.  `self.plot_barchart(self.df_dummy, "Year", self.widgetPlot1)`：此行调用 `plot_barchart()` 方法，参数为 `df_dummy` DataFrame、字符串 `"Year"` 作为分类变量，以及 `widgetPlot1` 画布作为显示条形图的控件。
6.  `self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(122, facecolor = '#ffd1df')`：与步骤 4 类似，向 `widgetPlot1` 画布添加第二个子图，子图编号为 122。
7.  `self.plot_piechart(self.df_dummy, "Year", self.widgetPlot1)`：此行调用 `plot_piechart()` 方法，参数与步骤 5 相同，但这次在 `widgetPlot1` 的第二个子图上显示饼图。
8.  上述步骤（3-7）针对 `widgetPlot2` 和 `widgetPlot3` 重复执行，使用不同的分类变量（`"Month"`、`"Day"` 和 `"Quarter"`）和不同的子图配置。

总之，`choose_plot()` 函数从组合框中选择当前选中的文本，如果它匹配 `'Case Distribution'`，则为不同的分类变量（`"Year"`、`"Month"`、`"Day"` 和 `"Quarter"`）在三个不同的画布控件（`widgetPlot1`、`widgetPlot2` 和 `widgetPlot3`）上生成条形图和饼图。该函数首先清除现有图形，然后向每个画布添加子图以显示图表。最后，它使用适当的参数调用 `plot_barchart()` 和 `plot_piechart()` 方法，在相应的子图上生成图表。

#### 步骤 4
将 `cbData` 控件的 `currentIndexChanged()` 事件与 `choose_plot()` 方法连接，并将其放入 `initial_state()` 方法中，如第 10 行所示：

```python
def initial_state(self, state):
    self.pbTrainML.setEnabled(state)
    self.cbData.setEnabled(state)
    self.cbForecasting.setEnabled(state)
    self.cbClassifier.setEnabled(state)
    self.rbRobust.setEnabled(state)
    self.rbMinMax.setEnabled(state)
    self.rbStandard.setEnabled(state)
    self.pbLoad.clicked.connect(self.import_dataset)
    self.cbData.currentIndexChanged.connect(self.choose_plot)
```

#### 步骤 5
运行 `gui_amazon.py`，并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbData` 控件中选择 **Case Distribution** 项。您将看到如图 4.5 所示的结果。

![Image](img/image154.png)

**图 4.5** 案例分布

### 绘制特征分布

#### 步骤 1
定义 `plot_distribution()` 方法，用于在三个控件中绘制特征的折线图和散点图：




#### 函数 `plot_distribution` 说明

该函数负责根据提供的参数绘制各种分布图。让我们分解一下这个函数的步骤：

1.  `self.widgetPlot1.canvas.figure.clf()`：此行清除 `widgetPlot1` 画布的当前图形。

2.  `self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#ffd1df')`：向 `widgetPlot1` 画布添加一个新的子图。子图编号 111 表示一个填充整个画布的单一子图。

3.  `sns.lineplot(data=self.df_dummy[strCB], color='red', linewidth=3, ax=self.widgetPlot1.canvas.axis1)`：此行使用 Seaborn 的 `lineplot` 函数绘制折线图。`data` 参数指定要从 `df_dummy` DataFrame 中绘制的数据，其中 `strCB` 是要绘制的列。线条颜色设置为红色，线宽设置为 3。折线图绘制在 `widgetPlot1.canvas.axis1` 上。

4.  `self.widgetPlot1.canvas.axis1.set_title(strCB + " feature all year", fontsize=20)`：使用提供的 `strCB` 参数设置图表的标题，指示正在绘制的特征以及 "feature all year"。

5.  `self.widgetPlot1.canvas.figure.tight_layout()`：此函数调整子图之间的间距以改善布局。

6.  `self.widgetPlot1.canvas.draw()`：此行更新并显示 `widgetPlot1` 上的图表。

7.  上述步骤（1-6）针对 `widgetPlot2` 和 `widgetPlot3` 重复执行，但使用了不同类型的图表和不同的子图配置。

8.  在 `widgetPlot3` 上创建了几个其他图表和可视化：

    *   散点图：`sns.scatterplot()` 用于创建散点图，其中 `strCB` 在 x 轴上，`feat1` 在 y 轴上，不同年份使用不同颜色。
    *   另一个散点图：`sns.scatterplot()` 用于创建散点图，其中 `strCB` 在 x 轴上，`feat2` 在 y 轴上，不同日期使用不同颜色。
    *   折线图：`self.year_data_mean[strCB].plot()` 和 `self.year_data_ewm[strCB].plot()` 分别使用 `year_data_mean` 和 `year_data_ewm` DataFrame 中的数据创建折线图。
    *   折线图：`self.monthly_data_mean[strCB].plot()` 和 `self.monthly_data_ewm[strCB].plot()` 分别使用 `monthly_data_mean` 和 `monthly_data_ewm` DataFrame 中的数据创建折线图。
    *   自定义图表：`self.sns_plot_month()` 是一个自定义函数，使用 `monthly_data_mean` DataFrame 和 `strCB` 作为感兴趣的列来绘制月度数据。

每个图表都被分配到 `widgetPlot3` 上的特定子图，并设置了适当的标题、标签和图例。调用 `tight_layout()` 函数来调整子图之间的间距，并使用 `widgetPlot3.canvas.draw()` 来更新和显示 `widgetPlot3` 上的图表。

#### 步骤 2

将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'High':
    self.plot_distribution(strCB, "Adj Close", "Volume")
```

#### 步骤 3

运行 `gui_amazon.py` 并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbData` 小部件中选择 **High** 项。您将看到如图 4.6 所示的结果。

![Image](img/image155.png)

**图 4.6** `High` 特征的折线图、散点图、年度和月度分布图

#### 步骤 4

将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Low':
    self.plot_distribution(strCB, "Adj Close", "Volume")
```

#### 步骤 5

运行 `gui_amazon.py` 并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbData` 小部件中选择 **Low** 项。您将看到如图 4.7 所示的结果。

![Image](img/image156.png)

**图 4.7** `Low` 特征的折线图、散点图、年度和月度分布图

#### 步骤 6

将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Open':
    self.plot_distribution(strCB, "Adj Close", "Volume")
```

#### 步骤 7

运行 `gui_amazon.py` 并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbData` 小部件中选择 **Open** 项。您将看到如图 4.8 所示的结果。

![Image](img/image157.png)

**图 4.8** `Open` 特征的折线图、散点图、年度和月度分布图

#### 步骤 8

将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Close':
    self.plot_distribution(strCB, "Open", "Volume")
```

#### 步骤 9

运行 `gui_amazon.py` 并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbData` 小部件中选择 **Close** 项。您将看到如图 4.9 所示的结果。

![Image](img/image158.png)

**图 4.9** `Close` 特征的折线图、散点图、年度和月度分布图

#### 步骤 10

将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Adj Close':
    self.plot_distribution(strCB, "Open", "Volume")
```




### 绘制分组分布图

#### 步骤 11

运行`gui_amazon.py`并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。然后，从`cbData`小部件中选择`Adj Close`项。您将看到如图 4.10 所示的结果。

![Image](img/image159.png)

**图 4.10** `Adj Close`特征的折线图、散点图、按年和按月分布图

#### 步骤 1

定义`plot_group_barchart()`和`plot_group_piechart()`方法，用于绘制特征分组分布的条形图和饼图：

```python
#Defines function to plot grouped distribution of a categorical feature bar plot
def  plot_group_barchart(self,df, var, title, widget):
    ax = df.plot(kind="barh",ax = widget.canvas.axis1)
    for i,j in  enumerate(df.values):
        ax.text(.7,i,j,weight = "bold", fontsize=10)
    widget.canvas.axis1.set_title(title, fontsize=14)
    widget.canvas.axis1.set_xlabel(var)
    widget.canvas.figure.tight_layout()
    widget.canvas.draw()

#Defines function to plot case grouped distribution of a categorical feature in pie chart
def  plot_group_piechart(self, df, title, widget):
    label_list = list(df.index)
    df.plot.pie(ax = widget.canvas.axis1, autopct = "%1.1f%%",
                colors = sns.color_palette("prism",7),
                startangle = 60,
                labels=label_list,
                wedgeprops={"linewidth":2,"edgecolor":"k"},
                shadow =True, textprops={'fontsize': 10})
    widget.canvas.axis1.set_title(title, fontsize=14)
    widget.canvas.figure.tight_layout()
    widget.canvas.draw()
```

让我们逐步分解这两个方法：

1.  `plot_group_barchart(self, df, var, title, widget)`:
    *   此方法接受五个参数：`df`（包含数据的 DataFrame）、`var`（要绘制的分类变量）、`title`（图表标题）和`widget`（显示图表的小部件）。
    *   `ax = df.plot(kind="barh", ax=widget.canvas.axis1)`: 此行使用 DataFrame `df`的`plot`函数创建一个水平条形图。`kind`参数设置为`"barh"`以创建水平条形图，`ax`参数指定要绘制的子图。
    *   `for i, j in enumerate(df.values)`: 此行使用`enumerate`遍历 DataFrame `df`的值，以在每次迭代中获取索引`i`和值`j`。
    *   `ax.text(.7, i, j, weight="bold", fontsize=10)`: 此行在条形图的坐标`(.7, i)`处添加文本注释，值为`j`。文本以粗体字重和字号 10 显示。
    *   `widget.canvas.axis1.set_title(title, fontsize=14)`: 将图表标题设置为提供的`title`参数，字号为 14。
    *   `widget.canvas.axis1.set_xlabel(var)`: 将图表的 x 轴标签设置为提供的`var`参数。
    *   `widget.canvas.figure.tight_layout()`: 调整子图之间的间距以改善布局。
    *   `widget.canvas.draw()`: 在指定的小部件上更新并显示图表。

2.  `plot_group_piechart(self, df, title, widget)`:
    *   此方法接受四个参数：`df`（包含数据的 DataFrame）、`title`（图表标题）和`widget`（显示图表的小部件）。
    *   `label_list = list(df.index)`: 此行从 DataFrame `df`中检索索引值并将其转换为列表。这些索引值将用作饼图的标签。
    *   `df.plot.pie(ax=widget.canvas.axis1, autopct="%1.1f%%", colors=sns.color_palette("prism", 7), startangle=60, labels=label_list, wedgeprops={"linewidth": 2, "edgecolor": "k"}, shadow=True, textprops={'fontsize': 10})`: 此行使用 DataFrame `df`的`plot.pie`函数创建一个饼图。`ax`参数指定要绘制的子图。提供了其他参数（如`autopct`（百分比格式）、`colors`（调色板）、`startangle`（第一个切片的起始角度）、`labels`（每个切片的标签）、`wedgeprops`（楔形属性）、`shadow`（启用阴影效果）和`textprops`（文本属性））来自定义饼图的外观。
    *   `widget.canvas.axis1.set_title(title, fontsize=14)`: 将图表标题设置为提供的`title`参数，字号为 14。
    *   `widget.canvas.figure.tight_layout()`: 调整子图之间的间距以改善布局。
    *   `widget.canvas.draw()`: 在指定的小部件上更新并显示图表。

这些方法旨在为分类特征创建分组分布图（条形图和饼图）。`plot_group_barchart()`函数绘制水平条形图。

#### 步骤 2

将此代码添加到`choose_plot()`方法的末尾：

```python
if strCB == 'Volume':
    self.widgetPlot1.canvas.figure.clf()
    self.widgetPlot1.canvas.axis1 = \
        self.widgetPlot1.canvas.figure.add_subplot(121,
        facecolor = '#ffd1df')
    self.plot_group_barchart(self.df_dummy.groupby('Year')['Volume'].sum(), "Volume",
        "The distribution of Volume by Year",
        self.widgetPlot1)
    self.widgetPlot1.canvas.axis1 = \
        self.widgetPlot1.canvas.figure.add_subplot(122,
        facecolor = '#ffd1df')
    self.plot_group_piechart(self.df_dummy.groupby('Year')['Volume'].sum(),
        "The distribution of Volume by Year",
        self.widgetPlot1)

    self.widgetPlot2.canvas.figure.clf()
    self.widgetPlot2.canvas.axis1 = \
        self.widgetPlot2.canvas.figure.add_subplot(121,
        facecolor = '#ffd1df')
    self.plot_group_barchart(self.df_dummy.groupby('Quarter')['Volume'].sum(), "Volume",
        "The distribution of Volume by Quarter",
        self.widgetPlot2)
    self.widgetPlot2.canvas.axis1 = \
        self.widgetPlot2.canvas.figure.add_subplot(122,
        facecolor = '#ffd1df')
    self.plot_group_piechart(self.df_dummy.groupby('Quarter')['Volume'].sum(),
        "The distribution of Volume by Quarter",
        self.widgetPlot2)

    self.widgetPlot3.canvas.figure.clf()
    self.widgetPlot3.canvas.axis1 = \
        self.widgetPlot3.canvas.figure.add_subplot(221,
        facecolor = '#ffd1df')
    self.plot_group_barchart(self.df_dummy.groupby('Day')['Volume'].sum(), "Volume",
        "The distribution of Volume by Days of Week",
        self.widgetPlot3)
    self.widgetPlot3.canvas.axis1 = \
        self.widgetPlot3.canvas.figure.add_subplot(222,
        facecolor = '#ffd1df')
    self.plot_group_piechart(self.df_dummy.groupby('Day')['Volume'].sum(),
        "The distribution of Volume by Days of Week",
        self.widgetPlot3)
    self.widgetPlot3.canvas.axis1 = \
        self.widgetPlot3.canvas.figure.add_subplot(223,
        facecolor = '#ffd1df')
    self.plot_group_barchart(self.df_dummy.groupby('Month')['Volume'].sum(), "Volume",
        "The distribution of Volume by Month",
        self.widgetPlot3)
    self.widgetPlot3.canvas.axis1 = \
        self.widgetPlot3.canvas.figure.add_subplot(224,
        facecolor = '#ffd1df')
    self.plot_group_piechart(self.df_dummy.groupby('Month')['Volume'].sum(),
        "The distribution of Volume by Month",
        self.widgetPlot3)
```

以下是代码的详细分步说明：

1.  检查`strCB`是否等于`'Volume'`：
    ```python
    if strCB == 'Volume':
    ```

2.  清除第一个图表（`widgetPlot1`）并在第一个小部件（`widgetPlot1.canvas.axis1`）内创建一个子图：
    *   `self.widgetPlot1.canvas.figure.clf()`
    *   `self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(121, facecolor='#ffd1df')`

3.  调用`plot_group_barchart()`函数，为按年分组的`'Volume'`特征创建分组条形图：
    ```python
    self.plot_group_barchart(self.df_dummy.groupby('Year')['Volume'].sum(), "Volume",
        "The distribution of Volume by Year", self.widgetPlot1)
    ```
    在`plot_group_barchart()`函数中：
    *   使用分组数据（`self.df_dummy.groupby('Year')['Volume'].sum()`）和指定的小部件（`widget.canvas.axis1`）创建水平条形图（`df.plot(kind="barh")`）。
    *   遍历条形图中的值，并将值作为文本注释添加到条形上。
    *   设置图表标题以指示特征和分组变量。



# 绘制按月和按年分布的图表

#### 步骤 1
定义 `plot_norm_wise_data()` 方法，用于显示如前所述的归一化按年和按月数据的箱线图、小提琴图、散点图和折线图：

```python
#Plots boxplot, violinplot, stripplot, and heatmap of normalized year-wise data
def plot_norm_wise_data(self, norm_data, ax1, ax2, ax3, ax4, title):
    g = sns.boxplot(data=norm_data, ax=ax1)
    g.xaxis.get_label().set_fontsize(10)
    g.set_title("The box plot of " + title, fontsize=15)
    g = sns.violinplot(data=norm_data, ax=ax2)
    g.xaxis.get_label().set_fontsize(10)
    g.set_title("The violin plot of " + title, fontsize=15)
    g = sns.stripplot(data=norm_data, jitter=True, s=18, alpha=0.3, ax=ax3)
    g.xaxis.get_label().set_fontsize(10)
    g.set_title("The strip plot of " + title, fontsize=15)
    g = sns.lineplot(data=norm_data, marker='s', ax=ax4, linewidth=5)
    g.xaxis.get_label().set_fontsize(30)
    g.set_title("The line plot of " + title, fontsize=15)
    g.set_xlabel("YEAR")
```

#### 步骤 2
将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Year-Wise':
    self.widgetPlot3.canvas.figure.clf()
    self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#ffd1df')
    self.widgetPlot3.canvas.axis2 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#ffd1df')
    self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#ffd1df')
    self.widgetPlot3.canvas.axis4 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#ffd1df')
    norm_data = (self.year_data_mean - self.year_data_mean.min()) / (self.year_data_mean.max() - self.year_data_mean.min())
    self.plot_norm_wise_data(norm_data, self.widgetPlot3.canvas.axis1, self.widgetPlot3.canvas.axis2, self.widgetPlot3.canvas.axis3, self.widgetPlot3.canvas.axis4, "normalized year-wise data")
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.draw()
```

![Image](img/image161.png)
**图 4.12** 显示归一化的按年数据

以下是代码的逐步解释：

1.  代码首先检查 `strCB` 的值是否等于 `'Year-Wise'`。
2.  如果 `strCB` 是 `'Year-Wise'`，代码将执行以下步骤：
3.  第三个绘图区域 (`widgetPlot3`) 被清除，以移除任何先前的内容。
4.  在第三个控件 (`widgetPlot3`) 内创建四个子图 (`widgetPlot3.canvas.axis1`, `widgetPlot3.canvas.axis2`, `widgetPlot3.canvas.axis3`, `widgetPlot3.canvas.axis4`) 以显示可视化结果。
5.  数据通过从每个值中减去最小值并除以范围（最大值减去最小值）进行归一化。此步骤确保数据被缩放到 0 和 1 之间。
6.  然后使用 `plot_norm_wise_data()` 函数绘制归一化数据，该函数以归一化数据和四个子图作为输入。此函数负责以不同格式可视化归一化的按年数据。
7.  最后，调整第三个控件 (`widgetPlot3.canvas.figure`) 的布局，以确保可视化结果被正确排列和显示。
8.  生成的图表被绘制并显示在 `widgetPlot3` 控件中供用户查看。

#### 步骤 3
运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbData` 控件中选择 `Year-Wise` 项。你将看到如图 4.12 所示的结果。

#### 步骤 4
将此代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Month-Wise':
    self.widgetPlot3.canvas.figure.clf()
    self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#ffd1df')
    self.widgetPlot3.canvas.axis2 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#ffd1df')
    self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#ffd1df')
    self.widgetPlot3.canvas.axis4 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#ffd1df')
    norm_data = (self.monthly_data_mean - self.monthly_data_mean.min()) / (self.monthly_data_mean.max() - self.monthly_data_mean.min())
    self.plot_norm_wise_data(norm_data, self.widgetPlot3.canvas.axis1, self.widgetPlot3.canvas.axis2, self.widgetPlot3.canvas.axis3, self.widgetPlot3.canvas.axis4, "normalized month-wise data")
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.draw()
```

代码的逐步解释：

1.  如果变量 `strCB` 等于字符串 `'Month-Wise'`，则执行以下步骤：
2.  `self.widgetPlot3.canvas.figure.clf()`：此行清除与 `widgetPlot3` 关联的画布的当前图形。
3.  `self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#ffd1df')`：此行向图形添加一个索引为 221 的子图（轴）（对应于 2x2 网格中的左上角位置）。`facecolor` 参数将子图的背景色设置为 `'#ffd1df'`。
4.  `self.widgetPlot3.canvas.axis2 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#ffd1df')`：此行向图形添加一个索引为 222 的子图（右上角位置），同样设置背景色。
5.  `self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#ffd1df')`：此行向图形添加一个索引为 223 的子图（左下角位置），并指定背景色。



### 绘制技术指标

#### 步骤 1

定义 `plot_technical_indicators()` 方法，用于绘制 MACD、SMA、RSI、上下轨、标准差以及 Adj Close 列的日收益率，具体如下：

```python
#Plots MACD, SMA, RSI, upper and lower bands, standard deviation, and daily returns of Adj Close column
def plot_technical_indicators(self,df,ax1,ax2,ax3,ax4,ax5):
    stock_close=df["Adj Close"]
    SMA_CLOSE=df['SMA']
    stock_close[:365].plot(title='GLD Moving Average',
        label='GLD', linewidth=3, ax=ax1)
    SMA_CLOSE[:365].plot(label="SMA", linewidth=3, ax=ax1)
    upper_band=df['Upper_band']
    lower_band=df['Lower_band']
    upper_band[:365].plot(title="Upper-Lower Band", 
        label='upper band', linewidth=3, ax=ax1)
    lower_band[:365].plot(label='lower band', linewidth=3, ax=ax1)
    DIF=df['DIF']
    MACD=df['MACD']
    DIF[:365].plot(title='DIF and MACD',
        label='DIF', linewidth=3, ax=ax2)
    MACD[:365].plot(label='MACD', linewidth=3, ax=ax2)
    RSI=df['RSI']
    RSI[:365].plot(title='RSI',label='RSI', linewidth=3, ax=ax3)
    STDEV=df['STDEV']
    STDEV[:365].plot(title='STDEV',label='STDEV', linewidth=3, ax=ax4)
    Daily_Return=df['daily_returns']
    Daily_Return[:365].plot(title="Daily Returns", 
        label='Daily Returns', linewidth=3, ax=ax5)
    ax1.set_ylabel('Price')
    ax2.set_ylabel('Price')
    ax3.set_ylabel('Price')
    ax4.set_ylabel('Price')
    ax5.set_ylabel('Price')
```

#### 步骤 2

将以下代码添加到 `choose_plot()` 方法的末尾：

```python
if strCB == 'Technical Indicators':
    self.widgetPlot3.canvas.figure.clf()
    self.widgetPlot3.canvas.axis1 = \
        self.widgetPlot3.canvas.figure.add_subplot(311,
        facecolor = '#ffd1df')
    self.widgetPlot3.canvas.axis2 = \
        self.widgetPlot3.canvas.figure.add_subplot(312,
        facecolor = '#ffd1df')
    self.widgetPlot3.canvas.axis3 = \
        self.widgetPlot3.canvas.figure.add_subplot(313,
        facecolor = '#ffd1df')
    self.widgetPlot1.canvas.figure.clf()
    self.widgetPlot1.canvas.axis4 = \
        self.widgetPlot1.canvas.figure.add_subplot(111,
        facecolor = '#ffd1df')
    self.widgetPlot2.canvas.figure.clf()
    self.widgetPlot2.canvas.axis5 = \
        self.widgetPlot2.canvas.figure.add_subplot(111,
        facecolor = '#ffd1df')
    self.plot_technical_indicators(self.df,
        self.widgetPlot3.canvas.axis1,
        self.widgetPlot3.canvas.axis2,
        self.widgetPlot3.canvas.axis3,
        self.widgetPlot1.canvas.axis4,
        self.widgetPlot2.canvas.axis5)
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot2.canvas.figure.tight_layout()
    self.widgetPlot1.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.draw()
    self.widgetPlot2.canvas.draw()
    self.widgetPlot1.canvas.draw()
```

代码的逐步解释如下：

1.  如果变量 `strCB` 等于字符串 `'Technical Indicators'`，则执行以下步骤。
2.  清除与 `widgetPlot3` 关联的画布的当前图形。
3.  向与 `widgetPlot3` 关联的图形添加一个子图（轴），索引为 311（对应于 3x1 网格中的顶部位置），并设置背景颜色。
4.  向与 `widgetPlot3` 关联的图形添加一个索引为 312（中间位置）的子图，并指定背景颜色。
5.  向与 `widgetPlot3` 关联的图形添加一个索引为 313（底部位置）的子图，并使用指定的背景颜色。
6.  清除与 `widgetPlot1` 关联的画布的当前图形。
7.  向与 `widgetPlot1` 关联的图形添加一个索引为 111 的子图，并设置背景颜色。
8.  清除与 `widgetPlot2` 关联的画布的当前图形。
9.  向与 `widgetPlot2` 关联的图形添加一个索引为 111 的子图，并使用指定的背景颜色。
10. 调用函数 `plot_technical_indicators()`，并传递数据框 `df` 以及五个子图轴（`axis1`、`axis2`、`axis3`、`axis4`、`axis5`）作为参数。此函数推测会在提供的子图轴上绘制技术指标。
11. 调整与 `widgetPlot3` 关联的图形中子图之间的间距，使其更整齐地适应图形区域。
12. 调整与 `widgetPlot2` 关联的图形中子图之间的间距，使其更整齐地适应图形区域。
13. 调整与 `widgetPlot1` 关联的图形中子图之间的间距，使其更整齐地适应图形区域。
14. 重绘与 `widgetPlot3` 关联的画布以反映所做的更改，显示在子图上绘制了技术指标的更新图形。
15. 重绘与 `widgetPlot2` 关联的画布以反映所做的更改，显示更新后的图形。
16. 重绘与 `widgetPlot1` 关联的画布以反映所做的更改，显示更新后的图形。

#### 步骤 3

运行 `gui_amazon.py`，并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbData` 小部件中选择 `Technical Indicators` 项。您将看到如图 4.14 所示的结果。

![Image](img/image163.png)

**图 4.14** 显示技术指标

# 创建基于回归预测的图形用户界面

#### 用于回归的数据分割

#### 步骤 1

定义 `split_data_regression()` 方法以分割回归数据：



# 数据分割与线性回归预测

#### 数据分割函数

`split_data_regression(self, X)` 函数将数据分割为训练集、测试集和验证集，用于回归任务。以下是步骤分解：

1.  通过创建包含输入 DataFrame `X` 中 "Adj Close" 列值的新 DataFrame `y_final` 来设置目标列。
2.  使用 `drop` 方法（`axis=1`，即列轴）从输入 DataFrame `X` 中移除 "Adj Close" 列。
3.  使用 `MinMaxScaler` 对 `X` 中剩余的特征进行归一化。这会将值缩放到 0 和 1 之间。
4.  使用归一化后的数据创建一个新的 DataFrame `X_final`，保持与 `X` 相同的列名和索引。
5.  打印特征 (`X_final`) 和目标 (`y_final`) DataFrame 的形状。
6.  将偏移大小 `n` 设置为 90。这将用于偏移目标数组以预测接下来的 `n+1` 个样本。
7.  使用 `shift` 方法将 `y_final` DataFrame 向上偏移一个位置。这会偏移目标值，有效地将其与相应的特征对齐以进行预测。
8.  将偏移后的 `y_final` DataFrame 的最后 `n-1` 行赋值给 `y_val`。这将用作验证目标集。
9.  从 `y_final` 中移除最后 `n-1` 行，留下剩余的偏移目标值用于训练。
10. 将 `X_final` DataFrame 的最后 `n-1` 行赋值给 `X_val`。这将用作验证特征集。
11. 从 `X_final` 中移除最后 `n-1` 行，留下剩余的特征值用于训练。
12. 打印上述处理后特征 (`X_final`) 和目标 (`y_final`) DataFrame 的形状，以及目标 DataFrame 的最后 5 行 (`y_final.tail()`)。
13. 将 `y_final` DataFrame 转换为 `float64` 数据类型。
14. 将分割索引计算为 `X_final`（训练数据）长度的 90%。
15. 将 `X_final` 的前 `split_idx` 行赋值给 `X_train`，代表训练特征集。
16. 将 `y_final` 的前 `split_idx` 行赋值给 `y_train`，代表训练目标集。
17. 将 `X_final` 的剩余行（从 `split_idx` 开始）赋值给 `X_test`，代表测试特征集。
18. 将 `y_final` 的剩余行（从 `split_idx` 开始）赋值给 `y_test`，代表测试目标集。
19. 返回以下变量：`X_final`, `y_final`, `X_train`, `y_train`, `X_test`, `y_test`, `X_val`, `y_val`。

该函数本质上通过设置目标列、归一化特征、偏移目标值以及将数据分割为训练集、测试集和验证集，为回归建模准备数据。

#### 步骤 2：修改 `read_dataset()` 方法

修改 `read_dataset()` 方法以调用 `split_data_regression()` 方法，如第 9-11 行所示：

```python
def read_dataset(self, dir):
    # 读取数据集
    df = pd.read_csv(dir)
    # 创建新的 DataFrame
    self.df, self.df_dummy = self.create_new_dfs(df)
    # 为回归分割数据
    self.X_final, self.y_final, self.X_train, self.y_train, \
    self.X_test, self.y_test, self.X_val, \
    self.y_val = self.split_data_regression(self.df)
    # 计算技术指标
    self.compute_technical_indicators(self.df)
```

#### 步骤 3：连接信号与槽

将 `cbForecasting` 控件的 `currentIndexChanged()` 事件与 `choose_forecasting()` 方法连接，并将其放入 `initial_state()` 方法中，如第 11 行所示：

```python
def initial_state(self, state):
    self.pbTrainML.setEnabled(state)
    self.cbData.setEnabled(state)
    self.cbForecasting.setEnabled(state)
    self.cbClassifier.setEnabled(state)
    self.rbRobust.setEnabled(state)
    self.rbMinMax.setEnabled(state)
    self.rbStandard.setEnabled(state)
    self.pbLoad.clicked.connect(self.import_dataset)
    self.cbData.currentIndexChanged.connect(self.choose_plot)
    self.cbForecasting.currentIndexChanged.connect(self.choose_forecasting)
```

### 使用线性回归进行预测

#### 步骤 1：定义辅助函数

定义两个名为 `clear_create_canvas()` 和 `redraw_canvas()` 的辅助函数。

```python
def clear_create_canvas(self):
    self.widgetPlot1.canvas.figure.clf()
    self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#efc0fe')
    self.widgetPlot2.canvas.figure.clf()
    self.widgetPlot2.canvas.axis2 = self.widgetPlot2.canvas.figure.add_subplot(111, facecolor='#efc0fe')
    self.widgetPlot3.canvas.figure.clf()
    self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(421, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis4 = self.widgetPlot3.canvas.figure.add_subplot(422, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis5 = self.widgetPlot3.canvas.figure.add_subplot(423, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis6 = self.widgetPlot3.canvas.figure.add_subplot(424, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis7 = self.widgetPlot3.canvas.figure.add_subplot(425, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis8 = self.widgetPlot3.canvas.figure.add_subplot(426, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis9 = self.widgetPlot3.canvas.figure.add_subplot(427, facecolor='#efc0fe')
    self.widgetPlot3.canvas.axis10 = self.widgetPlot3.canvas.figure.add_subplot(428, facecolor='#efc0fe')

def redraw_canvas(self):
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot2.canvas.figure.tight_layout()
    self.widgetPlot1.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.draw()
    self.widgetPlot2.canvas.draw()
    self.widgetPlot1.canvas.draw()
```

##### `clear_create_canvas()` 函数详解

1.  此方法负责清除和创建用于绘图的画布。
2.  使用 `self.widgetPlot1.canvas.figure.clf()` 清除 `widgetPlot1` 的当前图形。
3.  使用 `self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#efc0fe')` 向 `widgetPlot1` 清除后的图形添加一个新的子图。该子图被赋值给 `self.widgetPlot1.canvas.axis1`。
4.  与 `widgetPlot1` 类似，使用 `self.widgetPlot2.canvas.figure.clf()` 清除 `widgetPlot2` 的当前图形。
5.  使用 `self.widgetPlot2.canvas.figure.add_subplot(111, facecolor='#efc0fe')` 向 `widgetPlot2` 清除后的图形添加一个新的子图。该子图被赋值给 `self.widgetPlot2.canvas.axis2`。
6.  使用 `self.widgetPlot3.canvas.figure.clf()` 清除 `widgetPlot3` 的当前图形。
7.  使用 `self.widgetPlot3.canvas.figure.add_subplot()` 并指定不同的索引和背景颜色，向 `widgetPlot3` 清除后的图形添加多个子图。向 `widgetPlot3` 添加了 10 个子图，编号从 421 到 428。每个子图被赋值给相应的 `self.widgetPlot3.canvas.axisX`，其中 X 的范围是 3 到 10。

##### `redraw_canvas()` 函数详解

1.  此方法负责在绘图完成后更新和重绘画布。



2.  在`widgetPlot3`关联的图形上调用`tight_layout()`方法，以调整子图间距并确保它们更整齐地适应图形区域。

3.  同样，在`widgetPlot2`关联的图形上调用`tight_layout()`方法，以调整子图间距。

4.  在`widgetPlot1`关联的图形上调用`tight_layout()`方法，以调整子图间距。

5.  使用`self.widgetPlot3.canvas.draw()`重绘与`widgetPlot3`关联的画布，以反映所做的更改并显示包含子图的更新图形。

6.  同样，使用`self.widgetPlot2.canvas.draw()`重绘与`widgetPlot2`关联的画布。

7.  使用`self.widgetPlot1.canvas.draw()`重绘与`widgetPlot1`关联的画布。

8.  总之，这些方法提供了一种便捷的方式来清除和创建用于绘图的画布，然后在绘图完成后重绘画布。这确保了图形和子图在应用程序的 GUI 中得到正确更新和显示。所有三个画布小部件（`widgetPlot1`、`widgetPlot2`、`widgetPlot3`）的子图背景颜色均设置为`#efc0fe`。

#### 步骤 2：定义 `choose_forecasting()` 以读取 `cbForecasting` 小部件的 `currentText` 属性并相应操作

```python
def choose_forecasting(self):
    strCB = self.cbForecasting.currentText()
    if strCB == "Linear Regression":
        # Clears and creates canvas
        self.clear_create_canvas()
        lin_reg = LinearRegression()
        self.perform_regression(lin_reg, self.X_final, self.y_final, \
                                self.X_train, self.y_train, self.X_test, self.y_test, \
                                self.X_val, self.y_val, "Linear Regression", "Adj Close", \
                                self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
                                self.widgetPlot3.canvas.axis3, \
                                self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
                                self.widgetPlot3.canvas.axis6, self.widgetPlot3.canvas.axis7, \
                                self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                self.widgetPlot3.canvas.axis10)
        # Redraws canvas
        self.redraw_canvas()
```

该方法负责处理预测方法的选择。以下是该方法功能的解释：

1.  检索所选的预测方法：

2.  该方法从组合框小部件中检索所选的预测方法，并使用`self.cbForecasting.currentText()`将其赋值给变量`strCB`。变量`strCB`将以字符串形式保存所选方法。

3.  执行线性回归：

    *   如果所选的预测方法是“Linear Regression”，则执行以下步骤：

    *   调用`clear_create_canvas(self)`方法来清除和创建用于绘图的画布。

    *   创建`LinearRegression`模型的实例并赋值给变量`lin_reg`。

    *   使用必要的参数调用`perform_regression()`方法，包括`lin_reg`模型、输入特征（`self.X_final`）、目标变量（`self.y_final`）、训练、测试和验证数据集（`self.X_train`、`self.y_train`、`self.X_test`、`self.y_test`、`self.X_val`、`self.y_val`）、标签（“Linear Regression”）、特征（“Adj Close”）以及各自的绘图轴（`self.widgetPlot1.canvas.axis1`、`self.widgetPlot2.canvas.axis2`、`self.widgetPlot3.canvas.axis3`、`self.widgetPlot3.canvas.axis4`、`self.widgetPlot3.canvas.axis5`、`self.widgetPlot3.canvas.axis6`、`self.widgetPlot3.canvas.axis7`、`self.widgetPlot3.canvas.axis8`、`self.widgetPlot3.canvas.axis9`、`self.widgetPlot3.canvas.axis10`）。

    *   `perform_regression()`方法执行回归分析并生成必要的可视化和评估指标。

    *   调用`redraw_canvas(self)`方法来重绘画布并显示生成的绘图。

![Image](img/image164.png)
**图 5.1** 使用线性回归显示预测结果

通过选择“Linear Regression”作为预测方法，代码执行必要的步骤来执行线性回归，包括清除画布、创建回归模型、分析和评估模型性能以及显示可视化。

#### 步骤 3：运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 小部件中选择 `Linear Regression` 项。您将看到如图 5.1 所示的结果。

### 使用随机森林回归进行预测

#### 步骤 1：将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "Random Forest Regression":
    # Clears and creates canvas
    self.clear_create_canvas()
    rf_reg = RandomForestRegressor()
    self.perform_regression(rf_reg, self.X_final, self.y_final, \
                            self.X_train, self.y_train, self.X_test, self.y_test, \
                            self.X_val, self.y_val, "RF Regression", "Adj Close", \
                            self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
                            self.widgetPlot3.canvas.axis3, \
                            self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
                            self.widgetPlot3.canvas.axis6, self.widgetPlot3.canvas.axis7, \
                            self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                            self.widgetPlot3.canvas.axis10)
    # Redraws canvas
    self.redraw_canvas()
```

它处理所选预测方法为“Random Forest Regression”的情况。以下是此部分功能的解释：

1.  执行随机森林回归：

    *   如果所选的预测方法是“Random Forest Regression”，则执行以下步骤：

    *   调用`clear_create_canvas(self)`方法来清除和创建用于绘图的画布。

    *   创建`RandomForestRegressor`模型的实例并赋值给变量`rf_reg`。

    *   使用必要的参数调用`perform_regression()`方法，包括`rf_reg`模型、输入特征（`self.X_final`）、目标变量（`self.y_final`）、训练、测试和验证数据集（`self.X_train`、`self.y_train`、`self.X_test`、`self.y_test`、`self.X_val`、`self.y_val`）、标签（“RF Regression”）、特征（“Adj Close”）以及各自的绘图轴（`self.widgetPlot1.canvas.axis1`、`self.widgetPlot2.canvas.axis2`、`self.widgetPlot3.canvas.axis3`、`self.widgetPlot3.canvas.axis4`、`self.widgetPlot3.canvas.axis5`、`self.widgetPlot3.canvas.axis6`、`self.widgetPlot3.canvas.axis7`、`self.widgetPlot3.canvas.axis8`、`self.widgetPlot3.canvas.axis9`、`self.widgetPlot3.canvas.axis10`）。

    *   `perform_regression()`方法使用随机森林回归模型执行回归分析并生成必要的可视化和评估指标。

    *   调用`redraw_canvas(self)`方法来重绘画布并显示生成的绘图。

通过选择“Random Forest Regression”作为预测方法，代码执行必要的步骤来执行随机森林回归，包括清除画布、创建回归模型、分析和评估模型性能以及显示可视化。

#### 步骤 2：运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 小部件中选择 `Random Forest Regression` 项。您将看到如图 5.2 所示的结果。

![Image](img/image165.png)
**图 5.2** 使用随机森林回归显示预测结果

### 使用决策树回归进行预测

#### 步骤 1：将此代码添加到 `choose_forecasting()` 方法的末尾：



### 使用决策树回归进行预测

此部分处理所选预测方法为“决策树回归”的情况。以下是代码的详细说明：

1.  清除并创建画布：

    调用 `clear_create_canvas(self)` 函数来清除画布，并为新的绘图做好准备。

2.  决策树回归模型：

    *   创建 `DecisionTreeRegressor` 模型的一个实例，并将其赋值给变量 `dt_reg`。

    *   `random_state` 参数设置为 100，以确保结果的可复现性。

3.  执行回归与可视化：

    *   调用 `perform_regression()` 方法，并传入以下参数：

        *   `dt_reg`：决策树回归模型实例。

        *   输入特征 (`self.X_final`) 和目标变量 (`self.y_final`)。

        *   训练集、测试集和验证集：`self.X_train`, `self.y_train`, `self.X_test`, `self.y_test`, `self.X_val`, `self.y_val`。

        *   标签："DT Regression"。

        *   特征："Adj Close"。

        *   用于可视化的绘图坐标轴：`self.widgetPlot1.canvas.axis1`, `self.widgetPlot2.canvas.axis2`, `self.widgetPlot3.canvas.axis3`, `self.widgetPlot3.canvas.axis4`, `self.widgetPlot3.canvas.axis5`, `self.widgetPlot3.canvas.axis6`, `self.widgetPlot3.canvas.axis7`, `self.widgetPlot3.canvas.axis8`, `self.widgetPlot3.canvas.axis9`, `self.widgetPlot3.canvas.axis10`。

4.  调整绘图布局：

    在三个画布图形（`self.widgetPlot3.canvas.figure`, `self.widgetPlot2.canvas.figure`, `self.widgetPlot1.canvas.figure`）中的每一个上调用 `tight_layout()` 方法，以确保绘图的间距和布局得当。

5.  重绘画布：

    在每个画布图形（`self.widgetPlot3.canvas`, `self.widgetPlot2.canvas`, `self.widgetPlot1.canvas`）上调用 `draw()` 方法，以更新并显示在画布上生成的绘图。

总而言之，此代码段通过创建模型、执行回归分析、生成可视化、调整绘图布局以及重绘画布以显示更新后的绘图，来处理“决策树回归”的情况。

```python
if strCB == "Decision Tree Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    dt_reg = DecisionTreeRegressor(random_state=100)
    self.perform_regression(dt_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, self.X_test, self.y_test, \
        self.X_val, self.y_val, "DT Regression", "Adj Close", \
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6, self.widgetPlot3.canvas.axis7, \
        self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9, \
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

#### 步骤 2

运行 `gui_amazon.py`，并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 控件中选择 `Decision Tree Regression` 项。你将看到如图 5.3 所示的结果。

![Image](img/image166.png)

**图 5.3** 展示使用决策树回归的预测结果

### 使用 K 近邻回归进行预测

#### 步骤 1

将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "KNN Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    knn_reg = KNeighborsRegressor(n_neighbors=7)
    self.perform_regression(knn_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, self.X_test, self.y_test, \
        self.X_val, self.y_val, "KNN Regression", "Adj Close",
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

此部分处理所选预测方法为“KNN 回归”的情况。以下是代码的解释：

1.  清除并创建画布：

    调用 `clear_create_canvas(self)` 函数来清除画布，并为新的绘图做好准备。

![Image](img/image167.png)

**图 5.4** 展示使用 KNN 回归的预测结果

2.  KNN 回归模型：

    *   创建 `KNeighborsRegressor` 模型的一个实例，并将其赋值给变量 `knn_reg`。

    *   `n_neighbors` 参数设置为 7，指定了用于回归的邻居数量。

3.  执行回归与可视化：

    *   调用 `perform_regression()` 方法，并传入以下参数：

        *   `knn_reg`：KNN 回归模型实例。

        *   输入特征 (`self.X_final`) 和目标变量 (`self.y_final`)。

        *   训练集、测试集和验证集：`self.X_train`, `self.y_train`, `self.X_test`, `self.y_test`, `self.X_val`, `self.y_val`。

        *   标签："KNN Regression"。

        *   特征："Adj Close"。

        *   用于可视化的绘图坐标轴：`self.widgetPlot1.canvas.axis1`, `self.widgetPlot2.canvas.axis2`, `self.widgetPlot3.canvas.axis3`, `self.widgetPlot3.canvas.axis4`, `self.widgetPlot3.canvas.axis5`, `self.widgetPlot3.canvas.axis6`, `self.widgetPlot3.canvas.axis7`, `self.widgetPlot3.canvas.axis8`, `self.widgetPlot3.canvas.axis9`, `self.widgetPlot3.canvas.axis10`。

4.  重绘画布：

    调用 `redraw_canvas(self)` 函数来重绘画布，显示更新后的绘图。

总而言之，此代码段通过创建模型、执行回归分析、生成可视化以及重绘画布以显示更新后的绘图，来处理“KNN 回归”的情况。

#### 步骤 2

运行 `gui_amazon.py`，并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 控件中选择 `KNN Regression` 项。你将看到如图 5.4 所示的结果。

### 使用 AdaBoost 回归进行预测

#### 步骤 1

将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "Adaboost Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    ada_reg = AdaBoostRegressor(random_state=100, n_estimators=200)
    self.perform_regression(ada_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, self.X_test, self.y_test, \
        self.X_val, self.y_val, "Adaboost Regression", "Adj Close",
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

此部分处理所选预测方法为“AdaBoost 回归”的情况。以下是代码的解释：

1.  清除并创建画布：

    调用 `clear_create_canvas(self)` 函数来清除画布，并为新的绘图做好准备。

2.  AdaBoost 回归模型：

    *   创建 `AdaBoostRegressor` 模型的一个实例，并将其赋值给变量 `ada_reg`。

    *   `random_state` 参数设置为 100，提供一个随机种子以确保结果的可复现性。

    *   `n_estimators` 参数设置为 200，指定了要执行的提升阶段数量。

3.  执行回归与可视化：

    调用 `perform_regression()` 方法，并传入以下参数：

    *   `ada_reg`：AdaBoost 回归模型实例。

    *   输入特征 (`self.X_final`) 和目标变量 (`self.y_final`)。

    *   训练集、测试集和验证集：`self.X_train`, `self.y_train`, `self.X_test`, `self.y_test`, `self.X_val`, `self.y_val`。

    *   标签："Adaboost Regression"。

    *   特征："Adj Close"。



### 使用梯度提升回归进行预测

#### 步骤 1
将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "Gradient Boosting Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    gb_reg = GradientBoostingRegressor(random_state=100)
    self.perform_regression(gb_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, self.X_test, self.y_test, \
        self.X_val, self.y_val, "GB Regression", "Adj Close",\
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,\
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,\
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,\
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

此代码处理所选预测方法为“梯度提升回归”的情况。以下是代码解释：

1.  **清除并创建画布：**
    调用 `clear_create_canvas(self)` 函数来清除画布并为新的绘图做准备。

2.  **梯度提升回归模型：**
    *   创建 `GradientBoostingRegressor` 模型的一个实例，并将其赋值给变量 `gb_reg`。
    *   `random_state` 参数设置为 100，提供一个随机种子以确保结果可复现。

3.  **执行回归与可视化：**
    调用 `perform_regression()` 方法，传入以下参数：
    *   `gb_reg`：梯度提升回归模型实例。
    *   输入特征 (`self.X_final`) 和目标变量 (`self.y_final`)。
    *   训练集、测试集和验证集：`self.X_train`、`self.y_train`、`self.X_test`、`self.y_test`、`self.X_val`、`self.y_val`。
    *   标签："GB Regression"。
    *   特征："Adj Close"。
    *   用于可视化的绘图坐标轴：`self.widgetPlot1.canvas.axis1`、`self.widgetPlot2.canvas.axis2`、`self.widgetPlot3.canvas.axis3`、`self.widgetPlot3.canvas.axis4`、`self.widgetPlot3.canvas.axis5`、`self.widgetPlot3.canvas.axis6`、`self.widgetPlot3.canvas.axis7`、`self.widgetPlot3.canvas.axis8`、`self.widgetPlot3.canvas.axis9`、`self.widgetPlot3.canvas.axis10`。

4.  **重绘画布：**
    调用 `redraw_canvas(self)` 函数来重绘画布，显示更新后的图表。

总之，此代码段通过创建模型、使用梯度提升执行回归分析、生成可视化图表并重绘画布以显示更新后的图表，来处理“梯度提升回归”的情况。

#### 步骤 2
运行 `gui_amazon.py`，并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 控件中选择 `Gradient Boosting Regression` 项。你将看到如图 5.6 所示的结果。

![Image](img/image169.png)

**图 5.6** 展示使用梯度提升回归的预测结果

### 使用极端梯度提升回归进行预测

#### 步骤 1
将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "XGB Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    xgb_reg = XGBRegressor(random_state=100)
    self.perform_regression(xgb_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, self.X_test, self.y_test, \
        self.X_val, self.y_val, "XGB Regression", "Adj Close",\
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,\
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,\
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,\
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

以下是代码的逐步解释：

1.  代码检查变量 `strCB` 的值是否等于 "XGB Regression"。
2.  如果条件为真，则调用 `clear_create_canvas(self)` 函数。此函数清除并创建用于绘图的画布对象。
3.  创建 `XGBRegressor` 类的一个实例，其中 `random_state` 参数设置为 100。
4.  调用 `perform_regression()` 函数，传入以下参数：
    *   `xgb_reg`：`XGBRegressor` 模型实例。
    *   `self.X_final`：整个数据集的输入特征。
    *   `self.y_final`：整个数据集的目标变量。
    *   `self.X_train`：训练集的输入特征。
    *   `self.y_train`：训练集的目标变量。
    *   `self.X_test`：测试集的输入特征。
    *   `self.y_test`：测试集的目标变量。
    *   `self.X_val`：验证集的输入特征。
    *   `self.y_val`：验证集的目标变量。
    *   "XGB Regression"：回归模型的标签。
    *   "Adj Close"：特征标签。
    *   `self.widgetPlot1.canvas.axis1` 到 `self.widgetPlot3.canvas.axis10`：用于绘制结果的坐标轴对象。
5.  `perform_regression()` 函数使用给定的模型和数据执行回归分析，打印各种评估指标和预测结果，并创建散点图、直方图和折线图以可视化结果。
6.  在执行回归分析并绘图后，调用 `redraw_canvas(self)` 函数。此函数调整画布对象的布局并重绘它们。

#### 步骤 2
运行 `gui_amazon.py`，并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 控件中选择 `XGB Regression` 项。你将看到如图 5.7 所示的结果。

![Image](img/image170.png)

**图 5.7** 展示使用 XGB 回归的预测结果

### 使用轻量级梯度提升机回归进行预测

#### 步骤 1
将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "LGBM Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    lgbm_reg = LGBMRegressor(random_state=100)
    self.perform_regression(lgbm_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, \
        self.X_test, self.y_test, self.X_val, self.y_val, \
        "LGBM Regression", "Adj Close",\
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,\
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,\
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,\
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

此代码块与前一个类似，但它检查变量 `strCB` 的值是否等于 "LGBM Regression"。如果条件为真，则使用 LightGBM (`LGBMRegressor`) 模型执行回归分析。以下是步骤分解：

1.  代码检查变量 `strCB` 的值是否等于 "LGBM Regression"。



### 使用 CatBoost 回归进行预测

#### 步骤 1
将以下代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "Catboost Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    cb_reg = CatBoostRegressor(random_state=100)
    self.perform_regression(cb_reg, self.X_final, self.y_final, \
                            self.X_train, self.y_train, \
                            self.X_test, self.y_test, self.X_val, self.y_val, \
                            "Catboost Regression", "Adj Close", \
                            self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
                            self.widgetPlot3.canvas.axis3, \
                            self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
                            self.widgetPlot3.canvas.axis6, \
                            self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
                            self.widgetPlot3.canvas.axis9, \
                            self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

![Image](img/image172.png)
**图 5.9** 展示使用 CatBoost 回归的预测结果

此代码块是另一个条件语句，用于检查变量 `strCB` 的值是否等于 "Catboost Regression"。如果条件为真，则使用 CatBoost (`CatBoostRegressor`) 模型执行回归分析。以下是步骤分解：

1.  代码检查变量 `strCB` 的值是否等于 "Catboost Regression"。

2.  如果条件为真，则调用 `clear_create_canvas(self)` 函数。此函数清除并创建用于绘图的画布对象。

3.  创建一个 `CatBoostRegressor` 类的实例，并将 `random_state` 参数设置为 100。

4.  调用 `perform_regression()` 函数，传入以下参数：
    *   `cb_reg`：`CatBoostRegressor` 模型实例。
    *   `self.X_final`：整个数据集的输入特征。
    *   `self.y_final`：整个数据集的目标变量。
    *   `self.X_train`：训练集的输入特征。
    *   `self.y_train`：训练集的目标变量。
    *   `self.X_test`：测试集的输入特征。
    *   `self.y_test`：测试集的目标变量。
    *   `self.X_val`：验证集的输入特征。
    *   `self.y_val`：验证集的目标变量。
    *   `"Catboost Regression"`：回归模型的标签。
    *   `"Adj Close"`：特征标签。
    *   `self.widgetPlot1.canvas.axis1` 到 `self.widgetPlot3.canvas.axis10`：用于绘制结果的坐标轴对象。

5.  `perform_regression()` 函数使用给定的模型和数据执行回归分析，打印各种评估指标和预测结果，并创建散点图、直方图和折线图以可视化结果。

在执行并绘制回归分析后，调用 `redraw_canvas(self)` 函数。此函数调整画布对象的布局并重新绘制它们。

#### 步骤 2
运行 `gui_amazon.py`，并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbForecasting` 控件中选择 **Catboost Regression** 选项。你将看到如图 5.9 所示的结果。

### 使用支持向量回归进行预测

#### 步骤 1
将以下代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "SVR Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    svm_reg = SVR()
    self.perform_regression(svm_reg, self.X_final, self.y_final, \
                            self.X_train, self.y_train, \
                            self.X_test, self.y_test, self.X_val, self.y_val, \
                            "SVR Regression", "Adj Close", \
                            self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
                            self.widgetPlot3.canvas.axis3, \
                            self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
                            self.widgetPlot3.canvas.axis6, \
                            self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
                            self.widgetPlot3.canvas.axis9, \
                            self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

此代码块是另一个条件语句，用于检查变量 `strCB` 的值是否等于 "SVR Regression"。如果条件为真，则使用支持向量回归 (SVR) 模型执行回归分析。以下是步骤分解：

1.  代码检查变量 `strCB` 的值是否等于 "SVR Regression"。

2.  如果条件为真，则调用 `clear_create_canvas(self)` 函数。此函数清除并创建用于绘图的画布对象。

3.  创建一个 `SVR` 类的实例，未指定任何参数，使用默认设置。

4.  调用 `perform_regression()` 函数，传入以下参数：
    *   `svm_reg`：`SVR` 模型实例。
    *   `self.X_final`：整个数据集的输入特征。
    *   `self.y_final`：整个数据集的目标变量。
    *   `self.X_train`：训练集的输入特征。
    *   `self.y_train`：训练集的目标变量。
    *   `self.X_test`：测试集的输入特征。
    *   `self.y_test`：测试集的目标变量。
    *   `self.X_val`：验证集的输入特征。
    *   `self.y_val`：验证集的目标变量。
    *   `"SVR Regression"`：回归模型的标签。
    *   `"Adj Close"`：特征标签。
    *   `self.widgetPlot1.canvas.axis1` 到 `self.widgetPlot3.canvas.axis10`：用于绘制结果的坐标轴对象。

5.  `perform_regression()` 函数使用给定的模型和数据执行回归分析，打印各种评估指标和预测结果，并创建散点图、直方图和折线图以可视化结果。

在执行并绘制回归分析后，调用 `redraw_canvas(self)` 函数。此函数调整画布对象的布局并重新绘制它们。

#### 步骤 2
运行 `gui_amazon.py`，并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。然后，从 `cbForecasting` 控件中选择 **SVR Regression** 选项。你将看到如图 5.10 所示的结果。

![Image](img/image173.png)
**图 5.10** 展示使用 SVR 回归的预测结果

### 使用多层感知器回归进行预测



# 使用 MLP 回归进行预测

#### 步骤 1

将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "MLP Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    mlp_reg = MLPRegressor(random_state=100, max_iter=1000)
    self.perform_regression(mlp_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, \
        self.X_test, self.y_test, self.X_val, self.y_val, \
        "MLP Regression", "Adj Close",\
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,\
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,\
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,\
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

让我们更详细地分解这个代码块：

1.  代码检查变量 `strCB` 的值是否等于字符串 "MLP Regression"。

2.  如果条件为真，则调用 `clear_create_canvas(self)` 函数。此函数负责清除和创建用于绘图的画布对象。

3.  创建 `MLPRegressor` 类的一个实例并赋值给变量 `mlp_reg`。`MLPRegressor` 是来自 scikit-learn 库的一个类，代表多层感知机（MLP）回归模型。它接受两个参数：

    *   `random_state=100`：这将随机种子设置为 100，确保结果的可重现性。

    *   `max_iter=1000`：这设置了 `MLPRegressor` 模型训练过程的最大迭代次数。

4.  调用 `perform_regression()` 函数并传入多个参数：

    *   `mlp_reg`：在上一步中创建的 MLPRegressor 实例。

    *   `self.X_final`, `self.y_final`：整个数据集的输入特征和目标变量。

    *   `self.X_train`, `self.y_train`：训练集的输入特征和目标变量。

    *   `self.X_test`, `self.y_test`：测试集的输入特征和目标变量。

    *   `self.X_val`, `self.y_val`：验证集的输入特征和目标变量。

    *   "MLP Regression"：回归模型的标签。

    *   "Adj Close"：被预测特征的标签。

    *   `self.widgetPlot1.canvas.axis1` 到 `self.widgetPlot3.canvas.axis10`：这些是与不同图表关联的坐标轴对象，用于可视化回归分析的结果。

5.  `perform_regression()` 函数负责使用给定的模型和数据执行回归分析。它执行训练、预测和评估步骤，并创建各种图表以可视化结果。它可能包括计算评估指标，如均方误差（MSE）、平均绝对误差（MAE）和 R 平方值。

回归分析完成后，调用 `redraw_canvas(self)` 函数。此函数调整画布对象的布局并重新绘制它们，确保更新后的图表正确显示。

#### 步骤 2

运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 小部件中选择 `MLP Regression` 项。你将看到如图 5.11 所示的结果。

![Image](img/image174.png)

**图 5.11** 显示使用 MLP 回归的预测结果

### 使用 LASSO 回归进行预测

#### 步骤 1

将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "Lasso Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    lasso_reg = LassoCV(n_alphas=1000, max_iter=3000, random_state=0)
    self.perform_regression(lasso_reg, self.X_final, self.y_final,\
        self.X_train, self.y_train, \
        self.X_test, self.y_test, self.X_val, self.y_val, \
        "Lasso Regression", "Adj Close",\
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,\
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,\
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,\
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

让我们更详细地分解这个代码块：

1.  代码检查变量 `strCB` 的值是否等于字符串 "Lasso Regression"。

2.  如果条件为真，则调用 `clear_create_canvas(self)` 函数。此函数清除和创建用于绘图的画布对象。

3.  创建 `LassoCV` 类的一个实例并赋值给变量 `lasso_reg`。`LassoCV` 是来自 scikit-learn 库的一个类，代表带有交叉验证的 Lasso 回归模型。它接受以下参数：

    *   `n_alphas=1000`：在交叉验证期间要测试的 alpha（或正则化强度）的数量。

    *   `max_iter=3000`：Lasso 回归算法的最大迭代次数。

    *   `random_state=0`：用于结果可重现性的随机种子。

4.  调用 `perform_regression()` 函数并传入多个参数：

    *   `lasso_reg`：在上一步中创建的 LassoCV 实例。

    *   `self.X_final`, `self.y_final`：整个数据集的输入特征和目标变量。

    *   `self.X_train`, `self.y_train`：训练集的输入特征和目标变量。

    *   `self.X_test`, `self.y_test`：测试集的输入特征和目标变量。

    *   `self.X_val`, `self.y_val`：验证集的输入特征和目标变量。

    *   "Lasso Regression"：回归模型的标签。

    *   "Adj Close"：被预测特征的标签。

    *   `self.widgetPlot1.canvas.axis1` 到 `self.widgetPlot3.canvas.axis10`：这些是与不同图表关联的坐标轴对象，用于可视化回归分析的结果。

5.  `perform_regression()` 函数负责使用给定的模型和数据执行回归分析。它执行训练、预测和评估步骤，并创建各种图表以可视化结果。它可能包括计算评估指标，如均方误差（MSE）、平均绝对误差（MAE）和 R 平方值。

回归分析完成后，调用 `redraw_canvas(self)` 函数。此函数调整画布对象的布局并重新绘制它们，确保更新后的图表正确显示。

#### 步骤 2

运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。然后，从 `cbForecasting` 小部件中选择 `Lasso Regression` 项。你将看到如图 5.12 所示的结果。

![Image](img/image175.png)

**图 5.12** 显示使用 Lasso 回归的预测结果

### 使用 RIDGE 回归进行预测

#### 步骤 1

将此代码添加到 `choose_forecasting()` 方法的末尾：

```python
if strCB == "Ridge Regression":
    #Clears and creates canvas
    self.clear_create_canvas()
    ridge_reg = RidgeCV(gcv_mode='auto')
    self.perform_regression(ridge_reg, self.X_final, self.y_final, \
        self.X_train, self.y_train, \
        self.X_test, self.y_test, self.X_val, self.y_val, \
        "Ridge Regression", "Adj Close",\
        self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, \
        self.widgetPlot3.canvas.axis3,\
        self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, \
        self.widgetPlot3.canvas.axis6,\
        self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, \
        self.widgetPlot3.canvas.axis9,\
        self.widgetPlot3.canvas.axis10)
    #Redraws canvas
    self.redraw_canvas()
```

让我们更详细地分解这个代码块：

1.  代码检查变量 `strCB` 的值是否等于字符串 "Ridge Regression"。

2.  如果条件为真，则调用 `clear_create_canvas(self)` 函数。此函数清除和创建用于绘图的画布对象。



3.  创建一个`RidgeCV`类的实例并赋值给变量`ridge_reg`。`RidgeCV`是 scikit-learn 库中的一个类，代表带有交叉验证的岭回归模型。它接受以下参数：

`gcv_mode='auto'`：广义交叉验证的模式。将其设置为'auto'可让模型根据问题规模和其他因素自动选择最佳模式。![Image](img/image176.png)**图 5.13** 展示使用岭回归的预测结果

1.  调用`perform_regression()`函数并传入多个参数：

*   `ridge_reg`：上一步创建的`RidgeCV`实例。

*   `self.X_final`, `self.y_final`：整个数据集的输入特征和目标变量。

*   `self.X_train`, `self.y_train`：训练集的输入特征和目标变量。

*   `self.X_test`, `self.y_test`：测试集的输入特征和目标变量。

*   `self.X_val`, `self.y_val`：验证集的输入特征和目标变量。

*   "Ridge Regression"：回归模型的标签。

*   "Adj Close"：被预测特征的标签。

*   `self.widgetPlot1.canvas.axis1` 到 `self.widgetPlot3.canvas.axis10`：这些是与不同图表关联的坐标轴对象，用于可视化回归分析的结果。

`perform_regression()`函数负责使用给定的模型和数据执行回归分析。它执行训练、预测和评估步骤，并创建各种图表以可视化结果。它可能包括计算评估指标，如均方误差（MSE）、平均绝对误差（MAE）和 R 平方值。

1.  回归分析完成后，调用`redraw_canvas(self)`函数。此函数调整画布对象的布局并重新绘制它们，确保更新后的图表正确显示。

 |

| 步骤 2 | 运行`gui_amazon.py`并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。然后，从`cbForecasting`控件中选择`Ridge Regression`项。你将看到如图 5.13 所示的结果。 |

### 为每日收益预测创建图形用户界面

### 实现特征缩放和数据分割

| 步骤 1 | 修改`import_dataset()`方法以启用`pbTrainML`控件，如第 27 行所示：

&#124; 123456789101112131415161718192021222324252627 &#124; def  import_dataset(self):curr_path = os.getcwd()dataset_dir = curr_path + "/Amazon.csv"self.read_dataset(dataset_dir)print("Dataframe has been read...")#Populates cbData and cbForecastingself.populate_cbData()self.populate_cbForecasting()#Populates tables with dataself.populate_table(self.df, self.twData1)self.label1.setText('Data for Forecasting')self.populate_table(self.df_dummy, self.twData2)self.label2.setText('Data for Visualization')#Turns off pbLoadself.pbLoad.setEnabled(False)#Turns on cbForecasting and cbDataself.cbForecasting.setEnabled(True)self.cbData.setEnabled(True)#Turns on pbTrainML widgetself.pbTrainML.setEnabled(True) &#124;

 |

| 步骤 2 | 定义`split_data()`以将数据集分割为训练和测试数据，并应用鲁棒缩放器、归一化和标准化特征缩放。以下是`split_data()`函数的详细分步说明：

1.  提取输入和输出变量：该函数首先调用`extract_data()`方法，从 DataFrame `self.df`中提取输入特征（X）和目标变量（y）。此步骤假设`extract_data()`方法在代码的其他地方已定义，并返回 X 和 y。

1.  使用 SMOTE 重采样数据：为了解决类别不平衡问题，该函数使用合成少数类过采样技术（SMOTE）。SMOTE 通过在相邻样本之间插值来为少数类生成合成样本。这种重采样技术有助于平衡数据集中的类别，并提高机器学习模型的性能。创建一个具有特定随机状态的 SMOTE 对象以确保可重复性。然后，对输入特征 X 和目标变量 y 调用`fit_resample()`方法以生成重采样数据，并将其赋值回 X 和 y。

1.  将数据分割为训练集和测试集：使用 scikit-learn 库中的`train_test_split()`函数将重采样数据（X 和 y）分割为独立的训练集和测试集。此函数根据指定的测试集大小随机将数据划分为两个子集。测试集大小决定了分配用于测试的数据比例，而剩余数据用于训练。该函数还在分割前打乱数据（`shuffle=True`），并通过基于目标变量 y 进行分层来确保类别分布在分割中得以保留。分割后的数据被赋值给`X_train`、`X_test`、`y_train`和`y_test`变量。

1.  使用鲁棒缩放器归一化数据：使用鲁棒缩放器对训练和测试数据进行归一化。`RobustScaler`是 scikit-learn 中的一个对象，它使用对异常值具有鲁棒性的统计量来缩放特征。首先，创建一个`RobustScaler`对象。然后，创建训练和测试数据（`X_train`和`X_test`）以及相应的目标变量（`y_train`和`y_test`）的副本。这些副本用于保留原始数据以供将来参考。使用`rob_scaler`对象对`X_train`调用`fit_transform`方法，根据训练数据计算缩放参数并相应地转换训练数据。然后，对`X_test`使用`transform`方法，使用相同的缩放参数转换测试数据。归一化后的训练数据赋值给`self.X_train_rob`，归一化后的测试数据赋值给`self.X_test_rob`。

1.  保存预处理数据：使用`joblib.dump`函数将预处理数据（包括`self.X_train_rob`、`self.X_test_rob`、`self.y_train_rob`和`self.y_test_rob`）保存到单独的 pickle 文件中。Pickle 文件是一种二进制格式，用于持久存储 Python 对象，允许数据在以后加载和使用，而无需重新计算或预处理。数据以有意义的文件名保存，例如'X_train_rob.pkl'、'X_test_rob.pkl'、'y_train_rob.pkl'和'y_test_rob.pkl'，以便于识别和检索。

1.  使用不同的缩放器重复归一化：使用另外两个缩放器（MinMax Scaler 和 Standard Scaler）重复数据归一化过程。与上一步类似，创建训练和测试数据的副本以保留原始数据。然后，使用相应的缩放器对训练数据进行归一化，并使用相同的缩放参数转换测试数据。归一化后的训练数据和转换后的测试数据被赋值给不同的变量（`self.X_train_norm`、`self.X_test_norm`、`self.X_train_stand`、`self.X_test_stand`）。这些预处理数据也使用`joblib.dump`保存到单独的 pickle 文件中。

通过执行这些步骤，`split_data()`函数确保数据被正确重采样、分割为训练集和测试集，并使用不同的缩放技术进行归一化。然后，预处理数据被保存到 pickle 文件中，以供将来在模型训练和评估中使用。



#### 步骤 3：定义 `split_data_ML()` 方法以执行将数据集拆分为训练数据和测试数据：

```python
def split_data_ML(self):
    # Loads or creates robust scaled, minmax scaled, and standard scaled train and test sets
    if path.isfile('X_train_rob.pkl'):
        self.X_train_rob, self.X_test_rob, self.y_train_rob, \
            self.y_test_rob = self.load_rob_files()
        self.X_train_norm, self.X_test_norm, self.y_train_norm, \
            self.y_test_norm = self.load_norm_files()
        self.X_train_stand, self.X_test_stand, \
            self.y_train_stand, self.y_test_stand = \
            self.load_stand_files()
    else:
        self.split_data()

    # Prints each shape
    print('X train ROB: ', self.X_train_rob.shape)
    print('X test ROB: ', self.X_test_rob.shape)
    print('Y train ROB: ', self.y_train_rob.shape)
    print('Y test ROB: ', self.y_test_rob.shape)

    # Prints each shape
    print('X train NORM: ', self.X_train_norm.shape)
    print('X test NORM: ', self.X_test_norm.shape)
    print('Y train NORM: ', self.y_train_norm.shape)
    print('Y test NORM: ', self.y_test_norm.shape)

    # Prints each shape
    print('X train STAND: ', self.X_train_stand.shape)
    print('Y train STAND: ', self.y_train_stand.shape)
    print('X test STAND: ', self.X_test_stand.shape)
    print('Y test STAND: ', self.y_test_stand.shape)

def load_rob_files(self):
    X_train_rob = joblib.load('X_train_rob.pkl')
    X_test_rob = joblib.load('X_test_rob.pkl')
    y_train_rob = joblib.load('y_train_rob.pkl')
    y_test_rob = joblib.load('y_test_rob.pkl')
    return X_train_rob, X_test_rob, y_train_rob, y_test_rob

def load_norm_files(self):
    X_train_norm = joblib.load('X_train_norm.pkl')
    X_test_norm = joblib.load('X_test_norm.pkl')
    y_train_norm = joblib.load('y_train_norm.pkl')
    y_test_norm = joblib.load('y_test_norm.pkl')
    return X_train_norm, X_test_norm, y_train_norm, y_test_norm

def load_stand_files(self):
    X_train_stand = joblib.load('X_train_stand.pkl')
    X_test_stand = joblib.load('X_test_stand.pkl')
    y_train_stand = joblib.load('y_train_stand.pkl')
    y_test_stand = joblib.load('y_test_stand.pkl')
    return X_train_stand, X_test_stand, y_train_stand, y_test_stand
```

让我们逐步分解每个方法：

1.  `split_data_ML(self)` 方法：
    1.  使用 `os` 模块的 `path.isfile` 函数检查包含预处理数据的 pickle 文件（`X_train_rob.pkl` 等）是否存在。如果文件存在，意味着数据之前已被拆分并保存，因此该方法继续使用 `load_rob_files()`、`load_norm_files()` 和 `load_stand_files()` 方法加载数据。
    2.  如果 pickle 文件不存在，意味着数据需要被拆分和预处理。在这种情况下，它调用 `split_data()` 方法来执行数据拆分和归一化。
    3.  打印每个数据集（训练集和测试集）在鲁棒缩放、最小最大缩放和标准缩放版本下的形状。这提供了每个数据集中样本数和特征数的信息。

2.  `load_rob_files(self)` 方法：
    1.  使用 `joblib.load()` 函数从 `'X_train_rob.pkl'` 文件加载鲁棒缩放的训练数据 (`X_train_rob`)。
    2.  从 `'X_test_rob.pkl'` 文件加载鲁棒缩放的测试数据 (`X_test_rob`)。
    3.  从 `'y_train_rob.pkl'` 文件加载鲁棒缩放的训练目标变量 (`y_train_rob`)。
    4.  从 `'y_test_rob.pkl'` 文件加载鲁棒缩放的测试目标变量 (`y_test_rob`)。
    5.  以元组形式返回加载的数据 (`X_train_rob`, `X_test_rob`, `y_train_rob`, `y_test_rob`)。

3.  `load_norm_files(self)` 方法：
    1.  使用 `joblib.load()` 函数从 `'X_train_norm.pkl'` 文件加载最小最大缩放的训练数据 (`X_train_norm`)。
    2.  从 `'X_test_norm.pkl'` 文件加载最小最大缩放的测试数据 (`X_test_norm`)。
    3.  从 `'y_train_norm.pkl'` 文件加载最小最大缩放的训练目标变量 (`y_train_norm`)。
    4.  从 `'y_test_norm.pkl'` 文件加载最小最大缩放的测试目标变量 (`y_test_norm`)。
    5.  以元组形式返回加载的数据 (`X_train_norm`, `X_test_norm`, `y_train_norm`, `y_test_norm`)。

4.  `load_stand_files(self)` 方法：
    1.  使用 `joblib.load()` 函数从 `'X_train_stand.pkl'` 文件加载标准缩放的训练数据 (`X_train_stand`)。
    2.  从 `'X_test_stand.pkl'` 文件加载标准缩放的测试数据 (`X_test_stand`)。
    3.  从 `'y_train_stand.pkl'` 文件加载标准缩放的训练目标变量 (`y_train_stand`)。
    4.  从 `'y_test_stand.pkl'` 文件加载标准缩放的测试目标变量 (`y_test_stand`)。
    5.  以元组形式返回加载的数据 (`X_train_stand`, `X_test_stand`, `y_train_stand`, `y_test_stand`)。

这些方法旨在处理从 pickle 文件加载预处理数据。如果文件存在，它们会加载数据；如果文件不存在，它们会假设数据需要使用 `split_data()` 方法进行拆分和预处理。加载的数据随后被返回以供进一步使用，例如模型训练和评估。

#### 步骤 4：定义 `train_model_ML()` 方法以调用 `split_data_ML()` 方法。

```python
def train_model_ML(self):
    self.split_data_ML()
    # Turns on two widgets
    self.cbData.setEnabled(True)
    self.cbClassifier.setEnabled(True)
    # Turns off pbTrainML
    self.pbTrainML.setEnabled(False)
    # Turns on three radio buttons
    self.rbRobust.setEnabled(True)
    self.rbRobust.setChecked(True)
    self.rbMinMax.setEnabled(True)
    self.rbStandard.setEnabled(True)
```

让我们逐步了解 `train_model_ML(self)` 方法：

1.  `self.split_data_ML()`：调用此方法来拆分和加载预处理数据。它执行必要的数据拆分，并将数据加载到相应的变量中。
2.  启用控件和按钮：
    1.  `self.cbData.setEnabled(True)`：此行启用 `cbData` 控件，可能是一个下拉框或组合框，允许用户选择数据选项。



2.  `self.cbClassifier.setEnabled(True)`: 此行代码启用 `cbClassifier` 控件，推测为另一个下拉框或组合框，允许用户选择分类器选项。

3.  `self.pbTrainML.setEnabled(False)`: 此行代码禁用 `pbTrainML` 按钮，推测为用于触发模型训练过程的按钮。

4.  `self.rbRobust.setEnabled(True)`: 此行代码启用 `rbRobust` 单选按钮，该按钮与鲁棒缩放选项相关。

5.  `self.rbRobust.setChecked(True)`: 此行代码将 `rbRobust` 单选按钮设置为默认选中状态。

6.  `self.rbMinMax.setEnabled(True)`: 此行代码启用 `rbMinMax` 单选按钮，该按钮与最小最大缩放选项相关。

7.  `self.rbStandard.setEnabled(True)`: 此行代码启用 `rbStandard` 单选按钮，该按钮与标准缩放选项相关。

这些代码行操作了用户界面中各种控件和按钮的状态与行为，允许用户与应用程序交互，并选择数据和分类器选项。

| 步骤 5 | 将 `pbTrainML` 控件的 `clicked()` 事件与 `train_model_ML()` 方法连接，并将其放入 `initial_state()` 方法中，如第 12 行所示： |

| 步骤 6 | 运行 `gui_amazon.py`，您将看到其他控件最初处于禁用状态。点击 `LOAD DATA` 按钮。两个表格将被填充，`LOAD DATA` 按钮被禁用，而 `TRAIN ML MODEL` 按钮被启用。然后，点击 `TRAIN ML MODEL` 按钮。您将看到 `cbClassifier` 被启用，而 `pbTrainML` 被禁用。您还会在工作目录中找到四个用于机器学习的训练和测试 pkl 文件。 |

### 定义辅助函数

| 步骤 1 | 定义 `plot_real_pred_val()` 方法以绘制真实值和预测值，并定义 `plot_cm()` 方法以计算并绘制混淆矩阵： |

以下是每个方法的逐步解释，不包含显式代码：

1.  `plot_real_pred_val(self, Y_pred, Y_test, widget, title)`: 此方法负责绘制某个目标变量的预测值与真实值。

    1.  计算指标：该方法通过比较预测值 (`Y_pred`) 与实际值 (`Y_test`) 来计算准确率分数。

    2.  输出图表：该方法创建一个散点图以可视化预测值和实际值。预测值用黄色点表示，而实际值用红色点表示。图表还包括一个标题，指示目标变量，准确率分数作为 x 轴标签，以及一个图例以区分预测值和实际值。

2.  `plot_cm(self, Y_pred, Y_test, widget, title)`: 此方法用于绘制混淆矩阵，以评估分类模型的性能。

    1.  创建混淆矩阵：该方法通过比较预测值 (`Y_pred`) 与实际值 (`Y_test`) 来构建混淆矩阵。

    2.  输出图表：该方法使用颜色映射生成混淆矩阵的热力图可视化。热力图上标注了每个类别的预测计数。图表包括一个标题，指示目标变量，x 轴和 y 轴分别标记为“预测”和“真实”，代表类别标签。

| 步骤 2 | 定义 `plot_learning_curve()` 以绘制任何机器学习模型的学习曲线： |

以下是 `plot_learning_curve()` 方法的解释：

1.  此方法用于绘制估计器（机器学习模型）的学习曲线，以评估其在训练集和交叉验证集上的性能。

2.  设置图表标题和标签：该方法根据提供的 `title` 参数设置图表的标题。它还将 x 轴标签设置为“训练样本”，y 轴标签设置为“分数”。可选地，可以指定 y 轴的限制 (`ylim`)。

3.  计算学习曲线数据：该方法使用 `learning_curve` 函数计算不同训练集大小 (`train_sizes`) 下的训练和交叉验证分数。它传递了提供的估计器、输入特征 (`X`) 和目标变量 (`y`)。还传递了其他参数，如交叉验证 (`cv`)、并行作业数 (`n_jobs`) 和返回拟合时间。



#### 4. 计算均值和标准差
该方法计算训练分数、交叉验证分数以及可选的拟合时间在不同训练集大小下的均值和标准差。

#### 5. 绘制学习曲线
该方法使用获得的数据绘制学习曲线。它创建一个网格，用透明颜色（训练分数为红色，交叉验证分数为绿色）填充均值分数减去/加上一个标准差之间的区域，并将均值训练分数和交叉验证分数绘制为带标记的线条。

#### 6. 添加图例
该方法向图表添加图例，并将其定位在由`loc="best"`确定的最佳位置。图例区分了训练分数和交叉验证分数。

最终的图表通过可视化训练和交叉验证分数如何随着训练样本数量的增加而变化，提供了对模型性能的洞察。

---

#### 步骤 3：定义用于绘制模型可扩展性的`plot_scalability_curve()`和用于绘制模型在小部件上性能的`plot_performance_curve()`方法

```python
def plot_scalability_curve(self, estimator, title, X, y, widget, ylim=None, cv=None, n_jobs=None, train_sizes=np.linspace(.1, 1.0, 5)):
    widget.canvas.axis1.set_title(title, fontweight="bold", fontsize=15)
    if ylim is not None:
        widget.canvas.axis1.set_ylim(*ylim)
    widget.canvas.axis1.set_xlabel("Training examples")
    widget.canvas.axis1.set_ylabel("Score")
    train_sizes, train_scores, test_scores, fit_times, _ = learning_curve(estimator, X, y, cv=cv, n_jobs=n_jobs, train_sizes=train_sizes, return_times=True)
    fit_times_mean = np.mean(fit_times, axis=1)
    fit_times_std = np.std(fit_times, axis=1)
    # Plot n_samples vs fit_times
    widget.canvas.axis1.grid()
    widget.canvas.axis1.plot(train_sizes, fit_times_mean, 'o-')
    widget.canvas.axis1.fill_between(train_sizes, fit_times_mean - fit_times_std, fit_times_mean + fit_times_std, alpha=0.1)
    widget.canvas.axis1.set_xlabel("Training examples")
    widget.canvas.axis1.set_ylabel("fit_times")

def plot_performance_curve(self, estimator, title, X, y, widget, ylim=None, cv=None, n_jobs=None, train_sizes=np.linspace(.1, 1.0, 5)):
    widget.canvas.axis1.set_title(title, fontweight="bold", fontsize=15)
    if ylim is not None:
        widget.canvas.axis1.set_ylim(*ylim)
    widget.canvas.axis1.set_xlabel("Training examples")
    widget.canvas.axis1.set_ylabel("Score")
    train_sizes, train_scores, test_scores, fit_times, _ = learning_curve(estimator, X, y, cv=cv, n_jobs=n_jobs, train_sizes=train_sizes, return_times=True)
    test_scores_mean = np.mean(test_scores, axis=1)
    test_scores_std = np.std(test_scores, axis=1)
    fit_times_mean = np.mean(fit_times, axis=1)
    # Plot n_samples vs fit_times
    widget.canvas.axis1.grid()
    widget.canvas.axis1.plot(fit_times_mean, test_scores_mean, 'o-')
    widget.canvas.axis1.fill_between(fit_times_mean, test_scores_mean - test_scores_std, test_scores_mean + test_scores_std, alpha=0.1)
    widget.canvas.axis1.set_xlabel("fit_times")
    widget.canvas.axis1.set_ylabel("Score")
```

让我们逐步了解每个方法：

##### 1. `plot_scalability_curve()` 方法：
*   该方法接受以下参数：`self`（指代类的当前实例）、`estimator`（一个机器学习估计器对象）、`title`（表示图表标题的字符串）、`X`（输入特征）、`y`（目标变量）、`widget`（表示图表的小部件对象）、`ylim`（可选的图表 y 轴限制）、`cv`（可选的交叉验证分割策略）、`n_jobs`（可选的并行作业数量）和`train_sizes`（指定用于训练的数据集比例的数组）。
*   该方法使用提供的标题在`widget.canvas`对象的`axis1`上设置图表标题，使用粗体字体和 15 号字体大小。
*   如果提供了`ylim`，则相应地设置`axis1`的 y 轴限制。
*   `axis1`的 x 轴标签设置为"Training examples"，y 轴标签设置为"Score"。
*   使用提供的参数调用`learning_curve`函数以获取学习曲线结果。`learning_curve()`函数返回`train_sizes`、`train_scores`、`test_scores`、`fit_times`和`_`。
*   使用`np.mean`和`np.std`函数分别沿行计算`fit_times`的均值和标准差，并存储在`fit_times_mean`和`fit_times_std`变量中。
*   在`widget.canvas`对象的`axis1`上启用网格。
*   使用`plot`函数将`train_sizes`和`fit_times_mean`作为折线图绘制在`axis1`上。
*   使用`fill_between()`函数在`fit_times_mean - fit_times_std`和`fit_times_mean + fit_times_std`之间填充透明颜色，以表示拟合时间的变异性。
*   最后，将 x 轴标签设置为"Training examples"，y 轴标签设置为"fit_times"。

##### 2. `plot_performance_curve()` 方法：
*   该方法与`plot_scalability_curve()`结构相同，但在图表和标签上有一些差异。
*   与`plot_scalability_curve()`类似，在`widget.canvas`对象的`axis1`上设置标题、y 轴限制（如果提供）、x 轴标签和 y 轴标签。
*   调用`learning_curve()`函数以获取学习曲线结果。
*   沿行计算`test_scores`的均值和标准差，并存储在`test_scores_mean`和`test_scores_std`变量中。
*   沿行计算`fit_times`的均值，并存储在`fit_times_mean`变量中。
*   在`widget.canvas`对象的`axis1`上启用网格。
*   将`fit_times_mean`和`test_scores_mean`作为折线图绘制在`axis1`上。
*   使用`fill_between`函数在`test_scores_mean - test_scores_std`和`test_scores_mean + test_scores_std`之间填充透明颜色，以表示测试分数的变异性。
*   最后，将 x 轴标签设置为"fit_times"，y 轴标签设置为"Score"。

总之，这两个方法都使用提供的估计器、输入特征和目标变量创建图表。`learning_curve()`函数用于获取学习曲线结果，图表显示了训练样本（或拟合时间）与估计器的分数（或性能）之间的关系。阴影区域表示结果的变异性。

---

#### 步骤 4：定义用于绘制两个选定特征决策边界的`plot_decision()`方法

```python
def plot_decision(self, df, cla, feat1, feat2, widget, title=""):
    X, y = self.extract_data(df)
    # Plots decision boundary of two features
    X_feature = np.array(X.iloc[:, 13:14])
    X_train_feature, X_test_feature, y_train_feature, y_test_feature = train_test_split(X_feature, y, test_size=0.3, random_state=42)
    cla.fit(X_train_feature, y_train_feature)
    plot_decision_regions(X_test_feature, y_test_feature.ravel(), clf=cla, legend=2, ax=widget.canvas.axis1)
    widget.canvas.axis1.set_title(title, fontweight="bold", fontsize=15)
    widget.canvas.axis1.set_xlabel(feat1)
    widget.canvas.axis1.set_ylabel(feat2)
    widget.canvas.figure.tight_layout()
    widget.canvas.draw()
```

它使用分类器绘制两个特征的决策边界。以下是该方法的逐步分解：

1.  该方法接受以下参数：`self`（指代类的当前实例）、`df`（包含数据的 pandas DataFrame）、`cla`（分类器对象）、`feat1`（第一个特征的名称）、`feat2`（第二个特征的名称）、`widget`（表示图表的小部件对象）以及一个可选的`title`参数用于图表标题。
2.  该方法使用`df`调用`extract_data()`函数，从 DataFrame 中分离特征（`X`）和目标变量（`y`）。
3.  该方法从特征 DataFrame `X`中选择两个指定特征（`feat1`和`feat2`）的数据，并将其存储在`X_feature`中。




4.  它使用 `train_test_split` 将数据划分为训练集和测试集，其中 70%的数据用于测试（`test_size=0.3`），随机状态为 42。

5.  分类器（`cla`）使用训练数据（`X_train_feature` 和 `y_train_feature`）进行拟合。

6.  调用 `plot_decision_regions()` 函数，使用训练好的分类器（`cla`）绘制测试数据（`X_test_feature` 和 `y_test_feature.ravel()`）的决策区域。生成的决策图显示在 `widget.canvas` 对象的 `axis1` 上。

7.  该方法使用提供的标题设置 `axis1` 上图表的标题，字体为粗体，字号为 15。

8.  `axis1` 的 x 轴标签被设置为第一个特征的名称（`feat1`），y 轴标签被设置为第二个特征的名称（`feat2`）。

9.  在 `widget.canvas.figure` 上调用 `tight_layout()` 函数，以确保图表布局得到适当调整。

10. 最后，在 `widget.canvas` 上调用 `draw` 函数，以更新并显示图表。

总而言之，`plot_decision()` 方法从 DataFrame 中提取指定的特征和目标变量，使用训练数据拟合分类器，并在指定的控件画布上使用训练好的分类器绘制这两个特征的决策边界。

| 步骤 5 | 定义 `run_model()` 方法以计算准确率和精确率。它还调用六个方法来绘制混淆矩阵、真实值与预测值对比图、学习曲线和决策边界： |

```python
def train_model(self, model, X, y):
    model.fit(X, y)
    return model

def predict_model(self, model, X, proba=False):
    if ~proba:
        y_pred = model.predict(X)
    else:
        y_pred_proba = model.predict_proba(X)
        y_pred = np.argmax(y_pred_proba, axis=1)
    return y_pred

def run_model(self, name, scaling, model, X_train, X_test, y_train, y_test, train=True, proba=True):
    if train == True:
        model = self.train_model(model, X_train, y_train)
    y_pred = self.predict_model(model, X_test, proba)
    accuracy = accuracy_score(y_test, y_pred)
    recall = recall_score(y_test, y_pred, average='weighted')
    precision = precision_score(y_test, y_pred, average='weighted')
    f1 = f1_score(y_test, y_pred, average='weighted')
    print('accuracy: ', accuracy)
    print('recall: ', recall)
    print('precision: ', precision)
    print('f1: ', f1)
    print(classification_report(y_test, y_pred))
    self.widgetPlot1.canvas.figure.clf()
    self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#fbe7dd')
    self.plot_cm(y_pred, y_test, self.widgetPlot1, name + " -- " + scaling)
    self.widgetPlot1.canvas.figure.tight_layout()
    self.widgetPlot1.canvas.draw()
    self.widgetPlot2.canvas.figure.clf()
    self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(111, facecolor='#fbe7dd')
    self.plot_real_pred_val(y_pred, y_test, self.widgetPlot2, name + " -- " + scaling)
    self.widgetPlot1.canvas.figure.tight_layout()
    self.widgetPlot1.canvas.draw()
    self.widgetPlot3.canvas.figure.clf()
    self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#fbe7dd')
    self.plot_decision(self.df_rfm, model, 'Open_Close', 'High_Low', self.widgetPlot3, title="The decision boundaries of " + name + " -- " + scaling)
    self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#fbe7dd')
    self.plot_learning_curve(model, 'Learning Curve' + " -- " + scaling, X_train, y_train, self.widgetPlot3)
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#fbe7dd')
    self.plot_scalability_curve(model, 'Scalability of ' + name + " -- " + scaling, X_train, y_train, self.widgetPlot3)
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#fbe7dd')
    self.plot_performance_curve(model, 'Performance of ' + name + " -- " + scaling, X_train, y_train, self.widgetPlot3)
    self.widgetPlot3.canvas.figure.tight_layout()
    self.widgetPlot3.canvas.draw()
```

让我们逐一了解每个方法并解释其功能：

1.  `train_model(self, model, X, y)`: 此方法使用提供的特征数据 `X` 和目标变量 `y` 训练给定的模型。它调用模型的 `fit` 方法，并传入 `X` 和 `y` 来训练模型。最后，返回训练好的模型。

2.  `predict_model(self, model, X, proba=False)`: 此方法使用训练好的模型对给定的特征数据 `X` 进行预测。如果 `proba` 设置为 `False`，它使用模型的 `predict` 方法获取预测标签（`y_pred`）。如果 `proba` 为 `True`，它使用模型的 `predict_proba` 方法获取每个类别的预测概率，然后使用 `np.argmax` 选择概率最高的类别。该方法返回预测标签（`y_pred`）。

3.  `run_model(self, name, scaling, model, X_train, X_test, y_train, y_test, train=True, proba=True)`: 此方法运行整个模型流程，包括训练、预测、评估和绘图。

    1.  如果 `train` 设置为 `True`，它使用 `train_model` 方法和训练数据（`X_train` 和 `y_train`）来训练模型。

    2.  它调用 `predict_model()` 方法，使用训练好的模型和测试数据（`X_test`）获取预测标签（`y_pred`）。

    3.  通过比较预测标签（`y_pred`）和真实标签（`y_test`），使用 `accuracy_score`、`recall_score`、`precision_score` 和 `f1_score` 等函数计算各种评估指标，如准确率、召回率、精确率和 F1 分数。

    4.  将评估指标和分类报告打印到控制台。

    5.  使用不同的方法（如 `plot_cm()`、`plot_real_pred_val()`、`plot_decision()`、`plot_learning_curve()`、`plot_scalability_curve()` 和 `plot_performance_curve()`）创建图表和可视化。这些方法基于预测标签（`y_pred`）、真实标签（`y_test`）和训练好的模型生成图表。

    6.  生成的图表显示在相应的 `widgetPlot` 对象上。

这些方法中的每一个都对模型流程的不同方面做出贡献，包括训练、预测、评估和可视化。

### 使用逻辑回归预测每日回报

| 步骤 1 | 定义 `build_train_lr()` 方法，使用三种特征缩放方法（`Robust Scaler`、`MinMax Scaler` 和 `Standard Scaler`）构建并训练逻辑回归（LR）分类器： |




### 使用逻辑回归预测每日收益

#### 步骤 1

定义 `build_train_lr()` 方法，使用三种特征缩放方法（Robust Scaler、MinMax Scaler 和 Standard Scaler）来构建和训练逻辑回归分类器：

```python
def build_train_lr(self):
    try:
        if os.path.isfile('logregRob.pkl'):
            # 加载模型
            self.logregRob = joblib.load('logregRob.pkl')
            self.logregNorm = joblib.load('logregNorm.pkl')
            self.logregStand = joblib.load('logregStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('Logistic Regression', 'Robust',
                               self.logregRob, self.X_train_rob,
                               self.X_test_rob, self.y_train_rob,
                               self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('Logistic Regression', 'MinMax',
                               self.logregNorm, self.X_train_norm,
                               self.X_test_norm, self.y_train_norm,
                               self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('Logistic Regression', 'Standard',
                               self.logregStand, self.X_train_stand,
                               self.X_test_stand, self.y_train_stand,
                               self.y_test_stand)
        else:
            raise FileNotFoundError("Model files not found.")
    except Exception as e:
        print("An error occurred:", e)

    # 构建并训练逻辑回归模型
    self.logregRob = LogisticRegression(solver='lbfgs',
                                        max_iter=2000, random_state=2021)
    self.logregNorm = LogisticRegression(solver='lbfgs',
                                         max_iter=2000, random_state=2021)
    self.logregStand = LogisticRegression(solver='lbfgs',
                                          max_iter=2000, random_state=2021)
    if self.rbRobust.isChecked():
        self.run_model('Logistic Regression', 'Robust',
                       self.logregRob, self.X_train_rob,
                       self.X_test_rob, self.y_train_rob,
                       self.y_test_rob)
    if self.rbMinMax.isChecked():
        self.run_model('Logistic Regression', 'MinMax',
                       self.logregNorm, self.X_train_norm,
                       self.X_test_norm, self.y_train_norm,
                       self.y_test_norm)
    if self.rbStandard.isChecked():
        self.run_model('Logistic Regression', 'Standard',
                       self.logregStand, self.X_train_stand,
                       self.X_test_stand, self.y_train_stand,
                       self.y_test_stand)
    try:
        # 保存模型
        joblib.dump(self.logregRob, 'logregRob.pkl')
        joblib.dump(self.logregNorm, 'logregNorm.pkl')
        joblib.dump(self.logregStand, 'logregStand.pkl')
    except Exception as e:
        print("An error occurred while saving the model:", e)
```

以下是 `build_train_lr()` 方法的逐步解释：

1.  方法 `build_train_lr()` 被定义，并带有 `self` 参数，表明它是一个类的成员方法。

2.  代码被包裹在一个 `try` 代码块中，以捕获执行过程中可能发生的任何异常。

3.  在 `try` 代码块内，代码使用 `os.path.isfile` 函数检查模型文件 `'logregRob.pkl'`、`'logregNorm.pkl'` 和 `'logregStand.pkl'` 是否存在。

4.  如果模型文件存在，代码将继续使用 `joblib.load` 加载模型，并将它们分配给相应的变量 `self.logregRob`、`self.logregNorm` 和 `self.logregStand`。

5.  根据选定的选项（`self.rbRobust.isChecked()`、`self.rbMinMax.isChecked()`、`self.rbStandard.isChecked()`），代码调用 `run_model` 方法并传入适当的参数，以执行模型评估和可视化。

6.  如果模型文件不存在，代码将引发一个 `FileNotFoundError` 异常，消息为 `"Model files not found."`。

7.  如果 `try` 代码块中发生异常，它将被 `except` 代码块捕获，并使用 `print("An error occurred:", e)` 打印错误消息。

8.  在 `except` 代码块内部，创建了 `LogisticRegression` 的新实例，并将它们分配给 `self.logregRob`、`self.logregNorm` 和 `self.logregStand`。

9.  与步骤 5 类似，代码调用 `run_model` 方法，对新创建的模型执行模型评估和可视化。

10. 在模型评估和可视化之后，代码尝试使用 `joblib.dump` 和相应的文件名（`'logregRob.pkl'`、`'logregNorm.pkl'`、`'logregStand.pkl'`）保存模型。

11. 如果在模型保存过程中发生异常，它将被另一个 `except` 代码块捕获，并使用 `print("An error occurred while saving the model:", e)` 打印错误消息。

这就是 `build_train_lr()` 方法的逐步解释。它检查模型文件是否存在，如果存在则加载它们，如果未找到文件则构建新模型。然后执行模型评估、可视化，并在必要时保存模型。

#### 步骤 2

定义 `choose_ML_model()` 方法，以读取 `cbClassifier` 控件中选定的项目：

```python
def choose_ML_model(self):
    strCB = self.cbClassifier.currentText()
    if strCB == 'Logistic Regression':
        self.build_train_lr()
```

#### 步骤 3

将 `cbClassifier` 控件的 `currentIndexChanged()` 事件与 `choose_ML_model()` 方法连接，并将其放入 `initial_state()` 方法中，如第 13 行所示：

```python
def initial_state(self, state):
    self.pbTrainML.setEnabled(state)
    self.cbData.setEnabled(state)
    self.cbForecasting.setEnabled(state)
    self.cbClassifier.setEnabled(state)
    self.rbRobust.setEnabled(state)
    self.rbMinMax.setEnabled(state)
    self.rbStandard.setEnabled(state)
    self.pbLoad.clicked.connect(self.import_dataset)
    self.cbData.currentIndexChanged.connect(self.choose_plot)
    self.cbForecasting.currentIndexChanged.connect(self.choose_forecasting)
    self.pbTrainML.clicked.connect(self.train_model_ML)
    self.cbClassifier.currentIndexChanged.connect(self.choose_ML_model)
```

#### 步骤 4

运行 `gui_amazon.py` 并点击 **LOAD DATA** 和 **TRAIN ML MODEL** 按钮。点击 **Robust Scaler** 单选按钮。然后，从 `cbClassifier` 控件中选择 **Logistic Regression** 项目。接着，你将看到如图 6.1 所示的结果。

![Image](img/image177.png)
**图 6.1** 使用鲁棒缩放器的 LR 模型结果

![Image](img/image178.png)
**图 6.2** 使用 MinMax 缩放器的 LR 模型结果

![Image](img/image179.png)
**图 6.3** 使用标准缩放器的 LR 模型结果

点击 **MinMax Scaler** 单选按钮。然后，从 `cbClassifier` 控件中选择 **Logistic Regression** 项目。接着，你将看到如图 6.2 所示的结果。

点击 **Standard Scaler** 单选按钮。然后，从 `cbClassifier` 控件中选择 **Logistic Regression** 项目。接着，你将看到如图 6.3 所示的结果。

### 使用支持向量机预测每日收益

#### 步骤 1

定义 `build_train_svm()` 方法，使用三种特征缩放方法（Robust Scaler、MinMax Scaler 和 Standard Scaler）来构建和支持向量机（SVM）分类器：

```python
def build_train_svm(self):
    try:
        if path.isfile('SVMRob.pkl'):
            # 加载模型
            self.SVMRob = joblib.load('SVMRob.pkl')
            self.SVMNorm = joblib.load('SVMNorm.pkl')
            self.SVMStand = joblib.load('SVMStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('SVM', 'Robust', self.SVMRob,
                               self.X_train_rob, self.X_test_rob, self.y_train_rob,
                               self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('SVM', 'MinMax', self.SVMNorm,
                               self.X_train_norm, self.X_test_norm,
                               self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('SVM', 'Standard', self.SVMStand,
                               self.X_train_stand, self.X_test_stand,
                               self.y_train_stand, self.y_test_stand)
        else:
            # 构建并训练 SVM 模型
            self.SVMRob = SVC(random_state=2021, probability=True)
            self.SVMNorm = SVC(random_state=2021, probability=True)
            self.SVMStand = SVC(random_state=2021, probability=True)
            if self.rbRobust.isChecked():
                self.run_model('SVM', 'Robust', self.SVMRob,
                               self.X_train_rob, self.X_test_rob, self.y_train_rob,
                               self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('SVM', 'MinMax', self.SVMNorm,
                               self.X_train_norm, self.X_test_norm,
                               self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('SVM', 'Standard', self.SVMStand,
                               self.X_train_stand, self.X_test_stand,
                               self.y_train_stand, self.y_test_stand)
            # 保存模型
            joblib.dump(self.SVMRob, 'SVMRob.pkl')
            joblib.dump(self.SVMNorm, 'SVMNorm.pkl')
            joblib.dump(self.SVMStand, 'SVMStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```



以下是代码的逐步解释：

1.  `build_train_svm()` 方法在一个类中定义。该方法负责构建和训练 SVM 模型。

2.  代码被包裹在一个 `try` 块中，表示该块内发生的任何异常都将被捕获和处理。

3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'SVMRob.pkl'`、`'SVMNorm.pkl'` 和 `'SVMStand.pkl'` 是否存在。这是在检查模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载 SVM 模型。加载的模型被分配给相应的变量：`self.SVMRob`、`self.SVMNorm` 和 `self.SVMStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model` 方法，并传递相应的 SVM 模型和数据变量作为参数。

6.  如果模型文件不存在，代码使用 `SVC` 创建新的 SVM 模型，并将它们分配给 `self.SVMRob`、`self.SVMNorm` 和 `self.SVMStand`。

7.  与上一步类似，代码检查单选按钮的状态，并为每个被选中的单选按钮调用 `run_model` 方法，并传递相应的参数。

8.  在构建和训练 SVM 模型之后，代码使用 `joblib.dump` 将模型保存到文件。模型被保存为 `'SVMRob.pkl'`、`'SVMNorm.pkl'` 和 `'SVMStand.pkl'`。

9.  如果 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并赋值给变量 `e`。然后，代码打印一条错误消息，指示发生了错误，并附带异常的详细信息。

总体而言，这段代码尝试从文件加载预先存在的 SVM 模型，如果它们不存在，则构建新的 SVM 模型并将其保存到文件。它还为每个选中的单选按钮运行 `run_model()` 方法，传递相应的 SVM 模型和数据变量。此过程中发生的任何异常都会被捕获并作为错误消息打印。

| 步骤 2 | 将此代码添加到 `choose_ML_model()` 方法的末尾： |

```python
if strCB == 'Support Vector Machine':
    self.build_train_svm()
```

| 步骤 3 | 运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。点击 `Robust Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Support Vector Machine` 项。然后，你将看到如图 6.4 所示的结果。![Image](img/image180.png)**图 6.4** 使用带有鲁棒缩放器的 SVM 模型的结果点击 `MinMax Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Support Vector Machine` 项。然后，你将看到如图 6.5 所示的结果。点击 `Standard Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Support Vector Machine` 项。然后，你将看到如图 6.6 所示的结果。![Image](img/image181.png)**图 6.5** 使用带有最小最大缩放器的 SVM 模型的结果![Image](img/image182.png)**图 6.6** 使用带有标准缩放器的 SVM 模型的结果 |

### 使用决策树预测每日回报

| 步骤 1 | 定义 `build_train_dt()` 方法，以使用三种特征缩放（鲁棒缩放器、最小最大缩放器和标准缩放器）构建和训练决策树（DT）分类器： |

```python
def build_train_dt(self):
    try:
        if path.isfile('DTRob.pkl'):
            # 加载模型
            self.DTRob = joblib.load('DTRob.pkl')
            self.DTNorm = joblib.load('DTNorm.pkl')
            self.DTStand = joblib.load('DTStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('DT', 'Robust', self.DTRob,
                               self.X_train_rob, self.X_test_rob, self.y_train_rob,
                               self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('DT', 'MinMax', self.DTNorm,
                               self.X_train_norm, self.X_test_norm, self.y_train_norm,
                               self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('DT', 'Standard', self.DTStand,
                               self.X_train_stand, self.X_test_stand,
                               self.y_train_stand, self.y_test_stand)
        else:
            # 构建和训练决策树
            dt_cla = DecisionTreeClassifier()
            parameters = {'max_depth': np.arange(1, 20, 1), 'random_state': [2021]}
            self.DTRob = GridSearchCV(dt_cla, parameters)
            self.DTNorm = GridSearchCV(dt_cla, parameters)
            self.DTStand = GridSearchCV(dt_cla, parameters)
            if self.rbRobust.isChecked():
                self.run_model('DT', 'Robust', self.DTRob,
                               self.X_train_rob, self.X_test_rob, self.y_train_rob,
                               self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('DT', 'MinMax', self.DTNorm,
                               self.X_train_norm, self.X_test_norm, self.y_train_norm,
                               self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('DT', 'Standard', self.DTStand,
                               self.X_train_stand, self.X_test_stand,
                               self.y_train_stand, self.y_test_stand)
            # 保存模型
            joblib.dump(self.DTRob, 'DTRob.pkl')
            joblib.dump(self.DTNorm, 'DTNorm.pkl')
            joblib.dump(self.DTStand, 'DTStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```

以下是代码的逐步解释：

1.  `build_train_dt()` 方法在一个类中定义。该方法负责构建和训练决策树模型。

2.  代码被包裹在一个 `try` 块中，表示该块内发生的任何异常都将被捕获和处理。

3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'DTRob.pkl'`、`'DTNorm.pkl'` 和 `'DTStand.pkl'` 是否存在。这是在检查决策树模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载决策树模型。加载的模型被分配给相应的变量：`self.DTRob`、`self.DTNorm` 和 `self.DTStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model()` 方法，并传递相应的决策树模型和数据变量作为参数。

6.  如果模型文件不存在，代码使用 `DecisionTreeClassifier` 创建新的决策树模型。它还定义了一个字典 `parameters`，其中包含用于网格搜索的 `max_depth` 和 `random_state` 的超参数值。

7.  使用 `GridSearchCV` 执行网格搜索，为每个决策树模型找到最佳超参数。`DecisionTreeClassifier` 对象 `dt_cla` 和 `parameters` 字典被传递给 `GridSearchCV`。生成的 `GridSearchCV` 对象被分配给 `self.DTRob`、`self.DTNorm` 和 `self.DTStand`。

8.  与上一步类似，代码检查单选按钮的状态，并为每个被选中的单选按钮调用 `run_model()` 方法，并传递相应的参数。

9.  在构建和训练决策树模型之后，代码使用 `joblib.dump` 将模型保存到文件。模型被保存为 `'DTRob.pkl'`、`'DTNorm.pkl'` 和 `'DTStand.pkl'`。

10.  如果 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并赋值给变量 `e`。然后，代码打印一条错误消息，指示发生了错误，并附带异常的详细信息。

总体而言，这段代码遵循与之前类似的结构，但它专门用于构建和训练决策树模型。它尝试从文件加载预先存在的决策树模型，如果它们不存在，则使用网格搜索构建新的决策树模型以找到最佳超参数。它还为每个选中的单选按钮运行 `run_model` 方法，传递相应的决策树模型和数据变量。此过程中发生的任何异常都会被捕获并作为错误消息打印。

| 步骤 2 | 将此代码添加到 `choose_ML_model()` 方法的末尾： |

```python
if strCB == 'Decision Tree':
    self.build_train_dt()
```




#### 步骤 3

运行`gui_amazon.py`并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。点击`Robust Scaler`单选按钮。然后，从`cbClassifier`部件中选择`Decission Tree`项。然后，你将看到如图 6.7 所示的结果。

![Image](img/image183.png)
**图 6.7** 使用鲁棒缩放器的 DT 模型结果

点击`MinMax Scaler`单选按钮。然后，从`cbClassifier`部件中选择`Decission Tree`项。然后，你将看到如图 6.8 所示的结果。

![Image](img/image184.png)
**图 6.8** 使用最小最大缩放器的 DT 模型结果

点击`Standard Scaler`单选按钮。然后，从`cbClassifier`部件中选择`Decission Tree`项。然后，你将看到如图 6.9 所示的结果。

![Image](img/image185.png)
**图 6.9** 使用标准缩放器的 DT 模型结果

### 使用 K-近邻算法预测日收益率

#### 步骤 1

定义`build_train_knn()`方法，使用三种特征缩放（鲁棒缩放器、最小最大缩放器和标准缩放器）来构建和训练 K-近邻（KNN）分类器：

```python
def build_train_knn(self):
    try:
        if path.isfile('KNNRob.pkl'):
            # Loads model
            self.KNNRob = joblib.load('KNNRob.pkl')
            self.KNNNorm = joblib.load('KNNNorm.pkl')
            self.KNNStand = joblib.load('KNNStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('KNN', 'Robust', self.KNNRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('KNN', 'MinMax', self.KNNNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('KNN', 'Standard', self.KNNStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # Builds and trains K-Nearest Neighbor
            self.KNNRob = KNeighborsClassifier(n_neighbors = 10)
            self.KNNNorm = KNeighborsClassifier(n_neighbors = 10)
            self.KNNStand = KNeighborsClassifier(n_neighbors = 10)
            if self.rbRobust.isChecked():
                self.run_model('KNN', 'Robust', self.KNNRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('KNN', 'MinMax', self.KNNNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('KNN', 'Standard', self.KNNStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # Saves model
            joblib.dump(self.KNNRob, 'KNNRob.pkl')
            joblib.dump(self.KNNNorm, 'KNNNorm.pkl')
            joblib.dump(self.KNNStand, 'KNNStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```

以下是代码的逐步解释：

1.  `build_train_knn()`方法在一个类中定义。此方法负责构建和训练 KNN 模型。
2.  代码被包装在一个`try`块中，表示该块内发生的任何异常都将被捕获和处理。
3.  在`try`块内，代码使用`path.isfile`函数检查文件`'KNNRob.pkl'`、`'KNNNorm.pkl'`和`'KNNStand.pkl'`是否存在。这检查 KNN 模型文件是否之前已保存。
4.  如果模型文件存在，代码使用`joblib.load`从文件中加载 KNN 模型。加载的模型被分配给相应的变量：`self.KNNRob`、`self.KNNNorm`和`self.KNNStand`。
5.  然后代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax`和`self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用`run_model`方法，并传递相应的 KNN 模型和数据变量作为参数。
6.  如果模型文件不存在，代码使用`KNeighborsClassifier`创建新的 KNN 模型，其中`n_neighbors`设置为 10。它创建三个`KNeighborsClassifier`实例，并将它们分配给`self.KNNRob`、`self.KNNNorm`和`self.KNNStand`。
7.  与上一步类似，代码检查单选按钮的状态，并为每个选中的单选按钮调用`run_model()`方法，并传递适当的 KNN 模型和数据变量。
8.  构建和训练 KNN 模型后，代码使用`joblib.dump`将模型保存到文件。模型保存为`'KNNRob.pkl'`、`'KNNNorm.pkl'`和`'KNNStand.pkl'`。
9.  如果`try`块内发生任何异常，代码将跳转到`except`块。异常被捕获并分配给变量`e`。然后代码打印一条错误消息，指示发生了错误以及异常的详细信息。

总之，此代码遵循与前面示例类似的结构。它检查 KNN 模型文件是否存在，如果存在则加载它们。如果文件不存在，它将创建具有指定邻居数量的新 KNN 模型。然后，它为每个选中的单选按钮运行`run_model`方法，传递适当的 KNN 模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误消息打印。

#### 步骤 2

将此代码添加到`choose_ML_model()`方法的末尾：

```python
if strCB == 'K-Nearest Neighbor':
    self.build_train_knn()
```

#### 步骤 3

运行`gui_amazon.py`并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。点击`Robust Scaler`单选按钮。然后，从`cbClassifier`部件中选择`K-Nearest Neighbor`项。然后，你将看到如图 6.10 所示的结果。

![Image](img/image186.png)
**图 6.10** 使用鲁棒缩放器的 KNN 模型结果

![Image](img/image187.png)
**图 6.11** 使用最小最大缩放器的 KNN 模型结果

![Image](img/image188.png)
**图 6.12** 使用标准缩放器的 KNN 模型结果

点击`MinMax Scaler`单选按钮。然后，从`cbClassifier`部件中选择`K-Nearest Neighbor`项。然后，你将看到如图 6.11 所示的结果。

点击`Standard Scaler`单选按钮。然后，从`cbClassifier`部件中选择`K-Nearest Neighbor`项。然后，你将看到如图 6.12 所示的结果。

### 使用随机森林预测日收益率

#### 步骤 1

定义`build_train_rf()`方法，使用三种特征缩放（鲁棒缩放器、最小最大缩放器和标准缩放器）来构建和训练随机森林（RF）分类器：

```python
def build_train_rf(self):
    try:
        if path.isfile('RFRob.pkl'):
            # Loads model
            self.RFRob = joblib.load('RFRob.pkl')
            self.RFNorm = joblib.load('RFNorm.pkl')
            self.RFStand = joblib.load('RFStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('RF', 'Robust', self.RFRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('RF', 'MinMax', self.RFNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('RF', 'Standard', self.RFStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # Builds and trains Random Forest
            self.RFRob = RandomForestClassifier(n_estimators=200, max_depth=20, random_state=2021)
            self.RFNorm = RandomForestClassifier(n_estimators=200, max_depth=20, random_state=2021)
            self.RFStand = RandomForestClassifier(n_estimators=200, max_depth=20, random_state=2021)
            if self.rbRobust.isChecked():
                self.run_model('RF', 'Robust', self.RFRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('RF', 'MinMax', self.RFNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('RF', 'Standard', self.RFStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # Saves model
            joblib.dump(self.RFRob, 'RFRob.pkl')
            joblib.dump(self.RFNorm, 'RFNorm.pkl')
            joblib.dump(self.RFStand, 'RFStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```




以下是该代码的逐步解释：

1.  `build_train_rf()` 方法在一个类中定义。该方法负责构建和训练随机森林模型。

2.  代码被包裹在一个 `try` 块中，表示该块内发生的任何异常都将被捕获和处理。

3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'RFRob.pkl'`、`'RFNorm.pkl'` 和 `'RFStand.pkl'` 是否存在。这是在检查随机森林模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载随机森林模型。加载的模型被分配给相应的变量：`self.RFRob`、`self.RFNorm` 和 `self.RFStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model` 方法，并传递相应的随机森林模型和数据变量作为参数。

6.  如果模型文件不存在，代码使用 `RandomForestClassifier` 创建新的随机森林模型，并指定参数：`n_estimators=200`、`max_depth=20` 和 `random_state=2021`。它创建三个 `RandomForestClassifier` 实例，并将它们分配给 `self.RFRob`、`self.RFNorm` 和 `self.RFStand`。

7.  与上一步类似，代码检查单选按钮的状态，并为每个选中的单选按钮调用 `run_model()` 方法，并传递相应的参数。

8.  在构建和训练随机森林模型之后，代码使用 `joblib.dump` 将模型保存到文件。模型被保存为 `'RFRob.pkl'`、`'RFNorm.pkl'` 和 `'RFStand.pkl'`。

9.  如果在 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并分配给变量 `e`。然后，代码打印一条错误消息，指示发生了错误，并附带异常的详细信息。

总而言之，这段代码遵循与前面示例类似的结构。它检查随机森林模型文件是否存在，如果存在则加载它们。如果文件不存在，它将使用指定的参数创建新的随机森林模型。然后，它为每个选中的单选按钮运行 `run_model` 方法，传递相应的随机森林模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误消息打印出来。

| 步骤 2 | 将此代码添加到 `choose_ML_model()` 方法的末尾： |
| :--- | :--- |
| | `if strCB == 'Random Forest':self.build_train_rf()` |

| 步骤 3 | 运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。点击 `Robust Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Random Forest` 项。然后，你将看到如图 6.13 所示的结果。点击 `MinMax Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Random Forest` 项。然后，你将看到如图 6.14 所示的结果。点击 `Standard Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Random Forest` 项。然后，你将看到如图 6.15 所示的结果。 |
| | ![Image](img/image189.png) **图 6.13** 使用稳健缩放器的 RF 模型结果 |
| | ![Image](img/image190.png) **图 6.14** 使用 MinMax 缩放器的 RF 模型结果 |
| | ![Image](img/image191.png) **图 6.15** 使用标准缩放器的 RF 模型结果 |

### 使用梯度提升预测每日回报

| 步骤 1 | 定义 `build_train_gb()` 方法，以使用三种特征缩放（稳健缩放器、MinMax 缩放器和标准缩放器）构建和训练梯度提升（GB）分类器： |
| :--- | :--- |
| | ```python |
| | def build_train_gb(self): |
| |     try: |
| |         if path.isfile('GBRob.pkl'): |
| |             # 加载模型 |
| |             self.GBRob = joblib.load('GBRob.pkl') |
| |             self.GBNorm = joblib.load('GBNorm.pkl') |
| |             self.GBStand = joblib.load('GBStand.pkl') |
| |             if self.rbRobust.isChecked(): |
| |                 self.run_model('Gradient Boosting', 'Robust', self.GBRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob) |
| |             if self.rbMinMax.isChecked(): |
| |                 self.run_model('Gradient Boosting', 'MinMax', self.GBNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm) |
| |             if self.rbStandard.isChecked(): |
| |                 self.run_model('Gradient Boosting', 'Standard', self.GBStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand) |
| |         else: |
| |             # 构建并训练梯度提升 |
| |             self.GBRob = GradientBoostingClassifier(n_estimators=50, max_depth=10, subsample=0.8, max_features=0.2, random_state=2021) |
| |             self.GBNorm = GradientBoostingClassifier(n_estimators=50, max_depth=20, subsample=0.8, max_features=0.2, random_state=2021) |
| |             self.GBStand = GradientBoostingClassifier(n_estimators=50, max_depth=20, subsample=0.8, max_features=0.2, random_state=2021) |
| |             if self.rbRobust.isChecked(): |
| |                 self.run_model('Gradient Boosting', 'Robust', self.GBRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob) |
| |             if self.rbMinMax.isChecked(): |
| |                 self.run_model('Gradient Boosting', 'MinMax', self.GBNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm) |
| |             if self.rbStandard.isChecked(): |
| |                 self.run_model('Gradient Boosting', 'Standard', self.GBStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand) |
| |             # 保存模型 |
| |             joblib.dump(self.GBRob, 'GBRob.pkl') |
| |             joblib.dump(self.GBNorm, 'GBNorm.pkl') |
| |             joblib.dump(self.GBStand, 'GBStand.pkl') |
| |     except Exception as e: |
| |         print("An error occurred: ", str(e)) |
| | ``` |

以下是该代码的逐步解释：

1.  `build_train_gb()` 方法在一个类中定义。该方法负责构建和训练梯度提升模型。

2.  代码被包裹在一个 `try` 块中，表示该块内发生的任何异常都将被捕获和处理。

3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'GBRob.pkl'`、`'GBNorm.pkl'` 和 `'GBStand.pkl'` 是否存在。这是在检查梯度提升模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载梯度提升模型。加载的模型被分配给相应的变量：`self.GBRob`、`self.GBNorm` 和 `self.GBStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model` 方法，并传递相应的梯度提升模型和数据变量作为参数。

6.  如果模型文件不存在，代码使用 `GradientBoostingClassifier` 创建新的梯度提升模型，并指定参数：`n_estimators`、`max_depth`、`subsample`、`max_features` 和 `random_state`。它创建三个 `GradientBoostingClassifier` 实例，并将它们分配给 `self.GBRob`、`self.GBNorm` 和 `self.GBStand`。

7.  与上一步类似，代码检查单选按钮的状态，并为每个选中的单选按钮调用 `run_model()` 方法，并传递相应的参数。

8.  在构建和训练梯度提升模型之后，代码使用 `joblib.dump` 将模型保存到文件。模型被保存为 `'GBRob.pkl'`、`'GBNorm.pkl'` 和 `'GBStand.pkl'`。

9.  如果在 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并分配给变量 `e`。然后，代码打印一条错误消息，指示发生了错误，并附带异常的详细信息。



总而言之，这段代码遵循与前面示例类似的结构。它检查梯度提升模型文件是否存在，如果存在则加载它们。如果文件不存在，则使用指定参数创建新的梯度提升模型。然后，它为每个选中的单选按钮运行 `run_model` 方法，传递相应的梯度提升模型和数据变量。此过程中发生的任何异常都会被捕获并打印为错误消息。

![Image](img/image192.png)
**图 6.16** 使用带有鲁棒缩放器的 GB 模型的结果

| 步骤 2 | 将此代码添加到 `choose_ML_model()` 方法的末尾： |
| --- | --- |
| 12 | `if strCB == 'Gradient Boosting':self.build_train_gb()` |

| 步骤 3 | 运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。点击 `Robust Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Gradient Boosting` 项目。然后，你将看到如图 6.16 所示的结果。点击 `MinMax Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Gradient Boosting` 项目。然后，你将看到如图 6.17 所示的结果。点击 `Standard Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Gradient Boosting` 项目。然后，你将看到如图 6.18 所示的结果。 |
| --- | --- |
| ![Image](img/image193.png) | **图 6.17** 使用带有最小最大缩放器的 GB 模型的结果 |
| ![Image](img/image194.png) | **图 6.18** 使用带有标准缩放器的 GB 模型的结果 |

### 使用朴素贝叶斯预测每日回报

| 步骤 1 | 定义 `build_train_nb()` 方法，使用三种特征缩放（鲁棒缩放器、最小最大缩放器和标准缩放器）来构建和训练朴素贝叶斯分类器： |
| --- | --- |
| 1234567891011121314151617181920212223242526272829303132333435363738394041424344 | ```python\ndef build_train_nb(self):\n    try:\n        if path.isfile('NBRob.pkl'):\n            # 加载模型\n            self.NBRob = joblib.load('NBRob.pkl')\n            self.NBNorm = joblib.load('NBNorm.pkl')\n            self.NBStand = joblib.load('NBStand.pkl')\n            if self.rbRobust.isChecked():\n                self.run_model('Naive Bayes', 'Robust', self.NBRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)\n            if self.rbMinMax.isChecked():\n                self.run_model('Naive Bayes', 'MinMax', self.NBNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)\n            if self.rbStandard.isChecked():\n                self.run_model('Naive Bayes', 'Standard', self.NBStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)\n        else:\n            # 构建并训练朴素贝叶斯\n            self.NBRob = GaussianNB()\n            self.NBNorm = GaussianNB()\n            self.NBStand = GaussianNB()\n            if self.rbRobust.isChecked():\n                self.run_model('Naive Bayes', 'Robust', self.NBRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)\n            if self.rbMinMax.isChecked():\n                self.run_model('Naive Bayes', 'MinMax', self.NBNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)\n            if self.rbStandard.isChecked():\n                self.run_model('Naive Bayes', 'Standard', self.NBStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)\n            # 保存模型\n            joblib.dump(self.NBRob, 'NBRob.pkl')\n            joblib.dump(self.NBNorm, 'NBNorm.pkl')\n            joblib.dump(self.NBStand, 'NBStand.pkl')\n    except Exception as e:\n        print("An error occurred: ", str(e))\n``` |

以下是该代码的逐步解释：

1.  `build_train_nb()` 方法在一个类中定义。此方法负责构建和训练朴素贝叶斯模型。

2.  代码被包裹在一个 `try` 块中，表示该块内发生的任何异常都将被捕获和处理。

3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'NBRob.pkl'`、`'NBNorm.pkl'` 和 `'NBStand.pkl'` 是否存在。这用于检查朴素贝叶斯模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载朴素贝叶斯模型。加载的模型被分配给相应的变量：`self.NBRob`、`self.NBNorm` 和 `self.NBStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model()` 方法并传递相应的参数，包括对应的朴素贝叶斯模型和数据变量。

6.  如果模型文件不存在，代码使用 `GaussianNB` 创建新的朴素贝叶斯模型。它创建三个 `GaussianNB` 实例，并将它们分配给 `self.NBRob`、`self.NBNorm` 和 `self.NBStand`。

7.  与上一步类似，代码检查单选按钮的状态，并为每个选中的单选按钮调用 `run_model()` 方法并传递相应的参数。

8.  构建和训练朴素贝叶斯模型后，代码使用 `joblib.dump` 将模型保存到文件。模型被保存为 `'NBRob.pkl'`、`'NBNorm.pkl'` 和 `'NBStand.pkl'`。

9.  如果 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并分配给变量 `e`。然后，代码打印一条错误消息，指出发生了错误，并附上异常的详细信息。

总而言之，这段代码遵循与前面示例类似的结构。它检查朴素贝叶斯模型文件是否存在，如果存在则加载它们。如果文件不存在，则使用 `GaussianNB` 创建新的朴素贝叶斯模型。然后，它为每个选中的单选按钮运行 `run_model()` 方法，传递相应的朴素贝叶斯模型和数据变量。此过程中发生的任何异常都会被捕获并打印为错误消息。

![Image](img/image195.png)
**图 6.19** 使用带有鲁棒缩放器的 NB 模型的结果

| 步骤 2 | 将此代码添加到 `choose_ML_model()` 方法的末尾： |
| --- | --- |
| 12 | `if strCB == 'Naive Bayes':self.build_train_nb()` |

| 步骤 3 | 运行 `gui_amazon.py` 并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。点击 `Robust Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Naïve Bayes` 项目。然后，你将看到如图 6.19 所示的结果。点击 `MinMax Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Naïve Bayes` 项目。然后，你将看到如图 6.20 所示的结果。点击 `Standard Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Naïve Bayes` 项目。然后，你将看到如图 6.21 所示的结果。 |
| --- | --- |
| ![Image](img/image196.png) | **图 6.20** 使用带有最小最大缩放器的 NB 模型的结果 |
| ![Image](img/image197.png) | **图 6.21** 使用带有标准缩放器的 NB 模型的结果 |

### 使用 AdaBoost 预测每日回报

| 步骤 1 | 定义 `build_train_ada()` 方法，使用三种特征缩放（鲁棒缩放器、最小最大缩放器和标准缩放器）来构建和训练 AdaBoost 分类器： |
| --- | --- |



### 使用 Adaboost 模型进行预测

#### 步骤 1：定义 `build_train_ada()` 方法

定义 `build_train_ada()` 方法，用于构建和训练 Adaboost 模型，使用三种特征缩放方法：Robust Scaler、MinMax Scaler 和 Standard Scaler。

```python
def build_train_ada(self):
    try:
        if path.isfile('ADARob.pkl'):
            # Loads model
            self.ADARob = joblib.load('ADARob.pkl')
            self.ADANorm = joblib.load('ADANorm.pkl')
            self.ADAStand = joblib.load('ADAStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('Adaboost', 'Robust', self.ADARob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('Adaboost', 'MinMax', self.ADANorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('Adaboost', 'Standard', self.ADAStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # Builds and trains Adaboost
            self.ADARob = AdaBoostClassifier(n_estimators = 50, learning_rate=0.01)
            self.ADANorm = AdaBoostClassifier(n_estimators = 50, learning_rate=0.01)
            self.ADAStand = AdaBoostClassifier(n_estimators = 50, learning_rate=0.01)
            if self.rbRobust.isChecked():
                self.run_model('Adaboost', 'Robust', self.ADARob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('Adaboost', 'MinMax', self.ADANorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('Adaboost', 'Standard', self.ADAStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # Saves model
            joblib.dump(self.ADARob, 'ADARob.pkl')
            joblib.dump(self.ADANorm, 'ADANorm.pkl')
            joblib.dump(self.ADAStand, 'ADAStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```

以下是代码的逐步解释：

1.  `build_train_ada()` 方法在一个类中定义。该方法负责构建和训练 Adaboost 模型。
2.  与之前的方法类似，代码被包装在一个 `try` 块中，以捕获可能发生的任何异常。
3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'ADARob.pkl'`、`'ADANorm.pkl'` 和 `'ADAStand.pkl'` 是否存在。这用于检查 Adaboost 模型文件是否已保存。
4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载 Adaboost 模型。加载的模型被分配给相应的变量：`self.ADARob`、`self.ADANorm` 和 `self.ADAStand`。
5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model()` 方法，并传递相应的 Adaboost 模型和数据变量。
6.  如果模型文件不存在，代码使用 `AdaBoostClassifier` 创建新的 Adaboost 模型。它创建三个 `AdaBoostClassifier` 实例，并将它们分配给 `self.ADARob`、`self.ADANorm` 和 `self.ADAStand`。
7.  与上一步类似，代码检查单选按钮的状态，并为每个选中的单选按钮调用 `run_model()` 方法，传递相应的 Adaboost 模型和数据变量。
8.  在构建和训练 Adaboost 模型之后，代码使用 `joblib.dump` 将模型保存到文件中。模型被保存为 `'ADARob.pkl'`、`'ADANorm.pkl'` 和 `'ADAStand.pkl'`。
9.  如果 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并分配给变量 `e`。然后，代码打印一条错误消息，指示发生了错误以及异常的详细信息。

总之，这段代码遵循与之前示例相同的结构。它检查 Adaboost 模型文件是否存在，如果存在则加载它们。如果文件不存在，它使用 `AdaBoostClassifier` 创建新的 Adaboost 模型。然后，它为每个选中的单选按钮运行 `run_model()` 方法，传递相应的 Adaboost 模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误消息打印。

![Image](img/image198.png)
**图 6.22** 使用 Robust Scaler 的 Adaboost 模型结果

#### 步骤 2：将代码添加到 `choose_ML_model()` 方法末尾

```python
if strCB == 'Adaboost':
    self.build_train_ada()
```

#### 步骤 3：运行并查看结果

运行 `gui_amazon.py`，点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。点击 `Robust Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Adaboost` 项。然后，你将看到如图 6.22 所示的结果。

![Image](img/image199.png)
**图 6.23** 使用 MinMax Scaler 的 Adaboost 模型结果

![Image](img/image200.png)
**图 6.24** 使用 Standard Scaler 的 Adaboost 模型结果

点击 `MinMax Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Adaboost` 项。然后，你将看到如图 6.23 所示的结果。

点击 `Standard Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `Adaboost` 项。然后，你将看到如图 6.24 所示的结果。

### 使用极端梯度提升预测每日回报

#### 步骤 1：定义 `build_train_xgb()` 方法

定义 `build_train_xgb()` 方法，用于构建和训练 XGB 分类器，使用三种特征缩放方法：Robust Scaler、MinMax Scaler 和 Standard Scaler。

```python
def build_train_xgb(self):
    try:
        if path.isfile('XGBRob.pkl'):
            # Loads model
            self.XGBRob = joblib.load('XGBRob.pkl')
            self.XGBNorm = joblib.load('XGBNorm.pkl')
            self.XGBStand = joblib.load('XGBStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('XGB', 'Robust', self.XGBRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('XGB', 'MinMax', self.XGBNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('XGB', 'Standard', self.XGBStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # Builds and trains XGB classifier
            self.XGBRob = XGBClassifier(n_estimators = 50, max_depth=10, random_state=2021, use_label_encoder=False, eval_metric='mlogloss')
            self.XGBNorm = XGBClassifier(n_estimators = 50, max_depth=10, random_state=2021, use_label_encoder=False, eval_metric='mlogloss')
            self.XGBStand = XGBClassifier(n_estimators = 50, max_depth=10, random_state=2021, use_label_encoder=False, eval_metric='mlogloss')
            if self.rbRobust.isChecked():
                self.run_model('XGB', 'Robust', self.XGBRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('XGB', 'MinMax', self.XGBNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('XGB', 'Standard', self.XGBStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # Saves model
            joblib.dump(self.XGBRob, 'XGBRob.pkl')
            joblib.dump(self.XGBNorm, 'XGBNorm.pkl')
            joblib.dump(self.XGBStand, 'XGBStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```

以下是代码的逐步解释：

1.  `build_train_xgb()` 方法在一个类中定义。该方法负责构建和训练 **XGBoost** 模型。
2.  代码被包装在一个 `try` 块中，以捕获在此过程中可能发生的任何异常。
3.  在 `try` 块内，代码使用 `path.isfile` 函数检查文件 `'XGBRob.pkl'`、`'XGBNorm.pkl'` 和 `'XGBStand.pkl'` 是否存在。这用于检查 XGBoost 模型文件是否已保存。
4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载 XGBoost 模型。加载的模型被分配给相应的变量：`self.XGBRob`、`self.XGBNorm` 和 `self.XGBStand`。
5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model()` 方法，并传递相应的 XGBoost 模型和数据变量。



6.  如果模型文件不存在，代码会使用`XGBClassifier`创建新的 XGBoost 模型。它创建三个`XGBClassifier`实例，并将它们分别赋值给`self.XGBRob`、`self.XGBNorm`和`self.XGBStand`。

7.  与上一步类似，代码会检查单选按钮的状态，并为每个被选中的单选按钮调用`run_model()`方法，并传入相应的参数。

8.  在构建和训练 XGBoost 模型之后，代码使用`joblib.dump`将模型保存到文件中。模型分别保存为`'XGBRob.pkl'`、`'XGBNorm.pkl'`和`'XGBStand.pkl'`。

9.  如果在`try`块内发生任何异常，代码会跳转到`except`块。异常被捕获并赋值给变量`e`。然后，代码会打印一条错误消息，指出发生了错误，并附上异常的详细信息。

总而言之，这段代码遵循与前面示例类似的结构。它检查 XGBoost 模型文件是否存在，如果存在则加载它们。如果文件不存在，它会使用`XGBClassifier`创建新的 XGBoost 模型。然后，它为每个选中的单选按钮运行`run_model()`方法，传入相应的 XGBoost 模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误消息打印出来。

| 步骤 2 | 将此代码添加到`choose_ML_model()`方法的末尾： |
| :--- | :--- |
| 12 | `if strCB == 'XGB Classifier':self.build_train_xgb()` |

| 步骤 3 | 运行`gui_amazon.py`，并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。点击`Robust Scaler`单选按钮。然后，从`cbClassifier`控件中选择`XGB Classifier`项。接着，你将看到如图 6.25 所示的结果。点击`MinMax Scaler`单选按钮。然后，从`cbClassifier`控件中选择`XGB Classifier`项。接着，你将看到如图 6.26 所示的结果。点击`Standard Scaler`单选按钮。然后，从`cbClassifier`控件中选择`XGB Classifier`项。接着，你将看到如图 6.27 所示的结果。 |
| :--- | :--- |
| ![Image](img/image201.png) | **图 6.25** 使用 Robust Scaler 的 XGB 模型结果 |
| ![Image](img/image202.png) | **图 6.26** 使用 MinMax Scaler 的 XGB 模型结果 |
| ![Image](img/image203.png) | **图 6.27** 使用 Standard Scaler 的 XGB 模型结果 |

### 使用轻量级梯度提升机预测每日收益

| 步骤 1 | 定义`build_train_lgbm()`方法，使用三种特征缩放（Robust Scaler、MinMax Scaler 和 Standard Scaler）来构建和训练 LGBM 分类器： |
| :--- | :--- |
| 12345678910111213141516171819202122232425262728293031323334353637383940414243444546 | ```python
def build_train_lgbm(self):
    try:
        if path.isfile('LGBMRob.pkl'):
            # 加载模型
            self.LGBMRob = joblib.load('LGBMRob.pkl')
            self.LGBMNorm = joblib.load('LGBMNorm.pkl')
            self.LGBMStand = joblib.load('LGBMStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('LGBM', 'Robust', self.LGBMRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('LGBM', 'MinMax', self.LGBMNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('LGBM', 'Standard', self.LGBMStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # 构建并训练 LGBM 分类器
            self.LGBMRob = LGBMClassifier(max_depth = 10, n_estimators=50, subsample=0.8, random_state=2021)
            self.LGBMNorm = LGBMClassifier(max_depth = 10, n_estimators=50, subsample=0.8, random_state=2021)
            self.LGBMStand = LGBMClassifier(max_depth = 10, n_estimators=50, subsample=0.8, random_state=2021)
            if self.rbRobust.isChecked():
                self.run_model('LGBM', 'Robust', self.LGBMRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('LGBM', 'MinMax', self.LGBMNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('LGBM', 'Standard', self.LGBMStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # 保存模型
            joblib.dump(self.LGBMRob, 'LGBMRob.pkl')
            joblib.dump(self.LGBMNorm, 'LGBMNorm.pkl')
            joblib.dump(self.LGBMStand, 'LGBMStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
``` |

以下是代码工作原理的解释：

1.  `build_train_xgb()`方法在一个类中定义。该方法负责构建和训练 XGBoost 模型。

2.  代码被包裹在一个`try`块中，以捕获在此过程中可能发生的任何异常。

3.  在`try`块内部，代码使用`path.isfile`函数检查文件`'XGBRob.pkl'`、`'XGBNorm.pkl'`和`'XGBStand.pkl'`是否存在。这用于检查 XGBoost 模型文件是否之前已保存。

4.  如果模型文件存在，代码使用`joblib.load`从文件中加载 XGBoost 模型。加载的模型被赋值给相应的变量：`self.XGBRob`、`self.XGBNorm`和`self.XGBStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax`和`self.rbStandard`。如果其中任何一个单选按钮被选中，它会调用`run_model()`方法，并传入相应的参数，包括对应的 XGBoost 模型和数据变量。

6.  如果模型文件不存在，代码会使用`XGBClassifier`创建新的 XGBoost 模型。它创建三个`XGBClassifier`实例，并将它们分别赋值给`self.XGBRob`、`self.XGBNorm`和`self.XGBStand`。

7.  与上一步类似，代码会检查单选按钮的状态，并为每个被选中的单选按钮调用`run_model()`方法，并传入相应的参数。

8.  在构建和训练 XGBoost 模型之后，代码使用`joblib.dump`将模型保存到文件中。模型分别保存为`'XGBRob.pkl'`、`'XGBNorm.pkl'`和`'XGBStand.pkl'`。

9.  如果在`try`块内发生任何异常，代码会跳转到`except`块。异常被捕获并赋值给变量`e`。然后，代码会打印一条错误消息，指出发生了错误，并附上异常的详细信息。

总而言之，这段代码遵循与前面示例类似的结构。它检查 XGBoost 模型文件是否存在，如果存在则加载它们。如果文件不存在，它会使用`XGBClassifier`创建新的 XGBoost 模型。然后，它为每个选中的单选按钮运行`run_model()`方法，传入相应的 XGBoost 模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误消息打印出来。

| 步骤 2 | 将此代码添加到`choose_ML_model()`方法的末尾： |
| :--- | :--- |
| 12 | `if strCB == 'LGBM Classifier':self.build_train_lgbm()` |

| 步骤 3 | 运行`gui_amazon.py`，并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。点击`Robust Scaler`单选按钮。然后，从`cbClassifier`控件中选择`LGBM Classifier`项。接着，你将看到如图 6.28 所示的结果。点击`MinMax Scaler`单选按钮。然后，从`cbClassifier`控件中选择`LGBM Classifier`项。接着，你将看到如图 6.29 所示的结果。点击`Standard Scaler`单选按钮。然后，从`cbClassifier`控件中选择`LGBM Classifier`项。接着，你将看到如图 6.30 所示的结果。 |
| :--- | :--- |
| ![Image](img/image204.png) | **图 6.28** 使用 Robust Scaler 的 LGBM 模型结果 |
| ![Image](img/image205.png) | **图 6.29** 使用 MinMax Scaler 的 LGBM 模型结果 |
| ![Image](img/image206.png) | **图 6.30** 使用 Standard Scaler 的 LGBM 模型结果 |

### 使用多层感知机预测每日收益

| 步骤 1 | 定义`build_train_mlp()`方法，使用三种特征缩放（Robust Scaler、MinMax Scaler 和 Standard Scaler）来构建和训练 MLP 分类器： |
| :--- | :--- |



# 使用 MLP 预测日收益率

#### 步骤 1

定义 `build_train_mlp()` 方法，使用三种特征缩放方法（Robust Scaler、MinMax Scaler 和 Standard Scaler）来构建和训练 MLP 分类器：

```python
def build_train_mlp(self):
    try:
        if path.isfile('MLPRob.pkl'):
            # 加载模型
            self.MLPRob = joblib.load('MLPRob.pkl')
            self.MLPNorm = joblib.load('MLPNorm.pkl')
            self.MLPStand = joblib.load('MLPStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('MLP', 'Robust', self.MLPRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('MLP', 'MinMax', self.MLPNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('MLP', 'Standard', self.MLPStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # 构建并训练 MLP 分类器
            self.MLPRob = MLPClassifier(random_state=2021)
            self.MLPNorm = MLPClassifier(random_state=2021)
            self.MLPStand = MLPClassifier(random_state=2021)
            if self.rbRobust.isChecked():
                self.run_model('MLP', 'Robust', self.MLPRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('MLP', 'MinMax', self.MLPNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('MLP', 'Standard', self.MLPStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # 保存模型
            joblib.dump(self.MLPRob, 'MLPRob.pkl')
            joblib.dump(self.MLPNorm, 'MLPNorm.pkl')
            joblib.dump(self.MLPStand, 'MLPStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```

以下是代码工作原理的解释：

1.  `build_train_mlp()` 方法在一个类中定义。该方法负责构建和训练 MLP 分类器。

2.  与之前的方法类似，代码被包裹在一个 `try` 块中，以捕获过程中可能发生的任何异常。

3.  在 `try` 块内部，代码使用 `path.isfile` 函数检查文件 `'MLPRob.pkl'`、`'MLPNorm.pkl'` 和 `'MLPStand.pkl'` 是否存在。这是在检查 MLP 模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载 MLP 模型。加载的模型被分配给相应的变量：`self.MLPRob`、`self.MLPNorm` 和 `self.MLPStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model()` 方法，并传递相应的 MLP 模型和数据变量作为参数。

6.  如果模型文件不存在，代码使用 `MLPClassifier` 创建新的 MLP 分类器。它创建三个 `MLPClassifier` 实例，并将它们分配给 `self.MLPRob`、`self.MLPNorm` 和 `self.MLPStand`。

7.  与上一步类似，代码检查单选按钮的状态，并为每个选中的单选按钮调用 `run_model()` 方法，传递相应的 MLP 模型和数据变量。

8.  在构建和训练 MLP 分类器之后，代码使用 `joblib.dump` 将模型保存到文件。模型被保存为 `'MLPRob.pkl'`、`'MLPNorm.pkl'` 和 `'MLPStand.pkl'`。

9.  如果在 `try` 块内发生任何异常，代码将跳转到 `except` 块。异常被捕获并分配给变量 `e`。然后，代码打印一条错误消息，指出发生了错误，并附带异常的详细信息。

总之，这段代码遵循与之前示例类似的结构。它检查 MLP 模型文件是否存在，如果存在则加载它们。如果文件不存在，它使用 `MLPClassifier` 创建新的 MLP 分类器。然后，它为每个选中的单选按钮运行 `run_model` 方法，传递相应的 MLP 模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误消息打印出来。

#### 步骤 2

将此代码添加到 `choose_ML_model()` 方法的末尾：

```python
if strCB == 'MLP Classifier':
    self.build_train_mlp()
```

#### 步骤 3

运行 `gui_amazon.py`，并点击 `LOAD DATA` 和 `TRAIN ML MODEL` 按钮。点击 `Robust Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `MLP Classifier` 项。然后，你将看到如图 6.31 所示的结果。

![Image](img/image207.png)
**图 6.31** 使用 robust scaler 的 MLP 模型结果

![Image](img/image208.png)
**图 6.32** 使用 minmax scaler 的 MLP 模型结果

![Image](img/image209.png)
**图 6.33** 使用 standard scaler 的 MLP 模型结果

点击 `MinMax Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `MLP Classifier` 项。然后，你将看到如图 6.32 所示的结果。

点击 `Standard Scaler` 单选按钮。然后，从 `cbClassifier` 小部件中选择 `MLP Classifier` 项。然后，你将看到如图 6.33 所示的结果。

### 使用 Extra Trees 预测日收益率

#### 步骤 1

定义 `build_train_extra()` 方法，使用三种特征缩放方法（Robust Scaler、MinMax Scaler 和 Standard Scaler）来构建和训练 Extra Trees 分类器：

```python
def build_train_extra(self):
    try:
        if path.isfile('ExtraRob.pkl'):
            # 加载模型
            self.ExtraRob = joblib.load('ExtraRob.pkl')
            self.ExtraNorm = joblib.load('ExtraNorm.pkl')
            self.ExtraStand = joblib.load('ExtraStand.pkl')
            if self.rbRobust.isChecked():
                self.run_model('Extra Trees', 'Robust', self.ExtraRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('Extra Trees', 'MinMax', self.ExtraNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('Extra Trees', 'Standard', self.ExtraStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
        else:
            # 构建并训练高斯混合分类器
            self.ExtraRob = ExtraTreesClassifier(n_estimators=200, random_state=100)
            self.ExtraNorm = ExtraTreesClassifier(n_estimators=200, random_state=100)
            self.ExtraStand = ExtraTreesClassifier(n_estimators=200, random_state=100)
            if self.rbRobust.isChecked():
                self.run_model('Extra Trees', 'Robust', self.ExtraRob, self.X_train_rob, self.X_test_rob, self.y_train_rob, self.y_test_rob)
            if self.rbMinMax.isChecked():
                self.run_model('Extra Trees', 'MinMax', self.ExtraNorm, self.X_train_norm, self.X_test_norm, self.y_train_norm, self.y_test_norm)
            if self.rbStandard.isChecked():
                self.run_model('Extra Trees', 'Standard', self.ExtraStand, self.X_train_stand, self.X_test_stand, self.y_train_stand, self.y_test_stand)
            # 保存模型
            joblib.dump(self.ExtraRob, 'ExtraRob.pkl')
            joblib.dump(self.ExtraNorm, 'ExtraNorm.pkl')
            joblib.dump(self.ExtraStand, 'ExtraStand.pkl')
    except Exception as e:
        print("An error occurred: ", str(e))
```

以下是代码工作原理的解释：

1.  `build_train_extra()` 方法在一个类中定义。该方法负责构建和训练 Extra Trees 分类器。

2.  与之前的方法类似，代码被包裹在一个 `try` 块中，以捕获过程中可能发生的任何异常。

3.  在 `try` 块内部，代码使用 `path.isfile` 函数检查文件 `'ExtraRob.pkl'`、`'ExtraNorm.pkl'` 和 `'ExtraStand.pkl'` 是否存在。这是在检查 Extra Trees 模型文件是否之前已保存。

4.  如果模型文件存在，代码使用 `joblib.load` 从文件中加载 Extra Trees 模型。加载的模型被分配给相应的变量：`self.ExtraRob`、`self.ExtraNorm` 和 `self.ExtraStand`。

5.  然后，代码检查三个单选按钮的状态：`self.rbRobust`、`self.rbMinMax` 和 `self.rbStandard`。如果其中任何一个单选按钮被选中，它将调用 `run_model` 方法，并传递相应的 Extra Trees 模型和数据变量作为参数。



6.  如果模型文件不存在，代码会使用`ExtraTreesClassifier`创建新的极端随机树分类器。它创建三个`ExtraTreesClassifier`实例，并分别赋值给`self.ExtraRob`、`self.ExtraNorm`和`self.ExtraStand`。

7.  与上一步类似，代码会检查单选按钮的状态，并为每个被选中的单选按钮调用`run_model()`方法，并传入相应的参数。

8.  在构建并训练极端随机树分类器后，代码使用`joblib.dump`将模型保存到文件。模型分别保存为`'ExtraRob.pkl'`、`'ExtraNorm.pkl'`和`'ExtraStand.pkl'`。

9.  如果在`try`代码块内发生任何异常，代码会跳转到`except`代码块。异常被捕获并赋值给变量`e`。然后，代码会打印一条错误信息，指出发生了错误，并附上异常的详细信息。

总而言之，这段代码遵循与前面示例类似的结构。它检查极端随机树模型文件是否存在，如果存在则加载它们。如果文件不存在，则使用`ExtraTreesClassifier`创建新的极端随机树分类器。然后，它为每个选中的单选按钮运行`run_model()`方法，传入相应的极端随机树模型和数据变量。在此过程中发生的任何异常都会被捕获并作为错误信息打印出来。

| 步骤 2 | 将此代码添加到`choose_ML_model()`方法的末尾： |
| --- | --- |
| | `if strCB == 'Extra Trees Classifier':self.build_train_extra()` |

| 步骤 3 | 运行`gui_amazon.py`，并点击`LOAD DATA`和`TRAIN ML MODEL`按钮。点击`Robust Scaler`单选按钮。然后，从`cbClassifier`控件中选择`Extra Trees Classifier`项。接着，你将看到如图 6.34 所示的结果。![Image](img/image210.png)图 6.34 使用极端随机树模型与鲁棒缩放器的结果点击`MinMax Scaler`单选按钮。然后，从`cbClassifier`控件中选择`Extra Trees Classifier`项。接着，你将看到如图 6.35 所示的结果。点击`Standard Scaler`单选按钮。然后，从`cbClassifier`控件中选择`Extra Trees Classifier`项。接着，你将看到如图 6.36 所示的结果。![Image](img/image211.png)图 6.35 使用极端随机树模型与最小最大缩放器的结果![Image](img/image212.png)图 6.36 使用极端随机树模型与标准缩放器的结果 |
| --- | --- |

这是`gui_amazon.py`的最终版本：

```python
#gui_amazon.py
from PyQt5.QtWidgets import *
from PyQt5.uic import loadUi
from matplotlib.colors import ListedColormap
import numpy as np
import pandas as pd
import matplotlib
import matplotlib.pyplot as plt
import seaborn as sns
import datetime as dt
sns.set_style('darkgrid')
from sklearn.preprocessing import LabelEncoder
import warnings
warnings.filterwarnings('ignore')
import os
from os import path
import joblib
import itertools
from sklearn.metrics import roc_auc_score,roc_curve, explained_variance_score, r2_score
from sklearn.model_selection import cross_val_score
from statsmodels.tsa.seasonal import seasonal_decompose as season
from sklearn.metrics import mean_squared_error, mean_absolute_error
from sklearn.metrics import accuracy_score, balanced_accuracy_score
from sklearn.model_selection import train_test_split, RandomizedSearchCV, GridSearchCV,StratifiedKFold
from sklearn.preprocessing import StandardScaler, MinMaxScaler, RobustScaler
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
```




## DemoGUI_Amazon 类

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier, ExtraTreesClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.ensemble import AdaBoostClassifier, GradientBoostingClassifier
from xgboost import XGBClassifier
from sklearn.neural_network import MLPClassifier
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler, LabelEncoder, OneHotEncoder
from sklearn.metrics import confusion_matrix, accuracy_score, recall_score, precision_score
from sklearn.metrics import classification_report, f1_score, plot_confusion_matrix
from catboost import CatBoostClassifier
from lightgbm import LGBMClassifier
from imblearn.over_sampling import SMOTE
from sklearn.model_selection import learning_curve
from mlxtend.plotting import plot_decision_regions
from sklearn.decomposition import PCA
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor
from sklearn.tree import DecisionTreeRegressor
from sklearn.svm import SVR
from sklearn.pipeline import make_pipeline
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsRegressor
from sklearn.ensemble import AdaBoostRegressor
from sklearn.ensemble import GradientBoostingRegressor
from xgboost import XGBRegressor
from lightgbm import LGBMRegressor
from catboost import CatBoostRegressor
from sklearn.neural_network import MLPRegressor
from statsmodels.tsa.holtwinters import ExponentialSmoothing
from statsmodels.tsa.stattools import adfuller, acf, pacf
from statsmodels.tsa.arima_model import ARIMA
from pmdarima.utils import decomposed_plot
from pmdarima.arima import decompose
from pmdarima import auto_arima
from sklearn.linear_model import LassoCV
from sklearn.linear_model import RidgeCV
from sklearn.mixture import GaussianMixture
```

```python
class DemoGUI_Amazon(QMainWindow):
    def __init__(self):
        QMainWindow.__init__(self)
        loadUi("gui_amazon.ui", self)
        self.setWindowTitle("使用机器学习预测亚马逊股价的 GUI 演示")
        self.initial_state(False)

    def initial_state(self, state):
        self.pbTrainML.setEnabled(state)
        self.cbData.setEnabled(state)
        self.cbForecasting.setEnabled(state)
        self.cbClassifier.setEnabled(state)
        self.rbRobust.setEnabled(state)
        self.rbMinMax.setEnabled(state)
        self.rbStandard.setEnabled(state)
        self.pbLoad.clicked.connect(self.import_dataset)
        self.cbData.currentIndexChanged.connect(self.choose_plot)
        self.cbForecasting.currentIndexChanged.connect(self.choose_forecasting)
        self.pbTrainML.clicked.connect(self.train_model_ML)
        self.cbClassifier.currentIndexChanged.connect(self.choose_ML_model)

    # 将数据框写入提供的 QTable，数据框的表头成为 QTable 的表头
    @staticmethod
    def write_df_to_qtable(df, table):
        headers = list(df)
        table.setRowCount(df.shape[0])
        table.setColumnCount(df.shape[1])
        table.setHorizontalHeaderLabels(headers)
        # 从数据框获取数据计算成本较高，因此先将其转换为数组
        df_array = df.values
        for row in range(df.shape[0]):
            for col in range(df.shape[1]):
                table.setItem(row, col, QTableWidgetItem(str(df_array[row, col])))

    def populate_table(self, data, table):
        # 填充两个表格
        self.write_df_to_qtable(data, table)
        table.setAlternatingRowColors(True)
        table.setStyleSheet("alternate-background-color: #ffbacd;background-color: #9be5aa;")

    def create_new_dfs(self, df):
        # 提取日、月、周、季度和年份
        df['Date'] = pd.to_datetime(df['Date'])
        df['Day'] = df['Date'].dt.weekday
        df['Month'] = df['Date'].dt.month
        df['Year'] = df['Date'].dt.year
        df['Week'] = df['Date'].dt.week
        df['Quarter'] = df['Date'].dt.quarter
        # 将日期列设置为索引
        df = df.set_index("Date")
        # 创建用于可视化的虚拟数据框
        df_dummy = df.copy()
        # 计算按年和按月的数据
        self.year_data_mean, self.year_data_ewm, self.monthly_data_mean, self.monthly_data_ewm = self.compute_year_month_wise(df_dummy)
        # 将日、月和季度从数字转换为有意义的字符串
        days = {0: 'Sunday', 1: 'Monday', 2: 'Tuesday', 3: 'Wednesday', 4: 'Thursday', 5: 'Friday', 6: 'Saturday'}
        df_dummy['Day'] = df_dummy['Day'].map(days)
        months = {1: 'January', 2: 'February', 3: 'March', 4: 'April', 5: 'May', 6: 'June', 7: 'July', 8: 'August', 9: 'September', 10: 'October', 11: 'November', 12: 'December'}
        df_dummy['Month'] = df_dummy['Month'].map(months)
        quarters = {1: 'Jan-March', 2: 'April-June', 3: 'July-Sept', 4: 'Oct-Dec'}
        df_dummy['Quarter'] = df_dummy['Quarter'].map(quarters)
        return df, df_dummy

    def compute_daily_returns(self, df):
        """计算并返回每日收益率值。"""
        # TODO: 在此编写你的代码
        # 注意：返回的数据框必须具有相同的行数
        daily_return = (df / df.shift(1)) - 1
        daily_return[0] = 0
        return daily_return

    def calculate_SMA(self, df, peroids=15):
        SMA = df.rolling(window=peroids, min_periods=peroids, center=False).mean()
        return SMA

    def calculate_MACD(self, df, nslow=26, nfast=12):
        emaslow = df.ewm(span=nslow, min_periods=nslow, adjust=True, ignore_na=False).mean()
        emafast = df.ewm(span=nfast, min_periods=nfast, adjust=True, ignore_na=False).mean()
        dif = emafast - emaslow
        MACD = dif.ewm(span=9, min_periods=9, adjust=True, ignore_na=False).mean()
        return dif, MACD

    def calculate_RSI(self, df, periods=14):
        # wilder's RSI
        delta = df.diff()
        up, down = delta.copy(), delta.copy()
        up[up < 0] = 0
        down[down > 0] = 0
        rUp = up.ewm(com=periods, adjust=False).mean()
        rDown = down.ewm(com=periods, adjust=False).mean().abs()
        rsi = 100 - 100 / (1 + rUp / rDown)
        return rsi

    def calculate_BB(self, df, peroids=15):
        STD = df.rolling(window=peroids, min_periods=peroids, center=False).std()
        SMA = self.calculate_SMA(df)
        upper_band = SMA + (2 * STD)
        lower_band = SMA - (2 * STD)
        return upper_band, lower_band

    def calculate_stdev(self, df, periods=5):
        STDEV = df.rolling(periods).std()
        return STDEV

    def compute_technical_indicators(self, df):
        stock_close = df["Adj Close"]
        daily_returns = self.compute_daily_returns(stock_close)
        SMA_CLOSE = self.calculate_SMA(stock_close)
        upper_band, lower_band = self.calculate_BB(stock_close)
        DIF, MACD = self.calculate_MACD(stock_close)
        RSI = self.calculate_RSI(stock_close)
        STDEV = self.calculate_stdev(stock_close)
        Open_Close = df.Open - df["Adj Close"]
        High_Low = df.High - df.Low
        df['daily_returns'] = daily_returns
        df['SMA'] = SMA_CLOSE
        df['Upper_band'] = upper_band
        df['Lower_band'] = lower_band
        df['DIF'] = DIF
        df['MACD'] = MACD
        df['RSI'] = RSI
        df['STDEV'] = STDEV
        df['Open_Close'] = Open_Close
        df['High_Low'] = High_Low
        # 检查因技术指标产生的空值
        print(df.isnull().sum().to_string())
        print('Total number of null values: ', df.isnull().sum().sum())
        # 用每列的平均值填充每个空值
        cols = list(df.columns)
        for n in cols:
            df[n].fillna(df[n].mean(), inplace=True)
        # 再次检查空值
        print(df.isnull().sum().to_string())
        print('Total number of null values: ', df.isnull().sum().sum())

    def compute_year_month_wise(self, df):
        cols = list(df.columns)
        cols.remove("Month")
        cols.remove("Day")
        cols.remove("Week")
        cols.remove("Year")
        cols.remove("Quarter")
        # 按年重采样数据（取平均值）
        year_data_mean = df[cols].resample('y').mean()
        # 按年重采样数据（使用指数加权移动平均）
        year_data_ewm = year_data_mean.ewm(span=5).mean()
        # 按月重采样数据（取平均值）
        monthly_data_mean = df[cols].resample('m').mean()
        # 按月重采样数据（使用指数加权移动平均）
        monthly_data_ewm = monthly_data_mean.ewm(span=5).mean()
        return year_data_mean, year_data_ewm, monthly_data_mean, monthly_data_ewm

    def read_dataset(self, dir):
        # 读取数据集
        df = pd.read_csv(dir)
        # 创建新的数据框
        self.df, self.df_dummy = self.create_new_dfs(df)
        # 为回归分割数据
        self.X_final, self.y_final, self.X_train, self.y_train, \
        self.X_test, self.y_test, self.X_val, self.y_val = self.split_data_regression(self.df)
        # 计算技术指标
        self.compute_technical_indicators(self.df)

    def import_dataset(self):
        curr_path = os.getcwd()
        dataset_dir = curr_path + "/Amazon.csv"
        self.read_dataset(dataset_dir)
        print("Dataframe has been read...")
        # 填充 cbData 和 cbForecasting
        self.populate_cbData()
        self.populate_cbForecasting()
        # 用数据填充表格
        self.populate_table(self.df, self.twData1)
        self.label1.setText('用于预测的数据')
        self.populate_table(self.df_dummy, self.twData2)
        self.label2.setText('用于可视化的数据')
        # 关闭 pbLoad
        self.pbLoad.setEnabled(False)
        # 打开 cbForecasting 和 cbData
        self.cbForecasting.setEnabled(True)
        self.cbData.setEnabled(True)
        # 打开 pbTrainML 控件
        self.pbTrainML.setEnabled(True)

    def populate_cbForecasting(self):
        self.cbForecasting.addItems(["Linear Regression", "Random Forest Regression"])
        self.cbForecasting.addItems(["Decision Tree Regression", "KNN Regression"])
        self.cbForecasting.addItems(["Adaboost Regression", "Gradient Boosting Regression"])
        self.cbForecasting.addItems(["XGB Regression", "LGBM Regression"])
        self.cbForecasting.addItems(["Catboost Regression", "SVR Regression"])
        self.cbForecasting.addItems(["MLP Regression", "Lasso Regression", "Ridge Regression"])

    def populate_cbData(self):
        self.cbData.addItems(["Case Distribution"])
        self.cbData.addItems(["High", "Low", "Open", "Close"])
        self.cbData.addItems(["Adj Close", "Volume", "Technical Indicators"])
        self.cbData.addItems(["Year-Wise", "Month-Wise"])

    # 定义函数以绘制分类特征的条形图分布
    def plot_barchart(self, df, var, widget):
        ax = df[var].value_counts().plot(kind="barh", ax=widget.canvas.axis1)
        for i, j in enumerate(df[var].value_counts().values):
            ax.text(.7, i, j, weight="bold", fontsize=10)
        widget.canvas.axis1.set_title("Case distribution " + " of " + var + " variable", fontsize=14)
        widget.canvas.figure.tight_layout()
        widget.canvas.draw()

    # 定义函数以绘制分类特征的饼图分布
    def plot_piechart(self, df, var, widget):
        label_list = list(df[var].value_counts().index)
        df[var].value_counts().plot.pie(ax=widget.canvas.axis1, autopct="%1.1f%%",
                                        colors=sns.color_palette("prism", 7),
                                        startangle=60, labels=label_list,
                                        wedgeprops={"linewidth": 2, "edgecolor": "k"},
                                        shadow=True, textprops={'fontsize': 10})
        widget.canvas.axis1.set_title("Case distribution " + " of " + var + " variable", fontsize=14)
        widget.canvas.figure.tight_layout()
        widget.canvas.draw()

    def color_month(self, month):
        if month == 1:
            return 'January', 'blue'
        elif month == 2:
            return 'February', 'green'
        elif month == 3:
            return 'March', 'orange'
        elif month == 4:
            return 'April', 'yellow'
        elif month == 5:
            return 'May', 'red'
        elif month == 6:
            return 'June', 'violet'
        elif month == 7:
            return 'July', 'purple'
        elif month == 8:
            return 'August', 'black'
        elif month == 9:
            return 'September', 'brown'
        elif month == 10:
            return 'October', 'darkblue'
        elif month == 11:
            return 'November', 'grey'
        else:
            return 'December', 'pink'

    def line_plot_month(self, month, data, ax):
        label, color = self.color_month(month)
        mdata = data[data.index.month == month]
        sns.lineplot(data=mdata, ax=ax, label=label, color=color, marker='o', linewidth=3)

    def sns_plot_month(self, data, feat, ax):
        for i in range(1, 13):
            self.line_plot_month(i, data[feat], ax)

    def choose_plot(self):
        strCB = self.cbData.currentText()
        if strCB == 'Case Distribution':
            self.widgetPlot1.canvas.figure.clf()
            self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(121, facecolor='#efc0fe')
            self.plot_barchart(self.df_dummy, "Year", self.widgetPlot1)
            self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(122, facecolor='#efc0fe')
            self.plot_piechart(self.df_dummy, "Year", self.widgetPlot1)
            self.widgetPlot2.canvas.figure.clf()
            self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(121, facecolor='#efc0fe')
            self.plot_barchart(self.df_dummy, "Month", self.widgetPlot2)
            self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(122, facecolor='#efc0fe')
            self.plot_piechart(self.df_dummy, "Month", self.widgetPlot2)
            self.widgetPlot3.canvas.figure.clf()
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#efc0fe')
            self.plot_barchart(self.df_dummy, "Day", self.widgetPlot3)
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#efc0fe')
            self.plot_piechart(self.df_dummy, "Day", self.widgetPlot3)
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#efc0fe')
            self.plot_barchart(self.df_dummy, "Quarter", self.widgetPlot3)
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#efc0fe')
            self.plot_piechart(self.df_dummy, "Quarter", self.widgetPlot3)
        if strCB == 'High':
            self.plot_distribution(strCB, "Adj Close", "Volume")
        if strCB == 'Low':
            self.plot_distribution(strCB, "Adj Close", "Volume")
        if strCB == 'Open':
            self.plot_distribution(strCB, "Adj Close", "Volume")
        if strCB == 'Close':
            self.plot_distribution(strCB, "Open", "Volume")
        if strCB == 'Adj Close':
            self.plot_distribution(strCB, "Open", "Volume")
        if strCB == 'Volume':
            self.widgetPlot1.canvas.figure.clf()
            self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(121, facecolor='#efc0fe')
            self.plot_group_barchart(self.df_dummy.groupby('Year')['Volume'].sum(), "Volume", "The distribution of Volume by Year", self.widgetPlot1)
            self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(122, facecolor='#efc0fe')
            self.plot_group_piechart(self.df_dummy.groupby('Year')['Volume'].sum(), "The distribution of Volume by Year", self.widgetPlot1)
            self.widgetPlot2.canvas.figure.clf()
            self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(121, facecolor='#efc0fe')
            self.plot_group_barchart(self.df_dummy.groupby('Quarter')['Volume'].sum(), "Volume", "The distribution of Volume by Quarter", self.widgetPlot2)
            self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(122, facecolor='#efc0fe')
            self.plot_group_piechart(self.df_dummy.groupby('Quarter')['Volume'].sum(), "The distribution of Volume by Quarter", self.widgetPlot2)
            self.widgetPlot3.canvas.figure.clf()
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#efc0fe')
            self.plot_group_barchart(self.df_dummy.groupby('Day')['Volume'].sum(), "Volume", "The distribution of Volume by Days of Week", self.widgetPlot3)
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#efc0fe')
            self.plot_group_piechart(self.df_dummy.groupby('Day')['Volume'].sum(), "The distribution of Volume by Days of Week", self.widgetPlot3)
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#efc0fe')
            self.plot_group_barchart(self.df_dummy.groupby('Month')['Volume'].sum(), "Volume", "The distribution of Volume by Month", self.widgetPlot3)
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#efc0fe')
            self.plot_group_piechart(self.df_dummy.groupby('Month')['Volume'].sum(), "The distribution of Volume by Month", self.widgetPlot3)
        if strCB == 'Year-Wise':
            self.widgetPlot3.canvas.figure.clf()
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis2 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis4 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#efc0fe')
            norm_data = (self.year_data_mean - self.year_data_mean.min()) / (self.year_data_mean.max() - self.year_data_mean.min())
            self.plot_norm_wise_data(norm_data, self.widgetPlot3.canvas.axis1,
                                     self.widgetPlot3.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                     self.widgetPlot3.canvas.axis4, "normalized year-wise data")
            self.widgetPlot3.canvas.figure.tight_layout()
            self.widgetPlot3.canvas.draw()
        if strCB == 'Month-Wise':
            self.widgetPlot3.canvas.figure.clf()
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis2 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis4 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#efc0fe')
            norm_data = (self.monthly_data_mean - self.monthly_data_mean.min()) / (self.monthly_data_mean.max() - self.monthly_data_mean.min())
            self.plot_norm_wise_data(norm_data, self.widgetPlot3.canvas.axis1,
                                     self.widgetPlot3.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                     self.widgetPlot3.canvas.axis4, "normalized month-wise data")
            self.widgetPlot3.canvas.figure.tight_layout()
            self.widgetPlot3.canvas.draw()
        if strCB == 'Technical Indicators':
            self.widgetPlot3.canvas.figure.clf()
            self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(311, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis2 = self.widgetPlot3.canvas.figure.add_subplot(312, facecolor='#efc0fe')
            self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(313, facecolor='#efc0fe')
            self.widgetPlot1.canvas.figure.clf()
            self.widgetPlot1.canvas.axis4 = self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#efc0fe')
            self.widgetPlot2.canvas.figure.clf()
            self.widgetPlot2.canvas.axis5 = self.widgetPlot2.canvas.figure.add_subplot(111, facecolor='#efc0fe')
            self.plot_technical_indicators(self.df, self.widgetPlot3.canvas.axis1, self.widgetPlot3.canvas.axis2,
                                           self.widgetPlot3.canvas.axis3, self.widgetPlot1.canvas.axis4, self.widgetPlot2.canvas.axis5)
            self.widgetPlot3.canvas.figure.tight_layout()
            self.widgetPlot2.canvas.figure.tight_layout()
            self.widgetPlot1.canvas.figure.tight_layout()
            self.widgetPlot3.canvas.draw()
            self.widgetPlot2.canvas.draw()
            self.widgetPlot1.canvas.draw()

    def plot_distribution(self, strCB, feat1, feat2):
        self.widgetPlot1.canvas.figure.clf()
        self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#efc0fe')
        sns.lineplot(data=self.df_dummy[strCB], color='red', linewidth=3, ax=self.widgetPlot1.canvas.axis1)
        self.widgetPlot1.canvas.axis1.set_title(strCB + " feature all year", fontsize=20)
        self.widgetPlot1.canvas.figure.tight_layout()
        self.widgetPlot1.canvas.draw()
        self.widgetPlot2.canvas.figure.clf()
        self.widgetPlot2.canvas.axis1 = self.widgetPlot2.canvas.figure.add_subplot(111, facecolor='#efc0fe')
        sns.scatterplot(data=self.df_dummy, x=strCB, y=feat1, hue="Year", palette="deep", ax=self.widgetPlot2.canvas.axis1)
        self.widgetPlot2.canvas.axis1.set_title("Scatter distribution of " + strCB + " vs " + feat1 + " vs Year", fontsize=20)
        self.widgetPlot2.canvas.figure.tight_layout()
        self.widgetPlot2.canvas.draw()
        self.widgetPlot3.canvas.figure.clf()
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(221, facecolor='#efc0fe')
        sns.scatterplot(data=self.df_dummy, x=strCB, y=feat2, hue="Day", palette="deep", ax=self.widgetPlot3.canvas.axis1)
        self.widgetPlot3.canvas.axis1.set_title("Scatter distribution of " + strCB + " vs " + feat2 + " vs Day", fontsize=20)
        self.widgetPlot3.canvas.figure.tight_layout()
        self.widgetPlot3.canvas.draw()
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(222, facecolor='#efc0fe')
        self.year_data_mean[strCB].plot(linewidth=5, ax=self.widgetPlot3.canvas.axis1)
        self.year_data_ewm[strCB].plot(linewidth=5, ax=self.widgetPlot3.canvas.axis1)
        self.widgetPlot3.canvas.axis1.set_title("Year-Wise Data: Mean and EWM", fontsize=14)
        self.widgetPlot3.canvas.axis1.set_ylabel(strCB, fontsize=12)
        self.widgetPlot3.canvas.axis1.legend(["Mean", "EWM"], fontsize=20)
        self.widgetPlot3.canvas.figure.tight_layout()
        self.widgetPlot3.canvas.draw()
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(223, facecolor='#efc0fe')
        self.monthly_data_mean[strCB].plot(linewidth=5, ax=self.widgetPlot3.canvas.axis1)
        self.monthly_data_ewm[strCB].plot(linewidth=5, ax=self.widgetPlot3.canvas.axis1)
        self.widgetPlot3.canvas.axis1.set_title(strCB + ": Month-Wise Data: Mean and EWM", fontsize=14)
        self.widgetPlot3.canvas.axis1.set_ylabel(strCB, fontsize=12)
        self.widgetPlot3.canvas.axis1.legend(["Mean", "EWM"], fontsize=20)
        self.widgetPlot3.canvas.figure.tight_layout()
        self.widgetPlot3.canvas.draw()
        self.widgetPlot3.canvas.axis1 = self.widgetPlot3.canvas.figure.add_subplot(224, facecolor='#efc0fe')
        self.sns_plot_month(self.monthly_data_mean, strCB, ax=self.widgetPlot3.canvas.axis1)
        self.widgetPlot3.canvas.axis1.set_title(strCB + ": Month-Wise Data for Every Month", fontsize=14)
        self.widgetPlot3.canvas.axis1.set_ylabel(strCB, fontsize=12)
        self.widgetPlot3.canvas.figure.tight_layout()
        self.widgetPlot3.canvas.draw()

    # 定义函数以绘制分组分布的条形图
    def plot_group_barchart(self, df, var, title, widget):
        ax = df.plot(kind="barh", ax=widget.canvas.axis1)
        for i, j in enumerate(df.values):
            ax.text(.7, i, j, weight="bold", fontsize=10)
        widget.canvas.axis1.set_title(title, fontsize=14)
        widget.canvas.axis1.set_xlabel(var)
        widget.canvas.figure.tight_layout()
        widget.canvas.draw()

    # 定义函数以绘制分组分布的饼图
    def plot_group_piechart(self, df, title, widget):
        label_list = list(df.index)
        df.plot.pie(ax=widget.canvas.axis1, autopct="%1.1f%%",
                    colors=sns.color_palette("prism", 7),
                    startangle=60, labels=label_list,
                    wedgeprops={"linewidth": 2, "edgecolor": "k"},
                    shadow=True, textprops={'fontsize': 10})
        widget.canvas.axis1.set_title(title, fontsize=14)
        widget.canvas.figure.tight_layout()
        widget.canvas.draw()

    # 绘制归一化年度数据的箱线图、小提琴图、条带图和热力图
    def plot_norm_wise_data(self, norm_data, ax1, ax2, ax3, ax4, title):
        g = sns.boxplot(data=norm_data, ax=ax1)
        g.xaxis.get_label().set_fontsize(10)
        g.set_title("The box plot of " + title, fontsize=15)
        g = sns.violinplot(data=norm_data, ax=ax2)
        g.xaxis.get_label().set_fontsize(10)
        g.set_title("The violin plot of " + title, fontsize=15)
        g = sns.stripplot(data=norm_data, jitter=True, s=18, alpha=0.3, ax=ax3)
        g.xaxis.get_label().set_fontsize(10)
        g.set_title("The strip plot of " + title, fontsize=15)
        g = sns.lineplot(data=norm_data, marker='s', ax=ax4, linewidth=5)
        g.xaxis.get_label().set_fontsize(30)
        g.set_title("The line plot of " + title, fontsize=15)
        g.set_xlabel("YEAR")

    # 绘制 Adj Close 列的 MACD、SMA、RSI、上下轨、标准差和每日收益率
    def plot_technical_indicators(self, df, ax1, ax2, ax3, ax4, ax5):
        stock_close = df["Adj Close"]
        SMA_CLOSE = df['SMA']
        stock_close[:365].plot(title='GLD Moving Average', label='GLD', linewidth=3, ax=ax1)
        SMA_CLOSE[:365].plot(label="SMA", linewidth=3, ax=ax1)
        upper_band = df['Upper_band']
        lower_band = df['Lower_band']
        upper_band[:365].plot(title="Upper-Lower Band", label='upper band', linewidth=3, ax=ax1)
        lower_band[:365].plot(label='lower band', linewidth=3, ax=ax1)
        DIF = df['DIF']
        MACD = df['MACD']
        DIF[:365].plot(title='DIF and MACD', label='DIF', linewidth=3, ax=ax2)
        MACD[:365].plot(label='MACD', linewidth=3, ax=ax2)
        RSI = df['RSI']
        RSI[:365].plot(title='RSI', label='RSI', linewidth=3, ax=ax3)
        STDEV = df['STDEV']
        STDEV[:365].plot(title='STDEV', label='STDEV', linewidth=3, ax=ax4)
        Daily_Return = df['daily_returns']
        Daily_Return[:365].plot(title="Daily Returns", label='Daily Returns', linewidth=3, ax=ax5)
        ax1.set_ylabel('Price')
        ax2.set_ylabel('Price')
        ax3.set_ylabel('Price')
        ax4.set_ylabel('Price')
        ax5.set_ylabel('Price')

    def split_data_regression(self, X):
        # 设置目标列
        y_final = pd.DataFrame(X["Adj Close"])
        X = X.drop(["Adj Close"], axis=1)
        # 归一化数据
        scaler = MinMaxScaler()
        X_minmax_data = scaler.fit_transform(X)
        X_final = pd.DataFrame(columns=X.columns, data=X_minmax_data, index=X.index)
        print('Shape of features : ', X_final.shape)
        print('Shape of target : ', y_final.shape)
        # 移动目标数组以预测 n+1 个样本
        n = 90
        y_final = y_final.shift(-1)
        y_val = y_final[-n:-1]
        y_final = y_final[:-n]
        # 取最后 n 行数据作为验证集
        X_val = X_final[-n:-1]
        X_final = X_final[:-n]
        print("\n -----After process------ \n")
        print('Shape of features : ', X_final.shape)
        print('Shape of target : ', y_final.shape)
        print(y_final.tail().to_string())
        y_final = y_final.astype('float64')
        # 将数据按 90%和 10%的比例分割为训练集和测试集
        self.split_idx = round(0.9 * len(X))
        print("split_idx=", self.split_idx)
        X_train = X_final[:self.split_idx]
        y_train = y_final[:self.split_idx]
        X_test = X_final[self.split_idx:]
        y_test = y_final[self.split_idx:]
        return X_final, y_final, X_train, y_train, X_test, y_test, X_val, y_val

    def perform_regression(self, model, X, y, xtrain, ytrain, xtest, ytest, xval, yval, label, feat, ax0, ax1, ax2, ax3, ax4, ax5, ax6, ax7, ax8, ax9):
        model.fit(xtrain, ytrain)
        predictions_test = model.predict(xtest)
        predictions_train = model.predict(xtrain)
        predictions_val = model.predict(xval)
        str_label = 'RMSE using ' + label
        print(str_label + f': {np.sqrt(mean_squared_error(ytest, predictions_test))}')
        print("mean square error: ", mean_squared_error(ytest, predictions_test))
        print("variance or r-squared: ", explained_variance_score(ytest, predictions_test))
        print('PREDICTED: Avg. ' + feat + f': {predictions_test.mean()}')
        print('PREDICTED: Median ' + feat + f': {np.median(predictions_test)}')
        # 在所有数据集上评估回归
        all_pred = model.predict(X)
        print("mean square error (whole dataset): ", mean_squared_error(y, all_pred))
        print("variance or r-squared (whole dataset): ", explained_variance_score(y, all_pred))
        # 在散点图中可视化训练集结果
        ax0.scatter(x=ytrain, y=predictions_train, color='blue')
        ax0.set_title('The scatter of actual versus predicted (Training set): ' + label, fontweight='bold', fontsize=10)
        ax0.set_xlabel('Actual Train Set', fontsize=10)
        ax0.set_ylabel('Predicted Train Set', fontsize=10)
        ax0.plot([ytrain.min(), ytrain.max()], [ytrain.min(), ytrain.max()], 'r--', linewidth=3)
        # 在散点图中可视化测试集结果
        ax1.scatter(x=ytest, y=predictions_test, color='red')
        ax1.set_title('The scatter of actual versus predicted (Test set): ' + label, fontweight='bold', fontsize=10)
        ax1.plot([ytest.min(), ytest.max()], [ytest.min(), ytest.max()], 'b--', linewidth=3)
        ax1.set_xlabel('Actual Test Set', fontsize=10)
        ax1.set_ylabel('Predicted Test Set', fontsize=10)
        # 在散点图中可视化验证集结果
        ax2.scatter(x=yval, y=predictions_val, color='red')
        ax2.set_title('The scatter of actual versus predicted (Validation set): ' + label, fontweight='bold', fontsize=10)
        ax2.plot([yval.min(), yval.max()], [yval.min(), yval.max()], 'b--', linewidth=3)
        ax2.set_xlabel('Actual Validation Set', fontsize=10)
        ax2.set_ylabel('Predicted Validation Set', fontsize=10)
        # 可视化训练和测试的误差密度
        sns.distplot(np.array(ytrain - predictions_train.reshape(len(ytrain), 1)), ax=ax3, color='red', kde_kws=dict(linewidth=3))
        ax3.set_xlabel('Error', fontsize=10)
        sns.distplot(np.array(ytest - predictions_test.reshape(len(ytest), 1)), ax=ax3, color='blue', kde_kws=dict(linewidth=3))
        sns.distplot(np.array(yval - predictions_val.reshape(len(yval), 1)), ax=ax3, color='green', kde_kws=dict(linewidth=3))
        ax3.set_title('The density of training, testing, and validation errors: ' + label, fontsize=10, fontweight='bold')
        ax3.set_xlabel('Error', fontsize=10)
        ax3.legend(["Training Error", "Testing Error", "Validation Error"], prop={'size': 8})
        # 训练数据上回归的直方图分布
        sns.histplot(predictions_train, ax=ax4, kde=True, bins=50, color='red', line_kws={'lw': 3});
        sns.histplot(ytrain, ax=ax4, kde=True, bins=50, color='blue', line_kws={'lw': 3});
        ax4.set_title("Histogram Distribution of " + label + ' on ' + feat + ' feature on train data', fontsize=10, fontweight='bold');
        ax4.set_xlabel(feat, fontsize=10)
        ax4.set_ylabel("Count", fontsize=10)
        ax4.legend(["Prediction", "Actual"], prop={'size': 8})
        for p in ax4.patches:
            ax4.annotate(format(p.get_height(), '.0f'),
                         (p.get_x() + p.get_width() / 2., p.get_height()),
                         ha='center', va='center', xytext=(0, 10),
                         weight="bold", fontsize=10,
                         textcoords='offset points')
        # 测试数据上回归的直方图分布
        sns.histplot(predictions_test, ax=ax5, kde=True, bins=50, color='red', line_kws={'lw': 3});
        sns.histplot(ytest, ax=ax5, kde=True, bins=50, color='blue', line_kws={'lw': 3});
        ax5.set_title("Histogram Distribution of " + label + ' on ' + feat + ' feature on test data', fontsize=10, fontweight='bold');
        ax5.set_xlabel(feat, fontsize=10)
        ax5.set_ylabel("Count", fontsize=10)
        ax5.legend(["Prediction", "Actual"])
        for p in ax5.patches:
            ax5.annotate(format(p.get_height(), '.0f'),
                         (p.get_x() + p.get_width() / 2., p.get_height()),
                         ha='center', va='center', xytext=(0, 10),
                         weight="bold", fontsize=10,
                         textcoords='offset points')
        ax6.plot(X.index[:self.split_idx], ytrain, color="blue", linewidth=3, linestyle="-", label='Actual')
        ax6.plot(X.index[:self.split_idx], predictions_train, color="red", linewidth=3, linestyle="-", label='Predicted')
        ax6.set_title('Actual and Predicted Training Set: ' + label, fontsize=10)
        ax6.set_xlabel('Date', fontsize=10)
        ax6.set_ylabel(feat, fontsize=10)
        ax6.legend(prop={'size': 10})
        ax7.plot(X.index[self.split_idx:], ytest, color="blue", linewidth=3, linestyle="-", label='Actual')
        ax7.plot(X.index[self.split_idx:], predictions_test, color="red", linewidth=3, linestyle="-", label='Predicted')
        ax7.set_title('Actual and Predicted Test Set: ' + label, fontsize=10)
        ax7.set_xlabel('Date', fontsize=10)
        ax7.set_ylabel(feat, fontsize=10)
        ax7.legend(prop={'size': 10})
        ax8.plot(yval.index, yval, color="blue", linewidth=3, linestyle="-", label='Actual')
        ax8.plot(yval.index, predictions_val, color="red", linewidth=3, linestyle="-", label='Predicted')
        ax8.set_title('Actual and Predicted Validation Set (90 days forecasting): ' + label, fontsize=10)
        ax8.set_xlabel('Date', fontsize=10)
        ax8.set_ylabel(feat, fontsize=10)
        ax8.legend(prop={'size': 10})
        ax9.plot(X.index, y, color="blue", linewidth=3, linestyle="-", label='Actual')
        ax9.plot(X.index, all_pred, color="red", linewidth=3, linestyle="-", label='Predicted')
        ax9.set_title('Actual and Predicted Whole Dataset: ' + label, fontsize=10)
        ax9.set_xlabel('Date', fontsize=10)
        ax9.set_ylabel(feat, fontsize=10)
        ax9.legend(prop={'size': 10})

    def clear_create_canvas(self):
        self.widgetPlot1.canvas.figure.clf()
        self.widgetPlot1.canvas.axis1 = self.widgetPlot1.canvas.figure.add_subplot(111, facecolor='#efc0fe')
        self.widgetPlot2.canvas.figure.clf()
        self.widgetPlot2.canvas.axis2 = self.widgetPlot2.canvas.figure.add_subplot(111, facecolor='#efc0fe')
        self.widgetPlot3.canvas.figure.clf()
        self.widgetPlot3.canvas.axis3 = self.widgetPlot3.canvas.figure.add_subplot(421, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis4 = self.widgetPlot3.canvas.figure.add_subplot(422, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis5 = self.widgetPlot3.canvas.figure.add_subplot(423, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis6 = self.widgetPlot3.canvas.figure.add_subplot(424, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis7 = self.widgetPlot3.canvas.figure.add_subplot(425, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis8 = self.widgetPlot3.canvas.figure.add_subplot(426, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis9 = self.widgetPlot3.canvas.figure.add_subplot(427, facecolor='#efc0fe')
        self.widgetPlot3.canvas.axis10 = self.widgetPlot3.canvas.figure.add_subplot(428, facecolor='#efc0fe')

    def redraw_canvas(self):
        self.widgetPlot3.canvas.figure.tight_layout()
        self.widgetPlot2.canvas.figure.tight_layout()
        self.widgetPlot1.canvas.figure.tight_layout()
        self.widgetPlot3.canvas.draw()
        self.widgetPlot2.canvas.draw()
        self.widgetPlot1.canvas.draw()

    def choose_forecasting(self):
        strCB = self.cbForecasting.currentText()
        if strCB == "Linear Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            lin_reg = LinearRegression()
            self.perform_regression(lin_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "Linear Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "Random Forest Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            rf_reg = RandomForestRegressor()
            self.perform_regression(rf_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "RF Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "Decision Tree Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            dt_reg = DecisionTreeRegressor(random_state=100)
            self.perform_regression(dt_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "DT Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "KNN Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            knn_reg = KNeighborsRegressor(n_neighbors=7)
            self.perform_regression(knn_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "KNN Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "Adaboost Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            ada_reg = AdaBoostRegressor(random_state=100, n_estimators=200)
            self.perform_regression(ada_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "Adaboost Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "Gradient Boosting Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            gb_reg = GradientBoostingRegressor(random_state=100)
            self.perform_regression(gb_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "GB Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "XGB Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            xgb_reg = XGBRegressor(random_state=100)
            self.perform_regression(xgb_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "XGB Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "LGBM Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            lgbm_reg = LGBMRegressor(random_state=100)
            self.perform_regression(lgbm_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "LGBM Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "Catboost Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            cb_reg = CatBoostRegressor(random_state=100)
            self.perform_regression(cb_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "Catboost Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "SVR Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            svm_reg = SVR()
            self.perform_regression(svm_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "SVR Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "MLP Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            mlp_reg = MLPRegressor(random_state=100, max_iter=1000)
            self.perform_regression(mlp_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "MLP Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
            # 重绘画布
            self.redraw_canvas()
        if strCB == "Lasso Regression":
            # 清除并创建画布
            self.clear_create_canvas()
            lasso_reg = LassoCV(n_alphas=1000, max_iter=3000, random_state=0)
            self.perform_regression(lasso_reg, self.X_final, self.y_final, self.X_train, self.y_train,
                                    self.X_test, self.y_test, self.X_val, self.y_val, "Lasso Regression", "Adj Close",
                                    self.widgetPlot1.canvas.axis1, self.widgetPlot2.canvas.axis2, self.widgetPlot3.canvas.axis3,
                                    self.widgetPlot3.canvas.axis4, self.widgetPlot3.canvas.axis5, self.widgetPlot3.canvas.axis6,
                                    self.widgetPlot3.canvas.axis7, self.widgetPlot3.canvas.axis8, self.widgetPlot3.canvas.axis9,
                                    self.widgetPlot3.canvas.axis10)
```




## 机器学习模型训练与评估

### 数据处理与模型训练

#### 数据提取与分割

`extract_data(self, X)` 方法从输入数据中提取输出变量 `y`（每日收益率）和输入变量 `X`。它将收益率转换为二进制标签（正收益为 1，否则为 0），并删除无关列。

`split_data(self)` 方法执行以下步骤：
1.  调用 `extract_data` 获取 `X` 和 `y`。
2.  使用 SMOTE 进行过采样以平衡类别。
3.  将数据分割为训练集和测试集（80/20）。
4.  使用三种不同的缩放器对数据进行归一化：
    - `RobustScaler`
    - `MinMaxScaler`
    - `StandardScaler`
5.  将处理后的数据保存为 `.pkl` 文件。

#### 数据加载

提供了三个方法用于加载预处理后的数据文件：
- `load_rob_files(self)`
- `load_norm_files(self)`
- `load_stand_files(self)`

#### 模型训练准备

`split_data_ML(self)` 方法检查预处理文件是否存在。如果存在，则加载它们；否则，调用 `split_data()` 创建它们。然后打印每个数据集的形状。

`train_model_ML(self)` 方法调用 `split_data_ML()`，并启用相关的 UI 控件（如复选框和单选按钮）以供用户选择缩放方法。

### 可视化方法

#### 预测值与真实值对比图

`plot_real_pred_val(self, Y_pred, Y_test, widget, title)` 方法绘制预测值与真实值的散点图，并显示准确率。

#### 混淆矩阵

`plot_cm(self, Y_pred, Y_test, widget, title)` 方法使用 `seaborn` 绘制混淆矩阵热力图。

#### 学习曲线

`plot_learning_curve(self, estimator, title, X, y, widget, ...)` 方法绘制模型的学习曲线，显示训练分数和交叉验证分数随训练样本数量的变化。

#### 可扩展性曲线

`plot_scalability_curve(self, estimator, title, X, y, widget, ...)` 方法绘制模型的可扩展性曲线，显示拟合时间随训练样本数量的变化。

#### 性能曲线

`plot_performance_curve(self, estimator, title, X, y, widget, ...)` 方法绘制模型的性能曲线，显示测试分数随拟合时间的变化。

#### 决策边界

`plot_decision(self, df, cla, feat1, feat2, widget, title)` 方法绘制两个特征的决策边界。

### 核心模型训练与评估

#### 通用训练与预测

`train_model(self, model, X, y)` 方法训练模型并返回训练后的模型。

`predict_model(self, model, X, proba=False)` 方法使用训练好的模型进行预测。如果 `proba=True`，则返回概率预测的类别。

`run_model(self, name, scaling, model, X_train, X_test, y_train, y_test, ...)` 方法是核心评估函数。它执行以下操作：
1.  训练模型（如果 `train=True`）。
2.  进行预测。
3.  计算评估指标（准确率、召回率、精确率、F1 分数）。
4.  打印分类报告。
5.  在三个不同的画布上绘制混淆矩阵、预测值对比图以及决策边界、学习曲线、可扩展性曲线和性能曲线。

#### 具体模型构建与训练

以下方法为每个机器学习模型实现了构建、训练、保存和加载的逻辑。它们都遵循相同的模式：尝试加载已保存的模型文件，如果不存在则构建新模型，然后根据用户选择的缩放方法调用 `run_model` 进行评估。

- `build_train_lr(self)`: 逻辑回归 (`LogisticRegression`)
- `build_train_svm(self)`: 支持向量机 (`SVC`)
- `build_train_knn(self)`: K 近邻 (`KNeighborsClassifier`)
- `build_train_dt(self)`: 决策树 (`DecisionTreeClassifier` 与 `GridSearchCV`)
- `build_train_rf(self)`: 随机森林 (`RandomForestClassifier`)
- `build_train_gb(self)`: 梯度提升 (`GradientBoostingClassifier`)
- `build_train_nb(self)`: 朴素贝叶斯 (`GaussianNB`)
- `build_train_ada(self)`: AdaBoost (`AdaBoostClassifier`)
- `build_train_xgb(self)`: XGBoost (`XGBClassifier`)
- `build_train_lgbm(self)`: LightGBM (`LGBMClassifier`)
- `build_train_mlp(self)`: 多层感知机 (`MLPClassifier`)
- `build_train_gaussian(self)`: 高斯混合模型 (`GaussianMixture`)
- `build_train_extra(self)`: 极端随机树 (`ExtraTreesClassifier`)

### 模型选择与主程序

`choose_ML_model(self)` 方法根据用户在 `cbClassifier` 下拉框中选择的模型名称，调用相应的 `build_train_*` 方法。

主程序入口点创建 `QApplication`，实例化 `DemoGUI_Amazon` 类，显示窗口，并启动事件循环。

```python
if __name__ == '__main__':
    import sys
    app = QApplication(sys.argv)
    ex = DemoGUI_Amazon()
    ex.show()
    sys.exit(app.exec_())
```
